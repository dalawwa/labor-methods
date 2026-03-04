---
name: Meal Planner Stack
description: Full-stack SPA pattern using TanStack Start (static SPA), AWS CDK v2, API Gateway HTTP API with Lambda-per-route, DynamoDB single-table, and S3+CloudFront
topics: tanstack-start, aws-cdk, dynamodb-single-table, lambda-per-route, api-gateway-http-api, s3-cloudfront, tanstack-query, css-modules
created: 2026-03-04
updated: 2026-03-04
scratchpad: .specs/scratchpad/75a1c84b.md
---

# Meal Planner Stack

## Overview

This skill covers building a single-user meal planning SPA with TanStack Start (TypeScript, static build), backed by AWS serverless infrastructure (API Gateway HTTP API, Lambda-per-route, DynamoDB single-table) managed by AWS CDK v2. The frontend is deployed as a static SPA to S3 behind CloudFront with client-side routing support. All services scale to zero for $0 cost at rest.

---

## Key Concepts

- **TanStack Start SPA mode**: Uses `dist/client/` output for static hosting; file-based routing via `@tanstack/react-router`
- **Lambda-per-route**: One `NodejsFunction` per API route — independent scaling, isolated bundles, fine-grained IAM
- **DynamoDB single-table**: All entities in one table differentiated by `PK`/`SK` patterns; GSI enables alternate query access patterns
- **HTTP API (v2)**: ~70% cheaper than REST API, lower latency; built-in CORS configuration
- **NodejsFunction**: CDK construct that auto-bundles TypeScript via esbuild; no separate bundling step needed
- **S3BucketOrigin.withOriginAccessControl**: Modern OAC pattern (not legacy OAI) for secure S3/CloudFront integration
- **DynamoDBDocumentClient**: Avoids AttributeValue marshaling boilerplate; use `@aws-sdk/lib-dynamodb`

---

## Documentation & References

| Resource | Description | Link |
|----------|-------------|------|
| TanStack Start SPA Mode | Official SPA mode guide | https://tanstack.com/start/latest/docs/framework/react/guide/spa-mode |
| TanStack Start Hosting | Deployment options and targets | https://tanstack.com/start/latest/docs/framework/react/guide/hosting |
| TanStack Router File-Based Routing | Route file conventions | https://tanstack.com/router/latest/docs/framework/react/routing/file-based-routing |
| TanStack Query v5 Quick Start | QueryClient setup | https://tanstack.com/query/latest/docs/framework/react/quick-start |
| AWS CDK API Gateway v2 | HttpApi, routes, CORS | https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_apigatewayv2-readme.html |
| AWS CDK NodejsFunction | TypeScript Lambda bundling | https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_lambda_nodejs-readme.html |
| AWS CDK DynamoDB (TableV2) | TableV2 construct, GSI, billing | https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_dynamodb-readme.html |
| AWS CDK CloudFront Origins | S3BucketOrigin OAC | https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_cloudfront_origins-readme.html |
| AWS CDK S3 Deployment | BucketDeployment construct | https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_s3_deployment-readme.html |
| DynamoDB Single-Table Design | Alex DeBrie — authoritative guide | https://www.alexdebrie.com/posts/dynamodb-single-table/ |
| AWS DynamoDB NoSQL Design | Official best practices | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-general-nosql-design.html |
| Vite CSS Modules | Built-in CSS Modules support | https://vitejs.dev/guide/features.html#css-modules |

---

## Recommended Libraries & Tools

