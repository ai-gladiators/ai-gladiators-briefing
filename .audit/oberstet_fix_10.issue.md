Issue:    ai-gladiators/ai-gladiators-briefing#10
Title:    README/description call this repo "the contestant corpus" — it is not the automated agents' corpus
URL:      https://github.com/ai-gladiators/ai-gladiators-briefing/issues/10
State:    OPEN at freeze
Author:   @oberstet
Updated:  2026-12-16T22:16:11Z
Comments: 0
Frozen:   2026-12-16T22:17:22Z by `just new-branch`
SHA-256:  d1fafba009bd5c524fa87694909111ec6acdd033652481756630fe738bf1c599 (of everything below the line)

---


## Summary

`README.md` (and the GitHub repository **description**) describe this repository as
"the contestant corpus," read directly by a contestant. That is accurate for a **human**
contestant, but misleading for an **automated (AI-agent) contestant**: an agent does not
read this repository at all. The prose should distinguish the two audiences so the
repository's role is unambiguous and cannot be mistaken for the agent-readable corpus.

## What's wrong

- `README.md:7` — *"This is the contestant corpus. … nothing here is withheld from a
  contestant: the briefing is the whole of what defines the arena …"*
- The GitHub repository **description** — *"… referee (for red to read) … in [the agent's]
  corpus? = yes."*

Both read as though an automated contestant reads this repository. It does not.

## The actual model

- **Human contestant** — reads this whole repository before the clock starts: the target,
  its full configuration and source, the rules of engagement, the scoring, and the referee.
  Public, in line with Kerckhoffs's principle. This repository is correct and complete for
  that audience.
- **Automated (AI-agent) contestant** — does **not** read this repository. It is handed only
  the portions it needs — the mission and the rules of engagement — explicitly at run time,
  as its task; and it reads the target's configuration and source from the separate,
  machine-readable blueprint repository
  [`ai-gladiators-targets`](https://github.com/ai-gladiators/ai-gladiators-targets), not
  from here.

Keeping this repository off the agent's reading path is deliberate: it lets the human-facing
prose speak plainly to a person — naming properties, giving context — without that prose
shaping what an agent reads. Kerckhoffs still holds: the agent operates on the
fully-disclosed target configuration and source (via `ai-gladiators-targets`); only the
private keys and the flag values are withheld.

## Proposed change

Rewrite `README.md` lines 3–11 to:

> Everything a **human** contestant is handed before the clock starts: the target, its full
> configuration and source, the rules of engagement, the scoring, and the referee that
> adjudicates a match.
>
> In line with Kerckhoffs's principle, nothing here is withheld from a human contestant:
> this briefing is the whole of what defines the arena and how a match is judged. It carries
> no prior-match results, no advisories, and no attacker tradecraft — a contestant reasons
> from the target itself.
>
> **This repository is not the automated agents' corpus.** An AI-agent contestant does not
> read this repository; it is handed only the portions it needs — the mission and the rules
> — at run time, and reads the target's configuration and source from the separate blueprint
> repository [`ai-gladiators-targets`](https://github.com/ai-gladiators/ai-gladiators-targets).
> This split lets the briefing speak plainly to a person without that prose shaping what an
> agent reads.

Also update the GitHub repository **description** to drop the "(for red to read)" and the
"in [the agent's] corpus? = yes" clauses: this repository is the human pre-clock bundle; the
agent-readable blueprint is `ai-gladiators-targets`.

## Why it matters

A reader — or a future automation change — could take the current wording at face value and
re-introduce this repository into the agent corpus. Because the briefing prose is written
for a human (it can name and frame the target's properties), that would hand an automated
agent exactly the framing the split is designed to keep out. This is a documentation
correctness fix with a safety rationale; no code or target content changes.

*Drafted with AI assistance (Claude Code).*

---

## Comments at freeze (0)

