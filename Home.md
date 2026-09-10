# Flakebuilder

Flakebuilder builds a complete, single-file `flake.nix` from selectable configuration bits. It is a menu-driven derivation of [Configbuilder](https://github.com/soltros/configbuilder): choose a preset, add or remove bits, add inputs and overlays, then generate a flake you own.

The catalog currently contains **239 bits**, **12 presets**, and **5 built-in inputs**. Generated flakes are saved in `~/generated_flakes` by default.

## Quick start

```bash
git clone https://github.com/soltros/Flakebuilder.git
cd Flakebuilder
go run .
```

Use the interactive menu to select a preset and bits. The command line can generate non-interactively:

```bash
go run . --preset minimal --bits ssh,pipewire --output ~/generated_flakes/my-flake
```

Generation always writes the flake first. Optional parse, lock, evaluation, and build checks can then be run; a failed check never removes the generated file.

## Wiki navigation

* [Complete bit catalog](Bits)
* [Bits by category](Categories)
* [Presets](Presets)
* [Inputs and overlays](Inputs)
* [Building and validation](Safety-and-Building)
* [Catalog authoring](Catalog-Authoring)
* [NixOS Wiki coverage](Wiki-Source-Coverage)

Flakebuilder emits ordinary Nix code with no runtime dependency on external modules. See the repository [README](https://github.com/soltros/Flakebuilder#readme) for command options and development details.
