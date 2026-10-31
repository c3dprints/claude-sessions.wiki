# FAQ

### Does it change Claude Code?

No. It reads Claude Code's session files and transcripts. The only thing it ever writes in `~/.claude` is the `statusLine` setting, and only when you click **Turn on** under [[Context and usage]]. Names you give sessions are stored in the app, not in Claude Code.

### Do my sessions stop when I close the window?

Sessions in the app keep running. They live in a separate background process, so closing the window, a crash of the dashboard, or an update does not end them. Open the app again and they are still there. See [[Built-in terminals]].

### Can I still use Windows Terminal?

Yes. Sessions in Windows Terminal (or Terminal on a Mac) show up in the sidebar too. Click one to jump to its tab. Closed and past sessions have a **Terminal** button to reopen them there.

### How long are closed sessions kept?

- **Recently closed**: 7 days.
- **History**: the last 14 days.
- Sessions you put in a project, or archive, are kept however old they are.

Reopening works as long as Claude Code still has the session's transcript.

### Does it need the internet?

Only to check GitHub for updates. Everything else runs on your computer.

### Which systems does it run on?

Windows and macOS.

### Does it work with iTerm2?

Jumping to a session's tab works in Terminal and iTerm2. Reopening and new sessions outside the app open in Terminal.

### Can other people on my network reach it?

No. It listens only on `127.0.0.1`. Phone access, if you turn it on, listens only on your Tailscale address and needs pairing. See [[Security]].

### Is it free?

Yes. It is open source under the MIT license.

### What is the difference between Hide and Archive?

**Hide** takes a session off the lists while it keeps running. **Archive** ends it (after asking) and files it away, kept however old it is. Both are under **Archived and hidden** at the bottom of **All sessions**. See [[Right-click menu]].

### Can two sessions talk to each other without me?

Yes, in a [[group|Groups]]. They pause after 20 messages in a row with nobody typing, and they only receive messages while idle.

### Where are my settings stored?

In the data folder: `%LOCALAPPDATA%\ClaudeSessions\data` on Windows, `~/Library/Application Support/ClaudeSessions/data` on a Mac. See [[How it works]].
