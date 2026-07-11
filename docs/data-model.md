# Domain data model

The public vocabulary separates source evidence, real-world entities, observed facts, and user-facing results. That separation is what makes a map result explainable instead of merely plausible.

## Core entities

| Entity | Public definition | Why it exists |
| --- | --- | --- |
| Area of interest | A declared geographic boundary for one snapshot or user experience | Makes coverage and scope measurable |
| Place | A real-world venue or point of interest | Separates identity from any one source description |
| Branch | A physical location belonging to a place | Supports one marker per physical location |
| Item | A menu item, offering, or attribute associated with a place or branch | Makes the thing a user is asking for searchable |
| Source record | A source-owned page, image, listing, or supplied record | Preserves the original context |
| Evidence reference | A pointer to the source record and the relevant region, row, or excerpt | Makes a fact inspectable |
| Fact | A structured claim about a place, branch, or item, with observation context | Separates an observed value from a generated sentence |
| Snapshot | A versioned projection of facts available for search | Makes the demo and results reproducible |
| User request | A normalized set of concepts and constraints derived from a question | Keeps query understanding explicit |
| Search result | A branch-level match with matched items, reasons, and evidence context | Connects retrieval to the map experience |
| Data gap | A typed explanation for missing, stale, conflicting, or unsupported evidence | Makes abstention useful instead of mysterious |

## Why Place, Branch, and Item are separate

One brand or venue can have multiple branches. One branch can offer many items. One item can be described by multiple source records. Treating them as separate entities avoids duplicate map markers and preserves the reason a specific item matched.

```mermaid
flowchart LR
    SR[Source record] --> ER[Evidence reference]
    ER --> F[Observed fact]
    F --> P[Place]
    P --> B[Branch]
    B --> I[Item or offering]
    F --> S[Versioned snapshot]
    S --> R[Search result]
    R --> M[Map and detail view]
```

## Evidence lineage

Every user-visible claim should be traceable through a chain like this:

```text
map result or assistant explanation
  -> matched item or place fact
  -> evidence reference
  -> source record
  -> snapshot, scope, and observation time
```

The lineage supports four practical questions:

1. What exactly was observed?
2. When and within which area or snapshot was it observed?
3. Which evidence supports the claim?
4. What is still unknown or stale?

## Fact shape

A public fact can be thought of as:

```text
subject + predicate + value
  + observed_at
  + evidence_reference
  + confidence or status
  + extraction/version context
```

The exact storage schema is intentionally private. The important contract is that a value without context is not treated as a complete user-facing truth.

## Status vocabulary

- **Observed:** the value was found in retained source evidence.
- **Verified for display:** the value passed the publication checks for the active snapshot.
- **Unknown:** the snapshot does not contain enough evidence to assert the value.
- **Conflicting:** available evidence disagrees and needs a resolution rule or review.
- **Stale:** the value is outside the intended freshness window.
- **Data gap:** the system cannot answer the requested question from the current evidence boundary.

