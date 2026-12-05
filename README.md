# VirtualTouch AI

VirtualTouch AI is a native macOS utility that uses a webcam, Apple Vision landmarks, local prediction, and Core Graphics to control the cursor with finger and arm movement.

## Download

**Current beta: Build 15 (`BETA 1.6.1`) — macOS 11 compatible**

- [Download VirtualTouch AI Build 15 DMG](Release/VirtualTouch-AI-Beta-1.6.1-Build-15.dmg)

Previous releases: [Build 14](Release/VirtualTouch-AI-Beta-1.6-Build-14.dmg) · [Build 13](Release/VirtualTouch-AI-Beta-1.5.4-Build-13.dmg)

Open the DMG and drag `VirtualTouch AI.app` into `Applications`. On first launch, grant Camera and Accessibility access.

## Requirements

- macOS 11.0 or later
- Intel or Apple Silicon Mac
- Built-in or external webcam
- Camera permission
- Accessibility permission for cursor movement and clicks

Build 15 targets macOS 11 and later using Apple hand pose APIs available on macOS 11.

## Features

- Direct index-finger cursor tracking
- 35 FPS Vision hand-processing target
- Wrist, arm, and trajectory click estimation
- Flick, pinch-to-drag, swipe, dwell, and voice click/left commands
- Voice Stop command
- Full-screen nine-target calibration
- Bottom-right draggable/resizable session overlay
- End Session control
- Tutorial and diagnostics pages
- Local calibration storage; no app-operated analytics or cloud-AI integration

## Setup Guides

- [Installation and first launch](docs/INSTALLATION.md)
- [Camera and Accessibility setup](docs/PERMISSIONS.md)
- [Calibration guide](docs/CALIBRATION.md)
- [Gesture and click guide](docs/GESTURES.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)
- [Build and release guide](docs/BUILD.md)

## Build from Source

```sh
ruby generate_project.rb
DEVELOPER_DIR='/Volumes/Other Storage/Xcode.app/Contents/Developer' xcodebuild \
  -project VirtualTouchAI.xcodeproj \
  -scheme VirtualTouchAI \
  -configuration Release \
  build CODE_SIGNING_ALLOWED=NO
```

Package the app:

```sh
./create_dmg.sh
```

## Privacy

Camera frames and hand-pose landmarks are processed locally with Apple Vision, and calibration data is stored locally. Voice commands use Apple's Speech framework; this app does not require on-device recognition, so speech processing may use Apple-provided services depending on OS support and settings. The repository contains no app-operated analytics or cloud-AI integration. Review Apple's current Speech privacy information and macOS settings before enabling voice commands.
