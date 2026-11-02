# Install

## Quickest on Windows: the setup exe

1. Download **[ClaudeSessionsSetup.exe](https://github.com/c3dprints/claude-sessions/releases/latest/download/ClaudeSessionsSetup.exe)** from the [latest release](https://github.com/c3dprints/claude-sessions/releases/latest).
2. Double-click it. It is not code signed, so Windows may say **Windows protected your PC**: click **More info**, then **Run anyway**.
3. If Node.js or Git is missing, it offers to install them with winget (press Enter for yes). If Claude Code is missing, it tells you where to get it.
4. It runs the same install script described below, puts a **Claude Sessions** shortcut on your Desktop and opens the app.

Run it again at any time to repair the install. You do not need it for updates; the app updates itself.

## Quickest on a Mac: the setup zip

1. Download **[ClaudeSessionsSetup-mac.zip](https://github.com/c3dprints/claude-sessions/releases/latest/download/ClaudeSessionsSetup-mac.zip)** and open it. You get **Install Claude Sessions.command**.
2. Double-click it. It is not signed by Apple, so macOS says it cannot verify it. Click **Done**, open **System Settings**, **Privacy & Security**, scroll down, click **Open Anyway** next to the message about it, and confirm. Or skip all that: in Terminal, run `bash ~/Downloads/"Install Claude Sessions.command"`.
3. It opens in Terminal. If the Xcode command line tools are missing, it starts their installer and waits. If Node.js is missing, it installs it with Homebrew when you have it, otherwise it downloads the official installer from nodejs.org and opens it. If Claude Code is missing, it tells you where to get it.
4. It runs the same install script described below, builds **Claude Sessions.app** into the Applications folder in your home folder, and opens it.

## One line instead

Windows PowerShell (needs Node.js 18+ and Git):

```powershell
irm https://raw.githubusercontent.com/c3dprints/claude-sessions/main/scripts/install.ps1 | iex
```

macOS Terminal (needs Node.js 18+ and `xcode-select --install`):

```bash
curl -fsSL https://raw.githubusercontent.com/c3dprints/claude-sessions/main/scripts/install-mac.sh | bash
```

## What you need

- **Node.js 18 or newer** (`node --version` to check).
- **git**. The installer clones the repo, and updates use git tags.
- **Claude Code**, installed and working in a terminal. On Windows the app looks for `claude.exe` in `%USERPROFILE%\.local\bin` and on your PATH.
- On Windows: **Windows Terminal** if you want to jump to or reopen sessions there. Built-in terminals do not need it.
- On macOS: the **Xcode command line tools** (`xcode-select --install`), which give you `cc` and `git`.
- A Chromium browser (Chrome, Edge, Brave or Chromium) is used to open the app as its own window. Without one, it opens in your default browser.

## Windows

From a clone of the repo, the install script is:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\install.ps1
```

The installer:

1. Clones the repo to `%LOCALAPPDATA%\ClaudeSessions\app` (only the first time).
2. Fetches the release tags and checks out the newest `vX.Y.Z` tag.
3. Stops a running copy of the app, so the new code starts.
4. Puts a **Claude Sessions** shortcut on your Desktop.
5. Starts the app.

You can run it again at any time to repair the install.

The shortcut runs a small launcher with no console window. It starts the server in the background if it is not running yet, then opens the app window. It is safe to click it as often as you like.

## macOS

```bash
bash scripts/install-mac.sh
```

This works the same way:

1. Clones the repo to `~/Library/Application Support/ClaudeSessions/app`.
2. Checks out the newest release tag.
3. Stops a running copy of the server.
4. Builds **Claude Sessions.app** into `~/Applications`, pointed at that folder.

The `.app` holds no app code. It only starts `launch.js` from the app folder, so the updater keeps working on that folder.

### Building the .app from another folder

To run another checkout (for example your own clone while developing), pass its folder:

```bash
scripts/build-mac.sh <folder>
```

Keep that folder **outside** Documents, Desktop and Downloads. macOS guards those folders against apps started from Finder, and the launcher hangs there. The script warns you if you try.

The first time the app jumps to a session's tab in Terminal or iTerm2, macOS asks for Automation permission once.

## First run

- The app opens on **All sessions**. Any Claude Code sessions you already have open show up within a few seconds.
- The first time you start a session inside the app, it compiles a tiny terminal bridge (see [[How it works]]). This takes a moment once.
- To see plan usage in the header, open **Context and usage** and click **Turn on**. See [[Context and usage]].
- The wiki view starts empty. Pick your folders under **Wiki**, **Folders**. See [[Wiki view]].

Next: [[Using the app]].