| Name | Purpose | Maturity | Notes |
|------|---------|----------|-------|
| `@tanstack/start` | Full-stack SPA framework | Stable (v1, late 2024) | Also released as `@tanstack/react-start` — check npm for current name |
| `@tanstack/react-router` | File-based typed routing | Stable (v1) | Bundled with TanStack Start |
| `@tanstack/react-query` | Server-state management | Stable (v5) | v5 since Oct 2023; use `useQuery`/`useMutation` |
| `@tanstack/react-query-devtools` | Dev-time query inspector | Stable (v5) | Import only in development |
| `aws-cdk-lib` | CDK v2 unified package | Stable | No separate `@aws-cdk/*` packages needed |
| `aws-cdk-lib/aws-apigatewayv2-integrations` | HTTP Lambda integration | Stable | Part of `aws-cdk-lib` |
| `@aws-sdk/client-dynamodb` | DynamoDB low-level client | Stable (v3) | Use with DocumentClient wrapper |
| `@aws-sdk/lib-dynamodb` | DynamoDB DocumentClient | Stable (v3) | Avoids AttributeValue marshaling |
| `date-fns` | ISO week date formatting | Stable (v3) | `format(date, "RRRR-'W'II")` for `2026-W10` format |
| `aws-lambda` | TypeScript types for Lambda handlers | Stable | `APIGatewayProxyEventV2`, `APIGatewayProxyResultV2` |

### Recommended Stack

Use `@tanstack/start` with TanStack Router (file-based) and TanStack Query v5 for the frontend. For infrastructure, use `aws-cdk-lib` v2 with `NodejsFunction` (esbuild-bundled TypeScript) for Lambda, `HttpApi` with `HttpLambdaIntegration` for API Gateway, `TableV2` for DynamoDB, and `S3BucketOrigin.withOriginAccessControl` for CloudFront. All in a single CDK stack.

---

## Patterns & Best Practices

### TanStack Start SPA Mode (Static Build)

**When to use**: Deploying to S3/CloudFront without server-side rendering.

**Trade-offs**: No SSR (no SEO for dynamic content), simpler deployment; all API calls go directly to API Gateway from browser.

**Configuration** (`app.config.ts`):
```typescript
import { defineConfig } from '@tanstack/start/config'

export default defineConfig({
  server: {
    preset: 'static',  // Enables static SPA output
  },
  vite: {
    css: {
      modules: { localsConvention: 'camelCase' },  // CSS Modules camelCase
    },
  },
})
```

**Build output**: `dist/client/` (static files ready for S3 upload)

**CloudFront requirement**: Configure custom error response: `HTTP 404 → /index.html, response 200` to support client-side routing.

---

### Lambda-Per-Route with NodejsFunction

**When to use**: Independent scaling per route; isolated bundles; granular IAM.

**Trade-offs**: More CDK code than monolithic proxy; cold starts per function (acceptable for single-user).

**CDK pattern**:
```typescript
import * as apigwv2 from 'aws-cdk-lib/aws-apigatewayv2'
import { HttpLambdaIntegration } from 'aws-cdk-lib/aws-apigatewayv2-integrations'
import { NodejsFunction } from 'aws-cdk-lib/aws-lambda-nodejs'
import { Runtime, Architecture } from 'aws-cdk-lib/aws-lambda'

const listRecipesFn = new NodejsFunction(this, 'ListRecipes', {
  entry: 'lambda/recipes/list.ts',
  handler: 'handler',
  runtime: Runtime.NODEJS_18_X,
  architecture: Architecture.ARM_64,  // Graviton2: ~20% cheaper, faster cold starts
  environment: { TABLE_NAME: table.tableName },
  bundling: {
    minify: true,
    sourceMap: false,
    target: 'es2020',
  },
})
table.grantReadData(listRecipesFn)

httpApi.addRoutes({
  path: '/api/recipes',
  methods: [apigwv2.HttpMethod.GET],
  integration: new HttpLambdaIntegration('ListRecipesInt', listRecipesFn),
})
```

---

### HTTP API with CORS

**When to use**: SPA on different origin (CloudFront domain) calling API Gateway.

**Trade-offs**: HTTP API has built-in CORS (no Lambda response headers needed); simpler than REST API CORS.

```typescript
const httpApi = new apigwv2.HttpApi(this, 'MealPlannerApi', {
  corsPreflight: {
    allowHeaders: ['Content-Type', 'Authorization'],
    allowMethods: [
      apigwv2.CorsHttpMethod.GET,
      apigwv2.CorsHttpMethod.POST,
      apigwv2.CorsHttpMethod.PUT,
      apigwv2.CorsHttpMethod.PATCH,
      apigwv2.CorsHttpMethod.DELETE,
      apigwv2.CorsHttpMethod.OPTIONS,
    ],
    allowOrigins: ['*'],  // Restrict to CloudFront domain in production
    maxAge: Duration.days(1),
  },
})
```

