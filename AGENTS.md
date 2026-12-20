# Shopping List Agent Instructions

# Development

Set `ALLOWED_DEV_ORIGINS` to a comma-separated list of hostnames that may access Vite development resources.

Use TanStack Start `createServerFn` for application reads and mutations. Do not add custom API routes
or React Server Components. Keep database and AI code on the server. Enable SSR for application routes.
Keep the existing E2E test files unchanged during the framework migration.

## Dependencies

- `minimumReleaseAge` is `0` in `pnpm-workspace.yaml`. Never add `minimumReleaseAgeExclude`
  entries unless the human explicitly names the packages to exclude.

## Agent skills

For local setup, local database state, development servers, AI Gateway validation, or browser
testing, follow `.agents/skills/local-dev/SKILL.md`.
Use `agent-browser` for manual controlled agent-led testing; use `pnpm test:e2e` for automated testing.
All browser tests must run headless. Pass `--headed false` explicitly on `agent-browser` launches. Do not open a visible browser for testing.
Run each E2E command directly with visible output. Never pipe `pnpm test:e2e`, `pnpm dev`, or `pnpm start` through `tail`, `head`, `tee`, or a pipeline. A child server can hold the pipe open after the test exits, hide progress, and look like a stall. Run the development and production E2E commands in separate tool calls with a finite timeout. If a run times out, stop it, check for leftover Vite, Node, or Chromium processes on the port, and inspect `test-results/` before retrying.

# Database Instructions

## Local PostgreSQL

- Local setup and testing are pre-approved. Install pinned dependencies and tools, run `pnpm setup:local`, migrate and seed the guarded workspace-local database, and start local development servers without asking again. This does not authorize remote database changes, production access, or bypassing authentication controls.

- Use the PostgreSQL version pinned in `.tool-versions` through mise. Do not rely on a system PostgreSQL installation.
- Keep local database state outside the repository. Use `/tmp` or another workspace-specific temporary directory.
- Use a unique local port and database name for each workspace to avoid affecting another checkout.
- Never run `db:pull --init`, `db:migrate`, or destructive SQL against production without explicit user approval and a verified direct migration URL.

## Drizzle Workflow

- `server/db/schema.ts` is the application schema source of truth after the existing database has been baselined.
- Preserve the existing quoted table and column names unless a reviewed migration intentionally renames them.
- Use `DATABASE_URL` for application queries and `MIGRATION_DATABASE_URL` only for schema operations.
- For an existing database, first introspect a disposable clone with `pnpm db:pull`, review the output, then establish the production baseline using Drizzle's supported workflow. Do not manually write migration-log rows.
- Generate migrations with `pnpm db:generate`, review the SQL and migration metadata, then apply them through a serialized deployment migration job.
- Keep foreign-key cascades intentional and covered by tests. User deletion cascades to all user-owned rows, category deletion cascades to shopping items, and pantry-area deletion cascades to pantry items.

## Query Safety

- Scope every read and mutation by the authenticated user ID.
- Verify that a target pantry area belongs to the authenticated user before creating or moving a pantry item.
- Set `updatedAt` in every application-level update unless a reviewed database trigger replaces that behavior.

---

## Project Overview

This is a TanStack Start shopping list application with AI-powered categorization, built with TypeScript, Drizzle ORM, and TailwindCSS. Route loaders fetch initial data for SSR. TanStack Query handles client reads and mutations through server functions.

## Tech Stack

- **Framework**: TanStack Start, TanStack Router, Vite, and Nitro
- **Language**: TypeScript
- **Database**: Drizzle ORM v1 RC with PostgreSQL
- **Styling**: TailwindCSS 4
- **UI Components**: Radix UI primitives
- **State Management**: TanStack Query (React Query) 5
- **Authentication**: Custom JWT-based auth with jose
- **AI Integration**: Vercel AI SDK
- **Drag & Drop**: @dnd-kit
- **Deployment**: Vercel

## Project Structure

```
├── src/
│   ├── routes/                  # File routes, SSR loaders, and layouts
│   ├── router.tsx               # Router configuration
│   └── routeTree.gen.ts         # Generated route tree
├── public/manifest.webmanifest  # PWA manifest
├── styles.css                   # Global styles and fonts
├── components/                   # React components
│   ├── ui/                      # Reusable UI components (Radix-based)
│   ├── pantry/                  # Pantry-specific components
│   ├── shopping-list.tsx        # Main shopping list component
│   ├── shopping-list-item.tsx   # Individual item component
│   ├── shopping-list-input.tsx  # Add item input
│   ├── category-list.tsx        # Category management
│   └── category-list-item.tsx   # Individual category component
├── hooks/                       # Custom React hooks
│   ├── use-shopping-list.tsx    # Shopping list state management
│   ├── use-categories.tsx       # Category state management
│   ├── use-pantry.tsx          # Pantry state management
│   └── use-*.tsx               # Other utility hooks
├── server/                      # Server functions and utilities
│   ├── *.actions.ts             # Typed createServerFn boundaries
│   ├── *.server.ts              # Server-only database and authentication logic
│   └── db/                     # Drizzle schema and client
├── services/                    # External services
│   └── ai.ts                   # AI categorization service
└── lib/                        # Utility libraries
    └── utils.ts                # Common utilities
```

