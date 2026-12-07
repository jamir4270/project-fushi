# Project Fushi

**An embodied, memory-augmented active inference architecture for grounded experiential learning.**

[Read the paper (PDF)](paper/project_fushi.pdf) · [LaTeX source](paper/project_fushi.tex) · [Decision log](docs/DECISIONS.md)

> **Status:** concept and architecture only. There is no working agent yet and no experimental results. The module folders are empty placeholders.

## Where the name comes from

Fushi is the protagonist of Yoshitoki Ōima's manga *To Your Eternity*: a being that arrives knowing nothing about the world, and becomes someone only through what it touches, what hurts it, and what it remembers. This project asks whether an artificial agent could learn that way.

## Thesis

Most current AI learns from a vast record of other people's experience. Project Fushi proposes an agent that learns only from its own. It has a simulated body it must keep intact, receives no labels, and starts with no concepts. Four ideas carry the design:

| Idea | Role in the agent |
|---|---|
| **Embodiment and affordances** | A thing means what it does to the agent when the agent acts on it. |
| **Active inference and homeostasis** | Staying within viable bounds and resolving uncertainty replace a task reward. |
| **Global workspace** | Habits run cheaply. Costly deliberation starts only when prediction fails. |
| **Three-tier memory** | Append-only episodes, context-triggered retrieval, and offline "sleep" that compresses episodes into readable rules. |

The agent develops through four stages: **Recognize → Survive → Learn → Ideate**.

"Blank slate" here means *no semantic knowledge*. The agent still has built-in structure: senses, a learning rule, and survival needs. The paper explains why that distinction matters.

## Repository layout

The folders follow the paper's architecture: a brain and a body that meet only at a narrow interface. [ADR-001](docs/DECISIONS.md#adr-001-repository-structure) compares the alternatives.

```text
project-fushi/
├── body/                  Simulated world and the agent's body (Godot, planned)
├── interface/             The sensorimotor contract: all that crosses between body and brain
├── brain/                 The agent's cognition (Python, planned)
│   ├── inference/         Active inference core: prediction, surprise, action
│   ├── workspace/         Surprise-gated global workspace
│   ├── memory/
│   │   ├── episodic/      Tier 1: append-only episodes
│   │   ├── retrieval/     Tier 2: context-triggered local models
│   │   └── consolidation/ Tier 3: offline rule abstraction ("sleep")
│   └── expression/        Optional grounded language output
├── experiments/           Evaluation protocols and baselines
├── paper/                 Concept paper (.tex and .pdf)
└── docs/                  Decision log
```

## Rebuilding the paper

You need a TeX distribution with `pdflatex` (MiKTeX or TeX Live). The source is one self-contained file with no BibTeX step. Run this three times from the repository root so that cross-references settle:

```sh
pdflatex -interaction=nonstopmode -halt-on-error -output-directory=paper paper/project_fushi.tex
```

## AI assistance

The paper and this repository were drafted with Claude (Anthropic). [ADR-006](docs/DECISIONS.md#adr-006-literature-method-and-citation-verification) records how the references were checked, and what was not checked.
