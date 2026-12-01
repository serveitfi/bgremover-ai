# Background Remover AI

A Mac app that removes image backgrounds, with **AI Select**: click any part of a picture (a hand, a
sleeve, one of two touching objects) and it is selected exactly. Everything runs on your Mac, and
your images are never uploaded.

**[⬇ Download the latest version](https://github.com/serveitfi/bgremover-ai/releases/latest)**:
choose the `.dmg` (or the `.zip`) under *Assets*.

This repository only hosts the downloads. The app's source code is not public.

## Requirements

- macOS 14 (Sonoma) or later
- Apple Silicon or Intel Mac (one universal app for both; AI Select is slower on Intel)

## Install

1. Open the downloaded `.dmg` and drag **Background Remover AI** to **Applications**.
   (With the `.zip`: double-click it and move the app to Applications.)
2. Open the app. macOS says it can't check the app for malicious software, because it isn't signed
   with an Apple Developer ID. Click **Done**.
3. Open **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to
   "Background Remover AI", then confirm.

After that it opens normally. Repeat steps 2–3 after installing a new version.

## What it does

- Opens with nothing removed. **Remove Background** (⌘B) removes it automatically, or choose exactly
  what to remove:
  - **AI Select**: click any part to remove it (click again to bring it back), **⌘-click** to keep
    only that part and remove everything else, ⇧-click / ⇧⌥-click to grow or shrink a selection
  - **Lasso**: drag around an area to remove it, ⌥-drag to bring removed parts back, ⌘-drag to keep
    only the inside
  - **Colour**: click a colour to remove it everywhere it touches, ideal for logos and plain
    backgrounds (with a tolerance setting)
  - **Erase** and **Restore** brushes with an optional soft edge
- **Crop** with aspect ratio presets or exact pixel values, applied when saving
- Zoom up to 3200% for detailed edits; hold **O** to compare with the original; show removed areas
  faintly; choose the editor background
  (checkerboard, white, black, lime green or any colour)
- Open by dropping an image on the window, ⌘O, or pasting a screenshot or copied image (⌘V)
- Save as PNG, HEIC or TIFF with a transparent background, or as JPEG with a white or chosen
  background colour (⌘S), copy the result (⌘C), or drag it from the
  toolbar thumbnail straight into Finder, Mail, Keynote or a chat
- **Help → Background Remover AI Help** (⌘?) explains every tool and shortcut

## Updates

When it starts, the app checks this page for a newer version and, if there is one, offers to open the
download page. Without an internet connection it skips the check silently. You can also check any time
with **Help → Check for Updates…**. Install updates the same way as above.

## Privacy

All image processing happens on your Mac. The only network request the app makes is the update check
to GitHub described above; it sends no images or personal data.

## Licences

AI Select uses Meta's [SAM 2.1](https://github.com/facebookresearch/sam2) Small model in Apple's Core ML
conversion ([apple/coreml-sam2.1-small](https://huggingface.co/apple/coreml-sam2.1-small)), licensed
under Apache 2.0. The full notice is in the app under **Help → Third-Party Notices**.
