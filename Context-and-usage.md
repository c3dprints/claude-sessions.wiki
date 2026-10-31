# Context and usage

## Plan usage in the header

The header shows how much of your plan you have used:

- the current **5-hour session**, and
- the **week**,

each with the time left until it resets.

### Turning it on

Claude Code shares these numbers only with its **status line**. So the app needs a small status line of its own to read them:

1. Open **Context and usage** in the sidebar.
2. Click **Turn on**.

This copies `scripts/statusline.js` into the app's data folder and sets `statusLine` in `~/.claude/settings.json` to run it. After each Claude reply, the script saves the numbers for the app and prints a short line at the bottom of every Claude terminal (model, context and usage).

Good to know:

- This one setting is the only thing the app ever writes in `~/.claude`, and only when you click **Turn on**.
- If you already have your own status line, the app never replaces it. It tells you, and you can remove yours from `~/.claude/settings.json` first if you want this one instead.
- **Turn off** removes the entry again.
- The numbers update after Claude's next reply in any session.

## Context window view

**Context and usage** also shows each open session's context window, like the `/context` command. Pick a session to see a square grid split into:

- what the session started with (system prompt, tools and so on),
- memory files,
- the conversation so far,
- free space, and where your settings compact the conversation.

**Refresh** reads it again.

Every session card and terminal bar also shows a small context percentage. Click it to open this view for that session.

### Where the numbers come from

Context use comes from the session transcripts. Every Claude reply records how many tokens it was sent, so the last reply shows how full the window is now, and the first reply shows roughly what the session started with. This works even without the status line.
