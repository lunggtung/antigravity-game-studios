# Antigravity Game Studios

<p align="center">
  <b>Turn Google Antigravity into a full autonomous game development studio.</b><br>
  49 agents. 82 skills. 11 rules. 38+ templates. Live Godot MCP and Pixellab MCP integration.<br>
  <i>Synced with <a href="https://github.com/Donchitos/Claude-Code-Game-Studios">Claude-Code-Game-Studios</a> v1.3.0 (by Donchitos).</i>
</p>

---

## 🎮 Overview

Building a game solo with AI is powerful, but without structure it easily degrades into spaghetti code, missing GDDs, hardcoded values, and zero gameplay verification.

**Antigravity Game Studios** organizes your AI session into a complete professional game studio hierarchy:
- **Directors** who protect the creative and technical vision.
- **Department Leads** who own their domains (Design, Art, Audio, QA, Programming).
- **Specialists** who execute hands-on work with engine-specific discipline.
- **Mandatory Gate 0 & Gate 3 Lifecycle**: Spec-First (`specs/`) before implementation/assets, independent Red-Team & QA playtest verification before delivery.
- **Autonomous Live MCPs**: Real Godot node manipulation via `godot-mcp-toolkit`, live pixel art via `pixellab`, and ComfyUI / sprite-forge pipelines.

---

## 🆕 Synced from Upstream v1.1.0 to v1.3.0

- **New Skills (5):** `/cut`, `/next-step`, `/project-settings`, `/settings`, `/write-changelog`
- **Rebuilt `/prototype` ("Make me a game"):** One focused round of genre questions, one-page `design/game-brief.md`, playable browser build, headless screenshot verification, tuning panel, `--from <path>` import, and `/cut` scope/polish list.
- **Modularized Long Skills:** Reference steps moved into `references/` and `CONTRACT.md` so long skills never drop later steps.
- **Unified Configuration & Automation Modes:** `.claude/docs/config-resolution.md`, `.claude/docs/automation-modes.md`, and split `.claude/docs/director-gates/`.
- **Fork-Exclusive Features Preserved:** `rules/00-global-contract.md` (Gate 0 & Gate 3 + Dynamic Cartridge Dispatch), `sprite-forge`, `map-forge`, `sprite-align-polish`, `character-layer-forge`, `comfyui/`, `tools/`, and Godot/Pixellab MCP workflows.

---

## 🏛️ Studio Hierarchy (49 Agents)

```
Tier 1 - Directors (Pro)
  creative-director    technical-director    producer

Tier 2 - Department Leads (Inherit)
  game-designer        lead-programmer       art-director
  audio-director       narrative-director    qa-lead
  release-manager      localization-lead

Tier 3 - Specialists (Inherit)
  gameplay-programmer  engine-programmer     ai-programmer
  network-programmer   tools-programmer      ui-programmer
  systems-designer     level-designer        economy-designer
  technical-artist     sound-designer        writer
  world-builder        ux-designer           prototyper
  performance-analyst  devops-engineer       analytics-engineer
  security-engineer    qa-tester             accessibility-specialist
  live-ops-designer    community-manager

Engine Specialists
  Godot 4: godot-specialist, godot-gdscript-specialist, godot-shader-specialist, godot-csharp-specialist, godot-gdextension-specialist
  Unity:   unity-specialist, unity-dots-specialist, unity-shader-specialist, unity-ui-specialist, unity-addressables-specialist
  Unreal:  unreal-specialist, ue-gas-specialist, ue-blueprint-specialist, ue-umg-specialist, ue-replication-specialist
```

---

## 🚀 End-to-End Production Pipeline (82 Skills)

1. **Pre-Production Conception:** `/start`, `/brainstorm`, `/setup-engine`, `/map-systems`, `/next-step`
2. **System Design & Art Bible:** `/design-system`, `/art-bible`, `/asset-spec`, `/ux-design`, `/ux-review`
3. **Technical Architecture:** `/create-architecture`, `/architecture-decision`, `/create-control-manifest`
4. **Playable Brief & Vertical Slice Gate:** `/prototype`, `/vertical-slice`, `/cut`
5. **Agile Production:** `/create-epics`, `/create-stories`, `/sprint-plan`, `/dev-story`, `/story-done`, `/project-settings`
6. **Cross-Discipline Orchestration:** `/team-combat`, `/team-narrative`, `/team-ui`, `/team-level`, `/team-audio`, `/team-qa`, `/team-polish`, `/team-live-ops`, `/team-release`
7. **Asset Forge Suite (Fork Exclusive):** `/sprite-forge`, `/map-forge`, `/sprite-align-polish`, `/character-layer-forge`
8. **QA, Balancing & Release:** `/qa-plan`, `/smoke-check`, `/regression-suite`, `/balance-check`, `/playtest-report`, `/release-checklist`, `/write-changelog`

---

## 📦 Installation in Google Antigravity

```bash
# Windows
xcopy /E /I /H /Y antigravity-game-studios %USERPROFILE%\.gemini\config\plugins\antigravity-game-studios
```

---

## 📜 License & Acknowledgments

- **Original Project:** [Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) by **Donchitos** (MIT).
- **Adapted for Google Antigravity:** Antigravity native tool translation, Gate 0/3 contract, Asset Forge suite, ComfyUI pipeline, MCP integrations, and Windows compatibility.
- Licensed under the **MIT License**.