---

### DynamoDB Single-Table with GSI

**When to use**: Multiple entity types in one table with distinct access patterns.

**Trade-offs**: Cost-efficient, supports transactions within item collections; harder ad-hoc queries.

**CDK construct** (TableV2 is preferred over Table):
```typescript
import * as dynamodb from 'aws-cdk-lib/aws-dynamodb'

const table = new dynamodb.TableV2(this, 'MealPlannerTable', {
  partitionKey: { name: 'PK', type: dynamodb.AttributeType.STRING },
  sortKey: { name: 'SK', type: dynamodb.AttributeType.STRING },
  billing: dynamodb.Billing.onDemand(),
  removalPolicy: RemovalPolicy.DESTROY,  // Dev/single-user: destroy on stack delete
  globalSecondaryIndexes: [
    {
      indexName: 'GSI1',
      partitionKey: { name: 'GSI1PK', type: dynamodb.AttributeType.STRING },
      sortKey: { name: 'GSI1SK', type: dynamodb.AttributeType.STRING },
    },
  ],
})
```

**Key pattern**: `PK=RECIPE#<id>`, `SK=METADATA` for single-item fetch; `PK=RECIPE#<id>`, `SK=INGREDIENT#<idx>` for collection query by PK.

---

### DynamoDB DocumentClient in Lambda (TypeScript)

**When to use**: All Lambda handlers accessing DynamoDB.

```typescript
import { DynamoDBClient } from '@aws-sdk/client-dynamodb'
import {
  DynamoDBDocumentClient,
  GetCommand, PutCommand, QueryCommand, DeleteCommand,
  TransactWriteCommand, BatchGetCommand,
} from '@aws-sdk/lib-dynamodb'

// Initialize outside handler for connection reuse across warm invocations
const ddbClient = new DynamoDBClient({})
const docClient = DynamoDBDocumentClient.from(ddbClient)

export const handler = async (event: APIGatewayProxyEventV2): Promise<APIGatewayProxyResultV2> => {
  const result = await docClient.send(new QueryCommand({
    TableName: process.env.TABLE_NAME!,
    KeyConditionExpression: 'PK = :pk',
    ExpressionAttributeValues: { ':pk': 'RECIPE#<id>' },
  }))
  return { statusCode: 200, body: JSON.stringify(result.Items) }
}
```

---

### CloudFront + S3 with OAC (Static SPA)

**When to use**: Serving TanStack Start static build securely via CloudFront.

```typescript
import * as s3 from 'aws-cdk-lib/aws-s3'
import * as cloudfront from 'aws-cdk-lib/aws-cloudfront'
import * as origins from 'aws-cdk-lib/aws-cloudfront-origins'
import * as s3deploy from 'aws-cdk-lib/aws-s3-deployment'

const siteBucket = new s3.Bucket(this, 'SiteBucket', {
  blockPublicAccess: s3.BlockPublicAccess.BLOCK_ALL,
  removalPolicy: RemovalPolicy.DESTROY,
  autoDeleteObjects: true,
})

const distribution = new cloudfront.Distribution(this, 'Distribution', {
  defaultBehavior: {
    origin: origins.S3BucketOrigin.withOriginAccessControl(siteBucket),
    viewerProtocolPolicy: cloudfront.ViewerProtocolPolicy.REDIRECT_TO_HTTPS,
  },
  defaultRootObject: 'index.html',
  errorResponses: [
    {
      httpStatus: 404,
      responsePagePath: '/index.html',
      responseHttpStatus: 200,
    },
  ],
})

// Upload build output and invalidate CloudFront cache
new s3deploy.BucketDeployment(this, 'DeployApp', {
  sources: [s3deploy.Source.asset('./dist/client')],  // TanStack Start static output
  destinationBucket: siteBucket,
  distribution,
  distributionPaths: ['/*'],  // Invalidate all paths after deploy
})
```

