GitGud's second interface is built around changelists, like other popular
revision control software, in the Dagobah palette. It works on the same
repositories as the GitGud UI ([Using the GitGud Interface](Using-the-GitGud-Interface)). Git has no server-side
changelists, so a few changelist ideas are mapped onto Git as described
under *How changelist ideas map to Git*. Pick it on first launch or switch
to it any time ([Getting Started](Getting-Started)); switch back with *File ▸ Switch User
Interface…* or *Edit ▸ Preferences ▸ Switch User Interface…*.

Numbered steps match the numbered markers in the screenshot next to them.
On macOS, use Command wherever this page says Ctrl.

## The window

![The Depot UI's main window with its parts numbered](https://raw.githubusercontent.com/wiki/Forasp/GitGudDesktop/images/depot-window.png)

1. **Menu bar**: File, Edit, Search, View, Actions, Connection, Tools,
   Window, Help. Everything is also in the command palette (Ctrl+K).
2. **Toolbar**: Refresh, Get Latest, Submit, Check Out, Add, Delete,
   Revert, Diff, History, Time-lapse, Rev Graph, Shelve, Integrate, Fetch,
   Push. Buttons grey out when they don't apply to the selection.
3. **Address bar**: what's selected in the tree (or the Files tab) as a
   depot path: `//repo/src/main.cpp` for a file, `//repo/src/...` for a
   folder, and for several items the lowest folder that holds them all.
   Type a path and press Enter (or **Go**) to walk the tree to it.
4. **Tree pane**: *Depot* shows the repository's files as of the latest
   submitted changelist; *Workspace* shows your working folder, new files
   included. Icons show each file's state: checked out / edited (red
   check), opened for add (red plus), opened for delete (red cross), not
   added yet (?), unresolved (!), and out of date (yellow: changed on the
   remote branch since you last got it).
5. **Workspace row**: names the workspace and branch; click it to switch
   workspaces.
6. **Tabs**: *Files*, *History*, *Pending*, *Submitted*, *Branches*,
   *Labels*, *Workspaces* (the View menu shows or hides each).
7. **Log / Dashboard**: the Log lists every command GitGud ran, as the git
   command it amounts to, and its result. The Dashboard sums up the
   workspace: what to get, what to push, pending and shelved work, files to
   resolve, and your recent submits (double-click a line to act on it).

Drag the bars between panes to resize them; sizes are remembered.

Tables sort by clicking a column header and resize by dragging the header
dividers. Ctrl+click and Shift+click select several rows; right-click for
the commands that apply. The toolbar and the Actions menu work on the view
you clicked last: click a row in the tree, a table, or the Pending list to
make it the one they act on.

## Opening a workspace

A workspace is a repository folder. *File ▸ Open Workspace…* (Ctrl+O) opens
a folder you already have, *File ▸ Clone Workspace…* (Ctrl+Shift+O) clones
one, and *File ▸ New Workspace (Repository)…* creates one. The
*Workspaces* tab lists every workspace you've opened; double-click one to
switch to it. *Connection ▸ New Perforce Workspace…* sets up a workspace on
a Perforce server instead (see *On a Perforce workspace*).

## Pending changelists

