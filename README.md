# Car Model Workbench

A local browser car-mesh editor/studio for inspecting and cleaning vehicle
models. It supports part management, mesh editing (faces, edges, vertices),
version history, and GLB export.

![Car Model Workbench showing a cleaned-up blue car model with parts list and symmetry controls](screencap.png)

## Goal: cleaning up generative models

Generative 3D models arrive with rough, messy geometry: loose or overlapping
parts, bad topology, open seams, and inconsistent scale or placement. The
workbench exists to turn those raw generative outputs into clean, editable,
production-ready car meshes. It provides the targeted tools needed for that
cleanup — separating and joining parts, mirroring halves across the centerline,
filling holes, bridging profile boundaries, and fixing normals — while
preserving part names, materials, and transforms.

## Human–agent interaction paradigm

This is a shared workspace between a human and an AI agent, not a one-shot
pipeline:

- The **human** directs the work, inspects the model in the browser viewer,
  makes judgment calls on shape and art direction, and decides what to save.
- The **agent** performs mesh operations, records measurements and validation
  checks, and previews destructive edits before committing them.
- Both share the same local version history in `.data/`. Because the human and
  agent can act at any time, the agent checks `GET /api/model` before and after
  work and saves a new labelled version rather than overwriting existing ones.
- Every persistent change is explicit and reversible: previews are read-only,
  and downloads never switch the current version or save anything.

The UI and the agent instructions in `AGENTS.md` encode this contract so either
side can pick up the work without losing state.

## Requirements and setup

Requires Node.js and npm. From the repository root:

```bash
npm install
npm run dev -- --host 0.0.0.0 --port 3000
npx tsc --noEmit
npm run build
```

Open the app at http://localhost:3000/.

## Local model store requirement

The workbench requires the local Vite plugin model store
(`server/model-store.ts`). A preview or static host cannot serve the `/api/*`
routes or version history; use the dev server.

## Data safety

- `.data/` is local-only and gitignored. It holds the version history
  (`state.json`, `versions/`, `selection.json`, `archive/`). Back it up by
  copying the directory, and never commit it.
- Check `GET /api/model` before and after any work to confirm the current
  version; another session or the user may have saved meanwhile.
- Full-scene and version GLB downloads are read-only. They do not change the
  current version or save anything.
- Never overwrite or delete an existing version unless explicitly asked;
  prefer saving a new labelled version.

## Usage workflow

1. Load the current model or upload a GLB/glTF source.
2. Select faces, edges, or vertices.
3. Edit, separate, mirror, knife, fill, bridge, or transform parts.
4. Save a new labelled version when persistence is expected.
5. Download the full-scene GLB or a specific version GLB.

For detailed modelling and viewer rules, see
`.agents/skills/vehicle-mesh-cleanup/SKILL.md`.

## Export handoff

Download the full-scene GLB from the workbench using `onlyVisible: false` so
all parts, including hidden ones, are included. Host-project baking and
registration are outside this repository and are not included.

## License

Dual-licensed under Apache-2.0 or MIT. See `LICENSE-APACHE` and `LICENSE-MIT`.
