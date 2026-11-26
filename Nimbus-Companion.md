# Nimbus Companion

Nimbus is an original fluffy 5-puff cloud character rendered natively in WPF using `DrawingContext` (`NimbusEngine` + `NimbusCompanion` UserControl) driven by `CompositionTarget.Rendering` only while loaded and visible, preserving BrimDeck's low idle CPU and memory footprint.

## Placements
- **Collapsed Notch / Pill (`_compactNimbus`)**: A compact Nimbus cloud placed in the always-on notch (or disabled via **Collapse idle notch to Nimbus only** in Settings) and alongside quota rings, music controls, and the clock.
- **Expanded Toolbar (`ExpandedNimbus`)**: A `36×36` DIP interactive Nimbus centered beside the toolbar clock with a live status & quota chip and Quick Ask trigger.
- **Desktop Roaming (`DesktopNimbusWindow`)**: Drag Nimbus out of the island to place him anywhere on your desktop with auto-fading speech bubbles.

## Animation States
| State | Color Tint | Eyes | Badge / Particles |
|---|---|---|---|
| `Idle` | Sky-white / soft sky-blue (`#BAE0FF`) | `Pill` + catchlights (auto-blink, ambient look, gentle float) | — |
| `Working` | Sky Blue (`#38BDF8`) | `Pill` + catchlights | Animated `dots` badge |
| `Thinking` | Indigo (`#818CF8`) | `Pill` (looking up-right) | Animated `dots` badge |
| `Searching` | Teal (`#2DD4BF`) | `Pill` (scanning) | Animated `dots` badge |
| `Approval` | Amber (`#FBBF24`) | `Wide` + vertical bounce | `!` badge |
| `Question` | Cyan (`#22D3EE`) | `Pill` + head tilt | `?` badge |
| `Error` | Coral Red (`#F87171`) | `Flat` + horizontal shake | `dot` badge |
| `Finished` | Emerald (`#34D399`) | `Happy` + 360° roll | `spark` particles |
| `RateLimit` | Orange (`#FB923C`) | `Tired` | `sweat` particles |
| `Sleeping` | Slate Blue (`#94A3C6`) | `Closed` + breathing | Floating `z` particles |
| `Dizzy` | Orchid (`#E879F9`) | `Spiral` + double roll | — |

## Interactive Gestures
- **Hover**: Eyes smoothly track the cursor position.
- **Single-click**: Opens the Dynamic Island or triggers **Nimbus Quick Ask** / wave greeting (`Greet`).
- **Rapid triple-click**: Triggers `Dizzy` (spiral eyes + double roll) before returning to `Idle`.
- **Right-click**: Unified Wardrobe & Quick Controls menu (outfits, emotes, sounds, Do Not Disturb, desktop roaming, and Nimbus Settings).