![The Pending tab with the default changelist and a numbered one](https://raw.githubusercontent.com/wiki/Forasp/GitGudDesktop/images/depot-pending.png)

*Pending* lists your changelists:

1. The **default** changelist. Edited files join it by themselves; Git needs
   no check out.
2. **Numbered** changelists you create. Each shows its open files and, once
   shelved, its shelved files.
3. Each file shows what it's opened for: `#edit`, `#add`, or `#delete`.
4. **New Changelist…** (Ctrl+N) creates a numbered changelist. Drag files
   onto another changelist to move them, or right-click ▸ *Move to
   Changelist…*.
5. **Show changelists** picks *Mine* or *All users* (see *Shelving*).
6. **Check Out** (Ctrl+E) opens an unchanged file too, so it's in a
   changelist before you edit it.
7. **Revert** (Ctrl+R) throws away a file's changes; reverting an add only
   un-opens it (the file stays on disk). *Revert Unchanged Files* drops
   checked-out files you didn't edit.
8. **Submit** (Ctrl+S) commits a changelist (see below).
9. **Shelve** saves a changelist without submitting it (see *Shelving*).

New files show as *not added* until you **Mark for Add** (the **Add**
button); turn on *Preferences ▸ Show new files in the default changelist*
to list them all. **Mark for Delete** removes the file (to the Recycle Bin, or the Trash on macOS and Linux)
and opens the deletion; **Rename/Move** moves a file and opens both sides.

### Submitting

![The Submit form](https://raw.githubusercontent.com/wiki/Forasp/GitGudDesktop/images/depot-submit.png)

1. The **description** becomes the commit message.
2. **Files to submit**: exactly the files you leave checked are committed.
   *Select None* / *Select All* toggle them all.
3. **Push to *remote* after submitting** sends the commit on.
4. **Submit** commits.

*Edit ▸ Undo* takes a submit back (the changes stay pending).

## Shelving

**Shelve** snapshots a changelist's files without submitting them: GitGud
commits them on top of your current changelist onto a branch of their own,
`shelves/<you>/<change>` (Preferences sets the prefix), and, with *Share
the shelf* checked, pushes that branch so teammates can see it. Your files,
the branch you're on, and your other changes stay exactly as they were.
Shelving again replaces the shelf. *Revert checked out files after they are
shelved* clears them from your workspace.

- **Unshelve** brings the shelved files back into the workspace (into the
  changelist, or the default one). Files you haven't edited take the
  shelved version; files you have get a three-way merge, and where both
  changed the same lines the file gets conflict markers to edit.
- **Delete Shelved Files** deletes the shelf's branch, locally and, if it
  was shared, on the remote.
- *Show changelists: All users* adds shelves other people shared (every
  `shelves/…` branch on the remote); unshelve them the same way.
- A changelist with a shelf can't be submitted until the shelf is deleted.

## Submitted changelists

![The Submitted tab](https://raw.githubusercontent.com/wiki/Forasp/GitGudDesktop/images/depot-submitted.png)

1. **Filters**: folder, user, and the current branch or all branches.
2. **Submitted changelists** (commits), newest first.
3. **Details** and **Files** of the selected changelist.
4. **More…** loads older ones.

## History

![The History tab for one file](https://raw.githubusercontent.com/wiki/Forasp/GitGudDesktop/images/depot-history.png)

**History** (Ctrl+T) shows every revision of the selected file (numbered
#1…#n along its history) or folder:

1. The **revisions**. Double-click one to diff it against the one before;
   select two for *Diff Revisions*.
2. **Details** and **Files** of the selected revision.

Right-click a revision to get it, open the time-lapse view or revision
graph, branch or label from it, copy it to the current branch
(cherry-pick), or back it out.

## Branches, labels, workspaces

![The Branches tab](https://raw.githubusercontent.com/wiki/Forasp/GitGudDesktop/images/depot-branches.png)

- **Branches** **(1)**: local and remote branches with their latest
  changelist, owner, and sync state. Double-click switches the workspace to
  one; right-click to merge/integrate it, squash, rebase, compare (folder
  diff), track, rename, or delete. **Show remote branches** **(2)** hides
  or shows the remote ones; **New Branch…** **(3)** creates one. If
  uncommitted changes are in the way of switching, getting the latest, or
  a new branch, GitGud names the files and offers **Stash and continue**
  (**Get Latest** and **Get Revision** do the same).
- **Labels**: Git tags. Label any changelist from its context menu; *Push
  Labels* shares them.
- **Workspaces**: this repository's worktrees and every repository you've
  opened. Double-click to switch; *New Worktree…* adds a second workspace
  for the same repository.

## Windows

These open as separate windows (Window ▸ lists them; Esc closes one).

### Diff

Ctrl+D diffs against the have revision, Ctrl+Shift+D against any revision.

![The Diff window](https://raw.githubusercontent.com/wiki/Forasp/GitGudDesktop/images/depot-diff.png)

1. **Previous Diff** / **Next Diff** (Shift+F7 / F7) step through the
   differences.
2. **Ignore whitespace** and **Highlight words**.
3. **Swap** the sides, or **Edit File** in your editor.
4. Both versions side by side as whole files, the words that changed
   highlighted.

### Revision Graph

Ctrl+Shift+R shows the file's history across branches.

![The Revision Graph window](https://raw.githubusercontent.com/wiki/Forasp/GitGudDesktop/images/depot-revgraph.png)

1. **Branch Filter** hides or shows rows.
2. A box per revision; **rounded** where the file was added.
3. The **highlighted** box is the revision your workspace has.
4. **Slanted** where a branch started, with an arrow from the revision it
   branched from. Merges are arrows too, into a **pointed** box.
5. **Diff with Previous**, **Mark for Diff** / **Diff with Marked**,
   **Time-lapse**, and **Get Revision** act on the selected box. Zoom with
   the − / + buttons or Ctrl+= / Ctrl+-.
6. **Navigator**: the whole graph in miniature.
7. **Details** and **Integrations** of the selected revision. Double-click a
   box to diff it.

### Time-lapse View

Ctrl+Shift+T shows the file at each revision.

![The Time-lapse window](https://raw.githubusercontent.com/wiki/Forasp/GitGudDesktop/images/depot-timelapse.png)

1. Drag the **slider**, click **First** / **Prev** / **Next** / **Last**, or
   use Page Up / Page Down.
2. Every line is labelled with the **revision** that last changed it.
3. **Show** shades lines by age, or shows only that revision's changes.

### Folder Diff

Every file that differs between two changelists, labels, branches, or a
changelist and your workspace.

## How changelist ideas map to Git

| Changelist term | Here |
|---|---|
| Workspace | a working tree (repository folder or worktree) |
| Depot / #head | the repository at the latest changelist on your branch (HEAD) |
| Changelist number | a commit id (the first 8 digits shown) |
| Pending changelist | a local list of files, kept on this machine only |
| Check out | open the file in a changelist (no lock: Git has none) |
| Get Latest | pull from the branch's upstream |
| Submit | commit the changelist's files (then optionally push) |
| Shelve | a commit on a `shelves/…` branch, optionally pushed |
| Integrate / Copy | merge / cherry-pick |
| Back out | revert |
| Label | tag |
| Branch spec / stream | branch |
| Resolve | accept yours, theirs, or your edited merge of a conflicted file |

## On a Perforce workspace

Open a Perforce workspace (*Connection ▸ New Perforce Workspace…*, or any
folder with a `.p4config`) and none of the mapping above applies: pending
changelists, check out, submit, and shelves are the server's own, and every
command is the `p4` command it names. See
[Perforce Workspaces ▸ The Depot UI on Perforce](Perforce#the-depot-ui-on-perforce).

## Keyboard shortcuts

| | |
|---|---|
| Ctrl+Shift+G | Get Latest |
| Ctrl+E / Ctrl+R | Check Out / Revert |
| Ctrl+N / Ctrl+S | New Pending Changelist / Submit |
| Ctrl+D / Ctrl+Shift+D | Diff against the have revision / against… |
| Ctrl+T / Ctrl+Shift+T / Ctrl+Shift+R | History / Time-lapse / Revision Graph |
| Ctrl+Shift+I | Merge/Integrate |
| Ctrl+Shift+F / Ctrl+P | Fetch / Push |
| Ctrl+F / Ctrl+L / Ctrl+G | Find File / Go to Depot Path / Go to Changelist |
| Ctrl+1 / Ctrl+2 | Depot / Workspace tree |
| Ctrl+J / Ctrl+Shift+L | Log pane / tree pane |
| Ctrl+K | Command palette |
| Ctrl+Z / Ctrl+Y | Undo / redo |
| Ctrl+O / Ctrl+Shift+O | Open / clone workspace |
| Ctrl+, | Preferences |
| F5 | Refresh |
