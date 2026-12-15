# ZenAvatar

Deterministic SwiftUI avatar library for Apple platforms.

## Overview

ZenAvatar generates deterministic geometric (`.beam`) and character (`.mascot`) avatars from a string `seed`, `AvatarPalette`, `AvatarVariant`, and `AvatarShape` (`.circle` or `.square`). Same seed and palette always produce the same avatar via a deterministic FNV-1a + Xorshift64 RNG (`AvatarRNG`).

## Tech Stack

- **Language & Toolchain:** Swift (`swift-tools-version: 5.9` in `Package.swift`; CI and `README.md` target Swift 6.2)
- **Frameworks:** `SwiftUI`, `Foundation`, `XCTest` (tests)
- **Platforms:** iOS 15+, macOS 12+
- **Build & Packaging:** Swift Package Manager (`Package.swift`); generated `ZenAvatar.xcodeproj` / `Workspace.xcworkspace` (gitignored)
- **Dependencies:** None (zero external package dependencies)

## Project Structure

- `Package.swift` — SwiftPM manifest defining library target `ZenAvatar` and test target `ZenAvatarTests`.
- `Sources/ZenAvatar/`
  - `AvatarView.swift` — Public SwiftUI `AvatarView`, `AvatarVariant` (`.beam`, `.mascot`), `AvatarShape` (`.circle`, `.square`), and private `Canvas`-based `BeamAvatar` / `MascotAvatar` renderers.
  - `AvatarPalette.swift` — Public `AvatarColor` (with named static presets and `Sendable` / `Equatable` conformance) and `AvatarPalette` (cyclic color lookup and `.default` 12-color fallback).
  - `AvatarRNG.swift` — Internal deterministic PRNG (`AvatarRNG`) seeded with 64-bit FNV-1a hashing and Xorshift64.
  - `AvatarRecipe.swift` — Internal `BeamRecipe` generator for `.beam` geometry/transform parameters in a 36×36 coordinate space.
  - `MascotRecipe.swift` — Internal `MascotRecipe` generator selecting from 10 archetypes and 10 presets each for tile, body, eyes, mouth (smile/laugh), tuft, and framing.
  - `BeamAvatarPreviewHost.swift` — Internal SwiftUI `#Preview` host (`BeamAvatarPreviewHost`) for Xcode previews of `.beam` and `.mascot` grids.
- `Tests/ZenAvatarTests/ZenAvatarTests.swift` — `XCTest` suite verifying determinism, palette cycling/fallback, recipe parameter ranges, and mascot archetype counts.
- `.github/workflows/ci.yml` — GitHub Actions CI running `swift test` on `macos-15` with Swift 6.2.

## Commands

- Run tests (from `.github/workflows/ci.yml`):
  ```sh
  swift test
  ```
- Build package (standard SwiftPM):
  ```sh
  swift build
  ```

## Conventions & Notes

- **Seed normalization:** `AvatarView.init` trims whitespace/newlines from `seed` and falls back to `"Player"` if the trimmed string is empty.
- **Palette behavior:** `AvatarPalette` falls back to `AvatarPalette.default` when initialized with an empty array, and wraps out-of-bounds indices cyclically via modulo arithmetic (`color(at:)`).
- **Rendering coordinates:** Both `BeamAvatar` and `MascotAvatar` render inside SwiftUI `Canvas` using a normalized `36×36` unit grid scaled to `size`.
- **Mascot body colors:** Unlike `.beam` (which colors both background and wrapper from `palette`), `.mascot` uses `palette` only for the mixed background tile and draws the mascot body, blush, smile, and tuft with fixed `AvatarColor` constants.
- **Concurrency:** Public API types (`AvatarVariant`, `AvatarShape`, `AvatarColor`, `AvatarPalette`) conform to `Sendable`.
- **Generated Xcode artifacts:** `ZenAvatar.xcodeproj/`, `Workspace.xcworkspace/`, and `Derived/` are listed in `.gitignore`—avoid committing them and keep `Package.swift` as the source of truth.
