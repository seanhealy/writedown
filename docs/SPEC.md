# writedown — Specification

A minimal, distraction-free markdown editor (in the spirit of iA Writer) where
every project is a real git repository and every save is a commit. The git
repository — hosted on GitHub — is the single source of truth for all content.

- [Concept](#concept)
- [Goals](#goals)
- [Non-Goals (MVP)](#non-goals-mvp)
- [Architecture Overview](#architecture-overview)
- [Authentication & Repo Access](#authentication--repo-access)
- [Projects](#projects)
- [Content Model](#content-model)
- [Saving & Commits](#saving--commits)
- [Storage Boundary](#storage-boundary)
- [Repo Creation](#repo-creation)
- [Deployment](#deployment)
- [Divergence From the Current Scaffold](#divergence-from-the-current-scaffold)
- [Open Questions & Future Work](#open-questions--future-work)

## Concept

writedown is a no-options markdown writing tool. The differentiator is its
persistence layer: instead of a database or proprietary file format, each
"project" is backed by a git repository. Markdown files and their embedded
assets (e.g. images) live as ordinary files in that repository, and saving
produces git commits.

The user brings their own GitHub repository. writedown is a web app — accessible
from anywhere — but the data belongs to the user: it is a normal git repo they
can clone, inspect, and take elsewhere at any time.

## Goals

- A clean, minimal editing experience modelled on iA Writer.
- Markdown documents and embedded image assets, stored as real files.
- Each save is a git commit; the repo is the canonical history.
- The user owns and controls their data (their GitHub repo).
- Access from anywhere (it is a hosted web app).
- Serverless-friendly: no persistent server filesystem required.
- Provider-agnostic _by design_ behind a seam, even though the MVP targets
  GitHub only.

## Non-Goals (MVP)

- Multi-user collaboration, sharing, or real-time editing.
- A merge/conflict-resolution UI (conflicts are surfaced, not resolved in-app).
- Support for git hosts other than GitHub (the seam allows it later).
- In-app repository creation (see [Repo Creation](#repo-creation)).
- Rich configuration / preferences ("no options" is a feature) — beyond the two
  curated settings (font + theme).
- A content or identity database — the only database tenant is per-user settings
  (see [Storage Boundary](#storage-boundary)).

## Architecture Overview

The entire backend depends on a single external service: **GitHub**. It provides
authentication, content storage, and the project registry all at once.

```
Browser — the editor
   │  (never talks to GitHub directly)
   ▼
Next.js (App Router) on Vercel — serverless
   ├─ Auth: GitHub App sign-in, encrypted JWT cookie session
   │     └─ session carries GitHub identity + user access token
   ├─ Route handlers / server actions
   ├─ GitBackend (the seam): Octokit, GitHub user access token
   └─ SettingsRepository → database (per-user font + theme only)
          │
          ▼
      GitHub  ←  auth · content · project registry, all of it
```

Three responsibilities, one provider:

- **Identity** — who is signed in (GitHub user-to-server OAuth).
- **Content** — every markdown file and asset (GitHub repository contents).
- **Project registry** — which repos are projects (the GitHub App installation's
  selected repositories).

## Authentication & Repo Access

Auth and repository access are handled by a **single GitHub App** rather than a
separate auth provider plus a separate access token. A GitHub App provides both
user identity and _permission-scoped_ repository access (the app literally
cannot touch repositories the user did not grant).

**One credential type everywhere: the GitHub user access token.** writedown is a
stateless pass-through to GitHub — it mints no tokens of its own and stores no
credentials server-side. Both the browser and headless agents authenticate with
a GitHub _user access token_ obtained from the same App, and every GitHub call is
made with that token. Because the token is gated by the installation, it
physically cannot reach repositories the user did not grant.

User authorization tokens are configured **not to expire** (a GitHub App
setting), so there are no refresh tokens to store and no server-side token
lifecycle to manage. Independent revocation comes from each surface holding its
_own_ grant, not from any writedown-issued token.

### Browser (UI)

App-initiated and login-first, matching the experience of tools like Vercel:

1. Landing page → "Sign in with GitHub".
2. GitHub shows authorization + the native "select repositories" picker ("All
   repositories" or "Only select repositories").
3. GitHub redirects back to writedown with an OAuth `code` and an
   `installation_id`.
4. The `code` is exchanged for a **user access token**, sealed in the encrypted
   JWT cookie session (identity + the token itself, never exposed to client JS).
5. All content and project-list operations use that user token directly.

This relies on two GitHub App settings: app-initiated installation (via the
app's install URL) and "Request user authorization (OAuth) during installation"
(so identity and repo selection happen in one round trip). The installation is
still how projects are discovered
(`GET /user/installations/{id}/repositories`) — writedown simply never mints
installation tokens.

### Agent (MCP)

Headless clients cannot use the browser cookie, so each agent holds its own
GitHub user access token, acquired via GitHub's **OAuth Device Flow** against the
same App:

1. The agent requests a device + user code (`POST /login/device/code`).
2. The user visits `github.com/login/device` and enters the short code.
3. The agent polls for the user access token and stores it in its own local
   config.
4. The MCP server receives that token as a bearer credential and forwards calls
   to GitHub — storing nothing.

This is a **public-client** flow: no client secret lives on the agent side.
Because the agent's token is a separate grant from the browser's, it can be
revoked independently on GitHub.

Sessions are stateless: the encrypted JWT cookie carries identity and the user
token. No session database — and, for the MVP, no credential database — is
required.

> Note: exact GitHub App permissions, endpoints, and token semantics must be
> confirmed against GitHub's current REST documentation before implementation.

## Projects

A "project" is simply a GitHub repository the user has granted to the
installation. The installation's selected-repositories set _is_ the project list
— there is no separate registry to maintain.

- **List projects:** query the installation's accessible repositories (e.g.
  `GET /user/installations/{id}/repositories`).
- **Add / remove a project:** the user adjusts the selected repositories via
  GitHub's "Configure" screen (deep-linked from the app).

Because this set lives durably on GitHub and is queryable on each sign-in, the
project list is available from any device with no client-side or database
storage.

## Content Model

All GitHub interaction is isolated behind a single seam, the **GitBackend**, so
the rest of the app never depends on GitHub-specific APIs directly. This mirrors
the repository pattern already used for data access, applied to the content
host.

```
src/lib/git/
  index.ts            barrel export
  gitBackend.ts       the interface + shared types
  githubBackend.ts    Octokit implementation
```

The interface is intentionally small (conceptually):

- `listFiles()` — enumerate documents/assets in the repo.
- `readFile(path)` — fetch a file's content and its blob `sha`.
- `commit(changes, message)` — write one or more files as a single commit.
- `listHistory(path)` — a file's commit history.

Repository conventions — **TextBundle note bundles**:

A note is a [TextBundle](http://textbundle.org/spec/): a directory with a
`.textbundle` extension containing the markdown in `text.md`, referenced assets
in an `assets/` subdirectory, and an `info.json` metadata file. writedown adopts
this open standard rather than a private format, so notes remain interoperable
with other TextBundle-aware editors (Ulysses, Bear, and others in the iA Writer
family).

```
Today.textbundle/
  text.md           the markdown (fixed name; the dir name is the title)
  info.json         { "version": 2, "type": "net.daringfireball.markdown" }
  assets/
    diagram.png     referenced as ![](assets/diagram.png)
Ideas.textbundle/
  text.md           a note with no assets has no assets/ dir
  info.json
journal/
  2026/
    Trip.textbundle/  notes can nest inside organizing folders
      text.md
      info.json
      assets/photo.png
```

- **The `.textbundle` directory is the note.** Its name (minus the extension) is
  the note's title; the markdown is always `text.md`, so there is no ambiguous
  inner filename and the title is never lost.
- **Assets are bundled per note** in `assets/`, referenced by self-relative
  links prefixed with `assets/`. Links are therefore depth-independent: the same
  `assets/x.png` works no matter how deeply the note is nested.
- **A note and its assets move, copy, and delete as one unit** — no orphaned
  assets, no global dumping ground.
- **Folder vs. note rule:** the `.textbundle` extension is self-identifying — a
  directory ending in `.textbundle` is a note; any other directory is an
  organizing folder. Notes can be grouped in arbitrary folder hierarchies.
- **`info.json`** records the format version (2) and text type, and is a clean,
  non-polluting home for any writedown-specific metadata later (stored in a
  nested, app-scoped dictionary per the spec).
- **TextBundle, not TextPack.** writedown uses the unzipped directory (package)
  variant, never the zipped `.textpack`, so git can diff individual files.
- **Renames are programmatic.** Renaming a note rewrites the `.textbundle`
  directory in a single atomic commit (via the Git Data API); the fixed
  `text.md` inner name means a rename only touches the directory path.

Implementation notes:

- Start with GitHub's Contents API for simple single-file reads and writes.
- Graduate to the Git Data API (blobs → tree → commit → ref) when embedding
  images, so a markdown file and its asset land in one atomic commit. The Git
  Data API is also the path to commit roll-up later.

## Saving & Commits

- Saving is **debounced**, not on every keystroke, to keep the commit history
  meaningful and stay within API limits.
- The exact granularity (debounce interval, roll-up / amend within an editing
  session vs. one commit per save) is **deferred**. The MVP may begin with one
  commit per save via the Contents API and refine later.
- **Conflict handling is optimistic and minimal.** Each write includes the blob
  `sha` read earlier; if the repo changed elsewhere the write fails (HTTP 409),
  and the app re-fetches and retries. For a single user this is rare. No merge
  UI in the MVP.

## Storage Boundary

The defining constraint: **content and identity live in git, never duplicated
into an app-owned database.** The database exists, but only for a narrow third
category — per-user application settings that are neither content nor session.

Three tenants, each with a strict remit:

- **GitHub** — all content (markdown + assets), history, project registry, and
  identity source.
- **Session** — encrypted JWT cookie (identity + user access token). No session
  database.
- **Database** — per-user **settings only** (font + theme). Never content, never
  identity, never a mirror of anything that lives in git.
- **Client** — transient editor state only.

The settings are the deliberate, curated exception to "no options is a feature":
choice of iA Writer face (Duo / Mono / Quattro) and light / dark / system theme,
global to the user across every repo. They earn the database because they are
per-user, cross-device, and belong to no single repo — a cookie would be
per-device and a repo file has no owner. They are read server-side during SSR
(the session already identifies the user) so the first paint renders the correct
theme with no flash.

The repository pattern from `AGENTS.md` applies: a single `SettingsRepository`
keyed to the GitHub user id, UUID primary key, defined in `src/db/schema.ts`. No
route or component touches `db` directly.

If a further feature ever needs app-owned relational data (sharing, analytics, a
fast document index), it is an additive change on the same database — not a
precondition, and not a licence to widen this boundary casually.

## Repo Creation

Creating a new repository from within the app is possible (acting as the user
via the user token, optionally from a template), but it requires the broader
"Administration: write" permission, a heavier trust ask than the "Contents:
read/write" needed merely to edit files.

**MVP decision:** ship with **Contents-only** permissions. The (single) user
creates the repository on GitHub and selects it. In-app repository creation is a
fast-follow once it justifies the broader permission.

## Deployment

Pure serverless, no persistent volumes:

- **Vercel** — the Next.js App Router app.
- **GitHub** — auth, content, and project registry (the only external service).

## Divergence From the Current Scaffold

The scaffold ships with Drizzle ORM, a Neon (serverless Postgres) connection,
and a repository pattern for database access; project documentation (`AGENTS.md`
/ `CLAUDE.md`) is written around that stack. The architecture above keeps that
database, but narrows it to a single tenant — per-user settings (see
[Storage Boundary](#storage-boundary)).

Planned changes (to be made _after_ this spec is committed):

- Keep Drizzle + Neon, but use them **only** for the `SettingsRepository`. The
  `src/db/**` scaffold stays; the schema starts empty until settings land.
- Do not introduce Clerk; auth is the GitHub App with GitHub user access tokens.
- Update `AGENTS.md` / `CLAUDE.md` to reflect the GitHub-first, settings-only
  database boundary and the `GitBackend` seam.

## Open Questions & Future Work

- **Commit granularity** — final debounce / roll-up strategy.
- **Second git provider** — a `gitlabBackend.ts`, or swapping in an
  `isomorphic-git` backend (host-agnostic, runs in-memory server-side) behind
  the same seam.
- **In-app repo creation** — and the Administration permission it requires.
- **Loose-`.md` support** — a strict TextBundle convention means pre-existing
  bare `.md` files are not recognized as notes. Planned approach: surface bare
  `.md` files as plain notes, and **promote** `foo.md` into a `Foo.textbundle/`
  (with `text.md` + `info.json` + `assets/`) automatically the first time an
  asset is attached.
- **MCP server** — an MCP server that lets external clients read and edit notes.
  It is a **stateless pass-through**: each agent gets its own GitHub user access
  token via the OAuth **Device Flow** (see
  [Authentication & Repo Access](#authentication--repo-access)) and presents it
  as a bearer credential; the server forwards calls to GitHub and stores nothing.
  No credential database is required for the MVP. A writedown-issued credential
  store (opaque MCP token → GitHub access) only earns its place with later
  features — provisioning agent access without the user handling GitHub tokens,
  central in-app revocation, acting as the App's bot identity, or multi-user /
  teams.
- **Document index cache** — a database-backed index if listing from GitHub
  becomes slow at scale.
- **Additional login providers** — Auth.js supports more if non-GitHub identity
  is ever needed.
- **Auth implementation** — Auth.js (NextAuth v5) vs. a thin custom OAuth flow.
