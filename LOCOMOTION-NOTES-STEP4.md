# Locomotion Sim — Step 4: why food collapses the body, and what to do about it

**Built:** September 2026
**File:** `locomotion-sim-3d-eco2.html` — forked from `locomotion-sim-3d-eco.html`, which is
kept intact. Every change in this step is a setting in the panel, and every one can be
switched back to the step-3 behaviour, so the two builds can be compared in the same
window.
**Status:** diagnosis with a controlled experiment behind each claim; one finding is
strong, several are modest, one is a warning.

---

## 1. The question

Once food became the survival cue, the population collapsed to two- and three-node
bodies and stayed there. The valid graduate pool is 41 hoppers and 72 tripods. The
question was whether that is the physics' honest verdict, or whether something in the
code or the world is quietly biased against size — and if so, what changes it *from the
bottom up*, without declaring legs or rewarding node count.

## 2. Reading the code for size biases

Five things in the step-3 build punish a large body for reasons that have nothing to do
with whether it can move. Three are in the search, two are in the world's economy.

**(a) Mutation load scales with body size.** Weights mutate at a per-gene rate
(`rate·0.7 = 0.084`). Only weights in expressed rows and columns matter, and that count
grows with the number of springs *S*: `8·(13+S) + 31·S`. A one-spring hopper takes
about 12 weight hits per offspring; a seven-node, eleven-spring hunter takes about 45.
Every generation the larger controller absorbs four times the damage. Under a per-gene
rate this is a textbook pressure toward compact genomes (the error-threshold argument).
Biology does not work this way: across organisms the mutation rate *per genome per
generation* is roughly constant (Drake's rule), which is what the new `weight mutation:
genome` setting implements — a fixed expected number of expressed-weight hits per
offspring, with dormant weights still drifting for free.

**(b) Growth is two steps, shrinkage is one.** The node-add operator flips `nAct` on
and places the node — but no spring references it, so `compile()` drops it. The node is
dormant until a later spring-add happens to pick it, at roughly `struct × 2/nAct` per
generation. Losing a spring, meanwhile, shrinks the phenotype instantly (a node whose
last spring goes is no longer part of the body). The step-2 notes already recorded the
symptom: "champion genomes carried 7–8 nodes flagged active while expressing only 3–4."
The `budding` setting makes a new node arrive attached by one spring to an existing
node, placed beside it so the spring is born near rest length. Growing and shrinking
are then both one step.

**(c) Uniform crossover on a graph genome.** Node slots and spring slots are drawn from
either parent independently, so a spring can arrive referencing a node slot the other
parent had inactive or somewhere else. The damage scales with the number of springs.
Tested — and this one turned out *not* to matter; see §4.

**(d) A fixed pellet against a mass-proportional drain.** Basal burn is `basal·mass`
per second and every prey is worth `foodE`, so the seconds of life one meal buys is
`foodE/(basal·mass)`: a two-node body of mass 2 gets 50 s per prey at the step-3
defaults; a seven-node body of mass 7 gets 14 s. To reach the same lifetime cap the
larger body must catch three and a half times as many prey — the gate is several times
harder for it at equal locomotor competence. Real allometry is nothing like this: basal
rate scales as mass^0.75 and intake scales with the animal. Two dials expose this:
`bite allometry` (food value × (mass/2)^e) and `basal allometry` (drain × mass^e,
0.75 = Kleiber).

**(e) Only the centre of mass can eat.** A prey is taken when the *centroid* is within
0.5 of it, and prey flees when the centroid is within 3. Body extent, reach and limbs
are therefore worth exactly nothing — and moving the centroid is precisely what costs
energy. Nothing in the world rewards having a part of yourself somewhere your centre is
not. The `eat with: node` setting lets whichever node reaches the prey take it, in three
dimensions, with prey fleeing from the nearest node; each spring's prey-alignment sense
becomes 3D and is taken from the spring's own midpoint rather than the centroid, which
is also more faithful to the "no body frame, purely local" principle.

Also in this step: **prey height**. All food sat on the ground plane, so the third
dimension was only a nuisance. Prey items now sit at a random height in [0, h] on their
stalk, sensed and eaten in 3D. This is a world axis, not a rule about bodies.

## 3. Method

The collapse happens when hunters from the step-2 sim enter the metabolic world, so
that is what was run: the saved step-2 population `locomotion-gen5874-2026-09-07.json`
(rough terrain, 5874 generations, **6.6 nodes mean, all 6–8**) transferred into a
metabolic world and evolved for 300 generations, headless, 2 seeds per condition.
Readouts: mean node count every 30 generations, mean lifespan, and an audit of the
final population through the actual gate (alive at the cap in 3 of 5 worlds), tallied by
node count. Two worlds:

- **moderate** — rough 0.6, basal 3.5, work 0.008, food 350, cap 60 s, gate ratio 2.1×
- **harsh** — rough 0.6, basal 8.5, work 0.072, food 600, cap 83 s, gate ratio 3.9× (the
  world that produced the 35-graduate elite class)

## 4. Results

### Moderate world, from 6.6 nodes

| condition | nodes at gen 300 (seed 1, 2) | mean lifespan | gate passes by node count |
|---|---|---|---|
| baseline (step 3) | 4.3, 4.8 | 39 s, 35 s | 4-node 4/10, 5-node 6/14, 6-node 4/7 |
| no crossover | 4.2, **2.1** | 30, 34 | one seed collapsed to hoppers |
| Drake's rule | 4.2, 4.9 | 40, 38 | similar to baseline |
| budding | 4.3, 4.2 | 43, 43 | similar to baseline |
| bite allometry e=1 | **5.8**, 5.1 | 38, 46 | 6-node 3/5, 7-node 2/5, 8-node 1/1 |
| impact cost | 4.9, 4.0 | 42, 35 | similar to baseline |
| all three search fixes | 5.3, 5.0 | 37, 38 | similar to baseline |
| **eat with node + prey height 0.8, prey from edge** | **5.3, 5.5** | **56 s, 50 s** | **5-node 17/21, 6-node 7/9, 7-node 2/3** |

### Harsh world, from 6.6 nodes

| condition | nodes at gen 300 | mean lifespan | prey per life (champions) |
|---|---|---|---|
| baseline (step 3) | **2.1, 2.1** | 16 s, 16 s | 2–4 |
| bite allometry e=1 | 2.3, 2.1 | 22, 40 | 2–9 |
| Kleiber basal 0.75 | 2.9, 3.0 | 18, 21 | 1–2 |
| eat with node, prey from edge | 3.0, 5.7 | 37, 28 | 4–8 |
| eat with node + prey height 0.8, prey from edge | 3.1, 3.5 | 38, 36 | 7–13 |

The harsh world reproduces the collapse you saw exactly — 6.6 → 2 nodes in about 150
generations — and nothing certified there in 300 generations under any condition.

### Moderate world, prey far (distance 6, i.e. 4.8–8.4 beyond the body's edge)

| condition | nodes at gen 300 | mean lifespan | gate passes by node count | champions |
|---|---|---|---|---|
| baseline (step 3, prey from edge) | **2.0, 3.0** | 34 s, 42 s | 2-node 1/9, 3-node 2/6 | 1–3 prey, 75–125 units travelled |
| eat with node + prey height 0.8 | **5.2, 4.8** | 48 s, 43 s | 5-node 6/9, 6-node 3/3, 7-node 1/1 | 4–10 prey, 93–115 units travelled |

Probed at prey distance 10 and 14 the five-node champions degrade the way the hoppers
do (5.6 → 2.6 → 0 against 5.8 → 1.0 → 0.4): a slope, not a cliff. These are
multi-node bodies that travel to distant food and pay for it.

### What the tables say

1. **The search-operator biases are real but small.** Drake's rule, budding, and the
   three together move the node count by well under one node, inside seed-to-seed
   spread. Crossover is *not* the culprit; removing it made things worse. These are
   kept on in the fork because they are the principled versions of the operators, not
   because they solve the problem.

2. **Allometry helps in the moderate world and does nothing in the harsh one.** Bite
   allometry was the single biggest solo lever in the moderate world (5.8 nodes, and the
   only condition apart from node-eating that certified 7- and 8-node bodies). In the
   harsh world it changed nothing. Left off by default; it is the right thing to reach
   for when you want to know whether a size result is economics or mechanics.

3. **Letting a node eat is the lever that matters**, and it works through competence,
   not through a bonus: lifespan goes from 35–39 s to 50–56 s in the moderate world and
   from 16 s to 36–38 s in the harsh one, prey per life triples, and 5–7-node bodies
   certify at high rates where before 4–6-node bodies certified sporadically. Node count
   ends about one node higher than baseline, and — this is the part that matters for
   founders — the bodies that certify are the larger ones.

## 5. The warning: the first version of node-eating bred nets

The first implementation measured prey distance from the centroid, as step 3 did.
Under it the population **grew** from 6.6 to 8–10 nodes, lived to the cap, took 30 prey
a life, and certified 8/8 — the best numbers on this project. They were wrong. A probe
placing the prey twice as far away:

| champion | prey at 3.5 | prey at 7 | prey at 10 |
|---|---|---|---|
| node-eating, centroid spawn, 5 nodes | 38 prey, 76 s | **0.2 prey, 9 s** | 0, 6 s |
| baseline hopper, 2 nodes | 5.4 prey, 47 s | 2.6 prey, 32 s | 0.8, 16 s |

A cliff, not a slope. Prey spawned 2.8–5.6 units from the centroid, and the body had
grown to a radius of 3 — it was touching its food at birth. The correct-looking result
was an instrument artifact of the same family as the four in the handoff. The fix is in
the world, not the body: **prey now spawns a set distance beyond the body's edge in that
direction**, so every body has the same ground to cover and extent buys only the last
half-unit. The `prey spawns from` control flips between the two so the artifact can be
reproduced. Every number in §4 is with edge spawning.

Even with edge spawning, node-eating champions are more range-limited than hoppers.
Moderate-world champions degrade 25 → 4 → 1 prey as the prey moves out to 7 and 10 —
a slope, and they travel 50 units to do it — but the harsh-world champions still cliff
(33 → 0.4). Those are lungers: a limb reconfiguration with a range of two or three units
rather than a repeating gait. That is a legitimate ambush morphotype and one of the three
you have watched, but it is not a walker. Prey distance is the dial that separates them:
a lunger cannot survive a world where food is usually beyond reach — and the far-prey
table in §4 shows what survives there instead: five- and six-node travellers under
node-eating, hoppers without it.

## 6. What this means for graduating classes

The pool was homogeneous because the world had one niche — floor food, taken by the
centroid, at short range — and the metabolic gate priced size into it. Distinct classes
come from distinct worlds, and the fork now has the axes to make them:

- **prey height** 0 vs 0.8–1.5: floor feeders vs reachers. Vertical structure has a use
  for the first time.
- **prey distance** short vs long: lungers vs travellers. This is the assay that
  distinguishes them, so it should also be the world that produces them.
- **terrain** flat vs rough, as before.
- **metabolic regime** moderate vs harsh, as before — with the caveat that the harsh
  regime is where the fixed-pellet economics bite hardest.

Certify each class in its own world, label the export with it (`world` is already in
every entry, and entries now carry `nodes` and `mass`), and choose founders across
worlds rather than across seeds. A class of hoppers from a flat floor world and a class
of reachers from an elevated-prey world are unique in their qualities in the way you
asked for, and the ecosystem gets to discover which strategy wins when they share a
field.

## 7. Instrument notes

- 300 generations, 2 seeds, one source population. Enough to rank the levers; not
  enough to say where each condition converges. The step-2 replication was bimodal at
  1000 generations and this will be too.
- Certification counts in the tables are from a handful of distinct body plans per
  final population, so "17/21" is strong and "2/3" is weak.
- The gate check now uses the sedentary time of the *heaviest body present*, because
  sub-linear basal scaling lets a heavy body sit longer on its reserves than
  `startE/basal` says. With basal allometry at 1 it reduces to the old number.
- `bodyRadius` of the node-eating champions is 2.3–3.2. Watch them before trusting
  them; the net exploit was invisible in every summary statistic except the far-prey
  probe.

## 8. Next

1. The far-prey world (prey distance 6+) with node-eating is where the multi-node
   travellers came from. Run it long, several seeds, and watch the champions — the
   300-generation bodies have not been looked at, only measured.
2. A 1000-generation, 4-seed run of the default fork in the moderate world, to see
   whether the one-node gain holds or is transient.
3. Terrain at body scale — the height field's wavelength (~7 units) is gentle rolling
   ground to a 1-unit body. A second term with wavelength ~1 and amplitude 0.2–0.4
   would make grip and stepping matter. Not built; noted as the next world lever.

---

## 9. The dragging anchor — measured (added after Fable's step-4 work)

A field observation from watching runs: a heavy anchoring node, "not always planted like the previous
anemone structures, but dragging, keeping the organism grounded."

Measured it. Source population `locomotion-gen5874` transferred into the step-4 default
world (node-eating, hull spawn, prey height 0.8, rough 0.6, moderate metabolism),
250 generations, per-node kinematics over a full life for the top six champions.

### It is the dominant convergent feature, and it is in every champion

| | heaviest node | lightest node |
|---|---|---|
| mass | 2.78 – 3.00 (**pinned at the 3.0 ceiling** in 5 of 6) | 0.30 – 0.47 |
| friction μ | 1.31 – 1.54 (ceiling is 1.6) | 0.01 – 0.06 |
| ground contact | 0.79 – 0.99 of the time | 0.06 – 0.15 |
| height above ground | 0.04 – 0.10 | 0.46 – 0.76 |
| mean speed | **0.04 – 0.79** | **8 – 22** |
| speed while in contact | 0.01 – 0.37 | 5 – 19 |

**Mass–speed correlation across nodes is negative in every single champion:**
−0.53, −0.60, −0.61, −0.71, −0.84.

That is proximal mass concentration with distal lightening — the strongest convergent
pattern in terrestrial locomotion, and the reason a horse has essentially no muscle
below the carpus. It follows directly from this energy model: actuator work is force ×
displacement and the force to accelerate a mass is `m·a`, while damping loss is
quadratic in relative velocity. Both terms punish the specific combination *heavy and
fast*. The separable optimum is to put the mass where nothing moves and the motion
where there is no mass, and that is what evolved.

**It could not have been found before step 3.** With mass free and work mispriced there
was no reason to care where mass sat.

### Dragging is mechanically different from the anemone, not a weaker version of it

- **Planted** (the anemone morphotype): static friction, speed ≈ 0, the body pivots about a fixed point, the centre of mass does not translate.
- **Dragging**: kinetic friction, slow but nonzero speed, the body translates while never losing its reaction point.

Grip is capped at μ × the normal impulse a node carries, so the heaviest node in
continuous contact is the best push-off point anywhere on the body — and staying down
means never paying a landing impulse and never having an airborne phase in which no
work can be done. The organism has separated **the thing it pushes against** from **the
thing that moves**. That separation is arguably the foundational trick of legged
locomotion. The closest biological reading is a keel or a tail drag: kangaroo tail,
lizard belly, a sled's drag anchor.

**Causal test not yet run:** if this is an energetic optimum rather than a mechanical
necessity, raising `work cost` should sharpen the mass–speed correlation and setting it
to zero should abolish it. Cheap, and it distinguishes the two explanations.

### Warning: the hull-spawn fix is calibrated on the wrong body

§5 fixed the net exploit by spawning prey beyond the body's edge. Measuring *when
captures actually happen*:

| nodes | ate | COM path | path per prey | COM-to-prey distance at capture (mean / max) | body extent at capture |
|---|---|---|---|---|---|
| 5 | 13 | 107.6 | 8.3 | 3.24 / 6.51 | 6.59 |
| 6 | 19 | 97.5 | 5.1 | 3.19 / 7.60 | 6.44 |
| 6 | 8 | 90.0 | 11.2 | 4.40 / 5.62 | 6.37 |
| 5 | 15 | 94.2 | 6.3 | 2.55 / 3.97 | 5.08 |

The eat radius is 0.5. **The centre of mass is 2.2–4.4 units from the prey when it is
taken** — routinely further than the 3.5-unit spawn distance. The body is not arriving
at its food; it is reaching out and taking it.

Some of that is the intended consequence of node-eating: §2(e) set out to make extent
worth something, and a heron walks and then strikes. These bodies do travel — 30 to 108
units of centre-of-mass path per life, 5 to 21 units per prey. This is travel-then-reach,
not sit-and-reach.

But the spawn correction uses the body's extent **at spawn time**, and rest extent is
2.88–3.03 (radius ~1.5) while extent *during life* runs 5–6 and reaches 10–12, with one
champion hitting 45. Prey placed 3.5 beyond a 1.5 radius sits ~5 from the centre, and a
body that routinely works at radius 3 only has to close 2 of that. **The fix is
calibrated on a smaller body than the one that hunts.** Not the same severity as the
original net — captures per life are 8–19 rather than 30, and the far-prey probes in §4
show a slope rather than a cliff — but the same family.

Two candidate corrections: spawn beyond the body's *working* radius (a high percentile
of extent measured over a calibration life) rather than its rest hull; or lean on prey
distance as the control, since §4's far-prey table already shows that a world with food
at distance 6+ is what produced travellers rather than reachers. The second is simpler
and is a world lever rather than a patch.

Worth watching for separately: a rest extent of 2.9 reaching 45 is a spring system
operating far outside any sensible regime. That one body should be looked at before it
is trusted.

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
