# Tokens — Game Concept (v0.3)

*Tokens: the unplugged collectible card game for middle grades AI literacy.*

## Sources — what grounds which part

This project draws on more than one reference document, each doing a different job. Worth keeping straight, since it's easy to conflate "the report" with "the whole design":

- **CSTA/AI4K12 "AI Learning Priorities for All K-12 Students" report** — grounds the *learning content*: the five categories, the grade-band outcomes, the vocabulary. This is what keeps the card set research-based rather than just "AI trivia we thought was neat." It is **not** expected to cover everything on every card — cards about the kinds of companies and products that build AI (Fast-Moving Lab, Safety Lab, AI Assistant, Viral App, Built-in AI) and about computing hardware (GPU, CPU, RAM) are grounded in general accuracy instead, since a vendor-neutral standards document doesn't cover them. The company and product cards deliberately use generic names rather than real brands (they began as OpenAI, Anthropic, Claude, ChatGPT, and Gemini): brand names date quickly and can read as endorsements, so real examples belong in the teacher's guide instead.
- **Disney Lorcana Quickstart Rules** — grounds the *game mechanics*: the ink/Training-Set resource system, turn structure, combat, the Trainable marker convention. Purely a mechanical reference, unrelated to AI content.
- **Into Film's GAMERS resource** — grounded the early *card format* thinking (core card + expansion cards, a discussion question printed on every card) before the design settled into its current shape.
- **[AI Pedagogy Project](https://aipedagogy.org/)** (Harvard metaLAB / Berkman Klein Center) — a second *learning content* grounding source, alongside the AI4K12 report. Its **Key Terms glossary** (`aipedagogy.org/guide/key-terms/`) will matter most as new cards get designed: it's a clean, citable, plain-language definition source for exactly the kind of vocabulary this game turns into cards. Cross-checked against the current 55-card pool already — the glossary's 12 terms are Algorithm, Artificial Intelligence, Chatbot, Foundation Model, Generative AI, Hallucination, Large Language Model, Machine Learning, Neural Network, Prompt, Reinforcement Learning from Human Feedback (RLHF), and Training Data. Chatbot, LLM, Neural Network, and Training Data are already cards; Machine Learning and Reinforcement Learning are already covered (as a suit name and an existing card, respectively — RLHF is a more specific technique than our current Reinforcement Learning card and could become its own card later). **Not yet cards, and good candidates**: Algorithm, Foundation Model, Generative AI, Hallucination, Prompt.
- **[MIT report on AI and Education](https://aiandeducation.mit.edu/report/)** (MIT Ad Hoc Committee on AI Use in Teaching, Learning, and Research Training, August 2026) — earmarked for the future **Teacher Resources** section rather than for card content. Worth being precise about its scope: it's about *generative AI in higher education at MIT*, written for faculty and administrators, and it contains no K-12 classroom guidance. What it does offer this project is teacher-facing framing — its guiding principles ("put humanity first," "augmentation not automation," be humble / be bold) and its emphasis on preserving human connection and intentional course design line up closely with why this game is deliberately unplugged. Use it to support the *why* in teacher materials; keep using the AI4K12 report and the AI Pedagogy Project for what goes on the cards.

Other references may get added as the project continues — this section exists so it's clear which claims should hold up to report scrutiny (content) versus which are creative/mechanical choices borrowed from elsewhere (format and rules).

## Brand assets

- **Logo**: both v1 and v2 have been deleted — not happy with either, a redesign is in progress. The landing page currently has no logo at all: just the "Tokens" title and tagline in large centered type, on the same cream/navy/blue palette the v2 logo had introduced. Once a new logo exists, the page can bring it back in.
- **Card back**: `assets/tokens_card_back.png` — a blue network-sphere-on-black image, for the eventual back of every physical card once printing begins. Visually close to the Representation & Reasoning suit's own full-art background (same network-sphere family) — treated as a deliberate shared visual signature across the game rather than a conflict, since front and back are never seen at the same time on a physical card. Doubling as the landing page's background image (with a vignette overlay for text contrast) until the new logo is ready.

## Elevator pitch

Students collect and trade cards representing real AI concepts — sensors, classifiers, training data, model cards, deepfakes — organized into the five official AI4K12 learning categories. Each player builds their own small deck, feeds cards into a **Training Set** to fuel their plays (Lorcana's inkwell, reskinned), deploys **Systems** that complete **Tasks** for Tokens, and can send a Running System into an **Audit** against an opponent's. First to a target Token count wins — the game's name doubles as its scoring currency, the same way Lorcana's name ties to "lore." A printed discussion question on every card lets a teacher pause play at any point and run it like a classroom activity, independent of any match in progress.

## What changed from v0.1

The original battle mechanic (compare Capability+Trust totals, with Boost/Audit/Reframe/Ripple/Human-in-the-Loop abilities) is gone. In its place: a resource-based deckbuilding system adapted directly from Disney Lorcana — ink → **Data**, characters → **Systems**, challenges → **Audits**, lore → **Tokens**. This keeps the Capability/Trust stat pair (now used the way Lorcana uses Strength/Willpower: a straightforward damage exchange) but drops the old comparison-and-counter mechanic entirely.

Card fronts no longer show a source citation — that mapping back to the report moves to a separate teacher's guide (future phase), keeping the student-facing card focused on the concept itself.

## Standards alignment

Most cards trace to a specific row in the report's Grades 6-8 tables (or, for a few "reach" cards, 9-12) — see the Teacher reference appendix in pilot-deck-60-cards.md for the mapping, including the handful of cards (company/product types and computing hardware) that are grounded in general accuracy rather than the report itself. The five suits *are* the AI4K12 categories. The palette, though, no longer follows the report's own color wheel — it's now a classic five-color TCG identity (à la Magic: The Gathering), with each color picked for what it *means*, not just to look distinct:

| Suit ("Data Type") | Color | Why this color | What it covers | Report source |
|---|---|---|---|---|
| Humans and AI | **Green** | Human, natural, community-minded | How humans and AI differ, who builds AI, when to use it | Table 2 |
| Representation & Reasoning | **Blue** | Knowledge and logic | How AI encodes the world and reasons about it | Table 3 |
| Machine Learning | **Black** | Raw power and ambition, at a cost | Sensors, data, training, models | Table 4 |
| Ethical AI System Design | **White** | Order, fairness, protection | Fairness, bias mitigation, model cards, accountability | Table 5 |
| Societal Impacts of AI | **Red** | Chaos, real-world consequence, disruption | Individual/societal/environmental effects | Table 6 |

A deck draws from 1-2 Data Types, same as Lorcana restricts a deck to 1-2 inks — which doubles as a teaching constraint: a deck built only from Machine Learning (Black) and Societal Impacts (Red), say, plays very differently than one built from Ethical AI Design (White) and Humans and AI (Green), and picking a combination is itself a small lesson in how these categories relate.

## Card types

- **Systems** (≈ Characters): the AI concepts that do the work. Have Cost, Capability, Trust, and Tokens. Deployed face-up; can Score or Audit starting the turn *after* they're deployed (they need a turn to "finish training") unless they have the **Fast-Tracked** keyword.
- **Tools** (≈ Items): stay in play once deployed (until an effect discards them — five Actions can, one per color: **Obsolete**, **Defunct**, **Discontinued**, **Outdated**, and **Expired**) and usable immediately. No combat stats — just an ability, often a repeatable one paid for by turning the Tool itself sideways. E.g., a Model Card tool, a Bias Audit tool.
- **Actions**: a one-time effect, then discarded. Quick disruptive or helpful events — a regulation passing, a data breach, a viral deepfake.
- *(Datasets were a fourth type until v0.12; see Round 17. The two Dataset cards are now Actions with the **Big Data** keyword.)*

## Card anatomy (student-facing)

- **Data Type band** (color + icon)
- **Cost** (top-left flap, how much Data to deploy)
- **Tokens** (top-right flap, mirrored — Systems only; shown as a pip count — one dot per Token earned each time it scores — rather than a numeral, so it never reads as a second Cost). **Hard rule: no System's Tokens stat may exceed 4** — this is what makes the pip display work at all, and it's a permanent card-design constraint, not just true of the current pilot pool. Keep it in mind for every future card.
- **Name**, centered at the top between the two flaps, and **card type** (System / Tool / Action)
- **Classification tags** (small category words referenced by some abilities, e.g. "Model," "Human Role," "Consequence")
- **Rarity gem**: a small square at the left of the type bar with a letter in it: **C** (Common, outlined), **U** (Uncommon, lightly filled), **R** (Rare, solid white with a glow), **★** (Chase, rainbow). The letter makes rarity readable even on a home printer, where brightness alone was hard to tell apart. Rare and Chase cards are also full-art.
- **Stats** (Systems only): Capability and Trust sit in a stat row over the art; Tokens moved up to the top-right flap so it reads at a glance, the same way Cost does at top-left
- **Art**: full-bleed per-suit watermark art fills the whole card (no separate illustration panel) — Ability/Definition and the card-type bar sit in frosted translucent panels over it so they stay legible
- **Ability text** (keyword and/or plain-English rules text)
- **Definition** (1 sentence, plain-language)
- **Discussion question** (usable independent of any match)

No source citation on the card — that lives only in the (future) teacher's guide, alongside the report table/page each card maps to.

## The resource: your Data pile

Once per turn, a player may take a card from their hand — only cards marked **Trainable** — and put it face-down into their own **Data pile** instead of playing it. Every card in the Data pile is worth 1 Data, regardless of what it was; once it's in there, its front no longer matters. To deploy a card from hand, turn that many cards in your Data pile sideways (that's how you pay). This is Lorcana's inkwell mechanic, reskinned: you're literally spending old data to train new systems.

**The Trainable marker**: a diamond drawn directly around the Cost number itself — the same convention Lorcana uses (a hexagon around an inkable card's ink cost), just swapped for a diamond around ours. No diamond means the card can never be put into a Data pile, full stop. This needed no new space on the card; it just annotates the Cost flap that's already there.

**Resolved for now, coarsely**: every card's ring is set by a blanket rarity rule — Common and Uncommon are Trainable, Rare and the Chase card are not. That's Lorcana's own convention at its simplest (inkable cards skew toward Commons/lower cost so a deck always has fuel; a deck's best Rares and its Chase card are held back, so playing a prized card competes with burning it for Data). A real pass would vary this card-by-card rather than a flat rarity cutoff — worth revisiting once the pilot has actually been played.

## Game setup

**Who goes first:** each player rolls a die (any die works, such as a d6 or the d20 Token tracker). The higher roll wins; on a tie, roll again. The winner **chooses** whether to go first or second. The first player skips the Draw step on their very first turn, and the second player draws a 6-card opening hand (below). (Replaced the card-flip "Benchmark" rule after the first playtest; see Round 20.)

The player going first draws a **5-card opening hand**; the player going second draws **6**. (The extra card pays the second player back for the first player's head start — see Round 11 below.) Before the first turn, each player may take a **free mulligan**: shuffle your opening hand back into your deck and draw a fresh hand of the same size — no cost, no card-count penalty, once only. (Confirmed via Round 7's real shuffled-deck playtest, which had been running on this as an untested assumption.)

## Turn structure

**Beginning phase:**
1. **Reboot** — turn all your sideways Systems and Tools *and* every sideways card in your Data pile back upright. Like Lorcana's inkwell, Data is a reusable resource: your Data pile's total size is your Data ceiling each turn, not a one-time spend.
2. **Sync** — resolve any start-of-turn effects.
3. **Draw** — draw a card (skip on the very first turn of the game).

**Main phase** — any of the following, any number of times, in any order:
- Once per turn: **Add Data**: put a Trainable card from your hand face-down into your Data pile.
- Deploy a card (System, Tool, or Action) by paying its Data cost (or, for a **Big Data** card, by turning a big enough System sideways).
- With a System that's been in play since your last Reboot: **Score** or **Audit** (see below).
- Activate a Tool's ability.

### Escalating deploy costs

Your 1st and 2nd **System** deploy at printed Cost. Starting with your 3rd, each one costs 1 additional Data for every System you control beyond your 2nd — Tools and Actions are unaffected. So your 3rd System costs +1, your 4th costs +2, your 5th costs +3, and so on. This is the fix for the board-snowball problem found in playtesting (see below): a deck built to flood the board with many cheap Systems pays an increasing tax once it's past a small starting core, while a deck built around a few sturdier Systems barely notices it. Deprecated Systems no longer count once they leave play, so the tax can go back down over the course of a game, not just up.

### Out of fresh data

Whenever you need a card from your deck (to draw, or for an effect like Training Data's) and your deck is empty, you're **out of fresh data**: shuffle your discard pile to make a new deck, then lose 1 Token (never below 0). Keep going with the effect. If your discard pile is empty too, skip it. In Launch Day the team loses the Token.

*AI connection:* an AI that runs out of new, real data and retrains on what it has already seen gets worse. When models learn mostly from recycled or AI-made data, researchers call the decline **model collapse**. The Token you lose is that cost.

## Scoring: Score

Turn a System sideways to gain Tokens equal to its Tokens stat. This is the primary way to score points — same role as Lorcana's "quest."

## Combat: Audit

Turn one of your Systems sideways to Audit an opponent's **sideways** System (you can't Audit one that's still idle/offline — same restriction as Lorcana's "can't challenge a ready character"). Both Systems simultaneously apply Flags (damage) to each other equal to their Capability. Any System whose accumulated Flags reach or exceed its Trust is **Deprecated** — discarded, the AI-flavored word for "banished." Flags stay on a System until removed by an effect or until it's Deprecated.

This is a straightforward damage exchange, not a stat-total comparison — a low-Capability, high-Trust card (like an Ethics-suit Tool-adjacent System) survives Audits it has no business winning on paper, simply because it's hard to knock out, while a high-Capability, low-Trust card (like a flashy Machine Learning System) trades hard but folds if Audited back.

## Win condition

First player to reach a target Token count wins. Suggested target for the pilot's smaller deck size: **15 Tokens** (Lorcana uses 20 lore, but that assumes 60-card decks with more turns to build up to it — 15 keeps a classroom match inside a reasonable period).

**Component note:** a player's running Token total is tracked externally, the same way Lorcana ships a lore tracker — it is never printed on a card. Each card only ever shows its own per-score value (capped at 4, shown as pips), not anyone's cumulative score. Resolved as **bring-your-own-tracker**: a student can use a D20 (or any other counter they have) to track their own running total 0-15+, and the teacher will also have trackers on hand for students without one. This note belongs in the future Teacher's Guide (see the classroom distribution note above for the same pattern) — not something the card set itself needs to solve.

## Keyword abilities (starter set — more will emerge as we design more cards)

- **Fast-Tracked** — this System can Score or Audit the same turn it's deployed. (Machine Learning flavor: an agent that acts autonomously from the start.)
- **Adversarial** — whenever this System is Audited, it deals 1 Flag back to the Auditing System, on top of the normal damage exchange. (Machine Learning flavor: a GAN is trained by fighting back.)
- **Highly Trusted** — this System can't be Audited by a System with lower Trust than its own. (Renamed from "Audited" so the keyword isn't confused with the Run an Audit action. It's a keyword, not the same as having a Trust stat — every System has Trust, but only cards that say "Highly Trusted" get this rule.) (Ethical AI Design flavor: a well-vetted system is hard to challenge unfairly.)
- **💾 Legacy** — marks an old-tech Tool with a floppy-disk icon in its type line. It does nothing by itself; the five Tool-removal Actions (Obsolete, Defunct, Discontinued, Outdated, Expired: "Discard target Tool") draw their player a card when they discard a Legacy Tool. Legacy Tools so far: Feature Vector, CPU, RAM. (Flavor: technology goes out of date fast, and old tech is the first thing replaced.)
- **Big Data N** — you may pay for this card by turning one of your Systems with Cost N or more sideways, instead of paying its Data cost. The System must be ready to act, the same as for Score (in play since your last Reboot, or Fast-Tracked), and only one System pays. Turning it sideways means it can't Score this turn and can be Audited. Training Data is Big Data 2, ImageNet Big Data 3. (Machine Learning flavor: only a big enough model can take in a huge dataset without extra cost.)
- **Transparent** — when this System would be Deprecated, its controller may first look at the top card of their deck and draw it if it's a Tool. (Societal Impacts flavor: openness about failure still has value.)

## Rarity & trading

- **Common** (grade 6-8 core concept, ~60% of pool)
- **Uncommon** (grade 3-5 or 9-12 crossover concept, ~25%)
- **Rare** (one "big idea" per suit, ~12%): higher stats or stronger text, meant to be the cards students most want to trade for.
- **Chase** (1 in the pilot pool): **"AI Isn't Magic"** — an Action playable regardless of your deck's Data Types: "Choose target System. It can't use abilities until your controller's next turn." Ties to the report's most-repeated refrain (p. 7, p. 36). Chase cards carry strong effects and are meant to be significantly harder to get than a Rare — see the classroom distribution note below.

(Lorcana uses a 5th tier, Legendary, above Rare — Chase already fills that slot for us, one tier up from Rare, so no additional tier is needed for now.)

### Classroom distribution (note for the future Teacher's Guide)

Every student gets the same **base set** — every Common, Uncommon, and Rare in the pilot pool — directly from the teacher, so no one starts behind on the content itself. **Chase cards are not part of the base set.** How a Chase card is earned is left entirely up to the teacher (a class challenge, a quiz, a raffle, finishing an assignment, whatever fits their classroom) — the game doesn't prescribe a method. This keeps trading meaningful (everyone already owns the fundamentals, so trades are about completing rarer holdings or favorites, not filling gaps in required content) while giving the teacher a lever to make the Chase card feel genuinely earned. This note exists here only to not get lost — it belongs in the Teacher's Guide once that document exists.

## Deckbuilding (scaled down for the pilot)

Lorcana requires 60+ cards, max 4 copies of any card, from 1-2 inks. With only 60 unique cards in the pilot pool, that ratio doesn't work yet — so for now:
- **Deck size:** 25 cards minimum, built from your own collection plus trades. Bigger decks are allowed. (Raised from 20 in v0.12; see Round 19.)
- **Copy limit:** max 2 copies of any single card.
- **Data Types:** cards from 1-2 suits only.

Revisit these numbers once the full card pool (multiple grade bands, both Common variety and enough Rares) is large enough to support something closer to Lorcana's real ratios.

## Classroom use modes

1. **Quick Play** (10-20 min): the full mechanic above, playable in one class period once a few turns are demoed.
2. **Discussion Mode — Draw the Line** (20-30 min, whole class, no decks or winner): groups place 8-12 cards on a five-step line (**Totally Fine, Mostly OK, Not Really Sure, Feels Sketchy, Crosses a Line**) for one setting, such as "helping with your homework" or "in your town." Each student places the cards alone first, partners compare the card they disagree on most (its Discuss question is the prompt), and the class agrees where its line is. Rerun with a new setting and ask which cards moved. There are no right answers; the goal is hearing why people draw lines in different places. A printable teacher handout (settings, three card sets, variations, cut-out line headers) is drafted and will be published with the Educator Resources page. Adapted from *Align on the Line* by Beck Tench & Emily Weinstein (Center for Digital Thriving, AI Pedagogy Project), CC BY-NC-SA 4.0.
   *Quick version* (5-10 min): the teacher reads a few cards' definitions and Discuss questions aloud and the class talks it through.
3. **Launch Day** (co-op, teaches AI alignment, 2 players or 2 teams, ~25-30 min): the players are the safety team at an AI company that's launching new AI as fast as it can. They win together by making AI **useful to people** (earning Tokens) before it **drifts out of control** or the launch happens without them. Students feel the AI alignment problem — capability racing ahead of oversight — instead of hearing it explained.

   **Setup**
   - **AI deck:** shuffle every Black (Machine Learning) and Red (Societal Impacts) card together, then deal **8 cards face-down** as the **Launch pile**. The rest go back in the box. The game plays this pile by itself.
   - **Player decks:** each player builds a deck from White, Green, and Blue cards (1-2 suits, normal deckbuilding rules), draws 5, and may take the usual free mulligan.
   - **Drift meter:** a d6 starting at 1. If Drift would push it past 6, the team loses.
   - **Team Tokens:** each player tracks their own Tokens as usual. The team wins when the two totals **add up to 45**.
   - **Groups of 3-4:** play as 2 pairs, each pair sharing one deck and deciding its moves together. The numbers were tuned for 2 players; larger teams made the game an "always Audit" puzzle with no real dilemma.

   **Each round**
   1. **Players' phase.** Each player takes a normal turn: Reboot, Draw, Add Data, deploy, Score, Audit. Players go first; the AI doesn't flip anything until the players have had a turn. Changes from a normal turn:
      - **You can Audit any AI System at any time**, because AI Systems always count as sideways. Damage works as usual: the AI System hits back with its Capability. A Deprecated AI System stops drifting.
      - **Your own Systems drift too.** If a player's System with **Capability higher than its Trust** (Viral App, Fast-Moving Lab, Predictor, Recommender...) scores, the meter goes up 1. Taking shortcuts with powerful tools costs the whole team.
      - **Cards that targeted an opponent now target the AI:**
        - Manual Override, Compliance Review, Ambiguous Input: one AI System doesn't drift in the next AI phase.
        - Mandatory Recall: no AI System drifts in the next AI phase.
        - Human-in-the-Loop: turn sideways to lower the meter by 2.
        - Model Card: once per round, lower the meter by 1.
   2. **AI phase.** Flip the top card of the Launch pile.
      - **If it's a System**, it joins the AI zone and stays. Then **every AI System with Capability higher than its Trust drifts: +1 on the meter.** Aligned AI Systems (Sensor, Neuron, Supervised Learning, Embedding, Fine-Tuning, AI in Daily Life, Digital Divide, Data Center) never drift. AI Systems ignore their ability text, except GAN (hits back +1 when Audited) and Reinforcement Learning (+1 on the meter when it's Deprecated — even shutting it down has a cost, a ready-made example of reward hacking).
      - **If it's an Action or Tool**, it happens right away, aimed at the team:

        | AI card | What it does to the team |
        |---|---|
        | Bias in Data | +1 Flag on the team's highest-Token System |
        | Retraining Pause, Job Disruption | The team's highest-Token System can't Score next turn |
        | Environmental Footprint | Each player discards 1 card from their Data pile |
        | Cognitive Offload | Each player discards 1 card from hand |
        | Training Data, ImageNet, CPU, RAM | The AI speeds up: flip another card now (which also brings launch closer) |
        | CUDA, GPU | All AI Systems get +1 Capability for the rest of the game |
        | Regulation Debate | Good news: each player may Add Data twice next turn |
        | Obsolete, Outdated | The team discards 1 Tool of its choice (if it has any) |
        | Tensor | Nothing |
   3. **Check.** Team Tokens reach 45 → everyone wins. The meter goes past 6 → everyone loses. **The Launch pile is empty at the start of an AI phase → launch day arrived and the team wasn't ready: everyone loses.**

   **Why it's interesting to play:** every turn is a choice between scoring and safety. Should your AI Assistant Score for 2 Tokens, or Audit the Neural Network that's adding +1 to the meter every round? The launch deadline makes over-caution lose too, so "just Audit everything" isn't safe either. Students argue about it out loud — that argument is the lesson.

   **Teacher debrief (2-3 min):** "When did you choose safety over scoring? Was it worth it?" / "Which AI card was the hardest to handle, and why?" / "Did anyone take a shortcut that hurt the team?"

   **Optional card tweak:** a small warning triangle beside the stats on any System where Capability > Trust, so students spot drifting Systems at a glance. Ignored in the other modes.

   **Playtest (Round 9, simulated):** a scripted co-op simulator compared three team strategies — **greedy** (always score, ignore the AI), **safety-first** (Audit whenever possible), and **balanced** (score, but deal with the AI when the meter gets dangerous). A good tuning makes balanced clearly beat both extremes.
   - First draft (meter 10, targets 20-30, no deadline) was far too easy: balanced won 92-96%, and safety-first won just as often, so caution had no cost.
   - Adding a deadline fixed the dilemma. A fixed round limit worked, but the **Launch pile** does the same job with no extra counter, and Datasets (now Big Data cards) flipping an extra card makes training data literally speed up the launch.
   - 9% of games were lost by round 4, before players could really act. Letting **players go first** cut that to 1%.
   - **Final numbers (8-card pile, d6 meter, target 40), 5,000 games per strategy:** balanced wins **68%**, safety-first **59%**, greedy **23%**; about 7.5 rounds.
   - **3-4 players as individuals didn't work:** the AI had to flip 2 cards a round to keep up, and at that pressure always Auditing was best (safety ≈ balanced) — hence the "play as 2 pairs" rule.
   - **Caveats:** bot players, not students; the balanced bot is simple, so a thoughtful team may beat 68%. That's about right for a classroom co-op (winnable, not guaranteed), but the gap between balanced and safety-first (9 points) is smaller than ideal and worth watching in a real playtest.
   - **Re-check after the v0.7 cards** (GPT, GPU, CPU, RAM, Data Center all join the AI deck, and the Round 10 cost changes apply): with no other change the game got easier (balanced 78%), because the new Tools did little and Data Center never drifts. Making CPU and RAM speed the AI up like Datasets (and GPU act like CUDA) restores the balance at the same 40-Token target: **balanced 63%, safety-first 53%, greedy 29%**, ~7.6 rounds.

   *History:* before Launch Day, an alignment mode was tried as a competitive Quick Play game with a Drift rule (Round 8, simulated): Systems with Capability > Trust gained a Flag each Task. It worked mechanically but didn't bring in the human side of alignment, so it was replaced by this co-op version. The Drift idea carries over. Round 8 also found that Black decks were the weakest in the *base* game in simulation (31-36%), unlike Round 7's hand-played result — still worth a closer look. *(Build-a-System mode, the earlier cooperative stretch-goal idea, was dropped in favor of Launch Day.)*

## Pilot scope (this phase)

- 70 cards across the 5 suits (2 of which are Chase cards), mostly Systems with a handful of Tools and Actions woven in (see pilot-deck-60-cards.md for the full, type-tagged list).
- Print-and-play: card fronts only, standard poker-card size, designed for a home/office color printer.
- One class, one unit, playtested and iterated before any larger print run.

## Open questions / next steps

1. ~~Playtest the new Audit math~~ — three rounds of playtesting so far:
   - **Round 1**: Black+Red "capability" deck beat White+Green "trust wall" 12-1 by turn 9. Diagnosis: only Red had a tempo-denial effect.
   - **Round 2**: added one single-target tempo-denial Action per suit. Result: A still won at turn 9 (now 15-2) — the denial worked exactly as written (it stopped one System for one turn, and even created a nice moment where a denied System pivoted to Auditing instead), but a single-target effect can't keep up once an opponent has 3-4 Systems online tasking simultaneously. Diagnosis: the real gap is board width, not the absence of removal.
   - **Round 3**: added **Mandatory Recall** (White, Rare, Cost 4) — a true board-wide "none of your opponent's Systems can Run a Task next turn." Result: it bought B exactly one extra turn cycle (A's win moved from turn 9 to turn 11) but didn't change the outcome, because it only pauses scoring for a turn rather than removing anything — A's board comes right back online the turn after and immediately dumps 11 Tokens at once. It's a Time Walk, not a Wrath.
   - **Round 4**: escalating deploy cost at +1 Data per *every* System already controlled (uncapped). A's curve collapsed hard (Deepfake 3, Neural Network 5, Reinforcement Learning 7, LLM 9) and B — fewer, sturdier Systems plus untaxed Tools — actually won first, at turn 14 vs. A's projected turn 15. Real fix, but flipped the advantage, suggesting the rate was a bit hot.
   - **Round 5**: softened to +1 Data per *2* Systems already controlled (Deepfake 2, Neural Network 4, Reinforcement Learning 5, LLM 7). Result: A's plan barely felt taxed at all through its first four Systems and won again at turn 11 — B was only at 12 Tokens on its last turn before that. This essentially reverts most of round 4's correction; +1-per-2 sits too close to the original no-tax pacing to matter much.
   - **Round 6**: tax starts at the 3rd System instead of scaling from the 1st (3rd System +1, 4th +2, 5th +3...). Result: the closest race yet — A crosses 15 Tokens at turn 13, B crosses 15 at turn 12, a **one-turn margin** instead of the multi-turn swings in rounds 4-5. Both decks land in the low-to-mid teens on a similar schedule; B still edges A out, but narrowly rather than decisively.
   - **Reading across all four rates tested**: no tax → A wins turn 9 (blowout). +1-per-System from the start → B wins turn 14 (overcorrected). +1-per-2-Systems → A wins turn 11 (undercorrected, nearly reverts the fix). Tax starting at the 3rd System → B wins turn 12, A turn 13 (tightest race). This last rate is the best result of the four, but it's still one hand-simulated sequence each time, and the outcome has visibly moved by 1-5 turns based on small sequencing choices I made while playing both sides — that's real signal the mechanic matters, but not a substitute for actual randomized games.
   - **Round 7 — first real shuffled-deck game** (tax-from-3rd-System rate): built actual 24-card (Black+Red) and 22-card (White+Green, Chase excluded) decks, shuffled both with real OS randomness (not hand-picked order), 5-card opening hands, played turn-by-turn with decisions made only on information revealed so far. Result: the tightest race yet — B actually led 13–12 after turn 10 (the tax genuinely stranded two of B's Systems at an unaffordable cost on turn 8), before A's Large Language Model (dead in hand turns 1-8, too expensive) landed with Fast-Tracked on turn 9 and combined with a second Fast-Tracked play from B on turn 10 to produce a photo finish — A won turn 11, 18–13, off one explosive double-task turn rather than a rounds-long lead. This is real evidence (not hand-curated) that "tax from the 3rd System" is a good rate: close race, resolved by a dramatic swing turn, not a blowout.
   - **A rules gap surfaced by actually trying to play a game**: there was no documented starting hand size or mulligan rule anywhere in this doc — Round 7 ran on an untested assumption (5 cards, no mulligan). Now formalized as the real rule (see Game Setup, above): 5-card opening hand, one free mulligan.
   - Still true: this is one game. The next real step is more of these — ideally with two actual people playing, not one person simulating both sides — before trusting the rate further.
   - **Round 10 — Quick Play, simulated at scale** (tax-from-3rd-System rate): all 10 two-suit decks, each made legal at 20+ cards (every card of both suits, topped up with second copies of cheap Commons), 600 games per pairing — 27,000 games, both sides using the same simple bot strategy.
     - **Pacing is healthy:** median game 7 rounds (14 turns), with 80% of games between 6 and 8 rounds. Short, consistent, fits a class period. The tax rate holds up.
     - **First player wins 57%.** A moderate edge, similar to many TCGs; worth watching, but no fix needed yet.
     - **Green is the strongest suit and Black the weakest.** Deck win rates range from Green+Red 74% down to Black+White 34%; all four Green decks finish top 4, and all Black decks except Green+Black finish bottom 3.
     - **Why Black is weak — efficiency, not fragility:** Black Systems cost 3.0 Data on average but score about the same Tokens as Green's 2-Data Systems, so Black gets **0.70 Tokens per Data spent vs. Green 1.27 and Red 1.47**. Black's high Capability only helps in Audits, and Audits don't score. Black Systems are Audited out about as often as everyone else's (47%).
     - **Outlier cards:** ChatGPT (2 Data, 3/2/2, Fast-Tracked) scores 4.35 Tokens per deploy, the best in the game and much better than OpenAI, which has the same stats for 3 Data. Deepfake (2 Data, 3/1/1) scores 0.51, the worst by far.
     - **Tested fixes** (500 games per pairing each), worst-to-best deck spread in brackets: baseline 33-74% (42 pts) · ChatGPT cost 3: 36 pts · Black's 3-cost Systems cost 2: 36 pts · those Systems at 3 Tokens: 33 pts · **ChatGPT cost 3 + Black's 3-cost Systems (Supervised Learning, Unsupervised Learning, Diffusion Model, Neural Network, GAN) at cost 2: 30 pts**, the best result. Black decks average 39% → 49%, Green 66% → 61%, and Black+Red goes 36% → 49%. Adding Deepfake +1 Token on top changed nothing measurable.
     - **Applied** (card list, print source, and all 7 print pages updated): ChatGPT cost 2 → 3; Supervised Learning, Unsupervised Learning, Diffusion Model, Neural Network, and GAN cost 3 → 2. Deepfake is weak but thematically fine as a "cheap, flashy, fragile" card; leave it for now. Blue+White (36%) is still the weakest deck after the fix — a smaller follow-up.
     - **Side effect to watch** *(superseded by Round 17's Big Data keyword)*: Datasets (Training Data, ImageNet) can be processed for free by exerting a Cost-3+ System. After this change Black has only three such Systems left (Reinforcement Learning, Transformer, Large Language Model), so Black's own Datasets get the free option less often — while ChatGPT, now Cost 3, newly qualifies for Green. The simulator didn't model the free option, so check it in real play.
     - **v0.7 card changes, checked the same way:** the five real-company cards were renamed to generic names (stats unchanged) and five new cards were added: GPT (Black System, 3 | 3/2/2, loots on Task), GPU (Black Tool, lets a just-deployed System act), CPU (Black Tool, loot), RAM (Black Tool, recycles an Action), and Data Center (Red System, 3 | 2/3/3, costs a Training Set card per Task). Re-running the Round 10 round-robin with them: deck spread 30 → 29 points, game length unchanged (~7 rounds), Red decks up slightly (Data Center), Black flat. No balance problem introduced; RAM and GPT were only approximated in the simulator, so watch them in real play.
     - **Caveat:** Round 7's hand-played Black+Red win and this simulation disagree. The simulation plays many more games but with simple bots that don't plan combos (like Round 7's double Fast-Tracked finish), so it may undervalue Black's burst turns. A real two-person game with the proposed costs is still the best check.
   - **Round 11 — Quick Play on the 60-card pool** (5 logged games plus a 22,500-game round-robin, legal 20+ card decks): game length held at 7 rounds, but three problems showed up and all three were fixed.
     - **Model Card + a cheap attacker was a loop.** Model Card's save was *once per turn*, so a 1-Trust, high-Capability System (Deepfake especially) could Audit every turn and be revived every turn. One logged game had a single Deepfake knock out four Systems and never die. It appeared in 9% of games, with 3+ saves in 4%. **Fixed: Model Card is now once per game.**
     - **Green was the strongest color and Blue/White the weakest** (Green+Red 64% down to Blue+White 36%, a 30-point spread). The drivers: Fast-Moving Lab and Viral App at ~3.4 Tokens per deploy and AI Assistant at 3.2 for only 2 Data, against Search Tree (1.53) and Accountability (1.48). **Fixed: Search Tree 4 → 3 Data, Accountability 3 → 2 Data, AI Assistant 2 → 3 Data**, which tested at a 15-point spread (Blue 47% → 52%, White 45% → 48%, Green 59% → 55%).
     - **First player won 58%.** **Fixed: the second player now draws a 6-card opening hand**, which tested at 46% for the first player — slightly overshooting even, but much closer than before.
     - Deepfake is the worst card on paper (0.46 Tokens per deploy, Audited out 89% of the time), but its record is tangled up with the Model Card loop; left unchanged, to be re-checked now that the loop is gone. The v0.7 cards landed mid-pack (Data Center 2.58 Tokens per deploy, GPT 2.34).
   - **Round 12 — Obsolete and 💾 Legacy (v0.8)**: before this, nothing in the game could remove a Tool once it was deployed. Added **Obsolete** (Red Action, Uncommon, 2 Data: "Discard target Tool. If it's a 💾 Legacy Tool, draw a card.") and marked Feature Vector, CPU, and RAM as Legacy. Same 22,500-game Quick Play round-robin, before and after:
     - **Balance barely moved**: the spread between the best and worst two-color deck went from 17 to 16 points, the first player still wins 45–46%, and games still last 6.9 rounds. Red decks moved between −2 and +1 points.
     - **Obsolete is situational.** Only 0.05 plays per Red-deck game: Tools are on the table less often than Systems, and the simulated players usually train Obsolete for Data early, before the opponent has a Tool. Even a player who never trains it only plays it 0.07 times a game. When it is played, it most often hits Model Card or Python (about 37% each); it hits a Legacy Tool about 15% of the time.
     - **Launch Day**: Obsolete joins the AI deck (the team discards 1 Tool of its choice). Balanced play won 69% → 71%, greedy 32% → 33%, safety-first 59% → 61% — within noise.
     - Open question for a real playtest: whether students hold Obsolete as an answer to a Tool or train it early like the simulated players. If it turns out to be a dead card, a fallback like "if there's no Tool in play, draw a card instead" would make it always useful.
   - **Round 13 — four new Systems to even out the colors (v0.9)**: on the 61-card pool, Black and White were the weakest colors (each averaging 47% wins across its four two-color decks) and Green the strongest (55%); Black+White won only 40%. White had only 4 Systems, none of them good at scoring, and most Black Systems have only 2 Trust. Candidates were simulated one at a time and in sets of four (Content Filter, Heuristic, Expert System, Spam Filter, a Checkpoint Tool, and others); cards for Blue or Red mostly reshuffled the middle, and Checkpoint strengthened the already-strong Green+Black. The chosen set, checked at 1,500 games per matchup:
     - **Embedding** (Black, C, 2 | 2/3/2), **Fine-Tuning** (Black, U, 3 | 2/3/3), **Informed Consent** (White, U, 3 | 2/3/3), **Red Teaming** (White, U, 3 | 2/4/2, Adversarial). All four are plain Systems apart from Red Teaming's keyword.
     - **The gap between the best and worst two-color deck fell from 16 to 7 points.** Black+White went from 40% to 46%, Green+Blue from 56% to 53%, and every color now averages 48–52%. First player 47%, games still 6.9 rounds.
     - Red Teaming tested the same with Highly Trusted or Adversarial; Adversarial was kept because it matches what a red team does. It costs 1 more than Accountability (2 | 2/4/2) for the keyword.
     - **Launch Day got easier.** Embedding and Fine-Tuning join the AI deck as aligned Systems that never drift, and the new White cards make player decks stronger. At the 40-Token target: balanced 71% → 76%, safety-first 61% → 67%, greedy 33% → 39%. (The simulator already had balanced at 71% before these cards, above the 63% recorded after v0.7.) Raising the target restores the old numbers: **45 Tokens gives 66% / 57% / 34%, 46 gives 64% / 55% / 32%.** **The target is now 45**, the round number closest to the tuned balance.
   - **Round 14 — Fairness Check gets a real effect**: its old ability ("{E} — Look at target System's Capability and Trust") did nothing, because Capability and Trust are printed face-up on every System. New text: **"{E} — Put 1 Flag on target System whose Capability is higher than its Trust"** — the same "more powerful than trustworthy" test that Launch Day uses for drift. Checked with players who deploy it whenever they draw it (1,000 games per Quick Play matchup, 5,000 Launch Day games per strategy):
     - **At cost 1 it was too strong**: the gap between the best and worst two-color deck grew from 7 to 10 points, and in Launch Day the greedy strategy won 42% (up from 34%).
     - **At cost 2 (chosen)**: the gap stays at 7 points, White's average goes from 48% to 49%, and Fairness Check puts 0.6 Flags per White-deck game, knocking out about one System every three games. Launch Day greedy rises from 34% to 40% (balanced 66%, safety-first 55%), because the team can keep flagging drifting AI Systems.
     - A once-per-game version (cost 1) was the gentlest (Launch Day greedy 36%) but left White where it was. If Launch Day playtests show greedy play paying off too often, that's the fallback.
   - **Round 15 — a Tool answer in every color (v0.10)**: four more Actions with Obsolete's exact effect ("Discard target Tool. If it's a 💾 Legacy Tool, draw a card.", Uncommon, 2 Data), one for each color that didn't have one: **Defunct** (Humans and AI), **Discontinued** (Representation & Reasoning), **Outdated** (Machine Learning), **Expired** (Ethical AI Design). 1,000 games per Quick Play matchup, 5,000 Launch Day games per strategy:
     - **Quick Play moved slightly**: the gap between the best and worst two-color deck went from 8 to 10 points (other color spreads tested — no Blue card, two Black, two Black + two White — came out between 9 and 14, so one per color was kept). Tools removed per game rose from 0.04 to 0.13, and first player and game length didn't change.
     - **These cards are often dead in hand**: Tools reach the table only about once every three games, so a Tool-removal Action usually has no target. Blue, the smallest color, feels that most (Blue+Red 52% → 46%). If playtests confirm it, the fallback from Round 12 still applies: "if there's no Tool in play, draw a card instead."
     - **Launch Day**: Outdated joins Obsolete in the AI deck (the team discards a Tool). Balanced 66% → 68%, safety-first 57% → 56%, greedy 34% → 31% — within noise.
   - **Round 16 — a second Chase card (v0.11)**: **Alignment**, a Wildcard System, card 70: "Whenever this System Runs a Task, remove 1 Flag from another System you control." Alignment is the big idea behind Launch Day and had no card of its own. Chase cards stay out of the base decks, so it was checked by adding it to each two-color deck in turn (1,000 games per matchup):
     - **At 4 | 2/5/3 it was a slight step down** (average deck 49.9% → 48.5%): a 4-cost System, plus the deploy tax, arrives too late to score much (1.5 Tokens per deploy).
     - **At 3 | 2/5/3 (chosen)** a deck with it wins about 54% — noticeably better, as a prize card should be, but not overwhelming. It scores 2.35 Tokens per deploy, below the best regular Systems (3.0–3.7).
   - **Round 17 — the Dataset type becomes the Big Data keyword (v0.12)**: playtesters found Datasets confusing. The free payment ("exert a Cost-3+ System") was in the rules but not printed on the cards, a Dataset otherwise behaved exactly like an Action, and "Dataset" was easy to mix up with Training Set, Training Data, and Data.
     - **Change:** Training Data and ImageNet are now **Actions** with **Big Data N** printed in their Effect with reminder text: "Big Data 2 (or pay by turning a Cost 2+ System sideways)." The number sets which Systems can pay, so each card can be tuned on its own: **Training Data is Big Data 2** (more decks can use it), **ImageNet is Big Data 3** (it gives the most Data, so it asks for a bigger System).
     - **Simulated** (the simulator now models the payment; the bot uses it when it can't afford the card, or when the paying System is blocked or would only score 1 Token): Quick Play deck win rates moved by at most 1 point (Blue+White 48% → 47%); Launch Day unchanged (balanced 67%, safety-first 57%, greedy 32%).
     - **How often it's used** (18,000 games): Training Data is paid with Big Data about 60% of the times it's played. ImageNet was first set at **Big Data 4**, but only four Systems cost 4+ (Reinforcement Learning, Transformer, Large Language Model, Ethical Framework), so it was paid that way just 4% of the time. **Changed to Big Data 3**: 17 Systems qualify, ImageNet is paid with Big Data about 21% of the time, and deck win rates and Launch Day are unchanged.
     - Big Data can go on any color's cards in later sets (see the Beta plan).
   - **Round 18 — an empty deck (v0.12)**: the rules didn't say what happens when a player's deck runs out. Simulated Quick Play (9,000 games, legal 20+ card decks) found it rare: about 0.1% of games, never before round 8, and only with the smallest (20–24 card) decks. Students play slower than the bots, so it may come up more in class.
     - **Rule chosen: "Out of fresh data"** (see Turn structure): shuffle your discard pile into a new deck and lose 1 Token. It keeps the game going, and it teaches model collapse, a natural lead-in to the Beta Set's generative AI theme. (Considered: skipping the draw, the simplest; and losing the game, as in Lorcana, which is harsh and teaches nothing about AI.)
     - **Simulated** (the simulators now track discard piles): decks ran out in 13 of 18,000 Quick Play games (0.07%); deck win rates moved by 1–2 points, the size of the noise from the extra shuffles. Launch Day unchanged (players use whole two-color decks there, so they never ran out). Cards discarded from a Training Set aren't tracked, so the simulated discard pile is slightly smaller than a real one.
   - **Round 19 — 25-card minimum deck (v0.12)**: raised from 20 so decks rarely run out and play has more variety; players may still build bigger decks.
     - **Quick Play** (22,500 games, decks topped up to 25 with second copies of cheap Commons): game length unchanged (7.0 rounds). Deck win rates 45–57% (was 45–55%); Green+Red rises to 57%, since its padding is Green's cheap Systems. First-player wins 48% → 46%. Decks ran out in 1 of 18,000 games (was 13 at 20 cards).
     - **Launch Day** (player decks now padded to 25 too): balanced 65%, safety-first 53%, greedy 33% (was 67 / 57 / 32). The gap between balanced and safety-first widened from 10 to 12 points, which is good: careful play still needs to score.
     - **Opening hands re-checked at 25 cards:** the current rule (first player 5 cards and skips their first draw, second player 6) gives the first player 46%. Both players drawing 5 was tried and rejected: 58% for the first player, the same edge Round 11 fixed. Letting the first player also draw on turn 1 is worse still (64% with 5 vs 6, 75% with 5 vs 5).
     - **Watch:** with one base set each, five color pairs have fewer than 25 different cards (Blue+Red 19, Blue+White 21, White+Red 22, Green+Blue 23, Green+Red 24), so those players need second copies from trades or the teacher. One-color decks need 2 copies of most cards: only Green (28 with doubles) and Black qualify; White (24), Red (20), and Blue (18) can't reach 25 alone.
   - **Round 20 — who goes first (after the first playtest)**: the card-flip "Benchmark" rule was replaced by a die roll: the higher roll chooses to go first or second, and ties roll again. Simpler to teach, and choosing is fair because going first and going second are close to even (the first player wins about 46%, Round 19). The first player still skips their first draw, and the second player still opens with 6 cards.
   - **Round 21 — plainer words for the three moves (after several playtests)**: students mixed up training, Running a Task, and Running an Audit, and "exert" read like a fourth action. Renamed: **Train → Add Data**, **Training Set → Data pile**, **Run a Task → Score** (cards: "Whenever this System scores…"), **Run an Audit → Audit** (kept: once "Run a Task" became "Score" the two no longer sound alike, and audit is a real AI-ethics word), and **exert / ready → turn sideways / upright**. On the cards, "{E} —" now prints as a small sideways-card icon and **Turn sideways:**. The turn step Fetch is now **Draw**. 27 cards' text changed; rules unchanged. Earlier rounds in this log use the old words.
2. ~~Art direction~~ — settled, now rarity-differentiated:
   - **Common/Uncommon**: a small windowed art box near the top (like a traditional trading card), the rest of the card a solid suit-colored body.
   - **Rare/Chase**: true full-art — the background photo fills the entire card edge to edge, and even the Discuss banner turns translucent so the art shows through it too. The rarity itself is part of what makes a card feel special, not just its stats.
   - The small per-card watermark icon that used to sit on every card is gone entirely — real photography replaced it rather than layering on top of it.
   - Backgrounds are real provided imagery, color-matched per suit: a green/blue/purple network-sphere motif for Humans and AI, Representation & Reasoning, and Chase; a dark network texture for Machine Learning; a pale cream blur for Ethical AI Design; vivid red circles for Societal Impacts. Source images live in design/backgrounds/ (254 provided), with the 6 chosen ones cropped to card aspect and compressed in design/backgrounds/selected/.
3. Physical production: home-print for the pilot; if it works, a print-on-demand card service (e.g. MakePlayingCards/MPC) for a real box set with an actual custom card back.
4. Teacher playtest partner and available class time.
5. Teacher's guide (future phase): a parallel document restoring the source citation for each card (report or otherwise, per the Sources section above), for the educator's own reference — not shown to students.

See [pilot-deck-60-cards.md](pilot-deck-60-cards.md) for the full card list with types, stats, and abilities.
