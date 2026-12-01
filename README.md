# Human-AI Cognitive Framework

**An open-source research software project for human-AI knowledge collaboration.**

The Human-AI Cognitive Framework (HACF) explores how a human and an AI system can work together when their cognitive strengths and limitations differ.

The project starts from a practical distinction:

- **AI-assisted horizontal exploration:** searching across domains, extracting information, proposing relationships, and identifying gaps.
- **Human vertical exploration:** interpreting information through experience, context, judgment, and sustained understanding.

These terms are working metaphors for system design. They are not claims that AI systems possess human-like experience or that human cognition can be reduced to a simple geometric model.

## Project objective

Build a local-first tool that helps a person:

1. Capture information from documents and other sources.
2. Extract small, traceable knowledge claims.
3. connect claims to their original evidence.
4. Record when a claim was published, observed, or last checked.
5. Represent concepts and their relationships as a knowledge graph.
6. Review, correct, accept, reject, or connect AI-generated suggestions.
7. Preserve the difference between established information, unresolved claims, and hypotheses.

The system is intended to support human thinking, not replace human judgment.

## Initial scope

The first prototype will process a small collection of research documents and create traceable atomic claims.

For each claim, the design aims to preserve:

- claim text;
- source document and location within that source;
- publication date, when available;
- date of extraction;
- evidence or supporting passage;
- validation status;
- reviewer decision;
- links to related concepts or claims.

The initial validation states are:

| State | Meaning |
|---|---|
| `unreviewed` | Extracted or proposed; not yet checked |
| `supported` | Reviewed and supported by the recorded evidence |
| `contradicted` | Reviewed and contradicted by the recorded evidence |
| `uncertain` | Evidence is incomplete, ambiguous, or conflicting |
| `hypothesis` | A proposed interpretation or connection, not an established fact |

A status is not a numerical probability. The project will not treat an AI model's self-reported confidence as proof.

## Design principles

- **Traceability:** every extracted claim should lead back to its source.
- **Human review:** AI-generated claims and relationships remain reviewable.
- **Temporal awareness:** publication time and verification time are distinct.
- **Local-first:** the first prototype should run on an ordinary personal workstation.
- **Small components:** build and test one capability at a time.
- **Reproducibility:** record enough information to understand how an output was produced.
- **Explicit uncertainty:** missing evidence must remain visible rather than being silently filled in.
- **Incremental development:** a useful, limited prototype is preferable to an oversized unfinished system.

## Proposed architecture

```text
Documents and notes
        |
        v
Source ingestion
        |
        v
AI-assisted extraction
        |
        v
Atomic claims + evidence references
        |
        v
Validation and human review
        |
        v
Knowledge graph
        |
        v
Conceptual spheres and exploration interface
        |
        +------> corrections and new questions
                    |
                    +------> next AI-assisted cycle
```

The architecture is provisional and will evolve through implementation and evaluation.

## Initial technology direction

The first implementation is expected to use:

- Python;
- SQLite for structured local storage;
- NetworkX for an initial in-memory knowledge graph;
- PyMuPDF for PDF text extraction;
- an optional local or remote language model behind a replaceable interface.

No large model or GPU is required for the first milestone. The system should remain useful when no model is available, by allowing manual entry and review.

## Repository layout

```text
human-ai-cognitive-framework/
├── README.md
├── LICENSE
├── .gitignore
├── pyproject.toml
├── docs/
│   ├── architecture.md
│   └── roadmap.md
├── src/
│   └── hac_framework/
│       └── __init__.py
└── tests/
    └── README.md
```

## Current status

**Stage:** project definition and initial architecture.

This repository is an early research-software prototype. It does not yet provide a complete application, automated fact-checking, or guaranteed correctness.

## First milestone

The first working milestone is deliberately narrow:

> Given one PDF document, extract a small set of atomic claims, preserve the source location and supporting text for each claim, store them locally, and allow a human to review their status.

Success means that a reviewer can trace every stored claim back to the source document and distinguish extracted text from reviewed conclusions.

## Development approach

Work will proceed in small, testable increments. Each milestone should leave behind a runnable result, documentation, and a clear record of known limitations.

Contributions, issue reports, and design discussions are welcome. Early feedback is especially useful on data structures, provenance, validation workflow, and human review.

## License

This project is distributed under the Apache License 2.0. See [LICENSE](LICENSE).
