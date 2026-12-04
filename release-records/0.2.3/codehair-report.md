## CodeHair: Pass

| | |
|---|---|
| Package | `E:\WorkSpace\Instincts-2026\release\Instincts - The BeastMaster 0.2.3.zip` |
| Files | 35 |
| Rules run | 39 |
| Blockers | 0 |
| Major | 0 |
| Minor | 8 |
| Info | 11 |
| Could not check | 1 |
| Pre-existing (not gating) | 0 |

### Minor (8)

- **CH-CLM-002** `-` — Expected version 0.2.3 but the package claims none  
  No fomod <Version> to compare; the check had nothing to read.
- **CH-PAP-004** `Mumirnik_Quest_Instincts_InjectCC:106` — Mumirnik_Quest_Instincts_InjectCC:106: `GetFormFromFile(..., "ccBGSSSE037-Curios.esl")` borrows a record from a plugin that is NOT in the active load order (x49; lines 106, 111, 112, 113, 114, 115, 116, 117, ...)  
  The plugin is not active in the profile this run was given, and nothing guards the call, so it returns None here and now with no error and the feature silently does not work. BUT this script is attached to no record in the plugins read: it may be dead code (for example a stale copy inside a BSA) or a library other scripts call, so check that it runs before believing it. Fix idea (not applied): copy the record into this plugin instead of fetching it at run time.
- **CH-PAP-004** `Mumirnik_Quest_Instincts_InjectCC:163` — Mumirnik_Quest_Instincts_InjectCC:163: `GetFormFromFile(..., "ccBGSSSE067-daedinv.esm")` borrows a record from a plugin that is NOT in the active load order (x4; lines 163, 168, 169, 170)  
  The plugin is not active in the profile this run was given, and nothing guards the call, so it returns None here and now with no error and the feature silently does not work. BUT this script is attached to no record in the plugins read: it may be dead code (for example a stale copy inside a BSA) or a library other scripts call, so check that it runs before believing it. Fix idea (not applied): copy the record into this plugin instead of fetching it at run time.
- **CH-PAP-004** `Mumirnik_Quest_Instincts_InjectCC:175` — Mumirnik_Quest_Instincts_InjectCC:175: `GetFormFromFile(..., "ccBGSSSE003-zombies.esl")` borrows a record from a plugin that is NOT in the active load order (x2; lines 175, 180)  
  The plugin is not active in the profile this run was given, and nothing guards the call, so it returns None here and now with no error and the feature silently does not work. BUT this script is attached to no record in the plugins read: it may be dead code (for example a stale copy inside a BSA) or a library other scripts call, so check that it runs before believing it. Fix idea (not applied): copy the record into this plugin instead of fetching it at run time.
- **CH-PAP-004** `Mumirnik_Quest_Instincts_InjectCC:185` — Mumirnik_Quest_Instincts_InjectCC:185: `GetFormFromFile(..., "cctwbsse001-puzzledungeon.esm")` borrows a record from a plugin that is NOT in the active load order (x4; lines 185, 190, 191, 192)  
  The plugin is not active in the profile this run was given, and nothing guards the call, so it returns None here and now with no error and the feature silently does not work. BUT this script is attached to no record in the plugins read: it may be dead code (for example a stale copy inside a BSA) or a library other scripts call, so check that it runs before believing it. Fix idea (not applied): copy the record into this plugin instead of fetching it at run time.
- **CH-PAP-004** `Mumirnik_Quest_Instincts_InjectCC:39` — Mumirnik_Quest_Instincts_InjectCC:39: `GetFormFromFile(..., "ccBGSSSE001-Fish.esm")` borrows a record from a plugin that is NOT in the active load order (x59; lines 39, 44, 45, 46, 47, 48, 49, 50, ...)  
  The plugin is not active in the profile this run was given, and nothing guards the call, so it returns None here and now with no error and the feature silently does not work. BUT this script is attached to no record in the plugins read: it may be dead code (for example a stale copy inside a BSA) or a library other scripts call, so check that it runs before believing it. Fix idea (not applied): copy the record into this plugin instead of fetching it at run time.
- **CH-PAP-005** `Scripts/Source/Mumirnik_Quest_UseFurniture.psc:49` — Mumirnik_Quest_UseFurniture:49: wait loop on `numberoftries, playerref` can time out, and the code carries on as if it succeeded  
  `while PlayerREF.GetSitState() != 3 && i < NumberOfTries` (line 49) waits on numberoftries, playerref with counter `i`. Nothing after the loop tests numberoftries, playerref or `i` before the next statement runs, so a timeout is indistinguishable from success -- the Campfire placement-lock shape, where a lost event leaves the flag set for the rest of the save.  This script has no OnLoad/OnInit handler, so nothing clears it on a reload either. Fix idea (not applied): after the loop, `if !flag ... return` (or reset the flag) so a timeout cannot look like a win.
- **CH-PKG-009** `-` — No license at the package root  
  Players install a folder with no instructions or terms.

### Info (11)

- **CH-PAP-010** `(log only)` — (log only): the engine logged `File "BBD_ArrowCrafting.esp" does not exist or is not currently loaded`, x1  
  Papyrus could not find that plugin when a script asked for a record in it. Every call that names it is guarded or none is in scope, so this is most likely log noise from an optional integration that probes for the mod. No script in this run's scope names it (the caller is in another mod, or in a script this run could not read).  Fix idea (not applied): install the plugin, or stop fetching its records at run time (copy them into your own plugin).
