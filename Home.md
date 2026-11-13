# BrimDeck + Mochi Companion

**brimdeck-mochi** combines [BrimDeck](https://github.com/MoFeng2223/BrimDeck) (a native C#/WPF Windows 11 Dynamic Island) with the animated **Mochi** AI companion inspired by [Coucou](https://github.com/Louis-CFM/coucou).

![3-stage Mochi Dynamic Island UX](https://raw.githubusercontent.com/hackra76/brimdeck-mochi/main/docs/en-US/images/mochi-3stage-ux.jpg)

## Pages
- [[Mochi Companion|Mochi-Companion]] — 3-stage notch UX, procedural WPF rendering, outfits, 112 BPM dance, desktop roaming, auto-sleep, sounds, and Settings
- [[Antigravity Integration|Antigravity-Integration]] — Live quota mood mapping, `.db-wal` activity detection, parallel Mini-Mochis, and named-pipe hooks

## Credits & Acknowledgments
- **[BrimDeck](https://github.com/MoFeng2223/BrimDeck)** by **[MoFeng2223](https://github.com/MoFeng2223)** — Original Windows 11 Dynamic Island base app, quota monitoring, media controls, and WPF architecture (Apache-2.0).
- **[Coucou](https://github.com/Louis-CFM/coucou)** by **[Louis-CFM](https://github.com/Louis-CFM)** — Original **Mochi** character design, procedural expressions, outfits, 112 BPM dance, desktop roaming, and animation state machine.

## Build & Run
Requires **.NET 10 SDK** on Windows 10/11 (x64):

```powershell
dotnet build BrimDeck.sln
dotnet run --project src/BrimDeck/BrimDeck.csproj
```

Or download a standalone build from [Releases](https://github.com/hackra76/brimdeck-mochi/releases/latest).
