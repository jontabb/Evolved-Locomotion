# Step 5 — unlabelled taste channels

`locomotion-sim-3d-eco3.html`, forked from Fable's `locomotion-sim-3d-eco2.html`.
September 2026.

**The arena is deliberately unchanged.** This step alters only what the organism
can sense. Everything in the world is still taste 0 and still worth +1, so the
task, the metabolism, the gate and the fitness expression are all byte-identical
to step 4. The point was to show the organisms still work before the world moves
under them.

---

## 1. What changed

**One alignment reading per taste per spring, instead of one for "the prey".**
Every item in the world carries a signature — a *taste* — and each spring reads
its own alignment with each of `NTASTE = 3` signatures.

Nothing tells the organism which signature is nutritious. The taste→value map
lives in exactly one place, `TASTE_VALUE`, which is a property of the *world*:
not in the genome, not in the sensor, not anywhere the organism can read. An
arena that makes taste 1 worth −1 requires no change to any organism code at all.

This keeps the sense frame-free, which was the point of the original design:
still no head, no compass, no body-level "the food is over there".

**The width is fixed at 3 from here on**, even though only channel 0 is in use.
Input width is part of the network's shape, so a genome evolved at one width
cannot be loaded into a brain of another. Fixing it now means every genome from
this build forward stays loadable in every future arena, with unused channels
reading zero. The 153 existing graduates load through a column remap (§3).

**Sensing became a field rather than a pointer.** Two modes:

| mode | what a spring reads |
|---|---|
| `field` (default) | every source of a taste contributes a unit bearing weighted 1/d², scaled by a concentration-like Σ1/d. Near sources dominate the direction; a distant source is a faint one. |
| `nearest` | the step-4 sense exactly — the body-level nearest item of that taste, at full strength however far away. |

`field` exists because `nearest` has a discontinuity every time the closest item
changes identity, and *that is the bug that destroyed the shaping signal when
multiple prey were first introduced in step 3*. A summed field has no such jump,
and it is what chemoreception actually is.

`nearest` is kept so the change can be A/B'd against a known baseline rather
than assumed harmless — which, on this project, is the whole methodology.

**Side effects, all currently dormant.** `retarget()` now targets the nearest
item *worth eating*, so a toxin will never be chased on the organism's behalf.
The "prey taken" tally counts meals, not collisions. The reward channel reports
the sign of the energy transfer, which is the same channel it always was rather
than a new danger sense. With all tastes at +1 none of this does anything yet.

---

## 2. Verification

### The trap, and it caught me

`nearest` mode was supposed to reproduce step 4 *exactly*. On a single
trajectory it did not: identical for 55 ticks, then divergent, ending at fitness
140 against 224.

The first difference, at tick 56, was **one float32 ulp** in one commanded
spring length — `6.738296` against `6.738295`. Not a wiring error. The extra
(all-zero) input columns change the inner-loop length, which changes how V8
compiles the accumulation, which moves the last bit.

**Control, on the unmodified step-4 build:** take the champion, move a single
*expressed* weight by one float32 ulp — the smallest change that exists — and
re-run 60 worlds.

```
eco2 baseline      fit 223.0 ±27.2   prey 4.03
eco2 +1 ulp        fit 231.7 ±30.5   prey 4.17
trials whose outcome changed at all:  60/60
```

A single ulp changes every trial. The body is chaotic at machine precision, so
trajectory-level identity was never an available test in the first place, and
the single-run comparison that looked like a 38% regression was measuring
nothing. (First attempt at this control perturbed a *dormant* weight and showed
zero change — a null result that also meant nothing. Two bad instruments before
one good one.)

### The honest test: distributions, not trajectories

Same champion genome, 60 independent worlds each.

```
eco2 (step 4)                      fit  223.0 ±27.2   prey 4.03   life 12.63s
eco3 nearest                       fit  210.6 ±24.8   prey 3.73   life 12.69s
                                   difference: −12.5  (0.34 SEM)
```

Indistinguishable. `nearest` mode reproduces step 4.

### Sense sharpness

`field` mode attenuates a distant signal, so a genome evolved under `nearest`
transfers into it badly unless the saturation constant is set sensibly.

```
senseK 0.35   fit   95.1 ±14.0   prey 1.50
senseK 0.7    fit  123.7 ±15.3   prey 2.00
senseK 1.2    fit  177.0 ±24.0   prey 3.03
senseK 2.0    fit  190.9 ±23.5   prey 3.28     ← 0.9 SEM from step 4
senseK 3.0    fit  149.4 ±15.0   prey 2.50
```

Default set to **1.5**. Note this is a *transfer* curve — the optimum for
evolving in `field` mode from scratch has not been measured and need not match.

### Fresh evolution, 40 generations, 3 seeds

```
seed      eco2     eco3-nearest   eco3-field
12345    236.8        156.9          164.0
777      225.1        174.9          156.5
90210    188.4        226.6          229.1
mean     216.8        186.1          183.2
```

Runs clean, climbs normally, no console errors. **But the between-seed spread
(156–237) is larger than the between-build gap (~30), and n=3.** This does not
establish equivalence of fresh evolution and should not be quoted as if it does.
A real answer needs ~6 seeds and ~500 generations.

### Also confirmed

- Bearing sweep, plasticity ablation and decerebration all still run.
- Old `locomotion-*.json` runs load, remap correctly, and resume.
- `senseMode` and `senseK` are in `WORLD_KEYS`, so changing either marks the
  fitness chart red and re-scores the best-ever. Sensing is task-defining, and
  the step-2 stale-champion mistake must not be repeated through this door.

---

## 3. Genome compatibility

`P` is unchanged; only the column axis moved. `C` went 121 → 169.

`remapW()` maps an old genome's single alignment block onto channel 0, leaves
channels 1 and 2 at zero, and shifts every column from ground-contact onward
right by `(NTASTE − oldNT)·MAXS`. Verified: after loading a step-2 save, 1344
non-zero weights in channel 0 and exactly 0 in channels 1 and 2.

Graduate exports store `genome: packGenome(g)` and therefore pass through the
same remap whenever the ecosystem eventually reads them. The 153 existing
graduates remain usable.

---

## 4. What this sets up, and what it does not

**Set up.** The toxin arena is one sign change in `TASTE_VALUE` plus a taste
assignment at the marked hook in `placePrey()`. Nothing else.

**Not answered, and the interesting part.** Whether the taste→value mapping gets
hardwired into the genome or learned within life. The instruments for that
already exist — the plasticity ablation button, and the option to flip the
mapping mid-run and measure recovery time. That is a Baldwin experiment, not a
demo, and it is the reason to prefer unlabelled channels over labelled ones.

**A caution for the toxin arena.** Fitness must not mention toxins. There is no
legitimate counterpart to the closest-approach shaping term that made chasing
findable, and adding "distance from toxin" to fitness would encode the behaviour
we are trying to discover. Avoidance can only be selected through energy →
lifespan → the gate. Expect it to be much harder to find than chasing was, and
expect that to be correct rather than broken.

**And measure the naive hit rate first.** If toxins are sparse a random-walking
body rarely meets one, there is no pressure, and "failed to learn avoidance" is
indistinguishable from "never needed to". Instrument before world — the lesson
of every mistake in `HANDOFF.md` §7, and of §2 above.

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
