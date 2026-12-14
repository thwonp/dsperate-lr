# dsperate-lr

A [libretro](https://www.libretro.com/) core around
[DSperate](https://github.com/beebono/DSperate), the Nintendo DS emulator that
reimplements DraStic's techniques. DSperate is a submodule pinned to a release (v4.6.0);
this repository adds only the libretro wrapper and its build.

Made for [plorpOS](https://github.com/thwonp/plorpOS) on the Anbernic RG Rotate,
where it runs 2.4-3.2x faster than melonDS DS on the same frames.

## What the core does

- Drives DSperate's core library like DSperate's own headless frontend: BIOS
  (`bios9.bin`, `bios7.bin`, `firmware.bin` in the system directory, else
  DSperate's FreeBIOS and a generated firmware), direct boot, JIT.
- Video: both screens stacked, 256x384 XRGB8888; the frontend lays them out.
- Audio at the SPU's real rate (32728.5 Hz).
- Input: joypad, and the libretro pointer on the bottom screen.
- Battery saves: the cart's save chip as `RETRO_MEMORY_SAVE_RAM`, a raw chip
  image (the same `.srm` other DS cores use).
- Save states (fixed size, length-prefixed).
- Slot 2 (DSperate v3.2.0): a GBA game for the dual-slot DS games (Pokemon, Kirby
  Canvas Curse, ...), the Rumble Pak, and the Guitar Hero Guitar Grip.
- Analog (CPAD) patches (DSperate v3.1.0): the built-in catalogue's patch for the
  loaded game, fed both sticks and ZL/ZR by the frontend.
- DSperate's thread pinning and real-time scheduling stay off: pacing and
  thread placement are the frontend's.

## Core options

| option | values (default in bold) | what |
|---|---|---|
| `dsperate_jit` | **enabled**, disabled | JIT recompiler |
| `dsperate_timing` | **classic**, fast, exact, turbo | CPU timing model, applied when a game starts. `classic` is DSperate 3.x's fast model; `fast` (DSperate 4.x's default), `exact` and `turbo` are DSperate's own. See below |
| `dsperate_threads` | **layout**, free | thread placement, applied when a game starts. `layout` is DSperate's own frontend's: emulation on one core (the frontend thread that runs the game), the 2D engines and 3D bands on the others. `free` lets them move. See below |
| `dsperate_frameskip` | **auto**, slotplus, disabled | frame skip when the frontend asks (below): `auto` skips the frames it flags, `slotplus` skips whole display periods |
| `dsperate_slot2` | **empty**, rumble pak | slot 2 when no GBA game is chosen. `rumble pak` needs a frontend with a rumble motor. Off by default: a device in slot 2 costs CPU in games that poll the slot (Golden Sun: Dark Dawn on a TrimUI Brick: 0 frame skips without a pak, 456 with one), and DSperate has no list of the games that use it |
| `dsperate_gba_game` | **none**, then the GBA games the DS game accepts | the list is rebuilt when a game loads, from `$DSPERATE_GBA_DIR` or the `Game Boy Advance` folder beside the DS one, filtered by DSperate's own dual-slot table. A GBA game's save is `<save dir>/<name>.sav` |
| `dsperate_guitar_grip` | **auto**, off | the Grip goes in by itself for the Guitar Hero games; its frets are L, L2, R2, R |
| `dsperate_solar` | 0-4, **5**, 6-10 | Boktai's light level |
| `dsperate_analog` | **off**, then the game's CPAD patches by name | enable one analog (CPAD) patch and feed it the sticks and ZL/ZR. Off by default, as in DSperate's own frontend, where the player enables one; on a handheld whose stick is also the pen cursor both would move |

A frontend only accepts a stored value the core offers, so `dsperate_gba_game`
is declared again after the DS game is known and before its value is read.

## CPU timing: why `classic` is the default

DSperate 4.0 made its fast timing model charge the ARM9 less per memory access
and per jump (data 5 -> 3, refill 4 -> 3 by 4.2.0), so games run at the frame
rates the exact model gives them (Okamiden, Dragon Ball: Origins). A game that
fills its spare time then does more work each frame. On an RG35XX SP
(Cortex-A53, 1.5 GHz) that cost 3D-heavy games up to 9 % more time a frame:

| game (60 s, RG35XX SP) | 4.2.0 `fast` vs 3.3.0 | 4.2.0 `classic` vs 3.3.0 |
|---|---|---|
| Golden Sun: Dark Dawn | +8.9 % | +1.6 % |
| Pokemon Pearl (3D title) | +7.2 % | 0.0 % |
| Mario Kart DS | +1.1 % | +1.1 % |
| GTA: Chinatown Wars | -12.3 % | -12.0 % |
| Metroid Prime Hunters | -4.8 % | -6.9 % |

`classic` keeps 3.x's costs and so 3.x's frame rates in the games 4.0 sped up.
Pick `fast` on a device with headroom. `DS_TIMING` and `DS_FAST` in the
environment still override the option.

## Threads: why `layout` is the default

DSperate draws a frame's 2D and 3D on worker threads beside the emulation.
Left free, the scheduler moves them onto the core that runs the game and
presents it. In Mario Kart DS's races on an RG35XX SP that showed as frames the
frontend could not present in time, though each one took only 11-12 ms:

| Mario Kart DS race, 45 s, RG34XXSP (H700) | frames not presented | 3D skipped | on screen |
|---|---|---|---|
| 3.3.0 | 479-504 of 2650 | ~440 | ~48 fps |
| 4.2.0, free | 519-530 | ~437 | ~48 fps |
| 4.2.0, layout | 14-15 | ~80 | ~59.4 fps |
| 4.6.0, layout | 4-6 | 1-4 | ~59.5 fps |

Run alone (one thread presenting nothing), the race's frame drops from 12.3 to
9.7 ms with the layout. The calling thread's affinity is restored when the game
unloads. `DS_PIN` in the environment still overrides the cores per role.

## Frame skip - read this before tuning audio

DSperate has a frame skip of its own: a skipped frame leaves out the 3D raster
and line output **only**. The game, both CPUs and the sound chip run exactly as
on a drawn frame, so a skip never changes the audio, only what is on screen
(the previous frame is shown again). That is the lever for a frontend that
runs late on heavy 3D scenes. The three pieces:

1. **The frontend decides** when it will be late and says so through
   libretro's audio buffer status callback (`underrun_likely`). plorpOS's
   Diatom does it on the Brick and H700 when a frame is more than 8 ms behind
   (`DIATOM_FRAMESKIP_MS`); on its other ports it never does, so nothing skips.
2. **This wrapper** turns the hint into `gpu.set_frame_skip()`. With
   `dsperate_frameskip = auto` it skips exactly the frames the frontend flags
   (what plorpOS tuned). With `slotplus` it skips whole display periods, at most
   two in a row, then draws one, and returns `video_cb(nullptr)` for skipped
   frames.
3. **DSperate** decides one frame ahead, so a skip asked for now lands on the
   next frame.

Measured on an RG34XXSP (H700), 30 s each, plorpOS's Diatom: Golden Sun: Dark
Dawn needs 3 skips with `auto`, 469 with `slotplus` (which also dropped 436
audio frames, the core running ahead of the audio); NSMB held 59.6 fps with
`auto` and no audio loss. `slotplus` may suit a frontend whose lateness
estimate was tuned for whole periods.

The `slotplus` mode is [slotPlus](https://github.com/nelynes/slotPlus)'s
(`cores/dsperate/wrapper-0001-frameskip.patch`, suggested by crobledo); `auto`
is plorpOS's earlier, simpler version, which was a TortOS patch before it
moved in here.
If frames still run late with `auto`, the cause is the frontend's lateness
estimate, not the audio: look at the frontend's skip rule first.

Not yet: DSi mode, cheats, local wireless. The microphone is the frontend's (libretro microphone interface), opened the first time a game listens.

## Building

    docker build -t dsperate-lr-cross .
    docker run --rm -v "$PWD:/w" -w /w dsperate-lr-cross ./build.sh /w/build

`build.sh` builds DSperate's core with DSperate's own CMake so the PGO profile
DSperate commits with each release applies (it was made with GCC 13.3, hence
the Ubuntu 24.04 image), then links the wrapper. The build prints how much of
the profile applied; expect 0 functions without theirs.

Fixes that are not in the pinned DSperate yet live in `patches/`; `build.sh`
applies them to the submodule first (see `patches/README.md`).

## Licence

GPL-3.0-or-later, as DSperate. `include/libretro.h` is the libretro API
header under its own MIT licence.
