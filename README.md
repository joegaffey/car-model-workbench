# Car Model Workbench

A local browser car-mesh editor/studio for inspecting and cleaning vehicle
models. It supports part management, mesh editing (faces, edges, vertices),
version history, and GLB export.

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
