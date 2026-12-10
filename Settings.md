# Settings

Open **Settings** with the gear at the bottom left of the sidebar.

## Updates

- **Share this app**: a ready-to-send message with the Windows and Mac download links and the GitHub page. **Copy message** and **Copy link** copy plain text, so it pastes cleanly into a text, email or chat; **Share…** opens the system share sheet. Whoever installs it runs their own copy with their own Claude Code.
- Your version, **Check now**, and **What's new, then install** when an update is ready.
- **Install updates by themselves and restart the app**: new versions install without asking, the app restarts, and open windows (phones too) reload to the new version. Sessions keep running. Off, the app asks first with **OK, install** or **Later**.
- **Keep each chat to its project** (on by default): a chat started or reopened for a project works only on that project and sends you to the right chat for anything else. See [[Projects]].
- **Start with Windows** (on a Mac: **Start at login**): starts the server in the background when you sign in, with no window, so closed sessions are caught even when the app is not open. On Windows this is a shortcut in your Startup folder; on a Mac it is a LaunchAgent.

Installing restarts only the dashboard. Sessions in the app keep running. See [[Updates]].

## Phone access

Use the app from your phone over Tailscale. Off until you turn it on. See [[Phone access]].

## New chats

**Trust the folder by itself** (off by default): when Claude Code asks whether you trust the folder of a session the app starts ("Quick safety check"), the app answers **Yes, I trust this folder** for you, so you go straight to the chat. It reads the screen and moves the pointer to Yes before pressing Enter, because newer Claude Code versions put **No, exit** first. Trusting a folder lets that folder's own Claude settings, hooks and MCP servers run, so leave it off if you open folders you did not make.

## Notifications

Get told when a chat finishes, or when it needs you (a question or a permission). Each kind has its own switch.

- **This computer**: click **Turn on** and allow notifications. They pop up while the app window is open, and as Windows notifications (macOS on a Mac) when it is closed. A chat you are looking at does not pop up.
- **A phone**: open Settings on the phone and click **Turn on** there. Notifications then arrive even with the app closed, as long as the PC is on and the phone is on Tailscale. Tapping one opens that chat.
  - Phones only allow notifications over **HTTPS**, so set up HTTPS under Phone access on the PC first and open the https:// address on the phone.
  - On an iPhone, add the app to the Home Screen (Share, Add to Home Screen) and turn notifications on from there.
- **Send a test** sends one to this computer and every phone that is on.
- See [[Security]] for what a phone notification sends and where.

## Quick keys

A quick key is a key combination that types a command into the chat you are in. **Ctrl+S** types /shop to start with.

- To add one, click the key box and press the keys: Ctrl, Alt or Cmd with a letter or digit, or F1 to F12. Then write what it types and click **Add**.
- Tick **Enter** to send it straight away. Leave it off to type more (like what to shop for) before you press Enter.
- ✕ removes one. Adding a key that already exists replaces it.
- A quick key replaces what that key did in Claude Code. Ctrl+C and Ctrl+V stay copy and paste. Keys the browser keeps for itself (like Ctrl+W, Ctrl+T and Ctrl+N) do not work as quick keys.
- They work in every chat in the app, including Side by side and groups. On a phone they show as buttons above the keyboard.

## Memory

Every open chat keeps its own Claude Code running, often 250 to 500 MB of memory each (more when it has started MCP servers or shells), even while it waits for you. Each chat card shows its memory. The **RAM** meter at the top shows how much of the computer's memory is in use: the chats' part in the accent color, with their total beside it. It turns yellow at 75% and red at 90%, and clicking it opens these settings.

- **Put idle chats to sleep**: Never (the default), or after 15 minutes, 30 minutes, 1, 2, 4 or 8 hours idle. A sleeping chat is ended to free its memory, but the conversation is kept. It waits under **Recently closed** marked asleep, and **Wake** picks it up where you left off. To keep a chat awake, right-click it and pick **📌 Pin (never sleeps)**.
- Only chats running in the app and sitting idle are put to sleep. Chats that are working or asking you something, chats in a group (a teammate may message them) and chats in Windows Terminal are left alone.
- **Sleep** on an idle chat card, or **Sleep all idle chats now** here, does it by hand.

## Groups

**Sessions in a group can message each other**: gives sessions you start in the app the `team_info` and `send_message` tools. Turning it off affects sessions started from then on. See [[Groups]].

## Appearance

**App theme**: **System** (follows your computer), **Dark**, **Light**, or the cyberpunk looks **Night City** (neon yellow) and **Netrunner** (neon cyan). With either cyberpunk look, a **Scanlines** switch turns the scanline effect on or off for that screen.

## Terminal

The look of every terminal in the app. Changes apply right away, with a live sample.

- **7 own looks**: Claude Sessions, Midnight, Graphite, Forest, Plum, Ember and Paper.
- **17 popular themes**, each with its full 16-color palette: Night City, Netrunner, Dracula, Nord, Tokyo Night, Catppuccin Mocha, Gruvbox Dark, One Half Dark, Solarized Dark, Rose Pine, Kanagawa, Everforest, GitHub Dark, and the light ones GitHub Light, Catppuccin Latte, Solarized Light and Rose Pine Dawn.
- **Your own colors**: background, text and cursor.
- **Text size**.
- **Reset to default** undoes your changes.

Claude picks its own colors for text inside the terminal. With a light background, also run `/theme` in Claude and choose a light theme.
