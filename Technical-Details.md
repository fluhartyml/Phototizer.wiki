# Technical Details

## Architecture

Five files, no model layer, no persistence, no settings screen.

| File | Role |
|---|---|
| `PhototizerApp.swift` | `@main` entry point |
| `ContentView.swift` | The entire UI: one button, one status line |
| `DocumentScannerView.swift` | `UIViewControllerRepresentable` around `VNDocumentCameraViewController`; returns `[UIImage]`, one per captured page |
| `PhotoSaver.swift` | Add-only write of each image to the camera roll |
| `Phototizer_DeveloperNotes.swift` | Design history and decisions, compiled but inert |

There is nothing to configure, so there is nothing to store.

## Scanning

`VNDocumentCameraViewController` supplies the whole capture experience — edge detection, perspective correction, multi-page capture, filters, retake — and returns a `VNDocumentCameraScan`. The app walks `pageCount` and pulls `imageOfPage(at:)` for each one.

The scanner's filter control defaults to colour, which is what a photographic print needs. Nothing in the app overrides it.

### The one thing VisionKit will not give up

**Flash state is not settable.** `VNDocumentCameraViewController` owns its own UI and exposes no API to preset the flash, so turning it off is the user's job every session — which is exactly the kind of step this app exists to delete.

That is the strongest argument for eventually replacing VisionKit with `AVCapturePhotoOutput` plus `VNDetectRectanglesRequest` and manual perspective correction: more work, but the flash becomes ours to force off permanently.

## Saving

```swift
try await PHPhotoLibrary.shared().performChanges {
    PHAssetChangeRequest.creationRequestForAsset(from: image)
}
```

Authorisation is requested for `.addOnly`. The app can create assets and cannot fetch, modify or delete anything.

**No album is created.** `PHAssetCollectionChangeRequest` requires read/write access to the entire library. The camera roll was the destination asked for, so the smaller permission is also the correct one.

**No location is written.** `creationRequestForAsset(from:)` attaches none, and none is added. The system camera-location setting remains the single authority on whether a photograph carries a location.

## Deployment target

**iOS 16.0**, which is the real floor rather than a conservative guess:

- `VNDocumentCameraViewController` — iOS 13
- Add-only Photos authorisation — iOS 14

Nothing in the app is newer than that. The target moves to iOS 27 when feature work begins that needs it.

## Build

- Xcode 27.0
- Swift 5.0, SwiftUI
- Single target, no test targets yet
- Bundle identifier `com.nightgard.Phototizer`
- Universal (iPhone and iPad)

## Verified

Built, installed and launched first try on an iPhone 14 Pro Max running iOS 27. Two prints scanned and written to the camera roll, confirmed on the device rather than assumed.
