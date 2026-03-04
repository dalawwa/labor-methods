---
title: Codebase Impact Analysis - Implement Meal Planner Web Application
task_file: .specs/tasks/draft/implement-meal-planner-app.feature.md
scratchpad: .specs/scratchpad/6475b3c4.md
created: 2026-03-04
status: complete
---

# Codebase Impact Analysis: Implement Meal Planner Web Application

## Summary

- **Files to Modify**: 0 files (greenfield project)
- **Files to Create**: ~80 files across 4 packages + workspace root
- **Files to Delete**: 0 files
- **Test Files Affected**: 0 (testing framework not specified in design doc; excluded from scope)
- **Risk Level**: Medium (multiple coordinated deployment units; CloudFront routing, DynamoDB single-table design, TanStack Start SPA static mode each have correctness requirements)

---

## Files to be Created

### Root Workspace

```
/                                          # repo root
├── package.json                           # NEW: workspace root; scripts: build, deploy; workspaces: ["packages/*"]
├── pnpm-workspace.yaml                    # NEW: pnpm workspace declaration
├── tsconfig.base.json                     # NEW: shared strict TS config (target ES2022, module ESNext, strict: true)
├── .eslintrc.json                         # NEW: ESLint config with TypeScript rules
└── .prettierrc                            # NEW: Prettier formatting config
```

### packages/shared — Cross-Layer Types and DynamoDB Client

```
packages/shared/
├── package.json                           # NEW: name @meal-planner/shared; no runtime build step needed
├── tsconfig.json                          # NEW: extends ../../tsconfig.base.json
└── src/
    ├── index.ts                           # NEW: barrel re-exports from types/ and db/
    ├── types/
    │   ├── index.ts                       # NEW: DynamoDB row interfaces (RecipeMetadataItem, IngredientItem,
    │   │                                  #      StepItem, MealPlanItem, ShoppingListItem) and domain enums
    │   │                                  #      (Day, Meal) — single source of truth consumed by api and frontend
    │   └── api.ts                         # NEW: API request/response DTOs (RecipeDTO, CreateRecipeRequest,
    │                                      #      UpdateRecipeRequest, MealPlanDTO, UpsertMealPlanRequest,
    │                                      #      ShoppingListDTO, ToggleItemRequest)
    ├── db/
    │   ├── client.ts                      # NEW: DynamoDB DocumentClient factory; reads TABLE_NAME from env;
    │   │                                  #      wraps @aws-sdk/lib-dynamodb DynamoDBDocumentClient
    │   └── keys.ts                        # NEW: PK/SK builder functions (keys.recipe, keys.ingredient,
    │                                      #      keys.step, keys.mealPlanEntry, keys.shoppingItem)
    └── fixtures/
        └── seed.json                      # NEW: Starter recipe data array (5-10 recipes with ingredients/steps);
                                           #      consumed by seedRecipes Lambda handler
```

### packages/api — Lambda Handler Functions

