# Game Dev Skills

AI-powered skills for game development workflows — designed for **non-programmers** at the top layer, **engineers** at the bottom.

## Skills

### User Skills (Recommended for Non-Programmers)

| Skill | Description | Input | Output |
|-------|-------------|-------|--------|
| **bootstrap-game-project** | Master orchestrator — runs 7 user design skills in one guided session with Project Charter confirmation gate. Sequential interview flow ending in auto-cascade. | Blank project | All user specs (game_genre through visual_style) |
| **define-game-loop** | Define the core gameplay loop — what the player DOES. No story, no art. Just the cycle. | None (first step) | `docs/game_loop.md` |
| **define-game-rules** | Set game rules and event chains. "When X, if Y, then Z" — fills in the blanks, outputs event rules. | `game_loop.md` | `docs/raw_rules.md` |
| **define-game-systems** | Pick game systems from a menu (save, audio, shop, etc.). Yes/No questions, priority-ranked (P0/P1/P2). | `game_loop.md` | `docs/system_roster.md` |
| **define-localization-key** | Extract dialogue/UI text into structured localization keys. Prevents hard-coded strings. | Raw dialogue + UI text | `docs/localization_keys.md` |
| **define-player-controls** | Extract player actions from game specs, confirm with user, map to input devices (KBM, controller). | `game_loop.md` + `raw_rules.md` | `docs/input_mapping.md` |
| **define-rendering-target** | Two-stage guided interview: select platform (Web/PC/Mobile/Console), then select game engine (Phaser 3/Three.js/Unity/Godot). | None (independent, runs early) | `docs/rendering_target.md` |
| **define-visual-style** | Convert abstract visual descriptors into concrete spec data (dimension, perspective, rendering, palette). | None (independent) | `docs/visual_style.md` |
| **define-screen-flow** | Guided interview to map all screens and transitions as a directed graph — navigation hierarchy only, no gameplay mechanics. | None (early stage) | `docs/screen_flow.md` |

### Core Skills (Engineering)

| Skill | Description | Input | Output |
|-------|-------------|-------|--------|
| **cascade-compile** | Orchestrator — auto-regenerates all downstream core specs when any user spec changes. | All user specs (game_loop, raw_rules, system_roster, etc.) | Affected core specs (events_spec, ecs_spec, renderer_spec, etc.) |
| **design-rendering-architecture** | Generate renderer architecture spec from rendering target + visual style. | `rendering_target.md` + `visual_style.md` | `docs/renderer_spec.md` |
| **design-screen-architecture** | Generate screen/scene management architecture from screen flow definition and rendering target. Maps engine APIs, lifecycle hooks, persistent layers, asset loading policies. | `screen_flow.md` + `rendering_target.md` | `docs/screen_architecture_spec.md` |
| **create-event-bus** | Translate game rules into type-safe event bus spec — atomize triggers, define payloads, map subscribers. | `docs/raw_rules.md` | `docs/events_spec.md` |
| **create-state-machine** | State machine spec design for complex systems — NPC behavior, quest flows, UI states. | `events_spec.md` + subsystem description | `docs/state_machine_spec.md` |
| **create-behavior-tree** | Behavior Tree spec generation for NPC/AI decision-making. | `raw_rules.md` + `events_spec.md` + AI description | `docs/behavior_tree_spec.md` |
| **design-ecs-architecture** | ECS architecture for high-scale games (1,000+ concurrent entities). | `system_roster.md` + `events_spec.md` | `docs/ecs_spec.md` |
| **verify-spec-alignment** | Cross-layer consistency checker — detects when upstream rules changed but downstream specs didn't update. | All user and core spec files in `docs/` | Warnings (no file output) |
| **simulate-economy-monte-carlo** | Run 10k simulations on economy balance data to detect hyperinflation or player bankruptcy. | Economy balance JSON | `docs/economy_simulation.md` |
| **flatten-dialogue-tree** | Flatten complex branching dialogue trees, validate for dead ends and unreachable nodes. | Raw branching dialogue | `docs/flattened_dialogue.md` |
| **plan-save-migration** | Generate migration logic for save file schemas when updating game versions. | Old Schema + New Schema | `docs/save_migration.md` |
| **optimize-memory-alignment** | Rearrange struct/component data fields for CPU cache alignment optimization. | Raw struct/ECS definitions | `docs/memory_layout.md` |
| **audit-asset-budget** | Scan assets to audit textures, meshes, audio against target platform memory budgets. | Project asset directory | `docs/asset_budget.md` |
| **configure-asset-bundling** | Define asset streaming strategies (AOT vs DLC/Addressables) to optimize package size. | Asset inventory + budget | `docs/bundle_strategy.md` |
| **apply-input-bindings** | Map abstract actions to cross-platform inputs (KBM, Xbox, PS, Touch) — engineering extension of define-player-controls. | `input_mapping.md` (from define-player-controls) | `docs/input_mapping.md` (cross-platform matrix) |
| **simulate-network-latency** | Inject packet loss/jitter/high ping to stress-test netcode rollback and prediction. | Netcode spec | `docs/network_test.md` |
| **analyze-performance-profile** | Parse profiler traces (CPU/GPU frame time, GC spikes) to pinpoint bottlenecks. | Profiler logs/data | `docs/profiler_analysis.md` |

