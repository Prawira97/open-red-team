# Security Policy — Open Red Team

## Reporting a vulnerability

Use **GitHub private vulnerability reporting** on this repository:
Security tab → **Report a vulnerability**.

Do not open a public issue for a vulnerability. Do not publish it before the project has fixed it or explicitly allowed disclosure.

## Scope — in scope today

The repository currently contains documentation only — no smart contracts, no agent code, no deployed service, no dependencies. The testable surface is deliberately small at launch and expands when the M1 framework code ships.

| Asset | Notes |
|---|---|
| GitHub repository contents (docs, playbooks, methodology) | Integrity issues only, e.g. malicious content injected into the repo or compromise of the repo itself. |

No public demo page is in scope at launch — no public demo URL has been confirmed.

### In scope when it ships (program expands, tiers rise)

| Asset | Milestone |
|---|---|
| Agent framework code (coordinator / hunter / verifier / reporter) | M1 — framework published open-source |
| Adapters for the top-10 contract stacks, duplicate-checking, public leaderboard | M2 |
| One-click audit web service (paste a repo URL, get a structured audit report) | M3 |

## Out of scope

- The Sentient Foundation grant application, Typeform, and any grant process.
- The ethrex #7553 case study (already public, in `examples/public-case-study.md`) and any other already-disclosed finding.
- Third-party services, dependencies, and infrastructure not owned by the project (no demonstrated impact on the project = out of scope).
- Social engineering, phishing, physical attacks, spam, and denial-of-service testing.
- Theoretical issues, scanner output, or style/nit findings with no runnable proof and no demonstrated impact.
- Anything requiring access the reporter does not legitimately have (admin panels, other users' accounts or data, private repos).
- Automated scanning at a volume that degrades the repo.

## Rules

- **Authorized testing only.** Test only the assets listed in scope, with your own accounts only. Never touch other users' funds or data. Never run destructive tests. Never test on mainnet or a public testnet — local forks only.
- **Proof required.** Every report needs a runnable proof of concept: reproduction steps from zero, exact commands, and observed output. No proof, no report.
- **Severity must match the proven impact.** State severity with a short justification and a CVSS 3.1 vector string with its calculated score. Never inflate severity.
- **One bug per report.** Sibling findings sharing a root cause: submit only the strongest of the family; the rest become supporting evidence.
- **Duplicates and known issues are excluded.** First valid report of a given issue wins.
- **Coordinated disclosure:** 90 days from triage acceptance, or sooner if the fix ships. Early public disclosure can void bounty eligibility.
- **Safe harbor.** Good-faith research inside this scope, following these rules, will not be pursued legally.
- **Eligibility.** Project maintainers, their families, and anyone involved in writing the in-scope code/docs cannot claim bounties on their own work.

## Rewards

No monetary rewards at launch. Valid findings get hall-of-fame acknowledgment in the repo.

Reward tiers and a pool cap will be set when the M1 framework code ships. Reporters of valid findings at launch will be first in line when tiers open.

- **Duplicate / invalid / out-of-scope:** $0, no acknowledgment.

## Triage

- **First response:** within 5 business days of submission.
- **Triage decision (accept / reject / needs more info):** within 15 business days of first response.
- **Acknowledgment:** hall-of-fame entry added after acceptance. No monetary payout at launch.
- **Disputes:** the project's triage decision is final; severity is graded on proven impact, not theoretical impact.
