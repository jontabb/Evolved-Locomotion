# Locomotion Sim — Step 3: metabolism ("consume or perish")

**Built:** September 2026
**File:** `locomotion-sim-3d-eco.html` — forked from `locomotion-sim-3d.html`, which is
kept intact as the assay bench.
**Status:** working. Cost of transport falls 6× under selection. Populations are not
yet self-sustaining — see §4.

---

## 1. The change

Energy stops being a penalty subtracted from fitness and becomes **a budget that kills
you**. The fitness expression now contains no energy term at all:

```
fitness = eaten·40 + progress·3        (previously … − energy·w)
```

Starving is punished by the organism ceasing to score, not by an arithmetic deduction.
That is the whole point — it is a selection property rather than a term I chose.

### Work is now real

The old cost was `Σ |L_target − L_rest| × k`: a static penalty on how far each muscle
was *commanded* from rest. It charged nothing for velocity, nothing for accelerating a
mass, nothing for work against the ground. Replaced by two physical terms:

- **Actuator work** — `|F_elastic| × |ΔL_target|`, force times the distance the muscle command moves under load. Shortening hard against tension is expensive; holding a command steady is not.
- **Damping dissipation** — `c·v_rel²·dt` per spring, genuine viscous loss to heat. This is the term that prices flailing, because it scales with the square of how fast the body is thrashing.

Plus a **basal drain** proportional to total body mass, paid whether the organism moves
or not.

Starting reserves also scale with mass (`E0 = startE × mass`), so size is not penalised
at birth or at rest — only when it does work. A heavy body and a light body starve at the
same time if both sit still. Every cost of being large now comes from actually moving
the mass, which is the honest version.

### Lifespan is an outcome

The lifetime slider is gone. A generation ends when **the last organism starves**, with a
high cap as a safety rail for a lineage that has learned to feed itself indefinitely.
Prey credit the budget. Death at zero.

`dead` was overloaded — it meant both "blew up numerically" and "no longer simulating."
Split into `dead` and `exploded`, because starving must not be scored as failure. It is
just the clock running out.

---

## 2. The first tuning failed, and the failure was informative

First run at food value 160, work cost 0.02: **300 generations, zero captures, best
fitness plateaued at 59.** Mean lifespan 14.8 s against a sedentary baseline of 28.6 s —
organisms were burning reserves on movement and never recouping it.

The champion travelled 12 units per life at a cost of transport of 48.3. Reaching prey
3.5 units away therefore cost ~170 energy against a food value of 160. **Hunting was a
net loss**, so nothing could bootstrap: the only viable strategy was stillness, and
stillness scores zero.

The fix was to make one capture worth enough life to pay for the hunt that got it — food
value 350, work cost 0.012. This is the same class of problem as the inverted progress
gradient in step 2: the world was fine, the *payoff structure* made the target
unreachable.

---

## 3. Result — efficiency evolves, and it is measurable

800 generations, population 40, flat ground.

**Cost of transport** (energy per unit distance), the standard biomechanics efficiency
measure, now computable because work is physical:

| stage | cost of transport |
|---|---|
| random genomes | 48.3 |
| generation 450 | 11.8 |
| generation 800 | **7.8** |

**A 6× improvement in locomotor efficiency under selection.** The previous energy model
could not express this quantity at all.

**Mean lifespan traces a V** — 23.1 s at the start, down to 9.7 s, back up to 26.8 s:

```
23.1 → 10.7 → 9.7 → 18.1 → 20.1 → 18.6 → 21.9 → 26.8 → 25.7 → 23.1
```

Read as three phases. Initial bodies barely move and coast on birth reserves. Then
locomotion evolves and *costs them half their lifespan*. Then efficiency and feeding
evolve and pay it back. The dip is the price of learning to move, and it is visible in
the data rather than inferred.

---

## 4. What is not yet true

**The population is not self-sustaining.** The champion lives 24.8–27.1 s against a
sedentary baseline of 28.6 s, taking 0.83–1.0 prey per life. It is still running on the
reserves it was born with. "Consume or perish" is implemented; "consume enough to
persist" is not yet achieved.

The honest reading of where the efficiency went: the champion travels **45–49 units per
life**. Evolution spent its 6× efficiency gain on *range*, not on longevity — it moves
much farther for the same energy rather than surviving longer on less. That is a real
finding and a very biological one, but it means the metabolic loop has not closed.

Ways to close it, in the order I would try them:

1. **More generations.** Feeding was still improving at 800 and this regime is harsher than step 2's, which needed ~700 to find turning at all.
2. **Denser prey.** Prey distance 3.5 with one target at a time makes foraging expensive by construction. Several prey present at once would raise encounter rate without changing any cost.
3. **Higher food value.** The bluntest lever, and the least interesting — it buys the result rather than evolving it.

