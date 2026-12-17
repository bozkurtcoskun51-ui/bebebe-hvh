# bebebe HvH Configs

HvH config presets for two community cheats, together with the generator sources used to build them.

## Contents

| Path | What |
| --- | --- |
| `configs/fatality/hvh.cfg` | Fatality / Pukan HvH config |
| `configs/neverlose/hvh.one` | Neverlose HvH preset |
| `source/fatality/build_hvh.py` | Generator for the Fatality config |
| `source/fatality/field_map.json` | Field hash to `group.item` name map for the analyzed build |
| `source/fatality/lz4cfg.py` | Pure-stdlib LZ4 block and config codec helpers |
| `source/neverlose/make_hvh.py` | Generator for the Neverlose preset |
| `LICENSE` | MIT license |

## What is in the configs

### Fatality / Pukan (`hvh.cfg`)

- Ragebot: enabled, silent, no spread, 12 backtrack ticks. All 6 weapon groups (pistol, smg, rifle, shotgun, sniper, lmg) get all hitboxes enabled, autostop, dynamic point scale, hit chance 70-85, min damage 70-100, point scale 85, max FOV 180. The old sniper `min damage override` (value 11) is disabled.
- Anti-aim: enabled, `pitch = 2` (up, -89; `1` is down, +89), hide onshot, avoid backstab, direction indicator with glow.
- Visuals: enemy ESP (box, outline, health + value, ammo + value, name, weapon, skeleton, flags, oof arrow), enemy chams + ragdoll chams, enemy glow + ragdoll glow, projectile ESP, trajectory, inferno glow, penetration crosshair, bomb timer, spectator list.
- Movement / misc: bhop, airstrafe, reveal radar, auto revolver, auto scope. Menu key stays Insert (45).
- 69 fields differ from the base `da.cfg`; every other field, key and value type is kept from the base config.

### Neverlose (`hvh.one`)

- Ragebot: enabled, silent, no spread disabled so it does not clash with double tap (mode 2), FOV 180, hitchance 90, min damage 95, lethal, auto point scale, point scale 60, hitboxes = first 3 of 6 slots, quick stop, quick scope, auto scope, prepare revolver, auto stop, stop early, stop between shots, extrapolation, refine shot, double tap, automatic fire, 3 history ticks.
- Anti-aim: enabled, `pitch = 3` (as saved in the preset; `default.one` ships `1`), hide shots, suppress breathing, fast weapon switch, auto adjust.
- Enemy ESP and glow with all 29 enemy ESP items enabled. World visuals: bomb / weapons / grenades / hostages items, trajectory, smoke and inferno radius, projectile inferno, effects, tracers, impacts, 2D hitmarker with damage, removals.
- Misc: indicators, hitmarker, tracers, grenade prediction, grenade ESP, landing prediction, grenade warning, smoke and inferno radius, knife bot, reveal radar, anti AFK, bunnyhop.
- 87 keys differ from `default.one`; key order and count (3606 keys) are preserved.

## Install

### Fatality / Pukan

1. Copy `configs/fatality/hvh.cfg` into your Fatality config folder (the one that contains `da.cfg`, for example `C:\fatality\`).
2. Open the menu (Insert), go to the Configs tab and load `hvh`.

### Neverlose

1. Copy `configs/neverlose/hvh.one` into your Neverlose configs folder (the one that contains `default.one`).
2. Load `hvh` from the presets list.

## Regenerate from source

Base configs are not bundled. Use your own `da.cfg` / `default.one` from the cheat installs. Only Python 3.9+ standard library is needed.

```powershell
python source/fatality/build_hvh.py --base da.cfg --out hvh.cfg
python source/neverlose/make_hvh.py --base default.one --out hvh.one
```

Both generators validate their output after writing (field/key count, value types, round-trip decode for the Fatality config). To check an existing Fatality config:

```powershell
python source/fatality/lz4cfg.py verify path\to\hvh.cfg
```

With the same base files, both generators reproduce the shipped configs byte-for-byte.

## Format notes

- **Fatality / Pukan `.cfg`**: 4-byte little-endian uncompressed size followed by a raw LZ4 block of compact JSON `{"fields": {...}, "version": 2}`. Keys are `%08x` of the 32-bit FNV-1a hash (offset basis `0x84222325`, prime `0x1b3`) over `"<group>.<item>"`. `field_map.json` maps all 720 keys for the analyzed DLL build, so a different cheat build may use different hashes. The generator writes a literal-only LZ4 block, which is valid for any standard LZ4 block decoder; the original file uses a compressed block, so file sizes differ.
- **Neverlose `.one`**: flat JSON object of `"section.key": value` entries, 3606 keys in this build, one key per line with arrays kept inline.
- **Anti-aim values**: `hvh.cfg` pitch mapping (1 = down / +89, 2 = up / -89) was read from the cheat's create-move code. `hvh.one` keeps `antiaim.pitch = 3` exactly as found in the saved preset; it was not re-verified against game behavior.

## License

MIT, see `LICENSE`. It covers the generator sources and the config files in this repository. Cheat names and any third-party files remain the property of their owners; this repository is not affiliated with or endorsed by them. The license does not shield against DMCA or ToS takedown requests.

## Status and disclaimer

- Both files were verified structurally: field counts, value types, round-trip decode (Fatality) and byte-identical regeneration from the same base (both). They were not battle-tested in live matches as part of this package; adjust hit chance, min damage and pitch to taste.
- Use at your own risk, for local / HvH play. Cheating on VAC-secured or public servers risks your account.
