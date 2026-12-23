# Tentacular EventTap — mapping (0.1.0-beta)

`mapping.json` (LHFX v1.1, 9 rules -> 9 effect tags) for **Tentacular** (`pc-Tentacular`, Steam appid 1220100).

First-pass original design: each rule fires one LHFX effect on one hook (`on`, plus optional `when` condition and `cooldown_ms`/`mutex`). Edit in the LH Mapper / LH Editor; verify offline with `python -m lhmodengine validate mapping.json` and `python -m lhmodengine dispatch mapping.json <Event> k=v --dry-run`.

## Rules

| # | event (`on`) | when | effect tag | effect name | bus | intensity | zone/fill | decay ms | cooldown ms | mutex |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | `SuckerGrabber.TriggerDown` | — | `TentacularGrab` | Sucker grab | UI_FEEDBACK | `0.30` | Torso/`front` | 130 | 120 | — |
| 2 | `SuckerGrabber.TriggerUp` | — | `TentacularRelease` | Sucker release | UI_FEEDBACK | `0.20` | Torso/`front` | 110 | 120 | — |
| 3 | `TentacleLogic.DropAll` | — | `TentacularDropAll` | Drop everything | UI_FEEDBACK | `0.25` | Torso/`front` | 150 | 250 | — |
| 4 | `TentacleLogic.BoneCollisionEvent` | — | `TentacularTentacleBump` | Tentacle bump | ENVIRONMENT | `0.35` | Torso/`front` | 150 | 120 | — |
| 5 | `SwitchButton.TellCollision` | — | `TentacularButton` | Button pressed | UI_FEEDBACK | `0.25` | Torso/`front` | 120 | 150 | — |
| 6 | `StepRotate.CoreHit` | — | `TentacularCoreHit` | Core / puzzle element hit | CRITICAL_IMPACT | `0.45` | Torso/`front` | 180 | 150 | — |
| 7 | `BossController.WeakPointHit` | — | `TentacularWeakPointHit` | Boss weak point hit | CRITICAL_IMPACT | `0.60` | Torso/`front` | 220 | 150 | — |
| 8 | `BossController.EMPBlast` | — | `TentacularEmpBlast` | EMP blast | ENVIRONMENT | `0.70` | Torso/`both` | 380 | 400 | — |
| 9 | `ConstructionTargetManager.MissionFailed` | — | `TentacularMissionFailed` | Mission failed | PLAYER_VITALS | `0.60` | Torso/`both` | 700 | 1000 | — |

## Effect tags (LHFX `metadata.id`, `.lhfxpack` override keys)

| effect tag | hooks | bus | tags |
|---|---|---|---|
| `TentacularGrab` | `SuckerGrabber.TriggerDown` | UI_FEEDBACK | item, grab |
| `TentacularRelease` | `SuckerGrabber.TriggerUp` | UI_FEEDBACK | item, grab |
| `TentacularDropAll` | `TentacleLogic.DropAll` | UI_FEEDBACK | item |
| `TentacularTentacleBump` | `TentacleLogic.BoneCollisionEvent` | ENVIRONMENT | impact |
| `TentacularButton` | `SwitchButton.TellCollision` | UI_FEEDBACK | interact |
| `TentacularCoreHit` | `StepRotate.CoreHit` | CRITICAL_IMPACT | impact, puzzle |
| `TentacularWeakPointHit` | `BossController.WeakPointHit` | CRITICAL_IMPACT | boss |
| `TentacularEmpBlast` | `BossController.EMPBlast` | ENVIRONMENT | impact, boss |
| `TentacularMissionFailed` | `ConstructionTargetManager.MissionFailed` | PLAYER_VITALS | fail |
