# Editor Workflows Inventory (Concrete Example)

Maintain this as a living document. Name atomic workflows first, then define higher-level workflows using those names.

## Atomic workflows (A##)

### A1 — Select Single
- Click an object on canvas, or click it in the sidebar list.

### A2 — Select Multiple
- Shift/Ctrl/Cmd-click to multi-select, or drag a marquee on empty canvas (Shift to merge).

### A3 — Clear Selection
- Click empty canvas (no Shift).

### A5 — Open Selection Actions Menu (near-cursor)
- Use the on-canvas Selection Bar `…` menu for selection actions (grouping, delete, etc.).

### A6 — Undo / Redo
- Ctrl/Cmd+Z undo; Ctrl/Cmd+Shift+Z / Ctrl/Cmd+Y redo.

### A8 — Pan View
- Hold Space + drag or middle-mouse drag.

### A9 — Zoom View
- Mouse wheel zoom (anchored under pointer) or view controls.

### A11 — Move Selection (drag)
- Drag selected objects on canvas.

### A12 — Move Selection (nudge)
- Arrow keys (Shift+Arrow = larger nudge).

### A15 — Delete Selection
- Delete/Backspace (or Selection Bar action).

### A16 — Create Formation (group) from selection
- A5 → Group… (name prompt + confirm).

### A18 — Remove Sprites from Formation
- A5 → Remove from formation.

### A19 — Dissolve Formation
- A5 → Dissolve formation (remove the container; members remain).

### A20 — Import Asset into Project
- Assets Dock `+ Import` (single import door).

### A21 — Drag Asset to Target
- Drag asset from Assets Dock onto:
  - canvas (create object),
  - existing object (replace asset),
  - background/music/etc (assign).

### A35 — Edit Action Steps for a Handler
- In Actions/Events panel: add/remove/reorder steps in a handler.

## Composite workflows (W##)

### W2 — Formation Authoring (grouping existing sprites)
- A2 select multiple → A16 group → A11/A12 position → (membership edits) A18 remove from formation.

### W4 — Asset-to-Scene Placement
- A20 import asset → A21 drag to canvas → tune in inspector.

### W14 — Actions/Events Authoring (discover → create handler → edit steps)
- A1 select target → Actions/Events panel: choose an event → create handler → A35 edit steps → A6 iterate.

## Duplicates / Repetitive workflows (same task, multiple ways today)

### Task: Group / Ungroup / Dissolve
- **Primary path:** A5 selection bar `…` menu
- **Plan:** remove all other entrypoints (toolbar/inspector/sidebar variants); keep shortcuts as parity only.

### Task: Import assets
- **Primary path:** A20 Assets Dock `+ Import`
- **Plan:** fold/merge other importer panels into Assets Dock (“Advanced…”), remove competing import surfaces.

### Task: Edit action steps
- **Primary path:** W14 Actions/Events panel
- **Plan:** remove separate “Attached Actions” editor surface; keep a single workflow.

## Missing workflows

### Capability: Convert/relink asset after import (Embedded ↔ Path)
- **Current:** only possible at import time (or config/YAML)
- **Needed workflow:** Assets Dock asset row → Relink/Convert…
