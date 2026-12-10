# Daily Brief — Wednesday, 9 December 2026

<!-- episode_title: When the map stops matching the territory -->

_Good morning. Wednesday, December ninth. Eighteen minutes: the news you would miss, one paper as a story, one idea you can use, and reviews._

## The World

Five threads today, starting with the one that will get the least useful wire coverage, then a surveillance fight hiding in a funding bill, a strange new way to read the entire legal code, Anne Carson on the grammar of selfhood, and a legal argument about warnings and civilian buildings.

### 1. California’s AB 1 and SB 27: a serious attempt to pace the frontier

There are two new California bills about AI, and the differences between them are the story. Zvi [zuh-VEE], the writer who does close readings of AI legislation, says one is a clear step forward and the other is a much more aggressive attempt to limit how fast the frontier can move.

The first is Assembly Bill 1, called the ASSURE Act, introduced by Assemblymember Rebecca Bauer-Kahan [BOW-er kuh-HAHN]. It focuses on making developers know and document what their frontier models can actually do before deployment. Read it as a safety and accountability bill: not a moratorium, not an outright ban, but a requirement that the people building the most capable systems test them, report them, and take responsibility for predictable harms. Zvi’s argument is that this is what Senate Bill 53 should have been the first time around, and he expects it to pass in something close to its current form.

The second bill, Senate Bill 27, is called the Keeping Human Control of AI Act. It is much more aggressive. It would put proportional compute limits on AI research and development, require minimum spending on safety and security, create a delay before new models can be used to accelerate AI research, and potentially impose speed limits or absolute limits on capability advancement. In other words, the government would decide where the frontier pauses.

**Why this matters:** California often sets the de facto national standard for technology, and these two bills represent two different theories of AI regulation: transparency and liability versus explicit pacing of the frontier. The fight between them will shape what the next generation of models is allowed to do.

### 2. A surveillance reauthorization slipping into a lame-duck funding bill

Congress may be on the verge of expanding AI-powered surveillance without most people noticing. The issue is Section 702 of the Foreign Intelligence Surveillance Act, or FISA [FEE-sah]. Section 702 allows collection of foreign intelligence from communications that pass through U.S. infrastructure. The worry, as reported by James Ball at Transformer, is that a reauthorization could be tucked into one of the giant must-pass bills moving through the lame-duck session: the continuing resolution to keep the government funded, or the National Defense Authorization Act.

Privacy advocates argue the reauthorization would not just extend current rules, but would make it much harder to add safeguards against bulk data collection from commercial brokers. The key change is AI. With modern machine-learning systems, analysts can search, classify, and mine huge intercepted datasets in ways that were not practical even a few years ago. Elizabeth Goitein [el-ee-ZAY-beth GOY-teen] of the Brennan Center puts it bluntly: the potential is for AI to blow up the existing, already minimal limits on using this authority to spy on Americans.

**Why this matters:** This is not about a new AI model; it is about AI applied to the government’s existing data pipes. The policy decision is being made in a funding bill, at the end of a Congress, with very little public argument.

### 3. Three hundred thousand sections of law, checked like computer code

A new working paper takes the entire body of U.S. federal law and formalizes it in Lean [leen], a language used for mathematical proofs. The researchers encoded 302,443 sections of the Constitution, the U.S. Code, and the Code of Federal Regulations. They mapped 1.2 million cross-references and 2.2 million rules, then asked the computer to find logical errors.

It found them. And importantly, each error was traced back to the law that introduced it. The authors also showed how a bill could be “linted” before Congress votes on it, catching contradictions before they become law. The idea is so simple it sounds obvious, but it is a genuinely different way to see the legal system: not as a library of documents, but as a single machine whose parts can be checked for consistency.

**Why this matters:** Legal interpretation usually assumes the law is a coherent whole. This work suggests that even at the most basic logical level, it often is not. That reframes a lot of what judges, agencies, and ordinary people do every day.

### 4. Anne Carson on Homer’s possessive pronoun, the one that means “beloved”

Anne Carson [KAR-sən] accepted the Nobel Prize for Literature this year, and her lecture is now available. It is called “Kinds of Who.” Her subject is how a person gets flattened into a category, becoming, in her phrase, “not who, but whoever.”

The most striking passage starts with a small observation about Homer’s language. In the Iliad, the word for “my own,” the possessive pronoun, is the same as the word for “beloved.” Carson says each of us is secretly in love with our own life, the little cubicle that goes with us everywhere. Homer’s grammar makes that attachment visible. She uses that insight to talk about how modern categories can turn a living person into an instance of a type: a refugee, a patient, a demographic, a Nobel laureate.

**Why this matters:** At a moment when identity categories dominate public language, Carson is making a deeper argument: grammar itself can either preserve the difference between a person and a label, or quietly erase it.

### 5. Can a warning make a civilian building a legitimate target?

A legal and moral argument is circulating after a strike on a tower in the Kingdom, and it deserves more than a headline. The question is whether issuing a warning before attacking a civilian building can convert that building into a military objective.

In international humanitarian law, the rule is that attacks must be directed at military objectives, and any expected civilian harm must not be excessive relative to the concrete military advantage. A warning can satisfy an obligation to protect civilians, and it can reduce expected harm. But it does not change the status of the building itself. If the building still contains civilians, or if the expected harm remains excessive, the warning does not launder the attack.

The counterargument, circulating in some diplomatic and legal circles, is that after a warning, people who remain are making a choice, and the attacker has done what the law requires. But that argument is fragile. It turns a civilian object into a target through a speech act, and it treats evacuation warnings as a kind of legal alchemy.

