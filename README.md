# gp-packager

This repo contains a local `PKGBUILD` that repackages Palo Alto Networks GlobalProtect Linux binaries into an Arch package.

It is intended for personal/internal use when your organization provides the official GlobalProtect Linux bundle, but there is no ready-to-install Arch package.

## What this package does

- Takes a user-provided upstream archive (`PanGPLinux-*.tgz`) placed in this folder.
- Extracts the embedded Debian package from that archive.
- Repackages its payload into an Arch package with `makepkg`.
- Installs key Arch integration paths:
  - `usr/bin/globalprotect` symlink
  - `usr/lib/systemd/system/gpd.service`
  - `usr/lib/systemd/user/gpa.service`
  - `usr/share/licenses/globalprotect/LICENSE`

This project does not build GlobalProtect from source; it repackages vendor binaries.

## Why this exists

- Arch Linux is not an officially supported packaging target from Palo Alto Networks.
- Upstream distributes `.deb`/`.rpm` bundles.
- This `PKGBUILD` bridges that gap so installation can be done with normal Arch tooling.

## Requirements

- Arch-based system with `base-devel`.
- The upstream archive `PanGPLinux-*.tgz` in this directory.
- Runtime dependency for GUI build: `qt5-webkit` (and its AUR dependency chain, typically including `qt5-sensors`).

## Usage

1. Download the official GlobalProtect Linux tarball from your portal.
2. Place it in this repository root.
3. Build and install:

```bash
makepkg -si
```

## Post-install service setup

The package installs service files, but it does not enable/start them automatically.

1. Enable and start the system daemon:

```bash
sudo systemctl enable --now gpd.service
```

2. Enable and start the per-user agent:

```bash
systemctl --user enable --now gpa.service
```

3. (Optional) keep user service active after logout:

```bash
sudo loginctl enable-linger "$USER"
```

4. Verify both services:

```bash
systemctl status gpd.service
systemctl --user status gpa.service
```

## Notes

- Keep only one `PanGPLinux-*.tgz` in this folder at a time.
- If both UI and CLI Debian payloads are present, the `PKGBUILD` prefers the UI payload.
- This repository is for packaging convenience; do not redistribute vendor binaries unless your license permits it.
