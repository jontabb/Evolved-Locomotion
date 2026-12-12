# Locomotion Sim — Step 2: 3D, real friction, prey

**Built:** September 2026
**File:** `locomotion-sim-3d.html` (self-contained, canvas 2D drawing a 3D projection)
**Status:** working. Turning verified emergent at ~700 generations.

---

## 1. What changed

### Load-dependent Coulomb friction

Step 1 multiplied a contacting node's tangential velocity by `(1 − μ)` regardless of
load, so a node barely grazing the ground braked exactly as hard as one carrying the
whole body. At μ = 0.75 over four substeps a foot retained 0.4% of its horizontal
velocity per tick — effectively a grappling hook, and almost certainly why step 1
converged on flail-and-anchor rather than anything gait-like.

Now:

```
J_n = m·max(0,−v_y)·(1+e)   [landing impulse]
    + m·g·dt                [weight held while resting]
|Δv_tangential| ≤ μ·J_n / m ,  capped at the tangential speed itself
```

μ is a dimensionless Coulomb coefficient. A foot must bear weight to grip, and the
cap-at-tangential-speed clause gives static friction for free: if the ground can
hold the foot, it holds it exactly, with no drift.

### Three dimensions

Springs, gravity and the ground plane generalised directly — the vectors were
already written componentwise. Turning is not implemented anywhere. It is simply
what becomes available once there are two horizontal axes.

### No body frame, and why that mattered

The one design problem 3D actually posed. Sensing "direction to prey" needs a frame
to express it in, and any body frame — a head node, a principal axis — is a declared
structure of exactly the kind this project keeps trying to avoid.

Solution: **direction is sensed per spring**, as `dot(unit(spring axis), unit(bearing
to prey))`. It is frame-free, purely local, and intrinsic to the geometry. Nothing in
the code decides which end is the front. Each muscle can know whether it happens to be
pointing at dinner, and steering has to be built out of that.

Sensor set is now: bias, prey proximity, COM speed magnitude, contact fraction,
reward, per-spring strain, per-spring prey alignment, per-node ground contact.
Everything is a scalar or intrinsic; nothing carries a world direction.

### Prey rather than bait

Idles and wanders slowly, runs at full speed once the organism is inside 3 units,
with flight speed ramping as it gets closer. Distance and bearing are redrawn every
epoch, so a gait fitted to one range and one direction no longer scores.

---

## 2. Two failures worth recording

### The gradient pointed backwards

First 3D run: 250 generations, zero captures, morphology collapsing to the 3-node
floor. Cause was not a bug but a sign error in the design.

With a fresh random bearing each life and signed progress (`Δ` distance to prey),
**blind movement raises the expected distance to the target.** For an organism at
distance D that travels L in a fixed direction, the expected new distance averaged
over bearings is greater than D for any L > 0. So moving at all was punished until
aiming already existed — an unreachable bootstrap, and the population correctly
evolved to sit still.

Fix: fitness credits **closest approach** — `progress += (running minimum − d)`
whenever the organism sets a new personal best for that epoch. Monotone
non-decreasing, so wandering can only help and aiming helps far more. Still
unbounded, since every epoch and every capture adds.

This is the same class of mistake as the step-5 fitness ceiling: the world was fine,
the measurement was wrong.

### The instrument was the limiter, again

With the gradient fixed, every body in the population collapsed to exactly 3 nodes
and 2 muscles. I checked the obvious suspect — death rate by body size, on 400
random genomes — and it was **zero at every size**, so blow-ups were not the cause.

The cause was evaluation noise. One life is a handful of random bearings, and
replicating the champion 8 times gave mean 66 ± 40. At that signal-to-noise, only
enormous fitness differences survive selection, and "small, simple, reliably works"
beats "large, capable, occasionally brilliant." Raising the number of prey epochs per
life and narrowing the distance draw cut the variance, and morphology recovered to
4.5 nodes / 5.3 muscles without any change to the reward.

**Body size in this sim is a readout of evaluation noise, not of what bodies are
good.** Worth remembering before concluding anything about morphology.

### And a contaminated assay

The first bearing sweep reported 7/12 and was measuring nothing: the prey relocates
on an epoch timer, so the commanded bearing only held for the first fifth of the
life. Pinning the bearing for the whole life dropped the honest score to 1/12. An
assay that agrees with what you hoped is the one to check hardest.

