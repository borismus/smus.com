---
class: split
type: book
---

---
title: The Nature of Technology by W. Brian Arthur
rating: yes
posted: Dec 14, 2026
cover: /assets/book-covers/nature-of-technology.jpg
---

W. Brian Arthur's *The Nature of Technology* starts from the observation that there is no "-ology" of technology. We understand a CPU down to the electrons, and we know the history of the invention of CPUs in detail, but we lack a unified narrative of the process of technological invention and discovery. In this we are like pre-Darwinian naturalists: plenty of species catalogued, but no theory of how they came to be.

This book fits into my recent binge on systematizing invention, a good addition to [TRIZ](/books/and-suddenly-the-inventor-appeared-by-genrikh-altshuller). It's long been on my to-read list and I found the first half well worth it. In it, Arthur lays out a compelling scaffold for how technological assemblies unfold via sub-assemblies of other technologies harnessing a pool of natural phenomena. Newly invented technologies reveal new natural phenomena, leading to yet more technologies. This results in a self-reinforcing feedback loop. The second half frames the economy as an expression of its technologies. It's provocative but light on mechanism, reading more like an abstract thesis than a practical model.

*The Nature of Technology* also gave me ideas to fix a weakness of [invention.cards](https://invention.cards): edges between inventions can mean many different things depending on context. What if we embrace the assembly and phenomenon model?

# Technologies as assemblies
Arthur invokes Samuel Butler's *Darwin Among the Machines*, a half-joking attempt to apply evolution and natural selection to technology:

> There is nothing which our infatuated race would desire more than to see a fertile union between two steam engines […] but the days of flirtation, courtship, and matrimony appear to be very remote.

Unlike living organisms, new technologies don't result from remixes of their parents subject to mutation. No series of tweaks to a radio gets you radar, even though the two share most of their parts. Instead, new technologies are *combinations* of existing ones. A jet engine is made out of a compressor, a combustor, and a turbine, and each of those is an assembly too. The nesting also goes upward: the engine sits in an aircraft, the aircraft in a carrier air wing, the air wing in a carrier group.

If invention is combination, the most interesting combinations come from distant fields. Specialists (Isaiah Berlin's hedgehogs) search their own field for incremental improvements. Foxes range widely and spot components a specialist would never think to look for.

Arthur's assembly model answers "what is this made of?" but not "what makes it work?" That brings us to natural phenomena.

# The natural phenomena feedback loop
Arthur's second ingredient is that every assembly harnesses at least one natural phenomenon to function. A hammer harnesses the transfer of momentum. A laser harnesses stimulated emission, which nobody could use until we understood the deep nature of light. Newly harnessed phenomena are what inject energy into the assembly tree.

Natural phenomena form a kind of heap. Some lie on the surface and get found by accident: early humans carried fire home from lightning strikes long before anyone could start a fire on their own, and anyone who struck flint against stone saw it break into a sharp edge. Others, like electromagnetic induction, are buried deep, and reaching them takes tools. Faraday needed a battery and a galvanometer to dig it out.

The loop closes because the tools we use to dig are themselves technologies. Two examples:

1. The [cathode-ray tube](https://invention.cards/cathode-rays) (assembly) was a glass vacuum tube built to study electrical discharge in rarified gases. In 1895, Wilhelm Röntgen noticed a screen across the room glowing even though the tube was wrapped in black cardboard: [X-radiation](https://invention.cards/x-rays) (phenomenon). Within months, that radiation was harnessed to create the X-ray machine (assembly).
2. The [microscope](https://invention.cards/microscope) (assembly) was refined by Antonie van Leeuwenhoek, a draper who got into lenses by inspecting cloth through magnifying glasses. In the 1670s, he pointed his single lens microscopes at pond water and dental plaque and saw swarming "animalcules": [bacteria](https://invention.cards/bacteria) (phenomenon). Almost two centuries passed before Pasteur and Lister tied microbes to spoilage and infection, which led to [pasteurization](https://invention.cards/pasteurization) and [antiseptic surgery](https://invention.cards/antiseptic-surgery).

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 740 290" width="100%" style="max-width:740px" font-family="ui-sans-serif, system-ui, -apple-system, 'Segoe UI', Helvetica, sans-serif" role="img" aria-labelledby="loop-t loop-d">
<title id="loop-t">The technology–phenomena feedback loop</title>
<desc id="loop-d">Natural phenomena are harnessed by technologies. Technologies reveal new phenomena and assemble into further technologies.</desc>
<defs>
<linearGradient id="loop-gP" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#fff6e6"/><stop offset="1" stop-color="#fde2b3"/></linearGradient>
<linearGradient id="loop-gT" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#eef5fe"/><stop offset="1" stop-color="#cde0f9"/></linearGradient>
<filter id="loop-sh" x="-20%" y="-30%" width="140%" height="170%"><feDropShadow dx="0" dy="2" stdDeviation="3" flood-color="#000" flood-opacity="0.12"/></filter>
<marker id="loop-aP" viewBox="0 0 10 10" refX="10" refY="5" markerUnits="userSpaceOnUse" markerWidth="11" markerHeight="11" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#c27a12"/></marker>
<marker id="loop-aT" viewBox="0 0 10 10" refX="10" refY="5" markerUnits="userSpaceOnUse" markerWidth="11" markerHeight="11" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#2f6fbf"/></marker>
</defs>
<g fill="none" stroke-width="2.2" stroke-linecap="round">
<path d="M175,120 C220,48 380,48 425,120" stroke="#c27a12" marker-end="url(#loop-aP)"/>
<path d="M425,180 C380,252 220,252 175,180" stroke="#2f6fbf" marker-end="url(#loop-aT)"/>
<path d="M570,134 C645,96 645,204 570,166" stroke="#2f6fbf" marker-end="url(#loop-aT)"/>
</g>
<g font-size="14" font-style="italic" fill="currentColor" opacity="0.7">
<text x="300" y="54" text-anchor="middle">harnessed by</text>
<text x="300" y="262" text-anchor="middle">reveal</text>
<text x="634" y="150" dominant-baseline="central">assemble into</text>
</g>
<g filter="url(#loop-sh)">
<rect x="40" y="120" width="190" height="60" rx="14" fill="url(#loop-gP)" stroke="#c27a12" stroke-width="1.5"/>
<rect x="380" y="120" width="190" height="60" rx="14" fill="url(#loop-gT)" stroke="#2f6fbf" stroke-width="1.5"/>
</g>
<g font-size="17" font-weight="600" text-anchor="middle" dominant-baseline="central">
<text x="135" y="150" fill="#7a4a06">Natural phenomena</text>
<text x="475" y="150" fill="#1c4a85">Technologies</text>
</g>
</svg>

Arthur also frames invention as matching. On one side is supply: the phenomena we've learned to harness. On the other is demand: human purposes, or what Clayton Christensen called "jobs to be done."

# Implications for invention.cards
The late 2026 version of [invention.cards](https://invention.cards) treats technologies as black boxes joined by arrows with vague semantics. An arrow from card A to card B says only that A mattered to B somehow. Steam engine → locomotive means the locomotive contains a steam engine. Newcomen engine → Watt engine means Watt improved on Newcomen's design. Telegraph → telephone means Bell was tinkering with one when he found the other. It even stretches to cover stone tools → art, a link so loose that the arrow can only mean "somehow, eventually." This vagueness is my least favorite part of the project.

The flexibility of edges between cards does have clear benefits. It allows for a loose web of card types all enmeshed into something resembling a technological tree. Many existing cards wouldn't fit the narrower physical assembly model: pasteurization is a process, not an assembly; discovering a planet is neither an assembly nor a phenomenon, and invention.cards is drawn from [Asimov's Chronology of Science and Discovery](/books/asimovs-chronology-of-science-and-discovery/), which has dozens of such discoveries.

Arthur's model suggests a revision of invention.cards focusing on physical assemblies and the natural phenomena that enable them. An Arthur-inspired tech tree could have much clearer bones:

1. **Inventions are assemblies.** Instead of opaque nodes, an invention card has a list of sub-assemblies. A snowmobile has treads for traction, skis for sliding, handlebars for steering, and an internal combustion engine for power.
2. **Every card defines a job to be done.** Both a jet engine and a propeller satisfy the job "provide thrust." Both handlebars and a steering wheel satisfy "direct heading." By specifying jobs, you can turn the tree from a visualizer into a combinatorial generator. Instead of just tracing history backwards, you can query across branches: what else can do this job?
3. **Every card names the phenomenon it harnesses.** A microwave oven harnesses dielectric heating; a compass, geomagnetism. Jobs ask what else can do this job; phenomena ask the reverse: what else could this effect be good for?

I've started prototyping an Arthur-inspired version of invention.cards, and it's already hitting a problem. Arthur deliberately defines technology broadly, as any means to fulfill a human purpose, processes included. But the graph needs to tell two relations apart: a locomotive *contains* a furnace, while steel *requires a furnace to make*. Tooling, refining, and the Bessemer process belong in a separate manufacturing graph, not the assembly tree. There is also the awkward question of whether to include the consumables in the assembly graph. Does a jet engine also "contain" kerosene?

---

In 1821, sick of error-riddled astronomical tables, Charles Babbage exclaimed: "I wish to God these calculations had been executed by steam." Steam was his era's **wonder-domain**, the default answer to every hard problem. Babbage's Difference Engine ended up hand-cranked, and a crucial idea for his later Analytical Engine came not from steam, but from weaving: the Jacquard loom's punched cards, which told the loom which threads to lift.

"I wish this were done by AI" is our steam. Arthur's book is a reminder to look past the wonder-domain of our era, at the whole map of phenomena and technologies. The breakthrough you need may already be ordinary in a field you never thought to explore.


---
title: The Death of Ivan Ilyich by Lev Tolstoy
rating: yes
posted: Oct 31, 2026
headline: Is Memento Mori Futile?
cover: /assets/book-covers/death-ivan-ilyich.jpg
---

On graduating from law school, Ivan Ilyich outfits himself with fashionable clothes and a medallion inscribed *respice finem*: consider the end. Then he dines at a first-class restaurant. Decades later, dying in agony, he finally asks whether he has lived wrongly. What troubles me is that he already had the warning: he wore it.

The plot is minimal: a judge falls ill and dies over a few months. His life, Tolstoy tells us, was "most simple and most ordinary and therefore most terrible" (самая простая и обыкновенная и самая ужасная). Tolstoy savages Russian officialdom for its conformism, pretense, and default drift toward money, power, and status (see [[The Inner Ring by C. S. Lewis]]). The [EconTalk episode](https://www.econtalk.org/lives-wasted-and-well-lived-david-wolpe-on-the-death-of-ivan-ilyich/) inspired me to read it first. I wanted to form my own opinion before hearing Roberts and Wolpe.

# Living "comme il faut" (as one should)
The novella opens not with Ivan's death per se, but with others' reaction to his death. Many of his friends are inwardly pleased that they're still kicking, and jockey for promotion to fill the vacancy, while his wife seeks to squeeze more pension out of the state. Yet outwardly all put on a mask and work hard to act the way one should at a somber memorial service.

Ivan's entire outward existence is based on social expectation. His house looks like every other "almost-rich" house:

> In reality, it was just what is usually seen in the houses of people of moderate means who want to appear rich, and therefore succeed only in resembling others like themselves: there are damasks, dark wood, plants, rugs, and dull and polished bronzes — all the things people of a certain class have in order to resemble other people of that class.[^1]

Even his facial hair is a fashion statement: on joining the new courts he adopts "moderate liberalism" and, in the same breath, stops shaving his chin. Even the reminder of death, the respice finem medallion, was an accessory.

# Career drift and numbness
Unlike his father, whom Tolstoy scathingly describes as a superfluous member of superfluous institutions (ненужный член разных ненужных учреждений), Ivan does not have a bullshit job and is proud of his craft. But over time, his work becomes formal and impersonal. The numbness starts earlier, in law school. He does things he finds vile, then notices respectable people do them too. He doesn't decide they're fine; he just forgets them:

> At school, he had done things which had formerly seemed to him very horrid and made him feel disgusted with himself when he did them; but when later on he saw that such actions were done by people of good position and that they did not regard them as wrong, he was able not exactly to regard them as right, but to forget about them entirely or not be at all troubled at remembering them.[^2]

When his own health turns and he goes to a similarly formal and impersonal doctor, he is frustrated that the doctor cares about the case but not about him. The doctor treats Ivan exactly the way Ivan treated defendants, weighing floating kidney against appendicitis like a judge summing up, while Ivan only wants to know if he's in danger. Yet Ivan's only conclusion is that it's unpleasant to be on the receiving end, not that he did the same thing to other people.

# Pain shows the truth
Ivan slips on a stepladder while showing the upholsterer how to hang the drapes, and bangs his side on the window frame. That's how he thinks his illness starts: decorating a house he believed exceptional, which was exactly like every other almost-rich house.

No memento mori can shake Ivan out of his automatic, sleepwalking life. Physical pain becomes mental pain, mental pain becomes clarity, and Ivan finally sees what is bothering him: everyone pretends he's only ill and not dying. And this pretense is just an extension of life before his illness: everyone was lying to him all the time. Everyone except the simple Gerasim, who performs unpleasant care without evasion or resentment, and sees that Ivan is dying. Gerasim doesn't pretend otherwise, saying «все умирать будем, отчего же не потрудиться?» (we'll all die, so why not take the trouble?). Roberts links Gerasim to the kindness of tending the dying, which is true because it can't be repaid. Gerasim doesn't mind the work because he hopes someone will do the same for him when his time comes.

# (How) To Live?
Ivan's redemption is largely internal. Hours before the end, his flailing hand falls on his son's head; the boy kisses it and weeps. Ivan opens his eyes and feels sorry for someone other than himself: his son, then his weeping wife. He tries to say «прости» (forgive me) but gets out only «пропусти» (let me through). Tolstoy shows the bad life in full detail and the good one only in glimpses. That's honest, because a positive recipe might just become another comme il faut.

I watched Kurosawa's film *Ikiru* ("To Live") last year, not knowing it was loosely inspired by this book. It diverges from Tolstoy's work in the way the hero reacts to his epiphany. Months away from inevitable death, the lonely protagonist Watanabe channels his energies into finally building a much-requested neighborhood park, which previously bounced between departments. Both men's real poverty was relational. It was only after Watanabe tried to confide in his son and got brushed off that he turned to the park. Kurosawa appears to suggest that the park redeemed him, but his relationship with his son remained broken. I found Ivan's peace troubling too: his attempt at repair is one garbled word, and he's absolved anyway.

Watanabe gets months to live, Ivan gets hours, and we have years and decades, God willing. But that's also the problem. At Watanabe's wake, his coworkers, who have no deadline, vow to live like him; by the next morning they're bouncing petitions between departments again. Wolpe suspects the same of deathbed regrets: give that person thirty more years and they'd be back at the office.

I'm tempted to read the book as a reminder to trust one's conscience over social approval. But Ivan's conscience has already learned to accommodate whatever respectable people do. I'm left with questions: Ivan hung a *respice finem* medallion on his watch chain at graduation and understood it only hours before his death; Gerasim never needed the reminder. Why? To keep mortality in view, Rabbi Wolpe recommends a regular practice of stopping and silence. Is that a better medallion, or can the end only be suffered, not practiced? And if a medallion couldn't do it, can a book review?

[^1]: В сущности же, было то самое, что бывает у всех не совсем богатых людей, но таких, которые хотят быть похожими на богатых и потому только похожи друг на друга: штофы, черное дерево, цветы, ковры и бронзы. Темное и блестящее, – все то, что все известного рода люди делают, чтобы быть похожими на всех людей известного рода.

[^2]: Были в Правоведении совершены им поступки, которые прежде представлялись ему большими гадостями и внушали ему отвращение к самому себе в то время, как он совершал их; но впоследствии, увидав, что поступки эти были совершаемы и высоко стоящими людьми и не считались ими дурными, он не то что признал их хорошими, но совершенно забыл их и нисколько не огорчался воспоминаниями о них.

---
title: Troy by Stephen Fry
rating: yes
posted: Oct 19, 2026
headline: Outsourcing to the Gods
cover: /assets/book-covers/troy.jpg
---

I listened to Troy rather than reading it, which is how I imagine Homer's audience would have received the story: one performer, many voices, and a long recitation. Fry isn't improvising in hexameter; he's reading his own text word-for-word. But he still does what the bard did: adds his own variation to that tradition (see [[Every generation rewrites the classics]]). Where Emily Wilson's [great translations](/books/the-odyssey-translated-by-emily-wilson-audio/) render one written work, Fry interweaves sources written centuries apart.

Fry is an excellent comic storyteller and voice actor. Sinon's hawking and cursing, and Cassandra's prescient but consistently dismissed wails, are performances in their own right.

## Gods or metaphors
In the appendix, Fry says he won't get into how myth differs from fantasy like LOTR, and then he does anyway. His point is that in myth, the gods drive the heroes' actions, and you can read those gods rationally or literally. I think it's deeper than that. Fantasy builds what Tolkien called a "secondary world," where the author sets the rules, including whether the gods are real. Myth is set in our own world, where gods have always been deniable, and Homer's gods are as ambiguous as our gods have ever been.

- When Achilles draws his sword on Agamemnon, and Athena grabs his hair, did Athena stop him, or did he have second thoughts?
- When Aphrodite forces Helen back to Paris's bed after his humiliating duel, was it divine compulsion or desire that she's ashamed of?
- When Helen circles the Trojan Horse imitating the Achaean wives' voices and Menelaus says "some god drove you," was she possessed, or was it divided loyalty?

## Delegating to fate

In some legends, founders let an animal choose a new city's site. Thebes, Ilium, and Durham were all determined in this way. This makes sense as a heuristic: cattle head for water, grazing and sheltered ground, which are the same things you'd want in a city site, so good enough for a cow may be a sensible way to choose.

Calchas's bird augury is a similar move, except there it feels like the birds are being used more as a random number generator (see [[Random chance can be seen as divine phenomenon]])

## Divine responsibility laundering

[[Artists often describe their best work as a higher power working through them]], which I’ve usually understood as humility. Odysseus uses the same move for leverage. Once he credits the horse to Athena, arguing with the plan means arguing with a goddess, and if it fails, the failure is hers. Then Sinon sells the same horse to the Trojans as Athena's offering.

---

The opening is a thicket of names. But once Peleus and Thetis get married, Fry turns centuries of competing sources into stories worth following. I came for the Trojan War but left laughing and thinking about how humans use gods to make decisions, borrow authority, or dodge blame.

Related:

- [["Laconic" comes from the Spartans' reputation for brevity]]
- [[The Olympics may have grown out of funeral games]]

---
title: The Dispossessed by U. K. Le Guin
rating: yes
posted: Sep 15, 2026
headline: Anarchy’s Middle Managers
cover: /assets/book-covers/the-dispossessed.jpg
discussion:
  - https://bsky.app/profile/smus.com/post/3mvlurlep3k2c
---

I started hostile. Urras seemed like a transparent critique of Earth, while Anarres seemed too good to be true. By the end, I realized I was right about Anarres and wrong about why: its failure to live up to its ideals is exactly Le Guin’s subject. It's not about the superiority of anarchy to capitalism, but the way power survives every attempt to abolish it and how a society's ideals dilute over generations. Faced with the failures of Urrasti capitalism, Thuvian communism, and Anarresti anarchism, Shevek gives his life's work away to the commons.

## Power games are inescapable
Bedap calls the Production and Distribution Coordination (PDC) "an archistic bureaucracy." This exchange drives it home:

> Shevek: “What are you talking about, Dap? We have no power structure.”
>
> Bedap: “No? What makes Sabul so strong?” [...] “Public opinion! That’s the power structure he’s part of, and knows how to use.”

Sabul initially rejects Shevek's requests to publish his work in a local journal. But when Takver shrewdly suggests Shevek invite Sabul as a coauthor, Sabul agrees and proceeds to redact Shevek's work into a coauthored package, taking credit for work that wasn't his. Sabul’s power resembles C. S. Lewis’s [Inner Ring](https://www.lewissociety.org/innerring/): he controls access and recognition, while others' fear of exclusion makes that informal authority effective.

The episode reminded me of graduate school. I was first author on a paper rejected from CHI. My advisor then took the same work, repackaged it, resubmitted it with himself as first author, and got it accepted to UIST. The maneuver worked: the paper was published, and I benefited from remaining a coauthor. What soured me was not simply losing first authorship but understanding the system’s incentives. That experience encouraged me to return to industry sooner, without pursuing a PhD.

Anarchy and bureaucracy are not opposites. Anarres can be highly bureaucratic without formally ceasing to be anarchist. On Anarres, no hierarchy is supposed to exist, so nobody possesses an acknowledged right to command. But its hostile environment makes coordination unavoidable. Anything scarce must be allocated, and whoever controls its allocation acquires power, whether or not the society calls it that.

Even Anarresti names encode this paradox. Abolishing inherited surnames and honorifics eliminates markers of lineage and rank, but assigning every citizen a unique name requires centralized administration. Anarres has abolished many forms of hierarchy, but not the machinery of coordination in which hierarchy can reappear.

When a society denies that power exists, informal power becomes illegible and unaccountable. It concentrates in shadow hierarchies whose authority is obscured by the society’s own language games.

|             | **Formal power**                                                              | **Shadow power**                                                     |
|-------------|-------------------------------------------------------------------------------|----------------------------------------------------------------------|
| **Archy**   | **A-Io:** courts, contracts, property, rank, and openly exercised state power | **Thu:** party discipline, surveillance, and concealed coercion      |
| **Anarchy** | **Odo’s design:** delegated, rotating, recallable coordination                | **Mature Anarres:** reputation, conformity, and informal gatekeeping |


## Freedom must be taught again and again
On a world with no jails and no word for jail, four boys transform a closet into a prison. They rig a door and a lock, and shut one of their friends inside for thirty hours to see what it feels like. Bedap explains it in a monologue:

> ...the will to dominance is as central in human beings as the impulse to mutual aid is, and has to be trained in each individual, in each new generation. Nobody’s born an Odonian [anarchist] any more than he’s born civilized! But we’ve forgotten that. We don’t educate for freedom. Education, the most important activity of the social organism, has become rigid, moralistic, authoritarian.

The original settlers did not merely believe in permanent revolution, they made one. Later generations inherit many of their institutions without having made the choices that made these institutions work.

Every idea or institution requires not just creation, but active maintenance. And this is often the harder, less glamorous part.

## Three societies, three forms of control
Le Guin makes no attempt to hide her disdain for the splendor and inequality of the Ioti. And although Thu is not critiqued in depth, the many dysfunctions of the Soviet Union are readily transposed onto the Thuvian communist bureaucracy. In the familiar Urran Cold War, the belligerents fight proxy wars over resources while indulging the same jingoistic patriotism.


Le Guin comes closest to endorsing Anarres, but with heavy caveats. At bottom, she has strong critiques of all of the societies she's invented. For the Urrasti, Anarres is just a mining outpost, so even Anarres’s material independence is ambiguous, exporting minerals to Urras in return for goods it cannot produce itself.

Economics aside, Anarres is also the source of a lot of outlandish anti-Urrasti propaganda. Bedap realizes that they are being lied to, and the unfortunate answer to "who's lying to us?" in an egalitarian anarchist society is "ourselves." A century and a half into the Anarresti experiment, freedom has ceased to be the galvanizing force it used to be. It has become a premise that citizens are discouraged from questioning.

A-Io controls through property and status; Thu through the state; Anarres through conformity and informal exclusion. Le Guin does not treat these systems as equivalent, but none escapes the problem of power.

## Giving the work away
When Shevek has a conversation with the Terran ambassador Keng, he names what he dislikes about the hypercapitalist Ioti: "You cannot say good morning without knowing your relative status." To the Ioti, other people are merely [trainable organisms](https://boz.com/articles/think-pavlov), not autonomous individuals.

Keng imagines that the ansible will unite the worlds. At last, humanity will be able to talk across interstellar distances. But Shevek dispels her optimism: “And what will you say?” Instantaneous communication abolishes delay, not domination, prejudice, or stupidity. Same human shit, transmitted faster.

Shevek knows that his work on Simultaneity is important, yet he experiences its creation not as an assertion of ego but as an act of surrender. I am reminded of Bach's devotional posture toward composition, beginning his works with “Jesus, help” and ending with “glory to God alone.” (See [[The best work can feel like something working through you]])

> The false starts and futility of these past years proved themselves to be groundwork, foundations laid in the dark but well laid. On these, methodically and carefully but with a deftness and certainty that **seemed nothing of his own but a knowledge working through him, using him as its vehicle**, he built up the beautiful steadfast structure of the Principles of Simultaneity.

When Shevek views himself as a medium channeling a discovery, discovery becomes less an achievement to possess than a gift passing through him. Shevek wants his relationships and his work to increase what is available to everyone, rather than improve his position relative to others.

Neither world reliably permits this. Urras wants to own his work and Anarres lets Sabul control its circulation. Capital captures it as property, while bureaucracy captures it through gatekeeping. Shevek’s answer is to transmit the theory to every world, preventing either government from monopolizing it. This is what attracts me to open source: knowledge can escape its gatekeepers and become the starting point for [work its creator could never have imagined](/books/why-greatness-cannot-be-planned/).

---
title: And Suddenly the Inventor Appeared by Genrikh Altshuller
rating: yes
posted: Aug 18, 2026
headline: TRIZ and the Elusive Invention Machine
cover: /assets/book-covers/and-suddenly-the-inventor-appeared.jpg
---

This book is an odd one. Is it written for children? Most of the text focuses on invention case studies that are presented like math-olympiad puzzles for precocious ten-year-olds. Altshuller eggs the reader on. A sixth grader can solve this; why can't you, dumbass?

The English edition often reads like an excessively literal, amateurish translation. One problem, poorly titled "A and B Were Sitting on the Pipe," is rendered word-for-word from "А и Б сидели на трубе", destroying the rhyme which was trite even in Russian.

In this 1984 book, Altshuller really thinks that we’re on the verge of a new, systematic approach to inventing. The book is optimistic and sometimes inspiring, but it oscillates between methods so specific they resemble a catalog of physical effects and abstractions so general they are difficult to apply. Perhaps AI is the missing piece: a way to access and combine the right method at the right time.

## Can we replace trial-and-error invention with an organized method?
> The method of developing new machines is changing. Organized ways of thinking replace the old chaotic ones. Every step in the thinking process should be as accurate as the movements of a pilot flying an airplane.

Altshuller criticizes the process of invention thus far as one largely dominated by trial and error. Instead, he proposes Теория Решения Изобретательских Задач (ТРИЗ), translated as Theory of Solving Invention Problems and anglicized as TRIZ. As far as I can discern from the book, TRIZ consists of two components:

1. A procedure for approaching an invention problem, seeking a tension (Altshuller calls it a contradiction) between two desirable goals.
2. A catalog of principles and physical effects that might help resolve the tension.

### A simplified TRIZ procedure
Broadly speaking, here are the TRIZ steps:

1. Formulate the problem
2. Construct a model
3. State the contradiction
4. Imagine the Ideal Final Result (IFR)
5. Search the catalog
6. Evaluate and generalize
7. Review the reasoning

Calling it an algorithm is overly optimistic. This set of steps is abstract and applying it to a specific problem is nontrivial. The transformations between steps are unspecified. Model construction and contradiction framing remain highly creative and expertise-dependent. Ultimately, evaluation requires domain knowledge and physical experimentation.

Let's run this "algorithm" through one of the invention problems he provides.

### Example: make evenly spaced holes in a garden hose
Your goal is to create evenly spaced holes in a flexible garden hose for a drip irrigation system. A conventional approach might put the hose in a jig and tolerate uneven holes, or strengthen it to make it less flexible. But there is a tension between wanting even holes and a flexible hose. TRIZ instead asks how both requirements might be satisfied. Here's the TRIZ algorithm applied to this problem:

1. **Formulate the problem**: we need to drill evenly spaced holes in a flexible hose.
2. **Construct a model**: the drilling tool acts on the hose, but the process of drilling deforms and moves the hose.
3. **State the contradiction**: the hose must be rigid while the holes are made, but flexible when it is used.
4. **Imagine the Ideal Final Result**[^ifr]: the hose becomes rigid by itself while the holes are being drilled, then returns to being flexible without adding a permanent structure or complicated machinery.
5. **Search the catalog**: now consider the catalog of inventive principles and physical effects. Several prompts might apply:
    - **Do it in advance:** prepare the hose before drilling.
    - **Change the physical state:** introduce a material that can temporarily become solid.
    - **Use an intermediary:** fill the empty hose with something that supports it.
    - **Separation in time:** the hose is rigid during manufacture and flexible during use.
	Together these suggest filling the straightened hose with water and freezing it. The ice temporarily makes the hose rigid; after drilling, it melts away.
6. **Evaluate and generalize**: the solution avoids permanently changing the hose. More generally, when an object must temporarily possess a contradictory property, introduce a removable material whose physical state supplies that property.
7. **Review the reasoning**: the breakthrough came from treating “rigid” and “flexible” not as a forced compromise, but as properties needed under different conditions.

The book supplies the problem and solution; I have reconstructed the intervening TRIZ steps from principles explained elsewhere. Unfortunately, this is a bit of a just-so story. The decisive leap to fill the hose with water and freeze it does not logically fall out of the preceding prompts. Could an LLM really solve this problem?

[^ifr]: **Ideal Final Result (IFR)**. Imagine what a perfect though impossible solution to a problem might be, and then work on something approximating that solution but slightly less ideal.

### Catalog of methods
Altshuller proposes a catalog of methods. Many of them are extremely specific, pertaining to physical laws, for example:

- **Add ferromagnetic particles.** If a substance is difficult to manipulate directly, mix in iron particles and use a magnetic field to move, shape, separate, or measure it. ([I share his obsession with magnets](https://smus.com/magnetic-input-mobile-vr/))
- **Use Möbius-strip geometry.** Give a belt or abrasive surface a half-twist before joining its ends, causing both sides to wear rather than only one and extending its useful life.

But some of them are far more generalizable and applicable to a wide range of situations, not just ones dealing with narrow physical phenomena. Here are some of the more promising ones:

- **Do it inversely**. When making liqueur-filled chocolate bottles, prevent the hot syrup from melting the chocolate by precooling the mold.
- **Do it in advance**. To facilitate safe removal of an arm cast, build in a small embedded blade facing away from the arm. When the cast needs to be removed, pull on that razor to easily "unzip" the cast, far safer than risking cuts to the patient. (I guess this predates [cast saws](https://en.wikipedia.org/wiki/Cast_saw).)
- **Do a little less**. When slicing a metal pipe it may be sufficient to make a partial cut and then complete the separation with a high current.
- **Size-Time-Cost (STC)**. What happens if the size of an object is decreased or increased? What will happen if the time for an action increases or decreases? What would happen if cost requirements changed to be zero, or unlimited? This method helps break out of "psychological inertia" and helps the inventor look at the problem with less prejudice.
- **Model with Miniature Dwarfs (MMD)**. Replace a troublesome component with many tiny agents and imagine how they should behave, then find a physical system that reproduces the desired collective behavior.

Why miniature dwarfs? Altshuller criticizes overuse of technical empathy, which he attributes to [William Gordon](https://en.wikipedia.org/wiki/William_J._J._Gordon). If you put yourself in a situation that the machine will be in, you risk caring too much about that machine's outcomes. Miniature dwarfs solve this ethical hazard by being, apparently, more expendable than the machine.

## A theory of technical systems and how they evolve
Altshuller emphasizes that systems are composed of nested subsystems. A bulb in a car is subordinate to the car, which itself is subordinate to the car industry, which consists of millions of cars, roads, gas stations, car washes, and auto mechanics.

Using this framework, he argues that inventions do not develop randomly. He describes four stages in the evolution of inventions. Start with a barely working combination of subsystems, then improve each subsystem, later make the overall system more dynamic and finally increasingly autonomous.

1. **Initial viable system**: what's the barely working combination of subsystems that can work? The MVP? For airplanes, fixed airfoil-shaped wings and an internal combustion engine.
2. **Improve the subsystems**: once the basic architecture works, development shifts toward its individual parts. For airplanes, lighter and more durable materials, optimized wing-to-fuselage geometry, monoplane designs, standardized controls and human factors for pilots.
3. **Dynamize the system**: how can the system become more flexible and adjustable? For airplanes, inventors added retractable landing gear, variable-sweep wings, and experimental movable noses and fuselages.
4. **Make the system self-regulating**: how can the system become more autonomous? For airplanes, sensors detect changing conditions and control mechanisms automatically respond. Now we have sophisticated computer-controlled autopilots. This is largely speculative in Altshuller's writing.

The way this ties into TRIZ is that inventors can identify which phase of the system's evolution they are currently at and attempt to work at the correct frontier. More generally, this evolutionary approach could help predict technological futures.

Altshuller’s sequence is appealing, but actual technologies do not climb it cleanly. Dynamization can be reversed when flexibility proves too costly. Apparently promising branches like the Presniakov engine, ground-effect vehicles, and droop-nose aircraft can all stall out for economic, institutional, or practical reasons. Technical evolution has selection pressures and dead ends. It's not just a one-way ascent.

## Why TRIZ matters now
The bottleneck is often not a lack of knowledge but the way the knowledge is structured and organized. If only you could access and combine the right knowledge at the right time... quoting Sherlock Holmes from Conan Doyle's "A Study in Scarlet":

> I consider that a man's brain originally is like a little empty attic, and you have to stock it with such furniture as you choose. A fool takes in all the lumber of every sort that he comes across [...] Now the skillful workman is very careful indeed as to what he takes into his brain-attic. He will have nothing but the tools which may help him in doing his work, but of these he has a large assortment, and all in the most perfect order.

In practice, the algorithm is extremely abstract, while the catalog ranges from broadly generative prompts to domain-specific facts about magnets, Curie points, and Möbius strips. The difficult part is selecting and translating the right principle, and this is left as an exercise to the reader.

That said, throughout the book, the author repeatedly gestures toward a unified theory of problem solving:

> At the dawn of the human race, mankind conquered fire. Now we are learning to conquer something much greater: the power of mind capable of penetrating an unknown future.

This vision has not yet come to pass. It's been over half a century since TRIZ was formulated and four decades since the publication of this book. TRIZ developed a durable international niche, including industrial and consulting applications, but never became the universal discipline Altshuller envisioned.

I tried presenting a few of Altshuller's problems to GPT-5.6-Sol without any mention of TRIZ or the context of the problem. The LLM did remarkably well.

The hose problem was solved in 6 seconds. When I asked how, the LLM mentioned TRIZ:

> This resembles two TRIZ patterns:
>	Separation in time: rigid during manufacturing, flexible during use.
>	Phase transition: change a material’s state to gain a temporary property.

For problem 60, "Gascon's Flag", the LLM immediately mentioned an existing [U.S. Patent](https://patentimages.storage.googleapis.com/1c/7b/99/2a10e5c454c89e/US1725250.pdf) for a self-waving flag with a hollow flagpole.

For the unsolved Problem 71 "Coffee in weightlessness", the LLM came up with some solutions that sounded plausible, while the book's appendix mysteriously listed "No answer".

These results suggest that LLMs may be effective interfaces to a large, uneven catalog of inventive methods. But the experiment was scientifically useless. Because the problem and solution have circulated for decades, there is no way to distinguish invention from retrieval. The model’s unsolicited identification of TRIZ makes retrieval especially plausible.

Invention problems rarely arrive on one’s workbench packaged as neatly as Altshuller’s puzzles. Defining the right problem, boundary, and contradiction may be the harder half of invention, and both TRIZ and my experiment largely assume that work away.

## Techno-optimism with Soviet characteristics

The book’s optimism is earnest, occasionally cringeworthy, and extremely Soviet:

> In Technical Creativity you will have a lot of fascinating adventures—enough for the rest of your life. You have to start preparing yourself for such activity from an early age. The earlier the better, just as in sports. So do not lose any time. **I wish you success!**

TRIZ reflects a characteristically Soviet confidence that creativity could be studied, organized, and taught. Invention need not remain a mysterious gift possessed by a few geniuses.

And now I leave you with “Весёлый ветер,” from the 1936 Soviet film Дети капитана Гранта (The Children of Captain Grant) — a song from Altshuller’s cultural world whose refrain neatly captures TRIZ’s faith: “Those who seek will always find.” The unresolved question is whether AI and TRIZ can finally build the invention machine Altshuller imagined.

<iframe width="560" height="315" style="aspect-ratio: 16 / 9; height: auto;" src="https://www.youtube.com/embed/vVzzpHxpaqA?si=jO9VH1MNTQ5Dhj-Z" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

---
title: Incorruptible by Eric Ries
rating: yes
posted: July 22, 2026
headline: Defying Financial Gravity
cover: /assets/book-covers/incorruptible.jpg
---

When a bridge collapses, blaming gravity is a non-answer. Engineers are supposed to design for gravity, and people who design companies should similarly design for financial gravity. This book is about how to do that.

Eric Ries, author of "The Lean Startup", spent most of his career advising early stage startups, but unlike most of the rest of the venture class, he seems to have become disillusioned with the enterprise. Startups are inherently short-termist, and corporations in general tend to start great and degrade over time, straying from their original mission as more and more of the corporation's efforts go towards appeasing shareholders.

As a systems thinker and builder, Ries naturally wanted to fix the problem he identified. The result was the LTSE, a new stock exchange that would focus on the long term by changing various incentives for listed companies. But this is a heavy lift: you cannot simply change the system by willing a new one into existence.

A reasonable parallel question then is: how can you build a company in the existing system, warts and all, without having it fall prey to the same known failure modes. This is what *Incorruptible* attempts to answer.

Ries's own journey from Big VC enthusiast to a reformer feels like a bit of an apology circuit. It's like LTSE and Incorruptible are attempts at giving back to the community as a sort of indulgence. But I understand. I feel a similar microcosm of self-imposed pressure after 15 years at Big Tech.

Incorruptible is full of practical tips for a founder to structure their already-viable business in a way that is suited to the long term, able to resist the pressures of the market.

I often paused to reflect: why am I reading the book given that I am not a founder and have never built a viable business? I have a few provisional answers. Firstly, in the spirit of the temporarily embarrassed millionaire, I'm not a founder... YET. Secondly, ideas in this book can equally apply to help **identify whether a company you'd be joining is value aligned**. And lastly, corporate governance is more interesting than I expected, just as a matter of academic curiosity.

Ries skips the hardest step: how to actually define and create a company ethos worth protecting with a viable business model in the first place. But this feels too tacit to learn from a book.

## Financial gravity pulls on every corporation
Like the engineer, whoever designs a company is designing against a constant gravitational load. The financial system exerts constant, predictable forces. Here's the pattern, echoing [[The Authoritarian High-Modernist Recipe for Failure]]. The outcome is a form of enshittification:

1. A viable company has goodwill worth protecting.
2. Ownership dilutes or careerism creeps in, with shareholder primacy dragging resources away from users.
3. The "best practice" playbook via outside consultancy liquidates the sources of goodwill (quality, wages, R&D) and converts goodwill into near-term profit.
4. Reputation drains slower than the cash arrives, so the P&L looks really good while the actual damage is invisible.
5. Over time, the reservoir empties; deferred damage lands all at once.

Attempts at systemic reform (e.g. Long-Term Stock Exchange) have not solved all known problems. No surprise there; after all, nobody's invented an anti-gravity device either. The LTSE tries to weaken financial gravity at the systemic level but Incorruptible takes the more practical approach: designing companies to withstand the load.

There's a whole graveyard of companies ruined by financial gravity, but many examples come from following "best practices" from seasoned board members and hired professional CEOs. Consider Boeing under the James McNerney transition. As Boeing's first CEO without a deep background in aviation, he followed the usual CEO playbook: outsource engineering, optimize margin, financialize. The result was disastrous for Boeing, and Yale management professor Gautam Mukunda called McNerney "arguably the worst CEO in American history".

[Hixie](https://ln.hixie.ch/) describes the culture at Google as shifting from what's "best for the user" to what's "best for Google" to what's "best for the decision-maker". I had front-row seats to that movie, and "Don't be evil" was scrubbed from Google's Code of Conduct by 2018.

Ries argues that often there's nobody to blame for the decline of a company; neither the founder, nor the professional CEO, nor the conservative board member. Nobody but the resulting superorganism. "The bank is something more than men, I tell you. It's the monster. Men made it, but they can't control it." — Steinbeck

But this blamelessness smells a bit fishy to me. Remember financial gravity? If an individual owns 61% of the voting shares of a company, then shouldn't he be able to build a better bridge? More on this later.

## Redrawing the fiduciary boundary
I found it annoying that Eric Ries was trying to redefine what "profit" means. But I found a way that sits better with me. If you pick a narrow boundary for your circle of concern (e.g. shareholders), you can do a ton of things that are terrible for users and employees and make the shareholders short-term happy. Here's my synthesis in a diagram:

![Incorruptible - Boris synthesis of fiduciary boundaries](/assets/incorruptible-circles.svg)

If you define profit broadly, **net social value can flip sign as the boundary expands**. Internalizing externalities, redrawing the accounting boundary so the actor bears the full cost, you end up with a very different situation.

Just as companies are often blind to negative externalities, they are also blind to positive externalities. In the diagram above, a dye mill is blind to the decline of the health of their workers, and the deleterious effects on the river. Conversely, take Sol Price. The tight circle around Price Club ultimately failed, but widen it one ring and the sign flips. Price invented the warehouse-club model and then shared it with his protégé Sinegal who created Costco.

All externalities are difficult for corporations to internalize, but companies can extend their positive impact beyond their own walls and into the ecosystem. Many of Ries's examples illustrate how high standards can percolate through the entire supply chain:

1. **Costco's food safety > FDA** since it inspects more facilities than the FDA and holds suppliers to a higher standard than federal law.
2. After a scandal, **Patagonia set a forced labor floor** on its suppliers, ensuring that migrant workers cannot be trapped by recruitment-debt bondage among their Taiwanese suppliers. Similarly **Tony's chocolate fights forced child labor in the cocoa industry**. Started by Dutch journalists angry about this issue, their awareness writing went nowhere. They tried another approach and their ethically-sourced test batch sold out instantly, so they built a business on strict supplier requirements.
3. **Volvo's seatbelt patent, given away**. Invented the three-point belt (1959) and released the patent rather than enforce it, judging lives saved > licensing revenue. It became an informal industry best practice, then a US national highway standard.
4. **The Walmart effect vs. the Costco effect**. A Walmart supercenter opening measurably drains its town: grocery wages down, aggregate local income down over time. The Costco effect is the opposite: the same act of "big-box store arrives" runs the externality the other way.

## Mission lock: history and a contemporary revival?
So why do some companies radiate benefits while others drain their towns? It comes down to who they answer to.

Most companies are owned by institutions and the public, meaning there really is no specific person to blame. But it wasn't always the default. Before general incorporation spread in the late 1800s, a company needed a special charter from the legislature to exist at all, granted for a specific public purpose it was legally bound to pursue. The charter was a mission lock. General corporations for "any lawful purpose" made mission optional; Ries's SHC rebuilds that leash with private law.

Concentration fixes one thing diffusion breaks: accountability. If a founder holds 61% of the votes, "blame the superorganism" stops working; there's a driver at the wheel, and someone to blame. What you don't have is any guarantee that he's worth trusting.

One solution to this is to lean back into employee ownership. At the very least, employee ownership can help align the company with their needs and the needs of the users. Sears in 1968 looked like this. Employees held a controlling-sized bloc through a profit-sharing trust, but it operated as a retirement fund, didn't steer the company, and Sears died anyway. Today, Big Tech pays lavish equity but employees control a small fraction of the company because they tend to sell as they vest and no trust holds the shares.

| Voting power              | Sears (1968) | Apple | Meta |
| ------------------------- | ------------ | ----- | ---- |
| **Employees**             | 30%          | <1%   | <1%  |
| **Founders**              | 5%           | <1%   | 61%  |
| **Institutions & public** | 65%          | 99%   | 39%  |

So you're stuck between two bad options: either concentrate control and you're betting on a founder's virtue, or distribute control and you're back to nobody-in-charge. Ries proposes a third path: don't rely on who holds the wheel, lock the wheel to the mission again.

## Defying Financial Gravity: checks and balances with teeth

Financial gravity pushes companies into shareholder primacy, but there are alternatives! Building a company around a mission is in many ways much harder than the default path but there are ways in which it is easier:

1. Lower alignment cost: self-selection filters in people who already share the same goal.
2. Faster decisions: a clear north star prunes the option space.
3. Recruiting/retention: mission attracts talent that money alone wouldn't and gives it a reason to stay.
4. Trust: Not extracting maximally builds durable equity.

Though Ries never frames it this way, many of the corporate governance ideas in his book remind me of checks and balances in the government. It's a little like the Magna Carta or the US Constitution, but applied to firms. I like how his remedies are grounded in corporate charters from the 19th century, not greenfield solutions.

A key thing about checks and balances is that they need teeth. And I think Ries praises some institutions which lack enforceability and instead introduce new problems. I balked at the idea of a Department of Corporate Purpose, ESG, Chief Purpose Officer. The idea of two-sided review just sounds like invasive monitoring unless the culture of the company is already super bottom-up.

The heart of Ries's book is the **Spiritual Holding Company** (SHC), whose goal is to split the two things a company usually fuses: the profit engine and the mission. Ries advocates for putting them into separate entities so that the profit engine can be beholden to the mission.

A corporation is by default a despotic monarchy. The SHC makes it more like a constitutional republic: mission as the inalienable-rights layer, the trust as the branch that can't be captured by capital.

Ries spends much ink on how specifically to structure a constellation of companies to make an incorruptible mission lock. A separate spiritual holding company seems reasonable, but some of the examples of a multi-corporate interlocking structure seem overly complex for a fledgling company. How much to lean into his "it's always too early until it's too late" advice remains an open question.

Examples of the SHC pattern in practice:

1. **Anthropic** Long Term Benefit Trust (LTBT) is a Delaware purpose trust. Five trustees can appoint and remove the board. Their power grows as Anthropic grows, eventually assigning all board seats.
2. Triggered by Chouinard landing on the Forbes billionaire list, the founder of **Patagonia** reacted by shedding the net worth of the company into the holding company. Patagonia also added an extra layer: a protector who checks the holding board itself for corruption.
3. The **Novo Nordisk Foundation** controls the drug company. Societal health gain (Ozempic) that dwarfs captured revenue. The foundation structure dates to 1989 with roots to the 1920s insulin-era Novo/Nordisk entities.

Costco is not controlled by a SHC but has a lot of different charter lockouts. This has given Costco amazing stability and it remains excellent after almost half a century. But it is vulnerable. What happens when the Sinegal → Jelinek → Vachris chain is interrupted by a James McNerney?

Novo Nordisk is definitely a lindy example of this model working well, but only time can tell whether Anthropic is a long term success and whether its governance structure can hold against financial gravity.

## Put user trust first and beware value capture

Governance can lock the company to the mission, but the day-to-day still runs on numbers, and as [The Score by C. Thi Nguyen](/books/the-score-by-c-thi-nguyen/) illustrates, it's really easy to get this wrong. Ries calls it surrogation, but I prefer Nguyen's framing: [[Value capture and collapse involves complex values being simplified and replaced by institutional metrics]].

According to pollsters in the 1950s, 35% of Americans were dissatisfied with customer support. Companies responded by introducing new metrics. Customer support reps were told to minimize metrics like "average time per conversation" thinking that shorter calls would mean more effective resolution of issues. But of course customer service reps would just hang up mid-call. By the 70s, American dissatisfaction with customer support doubled.

Wells Fargo had a famous "eight is great" policy (8 products per customer). The result was ~3.5M accounts opened without customers' consent, resulting in disaster for users and ultimately Wells Fargo itself.

New York state and Pennsylvania publish cardiac-surgery report cards which measured per-surgeon mortality rates to make quality legible and reward the best. The result is that surgeons refuse the sickest patients in order to boost their stat.

Ad-supported video platforms like TikTok and YouTube optimize for watch-time, chosen ostensibly as a proxy for value delivered to the user. But the best way to ramp that metric is to autoplay the next episode, feed users outrage-bait, and pull them deeper into the rabbit hole.

In contrast, Costco’s ~90% voluntary membership renewal rate is the gold standard. It works well for a few reasons. Members explicitly choose to re-up every year; there's no auto-renew. There's a costly fee associated with it, and you can walk at any point.

Ries suggests implementing a culture bank. If anyone does something that is aligned with the culture, that's a deposit to the bank. Anything misaligned is a withdrawal. This is very similar to Duolingo's idea of a **trust battery**, which seems much more specific to me. It's much easier to know if your actions will increase or decrease user trust than whether something you do is going to improve or hurt company culture.

One thing I'm still mulling: the sportswear company I actually reach for has no moral narrative at all. How ironic, given I just finished [Moral Ambition by Rutger Bregman](/books/moral-ambition-by-rutger-bregman/) and its case for exactly the opposite. I find myself continually gravitating toward Arc'teryx over Patagonia. Patagonia has a pristine moral manifesto but when my Arc'teryx jacket failed a decade ago, they didn't send me a beautiful pamphlet on environmentalism but gave me $900 in credit. Now whether they would do it today is unclear, especially since in 2019, Chinese sportswear giant Anta Sports bought their parent company Amer and took it public in 2024. Whether they can withstand financial gravity without an SHC or any self-imposed Costco-like constraints remains to be seen.

## A couple of personal reflections
Overall I really enjoyed Incorruptible. I'm inspired by spiritual holding companies and it's exciting to see Anthropic and others try to implement SHCs. Fingers crossed this experiment passes the test of time. Perhaps some of the corporate governance ideas in this book are part of the puzzle for reversing Enshittification? But it skips the prior and harder problem: deciding which ethos deserves preservation and building a product people genuinely want.

If I ever graduate from temporarily embarrassed founder to actual founder, I'm drawn to companies like Obsidian or Home Assistant which start small, don't attempt to hyperscale with VC money, provide a compelling product for free, put users first, and then become very profitable by selling infrastructural features.

---
title: Moral Ambition by Rutger Bregman
rating: yes
posted: June 22, 2026
cover: /assets/book-covers/moral-ambition.jpg
---

Without moral ambition, argues Bregman, you just end up as a money maximizing consultant. Or working for big tech on the trend du jour. Overall I found this book to be not especially groundbreaking, perhaps in part because I've been stewing in EA adjacent circles for over a decade. That said it's a good reminder for me as I think about what's next and there were plenty of interesting stories that I hadn't heard of before.

I'll evaluate the book through three distinct lenses: its tactical playbook for change, its framework for identifying future moral domains, and the critical blind spots where Bregman’s romanticism gets the better of him.

# A playbook for change
My last encounter with Ralph Nader was in [[Abundance book by Klein and Thompson#^eb451d]]. Rather than emphasizing his pioneering of righteous crusades against the government, Klein and Thompson focus on the pandora's box that his methods unlocked. Nader's Raiders saw the government as an enemy and used lawfare to stop its bad actions. The same standing-to-sue and procedural-veto architecture that blocked a polluting highway now blocks a solar farm, a transmission line, or dense housing.

Despite this, I liked Bregman's synthesis of Nader's wisdom in 5 points (emphasis mine):

1. Most **reporters are lazy** and don't investigate things for themselves. You get press coverage by handing them ready-made scoops, preferably along with telephone numbers for your sources.
	- (I've definitely observed this from the Big Tech perspective. Especially for launches circa 2010-12, Google PR would draft press releases which would be published almost verbatim in the tech press.)
2. Don't bother contacting members of Congress directly because politicians are chronically short on time. You'd do better **lobbying their staffers**. They're younger, more idealistic, and better prepared.
3. The best **whistleblowers** are found from middle management on down. **Folks lower on the company ladder** know more about how things really work than the big bosses in the boardroom. They'll generally also have a stronger moral compass.
	- (Points 2 and 3 suggest that young and junior staff is more malleable. This is good to keep in mind.)
4. **The drier** something seems, **the more exciting** it is. If your eyes glaze over while reading policy, then you know: here's where the money is.
	- (This is definitely an angle to focus on — so much of my career has been spent bouncing from one trend to the next, but there is much alpha in the obscure.)
5. The less praise you need, the stronger your position. "If you want to be effective in Washington, put your own ego aside," Nader said. "Feed other people's egos”

# Cultivating moral imagination
I’m pleased that the book walks back the breathless enthusiasm about Effective Altruism (EA) often present in 80k hour circles. I think the movement has major problems mostly stemming from the limitations of utilitarianism. Like where is the arts and music in all this?

A seasoned EA will agree that the movement is explicitly designed to be non-universalizable. It only works when treated as a marginal correction to an otherwise "normal" world. Morality is just one axis of many that I would like to embrace. On its own it is too narrow, and needn't be the only avenue for impact.

With this in mind, I am especially inspired by Bregman's discussion around the second order impact of scientific and technological impact. One example from the book are bicycles. This technology had profound implications for women's physical (and more importantly societal) mobility. Helping advance other technological and scientific discoveries can in this way be seen as an indirect moral contribution.

A more recent case is the story of German politician Hans-Josef Fell and Chinese entrepreneur Shi Zhengrong, the "Solar King." In 2000, Fell co-drafted a dry piece of German policy that heavily subsidized solar power. Sensing the massive German demand, Shi founded Suntech and scaled manufacturing at a blistering pace. Suntech flooded the market with product, and although it failed commercially, helped drive the cost curve of solar down at unprecedented speed. (See [[Solar and Wind power has become cheap faster than expected]])

Helping advance these technological leaps can, in this way, be seen as a powerful, indirect moral contribution. Catalyzing discovery is a deep, abiding interest of mine, and it is exactly where the promise of frontier AI has the potential to shine.

Bicycles and solar panels were a singularly positive invention for the world, but technology in general can have varied, sometimes directly negative moral outcomes. The influential ["Do Artifacts Have Politics" essay from Langdon Winner](https://faculty.cc.gatech.edu/~beki/cs4001/Winner.pdf) is worth a read. Technological leaps often outpace our ethical frameworks, setting the stage for new moral crises. But how do we identify these moral gaps?

Bregman implores us to cultivate our moral imagination. Slavery was normalized in the 18th century, with very few dissenting voices. His narrative spends a lot of time following anti-slavery activist Thomas Clarkson, one of the rare few that could see the moral abhorrence of slavery decades before that idea became mainstream. What modern practices will we see as barbaric in the decades and centuries to come?

Six signs a common practice may be wrong (borrowed from Kwame Anthony Appiah):

1. We've long heard what's wrong with it.
2. We say, 'That's just the way it is!
3. We avoid uncomfortable facts about the practice.
4. We ridicule its opponents.
5. We find it hard to justify it to our children.
6. We suspect future generations will see it as barbaric.

One obvious cause that is well represented in EA / moral ambition circles are animal rights. Indeed, the business model of industrial animal agriculture ("Big Poultry") is truly shocking.

In this world, farmers get a shipment of just hatched chicks from a "meat integrator". These companies like Perdue or Tyson own the chicks and the feed, and rely on "contract farmers" to grow them as quickly as possible, then slaughter and package the meat. Most U.S. chicken farmers today lie under the poverty line and are deep in debt. They can't break free without selling their farmland, which has sometimes been in the family for generations.

A couple of other candidate causes come to my mind that were not mentioned in the book:

**Commercial mining of human attention**: allowing corporate algorithms to systematically hijack human pathways seems highly problematic.

Using a few points from Bregman/Appiah's framework we can see how this cause plays out:

- Known wrong: young women's depression, blaming "lack of discipline."
- Ridicule opponents: critics are called Luddites, technophobes, or alarmists.
- Future generations: it's like 19th century cocaine-and-opium teething syrups.

**Cheapened care for the elderly**: outsourcing the care of aging parents to corporations being juiced by Private Equity interests and eventually robots seems morally wrong. Applying the same Bregman/Appiah framework:

- Known wrong: nursing homes are depressing, lonely places with low quality care.
- Avoid uncomfortable facts: adult children rarely visit, and tend to change the subject.
- Child justification: why does their loving grandparent have to live in a clinical box with strangers?


# Things that did not pass the sniff test

## Negative externalities are hard to quantify
> A corporate lawyer, for instance, does some $30,000 of damage to society each year, a commercial banker more than $100,000.'

I'll admit this sounds directionally correct, but these numbers are very fishy and involve a ton of assumptions. I'd love to be able to quantify such externalities, but I just don't trust that we can do that yet.

## Activist subcultures are not behind every civilizational milestone
Bregman asserts:

> Every milestone of civilization was first seen as a crazy idea of some subculture or another

Many examples he cites in the book do fit the bill, specifically the Abolition of Slavery and Women’s Suffrage. But are these the exception to the rule?

Certainly this is NOT true for technological revolutions which underpin many massive civilizational milestones. The green revolution or the eradication of smallpox weren't driven by "fringe activist subcultures," but by technocratic state-backed scientific initiatives. Rutger seems to elevate charismatic moral campaigns while ignoring the quiet, institutional, and technological grinding that actually scales human welfare.

Even in the realm of moral revolutions this reads like romantic hyperbole. The Magna Carta, for example, did not emerge because of some fringe peasant groups, but because it was forced upon the King by the richest, most powerful, and highest-status military elites in the country. The Barons were driven by self-interest and tax protection, not human rights and altruism.

International humanitarian law similarly did not come from activist pacifists, but as a pragmatic reaction to the shocking, systemic slaughter of World Wars I and II. They were drafted and signed by mainstream career diplomats and military generals.

## Monastic fallacy of ignoring passion
Rutger's ideal is monastic. Don’t start out by asking “what’s my passion”, but ask instead “how can I contribute most?” You, dear reader, should become an optimization engine for worldly utility. Your personal preferences are treated as noise to be minimized.

> To earn a spot, you must first of all be radically open-minded. Forget your passions. Abandon your pet causes. Odds are you'll soon be setting up an organization to do something you'd never ever considered. "I think the cause I'm now working on would have ranked lowest on my list going in," one graduate tells me.

Some people don't care what they work on. But if I am not intellectually stimulated, I struggle to be excited about the project. Perhaps it's a character flaw, or being overly spoiled in my career. But I think ignoring passion is the wrong call.

## Sizable problems are rarely overlooked
Rutger proposes the 3S framework for selecting a problem. Ensure that it is:

1. Sizable
2. Solvable
3. Sorely overlooked

I would like to take issue with 1. Truly overlooked problems are almost never sizable at inception. If you only look at things that are already pre-quantified as "sizable," you will end up working on the same consensus issues as everyone else.

I really like the idea of solving niche problems that affect a few people, but profoundly. Maybe the total addressible market is bigger than you think!

One example of this is accessibility. The markets for blind and deaf people are far smaller than the general public, hard to monetize, and largely done as a PR play. But if we allow ourselves to start there, the ultimate product experience will be better for everyone. In a loud environment, we are all hard of hearing.

Small is beautiful.

---

Moral Ambition is a useful lens through which to consider what's important in a life, but it's not the only one. Rutger agrees, and his quote buttresses the argument:

> Your legacy is never one thing. Your legacy is every life you've touched, every person whose life was either moved or not. It's every person you've harmed or helped. That's your legacy. — Maya Angelou

Despite my criticisms, this book succeeded in doing exactly what a good book should do: it forced me to step back and re-evaluate my priorities. I will end positively with a provocative question this book left me with:

**What is a dry, boring, or deeply unsexy system that is intellectually thrilling to dissect, which everyone else is ignoring?**

---
title: Good Inside by Becky Kennedy
rating: no
posted: June 17, 2026
---

I’m not actually going to recommend this book, but I figured I might as well post a quick review anyway.

Becky's pitch of the book is highly attractive: _I don't believe in trade-offs. You can have it all, and everyone is good inside._ Of course this is a bestseller. It tells highly anxious, guilt-ridden, burnt-out parents exactly what they want to hear, interspersed with heavy-handed cheerleading: "It's not too late," "You're doing great". I was left waiting for the hard truth, and though I found anything but that, the book was definitely a catalyst to get me thinking about parenting.

Because to me, "good inside" is insufficient. Of course our kids are good inside! But my job as a parent is to raise kids that are also _good outside_.

![Why not good outside?](/assets/book-reviews/good-outside.jpg)

---

When S initially pitched this book to me, it sounded like Becky was aiming for a synthesis between old and new school parenting:

1. Thesis (old school): Punish them and tell them off and send them to their room
2. Antithesis (new school): Do nothing and just say “ok I hear what you’re saying, that must be hard”
3. Synthesis. Somehow acknowledge their behavior is unacceptable while reaffirming that they are fundamentally good.

But as far as I can tell Becky lands right back at new school parenting. Under her system, there are no consequences, no loss of privileges, no friction afterward. The only remedy is to build more connection capital with the misbehaving kid and hope that eventually their behavior will change.

But here's what I'm most confused about. Why not ALSO let the kid sit with the tension that "I am good inside" and "I just did something bad outside?" That tension is supposed to feel uncomfortable. It’s called having a conscience.

# What I liked

- Most Generous Interpretation (MGI), rhymes with 'do not attribute to malice what can be adequately explained by incompetence' and 'reasonable person principle'. These concepts are close to my heart.
- Connection capital and "emotional bank account"
	- When things get tough between me and the kids, it really helps to have this blanket of good times and happy and sweet moments between us to fall back on and paper over some of the fissures as they may disagree with me or misbehave. And as they get older, I'm going to be able to control them less and sticker charts and such. So we need to come to a good place now.
	- Why is it that my youngest kid keeps asking to go to the toy store and I keep saying no? Maybe I should initiate sometime. Like, hey, let's do something fun and get you a treat that you really want!
- Becky proposes what could almost be described as an OODA loop, except it never really closes
	- Observe: There's a misbehavior.
	- Orient: Take a breath. Understand what is the most generous interpretation of what the kid is thinking inside. Use a few of her questions, like, what do you think is happening in their head right now? What is a similar example from your own life that you can think of?
	- Decide: is anyone in danger? Action A, otherwise Action B.
	- Action A: get them out of the situation immediately.
	- Action B: have a non-punitive conversation with them. Just kind of echoing to them what you think is happening in their head. Build more connection capital and they will eventually stop misbehaving.

# What I didn't like

Becky is imprecise about guilt and shame.

- She collapses all negative self-evaluation in children under the umbrella of toxic shame, and then claims that shame is always bad.
- But feeling guilty about misdeeds can be quite good! Reiterating: it's not that the kid is bad. It's that their action was bad. Differentiate actions from identity.
- If we define guilt as 'what you did was bad' and shame as 'you are bad,' we find a distinction that Becky fails to discuss properly.
- This is a framework I like:

|| Target: Behavior/Action| Target: Identity/Self|
| --- | --- | --- |
| **Source: Internal** <br>_(Private / Conscience)_ | ✅ **1. GUILT**: "I did a bad thing." <br>• Function: **Self-Correction.** Signals that your actions violated your own moral compass. Drives repair.           | 🚫 **2. CORE SHAME**: "I am bad/defective." <br>• _Function:_ **None**. Self-loathing that leads to hiding, depression, or defensive rage.                        |
| **Source: External** <br>_(Public / Social)_      | ✅  **3. ACCOUNTABILITY**: "The group says my action was wrong." <br>• Function: **Pro-Social Alignment.** Teaches kids the cost of breaking social contracts. | 🚫 **4. HUMILIATION**: "The group sees me as worthless." <br>• _Function:_ **Tribal Policing.** Historically kept individuals in line under threat of banishment. |

- We want to avoid targeting the self (second column) because I agree that of course the kid is "good inside", but the first column is fair game.
- It aligns with [[Kegan's adult development theory (ADT)]] too. A Kegan 3 child is entirely governed by external social forces (demanding external accountability), whereas a Kegan 4 child has internalized those boundaries to form a self-governed conscience (which experiences internal guilt when failing its own standards)
- “Connection is the opposite of shame”
- No. This is just outright confusing. Yes connection is good, and right shame is not good. But how are they opposites?!

No feeling should ever be suppressed. She doesn't even state it explicitly, but it is implied everywhere.

- Modern therapeutic parenting (Dr. Becky) has imported IFS, a psychoanalytic model designed for severe trauma and applied it to everyday childhood tantrums. The result is an ideology that treats basic self-discipline and emotional containment as if they are forms of violence.
- Not all human impulses are equally benign! Some human impulses are genuinely destructive and antisocial. Sitting with the discomfort of having done something bad (and feeling the sharp sting of internal judgment) is how moral character is forged. If you treat every antisocial behavior as a delicate "part of the self" that needs gentle dialogue, you rob the child of the adaptive training data they need to survive in a world that will judge them on their behavior, not their internal intent.

Anyway now that I've processed this book, I think I'm somewhat in agreement but would augment the OODA loop:

- Observe: There's a misbehavior.
- Orient: Take a breath. MGI: what's happening in their head right now? What is a similar example from your own life that you can think of?
- Decide: is anyone in danger? Action A, otherwise Action B.
- Action A: get them out of the situation immediately.
- Action B: Be firm but kind, and don't be afraid to articulate that "I know you're a good kid" but "this behavior is totally unacceptable". Echo what you think is happening in their head. Build more connection capital and they will eventually stop misbehaving. But also, lean on natural consequences.

I want my child to sit in the uncomfortable gap between their identity (good) and their action (bad) so they develop a self-correcting conscience (Kegan 4). But I think Becky wants to eliminate that discomfort immediately.

---
title: The Immense Journey by Loren Eiseley
rating: yes
posted: June 2, 2026
cover: /assets/book-covers/immense-journey.jpg
---

Loren Eiseley's *The Immense Journey* is a collection of personal naturalist story-essays from the 1940s and 1950s. It's hard to classify, but I would describe it as a highly imaginative intersection of natural history, poetic memoir, and evolutionary philosophy. I especially loved "The Slit", "The Flow of the River", "The Deeps", "How Flowers Changed the World", and "The Bird and the Machine". Best read in nature to match the slow and contemplative pace.

What follows is less of a review, and more of an excuse to pull on a few of the many compelling threads Eiseley weaves together throughout the book.

### Understanding time through space
In "The Slit", as Eiseley climbs carefully down a slot canyon, his downward movement traces a journey back in time. This literary device reminded me of one of my favorite stories from Aldo Leopold called "Good Oak" where the author recalls a crew of lumberjacks felling a dead oak, and peeling back the layers of time as their saw cuts through each annual circle in the cross-section of the tree. As he does this, Leopold retells the history of his 80 acre Sand County farm from the oak's perspective.

Later, in "The Deeps", Eiseley follows Sir Charles Thompson on a virtual descent to the bottom of the ocean. Once again, going deeper corresponds to a move back in time:

> To Sir Charles Thompson, however, the abyss was more than haunted. It was the world of the past.

Thompson was involved in the laying of the first transatlantic cable, and hoped to find an ancient world in the depths, but was ultimately disappointed.

I'm obsessed with time becoming space and I see it everywhere now. I'm not normally a Wagner fan; four hours is too long for an opera, and the associatiation with Nazis is a challenge, but I made an exception for Parsifal. In Wagner's mythic realm, Parsifal remarks that he feels he has barely walked, yet has traveled vast distances. You see, my son, here time becomes space:

<iframe width="560" height="400" src="https://www.youtube.com/embed/Ysm44rqhLss?si=_zzqon9Xibg2ObeK" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

Despite having conquered terrestrial space, we are fundamentally limited in time. We have our ~80 year lifespan to experience the world directly. Other than that, we can time travel only through geological strata and great books like these (see [[Temporal range hasn't expanded like spatial range]]). Eiseley describes it well:

> We have joined the caravan, you might say, at a certain point. We will travel as far as we can, but we cannot in one lifetime see all that we would like to see and learn all that we would hunger to know.

## Ancient sea within us
I read recently that the interior of a cell mirror the chemical environment of a carefully maintained Precambrian tide pool. Eiseley describes it more poetically:

> All of the tremendous differences between living forms have been achieved only by the elaboration of devices for the maintenance of that inner nourishing liquidity in which cells can live and grow within a certain range, certain narrow range of tolerance. Not for nothing has the composition of mammalian blood led to our description as, 'walking sacks of seawater'. Not for nothing did the great French physiologist Bernard comment that, 'the stability of the interior environment is the condition of free life'

Time is not our only constraint, though. Most mammals must maintain their internal temperature at 36 - 40 °C. Stray away from that and you're dead.

Even in the realm of space, we exist within a highly fragile coordinate system. As you climb into the mountains, you end up in temperature extremes: too hot in the sun, too cold in the shade. As you descend into the ocean depths, the pressure becomes oppressive, it's too dark and damn cold.

## Evolution without a plan
It's easy to think of ourselves as the pinnacle of some kind of divine plan.

> Men have been men for so long that they tend not to question the fact. All their experience tells them that their children will precisely resemble themselves; that kittens will become cats and cats will have kittens, and that even caterpillars, though the pattern seems a little odd, will become butterflies, and butterflies will produce caterpillars. It is so habitual an event that we do not stop to ask why this happens...

This is true even for close observers of nature:

> "Geology," said one writer, "un-rolls a prophetic scroll, in which the earlier animated creation points on to the later."

Louis Agassiz, a famous 19th century naturalist and part of the broader [Agassiz family](https://en.wikipedia.org/wiki/Agassiz_family) that founded the [eponymous city in BC](https://en.wikipedia.org/wiki/Agassiz,_British_Columbia) imagined the world as an implementation of greatness planned by a divine entity:

> This plan of creation has not grown out of the necessary action of Physical laws, but was the free conception of the Almighty Intellect, matured in his thought before it was manifested in tangible external forms

But this is not how evolution works! We are very much just jumping from stepping stone to stepping stone. This is described well in "The Snout", describing the awkward desperate flailing of the mudskipper as it transitioned to land. It was not a smooth transition and we have no idea where things are going. Eiseley sees this clearly, again evoking the downward in space → backward in time idea.

> I read a book in which a prominent scientist spoke cheerfully of some ten billion years of future time remaining to us. He pointed out happily the things that man might do throughout that period. Fish in the sea, I thought again, birds in the air. **The climb all far behind us, the species fixed and sure.**

Like the mudskipper, we are not immune from change. Eiseley thinks we are still in a "Ptolemaic" world view, despite the Copernican revolution. This rhymes a lot with [Why Greatness Cannot Be Planned by Kenneth O. Stanley](/books/why-greatness-cannot-be-planned/).

## How Flowers Changed the World
[Entangled Life by Merlin Sheldrake](/books/entangled-life-by-merlin-sheldrake/) turned me on to the history of trees. Trees emerged in the Devonian period 350 million years ago, creating a huge stockpile of wood for the next 60 million years. Then fungi evolved to decompose wood, leaving a huge layer of tree mass in the layers of the earth (see [[Evolution of fungi and plants from 1500 ma to 290 ma]])

In "How Flowers Changed the World", Eiseley opened my eyes to an even more pivotal role of flowers in the coevolution of mammals.

Flowers didn't exist until late dinosaur age. This is surprising, but at first I didn't get it: who cares about pretty petals and such? Here I found Eiseley's prose to be more poetic than explanatory, so I had to do a bit of external reading to piece things together.

Flowers aren't just pretty little things, but the reproductive organ of angiosperms. Angiosperms (literally "enclosed seeds") emerged around 130 Ma during the Cretaceous period and are distinct from their earlier and simpler cousins the gymnosperms circa 300 Ma slightly after the evolution of trees.

The critical thing to understand about angiosperms is that they are a very varied category of plants. Less roses and decorative flowers, more fruit trees, like a cherry blossom that gets fertilized and turned into a delicious and ripe cherry fruit. Maple and oak trees are angiosperms too, despite not having traditional looking flowers and fruits.

Most critically, grass is an angiosperm. It just has tiny flowers and no petals. But its energy density helped produce the largest land mammals that have ever lived, including the gigantic herbivorous beasts which fed the charismatic meat eaters of the dinosaur age and onward.

> Flesh eaters though these creatures were, they were being sustained on nutritious grasses one step removed. Their fierce energy was being maintained on a high, effective level, through hot days and frosty nights, by the concentrated energy of the angiosperms. That energy, thirty per cent or more of the weight of the entire plant among some of the cereal grasses, was being accumulated and concentrated in the rich proteins and fats of the enormous game herds of the grasslands.

Eiseley makes an argument that angiosperms ultimately provided the energy density necessary for advanced, warm blooded animals. I kept thinking of the humming bird's dependency on highly energy dense nectar for its sustenance. But compared to lumbering dinosaurs, we are a sort of humming bird.

Wheat, cereal and other grains are also angiosperms, and critical to the development of human civilization.

## Angiosperms and animal eggs and r-K selection
There's a fascinating parallel between the development of angiosperms and amniotic eggs.

Gymnosperms and their more ancient spore bearing cousins often produce millions of unprotected seeds that are distributed across the world by the wind. Similarly, female fish lay their eggs in the water and rely on male fish for fertilization ex-utero. Both the pre-angiosperm and fish egg strategies aim for quantity over quality. In terms of [[r-K selection theory]], they are r-selected.

The (amniotic) egg is a reptile innovation (~312 Ma). The egg became self-contained, internally fertilized and highly protected by the mother. Mammals reuse this idea, retaining the egg inside the body rather than laying it, and pushing toward fewer offspring with far higher value. In terms of r-K selection theory, both mammals and angiosperms push towards K-selection relative to their predecessors.

## Memorable encounters with animals
In "The Slit", Eiseley climbs through a narrow canyon and finds a Paleocene rodent skull staring at him. Surprised, he senses his own mortality: what if I get stuck down here? As he considers his own ancestry, he can't help but imagine his own inevitable future as a fossil. It’s so cute that Eiseley constantly sees proto humanity in little rodents.

Eiseley recounts how he had to capture an exotic animal for his work — a disturbing departure from the usually romantic life of a naturalist. He found a male hawk perched in an abandoned cabin in the woods. After a bloody scuffle, he captured the bird in a box, separating him from his mate. After a sleepless night, the naturalist's conscience could no longer bear it, and he freed the bird the next day:

> I saw them both now. He was rising fast to meet her. They met in a great soaring gyre that turned into a whirling circle and a dance of wings. Once more, just once, their two voices, joined in a harsh wild medley of question and response, struck and echoed against the pinnacles of the valley. Then they were gone forever somewhere into those upper regions beyond the eyes of men.

This story, "The Bird and the Machine" is framed as a rebuttal to an NYT article claiming that science would soon replicate life in machines. Eiseley knows where he stands:

> The machine does not bleed, ache, hang for hours in the empty sky in a torment of hope to learn the fate of another machine, nor does it cry out with joy nor dance in the air with the fierce passion of a bird.

Lastly, in "The Flow of the River", Eiseley encounters a fish frozen in ice. He cuts out the ice block and brings it home to thaw in a fish tank. In a tender geological joke, he speaks to the fish:

> "Some of your close relatives have been experimenting with air breathing," I remarked, apropos of nothing, as I gathered him up. "Suppose we meet again up the in the cottonwoods in a million years or so."

Later the fish jumps out of the tank and suffocates. Eiseley reflects on their shared "water brotherhood" in a famous quote:

> In many a fin and reptile foot I have seen myself passing by—some part of myself, that is, some part that lies unrealized in the momentary shape I inhabit.

## What aged poorly
A few of the chapters towards the middle of the book seem to have aged poorly. Much of it has to do with human evolution and a search for the missing link. He spends a lot of time on the then-recently debunked Piltdown Man Hoax from the 1950s, and speculating about [the Boskops](https://www.johnhawks.net/p/the-amazing-boskops).

The state of the science has changed quite a bit since then with the discovery of Lucy (1974) and the Denisovans (2010). The physical anthropology in these chapters feels dated, in sharp contrast with the timelessness of Eiseley's existential wonder.

In other words, topicality ages but geology doesn't. Adding to this feeling are interjections like "the reader may remember in 1956", or framing a story to debunk a contemporary New York Times article, which is anything but timeless.

Despite my less preferred sections, some random facts I picked up include that the human brain triples in size over the first 3 years of life and that human brain volume has been shrinking for 10,000 years.

## Concluding thoughts
Sometimes Eiseley veers into contemplative, almost theological awe a bit like Entangled Life. Other times it is more scientific and biographical and more like [When We Cease to Understand the World by Benjamín Labatut](/books/when-we-cease-to-understand-the-world-by-benjamín-labatut/). Every time though, Eiseley is deeply humanistic, always elevating human kindness above intelligent machines. I'll give him the last word:

> The need is not really for more brains, the need is now for a gentler, a more tolerant people than those who won for us against the ice, the tiger, and the bear. The hand that hefted the ax, out of some old blind allegiance to the past fondles the machine gun as lovingly. It is a habit man will have to break to survive, but the roots go very deep.

---
title: Dungeon Crawler Carl by Matt Dinniman
rating: yes
posted: May 18, 2026
cover: /assets/book-covers/dungeon-crawler-carl.jpg
---

It’s definitely pulp, but is it fiction? McLuhan would have a heart attack. Am I listening to a game? Am I playing a book? Dinniman bizarrely splices a traditional narrative with literal video game interfaces. While entertaining, it feels like cheating because it borrows the dopamine loops of a different medium rather than offering literary depth.

But underneath the veneer of juvenile humor, the crawler's world is bleak. The tiny fraction of surviving humans are enslaved in an AI dungeon and subjected to a panopticon. Its follows, favorites, and patronage system are depressing and nihilistic, especially against the backdrop of naked profit-seeking corporations and a sprinkling of bigotry (Did you really have to name the NPC rat Mordecai? Do your research, man)

Despite everything, it's a genuinely fun ten hour joke. And Jeff Hays' narration is excellent.

---
title: The Courage to Be by Paul Tillich
rating: yes
posted: April 28, 2026
cover: /assets/book-covers/courage-to-be.jpg
---

Paul Tillich’s The Courage to Be is a dense, philosophical manual for meaning masquerading as theology. Born from the ashes of post-war Europe, Tillich rails against collectivism with an almost Randian fervor. Beneath this mid-century veneer lies a deeply resonant, borderline heretical framework proposing a "God above God" that feels acutely relevant to our modern crises and reminded me of the abstractions of the Rambam (see [[Negative theology and via negativa (Maimonedes)]]).

The overall thrust of the book seems to be that throughout history, there are periods when we are engulfed in a crisis of meaning, an onset of anxiety and existential dread, in which we must assert our existence without relying on dangerous shortcuts to escape the void. Tillich prescribes "active negativity", facing the void and asserting your existence in a stoic way.

At the outset of the book Tillich asks a provocative question: in this time of modernity, does the Reformation need a Second Reformation? He writes as if he were a Second Luther hoping that "The Courage to Be" could be his ninety-five theses, saving Christianity for the postwar modern intellectual. But his ideas proved too abstract for a mass awakening. Instead, I read this book as a sort of manual for meaning, like a self-help book with a narrow audience.

Tillich proposes three kinds of anxieties, each dominant at the end of an epoch:

| Epoch end        | Dominant anxiety            | Civilizational symptom                       |
| ---------------- | --------------------------- | -------------------------------------------- |
| Late antiquity   | Ontic (death, fate)         | Mystery cults, Stoicism, early Christianity  |
| Late Middle Ages | Moral (guilt, damnation)    | Indulgences, Reformation, self-flaggelation  |
| Late Modernity   | Spiritual (meaninglessness) | Depression epidemic, nihilism, AI disruption |

In Tillich's time after the World Wars, the Holocaust, the dropping of the atom bomb, humanity was plagued by the anxiety of annihilation. This was compounded by a disillusionment with The Enlightenment. The idea of progress culminating in a utopian society was shattered by WWII. Science didn't bring utopia; it brought industrialized slaughter and the Cold War.

This threat of annihilation and disillusionment with progress has lingered in the background since then, and now eighty years later we face a compounding anxiety of obsolescence. The collective utopian dream died in the late 20th century, and was replaced by hyper-individualism. Our worth became tied to intellect, creativity, and career. AI directly attacks this the work-as-identity paradigm, threatening the bedrock of our modern sense of self-worth.

When an era's meaning-structure collapses, humans panic and seek shelter. Tillich frames Fascism, Nazism, and Communism as pathological extremes of the Courage to Be as a Part. Individuals surrender their selfhood to escape the anxiety of freedom and meaninglessness. They gain a sense of belonging, but at the cost of total conformity and the annihilation of the individual soul. (Tillich’s framework is deeply anchored in his direct experience with 20th-century totalitarianism. He was one of the first non-Jewish professors fired by the Nazi regime in 1933 before fleeing to the US.)

Tillich exalts Dürer’s Knight as a hero. He faces the Devil and Death, but carries on. He is "alone but not lonely".

![Dürer’s Knight](/assets/durer-knight.jpg)

Tillich’s whole point is that you cannot have the "Courage to Be" unless you can both live fully and face the void.

Tillich emphasizes never falling into the collectivist trap, and finding the "Courage to Be yourself", but as usual, we may have overcorrected. Now this virtue of Stoic aloneness itself has become a vice. In [The Monks in the Casino](https://www.derekthompson.org/p/the-monks-in-the-casino), Thompson writes about young men who are increasingly retreating into a toxic asceticism, trading pro-social milestones for porn, posting, and pervasive sports betting.

Tillich's "Courage to Be as Oneself" requires what he calls active negativity: facing the void AND living fully. A 2x2 emerges as a result.

| | Lives Fully|Withdraws|
| ------------------ | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| **Faces the Void** | **Dürer's Knight**<br>Sees the abyss, knows nothing is guaranteed, rides forward anyway. | **The Doomer**<br>Sees the abyss and since nothing matters why bother? |
| **Fears the Void** | **The Hedonist**<br>Lives large, consumes endlessly, hustles, and hides from the void.   | **The Casino Monk**<br>Runs from the void by shrinking into a screen.  |

Our challenge is not just that we face the void, but that our predominant coping mechanisms are tribalism, mindless hedonism, and digital withdrawal, ensuring we never live fully. Tillich’s Second Reformation may not have materialized, but his prescription remains vital: true courage requires riding forward into an uncertain future, looking the Devil in the eye.

---
title: Breath by James Nestor
rating: yes
posted: April 23, 2026
cover: /assets/book-covers/breath.jpg
---

After falling down a rabbit hole on interoception, the vagus nerve, and cortical overrides, reading Breath was the logical next step. Overall I found it a good pop-sci overview that filled some gaps in my reading, but I wish it was more rigorously written. There are some issues with structure and Nestor takes too many liberties for my taste. The result is that separating the wheat from the chaff is left to the reader.

Despite the inaccuracies, I really liked Nestor's willingness to jump in and try many of the breathing experiments on himself. He entertainingly recounts the effect of various breathing exercises and, importantly, calls out the ones that didn't work too. He begins the book with his feelings after clogging up his nose for weeks as part of a study. Towards the end he breathes in a nasty 30% CO2 mixture that is known to cause complete panic. He reliably panics, yet does it repeatedly. The things we do for science... Or at least to make a pop-science book more compelling!

## CO2 and breathing
The physical urge to breathe is not primarily driven by a lack of oxygen, but by the accumulation of carbon dioxide:

> The nagging need to breathe is activated from a cluster of neurons called the central chemoreceptors, located at the base of the brain stem. When we’re breathing too slowly and carbon dioxide levels rise, the central chemoreceptors monitor these changes and send alarm signals to the brain, telling our lungs to breathe faster and more deeply. When we’re breathing too quickly, these chemoreceptors direct the body to breathe more slowly

Nestor recounts a story about a certain S. M., who had been completely fearless because of damage to her amygdala. It turns out the anti-asphyxiation mechanism lives in the brainstem, predating emotional fear.

> A single puff of carbon dioxide did to S. M. what no snakes, horror movies, or thunderstorms could. For the first time in 30 years, she’d felt fear, a full-fledged panic attack.

Panic attacks and anxiety are often driven by hypersensitivity to internal bodily sensations (see [[Interoception is perception of internal signals from the body]]), and this hypersensitivity can be tuned with exposure therapy.

# A brief history
The earliest mentions of breathing trace back to India and China 3000 years ago, where the concept of prana and chi (roughly life force) was associated with breathing. The earliest examples of breathing exercises date back to the Indus Valley show seals depicting a seated man, "his belly is filled with air, as he consciously inhales." These techniques eventually diffused to India, though Nestor takes some liberties with dates and the specifics of the techniques here:

> By around 500 BCE, the techniques would be filtered and synthesized into the Yoga Sutras of Patanjali. Slow breathing, breathholding, deep breathing into the diaphragm, and extending exhalations all first appear in this ancient text.

At this time, “Yôga” (pronounced yo-o-o-o-oga) was almost completely unrecognizable compared to the modern version. Poses were done once and held for an excruciatingly long time, emphasizing a focus entirely on breathing.

# Healthy breathing posture
- Breathe through your nose
	- Periodically self-check during the day: was my mouth closed?
	- Mouth taping at night
- Breathe less frequently
	- The ideal resting breathing rate is much slower and lighter than the modern default: about 5-6 seconds inhale, and 5-6 seconds exhale
- Breathe more fully
	- Full exhalations are seldom practiced. Most of us engage only a small fraction of our total lung capacity with each breath
- Breathe regularly
	- People checking their email freeze and don't breathe. It's like sleep apnea while awake, also called "screen apnea".


# Why bother doing breathing exercises?
Breathing is a rare bodily function which is autonomous but can be overridden consciously. Modern life keeps us trapped in a state of continuous, low-grade sympathetic stress. This is a "half-anxiety" where the vagus nerve is neither fully resting nor fully reacting.

The breathholding that occurs in sleep and constant partial attention is unconscious—it’s something that happens to our bodies, something that’s out of our control. The breathholding practiced by the ancients and revivalists is conscious. Consciously engaging in heavy breathing exercises (like Tummo or the Wim Hof Method) forces the body into an acute, extreme state of sympathetic panic on command.

My mental model is that by intentionally redlining your nervous system through exercises that flood the body with oxygen, crash CO2, spike CO2 and induce hypoxia, you train the vagal network to better handle extremes. (See [[Manufactured suffering for resilience, antifragility and happiness]]):

>  It forces the body into high stress one minute, a state of extreme relaxation the next. Carbon dioxide levels in the blood crash, then they build back up. Tissues become oxygen deficient and then flooded again. The body becomes more adaptable and flexible and learns that all these physiological responses can come under our control. Conscious heavy breathing, McGee told me, allows us to bend so that we don’t get broken. [...] They stress the body on purpose, snapping it out of its funk so that it can properly function during the other 23½ hours a day. Conscious heavy breathing teaches us to be the pilots of our autonomic nervous systems and our bodies, not the passengers.

# Bullshit filtering
### "Mewing"?
Chewing... mewing... I mostly ignored this part of the book. It's already controversial and closely associated with looksmaxxing, which puts it on very shaky ground. Additionally, Nestor writes:

> Stanford University Press published a 216-page monograph by famed evolutionary biologist **Paul R. Ehrlich** (!) and Dr. Sandra Kahn, an orthodontist, detailing hundreds of scientific references that supported Mew’s research.

Ehrlich was a famously terrible forecaster, known for motivated reasoning toward catastrophism. His endorsement makes me even more skeptical of Mewing.

On the other hand, I'm less skeptical about palate expanders for children because they are growing and have much higher bone plasticity than adults. It's also mainstreamed by dentists and more palatable (pun intended) compared to chewing gum all the time.

### Roman baths?
> Breathholding hacks, or, as Feinstein would call them, carbon dioxide therapies, have been around for thousands of years. The ancient Romans prescribed soaking in thermal baths (which contained high levels of carbon dioxide that was absorbed through the skin) as a cure for anything from gout to war wounds.

Hydrostatic pressure, mineral content, the heat, and the parasympathetic shift of resting in warm water probably contribute much more to healing than the marginal increase in carbon dioxide.

### Diseases of civilization?
> Nine out of ten of the top killers, such as diabetes, heart disease, and stroke are caused by the food we eat, water we drink, houses we live in, and offices we work in. They are diseases humanity created.

This is a very shallow reading of the fact pattern. We didn't necessarily create these diseases; we just stopped dying of cholera at age 30. Abundance in one dimension breeds scarcity in others.

### The single cause fallacy
Hypoventilation (underbreathing) exercises can simulate altitude training at 6,500 ft. Nestor recounts several notable athletes that achieved great results using these methods, though both examples he uses are over a half-century old now.

Emil Zátopek used hypoventilation exercises to win the 5k, 10k and marathon at the 1952 olympics. Nestor omits that Zátopek is more famous for popularizing interval training.

James Councilman trained his swim team using hypoventilation techniques for similarly spectacular results in races (1970s). Nestor omits that Councilman was also famous for pioneering underwater filming.

# Personal interventions
To avoid scaring S, I tried mouth taping during a recent work trip. The tape stayed on, and Snore Lab also confirmed that I'm not much of a snorer.

That said, I'm pretty sure I've experienced screen apnea, and maintaining correct breathing posture continuously seems really hard to me. There are too many things to track: nose breathing, breathing frequency, regularity, and amplitude. As an experiment I'm trying a random timer (found the Lotus Bud app) to periodically check for mouth breathing, and remind me to take some heartbeat-synced box breaths on occasion.

I found that [4-7-8 breaths](https://www.youtube.com/watch?v=gz4G31LGyog) seem to help get to a faster bedtime than my symmetric 4-4-4-4 box approach. The long hold builds carbon dioxide and dilates blood vessels, and the even longer exhale slows the heart rate. Going to sleep, rather than counting seconds, I prefer to use my heartbeat as a reference. While walking, count steps instead.

I've also started to incorporate Wim Hof-style pre-shower breathing (a few rounds of: 30–40 deep, rhythmic breaths, followed by a long exhale and breath-hold), then a shower that ends with 30s of cold exposure. The huffing and puffing is odd, but definitely helps to withstand the brutally cold shower.

---
title: Definitely Maybe by The Strugatskys
rating: yes
posted: April 17, 2026
cover: /assets/book-covers/a-billion-years-before-the-end-of-the-world.jpg
---

*Note: I listened to the audio version of this book in Russian. The original title (1977) is directly translated as "A Billion Years Before the End of the World", which I prefer to the English translation "Definitely Maybe", which has nothing to do with the Oasis Album (1994) or the romcom (2008).*

Malyanov and his small circle of Leningrad scientist friends are on the brink of paradigm-shifting discoveries. Suddenly they are besieged by absurd, escalating interruptions: unbearable heat, unexpected deliveries, mysterious and extremely attractive women, and fake murder investigations. The antagonist could be the secret Council of the Nine, or extraterrestrials, or perhaps a "Homeostatic Universe". Whatever the case, it identifies and applies pressure to the scientists' greatest vulnerabilities.

Presented as the protagonist's fragmentary journal, the book is full of abrupt transitions. "Suddenly the door opened and from there... part 6." "Stepped over the threshold and... chapter 10." These abrupt breaks simulate the disorientation and bending of probability that Malyanov and his friends experience when the Universe interrupts their work.

The endless stream of Russian tea drinking, alcohol consumption, and references to Vysotsky and Okudzhava ground the novel in a familiar, 1970s Soviet era kitchen-table culture.

### Surface reading: personal failure or a hostile universe
Was Malyanov's predicament simply due to some sort of writer's block? Was it perhaps the psychological terror of actually completing a paradigm-shifting work? Seemingly not, since Zakhar and Weingarten observe similarly paranormal activities.

In Vecherovsky's detached, almost alien interpretation, Nature balances the increase of entropy with the increase of localized order due to intelligence. If scientific discovery accelerates too fast, it threatens the structural equilibrium of the universe. The universe automatically generates pushback. This is a grimly elegant answer to the Fermi Paradox: civilizations don't destroy each other, and they don't hit physical limits. The universe simply turns up the resistance every time a mind gets close enough to matter. Vecherovsky frames this as a law of physics, not malice.

The Universe (read: the Soviet state) has invaded Malyanov's private life, destroying the quiet space required to do great work, and threatening the things he loves the most.

### The political layer and the totalitarian allegory
Two years before this book was written, Boris Strugatsky was a witness in a KGB case called the Kheifetz affair, in which a poet was prosecuted for "anti-Soviet literature." Given this fact, and the desire to circumvent the censors, the Strugatskys' Homeostatic Universe points at the Soviet machine.

Towards the climax of the book, Malyanov, in a fever of exhaustion and dread, imagines Vecherovsky's voice reciting Bulat Okudzhava's poem [Счастливчик](https://ls.pushkininstitute.ru/lsslovar/?title=%D0%9C%D0%B5%D0%B4%D0%B8%D0%B0%D1%82%D0%B5%D0%BA%D0%B0:%D0%9E%D0%BA%D1%83%D0%B4%D0%B6%D0%B0%D0%B2%D0%B0_%D0%91.%D0%A8._%D0%A1%D1%82%D0%B8%D1%85%D0%BE%D1%82%D0%B2%D0%BE%D1%80%D0%B5%D0%BD%D0%B8%D0%B5_%C2%AB%D0%A1%D1%87%D0%B0%D1%81%D1%82%D0%BB%D0%B8%D0%B2%D1%87%D0%B8%D0%BA%C2%BB) ("The Lucky One"), about Pushkin:

> He knew how to scrawl on paper by candlelight
> He had something worth dying for at the Black Stream

Pushkin lived in Tsarist Russia, was exiled, and was fatally shot in a duel at 37. Yet, the 1970s Soviet intellectual views him as lucky since he was free to write without the rulers of the "Homeostatic Universe" breathing down his neck.

The Homeostatic Universe has an interpretation beyond the narrowly Soviet context. "Tonton Macoute" is used metaphorically by the characters to describe an irrational, terrifying, and oppressive force acting against them, a reference to the [Haitian paramilitary secret police](https://en.wikipedia.org/wiki/Tonton_Macoute). The reference makes the mechanism global — same force, different flag.

### The double bind
Ultimately, the Strugatskys refuse to resolve what the Homeostatic Universe actually is. What's clear is that the characters in "A Billion Years Before the End of the World" are fundamentally stuck in a double bind.

**Option A: Surrender**. Malyanov (Малянов = маленький = small), Gluhov (Глухов = глухой = deaf), and Weingarten (wine) all chose to surrender. In Russian, the character's names speak for themselves; they became small, deaf, and succumbed to alcohol. They saved their families and returned to a normal life. But it came at a cost: intellectual death and living with cowardice.

> They told me that the road I took
> would lead me to the Ocean of Death;
> and from halfway along I turned back.
> And ever since, all the paths I have roamed
> were entangled, and crooked, and forsaken. — Yosano Akiko

The book quotes only the second half of the poem above, without attribution.

**Option B: Fight**. Vecherovsky chooses another path. He faces off, standing at the edge of darkness (Вечер = evening). This path lets him embrace the continuation of human progress and retain intellectual integrity. But it comes with a heavy cost: absolute isolation. Vecherovsky can only fight because he is already entirely detached from human warmth. He has no wife, no son, nothing the Universe or The State can hold hostage, so he can climb the highest mountains, freely pushing the frontier of scientific knowledge:

> Лучше гор могут быть только горы
> На которых еще не бывал
> (Only mountains can be better than mountains
> Those that you have not yet visited)

A Billion Years Before the End of the World offers no satisfying exit. Vecherovsky's freedom is real but purchased at the cost of everything that makes freedom worth having. Malyanov keeps his family and his ordinary life, but his intellectual path becomes crooked and forsaken. Whether the universe is cosmic, Soviet, or otherwise, it doesn't care which path you take. It only cares that you stop.

---
title: The Way of Man by Martin Buber
rating: yes
posted: March 29, 2026
cover: /assets/book-covers/way-of-man.jpg
---

As it turns out, Buber is surprisingly accessible. This classic reads like a self-help book grounded in Hasidic tradition. The book is fundamentally an exegesis of 18th-century folklore—a sharp contrast to [PKD's manic exegesis](/books/valis-by-phillip-k-dick/). My summary of Buber's take:

1. **Awaken**: Take stock of your situation. How are you spending your life? “Where art thou, man”? Or as my father said in my childhood: окстись!
2. **Orient**: Don't imitate others. Find your unique calling ("particular way") and pursue it holistically and energetically.
3. **Straighten**: You can solve most of your problems via self-improvement. Even relationship problems can be fixed by changing your own stance.
4. **Ground**: Everything you need is probably near. Focus on the present.
5. **Repair**: Remember the ultimate goal: your self-improvement is strictly a mechanism to improve the world.

# 1. Awaken: search your heart
When God asks Adam "where art thou", it is the Hasidic equivalent of Socrates declaring that the unexamined life is not worth living. It’s not that God does not know where Adam is. God is omniscient. It’s because he wants to produce an effect in man which can only be produced by asking such a question. It is asked not just of Adam, but of every man. Окстись, dad said to me as a child. Wake up. What are you doing with your life? Buber writes:

> It's as if man is hiding from the face of God. He cannot hide from God or hide from himself.

# 2. Orient: your Particular Way
Your calling is uniquely tailored to your disposition. This is well illustrated in the following two Hasidic stories:

> Rabbi Baer of Radoshitz once said to his teacher, the Seer of Lublin: "Show me one general way to the service of God." The wise man replied: 'It is impossible to tell men what way they should take. For one way to serve God is through learning, another through prayer, another through fasting, and still another through eating. Everyone should carefully observe what way his heart draws him to, and then choose this way with all his strength.

Once you find the path your heart draws you to, pursue it entirely. Do not try to be someone else:

> Rabbi Zusya said, a short while before his death: In the world to come I shall not be asked: "Why were you not Moses?" I shall be asked: "Why were you not Zusya?"

# 3. Straighten up and fly right
Interpersonal conflict is downstream of your internal state. This is a profoundly Stoic notion: you can fix relationships through self-intervention. Buber paraphrases his teacher quoting the Baal-Shem, mapping internal faculties to external circles of intimacy:

> "There is thought, speech and action. Thought corresponds to one's wife, speech to one's children, and action to one's servants. Whoever straightens himself out in regard to all three will find that everything prospers at his hands." Then I understood what my teacher had meant: everything depended on myself.

# 4. Ground: dig where you stand
We are conditioned to believe that meaning requires a drastic geographical or spiritual escape. We assume the answer is always somewhere else. Buber counters this with the story of Rabbi Eizik, who traveled from Cracow to Prague in search of a dream's treasure:

> Rabbi Bunam used to tell young men who came to him for the first time the story of Rabbi Eizik, son of Rabbi Yekel of Cracow: After many years of great poverty which had never shaken his faith in God, he dreamed someone bade him look for a treasure in Prague, under the bridge which leads to the king's palace. When the dream recurred a third time, Rabbi Eizik prepared for the journey and set out for Prague. But the bridge was guarded day and night and he did not dare to start digging. Nevertheless, he went to the bridge every morning and kept walking around it until evening.
>
> Finally, the captain of the guards, who had been watching him, asked in a kindly way whether he was looking for something or waiting for somebody. Rabbi Eizik told him of the dream which had brought him here from a faraway country. The captain laughed: "And so to please the dream, you poor fellow wore out your shoes to come here! As for having faith in dreams, if I had had it, I should have had to get going when a dream once told me to go to Cracow and dig for treasure under the stove in the room of a Jew — Eizik, son of Yekel, that was the name! Eizik, son of Yekel! I can just imagine what it would be like, how I should have to try every house over there, where one half of the Jews are named Eizik and the other Yekel!" And he laughed again. Rabbi Eizik bowed, travelled home, dug up the treasure from under the stove, and built the House of Prayer which is called "Reb Eizik Reb Yekel's Shul".

There is something of value to be found right where you are. Make the best of your immediate situation, because everything you need is probably not too far away.

Why are we so quick to look elsewhere? Buber's answer is that it's a trope from other religions:

> Some religions do not regard our sojourn on earth as true life. They either teach that everything appearing to us here is mere appearance, behind which we should penetrate, or that it is only a forecourt of the true world, a forecourt which we should cross without paying much attention to it. **Judaism, on the contrary, teaches that what a man does now and here with holy intent is no less important, no less true—being a terrestrial indeed, but nonetheless factual**, link with divine being—than the life in the world to come.

Judaism then reveals an even deeper monotheism than my previous conception, unifying the terrestrial and heavenly worlds.

# 5. Repair: aim outward
If you successfully wake up, find your path, and straighten yourself out, you face a new danger: stopping there. In Jewish tradition, the biblical figure of Korah represents the archetype of a man entirely "preoccupied with himself." If you optimize your life strictly for your own benefit, you fall into the Korah trap.

Self-improvement should only ever be a means to an end. You are only improving yourself to ultimately make the world better. Though Buber does not mention it, this sounds a lot like the contemporary Jewish virtue of _Tikkun Olam_, the active repair of the world.

> "What am I to unify my being for?" The reply is: Not for my own sake. This is why the previous injunction was: to begin with oneself. To begin with one-self, but not to end with oneself; to start from oneself, but not to aim at oneself; to comprehend oneself, but not to be preoccupied with oneself.

Buber underscores this point as a contrast with Christianity.

> One of the main points in which Christianity differs from Judaism is that it makes each man's salvation his highest aim. Judaism regards each man's soul as a serving member of God's Creation which, by man's work, is to become the Kingdom of God; thus no soul has its object in itself, in its own salvation.

But how do we actually fix the world? The Rabbi of Kotzk answers in a mystical way. I don't think of myself as deeply religious, but this final Hasidic story broke through all my defenses:

> God wants to come to his world, but he wants to come to it through man. This is the mystery of our existence, the superhuman chance of mankind. "Where is the dwelling of God?" This is the question with which the Rabbi of Kotzk surprised a number of learned men who happened to be visiting him. They laughed at him: "What a thing to ask! Isn't the whole world full of his glory?" Then he answered his own question: "**God dwells wherever man lets him in**."

Buber gets the last word:

> This is the ultimate purpose: to let God in. But **we can let him in only where we really stand, where we live, where we live a true life**.

---
title: Ancillary Justice by Ann Leckie
rating: yes
posted: Mar 27, 2026
cover: /assets/book-covers/ancillary-justice.jpg
---

Ancillary Justice is a well-crafted book with nice, slow reveals. I was satisfied by how Leckie merged two initially confusing storylines towards the second half of the book. Some scenes especially stuck with me, like Awn's interactions with the Lord of the Radch, throwing emotional fuel onto my pre-existing distaste for military/corporate hierarchies. I especially liked how she handled the mechanics of ancillaries interacting with themselves. For example:

> My bodies sweated under my uniform jackets. And bored, I opened three of my mouths in close proximity of the temple plaza and sang with those three voices.

By framing the story through an alien lens, Leckie bypasses typical moralizing. She instead uses the mechanics of ancillaries to build a brilliant thought experiment on control and fragmentation at different scales.

<!--more-->
# Ancillary thought experiments
As in Iain Banks' Culture Series (e.g. [Player of Games](/books/player-of-games-by-iain-m-banks/) and [Consider Phlebas](/books/consider-phlebas-by-iain-m-banks/) and [Use of Weapons](/books/use-of-weapons-by-iain-banks/)), superintelligent spaceships figure prominently. In Leckie's universe, however, these ships are major characters, commanding armies of ancillaries, human bodies that are directly controlled by these powerful AIs. A single AI ship mind typically runs both the vessel and all of its ancillary crew. 

Ancillaries are ostensibly controlled by a single central superintelligence, but much of the drama in this universe happens when this assumption is violated. What happens when ancillary systems are jammed, forcing each individual back into autonomous mode? What happens when an individual in an ancillary system begins to diverge from the rest? What happens if there's a rift within an ancillary system? And, critically, do ancillaries still retain some of the individuality that was present in their original human owner?

Leckie uses this ancillary system architecture to make broader observations about our world from the vantage point of a very exotic environment. Ancillary systems sit at an interesting scale, containing tens to thousands of different individual ancillaries; straddling the gap between a single individual and a country. The same mechanics of control, fragmentation, and growth can happen at many scales: the micro scale (one human mind), the meso scale (the ship and its ancillaries), and the macro scale (the empire).

The Lord of the Radch is herself an ancillary system. Because a single mind controls thousands of her bodies, she can personally micromanage the empire. She is simultaneously the absolute monarch and the entire upper echelon of elites.

Yet The Lord of the Radch is an ancillary system literally at war with herself. This physical and mental division between her expansionist, imperialist half and her reformist, "degrowth" half is a macro-level reflection of the divided self. It serves as a parable for extreme political polarization where a single entity (a nation) turns against its own survival. Or, on an individual scale, it resembles a person experiencing conflicting desires. A lot of these themes remind me of [Blindsight by Peter Watts](/books/blindsight-by-peter-watts/), especially "The Gang" which is one physical body controlled by four different persons in sequence.

| Phenomenon                 | Individual (micro)                                                           | Ship system (meso)                                                                                         | Empire (macro)                                                                                       |
| -------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **Division**               | Cognitive dissonance; conflicting desires; being "of two minds" on an issue. | A ship's network being jammed; ancillaries breaking from the core AI's control.                            | Civil war; political polarization; the Lord of the Radch literally split into two opposing factions. |
| **Internal Communication** | Internal monologue; talking to oneself; wrestling with a decision.           | Ancillaries fencing or playing board games with one another; multiple bodies singing in unison.            | State propaganda; inter-agency memos; the ruling class negotiating with itself.                      |
| **Growth & Assimilation**  | Learning; adopting new habits or beliefs; neuroplasticity.                   | Capturing humans, wiping their minds, and converting their bodies into physical extensions of the ship AI. | Annexation; conquering planets, crushing dissent, and installing a feudal Radchaai culture.          |
| **Hierarchy & Control**    | Executive function overriding base impulses                                  | The Ship AI puppet-mastering its ancillaries                                                               | The rigid command-and-control military structure                                                     |

Thanks to BS and KD for their recommendations. Excited to discuss this book in the Campania book club reboot!

---
title: The Score by C. Thi Nguyen
rating: yes
posted: Feb 15, 2026
cover: /assets/book-covers/the-score.jpg
---

C. Thi Nguyen frames the book with a provocative question. Why is it that mechanical rules, constraints, and scoring systems lead to such great pleasure in games, but such misery in real world domains where metrics dominate?

The answer lies in the tendency to favor achievement play over striving play. In life, unlike games, we cannot easily opt out; the "magic circle" vanishes, leaving us exposed to the tyranny of metrics. Nguyen explores this through a survey of domains ranging from cooking and fly-fishing to corporate bureaucracy and board game design.

What follows are my notes on these two different modes of being: the magic circle that makes constraints bearable, the difference between goals and purposes, and the danger of value collapse when metrics induce an artificial clarity.

<!--more-->

# Goal vs purpose — the goal is the thing you do to win but your purpose is much more important

Good games are designed so that the mechanical scoring system and the game's rules lead to players having fun. You can't directly make "have fun" or "be playful" into a goal.

The [[Ms. Havisham Problem illustrates that play must be spontaneous]].

Self-effacing ends formalize this paradox into a philosophical structure. A self-effacing end is a goal that can only be achieved by pursuing something else.

In a well-designed game, the goal is merely a tool that serves the purpose. The goal gives you something to strive toward so the purpose (the rich experience of striving) can emerge. This only works if you are a striving, not an achievement player.


| Activity      | Nominal goal (tool)       | Actual purpose (emergent) |
| ------------- | ------------------------- | ------------------------- |
| Fly fishing   | Catch fish                | Outdoor time and refocus  |
| Meditation    | Count breaths             | Calm the mind             |
| Painting      | Draw a beautiful painting | Get into flow state       |
| Travel        | See sights                | Disrupt habit loops       |
| Comedy        | Get a laugh               | Subversive truth telling  |
| Journaling    | Fill three pages          | Emotional clarity         |

# Striving players favor process, achievement players play to win

- Achievement player: Playing to win. The outcome is the point.
- Striving player: Doesn't actually care about winning. Wants to have a good time. The process is the point.

This is basically the Y-axis of [Bartle's taxonomy of player types](https://en.wikipedia.org/wiki/Bartle_taxonomy_of_player_types). Achievement play breaks the magic circle of games.

# Most art is about outcomes, but games are about the process (autotelic)

Most western art, broadly construed, does not take into account how the art making process feels.

In classical piano, for example, we appreciate the performer's beautiful playing, not her tireless practice that led up to the performance. In sports, it's rarely about the hours spent training, but about the final victory. Art and sculpture too, reifies the final result without much concern for the process.

Games don't have a final result. There is no durable artifact that emerges at the end of the game. All you have is process constrained by rules and goals. Players produce art by the process of playing. This is "process beauty" instead of "object beauty".

# Games are bounded by rules and the magic circle

Humans are superb at adopting external goals and constraints. When we do this with games, it's often great fun, but largely because games are played within the magic circle. It has a few properties:

- Elective: you are not forced to play
- Temporary: the game eventually ends
- Isolated: what happens inside shouldn't bleed out

(Reminds me of [The Sabbath by Heschel](/books/the-sabbath-by-heschel/), which emphasizes Shabbat as a cathedral in time)

Because of this boundedness in space and time, games let us try on different values safely. For example:

- Cooperative game → you genuinely care about collective success
- Quake 3 Arena → you genuinely want to kill everyone around you

Gamification is what happens when someone takes game mechanics and removes the magic circle. Points, badges, leaderboards applied to work, fitness, education have real consequences.

GPA follows you forever. Your Quake Kill/Death ratio doesn't.

With real metrics, the game is your livelihood, your identity, your social standing. You are forced into achievement play.

# Mechanical rules and subjective judgment are both arbitrary in different ways

**Rules** uses an objective proxy for something. **Standards** use subjective discretion. For example:

| Domain | Objective Rules | Subjective Standards |
| --- | --- | --- |
| Adulthood | Older than age 18 | Maturity |
| Hurricane Insurance | Winds > 150 mph (see [[Parametric insurance is a mechanical approach to insurance\|parametric insurance]]) | Significant damage |
| Credit | FICO Score > 700 | Creditworthy |
| Work | 60 hours per week | High productivity |
| Fire capacity | < 50 people | Not overcrowded |
| Intoxication | BAC < 0.08 | Not visibly drunk |

With subjective standards, we incur high transaction costs and human errors of standards. Rules often have to draw a line somewhere. Both can be unjust.

# Written recipes tend to mechanize cooking, while oral recipes give cooks more freedom to experiment

"The dish is a living thing, but the recipe is dead." — C. Thi Nguyen

Recipes are a clash between **living knowledge** (adaptive, embodied, judgment-based) and **dead knowledge** (fixed, written, algorithmic). The dish is dynamic; the written recipe freezes a snapshot.

Exact time/temp instructions assume a standardized world. In reality, ovens, dough hydration, humidity, altitude/pressure, ingredient variance, etc. make “10 min at 350°” brittle.

Vague cues like "pinch", "until ready", and "knock and listen" force cooks to read the system and apply principles producing robustness across conditions and building understanding of how the dish works.

Written recipes are great for discovering new dishes, but it would be nice to preserve oral adaptability inside a written medium. [Julia and Jacques Cooking at Home](https://www.goodreads.com/book/show/132691.Julia_and_Jacques_Cooking_at_Home) appears to be a fun book that embodies this spirit, featuring Julia Child and Jacques Pepin, celebrity chefs, fighting over the correct recipe. By providing two completely different but both delicious examples of scrambled eggs, aspiring cooks can get a better feeling for the **spectrum of possibilities** of a given dish rather than committing a rote recipe to memory.

# What we sacrifice for scale and modernity (four horsemen of bureaucracy)

I didn't especially like C. Thy Nguyen's framing of "Four Horsemen of Bureaucracy". It felt bolted on, as if an editor asked for something more pithy and quotable and didn't quite do the job.

First, they are mutually overlapping, and it felt like the number four was chosen exclusively to match the catchy moniker. Second, the horsemen of the apocalypse all symbolize catastrophe. In contrast, these bureaucratic horsemen present a series of tradeoffs that we have made as our society and institutions scale to their current size.

| No | Tradeoff | What it is | Gain | Lose |
| --- | --- | --- | --- | --- |
| 1 | Mechanical Rules | Clear procedures everyone can follow in the same way | Things work in a context-free way, scales civilization | Loss of nuance, few exceptions or discretion |
| 2 | Replaceable Parts | Everything is interchangeable, from screws to workers | Consistent results, commodified parts | Misapplied to people who are not fungible |
| 3 | Centralized Control | Decisions are made in a centralized way, compressing information into legible forms | Coordinate people into a coherent direction | Less autonomy for the people involved |
| 4 | Scale | Doing the first three items gives you power to coordinate vast numbers of people | Run nations, corporations, and run large projects | Lose the ability to handle small things suitably |

Completely related to [[The Authoritarian High-Modernist Recipe for Failure]] and [Seeing Like a State by James Scott](/books/seeing-like-a-state-by-james-scott/). Unlike Scott though, Nguyen seems comfortable with the tradeoffs we have made ushering in these "horsemen" into our civilizations.

# Metrics are often deeply flawed, like wine ratings and discount rate calculations

**Wine ratings**: To standardize tasting, judges can’t swallow and can’t pair with food, which systematically drops major dimensions of the experience. As a result, the ratings bias toward big fruit-forward wines that may not pair well with food.

**Discount rate** is a value-laden lever; you can dial it and make almost any cost/benefit conclusion sound scientifically correct. The outputs feel falsely objective while actually being subjective and value-dependent.

**National park service** needed to set a price on visiting the park. But pricing things that cannot be priced is futile. Similar story with pricing in the cost of a human life for insurance purposes.

**Overhead ratio** is a flawed metric for charities. Charity Navigator used it exclusively until recent reforms. But this metric is simply the ratio of money spent on the cause divided by the amount of money spent on administrative staff. It says nothing about effectiveness of the cause.

**Weight loss** often becomes a proxy for health. This is a textbook case of a flawed proxy. Scale weight is easy to measure but blind to what actually matters: metabolic markers, strength, cardiovascular fitness, body composition, mental health. Worse, optimizing for the number actively encourages harmful behaviors that move health in the wrong direction.

# Value capture and collapse involves complex values being simplified and replaced by institutional metrics

Suppose you begin with complex, nuanced, hard-to-articulate values.

An organization you join may roughly align with those values. But since it's an organization it needs to find the lowest common denominator that will be acceptable for all parties involved. This is inevitably a simplified, flattened, measurable version of those values.

[[Against design by committee and too many cooks in the kitchen]]

Without reflection, you have a tendency to converge to the institution's simplified version.

"Value capture is mono cropping for the soul"

How to avoid this? There is a gap between your core values and the institutional values. Two scenarios:

- The **Compromiser** has own subtle values but uses simplified values to project in the simplified language of metrics to get anything done. But internally maintain a firewall between their core values and the metrics.
- The **Captured** has no firewall. Their internal values have been collapsed to fully match the institutional metrics.

If the captured are more successful, you end up in a complete social value collapse. Those who are captured will outcompete those who aren't. They then gain more power and amplify the metrics. This is the [[Matthew effect of accumulated advantage - success to the successful]], a runaway feedback loop.

This is a bit like Ketman:

> [Ketman: Living in Disguise to Gain Acceptance](https://www.ezega.com/News/NewsDetails/7988/Ketman-Living-in-Disguise-to-Gain-Acceptance) (*Ezega*) — Deriving from the Arabic word for discretion and concealment, Professional and Aesthetic Ketman encourages one to suppress their deepest beliefs in their professional or creative pursuits so that the individual can be accepted and ultimately thrive. Ketman can also be a source of pride, where "believer raises himself to a permanent state of superiority over the man he deceives".

The compromiser is in an inherently unstable situation and constantly needs to spend effort on doublethink, lest they become captured:

> [‘Ketman’ and Doublethink: What It Costs to Comply With Tyranny](https://aeon.co/ideas/ketman-and-doublethink-what-it-costs-to-comply-with-tyranny) (*Jacob Mikanowski*) — Contra Arendt, who believed that the subjects produced by totalitarianism no longer distinguish between fact and fiction, Miłosz argued that they practiced what he called Ketman, first mastering deception, then practicing it competitively, valuing cunning over all else, and finally losing the ability to "differentiate his true self from the self he simulates". ^172d1d

# Seductive clarity trap - artificial clarity leads to excessive hill climbing and conspiracy theories

Clarity dictates action. When the landscape is visible, decision-making is trivial: you climb. When the landscape is hazy, you are forced to pause and explore.

Because a metric (e.g., "daily active users," "lines of code," "GDP") creates immediate visibility, it triggers the "Climbing" instinct. Metrics act as artificial floodlights in the fog. They make a specific hill "legible."

A conspiracy theory provides a clean, singular narrative—a "metric" for reality. It makes the world legible. Believers are seduced by this clarity. They stop exploring the complexity of reality and begin "climbing" the narrative (finding evidence to support the theory), mistaking the clarity of the story for the truth of the world.

**Corollary: The Critical Thinker's Curse** If you are a sufficiently critical thinker, you rarely experience "Seductive clarity."

- You constantly suspect the fog is hiding a higher peak.
- You recognize that the visible hill is likely just the easiest one to measure, not the most important one to climb.
- Your aversion to "hill climbing" isn't laziness; it is a refusal to accept false legibility. You are stuck in perpetual "Hill Finding" because you see the metrics for what they are: reductions, not reality.

---

Here are some of Nguyen's pointers to games to check out and play. These are sprinkled throughout the book as examples of process beauty:

- **Sign** is a live-action role-playing game about inventing a shared language under constraints, inspired by the emergence of Nicaraguan Sign Language.
- **Spyfall** is a hidden-role social deduction game: everyone shares a location except the spy, who must infer it via Q&A and bluffing.
- **Lady Blackbird** is an indie RPG that incentivizes narrative over experience point maximization. Each character has personal motives called keys that earn points when played. Energy refresh mechanics reward rest and deep character conversation including backstory reveals. (That structure seems well-suited to an LLM-as-GM model that can track Keys and allocate rewards, and also doubles as a useful framework for writers to keep characters aligned with their motivations.)

Overall an excellent book with deep ideas on the boundary of self-help and philosophy. Highly recommended.

---
title: In Patagonia by Bruce Chatwin
rating: yes
posted: Jan 22, 2026
cover: /assets/book-covers/in-patagonia.jpg
---

Oral history in written form.

**Style**: Laconic, vivid prose. Chatwin learned to compress by cataloguing objects at Sotheby's for years. The book is 97 short vignettes he called Cubist: small pictures tilting toward each other to form a portrait of place. Reminds me of [Red Plenty](/books/red-plenty-by-francis-spufford/) in structure, Hemingway in terseness.

**Theme**: Restless wandering. Chatwin asks whether we have "journeys mapped out in our central nervous systems" — the only explanation for our insane restlessness. He identifies with blighted wanderers: Cain, the Wandering Jew, Coleridge ("a stranger at his own birthplace, unable to sink roots anywhere"). I should read The Rime of the Ancient Mariner sometime.

**Verdict**: I came looking for a preview of Patagonian nature and got "quick snapshots of ordinary people" instead. Still worth it for the prose.

---
title: Children of Time by Adrian Tchaikovsky
rating: yes
posted: Jan 11, 2026
cover: /assets/book-covers/children-of-time.jpg
---

A compelling first contact story with many twists. Spiders, Ants, Monkeys, AI, Spaceships, Cryogenics, oh my! Tchaikovsky really crams a lot into this work. Definitely worth a read in and of itself, but also a good example of exploring ideas through fiction (see [[Power of Fiction]]). As usual, some of my highlights follow.

### Dipping in and out of time
One key device in Children of Time are the cryogenic pods which have been perfected. Usually this is a one-and-done affair to take into account the long times involved in traveling interstellar distances. Fall asleep, travel for hundreds of years, wake up refreshed at your destination. Here, sleep pods enable the human protagonists to dip in and out of the timeline. Thus, the human story narrated by Mason the classicist features key crew like engineer Lain and commander Nguyen interacting with the Arcship Gilgamesh over generations.

Tchaikovsky's Cryogenics mechanic makes deep time feel personal. I found this to be a refreshingly different angle on the same sleep pods, and it made me wonder what the implications of just this technology might be on our world today. Frederik Pohl said a good SF story should predict not the automobile but the traffic jam. Tchaikovsky's cryogenics deliver: the interesting part isn't the sleep pods themselves, but what happens when a few crew members persist across generations while civilizations rise and fall around them. Imagine having an ancient Egyptian, a Roman, and a Babylonian still on deck.

The spiders don't have the same masterful control of cryogenic sleep, but they have some other tricks up their many sleeves. Instead of dipping in and out of time as individuals, they pass on knowledge to their offspring through a genetic system called "understandings". This is one of the superpowers granted by the Nanovirus that enables animals on Kern's world to speed-run evolution. Tchaikovsky emphasizes this by focusing not on named individuals but on named personas. Thus, Portia, Bianca, and Fabian are effectively reincarnated many times over the timeline, and the reader gets little vignettes of spider social dynamics as they vary with the complexity of spider technology.

**Longevity vs. Knowledge Transfer:** Rather than focusing on longevity, what if we greatly improved intergenerational knowledge transfer? [[In favor of rolloverability versus longevity]].

### The space spiders are cool
Tchaikovsky uses spider biology as a defamiliarization engine. Grounding alien social dynamics in real arachnid behavior, he makes human contingencies visible. It made me curious enough to want to learn more about spiders.

**Speed running evolutionary intelligence**. Thanks to the Nanovirus, spiders became sentient and proceeded to speed run down an evolutionary path similar to humanity. Like humans, they had their own invention of projectiles, which were extremely effective. They had their own David and Goliath moment, where a clever little Portia spider emerged as the victor. They had their own bubonic plague and an unenlightened Middle Ages. This is a fun mechanic which gives Tchaikovsky an excuse to sneakily explain parts of human evolutionary history he was most interested in.

**Spider Sex, Slavery, and Suffrage**. In addition to technological progress, spider sexual relations are a window into their cultural evolution. After spider copulation, the female often consumes the male, and this instinct is deeply ingrained in spiders from birth. The male variety of spider is physically inferior, and subservient in every way. Matriarchal spider society mirrors an amped patriarchal human history, with males as "useless engines of reproduction". This is another clever technique to explore the contingency of male dominance over females.

Fabian the male revolutionary acts as primary emancipator for his sex. He trades his genius discoveries for more equality with the females. This narrative is an interesting blend of our own abolition and suffrage movements. It's a bit heavy-handed, but useful to illustrate arbitrariness by swapping genders onto different species, and well crafted with solidly researched facts about spiders.

**Spider communication** relies on vibrations sent across spiderwebs. This is functionally analogous to human speech, just in a different medium. I kept waiting for Tchaikovsky to lean on some interesting implications of this. For example, a spider could have cut strands from the web to control information flow to some spiders to prevent eavesdropping, but this wasn't something that he explored.

**[Spider anatomy](https://en.wikipedia.org/wiki/Spider_anatomy)**. Tchaikovsky's spiders needed to solve the oxygen diffusion problem to scale up from 5-10mm—the kind of detail that signals he's done his homework. Fascinatingly, many simple animals lack diaphragms; they passively exchange air rather than actively pushing it.

### The ending cannot hold: scenario planning
As the final battle came closer, I enumerated some scenarios for what might happen. Incidentally, this is a fun reader exercise, especially since you likely end up with clear resolution by the end of the book and can easily see how you did. A few possibilities in the conflict to come:

1. Humans defeat spiders, colonize planet
2. Spiders win, carry on intelligence
3. Peaceful coexistence
4. Human-spider symbiosis

I predicted coexistence, armed with the knowledge this book is part of a series. A universe without space humans and space spiders would not be that interesting. But how would that happen? I imagined two possibilities:

- Spiders keep frozen human fetuses alive, teach them spider ways
- Spiders figure out how to pass understandings to humans

In the actual ending, spiders contaminate humans with a limited version of the Nanovirus, containing an understanding that spiders are their proverbial children. This virus also removed the natural disgust humans have of spiders more generally.

I'd have preferred my first outcome, just because it felt more logically coherent. I thought the Nanovirus was all about passing down understandings from one generation to the next, but here the wise and omnipotent spiders have surprisingly created a completely different virus, transmitted through inhalation. Both the technology and method of transmission felt bolted on, having hardly been alluded to earlier in the book.
