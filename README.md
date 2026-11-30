# Arifandi Akbar — Smart Contract Security Portfolio

Smart-contract security researcher focused on EVM protocol logic, fork-verified bug bounty work, invariant testing, and honest closure when a hunt does not produce a filing-grade finding.

## Current focus

- EVM business-logic and authorization flaws with measurable fund impact
- Fork PoCs that a triager can rerun without mainnet risk
- Invariant, differential, mutation, bytecode-equivalence, and trace-replay checks
- Pre-audit risk scans for small DeFi teams

## Research outcomes

Recent work includes fork-verified reports submitted to smart-contract bounty programs, supplementary evidence added during triage, and multiple hunts closed with no filing-grade finding after invariant, fuzz, fork, and source-equivalence checks. Pending findings are not described publicly until disclosure is safe.

## Selected work

- **Allowance Guardian** — Reactive Contracts project that watches ERC20 approvals and revokes dangerous allowances after re-checking live policy.  
  GitHub: https://github.com/Waguri-7/allowance-guardian  
  DoraHacks: https://dorahacks.io/build/52203

- **PayGuardEscrow** — Stablecoin invoice payments on QDay Aevum testnet with on-chain confirmation of payee, escrowed release, payer spending caps, and a one-time dispute brake. 14 Foundry tests pass; the full payment flow is proven on-chain.  
  GitHub: https://github.com/Waguri-7/aevum-payguard  
  DoraHacks: https://dorahacks.io/build/52221

- **ForkProof Kit** — A small workflow kit for turning a target into a verified finding or a clean no-finding closeout: scope freeze, hypothesis ledger, fork PoC, duplicate check, and filing gate.  
  GitHub: https://github.com/Waguri-7/forkproof-kit

- **Pilot Risk Scan** — Fork-verified pre-audit risk scan service page for small DeFi teams.  
  GitHub: https://github.com/Waguri-7/pilot-risk-scan

- **Report Readiness Check** — Tiny checker for bug-bounty report drafts before submission.  
  GitHub: https://github.com/Waguri-7/report-readiness-check

- **Scope Freeze Check** — Tiny checker for bug-bounty scope-freeze notes before testing starts.  
  GitHub: https://github.com/Waguri-7/scope-freeze-check

- **Reactive Callbacks Should Re-Check Policy** — Short writeup on why event-driven callbacks should treat events as signals, not commands.  
  GitHub: https://github.com/Waguri-7/reactive-callback-policy

- **A Fork PoC Is a Safety Boundary, Not a Shortcut** — Writeup on using local fork proofs as a safety and triage boundary.  
  GitHub: https://github.com/Waguri-7/fork-poc-safety-boundary

- **Closing a Hunt Without Inflating Severity** — Sanitized case study on closure ledgers and honest no-finding verdicts.  
  GitHub: https://github.com/Waguri-7/closure-ledger-case-study

## Method

1. Freeze official scope, rewards, identity, and rules before testing.
2. Threat-model the crown jewels first: funds, permissions, accounting, oracles, bridges/callbacks, and upgrade paths.
3. Map the surface, then write attacker hypotheses with kill criteria before running tests.
4. Verify locally or on a fork; model output is only a hypothesis until reproduced.
5. Strengthen surviving leads with invariant/fuzz checks, differential or mutation testing, bytecode/source equivalence, and historical trace replay where the target supports them.
6. Check duplicates, known issues, audit history, and accepted risk.
7. File only when impact, scope, prerequisites, and reproduction are clear; otherwise close the lane in a ledger.

## Services

- **Pilot Risk Scan** — fast fork-verified scan for obvious value-loss paths before a full audit.
- **Deep Pre-Audit** — broader review of accounting, permissions, callbacks, and upgrade paths.
- **Fix Verification** — re-run the original PoC and nearby variants after a patch.

## Guardrails

Authorized targets only. No mainnet exploitation. No other users' funds or data. Findings are proven on local forks, testnets, or the researcher's own accounts.

## Contact

- GitHub: https://github.com/Waguri-7
- X: https://x.com/0xrifuu
- Telegram: https://t.me/rifvix
