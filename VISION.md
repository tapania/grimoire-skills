# The Grimoire Skills

-----

You open a terminal. You type a slash and a word.

The word is `/grimoire`, and what happens next is that an agent — not a chatbot, not an autocomplete, but something closer to a structured memory with opinions — wakes up inside your conversation and asks you a question.

Not "what do you want me to code?" It asks what you intend to build.

And the difference between those two questions is the entire point.

-----

## The Terminal as a Book

The Grimoire was conceived as a dark interface — a manuscript rendered in a terminal, gold appearing only where decisions are made. These skills are the engine beneath that interface. They run inside Claude Code, invoked by slash commands, and they do their work through conversation — proposing, asking, writing YAML files to a `.grimoire/` directory, and waiting for you to decide.

There is no server. No database. No dashboard. The state of your project lives in files you can read with `cat` and edit with `vim` and commit with `git`. The intelligence lives in the skills, which is to say it lives in the structured prompts that tell an AI how to think about your domain — not what to build, but what building it *implies*.

You type `/grimoire`. The agent reads your `.grimoire/` directory — or notices that it does not exist — and tells you where you are. If you are nowhere, it tells you where to begin. The pipeline is sequential but not mandatory — you can skip stages if you know what you are doing. Jump straight to taxonomy without governance, and the Ritual will have no sealed wards to enforce and no scoring criteria to rank with. The Grimoire will note what you are giving up, but it will not block you.

-----

## The Vision

You type `/grimoire-vision`.

The agent asks what your software does. Who uses it. How it should feel. What it refuses to become. You answer in plain language — a paragraph, a sentence, a rambling description of something you have not yet built. The agent listens, extracts the structure from your words, and writes a vision document that captures the things a feature list cannot.

"Offline-first." "For clinic staff who are not technical." "Never add AI diagnostics." These are not requirements. They are constraints — and constraints, it turns out, are more valuable than requirements, because they tell every downstream skill what to emphasize and what to avoid without anyone having to remember to mention it.

The vision lands at `.grimoire/vision.md`. You can read it. You can edit it. You can argue with it. But from this moment forward, every skill that runs will read it first, and every proposal that follows will be filtered through the intent you declared.

Or you type `/grimoire-vision-playground`, and instead of structured intent you get structured *exploration* — ten identity taxonomies, each a different answer to "what does this product feel like to use?" One is a noir detective agency. One is calm waters. One is an atelier. You pick one, or you mix three, and the agent discovers twenty features in the voice of the identity you chose, then converges to the essential handful, then writes a vision in second-person prose that reads like the opening scene of the software you have not yet built.

Or you type `/grimoire-archaeology`, and instead of a blank page you hand the agent an existing codebase. It runs five parallel explorations — structure, data models, entry points, dependencies, patterns — and synthesizes what it finds into the same artifacts the blank-page paths produce. But synthesis from summaries is lossy, so the agent does something the other paths do not: it launches five verification subagents in parallel, one per document, each going back to the source code with the draft in hand. The vision verifier checks every claim against actual entry points and UI patterns. The schools verifier hunts for counter-examples to every sealed ward. The taxonomy verifier traces import graphs to confirm dependencies are real. The glossary verifier searches type names and API endpoints for terms the synthesis missed. The scoring verifier reads test suites and CI configs to calibrate criteria weights. Each subagent fixes what it finds. You receive a verification summary showing what was corrected. You are not starting from intent. You are starting from evidence — double-checked evidence.

Three doors into the same room. The room is: you now have a vision, and the Grimoire knows what you mean.

-----

## The Wards

You type `/grimoire-governance`.

The agent reads your vision and proposes schools — governance domains. Security. Privacy. Compliance. Accessibility. Reliability. Technical Constraints. Each school contains wards — specific concerns with triggers, severity levels, and evidence requirements. Some wards are sealed: hard gates that block anything that violates them. Some are advisory: pressure that surfaces implications without blocking.

"All user input must be sanitized" — sealed, because the system is architecturally invalid without it. "PII handling should be documented" — advisory, because it matters but should not prevent you from accepting a node that touches personal data.

The agent proposes. You adjust. You seal what must be inviolable. You leave advisory what should inform but not obstruct. You add wards the agent did not think of, because your domain has constraints the defaults do not cover.

