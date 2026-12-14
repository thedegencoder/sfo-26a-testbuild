# SFO 2.6a test build — bug fixes (patched `mp20282_main.cct`)

Orig md5 `48116cd1356b507a2c43263448f116ce` → patched `281974804cbe13d566430715864feb82`
(5403447 → 5404486 bytes). Rebuild: `tools/build_26a.sh`.

All fixes are compiled-bytecode patches (no source). Verified by ProjectorRays re-decompile:
the patched cast decompiles to all 285 scripts and the ONLY differences vs the original are the
intended lines below — every other script is byte-identical.

## Fixes in this build (6 scripts changed)
1. **Cyber Akuma Shinku beam** (`sMainLoop`, id 2538). Beam-flip gate (fnFlip1-4, p1-p4, 8 chains)
   omitted `cyb`, so Cyber Akuma's beam sprite never flipped facing left (collision already had
   cyb). Added `or (pNname = "cyb")` to all 8 chains. **[user-reported]**
2. **Cyclops P2/P4 freeze on heavy Optic Blast** (`cyc_02` id 2573, `cyc_04` id 2576). P1/P3 convert
   `qcf3 → suf7`; P2/P4 did not, so heavy optic stuck them in qcf3 forever. Added
   `if pNstate = "qcf3" then pNstate = "suf7"` to fnAction (mirrors P1/P3). **[user-reported:
   "Cyclops freezes on high punch"]**
3. **Iron Man P2/P4 freeze on heavy qcf** (`iro_02` id 2621, `iro_04` id 2624). Identical cause/fix
   as Cyclops (same qcf3→suf7 redirect was missing for P2/P4). **[found while fixing #2]**
4. **Chun-Li P4 `sup4` super** (`chu_04` id 2560). P4 tested `(p4state="sup2") or ("sup5") or
   ("sup6")` where P1/P2/P3 use `sup4/sup5/sup6` — a copy-paste typo leaving P4's sup4 super
   unhandled. Repointed the first clause `sup2 → sup4` (added a `sup4` literal). **[audit-found]**

## NOT fixed (verified, deliberately left)
- **Ken Hadoken "sometimes backwards":** fireball speed = `(80 - iAFPS) * k` with no clamp for
  negatives (only a `=0 → 17` guard). At the game's ~40 FPS cap speed stays positive; it only goes
  negative if measured FPS spikes **>80** (a measurement glitch/turbo). LATENT — needs a VM repro to
  confirm the trigger, and a blind clamp could alter normal fireball speed. Left alone.
- **P3/P4 Bison & Sakura "follow anywhere":** no bytecode signature found. Needs a repro (human vs
  CPU? which move?) before it can be located. Note: Sakura has no AI handler and P4 Gambit AI is
  named `;` — possible leads.
- **Onslaught P3/P4 super (#15):** audit-found (not user-reported). Confirmed asymmetric — super
  setup keyed to `qcf1/2/3` where P1/P2 use `sub4/5/6`. 3-state remap with semantic uncertainty;
  can be added on request + VM confirmation.

## Deployment (IMPORTANT — for 1-Hitta)
2.6a **streams casts from the server (sfohaven)** and caches locally, so a local drop-in gets
re-downloaded. Deploy this **server-side** in place of the live `mp20282_main.cct`. Keep the original
for rollback. Then gameplay-test: Cyber Akuma Shinku beam direction; P2/P4 Cyclops + Iron Man heavy
specials (no freeze); P4 Chun-Li `sup4` super.
