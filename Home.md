GitGud Desktop is a Git client you can reshape. The engine is C++ over
libgit2; everything above it (layouts, skin, menus, shortcuts, whole
workflows) is XML and Lua that reloads while the app runs. No recompiling,
no restarting.

It ships with two interfaces similar to other popular revision control
software. The default one has changes and history side by side, a commit
graph, undo, interactive rebase, and a merge tool. The Depot interface has
pending changelists, shelving, a revision graph, and separate diff windows.
Pick one on first launch and switch whenever you like.
Treat it as a starting point: move it around, re-theme it, strip it down, or
build something different on the same engine.

## Using GitGud

- **[Getting Started](Getting-Started)**: install, pick an interface, open a
  repository, sign in, and stay up to date.
- **[Using the Default UI](Using-the-Default-UI)**: a tour of the default
  interface, from your first commit to resolving conflicts.
- **[Using the Depot UI](Using-the-Depot-UI)**: the changelist-based
  interface, and how its changelists and shelves map onto Git.
- **[Perforce Workspaces](Perforce)**: using GitGud with a Perforce server
  (in development), and how to keep developing that backend.

## Changing GitGud

- **[Modding](Modding)**: how the interface is put together, the live edit
  loop, adding your own panels, menus, and commands.
- **[Lua API](Lua-API)**: every `gitgud.*` function and event scripts can use.
- **[Building](Building)**: set up the toolchain and build from source.
- **[Principles](Principles)**: the rules the code is built around.
