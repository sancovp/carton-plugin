---
name: carton-write-channels
description: "WHAT: the four places a fact can go on a CartON concept, and which read shows each. WHEN: about to write to a CartON, or something written does not show up where you look."
---

# Where a fact goes

- **Relationships hold what a thing is.** What kind it is, what it is part of, what it realizes, what comes of it. A fact that stands in prose alone is
  found by no question about structure.
- **Properties hold how it stands.** A status, an order, a date. A value is a text, a number, yes or no, or a flat list of these. `set_properties` writes
  at once, on a concept that exists.
- **The description says it in words.** One concept, one thing.
- **A whole document is split off.** `split_content_concept` keeps its text, word for word, as a concept beside the one it belongs to.

## Which read shows which

| written as | `get_concept` | `get_concept_network` | `query_wiki_graph` | `chroma_query`, where there is a search |
|---|---|---|---|---|
| description | yes | no | yes (`c.d`) | yes |
| properties | yes | no | yes, each by its name | no |
| relationships | yes | yes | yes | yes |
| split-off text | the relationship alone | yes, as a neighbour | yes, through the relationship | yes, as a concept of its own |

No one read shows everything. Before you say that a fact isn't there, ask whether the read you used can see where it was written.

## One law

**A particular thing points at another particular thing, never at a kind as if it owned it.** "Task_List has_part Task" is true of the kinds.
"My_Project has Task_List" is not: the project has one certain list. Make that one (`My_Project_Tasks`, which `instantiates` `Task_List`) and point at it.
Otherwise every project hangs on the one word, and it comes to mean nothing.

`is_a` and `instantiates` are where a kind belongs.

## Before you write

1. Is it what the thing is, or how it stands now? A relationship, or a property.
2. Is each field drawn from this very concept? The same `is_a` and `domain` on everything tells nobody anything.
3. Do the concepts you name exist? One that doesn't is made as an empty stub. Describe it, or name another.

## Next

- the concept already says something → `edit-strings-in-carton`
- a thing with many parts → `model-anything-in-carton`
