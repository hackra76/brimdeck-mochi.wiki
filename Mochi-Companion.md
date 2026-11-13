# Mochi Companion

Mochi is rendered natively in WPF using `DrawingContext` (`MochiEngine` + `MochiCompanion` UserControl) driven by `CompositionTarget.Rendering` only while loaded and visible, preserving BrimDeck's low idle CPU and memory footprint.

![Mochi AI States and Seasonal Outfits](https://raw.githubusercontent.com/hackra76/brimdeck-mochi/main/docs/en-US/images/mochi-states-outfits.jpg)

## 3-Stage Notch UX
1. **Always-On Mochi Notch**: Keeps a compact top-screen notch with Mochi following your mouse cursor across the screen.
2. **Hover Peek**: Hovering expands into a medium pill showing Mochi alongside your quota rings, music info, and clock.
3. **Click to Expand**: Clicking opens the full Dynamic Island panel with AI usage, music controls, system monitor, clipboard, and device batteries.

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

## Features & Behaviors
- **Outfits & Seasonal Wardrobe** (`MochiOutfits.cs`): Supports `Auto (Seasonal)` (New Year, Easter, Halloween, Christmas), `None`, `SantaHat`, `PartyHat`, `WitchHat`, `Sunglasses`, `RoundGlasses`, `Bow`, `Scarf`, and `Pumpkin` — all 3D head-tracked.
- **112 BPM Music Dance**: Smoothly fades in a 112 BPM bounce, tilt, and squash animation with `Happy` eyes whenever BrimDeck detects active audio playback.
- **Desktop Roaming** (`DesktopMochiWindow.cs`): Drag Mochi out of the notch or expanded panel onto the desktop. Single-click pokes Mochi, double-click (or right-click → *Return to Island*) docks him back, and urgent alerts (`Approval`, `Question`, `Error`, `RateLimit`) automatically retract him to the island.
- **Auto-Sleep**: Transitions to `Sleeping` (`Zz`) after configurable agent + mouse inactivity, waking on hover or agent activity.
- **Launch Drop-in Greeting & Sound Effects** (`MochiSound.cs`): Plays a drop-in bounce & wave intro on startup and subtle in-memory synthesized chimes for greet, poke, slap, dizzy, approval, finished, and error events.
- **Parallel Mini-Mochis**: Displays mini Mochi avatars in the expanded header when multiple agent sessions run concurrently.
- **Mailbox Morph & Update Hint**: Shows a pulsing update indicator while idle/sleeping when a new release is available, and morphs into a mailbox (`Cup` eyes) when ready to install.
- **Dedicated Settings Page**: All Mochi options are configurable under **Settings → Mochi**.
