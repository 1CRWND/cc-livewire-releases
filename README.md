# CC Livewire

**Node-based motion graphics and compositing for Windows.** Build a scene with shapes, images, and effects; animate it on a keyframe timeline; then render the composition to video.

[Download a preview](https://github.com/1CRWND/cc-livewire-releases/releases) · [Report a bug](https://github.com/1CRWND/cc-livewire-releases/issues/new/choose) · [Tester guide](TESTING.md)

## Install on Windows

1. Open **Releases** and choose the newest numbered **prerelease** with installer assets. If none are listed, there isn't a downloadable preview yet.
2. Download **CC-Livewire-Setup.exe** from that release, not the “Source code” archive. Run the installer and open **CC Livewire** from Start.
3. For a first session, open a built-in snippet from the Livewire logo menu. Save experiments to a new `.CCLW` project.

**System:** 64-bit Windows and a Direct3D 12-capable GPU. These are tester builds, not stable releases. Back up projects before opening them in a newer preview.

## How updates work

Starting with **0.2.0-preview.2**, Livewire checks for updates on launch by default. If a newer preview is available, choose **Yes** to download it and install after you close Livewire normally, or **No** to skip it. Turn off **CC LIVEWIRE → Check for updates on launch** at any time. **Check for updates…** is also available for a one-time check. Earlier previews need one manual upgrade.

Windows installers are **not Authenticode-signed**. Windows may show an unknown-publisher warning; do not disable system protection or bypass a managed PC's policy. For subsequent updates, Livewire independently verifies the installer against the project's update key and the release version. A missing or invalid signature is not accepted.

## About this repository

This is the public installer, release notes, and issue tracker. The application source is private. Each release has its own changelog; look there for fixes, known issues, and installer assets.
