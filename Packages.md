# Nixpkgs package shop

Press `p` from the main selection menu to open the package shop. It searches the full scraped nixpkgs package index without adding every package to the configuration-bit catalog.

* `/` searches package names, attributes, and descriptions.
* Arrow keys or `j`/`k` navigate results.
* Space adds or removes a package from the selection basket.
* `Esc` returns to the main menu; `g` opens flake review.

Selected packages are emitted in `environment.systemPackages` as `pkgs.<attribute>`. Package attributes are checked against the bundled index before rendering; final availability is confirmed by Nix during dry-run, locking, or building.
