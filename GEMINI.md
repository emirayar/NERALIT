# Project NERALIT — Antigravity Engineering Rules

## Engine & Stack
- Unity 6 (`6000.7.1f1`, URP `17.7`, New Input System `6.7`, `com.unity.pipeline` `1.2`).
- Project root: `C:\Users\emira\NERALIT`.
- Single production scene: `Assets/_Project/Scenes/Main_Arctic.unity`.
- All project code and assets live under `Assets/_Project/`.

## Toolchain & CLI Discipline
- Drive the running Unity Editor via **Unity CLI** (`unity command ... --project-path C:\Users\emira\NERALIT --caller plugin --skill unity-cli`), NOT by hand-editing `.unity` or `.prefab` YAML while the Editor is open.
- Put any temporary bulk-construction C# or Blender scripts **outside** `Assets/` (e.g., `AgentScripts/`) and run C# builders via `unity command script run` so `Assets/Editor/` never accumulates throwaway scripts.
- Export low-poly meshes via Blender 5.3.1 CLI (`C:\Program Files (x86)\Steam\steamapps\common\Blender\blender.exe --background --python ...`) directly into `Assets/_Project/Art/Models/`.

## Hard Anti-Burnout Rules
1. NEVER create backup `.unity` scenes (use Git branches/commits).
2. NEVER generate one-off scene-builder scripts inside `Assets/Editor/`. Prefer Prefabs, ScriptableObjects, and external `AgentScripts/`.
3. Respect the Greybox Gate (`F2-17`): do NOT build ecology, decorative shaders, or high-detail art until the `[VS]` core loop is playable end-to-end.
4. Respect Scope Tags: `[VS]` (Pure Core Gameplay Loop) > `[ALPHA]` (Command Room, Radio, Anomalies, Puzzles, Ship Driving) > `[FULL]` (Davit Crane Mini-Sub + Rotary Cutter Arm, Full Story). Do NOT build Radio, Anomalies, or Puzzles during `[VS]`.
5. Keep `Update()` allocation-free; avoid `FindObjectOfType` / `FindFirstObjectByType` in runtime hot paths.

## Locked World & Architecture Decisions
- Ship scale is intentionally **OVERSIZED** (64m long, 16m wide, towering superstructure — larger than a real research ship) for eerie isolation and future customization space; keep unused decks/corridors locked and dark during `[VS]`.
- Separate rooms: **Wet Lab** (washing + purity calibration/spectrometer) is strictly separate from **Command Room** (sonar, radio, oscilloscope — one deck below bridge).
- Late-game `[FULL]` mini-sub deploys from an exterior heavy **Davit Crane** on the aft deck (NO moonpool hangar) and mines directly using an extendable cable/arm with a spinning rotary cutter head.
- Lab machines require short active analog gameplay (valves/dials) BEFORE triggering the real-time analysis countdown timer. Timer durations live in ScriptableObjects (supporting long 5–10 min cycles in the full game and shorter presets for `[VS]` playtesting).
- **Separate Systems:** `PowerGrid` (single fuel reserve routed via breakers across Heating, Lab/Lighting Electricity, and `[ALPHA]` Propulsion) and `Survival` (personal food/rations, O2, warmth) are decoupled from physical `Maintenance` (rust, paint, hull welding).

## Architecture Standards
- Interactables implement `IInteractable` (`PromptText`, `CanInteract`, `Interact(PlayerInteractor)`).
- Decouple cross-system signals via ScriptableObject Event Channels under `Assets/_Project/Core/Events/`.
- All tunable data (minerals, upgrades, calibration targets) lives in ScriptableObjects under `Assets/_Project/Data/`.
- Use explicit finite state machines for lab machines (`Idle → SampleLoaded → Calibrating → Processing → Complete → Faulted`), generator, and diving transition states.

## Engineering Ownership Protocol
- After every significant system change, briefly explain in Turkish (3 bullet points):
  1. Why this pattern/architecture was chosen,
  2. How data flows through it,
  3. Any edge case or performance detail to know for interviews.

## Art Direction Guardrail
- Visual style: Retro + Low-Poly leaning (Dredge / The Long Dark silhouettes + Voices of the Void analog consoles).
- Zero human character models or facial animations.
- Color anchor: pale-pink glassy Neralit (`#F4A7C3`) against cold slate-blue Arctic (`#223344`) and warm tungsten amber (`#F0A84B`).
