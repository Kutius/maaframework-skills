---
name: core-project-interface
description: ProjectInterface (interface.json) — declaring project structure, tasks, controllers, options, and presets
---

# Project Interface (interface.json)

`interface.json` is the standardized project declaration that general UI tools use to load and run MaaFW projects.

## Structure

```jsonc
{
    "interface_version": 2,
    "name": "MyProject",
    "version": "1.0.0",
    "controller": [ ... ],
    "resource": [ ... ],
    "task": [ ... ],
    "option": { ... },
    "agent": { ... },
    "preset": [ ... ],
    "import": [ ... ]
}
```

## Top-Level Fields

| Field | Type | Description |
|-------|------|-------------|
| `interface_version` | number | Always `2` (required) |
| `name` | string | Unique project ID |
| `label` | string | Display name (supports `$` i18n) |
| `version` | string | Project version |
| `icon` | string | App icon path |
| `github` | string | GitHub repo URL (used for update checking) |
| `controller` | object[] | Controller presets |
| `resource` | object[] | Resource packages |
| `task` | object[] | Executable tasks |
| `option` | object | Configuration options |
| `agent` | object/object[] | Agent subprocess config |
| `preset` | object[] | Preset configurations |
| `import` | string[] | Paths to other PI files to merge |
| `languages` | object | i18n translation file paths |
| `group` | object[] | Task group declarations |
| `global_option` | string[] | Global option keys |
| `pretask` | object/object[] | Programs to run before Controller start (v2.7.0) |
| `setting` | object[] | Task-settings page UI sections (v2.8.0) |
| `telemetry` | object | Anonymous telemetry config, e.g. Sentry (v2.9.0) |

## Controller Config

```jsonc
{
    "name": "Android",
    "label": "$AndroidDevice",
    "type": "Adb",               // Adb | Win32 | MacOS | PlayCover | Gamepad | Linux
    "display_short_side": 720,    // Screenshot scaling
    "permission_required": false
}
```

Win32-specific: `class_regex`, `window_regex`, `mouse`, `keyboard`, `screencap`.
Linux-specific (`linux` object): `screencap`, `input`, `use_win32_vk_code`, `pipewire_source` (`Gamescope` | `Portal`, default `Gamescope`).
ADB: input/screencap auto-detected by MaaFramework.

## Resource Config

```jsonc
{
    "name": "Official",
    "label": "$OfficialServer",
    "path": ["./resource"],
    "hash": "1a2b3c4d",          // Optional: integrity check via MaaResourceGetHash (v2.6.0)
    "controller": ["Android"]    // Optional: restrict to specific controllers
}
```

Multiple paths load sequentially; later resources override earlier ones with the same node names. On `hash` mismatch the Client should warn (e.g. suggest re-download) but not block usage.

## Task Config

```jsonc
{
    "name": "DailyFarm",
    "label": "$DailyFarm",
    "entry": "FarmEntry",        // Pipeline entry node name
    "default_check": false,
    "resource": ["Official"],    // Optional: restrict to specific resources
    "controller": ["Android"],   // Optional: restrict to specific controllers
    "group": ["daily"],          // Optional: task groups
    "pipeline_override": {       // Optional: runtime overrides
        "SomeNode": { "enabled": true }
    },
    "option": ["BattleStage"]    // Optional: option keys
}
```

## Pretask (v2.7.0)

Programs the Client runs (in order, waiting for each) before creating/connecting the Controller. Non-zero exit aborts the launch. CWD is the interface.json directory.

```jsonc
"pretask": {
    "exec": "python",
    "args": ["./scripts/prepare.py", "--before-controller"],
    "name": "prepare",             // Optional unique id
    "label": "$Prepare",           // Optional UI name
    "option": ["LaunchConfig"],    // Optional: option keys
    "resource": ["Official"],      // Optional filter (v2.8.1)
    "controller": ["Android"]      // Optional filter (v2.8.1)
}
```

