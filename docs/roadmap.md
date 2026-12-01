# Roadmap

This roadmap describes milestones, not deadlines. A milestone is complete when its acceptance criteria are met.

## M0 — Repository and project definition

- [x] Define project objective.
- [x] Record initial architecture.
- [x] Record initial scope and limitations.
- [ ] Create public repository.
- [ ] Review repository contents before first public push.

**Acceptance criteria:** a visitor can understand the problem, intended workflow, current limitations, and first milestone from the repository.

## M1 — Source and claim data model

- [ ] Define Python data structures for `Source` and `Claim`.
- [ ] Define controlled validation statuses.
- [ ] Store and retrieve records in SQLite.
- [ ] Add unit tests for required fields and relationships.

**Acceptance criteria:** a source and its claims can be stored, retrieved, and linked without losing provenance.

## M2 — Single-document ingestion

- [ ] Read text from one PDF.
- [ ] Preserve page numbers.
- [ ] Create a source record.
- [ ] Support manual claim entry before adding AI extraction.

**Acceptance criteria:** a claim can be traced to a specific page and supporting passage in the input PDF.

## M3 — AI-assisted extraction

- [ ] Define a replaceable model interface.
- [ ] Extract candidate atomic claims.
- [ ] Store model/provider and extraction metadata.
- [ ] Keep extracted claims in `unreviewed` status.

**Acceptance criteria:** model output is stored as a proposal and is never silently treated as verified knowledge.

## M4 — Human review

- [ ] Review a claim.
- [ ] Mark it supported, contradicted, uncertain, or hypothesis.
- [ ] Record reviewer note and review date.
- [ ] Preserve review history.

**Acceptance criteria:** a human can review and correct model output without losing its original provenance.

## M5 — Initial knowledge graph

- [ ] Represent concepts as nodes.
- [ ] Represent typed relationships as edges.
- [ ] Record whether a relationship was proposed by AI or added by a human.
- [ ] Visualize a small graph.

**Acceptance criteria:** a user can inspect why two concepts are connected and where the relationship came from.

## Deferred

The following are explicitly outside the first prototype:
- autonomous agents;
- model fine-tuning;
- multi-user collaboration;
- cloud hosting;
- complex web interface;
- automatic claims of factual certainty.
