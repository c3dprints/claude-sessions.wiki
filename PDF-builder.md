# PDF builder

New in 1.5.54. **PDF builder** in the sidebar puts PDFs together and takes out the pages you don't want. It works on the PC and on the phone. Your original files are never changed: saving always makes a new PDF.

## Using it

1. Press **Add PDFs**, or drop one or more PDFs on the dashed area. Every page shows as a small picture, numbered in order. Pages from several PDFs follow one another, so adding two files merges them.
2. Put the pages how you want them:
   - **Drag** a page onto another page's place to move it (on the PC). **◀ ▶** move a page one place, and work on the phone too.
   - **⟳** turns a page a quarter to the right.
   - **✕** takes a page out. To take out several, type their numbers in the box at the top, like `2, 5-7`, and press **Take out** or Enter. The numbers are the positions shown on the cards.
   - **Undo** goes back one step at a time. **Start over** clears everything.
3. Name the new PDF in the box at the bottom, then:
   - **Save on PC** puts it in `Documents\PDF builder` on the PC, even when you use the phone. A name already in use gets " (2)". **Show in folder** opens that folder (on the PC).
   - **Download** saves it from the browser to the device you are on.
   - **Add to chat** sends it to the chat picked next to it. Its path goes into that chat's prompt for Claude to read, and the app opens the chat.

## Good to know

- A PDF that needs a password to open can't be used. One that opens but is locked against changes shows its pages, but the app says so when you save.
- All the work happens in the browser, using pdf-lib (MIT licence) for putting pages together and Mozilla's pdf.js (Apache-2.0) for the page pictures. Both are kept inside the app, so nothing goes to the internet.
