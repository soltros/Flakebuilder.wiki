# Complete bit catalog

Every selectable configuration bit is listed below. Bits are self-contained snippets assembled into the generated flake.

| ID | Label | Description | Requires | Inputs | Evidence |
|---|---|---|---|---|---|
| `[durandal](Bits#durandal)` | Derrik’s Durandal persona and skin | Optional personal persona from nixos-config; retains its original text and paths | hermes, hermes-shared | — | catalog |
| `[hermes](Bits#hermes)` | Hermes Agent service | Hermes Agent service | — | hermes-agent | catalog |
| `[hermes-profiles](Bits#hermes-profiles)` | Hermes support, architect, builder and review profiles | Hermes support, architect, builder and review profiles | hermes, hermes-shared | — | catalog |
| `[hermes-runtime](Bits#hermes-runtime)` | Hermes runtime compatibility patch | Branch-derived Python 3.12 workaround and nix-ld libraries; needs validation against the selected Hermes revision | hermes | — | catalog |
| `[hermes-shared](Bits#hermes-shared)` | Shared Hermes CLI workspace | Shared Hermes CLI workspace | hermes, user | — | catalog |
| `[muse](Bits#muse)` | Muse Code runtime updater | Downloads the upstream installer at runtime; this bit does not pin Muse itself | user | — | catalog |
| `[console-fonts](Bits#console-fonts)` | Console fonts | Wiki-backed Console fonts setting | — | — | [Console Fonts](https://wiki.nixos.org/wiki/Console_Fonts) |
| `[cosmic-theme](Bits#cosmic-theme)` | Catppuccin COSMIC theme assets | Catppuccin COSMIC theme assets | desktop-cosmic | — | catalog |
| `[cursor-themes](Bits#cursor-themes)` | Cursor theme support | Wiki-backed Cursor theme support setting | — | — | [Cursor Themes](https://wiki.nixos.org/wiki/Cursor_Themes) |
| `[fonts](Bits#fonts)` | Desktop fonts | Desktop fonts | — | — | catalog |
| `[icons](Bits#icons)` | Papirus icons | Papirus icons | — | — | catalog |
| `[plasma-theme](Bits#plasma-theme)` | Plasma dark appearance and fonts | Plasma dark appearance and fonts | desktop-plasma, fonts, icons | — | catalog |
| `[plymouth](Bits#plymouth)` | Catppuccin Plymouth boot theme | Catppuccin Plymouth boot theme | — | — | catalog |
| `[plymouth-basic](Bits#plymouth-basic)` | Plymouth boot splash | Wiki-backed Plymouth boot splash setting | — | — | [Plymouth](https://wiki.nixos.org/wiki/Plymouth) |
| `[apps-backup](Bits#apps-backup)` | Backup and storage tools | Backup and storage tools | — | — | catalog |
| `[apps-communication](Bits#apps-communication)` | Communication apps | Communication apps | unfree | — | catalog |
| `[apps-development](Bits#apps-development)` | Development tools | Development tools | — | — | catalog |
| `[apps-media](Bits#apps-media)` | Media and graphics | Media and graphics | — | — | catalog |
| `[apps-office](Bits#apps-office)` | Office applications | Office applications | — | — | catalog |
| `[apps-personal](Bits#apps-personal)` | Additional personal applications | Additional personal applications | unfree | — | catalog |
| `[apps-terminals](Bits#apps-terminals)` | Kitty and Alacritty | Kitty and Alacritty | — | — | catalog |
| `[antigravity](Bits#antigravity)` | Antigravity applications | Antigravity applications | — | antigravity-nix | catalog |
| `[atuin](Bits#atuin)` | Atuin shell history | Wiki-backed Atuin shell history setting | — | — | [Atuin](https://wiki.nixos.org/wiki/Atuin) |
| `[calibre](Bits#calibre)` | Calibre ebook manager | Wiki-backed Calibre ebook manager setting | — | — | [Calibre](https://wiki.nixos.org/wiki/Calibre) |
| `[chatgpt](Bits#chatgpt)` | ChatGPT | ChatGPT | soltros-packages, unfree | — | catalog |
| `[chromium](Bits#chromium)` | Chromium browser | Wiki-backed Chromium browser setting | — | — | [Chromium/en](https://wiki.nixos.org/wiki/Chromium/en) |
| `[cli-tools](Bits#cli-tools)` | Modern CLI tools | Modern CLI tools | — | — | catalog |
| `[discord](Bits#discord)` | Discord client | Wiki-backed Discord client setting | — | — | [Discord](https://wiki.nixos.org/wiki/Discord) |
| `[emacs](Bits#emacs)` | Emacs editor | Wiki-backed Emacs editor setting | — | — | [Emacs](https://wiki.nixos.org/wiki/Emacs) |
| `[firefox](Bits#firefox)` | Firefox browser | Wiki-backed Firefox browser setting | — | — | [Firefox/en](https://wiki.nixos.org/wiki/Firefox/en) |
| `[flatpak](Bits#flatpak)` | Flatpak | Flatpak | — | — | catalog |
| `[fzf](Bits#fzf)` | Fzf fuzzy finder | Wiki-backed Fzf fuzzy finder setting | — | — | [Fzf](https://wiki.nixos.org/wiki/Fzf) |
| `[git](Bits#git)` | Git version control | Wiki-backed Git version control setting | — | — | [Git](https://wiki.nixos.org/wiki/Git) |
| `[helix](Bits#helix)` | Helix editor | Wiki-backed Helix editor setting | — | — | [Helix](https://wiki.nixos.org/wiki/Helix) |
| `[kitty](Bits#kitty)` | Kitty terminal | Wiki-backed Kitty terminal setting | — | — | [Kitty/en](https://wiki.nixos.org/wiki/Kitty/en) |
| `[libreoffice](Bits#libreoffice)` | LibreOffice suite | Wiki-backed LibreOffice suite setting | — | — | [LibreOffice](https://wiki.nixos.org/wiki/LibreOffice) |
| `[neovim](Bits#neovim)` | Neovim editor | Wiki-backed Neovim editor setting | — | — | [Neovim/en](https://wiki.nixos.org/wiki/Neovim/en) |
| `[nix-index](Bits#nix-index)` | Nix package index | Wiki-backed Nix package index setting | — | — | [NixOS search](https://wiki.nixos.org/wiki/NixOS_search) |
| `[obsidian](Bits#obsidian)` | Obsidian notes | Wiki-backed Obsidian notes setting | — | — | [Obsidian](https://wiki.nixos.org/wiki/Obsidian) |
| `[qutebrowser](Bits#qutebrowser)` | Qutebrowser | Wiki-backed Qutebrowser setting | — | — | [Qutebrowser](https://wiki.nixos.org/wiki/Qutebrowser) |
| `[ranger](Bits#ranger)` | Ranger terminal file manager | Wiki-backed Ranger terminal file manager setting | — | — | [Ranger](https://wiki.nixos.org/wiki/Ranger) |
| `[spotify](Bits#spotify)` | Spotify client | Wiki-backed Spotify client setting | — | — | [Spotify](https://wiki.nixos.org/wiki/Spotify) |
| `[telegram](Bits#telegram)` | Telegram desktop client | Wiki-backed Telegram desktop client setting | — | — | [Telegram](https://wiki.nixos.org/wiki/Telegram) |
| `[termsmith](Bits#termsmith)` | Termsmith | Termsmith | soltros-packages, unfree | — | catalog |
| `[thunderbird](Bits#thunderbird)` | Thunderbird mail client | Wiki-backed Thunderbird mail client setting | — | — | [Thunderbird](https://wiki.nixos.org/wiki/Thunderbird) |
| `[tmux](Bits#tmux)` | Tmux terminal multiplexer | Wiki-backed Tmux terminal multiplexer setting | — | — | [Tmux](https://wiki.nixos.org/wiki/Tmux) |
| `[vim](Bits#vim)` | Vim editor | Wiki-backed Vim editor setting | — | — | [Vim/en](https://wiki.nixos.org/wiki/Vim/en) |
| `[voxtype](Bits#voxtype)` | Voxtype Vulkan dictation and GTK OSD | Voxtype Vulkan dictation and GTK OSD | typing-tools | voxtype | catalog |
| `[vscode](Bits#vscode)` | Visual Studio Code | Wiki-backed Visual Studio Code setting | — | — | [Visual Studio Code/en](https://wiki.nixos.org/wiki/Visual_Studio_Code/en) |
| `[vscodium](Bits#vscodium)` | VSCodium editor | Wiki-backed VSCodium editor setting | — | — | [VSCodium](https://wiki.nixos.org/wiki/VSCodium) |
| `[waterfox](Bits#waterfox)` | Waterfox | Waterfox | soltros-packages, unfree | — | catalog |
| `[yazi](Bits#yazi)` | Yazi terminal file manager | Wiki-backed Yazi terminal file manager setting | — | — | [Yazi](https://wiki.nixos.org/wiki/Yazi) |
| `[zellij](Bits#zellij)` | Zellij terminal multiplexer | Wiki-backed Zellij terminal multiplexer setting | — | — | [Zellij](https://wiki.nixos.org/wiki/Zellij) |
| `[zoxide](Bits#zoxide)` | Zoxide directory jumper | Wiki-backed Zoxide directory jumper setting | — | — | [Zoxide](https://wiki.nixos.org/wiki/Zoxide) |
| `[borg](Bits#borg)` | Borg backup client | Wiki-backed Borg backup client setting | — | — | [Borg backup](https://wiki.nixos.org/wiki/Borg_backup) |
| `[rclone](Bits#rclone)` | Rclone cloud synchronization | Wiki-backed Rclone cloud synchronization setting | — | — | [Rclone](https://wiki.nixos.org/wiki/Rclone) |
| `[restic](Bits#restic)` | Restic backup client | Wiki-backed Restic backup client setting | — | — | [Restic](https://wiki.nixos.org/wiki/Restic) |
| `[rsync](Bits#rsync)` | Rsync file synchronization | Wiki-backed Rsync file synchronization setting | — | — | [Rsync](https://wiki.nixos.org/wiki/Rsync) |
| `[boot-grub-efi](Bits#boot-grub-efi)` | GRUB (UEFI) | GRUB (UEFI) | — | — | catalog |
| `[boot-systemd](Bits#boot-systemd)` | systemd-boot (UEFI) | systemd-boot (UEFI) | — | — | catalog |
| `[kernel-default](Bits#kernel-default)` | Distribution default kernel | Distribution default kernel | — | — | catalog |
| `[kernel-latest](Bits#kernel-latest)` | Latest kernel | Latest kernel | — | — | catalog |
| `[refind](Bits#refind)` | rEFInd bootloader | Wiki-backed rEFInd bootloader setting | — | — | [REFInd](https://wiki.nixos.org/wiki/REFInd) |
| `[secure-boot](Bits#secure-boot)` | Secure Boot tooling | Wiki-backed Secure Boot tooling setting | — | — | [Secure Boot](https://wiki.nixos.org/wiki/Secure_Boot) |
| `[u-boot](Bits#u-boot)` | U-Boot bootloader tools | Wiki-backed U-Boot bootloader tools setting | — | — | [U-Boot](https://wiki.nixos.org/wiki/U-Boot) |
| `[pipx-workaround](Bits#pipx-workaround)` | Stable pipx test workaround | Stable pipx test workaround | — | — | catalog |
| `[desktop-awesome](Bits#desktop-awesome)` | Awesome window manager | Wiki-backed Awesome window manager setting | — | — | [Awesome](https://wiki.nixos.org/wiki/Awesome) |
| `[desktop-budgie](Bits#desktop-budgie)` | Budgie desktop | Wiki-backed Budgie desktop setting | — | — | [Budgie Desktop](https://wiki.nixos.org/wiki/Budgie_Desktop) |
| `[desktop-cinnamon](Bits#desktop-cinnamon)` | Cinnamon desktop | Wiki-backed Cinnamon desktop setting | — | — | [Cinnamon](https://wiki.nixos.org/wiki/Cinnamon) |
| `[desktop-cosmic](Bits#desktop-cosmic)` | COSMIC | COSMIC | — | — | catalog |
| `[desktop-dwm](Bits#desktop-dwm)` | Dwm window manager | Wiki-backed Dwm window manager setting | — | — | [Dwm](https://wiki.nixos.org/wiki/Dwm) |
| `[desktop-gnome](Bits#desktop-gnome)` | GNOME desktop | Wiki-backed GNOME desktop setting | — | — | [GNOME](https://wiki.nixos.org/wiki/GNOME) |
| `[desktop-hyprland](Bits#desktop-hyprland)` | Hyprland Wayland compositor | Wiki-backed Hyprland Wayland compositor setting | — | — | [Hyprland](https://wiki.nixos.org/wiki/Hyprland) |
| `[desktop-i3](Bits#desktop-i3)` | i3 window manager | Wiki-backed i3 window manager setting | — | — | [I3](https://wiki.nixos.org/wiki/I3) |
| `[desktop-lomiri](Bits#desktop-lomiri)` | Lomiri | Lomiri | portal-gtk | — | catalog |
| `[desktop-lxqt](Bits#desktop-lxqt)` | LXQt desktop | Wiki-backed LXQt desktop setting | — | — | [NixOS as a desktop](https://wiki.nixos.org/wiki/NixOS_as_a_desktop) |
| `[desktop-mate](Bits#desktop-mate)` | MATE desktop | Wiki-backed MATE desktop setting | — | — | [NixOS as a desktop](https://wiki.nixos.org/wiki/NixOS_as_a_desktop) |
| `[desktop-niri](Bits#desktop-niri)` | Niri Wayland compositor | Wiki-backed Niri Wayland compositor setting | — | — | [Niri/en](https://wiki.nixos.org/wiki/Niri/en) |
| `[desktop-pantheon](Bits#desktop-pantheon)` | Pantheon | Pantheon | — | — | catalog |
| `[desktop-plasma](Bits#desktop-plasma)` | Plasma | Plasma | — | — | catalog |
| `[desktop-qtile](Bits#desktop-qtile)` | Qtile window manager | Wiki-backed Qtile window manager setting | — | — | [Qtile](https://wiki.nixos.org/wiki/Qtile) |
| `[desktop-sway](Bits#desktop-sway)` | Sway Wayland compositor | Wiki-backed Sway Wayland compositor setting | — | — | [Sway](https://wiki.nixos.org/wiki/Sway) |
| `[desktop-unity](Bits#desktop-unity)` | Unity | Unity | portal-gtk | unity-on-nix | catalog |
| `[desktop-xfce](Bits#desktop-xfce)` | XFCE desktop | Wiki-backed XFCE desktop setting | — | — | [Xfce](https://wiki.nixos.org/wiki/Xfce) |
| `[desktop-xmonad](Bits#desktop-xmonad)` | XMonad window manager | Wiki-backed XMonad window manager setting | — | — | [XMonad](https://wiki.nixos.org/wiki/XMonad) |
| `[gdm](Bits#gdm)` | GDM display manager | Wiki-backed GDM display manager setting | — | — | [GDM](https://wiki.nixos.org/wiki/GDM) |
| `[greetd](Bits#greetd)` | Greetd login manager | Wiki-backed Greetd login manager setting | — | — | [Greetd](https://wiki.nixos.org/wiki/Greetd) |
| `[lightdm](Bits#lightdm)` | LightDM display manager | Wiki-backed LightDM display manager setting | — | — | [LightDM](https://wiki.nixos.org/wiki/LightDM) |
| `[sddm](Bits#sddm)` | SDDM display manager | Wiki-backed SDDM display manager setting | — | — | [SDDM](https://wiki.nixos.org/wiki/SDDM) |
| `[xserver](Bits#xserver)` | Xorg server | Wiki-backed Xorg server setting | — | — | [Xorg](https://wiki.nixos.org/wiki/Xorg) |
| `[dconf](Bits#dconf)` | Dconf settings database | Wiki-backed Dconf settings database setting | — | — | [GNOME/Calendar](https://wiki.nixos.org/wiki/GNOME/Calendar) |
| `[fuzzel](Bits#fuzzel)` | Fuzzel application launcher | Wiki-backed Fuzzel application launcher setting | — | — | [Fuzzel](https://wiki.nixos.org/wiki/Fuzzel) |
| `[gnome-keyring](Bits#gnome-keyring)` | GNOME keyring | Wiki-backed GNOME keyring setting | — | — | [GNOME](https://wiki.nixos.org/wiki/GNOME) |
| `[picom](Bits#picom)` | Picom compositor | Wiki-backed Picom compositor setting | — | — | [Picom](https://wiki.nixos.org/wiki/Picom) |
| `[plasma-hermes](Bits#plasma-hermes)` | Plasma Durandal launcher and shortcut | Personal Hermes launcher, Kitty appearance and keyboard shortcut | desktop-plasma, hermes-shared, durandal, fonts, apps-terminals | — | catalog |
| `[plasma-voxtype](Bits#plasma-voxtype)` | Plasma Voxtype shortcut | Plasma Voxtype shortcut | desktop-plasma, voxtype | — | catalog |
| `[portal-gtk](Bits#portal-gtk)` | GTK desktop portal | GTK desktop portal | — | — | catalog |
| `[redshift](Bits#redshift)` | Redshift color temperature | Wiki-backed Redshift color temperature setting | — | — | [Redshift](https://wiki.nixos.org/wiki/Redshift) |
| `[rofi](Bits#rofi)` | Rofi application launcher | Wiki-backed Rofi application launcher setting | — | — | [Rofi](https://wiki.nixos.org/wiki/Rofi) |
| `[swayidle](Bits#swayidle)` | Swayidle idle daemon | Wiki-backed Swayidle idle daemon setting | — | — | [Swayidle](https://wiki.nixos.org/wiki/Swayidle) |
| `[swaylock](Bits#swaylock)` | Swaylock screen locker | Wiki-backed Swaylock screen locker setting | — | — | [Swaylock](https://wiki.nixos.org/wiki/Swaylock) |
| `[typing-tools](Bits#typing-tools)` | Input emulation and typing tools | Input emulation and typing tools | user | — | catalog |
| `[waybar](Bits#waybar)` | Waybar status bar | Wiki-backed Waybar status bar setting | — | — | [Waybar](https://wiki.nixos.org/wiki/Waybar) |
| `[clang](Bits#clang)` | Clang compiler toolchain | Wiki-backed Clang compiler toolchain setting | — | — | [Using Clang instead of GCC](https://wiki.nixos.org/wiki/Using_Clang_instead_of_GCC) |
| `[devenv](Bits#devenv)` | Devenv project environments | Wiki-backed Devenv project environments setting | — | — | [Devenv](https://wiki.nixos.org/wiki/Devenv) |
| `[direnv](Bits#direnv)` | Direnv development environments | Wiki-backed Direnv development environments setting | — | — | [Direnv](https://wiki.nixos.org/wiki/Direnv) |
| `[gcc](Bits#gcc)` | GCC compiler toolchain | Wiki-backed GCC compiler toolchain setting | — | — | [C](https://wiki.nixos.org/wiki/C) |
| `[go](Bits#go)` | Go toolchain | Wiki-backed Go toolchain setting | — | — | [Go](https://wiki.nixos.org/wiki/Go) |
| `[nodejs](Bits#nodejs)` | Node.js toolchain | Wiki-backed Node.js toolchain setting | — | — | [Node.js](https://wiki.nixos.org/wiki/Node.js) |
| `[python](Bits#python)` | Python toolchain | Wiki-backed Python toolchain setting | — | — | [Python](https://wiki.nixos.org/wiki/Python) |
| `[rust](Bits#rust)` | Rust toolchain | Wiki-backed Rust toolchain setting | — | — | [Rust](https://wiki.nixos.org/wiki/Rust) |
| `[dolphin](Bits#dolphin)` | Dolphin emulator | Wiki-backed Dolphin emulator setting | — | — | [Dolphin Emulator](https://wiki.nixos.org/wiki/Dolphin_Emulator) |
| `[gamemode](Bits#gamemode)` | GameMode | GameMode | — | — | catalog |
| `[gamemode-tuning](Bits#gamemode-tuning)` | Desktop GameMode priority tuning | Desktop GameMode priority tuning | gamemode | — | catalog |
| `[lutris](Bits#lutris)` | Lutris game launcher | Wiki-backed Lutris game launcher setting | — | — | [Lutris](https://wiki.nixos.org/wiki/Lutris) |
| `[retroarch](Bits#retroarch)` | RetroArch emulator | Wiki-backed RetroArch emulator setting | — | — | [RetroArch](https://wiki.nixos.org/wiki/RetroArch) |
| `[steam](Bits#steam)` | Steam and Remote Play | Steam and Remote Play | unfree | — | catalog |
| `[steam-gamescope](Bits#steam-gamescope)` | Steam Gamescope session | Wiki-backed Steam Gamescope session setting | — | — | [Steam/en](https://wiki.nixos.org/wiki/Steam/en) |
| `[amd-cpu](Bits#amd-cpu)` | AMD microcode and active P-state | AMD microcode and active P-state | — | — | catalog |
| `[amd-legacy](Bits#amd-legacy)` | AMD SI/CIK and pre-Vega OpenCL | AMD SI/CIK and pre-Vega OpenCL | gpu-amd | — | catalog |
| `[backlight](Bits#backlight)` | Backlight control | Wiki-backed Backlight control setting | — | — | [Backlight](https://wiki.nixos.org/wiki/Backlight) |
| `[bluetooth](Bits#bluetooth)` | Bluetooth | Bluetooth | — | — | catalog |
| `[drawing-tablet](Bits#drawing-tablet)` | Drawing tablet support | Wiki-backed Drawing tablet support setting | — | — | [Drawing Tablet](https://wiki.nixos.org/wiki/Drawing_Tablet) |
| `[fwupd](Bits#fwupd)` | Firmware update service | Wiki-backed Firmware update service setting | — | — | [Fwupd](https://wiki.nixos.org/wiki/Fwupd) |
| `[gpu-amd](Bits#gpu-amd)` | AMD graphics | AMD graphics | — | — | catalog |
| `[gpu-intel](Bits#gpu-intel)` | Intel graphics and media acceleration | Intel graphics and media acceleration | — | — | catalog |
| `[intel-cpu](Bits#intel-cpu)` | Intel microcode | Intel microcode | — | — | catalog |
| `[intel-panel-power](Bits#intel-panel-power)` | Intel laptop panel power tuning | Intel laptop panel power tuning | gpu-intel | — | catalog |
| `[intel-sof](Bits#intel-sof)` | Intel SOF audio firmware | Intel SOF audio firmware | — | — | catalog |
| `[logitech](Bits#logitech)` | Logitech device support | Wiki-backed Logitech device support setting | — | — | [Logitech Unifying Receiver](https://wiki.nixos.org/wiki/Logitech_Unifying_Receiver) |
| `[mesa](Bits#mesa)` | Mesa OpenGL drivers | Wiki-backed Mesa OpenGL drivers setting | — | — | [Mesa](https://wiki.nixos.org/wiki/Mesa) |
| `[nvidia](Bits#nvidia)` | NVIDIA graphics | Wiki-backed NVIDIA graphics setting | — | — | [NVIDIA](https://wiki.nixos.org/wiki/NVIDIA) |
| `[opengl](Bits#opengl)` | OpenGL graphics stack | Wiki-backed OpenGL graphics stack setting | — | — | [OpenGL](https://wiki.nixos.org/wiki/OpenGL) |
| `[openrgb](Bits#openrgb)` | OpenRGB hardware control | Wiki-backed OpenRGB hardware control setting | — | — | [OpenRGB](https://wiki.nixos.org/wiki/OpenRGB) |
| `[pcscd](Bits#pcscd)` | PC/SC smart card daemon | Wiki-backed PC/SC smart card daemon setting | — | — | [Web eID](https://wiki.nixos.org/wiki/Web_eID) |
| `[sane](Bits#sane)` | Scanner support | Wiki-backed Scanner support setting | — | — | [Scanners](https://wiki.nixos.org/wiki/Scanners) |
| `[smartd](Bits#smartd)` | SMART disk monitoring | Wiki-backed SMART disk monitoring setting | — | — | [Smartmontools](https://wiki.nixos.org/wiki/Smartmontools) |
| `[thunderbolt](Bits#thunderbolt)` | Thunderbolt authorization | Wiki-backed Thunderbolt authorization setting | — | — | [Thunderbolt](https://wiki.nixos.org/wiki/Thunderbolt) |
| `[touchpad](Bits#touchpad)` | Libinput touchpad support | Wiki-backed Libinput touchpad support setting | — | — | [Touchpad](https://wiki.nixos.org/wiki/Touchpad) |
| `[touchpad-flat](Bits#touchpad-flat)` | Disable touchpad acceleration | Wiki-backed Disable touchpad acceleration setting | — | — | [Xorg](https://wiki.nixos.org/wiki/Xorg) |
| `[zsa-keyboards](Bits#zsa-keyboards)` | ZSA keyboard udev rules | Wiki-backed ZSA keyboard udev rules setting | — | — | [ZSA Keyboards](https://wiki.nixos.org/wiki/ZSA_Keyboards) |
| `[gstreamer](Bits#gstreamer)` | GStreamer multimedia stack | Wiki-backed GStreamer multimedia stack setting | — | — | [GStreamer](https://wiki.nixos.org/wiki/GStreamer) |
| `[kodi](Bits#kodi)` | Kodi media center | Wiki-backed Kodi media center setting | — | — | [Kodi](https://wiki.nixos.org/wiki/Kodi) |
| `[mpv](Bits#mpv)` | MPV media player | Wiki-backed MPV media player setting | — | — | [MPV](https://wiki.nixos.org/wiki/MPV) |
| `[obs](Bits#obs)` | OBS Studio | Wiki-backed OBS Studio setting | — | — | [OBS Studio](https://wiki.nixos.org/wiki/OBS_Studio) |
| `[avahi](Bits#avahi)` | Avahi service discovery | Wiki-backed Avahi service discovery setting | — | — | [Printing](https://wiki.nixos.org/wiki/Printing) |
| `[chrony](Bits#chrony)` | Chrony time synchronization | Wiki-backed Chrony time synchronization setting | — | — | [Chrony](https://wiki.nixos.org/wiki/Chrony) |
| `[firewall-base](Bits#firewall-base)` | Stateful firewall | Wiki-backed Stateful firewall setting | — | — | [Firewall](https://wiki.nixos.org/wiki/Firewall) |
| `[firewall-ping](Bits#firewall-ping)` | Allow ICMP ping | Wiki-backed Allow ICMP ping setting | — | — | [Firewall](https://wiki.nixos.org/wiki/Firewall) |
| `[ipv6](Bits#ipv6)` | IPv6 networking | Wiki-backed IPv6 networking setting | — | — | [Networking](https://wiki.nixos.org/wiki/Networking) |
| `[iwd](Bits#iwd)` | IWD wireless backend | Wiki-backed IWD wireless backend setting | — | — | [Iwd](https://wiki.nixos.org/wiki/Iwd) |
| `[networkd-dispatcher](Bits#networkd-dispatcher)` | Networkd dispatcher | Wiki-backed Networkd dispatcher setting | — | — | [Systemd/networkd/dispatcher](https://wiki.nixos.org/wiki/Systemd/networkd/dispatcher) |
| `[networkmanager](Bits#networkmanager)` | NetworkManager | NetworkManager | — | — | catalog |
| `[ntp](Bits#ntp)` | NTP time synchronization | Wiki-backed NTP time synchronization setting | — | — | [NTP](https://wiki.nixos.org/wiki/NTP) |
| `[openvpn](Bits#openvpn)` | OpenVPN client tools | Wiki-backed OpenVPN client tools setting | — | — | [OpenVPN](https://wiki.nixos.org/wiki/OpenVPN) |
| `[resolved](Bits#resolved)` | systemd-resolved DNS | Wiki-backed systemd-resolved DNS setting | — | — | [Systemd/resolved](https://wiki.nixos.org/wiki/Systemd/resolved) |
| `[ssh](Bits#ssh)` | OpenSSH server | OpenSSH server | — | — | catalog |
| `[tailscale](Bits#tailscale)` | Tailscale | Tailscale | — | — | catalog |
| `[wireguard](Bits#wireguard)` | WireGuard tools | Wiki-backed WireGuard tools setting | — | — | [WireGuard](https://wiki.nixos.org/wiki/WireGuard) |
| `[auto-gc](Bits#auto-gc)` | Automatic Nix store garbage collection | Wiki-backed Automatic Nix store garbage collection setting | — | — | [Storage optimization](https://wiki.nixos.org/wiki/Storage_optimization) |
| `[auto-upgrade](Bits#auto-upgrade)` | Automatic NixOS upgrades | Wiki-backed Automatic NixOS upgrades setting | — | — | [Automatic system upgrades](https://wiki.nixos.org/wiki/Automatic_system_upgrades) |
| `[binary-cache](Bits#binary-cache)` | Nix substituter cache | Wiki-backed Nix substituter cache setting | — | — | [Binary Cache](https://wiki.nixos.org/wiki/Binary_Cache) |
| `[nix-sandbox](Bits#nix-sandbox)` | Nix sandbox | Wiki-backed Nix sandbox setting | — | — | [FAQ](https://wiki.nixos.org/wiki/FAQ) |
| `[specialisations](Bits#specialisations)` | NixOS specialisations example | Wiki-backed NixOS specialisations example setting | — | — | [Specialisation](https://wiki.nixos.org/wiki/Specialisation) |
| `[insecure-exceptions](Bits#insecure-exceptions)` | Insecure package exception list (empty) | Insecure package exception list (empty) | — | — | catalog |
| `[unfree](Bits#unfree)` | Allow unfree packages | Allow unfree packages | — | — | catalog |
| `[soltros-packages](Bits#soltros-packages)` | Soltros package overlay | Soltros package overlay | — | soltros-nixpkgs | catalog |
| `[no-suspend](Bits#no-suspend)` | Disable suspend and hibernation | Disable suspend and hibernation | — | — | catalog |
| `[power-desktop](Bits#power-desktop)` | Desktop performance power policy | Desktop performance power policy | — | — | catalog |
| `[power-laptop](Bits#power-laptop)` | Laptop power policy | Laptop power policy | — | — | catalog |
| `[usb-stability](Bits#usb-stability)` | Desktop USB/PCI stability workaround | Desktop USB/PCI stability workaround | — | — | catalog |
| `[agenix](Bits#agenix)` | Agenix secret management tools | Wiki-backed Agenix secret management tools setting | — | — | [Agenix](https://wiki.nixos.org/wiki/Agenix) |
| `[clamav](Bits#clamav)` | ClamAV antivirus | Wiki-backed ClamAV antivirus setting | — | — | [Clamav](https://wiki.nixos.org/wiki/Clamav) |
| `[doas](Bits#doas)` | Doas administration | Wiki-backed Doas administration setting | — | — | [Doas](https://wiki.nixos.org/wiki/Doas) |
| `[fail2ban](Bits#fail2ban)` | Fail2ban intrusion protection | Wiki-backed Fail2ban intrusion protection setting | — | — | [Fail2ban](https://wiki.nixos.org/wiki/Fail2ban) |
| `[nixos-hardened](Bits#nixos-hardened)` | NixOS hardened profile | Wiki-backed NixOS hardened profile setting | — | — | [NixOS Hardening](https://wiki.nixos.org/wiki/NixOS_Hardening) |
| `[opensnitch](Bits#opensnitch)` | OpenSnitch firewall UI | Wiki-backed OpenSnitch firewall UI setting | — | — | [OpenSnitch](https://wiki.nixos.org/wiki/OpenSnitch) |
| `[polkit](Bits#polkit)` | Polkit authorization | Wiki-backed Polkit authorization setting | — | — | [Polkit](https://wiki.nixos.org/wiki/Polkit) |
| `[sudo](Bits#sudo)` | Sudo administration | Wiki-backed Sudo administration setting | — | — | [Sudo](https://wiki.nixos.org/wiki/Sudo) |
| `[sudo-passwordless-wheel](Bits#sudo-passwordless-wheel)` | Passwordless wheel sudo | Wiki-backed Passwordless wheel sudo setting | — | — | [Sudo](https://wiki.nixos.org/wiki/Sudo) |
| `[tpm2](Bits#tpm2)` | TPM2 support | Wiki-backed TPM2 support setting | — | — | [TPM](https://wiki.nixos.org/wiki/TPM) |
| `[apache](Bits#apache)` | Apache HTTP server | Wiki-backed Apache HTTP server setting | — | — | [Apache Httpd](https://wiki.nixos.org/wiki/Apache_Httpd) |
| `[bind](Bits#bind)` | BIND DNS server | Wiki-backed BIND DNS server setting | — | — | [Bind](https://wiki.nixos.org/wiki/Bind) |
| `[caddy](Bits#caddy)` | Caddy web server | Wiki-backed Caddy web server setting | — | — | [Caddy](https://wiki.nixos.org/wiki/Caddy) |
| `[grafana](Bits#grafana)` | Grafana dashboards | Wiki-backed Grafana dashboards setting | — | — | [Grafana](https://wiki.nixos.org/wiki/Grafana) |
| `[home-assistant](Bits#home-assistant)` | Home Assistant | Wiki-backed Home Assistant setting | — | — | [Home Assistant](https://wiki.nixos.org/wiki/Home_Assistant) |
| `[k3s](Bits#k3s)` | K3s Kubernetes distribution | Wiki-backed K3s Kubernetes distribution setting | — | — | [K3s](https://wiki.nixos.org/wiki/K3s) |
| `[kubernetes](Bits#kubernetes)` | Kubernetes services | Wiki-backed Kubernetes services setting | — | — | [Kubernetes](https://wiki.nixos.org/wiki/Kubernetes) |
| `[loki](Bits#loki)` | Grafana Loki logs | Wiki-backed Grafana Loki logs setting | — | — | [Grafana Loki](https://wiki.nixos.org/wiki/Grafana_Loki) |
| `[mosquitto](Bits#mosquitto)` | Mosquitto MQTT broker | Wiki-backed Mosquitto MQTT broker setting | — | — | [Mosquitto](https://wiki.nixos.org/wiki/Mosquitto) |
| `[mysql](Bits#mysql)` | MySQL server | Wiki-backed MySQL server setting | — | — | [Mysql](https://wiki.nixos.org/wiki/Mysql) |
| `[nextcloud](Bits#nextcloud)` | Nextcloud server | Wiki-backed Nextcloud server setting | — | — | [Nextcloud](https://wiki.nixos.org/wiki/Nextcloud) |
| `[nfs-server](Bits#nfs-server)` | NFS server | Wiki-backed NFS server setting | — | — | [NFS](https://wiki.nixos.org/wiki/NFS) |
| `[nginx](Bits#nginx)` | Nginx web server | Wiki-backed Nginx web server setting | — | — | [Nginx](https://wiki.nixos.org/wiki/Nginx) |
| `[plex](Bits#plex)` | Plex media server | Wiki-backed Plex media server setting | — | — | [Plex](https://wiki.nixos.org/wiki/Plex) |
| `[postgresql](Bits#postgresql)` | PostgreSQL server | Wiki-backed PostgreSQL server setting | — | — | [PostgreSQL](https://wiki.nixos.org/wiki/PostgreSQL) |
| `[prometheus](Bits#prometheus)` | Prometheus metrics server | Wiki-backed Prometheus metrics server setting | — | — | [Prometheus](https://wiki.nixos.org/wiki/Prometheus) |
| `[radarr](Bits#radarr)` | Radarr movie automation | Wiki-backed Radarr movie automation setting | — | — | [Radarr](https://wiki.nixos.org/wiki/Radarr) |
| `[redis](Bits#redis)` | Redis server | Wiki-backed Redis server setting | — | — | [NixOS as a server](https://wiki.nixos.org/wiki/NixOS_as_a_server) |
| `[samba](Bits#samba)` | Samba file server | Wiki-backed Samba file server setting | — | — | [Samba](https://wiki.nixos.org/wiki/Samba) |
| `[sonarr](Bits#sonarr)` | Sonarr media automation | Wiki-backed Sonarr media automation setting | — | — | [Sonarr](https://wiki.nixos.org/wiki/Sonarr) |
| `[transmission](Bits#transmission)` | Transmission torrent client | Wiki-backed Transmission torrent client setting | — | — | [Transmission](https://wiki.nixos.org/wiki/Transmission) |
| `[unbound](Bits#unbound)` | Unbound validating DNS resolver | Wiki-backed Unbound validating DNS resolver setting | — | — | [Unbound](https://wiki.nixos.org/wiki/Unbound) |
| `[vaultwarden](Bits#vaultwarden)` | Vaultwarden password server | Wiki-backed Vaultwarden password server setting | — | — | [Vaultwarden](https://wiki.nixos.org/wiki/Vaultwarden) |
| `[jackett](Bits#jackett)` | Jackett | Jackett | — | — | catalog |
| `[jellyfin](Bits#jellyfin)` | Jellyfin media server | Jellyfin media server | — | — | catalog |
| `[pipewire](Bits#pipewire)` | PipeWire audio | PipeWire audio | — | — | catalog |
| `[printing](Bits#printing)` | Printing | Printing | — | — | catalog |
| `[syncthing](Bits#syncthing)` | Syncthing | Syncthing | user | — | catalog |
| `[cli-aliases](Bits#cli-aliases)` | Modern CLI aliases for Zsh | Modern CLI aliases for Zsh | zsh, cli-tools | — | catalog |
| `[fish](Bits#fish)` | Fish shell | Fish shell | user | — | catalog |
| `[gpg-agent](Bits#gpg-agent)` | GnuPG SSH agent | GnuPG SSH agent | — | — | catalog |
| `[rebuild-helpers](Bits#rebuild-helpers)` | Flake rebuild helpers | Flake rebuild helpers | zsh, nix-settings | — | catalog |
| `[starship](Bits#starship)` | Starship prompt | Starship prompt | — | — | catalog |
| `[zsh](Bits#zsh)` | Zsh shell | Zsh shell | user | — | catalog |
| `[btrbk](Bits#btrbk)` | Btrfs snapshot backup | Wiki-backed Btrfs snapshot backup setting | — | — | [Btrbk](https://wiki.nixos.org/wiki/Btrbk) |
| `[btrfs-scrub](Bits#btrfs-scrub)` | Weekly Btrfs scrub | Weekly Btrfs scrub | — | — | catalog |
| `[encrypted-root](Bits#encrypted-root)` | Initrd encrypted root support | Wiki-backed Initrd encrypted root support setting | — | — | [Full Disk Encryption](https://wiki.nixos.org/wiki/Full_Disk_Encryption) |
| `[ext4](Bits#ext4)` | Ext4 filesystem tools | Wiki-backed Ext4 filesystem tools setting | — | — | [Ext4](https://wiki.nixos.org/wiki/Ext4) |
| `[impermanence](Bits#impermanence)` | Impermanence filesystem helper | Wiki-backed Impermanence filesystem helper setting | — | — | [Impermanence](https://wiki.nixos.org/wiki/Impermanence) |
| `[lvm](Bits#lvm)` | LVM2 tools and device mapper | Wiki-backed LVM2 tools and device mapper setting | — | — | [LVM](https://wiki.nixos.org/wiki/LVM) |
| `[memory-tuning](Bits#memory-tuning)` | Lower swappiness and cache pressure | Lower swappiness and cache pressure | — | — | catalog |
| `[smartmontools](Bits#smartmontools)` | Smartmontools disk health | Wiki-backed Smartmontools disk health setting | — | — | [Smartmontools](https://wiki.nixos.org/wiki/Smartmontools) |
| `[trim](Bits#trim)` | SSD trim | SSD trim | — | — | catalog |
| `[zfs](Bits#zfs)` | ZFS filesystem support | Wiki-backed ZFS filesystem support setting | — | — | [ZFS](https://wiki.nixos.org/wiki/ZFS) |
| `[zram](Bits#zram)` | ZRAM and systemd-oomd | ZRAM and systemd-oomd | — | — | catalog |
| `[localization](Bits#localization)` | Timezone, locale and keyboard | Timezone, locale and keyboard | — | — | catalog |
| `[nix-settings](Bits#nix-settings)` | Nix commands and flakes | Nix commands and flakes | — | — | catalog |
| `[no-docs](Bits#no-docs)` | Disable all documentation | Disable all documentation | — | — | catalog |
| `[no-package-docs](Bits#no-package-docs)` | Disable package documentation | Disable package documentation | — | — | catalog |
| `[user](Bits#user)` | User account | User account | — | — | catalog |
| `[docker](Bits#docker)` | Docker engine | Wiki-backed Docker engine setting | — | — | [Docker](https://wiki.nixos.org/wiki/Docker) |
| `[kvm](Bits#kvm)` | KVM virtualization modules | Wiki-backed KVM virtualization modules setting | — | — | [NixOps/Virtualization](https://wiki.nixos.org/wiki/NixOps/Virtualization) |
| `[libvirt](Bits#libvirt)` | Libvirt and virt-manager | Libvirt and virt-manager | — | — | catalog |
| `[pci-passthrough](Bits#pci-passthrough)` | PCI passthrough support | Wiki-backed PCI passthrough support setting | — | — | [PCI passthrough](https://wiki.nixos.org/wiki/PCI_passthrough) |
| `[podman](Bits#podman)` | Podman containers | Podman containers | — | — | catalog |
| `[qemu](Bits#qemu)` | QEMU guest tools | Wiki-backed QEMU guest tools setting | — | — | [QEMU](https://wiki.nixos.org/wiki/QEMU) |
| `[virtiofs](Bits#virtiofs)` | VirtioFS support | Wiki-backed VirtioFS support setting | — | — | [VirtioFS](https://wiki.nixos.org/wiki/VirtioFS) |
| `[virtualbox](Bits#virtualbox)` | VirtualBox host | VirtualBox host | user | — | catalog |