```
packages/api/
├── package.json                           # NEW: name @meal-planner/api; deps: @meal-planner/shared,
│                                          #      @aws-sdk/client-dynamodb, @aws-sdk/lib-dynamodb;
│                                          #      devDeps: @types/aws-lambda, typescript
├── tsconfig.json                          # NEW: extends ../../tsconfig.base.json
└── src/
    ├── handlers/
    │   ├── listRecipes.ts                 # NEW: GET /api/recipes — Scan table for all METADATA items
    │   │                                  #      (or GSI1 query if ?tag= param); returns RecipeDTO[]
    │   ├── createRecipe.ts                # NEW: POST /api/recipes — TransactWrite: PutItem METADATA +
    │   │                                  #      all INGREDIENT# + STEP# items; generates uuid; returns RecipeDTO
    │   ├── getRecipe.ts                   # NEW: GET /api/recipes/:id — Query PK=RECIPE#<id> all SKs;
    │   │                                  #      assembles full RecipeDTO with ingredients and steps
    │   ├── updateRecipe.ts                # NEW: PUT /api/recipes/:id — Delete old sub-items, TransactWrite
    │   │                                  #      updated METADATA + new INGREDIENT# + STEP# items
    │   ├── deleteRecipe.ts                # NEW: DELETE /api/recipes/:id — Query all PK=RECIPE#<id> items,
    │   │                                  #      BatchDelete all (METADATA + ingredients + steps)
    │   ├── getMealPlan.ts                 # NEW: GET /api/meal-plans/:weekId — Query PK=MEALPLAN#<weekId>;
    │   │                                  #      returns MealPlanDTO with all assigned slots
    │   ├── upsertMealPlan.ts              # NEW: PUT /api/meal-plans/:weekId — PutItem for each slot in body;
    │   │                                  #      supports partial updates (only provided slots written)
    │   ├── generateShoppingList.ts        # NEW: POST /api/meal-plans/:weekId/shopping-list — MOST COMPLEX:
    │   │                                  #      (1) Query meal plan slots, (2) deduplicate recipeIds,
    │   │                                  #      (3) fetch ingredients per recipe, (4) aggregate by name+unit,
    │   │                                  #      (5) BatchWrite to SHOPLIST#<weekId>; returns ShoppingListDTO
    │   ├── getShoppingList.ts             # NEW: GET /api/shopping-lists/:weekId — Query PK=SHOPLIST#<weekId>;
    │   │                                  #      returns items grouped by category
    │   ├── toggleShoppingItem.ts          # NEW: PATCH /api/shopping-lists/:weekId/items/:name —
    │   │                                  #      UpdateItem on SHOPLIST#<weekId> ITEM#<name>, toggle checked
    │   └── seedRecipes.ts                 # NEW: POST /api/seed — Import seed.json, loop each recipe,
    │                                      #      call same logic as createRecipe; idempotent (skip if exists)
    └── lib/
        ├── cors.ts                        # NEW: corsHeaders constant object (Access-Control-Allow-* headers)
        ├── response.ts                    # NEW: ok(body), created(body), notFound(msg), badRequest(msg)
        │                                  #      helper functions returning APIGatewayProxyResultV2
        └── errors.ts                      # NEW: AppError class; errorHandler wrapper for Lambda handlers
```

### packages/frontend — TanStack Start SPA

```
packages/frontend/
├── package.json                           # NEW: name @meal-planner/frontend; deps: @tanstack/start,
│                                          #      @tanstack/react-query, @tanstack/react-router,
│                                          #      @meal-planner/shared, react, react-dom
├── tsconfig.json                          # NEW: extends ../../tsconfig.base.json; add jsx: react-jsx
├── app.config.ts                          # NEW: TanStack Start defineConfig; server.preset='static';
│                                          #      vite dev proxy: /api/* -> process.env.VITE_API_URL
├── public/
│   └── favicon.ico                        # NEW: App favicon
└── app/
    ├── root.tsx                           # NEW: Root layout component; QueryClientProvider; nav links;
    │                                      #      TanStack Router Outlet; global CSS import
    ├── routes/
    │   ├── index.tsx                      # NEW: Dashboard (/) — shows current week's meal plan overview;
    │   │                                  #      quick links to planner and shopping list
    │   ├── recipes/
    │   │   ├── index.tsx                  # NEW: Recipe List (/recipes) — grid of RecipeCards with
    │   │   │                              #      TagFilter; useQuery(listRecipes)
    │   │   ├── new.tsx                    # NEW: Add Recipe (/recipes/new) — RecipeForm with submit;
    │   │   │                              #      useMutation(createRecipe); redirect on success
    │   │   └── $id/
    │   │       ├── index.tsx              # NEW: Recipe Detail (/recipes/$id) — full view of single recipe;
    │   │       │                          #      useQuery(getRecipe); links to edit and delete
    │   │       └── edit.tsx               # NEW: Edit Recipe (/recipes/$id/edit) — RecipeForm pre-filled;
    │   │                                  #      useMutation(updateRecipe)
    │   ├── meal-plan.tsx                  # NEW: Weekly Planner (/meal-plan) — WeeklyGrid component;
    │   │                                  #      useQuery(getMealPlan) + useQuery(listRecipes);
    │   │                                  #      useMutation(upsertMealPlan); generate shopping list button
    │   └── shopping-list.tsx              # NEW: Shopping List (/shopping-list) — ShoppingList component;
    │                                      #      useQuery(getShoppingList); useMutation(toggleShoppingItem)
    ├── components/
    │   ├── RecipeCard/
    │   │   ├── RecipeCard.tsx             # NEW: Card with thumbnail placeholder, title, tag chips, cook time
    │   │   └── RecipeCard.module.css      # NEW: Card layout, hover states, tag styling
    │   ├── RecipeForm/
    │   │   ├── RecipeForm.tsx             # NEW: Controlled form; dynamic add/remove ingredient rows and
    │   │   │                              #      step rows; accepts initialValues prop for edit mode
    │   │   └── RecipeForm.module.css      # NEW: Form layout, dynamic list styles
    │   ├── WeeklyGrid/
    │   │   ├── WeeklyGrid.tsx             # NEW: 7-column (Mon-Sun) x 3-row (breakfast/lunch/dinner) grid;
    │   │   │                              #      each cell shows assigned recipe or empty state with selector
    │   │   └── WeeklyGrid.module.css      # NEW: CSS Grid layout; cell sizing; responsive
    │   ├── ShoppingList/
    │   │   ├── ShoppingList.tsx           # NEW: Items grouped by category; checkbox per item;
    │   │   │                              #      checked items visually struck through
    │   │   └── ShoppingList.module.css    # NEW: List layout, category headers, checkbox styles
    │   ├── TagFilter/
    │   │   ├── TagFilter.tsx              # NEW: Renders tag chips from recipe tags; active state;
    │   │   │                              #      calls onTagSelect callback
    │   │   └── TagFilter.module.css       # NEW: Chip/pill styling, active/inactive states
    │   └── Layout/
    │       ├── Layout.tsx                 # NEW: App shell: sidebar nav (or top nav) + main content area
    │       └── Layout.module.css          # NEW: Sidebar/nav layout, content area
    ├── lib/
    │   ├── api.ts                         # NEW: Typed fetch wrapper; API_BASE=/api in prod, VITE_API_URL
    │   │                                  #      in dev; functions: listRecipes, createRecipe, getRecipe,
    │   │                                  #      updateRecipe, deleteRecipe, getMealPlan, upsertMealPlan,
    │   │                                  #      generateShoppingList, getShoppingList, toggleShoppingItem,
    │   │                                  #      seedRecipes
    │   ├── queryKeys.ts                   # NEW: TanStack Query key factory: recipes.all(), recipes.detail(id),
    │   │                                  #      mealPlan(weekId), shoppingList(weekId)
    │   └── utils.ts                       # NEW: getCurrentWeekId() returns ISO week string "2026-W10";
    │                                      #      formatWeekId(), getWeekDates(weekId) helpers
    └── styles/
        └── global.css                     # NEW: CSS reset, CSS custom properties (color tokens, spacing),
                                           #      base typography
```

