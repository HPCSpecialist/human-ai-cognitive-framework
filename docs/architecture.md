# Initial architecture

## 1. Purpose

This document records the first architectural boundary for the Human-AI Cognitive Framework (HACF). It is intentionally small and provisional.

The system should preserve the distinction between:
- source material;
- claims extracted from source material;
- interpretations or hypotheses proposed by a person or AI;
- review decisions made by a human.

These must not be collapsed into one undifferentiated text field.

## 2. Processing flow

```text
Source document
    |
    v
Ingestion and text extraction
    |
    v
Candidate atomic claims
    |
    +---- source reference and supporting passage
    |
    v
Human/AI review
    |
    +---- supported
    +---- contradicted
    +---- uncertain
    +---- hypothesis
    |
    v
Concepts and relationships
    |
    v
Knowledge graph
```

## 3. Core entities

### Source

A document or other information source.

Initial fields:
- `source_id`
- `title`
- `source_type`
- `origin` (path, URL, DOI, or other identifier)
- `publication_date` (nullable)
- `retrieved_at`
- `content_hash` (when practical)

### Claim

A concise statement that can be reviewed independently.

Initial fields:
- `claim_id`
- `claim_text`
- `source_id`
- `source_location` (page, section, paragraph, or offset)
- `evidence_text`
- `extracted_at`
- `status`
- `reviewed_at` (nullable)
- `review_note` (nullable)

### Concept

A named concept or topic that may connect multiple claims.

Initial fields:
- `concept_id`
- `label`
- `description` (nullable)

### Relation

A typed relationship between concepts or claims.

Initial fields:
- `relation_id`
- `subject_id`
- `predicate`
- `object_id`
- `origin` (`human`, `ai`, or `imported`)
- `status`

## 4. Provenance and time

The system must distinguish at least three dates:
- **publication date:** when the source was published;
- **retrieval date:** when the system obtained the source;
- **review date:** when a person last checked the claim.

A claim extracted today from an old paper is not new knowledge merely because it was extracted today.

## 5. Validation boundary

The prototype will not claim to automatically prove truth.

It will support:
- checking whether the cited passage exists in the source;
- preserving the evidence used for a claim;
- identifying missing or conflicting evidence;
- recording human review decisions;
- flagging claims that may require an up-to-date source.

AI-generated confidence scores, if introduced later, must be stored separately from evidence and human review status.

## 6. Local-first constraints

The first version should run on a personal workstation with limited RAM and GPU memory.

Consequently:
- PDF extraction should work without a GPU;
- the database should be lightweight;
- model integration should be optional;
- large source files should not be committed to Git;
- generated data and private documents should remain outside the repository by default.

## 7. Open questions

These decisions are intentionally deferred:
- relational database schema versus graph database;
- embedding model and vector index;
- model provider interface;
- automatic contradiction detection;
- representation and lifecycle of conceptual spheres;
- synchronization and backup strategy.
