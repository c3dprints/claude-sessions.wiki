# Pages and search

New in 1.5.35.

## Search all chats

The box at the top right of the app searches what was said in every saved chat: your messages and Claude's replies. Tool output (file contents, command output) is left out, so the results stay about the conversation.

- Type a few words. A chat matches when every word is somewhere in it. Upper and lower case do not matter.
- Each chat shows its folder, when it was last used, and up to three matching lines with the words marked.
- Click a chat to go to it. If it is open in the app you switch to it, if it is open in a terminal window that window comes up, and if it is closed it reopens in the app.
- Pages whose name or description has the words show above the chats.
- Arrow keys move through the results, Enter opens one, and Esc closes the list.
- On a phone the box is a magnifier icon; tap it to search.

The first search after the app starts reads every chat once, which can take a few seconds. After that only new lines are read, so searches are quick and include chats that are still going.

## Pages

**Pages** in the sidebar (under Wiki) lists every web page your chats made, newest first, so you do not have to dig through chats to find a link again:

- **Hosted**: pages Claude published for you on claude.ai. **Open** opens the page, **Copy link** copies its address. They are private to you unless you share them from the page itself.
- **Doc**: documents made on claude.ai.
- **On this PC**: `.html` files a chat saved on this computer. **Open** opens the file in your default browser and **Show in folder** opens its folder. These two only work on the PC.

Each page says when it was made or last updated, how many versions there are, and which chat made it (click the chat's name to go to it). Use the filter box and the menu to narrow the list. **Hide** takes a page off the list without deleting anything; tick **Show hidden** to see hidden pages and unhide them.

Where the list comes from: the app reads your saved chats for pages Claude published and for `.html` files it wrote. When a chat asked Claude to list your hosted pages, the pages in that list are included too, so pages made elsewhere on claude.ai can show up. Files that no longer exist, and templates inside `.claude` folders, are left out. Nothing is sent anywhere to build the list.