## Key Features

### 1. Shopping List Management

- Add items individually or via AI-powered bulk input
- Edit item names inline
- Delete individual items
- **NEW**: Delete all items in a category group with corner delete button
- Automatic AI categorization of new items
- Real-time updates with optimistic UI

### 2. Category Management

- Create custom categories with descriptions
- Drag-and-drop reordering
- AI uses category descriptions for better item categorization
- Delete entire categories (affects categorization only)

### 3. Pantry Management

- Track items in different pantry areas
- Set expiration dates
- Manage quantities

### 4. AI Integration

- Automatic item categorization using category descriptions
- Bulk item generation from natural language prompts
- Uses Vercel AI SDK for LLM integration

## Development Commands

```bash
# Development
pnpm dev                       # Start local Vite development server

# Building
pnpm build                     # Build for production
pnpm start --port 3000          # Start the production Node.js server

# Linting
pnpm lint                      # Run oxlint checks
pnpm test:e2e                  # Run unchanged E2E tests against development
PLAYWRIGHT_PRODUCTION=1 pnpm test:e2e # Run unchanged E2E tests against production

# Database
pnpm db:generate                  # Generate a migration after schema changes
pnpm db:migrate                   # Apply reviewed migrations
pnpm db:studio                    # Open Drizzle Studio
```

## Database Agent Rules

Follow `AGENTS.md` for local PostgreSQL provisioning, Drizzle migration safety, cascade behavior, and tenant-scoped query requirements.

## Recent Implementation: Category Group Delete Button

### What was added:

- Delete button in the top-right corner of each category group
- Server action `deleteItemsByCategory` to delete all items in a specific category
- Hook `useShoppingListDeleteItemsByCategory` for optimistic updates
- Toast notifications for success/error feedback
- Proper loading states and error handling

### Files modified:

1. `server/shopping-items.actions.ts` and `server/shopping-items.server.ts` - `deleteItemsByCategory` server function and database logic
2. `hooks/use-shopping-list.tsx:8,104-117` - Added import and hook for category deletion
3. `components/shopping-list.tsx:4,7-10,21-41,67-84` - Added UI button and delete functionality

### Technical details:

- Uses Trash2 icon from Lucide React
- Button is positioned absolute in top-right corner of category header
- Includes hover effects (text-muted-foreground → text-destructive)
- Optimistic updates remove category immediately from UI
- Server action deletes all items with matching categoryId and userId
- Proper error handling with rollback on failure

## Database Schema

The app defines these PostgreSQL tables in `server/db/schema.ts`:

`User`, `Category`, `ShoppingItem`, `PantryArea`, and `PantryItem`. Foreign keys cascade from users to their records, categories to shopping items, and pantry areas to pantry items.

## State Management

The app uses TanStack Query for server state management with custom hooks:

- `useShoppingListItems()` - Fetches and caches shopping items
- `useShoppingListAddItem()` - Adds single items
- `useShoppingListAddMultiItem()` - Adds multiple items via AI
- `useShoppingListDeleteItem()` - Deletes individual items
- `useShoppingListDeleteItemsByCategory()` - **NEW**: Deletes all items in category
- `useShoppingListDeleteAllItems()` - Deletes all items

All hooks include optimistic updates for immediate UI feedback.

## Authentication

Custom JWT-based authentication using the `jose` library:

- Server-side session validation in `server/utils.ts:requireAuth()`
- Protected routes wrapped in the `_app` pathless layout
- Authentication server functions in `server/auth.actions.ts`; cookie and JWT logic in `server/auth.server.ts`
- Clear both Query and Router caches when the session changes

## AI Integration

The AI service (`services/ai.ts`) provides:

- Item categorization based on category descriptions
- Bulk shopping list generation from natural language
- Integration with Vercel AI SDK

## Deployment

The app is deployed on Vercel with:

- Automatic builds on push
- Environment variables for database and AI API keys
- PWA support with manifest and service worker

## Environment Variables

Required environment variables:

```
DATABASE_URL="postgresql://..."
SECRET_KEY_BASE="your-jwt-secret"
OPENAI_API_KEY="sk-..."  # For AI features
```

## Contributing

1. Follow the existing code patterns and conventions
2. Use TypeScript strictly
3. Follow the component structure in `/components`
4. Use validated `createServerFn` functions for data mutations
5. Include proper error handling and loading states
6. Run `pnpm lint` before committing
7. Test optimistic updates work correctly

[Runtime and dependency maintenance](docs/maintenance.md)

## TypeScript checks

Always run `tsrs` with `--fast`. The package scripts already do this. If you run `tsrs` directly, add `--fast`. If a result looks wrong, compare with `--fast false`.
