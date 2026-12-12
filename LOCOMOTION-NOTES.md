# Locomotion Sim — Step 1

**Built:** September 2026
**File:** `locomotion-sim.html` (self-contained, canvas 2D, no dependencies)
**Status:** working. 400-generation test run verified headless.

Successor to the tissue/immunity project. Different exercise: two genomes at
two timescales — evolution builds the body, learning drives it.

---

## 1. Design decisions taken up front

| Decision | Choice | Why |
|---|---|---|
| Physical substrate | mass-spring soft body | bone vs muscle is not a declared type; a spring with actuation gain ≈ 0 *is* a bone, and mutation carries springs across that line in either direction. Generalizes to 3D by adding a z. |
| Learning | evolved network + evolved plasticity rules | the learning rule is itself a trait under selection, not an algorithm imposed from outside. A lineage can set η→0 and hardwire. |
| Selection | bait chasing, bait respawns on a random side | unbounded (more bait = more score, no ceiling — the step-5 failure mode), and turning matters from generation 1 even in one dimension. |
| Scope | 2D side view, 1D goal | 1D movement path as specified, but 2D physics, because a crawler needs something to push against. |

---

## 2. The genome

Fixed address space, slots active or not. **Inactive slots still carry and mutate
their genes**, so a structural mutation is a flag flip rather than an index
remap — and dormant genes drift and can be reactivated later. Junk DNA is a
feature, not an artifact.

- 12 node slots: position, mass, ground friction μ
- 24 spring slots: endpoints, stiffness k, damping, rest-length scale, **actuation gain a**
  - `|a| < 0.05` renders and reads as **bone**
  - `a < 0` contracts on positive drive, `a > 0` expands — both exist in living things and neither was privileged
- 8 hidden neurons + one motor neuron per spring slot
- Weight matrix `W`, inherited
- Per-neuron plasticity genes: η, A (Hebb), B (pre), C (post), D (homeostasis)

## 3. The controller

Sensors: bias, bait direction, bait proximity, COM velocity, ground-contact
fraction, last reward, and per-spring strain. Bait detection is given — per the
brief, detection is not being evolved.

**There is no CPG and no sine wave anywhere in the code.** Any rhythm has to be
constructed out of recurrence and proprioceptive strain feedback. This is the
single most load-bearing omission in the design.

Plasticity, applied every tick:

```
Δw = η · [ r · (A·pre·post + B·pre + C·post)  +  D · (W₀ − w) ]
```

`r` is approach velocity, spiked on capture. The `D` term is homeostasis — a
pull back toward the inherited weight. **This term was the difference between
plasticity being useless and plasticity working.** In the first version the
fourth term was a constant bias, which drove weights to saturation within a
few hundred ticks and made learning purely destructive; ablation showed
plasticity *costing* the champion ~33%. Replacing it with a return-to-genome
gain — evolvable, so a lineage may choose runaway Hebb (D=0), a springy
synapse (D>0), or instability (D<0) — flipped the result.

## 4. Evolution

Population 48. One lifetime = one evaluation. Tournament-3 selection, uniform
crossover (node slots inherited whole, weight matrix inherited by post-neuron
row — a neuron's whole dendritic tree), Gaussian mutation.

Two carry-over lessons from step 5 are implemented:

- **Fitness cannot saturate.** `eaten·40 + progress·3 − energy·w`. Bait respawns, so there is no ceiling.
- **No frozen elites.** The leader is copied forward unmutated but is **re-evaluated** every generation against a fresh random bait side. One lucky evaluation cannot become permanent.

## 5. Results from the verification run (400 generations, seed 777)

- Best fitness climbs 5 → ~860, no ceiling reached
- Morphology grows from 3–4 nodes to ~6 nodes / ~6 actuated springs
- **Mean η rises 0.030 → 0.043.** Plasticity is under positive selection — evolution is choosing to learn rather than to hardwire
- Ablation (6 matched worlds, learning rates forced to zero):
  - plastic: fit 224 ±143, 4.3 bait
  - ablated: fit 103 ±72, 2.5 bait
  - thirds of life, plastic 5.4 / 8.7 / 3.3 vs ablated 2.1 / 0.4 / −1.0 — the ablated organism degrades over its life, the plastic one improves in mid-life
- Novel-regime challenge: gravity ×1.4 barely hurts, fleeing bait is fine, but **bait 2.2× farther collapses it (224 → 10)**. The champion is fitted to a distance, not generally competent. That is a finding, and a target for the next step.

## 6. Bug worth remembering

Early runs produced organisms with detached nodes — a node stayed active after
all its springs were deactivated, sat on the ground as a free particle, and
still contributed mass to the centre of mass. Dead weight the organism could
not move and did not choose. `compile()` now drops any node not referenced by
an active spring. Watch for this class of bug in any slot-based genome: an
active flag is not the same as being part of the phenotype.

## 7. Assays built in

Designed alongside the world, per the standing constraint:

- **Ablate plasticity** — same genome, six matched worlds, η forced to zero. Reports Δ against run-to-run spread, so "no measurable effect" is a legitimate reported outcome rather than a narrated one.
- **Novel bait regime** — champion under bait distance ×2.2, fleeing bait, gravity ×1.4. Graceful degradation vs a cliff distinguishes a gait from a trick.
- **Dump champion** — readable genome: every node, every spring labelled BONE / CONTRA / EXPAND, and which neurons actually learn.

## 8. Next steps

1. **Fix the distance overfit.** Randomize bait distance per lifetime so the gait has to generalize.
2. **Turning.** Top-down or a second horizontal axis; the bait already respawns on either side, so the pressure exists — what is missing is a body that can steer rather than reverse.
3. **3D.** The physics is written with explicit x/y; a z component and an orbit camera is the whole change on the physics side. The genome and controller are dimension-agnostic already.
4. **Chase.** Bait drift is already a slider — raising it turns food into prey. A second population as prey would make it co-competitive and symmetric, which is the standing structural constraint.
5. **Open question:** does an organism evolved with plasticity *and then ablated* fail differently from one evolved without plasticity at all? That distinguishes "learning tunes a working gait" from "learning is load-bearing for the gait existing."

---

## Licence

This document is part of **Evolved Locomotion**, an artificial-life simulation.

Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
You are free to share and adapt it, for any purpose including commercially,
provided you give appropriate credit, link to the licence, and indicate if
changes were made.

Please credit as: **Evolved Locomotion — <ADD YOUR PROJECT URL HERE>**

The simulation source files (`locomotion-sim*.html`) are licensed separately,
under the MIT Licence. See `LICENSE.md`.
