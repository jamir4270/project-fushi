# Architecture Decision Records

This log records what was decided in founding Project Fushi, what was rejected, and why. Records are append-only: to reverse a decision, add a new ADR that supersedes the old one.

All records below are dated **2026-12-07** with status **Accepted**. The project brief delegated these choices without an approval step.

| ADR | Decision |
|---|---|
| [001](#adr-001-repository-structure) | Brain–body split for the repository |
| [002](#adr-002-semantic-not-structural-blank-slate) | "Blank slate" means semantic, not structural |
| [003](#adr-003-intrinsic-objective) | Expected free energy with homeostatic preferences |
| [004](#adr-004-memory-design) | Raw append-only episodes, with a baseline sample |
| [005](#adr-005-one-way-expression-layer) | One-way expression layer |
| [006](#adr-006-literature-method-and-citation-verification) | Literature method and citation verification |
| [007](#adr-007-paper-format-and-publication) | Paper format and publication |

## ADR-001: Repository structure

### Context

The repository starts as a paper and is expected to become a Godot simulation with a Python agent. The research claim depends on one rule: the agent must learn nothing about the world except through its senses. A layout that lets the agent import simulator internals would quietly invalidate every result.

### Candidates

**A. Modular monorepo.** Organized by technology and deployable package.

```text
packages/godot-sim/   packages/fushi-core/   packages/shared/
apps/   tools/   docs/
```

**B. Brain–body split.** Organized by cognitive architecture.

```text
body/   interface/   brain/{inference,workspace,memory,expression}/
experiments/   paper/   docs/
```

**C. Research-first.** Organized by publication and experiment.

```text
papers/01-concept/   experiments/exp-001/   src/   notebooks/   data/
```

### Evaluation

Scores are judgments from 1 (weak) to 5 (strong), not measurements.

| Criterion | A. Monorepo | B. Brain–body | C. Research-first |
|---|:---:|:---:|:---:|
| Growth from paper to Godot + Python prototype | 5 | 4 | 2 |
| Separation of concerns | 3 | 5 | 2 |
| Makes sensory leakage visible | 2 | 5 | 1 |
| Reproducibility of experiments | 3 | 3 | 5 |
| Legible to a reader of the paper | 2 | 5 | 4 |
| Low overhead while there is no code | 2 | 4 | 4 |
| **Total** | **17** | **26** | **18** |

### Decision

Adopt **B**. Nothing but the contract in `interface/` may pass between `body/` and `brain/`. Each folder maps to a section of the paper.

### Why the others lost

- **A** is the strongest engineering layout, but its `shared/` package is the natural place for simulator knowledge to leak into the agent. Its tooling also pays off only with several deployables, and there are none yet.
- **C** is best for reproducing individual studies, but invites each experiment to carry its own copy of the agent, and nothing marks the brain–body boundary. Its best feature is kept as `experiments/`.

### Consequences

- A code review can spot a violation: any import from `body/` inside `brain/` is a bug. Folders alone do not enforce this, so add an automated check with the first code.
- Two runtimes need a transport between them. That choice is deferred until there is code.
- If the brain later needs several bodies, `body/` gains subfolders.

## ADR-002: Semantic, not structural, blank slate

**Context.** The brief calls for a true *tabula rasa*. Taken literally that is unattainable: a learner with no inductive bias cannot generalize, and animals are born with substantial structure (Zador 2019; Spelke and Kinzler 2007).

**Decision.** Define the blank slate as *semantic*. The agent has no labels, categories, object knowledge or world rules. It does have senses, motor primitives, a learning rule, a rule language and survival needs, and these must be declared.

**Rejected.** A literal blank slate (not defensible). Built-in core knowledge such as objects and number (makes it impossible to tell what was learned).

**Consequences.** Every prototype must publish an inventory of its priors. Claims of learning count only beyond that inventory.

## ADR-003: Intrinsic objective

**Context.** The agent needs a motive without a task reward.

**Decision.** Select actions by expected free energy, with preferences defined only over internal survival variables.

**Rejected.** Hand-designed reward (imports the designer's goals). Raw prediction error as curiosity (attracts the agent to unlearnable noise). Pure surprise minimization (invites the "dark room" objection).

**Consequences.** Survival set-points are still a designer's choice, and the paper says so. The status of expected free energy is contested (Millidge et al. 2021), so the evaluation includes an ablation of the epistemic term. A self-preservation drive is also a safety risk, so work stays in simulation with operator shutdown outside the agent's sensing and control.

## ADR-004: Memory design

**Context.** The brief specifies append-only storage of high-surprise episodes. Two problems follow. If episodes are stored as learned codes, they become unreadable when the encoder changes. If only surprising events are stored, the agent will overestimate how common they are.

**Decision.** Store raw sensory context, and recompute index keys during sleep. Alongside surprising episodes, keep a small random sample of ordinary ones with known sampling probability, so that frequencies can be corrected.

**Rejected.** Latent-only storage, surprise-only storage, and a single network trained online (overwrites old learning).

**Consequences.** Storage grows without bound, and retrieval can still fail even when nothing is overwritten. Both are named as open problems.

## ADR-005: One-way expression layer

**Context.** A pre-trained language model would bring in exactly the knowledge the agent is meant to lack.

**Decision.** Language output is optional and reads from the rule library only. It cannot write to memory, perception or policy. Every statement cites the rule behind it, and the agent otherwise says it does not know.

**Rejected.** A pre-trained model inside the cognitive loop, or free-form generation constrained only by prompting.

**Consequences.** Early speech will be sparse. That is the point.

## ADR-006: Literature method and citation verification

**Context.** Generated bibliographies often contain plausible but wrong references.

**Decision.** Use the ARS `deep-research` skill in literature-review mode as a narrative, non-systematic review. Its optional stop to ask which review form to use was skipped because the brief required no pauses.

**What was checked.** Titles, authors, years and venues of works with a DOI or arXiv identifier were checked against Crossref or DataCite; retraction flags were checked in OpenAlex for the DOI works. This caught one wrong DOI. Abstracts were consulted where available. Two pre-DOI-era or non-academic items (Baars 1988; Ōima 2016) were confirmed by web search.

**What was not checked.** Full texts were not read in this session. Before formal submission, a human should read each source against the sentence that cites it.

**Counter-evidence is included on purpose:** emergent world models in language models (Li et al. 2022), the mixed results for global workspace theory (Cogitate Consortium 2025), criticism of expected free energy, the dark room problem, and arguments for innateness.

## ADR-007: Paper format and publication

**Decision.**

- One self-contained `.tex` file with an inline bibliography. The PDF is tracked so that readers need no TeX installation.
- Public GitHub repository, as the brief directs. Commits use the account's GitHub no-reply address, so no personal email is published.
- The paper carries the GitHub handle as author and discloses AI assistance.
- Module folders hold `.gitkeep` files only. Stub code would imply design decisions that have not been made.

**Deferred.** License (until one is chosen, default copyright applies), continuous integration, and engine or library versions.
