# Anime Fighter: Awakening — Milestone 1 Prototype

A fully original 3D anime-style action-fighting combat prototype, built in Godot 4.x,
targeting Android with desktop testing support. No copyrighted characters, names,
assets, or media are used anywhere in this project — all visuals are procedural
placeholder meshes (capsules, spheres, cylinders with tinted/emissive materials)
standing in for final character art and animations.

## How to open it

1. Install **Godot 4.3+** (Standard, not .NET — this project is pure GDScript).
2. Open Godot → *Import* → select the `project.godot` file in this folder.
3. Press **F5** (or the Play button) to run. The main scene is `Scenes/Main.tscn`.

## Desktop testing controls

| Action | Key |
|---|---|
| Move | WASD |
| Camera look | Mouse (captured on start; press **Esc** to release/recapture) |
| Jump | Space |
| Dash | Shift |
| Light Attack (combo) | Left Mouse Button |
| Heavy Attack | F |
| Guard (hold) | Right Mouse Button |
| Special — Azure Burst | Q |
| Ultimate — Azure Meteor | E |
| Lock-On toggle | Tab |

On an actual touchscreen device, `UI/TouchControls.tscn` automatically shows a
virtual joystick + combat buttons instead (see `DisplayServer.is_touchscreen_available()`
check in `TouchControls.gd`), and drives the **same** input actions, so
`PlayerController.gd` needs no platform branching.

## What's implemented (Milestone 1 scope)

- Original player character **Akira**: capsule/sphere placeholder body, dark-blue
  jacket material, glowing energy bracelet, blue/white energy theme.
- Original enemy type **Ravager**: dark armored placeholder body with a glowing red visor.
- Third-person `CharacterBody3D` movement: walk/run, strafe, air control, jump.
- Combat dash with cooldown, short i-frame window, and a particle trail.
- 4-hit light combo (`attack_1 → attack_2 → attack_3 → finisher`) driven by a real
  startup/active/recovery state machine (`CombatController.gd`) — not per-frame
  distance checks.
- Heavy attack: slower startup, higher damage, guard-breaking.
- Guard system with a depleting guard meter and a **Guard Break** stun state.
- Lock-on targeting (`LockOnSystem.gd`) with automatic retargeting when the
  locked enemy dies, and camera framing while locked (`CameraController.gd`).
- Energy meter + separate Ultimate meter (`EnergyComponent.gd`).
- Special ability **Azure Burst**: charge-up → pooled projectile → hit →
  explosion VFX → damage/knockback (35 dmg, 3s cooldown, 30 energy).
- Ultimate ability **Azure Meteor**: cinematic-timed burst (hookable to a full
  camera cutscene later); currently a timed high-damage window ready for
  animation/camera work in Milestone 2.
- Ravager AI (`EnemyAI.gd`): `IDLE → SEARCH → CHASE → ATTACK/DEFEND → HIT/STUN → DEAD`,
  with attack cooldowns, occasional retreats and guarding so it doesn't spam attacks.
- Shared `HealthComponent.gd` used by both player and enemies.
- Hit reactions with knockback scaled by attack strength, and a short global
  **hit-stop** (`DamageSystem.gd`) capped at 0.12s so it stays punchy without
  freezing the game.
- Reusable `Hitbox`/`Hurtbox` Area3D components on dedicated physics layers
  (see `[layer_names]` in `project.godot`) so any character can deal/receive damage.
- Death + auto-respawn for both the player and enemies (enemy respawn is for
  testing the combat loop continuously; wire this to real game rules later).
- Mobile-facing HUD (`UI/HUD.tscn` + `UIManager.gd`): HP/Energy/Ultimate bars,
  locked-enemy name + HP panel, floating damage numbers.
- 20m×20m arena (`Scenes/Main.tscn`) with stone floor, broken-pillar placeholders,
  invisible boundary walls, procedural sky + fog for a stylized atmosphere.
- Graphics quality scaffold (`GameManager.gd`: LOW/MEDIUM/HIGH → shadows,
  effects scale, resolution scale, FPS limit) ready for a settings menu.

## Architecture

```
res://
  Autoload/          GameManager.gd, AudioManager.gd, DamageSystem.gd (singletons)
  Characters/         PlayerController.gd, Player.tscn
  Enemies/            EnemyAI.gd, Enemy.tscn
  Effects/            AzureBurstProjectile.*, ImpactExplosion.*
  Scenes/             Main.tscn (arena)
  Scripts/            Reusable components: HealthComponent, EnergyComponent,
                       CombatController, AbilitySystem, LockOnSystem,
                       CameraController, Hitbox, Hurtbox, UIManager,
                       MainSceneController
  UI/                 HUD.tscn/.gd, TouchControls.tscn/.gd, DamageNumber.tscn/.gd
```

Every gameplay system is a small reusable node/component wired together with
`@export`/`setup()` calls and Godot signals — nothing is hardcoded into one
giant script, per the project's architecture requirements.

## Known placeholders (intentional, not bugs)

- **All visuals** are primitive meshes with tinted/emissive `StandardMaterial3D`s.
  There is no cel-shading toon shader wired up yet — swap in a `SpatialMaterial`
  with a ramp-shaded custom shader (or Godot's built-in toon shading via a
  custom `ShaderMaterial`) once real character models exist.
- **No animations** — the state machines (combat, AI) are fully functional and
  emit the right signals/states (`attack_started`, `state_changed`, etc.) so an
  `AnimationTree`/`AnimationPlayer` can be plugged in per state without touching
  gameplay logic.
- **No audio assets** — `AudioManager.gd` is a working pooled SFX/music system;
  it just has an empty `sfx_library`/`music_library` dictionary. Populate it with
  your own or properly licensed audio, e.g. `AudioManager.sfx_library["attack"] = preload(...)`.
- **Azure Meteor** currently plays a timed window rather than a full scripted
  camera cutscene — the hook points (`ultimate_started`/`ultimate_finished`
  signals) are there for Milestone 2 to add camera cuts and a multi-hit sequence.
- **Android export presets** aren't included (`export_presets.cfg` is
  machine/keystore-specific) — in the Godot editor use *Project → Export* and
  add an Android preset once you have the Android SDK/build template configured.

## Suggested next steps (per the original design doc)

1. Swap placeholder meshes for real rigged character models + an `AnimationTree`
   driven by the existing `CombatController`/`EnemyAI` state signals.
2. Wire a toon/cel-shading shader onto the character materials.
3. Build the Story Mode chapter 1 ("Awakening") scene flow, dialogue UI, and
   mission transitions on top of `GameManager.gd`.
4. Add XP/Level/Skill Tree data resources and a progression UI.
5. Add `SaveManager.gd` (local `user://` JSON/Resource save) for progress,
   stats, and settings.
6. Configure Android export presets and profile on a mid-range test device,
   tuning the LOW/MEDIUM/HIGH presets in `GameManager.gd`.