### Builder Skills (Code Generation)

| Skill | Description | Input | Output |
|-------|-------------|-------|--------|
| **execute-build-pipeline** | Orchestrate full build pipeline — delegates to `pipeline-orchestrator` for 8-phase execution then `phase-validator` for QA gates. | All core specs (events_spec, ecs_spec, renderer_spec, etc.) | Language-appropriate game code |
| **pipeline-orchestrator** | Execute 8-phase build pipeline delegating builder skills in dependency order; validates each phase output before proceeding. Resume check on restart. | `.game-dev-config.json` + all core specs | Phase-by-phase build artifacts |
| **phase-validator** | Final validation gates: Phase 6 build verification (detect system, run build, auto-fix max 2 retries) and Phase 7 QA smoke tests. | Built project binaries + test suite | Build/QA verdict (SUCCESS/PARTIAL/FAILURE) |
| **implement-renderer** | Generate renderer code (ECS components, renderer system, asset wiring) from renderer spec. Supports Phaser 3 (2D Web) and Three.js (3D Web). | `renderer_spec.md` + `rendering_target.md` | `src/renderer/` (components, systems, engine setup, asset wiring) |
| **implement-event-bus** | Generate type-safe event bus / pub-sub system from event spec. | `events_spec.md` | Event structs, subscriber interface, EventBus class |
| **implement-ecs-systems** | Generate ECS architecture — components, systems, world management. | `ecs_spec.md` | ECS component structs, stateless systems, World class |
| **implement-state-machine** | Generate state machine engine with guarded transitions and hooks. | `state_machine_spec.md` | State enums, transitions, FSM engine |
| **implement-behavior-tree** | Generate behavior tree engine for NPC/AI decision-making. | `behavior_tree_spec.md` | BT nodes, execution engine, AI factories |
| **implement-input-handler** | Generate cross-platform input abstraction layer. | `input_mapping.md` | ActionID enum, binding tables, analog config |
| **implement-asset-loader** | Generate asset loading/streaming system with reference counting. | `bundle_strategy.md` | Asset types, bundles, loader, progress callbacks |
| **implement-localization** | Generate i18n system with typed keys and fallback. | `game_loop.md`, `state_machine_spec.md` | Key constants, translation map, lookup function |
| **implement-game-loop** | Generate entry point, bootstrap, and main game loop. | `game_loop.md` + all specs | Main entry, bootstrap, game loop |
| **implement-save-system** | Generate save/load system with schema versioning and migration. | `state_machine_spec.md`, `ecs_spec.md` | Save data structures, migration logic, error types |
| **implement-qa-automation** | Generate and execute smoke tests for core subsystems after build. Auto-fixes failures (max 2 retries). | `events_spec.md`, `ecs_spec.md`, `state_machine_spec.md`, `input_mapping.md` | Test suite, runtime verification results |
| **implement-integration-tests** | Generate cross-system integration test skeletons verifying subsystem interactions (event bus ↔ state machine, ECS lifecycle chains, input → action → ECS). | `.game-dev-config.json`, all specs, actual source files | `{TARGET_FOLDER}/src/__tests__/integration/*.test.ts` |
| **implement-screen-manager** | Generate screen management infrastructure from screen architecture spec — scene manager class, base screen template, transition logic matching engine API. | `screen_architecture_spec.md` + `rendering_target.md` | `src/screens/screens.ts`, `BaseScreen` class, transition handlers |
| **implement-scenes** | Generate individual screen skeleton classes extending BaseScreen with lifecycle hooks, asset manifests, event wiring, screen-specific behavior stubs. | `screen_architecture_spec.md` + `rendering_target.md` + `events_spec.md` + `visual_style.md` | `src/screens/scenes/{ScreenName}Screen.ts` per screen |
| **implement-content-data** | Generate per-domain content data files: entity archetype definitions, factory functions, and default value tables from game design specs. | `raw_rules.md`, `ecs_spec.md`, `game_loop.md`, other relevant specs | `src/content/{domain}.ts` per content domain (enemies, weapons, items, etc.) |

