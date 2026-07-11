# Tasco Map

Tasco Map is an evidence-first map intelligence concept for discovering places, understanding what they offer, and answering location-aware questions with traceable data.

This repository is the public architecture and approach overview for the hackathon project. It intentionally contains documentation only. The private implementation, source-specific acquisition logic, live credentials, raw evidence, customer configuration, and deployment details remain outside this repository.

## The idea in one sentence

Turn a bounded geographic area into a structured, searchable knowledge layer, then connect that layer to a map and a grounded assistant.

## System at a glance

```mermaid
flowchart LR
    A[Public place and menu signals] --> B[Bounded area and source scope]
    B --> C[Acquire and retain evidence]
    C --> D[Extract structured facts]
    D --> E[Resolve places, branches, and items]
    E --> F[Versioned knowledge snapshot]
    F --> G[Search and retrieval]
    F --> H[Grounded assistant]
    G --> I[Map and result experience]
    H --> I
    J[Evidence, freshness, and confidence] --- C
    J --- D
    J --- F
    J --- G
    J --- H
    I -. feedback and review .-> J
```

The system is deliberately hybrid:

- collection, validation, filtering, ranking signals, and map aggregation are application-controlled;
- AI helps with language-heavy work such as extracting facts from messy content and understanding natural-language requests;
- every user-visible claim is tied to a fact, evidence reference, freshness signal, or an explicit data gap;
- the assistant is bounded by the searchable knowledge layer and cannot create a place, dish, price, or route fact from thin air.

## What the system produces

| Output | What it means | Used by |
| --- | --- | --- |
| Place and branch record | A normalized map entity with a geographic identity | Map markers, search results |
| Menu or offering item | A structured item associated with a place and branch | Menu search, result details |
| Evidence reference | A pointer to the source material and the part that supports a fact | Provenance, review, disclosure |
| Knowledge snapshot | A versioned, bounded view of what was observed | Search, assistant, demo reproducibility |
| Search result | A place-level result with matched items, constraints, and reasons | Map and list experience |
| Data-gap explanation | An honest explanation when the snapshot cannot verify a request | User trust, next-step guidance |

## How a request works

1. A user asks a natural-language question such as `phở gà under 80k near me`.
2. The request is normalized into structured concepts such as item, budget, location, and distance.
3. Candidate places and items are retrieved from the bounded knowledge snapshot.
4. Hard constraints are applied before relevance ranking. Unknown values do not satisfy a hard requirement.
5. Results are aggregated by physical branch so the map does not show duplicate markers for multiple matching items.
6. The map, evidence, reasons, and freshness context are shown together. If the snapshot cannot verify the request, the system says so.

## Repository map

- [System architecture](docs/system-architecture.md) — responsibilities, boundaries, and end-to-end flow.
- [Activities and data products](docs/activities.md) — what each activity consumes, transforms, and produces.
- [Domain data model](docs/data-model.md) — the public vocabulary for places, items, facts, and evidence.
- [AI and trust boundaries](docs/ai-and-trust.md) — where AI helps and where the application remains authoritative.
- [Demo walkthrough](docs/demo-walkthrough.md) — a concise story for explaining the approach.
- [Standalone system diagram](assets/system-architecture.svg) — a presentation-friendly visual of the pipeline.

## Public boundary

This repository does not contain:

- private implementation code or internal module paths;
- raw menu photos, review text, or source-specific datasets;
- credentials, tokens, customer configuration, or infrastructure manifests;
- production URLs, database identifiers, or provider-specific operational details;
- claims of universal map coverage or real-time completeness.

The diagrams use neutral component names so the approach can be understood without exposing the details of any one deployment.

## Project status

This is a public architecture overview, not a runnable copy of the private service or a promise of a stable API. The implementation and the evidence snapshot evolve independently from this explanatory layer.

