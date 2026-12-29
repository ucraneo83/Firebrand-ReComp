# Firebrand ReComp — project plan

*Native-PC static recompilation of the Red Arremer / Firebrand trilogy, as one collection.*
Draft 2026-12-28. Nothing built yet — this is the plan only.

> **Decided by user 2026-12-28:** name = **FirebrandReComp**; build order = **Demon's Crest first**;
> GB = **Route A** (recomp clean DMG + native colour layer). Demon's Crest recomp session kicked off.

---

## 1. Concept & scope

Three games, one protagonist (Firebrand / Red Arremer), three different consoles. The goal is a
**native Windows / Steam Deck port of each**, built by **static recompilation** (CPU machine code →
C → native binary), under the same firm model we use for `QuintetRecomp` and `UNSquadronSNESRecomp`:

- **The player supplies their own ROM.** The program recompiles it **locally at first run**.
  We ship **no game data, ever** (no ROMs, no generated C in the repo).
- **Enhancements are our own code** (launcher, controller, save states, upscale, 60 fps where safe,
  MSU-1 for the SNES game). Any translation/patch is **player-supplied**, applied wholesale.
- Not a remake, not HD-2D. Pixel art kept. Same philosophy as quintet-recomp.

The three games do **not** share an engine (unlike the Quintet trilogy), because they target three
CPUs. What unifies the *collection* is a **shared enhancement layer** and a shared launcher — see §6.

### The three titles (all clean USA ROMs already on disk)

| # | Game | Year | Platform | CPU | Local clean ROM |
|---|------|------|----------|-----|-----------------|
| 1 | Gargoyle's Quest (base for **our GQ DX**) | 1990 | Game Boy (DMG) | Sharp LR35902 | `GargoylesQuestDX/roms/gq1/Gargoyle's Quest (USA, Europe).gb` |
| 2 | Gargoyle's Quest II: The Demon Darkness | 1992 | NES | Ricoh 2A03 (6502) | `GargoylesQuestDX/roms/gq2/Gargoyle's Quest II (USA).nes` |
| 3 | Demon's Crest | 1994 | SNES | WDC 65816 | `demons-crest-mod/rom/clean.sfc` |

---

## 2. Confirmed hardware & feasibility (read from the ROM bytes, 2026-12-28)

| Game | Mapper / mapping | ROM size | Coprocessor | Save | CPU | Verdict |
|------|------------------|----------|-------------|------|-----|---------|
| GQ (GB) | **MBC1**, **DMG-only** (CGB flag `0x0143`=`00`) | 128 KB | none | none | LR35902 | ✅ cleanest GB case |
| GQ II (NES) | **MMC3 / mapper 4**, PRG 128 KB + CHR-ROM 128 KB, horiz mirror | 256 KB | none | password (no SRAM) | 6502 | ✅ best-supported NES mapper |
| Demon's Crest (SNES) | **LoROM + FastROM** (map byte `0xFFD5`→`0x30`), ROM type `0x00` | 2 MB (no copier header) | **none** | password (no SRAM) | 65816 | ✅ easiest SNES class (= Soul Blazer / U.N. Squadron) |

**Every one of the three is a best-case recomp candidate:** no enhancement chips (no SA-1, SuperFX,
DSP, MMC5), no battery SRAM (all password-based), and the three most common/best-supported mappers
for their platforms. This is as friendly as retro recomp gets.

> Note: my earlier memory had Demon's Crest as HiROM — the bytes say **LoROM + FastROM**. FastROM only
> changes bus timing (3.58 MHz), which the recomp models; mapping is the easy one.

---

## 3. Toolchain — the `mstan` recomp ecosystem

All three platforms already have a static recompiler in the **same family** we use for Quintet/U.N.
Squadron (author `mstan` / RetroPortingToolKit). Confirmed 2026-12-28:

- **SNES → `snesrecomp`** — our mature tool (Quintet × 3, U.N. Squadron). MSU-1 supported, per-game
  bring-up, unsupported-coprocessor blocklist (not triggered here). → **Demon's Crest**.
- **NES → `nesrecomp`** — beta; real ports exist (`mstan/YoshiNESRecomp`, `megaman3nesrecomp`,
  `Mother1NESRecomp`, `GumshoeNESRecomp`, `FaxanaduRecomp`). GQ II is already on our own NES
  shortlist in recomp-ports-initiative. 6502 translated to C, Nestopia core as the oracle.
  → **Gargoyle's Quest II**.
- **GB → `gb-recompiled` / `gbrecomp`** — upstream `arcanite24/gb-recompiled`; `sp00nznet` fork drives
  Link's Awakening DX and Pokémon Gold; translates DMG CPU code → portable C, CMake/Ninja build,
  `gbrecomp game.gb -o out/`. Targets **original DMG ROMs** — which is exactly what GQ 1 is.
  → **Gargoyle's Quest** (see §4 for the DX-colour wrinkle).

