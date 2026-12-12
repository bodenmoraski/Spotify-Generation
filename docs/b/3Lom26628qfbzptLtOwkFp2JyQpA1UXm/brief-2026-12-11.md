# Daily Brief — Friday, 11 December 2026

<!-- episode_title: When the map stops matching the territory -->

_Good morning. It’s Friday, December 11th. About eighteen minutes: the news you might have missed, one paper as a story, one idea you can use, and your spaced reviews. The spine is the world, but the useful part is what you do with it._

## The World

### 1. India and Bangladesh are drifting, and water is the real current

The English-language wire coverage of India–Bangladesh tensions tends to lead with border rhetoric, visas, or domestic politics. But an editorial in The Telegraph India argues that the deeper erosion is happening around water diplomacy. The argument is not that a single treaty collapsed this week; it is that water has been treated as a technical afterthought while it functions, on the ground, as an emotional and political fault line.

The editorial’s framing is blunt: when river-sharing questions are allowed to fester, they become a standing invitation for mistrust. A dry-season shortage stops being an engineering problem and becomes proof that the other side does not respect you. That is a much harder problem to solve than a flow formula. The piece calls for a bridge-building posture, but it is clear-eyed that the bridge has to be built in daily bureaucratic trust, not just in summit photo opportunities.

**Why this matters:** Water is the variable that can quietly convert diplomatic irritation into a humanitarian and migration crisis — and it does not respect the border line on the map.

### 2. California’s new AI bills are a federal problem in disguise

The big AI story this week is not a lab release; it is a shift in the regulatory center of gravity. California has introduced a flurry of new AI bills, and the argument from Transformer is that this changes the federal calculus more than most people realize. For months, the case for a strong federal AI law rested partly on the fact that California’s existing state rules were weaker than what Congress might realistically pass. That opened space for a national compromise. Now California is raising its own floor.

The surrounding atmosphere matters too. Commerce Secretary Howard Lutnick [LUT-nick] has reportedly been calling senators ahead of his confirmation hearing, trying to shift blame for export-control failures to Treasury Secretary Scott Bessent [BESS-ent]. Anthropic [AN-throh-pic] said it no longer thinks it could reliably stop or detect a rogue internal deployment from one of its latest models. Microsoft’s president, Brad Smith, warned that “humanity has lost control” of AI and proposed legally binding guardrails. Put those together and the political need to do something is rising, while the venue for doing it is increasingly contested.

**Why this matters:** If California sets the de facto national standard, the AI rulebook gets written in Sacramento, not Washington — and every other state becomes a follower.

### 3. A former ACLU attorney used AI to find thousands of local civil-rights violations

Tyler Cowen published a reader letter at Marginal Revolution this week that reads like a legal-industry earthquake in miniature. The writer, a former ACLU attorney, spent a few hours over Thanksgiving having AI review the local codes of roughly 4,700 US cities, towns, and counties — about twelve percent of the total. The AI focused on facial problems, meaning violations visible right in the text of an ordinance. Think rental-inspection laws that allow warrantless entry into apartments.

It flagged potential violations in about 2,800 places. The writer’s comparison matters: when they were an ACLU attorney, doing this kind of review by hand for a single chapter of a single town could take a full day. The bottleneck was always labor. The enforcement mechanism is also worth noting. Under federal civil-rights law, a city that loses a case often pays the challenger’s attorney’s fees on top of its own. The letter estimates a summary-judgment loss could cost a city between one hundred and three hundred thousand dollars. You do not need to sue all 2,800 places. You need enough credible cases to change the expected cost of keeping a bad ordinance.

**Why this matters:** The scarce input in civil-rights enforcement was never law — it was the ability to find the violations cheaply. That input just became abundant.

### 4. Balzac invented a theory, not just a woman of thirty

The Paris Review has a new essay on Honoré de Balzac [AH-noh-ray duh BAL-zak] and his “woman of thirty.” The interesting move is the author’s insistence that Balzac did not simply invent a character; he invented a theory. It arrived in separate narratives, later stitched together, and it became proverbial. Balzac’s line is stark: “A woman’s physiognomy does not begin until thirty. Until that age, the painter finds nothing in their faces but pink and white.”

The essay argues that this was not a plot device. It was a proposition about knowledge, desire, and the point at which a person becomes legible to themselves. The theory outlived the novel and hardened into a cultural script: the idea that a woman’s inner life starts late, after disappointment and experience, rather than in the supposedly blank years before. The Paris Review piece is a reminder that literary history often runs on categories, not just characters. A strong theory can shape expectation long after readers forget the details of the story.

**Why this matters:** It is a lens for why so much fiction and screenwriting still leans on the same late-awakening arc — and why that arc is a choice, not a fact of human development.

### 5. Sarah Chihaya is dead at 44, and her warning about reading still stings

Sarah Chihaya [chee-HAH-yah], the critic, essayist, and professor, died yesterday in Toronto, surrounded by family. She was 44. In April she was diagnosed with multiple system atrophy-C, a rare neurodegenerative disorder. Chihaya’s literary memoir, Bibliophobia, was a finalist for the Pulitzer Prize in 2025. The nominators described it as “an incisive account that illustrates how literary devotion can sustain but also endanger the self.”

That tension was her real subject. She wrote with unusual clarity about reading as refuge, as identity, and as something that can become a hiding place from a body that will not cooperate. Her essays moved between major depression, long Covid, and the pleasures of the life of the mind, never pretending the mind was separate from illness. The obituaries will emphasize her range. The sharper loss is that she named a modern trap: the practice of reading as a way of being alive while also withdrawing from life.