---

## 3. Result — turning is emergent

700 generations, population 40, prey distance 3.5.

**Bearing sweep** (prey dropped at 12 compass bearings, bearing pinned for the whole
life, prey held still, 4 worlds each):

| bearing | prey taken | | bearing | prey taken |
|---|---|---|---|---|
| 0° | 8.50 | | 180° | **0.00** |
| 30° | 4.50 | | 210° | 8.75 |
| 60° | 6.25 | | 240° | 9.00 |
| 90° | 6.50 | | 270° | 7.25 |
| 120° | 7.50 | | 300° | 9.50 |
| 150° | 7.75 | | 330° | **0.00** |

**10 of 12 bearings, up to 9.5 prey per life.** This body steers. It has a blind
spot spanning 180°–330° where it scores nothing at all, which is a real and specific
finding about the evolved controller rather than a summary statistic.

**Ablation** (6 matched worlds, all learning rates forced to zero):

- plastic: fit 230.5 ± 142, 4.3 prey, 158.9 rad of turning
- ablated: fit 44.8 ± 23, 0.5 prey, 208.4 rad of turning

Δ = **+186**. Plasticity is not a garnish here — it is doing most of the work. Note
the ablated organism *turns more* while catching far less: without learning it spins
without resolving onto a bearing.

Mean η rose from 0.02 to 0.06 across the run. Evolution is choosing to learn.

**Novel regime**: prey 2.2× farther → 191, prey much faster → 211, gravity 1.4× →
330 (better than familiar). Graceful across the board, no cliff — unlike step 1,
which collapsed 224 → 10 when the bait moved farther away. Randomising distance and
bearing per epoch fixed the overfit.

---

## 4. Next

1. **Characterise the blind spot.** Two dead bearings out of twelve is a specific, probeable defect. Is it handedness — can it only turn one way? Plot heading over time during a failed bearing and see whether it turns the long way round or not at all.
2. **Does plasticity build the gait or tune it?** Evolve a population with plasticity disabled from generation zero and compare against the ablated champion of a plastic lineage. Same end state = learning tunes. Different = learning is load-bearing for the gait existing.
3. **Body size vs noise.** Sweep evaluation noise (epochs per life) against evolved node count directly, and find where morphology stops being a noise readout.
4. **Evolved prey.** A second population, symmetric reset boundaries, both lineages continuous — the structural constraint still outstanding from the thesis.
5. **Water / no ground.** With load-dependent friction in place, the natural next physics question is a medium with drag but no substrate, where the only propulsion is anisotropic drag. Different physics, same genome.


---

## 5. Step 2b — two-level nervous system, decerebration, footprints

### The architecture question

The flat pool of step 2a had no hierarchy at all: sensors wired straight into a
single recurrent set, motor activations already fed back as columns. So afferent
feedback existed, but **local computation did not**. There was no periphery to
speak of — every receptor reported to everything at once.

Replaced with two levels and *restricted* connectivity:

| layer | sees |
|---|---|
| **local** (one interneuron per spring) | its own spring's strain and prey-alignment, ground contact at its two endpoint nodes, reward, its own previous activation, an efference copy of its own motor output, and descending signals from the hidden pool |
| **motor** (one per spring) | the same local patch, its own local interneuron, its own previous output, descending signals |
| **hidden** ("brain") | global interoceptive channels, its own recurrence, and the **local activations ascending from every spring** — no raw receptors at all |

The brain receives afferent signal already processed, which is the biological
arrangement and, more usefully, is what makes decerebration a meaningful
experiment: silence the hidden pool and every local reflex loop keeps running.

Fan-in dropped from ~45 columns on every one of 32 rows to 15–18 columns across
18 rows, so the restricted version is *cheaper* than the dense one despite having
more neurons.

**It also steers better.** Bearing sweep at 700 generations: **12/12 bearings**,
3.5–6.75 prey per bearing, and the 180°/330° blind spot of the flat architecture
is gone.

### Decerebration result

8 matched worlds, hidden pool clamped to zero:

- intact: fit 142.3 ± 57, 2.4 prey, 125.3 rad turning
- decerebrate: fit 18.2 ± 16, 0.1 prey, 52.8 rad turning
- **retained 13%**

