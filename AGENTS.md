# AGENTS.md — RollFor

WoW **1.12.1** (`## Interface: 11200`) addon: automated item roller with soft-res
(raidres.top) and master-loot tooling. Fork auto-syncs from `sica42/RollFor`.
**1.12-only** — BCC/TBC support (`libs/bcc`, `src/bcc`, `RollFor-BCC.toc`) was
removed; do not re-add it.

Shared vanilla/Lua-5.0 conventions (this/arg1..N/getn/tinsert/math.mod/…, no
"modernization") live in the workspace-root `AGENTS.md` (`../AGENTS.md`).

## Verify
- No build/test/lint/CI for addon code; verify in-game via `/reload`.
- `luac -p` is syntax-only and false-positives on valid 1.12 code (system Lua 5.4).
  Don't treat it as a gate. (CI is only release-packaging + upstream-sync.)

## Architecture
- **Load order = `RollFor.toc` order.** `main.lua` is LAST; it's the composition
  root — entry point `M.on_player_login()` wires everything via constructor injection.
- Everything hangs off the global `RollFor` table (`RollFor = RollFor or {}`,
  `local m = RollFor`).
- Each `src/Xxx.lua` registers a module class at the bottom (`m.Xxx = M`);
  `M.new(...)` returns an instance (table of functions). `main.lua` does
  `M.xxx = m.Xxx.new(dep1, …)`. Module `FooBar` ↔ instance `foo_bar`.
- WoW/Lua globals are captured once in `modules.lua`: `m.api = getfenv()` and
  `m.lua` (format/time/…). Route all WoW-API access through `m.api`/`M.api()`, not
  raw globals. House helpers (use these): `m.colors.*`, `m.pretty_print`, `m.getn`,
  `m.mod`, `m.dump`/`m.pdump`, `m.map`, `m.filter`, `m.find`.

## Gotchas
- New `src/*.lua` must be added to `RollFor.toc` in dependency order AND instantiated
  in `main.lua`.
- `Bindings.xml` calls `RollFor.key_bindings.*` in the GLOBAL namespace, so
  `m.key_bindings = m.KeyBindings.new(M)` must stay on the global `RollFor` (not
  main.lua's local `M`).
- SavedVariables `RollForDb` / `RollForCharDb` (declared in toc) are accessed only
  via the `m.Db.new(db)` proxy — never the raw globals.
- Optional integrations only: pfUI (loot frame/fonts) and SuperWoW (auto-loot coins,
  `SUPERWOW_VERSION`). No required client DLLs.
- Per-module debug ring-buffer: `M.debug.add("…")`; in-game `/rf debug
  show/enable/disable/toggle <Module>`.
- Fork-specific `Client.lua` + `ClientBroadcast.lua` push roll state over raid/party
  chat (chunked/compressed); routed in `main.lua` `M.on_chat_msg_addon` by prefix.

## Versioning & workflows
- Bump `RollFor.toc` `## Version:` (single source; read via `GetAddOnMetadata`). Keep
  README "New in this fork" in sync.
- `.github/workflows/rothiss-sync.yml` hourly rebases this fork onto `sica42/RollFor` `main` →
  `master` and **can clobber local edits to shared files** (README/toc/libs).
- `.github/workflows/release.yml` packages `RollFor-<ver>.zip` on tag `v*`.
- `.gitattributes` enforces LF — keep it that way.

## Git policy

Personal-use fork — no upstream pull requests. Never run `git commit`, `git push`,
`git pull`, `git merge`, or `git rebase`; only read-only commands (`git diff`,
`git status`, `git log`, `git show`). Upstream sync is handled by the CI
`rothiss-sync.yml` (rebase + Discord alert on conflict); leave committing/pushing
to the maintainer.