The success criterion to watch is single and unambiguous: **mean lifespan exceeding the
sedentary baseline**, printed next to it in the dump so it cannot be fudged.

---

## 5. Instrumentation added

- Energy reserve bar on the champion view, with a tick at the birth level, so the ledger is visible while watching rather than only in a chart.
- Mean lifespan and alive-count in the metrics panel; a lifespan trajectory chart.
- Cost of transport, distance, work spent and lifespan in the champion dump, printed alongside the sedentary baseline for comparison.
- Champion tag shows energy as a percentage of birth reserves, or `STARVED`.

---

## 6. Next

Stage 2 is the continuous ecology: no generations, overlapping lifespans, reproduction on
energy surplus, **mating requiring two organisms to meet**, prey as organisms from the
same genome, and a closed matter loop so nothing is created. This step deliberately did
not go there, because every assay — bearing sweep, ablation, decerebration — depends on
isolating one organism in a controlled world, and those assays have caught four wrong
conclusions on this project so far.

Before that: this fork should be checked against the flat/terrain and simplicity results
from step 2, all of which were collected in a world where mass was free and work was
mispriced. **Every morphology conclusion in section 6 of the step-2 notes is now
provisional** — a principled cost for moving mass is exactly the pressure that was
missing when body size was found to be a readout of evaluation noise.


---

## 7. Graduation — the preschool/ecosystem pipeline

The proposal that shaped this step: rather than rebuilding the current simulation
into an ecosystem,
keep it as a **preschool**. Organisms that prove they can sustain themselves have
their genomes exported to a graduate pool; once the pool reaches quorum, those
genomes found the ecosystem.

This is a founder population — selection at a gate, then expansion — and it is a
better architecture than converting the sim. The preschool keeps generations,
controlled evaluation and every assay. The ecosystem starts from a population that
already demonstrably works. And the graduation criterion is a *specification* rather
than a scalar, which `eaten·40 + progress·3` never was.

### The gate

**Did not starve.** Reached the lifetime cap alive in 3 of 5 independent worlds.

No formula, nothing to maximise, nothing to game. Given a cap comfortably beyond the
sedentary baseline, the only way to pass is to feed yourself. Certification is per
genome over several worlds because a single life is far too noisy to certify
anything — we measured a champion at 66 ± 40.

The **lifetime cap is therefore the difficulty dial**. At 40 s against a 28.6 s
sedentary baseline, passing requires roughly doubling your lifespan by eating.

### The finding: the preschool idea applies one level lower

The metabolic sim could not bootstrap from scratch. The ledger said why: **work is
65% of total burn, and the champion ate nothing in four trials out of five.** Not an
economics problem to be tuned away — hunting itself was unreliable, because
organisms died before reaching anything.

So the same trick was applied one stage down: evolve hunting *without* metabolic
cost in the step-2 sim, then transfer into the metabolic world.

| | mean lifespan | prey/life | gate |
|---|---|---|---|
| hunters on arrival (evolved with no metabolic cost) | **2.1 s** | 0.2 | **0/5** |
| after 500 generations of metabolic selection | **40.0 s** (the cap) | 11.6 | **5/5** |

Hunters evolved where movement was free are **catastrophically uneconomical** — they
last two seconds. They thrash, because thrashing cost nothing where they came from.
But metabolic selection fixes that fast, and it cannot build the hunting from
nothing. Learning to hunt and learning to hunt economically are two different
problems, and stacking them in one search is too hard.

**Quorum of 40 graduates was reached 82 generations after transfer.**

The curriculum is therefore three stages, each feeding the next through the same
genome file format:

1. **step-2 sim** — learn to hunt, with no metabolic cost
2. **metabolic sim** — learn to hunt economically enough to sustain yourself; graduate
3. **ecosystem** — shared world, competition, mating

### Supporting changes

- **Prey are now a scattered field** (default 5 present at once) rather than one target at a time. The organism senses whichever is nearest; nothing chooses for it. This raises encounter rate without changing any cost.
- **Each prey item carries its own closest-approach record.** The first multi-prey version kept one shared record and reset it whenever the nearest prey changed identity — which, with a scattered field, is constantly. That erased the shaping signal and the population got measurably *worse*. Per-item records fixed it.
- **Cross-build transfer works.** A save from the non-metabolic sim loads here: unknown settings are filtered out rather than blindly assigned, and missing statistics are padded so charts stay aligned.
- Work cost default lowered to 0.008 and the cap to 2400 ticks (40 s).

### Two bugs found by running it

- **Graduation certified nothing, ever.** `considerGraduates()` ran at the end of the generation step, *after* the population had been replaced — so every body it inspected had a lifespan of zero. Moved to the top of the function, before replacement.
- **Lifespan readout crashed on older files.** A population saved by an earlier build carries no lifespan history, and the readout indexed it using the length of a different series.