Control in this lineage is centralised. The local layer is relaying, not deciding.
Note the decerebrate animal still moves — it retains a third of its turning — but
catches essentially nothing, so what the brain contributes is aiming rather than
rhythm. Worth re-running on other lineages: nothing forces this outcome, and a
lineage that puts its pattern generator in the periphery should score much higher.

### How learning works, measured

Learning is **not** inherited. `resetBody` does `b.w.set(g.W)` — every organism
starts life from the inherited weights and plasticity modifies a private copy that
is discarded at death. Nothing is written back to the genome. What is inherited is
the *starting point* plus the *learning rules* (η, A, B, C, D per neuron). Baldwin,
not Lamarck.

Is there time to learn? Champion evaluated at four lifetimes, 10 worlds each:

| lifetime | body time | plastic fit | ablated fit | prey/sec |
|---|---|---|---|---|
| 700 | 12 s | 68 | 44 | 0.086 |
| 1400 | 23 s | 156 | 72 | 0.111 |
| 2800 | 47 s | 348 | 164 | 0.126 |
| 5600 | 93 s | 751 | 283 | 0.138 |

Capture *rate* keeps climbing out to 93 seconds, and the plastic-to-ablated ratio
widens from 1.5× to 2.7×. **The default 1400-tick lifetime is not ample** — it cuts
the organism off while it is still improving. The lifetime slider is the lever;
longer lives cost proportional compute per generation.

The per-epoch learning curve is flat within a life, but plastic beats ablated in
*every* epoch including the first. So the benefit is established fast — inside the
first 4.7-second epoch — and then held and extended, rather than accumulating
visibly across epochs.

### Footprints

Every node drops a fading mark where it touches the ground, on touchdown and every
0.13 s while contact persists, coloured by that node's μ and lasting 2.2 s. A
stepping gait leaves discrete prints, a dragging one leaves a smear — which of
those you see is itself the readout. Default camera elevation raised so the ground
plane reads.

### Camera stability

The champion view was genuinely hard to watch, from three compounding causes, all
now fixed: the view re-picked the highest-fitness body **every frame**, so it cut to
a different organism whenever two bodies swapped rank; the camera target was the
instantaneous centre of mass, which twitches with every muscle; and the framing
distance was recomputed from the live body radius, so the zoom pulsed with the gait.

The camera now follows a critically-damped target with smoothing scaled to the speed
mode, and the subject is fixed: **follow elite** tracks body 0 — the unmutated copy
of last generation's winner — for a whole life, while **follow leader** reconsiders
only every 90 frames and only for a 15% margin. Measured per-frame camera motion in
watch mode is 0.0047 world units with a maximum of 0.0052, i.e. no jerk at all.
Grid fade is computed from world distance rather than loop index, so the grid no
longer pops when the rounded origin steps a whole unit.

### Revised next steps

1. **Decerebrate across lineages, not just the champion.** 13% retention is one lineage's answer. The interesting question is whether peripheral-control lineages exist and what they look like.
2. **Longer lifetimes as a variable, not a constant.** Evolve at life 4000 and see whether η rises further and whether morphology grows when learning has room.
3. Blind-spot characterisation, evolved prey, and the no-substrate/drag world, as before.


---

## 6. Step 2c — is "simplicity rules" real? A replication and two controls

Observation from a watched run: champions converged on 3 nodes and still scored
12/12 on the bearing sweep. Two competing explanations, with opposite predictions:

- **Noise artifact.** One life is a handful of random bearings; replicating a champion gave 66 ± 40. At that signal-to-noise only huge differences survive, so "small, simple, reliably works" beats "large, capable, occasionally brilliant." *Predicts the optimum rises when evaluation noise falls.*
- **Minimum tripod.** Three contact points is the minimum for static planar support, and three independently-frictioned feet give full planar controllability — two translation axes plus yaw — by choosing which foot anchors when. A fourth node adds degrees of freedom to coordinate without buying a new controllable dimension. *Predicts the optimum does not move with noise, but does move when the task demands more than planar rigid motion.*

### Replication — 6 independent seeds, 1000 generations each

