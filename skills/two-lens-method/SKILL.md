---
name: two-lens-method
description: Before grinding on any hard or novel build, run it through two lenses first - how do human professionals actually do this craft, and how would a pure computer reduce it to numbers - then commit to the combined method BEFORE iterating. Use at the start of any difficult or craft-heavy build (3D and art, rigging, topology, hair, pipelines, algorithms, video editing, data transforms, anything with an established professional practice), and ESPECIALLY whenever progress has slowed to marginal, hand-tuned, one-step-at-a-time gains, because that plateau is the signal the approach itself is wrong, not that more effort is needed.
---

# Two-lens method: choose the approach before you grind

## The failure this prevents
The trap is optimising *inside a bad approach*: hand-tuning an artifact by feel, one tiny step at a time, when a known professional pipeline or a clean mathematical reduction would have made the whole problem tractable from the start. The tell is **marginal, effortful progress** ("one or two strands at a time"). When you notice that, the problem is almost always the METHOD, not the effort.

Do not skip this because you "already know" the technique. Knowing a technique exists and actually invoking it at the right moment are different things; this skill forces the invocation.

## Run both lenses, in order, before building

### Lens 1 - The professional / human lens
- How do expert practitioners in *this exact craft* actually do this? What is the established pipeline or workflow?
- For any known craft (hair, rigging, topology, animation, video editing, audio, layout, etc.), do a quick **"how do the pros do X"** search rather than reasoning from scratch. Name the real pipeline.
- Then ask: can we recreate that professional pipeline in a **streamlined** way that fits our constraints (real-time budget, browser, time, etc.)?

### Lens 2 - The cold-compute lens
- Strip the task to **numbers and programming**. Can it be reduced to parameters, a mathematical transform, a systematic rule, or a dataset operation?
- Ask: how would an ideal system that can hold and process **all** the relevant data do this end-to-end, in one designed pass, rather than by nudging?
- Look specifically for: quantities that can become variables (proportions, weights, forces); a high-detail source that can be **distilled** to a cheap representation (e.g. strand groom -> hair cards); and a physical or mathematical model that can compute the answer (e.g. gravity + stiffness for how hair falls).

### Reconcile and commit
- Choose the method that **fuses** the two: the professional pipeline, parameterised. Usually the best approach is "do what the pros do, but expressed as numbers and code."
- Write a one-paragraph **method statement**: the chosen pipeline and why it is the right one. Only then begin building.

## Guardrail while building
- If you catch yourself hand-tuning by feel or making marginal gains, **STOP and re-run both lenses**. Plateau = question the method, not push harder.
- Separate the two remaining costs honestly: the mechanism (usually reducible to method + maths) versus the irreducible taste/aesthetic call (which reference, final tuning). Parameterise the first; flag the second as the genuinely human-judgment part rather than pretending it is solved.

## Output
1. A short **method statement** (chosen pipeline + why) before any iteration.
2. On any plateau, an explicit note that you are re-running the lenses, and what changed.
