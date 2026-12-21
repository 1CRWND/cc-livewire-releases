# CC Livewire

**AI disclosure:** CC Livewire is developed with assistance from AI coding tools.

CC Livewire is a motion graphics and compositing app for Windows, with preview builds for macOS and Linux. Build the image in a node graph, then decide when things happen on the timeline. A composition can hold several scenes, so you can edit one shot without losing its place against the soundtrack.

## What's new in [0.4.0](https://github.com/1CRWND/cc-livewire-releases/releases/tag/v0.4.0)

- **Compose workspace.** Trim and slip layers, parent them to one another, or group them into precompositions. Apply node-based effects to a single layer or the entire composition.
- **Timeline editing.** Align, sequence or stagger selected layers. Use markers to jump between beats and collapse keyframes by node to keep busy timelines readable.
- **Node previews and Properties.** Preview a node or an individual output without rewiring the graph. Filter Properties to show animated or connected inputs and see which node supplies each value.
- **Project browser and render queue.** Search assets by name or source path. Stop after the current render or retry a failed job without losing pending jobs.
- **Color and performance.** Color Grade wheels keep their balance when a channel clips, and nearby curve points are easier to select. Posterize runs faster on translucent footage when rendering on the CPU.

## Downloads · 0.4.0

| Platform | Download | Graphics |
| --- | --- | --- |
| Windows 64-bit | [0.4.0 installer (.exe)](https://github.com/1CRWND/cc-livewire-releases/releases/download/v0.4.0/CC-Livewire-Setup.exe) | Direct3D 12 |
| macOS · Apple Silicon | [0.4.0 preview (.dmg)](https://github.com/1CRWND/cc-livewire-releases/releases/download/v0.4.0/CC-Livewire-0.4.0-macos-arm64.dmg) | Metal |
| macOS · Intel | [0.4.0 preview (.dmg)](https://github.com/1CRWND/cc-livewire-releases/releases/download/v0.4.0/CC-Livewire-0.4.0-macos-x86_64.dmg) | Metal |
| Ubuntu 24.04 · x86-64 | [0.4.0 preview (.deb)](https://github.com/1CRWND/cc-livewire-releases/releases/download/v0.4.0/CC-Livewire-0.4.0-linux-amd64.deb) | Vulkan |

[All releases](https://github.com/1CRWND/cc-livewire-releases/releases) · [Report a problem](https://github.com/1CRWND/cc-livewire-releases/issues/new/choose)

- **Windows:** Run the installer and open CC Livewire from Start. Windows may show **Unknown publisher** because the installer has no Windows publisher certificate.
- **macOS:** In **About This Mac**, choose the Apple Silicon build if you see an Apple M-series chip, or the Intel build if you see an Intel processor. Open the DMG and drag CC Livewire to Applications. These previews are ad-hoc signed but not notarized by Apple, so macOS may block them. Install `ffmpeg`, `ffprobe` and `ffplay` separately for media support.
- **Ubuntu:** Open the DEB with your package manager to install Livewire and its dependencies, including FFmpeg. File dialogs require a desktop portal.

Only install builds from this repository and follow your device’s security policy. Back up projects before trying a preview build.

## What can I make with it?

- **Animated vector artwork.** Import an SVG as a shape, combine silhouettes with booleans, and animate a fill or a stroke.
- **Beat-timed sequences.** Select the layers you want to animate, capture a keyframe pattern, and use Live Taps to place it against the music.
- **Layered composites.** Bring in an image sequence or multilayer EXR, combine passes, apply PostFX, and send the result to the render queue.

## Try your first scene

Choose **Start tour** on first launch, or replay it from **CC LIVEWIRE → Getting started…**. Open **CC LIVEWIRE → Snippets…**, pick an example, and scrub the timeline to see how its graph and keyframes work together. Use **Save as…** to keep your own `.CCLW` copy.

## Updates

**macOS and Linux:** Download new previews manually from the [latest release](https://github.com/1CRWND/cc-livewire-releases/releases/latest).

**Windows:** If your installed version says **3.2.0**, install the latest Windows build manually once. Version 3.2.0 was renumbered to 0.3.2, so the old updater won't recognize the corrected version as newer.

Otherwise, Livewire checks for updates on launch. Stable builds only offer stable releases. **Yes** downloads the update and verifies it against Livewire's update key. It **does not close the app**. Save your work and quit when you're ready; installation waits until Livewire is closed. **No** skips the download. You can turn off launch checks in **Settings → Updates**.

## Feedback

Found a bug? [Open an issue](https://github.com/1CRWND/cc-livewire-releases/issues/new/choose) with your operating system, Livewire version, the steps you took, and what you expected to see. For rendering problems, include your GPU and media type. The [tester guide](TESTING.md) explains what else helps and how to keep private project details out of a report.

This repository hosts public builds, release notes, and feedback. The application source is private.