### packages/infra — AWS CDK Infrastructure

```
packages/infra/
├── package.json                           # NEW: name @meal-planner/infra; deps: aws-cdk-lib, constructs;
│                                          #      devDeps: aws-cdk, typescript, ts-node
├── tsconfig.json                          # NEW: extends ../../tsconfig.base.json; esModuleInterop: true
├── cdk.json                               # NEW: app: "npx ts-node -P tsconfig.json bin/app.ts";
│                                          #      context: { "@aws-cdk/aws-lambda:recognizeLayerVersion": true }
├── bin/
│   └── app.ts                             # NEW: CDK App; instantiates MealPlannerStack with env from
│                                          #      AWS_ACCOUNT/AWS_REGION env vars
└── lib/
    ├── meal-planner-stack.ts              # NEW: Main CDK Stack; wires DatabaseConstruct -> ApiConstruct
    │                                      #      -> FrontendConstruct; CfnOutputs for URLs
    └── constructs/
        ├── database.ts                    # NEW: DatabaseConstruct; DynamoDB Table (PAY_PER_REQUEST, arm64);
        │                                  #      pk (S) + sk (S) keys; GSI1 on gsi1pk+gsi1sk;
        │                                  #      exposes table property
        ├── api.ts                         # NEW: ApiConstruct; HttpApi with CORS; 11 NodejsFunction instances
        │                                  #      (one per handler file); each gets TABLE_NAME env;
        │                                  #      HttpLambdaIntegration per route; exposes apiUrl property
        └── frontend.ts                    # NEW: FrontendConstruct; S3 bucket (no public access);
                                           #      OAC; CloudFrontWebDistribution; /api/* behavior to
                                           #      HttpOrigin(apiUrl); default behavior to S3Origin;
                                           #      error responses 403/404 -> /index.html;
                                           #      BucketDeployment from frontend dist/ folder;
                                           #      exposes distributionUrl property
```

---

## Useful Resources for Implementation

### Pattern References

