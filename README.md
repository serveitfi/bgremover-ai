# Background Remover AI

A native macOS app (SwiftUI) that removes image backgrounds on-device using Apple's Vision framework
(`VNGenerateForegroundInstanceMaskRequest`), with **AI Select**: click any part of the image and an
on-device Segment Anything model (SAM 2.1 Small, Core ML) selects exactly that part. Everything runs
locally; no image ever leaves the Mac and no network connection is needed.

Requires macOS 14+ and Xcode 15+.

## Run

```sh
./scripts/fetch-model.sh   # one-time: download the AI model (~90 MB) into Models/ (git-ignored)
swift run                  # quick dev run
open Package.swift         # or open in Xcode and press ⌘R
./scripts/build-app.sh     # builds "build/Background Remover AI.app" (universal, model bundled; fetches it if needed)
./scripts/package.sh       # also creates dist/BackgroundRemoverAI-<version>.dmg and .zip for sharing
```

## Sharing

The app is a universal binary and runs on Apple Silicon and Intel Macs with macOS 14 (Sonoma) or later.

Without a Developer ID signature, macOS blocks the app the first time it is opened on another Mac.
Recipients open it once with: double-click → "Done" → **System Settings → Privacy & Security →
Open Anyway**. After that it opens normally.

To remove that step, sign and notarize with a paid Apple Developer account:

```sh
xcrun notarytool store-credentials notary   # one-time: Apple ID + app-specific password
SIGN_IDENTITY="Developer ID Application: Your Name (TEAMID)" NOTARY_PROFILE=notary ./scripts/package.sh
```

## Features

- Drag and drop an image onto the window, or press ⌘O
- Original and result shown side by side, with a checkerboard behind transparent areas, or a solid
  editor background of your choice (White, Black, Lime Green or any custom colour) to spot leftovers
  more easily. Saved and copied images stay transparent
- The image opens with **nothing removed**: press **Remove Background** (⌘B) to remove it automatically
  (Vision finds the subject in the background meanwhile), and/or select exactly what to remove with the tools
  below. Removals made before ⌘B stay removed
- **Select** tool (S) with **AI Select** (on by default, ✨ AI button):
  - hover to preview what a click would select (red = will be removed, green = will come back)
  - click any part (a hand, a sleeve, one of two touching objects) to remove it; click a removed
    area to bring it back
  - ⇧-click to grow the last selection to include another spot, ⇧⌥-click to cut a spot out of it
    (e.g. click the hand, then ⇧⌥-click the object it holds)
  - the image is prepared for AI in the background when it opens (well under a second on Apple Silicon);
    each click then takes about 50 ms
  - **⌘-click** to keep only the clicked part and remove everything else (e.g. one object in a busy
    photo; the highlight turns green while ⌘ is held); ⇧-click / ⇧⌥-click afterwards grows or shrinks what is kept.
    To keep several objects, ⌘-click the first, then click each of the others to bring it back
- **Update check**: at launch the app asks GitHub whether a newer version has been released and, if so,
  offers to open the download page. Nothing is sent except that request, and without a network
  connection it stays silent. **Help ▸ Check for Updates…** checks on demand
- **Help menu**: Background Remover AI Help (⌘?) explains every tool and shortcut; Third-Party Notices
  shows the AI model's licence
- **Show Removed Areas Faintly** (eye button or ⇧⌘R) shows the original faintly where things were
  removed, so removed objects are easy to find and click back. Saved and copied images are not affected
  - turn AI off to click Vision's whole objects instead (⌘-click keeps only that object)
  - drag a lasso to remove just the area inside it (hold ⌥ to restore instead, ⌘ to keep only the inside)
- Brush editing on the result: **Erase** (E) removes unwanted objects, **Restore** (R) brings areas back;
  `[` / `]` change brush size, **Feather** (Off / Small / Medium / Large) gives the brush a soft edge
  that fades out at the brush circle (a dashed inner circle shows where the fade starts),
  ⌘Z / ⇧⌘Z undo and redo, "Reset Edits" returns to the untouched image
- Zoom the result for precise edits: pinch or ⌘/⌥-scroll zooms at the pointer (up to 3200%),
  scroll or hold Space and drag to move around, ⌘= / ⌘− / ⌘0 to zoom in / out / fit
- **Crop** tool (C), applied when saving or copying:
  - modes: No Crop, Fit Subject (with padding), Custom
  - Custom crop: drag handles or the whole rectangle, drag outside it to draw a new one,
    or type exact X / Y / W / H values in pixels
  - aspect ratio presets (Free, Original, 1:1, 4:3, 3:4, 3:2, 2:3, 16:9, 9:16) and "Fit to Subject"
- Save as PNG (⌘S) or copy the result (⇧⌘C)

## Layout

| File | Purpose |
|---|---|
| `Sources/BackgroundRemoverAI/BackgroundRemoval.swift` | Vision-based removal, plus image load/PNG export |
| `Sources/BackgroundRemoverAI/Segmenter.swift` | On-device SAM 2.1 click-to-segment (Core ML) |
| `Sources/BackgroundRemoverAI/RemoverModel.swift` | App state, background processing, open/save/copy |
| `Sources/BackgroundRemoverAI/ZoomGeometry.swift` | Editor zoom and pan math |
| `Sources/BackgroundRemoverAI/CropGeometry.swift` | Crop modes, aspect ratios and crop-rectangle math |
| `Sources/BackgroundRemoverAI/ContentView.swift` | UI |
| `Sources/BackgroundRemoverAI/BackgroundRemoverAIApp.swift` | App entry point and menu commands |
| `Sources/BackgroundRemoverAI/HelpView.swift` | Help window (Help ▸ Background Remover AI Help) |
| `Sources/BackgroundRemoverAI/UpdateChecker.swift` | Update check against the public releases repo |
| `Resources/Info.plist` | Bundle metadata used by `build-app.sh` |
| `Resources/ThirdPartyNotices.txt` | Licence notice for the bundled SAM 2.1 model (Apache 2.0), copied into the app |
| `scripts/release.sh` | Bumps the version, packages, and publishes a GitHub release to the public releases repo |
| `releases-repo/README.md` | README for the public releases repo (copy it there when it changes) |
| `scripts/fetch-model.sh` | Downloads and compiles the SAM 2.1 Small Core ML model into `Models/` |
| `Resources/AppIcon.icns` | App icon, generated by `scripts/make-icon.sh` from `scripts/make-icon.swift` |

## AI model

AI Select uses Meta's [SAM 2.1](https://github.com/facebookresearch/sam2) Small, in Apple's Core ML
conversion ([apple/coreml-sam2.1-small](https://huggingface.co/apple/coreml-sam2.1-small), Apache 2.0).
`scripts/fetch-model.sh` downloads a pinned revision and compiles it. The app looks for the models in
the folder named by `BGREMOVER_MODELS` (if set), then in its bundle (`Contents/Resources/Models`), then
in `Models/compiled` above the executable (for `swift run`). If they are missing, the AI button is disabled and the
Select tool works with Vision objects as before.

## Next steps

- If you need better edges (hair, fur), swap in a Core ML model such as BiRefNet or RMBG converted with
  `coremltools` inside `BackgroundRemover.detectSubjects`
- Before distributing, set a real bundle ID in `Info.plist` and sign with a Developer ID
