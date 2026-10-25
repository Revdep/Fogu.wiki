# Linux

## Install
x86_64, glibc 2.28 or newer (Debian 10, Ubuntu 20.04, RHEL 8, Fedora, Arch Linux).

```bash
curl -fsSL https://github.com/Revdep/Fogu/releases/latest/download/Fogu-linux-x86_64.tar.gz | tar xz
cd Fogu-linux-x86_64 && ./install.sh
```

Or the single-file AppImage:

```bash
curl -fsSLo Fogu.AppImage https://github.com/Revdep/Fogu/releases/latest/download/Fogu-x86_64.AppImage
chmod +x Fogu.AppImage && ./Fogu.AppImage
```

## Libraries on a minimal system
```bash
# Debian, Ubuntu
sudo apt install curl libx11-6 libx11-xcb1 libxcb1 libxcursor1 libxi6 libxkbcommon0 libxkbcommon-x11-0 libwayland-client0
# Fedora, RHEL
sudo dnf install curl libX11 libX11-xcb libxcb libXcursor libXi libxkbcommon libxkbcommon-x11 libwayland-client
# Arch Linux
sudo pacman -S --needed curl libx11 libxcb libxcursor libxi libxkbcommon libxkbcommon-x11 wayland
```

## Good to know
- No working GPU driver (Fogu needs `libvulkan.so.1` or `libEGL.so.1`): `fogu --software-render`.
- Wayland: dropping files on the SFTP panel needs XWayland, see [SFTP](SFTP).
- Passwords go to the Secret Service (GNOME Keyring, KWallet).
- Updates install themselves on x86_64 after you confirm, see [Updates](Updates).
- Config in `~/.config/fogu`, saved tabs in `~/.local/state/fogu`.

## Uninstall
- Tarball: `./install.sh --uninstall` from the extracted folder.
- AppImage: delete the file.
- Source build: `./scripts/install.sh --uninstall`.

Your settings stay in `~/.config/fogu` and `~/.local/state/fogu`, and passwords in the keyring;
delete them by hand if you want.
