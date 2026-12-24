# Images

You can add pictures to a chat's prompt, from the PC or from a phone. Claude sees them as `[Image #1]`, `[Image #2]` and so on, the same as an image dragged into Claude Code.

## On the PC

- **Upload image** in the bar above the chat opens a file picker. Hold Ctrl or Shift to pick several images at once.
- **Drag and drop** image files onto the terminal.
- **Paste** with Ctrl+V. This works for a screenshot on the clipboard and for image files copied in Explorer. It also works when you clicked outside the terminal, as long as you are not in a text box.
- **Add image…** in the [[Right-click menu]] adds images to a session in a group or side by side.

## On a phone

This works in the browser and in an Android app that opens Claude Sessions over Tailscale (like Pocketz).

1. Open the chat.
2. Tap **＋ Image** at the start of the key row above the keyboard, or **Upload image** in the bar at the top.
3. The phone's photo picker opens. Pick one photo or several, then tap **Add** or **Select**.
4. A message counts them in ("Adding image 2 of 5…"), then says they were added to the prompt.
5. Type your message and send it as usual.

The Pocketz app needs version **1.3.0** or newer. Older versions ignored the picker, so tapping the button did nothing. Pocketz offers the update by itself the next time it opens.

## What happens to the picture

- **Small images and screenshots** go up as they are.
- **Big photos** (over 4 MB, as most phone camera photos are) are shrunk to 2400 px on the long side and sent as JPEG. Claude scales images down to about that size anyway, so nothing useful is lost, and they send much faster over Tailscale. The photo is turned upright first, the way the phone shows it.
- **HEIC, AVIF and BMP photos** are turned into JPEG, since Claude only takes PNG, JPEG, GIF and WebP. If the browser cannot read a photo at all, the message names it and the others still go in.
- Up to 20 images at a time, each up to 15 MB after shrinking.
- The PC saves each image under `data\images` in the app's data folder for 30 days, then deletes it. Then it types the file's path into the prompt, and Claude Code attaches it.

## If it does not work

- **Nothing happens when you tap the button in an Android app:** the app's web view must handle file pickers. Update Pocketz to 1.3.0 or newer.
- **"Not added: … (this browser cannot read that kind of image)":** the phone's browser cannot read that photo format. In the phone's camera settings, choose "Most compatible" or JPEG, or share a screenshot of the photo instead.
- **An image fails because the chat closed:** reopen the chat and add the image again.

## 3D models (.stl, .3mf)

New in 1.5.52. Drop .stl or .3mf files on a chat, or pick them with **Upload image** (on the PC or the phone), to have Claude review them:

- The file is saved on the PC under its own name with the date in front, in the app's `models` folder, and its path is typed into the prompt. Add what you want checked (fit on the bed, wall thickness, holes, whether it is watertight) and send.
- A toast shows the upload as it goes. Models up to 300 MB are taken.
- The app checks the bytes really are an STL (binary or text) or a 3MF before keeping the file.
- Like images, models are deleted after 30 days.


## PDFs

New in 1.5.53. Drop a PDF on a chat, or pick one with **Upload image** (on the PC or the phone), and Claude can read it:

- The file is saved on the PC under its own name with the date in front, in the app's `documents` folder, and its path is typed into the prompt. Say what to look for (a summary, a dimension, a spec to check a model against) and send.
- PDFs up to 300 MB are taken. The app checks the file really is a PDF before keeping it.
- Like images and models, PDFs are deleted after 30 days.
