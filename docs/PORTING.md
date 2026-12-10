# Porting log: Command & Conquer (Vanilla Conquer) on Amiga, Warp

Plan and phases: `CLAUDE.md`. Test platform for now: WinUAE only
(`C:\amiga-dev\winuae\CommandConquer_A1200_OS32_net.uae`, volumes `CNC:` = build/amiga, `CNCDATA:` = data).

## State

| Step | State |
|---|---|
| F0: Docker toolchain (amixcom-build, bebbo gcc 6.5.0b, C++11) | done |
| F0: Vanilla Conquer cloned (`vanilla-conquer/`, git-ignored, 9103a8e) | done |
| F0: 68060 + FPU C++ smoke test (`tools/smoke`): 640x400x8 RTG screen in WinUAE | done |
| F0: game data TD (freeware Gold ISO GDI95 + NOD95 from archive.org `gdi-95`) in `data/td`, `data/td-nod` | done |
| F0: game data RA | missing |
| F0: Vanilla Conquer on PC | skipped, going straight to the Amiga build (WinUAE) |

## Build flags

`-mcpu=68060 -mhard-float -O2 -noixemul -fno-exceptions -fno-rtti` (smoke test). Check 64-bit MULS.L with `WarpBench/find64.sh`.

## Decisions

- **22.11.2026, backend:** own native AmigaOS backend (`video_amiga.cpp`, keyboard, AHI), no mini-SDL2. Reason: code speed is the priority and the Warp rules (Fast RAM frame buffer, MOVE16 to VRAM, hardware cursor, BltBitMap inside the screen, dirty rectangles) need full control of the frame path. Touch points: `common/video.h` (video_sdl2, video_sdl1, video_ddraw, video_null), `wwkeyboard_*`, `audio.h`/`soundio_openal.cpp`. Order: F2 on `video_null`, F3 `video_amiga.cpp`. Risk: game code using SDL directly (`options.cpp`, `startup.cpp`, ...), to be counted in F2.

## Game data (not in git, `data/` and `downloads/` are ignored)

Layout expected by the engine (`Change_Local_Dir` in `tiberiandawn/conquer.cpp` looks for local folders `gdi`, `nod`, `covertops` under the data path):

- `data/td/`: files identical on both discs (AUD, CONQUER, DESERT, SCORES, SOUNDS, TEMPERAT, WINTER, CCLOCAL MIX, SIZZLE VQA/VQP).
- `data/td/gdi/`: `GENERAL.MIX`, `MOVIES.MIX` from the GDI disc.
- `data/td/nod/`: `GENERAL.MIX`, `MOVIES.MIX` from the NOD disc.
- Source: freeware Gold ISOs (archive.org `gdi-95`: GDI95.ISO, NOD95.ISO), extracted with Windows `tar.exe`; raw extraction in `downloads/iso-extracted/`.
- WinUAE: `CNCDATA:` = `data/`; `build/amiga/CONQUER.INI` (template `tools/winuae/CONQUER.INI`) sets `DataPath=CNCDATA:td`, `UserPath=RAM:cnc`.

## F2 log (22.11.2026)

Build: `docker run --rm -e CNC_BUILD=Debug -v cnc-build:/z -v <repo>:/w amixcom-build sh /w/tools/build_amiga.sh` (Release without `CNC_BUILD`). Toolchain file `tools/cmake/amiga-m68k.cmake` (`-mcpu=68060 -mhard-float -noixemul`). Vanilla Conquer sits in `vanilla-conquer/` (own git, branch `amiga`, ignored here); our changes are exported as `patches/*.patch`.

| Step | State |
|---|---|
| TD builds and links for 68060+FPU with `video_null`, no SDL2/OpenAL, no networking | done (binary 1.8 MB Debug, 2.3 MB Release) |
| AmigaOS paths (`common/paths_amiga.cpp`: PROGDIR:, PROGDIR:data, PROGDIR:user) | done |
| Keyboard backend `wwkeyboard_amiga.cpp` | stub, F3 fills it |
| `ms_sleep`/`us_sleep` | `Delay()` placeholder, 20 ms granularity, F3 replaces with timer.device |
| Start in WinUAE: engine initialises, loads CCLOCAL.MIX, reaches the main loop | done (null video, no input) |
| Endianness audit | open (needs video output to compare) |

Findings:
- `Prog_End(msg, true)` is a deliberate crash in the original (`*((int*)0) = 0`), so a fatal error shows as SmartCrash trap #7; the reason is in `RAM:cnc-debug.txt` (Debug build only; log is appended and closed per line so it can be read while running).
- AmigaDOS: a trailing `/` means the parent directory, so engine code that appends `SEP` to a path must only concatenate strings (`Concatenate_Paths` does).
- `bitfields.h` uses `__attribute__((ms_struct))`, ignored by m68k gcc (warning). Bit-field layout on big endian is the main correctness risk and needs an explicit check.
- Linker prints `duplicate section .text._ZN4Pipe3EndEv has different size` (inline `Pipe::End` differs between translation units); to look at.
- Missing optional files (`rules.ini`, `*_slct.aud`) are logged as errors by `RawFileClass`; harmless.
- Debug build runs without crash to the main loop; Release build not yet run.

## F3 start (22.11.2026, WinUAE)

- `common/video_amiga.cpp`: P96 8-bit CLUT screen 640x400, surfaces in Fast RAM (16-byte aligned), palette via LoadRGB32, one `WritePixelArray(RECTFMT_LUT8)` per frame from `Video_Render_Frame()`, software cursor. F10 dumps the frame to `RAM:cnc-frame.bin` (`tools/frame2png.py` -> PNG; AmiAgent `shot` has wrong colours on 8-bit screens).
- `common/wwkeyboard_amiga.cpp`: IDCMP keys/mouse -> VK_* (Windows codes), Ctrl-C exits.
- `common/amiga_watchdog.cpp`: helper process, writes `RAM:cnc-hang.txt` (saved PC + stack; FPU registers sit in the context, map code words with `nm`) when the heartbeat stops for 4 s.
- Result: intro movie (VQA from MOVIES.MIX) plays with the right palette; mission SCG01EA loads and draws (`docs/mission1-winuae.png`). Endianness of MIX, VQA, palettes, shapes, templates is fine.

Bugs found and fixed:
- **amiga.lib shadows libnix:** linking `-lamiga` pulled in its `sprintf` (RawDoFmt, 16-bit `%d`/`%c`), so `sprintf("SC%c%02d...")` returned `SC`. Do not link amiga.lib; the `*Tags()` helpers are inline in the NDK headers.
- **Choose_Side without its assets** (`CHOOSE.WSA`, `SIDES.PAL`, `GDI_SLCT.AUD`, `NOD_SLCT.AUD`, `STRUGGLE.AUD` are in no MIX of the Gold ISOs): the original dereferences a null animation; on a 68k, address 0 is readable and `Copy_Delta_Buffer` wrote over memory, which froze Amiga 1 (22.11.2026, first real-Amiga test, no MOVIES.MIX there). Now the screen is skipped (player stays GDI).
- Keyboard `Clear()` and stack dumps: `Prog_End(..., true)` is a deliberate NULL write (SmartCrash trap).

Open: side-select assets, sidebar/interface not visible yet (probably missing assets or the `HidPage`/sidebar surface), music (SCORES), sound, real-Amiga run, performance.

## First run on a real Amiga (Amiga 1, A1200 + Warp 1260 Extreme, 22.11.2026)

