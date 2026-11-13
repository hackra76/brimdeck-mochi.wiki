# Mochi Companion

Mochi is rendered natively in WPF using `DrawingContext` (`MochiEngine` + `MochiCompanion` UserControl) driven by `CompositionTarget.Rendering` only while loaded and visible, preserving BrimDeck's low idle CPU and memory footprint.

## Placements
- **Collapsed Pill (`CompactMochi`)**: A `22×22` DIP mini Mochi placed into `CompactSpacing` alongside quota rings, music controls, and the clock.
- **Expanded Toolbar (`ExpandedMochi`)**: A `32×32` DIP interactive Mochi centered beside the toolbar clock with a live status & quota tooltip.

## Animation States
| State | Color Tint | Eyes | Badge / Particles |
|---|---|---|---|
| `Idle` | Neutral silver-white | `Pill` (auto-blink, ambient look) | — |
| `Working` | Blue (`#3B9EFF`) | `Pill` | Animated `dots` badge |
| `Thinking` | Purple (`#8B5CF6`) | `Pill` (looking up-right) | Animated `dots` badge |
| `Searching` | Indigo (`#6366F1`) | `Pill` (scanning) | Animated `dots` badge |
| `Approval` | Amber (`#F5A524`) | `Wide` + vertical bounce | `!` badge |
| `Question` | Cyan (`#22D3EE`) | `Pill` + head tilt | `?` badge |
| `Error` | Red (`#F4505E`) | `Flat` + horizontal shake | `dot` badge |
| `Finished` | Emerald (`#34D399`) | `Happy` + 360° roll | `spark` particles |
| `RateLimit` | Orange (`#FB923C`) | `Tired` | `sweat` particles |
| `Sleeping` | Slate (`#94A3B8`) | `Closed` + breathing | Floating `z` particles |
| `Dizzy` | Pink (`#F472B6`) | `Spiral` + double roll | — |

## Interactive Gestures
- **Hover**: Eyes smoothly track the cursor position.
- **Single-click**: Waves hello (`Greet`) on the expanded Mochi, or squashes on the mini Mochi.
- **Rapid triple-click**: Triggers `Dizzy` (spiral eyes + double roll) before returning to `Idle`.
