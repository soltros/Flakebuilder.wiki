# Catalog authoring

The catalog lives at [`internal/builder/catalog.json`](https://github.com/soltros/Flakebuilder/blob/main/internal/builder/catalog.json). A bit has an ID, label, category, description, and a Nix snippet under `bits/`. Optional `requires`, `conflicts`, and `inputs` fields express composition rules. Presets map names to tracks and ordered bit IDs.

Keep snippets declarative and composable. If a bit depends on an external flake input, list its catalog input key in `inputs`. Run `go test ./...` after edits. The importer at `tools/import_wiki_bits.py` can add conservative bits from the scraped NixOS Wiki corpus; review generated entries before committing.