**Licensing (critical):** the `mstan` frameworks are **PolyForm Noncommercial 1.0.0**. Per
documentation-statement and the U.N. Squadron rule: in our docs state only that *what this
project adds* was built with Claude under supervision, **drop the "use by asking permission" line**
(it contradicts PolyForm NC), and the **Network Overlord verifies licence/credits before any public
push**. `gb-recompiled` licence must be re-read at bring-up (upstream vs fork may differ). ROMs and
generated C never go to GitHub (`*.gb`/`*.nes`/`*.sfc` and `src/gen/` gitignored).

---

## 4. The Game Boy decision (Firebrand's DX colours)

**Our GQ DX** is a ROM hack: the original DMG game re-coloured for the GBC (CGB palettes), built in
WSL `~/gq` as assembly + our own GB core `core/gb.cpp`. `gb-recompiled` targets **DMG**. So:

- **Route A (recommended): recomp the original DMG ROM, re-apply DX colour as a native layer.**
  `gbrecomp` on the clean `.gb` (DMG, no CGB registers → clean recompile), then the DX colourisation
  becomes **our own native enhancement** — palette tables + the per-tile colour-class logic we
  already wrote in `tools/redraw.py` / `tools/colors.py`, ported to run against the recompiled PPU
  output. This *matches the firm model exactly* (DX colours = our code, not baked game data) and
  avoids depending on CGB support in the recompiler. Our DX asm research maps almost 1:1 to palette
  data the native layer can apply.
- **Route B: recomp the GBC DX ROM directly.** Needs CGB-mode support in `gb-recompiled` (uncertain
  — upstream is "original Game Boy" / DMG). Higher risk, and it would mean shipping a recompile of
  *our hacked* ROM rather than a clean one. Only pursue if Route A's native colour layer proves too
  costly.

Either way, **our `core/gb.cpp` is the comparison oracle** for the recomp (same role Mesen/Nestopia
play for the others) — a big head start no other recomp candidate has.

---

## 5. Per-game bring-up (each is its own dedicated session, like U.N. Squadron)

Common first step for **every** game (the recomp-ports-initiative anti-duplication lesson from
BoF / Ys III): **re-check `mstan`'s profile + that framework's issues/forks/commits for an in-progress
port of this exact game, and PAUSE if a usable third-party one exists** — contribute or build our
layer on top instead of duplicating.

### 5a. Demon's Crest — SNES (`snesrecomp`) — *recommended first*
1. Stage ROM, write `rom.cfg` (LoROM/FastROM, 2 MB, no SRAM), scaffold via
   `tools/new_project/setup_project.sh` (1 player, recomp-ui launcher on, no GitHub), pin framework.
2. `tools/regen.sh` (65816→C) + `cmake … Release` — **first native build (HEAVY → WSL Director ticket)**.
3. Boot-test; bring-up in `src/game_rtl.c` using a beam-aligned driver baseline (title-driver refs:
   `MetalWarriorsSNESRecomp`, `GundamWingEndlessDuelSNESRecomp`, plus our own Quintet drivers).
4. Watch items: FastROM timing, any HDMA/pseudo-mode-7 scaling on bosses/overworld, password entry
   screen. Vanilla-first; enhancements after it plays end-to-end.
5. Oracle = Mesen/bsnes. Playthrough by script as in audit-as-played.

Why first: our strongest toolchain, the easiest SNES class, and we already have `demons-crest-mod`
(autosave/worldmap/boss-bar asm research) to inform the native QoL layer — see §7.

### 5b. Gargoyle's Quest II — NES (`nesrecomp`)
1. Scaffold nesrecomp project; MMC3 bank-switching + IRQ (scanline counter) is the main driver work
   (MMC3 IRQ timing is the classic NES gotcha — split-screen status bar).
2. Regen (6502→C) + build (HEAVY → ticket). Oracle = Mesen (we already use it for GQ DX).
3. CHR-ROM bank animation, password save screen, the overworld/stage structure.
4. Cleanest NES CPU of the three; good "learn nesrecomp" project.

### 5c. Gargoyle's Quest — GB (`gb-recompiled`, Route A)
1. `gbrecomp` on clean DMG `.gb`; CMake/Ninja build (HEAVY → ticket). Oracle = **our `core/gb.cpp`**.
2. Get vanilla DMG (greyscale) running natively end-to-end first.
3. Add the **DX native colour layer** (§4): port `tools/colors.py` / `redraw.py` colour-class data +
   Firebrand arm/wing redraw rules (gargoyles-quest-sprites) to run on recompiled PPU output.
   Re-use every DX lesson (sinking-sand strip, bracelets/anklets, light-fringe) as native data.