Debug build, mission SCG01EA, static scene, 640x400x8, whole frame every time: `PROF 50 frames: render 14.3 ms/frame, wall 3.3-3.5 s per 50 frames (14-15 fps)`. Render = `WritePixelArray` of 256 KB (~18 MB/s). The remaining ~54 ms per frame is game and engine work (map into HidPage, `Interpolate_2X_Scale`, blits); F4 profiles it. Data on the Amiga: only the small MIX files (no MOVIES/SCORES) in `Work:Games/CommandConquer-test/data/td`.
First attempt froze the machine (see above, Choose_Side null animation); after the fix it runs and stops on Ctrl-C (`stop vanillatd`).

## Interface and data set (22.11.2026)

- The ISOs `GDI95`/`NOD95` (archive.org `gdi-95`) are the German Windows 95 edition without the patch archives. The hi-res sidebar shapes (`HSIDE1.SHP`, `HSTRIP.SHP`, ... in `UPDATEC.MIX`), the side-select assets (`TRANSIT.MIX`), `12GREEN.FNT`/`SIDES.PAL` (`UPDATE.MIX`) and the English `CCLOCAL.MIX`/`LOCAL.MIX` come from the repack `command-aand-conquer-gold` (archive.org, Gold 1.04a; single files fetched from inside the zip). Dev set: `data/td2/` (flat; `Change_Local_Dir` now accepts the data dir itself as the `.` disc, AmigaDOS has no `.` entry). Not the officially supported source (README of Vanilla Conquer) - decide what players are told to use before a release.
- In 640x400 the sidebar is hidden until the **Sidebar** tab (top right) is clicked; `docs/mission1-sidebar.png` shows it working (tabs, radar logo, Repair/Sell/Map, two build columns, power bar).
- Test switches in the program drawer: `nomovies` (skips intro, side select and briefings; gameplay tests start in the mission), `autoinput.on` + `autoinput.txt` (scripts in `tools/autoinput/`: wait, move, click, rclick, drag, key, dump, quit).

## Performance table (Amiga 1, A1200 + Warp 1260 Extreme, 640x400x8, GDI mission 1, sidebar open, GameSpeed=0)

Measured with the in-program profiler (`RAM:cnc-log.txt`, lines `PROF` and `SLOTS`, ReadEClock, per frame; Debug build, `autoinput` script `tools/autoinput/perf1.txt`).

| Step | us/frame | fps | Note |
|---|---|---|---|
| Baseline | 79 000 | 12 | 45 ms of it asleep in Frame_Limiter (`std::chrono::steady_clock` too coarse -> sleep requests of 8.3, 16.6, 25 ... ms; first `Delay()` based sleep, then timer.device, same result) |
| E-Clock time source (`Amiga_Micros64`) in Frame_Limiter and `WinTimerClass::Now` | 33 000 | 28-30 | sleep 0 |

Breakdown after the clock fix (us/frame): Map.Render 15 000 (Draw_It 7 000-10 000, Blit_Display HidPage->SeenBuff 7 400), present (WritePixelArray 640x400 LUT8) 14 600, Logic.AI 2 400-5 000, input 300, sort 190, color cycle 220, LoadRGB32 20. Next: present via locked bitmap + MOVE16 (plan: ~60 MB/s = 4 ms), skip unchanged frames, remove the HidPage->SeenBuff copy, Draw_It inner loops.

| Present via `LockBitMapTags` + MOVE16 (after `CacheClearE`) instead of `WritePixelArray`; software cursor drawn with save-under instead of copying the frame | 25 000 | 39-41 | present 14 600 -> 5 300 |
| No HidPage->SeenBuff copy: `Blit_Display` hands HidPage (16-byte aligned buffer) to the video layer, SeenBuff is filled only when the engine touches it (`Flush_Hid`) | 16 000-18 000 | **56-63** | blitdisplay 7 400 -> 6; mainloop 16-18 ms: Draw_It 7 100-8 400, present 5 300, Logic.AI 2 400-4 600 |

Open for F4: Draw_It inner loops (tiles, shapes), present only when something changed (needs a dirty flag from the engine), Release build without profiler, heavy scenes (battles, many units), game speed settings. Numbers are one static scene on Amiga 1; WinUAE numbers mean nothing.

## Heavy scene: battle (Amiga 1, 22.11.2026)

Scenario `tools/autoinput/battle_SCG01EA.INI` (generated by `tools/make_battle_scenario.py`: 42 vehicles and 52 infantry of GDI and Nod on Hunt in the open ground, no win/lose triggers; copy to `RAM:cnc/SCG01EA.INI`), script `tools/autoinput/battle.txt`, `GameSpeed=0`, 640x400x8, Debug build. Probes read the Warp FPGA E-Clock (90 ns) when SysCfg id >= 0x0123456A, else ReadEClock; the game itself keeps ReadEClock (Amiga 1 has firmware with the FPGA counter, ReadEClock 530 ns).

fps follows the number of living units: **20 fps** at the start of the fight (about 95 units), 35 fps with about half left, up to 90 fps at the end.

Heaviest moment (us per frame, mainloop 45 000-49 000):

| Part | us |
|---|---|
| Layer ground (units, infantry, buildings: `Render`) | 13 600 |
| Terrain icons (`Redraw_Icons`) | 6 000-6 800 |
| Shroud (`Redraw_Shadow`) | 3 400-4 400 |
| Layer air / top | 500-900 |
| `UnitClass::AI` (42 units) | 8 400-9 800 |
| `InfantryClass::AI` (52 units) | 4 300-8 900 |
| other AI (anim, bullet, ...) | ~1 500 |
| present (MOVE16) | 5 300 |

Targets for F4 in this order: shape drawing in the ground layer (~140 us per object), unit/infantry AI (path finding and target search, ~200 us per unit), icon and shroud drawing.

## Shape blitters: what the 68060 on the Warp does (22.11.2026, Amiga 1; `tools/shapebench.c`, in-game `SHAPES` log line)

In the battle scene 11.9 ms of the 13.6 ms ground layer are three loops of `keybuff.cpp` (`BF_Ghost_Fading_Trans` style 7: ~100 calls, 140 kpixels, 8.5 ms; `BF_Ghost_Trans` style 3: 2.7 ms; `BF_Trans` style 1: 0.5 ms), 60-100 ns per pixel.

Machine facts measured with the benchmark (CPU 100 MHz, subq+bne loop = 10.2 ns, CACR 0x80001111: caches and copyback on, no write allocate; `CacheControl(CACRF_WriteAllocate)` is accepted but changes nothing):
- a **byte store costs ~55 ns, also into a hot cache line**; a long store 12-24 ns; `movem.l` of 4 registers 64 ns (4 ns per byte). The cost is per store instruction, so writing fewer, wider words is what pays off.
- libnix `memcpy` is a function call even for 4 bytes (it made a first "optimised" version slower). Copying a 24x24 terrain icon takes 4.3 us (7 us with an unaligned destination) with `memcpy`, six long moves or `movem.l` alike.
- compiler flags (`-O3`, `-funroll-loops`) made the loops slower.

Variants tried on a 36x36 sprite (ns per pixel, 25 / 60 / 95 % opaque): original 96 / 150 / 163; fade table folded into a 256 entry table 86 / 119 / 121; hand written 68k loop 90 / 115 / 112; four pixels per long read-modify-write in C 126 / 195 / 213 (the shifts cost more than the saved stores). **In the game none of them helped** (style 7: 8.5 ms original, 9.4 ms with the folded-table version): in the real frame the destination lines and the sprite data are cold and the loop is bound by memory, not by instructions. Reverted, nothing of it is in the port.