## Usage Flow

```
Non-Programmer Layer (user/) — Design Phase
   Raw idea
     ├-> define-rendering-target     -> rendering_target.md (platform + engine)
     ├-> define-game-loop            -> game_loop.md    (what do players DO?)
     ├-> define-game-rules           -> raw_rules.md    (what happens when?)
     ├-> define-game-systems         -> system_roster.md (which systems needed?)
     ├-> define-player-controls      -> input_mapping.md (player action -> input device mapping)
     ├-> define-localization-key     -> localization_keys.md (text extraction)
     ├-> define-visual-style         -> visual_style.md (visual style + art direction)
     └-> define-screen-flow          -> screen_flow.md  (screen navigation graph)
          ↓
      User specs locked
          ↓
      cascade-compile         (auto-regenerate all downstream core specs)
          ↓
Developer Layer (core/) — Architecture Phase
      ├-> create-event-bus        -> events_spec.md   (rules -> event bus spec)
      ├-> create-state-machine    -> state_machine_spec.md  (for complex subsystems)
      ├-> create-behavior-tree    -> behavior_tree_spec.md  (for NPC AI)
      ├-> design-ecs-architecture -> ecs_spec.md        (for 1,000+ entities)
      ├-> design-rendering-arch.  -> renderer_spec.md   (platform + visual style -> renderer)
      └-> design-screen-arch.     -> screen_architecture_spec.md (screen flow + engine → scene management)
           ↓
        verify-spec-alignment   (check: user changes reflected in core specs)
           ↓
Developer Layer (core/) — Engineering Phase (as needed)
      ├-> simulate-economy-monte-carlo    -> economy_simulation.md    (balance validation)
       ├-> flatten-dialogue-tree -> flattened_dialogue.md   (dialogue validation)
       ├-> plan-save-migration     -> save_migration.md        (schema migration)
       ├-> optimize-memory-alignment -> memory_layout.md        (ECS optimization)
       ├-> audit-asset-budget   -> asset_budget.md          (memory audit)
       ├-> configure-asset-bundling    -> bundle_strategy.md       (asset streaming)
       ├-> apply-input-bindings         -> input_mapping.md         (cross-platform input)
       ├-> simulate-network-latency -> network_test.md       (netcode testing)
       └-> analyze-performance-profile -> profiler_analysis.md  (perf bottlenecks)
          ↓
       Implementation & Optimization
            ↓
        Builder Layer (builder/) — Code Generation Phase
      ┌-> execute-build-pipeline ──────────────────-> Game code (language-appropriate)
      │   ├-> Phase 1: implement-event-bus          (foundations)
      │   ├-> Phase 2: implement-ecs-systems         (parallel with FSM)
      │   │         implement-state-machine
      │   ├-> Phase 2.5: implement-renderer          (renderer system)
      │   ├-> Phase 3: implement-behavior-tree        (logic & interaction)
      │   │         -> implement-input-handler
      │   ├-> Phase 4: implement-asset-loader         (optional, parallel)
      │   │         implement-localization
      │   └-> Phase 5: implement-game-loop            (entry point)
      └-> (individual builder skills can also run standalone)
```

## Spec Files

