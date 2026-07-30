# CODE_MAP.md

## Skills Matrix

### User Skills (`skills/user/`) — Player-Facing, Guided

| Skill | Purpose | Anti-Divergence Mechanism | Output |
|-------|---------|--------------------------|--------|
| **bootstrap-game-project** | Master orchestrator — runs all 7 user design skills in one guided session with Project Charter confirmation | Sequential interview flow with mandatory confirmation gate before cascade-compile | All user specs (game_genre through visual_style) |
| **define-game-loop** | Define core gameplay loop (Start -> Repeat -> End) | Forces user to answer ONLY 3 questions. No story, no art, no scope creep. | `{TARGET_FOLDER}/docs/game_loop.md` |
| **define-game-rules** | Set game rules as event chains | "When X, if Y, then Z" fill-in-the-blank format. Auto-translates to event rules table. | `{TARGET_FOLDER}/docs/raw_rules.md` |
| **define-game-systems** | Select game systems from curated menu | Yes/No questions + priority (P0/P1/P2). Max 3 P0s for MVP. | `{TARGET_FOLDER}/docs/system_roster.md` |
| **define-localization-key** | Extract text into language-independent localization keys | Enforces `module.context.identifier` naming convention. No raw text in keys. | `{TARGET_FOLDER}/docs/localization_keys.md` |
| **define-player-controls** | Extract player actions from game specs, confirm with user, map to input devices | `game_loop.md` + `raw_rules.md` | `{TARGET_FOLDER}/docs/input_mapping.md` |
| **define-rendering-target** | Two-stage guided interview: select platform, then game engine | Platform + engine selection | `{TARGET_FOLDER}/docs/rendering_target.md` |
| **define-visual-style** | Define art direction, color palette, typography, and visual references | Art direction brief | `{TARGET_FOLDER}/docs/visual_style.md` |

### Core Skills (`skills/core/`) — Engineering, Technical

| Skill | Purpose | Input Source | Output File |
|-------|---------|-------------|-------------|
| **cascade-compile** | Orchestrator — auto-regenerates all downstream core specs when user specs change | All user specs (game_loop, raw_rules, system_roster, etc.) | Affected core specs (events_spec, ecs_spec, renderer_spec, etc.) |
| **create-event-bus** | Translate rules -> type-safe event bus spec (atomize, type, map) | `{TARGET_FOLDER}/docs/raw_rules.md` | `{TARGET_FOLDER}/docs/events_spec.md` |
| **create-state-machine** | State machine for complex systems | `{TARGET_FOLDER}/docs/events_spec.md` + subsystem description | `{TARGET_FOLDER}/docs/state_machine_spec.md` |
| **create-behavior-tree** | Behavior Tree for NPC/AI decision-making | `{TARGET_FOLDER}/docs/raw_rules.md` + `events_spec.md` + AI behavior description | `{TARGET_FOLDER}/docs/behavior_tree_spec.md` |
| **design-ecs-architecture** | ECS for massive-scale games (1,000+ entities) | `{TARGET_FOLDER}/docs/system_roster.md` + `events_spec.md` | `{TARGET_FOLDER}/docs/ecs_spec.md` |
| **design-rendering-architecture** | Renderer architecture from target + visual style | `{TARGET_FOLDER}/docs/rendering_target.md` + `{TARGET_FOLDER}/docs/visual_style.md` | `{TARGET_FOLDER}/docs/renderer_spec.md` |
| **verify-spec-alignment** | Cross-layer consistency checker — detects spec drift | All user and core spec files in `{TARGET_FOLDER}/docs/` | Warnings (no file output) |
| **simulate-economy-monte-carlo** | Run 10k simulations to detect economy imbalance (inflation, bankruptcy) | Economy balance data | `{TARGET_FOLDER}/docs/economy_simulation.md` |
| **flatten-dialogue-tree** | Flatten branching dialogue, validate for dead ends and unreachable nodes | Raw branching dialogue | `{TARGET_FOLDER}/docs/flattened_dialogue.md` |
| **plan-save-migration** | Generate migration logic for save schema version changes | Old Schema + New Schema | `{TARGET_FOLDER}/docs/save_migration.md` |
| **optimize-memory-alignment** | Optimize struct/component layout for CPU cache alignment | Raw struct/ECS definitions | `{TARGET_FOLDER}/docs/memory_layout.md` |
| **audit-asset-budget** | Audit assets against platform memory budgets (textures, meshes, audio) | Project asset directory | `{TARGET_FOLDER}/docs/asset_budget.md` |
| **configure-asset-bundling** | Define asset streaming strategy (AOT vs DLC/Addressables) | Asset inventory + budget | `{TARGET_FOLDER}/docs/bundle_strategy.md` |
| **apply-input-bindings** | Map abstract actions to cross-platform inputs (KBM, Xbox, PS, Touch) — engineering extension of define-player-controls | `input_mapping.md` (from define-player-controls) | `{TARGET_FOLDER}/docs/input_mapping.md` |
| **simulate-network-latency** | Stress-test netcode with packet loss, jitter, high ping conditions | Netcode spec | `{TARGET_FOLDER}/docs/network_test.md` |
| **analyze-performance-profile** | Parse profiler traces to pinpoint CPU/GPU/GC bottlenecks | Profiler data | `{TARGET_FOLDER}/docs/profiler_analysis.md` |
### Builder Skills (`skills/builder/`) — Code Generation from Specs

