# Evolved locomotion — project handoff

A briefing for someone picking this up cold. Written September 2026; step 4 added 18 September.

---

## 1. What this is

An artificial-life project evolving locomotion from primitives. Creatures are point
masses joined by springs, driven by a small evolved nervous system, selected to chase
food. Everything is a single self-contained HTML file — canvas 2D, typed arrays, no
dependencies, runs in a browser at laptop scale.

**The design bar, which governs every decision.** It comes from a 1990s thesis
project by this project's author: a virus and a host in a toroidal world with limited
resources, where each organism had a genome of simple instructions. No immune system
was defined anywhere in that code, yet host defence and viral evasion *emerged* from
the resource rules alone. The standing rule since: **encoding a mechanism directly
forecloses discovering it.** Primitives must be general enough that strategies are
found rather than implied.

Stated priority order: surprising emergent strategies > visually watchable > fun
engineering > biologically defensible.

**What is given:** point masses, springs, gravity, Coulomb friction, tanh neurons, a
synapse, one scalar reward, and the ability to sense where food is (a deliberate
concession — evolving perception was out of scope).

**What is not given, and is found instead:** body plan; which springs end up as bone
and which as muscle (the same object with an actuation-gain dial, and mutation
crosses it both ways); gait; *rhythm* — there is no CPG, oscillator or sine wave
anywhere, so any periodicity must be built from recurrence and proprioception;
steering, with no compass and no defined front; whether to learn at all; and whether
control ends up central or peripheral.

---

## 2. Files

All in the project's working folder, mirrored into the Claude project.

| File | What it is |
|---|---|
| `locomotion-sim.html` | **Step 1.** 2D side view, 1D goal. Historical; superseded. |
| `locomotion-sim-3d.html` | **Step 2.** 3D, load-dependent friction, prey, two-level nervous system. **Kept deliberately as the assay bench** — bearing sweep, plasticity ablation, decerebration all live here and require an isolated organism in a controlled world. |
| `locomotion-sim-3d-eco.html` | **Step 3.** Fork of step 2 adding metabolism, terrain, and the graduation pipeline. Kept intact as the step-3 reference. |
| `locomotion-sim-3d-eco2.html` | **Step 4.** Fork of step 3. Eating with a node, prey at height, prey spawned from the body's edge, allometry dials, Drake's-rule mutation and budding — all switchable, defaults set by experiment. **The active file.** |
| `LOCOMOTION-NOTES.md` | Step 1 record. |
| `LOCOMOTION-NOTES-STEP2.md` | Step 2 record, §1–9. The most substantive document — includes the replication study and four corrected mistakes. |
| `LOCOMOTION-NOTES-STEP3.md` | Step 3 record, §1–8. Metabolism, the curriculum discovery, the graduate audit. |
| `LOCOMOTION-NOTES-STEP4.md` | Step 4 record. The simplicity-attractor diagnosis, the transfer experiments behind it, and the net exploit that nearly went unnoticed. |
| `VIEWERS-GUIDE.md` | Plain-English guide to the visualisation — colours, what a spring is, what's declared vs found. |
| `Graduating classes/*.json` | 7 exports, 153 unique certified genomes. See §5. |
| `ImmuneSystem/DESIGN-NOTES.md` | The **previous** project (tissue/immunity sim, 5 steps). Its §4–5 state the critique that launched this one and are worth reading for the philosophy. |

---

## 3. Architecture in brief

**Genome.** Fixed address space: 12 node slots, 24 spring slots. Inactive slots still
carry and mutate their genes, so structural mutation is a flag flip and dormant
variation accumulates. Nodes have mass and a Coulomb friction coefficient. Springs
have stiffness, damping, rest-length scale, and **actuation gain** — gain ≈ 0 means
bone, nonzero means muscle.

**Nervous system, two levels with restricted connectivity.** Each spring has a *local*
interneuron seeing only its own patch (own strain, own prey-alignment, ground contact
at its two endpoints, reward, efference copy) plus descending signals. A pool of 8
hidden "brain" neurons sees **no raw receptors at all** — only local activations
ascending, plus global interoceptive channels — and sends descending drive back.
Motor neurons per spring. This makes decerebration a real experiment.

**No body frame.** Direction to prey is sensed *per spring*, as the alignment between
that spring's own axis and the bearing to the prey. Frame-free, purely local,
intrinsic. Nothing decides which end is the front.

**Two timescales.** Evolution changes the genome. Within-life plasticity modifies a
private copy of the weights via an evolved five-gene rule per neuron (rate, Hebbian,
pre, post, homeostatic-pull-toward-inherited-value). Learned weights are **never**
written back — Baldwin, not Lamarck. Verified empirically.

