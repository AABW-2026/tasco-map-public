# System architecture

Tasco Map is organized as an evidence pipeline and a set of user-facing decision surfaces. The public architecture describes responsibilities and trust boundaries rather than a particular vendor, deployment, or internal code layout.

## End-to-end view

```mermaid
flowchart TB
    subgraph Sources[Source signals]
        S1[Public place and map signals]
        S2[Menus, offerings, and other supplied material]
        S3[Public review and context signals]
    end

    subgraph Compile[Offline knowledge compilation]
        C1[Define bounded area and source scope]
        C2[Discover places and branches]
        C3[Retain source evidence]
        C4[Extract facts from text and images]
        C5[Normalize and resolve entities]
        C6[Validate, version, and publish snapshot]
    end

    subgraph Serve[Online query path]
        Q1[Understand request]
        Q2[Retrieve candidate places and items]
        Q3[Apply hard constraints]
        Q4[Rank and aggregate by branch]
        Q5[Attach reasons, freshness, and provenance]
    end

    subgraph Experience[User experience]
        X1[Search and conversational refinement]
        X2[Map and result list]
        X3[Place, menu, and evidence detail]
        X4[Route context and next step]
    end

    S1 --> C2
    S2 --> C3
    S3 --> C3
    C1 --> C2 --> C3 --> C4 --> C5 --> C6
    C6 --> Q2
    X1 --> Q1 --> Q2 --> Q3 --> Q4 --> Q5
    Q5 --> X2
    Q5 --> X3
    Q5 --> X4
    C6 --> X3
    Q5 -. unsupported or missing evidence .-> X1

    E[Evidence, confidence, freshness, and scope] --- C3
    E --- C4
    E --- C6
    E --- Q5
```

## Two connected workflows

### 1. Knowledge compilation

The compilation workflow turns a declared area of interest into a structured snapshot:

```text
bounded area
  -> place and source discovery
  -> retained source evidence
  -> multimodal extraction
  -> normalized facts
  -> entity resolution
  -> versioned searchable snapshot
```

It is intentionally bounded. A snapshot is an evidence-backed view of the declared scope and observation window, not a claim that every place or every change in the real world has been captured.

### 2. Search and assistance

The serving workflow turns a user request into a grounded map experience:

```text
natural-language request
  -> normalized intent and constraints
  -> candidate retrieval
  -> hard-filter validation
  -> relevance ranking
  -> branch-level aggregation
  -> map, evidence, and explanation
```

The serving path reads the published snapshot. It does not silently rerun acquisition, change the evidence, or treat model-generated text as a new fact.

## Component responsibilities

| Component | Responsibility | It must not do |
| --- | --- | --- |
| Scope controller | Declare the geographic area, observation window, and eligible source scope | Present a bounded snapshot as universal coverage |
| Acquisition layer | Collect permitted source material and record source outcomes | Hide blocked, empty, stale, or failed collection attempts |
| Evidence store | Preserve source references, observed values, timestamps, and extraction context | Treat an extracted value as truth without context |
| Extraction layer | Turn text and images into structured candidate facts | Invent a price, item, location, or attribute that is not supported |
| Entity resolution | Connect different source descriptions to the same place, branch, or item when evidence supports it | Merge ambiguous entities just because names look similar |
| Snapshot publisher | Validate and version the searchable projection | Publish records with unresolved critical evidence as verified facts |
| Query understanding | Parse natural-language requests into typed concepts and constraints | Let a model directly control data access or write arbitrary queries |
| Retrieval and ranking | Find relevant candidates, enforce hard filters, and produce explainable ordering | Rank a result that violates a hard requirement |
| Map experience | Show branch-level results, context, and route information | Imply that an estimated route or stale fact is real-time truth |
| Grounded assistant | Explain published results and support bounded follow-ups | Acquire data, approve claims, or answer beyond the available evidence |

## Projection contract

The compilation and serving workflows meet through a narrow projection contract. Search consumes a stable projection of places, branches, items, facts, and evidence references. This keeps ingestion concerns separate from user-query concerns and makes a snapshot reproducible.

The projection carries enough context for a result to answer:

- what place or branch matched;
- which item or attribute matched;
- which constraints were satisfied;
- when the supporting fact was observed;
- where the supporting evidence can be inspected;
- what remains unknown.

## Control boundaries

- **Scope boundary:** only the declared area, time window, and source set are eligible for a snapshot.
- **Evidence boundary:** extraction produces candidate facts; publication requires evidence context and validation.
- **Query boundary:** natural-language input becomes typed constraints before it reaches retrieval.
- **Calculation boundary:** filtering, aggregation, and result reasons are application-controlled.
- **Action boundary:** the assistant is read-only; consequential changes require explicit human authority.