Conclusion: the shape drawing will only get faster by drawing fewer pixels or by wide stores (compose a row in registers, one long or `MOVE16` write), not by tighter byte loops. Next target: `UnitClass::AI` / `InfantryClass::AI` (14-17 ms in the battle).

## Battle scene: where the logic time goes (Amiga 1, 22.11.2026)

Probes inside the AI (`PROF_SCOPE_N`, compiled only with `CNC_PROFILE=1`, `docker run -e CNC_PROFILE=1 ...`; slots in `SLOTS2`, counters in `COUNTS`). Heaviest moment, us per frame (inclusive, nested):

| Function | us |
|---|---|
| `UnitClass::AI` (42 units) | 9 500-12 000, of it `DriveClass::AI` 7 000-9 400 |
| `InfantryClass::AI` (52 units) | 5 000-7 700 |
| `DriveClass::While_Moving` | 2 200-5 700 |
| `DriveClass::Start_Of_Move` (calls `Basic_Path` -> `Find_Path`) | 2 000-5 800 |
| `FootClass::Find_Path` | 1 300-5 000 |
| `FootClass::Mark` (outermost, 450 calls/frame) | 10 500-12 000, of it `ObjectClass::Mark` 7 000-8 000, `CellClass::Redraw_Objects` (outermost, 1 100 calls/frame) 5 300-5 800 |
| `Greatest_Threat` (all classes), `Evaluate_Object` | < 400 |
| `TechnoClass::AI`, `MissionClass::AI` | ~900, ~500 |

Calls per frame: `Mark` 450 (foot) / 530 (object), `Occupy_Down/Up` 50, `Overlap_Down` 160, `Overlap_Up` 330, `Redraw_Objects` 1 100.

Experiments: (1) **forced full redraw when more than 300 `Redraw_Objects` calls per frame** (skip `Mark(MARK_CHANGE)` and `Redraw_Objects`, `Map.Flag_To_Redraw(true)` before `Render`): logic -4 ms, but Map.Render 25 -> 49 ms, net loss; the engine dirty-cell scheme is worth keeping. Reverted. (2) Release build instead of Debug: no difference (the `_DEBUG` checks are empty). (3) Probe overhead: heavy scene 48 ms without probes against 49-51 ms with them.

Clean build (no probes) in the battle: 48 ms per frame (21 fps) at the start of the fight with ~95 units, 120 fps at the end. That is enough for the original game speed (15 ticks/s = 66 ms) even in this scene, not yet for `GameSpeed=2` (33 ms).

Candidates left: path finding (re-planned too often by Hunt units; a result cache or a lower re-plan rate changes behaviour, so it needs a decision), the cost of `Mark` (virtual calls and cell array indexing, ~24 us per call), shape drawing by wide stores (~4 ms), `Redraw_Icons` (6 ms, 300 cells x 20 us).

## Terrain icons (Amiga 1, 22.11.2026)

`Redraw_Icons` 6 700-7 400 us per frame in the battle, of which `CellClass::Draw_It` 5 100-5 400, `GraphicViewPortClass::Draw_Stamp` 5 100, lock/unlock 300, `Buffer_Draw_Stamp_Clip` 4 400-4 700. Only **112-117 icons per frame** (not 300), all on the plain `memcpy` row path (transparent path 0, smudges and overlays < 100 us). That is **~38 us per 24x24 icon**, against 4.3 us for the same copy in `tools/shapebench.c`.

Explanation: the benchmark writes into a block that stays in the 96 KB L2; in the game the destination (HidPage, 256 KB) and the icon data are cold, every icon row lands in another 128-byte L2 line and every miss costs 0.6-0.8 us (DDR3). The same holds for the sprite blitters (about 85 us per call for 1.3 KB of source and 36 destination rows). The copy and loop code is not the limit, the memory latency is; micro-optimising loops cannot help.

Levers that remain: touch fewer lines (fewer or smaller redraws), keep the working set inside L2 (smaller or banded HidPage), overlap misses (none on the 060: no prefetch, blocking cache), or skip the HidPage altogether for static terrain. None is a local change.

## Sound (22.11.2026): `common/soundio_amiga.cpp`

Backend for the `SoundImp_*` interface of `soundio_common.cpp` (5 trackers, 22050 Hz mono 16 bit): software mixer in its own task (priority 12), output 22050 Hz stereo 16 bit through **Paula** (`audio.device`, left channel 0/3, right 1/2, three 8 bit buffers of 768 frames, period rounded up: PAL 161 = 22 030 Hz), **AHI** (two dynamic sounds in turn, `AHIA_SoundFunc` hook with an asm trampoline because amiga.lib must not be linked, block 1024 frames), or a **dump** to `RAM:cnc-sound.raw` (16 bit big endian stereo; `tools/analyze_sound.py` gives level per second and a WAV).
Choice by the file `PROGDIR:sound`: `paula` (default; falls back to AHI when the channels are busy), `ahi`, `ahi N` (block size 256-1536), `dump`, `off`. Log: `RAM:cnc-sound-log.txt` (backend, blocks, underruns). `exit()` after Ctrl-C does not call `Sound_End`, so shutdown is also registered with `atexit` (otherwise the mixer task outlives the program and the machine hangs).
Results on Amiga 1: Paula 768 frames 0 underruns in 87 s; AHI 768 frames 87 misses (two sound switches before the task ran, every ~0.7 s, independent of the task priority), 1024 / 1280 / 1536 frames 0 misses. In WinUAE (dump) the music is decoded correctly (level ~8000 rms, 800-1100 zero crossings per second, no byte swapped noise). `Sample_Read` in `soundio_common.cpp` now converts the little endian size of the AUD header.

**Not done / open:** nobody has listened to Paula or AHI output yet (ask the user, the game runs with `Echo paula >Work:Games/CommandConquer-test/sound`); fps cost of the mixer (interrupted measurement: battle scene, GameSpeed 0, `sound` = off / paula / ahi); sound of the VQA movies (`vqaaudio_null.cpp`, movies are switched off); EVA speech (`SPEECH.MIX`) and music themes not checked in play; sound options in a launcher or ini instead of the `sound` file.

## HANDOFF (22.11.2026): where to continue

State: Tiberian Dawn runs natively on Amiga 1 (A1200 + Warp 1260X), WinUAE for correctness only, speed numbers only from Amiga 1. Build: `docker run --rm -e CNC_BUILD=Release [-e CNC_PROFILE=1] -v cnc-build:/z -v "C:/Workprojects/AmigaGAMES/CommandConquer:/w" amixcom-build sh /w/tools/build_amiga.sh` -> `build/amiga/vanillatd` (the image must exist; start Docker Desktop first). Test game on Amiga 1: `Work:Games/CommandConquer-test` (data in `data/td2`, `nomovies`, `sound`, `autoinput.on` + `autoinput.txt`, `CONQUER.INI`; scenario/settings in `RAM:cnc`, lost on reboot). Scripts: `tools/autoinput/*.txt` (battle.txt, perf1.txt), battle scenario `tools/autoinput/battle_SCG01EA.INI` to `RAM:cnc/SCG01EA.INI`. Profiler output: `RAM:cnc-log.txt` (PROF, SLOTS, SLOTS2, SHAPES, COUNTS). Engine changes live in `vanilla-conquer/` (own git, branch `amiga`, also exported to `patches/`); data is not in git.

