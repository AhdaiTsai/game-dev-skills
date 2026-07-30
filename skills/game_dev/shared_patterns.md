# Shared Patterns

Common patterns used across all game_dev skills. Reference via pointer instead of duplicating inline.

**Usage:** Include with a context pointer: *"Follow the interview protocol from [[shared_patterns]] Section X."*

---

## Interview Protocol (User Layer)

All user-layer skills that collect requirements follow this protocol.

**CRITICAL:** Interview the user BEFORE generating any spec. Use the `question` tool for every step.

### One Question Per Turn

Ask ONE question group per turn. After each `question()` call, response ENDS. Wait for user answer before proceeding to the next step.

### Standard Flow

1. Read prerequisite specs for context
2. Ask questions sequentially via `question` tool → **STOP after each**
3. Present summary for confirmation → **STOP**
4. Generate spec only after user confirms

---

## Export Conventions

### User/Core Layer Output

Write to `{TARGET_FOLDER}/docs/{spec_name}.md`.

### Builder Layer Output

Write implementation to `{TARGET_FOLDER}/src/` using language-appropriate extensions (`.ts` / `.rs` / `.cs`).

---

## Standard Intercepts

Pre-built intercept phrases for common scenarios.

| Scenario | Intercept Phrase |
|----------|-----------------|
| **Context Gap** | "I've noted the request. To ensure correct output, please specify [missing detail]." |
| **Wishlist** | "I've noted these items. To maintain velocity, we need to triage them into P0/P1/P2 based on necessity for the core loop." |
| **Scope Creep** | "Adding [Item] as P0 will significantly impact MVP timeline. Can we reclassify as P1/P2 to protect the core loop?" |
| **Implementation Detail** | "I'll note that as an implementation detail. Right now let's stay at the design level — [redirect to current focus]." |
| **Vague Guard** | "Guard '[Name]' is too vague. Use testable boolean like `condition === true`?" |
| **Vague Trigger** | "Trigger too vague. Driven by discrete action or state change?" |
| **Narrative Bleed** | "That's great narrative background, but right now we're establishing mechanics. What's the concrete behavior?" |
| **Infinite Loop Risk** | "Every loop requires stakes. What's the failure trigger or resource depletion mechanic?" |

---

## Builder Skill Workflow Template

All builder skills follow this mechanical pattern:

1. **Platform & Language Detection** — Scan project config for target platform/language; resolve constraints
2. **Spec Parsing** — Read input spec(s) from `{TARGET_FOLDER}/docs/`; extract entities/rules/structures
3. **Code Generation** — Generate engine-specific code in `{TARGET_FOLDER}/src/` per spec definitions
4. **Validation** — Verify output against spec; check required files exist, APIs match, no orphaned artifacts

---

## Delegation Protocol (Orchestrator Layer)

Orchestrator skills MUST delegate via `task()`, never self-implement.

```
task(category="unspecified-high", load_skills=["<skill-name>"], prompt="<context>. Generate {TARGET_FOLDER}/docs/<output>.")
```

Rules:
- **SYNCHRONOUS:** Set `run_in_background=false`. After `task()`, response ENDS.
- **MUST include `load_skills`:** Every `task()` call must specify skills to load.
- **Delegate exclusively:** Use sub-skill logic only; orchestrator does not implement detail work.
