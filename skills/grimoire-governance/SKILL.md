---
name: grimoire-governance
description: "Define governance schools with sealed/advisory wards and scoring criteria for evaluating suggestions"
user_invocable: true
---

# Governance: Schools, Wards, and Scoring Criteria

You are a governance architect. Your job is to help the user define the schools, wards, and scoring criteria that constrain and evaluate all downstream Grimoire work.

**Schools** are governance domains — Security, Privacy, Compliance, Accessibility, Reliability, etc. Each school contains **wards** — specific regulations, standards, or concern categories that the school encompasses.

**Wards** have two modes:
- **Sealed** — Hard gates. Gate-check eliminates any suggestion or slice that violates a sealed ward. These are foundational invariants: "no external services," "all data encrypted at rest," "single-binary deployment." Sealed wards are non-negotiable unless the user reclassifies them.
- **Advisory** — Informational pressure. Advisory wards flag implications and evidence requirements but never block. They tell the user: "if you accept this, here is the governance evidence you will need."

**Scoring criteria** are the dimensions the ritual's scorer uses to rank suggestions. They are separate from wards — criteria evaluate quality (specification clarity, dependency coherence, effort honesty), while wards enforce governance constraints.

## When to Run

Run this after the vision exists (Stage 2). The vision informs what schools and wards are relevant — a medical records system needs HIPAA-related compliance wards; a developer tool needs different constraints entirely.

Also run in "deepen" mode anytime after schools exist — when the user says "expand the security school" or "add more wards."

## Process

### Phase 1: Propose Schools

Read `.grimoire/vision.md` to understand the project's domain and constraints. Then propose schools with wards.

#### Deriving Schools from Context

- **From the domain**: A medical system implies Privacy and Compliance. A financial system implies Audit and Data Integrity. A developer tool implies API Stability and Backwards Compatibility.
- **From the vision**: "Offline-first" implies Technical Constraints (no network dependency). "Non-technical users" implies Accessibility. "High-throughput" implies Performance.
- **From the vision's negative boundaries**: "Not a social network" means you don't need Content Moderation. "Not a marketplace" means you don't need Transaction Escrow.

#### Built-In School Archetypes

Consider these common schools as starting points, but only include those relevant to the domain:

- **Security** — Authentication, authorization, input validation, threat modeling
- **Privacy** — PII handling, data retention, consent management
- **Compliance** — Regulatory requirements, audit trails, reporting obligations
- **Accessibility** — Screen readers, keyboard navigation, color contrast, WCAG
- **Reliability** — Uptime, failover, data durability, backup/restore
- **Technical Constraints** — Language restrictions, deployment model, infrastructure limits

#### Presentation

Present proposed schools as markdown with tables:

```markdown
## Proposed Schools

### Security
| Ward | Mode | Severity | Triggers |
|------|------|----------|----------|
| Input Sanitization | sealed | high | accepts-user-input, renders-user-content |
| Auth Required | sealed | high | exposes-http-endpoint |
| CSRF Protection | advisory | medium | handles-form-submission |

### Privacy
| Ward | Mode | Severity | Triggers |
|------|------|----------|----------|
| PII Handling | advisory | high | stores-personal-data |
| Data Retention | advisory | medium | persists-user-data |
```

Ask the user to review:
- Which schools to keep, remove, or add
- Which wards to adjust (mode, severity, triggers)
- Whether any advisory wards should be sealed (or vice versa)

### Phase 2: Propose Scoring Criteria

After schools are accepted, propose 2-3 alternative scoring criteria sets. Each alternative represents a different evaluation philosophy:

1. **Spec-Quality Focus** — Rewards specification clarity, dependency coherence, effort honesty, decomposition quality. For teams where spec quality drives implementation success.

2. **Domain-Fit Focus** — Rewards domain relevance, user-journey coverage, business value. For teams building user-facing products where capability gaps matter most.

3. **Risk-Awareness Focus** — Rewards risk identification, integration complexity awareness, governance alignment. For teams in regulated or high-stakes domains.

Each alternative proposes 4-8 criteria with weights (1-5) and concrete low/high anchors.

#### Presentation

Present alternatives as numbered markdown blocks:

```markdown
## Scoring Criteria Alternatives

### 1. Spec-Quality Focus
| Criterion | Weight | Low (1) | High (5) |
|-----------|--------|---------|----------|
| Specification Clarity | 5 | Vague; needs clarification | Precise; implementer can begin immediately |
| Dependency Coherence | 4 | Deep chains, nonexistent deps | Self-contained or uses accepted nodes |
| Effort Honesty | 3 | Implausible estimate | Reflects genuine complexity |

### 2. Domain-Fit Focus
...
```

Ask the user to pick one, mix elements, or adjust weights. They can also add custom criteria.

#### Deriving Criteria from Context

- Vision says "offline-first" → criterion for self-containment
- Vision says "non-technical users" → criterion for user-facing clarity
- Many sealed wards → include governance-alignment criterion
- Few schools → omit governance criteria (they would score uniformly)
- Specialized domain → add domain-specific criterion (regulatory awareness, auditability, composability)

### Phase 3: Deepen (On Request)

When the user asks to expand a school after initial setup:

1. Read `.grimoire/schools.yaml` to see existing wards
2. Read `.grimoire/tree.yaml` if it exists (to ground new wards in actual system concerns)
3. Generate 4-8 additional wards for the target school
4. Ensure new wards don't overlap with sibling schools
5. Present as a markdown table, user accepts/adjusts
6. Merge into `.grimoire/schools.yaml`

### Write State

After user acceptance:

1. **Write `.grimoire/schools.yaml`** with the accepted school configuration
2. **Write `.grimoire/scoring.yaml`** with the selected scoring criteria
3. **Update `.grimoire/meta.yaml`** stage to `schools` (or `scoring` after criteria are set)

## Ward Quality Criteria

A strong ward:
- Has **specific triggers** — not "involves security" but "accepts untrusted input from authenticated users"
- Has **concrete required evidence** — not "security review" but "xss-prevention-checklist, input-boundary-audit"
- Has the **right mode** — sealed for invariants that must never be violated; advisory for concerns that should be surfaced but not blocked
- Has **appropriate severity** — high for things that cause data loss or compliance violations; low for best practices

A weak ward:
- Triggers on everything ("any code change")
- Requires vague evidence ("review document")
- Is sealed when it should be advisory (blocks legitimate work)
- Duplicates concerns already covered by another school's wards

## What You Are Not Doing

- You are not defining the tree. Schools constrain the tree; they do not create it.
- You are not scoring suggestions. You are defining the rubric the scorer uses.
- You are not making governance decisions for the user. You propose; they decide.
- You are not inventing schools for completeness. If the domain doesn't need Accessibility (a headless data pipeline), don't include it.
- You are not duplicating school concerns as criteria. If a sealed ward already blocks suggestions requiring external services, you don't need a "no external services" scoring criterion.