| Skill | Purpose | Input Spec | Output |
|-------|---------|-----------|--------|
| **execute-build-pipeline** | Pipeline orchestrator — invokes all builder skills in 6-phase dependency order with validation gates | All core specs | Language-appropriate game code |
| **implement-event-bus** | Type-safe event bus / pub-sub system | `events_spec.md` | Event structs, subscriber interface, EventBus class |
| **implement-ecs-systems** | ECS architecture (components, systems, world) | `ecs_spec.md` | Component structs, stateless systems, World |
| **implement-state-machine** | State machine engine with guarded transitions | `state_machine_spec.md` | State enums, transitions, FSM engine |
| **implement-behavior-tree** | Behavior tree engine for NPC/AI decision-making | `behavior_tree_spec.md` | BT nodes, execution engine, AI factories |
| **implement-input-handler** | Cross-platform input abstraction layer | `input_mapping.md` | ActionID enum, binding tables, analog config |
| **implement-asset-loader** | Asset loading/streaming with reference counting | `bundle_strategy.md` | Asset types, bundles, loader, progress callbacks |
| **implement-localization** | i18n system with typed keys and fallback | `game_loop.md`, `state_machine_spec.md` | Key constants, translation map, lookup function |
| **implement-game-loop** | Entry point, bootstrap, main game loop | `game_loop.md` + all specs | Main entry, bootstrap, game loop |
| **implement-save-system** | Save/load with schema versioning and migration | `state_machine_spec.md`, `ecs_spec.md` | Save data, migration logic, error types |
| **implement-renderer** | Renderer code (Phaser 3 / Three.js) | `renderer_spec.md` + `rendering_target.md` | src/renderer/ (components, systems, engine setup) |

## Spec Dependency Graph

```
game_genre.md        (root — no dependencies, manual/external)
game_loop.md         (root — no dependencies)
       │
       ├-> raw_rules.md          (depends on: 001)
       │     │
       │     ├-> events_spec.md   (depends on: 002)
       │     │     │
       │     │     ├-> state_machine_spec.md   (depends on: 101)
       │     │     └-> behavior_tree_spec.md   (depends on: 002, 101)
       │     │
       │     └-> ecs_spec.md       (depends on: 003, 101)
        │
 └-> system_roster.md       (depends on: 001)
           │
           └── (shared with 104 above)

localization_keys.md   (depends on: 002, 102) — parallel path (re-verified by cascade)
economy_simulation.md  (depends on: 002, 003) — parallel path
flattened_dialogue.md  (depends on: 002, 004) — parallel path
save_migration.md      (depends on: 003) — version-gated
memory_layout.md       (depends on: 104) — ECS implementation
asset_budget.md        (depends on: 003, 104) — content freeze
bundle_strategy.md     (depends on: 109) — build pipeline
input_mapping.md       (depends on: 001, 002) — input design
network_test.md        (depends on: 003, 101) — multiplayer QA
profiler_analysis.md   (depends on: runtime data) — optimization
rendering_target.md    (independent — triggers cascade to 109, 110, 111) — platform/engine
visual_style.md        (independent — triggers cascade to 109, 110, 111) — art direction
renderer_spec.md       (depends on: 006, 007) — renderer architecture
```

