# Plan — Minimal Read/Write Editor (Proof of Concept)

Status: **draft, for lock-down before any code.**

The smallest vertical slice that proves writedown's core loop: load one markdown
file from a real GitHub repository into an editor, change it, and save it back as
a commit — all through the `GitBackend` seam. Auth is deliberately deferred; this
proves content read/write in isolation.

## Goal

One file. One textarea. One Save button. A real commit on GitHub.

Success is watching an edit made in the browser appear as a commit in the target
repository, with the new content, through the seam — nothing more.

## Scope

**In:**

- A `GitBackend` seam (`src/lib/git/`) with `readFile` and `commit`.
- A single, hard-coded target file path (a plain `.md` for now).
- A minimal editor page: load content into a `<textarea>`, edit, Save.
- One repository, addressed by an environment variable.

**Out (deferred, on purpose):**

- Auth — GitHub App, device flow, OAuth, cookie session. Replaced here by a
  throwaway env token (see below).
- File listing / repo tree / navigation.
- TextBundle handling (`.textbundle`, `info.json`, assets) — target a bare `.md`.
- Multiple files, tabs, autosave/debounce, conflict-resolution UI.
- Settings, the database, and the `SettingsRepository`.
- Styling beyond the bare minimum.

## The auth shortcut (temporary, and quarantined)

For this POC the GitHub token comes from `.env.local`, **not** from the auth
system in `docs/SPEC.md`. This is dev scaffolding, and it is confined to one
place — the factory that constructs the backend from the environment. The rest
of the app only ever sees the seam interface, so when real auth lands (final
bite) the token source changes in exactly one file and the editor is untouched.

The token is a **fine-grained Personal Access Token** scoped to the single target
repo with Contents read/write. It never enters committed code — only `.env.local`
(git-ignored). `.env.example` documents the variable names with placeholder
values.

Environment variables:

| Variable            | Example                 | Purpose                       |
| ------------------- | ----------------------- | ----------------------------- |
| `GITHUB_TOKEN`      | `github_pat_…`          | Throwaway fine-grained PAT    |
| `GITHUB_REPO`       | `owner/writedown-notes` | Target repository             |
| `GITHUB_FILE_PATH`  | `notes/hello.md`        | The single file we read/write |

## Architecture

- All GitHub access goes through **`GitBackend`** (`src/lib/git/`), per the spec.
  The editor and routes never call Octokit directly.
- The backend is constructed once from the environment (`fromEnv`), so the token
  source is a single, swappable seam edge.
- Initial content is read **server-side** (the page is a server component) and
  passed to a small **client** editor component that owns the textarea state.
- Save is a **server action** that calls `commit`.
- Node runtime (we base64-decode blob content with `Buffer`).

### Seam interface (target for the POC)

Grows across the bites; final POC shape:

```ts
type RepoFile = {
	path: string;
	text: string;
	sha: string; // blob sha, for optimistic concurrency
};

type FileChange = {
	path: string;
	text: string;
};

interface GitBackend {
	readFile(path: string): Promise<RepoFile>;
	commit(changes: FileChange[], message: string, options: {
		baseSha: string; // the sha read earlier; write fails (409) if stale
	}): Promise<void>;
}
```

- Start on GitHub's **Contents API** (simple single-file read/write), per the
  spec. Graduate to the Git Data API later, when assets need atomic multi-file
  commits — out of scope here.
- Conflict handling is optimistic: pass the `sha` read earlier; a 409 surfaces as
  an error. No retry/merge UI in the POC.

## The bites

Each bite is independently runnable and reviewable. Stop for review between them.

### Bite 1 — the seam, read only

- Add `@octokit/rest`.
- `src/lib/git/gitBackend.ts` — interface + `RepoFile` (just `readFile` for now).
- `src/lib/git/githubBackend.ts` — Octokit `readFile` implementation.
- `src/lib/git/index.ts` — barrel export.
- `src/lib/git/githubBackend.test.ts` — unit test with Octokit mocked
  (decodes base64, returns `path`/`sha`, rejects directories).
- **Verify:** `npm run test`. No UI yet.

### Bite 2 — read path on screen

- Read the relevant App Router docs (`node_modules/next/dist/docs/01-app/…`)
  before writing the page — this Next.js diverges from prior versions.
- `src/lib/git/fromEnv.ts` — build the backend from `GITHUB_*` env vars.
- A route (e.g. `/edit`) whose server component reads `GITHUB_FILE_PATH` via the
  seam and renders the text into a client `<Editor>` textarea.
- **Verify:** `npm run dev`, open the page, see the file's real content.

### Bite 3 — write path

- Grow the seam: add `commit` to the interface + Octokit implementation.
- A server action `saveFile(text, baseSha)` that commits the change.
- Wire the Save button; pass the `sha` from the initial read for optimistic
  concurrency.
- **Verify:** edit in the browser, Save, confirm the commit + new content on
  GitHub.

### Bite 4 — later, not part of this POC

Swap `fromEnv` for the real session/device-flow token behind the same seam. The
editor and routes do not change.

## Files this plan touches

```
.env.example                       # + GITHUB_TOKEN / GITHUB_REPO / GITHUB_FILE_PATH
src/lib/git/index.ts               # barrel
src/lib/git/gitBackend.ts          # interface + types
src/lib/git/githubBackend.ts       # Octokit implementation
src/lib/git/githubBackend.test.ts  # colocated unit test
src/lib/git/fromEnv.ts             # env → backend (Bite 2)
src/app/edit/page.tsx              # server component, reads file (Bite 2)
src/app/edit/components/editor.tsx # client textarea + Save (Bite 2/3)
src/app/edit/actions.ts            # server action: saveFile (Bite 3)
```

## Conventions (from AGENTS.md)

Tabs, 80 columns, `@/*` alias, named exports, `function` declarations for
components, directory-module barrels (`index.ts` re-exports only), colocated
`.test.ts`, and — the load-bearing one — **all git access through the
`GitBackend` seam**.

## Open questions to lock before coding

1. **Target repo + file** — which repo and file path should the POC hit? Needs an
   existing repo and a bare `.md` file to start from.
2. **Octokit vs. raw `fetch`** — plan assumes Octokit (spec names it). Raw `fetch`
   would drop the dependency; the seam hides either. Keep Octokit?
3. **Route name** — `/edit` acceptable as the throwaway POC route?
4. **Save trigger** — explicit Save button for the POC (autosave/debounce is
   deferred). Confirm.
5. **Commit message** — fixed string (e.g. `Update <path>`) for now?