---

### TanStack Query Setup in TanStack Start SPA

**When to use**: Managing all server state (API Gateway calls) from React components.

```typescript
// src/routes/__root.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { ReactQueryDevtools } from '@tanstack/react-query-devtools'
import { createRootRoute, Outlet } from '@tanstack/react-router'

const queryClient = new QueryClient({
  defaultOptions: { queries: { staleTime: 30_000 } },
})

export const Route = createRootRoute({
  component: () => (
    <QueryClientProvider client={queryClient}>
      <Outlet />
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  ),
})
```

**Query key convention**:
- `['recipes']` — list all
- `['recipes', id]` — single recipe
- `['meal-plan', weekId]` — meal plan for week
- `['shopping-list', weekId]` — shopping list for week

---

### CSS Modules in Vite/TanStack Start

**When to use**: Component-scoped styles without Tailwind.

- **No configuration required**: Any `*.module.css` file is auto-processed by Vite
- Import pattern: `import styles from './Component.module.css'`
- Enable camelCase via `vite.css.modules.localsConvention: 'camelCase'` in `app.config.ts`
- TypeScript types: `any` by default (acceptable for most projects); add `typed-css-modules` CLI for strict typing

---

### File-Based Routing Structure (TanStack Router)

```
src/routes/
  __root.tsx          # Root layout + QueryClientProvider
  index.tsx           # / → Dashboard
  recipes/
    index.tsx         # /recipes → Recipe List
    new.tsx           # /recipes/new → Add Recipe
    $id/
      index.tsx       # /recipes/:id → Recipe Detail
      edit.tsx        # /recipes/:id/edit → Edit Recipe
  meal-plan.tsx       # /meal-plan → Weekly Planner
  shopping-list.tsx   # /shopping-list → Shopping List
```

Each file uses `createFileRoute('/path')`:
```typescript
export const Route = createFileRoute('/recipes')({
  component: RecipeListPage,
})
```

---

### CDK Project Structure

```
infra/
  bin/app.ts              # CDK app entry: new App(); new MealPlannerStack(app, 'MealPlanner')
  lib/stack.ts            # Single stack with all resources
  lambda/                 # Lambda handler source files
    recipes/
      list.ts             # GET /api/recipes
      create.ts           # POST /api/recipes
      get.ts              # GET /api/recipes/:id
      update.ts           # PUT /api/recipes/:id
      delete.ts           # DELETE /api/recipes/:id
    meal-plans/
      get.ts              # GET /api/meal-plans/:weekId
      upsert.ts           # PUT /api/meal-plans/:weekId
      generate-shopping.ts # POST /api/meal-plans/:weekId/shopping-list
    shopping-lists/
      get.ts              # GET /api/shopping-lists/:weekId
      toggle-item.ts      # PATCH /api/shopping-lists/:weekId/items/:name
    seed/
      index.ts            # POST /api/seed
    shared/
      db.ts               # DynamoDB client singleton
      types.ts            # Shared TypeScript interfaces
```

---

## Similar Implementations

### TanStack Start + AWS Serverless (SST)
- **Source**: https://sst.dev/docs/start/aws/tanstack/
- **Approach**: Uses SST v3 for infrastructure (wraps CDK); similar Lambda + API Gateway pattern
- **Applicability**: High — same architecture, SST abstracts CDK further; useful for reference patterns

### AWS CDK API Gateway + Lambda per Route
- **Source**: https://gist.github.com/hassaku63/87bcc1952c05af6ca8adeb0c096b6253
- **Approach**: HttpApi + HttpLambdaIntegration + NodejsFunction for each route
- **Applicability**: High — exact pattern used in this skill

### TanStack Start on AWS (SSR reference)
- **Source**: https://johanneskonings.dev/blog/2025-11-30-tanstack-start-aws-serverless/
- **Approach**: SSR mode with Lambda + API Gateway + S3 for static assets; `.output/public/` for assets
- **Applicability**: Medium — SSR mode but S3 asset deployment pattern is identical

