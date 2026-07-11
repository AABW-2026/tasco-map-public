# Demo walkthrough

Use one continuous story: a person asks for a specific item, sees verified options on a map, inspects the evidence, and refines the request.

## 1. Start with the problem

Maps are good at showing where places are. They are less useful when the question is about what a place offers, whether a specific constraint is satisfied, or why a result should be trusted.

## 2. Ask a natural-language question

Example:

```text
phở gà under 80k within a short drive
```

Explain that the system parses the request into an item, a budget, and a distance/travel constraint. The user should be able to see or understand what the system heard.

## 3. Show the map and the list together

Point out three things:

- results are grouped by physical branch;
- the matched item is shown as part of the result reason;
- a result that cannot verify a hard requirement is excluded or labeled as a data gap.

This is the key product moment: the map is backed by a structured knowledge layer rather than only a place name and a pin.

## 4. Open a result

Show the detail view with:

- place and branch context;
- the matched item or offering;
- verified values and explicit unknowns;
- evidence reference and observation context;
- a concise explanation of why the result matched.

The strongest demo behavior is an honest unknown. If the snapshot cannot verify a requested value, it should say so rather than filling the gap with a plausible guess.

## 5. Refine the request

Follow up with something like:

```text
what about vegetarian options?
```

Show that the follow-up updates structured search state rather than relying on an unbounded transcript. The assistant reruns the same bounded search and preserves the evidence rules.

## 6. Explain the trust story

Use this short summary:

> AI helps interpret messy content and natural-language questions. The application owns evidence, hard constraints, ranking inputs, map aggregation, freshness, and abstention.

## 7. Close with the architecture

The public system story is:

```text
bounded area
  -> evidence collection
  -> multimodal extraction
  -> normalized facts
  -> searchable snapshot
  -> grounded map and assistant
```

The roadmap naturally follows from the same model: fresher snapshots, better conflict resolution, merchant corrections, richer route context, and expansion to additional place or offering types.

