# What you're looking at — a plain-English guide

A guide to the locomotion simulation: what the shapes and colours mean, what the
rules are, and what is and isn't decided in advance. No equations.

---

## The short version

A population of forty small creatures is being evolved to chase food. Each creature
is nothing but a handful of weighted balls connected by springs, driven by a tiny
nervous system. Nobody designed the creatures — their shape, their gait, and their
nervous wiring are all found by trial and error across generations, and each
individual also adjusts itself a little during its own lifetime.

The main window follows one creature. The strip below shows five of its rivals, and
the panel at bottom-left draws the path it has walked.

---

## The pieces of a creature

### Balls (nodes)

Each ball has **weight** and **grip**, and both are inherited traits that evolution
tunes.

- **Size on screen = how heavy it is.** A big ball is a heavy ball.
- **Colour = how much grip it has on the ground.**
  - **Pale blue-green** — slippery. Slides freely.
  - **Pink-red** — grippy. Holds fast where it touches.
  - Anything between the two is intermediate grip.

So a creature drawn with one big pink ball and two small blue ones has evolved a
heavy anchor and two light skids. That combination is common, and it's how a lot of
them turn: pivot on the anchor, swing the skids around.

**An amber ring around a ball means it is touching the ground right now.** That's the
single most useful thing to watch, because grip only does anything while a ball is
down and bearing weight.

A ball has no "foot" or "hand" status. There are no feet in the code. There are only
balls, some of which happen to spend more time on the ground than others.

### Springs

A spring is a connection between two balls that has a **natural length** — a length
it's happy at. Push the two balls closer and it pushes back; pull them apart and it
pulls back. It's a rubber band that can also push.

Every spring has a stiffness (how hard it resists) and, crucially, a **gain** — how
much the nervous system is allowed to change its natural length on the fly.

**Thickness on screen = roughly how strong that spring is** (stiffness for bones,
gain for muscles). A thick line is doing serious work; a thin one isn't.

### Are there rigid springs, like bones? Yes — sort of, and this is the interesting part

**There is no rigid element anywhere in this simulation.** Nothing is a solid rod.
Everything is springy.

What there *is*: a spring whose gain is essentially zero. The nervous system can
shout at it all it likes and its natural length never changes. It just holds two
balls a fixed distance apart and resists being deformed. **That is a bone**, in every
way that matters — it's structure, not actuation.

- **Grey-blue lines are bones.** Stiff, unpowered, structural.
- **Coloured lines are muscles.** Their natural length is being actively driven.

The reason this matters: *bone and muscle are not two different things in the code.*
They're the same object with a dial on it, and mutation can turn that dial in either
direction. A muscle can become a bone over generations, and a bone can wake up and
become a muscle. Which parts of a creature are skeleton and which are motor is
something evolution decides, not something I decided.

A stiff bone draws as a thicker grey line than a floppy one, so you can see which
struts are load-bearing.

### Muscle colour tells you what it's doing right now

Muscles change colour continuously as the creature moves:

- **Red** — currently *shorter* than its natural length. Bunched up, compressed.
- **Teal** — currently *longer* than its natural length. Stretched out.
- Muddy in-between colours mean it's near its resting length.

So a walking creature flickers red and teal as muscles take turns bunching and
stretching. If you watch one muscle and see it cycling red-teal-red-teal steadily,
you're watching a rhythm — and that rhythm is a real finding, because **nothing in
this simulation provides an oscillator.** There is no metronome, no wave generator,
no built-in stepping pattern. Any rhythm you see had to be built out of nerve cells
wired back onto themselves. That's genuinely hard, and when it appears, it appeared
on its own.

Muscles come in two flavours, which you can't see directly but can infer: some
shorten when told to fire, some lengthen. Both exist in nature and neither is
privileged here.

**Watch for two lines running between the same pair of balls.** That's an antagonist
pair — two muscles pulling against each other across one joint, exactly the way your
biceps and triceps work. Nothing in the code asked for that arrangement. It shows up
because it's useful.

---

## The world

**The ground** is drawn as a faint grid, fading out with distance so it frames the
creature rather than filling the screen. Every fifth line is slightly brighter, as a
scale reference. When terrain roughness is turned up, the grid stops being flat and
undulates — and the creature really is walking on that surface, with slopes that can
be too steep to grip.

**Shadows.** The light comes from off to one side rather than straight overhead, so
**a ball's shadow is displaced from the ball in proportion to how high it is.** The
gap between a ball and its shadow *is* the ground clearance:

- **Shadow tucked right under the ball, dark and sharp** — that part is planted.
- **Shadow drifting away, larger and softer** — that part is lifted, and the further the shadow has drifted, the higher it is.

A faint line joins a raised ball to its shadow, which reads as the light ray casting
it. This turns out to be far more legible than a shadow directly underneath, because
a creature lying flat on the ground would simply cover its own shadow and you'd see
nothing.

There is also a soft pool of light on the ground beneath the creature. That is
there for a practical reason: the world is otherwise bare grid lines on black, and a
dark shadow needs something lit to be dark *against*.

**Footprints.** Every ball leaves a fading mark where it touches, colour-matched to
that ball's grip, lasting a couple of seconds. These are worth studying:

- **Discrete, separated prints** — the creature is *stepping*. Lifting and placing.
- **A continuous smear** — the creature is *dragging* that part of itself along the ground.

