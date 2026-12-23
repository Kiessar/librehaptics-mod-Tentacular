# Tentacular EventTap — tuning state (0.1.0-beta)

## Status

- **Built and installed offline, not yet playtested.** No in-game capture exists yet, so every
  intensity/decay/cooldown number in `mapping.json` is a first-pass design value (own design, clean-room).
- First playtest run: start the LibreHaptics Player (LH Native, UDP 19800) and the game, play 2-3 min,
  then read `<game>/BepInEx/eventforge/*events.jsonl` / `BepInEx/LogOutput.log` to see which hooks fired.

## Target

- **Tentacular** Steam appid 1220100, `Tentacular.exe`, folder `Tentacular`, Unity IL2CPP,
  BepInEx 6.0.0-be.788, `TentacularEventTap.dll`.
- Plugin guid `dev.chris.eventforge.tentacular`, active game `pc-Tentacular`, variant `LhNative`.
- 9 hooks / 9 rules / 9 effect tags.

## Hooks (from `src/generation.json`)

| event id | category | score |
|---|---|---|
| `TentacleLogic.BoneCollisionEvent` | impact | 0.92 |
| `SwitchButton.TellCollision` | impact | 0.8 |
| `SuckerGrabber.TriggerDown` | impact | 0.68 |
| `SuckerGrabber.TriggerUp` | impact | 0.68 |
| `StepRotate.CoreHit` | damage | 0.66 |
| `ConstructionTargetManager.MissionFailed` | progression | 0.65 |
| `TentacleLogic.DropAll` | item | 0.65 |
| `BossController.EMPBlast` | impact | 0.61 |
| `BossController.WeakPointHit` | damage | 0.61 |

## Rebuild / re-tune

- Mapping only (no rebuild): edit `mapping.json` and copy it to
  `<game>/BepInEx/config/EventForge/TentacularEventTap/mapping.json` (hot reload).
- Ship a changed default mapping: embed it (`eventforge gen ... --default-mapping mapping.json` or update
  `src/DefaultMapping.g.cs` + `src/mapping.default.json`), then
  `EVENTFORGE_GAME_DIR=<game dir> ./scripts/build_release.sh <version>`.
- A hook that never fires while the game clearly does the action is a wrong hook, not a tuning problem:
  pick another candidate from `dev/events.json` and regenerate.

## Open items

- First playtest capture: hook fire counts per rule, parameter ranges (`eventforge analyze`), then tune.
- Intensity ladder confirmed by vest feel; add `mutex`/`cooldown_ms` if sibling hooks double-fire.
