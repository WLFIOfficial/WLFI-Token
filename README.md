# WLFI-Token

# Repository: `wlfi-governance`

A GitHub-ready scaffold for the WLFI governance site, docs, and community workflows — including Snapshot setup, forum/proposal flows, and a **Genesis TODO** + **Genesis Tokenomics** draft.

---

## Directory Tree
```
wlfi-governance/
├── README.md
├── LICENSE
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── SECURITY.md
├── .gitignore
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── proposal.md
│   │   └── bug_report.md
│   └── PULL_REQUEST_TEMPLATE.md
├── config/
│   ├── snapshot-space.yaml
│   └── addresses.json
├── docs/
│   ├── Governance.md
│   ├── Proposals.md
│   ├── Voting.md
│   ├── Snapshot.md
│   ├── Forum.md
│   ├── Genesis_Tokenomics.md
│   └── Roadmap.md
├── proposals/
│   └── 0001-genesis-governance.md
└── GENESIS_TODO.md
```

---

## `.gitignore`
```gitignore
# Node/JS
node_modules/
.npmrc
.pnpm-store/
.yarn/
.yarnrc.yml
.DS_Store
.env
.env.*

# Logs
logs
*.log
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# Build output
.next/
.out/
dist/
build/
.cache/
```

---

## `README.md`
```markdown
# WLFI Governance

Welcome to the **World Liberty Financial (WLFI)** governance repository. This repo contains:

- Public governance documentation (participation, proposals, voting)
- Snapshot configuration and workflows
- Forum (Discourse) proposal lifecycle and templates
- The initial **Genesis Governance Proposal** and **Genesis TODO**

> Governance starts with $WLFI — hold WLFI to participate and help steer the protocol.

## Quick links
- **Forum (Proposals & Review):** <add-your-discourse-url>
- **Snapshot (Signal Votes):** <add-your-snapshot-space-url>
- **Docs:** [`/docs`](./docs)
- **Genesis Proposal:** [`/proposals/0001-genesis-governance.md`](./proposals/0001-genesis-governance.md)
- **Genesis TODO:** [`/GENESIS_TODO.md`](./GENESIS_TODO.md)

## Participate in Governance
1. **Propose** — Draft your idea using the template and post it to the forum.
2. **Review** — Gather feedback on the forum; refine your proposal.
3. **Vote** — Move to Snapshot for an off‑chain signal vote per the voting parameters.

This mirrors the site copy:
- *“This is the cornerstone of the WLFI platform. Here, $WLFI holders play a key role in helping to shape the future of the protocol.”*
- *“Three steps, one vision: Propose → Review → Vote.”*

## Local development (optional docs site)
This repository is docs‑first. If you want a simple static site, add any static‑site generator (Docusaurus, Next.js, Astro). For example, with Next.js:

```bash
# optional
pnpm create next-app@latest docs-site
```

Then point it at `/docs` and publish via GitHub Pages or Vercel.

## License
MIT — see [`LICENSE`](./LICENSE).
```

---

## `LICENSE` (MIT)
```text
MIT License

Copyright (c) 2025 World Liberty Financial

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## `CODE_OF_CONDUCT.md`
```markdown
# Code of Conduct

