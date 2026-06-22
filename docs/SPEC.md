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
- Rich configuration / preferences ("no options" is a feature).
- A relational database (see [Storage Boundary](#storage-boundary)).

## Architecture Overview

The entire backend depends on a single external service: **GitHub**. It provides
authentication, content storage, and the project registry all at once.

```
Browser — the editor
   │  (never talks to GitHub directly)
   ▼
Next.js (App Router) on Vercel — serverless
   ├─ Auth: GitHub App sign-in, encrypted JWT cookie session (no DB)
   │     └─ session carries GitHub identity + tokens
   ├─ Route handlers / server actions
   └─ GitBackend (the seam): Octokit, GitHub installation token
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

The flow is app-initiated and login-first, matching the experience of tools like
Vercel:

1. Landing page → "Sign in with GitHub".
2. GitHub shows authorization + the native "select repositories" picker ("All
   repositories" or "Only select repositories").
3. GitHub redirects back to writedown with an OAuth `code` and an
   `installation_id`.
4. The `code` is exchanged for a user token (identity), stored in the encrypted
   JWT cookie session.
5. Repository content operations use a short-lived **installation token**
   (regenerated server-side from the app's private key).

This relies on two GitHub App settings: app-initiated installation (via the
app's install URL) and "Request user authorization (OAuth) during installation"
(so identity and repo selection happen in one round trip).

Sessions are stateless: the encrypted JWT cookie carries identity. No session
database is required.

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

The defining constraint: **content lives in git, nothing is duplicated into an
app-owned database.**

- **GitHub** — all content (markdown + assets), history, project registry, and
  identity source.
- **Session** — encrypted JWT cookie (identity + tokens). No database.
- **Client** — transient editor state only.

The MVP therefore has **no relational database, no Neon, and no Clerk**. If a
future feature genuinely needs app-owned relational data (sharing, analytics, a
fast document index, cross-repo features), a database can be reintroduced at
that point — it is an additive change, not a precondition.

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
/ `CLAUDE.md`) is written around that stack. The architecture above removes the
database from the MVP.

Planned changes (to be made _after_ this spec is committed):

- Remove Drizzle, `drizzle.config.ts`, `src/db/**`, and Neon usage.
- Do not introduce Clerk; auth is the GitHub App.
- Update `AGENTS.md` / `CLAUDE.md` to reflect the GitHub-only, database-free
  architecture and the `GitBackend` seam.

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
  Because it is headless, it cannot use the browser JWT-cookie session, so it
  needs **persistent server-side credential storage** (MCP credential → GitHub
  user/installation, plus a refresh token to mint installation tokens without a
  browser round-trip). This is the first feature that genuinely reintroduces a
  database; design the credential model before the storage.
- **Document index cache** — a database-backed index if listing from GitHub
  becomes slow at scale.
- **Additional login providers** — Auth.js supports more if non-GitHub identity
  is ever needed.
- **Auth implementation** — Auth.js (NextAuth v5) vs. a thin custom OAuth flow.
