# Updates

The installed app is a git clone that sits on a release tag (like `v1.5.9`). A release is simply a new `vX.Y.Z` tag on GitHub.

## How the app finds updates

- About 30 seconds after it starts, and then every hour, the app fetches tags from GitHub.
- The round arrow icon next to **All sessions** checks right away. It spins while checking and shows a dot when an update is ready (click it to install) or when the last check failed.
- **Settings**, **Updates** shows your version and has **Check now**.

## Installing an update

- When a newer tag exists, the app opens an **Update ready** window listing what is new and fixed in every version since yours (taken from the CHANGELOG).
- **OK, install** installs it. A progress bar follows the install and the restart, and the page reloads by itself once the new version answers. If it does not finish, the window says why and offers **Try again**.
- **Later** asks again after 6 hours. The dot on the update icon (next to All sessions) opens the window any time.
- Turn on **Install updates by themselves and restart the app** in Settings to skip the question. A new version installs and the app restarts on its own, even with a window open: the window shows the progress bar, then reloads and shows what changed. Phones reload to the new version too. Sessions keep running through the restart.

Installing checks out the new tag and restarts **only the dashboard**. Sessions running in the app live in a separate session host and keep running. The window reconnects by itself.

If a new version changes the session host or the terminal bridge, the new one is used once no session is running on the old one. Until then the app shows: "A terminal engine update is waiting; it applies once every session in the app has ended."

## When the app will not update itself

| Message | Why |
|---|---|
| dev copy on branch ...: use git pull | The folder is on a branch, not a tag. Branch checkouts (developer copies) never move themselves. |
| install folder has local edits, update stopped so nothing is lost | Someone changed files in the install folder. Undo the changes or run the installer again. |
| not installed from git, updates are off | The folder is not a git clone. Install with the installer script. |

You can always update by hand by running the installer again (see [[Install]]).

## What is kept

Your settings, names, projects, groups and the closed list are stored in the data folder, outside the install folder, so updates never touch them. See [[How it works]].
