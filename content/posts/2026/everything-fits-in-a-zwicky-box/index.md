---
title: Everything fits in a Zwicky box
posted: Nov 28, 2026
---

Working on [Invention Cards](https://invention.cards), I got used to seeing in retrospect how saddle, stirrups and lance add up to a [mounted knight](https://invention.cards/story/knights/). Going forward is harder: given a pile of parts and a vague goal, what do you build?

In a [famous briefing](https://www.ausairpower.net/JRB/strategic_game.pdf), John Boyd asked his audience to picture four scenes. Imagine a ski slope, a motorboat towing a water skier behind it, a bicycle, and a toy tank. What could you create by taking these objects apart and reusing their parts? Then Boyd told the audience which parts to take. Once he'd handed you the skis, motor, handlebars, and treads, it was much easier to see the snowmobile. But how can we systematize this act of decomposition and generation? Could an AI tool help you choose the parts and propose assemblies?

<!--more-->

I went down a rabbit hole reading about systematic invention, from Koestler's *The Act of Creation* to Altshuller's [TRIZ](/books/and-suddenly-the-inventor-appeared-by-genrikh-altshuller/). The method I settled on was Fritz Zwicky's morphological box, because it was the most mechanical. The idea is simple enough: write down the axes of a design space, list a few options for each, and see what you get by combining them.

This seemed like a fine job for a million eager interns. So I built a tool that takes a design brief, draws up a Zwicky box, and puts a model to work on the combinations. The model couldn't rule anything out: every combination, it said, could be made to work. But the box it drew up was good to argue with: every time I said what was wrong with it, I learned something about what I actually wanted to build.


# From a design brief to a Zwicky box
Here is a generic Zwicky box for the space of two-person recreational boats:

| Axis       | Option 1       | Option 2       | Option 3             | Option 4  |
| ---------- | -------------- | -------------- | -------------------- | --------- |
| Hull       | 🔵 🟩 Monohull | 🔶 Catamaran   | Trimaran             |           |
| Material   | 🔶 Fiberglass  | 🟩 Aluminum    | 🔵 Inflatable fabric | EPS       |
| Propulsion | Electric motor | 🔵 Human power | 🟩 Combustion engine | 🔶 Sail   |
| Steering   | Pedals         | 🟩 Wheel       | 🔶 Tiller            | 🔵 Paddle |

A candidate design combines one option from each axis-row. I've marked three with symbols:

- 🔵 Inflatable tandem kayak: monohull / inflatable fabric / human powered / paddle to steer
- 🔶 Fiberglass sailing catamaran: cat / fiberglass / sail / tiller to steer
- 🟩 Aluminum motorboat: monohull / aluminum / combustion engine / wheel to steer

All three are boats you could buy today. The promise of the method is in the cells nobody has marked: an EPS trimaran with an electric motor and pedal steering is just as valid a row. Even this small box holds 3 × 4 × 4 × 4 = 192 combinations.

My tool builds boxes like this from a design brief. A copilot first interviews me to pin down what I want, then proposes axes and options. I can edit the box directly, or ask the copilot to make changes for me. I tried it on everything from scenario planning to a logo for the Anarresti publishers in [Le Guin's *The Dispossessed*](/books/the-dispossessed-by-u-k-le-guin/). Here I'll stick to one problem: a small electric foiling boat, a sequel to my [current efoil project](https://foil.zone/t/the-efoil-of-theseus-september-2026-update/27155).

# Move settled choices into the brief
The general-purpose box above puts a kayak, a catamaran, and a motorboat into the same space. That's useful early on, when you're still deciding what kind of boat you want. But I'd already decided on an electric foiling monohull. Those choices belong in the brief as constraints, not in the box as axes. My brief was:

> Design a cheap car-toppable electric foiling monohull for two that keeps the riders dry.

Material-wise, I lean toward EPS since that's what my efoil is made of, but I'm not sure that's feasible given the additional constraints on this boat design, so I kept this open question as an axis with multiple options.

That left a more interesting set of narrower questions. How does a hull small enough to carry on a car roof have enough volume to float two people at rest? What happens as the boat lifts onto its foils and settles back down? How do the riders stay dry during that transition? And once we’re back on the beach, what do we do with the foils sticking out of the bottom? Questions like these became the rows of the next box.

# Turn open design questions into functional axes
In a **descriptive box** like the one above, the choices give an object that can easily be pictured. This is handy for comparing boats that already exist.

For my own boat, I got further by asking what jobs the design had to do. Take main foil geometry. "T-foil or V-foil?" gives two shapes to pick from. "How does the boat regulate its height?" gets at why one might choose one or the other. A surface-piercing V-foil loses submerged area as the boat rises, which reduces lift, but a fully submerged foil has no such self-correction, so it needs something like a surface-following wand to adjust a flap on the foil. Once that axis is rephrased as a job though, we can see other options, like using sensors to measure ride height and orientation and a control system to actuate the same flap.

| Job| Way 1| Way 2| Way 3|
| ------------------------------------------------- | --------------------------------------------------- | --------------------------------------------- | ------------------------------------------ |
| Regulate ride height                              | Let a surface-piercing V-foil shed lift as it rises | Use a surface-following wand to move a flap   | Use sensors and an actuator to move a flap |
| Support two riders at rest                        | Spread buoyancy across a wide, shallow hull         | Use a narrower hull with greater draft        |                                            |
| Keep spray off the riders                         | Deflect spray at the hull with spray rails          | Intercept it with a shield ahead of the seats | Shelter the riders in an enclosed cockpit  |
| Get the foils clear for transport                 | Swing up against the hull                           | Fold into a recess inside the hull            | Detach from the hull                       |
| Keep the hull light enough to easily lift | EPS foam core                                       | Inflatable                                    |                                            |

A descriptive box lists parts; a functional box lists jobs. A job invites answers a list of parts never would: nobody would write "sensors and an actuator" on a list of foil shapes. The last row is still really a materials question. I kept it because it's the one I hadn't settled.

# Keep the box small
An early version of my foiling-boat box quickly grew to eleven axes and 5.8 million combinations. I wasn't worried at first. The method has an answer for big boxes: check every pair of options across axes and strike out the ones that can't coexist, so most of the millions fall away. [Tom Ritchey](https://www.swemorph.com/ma.html), who developed a computer-aided version of the method in the 90s, calls this Cross-Consistency Assessment (CCA), and it sounded like exactly the job for my eager interns.

It didn't work. Take the pair that looked hardest: a V-foil that folds flat inside the hull. A V is wide and deep, and a boat small enough to car-top has little room inside for it. The model called it a tension, not a contradiction, and proposed a fix in the same sentence: "independently folding legs and a shallow longitudinal recess can ease the fit." To be fair, it may be right; I draw that boat below. But that was the pattern. I ran the six pairings in the grids below through four versions of the prompt: twenty-four judgments, no contradictions, and every tension came with its own fix. The same held for every other box I tried over hundreds of CCA comparisons, except for a few pairs that clashed by definition, e.g., a device can't be both stationary and a travelling companion. Nothing got struck out, so 5.8 million stayed 5.8 million.

So I aim to keep the box small to begin with: at most five axes, ideally fewer. When the copilot wants to add an option to an axis, it also suggests which existing one to retire.

A small box still holds a thousand boats, more than anyone will read. What it buys me is a box I can take in at a glance, small enough to spot the pairs of axes I actually want to compare.

# Cross two axes, hold the rest fixed
I wanted to compare two things about the boat: how it holds a steady height on the water, and what I do with the main foil back on the beach. I can put those two jobs on a grid. But if I leave the rest of the box open, each square still contains a whole family of possible boats:

![Same two jobs, other design choices left open](boat-ride-height-and-stowage-open.png)

The copilot generated these concepts and drew them. Look at the bottom-right square: a stubby runabout and a long, narrow tandem. Both use a wand to regulate ride height, and both have detachable foils. Two boats can agree on everything this grid shows and still be quite different boats.

Now read across the bottom row. I wanted to compare three ways to stow a foil, but along the way I also acquired a different hull and a bubble canopy. If one boat caught my eye, it was hard to say what I liked about it.

So I picked one way to do each of the three remaining jobs: a wide, shallow hull supports the riders at rest, spray rails deflect water, and an EPS foam core keeps it light enough to lift. I used the box UI to redraw the illustrations for each cell. Now it's the same boat in every square, and the only differences are the two I wanted to compare:

![Same boat in every square](boat-ride-height-and-stowage-fixed.png)

All three bottom sketches use a wand that skims the surface and adjusts a flap on the foil. On the left, the foil swings up alongside the hull. In the middle, it folds into a recess inside the boat. On the right, you pull it off and carry it separately.

Now look at the top-middle square. In the first grid it was empty: none of the generated concepts folded a V-foil inside the hull, and it's the pair the model called a tension. Here it fits neatly into the footwell. But it's just a sketch, and the V fits because the copilot drew it small. Real foils can be huge: a V that lifts two people may be wider than the boat. Whether it folds into the footwell, or whether the hinge clears the seats, the box can't say. That's as far as it goes.

# The design spiral
I started out imagining a million eager interns exploring every combination. They couldn't even rule combinations out. Look again at Boyd's briefing: he pulled the skis, motor, handlebars and treads off himself, and only then asked "What do we have?" He called the two steps analysis and synthesis. The model was happy to synthesize. The analysis, deciding which parts and which questions, was left to me.

Naval architects draw this as a spiral:

![Adaptation of Evans's design spiral](design-spiral.svg)
*Adaptation of Evans's design spiral (1959), via [naval-architecture.blogspot.com](https://naval-architecture.blogspot.com/2014/04/the-design-spiral.html)*

The design goes round the same stations again and again: mission, proportions, stability, weight, powering, cost. Each lap pulls the boat apart and puts it back together, tighter and more numerical than the last. A Zwicky box is the outermost lap, early in concept design, where every option is still a sentence. At that resolution everything fits, so the model never found a contradiction. It's not that it was a bad judge; it's that there wasn't enough meat to be judged yet.

So the box left me with two questions, and I'm working on both.

The first is about people. The box helped me because I was deep in it. Would it help a model design for someone who never sees the box at all? That's the next experiment.

The second is about physics. The next lap needs numbers the box can't give: weights, buoyancy, whether that hinge actually clears the seats. I'm working on that in parallel.





