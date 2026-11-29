# Governed Agent Organizations

**Governed Agent Organizations is a research paper (Paper v1.1.1, evidence cutoff 2026-08-19) and public research corpus about running persistent AI agent organizations.** It proposes an architecture in which agent identity, runtime binding, authority, working context, institutional memory, evidence, and outcomes are separate layers that cannot stand in for each other, joined by explicit transitions that can fail honestly and be independently reviewed. The architecture is stated as six falsifiable hypotheses, not as a novelty claim. This repo holds the paper (Markdown, HTML, 12-page PDF), a typed claim/evidence ledger, a pinned source and license registry, review records, and a written list of what the paper does not claim. It is not a software framework.

> **Looking for the software?** This repo is the paper and research corpus. The reference implementation is **[aigent-OS](https://github.com/wrg32786/aigent-os)**, a Claude Code harness that refreshes its own context instead of compacting: at a threshold it writes a verified capsule, runs /clear, and resumes in a fresh session. The paper's bounded result for it is 11 of 11 observed Auto-Refresh cycles on one Windows reference seat (see the [case study](case-studies/continuity-and-auto-refresh.md)). That is not a fleet or reliability claim.

**Status:** Paper v1.1.1 - publication-status correction to Paper v1.1. Paper v1 remains frozen at tag `paper-v1`; Paper v1.1 is preserved at tag `paper-v1.1`. The v1.1 related-work correction passed fresh non-author technical and citation/license review and received the principal release decision; this edition records that published status and changes no scientific content.

This repository is a public-safe research corpus for persistent, governed AI agent organizations. It asks how capable models can become durable institutions without collapsing identity, working context, memory, authority, evidence, and outcomes into one opaque agent loop.

## At a glance

| | |
|---|---|
| What it is | Research paper plus public evidence corpus (architecture and research synthesis) |
| Current edition | Paper v1.1.1, tag [`paper-v1.1.1`](https://github.com/wrg32786/governed-agent-organizations/releases/tag/paper-v1.1.1), evidence cutoff 2026-08-19 |
| Read it | [`PAPER.md`](PAPER.md), [HTML](paper/index.html), [PDF](paper/governed-agent-organizations.pdf) (12 pages) |
| Central claim | A governed-integration hypothesis, stated as six falsifiable hypotheses |
| Demonstrated result | 11 of 11 observed Auto-Refresh transport transactions on one Windows reference seat. Nothing broader. |
| Not claimed | Fleet reliability, 20 verified cycles, business outcomes, novelty priority. Full list in [`LIMITATIONS-AND-NON-CLAIMS.md`](LIMITATIONS-AND-NON-CLAIMS.md) |
| Reference implementation | [`aigent-os`](https://github.com/wrg32786/aigent-os) (managed context refresh only) |
| License | MIT |
| Cite | [`CITATION.cff`](CITATION.cff), or see [How do I cite this paper?](#how-do-i-cite-this-paper) |

## Core hypotheses

1. **Layer Non-Substitution** - identity, runtime binding, authority, working context, institutional memory, evidence, and outcomes are distinct layers.
2. **Continuity Transaction** - continuity spans capture, acknowledgement, boundary crossing, fresh identity, re-grounding, wake, material continuation, and evidence.
3. **Governed Improvement** - candidates require exact identity, independent evaluation, authority, rollback, and later outcome evidence.
4. **Durable Human Gate** - consequential decisions must exist as durable objects with propagation and closure evidence, not only in chat.
5. **Honest-Terminal Completeness** - `UNRUNNABLE`, `NO_DATA`, `NO_IMPROVEMENT`, `HOLD`, `REJECT`, and `ROLLBACK` are valid outcomes.
6. **Research-to-Learning Closure** - a report is not learning until a reviewed claim is retrieved, used, evaluated, served, and linked to an outcome.

## Evidence maturity

```text
prior published result
repository-statically-observed mechanism
repository-test-covered mechanism
implemented mechanism
independently demonstrated behavior
repeated operating result
business outcome
inference
hypothesis
UNKNOWN
```

Prohibited substitutions:

```text
paper result != project result
code present != capability working
research accepted != implementation
one cycle != fleet reliability
agent activity != organizational performance
publish event != business outcome
```

## Repository map

- [`PAPER.md`](PAPER.md) - Paper v1.1.1 public edition (the published v1.1 related-work correction); Paper v1 remains preserved at tag `paper-v1`.
- [`paper/index.html`](paper/index.html) - readable HTML edition.
- [`paper/governed-agent-organizations.pdf`](paper/governed-agent-organizations.pdf) - print-ready PDF.
- [`CLAIM-EVIDENCE-LEDGER.csv`](CLAIM-EVIDENCE-LEDGER.csv) - typed claims.
- [`SOURCE-AND-LICENSE-REGISTRY.csv`](SOURCE-AND-LICENSE-REGISTRY.csv) - exact sources, licenses, and limits.
- [`LIMITATIONS-AND-NON-CLAIMS.md`](LIMITATIONS-AND-NON-CLAIMS.md) - visible boundaries.
- [`case-studies/continuity-and-auto-refresh.md`](case-studies/continuity-and-auto-refresh.md) - sanitized bounded transport result.
- [`research/RESEARCH-ATLAS.md`](research/RESEARCH-ATLAS.md) - public-safe research map.
- [`framework/AI-PROGRAM-CONTROL-PLANE.md`](framework/AI-PROGRAM-CONTROL-PLANE.md) - reusable program method.
- [`reviews/`](reviews/) - technical, citation, privacy, editorial, and release reviews.
- [`RELEASE-GATE.md`](RELEASE-GATE.md) - current release state.
- [`PUBLICATION-SANITATION.md`](PUBLICATION-SANITATION.md) - privacy and metadata record.
- [`CITATION.cff`](CITATION.cff) - citation metadata (GitHub shows it as "Cite this repository").

## Reference implementation

The public [`aigent-os`](https://github.com/wrg32786/aigent-os) repository ships a managed context-refresh implementation. Paper v1.1 retains the bounded 11-of-11 transport claim on one Windows reference seat and explicitly does not claim 20-cycle or fleet reliability.

The private research laboratory is not part of this export.

## FAQ

### What is a governed agent organization?

In this paper, it is a group of persistent AI agents where identity, the model an agent currently runs on, authority, working context, institutional memory, evidence, and outcomes are kept as separate layers. Moving between layers takes an explicit transition that can fail and be reviewed. Humans stay authoritative for consequential decisions, and those decisions are stored as durable records, not left in chat.

### Is this a framework I can install?

No. This repo is a paper and its evidence corpus. The only public software it points to is [`aigent-os`](https://github.com/wrg32786/aigent-os), which implements one part of the architecture: managed context refresh for Claude Code. The operator Studio, Domain Engines, multi-business isolation, and a runnable reference corporation described in the paper are not implemented. See [`LIMITATIONS-AND-NON-CLAIMS.md`](LIMITATIONS-AND-NON-CLAIMS.md).

### What has the paper actually demonstrated?

One bounded result. The maximum supported statement, quoted from the paper:

> One Windows reference seat completed 11 of 11 observed Auto-Refresh transport transactions at the reviewed release snapshot, each with one capsule request, one acknowledgement, one clear, and one fresh session identity, with zero stranded acknowledgements and zero duplicate clears.

It does not establish 20 consecutive verified cycles, fleet reliability, universal platform behavior, or any business outcome. The six hypotheses remain hypotheses. Detailed raw operating evidence is private; the public claim rests on public product artifacts and a sanitized extract in the [case study](case-studies/continuity-and-auto-refresh.md).

### Is a fresh session with a capsule better than context compaction?

The paper does not say so. Its comparison between fresh-session capsules and recursive compaction is architectural. No controlled experiment has established that either one is better.

### How does this relate to AgentSpec, AgentBound, and the NIST agent identity draft?

They are prior work, and the paper says so. Agent identity management, delegated authorization, runtime policy enforcement, governance receipts, and standing delegation are not claimed as inventions here. After accounting for the NIST NCCoE draft (published 2026-02-05), AgentSpec (`arXiv:2503.18666v3`), and AgentBound (`arXiv:2606.30970v2`), the paper's claim narrows to the broader governed combination of layers and its non-substitution rules. Novelty priority for that combination remains unproven. The related-work review is bounded and is not a systematic literature review.

### Has the paper been reviewed?

The repo records non-author technical, citation and license, and privacy and editorial reviews, plus a third-party related-work audit, in [`reviews/`](reviews/). Those are the reviews described in [`RELEASE-GATE.md`](RELEASE-GATE.md). They are not journal or conference peer review.

### How do I cite this paper?

Use GitHub's "Cite this repository" button (it reads [`CITATION.cff`](CITATION.cff)), or:

```text
Will G. (2026). Governed Agent Organizations: Persistent identity, context continuity,
human authority, and evidence-bounded improvement (Paper v1.1.1).
https://github.com/wrg32786/governed-agent-organizations/releases/tag/paper-v1.1.1
```

Cite the tag, not `main`, so the edition you read stays the edition you cite.

## Related repos

Same author, [The AIgent](https://theaigent.xyz):

- [`aigent-os`](https://github.com/wrg32786/aigent-os) - the reference implementation for this paper's context-continuity section. Claude Code harness that writes a capsule, runs /clear, and resumes in a fresh session.
- [`operator-kit`](https://github.com/wrg32786/operator-kit) - a five-agent team for Claude Code.
- [`aigent-design-system`](https://github.com/wrg32786/aigent-design-system) - design skill for Claude Code, Cursor, and Codex that checks its output in a real browser.
- [`aigent-talking-head`](https://github.com/wrg32786/aigent-talking-head) - open-source talking-head video editor driven by coding agents.
- [`aeo-seo-geo-marketing`](https://github.com/wrg32786/aeo-seo-geo-marketing) - SEO, AEO, and GEO skill for Claude Code and Codex.

Only `aigent-os` is evidence for anything in this paper. The others are listed for context.
