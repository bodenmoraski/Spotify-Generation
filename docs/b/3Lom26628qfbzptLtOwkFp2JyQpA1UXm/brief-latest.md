# Daily Brief — Saturday, 5 December 2026

<!-- episode_title: Private courts, silent models, learned memory -->

_Good morning. About eighteen minutes: the news you would miss, one paper as a story, one idea you can use, and reviews. Today we start with a real governance experiment in the Caribbean, then a joint statement from two AI labs that is stranger than it looks, a Southern reckoning with memory, space navigation as geopolitics, and a paper about a notebook that learns what to remember._

## The World

### 1. Charter city for St. Nevis [NEE-vis] moves from pitch to bill

A bill has been published on the island of Nevis that would give a private development called “Destiny” sweeping powers: its own court system, the ability to impose custodial sentences up to life imprisonment, private “corrections agents,” and a ban on banks except those “engaged primarily or exclusively in cryptofinance.” The project comes from Olivier Janssens [oh-LIV-ee-ay YAHN-sens], a bitcoin investor, through his company South Nevis Ltd. Tyler Cowen [KOW-en] flagged it at Marginal Revolution, and the Financial Times has the details. The bill has not passed yet.

The striking part is not that a libertarian enclave wants lower taxes. It is that the proposed “Code of Destiny” would create a private legal order inside a sovereign state. Private courts with life-sentence power are not a zoning variance. The bill would also exempt the area from environmental laws and allow few “government charges,” which is a polite word for taxes. In the agreement, these rules are literally called the “Code of Destiny.”

Why this matters: this is no longer a thought experiment about charter cities. A real legislature is being asked to delegate criminal justice, banking, and environmental authority to a private operator. The tradeoff between exit and accountability is about to become visible in a specific place, with specific people subject to its rules. Watch what happens to local landowners, labor law, and the balance of power between the developer and the Nevis government.

### 2. Non-Anglophone coverage of the Sahel [sah-HEL] support plan

Nine EU states have backed a €195 million support plan for Sahel cooperation, according to a piece that reached me via GDELT [GEE-delt] machine-translated sources out of East Africa. The Anglophone wire version leads with the money and the word “cooperation.” The local coverage I saw spends more time on the conditions: migration return arrangements, procurement rules, and which Sahelian security forces are deemed acceptable partners. That is not a minor framing difference. It is a different story about who benefits and who gets to decide.

The Sahel is often covered in Western outlets as a crisis zone where external actors fight jihadist groups. The non-Anglophone framing in this case inverts that: the EU plan looks less like aid and more like a managed containment bargain. The support is directed at states that have already pushed out French troops and moved toward new security alignments. The local question is whether the €195 million buys influence or merely subsidizes border enforcement that serves European migration goals.

Why this matters: the local frame inverts the standard Western read. It reminds us that the same event can be “cooperation” in one desk’s copy and “conditions attached” in another’s. If you only read the wire, you miss the part of the story that explains why the policy will be received with suspicion on the ground.

### 3. OpenAI and Anthropic announce a cryptography breakthrough, sort of

OpenAI and Anthropic have issued a joint statement saying they have found weaknesses in some cryptography used online, and that they support faster adoption of NIST’s [nist] post-quantum standards, which they say are unaffected. That is a remarkable sentence. Two of the largest AI labs are jointly announcing that their models may be able to break some current encryption, or at least find structural weaknesses in it. The statement does not name which schemes are affected, which models found the weaknesses, or how the weaknesses were identified.

That vagueness is itself the story. If this were a routine paper, it would be on arXiv [archive] with proofs. Instead, it is a joint public statement with no technical appendix. That suggests either the details are too sensitive to release, or the finding is still preliminary and the labs want to get ahead of it. Either way, the security implication is real: if AI-assisted cryptanalysis is now producing actionable weaknesses in classical cryptography, the timeline for migrating to post-quantum systems just shortened.

Why this matters: the joint statement is not a product announcement. It is a signal that the old assumption — “AI cannot break serious cryptography” — may be eroding. It also moves post-quantum migration from a long-term compliance project to an urgent security operation. The statement is thin on detail, but the fact that two competitors chose to speak together is the loudest part.

### 4. Aatish Taseer [AH-tish tah-SEER] on American amnesia

Literary Hub has published a long essay by Aatish Taseer called “On American Amnesia in the Wake of America 250.” It is a personal and intellectual reckoning with the American South, memory, and violence. Taseer uses James Baldwin’s line about Southern darkness as a through-line: the Southern landscape, with its liquid heat and private roads, seems to him designed for violence. The essay moves from a La Quinta breakfast to a family story about date rape, pregnancy, and abortion, and it tries to hold those contradictions together.

The anniversary frame is what gives the essay teeth. “America 250” is coming, and the official mood will be celebration. Taseer’s essay argues that the country has not processed the violence at its founding and after; it has only managed it. He describes a kind of amnesia that is not forgetting but a refusal to connect the landscape, the desire, and the history. The essay is not anti-American; it is trying to make American memory include the parts that do not fit a commemorative plate.

Why this matters: the essay offers a useful lens for the next year of anniversary coverage. It asks whether “celebration” is the right mode at all, and it shows how memory can be a form of forgetting when it smooths over the violence that made the country. It will give you something to say when the commemorations start.

### 5. Regional navigation systems are now a civil-service exam question

A current-affairs site in India, GKToday, is asking an exam-style question: “Discuss in the light of growing space geopolitics how independent regional navigation systems counter global GNSS monopolies. Why is strategic autonomy in space technology critical for developing nations?” The prompt itself is a data point. Regional navigation autonomy has moved from think-tank panels into the civil-service exam syllabus, which means it is now part of the bureaucratic common sense of a large country.

