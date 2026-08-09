# Slate — a single-file whiteboard app

A self-contained, infinite-canvas whiteboard that runs entirely in the browser — no build step, no dependencies, no server. Just open `Slate.html`.

<img width="1280" height="800" alt="Slate App" src="https://github.com/user-attachments/assets/42dbef10-aa3d-4cec-99d9-8df4fe8fa27f" />

## Features

**Drawing**
- Pen, eraser, and highlighter (semi-transparent), each with its own remembered thickness
- Shape tools — rectangle, ellipse, line, arrow
- Pressure-sensitive strokes on a stylus/tablet (pen and eraser)
- Hold `Shift` while drawing to lock to a straight line
- 8-color palette mapped to number keys `1`–`8`, plus a custom color picker
- Snap-to-grid toggle for tidy alignment

**Text & images**
- Click with the text tool and type directly on the board
- Paste an image straight onto the canvas (`Ctrl/Cmd + V`)
- Select, move, scale, and rotate any text or image; drag-select (marquee) or Shift+click to select multiple and move them together
- Duplicate, bring to front, or send to back

**Canvas**
- Infinite canvas — pan with the hand tool, spacebar-drag, middle-click drag, two-finger touch, or scroll/trackpad
- Zoom in and out, centered on your cursor (`Ctrl/Cmd + scroll`, `+`/`-`, or the panel buttons)
- Multiple pages/boards, each with its own drawing, background, and view — switch with the tabs at the top
- Black or white background, independent of ink color
- Fullscreen mode

**History & saving**
- Full undo/redo — covers drawing, erasing, pasting, deleting, moving, resizing, rotating, reordering, and clearing
- Export as PNG or as a scalable, editable SVG
- Save the whole project (all pages) as a JSON file and load it back later to keep editing
- Warns before closing or refreshing the tab if you have unsaved changes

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
| `M` | Highlighter (marker) |
| `T` | Text tool |
| `R` | Rectangle |
| `O` | Ellipse |
| `L` | Line |
| `A` | Arrow |
| `H` / hold `Space` | Pan (hand tool) |
| `1`–`8` | Set ink color to that palette swatch |
| `G` | Toggle snap-to-grid |
| Hold `Shift` while drawing | Lock the stroke to a straight line |
| `Shift` + click | Add/remove an item from the selection |
| `Ctrl/Cmd + D` | Duplicate selection |
| `[` / `]` | Send selection to back / bring to front |
| `Delete` / `Backspace` | Delete the selected item(s) |
| `Escape` | Deselect |
| `Ctrl/Cmd + scroll` | Zoom toward cursor |
| `+` / `-` | Zoom in / out |
| `0` | Reset zoom & pan |
| `F` | Toggle fullscreen |
| `Tab` | Show/hide the side panel |
| `Shift + C` | Clear the current page (asks for confirmation) |
| `Ctrl/Cmd + Z` | Undo |
| `Ctrl/Cmd + Shift + Z` | Redo |
| `Ctrl/Cmd + S` | Export as PNG |
| `Ctrl/Cmd + Shift + S` | Save project as JSON |

## Notes & limitations

- **Auto-save:** the app doesn't persist your work automatically between browser sessions — use **Save project (JSON)** to save your work and **Open project** to load it back later. It also warns you before closing or refreshing the tab if you have unsaved changes.
- **Highlighter:** drawn as a single continuous translucent path rather than per-segment, so overlapping strokes don't leave visible dark spots — as a trade-off, it doesn't vary width with stylus pressure the way pen and eraser do.
- **SVG export:** strokes are exported at a fixed width rather than the true variable pressure-sensitive width, since SVG doesn't easily represent tapering strokes. PNG/SVG export capture the *current page* only.
- **Text editing:** once placed, text can be moved, scaled, rotated, or deleted, but its content can't be edited afterward — delete and retype if you need to change it.
- **Selectability:** images, text, and shapes are individually selectable objects; freehand pen/eraser/highlighter strokes are not (they're part of the page's ink layer, same as most lightweight whiteboard tools).
- Everything runs client-side; nothing is uploaded anywhere.