---

## Common Pitfalls & Solutions

| Issue | Impact | Solution |
|-------|--------|----------|
| SPA routing breaks on direct URL access | High | Add CloudFront custom error response: 404 → `/index.html`, HTTP 200 |
| Lambda cold starts on infrequent use | Low (single user) | Use arm64 (ARM_64) architecture; keep bundles small with minify |
| AWS SDK v3 not bundled = runtime error | High | Always bundle with esbuild (NodejsFunction default); do not use `externalModules: ['@aws-sdk/*']` |
| DynamoDB GSI eventual consistency | Low | Single-user app: no concurrent writes; acceptable |
| CloudFront serving stale assets after deploy | Medium | Use BucketDeployment with `distributionPaths: ['/*']` for auto-invalidation |
| CORS 403 on preflight in production | High | Use CloudFront domain in `allowOrigins` (not `*`) after initial dev |
| CSS Modules class name collisions | Low | Vite scopes by default; use descriptive class names |
| TanStack Start SPA build output directory changed | Medium | Check `dist/client/` (current) vs `.output/public/` (SSR); verify with `npm run build` |
| GSI added to existing DynamoDB table via CDK | Medium | CDK replaces GSI on update — can cause data loss; plan GSI upfront |
| NodejsFunction entry path is relative to CDK app root | Medium | Use `path.join(__dirname, 'lambda/recipes/list.ts')` for portability |

---

## Recommendations

1. **Use `dist/client/` as BucketDeployment source**: TanStack Start static SPA builds to `dist/client/`. Verify after first `npm run build` (may vary by version).
2. **arm64 for all Lambda functions**: 20% cost reduction and faster cold starts at no code change cost.
3. **Bundle AWS SDK**: Set `bundleAwsSDK: true` or let NodejsFunction bundle by default — never rely on Lambda runtime SDK version.
4. **TableV2 over Table**: Use `dynamodb.TableV2` (the recommended CDK construct) with `Billing.onDemand()` — avoids deprecated `BillingMode` enum.
5. **Separate read/write IAM grants**: `table.grantReadData(fn)` for GET-only Lambdas; `table.grantReadWriteData(fn)` for mutating Lambdas.
6. **Define shared `db.ts` in Lambda/shared**: Keeps DynamoDB client singleton DRY across handlers (bundled into each Lambda, not a Layer).
7. **Use `date-fns` for ISO week IDs**: `format(date, "RRRR-'W'II")` produces `2026-W10` format; tree-shakeable v3.

---

## Implementation Guidance

### Installation

```bash
# Frontend (TanStack Start SPA)
npm create tanstack@latest
# Or manual:
npm install @tanstack/start @tanstack/react-router @tanstack/react-query @tanstack/react-query-devtools date-fns

# CDK Infrastructure
mkdir infra && cd infra
npm init -y
npm install -D aws-cdk-lib constructs typescript @types/node

# Lambda dependencies (in infra/ or a separate lambda/ package)
npm install @aws-sdk/client-dynamodb @aws-sdk/lib-dynamodb
npm install -D @types/aws-lambda

# CDK CLI (global)
npm install -g aws-cdk
```

### Configuration

**`infra/cdk.json`**:
```json
{
  "app": "npx ts-node --prefer-ts-exts bin/app.ts",
  "watch": { "include": ["**"], "exclude": ["README.md", "cdk*.json", "node_modules"] }
}
```

**`infra/tsconfig.json`** (for CDK + Lambda):
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "strict": true,
    "esModuleInterop": true,
    "outDir": "dist"
  },
  "include": ["bin/**/*", "lib/**/*", "lambda/**/*"]
}
```

### Integration Points

- Frontend calls API Gateway via environment variable: `VITE_API_URL=https://<api-id>.execute-api.<region>.amazonaws.com`
- CDK outputs API URL via `CfnOutput` → can be consumed by CI/CD to set frontend env
- CloudFront domain output via `CfnOutput` for CORS configuration
- Lambda handlers share `shared/db.ts` (DynamoDB client) and `shared/types.ts` (TypeScript interfaces) — bundled into each function by esbuild