Or, if your project is complex — enterprise SaaS with healthcare data and AI and multilingual public procurement — you type `/grimoire-school-tree-composer`. The agent opens a catalog: twenty-eight archetypes, thirty-nine schools, two hundred and thirty-two wards, thirteen overlay packs. It does not load them all. It reads three lightweight indexes, matches your vision's signals against detection patterns, and loads only the archetypes and schools that match your project's shape.

An enterprise SaaS archetype brings multi-tenant governance, identity security, compliance auditability. A healthcare overlay adds clinical safety wards and PHI handling. An AI overlay adds model governance and content provenance. The agent merges them — deduplicating where schools overlap, escalating where overlays recommend sealing, preserving every ward from every source with a provenance trail that proves nothing was silently dropped.

The Ward Conservation Law: wards cannot disappear during composition. They can be merged, enriched, escalated, or related. They cannot be lost. The merge manifest at the end proves it — source counts in, resolved counts out, dropped wards: zero.

The composed tree is a proposal. You negotiate. You reclassify sealed to advisory or advisory to sealed. You remove schools that do not apply. You add concerns the catalog missed. The agent does not mind. It generated the tree so you could shape it, not so you could accept it.

After schools, the agent proposes scoring criteria — the dimensions by which the Ritual's scorer will rank suggestions. Specification clarity. Dependency coherence. Effort honesty. It offers two or three alternative philosophies: one that rewards spec quality, one that rewards domain fit, one that rewards risk awareness. You pick one, or you mix elements from several, or you add criteria the agent did not consider. Scoring criteria land at `.grimoire/scoring.yaml`.

Schools land at `.grimoire/schools.yaml`. From this moment forward, sealed wards have teeth.

-----

## The Tree

You type `/grimoire-taxonomy`.

The agent reads your vision and your schools and proposes three to five alternative decompositions of your domain — different organizing principles for how the system divides. Capability-based. User-journey. Data-domain. Integration-boundary. Compliance-domain. Each with tradeoffs explained, each with school alignment noted.

You pick one. The agent expands it into a specification tree: six to twelve top-level branches, three to eight children per branch, two levels of depth. Every node has a name, a status (`unknown` — you have not decided yet), a probability (how likely this node is to appear in any system of this shape), school tags, effort estimates, dependencies, and notes.

The probability is the Grimoire's signature move. High-probability nodes are the things you would have thought of anyway. Mid-probability nodes are the things you might have thought of. Low-probability nodes — the tail, the long tail, the 5% and 8% nodes — are the capabilities you would not have considered until you saw them, and now you cannot imagine how you would have missed them.

The species-and-breed database. The referral tracking system between clinics. The consent management for multi-clinic patient transfers. The controlled substance lot-number tracking for vaccination recall management. These were always latent in the domain. The Grimoire made them visible.

The tree lands at `.grimoire/tree.yaml`. Every node is `unknown`. Your job — your real job — is to decide what stays.

-----

## The Glossary

Words drift. A "patient" in the records module is not the same entity as a "patient" in the billing module unless someone makes them the same. A "visit" in scheduling is an appointment; a "visit" in clinical notes is an encounter; a "visit" in billing is a charge event. These are homonyms wearing the same name, and they will cause defects proportional to how long they go unnoticed.

The Grimoire maintains a glossary at `.grimoire/glossary.yaml` — a terminology map that tracks the canonical term for each concept, its aliases, and the context in which each usage applies. The vision skill seeds it with domain terms from your initial conversation. The taxonomy skill adds terms it discovers while decomposing. The Ritual checks suggestions against the glossary for consistency. The refactor skill audits the tree for glossary inconsistencies — same concept referred to by different names in different branches, or domain terms used without a glossary entry.

You can override any term. The glossary is yours. But its existence means that by the time you generate a slice, every term in the specification refers to the same thing everywhere it appears.

-----

## Going Deeper

You type `/grimoire-expand billing`.

The agent reads the billing branch, understands its siblings, and generates four to ten children with deeper nesting — invoice generation, payment processing, tax calculation, insurance claims. All three probability tiers represented. Dependencies that reach across branches, because integration complexity is the thing teams discover too late.

Or you type `/grimoire-ritual billing`.

A Ritual is not expansion. A Ritual is structured exploration. The agent selects three to five analytical lenses — functional decomposition, failure mode analysis, integration surface analysis — chosen for this specific branch based on what it touches and what schools apply. Then it generates seven to fifteen candidate capabilities, each tagged with the lens that surfaced it.

