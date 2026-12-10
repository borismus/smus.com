---
title: 'Idea Machine: an antidote to LLM fixation'
posted: Dec 8, 2026
---

Ask almost any LLM to pick a random number between one and ten, and it'll pick seven. Ask a person the same question and expect a far greater variety of answers: seven is still the top choice, but only about a third will pick it. The models have learned the favorite but lost the spread.

When we design something, our first ideas tend to stick. Designers call this fixation, and it has been studied since [at least 1991](https://doi.org/10.1016/0142-694X(91)90003-F). An LLM [could be a cure](https://luminate-research.github.io/) for this problem, but LLMs ["exhibit fixation just as humans do"](https://arxiv.org/abs/2602.20408)! Asked for inventions over and over, a model keeps returning to the same few families of ideas even when told to explore elsewhere.

So I built the Idea Machine, a pipeline that takes in a brief for a physical invention and uses it to repeatedly generate new ideas until the model's favorites are used up, then steers the model away from them to increase diversity. Steering with three distinct strategies found up to four times as many new good families as continuing to ask for more.

<video src="idea-machine-replay.mp4" poster="idea-machine-replay-poster.jpg" autoplay muted loop playsinline controls></video>

<!--more-->

# A short quiz before reading on

Before I explain how the Idea Machine works, a favor, dear reader: please do a short quiz!

One participant wanted a portable electric drum kit he could play outdoors. I'll show you twelve concepts the Idea Machine generated for this brief, picked at random from different stages of the process. Put yourself in this drummer's shoes and choose the three you'd most want, and if you like, the three you'd want the least. Then I'll show you where each one came from. It takes about a minute, and it's anonymous.

[Pick yours →](https://borismus.github.io/idea-machine/quiz/)

It works best if you pick before reading on. Thanks in advance!

# Illustrating LLM fixation

For each brief, I asked Claude for inventions eight at a time, hundreds of times over, and had Codex sort them into families of related ideas (more on how below). I call each brief's growing collection of ideas its idea pile. Each prompt also listed the titles of 24 randomly selected earlier ideas and asked for something different to increase diversity. A handful of families still took over almost every pile: in five of the eight briefs that finished, half of all ideas landed in just two to four families:

![The model's favorite families](favorite-families.svg)
*Half of each pile's ideas land in just a few favorite families.*

The Idea Machine takes this tendency to generate favorites as given. It lets the model use them up, names them as families, and then asks for something outside them.

# How the Idea Machine works

I ran the Idea Machine on ten physical invention briefs, half of which came from friends. Two briefs never reached diminishing returns: a generic fidget toy and a climbing stick clip were still finding new families when I paused them at 3000+ and 2000+ ideas respectively, so the results below cover the other eight. Most of the examples that follow come from a hose-powered sprinkler toy, a brief I wrote with my kids.

![Six families of hose sprinkler toys](pile-examples.png)
*Six families of hose sprinkler toys.*

Here's an overview of the whole process:

![How the idea pile works, and the three strategies and the control that keep going after it stops](idea-pile-process.svg)
*Claude proposes eight ideas at a time. Codex judges each one and files it into a family, and every so often names new families for the ideas that fit none. When 200 ideas in a row bring no new good family, the pile stops, and three strategies and a control try to keep going from there.*

The video at the top is this process running on the hose toy, replayed from its logs. It starts with the real products the research found, then shows Claude's ideas arriving eight at a time with Codex's verdict on each, families forming as Codex sorts them, and the count of families flattening out until the pile stops and the strategies take over. The [replay viewer](https://borismus.github.io/idea-machine/viewer/) does the same for every brief, at your own pace. You can step through a run, open any family, and read any idea next to its picture and Codex's verdict.

## Codex judges what Claude proposes

What constitutes different-but-good? An idea is good if it fits the brief, is feasible, and is novel. Codex judges what Claude proposes, so no model grades its own work. Here are the judging criteria:

1. *Asked-for*: does it do what was asked? Whole, part, or off.
2. *Works*: could it be built, and would it work? Yes, doubtful, or no.
3. *Novel*: is it unlike every real product the research found? Novel, a variant, or the same.
4. *Quality*, 1–5: a judgment score to rank only those ideas that pass the first three criteria.

## Ideas sort into families

After 100 ideas, Codex writes a rule for what makes two ideas different families, and names the first families based on this rule. For the hose-powered sprinkler toy, the rule grouped toys by "primary operating arrangement: the essential way the child carries, controls or uses the toy, and the main motion-and-water cycle that creates the play experience".

Every 100 new ideas, Codex files each one into an existing family by number, 30 at a time. If no definition truly fits, or the model is unsure, it files the idea under 0 ("none"). When 20 or more ideas are sitting in "none", Codex names new families for them that don't repeat or overlap the existing ones.

## The pile stops when new families stop being generated

After 200 ideas in a row bring no new good family (a family with at least one good idea in it), we stop. This is a point of diminishing returns; the model is circling its favorites.

![Good families found as the pile grew for all ten briefs](pile-curves.svg)
*Good families found as the pile grew for all ten briefs. The dot is the last new good family. For eight of them, at least 200 more ideas brought nothing new, and generation stopped; the fidget toy and the stick clip were still finding good families when I paused them.*

Two briefs show the extremes of the range. "A 3D-printable fidget toy" continued to generate new good families after 3000+ ideas, so I paused it before it reached our point of diminishing returns. On the other extreme, I asked for a way to "highlight and annotate a physical book as I read", and the pile found its last new family at idea 320.

Families that turned up late were more novel, but worse on everything else.

![How the judge rated families by when they first appeared in the pile, across all eight briefs](judge-by-order.svg)
*How the judge rated families by when they first appeared in the pile, across all eight briefs. Late families are more novel, but fit the request less often and score lower on quality.*

## A grid of what × how

When the pile stops, Codex also lays its ideas out on a grid with two fixed axes: what kind of thing it is × how it works. Every idea in the pile gets a *what* and a *how*. The first grid is huge and sparse, so we merge similar rows and columns until it's small enough that there are productive-looking gaps inside it:

![The hose sprinkler's grid](grid-compress.svg)
*The hose sprinkler's grid. As first sorted, it's 250 ways of working by 199 kinds of thing, and only 659 of its 49,750 cells hold an idea. After merging similar rows and columns, it's 13 by 13, and 119 of its 169 cells hold ideas.*

A gap is a combination of *what* and *how* that no idea has tried yet, and where no real product sits. The sprinkler's grid has 35 gaps among its 169 cells, a tractable search space.

# Three ways to steer

After the pile stops, how do you get a fixated model past its favorites? The pipeline runs three strategies and compares them against a control, **More of the same**, which just carries on as before. Each strategy, and the control, gets the same Claude budget. (Building the grid and the family list cost extra tokens, which aren't included in this comparison.) The three strategies are:

1. **Fill the gaps**: pick a random gap in the grid and ask for ideas that fit inside it. This borrows from [MAP-Elites (Mouret & Clune)](https://arxiv.org/abs/1504.04909), which keeps the best solution in each cell of a grid of behaviors.
2. **Novelty cells**: tell the model which cells already have good ideas, and ask for something outside those cells.
3. **Novelty families**: tell the model the families found so far, and ask for ideas that don't belong in one of them. The control shows only 24 random titles from the pile, about half of them from the favorite families. This shows every family, with its description.

As an example, *Fill the gaps* was aimed at the gap between *Track and maze playsets* (what) and *Elastic storage and recoil* (how), and came back with this Wind-Up Water Wheel Drag Strip:

![Wind-Up Water Wheel Drag Strip: a hose-driven water wheel winds up a launcher that sends a toy car under spray arches](example-windup-water-wheel-strip.png)
*Directionally useful, but note the Escherian gears.*

*Novelty cells* and *Novelty families* are forms of [novelty search (Lehman & Stanley)](https://www.cs.ucf.edu/eplex/papers/lehman_ecj11.pdf), which rewards novelty over goal maximization. The former uses the grid as its measure of difference, while the latter uses the families.

All of these methods are adjacent to Quality-Diversity search, which looks for a collection of answers that are good and varied rather than one best answer. A relative of the Idea Machine is [QDAIF](https://qdaif.github.io/), where a language model generates candidates, and then judges them on the basis of 1) how good each one is and 2) where it sits on fixed axes, trying to maximize spread across the space.

## Sorting everything again, blind

Once the strategies and the control spend their budgets, the pipeline sorts everything again from scratch: the good ideas from the pile and from everything made after the stop, all shuffled together using a fresh rule for what makes two families different. The sorter doesn't know where any ideas came from, and this process creates a different set of families from the original one. It gives us an honest comparison of each method of generating ideas: the original pile, the control, and each of the strategies.

# Steering finds more new families than asking again

Asking for *More of the same* (the control) found 10 new families across eight briefs. *Novelty cells* did about the same (13); *Fill the gaps* found 29 and *Novelty families* 43.

![New families found after diminishing returns by each strategy and the control, with the same Claude budget for each of the eight briefs](results-new-families.svg)
*New families found after diminishing returns by each strategy and the control, with the same Claude budget for each of the eight briefs. No single strategy wins every brief.*

![Every idea made after the stop, judged together without the judge knowing which strategy made which, across all eight briefs](judge-by-arm.svg)
_Every idea made after the stop, judged together without the judge knowing which strategy made which, across all eight briefs. **Novelty families** made the most novel ideas, and the ones that least often fit the request or work. **More of the same** scores best on everything except Novelty._

Which strategy wins depends on how you count. Counted on the grid, *Fill the gaps* put good ideas in 92 new cells across eight briefs, *Novelty cells* 50, *More of the same* 15 and *Novelty families* 7. Counted on families, *Novelty families* jumps from last to first. *Novelty families* strayed furthest from the favorites, but its ideas fit the brief and worked less often.

Importantly, the strategies and the control each found *different* new families. Of the 83 new families across all eight briefs, only 11 were found by more than one of them, and most (54) hold a single idea, which suggests we're exploring the long tail of this idea space. Each strategy is like a lens that brings a different part of that space into view. If you have the opportunity, run several.

# What's next

**Better axes.** I fixed the grid's two axes in advance: how it works × what kind of thing it is. For the sprinkler toy, ideas spread over most of the grid. For the drum kit, 95% of ideas worked the same way (a sensor detects the hit), so the grid was effectively one row, and its gaps were all about mechanism. The fix is to choose the axes from the pile, the way families are dynamically chosen: pick the two that spread the ideas most evenly.

**Fit the method to the brief.** The fidget toy's brief was so open that we never reached diminishing returns, while the book highlighter was perhaps too narrow. Would a more robust up-front calibration interview with the brief provider be able to help here?

**More briefs.** If there's something you wish existed and can't buy, [email me](mailto:boris@smus.com) an invention brief. If it's interesting, I'll run it on my spare tokens and share what the machine finds.

**More descriptive titles.** Every prompt in the pile listed the titles of 24 earlier ideas and asked for something different. In a side test, that reminder worked when the titles said how each idea works: for the soil dryness meter ("Heat-Pulse Twin Needle", "Gauge Tensiometer Stake"), it cut the share of new ideas landing in the five favorite families from 83% to 36%. For the hose toy it barely helped (59% to 53%), because its titles named a costume. "Snapping Crocodile Log" and "Hose-Powered Drummer Frog" are the same kind of toy, a figure staked to the lawn that moves a jointed part while it sprays, so asking for something different got another character doing the same thing. Describing each idea in a line fixed it (30%). The next version should ask for a descriptive title for every idea, whatever the brief.

**Grounding.** I chose physical inventions on purpose, because they can eventually be checked against the real world in a way that a slogan or an app idea can't. For now, everything here is still in concept space: each idea is a paragraph and a picture, and the judge's "would it work?" is an educated guess (see the Escherian gears). But every idea already lists the parts you'd print and the parts you'd buy. The next step is to check the most promising ones in simulation, and then actually print a few.

# Wrapping up

Back to the LLM's affinity for seven. The Idea Machine can dig up the threes and the nines. Whether anyone wants them is a different question, and one Codex can't answer, hence the quiz. Do people want what the model thinks of first, or the stragglers?

My guess is that readers will prefer the early families most and the after-the-stop families least. I'm also slightly concerned that y'all aren't that into portable drum kits. But anyway, if you haven't yet, [take the quiz](https://borismus.github.io/idea-machine/quiz/). I'll update this post with a first look at 10 responses and, if we get there, a meatier one at 50.

If you want to look at a whole pile, every idea, family and strategy for all eight briefs is in the [replay viewer](https://borismus.github.io/idea-machine/viewer/). Thanks for reading. As always, I'd love to hear your thoughts.

<script>
(function () {
  // Pass on where the reader came from to the quiz links: ?src= on the post's URL if given, else the referring site.
  var p = new URLSearchParams(location.search).get('src'), r = '';
  try { r = document.referrer ? new URL(document.referrer).hostname.replace(/^www\./, '') : ''; } catch (e) {}
  if (r === location.hostname) r = '';
  var src = (p || r || 'smus.com').toLowerCase().replace(/[^a-z0-9._-]/g, '').slice(0, 60);
  document.querySelectorAll('a[href*="idea-machine/quiz"]').forEach(function (a) {
    var u = new URL(a.href); u.searchParams.set('src', src); a.href = u.href;
  });
})();
</script>