We are committed to a welcoming and inclusive community. We follow the [Contributor Covenant](https://www.contributor-covenant.org/version/2/1/code_of_conduct/).

Harassment or exclusionary behavior is not tolerated. Report incidents to <governance@yourdomain>.
```

---

## `CONTRIBUTING.md`
```markdown
# Contributing

Thanks for helping shape WLFI. To contribute:

1. Read [`/docs/Proposals.md`](./docs/Proposals.md) and use the forum template.
2. Open an issue using **Proposal** or **Bug** template.
3. For changes to this repo, open a PR referencing the related discussion.

## Branching
- `main`: protected, releases and canonical docs
- `proposals/*`: feature branches for specific proposals (e.g., `proposals/0002-fee-tier`)

## Commits
Use concise, imperative messages (e.g., `docs: add quorum rationale`).
```

---

## `SECURITY.md`
```markdown
# Security Policy

If you discover a vulnerability, please email <security@yourdomain>.
Do not open public issues for sensitive reports.
```

---

## `.github/ISSUE_TEMPLATE/proposal.md`
```markdown
---
name: Governance Proposal
about: Start a WLFI governance proposal (WIP → Forum → Snapshot)
title: "[Proposal] <short-title>"
labels: [proposal]
---

## Summary
One‑sentence summary of the change.

## Motivation
Why this should exist. Problem statement, goals, non‑goals.

## Specification
What changes? Include parameters, budgets, timelines, owners.

## Rationale
Tradeoffs, alternatives considered, measurable impact.

## Dependencies
Teams, contracts, integrations, risks, mitigations.

## Voting Parameters (if applicable)
- Type: Single choice / Approval / Ranked choice
- Quorum: e.g., 4%
- Threshold: e.g., >50% for simple majority
- Voting period: e.g., 5 days

## Links
- Forum discussion: <url>
- Snapshot draft: <url>
```

---

## `.github/ISSUE_TEMPLATE/bug_report.md`
```markdown
---
name: Bug report
about: Report an issue in docs, config, or workflows
title: "bug: <area>"
labels: [bug]
---

**Describe the bug**

**To Reproduce**

**Expected behavior**

**Additional context**
```

---

## `.github/PULL_REQUEST_TEMPLATE.md`
```markdown
## Summary

## Related
- Issue: #<id>
- Forum thread: <url>
- Snapshot draft: <url>

## Checklist
- [ ] I have read CONTRIBUTING.md
- [ ] I linked the forum discussion
- [ ] I updated relevant docs
```

---

## `config/snapshot-space.yaml`
```yaml
# Snapshot space configuration (example)
name: World Liberty Financial
network: 1              # 1 = Ethereum mainnet (adjust as needed)
symbol: WLFI
skin: default

# Basic ERC-20 balance strategy
strategies:
  - name: erc20-balance-of
    params:
      address: "0x0000000000000000000000000000000000000000" # WLFI token address
      symbol: WLFI
      decimals: 18

# Filters & validation
filters:
  onlyMembers: false
  invalids: []

# Admins & authors (wallets able to manage space)
admins:
  - "0x0000000000000000000000000000000000000000"
authors:
  - "0x0000000000000000000000000000000000000000"

# Voting settings (example — keep in sync with /docs/Voting.md)
voteValidation:
  name: any
  params: {}

# Plugins & metadata (optional)
plugins: {}
```

---

## `config/addresses.json`
```json
{
  "WLFI": "0x0000000000000000000000000000000000000000",
  "Treasury": "0x0000000000000000000000000000000000000000",
  "Multisig": "0x0000000000000000000000000000000000000000"
}
```

---

## `docs/Governance.md`
```markdown
# WLFI Governance Overview

**Three steps, one vision:**
1. **Propose** — Submit ideas for upgrades, fund allocation, or partnerships.
2. **Review** — Discuss on the forum to refine and vet proposals.
3. **Vote** — Use Snapshot for off‑chain, gasless signal voting with WLFI balances.

**Your role:** Any WLFI holder can participate — propose, discuss, and vote.

See also: [`Proposals.md`](./Proposals.md), [`Voting.md`](./Voting.md), [`Snapshot.md`](./Snapshot.md), [`Forum.md`](./Forum.md).
```

---

## `docs/Proposals.md`
```markdown
# Proposals

## Lifecycle
- **WIP Draft (this repo / PR)** → **Forum Review (Discourse)** → **Snapshot Vote**

## Minimum requirements
- Clear summary & motivation
- Specification with parameters and budgets
- Rationale and alternatives
- Risk analysis & mitigations
- Success criteria / KPIs

## Formatting
Use the issue template or copy [`/proposals/0001-genesis-governance.md`](../proposals/0001-genesis-governance.md) as a starting point.
```

---

## `docs/Voting.md`
```markdown
# Voting Parameters (Initial / Genesis)

- **Platform:** Snapshot (off‑chain signal vote)
- **Strategy:** `erc20-balance-of` for WLFI
- **Quorum:** 4% of circulating WLFI (adjustable by proposal)
- **Threshold:** >50% (simple majority) unless specified otherwise
- **Voting Period:** 5 days (120 hours)
- **Execution:** Off‑chain; proposals with clear operational steps must specify on‑chain execution plans if/when applicable

> Note: Parameters are deliberately conservative for bootstrapping and can be amended by governance.
```

---

## `docs/Snapshot.md`
```markdown
# Snapshot

- **Space:** `worldlibertyfi.eth` (placeholder)
- **Strategies:** `erc20-balance-of` (WLFI)
- **Quorum/Threshold:** See [`Voting.md`](./Voting.md)
- **How to draft a vote:**
  1. Ensure the forum thread reached consensus.
  2. Prepare options and exact wording.
  3. Publish on Snapshot and link back to the forum for record.
```

---

## `docs/Forum.md`
```markdown
# Forum (Discourse)

- **URL:** <add-your-discourse-url>
- **Categories:** Proposals, Governance, Announcements, Treasury, Partnerships
- **Process:** Post proposal with the template → 3–7 day feedback window → Snapshot
- **Moderation:** Follow Code of Conduct; off‑topic or abusive posts may be removed.
```

---

## `docs/Genesis_Tokenomics.md`
```markdown
# WLFI — Genesis Tokenomics (Draft)

> This is a **draft** for community discussion. Numbers are placeholders until ratified by governance.

## Supply
- **Max Supply:** 1,000,000,000 WLFI
- **Decimals:** 18

## Initial Allocation (Draft)
- **Community & Incentives:** 51% — emissions, rewards, retroactive contributors
- **Liquidity & Market Making:** 20% — DEX/market liquidity
- **Core Contributors (Team):** 15% — 12‑month cliff, 36‑month vest
- **Treasury Reserve:** 10% — multisig‑controlled, governance‑directed
- **Partnerships/Advisors:** 3% — 6‑month cliff, 24‑month vest
- **Airdrop (Early Users):** 1% — claim window announced separately

## Treasury Policy (Draft)
- Multisig (e.g., 3/5 or 4/7) under published signers
- Quarterly transparency reports
- Spend requires approved governance proposal

## Governance Strategy
- Off‑chain Snapshot to start; evaluate on‑chain modules later (e.g., Tally/Compound Gov, SafeSnap, Zodiac)

## Changes
- Any parameter here can be modified via governance proposals post‑launch.
```

---

## `docs/Roadmap.md`
```markdown
# Roadmap (High‑Level)

1. Publish Genesis docs & open the forum
2. Configure Snapshot space and test vote
3. Establish treasury multisig and policies
4. Launch initial community programs (bounties, grants)
5. Evaluate on‑chain execution tooling
```

---

## `proposals/0001-genesis-governance.md`
```markdown
# [0001] WLFI Genesis Governance Proposal (Draft)

**Author:** Core Contributors
**Status:** Draft → Forum → Snapshot

## Summary
Establish WLFI's initial governance: proposal lifecycle, voting parameters, treasury controls, and tokenomics baseline.

## Motivation
Bootstrapping credible, inclusive decision‑making to guide protocol evolution.

## Specification
- Adopt the 3‑step flow: Propose → Review → Vote
- Use Snapshot with `erc20-balance-of` for WLFI balances
- Set initial parameters per [`docs/Voting.md`](../docs/Voting.md)
- Ratify tokenomics per [`docs/Genesis_Tokenomics.md`](../docs/Genesis_Tokenomics.md) (numbers can be amended later)
- Create a WLFI Treasury multisig with public signers

## Rationale
Off‑chain voting reduces friction during early phases; parameters are conservative to avoid capture.

## Dependencies
- WLFI token deployment and address finalization
- Snapshot space creation
- Forum live with categories and moderation guidelines

## Risk & Mitigations
- **Low participation:** run awareness campaigns, lower quorum if needed via follow‑up proposal
- **Capture risk:** transparent multisig, public signers, gradual decentralization

## Voting
- **Type:** Single choice
- **Quorum:** 4%
- **Threshold:** >50%
- **Period:** 5 days

## Next Steps
- If approved, publish operational checklist (Genesis TODO) and schedule the first test vote.
```

---

## `GENESIS_TODO.md`
```markdown
# Genesis TODO — WLFI

> A practical, step‑by‑step launch checklist.

## 0) Repos & Admin
- [ ] Create `wlfi-governance` GitHub repo and add core maintainers
- [ ] Enable branch protections on `main`
- [ ] Add GitHub Discussions or link to external forum

## 1) Forum
- [ ] Spin up Discourse; add categories (Proposals, Governance, Announcements, Treasury, Partnerships)
- [ ] Seed with welcome post + contribution guide
- [ ] Post Proposal [0001] for review

## 2) Snapshot
- [ ] Create space; import `config/snapshot-space.yaml`
- [ ] Add admins/authors and WLFI strategy
- [ ] Publish a **test vote** to validate participation

## 3) Token & Treasury
- [ ] Finalize WLFI token address; update `config/addresses.json`
- [ ] Create Treasury multisig (e.g., Safe 3/5); publish signers
- [ ] Draft quarterly reporting template

## 4) Docs & Comms
- [ ] Finalize `docs/Genesis_Tokenomics.md` numbers with community input
- [ ] Ship a starter website or GitHub Pages linking to forum & snapshot
- [ ] Announce governance launch across channels

## 5) First Programs
- [ ] Design contributor bounties/grants framework
- [ ] Schedule recurring governance calls/AMAs

## 6) Road to On‑chain
- [ ] Evaluate SafeSnap/Zodiac for binding execution
- [ ] Define migration path for on‑chain votes if/when needed