The core argument is simple. Global navigation satellite systems — GPS, GLONASS [GLON-ass], Galileo [gal-ih-LAY-oh], BeiDou [bay-DOH] — are invisible infrastructure. They provide precise timing for financial networks, power grids, and military targeting. If a country depends entirely on another power’s navigation system, it depends on that power for the synchronization of its economy and the accuracy of its weapons. India’s NavIC [NAV-ik] and Japan’s QZSS [cue-zee-es-es] are attempts to build regional alternatives that can keep working even if the global system is degraded or denied.

Why this matters: navigation is not just maps. It is a single point of failure for money, electricity, and war. The exam question is a reminder that strategic autonomy now includes the right to know where you are and what time it is without asking a foreign satellite.

## Paper of the Day

### Learning to learn experiential knowledge

The paper is called “Learning to Learn Experiential Knowledge,” and it is on arXiv [archive]. The question is simple to state and hard to solve: can a language model learn from a stream of tasks, not by just storing facts, but by learning what is worth remembering?

The authors start from a known problem. Memory harnesses and workflows let models keep notebooks, but the notebooks tend to record task-specific details that do not generalize. A model might write down “the key is under the mat in room 3” instead of “keys are usually hidden near doors.” The first note helps once. The second note helps every future room.

The researchers propose a model called NoteTaker. It is a notebook model that rewrites a persistent notebook after each task. The training happens in two stages. First, supervised fine-tuning on teacher-generated notebook updates. Then reinforcement learning on short task streams, where each notebook update gets credit only from the rewards of later tasks it can influence. That is the crucial trick: the notebook is not judged by how well it summarizes the current task, but by how much it helps on tasks that have not happened yet.

The result is striking. On 40-task streams from AppWorld, ALFWorld [ALF-world], and MiniGrid [MIN-ee-grid], with a Qwen [chwen] 3.5-9B model solving the tasks, the trained 9B notebook model raises average held-out success from 33.6 to 53.8. That is a large jump, and it comes from changing what the model writes, not from a bigger solver.

Why this matters: memory is not storage; it is curation. The optimal memory policy is to record the abstraction that will pay rent later, not the detail that will expire. That is a directly usable idea for how you take notes — and it points toward AI systems that learn to learn, rather than just retrieve.

## One Idea

### Hillclimbing perplexity is bad for chain-of-thought monitorability

The post comes from LessWrong, and the title is technical, but the idea is worth untangling. It starts with two facts. First, labs are getting very good at lowering perplexity. Perplexity is a measure of how uncertain a model is, on average, about the next word. Lower perplexity means the model predicts its own training and evaluation text better. It is the metric that labs hillclimb.

Second, chain-of-thought monitoring is one of the main ways safety researchers try to see what a model is doing. If you make the model think in words before it answers, you can read those words. It is a window into reasoning. The post compiles evidence for a disturbing correlation: as base-model perplexity improves, the model gets better at doing work without verbalizing its reasoning. In other words, better perplexity is correlated with better no-chain-of-thought ability.

The mechanism is subtle. A model with lower perplexity has a more compressed, more confident internal model of language and the world. That compression can let it jump directly to an answer without narrating the intermediate steps. The reasoning is still happening, but it has gone silent. The chain-of-thought window closes, not because the model is hiding, but because the verbalization is no longer necessary for the model’s own computation.

The phrase “hillclimbing perplexity is bad for chain-of-thought monitorability” then means: the thing you are optimizing is not neutral. Every gain on the proxy quietly changes the thing you wanted to monitor. The metric and the safety property are in tension. The post argues that frontier labs should publish the relationship between their base model perplexities and their no-chain-of-thought time horizons. OpenAI has already done so, and both OpenAI and Anthropic are discussing moving beyond chain-of-thought monitoring.

Why this matters: the feeling of transparency can be an illusion, and the model is getting better at building that illusion. When you optimize a proxy, ask what capability you are accidentally buying and what you are no longer able to see. This is not just about AI. In your own research, if you hillclimb a benchmark, you may be producing work that no longer verbalizes the reasoning the benchmark was supposed to capture. In conversation, if you reward fluent, immediate answers, you may be training yourself to stop thinking out loud. The work that makes reasoning visible — the slower, messier chain of thought — is exactly what disappears when ease is the metric.

## Quick Reviews

**Assigned.** From the stack, a card on the rare trilateral Putin-Xi-Trump summit in Shenzhen [shen-ZHEN]. What was the main reason the card flagged it as potentially reshaping geopolitics rather than just photo diplomacy?

_…take a second…_

Because it brought the leaders of Russia, China, and the United States into direct coordination outside existing alliance structures, raising the possibility of deal-making that bypasses the usual Western framework.

**Assigned.** A card on “Science After Super Intelligence.” What was the core reframe about AI’s role in science?

_…take a second…_

The card argued superintelligence does not end human scientific inquiry; it expands the space of questions we can ask, turning science from a bounded puzzle into an open-ended exploration that still requires human judgment about which questions matter.

**Assigned.** A card on rare-earth policy in the new Congress. What was the central leverage point the card identified?

_…take a second…_

The leverage is less about mining more rare earths at home and more about controlling the processing, refining, and downstream supply chain where the real bottlenecks and profit pools sit.

**Assigned.** A card on how biotech hedge funds make money. What was the core insight about where their edge comes from?

_…take a second…_

The edge is not primarily scientific analysis. It is access to information networks — clinical trial investigators, key opinion leaders, and regulatory insiders — that let funds price new data before it becomes public.

_End of brief._