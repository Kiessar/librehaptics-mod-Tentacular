# Tentacular EventTap (clean-room LibreHaptics haptics)

Clean-room **0.1.0-beta** haptics mod for **Tentacular** (Steam appid 1220100, Unity IL2CPP).
Generated with EventForge from the game's own decompiled code (`dump.cs` -> extracted events -> hook
selection -> generated BepInEx plugin); 9 hooks, 9 LHFX rules,
9 effect tags, original first-pass mapping (no vendor code or assets).

Speaks the **LibreHaptics LH Native ABI** (64-byte `LH_EventPacket` over UDP 127.0.0.1:19800
+ Windows SHM ring; `SendSetActiveGame("pc-Tentacular")`); the release asset is the `LhNative` variant.
The LibreHaptics Player forwards the packets to the vest/haptics device.

## Install

- **LibreHaptics Player (MODS tab, catalogue):** install the release asset; it drops `TentacularEventTap.dll` into
  `BepInEx/plugins`.
- **Manual:** copy `TentacularEventTap.dll ` from the release zip into `<game>/BepInEx/plugins/`.
- **Requires** BepInEx 6.0.0-be.788 (IL2CPP, with `BepInEx/interop`) installed in the game folder (the zip carries only the plugin DLL).

Config: `BepInEx/config/dev.chris.eventforge.tentacular.cfg` (transport host/port/ActiveGame, capture). Runtime mapping override:
`<game>/BepInEx/config/EventForge/TentacularEventTap/mapping.json` (hot reload, no rebuild;
the same JSON is embedded in the DLL as `src/DefaultMapping.g.cs`).

## Effect tags (LHFX `metadata.id`, `.lhfxpack` override keys)

| effect tag | hooks (game events) | bus | intensity | fill/position | decay ms |
|---|---|---|---|---|---|
| `TentacularGrab` | `SuckerGrabber.TriggerDown` | UI_FEEDBACK | `0.30` | `front` | 130 |
| `TentacularRelease` | `SuckerGrabber.TriggerUp` | UI_FEEDBACK | `0.20` | `front` | 110 |
| `TentacularDropAll` | `TentacleLogic.DropAll` | UI_FEEDBACK | `0.25` | `front` | 150 |
| `TentacularTentacleBump` | `TentacleLogic.BoneCollisionEvent` | ENVIRONMENT | `0.35` | `front` | 150 |
| `TentacularButton` | `SwitchButton.TellCollision` | UI_FEEDBACK | `0.25` | `front` | 120 |
| `TentacularCoreHit` | `StepRotate.CoreHit` | CRITICAL_IMPACT | `0.45` | `front` | 180 |
| `TentacularWeakPointHit` | `BossController.WeakPointHit` | CRITICAL_IMPACT | `0.60` | `front` | 220 |
| `TentacularEmpBlast` | `BossController.EMPBlast` | ENVIRONMENT | `0.70` | `both` | 380 |
| `TentacularMissionFailed` | `ConstructionTargetManager.MissionFailed` | PLAYER_VITALS | `0.60` | `both` | 700 |

## Mapping

`mapping.json` is the source of truth; table in `docs/MAPPING.md`, tuning state and open items in
`docs/TUNING.md`. Check offline:

    python -m lhmodengine validate mapping.json
    python -m lhmodengine dispatch mapping.json <Event> k=v --dry-run

## Build

    export EVENTFORGE_GAME_DIR="<game install dir>"
    ./scripts/build_release.sh 0.1.0-beta        # builds src/ (LhNative) -> dist/TentacularEventTap-0.1.0-beta.zip

`src/` is the generated plugin project (Plugin.cs, Defs.g.cs, Patches.g.cs, Runtime/); the mapping is
embedded with `python -m eventforge gen ... --default-mapping mapping.json`.

## Status

`0.1.0-beta`: built and installed offline, **playtest pending** (first in-game run = capture + tune).
`dev/` holds the extracted event list (`events.json`) and the extraction report.
