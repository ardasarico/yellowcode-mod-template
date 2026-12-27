# YellowCode mod

This repo is a mod for [YellowCode](https://yellowcode.ardasari.co), a terminal UI for coding agents. A mod is
TypeScript that YellowCode loads with Bun, with no build step. It can add commands, shortcuts, panes, sidebar
sections, dialogs, tool rows, code fences, overrides, tools for the agent and MCP servers.

## Read first

- The API: <https://github.com/ardasarico/YellowCode/blob/main/docs/mod-api.md>. Inside YellowCode, load the `yellowcode-mods` skill
  instead: it holds the API of the installed version and four example mods.
- A walk-through: <https://github.com/ardasarico/YellowCode/blob/main/docs/mod-api.md#a-first-mod>.
- The types are in `node_modules/@yellowcode/mod`. When they and the docs disagree, the types win.

## Files

- `yellowcode-mod.json`: the manifest. `id` must equal the name of the mod's folder under `~/.yellowcode/mods/`.
- `index.tsx`: the entry. Its default export is `defineMod(...)` from `yellowcode/mod`.

## Work like this

1. Write the code, then type-check with `bun run check`.
2. To try it, the repo must be linked into the mods folder: `mkdir -p ~/.yellowcode/mods`, then
   `ln -s <this repo> ~/.yellowcode/mods/<id>`. A new mod
   loads on the next start of YellowCode. After that, Ctrl+R on the mod in `/mods` reloads the entry file; files it
   imports need a restart. Ask the user to do both.
3. You cannot see YellowCode's screen. Check `~/.yellowcode/logs/yellowcode.log` for lines starting `[mod <id>]`, and
   ask the user what `/mods` shows: load time, what the mod adds and its last error.

## Rules

- A mod that throws in `setup`, a handler or a view is turned off at once. An error in a timer or a promise
  of yours turns the mod off too: catch what may fail in normal use, such as a `fetch`, and log it with `mod.log`.
- `setup` has 5 seconds. Start timers, sockets and processes on the first event or command, not in `setup`.
- A mod runs with no sandbox. Add no network calls or file writes the user did not ask for.
- To be listed on the Marketplace, keep to the rules under "Get listed" in `README.md`.