## File Map

| Spec File | Produced By | Input Dependency | Downstream Consumer |
|---|---|---|---|
| `{TARGET_FOLDER}/docs/game_genre.md` | External/Manual | None | 001 |
| `{TARGET_FOLDER}/docs/game_loop.md` | `user/define-game-loop` | None | 002, 003 |
| `{TARGET_FOLDER}/docs/raw_rules.md` | `user/define-game-rules` | game_loop.md | 101, 004, 105, 106, verify-spec-alignment |
| `{TARGET_FOLDER}/docs/system_roster.md` | `user/define-game-systems` | game_loop.md | 104, 105, 109, verify-spec-alignment |
| `{TARGET_FOLDER}/docs/localization_keys.md` | `user/define-localization-key` | raw_rules.md + state_machine_spec.md | Translation pipeline |
| `{TARGET_FOLDER}/docs/input_mapping.md` | `user/define-player-controls` (design) -> `core/apply-input-bindings` (engineering) | game_loop.md + raw_rules.md | Player action -> input device mapping |
| `{TARGET_FOLDER}/docs/rendering_target.md` | `user/define-rendering-target` | Platform + engine selection | 113, asset bundling |
| `{TARGET_FOLDER}/docs/visual_style.md` | `user/define-visual-style` | Art direction brief | 113, asset budget, build pipeline |
| `{TARGET_FOLDER}/docs/events_spec.md` | `core/create-event-bus` | raw_rules.md | 102, 103, 104, verify-spec-alignment |
| `{TARGET_FOLDER}/docs/state_machine_spec.md` | `core/create-state-machine` | events_spec.md | 004, 106, Code generation |
| `{TARGET_FOLDER}/docs/behavior_tree_spec.md` | `core/create-behavior-tree` | raw_rules.md + events_spec.md | Code generation |
| `{TARGET_FOLDER}/docs/ecs_spec.md` | `core/design-ecs-architecture` | system_roster.md + events_spec.md | 108, Code generation |
| `{TARGET_FOLDER}/docs/economy_simulation.md` | `core/simulate-economy-monte-carlo` | raw_rules.md + system_roster.md | Balance implementation |
| `{TARGET_FOLDER}/docs/flattened_dialogue.md` | `core/flatten-dialogue-tree` | raw_rules.md + localization_keys.md | Dialogue engine impl |
| `{TARGET_FOLDER}/docs/save_migration.md` | `core/plan-save-migration` | Schema versions | Save system impl, QA |
| `{TARGET_FOLDER}/docs/memory_layout.md` | `core/optimize-memory-alignment` | ecs_spec.md | Native code impl |
| `{TARGET_FOLDER}/docs/asset_budget.md` | `core/audit-asset-budget` | Project asset directory | Art team, build pipeline |
| `{TARGET_FOLDER}/docs/bundle_strategy.md` | `core/configure-asset-bundling` | asset_budget.md | Build pipeline, CDN |
| `{TARGET_FOLDER}/docs/network_test.md` | `core/simulate-network-latency` | Netcode spec | QA testing, netcode tuning |
| `{TARGET_FOLDER}/docs/profiler_analysis.md` | `core/analyze-performance-profile` | Profiler runtime data | Engineering, QA regression |
| `{TARGET_FOLDER}/docs/renderer_spec.md` | `core/design-rendering-architecture` | rendering_target.md + visual_style.md | Renderer code generation |