| File | Produced By | Purpose |
|------|-------------|---------|
| `docs/game_genre.md` | External/Manual | Game genre definition |
| `docs/game_loop.md` | `user/define-game-loop` | Core gameplay cycle definition |
| `docs/raw_rules.md` | `user/define-game-rules` | Game rules as When/If/Then chains |
| `docs/system_roster.md` | `user/define-game-systems` | System selection with priority (P0/P1/P2) |
| `docs/localization_keys.md` | `user/define-localization-key` | Localization key table (language-independent) |
| `docs/input_mapping.md` | `user/define-player-controls` (design) -> `core/apply-input-bindings` (engineering extension) | Player action -> input device mapping; cross-platform matrix via apply-input-bindings |
| `docs/rendering_target.md` | `user/define-rendering-target` | Platform + game engine selection (Phaser 3/Three.js/Unity/Godot) |
| `docs/visual_style.md` | `user/define-visual-style` | Visual style dimensions + preliminary budget/bundling |
| `docs/screen_flow.md` | `user/define-screen-flow` | Screen navigation graph (directed edges, persistent layers, transition map) |
| `docs/events_spec.md` | `core/create-event-bus` | Type-safe event definitions + subscriber contracts |
| `docs/state_machine_spec.md` | `core/create-state-machine` | State transitions, triggers, guards, error handling |
| `docs/behavior_tree_spec.md` | `core/create-behavior-tree` | NPC/AI decision trees with conditions and actions |
| `docs/ecs_spec.md` | `core/design-ecs-architecture` | Component definitions, archetypes, system execution order |
| `docs/economy_simulation.md` | `core/simulate-economy-monte-carlo` | Economy balance simulation + warnings |
| `docs/flattened_dialogue.md` | `core/flatten-dialogue-tree` | Flattened dialogue spec + dead-end warnings |
| `docs/save_migration.md` | `core/plan-save-migration` | Save schema migration + compatibility checklist |
| `docs/memory_layout.md` | `core/optimize-memory-alignment` | Optimized struct layout + cache alignment report |
| `docs/asset_budget.md` | `core/audit-asset-budget` | Asset memory audit + budget breach alerts |
| `docs/bundle_strategy.md` | `core/configure-asset-bundling` | Asset bundle group spec + download strategy |
| `docs/network_test.md` | `core/simulate-network-latency` | Netcode stress test + sync failure analysis |
| `docs/profiler_analysis.md` | `core/analyze-performance-profile` | Performance bottleneck rankings + fixes |
| `docs/renderer_spec.md` | `core/design-rendering-architecture` | Renderer architecture (ECS components, engine setup, asset wiring) |
| `docs/screen_architecture_spec.md` | `core/design-screen-architecture` | Screen state machine, lifecycle hooks, persistent layers, asset manifests per screen |

## Project Structure

