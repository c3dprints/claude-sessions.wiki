# Settings

Open **Settings** with the gear at the bottom left of the sidebar.

## Updates

- Your version, **Check now**, and **Install and restart** when an update is ready.
- **Install updates automatically**: install new versions by themselves.
- **Start with Windows** (on a Mac: **Start at login**): starts the server in the background when you sign in, with no window, so closed sessions are caught even when the app is not open. On Windows this is a shortcut in your Startup folder; on a Mac it is a LaunchAgent.

Installing restarts only the dashboard. Sessions in the app keep running. See [[Updates]].

## Phone access

Use the app from your phone over Tailscale. Off until you turn it on. See [[Phone access]].

## Groups

**Sessions in a group can message each other**: gives sessions you start in the app the `team_info` and `send_message` tools. Turning it off affects sessions started from then on. See [[Groups]].

## Appearance

**App theme**: **System** (follows your computer), **Dark** or **Light**.

## Terminal

The look of every terminal in the app. Changes apply right away, with a live sample.

- **7 own looks**: Claude Sessions, Midnight, Graphite, Forest, Plum, Ember and Paper.
- **15 popular themes**, each with its full 16-color palette: Dracula, Nord, Tokyo Night, Catppuccin Mocha, Gruvbox Dark, One Half Dark, Solarized Dark, Rose Pine, Kanagawa, Everforest, GitHub Dark, and the light ones GitHub Light, Catppuccin Latte, Solarized Light and Rose Pine Dawn.
- **Your own colors**: background, text and cursor.
- **Text size**.
- **Reset to default** undoes your changes.

Claude picks its own colors for text inside the terminal. With a light background, also run `/theme` in Claude and choose a light theme.
