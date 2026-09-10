# AI tools

6 bits are in this category.

| ID | Label | Description | Requires | Inputs |
|---|---|---|---|---|
| `durandal` | Derrik’s Durandal persona and skin | Optional personal persona from nixos-config; retains its original text and paths | hermes, hermes-shared | — |
| `hermes` | Hermes Agent service | Hermes Agent service | — | hermes-agent |
| `hermes-profiles` | Hermes support, architect, builder and review profiles | Hermes support, architect, builder and review profiles | hermes, hermes-shared | — |
| `hermes-runtime` | Hermes runtime compatibility patch | Branch-derived Python 3.12 workaround and nix-ld libraries; needs validation against the selected Hermes revision | hermes | — |
| `hermes-shared` | Shared Hermes CLI workspace | Shared Hermes CLI workspace | hermes, user | — |
| `muse` | Muse Code runtime updater | Downloads the upstream installer at runtime; this bit does not pin Muse itself | user | — |
