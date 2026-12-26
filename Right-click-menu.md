# Right-click menu

*New in 1.5.10.*

Right-click any session to see what you can do with it. On a phone, long-press instead. The menu works on:

- a session in the sidebar,
- a session card under **Open now**,
- a row under **Recently closed** or **History**.

## Options

| Option | What it does |
|---|---|
| **Open** / **Go to tab** / **Reopen** | Open shows a session that runs in the app. Go to tab brings a Windows Terminal (or Terminal) tab to the front. Reopen resumes a closed or past session. |
| **Add image…** | Only for sessions in the app. Pick image files to add to its prompt. See [[Built-in terminals]]. |
| **Rename** | Give the session your own name. Claude Code itself is not changed. |
| **🔗 Link to chat… ▸** | Links it with another chat so the two can message each other. Type a few letters of the other chat's name and click it. A closed chat is reopened. You can also type `/link <chat name>` in a chat. See [[Groups]]. |
| **📌 Pin (never sleeps)** / **Unpin** | A pinned chat is never put to sleep: **Put idle chats to sleep** and **Sleep all idle chats now** skip it. It shows 📌 in the sidebar. You can still end it yourself. |
| **Move to top of list** / **Move up** / **Move down** | Only on chats in the sidebar. Moves the chat within its sidebar list, the same as dragging it. Handy on the phone, where you can't drag. |
| **Move to project ▸** | Pick a project, **No project** (keep it out of every project), **Go by folder** (let its folder decide again), or **New project…** |
| **Pause** | See below. |
| **End session** | Stops the session. The app asks once more first. |
| **Remove from this list** | Only under **In this app**. Takes an ended entry (for example a blank **New session**) off the list. On a running one it reads **End and remove from this list**, asks once more, then ends it and removes it. **Remove all ended** clears every ended entry at once. A session Claude had started stays under **Recently closed**. |
| **Hide** | Takes the session off the sidebar and lists. It keeps running. |
| **Archive** | Files the session away. See below. |

## Pause and Continue

**Pause** shows only for a busy session running in the app. It presses Esc in that session, so Claude stops what it is doing. The session stays open.

While a session is paused, the same menu shows **Continue**, which types "continue" into the session so Claude picks up where it left off.

If the session is in a [[group|Groups]], messages from its teammates wait while it is paused.

## Groups

Right-click a group in the sidebar, or a group chip on a project page, for:

| Item | What it does |
|---|---|
| **Open** | Opens the group. |
| **Edit group…** | Opens the group editor (name, sessions, roles). |
| **Remove group** | Asks for a second click, then removes the group. Its chats keep running and stay in your lists; only the group is gone. |

A session that is in a group (right-click its pane or its sidebar entry) also has, at the bottom of its menu:

- **Take out of "<name>"**: only this chat leaves the group. It keeps running and opens on its own; the rest of the group keeps its layout and pane sizes. A group left with nobody in it goes too.
- **Remove group "<name>"**: removes the whole group, as above.

## On a project

Right-click a project in the sidebar for **Open**, **Rename…** (type the new name in the menu and press Enter), **Edit project…** and **Delete project** (click twice; its sessions are untouched). See [[Projects]].

## Hide and Archive

**Hide** is for a session you want out of the way while it keeps working. **Archive** is for a session you are done with:

- If the session is still running, Archive ends it first (after asking).
- Archived sessions are kept however old they are, so they do not drop out after 14 days like History.

Both hidden and archived sessions are listed under **Archived and hidden** at the bottom of **All sessions**. From there:

- **Unhide** puts a hidden session back on the sidebar and lists.
- **Unarchive** puts an archived session back.