Can be a single object or an array; `import`-ed files' pretasks are appended after the main file's, in import order. If `option` is set, the Client serializes the current option values as a single-line compact JSON string appended as the last argument (`select`/`switch` → case name string, `checkbox` → string array, `input` → name→value object). `pretask.option` never participates in `pipeline_override` merging.

## Options System

Options let users configure tasks via UI. Types: `select`, `checkbox`, `input`, `switch`, `hotkey` (v2.8.0).

```jsonc
"option": {
    "BattleStage": {
        "type": "select",
        "label": "$SelectStage",
        "default_case": "3-9",
        "cases": [
            {
                "name": "3-9",
                "pipeline_override": {
                    "EnterStage": { "next": "MainChapter_3" }
                }
            }
        ]
    }
}
```

### Hotkey Options (v2.8.0)

`"type": "hotkey"` renders a key-capture control. Values are stored as human-readable strings (`"E"`, `"Ctrl+A"` — last segment is the primary key). In `pipeline_override` templates, placeholders resolve to **integer** virtual key codes mapped for the currently selected controller type:

| Placeholder | Meaning |
|-------------|---------|
| `{name}` / `{name}.primary` | Primary key |
| `{name}.modifier1` / `{name}.modifier2` | 1st/2nd modifier key |

Each placeholder yields a single int (fits `key`-as-int actions); it does not expand to a `list<int>` for combo `ClickKey`. Define via `hotkeys: [{ name, label, description, default }]` on the option.

### Option Merge Priority

`task.option` > `controller.option` > `resource.option` > `global_option`

Options can be scoped to specific controllers/resources via `controller`/`resource` arrays.

## Setting Sections (v2.8.0)

`setting` declares task-settings page sections for Clients (e.g. MXU) to render, reusing top-level `option` definitions:

```jsonc
"setting": [{
    "name": "task_global",
    "label": "$TaskGlobal",
    "icon": "setting/task_global.png",
    "option": ["AutoDodge", "FightCombo"],
    "default_expand": true
}]
```

## Telemetry (v2.9.0)

Optional anonymous telemetry to the resource author's own platform. Currently a `sentry` sub-object: `dsn` (required to enable), `tracing` (default `true`), `traces_sample_rate` (default `1.0`), `environment`. Upload remains gated by the user's opt-in switch in the Client.

Per-node upload is controlled by the `trace` field on `focus` message-template objects (v2.9.1): default `true` for `Node.PipelineNode.Failed`, `false` for other `Node.*` messages.

## Agent Config

```jsonc
"agent": {
    "child_exec": "python",
    "child_args": ["./agent/main.py"]
}
```

Multiple agents supported via array. The Client injects `PI_*` environment variables (v2.5.0+).

## Presets

Snapshots of predefined task states and option values:

```jsonc
"preset": [{
    "name": "DailyRoutine",
    "label": "$DailyRoutine",
    "task": [
        { "name": "CollectReward", "enabled": true },
        {
            "name": "Battle",
            "enabled": true,
            "option": { "BattleStage": "3-9" }
        }
    ]
}]
```

Option value types in presets: `select`/`switch` → case name string; `checkbox` → string array; `input` → `record<string, string>`; `hotkey` → `record<string, string>` of field name → hotkey string, e.g. `{ "FightCombo": "E" }`.

## Import Merge Rules

`import` files may contribute `task`, `option`, `preset` (v2.3.0), `group` (v2.4.0), `pretask` (v2.7.0), `global_option` and `setting` (v2.8.0). `task`/`preset`/`setting`/`pretask` append to the main file's arrays; `option` object-merges (later imports win on same keys); `global_option`/`group` append with dedup keeping the first occurrence.

## Internationalization

Strings starting with `$` are i18n keys. The Client resolves them from translation files specified in `languages`.

## Resource Override Behavior

When later-loaded resources define a node with the same name, top-level keys replace (not merge) the old definition. Arrays are replaced entirely.

<!--
Source references:
- docs/en_us/3.3-ProjectInterfaceV2.md
-->
