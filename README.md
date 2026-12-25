# CC Livewire

**AI disclosure:** CC Livewire is developed with assistance from AI coding tools.

CC Livewire is a motion graphics and compositing app for Windows, with preview builds for macOS and Linux. Build the image in a node graph, then decide when things happen on the timeline. A composition can hold several scenes, so you can edit one shot without losing its place against the soundtrack.

## What's new in [0.4.2](https://github.com/1CRWND/cc-livewire-releases/releases/tag/v0.4.2)

- **Interactive walkthrough.** Build a glowing grid in a separate practice composition. Set keyframes, shape an animation curve, and explore Compose, Export and Snippets. The guide checks your connections as you go.
- **Clearer guidance.** The guide stays visible while you add nodes, highlights sockets and values, and makes room for wires and Preview. A white pointer and orange outline draw attention to the active Curves control.
- **Node Browser.** Colored dots show the primary input on the left and output on the right. Hover a node to see the data types.
- **Dark mode.** Livewire keeps its dark interface even when Windows uses a light theme.
- **Timeline.** Fixed a case where scrubbing could add an unintended keyframe when a numeric field clamped an interpolated value.

## Downloads · 0.4.2

| Platform | Download | Graphics |
| --- | --- | --- |
| Windows 64-bit | [0.4.2 installer (.exe)](https://github.com/1CRWND/cc-livewire-releases/releases/download/v0.4.2/CC-Livewire-Setup.exe) | Direct3D 12 |
| macOS · Apple Silicon | [0.4.2 preview (.dmg)](https://github.com/1CRWND/cc-livewire-releases/releases/download/v0.4.2/CC-Livewire-0.4.2-macos-arm64.dmg) | Metal |
| macOS · Intel | [0.4.2 preview (.dmg)](https://github.com/1CRWND/cc-livewire-releases/releases/download/v0.4.2/CC-Livewire-0.4.2-macos-x86_64.dmg) | Metal |
| Ubuntu 24.04 · x86-64 | [0.4.2 preview (.deb)](https://github.com/1CRWND/cc-livewire-releases/releases/download/v0.4.2/CC-Livewire-0.4.2-linux-amd64.deb) | Vulkan |

### SHA-256

```
9c0db26a73b884484bee12e1641df56a410d56ea5efcacad604e7676dbf5f852  CC-Livewire-Setup.exe
ec6551496540fb357fb8f7de3674fa37024524ee3681bfc091629a503e8a42ad  CC-Livewire-Setup.exe.sig
507146c37915a0dd48385645b4901dc74bea7934433c58ac050a4008c085052d  CC-Livewire-0.4.2-linux-amd64.deb
8f8cfdc4c313bc898a9b585f550e247f5eff54cfa2b08251d3d60b98da68455a  CC-Livewire-0.4.2-macos-arm64.dmg
d124496fb860316afe23c900a54eac89d5bafcba909c18ba7c194d80a2298f18  CC-Livewire-0.4.2-macos-x86_64.dmg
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