```
skills/
├── user/                               # Player-facing, guided skills (non-programmers)
    │   ├── bootstrap-game-project/SKILL.md  # Master orchestrator — 7-user-skill interview flow
    │   ├── define-game-loop/SKILL.md          # Core gameplay loop (Start -> Repeat -> End)
    │   ├── define-game-rules/SKILL.md         # Event chain rules (When/If/Then)
    │   ├── define-game-systems/SKILL.md       # System selection menu (P0/P1/P2)
    │   ├── define-localization-key/SKILL.md   # Localization key extraction
    │   ├── define-player-controls/SKILL.md    # Player action -> input device mapping
    │   ├── define-rendering-target/SKILL.md   # Platform + game engine selection
    │   ├── define-screen-flow/SKILL.md        # Screen navigation graph interview
    │   ├── define-visual-style/SKILL.md       # Visual style + art direction
    │   ├── project-interview/SKILL.md         # Bootstrap entry point (delegates to bootstrap-game-project)
    │   └── spec-delegation/SKILL.md           # Post-interview pointer (audit/cascade/handoff via bootstrap-game-project)
│
├── core/                               # Engineering skills (developers)
│   ├── cascade-compile/SKILL.md        # Pipeline orchestrator (auto-regenerate downstream)
│   ├── design-rendering-architecture/SKILL.md  # Renderer architecture from target + visual style
│   ├── design-screen-architecture/SKILL.md     # Screen state machine, lifecycle hooks, persistent layers
│   ├── create-event-bus/SKILL.md       # Rules -> Event Bus spec
│   ├── create-state-machine/SKILL.md   # Complex system state flows
│   ├── create-behavior-tree/SKILL.md   # NPC/AI behavior trees
│   ├── design-ecs-architecture/SKILL.md       # ECS for massive-scale entities
│   ├── verify-spec-alignment/SKILL.md  # Cross-layer consistency checker
│   ├── simulate-economy-monte-carlo/SKILL.md    # Economy simulation (10k iterations)
│   ├── flatten-dialogue-tree/SKILL.md # Dialogue tree flattening + validation
│   ├── plan-save-migration/SKILL.md     # Save schema migration
│   ├── optimize-memory-alignment/SKILL.md # CPU cache alignment optimization
│   ├── audit-asset-budget/SKILL.md   # Asset memory audit
│   ├── configure-asset-bundling/SKILL.md    # Asset bundle/DLC strategy
│   ├── apply-input-bindings/SKILL.md         # Cross-platform input mapping
│   ├── simulate-network-latency/SKILL.md # Netcode stress testing
│   └── analyze-performance-profile/SKILL.md # Profiler analysis
│
├── builder/                            # Code generation from specs (orchestrated)
│   ├── execute-build-pipeline/SKILL.md # Pipeline orchestrator — delegates to pipeline-orchestrator then phase-validator
│   ├── pipeline-orchestrator/SKILL.md  # 8-phase build execution (Phase 0-6), resume check per restart
│   ├── phase-validator/SKILL.md        # Build verification + QA gates (Phase 6-7), auto-fix max 2 retries
│   ├── implement-event-bus/SKILL.md    # Event bus / pub-sub system
│   ├── implement-ecs-systems/SKILL.md  # ECS architecture (components, systems, world)
│   ├── implement-content-data/SKILL.md # Per-domain entity factories + default value tables
│   ├── implement-state-machine/SKILL.md# State machine engine with guarded transitions
│   ├── implement-behavior-tree/SKILL.md# Behavior tree engine for NPC/AI
│   ├── implement-input-handler/SKILL.md# Cross-platform input abstraction layer
│   ├── implement-renderer/SKILL.md     # Renderer code (Phaser 3 / Three.js)
│   ├── implement-screen-manager/SKILL.md# Screen management infrastructure, BaseScreen, transition logic
│   ├── implement-scenes/SKILL.md       # Individual screen skeleton classes per screen_architecture_spec.md
│   ├── implement-asset-loader/SKILL.md # Asset loading/streaming system
│   ├── implement-localization/SKILL.md # i18n system with typed keys and fallback
│   ├── implement-game-loop/SKILL.md    # Entry point, bootstrap, main game loop
│   ├── implement-save-system/SKILL.md  # Save/load with schema versioning
│   ├── implement-qa-automation/SKILL.md# Post-build smoke test generation & auto-fix
│   └── implement-integration-tests/SKILL.md # Cross-system integration test skeletons
│
├── superpowers/                        # Meta-skills (TDD, workflow helpers)
│   └── writing-skills/SKILL.md        # Skill creation methodology
│
docs/
└── game_dev/                           # Generated spec outputs (user specs and core specs)
    ├── game_genre.md
    ├── game_loop.md
    ├── raw_rules.md
    ├── system_roster.md
    ├── localization_keys.md
    ├── input_mapping.md
    ├── rendering_target.md
    ├── visual_style.md
    ├── events_spec.md
    ├── state_machine_spec.md
    ├── behavior_tree_spec.md
    ├── ecs_spec.md
    ├── economy_simulation.md
    ├── flattened_dialogue.md
    ├── save_migration.md
    ├── memory_layout.md
    ├── asset_budget.md
    ├── bundle_strategy.md
    ├── network_test.md
    ├── profiler_analysis.md
    └── renderer_spec.md
```

## Design Principles

- **Descriptive spec files** — `docs/` contains user specs (game_loop, raw_rules, system_roster, etc.) and core specs (events_spec, ecs_spec, renderer_spec, etc.) with explicit dependency declarations in cascade-compile
- **Explicit input/output contracts** — each skill declares what it reads and what it writes; no implicit file paths
- **Cross-spec verification** — `verify-spec-alignment` detects drift between user layer and core layer
- **Language-agnostic specs** — No engine or framework specifics in the spec itself
- **Structured output** — Every skill produces a consistent, machine-readable Markdown format
- **User-guided** — Skills ask clarifying questions before generating output
- **Validation-first** — Built-in checklists prevent incomplete or incorrect specs
- **Two-tier architecture** — User skills for non-programmers, core skills for engineers
