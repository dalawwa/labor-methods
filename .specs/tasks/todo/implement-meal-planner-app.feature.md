---
title: Implement Meal Planner Web Application
---

> **Required Skill**: You MUST use and analyse `meal-planner-stack` skill before doing any modification to task file or starting implementation of it!
>
> Skill location: `.claude/skills/meal-planner-stack/SKILL.md`

## Initial User Prompt

Build a meal planning web application using TanStack Start (TypeScript), AWS CDK (TypeScript), CSS Modules, and AWS serverless services that scale to zero. The app should allow storing/managing recipes, planning weekly meals by assigning recipes to day/meal slots, and auto-generating consolidated shopping lists. Single user, no auth. Pre-seeded with starter recipes. Separate API (API Gateway + Lambda per route) from SPA frontend (S3/CloudFront).

# Description

Build a single-user meal planning web application that provides a connected workflow from recipe management through weekly meal planning to automated shopping list generation.

**Problem**: A home cook currently juggles multiple disconnected sources for recipes (cookbooks, websites, notes), mentally tracks weekly meals, and manually compiles shopping lists. This repetitive, error-prone process leads to wasted time, food waste, decision fatigue, and duplicate grocery purchases.

**Solution**: A single integrated tool that connects three core capabilities: (1) a recipe library for storing, browsing, and managing recipes with ingredients, preparation steps, and categorization tags; (2) a weekly meal planner presenting a 7-day by 3-meal grid where recipes can be assigned to specific day and meal slots; and (3) an automated shopping list generator that aggregates all ingredients from assigned recipes, groups them by category, and allows checking off items during shopping.

**Who benefits**: The primary user -- a home cook who plans meals and shops for groceries. By centralizing recipe storage and automating the recipe-to-meal-plan-to-shopping-list workflow, the user saves time, reduces food waste, and eliminates the cognitive overhead of weekly meal planning.

**Key considerations**: The application must come pre-seeded with starter recipes so the user can begin planning meals immediately without manual data entry. No authentication is required (single user). The system must incur no cost when idle.

**Scope**:

- Included:
  - Recipe management (create, view, edit, delete) with ingredients, steps, and tags
  - Recipe listing with tag filtering and title search
  - Weekly meal planner grid (Monday-Sunday, breakfast/lunch/dinner)
  - Week navigation (forward and backward)
  - Dashboard showing current week's meal plan overview
  - Shopping list generation from meal plan with ingredient aggregation
  - Shopping list grouped by category with check/uncheck capability
  - Pre-seeded starter recipes available on first use

- Excluded:
  - Authentication or authorization
  - Multi-user support
  - Recipe import from external URLs or websites
  - Nutritional information or calorie tracking
  - Meal plan templates or favorites
  - Pantry inventory management
  - Mobile native application
  - Offline mode
  - Recipe scaling based on servings
  - Notifications or reminders

**User Scenarios**:

1. **Primary Flow**: User browses or creates recipes, assigns them to weekly meal slots on the planner grid, generates a shopping list for the week, and checks off items while shopping at the store.
2. **Alternative Flow**: User edits existing recipes, navigates to future weeks to plan ahead, regenerates shopping lists after making meal plan changes, or filters recipes by tags before assigning them.
3. **Error Handling**: System validates required fields on recipe creation (title is mandatory), displays empty-state messages for unpopulated meal plans and shopping lists, and handles deleted recipes by clearing their associated meal plan slots.

---

## Acceptance Criteria

### Functional Requirements

#### Recipe Management

- [ ] **Create Recipe**: User can create a new recipe by providing at least a title
  - Given: The user is on the add recipe page
  - When: The user fills in a title (and optionally description, servings, prep time, cook time, tags, image URL, ingredients, and steps) and submits
  - Then: A new recipe is created and appears in the recipe list

- [ ] **View Recipe List**: All recipes are displayed in a browsable list
  - Given: One or more recipes exist in the system
  - When: The user navigates to the recipe list page
  - Then: All recipes are displayed, each showing at minimum the title, tags, and cook time

- [ ] **Filter Recipes by Tag**: Recipes can be filtered by selecting a tag
  - Given: Recipes with different tags exist in the system
  - When: The user selects a tag filter
  - Then: Only recipes that have the selected tag are displayed

- [ ] **Search Recipes by Title**: Recipes can be found by searching their titles
  - Given: Recipes exist in the system
  - When: The user enters a search term in the search field
  - Then: Only recipes whose titles contain the search term are displayed

- [ ] **View Recipe Detail**: Full recipe information is accessible
  - Given: A recipe exists in the system
  - When: The user selects a recipe from the list
  - Then: The full recipe is displayed including title, description, servings, prep time, cook time, tags, all ingredients (with name, quantity, unit), and ordered preparation steps

- [ ] **Edit Recipe**: Any recipe field can be modified
  - Given: A recipe exists in the system
  - When: The user modifies any field (including adding/removing ingredients or steps) and saves
  - Then: The changes are persisted and reflected when the recipe is viewed again

- [ ] **Delete Recipe**: Recipes can be permanently removed
  - Given: A recipe exists in the system
  - When: The user deletes the recipe
  - Then: The recipe is removed from the recipe list and is no longer accessible

- [ ] **Pre-seeded Starter Recipes**: Starter recipes are available on first use
  - Given: The application data has been initialized
  - When: The user navigates to the recipe list for the first time
  - Then: At least 5 starter recipes are available, each with complete ingredients and preparation steps

#### Meal Planning

- [ ] **View Weekly Grid**: Meal plan is displayed as a 7x3 grid
  - Given: The user navigates to the meal planner page
  - When: The page loads
  - Then: A grid is displayed with 7 days (Monday through Sunday) and 3 meal types (breakfast, lunch, dinner) per day, totaling 21 slots

- [ ] **Assign Recipe to Meal Slot**: Recipes can be placed into day/meal slots
  - Given: The user is on the meal planner and recipes exist in the system
  - When: The user assigns a recipe to a specific day and meal slot
  - Then: The recipe name appears in the selected slot and the assignment persists across page reloads

- [ ] **Remove Recipe from Meal Slot**: Assigned recipes can be cleared from slots
  - Given: A recipe is assigned to a meal slot
  - When: The user removes the recipe from that slot
  - Then: The slot becomes empty and the removal persists across page reloads

- [ ] **Navigate Between Weeks**: User can view meal plans for different weeks
  - Given: The user is viewing a meal plan for a specific week
  - When: The user navigates to the next or previous week
  - Then: The meal plan for the target week is displayed (showing assignments if any exist, or an empty grid if none)

- [ ] **Dashboard Overview**: Current week's meal plan is summarized on the dashboard
  - Given: The user has assigned recipes to the current week's meal plan
  - When: The user views the dashboard (home page)
  - Then: The current week's meal assignments are displayed as a summary with quick access to the full planner

#### Shopping List

- [ ] **Generate Shopping List**: A shopping list can be created from a week's meal plan
  - Given: At least one recipe is assigned to a meal slot for a given week
  - When: The user generates a shopping list for that week
  - Then: A list of all required ingredients from all assigned recipes is created

- [ ] **Aggregate Duplicate Ingredients**: Same ingredients from different recipes are combined
  - Given: Two or more assigned recipes contain an ingredient with the same name and compatible unit
  - When: The shopping list is generated
  - Then: That ingredient appears as a single entry with the quantities summed

- [ ] **Group Items by Category**: Shopping list items are organized by category
  - Given: A shopping list has been generated
  - When: The user views the shopping list
  - Then: Items are grouped under category headings (e.g., produce, dairy, meat, pantry)

- [ ] **Check and Uncheck Items**: Individual items can be marked as acquired
  - Given: A shopping list exists with items
  - When: The user checks or unchecks an item
  - Then: The checked/unchecked state is saved and persists across page reloads

- [ ] **Empty Meal Plan Warning**: User is informed when generating a list from an empty plan
  - Given: No recipes are assigned to a week's meal plan
  - When: The user attempts to generate a shopping list for that week
  - Then: The system displays a message indicating no recipes are assigned and no shopping list is generated

#### Validation and Error Handling

- [ ] **Recipe Title Required**: Recipes cannot be saved without a title
  - Given: The user is creating or editing a recipe
  - When: The user attempts to save without providing a title
  - Then: A validation error is displayed and the recipe is not saved

- [ ] **Deleted Recipe Clears Meal Plan**: Deleting a recipe updates affected meal plans
  - Given: A recipe is assigned to one or more meal plan slots
  - When: That recipe is deleted
  - Then: All meal plan slots that referenced the deleted recipe become empty or indicate the recipe is no longer available

### Non-Functional Requirements

- [ ] **Page Load Performance**: Each page loads and becomes interactive within 3 seconds on a standard broadband connection
- [ ] **Data Persistence**: All user-created recipes, meal plan assignments, and shopping list check states persist across browser sessions without data loss
- [ ] **Zero Idle Cost**: The application incurs no infrastructure charges when no user is actively using it

### Definition of Done

- [ ] All acceptance criteria listed above are met and verified
- [ ] All user scenarios (primary flow, alternative flows, error handling) function as described
- [ ] Pre-seeded starter recipes are present and complete on first use
- [ ] Application is deployed and accessible via a public URL
- [ ] No console errors during normal user workflows
- [ ] Tests written and passing for critical paths (recipe CRUD, meal plan assignment, shopping list generation)
- [ ] Code reviewed and merged to main branch

---

## Architecture Overview

> **References**:
> - **Skill**: `.claude/skills/meal-planner-stack/SKILL.md`
> - **Codebase Analysis**: `.specs/analysis/analysis-meal-planner.md`
> - **Design Document**: `.specs/plans/meal-planner.design.md`
> - **Scratchpad**: `.specs/scratchpad/11078736.md`

### Solution Strategy

**Architecture Pattern**: Layered Architecture (3-tier) with Clean Architecture influences -- the design specifies a clear separation between Presentation (SPA on S3/CloudFront), Application (Lambda per route behind API Gateway), and Data (DynamoDB single-table). The shared types package acts as the domain layer with zero infrastructure imports, following Clean Architecture's dependency rule. Dependencies flow inward: Infrastructure (CDK) -> Application (Lambda handlers) -> Domain (shared types).

**Approach**: Build a pnpm monorepo with 4 workspace packages (`shared`, `api`, `frontend`, `infra`). The shared package provides type safety across all layers as a single source of truth for DynamoDB row shapes, API DTOs, and key builder functions. Each Lambda handler is an independent `NodejsFunction` bundled by esbuild with the shared package inlined. The frontend is a static SPA built by TanStack Start, deployed to S3, served via CloudFront which also proxies `/api/*` to API Gateway. DynamoDB uses a single-table design with one GSI for tag-based recipe filtering. Recipe title search uses a server-side Scan with `contains` filter. Deleted recipes are handled gracefully on the read path (meal plan displays "Recipe removed") rather than cascading deletes via a second GSI.

**Clean Architecture Layers**:
- **Layer 1 (Domain)**: `@meal-planner/shared` -- entity types, key builders, domain enums (zero infrastructure imports)
- **Layer 2 (Use Cases)**: `@meal-planner/api` -- 11 Lambda handlers, one per use case (imports only from Layer 1)
- **Layer 3 (Adapters)**: `packages/frontend/app/lib/api.ts` (API client), `packages/api/src/lib/response.ts` (HTTP response adapter)
- **Layer 4 (Frameworks)**: `@meal-planner/infra` (CDK), `@meal-planner/frontend` (TanStack Start, React)

---

### Architecture Decisions

#### ADR-1: Tag Filtering via Per-Tag Index Items

**Status**: Accepted

**Context**: Recipes have multiple tags. DynamoDB GSI can only index one attribute value per item. The skill file notes a single-tag GSI limitation.

**Options**:
1. Single GSI1 value per recipe (only first tag indexed)
2. Separate tag-index items per tag per recipe in the main table
3. In-Lambda post-filtering after Scan

**Decision**: Option 2 -- Separate tag-index items. For each tag on a recipe, write a lightweight item: `PK=RECIPE#<id>, SK=TAG#<tag>, GSI1PK=TAG#<tag>, GSI1SK=RECIPE#<id>`. Query GSI1 for a tag, get recipe IDs, BatchGetItem to fetch full METADATA items.

**Consequences**:
- Write amplification: a recipe with 3 tags writes 3 extra items (~50 bytes each, minimal cost)
- Tag filtering works for any tag, not just the first
- `createRecipe` and `updateRecipe` must manage tag items in their TransactWrite
- `deleteRecipe` must delete tag items along with other recipe sub-items

---

#### ADR-2: Recipe Title Search via Scan with FilterExpression

**Status**: Accepted

**Context**: DynamoDB has no native substring/full-text search. Users need to search recipes by title.

**Options**:
1. Client-side filtering (fetch all, filter in browser)
2. Scan with DynamoDB `contains` FilterExpression on a `titleLower` attribute
3. External search service (OpenSearch, Algolia)

**Decision**: Option 2 -- Scan with `contains` FilterExpression. The `listRecipes` handler accepts `?search=<term>` and runs a Scan with `contains(titleLower, :search)`. Store a lowercase `titleLower` attribute alongside the original title for case-insensitive matching. For combined tag+search queries: query GSI1 for tag, BatchGet METADATA items, then filter by title in Lambda.

**Consequences**:
- Scan reads all METADATA items but filters server-side (efficient for <100 recipes)
- No external service dependency or cost
- Case-insensitive search via stored `titleLower` attribute
- Scales acceptably for single-user recipe collection

---

#### ADR-3: Deleted Recipe Clears Meal Plan via Client-Side Graceful Degradation

**Status**: Accepted

**Context**: When a recipe is deleted, meal plan slots referencing it become stale. The acceptance criteria require these slots to "become empty or indicate the recipe is no longer available."

**Options**:
1. Synchronous cascade: `deleteRecipe` queries all meal plans and removes stale entries (requires second GSI on recipeId)
2. DynamoDB Streams: event-driven cleanup on recipe delete
3. Client-side graceful degradation: detect missing recipes on read, show "Recipe removed"

**Decision**: Option 3 -- Client-side graceful degradation with lazy cleanup.

