# Kurenai Camera: build plan

Draft for review, 16 December 2026

## What version 1 does

Design A, the Shell panel. Photography comes first and video second.

- **Minimal mode:** live preview, shutter, timer, Photo/Video switch and last-shot thumbnail.
- **Pro mode:** Exposure, Colour and Assist tabs. Assist holds grid, histogram, timer and preview mirroring.
- **Review:** recent shots, open folder, copy, and delete to trash.
- **Colour:** dynamic colour is on by default. With it off, or without the shell, the app uses the built-in Kurenai palette with a vermilion accent.

Left out of version 1: RAW, zoom, focus, gain, filters and the other video nodes on the camera.

## How it's built

It is a separate Quickshell config, `kurenai-camera`, like your Settings app, so it runs even with the shell stopped.

| Part | Job |
| --- | --- |
| Qt Multimedia | Preview, photos and recording at 1280×720 MJPG |
| `v4l2-ctl` | Every Pro control, using the names your webcam reported |
| `Theme.qml` | Copied unchanged from the shell, so colours and spacing match |
| `CameraColors.qml` | Switches between shell colours and the built-in palette without editing `Theme.qml` |
| `bin/kurenai-camera` | Launcher with a `--debug` option, plus a desktop entry |

I suggest keeping it in the Kurenai repo as an optional installer item that can also be copied on its own.

## Rules the app follows

- It saves the camera's settings on launch and restores them on close, so manual exposure doesn't carry into your video calls. A crash can skip this, so there is also a Reset button.
- It switches to manual exposure or manual white balance before setting their values.
- A control that can't be used is dimmed and says why.
- The preview is mirrored like a mirror. Saved files are not, unless you choose it.
- Photos go to `~/Pictures/Kurenai Camera` and videos to `~/Videos/Kurenai Camera`.
- Space takes a photo or starts and stops recording. `P` switches Minimal and Pro.

## Risks to test first

| Unknown | If it fails |
| --- | --- |
| Camera preview works inside Quickshell | Stop and choose another approach together |
| Qt leaves `v4l2-ctl` values alone | Apply them again after the camera starts |
| A live histogram is cheap enough. It needs preview grabs a few times a second | Show the histogram only in Review |
| Recording pause and snapshot-while-recording work | Hide whichever button doesn't |
| Your microphone is detected | Record silently and show "No microphone" |

## Build order

| Stage | You get | Done when |
| --- | --- | --- |
| 0. Test build | A bare window that answers the first two risks | You see the preview and a changed brightness stays |
| 1. Minimal photo | The everyday camera with both colour modes | A photo saves and colours follow the wallpaper |
| 2. Review | Thumbnails and file actions | Delete lands in the trash |
| 3. Pro | All three tabs | Settings are restored after closing |
| 4. Video | Record, stop, and whatever passed testing | A clip plays back with correct timing |
| 5. Shell integration | Installer item, launcher entry, short docs | Install and removal both work cleanly |

Each stage waits for your test on the real machine, because I can check syntax here but can't use your camera or desktop.

## Safety and undo

Everything installs under your home folder, apart from packages. Stage 0 lives in its own folder, and deleting that folder removes it. Your `hyprland.lua` is not touched before stage 5.

## Before stage 0

Run this and send me the output:

```bash
pacman -Q quickshell qt6-multimedia qt6-multimedia-ffmpeg v4l-utils wl-clipboard
```

Any package reported as missing can be added during a normal upgrade with `sudo pacman -Syu --needed` followed by its name.
