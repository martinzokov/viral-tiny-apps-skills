# Viral Tiny Apps: The Psychology and Mechanics

*Compiled 20 Dec 2026 (UK time). 18 apps across two batches, with the mechanic, launch wording, verified numbers and source type for each. All X metrics come from the X API unless marked otherwise. Nothing in this file is invented; where a number is secondary or self-reported it is labelled.*

---

## 1. Core thesis: how the viral engine works

A tiny app goes viral when the **thing it produces is a social object that the user wants to post.** The app is the cheap part. The distribution is the output it hands back to each user.

Across 18 apps the same engine appears, in this order:

1. **A rule that fits in one sentence.** The launch post carries the whole mechanic ("matched with a random stranger… 5 questions… every answer counts towards your country's ranking"). Nobody needs a demo.
2. **Zero or near-zero friction.** No signup, a payoff in under 10 seconds. The few exceptions (Receiptify, How Bad Is Your Spotify) need a Spotify login, and they are justified because the result is extremely personal.
3. **The user is the subject of the output.** A verdict, score, percentile, roast, receipt or side-picked team: "me, ranked." This converts private curiosity into a reason to post.
4. **The output is a screenshot-sized artifact with a built-in social frame.** Wordle's emoji grid, a roast card, a percentile, a country leaderboard, a receipt. The post says "this is who I am / how I did" without needing explanation.
5. **A reason for other people to answer.** Rivalry (countries, fanbases), comparison (income, taste, slop score), or a dare (how far in the Password Game?). Each share creates a new audience that now wants its own result.
6. **Visible popularity.** Servers melting, "10,000+ online at peak", "1M matches in under a day", creators posting their own hosting bill. Strain becomes social proof and the creator's next post.

