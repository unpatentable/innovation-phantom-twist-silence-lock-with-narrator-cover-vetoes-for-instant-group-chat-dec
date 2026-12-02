# Phantom-Twist Silence Lock with Narrator Cover Vetoes for Instant Group Chat Decisions

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Social & Organizational Systems](https://unpatentable.org/innovation/?domain=social-organizational-systems)
**Subdomain:** [Decision Support](https://unpatentable.org/innovation/?domain=social-organizational-systems&subdomain=decision-support)

---

### Why We Invented This Technology
Small groups (families, friends, coworkers) deciding where to eat, when to meet or what to watch get stuck in a politeness deadlock: everyone says 'I don't mind, you pick' while privately holding preferences and vetoes, so the thread drags on and often lands on an option nobody wanted. This plausibly touches 1-2 billion messaging users several times a week, at a few minutes of back-and-forth per decision. That is a rough, unverified estimate (no search was run) on the order of tens of millions of person-hours a day, plus mild but chronic resentment and cancelled plans. Existing polls and scheduling tools don't fix it because they expose votes publicly, need someone to list options first, and stall on non-responders, so if nothing changes people keep paying a small daily tax in time and social goodwill.

### The Innovation
## Abstract
A chat-embedded "narrator" bot inverts small-group choosing. On one trigger it immediately posts a complete verdict ("Thai Basil, 19:15") that locks automatically after a short silence window. Members never state preferences; the only possible action is a private, budgeted "twist" tap that discards the draft. The new element is one-sided cover traffic: the narrator itself discards drafts at a calibrated rate, and every redraw is released only at window end. A twist therefore cannot be attributed, even in a two-person group, where anonymous-veto protocols give no cover. Member vetoes are always honoured. Agreement costs zero taps and one glance; disagreement costs one unattributable tap.

## Background & Prior Work
Polls and swipe-match apps make preferences attributable or require everyone to evaluate a list. Private-veto apps come closer: Veto (playveto.app) uses secret eliminations, then an app pick from survivors; theveto.app shows only surviving restaurants; pickforus runs a 60-second anonymous chat with vetoes and approval voting. US 10,848,445 covers in-chat decision messages tallied at a deadline. In theory, Mueller's voting by veto and the "veto tokens, then uniform lottery" mechanism analysed by Bogomolnaia, Holzman and Moulin (2023) formalise budgeted vetoes. AV-net (Hao and Zieliński) hides a vetoer cryptographically. The diplomatic silence procedure commits on no objection, but objections are attributed.

Three gaps remain. Slate tools need a session and list evaluation from every member, which is overhead comparable to the loop itself. No tool protects a veto in a dyad: if I did not veto, you did. And no silence-commit scheme hides who broke silence.

## Competitive Landscape & Strategic Edge
Incumbents are chat platforms' native polls, scheduling tools and single-purpose "where to eat" apps. All treat the decision as preference collection followed by aggregation, so all demand input from everyone and compete on aggregation rules. Their blind spot is that the common case is genuine indifference with rare, socially expensive objections. The efficient protocol therefore makes the common case free and the rare case deniable. This design needs no app install, no session code and no slate. Its privacy does not depend on group size, which matters because couples and housemates are the largest user class and the one where anonymity schemes collapse. The mechanism is a few hundred lines of bot logic, so open publication blocks an easy patent thicket.

## Core Concept
**Inversions.** Conventional tools ask for preferences, then compute a choice. Here the choice comes first, and preference is expressed only as silence or a private objection. Three assumptions are reversed:
- Deciding requires input. Here, silence is the complete input.
- The chooser is a member. Here, a narrator persona owns authorship and blame, as a drama manager does in interactive fiction.
- The system should be decisive. Here, the narrator is deliberately fickle, and its fickleness is the privacy mechanism.

**Modules (process modularization).** Six replaceable modules with narrow interfaces:
1. *Trigger*: an explicit command (`/pick dinner`), or optionally an offer after two deferral phrases ("up to you", "idm") within three messages. It emits the decision type and member list.
2. *Pool*: returns at least m·b+4 candidates per slot from existing catalogues (a places API within the group's radius, a streaming catalogue, a calendar free/busy grid). It first removes each member's private standing never-list.
3. *Proposer*: draws one candidate per slot (WHAT/WHERE/WHEN, treated as storylet-like beats) with weight w_x.
4. *Lock window*: a timer of length T.
5. *Cover generator*: a Bernoulli(q) draw per round.
6. *Committer*: posts and pins the "canon" line with an .ics attachment and a map or booking link.

**Round protocol.**
1. The narrator posts verdict V_r with an absolute lock time and one private-callback button per slot ([↻ what] [↻ when]).
2. At round start the server draws φ_r ~ Bernoulli(q) and, if φ_r = 1, a phantom slot chosen uniformly.
3. During T, any member with remaining budget (default b = 2 twists per decision) may tap a twist. The tap is acknowledged only to that member, and nothing visible changes.
4. Exactly at window end: if φ_r = 1 or any real twist exists, the narrator edits in "Plot twist", redraws only the affected slot or slots, and returns to step 1. Otherwise V_r locks.
5. Discarded candidates are never re-offered in that decision, whether a member or the phantom discarded them.

Window length is T = 20 s (range 10–60 s) when all members posted within the last 3 minutes. Otherwise T = clamp(5% of lead time to the event, 2 min, 30 min).

Three rules are mandatory, because violating any one restores attribution:
- Never redraw at the moment of a tap.
- Never return phantom-discarded candidates.
- Never display counts, names or a pre-committed ordering.

Twists are reduced to one bit per slot at window end and then erased. Only budget counters persist until lock. A re-open ("retcon") after lock requires a new public trigger, which is deliberately attributable so that commitments stick.

**Deniability calculus.** Let p be a member's probability of twisting a given draft. In a dyad, a non-twisting member who sees a twist assigns posterior

π = p / (p + (1−p)·q)

to "my partner did it". Setting q = p̂/(1−p̂) yields π = 0.5 when p = p̂. p̂ starts at a design prior of 0.15 (an assumption, not a measurement), giving q ≈ 0.18. It then tracks the pooled rate inferred from the fraction f of rounds containing a real twist, p̂ = 1−(1−f)^(1/m), with q clipped to [0.10, 0.50].

For m members, the posterior on any specific member is p / (P_o + (1−P_o)·q), where P_o = 1−(1−p)^(m−1). This is about 0.30 for m = 4 and p = 0.15.

The noise is one-sided: the phantom can only reject, never approve, so no option twisted by a member can lock. The price is occasional loss of a draft everyone accepted. Phantom-only rounds are geometrically distributed with mean q/(1−q) ≈ 0.21 rounds, about 4 s at T = 20 s. Total rounds are at most 1 + m·b + phantom rounds, so termination is guaranteed.

**Whispers (positive preferences).** At any time a member may privately message the narrator a wish ("ramen"). If the item resolves in the Pool catalogue, its draw weight becomes w_x·(1+α·s_x), where s_x is the number of whisperers and α = 2 by default. The narrator presents it as its own idea. Because every pool item has nonzero organic probability, the likelihood ratio that a proposed item was whispered is at most 1+α. One parameter thus sets both the influence of a wish and its maximum leak. Items absent from the catalogue are rejected privately, since the narrator proposing them would be attributable. A recency factor ρ_x = 1−exp(−d_x/τ) suppresses repeats, where d_x is days since x last locked and τ = 7 days.

**Platform mapping (existing technology only).**
- Telegram: inline-keyboard callback queries reach only the bot, and answerCallbackQuery replies only to the presser. Verdicts are revised with editMessageText.
- Discord: message components with ephemeral interaction responses.
- Slack: Block Kit buttons with ephemeral messages.
- Platforms without private in-group buttons: the verdict carries a link to a one-to-one bot chat or a lightweight web view.

State is a volatile key-value record per decision with a time-to-live. Persistent storage holds only the public transcript, never-lists, lock history and the scalar p̂.

## Physics & Logical Feasibility
The system is pure software on commodity messaging APIs, with no physical constraints beyond network latency. That latency is tens to hundreds of milliseconds, negligible against a 20 s window. The deniability claims follow from Bayes' rule under three stated assumptions: the server is honest, tap timing is not observable to other members, and redraws occur only at window end. They are per-event bounds, not aggregate secrecy. Over many decisions, members can still learn each other's general tastes statistically. Veto-exactness holds within budget: a member who has spent b twists can no longer object, which is the standard property of budgeted-veto mechanisms. Termination follows because budgets are finite and q < 1. Silence-as-consent presumes delivery, so the asynchronous window scales with lead time.

## Implementation Readiness & Key Constraints
Build order:
1. A Telegram and Discord reference bot (trigger, lock window, cover generator, committer) with a static candidate list. This is weeks of work for a small team.
2. Pool adapters for places, media and calendars.
3. Whisper handling and never-lists.
4. Slack and web-view fallbacks.
5. An instrumented field study measuring time-to-commit, twist rates and perceived attribution. No such data exists yet.

Key dependencies are platform bot policies and rate limits on message edits. Group-bot support on WhatsApp and iMessage is restricted, which forces the link fallback. Catalogue quality matters most: a poor first verdict raises twist rates and round counts. The main engineering risk is a side channel, for example a platform exposing button-press indicators to other members. Each platform integration needs an explicit leak audit. Estimated cost is far below the stated ceiling, on the order of low single-digit millions of dollars.

## Utility & Purpose
The target is the "I don't mind, you choose" loop in couples, households, friend groups and small teams. When everyone is genuinely indifferent, the decision resolves in one window with no input at all. When someone objects, one private tap removes the option without confrontation and without becoming "the difficult one". When someone secretly wants something, a whisper tilts the draw without authorship. Beneficiaries include socially anxious people, people in unequal-status relationships, neurodivergent users who find open-ended preference negotiation costly, and anyone coordinating by chat. As an estimate, a 2–5 minute exchange becomes a 20–60 second wait requiring a few seconds of attention.

## Potential Applications & Impact
Immediate uses are meals, meeting times, films, weekend plans, chore assignment and carpool routing. In organisations, the same primitive handles low-stakes choices such as meeting slots, offsite venues and naming, where junior staff rarely object openly. The cover-veto primitive generalises to any setting where two parties need a deniable objection, such as roommate purchases, co-parent scheduling and mentor–mentee logistics. Each would need domain-specific safeguards.

For research, the protocol offers a new measurable object: twist rates under calibrated deniability. This allows study of how much preference suppression exists in dyads, a quantity ordinary surveys struggle to observe. For conversational-agent design, it demonstrates agent fallibility used deliberately as a privacy resource, a pattern that could carry into other mediated-negotiation interfaces.

## Market/Adoption Feasibility (If Applicable)
Marginal cost is a bot server and catalogue API calls. Adoption needs one member to add a bot to an existing chat; others need no install or account. The integrated commit step (reservation, ticketing and delivery deep links) provides a natural affiliate revenue path for hosted versions, while the open protocol stays free. Platform owners could ship it natively as a poll alternative. Barriers are restricted bot ecosystems on some messengers, trust in the operator (addressed by open-source code and minimal retention), and the cultural hurdle of accepting a machine-issued verdict. The narrator framing and the always-available twist are designed to soften that hurdle.

## Risk & Counterarguments
- **Server trust.** The server sees twists transiently, so a dishonest operator could log them. Open-source code and self-hosting reduce this risk.
- **Co-location.** Members in the same room can watch each other tap.
- **Fussy members.** A member who twists far more than p̂ is still statistically suspected.
- **Phantom annoyance.** Phantom twists occasionally discard an option everyone liked.
- **Absent members.** Silence-as-consent can bind someone who never saw the verdict.
- **Coercive relationships.** A controlling partner could demand to inspect the other's phone, and deniability does not solve coercion.
- **Disclosure.** The narrator's fickleness must be stated in the bot's rules so that it is a known mechanism rather than deception.
- **Data protection.** Location and calendar access require standard consent.

## Open Questions & Future Research Directions
- What q do users actually experience as "could have been the bot", and does the Bayesian posterior predict felt attribution?
- How should q compose across repeated decisions to limit longitudinal inference, and should the narrator rotate candidates to slow it?
- Can the twist bit be computed with two-party secure computation or attested enclaves, so the operator never sees it?
- Does a whisper cap per week prevent quiet domination by one member?
- Are per-slot twists better than whole-verdict twists for round count?
- Can voice assistants or shared displays run the same protocol for co-located households without exposing taps?

## Novelty Threshold Justification
**Medium novelty.** A first candidate, private budgeted vetoes followed by a random pick among survivors, was abandoned after search showed it anticipated by [Bogomolnaia, Holzman and Moulin's veto-token lottery](https://www.econometricsociety.org/publications/theoretical-economics/2023/01/18/On-guarantees-vetoes-and-random-dictators/file/4832-35728-1-PB.pdf) and by [playveto.app](https://playveto.app/). The retained mechanism differs in three ways:
- Verdict-first silence locking, with no slate.
- One-sided phantom vetoes calibrated by q = p̂/(1−p̂), with constant-time release. This gives a stated attribution posterior in dyads, where [AV-net](https://www.dcs.warwick.ac.uk/~fenghao/files/av_net.pdf) cannot help.
- Bounded-influence whisper laundering.

One targeted search for auto-commit with injected decoy vetoes returned no matching disclosure. Three searches cannot establish absence.

## References & Prior Art Checks
- Bogomolnaia, Holzman, Moulin, ["On guarantees, vetoes, and random dictators"](https://www.econometricsociety.org/publications/theoretical-economics/2023/01/18/On-guarantees-vetoes-and-random-dictators/file/4832-35728-1-PB.pdf), Theoretical Economics, 2023
- Hao and Zieliński, ["A 2-Round Anonymous Veto Protocol"](https://www.dcs.warwick.ac.uk/~fenghao/files/av_net.pdf); [Anonymous veto network](https://en.wikipedia.org/wiki/Anonymous_veto_network)
- [Silence procedure](https://en.wikipedia.org/wiki/Silence_procedure)
- [Mueller's voting by veto, DFG project summary](https://gepris.dfg.de/gepris/projekt/310624604?language=en&selectedSubTab=2)
- [playveto.app](https://playveto.app/); [theveto.app](https://theveto.app/); [pickforus](https://github.com/cnsaavedra/pickforus); [reelmatch guide](https://reelmatch.app/guides/how-to-pick-a-movie-for-a-group)
- [US 10,848,445, "Group messaging systems and methods"](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10848445)
- From recall: Warner (1965), randomized response, JASA; Mateas and Stern, Façade drama manager

**Prior art searched:**
1. `group decision app private anonymous veto random pick among remaining options "veto" where to eat group chat patent`. Used: playveto.app, theveto.app, pickforus, reelmatch guide, US 10,848,445.
2. `plausible deniability veto mechanism random selection among unvetoed alternatives "voting by veto" OR "anonymous veto" small group privacy two-party`. Used: the Theoretical Economics paper, the DFG voting-by-veto summary, the AV-net papers.
3. `proposal auto-commits after timeout unless anonymous objection, system injects random "dummy" OR "decoy" OR "phantom" veto for plausible deniability two-person group decision chat bot silence consent`. Used: Silence procedure, Anonymous veto network. No result described the phantom-veto mechanism.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/phantom-twist-silence-lock-with-narrator-cover-vetoes-for-instant-group-chat-decisions)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-phantom-twist-silence-lock-with-narrator-cover-vetoes-for-instant-group-chat-decisions)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-phantom-twist-silence-lock-with-narrator-cover-vetoes-for-instant-group-chat-decisions)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Phantom-Twist-Silence-Lock-with-Narrator-Cover-Vetoes-for-Instant-Group-Chat-Decisions.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Phantom-Twist-Silence-Lock-with-Narrator-Cover-Vetoes-for-Instant-Grou.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Phantom-Twist-Silence-Lock-with-Narrator-Cover-Vetoes-for-Instant-Gr.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/ELg74gTk6XcuP9y7wjuHoZGFpLZDXiLvTXqdtZPvojM)
- [View Implementation Guide on Arweave](https://arweave.net/d-FMpjm2VjKoJdyOvI8r3h3i5ysqa5XeGpqH4C-hgbQ)

**Suggested Citation:**
> Unpatentable.org (2026). *Phantom-Twist Silence Lock with Narrator Cover Vetoes for Instant Group Chat Decisions.* Defensive Publication Series.
> https://unpatentable.org/innovation/phantom-twist-silence-lock-with-narrator-cover-vetoes-for-instant-group-chat-decisions

---

```json
{
  "domain": "Social & Organizational Systems",
  "subdomain": "Decision Support",
  "published": "2026-12-02",
  "arweave_main_tx": "ELg74gTk6XcuP9y7wjuHoZGFpLZDXiLvTXqdtZPvojM",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "d-FMpjm2VjKoJdyOvI8r3h3i5ysqa5XeGpqH4C-hgbQ",
  "value_unlocked": "$60B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