**Implementation**:
1. `deleteRecipe` handler deletes only recipe items (METADATA, INGREDIENT#, STEP#, TAG#)
2. Frontend meal plan view resolves recipe titles for assigned slots; if a recipeId no longer exists, the slot displays "Recipe removed" with a clear button
3. `generateShoppingList` handler silently skips recipeIds that return no ingredients (deleted recipes)
4. User clears stale slots manually via `upsertMealPlan` (setting slot to null)

**Consequences**:
- No second GSI needed, simpler DynamoDB schema
- Delete operation is fast (only recipe items deleted)
- Stale entries persist until user views the meal plan and clears them (acceptable for single-user)
- `generateShoppingList` must be resilient to missing recipes

---

#### ADR-4: Test Strategy with Vitest

**Status**: Accepted

**Context**: The definition of done requires "Tests written and passing for critical paths." A testing framework must be chosen.

**Options**:
1. Jest (most common, heavier setup)
2. Vitest (Vite-native, faster, shares config with TanStack Start)
3. No tests (unacceptable per DoD)

**Decision**: Vitest for all packages. Three test layers:

| Layer | Scope | Location |
|-------|-------|----------|
| Unit | Key builder functions | `packages/shared/src/db/keys.test.ts` |
| Unit | Shopping list aggregation algorithm | `packages/api/src/handlers/generateShoppingList.test.ts` |
| Unit | Week ID utilities | `packages/frontend/app/lib/week.test.ts` |
| Integration | Lambda handlers against DynamoDB Local (docker) | `packages/api/src/__tests__/integration/` |

**Consequences**:
- Single test framework across monorepo; Vite-native (shares config/transforms with frontend)
- DynamoDB Local (via docker) required for integration tests
- E2E testing deferred to manual verification against deployed stack

---

### Architecture Decomposition

| Component | Layer | Responsibility | Dependencies |
|-----------|-------|---------------|--------------|
| `@meal-planner/shared` | Domain | DynamoDB types, API DTOs, key builders, DB client, seed data | `@aws-sdk/lib-dynamodb` |
| `@meal-planner/api` | Application | 11 Lambda handlers: recipe CRUD, meal planning, shopping list generation | `@meal-planner/shared` |
| `@meal-planner/frontend` | Presentation | TanStack Start SPA: 7 pages, 6 components, API client, TanStack Query state | `@meal-planner/shared` (types), `@tanstack/*`, `react`, `date-fns` |
| `@meal-planner/infra` | Infrastructure | CDK stack: DynamoDB, API Gateway, Lambda, S3, CloudFront | `aws-cdk-lib`, `constructs` |

```
Browser ──► CloudFront CDN
               │
     ┌─────────┼──────────┐
     │ /*      │ /api/*   │
     ▼         │          ▼
 S3 Bucket     │    API Gateway HTTP API
 (SPA static)  │          │
               │    ┌─────┼─────┐
               │    ▼     ▼     ▼
               │  Lambda Lambda Lambda ... (11 handlers)
               │    │     │     │
               │    └─────┼─────┘
               │          ▼
               │    DynamoDB (single table + GSI1)
               │
@meal-planner/shared ◄─── types + keys + DB client
  (bundled into each Lambda and frontend at build time)
```

---

### Building Block View

```
┌──────────────────────────────────────────────────────────────────┐
│                     @meal-planner/infra                          │
│  ┌─────────────┐  ┌─────────────────┐  ┌──────────────────┐    │
│  │  Database    │  │      API        │  │    Frontend       │    │
│  │  Construct   │  │   Construct     │  │   Construct       │    │
│  │             │  │                 │  │                  │    │
│  │ TableV2     │  │ HttpApi         │  │ S3 Bucket        │    │
│  │ + GSI1      │──│ 11x NodejsFn   │  │ CloudFront       │    │
│  │             │  │ LambdaInteg.   │──│ BucketDeployment │    │
│  └─────────────┘  └─────────────────┘  └──────────────────┘    │
└──────────────────────────────────────────────────────────────────┘
         │                   │                      │
         ▼                   ▼                      ▼
┌─────────────────┐ ┌──────────────────┐ ┌────────────────────┐
│   DynamoDB      │ │  @meal-planner/  │ │ @meal-planner/     │
│   (runtime)     │ │  api             │ │ frontend           │
│                 │ │                  │ │                    │
│ Single table    │ │ 11 Lambda       │ │ TanStack Start SPA │
│ PK/SK + GSI1   │ │ handlers         │ │ 7 pages            │
│                 │ │                  │ │ 6 components       │
└─────────────────┘ └────────┬─────────┘ └────────┬───────────┘
                             │                     │
                             └──────────┬──────────┘
                                        ▼
                             ┌────────────────────┐
                             │ @meal-planner/      │
                             │ shared              │
                             │                    │
                             │ Types + Keys + DB  │
                             │ (bundled at build) │
                             └────────────────────┘
```

---

### Runtime Scenarios

**Scenario: Recipe Delete with Stale Meal Plan**

```
User ──► DELETE /api/recipes/:id ──► deleteRecipe Lambda ──► DynamoDB BatchDelete
              │                                                (RECIPE# items only)
              ▼
         TanStack Query invalidates ['recipes'], ['meal-plan']
              │
              ▼
         Next meal plan load: getMealPlan returns slot with stale recipeId
              │
              ▼
         Frontend resolves recipe titles: missing ID returns null
              │
              ▼
         UI shows "Recipe removed" ──► User clicks clear ──► upsertMealPlan(null)
```

**Scenario: Shopping List Generation**

```
User ──► POST /api/meal-plans/:weekId/shopping-list
              │
         Step 1: Query MEALPLAN#<weekId> ──► [slot1, slot2, ..., slotN]
              │
         Step 2: Deduplicate recipeIds ──► [id1, id2, ..., idM]
              │
         Step 3: For each id: Query RECIPE#<id> INGREDIENT#*
                 (skip missing recipeIds -- deleted recipes)
              │
         Step 4: Aggregate by (name.lower, unit.lower) ──► sum quantities
              │
         Step 5: Delete old SHOPLIST#<weekId> items (if regenerating)
              │
         Step 6: BatchWrite SHOPLIST#<weekId> ITEM#<name> for each aggregate
              │
              ▼
         Return ShoppingListDTO (grouped by category)
```

---

### Data Model

```
DynamoDB Single Table: MealPlannerTable
Billing: On-Demand (PAY_PER_REQUEST)
GSI1: GSI1PK (String) + GSI1SK (String), Projection: ALL

Entity: RecipeMetadata
├── PK: "RECIPE#<uuid>"
├── SK: "METADATA"
├── title: string (required)
├── titleLower: string (lowercase, for search)
├── description: string
├── servings: number
├── prepTime: number (minutes)
├── cookTime: number (minutes)
├── tags: string[] (denormalized for display)
├── imageUrl: string (optional)
├── createdAt: string (ISO 8601)
└── updatedAt: string (ISO 8601)

Entity: Ingredient
├── PK: "RECIPE#<uuid>"
├── SK: "INGREDIENT#001" (zero-padded index)
├── name: string
├── quantity: number
├── unit: string
└── category: string (produce | dairy | meat | pantry | bakery | frozen | beverages | other)

Entity: Step
├── PK: "RECIPE#<uuid>"
├── SK: "STEP#001" (zero-padded index)
├── order: number
└── instruction: string

Entity: TagIndex (one item per tag per recipe)
├── PK: "RECIPE#<uuid>"
├── SK: "TAG#<tagName>"
├── GSI1PK: "TAG#<tagName>"
└── GSI1SK: "RECIPE#<uuid>"

Entity: MealPlanEntry
├── PK: "MEALPLAN#<weekId>" (e.g., "MEALPLAN#2026-W10")
├── SK: "<day>#<meal>" (e.g., "mon#breakfast")
└── recipeId: string (uuid)

Entity: ShoppingListItem
├── PK: "SHOPLIST#<weekId>"
├── SK: "ITEM#<normalized-name>"
├── name: string (display name)
├── quantity: number
├── unit: string
├── checked: boolean (default false)
└── category: string
```

---

### API Contracts

| Method | Route | Handler | Request | Response |
|--------|-------|---------|---------|----------|
| `GET` | `/api/recipes?tag=&search=` | `listRecipes` | Query params | `RecipeDTO[]` |
| `POST` | `/api/recipes` | `createRecipe` | `CreateRecipeRequest` | `RecipeDTO` (201) |
| `GET` | `/api/recipes/:id` | `getRecipe` | Path param | `RecipeDTO` (full) |
| `PUT` | `/api/recipes/:id` | `updateRecipe` | `UpdateRecipeRequest` | `RecipeDTO` |
| `DELETE` | `/api/recipes/:id` | `deleteRecipe` | Path param | 204 No Content |
| `GET` | `/api/meal-plans/:weekId` | `getMealPlan` | Path param | `MealPlanDTO` |
| `PUT` | `/api/meal-plans/:weekId` | `upsertMealPlan` | `UpsertMealPlanRequest` | `MealPlanDTO` |
| `POST` | `/api/meal-plans/:weekId/shopping-list` | `generateShoppingList` | Path param | `ShoppingListDTO` |
| `GET` | `/api/shopping-lists/:weekId` | `getShoppingList` | Path param | `ShoppingListDTO` |
| `PATCH` | `/api/shopping-lists/:weekId/items/:name` | `toggleShoppingItem` | `{ checked: boolean }` | `ShoppingItemDTO` |
| `POST` | `/api/seed` | `seedRecipes` | None | `{ seeded: number }` (201) |

**Key Types**:
- `RecipeDTO`: `{ id, title, description, servings, prepTime, cookTime, tags[], imageUrl?, ingredients[], steps[] }`
- `CreateRecipeRequest`: `{ title, description?, servings?, prepTime?, cookTime?, tags?, imageUrl?, ingredients?, steps? }`
- `MealPlanDTO`: `{ weekId, slots: { day, meal, recipeId | null }[] }`
- `UpsertMealPlanRequest`: `{ slots: { day, meal, recipeId | null }[] }`
- `ShoppingListDTO`: `{ weekId, items: { name, quantity, unit, checked, category }[], generatedAt }`
- `Day`: `'mon' | 'tue' | 'wed' | 'thu' | 'fri' | 'sat' | 'sun'`
- `Meal`: `'breakfast' | 'lunch' | 'dinner'`

---

### Expected Changes

```
/ (repo root)
├── package.json                              # NEW: workspace root
├── pnpm-workspace.yaml                       # NEW: pnpm workspace config
├── tsconfig.base.json                        # NEW: shared strict TS config
├── .eslintrc.json                            # NEW: ESLint config
├── .prettierrc                               # NEW: Prettier config
│
├── packages/shared/
│   ├── package.json                          # NEW: @meal-planner/shared
│   ├── tsconfig.json                         # NEW: extends base
│   └── src/
│       ├── index.ts                          # NEW: barrel re-exports
│       ├── types/
│       │   ├── index.ts                      # NEW: DynamoDB row types, domain enums
│       │   └── api.ts                        # NEW: API request/response DTOs
│       ├── db/
│       │   ├── client.ts                     # NEW: DynamoDB DocumentClient factory
│       │   └── keys.ts                       # NEW: PK/SK key builder functions
│       └── fixtures/
│           └── seed.json                     # NEW: 5-10 starter recipes
│
├── packages/api/
│   ├── package.json                          # NEW: @meal-planner/api
│   ├── tsconfig.json                         # NEW: extends base
│   └── src/
│       ├── handlers/
│       │   ├── listRecipes.ts                # NEW: GET /api/recipes (?tag=, ?search=)
│       │   ├── createRecipe.ts               # NEW: POST /api/recipes
│       │   ├── getRecipe.ts                  # NEW: GET /api/recipes/:id
│       │   ├── updateRecipe.ts               # NEW: PUT /api/recipes/:id
│       │   ├── deleteRecipe.ts               # NEW: DELETE /api/recipes/:id
│       │   ├── getMealPlan.ts                # NEW: GET /api/meal-plans/:weekId
│       │   ├── upsertMealPlan.ts             # NEW: PUT /api/meal-plans/:weekId
│       │   ├── generateShoppingList.ts       # NEW: POST /api/meal-plans/:weekId/shopping-list
│       │   ├── getShoppingList.ts            # NEW: GET /api/shopping-lists/:weekId
│       │   ├── toggleShoppingItem.ts         # NEW: PATCH /api/shopping-lists/:weekId/items/:name
│       │   └── seedRecipes.ts                # NEW: POST /api/seed
│       └── lib/
│           ├── response.ts                   # NEW: HTTP response helpers
│           └── errors.ts                     # NEW: AppError class + handler wrapper
│
├── packages/frontend/
│   ├── package.json                          # NEW: @meal-planner/frontend
│   ├── tsconfig.json                         # NEW: extends base + jsx
│   ├── app.config.ts                         # NEW: TanStack Start static preset + Vite proxy
│   ├── public/
│   │   └── favicon.ico                       # NEW: app icon
│   └── app/
│       ├── root.tsx                          # NEW: root layout + QueryClientProvider
│       ├── routes/
│       │   ├── index.tsx                     # NEW: Dashboard (/)
│       │   ├── recipes/
│       │   │   ├── index.tsx                 # NEW: Recipe List (/recipes)
│       │   │   ├── new.tsx                   # NEW: Add Recipe (/recipes/new)
│       │   │   └── $id/
│       │   │       ├── index.tsx             # NEW: Recipe Detail (/recipes/$id)
│       │   │       └── edit.tsx              # NEW: Edit Recipe (/recipes/$id/edit)
│       │   ├── meal-plan.tsx                 # NEW: Weekly Planner (/meal-plan)
│       │   └── shopping-list.tsx             # NEW: Shopping List (/shopping-list)
│       ├── components/
│       │   ├── RecipeCard/
│       │   │   ├── RecipeCard.tsx            # NEW: card with title, tags, cook time
│       │   │   └── RecipeCard.module.css     # NEW
│       │   ├── RecipeForm/
│       │   │   ├── RecipeForm.tsx            # NEW: dynamic ingredient/step rows
│       │   │   └── RecipeForm.module.css     # NEW
│       │   ├── WeeklyGrid/
│       │   │   ├── WeeklyGrid.tsx            # NEW: 7x3 meal assignment grid
│       │   │   └── WeeklyGrid.module.css     # NEW
│       │   ├── ShoppingList/
│       │   │   ├── ShoppingList.tsx          # NEW: grouped checkable items
│       │   │   └── ShoppingList.module.css   # NEW
│       │   ├── TagFilter/
│       │   │   ├── TagFilter.tsx             # NEW: clickable tag chips
│       │   │   └── TagFilter.module.css      # NEW
│       │   └── Layout/
│       │       ├── Layout.tsx                # NEW: app shell with nav
│       │       └── Layout.module.css         # NEW
│       ├── lib/
│       │   ├── api.ts                        # NEW: typed fetch wrapper (11 API functions)
│       │   ├── queryKeys.ts                  # NEW: TanStack Query key factory
│       │   └── week.ts                       # NEW: ISO week ID helpers (date-fns)
│       └── styles/
│           └── global.css                    # NEW: CSS reset + custom properties
│
└── packages/infra/
    ├── package.json                          # NEW: @meal-planner/infra
    ├── tsconfig.json                         # NEW: extends base
    ├── cdk.json                              # NEW: CDK app config
    ├── bin/
    │   └── app.ts                            # NEW: CDK app entry
    └── lib/
        ├── meal-planner-stack.ts             # NEW: main stack (wires constructs)
        └── constructs/
            ├── database.ts                   # NEW: DynamoDB TableV2 + GSI1
            ├── api.ts                        # NEW: HttpApi + 11 Lambdas
            └── frontend.ts                   # NEW: S3 + CloudFront + deploy
```

**Total**: ~80 new files across 4 packages + workspace root. Zero files modified or deleted (greenfield project).

---

### Build Sequence

**Phase 1: Foundation** (no AWS deployment)
1. Initialize monorepo root: `package.json`, `pnpm-workspace.yaml`, `tsconfig.base.json`
2. Create `packages/shared`: types (DynamoDB rows, API DTOs, enums), key builders, DB client factory
3. Write unit tests for key builders (`packages/shared/src/db/keys.test.ts`)
4. Create `seed.json` fixture with 5+ complete recipes

**Phase 2: API Handlers** (testable locally with DynamoDB Local)
- Dependencies: Phase 1 complete
1. Create `packages/api`: `package.json`, `tsconfig.json`
2. Implement response helpers (`lib/response.ts`, `lib/errors.ts`)
3. Implement recipe CRUD handlers: `createRecipe`, `getRecipe`, `listRecipes`, `updateRecipe`, `deleteRecipe`
4. Implement meal plan handlers: `getMealPlan`, `upsertMealPlan`
5. Implement shopping list handlers: `generateShoppingList`, `getShoppingList`, `toggleShoppingItem`
6. Implement `seedRecipes` handler
7. Write unit tests for `generateShoppingList` aggregation logic
8. Write integration tests against DynamoDB Local for critical handlers

**Phase 3: Infrastructure** (deploy backend)
- Dependencies: Phase 1 and Phase 2 complete
1. Create `packages/infra`: `package.json`, `tsconfig.json`, `cdk.json`
2. Implement `DatabaseConstruct` (DynamoDB TableV2 + GSI1)
3. Implement `ApiConstruct` (HttpApi + 11 NodejsFunction + routes + CORS)
4. Run `cdk synth` to validate CloudFormation template
5. Deploy backend: `cdk deploy` (DynamoDB + API Gateway + Lambda)
6. Test API routes with curl against deployed API Gateway URL
7. Run seed endpoint: `POST /api/seed`

**Phase 4: Frontend** (local development against deployed API)
- Dependencies: Phase 3 deployed (need API URL for Vite proxy)
1. Create `packages/frontend`: `package.json`, `tsconfig.json`, `app.config.ts`
2. Set up TanStack Start (static preset), TanStack Router, TanStack Query
3. Implement Layout component and global styles
4. Implement recipe pages: list, detail, new, edit (with RecipeCard, RecipeForm, TagFilter)
5. Implement meal plan page (WeeklyGrid component)
6. Implement shopping list page (ShoppingList component)
7. Implement dashboard (current week overview)
8. Implement `api.ts`, `queryKeys.ts`, `week.ts`
9. Test locally with Vite dev proxy pointing to deployed API

**Phase 5: Full Stack Deployment**
- Dependencies: Phase 3 and Phase 4 complete
1. Implement `FrontendConstruct` (S3 + CloudFront + BucketDeployment)
2. Update `MealPlannerStack` to wire all constructs and add CfnOutputs
3. Build frontend: `pnpm --filter @meal-planner/frontend build`
4. Deploy full stack: `cdk deploy`
5. Verify CloudFront serves SPA and routes `/api/*` to API Gateway
6. Run smoke test on production URL

---

### Trade-offs

| Trade-off | Downside Accepted | Benefit Gained |
|-----------|-------------------|----------------|
| Scan for unfiltered recipe list | Reads all METADATA items (~100 max) | No second GSI needed; simple implementation |
| No cascade on recipe delete | Stale meal plan entries persist until user clears them | Simpler schema (no GSI2); fast delete; graceful UX |
| Cold starts per Lambda | 100-400ms latency on first call per route | Independent scaling; smaller bundles; granular IAM |
| No unit conversion in aggregation | "200g flour" and "1 cup flour" appear separately | Avoids complex unit conversion logic; accurate for consistent recipes |
| DynamoDB `contains` for search | Full Scan on search (efficient at <100 items) | No external search service; server-side filtering |
| Per-tag index items | Write amplification (3 extra items for 3 tags) | Any tag is searchable via GSI1; standard DynamoDB sparse index pattern |

---


## Implementation Process

> **Scratchpad**: `.specs/scratchpad/d0ad3c23.md`

You MUST launch for each step a separate agent, instead of performing all steps yourself. And for each step marked as parallel, you MUST launch separate agents in parallel.

**CRITICAL:** For each agent you MUST:
1. Use the **Agent** type specified in the step (e.g., `haiku`, `sonnet`, `sdd:developer`)
2. Provide path to task file and prompt which step to implement
3. Require agent to implement exactly that step, not more, not less, not other steps

### Implementation Strategy

**Approach**: Bottom-Up (Building-Blocks-First)

**Rationale**: This is a greenfield monorepo with a layered architecture where complexity concentrates in the data layer (DynamoDB single-table design, key patterns, GSI, transactions) and Lambda handler business logic (shopping list aggregation, tag filtering). The frontend is a standard CRUD SPA consuming well-defined API contracts. Building bottom-up enables:

- Establishing the type-safe foundation first (shared package) so all downstream layers share a single source of truth
- Building and testing Lambda handlers against DynamoDB Local before any AWS deployment
- Deploying and validating the backend independently before frontend development
- Building the frontend against a known-good, deployed API

### Parallelization Overview

```
Step 1 (Monorepo Setup) [haiku]
    |
    +------------------+------------------+
    |                  |                  |
    v                  v                  v
Step 2              Step 3             Step 4
(Shared Package)  (API Helpers)   (Frontend Scaffold)
[sdd:developer]   [sdd:developer]  [sdd:developer]
    |                  |                  |
    +--------+---------+                  |
             |                            |
    +--------+--------+                   |
    |        |        |                   |
    v        v        v                   |
Step 5    Step 6   Step 7                 |
(Recipe  (Seed   (Meal Plan)              |
 CRUD)   Handler)                         |
[sdd:developer][sdd:developer][sdd:developer]
    |        |        |                   |
    |        |        v                   |
    |        |     Step 8                 |
    |        |  (Shopping List)           |
    |        |  [sdd:developer]           |
    |        |        |                   |
    +--------+--------+--------+          |
             |                            |
             v                            |
          Step 9                          |
       (CDK Infra)                        |
         [opus]                           |
             |                            |
             v                            |
          Step 10                         |
      (Backend Deploy)                    |
         [opus]                           |
             |                            |
             +----------+-----------------+
                        |
                        v
                     Step 11
                (Frontend Lib + Layout)
                   [sdd:developer]
                        |
      +-----------------+-----------------+
      |                 |                 |
      v                 v                 v
   Step 12           Step 14          Step 15
(Recipe Pages)  (Shopping List)    (Dashboard)
[sdd:developer]  [sdd:developer]  [sdd:developer]
      |                 |                 |
      v                 |                 |
   Step 13              |                 |
(Meal Plan Page)        |                 |
[sdd:developer]         |                 |
      |                 |                 |
      +--------+--------+-----------------+
               |
               v
            Step 16
     (Full Stack Deploy)
           [opus]
```

### Dependency Graph

```
Level 0 (no deps):  [Step 1]
                       |
Level 1:    [Step 1] --+---> [Step 2] (shared package)
                       +---> [Step 3] (API helpers)          ** PARALLEL **
                       +---> [Step 4] (frontend scaffold)    ** PARALLEL **
                       |
Level 2:  [Step 2,3] --+---> [Step 5] (recipe handlers)
                       +---> [Step 6] (seed handler)         ** PARALLEL **
                       +---> [Step 7] (meal plan handlers)   ** PARALLEL **
                       |
Level 3:  [Step 2,3,7] ----> [Step 8] (shopping list handlers)
          [Step 5-8] ------> [Step 9] (CDK constructs)
                       |
Level 4:  [Step 9] ---------> [Step 10] (backend deploy)
                       |
Level 5:  [Step 4,10] ------> [Step 11] (frontend lib + layout)
                       |
Level 6:  [Step 11] ---+---> [Step 12] (recipe pages)
                       +---> [Step 14] (shopping list page)  ** PARALLEL **
                       +---> [Step 15] (dashboard)           ** PARALLEL **
                       |
Level 7:  [Step 11,12] ----> [Step 13] (meal plan page)
                       |
Level 8:  [Step 9,12-15] --> [Step 16] (full stack deploy)
```

---

### Step 1: Monorepo Workspace Setup

**Model:** haiku
**Agent:** haiku
**Depends on:** None
**Parallel with:** None (first step)

**Phase**: Setup | **Complexity**: S | **Uncertainty**: Low

**Goal**: Initialize the pnpm monorepo workspace with shared TypeScript configuration and developer tooling so all four packages can be developed in a unified workspace.

#### Expected Output

- `package.json` (workspace root with scripts and workspaces declaration)
- `pnpm-workspace.yaml` (pnpm workspace config)
- `tsconfig.base.json` (shared strict TypeScript config)
- `.eslintrc.json` (ESLint config)
- `.prettierrc` (Prettier config)

#### Success Criteria

- [ ] `pnpm install` runs without errors from repo root
- [ ] `tsconfig.base.json` has `strict: true`, `target: "ES2022"`, `module: "ESNext"`
- [ ] `pnpm-workspace.yaml` declares `packages: ["packages/*"]`
- [ ] Root `package.json` has `"private": true` and workspace scripts

#### Verification

**Level:** ❌ NOT NEEDED
**Rationale:** Standard monorepo boilerplate configuration files. Success is binary -- files exist and `pnpm install` succeeds or fails. No judgment needed.

#### Subtasks

- [ ] Create root `package.json` with workspaces config and dev scripts
- [ ] Create `pnpm-workspace.yaml` with `packages: ["packages/*"]`
- [ ] Create `tsconfig.base.json` with strict TypeScript settings
- [ ] Create `.eslintrc.json` with TypeScript rules
- [ ] Create `.prettierrc` with formatting config
- [ ] Run `pnpm install` to verify workspace initializes

#### Definition of Done

- [ ] All config files exist and are valid
- [ ] `pnpm install` completes without errors

**Blockers**: None
**Risks**: None (standard boilerplate)
**Dependencies**: None
**Integration Points**: All subsequent steps depend on this workspace

---

### Step 2: Shared Package -- Types, Keys, DB Client, Seed Data

**Model:** opus
**Agent:** sdd:developer
**Depends on:** Step 1
**Parallel with:** Steps 3, 4

**Phase**: Setup | **Complexity**: M | **Uncertainty**: Low

**Goal**: Create the `@meal-planner/shared` package as the single source of truth for DynamoDB row types, API DTOs, domain enums, PK/SK key builder functions, DynamoDB DocumentClient factory, and pre-seeded recipe fixture data.

#### Expected Output

- `packages/shared/package.json`
- `packages/shared/tsconfig.json`
- `packages/shared/src/index.ts` (barrel re-exports)
- `packages/shared/src/types/index.ts` (DynamoDB row types, domain enums)
- `packages/shared/src/types/api.ts` (API request/response DTOs)
- `packages/shared/src/db/keys.ts` (PK/SK builder functions)
- `packages/shared/src/db/keys.test.ts` (unit tests)
- `packages/shared/src/db/client.ts` (DynamoDBDocumentClient factory)
- `packages/shared/src/fixtures/seed.json` (5+ starter recipes)

#### Success Criteria

- [ ] `RecipeMetadataItem`, `IngredientItem`, `StepItem`, `MealPlanItem`, `ShoppingListItem` interfaces defined in `packages/shared/src/types/index.ts`
- [ ] `RecipeDTO`, `CreateRecipeRequest`, `UpdateRecipeRequest`, `MealPlanDTO`, `UpsertMealPlanRequest`, `ShoppingListDTO` types defined in `packages/shared/src/types/api.ts`
- [ ] `Day` (`'mon'|'tue'|...|'sun'`) and `Meal` (`'breakfast'|'lunch'|'dinner'`) type unions exported
- [ ] Key builder `keys.recipe(id)` returns `{ PK: 'RECIPE#<id>', SK: 'METADATA' }`
- [ ] Key builder `keys.ingredient(recipeId, idx)` returns `{ PK: 'RECIPE#<id>', SK: 'INGREDIENT#001' }`
- [ ] Key builder `keys.step(recipeId, idx)` returns `{ PK: 'RECIPE#<id>', SK: 'STEP#001' }`
- [ ] Key builder `keys.tag(recipeId, tag)` returns `{ PK: 'RECIPE#<id>', SK: 'TAG#<tag>', GSI1PK: 'TAG#<tag>', GSI1SK: 'RECIPE#<id>' }`
- [ ] Key builder `keys.mealPlanEntry(weekId, day, meal)` returns correct PK/SK
- [ ] Key builder `keys.shoppingItem(weekId, name)` returns correct PK/SK
- [ ] DB client factory creates `DynamoDBDocumentClient` from `TABLE_NAME` env var
- [ ] `seed.json` contains at least 5 complete recipes each with title, description, ingredients (with name, quantity, unit, category), and steps
- [ ] Unit tests pass: `pnpm --filter @meal-planner/shared test`
- [ ] Package compiles: `pnpm --filter @meal-planner/shared build`

#### Verification

**Level:** ✅ CRITICAL - Panel of 2 Judges with Aggregated Voting
**Artifact:** `packages/shared/src/`
**Threshold:** 4.0/5.0

**Rubric:**

| Criterion | Weight | Description |
|-----------|--------|-------------|
| Type Completeness | 0.25 | All DynamoDB row types (RecipeMetadataItem, IngredientItem, StepItem, MealPlanItem, ShoppingListItem), API DTOs (RecipeDTO, CreateRecipeRequest, UpdateRecipeRequest, MealPlanDTO, UpsertMealPlanRequest, ShoppingListDTO), and Day/Meal enums defined matching data model specification |
| Key Builder Correctness | 0.30 | Key builders produce exact PK/SK/GSI patterns matching data model (RECIPE#, INGREDIENT#001, STEP#001, TAG#, MEALPLAN#, SHOPLIST#, ITEM#) with correct zero-padding and GSI1 keys for tags |
| Test Coverage | 0.20 | Unit tests verify all key builder functions (recipe, ingredient, step, tag, mealPlanEntry, shoppingItem) with expected output assertions |
| Seed Data Quality | 0.15 | seed.json contains at least 5 complete recipes each with title, description, ingredients (with name, quantity, unit, category), and ordered steps |
| Code Quality | 0.10 | Barrel re-exports in index.ts, clean separation of types/ vs db/ vs fixtures/, follows project conventions |

#### Subtasks

- [ ] Create `packages/shared/package.json` with name `@meal-planner/shared`, dependencies on `@aws-sdk/lib-dynamodb`, `@aws-sdk/client-dynamodb`, and devDependencies on `vitest`, `typescript`
- [ ] Create `packages/shared/tsconfig.json` extending `../../tsconfig.base.json`
- [ ] Create `packages/shared/src/types/index.ts` with all DynamoDB row interfaces and `Day`/`Meal` enums
- [ ] Create `packages/shared/src/types/api.ts` with all API request/response DTO types
- [ ] Create `packages/shared/src/db/keys.ts` with PK/SK builder functions for all entities
- [ ] Create `packages/shared/src/db/keys.test.ts` with unit tests verifying key patterns
- [ ] Create `packages/shared/src/db/client.ts` with `DynamoDBDocumentClient` factory
- [ ] Create `packages/shared/src/fixtures/seed.json` with 5+ starter recipes (complete data)
- [ ] Create `packages/shared/src/index.ts` with barrel re-exports
- [ ] Add vitest config to `packages/shared/package.json` or `vitest.config.ts`
- [ ] Verify all tests pass and package compiles

#### Definition of Done

- [ ] All types, keys, client, and seed data files exist
- [ ] Unit tests for key builders pass
- [ ] Package compiles without errors

**Blockers**: Step 1 (workspace setup must exist)
**Risks**: Low -- data model is fully specified in architecture
**Dependencies**: Step 1
**Integration Points**: Consumed by `@meal-planner/api` (types + keys + client) and `@meal-planner/frontend` (types only)

---

### Step 3: API Package Setup -- Response Helpers and Error Handler

**Model:** sonnet
**Agent:** sdd:developer
**Depends on:** Step 1
**Parallel with:** Steps 2, 4

**Phase**: Foundation | **Complexity**: S | **Uncertainty**: Low

**Goal**: Create the `@meal-planner/api` package with HTTP response helper functions and a reusable error handler wrapper for Lambda functions, providing consistent API response formatting across all 11 handlers.

#### Expected Output

- `packages/api/package.json`
- `packages/api/tsconfig.json`
- `packages/api/src/lib/response.ts` (HTTP response helpers)
- `packages/api/src/lib/errors.ts` (AppError class + handler wrapper)

#### Success Criteria

- [ ] `response.ts` exports `ok(body)`, `created(body)`, `notFound(msg)`, `badRequest(msg)` functions each returning `APIGatewayProxyResultV2` with correct status code and JSON body
- [ ] `errors.ts` exports `AppError` class with `statusCode` and `message` properties
- [ ] `errors.ts` exports `withErrorHandler(handler)` wrapper that catches errors and returns appropriate HTTP responses
- [ ] Package compiles: `pnpm --filter @meal-planner/api build`

#### Verification

**Level:** ✅ Single Judge
**Artifact:** `packages/api/src/lib/`
**Threshold:** 4.0/5.0

**Rubric:**

| Criterion | Weight | Description |
|-----------|--------|-------------|
| API Contract Correctness | 0.35 | ok(body) returns 200, created(body) returns 201, notFound(msg) returns 404, badRequest(msg) returns 400; all with JSON Content-Type and properly serialized body |
| Error Handler Robustness | 0.30 | withErrorHandler wrapper catches AppError (returns its statusCode + message) and generic/unknown errors (returns 500 with generic message) |
| Type Safety | 0.20 | Functions return APIGatewayProxyResultV2, AppError class has statusCode and message properties with proper typing |
| Code Quality | 0.15 | Clean module structure, consistent patterns across response helpers, proper exports |

#### Subtasks

- [ ] Create `packages/api/package.json` with name `@meal-planner/api`, dependency on `@meal-planner/shared`, and devDependencies on `@types/aws-lambda`, `typescript`, `vitest`
- [ ] Create `packages/api/tsconfig.json` extending `../../tsconfig.base.json`
- [ ] Create `packages/api/src/lib/response.ts` with `ok()`, `created()`, `notFound()`, `badRequest()` helpers
- [ ] Create `packages/api/src/lib/errors.ts` with `AppError` class and `withErrorHandler()` wrapper
- [ ] Verify package compiles without errors

#### Definition of Done

- [ ] Response helpers return correct status codes and Content-Type headers
- [ ] Error handler wrapper catches `AppError` and generic errors
- [ ] Package compiles

**Blockers**: Step 1 (workspace setup must exist)
**Risks**: None (straightforward utility code)
**Dependencies**: Step 1
**Integration Points**: All 11 Lambda handlers will import from these modules

---

### Step 4: Frontend Package Scaffolding

**Model:** sonnet
**Agent:** sdd:developer
**Depends on:** Step 1
**Parallel with:** Steps 2, 3

**Phase**: Foundation | **Complexity**: M | **Uncertainty**: Medium

**Goal**: Scaffold the `@meal-planner/frontend` package with TanStack Start (static SPA preset), TanStack Router (file-based routing), TanStack Query (server state management), CSS Modules configuration, and placeholder route files.

#### Expected Output

- `packages/frontend/package.json`
- `packages/frontend/tsconfig.json`
- `packages/frontend/app.config.ts` (TanStack Start config with static preset + CSS Modules)
- `packages/frontend/app/root.tsx` (root layout with QueryClientProvider)
- `packages/frontend/app/routes/` (placeholder route files for all 7 pages)
- `packages/frontend/app/styles/global.css` (CSS reset + custom properties)
- `packages/frontend/public/favicon.ico`

#### Success Criteria

- [ ] `pnpm --filter @meal-planner/frontend dev` starts a Vite dev server without errors
- [ ] `app.config.ts` sets `server.preset` to `'static'`
- [ ] `app.config.ts` configures CSS Modules with `localsConvention: 'camelCase'`
- [ ] Root layout renders `QueryClientProvider` wrapping `Outlet`
- [ ] File-based routing recognizes `routes/` directory (verified by navigating to `/recipes` in dev)
- [ ] `pnpm --filter @meal-planner/frontend build` produces static output (verify output directory path)
- [ ] Placeholder routes render basic text to confirm routing works

#### Verification

**Level:** ✅ Single Judge
**Artifact:** `packages/frontend/`
**Threshold:** 4.0/5.0

**Rubric:**

| Criterion | Weight | Description |
|-----------|--------|-------------|
| TanStack Start Config | 0.30 | app.config.ts has server.preset set to 'static', CSS Modules configured with localsConvention: 'camelCase', correct framework setup |
| Routing Setup | 0.25 | All 7 route placeholder files exist in correct directory paths (routes/index.tsx, routes/recipes/index.tsx, routes/recipes/new.tsx, routes/recipes/$id/index.tsx, routes/recipes/$id/edit.tsx, routes/meal-plan.tsx, routes/shopping-list.tsx) |
| Root Layout | 0.20 | root.tsx renders QueryClientProvider wrapping Outlet/children with ReactQueryDevtools |
| Package Config | 0.15 | package.json has correct dependencies (@tanstack/start, @tanstack/react-router, @tanstack/react-query, react, date-fns, @meal-planner/shared) |
| Build Verification | 0.10 | Dev server starts without errors, build produces static output, output directory path documented |

#### Subtasks

- [ ] Create `packages/frontend/package.json` with dependencies: `@tanstack/start`, `@tanstack/react-router`, `@tanstack/react-query`, `@tanstack/react-query-devtools`, `@meal-planner/shared`, `react`, `react-dom`, `date-fns`
- [ ] Create `packages/frontend/tsconfig.json` extending `../../tsconfig.base.json` with `jsx: "react-jsx"`
- [ ] Create `packages/frontend/app.config.ts` with static preset and CSS Modules camelCase config
- [ ] Create `packages/frontend/app/root.tsx` with `QueryClientProvider`, `Outlet`, and `ReactQueryDevtools`
- [ ] Create placeholder route files: `routes/index.tsx`, `routes/recipes/index.tsx`, `routes/recipes/new.tsx`, `routes/recipes/$id/index.tsx`, `routes/recipes/$id/edit.tsx`, `routes/meal-plan.tsx`, `routes/shopping-list.tsx`
- [ ] Create `packages/frontend/app/styles/global.css` with CSS reset and custom properties (color tokens, spacing, typography)
- [ ] Create `packages/frontend/public/favicon.ico` (placeholder)
- [ ] Verify dev server starts and placeholder routes render
- [ ] Run `pnpm --filter @meal-planner/frontend build` and document actual output directory path

#### Definition of Done

- [ ] Dev server starts and routes are accessible
- [ ] Build produces static output
- [ ] CSS Modules configured and working

**Blockers**: Step 1 (workspace setup)
**Risks**:
- Medium: TanStack Start static output path may be `dist/client/` or `.output/public/` depending on version. **Mitigation**: verify after first build; update CDK BucketDeployment source path accordingly.
- Low: TanStack Start package name may be `@tanstack/start` or `@tanstack/react-start`. **Mitigation**: check npm registry for current name.
**Dependencies**: Step 1
**Integration Points**: Will consume `@meal-planner/shared` types; build output will be consumed by CDK `BucketDeployment`

---

### Step 5: Recipe CRUD Lambda Handlers

**Model:** opus
**Agent:** sdd:developer
**Depends on:** Steps 2, 3
**Parallel with:** Steps 6, 7

**Phase**: Core Implementation (Recipes) | **Complexity**: L | **Uncertainty**: Medium

**Goal**: Implement all 5 recipe CRUD Lambda handlers with DynamoDB single-table operations, tag index management, and search filtering. This step delivers the core data management functionality.

**Note:** Steps 5, 6, and 7 MUST be executed in parallel by separate agents -- they share identical dependencies (Steps 2, 3) and produce independent handler files.

#### Expected Output

- `packages/api/src/handlers/createRecipe.ts`
- `packages/api/src/handlers/getRecipe.ts`
- `packages/api/src/handlers/listRecipes.ts`
- `packages/api/src/handlers/updateRecipe.ts`
- `packages/api/src/handlers/deleteRecipe.ts`
- Integration tests against DynamoDB Local
- `docker-compose.yml` for DynamoDB Local

#### Success Criteria

- [ ] `createRecipe`: accepts `CreateRecipeRequest`, generates UUID, writes METADATA + INGREDIENT# + STEP# + TAG# items via `TransactWriteCommand`, returns `RecipeDTO` with 201
- [ ] `createRecipe`: returns 400 if title is missing
- [ ] `getRecipe`: queries all items with `PK=RECIPE#<id>`, assembles full `RecipeDTO` (metadata + ingredients sorted by SK + steps sorted by SK), returns 404 if not found
- [ ] `listRecipes` (no filters): scans all METADATA items, returns `RecipeDTO[]`
- [ ] `listRecipes` (`?tag=`): queries GSI1 with `GSI1PK=TAG#<tag>`, BatchGetItem METADATA items, returns filtered `RecipeDTO[]`
- [ ] `listRecipes` (`?search=`): scans METADATA items with `contains(titleLower, :term)` filter
- [ ] `listRecipes` (`?tag=&search=`): queries GSI1, BatchGet METADATA, filters by titleLower in Lambda
- [ ] `updateRecipe`: deletes old INGREDIENT#, STEP#, TAG# items; writes updated METADATA + new sub-items; returns updated `RecipeDTO`
- [ ] `updateRecipe`: returns 400 if title is missing, 404 if recipe not found
- [ ] `deleteRecipe`: queries all items under `RECIPE#<id>` PK, batch deletes all, returns 204
- [ ] `deleteRecipe`: returns 404 if recipe not found
- [ ] Integration tests pass against DynamoDB Local: full CRUD cycle (create -> get -> list -> update -> delete)

#### Verification

**Level:** ✅ Per-Handler Judges (5 separate evaluations in parallel)
**Artifacts:** `packages/api/src/handlers/{createRecipe,getRecipe,listRecipes,updateRecipe,deleteRecipe}.ts`
**Threshold:** 4.0/5.0

**Rubric (per handler):**

| Criterion | Weight | Description |
|-----------|--------|-------------|
| DynamoDB Operations | 0.30 | Correct use of TransactWrite, Query, Scan, BatchWrite; proper key patterns from shared package; correct table/index references |
| API Contract | 0.25 | Request parsing matches expected input, response shape matches DTOs, correct HTTP status codes (201 for create, 200 for get/update, 204 for delete, 400/404 for errors) |
| Tag Index Management | 0.20 | create/update/delete properly manage TAG# items and GSI1PK/GSI1SK index entries; update deletes old tags before writing new ones |
| Error Handling | 0.15 | Validates required fields (title), returns 404 for missing resources, handles DynamoDB errors via withErrorHandler |
| Search & Filter Logic | 0.10 | listRecipes handles ?tag= (GSI1 query + BatchGet), ?search= (Scan + contains(titleLower) filter), combined tag+search |

#### Subtasks

| Sub-task | Description | Agent | Can Parallel |
|----------|-------------|-------|--------------|
| docker-compose.yml | Create DynamoDB Local container config | sdd:developer | Yes (with handlers) |
| createRecipe.ts | TransactWrite for METADATA + sub-items | sdd:developer | Yes |
| getRecipe.ts | Query PK + RecipeDTO assembly | sdd:developer | Yes |
| listRecipes.ts | Scan, GSI1 query, search filter | sdd:developer | Yes |
| updateRecipe.ts | Delete-then-write for sub-items | sdd:developer | Yes |
| deleteRecipe.ts | Query + BatchWriteCommand delete | sdd:developer | Yes |
| Integration tests | Full CRUD cycle against DynamoDB Local | sdd:developer | No (after handlers) |

#### Definition of Done

- [ ] All 5 handlers implemented with proper error responses
- [ ] Tag index items managed correctly on create/update/delete
- [ ] Integration tests pass for full recipe CRUD cycle
- [ ] titleLower attribute stored for case-insensitive search

**Blockers**: Step 2 (shared types, keys, DB client), Step 3 (response/error helpers)
**Risks**:
- Medium: `TransactWriteCommand` has 100-item limit. A recipe with 25 items (1 metadata + 10 ingredients + 10 steps + 4 tags = 25) is within limit. **Mitigation**: validated against typical recipe sizes.
- Medium: GSI1 tag query + BatchGetItem adds complexity to `listRecipes`. **Mitigation**: well-documented pattern in ADR-1.
**Dependencies**: Steps 2, 3
**Integration Points**: Used by CDK ApiConstruct (Step 9), tested by Step 10 (backend validation)

---

### Step 6: Seed Recipes Handler

**Model:** opus
**Agent:** sdd:developer
**Depends on:** Steps 2, 3
**Parallel with:** Steps 5, 7

**Phase**: Core Implementation (Recipes) | **Complexity**: S | **Uncertainty**: Low

**Goal**: Implement the `seedRecipes` Lambda handler that imports the pre-built `seed.json` fixture and creates all starter recipes in DynamoDB, making them available on first use.

#### Expected Output

- `packages/api/src/handlers/seedRecipes.ts`
- Integration test for seed endpoint

#### Success Criteria

- [ ] `seedRecipes` handler reads recipe data from bundled `seed.json` fixture
- [ ] Creates all starter recipes with full data (metadata + ingredients + steps + tag indices)
- [ ] Returns `{ seeded: number }` with 201 status code
- [ ] Idempotent: calling twice does not create duplicate recipes (checks existence before creating)
- [ ] Integration test verifies seeding creates expected number of recipes

#### Verification

**Level:** ✅ Single Judge
**Artifact:** `packages/api/src/handlers/seedRecipes.ts`
**Threshold:** 4.0/5.0

**Rubric:**

| Criterion | Weight | Description |
|-----------|--------|-------------|
| Correctness | 0.30 | Reads seed.json fixture, creates all recipes with METADATA + INGREDIENT# + STEP# + TAG# items via TransactWrite |
| Idempotency | 0.30 | Calling seed endpoint twice does not create duplicate recipes; checks existence (by title or deterministic ID) before creating |
| Response Format | 0.20 | Returns { seeded: number } with 201 status code indicating how many recipes were actually seeded |
| Error Handling | 0.20 | Handles DynamoDB write errors gracefully via withErrorHandler; handles partial seed failures |

#### Subtasks

- [ ] Implement `packages/api/src/handlers/seedRecipes.ts` using same TransactWrite pattern as createRecipe
- [ ] Import seed data from `@meal-planner/shared/fixtures/seed.json`
- [ ] Add existence check (skip if recipe with same title already exists)
- [ ] Write integration test at `packages/api/src/__tests__/integration/seed.test.ts`
- [ ] Verify idempotency (run seed test twice)

#### Definition of Done

- [ ] Seed handler creates all starter recipes
- [ ] Handler is idempotent
- [ ] Integration test passes

**Blockers**: Step 2 (seed.json fixture, shared types), Step 3 (response helpers)
**Risks**: None
**Dependencies**: Steps 2, 3 (reuses createRecipe patterns from Step 5 but does not depend on Step 5 code)
**Integration Points**: Called via POST /api/seed after deployment (Step 10)

---

### Step 7: Meal Plan Lambda Handlers

**Model:** opus
**Agent:** sdd:developer
**Depends on:** Steps 2, 3
**Parallel with:** Steps 5, 6

**Phase**: Core Implementation (Meal Planning) | **Complexity**: M | **Uncertainty**: Low

**Goal**: Implement `getMealPlan` and `upsertMealPlan` Lambda handlers for the weekly meal planner, enabling recipe assignment to day/meal slots.

#### Expected Output

- `packages/api/src/handlers/getMealPlan.ts`
- `packages/api/src/handlers/upsertMealPlan.ts`
- Integration tests for meal plan operations

#### Success Criteria

- [ ] `getMealPlan`: queries `PK=MEALPLAN#<weekId>`, returns `MealPlanDTO` with all 21 slots (7 days x 3 meals, filled slots have recipeId, empty slots are null or omitted)
- [ ] `getMealPlan`: returns empty MealPlanDTO (no slots) for a week with no assignments
- [ ] `upsertMealPlan`: accepts `UpsertMealPlanRequest` with slot assignments, PutItem for each slot
- [ ] `upsertMealPlan`: supports removing a recipe from a slot by setting recipeId to null (DeleteItem for that SK)
- [ ] Both handlers return 400 for invalid weekId format (not matching `YYYY-WNN` pattern)
- [ ] Integration tests pass for meal plan get/upsert cycle

#### Verification

**Level:** ✅ Per-Handler Judges (2 separate evaluations in parallel)
**Artifacts:** `packages/api/src/handlers/{getMealPlan,upsertMealPlan}.ts`
**Threshold:** 4.0/5.0

**Rubric (per handler):**

| Criterion | Weight | Description |
|-----------|--------|-------------|
| DynamoDB Operations | 0.30 | getMealPlan queries MEALPLAN# PK correctly and assembles MealPlanDTO; upsertMealPlan uses PutItem for assignments and DeleteItem for slot removals |
| API Contract | 0.25 | Returns MealPlanDTO with all 21 slots (7 days x 3 meals); filled slots have recipeId, empty slots null or omitted; correct status codes |
| Validation | 0.20 | weekId format validation (YYYY-WNN pattern); upsertMealPlan handles null recipeId as slot removal (DeleteItem for that SK) |
| Error Handling | 0.15 | Returns 400 for invalid weekId format; handles missing data gracefully; uses withErrorHandler wrapper |
| Integration Test Coverage | 0.10 | Tests cover get/upsert cycle, empty week response, slot assignment and removal |

#### Subtasks

- [ ] Implement `packages/api/src/handlers/getMealPlan.ts` with Query on `PK=MEALPLAN#<weekId>`
- [ ] Implement `packages/api/src/handlers/upsertMealPlan.ts` with PutItem/DeleteItem per slot
- [ ] Add weekId format validation
- [ ] Write integration test at `packages/api/src/__tests__/integration/mealPlan.test.ts`
- [ ] Verify empty week returns valid empty response
- [ ] Verify slot removal (setting recipeId to null) works correctly

#### Definition of Done

- [ ] Both handlers implemented with proper validation
- [ ] Integration tests pass for full meal plan cycle
- [ ] Slot assignment and removal both work correctly

**Blockers**: Step 2 (shared types, keys, DB client), Step 3 (response helpers)
**Risks**: None (simple DynamoDB query/put operations)
**Dependencies**: Steps 2, 3
**Integration Points**: Used by shopping list generation (Step 8), CDK ApiConstruct (Step 9)

---

### Step 8: Shopping List Lambda Handlers

**Model:** opus
**Agent:** sdd:developer
**Depends on:** Steps 2, 3, 7
**Parallel with:** None

**Phase**: Core Implementation (Shopping List) | **Complexity**: L | **Uncertainty**: Medium

**Goal**: Implement `generateShoppingList`, `getShoppingList`, and `toggleShoppingItem` Lambda handlers with ingredient aggregation logic.

#### Expected Output

- `packages/api/src/handlers/generateShoppingList.ts`
- `packages/api/src/handlers/getShoppingList.ts`
- `packages/api/src/handlers/toggleShoppingItem.ts`
- `packages/api/src/handlers/generateShoppingList.test.ts` (unit test for aggregation)
- Integration tests for shopping list flow

#### Success Criteria

- [ ] `generateShoppingList`:
  - Queries meal plan slots for the given weekId
  - Deduplicates recipe IDs from filled slots
  - Fetches ingredients for each unique recipe (Query `PK=RECIPE#<id>`, `SK begins_with INGREDIENT#`)
  - Silently skips recipe IDs that return no ingredients (deleted recipes)
  - Aggregates ingredients by `(name.toLowerCase(), unit.toLowerCase())`, summing quantities
  - Deletes old `SHOPLIST#<weekId>` items (if regenerating)
  - BatchWrites new `SHOPLIST#<weekId> ITEM#<normalizedName>` items
  - Returns `ShoppingListDTO` grouped by category
- [ ] `generateShoppingList`: returns appropriate message when no recipes are assigned to the week
- [ ] `getShoppingList`: queries `PK=SHOPLIST#<weekId>`, returns items grouped by category
- [ ] `getShoppingList`: returns empty list when no shopping list exists for the week
- [ ] `toggleShoppingItem`: updates `checked` boolean on `SHOPLIST#<weekId> ITEM#<name>`, returns updated item
- [ ] `toggleShoppingItem`: returns 404 if item does not exist
- [ ] Unit test for aggregation algorithm passes (tests quantity summing, case normalization, category preservation)
- [ ] Integration tests pass for full flow: assign recipes -> generate list -> get list -> toggle items

#### Verification

**Level:** ✅ CRITICAL - Panel of 2 Judges with Aggregated Voting
**Artifact:** `packages/api/src/handlers/{generateShoppingList,getShoppingList,toggleShoppingItem}.ts`
**Threshold:** 4.0/5.0

**Rubric:**

| Criterion | Weight | Description |
|-----------|--------|-------------|
| Aggregation Algorithm | 0.30 | Correctly aggregates ingredients by (name.toLowerCase(), unit.toLowerCase()), sums quantities, preserves category from first occurrence; handles edge cases |
| Deleted Recipe Resilience | 0.20 | generateShoppingList silently skips recipe IDs that return no ingredients (deleted recipes); does not error or produce partial results |
| API Contract | 0.20 | All 3 handlers return correct response shapes (ShoppingListDTO grouped by category, ShoppingItemDTO); correct status codes; old SHOPLIST# items deleted on regenerate |
| Error Handling | 0.15 | Empty meal plan returns appropriate warning message; toggleShoppingItem returns 404 for non-existent item; weekId validation |
| Test Quality | 0.15 | Unit test covers aggregation (quantity summing, case normalization, category preservation, empty input); integration test covers full flow (assign -> generate -> get -> toggle) |

#### Subtasks

- [ ] Implement `packages/api/src/handlers/generateShoppingList.ts` with aggregation pipeline
- [ ] Implement `packages/api/src/handlers/getShoppingList.ts` with category grouping
- [ ] Implement `packages/api/src/handlers/toggleShoppingItem.ts` with UpdateCommand
- [ ] Write unit test at `packages/api/src/handlers/generateShoppingList.test.ts` for aggregation logic (extract aggregation to pure function for testability)
- [ ] Write integration test at `packages/api/src/__tests__/integration/shoppingList.test.ts`
- [ ] Verify deleted recipe resilience (generate list after deleting an assigned recipe)

#### Definition of Done

- [ ] All 3 handlers implemented
- [ ] Aggregation logic correctly sums quantities for matching name+unit pairs
- [ ] Unit tests for aggregation pass
- [ ] Integration tests pass for full shopping list lifecycle
- [ ] Deleted recipes handled gracefully

**Blockers**: Step 2 (shared types, keys), Step 3 (response helpers), Step 7 (meal plan handlers for integration testing)
**Risks**:
- Medium: Aggregation edge cases -- same ingredient with different units (e.g., "200g flour" vs "1 cup flour") will not aggregate. **Mitigation**: documented trade-off; aggregate only on exact name+unit match.
- Low: Large meal plans with many recipes could require multiple `BatchGetItem` calls (max 100 items per call). **Mitigation**: max 21 slots with ~10-15 unique recipes; well within single batch limit.
**Dependencies**: Steps 2, 3, 7 (for integration testing)
**Integration Points**: CDK ApiConstruct (Step 9), frontend shopping list page (Step 14)

---

### Step 9: CDK Infrastructure -- Constructs and Stack

**Model:** opus
**Agent:** opus
**Depends on:** Steps 5, 6, 7, 8
**Parallel with:** None

**Phase**: Infrastructure | **Complexity**: L | **Uncertainty**: Medium

**Goal**: Create the `@meal-planner/infra` package with CDK constructs for DynamoDB (single table + GSI1), API Gateway HTTP API (11 Lambda routes), and S3 + CloudFront (static SPA hosting). Wire all constructs in the main stack.

#### Expected Output

- `packages/infra/package.json`
- `packages/infra/tsconfig.json`
- `packages/infra/cdk.json`
- `packages/infra/bin/app.ts`
- `packages/infra/lib/constructs/database.ts` (DatabaseConstruct)
- `packages/infra/lib/constructs/api.ts` (ApiConstruct)
- `packages/infra/lib/constructs/frontend.ts` (FrontendConstruct)
- `packages/infra/lib/meal-planner-stack.ts` (main stack)

#### Success Criteria

- [ ] `DatabaseConstruct` creates `TableV2` with `PK` (String) + `SK` (String) keys, `Billing.onDemand()`, `RemovalPolicy.DESTROY`, and GSI1 (`GSI1PK` + `GSI1SK`)
- [ ] `ApiConstruct` creates `HttpApi` with CORS (allow all origins, Content-Type header, all methods)
- [ ] `ApiConstruct` creates 11 `NodejsFunction` instances (one per handler), each with `TABLE_NAME` env var, `Runtime.NODEJS_18_X`, `Architecture.ARM_64`, minified bundling
- [ ] `ApiConstruct` creates `HttpLambdaIntegration` and `addRoutes` for all 11 API routes matching the API contracts table
- [ ] `ApiConstruct` applies correct IAM grants: read-only for GET handlers, read-write for mutating handlers
- [ ] `FrontendConstruct` creates S3 bucket with `BlockPublicAccess.BLOCK_ALL`, `RemovalPolicy.DESTROY`, `autoDeleteObjects: true`
- [ ] `FrontendConstruct` creates CloudFront `Distribution` with S3 origin via `S3BucketOrigin.withOriginAccessControl`
- [ ] `FrontendConstruct` configures error response: HTTP 404 -> `/index.html` with 200 status (SPA routing)
- [ ] `FrontendConstruct` adds `/api/*` behavior routing to API Gateway `HttpOrigin`
- [ ] `FrontendConstruct` creates `BucketDeployment` from frontend build output with cache invalidation
- [ ] `MealPlannerStack` wires all constructs and adds `CfnOutput` for API URL and CloudFront URL
- [ ] `cdk synth` produces valid CloudFormation template without errors
- [ ] `NodejsFunction` correctly bundles handler code with `@meal-planner/shared` workspace dependency

#### Verification

**Level:** ✅ CRITICAL - Panel of 2 Judges with Aggregated Voting
**Artifact:** `packages/infra/`
**Threshold:** 4.0/5.0

**Rubric:**

| Criterion | Weight | Description |
|-----------|--------|-------------|
| Database Construct | 0.20 | TableV2 with PK (String) + SK (String) partition/sort keys, Billing.onDemand(), RemovalPolicy.DESTROY, GSI1 with GSI1PK + GSI1SK and ALL projection |
| API Construct | 0.25 | HttpApi with CORS (allow all origins, Content-Type header, all methods), 11 NodejsFunction instances (ARM_64, NODEJS_18_X, minified, TABLE_NAME env var), correct route mappings matching API contracts, proper IAM grants (grantReadData for GET handlers, grantReadWriteData for mutating handlers) |
| Frontend Construct | 0.20 | S3 bucket with BlockPublicAccess.BLOCK_ALL + DESTROY + autoDeleteObjects, CloudFront Distribution with S3BucketOrigin.withOriginAccessControl, error response 404->index.html with 200 status, /api/* behavior routing to API Gateway HttpOrigin, BucketDeployment with cache invalidation |
| Stack Wiring | 0.15 | MealPlannerStack correctly wires all three constructs with proper inter-construct references, CfnOutput for API URL and CloudFront URL |
| Bundling & Resolution | 0.20 | NodejsFunction entry paths resolve correctly from infra package to api handler files via path.join, @meal-planner/shared workspace dependency bundles via esbuild, cdk synth produces valid CloudFormation without errors |

#### Subtasks

- [ ] Create `packages/infra/package.json` with `aws-cdk-lib`, `constructs` dependencies and `aws-cdk`, `ts-node`, `typescript` devDependencies
- [ ] Create `packages/infra/tsconfig.json` extending `../../tsconfig.base.json`
- [ ] Create `packages/infra/cdk.json` with `"app": "npx ts-node -P tsconfig.json bin/app.ts"`
- [ ] Create `packages/infra/bin/app.ts` (CDK App entry, instantiate MealPlannerStack)
- [ ] Create `packages/infra/lib/constructs/database.ts` with TableV2 + GSI1
- [ ] Create `packages/infra/lib/constructs/api.ts` with HttpApi + 11 NodejsFunction + routes + IAM grants
- [ ] Create `packages/infra/lib/constructs/frontend.ts` with S3 + CloudFront + /api/* behavior + BucketDeployment
- [ ] Create `packages/infra/lib/meal-planner-stack.ts` wiring constructs + CfnOutputs
- [ ] Run `cdk synth` to validate CloudFormation template
- [ ] Verify NodejsFunction entry paths resolve correctly from infra package to api handler files
- [ ] Test esbuild resolution of `@meal-planner/shared` workspace dependency

#### Definition of Done

- [ ] All CDK constructs implemented
- [ ] `cdk synth` produces valid template
- [ ] NodejsFunction bundles workspace dependencies correctly
- [ ] CloudFront configuration supports SPA routing and API proxying

**Blockers**: Steps 5-8 (all handler files must exist so NodejsFunction entry paths are valid)
**Risks**:
- **High**: NodejsFunction esbuild may not resolve `@meal-planner/shared` workspace package. **Mitigation**: test `cdk synth` early; may need `bundling.nodeModules` config, `depsLockFilePath`, or explicit esbuild `alias` configuration.
- Medium: CloudFront `/api/*` behavior routing to API Gateway HttpOrigin requires precise origin and behavior configuration. **Mitigation**: follow CDK examples; test after deployment.
- Medium: `NodejsFunction` entry path resolution in monorepo. **Mitigation**: use `path.join(__dirname, '../../api/src/handlers/<name>.ts')` for correct relative resolution.
**Dependencies**: Steps 5, 6, 7, 8 (handler files)
**Integration Points**: Produces deployed infrastructure consumed by frontend (Step 11+) and validated in Step 10

---

### Step 10: Backend Deployment and API Validation

**Model:** opus
**Agent:** opus
**Depends on:** Step 9
**Parallel with:** None

**Phase**: Infrastructure | **Complexity**: M | **Uncertainty**: Low

**Goal**: Deploy the backend stack (DynamoDB + API Gateway + Lambda) via CDK and validate all 11 API endpoints work correctly against real AWS infrastructure.

#### Expected Output

- Deployed AWS resources (DynamoDB table, API Gateway, 11 Lambda functions)
- Verified API Gateway URL
- Seeded database with starter recipes
- Documented API URL for frontend development

#### Success Criteria

- [ ] `cdk deploy` completes without errors
- [ ] API Gateway URL is accessible (output from CfnOutput)
- [ ] `POST /api/seed` returns `{ seeded: N }` with 201 status
- [ ] `GET /api/recipes` returns array of seeded recipes
- [ ] `POST /api/recipes` creates a new recipe (returns 201)
- [ ] `GET /api/recipes/:id` returns full recipe with ingredients and steps
- [ ] `GET /api/recipes?tag=<tag>` returns filtered recipes
- [ ] `GET /api/recipes?search=<term>` returns search results
- [ ] `PUT /api/recipes/:id` updates recipe (returns 200)
- [ ] `DELETE /api/recipes/:id` deletes recipe (returns 204)
- [ ] `PUT /api/meal-plans/2026-W10` assigns recipe to slot
- [ ] `GET /api/meal-plans/2026-W10` returns assignments
- [ ] `POST /api/meal-plans/2026-W10/shopping-list` generates shopping list
- [ ] `GET /api/shopping-lists/2026-W10` returns generated list
- [ ] `PATCH /api/shopping-lists/2026-W10/items/<name>` toggles checked state

#### Verification

**Level:** ✅ Single Judge
**Artifact:** Deployed AWS resources and API validation results
**Threshold:** 4.0/5.0

**Rubric:**

| Criterion | Weight | Description |
|-----------|--------|-------------|
| Deployment Success | 0.30 | cdk deploy completes without errors; API Gateway URL is accessible from CfnOutput |
| API Endpoint Coverage | 0.40 | All 11 endpoints tested with curl and return correct responses: seed (201), recipe CRUD (201/200/200/204), meal plan get/upsert, shopping list generate/get/toggle; tag filtering and title search work |
| Data Integrity | 0.20 | Seeded recipes are queryable via GET /api/recipes; mutations (create, update, delete) persist correctly; tag filtering returns correct subset |
| Documentation | 0.10 | API URL captured from stack outputs and documented for frontend development; .env.local template created |

#### Subtasks

- [ ] Run `cd packages/infra && cdk deploy` (skip frontend construct if not yet built, or deploy without BucketDeployment initially)
- [ ] Capture API Gateway URL from stack outputs
- [ ] Seed database: `curl -X POST <api-url>/api/seed`
- [ ] Test recipe CRUD cycle with curl commands
- [ ] Test meal plan assignment cycle with curl commands
- [ ] Test shopping list generation and toggle with curl commands
- [ ] Test tag filtering and title search
- [ ] Create `.env.local` template for frontend with `VITE_API_URL=<api-url>`

#### Definition of Done

- [ ] All 11 API endpoints return correct responses
- [ ] Database seeded with starter recipes
- [ ] API URL documented for frontend development

**Blockers**: Step 9 (CDK constructs)
**Risks**:
- Medium: Cold start latency on first Lambda invocations (100-400ms). **Mitigation**: expected behavior for scale-to-zero architecture.
- Low: IAM permission errors. **Mitigation**: CDK `grantReadWriteData` should handle; check CloudWatch logs if issues arise.
**Dependencies**: Step 9
**Integration Points**: API URL used by frontend dev proxy (Step 11)

---

### Step 11: Frontend Lib Utilities and Layout

**Model:** opus
**Agent:** sdd:developer
**Depends on:** Steps 4, 10
**Parallel with:** None

**Phase**: Frontend Core | **Complexity**: M | **Uncertainty**: Low

**Goal**: Implement the typed API client, TanStack Query key factory, week ID utilities, Layout component with navigation, and finalize global styles. This provides the infrastructure for all frontend pages.

#### Expected Output

- `packages/frontend/app/lib/api.ts` (typed API client)
- `packages/frontend/app/lib/queryKeys.ts` (TanStack Query key factory)
- `packages/frontend/app/lib/week.ts` (ISO week helpers)
- `packages/frontend/app/lib/week.test.ts` (unit tests)
- `packages/frontend/app/components/Layout/Layout.tsx`
- `packages/frontend/app/components/Layout/Layout.module.css`
- Updated `packages/frontend/app/styles/global.css`

#### Success Criteria

- [ ] `api.ts` exports typed functions: `listRecipes(params?)`, `createRecipe(data)`, `getRecipe(id)`, `updateRecipe(id, data)`, `deleteRecipe(id)`, `getMealPlan(weekId)`, `upsertMealPlan(weekId, data)`, `generateShoppingList(weekId)`, `getShoppingList(weekId)`, `toggleShoppingItem(weekId, name, checked)`, `seedRecipes()`
- [ ] `api.ts` uses `/api` prefix in production and `VITE_API_URL` with proxy in development
- [ ] `queryKeys.ts` exports: `queryKeys.recipes.all()`, `queryKeys.recipes.detail(id)`, `queryKeys.mealPlan(weekId)`, `queryKeys.shoppingList(weekId)`
- [ ] `week.ts` exports `getCurrentWeekId()` returning ISO week string (e.g., `"2026-W10"`)
- [ ] `week.ts` exports `getAdjacentWeekId(weekId, direction)` for week navigation
- [ ] `week.ts` exports `getWeekDates(weekId)` returning array of date objects for Mon-Sun
- [ ] Unit tests for week utilities pass
- [ ] Layout component renders navigation links to Dashboard, Recipes, Meal Plan, Shopping List
- [ ] Layout component wraps page content via `children` or `Outlet`
- [ ] Global CSS provides consistent color tokens, spacing scale, and typography
- [ ] Vite dev proxy routes `/api/*` to deployed API Gateway URL

#### Verification

**Level:** ✅ Single Judge
**Artifact:** `packages/frontend/app/lib/` and `packages/frontend/app/components/Layout/`
**Threshold:** 4.0/5.0

**Rubric:**

| Criterion | Weight | Description |
|-----------|--------|-------------|
| API Client Completeness | 0.30 | All 11 typed functions exported (listRecipes, createRecipe, getRecipe, updateRecipe, deleteRecipe, getMealPlan, upsertMealPlan, generateShoppingList, getShoppingList, toggleShoppingItem, seedRecipes); correct HTTP methods and request/response types |
| Query Key Factory | 0.15 | queryKeys exports recipes.all(), recipes.detail(id), mealPlan(weekId), shoppingList(weekId) with proper array key structure |
| Week Utilities | 0.20 | getCurrentWeekId() returns ISO week string (YYYY-WNN), getAdjacentWeekId() navigates forward/backward, getWeekDates() returns Mon-Sun date array; unit tests pass |
| Layout Component | 0.20 | Renders navigation links to Dashboard (/), Recipes (/recipes), Meal Plan (/meal-plan), Shopping List (/shopping-list); wraps page content via children or Outlet; styled with CSS Modules |
| Dev Proxy Config | 0.15 | Vite proxy configured to route /api/* to deployed API Gateway URL; /api prefix works in both dev and production |

#### Subtasks

- [ ] Create `packages/frontend/app/lib/api.ts` with typed fetch wrapper for all 11 endpoints
- [ ] Create `packages/frontend/app/lib/queryKeys.ts` with query key factory
- [ ] Create `packages/frontend/app/lib/week.ts` with `getCurrentWeekId()`, `getAdjacentWeekId()`, `getWeekDates()` using `date-fns`
- [ ] Create `packages/frontend/app/lib/week.test.ts` with unit tests for week helpers
- [ ] Create `packages/frontend/app/components/Layout/Layout.tsx` with nav links
- [ ] Create `packages/frontend/app/components/Layout/Layout.module.css`
- [ ] Update `packages/frontend/app/styles/global.css` with CSS custom properties and typography
- [ ] Configure Vite proxy in `app.config.ts`: `server.proxy` or `vite.server.proxy` for `/api/*` -> `VITE_API_URL`
- [ ] Create `packages/frontend/.env.local.example` documenting `VITE_API_URL`
- [ ] Verify Layout renders with navigation in dev server

#### Definition of Done

- [ ] All lib modules export correct functions
- [ ] Week utility unit tests pass
- [ ] Layout renders navigation
- [ ] Dev proxy successfully routes API calls to deployed backend

**Blockers**: Step 4 (frontend scaffolding), Step 10 (deployed API URL)
**Risks**:
- Low: API client must exactly match all 11 handler signatures. **Mitigation**: shared types from `@meal-planner/shared` enforce contract.
**Dependencies**: Steps 4, 10
**Integration Points**: All frontend pages (Steps 12-15) depend on api.ts, queryKeys.ts, Layout

---

### Step 12: Recipe Pages and Components

**Model:** opus
**Agent:** sdd:developer
**Depends on:** Step 11
**Parallel with:** Steps 14, 15

**Phase**: Frontend Core | **Complexity**: L | **Uncertainty**: Low

**Goal**: Implement all recipe-related pages (list, detail, new, edit) and components (RecipeCard, RecipeForm, TagFilter) with TanStack Query data fetching and CSS Modules styling.

**Note:** Steps 12, 14, and 15 MUST be executed in parallel by separate agents -- they share the same dependency (Step 11) and produce independent page/component files.

#### Expected Output

- `packages/frontend/app/components/RecipeCard/RecipeCard.tsx` + `.module.css`
- `packages/frontend/app/components/RecipeForm/RecipeForm.tsx` + `.module.css`
- `packages/frontend/app/components/TagFilter/TagFilter.tsx` + `.module.css`
- `packages/frontend/app/routes/recipes/index.tsx` (recipe list page)
- `packages/frontend/app/routes/recipes/new.tsx` (add recipe page)
- `packages/frontend/app/routes/recipes/$id/index.tsx` (recipe detail page)
- `packages/frontend/app/routes/recipes/$id/edit.tsx` (edit recipe page)

#### Success Criteria

- [ ] Recipe list page (`/recipes`) displays `RecipeCard` components in a grid layout
- [ ] Each `RecipeCard` shows title, tags as chips, and cook time
- [ ] `TagFilter` component renders unique tags from all recipes as clickable chips
- [ ] Selecting a tag filters the recipe list (via `?tag=` query parameter to API)
- [ ] Search input filters recipes by title (via `?search=` query parameter to API)
- [ ] Combined tag + search filtering works
- [ ] Add recipe page (`/recipes/new`) renders `RecipeForm` with fields: title (required), description, servings, prep time, cook time, tags, image URL
- [ ] `RecipeForm` supports dynamic add/remove of ingredient rows (name, quantity, unit, category)
- [ ] `RecipeForm` supports dynamic add/remove of step rows (instruction text)
- [ ] `RecipeForm` validates that title is not empty before submission
- [ ] Successful recipe creation redirects to recipe detail page
- [ ] Recipe detail page (`/recipes/$id`) shows full recipe: title, description, servings, prep time, cook time, tags, ingredients list, ordered steps
- [ ] Recipe detail page has Edit and Delete action buttons
- [ ] Delete action removes recipe and redirects to recipe list with query invalidation
- [ ] Edit recipe page (`/recipes/$id/edit`) pre-fills `RecipeForm` with existing data
- [ ] Successful edit redirects to recipe detail page with updated data
- [ ] All pages use `useQuery`/`useMutation` from TanStack Query with proper query key invalidation
- [ ] All components use CSS Modules for scoped styling

#### Verification

**Level:** ✅ Per-Artifact Judges (7 separate evaluations in parallel)
**Artifacts:** `packages/frontend/app/components/{RecipeCard/RecipeCard.tsx,RecipeForm/RecipeForm.tsx,TagFilter/TagFilter.tsx}` and `packages/frontend/app/routes/recipes/{index.tsx,new.tsx,$id/index.tsx,$id/edit.tsx}`
**Threshold:** 4.0/5.0

**Rubric (per artifact):**

| Criterion | Weight | Description |
|-----------|--------|-------------|
| Functional Correctness | 0.30 | Component/page implements its specific functionality: RecipeCard displays title/tags/cookTime, RecipeForm handles dynamic rows + validation, TagFilter renders clickable chips, list page filters/searches, new page creates recipes, detail page shows full recipe + delete, edit page pre-fills + updates |
| Data Integration | 0.25 | Correct use of useQuery/useMutation with proper query key invalidation on mutations; proper loading and error states |
| UI/UX Quality | 0.20 | CSS Modules styling with scoped class names, responsive grid layout for cards, proper empty states and loading indicators |
| Validation & Error Handling | 0.15 | RecipeForm validates title not empty before submission, error display on API failures, proper redirects on successful create/edit/delete |
| Code Quality | 0.10 | Clean component structure, TypeScript prop types, separation of concerns between components and pages |

#### Subtasks

- [ ] Create `packages/frontend/app/components/RecipeCard/RecipeCard.tsx` with title, tags, cook time display
- [ ] Create `packages/frontend/app/components/RecipeCard/RecipeCard.module.css` with card layout and hover states
- [ ] Create `packages/frontend/app/components/TagFilter/TagFilter.tsx` with clickable tag chips and active state
- [ ] Create `packages/frontend/app/components/TagFilter/TagFilter.module.css` with chip/pill styling
- [ ] Create `packages/frontend/app/components/RecipeForm/RecipeForm.tsx` with dynamic ingredient/step rows and title validation
- [ ] Create `packages/frontend/app/components/RecipeForm/RecipeForm.module.css` with form layout
- [ ] Implement `packages/frontend/app/routes/recipes/index.tsx` with `useQuery(listRecipes)`, tag filter, search input, RecipeCard grid
- [ ] Implement `packages/frontend/app/routes/recipes/new.tsx` with `useMutation(createRecipe)`, RecipeForm, redirect on success
- [ ] Implement `packages/frontend/app/routes/recipes/$id/index.tsx` with `useQuery(getRecipe)`, full detail display, delete action
- [ ] Implement `packages/frontend/app/routes/recipes/$id/edit.tsx` with `useQuery(getRecipe)` for pre-fill, `useMutation(updateRecipe)`, redirect on success
- [ ] Verify all recipe pages work end-to-end with deployed API via dev proxy

#### Definition of Done

- [ ] All 4 recipe pages render and function correctly
- [ ] All 3 components styled with CSS Modules
- [ ] Tag filtering and title search work
- [ ] Recipe CRUD operations persist correctly
- [ ] Form validation prevents empty title submission

**Blockers**: Step 11 (api.ts, queryKeys.ts, Layout component)
**Risks**:
- Medium: RecipeForm dynamic rows (add/remove ingredient/step) require careful state management with React `useState` and array operations. **Mitigation**: standard React pattern; use index-based keys for simple implementation.
**Dependencies**: Step 11
**Integration Points**: Recipe list used by meal plan page for recipe selection (Step 13)

---

### Step 13: Meal Plan Page and WeeklyGrid Component

**Model:** opus
**Agent:** sdd:developer
**Depends on:** Steps 11, 12
**Parallel with:** None

**Phase**: Frontend Core | **Complexity**: L | **Uncertainty**: Medium

**Goal**: Implement the weekly meal planner page with a 7-day x 3-meal CSS Grid, recipe assignment/removal, week navigation, deleted recipe handling, and shopping list generation trigger.

#### Expected Output

- `packages/frontend/app/components/WeeklyGrid/WeeklyGrid.tsx` + `.module.css`
- `packages/frontend/app/routes/meal-plan.tsx`

#### Success Criteria

- [ ] Meal plan page (`/meal-plan`) renders a 7-column (Mon-Sun) x 3-row (breakfast/lunch/dinner) grid
- [ ] Column headers show day names; row headers show meal types
- [ ] Empty cells show a visual indicator or "Add recipe" prompt
- [ ] Clicking an empty cell opens a recipe selector (dropdown, modal, or inline picker)
- [ ] Recipe selector shows available recipes from the recipe list
- [ ] Selecting a recipe assigns it to the slot via `upsertMealPlan` mutation
- [ ] Assigned cells display recipe name (linked to recipe detail)
- [ ] Assigned cells have a clear/remove button
- [ ] Removing a recipe clears the slot (sets recipeId to null via `upsertMealPlan`)
- [ ] Week navigation: "Previous Week" and "Next Week" buttons change the displayed week
- [ ] Current week ID is displayed (e.g., "Week of March 2, 2026")
- [ ] Navigating to a week with no assignments shows empty grid
- [ ] Stale recipe slots (recipe deleted) display "Recipe removed" with a clear button
- [ ] "Generate Shopping List" button triggers `POST /api/meal-plans/:weekId/shopping-list` and navigates to shopping list page
- [ ] CSS Grid layout is clean and responsive
- [ ] All assignments persist across page reloads

#### Verification

**Level:** ✅ Single Judge
**Artifact:** `packages/frontend/app/components/WeeklyGrid/` and `packages/frontend/app/routes/meal-plan.tsx`
**Threshold:** 4.0/5.0

**Rubric:**

| Criterion | Weight | Description |
|-----------|--------|-------------|
| Grid Layout | 0.25 | 7-column (Mon-Sun) x 3-row (breakfast/lunch/dinner) CSS Grid with correct day column headers and meal row headers; clean cell sizing |
| Recipe Assignment | 0.25 | Empty cells show "Add recipe" prompt or selector; recipe selector shows available recipes; selecting assigns via upsertMealPlan mutation; assigned cells display recipe name with remove button |
| Week Navigation | 0.20 | Previous/Next week buttons change displayed week; current week ID displayed (human-readable format); navigating to unplanned week shows empty grid; uses getAdjacentWeekId() |
| Deleted Recipe Handling | 0.15 | Stale recipeId (deleted recipe) shows "Recipe removed" text with a clear button; clearing sets slot to null via upsertMealPlan |
| Shopping List Trigger | 0.15 | "Generate Shopping List" button triggers POST /api/meal-plans/:weekId/shopping-list and navigates to shopping list page |

#### Subtasks

- [ ] Create `packages/frontend/app/components/WeeklyGrid/WeeklyGrid.tsx` with CSS Grid (7 cols x 3 rows)
- [ ] Create `packages/frontend/app/components/WeeklyGrid/WeeklyGrid.module.css` with grid layout, cell sizing
- [ ] Implement recipe selector component or inline picker for grid cells
- [ ] Implement slot assignment via `useMutation(upsertMealPlan)` with query invalidation
- [ ] Implement slot removal (set recipeId to null)
- [ ] Implement week navigation using `getAdjacentWeekId()` from `week.ts`
- [ ] Implement deleted recipe detection: if recipe lookup returns null, show "Recipe removed"
- [ ] Implement "Generate Shopping List" button with mutation + navigation
- [ ] Implement `packages/frontend/app/routes/meal-plan.tsx` combining WeeklyGrid + week navigation + generate button
- [ ] Verify grid renders correctly with both assigned and empty slots
- [ ] Verify week navigation loads different weeks' data

#### Definition of Done

- [ ] 7x3 grid renders with correct day/meal labels
- [ ] Recipe assignment and removal work correctly
- [ ] Week navigation works
- [ ] Deleted recipe handling shows "Recipe removed"
- [ ] Shopping list generation trigger works
- [ ] Assignments persist across page reloads

**Blockers**: Step 11 (api.ts, queryKeys.ts, week.ts), Step 12 (recipe list data for selector)
**Risks**:
- Medium: Recipe selector UX (dropdown vs modal vs inline) needs a design decision. **Mitigation**: start with a simple `<select>` dropdown; iterate based on usability.
- Low: Deleted recipe detection requires comparing slot recipeIds against known recipe list. **Mitigation**: fetch recipe list alongside meal plan; check if recipeId exists.
**Dependencies**: Steps 11, 12
**Integration Points**: Shopping list generation connects to Step 14

---

### Step 14: Shopping List Page and Component

**Model:** opus
**Agent:** sdd:developer
**Depends on:** Step 11
**Parallel with:** Steps 12, 15

**Phase**: Frontend Complete | **Complexity**: M | **Uncertainty**: Low

**Goal**: Implement the shopping list page displaying items grouped by category with check/uncheck functionality and persistent state.

#### Expected Output

- `packages/frontend/app/components/ShoppingList/ShoppingList.tsx` + `.module.css`
- `packages/frontend/app/routes/shopping-list.tsx`

#### Success Criteria

- [ ] Shopping list page (`/shopping-list`) displays items from the generated shopping list
- [ ] Items are grouped under category headings (produce, dairy, meat, pantry, bakery, frozen, beverages, other)
- [ ] Each item shows name, quantity, unit, and a checkbox
- [ ] Checking an item calls `PATCH /api/shopping-lists/:weekId/items/:name` with `{ checked: true }`
- [ ] Unchecking an item calls the same endpoint with `{ checked: false }`
- [ ] Checked items are visually distinct (strikethrough text, dimmed opacity)
- [ ] Check state persists across page reloads
- [ ] Optimistic UI update: checkbox toggles immediately, reverts on API error
- [ ] Empty state: shows message when no shopping list exists for the selected week
- [ ] Week selector: user can view shopping lists for different weeks
- [ ] "No recipes assigned" message displayed when meal plan is empty

#### Verification

**Level:** ✅ Single Judge
**Artifact:** `packages/frontend/app/components/ShoppingList/` and `packages/frontend/app/routes/shopping-list.tsx`
**Threshold:** 4.0/5.0

**Rubric:**

| Criterion | Weight | Description |
|-----------|--------|-------------|
| Category Grouping | 0.25 | Items grouped under category headings (produce, dairy, meat, pantry, bakery, frozen, beverages, other); categories with no items are omitted |
| Toggle Functionality | 0.30 | Checking calls PATCH with { checked: true }, unchecking with { checked: false }; optimistic UI updates checkbox immediately and reverts on API error |
| Visual States | 0.20 | Checked items show strikethrough text and dimmed opacity; unchecked items display normally; each item shows name, quantity, unit, and checkbox |
| Empty States | 0.15 | Shows message when no shopping list exists for selected week; shows "No recipes assigned" when meal plan is empty |
| Week Navigation | 0.10 | User can view shopping lists for different weeks; matches meal plan page navigation pattern |

#### Subtasks

- [ ] Create `packages/frontend/app/components/ShoppingList/ShoppingList.tsx` with category grouping and checkboxes
- [ ] Create `packages/frontend/app/components/ShoppingList/ShoppingList.module.css` with list layout, category headers, checkbox styles, strikethrough for checked items
- [ ] Implement `packages/frontend/app/routes/shopping-list.tsx` with `useQuery(getShoppingList)` and week selection
- [ ] Implement checkbox toggle with `useMutation(toggleShoppingItem)` and optimistic update
- [ ] Implement empty state handling (no list, no recipes assigned)
- [ ] Add week navigation or selector matching meal plan page pattern
- [ ] Verify toggle persistence across page reloads

#### Definition of Done

- [ ] Shopping list displays items grouped by category
- [ ] Check/uncheck persists via API
- [ ] Optimistic UI provides responsive feel
- [ ] Empty states handled gracefully
- [ ] Week navigation works

**Blockers**: Step 11 (api.ts, queryKeys.ts)
**Risks**: None (straightforward display + toggle pattern)
**Dependencies**: Step 11
**Integration Points**: Linked from meal plan page "Generate Shopping List" action

---

### Step 15: Dashboard Page

**Model:** sonnet
**Agent:** sdd:developer
**Depends on:** Step 11
**Parallel with:** Steps 12, 14

**Phase**: Frontend Complete | **Complexity**: S | **Uncertainty**: Low

**Goal**: Implement the dashboard (home page) showing the current week's meal plan summary with quick navigation links.

#### Expected Output

- `packages/frontend/app/routes/index.tsx` (dashboard)

#### Success Criteria

- [ ] Dashboard (`/`) displays current week identifier (e.g., "Week of March 2, 2026")
- [ ] Shows a summary of the current week's meal plan (assigned recipe names per day/meal)
- [ ] Empty slots show empty state (not a full grid -- summary view)
- [ ] Quick links to: "View Full Planner", "Browse Recipes", "Shopping List"
- [ ] Handles empty state (no assignments) with helpful messaging ("No meals planned this week")
- [ ] Uses `useQuery(getMealPlan(currentWeekId))` for data fetching

#### Verification

**Level:** ✅ Single Judge
**Artifact:** `packages/frontend/app/routes/index.tsx`
**Threshold:** 4.0/5.0

**Rubric:**

| Criterion | Weight | Description |
|-----------|--------|-------------|
| Content Accuracy | 0.30 | Displays current week identifier (e.g., "Week of March 2, 2026") and meal plan summary showing assigned recipe names per day/meal in compact format |
| Navigation Links | 0.25 | Quick links to "View Full Planner" (/meal-plan), "Browse Recipes" (/recipes), "Shopping List" (/shopping-list) all render and navigate correctly |
| Data Integration | 0.25 | Uses useQuery with getMealPlan(getCurrentWeekId()) for data fetching; handles loading state |
| Empty State | 0.20 | Shows helpful "No meals planned this week" message with encouragement when no assignments exist for current week |

#### Subtasks

- [ ] Implement `packages/frontend/app/routes/index.tsx` with dashboard layout
- [ ] Fetch current week's meal plan using `getMealPlan(getCurrentWeekId())`
- [ ] Display meal plan summary (compact view, not full grid)
- [ ] Add navigation links to planner (`/meal-plan`), recipes (`/recipes`), shopping list (`/shopping-list`)
- [ ] Handle empty state with encouraging message
- [ ] Style with CSS Modules or inline styles (lightweight page)

#### Definition of Done

- [ ] Dashboard shows current week summary
- [ ] Navigation links work
- [ ] Empty state handled

**Blockers**: Step 11 (api.ts, queryKeys.ts, week.ts)
**Risks**: None
**Dependencies**: Step 11
**Integration Points**: Entry point linking to all other pages

---

### Step 16: Full Stack Deployment and Smoke Test

**Model:** opus
**Agent:** opus
**Depends on:** Steps 9, 12, 13, 14, 15
**Parallel with:** None

**Phase**: Polish | **Complexity**: M | **Uncertainty**: Medium

**Goal**: Build the frontend, deploy the complete stack (backend + frontend) via CDK, and run end-to-end smoke tests to verify all user flows work correctly in production.

#### Expected Output

- Deployed full stack (DynamoDB + API Gateway + Lambda + S3 + CloudFront)
- Production CloudFront URL serving the complete application
- Verified end-to-end user flows

#### Success Criteria

- [ ] Frontend builds successfully: `pnpm --filter @meal-planner/frontend build`
- [ ] Build output directory path matches CDK `BucketDeployment` source path
- [ ] `cdk deploy` completes without errors (full stack including S3 + CloudFront)
- [ ] CloudFront URL serves the SPA (root path loads index.html)
- [ ] Client-side routing works: direct URL access to `/recipes`, `/meal-plan`, `/shopping-list` loads correct pages
- [ ] `/api/*` requests are proxied through CloudFront to API Gateway
- [ ] Seed endpoint populates starter recipes in production
- [ ] Primary user flow works: browse recipes -> assign to meal plan -> generate shopping list -> check items
- [ ] Alternative flows work: edit recipe, navigate weeks, filter by tag, search by title
- [ ] Deleted recipe shows "Recipe removed" in meal plan
- [ ] Shopping list check state persists
- [ ] No browser console errors during normal workflows
- [ ] Pages load within 3 seconds on broadband connection

#### Verification

**Level:** ✅ Single Judge
**Artifact:** Deployed full stack application and smoke test results
**Threshold:** 4.0/5.0

**Rubric:**

| Criterion | Weight | Description |
|-----------|--------|-------------|
| Deployment Success | 0.25 | Frontend builds successfully, cdk deploy completes without errors, CloudFront URL serves SPA with correct index.html |
| SPA Routing | 0.20 | Direct URL access to /recipes, /meal-plan, /shopping-list loads correct pages (404->index.html fallback works); /api/* requests proxied correctly through CloudFront to API Gateway |
| Primary Flow | 0.30 | Complete user flow works end-to-end: browse pre-seeded recipes -> assign to meal plan slots -> generate shopping list -> check off items; data persists across page reloads |
| Error Scenarios | 0.15 | Deleted recipe shows "Recipe removed" in meal plan; empty states handled (no meals planned, no shopping list); recipe title validation works |
| Performance | 0.10 | Pages load within 3 seconds on broadband connection; no browser console errors during normal workflows |

#### Subtasks

- [ ] Build frontend: `pnpm --filter @meal-planner/frontend build`
- [ ] Verify build output directory (update CDK source path if needed)
- [ ] Deploy full stack: `cd packages/infra && cdk deploy`
- [ ] Capture CloudFront URL from stack outputs
- [ ] Seed production database: `curl -X POST <cloudfront-url>/api/seed`
- [ ] Smoke test: recipe browsing and filtering
- [ ] Smoke test: recipe creation with ingredients and steps
- [ ] Smoke test: recipe editing and deletion
- [ ] Smoke test: meal plan assignment and removal
- [ ] Smoke test: week navigation
- [ ] Smoke test: shopping list generation
- [ ] Smoke test: shopping list item toggle
- [ ] Smoke test: dashboard overview
- [ ] Verify SPA routing (direct URL access to all pages)
- [ ] Check browser console for errors
- [ ] Verify page load performance

#### Definition of Done

- [ ] Full stack deployed and accessible
- [ ] All user flows verified
- [ ] No console errors
- [ ] Performance acceptable
- [ ] Starter recipes available

**Blockers**: Steps 9-15 (all implementation must be complete)
**Risks**:
- Medium: CloudFront distribution creation takes 15-20 minutes. **Mitigation**: plan deployment time accordingly.
- Medium: CloudFront `/api/*` behavior may not route correctly to API Gateway. **Mitigation**: test with curl before full smoke test; verify origin and behavior configuration.
- Low: Stale CloudFront cache after deployment. **Mitigation**: `BucketDeployment` with `distributionPaths: ['/*']` triggers automatic invalidation.
**Dependencies**: Steps 9, 12, 13, 14, 15
**Integration Points**: Final integration point -- validates all layers work together

---

## Verification Summary

| Step | Verification Level | Judges | Threshold | Artifacts |
|------|-------------------|--------|-----------|-----------|
| 1 | ❌ None | - | - | Monorepo config files (boilerplate) |
| 2 | ✅ Panel (2) | 2 | 4.0/5.0 | Shared package: types, keys, DB client, seed data |
| 3 | ✅ Single | 1 | 4.0/5.0 | API response helpers and error handler |
| 4 | ✅ Single | 1 | 4.0/5.0 | Frontend scaffolding (TanStack Start config, routes, root) |
| 5 | ✅ Per-Handler (5) | 5 | 4.0/5.0 | Recipe CRUD: createRecipe, getRecipe, listRecipes, updateRecipe, deleteRecipe |
| 6 | ✅ Single | 1 | 4.0/5.0 | seedRecipes handler |
| 7 | ✅ Per-Handler (2) | 2 | 4.0/5.0 | Meal plan: getMealPlan, upsertMealPlan |
| 8 | ✅ Panel (2) | 2 | 4.0/5.0 | Shopping list handlers + aggregation algorithm |
| 9 | ✅ Panel (2) | 2 | 4.0/5.0 | CDK constructs: database, api, frontend, stack |
| 10 | ✅ Single | 1 | 4.0/5.0 | Backend deployment and API validation |
| 11 | ✅ Single | 1 | 4.0/5.0 | Frontend lib (api.ts, queryKeys, week utils) + Layout |
| 12 | ✅ Per-Artifact (7) | 7 | 4.0/5.0 | Recipe pages (4) + components (3): RecipeCard, RecipeForm, TagFilter |
| 13 | ✅ Single | 1 | 4.0/5.0 | Meal plan page + WeeklyGrid component |
| 14 | ✅ Single | 1 | 4.0/5.0 | Shopping list page + ShoppingList component |
| 15 | ✅ Single | 1 | 4.0/5.0 | Dashboard page |
| 16 | ✅ Single | 1 | 4.0/5.0 | Full stack deployment + smoke tests |

**Total Evaluations:** 29
- Panel (2 evaluations): 3 steps (Steps 2, 8, 9) = 6 evaluations
- Per-Item evaluations: 3 steps (Step 5: 5, Step 7: 2, Step 12: 7) = 14 evaluations
- Single Judge: 9 steps (Steps 3, 4, 6, 10, 11, 13, 14, 15, 16) = 9 evaluations
- No verification: 1 step (Step 1) = 0 evaluations

**Implementation Command:** `/implement .specs/tasks/draft/implement-meal-planner-app.feature.md`

---

## Implementation Summary

| Step | Phase | Goal | Key Output | Agent | Depends on | Parallel with |
|------|-------|------|------------|-------|------------|---------------|
| 1 | Setup | Monorepo workspace init | Root configs | haiku | None | None |
| 2 | Setup | Shared types, keys, DB client, seed data | `packages/shared/` | sdd:developer | Step 1 | Steps 3, 4 |
| 3 | Foundation | API response helpers and error handler | `packages/api/src/lib/` | sdd:developer | Step 1 | Steps 2, 4 |
| 4 | Foundation | Frontend scaffolding | `packages/frontend/` scaffold | sdd:developer | Step 1 | Steps 2, 3 |
| 5 | Core (Recipes) | Recipe CRUD handlers | 5 Lambda handlers + tests | sdd:developer | Steps 2, 3 | Steps 6, 7 |
| 6 | Core (Recipes) | Seed recipes handler | seedRecipes.ts + test | sdd:developer | Steps 2, 3 | Steps 5, 7 |
| 7 | Core (Meal Plan) | Meal plan handlers | 2 Lambda handlers + tests | sdd:developer | Steps 2, 3 | Steps 5, 6 |
| 8 | Core (Shopping) | Shopping list handlers | 3 handlers + tests | sdd:developer | Steps 2, 3, 7 | None |
| 9 | Infrastructure | CDK constructs and stack | packages/infra/ | opus | Steps 5-8 | None |
| 10 | Infrastructure | Backend deployment and validation | Deployed AWS resources | opus | Step 9 | None |
| 11 | Frontend Core | Lib utilities and Layout | api.ts, queryKeys.ts, week.ts, Layout | sdd:developer | Steps 4, 10 | None |
| 12 | Frontend Core | Recipe pages and components | 4 routes + 3 components | sdd:developer | Step 11 | Steps 14, 15 |
| 13 | Frontend Core | Meal plan page and WeeklyGrid | meal-plan.tsx + WeeklyGrid | sdd:developer | Steps 11, 12 | None |
| 14 | Frontend Complete | Shopping list page | shopping-list.tsx + ShoppingList | sdd:developer | Step 11 | Steps 12, 15 |
| 15 | Frontend Complete | Dashboard page | routes/index.tsx | sdd:developer | Step 11 | Steps 12, 14 |
| 16 | Polish | Full stack deployment and smoke test | Deployed application | opus | Steps 9, 12-15 | None |

**Total Steps**: 16 (unchanged)
**Total Subtasks**: ~115
**Critical Path**: Steps 1 -> 2 -> 7 -> 8 -> 9 -> 10 -> 11 -> 12 -> 13 -> 16 (10 steps)
**Max Parallel Width**: 3 agents simultaneously (Steps 2/3/4, Steps 5/6/7, and Steps 12/14/15)
**Parallel Opportunities**:
- Steps 2, 3, and 4 MUST run concurrently (all depend only on Step 1)
- Steps 5, 6, and 7 MUST run concurrently (all depend on Steps 2, 3)
- Steps 12, 14, and 15 MUST run concurrently (all depend on Step 11)
**Agent Distribution**:
  - opus: 3 steps (CDK infra, deployments)
  - haiku: 1 step (monorepo setup)
  - sdd:developer: 12 steps (all source code with TDD)
**Estimated Total Effort**: L (approximately 8-12 working days for a single developer)
---

## Risks & Blockers Summary

### High Priority

| Risk/Blocker | Impact | Likelihood | Mitigation |
|--------------|--------|------------|------------|
| NodejsFunction esbuild fails to resolve `@meal-planner/shared` workspace dependency | High -- CDK deploy fails, all Lambdas broken | Medium | Test `cdk synth` immediately in Step 9; configure `bundling.nodeModules` or esbuild `alias` if needed |
| TanStack Start static build output path different from expected `dist/client/` | High -- CDK BucketDeployment points to wrong directory | Medium | Verify output path after first build in Step 4; update CDK source path in Step 9 before deployment |

### Medium Priority

| Risk/Blocker | Impact | Likelihood | Mitigation |
|--------------|--------|------------|------------|
| CloudFront `/api/*` behavior not routing correctly to API Gateway | Medium -- API calls fail in production | Medium | Test with curl after deployment; verify HttpOrigin and behavior configuration in Step 10 |
| Shopping list aggregation edge cases (mismatched units) | Medium -- incorrect quantities on shopping list | Low | Documented trade-off: aggregate only on exact name+unit match; no unit conversion |
| TransactWriteCommand 100-item limit on large recipes | Medium -- recipe creation fails | Low | Typical recipe: ~25 items (1 metadata + 10 ingredients + 10 steps + 4 tags); well within limit |
| CORS errors in production (CloudFront domain vs API Gateway) | Medium -- all API calls fail from browser | Low | CDK HttpApi CORS allows all origins initially; tighten after verification |

### Low Priority

| Risk/Blocker | Impact | Likelihood | Mitigation |
|--------------|--------|------------|------------|
| Lambda cold starts (100-400ms) | Low -- acceptable for single user | High (expected) | ARM64 architecture; small bundles with minification |
| CloudFront distribution creation time (15-20 min) | Low -- delays deployment | High (expected) | Plan deployment time; not a blocker |
| DynamoDB GSI eventual consistency | Low -- no concurrent writes in single-user | Low | Single user; no mitigation needed |

---

## High Complexity/Uncertainty Tasks Requiring Attention

**Step 9: CDK Infrastructure — Constructs and Stack**
- Complexity: Large (3 CDK constructs + main stack + 11 Lambda function definitions)
- Uncertainty: Medium (NodejsFunction monorepo workspace resolution is the primary risk)
- Recommendation: Test `cdk synth` as early as possible. If workspace resolution fails, create a spike to investigate `bundling.nodeModules`, `depsLockFilePath`, or alternative bundling approaches.

**Step 5: Recipe CRUD Lambda Handlers**
- Complexity: Large (5 handlers with DynamoDB TransactWrite, GSI queries, tag management)
- Uncertainty: Medium (tag index item management in create/update/delete adds complexity)
- Recommendation: Implement createRecipe first as it establishes the TransactWrite pattern; other handlers follow the same DynamoDB interaction patterns.

**Step 13: Meal Plan Page and WeeklyGrid Component**
- Complexity: Large (7x3 grid, recipe selector, week navigation, deleted recipe handling)
- Uncertainty: Medium (recipe selector UX needs a design decision)
- Recommendation: Start with a simple `<select>` dropdown for recipe selection; iterate if needed.

---

## Definition of Done (Task Level)

- [ ] All 16 implementation steps completed
- [ ] All acceptance criteria from the specification verified
- [ ] Unit tests passing: key builders, shopping list aggregation, week utilities
- [ ] Integration tests passing: recipe CRUD, meal plan operations, shopping list generation (against DynamoDB Local)
- [ ] Full stack deployed via CDK (DynamoDB + API Gateway + Lambda + S3 + CloudFront)
- [ ] Pre-seeded starter recipes available (at least 5 with complete data)
- [ ] Primary user flow verified: browse recipes -> assign to meal plan -> generate shopping list -> check items
- [ ] Alternative flows verified: edit/delete recipes, week navigation, tag filtering, title search
- [ ] Error handling verified: title validation, deleted recipe display, empty states
- [ ] No browser console errors during normal user workflows
- [ ] Pages load within 3 seconds on broadband connection
- [ ] Application accessible via public CloudFront URL
- [ ] Zero idle cost: all services on pay-per-request/on-demand billing
- [ ] Code reviewed and merged to main branch