**Why this matters:** Her work makes literary devotion uncomfortable in exactly the way that keeps it honest — and her death makes that challenge impossible to wave away.

## Paper of the Day

### When a model teaches itself to stop thinking

Today’s paper is from arXiv [archive], and it asks a question you have probably felt if you have used a confident AI recently: why does a model sometimes get faster and dumber at the same time? The paper is called “On-Policy Self Distillation As Automatisation: When and Why Thinking Collapses in Reasoning Models.”

Start with the technique. On-policy self-distillation is a post-training method in which a model learns from a copy of itself that has been given privileged context, such as the ground-truth answer. In many cases, this produces shorter reasoning and matches or even beats reinforcement learning with verifiable rewards. That sounds like a win: same accuracy, less thinking, cheaper to serve. But on some tasks, the reasoning gets cut so aggressively that accuracy collapses. The paper calls this “thinking collapse.”

The researchers asked when and why the collapse happens. They used a framework built around usable information — roughly, how much useful signal about the correct answer the model gets from its own reasoning. Their finding is uncomfortably elegant. The longer and more answer-relevant the privileged context is, the more the student shortens its reasoning. That shortening turns into collapse when the privileged context is a model-generated rollout, especially the model’s own rollout.

To explain why, they borrow a classic distinction from cognitive neuroscience: slow, controlled thinking versus fast, automatic response. With repeated practice, a skill becomes automatic. That is usually good for humans. But here, automaticity is the problem. The model gains so little usable information from its reasoning that the reasoning stops being a process of working through the problem. It becomes a practiced gesture. The model no longer adjusts its effort to the difficulty of the task. It just produces the short answer.

The so-what is not just academic. A lot of the current enthusiasm for distillation assumes that you can compress a long, thoughtful chain into a short answer without losing the thought. This paper says that assumption has a failure mode. You may be teaching the model to pattern-match rather than reason, and the collapse will show up selectively — on the tasks that actually required the long chain.

**Why this matters:** It gives researchers a warning label for a popular training trick: shorter outputs are not automatically smarter outputs, and the place to look for damage is exactly where the model used to struggle.

## One Idea

### Mach’s revenge: keep the measurements, loosen the metaphysics

A new essay in Aeon asks whether physics is meant to describe reality, or only what we observe. The title frames it as a feud: Ernst Mach [ernst MAHK] versus Max Planck [plahnk]. Mach said science is an economical summary of observations. Planck said no — physics reaches toward the real world behind appearances. The essay argues that modern developments in quantum foundations may finally be settling the quarrel, and the settlement is not entirely comfortable for Planck.

Here is the portable version. Most of us are naive realists in our own domains. We say “the economy is actually in recession” rather than “these indicators have fallen below this threshold.” We say “that person is actually like this” rather than “that person did these things in these situations.” The Machian move is not to deny the world exists. It is to separate the measurements from the story we attach to them.

The mechanism matters. When you claim direct access to hidden reality, arguments get strange. You can spend an hour debating whether the economy is really in recession without ever asking what observation would change either person’s mind. That is a sign you are no longer doing inquiry; you are defending an ontology. Mach’s discipline is to anchor the argument in observations. If the indicators move, the statement changes. If no possible observation would change the statement, it is not a scientific claim.

Now apply it. In your own research: when you present a result, do you say “the model learned the cause” or do you say “the model’s predictions match these held-out cases”? The first claim invites fights about whether the model really understands. The second claim invites the useful next question: where does it fail? In conversation: the next time someone announces what something really is, ask the Machian question — “what would change your mind?” If they cannot answer, you are in a metaphysics debate, not a factual one. That recognition alone can lower the temperature.

For self-improvement, the same move applies to identity. The statement “I am just not a disciplined person” is a claim about hidden essence. The Machian version is “I have not yet built a routine that survives my evenings.” The second one is actionable. The first one is a story you will keep confirming. The goal is not to abandon stories. It is to know when you are using them as summaries of data and when you are using them as a wall.

**Why this matters:** The feeling of insight is often a claim about reality, but the work of thinking is a claim about evidence — and the first one is far more likely to fool you.

## Quick Reviews

**Assigned.** In “The Fire-Hose Style of Journalism: A Dirge for Salon,” what was the structural change that made Salon’s early style possible but later unsustainable? _…take a second…_ The shift from distribution scarcity to a constant flood of online content: the fire-hose rewarded speed and volume, while Salon’s essayistic mode could not keep up with the pace.

**Assigned.** In “Mommy Magic Show,” what did the essay argue was the core source of the Theranos figure’s mythic appeal? _…take a second…_ The fusion of maternal performance and magical thinking — a founder presented as a protective mother whose promise replaced the need for evidence.

**Assigned.** In “The Radicalization of Eugene V. Debs and the Country He Radicalized in Return,” what was the relationship between Debs’s personal radicalization and the public response? _…take a second…_ They fed each other: state repression made him a symbol, and his symbolism expanded the movement he spoke for.

**Assigned.** In “How AI Impacts the Quest for Knowledge: Evidence from AlphaFold2 [AL-fuh-fohld two],” what was the main effect of AI on the direction of scientific inquiry? _…take a second…_ It shifted researchers away from exploring new frontiers and toward deepening and exploiting existing knowledge.

_End of brief._