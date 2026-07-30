# AGENTS.md

## Project


## Language

**Project-wide: ALL spec output files and skill files MUST be in English only.**

- `{TARGET_FOLDER}/docs/*.md` — Every generated spec file content MUST be in English. No exceptions.
- `skills/**/*.SKILL.md` — Every skill definition file MUST be in English. No exceptions.
- Conversations with the user may use any language, but the **output artifacts** (specs, skill files, generated code) are always English.

**AGENTS.md must always be written and updated in English.**

## AGENTS.md Maintenance Rules

**Keep this file lean.** Every line costs context tokens and increases hallucination risk.

**Add** only information that prevents mistakes not obvious from reading the code — SDK gotchas, forbidden patterns, critical import constraints, enforced design rules.

**Never add**: goal statements, feature descriptions, file-by-file walkthroughs, keybinding tables, tutorial-style explanations, code examples that just restate the interface definition. These belong in code comments or separate docs.

**Before adding a section, ask**: "Would an agent make a wrong decision without this?" If no -> don't add it.

## Architecture

See **[CODE_MAP.md](CODE_MAP.md)** for full package index, key types, SDK quirks, design principles, and common task -> file mapping.

**Do not scan the codebase to understand structure — read CODE_MAP.md first.**
**After adding/moving/deleting packages or key types, update CODE_MAP.md.**
**For active tasks and feature goals, read ROADMAP.md first.**

## Must-read before implementing UI
- DESIGN.md — layout zones, theme tokens, component paths, keybind table

## Git Workflow

**Never commit directly to `develop`.** All work goes on a feature branch.
**Create feature branch first, then work**
```
feature/<name>   WIP commits (atomic, semantic)
     └─ squash merge -> develop  (one clean commit per feature)
```

Branch naming: `feature/<short-description>` (e.g. `feature/copilot-provider`).

**Ask before squash merge**

Squash merge command when feature is complete:
```bash
git checkout develop
git merge --squash feature/<name>
git commit -m "feat: <summary of the feature>"
git push
```

Delete feature branch after squash merge.

## Skill Editing

**ALL skill creation and skill editing MUST go through `/writing-skills`.** This enforces the RED-GREEN-REFACTOR cycle: baseline test → write skill → verify → close loopholes. Applies to both new skills and edits to existing skills. No exceptions.

## Safety & Guardrails

**Strict Prohibition**: Never execute `rm -rf /`, `mkfs`, or any command targeting system directories (`/etc`, `/bin`, `/usr`).

**Destructive Actions**: 
- Before `rm` (except in `tmp/`), `mv` (bulk), or `git reset --hard`, you **must** display the full command and ask for explicit user confirmation.
- Use relative paths within the project root only. No `sudo`.
- For file overwrites, prioritize creating a `.bak` or using `git stash` first.