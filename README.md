# CC Livewire

**AI disclosure:** CC Livewire is developed with assistance from AI coding tools.

CC Livewire is a motion graphics and compositing app for Windows, with preview builds for macOS and Linux. Build the image in a node graph, then decide when things happen on the timeline. A composition can hold several scenes, so you can edit one shot without losing its place against the soundtrack.

## What's new in [0.4.3](https://github.com/1CRWND/cc-livewire-releases/releases/tag/v0.4.3)

- **Animation.** Stack and keyframe modifiers, drag Point motion paths in the viewport, and stagger or stretch keyframes across properties.
- **Procedural tools.** Build patterns with Reaction Diffusion, Streamlines, Vector Arrows, L-System, Halftone and Hatch. Combine falloffs with Box Field and Field Stack.
- **Graph navigation.** Use Ctrl+F to find animated properties and trace dependencies. Press F to frame selected nodes or Shift+F to fit the graph.
- **Compose.** Parent layers with Alt-drag, align and distribute selections, and navigate nested scenes with breadcrumbs.
- **Projects and export.** Save numbered versions, collect portable projects, and queue multiple frame ranges or compositions. Export 8-bit and 16-bit PNG sequences.
- **Performance and recovery.** Faster timeline and graph updates, shared media decoding, lower export memory use, and better recovery from GPU delays and damaged caches.

## Downloads · 0.4.3

| Platform | Download | Graphics |
| --- | --- | --- |
| Windows 64-bit | [0.4.3 installer (.exe)](https://github.com/1CRWND/cc-livewire-releases/releases/download/v0.4.3/CC-Livewire-Setup.exe) | Direct3D 12 |
| macOS · Apple Silicon | [0.4.3 preview (.dmg)](https://github.com/1CRWND/cc-livewire-releases/releases/download/v0.4.3/CC-Livewire-0.4.3-macos-arm64.dmg) | Metal |
| macOS · Intel | [0.4.3 preview (.dmg)](https://github.com/1CRWND/cc-livewire-releases/releases/download/v0.4.3/CC-Livewire-0.4.3-macos-x86_64.dmg) | Metal |
| Ubuntu 24.04 · x86-64 | [0.4.3 preview (.deb)](https://github.com/1CRWND/cc-livewire-releases/releases/download/v0.4.3/CC-Livewire-0.4.3-linux-amd64.deb) | Vulkan |

### SHA-256

```
adb6eedd68a9e502e143aa2f8576a921fb00aee39bbf237dbb550ee9e7109c4d  CC-Livewire-Setup.exe
a56c57afff1c671e0233fb3cb8c299ac720eac87444fdde1e332506524d2d125  CC-Livewire-Setup.exe.sig
22f5ec3c5f59ccee7961ba210901841d1a0c7cf92b65161c91b5bcc6101728d5  CC-Livewire-0.4.3-linux-amd64.deb
166ecd28d316eb18f42a31cbdac1898ac037c9587ccb563388b5fbdf39a344ef  CC-Livewire-0.4.3-macos-arm64.dmg
2fbe56d28c1de63cf3e34c3561cd67ca45ccefeaeb40faf9b5b14d9a750dc766  CC-Livewire-0.4.3-macos-x86_64.dmg
```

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

Choose **Start tour** on first launch, or select **CC LIVEWIRE → Getting started…** to replay the 29-step walkthrough. You’ll animate one rectangle, repeat it across a grid, and add Optical Glow. The lesson creates a separate composition in your project. Save the project to keep your scene.

At the end, choose **Open Snippets** or visit **CC LIVEWIRE → Snippets…** anytime. Search by node name, hover a preview to play it, then choose **Open in new composition** to experiment without changing your grid.

## Updates

**macOS and Linux:** Download new previews manually from the [latest release](https://github.com/1CRWND/cc-livewire-releases/releases/latest).

**Windows:** If your installed version says **3.2.0**, install the latest Windows build manually once. Version 3.2.0 was renumbered to 0.3.2, so the old updater won't recognize the corrected version as newer.

Otherwise, Livewire checks for updates on launch. Stable builds only offer stable releases. **Yes** downloads the update and verifies it against Livewire's update key. It **does not close the app**. Save your work and quit when you're ready; installation waits until Livewire is closed. **No** skips the download. You can turn off launch checks in **Settings → Updates**.

## Feedback

Found a bug? [Open an issue](https://github.com/1CRWND/cc-livewire-releases/issues/new/choose) with your operating system, Livewire version, the steps you took, and what you expected to see. For rendering problems, include your GPU and media type. The [tester guide](TESTING.md) explains what else helps and how to keep private project details out of a report.

This repository hosts public builds, release notes, and feedback. The application source is private.
