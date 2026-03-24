# `.grimoire/` State Directory Reference

The Grimoire agent skills store all project state in a `.grimoire/` directory at the project root. Each file has a defined schema. Skills read and write these files directly.

## Directory Layout

```
.grimoire/
  meta.yaml              # Project metadata and pipeline stage
  vision.md              # Prose vision document
  vision-identity.yaml   # Creative identity (from vision-playground)
  schools.yaml           # Schools with wards
  scoring.yaml           # Scoring criteria
  glossary.yaml          # Domain terminology
  tree.yaml              # The specification tree
  decisions.yaml         # Accept/reject/defer history
  slices/
    <slice-name>.yaml    # Committed delivery slices
```

## File Schemas

### `meta.yaml`

Project-level metadata. Created by the first skill that runs.

```yaml
project: "Veterinary Clinic Management System"
domain: "Practice management software for veterinary clinics"
stage: vision          # vision | schools | scoring | taxonomy | exploration | slicing | completed
created: "2025-01-15T10:00:00Z"
```

**Fields:**
| Field | Type | Description |
|-------|------|-------------|
| `project` | string | Human-readable project name |
| `domain` | string | Plain-language description of what the software does |
| `stage` | enum | Current pipeline stage |
| `created` | ISO-8601 | When the project was initialized |

---

### `vision.md`

A prose markdown document describing the project's vision. Written by `grimoire-vision` or `grimoire-vision-playground`. No YAML frontmatter — pure markdown.

Structure follows the vision-declaration format:
- What This Is
- How It Feels
- Who It Serves
- Style and Tone
- Technical Preferences
- What This Is Not

---

### `vision-identity.yaml`

Created only by `grimoire-vision-playground`. Stores the selected creative identity and converged features.

```yaml
taxonomy:
  id: "worst-case-bureau"
  name: "The Worst Case Bureau"
  probability: 18
  uiFeel: "Dark, muted tones with amber accents..."
  languageExamples:
    - "Open a case"
    - "File under: urgent"
  thematicDna: "Noir detective agency meets clinical precision..."

convergedFeatures:
  - id: "case-intake"
    name: "Case Intake"
    description: "First contact with a new patient..."
    category: "Core Operations"
    probability: 85
```

---

### `schools.yaml`

Governance schools with their wards. Written by `grimoire-governance` or `grimoire-archaeology`.

```yaml
- key: security
  name: Security
  description: "Authentication, authorization, input validation, threat modeling"
  wards:
    - key: input-sanitization
      name: Input Sanitization
      description: "All user-supplied input must be validated and sanitized"
      triggers:
        - "accepts-user-input"
        - "renders-user-content"
      requiredEvidence:
        - "xss-prevention-checklist"
        - "input-boundary-audit"
      severity: high       # low | medium | high
      mode: sealed         # sealed | advisory
      active: true

    - key: auth-required
      name: Authentication Required
      description: "All endpoints require authentication unless explicitly public"
      triggers:
        - "exposes-http-endpoint"
      requiredEvidence:
        - "auth-matrix"
      severity: high
      mode: sealed
      active: true

- key: privacy
  name: Privacy
  description: "PII handling, data retention, consent management"
  wards:
    - key: pii-handling
      name: PII Handling
      description: "Personal data must be identified, classified, and protected"
      triggers:
        - "stores-personal-data"
        - "transmits-personal-data"
      requiredEvidence:
        - "data-flow-diagram"
        - "retention-policy"
      severity: high
      mode: advisory
      active: true
```

**Ward fields:**
| Field | Type | Description |
|-------|------|-------------|
| `key` | string | Unique identifier (kebab-case) |
| `name` | string | Human-readable name |
| `description` | string | What this ward guards |
| `triggers` | string[] | Conditions that activate this ward |
| `requiredEvidence` | string[] | Artifacts needed for compliance |
| `severity` | enum | `low` \| `medium` \| `high` |
| `mode` | enum | `sealed` (blocking) \| `advisory` (informational) |
| `active` | boolean | Whether the ward is currently enforced |

**Sealed vs Advisory:**
- **Sealed** wards are hard gates. Gate-check eliminates suggestions and blocks slices that violate them.
- **Advisory** wards are informational. They flag implications and evidence requirements but never block.

---

### `scoring.yaml`

Scoring criteria used by the ritual's scorer phase to rank suggestions.

```yaml
- key: specification_clarity
  name: Specification Clarity
  weight: 5              # 1-5, relative importance
  low: "Vague description; implementer would need clarification"
  high: "Precise description; implementer could begin immediately"

- key: dependency_coherence
  name: Dependency Coherence
  weight: 4
  low: "Creates deep dependency chains or depends on nonexistent nodes"
  high: "Self-contained or depends only on already-accepted nodes"

- key: effort_honesty
  name: Effort Honesty
  weight: 3
  low: "Effort estimate trivializes a hard problem or inflates a simple one"
  high: "Effort estimate reflects genuine complexity including integration and testing"
```