---

## 6. Shared enhancement layer (what makes it a "collection")

One codebase of **our** enhancements, reused across all three ports:

- **`recomp-ui` launcher** — single front-end listing all three; each title recompiles the player's
  own ROM on first run.
- **Input**: modern controller + analog-stick handling (reuse Quintet's deadzone/hysteresis work —
  hard lessons already paid in quintet-recomp).
- **Display**: integer/sharp-bilinear upscale, optional CRT; **widescreen only where each game allows
  it** (prove per-scene, like Quintet — Demon's Crest and GQ II have fixed status bars to respect).
- **Save states / rewind** (all three are password games → save states are a big QoL win).
- **60 fps** only where it doesn't break game logic (opt-in per game; Quintet's Terranigma precedent).
- **MSU-1 music packs** for Demon's Crest (snesrecomp supports it; player-supplied packs).
- **Patch compatibility**: player may drop in their own translation/retranslation or ROM-hack patch;
  we apply it wholesale, never distribute it.

---

## 7. Relationship to existing projects (don't collide)

- **`demons-crest-mod`** (local asm ROM hack: autosave, worldmap, boss bar, speed, retranslation) is
  a **different product** (an enhanced `.sfc`) from the recomp (a native PC port). Keep them
  separate. Its QoL *ideas* inform the recomp's native layer, and a player could supply its patch to
  the recomp. Do not merge the two.
- **Gargoyle's Quest DX** (`~/gq`, public repo, Laniker kit) continues as the GBC ROM hack. The
  recomp's GB entry *reuses its research and core* but is a separate deliverable.
- Both GQ 1 and GQ 2 ROMs already live under `GargoylesQuestDX/roms/` — stage copies for the recomps;
  never commit them.

---

## 8. Coordination & logistics (house rules)

- **Heavy runs need a WSL Director ticket** — every `regen` + `cmake` build, every scripted
  playthrough or full test suite is 🔴 HEAVY; **only one heavy run machine-wide at a time** on this
  4-core / ~8 GB box. Request → `GRANTED` → `RELEASE`. Scaffolding / header reads / editing are 🟢
  LIGHT (no ticket). See wsl-director.
- **All GitHub + Laniker uploads go through the Network Overlord** (coordination-sessions): send
  `REVIEW …` (GitHub) / `UPLOAD …` (Laniker). Project sessions don't push, release, or upload.
- **No tester kit** — only FF/CT/Quintet have testers (iker-tester). This collection, like U.N.
  Squadron and GQ DX, keeps **no** `Espacio de Prueba` kit; testing builds go to Laniker
  **"Claude Projects"/FirebrandReComp** via the Network Overlord.
- Repo **private** until it plays and the Network Overlord clears the PolyForm-NC licence/credits;
  public only on the user's explicit yes (first-time publish).

---

## 9. Risks & open decisions

**Risks**
- GB CGB-colour path (§4) — mitigated by Route A (native colour layer, our own code).
- MMC3 scanline-IRQ timing on NES (status-bar split) — classic, but well-trodden in nesrecomp ports.
- Demon's Crest pseudo-mode-7 / HDMA effects — verify during bring-up, snesrecomp models PPU.
- `nesrecomp` / `gb-recompiled` are **beta** — expect more bring-up than snesrecomp.
- Three CPUs = three separate bring-ups; this is **not** a shared-engine trilogy — scope it as 3
  ports + 1 shared enhancement layer, not one port done thrice.

**Decisions for you**
1. **Collection name** (`FirebrandReComp` provisional).
2. **GB route A vs B** (recommend A).
3. **Build order** — recommend **Demon's Crest first** (strongest toolchain, easiest class), then
   GQ II (NES), then GQ (GB). Or do GQ II first if you'd rather prove `nesrecomp` early.
4. **All three at once vs one at a time** — on this small box, one dedicated session at a time is
   kinder to the machine; the shared enhancement layer can be factored once the first one plays.
5. Public or private at start (recommend private until it plays).

---

## 10. Suggested first steps

1. You confirm name + build order (+ GB route).
2. Spin up the first dedicated recomp session (recommend **Demon's Crest / snesrecomp**): scaffold +
   `rom.cfg` (LIGHT), then request a WSL Director ticket for the first `regen` + build.
3. In parallel (no heavy run), draft the shared `recomp-ui` launcher skeleton and the GB native
   colour-layer spec from the DX sources.
4. Keep ROMs and generated C out of git from commit #1.

---

*All code this project adds is built with Claude, from Anthropic, under the maintainer's supervision.
Frameworks used (`snesrecomp`, `nesrecomp`, `gb-recompiled`) are third-party under their own licences
(PolyForm Noncommercial) — respected, not re-licensed. No game ROMs or game data are included.*
