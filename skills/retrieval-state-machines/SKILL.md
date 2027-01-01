---
name: retrieval-state-machines
description: "WHAT: a CartON concept that, once read, asks for certain next steps in an order. WHEN: the person wants whoever reads a concept to do something next, every time."
---

# A concept that asks for the next step

`create_branching_sm` hangs machines on a concept. Whoever reads the concept gets its text, and then what the next call has to be.

**It holds only where whoever runs the CartON switched this on.** It is off at first, and off in a hosted CartON reached by a connector: there the machines are
kept and hold nobody. Say so to the person before you make one. Where it is off, write the next step into the concept's description instead, and it is read.

## Make one

Two machines, in this order:

1. one that shows: a single step, `required_pattern` null, its `text` what comes
2. one that holds: its steps, each with
   - `text`: what the reader is to do, as an order
   - `required_pattern`: a regular expression the next call must match, its tool's name and arguments together, such as `get_concept.*Oven`
   - `branches`: the steps that may follow, each `{"to": <step id>, "required_pattern": …, "weight": 1.0}`; an empty list ends it

`domain`, `subdomain` and `personal_domain` are asked for. Names of steps are names of concepts: give each its own.

Read the answer: `left_out` names each branch that leads to no step. Then read the concept: where it holds, the answer ends with `REQUIRED NEXT`.

Keep the pattern wide enough that a right call passes. One that matches nothing holds the reader fast.
