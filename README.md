# CC Livewire

**AI disclosure:** CC Livewire is developed with assistance from AI coding tools.

CC Livewire is a motion graphics and compositing app for Windows, with preview builds for macOS and Linux. Build the image in a node graph, then decide when things happen on the timeline. A composition can hold several scenes, so you can edit one shot without losing its place against the soundtrack.

## What's new in [0.5.0](https://github.com/1CRWND/cc-livewire-releases/releases/tag/v0.5.0)

- **Fluid 2.** Emit Ink and Smoke from closed shapes, animate obstacles through the flow, and loop simulations without cross-fading rendered frames.
- **Compose.** Edit layer timing and curves together, retime scenes, and build depth with a 2.5D camera. Layer backgrounds and keyframes now stay inside the timeline.
- **Edit.** Switch scenes, compare previews side by side, and use the node heatmap to spot expensive operations. Preview controls are centered in both Edit and Compose.
- **Procedural tools.** Offset paths with Shape Offset, turn instances into editable geometry with Realize Instances, and inspect falloffs with Field Remap and Field Preview.
- **Searchable Help.** Press F1 to search node documentation, guides and copyable expressions. Try “round” or “posterize time”.

## Downloads · 0.5.0

| Platform | Download | Graphics |
| --- | --- | --- |
| Windows 64-bit | [0.5.0 installer (.exe)](https://github.com/1CRWND/cc-livewire-releases/releases/download/v0.5.0/CC-Livewire-Setup.exe) | Direct3D 12 |
| macOS · Apple Silicon | [0.5.0 preview (.dmg)](https://github.com/1CRWND/cc-livewire-releases/releases/download/v0.5.0/CC-Livewire-0.5.0-macos-arm64.dmg) | Metal |
| macOS · Intel | [0.5.0 preview (.dmg)](https://github.com/1CRWND/cc-livewire-releases/releases/download/v0.5.0/CC-Livewire-0.5.0-macos-x86_64.dmg) | Metal |
| Ubuntu 24.04 · x86-64 | [0.5.0 preview (.deb)](https://github.com/1CRWND/cc-livewire-releases/releases/download/v0.5.0/CC-Livewire-0.5.0-linux-amd64.deb) | Vulkan |

### SHA-256

```
4cedf0ac7b730bc5a1ddc8f0852f55e5c393b5d5e51c4ad23fc99716fca2e3d3  CC-Livewire-Setup.exe
fdd15e2e9fe0aba34b336cf224b15cdf467143e89bfde1d01ffd3849df44e12c  CC-Livewire-Setup.exe.sig
699298b8716d99bb7be6b9b6efafae2c370dad0792eeb9c80c765d142e16cc41  CC-Livewire-0.5.0-linux-amd64.deb
b8e91d7115e595db853ce10dee8b2d0589fbcdcb001d909415e84a81a8d18bb6  CC-Livewire-0.5.0-macos-arm64.dmg
d18320b1c16e386fee459cbdc22ecbcde8a41f79e04e66e195de23e417f41345  CC-Livewire-0.5.0-macos-x86_64.dmg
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
