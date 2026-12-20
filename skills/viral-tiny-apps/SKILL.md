---
name: viral-tiny-apps
description: Design, audit and launch tiny web apps built to spread on X (verdict calculators, roast tools, country-vs-country quizzes, daily puzzles, one-sentence-rule toys). Use when the user wants a viral app idea, a critique of an app concept or its launch post, launch-tweet wording, or a plan for what to do with a traffic spike (retention, monetisation, hosting cost). Backed by a research knowledge base of 18 viral tiny apps and 16 psychological principles.
---

# Viral Tiny Apps

Use this skill to make, judge or launch a small app whose output people post by themselves. The evidence base is bundled with this skill:

`references/viral-tiny-apps-psychology.md` — the **knowledge base** (18 apps, 16 principles, launch-post metrics, retention and money reality check). Paths in this file are relative to the folder that holds this `SKILL.md`.

`references/audit-scorecard.md` — the scoring sheet and output template for Audit mode.

## How to use the knowledge base

- Do not load the whole file by default. Run `grep -n "^#" references/viral-tiny-apps-psychology.md` to get the section map, then read only the sections the mode needs (see "Section map").
- Cite the app and the section when you rely on a fact ("Smartest Country, §2.2"). Do not state a number that is not in the file.
- Keep the evidence labels. The file marks each figure **P** (primary, X API), **S** (secondary, press), **SR** (self-reported). Say "self-reported" when you repeat an SR figure.
- The sample is small (12 launch posts, 2023–2026, 18 apps) and the ratios are correlations. Say "in this sample", not "always".
- Data is as of 20 Dec 2026. For anything newer, say the file does not cover it.

## Pick a mode

| The user says… | Mode |
|---|---|
| "Give me an app idea", "what should I build to go viral" | **Ideate** |
| "Here is my idea / app / landing page — will it spread?" | **Audit** |
| "Write the launch tweet", "how do I post this" | **Launch post** |
| "It's taking off", "what now", "how do I make money from this", "will it die in 3 days" | **Spike plan** |

If the input mixes modes, run them in this order: Audit → Launch post → Spike plan. If the user gives nothing to work from, Ideate. State the mode in the first line of your reply.

## The engine in six lines (from §1)

A tiny app spreads when **the thing it produces is a social object the user wants to post.** In order:

1. A rule that fits in one sentence.
2. Zero or near-zero friction. No signup, payoff in under 10 seconds.
3. The user is the subject of the output (a verdict, score, roast, team, receipt).
4. The output is a screenshot-sized artifact with a built-in social frame.
5. A reason for other people to answer (rivalry, comparison or a dare).
6. Visible popularity (strain, live counts, the maker's own bill).

The engine makes a **spike**. It only survives day 3 with a **daily shared puzzle**, a **paid gate or funnel at the moment of peak attention**, or a **utility people return to** (§1, §5).

## Mode: Ideate

1. Read §1, §2.1 (table) and the principles in §3 closest to the user's niche. Ask at most one question (audience or niche). If the user does not answer, assume a general X audience and say so.
2. Produce 5 concepts. Each one has:
   - **Rule** — one sentence, 30 words or fewer, written as it would appear in the post.
   - **Subject** — what the output says about the user ("me, ranked").
   - **Artifact** — what they screenshot.
   - **Answer trigger** — why a second person must run it (rivalry, comparison or dare).
   - **Return loop** — daily puzzle, paid gate, funnel, or "none, it is a spike".
3. Drop every concept that fails a gate in "Hard gates" below. Say which gate killed it.
4. Rank the survivors. For the top 2, give: the launch-post wording, the cheapest build (hours, not weeks), the hosting-cost risk, and the **smallest real test** (for example: post to the existing audience, success = quotes per 100 likes above 20 within 24 hours).
5. Say plainly if no concept is strong. Do not pad the list.

## Mode: Audit

Read `references/audit-scorecard.md` and follow it. Short version:

1. Restate the app in one sentence the way a stranger would. If you cannot, that is the first finding.
2. Run the six engine gates (pass / fail), then score the 16 principles (0–2).
3. Classify the share engine: **quote** ("my result"), **repost** ("look at this"), or **reply-only** (score replies that stay under the post). Reply-only is a warning (Rob Hallam's post: 354 replies, 17 reposts).
4. Check genre fatigue (§4.8) and the retention and monetisation lens (§5).
5. Verdict: **Ship**, **Fix first** (list the 1–3 changes that move the score most), or **Kill**. Name the closest comparable apps from §2 and what happened to them.

## Mode: Launch post

Read §4 (all of it) and §3.13. Rules that held in the sample:

- **The post carries the whole mechanic.** Nado's text-only post made 37M impressions. Media did not decide results; a self-explaining rule did (§4.3).
- **Design for quotes, not replies.** If the output is "my result", people quote. If the output is a bare score, people reply and the post stays in the thread (§4.5). Ask for the result to be posted ("pls share your results" — Jungkook builder, 1.80% like rate).
- **Give a benchmark or a dare.** "Naval got 79%. I got 44%." "Good luck 👹" (§3.10).
- **Put the link in the main post** unless you have a reason not to. Dan and Nado did; Rob did not. This is a comparison, not a controlled test (§4.4).
- **Do not copy the genre template verbatim.** "I made a website where…" was parodied the day before Last Country (§4.8).
- **Be present for the first hours.** Fix bugs in public and post numbers as they happen; the fix replies reached 150K–477K impressions (§3.12, §4.7).
- **A small first post can still win** if the output carries the spread (Wordware: 219K impressions, 74 quotes per 100 likes).

Deliver:

1. **3 variants** of the main post, each tagged with the engine it targets (quote / repost / bookmark). Under 280 characters unless the user's account allows more.
2. **One self-reply plan**: what goes in it (not the link, unless the user insists) and when.
3. **Three follow-up posts** to schedule against events: first bug fix, a milestone number, cost or strain.
4. **Pre-flight check**: link works, no signup, result page works on mobile, share artifact reads without the app, hosting holds 100x traffic.

Never invent traffic numbers, user counts or celebrity scores for the post. Use only real, current numbers from the user's own app.

## Mode: Spike plan

Read §5 and §3.12. Facts to use:

- Attention converts badly on its own. 1M visitors, a 99% bounce rate and 18-second sessions gave ~$200 in sales; 15M impressions paid $444.10 of X payout (§2.2, §5.2).
- What did make money: a paywall at the peak (Wordware, $2.99 unlock, self-reported), a funnel to a main product, sponsor slots, a utility people search for (§5.2, §5.4).
- Hosting costs scale with the spike: $250–$300 a day for Smartest Country (§5.5).

Deliver a plan with:

1. **Which return mechanism** fits the app: daily shared puzzle, endless sandbox, utility, paid unlock, or funnel. If none fits, say "this is a spike; monetise it in the first 48 hours or accept it as reach".
2. **Where the gate or call to action sits**: after the verdict is shown (payoff first, paywall second). A visible call to action on the result page; Dan's app had none (§2.2).
3. **What to measure**: bounce, session length, quotes per 100 likes, clicks on the call to action.
4. **Cost cap**: expected cost per 1,000 plays, caching or static hosting, a kill switch.
5. **The next post**: the maker narrative and the costs are content (§3.12, §3.14).

Treat crypto-coin links (present in three places in the file) as unverified and not an endorsement. Do not suggest them.

## Hard gates (Ideate and Audit)

Fail any one and the concept needs a rewrite:

| Gate | Test |
|---|---|
| G1 One-sentence rule | A stranger can repeat the mechanic after one read, 30 words or fewer. |
| G2 Friction | Payoff within 10 seconds, no signup. A login is allowed only when the output is far more personal (Receiptify). |
| G3 Subject | The output is about *me* (or my team). A generic result fails. |
| G4 Artifact | The result is screenshot-sized and makes sense without the app. |
| G5 Answer trigger | Seeing someone's result makes a second person want their own (rivalry, comparison or dare). |
| G6 Not a saturated genre | Not a country-vs-country quiz, percentile calculator or "I made a website where…" repeat, unless the mechanic is new (§4.8: the clone got 0.08% of the original's reach). |

Two more checks, which warn but do not kill: **G7 after-spike plan** (§5.4) and **G8 cost of the spike** (§5.5).

## Section map

| Need | Read |
|---|---|
| Why apps spread, the six-step engine | §1 |
| A comparable app, its post wording and numbers | §2.1 table, then the app in §2.2 (batch 1) or §2.3 (batch 2) |
| A principle: mechanism, evidence, weakness | §3.1–§3.16 (one `###` heading each) |
| Post design, ratios, link placement, clones | §4.1–§4.8 |
| What retains, what dies, how money showed up | §5.1–§5.5 |
| What is verified and what is not | §6 |

Principles at a glance: 3.1 identity verdict · 3.2 social comparison · 3.3 playful roast · 3.4 tribal/national rivalry · 3.5 shareable artifact · 3.6 zero friction · 3.7 curiosity gap and absurdity · 3.8 daily ritual and streaks · 3.9 collective contribution · 3.10 dare · 3.11 fandom · 3.12 public co-creation and visible strain · 3.13 one-sentence rule and genre borrowing · 3.14 maker narrative · 3.15 trust and privacy · 3.16 event hooks.

## Anti-patterns

- **Reply-bait.** A bare score invites replies and keeps the post in its own thread. Build an artifact people quote.
- **Genre fatigue.** The second app in the same genre got about a tenth of the first's reach; a verbatim clone got 0.08%.
- **One-use calculator.** A single reveal has no return reason. Expect a 99% bounce rate.
- **Soft question, soft reach.** "Who earns like me?" got a tenth of "am I behind in life?". A mild curiosity does not carry a post.
- **Link buried, rule buried.** If the post needs a demo to be understood, it fails G1.
- **Signup before payoff.** Kills the impulse click.
- **Cruelty.** A roast has to stay playful. Do not design outputs that insult a person's body, health or identity, or that expose personal data about someone who did not run the tool.
- **Free spike, no plan.** A free spike with no revenue is a cost (§5.5).
- **Treating SR numbers as fact.** Say "self-reported".

## Reply format

Lead with the answer (the verdict, the best concept, the best post variant). Then the reasoning, with section citations. Keep it short. Challenge weak assumptions directly and push toward the smallest real test.
