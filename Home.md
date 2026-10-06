GitGud Desktop is a Git and Perforce client you can reshape. The engine is
C++ over libgit2 (and the `p4` command line for Perforce); everything above
it (layouts, skin, menus, shortcuts, whole workflows) is XML and Lua that
reloads while the app runs. No recompiling, no restarting. It runs on
Windows, Linux, and macOS.

It ships with two interfaces. The GitGud interface has changes and history
side by side, a commit graph, a branch tree, undo, interactive rebase, and a
merge tool. The Depot interface has pending changelists, shelving, a
revision graph, and separate diff windows. Both work on Git repositories and
Perforce workspaces. Pick one on first launch and switch whenever you like.
Treat it as a starting point: move it around, re-theme it, strip it down, or
build something different on the same engine.

## Using GitGud

- **[Getting Started](Getting-Started)**: install, pick an interface, open a
  repository, sign in, and stay up to date.
- **[Using the GitGud Interface](Using-the-GitGud-Interface)**: a tour of the GitGud
  interface, from your first commit to resolving conflicts.
- **[Using the Depot UI](Using-the-Depot-UI)**: the changelist-based
  interface, and how its changelists and shelves map onto Git.
- **[Perforce Workspaces](Perforce)**: using GitGud with a Perforce server,
  and how to keep developing that backend.

## Changing GitGud

- **[Modding](Modding)**: how the interface is put together, the live edit
  loop, adding your own panels, menus, and commands.
- **[Lua API](Lua-API)**: every `gitgud.*` function and event scripts can use.
- **[Building](Building)**: set up the toolchain and build from source.
- **[Principles](Principles)**: the rules the code is built around.
