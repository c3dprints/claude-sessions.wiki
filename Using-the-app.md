# Using the app

## The sidebar

From top to bottom:

- **All sessions**: the main page (open, recently closed and history). The round arrow next to it checks for updates.
- **Context and usage**, **Skills** and **Wiki**: see [[Context and usage]], [[Skills]] and [[Wiki view]].
- **Projects**: each project with how many of its sessions are open, working or waiting. **+** makes a new one. See [[Projects]].
- **Side by side**: 2, 3 or 4 panes at once. Each pane has a dropdown at the top: pick a session running in the app, one in Windows Terminal (it moves into the app), a closed one (it reopens in that pane), or a new chat in one of your folders. The bar at the top sets how many panes and the layout (side by side, stacked, or a grid two across). A conversation can only be in one pane at a time, and your picks are remembered on that screen. Unlike a group, these sessions do not message each other.
- **Groups**: sessions that sit side by side and can message each other. **+** makes a new one. See [[Groups]].
- **In this app**: sessions running in the app's [[Built-in terminals]]. Click one to switch to it.
- **In Windows Terminal** (or **In Terminal** on a Mac): sessions running outside the app. Click one to jump to its tab.
- **+ New session** (bottom left): start Claude in a recent folder or a project folder.
- **Settings** (gear, bottom left) and your version number. See [[Settings]].

To get more room for terminals and chats, click the fold button at the bottom of the sidebar, next to Settings. The sidebar shrinks to a narrow rail: the views keep their icons, and sessions, projects and groups show as letter badges. A session's ring is its status color; a project or group's is its own color. Hover a badge to see its name and state. **+** still starts a new session. Click the same button to unfold it; the app remembers the choice.

On a phone-sized screen the sidebar is a drawer that opens from the menu button.

## Statuses

Every open session shows one of these, with how long it has been in that state:

| Status | Meaning |
|---|---|
| **Working** | Claude is busy. |
| **Needs you** | A permission prompt or question is waiting for you. |
| **Idle** | Claude is done and waiting for your next prompt. |
| **Ended** | A session in the app has stopped. You can reopen it from the ended bar. |

The app reads Claude Code's own files every 3 seconds, so a change shows up within a few seconds.

## All sessions

### Open now

One card per open session, with its status, title, folder, project, the last prompt and how full its context window is. Buttons:

- **Open**: for a session in the app, switch to its terminal.
- **Go to tab**: for a session in Windows Terminal (or Terminal), bring that tab to the front.
- **Move here**: end the session in Windows Terminal and continue the same conversation inside the app. It only works while the session is **Idle**, so no running work or open prompt is cut off.
- **Rename**: give the session your own name. It is stored in the app only; Claude Code itself is not changed. Clear the name to go back to Claude's title.

### Recently closed

When a session's process goes away (you closed the tab, the window, or it crashed), it shows up here for 7 days. A banner at the top also shows anything closed in the last 15 minutes, with **Reopen here** and **Dismiss**.

- **Reopen**: resume it in the app, in the same folder (`claude --resume <id>`).
- **Terminal**: resume it in Windows Terminal (or Terminal) instead.
- **✕**: remove it from the list.

A session counts as closed when its process ends. Running `/clear` or `/resume` inside a tab does not count, because the tab is still open.

### History

The last 14 days of sessions, newest first, with a search box for titles, prompts and folders. Every row has **Reopen** and **Terminal**, like Recently closed.

Sessions you put in a project stay on that project's page however old they are. See [[Projects]].

## Right-click

Right-click (or long-press on a phone) any session for more actions. See [[Right-click menu]].

## Drag and drop

Drag a session card, a History row or a sidebar session onto a project in the sidebar to put it in that project.

**Put the sidebar chats in your own order** (new in 1.5.55): drag a chat up or down its list, **In this app** or **In Windows Terminal**. A line shows where it will land. On the phone, use **Move to top of list**, **Move up** and **Move down** in the chat's right-click (long-press) menu. The order is saved on the PC, so the phone shows the same order. New chats join at the bottom of their list until you move them.

## Starting a new session

Click **+ New session** at the bottom left and pick a folder. The list holds folders of recent sessions and the folders of your projects. A project's page also has a **+ New session in ...** button for each of its folders.

## Folding Projects and Groups

Click **Projects** or **Groups** in the sidebar to fold that list into one line, so there is less to scroll. Folded, the heading still says how many there are and how many need you. Click it again to open it. The app remembers which ones are folded.
