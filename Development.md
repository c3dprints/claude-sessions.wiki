# Development

Claude Sessions is plain Node.js (18 or newer) with no npm dependencies. There is no build step: edit the files and restart the server.

## Getting the code

```bash
git clone https://github.com/c3dprints/claude-sessions.git
cd claude-sessions
```

A clone that sits on a branch is treated as a developer copy. The updater never moves it; use `git pull`.

## Running it

```bash
npm start
```

This runs `node server.js` on `http://127.0.0.1:8930`. Only one copy can use port 8930 at a time, so close an installed copy first. Built-in sessions survive this, because they live in the session host.

On a Mac, `scripts/build-mac.sh <folder>` builds a `.app` that runs your checkout. Keep the folder outside Documents, Desktop and Downloads (see [[Install]]).

## Project layout

| File | Job |
|---|---|
| `server.js` | HTTP server, poll loop, API, terminal event stream, update timer |
| `ptyhost.js` | Session host |
| `native/conpty-bridge.cs`, `native/pty-bridge.c` | Terminal bridges for Windows and macOS |
| `lib/sessions.js` | Reads the session registry and transcripts |
| `lib/store.js` | App state, closed-session tracking, projects |
| `lib/library.js` | Wiki pages, memory files and skills (read only) |
| `lib/usage.js` | Plan usage, the status line switch, context windows |
| `lib/teams.js`, `scripts/team-mcp.js` | Groups and the team MCP server |
| `lib/hostclient.js` | Starts, connects to and upgrades the session host |
| `lib/bridge.js` | Compiles the bridge |
| `lib/terminal.js`, `scripts/focus-tab.ps1` | Windows Terminal (or Terminal): go to tab, reopen, new session |
| `lib/updater.js` | Tag check and install |
| `lib/startup.js` | Start with Windows / Start at login |
| `lib/remote.js`, `public/pair.html` | Phone access |
| `lib/platform.js` | Data folder and session host address per platform |
| `launch.js`, `scripts/launch.vbs` | One-click launcher |
| `public/index.html` | The app |

## Tests

```bash
npm test
```

This runs `tests/run-all.js`. It starts its own server on port **8931** with its own data folder and fake sessions, so it never touches the real app on 8930.

## Releasing

Releases are git tags. Installed copies look for new `vX.Y.Z` tags and install them.

1. Make the change and run `npm test`.
2. Bump `version` in `package.json`.
3. Add a matching `## x.y.z (date)` entry at the **top** of `CHANGELOG.md`. A test checks that the top heading matches `package.json`.
4. Commit on `main`.
5. Run `npm run release`.

`npm run release` stops if:

- the top `CHANGELOG.md` entry does not match the version,
- you are not on `main`,
- there are uncommitted changes,
- the tag already exists locally or on GitHub,
- the tests fail.

Then it pushes `main`, creates the annotated tag `vX.Y.Z` and pushes it. Installed copies offer the update on their next check, or right away with **Check now**.

### Version numbers

Releases bump only the last number (for example 1.5.9, then 1.5.10). Fetch tags before you pick the next number, because GitHub may already have a newer tag than your clone.

## Contributing

Issues and pull requests are welcome. Please run `npm test` before you open a pull request, and add a line to `CHANGELOG.md` for anything users will notice.

## License

MIT. xterm.js (in `public/vendor`) is MIT too.
