# CC Livewire

**AI disclosure:** CC Livewire is developed with assistance from AI coding tools.

CC Livewire is a Windows motion graphics and compositing app. Build the image in a node graph, then decide when things happen on the timeline. A composition can hold several scenes, so you can edit one shot without losing its place against the soundtrack.

[**Download for Windows**](https://github.com/1CRWND/cc-livewire-releases/releases/latest/download/CC-Livewire-Setup.exe) · [Release notes](https://github.com/1CRWND/cc-livewire-releases/releases) · [Report a problem](https://github.com/1CRWND/cc-livewire-releases/issues/new/choose)

## What can I make with it?

- **Animated vector artwork.** Import an SVG as a shape, combine silhouettes with booleans, and animate a fill or a stroke.
- **Beat-timed sequences.** Select the layers you want to animate, capture a keyframe pattern, and use Live Taps to place it against the music.
- **Layered composites.** Bring in an image sequence or multilayer EXR, combine passes, apply PostFX, and send the result to the render queue.

## Try your first scene

You'll need **64-bit Windows and a Direct3D 12-capable GPU**. Back up projects created in preview versions before upgrading.

1. Download **CC-Livewire-Setup.exe** from the [latest stable release](https://github.com/1CRWND/cc-livewire-releases/releases/latest). The source-code ZIP is not the app.
2. Run the installer and open **CC Livewire** from Start. Livewire installers do not have a Windows publisher certificate, so Windows may show **Unknown publisher**. Only use installers from this repository and respect your device's security policy.
3. Choose **Start tour** on first launch, or replay it from **CC LIVEWIRE → Getting started…**. Open **CC LIVEWIRE → Snippets…**, pick an example, and scrub the timeline to see how its graph and keyframes work together. Use **Save as…** to keep your own `.CCLW` copy.

## Will an update interrupt my session?

**No.** Livewire checks for updates on launch. Stable builds only offer stable releases. **Yes** downloads the update and verifies it against Livewire's update key. It **does not close the app**. Save your work and quit when you're ready; installation waits until Livewire is closed. **No** skips the download. You can turn off launch checks in the **CC LIVEWIRE** menu.

## Feedback

Found a bug? [Open an issue](https://github.com/1CRWND/cc-livewire-releases/issues/new/choose) with your Livewire version, the steps you took, and what you expected to see. For rendering problems, include your GPU and media type. The [tester guide](TESTING.md) explains what else helps and how to keep private project details out of a report.

This repository hosts public builds, release notes, and feedback. The application source is private.
