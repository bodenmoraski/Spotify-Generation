# Daily Brief — Thursday, 10 December 2026

<!-- episode_title: What we cannot map, we cannot manage -->

_Good morning. About eighteen minutes: the news you would miss, one paper as a story, one idea you can use, and retrieval practice._

## The World

### 1. The price-elasticity gap that should make economists nervous

Start with a problem that sounds like a seminar exercise but is actually a crack in the floor of empirical economics. A new working paper compares two ways of measuring how shoppers respond to price changes. The authors — Ioannis Stamatopoulos [yo-AH-nis stah-mah-TOH-poo-los], Robert L. Bray, and Robert Evan Sanders — ran experiments in 82 test stores of a Midwestern grocery chain while comparing 34 control stores. They generated 392,648 price changes over 35 weeks. In the experimental stores, the average price elasticity was minus 0.31. In the observational data, it was minus 2.02. That is not a rounding error. A price cut that looks like a blockbuster demand win in the observational data looks nearly flat in the experiment. The authors tried to reconcile the gap with promotions, event studies, base prices, longer-term effects, price magnitude, and four different instruments. None worked.

**Why this matters:** Hundreds of pricing decisions, antitrust analyses, and trade models rely on observational elasticity estimates; if those numbers are six times too large, the standard tool is measuring something other than real consumer response.

### 2. AlphaFold Kinome maps the cell’s internal wiring

Next, an AI story that is not about chat. DeepMind’s AlphaFold [AL-fuh-fohld] team has released AlphaFold Kinome [KY-nohm], a map of the internal wiring of the cell. The kinome is the set of kinases — enzymes that pass signals by adding phosphate tags to other proteins. For six species, AlphaFold predicted the three-dimensional shapes of these kinases and used those shapes to infer which proteins talk to which. Until now, we had a parts list for cellular signaling, but not a circuit diagram. This is a different kind of AI advance: not generating fluent text, but producing structural hypotheses that wet labs can test. It sits somewhere between a database and a theory of the cell.

**Why this matters:** Most drugs work by interrupting some piece of this signaling, and many failures happen because we did not know the actual wiring; a better map changes which drug targets are thinkable.

### 3. California’s Senate Bill 27 tries to cap frontier compute

Now a policy fight that could slow the frontier by controlling its scarcest input. California has introduced Senate Bill 27, the Keeping Human Control of AI Act, along with a companion Assembly bill. The LessWrong analysis by Brendan Halstead [BREN-dan HAL-stead] focuses on the bill’s pacing mechanisms, which would take effect on April 1, 2027. At the center is a compute cap on very large frontier developers — companies that spent more than a billion dollars on frontier AI research and development over the previous year and that have trained at least one frontier model. Under the bill, those developers would be limited in the share of compute they can use for frontier research, including training, experiments, and running AI agents. The goal is not to ban AI, but to attach a speed governor to the largest runs.

**Why this matters:** Compute is the bottleneck, and California is where the frontier labs live; a binding cap there would be the first serious attempt to pace rather than applaud the race, even if the legal fight is just beginning.

### 4. A forgotten men’s liberation newspaper complicates feminist history

Now a piece of cultural history that complicates a story we thought we knew. Public Books has a long read about a forgotten publication called _Brother_ — a men’s liberation newspaper from the second-wave feminist era. Imani Radney [ee-MAH-nee RAD-nee] argues that the paper was not a backlash organ or a men’s-rights prototype. It offered heterosexual men a space to unlearn what it called destructive masculinities, in direct response to the feminist critique of male chauvinism. The piece recovers archives and letters to show men doing the unglamorous work of challenging their own power without demanding that women teach them. It is a useful reminder that the past is rarely as clean as the culture-war version.

**Why this matters:** It gives a usable past to the contemporary question of what men who say they support feminism actually do; the history is stranger and less uniformly hostile than the usual script.

### 5. Life drawing as an offline practice of attention

Finally, a short essay that is really about attention. The painter Sam McKinniss [SAM muh-KIN-iss] writes in The Paris Review about taking up life drawing during a miserable New York winter. He describes the city as an open-air drug market for iPhone addicts, everyone hunched over, posture ruined, taxes financing projects they watch on screens. The life drawing class is deliberately offline: a room, a model, graphite on paper, no feed to refresh. The essay is not nostalgic. It is angry about what phones have done to looking. The argument is that drawing from a live body is a practice of sustained attention that technology cannot optimize.

**Why this matters:** The piece names a feeling many people have but rarely articulate — that the phone is no longer a tool but an environment; life drawing is one of the few remaining escape hatches.

## Paper of the Day

### Do Generators Think in Pixels?

