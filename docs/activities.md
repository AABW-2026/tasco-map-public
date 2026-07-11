# Activities and data products

Each activity has a clear input, transformation, and output. This makes the system easier to explain, test, and improve without collapsing collection, interpretation, and user experience into one opaque model call.

## Activity 1 — Define the area and scope

**Purpose:** Decide what geographic area, observation window, source set, and coverage expectations apply to a knowledge snapshot.

**Consumes:** An area of interest, source policy, observation window, and versioned run configuration.

**Produces:** A scope record that can be attached to every downstream artifact.

**Boundary:** A scope is explicit. The system does not imply complete city-wide coverage, popularity, or real-time freshness from a bounded run.

## Activity 2 — Discover places and branches

**Purpose:** Build the initial set of candidate places and physical branches inside the declared area.

**Consumes:** Approved source signals and the active scope.

**Produces:** Candidate place records, branch locations, source references, and discovery outcomes.

**Boundary:** Discovery is a recall step. A discovered place is not automatically verified, open, recommended, or complete.

## Activity 3 — Retain source evidence

**Purpose:** Keep enough source context to inspect and support extracted facts later.

**Consumes:** Permitted source pages, images, listings, menus, reviews, or supplied material.

**Produces:** Evidence references, retrieval timestamps, source context, content identity, and retention status.

**Boundary:** The public repository carries no raw source material. Retained evidence remains governed by the source, permission, and privacy policy of the actual deployment.

## Activity 4 — Extract structured facts

**Purpose:** Turn messy text and images into candidate facts such as offerings, prices, categories, dietary signals, and place context.

**Consumes:** Retained evidence and extraction instructions.

**Produces:** Candidate facts with value, evidence locator, observation time, extraction version, and uncertainty.

**Boundary:** AI may interpret content, but it cannot fill missing values or promote an unsupported guess to a verified fact.

## Activity 5 — Normalize and resolve entities

**Purpose:** Make differently written source records comparable and connect them to a stable place, branch, or item identity when justified.

**Consumes:** Candidate facts, source metadata, names, addresses, coordinates, and supporting context.

**Produces:** Normalized place, branch, and item records plus links from each record back to its supporting evidence.

**Boundary:** Normalization improves consistency; it does not remove ambiguity. Conflicts and unresolved matches stay visible.

## Activity 6 — Publish a knowledge snapshot

**Purpose:** Create a versioned, searchable projection from validated facts.

**Consumes:** Normalized entities, facts, evidence references, and quality checks.

**Produces:** A snapshot containing searchable place and item documents, freshness metadata, provenance links, and known data gaps.

**Boundary:** Search indexes are projections, not replacements for the evidence layer. A later snapshot does not erase the meaning of an earlier observation.

## Activity 7 — Understand a user request

**Purpose:** Convert a natural-language request into typed search concepts.

**Consumes:** User text, optional conversation state, and location or travel context supplied by the experience.

**Produces:** A normalized request with item, cuisine, dietary, price, distance, rating, time, and other supported constraints.

**Boundary:** The system shows or records what it understood. Ambiguous or unsupported concepts should be treated as unknown or clarified, not silently assumed.

## Activity 8 — Retrieve, filter, and rank

**Purpose:** Return relevant place-level results that satisfy hard requirements.

**Consumes:** The normalized request and the published knowledge snapshot.

**Produces:** Candidate matches, exclusions, result ordering, matched items, and deterministic reasons.

**Boundary:** Hard constraints are evaluated before ranking. A result that is semantically close but violates the requested budget, distance, time, or dietary requirement is not a correct result.

## Activity 9 — Explain and disclose

**Purpose:** Make each result understandable and honest about evidence quality.

**Consumes:** Ranked results, matched facts, evidence references, freshness metadata, and data-gap reasons.

**Produces:** Result explanations, evidence disclosures, unknown states, and abstentions where the snapshot cannot verify the request.

**Boundary:** A concise explanation may be generated, but the underlying claim must come from published records. The system must not turn “not verified in this snapshot” into “does not exist.”

## Activity 10 — Project onto the map and support follow-ups

**Purpose:** Let a person move from an answer to a place, menu, evidence view, route context, or refined question.

**Consumes:** Place-level results, branch coordinates, selected result, and the current query state.

**Produces:** Map markers, detail views, route context, structured follow-up state, and a reproducible demo path.

**Boundary:** A map marker represents a physical branch, not every matching item. Estimated route information is labeled as estimated when network routing is unavailable.

## Data-product chain

```text
scope record
  -> discovery outcomes
  -> retained evidence
  -> candidate facts
  -> normalized entities
  -> versioned knowledge snapshot
  -> normalized user request
  -> filtered and ranked results
  -> map, evidence, and grounded explanation
```

