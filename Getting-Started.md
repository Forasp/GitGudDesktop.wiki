GitGud Desktop runs on 64-bit Windows and works with any Git server; no
account is needed.

## 1. Install

Download one of these from the
[latest release](https://github.com/Forasp/GitGudDesktop/releases/latest):

- **[The installer](https://github.com/Forasp/GitGudDesktop/releases/latest/download/GitGud-win64-setup.exe)**
  (`GitGud-win64-setup.exe`). It installs to Program Files, or just for you
  without administrator rights. It can also add a desktop icon and put
  `gitgud` on your PATH, so `gitgud .` in a terminal opens that folder.
- **[The zip](https://github.com/Forasp/GitGudDesktop/releases/latest/download/GitGud-win64.zip)**
  (`GitGud-win64.zip`). Unzip it anywhere and run `gitgud.exe`; nothing is
  installed.

Either way, GitGud keeps your settings in `%APPDATA%\Gitgud`, never in its
own folder, so updating or moving it doesn't lose anything.

## 2. Pick an interface

The first time GitGud starts, it asks which interface you'd like.

![The interface picker shown on first launch](https://raw.githubusercontent.com/wiki/Forasp/GitGudDesktop/images/picker.png)

1. **GitGud**, the default interface: changes and history side by side, a
   commit graph, a branch tree, undo, and a console. See [Using the Default UI](Using-the-Default-UI).
2. **Depot**: pending changelists with shelving, submitted changelists, file
   history, and revision graph, time-lapse, and diff windows. See
   [Using the Depot UI](Using-the-Depot-UI).
3. **Use an interface from a folder…** loads one you made yourself
   ([Modding](Modding) ▸ "Your own interface").

Both interfaces work on the same repositories and share your settings, so
you can switch any time:

| In | Switch with |
|---|---|
| GitGud | *File ▸ Switch user interface…*, or **Switch UI…** in *File ▸ Options…* |
| Depot | *File ▸ Switch User Interface…*, or *Edit ▸ Preferences ▸ Switch User Interface…* |

The choice is remembered for the next launch.

### Choose Git or Perforce

> Builds of `main` only for now; the latest release goes straight to the
> interface.

Next comes *Backend selection*: GitGud works with Git repositories and with
Perforce servers ([Perforce Workspaces](Perforce)). Pick a tab and a folder
for your first workspace. **Continue** unlocks once the tab has what it
needs; the tab you use is what new repositories use from then on (you can
still clone or create the other kind any time). **Cancel** skips it and
opens the interface with nothing open.

![Backend selection, Git tab](https://raw.githubusercontent.com/wiki/Forasp/GitGudDesktop/images/backend-git.png)

1. **Git** or **Perforce**. Neither is chosen at first.
2. **Local folder**: a folder that's already a repository opens as it is.
3. **Git URL to clone** into that folder. Leave it empty to start a new
   repository there. It's greyed out for a folder that's already a
   repository.
4. **Continue** opens it in the interface you picked.

![Backend selection, Perforce tab](https://raw.githubusercontent.com/wiki/Forasp/GitGudDesktop/images/backend-p4.png)

1. **Server** (`P4PORT`), like `ssl:perforce.example.com:1666`.
2. **User** on that server.
3. **Local folder**: one of your workspaces opens as it is (GitGud asks
   the server for the workspace whose root is that folder).
4. **Stream or depot path** to map into a new folder: a stream such as
   `//starfield/main`, or a classic depot folder. Leave it empty to use
   your existing workspace for the folder.
5. **Create the stream** to start a new stream on the server (a new
   repository); **Classic depot folder** when the path isn't a stream.
6. **Continue** creates the workspace, gets the files, and opens it.

Change the default later from *File ▸ Backend selection…* (GitGud) or
*Connection ▸ Backend Selection…* (Depot); there the folder is optional.

## 3. Tell Git who you are

Commits carry your name and email. Set them once (they go into your global
Git config, so the command line uses them too):

- GitGud: *File ▸ Options…* (Ctrl+,).
- Depot: *Edit ▸ Preferences…* (Ctrl+,).

## 4. Open a repository

| To | In GitGud | In Depot |
|---|---|---|
| Open a folder you already have | *Current repository ▾* ▸ **Add ▾** ▸ *Add existing repository or workspace…* (Ctrl+O), or drop the folder on the window | *File ▸ Open Workspace…* (Ctrl+O) |
| Clone from a server | *Current repository ▾* ▸ **Add ▾** ▸ *Clone repository…* (Ctrl+Shift+O) | *File ▸ Clone Workspace…* (Ctrl+Shift+O) |
| Start a new repository | *Current repository ▾* ▸ **Add ▾** ▸ *Create new repository…* (Ctrl+N) | *File ▸ New Workspace (Repository)…* |
| Set up a Perforce workspace | *Current repository ▾* ▸ **Add ▾** ▸ *Set up Perforce workspace…* | *Connection ▸ New Perforce Workspace…* |

When Perforce is your default, the clone and create entries set up a
Perforce workspace or stream instead, and the Git ones move further down
the menu. See [Perforce Workspaces](Perforce).

You can also start GitGud with a folder: `gitgud <path>`. Launched without
one, GitGud reopens the repository you had open last.

## 5. Signing in to a server

When a server wants credentials you haven't saved, GitGud asks for a
username and password (use an access token for hosted services) and stores
them in the Windows Credential Manager. If the server later refuses them,
GitGud forgets them and asks again.

GitHub doesn't accept account passwords, so for github.com GitGud offers
**Sign in with browser**: it shows a one-time code, opens GitHub, and saves
the token once you approve. This runs through the GitHub CLI (`gh`): a copy
on your PATH is used as is; otherwise GitGud asks, then downloads the latest
release into `%APPDATA%\Gitgud\tools\gh` and keeps it up to date. If `gh`
is already signed in, GitGud just uses that. **Use a token** takes a
personal access token.

**SSH remotes** (`git@host:owner/repo.git`) use your SSH agent, then your
keys in `~/.ssh`. *SSH keys…* (GitGud: *File* menu; Depot: *Connection*
menu) lists them, copies a public key to paste into your Git host, and
generates a new one. The first time you connect to a server GitGud shows its
host key fingerprint and asks whether to trust it; if a known server's key
ever *changes*, it refuses and warns you. A key's passphrase is asked for
once and kept in the Credential Manager.

To sign your commits, use *Commit signing…* (GitGud: *File* menu; Depot:
*Tools* menu), with gpg or an SSH key.

## 6. Stay up to date

*Help ▸ Check for Updates…* (in both interfaces) says whether a newer
version is out. **Download** fetches only the files that changed, in the
background while you keep working (progress is on the status bar). When
it's done, **Restart now** installs it, or it's installed the next time
GitGud starts; your repositories and tabs come back as they were.

Installing needs every GitGud window closed: with other copies open,
**Restart now** asks you to close them, and a plain start leaves the update
for later. Opening more copies is always fine. An install under Program Files
asks for administrator permission once per update. If you edited files in
GitGud's folder that the update replaces, your copies are saved first and
GitGud tells you where. If anything goes wrong, the previous version stays.

With *Check for updates automatically* on (in Options or Preferences; the
default), GitGud checks shortly after starting and about once a day and
offers each new version once. Every update is signed; GitGud refuses one
that isn't. Builds you compile yourself don't update themselves.

## Next steps

- [Using the Default UI](Using-the-Default-UI): committing, history, the commit graph, branches, conflicts,
  and everything else in the default interface.
- [Using the Depot UI](Using-the-Depot-UI): changelists, shelving, submitting, and the Depot windows.
- [Modding](Modding): restyle, rearrange, or extend either interface while it
  runs.