Open work, in order: (1) listen test of Paula and AHI, fps cost of sound; (2) sound for movies and EVA speech; (3) Red Alert data and build; (4) renderer speed (see the memory-latency notes: banded or smaller HidPage, wide stores) and path finding cost; (5) release (ZIP, WARP HUB layout, README for Warp cards, which data source players use - the freeware Gold ISOs lack the patch archives, see the data notes); (6) options (launcher or ini) instead of the test switch files.

Pitfalls: never link amiga.lib (its sprintf breaks `%c`/`%d`); do not trust WinUAE for speed; check the Amiga with `titles` and `Status` before starting a game; a stray game on Amiga 1 can freeze the machine (reset needed, the user does it); python in Git Bash: use `C:/...` paths and avoid `
` inside heredocs (use the Write/Edit tools for C++ with escapes).

## Sound heard on the real Amiga (23.11.2026)

The user heard the sound on Amiga 1 (A1200 + Warp) while test runs used the automatic choice, i.e. AHI. Earlier silence came from the Paula path (probably not the output the user listens to on a Warp: HDMI/warp.audio is reached through AHI) or from an old build. So: default AHI on a Warp card, Paula otherwise; `sound` file overrides. Still to check by ear: music quality, effect levels (output gain 0.69), speech (EVA), whether Paula is wanted at all on this machine. The black-screen problem of the same day was the RTG screen left open after `exit()` (fixed: window and screen closed with `atexit`).

## Drawing glitches: gcc -O3 miscompiles LCW (23.11.2026)

Black dashes in the radar logo/sidebar and see-through units on Amiga 1 (also in WinUAE) came from bebbo gcc 6.5 at `-O3`: `LCW_Uncompress` produced wrong pixels for overlapping copies (716 of 22720 bytes of HRADAR frame 0 wrong; zeros became transparent index 0). No single -O3 sub-flag was to blame (-O3 with every O3-only flag disabled was still wrong). Found with `tools/shpframe.py` (independent Python decoder), `tools/cmp_radar.py` and `tools/smoke/lcwtest.cpp`. Fix: Release built with `-O2` (`tools/cmake/amiga-m68k.cmake`), plus `-fno-strict-aliasing -fno-tree-loop-distribute-patterns`; `FIXIT_SCORE_CRASH` defined in keyframe.cpp (uninitialised `lockptr`). User confirmed the picture is correct. TODO: re-measure fps at -O2 vs the old -O3 numbers.

## Release 0.1 (23.11.2026)

