# Our LEGO Builds

A simple static website of LEGO-style projects. Each project has step-by-step building instructions plus STL files to 3D print the pieces.

- `index.html` is the project menu. It reads `projects.json`.
- `guide.html?p=<slug>` is the instructions page. It is shared by every project and loads `projects/<slug>/model.json`.

Hosted on Hostinger at legos.claysites.com, deployed from this repo. The pages load their data with `fetch`, so to test locally run `python -m http.server` in this folder rather than double-clicking the file.

## Adding a project

1. Create `projects/<slug>/` with:
   - `model.json` holds the build data: grid size, every piece with its position and layer, colours, the parts list (BOM) and links to the files.
   - `thumb.png` is the square menu picture.
   - `preview.png` is a larger render (optional).
   - `files/` holds `stl_pieces/`, `batch_plates/`, the `.ldr` model, the parts list CSV and the BrickLink wanted list.
   - `<slug>-all-stl.zip` holds every STL in one download.
2. Add an entry to `projects.json`:

```json
{ "slug": "my-build", "title": "My Build", "blurb": "One line about it.", "pieces": 300, "size": "15 cm tall", "level": "Medium build", "added": "2026-12-01" }
```

## Projects

| Project | Pieces | Added |
|---|---|---|
| Grey Cat | 611 | 2026-11-30 |
| Brown Cat | 687 | 2026-11-30 |
| Grey Cat (3D-printed kit) | 46 + 7 inserts + 70 pins | 2026-11-30 |
