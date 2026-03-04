# Meal Planner App — Design Document

## Overview

A single-user meal planning web application. Store recipes, plan weekly meals by assigning recipes to day/meal slots, and auto-generate consolidated shopping lists.

**Stack**: TanStack Start (TypeScript SPA), AWS CDK (TypeScript), CSS Modules, AWS serverless (scale-to-zero)

## Architecture

```
CloudFront CDN
├── S3 (SPA static assets) ← TanStack Start static build
└── API Gateway HTTP API → Lambda (one per route) → DynamoDB (single table)
```

- **Frontend**: TanStack Start built as static SPA, deployed to S3, served via CloudFront
- **API**: API Gateway HTTP API + individual Lambda functions per route
- **Database**: DynamoDB single-table design (on-demand billing)
- **Infrastructure**: Single CDK stack
- **Cost at rest**: $0 (all services scale to zero)

## Data Model (DynamoDB Single Table)

| PK | SK | Entity | Attributes |
|---|---|---|---|
| `RECIPE#<id>` | `METADATA` | Recipe | title, description, servings, prepTime, cookTime, tags[], imageUrl |
| `RECIPE#<id>` | `INGREDIENT#<idx>` | Ingredient | name, quantity, unit, category |
| `RECIPE#<id>` | `STEP#<idx>` | Step | order, instruction |
| `MEALPLAN#<weekId>` | `<day>#<meal>` | MealPlanEntry | recipeId, day (mon-sun), meal (breakfast/lunch/dinner) |
| `SHOPLIST#<weekId>` | `ITEM#<name>` | ShoppingItem | name, quantity, unit, checked, category |

- `weekId` = ISO week format `2026-W10`
- GSI1: `GSI1PK=TAG#<tag>`, `GSI1SK=RECIPE#<id>` — filter recipes by tag

## API Routes

| Method | Route | Lambda | Description |
|--------|-------|--------|-------------|
| `GET` | `/api/recipes` | `listRecipes` | List all recipes, optional `?tag=` filter |
| `POST` | `/api/recipes` | `createRecipe` | Create recipe with ingredients + steps |
| `GET` | `/api/recipes/:id` | `getRecipe` | Full recipe with ingredients + steps |
| `PUT` | `/api/recipes/:id` | `updateRecipe` | Update recipe |
| `DELETE` | `/api/recipes/:id` | `deleteRecipe` | Delete recipe + related items |
| `GET` | `/api/meal-plans/:weekId` | `getMealPlan` | Get meal plan for a week |
| `PUT` | `/api/meal-plans/:weekId` | `upsertMealPlan` | Set/update meal assignments |
| `POST` | `/api/meal-plans/:weekId/shopping-list` | `generateShoppingList` | Aggregate ingredients from assigned recipes |
| `GET` | `/api/shopping-lists/:weekId` | `getShoppingList` | Get shopping list |
| `PATCH` | `/api/shopping-lists/:weekId/items/:name` | `toggleShoppingItem` | Check/uncheck item |
| `POST` | `/api/seed` | `seedRecipes` | Populate starter recipes from bundled JSON fixture |

Shared Lambda Layer: DynamoDB client, table name config, shared TypeScript types.

## Frontend Pages

| Route | Page | Description |
|-------|------|-------------|
| `/` | Dashboard | This week's meal plan overview + quick actions |
| `/recipes` | Recipe List | Grid of recipes with tag filtering and search |
| `/recipes/new` | Add Recipe | Form with dynamic ingredient/step lists |
| `/recipes/:id` | Recipe Detail | Full recipe view |
| `/recipes/:id/edit` | Edit Recipe | Pre-filled edit form |
| `/meal-plan` | Weekly Planner | 7-day grid (Mon-Sun) x 3 meals. Select recipes into slots |
| `/shopping-list` | Shopping List | Generated list grouped by category with checkboxes |

## Key Components (CSS Modules)

- `RecipeCard` — thumbnail, title, tags, cook time
- `RecipeForm` — title, description, dynamic ingredient/step lists
- `WeeklyGrid` — 7 columns x 3 rows for meal assignments
- `ShoppingList` — grouped checkable items
- `TagFilter` — clickable tag chips

## Data Fetching

TanStack Query for server state, calling API Gateway endpoints.

## Decisions

- Single user, no auth (can add Cognito later)
- Pre-seeded starter recipes via `/api/seed`
- HTTP API (not REST API) for cost efficiency
- One Lambda per route for independent scaling and smaller bundles
- CSS Modules (not Tailwind) per user preference
