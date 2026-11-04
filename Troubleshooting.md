# Troubleshooting

First look at the logs in the data folder (`%LOCALAPPDATA%\ClaudeSessions\data` on Windows, `~/Library/Application Support/ClaudeSessions/data` on a Mac):

- `server.log`: the dashboard
- `host.log`: the session host

## The app does not open or says the server stopped

- Open **Claude Sessions** from the Desktop shortcut (or `~/Applications` on a Mac). It starts the server if it is not running. Sessions inside the app keep running either way.
- Something else may be using port 8930. The server waits a few seconds for the port and then gives up; `server.log` says "listen failed".
- To repair the install, run the installer again (see [[Install]]).

## "claude.exe was not found"

On Windows the app looks for `claude.exe` in `%USERPROFILE%\.local\bin` and on your PATH. Install Claude Code, check that `claude` works in a new terminal, and restart the app.

## Move here or Connect is greyed out

Both only work while the session is **Idle**, so no running work or open permission prompt is cut off. Wait until Claude is done, then try again.

## "A terminal engine update is waiting"

An update changed the session host or the terminal bridge. The new one takes over once every session in the app has ended. Nothing is wrong; end your sessions when it suits you.

## Updates do not install

| Message | What to do |
|---|---|
| install folder has local edits, update stopped so nothing is lost | Undo the edits in the install folder, or run the installer again. |
| dev copy on branch ...: use git pull | This copy is on a branch, so it never updates itself. Use `git pull`. |
| not installed from git, updates are off | Install with the installer script. |
| The update icon shows a dot, but no update is offered | The last check failed. Check your internet connection; the app needs to reach GitHub to see new tags. |

## Plan usage stays empty

- Click **Turn on** under **Context and usage**. See [[Context and usage]].
- The numbers arrive after Claude's next reply in any session.
- "Claude Code already has its own status line": the app never replaces yours. Remove it from `~/.claude/settings.json` first if you want this one.
- "settings.json could not be read, so it was left alone": fix the JSON in `~/.claude/settings.json`, then try again.

## Wiki is empty

New installs have no wiki folder. Add yours under **Wiki**, **Folders** (full paths, separated by `;`). Only `.md` files directly inside each folder are shown. A folder that does not answer within 4 seconds is skipped. See [[Wiki view]].

## Group messages do not arrive

- A message is delivered only when the teammate is **Idle**. It waits while the teammate is working, asking you something, or not running.
- After 20 messages in a row with nobody typing, the group pauses. Click **Let them continue**.
- A session that is paused from the [[Right-click menu]] gets its messages after you click **Continue**.
- A session started before 1.5.8, or while messages were off, needs **Connect**.
- Check that **Settings**, **Groups**, **Sessions in a group can message each other** is on.

## Terminal text is hard to read on a light theme

Claude picks its own text colors. Run `/theme` in Claude and choose a light theme.

## Windows: the window shows the browser's icon in the taskbar

The app asks for its own taskbar button and icon each time the page loads. If it still groups under Edge or Chrome, reload the page or open the app again from the shortcut. Versions before 1.5.5 had a bug here; update to the newest version.

## macOS: the app hangs on start

The app folder is probably inside Documents, Desktop or Downloads. macOS keeps apps started from Finder out of those folders. Use `scripts/install-mac.sh`, or build with `scripts/build-mac.sh <folder>` for a folder somewhere else.

## macOS: jumping to a tab does not work

The first time, macOS asks to let Claude Sessions control Terminal (or iTerm2). If you said no, allow it under System Settings, Privacy and Security, Automation.

## Phone access

| Problem | What to do |
|---|---|
| The phone can not reach the address | Check that Tailscale is connected on both, with the same account, and that phone access is on. |
| The pairing page comes back | Use the same address every time. The app sends the MagicDNS name to the IP address, because browsers keep a separate cookie per address. Over HTTPS, pair once on that address. |
| The code does not work | Codes last 5 minutes, work once, and stop after 5 wrong tries. Click **Pair a phone** for a new one. |
| "too many tries; wait a minute" | Wait a minute and try again. |
| Set up HTTPS fails | HTTPS certificates may be off for your tailnet. Settings shows a link to switch them on, then press **Set up HTTPS** again. |
| Phone access stopped right after an update | The app retries by itself after a couple of seconds. |

## The pinned taskbar button shows the Edge or Chrome icon

That pin was made before version 1.5.18, or while the browser had its own app ID on the window. Right-click it and pick **Unpin from taskbar**. Then open the app and either right-click its own taskbar button and pick **Pin to taskbar**, or right-click **Claude Sessions** in the Start menu and pick **Pin to taskbar**. The app keeps that Start menu shortcut, with its own icon and app ID, so the new pin keeps the right icon.
