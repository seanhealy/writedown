<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may
all differ from your training data. Read the relevant guide in
`node_modules/next/dist/docs/` before writing any code. Heed deprecation
notices.

<!-- END:nextjs-agent-rules -->

# AGENTS.md

## What writedown Is

A distraction-free, iA Writer–style markdown editor. Every project is a real git
repository on GitHub; every save is a commit. **The user's GitHub repo is the
single source of truth — content is never copied into an app database.**

Read `docs/SPEC.md` before changing architecture. Key constraints:

- Content (markdown + assets) lives in git. Never duplicate it into a database.
- Browser identity and tokens live in an encrypted JWT session cookie — no
  session database.
- The client holds transient editor state only.
- All git access goes through the **`GitBackend`** seam — never call GitHub
  directly from routes or components.

The database is reserved for **server-side state that has no browser session** —
the first case is the upcoming MCP credential store (see `docs/SPEC.md`). It is
never a home for content. If a feature seems to need the database for content or
identity, re-read the spec first.

## Tech Stack

- **Framework:** Next.js (App Router)
- **Language:** TypeScript
- **Source of truth:** GitHub repos via the `GitBackend` seam
- **Linter/Formatter:** Biome (JS/TS/CSS/JSON); Prettier (MD/HTML)
- **Testing:** Vitest + Testing Library
- **Node version manager:** Volta

## Project Structure

`src/` layout with the App Router:

```
src/
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   └── components/   # Global, reusable components
├── utilities/        # Shared helpers (each with a colocated .test.ts)
└── ...
```

- Put **global components** in `src/app/components/`.
- Colocate **page-scoped components** in a `components/` dir next to the page.

## Component Organization

- Follow **design system patterns**: build a consistent library of reusable,
  composable UI components with clear props interfaces — not one-off inline
  markup.
- Share across pages → `src/app/components/`. Scoped to one page or parent →
  colocated `components/` dir.

## Database & Repository Pattern

Only for server-side state (e.g. the MCP credential store), never content.

- Route every database interaction through a **repository** in
  `src/db/repositories/`. Never import `db` directly in routes or components.
- Scope each repository to one domain (e.g. `CredentialRepository`).
- Use **UUIDs** for primary keys — never sequential/guessable ids.
- Define tables in `src/db/schema.ts` with Drizzle's schema API.
- After a schema change: `npm run db:generate`, then `npm run db:migrate`.

## Coding Conventions

- **Indent:** tabs. **Line width:** 80 columns.
- **Import alias:** `@/*` → `src/*`. Biome auto-organizes imports.
- Prefer named exports (except pages/layouts).
- Use `function` declarations for components, not arrow functions.
- **Order properties by importance**, not alphabetically: identifying fields
  first, core fields next, optional/metadata last.
- **Order functions by importance:** exported/primary at top, helpers below.
  Hoisting means usage order doesn't matter.
- **Use full words:** `action` not `fn`, `context` not `ctx`.
- **Prefer enumerables** (`map`, `filter`, `reduce`, `find`) over `for` loops.
- **Directory modules:** `index.ts` is a barrel export only; implementation
  lives in a named file (e.g. `gitBackend/index.ts` →
  `gitBackend/gitBackend.ts`).
- Keep it simple. Optimize for how easily the code can change — that's the only
  certainty. Don't over-engineer ahead of need.
- Follow existing patterns. Similar systems should work the same way.

## Testing

See `docs/TESTING.md`.

## Commands

| Command               | Description                      |
| --------------------- | -------------------------------- |
| `npm run dev`         | Start dev server                 |
| `npm run build`       | Production build                 |
| `npm run start`       | Start production server          |
| `npm run verify`      | Run tests + lint:fix + typecheck |
| `npm run test`        | Run tests once                   |
| `npm run test:watch`  | Run tests in watch mode          |
| `npm run db:generate` | Generate migrations from schema  |
| `npm run db:migrate`  | Run pending migrations           |
| `npm run db:push`     | Push schema directly (dev)       |
| `npm run db:studio`   | Open Drizzle Studio              |

Run `npm run verify` before submitting changes.

## Working With the Operator

- **Reference files** with project-relative paths (e.g. `src/app/page.tsx:14`),
  not absolute.
- **Slow down before writing.** Read the task fully; think through naming, file
  placement, and structure first. Don't rush to a result and clean up later.
- **Keep tests in sync.** When you change a module with a `.test` file, update
  the test in the same pass.
