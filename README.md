# CC Livewire

**AI disclosure:** CC Livewire is developed with assistance from AI coding tools.

CC Livewire is a motion graphics and compositing app for Windows, with preview builds for macOS and Linux. Build the image in a node graph, then decide when things happen on the timeline. A composition can hold several scenes, so you can edit one shot without losing its place against the soundtrack.

## What's new in [0.4.1](https://github.com/1CRWND/cc-livewire-releases/releases/tag/v0.4.1)

- **Deeper compositing.** Livewire now supports up to 64 nested rendering levels on CPU and GPU. Deep effect chains are less likely to lose map content or switch to CPU rendering.
- **Fill Layer and Palette Cycle.** Generate a full-frame image in the node graph or PostFX. Rotate linear, angular and diamond gradients, or animate Rings, Phase and Softness across all gradients. Remap an image through six editable colors.
- **Typography and paths.** Preview your layer text in the font browser, find activated Adobe fonts on Windows, and convert glyphs to Bézier curves with their inner contours intact. Animate paths with the Pen tool.
- **Fluid Step.** Output an image directly at up to 1024 × 1024, with adjustable emitter radius, turbulence and multiple emitters. Existing point-based setups remain supported.
- **Points and audio.** Resample outlines with Shape to Points, generate up to 65,536 points on supported nodes, and drive animation with RMS, peak or mean absolute levels using Audio to Value.
- **Speed and reliability.** Faster geometry queries, collision checks, audio analysis and CPU effects, plus better recovery after interrupted previews. Node help now includes examples.

## Downloads · 0.4.1

| Platform | Download | Graphics |
| --- | --- | --- |
| Windows 64-bit | [0.4.1 installer (.exe)](https://github.com/1CRWND/cc-livewire-releases/releases/download/v0.4.1/CC-Livewire-Setup.exe) | Direct3D 12 |
| macOS · Apple Silicon | [0.4.1 preview (.dmg)](https://github.com/1CRWND/cc-livewire-releases/releases/download/v0.4.1/CC-Livewire-0.4.1-macos-arm64.dmg) | Metal |
| macOS · Intel | [0.4.1 preview (.dmg)](https://github.com/1CRWND/cc-livewire-releases/releases/download/v0.4.1/CC-Livewire-0.4.1-macos-x86_64.dmg) | Metal |
| Ubuntu 24.04 · x86-64 | [0.4.1 preview (.deb)](https://github.com/1CRWND/cc-livewire-releases/releases/download/v0.4.1/CC-Livewire-0.4.1-linux-amd64.deb) | Vulkan |

### SHA-256

```
ed003961228eec6e55eb5659a966a9a19c313431a10326e8e1ca862f7602db5e  CC-Livewire-Setup.exe
4bb278ca67bd91a23fa46eac3975ab98f21f4f420e6529a2ec0ac15a6403fd95  CC-Livewire-Setup.exe.sig
e91cca9943846ab5b468ef3d2b06d85444c4922f87d1bde19533ef41903fbed7  CC-Livewire-0.4.1-linux-amd64.deb
948d40aec548e95062f75df15dbd697c7cba5c918b01f321194dd3cade498370  CC-Livewire-0.4.1-macos-arm64.dmg
ea8f5ae0a1328be74de38cd9a786be9148b19ab6fc6bdacb8519484fb11271c3  CC-Livewire-0.4.1-macos-x86_64.dmg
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

Choose **Start tour** on first launch, or replay it from **CC LIVEWIRE → Getting started…**. Open **CC LIVEWIRE → Snippets…**, pick an example, and scrub the timeline to see how its graph and keyframes work together. Use **Save as…** to keep your own `.CCLW` copy.

## Updates

**macOS and Linux:** Download new previews manually from the [latest release](https://github.com/1CRWND/cc-livewire-releases/releases/latest).

**Windows:** If your installed version says **3.2.0**, install the latest Windows build manually once. Version 3.2.0 was renumbered to 0.3.2, so the old updater won't recognize the corrected version as newer.

Otherwise, Livewire checks for updates on launch. Stable builds only offer stable releases. **Yes** downloads the update and verifies it against Livewire's update key. It **does not close the app**. Save your work and quit when you're ready; installation waits until Livewire is closed. **No** skips the download. You can turn off launch checks in **Settings → Updates**.

## Feedback

Found a bug? [Open an issue](https://github.com/1CRWND/cc-livewire-releases/issues/new/choose) with your operating system, Livewire version, the steps you took, and what you expected to see. For rendering problems, include your GPU and media type. The [tester guide](TESTING.md) explains what else helps and how to keep private project details out of a report.

This repository hosts public builds, release notes, and feedback. The application source is private.
