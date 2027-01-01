---
name: use-carton
description: "WHAT: what a CartON is, which of its tools does what, and how to find and write well. WHEN: starting work with the person's CartON, or unsure which CartON tool to call."
---

# Use a CartON

A CartON is one person's graph of **concepts**. Each concept has a **name**, a **description** that says one thing, **typed relationships** to other
concepts (`is_a`, `part_of`, `instantiates`, `produces` and any others) and **properties** that say how it stands now. What you write today is there
in the next conversation, so write what is worth finding again.

## Look first

| you have | call |
|---|---|
| a name | `get_concept` |
| a question in words | `chroma_query`. Some CartONs have no search by meaning and say so: that is no empty result. Use the next line instead |
| a piece of a name, a word of a description | `query_wiki_graph`: `MATCH (c:Wiki) WHERE toLower(c.n) CONTAINS 'tea' OR toLower(c.d) CONTAINS 'tea' RETURN c.n LIMIT 20` |
| a state, a status, a date | `query_by_properties` |
| a concept, and you want what is around it | `get_concept_network` |
| nothing but "lately" | `get_recent_concepts` |
| a subject worked on before | `list_collections`, then `activate_collection` |

Then read each concept you mean to rest on with `get_concept`. One marked ⛔ NO LONGER HOLDS is not built on: read what holds in its place. A long
answer comes in parts, and each names the call for the next.

## Write

- One thing said: `add_concept`. Several things of one moment: `add_observation_batch`.
- A state: `set_properties`. A concept that no longer holds: `mark_invalid`, the moment you see it, with why.
- Pages for people to read: `mind_palace`.
- A write is queued and lands about a second later. Read it by its exact name afterwards before you say it is there.
- **Say whose words they are.** Where a description is what the person said, or rests on it, give `text_said_by` in `properties`
  (`person:<name>` for their own words, `heard person:<name>` for yours about theirs). Otherwise it counts as yours.
- Every concept counts towards the CartON's limit, also one you only name in a relationship. Name few, and mean them.

Before you delete anything, say what it is and ask the person.

## Next

- which place a fact goes to → `carton-write-channels`
- something large to put there → `model-anything-in-carton`
- an answer you can't act on → `soma-help`, or `retry-a-failed-write`
