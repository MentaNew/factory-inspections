# Factory inspections: agent instructions

Read this file, then `docs/context.md`, then `docs/architecture-session.md` before doing anything.

## What this project is

An AI FDE portfolio build: **document extraction + human review queue** over the public inspection reports of French classified industrial sites (ICPE, published on Géorisques). It turns French free-text reports into structured findings (site, date, topic, non-compliance, proposed sanction, deadline, legal basis), sends uncertain extractions to a human review queue, and answers portfolio questions like "which sites near our assets have unresolved violations?".

Origin: build #1 of the 7 AI FDE builds from the Instagram post shared on 2026-12-20 (see `docs/context.md`).

## Working mode (non-negotiable)

- **Architecture rule.** The owner designs the architecture. Before starting the project or any new major part, ask the owner for the architecture and **wait** for their overview. Do not propose one.
  - If the owner struggles, don't give the answer: name what needs deciding (components, data flow, storage, interfaces, evals) and ask guiding questions until they get there.
  - Only design it yourself when the owner explicitly says "give it to me".
  - The block diagram in `docs/context.md` names the components the pattern implies. It is not the architecture.
- **Vibe-coding mode: to confirm** with the owner at the start of the architecture session (learning = owner decides, agent builds exactly that, even if it breaks; normal = owner delegates more). Until confirmed, assume learning mode.
- **Implement exactly what was decided.** If a decision looks wrong or incomplete, say so and ask; don't silently fix it.
- **Small pieces.** One decided piece at a time, each with a "done when" check the owner agreed to. Show evidence (test output, eval numbers), don't just claim it.
- **Review hand-off.** After each piece: what changed, where to look first in the diff, what you're least sure about.

## Hard constraints

- **Zero cost.** Free public data only. Local models or subscription tools for personal use; no paid API plans unless the owner approves.
- **Hardware:** M1 Mac, 8 GB RAM, no CUDA.
- **Be polite to public servers.** If reports must be crawled page by page: rate-limit, cache everything locally, never re-fetch what's cached, respect robots.txt.
- **Numbers and facts in output come from extracted, stored data**, never from free LLM text. Every finding shown must link to its source report.
- **Git.** Work on a branch, commit locally, never push. The owner reads the diff, pushes and opens PRs.
- No secrets in the repo (`.env`, ignored).
- Timezone Europe/Paris unless told otherwise. Dates ISO, 24h. Write in plain, short English.

## Where things are

| File | What it is |
|---|---|
| `docs/context.md` | Pitch, users, why it's a good FDE build, components the pattern implies, open risks |
| `docs/data-sources.md` | Data sources, what is verified and what isn't, the go/no-go check |
| `docs/architecture-session.md` | The architecture session: questions and the owner's answers |
| `docs/decisions.md` | Decision log: one entry per decision, with date and why |
| `docs/research/` | Research notes as they come |

Keep `docs/decisions.md` up to date as decisions are made.
