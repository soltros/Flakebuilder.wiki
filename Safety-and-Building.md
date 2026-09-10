# Generation, validation, and building

Flakebuilder generates a normal `flake.nix` in the selected output directory. By default this is `~/generated_flakes`; existing directories are backed up automatically, while `--force` permits replacement of a custom destination.

Generation is independent from validation. The file is saved before any optional checks, so parse errors, lock failures, evaluation failures, or build failures do not prevent you from inspecting and editing the result.

The interactive flow is review-first: `g` opens the generated source, `y` opens a confirmation prompt, and a second `y` starts generation. Generation always saves the source before checks.

The default post-generation dry-run uses `nix flake show`; configurations with embedded hardware also run the fuller `nix flake check --no-build`. `--lock` performs input locking and evaluation, while `--build` additionally builds the system toplevel. Flakebuilder does not activate or switch the resulting system. Review the generated code and run your preferred `nixos-rebuild` command yourself.
