# Built-in terminals

Claude Code can run right inside the app. The full Claude Code interface works there, with colors, scrolling, copy and paste.

## Getting a session into the app

- **+ New session** (bottom left) or **+ New session in ...** on a project page.
- **Reopen** on a Recently closed or History row, or **Reopen here** on the banner.
- **Move here** on a session that runs in Windows Terminal (or Terminal). It ends the session there and resumes the same conversation in the app. It only works while the session is **Idle**.

You can still use Windows Terminal: the **Terminal** button on closed and past sessions reopens them there instead.

## Sessions keep running

Sessions in the app run in a separate background process, the session host. Closing the window, a crash of the dashboard, or an app update does not end them. When you open the window again, each terminal shows its recent output (up to 2 MB per session).

## Ending a session

The terminal bar has **End session**, which asks you to confirm first. You can also end a session from the [[Right-click menu]]. When a session ends, a bar shows **Reopen** and **Close**.

## Keys

### Windows

| Keys | What happens |
|---|---|
| Ctrl+C | Copies when text is selected. Otherwise it goes to Claude (interrupt). |
| Ctrl+V | Pastes text. With an image on the clipboard it sends Alt+V, so Claude Code reads the image itself. |

### macOS

| Keys | What happens |
|---|---|
| Cmd+C | Copies. |
| Cmd+V | Pastes text. With an image on the clipboard it sends Ctrl+V, the key Claude Code reads images on in macOS. |
| Ctrl+C | Always goes to Claude. |

### Phones

On a small screen a row of keys sits above the keyboard: Esc, Tab, Shift+Tab, the four arrows, Enter and Ctrl+C. Swipe up or down in a terminal to scroll Claude's chat. See [[Phone access]].

## Colors and text size

Pick a terminal look under **Settings**, **Terminal**. See [[Settings]].

## First use

The first time you start a session in the app, it compiles a small bridge program that connects Claude Code to the terminal:

- Windows: with the `csc.exe` that ships with Windows.
- macOS: with `cc` from the Xcode command line tools.

This happens once (and again only after an update changes the bridge). See [[How it works]].
