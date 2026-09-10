# Inputs and overlays

Built-in inputs are available from the input menu and can also be selected with `--inputs`. The generated flake declares them in its `inputs` block and passes them to outputs. Add arbitrary repositories with repeated `--input name=url` arguments.

| Name | URL | Follows |
|---|---|---|
| `antigravity-nix` | `github:jacopone/antigravity-nix` | `nixpkgs` → `nixpkgs` |
| `hermes-agent` | `github:NousResearch/hermes-agent` | — |
| `soltros-nixpkgs` | `github:soltros/soltros_nixpkgs` | `nixpkgs` → `nixpkgs` |
| `unity-on-nix` | `github:soltros/unity-on-nix` | `nixpkgs` → `nixpkgs` |
| `voxtype` | `github:peteonrails/voxtype/v0.7.5` | `nixpkgs` → `nixpkgs` |
| `nur` | `github:nix-community/NUR` | `nixpkgs` → `nixpkgs` |

## Custom declarations

Use `--input NAME=URL` for an extra flake input and `--overlay PATH` for a Nix overlay file or expression. Bits may declare required inputs; Flakebuilder reports missing selections before writing the final output.

See [NUR package shopping](NUR) for the repository and package browser.