**Fields:**
| Field | Type | Description |
|-------|------|-------------|
| `key` | string | Unique identifier (snake_case) |
| `name` | string | Human-readable name |
| `weight` | integer | 1-5, relative importance within the set |
| `low` | string | Description of a score of 1 (concrete, unambiguous) |
| `high` | string | Description of a score of 5 (concrete, unambiguous) |

---

### `glossary.yaml`

Domain-specific terminology. Prevents ambiguity across the tree.

```yaml
- term: "encounter"
  definition: "A single patient visit to the clinic"
  aliases:
    - "visit"
    - "appointment"
  context: "Used in clinical record-keeping"

- term: "species-database"
  definition: "Canonical reference data for animal species, breeds, and weight ranges"
  aliases: []
  context: "Shared dependency across patient records and billing"
```

---

### `tree.yaml`

The specification tree. Recursive structure where top-level keys are branch IDs.

```yaml
auth:
  name: "Authentication & Authorization"
  status: unknown        # unknown | accepted | rejected | deferred
  p: 0.9                 # 0.0-1.0, generation probability
  schools:
    - security
  effort: null           # null for branches (sum of children), or "3-5d"
  depends_on: []
  notes: "Identity verification, session management, RBAC"
  children:
    session-management:
      name: "Session Management"
      status: unknown
      p: 0.9
      schools:
        - security
      effort: "3-5d"
      depends_on: []
      notes: "Login/logout, token lifecycle, session expiry"
      children: {}

    oauth-integration:
      name: "OAuth Provider Integration"
      status: unknown
      p: 0.5
      schools:
        - security
        - privacy
      effort: "5-8d"
      depends_on:
        - "auth.session-management"
      notes: "Google, GitHub SSO. Inherits their auth UX and opinions."
      children: {}

billing:
  name: "Billing & Finance"
  status: unknown
  p: 0.9
  schools:
    - compliance
  effort: null
  depends_on: []
  notes: "Invoicing, payments, insurance claims"
  children:
    invoice-generation:
      name: "Invoice Generation"
      status: accepted
      p: 0.9
      schools:
        - compliance
      effort: "5-8d"
      depends_on:
        - "patient-records.species-database"
      notes: "Creates invoices from visit records with species-specific pricing"
      children: {}
```

**Node fields:**
| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Human-readable capability name |
| `status` | enum | `unknown` \| `accepted` \| `rejected` \| `deferred` |
| `p` | float | 0.0-1.0 generation probability (how likely this node is to appear) |
| `schools` | string[] | School keys that apply to this node |
| `effort` | string\|null | `"<min>-<max><unit>"` where unit is h/d/w, or `null` for abstract branches |
| `depends_on` | string[] | Dot-delimited paths to dependency nodes |
| `notes` | string | Purpose, coverage, non-obvious implications |
| `children` | map | Nested child nodes (same schema, recursive) |

**Path convention:** Dot-delimited from root. `billing.invoice-generation` means the `invoice-generation` child of the `billing` branch.

**Status meanings:**
- `unknown` — Not yet reviewed. The default for all generated nodes.
- `accepted` — User approved for inclusion. Can appear in slices.
- `rejected` — User decided this is out of scope. Recorded in decisions.yaml.
- `deferred` — Not now, but possibly later. Recorded in decisions.yaml.

---

### `decisions.yaml`

Append-only history of node decisions. Every accept/reject/defer is recorded here.

```yaml
- nodePath: "billing.crypto-payments"
  action: rejected
  reason: "Out of scope for MVP. Revisit post-launch."
  previousStatus: unknown
  timestamp: "2025-01-16T14:30:00Z"

- nodePath: "auth.session-management"
  action: accepted
  reason: "Core requirement, no objections"
  previousStatus: unknown
  timestamp: "2025-01-16T14:32:00Z"

- nodePath: "billing.invoice-generation"
  action: accepted
  reason: "Needed for first slice"
  previousStatus: unknown
  timestamp: "2025-01-17T09:00:00Z"
```

---

### `slices/<name>.yaml`

Each committed delivery slice gets its own file.

```yaml
name: "Core Patient Records MVP"
theme: "Foundation data model and basic CRUD"
nodes:
  - "patient-records.species-database"
  - "patient-records.demographics"
  - "patient-records.vaccination-tracking"
status: committed        # proposed | validated | committed
effortRange:
  optimistic: "6d"
  pessimistic: "13d"
  nodeCount: 3
governanceCheck:
  security:
    nodesAffected: 1
    evidenceRequired:
      - "input-boundary-audit"
    gaps: []
  privacy:
    nodesAffected: 2
    evidenceRequired:
      - "data-flow-diagram"
      - "retention-policy"
    gaps: []
  verdict: "All evidence requirements are producible. No sealed ward violations."
riskAssessment:
  complexity: medium
  integrationPoints: 1
  unknownsNearby:
    - "patient-records.medical-history"
  notes: "Species database is well-scoped. Vaccination tracking has one cross-branch dependency."
committedAt: "2025-01-20T14:00:00Z"
```
