# Chromapedia

> A native **iOS color encyclopedia** built with **SwiftUI** and **AVFoundation** — explore 300+ named colors, blend with realistic spectral mixing, and identify real-world colors using the live camera.

---

## Screenshots

<p align="center">
  <img src="https://raw.githubusercontent.com/Vanshbansal-7/Chromapedia/main/screenshots/explore_color_library.jpeg" width="240" alt="Explore Color Library" />
  <img src="https://raw.githubusercontent.com/Vanshbansal-7/Chromapedia/main/screenshots/mix_lab.jpeg" width="240" alt="Mix Lab" />
  <img src="https://raw.githubusercontent.com/Vanshbansal-7/Chromapedia/main/screenshots/identify_camera.jpeg" width="240" alt="Identify via Camera" />
</p>

---

## Project Overview

Chromapedia brings color exploration, physical-inspired color mixing, and live camera color identification together inside one clean iOS 17+ SwiftUI application following the **MVVM** architecture. It is packaged both as a **Swift Playgrounds** app (`Chromapedia.swiftpm`) and an **Xcode** project (`Chromapedia/Chromapedia.xcodeproj`).

---

## Key Features

- **Explore — Color Library**
  - Browse **300+ named colors** with HEX, RGB, and HSL values (copy-to-clipboard).
  - View **Tones & Shades**, Trending, and Classic palettes.
  - Save favorite colors locally for quick access.
- **Mix Lab — Spectral Color Mixing**
  - Blend **2 or 3 colors** using spectral mixing calculations (`SpectralMixer.swift`).
  - Enter colors via **HEX code** or color picker.
  - Preview real-time blend results with nearest named color approximation and presets.
- **Identify — Live Camera Color Detection**
  - Real-time camera viewfinder powered by **AVFoundation** with crosshair targeting.
  - Live **HEX & RGB** readout and nearest color-name matching.

---

## Technology Stack

| Layer | Technology |
| :--- | :--- |
| **Language** | Swift 5 |
| **UI Framework** | SwiftUI |
| **Platform** | iOS 17.0+ (iPhone & iPad) |
| **Architecture** | MVVM |
| **Camera** | AVFoundation |
| **Project Format** | Swift Playgrounds (`Package.swift`) & Xcode |
| **License** | MIT |

---

## Application Architecture

```mermaid
flowchart TD
    App["ChromaLearnApp (Tab Navigation)"]
    App --> Library["ColorLibraryView"]
    App --> MixLab["MixingLabView"]
    App --> Camera["CameraColorView"]

    Library --> Models["ColorModels (Data & Favorites)"]
    MixLab --> Mixer["SpectralMixer + ColorMath"]
    Camera --> CamModel["CameraModel (AVFoundation)"]
    CamModel --> Math["ColorMath (HEX / RGB / Matching)"]
    Library --> Shared["SharedComponents + CustomShapes"]
```

### Live Camera Identification Flow

```mermaid
flowchart LR
    Feed["AVFoundation Live Frame"] --> Sample["Sample Center Crosshair Pixel"]
    Sample --> Convert["Convert to RGB / HEX"]
    Convert --> Match["Nearest Named Color Lookup"]
    Match --> UI["Display Readout + Copy / Save"]
```

---

## Folder Structure

```text
Chromapedia/
├── Chromapedia.swiftpm/        # Swift Playgrounds / SPM app package
│   ├── Package.swift
│   └── Sources/
│       ├── ChromaLearnApp.swift
│       ├── Assets.xcassets/    # AppIcon slots (Light, Dark, Tinted)
│       ├── Models/ColorModels.swift
│       ├── Utilities/
│       │   ├── ColorMath.swift
│       │   ├── CustomShapes.swift
│       │   └── SpectralMixer.swift
│       └── Views/
│           ├── Camera/ (CameraColorView.swift, CameraModel.swift)
│           ├── Components/SharedComponents.swift
│           ├── Library/ColorLibraryView.swift
│           └── MixLab/MixingLabView.swift
├── Chromapedia/                # Xcode project wrapper
│   └── Chromapedia.xcodeproj/
├── screenshots/                # App screenshots
├── LICENSE
├── .gitignore
└── README.md
```

---

## Installation & How to Run

### Requirements
- **Xcode 16.0+** or **Swift Playgrounds 4.5+**
- **iOS 17.0+** *(physical iPhone/iPad required for live camera features)*

### Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/Vanshbansal-7/Chromapedia.git
   ```
2. Open `Chromapedia.swiftpm` in **Xcode** or **Swift Playgrounds** (or `Chromapedia/Chromapedia.xcodeproj` in Xcode).
3. Select a target device and press **Run (`⌘ + R`)**.

---

## Important Implementation Details

- **Permissions:** Requires **Camera** permission to detect colors in the real world (declared in `Package.swift` and `Info.plist`).
- **App Icons:** `AppIcon.appiconset` intentionally maintains separate image files referenced by `Contents.json` for iOS **Light**, **Dark**, and **Tinted** home-screen icon appearances.

---

## Project Status

**Completed v1.0** — Core color library, spectral mixer, and live camera detector are implemented.

## Future Improvements

- Consolidate shared Swift sources between `Chromapedia.swiftpm` and `Chromapedia/` into one single source of truth
- Add unit tests for `ColorMath` and `SpectralMixer`
- Support exporting custom mixed palettes

## License & Author

- Released under the [MIT License](./LICENSE).
- **Vansh Bansal** — [Portfolio](https://the-backstory-portfolio.vercel.app) | [GitHub](https://github.com/Vanshbansal-7) | [LinkedIn](https://www.linkedin.com/in/vansh-bansal0210)
