# MMO Skill Mastery - Standalone Content Pack

A Hytale asset pack that ships the **Mastery Trainer and what he teaches** for
the [MMO Skill Tree plugin](https://wintergreen-solutions.com). Everything he sells
is a priced trainer pick on CommonLib's tracks, on the home skill's own track, so the
pack ships data only. The two wallets the steps are priced in, Mastery Points and
Life Essence, and the Mastery Point ladder come with MMO Skill Tree itself from 2.0.0.

## What's included

- **19 Focuses** (`Server/ZiggfreedCommon/GeneratorRows/MMOSkillTree/Focus/`, one row
  each, written into five steps a Focus by `TrackPickGenerators/MMOSkillTree/Mmo_Focus_Steps.json`):
  nine weapons, nine elements and the Bulwark. A step is bought once and kept; it counts
  only while its Focus is sworn in the oath set (`TrackStances/MMOSkillTree/Mmo_Focus.json`:
  one oath from the start, a second after the trainer's Second Oath quest, at most one weapon).
- **Signatures**: one per Focus, opened by its Signature step. Fourteen are CommonLib procs
  (`Procs/MMOSkillTree/Mastery/`), five are ability mods (`MMOSkillTree/AbilityMods/Mastery/`, beside the
  Bulwark's Path of Guarding mod and Shadowstep Mastery's).
- **One price table**: four tier skeletons and the Eternal skeleton
  (`TrackPicks/MMOSkillTree/Mastery/`); Life Essence is 250 times the Mastery Points squared.
- **Craft masteries** for Mining, Woodcutting, Harvesting and Enchanting (`GeneratorRows/MMOSkillTree/Breadth/`
  and `Mmo_Breadth.json`), and Shadowstep Mastery on Daggers.
- **Eternal ranks**: a statless repeatable rank per Focus and craft, with three title achievements.
- **The Mastery respec** (`TrackPickRespecs/MMOSkillTree/Mmo_Mastery.json`).
- **The trainer**, his lessons board, standing, quests and achievements, and the Adept's Staff.
- **Owner screens** under `/zigadmin` (`Server/ZiggfreedCommon/OwnerForms/MMOSkillTree/`): Mastery
  Focuses, Signatures, Craft Masteries, Prices and Eternal Titles, each over CommonLib's own binding of the
  owner file it edits.

## Installation

Drop `MMOSkillMasteryPack-3.0.0.zip` (or this whole folder) into the same `mods/`
directory as the MMO Skill Tree plugin. Restart the server. Look for these
log lines:

```
[AssetPacks] Mastery asset layer applied (17 entries) - 15 masteries effective
[AssetPacks] Mastery generator layer applied (3 generators) - 28 masteries effective
[AssetPacks] Shared-schema achievement layer applied (N achievements) - N achievements effective
```
Drop the pack's zip into the same `mods/` directory as the MMO Skill Tree plugin and
restart the server. The log names it in `Loaded pack: Ziggfreed:MMOSkillMasteryPack`.

## Build (from source)

```powershell
.\build.ps1                  # build the zip, and install it if a Mods folder is known
.\build.ps1 -Install:$false  # build only, no copy
```

The script is self-contained and cross-platform (`pwsh ./build.ps1` works on macOS/Linux). It zips with the forward-slash plus directory entries Hytale needs; never use `Compress-Archive`. To auto-install on build, set `HYTALE_MODS_DIR` once to your Hytale `UserData/Mods` folder (or pass `-ModsDir <path>`); without it the script just builds the zip.

## Without this pack

The plugin still runs. Both wallets still come with MMO Skill Tree, Mastery Points
still wait in the achievement book every 15 levels of each skill for the Techniques a
trainer teaches, and a veteran's older Mastery buys go to his Legacy bank at their old
price (a buy banked stays banked if the pack comes later).

## Authoring your own pack on top

- Add a Focus with one row file in `GeneratorRows/MMOSkillTree/Focus/` naming a kind row
  as its `Parent`, or a craft with one row in `GeneratorRows/MMOSkillTree/Breadth/`; the
  generators write its steps and its Eternal rank.
- Ship a file with the same id as one of this pack's to replace it, or switch one off
  with `"Enabled": false`.
- Server owners retune everything on the owner screens, which write CommonLib's owner
  files in `mods/ziggfreedcommon/`.

## Sync rule

This pack is the source of truth for the Focuses, the oath set, the price table and the
trainer's content. A veteran's 1.x purchases carry through MMO Skill Tree's own mapping
table, never through this pack's files. The wallets and the Mastery Point ladder are MMO
Skill Tree's own: retune them with a same-named file in your own pack, never by copying
them into this one.