The engine produces spikes unless one of three things is added: a **daily cadence or shared puzzle** (Wordle, Contexto, Last Country), a **monetisable gate or funnel** attached to the moment of peak attention (Wordware's paid unlock, a funnel to a main product), or a **utility** people return to without the novelty (Cursor Directory, JellyKit). One-off calculators monetise poorly: Dan Kulkov's youaredoingokay had 1M visitors, a 99% bounce rate and ~$200 of sales for an unnamed app.

Three structural facts from the larger sample:

- **Quote-heavy posts are about "my result." Repost-heavy posts are about "look at this."** Wordware's launch post had 74 quotes per 100 likes (a chain of roast screenshots). The Password Game's had 4 quotes and 16 reposts per 100 likes.
- **A launch post does not need to be large to seed a huge wave.** Wordware's was 219K impressions; the roast artifacts did the rest.
- **Clones capture a fraction of the reach.** A near-verbatim fanbase version of Smartest Country got 30K impressions against the original's 37M (0.08%).

---

## 2. Case studies

### 2.1 Summary comparison table

*Impressions, likes etc. are for the launch post unless stated. "Quote/like" is quotes per 100 likes. Source: P = primary (X API or creator), S = secondary (press, Wikipedia, reporting), SR = self-reported by the creator.*

| # | App | Batch | Date | Hook (post wording, abridged) | Impressions | Likes | Quote/like | Source | What it is |
|---|---|---|---|---|---|---|---|---|---|
| 1 | slop detector (superx.so/twitter-roast), Rob Hallam | 1 | 20 Sep 2026 | "I turned Jev into a slop detector for your own posts. Naval got 79%. I got 44%. Free, no signup" | 187,716 | 728 | 20 | P | Slop score for an X handle's last 40 posts |
| 2 | youaredoingokay.com, Dan Kulkov | 1 | 15 Dec 2026 | "too often i ask myself 'am i behind in life?' so i built…" | 14,978,535 | 12,860 | 29 | P | Income/height/BMI/relationship percentile, local and worldwide |
| 3 | salarytwin.com, Dan Kulkov | 1 | 17 Dec 2026 | "'who earns like me?' find your twin on…" | 1,424,598 | 1,043 | 9 | P | Matches your pay to other jobs/countries |
| 4 | smartestcountry.com, Nado | 1 | 18 Dec 2026 | "I made a website where you get matched with a random stranger somewhere in the world and you both answer 5 general knowledge questions. Every answer counts towards your country's ranking." | 37,180,229 | 54,527 | 34 | P | Random-stranger 5-question quiz feeding a country ranking |
| 5 | Last Country (lastcountry.pages.dev), Divikkk | 1 | 14 Dec 2026 | "i made a website where the whole world votes one country out of the map every day." | 68,900,885 | 57,557 | 16 | P | Daily world vote that removes a country from the map |
| 6 | fly.pieter.com, Pieter Levels | 1 | 22 Feb 2025 | "I've never ever made a game before and just made my own flight simulator 100% with Cursor in I'd say 3 hours" | 1,098,380 | 4,307 | 2 | P | Multiplayer browser flight game with ad slots |
| 7 | JellyKit (jellykit.site), Abhinav Jha | 1 | Dec 2026 | Launch tweet not located | n/a (see below) | n/a | n/a | S / SR | 552 free in-browser tools |
| 8 | TwoStrangers, Advay | 1 | Dec 2026 | "25 million people have used a website i made 10 days ago just to talk to strangers." | 116,163 | 385 | 6 | P (post) / SR (claim) | Anonymous 1:1 stranger chat |
| 9 | Wordle, Josh Wardle | 2 | Oct 2021 (viral Dec 2021–Jan 2022) | n/a | n/a | n/a | n/a | S | Daily five-letter word with emoji share grid |
| 10 | Infinite Craft, Neal Agarwal | 2 | 31 Jan 2024 | "The first version of Infinite Craft, an endless crafting game, is out now!" | 21,206,364 | 38,230 | 20 | P | Combine elements; an LLM invents the result |
| 11 | The Password Game, Neal Agarwal | 2 | 27 Jun 2023 | "The password game is out now! Good luck 👹" | 7,201,355 | 61,220 | 4 | P | Password with absurdly escalating rules |
| 12 | Receiptify, Michelle Liu | 2 | 2021 (press wave Jun 2021) | n/a | n/a | n/a | n/a | S | Your top Spotify tracks as a receipt |
| 13 | How Bad Is Your Spotify? (Judge My Spotify), Matt Daniels / The Pudding | 2 | 2020 | n/a | n/a | n/a | n/a | S | Snarky bot that roasts your music library |
| 14 | Wordware Twitter personality/roast agent, Filip Kozera | 2 | 29 Jul 2024 | "Can one build an AI agent that analyzes someone's personality? We did it!" | 219,236 | 380 | 74 | P (post) / S, SR (traffic) | Reads an X account and roasts/analyses it |
| 15 | Globle and Contexto (genre entry) | 2 | 2022 | n/a | n/a | n/a | n/a | S (creator interviews) | Wordle-style daily games |
| 16 | Cursor Directory, Pontus Abrahamsson | 2 | 2025 (story post 12 Sep 2025) | "…a 3-hour hack that now makes $35k/month." | 495,822 | 1,745 | 1 | P (post) / SR (revenue) | Directory of Cursor rules and MCPs |
| 17 | Jungkook ice-cream builder, @kooterest | 2 | 30 Aug 2025 | "to celebrate jungkook's birthday, i made a website where you can build your own jungkook ice cream <3 pls share your results!" | 631,859 | 11,389 | 27 | P | Fan builder with an explicit share request |
| 18 | Clone wave (fanbase quiz and Last Country follow-ons) | 2 | 15–20 Dec 2026 | "I made a game where you get matched with a random stranger from another fanbase…" | 30,142 | 89 | 12 | P | Football-fanbase copy of Smartest Country |

Reach relative to followers, where the account size is known (current follower counts, so approximate for older posts): Last Country 6,277 impressions per follower, Smartest Country 2,502, youaredoingokay 275, Salary Twin 26, Rob's slop detector 3.

### 2.2 Batch 1

**1. Slop detector, Rob Hallam (@robj3d3, 74,672 followers), https://superx.so/twitter-roast**
- **Post (20 Sep 2026, 21:30 UTC):** 187,716 impressions, 728 likes, 354 replies, 145 quotes, 17 reposts, 319 bookmarks. A 35-second video. The link was in his first self-reply, not the post.
- **Mechanic:** type a handle. Jev (TypeSafe AI's developer platform) reads the last 40 posts and sorts each into Read, Skim or Pass. The score is the share worth skipping, shown on a five-wedge dial from "We're so back" to "It's over". No login.
- **Why people tried it:** a famous benchmark (Naval 79%), his own score (44%), a dare ("see if you beat my 44%") and "free, no signup".
- **Why it capped out:** one of at least four Jev demos he posted in four days, which drew 174K to 346K impressions each. Replies were scores (354 replies against 17 reposts), so it stayed inside his own audience. The page is a demo for Jev and a funnel to SuperX, his paid analytics product. Conversions not verified.

**2. youaredoingokay.com, Dan Kulkov (@DanKulkov, 54,480 followers)**
- **Post (15 Dec 2026):** 14,978,535 impressions, 12,860 likes, 3,722 quotes, 994 reposts, 653 replies, 20,324 bookmarks.
- **Mechanic:** enter country, age, sex, income, height, weight, relationship status. Returns percentiles nationally and worldwide, plus a "what if you lived elsewhere" country table. The page says answers stay on your device. No signup.
- **Dan's own results post:** "1M website visitors, 13M views on X, 10,000+ people online at peak, ~$200 sales for my app, good enough for 2 hours of vibe-coding". His analytics screenshot shows 1M visitors on 15–17 Dec, 99% bounce, 18-second sessions. His X payout screenshot shows $444.10 paid on 18 Dec (lifetime total $1,573.99); the screenshot does not say what the payout covered.
- **Why people tried it:** "am i behind in life?" is a private anxiety turned into a one-line question with an immediate answer.
- **Why they shared it:** the result is a personal, slightly painful number that people compare. Quote-to-like ratio 29%.
- **Why it capped out:** a one-use calculator with no return reason and no visible call to action.

**3. salarytwin.com, Dan Kulkov**
- **Post (17 Dec 2026):** 1,424,598 impressions, 1,043 likes, 95 quotes, 53 reposts, 47 replies, 1,071 bookmarks.
- **Mechanic:** pick a job, country and salary; see "salary twins" in other countries (for example Czechia 99.9% match) and a peers table. A share-results button.
- **Why it capped out:** the same mechanic and author as youaredoingokay, two days later, got about a tenth of the reach. The question is gentler, the result is less personal, and the feed was already full of country comparisons.

**4. smartestcountry.com, Nado (@SandblasterSzn, 14,861 followers)**
- **Post (18 Dec 2026):** 37,180,229 impressions, 54,527 likes, 18,622 quotes, 6,881 reposts, 2,355 replies, 106,711 bookmarks. Text only.
- **Mechanic:** matched with a random stranger, five general-knowledge questions, your result counts for your country's rating. A profile is optional ("free, takes 10 seconds"); stats save in the browser. Friend matches do not change ratings.
- **Why it worked:** the whole rule fits in the post; the country is your team; the results are public arguments. Replies include "You're losing to America (your country)" (660 likes) and "That's for touching our boats" (167 likes).
- **Traffic (Dexerto, secondary, quoting Nado and the site account):** over 1M matches in under a day, then "closing in on 3 million plays in just under 24hrs". Nado said upkeep would cost "roughly $250-$300 per day" and the servers were "literally throttling". A sports-trivia section followed.
- **Monetisation on the page:** an "advertise with us" line and a pump.fun coin address with the note that the site's creators did not make it. This is not an endorsement.

**5. Last Country, Divikkk (@divikkk1, 10,976 followers), lastcountry.pages.dev (now lastcountry.social)**
- **Post (14 Dec 2026, 12:26 UTC):** 68,900,885 impressions, 57,557 likes, 9,164 quotes, 4,923 reposts, 2,719 replies, 63,848 bookmarks.
- **Mechanic:** every day the world votes one country out of the map; a timed reveal, a day streak of correct guesses, and a "why people voted" thread.
- **Why it worked:** a daily ritual with a shared outcome, rivalry between countries, and a reason to return.
- **Self-reported:** 6.48M users, 66M+ views on the post. He added sponsor slots and a Buy Me a Coffee link; a search excerpt says he also made a pump.fun coin.

**6. fly.pieter.com, Pieter Levels (@levelsio)**
- **Launch post (22 Feb 2025):** 1,098,380 impressions, 4,307 likes, 2,104 bookmarks. A 168-second video.
- **Revenue post (3 Mar 2025):** 1,732,958 impressions. About 16,000 people flew that day, and revenue after 10 days was $38,360/month (blimp ad slots $38,000, 12 F-16s at $29.99 each).
- **Later (secondary):** an $87K MRR claim at day 17, then a June 2026 Promptway article saying his bio listed the game at "$0/m". I did not check his live bio.
- **Why it worked:** the maker story ("never made a game before… 3 hours… 100% with Cursor") and a free multiplayer toy people could drop into immediately.
- **Why it decayed (secondary):** the money was sponsor slots and one-time purchases, not subscriptions.

**7. JellyKit (jellykit.site), Abhinav Jha (@AbhinavXJ)**
- **The app:** 552 free browser tools (PDFs, images, data, code), no signup, files never leave your device. The page claims 4,000,000+ users and shows sponsor slots, with several advertisers listed and two slots open.
- **Reach (secondary):** News18/MYSY report a post with ~69M views and about $1,200 of X payout against $13K the month before without a viral post. I could not find that tweet's ID. A verified post on 2 Dec 2026 about a third-party coin got 1,159,199 impressions.
- **Own account (primary):** "i spent over a month posting about Jellykit multiple times a day before it took off".

**8. TwoStrangers, Advay (@imadvay, 24,190 followers)**
- **Claim post (14 Dec 2026):** 116,163 impressions, 385 likes. "25 million people have used a website i made 10 days ago." The 25M is self-reported and unverified. The post's modest reach suggests the traffic came from elsewhere.
- **Context:** anonymous one-to-one chat with no accounts. Later posts were about a fake Discord created by a former developer and an AI-training denial.

### 2.3 Batch 2

**9. Wordle, Josh Wardle (source: Wikipedia, secondary)**
- **Mechanic:** one five-letter puzzle a day, six guesses, colour-coded tiles, the same word for everyone in the world.
- **Growth:** about 90 players on 1 Nov 2021, over 300,000 by 2 Jan 2022, over 2 million a week later. 1.2M results were shared on Twitter between 1 and 13 Jan 2022. NYT acquired it on 31 Jan 2022 for a "low seven-figure sum".
- **Share format:** the emoji grid came from a group of friends in New Zealand who had made their own version; Wardle built it in.
- **Why it worked:** a shared daily puzzle (everyone has the same word), a spoiler-free emoji result, no signup, and a clear end to each day's play.
- **Exit:** Wardle said he was uncomfortable with the attention and unwilling to fight the clones.

**10. Infinite Craft, Neal Agarwal (@nealagarwal, 91,142 followers now), neal.fun/infinite-craft**
- **Launch post (31 Jan 2024):** "The first version of Infinite Craft, an endless crafting game, is out now!" with a 13-second video. 21,206,364 impressions, 38,230 likes, 7,742 quotes, 4,701 reposts, 3,177 replies, 29,992 bookmarks.
- **Mechanic:** combine two elements; if the pair is new, a language model (Llama 2, Mistral per Wikipedia) invents the result and an emoji, then it is cached. No goal.
- **Why it worked:** unpredictable results and "what happens if I combine X and Y" curiosity, with no failure state. Players built recipe databases and YouTubers speedran it.
- **Cost as content:** on 13 Feb 2024 he posted "i'm never going to financially recover from this" (515,793 impressions, 3,970 likes) about server costs. Per Wikipedia, citing Agarwal, over 300 million recipes were made a day. iOS and Android apps followed in April and May 2024.

**11. The Password Game, Neal Agarwal**
- **Launch post (27 Jun 2023):** "The password game is out now! Good luck 👹" 7,201,355 impressions, 61,220 likes, 2,455 quotes, 9,574 reposts, 1,908 replies, 12,472 bookmarks. Like-to-impression rate 0.85%, the second highest in the dataset.
- **Mechanic:** you write a password that must satisfy rules that grow stranger (Roman numerals multiplying, a GeoGuessr country, the best chess move, a Wordle answer).
- **Scale (Wikipedia citing Agarwal and Engadget):** the tweet was reposted over 11,000 times and the site had over 1M visits in the first day. Built in two months.
- **Follow-ups:** "I can't believe people are actually beating the password game" (802,024 impressions, 8,999 likes) and a Kitboga collaboration where scammers play it (1,201,151 impressions, 12,950 likes).
- **Why it worked:** a parody everyone recognises (annoying password rules), escalating absurdity, a dare, and a progress number to compare in the replies.
- **Monetisation:** none found.

**12. Receiptify, Michelle Liu (sources: creator site, press; secondary)**
- **Mechanic:** your top tracks over the last month, six months or all time, formatted as a store receipt. Inspired by @albumreceipts. Needs a Spotify login. The creator's own FAQ: it shows 10 tracks per period.
- **Reported (thefocus.news, secondary):** built in about 14 hours; "more than a million people used Receiptify within the first 24 hours after it launched" (the period the sentence refers to is ambiguous in the article); it spread in June 2021.
- **Why it worked:** taste as identity, a nostalgic and aesthetic object that is made to be photographed, and a near-instant result.

**13. How Bad Is Your Spotify? / Judge My Spotify, Matt Daniels (The Pudding) (Wikipedia and press headlines; secondary)**
- **Mechanic:** an internet bot that roasts your Spotify or Apple Music library.
- **Reported:** went viral in 2020 with users posting results on Twitter; the creator tweeted that it was "crashing, like a lot". The Verge and Mashable covered it. I found no verified traffic numbers.
- **Why it worked:** it is a roast, which lets users show off their own embarrassing taste as a joke.

**14. Wordware Twitter personality/roast agent, Filip Kozera (@kozerafilip, 8,003 followers) (primary post; traffic secondary or self-reported)**
- **Launch post (29 Jul 2024):** "Can one build an AI agent that analyzes someone's personality? We did it!" 219,236 impressions, 380 likes, 280 quotes, 56 reposts, 88 replies, 499 bookmarks. That is 74 quotes per 100 likes.
- **Mechanic:** submit an X handle; an LLM reads the tweets and writes strengths, weaknesses, a love-life guess and a roast. TechFlow reports the full analysis cost $2.99 to unlock.
- **Spread (Know Your Meme, secondary):** the first roast posts appeared the same day; one run on F1 driver Charles Leclerc got over 3,000 likes.
- **Traffic claims:** "in last 48hr we got 1,000,000 users" (his 2 Aug post, primary but self-reported). TechFlow: 4.26M users in 8 days. His newsletter: 7M people running agents in 10 days, 250K+ platform users, "$100k every 7 days" from the Twitter project, and the sentence "we can control the virality by toggling the paywall on and off".
- **The playbook, in his words:** build something viral on your own platform, then launch the main product at the peak and point people to it. Rob Hallam's slop detector and Jev follow the same pattern.

**15. Globle and Contexto (genre; creator interviews on hey.gg, secondary)**
- **Globle (Abe Train, 2022):** guess a mystery country; the "-ble" name was chosen to suggest Wordle. He posted it to r/webdev (no traction) and r/geography (immediate traction). I found no verified player numbers.
- **Contexto (Nildo Junior, Portuguese version Feb 2022):** a word-proximity daily game. He said the share-your-result feature was essential because that is how he discovered Semantle on Twitter, and that people play it at school and work and compare results.
- **Pattern:** each is "Wordle's mechanics with a new twist and a share result". Contexto's creator calls it the Wordle genre.

**16. Cursor Directory, Pontus Abrahamsson (@pontusab, 35,754 followers) (post primary, revenue self-reported)**
- **Post (12 Sep 2025):** 495,822 impressions, 1,745 likes, 1,585 bookmarks. Text: a "3-hour hack that now makes $35k/month".
- **Account (self-reported):** thousands of visitors within minutes of launch, 150K unique visitors a month, rising to 200K after adding an MCP page; all traffic organic; ad slots sold out within minutes of an X post with a payment link; he then added job listings, featured MCPs and profiles.
- **Difference from the others:** not a game or a verdict. A directory people search for and return to, monetised by ads.

**17. Jungkook ice-cream builder, @kooterest (7,494 followers)**
- **Post (30 Aug 2025):** "to celebrate jungkook's birthday, i made a website where you can build your own jungkook ice cream <3 pls share your results!" 631,859 impressions, 11,389 likes (1.80% of impressions, the highest in the dataset), 3,109 quotes, 2,935 reposts, 1,611 replies.
- **Why it worked:** a fandom with a built-in share culture, a birthday as the reason, a creative output, and an explicit "pls share your results".
- **Status:** the site returned a 404 when I fetched it on 20 Dec 2026, so it was event-bound.

**18. Clone wave**
- **Fanbase quiz (Dec 2026):** "I made a game where you get matched with a random stranger from another fanbase… you go head-to-head for 5 football questions. Every answer counts towards your clubs ranking." 30,142 impressions, 89 likes, 11 quotes (6,723 followers). Same rules, 0.08% of the reach of the original.
- **Last Country follow-on (Dec 2026):** another user said he made a tool "in 10 mins with Claude" that "uses lastcountry live feed". 1,267 impressions.
- **Genre parody (Dec 2026):** a post reading only "'I made a website where you can-'" got 3,995,328 impressions and 86,231 likes.
- **Second-hand remarks:** Advay said "So many copycats"; someone said some JellyKit lookalikes copied its URL.

---

## 3. Psychological principles that worked

Each principle names the mechanism, the evidence, and what happens when it is missing.

### 3.1 Identity verdict: the user is the subject
The output is a number or label about me: slop %, income percentile, salary twin, my country's rank, my roast, my receipt.
- **Evidence:** Rob's score, Dan's percentiles, the Wordware roast, Spotify judging, Receiptify, Salary Twin.
- **Why it works:** people share things that tell others who they are. A verdict also gives a reason to retry ("what if I lived elsewhere?").
- **Weakness:** one-use verdicts do not bring people back (youaredoingokay 99% bounce, 18 seconds).

### 3.2 Social comparison and mild insecurity
- **Evidence:** "am i behind in life?" (15M impressions) against Salary Twin's gentler "who earns like me?" (1.4M). The pain of the question tracks the reach.
- **The relief valve:** Dan replied that the app reminds people that they probably do better than many. The hook is insecurity, the payoff is reassurance or a sting people can laugh at.
- **Benchmarks:** Naval 79% in Rob's post; Leclerc's roast in the Wordware wave.

### 3.3 Playful humiliation and roast
- **Evidence:** Wordware (74 quotes per 100 likes), Spotify judging, Rob's slop score.
- **Why it works:** posting someone else's insult about yourself reads as confident self-deprecation. It also invites others to run themselves, and it turns celebrity roasts into free content for the tool.
- **Risk:** needs to stay playful. Rob's own scoring page stresses that the score is not a grade for the person.

**Run it on someone famous.** Third-party runs (Leclerc, Naval) create content with no effort from the creator and point at an audience already interested.

### 3.4 Tribal and national rivalry
- **Evidence:** Smartest Country (54,527 likes, 18,622 quotes), Last Country (68.9M impressions), youaredoingokay's country tables, the fanbase clone.
- **Why it works:** a country or club is a ready-made team. "Every answer counts towards your country" gives each play a reason to recruit others. Arguments in the replies are the share engine.
- **Caveat:** by 18 Dec three of the four requested posts were on the same theme in one week, which is the fastest route to fatigue.

### 3.5 Shareable social artifact, built for the feed
- **Evidence:** Wordle's emoji grid (1.2M shared in 13 days), Receiptify, the roast card, Jungkook's "pls share your results".
- **Why it works:** a good artifact is understandable without the app, flatters or amuses the poster, and carries a built-in invitation. Quote-to-like ratio is a rough measure (Section 4).

### 3.6 Zero-friction instant payoff
- **Evidence:** "free, no signup" (Rob), no account (Dan, Nado), a result in seconds.
- **Exceptions:** Receiptify and the Spotify bot need a Spotify login. The cost is accepted because the output is far more personal.
- **Another lever:** the payoff is shown first and the paywall second (Wordware's $2.99 full analysis).

### 3.7 Curiosity gap and escalating absurdity
- **Evidence:** the Password Game (rules escalate until a chess puzzle); Infinite Craft (no goal, unpredictable results, 21.2M-impression launch).
- **Why it works:** the reader can't picture rule 12 or the result of combining two elements without trying. Replies fill with progress numbers ("I reached rule X"), which are social proof and a dare.

### 3.8 Daily ritual, shared puzzle and streaks
- **Evidence:** Wordle (the same word for everyone, 90 to 300K players in two months), Contexto's school and work use, Last Country's daily reveal and streak, Smartest Country's rating.
- **Why it works:** a shared daily puzzle makes a conversation, limits supply, and gives a reason to return tomorrow.
- **Counter-evidence:** the one-off calculators do not return.

### 3.9 Collective contribution
- **Evidence:** Smartest Country ("every answer counts"), Last Country (a vote that changes a world map).
- **Why it works:** an individual action feels meaningful when it joins a crowd result, and there is a live board to watch.

### 3.10 Dare and challenge
- **Evidence:** "see if you beat my 44%", the Password Game ("good luck 👹"), "Naval got 79%".
- **Why it works:** a benchmark makes the app a game with a target; replies become score reports.

### 3.11 Fandom and performative devotion
- **Evidence:** the Jungkook ice-cream builder had the highest like rate (1.80%) and 26 reposts per 100 likes, from a small account (7.5K followers).
- **Why it works:** fans already share to show devotion. A birthday gives a date and a reason; a builder gives them something to make.

### 3.12 Public co-creation, live bug fixes and visible strain
- **Evidence:** Dan's replies ("fixed it" within hours; one reply got 150K impressions); Nado's servers throttling and the $250–$300 a day upkeep quote; Neal's "never going to financially recover" post (515,793 impressions); Pudding's "yes it's crashing".
- **Why it works:** strain is proof that people are using it, and a visible maker invites the audience to join the story. Creators post about their own costs and get reach from it.

### 3.13 One-sentence rule and genre borrowing
- **Evidence:** Nado's text-only post carries the entire mechanic; Globle's name borrowed Wordle's; Contexto follows the Wordle genre; "I made a website where…" became a template.
- **Why it works:** familiar format lowers the effort to understand and to try.
- **Cost:** the template becomes a parody (a post that only says "I made a website where you can-" got 4M impressions).

### 3.14 Maker narrative
- **Evidence:** "never made a game before… 3 hours" (fly.pieter), "good enough for 2 hours of vibe-coding" (Dan), Cursor Directory's "3-hour hack".
- **Why it works:** a small build with a large result is its own story. The effect applies to the maker's post more than to the product's repeat use.

### 3.15 Trust and privacy as a hook
- **Evidence:** JellyKit's "files never leave your device"; Dan's "answers stay on your device".
- **Why it works:** reduces the fear of giving data to a stranger's site. It matters more for utilities than games.

### 3.16 Event hooks
- **Evidence:** the Jungkook builder (a birthday); the 404 shows what happens to event tools afterwards.
- **Why it works:** a date explains why now and why share. It also gives the tool a built-in expiry.

---

## 4. Launch-post and distribution mechanics

### 4.1 Engagement-ratio table

| Post | Impr. | Like rate | Quotes per 100 likes | Reposts per 100 likes | Bookmarks per like |
|---|---|---|---|---|---|
| Rob, slop detector | 187,716 | 0.39% | 20 | 2 | 0.44 |
| Dan, youaredoingokay | 14,978,535 | 0.09% | 29 | 8 | 1.58 |
| Dan, Salary Twin | 1,424,598 | 0.07% | 9 | 5 | 1.03 |
| Nado, Smartest Country | 37,180,229 | 0.15% | 34 | 13 | 1.96 |
| Divikkk, Last Country | 68,900,885 | 0.08% | 16 | 9 | 1.11 |
| Levelsio, fly launch | 1,098,380 | 0.39% | 2 | 5 | 0.49 |
| Neal, Infinite Craft | 21,206,364 | 0.18% | 20 | 12 | 0.78 |
| Neal, Password Game | 7,201,355 | 0.85% | 4 | 16 | 0.20 |
| Kozera, Wordware | 219,236 | 0.17% | 74 | 15 | 1.31 |
| @kooterest, Jungkook | 631,859 | 1.80% | 27 | 26 | 0.24 |
| Pontus, Cursor Directory story | 495,822 | 0.35% | 1 | 3 | 0.91 |
| Fanbase clone | 30,142 | 0.30% | 12 | 11 | 1.88 |

*Caveat: this is a sample of 12 posts from different years (2023–2026), and X changed how it counts impressions and which actions it rewards. Treat the ratios as patterns, not rules.*

### 4.2 What the ratios suggest
- **Quote-heavy means "my result."** Wordware (74), Nado (34), Dan (29), Jungkook (27). The user posts their own output beside the link.
- **Repost-heavy means "look at this."** Password Game (16 reposts and only 4 quotes per 100 likes) and Jungkook (26). Curiosities and fandoms travel as reposts.
- **High bookmarks mean "I'll try this later" or "I need this."** Nado 1.96, Dan 1.58, Wordware 1.31 against Rob's 0.44.
- **Quote-light and repost-light means a business story.** Cursor Directory's story post has 1 quote per 100 likes.

### 4.3 Text-only against media
Nado's text-only post made 37M impressions. Neal's posts carry a short video or image, Dan's an image, Rob's a 35-second video. In this sample media did not decide the result. A one-sentence rule that explains itself does.

### 4.4 Link placement
Dan and Nado put the link in the main post with a card. Rob put it in a self-reply with "↓". Nado's link broke and his fix reply got 477K impressions. This is a comparison, not a controlled test.

### 4.5 Reply-bait against share-bait
Rob's post pulled score replies (354 replies against 17 reposts), which keeps people in the thread. Nado's drew 2,355 replies and 25,503 quotes plus reposts, which sends the post to other audiences.

### 4.6 Account size
Impressions per follower ranged from 3 (Rob) to 6,277 (Last Country). The same account got 275 then 26 (Dan). First use of a mechanic mattered more than follower count.

### 4.7 Speed and presence
Dan, Nado and Divikkk answered replies and fixed bugs within hours. Wordware and Nado posted growth numbers as they happened. In each case the creator's own follow-up posts reached large audiences.

### 4.8 Genre fatigue and clone penalty
- A near-copy of Smartest Country got 0.08% of its reach.
- Dan's second country-comparison app got about a tenth of the first's.
- "I made a website where you can-" was parodied on 13 Dec 2026, the day before Last Country.
- Wardle sold Wordle partly to avoid fighting clones.

---

## 5. Retention and monetisation reality check

### 5.1 What happened to the attention

| App | Return mechanism | What I found |
|---|---|---|
| Wordle | Daily puzzle and streak | Lasting; sold to NYT for a low seven-figure sum (secondary) |
| Last Country | Daily vote, reveal, streak | Return loop built in; 6.48M users self-reported |
| Smartest Country | Rating, friend matches | 1M+ matches in a day; costs $250–$300 a day; no retention data |
| Contexto, Globle | Daily puzzle | Genre persists; no verified numbers |
| Infinite Craft | Endless sandbox | Mobile apps added within four months |
| JellyKit | Utility, no signup | Sponsors and a large user claim; month of posting before it took off |
| Cursor Directory | Search demand and a directory | $35K a month, self-reported |
| youaredoingokay, Salary Twin | None | 99% bounce, 18-second sessions |
| Jungkook builder | Event | 404 now |
| fly.pieter.com | Novelty | $87K MRR claim; June 2026 reporting says $0/m (secondary) |
| Spotify judge bot, Receiptify | Result you can run again | Spiked; no verified long-term numbers |

### 5.2 How money showed up (or didn't)
- **X payouts are small.** Dan captioned his $444.10 payout (18 Dec) "$444 for 15M impressions"; the screenshot itself doesn't state what it covers. JellyKit: about $1,200 for a ~69M-view post (secondary).
- **Direct sales were small.** Dan: ~$200, for an unnamed app, from 1M visitors.
- **A paywall at the peak worked.** Wordware charged $2.99 for the full analysis and reported $100K in seven days from the Twitter project (self-reported).
- **A funnel to a main product.** Wordware (the agent builder), Rob (SuperX through Jev). The viral app is a demo.
- **Sponsor and ad slots.** fly.pieter.com ($38,360/month after ten days), Cursor Directory (ad slots sold out in minutes), JellyKit's sponsor strip, Nado's advertise line, Divikkk's sponsor slots.
- **Crypto-coin links.** Present on Smartest Country's page, in Abhinav Jha's post about a third-party JellyKit coin whose fees he said he claims, and (per a search excerpt) Last Country. They are speculative and I treat them as unverified and not an endorsement.
- **Acquisition.** Wordle.
- **Free, no model found:** The Password Game.

### 5.3 What dies in 48 hours
One-use calculators; event tools; clones; apps whose value is a single reveal (youaredoingokay, Salary Twin, Receiptify-style outputs unless a periodic reason exists).

### 5.4 What retains or converts
Daily cadence with shared outcomes; an endless sandbox with unpredictable results; a utility with its own demand (directories, file tools); a paid unlock at the moment of the verdict; a main product launched at peak.

### 5.5 Cost of virality
Hosting costs rise with the spike: Nado quoted $250–$300 a day; Neal posted that he would never financially recover; Pudding's bot kept crashing. A free spike with no revenue can be a cost.

---

## 6. Sources and verification notes

### 6.1 Primary (X API, retrieved 20 Dec 2026)
- Posts: 2101786193709142049 (Rob), 2132735890527318066 and 2133532618000122069 (Dan), 2134008461289484593 (Nado), 2132452040035254333 (Divikkk), 1893385114496766155 and 1896690611257844116 (levelsio), 2132562718234427704 (Advay), 1752716375255101440 and 1757437669594771780 (Neal, Infinite Craft), 1673703594778927105, 1674064383058616326 and 1682035841793937418 (Neal, Password Game), 1817823239890231618 (Kozera, Wordware), 1819187170735018276 (Kozera, 48-hour users), 1966470564601835963 (Pontus), 1961753447012659615 (@kooterest), 2134549877631713506 (fanbase clone), 2132733627297591299 (Last Country follow-on), 2132248107127816308 (genre parody), 2133474414243328067 (Dan's launch results), 2134084255689130136 (Dan's payout screenshot), 2134301843979419718 (Divikkk's follow-up).
- Apps fetched live: youaredoingokay.com, salarytwin.com, smartestcountry.com (page markup, pump.fun note), superx.so/twitter-roast, lastcountry.pages.dev, jellykit.site, receiptify.herokuapp.com/about.html.
- Dan's two screenshots (analytics and X payout) and the JellyKit sponsor strip were read directly.

### 6.2 Secondary or self-reported
- **Wikipedia** (Wordle, Infinite Craft, Password Game, How Bad Is Your Spotify): player growth, acquisition, the "300 million recipes a day" and "over 1M visits" figures (both attributed to the developer).
- **Press:** Dexerto (Smartest Country matches, costs), Know Your Meme (Wordware early roast posts), TechFlow (Wordware user count, $2.99, 6,800+ Product Hunt upvotes), thefocus.news (Receiptify), News18/MYSY (JellyKit post views and payout), Promptway (fly.pieter's $0/m), hey.gg interviews (Globle and Contexto).
- **Self-reported by the creator:** Wordware's traffic and revenue; Cursor Directory's $35K and visitors; Last Country's 6.48M users; JellyKit's 4M users; TwoStrangers' 25M; Dan's results and screenshot; Nado's cost quote (via Dexerto).

### 6.3 Gaps
- Rob's video was not watched.
- The JellyKit viral tweet's ID was not found.
- No traffic data for Smartest Country beyond Dexerto's, nor for Salary Twin.
- Verified player numbers for Globle, Contexto, Receiptify (period ambiguous) and the Spotify judge bot were not found.
- The Jungkook site returned a 404, so its exact mechanic beyond the post's wording was not checked.
- Follower counts are current; they differ from the counts at launch.
- X impressions are platform-reported and not directly comparable across 2023 to 2026.
- Observed correlations (quote ratio, text-only reach, link placement) come from a small sample and are not causal.
- No account was written to and nothing was posted or sent.