Most evolved creatures do both at once, stepping with some balls and dragging others.
The pattern of prints is the clearest picture of the gait you'll get.

**The prey** is the glowing amber dot, with a thin stalk down to the ground so you can
judge where it actually is in three dimensions. It drifts slowly on its own, and once
the creature gets close it runs away, faster the closer the creature gets. If it's off
the edge of the view, an amber arrowhead appears at the screen edge with the distance
to it.

Every so often the prey vanishes and reappears somewhere else, at a fresh random
distance and a fresh random direction. This is deliberate: it stops a creature from
succeeding by learning to always run one particular way. It has to actually steer.

---

## The nervous system

Each creature has a small brain, built in two levels.

**Every muscle has its own local nerve cell**, which is aware of a very small world:
how stretched that one muscle is, whether the two balls at its ends are touching the
ground, whether things are going well at this instant, and whether that muscle
happens to be pointing toward the prey. That's all. It doesn't know where the
creature is, which way is north, or what the rest of the body is doing.

**Above them sits a pool of eight "brain" cells.** These never see raw sensors at all.
They only get the summarised reports coming up from the local cells, plus a few
whole-body signals — roughly how fast it's going, how much of it is on the ground,
how close the prey is. They send instructions back down.

This is arranged the way real nervous systems are, and it makes a specific experiment
possible: the **decerebrate** button silences the brain pool entirely while leaving
every local reflex loop running. Some evolved creatures barely notice — they're run
from the periphery. Others collapse instantly — they're run from the centre. Which
one a lineage becomes is not specified anywhere; different runs come out differently.

**There is no compass and no head.** This is worth dwelling on, because it's the part
people find most surprising. The creature is never told "the prey is to your left."
Nothing in the code even defines which end of a creature is the front. What each
muscle gets is a single number: *am I, personally, pointing toward the food right
now?* Steering has to be assembled out of a body's worth of those little local
answers. That it works at all is the main result of this stage.

---

## Learning versus evolution — two different clocks

These are easy to confuse and they do completely different jobs.

**Evolution** works between generations. The best performers become parents, their
genes get shuffled and mutated, and the next forty creatures are built from that.
This changes body shape, muscle placement, grip, and the starting wiring of the
nervous system.

**Learning** happens inside a single life. Connections in the nervous system shift
while the creature is moving, based on whether things are going well. **What it learns
is not passed on.** Every creature is born with exactly the wiring its genes specify
and dies with whatever it worked out — the slate is wiped.

So what evolution can actually improve is *the starting point and the rules for
learning*, not the learned result. It's the honest version: no inheritance of acquired
characteristics.

A lineage can also evolve **not** to learn — the learning rates can go to zero and the
gait can be hardwired. That's a legitimate outcome and the simulation doesn't push
either way. The **ablate plasticity** button measures which way it went, by re-running
the same creature with learning switched off and comparing.

---

## Energy, in the newer version

In the metabolic version, each creature has an **energy reserve**, shown as a bar at
the bottom-left of the main view with a tick mark at the level it was born with.

- **Teal** — above birth level. It's ahead.
- **Green** — healthy.
- **Amber** — below a third. In trouble.
- **Red** — starved. It's dead.

Energy drains three ways: the actual mechanical work its muscles do, the energy lost
as heat when the body thrashes around, and a constant upkeep proportional to how heavy
it is — paid whether it moves or not. Eating restores it. Hitting zero kills it.

This is why "flailing" matters. Waving a heavy limb around isn't free any more; it has
to earn its keep. And a generation now ends when the last creature starves, so how
long a creature lives is a *result* rather than a setting.

One number worth knowing: a creature that never moves at all survives about 29
seconds on its birth reserves. If you see lifespans longer than that, the population
is genuinely feeding itself. Shorter, and they're still living off savings.

---

## The panels

**The strip of small views** shows the top-ranked rivals, labelled with rank, score
and prey taken. A creature that has starved is labelled dead.

**The track map** at bottom-left draws where things have been: **teal is the
creature's path, amber is the prey's**. Dots mark current positions. This is where
chasing becomes obvious — you'll see the teal line hook and curve after the amber one.

**The charts** on the right, top to bottom:

- **Fitness** — teal is the best creature each generation, amber is the population average. A **red vertical line** marks a generation where you changed the world with a slider; comparisons across that line aren't apples to apples.
- **Plasticity** — how much learning the population is doing. If this climbs, evolution is choosing to learn.
- **Morphology** — teal is average number of balls, amber is average number of muscles.
- **Turning** — how much the creatures are changing direction.
- **Lifespan** — average seconds survived, in the metabolic version.

---

## What was decided in advance, and what wasn't

This is the whole point of the project, so it's worth being precise.

**Given by me:** balls with weight, springs, gravity, friction against the ground,
nerve cells, and the ability to sense where food is. That last one is a deliberate
concession — evolving eyes was out of scope.

**Not given, and found instead:** the number and arrangement of balls; where muscles
go and how strong they are; which connections end up as bone and which as muscle;
how heavy each part is and how much grip it has; the gait; the rhythm, with no
oscillator provided anywhere; how to steer, with no compass and no defined front;
whether to learn at all or hardwire everything; and whether to be controlled centrally
or by local reflexes.

Everything in that second list is something the creatures worked out. When you watch
one lurch across the grid, that lurch is not a behaviour anybody programmed. It's
what survived.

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
