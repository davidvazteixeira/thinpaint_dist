# ThinPaint downloads

ThinPaint is a fast, self-contained paint program for Linux and Windows. It
began as a port of [KolourPaint](https://apps.kde.org/kolourpaint/) from
Qt/KDE to **FLTK**, keeping the familiar MS Paint-style editing model while
staying small, responsive, and easy to run.

Everyday drawing, selection, colour, image import/export and editing tools come
first. ThinPaint also adds layers, transforms, effects, generators, scripted
automation with mruby, and its own OpenRaster-style layered format (`.tplf`).
PNG, JPEG, BMP, TIFF, GIF, ICO, PCX, WebP and PNM files can be opened, and most
of them can also be saved. It is not a full graphics suite.

This repository publishes ready-to-run ThinPaint binaries. The links below
point to the current v0.1.0 release.

![ThinPaint](screenshot.png)

## Download the latest version

- **Ubuntu**
  - [Ubuntu 20.04 (.deb)](https://github.com/davidvazteixeira/thinpaint_dist/releases/download/v0.1.0/thinpaint_0.1.0_amd64_ubuntu-20.04.deb)
  - [Ubuntu 22.04 (.deb)](https://github.com/davidvazteixeira/thinpaint_dist/releases/download/v0.1.0/thinpaint_0.1.0_amd64_ubuntu-22.04.deb)
  - [Ubuntu 24.04 (.deb)](https://github.com/davidvazteixeira/thinpaint_dist/releases/download/v0.1.0/thinpaint_0.1.0_amd64_ubuntu-24.04.deb)
  - [Ubuntu 26.04 (.deb)](https://github.com/davidvazteixeira/thinpaint_dist/releases/download/v0.1.0/thinpaint_0.1.0_amd64_ubuntu-26.04.deb)
  - [AppImage for Ubuntu 22.04+ (newer bundled libraries)](https://github.com/davidvazteixeira/thinpaint_dist/releases/download/v0.1.0/ThinPaint-0.1.0-x86_64.AppImage)
  - [AppImage for Ubuntu 20.04+ compatibility (also runs on Debian 12/13)](https://github.com/davidvazteixeira/thinpaint_dist/releases/download/v0.1.0/ThinPaint-0.1.0-x86_64-ubuntu20.04.AppImage)
- **Debian**
  - [Debian 12 (.deb)](https://github.com/davidvazteixeira/thinpaint_dist/releases/download/v0.1.0/thinpaint_0.1.0_amd64_debian-12.deb)
  - [Debian 13 (.deb)](https://github.com/davidvazteixeira/thinpaint_dist/releases/download/v0.1.0/thinpaint_0.1.0_amd64_debian-13.deb)
  - [AppImage for Debian 12/13 (newer bundled libraries)](https://github.com/davidvazteixeira/thinpaint_dist/releases/download/v0.1.0/ThinPaint-0.1.0-x86_64.AppImage)
  - [AppImage for Debian 12/13 compatibility (Ubuntu 20.04+ build)](https://github.com/davidvazteixeira/thinpaint_dist/releases/download/v0.1.0/ThinPaint-0.1.0-x86_64-ubuntu20.04.AppImage)
- **Windows**
  - [Windows x64 installer (.msi)](https://github.com/davidvazteixeira/thinpaint_dist/releases/download/v0.1.0/ThinPaint-0.1.0-Windows-x64.msi)
  - [Windows x64 portable (.zip)](https://github.com/davidvazteixeira/thinpaint_dist/releases/download/v0.1.0/ThinPaint-0.1.0-Windows-x64-Portable.zip)

You can also browse [all releases](https://github.com/davidvazteixeira/thinpaint_dist/releases)
or download [SHA256SUMS](https://github.com/davidvazteixeira/thinpaint_dist/releases/latest/download/SHA256SUMS).

## Install

### Ubuntu and Debian

Download the `.deb` that matches your distribution, then install it locally:

```sh
sudo apt install ./thinpaint_0.1.0_amd64_ubuntu-24.04.deb
```

Each package is built on its matching distribution and uses that distribution's
own libraries. Do not install a package built for another release.

### AppImage

The regular AppImage is built on Ubuntu 22.04 and needs glibc 2.35 or newer, so
it runs on Ubuntu 22.04/24.04/26.04 and Debian 12/13. The `ubuntu20.04`
AppImage is built on Ubuntu 20.04 (glibc 2.31) and also runs on newer Ubuntu and
Debian releases. Prefer the regular AppImage on newer systems.

```sh
chmod +x ThinPaint-0.1.0-x86_64.AppImage
./ThinPaint-0.1.0-x86_64.AppImage
```

If FUSE is unavailable:

```sh
./ThinPaint-0.1.0-x86_64.AppImage --appimage-extract-and-run
```

### Windows

Run the `.msi` installer, or extract the portable `.zip` anywhere and start
`thinpaint.exe`. Both bundles contain the required MinGW/UCRT64 runtime DLLs and
the `assets` folder.

The MSI is not code-signed, so Windows SmartScreen may show a warning. It
installs per-machine under `C:\Program Files\ThinPaint`, adds a Start Menu
shortcut and registers an Add/Remove Programs entry.

## Verify downloads

Checksums for every asset are published in `SHA256SUMS`:

```sh
sha256sum -c SHA256SUMS
```

On Windows, use `certutil -hashfile <file> SHA256` and compare the result with
the matching line in `SHA256SUMS`.

## What is in ThinPaint

- Pen, round Brush, Eraser, Color Eraser, Color Picker, Spraycan and Flood Fill
- Line, Polyline, Polygon, cubic Curve, Rectangle, Rounded Rectangle, Ellipse
  (outline or filled) and a live on-canvas text tool
- Free-form, rectangular and elliptical selections with move, resize, rotate
  and skew; the selected content stays floating until the selection loses focus
- Snapshot undo/redo, a layer stack with a side panel, and layer transforms
- Canvas resize, scale, crop, flip and arbitrary rotation
- Categorised effects and generators with live before/after previews
- Histogram and image statistics
- `.tplf` layered documents, plus PNG, JPEG, BMP, TIFF, GIF, ICO, PCX, WebP and
  PNM import/export
- mruby scripting, a script console, macros and headless automation
- Native X11 clipboard integration and optional OpenCL acceleration on Linux

ThinPaint supports 64-bit Linux and 64-bit Windows. Native Wayland is not
supported yet; on Wayland desktops the Linux build runs through XWayland.

## License

ThinPaint is licensed under the **GNU GPL v2 or later**. See [LICENSE](LICENSE)
and [NOTICE](NOTICE).

KolourPaint is a KDE project. ThinPaint started as a clone of it and is not
affiliated with or endorsed by the KolourPaint authors. Its name is used only to
describe the compatibility goal.