First release: `tools/make_release.sh` -> `releases/amiga/CommandConquer-0.1.zip` (public, in git) and `private/CommandConquer-0.1-full.zip` (with data/td2/*.MIX, 374 MB, only on this PC). Number in `VERSION` and `CNC_PORT_VERSION` (amiga_stack.cpp, `$VER`). Program `CommandConquer`, drawer icon WARP, Tool Types `SOUND=` read in the main task at start (`Amiga_Load_ToolTypes`, from `_WBenchMsg` for icon start). Data default path `PROGDIR:data` (flat MIX files). Tested: unzip on Amiga 1 with UnZip (E bit ok), start from icon with `wbstart`, exit with `breaktask` (Ctrl-C to an icon-started game; AmiAgent `stop` cannot reach it), main menu visible after ~15-20 s. Open: loading takes 15-20 s without a progress text, movies skipped, EVA speech and long play not checked, fps at -O2 not re-measured, WARP HUB catalogue entry, GitHub publication (user pushes).

## Red Alert first run and resource check (23.11.2026)

`VanillaRA` builds and links with the same Amiga back end (only `redalert/egos.cpp` needed `#undef Read/Lock` against the dos.library macros; hooks added to `redalert/startup.cpp` and `conquer.cpp`: tool types, log, watchdog, movies skipped, `.` data label). Data: Allied ISO from archive.org (`cnc-red-alert/redalert_allied.iso`, extracted with `tools/isoextract.py`, MAIN.MIX + INSTALL/REDALERT.MIX in `data/ra`, flat `PROGDIR:data`). Runs in WinUAE and on Amiga 1 (map of a Soviet mission, AHI sound). Exit check (Ctrl-C): Fast RAM back to the value before the start (+0.2 MB after `Avail FLUSH`), Chip unchanged, screen closed, no process left. Syndicate Wars (menu only, 2 runs, Ctrl-C): memory, screen and processes identical before/after; `copybench` identical before/after, so no leaked memory or slowed CPU/memory on Amiga 1; the normal exit through the SW menu could not be driven remotely (no mouse in AmiAgent).

## Late missions and movies (Amiga 1, 23.11.2026, -O2, profiler build)

- **TD movies work**: with the file `PROGDIR:movies` and `MOVIES.MIX` in `data` (449 MB): LOGO (418 frames, 15 fps, time 1646 ticks = real time, 0 skipped), GDI15 briefing (1107 frames, 15 fps, 4402 ticks, 0 skipped). The video is correct; **movie sound is missing** (`vqaaudio_null.cpp`, to do: feed the VQA PCM to the mixer). A green frame number is drawn in the corner of the movie (debug counter of the engine). After the movies the side choice screen (CHOOSE.WSA, 11 fps loop) and the mission follow.
- **TD battle scene** (90 units on Hunt, `GameSpeed=0`, profiler build at -O2): 17 fps at the start of the fight, 30 fps after ~15 s, 40+ later (the original needs 15 game ticks/s). Mission 15 at its start has only an MCV and a tank (the enemy base is in the fog): 85-95 loop iterations/s, logic 1.3 ms.
- **Red Alert**: menu, difficulty and side dialogs work (autoinput: Start New Game 320,182; difficulty OK 500,252; Allies 266,227). Movies ENGLISH (160 frames), ALLY1 (1053 frames, 4186 ticks, 0 skipped), LANDING (202 frames) play in real time, silent. Test switch `PROGDIR:scenario` holds a scenario file name (SCG10EA.INI ...). Missions load: SCG08EA (sidebar, 12000 credits), SCG10EA (about a dozen units, **30-52 fps** over 3 minutes), SCG13EA (starts with a briefing dialog); SCG14EA ends at once ("replay this mission?", not examined). Allied disc only (no Soviet campaign data, no expansions).

## Movie sound (23.11.2026)

**State: works on Amiga 2 with AHI (the default on Warp cards) in Tiberian Dawn and Red Alert; the sound is in step with the picture to the end of the movie; no hang.** The same code serves Paula (`sound` = `paula`) and AHI: the movie sound follows the sound back end of the game, there is no separate output.

Design (`vanilla-conquer/common/vqaaudio_amiga.cpp`, stream tracker in `soundio_amiga.cpp`):
- The audio data the VQA loader decodes (`TempBuf`, 22050 Hz, 16 bit, mono, big endian in memory) is appended to a byte FIFO (**1 MB**, about 24 s) of a stream tracker of the software mixer; the mixer task drains it by itself (`Mix_Fifo`, linear interpolation). Created in `VQA_OpenAudio`, played from `VQA_StartAudio`, freed in `VQA_CloseAudio`.
- The movie clock is the timer (as in the original). **The sound follows the frame that is on the screen** (`VQA_GetTime` tells the mixer where it should be: `Drawer.LastFrame * rate / DrawRate - MovieLag`, `Amiga_Stream_Expect`). The picture cannot keep up with the timer (decoding takes a little longer than a frame, about 14.7 fps instead of 15 and the loader does not skip once it is more than 3 frames behind): with the timer as reference the sound ran up to 1 s ahead of the picture at the end of a movie (counters at the end of a movie: sound exactly on the timer, 0.94 s of sound never played).
- `Mix_Fifo` makes up the difference between the position it should have and what it has played by playing the stream up to 8 % faster or slower (about 2 s to make up a difference, interpolated, no crackle). No drift: nominal speed.
- **Start**: the sound is started (`PendingPlay`) only when the first frame has been drawn and its position minus `MovieLag` is not negative. `MovieLag` = **11025 frames (0.5 s)** is how much later than its frame the sound plays (the VQA files carry about this much audio ahead of the picture); it is one value for Paula and AHI, the file `PROGDIR:movielag` overrides it for tests (smaller: the sound earlier). Result on Amiga 2: Paula TD and AHI RA in step with the picture from the start to the end.
- After an underrun (FIFO dry) the stream waits until 0.1 s of data has collected (no stuttering with every chunk).
- When the FIFO is full `VQA_CopyAudio` drops the chunk. **It must not return -10 (loader sleeps)**: that path hung the whole machine in Red Alert movies (ALLY1/SOVIET1, about 25-60 s into the movie, WinUAE showed `HALT1` and a destroyed picture, Amiga 2 AmiAgent dead). The cause was the sleeping path of the loader (rarely taken in TD); after dropping instead of sleeping no hang in Red Alert or TD, with AHI and Paula.
- Loader fixes (`vqaloader.cpp`): `TempBuf` is at least 256 KB and a SND2 chunk that does not fit is skipped (the original code decompressed outside the buffer when `AudBufPos` was not zero).
- Mixer stack 64 KB (was 24 KB).

Pitfalls found on the way (keep for the next time):
- **Logging to disk from the movie loop slows the loader** (an ACTION_FLUSH on the SD card per audio chunk cost tens of ms): all measurements made with it (FIFO lead near zero, 187 underruns, "loader too slow") were wrong, and so were the fixes built on them. Measure with counters in memory, write the log once at the end.
- After a hang the file system had not written its cache: files written in the last minutes (new binary, log, deleted files) were gone after the reset (an old `sound` file came back and one test ran without sound). A diagnostic log has to be flushed (ACTION_FLUSH on the lock's file system task) or kept short.
- `audio.device` does not produce audible sound on Amiga 2 (requests complete without error, DMA is on, `paulatone dev|dev1`), while direct hardware access does (`paulatone hw`, like HippoPlayer). So the Paula back end locks the channels through `audio.device` (priority 127) and drives them directly (`paulahw_amiga.cpp`: two 8 bit buffers per channel, the end of a buffer is polled in INTREQR every 4 ms, the next one is set through AUDxLC, Chip RAM flushed with CacheClearE).
- A deeper video ring (`NumFrameBufs` 12 or more) corrupts the picture (frames refer to code books, `NumCBBufs` 3): do not change it; it does not help the sound anyway.
- The Red Alert watchdog (`amiga_watchdog.cpp`, priority 30) writes all tasks (name, priority, state, signals, saved PC) to `RAM:cnc-hang.txt` when the heartbeat stops (it also fires during movies, harmless).
- WinUAE reproduces the Red Alert hang (A1200 config of the project) and needs no reset of the real machine; `HALT1` in its status bar means the CPU stopped.

- **End of a movie**: the next screen (menu) needs seconds to load here, and the front surface is sent to the card only when the engine polls events. The last picture of the movie stayed on the screen and showed in the colors of the next palette. `Play_Movie` (TD and RA) now always clears the screen (`clrscrn = true`) and calls `Amiga_Render_Now()` (video_amiga.cpp) so that the black screen is shown at once.

Tool types: `MOVIES=OFF` / `PROGDIR:nomovies` skip the movies, `MOVIESOUND=OFF` keeps them silent, `MOVIESOUND=PAULA` plays them through a Paula task of its own beside AHI game sound (`moviepaula_amiga.cpp`, a test option, uses the same direct Paula output).

Release 0.1 is not affected (its docs say movies are skipped; the next release has to change that text, `data_ReadMe.txt`, and mention `MOVIESOUND`).

Open: Paula back end with movies on Amiga 2 (sound through `paulahw`), a long Red Alert mission with EVA speech, TD/RA on Amiga 1 (firmware 3073), Soviet campaign data for Red Alert.


## Release 0.2, both games, bug reports (24.11.2026)

- **Two packages**: `TiberianDawn-0.2.zip` (`releases/amiga`, main branch) and `RedAlert-0.2.zip` (`releases-ra/amiga` here, branch `release-ra` made by `tools/push_release_branch.sh`: WARP HUB takes one game from one place, the newest `releases/amiga/<Name>-<v>.zip`; catalog entries for both in `WarpHub/catalog/games/tiberiandawn.txt` and `redalert.txt`, RA with `BRANCH release-ra`). `tools/make_release.sh td|ra` (texts from `tools/release/gen_docs.py`, `$VER: <Name> 0.2` checked, full ZIP with data only in `private/`), `tools/build_all.sh` builds both. The `$VER` tag is in each game's `bugdlg.cpp` (`CNC_PORT_VERSION`). Names changed from `CommandConquer` to `TiberianDawn` (0.1 was never published).
- **Sound default is Paula** (`SOUND=AHI|OFF` in the Tool Types; was AHI on a Warp card). Movie sound follows the sound back end (see "Movie sound").
- **Bug report (F10)**: `tiberiandawn/bugdlg.cpp`, `redalert/bugdlg.cpp` (the dialog in the style of each game: TD gradient font and black dialog, RA blue dialog and `Draw_Caption`), `common/report_amiga.cpp` (sender, from Settlers/OpenDUNE `report_amiga.c`: its own process "CnC report", priority 1, `bsdsocket.library` of its own, frames of the game server), `common/bugfiles_amiga.cpp` (numbering, server address, remembered e-mail in `<user>/bugemail.txt`), `Amiga_Write_Screen_BMP` in `video_amiga.cpp`. F10 is caught in `GScreenClass::Input` (a key press that reached `Keyboard_Process` never arrives there: the map's gadgets eat it; the old F10 frame dump on the keyboard level was removed, `dump` in autoinput stays). Files in the user drawer: `bugNNN.txt` (version, machine, scenario, house, credits, frame), `bugNNN-screen.bmp`, `bugNNN.sav` (about 125-180 KB); sent as `REPORT 1 CnCTD-0.2 F10` (`CnCRA-0.2`), fields email, text (three lines of the dialog joined), machine. Server address: file `PROGDIR:reportserver` (tests), Tool Type `REPORTSERVER=host:port`, default `83.12.152.135:6810`. The dialog: Return goes to the next field and sends in the last; Esc cancels (Tab is eaten by the edit gadget). F10 was bookmark 2 of the game (bookmarks now F9, F11, F12).
- **Server** (`AmigaSoft/Amiga_GameSerwer`, prepared, NOT deployed - needs the user's consent): two rows in `protocol.GAMES` (`CnCTD-` -> `/cnctd`, `CnCRA-` -> `/cncra`, reports only), test `test_command_conquer_reports` (25 tests pass). Without it reports from the games are listed under Settlers.
- **Tests** (WinUAE, local test server on port 16810, not the public one): TD and RA, F10 in a mission, three lines typed, SEND, "Report no. N sent. Thank you!", report with the three files on the server (`tools/autoinput/bug.txt`, `ra-bug.txt`; new autoinput command `pwait N` counts event polls, needed inside dialogs where the frame counter stands still; dialogs must call `Frame_Limiter()` to be drawn). Not yet on the real Amiga 2 (not reachable at the time) and not with the public server.
- Dialog loops of the game that draw the screen need `Frame_Limiter()` in every pass (the picture is presented from `Video_Render_Frame`); autoinput `dump` writes `RAM:cnc-frame.bin`, then `cnc-frame2.bin`, ...

## Release 0.3 and the first test on Amiga 2 (24.11.2026)
- **Published**: GitHub `cizar-szymon/Amiga_Game_CommandConquer` (public): `main` = sources, patches, tools and the Tiberian Dawn release; branch `release-ra` = only the Red Alert release (no common history with `main`, never merged; GitHub cannot open a pull request between them). WARP HUB catalog (repo `Amiga_WarpHub`): `tiberiandawn.txt` (main), `redalert.txt` (`BRANCH release-ra`), pictures from the covers `tools/release/icon/cover-td.jpg`, `cover-ra.jpg`. Server `Amiga_GameSerwer` deployed with `CnCTD-` / `CnCRA-` (pages `/cnctd`, `/cncra`).
- **Test on Amiga 2** (WARP HUB install of 0.2, start with `autoinput` from the Shell): Paula default, stack 524288 (`__stkinit`), F10 in a mission wrote `bug001.txt/-screen.bmp/.sav` to `user/` ("TCP/IP stack running", e-mail remembered), Chip memory the same before and after the game, Fast higher. Whether the report reached the public server was checked afterwards (the PC had no VPN at the time).
- **WARP HUB install failed on Amiga 2**: `TiberianDawn_release_en.txt.info` has 32 characters, FFS (Work:) allows 30 (error 205). Fix in `tools/make_release.sh`: no icon for a text whose icon name is longer than 30; the longest name is now 29 (TD) / 28 (RA). Rule in `PORTING_PLAN.md`.
- **Hang guard** (`common/amiga_watchdog.cpp`): it reported after 1 s without a heartbeat (the comment said 4 s) and left a 640 KB `RAM:cnc-hang.txt` for every long load; now 10 s, three dumps at most.
- **0.3** = this change (`VERSION`, `CNC_PORT_VERSION` in both `bugdlg.cpp`, texts in `tools/release/gen_docs.py`); patch 0028.

## Release 0.4: bug report with one text box (24.11.2026)
- The three one-line fields of the F10 window are one box (`common/bugtextbox.h`, `BugTextBox` on the game's `EditClass`; `Draw_Text` and `Handle_Key` overridden): the text is one string, wrapped by pixel width at a space (inside a word when a word is longer than the line), about 9 lines, 290 characters; a character that would not fit is ignored. Return in the e-mail field goes to the box, Return in the box sends, Esc cancels; a hint line "ENTER SENDS, ESC CANCELS". TD (black dialog, green text) and RA (blue dialog) both use it; `BUGBOX_SET_FONT` differs because `Fancy_Text_Print` has other arguments in the two games.
- Tested in WinUAE with `tools/autoinput/bug-box.txt` / `ra-bug-box.txt` (a 115 character text wrapped at "in the" in both games; with no server `Not sent: The game server did not answer`; the test server address pointed to a closed port so nothing went to the public server). Not yet on Amiga 2 with a real keyboard.
- Pitfall: `tools/build_all.sh` returns 0 when one of the games does not compile (the binary of the last good build stays): look for "error" in the log and check the size/time of both binaries.
- **F10 in Red Alert took 23 s (Amiga 2) before the window opened** (found 24.11.2026 on Amiga 2: bmp 00:01:07, sav 00:01:30): `Save_Game` of RA compresses (LCW), encrypts (Blowfish) and checksums (SHA), and `LCW_Comp` searched the whole block for every byte (quadratic). Two changes, both part of 0.4 (decision of the user: no 0.5, nobody had downloaded 0.4): (1) the saved game is made after SEND behind the notice "SAVING THE GAME, PLEASE WAIT..." (`Bug_Save`, the window opens at once; the hang guard pauses: `Amiga_Watchdog_Pause`); (2) `LCW_Comp` looks only at earlier positions that start with the same 3 bytes (hash chains, nearest first, at most 128 per position, positions below 64 KB): in WinUAE the saved game of RA after SEND 31 s -> 3 s. Test `tools/lcwtest` (Amiga program: new vs the original code, unpacking with both decoders): 391 runs, 0 bad, output +0.08% in size, ~30x faster on the hard test data. Not yet: loading such a saved game in the game, time on Amiga 2.
- **Noise of about 3 s at the start of a mission and after loading a game (TD, reported by the user 24.11.2026; not found yet).** Look: `tools/analyze_sound.py` and a dump (`PROGDIR:sound` = `dump`) of the start of a mission in WinUAE show 2.5-3 s with a high share of high frequencies (30-48 % of the energy in the first difference, music 1-3 %), louder than the music, a few seconds after the music starts. A temporary log of every started sound (kept as a patch, not committed) showed what plays then: the credits counting up (`TONE15` = `VOC_UP`, played by `CreditClass::Graphic_Logic` once per redraw: ~120 starts a second, several per frame), tank fire, rockets and big explosions (`XPLOBIG4`, `XPLOS`, noise-like by nature). That alone does not prove a fault. Hypothesis (not checked on the real machine): the mixer task of Paula (`cnc-audio`, priority 12) is not scheduled for longer than one buffer (768 frames = 35 ms), e.g. while the game reads the music from the card; then Paula plays the buffer that has just finished again, in a loop (the "old buffer"). Paula had no counter of late buffers (only AHI had), so nothing was in the log. Added: `Paula_Service` measures the gap between wake-ups of the mixer and logs every gap longer than the buffer minus 5 ms to `RAM:cnc-sound-log.txt` ("paula late #N at X s: the mixer was not scheduled for Y ms"), a summary at the end ("N late wake-ups (worst Y ms)") and "note at N s: music track started" for the start of a track. New option in `PROGDIR:sound`: `paula N` = frames per Paula buffer (256-3072, even; default 768). In WinUAE (not the real timing): 768 frames 15 late wake-ups up to 87 ms, one a second after each start of the music; 2048 frames 0. To do: run on Amiga 2 with the default and with `paula 2048`, compare the log with the noise; if the late wake-ups match the noise, make a longer buffer the default (latency +60 ms) or find what stops the task.
- **Noise of about 3 s at the start of a mission and after loading a game: found and fixed (24.11.2026, TD and RA).** Cause (shared code `common/soundio_common.cpp`): a tracker that played a music stream and was stopped before its end kept `FilePending` (buffers read ahead) and `Callback`; `Stop_Sample` only cleared `QueueBuffer`. When that tracker later played a short effect, `Simple_Copy` filled the last chunk (8192 bytes) of the effect from the leftover buffers of the old music (still compressed) and played them as samples: loud noise (full scale, 40-50 % of the energy in the first difference) until the buffers ran out. It needs music at the start of a mission, so it was missing without music (the user saw exactly that), and it hit RA without any credits counting. Found with a dump of the mixer output in WinUAE (`PROGDIR:sound` = `dump`, `tools/analyze_sound.py`), a log of every started effect and a check of every decoded chunk (full-scale chunks of a tracker with `Compression` 0: 14 in one run, 0 after the fix). Fix: `Stop_Sample` clears `FilePending`, `FilePendingSize` and `Callback`, and so does the start of every sound that is not a music stream (`StreamingStart` marks the stream start in `File_Stream_Preload`). Confirmed by the user on Amiga 2 (TD and RA, no noise in many starts).
- **The credits tick** (`CreditClass::Graphic_Logic`, TD `VOC_UP`, RA `VOC_MONEY_UP`) was started on every redraw of the tab, about 100 times a second (the loop that waits for the next frame redraws many times a frame), so the short tones ran together; now at most once per game frame (`Frame`). TD plays it at `VOL_4` (was `VOL_1`, 10 %, inaudible once it no longer stacks); the user hears it well in both games.
- **Paula late wake-ups** (kept, cheap): `Paula_Service` logs every gap of the mixer longer than a buffer minus 5 ms ("paula late #N at X s ..."), the summary at the end and "note at N s: music track started"; gaps of more than 10 s are the 32 bit E-clock of `Amiga_Prof_Now()` wrapping and are not counted. `PROGDIR:sound` = `paula 2048` makes the Paula buffer longer (256-3072 frames, default 768): in WinUAE 0 late wake-ups instead of 15. Not the cause of the noise (the late gaps on Amiga 2 were 30-67 ms), a tool for the next case.
- Test files: `tools/autoinput/snd-start.txt`, `ra-snd-start.txt`, `bug-box.txt`, `ra-bug-box.txt`; the temporary logging (effect names, chunk checks, noisy-block snapshot) is not in the code any more (one has to be written again from the notes above).
- **Every bug report in a drawer of its own (25.11.2026, decision of the user, for all ports with bug reports; written in `PORTING_PLAN.md`):** `Bug_Next_Number()` (`common/bugfiles_amiga.cpp`) takes the first number without a drawer `user/bugNNN` and without a loose file `user/bugNNN.txt` of the older releases, and makes the drawer (`CreateDir`; when that fails there is no report); `Bug_Path()` gives `user/bugNNN/bugNNN<suffix>`; the saved game goes to `bugNNN/bugNNN.sav` (a relative name: `CDFileClass` puts it below the user drawer). `bugemail.txt` stays in the user drawer; the files go to the server under their own names (no drawer). The old loose files stay where they are. Tested in WinUAE (TD `RAM:cnc/bug001/`, RA `RAM:ra/bug002/`, the loose `bug001.*` skipped) and on Amiga 2. The window "Load Game" lists only `SAVEGAME.*`, so a saved game of a report is loaded after copying it under such a name (decision of the user: it stays so). WARP HUB 0.10 offers to delete the old versions and the reports of a game (its window after "Odswiez").

## Option RESOLUTION: 640x480 (29.11.2026, not released yet, not committed)
- **Tool Type or Shell argument** (`common/amiga_tooltypes.cpp`: a Shell start now also takes `KEY=VALUE` arguments, the argument wins over the icon; up to 16 entries). Default stays 640x400 (old icons of players do not know the option); a value the card has no mode for, or anything else, gives 640x400.
- **`RESOLUTION=640x480`** (variant A, user's decision): screen 640x480, the game stays 640x400 and is presented 40 lines down (`video_amiga.cpp`: `OffX/OffY`, base address of the MOVE16 copy moved, WritePixelArray fallback likewise; the border is pen 0 = black in the game palettes, filled once at the start; mouse from IntuiMessages minus the offset, `Amiga_Mouse_Set_Window`).
- **`RESOLUTION=640x480MAP`** (variant B, user's decision): pages 640x480 (`ScreenHeight` 480 in both games' `startup.cpp`). The map and the tactical window use all 480 lines; everything made for 640x400 (menus, movies, score, map selection, side choice, in-game Options and its sub-dialogs) is drawn through `SeenBuff`/`HidPage` attached as a 640x400 viewport 40 lines down (`common/amiga_view.cpp`: `Amiga_View_Menu()` / `Amiga_View_Map()`, also sets `WindowList[WINDOW_MAIN]` to the viewport and tells the video layer the mouse offset). Switch points: `Amiga_View_Menu()` after the startup layout, in `Select_Game`, `Do_Win`, `Do_Lose`, `Play_Movie`; `Amiga_View_Map()` at the start of `GScreenClass::Render` (with `Flag_To_Redraw(true)` when the view changed). The layout of map, sidebar and power bar uses `ScreenHeight` (`MAP_SCREEN_HEIGHT` / `SIDEBAR_SCREEN_HEIGHT` in TD `function.h`, RA `display.cpp`), not `SeenBuff`, because it is computed while a menu viewport may be attached. The sidebar art keeps its 400 lines; below it is black (`SidebarClass::Draw_It`, TD and RA). `Options.Adjust_Variables_For_Resolution()` runs with the whole page, so the in-game Options dialog is centred on 480 lines; dialogs that compute their place at run time from `SeenBuff` (message boxes, sound, visual, load/save, F10) are centred anyway. TD `Blit_Display` presents `HiddenPage` (the whole buffer) instead of the viewport.
- Tests, WinUAE (correctness only): A in TD and RA up to the map; B in TD: menu and difficulty dialog in the middle, mission with the map 480 lines high, sidebar with black below, in-game Options and the abort question in the middle, abort -> main menu in the middle -> new mission 480 again, intro movie in the middle, score screen and map selection in the middle (win trigger `win=Time,Win,1,GoodGuy,None,0` in a copy of the battle scenario); B in RA: main menu in the middle, mission 480 lines, Options dialog in the middle, sidebar with black below. Default without the option: 640x400 as before.
- Amiga 1 (A1200 + Warp 1260X), TD battle scene, GameSpeed=0, two runs each: 640x400 62.7 / 56.6 fps, 640x480 (A) 57.8 / 53.8 fps: within the spread of the random battle; present 5.95-5.98 ms in both. Start from the icon with `RESOLUTION=640x480` works. Exit: screen closed, no process left, Chip unchanged, Fast about one screen bitmap less per run (256 KB / 300 KB) = the known Warp leak of Amiga 1 (each RTG screen open/close), same in 0.4.
- **B on Amiga 1** (same TD battle, GameSpeed=0, icon without Tool Types for 640x400): 640x400 59.6 / 56.9 fps (worst 50 frames 1116 / 1651 ms), 640x480 A 56.2 / 59.1 fps, **640x480MAP 50.9 / 51.4 fps** (worst 1275 / 1336 ms). Present 5.95 ms (640x400, A) against 7.04 ms (MAP, 300 KB per frame); the rest is the larger map (more cells and units drawn). Start from the icon with `RESOLUTION=640x480MAP`: 640x480, map 480 lines. Exit: screen closed, no process, Chip unchanged, Fast about one 640x480 screen bitmap less (the known Warp leak). Pitfall: a Shell start also reads the Tool Types of the icon next to the program, so a test icon with `RESOLUTION=` changes the "default" runs too.
- Not checked: the real mouse in A and B (AmiAgent has no mouse), RA on Amiga 1 (no RA data there), RA score screens in B.
- Noticed: the input loop writes every event (also each mouse move) to `RAM:cnc-log.txt` with open/close, and the profiler appends lines every 50 frames, also in release 0.4.

## Logging only with DEBUGLOG (29.11.2026, user's decision, not committed)
- A normal game writes nothing to `RAM:cnc-log.txt` in its loops any more: the line per input event (`wwkeyboard_amiga.cpp`, every mouse move opened and closed the file), the "frame N polls M" line and the PROF/SLOTS/SHAPES/COUNTS lines every 50 frames (`video_amiga.cpp`) are written only with the test option **`DEBUGLOG`** (Tool Type `DEBUGLOG=ON` or Shell argument `DEBUGLOG`; a tool type or argument without `=` now counts as `=ON`). One-time lines (start, screen mode, VRAM address, movie statistics, exit) and the autoinput lines stay. Checked on Amiga 1: without DEBUGLOG the log of a whole battle has 11 lines (6 of them autoinput).
- The PROF line now also has `logic N ticks` (game `Frame` difference) and `slept N ms` (requested `Amiga_Sleep_Us` time) per 50 presented frames: "fps" in the PROF line counts presented pictures (Frame_Limiter), not game ticks.
- Pitfall found on the way: `GameSpeed` is read from `conquer.ini` in the **user** drawer (`RAM:cnc/conquer.ini` in the tests), not from `PROGDIR:CONQUER.INI`; with only `[Intro]` there the game runs at the default speed 4 (15 ticks/s). The test runs of this day with "GameSpeed=0" in PROGDIR were at speed 4.
- **Heavy battle, 640x400 against 640x480MAP** (Amiga 1, A1200 + Warp 1260X, TD battle scenario with ~95 units, sidebar open, DEBUGLOG, two runs each; ticks per second from the `logic` field, the first 4 blocks of 50 pictures after the sidebar opens are the start of the fight):

| Mode | GameSpeed | logic ticks/s at the start of the fight | lowest | average over the battle | present per picture |
|---|---|---|---|---|---|
| 640x400 | 4 (original, 15/s) | 15.3 15.0 15.7 15.7 | 14.1 | 15.6 | 5.97 ms |
| 640x480MAP | 4 | 15.5 15.5 15.1 15.8 | 14.1 | 15.5 | 7.08 ms |
| 640x400 | 0 (as fast as possible) | 21.8 21.3 23.9 25.1 / 20.2 21.7 23.8 26.9 | 21.3 / 20.2 | 50.9 / 44.5 | 6.0 ms |
| 640x480MAP | 0 | 20.0 21.5 23.1 23.2 / 19.2 18.8 21.3 20.2 | 20.0 / 18.8 | 53.6 / 43.2 | 7.1 ms |

  At the original speed both modes hold 15 ticks/s through the whole battle (the 14.1 blocks are the 50-picture windows, the average is 15.5). The reserve in the heaviest moment: 640x400 about 20-21 ticks/s possible, 640x480MAP about 19-20 (5-10 % less), i.e. both about 30 % above the 15 needed. Each run costs about one screen bitmap of Fast RAM (Warp leak, ~4 MB after a dozen runs on Amiga 1).

## Release 0.5 (29.11.2026)
- **Default is the tall map** (user's decision): without a RESOLUTION entry the game opens 640x480 with the taller map (`Amiga_Tall_Map()`: no entry or `640x480MAP` -> tall, when the card has an 8-bit 640x480 mode; otherwise 640x400). `RESOLUTION=640x400` gives the original screen, `RESOLUTION=640x480` the 640x400 picture with bars. The icon of the package has all three values in brackets as hints (WARP HUB does not replace the player's icon, so old icons behave the same as the new one).
- Texts: settings and release notes (PL/EN) describe the default and the option; DEBUGLOG is not in the player texts nor in the icon (this project has no developer texts).
- Test on Amiga 1 with the release binary: no Tool Type -> 640x480 tall map; `RESOLUTION=640x400` -> 640x400; start from the 0.5 icon (all in brackets) -> tall map; `$VER` 0.5; exit: screen closed, no process; Fast about one screen bitmap per run (Warp leak); Chip 4 KB less after three runs (one of them from the icon through Workbench), not examined.
- Packages: `releases/amiga/TiberianDawn-0.5.zip`, `releases-ra/amiga/RedAlert-0.5.zip` (branch `release-ra`), `private/*-0.5-full.zip`; 0.4 ZIPs in `private/old`.

## Map selection: slow colouring of the countries (10.12.2026, release 0.6)

- Cause: the dissolve `Bit_It_In_Scale` (TD `mapsel.cpp`; colouring of the territories after a mission, also the grey Earth and the last-mission map, and the score screen) draws two whole frames per two of its 200 lines (`Call_Back_Delay(delay)` + `Call_Back_Delay(0)`). Each frame scales the whole 320x200 page to 640x400 (`Interpolate_2X_Scale`), copies the page and sends it to the card, so on the Amiga the frame cost, not the clock, set the length.
- Change (Amiga only, `#if defined(__amigaos__) && !defined(CNC_OLD_DISSOLVE)`): the lines advance by the 60 Hz clock at the pace of the original at its 120 fps limit (`4 * ticks / (2 * delay + 1)` lines), one frame shows all lines that are due. Same random order and dagger. With `DEBUGLOG` the log gets `dissolve WxH delay D dagger G: N ticks`. `CNC_OLD_DISSOLVE` builds the old loop for comparison.
- Test, WinUAE (correctness and a rough A/B; scenario SCG01EA with `WIN=Time,Win,1,GoodGuy,None,0` in `RAM:cnc`, `nomovies`, autoinput new game → score → map): map of Europe correct after the change (frame dump). Ticks of 1/60 s, old → new: grey Earth 182 → 52, GDI advance 440 → 152, Nod advance 434 → 153 (17.6 s → 6.0 s together).
- **Amiga 2** (A4000 + Warp 7060, same test, data from `WorkSD:Games/TiberianDawn/data`, Paula sound on): old → new grey Earth 285 → 54 ticks, GDI advance 574 → 154, Nod advance 578 → 153 (**24.0 s → 6.0 s** together). Map complete afterwards (AmiAgent shot, false colours of the 8-bit screen). Binaries: `build/amiga/vanillatd_dissolve`, `vanillatd_olddissolve`; test drawer `build/amiga/dtest`.
- **Twice as fast (user's decision 10.12.2026):** the advance of the territories (dissolve with the dagger) uses 8 instead of 4 lines per 1.5 ticks; grey Earth, last-mission map and score screen stay at the original pace. Amiga 2: GDI 154 → 78 ticks, Nod 153 → 78 ticks (1.3 s each), grey Earth 53 (unchanged); map complete afterwards. Binary `build/amiga/vanillatd_dissolve2`.

## Release 0.6, Tiberian Dawn only (10.12.2026)

- The dissolve change above (engine commit on `amiga`, patch 0034). Red Alert has no change and stays 0.5: the release number is now per game (`CNC_PORT_VERSION` in the game's `bugdlg.cpp`; `make_release.sh` and `gen_docs.py` read it from there, `VERSION` = the newest of the two); the 0.6 entry of the release notes is in TD only.
- `tools/release/make_zip.py` gave the E bit only to a program called `CommandConquer` (the old name), so `TiberianDawn` and `RedAlert` were unpacked by UnZip without E (0.5 too; WARP HUB was not affected, it writes the files itself). The list now has `TiberianDawn` and `RedAlert`.
- Test on Amiga 1 (Amiga 2 not reachable from the PC's network at the time): public ZIP unpacked with UnZip in `RAM:` (program `----rwed`), `Version` 0.6, the same map test with the release binary and the data of `Work:Games/TiberianDawn`: grey Earth 54 ticks, GDI 79, Nod 79 (as on Amiga 2). Not started from the icon (AmiAgent has no mouse).
- Packages: `releases/amiga/TiberianDawn-0.6.zip`, `private/TiberianDawn-0.6-full.zip`; 0.5 ZIPs in `private/old`.