### Next

Collect founders from several seeds before building the ecosystem. The replication in
step 2 showed this simulation is genuinely bimodal — some seeds produce small
competent bodies, some large clumsy ones — and a founder pool spanning both is far
more interesting than forty variations on one lineage. Restart with a new seed,
import the previous graduates file, export the merged pool, repeat.


---

## 8. Auditing the first graduating classes — and a vacuous gate

Seven independent exports, **153 unique graduates, zero overlap between files**, from
4 seeds and 8 distinct world configurations. Rather than pooling seeds under fixed
conditions, the runs varied the *environment*: terrain roughness 0 and 0.6, basal
drain 3.5–8.5, work cost 0.006–0.072 (a 12× range), food value 350–900, prey speed
0.25–0.8, lifetime cap 40–83 s.

### 40 of the 153 were certified by a gate that proves nothing

The gate is "reached the lifetime cap alive." That only tests self-sufficiency when
the cap exceeds what an organism survives on birth reserves alone. Auditing each
world's cap against its own sedentary baseline:

| cap | sedentary | ratio | rough | basal | work | n | ate zero | mean eaten | mean nodes |
|---|---|---|---|---|---|---|---|---|---|
| 40 s | 51.4 s | **0.78** | 0 | 3.50 | 0.008 | 39 | **13** | 0.21 | 4.8 |
| 40 s | 48.6 s | **0.82** | 0 | 3.50 | 0.008 | 1 | **1** | 0.00 | 6.0 |
| 83 s | 21.2 s | 3.94 | 0.6 | 8.50 | 0.072 | 35 | 0 | 5.50 | 3.0 |
| 57 s | 37.9 s | 1.50 | 0.6 | 4.75 | 0.012 | 24 | 0 | 1.23 | 2.0 |
| 57 s | 37.9 s | 1.50 | 0.6 | 4.75 | 0.006 | 21 | 0 | 2.08 | 2.2 |
| 40 s | 27.7 s | 1.44 | 0.6 | 6.50 | 0.052 | 14 | 0 | 3.01 | 3.0 |
| 40 s | 27.7 s | 1.44 | 0.6 | 6.50 | 0.026 | 11 | 0 | 2.13 | 3.0 |
| 40 s | 21.2 s | 1.89 | 0.6 | 8.50 | 0.072 | 8 | 0 | 2.48 | 3.0 |

In the two flat, low-basal worlds a motionless body survives 48–51 s on its reserves
while the cap ends the life at 40 s. **Reaching the cap there required no feeding at
all**, and 14 of those 40 graduates ate literally zero prey.

This is a design fault in the gate, not in the runs. "Did not starve" is only a
specification when starving is possible within the window. The export already
recorded both numbers, so it was auditable after the fact — but nothing warned at the
time.

**Fixed:** the simulation now refuses to certify anything when the cap is not at
least 1.15× the sedentary baseline, and the graduation panel says so in red with the
cap needed. When the gate *is* valid it prints the ratio, so the difficulty of a
certification is visible while it is being earned. `gateRatio` is now written into
every export.

### The 113 valid graduates

Clean, and the strictness shows:

- **Not one ate zero prey.** Mean 3.10 prey per life, mean lifespan 47.6 s.
- The hardest world — cap 83 s against a 21.2 s sedentary baseline, a **3.94× ratio**, on rough terrain with the highest basal drain and highest work cost — produced 35 graduates averaging 5.5 prey. Those are the elite of the pool: mass 1.4–1.9, friction spreads of 70–160×, three nodes and two muscles.

### The uncomfortable part

Among the 113 valid graduates, node counts are **only 2 or 3** — 41 two-node
one-spring jumpers and 72 three-node bodies. Every 4-, 5- and 6-node graduate came
from a vacuous world.

So pricing mass did not relieve the simplicity attractor. It **tightened** it. The
step-3 notes speculated that a principled cost for moving mass was "exactly the
pressure that was missing" when body size looked like a readout of evaluation noise —
the data says that pressure pushes the other way. Under a real metabolic gate,
nothing larger than three nodes has yet certified.

That matters for the founding population. The observed menagerie — sessile flailers,
jumpers, the rare true walker — is not what is in this pool. The pool is jumpers and
tripods.

### What to do before founding the ecosystem

1. **Re-certify the 40** under a valid gate rather than discarding them. They are the only large-bodied candidates, and some may pass honestly once the cap clears the baseline.
2. **Classify the 113 behaviourally** before choosing founders. Node count is not strategy: a three-node body from the 8.5-basal/0.072-work world is a very different animal from a three-node body out of the 4.75/0.006 world, and the pool spans six genuinely different metabolic regimes.
3. Only then choose founders — by strategy, not by score.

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
