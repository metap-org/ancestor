# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this directory is

`metap-org` is a **root repo of git submodules**, not a monorepo — `metap`, `metap-docs`,
`metap-lowcode`, `waap`, `metap-themes`, `design-system`, `platform-ui`, `metap-control-plane-web`, and `tenant-manager` are each an
independent git repo with its own remote/history, linked in here as a submodule (`.gitmodules`).
There is still no root build file and no cross-repo CI — this repo exists to pin which commit of
each sibling repo goes together and to hold shared cross-repo docs/scripts, not to build anything
itself. Each submodule is its own repo with its own history, and several of them already have
their own `CLAUDE.md`/`README.md` — **read the target repo's own docs before working in it.**

`metap-demo-jira` (and `metap-demo-crm`, where a checkout still has it) and `mockhub` are not submodules
(see `.gitignore`): plain local directories this root repo doesn't track.

**Precedence: this file sets the default/baseline for every repo here; a repo's own `CLAUDE.md`
can add repo-specific rules or override a default from this file, and wins inside that repo when
the two disagree.** A repo with no `CLAUDE.md` of its own (today every one except `metap`, `waap`
and `tenant-manager`)
follows this file's defaults with nothing overriding them. Silence in a repo's own `CLAUDE.md` on a
given point means this file's default still applies there too — a repo's file only needs to state
what it changes, not restate everything from here.

## Submodules

- **Fresh clone**: `git clone --recurse-submodules <this-repo-url>`, or if already cloned plain:
  `git submodule update --init --recursive`. Without this, every submodule directory is empty.
- **A submodule's own commits/branches/PRs work exactly like before** — `cd metap && git checkout
  -b ... && ... && git push` is unchanged; this root repo does not intercept or wrap that. Nothing
  about working inside one repo (this whole file's rules included) changes because it's now also a
  submodule.
- **This root repo only records a pointer** (one commit SHA per submodule, shown as `A` no
  content diff in `git status`/`git diff` here) — after a submodule's own change is pushed to its
  own remote, bump the pointer here deliberately: `git add <submodule-path> && git commit -m
  "Bump <submodule> to <short-sha-or-reason>"`. This is a separate, explicit step, never automatic
  — `git status` here shows a submodule as "modified content" only when its own working tree has
  uncommitted changes, and shows the gitlink itself as changed only once you've actually checked
  out a different commit/branch inside it.
- **Never commit a submodule bump for a change nobody asked to persist** — same "never commit
  without being explicitly asked" rule as everywhere else in this file, applied one level up: don't
  bump a pointer just because you happened to `cd` into a submodule and made a local commit there
  during unrelated work.
- `git submodule foreach 'git status --short'` is the fast way to check every submodule for
  uncommitted/unpushed work at once before assuming the tree is clean.

```
metap/                    Go platform library: metadata-driven CRUD/permission/workflow core, REST only
metap-docs/               Design docs, roadmap, ADRs, history (docs-only repo)
waap/                     The real downstream product: WAAP/Cloudflare-style portal (management, control, edge, analytics)
tenant-manager/           Tenancy service for products on `metap`: tenant registry, one database per tenant
design-system/            `@metap/ui` — Tailwind + Radix + shadcn-style component library
platform-ui/              `@metap/platform-ui` — generic list/form/detail/workflow admin UI on `@metap/ui`
metap-themes/             Theme packages built on top of `@metap/ui`
metap-lowcode/            ARCHIVED (2026-12-05): Rust-era low-code control plane; does not build against current `metap`
metap-control-plane-web/  Frontend of `metap-lowcode`; not verified against the current `platform-ui`
metap-demo-jira/          Rust-era example app; porting undecided, does not build against current `metap`
metap-demo-crm/           DROPPED (2026-12-05)
mockhub/                  Local dev stand-ins (DNS, SMTP) used by `waap`
```

Use `waap` when a real downstream app is needed to illustrate or verify something. The decisions on the Rust-era
repos are in `metap-docs/docs/roadmap/128-tenancy-out-of-core.md`, section 10.

Everything is wired together via sibling-relative paths, not package versions:
- Go modules that use the platform (`waap`, `tenant-manager`) have `replace github.com/metap-org/metap => ../metap`,
  so `metap` must be checked out next to them; Docker builds use the `metap-org` root as context.
- Frontend repos depend on `design-system`, `platform-ui` and `metap-themes` via pnpm `link:` — real sibling
  repos, not published packages. They must exist at that exact relative path.

**History**: `metap` once held everything (frontend, demo apps, low-code layer, docs) and was split into these
repos in 2026-08; its backend went TypeScript, then Rust, and is Go only since 2026-10-30. A `docs/...` path
inside `metap` means `../metap-docs/docs/...`. `crates/`, `cargo`, GraphQL and gRPC mentions in older docs are
history (`metap-docs/docs/history/`).

## Where to actually start work

There is no single build/test command for this whole directory — go into the relevant repo and use
its own tooling:

| Task | Go to |
|---|---|
| Platform primitives (CRUD, permission, workflow, query, outbox, reconciler) | `metap/` — `go build ./...`, `go test ./...`, `go test -tags integration ./...` |
| Run something end-to-end (migrate a DB, serve HTTP, portal) | `waap/` — recipe in `waap/m-deploy/README.md` |
| Tenancy (one database per tenant) | `tenant-manager/` — its own `README.md`/`CLAUDE.md` |
| Shared UI atoms/primitives | `design-system/` — `pnpm install && pnpm test` / `pnpm storybook` |
| Generic admin screens composed from those atoms | `platform-ui/` — `pnpm typecheck && pnpm lint && pnpm format:check` (consumed straight from `src/`) |
| Architecture docs, roadmap, ADRs | `metap-docs/` |

## Architectural layering (applies across every repo here)

```
design-system (@metap/ui)         — pure UI atoms, Tailwind + Radix, no business logic
        ↑ composed by
