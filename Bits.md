# Complete bit catalog

Every selectable configuration bit is listed below.

| ID | Label | Description | Requires | Inputs |
|---|---|---|---|---|
| `durandal` | Derrik’s Durandal persona and skin | Optional personal persona from nixos-config; retains its original text and paths | hermes, hermes-shared | — |
| `hermes` | Hermes Agent service | Hermes Agent service | — | hermes-agent |
| `hermes-profiles` | Hermes support, architect, builder and review profiles | Hermes support, architect, builder and review profiles | hermes, hermes-shared | — |
| `hermes-runtime` | Hermes runtime compatibility patch | Branch-derived Python 3.12 workaround and nix-ld libraries; needs validation against the selected Hermes revision | hermes | — |
| `hermes-shared` | Shared Hermes CLI workspace | Shared Hermes CLI workspace | hermes, user | — |
| `muse` | Muse Code runtime updater | Downloads the upstream installer at runtime; this bit does not pin Muse itself | user | — |
| `console-fonts` | Console fonts | Console fonts setting | — | — |
| `cosmic-theme` | Catppuccin COSMIC theme assets | Catppuccin COSMIC theme assets | desktop-cosmic | — |
| `cursor-themes` | Cursor theme support | Cursor theme support setting | — | — |
| `fonts` | Desktop fonts | Desktop fonts | — | — |
| `icons` | Papirus icons | Papirus icons | — | — |
| `plasma-theme` | Plasma dark appearance and fonts | Plasma dark appearance and fonts | desktop-plasma, fonts, icons | — |
| `plymouth` | Catppuccin Plymouth boot theme | Catppuccin Plymouth boot theme | — | — |
| `plymouth-basic` | Plymouth boot splash | Plymouth boot splash setting | — | — |
| `apps-backup` | Backup and storage tools | Backup and storage tools | — | — |
| `apps-communication` | Communication apps | Communication apps | unfree | — |
| `apps-development` | Development tools | Development tools | — | — |
| `apps-media` | Media and graphics | Media and graphics | — | — |
| `apps-office` | Office applications | Office applications | — | — |
| `apps-personal` | Additional personal applications | Additional personal applications | unfree | — |
| `apps-terminals` | Kitty and Alacritty | Kitty and Alacritty | — | — |
| `antigravity` | Antigravity applications | Antigravity applications | — | antigravity-nix |
| `atuin` | Atuin shell history | Atuin shell history setting | — | — |
| `calibre` | Calibre ebook manager | Calibre ebook manager setting | — | — |
| `chatgpt` | ChatGPT | ChatGPT | soltros-packages, unfree | — |
| `chromium` | Chromium browser | Chromium browser setting | — | — |
| `cli-tools` | Modern CLI tools | Modern CLI tools | — | — |
| `discord` | Discord client | Discord client setting | — | — |
| `emacs` | Emacs editor | Emacs editor setting | — | — |
| `firefox` | Firefox browser | Firefox browser setting | — | — |
| `flatpak` | Flatpak | Flatpak | — | — |
| `fzf` | Fzf fuzzy finder | Fzf fuzzy finder setting | — | — |
| `git` | Git version control | Git version control setting | — | — |
| `helix` | Helix editor | Helix editor setting | — | — |
| `kitty` | Kitty terminal | Kitty terminal setting | — | — |
| `libreoffice` | LibreOffice suite | LibreOffice suite setting | — | — |
| `neovim` | Neovim editor | Neovim editor setting | — | — |
| `nix-index` | Nix package index | Nix package index setting | — | — |
| `obsidian` | Obsidian notes | Obsidian notes setting | — | — |
| `qutebrowser` | Qutebrowser | Qutebrowser setting | — | — |
| `ranger` | Ranger terminal file manager | Ranger terminal file manager setting | — | — |
| `spotify` | Spotify client | Spotify client setting | — | — |
| `telegram` | Telegram desktop client | Telegram desktop client setting | — | — |
| `termsmith` | Termsmith | Termsmith | soltros-packages, unfree | — |
| `thunderbird` | Thunderbird mail client | Thunderbird mail client setting | — | — |
| `tmux` | Tmux terminal multiplexer | Tmux terminal multiplexer setting | — | — |
| `vim` | Vim editor | Vim editor setting | — | — |
| `voxtype` | Voxtype Vulkan dictation and GTK OSD | Voxtype Vulkan dictation and GTK OSD | typing-tools | voxtype |
| `vscode` | Visual Studio Code | Visual Studio Code setting | — | — |
| `vscodium` | VSCodium editor | VSCodium editor setting | — | — |
| `waterfox` | Waterfox | Waterfox | soltros-packages, unfree | — |
| `yazi` | Yazi terminal file manager | Yazi terminal file manager setting | — | — |
| `zellij` | Zellij terminal multiplexer | Zellij terminal multiplexer setting | — | — |
| `zoxide` | Zoxide directory jumper | Zoxide directory jumper setting | — | — |
| `borg` | Borg backup client | Borg backup client setting | — | — |
| `rclone` | Rclone cloud synchronization | Rclone cloud synchronization setting | — | — |
| `restic` | Restic backup client | Restic backup client setting | — | — |
| `rsync` | Rsync file synchronization | Rsync file synchronization setting | — | — |
| `boot-grub-efi` | GRUB (UEFI) | GRUB (UEFI) | — | — |
| `boot-systemd` | systemd-boot (UEFI) | systemd-boot (UEFI) | — | — |
| `kernel-default` | Distribution default kernel | Distribution default kernel | — | — |
| `kernel-latest` | Latest kernel | Latest kernel | — | — |
| `refind` | rEFInd bootloader | rEFInd bootloader setting | — | — |
| `secure-boot` | Secure Boot tooling | Secure Boot tooling setting | — | — |
| `u-boot` | U-Boot bootloader tools | U-Boot bootloader tools setting | — | — |
| `pipx-workaround` | Stable pipx test workaround | Stable pipx test workaround | — | — |
| `desktop-awesome` | Awesome window manager | Awesome window manager setting | — | — |
| `desktop-budgie` | Budgie desktop | Budgie desktop setting | — | — |
| `desktop-cinnamon` | Cinnamon desktop | Cinnamon desktop setting | — | — |
| `desktop-cosmic` | COSMIC | COSMIC | — | — |
| `desktop-dwm` | Dwm window manager | Dwm window manager setting | — | — |
| `desktop-gnome` | GNOME desktop | GNOME desktop setting | — | — |
| `desktop-hyprland` | Hyprland Wayland compositor | Hyprland Wayland compositor setting | — | — |
| `desktop-i3` | i3 window manager | i3 window manager setting | — | — |
| `desktop-lomiri` | Lomiri | Lomiri | portal-gtk | — |
| `desktop-lxqt` | LXQt desktop | LXQt desktop setting | — | — |
| `desktop-mate` | MATE desktop | MATE desktop setting | — | — |
| `desktop-niri` | Niri Wayland compositor | Niri Wayland compositor setting | — | — |
| `desktop-pantheon` | Pantheon | Pantheon | — | — |
| `desktop-plasma` | Plasma | Plasma | — | — |
| `desktop-qtile` | Qtile window manager | Qtile window manager setting | — | — |
| `desktop-sway` | Sway Wayland compositor | Sway Wayland compositor setting | — | — |
| `desktop-unity` | Unity | Unity | portal-gtk | unity-on-nix |
| `desktop-xfce` | XFCE desktop | XFCE desktop setting | — | — |
| `desktop-xmonad` | XMonad window manager | XMonad window manager setting | — | — |
| `gdm` | GDM display manager | GDM display manager setting | — | — |
| `greetd` | Greetd login manager | Greetd login manager setting | — | — |
| `lightdm` | LightDM display manager | LightDM display manager setting | — | — |
| `sddm` | SDDM display manager | SDDM display manager setting | — | — |
| `xserver` | Xorg server | Xorg server setting | — | — |
| `dconf` | Dconf settings database | Dconf settings database setting | — | — |
| `fuzzel` | Fuzzel application launcher | Fuzzel application launcher setting | — | — |
| `gnome-keyring` | GNOME keyring | GNOME keyring setting | — | — |
| `picom` | Picom compositor | Picom compositor setting | — | — |
| `plasma-hermes` | Plasma Durandal launcher and shortcut | Personal Hermes launcher, Kitty appearance and keyboard shortcut | desktop-plasma, hermes-shared, durandal, fonts, apps-terminals | — |
| `plasma-voxtype` | Plasma Voxtype shortcut | Plasma Voxtype shortcut | desktop-plasma, voxtype | — |
| `portal-gtk` | GTK desktop portal | GTK desktop portal | — | — |
| `redshift` | Redshift color temperature | Redshift color temperature setting | — | — |
| `rofi` | Rofi application launcher | Rofi application launcher setting | — | — |
| `swayidle` | Swayidle idle daemon | Swayidle idle daemon setting | — | — |
| `swaylock` | Swaylock screen locker | Swaylock screen locker setting | — | — |
| `typing-tools` | Input emulation and typing tools | Input emulation and typing tools | user | — |
| `waybar` | Waybar status bar | Waybar status bar setting | — | — |
| `clang` | Clang compiler toolchain | Clang compiler toolchain setting | — | — |
| `devenv` | Devenv project environments | Devenv project environments setting | — | — |
| `direnv` | Direnv development environments | Direnv development environments setting | — | — |
| `gcc` | GCC compiler toolchain | GCC compiler toolchain setting | — | — |
| `go` | Go toolchain | Go toolchain setting | — | — |
| `nodejs` | Node.js toolchain | Node.js toolchain setting | — | — |
| `python` | Python toolchain | Python toolchain setting | — | — |
| `rust` | Rust toolchain | Rust toolchain setting | — | — |
| `dolphin` | Dolphin emulator | Dolphin emulator setting | — | — |
| `gamemode` | GameMode | GameMode | — | — |
| `gamemode-tuning` | Desktop GameMode priority tuning | Desktop GameMode priority tuning | gamemode | — |
| `lutris` | Lutris game launcher | Lutris game launcher setting | — | — |
| `retroarch` | RetroArch emulator | RetroArch emulator setting | — | — |
| `steam` | Steam and Remote Play | Steam and Remote Play | unfree | — |
| `steam-gamescope` | Steam Gamescope session | Steam Gamescope session setting | — | — |
| `amd-cpu` | AMD microcode and active P-state | AMD microcode and active P-state | — | — |
| `amd-legacy` | AMD SI/CIK and pre-Vega OpenCL | AMD SI/CIK and pre-Vega OpenCL | gpu-amd | — |
| `backlight` | Backlight control | Backlight control setting | — | — |
| `bluetooth` | Bluetooth | Bluetooth | — | — |
| `drawing-tablet` | Drawing tablet support | Drawing tablet support setting | — | — |
| `fwupd` | Firmware update service | Firmware update service setting | — | — |
| `gpu-amd` | AMD graphics | AMD graphics | — | — |
| `gpu-intel` | Intel graphics and media acceleration | Intel graphics and media acceleration | — | — |
| `intel-cpu` | Intel microcode | Intel microcode | — | — |
| `intel-panel-power` | Intel laptop panel power tuning | Intel laptop panel power tuning | gpu-intel | — |
| `intel-sof` | Intel SOF audio firmware | Intel SOF audio firmware | — | — |
| `logitech` | Logitech device support | Logitech device support setting | — | — |
| `mesa` | Mesa OpenGL drivers | Mesa OpenGL drivers setting | — | — |
| `nvidia` | NVIDIA graphics | NVIDIA graphics setting | — | — |
| `opengl` | OpenGL graphics stack | OpenGL graphics stack setting | — | — |
| `openrgb` | OpenRGB hardware control | OpenRGB hardware control setting | — | — |
| `pcscd` | PC/SC smart card daemon | PC/SC smart card daemon setting | — | — |
| `sane` | Scanner support | Scanner support setting | — | — |
| `smartd` | SMART disk monitoring | SMART disk monitoring setting | — | — |
| `thunderbolt` | Thunderbolt authorization | Thunderbolt authorization setting | — | — |
| `touchpad` | Libinput touchpad support | Libinput touchpad support setting | — | — |
| `touchpad-flat` | Disable touchpad acceleration | Disable touchpad acceleration setting | — | — |
| `zsa-keyboards` | ZSA keyboard udev rules | ZSA keyboard udev rules setting | — | — |
| `gstreamer` | GStreamer multimedia stack | GStreamer multimedia stack setting | — | — |
| `kodi` | Kodi media center | Kodi media center setting | — | — |
| `mpv` | MPV media player | MPV media player setting | — | — |
| `obs` | OBS Studio | OBS Studio setting | — | — |
| `avahi` | Avahi service discovery | Avahi service discovery setting | — | — |
| `chrony` | Chrony time synchronization | Chrony time synchronization setting | — | — |
| `firewall-base` | Stateful firewall | Stateful firewall setting | — | — |
| `firewall-ping` | Allow ICMP ping | Allow ICMP ping setting | — | — |
| `ipv6` | IPv6 networking | IPv6 networking setting | — | — |
| `iwd` | IWD wireless backend | IWD wireless backend setting | — | — |
| `networkd-dispatcher` | Networkd dispatcher | Networkd dispatcher setting | — | — |
| `networkmanager` | NetworkManager | NetworkManager | — | — |
| `ntp` | NTP time synchronization | NTP time synchronization setting | — | — |
| `openvpn` | OpenVPN client tools | OpenVPN client tools setting | — | — |
| `resolved` | systemd-resolved DNS | systemd-resolved DNS setting | — | — |
| `ssh` | OpenSSH server | OpenSSH server | — | — |
| `tailscale` | Tailscale | Tailscale | — | — |
| `wireguard` | WireGuard tools | WireGuard tools setting | — | — |
| `auto-gc` | Automatic Nix store garbage collection | Automatic Nix store garbage collection setting | — | — |
| `auto-upgrade` | Automatic NixOS upgrades | Automatic NixOS upgrades setting | — | — |
| `binary-cache` | Nix substituter cache | Nix substituter cache setting | — | — |
| `nix-sandbox` | Nix sandbox | Nix sandbox setting | — | — |
| `specialisations` | NixOS specialisations example | NixOS specialisations example setting | — | — |
| `search-option-accounts-calendar-basepath-77ad485e` | accounts.calendar.basePath | Declarative example for NixOS option accounts.calendar.basePath | — | — |
| `search-option-boot-bcache-enable-0812a1cd` | boot.bcache.enable | Declarative example for NixOS option boot.bcache.enable | — | — |
| `search-option-boot-binfmt-addemulatedsystemstonixsandbox-c0bae12a` | boot.binfmt.addEmulatedSystemsToNixSandbox | Declarative example for NixOS option boot.binfmt.addEmulatedSystemsToNixSandbox | — | — |
| `search-option-boot-bootspec-enablevalidation-95347bf9` | boot.bootspec.enableValidation | Declarative example for NixOS option boot.bootspec.enableValidation | — | — |
| `search-option-boot-devshmsize-f76b8b0f` | boot.devShmSize | Declarative example for NixOS option boot.devShmSize | — | — |
| `search-option-boot-devsize-7b007276` | boot.devSize | Declarative example for NixOS option boot.devSize | — | — |
| `search-option-boot-growpartition-2d1dcd07` | boot.growPartition | Declarative example for NixOS option boot.growPartition | — | — |
| `search-option-boot-initrd-clevis-enable-1438b906` | boot.initrd.clevis.enable | Declarative example for NixOS option boot.initrd.clevis.enable | — | — |
| `search-option-boot-initrd-clevisluksaskpass-enable-f91f534f` | boot.initrd.clevisLuksAskpass.enable | Declarative example for NixOS option boot.initrd.clevisLuksAskpass.enable | — | — |
| `search-option-boot-initrd-compressor-c9686241` | boot.initrd.compressor | Declarative example for NixOS option boot.initrd.compressor | — | — |
| `search-option-boot-initrd-network-ifstate-enable-4c675dd9` | boot.initrd.network.ifstate.enable | Declarative example for NixOS option boot.initrd.network.ifstate.enable | — | — |
| `search-option-boot-initrd-nix-store-veritysetup-enable-a7a9f521` | boot.initrd.nix-store-veritysetup.enable | Declarative example for NixOS option boot.initrd.nix-store-veritysetup.enable | — | — |
| `search-option-boot-initrd-services-bcache-enable-871eda7b` | boot.initrd.services.bcache.enable | Declarative example for NixOS option boot.initrd.services.bcache.enable | — | — |
| `search-option-boot-initrd-services-lvm-enable-4b2fb6aa` | boot.initrd.services.lvm.enable | Declarative example for NixOS option boot.initrd.services.lvm.enable | — | — |
| `search-option-boot-initrd-systemd-dbus-enable-03b59f7d` | boot.initrd.systemd.dbus.enable | Declarative example for NixOS option boot.initrd.systemd.dbus.enable | — | — |
| `search-option-boot-initrd-systemd-dmverity-enable-bda07f92` | boot.initrd.systemd.dmVerity.enable | Declarative example for NixOS option boot.initrd.systemd.dmVerity.enable | — | — |
| `search-option-boot-initrd-systemd-enable-78e05bc6` | boot.initrd.systemd.enable | Declarative example for NixOS option boot.initrd.systemd.enable | — | — |
| `search-option-boot-initrd-systemd-fido2-enable-2b28853e` | boot.initrd.systemd.fido2.enable | Declarative example for NixOS option boot.initrd.systemd.fido2.enable | — | — |
| `search-option-boot-initrd-systemd-network-wait-online-enable-e1ba007d` | boot.initrd.systemd.network.wait-online.enable | Declarative example for NixOS option boot.initrd.systemd.network.wait-online.enable | — | — |
| `search-option-boot-initrd-systemd-network-wait-online-timeout-b36a611b` | boot.initrd.systemd.network.wait-online.timeout | Declarative example for NixOS option boot.initrd.systemd.network.wait-online.timeout | — | — |
| `search-option-boot-initrd-systemd-repart-device-976ce094` | boot.initrd.systemd.repart.device | Declarative example for NixOS option boot.initrd.systemd.repart.device | — | — |
| `search-option-boot-initrd-systemd-repart-empty-71633b29` | boot.initrd.systemd.repart.empty | Declarative example for NixOS option boot.initrd.systemd.repart.empty | — | — |
| `search-option-boot-initrd-systemd-repart-enable-4f4e9f91` | boot.initrd.systemd.repart.enable | Declarative example for NixOS option boot.initrd.systemd.repart.enable | — | — |
| `search-option-boot-initrd-systemd-root-b2e392aa` | boot.initrd.systemd.root | Declarative example for NixOS option boot.initrd.systemd.root | — | — |
| `search-option-boot-initrd-systemd-tpm2-enable-79b67195` | boot.initrd.systemd.tpm2.enable | Declarative example for NixOS option boot.initrd.systemd.tpm2.enable | — | — |
| `search-option-boot-initrd-systemd-tpm2-pcrphases-enable-0ee2002c` | boot.initrd.systemd.tpm2.pcrphases.enable | Declarative example for NixOS option boot.initrd.systemd.tpm2.pcrphases.enable | — | — |
| `search-option-boot-initrd-unl0kr-allowvendordrivers-e3b443c7` | boot.initrd.unl0kr.allowVendorDrivers | Declarative example for NixOS option boot.initrd.unl0kr.allowVendorDrivers | — | — |
| `search-option-boot-initrd-unl0kr-enable-a6fdec81` | boot.initrd.unl0kr.enable | Declarative example for NixOS option boot.initrd.unl0kr.enable | — | — |
| `search-option-boot-iscsi-initiator-discoverportal-da8d74ae` | boot.iscsi-initiator.discoverPortal | Declarative example for NixOS option boot.iscsi-initiator.discoverPortal | — | — |
| `search-option-boot-iscsi-initiator-loglevel-724eedad` | boot.iscsi-initiator.logLevel | Declarative example for NixOS option boot.iscsi-initiator.logLevel | — | — |
| `search-option-boot-iscsi-initiator-name-fdc65f79` | boot.iscsi-initiator.name | Declarative example for NixOS option boot.iscsi-initiator.name | — | — |
| `search-option-boot-iscsi-initiator-target-6b9e4b79` | boot.iscsi-initiator.target | Declarative example for NixOS option boot.iscsi-initiator.target | — | — |
| `search-option-boot-kernel-enable-0f5afb4d` | boot.kernel.enable | Declarative example for NixOS option boot.kernel.enable | — | — |
| `search-option-boot-kernel-randstructseed-f95717f0` | boot.kernel.randstructSeed | Declarative example for NixOS option boot.kernel.randstructSeed | — | — |
| `search-option-boot-kexec-enable-d068ae4e` | boot.kexec.enable | Declarative example for NixOS option boot.kexec.enable | — | — |
| `search-option-boot-loader-external-enable-0d5ff291` | boot.loader.external.enable | Declarative example for NixOS option boot.loader.external.enable | — | — |
| `search-option-boot-loader-generic-extlinux-compatible-configurationlimit-b4844199` | boot.loader.generic-extlinux-compatible.configurationLimit | Declarative example for NixOS option boot.loader.generic-extlinux-compatible.configurationLimit | — | — |
| `search-option-boot-loader-grub-backgroundcolor-070079ab` | boot.loader.grub.backgroundColor | Declarative example for NixOS option boot.loader.grub.backgroundColor | — | — |
| `search-option-boot-loader-grub-configurationlimit-d8ee14be` | boot.loader.grub.configurationLimit | Declarative example for NixOS option boot.loader.grub.configurationLimit | — | — |
| `search-option-boot-loader-grub-configurationname-64a586ba` | boot.loader.grub.configurationName | Declarative example for NixOS option boot.loader.grub.configurationName | — | — |
| `search-option-boot-loader-grub-device-39baa396` | boot.loader.grub.device | Declarative example for NixOS option boot.loader.grub.device | — | — |
| `search-option-boot-loader-grub-extraperentryconfig-ed2713a3` | boot.loader.grub.extraPerEntryConfig | Declarative example for NixOS option boot.loader.grub.extraPerEntryConfig | — | — |
| `search-option-boot-loader-grub-fontsize-993f44e5` | boot.loader.grub.fontSize | Declarative example for NixOS option boot.loader.grub.fontSize | — | — |
| `search-option-boot-loader-grub-gfxmodebios-e2d70eec` | boot.loader.grub.gfxmodeBios | Declarative example for NixOS option boot.loader.grub.gfxmodeBios | — | — |
| `search-option-boot-loader-grub-gfxmodeefi-faea6fed` | boot.loader.grub.gfxmodeEfi | Declarative example for NixOS option boot.loader.grub.gfxmodeEfi | — | — |
| `search-option-boot-loader-grub-gfxpayloadbios-0bb814f2` | boot.loader.grub.gfxpayloadBios | Declarative example for NixOS option boot.loader.grub.gfxpayloadBios | — | — |
| `search-option-boot-loader-grub-gfxpayloadefi-a9044e10` | boot.loader.grub.gfxpayloadEfi | Declarative example for NixOS option boot.loader.grub.gfxpayloadEfi | — | — |
| `search-option-boot-loader-grub-theme-8a765476` | boot.loader.grub.theme | Declarative example for NixOS option boot.loader.grub.theme | — | — |
| `search-option-boot-loader-limine-biossupport-526ad102` | boot.loader.limine.biosSupport | Declarative example for NixOS option boot.loader.limine.biosSupport | — | — |
| `search-option-boot-loader-limine-efiinstallasremovable-3fc1d972` | boot.loader.limine.efiInstallAsRemovable | Declarative example for NixOS option boot.loader.limine.efiInstallAsRemovable | — | — |
| `search-option-boot-loader-limine-efisupport-b1743ead` | boot.loader.limine.efiSupport | Declarative example for NixOS option boot.loader.limine.efiSupport | — | — |
| `search-option-boot-loader-limine-enable-98758cca` | boot.loader.limine.enable | Declarative example for NixOS option boot.loader.limine.enable | — | — |
| `search-option-boot-loader-limine-enableeditor-c45d4f04` | boot.loader.limine.enableEditor | Declarative example for NixOS option boot.loader.limine.enableEditor | — | — |
| `search-option-boot-loader-limine-enrollconfig-bcba6a67` | boot.loader.limine.enrollConfig | Declarative example for NixOS option boot.loader.limine.enrollConfig | — | — |
| `search-option-boot-loader-limine-force-8466b330` | boot.loader.limine.force | Declarative example for NixOS option boot.loader.limine.force | — | — |
| `search-option-boot-loader-limine-maxgenerations-6e6b35e0` | boot.loader.limine.maxGenerations | Declarative example for NixOS option boot.loader.limine.maxGenerations | — | — |
| `search-option-boot-loader-limine-paniconchecksummismatch-b0327c55` | boot.loader.limine.panicOnChecksumMismatch | Declarative example for NixOS option boot.loader.limine.panicOnChecksumMismatch | — | — |
| `search-option-boot-loader-limine-resolution-eceda22a` | boot.loader.limine.resolution | Declarative example for NixOS option boot.loader.limine.resolution | — | — |
| `search-option-boot-loader-limine-secureboot-autoenrollkeys-enable-e386bc2d` | boot.loader.limine.secureBoot.autoEnrollKeys.enable | Declarative example for NixOS option boot.loader.limine.secureBoot.autoEnrollKeys.enable | — | — |
| `search-option-boot-loader-limine-secureboot-autogeneratekeys-eafc30c6` | boot.loader.limine.secureBoot.autoGenerateKeys | Declarative example for NixOS option boot.loader.limine.secureBoot.autoGenerateKeys | — | — |
| `search-option-boot-loader-limine-secureboot-enable-21daf448` | boot.loader.limine.secureBoot.enable | Declarative example for NixOS option boot.loader.limine.secureBoot.enable | — | — |
| `search-option-boot-loader-limine-style-backdrop-121b0129` | boot.loader.limine.style.backdrop | Declarative example for NixOS option boot.loader.limine.style.backdrop | — | — |
| `search-option-boot-loader-limine-style-interface-helphidden-2fcf67de` | boot.loader.limine.style.interface.helpHidden | Declarative example for NixOS option boot.loader.limine.style.interface.helpHidden | — | — |
| `search-option-boot-loader-limine-validatechecksums-3b0bdfe6` | boot.loader.limine.validateChecksums | Declarative example for NixOS option boot.loader.limine.validateChecksums | — | — |
| `search-option-boot-loader-refind-efiinstallasremovable-1c0858a3` | boot.loader.refind.efiInstallAsRemovable | Declarative example for NixOS option boot.loader.refind.efiInstallAsRemovable | — | — |
| `search-option-boot-loader-refind-enable-e93ba393` | boot.loader.refind.enable | Declarative example for NixOS option boot.loader.refind.enable | — | — |
| `search-option-boot-loader-refind-maxgenerations-aa55e021` | boot.loader.refind.maxGenerations | Declarative example for NixOS option boot.loader.refind.maxGenerations | — | — |
| `search-option-boot-loader-systemd-boot-configurationlimit-a383677b` | boot.loader.systemd-boot.configurationLimit | Declarative example for NixOS option boot.loader.systemd-boot.configurationLimit | — | — |
| `search-option-boot-modprobeconfig-enable-43143212` | boot.modprobeConfig.enable | Declarative example for NixOS option boot.modprobeConfig.enable | — | — |
| `search-option-boot-modprobeconfig-useubuntumoduleblacklist-9d7f9604` | boot.modprobeConfig.useUbuntuModuleBlacklist | Declarative example for NixOS option boot.modprobeConfig.useUbuntuModuleBlacklist | — | — |
| `search-option-boot-plymouth-enable-adb31bd5` | boot.plymouth.enable | Declarative example for NixOS option boot.plymouth.enable | — | — |
| `search-option-boot-plymouth-tpm2-totp-enable-a818883e` | boot.plymouth.tpm2-totp.enable | Declarative example for NixOS option boot.plymouth.tpm2-totp.enable | — | — |
| `search-option-boot-postbootcommands-20497308` | boot.postBootCommands | Declarative example for NixOS option boot.postBootCommands | — | — |
| `search-option-boot-resumedevice-3241d5e2` | boot.resumeDevice | Declarative example for NixOS option boot.resumeDevice | — | — |
| `search-option-boot-runsize-4fc939bb` | boot.runSize | Declarative example for NixOS option boot.runSize | — | — |
| `search-option-boot-swraid-enable-8fd8bb60` | boot.swraid.enable | Declarative example for NixOS option boot.swraid.enable | — | — |
| `search-option-boot-tmp-tmpfshugememorypages-d1d0afb7` | boot.tmp.tmpfsHugeMemoryPages | Declarative example for NixOS option boot.tmp.tmpfsHugeMemoryPages | — | — |
| `search-option-boot-tmp-usezram-5d85aec3` | boot.tmp.useZram | Declarative example for NixOS option boot.tmp.useZram | — | — |
| `search-option-boot-tmp-zramsettings-compression-algorithm-ffe82da6` | boot.tmp.zramSettings.compression-algorithm | Declarative example for NixOS option boot.tmp.zramSettings.compression-algorithm | — | — |
| `search-option-boot-tmp-zramsettings-fs-type-8a9f4f54` | boot.tmp.zramSettings.fs-type | Declarative example for NixOS option boot.tmp.zramSettings.fs-type | — | — |
| `search-option-boot-tmp-zramsettings-zram-size-7535bee5` | boot.tmp.zramSettings.zram-size | Declarative example for NixOS option boot.tmp.zramSettings.zram-size | — | — |
| `search-option-boot-uvesafb-enable-a37cac55` | boot.uvesafb.enable | Declarative example for NixOS option boot.uvesafb.enable | — | — |
| `search-option-boot-zfs-usekeyringforcredentials-bb4b69cd` | boot.zfs.useKeyringForCredentials | Declarative example for NixOS option boot.zfs.useKeyringForCredentials | — | — |
| `search-option-boot-zswap-enable-6ac33082` | boot.zswap.enable | Declarative example for NixOS option boot.zswap.enable | — | — |
| `search-option-console-enable-1b3b1360` | console.enable | Declarative example for NixOS option console.enable | — | — |
| `search-option-console-font-7a1f4596` | console.font | Declarative example for NixOS option console.font | — | — |
| `search-option-console-keymap-20e7e4ed` | console.keyMap | Declarative example for NixOS option console.keyMap | — | — |
| `search-option-documentation-man-man-db-enable-7e65b49c` | documentation.man.man-db.enable | Declarative example for NixOS option documentation.man.man-db.enable | — | — |
| `search-option-documentation-man-mandoc-enable-071d77b6` | documentation.man.mandoc.enable | Declarative example for NixOS option documentation.man.mandoc.enable | — | — |
| `search-option-documentation-man-mandoc-settings-output-fragment-9fe595b7` | documentation.man.mandoc.settings.output.fragment | Declarative example for NixOS option documentation.man.mandoc.settings.output.fragment | — | — |
| `search-option-documentation-man-mandoc-settings-output-toc-99be9710` | documentation.man.mandoc.settings.output.toc | Declarative example for NixOS option documentation.man.mandoc.settings.output.toc | — | — |
| `search-option-editorconfig-enable-527ad303` | editorconfig.enable | Declarative example for NixOS option editorconfig.enable | — | — |
| `search-option-environment-stub-ld-enable-99650a51` | environment.stub-ld.enable | Declarative example for NixOS option environment.stub-ld.enable | — | — |
| `search-option-environment-wordlist-enable-f4c2db18` | environment.wordlist.enable | Declarative example for NixOS option environment.wordlist.enable | — | — |
| `search-option-environment-wvdial-dialerdefaults-a3d9fd03` | environment.wvdial.dialerDefaults | Declarative example for NixOS option environment.wvdial.dialerDefaults | — | — |
| `search-option-fonts-fontconfig-antialiasing-d3fb0d8a` | fonts.fontconfig.antialiasing | Declarative example for NixOS option fonts.fontconfig.antialiasing | — | — |
| `search-option-fonts-fontconfig-hinting-c338d561` | fonts.fontconfig.hinting | Declarative example for NixOS option fonts.fontconfig.hinting | — | — |
| `search-option-fonts-fontconfig-subpixelrendering-225b858d` | fonts.fontconfig.subpixelRendering | Declarative example for NixOS option fonts.fontconfig.subpixelRendering | — | — |
| `search-option-gtk-cursortheme-name-bfec8b4e` | gtk.cursorTheme.name | Declarative example for NixOS option gtk.cursorTheme.name | — | — |
| `search-option-gtk-cursortheme-size-3cb73858` | gtk.cursorTheme.size | Declarative example for NixOS option gtk.cursorTheme.size | — | — |
| `search-option-gtk-enable-c0bc0d68` | gtk.enable | Declarative example for NixOS option gtk.enable | — | — |
| `search-option-gtk-font-name-169bbff7` | gtk.font.name | Declarative example for NixOS option gtk.font.name | — | — |
| `search-option-gtk-font-size-1477b7c3` | gtk.font.size | Declarative example for NixOS option gtk.font.size | — | — |
| `search-option-gtk-gtk2-configlocation-86fa5388` | gtk.gtk2.configLocation | Declarative example for NixOS option gtk.gtk2.configLocation | — | — |
| `search-option-gtk-gtk2-cursortheme-name-e10ecfed` | gtk.gtk2.cursorTheme.name | Declarative example for NixOS option gtk.gtk2.cursorTheme.name | — | — |
| `search-option-gtk-gtk2-cursortheme-size-4ae445b1` | gtk.gtk2.cursorTheme.size | Declarative example for NixOS option gtk.gtk2.cursorTheme.size | — | — |
| `search-option-gtk-gtk2-enable-7073f21f` | gtk.gtk2.enable | Declarative example for NixOS option gtk.gtk2.enable | — | — |
| `search-option-gtk-gtk2-extraconfig-6c49d09f` | gtk.gtk2.extraConfig | Declarative example for NixOS option gtk.gtk2.extraConfig | — | — |
| `search-option-gtk-gtk2-font-name-aaab7e3d` | gtk.gtk2.font.name | Declarative example for NixOS option gtk.gtk2.font.name | — | — |
| `search-option-gtk-gtk2-font-size-3b783c54` | gtk.gtk2.font.size | Declarative example for NixOS option gtk.gtk2.font.size | — | — |
| `search-option-gtk-gtk2-force-68718746` | gtk.gtk2.force | Declarative example for NixOS option gtk.gtk2.force | — | — |
| `search-option-gtk-gtk2-icontheme-name-7e41db59` | gtk.gtk2.iconTheme.name | Declarative example for NixOS option gtk.gtk2.iconTheme.name | — | — |
| `search-option-gtk-gtk2-theme-name-ff3debe2` | gtk.gtk2.theme.name | Declarative example for NixOS option gtk.gtk2.theme.name | — | — |
| `search-option-gtk-gtk3-cursortheme-name-bd526e23` | gtk.gtk3.cursorTheme.name | Declarative example for NixOS option gtk.gtk3.cursorTheme.name | — | — |
| `search-option-gtk-gtk3-cursortheme-size-3c41fc04` | gtk.gtk3.cursorTheme.size | Declarative example for NixOS option gtk.gtk3.cursorTheme.size | — | — |
| `search-option-gtk-gtk3-enable-55e10a85` | gtk.gtk3.enable | Declarative example for NixOS option gtk.gtk3.enable | — | — |
| `search-option-gtk-gtk3-font-name-b2289f68` | gtk.gtk3.font.name | Declarative example for NixOS option gtk.gtk3.font.name | — | — |
| `search-option-gtk-gtk3-font-size-b78a396e` | gtk.gtk3.font.size | Declarative example for NixOS option gtk.gtk3.font.size | — | — |
| `search-option-gtk-gtk3-icontheme-name-ce61ccfa` | gtk.gtk3.iconTheme.name | Declarative example for NixOS option gtk.gtk3.iconTheme.name | — | — |
| `search-option-gtk-gtk3-theme-name-ee85a970` | gtk.gtk3.theme.name | Declarative example for NixOS option gtk.gtk3.theme.name | — | — |
| `search-option-gtk-gtk4-cursortheme-name-aa8450d4` | gtk.gtk4.cursorTheme.name | Declarative example for NixOS option gtk.gtk4.cursorTheme.name | — | — |
| `search-option-gtk-gtk4-cursortheme-size-c8eb449b` | gtk.gtk4.cursorTheme.size | Declarative example for NixOS option gtk.gtk4.cursorTheme.size | — | — |
| `search-option-gtk-gtk4-enable-ed22a837` | gtk.gtk4.enable | Declarative example for NixOS option gtk.gtk4.enable | — | — |
| `search-option-gtk-gtk4-font-name-d6ebabb4` | gtk.gtk4.font.name | Declarative example for NixOS option gtk.gtk4.font.name | — | — |
| `search-option-gtk-gtk4-font-size-a52d95f2` | gtk.gtk4.font.size | Declarative example for NixOS option gtk.gtk4.font.size | — | — |
| `search-option-gtk-gtk4-icontheme-name-747e45f7` | gtk.gtk4.iconTheme.name | Declarative example for NixOS option gtk.gtk4.iconTheme.name | — | — |
| `search-option-gtk-gtk4-theme-name-96311d53` | gtk.gtk4.theme.name | Declarative example for NixOS option gtk.gtk4.theme.name | — | — |
| `search-option-gtk-icontheme-name-2206f602` | gtk.iconTheme.name | Declarative example for NixOS option gtk.iconTheme.name | — | — |
| `search-option-gtk-theme-name-b174f226` | gtk.theme.name | Declarative example for NixOS option gtk.theme.name | — | — |
| `search-option-hardware-alsa-defaultdevice-capture-daa7c020` | hardware.alsa.defaultDevice.capture | Declarative example for NixOS option hardware.alsa.defaultDevice.capture | — | — |
| `search-option-hardware-alsa-defaultdevice-playback-20b375c3` | hardware.alsa.defaultDevice.playback | Declarative example for NixOS option hardware.alsa.defaultDevice.playback | — | — |
| `search-option-hardware-alsa-enablebluetooth-b3b559d3` | hardware.alsa.enableBluetooth | Declarative example for NixOS option hardware.alsa.enableBluetooth | — | — |
| `search-option-hardware-alsa-enableossemulation-9f9e6954` | hardware.alsa.enableOSSEmulation | Declarative example for NixOS option hardware.alsa.enableOSSEmulation | — | — |
| `search-option-hardware-amdgpu-initrd-enable-23125cd1` | hardware.amdgpu.initrd.enable | Declarative example for NixOS option hardware.amdgpu.initrd.enable | — | — |
| `search-option-hardware-amdgpu-legacysupport-enable-9e1932ff` | hardware.amdgpu.legacySupport.enable | Declarative example for NixOS option hardware.amdgpu.legacySupport.enable | — | — |
| `search-option-hardware-amdgpu-opencl-enable-78ca6544` | hardware.amdgpu.opencl.enable | Declarative example for NixOS option hardware.amdgpu.opencl.enable | — | — |
| `search-option-hardware-amdgpu-overdrive-enable-6b3a49a6` | hardware.amdgpu.overdrive.enable | Declarative example for NixOS option hardware.amdgpu.overdrive.enable | — | — |
| `search-option-hardware-amdgpu-overdrive-ppfeaturemask-86f861bd` | hardware.amdgpu.overdrive.ppfeaturemask | Declarative example for NixOS option hardware.amdgpu.overdrive.ppfeaturemask | — | — |
| `search-option-hardware-amdgpu-zluda-enable-f664471a` | hardware.amdgpu.zluda.enable | Declarative example for NixOS option hardware.amdgpu.zluda.enable | — | — |
| `search-option-hardware-apple-touchbar-enable-b49c56cf` | hardware.apple.touchBar.enable | Declarative example for NixOS option hardware.apple.touchBar.enable | — | — |
| `search-option-hardware-block-defaultscheduler-2713f83b` | hardware.block.defaultScheduler | Declarative example for NixOS option hardware.block.defaultScheduler | — | — |
| `search-option-hardware-block-defaultschedulerrotational-dc442f48` | hardware.block.defaultSchedulerRotational | Declarative example for NixOS option hardware.block.defaultSchedulerRotational | — | — |
| `search-option-hardware-bluetooth-enable-8c70f58d` | hardware.bluetooth.enable | Declarative example for NixOS option hardware.bluetooth.enable | — | — |
| `search-option-hardware-bluetooth-hsphfpd-enable-500e4eb3` | hardware.bluetooth.hsphfpd.enable | Declarative example for NixOS option hardware.bluetooth.hsphfpd.enable | — | — |
| `search-option-hardware-brillo-enable-426ef808` | hardware.brillo.enable | Declarative example for NixOS option hardware.brillo.enable | — | — |
| `search-option-hardware-bumblebee-group-f976275b` | hardware.bumblebee.group | Declarative example for NixOS option hardware.bumblebee.group | — | — |
| `search-option-hardware-ckb-next-enable-b2d22477` | hardware.ckb-next.enable | Declarative example for NixOS option hardware.ckb-next.enable | — | — |
| `search-option-hardware-ckb-next-gid-525505db` | hardware.ckb-next.gid | Declarative example for NixOS option hardware.ckb-next.gid | — | — |
| `search-option-hardware-coral-pcie-enable-a50d7c81` | hardware.coral.pcie.enable | Declarative example for NixOS option hardware.coral.pcie.enable | — | — |
| `search-option-hardware-coral-usb-enable-b4147d72` | hardware.coral.usb.enable | Declarative example for NixOS option hardware.coral.usb.enable | — | — |
| `search-option-hardware-cpu-amd-ryzen-smu-enable-4c09d06c` | hardware.cpu.amd.ryzen-smu.enable | Declarative example for NixOS option hardware.cpu.amd.ryzen-smu.enable | — | — |
| `search-option-hardware-cpu-amd-sev-enable-38dbf534` | hardware.cpu.amd.sev.enable | Declarative example for NixOS option hardware.cpu.amd.sev.enable | — | — |
| `search-option-hardware-cpu-amd-sevguest-enable-269a7ef1` | hardware.cpu.amd.sevGuest.enable | Declarative example for NixOS option hardware.cpu.amd.sevGuest.enable | — | — |
| `search-option-hardware-cpu-intel-npu-enable-6ec93f6a` | hardware.cpu.intel.npu.enable | Declarative example for NixOS option hardware.cpu.intel.npu.enable | — | — |
| `search-option-hardware-cpu-intel-sgx-provision-enable-b7508562` | hardware.cpu.intel.sgx.provision.enable | Declarative example for NixOS option hardware.cpu.intel.sgx.provision.enable | — | — |
| `search-option-hardware-cpu-x86-msr-enable-c2d019db` | hardware.cpu.x86.msr.enable | Declarative example for NixOS option hardware.cpu.x86.msr.enable | — | — |
| `search-option-hardware-cpu-x86-msr-group-453d37f4` | hardware.cpu.x86.msr.group | Declarative example for NixOS option hardware.cpu.x86.msr.group | — | — |
| `search-option-hardware-cpu-x86-msr-mode-6e4e307a` | hardware.cpu.x86.msr.mode | Declarative example for NixOS option hardware.cpu.x86.msr.mode | — | — |
| `search-option-hardware-cpu-x86-msr-owner-6e1e6839` | hardware.cpu.x86.msr.owner | Declarative example for NixOS option hardware.cpu.x86.msr.owner | — | — |
| `search-option-hardware-decklink-enable-6789445e` | hardware.decklink.enable | Declarative example for NixOS option hardware.decklink.enable | — | — |
| `search-option-hardware-devicetree-filter-94dcb143` | hardware.deviceTree.filter | Declarative example for NixOS option hardware.deviceTree.filter | — | — |
| `search-option-hardware-devicetree-name-229cd0c9` | hardware.deviceTree.name | Declarative example for NixOS option hardware.deviceTree.name | — | — |
| `search-option-hardware-enableallfirmware-9de9eabe` | hardware.enableAllFirmware | Declarative example for NixOS option hardware.enableAllFirmware | — | — |
| `search-option-hardware-enableallhardware-3bd4e09d` | hardware.enableAllHardware | Declarative example for NixOS option hardware.enableAllHardware | — | — |
| `search-option-hardware-enableredistributablefirmware-7b2c059d` | hardware.enableRedistributableFirmware | Declarative example for NixOS option hardware.enableRedistributableFirmware | — | — |
| `search-option-hardware-facetimehd-enable-9d706e0d` | hardware.facetimehd.enable | Declarative example for NixOS option hardware.facetimehd.enable | — | — |
| `search-option-hardware-facetimehd-withcalibration-b6ae8ae3` | hardware.facetimehd.withCalibration | Declarative example for NixOS option hardware.facetimehd.withCalibration | — | — |
| `search-option-hardware-facter-detected-bluetooth-enable-5b8396ac` | hardware.facter.detected.bluetooth.enable | Declarative example for NixOS option hardware.facter.detected.bluetooth.enable | — | — |
| `search-option-hardware-facter-detected-camera-ipu6-enable-2765399d` | hardware.facter.detected.camera.ipu6.enable | Declarative example for NixOS option hardware.facter.detected.camera.ipu6.enable | — | — |
| `search-option-hardware-facter-detected-dhcp-enable-853513b7` | hardware.facter.detected.dhcp.enable | Declarative example for NixOS option hardware.facter.detected.dhcp.enable | — | — |
| `search-option-hardware-facter-detected-fingerprint-enable-7393059a` | hardware.facter.detected.fingerprint.enable | Declarative example for NixOS option hardware.facter.detected.fingerprint.enable | — | — |
| `search-option-hardware-facter-detected-graphics-amd-enable-34c529e9` | hardware.facter.detected.graphics.amd.enable | Declarative example for NixOS option hardware.facter.detected.graphics.amd.enable | — | — |
| `search-option-hardware-facter-detected-graphics-enable-8c625529` | hardware.facter.detected.graphics.enable | Declarative example for NixOS option hardware.facter.detected.graphics.enable | — | — |
| `search-option-hardware-facter-detected-networking-intel-2200bg-enable-36a5974a` | hardware.facter.detected.networking.intel._2200BG.enable | Declarative example for NixOS option hardware.facter.detected.networking.intel._2200BG.enable | — | — |
| `search-option-hardware-facter-detected-networking-intel-3945abg-enable-452b1f70` | hardware.facter.detected.networking.intel._3945ABG.enable | Declarative example for NixOS option hardware.facter.detected.networking.intel._3945ABG.enable | — | — |
| `search-option-hardware-facter-detected-uefi-supported-62976921` | hardware.facter.detected.uefi.supported | Declarative example for NixOS option hardware.facter.detected.uefi.supported | — | — |
| `search-option-hardware-facter-detected-virtualisation-hyperv-enable-d1c427f4` | hardware.facter.detected.virtualisation.hyperv.enable | Declarative example for NixOS option hardware.facter.detected.virtualisation.hyperv.enable | — | — |
| `search-option-hardware-facter-detected-virtualisation-none-enable-7eef8022` | hardware.facter.detected.virtualisation.none.enable | Declarative example for NixOS option hardware.facter.detected.virtualisation.none.enable | — | — |
| `search-option-hardware-facter-detected-virtualisation-oracle-enable-7c918c76` | hardware.facter.detected.virtualisation.oracle.enable | Declarative example for NixOS option hardware.facter.detected.virtualisation.oracle.enable | — | — |
| `search-option-hardware-facter-detected-virtualisation-parallels-enable-72902797` | hardware.facter.detected.virtualisation.parallels.enable | Declarative example for NixOS option hardware.facter.detected.virtualisation.parallels.enable | — | — |
| `search-option-hardware-facter-detected-virtualisation-qemu-enable-26c419a0` | hardware.facter.detected.virtualisation.qemu.enable | Declarative example for NixOS option hardware.facter.detected.virtualisation.qemu.enable | — | — |
| `search-option-hardware-facter-detected-virtualisation-virtio-scsi-enable-38ac042d` | hardware.facter.detected.virtualisation.virtio_scsi.enable | Declarative example for NixOS option hardware.facter.detected.virtualisation.virtio_scsi.enable | — | — |
| `search-option-hardware-fancontrol-enable-710d83dd` | hardware.fancontrol.enable | Declarative example for NixOS option hardware.fancontrol.enable | — | — |
| `search-option-hardware-flipperzero-enable-4d8cf622` | hardware.flipperzero.enable | Declarative example for NixOS option hardware.flipperzero.enable | — | — |
| `search-option-hardware-flirc-enable-f5ed1a6b` | hardware.flirc.enable | Declarative example for NixOS option hardware.flirc.enable | — | — |
| `search-option-hardware-fw-fanctrl-enable-a72ca916` | hardware.fw-fanctrl.enable | Declarative example for NixOS option hardware.fw-fanctrl.enable | — | — |
| `search-option-hardware-gpgsmartcards-enable-f8aa796e` | hardware.gpgSmartcards.enable | Declarative example for NixOS option hardware.gpgSmartcards.enable | — | — |
| `search-option-hardware-hid-fanatecff-enable-68b7c2ef` | hardware.hid-fanatecff.enable | Declarative example for NixOS option hardware.hid-fanatecff.enable | — | — |
| `search-option-hardware-i2c-enable-7304035b` | hardware.i2c.enable | Declarative example for NixOS option hardware.i2c.enable | — | — |
| `search-option-hardware-infiniband-enable-5f028852` | hardware.infiniband.enable | Declarative example for NixOS option hardware.infiniband.enable | — | — |
| `search-option-hardware-inputmodule-enable-b81e62c4` | hardware.inputmodule.enable | Declarative example for NixOS option hardware.inputmodule.enable | — | — |
| `search-option-hardware-intel-gpu-tools-enable-51c2d3ad` | hardware.intel-gpu-tools.enable | Declarative example for NixOS option hardware.intel-gpu-tools.enable | — | — |
| `search-option-hardware-ipu6-enable-efc4e56c` | hardware.ipu6.enable | Declarative example for NixOS option hardware.ipu6.enable | — | — |
| `search-option-hardware-keyboard-qmk-enable-8355e9b7` | hardware.keyboard.qmk.enable | Declarative example for NixOS option hardware.keyboard.qmk.enable | — | — |
| `search-option-hardware-keyboard-qmk-keychronsupport-774119a4` | hardware.keyboard.qmk.keychronSupport | Declarative example for NixOS option hardware.keyboard.qmk.keychronSupport | — | — |
| `search-option-hardware-keyboard-teck-enable-29d227fa` | hardware.keyboard.teck.enable | Declarative example for NixOS option hardware.keyboard.teck.enable | — | — |
| `search-option-hardware-keyboard-uhk-enable-823bd4a2` | hardware.keyboard.uhk.enable | Declarative example for NixOS option hardware.keyboard.uhk.enable | — | — |
| `search-option-hardware-keyboard-zsa-enable-21702a71` | hardware.keyboard.zsa.enable | Declarative example for NixOS option hardware.keyboard.zsa.enable | — | — |
| `search-option-hardware-ksm-enable-374140b0` | hardware.ksm.enable | Declarative example for NixOS option hardware.ksm.enable | — | — |
| `search-option-hardware-ledger-enable-6037576d` | hardware.ledger.enable | Declarative example for NixOS option hardware.ledger.enable | — | — |
| `search-option-hardware-libftdi-enable-0fce58e1` | hardware.libftdi.enable | Declarative example for NixOS option hardware.libftdi.enable | — | — |
| `search-option-hardware-libjaylink-enable-ebdf41e9` | hardware.libjaylink.enable | Declarative example for NixOS option hardware.libjaylink.enable | — | — |
| `search-option-hardware-logitech-lcd-enable-9a766b64` | hardware.logitech.lcd.enable | Declarative example for NixOS option hardware.logitech.lcd.enable | — | — |
| `search-option-hardware-logitech-wireless-enable-2c27a253` | hardware.logitech.wireless.enable | Declarative example for NixOS option hardware.logitech.wireless.enable | — | — |
| `search-option-hardware-mwprocapture-enable-19e6d0f0` | hardware.mwProCapture.enable | Declarative example for NixOS option hardware.mwProCapture.enable | — | — |
| `search-option-hardware-nfc-nci-enable-aa660715` | hardware.nfc-nci.enable | Declarative example for NixOS option hardware.nfc-nci.enable | — | — |
| `search-option-hardware-nvidia-branch-9d80ecbc` | hardware.nvidia.branch | Declarative example for NixOS option hardware.nvidia.branch | — | — |
| `search-option-hardware-nvidia-datacenter-enable-d2164a35` | hardware.nvidia.datacenter.enable | Declarative example for NixOS option hardware.nvidia.datacenter.enable | — | — |
| `search-option-hardware-nvidia-dynamicboost-enable-72aec919` | hardware.nvidia.dynamicBoost.enable | Declarative example for NixOS option hardware.nvidia.dynamicBoost.enable | — | — |
| `search-option-hardware-nvidia-forcefullcompositionpipeline-299979c7` | hardware.nvidia.forceFullCompositionPipeline | Declarative example for NixOS option hardware.nvidia.forceFullCompositionPipeline | — | — |
| `search-option-hardware-nvidia-gsp-enable-a0725ea8` | hardware.nvidia.gsp.enable | Declarative example for NixOS option hardware.nvidia.gsp.enable | — | — |
| `search-option-hardware-nvidia-modesetting-enable-1c7f1868` | hardware.nvidia.modesetting.enable | Declarative example for NixOS option hardware.nvidia.modesetting.enable | — | — |
| `search-option-hardware-nvidia-nvidiapersistenced-b269d077` | hardware.nvidia.nvidiaPersistenced | Declarative example for NixOS option hardware.nvidia.nvidiaPersistenced | — | — |
| `search-option-hardware-nvidia-nvidiasettings-34d10c75` | hardware.nvidia.nvidiaSettings | Declarative example for NixOS option hardware.nvidia.nvidiaSettings | — | — |
| `search-option-hardware-nvidia-open-fb4b262c` | hardware.nvidia.open | Declarative example for NixOS option hardware.nvidia.open | — | — |
| `search-option-hardware-nvidia-powermanagement-enable-06805d1b` | hardware.nvidia.powerManagement.enable | Declarative example for NixOS option hardware.nvidia.powerManagement.enable | — | — |
| `search-option-hardware-nvidia-powermanagement-finegrained-9040805c` | hardware.nvidia.powerManagement.finegrained | Declarative example for NixOS option hardware.nvidia.powerManagement.finegrained | — | — |
| `search-option-hardware-nvidia-powermanagement-kernelsuspendnotifier-be38915d` | hardware.nvidia.powerManagement.kernelSuspendNotifier | Declarative example for NixOS option hardware.nvidia.powerManagement.kernelSuspendNotifier | — | — |
| `search-option-hardware-nvidia-prime-allowexternalgpu-5680f1bb` | hardware.nvidia.prime.allowExternalGpu | Declarative example for NixOS option hardware.nvidia.prime.allowExternalGpu | — | — |
| `search-option-hardware-nvidia-prime-amdgpubusid-8686e842` | hardware.nvidia.prime.amdgpuBusId | Declarative example for NixOS option hardware.nvidia.prime.amdgpuBusId | — | — |
| `search-option-hardware-nvidia-prime-intelbusid-5373844f` | hardware.nvidia.prime.intelBusId | Declarative example for NixOS option hardware.nvidia.prime.intelBusId | — | — |
| `search-option-hardware-nvidia-prime-nvidiabusid-26314509` | hardware.nvidia.prime.nvidiaBusId | Declarative example for NixOS option hardware.nvidia.prime.nvidiaBusId | — | — |
| `search-option-hardware-nvidia-prime-offload-enable-8d17becc` | hardware.nvidia.prime.offload.enable | Declarative example for NixOS option hardware.nvidia.prime.offload.enable | — | — |
| `search-option-hardware-nvidia-prime-offload-enableoffloadcmd-cb5199cc` | hardware.nvidia.prime.offload.enableOffloadCmd | Declarative example for NixOS option hardware.nvidia.prime.offload.enableOffloadCmd | — | — |
| `search-option-hardware-nvidia-prime-offload-offloadcmdmainprogram-ea818410` | hardware.nvidia.prime.offload.offloadCmdMainProgram | Declarative example for NixOS option hardware.nvidia.prime.offload.offloadCmdMainProgram | — | — |
| `search-option-hardware-nvidia-prime-reversesync-enable-6b8b66bd` | hardware.nvidia.prime.reverseSync.enable | Declarative example for NixOS option hardware.nvidia.prime.reverseSync.enable | — | — |
| `search-option-hardware-nvidia-prime-reversesync-setupcommands-enable-0e1a482d` | hardware.nvidia.prime.reverseSync.setupCommands.enable | Declarative example for NixOS option hardware.nvidia.prime.reverseSync.setupCommands.enable | — | — |
| `search-option-hardware-nvidia-prime-sync-enable-a554fc2e` | hardware.nvidia.prime.sync.enable | Declarative example for NixOS option hardware.nvidia.prime.sync.enable | — | — |
| `search-option-hardware-nvidia-videoacceleration-fb8548d2` | hardware.nvidia.videoAcceleration | Declarative example for NixOS option hardware.nvidia.videoAcceleration | — | — |
| `search-option-hardware-openrazer-enable-6f347256` | hardware.openrazer.enable | Declarative example for NixOS option hardware.openrazer.enable | — | — |
| `search-option-hardware-raid-hpsmartarray-enable-f6ec743a` | hardware.raid.HPSmartArray.enable | Declarative example for NixOS option hardware.raid.HPSmartArray.enable | — | — |
| `search-option-hardware-rasdaemon-enable-62eefc48` | hardware.rasdaemon.enable | Declarative example for NixOS option hardware.rasdaemon.enable | — | — |
| `search-option-hardware-rasdaemon-testing-ba909147` | hardware.rasdaemon.testing | Declarative example for NixOS option hardware.rasdaemon.testing | — | — |
| `search-option-hardware-saleae-logic-enable-15a85323` | hardware.saleae-logic.enable | Declarative example for NixOS option hardware.saleae-logic.enable | — | — |
| `search-option-hardware-sane-brscan4-enable-7af3c106` | hardware.sane.brscan4.enable | Declarative example for NixOS option hardware.sane.brscan4.enable | — | — |
| `search-option-hardware-sane-brscan5-enable-1d9fc49e` | hardware.sane.brscan5.enable | Declarative example for NixOS option hardware.sane.brscan5.enable | — | — |
| `search-option-hardware-sane-drivers-scansnap-enable-6561802e` | hardware.sane.drivers.scanSnap.enable | Declarative example for NixOS option hardware.sane.drivers.scanSnap.enable | — | — |
| `search-option-hardware-sane-dsseries-enable-54327ffe` | hardware.sane.dsseries.enable | Declarative example for NixOS option hardware.sane.dsseries.enable | — | — |
| `search-option-hardware-sane-netconf-0a1b1607` | hardware.sane.netConf | Declarative example for NixOS option hardware.sane.netConf | — | — |
| `search-option-hardware-sata-timeout-deciseconds-508c11e4` | hardware.sata.timeout.deciSeconds | Declarative example for NixOS option hardware.sata.timeout.deciSeconds | — | — |
| `search-option-hardware-sata-timeout-enable-18693440` | hardware.sata.timeout.enable | Declarative example for NixOS option hardware.sata.timeout.enable | — | — |
| `search-option-hardware-spacenavd-enable-c7fd8f6f` | hardware.spacenavd.enable | Declarative example for NixOS option hardware.spacenavd.enable | — | — |
| `search-option-hardware-system76-enableall-e6c72827` | hardware.system76.enableAll | Declarative example for NixOS option hardware.system76.enableAll | — | — |
| `search-option-hardware-system76-firmware-daemon-enable-e4b9de70` | hardware.system76.firmware-daemon.enable | Declarative example for NixOS option hardware.system76.firmware-daemon.enable | — | — |
| `search-option-hardware-system76-kernel-modules-enable-d471426d` | hardware.system76.kernel-modules.enable | Declarative example for NixOS option hardware.system76.kernel-modules.enable | — | — |
| `search-option-hardware-system76-power-daemon-enable-8d9fc3f7` | hardware.system76.power-daemon.enable | Declarative example for NixOS option hardware.system76.power-daemon.enable | — | — |
| `search-option-hardware-tenstorrent-enable-d77ada57` | hardware.tenstorrent.enable | Declarative example for NixOS option hardware.tenstorrent.enable | — | — |
| `search-option-hardware-trackpoint-draghys-f00b220f` | hardware.trackpoint.draghys | Declarative example for NixOS option hardware.trackpoint.draghys | — | — |
| `search-option-hardware-trackpoint-drift-time-b9ca6be8` | hardware.trackpoint.drift_time | Declarative example for NixOS option hardware.trackpoint.drift_time | — | — |
| `search-option-hardware-trackpoint-ext-dev-fbf0d859` | hardware.trackpoint.ext_dev | Declarative example for NixOS option hardware.trackpoint.ext_dev | — | — |
| `search-option-hardware-trackpoint-inertia-407f0467` | hardware.trackpoint.inertia | Declarative example for NixOS option hardware.trackpoint.inertia | — | — |
| `search-option-hardware-trackpoint-jenks-2998d078` | hardware.trackpoint.jenks | Declarative example for NixOS option hardware.trackpoint.jenks | — | — |
| `search-option-hardware-trackpoint-mindrag-b309dfef` | hardware.trackpoint.mindrag | Declarative example for NixOS option hardware.trackpoint.mindrag | — | — |
| `search-option-hardware-trackpoint-press-to-select-9aa43382` | hardware.trackpoint.press_to_select | Declarative example for NixOS option hardware.trackpoint.press_to_select | — | — |
| `search-option-hardware-trackpoint-reach-bffbe30d` | hardware.trackpoint.reach | Declarative example for NixOS option hardware.trackpoint.reach | — | — |
| `search-option-hardware-trackpoint-sensitivity-8e0bb84d` | hardware.trackpoint.sensitivity | Declarative example for NixOS option hardware.trackpoint.sensitivity | — | — |
| `search-option-hardware-trackpoint-skipback-9622d089` | hardware.trackpoint.skipback | Declarative example for NixOS option hardware.trackpoint.skipback | — | — |
| `search-option-hardware-trackpoint-speed-db72415a` | hardware.trackpoint.speed | Declarative example for NixOS option hardware.trackpoint.speed | — | — |
| `search-option-hardware-trackpoint-thresh-667c4c46` | hardware.trackpoint.thresh | Declarative example for NixOS option hardware.trackpoint.thresh | — | — |
| `search-option-hardware-trackpoint-upthresh-ee21f5cb` | hardware.trackpoint.upthresh | Declarative example for NixOS option hardware.trackpoint.upthresh | — | — |
| `search-option-hardware-trackpoint-ztime-ff9a2936` | hardware.trackpoint.ztime | Declarative example for NixOS option hardware.trackpoint.ztime | — | — |
| `search-option-hardware-tuxedo-drivers-enable-401c2949` | hardware.tuxedo-drivers.enable | Declarative example for NixOS option hardware.tuxedo-drivers.enable | — | — |
| `search-option-hardware-tuxedo-rs-enable-18f6ba21` | hardware.tuxedo-rs.enable | Declarative example for NixOS option hardware.tuxedo-rs.enable | — | — |
| `search-option-hardware-tuxedo-rs-tailor-gui-enable-1dbb783e` | hardware.tuxedo-rs.tailor-gui.enable | Declarative example for NixOS option hardware.tuxedo-rs.tailor-gui.enable | — | — |
| `search-option-hardware-ubertooth-enable-e0ad58cd` | hardware.ubertooth.enable | Declarative example for NixOS option hardware.ubertooth.enable | — | — |
| `search-option-hardware-ubertooth-group-2361f5b7` | hardware.ubertooth.group | Declarative example for NixOS option hardware.ubertooth.group | — | — |
| `search-option-hardware-uinput-enable-451cfa2a` | hardware.uinput.enable | Declarative example for NixOS option hardware.uinput.enable | — | — |
| `search-option-hardware-uni-sync-enable-7954a084` | hardware.uni-sync.enable | Declarative example for NixOS option hardware.uni-sync.enable | — | — |
| `search-option-hardware-wirelessregulatorydatabase-c18c31f0` | hardware.wirelessRegulatoryDatabase | Declarative example for NixOS option hardware.wirelessRegulatoryDatabase | — | — |
| `search-option-hardware-wooting-enable-1c7b144f` | hardware.wooting.enable | Declarative example for NixOS option hardware.wooting.enable | — | — |
| `search-option-hardware-xone-enable-a6eb1ee7` | hardware.xone.enable | Declarative example for NixOS option hardware.xone.enable | — | — |
| `search-option-hardware-xpad-noone-enable-5bdfbdbc` | hardware.xpad-noone.enable | Declarative example for NixOS option hardware.xpad-noone.enable | — | — |
| `search-option-hardware-xpadneo-enable-dc9c4f3b` | hardware.xpadneo.enable | Declarative example for NixOS option hardware.xpadneo.enable | — | — |
| `search-option-home-enabledebuginfo-56e08008` | home.enableDebugInfo | Declarative example for NixOS option home.enableDebugInfo | — | — |
| `search-option-home-keyboard-model-1cabf926` | home.keyboard.model | Declarative example for NixOS option home.keyboard.model | — | — |
| `search-option-home-keyboard-variant-dde2954d` | home.keyboard.variant | Declarative example for NixOS option home.keyboard.variant | — | — |
| `search-option-home-pointercursor-doticons-enable-213f2bcb` | home.pointerCursor.dotIcons.enable | Declarative example for NixOS option home.pointerCursor.dotIcons.enable | — | — |
| `search-option-home-pointercursor-enable-3f227d15` | home.pointerCursor.enable | Declarative example for NixOS option home.pointerCursor.enable | — | — |
| `search-option-home-pointercursor-gtk-enable-0d10d872` | home.pointerCursor.gtk.enable | Declarative example for NixOS option home.pointerCursor.gtk.enable | — | — |
| `search-option-home-pointercursor-gtk-size-b81a2750` | home.pointerCursor.gtk.size | Declarative example for NixOS option home.pointerCursor.gtk.size | — | — |
| `search-option-home-pointercursor-hyprcursor-enable-38863277` | home.pointerCursor.hyprcursor.enable | Declarative example for NixOS option home.pointerCursor.hyprcursor.enable | — | — |
| `search-option-home-pointercursor-hyprcursor-size-2f91ac92` | home.pointerCursor.hyprcursor.size | Declarative example for NixOS option home.pointerCursor.hyprcursor.size | — | — |
| `search-option-home-pointercursor-name-874848b5` | home.pointerCursor.name | Declarative example for NixOS option home.pointerCursor.name | — | — |
| `search-option-home-pointercursor-size-32c680d0` | home.pointerCursor.size | Declarative example for NixOS option home.pointerCursor.size | — | — |
| `search-option-home-pointercursor-sway-enable-ae7f5b99` | home.pointerCursor.sway.enable | Declarative example for NixOS option home.pointerCursor.sway.enable | — | — |
| `search-option-home-pointercursor-sway-size-498613d0` | home.pointerCursor.sway.size | Declarative example for NixOS option home.pointerCursor.sway.size | — | — |
| `search-option-home-pointercursor-x11-defaultcursor-68c572c2` | home.pointerCursor.x11.defaultCursor | Declarative example for NixOS option home.pointerCursor.x11.defaultCursor | — | — |
| `search-option-home-pointercursor-x11-enable-17af78ca` | home.pointerCursor.x11.enable | Declarative example for NixOS option home.pointerCursor.x11.enable | — | — |
| `search-option-home-pointercursor-x11-size-139cf9cb` | home.pointerCursor.x11.size | Declarative example for NixOS option home.pointerCursor.x11.size | — | — |
| `search-option-home-preferxdgdirectories-a3f5b9d3` | home.preferXdgDirectories | Declarative example for NixOS option home.preferXdgDirectories | — | — |
| `search-option-home-shell-enablebashintegration-c37b31fa` | home.shell.enableBashIntegration | Declarative example for NixOS option home.shell.enableBashIntegration | — | — |
| `search-option-home-shell-enablefishintegration-f53a660b` | home.shell.enableFishIntegration | Declarative example for NixOS option home.shell.enableFishIntegration | — | — |
| `search-option-home-shell-enableionintegration-b3b7a41b` | home.shell.enableIonIntegration | Declarative example for NixOS option home.shell.enableIonIntegration | — | — |
| `search-option-home-shell-enablenushellintegration-f23e8d0d` | home.shell.enableNushellIntegration | Declarative example for NixOS option home.shell.enableNushellIntegration | — | — |
| `search-option-home-shell-enableshellintegration-60b77bd7` | home.shell.enableShellIntegration | Declarative example for NixOS option home.shell.enableShellIntegration | — | — |
| `search-option-home-shell-enablezshintegration-6df6e8dd` | home.shell.enableZshIntegration | Declarative example for NixOS option home.shell.enableZshIntegration | — | — |
| `search-option-home-uid-7cf7bc2a` | home.uid | Declarative example for NixOS option home.uid | — | — |
| `search-option-home-username-f0fdf0f6` | home.username | Declarative example for NixOS option home.username | — | — |
| `search-option-homebrew-caskargs-language-080fc66b` | homebrew.caskArgs.language | Declarative example for NixOS option homebrew.caskArgs.language | — | — |
| `search-option-homebrew-enable-ad94c2b2` | homebrew.enable | Declarative example for NixOS option homebrew.enable | — | — |
| `search-option-homebrew-enablebashintegration-eb6abab6` | homebrew.enableBashIntegration | Declarative example for NixOS option homebrew.enableBashIntegration | — | — |
| `search-option-homebrew-enablefishintegration-32b51ce8` | homebrew.enableFishIntegration | Declarative example for NixOS option homebrew.enableFishIntegration | — | — |
| `search-option-homebrew-enablezshintegration-0fa158db` | homebrew.enableZshIntegration | Declarative example for NixOS option homebrew.enableZshIntegration | — | — |
| `search-option-homebrew-onactivation-cleanup-3377034e` | homebrew.onActivation.cleanup | Declarative example for NixOS option homebrew.onActivation.cleanup | — | — |
| `search-option-i18n-defaultcharset-df5acad5` | i18n.defaultCharset | Declarative example for NixOS option i18n.defaultCharset | — | — |
| `search-option-i18n-defaultlocale-5bc48707` | i18n.defaultLocale | Declarative example for NixOS option i18n.defaultLocale | — | — |
| `search-option-i18n-imperativelocale-afae32b3` | i18n.imperativeLocale | Declarative example for NixOS option i18n.imperativeLocale | — | — |
| `search-option-i18n-inputmethod-enable-2899e685` | i18n.inputMethod.enable | Declarative example for NixOS option i18n.inputMethod.enable | — | — |
| `search-option-i18n-inputmethod-enabled-be94fe5a` | i18n.inputMethod.enabled | Declarative example for NixOS option i18n.inputMethod.enabled | — | — |
| `search-option-i18n-inputmethod-enablegtk2-cdb884c4` | i18n.inputMethod.enableGtk2 | Declarative example for NixOS option i18n.inputMethod.enableGtk2 | — | — |
| `search-option-i18n-inputmethod-enablegtk3-4b23c537` | i18n.inputMethod.enableGtk3 | Declarative example for NixOS option i18n.inputMethod.enableGtk3 | — | — |
| `search-option-i18n-inputmethod-fcitx5-themes-5e793391` | i18n.inputMethod.fcitx5.themes | Declarative example for NixOS option i18n.inputMethod.fcitx5.themes | — | — |
| `search-option-i18n-inputmethod-ibus-panel-f79f739a` | i18n.inputMethod.ibus.panel | Declarative example for NixOS option i18n.inputMethod.ibus.panel | — | — |
| `search-option-i18n-inputmethod-kime-iconcolor-c0331ba6` | i18n.inputMethod.kime.iconColor | Declarative example for NixOS option i18n.inputMethod.kime.iconColor | — | — |
| `search-option-i18n-inputmethod-type-b560d5c4` | i18n.inputMethod.type | Declarative example for NixOS option i18n.inputMethod.type | — | — |
| `search-option-i18n-inputmethod-uim-toolbar-2a8147e7` | i18n.inputMethod.uim.toolbar | Declarative example for NixOS option i18n.inputMethod.uim.toolbar | — | — |
| `search-option-manual-json-enable-f409343d` | manual.json.enable | Declarative example for NixOS option manual.json.enable | — | — |
| `search-option-manual-manpages-enable-dd3fa0a1` | manual.manpages.enable | Declarative example for NixOS option manual.manpages.enable | — | — |
| `search-option-networking-applicationfirewall-allowsigned-18202cdd` | networking.applicationFirewall.allowSigned | Declarative example for NixOS option networking.applicationFirewall.allowSigned | — | — |
| `search-option-networking-applicationfirewall-allowsignedapp-5b33e4c3` | networking.applicationFirewall.allowSignedApp | Declarative example for NixOS option networking.applicationFirewall.allowSignedApp | — | — |
| `search-option-networking-applicationfirewall-blockallincoming-a023e744` | networking.applicationFirewall.blockAllIncoming | Declarative example for NixOS option networking.applicationFirewall.blockAllIncoming | — | — |
| `search-option-networking-applicationfirewall-enable-ba9fc877` | networking.applicationFirewall.enable | Declarative example for NixOS option networking.applicationFirewall.enable | — | — |
| `search-option-networking-applicationfirewall-enablestealthmode-750f5276` | networking.applicationFirewall.enableStealthMode | Declarative example for NixOS option networking.applicationFirewall.enableStealthMode | — | — |
| `search-option-networking-computername-4ecbb0dc` | networking.computerName | Declarative example for NixOS option networking.computerName | — | — |
| `search-option-networking-defaultgateway-interface-278421dc` | networking.defaultGateway.interface | Declarative example for NixOS option networking.defaultGateway.interface | — | — |
| `search-option-networking-defaultgateway-metric-93b94907` | networking.defaultGateway.metric | Declarative example for NixOS option networking.defaultGateway.metric | — | — |
| `search-option-networking-defaultgateway6-interface-0c23a925` | networking.defaultGateway6.interface | Declarative example for NixOS option networking.defaultGateway6.interface | — | — |
| `search-option-networking-defaultgateway6-metric-f674cd55` | networking.defaultGateway6.metric | Declarative example for NixOS option networking.defaultGateway6.metric | — | — |
| `search-option-networking-defaultgatewaywindowsize-26bcf0da` | networking.defaultGatewayWindowSize | Declarative example for NixOS option networking.defaultGatewayWindowSize | — | — |
| `search-option-networking-dhcpclientid-36340c18` | networking.dhcpClientId | Declarative example for NixOS option networking.dhcpClientId | — | — |
| `search-option-networking-domain-503eed3c` | networking.domain | Declarative example for NixOS option networking.domain | — | — |
| `search-option-networking-extrahosts-a1a74148` | networking.extraHosts | Declarative example for NixOS option networking.extraHosts | — | — |
| `search-option-networking-firewall-checkreversepath-5ca9b54c` | networking.firewall.checkReversePath | Declarative example for NixOS option networking.firewall.checkReversePath | — | — |
| `search-option-networking-firewall-extracommands-8a909ff5` | networking.firewall.extraCommands | Declarative example for NixOS option networking.firewall.extraCommands | — | — |
| `search-option-networking-firewall-extraforwardrules-bc763835` | networking.firewall.extraForwardRules | Declarative example for NixOS option networking.firewall.extraForwardRules | — | — |
| `search-option-networking-firewall-extrainputrules-a049b60c` | networking.firewall.extraInputRules | Declarative example for NixOS option networking.firewall.extraInputRules | — | — |
| `search-option-networking-firewall-extrareversepathfilterrules-864da354` | networking.firewall.extraReversePathFilterRules | Declarative example for NixOS option networking.firewall.extraReversePathFilterRules | — | — |
| `search-option-networking-firewall-extrastopcommands-32e22505` | networking.firewall.extraStopCommands | Declarative example for NixOS option networking.firewall.extraStopCommands | — | — |
| `search-option-networking-firewall-pinglimit-7ff9a3a8` | networking.firewall.pingLimit | Declarative example for NixOS option networking.firewall.pingLimit | — | — |
| `search-option-networking-hostid-f238756b` | networking.hostId | Declarative example for NixOS option networking.hostId | — | — |
| `search-option-networking-ifstate-enable-c48a3c9f` | networking.ifstate.enable | Declarative example for NixOS option networking.ifstate.enable | — | — |
| `search-option-networking-iproute2-enable-0f70940d` | networking.iproute2.enable | Declarative example for NixOS option networking.iproute2.enable | — | — |
| `search-option-networking-localhostname-27f95e36` | networking.localHostName | Declarative example for NixOS option networking.localHostName | — | — |
| `search-option-networking-nat-dmzhost-8cab551d` | networking.nat.dmzHost | Declarative example for NixOS option networking.nat.dmzHost | — | — |
| `search-option-networking-nat-externalinterface-28707385` | networking.nat.externalInterface | Declarative example for NixOS option networking.nat.externalInterface | — | — |
| `search-option-networking-nat-externalip-07d48773` | networking.nat.externalIP | Declarative example for NixOS option networking.nat.externalIP | — | — |
| `search-option-networking-nat-externalipv6-d60a0e9e` | networking.nat.externalIPv6 | Declarative example for NixOS option networking.nat.externalIPv6 | — | — |
| `search-option-networking-nat-extracommands-8ddf4df9` | networking.nat.extraCommands | Declarative example for NixOS option networking.nat.extraCommands | — | — |
| `search-option-networking-nat-extrastopcommands-7294babd` | networking.nat.extraStopCommands | Declarative example for NixOS option networking.nat.extraStopCommands | — | — |
| `search-option-networking-networkmanager-ethernet-macaddress-fe6ffaa3` | networking.networkmanager.ethernet.macAddress | Declarative example for NixOS option networking.networkmanager.ethernet.macAddress | — | — |
| `search-option-networking-networkmanager-wifi-macaddress-03b85754` | networking.networkmanager.wifi.macAddress | Declarative example for NixOS option networking.networkmanager.wifi.macAddress | — | — |
| `search-option-networking-nftables-flushruleset-7e38cd26` | networking.nftables.flushRuleset | Declarative example for NixOS option networking.nftables.flushRuleset | — | — |
| `search-option-networking-proxy-allproxy-61f725b7` | networking.proxy.allProxy | Declarative example for NixOS option networking.proxy.allProxy | — | — |
| `search-option-networking-proxy-default-54e5ff16` | networking.proxy.default | Declarative example for NixOS option networking.proxy.default | — | — |
| `search-option-networking-proxy-ftpproxy-aa458f27` | networking.proxy.ftpProxy | Declarative example for NixOS option networking.proxy.ftpProxy | — | — |
| `search-option-networking-proxy-httpproxy-e8069c17` | networking.proxy.httpProxy | Declarative example for NixOS option networking.proxy.httpProxy | — | — |
| `search-option-networking-proxy-httpsproxy-415a5c92` | networking.proxy.httpsProxy | Declarative example for NixOS option networking.proxy.httpsProxy | — | — |
| `search-option-networking-proxy-noproxy-4038a0f3` | networking.proxy.noProxy | Declarative example for NixOS option networking.proxy.noProxy | — | — |
| `search-option-networking-proxy-rsyncproxy-8d0ffebd` | networking.proxy.rsyncProxy | Declarative example for NixOS option networking.proxy.rsyncProxy | — | — |
| `search-option-networking-resolvconf-extraconfig-d5dcbad7` | networking.resolvconf.extraConfig | Declarative example for NixOS option networking.resolvconf.extraConfig | — | — |
| `search-option-networking-rxe-enable-b619a843` | networking.rxe.enable | Declarative example for NixOS option networking.rxe.enable | — | — |
| `search-option-networking-stevenblack-enable-287a5267` | networking.stevenblack.enable | Declarative example for NixOS option networking.stevenblack.enable | — | — |
| `search-option-networking-ucarp-enable-319e27e5` | networking.ucarp.enable | Declarative example for NixOS option networking.ucarp.enable | — | — |
| `search-option-networking-ucarp-interface-a96de7ac` | networking.ucarp.interface | Declarative example for NixOS option networking.ucarp.interface | — | — |
| `search-option-networking-ucarp-passwordfile-1afafc3d` | networking.ucarp.passwordFile | Declarative example for NixOS option networking.ucarp.passwordFile | — | — |
| `search-option-networking-ucarp-vhid-4791030e` | networking.ucarp.vhId | Declarative example for NixOS option networking.ucarp.vhId | — | — |
| `search-option-networking-wireguard-enable-f1b44984` | networking.wireguard.enable | Declarative example for NixOS option networking.wireguard.enable | — | — |
| `search-option-networking-wireless-allowauxiliaryimperativenetworks-23c4fcdd` | networking.wireless.allowAuxiliaryImperativeNetworks | Declarative example for NixOS option networking.wireless.allowAuxiliaryImperativeNetworks | — | — |
| `search-option-networking-wireless-autodetectinterfaces-2e8d2a64` | networking.wireless.autoDetectInterfaces | Declarative example for NixOS option networking.wireless.autoDetectInterfaces | — | — |
| `search-option-networking-wireless-enable-99538b3c` | networking.wireless.enable | Declarative example for NixOS option networking.wireless.enable | — | — |
| `search-option-networking-wireless-iwd-enable-5a3d138a` | networking.wireless.iwd.enable | Declarative example for NixOS option networking.wireless.iwd.enable | — | — |
| `search-option-networking-wireless-secretsfile-8fa279a2` | networking.wireless.secretsFile | Declarative example for NixOS option networking.wireless.secretsFile | — | — |
| `search-option-nix-daemoncpuschedpolicy-f3eafe51` | nix.daemonCPUSchedPolicy | Declarative example for NixOS option nix.daemonCPUSchedPolicy | — | — |
| `search-option-nix-daemonioschedclass-b4edbed5` | nix.daemonIOSchedClass | Declarative example for NixOS option nix.daemonIOSchedClass | — | — |
| `search-option-nix-daemonioschedpriority-f2b869e6` | nix.daemonIOSchedPriority | Declarative example for NixOS option nix.daemonIOSchedPriority | — | — |
| `search-option-nix-firewall-allowloopback-53fb3294` | nix.firewall.allowLoopback | Declarative example for NixOS option nix.firewall.allowLoopback | — | — |
| `search-option-nix-firewall-allownontcpudp-080ea8bf` | nix.firewall.allowNonTCPUDP | Declarative example for NixOS option nix.firewall.allowNonTCPUDP | — | — |
| `search-option-nix-firewall-allowprivatenetworks-31bbf4aa` | nix.firewall.allowPrivateNetworks | Declarative example for NixOS option nix.firewall.allowPrivateNetworks | — | — |
| `search-option-nix-firewall-enable-21083bb2` | nix.firewall.enable | Declarative example for NixOS option nix.firewall.enable | — | — |
| `search-option-nix-gc-dates-61ff7376` | nix.gc.dates | Declarative example for NixOS option nix.gc.dates | — | — |
| `search-option-nix-gc-options-fb6ab5a4` | nix.gc.options | Declarative example for NixOS option nix.gc.options | — | — |
| `search-option-nix-gc-persistent-5ca3d8a7` | nix.gc.persistent | Declarative example for NixOS option nix.gc.persistent | — | — |
| `search-option-nix-gc-randomizeddelaysec-c00dad2a` | nix.gc.randomizedDelaySec | Declarative example for NixOS option nix.gc.randomizedDelaySec | — | — |
| `search-option-nix-keepoldnixpath-a2d80003` | nix.keepOldNixPath | Declarative example for NixOS option nix.keepOldNixPath | — | — |
| `search-option-nix-linux-builder-enable-96e42451` | nix.linux-builder.enable | Declarative example for NixOS option nix.linux-builder.enable | — | — |
| `search-option-nix-linux-builder-ephemeral-71bb30f1` | nix.linux-builder.ephemeral | Declarative example for NixOS option nix.linux-builder.ephemeral | — | — |
| `search-option-nix-linux-builder-maxjobs-bfe58e75` | nix.linux-builder.maxJobs | Declarative example for NixOS option nix.linux-builder.maxJobs | — | — |
| `search-option-nix-linux-builder-protocol-e87a7658` | nix.linux-builder.protocol | Declarative example for NixOS option nix.linux-builder.protocol | — | — |
| `search-option-nix-optimise-persistent-6fa488ad` | nix.optimise.persistent | Declarative example for NixOS option nix.optimise.persistent | — | — |
| `search-option-nix-optimise-randomizeddelaysec-00603d7a` | nix.optimise.randomizedDelaySec | Declarative example for NixOS option nix.optimise.randomizedDelaySec | — | — |
| `search-option-nix-settings-auto-optimise-store-2e84ca57` | nix.settings.auto-optimise-store | Declarative example for NixOS option nix.settings.auto-optimise-store | — | — |
| `search-option-nix-settings-cores-5d3e51ac` | nix.settings.cores | Declarative example for NixOS option nix.settings.cores | — | — |
| `search-option-nix-settings-max-jobs-9a2d8e4f` | nix.settings.max-jobs | Declarative example for NixOS option nix.settings.max-jobs | — | — |
| `search-option-nixops-enabledeprecatedautoluks-948693f3` | nixops.enableDeprecatedAutoLuks | Declarative example for NixOS option nixops.enableDeprecatedAutoLuks | — | — |
| `search-option-nixpkgs-system-111a107c` | nixpkgs.system | Declarative example for NixOS option nixpkgs.system | — | — |
| `search-option-power-sleep-computer-05f1f0fa` | power.sleep.computer | Declarative example for NixOS option power.sleep.computer | — | — |
| `search-option-power-sleep-display-849d7e7a` | power.sleep.display | Declarative example for NixOS option power.sleep.display | — | — |
| `search-option-power-sleep-harddisk-a69d609c` | power.sleep.harddisk | Declarative example for NixOS option power.sleep.harddisk | — | — |
| `search-option-power-ups-enable-13281658` | power.ups.enable | Declarative example for NixOS option power.ups.enable | — | — |
| `search-option-powermanagement-bootcommands-ae8f66de` | powerManagement.bootCommands | Declarative example for NixOS option powerManagement.bootCommands | — | — |
| `search-option-powermanagement-cpufreq-max-3764d447` | powerManagement.cpufreq.max | Declarative example for NixOS option powerManagement.cpufreq.max | — | — |
| `search-option-powermanagement-cpufreq-min-f8f72498` | powerManagement.cpufreq.min | Declarative example for NixOS option powerManagement.cpufreq.min | — | — |
| `search-option-powermanagement-cpufreqgovernor-011e62d6` | powerManagement.cpuFreqGovernor | Declarative example for NixOS option powerManagement.cpuFreqGovernor | — | — |
| `search-option-powermanagement-powerdowncommands-8edf389e` | powerManagement.powerDownCommands | Declarative example for NixOS option powerManagement.powerDownCommands | — | — |
| `search-option-powermanagement-powertop-enable-bd2430c5` | powerManagement.powertop.enable | Declarative example for NixOS option powerManagement.powertop.enable | — | — |
| `search-option-powermanagement-powerupcommands-8c098e93` | powerManagement.powerUpCommands | Declarative example for NixOS option powerManagement.powerUpCommands | — | — |
| `search-option-powermanagement-resumecommands-3d594ad9` | powerManagement.resumeCommands | Declarative example for NixOS option powerManagement.resumeCommands | — | — |
| `search-option-programs-1password-enable-184d9ebc` | programs._1password.enable | Declarative example for NixOS option programs._1password.enable | — | — |
| `search-option-programs-1password-gui-enable-dfadd597` | programs._1password-gui.enable | Declarative example for NixOS option programs._1password-gui.enable | — | — |
| `search-option-programs-abaddon-enable-c9b34d65` | programs.abaddon.enable | Declarative example for NixOS option programs.abaddon.enable | — | — |
| `search-option-programs-abook-enable-e6390e41` | programs.abook.enable | Declarative example for NixOS option programs.abook.enable | — | — |
| `search-option-programs-acd-cli-enable-16cf0c8c` | programs.acd-cli.enable | Declarative example for NixOS option programs.acd-cli.enable | — | — |
| `search-option-programs-aerc-enable-15c34a4c` | programs.aerc.enable | Declarative example for NixOS option programs.aerc.enable | — | — |
| `search-option-programs-aerospace-enable-ff8fa842` | programs.aerospace.enable | Declarative example for NixOS option programs.aerospace.enable | — | — |
| `search-option-programs-afew-enable-46783ca9` | programs.afew.enable | Declarative example for NixOS option programs.afew.enable | — | — |
| `search-option-programs-ahoviewer-enable-8c0d54dd` | programs.ahoviewer.enable | Declarative example for NixOS option programs.ahoviewer.enable | — | — |
| `search-option-programs-aiac-enable-2beb795c` | programs.aiac.enable | Declarative example for NixOS option programs.aiac.enable | — | — |
| `search-option-programs-aichat-enable-429e7dae` | programs.aichat.enable | Declarative example for NixOS option programs.aichat.enable | — | — |
| `search-option-programs-aider-chat-enable-95fa04b2` | programs.aider-chat.enable | Declarative example for NixOS option programs.aider-chat.enable | — | — |
| `search-option-programs-airlift-enable-3342b397` | programs.airlift.enable | Declarative example for NixOS option programs.airlift.enable | — | — |
| `search-option-programs-alacritty-enable-35e77ae8` | programs.alacritty.enable | Declarative example for NixOS option programs.alacritty.enable | — | — |
| `search-option-programs-alacritty-theme-ed3aa6ec` | programs.alacritty.theme | Declarative example for NixOS option programs.alacritty.theme | — | — |
| `search-option-programs-algia-enable-40b59e06` | programs.algia.enable | Declarative example for NixOS option programs.algia.enable | — | — |
| `search-option-programs-aliae-configlocation-9fd67f8f` | programs.aliae.configLocation | Declarative example for NixOS option programs.aliae.configLocation | — | — |
| `search-option-programs-aliae-enable-d2fe20c8` | programs.aliae.enable | Declarative example for NixOS option programs.aliae.enable | — | — |
| `search-option-programs-aliae-enablebashintegration-f54bd535` | programs.aliae.enableBashIntegration | Declarative example for NixOS option programs.aliae.enableBashIntegration | — | — |
| `search-option-programs-aliae-enablefishintegration-d7e27cbb` | programs.aliae.enableFishIntegration | Declarative example for NixOS option programs.aliae.enableFishIntegration | — | — |
| `search-option-programs-aliae-enablenushellintegration-f64c8616` | programs.aliae.enableNushellIntegration | Declarative example for NixOS option programs.aliae.enableNushellIntegration | — | — |
| `search-option-programs-aliae-enablezshintegration-60cc00a3` | programs.aliae.enableZshIntegration | Declarative example for NixOS option programs.aliae.enableZshIntegration | — | — |
| `search-option-programs-alistral-enable-304c5283` | programs.alistral.enable | Declarative example for NixOS option programs.alistral.enable | — | — |
| `search-option-programs-alot-enable-67533fdd` | programs.alot.enable | Declarative example for NixOS option programs.alot.enable | — | — |
| `search-option-programs-alvr-enable-b0b1cf3f` | programs.alvr.enable | Declarative example for NixOS option programs.alvr.enable | — | — |
| `search-option-programs-am2rlauncher-enable-d51db970` | programs.am2rlauncher.enable | Declarative example for NixOS option programs.am2rlauncher.enable | — | — |
| `search-option-programs-amber-enable-45d613d7` | programs.amber.enable | Declarative example for NixOS option programs.amber.enable | — | — |
| `search-option-programs-amfora-enable-b9538b54` | programs.amfora.enable | Declarative example for NixOS option programs.amfora.enable | — | — |
| `search-option-programs-amnezia-vpn-enable-d2a23dc8` | programs.amnezia-vpn.enable | Declarative example for NixOS option programs.amnezia-vpn.enable | — | — |
| `search-option-programs-amoco-enable-57e18e41` | programs.amoco.enable | Declarative example for NixOS option programs.amoco.enable | — | — |
| `search-option-programs-amp-enable-0c2f67f4` | programs.amp.enable | Declarative example for NixOS option programs.amp.enable | — | — |
| `search-option-programs-andcli-enable-baadee9d` | programs.andcli.enable | Declarative example for NixOS option programs.andcli.enable | — | — |
| `search-option-programs-animdl-enable-b30553e6` | programs.animdl.enable | Declarative example for NixOS option programs.animdl.enable | — | — |
| `search-option-programs-anime-downloader-enable-7175bdfb` | programs.anime-downloader.enable | Declarative example for NixOS option programs.anime-downloader.enable | — | — |
| `search-option-programs-anki-enable-1839b8b9` | programs.anki.enable | Declarative example for NixOS option programs.anki.enable | — | — |
| `search-option-programs-anki-hidebottombar-500c027d` | programs.anki.hideBottomBar | Declarative example for NixOS option programs.anki.hideBottomBar | — | — |
| `search-option-programs-anki-hidebottombarmode-34a8e617` | programs.anki.hideBottomBarMode | Declarative example for NixOS option programs.anki.hideBottomBarMode | — | — |
| `search-option-programs-anki-hidetopbar-5cf81b9f` | programs.anki.hideTopBar | Declarative example for NixOS option programs.anki.hideTopBar | — | — |
| `search-option-programs-anki-hidetopbarmode-5d18bdcc` | programs.anki.hideTopBarMode | Declarative example for NixOS option programs.anki.hideTopBarMode | — | — |
| `search-option-programs-anki-language-e9b5b89d` | programs.anki.language | Declarative example for NixOS option programs.anki.language | — | — |
| `search-option-programs-anki-minimalistmode-e050c86c` | programs.anki.minimalistMode | Declarative example for NixOS option programs.anki.minimalistMode | — | — |
| `search-option-programs-anki-reducemotion-7a87ae00` | programs.anki.reduceMotion | Declarative example for NixOS option programs.anki.reduceMotion | — | — |
| `search-option-programs-anki-spacebarratescard-3bf2ae56` | programs.anki.spacebarRatesCard | Declarative example for NixOS option programs.anki.spacebarRatesCard | — | — |
| `search-option-programs-anki-style-8246448c` | programs.anki.style | Declarative example for NixOS option programs.anki.style | — | — |
| `search-option-programs-anki-theme-a1ed411b` | programs.anki.theme | Declarative example for NixOS option programs.anki.theme | — | — |
| `search-option-programs-anki-uiscale-efdf381e` | programs.anki.uiScale | Declarative example for NixOS option programs.anki.uiScale | — | — |
| `search-option-programs-anki-videodriver-6c30224b` | programs.anki.videoDriver | Declarative example for NixOS option programs.anki.videoDriver | — | — |
| `search-option-programs-antigravity-cli-defaultmodel-5c3d23ec` | programs.antigravity-cli.defaultModel | Declarative example for NixOS option programs.antigravity-cli.defaultModel | — | — |
| `search-option-programs-antigravity-cli-enable-673b86f3` | programs.antigravity-cli.enable | Declarative example for NixOS option programs.antigravity-cli.enable | — | — |
| `search-option-programs-antigravity-enable-9a21c138` | programs.antigravity.enable | Declarative example for NixOS option programs.antigravity.enable | — | — |
| `search-option-programs-antigravity-mutableextensionsdir-498f0313` | programs.antigravity.mutableExtensionsDir | Declarative example for NixOS option programs.antigravity.mutableExtensionsDir | — | — |
| `search-option-programs-anup-enable-ccd6a350` | programs.anup.enable | Declarative example for NixOS option programs.anup.enable | — | — |
| `search-option-programs-anvil-editor-enable-1221bf99` | programs.anvil-editor.enable | Declarative example for NixOS option programs.anvil-editor.enable | — | — |
| `search-option-programs-anyrun-enable-8b2151f6` | programs.anyrun.enable | Declarative example for NixOS option programs.anyrun.enable | — | — |
| `search-option-programs-aperture-enable-df30f8df` | programs.aperture.enable | Declarative example for NixOS option programs.aperture.enable | — | — |
| `search-option-programs-aphorme-enable-49a41f37` | programs.aphorme.enable | Declarative example for NixOS option programs.aphorme.enable | — | — |
| `search-option-programs-appgate-sdp-enable-b8a61b08` | programs.appgate-sdp.enable | Declarative example for NixOS option programs.appgate-sdp.enable | — | — |
| `search-option-programs-appimage-binfmt-720b3dbf` | programs.appimage.binfmt | Declarative example for NixOS option programs.appimage.binfmt | — | — |
| `search-option-programs-appimage-enable-3b94cb2e` | programs.appimage.enable | Declarative example for NixOS option programs.appimage.enable | — | — |
| `search-option-programs-aria2-enable-55d5326f` | programs.aria2.enable | Declarative example for NixOS option programs.aria2.enable | — | — |
| `search-option-programs-aria2-systemd-enable-82597167` | programs.aria2.systemd.enable | Declarative example for NixOS option programs.aria2.systemd.enable | — | — |
| `search-option-programs-aria2p-enable-d5f7357a` | programs.aria2p.enable | Declarative example for NixOS option programs.aria2p.enable | — | — |
| `search-option-programs-arqbackup-enable-cee2bf2c` | programs.arqbackup.enable | Declarative example for NixOS option programs.arqbackup.enable | — | — |
| `search-option-programs-asciinema-enable-d470d23f` | programs.asciinema.enable | Declarative example for NixOS option programs.asciinema.enable | — | — |
| `search-option-programs-ashell-enable-9adbc1dc` | programs.ashell.enable | Declarative example for NixOS option programs.ashell.enable | — | — |
| `search-option-programs-ashell-systemd-enable-b5c550e4` | programs.ashell.systemd.enable | Declarative example for NixOS option programs.ashell.systemd.enable | — | — |
| `search-option-programs-ashell-systemd-target-f5eae744` | programs.ashell.systemd.target | Declarative example for NixOS option programs.ashell.systemd.target | — | — |
| `search-option-programs-astroid-enable-4ce7d6bb` | programs.astroid.enable | Declarative example for NixOS option programs.astroid.enable | — | — |
| `search-option-programs-astroid-externaleditor-fce71c4a` | programs.astroid.externalEditor | Declarative example for NixOS option programs.astroid.externalEditor | — | — |
| `search-option-programs-astroid-pollscript-0f9c9922` | programs.astroid.pollScript | Declarative example for NixOS option programs.astroid.pollScript | — | — |
| `search-option-programs-atool-enable-3be00bda` | programs.atool.enable | Declarative example for NixOS option programs.atool.enable | — | — |
| `search-option-programs-atop-enable-db24a8e6` | programs.atop.enable | Declarative example for NixOS option programs.atop.enable | — | — |
| `search-option-programs-atuin-daemon-enable-e7eb75bf` | programs.atuin.daemon.enable | Declarative example for NixOS option programs.atuin.daemon.enable | — | — |
| `search-option-programs-atuin-enable-9ffa9c9a` | programs.atuin.enable | Declarative example for NixOS option programs.atuin.enable | — | — |
| `search-option-programs-atuin-enablebashintegration-858606f4` | programs.atuin.enableBashIntegration | Declarative example for NixOS option programs.atuin.enableBashIntegration | — | — |
| `search-option-programs-atuin-enablefishintegration-f3069c48` | programs.atuin.enableFishIntegration | Declarative example for NixOS option programs.atuin.enableFishIntegration | — | — |
| `search-option-programs-atuin-enablenushellintegration-28cf7a5e` | programs.atuin.enableNushellIntegration | Declarative example for NixOS option programs.atuin.enableNushellIntegration | — | — |
| `search-option-programs-atuin-enablezshintegration-3479bfd3` | programs.atuin.enableZshIntegration | Declarative example for NixOS option programs.atuin.enableZshIntegration | — | — |
| `search-option-programs-ausweisapp-enable-3e712a96` | programs.ausweisapp.enable | Declarative example for NixOS option programs.ausweisapp.enable | — | — |
| `search-option-programs-autoenv-enable-528ee41c` | programs.autoenv.enable | Declarative example for NixOS option programs.autoenv.enable | — | — |
| `search-option-programs-autojump-enable-54e25a00` | programs.autojump.enable | Declarative example for NixOS option programs.autojump.enable | — | — |
| `search-option-programs-autojump-enablebashintegration-98ba8b31` | programs.autojump.enableBashIntegration | Declarative example for NixOS option programs.autojump.enableBashIntegration | — | — |
| `search-option-programs-autojump-enablefishintegration-84ce55f9` | programs.autojump.enableFishIntegration | Declarative example for NixOS option programs.autojump.enableFishIntegration | — | — |
| `search-option-programs-autojump-enablezshintegration-1f0d75b6` | programs.autojump.enableZshIntegration | Declarative example for NixOS option programs.autojump.enableZshIntegration | — | — |
| `search-option-programs-autorandr-enable-d6584140` | programs.autorandr.enable | Declarative example for NixOS option programs.autorandr.enable | — | — |
| `search-option-programs-awscli-enable-88c22f69` | programs.awscli.enable | Declarative example for NixOS option programs.awscli.enable | — | — |
| `search-option-programs-bacon-enable-ad11ca03` | programs.bacon.enable | Declarative example for NixOS option programs.bacon.enable | — | — |
| `search-option-programs-bash-blesh-enable-cb6055e1` | programs.bash.blesh.enable | Declarative example for NixOS option programs.bash.blesh.enable | — | — |
| `search-option-programs-bash-enablelscolors-17d8a5d7` | programs.bash.enableLsColors | Declarative example for NixOS option programs.bash.enableLsColors | — | — |
| `search-option-programs-bash-enablevteintegration-345c86e8` | programs.bash.enableVteIntegration | Declarative example for NixOS option programs.bash.enableVteIntegration | — | — |
| `search-option-programs-bash-my-aws-enable-30b09b56` | programs.bash-my-aws.enable | Declarative example for NixOS option programs.bash-my-aws.enable | — | — |
| `search-option-programs-bash-undistractme-enable-7464dcb5` | programs.bash.undistractMe.enable | Declarative example for NixOS option programs.bash.undistractMe.enable | — | — |
| `search-option-programs-bash-undistractme-playsound-9d96460e` | programs.bash.undistractMe.playSound | Declarative example for NixOS option programs.bash.undistractMe.playSound | — | — |
| `search-option-programs-bashmount-enable-5e5f33df` | programs.bashmount.enable | Declarative example for NixOS option programs.bashmount.enable | — | — |
| `search-option-programs-bat-enable-3c7b02c3` | programs.bat.enable | Declarative example for NixOS option programs.bat.enable | — | — |
| `search-option-programs-bazecor-enable-aad8c2be` | programs.bazecor.enable | Declarative example for NixOS option programs.bazecor.enable | — | — |
| `search-option-programs-bcc-enable-7259ce6c` | programs.bcc.enable | Declarative example for NixOS option programs.bcc.enable | — | — |
| `search-option-programs-beets-mpdintegration-enablestats-c1fec9cb` | programs.beets.mpdIntegration.enableStats | Declarative example for NixOS option programs.beets.mpdIntegration.enableStats | — | — |
| `search-option-programs-beets-mpdintegration-enableupdate-4ef69703` | programs.beets.mpdIntegration.enableUpdate | Declarative example for NixOS option programs.beets.mpdIntegration.enableUpdate | — | — |
| `search-option-programs-beets-mpdintegration-host-58b8fc04` | programs.beets.mpdIntegration.host | Declarative example for NixOS option programs.beets.mpdIntegration.host | — | — |
| `search-option-programs-beets-mpdintegration-port-2438666f` | programs.beets.mpdIntegration.port | Declarative example for NixOS option programs.beets.mpdIntegration.port | — | — |
| `search-option-programs-bemenu-enable-065ce8da` | programs.bemenu.enable | Declarative example for NixOS option programs.bemenu.enable | — | — |
| `search-option-programs-benchexec-enable-478f23e7` | programs.benchexec.enable | Declarative example for NixOS option programs.benchexec.enable | — | — |
| `search-option-programs-bluetuith-enable-d13fb6aa` | programs.bluetuith.enable | Declarative example for NixOS option programs.bluetuith.enable | — | — |
| `search-option-programs-borgmatic-enable-7189b43d` | programs.borgmatic.enable | Declarative example for NixOS option programs.borgmatic.enable | — | — |
| `search-option-programs-bottom-enable-d90c731b` | programs.bottom.enable | Declarative example for NixOS option programs.bottom.enable | — | — |
| `search-option-programs-boxxy-enable-e40c9522` | programs.boxxy.enable | Declarative example for NixOS option programs.boxxy.enable | — | — |
| `search-option-programs-broot-enable-48305dbb` | programs.broot.enable | Declarative example for NixOS option programs.broot.enable | — | — |
| `search-option-programs-broot-enablebashintegration-1e6a632d` | programs.broot.enableBashIntegration | Declarative example for NixOS option programs.broot.enableBashIntegration | — | — |
| `search-option-programs-broot-enablefishintegration-cd1c6a2b` | programs.broot.enableFishIntegration | Declarative example for NixOS option programs.broot.enableFishIntegration | — | — |
| `search-option-programs-broot-enablenushellintegration-337a7bb0` | programs.broot.enableNushellIntegration | Declarative example for NixOS option programs.broot.enableNushellIntegration | — | — |
| `search-option-programs-broot-enablezshintegration-51d35aaf` | programs.broot.enableZshIntegration | Declarative example for NixOS option programs.broot.enableZshIntegration | — | — |
| `search-option-programs-broot-settings-modal-111634cd` | programs.broot.settings.modal | Declarative example for NixOS option programs.broot.settings.modal | — | — |
| `search-option-programs-browserpass-enable-4961c984` | programs.browserpass.enable | Declarative example for NixOS option programs.browserpass.enable | — | — |
| `search-option-programs-btop-enable-14f157da` | programs.btop.enable | Declarative example for NixOS option programs.btop.enable | — | — |
| `search-option-programs-bun-enable-34a0b1a6` | programs.bun.enable | Declarative example for NixOS option programs.bun.enable | — | — |
| `search-option-programs-bun-enablegitintegration-606e155f` | programs.bun.enableGitIntegration | Declarative example for NixOS option programs.bun.enableGitIntegration | — | — |
| `search-option-programs-calibre-enable-8c5522ba` | programs.calibre.enable | Declarative example for NixOS option programs.calibre.enable | — | — |
| `search-option-programs-calls-enable-f48e328f` | programs.calls.enable | Declarative example for NixOS option programs.calls.enable | — | — |
| `search-option-programs-captive-browser-enable-1c37a310` | programs.captive-browser.enable | Declarative example for NixOS option programs.captive-browser.enable | — | — |
| `search-option-programs-carapace-enable-e2988518` | programs.carapace.enable | Declarative example for NixOS option programs.carapace.enable | — | — |
| `search-option-programs-carapace-enablebashintegration-96c10e9a` | programs.carapace.enableBashIntegration | Declarative example for NixOS option programs.carapace.enableBashIntegration | — | — |
| `search-option-programs-carapace-enablefishintegration-9ca49176` | programs.carapace.enableFishIntegration | Declarative example for NixOS option programs.carapace.enableFishIntegration | — | — |
| `search-option-programs-carapace-enablenushellintegration-b5933f02` | programs.carapace.enableNushellIntegration | Declarative example for NixOS option programs.carapace.enableNushellIntegration | — | — |
| `search-option-programs-carapace-enablezshintegration-f1448adc` | programs.carapace.enableZshIntegration | Declarative example for NixOS option programs.carapace.enableZshIntegration | — | — |
| `search-option-programs-cargo-enable-db9c3304` | programs.cargo.enable | Declarative example for NixOS option programs.cargo.enable | — | — |
| `search-option-programs-cava-enable-695e3c08` | programs.cava.enable | Declarative example for NixOS option programs.cava.enable | — | — |
| `search-option-programs-cavalier-enable-b5ea7e9c` | programs.cavalier.enable | Declarative example for NixOS option programs.cavalier.enable | — | — |
| `search-option-programs-ccache-enable-929a2711` | programs.ccache.enable | Declarative example for NixOS option programs.ccache.enable | — | — |
| `search-option-programs-cfs-zen-tweaks-enable-b57b55f8` | programs.cfs-zen-tweaks.enable | Declarative example for NixOS option programs.cfs-zen-tweaks.enable | — | — |
| `search-option-programs-chawan-enable-03febb5c` | programs.chawan.enable | Declarative example for NixOS option programs.chawan.enable | — | — |
| `search-option-programs-chromium-defaultsearchproviderenabled-7f712a60` | programs.chromium.defaultSearchProviderEnabled | Declarative example for NixOS option programs.chromium.defaultSearchProviderEnabled | — | — |
| `search-option-programs-chromium-defaultsearchprovidersearchurl-1937d29f` | programs.chromium.defaultSearchProviderSearchURL | Declarative example for NixOS option programs.chromium.defaultSearchProviderSearchURL | — | — |
| `search-option-programs-chromium-defaultsearchprovidersuggesturl-d31b3707` | programs.chromium.defaultSearchProviderSuggestURL | Declarative example for NixOS option programs.chromium.defaultSearchProviderSuggestURL | — | — |
| `search-option-programs-chromium-enable-c0a359e3` | programs.chromium.enable | Declarative example for NixOS option programs.chromium.enable | — | — |
| `search-option-programs-chromium-enableplasmabrowserintegration-95321941` | programs.chromium.enablePlasmaBrowserIntegration | Declarative example for NixOS option programs.chromium.enablePlasmaBrowserIntegration | — | — |
| `search-option-programs-chromium-homepagelocation-c8e09b81` | programs.chromium.homepageLocation | Declarative example for NixOS option programs.chromium.homepageLocation | — | — |
| `search-option-programs-chrysalis-enable-bcd40e45` | programs.chrysalis.enable | Declarative example for NixOS option programs.chrysalis.enable | — | — |
| `search-option-programs-clash-verge-autostart-7af4f516` | programs.clash-verge.autoStart | Declarative example for NixOS option programs.clash-verge.autoStart | — | — |
| `search-option-programs-clash-verge-enable-b50857da` | programs.clash-verge.enable | Declarative example for NixOS option programs.clash-verge.enable | — | — |
| `search-option-programs-clash-verge-group-da10200b` | programs.clash-verge.group | Declarative example for NixOS option programs.clash-verge.group | — | — |
| `search-option-programs-clash-verge-servicemode-a2d1d52a` | programs.clash-verge.serviceMode | Declarative example for NixOS option programs.clash-verge.serviceMode | — | — |
| `search-option-programs-clash-verge-tunmode-da80f298` | programs.clash-verge.tunMode | Declarative example for NixOS option programs.clash-verge.tunMode | — | — |
| `search-option-programs-claude-code-configdir-b932fa25` | programs.claude-code.configDir | Declarative example for NixOS option programs.claude-code.configDir | — | — |
| `search-option-programs-claude-code-enable-dc5a0688` | programs.claude-code.enable | Declarative example for NixOS option programs.claude-code.enable | — | — |
| `search-option-programs-clock-rs-enable-6e9f1aee` | programs.clock-rs.enable | Declarative example for NixOS option programs.clock-rs.enable | — | — |
| `search-option-programs-cmus-enable-a9e268c6` | programs.cmus.enable | Declarative example for NixOS option programs.cmus.enable | — | — |
| `search-option-programs-cmus-theme-81051f30` | programs.cmus.theme | Declarative example for NixOS option programs.cmus.theme | — | — |
| `search-option-programs-cnping-enable-81e27bfb` | programs.cnping.enable | Declarative example for NixOS option programs.cnping.enable | — | — |
| `search-option-programs-codex-enable-35ef5c57` | programs.codex.enable | Declarative example for NixOS option programs.codex.enable | — | — |
| `search-option-programs-comodoro-enable-cc8faac3` | programs.comodoro.enable | Declarative example for NixOS option programs.comodoro.enable | — | — |
| `search-option-programs-coolercontrol-enable-7057ad98` | programs.coolercontrol.enable | Declarative example for NixOS option programs.coolercontrol.enable | — | — |
| `search-option-programs-corectrl-enable-15e7c0e1` | programs.corectrl.enable | Declarative example for NixOS option programs.corectrl.enable | — | — |
| `search-option-programs-corefreq-enable-45a8572d` | programs.corefreq.enable | Declarative example for NixOS option programs.corefreq.enable | — | — |
| `search-option-programs-cpu-energy-meter-enable-6ee7c9cf` | programs.cpu-energy-meter.enable | Declarative example for NixOS option programs.cpu-energy-meter.enable | — | — |
| `search-option-programs-cudatext-enable-205a8a3c` | programs.cudatext.enable | Declarative example for NixOS option programs.cudatext.enable | — | — |
| `search-option-programs-cursor-enable-21d3b557` | programs.cursor.enable | Declarative example for NixOS option programs.cursor.enable | — | — |
| `search-option-programs-cursor-mutableextensionsdir-3a66f76d` | programs.cursor.mutableExtensionsDir | Declarative example for NixOS option programs.cursor.mutableExtensionsDir | — | — |
| `search-option-programs-darcs-enable-37c068f8` | programs.darcs.enable | Declarative example for NixOS option programs.darcs.enable | — | — |
| `search-option-programs-dbeaver-enable-9671d51f` | programs.dbeaver.enable | Declarative example for NixOS option programs.dbeaver.enable | — | — |
| `search-option-programs-dconf-enable-c08e06e3` | programs.dconf.enable | Declarative example for NixOS option programs.dconf.enable | — | — |
| `search-option-programs-delta-enable-b0394cad` | programs.delta.enable | Declarative example for NixOS option programs.delta.enable | — | — |
| `search-option-programs-desktoppr-enable-e20671c2` | programs.desktoppr.enable | Declarative example for NixOS option programs.desktoppr.enable | — | — |
| `search-option-programs-desktoppr-settings-color-e34950a4` | programs.desktoppr.settings.color | Declarative example for NixOS option programs.desktoppr.settings.color | — | — |
| `search-option-programs-desktoppr-settings-picture-8736323b` | programs.desktoppr.settings.picture | Declarative example for NixOS option programs.desktoppr.settings.picture | — | — |
| `search-option-programs-desktoppr-settings-scale-7a50831f` | programs.desktoppr.settings.scale | Declarative example for NixOS option programs.desktoppr.settings.scale | — | — |
| `search-option-programs-desktoppr-settings-setonlyonce-3138f4bf` | programs.desktoppr.settings.setOnlyOnce | Declarative example for NixOS option programs.desktoppr.settings.setOnlyOnce | — | — |
| `search-option-programs-desktoppr-settings-sha256-5d5babb6` | programs.desktoppr.settings.sha256 | Declarative example for NixOS option programs.desktoppr.settings.sha256 | — | — |
| `search-option-programs-diff-highlight-enable-57afa770` | programs.diff-highlight.enable | Declarative example for NixOS option programs.diff-highlight.enable | — | — |
| `search-option-programs-diff-so-fancy-enable-13807ee6` | programs.diff-so-fancy.enable | Declarative example for NixOS option programs.diff-so-fancy.enable | — | — |
| `search-option-programs-difftastic-enable-f63ee152` | programs.difftastic.enable | Declarative example for NixOS option programs.difftastic.enable | — | — |
| `search-option-programs-dircolors-enablebashintegration-b1f8cd98` | programs.dircolors.enableBashIntegration | Declarative example for NixOS option programs.dircolors.enableBashIntegration | — | — |
| `search-option-programs-dircolors-enablefishintegration-d0c69295` | programs.dircolors.enableFishIntegration | Declarative example for NixOS option programs.dircolors.enableFishIntegration | — | — |
| `search-option-programs-dircolors-enablenushellintegration-9154650e` | programs.dircolors.enableNushellIntegration | Declarative example for NixOS option programs.dircolors.enableNushellIntegration | — | — |
| `search-option-programs-dircolors-enablezshintegration-4ad37d5b` | programs.dircolors.enableZshIntegration | Declarative example for NixOS option programs.dircolors.enableZshIntegration | — | — |
| `search-option-programs-direnv-angrr-autouse-7d85076b` | programs.direnv.angrr.autoUse | Declarative example for NixOS option programs.direnv.angrr.autoUse | — | — |
| `search-option-programs-direnv-angrr-enable-3742524e` | programs.direnv.angrr.enable | Declarative example for NixOS option programs.direnv.angrr.enable | — | — |
| `search-option-programs-direnv-enable-3649e8c7` | programs.direnv.enable | Declarative example for NixOS option programs.direnv.enable | — | — |
| `search-option-programs-direnv-enablebashintegration-00fbc260` | programs.direnv.enableBashIntegration | Declarative example for NixOS option programs.direnv.enableBashIntegration | — | — |
| `search-option-programs-direnv-enablefishintegration-b160d9e7` | programs.direnv.enableFishIntegration | Declarative example for NixOS option programs.direnv.enableFishIntegration | — | — |
| `search-option-programs-direnv-enablenushellintegration-dd620591` | programs.direnv.enableNushellIntegration | Declarative example for NixOS option programs.direnv.enableNushellIntegration | — | — |
| `search-option-programs-direnv-enablexonshintegration-5be6b3da` | programs.direnv.enableXonshIntegration | Declarative example for NixOS option programs.direnv.enableXonshIntegration | — | — |
| `search-option-programs-direnv-enablezshintegration-a4e80561` | programs.direnv.enableZshIntegration | Declarative example for NixOS option programs.direnv.enableZshIntegration | — | — |
| `search-option-programs-direnv-loadinnixshell-fc398cbf` | programs.direnv.loadInNixShell | Declarative example for NixOS option programs.direnv.loadInNixShell | — | — |
| `search-option-programs-direnv-mise-enable-3d1a7543` | programs.direnv.mise.enable | Declarative example for NixOS option programs.direnv.mise.enable | — | — |
| `search-option-programs-direnv-nix-direnv-enable-ac003360` | programs.direnv.nix-direnv.enable | Declarative example for NixOS option programs.direnv.nix-direnv.enable | — | — |
| `search-option-programs-direnv-silent-20c191b1` | programs.direnv.silent | Declarative example for NixOS option programs.direnv.silent | — | — |
| `search-option-programs-discocss-enable-6116ecae` | programs.discocss.enable | Declarative example for NixOS option programs.discocss.enable | — | — |
| `search-option-programs-discord-configname-a72898e4` | programs.discord.configName | Declarative example for NixOS option programs.discord.configName | — | — |
| `search-option-programs-discord-enable-86c14c38` | programs.discord.enable | Declarative example for NixOS option programs.discord.enable | — | — |
| `search-option-programs-discord-settings-dangerous-enable-devtools-only-enable-if-you-d0800037` | programs.discord.settings.DANGEROUS_ENABLE_DEVTOOLS_ONLY_ENABLE_IF_YOU_KNOW_WHAT_YOURE_DOING | Declarative example for NixOS option programs.discord.settings.DANGEROUS_ENABLE_DEVTOOLS_ONLY_ENABLE_IF_YOU_KNOW_WHAT_YOURE_DOING | — | — |
| `search-option-programs-discord-settings-skip-host-update-36f0234b` | programs.discord.settings.SKIP_HOST_UPDATE | Declarative example for NixOS option programs.discord.settings.SKIP_HOST_UPDATE | — | — |
| `search-option-programs-distrobox-enable-818baef8` | programs.distrobox.enable | Declarative example for NixOS option programs.distrobox.enable | — | — |
| `search-option-programs-distrobox-enablesystemdunit-9ac2d5c6` | programs.distrobox.enableSystemdUnit | Declarative example for NixOS option programs.distrobox.enableSystemdUnit | — | — |
| `search-option-programs-dms-shell-enable-ef221dec` | programs.dms-shell.enable | Declarative example for NixOS option programs.dms-shell.enable | — | — |
| `search-option-programs-docker-cli-enable-47d0106a` | programs.docker-cli.enable | Declarative example for NixOS option programs.docker-cli.enable | — | — |
| `search-option-programs-droidcam-enable-758d2965` | programs.droidcam.enable | Declarative example for NixOS option programs.droidcam.enable | — | — |
| `search-option-programs-dsearch-enable-a66731c0` | programs.dsearch.enable | Declarative example for NixOS option programs.dsearch.enable | — | — |
| `search-option-programs-dsearch-systemd-enable-3855983f` | programs.dsearch.systemd.enable | Declarative example for NixOS option programs.dsearch.systemd.enable | — | — |
| `search-option-programs-dublin-traceroute-enable-a8c20639` | programs.dublin-traceroute.enable | Declarative example for NixOS option programs.dublin-traceroute.enable | — | — |
| `search-option-programs-dwl-enable-5c556f30` | programs.dwl.enable | Declarative example for NixOS option programs.dwl.enable | — | — |
| `search-option-programs-earthly-enable-20497e72` | programs.earthly.enable | Declarative example for NixOS option programs.earthly.enable | — | — |
| `search-option-programs-ec-enable-b7320025` | programs.ec.enable | Declarative example for NixOS option programs.ec.enable | — | — |
| `search-option-programs-eclipse-enable-eff34d8c` | programs.eclipse.enable | Declarative example for NixOS option programs.eclipse.enable | — | — |
| `search-option-programs-eclipse-enablelombok-14f461d9` | programs.eclipse.enableLombok | Declarative example for NixOS option programs.eclipse.enableLombok | — | — |
| `search-option-programs-element-desktop-enable-19546230` | programs.element-desktop.enable | Declarative example for NixOS option programs.element-desktop.enable | — | — |
| `search-option-programs-emacs-enable-7f6681e4` | programs.emacs.enable | Declarative example for NixOS option programs.emacs.enable | — | — |
| `search-option-programs-ente-auth-enable-5a7afcd2` | programs.ente-auth.enable | Declarative example for NixOS option programs.ente-auth.enable | — | — |
| `search-option-programs-envision-enable-1d06b1d2` | programs.envision.enable | Declarative example for NixOS option programs.envision.enable | — | — |
| `search-option-programs-envision-openfirewall-843bafdb` | programs.envision.openFirewall | Declarative example for NixOS option programs.envision.openFirewall | — | — |
| `search-option-programs-equibop-enable-d3e14b51` | programs.equibop.enable | Declarative example for NixOS option programs.equibop.enable | — | — |
| `search-option-programs-evince-enable-90f39f40` | programs.evince.enable | Declarative example for NixOS option programs.evince.enable | — | — |
| `search-option-programs-evolution-enable-9b8ae6a0` | programs.evolution.enable | Declarative example for NixOS option programs.evolution.enable | — | — |
| `search-option-programs-eww-enable-98f9d354` | programs.eww.enable | Declarative example for NixOS option programs.eww.enable | — | — |
| `search-option-programs-eww-systemd-enable-23f2f2e9` | programs.eww.systemd.enable | Declarative example for NixOS option programs.eww.systemd.enable | — | — |
| `search-option-programs-extra-container-enable-d4abeb9d` | programs.extra-container.enable | Declarative example for NixOS option programs.extra-container.enable | — | — |
| `search-option-programs-eza-enable-cb86093b` | programs.eza.enable | Declarative example for NixOS option programs.eza.enable | — | — |
| `search-option-programs-eza-enablebashintegration-3d4f5816` | programs.eza.enableBashIntegration | Declarative example for NixOS option programs.eza.enableBashIntegration | — | — |
| `search-option-programs-eza-enablefishintegration-d6eb70cb` | programs.eza.enableFishIntegration | Declarative example for NixOS option programs.eza.enableFishIntegration | — | — |
| `search-option-programs-eza-enableionintegration-ee22b659` | programs.eza.enableIonIntegration | Declarative example for NixOS option programs.eza.enableIonIntegration | — | — |
| `search-option-programs-eza-enablenushellintegration-707790eb` | programs.eza.enableNushellIntegration | Declarative example for NixOS option programs.eza.enableNushellIntegration | — | — |
| `search-option-programs-eza-enablezshintegration-72a4f1e6` | programs.eza.enableZshIntegration | Declarative example for NixOS option programs.eza.enableZshIntegration | — | — |
| `search-option-programs-fabric-ai-enable-03d51fc8` | programs.fabric-ai.enable | Declarative example for NixOS option programs.fabric-ai.enable | — | — |
| `search-option-programs-fabric-ai-enablebashintegration-2bc5d2a0` | programs.fabric-ai.enableBashIntegration | Declarative example for NixOS option programs.fabric-ai.enableBashIntegration | — | — |
| `search-option-programs-fabric-ai-enablepatternsaliases-9fb1885c` | programs.fabric-ai.enablePatternsAliases | Declarative example for NixOS option programs.fabric-ai.enablePatternsAliases | — | — |
| `search-option-programs-fabric-ai-enableytalias-95b4541a` | programs.fabric-ai.enableYtAlias | Declarative example for NixOS option programs.fabric-ai.enableYtAlias | — | — |
| `search-option-programs-fabric-ai-enablezshintegration-efcf2be6` | programs.fabric-ai.enableZshIntegration | Declarative example for NixOS option programs.fabric-ai.enableZshIntegration | — | — |
| `search-option-programs-fastfetch-enable-f60584d3` | programs.fastfetch.enable | Declarative example for NixOS option programs.fastfetch.enable | — | — |
| `search-option-programs-fcast-receiver-enable-f3620f2b` | programs.fcast-receiver.enable | Declarative example for NixOS option programs.fcast-receiver.enable | — | — |
| `search-option-programs-fd-enable-c201b19a` | programs.fd.enable | Declarative example for NixOS option programs.fd.enable | — | — |
| `search-option-programs-feedbackd-enable-899d0d62` | programs.feedbackd.enable | Declarative example for NixOS option programs.feedbackd.enable | — | — |
| `search-option-programs-feedr-enable-ebb52fa3` | programs.feedr.enable | Declarative example for NixOS option programs.feedr.enable | — | — |
| `search-option-programs-feh-enable-74436cf1` | programs.feh.enable | Declarative example for NixOS option programs.feh.enable | — | — |
| `search-option-programs-firefox-darwindefaultsid-484f9077` | programs.firefox.darwinDefaultsId | Declarative example for NixOS option programs.firefox.darwinDefaultsId | — | — |
| `search-option-programs-firefox-enable-db7450eb` | programs.firefox.enable | Declarative example for NixOS option programs.firefox.enable | — | — |
| `search-option-programs-firefoxpwa-enable-51e9e781` | programs.firefoxpwa.enable | Declarative example for NixOS option programs.firefoxpwa.enable | — | — |
| `search-option-programs-firejail-enable-cd466a35` | programs.firejail.enable | Declarative example for NixOS option programs.firejail.enable | — | — |
| `search-option-programs-fish-generatecompletions-a20e0993` | programs.fish.generateCompletions | Declarative example for NixOS option programs.fish.generateCompletions | — | — |
| `search-option-programs-fish-preferabbrs-d3293420` | programs.fish.preferAbbrs | Declarative example for NixOS option programs.fish.preferAbbrs | — | — |
| `search-option-programs-flashprog-enable-9698c857` | programs.flashprog.enable | Declarative example for NixOS option programs.flashprog.enable | — | — |
| `search-option-programs-flashspace-enable-f7a2c548` | programs.flashspace.enable | Declarative example for NixOS option programs.flashspace.enable | — | — |
| `search-option-programs-flexoptix-app-enable-d33411f2` | programs.flexoptix-app.enable | Declarative example for NixOS option programs.flexoptix-app.enable | — | — |
| `search-option-programs-floorp-darwindefaultsid-141ae126` | programs.floorp.darwinDefaultsId | Declarative example for NixOS option programs.floorp.darwinDefaultsId | — | — |
| `search-option-programs-floorp-enable-5705c1b5` | programs.floorp.enable | Declarative example for NixOS option programs.floorp.enable | — | — |
| `search-option-programs-foliate-enable-f6ff5e7a` | programs.foliate.enable | Declarative example for NixOS option programs.foliate.enable | — | — |
| `search-option-programs-foot-enable-e82382ed` | programs.foot.enable | Declarative example for NixOS option programs.foot.enable | — | — |
| `search-option-programs-foot-enablebashintegration-920639a9` | programs.foot.enableBashIntegration | Declarative example for NixOS option programs.foot.enableBashIntegration | — | — |
| `search-option-programs-foot-enablefishintegration-2fb3d8cd` | programs.foot.enableFishIntegration | Declarative example for NixOS option programs.foot.enableFishIntegration | — | — |
| `search-option-programs-foot-enablezshintegration-fbdc735f` | programs.foot.enableZshIntegration | Declarative example for NixOS option programs.foot.enableZshIntegration | — | — |
| `search-option-programs-foot-server-enable-615fa290` | programs.foot.server.enable | Declarative example for NixOS option programs.foot.server.enable | — | — |
| `search-option-programs-foot-server-systemdtarget-0cad7ca7` | programs.foot.server.systemdTarget | Declarative example for NixOS option programs.foot.server.systemdTarget | — | — |
| `search-option-programs-foot-theme-a1574975` | programs.foot.theme | Declarative example for NixOS option programs.foot.theme | — | — |
| `search-option-programs-foot-xdg-serverautostart-e4540a71` | programs.foot.xdg.serverAutostart | Declarative example for NixOS option programs.foot.xdg.serverAutostart | — | — |
| `search-option-programs-formiko-enable-f515f507` | programs.formiko.enable | Declarative example for NixOS option programs.formiko.enable | — | — |
| `search-option-programs-freetube-enable-6d087bec` | programs.freetube.enable | Declarative example for NixOS option programs.freetube.enable | — | — |
| `search-option-programs-fresh-editor-enable-b6a8eeae` | programs.fresh-editor.enable | Declarative example for NixOS option programs.fresh-editor.enable | — | — |
| `search-option-programs-fuse-enable-33827f06` | programs.fuse.enable | Declarative example for NixOS option programs.fuse.enable | — | — |
| `search-option-programs-fuzzel-enable-88864a82` | programs.fuzzel.enable | Declarative example for NixOS option programs.fuzzel.enable | — | — |
| `search-option-programs-fzf-changedirwidgetcommand-315795cd` | programs.fzf.changeDirWidgetCommand | Declarative example for NixOS option programs.fzf.changeDirWidgetCommand | — | — |
| `search-option-programs-fzf-defaultcommand-4940b354` | programs.fzf.defaultCommand | Declarative example for NixOS option programs.fzf.defaultCommand | — | — |
| `search-option-programs-fzf-enable-c3a5f1fc` | programs.fzf.enable | Declarative example for NixOS option programs.fzf.enable | — | — |
| `search-option-programs-fzf-enablebashintegration-c58b25ac` | programs.fzf.enableBashIntegration | Declarative example for NixOS option programs.fzf.enableBashIntegration | — | — |
| `search-option-programs-fzf-enablefishintegration-8ebeb5d7` | programs.fzf.enableFishIntegration | Declarative example for NixOS option programs.fzf.enableFishIntegration | — | — |
| `search-option-programs-fzf-enablezshintegration-7d61f124` | programs.fzf.enableZshIntegration | Declarative example for NixOS option programs.fzf.enableZshIntegration | — | — |
| `search-option-programs-fzf-filewidgetcommand-724cab35` | programs.fzf.fileWidgetCommand | Declarative example for NixOS option programs.fzf.fileWidgetCommand | — | — |
| `search-option-programs-fzf-fuzzycompletion-da33acd8` | programs.fzf.fuzzyCompletion | Declarative example for NixOS option programs.fzf.fuzzyCompletion | — | — |
| `search-option-programs-fzf-keybindings-2f584bc6` | programs.fzf.keybindings | Declarative example for NixOS option programs.fzf.keybindings | — | — |
| `search-option-programs-fzf-tmux-enableshellintegration-4b206d20` | programs.fzf.tmux.enableShellIntegration | Declarative example for NixOS option programs.fzf.tmux.enableShellIntegration | — | — |
| `search-option-programs-gallery-dl-enable-0f51b054` | programs.gallery-dl.enable | Declarative example for NixOS option programs.gallery-dl.enable | — | — |
| `search-option-programs-gamemode-enable-bdc8dbd6` | programs.gamemode.enable | Declarative example for NixOS option programs.gamemode.enable | — | — |
| `search-option-programs-gamemode-enablerenice-2a8d4403` | programs.gamemode.enableRenice | Declarative example for NixOS option programs.gamemode.enableRenice | — | — |
| `search-option-programs-gamescope-enable-1dc5ea3b` | programs.gamescope.enable | Declarative example for NixOS option programs.gamescope.enable | — | — |
| `search-option-programs-gcc-enable-c3fbc026` | programs.gcc.enable | Declarative example for NixOS option programs.gcc.enable | — | — |
| `search-option-programs-geary-enable-0ef3a5bb` | programs.geary.enable | Declarative example for NixOS option programs.geary.enable | — | — |
| `search-option-programs-gh-dash-enable-3cbcbe4e` | programs.gh-dash.enable | Declarative example for NixOS option programs.gh-dash.enable | — | — |
| `search-option-programs-gh-enable-855c6aa5` | programs.gh.enable | Declarative example for NixOS option programs.gh.enable | — | — |
| `search-option-programs-gh-gitcredentialhelper-enable-84f1c750` | programs.gh.gitCredentialHelper.enable | Declarative example for NixOS option programs.gh.gitCredentialHelper.enable | — | — |
| `search-option-programs-gh-settings-git-protocol-9b715c89` | programs.gh.settings.git_protocol | Declarative example for NixOS option programs.gh.settings.git_protocol | — | — |
| `search-option-programs-ghidra-enable-c8c21d06` | programs.ghidra.enable | Declarative example for NixOS option programs.ghidra.enable | — | — |
| `search-option-programs-ghostty-cleardefaultkeybinds-37a5c78b` | programs.ghostty.clearDefaultKeybinds | Declarative example for NixOS option programs.ghostty.clearDefaultKeybinds | — | — |
| `search-option-programs-ghostty-enable-f8f206a8` | programs.ghostty.enable | Declarative example for NixOS option programs.ghostty.enable | — | — |
| `search-option-programs-ghostty-enablebashintegration-6690f626` | programs.ghostty.enableBashIntegration | Declarative example for NixOS option programs.ghostty.enableBashIntegration | — | — |
| `search-option-programs-ghostty-enablefishintegration-81a98a76` | programs.ghostty.enableFishIntegration | Declarative example for NixOS option programs.ghostty.enableFishIntegration | — | — |
| `search-option-programs-ghostty-enablezshintegration-f85822a3` | programs.ghostty.enableZshIntegration | Declarative example for NixOS option programs.ghostty.enableZshIntegration | — | — |
| `search-option-programs-ghostty-installbatsyntax-adcde183` | programs.ghostty.installBatSyntax | Declarative example for NixOS option programs.ghostty.installBatSyntax | — | — |
| `search-option-programs-ghostty-installvimsyntax-b3c77b48` | programs.ghostty.installVimSyntax | Declarative example for NixOS option programs.ghostty.installVimSyntax | — | — |
| `search-option-programs-ghostty-systemd-enable-9219b5c2` | programs.ghostty.systemd.enable | Declarative example for NixOS option programs.ghostty.systemd.enable | — | — |
| `search-option-programs-git-cliff-enable-3d25acea` | programs.git-cliff.enable | Declarative example for NixOS option programs.git-cliff.enable | — | — |
| `search-option-programs-git-credential-keepassxc-enable-83acf817` | programs.git-credential-keepassxc.enable | Declarative example for NixOS option programs.git-credential-keepassxc.enable | — | — |
| `search-option-programs-git-credential-keepassxc-groups-e47413ef` | programs.git-credential-keepassxc.groups | Declarative example for NixOS option programs.git-credential-keepassxc.groups | — | — |
| `search-option-programs-git-credential-oauth-enable-8a110a32` | programs.git-credential-oauth.enable | Declarative example for NixOS option programs.git-credential-oauth.enable | — | — |
| `search-option-programs-git-enable-7cb43997` | programs.git.enable | Declarative example for NixOS option programs.git.enable | — | — |
| `search-option-programs-git-lfs-enable-9e8c2b1e` | programs.git.lfs.enable | Declarative example for NixOS option programs.git.lfs.enable | — | — |
| `search-option-programs-git-lfs-enablepuresshtransfer-1bdff546` | programs.git.lfs.enablePureSSHTransfer | Declarative example for NixOS option programs.git.lfs.enablePureSSHTransfer | — | — |
| `search-option-programs-git-maintenance-enable-415ce39b` | programs.git.maintenance.enable | Declarative example for NixOS option programs.git.maintenance.enable | — | — |
| `search-option-programs-git-prompt-enable-15dd9842` | programs.git.prompt.enable | Declarative example for NixOS option programs.git.prompt.enable | — | — |
| `search-option-programs-git-worktree-switcher-enable-e6acfd99` | programs.git-worktree-switcher.enable | Declarative example for NixOS option programs.git-worktree-switcher.enable | — | — |
| `search-option-programs-git-worktree-switcher-enablebashintegration-fa6760c3` | programs.git-worktree-switcher.enableBashIntegration | Declarative example for NixOS option programs.git-worktree-switcher.enableBashIntegration | — | — |
| `search-option-programs-git-worktree-switcher-enablefishintegration-56bcef54` | programs.git-worktree-switcher.enableFishIntegration | Declarative example for NixOS option programs.git-worktree-switcher.enableFishIntegration | — | — |
| `search-option-programs-git-worktree-switcher-enablezshintegration-c0531a24` | programs.git-worktree-switcher.enableZshIntegration | Declarative example for NixOS option programs.git-worktree-switcher.enableZshIntegration | — | — |
| `search-option-programs-github-copilot-cli-configdir-63e5269a` | programs.github-copilot-cli.configDir | Declarative example for NixOS option programs.github-copilot-cli.configDir | — | — |
| `search-option-programs-github-copilot-cli-enable-0b47126f` | programs.github-copilot-cli.enable | Declarative example for NixOS option programs.github-copilot-cli.enable | — | — |
| `search-option-programs-gitui-enable-696f16af` | programs.gitui.enable | Declarative example for NixOS option programs.gitui.enable | — | — |
| `search-option-programs-gnome-shell-enable-39407a98` | programs.gnome-shell.enable | Declarative example for NixOS option programs.gnome-shell.enable | — | — |
| `search-option-programs-gnome-shell-theme-name-ae00561a` | programs.gnome-shell.theme.name | Declarative example for NixOS option programs.gnome-shell.theme.name | — | — |
| `search-option-programs-gnome-terminal-enable-46680e2d` | programs.gnome-terminal.enable | Declarative example for NixOS option programs.gnome-terminal.enable | — | — |
| `search-option-programs-go-enable-6c10ae60` | programs.go.enable | Declarative example for NixOS option programs.go.enable | — | — |
| `search-option-programs-goto-enable-a78534b9` | programs.goto.enable | Declarative example for NixOS option programs.goto.enable | — | — |
| `search-option-programs-goto-enablebashintegration-44c4e782` | programs.goto.enableBashIntegration | Declarative example for NixOS option programs.goto.enableBashIntegration | — | — |
| `search-option-programs-goto-enablezshintegration-3d0bdb70` | programs.goto.enableZshIntegration | Declarative example for NixOS option programs.goto.enableZshIntegration | — | — |
| `search-option-programs-gpg-enable-7f1cf170` | programs.gpg.enable | Declarative example for NixOS option programs.gpg.enable | — | — |
| `search-option-programs-gpg-homedir-d253790f` | programs.gpg.homedir | Declarative example for NixOS option programs.gpg.homedir | — | — |
| `search-option-programs-gradle-enable-590e622d` | programs.gradle.enable | Declarative example for NixOS option programs.gradle.enable | — | — |
| `search-option-programs-granted-enable-8ed8f938` | programs.granted.enable | Declarative example for NixOS option programs.granted.enable | — | — |
| `search-option-programs-granted-enablefishintegration-60b492d8` | programs.granted.enableFishIntegration | Declarative example for NixOS option programs.granted.enableFishIntegration | — | — |
| `search-option-programs-granted-enablezshintegration-4104d2ea` | programs.granted.enableZshIntegration | Declarative example for NixOS option programs.granted.enableZshIntegration | — | — |
| `search-option-programs-grep-enable-125b5efb` | programs.grep.enable | Declarative example for NixOS option programs.grep.enable | — | — |
| `search-option-programs-grype-enable-4e690edd` | programs.grype.enable | Declarative example for NixOS option programs.grype.enable | — | — |
| `search-option-programs-gtklock-enable-f0518ee5` | programs.gtklock.enable | Declarative example for NixOS option programs.gtklock.enable | — | — |
| `search-option-programs-gurk-rs-enable-23f634d9` | programs.gurk-rs.enable | Declarative example for NixOS option programs.gurk-rs.enable | — | — |
| `search-option-programs-haguichi-enable-86e0e850` | programs.haguichi.enable | Declarative example for NixOS option programs.haguichi.enable | — | — |
| `search-option-programs-halloy-enable-a5398b4d` | programs.halloy.enable | Declarative example for NixOS option programs.halloy.enable | — | — |
| `search-option-programs-hamster-enable-775b16d7` | programs.hamster.enable | Declarative example for NixOS option programs.hamster.enable | — | — |
| `search-option-programs-havoc-enable-51b404df` | programs.havoc.enable | Declarative example for NixOS option programs.havoc.enable | — | — |
| `search-option-programs-helix-enable-427c7450` | programs.helix.enable | Declarative example for NixOS option programs.helix.enable | — | — |
| `search-option-programs-hexchat-enable-c031f64d` | programs.hexchat.enable | Declarative example for NixOS option programs.hexchat.enable | — | — |
| `search-option-programs-himalaya-enable-cc17be87` | programs.himalaya.enable | Declarative example for NixOS option programs.himalaya.enable | — | — |
| `search-option-programs-home-manager-enable-b254f8de` | programs.home-manager.enable | Declarative example for NixOS option programs.home-manager.enable | — | — |
| `search-option-programs-home-manager-path-f49d0b2a` | programs.home-manager.path | Declarative example for NixOS option programs.home-manager.path | — | — |
| `search-option-programs-hstr-enable-870723c5` | programs.hstr.enable | Declarative example for NixOS option programs.hstr.enable | — | — |
| `search-option-programs-hstr-enablebashintegration-254dced0` | programs.hstr.enableBashIntegration | Declarative example for NixOS option programs.hstr.enableBashIntegration | — | — |
| `search-option-programs-hstr-enablezshintegration-80cca695` | programs.hstr.enableZshIntegration | Declarative example for NixOS option programs.hstr.enableZshIntegration | — | — |
| `search-option-programs-htop-enable-e2d0ef1e` | programs.htop.enable | Declarative example for NixOS option programs.htop.enable | — | — |
| `search-option-programs-hwatch-enable-642ff83c` | programs.hwatch.enable | Declarative example for NixOS option programs.hwatch.enable | — | — |
| `search-option-programs-hyfetch-enable-fea54003` | programs.hyfetch.enable | Declarative example for NixOS option programs.hyfetch.enable | — | — |
| `search-option-programs-hyprland-enable-2e86b27a` | programs.hyprland.enable | Declarative example for NixOS option programs.hyprland.enable | — | — |
| `search-option-programs-hyprland-systemd-setpath-enable-a83cfe32` | programs.hyprland.systemd.setPath.enable | Declarative example for NixOS option programs.hyprland.systemd.setPath.enable | — | — |
| `search-option-programs-hyprland-withuwsm-9f2879ca` | programs.hyprland.withUWSM | Declarative example for NixOS option programs.hyprland.withUWSM | — | — |
| `search-option-programs-hyprland-xwayland-enable-34132a73` | programs.hyprland.xwayland.enable | Declarative example for NixOS option programs.hyprland.xwayland.enable | — | — |
| `search-option-programs-hyprlock-enable-db995f61` | programs.hyprlock.enable | Declarative example for NixOS option programs.hyprlock.enable | — | — |
| `search-option-programs-hyprlock-sourcefirst-8c750b0e` | programs.hyprlock.sourceFirst | Declarative example for NixOS option programs.hyprlock.sourceFirst | — | — |
| `search-option-programs-hyprpanel-enable-565eee9c` | programs.hyprpanel.enable | Declarative example for NixOS option programs.hyprpanel.enable | — | — |
| `search-option-programs-hyprpanel-systemd-enable-4ecb62d0` | programs.hyprpanel.systemd.enable | Declarative example for NixOS option programs.hyprpanel.systemd.enable | — | — |
| `search-option-programs-hyprshot-enable-a9c3a9cb` | programs.hyprshot.enable | Declarative example for NixOS option programs.hyprshot.enable | — | — |
| `search-option-programs-hyprshot-savelocation-6825b803` | programs.hyprshot.saveLocation | Declarative example for NixOS option programs.hyprshot.saveLocation | — | — |
| `search-option-programs-i3bar-river-enable-0da7e676` | programs.i3bar-river.enable | Declarative example for NixOS option programs.i3bar-river.enable | — | — |
| `search-option-programs-i3blocks-enable-7b5ffad4` | programs.i3blocks.enable | Declarative example for NixOS option programs.i3blocks.enable | — | — |
| `search-option-programs-i3lock-enable-57bd98fc` | programs.i3lock.enable | Declarative example for NixOS option programs.i3lock.enable | — | — |
| `search-option-programs-i3lock-u2fsupport-0cf04914` | programs.i3lock.u2fSupport | Declarative example for NixOS option programs.i3lock.u2fSupport | — | — |
| `search-option-programs-i3status-enable-ad8d6e62` | programs.i3status.enable | Declarative example for NixOS option programs.i3status.enable | — | — |
| `search-option-programs-i3status-rust-enable-114dfaef` | programs.i3status-rust.enable | Declarative example for NixOS option programs.i3status-rust.enable | — | — |
| `search-option-programs-iamb-enable-fbca5c5e` | programs.iamb.enable | Declarative example for NixOS option programs.iamb.enable | — | — |
| `search-option-programs-iay-enable-43c33993` | programs.iay.enable | Declarative example for NixOS option programs.iay.enable | — | — |
| `search-option-programs-idescriptor-enable-0bd4974b` | programs.idescriptor.enable | Declarative example for NixOS option programs.idescriptor.enable | — | — |
| `search-option-programs-iftop-enable-8e9affb8` | programs.iftop.enable | Declarative example for NixOS option programs.iftop.enable | — | — |
| `search-option-programs-iio-hyprland-enable-7d0d30ba` | programs.iio-hyprland.enable | Declarative example for NixOS option programs.iio-hyprland.enable | — | — |
| `search-option-programs-immersed-enable-df9ed799` | programs.immersed.enable | Declarative example for NixOS option programs.immersed.enable | — | — |
| `search-option-programs-imv-enable-595c3b73` | programs.imv.enable | Declarative example for NixOS option programs.imv.enable | — | — |
| `search-option-programs-infat-autoactivate-034b9fe0` | programs.infat.autoActivate | Declarative example for NixOS option programs.infat.autoActivate | — | — |
| `search-option-programs-infat-enable-4508f2e5` | programs.infat.enable | Declarative example for NixOS option programs.infat.enable | — | — |
| `search-option-programs-inori-enable-8eb6286b` | programs.inori.enable | Declarative example for NixOS option programs.inori.enable | — | — |
| `search-option-programs-intelli-shell-enable-bb811f3b` | programs.intelli-shell.enable | Declarative example for NixOS option programs.intelli-shell.enable | — | — |
| `search-option-programs-intelli-shell-enablebashintegration-cfdf89bc` | programs.intelli-shell.enableBashIntegration | Declarative example for NixOS option programs.intelli-shell.enableBashIntegration | — | — |
| `search-option-programs-intelli-shell-enablefishintegration-90619b6a` | programs.intelli-shell.enableFishIntegration | Declarative example for NixOS option programs.intelli-shell.enableFishIntegration | — | — |
| `search-option-programs-intelli-shell-enablenushellintegration-a13e4de7` | programs.intelli-shell.enableNushellIntegration | Declarative example for NixOS option programs.intelli-shell.enableNushellIntegration | — | — |
| `search-option-programs-intelli-shell-enablezshintegration-b98a3206` | programs.intelli-shell.enableZshIntegration | Declarative example for NixOS option programs.intelli-shell.enableZshIntegration | — | — |
| `search-option-programs-ion-enable-efd46785` | programs.ion.enable | Declarative example for NixOS option programs.ion.enable | — | — |
| `search-option-programs-iotop-enable-0c9d9165` | programs.iotop.enable | Declarative example for NixOS option programs.iotop.enable | — | — |
| `search-option-programs-irssi-enable-b777a030` | programs.irssi.enable | Declarative example for NixOS option programs.irssi.enable | — | — |
| `search-option-programs-java-binfmt-ee6d7b5b` | programs.java.binfmt | Declarative example for NixOS option programs.java.binfmt | — | — |
| `search-option-programs-java-enable-89e3620b` | programs.java.enable | Declarative example for NixOS option programs.java.enable | — | — |
| `search-option-programs-jetbrains-remote-enable-5b496361` | programs.jetbrains-remote.enable | Declarative example for NixOS option programs.jetbrains-remote.enable | — | — |
| `search-option-programs-jjui-enable-8d107757` | programs.jjui.enable | Declarative example for NixOS option programs.jjui.enable | — | — |
| `search-option-programs-joplin-desktop-enable-c820a2f3` | programs.joplin-desktop.enable | Declarative example for NixOS option programs.joplin-desktop.enable | — | — |
| `search-option-programs-joplin-desktop-general-editor-5327406e` | programs.joplin-desktop.general.editor | Declarative example for NixOS option programs.joplin-desktop.general.editor | — | — |
| `search-option-programs-joplin-desktop-sync-interval-167410e6` | programs.joplin-desktop.sync.interval | Declarative example for NixOS option programs.joplin-desktop.sync.interval | — | — |
| `search-option-programs-joplin-desktop-sync-target-37a399d4` | programs.joplin-desktop.sync.target | Declarative example for NixOS option programs.joplin-desktop.sync.target | — | — |
| `search-option-programs-joshuto-enable-11a5a92e` | programs.joshuto.enable | Declarative example for NixOS option programs.joshuto.enable | — | — |
| `search-option-programs-joycond-cemuhook-enable-10f206b2` | programs.joycond-cemuhook.enable | Declarative example for NixOS option programs.joycond-cemuhook.enable | — | — |
| `search-option-programs-jq-enable-7850544d` | programs.jq.enable | Declarative example for NixOS option programs.jq.enable | — | — |
| `search-option-programs-jqp-enable-8a4a6d06` | programs.jqp.enable | Declarative example for NixOS option programs.jqp.enable | — | — |
| `search-option-programs-jrnl-enable-2c60625c` | programs.jrnl.enable | Declarative example for NixOS option programs.jrnl.enable | — | — |
| `search-option-programs-jujutsu-enable-3e2a2859` | programs.jujutsu.enable | Declarative example for NixOS option programs.jujutsu.enable | — | — |
| `search-option-programs-k40-whisperer-enable-362af330` | programs.k40-whisperer.enable | Declarative example for NixOS option programs.k40-whisperer.enable | — | — |
| `search-option-programs-k9s-enable-465ce95b` | programs.k9s.enable | Declarative example for NixOS option programs.k9s.enable | — | — |
| `search-option-programs-kakoune-config-numberlines-enable-aeed5281` | programs.kakoune.config.numberLines.enable | Declarative example for NixOS option programs.kakoune.config.numberLines.enable | — | — |
| `search-option-programs-kakoune-config-showwhitespace-enable-da3f986a` | programs.kakoune.config.showWhitespace.enable | Declarative example for NixOS option programs.kakoune.config.showWhitespace.enable | — | — |
| `search-option-programs-kakoune-config-wraplines-enable-31d2a5ac` | programs.kakoune.config.wrapLines.enable | Declarative example for NixOS option programs.kakoune.config.wrapLines.enable | — | — |
| `search-option-programs-kakoune-config-wraplines-marker-ff286ba1` | programs.kakoune.config.wrapLines.marker | Declarative example for NixOS option programs.kakoune.config.wrapLines.marker | — | — |
| `search-option-programs-kakoune-enable-17a78f78` | programs.kakoune.enable | Declarative example for NixOS option programs.kakoune.enable | — | — |
| `search-option-programs-kbdlight-enable-57aa5025` | programs.kbdlight.enable | Declarative example for NixOS option programs.kbdlight.enable | — | — |
| `search-option-programs-kclock-enable-eed26eee` | programs.kclock.enable | Declarative example for NixOS option programs.kclock.enable | — | — |
| `search-option-programs-kde-pim-enable-0c7f5125` | programs.kde-pim.enable | Declarative example for NixOS option programs.kde-pim.enable | — | — |
| `search-option-programs-kde-pim-kmail-c7b991fc` | programs.kde-pim.kmail | Declarative example for NixOS option programs.kde-pim.kmail | — | — |
| `search-option-programs-kde-pim-kontact-0bc040a3` | programs.kde-pim.kontact | Declarative example for NixOS option programs.kde-pim.kontact | — | — |
| `search-option-programs-kde-pim-merkuro-631bf31f` | programs.kde-pim.merkuro | Declarative example for NixOS option programs.kde-pim.merkuro | — | — |
| `search-option-programs-kdeconnect-enable-bfcb137e` | programs.kdeconnect.enable | Declarative example for NixOS option programs.kdeconnect.enable | — | — |
| `search-option-programs-keepassxc-autostart-b7cb5e36` | programs.keepassxc.autostart | Declarative example for NixOS option programs.keepassxc.autostart | — | — |
| `search-option-programs-keepassxc-enable-2afb136b` | programs.keepassxc.enable | Declarative example for NixOS option programs.keepassxc.enable | — | — |
| `search-option-programs-keychain-enable-b87dba26` | programs.keychain.enable | Declarative example for NixOS option programs.keychain.enable | — | — |
| `search-option-programs-keychain-enablebashintegration-37d235a2` | programs.keychain.enableBashIntegration | Declarative example for NixOS option programs.keychain.enableBashIntegration | — | — |
| `search-option-programs-keychain-enablefishintegration-06628e88` | programs.keychain.enableFishIntegration | Declarative example for NixOS option programs.keychain.enableFishIntegration | — | — |
| `search-option-programs-keychain-enablenushellintegration-e2d06b57` | programs.keychain.enableNushellIntegration | Declarative example for NixOS option programs.keychain.enableNushellIntegration | — | — |
| `search-option-programs-keychain-enablezshintegration-3c1bb8f9` | programs.keychain.enableZshIntegration | Declarative example for NixOS option programs.keychain.enableZshIntegration | — | — |
| `search-option-programs-khal-enable-81d0a0cf` | programs.khal.enable | Declarative example for NixOS option programs.khal.enable | — | — |
| `search-option-programs-khard-enable-7bfa27b4` | programs.khard.enable | Declarative example for NixOS option programs.khard.enable | — | — |
| `search-option-programs-kickoff-enable-fe7dd224` | programs.kickoff.enable | Declarative example for NixOS option programs.kickoff.enable | — | — |
| `search-option-programs-kiro-enable-8c4b3660` | programs.kiro.enable | Declarative example for NixOS option programs.kiro.enable | — | — |
| `search-option-programs-kiro-mutableextensionsdir-bec2a63e` | programs.kiro.mutableExtensionsDir | Declarative example for NixOS option programs.kiro.mutableExtensionsDir | — | — |
| `search-option-programs-kitty-enable-14623952` | programs.kitty.enable | Declarative example for NixOS option programs.kitty.enable | — | — |
| `search-option-programs-kitty-enablegitintegration-0fdc7c34` | programs.kitty.enableGitIntegration | Declarative example for NixOS option programs.kitty.enableGitIntegration | — | — |
| `search-option-programs-kitty-font-name-bd7e2cbe` | programs.kitty.font.name | Declarative example for NixOS option programs.kitty.font.name | — | — |
| `search-option-programs-kitty-font-size-3e548bed` | programs.kitty.font.size | Declarative example for NixOS option programs.kitty.font.size | — | — |
| `search-option-programs-kitty-shellintegration-enablebashintegration-105b35a7` | programs.kitty.shellIntegration.enableBashIntegration | Declarative example for NixOS option programs.kitty.shellIntegration.enableBashIntegration | — | — |
| `search-option-programs-kitty-shellintegration-enablefishintegration-9b20cb45` | programs.kitty.shellIntegration.enableFishIntegration | Declarative example for NixOS option programs.kitty.shellIntegration.enableFishIntegration | — | — |
| `search-option-programs-kitty-shellintegration-enablezshintegration-d2797a62` | programs.kitty.shellIntegration.enableZshIntegration | Declarative example for NixOS option programs.kitty.shellIntegration.enableZshIntegration | — | — |
| `search-option-programs-kitty-shellintegration-mode-93de1584` | programs.kitty.shellIntegration.mode | Declarative example for NixOS option programs.kitty.shellIntegration.mode | — | — |
| `search-option-programs-kitty-themefile-bf2003f9` | programs.kitty.themeFile | Declarative example for NixOS option programs.kitty.themeFile | — | — |
| `search-option-programs-kodi-datadir-8c2afff1` | programs.kodi.datadir | Declarative example for NixOS option programs.kodi.datadir | — | — |
| `search-option-programs-kodi-enable-8079f58c` | programs.kodi.enable | Declarative example for NixOS option programs.kodi.enable | — | — |
| `search-option-programs-kraftkit-enable-3a25d888` | programs.kraftkit.enable | Declarative example for NixOS option programs.kraftkit.enable | — | — |
| `search-option-programs-kubecolor-enable-7651e02c` | programs.kubecolor.enable | Declarative example for NixOS option programs.kubecolor.enable | — | — |
| `search-option-programs-kubecolor-enablezshintegration-2fa28a41` | programs.kubecolor.enableZshIntegration | Declarative example for NixOS option programs.kubecolor.enableZshIntegration | — | — |
| `search-option-programs-kubeswitch-enable-c7c3dc0f` | programs.kubeswitch.enable | Declarative example for NixOS option programs.kubeswitch.enable | — | — |
| `search-option-programs-kubeswitch-enablebashintegration-34240abf` | programs.kubeswitch.enableBashIntegration | Declarative example for NixOS option programs.kubeswitch.enableBashIntegration | — | — |
| `search-option-programs-kubeswitch-enablefishintegration-b52d8969` | programs.kubeswitch.enableFishIntegration | Declarative example for NixOS option programs.kubeswitch.enableFishIntegration | — | — |
| `search-option-programs-kubeswitch-enablezshintegration-14cf7454` | programs.kubeswitch.enableZshIntegration | Declarative example for NixOS option programs.kubeswitch.enableZshIntegration | — | — |
| `search-option-programs-labwc-enable-899d8db3` | programs.labwc.enable | Declarative example for NixOS option programs.labwc.enable | — | — |
| `search-option-programs-ladybird-enable-1472784e` | programs.ladybird.enable | Declarative example for NixOS option programs.ladybird.enable | — | — |
| `search-option-programs-lapce-enable-30e74c3f` | programs.lapce.enable | Declarative example for NixOS option programs.lapce.enable | — | — |
| `search-option-programs-lazydocker-enable-61fe9fc9` | programs.lazydocker.enable | Declarative example for NixOS option programs.lazydocker.enable | — | — |
| `search-option-programs-lazygit-enable-59327d59` | programs.lazygit.enable | Declarative example for NixOS option programs.lazygit.enable | — | — |
| `search-option-programs-lazygit-enablebashintegration-532d1a35` | programs.lazygit.enableBashIntegration | Declarative example for NixOS option programs.lazygit.enableBashIntegration | — | — |
| `search-option-programs-lazygit-enablefishintegration-2d2632b1` | programs.lazygit.enableFishIntegration | Declarative example for NixOS option programs.lazygit.enableFishIntegration | — | — |
| `search-option-programs-lazygit-enablenushellintegration-cda03e67` | programs.lazygit.enableNushellIntegration | Declarative example for NixOS option programs.lazygit.enableNushellIntegration | — | — |
| `search-option-programs-lazygit-enablezshintegration-9629de15` | programs.lazygit.enableZshIntegration | Declarative example for NixOS option programs.lazygit.enableZshIntegration | — | — |
| `search-option-programs-lazygit-shellwrappername-2fefea83` | programs.lazygit.shellWrapperName | Declarative example for NixOS option programs.lazygit.shellWrapperName | — | — |
| `search-option-programs-lazysql-enable-f2c8c00c` | programs.lazysql.enable | Declarative example for NixOS option programs.lazysql.enable | — | — |
| `search-option-programs-lazyworktree-enable-50bfdc98` | programs.lazyworktree.enable | Declarative example for NixOS option programs.lazyworktree.enable | — | — |
| `search-option-programs-lazyworktree-enablebashintegration-dcc06392` | programs.lazyworktree.enableBashIntegration | Declarative example for NixOS option programs.lazyworktree.enableBashIntegration | — | — |
| `search-option-programs-lazyworktree-enablefishintegration-208ce0ca` | programs.lazyworktree.enableFishIntegration | Declarative example for NixOS option programs.lazyworktree.enableFishIntegration | — | — |
| `search-option-programs-lazyworktree-enablezshintegration-3fee26a0` | programs.lazyworktree.enableZshIntegration | Declarative example for NixOS option programs.lazyworktree.enableZshIntegration | — | — |
| `search-option-programs-lazyworktree-shellwrappername-6f426616` | programs.lazyworktree.shellWrapperName | Declarative example for NixOS option programs.lazyworktree.shellWrapperName | — | — |
| `search-option-programs-ledger-enable-4eb3d744` | programs.ledger.enable | Declarative example for NixOS option programs.ledger.enable | — | — |
| `search-option-programs-less-configfile-d4bc1398` | programs.less.configFile | Declarative example for NixOS option programs.less.configFile | — | — |
| `search-option-programs-less-enable-89fff83e` | programs.less.enable | Declarative example for NixOS option programs.less.enable | — | — |
| `search-option-programs-less-lessopen-f59c0000` | programs.less.lessopen | Declarative example for NixOS option programs.less.lessopen | — | — |
| `search-option-programs-lesspipe-enable-5ac89855` | programs.lesspipe.enable | Declarative example for NixOS option programs.lesspipe.enable | — | — |
| `search-option-programs-lf-enable-0d3c0d00` | programs.lf.enable | Declarative example for NixOS option programs.lf.enable | — | — |
| `search-option-programs-lf-previewer-keybinding-faae4c64` | programs.lf.previewer.keybinding | Declarative example for NixOS option programs.lf.previewer.keybinding | — | — |
| `search-option-programs-liboping-enable-aa4cf242` | programs.liboping.enable | Declarative example for NixOS option programs.liboping.enable | — | — |
| `search-option-programs-librewolf-darwindefaultsid-a904b3b6` | programs.librewolf.darwinDefaultsId | Declarative example for NixOS option programs.librewolf.darwinDefaultsId | — | — |
| `search-option-programs-librewolf-enable-6d88f167` | programs.librewolf.enable | Declarative example for NixOS option programs.librewolf.enable | — | — |
| `search-option-programs-lieer-enable-68e72001` | programs.lieer.enable | Declarative example for NixOS option programs.lieer.enable | — | — |
| `search-option-programs-localsend-enable-0dd27314` | programs.localsend.enable | Declarative example for NixOS option programs.localsend.enable | — | — |
| `search-option-programs-localsend-openfirewall-4041a383` | programs.localsend.openFirewall | Declarative example for NixOS option programs.localsend.openFirewall | — | — |
| `search-option-programs-looking-glass-client-enable-92a79fe1` | programs.looking-glass-client.enable | Declarative example for NixOS option programs.looking-glass-client.enable | — | — |
| `search-option-programs-lsd-enable-22d4f5a2` | programs.lsd.enable | Declarative example for NixOS option programs.lsd.enable | — | — |
| `search-option-programs-lsd-enablebashintegration-364b18fb` | programs.lsd.enableBashIntegration | Declarative example for NixOS option programs.lsd.enableBashIntegration | — | — |
| `search-option-programs-lsd-enablefishintegration-6a222e4f` | programs.lsd.enableFishIntegration | Declarative example for NixOS option programs.lsd.enableFishIntegration | — | — |
| `search-option-programs-lsd-enablezshintegration-41bf8411` | programs.lsd.enableZshIntegration | Declarative example for NixOS option programs.lsd.enableZshIntegration | — | — |
| `search-option-programs-lutris-defaultwinepackage-e1b88d1a` | programs.lutris.defaultWinePackage | Declarative example for NixOS option programs.lutris.defaultWinePackage | — | — |
| `search-option-programs-lutris-enable-9247c369` | programs.lutris.enable | Declarative example for NixOS option programs.lutris.enable | — | — |
| `search-option-programs-lutris-protonpackages-8bcb78ed` | programs.lutris.protonPackages | Declarative example for NixOS option programs.lutris.protonPackages | — | — |
| `search-option-programs-lutris-steampackage-844dc474` | programs.lutris.steamPackage | Declarative example for NixOS option programs.lutris.steamPackage | — | — |
| `search-option-programs-lutris-winepackages-7220b928` | programs.lutris.winePackages | Declarative example for NixOS option programs.lutris.winePackages | — | — |
| `search-option-programs-macchina-enable-5d6e72cc` | programs.macchina.enable | Declarative example for NixOS option programs.macchina.enable | — | — |
| `search-option-programs-macchina-settings-interface-821a446b` | programs.macchina.settings.interface | Declarative example for NixOS option programs.macchina.settings.interface | — | — |
| `search-option-programs-macchina-settings-theme-3a355288` | programs.macchina.settings.theme | Declarative example for NixOS option programs.macchina.settings.theme | — | — |
| `search-option-programs-man-man-db-enable-816897bb` | programs.man.man-db.enable | Declarative example for NixOS option programs.man.man-db.enable | — | — |
| `search-option-programs-man-mandoc-enable-2ef029af` | programs.man.mandoc.enable | Declarative example for NixOS option programs.man.mandoc.enable | — | — |
| `search-option-programs-mangohud-enable-44eb59b1` | programs.mangohud.enable | Declarative example for NixOS option programs.mangohud.enable | — | — |
| `search-option-programs-mangowc-enable-a9c31852` | programs.mangowc.enable | Declarative example for NixOS option programs.mangowc.enable | — | — |
| `search-option-programs-matplotlib-enable-3d3a9172` | programs.matplotlib.enable | Declarative example for NixOS option programs.matplotlib.enable | — | — |
| `search-option-programs-mbsync-enable-6c401501` | programs.mbsync.enable | Declarative example for NixOS option programs.mbsync.enable | — | — |
| `search-option-programs-mc-enable-59a96d5b` | programs.mc.enable | Declarative example for NixOS option programs.mc.enable | — | — |
| `search-option-programs-mcfly-enable-75e90329` | programs.mcfly.enable | Declarative example for NixOS option programs.mcfly.enable | — | — |
| `search-option-programs-mcfly-enablebashintegration-9cb5f643` | programs.mcfly.enableBashIntegration | Declarative example for NixOS option programs.mcfly.enableBashIntegration | — | — |
| `search-option-programs-mcfly-enablefishintegration-97e4512d` | programs.mcfly.enableFishIntegration | Declarative example for NixOS option programs.mcfly.enableFishIntegration | — | — |
| `search-option-programs-mcfly-enablezshintegration-aa74ec17` | programs.mcfly.enableZshIntegration | Declarative example for NixOS option programs.mcfly.enableZshIntegration | — | — |
| `search-option-programs-mcfly-fzf-enable-661077db` | programs.mcfly.fzf.enable | Declarative example for NixOS option programs.mcfly.fzf.enable | — | — |
| `search-option-programs-mcp-enable-92fa2adb` | programs.mcp.enable | Declarative example for NixOS option programs.mcp.enable | — | — |
| `search-option-programs-mdevctl-enable-d34ff1de` | programs.mdevctl.enable | Declarative example for NixOS option programs.mdevctl.enable | — | — |
| `search-option-programs-meli-enable-94aea7cf` | programs.meli.enable | Declarative example for NixOS option programs.meli.enable | — | — |
| `search-option-programs-mepo-enable-acc13826` | programs.mepo.enable | Declarative example for NixOS option programs.mepo.enable | — | — |
| `search-option-programs-mercurial-enable-5c66ad3b` | programs.mercurial.enable | Declarative example for NixOS option programs.mercurial.enable | — | — |
| `search-option-programs-mergiraf-enable-c9bf1e0c` | programs.mergiraf.enable | Declarative example for NixOS option programs.mergiraf.enable | — | — |
| `search-option-programs-micro-enable-8de228b8` | programs.micro.enable | Declarative example for NixOS option programs.micro.enable | — | — |
| `search-option-programs-mininet-enable-d336fac9` | programs.mininet.enable | Declarative example for NixOS option programs.mininet.enable | — | — |
| `search-option-programs-minipro-enable-5485e00a` | programs.minipro.enable | Declarative example for NixOS option programs.minipro.enable | — | — |
| `search-option-programs-miriway-enable-35d4941e` | programs.miriway.enable | Declarative example for NixOS option programs.miriway.enable | — | — |
| `search-option-programs-mise-enable-5539b735` | programs.mise.enable | Declarative example for NixOS option programs.mise.enable | — | — |
| `search-option-programs-mise-enablebashintegration-d9d63bec` | programs.mise.enableBashIntegration | Declarative example for NixOS option programs.mise.enableBashIntegration | — | — |
| `search-option-programs-mise-enablefishintegration-fc2fed8b` | programs.mise.enableFishIntegration | Declarative example for NixOS option programs.mise.enableFishIntegration | — | — |
| `search-option-programs-mise-enablenushellintegration-9481dee3` | programs.mise.enableNushellIntegration | Declarative example for NixOS option programs.mise.enableNushellIntegration | — | — |
| `search-option-programs-mise-enablezshintegration-58e20886` | programs.mise.enableZshIntegration | Declarative example for NixOS option programs.mise.enableZshIntegration | — | — |
| `search-option-programs-mistral-vibe-enable-20bbb280` | programs.mistral-vibe.enable | Declarative example for NixOS option programs.mistral-vibe.enable | — | — |
| `search-option-programs-mods-enable-856900af` | programs.mods.enable | Declarative example for NixOS option programs.mods.enable | — | — |
| `search-option-programs-mods-enablebashintegration-9117f4a9` | programs.mods.enableBashIntegration | Declarative example for NixOS option programs.mods.enableBashIntegration | — | — |
| `search-option-programs-mods-enablefishintegration-2acf1f79` | programs.mods.enableFishIntegration | Declarative example for NixOS option programs.mods.enableFishIntegration | — | — |
| `search-option-programs-mods-enablezshintegration-91f65046` | programs.mods.enableZshIntegration | Declarative example for NixOS option programs.mods.enableZshIntegration | — | — |
| `search-option-programs-mosh-enable-f9080015` | programs.mosh.enable | Declarative example for NixOS option programs.mosh.enable | — | — |
| `search-option-programs-mosh-openfirewall-b889c2b2` | programs.mosh.openFirewall | Declarative example for NixOS option programs.mosh.openFirewall | — | — |
| `search-option-programs-mosh-withutempter-c172b7ef` | programs.mosh.withUtempter | Declarative example for NixOS option programs.mosh.withUtempter | — | — |
| `search-option-programs-mouse-actions-enable-d7ebc16d` | programs.mouse-actions.enable | Declarative example for NixOS option programs.mouse-actions.enable | — | — |
| `search-option-programs-mpv-enable-f0573b2e` | programs.mpv.enable | Declarative example for NixOS option programs.mpv.enable | — | — |
| `search-option-programs-mpvpaper-enable-4cdc7745` | programs.mpvpaper.enable | Declarative example for NixOS option programs.mpvpaper.enable | — | — |
| `search-option-programs-mr-enable-6459ff7f` | programs.mr.enable | Declarative example for NixOS option programs.mr.enable | — | — |
| `search-option-programs-msmtp-enable-17dfc6ab` | programs.msmtp.enable | Declarative example for NixOS option programs.msmtp.enable | — | — |
| `search-option-programs-mu-enable-256046d1` | programs.mu.enable | Declarative example for NixOS option programs.mu.enable | — | — |
| `search-option-programs-mu-home-37e36f64` | programs.mu.home | Declarative example for NixOS option programs.mu.home | — | — |
| `search-option-programs-mujmap-enable-d206692c` | programs.mujmap.enable | Declarative example for NixOS option programs.mujmap.enable | — | — |
| `search-option-programs-mullvad-vpn-enable-b5171a9f` | programs.mullvad-vpn.enable | Declarative example for NixOS option programs.mullvad-vpn.enable | — | — |
| `search-option-programs-mypy-enable-a9c69251` | programs.mypy.enable | Declarative example for NixOS option programs.mypy.enable | — | — |
| `search-option-programs-nano-enable-da7c1dc4` | programs.nano.enable | Declarative example for NixOS option programs.nano.enable | — | — |
| `search-option-programs-nautilus-open-any-terminal-enable-d2043d23` | programs.nautilus-open-any-terminal.enable | Declarative example for NixOS option programs.nautilus-open-any-terminal.enable | — | — |
| `search-option-programs-navi-enable-177afa97` | programs.navi.enable | Declarative example for NixOS option programs.navi.enable | — | — |
| `search-option-programs-navi-enablebashintegration-8be51839` | programs.navi.enableBashIntegration | Declarative example for NixOS option programs.navi.enableBashIntegration | — | — |
| `search-option-programs-navi-enablefishintegration-e4cf0bf0` | programs.navi.enableFishIntegration | Declarative example for NixOS option programs.navi.enableFishIntegration | — | — |
| `search-option-programs-navi-enablezshintegration-ce746471` | programs.navi.enableZshIntegration | Declarative example for NixOS option programs.navi.enableZshIntegration | — | — |
| `search-option-programs-nbd-enable-1aba5065` | programs.nbd.enable | Declarative example for NixOS option programs.nbd.enable | — | — |
| `search-option-programs-ncmpcpp-enable-3335c13c` | programs.ncmpcpp.enable | Declarative example for NixOS option programs.ncmpcpp.enable | — | — |
| `search-option-programs-ncmpcpp-mpdmusicdir-942a998a` | programs.ncmpcpp.mpdMusicDir | Declarative example for NixOS option programs.ncmpcpp.mpdMusicDir | — | — |
| `search-option-programs-ncspot-enable-41a1e4c9` | programs.ncspot.enable | Declarative example for NixOS option programs.ncspot.enable | — | — |
| `search-option-programs-ne-enable-4ae98137` | programs.ne.enable | Declarative example for NixOS option programs.ne.enable | — | — |
| `search-option-programs-neomutt-changefolderwhensourcingaccount-0ed93657` | programs.neomutt.changeFolderWhenSourcingAccount | Declarative example for NixOS option programs.neomutt.changeFolderWhenSourcingAccount | — | — |
| `search-option-programs-neomutt-checkstatsinterval-6091088c` | programs.neomutt.checkStatsInterval | Declarative example for NixOS option programs.neomutt.checkStatsInterval | — | — |
| `search-option-programs-neomutt-enable-ad73c776` | programs.neomutt.enable | Declarative example for NixOS option programs.neomutt.enable | — | — |
| `search-option-programs-neomutt-sidebar-enable-770797af` | programs.neomutt.sidebar.enable | Declarative example for NixOS option programs.neomutt.sidebar.enable | — | — |
| `search-option-programs-neomutt-sourceprimaryaccount-51798727` | programs.neomutt.sourcePrimaryAccount | Declarative example for NixOS option programs.neomutt.sourcePrimaryAccount | — | — |
| `search-option-programs-neovide-enable-d2cfbcfd` | programs.neovide.enable | Declarative example for NixOS option programs.neovide.enable | — | — |
| `search-option-programs-neovim-coc-enable-c7507892` | programs.neovim.coc.enable | Declarative example for NixOS option programs.neovim.coc.enable | — | — |
| `search-option-programs-neovim-enable-ea1cc361` | programs.neovim.enable | Declarative example for NixOS option programs.neovim.enable | — | — |
| `search-option-programs-newsboat-autofetcharticles-enable-1bb04d6a` | programs.newsboat.autoFetchArticles.enable | Declarative example for NixOS option programs.newsboat.autoFetchArticles.enable | — | — |
| `search-option-programs-newsboat-autofetcharticles-oncalendar-b8cdaa1b` | programs.newsboat.autoFetchArticles.onCalendar | Declarative example for NixOS option programs.newsboat.autoFetchArticles.onCalendar | — | — |
| `search-option-programs-newsboat-autovacuum-enable-f7570ce4` | programs.newsboat.autoVacuum.enable | Declarative example for NixOS option programs.newsboat.autoVacuum.enable | — | — |
| `search-option-programs-newsboat-autovacuum-oncalendar-cea4a05c` | programs.newsboat.autoVacuum.onCalendar | Declarative example for NixOS option programs.newsboat.autoVacuum.onCalendar | — | — |
| `search-option-programs-newsboat-enable-27baaeaf` | programs.newsboat.enable | Declarative example for NixOS option programs.newsboat.enable | — | — |
| `search-option-programs-nexttrace-enable-0f9a8ef9` | programs.nexttrace.enable | Declarative example for NixOS option programs.nexttrace.enable | — | — |
| `search-option-programs-nh-clean-enable-88441f13` | programs.nh.clean.enable | Declarative example for NixOS option programs.nh.clean.enable | — | — |
| `search-option-programs-nh-clean-extraargs-825f02bf` | programs.nh.clean.extraArgs | Declarative example for NixOS option programs.nh.clean.extraArgs | — | — |
| `search-option-programs-nh-enable-6cfd5d55` | programs.nh.enable | Declarative example for NixOS option programs.nh.enable | — | — |
| `search-option-programs-nheko-enable-b1ecea68` | programs.nheko.enable | Declarative example for NixOS option programs.nheko.enable | — | — |
| `search-option-programs-niri-enable-1c6b65f3` | programs.niri.enable | Declarative example for NixOS option programs.niri.enable | — | — |
| `search-option-programs-niri-usenautilus-9467b60e` | programs.niri.useNautilus | Declarative example for NixOS option programs.niri.useNautilus | — | — |
| `search-option-programs-nix-index-enablebashintegration-a80bc19b` | programs.nix-index.enableBashIntegration | Declarative example for NixOS option programs.nix-index.enableBashIntegration | — | — |
| `search-option-programs-nix-index-enablefishintegration-5f3483ac` | programs.nix-index.enableFishIntegration | Declarative example for NixOS option programs.nix-index.enableFishIntegration | — | — |
| `search-option-programs-nix-index-enablenushellintegration-0797a0f2` | programs.nix-index.enableNushellIntegration | Declarative example for NixOS option programs.nix-index.enableNushellIntegration | — | — |
| `search-option-programs-nix-index-enablezshintegration-07b56079` | programs.nix-index.enableZshIntegration | Declarative example for NixOS option programs.nix-index.enableZshIntegration | — | — |
| `search-option-programs-nix-init-enable-b7b59218` | programs.nix-init.enable | Declarative example for NixOS option programs.nix-init.enable | — | — |
| `search-option-programs-nix-ld-enable-d272a7db` | programs.nix-ld.enable | Declarative example for NixOS option programs.nix-ld.enable | — | — |
| `search-option-programs-nix-required-mounts-enable-943cd034` | programs.nix-required-mounts.enable | Declarative example for NixOS option programs.nix-required-mounts.enable | — | — |
| `search-option-programs-nix-required-mounts-presets-nvidia-gpu-enable-36c0f305` | programs.nix-required-mounts.presets.nvidia-gpu.enable | Declarative example for NixOS option programs.nix-required-mounts.presets.nvidia-gpu.enable | — | — |
| `search-option-programs-nix-required-mounts-presets-zluda-enable-05b2cbc5` | programs.nix-required-mounts.presets.zluda.enable | Declarative example for NixOS option programs.nix-required-mounts.presets.zluda.enable | — | — |
| `search-option-programs-nix-search-tv-enable-e29b4feb` | programs.nix-search-tv.enable | Declarative example for NixOS option programs.nix-search-tv.enable | — | — |
| `search-option-programs-nix-search-tv-enabletelevisionintegration-3cba28bf` | programs.nix-search-tv.enableTelevisionIntegration | Declarative example for NixOS option programs.nix-search-tv.enableTelevisionIntegration | — | — |
| `search-option-programs-nix-your-shell-enable-b7983a3f` | programs.nix-your-shell.enable | Declarative example for NixOS option programs.nix-your-shell.enable | — | — |
| `search-option-programs-nix-your-shell-enablefishintegration-a6e0f82e` | programs.nix-your-shell.enableFishIntegration | Declarative example for NixOS option programs.nix-your-shell.enableFishIntegration | — | — |
| `search-option-programs-nix-your-shell-enablenushellintegration-20f7c5d4` | programs.nix-your-shell.enableNushellIntegration | Declarative example for NixOS option programs.nix-your-shell.enableNushellIntegration | — | — |
| `search-option-programs-nix-your-shell-enablezshintegration-fa2e2ad5` | programs.nix-your-shell.enableZshIntegration | Declarative example for NixOS option programs.nix-your-shell.enableZshIntegration | — | — |
| `search-option-programs-nix-your-shell-nix-output-monitor-enable-8e4d1d30` | programs.nix-your-shell.nix-output-monitor.enable | Declarative example for NixOS option programs.nix-your-shell.nix-output-monitor.enable | — | — |
| `search-option-programs-nixbit-enable-773505fe` | programs.nixbit.enable | Declarative example for NixOS option programs.nixbit.enable | — | — |
| `search-option-programs-nixbit-forceautostart-5ed28855` | programs.nixbit.forceAutostart | Declarative example for NixOS option programs.nixbit.forceAutostart | — | — |
| `search-option-programs-nm-applet-enable-629c1071` | programs.nm-applet.enable | Declarative example for NixOS option programs.nm-applet.enable | — | — |
| `search-option-programs-nncp-enable-f8725add` | programs.nncp.enable | Declarative example for NixOS option programs.nncp.enable | — | — |
| `search-option-programs-nnn-enable-a95a9e54` | programs.nnn.enable | Declarative example for NixOS option programs.nnn.enable | — | — |
| `search-option-programs-nnn-enablebashintegration-585aa821` | programs.nnn.enableBashIntegration | Declarative example for NixOS option programs.nnn.enableBashIntegration | — | — |
| `search-option-programs-nnn-enablefishintegration-2239e15b` | programs.nnn.enableFishIntegration | Declarative example for NixOS option programs.nnn.enableFishIntegration | — | — |
| `search-option-programs-nnn-enablezshintegration-e0186903` | programs.nnn.enableZshIntegration | Declarative example for NixOS option programs.nnn.enableZshIntegration | — | — |
| `search-option-programs-nnn-quitcd-455ab286` | programs.nnn.quitcd | Declarative example for NixOS option programs.nnn.quitcd | — | — |
| `search-option-programs-noisetorch-enable-8495adae` | programs.noisetorch.enable | Declarative example for NixOS option programs.noisetorch.enable | — | — |
| `search-option-programs-nom-enable-ffcee6ac` | programs.nom.enable | Declarative example for NixOS option programs.nom.enable | — | — |
| `search-option-programs-noti-enable-c2c7d21d` | programs.noti.enable | Declarative example for NixOS option programs.noti.enable | — | — |
| `search-option-programs-notmuch-enable-fc331da4` | programs.notmuch.enable | Declarative example for NixOS option programs.notmuch.enable | — | — |
| `search-option-programs-notmuch-hooks-prenew-3cd81deb` | programs.notmuch.hooks.preNew | Declarative example for NixOS option programs.notmuch.hooks.preNew | — | — |
| `search-option-programs-npm-enable-3cd5da92` | programs.npm.enable | Declarative example for NixOS option programs.npm.enable | — | — |
| `search-option-programs-ns-usbloader-enable-15c01e0f` | programs.ns-usbloader.enable | Declarative example for NixOS option programs.ns-usbloader.enable | — | — |
| `search-option-programs-numbat-enable-2640b326` | programs.numbat.enable | Declarative example for NixOS option programs.numbat.enable | — | — |
| `search-option-programs-nushell-enable-6c5ecd62` | programs.nushell.enable | Declarative example for NixOS option programs.nushell.enable | — | — |
| `search-option-programs-nvchecker-enable-7985acc3` | programs.nvchecker.enable | Declarative example for NixOS option programs.nvchecker.enable | — | — |
| `search-option-programs-nxdumpclient-enable-b9e43f83` | programs.nxdumpclient.enable | Declarative example for NixOS option programs.nxdumpclient.enable | — | — |
| `search-option-programs-nyxt-enable-584b126a` | programs.nyxt.enable | Declarative example for NixOS option programs.nyxt.enable | — | — |
| `search-option-programs-obs-studio-enable-f5471979` | programs.obs-studio.enable | Declarative example for NixOS option programs.obs-studio.enable | — | — |
| `search-option-programs-obsidian-enable-b1bf6a58` | programs.obsidian.enable | Declarative example for NixOS option programs.obsidian.enable | — | — |
| `search-option-programs-oddjobd-enable-fe58f6ed` | programs.oddjobd.enable | Declarative example for NixOS option programs.oddjobd.enable | — | — |
| `search-option-programs-offlineimap-enable-aeca48ff` | programs.offlineimap.enable | Declarative example for NixOS option programs.offlineimap.enable | — | — |
| `search-option-programs-oh-my-posh-enable-24a6ccb6` | programs.oh-my-posh.enable | Declarative example for NixOS option programs.oh-my-posh.enable | — | — |
| `search-option-programs-oh-my-posh-enablebashintegration-c98884c3` | programs.oh-my-posh.enableBashIntegration | Declarative example for NixOS option programs.oh-my-posh.enableBashIntegration | — | — |
| `search-option-programs-oh-my-posh-enablefishintegration-f7e2dd68` | programs.oh-my-posh.enableFishIntegration | Declarative example for NixOS option programs.oh-my-posh.enableFishIntegration | — | — |
| `search-option-programs-oh-my-posh-enablenushellintegration-bd1c49ee` | programs.oh-my-posh.enableNushellIntegration | Declarative example for NixOS option programs.oh-my-posh.enableNushellIntegration | — | — |
| `search-option-programs-oh-my-posh-enablezshintegration-f8e73bfa` | programs.oh-my-posh.enableZshIntegration | Declarative example for NixOS option programs.oh-my-posh.enableZshIntegration | — | — |
| `search-option-programs-onagre-enable-d39b413b` | programs.onagre.enable | Declarative example for NixOS option programs.onagre.enable | — | — |
| `search-option-programs-onedrive-enable-3f46b649` | programs.onedrive.enable | Declarative example for NixOS option programs.onedrive.enable | — | — |
| `insecure-exceptions` | Insecure package exception list (empty) | Insecure package exception list (empty) | — | — |
| `unfree` | Allow unfree packages | Allow unfree packages | — | — |
| `soltros-packages` | Soltros package overlay | Soltros package overlay | — | soltros-nixpkgs |
| `search-package--010editor-e75be887` | _010editor | Package _010editor from the NixOS package index | — | — |
| `search-package--0x-915a5143` | _0x | Package _0x from the NixOS package index | — | — |
| `search-package--0xffff-867dfc5f` | _0xffff | Package _0xffff from the NixOS package index | — | — |
| `search-package--0xpropo-6d90b7ac` | _0xpropo | Package _0xpropo from the NixOS package index | — | — |
| `search-package--0xproto-9cdcbd3d` | _0xproto | Package _0xproto from the NixOS package index | — | — |
| `search-package--1fps-e08ec223` | _1fps | Package _1fps from the NixOS package index | — | — |
| `search-package--1oom-6fed069c` | _1oom | Package _1oom from the NixOS package index | — | — |
| `search-package--1password-cli-f28aaecc` | _1password-cli | Package _1password-cli from the NixOS package index | — | — |
| `search-package--1password-gui-1d11a04a` | _1password-gui | Package _1password-gui from the NixOS package index | — | — |
| `search-package--1password-gui-beta-15b8ae92` | _1password-gui-beta | Package _1password-gui-beta from the NixOS package index | — | — |
| `search-package--2048-in-terminal-6f1e4f1c` | _2048-in-terminal | Package _2048-in-terminal from the NixOS package index | — | — |
| `search-package--20kly-ccfd67d4` | _20kly | Package _20kly from the NixOS package index | — | — |
| `search-package--2bwm-9f32a5aa` | _2bwm | Package _2bwm from the NixOS package index | — | — |
| `search-package--2ship2harkinian-9fbc30b9` | _2ship2harkinian | Package _2ship2harkinian from the NixOS package index | — | — |
| `search-package--3270font-d32fca46` | _3270font | Package _3270font from the NixOS package index | — | — |
| `search-package--389-ds-base-74029868` | _389-ds-base | Package _389-ds-base from the NixOS package index | — | — |
| `search-package--3cpio-c1b3547d` | _3cpio | Package _3cpio from the NixOS package index | — | — |
| `search-package--3llo-ed021ee7` | _3llo | Package _3llo from the NixOS package index | — | — |
| `search-package--3mux-44292e0e` | _3mux | Package _3mux from the NixOS package index | — | — |
| `search-package--3proxy-fa9ba8b0` | _3proxy | Package _3proxy from the NixOS package index | — | — |
| `search-package--4d-minesweeper-58ca3ace` | _4d-minesweeper | Package _4d-minesweeper from the NixOS package index | — | — |
| `search-package--4th-4fdcdc50` | _4th | Package _4th from the NixOS package index | — | — |
| `search-package--4ti2-47182e6c` | _4ti2 | Package _4ti2 from the NixOS package index | — | — |
| `search-package--64gram-d6bb26a2` | _64gram | Package _64gram from the NixOS package index | — | — |
| `search-package--64tass-27da1e10` | _64tass | Package _64tass from the NixOS package index | — | — |
| `search-package--6tunnel-03b3a0b0` | _6tunnel | Package _6tunnel from the NixOS package index | — | — |
| `search-package--7-segment-font-0e39456d` | _7-segment-font | Package _7-segment-font from the NixOS package index | — | — |
| `search-package--7kaa-68603710` | _7kaa | Package _7kaa from the NixOS package index | — | — |
| `search-package--7z2hashcat-4ebfa4b6` | _7z2hashcat | Package _7z2hashcat from the NixOS package index | — | — |
| `search-package--7zip-zstd-ba3015f8` | _7zip-zstd | Package _7zip-zstd from the NixOS package index | — | — |
| `search-package--7zip-zstd-rar-cd8c5f36` | _7zip-zstd-rar | Package _7zip-zstd-rar from the NixOS package index | — | — |
| `search-package--7zz-4e0a54b2` | _7zz | Package _7zz from the NixOS package index | — | — |
| `search-package--7zz-rar-c3221ed6` | _7zz-rar | Package _7zz-rar from the NixOS package index | — | — |
| `search-package--86box-135e60cf` | _86box | Package _86box from the NixOS package index | — | — |
| `search-package--86box-with-roms-4d22da8e` | _86box-with-roms | Package _86box-with-roms from the NixOS package index | — | — |
| `search-package--90secondportraits-d4121cf5` | _90secondportraits | Package _90secondportraits from the NixOS package index | — | — |
| `search-package--915resolution-cec4c2b6` | _915resolution | Package _915resolution from the NixOS package index | — | — |
| `search-package--9base-fe9c1a42` | _9base | Package _9base from the NixOS package index | — | — |
| `search-package--9menu-7f56d78b` | _9menu | Package _9menu from the NixOS package index | — | — |
| `search-package--9pfs-aa82cb49` | _9pfs | Package _9pfs from the NixOS package index | — | — |
| `search-package--9ptls-530004a7` | _9ptls | Package _9ptls from the NixOS package index | — | — |
| `search-package-a-keys-path-1756d20d` | a-keys-path | Package a-keys-path from the NixOS package index | — | — |
| `search-package-a2jmidid-2ecb6bbd` | a2jmidid | Package a2jmidid from the NixOS package index | — | — |
| `search-package-a2ps-e21af346` | a2ps | Package a2ps from the NixOS package index | — | — |
| `search-package-a4-21440dba` | a4 | Package a4 from the NixOS package index | — | — |
| `search-package-a52dec-8c898057` | a52dec | Package a52dec from the NixOS package index | — | — |
| `search-package-aaa-7e240de7` | aaa | Package aaa from the NixOS package index | — | — |
| `search-package-aaaaxy-1f9968dd` | aaaaxy | Package aaaaxy from the NixOS package index | — | — |
| `search-package-aab-40b904fd` | aab | Package aab from the NixOS package index | — | — |
| `search-package-aacgain-ae64e04e` | aacgain | Package aacgain from the NixOS package index | — | — |
| `search-package-aactivator-295f7023` | aactivator | Package aactivator from the NixOS package index | — | — |
| `search-package-aalib-a7d75c2c` | aalib | Package aalib from the NixOS package index | — | — |
| `search-package-aaphoto-7468c577` | aaphoto | Package aaphoto from the NixOS package index | — | — |
| `search-package-aapt-901b0fea` | aapt | Package aapt from the NixOS package index | — | — |
| `search-package-aarch64-esr-decoder-9182ce1b` | aarch64-esr-decoder | Package aarch64-esr-decoder from the NixOS package index | — | — |
| `search-package-aardvark-dns-b1c16b40` | aardvark-dns | Package aardvark-dns from the NixOS package index | — | — |
| `search-package-aasvg-eb638ce4` | aasvg | Package aasvg from the NixOS package index | — | — |
| `search-package-aasvg-rs-533a305b` | aasvg-rs | Package aasvg-rs from the NixOS package index | — | — |
| `search-package-aaxtomp3-037ee322` | aaxtomp3 | Package aaxtomp3 from the NixOS package index | — | — |
| `search-package-ab-av1-c5518bb9` | ab-av1 | Package ab-av1 from the NixOS package index | — | — |
| `search-package-aba-4d5eccf9` | aba | Package aba from the NixOS package index | — | — |
| `search-package-abaddon-9f0d1e9e` | abaddon | Package abaddon from the NixOS package index | — | — |
| `search-package-abbaye-des-morts-a8530062` | abbaye-des-morts | Package abbaye-des-morts from the NixOS package index | — | — |
| `search-package-abc-verifier-fa7d7033` | abc-verifier | Package abc-verifier from the NixOS package index | — | — |
| `search-package-abcde-03de6c57` | abcde | Package abcde from the NixOS package index | — | — |
| `search-package-abcl-65bc6fe1` | abcl | Package abcl from the NixOS package index | — | — |
| `search-package-abcm2ps-54186e99` | abcm2ps | Package abcm2ps from the NixOS package index | — | — |
| `search-package-abcmidi-4c11c808` | abcmidi | Package abcmidi from the NixOS package index | — | — |
| `search-package-abctl-80bff843` | abctl | Package abctl from the NixOS package index | — | — |
| `search-package-abduco-40c73f1f` | abduco | Package abduco from the NixOS package index | — | — |
| `search-package-abella-c8888026` | abella | Package abella from the NixOS package index | — | — |
| `search-package-abi-compliance-checker-efc89373` | abi-compliance-checker | Package abi-compliance-checker from the NixOS package index | — | — |
| `search-package-abi-dumper-d975b501` | abi-dumper | Package abi-dumper from the NixOS package index | — | — |
| `search-package-abiword-5ae03fc2` | abiword | Package abiword from the NixOS package index | — | — |
| `search-package-ablog-47dcb4af` | ablog | Package ablog from the NixOS package index | — | — |
| `search-package-abook-abd3c3e6` | abook | Package abook from the NixOS package index | — | — |
| `search-package-abootimg-c9b1547f` | abootimg | Package abootimg from the NixOS package index | — | — |
| `search-package-above-9fbb3974` | above | Package above from the NixOS package index | — | — |
| `search-package-abpoa-87d3a658` | abpoa | Package abpoa from the NixOS package index | — | — |
| `search-package-abracadabra-0b8c31dd` | abracadabra | Package abracadabra from the NixOS package index | — | — |
| `search-package-abseil-cpp-202103-fdeb158f` | abseil-cpp_202103 | Package abseil-cpp_202103 from the NixOS package index | — | — |
| `search-package-abseil-cpp-202401-1173dbbf` | abseil-cpp_202401 | Package abseil-cpp_202401 from the NixOS package index | — | — |
| `search-package-abseil-cpp-202407-f8094fac` | abseil-cpp_202407 | Package abseil-cpp_202407 from the NixOS package index | — | — |
| `search-package-abseil-cpp-202505-4db2790a` | abseil-cpp_202505 | Package abseil-cpp_202505 from the NixOS package index | — | — |
| `search-package-abseil-cpp-202508-ec55d368` | abseil-cpp_202508 | Package abseil-cpp_202508 from the NixOS package index | — | — |
| `search-package-abseil-cpp-202601-84d70804` | abseil-cpp_202601 | Package abseil-cpp_202601 from the NixOS package index | — | — |
| `search-package-abseil-cpp-47a97497` | abseil-cpp | Package abseil-cpp from the NixOS package index | — | — |
| `search-package-absolute-da4dbfbc` | absolute | Package absolute from the NixOS package index | — | — |
| `search-package-abuild-a6b65175` | abuild | Package abuild from the NixOS package index | — | — |
| `search-package-abuse-39ca1c87` | abuse | Package abuse from the NixOS package index | — | — |
| `search-package-ac-library-8ec1be11` | ac-library | Package ac-library from the NixOS package index | — | — |
| `search-package-acc-5e942a22` | acc | Package acc from the NixOS package index | — | — |
| `search-package-accelergy-7ce62589` | accelergy | Package accelergy from the NixOS package index | — | — |
| `search-package-accerciser-1499e931` | accerciser | Package accerciser from the NixOS package index | — | — |
| `search-package-accountsservice-caf25acc` | accountsservice | Package accountsservice from the NixOS package index | — | — |
| `search-package-acct-aba92a8c` | acct | Package acct from the NixOS package index | — | — |
| `search-package-accuraterip-checksum-ee5aef21` | accuraterip-checksum | Package accuraterip-checksum from the NixOS package index | — | — |
| `search-package-ace-d86caede` | ace | Package ace from the NixOS package index | — | — |
| `search-package-ace-of-penguins-8ad345ca` | ace-of-penguins | Package ace-of-penguins from the NixOS package index | — | — |
| `search-package-aces-container-8aff4f08` | aces-container | Package aces-container from the NixOS package index | — | — |
| `search-package-acgtk-9ea827b4` | acgtk | Package acgtk from the NixOS package index | — | — |
| `search-package-ack-f9f79172` | ack | Package ack from the NixOS package index | — | — |
| `search-package-acl-8dc13da4` | acl | Package acl from the NixOS package index | — | — |
| `search-package-acl2-919246ee` | acl2 | Package acl2 from the NixOS package index | — | — |
| `search-package-acl2-minimal-c98fb7b4` | acl2-minimal | Package acl2-minimal from the NixOS package index | — | — |
| `search-package-acli-9dd2ef5d` | acli | Package acli from the NixOS package index | — | — |
| `search-package-acltoolkit-34be67d9` | acltoolkit | Package acltoolkit from the NixOS package index | — | — |
| `search-package-acme-293abb6b` | acme | Package acme from the NixOS package index | — | — |
| `search-package-acme-client-9989dc41` | acme-client | Package acme-client from the NixOS package index | — | — |
| `search-package-acme-dns-8c5b5c20` | acme-dns | Package acme-dns from the NixOS package index | — | — |
| `search-package-acme-sh-bda9b74a` | acme-sh | Package acme-sh from the NixOS package index | — | — |
| `search-package-acorns-ebce5c68` | acorns | Package acorns from the NixOS package index | — | — |
| `search-package-acpi-bbde8cad` | acpi | Package acpi from the NixOS package index | — | — |
| `search-package-acpic-793a6c94` | acpic | Package acpic from the NixOS package index | — | — |
| `search-package-acpica-tools-48476bf4` | acpica-tools | Package acpica-tools from the NixOS package index | — | — |
| `search-package-acpid-cd88ff8a` | acpid | Package acpid from the NixOS package index | — | — |
| `search-package-acpidump-all-bd2d7dc2` | acpidump-all | Package acpidump-all from the NixOS package index | — | — |
| `search-package-acpilight-38bba7a8` | acpilight | Package acpilight from the NixOS package index | — | — |
| `search-package-acpitool-eb52fd98` | acpitool | Package acpitool from the NixOS package index | — | — |
| `search-package-acquire-657d3c77` | acquire | Package acquire from the NixOS package index | — | — |
| `search-package-acr-2c7b4973` | acr | Package acr from the NixOS package index | — | — |
| `search-package-acr-cli-a285de46` | acr-cli | Package acr-cli from the NixOS package index | — | — |
| `search-package-acsccid-bc9ada94` | acsccid | Package acsccid from the NixOS package index | — | — |
| `search-package-act-76f3b5a7` | act | Package act from the NixOS package index | — | — |
| `search-package-act3-f2258f5e` | act3 | Package act3 from the NixOS package index | — | — |
| `search-package-actdiag-ff8beab6` | actdiag | Package actdiag from the NixOS package index | — | — |
| `search-package-action-validator-3af0ddad` | action-validator | Package action-validator from the NixOS package index | — | — |
| `search-package-actiona-c60f0733` | actiona | Package actiona from the NixOS package index | — | — |
| `search-package-actionlint-134e6c21` | actionlint | Package actionlint from the NixOS package index | — | — |
| `search-package-activate-linux-9286d8ec` | activate-linux | Package activate-linux from the NixOS package index | — | — |
| `search-package-activemq-022dfc31` | activemq | Package activemq from the NixOS package index | — | — |
| `search-package-activitywatch-397b7686` | activitywatch | Package activitywatch from the NixOS package index | — | — |
| `search-package-actkbd-cdbd9913` | actkbd | Package actkbd from the NixOS package index | — | — |
| `search-package-actool-a45f7e75` | actool | Package actool from the NixOS package index | — | — |
| `search-package-actual-server-0925f041` | actual-server | Package actual-server from the NixOS package index | — | — |
| `search-package-ad-4aeb195c` | ad | Package ad from the NixOS package index | — | — |
| `search-package-ad-ldap-enum-bc2bf44c` | ad-ldap-enum | Package ad-ldap-enum from the NixOS package index | — | — |
| `search-package-ad-miner-995029ab` | ad-miner | Package ad-miner from the NixOS package index | — | — |
| `search-package-ada-e4ea294c` | ada | Package ada from the NixOS package index | — | — |
| `search-package-adafruit-ampy-dbddca3b` | adafruit-ampy | Package adafruit-ampy from the NixOS package index | — | — |
| `search-package-adafruit-nrfutil-1d9e04bc` | adafruit-nrfutil | Package adafruit-nrfutil from the NixOS package index | — | — |
| `search-package-adalanche-72559fe9` | adalanche | Package adalanche from the NixOS package index | — | — |
| `search-package-adapta-backgrounds-b095f26f` | adapta-backgrounds | Package adapta-backgrounds from the NixOS package index | — | — |
| `search-package-adapta-gtk-theme-b48a0f1f` | adapta-gtk-theme | Package adapta-gtk-theme from the NixOS package index | — | — |
| `search-package-adapta-kde-theme-f9a250e9` | adapta-kde-theme | Package adapta-kde-theme from the NixOS package index | — | — |
| `search-package-adaptagrams-8a81bf67` | adaptagrams | Package adaptagrams from the NixOS package index | — | — |
| `search-package-adaptivecpp-0e788ee5` | adaptivecpp | Package adaptivecpp from the NixOS package index | — | — |
| `search-package-adaptivecppwithcuda-b02ee6fd` | adaptivecppWithCuda | Package adaptivecppWithCuda from the NixOS package index | — | — |
| `search-package-adaptivecppwithrocm-7af6ef75` | adaptivecppWithRocm | Package adaptivecppWithRocm from the NixOS package index | — | — |
| `search-package-adb-sync-f80c1831` | adb-sync | Package adb-sync from the NixOS package index | — | — |
| `search-package-adbfs-rootless-5ea58e53` | adbfs-rootless | Package adbfs-rootless from the NixOS package index | — | — |
| `search-package-adbtuifm-4131d0d6` | adbtuifm | Package adbtuifm from the NixOS package index | — | — |
| `search-package-adcli-91691339` | adcli | Package adcli from the NixOS package index | — | — |
| `search-package-adcskiller-73cf251a` | adcskiller | Package adcskiller from the NixOS package index | — | — |
| `search-package-add-determinism-cd152ddd` | add-determinism | Package add-determinism from the NixOS package index | — | — |
| `search-package-addic7ed-cli-009ab529` | addic7ed-cli | Package addic7ed-cli from the NixOS package index | — | — |
| `search-package-addlicense-6ca5bd55` | addlicense | Package addlicense from the NixOS package index | — | — |
| `search-package-addr-book-combine-9cae1e3f` | addr-book-combine | Package addr-book-combine from the NixOS package index | — | — |
| `search-package-addwater-04fc4d18` | addwater | Package addwater from the NixOS package index | — | — |
| `search-package-adementary-theme-3c121e68` | adementary-theme | Package adementary-theme from the NixOS package index | — | — |
| `search-package-adenum-01269624` | adenum | Package adenum from the NixOS package index | — | — |
| `search-package-adept-bdc04d26` | adept | Package adept from the NixOS package index | — | — |
| `search-package-adguardhome-140902ed` | adguardhome | Package adguardhome from the NixOS package index | — | — |
| `search-package-adguardian-a1a683f7` | adguardian | Package adguardian from the NixOS package index | — | — |
| `search-package-adi1090x-plymouth-themes-1767e79b` | adi1090x-plymouth-themes | Package adi1090x-plymouth-themes from the NixOS package index | — | — |
| `search-package-adidnsdump-8d8fddf8` | adidnsdump | Package adidnsdump from the NixOS package index | — | — |
| `search-package-adif-multitool-60263b60` | adif-multitool | Package adif-multitool from the NixOS package index | — | — |
| `search-package-adios2-86aa039c` | adios2 | Package adios2 from the NixOS package index | — | — |
| `search-package-adl-036925c6` | adl | Package adl from the NixOS package index | — | — |
| `search-package-adlplug-4610ae03` | adlplug | Package adlplug from the NixOS package index | — | — |
| `search-package-adminer-653caf8b` | adminer | Package adminer from the NixOS package index | — | — |
| `search-package-adminerevo-7f76e956` | adminerevo | Package adminerevo from the NixOS package index | — | — |
| `search-package-adminneo-5622f85e` | adminneo | Package adminneo from the NixOS package index | — | — |
| `search-package-adms-14a6cd61` | adms | Package adms from the NixOS package index | — | — |
| `search-package-adns-bf8f92bd` | adns | Package adns from the NixOS package index | — | — |
| `search-package-adolc-b51d358e` | adolc | Package adolc from the NixOS package index | — | — |
| `search-package-adoptopenjdk-icedtea-web-f2f1ee1a` | adoptopenjdk-icedtea-web | Package adoptopenjdk-icedtea-web from the NixOS package index | — | — |
| `search-package-adr-tools-19483cea` | adr-tools | Package adr-tools from the NixOS package index | — | — |
| `search-package-adreaper-126dffc3` | adreaper | Package adreaper from the NixOS package index | — | — |
| `search-package-adrgen-d161da4c` | adrgen | Package adrgen from the NixOS package index | — | — |
| `search-package-adriconf-0308a9cc` | adriconf | Package adriconf from the NixOS package index | — | — |
| `search-package-adrs-fcd6da9a` | adrs | Package adrs from the NixOS package index | — | — |
| `search-package-adslib-c0a2ca81` | adslib | Package adslib from the NixOS package index | — | — |
| `search-package-advancecomp-cff6f000` | advancecomp | Package advancecomp from the NixOS package index | — | — |
| `search-package-advi-bb21900e` | advi | Package advi from the NixOS package index | — | — |
| `search-package-adw-bluetooth-51367a65` | adw-bluetooth | Package adw-bluetooth from the NixOS package index | — | — |
| `search-package-adw-gtk3-f00eacb5` | adw-gtk3 | Package adw-gtk3 from the NixOS package index | — | — |
| `search-package-adwaita-fonts-5c8ba022` | adwaita-fonts | Package adwaita-fonts from the NixOS package index | — | — |
| `search-package-adwaita-icon-theme-legacy-28bb47dd` | adwaita-icon-theme-legacy | Package adwaita-icon-theme-legacy from the NixOS package index | — | — |
| `search-package-adwaita-qt-3d6e7b5a` | adwaita-qt | Package adwaita-qt from the NixOS package index | — | — |
| `search-package-adwaita-qt6-a4575176` | adwaita-qt6 | Package adwaita-qt6 from the NixOS package index | — | — |
| `search-package-adwsteamgtk-fbb467e0` | adwsteamgtk | Package adwsteamgtk from the NixOS package index | — | — |
| `search-package-aeacus-5024623e` | aeacus | Package aeacus from the NixOS package index | — | — |
| `search-package-aefs-b4aba508` | aefs | Package aefs from the NixOS package index | — | — |
| `search-package-aegan-13cd6ef5` | aegan | Package aegan from the NixOS package index | — | — |
| `search-package-aegis-rs-2a0e0b12` | aegis-rs | Package aegis-rs from the NixOS package index | — | — |
| `search-package-aegisub-40af8685` | aegisub | Package aegisub from the NixOS package index | — | — |
| `search-package-aegyptus-7a03c9fd` | aegyptus | Package aegyptus from the NixOS package index | — | — |
| `search-package-aemu-aea161a9` | aemu | Package aemu from the NixOS package index | — | — |
| `search-package-aeolus-c83a6a7b` | aeolus | Package aeolus from the NixOS package index | — | — |
| `search-package-aeolus-stops-e15b24d4` | aeolus-stops | Package aeolus-stops from the NixOS package index | — | — |
| `search-package-aerc-7733e610` | aerc | Package aerc from the NixOS package index | — | — |
| `search-package-aerogramme-7a1c16b4` | aerogramme | Package aerogramme from the NixOS package index | — | — |
| `search-package-aeron-55f642e7` | aeron | Package aeron from the NixOS package index | — | — |
| `search-package-aeron-cpp-89d67c01` | aeron-cpp | Package aeron-cpp from the NixOS package index | — | — |
| `search-package-aerospace-c6670de6` | aerospace | Package aerospace from the NixOS package index | — | — |
| `search-package-aerospike-af76f2e1` | aerospike | Package aerospike from the NixOS package index | — | — |
| `search-package-aescrypt-ad2d35bf` | aescrypt | Package aescrypt from the NixOS package index | — | — |
| `search-package-aesfix-fa1d1db1` | aesfix | Package aesfix from the NixOS package index | — | — |
| `search-package-aeskeyfind-1939f78e` | aeskeyfind | Package aeskeyfind from the NixOS package index | — | — |
| `search-package-aespipe-d95185e1` | aespipe | Package aespipe from the NixOS package index | — | — |
| `search-package-aether-lv2-c0e793d1` | aether-lv2 | Package aether-lv2 from the NixOS package index | — | — |
| `search-package-aewan-19694191` | aewan | Package aewan from the NixOS package index | — | — |
| `search-package-afetch-12507d50` | afetch | Package afetch from the NixOS package index | — | — |
| `search-package-afew-b203de4c` | afew | Package afew from the NixOS package index | — | — |
| `search-package-affine-56b4f3f1` | affine | Package affine from the NixOS package index | — | — |
| `search-package-affine-bin-cec66bc6` | affine-bin | Package affine-bin from the NixOS package index | — | — |
| `search-package-afflib-db38d685` | afflib | Package afflib from the NixOS package index | — | — |
| `search-package-afio-1b48638b` | afio | Package afio from the NixOS package index | — | — |
| `search-package-aflplusplus-45db0938` | aflplusplus | Package aflplusplus from the NixOS package index | — | — |
| `search-package-afsctool-aa6c098c` | afsctool | Package afsctool from the NixOS package index | — | — |
| `search-package-aften-d6be982d` | aften | Package aften from the NixOS package index | — | — |
| `search-package-afterburn-cc17d255` | afterburn | Package afterburn from the NixOS package index | — | — |
| `search-package-afterglow-cursors-recolored-138195dc` | afterglow-cursors-recolored | Package afterglow-cursors-recolored from the NixOS package index | — | — |
| `search-package-afterstep-795538fd` | afterstep | Package afterstep from the NixOS package index | — | — |
| `search-package-afuse-63e09ed2` | afuse | Package afuse from the NixOS package index | — | — |
| `search-package-agate-8d8a7fc4` | agate | Package agate from the NixOS package index | — | — |
| `search-package-agave-d371575a` | agave | Package agave from the NixOS package index | — | — |
| `search-package-agda-0d70fae0` | agda | Package agda from the NixOS package index | — | — |
| `search-package-agdsn-zsh-config-66c7952f` | agdsn-zsh-config | Package agdsn-zsh-config from the NixOS package index | — | — |
| `search-package-age-5dc56b9a` | age | Package age from the NixOS package index | — | — |
| `search-package-age-plugin-1p-25930ae8` | age-plugin-1p | Package age-plugin-1p from the NixOS package index | — | — |
| `search-package-age-plugin-fido2-hmac-4455f051` | age-plugin-fido2-hmac | Package age-plugin-fido2-hmac from the NixOS package index | — | — |
| `search-package-age-plugin-fido2prf-1965e7c7` | age-plugin-fido2prf | Package age-plugin-fido2prf from the NixOS package index | — | — |
| `search-package-age-plugin-ledger-2c8a5444` | age-plugin-ledger | Package age-plugin-ledger from the NixOS package index | — | — |
| `search-package-age-plugin-openpgp-card-b65a8843` | age-plugin-openpgp-card | Package age-plugin-openpgp-card from the NixOS package index | — | — |
| `search-package-age-plugin-se-038d22f8` | age-plugin-se | Package age-plugin-se from the NixOS package index | — | — |
| `search-package-age-plugin-sss-4deb7fee` | age-plugin-sss | Package age-plugin-sss from the NixOS package index | — | — |
| `search-package-age-plugin-tpm-5fcf1146` | age-plugin-tpm | Package age-plugin-tpm from the NixOS package index | — | — |
| `search-package-age-plugin-yubikey-6b48d055` | age-plugin-yubikey | Package age-plugin-yubikey from the NixOS package index | — | — |
| `search-package-agebox-e58c20af` | agebox | Package agebox from the NixOS package index | — | — |
| `search-package-agedu-0a2ab6b4` | agedu | Package agedu from the NixOS package index | — | — |
| `search-package-agenda-dafd5013` | agenda | Package agenda from the NixOS package index | — | — |
| `search-package-agenix-cli-db10cb28` | agenix-cli | Package agenix-cli from the NixOS package index | — | — |
| `search-package-agent-browser-40d1cb43` | agent-browser | Package agent-browser from the NixOS package index | — | — |
| `search-package-agg-df785a4e` | agg | Package agg from the NixOS package index | — | — |
| `search-package-aggregate6-fad873d9` | aggregate6 | Package aggregate6 from the NixOS package index | — | — |
| `search-package-agi-66c16757` | agi | Package agi from the NixOS package index | — | — |
| `search-package-agkozak-zsh-prompt-ff498553` | agkozak-zsh-prompt | Package agkozak-zsh-prompt from the NixOS package index | — | — |
| `search-package-agneyastra-b83745b4` | agneyastra | Package agneyastra from the NixOS package index | — | — |
| `search-package-agnos-fe2038d4` | agnos | Package agnos from the NixOS package index | — | — |
| `search-package-agola-79dd58c0` | agola | Package agola from the NixOS package index | — | — |
| `search-package-agorakit-60663df8` | agorakit | Package agorakit from the NixOS package index | — | — |
| `search-package-ags-1-d32be83b` | ags_1 | Package ags_1 from the NixOS package index | — | — |
| `search-package-ags-33535431` | ags | Package ags from the NixOS package index | — | — |
| `search-package-aha-35bee85a` | aha | Package aha from the NixOS package index | — | — |
| `search-package-ahcpd-fb1fb029` | ahcpd | Package ahcpd from the NixOS package index | — | — |
| `search-package-ahk-x11-7e5a5859` | ahk_x11 | Package ahk_x11 from the NixOS package index | — | — |
| `search-package-ahoviewer-2deac1b5` | ahoviewer | Package ahoviewer from the NixOS package index | — | — |
| `search-package-ahoy-f1fdf788` | ahoy | Package ahoy from the NixOS package index | — | — |
| `search-package-aiac-7dea2075` | aiac | Package aiac from the NixOS package index | — | — |
| `search-package-aichat-1968a62f` | aichat | Package aichat from the NixOS package index | — | — |
| `search-package-aide-d4fbaef3` | aide | Package aide from the NixOS package index | — | — |
| `search-package-aider-chat-408a6a3a` | aider-chat | Package aider-chat from the NixOS package index | — | — |
| `search-package-aider-chat-full-11e89643` | aider-chat-full | Package aider-chat-full from the NixOS package index | — | — |
| `search-package-aider-chat-with-bedrock-c5d05780` | aider-chat-with-bedrock | Package aider-chat-with-bedrock from the NixOS package index | — | — |
| `search-package-aider-chat-with-browser-71dfd9d2` | aider-chat-with-browser | Package aider-chat-with-browser from the NixOS package index | — | — |
| `search-package-aider-chat-with-help-8b5cf74d` | aider-chat-with-help | Package aider-chat-with-help from the NixOS package index | — | — |
| `search-package-aider-chat-with-playwright-443197b2` | aider-chat-with-playwright | Package aider-chat-with-playwright from the NixOS package index | — | — |
| `search-package-aiger-fa237eaa` | aiger | Package aiger from the NixOS package index | — | — |
| `search-package-aiken-e58da060` | aiken | Package aiken from the NixOS package index | — | — |
| `search-package-aileron-19dbeda1` | aileron | Package aileron from the NixOS package index | — | — |
| `search-package-ain-bf4db86a` | ain | Package ain from the NixOS package index | — | — |
| `search-package-aioblescan-e1a6263f` | aioblescan | Package aioblescan from the NixOS package index | — | — |
| `search-package-aiodnsbrute-f6b642ba` | aiodnsbrute | Package aiodnsbrute from the NixOS package index | — | — |
| `search-package-air-d1d9b935` | air | Package air from the NixOS package index | — | — |
| `search-package-air-formatter-30f768c5` | air-formatter | Package air-formatter from the NixOS package index | — | — |
| `search-package-airbuddy-ea827e12` | airbuddy | Package airbuddy from the NixOS package index | — | — |
| `search-package-aircrack-ng-f875ca01` | aircrack-ng | Package aircrack-ng from the NixOS package index | — | — |
| `search-package-airdrop-cli-cac6179f` | airdrop-cli | Package airdrop-cli from the NixOS package index | — | — |
| `search-package-airgeddon-33a27b19` | airgeddon | Package airgeddon from the NixOS package index | — | — |
| `search-package-airgorah-16614458` | airgorah | Package airgorah from the NixOS package index | — | — |
| `search-package-airlift-6843bb2d` | airlift | Package airlift from the NixOS package index | — | — |
| `search-package-airscan-d5efc290` | airscan | Package airscan from the NixOS package index | — | — |
| `search-package-airshipper-2f1fb37c` | airshipper | Package airshipper from the NixOS package index | — | — |
| `search-package-airsonic-317f16f1` | airsonic | Package airsonic from the NixOS package index | — | — |
| `search-package-airspy-6ad7e32d` | airspy | Package airspy from the NixOS package index | — | — |
| `search-package-airspyhf-31adaced` | airspyhf | Package airspyhf from the NixOS package index | — | — |
| `search-package-airstrike-4d7677f0` | airstrike | Package airstrike from the NixOS package index | — | — |
| `search-package-airtame-172c5833` | airtame | Package airtame from the NixOS package index | — | — |
| `search-package-airwave-8397ec3f` | airwave | Package airwave from the NixOS package index | — | — |
| `search-package-airwin2rack-d3c24044` | airwin2rack | Package airwin2rack from the NixOS package index | — | — |
| `search-package-airwindows-4622c9f9` | airwindows | Package airwindows from the NixOS package index | — | — |
| `search-package-airwindows-lv2-962cbf20` | airwindows-lv2 | Package airwindows-lv2 from the NixOS package index | — | — |
| `search-package-aisleriot-bb3859a6` | aisleriot | Package aisleriot from the NixOS package index | — | — |
| `search-package-aitrack-cd7f6f7d` | aitrack | Package aitrack from the NixOS package index | — | — |
| `search-package-aixlog-f469b8ab` | aixlog | Package aixlog from the NixOS package index | — | — |
| `search-package-aj-snapshot-edd9dc03` | aj-snapshot | Package aj-snapshot from the NixOS package index | — | — |
| `search-package-aja-desktop-software-22986cc0` | aja-desktop-software | Package aja-desktop-software from the NixOS package index | — | — |
| `search-package-akira-unstable-b158208f` | akira-unstable | Package akira-unstable from the NixOS package index | — | — |
| `search-package-akkadian-712b3785` | akkadian | Package akkadian from the NixOS package index | — | — |
| `search-package-akkoma-admin-fe-f54ffae7` | akkoma-admin-fe | Package akkoma-admin-fe from the NixOS package index | — | — |
| `search-package-akkoma-bbe4f3e5` | akkoma | Package akkoma from the NixOS package index | — | — |
| `search-package-akkoma-fe-40b603c3` | akkoma-fe | Package akkoma-fe from the NixOS package index | — | — |
| `search-package-akku-e7361048` | akku | Package akku from the NixOS package index | — | — |
| `search-package-aks-mcp-server-71297f55` | aks-mcp-server | Package aks-mcp-server from the NixOS package index | — | — |
| `search-package-alac-e5289fcb` | alac | Package alac from the NixOS package index | — | — |
| `search-package-alacarte-276c3da5` | alacarte | Package alacarte from the NixOS package index | — | — |
| `search-package-alacritty-2fccd7e6` | alacritty | Package alacritty from the NixOS package index | — | — |
| `search-package-alacritty-graphics-609b66c4` | alacritty-graphics | Package alacritty-graphics from the NixOS package index | — | — |
| `search-package-alacritty-theme-b57c3db8` | alacritty-theme | Package alacritty-theme from the NixOS package index | — | — |
| `search-package-alan-2-05d0da0c` | alan_2 | Package alan_2 from the NixOS package index | — | — |
| `search-package-alan-91e38e63` | alan | Package alan from the NixOS package index | — | — |
| `search-package-alarm-clock-applet-b7c580aa` | alarm-clock-applet | Package alarm-clock-applet from the NixOS package index | — | — |
| `search-package-albatross-d13519a3` | albatross | Package albatross from the NixOS package index | — | — |
| `search-package-albedo-de8b22b7` | albedo | Package albedo from the NixOS package index | — | — |
| `search-package-albert-7aa129f6` | albert | Package albert from the NixOS package index | — | — |
| `search-package-albyhub-911b452c` | albyhub | Package albyhub from the NixOS package index | — | — |
| `search-package-alcarin-tengwar-6394a548` | alcarin-tengwar | Package alcarin-tengwar from the NixOS package index | — | — |
| `search-package-alchemy-b076be4b` | alchemy | Package alchemy from the NixOS package index | — | — |
| `search-package-alcom-75687290` | alcom | Package alcom from the NixOS package index | — | — |
| `search-package-alcove-b19dd55f` | alcove | Package alcove from the NixOS package index | — | — |
| `search-package-alda-93d6d877` | alda | Package alda from the NixOS package index | — | — |
| `search-package-aldente-e50d6ed5` | aldente | Package aldente from the NixOS package index | — | — |
| `search-package-aldo-1c89c0f7` | aldo | Package aldo from the NixOS package index | — | — |
| `search-package-alegreya-a3a0a0c2` | alegreya | Package alegreya from the NixOS package index | — | — |
| `search-package-alegreya-sans-c4d66a06` | alegreya-sans | Package alegreya-sans from the NixOS package index | — | — |
| `search-package-alejandra-2c9ff691` | alejandra | Package alejandra from the NixOS package index | — | — |
| `search-package-alembic-f0358935` | alembic | Package alembic from the NixOS package index | — | — |
| `search-package-aleo-fonts-36b05723` | aleo-fonts | Package aleo-fonts from the NixOS package index | — | — |
| `search-package-alephone-apotheosis-x-aa547d9f` | alephone-apotheosis-x | Package alephone-apotheosis-x from the NixOS package index | — | — |
| `search-package-alephone-durandal-8dc4448a` | alephone-durandal | Package alephone-durandal from the NixOS package index | — | — |
| `search-package-alephone-eternal-9a353f49` | alephone-eternal | Package alephone-eternal from the NixOS package index | — | — |
| `search-package-alephone-evil-23d43ef4` | alephone-evil | Package alephone-evil from the NixOS package index | — | — |
| `search-package-alephone-f01188d7` | alephone | Package alephone from the NixOS package index | — | — |
| `search-package-alephone-infinity-98b8a865` | alephone-infinity | Package alephone-infinity from the NixOS package index | — | — |
| `search-package-alephone-marathon-82de47ed` | alephone-marathon | Package alephone-marathon from the NixOS package index | — | — |
| `search-package-alephone-pathways-into-darkness-663faa0c` | alephone-pathways-into-darkness | Package alephone-pathways-into-darkness from the NixOS package index | — | — |
| `search-package-alephone-pheonix-1060be28` | alephone-pheonix | Package alephone-pheonix from the NixOS package index | — | — |
| `search-package-alephone-red-cb2ff426` | alephone-red | Package alephone-red from the NixOS package index | — | — |
| `search-package-alephone-rubicon-x-961db979` | alephone-rubicon-x | Package alephone-rubicon-x from the NixOS package index | — | — |
| `search-package-alephone-yuge-e8980dda` | alephone-yuge | Package alephone-yuge from the NixOS package index | — | — |
| `search-package-alerta-00ba8067` | alerta | Package alerta from the NixOS package index | — | — |
| `search-package-alerta-server-cad3db56` | alerta-server | Package alerta-server from the NixOS package index | — | — |
| `search-package-alertmanager-gotify-bridge-5b264d83` | alertmanager-gotify-bridge | Package alertmanager-gotify-bridge from the NixOS package index | — | — |
| `search-package-alertmanager-irc-relay-a9178195` | alertmanager-irc-relay | Package alertmanager-irc-relay from the NixOS package index | — | — |
| `search-package-alertmanager-ntfy-131962d1` | alertmanager-ntfy | Package alertmanager-ntfy from the NixOS package index | — | — |
| `search-package-alertmanager-webhook-logger-52199309` | alertmanager-webhook-logger | Package alertmanager-webhook-logger from the NixOS package index | — | — |
| `search-package-alex-60c6d277` | alex | Package alex from the NixOS package index | — | — |
| `search-package-alexandria-fa0ecc8b` | alexandria | Package alexandria from the NixOS package index | — | — |
| `search-package-alfaview-8e52ce73` | alfaview | Package alfaview from the NixOS package index | — | — |
| `search-package-alfis-7108d0b6` | alfis | Package alfis from the NixOS package index | — | — |
| `search-package-alfis-nogui-0de159b1` | alfis-nogui | Package alfis-nogui from the NixOS package index | — | — |
| `search-package-alfred-4cae7681` | alfred | Package alfred from the NixOS package index | — | — |
| `search-package-algia-6e4eaae7` | algia | Package algia from the NixOS package index | — | — |
| `search-package-alglib-21700cb7` | alglib | Package alglib from the NixOS package index | — | — |
| `search-package-algol68g-a157991d` | algol68g | Package algol68g from the NixOS package index | — | — |
| `search-package-algolia-cli-6f6d91a1` | algolia-cli | Package algolia-cli from the NixOS package index | — | — |
| `search-package-ali-b42a6d93` | ali | Package ali from the NixOS package index | — | — |
| `search-package-aliae-2c81755a` | aliae | Package aliae from the NixOS package index | — | — |
| `search-package-alibuild-10d2d4fc` | alibuild | Package alibuild from the NixOS package index | — | — |
| `search-package-alice-522b276a` | alice | Package alice from the NixOS package index | — | — |
| `search-package-alice-lg-65939748` | alice-lg | Package alice-lg from the NixOS package index | — | — |
| `search-package-alice-tools-2becf15a` | alice-tools | Package alice-tools from the NixOS package index | — | — |
| `search-package-alice-tools-qt5-7e2db515` | alice-tools-qt5 | Package alice-tools-qt5 from the NixOS package index | — | — |
| `search-package-alice-tools-qt6-0d13e5f1` | alice-tools-qt6 | Package alice-tools-qt6 from the NixOS package index | — | — |
| `search-package-alienarena-4f3760e8` | alienarena | Package alienarena from the NixOS package index | — | — |
| `search-package-aligator-347eb28c` | aligator | Package aligator from the NixOS package index | — | — |
| `search-package-align-ae21c64a` | align | Package align from the NixOS package index | — | — |
| `search-package-alioth-3db76ff6` | alioth | Package alioth from the NixOS package index | — | — |
| `search-package-alire-61bd07cb` | alire | Package alire from the NixOS package index | — | — |
| `search-package-alist-4405bf27` | alist | Package alist from the NixOS package index | — | — |
| `search-package-alisthelper-ed8e7ce5` | alisthelper | Package alisthelper from the NixOS package index | — | — |
| `search-package-alistral-5f78c124` | alistral | Package alistral from the NixOS package index | — | — |
| `search-package-alive2-d65471f6` | alive2 | Package alive2 from the NixOS package index | — | — |
| `search-package-aliyun-cli-638b81cb` | aliyun-cli | Package aliyun-cli from the NixOS package index | — | — |
| `search-package-aliyunpan-4055fb37` | aliyunpan | Package aliyunpan from the NixOS package index | — | — |
| `search-package-alkalami-087ebab3` | alkalami | Package alkalami from the NixOS package index | — | — |
| `search-package-alkimia-dfe9f627` | alkimia | Package alkimia from the NixOS package index | — | — |
| `search-package-all-the-package-names-c033df39` | all-the-package-names | Package all-the-package-names from the NixOS package index | — | — |
| `search-package-allegro-f9ece221` | allegro | Package allegro from the NixOS package index | — | — |
| `search-package-allegro4-2d329a3e` | allegro4 | Package allegro4 from the NixOS package index | — | — |
| `search-package-allegro5-74e3a78f` | allegro5 | Package allegro5 from the NixOS package index | — | — |
| `search-package-alliance-b73730cf` | alliance | Package alliance from the NixOS package index | — | — |
| `search-package-allmark-babede38` | allmark | Package allmark from the NixOS package index | — | — |
| `search-package-alloy-8d809cba` | alloy | Package alloy from the NixOS package index | — | — |
| `search-package-alloy5-6c52722e` | alloy5 | Package alloy5 from the NixOS package index | — | — |
| `search-package-alloy6-f05f75e0` | alloy6 | Package alloy6 from the NixOS package index | — | — |
| `search-package-allure-81f4b06f` | allure | Package allure from the NixOS package index | — | — |
| `search-package-almanah-ba70a814` | almanah | Package almanah from the NixOS package index | — | — |
| `search-package-almo-677d0ddb` | almo | Package almo from the NixOS package index | — | — |
| `search-package-almonds-5b14dcd9` | almonds | Package almonds from the NixOS package index | — | — |
| `search-package-alock-ec72e92b` | alock | Package alock from the NixOS package index | — | — |
| `search-package-alot-83c60dad` | alot | Package alot from the NixOS package index | — | — |
| `search-package-alp-20c272f1` | alp | Package alp from the NixOS package index | — | — |
| `search-package-alpaca-8e715bf0` | alpaca | Package alpaca from the NixOS package index | — | — |
| `search-package-alpaca-proxy-4c4429cc` | alpaca-proxy | Package alpaca-proxy from the NixOS package index | — | — |
| `search-package-alpine-0d34076f` | alpine | Package alpine from the NixOS package index | — | — |
| `search-package-alpine-make-rootfs-b2dd5e1f` | alpine-make-rootfs | Package alpine-make-rootfs from the NixOS package index | — | — |
| `search-package-alpine-make-vm-image-6a71f762` | alpine-make-vm-image | Package alpine-make-vm-image from the NixOS package index | — | — |
| `search-package-alpnpass-e6629137` | alpnpass | Package alpnpass from the NixOS package index | — | — |
| `search-package-alps-47b7e5d5` | alps | Package alps from the NixOS package index | — | — |
| `search-package-alsa-firmware-05a18a43` | alsa-firmware | Package alsa-firmware from the NixOS package index | — | — |
| `search-package-alsa-lib-f7e8b776` | alsa-lib | Package alsa-lib from the NixOS package index | — | — |
| `search-package-alsa-lib-with-plugins-fa4ee42d` | alsa-lib-with-plugins | Package alsa-lib-with-plugins from the NixOS package index | — | — |
| `search-package-alsa-oss-f9d0f8ce` | alsa-oss | Package alsa-oss from the NixOS package index | — | — |
| `search-package-alsa-plugins-cd7037e7` | alsa-plugins | Package alsa-plugins from the NixOS package index | — | — |
| `search-package-alsa-scarlett-gui-704dcbfb` | alsa-scarlett-gui | Package alsa-scarlett-gui from the NixOS package index | — | — |
| `search-package-alsa-tools-1dff2761` | alsa-tools | Package alsa-tools from the NixOS package index | — | — |
| `search-package-alsa-topology-conf-f6cdccb7` | alsa-topology-conf | Package alsa-topology-conf from the NixOS package index | — | — |
| `search-package-alsa-ucm-conf-2b8a5e49` | alsa-ucm-conf | Package alsa-ucm-conf from the NixOS package index | — | — |
| `search-package-alsa-ucm-conf-asahi-b7ce3422` | alsa-ucm-conf-asahi | Package alsa-ucm-conf-asahi from the NixOS package index | — | — |
| `search-package-alsa-utils-9ecba1fb` | alsa-utils | Package alsa-utils from the NixOS package index | — | — |
| `search-package-alsa-utils-nhlt-019744bf` | alsa-utils-nhlt | Package alsa-utils-nhlt from the NixOS package index | — | — |
| `search-package-alsaequal-7689a1cc` | alsaequal | Package alsaequal from the NixOS package index | — | — |
| `search-package-alt-ergo-e74fbd01` | alt-ergo | Package alt-ergo from the NixOS package index | — | — |
| `search-package-alt-ergo-free-be7ae91f` | alt-ergo-free | Package alt-ergo-free from the NixOS package index | — | — |
| `search-package-alt-tab-macos-6cc7d844` | alt-tab-macos | Package alt-tab-macos from the NixOS package index | — | — |
| `search-package-altair-c3421722` | altair | Package altair from the NixOS package index | — | — |
| `search-package-altdns-b4e8a4d7` | altdns | Package altdns from the NixOS package index | — | — |
| `search-package-altermime-eb6a29cb` | altermime | Package altermime from the NixOS package index | — | — |
| `search-package-alterware-launcher-9b14955a` | alterware-launcher | Package alterware-launcher from the NixOS package index | — | — |
| `search-package-alterx-0bb43100` | alterx | Package alterx from the NixOS package index | — | — |
| `search-package-althttpd-00cb8fa8` | althttpd | Package althttpd from the NixOS package index | — | — |
| `search-package-altserver-linux-985f7538` | altserver-linux | Package altserver-linux from the NixOS package index | — | — |
| `search-package-alttab-dd2ab706` | alttab | Package alttab from the NixOS package index | — | — |
| `search-package-alttpr-opentracker-19494861` | alttpr-opentracker | Package alttpr-opentracker from the NixOS package index | — | — |
| `search-package-altus-e7af728f` | altus | Package altus from the NixOS package index | — | — |
| `search-package-alure-861c4550` | alure | Package alure from the NixOS package index | — | — |
| `search-package-alure2-3556b0e7` | alure2 | Package alure2 from the NixOS package index | — | — |
| `search-package-alvr-4672e5c6` | alvr | Package alvr from the NixOS package index | — | — |
| `search-package-am2rlauncher-dcb90cde` | am2rlauncher | Package am2rlauncher from the NixOS package index | — | — |
| `search-package-amarok-ffb18040` | amarok | Package amarok from the NixOS package index | — | — |
| `search-package-amass-3ff32d5f` | amass | Package amass from the NixOS package index | — | — |
| `search-package-amazon-cloudwatch-agent-5e24df43` | amazon-cloudwatch-agent | Package amazon-cloudwatch-agent from the NixOS package index | — | — |
| `search-package-amazon-ec2-net-utils-a237d1d9` | amazon-ec2-net-utils | Package amazon-ec2-net-utils from the NixOS package index | — | — |
| `search-package-amazon-ec2-utils-378a7799` | amazon-ec2-utils | Package amazon-ec2-utils from the NixOS package index | — | — |
| `search-package-amazon-ecr-credential-helper-a26d40f1` | amazon-ecr-credential-helper | Package amazon-ecr-credential-helper from the NixOS package index | — | — |
| `search-package-amazon-q-cli-893dfe6e` | amazon-q-cli | Package amazon-q-cli from the NixOS package index | — | — |
| `search-package-amazon-ssm-agent-af57f83b` | amazon-ssm-agent | Package amazon-ssm-agent from the NixOS package index | — | — |
| `search-package-amb-plugins-8bd67411` | amb-plugins | Package amb-plugins from the NixOS package index | — | — |
| `search-package-amber-ef4bfd1e` | amber | Package amber from the NixOS package index | — | — |
| `search-package-amber-lang-6bebebf5` | amber-lang | Package amber-lang from the NixOS package index | — | — |
| `search-package-amber-secret-6d80b276` | amber-secret | Package amber-secret from the NixOS package index | — | — |
| `search-package-amber-theme-1e75d7b2` | amber-theme | Package amber-theme from the NixOS package index | — | — |
| `search-package-amberol-007b8c2e` | amberol | Package amberol from the NixOS package index | — | — |
| `search-package-amd-blis-720e1281` | amd-blis | Package amd-blis from the NixOS package index | — | — |
| `search-package-amd-debug-tools-7941baf9` | amd-debug-tools | Package amd-debug-tools from the NixOS package index | — | — |
| `search-package-amd-libflame-0ea6224e` | amd-libflame | Package amd-libflame from the NixOS package index | — | — |
| `search-package-amd-ucodegen-064818ee` | amd-ucodegen | Package amd-ucodegen from the NixOS package index | — | — |
| `search-package-amdctl-89c93193` | amdctl | Package amdctl from the NixOS package index | — | — |
| `search-package-amdenc-0ec81ede` | amdenc | Package amdenc from the NixOS package index | — | — |
| `search-package-amdfwtool-51002dbf` | amdfwtool | Package amdfwtool from the NixOS package index | — | — |
| `search-package-amdgpu-top-1cf84c84` | amdgpu_top | Package amdgpu_top from the NixOS package index | — | — |
| `search-package-ameba-a6a4be4e` | ameba | Package ameba from the NixOS package index | — | — |
| `search-package-ameba-ls-951aecf1` | ameba-ls | Package ameba-ls from the NixOS package index | — | — |
| `search-package-amf-bf20be8c` | amf | Package amf from the NixOS package index | — | — |
| `search-package-amf-headers-1ff7ddc5` | amf-headers | Package amf-headers from the NixOS package index | — | — |
| `search-package-amfora-d3aa0b93` | amfora | Package amfora from the NixOS package index | — | — |
| `search-package-amiberry-e628e6c4` | amiberry | Package amiberry from the NixOS package index | — | — |
| `search-package-amidst-9e8f056b` | amidst | Package amidst from the NixOS package index | — | — |
| `search-package-amiri-e758bc1d` | amiri | Package amiri from the NixOS package index | — | — |
| `search-package-aml-d7f246a6` | aml | Package aml from the NixOS package index | — | — |
| `search-package-ammonite-2-12-89a49d63` | ammonite_2_12 | Package ammonite_2_12 from the NixOS package index | — | — |
| `search-package-ammonite-2-13-23890645` | ammonite_2_13 | Package ammonite_2_13 from the NixOS package index | — | — |
| `search-package-ammonite-3-3-fcfa5b99` | ammonite_3_3 | Package ammonite_3_3 from the NixOS package index | — | — |
| `search-package-ammonite-a0dcc004` | ammonite | Package ammonite from the NixOS package index | — | — |
| `search-package-amnezia-vpn-bc7d2e5c` | amnezia-vpn | Package amnezia-vpn from the NixOS package index | — | — |
| `search-package-amnezia-vpn-bin-197ce25f` | amnezia-vpn-bin | Package amnezia-vpn-bin from the NixOS package index | — | — |
| `search-package-amneziawg-go-d8902ac0` | amneziawg-go | Package amneziawg-go from the NixOS package index | — | — |
| `search-package-amneziawg-tools-063b2d59` | amneziawg-tools | Package amneziawg-tools from the NixOS package index | — | — |
| `search-package-amoco-153ac18c` | amoco | Package amoco from the NixOS package index | — | — |
| `search-package-amoeba-ae1fce2e` | amoeba | Package amoeba from the NixOS package index | — | — |
| `search-package-amoeba-data-2bf9ab0f` | amoeba-data | Package amoeba-data from the NixOS package index | — | — |
| `search-package-fabric-a010de5c` | Fabric | Package Fabric from the NixOS package index | — | — |
| `search-package-ovmf-52280e88` | OVMF | Package OVMF from the NixOS package index | — | — |
| `search-package-ovmf-cloud-hypervisor-bc528540` | OVMF-cloud-hypervisor | Package OVMF-cloud-hypervisor from the NixOS package index | — | — |
| `search-package-ovmf-xen-b7a62614` | OVMF-xen | Package OVMF-xen from the NixOS package index | — | — |
| `search-package-ovmffull-3df1ee65` | OVMFFull | Package OVMFFull from the NixOS package index | — | — |
| `search-package-r-06576556` | R | Package R from the NixOS package index | — | — |
| `search-package-sdl-534d4095` | SDL | Package SDL from the NixOS package index | — | — |
| `search-package-sdl-audiolib-ab3f79f6` | SDL_audiolib | Package SDL_audiolib from the NixOS package index | — | — |
| `search-package-sdl-compat-62330a0a` | SDL_compat | Package SDL_compat from the NixOS package index | — | — |
| `search-package-sdl-gfx-4d9c24df` | SDL_gfx | Package SDL_gfx from the NixOS package index | — | — |
| `search-package-sdl-image-17eed4fc` | SDL_image | Package SDL_image from the NixOS package index | — | — |
| `search-package-sdl-mixer-7050fe4e` | SDL_mixer | Package SDL_mixer from the NixOS package index | — | — |
| `search-package-sdl-net-fd190f2d` | SDL_net | Package SDL_net from the NixOS package index | — | — |
| `search-package-sdl-pango-39c54759` | SDL_Pango | Package SDL_Pango from the NixOS package index | — | — |
| `search-package-sdl-sixel-3e58cefb` | SDL_sixel | Package SDL_sixel from the NixOS package index | — | — |
| `search-package-sdl-sound-582c2085` | SDL_sound | Package SDL_sound from the NixOS package index | — | — |
| `search-package-sdl-stretch-5d623cef` | SDL_stretch | Package SDL_stretch from the NixOS package index | — | — |
| `search-package-sdl-ttf-ee5279ef` | SDL_ttf | Package SDL_ttf from the NixOS package index | — | — |
| `search-package-sdl2-47b24915` | SDL2 | Package SDL2 from the NixOS package index | — | — |
| `search-package-sdl2-gfx-bffb943b` | SDL2_gfx | Package SDL2_gfx from the NixOS package index | — | — |
| `search-package-sdl2-image-753f28ad` | SDL2_image | Package SDL2_image from the NixOS package index | — | — |
| `search-package-sdl2-mixer-5d03a6e5` | SDL2_mixer | Package SDL2_mixer from the NixOS package index | — | — |
| `search-package-sdl2-net-def2c659` | SDL2_net | Package SDL2_net from the NixOS package index | — | — |
| `search-package-sdl2-pango-34f4da96` | SDL2_Pango | Package SDL2_Pango from the NixOS package index | — | — |
| `search-package-sdl2-sound-c9cf3651` | SDL2_sound | Package SDL2_sound from the NixOS package index | — | — |
| `search-package-sdl2-ttf-10792aaf` | SDL2_ttf | Package SDL2_ttf from the NixOS package index | — | — |
| `no-suspend` | Disable suspend and hibernation | Disable suspend and hibernation | — | — |
| `power-desktop` | Desktop performance power policy | Desktop performance power policy | — | — |
| `power-laptop` | Laptop power policy | Laptop power policy | — | — |
| `usb-stability` | Desktop USB/PCI stability workaround | Desktop USB/PCI stability workaround | — | — |
| `agenix` | Agenix secret management tools | Agenix secret management tools setting | — | — |
| `clamav` | ClamAV antivirus | ClamAV antivirus setting | — | — |
| `doas` | Doas administration | Doas administration setting | — | — |
| `fail2ban` | Fail2ban intrusion protection | Fail2ban intrusion protection setting | — | — |
| `nixos-hardened` | NixOS hardened profile | NixOS hardened profile setting | — | — |
| `opensnitch` | OpenSnitch firewall UI | OpenSnitch firewall UI setting | — | — |
| `polkit` | Polkit authorization | Polkit authorization setting | — | — |
| `sudo` | Sudo administration | Sudo administration setting | — | — |
| `sudo-passwordless-wheel` | Passwordless wheel sudo | Passwordless wheel sudo setting | — | — |
| `tpm2` | TPM2 support | TPM2 support setting | — | — |
| `apache` | Apache HTTP server | Apache HTTP server setting | — | — |
| `bind` | BIND DNS server | BIND DNS server setting | — | — |
| `caddy` | Caddy web server | Caddy web server setting | — | — |
| `grafana` | Grafana dashboards | Grafana dashboards setting | — | — |
| `home-assistant` | Home Assistant | Home Assistant setting | — | — |
| `k3s` | K3s Kubernetes distribution | K3s Kubernetes distribution setting | — | — |
| `kubernetes` | Kubernetes services | Kubernetes services setting | — | — |
| `loki` | Grafana Loki logs | Grafana Loki logs setting | — | — |
| `mosquitto` | Mosquitto MQTT broker | Mosquitto MQTT broker setting | — | — |
| `mysql` | MySQL server | MySQL server setting | — | — |
| `nextcloud` | Nextcloud server | Nextcloud server setting | — | — |
| `nfs-server` | NFS server | NFS server setting | — | — |
| `nginx` | Nginx web server | Nginx web server setting | — | — |
| `plex` | Plex media server | Plex media server setting | — | — |
| `postgresql` | PostgreSQL server | PostgreSQL server setting | — | — |
| `prometheus` | Prometheus metrics server | Prometheus metrics server setting | — | — |
| `radarr` | Radarr movie automation | Radarr movie automation setting | — | — |
| `redis` | Redis server | Redis server setting | — | — |
| `samba` | Samba file server | Samba file server setting | — | — |
| `sonarr` | Sonarr media automation | Sonarr media automation setting | — | — |
| `transmission` | Transmission torrent client | Transmission torrent client setting | — | — |
| `unbound` | Unbound validating DNS resolver | Unbound validating DNS resolver setting | — | — |
| `vaultwarden` | Vaultwarden password server | Vaultwarden password server setting | — | — |
| `jackett` | Jackett | Jackett | — | — |
| `jellyfin` | Jellyfin media server | Jellyfin media server | — | — |
| `pipewire` | PipeWire audio | PipeWire audio | — | — |
| `printing` | Printing | Printing | — | — |
| `syncthing` | Syncthing | Syncthing | user | — |
| `cli-aliases` | Modern CLI aliases for Zsh | Modern CLI aliases for Zsh | zsh, cli-tools | — |
| `fish` | Fish shell | Fish shell | user | — |
| `gpg-agent` | GnuPG SSH agent | GnuPG SSH agent | — | — |
| `rebuild-helpers` | Flake rebuild helpers | Flake rebuild helpers | zsh, nix-settings | — |
| `starship` | Starship prompt | Starship prompt | — | — |
| `zsh` | Zsh shell | Zsh shell | user | — |
| `btrbk` | Btrfs snapshot backup | Btrfs snapshot backup setting | — | — |
| `btrfs-scrub` | Weekly Btrfs scrub | Weekly Btrfs scrub | — | — |
| `encrypted-root` | Initrd encrypted root support | Initrd encrypted root support setting | — | — |
| `ext4` | Ext4 filesystem tools | Ext4 filesystem tools setting | — | — |
| `impermanence` | Impermanence filesystem helper | Impermanence filesystem helper setting | — | — |
| `lvm` | LVM2 tools and device mapper | LVM2 tools and device mapper setting | — | — |
| `memory-tuning` | Lower swappiness and cache pressure | Lower swappiness and cache pressure | — | — |
| `smartmontools` | Smartmontools disk health | Smartmontools disk health setting | — | — |
| `trim` | SSD trim | SSD trim | — | — |
| `zfs` | ZFS filesystem support | ZFS filesystem support setting | — | — |
| `zram` | ZRAM and systemd-oomd | ZRAM and systemd-oomd | — | — |
| `localization` | Timezone, locale and keyboard | Timezone, locale and keyboard | — | — |
| `nix-settings` | Nix commands and flakes | Nix commands and flakes | — | — |
| `no-docs` | Disable all documentation | Disable all documentation | — | — |
| `no-package-docs` | Disable package documentation | Disable package documentation | — | — |
| `user` | User account | User account | — | — |
| `docker` | Docker engine | Docker engine setting | — | — |
| `kvm` | KVM virtualization modules | KVM virtualization modules setting | — | — |
| `libvirt` | Libvirt and virt-manager | Libvirt and virt-manager | — | — |
| `pci-passthrough` | PCI passthrough support | PCI passthrough support setting | — | — |
| `podman` | Podman containers | Podman containers | — | — |
| `qemu` | QEMU guest tools | QEMU guest tools setting | — | — |
| `virtiofs` | VirtioFS support | VirtioFS support setting | — | — |
| `virtualbox` | VirtualBox host | VirtualBox host | user | — |