**Why this matters:** If warnings are accepted as sufficient to justify striking civilian infrastructure, the civilian protection at the core of the laws of war will become almost meaningless. The norm would shift from “do not target civilians” to “warn them before you do.”

## Paper of the Day

### The mismeasure of toxicity

Today’s paper is on arXiv [archive], and it asks a question that should make a lot of people in AI safety nervous: when the instrument you use to measure toxicity disappears, can anyone still check your result?

The context is simple. Thousands of researchers evaluate language models by attaching an automated toxicity score to model outputs. They often write the number as if it were a property of the text itself: this response scored 0.18, that one scored 0.42. But the number is actually generated by a particular tool, at a particular version, with a particular configuration. And the most common tool, Perspective API, is shutting down at the end of 2026.

So the authors ask: under what conditions can published results still be validated after the instrument disappears? Their answer is grim.

They ran three studies. First, a census of 8,215 papers using 21,729 instrument runs. Only 11.3 percent of those uses were identifiable, meaning the paper named the exact version, checkpoint, or query date. Only 6.8 percent also reported the configuration needed to reproduce the score. If you excluded in-house models, only 24 percent were identifiable even at the loosest standard.

Second, they rescored 52 datasets that had archived scores. Proprietary instruments drifted without any version marker. Perspective’s German-language scores, for example, fell by 0.32 since 2024. That is a huge move, and no one could say whether the instrument changed, the benchmark changed, or the underlying behavior changed.

Third, they found that different toxicity instruments hardly separate the constructs they claim to measure. Two tools that both claim to score “toxicity” were not measuring the same thing.

The story here is not simply that some researchers were sloppy. It is that a whole literature may be built on moving ground. A score is not a fact about a text. It is a measurement produced by an instrument. When the instrument drifts, the past numbers lose their meaning.

**Why this matters:** If safety evaluations are going to justify deployment decisions, regulatory thresholds, or public confidence, they need to be reproducible. Right now, most published toxicity scores cannot be identified, reproduced, or validated. That is not a small methodological footnote; it is a crack in the foundation.

## One Idea

### The Macron trap: motion is not adaptation

There is a provocative essay in Works in Progress titled “The Tragedy of Emmanuel Macron.” The thesis is that Macron [mack-RON] entered office as the man who would finally end France’s stagnation, and instead he ensured it. But the useful part is not the political biography. It is the mechanism.

The argument goes like this. France’s stagnation was real: slow growth, rigid labor markets, a sense that no one could reform anything. Macron diagnosed the problem as a failure of political will. His solution was to centralize authority, bypass intermediary institutions, and move fast. Unions, parliament, local governments, professional associations—these were treated as obstacles to be overridden rather than partners to be negotiated with.

The result was not durable reform. It was a series of high-visibility fights in which the reformer’s personal authority was substituted for the system’s capacity to absorb change. Every reform became a referendum on him. Because the institutions that could have carried the change were weakened, the change did not stick. It produced motion: speeches, decrees, emergencies, headlines. But not adaptation.

This is a general trap. A lab director who centralizes every decision may generate a burst of output while destroying the group’s ability to learn. A researcher who rewrites everything alone may finish a draft quickly but leave no one else able to maintain the project. A manager who announces a new workflow without building local buy-in gets compliance for a week and quiet sabotage for a year.

The central insight is that a system’s ability to change is produced by its intermediate institutions, not despite them. Those slower, messier, less glamorous bodies are not just friction. They are the transmission mechanism. When you hollow them out, you get a very different thing: the appearance of motion without the reality of adaptation.

**Why this matters:** If you are trying to change something—a team, a field, a policy—ask whether you are building new decision capacity or just replacing the map. The former sticks. The latter becomes another Macron trap.

### The Yang-Mills [YAHNG MILLZ] lesson: machine proposes, human verifies

A second idea arrives from a very different place. Quanta reported this week that machine-learning tools have partially solved a piece of the Yang-Mills Millennium Problem, one of the hardest open questions in mathematical physics. The details are technical, but the conceptual lesson is portable.

The AI did not produce a proof. It proposed candidate mathematical structures—possible forms for a gap in the mass spectrum—and physicists then pruned and verified them. The machine was not the judge. It was a generator. Human experts supplied the critical judgment.

That division of labor is a useful mental model for using generative tools well. Let the model produce many candidate framings, links, hypotheses, or drafts. Then use your expertise to verify, reject, and refine. The machine is most dangerous when you treat its output as a conclusion. It is most useful when you treat it as a search partner.

**Why this matters:** The people who will benefit most from AI are not those who trust it most, but those who know exactly which part of the loop requires human judgment.

## Quick Reviews

Four cards are due.

**Assigned.** On the idea of a 2028 AI election: what was the core mechanism that would make it an AI election, rather than just another election with AI tools? _…take a second…_ The cost of producing convincing synthetic media collapses, campaigns personalize persuasion at scale, and the shared evidentiary base fractures—so the election becomes a contest over whose cheap fakes are believed.

**Assigned.** On the death of pop culture: what change in distribution did the argument identify as the main cause? _…take a second…_ Algorithmic personalization replaced mass gatekeepers, so there is no longer a small set of common cultural objects that nearly everyone consumes; monoculture fragmented into niche feeds.

**Assigned.** On Greg Clark’s views about genetics and social status: what did the large-data test conclude about the channel that transmits status across generations? _…take a second…_ It favored environmental transmission over a genetic-inheritance model; the persistence of status did not show the genetic signature Clark’s theory predicted.

**Assigned.** On CellGemma: what does the model actually predict? _…take a second…_ It predicts how individual cells respond to perturbations or drugs, aiming to accelerate cancer research by prioritizing candidates before wet-lab testing.

_End of brief._