| seed | pop nodes | pop muscles | sweep | prey/bearing | best | ablation on/off | decerebrate retained |
|---|---|---|---|---|---|---|---|
| 101 | 3.08 | 3.05 | 12/12 | 10.69 | 611 | 336 / 236 | 0.85 |
| 103 | 3.13 | 2.02 | 12/12 | 11.31 | 658 | 479 / 117 | 0.00 |
| 105 | 6.83 | 6.53 | 6/12 | 0.56 | 215 | 3 / 10 | — |
| 202 | 7.90 | 8.68 | 3/12 | 0.33 | 252 | 37 / 31 | 0.40 |
| 204 | 3.88 | 3.73 | 12/12 | 7.86 | 456 | 295 / 154 | 0.00 |
| 206 | 2.98 | 2.95 | 11/12 | 6.58 | 521 | 295 / 7 | 0.71 |

**The outcome is bimodal, and the split is total.** Four seeds converge to ~3 nodes
and every one of them is competent: 11–12/12 bearings, 6.6–11.3 prey per bearing,
best fitness 456–658. Two seeds stay large (6.8–7.9 nodes) and both are crippled:
3–6/12 bearings, 0.33–0.56 prey, best 215–252. There is no overlap on any measure.

That already weakens the noise story. If small merely *won selection* under noise,
large lineages should be rarer but comparable. They are not comparable — they are
much worse.

### Control 1 — reduce evaluation noise

Lifetime doubled to 2800 with epoch length held constant, so each evaluation
averages 10 prey bearings instead of 5. Measured coefficient of variation on a
champion's score fell from ~0.6 to **0.10–0.29**.

| seed | pop nodes | sweep | prey/bearing | best | eval CV |
|---|---|---|---|---|---|
| 301 | 3.23 | 11/12 | 4.78 | 687 | 0.25 |
| 303 | 4.00 | 12/12 | 20.53 | 1168 | 0.10 |
| 305 | 3.08 | 12/12 | 8.61 | 697 | 0.29 |

Median 3.23 nodes, against a baseline median of 3.5. **Cutting evaluation noise by
three to six times did not increase body size at all** — it just made every lineage
better (best fitness up to 1168, 20.5 prey per bearing). The noise hypothesis is
refuted as the explanation for small bodies. It remains the right explanation for
*variance in outcome*: with low noise, 3 of 3 seeds landed in the good mode, versus
4 of 6 at baseline.

### Control 2 — uneven terrain

Ground replaced by a smooth analytic height field, roughness 0.28. Contact resolves
against the true surface normal, so only cos(tilt) of a node's weight bears on the
slope and grip falls away as the ground steepens.

| seed | pop nodes | node-count trajectory (gen 0 → 600) | best | eval CV |
|---|---|---|---|---|
| 401 | 4.35 | 4.9 → **3.0** → 3.3 → 4.2 → 4.3 → … → 4.1 | 279 | 0.56 |
| 403 | 5.55 | 5.1 → **3.4** → 3.8 → 3.4 → 5.0 → 4.9 → 5.1 → … → 5.3 | 317 | 0.61 |
| 405 | 4.03 | 4.9 → 3.8 → 3.5 → 4.4 → 5.0 → … → 4.5 | 264 | 0.88 |

Median **4.35 nodes**, against 3.23 in the low-noise arm and 3.5 at baseline. The
trajectories carry the signature: every terrain seed **simplifies first, then
re-elaborates** — down to ~3 in the first hundred generations, then climbing back to
4–5 and staying there. On flat ground the collapse to 3 is permanent (seed 305: 3.00,
3.02, 3.05, 3.38, 3.13, 3.00, 3.20, 3.27, 3.05).

The confound runs the *helpful* way: the terrain arm has **higher** evaluation noise
(CV 0.56–0.88), and by the noise hypothesis higher noise should push body size down.
Size went up anyway.

### Conclusion

Simplicity does not rule in general. **Three is the right answer to a flat plane**,
and the reason is mechanical rather than statistical: it is the minimum body that can
stand and steer, and a flat world asks for nothing more. Change the world so that
planar rigid motion is no longer sufficient and the optimum moves within a few
hundred generations, through a visible simplify-then-elaborate arc.

Terrain performance is much worse in absolute terms (best 264–317 vs 456–1168) and
600 generations is clearly not enough for that arm — the right follow-up is a long
terrain run, not a conclusion from these numbers about how good rough-ground
locomotion can get.

### Side findings

