# AI and trust boundaries

Tasco Map uses AI where language and multimodal interpretation are difficult to model exhaustively. It keeps evidence, eligibility, filtering, aggregation, and consequential actions under explicit application control.

## Where AI helps

### 1. Extracting facts from messy content

AI can help interpret text and images and propose structured values such as an item name, category, price, or dietary signal. The proposal remains linked to the source evidence and carries uncertainty when the content is incomplete or ambiguous.

### 2. Understanding natural-language requests

AI can help identify the user's intent and turn a request into structured concepts such as an item, budget, location, travel mode, or dietary requirement. The application validates the resulting state before retrieval.

### 3. Grounded explanations

AI can turn published results and evidence metadata into a concise explanation. The wording may be generated; the underlying claims must already exist in the published knowledge layer.

## What remains application-controlled

- area, source, time, and snapshot scope;
- evidence retention and provenance links;
- entity matching and conflict status;
- schema validation and publication checks;
- hard constraints and result exclusions;
- branch-level aggregation and map markers;
- freshness, unknown, and data-gap labels;
- route status and estimated-distance disclosure;
- permissions, write actions, and human review boundaries.

## What the assistant cannot do

The grounded assistant cannot:

- invent a place, item, price, opening time, dietary claim, or route fact;
- treat a missing field as proof that the real-world value is absent;
- bypass hard constraints because a result sounds relevant;
- access arbitrary sources outside the published evidence boundary;
- silently update the knowledge snapshot;
- approve a consequential business or operational action;
- cite evidence that is not present in the underlying records.

## Uncertainty is a product outcome

Useful outcomes include:

- the item is visible but the price is not verified;
- two source descriptions may refer to the same branch, but the match is unresolved;
- the source is stale or the observation window has expired;
- a user asks for a constraint the snapshot does not cover;
- the request is understood, but no verified result satisfies all hard requirements.

These states should be labeled and routed rather than silently converted into confidence.

## Evidence and privacy principles

The public architecture follows five practical principles:

1. **Bounded scope:** every result has an area and observation context.
2. **Traceable claims:** user-visible facts point back to evidence references.
3. **Minimal retention:** retain only the source material needed for the supported experience and its audit trail.
4. **Separated environments:** raw evidence and operational configuration do not belong in the public repository.
5. **Honest abstention:** when the evidence boundary cannot support an answer, the system explains the gap.