No existing app code in this repo. Implementer should reference:
- TanStack Start documentation for `app.config.ts` static preset configuration
- AWS CDK `NodejsFunction` L2 construct docs for esbuild bundling in monorepos
- DynamoDB single-table design resources for GSI sparse index pattern

---

## Key Interfaces and Contracts

### DynamoDB Row Types

| Location | Name | PK / SK Pattern | Purpose |
|----------|------|-----------------|---------|
| `packages/shared/src/types/index.ts` | `RecipeMetadataItem` | `RECIPE#<id>` / `METADATA` | Core recipe fields + GSI tag index |
| `packages/shared/src/types/index.ts` | `IngredientItem` | `RECIPE#<id>` / `INGREDIENT#<idx>` | Ingredient with quantity, unit, category |
| `packages/shared/src/types/index.ts` | `StepItem` | `RECIPE#<id>` / `STEP#<idx>` | Ordered cooking instruction |
| `packages/shared/src/types/index.ts` | `MealPlanItem` | `MEALPLAN#<weekId>` / `<day>#<meal>` | Meal slot assignment |
| `packages/shared/src/types/index.ts` | `ShoppingListItem` | `SHOPLIST#<weekId>` / `ITEM#<name>` | Aggregated shopping item |

### API Request/Response Contracts

| Endpoint | Request Type | Response Type | Location |
|----------|-------------|---------------|----------|
| POST /api/recipes | `CreateRecipeRequest` | `RecipeDTO` | `packages/shared/src/types/api.ts` |
| PUT /api/recipes/:id | `UpdateRecipeRequest` | `RecipeDTO` | `packages/shared/src/types/api.ts` |
| PUT /api/meal-plans/:weekId | `UpsertMealPlanRequest` | `MealPlanDTO` | `packages/shared/src/types/api.ts` |
| PATCH /api/shopping-lists/:weekId/items/:name | `{ checked: boolean }` | `ShoppingListItem` | `packages/shared/src/types/api.ts` |

### Domain Enums

| Location | Name | Values |
|----------|------|--------|
| `packages/shared/src/types/index.ts` | `Day` | `'mon' \| 'tue' \| 'wed' \| 'thu' \| 'fri' \| 'sat' \| 'sun'` |
| `packages/shared/src/types/index.ts` | `Meal` | `'breakfast' \| 'lunch' \| 'dinner'` |

---

## Integration Points