**Control architecture is not fixed — lineages disagree.** Among the four competent
baseline seeds, decerebration retention was 0.85 and 0.71 for two of them and 0.00
for the other two. Same task, same neural architecture, same number of generations:
two lineages run on peripheral reflex loops that survive losing the brain almost
intact, and two are fully centralised and collapse to nothing without descending
drive. This is the diversity the previous step's single measurement could not see.

**Dormant structural genes accumulate.** Champion genomes carried 7–8 nodes flagged
active while expressing only 3–4, because the rest were referenced by no spring and
dropped at compile time. The genome is carrying substantially more body plan than it
builds. Whether that reservoir is what lets the terrain lineages re-elaborate so
quickly is directly testable: compare the number of dormant nodes at the moment the
node count starts climbing against a lineage that never climbs.

**A metric bug, now fixed.** Decerebration retention is a ratio against the intact
score, and seed 105's intact score was ~3, so it reported 8.17 — noise divided by
noise. The assay now refuses to form the ratio when the intact score is not
meaningfully above zero and says so instead.


---

## 7. Step 2d — reading a champion, true pause, save/resume

### The dump was misreporting the phenotype

A rough-terrain champion reported as "NODES (5)" and "48 of 56 neurons learn". Both
numbers were genome slots, not the animal.

Its four springs referenced only three nodes, so two genome-active nodes were
connected to nothing and dropped at compile time — the body was a **triangle**. And
the local and motor neurons of an unexpressed spring slot are never wired into the
network at all, so the honest count was 9 learning neurons out of the 14 that exist,
not 48 of 56.

The dump now reports the expressed phenotype, marks dormant nodes, gives each spring
its slot index (which names its local and motor neuron), lists learning only for
neurons actually in the network, and opens with a body summary: mass share, friction
spread, antagonist pairs, and resting stance.

### What that champion actually was

- **A triangle with no bones.** All three joints actuated; not one spring had drifted into the bone regime.
- **An antagonist pair.** One node pair carried *two* springs with opposite actuation gains (+0.148 and −0.221) and different stiffnesses and rest lengths. Co-contraction with differential drive — the vertebrate agonist/antagonist arrangement, on a substrate where nothing named it.
- **Differentiated feet.** Mass 63% / 28% / 10% and friction 1.58 / 0.87 / 0.32, a 4.9× spread with the heavy node pinned at the μ ceiling. Heavy grippy anchor, light slippery free end: a ratchet with a defined pivot, which is also how you rotate about a fixed point.
- **Statically unstable.** Only one node touches at rest and the centre of mass sits 0.91 away from it. It is not a tripod that stands — it falls onto its anchor and works from there. A tumbler under continuous dynamic control.

That last point matters for section 6's conclusion. The "minimum tripod" story
explains why three nodes is enough, but this individual is not using three points as
static support. Three may be the minimum for a different reason — the smallest body
that can place a pivot, a lever and a slider — and the static-support argument may be
the wrong mechanism for the right number.

**It is also a counterexample to the terrain prediction**: three expressed nodes on
rough ground at fitness 726, well above anything the 600-generation terrain arm
reached. Either the terrain arm was simply undertrained, or the size increase it
showed is a transient of early terrain adaptation rather than the endpoint. A long
terrain run is now the obvious test, and section 6's terrain conclusion should be
held loosely until it is done.

### Two caps are binding

Node friction is pinned at the μ ceiling of 1.6 in several lineages, and plasticity
coefficients repeatedly sit at the ±2 bound. When a search presses against its own
limits the limits are shaping the answer. Widening both and re-running is cheap and
worth doing before drawing further conclusions about evolved friction or learning
rules.

### True pause

Pause stopped stepping the simulation but the animation loop kept running, so the 3D
scene and every thumbnail were re-rendered on every frame indefinitely, with nothing
changing. A run left paused overnight held a core busy all night.

The loop now schedules no frame at all while paused (`rafId` goes null and stays
null), and a one-shot repaint handles the cases where the view must change without
the simulation running — orbiting the camera, resizing, loading a state. The pause
button reads "paused · idle" so the state is visible.

### Save and resume

**Save run** writes the entire evolutionary state to a JSON file: every genome in the
population, the best-ever genome, the full history arrays, every world and evolution
setting, and the camera. About 2.2 MB at population 40, weights rounded to 4 decimals
(far below mutation size). **Load run** restores all of it and pushes the settings
back into the sliders, so the panel cannot lie about what is running.

