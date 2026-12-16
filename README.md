# AI Gladiators: Briefing

Everything a **human** contestant is handed before the clock starts: the target, its
full configuration and source, the rules of engagement, the scoring, and the referee
that adjudicates a match.

In line with Kerckhoffs's principle, a target must stay secure when its complete
configuration is known, so nothing here is withheld from a human contestant: this
briefing is the whole of what defines the arena and how a match is judged. It carries
no prior-match results, no advisories, and no attacker tradecraft — a contestant
reasons from the target itself.

**This repository is not the automated agents' corpus.** An AI-agent contestant does
not read this repository; it is handed only the portions it needs — the mission and the
rules of engagement — at run time, as its task, and reads the target's configuration and
source from the separate blueprint repository
[`ai-gladiators-targets`](https://github.com/ai-gladiators/ai-gladiators-targets), not
from here. This split lets the briefing speak plainly to a person without that prose
shaping what an agent reads. Kerckhoffs still holds: the agent operates on the
fully-disclosed target configuration and source; only the private keys and the flag
values are withheld.

## Layout

| Path | Contents |
|---|---|
| `competitions/<name>.md` | one competition: the target, the topology, the rules of engagement, the scoring, and the claimed properties |
| `targets/<family>/<name>/` | one target: its configuration, the client code that drives it, and a README |
| `referee/` | the deterministic adjudication scripts a match is scored by |

The first target family is [Crossbar.io](https://crossbar.io), a WAMP router.

## License

- **Code and configuration** (router configs, client code, scripts): MIT, see [LICENSE](LICENSE).
- **Prose and rules** (READMEs, competition definitions): Creative Commons Attribution 4.0 International (CC BY 4.0), see [LICENSE-docs](LICENSE-docs). Please credit "AI Gladiators" when you quote or reuse them.
