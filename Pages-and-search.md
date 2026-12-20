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
- **Picture** (1.5.50): pictures a chat named in its replies (a preview it rendered, a customer sketch, a photo) that are still on this PC, with a thumbnail. **View** opens the picture viewer (below). Pick **Pictures** in the menu to see only these. Screenshots the browser tool takes for itself are left out.
- **Link** (1.5.49): every web address Claude gave you in a chat, such as a dev server, a tailnet link, a download, or a store or docs page. Each address is listed once, with the line it was on, how many times it came up, and the chat that last gave it. Its name is the link text when Claude wrote one, otherwise the address. **Open** opens it in your browser; on the phone a `localhost` address is changed to the PC's address, and in Portals 1.4.10+ it opens in Chrome. Pick **Links in chats** in the menu to see only these.

Each page says when it was made or last updated, how many versions there are, and which chat made it (click the chat's name to go to it). Use the filter box and the menu to narrow the list. **Hide** takes a page off the list without deleting anything; tick **Show hidden** to see hidden pages and unhide them.

Where the list comes from: the app reads your saved chats for pages Claude published, for `.html` files it wrote, and for web addresses in its replies (placeholder addresses like example.com are skipped). When a chat asked Claude to list your hosted pages, the pages in that list are included too, so pages made elsewhere on claude.ai can show up. Files that no longer exist, and templates inside `.claude` folders, are left out. Nothing is sent anywhere to build the list.

## Picture viewer

New in 1.5.50. Pictures open inside the app, on the PC and on the phone (Portals too):

- From a chat: a picture path Claude prints, such as `D:\Etsy\...\preview.png`, opens in the viewer. Click it on the PC (other paths still open their folder), tap it on the phone.
- From **Pages**: a picture's thumbnail, name or **View**.
- Zoom with the mouse wheel, a two-finger pinch, the + and − buttons or keys, or double-click / double-tap. **Fit** swaps fit-to-window and actual size (key 0).
- Opened from Pages, the ‹ › buttons, the arrow keys or a sideways swipe go to the other pictures in the list.
- **Show in folder** (PC only) opens the picture's folder. Esc, ✕ or a click beside the picture closes it.

Only picture files (png, jpg, gif, webp, bmp, svg, avif, ico) up to 60 MB are shown.
