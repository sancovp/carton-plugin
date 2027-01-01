---
name: model-anything-in-carton
description: "WHAT: putting any thing into a CartON as concepts: what it is, its parts, its state. WHEN: the person wants a project, a plan, a field, a set of people or a system kept in their CartON."
---

# Put a thing on the graph

Most things need the first two steps and no more.

1. **Look.** Is it there already, under this or another name? (`use-carton`)
2. **Say it.** One `add_concept` for the thing: `is_a` its kind, `part_of` what holds it, `instantiates` the pattern it realizes, `produces` what comes of it
   (an empty list where nothing does), and a description in a sentence or two. Each is drawn from this thing and no other.
3. **Fill the stubs that matter.** A concept you name and nobody has described stands there empty. Describe those the person will ask about, and name no others.
4. **Put state in properties.** What changes (a status, a due date, an order) goes into `set_properties`, never into the description, where it grows old unseen.
5. **Link the parts to each other**, with a relationship that says how: `depends_on`, `refines`, `contradicts`. Its meaning stands in its name.
6. **Gather it** in a collection (`build-and-activate-a-bundle`).

Then read one of them back with `get_concept`, and ask the graph one question the person would ask. If it can't answer, something stands in prose that
belongs in a relationship or a property.

**Name things so that they can be found:** the subject, not the day or the conversation. CartON writes every name as `Title_Case_With_Underscores`.

## Where a CartON checks what you write

Some CartONs ask SOMA, which knows kinds and what each requires. Its answer comes with the write. A kind that others are to be measured by is itself a concept
that `is_a` `System_Type`; declare one only where several things will claim it. `soma-help` reads the answer.

## Next

- which place a fact goes to → `carton-write-channels`
- one big text to take apart → `atomize-a-seed`
