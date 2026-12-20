# PixelReplay — SCRIPT WARS 2026

A 16×16 DOM-grid pixel art studio built with pure Vanilla HTML, CSS, and JavaScript for **Script Wars 2026 (Task #02)**. Features click-and-drag painting, a stroke-based branching Undo/Redo stack, a Flood Fill (Bucket) tool, and an animated Time-Lapse Replay that redraws your artwork stroke by stroke—no HTML5 Canvas, frameworks, or external drawing libraries.

**Live Demo:** [Paste your live Vercel / GitHub Pages URL here]  
**Repository:** (https://github.com/narayan0105/Scriptwars-Pixelreplay/)

## Demo Video

[https://github.com/user-attachments/assets/c17ab239-aed1-4252-b943-932bd7ef1e42](https://github.com/user-attachments/assets/c17ab239-aed1-4252-b943-932bd7ef1e42)

## Screenshots

### 1. Landing View & Empty 16×16 Grid
Clean workspace featuring the 16×16 CSS Grid canvas, Brush / Eraser / Bucket tools, 12-color preset palette, custom color picker, and History controls.
<img width="1917" height="967" alt="Screenshot 2026-12-20 214426" src="[https://github.com/user-attachments/assets/70112d70-8c02-4922-8bba-1aff32bddd78](https://github.com/user-attachments/assets/70112d70-8c02-4922-8bba-1aff32bddd78)" />

### 2. Painting & Stroke History
Drawing on the grid with live pixel count (`4 / 256 PIXELS`), action counter (`4 ACTIONS`), active Undo button, and the Time-Lapse Replay panel.
<img width="1917" height="967" alt="Screenshot 2026-12-20 214451" src="[https://github.com/user-attachments/assets/5c243c77-11ea-454d-a580-ab53ac77b769](https://github.com/user-attachments/assets/5c243c77-11ea-454d-a580-ab53ac77b769)" />

### 3. Flood Fill (Bucket) Tool
Using the optional **Bucket (Flood Fill)** tool to fill connected regions cleanly while respecting existing painted pixels (`256 / 256 PIXELS`).
<img width="1917" height="970" alt="Screenshot 2026-12-20 214512" src="[https://github.com/user-attachments/assets/7368fd74-13e2-4724-bee6-e286f0ecf0b1](https://github.com/user-attachments/assets/7368fd74-13e2-4724-bee6-e286f0ecf0b1)" />

### 4. Clear Board & Persistence State
Resetting the canvas cleanly with **Clear Board** (`0 / 256 PIXELS`, `0 ACTIONS`, `ALL CHANGES SAVED`), persisted automatically to `localStorage`.
<img width="1915" height="975" alt="Screenshot 2026-12-20 214534" src="[https://github.com/user-attachments/assets/35a3723f-7ebb-4f10-8d67-536c943143d6](https://github.com/user-attachments/assets/35a3723f-7ebb-4f10-8d67-536c943143d6)" />

## Run Locally
Open `index.html` in any modern web browser, or run with VS Code Live Server. No build tools or dependencies are required.

## Features
- **16×16 Interactive DOM Grid:** 256 cells generated once using a `DocumentFragment` and styled with CSS Grid (`grid-template-columns: repeat(16, minmax(0, 1fr))`).
- **Event-Delegated Pointer Events:** Click and click-and-drag painting handled on the parent `#pixelGrid` container (`pointerdown`, `pointermove`, `pointerup`, `pointercancel`), with `window` `pointerup` and `blur` listeners so strokes stop cleanly outside the grid.
- **Tools & Color Palette:** Brush (`B`), Eraser (`E`), Flood Fill Bucket (`G`), 12 preset color swatches, and a custom `<input type="color">` picker.
- **Branching Undo / Redo Stack:** Stroke-based Undo/Redo buttons plus `Ctrl+Z` / `Ctrl+Y` (and `Cmd` / `Ctrl+Shift+Z`) shortcuts; `redoStack` clears automatically whenever a new edit is made after undoing.
- **Time-Lapse Replay Mode:** Redraws artwork from a blank board at `1×`, `2×`, or `4×` speed while disabling editing during playback.
- **Clear Board & Persistence:** Auto-saves `board`, `undoStack`, `redoStack`, `replayLog`, `selectedColor`, and `activeTool` to `localStorage`.

## Data Structure
Each completed drag or flood fill is stored as a single action object:

```js
{
  type: "stroke",
  changes: [
    { index: 10, oldColor: "#f4f4f1", newColor: "#ef4444" },
    { index: 11, oldColor: "#f4f4f1", newColor: "#ef4444" }
  ]
}
```
- `index`: Cell position in the `0–255` board array.
- `oldColor`: Color before the stroke began.
- `newColor`: Color applied by the stroke.

---

## README Questions

### Question 01 — Dragging Across 5 Cells & Preventing Duplicate Overwrites
> When I drag across 5 cells in one go, what exact data are you pushing to undoStack? And if my mouse moves over the same cell twice during that drag, how do you make sure you don't overwrite its original color?

Instead of pushing 5 separate entries, `finishStroke()` pushes **one** grouped stroke object to `undoStack` containing all 5 cell changes in order:

```js
{
  type: "stroke",
  changes: [
    { index: 10, oldColor: "#f4f4f1", newColor: "#ef4444" },
    { index: 11, oldColor: "#f4f4f1", newColor: "#ef4444" },
    { index: 12, oldColor: "#f4f4f1", newColor: "#ef4444" },
    { index: 13, oldColor: "#f4f4f1", newColor: "#ef4444" },
    { index: 14, oldColor: "#f4f4f1", newColor: "#ef4444" }
  ]
}
```

**How duplicate overwrites are prevented:**
When a drag begins on `pointerdown`, a fresh `visited = new Set()` is initialized. Inside `paint(i)`:

```js
function paint(i) {
  if (!currentStroke || visited.has(i)) return;
  visited.add(i);
  const oldColor = board[i], newColor = paintColor();
  if (oldColor === newColor) return;
  currentStroke.changes.push({ index: i, oldColor, newColor });
  board[i] = newColor;
  renderCell(i);
  updateCount();
}
```
The first time the pointer enters cell `i`, it is added to `visited` and its true `oldColor` is recorded. Crossing that same cell again during the same drag triggers `visited.has(i)` and exits immediately, preserving its original `oldColor` until `finishStroke()` commits the stroke and clears `visited`.

---

### Question 02 — Replay Source, Mid-Replay Speed Changes & Clear Board
> For the replay feature, are you reading from undoStack or a separate log? Show me what happens in your code if I change the speed or hit Clear Board while a replay is running.

Replay reads from a **separate `replayLog` array** rather than directly from `undoStack`. `replayLog` holds the exact chronological list of actions producing the visible artwork:
- Committing a stroke or flood fill appends the action to `replayLog`.
- `undo()` removes the matching action from `replayLog` (`lastIndexOf` + `splice`).
- `redo()` pushes it back onto `replayLog`.
- `startReplay()` snapshots `replayLog` into `replayActions` before clearing the board so playback runs deterministically.

**Changing speed while replay is running:**

```js
document.querySelectorAll(".speed").forEach(b => b.addEventListener("click", () => {
  replaySpeed = Number(b.dataset.speed);
  document.querySelectorAll(".speed").forEach(x => x.classList.toggle("active", x === b));
  if (replaying) {
    if (replayTimer !== null) clearTimeout(replayTimer);
    replayTimer = null;
    schedule(replayToken);
  }
}));
```
It updates `replaySpeed`, cancels only the pending `setTimeout`, and immediately calls `schedule(replayToken)` at the current `replayStep`—seamlessly switching speed without restarting.

**Hitting Clear Board while replay is running:**

```js
$("clearBtn").addEventListener("click", () => {
  if (replaying) stopReplay(false);
  board = Array(TOTAL).fill(BLANK);
  undoStack = [];
  redoStack = [];
  replayLog = [];
  drawing = false;
  currentStroke = null;
  visited.clear();
  $("replayProgress").style.width = "0%";
  $("replayPercent").textContent = "0%";
  $("replayLabel").textContent = "READY TO REPLAY";
  renderBoard();
  save();
  controls();
});
```
It first calls `stopReplay(false)`, which sets `replaying = false`, clears `replayTimer`, and increments `replayToken++`. Every scheduled callback checks `if (!replaying || token !== replayToken) return;`, so stale timers can never repaint cleared cells. It then wipes `board`, `undoStack`, `redoStack`, and `replayLog`, resets the progress bar, and saves the clean state to `localStorage`.

## Important Limitations
Project data is stored locally in the current browser via `localStorage` and is not synced to an account or server.
