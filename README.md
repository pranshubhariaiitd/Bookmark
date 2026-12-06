# Scrollbar Text Bookmarks - Pranshu (Chrome, Manifest V3)

Select text on a page, bookmark it, and see a color-coded marker on the page
scrollbar at that position. Label bookmarks and jump back to them from the popup.

## Install (unpacked)
1. Keep all files in one folder (this one).
2. Open `chrome://extensions`, turn on **Developer mode**.
3. Click **Load unpacked** and choose this folder.
4. Pin the extension from the puzzle-piece menu.

## Use
- **Shift+P** bookmarks the selected text (uses the color picked in the popup).
- **Shift+1 … Shift+9** (Shift+0 = 10th) jumps to that numbered marker. Markers are numbered top to bottom.
- **Shift+Backspace** deletes the top-most marker; press again for the next one.
- **Click a marker** on the scrollbar to jump to it.
- Shortcuts are ignored while you are typing in a text field.
- Select text, then click the toolbar icon and press **Bookmark selection**.
- Or right-click the selection → **Bookmark selected text** → pick a color.
- Or press **Alt+Shift+B** (change at `chrome://extensions/shortcuts`).
- In the popup: edit the label, click the dot to change color, **Go** to jump, **Delete** to remove.

Pages that were already open when you installed the extension need a reload.

## Files
| File | Role |
|---|---|
| manifest.json | MV3 manifest, permissions, content script, popup, shortcut |
| shared.js | Colors and URL normalization shared by all parts |
| content.js | Captures the selection, measures Y, finds anchors, builds marker CSS, scrolls/flashes |
| markers.css | Static marker/flash styling |
| background.js | Service worker: storage, messaging, CSS injection, menus, navigation |
| popup.html / popup.css / popup.js | Bookmark manager UI |
| icons/ | Toolbar icons |
