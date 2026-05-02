# Editor Subtree Rules (template)

Scope: editor UI code (panels, inspector, docks, toolbars).

## Style Contract (template examples; generalize in your repo)
- Conceptual pairs belong side-by-side (X/Y, W/H, rows/cols, etc.).
- Prefer near-cursor surfaces for selection/object actions before adding distant UI.
- Avoid introducing duplicate ways to do the same task.

## Workflow hygiene
- Define atomic workflows first, then composite workflows.
- Keep one obvious primary path per task.

