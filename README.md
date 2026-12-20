# Viral Tiny Apps — Agent Skill

An agent skill for designing, auditing and launching tiny web apps that spread on X by themselves. It is backed by a research knowledge base of 18 viral tiny apps and 16 psychological principles, with the launch-post numbers and what happened to each app afterwards.

The research is the point. The skill tells the agent how to use it.

## Install

Requires Node.js 22.20 or later.

```bash
npx skills add martinzokov/viral-tiny-apps-skills
```

Common options:

```bash
# Pick the skill and the agent
npx skills add martinzokov/viral-tiny-apps-skills --skill viral-tiny-apps -a claude-code

# Install for your user, not the current project
npx skills add martinzokov/viral-tiny-apps-skills -g

# See what is in the repo without installing
npx skills add martinzokov/viral-tiny-apps-skills --list
```

Works with any agent that `npx skills` supports (Claude Code, Cursor, Codex, OpenCode and others). See the [skills CLI](https://github.com/vercel-labs/skills).

## What is in the skill

One skill, four modes.

| Mode | Use it when | You get |
|---|---|---|
| **Ideate** | "What should I build to go viral?" | 5 concepts, each with a one-sentence rule, artifact, answer trigger and return loop; the losers killed by named gates; the smallest real test |
| **Audit** | "Will this idea / app / post spread?" | Gate check, 16-principle score, share-engine class (quote, repost or reply-only), verdict (Ship / Fix first / Kill) with comparables |
| **Launch post** | "Write the launch tweet" | 3 variants tagged by share engine, a self-reply plan, 3 follow-up posts, a pre-flight list |
| **Spike plan** | "It's taking off, now what?" | A return mechanism, where the gate or call to action goes, what to measure, a cost cap |

Why one skill and not several: the four modes share one knowledge base and one set of gates, and the agent picks a mode from the request. Separate skills would each need their own copy of the research.

## Knowledge base

`skills/viral-tiny-apps/references/viral-tiny-apps-psychology.md`

| Section | Content |
|---|---|
| 1 | The viral engine in six steps |
| 2 | 18 case studies, with post wording, metrics and source type |
| 3 | 16 psychological principles: mechanism, evidence, weakness |
| 4 | Launch-post mechanics: engagement ratios, text against media, link placement, reply-bait against share-bait, clone penalty |
| 5 | Retention and monetisation reality check |
| 6 | Sources, self-reported claims and gaps |

The skill points the agent at exact sections and does not load the whole file by default. The file lives inside the skill folder because the skills CLI installs only that folder. A file kept outside it would not reach your agent.

## Evidence rules

- Every figure is labelled primary (X API), secondary (press, Wikipedia) or self-reported.
- The sample is small, from different years, and the ratios are correlations. The skill tells the agent to say so.
- Data is as of 20 December 2026.

## Layout

```
skills/
└── viral-tiny-apps/
    ├── SKILL.md                              # modes, gates, anti-patterns, section map
    └── references/
        ├── viral-tiny-apps-psychology.md     # the knowledge base
        └── audit-scorecard.md                # scoring sheet and output template for Audit
```

## License

MIT. See [LICENSE](./LICENSE).
