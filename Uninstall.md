# Uninstall

There is no uninstaller yet, but removing the app by hand is quick. Claude Code and your Claude transcripts in `~/.claude` are not touched by any of these steps.

## 1. Undo the things the app set up for you

Do these in the app first, while it still runs:

1. **Context and usage**: if you turned on the status line, click **Turn off**. This removes the `statusLine` entry the app added to `~/.claude/settings.json`. It is the only thing the app ever writes in `~/.claude`.
2. **Settings**, **Updates**: switch off **Start with Windows** (or **Start at login** on a Mac).
3. **Settings**, **Phone access**: if you set up HTTPS, turn it off, then turn phone access off. If the app is already gone, you can turn off the HTTPS address with `tailscale serve --https=443 off`.
4. End any sessions still running in the app, or reopen them later from Claude Code with `claude --resume <id>`.

## 2. Stop the app

Close the window. Then stop the two background Node processes, the dashboard (`server.js`) and the session host (`ptyhost.js`): use Task Manager on Windows or Activity Monitor on a Mac, or restart the computer.

## 3. Delete the files

### Windows

- `%LOCALAPPDATA%\ClaudeSessions` (the app, its data and the compiled bridge)
- The **Claude Sessions** shortcut on your Desktop
- The **Claude Sessions** shortcut in `%APPDATA%\Microsoft\Windows\Start Menu\Programs` (and unpin it from the taskbar)
- If you skipped step 1: the **Claude Sessions** shortcut in `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup`

### macOS

- `~/Library/Application Support/ClaudeSessions`
- `~/Applications/Claude Sessions.app`
- If you skipped step 1: `~/Library/LaunchAgents/com.c3dprints.claude-sessions.plist`
