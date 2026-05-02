# AGENTS.md (Root template for a GUI repo)

## UX Priorities (in order)
1. Intuitive primary workflow
2. Fewer total steps
3. Shorter mouse pointer travel distance
4. Style consistency (match established UI patterns)

## Significant Change Confirmation (ask before implementing)

Ask for confirmation before implementing any change that is likely to:
- Significantly change a workflow (primary entrypoints, gestures/shortcuts, moving actions across surfaces, selection semantics).
- Violate an established style pattern.

When asking, include:
- workflow(s) impacted
- current vs proposed primary path (brief steps)
- entrypoints added/removed/merged
- step-count + pointer-travel impact
- style rule impacted and why

## Style vs Workflow Tie-break

If violating style could improve workflow efficiency/intuitiveness, ask the user which to prioritize and present alternatives that preserve style.

