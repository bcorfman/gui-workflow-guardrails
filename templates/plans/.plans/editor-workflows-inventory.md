# Editor Workflows Inventory (Template)

Maintain this as a living document. Name atomic workflows first, then define higher-level workflows using those names.

## Atomic workflows (A##)

Add atomic workflows here first. Keep each one small and user-visible.

Example format:

- **A1 — Select Single**
  - Click object on canvas
  - Click object in sidebar list

## Composite workflows (W##)

Define longer workflows using atomic names.

Example format:

- **W1 — Basic Layout**
  - A1 select → A8 pan → A11 drag → A12 nudge → A6 undo/redo

## Duplicates / Repetitive workflows

List tasks that have multiple entrypoints or inconsistent flows.

Example format:

- **Task:** Group sprites
  - **Current entrypoints:** toolbar, inspector, context menu, shortcut
  - **Primary path:** Selection bar → Group…
  - **Plan:** remove toolbar button; keep shortcut as parity

## Missing workflows

List capabilities that exist but lack an in-product workflow.

Example format:

- **Capability:** Relink asset path
  - **Current:** YAML-only
  - **Needed workflow:** Assets Dock row → Relink…

