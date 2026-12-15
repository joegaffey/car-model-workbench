# Car Model Workbench — agent instructions

This is a local browser car-model studio. It is **not** part of a static
Pages build. It runs against a local Vite plugin model store; it cannot be
hosted on static Pages.

## Commands

```bash
npm run dev -- --host 0.0.0.0 --port 3000
npx tsc --noEmit
npm run build
```

- Local: `http://localhost:3000/`
- `--host 0.0.0.0` is optional and enables LAN access.

The dev server is the only supported way to run the viewer because the model
store is a Vite plugin (`server/model-store.ts`). A preview or static host has
no `/api/*` routes.

## Data safety

- `.data/` is local-only and gitignored. It holds the version history
  (`state.json`, `versions/`, `selection.json`, `archive/`). Back it up
  separately (copy the directory); never commit it.
- `GET /api/model` reports the current version. Check it **before** and
  **after** any work: another session or the user may have saved meanwhile.
- Never save a scene version unless the user expects persistence.
- Never delete or replace a version unless explicitly asked. Prefer saving a
  new labelled version over overwriting.
- Full-scene and per-version GLB downloads are read-only. They must not switch
  the current version or save anything.

See `.agents/skills/vehicle-mesh-cleanup/SKILL.md` and its `references/` for the
detailed workflow and geometry rules.

## Modeling conventions

- Preserve part names, transforms, materials, and hidden parts unless the task
  changes them.
- Work in `+X/-X` halves split at the centerline (`x = 0`). Mirror one side to
  the other; keep the centerline seam open unless a cap is explicitly requested.
- Do not add center caps unless asked. An uncapped seam stays open by design.
- Preview destructive geometry operations before committing them.
- Validate triangle counts, world bounds, normals, and seam continuity.
- Dedupe profile boundary vertices by coordinate before building bridges so
  bridge faces do not overlap.

## UI conventions

- Keep controls labelled with `title` and `aria-label`.
- Help text and toasts are part of the UI. Update them when behaviour changes.
- Toasts only for discrete completed actions, not continuous state.
- `?` opens help; `Esc` closes it.
- If the shared checkout has other agents' changes, use a separate feature
  worktree for this tool.

## Export handoff

1. Save the scene as a new labelled version when persistence is expected.
2. Download the full-scene GLB from the workbench (`onlyVisible: false`,
   includes hidden parts) or a read-only specific version GLB.
3. Host-project baking, registration, and import are external and not included
   in this repository.

Static Pages cannot host this viewer or its version history.
