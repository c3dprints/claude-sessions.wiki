# Phone access

You can use Claude Sessions from your phone over [Tailscale](https://tailscale.com). It is **off** until you turn it on.

Nothing is opened to your home network or the internet. Only devices on your own tailnet can reach the app, and each one has to be paired once.

## What you need

- Tailscale installed and connected on the computer that runs Claude Sessions.
- The Tailscale app on your phone, signed in to the same account.

## Setting it up

1. On the computer, open **Settings**, **Phone access** and turn on **Use this app from my phone over Tailscale**.
2. Settings now shows this computer's Tailscale IP (a `100.x.y.z` address), the port (8930), the address to open on the phone, and the MagicDNS name. Each has a **Copy** button.
3. Open that address in the phone's browser, for example `http://100.x.y.z:8930`. The phone shows a pairing page.
4. On the computer, click **Pair a phone**. A 6 digit code appears.
5. Type the code on the phone. You are in.

About the code:

- It works once.
- It lasts 5 minutes.
- It stops working after 5 wrong tries.

A paired phone stays paired. Each visit renews it for another year.

## Paired devices

Settings lists every paired device with when it was last used. **Remove** locks a device out right away; **Remove all** locks them all out. You can only pair or remove devices on the computer, never from a phone.

## Install it as an app (HTTPS)

Phones only offer **Install app** over HTTPS. **Set up HTTPS** in Settings turns on Tailscale Serve, which gives your computer an address like `https://<name>.<tailnet>.ts.net` with a real certificate. That address is only reachable on your tailnet.

- Open that address on the phone, pair (if needed), then use the browser's **Install app** or **Add to Home screen**. The app gets its own icon and opens full screen.
- If HTTPS certificates are switched off for your tailnet, Settings tells you where to switch them on in the Tailscale admin page. Then press **Set up HTTPS** again. (Tailscale notes that this puts the computer's tailnet name in public certificate logs. Nothing on it becomes reachable from the internet.)
- **Turn off HTTPS** removes it again.
- Over the plain `http://` address, **Add to Home screen** still makes a shortcut, but it opens in the browser.

## Using it on a phone

- The sidebar is a drawer behind the menu button.
- The header is one row: menu, name and the plan meter.
- **Message box** under the chat: type there and press **Send** (or the keyboard's send key). Typing goes through it because phone keyboards typing straight into a terminal double letters, so tapping the terminal does not open the keyboard. **Send** with the box empty presses Enter, for picking an option.
- While the keyboard is up the chat keeps its size and slides up so the prompt stays in view. Only turning the phone resizes it, because each resize makes Claude Code redraw and repeat its text.
- **Tap a web link** to open it. In the Portals app (1.4.10 and later) every link opens in Chrome and Portals stays on the chat. Older Portals versions open outside sites in Chrome and your PC's own pages inside Portals. A `localhost` link points at the PC.
- Terminals get a key row above the keyboard: Esc, Tab, Shift+Tab, the four arrows, Enter and Ctrl+C.
- **＋ Image** at the start of the key row opens the photo picker to add one or more photos to the prompt (see [[Images]]).
- Swipe up or down in a terminal to scroll Claude's chat.
- Long-press a session for the [[Right-click menu]].
- A group shows as a list with an **Open** button per session.

## How it stays private

See [[Security]] for the details: the app listens only on the Tailscale address, answers only tailnet addresses, and keeps only a hash of each device's token.