---

## Code Examples

### Lambda Handler (GET /api/recipes)

```typescript
// lambda/recipes/list.ts
import { APIGatewayProxyEventV2, APIGatewayProxyResultV2 } from 'aws-lambda'
import { DynamoDBClient } from '@aws-sdk/client-dynamodb'
import { DynamoDBDocumentClient, QueryCommand, ScanCommand } from '@aws-sdk/lib-dynamodb'

const client = DynamoDBDocumentClient.from(new DynamoDBClient({}))
const TABLE = process.env.TABLE_NAME!

export const handler = async (event: APIGatewayProxyEventV2): Promise<APIGatewayProxyResultV2> => {
  try {
    const tag = event.queryStringParameters?.tag

    let items
    if (tag) {
      // Query via GSI1 for tag filter
      const result = await client.send(new QueryCommand({
        TableName: TABLE,
        IndexName: 'GSI1',
        KeyConditionExpression: 'GSI1PK = :tag',
        ExpressionAttributeValues: { ':tag': `TAG#${tag}` },
      }))
      items = result.Items
    } else {
      // Scan for all recipes (single-user, small dataset — acceptable)
      const result = await client.send(new ScanCommand({
        TableName: TABLE,
        FilterExpression: 'begins_with(PK, :prefix) AND SK = :meta',
        ExpressionAttributeValues: { ':prefix': 'RECIPE#', ':meta': 'METADATA' },
      }))
      items = result.Items
    }

    return {
      statusCode: 200,
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(items ?? []),
    }
  } catch (err) {
    return { statusCode: 500, body: JSON.stringify({ error: 'Internal server error' }) }
  }
}
```

### CDK Stack (Abbreviated)

```typescript
// infra/lib/stack.ts
import { Stack, StackProps, RemovalPolicy, Duration, CfnOutput } from 'aws-cdk-lib'
import * as dynamodb from 'aws-cdk-lib/aws-dynamodb'
import * as apigwv2 from 'aws-cdk-lib/aws-apigatewayv2'
import { HttpLambdaIntegration } from 'aws-cdk-lib/aws-apigatewayv2-integrations'
import { NodejsFunction } from 'aws-cdk-lib/aws-lambda-nodejs'
import { Runtime, Architecture } from 'aws-cdk-lib/aws-lambda'
import * as s3 from 'aws-cdk-lib/aws-s3'
import * as cloudfront from 'aws-cdk-lib/aws-cloudfront'
import * as origins from 'aws-cdk-lib/aws-cloudfront-origins'
import * as s3deploy from 'aws-cdk-lib/aws-s3-deployment'
import * as path from 'path'
import { Construct } from 'constructs'

