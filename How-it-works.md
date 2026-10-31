# How it works

Claude Sessions is a small Node.js server with a single web page. It has no npm dependencies.

## Finding sessions

Claude Code keeps:

- a file per running process in `~/.claude/sessions/<pid>.json` (session id, folder, and whether it is busy, idle or waiting), and
- a transcript per session in `~/.claude/projects/<folder>/<id>.jsonl`.

Every 3 seconds the server reads both and checks each process id against the running Claude processes. That gives the live list and each status.

A session counts as **closed** when its process is gone. This is matched on the process, not the session id, so `/clear` or `/resume` inside a tab does not look like a close.

Context use is read from the transcripts too. See [[Context and usage]].

## The parts

| Part | Job |
|---|---|
| `server.js` | The dashboard: HTTP server, the 3 second poll, the API, the terminal event stream and the update timer. |
| `ptyhost.js` | The **session host**: a separate background process that owns every session in the app and keeps 2 MB of scrollback per session. |
| `native/conpty-bridge.cs` | Windows: a tiny C# program that runs Claude Code inside a Windows pseudo console (ConPTY) and relays bytes over its stdin and stdout. |
| `native/pty-bridge.c` | macOS: the same job in C, using `forkpty`. Sessions run in your login shell, so PATH matches a Terminal window. |
| `public/index.html` | The app itself. |
| `public/vendor/xterm.js` | The terminal on the page (xterm.js 5.5.0, MIT). |
| `scripts/team-mcp.js` | The small MCP server that gives sessions the [[Groups]] tools. |
| `scripts/statusline.js` | The optional status line that saves plan usage. |
| `launch.js` | One-click launcher: starts the server if needed and opens the app window. |

### Why a separate session host

Because the session host is its own process, restarting or updating the dashboard never ends a session. The dashboard talks to it over a named pipe (Windows) or a Unix socket (macOS), with a secret token.

When an update changes the session host or the bridge, the new version takes over only once no session is running on the old one.

### The bridge

The bridge is compiled on first use:

- Windows: with the `csc.exe` that ships with Windows.
- macOS: with `cc` from the Xcode command line tools.

The compiled file is named after a hash of its source and kept outside the install folder. That way an update can add a new bridge while the old one is still running a session.

### The page

One event stream carries every session's output to the page. Keystrokes go back as small requests. When you open the window again, the page gets each session's recent output replayed.

## Windows Terminal and Terminal

| Job | Windows | macOS |
|---|---|---|
| Jump to a session's tab | Windows UI Automation (`scripts/focus-tab.ps1`) | finds the tab by its tty in Terminal or iTerm2 (`osascript`) |
| Reopen or new session outside the app | a new Windows Terminal tab (`wt.exe`) | a new Terminal.app tab |
| List processes | `tasklist` | `ps` |
| Start with the computer | Startup folder shortcut | LaunchAgent |

## The data folder

The app keeps its own files outside the install folder, so updates never touch them:

- Windows: `%LOCALAPPDATA%\ClaudeSessions`
- macOS: `~/Library/Application Support/ClaudeSessions`

Inside it:

| Path | What it holds |
|---|---|
| `app` | The installed copy (a git clone on a release tag). |
| `bin` | The compiled terminal bridge. |
| `data/state.json` | Your names, the closed list, projects, groups, settings and the last update check. |
| `data/server.log`, `data/host.log` | Logs of the dashboard and the session host. |
| `data/host.token` | Secret for the session host connection. |
| `data/team.key`, `data/team/` | Secret and per-session config files for the [[Groups]] tools. |
| `data/remote.json` | Paired phones (only a hash of each token). |
| `data/statusline.js`, `data/status/` | The status line script and the numbers it saves, if you turned it on. |
| `host.sock` | macOS only: the session host's socket. |
