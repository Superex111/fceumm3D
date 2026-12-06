# FCEUmm 3D

**[Famicom 3D System](https://en.wikipedia.org/wiki/Famicom_3D_System) stereoscopic play for RetroArch.**

A fork of [libretro/libretro-fceumm](https://github.com/libretro/libretro-fceumm).
The 3D System games alternate left/right eye frames for shutter glasses.
This core splits them up and shows both eyes at once.

Supported games: Famicom Grand Prix II: 3D Hot Rally, Falsion, Highway Star, Cosmic Epsilon,
JJ: Tobidase Daisakusen Part II, Attack Animal Gakuen, Fuuun Shourin Ken: Ankoku no Maou.

## Install

Get `fceumm3D_libretro.dll` from [Releases](../../releases) and copy it to `RetroArch-Win64\cores`.
Copy `fceumm3D_libretro.info` to `RetroArch-Win64\info` (core name and license in the core list).

## Core options

| Option | Values |
|---|---|
| 3D Mode Auto On | ON / OFF |
| 3D Output | Side-by-Side / Anaglyph (Dubois red-cyan) |
| 3D Stereo Shift (px, + = deeper) | -32 … +32 |
| 3D Frame Rate per Eye | 60fps / 30fps |
| 3D Swap Eyes | OFF / ON |

## Build

```
make -f Makefile.libretro platform=win
```

## Notes from the code author

All code in this fork was written by Claude Opus 5.5.

60fps per eye is done by saving state, rewinding, and rendering the other eye again,
so it costs about twice the CPU of the stock core.
Per-game quirks (rewind depth, flat scenes, a HUD drawn for one eye only) live in one table,
`fc3d_games[]` in `src/drivers/libretro/libretro.c`. If a game looks wrong, start there.

## License

GPLv2, same as FCEUmm. See [Copying](Copying).
