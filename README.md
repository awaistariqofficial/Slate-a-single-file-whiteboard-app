# Slate — a single-file whiteboard app

A self-contained, infinite-canvas whiteboard that runs entirely in the browser — no build step, no dependencies, no server. Just open `Slate.html`.

<img width="1280" height="800" alt="Slate App" src="https://github.com/user-attachments/assets/42dbef10-aa3d-4cec-99d9-8df4fe8fa27f" />


## Features

- **Infinite canvas** — pan around freely with the hand tool, spacebar-drag, middle-click drag, two-finger touch, or your scroll wheel/trackpad
- **Draw & erase** — pen and eraser with independent, remembered thickness settings
- **Pressure sensitivity** — stroke width responds to pen pressure on a stylus/tablet
- **Text tool** — click anywhere and type directly on the board
- **Paste images** — `Ctrl+V` drops an image straight onto the canvas
- **Select, move, scale, rotate** — click any image or text to grab its handles; drag-select (marquee) or Shift+click to select multiple at once and move them together
- **Full undo/redo history** — covers drawing, erasing, pasting, deleting, moving, resizing, rotating, and clearing
- **Black or white background**, black or white ink, independently toggleable
- **Fullscreen mode**
- **Export** — save as PNG, save as scalable SVG, or save/load a full project as JSON to keep editing later

## Getting started

Just open `Slate.html` in any modern browser (Chrome, Firefox, Safari, Edge). Double-click the file, or drag it into a browser tab.

If you've turned on [GitHub Pages](https://pages.github.com/) for this repo, you can also open it straight from a URL like:

```
https://<your-username>.github.io/<repo-name>/Slate.html
```

## Keyboard shortcuts

| Key | Action |
|---|---|
| `V` | Select tool |
| `P` | Pen |
| `E` | Eraser |
| `T` | Text tool |
| `H` / hold `Space` | Pan (hand tool) |
| `F` | Toggle fullscreen |
| `Tab` | Show/hide the side panel |
| `Shift + C` | Clear the board (asks for confirmation) |
| `Ctrl/Cmd + Z` | Undo |
| `Ctrl/Cmd + Shift + Z` | Redo |
| `Ctrl/Cmd + S` | Export as PNG |
| `Ctrl/Cmd + Shift + S` | Save project as JSON |
| `Ctrl/Cmd + V` | Paste an image onto the board |
| `Delete` / `Backspace` | Delete the selected item(s) |
| `Escape` | Deselect |
| Shift + click | Add/remove an item from the selection |

## Notes & limitations

- **Auto-save:** the app doesn't persist your work automatically between browser sessions — use **Save project (JSON)** to save your work and **Open project** to load it back later. It also warns you before closing or refreshing the tab if you have unsaved changes.
- **SVG export:** strokes are exported at a fixed width rather than the true variable pressure-sensitive width, since SVG doesn't easily represent tapering strokes.
- **Text editing:** once placed, text can be moved, scaled, rotated, or deleted, but its content can't be edited afterward — delete and retype if you need to change it.
- Everything runs client-side; nothing is uploaded anywhere.

## License

Use it, modify it, share it — no restrictions.
