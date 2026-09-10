# Generation, validation, and building

Flakebuilder generates a normal `flake.nix` in the selected output directory. By default this is `~/generated_flakes`; existing directories are backed up automatically, while `--force` permits replacement of a custom destination.

Generation is independent from validation. The file is saved before any optional checks, so parse errors, lock failures, evaluation failures, or build failures do not prevent you from inspecting and editing the result.

Available checks include Nix syntax parsing, lock-file generation, `nix flake check`, and optional builds. Flakebuilder does not activate or switch the resulting system. Review the generated code and run your preferred `nixos-rebuild` command yourself.
