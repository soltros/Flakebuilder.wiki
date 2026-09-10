# NUR package shopping

Flakebuilder embeds a catalog of NUR repositories and the package attributes discovered for each repository.

## Interactive workflow

1. Press `n` from the category or bit selection screen.
2. Navigate repositories with arrows or `j`/`k`. Each row shows its package count.
3. Press Enter to open a repository's package list.
4. Press Space to add or remove a package. The selected repository is subscribed automatically.
5. Press Esc/Backspace to return, then `g` to review and generate.

The generated flake adds the pinned `github:nix-community/NUR` input and overlay. Selected packages are installed through references such as:

```nix
pkgs.nur.repos."owner"."package"
```

## Command line

Use repeatable flags when scripting a selection:

```sh
flakebuilder --state-version 26.05 \
  --nur-repo micron \
  --nur-package micron.somePackage \
  --yes
```

Package and repository names are checked against the bundled scrape catalog before rendering.
