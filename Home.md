# BrimDeck + Nimbus Companion

**brimdeck-nimbus** pairs [BrimDeck](https://github.com/MoFeng2223/BrimDeck) (a native C#/WPF Windows 11 Dynamic Island) with **Nimbus**, an original animated cloud AI companion rendered natively in WPF.

## Pages
- [[Nimbus Companion|Nimbus-Companion]] — Procedural WPF cloud rendering, animation states, outfits, and interactive gestures
- [[Antigravity Integration|Antigravity-Integration]] — Live best-pool quota mood mapping, `.db*` activity detection, and named-pipe hooks

## Credits & Acknowledgments
- **[BrimDeck](https://github.com/MoFeng2223/BrimDeck)** by **[MoFeng2223](https://github.com/MoFeng2223)** — Original Windows 11 Dynamic Island base app, quota monitoring, media controls, and WPF architecture (Apache-2.0).
- **[Coucou](https://github.com/Louis-CFM/coucou)** by **[Louis Raillé](https://github.com/Louis-CFM)** — Companion state/tween architecture inspiration (MIT License). Nimbus is an original cloud character, look, and sound set created for this fork.

## Build & Run
Requires **.NET 10 SDK** on Windows 10/11 (x64):

```powershell
dotnet build BrimDeck.sln
dotnet run --project src/BrimDeck/BrimDeck.csproj
```