**Metabolism (step 3).** Energy is a budget, not a fitness penalty. Debited by real
actuator work (force × change in commanded length) and damping dissipation, plus
basal drain proportional to mass. Prey credit it. Zero means death. The fitness
expression contains no energy term at all.

---

## 4. Established results

- **Turning is emergent.** Bearing sweep 12/12 with the two-level architecture (10/12 with the earlier flat one).
- **Plasticity carries real load.** Ablation Δ ≈ +84 to +186 depending on lineage. Mean learning rate rises under selection, so evolution chooses to learn.
- **Control architecture is polymorphic.** Across four competent lineages, decerebration retention was 0.85, 0.71, 0.00, 0.00. Same task, same architecture — some run on peripheral reflexes, some collapse without descending drive.
- **Cost of transport falls 6× under selection** (48.3 → 7.8), measurable only because work became physical.
- **Efficiency gains went into range, not longevity** — champions travel 45–49 units per life rather than surviving longer.
- **Replication is bimodal.** 6 seeds × 1000 generations: 4 converge small and competent (11–12/12 sweep), 2 stay large and crippled (3–6/12). No overlap on any measure.
- **The curriculum is necessary.** Hunters evolved without metabolic cost, dropped into the metabolic world, last 2.1 s and fail the gate 0/5. After 500 generations of metabolic selection: 40 s, 11.6 prey, 5/5. Metabolic selection *cannot build* hunting from nothing but fixes economy fast. Learning to hunt and learning to hunt economically are separate problems.

---

## 5. Current state: the graduate pipeline

The author's design. The step-2/step-3 sims are a **preschool**; organisms that prove
self-sufficiency are exported to a graduate pool; at quorum the pool founds an
ecosystem. Gate: **"did not starve"** — reached the lifetime cap alive in 3 of 5
independent worlds, certified per genome rather than per life.

**153 unique graduates exist across 7 exports, 4 seeds, 8 world configurations**
(terrain roughness 0 and 0.6, basal drain 3.5–8.5, work cost 0.006–0.072, food value
350–900, caps 40–83 s).

**40 of them are invalid.** In two worlds the lifetime cap (40 s) sat *below* the
sedentary baseline (48–51 s a motionless body survives on birth reserves), so
reaching the cap required no feeding. 14 of those ate zero prey. The sim now refuses
to certify when the cap is under 1.15× the baseline; `gateRatio` is recorded in every
export.

**The remaining 113 are clean** — none ate zero, mean 3.1 prey, mean life 47.6 s. The
elite are 35 graduates from a 3.94×-ratio world on rough terrain, averaging 5.5 prey.

**And they are all 2 or 3 nodes.** 41 two-node one-spring hoppers, 72 tripods. Every
4-, 5- and 6-node graduate came from a vacuous world.

---

## 6. Open problems worth deep thought

**(a) The simplicity attractor.** This has been diagnosed three times with three
different answers. First as blow-up risk (disproved — death rate is zero at every
size). Then as evaluation noise (supported — reducing noise recovered larger bodies
in step 2). Then terrain was shown to raise the optimum. But now, under a *valid
metabolic gate*, nothing above three nodes certifies at all, and pricing mass made
this tighter rather than looser. Is three genuinely optimal for this physics and
task — the minimum body that can place a pivot, a lever and a slider — or is it a
search pathology where small genomes simply have an evolvability advantage that no
amount of selection pressure overcomes? **All morphology conclusions in
`LOCOMOTION-NOTES-STEP2.md` §6 are provisional pending this.**

*Step 4 answer, in brief (full record in `LOCOMOTION-NOTES-STEP4.md`):* mostly the
world, a little the search. Five size biases were found in the step-3 code. The three
search-operator biases (per-gene mutation load, two-step growth vs one-step shrinkage,
uniform crossover on a graph genome) are real but move the outcome by less than a node,
and crossover turned out not to matter at all. The economic bias (a fixed food pellet
against a mass-proportional drain, so a 2-node body buys ~4× the seconds per meal of a
7-node body) helps in a moderate world and does nothing in the harsh one. The lever that
matters is that **only the centre of mass could eat**: reach and extent were worth
nothing, and moving the centroid is exactly what costs energy. Letting any node take
prey, with prey at varying heights and — critically — spawned a set distance beyond the
body's *edge*, raises lifespan from 16 s to 36 s in the harsh world and holds 5–6-node
travellers where the step-3 world collapses to hoppers, including when prey is far.

**(b) Gate design.** "Did not starve" was vacuous under some parameter combinations
and nobody noticed for seven runs. What is a certification of self-sufficiency that
is robust to the parameters of the world it's measured in?

