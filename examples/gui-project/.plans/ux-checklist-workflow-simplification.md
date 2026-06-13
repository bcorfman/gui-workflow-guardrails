# UX Checklist — Workflow Simplification (Concrete Example)

Goal: reduce “many ways to do the same thing” so there is one obvious, simplest path for each common task. Priorities:
1) intuitive primary workflow
2) fewer total steps
3) shorter mouse pointer travel distance
4) style consistency (match established patterns)

This file is intentionally concrete: for each major task it defines a **recommended single obvious path**, plus what to **delete / merge / rename** to avoid redundant workflows.

Mockups referenced (wireframes):
- `.plans/mockups/workflow-simplification/00-index.svg`
- `.plans/mockups/workflow-simplification/02-assets-import-and-assignment.svg`
- `.plans/mockups/workflow-simplification/07-grouping-single-path.svg`
- `.plans/mockups/workflow-simplification/08-events-single-surface.svg`

Source of truth for workflow IDs: `.plans/editor-workflows-inventory.md`

## 0) Single Obvious Path (by major task)

- Selection actions (grouping etc): **A5** (near-cursor Selection Bar `…` menu)
- Group: **A5 → Group…** (single flow; keyboard parity uses same flow)
- Remove sprites from formation: **A5 → Remove from formation**
- Dissolve formation: **A5 → Dissolve formation**
- Import assets: **A20** (Assets Dock only)
- Place new sprite from asset: **A21** (drag asset onto canvas)
- Replace existing sprite’s asset: **A21** (drag asset onto sprite + visible affordance)
- Actions/Events authoring: **W14** (**Actions/Events** is the only “discover → create handler → edit steps” surface; no separate Attached Actions UI)

## 1) Grouping / Ungrouping Consolidation

Workflows impacted:
- Atomic: A5, A16, A18, A19
- Composite: W2

Duplicate entrypoints check:
- [ ] Make A5 the only obvious entrypoint for Group / Remove from formation / Dissolve formation.
- [ ] Eliminate all other Group/Ungroup buttons/menus elsewhere (no aliases). See mockup: `.plans/mockups/workflow-simplification/07-grouping-single-path.svg`.

Steps + pointer travel:
- [ ] Confirm grouping/ungrouping verbs are reachable without moving pointer to distant toolbars/inspector.

Style consistency:
- [ ] Near-cursor actions stay near-cursor (selection bar / contextual menu surface).

Concrete delete/merge/rename:
- [ ] Delete: top-right “Create Group” (and any other non-A5 group buttons).
- [ ] Delete: Inspector “Group/Ungroup” actions if present.
- [ ] Delete: sidebar overflow “Group” variants if present.
- [ ] Rename: “Ungroup” (sprites) → **Remove from formation**.
- [ ] Rename: “Dissolve group” → **Dissolve formation**.

Evidence:
- [ ] Mockup: `.plans/mockups/workflow-simplification/07-grouping-single-path.svg`

## 2) Assets Dock: Single Import + Drag-to-Replace

Workflows impacted:
- Atomic: A20, A21
- Composite: W4, W5, W6

Duplicate entrypoints check:
- [ ] One import door only: Assets Dock (`+ Import`).
- [ ] Remove/merge any alternative importer panels into “Advanced…” under Assets Dock (no competing “import” destinations).

Steps + pointer travel:
- [ ] Replace-asset flow stays on-canvas (drag to sprite) with hover highlight + tooltip (discoverability).

Style consistency:
- [ ] Drag-drop assignment uses the same affordance pattern everywhere (target highlight + tooltip).

Concrete delete/merge:
- [ ] Merge: “Advanced import” (spritesheet slicing, auto-hitbox, etc.) is launched from Assets Dock (not a separate competing panel).
- [ ] Merge/remove: audio import panel is folded into Assets Dock audio tab.

Evidence:
- [ ] Mockup: `.plans/mockups/workflow-simplification/02-assets-import-and-assignment.svg`

## 3) Actions/Events: Single Editing Surface

Workflows impacted:
- Atomic: A35 (edit actions), A36/A37 (patterns) (names will vary per project)
- Composite: W14

Duplicate entrypoints check:
- [ ] Remove the separate “Attached Actions” UI.
- [ ] Keep only one workflow: **Actions/Events** panel for creating handlers + editing steps.

Steps + pointer travel:
- [ ] Ensure “discover events” and “edit steps” are co-located in the same panel (no bouncing between panels).

Style consistency:
- [ ] Reuse existing list/selection-bar patterns (multi-select steps → Make Parallel, Convert → Pattern, etc.).

Concrete delete/merge/rename:
- [ ] Delete: Attached Actions panel (if present).
- [ ] Rename: panel/foldout title to **Actions/Events** and add a 1-line subtitle: “Create event handlers and edit the action steps they run.”

Evidence:
- [ ] Mockup: `.plans/mockups/workflow-simplification/08-events-single-surface.svg`

## 4) Audit Pass (to confirm simplification worked)

- [ ] For each major task (group, remove from formation, dissolve formation, import asset, place asset, replace asset, actions/events), confirm:
  - One discoverable primary path exists.
  - Any shortcuts are parity-only (same behavior), not alternate workflows.
  - Pointer travel is minimized (actions co-located).