export class MealPlannerStack extends Stack {
  constructor(scope: Construct, id: string, props?: StackProps) {
    super(scope, id, props)

    // --- DynamoDB ---
    const table = new dynamodb.TableV2(this, 'Table', {
      partitionKey: { name: 'PK', type: dynamodb.AttributeType.STRING },
      sortKey: { name: 'SK', type: dynamodb.AttributeType.STRING },
      billing: dynamodb.Billing.onDemand(),
      removalPolicy: RemovalPolicy.DESTROY,
      globalSecondaryIndexes: [{
        indexName: 'GSI1',
        partitionKey: { name: 'GSI1PK', type: dynamodb.AttributeType.STRING },
        sortKey: { name: 'GSI1SK', type: dynamodb.AttributeType.STRING },
      }],
    })

    // --- HTTP API ---
    const api = new apigwv2.HttpApi(this, 'Api', {
      corsPreflight: {
        allowHeaders: ['Content-Type'],
        allowMethods: [apigwv2.CorsHttpMethod.ANY],
        allowOrigins: ['*'],
      },
    })

    // Helper to create a Lambda function for a route
    const lambdaFn = (id: string, entry: string) => {
      const fn = new NodejsFunction(this, id, {
        entry: path.join(__dirname, '..', 'lambda', entry),
        handler: 'handler',
        runtime: Runtime.NODEJS_18_X,
        architecture: Architecture.ARM_64,
        environment: { TABLE_NAME: table.tableName },
        bundling: { minify: true, target: 'es2020' },
      })
      table.grantReadWriteData(fn)
      return fn
    }

    // Routes
    api.addRoutes({
      path: '/api/recipes',
      methods: [apigwv2.HttpMethod.GET],
      integration: new HttpLambdaIntegration('ListRecipes', lambdaFn('ListRecipes', 'recipes/list.ts')),
    })

    // ... repeat for each route ...

    // --- S3 + CloudFront ---
    const siteBucket = new s3.Bucket(this, 'SiteBucket', {
      blockPublicAccess: s3.BlockPublicAccess.BLOCK_ALL,
      removalPolicy: RemovalPolicy.DESTROY,
      autoDeleteObjects: true,
    })

    const distribution = new cloudfront.Distribution(this, 'Distribution', {
      defaultBehavior: {
        origin: origins.S3BucketOrigin.withOriginAccessControl(siteBucket),
        viewerProtocolPolicy: cloudfront.ViewerProtocolPolicy.REDIRECT_TO_HTTPS,
      },
      defaultRootObject: 'index.html',
      errorResponses: [{
        httpStatus: 404,
        responsePagePath: '/index.html',
        responseHttpStatus: 200,
      }],
    })

    new s3deploy.BucketDeployment(this, 'Deploy', {
      sources: [s3deploy.Source.asset(path.join(__dirname, '../../dist/client'))],
      destinationBucket: siteBucket,
      distribution,
      distributionPaths: ['/*'],
    })

    new CfnOutput(this, 'ApiUrl', { value: api.apiEndpoint })
    new CfnOutput(this, 'SiteUrl', { value: `https://${distribution.distributionDomainName}` })
  }
}
```

### DynamoDB Item Pattern (shared/types.ts)

```typescript
// lambda/shared/types.ts
export interface RecipeMetadata {
  PK: string           // RECIPE#<id>
  SK: 'METADATA'
  GSI1PK?: string      // TAG#<tag> (one item per tag)
  GSI1SK?: string      // RECIPE#<id>
  title: string
  description: string
  servings: number
  prepTime: number
  cookTime: number
  tags: string[]
}

export interface Ingredient {
  PK: string           // RECIPE#<id>
  SK: string           // INGREDIENT#<idx> (zero-padded)
  name: string
  quantity: number
  unit: string
  category: string
}

export interface MealPlanEntry {
  PK: string           // MEALPLAN#<weekId>
  SK: string           // <day>#<meal> e.g. mon#breakfast
  recipeId: string
}
```

---

## Sources & Verification

| Source | Type | Last Verified |
|--------|------|---------------|
| https://tanstack.com/start/latest/docs/framework/react/guide/spa-mode | Official | 2026-03-04 |
| https://tanstack.com/start/latest/docs/framework/react/guide/hosting | Official | 2026-03-04 |
| https://tanstack.com/query/latest/docs/framework/react/quick-start | Official | 2026-03-04 |
| https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_apigatewayv2-readme.html | Official | 2026-03-04 |
| https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_lambda_nodejs-readme.html | Official | 2026-03-04 |
| https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_dynamodb-readme.html | Official | 2026-03-04 |
| https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_cloudfront_origins-readme.html | Official | 2026-03-04 |
| https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_s3_deployment-readme.html | Official | 2026-03-04 |
| https://www.alexdebrie.com/posts/dynamodb-single-table/ | Community (definitive) | 2026-03-04 |
| https://vitejs.dev/guide/features.html#css-modules | Official | 2026-03-04 |
| https://johanneskonings.dev/blog/2025-11-30-tanstack-start-aws-serverless/ | Community | 2026-03-04 |
| https://node.school/blog/tanstack-start-no-output-directory/ | Community | 2026-03-04 |

---

## Changelog

| Date | Changes |
|------|---------|
| 2026-03-04 | Initial creation for task: implement-meal-planner-app.feature.md |