| Integration | Files Involved | Impact | Action Needed |
|-------------|---------------|--------|---------------|
| Shared types -> API handlers | `packages/shared/src/types/index.ts` + `packages/shared/src/types/api.ts` -> all `packages/api/src/handlers/*.ts` | High | All handlers must import types from @meal-planner/shared; package.json dependency required |
| Shared types -> Frontend | `packages/shared/src/types/api.ts` -> `packages/frontend/app/lib/api.ts` | High | Frontend api.ts types all fetch responses using DTOs from shared; eliminates type drift |
| DynamoDB client -> Lambda handlers | `packages/shared/src/db/client.ts` -> all handlers | High | Client factory reads TABLE_NAME env var; handlers must NOT hardcode table name |
| PK/SK builders -> Lambda handlers | `packages/shared/src/db/keys.ts` -> all handlers | High | All DynamoDB key construction must use keys.* helpers; prevents PK format inconsistencies |
| CDK NodejsFunction -> handler entry points | `packages/infra/lib/constructs/api.ts` -> `packages/api/src/handlers/*.ts` | High | CDK entry: property must point to correct handler file path relative to infra package; monorepo esbuild config needed |
| CDK table.tableName -> Lambda env | `packages/infra/lib/constructs/database.ts` -> `packages/infra/lib/constructs/api.ts` | High | DatabaseConstruct passes table.tableName to ApiConstruct which sets TABLE_NAME on all NodejsFunctions |
| CDK apiUrl -> CloudFront /api/* behavior | `packages/infra/lib/constructs/api.ts` -> `packages/infra/lib/constructs/frontend.ts` | High | FrontendConstruct receives apiUrl to create HttpOrigin; path /api/* behavior routes to API GW |
| Frontend build -> BucketDeployment | `packages/frontend/` dist output -> `packages/infra/lib/constructs/frontend.ts` | High | CDK BucketDeployment sources from packages/frontend/dist (or .output/public for TanStack Start static); build must run before cdk deploy |
| CloudFront SPA routing | `packages/infra/lib/constructs/frontend.ts` | High | Error responses 403 and 404 from S3 must redirect to /index.html with 200 status; required for client-side routing |
| Dev proxy | `packages/frontend/app.config.ts` | Medium | Vite proxy: /api/* -> VITE_API_URL for local development; must match API GW route structure |

---

## Similar Implementations

No existing application code in this repo to reference. This is a pure greenfield project.

---

## Test Coverage

### Existing Tests to Update

None (greenfield).

### New Tests Needed

Testing framework is not specified in the design document. If tests are added, recommended coverage targets:

| Test Type | Suggested Location | Coverage Target |
|-----------|-------------------|-----------------|
| Unit | `packages/shared/src/__tests__/keys.test.ts` | PK/SK key builder functions |
| Unit | `packages/api/src/__tests__/generateShoppingList.test.ts` | Aggregation algorithm logic |
| Unit | `packages/frontend/app/__tests__/utils.test.ts` | weekId helpers |
| Integration | `packages/api/src/__tests__/integration/` | Lambda handlers against DynamoDB Local |

---

## Risk Assessment

### High Risk Areas

| Area | Risk | Mitigation |
|------|------|------------|
| generateShoppingList aggregation | Ingredient aggregation (summing quantities with same name/unit) is complex; mismatched units (g vs kg) will produce wrong results | Define normalization rules up front; group only on exact (name, unit) match |
| TanStack Start static output path | TanStack Start static build may output to `.output/public/` not `dist/`; CDK BucketDeployment source path must match | Verify actual output path after first build; check TanStack Start docs for static preset |
| DynamoDB GSI tag limitation | A recipe with multiple tags only indexes the first tag in GSI1; listRecipes with non-first tag filter will miss those recipes | Document known limitation; implement in-Lambda filtering as fallback or store one tag index item per tag per recipe |
| CDK NodejsFunction monorepo resolution | NodejsFunction esbuild must resolve `@meal-planner/shared` workspace package; may require `bundling.nodeModules` or `bundling.externalModules` configuration | Test CDK synth and deploy early; check NodejsFunction bundling docs for workspace resolution |
| CloudFront propagation on deploy | CloudFront distribution creation and update can take 15-20 minutes; invalidation needed after S3 update | Include CloudFront invalidation step in deploy script; use BucketDeployment `distributionPaths` |
| CORS in development | Frontend dev server proxies /api/* to API GW URL; if VITE_API_URL env not set, all API calls fail silently | Add fallback/warning in api.ts; document .env.local setup |

---

## Recommended Exploration

Before implementation, developer should read:

1. `packages/shared/src/types/index.ts` (once created) — All DynamoDB row shapes and domain enums; foundation for all layers
2. `packages/infra/lib/constructs/api.ts` (once created) — NodejsFunction per handler; how CDK resolves workspace packages with esbuild
3. `packages/infra/lib/constructs/frontend.ts` (once created) — CloudFront behavior configuration for SPA routing and /api/* proxying
4. `packages/api/src/handlers/generateShoppingList.ts` (once created) — Most complex handler; validates DynamoDB access pattern correctness
5. `packages/frontend/app/lib/api.ts` (once created) — API client; single file that must stay in sync with all 11 Lambda route signatures

External references:
- TanStack Start static preset: https://tanstack.com/start/latest/docs/framework/react/api/router/createStaticRouterFunction
- AWS CDK NodejsFunction: https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_lambda_nodejs.NodejsFunction.html
- DynamoDB single-table design patterns: https://www.alexdebrie.com/posts/dynamodb-single-table/

---

## Verification Summary

| Check | Status | Notes |
|-------|--------|-------|
| All files to create identified | complete | ~80 files across 5 directories (root + 4 packages) |
| Integration points mapped | complete | 10 integration points documented with file references |
| Similar patterns found | not applicable | Greenfield project; no existing patterns in repo |
| Test coverage analyzed | partial | Testing framework not specified in design; test locations suggested |
| Risks assessed | complete | 6 high-risk areas identified with mitigations |
| Self-critique completed | complete | 5 verification questions answered; 4 gaps found and addressed |

Limitations/Caveats:
- TanStack Start static output path (.output/public/ vs dist/) must be verified against the exact installed version before CDK BucketDeployment is configured.
- DynamoDB tag GSI can only store one tag per recipe item; multi-tag filtering is a known v1 limitation.
- No test files are included in scope as the design document does not specify a testing framework.
- VITE_API_URL proxy configuration for local development requires a `.env.local` file (not committed); this setup must be documented during implementation.
