# Wiki view

**Wiki** in the sidebar shows your own Markdown notes and Claude's auto memory in one searchable place. Tables and links between pages work.

## Picking your folders

The wiki has **no default folder**. You choose the folders yourself:

1. Open **Wiki** in the sidebar.
2. Click **Folders**.
3. Enter one or more full paths, separated by `;` (up to 5).

Every `.md` file directly inside each folder is shown. Subfolders are not read.

If you used a wiki folder before version 1.5.9, it is kept.

## Claude's auto memory

The wiki view also lists the memory files Claude Code keeps for each project (`~/.claude/projects/<project>/memory/*.md`). Where it can, the app names each memory group after the project folder it belongs to.

## Search and refresh

- The search box searches every page.
- **Refresh** reads the folders again right away. Otherwise a new or changed page can take up to about 20 seconds to show up.

## Good to know

- The wiki view is read only. Edit your pages in your usual editor.
- A folder that does not answer within 4 seconds (for example a network drive that is offline) is skipped, so it never freezes the app.