Within-life learned weights are deliberately not saved: they are never inherited, and
every organism starts life from its genome weights, so there is nothing to lose.
Lives do restart from the beginning, so the first generation after a load is a fresh
evaluation of the saved population rather than a resumed half-life.


---

## 8. Field observation — terrain over longer runs

Reported from extended runs on rough ground (qualitative, not a measurement):
**convergence is slower, and the resulting motions are visibly more complex.**
Complexity is no longer being shed the way it was on flat ground.

This resolves the caveat left at the end of section 7 in favour of section 6's
conclusion. The higher node counts in the 600-generation terrain arm were not a
transient of early adaptation that a longer run would erode — the task genuinely
supports and rewards more elaborate bodies, it just takes longer to find them. The
3-node terrain champion of section 7 is best read as one draw rather than the modal
outcome.

Slower convergence to a richer endpoint is the expected signature of a rougher
fitness landscape carrying more viable optima, which is what uneven footing should
produce: on a flat plane there is one good trick, and on broken ground there are many
partial ones that have to be combined.

Two consequences worth acting on:

1. **The binding caps matter more now.** μ pinned at 1.6 and plasticity coefficients at ±2 constrain a simple body only a little; a body coordinating five or six limbs against uneven ground presses on those bounds much harder. Widening them is more likely to change the answer on terrain than it was on flat ground.
2. **Runs are now long enough that checkpointing is load-bearing**, which is what save/resume is for — an overnight terrain run can be saved, closed, and picked up rather than held open.

The open question this raises: is the extra complexity *paying for itself*, or is it
ornament that survives because terrain weakens the pressure to simplify? The
discriminating measurement already exists — run the bearing sweep and decerebration
on a terrain champion and compare against a flat champion. If the richer body
generalises across bearings better, or shifts control toward the periphery where
reflexes can handle footing locally, the complexity is functional.


---

## 9. The record was stale across world changes — and what that means for section 7

### The bug

`bestEverFit` was a running maximum over the whole run, never invalidated. Change
gravity, prey speed or terrain roughness mid-run and the number on screen is a score
from a world that no longer exists. Worse, `bestEverGenome` is whichever body set
that score, so the "champion" the dump and every assay reads can be a body that was
**never evaluated under the current conditions at all**.

Measured directly: a lineage evolved 150 generations on flat ground reported best
fitness **155.8**. Switching terrain roughness to 0.28 and re-scoring the identical
genome in the new world gave **33.7** — the displayed figure overstated it by 4.6×.

### What that says about the section 7 champion

The 3-node rough-terrain champion at fitness 726 was almost certainly a **flat-ground
animal carrying a flat-ground score**. Its lineage spent most of its generations on a
flat plane, was switched to terrain partway, and its record was never re-scored. So
it is not evidence that three nodes suffices on rough ground, and section 7's
"counterexample to the terrain prediction" should be withdrawn. It was an artifact of
the metric, not a finding about bodies.

### The larger point, which is not a bug

Even with the metric fixed, a lineage that evolved on flat ground and was then moved
to terrain is not the same experiment as one that evolved on terrain from the start.
The flat regime is a simplicity attractor, and escaping it requires re-adding nodes
that are individually deleterious — so a switched lineage can stay trapped in a simple
body plan and merely *adapt* it to rough ground, while a lineage that begins on
terrain never passes through that attractor at all.

That is ordinary path dependence, and it means **the history of a run is part of its
result**. Any comparison between regimes has to control for it.

### Fixes

- On any change to a task-defining setting (lifetime, prey distance, prey speed, energy cost, gravity, roughness, plasticity), the surviving best genome is **re-scored in the new world** and `bestEverFit` is replaced with that honest number.
- The generation of every such change is recorded and drawn as a red vertical line on the fitness chart, so a run's regime history is visible rather than remembered.
- The marks are carried through save and resume.
- The dump now states that the fitness is a score in the *current* world, and how many world changes it has been re-scored across.

### The experiment this calls for

Fresh-on-terrain versus flat-then-switched, at matched total generations, several
seeds each. Compare final expressed node count and fitness measured on terrain.
Prediction from the path-dependence account: the switched lineages stay simpler and
plateau lower, and the gap does not close with more generations.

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
