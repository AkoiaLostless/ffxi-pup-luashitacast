# FFXI Puppetmaster LuAshitacast profile

Puppetmaster job profile for LuAshitacast (Ashita v4), built on Rag's LuAshitacast (RAGS) v320 common files. Level-75 era content (Horizon).

PUP Lua inspired by LUA from GetAwayCoxn's Lv99 LUA  
Distilled and formatted for integration with Rag's LUA

## Install

```
Ashita/config/addons/luashitacast/
├── <CharacterName_ID>/
│   └── PUP.lua                from this repo (your gear and settings)
└── common/
    ├── gcinclude-pup.lua      from this repo (all PUP-specific logic)
    ├── gcinclude-rag.lua      Rag's v320 (not in this repo)
    ├── gcmelee.lua            Rag's v320 (not in this repo)
    ├── gcmage.lua             Rag's v320 (not in this repo)
    └── gcdisplay-rag.lua      Rag's v320 (not in this repo)
```

- `PUP.lua` goes in your character folder.
- `common/gcinclude-pup.lua` goes in the `common` folder inside `luashitacast`, next to Rag's files.
- Rag's four files are not in this repo; get them from RAGS: https://github.com/yzyii/luashitacast

## PUP commands

| Command | What it does |
|---|---|
| `/pupmode` | Cycles the automaton mode: Tank → Melee → Ranged → Mage → Heals. While the automaton is out, the matching set (`Pet_Tank`, `Pet_Melee`, `Pet_Ranged`, `Pet_Mage`, `Pet_Heals`) is worn on top (over `Pet_Idle` when you're idle), so pet HP/MP+ pieces are already on before it engages. Pet magic legs follow it: Heals → `Pet_Magic` + `Pet_Magic_Cure`, Mage → `Pet_Magic` + `Pet_Magic_Black`. |
| `/pupmode <name>` | Jumps straight to a mode, e.g. `/pupmode ranged`. |
| `/tp` (or `/tpset`) | Cycles LowAcc → Hybrid → HighAcc. Engaged: `TP_LowAcc` is the base, plus `TP_Hybrid` or `TP_HighAcc`. Automaton engaged and you not: `Pet_Only_Tp_LowAcc` / `_Hybrid` / `_HighAcc`. Weaponskills: `WS`, plus `WS_HighAcc` in HighAcc, then that weaponskill's own set. |
| `/petdt` | Toggles `Pet_Dt` on top of everything else. |
| `/petws` | Toggles automatic pet weaponskill gear (`Pet_WS` melee, `Pet_RNGWS` ranged). On by default. |
| `/staff` | Toggles weapon swaps while casting. Off by default, so Main and Sub stay put during precast and midcast. Turn it on to let a staff in your spell sets or Rag's elemental staves go on. Starting value: `allow_staff_swaps` in `PUP.lua`. |
| `/pupdebug` | Prints PupMode, IdleSet, pet, Lock, the pet magic legs, your Status, SubJob and the `Resting_MPSub` staff. |

## Automatic PUP behavior

- **Maneuvers:** using a maneuver puts on that element's set before the maneuver is sent and holds it 0.5 seconds after it finishes: `JA_Fire_Maneuver`, `JA_Ice_Maneuver`, `JA_Wind_Maneuver`, `JA_Earth_Maneuver`, `JA_Thunder_Maneuver`, `JA_Water_Maneuver`, `JA_Light_Maneuver`, `JA_Dark_Maneuver`.
- **Other job abilities:** Activate / Deus Ex Automata → `JA_Activate`, Repair → `JA_Repair`, Maintenance → `JA_Maintenance` (Automat. Oil +2), Overdrive → `JA_Overdrive` (also kept on while the buff is up), Ventriloquy → `JA_Ventriloquy`, Role Reversal → `JA_Role_Reversal`.
- **Full MP on a mage subjob (RDM / WHM / BLM / BLU):** `IdleMaxMP` goes on while idle in a Normal or Alternate idle set with your MP at or above your max (from `/setmp` or the `*SJMaxMP` settings in `PUP.lua`), and while resting once MP reaches 95%. Same rule as Rag's mage profiles.
- **Resting on an MP subjob:** on DRK, WHM, RDM, BLM or BLU, `Resting_MPSub` (your Dark Staff) goes on over Rag's Resting set after the same 16 second wait.
- **/DRK extras (Rag v320):** Weapon Bash → `WeaponBash`; Stun with `/mode` Accuracy → `StunACC`.
- **Subjob TP pieces:** while engaged, `TP_DRG` on /DRG and `TP_THF` on /THF.
- **Weaponskill sets:** `WS` goes on, then `WS_HighAcc` when `/tp` is HighAcc, then that weaponskill's own set: `WS_Howling_Fist`, `WS_Dragon_Kick` or `WS_Asuran_Fists`. Any weaponskill works the same way with a set named `WS_` plus its name, spaces as underscores.
- **/DRG Jumps:** Jump → `DRG_Jump`, High Jump → `DRG_Jump` with `DRG_HighJump` layered on top.
- **Weapons in your sets beat the weapon loadout:** a Main, Sub or Range you list in a gear set (Idle, TP, `Pet_Only_Tp_*`, `/pupmode` sets and so on) stays on instead of being replaced by your `/wl` weapon loadout. Slots a set leaves out or sets to `''` keep the loadout's weapon.
- **Automaton casting:** `Pet_Casting` goes on while the automaton is casting a spell, plus `Pet_Casting_Cure` for healing spells or `Pet_Casting_Black` for everything else. Disabled by Horizon Mode, so it only works on servers without it.
- **Automaton out:** `Pet_Idle` is layered over Idle while the automaton is out and you are idle.

## Rag's commands

### Idle overrides

Each one switches your idle set to that set. Type the same command again to go back.

| Command | Set |
|---|---|
| `/idle` | Swaps `Idle` ↔ `IdleALT` |
| `/dt`, `/pdt` | `DT` |
| `/mdt` | `MDT` |
| `/fireres`, `/fres` | `FireRes` |
| `/iceres`, `/ires`, `/bres` | `IceRes` |
| `/lightningres`, `/lres`, `/tres` | `LightningRes` |
| `/earthres`, `/eres`, `/sres` | `EarthRes` |
| `/windres`, `/wires`, `/ares` | `WindRes` |
| `/waterres`, `/wares`, `/wres` | `WaterRes` |
| `/evasion`, `/eva` | `Evasion` |
| `/override`, `/or` | `Override` |

### Melee and general

| Command | What it does |
|---|---|
| `/kite` | Toggles the `Movement` set on. |
| `/lock` | Toggles an equipment lock (`/lac disable all` / `enable all`), so nothing swaps until you turn it off. |
| `/lockset <1-3>` | Equips `LockSet1`, `LockSet2` or `LockSet3` and locks your gear. Use `/lock` to unlock. |
| `/weapon`, `/wl` | Cycles your weapon loadout 1 → 2 → 3 (`Weapon_Loadout_1`-`3`). `/wl 2` jumps to loadout 2. |
| `/dps` | Toggles DPS mode (on by default). Off stops TP sets and weapon loadouts going on when you engage. |
| `/lag` | Toggles lag mode. On turns off midcast delays, for a laggy connection. |
| `/sethp <number>` | HP below which regen gear goes on while idle. Overrides `max_hp_in_idle_with_regen_gear_equipped` in `PUP.lua`. |
| `/addhp <number>` | Extra HP added to that threshold. |
| `/resethp` | Clears `/sethp` and `/addhp`. |
| `/warpme` | Equips your Warp Cudgel and uses it after 31 seconds. |
| `/reraise` | Equips your Reraise Hairpin and uses it after 31 seconds. |
| `/horizonmode` | Horizon Mode Toggle |

### Magic (for your subjob spells)

| Command | What it does |
|---|---|
| `/mode` | Cycles magic mode Potency ↔ Accuracy. Accuracy uses `EnfeeblingACC` and gcmage's accuracy sets. |
| `/setmp <number>` | Your max MP, for gcmage's MP-based gear checks and `IdleMaxMP`. Overrides the `*SJMaxMP` settings in `PUP.lua`. |
| `/addmp <number>` | Extra MP added to that value. |
| `/resetmp` | Clears `/setmp` and `/addmp`. |

## What Horizon Mode turns off

With LuAshitacast's Horizon Mode on, your normal gear check runs only once after each of your own actions (an ability, spell, weaponskill, ranged attack, item or `/lac fwd` command). It does not keep re-checking in the background. Your action gear (job abilities, maneuvers, precast, midcast, weaponskills) still works as normal. Anything that waits for something else to happen does not update until your next action:

- **Pet weaponskill gear:** `Pet_WS` and `Pet_RNGWS` don't go on when the automaton reaches TP or starts a weaponskill.
- **Pet magic by spell type:** the profile can't react to which spell the automaton casts. That's why the pet magic legs follow `/pupmode` (Heals / Mage) instead, and why the `Pet_Casting` sets never go on.
- **Automaton engaging or disengaging:** `Pet_Only_Tp_*`, the `/pupmode` sets and `Pet_Idle` don't switch when the automaton engages, disengages or is deployed.
- **Movement, town and buff changes:** `Movement`, `Town`, Aftermath / Mjollnir Haste TP sets and similar only change on your next action.

Typing any profile command (for example `/pupdebug`) counts as an action and makes the gear check run once.

Whether these features can be used may need approval from the HorizonXI team.
