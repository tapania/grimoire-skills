# Grimoire Skills

A suite of [Claude Code skills](https://docs.anthropic.com/en/docs/claude-code/skills) that implement the **Grimoire** methodology — an AI-powered domain decomposition pipeline that transforms a project vision into governance-checked, dependency-resolved implementation slices.

For the full narrative of how these skills work together, read **[VISION.md](VISION.md)**.

## What It Does

Grimoire takes a software project from "here's what I want to build" to "here's a structured, validated specification tree with delivery slices." The pipeline:

1. **Captures vision** — What the project is, who it serves, what it is not
2. **Defines governance** — Schools with sealed/advisory wards that constrain all downstream work
3. **Decomposes the domain** — MECE tree of subsystems, capabilities, and dependencies
4. **Explores through rituals** — Analytical lenses surface capabilities the team hasn't considered
5. **Validates through gates** — Sealed wards and structural integrity checks block invalid suggestions
6. **Carves delivery slices** — Dependency-complete, governance-checked subsets ready for implementation
7. **Calibrates from reality** — Post-implementation retrospectives feed actuals back into the tree

The pipeline is sequential but not mandatory — stages can be skipped. All state is stored as YAML files in a `.grimoire/` directory. No server, no database — just files the agent reads and writes.

## Skills Overview

### Orchestrator

| Skill | Command | Description |
|-------|---------|-------------|
| **grimoire** | `/grimoire` | The main entry point. Describes the full pipeline, detects current stage, and routes to the right skill. |

### Pipeline Skills (Sequential)

```
1. VISION  →  2. GOVERNANCE  →  3. TAXONOMY  →  4. EXPLORATION  →  5. SLICING
```

| # | Skill | Command | What It Does | Output |
|---|-------|---------|-------------|--------|
| 1a | **grimoire-vision** | `/grimoire-vision` | Structured vision declaration (domain, audience, constraints) | `.grimoire/vision.md` |
| 1b | **grimoire-vision-playground** | `/grimoire-vision-playground` | Creative identity exploration (taxonomy → features → prose narrative) | `.grimoire/vision.md`, `vision-identity.yaml` |
| 1c | **grimoire-archaeology** | `/grimoire-archaeology` | Bootstrap from existing codebase (reverse-engineer vision, schools, tree) | Full `.grimoire/` directory |
| 2a | **grimoire-governance** | `/grimoire-governance` | Define schools with sealed/advisory wards + scoring criteria | `.grimoire/schools.yaml`, `scoring.yaml` |
| 2b | **grimoire-school-tree-composer** | `/grimoire-school-tree-composer` | Compose governance tree from archetype/overlay catalog (advanced) | `.grimoire/schools.yaml` |
| 3 | **grimoire-taxonomy** | `/grimoire-taxonomy` | Decompose domain into specification tree (alternatives → expand) | `.grimoire/tree.yaml` |
| 4a | **grimoire-expand** | `/grimoire-expand` | Expand a branch with child capabilities | Updates `tree.yaml` |
| 4b | **grimoire-ritual** | `/grimoire-ritual` | Full exploration loop: lenses → suggest → gate → tag → score | Ranked suggestions → `tree.yaml` |
| 5 | **grimoire-slicing** | `/grimoire-slicing` | Propose dependency-complete delivery slices with validation | `.grimoire/slices/*.yaml` |

### Utility Skills (Anytime)

| Skill | Command | Description |
|-------|---------|-------------|
| **grimoire-gate-check** | `/grimoire-gate-check` | Enforce sealed wards and structural gates (sole blocking authority) |
| **grimoire-familiar** | `/grimoire-familiar` | Analyze a dependency's impact on the tree |
| **grimoire-pathfinder** | `/grimoire-pathfinder` | Critical path and bottleneck analysis |
| **grimoire-refactor** | `/grimoire-refactor` | Tree structural surgery (merge, split, reparent, prune) |
| **grimoire-retrospective** | `/grimoire-retrospective` | Post-implementation calibration against actuals |

## Installation

### Option 1: Plugin Marketplace (Recommended)

```bash
# Add the marketplace
/plugin marketplace add tapania/grimoire-skills

# Install the plugin
/plugin install grimoire-skills@tapania-grimoire-skills
```

Or use the interactive plugin manager:

```bash
/plugin
```

Navigate to **Marketplaces** tab, add `tapania/grimoire-skills`, and install from the **Discover** tab.

**Requirements:** Claude Code version 1.0.33 or later (`claude --version` to check)

### Option 2: Project-Level

```bash
git clone https://github.com/tapania/grimoire-skills.git
cp -r grimoire-skills/skills/ your-project/.claude/skills/
```

### Option 3: Personal (All Projects)

```bash
git clone https://github.com/tapania/grimoire-skills.git
cp -r grimoire-skills/skills/* ~/.claude/skills/
```

## Usage

### Full Pipeline

For a new project, run skills sequentially:

```
/grimoire-vision → /grimoire-governance → /grimoire-taxonomy → /grimoire-expand → /grimoire-ritual → /grimoire-slicing
```

Or just run `/grimoire` and it will guide you through the pipeline based on current state.

### Partial Workflows

| Scenario | Start With |
|----------|------------|
| "New project, let's start" | `/grimoire-vision` or `/grimoire` |
| "We have existing code" | `/grimoire-archaeology` |
| "Explore product identity creatively" | `/grimoire-vision-playground` |
| "Define governance constraints" | `/grimoire-governance` |
| "Complex project, compose from archetypes" | `/grimoire-school-tree-composer` |
| "Decompose the domain" | `/grimoire-taxonomy` |
| "Expand a specific branch" | `/grimoire-expand` |
| "Explore what we're missing" | `/grimoire-ritual` |
| "Ready to plan delivery" | `/grimoire-slicing` |
| "Analyze a library we might use" | `/grimoire-familiar` |
| "What's the path to build X?" | `/grimoire-pathfinder` |
| "Tree feels messy, clean it up" | `/grimoire-refactor` |
| "Slice shipped, compare actuals" | `/grimoire-retrospective` |

## State Directory: `.grimoire/`

All state lives in `.grimoire/` at the project root:

| File | Purpose |
|------|---------|
| `meta.yaml` | Project name, domain, current stage |
| `vision.md` | Prose vision document |
| `vision-identity.yaml` | Creative identity (from playground) |
| `schools.yaml` | Schools with wards (sealed/advisory) |
| `scoring.yaml` | Scoring criteria for ranking suggestions |
| `glossary.yaml` | Domain terminology |
| `tree.yaml` | The specification tree (recursive nodes) |
| `decisions.yaml` | Accept/reject/defer history |
| `slices/*.yaml` | Committed delivery slices |

See `skills/schemas/README.md` for complete file format documentation with examples.

## Key Concepts

### Schools and Wards

Schools are governance domains (Security, Privacy, Compliance, etc.). Each school contains wards — specific constraints.

- **Sealed wards** are hard gates. Gate-check eliminates anything that violates them.
- **Advisory wards** are informational. They flag implications but never block.

### The Specification Tree

A recursive tree of capabilities. Each node has: name, status (unknown/accepted/rejected/deferred), probability, schools, effort estimate, dependencies, and notes. The tree is the central artifact — everything else exists to build, validate, and slice it.

### Rituals

A Ritual is the structured exploration loop: select analytical lenses → generate suggestions → gate-check → tag schools → score → present to user. It's how the tree gains depth and nuance beyond the initial taxonomy.

### Scoring Criteria

Scoring criteria define how the Ritual's scorer ranks suggestions — dimensions like specification clarity, dependency coherence, and effort honesty, each with a weight and concrete low/high anchors. Defined during governance, stored at `.grimoire/scoring.yaml`.

### Glossary

A terminology map at `.grimoire/glossary.yaml` that tracks the canonical term for each domain concept, its aliases, and usage context. Maintained by multiple skills to prevent the same word meaning different things in different branches.

### Slices

A Slice is a dependency-complete, governance-checked subset of accepted nodes ready for implementation. Slicing is where specification becomes delivery planning.

## License

MIT