- **CH-PAP-010** `(log only)` — (log only): the engine logged `File "BBD_PortableAlchemy.esp" does not exist or is not currently loaded`, x1  
  Papyrus could not find that plugin when a script asked for a record in it. Every call that names it is guarded or none is in scope, so this is most likely log noise from an optional integration that probes for the mod. No script in this run's scope names it (the caller is in another mod, or in a script this run could not read).  Fix idea (not applied): install the plugin, or stop fetching its records at run time (copy them into your own plugin).
- **CH-PAP-010** `(log only)` — (log only): the engine logged `File "BBD_SkyrimFishing.esp" does not exist or is not currently loaded`, x1  
  Papyrus could not find that plugin when a script asked for a record in it. Every call that names it is guarded or none is in scope, so this is most likely log noise from an optional integration that probes for the mod. No script in this run's scope names it (the caller is in another mod, or in a script this run could not read).  Fix idea (not applied): install the plugin, or stop fetching its records at run time (copy them into your own plugin).
- **CH-PAP-010** `(log only)` — (log only): the engine logged `File "Campfire.esm" does not exist or is not currently loaded`, x1  
  Papyrus could not find that plugin when a script asked for a record in it. Every call that names it is guarded or none is in scope, so this is most likely log noise from an optional integration that probes for the mod. No script in this run's scope names it (the caller is in another mod, or in a script this run could not read).  Fix idea (not applied): install the plugin, or stop fetching its records at run time (copy them into your own plugin).
- **CH-PAP-010** `(log only)` — (log only): the engine logged `File "Hothtrooper44_ArmorCompilation.esp" does not exist or is not currently loaded`, x1  
  Papyrus could not find that plugin when a script asked for a record in it. Every call that names it is guarded or none is in scope, so this is most likely log noise from an optional integration that probes for the mod. No script in this run's scope names it (the caller is in another mod, or in a script this run could not read).  Fix idea (not applied): install the plugin, or stop fetching its records at run time (copy them into your own plugin).
- **CH-PAP-010** `(log only)` — (log only): the engine logged `File "Hunterborn - Leather Tanning.esp" does not exist or is not currently loaded`, x1  
  Papyrus could not find that plugin when a script asked for a record in it. Every call that names it is guarded or none is in scope, so this is most likely log noise from an optional integration that probes for the mod. No script in this run's scope names it (the caller is in another mod, or in a script this run could not read).  Fix idea (not applied): install the plugin, or stop fetching its records at run time (copy them into your own plugin).
- **CH-PAP-010** `(log only)` — (log only): the engine logged `File "Keytrace.esp" does not exist or is not currently loaded`, x4  
  Papyrus could not find that plugin when a script asked for a record in it. Every call that names it is guarded or none is in scope, so this is most likely log noise from an optional integration that probes for the mod. No script in this run's scope names it (the caller is in another mod, or in a script this run could not read).  Fix idea (not applied): install the plugin, or stop fetching its records at run time (copy them into your own plugin).
- **CH-PAP-010** `(log only)` — (log only): the engine logged `File "NB-FurHoods.esp" does not exist or is not currently loaded`, x1  
  Papyrus could not find that plugin when a script asked for a record in it. Every call that names it is guarded or none is in scope, so this is most likely log noise from an optional integration that probes for the mod. No script in this run's scope names it (the caller is in another mod, or in a script this run could not read).  Fix idea (not applied): install the plugin, or stop fetching its records at run time (copy them into your own plugin).
- **CH-PAP-010** `(log only)` — (log only): the engine logged `File "SkillsOfTheWild.esp" does not exist or is not currently loaded`, x2  
  Papyrus could not find that plugin when a script asked for a record in it. Every call that names it is guarded or none is in scope, so this is most likely log noise from an optional integration that probes for the mod. No script in this run's scope names it (the caller is in another mod, or in a script this run could not read).  Fix idea (not applied): install the plugin, or stop fetching its records at run time (copy them into your own plugin).
- **CH-PAP-010** `(log only)` — (log only): the engine logged `File "WoodsmansShack.esp" does not exist or is not currently loaded`, x1  
  Papyrus could not find that plugin when a script asked for a record in it. Every call that names it is guarded or none is in scope, so this is most likely log noise from an optional integration that probes for the mod. No script in this run's scope names it (the caller is in another mod, or in a script this run could not read).  Fix idea (not applied): install the plugin, or stop fetching its records at run time (copy them into your own plugin).
- **CH-PAP-010** `(log only)` — (log only): the engine logged `File "iNeed.esp" does not exist or is not currently loaded`, x1  
  Papyrus could not find that plugin when a script asked for a record in it. Every call that names it is guarded or none is in scope, so this is most likely log noise from an optional integration that probes for the mod. No script in this run's scope names it (the caller is in another mod, or in a script this run could not read).  Fix idea (not applied): install the plugin, or stop fetching its records at run time (copy them into your own plugin).

### Could not check (1)

- `CH-PAP-001` — the Papyrus review could not read everything: Instincts - The BeastMaster.esp: 2 VMAD record(s) only partly read (a struct property stopped the parser); their properties are NOT reported as unbound