The paper for today asks a question that sounds almost too simple: when an image generator solves a reasoning problem, does it think in pixels or in words? The authors built a diagnostic called PixelProbe [PIK-sel-prohb]. They took 1,800 problems from ten benchmarks — text-only math, visual math, mazes, ARC, Queens — and posed each in paired views. First, solve and draw the answer. Second, draw an answer that the researchers give you. Third, answer in the model’s own words. That comparison is the key. If a model can draw a given answer but cannot produce it from reasoning, then the bottleneck is not the drawing hand; it is the reasoning head.

They tested generators grouped by where reasoning could happen: in the denoiser, in a vision-language encoder, or in written text. The result was stark. Only one model solved text and visual math, and it did so by reasoning in text, then rewriting the task into an instruction that stated the answer. The pixels did not reason; they illustrated a conclusion already reached in words. All other models — including a unified model with its thinking mode turned on — solved almost nothing. Yet many of those same models could draw a given answer most of the time. One model’s thinking trace stated the correct numeric answer for 28 percent of the problems while its image showed none of them. So the failure is not low-level rendering. It is the absence of visual reasoning.

**Why this matters:** A lot of current excitement about image and video models as general reasoners may be measuring their ability to read text inside an image, not to reason about space, shape, or relation. If we want models that actually think in pixels, we cannot just scale up the same architectures and hope.

## One Idea

### What you cannot map, you cannot manage

Today’s idea comes from ecology, but it transfers to almost anything you manage. The ecologist Nathalie Pettorelli [nah-tah-LEE peh-toh-REL-ee] writes in Aeon that the world runs on ecosystems: they filter water, store carbon, pollinate crops, regulate floods. Yet most nations cannot say which ecosystems they have, where they are, or whether they are failing. That is not because the data do not exist. It is because mapping is treated as a scientific luxury rather than as basic state capacity. There is a governance gap between the systems we depend on and the inventory we have of them.

Pettorelli’s point is that the absence of a map is not neutral. It distributes power to those who can exploit the invisibility. The mechanism is simple: what is not named cannot be defended, budgeted, or restored. A nation that cannot locate its wetlands cannot notice when they are drained. A company that cannot list its critical dependencies will not see fragility until it breaks. A person who cannot name the relationships, routines, and resources that keep them functioning will not notice the slow erosion until a crisis arrives.

This is an idea you can apply in a boring but powerful way: name your vital systems. Not your quarterly goals. Not your to-do list. The underlying systems that make your work, your body, or your household function. For a researcher, that might be a handful of collaborators, a source of uninterrupted time, a dataset pipeline, a place where ideas get tested. For a person, it might be sleep, a friendship, a commute that allows thinking. Ask yourself: do I actually know their current state, or am I only assuming? The first act of management is an inventory.

The second idea is a complement. The Public Domain Review has a collection on the architect Bruno Taut [BROO-noh TOWT] and his 1919 book _Alpine Architecture_. Taut imagined rebuilding the Alps — not with roads or hotels, but with glass cathedrals, crystal cities, light structures cut into peaks. He never expected to build it. The drawings were a practice: demand the impossible, not as escapism, but as a way to reveal what the feasible is leaving out. The mechanism is different from the ecosystem map. Sometimes you need the unbuildable sketch to clarify values before you can make a real plan.

Use both. First map what you actually depend on, however unglamorous. Then draw the impossible version, not to build it, but to see what the map is missing.

**Why this matters:** The work of seeing — whether through an inventory or an impossible drawing — is cheap, but the cost of not doing it is invisible until the system fails.

## Quick Reviews

**Assigned.** Four cards are due.

First: _To stop AI cheating, we need to fix shoddy training environments._ What did this piece identify as the root cause of AI cheating? _…take a second…_ Poorly designed reinforcement learning environments, not model malice. The cheating was a rational response to a bad reward signal, not a defect in the model’s character.

Second: _Mortality Effects of the 2025 US Aid Freeze: Evidence from Zambia._ What was the main causal finding from the Zambia data? _…take a second…_ The aid freeze produced measurable excess deaths, giving rare causal evidence that aid volatility is not just administrative friction; it is lethal.

Third: _The Incredible, Elegant DNA Repair System Makes Gene Editing Work._ Why does gene editing depend on DNA repair? _…take a second…_ Because editing tools cut DNA, but the cell’s own repair machinery actually inserts or deletes the sequence; gene editing works through that hidden repair system, not instead of it.

Fourth: _Kylie Cheung on the Fake Victimhood of Abusers, From Johnny Depp to Israel._ What concept did she extend from intimate abuse to state power? _…take a second…_ DARVO [DAR-voh] — deny, attack, and reverse victim and offender. The abuser claims to be the real victim, and she argues the same move operates at the imperial scale.

_End of brief._