**(c) The ecosystem, which is the next build.** Currently each organism lives in its
own private lane with its own prey — they cannot see, collide with, or compete with
each other. Stage 2 requires: one shared arena, continuous time with no generations,
reproduction on energy surplus, **mating requiring two organisms to meet** (which
needs a conspecific sensory channel that doesn't exist yet), prey as organisms from
the same genome so predator/prey is a discovered *state* rather than a declared type,
and a closed matter loop so nothing is created. Failure modes to design against:
extinction in the first thirty seconds, a long boring equilibrium, population
explosion. And it breaks every assay, which is why step 2 is being kept intact.

**(d) The architecture is still declared.** Weights and learning rules are heritable
and verified so. But the *wiring* — 8 hidden neurons, local-sees-own-patch,
brain-sees-only-ascending — is a structure that was written, not found. Per-synapse
evolvable enable bits would let evolution prune and grow its own connectivity, and
could in principle *discover* a peripheral/central split rather than being handed
one. Until then, "control is central in this lineage" is partly a statement about a
choice made in the code.

**(e) Founder composition.** Three morphotypes are observed while watching:
sessile flailers (one node anchored, rest feeling for prey — likely ambush predators
exploiting prey mobility, falsifiable by setting prey speed to zero), two-node
hoppers (the minimal oscillator; ballistic flight is free under a work-based energy
model, so hopping may be genuinely efficient rather than merely easy to find), and
rare true walkers (multi-limb phase coordination, separated from hopping by a fitness
valley). The valid graduate pool contains hoppers and tripods but not obviously the
other two. What makes a good founding community?

---

## 6b. Step 4 — what is in the fork and how to use it

Every step-4 change is a panel control with the step-3 behaviour still selectable:

| control | step 3 | step 4 default | what it does |
|---|---|---|---|
| eat with | centre | **node** | prey taken by whichever node reaches it, in 3D; prey flees from the nearest node; per-spring alignment sensed in 3D from the spring's own midpoint |
| prey spawns from | centre | **edge** | prey appears a set distance beyond the body's edge in that direction — without this, node-eating breeds nets |
| prey height | 0 | **0.8** | each prey sits at a random height in [0,h]; 0 is the old floor world |
| bite allometry | 0 | 0 | food value × (mass/2)^e |
| basal allometry | 1 | 1 | drain × mass^e; 0.75 is Kleiber |
| impact cost | 0 | 0 | landing kinetic energy charged to the budget |
| weight mutation | gene | **genome** | fixed expected hits per offspring (Drake's rule) instead of per gene |
| mutation load | — | 14 | that number |
| budding | off | **on** | a new node arrives attached by one spring |
| crossover | 0.7 | 0.7 | now a slider |

The gate-validity check now uses the sedentary time of the heaviest body present, so
it stays honest under sub-linear basal scaling. Graduate entries carry `nodes` and
`mass`, and exports are tagged `build:'step4'`. Save files from step 3 load; unknown
keys are ignored as before.

**Making graduating classes that differ:** run the preschool in different worlds, not
different seeds. Prey height 0 vs 1 gives floor feeders vs reachers; prey distance
3.5 vs 6+ gives lungers vs travellers (the far-prey world is where the multi-node
travellers came from); terrain and the metabolic regime as before. Certify each class
in its own world and label the export with it.

Recommended next runs: the far-prey world (prey distance 6, height 0.8) for 1000+
generations on several seeds, watching the champions rather than only measuring them;
and a body-scale terrain term (wavelength ~1, amplitude 0.2–0.4), which is not built.

## 7. The methodological lesson

Four substantive conclusions on this project were wrong, and **every one of them was
a measurement failure rather than a modelling failure**:

1. A fitness function that saturated, ending an arms race at the instrument.
2. A progress term whose sign made blind movement punishable, so the population correctly evolved to sit still.
3. A bearing-sweep assay contaminated by a timer, reporting 7/12 where the honest figure was 1/12.
4. A best-ever score never invalidated when the world changed, overstating a flat-ground champion by 4.6× and making it look like a terrain result.

Plus the vacuous gate above, and a sixth from step 4: the first version of node-eating
measured prey distance from the centroid, and the population grew into 8–10-node nets
that touched their food at birth — the best numbers on the project, and wrong, exposed
only by placing prey twice as far away. The world has usually been fine. The instrument
has usually been the problem. Assume the same before concluding anything new, and probe
every good result out of its home range before believing it.

---

## Licence

This document is part of **Evolved Locomotion**, an artificial-life simulation.

Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
You are free to share and adapt it, for any purpose including commercially,
provided you give appropriate credit, link to the licence, and indicate if
changes were made.

Please credit as: **Evolved Locomotion — (https://github.com/jontabb/Evolved-Locomotion)**

The simulation source files (`locomotion-sim*.html`) are licensed separately,
under the MIT Licence. See `LICENSE.md`.
