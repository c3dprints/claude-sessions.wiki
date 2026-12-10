# Projects

A project groups sessions that belong together, like projects in the Claude desktop app. A project has a **name**, a **color** and up to 10 **folders**.

## Making a project

Click **+** next to **Projects** in the sidebar. Give it a name, pick a color and add its folders (full paths). Click **Save**.

To rename or delete a project, right-click it in the sidebar (long-press on a phone):

- **Open** shows its page.
- **Rename…** turns the menu into a name box. Type the new name and press Enter (Esc cancels).
- **Edit project…** changes the name, color and folders.
- **Delete project** asks for a second click. Deleting a project does not touch its sessions; they keep running and stay in your lists.

You can also open its page and click **Edit project**.

## Apps board

The top of **All sessions** has a card for each project you are building (a project that covers your whole home folder is left off). Each card shows:

- **Status**: Working now, Needs you, **Active** (worked on in the last 30 days) or **Quiet** (nothing for 30 days).
- Its version (from package.json, or a tag like v1.74), how many updates (git commits in its folders) it had in 30 days, and on how many of those days it was worked on.
- A strip with one block per day for the last 30 days, filled on days with a commit or a message in one of its chats.
- **Last update**: the newest commit's message.
- Its latest chats, each with the last thing Claude said, so you can see where each one stands. Click one to go to it, or to reopen it if it is closed. Chats with no message from you (background runs) are left out.

Click the app's name for its project page. The arrow beside **Apps** folds the board away. Give a project its folder (**Edit project**) so its updates are counted; a project with no git folder is judged only by its chats.

## Keeping chats apart

Chats for different projects often run in the same folder (your home folder), so they share its CLAUDE.md and memory notes and can drift into each other's work. With **Keep each chat to its project** on in Settings (it is on by default), a chat started or reopened in the app for a project is told which project it is for:

- It works only on that project.
- If you ask it for something that belongs to another project, for example a MakerQ change in the Pulse chat, it says so and asks you to take it to that project's chat. It does it there only if you then say plainly to.
- It still reads other projects' files when a question is about how they connect.

A project that holds your whole home folder (a catch-all) is left alone. Chats already open get this the next time they are reopened.

Give each project its own folder too (**Edit project**): **+ New chat** in that project then starts in its folder, so the chat has that folder's own CLAUDE.md and memory instead of sharing your home folder's.

## How sessions join a project

- **By folder**: a session that runs in one of the project's folders (or a folder inside it) joins the project by itself. If two projects match, the one with the deeper folder wins.
- **By hand**: a choice you make by hand always beats the folder match. You can:
  - click the chip on a session card (**+ Add to project** when it has none),
  - drag a session card, History row or sidebar session onto the project in the sidebar,
  - use **Move to project ▸** in the [[Right-click menu]],
  - use **Add sessions…** on the project's page (see below).
- **No project** keeps a session out of every project, even if its folder matches one.
- **Go by folder** clears your choice, so the folder decides again.

## The project page

Click a project in the sidebar to see:

- its open, recently closed and past sessions,
- a **+ New chat in ...** button for each folder, and for each folder its sessions ran in (so a project with no folders set can still start chats), **+ New chat in a folder inside…** to walk down into the folders inside those and pick **Start a chat here**, and **+ New chat in another folder…** for any recent folder. A chat started from these joins the project by itself as soon as Claude gives it a session id, even when its folder belongs to another project or to none,
- its groups, and **+ New group** (see [[Groups]]),
- **Add sessions…**, **Guidelines** and **Edit project**.

Sessions you put in a project by hand stay on its page however old they are, not just for the 14 days History shows.

## Guidelines

**Guidelines** on the project page is where you tell Claude what the project is and how to work in it: what it is for, how you like things done, what to avoid. It is saved as **CLAUDE.md** in the project folder. Claude Code reads that file at the start of every chat in that folder and the folders inside it, whether the chat runs in this app or anywhere else. Chats that are already open pick it up the next time they start.

- A project with more than one folder shows a **Folder** picker; each folder has its own CLAUDE.md.
- If the folder already has a CLAUDE.md (or only a .claude/CLAUDE.md), that file opens as it is and its line endings are kept.
- If the file changed since you opened it (Claude edits CLAUDE.md too), Save stops and tells you, so nothing is overwritten. Close and open Guidelines again to see the new text.

## Add sessions…

Opens a searchable list of every session there is: open now, recently closed, and every older one Claude Code still has a transcript for. Tick as many as you like (or **Tick all shown**) and click **Add**. Sessions that were in another project move over.

## Sidebar counts

Each project in the sidebar shows how many of its sessions are open, working or waiting for you.
