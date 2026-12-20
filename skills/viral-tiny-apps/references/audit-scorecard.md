# Audit scorecard

Used by Audit mode in `SKILL.md`. Evidence is in `viral-tiny-apps-psychology.md` (same folder). Section numbers below refer to that file.

## Step 1: Inputs

Collect what the user has: the one-line pitch, the app URL or description, the draft launch post, the account size, and the monetisation idea. Work with what exists. List what is missing as a finding; do not stall.

## Step 2: Engine gates (pass / fail)

| Gate | Pass when | Source |
|---|---|---|
| G1 One-sentence rule | 30 words or fewer; a stranger can repeat the mechanic | §1, §3.13 |
| G2 Friction | Payoff in under 10 seconds; no signup | §3.6 |
| G3 Subject | The output is about the user or their team | §3.1 |
| G4 Artifact | Screenshot-sized and clear without the app | §3.5 |
| G5 Answer trigger | A second person wants their own result | §3.4, §3.10 |
| G6 Not saturated | The genre is not already in its fatigue phase | §4.8 |

Any fail → the verdict cannot be "Ship".

## Step 3: Principle score

Score each 0 (absent), 1 (present, weak), 2 (present, strong). Question to ask, then the weakness to look for.

| § | Principle | Ask | Watch for |
|---|---|---|---|
| 3.1 | Identity verdict | Is the output a number or label about me? | One-use verdicts do not return |
| 3.2 | Social comparison | Does it touch a real private worry, with relief or a laugh in the payoff? | Mild curiosity gets ~10% of the reach |
| 3.3 | Playful roast | Is it funny to post about myself? Can it run on a famous person for free content? | Must stay playful, not a grade on the person |
| 3.4 | Tribal / national rivalry | Is there a ready-made team? | Saturated in Dec 2026 |
| 3.5 | Shareable artifact | Does it flatter or amuse the poster, with a built-in invitation? | Needs the app to be understood |
| 3.6 | Zero friction | Result in seconds, no account? | Login only if the output is far more personal |
| 3.7 | Curiosity gap / absurdity | Can the reader not picture the result without trying? | Needs a progress number to compare |
| 3.8 | Daily ritual / streaks | Same puzzle for everyone, a reason to return tomorrow? | One-off calculators do not return |
| 3.9 | Collective contribution | Does my action join a crowd result with a live board? | Board looks empty at launch |
| 3.10 | Dare / challenge | Is there a target to beat? | No benchmark, no score replies |
| 3.11 | Fandom | Is there a fandom with a share reflex and a date? | Event tools expire (§3.16) |
| 3.12 | Public co-creation / strain | Will the maker post fixes, numbers and costs? | Strain is only proof if people really come |
| 3.13 | One-sentence rule / genre | Familiar format, one sentence? | Template becomes parody |
| 3.14 | Maker narrative | Is there a small-build, big-result story? | Helps the maker's post, not repeat use |
| 3.15 | Trust / privacy | Does it say answers stay on the device, where that matters? | More for utilities than games |
| 3.16 | Event hook | Is there a date that explains "why now"? | Built-in expiry |

A strong concept scores 2 on at least three of 3.1, 3.2, 3.3, 3.4, 3.5, 3.10, and no more than two 0s among 3.1–3.6. This is a heuristic from 18 apps, not a validated model. Say so.

## Step 4: Share-engine classification

| Pattern | Looks like | Evidence |
|---|---|---|
| Quote engine | "my result": roast, percentile, ranking | Wordware 74, Nado 34, Dan 29 quotes per 100 likes |
| Repost engine | "look at this": absurd game, fandom toy | Password Game 16, Jungkook 26 reposts per 100 likes |
| Bookmark engine | "try later / need this" | Nado 1.96, Dan 1.58 bookmarks per like |
| Reply-only | bare scores | Rob Hallam: 354 replies, 17 reposts |
| Business story | quote-light, repost-light | Cursor Directory: 1 quote per 100 likes |

Name which engine the app is built for and whether the launch post and the artifact match it.

## Step 5: Retention and monetisation lens (§5)

| Return mechanism | Present? | Comparable |
|---|---|---|
| Daily shared puzzle / streak | | Wordle, Last Country, Contexto |
| Endless sandbox | | Infinite Craft |
| Utility with its own demand | | Cursor Directory, JellyKit |
| Paid unlock at the verdict | | Wordware ($2.99, self-reported) |
| Funnel to a main product | | Wordware, Rob Hallam → SuperX |
| Sponsor slots | | fly.pieter.com, Cursor Directory |
| None | | youaredoingokay: 1M visitors, ~$200 of sales |

If the row is "None", the verdict must say "spike only".

Cost: estimate hosting for 100x expected traffic (Smartest Country: $250–$300 a day).

## Step 6: Output template

```
**Verdict: Ship / Fix first / Kill** — <one sentence why>

**App in one sentence (as a stranger):** …
**Gates:** G1 ✔/✘ · G2 … · G6 …
**Engine:** quote / repost / reply-only — <does the post match?>
**Strongest principles:** 3.x (2), 3.y (2)
**Weakest / missing:** 3.x (0) — <what it costs>
**Closest comparables:** <app, what happened, §>
**Retention and money:** <mechanism or "spike only"> · <cost risk>
**Fix first (max 3, ordered by effect):**
1. …
**Smallest real test:** <what to post, to whom, success threshold, time limit>
**Not verified:** <anything that rests on self-reported or missing data>
```
