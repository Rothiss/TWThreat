# TWThreat

World of Warcraft **vanilla 1.12.1** (`## Interface: 11200`) threat meter addon for
the Octo WoW server. Cross-addon conventions live in the repo-root `AGENTS.md` (one
level up); this file only covers TWThreat specifics.

## Load order (non-obvious)

- `TWThreat.toc` loads **only `TWThreat.xml`**. `TWThreat.lua` is loaded *by the XML*
  via `<Script file="TWThreat.lua"/>` (line 3). Don't add the `.lua` to the `.toc`,
  and expect UI/frames in XML, logic in Lua.
- Main object `TWT` is a global (`_G.TWT = TWT`). Saved variable is `TWT_CONFIG`
  (`## SavedVariablesPerCharacter`).

## pfUI depends on these exact names — do NOT rename/remove

pfUI's `thirdparty-vanilla.lua` skins and docks this addon using hardcoded globals.
Removing or renaming any of them breaks pfUI at runtime and disables its chat-frame
docking:

- Frames/textures: `TWTMain`, `TWTMainTitleBG`, `TWTMainBarsBG`,
  `TWTMainSettingsButton`, `TWTMainLockButton`, `TWTMainCloseButton`,
  `TWTMainSettingsFrameHeightSlider`
- Global function: `TWTMainMainWindow_Resized()` (defined in `TWThreat.lua`, ~line 1820)

These originate from `TWThreat.xml` (`$parent*` names under `TWTMain`). If you
restructure the UI (e.g. XML → Lua), keep these names as aliases or update pfUI too.

## Fork sync (clobber risk)

`.github/workflows/rothiss-sync.yml` rebases this fork onto upstream **`MarcelineVQ/TWThreat`**
branch `master` into this fork's `master` (hourly + manual `workflow_dispatch`). Local
edits to files that also exist upstream can be overwritten on the next sync.

## Conventions / gotchas

- Vanilla 1.12 / Lua 5.0 idioms are intentional (`this`, `arg1..N`, `getglobal`,
  `getn`, `tinsert`, `strfind`, `math.mod`, `gfind`); don't "modernize". See the
  root `AGENTS.md` for the full list.
- No build/test/lint. Verify in-game via `/reload`. `luac -p` is syntax-only and
  system Lua 5.4 false-positives on valid 1.12 constructs.
- Version bump = `TWThreat.toc` (`## Title` and `## Version`) + `README.md`.
- Fonts: the settings dropdown lists 14 names in `TWT.fonts` (`TWThreat.lua`),
  resolved as `Interface\addons\TWThreat\fonts\<name>.ttf`. `RobotoMono.ttf` is the
  15th file in `fonts/` and is used only by the hardcoded `Mono` font in `TWThreat.xml`.

## Git policy

Personal-use fork — no upstream pull requests. Never run `git commit`, `git push`,
`git pull`, `git merge`, or `git rebase`; only read-only commands (`git diff`,
`git status`, `git log`, `git show`). Upstream sync is handled by the CI
`rothiss-sync.yml` (rebase + Discord alert on conflict); leave committing/pushing
to the maintainer.