But between generation and your review sits a pipeline. Gate-check runs first — the sole blocking authority. Sealed ward violations are eliminated. Structural gates catch contradictions, cycles, and duplicates. What survives gets its school tags corrected, its advisory implications noted, its scoring criteria applied from `.grimoire/scoring.yaml`. The survivors arrive ranked, filtered, and carrying their own provenance: not "this is a good idea" but "this appears in 40% of billing systems above SMB scale."

You accept what fits. You reject what doesn't — and the rejection is recorded, with your reason, so the Grimoire does not suggest it again. If you reject a suggestion that other suggestions in the batch depend on, the agent flags the dependents and asks whether they should fall too. You defer what is interesting but not yet ready.

The tree grows deeper. The decisions accumulate. The `.grimoire/decisions.yaml` file becomes a history of every choice you made and why.

-----

## The Utilities

Some skills do not advance the pipeline. They serve it.

You type `/grimoire-gate-check` and the gatekeeper runs on demand — sealed wards and structural gates, pass or eliminate, no scoring, no advice, just binary enforcement. The gate does not care how good your idea is. It cares whether your idea violates the constraints you yourself declared. And if it does — if a sealed ward blocks something you need — you have the final authority. Reclassify the ward from sealed to advisory, and the gate opens. The Grimoire enforces your constraints, not its own.

You type `/grimoire-familiar` and hand the agent a library. It extracts API surfaces, data models, extension points, constraints, and licensing terms. Then it maps the library's capabilities onto your tree — this node is implemented by the library, this node is partially covered, this node conflicts, this node requires an adapter. The Familiar does not celebrate the library's arrival. It notes the capabilities gained and the constraints inherited.

You type `/grimoire-pathfinder billing.insurance-claims` and the agent computes the critical path — every dependency chain from unaccepted prerequisites to the target, bottleneck nodes, effort ranges, and recommendations for what to accept first. It answers the question project managers ask but rarely get rigorous answers to: what do we actually need to build before we can build this?

You type `/grimoire-refactor` and the tree surgeon examines the specification for structural debt — overlapping nodes across branches, branches grown too broad, subtrees under wrong parents, glossary inconsistencies. It proposes merges, splits, reparents, and prunes. Conservative surgery. Minimum changes that meaningfully improve coherence. The tree surgeon does not reorganize for aesthetics. It reorganizes for structural clarity.

-----

## The Slice

You type `/grimoire-slicing`.

The agent proposes three to five delivery slices — coherent, dependency-complete subsets of accepted nodes. Each embodies a different strategy: smallest viable, user-facing capability, foundation infrastructure, risk-first, maximum value. Each comes with dependency closure analysis, governance checks, risk assessment, and per-node verdicts.

You select one. Gate-check runs one final time. If sealed wards are satisfied, the slice commits — a YAML file at `.grimoire/slices/`, carrying its nodes, its effort range, its governance evidence requirements, and its risk assessment.

The slice is what leaves the Grimoire and enters the world of execution. It is a specification — not code, not a plan, but a dependency-aware, governance-checked, effort-bounded description of what to build next.

-----

## The Return

You type `/grimoire-retrospective`.

The slice shipped. Now the agent asks: what actually happened? Actual effort per node, dependencies discovered during implementation, governance evidence that was needed but not anticipated. It computes the ratio — actual over estimated — and looks for patterns.

Compliance-tagged nodes consistently 1.5x harder than estimated. Integration points underestimated by 60%. Effort ranges too narrow — only a third of actuals fell within them. These are not failures. They are calibration data. The agent proposes tree updates: re-estimate sibling nodes, add discovered dependencies, create new wards for governance gaps that surfaced under implementation pressure.

The tree adjusts. Future slices inherit the correction. The specification learns from reality instead of drifting toward systematic dishonesty.

-----

## The Promise

Fifteen skills. One directory of YAML files. A pipeline that starts with "here is what I want to build" and ends with "here is a dependency-complete, governance-checked specification slice ready for implementation."

The skills do not replace thinking. They replace the blankness that precedes thinking — the empty `.grimoire/` directory, the first Ritual where the tree reveals capabilities you had not imagined, the governance tree that surfaces compliance requirements before they surface themselves as production incidents.

You open a terminal. You type `/grimoire`. The agent asks what you intend to build. You answer.

The tree begins to grow.
