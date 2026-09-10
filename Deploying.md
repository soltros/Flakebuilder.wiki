# Deploying and using a generated flake

Flakebuilder writes a complete `flake.nix` to `~/generated_flakes` by default. The generated file is ordinary NixOS flake code and can be copied into the configuration directory you use for deployment.

## Review the result

Inspect the generated source before applying it:

```sh
less ~/generated_flakes/flake.nix
```

If the machine has an existing hardware configuration, regenerate with it embedded:

```sh
flakebuilder --state-version 26.05 \
  --hardware /etc/nixos/hardware-configuration.nix
```

Flakebuilder embeds the hardware expression in the single file. It does not import a local hardware file from the generated flake.

## Lock and check inputs

From the generated flake directory, resolve inputs and run the NixOS checks:

```sh
cd ~/generated_flakes
nix flake lock
nix flake check --no-build
```

The interactive generator already performs a non-activating dry-run. `--lock` and `--build` perform deeper checks during generation.

## Build without activating

Build the system closure first:

```sh
nix build .#nixosConfigurations.nixos.config.system.build.toplevel
```

For a different host name, replace `nixos` with the generated `--host` value.

## Deploy with nixos-rebuild

Copy or use the generated directory as your flake source, then choose the appropriate operation:

```sh
sudo nixos-rebuild test --flake ~/generated_flakes#nixos
sudo nixos-rebuild switch --flake ~/generated_flakes#nixos
sudo nixos-rebuild boot --flake ~/generated_flakes#nixos
```

* `test` activates the configuration until reboot.
* `switch` activates it and makes it the next boot configuration.
* `boot` makes it the next boot configuration without changing the running system.

Flakebuilder never runs these activation commands for you. Keep the previous generation available so you can roll back with your normal NixOS generation tools if needed.

## Keep and share the flake

Commit `flake.nix` and the resulting `flake.lock` to a private or public Git repository as appropriate. Do not commit secrets referenced by services. Generated selection metadata is stored in a comment so Flakebuilder can reopen the file with `--from`:

```sh
flakebuilder --from ~/generated_flakes/flake.nix
```

The default output directory creates backups when regenerating. Review those backups before deleting them.
