# Groups

A group puts up to 9 sessions side by side in one window, and lets them message each other. For example, one session researches while another builds.

## Making a group

Click **+** next to **Groups** in the sidebar (or **+ New group** on a project's page).

- **Group name**, and an optional **Project**.
- **Sessions**: add up to 9. Each one gets a **role** (like Research or Build). The role is the name the others use to reach it, so two sessions in one group can not share a role.
- For each session, start a new one in a project or recent folder, or take a session that already runs in the app.

A session is in one group at a time. Adding it to a new group takes it out of the old one.

## Linking two chats

The quick way to put two chats together, so they can message each other:

- **Right-click** a chat and pick **🔗 Link to chat…**. Type a few letters of the other chat's name and click it (Enter picks the first one).
- Or type **`/link <chat name>`** in a chat, for example `/link makerq quotes`. Claude Code asks you once before the chat links itself. If several chats match, Claude lists them and asks which one.

Linking makes a group named after both chats. If one of them is already in a group, the other joins that group instead. A closed or sleeping chat is reopened, and chats in a group do not go to sleep. To unlink, right-click a chat and pick **Take out of** the group.

`/link` comes with the app: it is copied into `~/.claude/skills/link` when the app starts. If you change that copy, the app leaves your version alone.

## Handing work to another chat

When a chat finds work that belongs to another app, type **`/handoff`** (or `/handoff pocketz: open every link in Chrome`). The chat looks up the chat that works on that app with its **find_chat** tool, by name, project, folder and what the chats wrote. Then it links to that chat and sends it the task as a full prompt, and the answer comes back the same way. If it is not sure which chat, it shows the best three and asks you. It does not do the work itself.

## Layouts

A group opens all its sessions in one window:

- **Side by side** or **Stacked**: drag the gap between two panes to resize them.
- **Grid**: rows and columns, up to 3 by 3. Pick **2**, **3** or **4 across**, and drag any line between columns or rows to resize them. If the last row is short, its last pane fills the rest of it.
- **Free**: drag a pane by its title bar to put it anywhere, and resize it from any edge or corner. Panes snap to each other and to the edges, and the pane you touch comes to the front. **Tidy** puts them all back in a neat grid.
- In every layout except Free, drag a pane's title bar onto another pane to swap them.
- **⤢** opens one session full size.

The layout, the grid lines and where each pane sits in Free are all saved. On a phone a group is a list with an **Open** button for each session.

## Messages between sessions

Sessions started in the app get a small built-in MCP server with two tools, allowed without asking:

| Tool | What it does |
|---|---|
| `team_info` | Shows the group, the session's own role, and each teammate with its role and whether it is working or idle. |
| `send_message` | Sends a message to a teammate by role (like "Build"), or to "all". |

How delivery works:

- A message is typed into the teammate's session as a prompt, and only once that session is **Idle**. It is never typed into a question the session is asking you.
- If the teammate is not running, the message waits until it is reopened.
- A message arrives starting with `[Team message from <role> ...]`, so Claude knows where it came from.
- **Messages** shows everything the sessions sent each other.

### The 20 message limit

After 20 messages in a row between sessions with nobody typing, the group pauses. Waiting messages stay queued. Click **Let them continue** to resume. Typing into any session of the group starts the count over. This stops two sessions from keeping each other busy forever.

### Pass reply

**Pass reply ▸** on a pane sends that session's last answer to another session in the group by hand, as if you had pasted it there.

### Connect

Sessions started before version 1.5.8, or while messages were turned off, have no team tools. Their pane shows **Connect**, which restarts the session with the tools (same conversation). It is available once the session is **Idle**.

### Turning messages off

**Settings**, **Groups**, **Sessions in a group can message each other**. Turning it off affects sessions started from then on.

## When sessions end or reopen

A session that ends or is reopened keeps its place in the group. Messages addressed to its role still find it.
