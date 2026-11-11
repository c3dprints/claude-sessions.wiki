# Built-in terminals

Claude Code can run right inside the app. The full Claude Code interface works there, with colors, scrolling, copy and paste. Copying a selection (Ctrl+C with text selected, Cmd+C on a Mac) gives plain text with the padding spaces at line ends and the shared indent removed, so it pastes cleanly.

## Getting a session into the app

- **+ New session** (bottom left) or **+ New chat in ...** on a project page (that chat joins the project).
- **Reopen** on a Recently closed or History row, or **Reopen here** on the banner.
- **Move here** on a session that runs in Windows Terminal (or Terminal). It ends the session there and resumes the same conversation in the app. It only works while the session is **Idle**.

You can still use Windows Terminal: the **Terminal** button on closed and past sessions reopens them there instead.

## Sessions keep running

Sessions in the app run in a separate background process, the session host. Closing the window, a crash of the dashboard, or an app update does not end them. When you open the window again, each terminal shows its recent output (up to 2 MB per session).

## Ending a session

The terminal bar has **End session**, which asks you to confirm first. You can also end a session from the [[Right-click menu]]. When a session ends, a bar shows **Reopen** and **Close**.

**Close out** (next to End session) types `/closeout` into the session, so Claude can save its decisions, tasks and answers before you close it. It needs a `closeout` skill in your Claude Code skills folder, and works only while Claude is idle. The bar shows **Closing out…**, then **Report ready** with **End session** and **Keep it**, so you can read the report first.

## Keys

### Windows

| Keys | What happens |
|---|---|
| Ctrl+C | Copies when text is selected. Otherwise it goes to Claude (interrupt). |
| Ctrl+V | Pastes text. An image on the clipboard is added to the prompt (see Images below). |

### macOS

| Keys | What happens |
|---|---|
| Cmd+C | Copies. |
| Cmd+V | Pastes text. An image on the clipboard is added to the prompt (see Images below). |
| Ctrl+C | Always goes to Claude. |

### Phones

On a small screen a row of keys sits above the keyboard: Esc, Tab, Shift+Tab, the four arrows, Enter and Ctrl+C. Swipe up or down in a terminal to scroll Claude's chat. See [[Phone access]].

## Images

Add an image to the prompt in any of these ways:

- paste it (Ctrl+V, or Cmd+V on a Mac); this works even when the terminal does not have the focus, as long as you are not typing in a text box,
- drop image files on the terminal,
- click **+ Image** above the terminal and pick files (on a phone this opens the photo picker or camera),
- right-click a session in the app and pick **Add image…** (handy in a group).

The app saves the image in its data folder, under `images`, and pastes its path into the prompt. Claude Code shows it as `[Image #1]` and sends it with your next message. PNG, JPEG, GIF and WebP up to 15 MB are accepted. Images are deleted after 30 days.

Some screenshot tools put the picture on the clipboard in a form the browser cannot read, and an image file copied in Explorer is not a picture either. When a paste brings neither a picture nor text, the app reads the PC's own clipboard and adds what it finds there. This is not offered from a phone.

## Opening file locations

File and folder paths Claude prints are links: hover one to underline it and click to open its folder in Explorer (Finder on a Mac), with the file picked out. Full paths (`C:\...`, `~\...`, spaces included) work, and so do paths relative to the session's folder, like `lib/x.js`. Only paths that exist on this computer become links. A session's folder shown on its card, in History, in a group pane or in the terminal's top bar opens the same way when clicked. On a phone this is off, since it opens on the PC.

## Colors and text size

Pick a terminal look under **Settings**, **Terminal**. See [[Settings]].

## The trust question

Claude Code asks once per folder whether you trust it (and every time in your home folder, which it never remembers). Turn on **Trust the folder by itself** in [[Settings]] to have the app answer Yes for sessions it starts.

## First use

The first time you start a session in the app, it compiles a small bridge program that connects Claude Code to the terminal:

- Windows: with the `csc.exe` that ships with Windows.
- macOS: with `cc` from the Xcode command line tools.

This happens once (and again only after an update changes the bridge). See [[How it works]].
