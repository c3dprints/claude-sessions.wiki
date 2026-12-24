# Claude Sessions

Claude Sessions is a small local app that shows every Claude Code session on your PC or Mac in one window. You can run sessions inside the app in built-in terminals, see the ones running in Windows Terminal (or Terminal on a Mac), and reopen a session that was closed by accident in one click.

It is free and open source under the MIT license. It runs on your own computer, listens only on `127.0.0.1`, and has no npm dependencies.

## What you can do with it

- **See every session at a glance.** The sidebar lists each session with a live status: **Working**, **Needs you** (a permission prompt is waiting) or **Idle**. See [[Using the app]].
- **Run Claude inside the app.** Start, reopen or move a session into a built-in terminal. Sessions keep running when you close the window or the app updates itself. See [[Built-in terminals]].
- **Get closed sessions back.** **Recently closed** keeps sessions for 7 days and **History** shows the last 14 days, each with a Reopen button. See [[Using the app]].
- **Right-click any session** for Open, Rename, Move to project, Pause, End, Hide and Archive (new in 1.5.10). See [[Right-click menu]].
- **Sort sessions into projects** by folder, by hand, or by drag and drop. See [[Projects]].
- **Put sessions side by side in a group** and let them message each other. See [[Groups]].
- **Watch your plan usage and context** (5-hour and weekly limits, and how full each context window is). See [[Context and usage]].
- **Browse your skills and commands** with their token cost. See [[Skills]].
- **Read your notes** and Claude's auto memory in a searchable wiki view. See [[Wiki view]].
- **Search every chat** from the box at the top right, and **find every web page your chats made** under Pages. See [[Pages and search]].
- **Merge PDFs and take pages out** with the PDF builder in the sidebar. See [[PDF builder]].
- **Pick themes and terminal colors**, turn on automatic updates and start with Windows. See [[Settings]].
- **Use it from your phone** over Tailscale, after pairing once with a code. See [[Phone access]].

## Getting started

1. Check that you have Node 18 or newer, git and Claude Code.
2. Follow [[Install]] for Windows or macOS.
3. Open **Claude Sessions** from the Desktop shortcut (Windows) or from `~/Applications` (Mac).

## More pages

- [[Images]]: upload pictures into a chat, from the PC or your phone
- [[Updates]] and [[Uninstall]]
- [[Security]]: what the app allows and what it refuses
- [[How it works]]: session files, the session host and the data folder
- [[Development]]: tests and releases
- [[Troubleshooting]] and [[FAQ]]