platform-ui (@metap/platform-ui)  — generic business screens (list/detail/form/workflow), no backend coupling
        ↑ consumed by
waap/m-web
        ↕ HTTP (REST/JSON only)
waap services
        ↑ built on
metap (pkg/)                      — entity-agnostic core: metadata, permission, query, workflow, outbox
        ↑ optionally plugged into
tenant-manager                    — tenant registry for a product that needs one database per tenant
```

**Strict rule enforced by convention across all of these**: no core library crate/package
(`metap`'s `pkg/`, `design-system`) is allowed to know about a specific business entity
(`crm.customers`, `jira.issues`, WAF's `Zone`, etc.). Business-entity knowledge lives only in a
downstream app (`waap`) or in composed screens (`platform-ui`). If you find yourself adding
entity-specific logic to `metap` or `design-system`, it's in the wrong repo.

Same one-way rule for UI: `platform-ui` must not hand-roll a new UI primitive — every atom, even a
small one, belongs in `design-system` (`@metap/ui`) and gets imported back. `platform-ui` only
*composes* existing `@metap/ui` components into business screens. See `platform-ui/README.md`'s
"Nguyên tắc kiến trúc" section for the history of this rule being enforced after violations were
found.

## Cross-repo conventions worth knowing before you dig into any one repo

- **Docs are written in Vietnamese by default, in every repo here** — a deliberate, explicit
  policy while the team is small (see `metap/CLAUDE.md`, where this was first stated before being
  promoted to this file). Applies unless a repo's own `CLAUDE.md` says otherwise for that repo (see
  "Precedence" above) — none currently do. Code identifiers, comments, commit messages, and each
  repo's own `CLAUDE.md` stay in English regardless, everywhere.
  Known gap: `metap-lowcode`'s docs are in English; the repo is archived, so leave them unless asked.
- **Frontend verification policy**: don't self-verify frontend changes with browser automation
  (Playwright etc.) — write the code, run typecheck/lint, then hand it to the user to check in a
  real browser themselves.
- **Reuse `metap`'s `pkg/kit/*`** (standard-library-only: env, shutdown, HTTP serve/JSON/error shape) from any Go
  repo here before hand-rolling it.
- **Tenancy**: `metap` runs one database and keeps no tenant registry; a tenant is only a routing key. `waap` has no
  tenants (customers are accounts). A product that needs tenants gets one database per tenant from `tenant-manager`.
- `waap` local ports: management API :3000, portal :8081 (Vite dev :5173), analytics :3030, config distributor
  :4100, edge :8080.

## Operational conventions that apply across every repo here, not just one

Defaults from this file per "Precedence" above — only `metap/CLAUDE.md` states them explicitly
today (that's where they were first written), but they've governed work across every repo in this
directory in practice, not just `metap`:

- **Respond in Vietnamese** (chat/explanations to the human) regardless of which repo the work is
  in — established by `metap/CLAUDE.md` but applied the same way working in `metap-lowcode`/
  `metap-demo-crm`/`metap-demo-jira`/`metap-docs` too, none of which have their own `CLAUDE.md` yet
  to say so themselves.
- **Never commit without being explicitly asked, and only the repo(s) actually named** — stage
  changes (`git add`), leave them for review, and don't treat "commit" after discussing 2 repos as
  blanket permission for every repo that happens to have pending changes at that moment.
- **Rust is left only in local or retired repos** (`mockhub`, `metap-demo-jira`, `metap-lowcode`). Before a Rust build,
  check the size of its target directory (`.shared-target` for the retired ones) and `cargo clean` past 40GB.
- **Splitting something out of a repo into a new sibling repo** (e.g. frontend
  library → `../design-system`/`../platform-ui`, demo apps → `../metap-demo-crm`/`../metap-demo-jira`,
  low-code control-plane → `../metap-lowcode`, docs → `../metap-docs`) follows the same order every
  time: create the new repo and verify it builds/tests standalone *before* deleting anything from
  the source; copy tracked files via `git ls-files` (never `find`, to avoid picking up local
  `.env`/`keys/`); `git init` the new repo and stage everything but never auto-commit it; update
  living docs (`CLAUDE.md`/`README.md`) in both repos, but never rewrite a historical
  `docs/roadmap/NN-*.md` phase entry — only add a new one, or collapse an old row to a short pointer.
