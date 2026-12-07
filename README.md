# Incident Analysis — Web3 Hack Post-Mortems

Evidence-driven post-mortems of Web3 and smart-contract security incidents. Every analysis here is built the same way: **nothing is trusted until it is checked against the live blockchain**, and every single claim is tagged with where it came from.

This repository documents both the **analyses themselves** and the **method** used to produce them.

---

## Why this exists

Most hack write-ups repeat a protocol's own numbers or a news site's summary without checking them. That is fine for speed, but it means errors propagate and readers can't tell a confirmed fact from a guess.

The goal here is the opposite: a post-mortem a security engineer or auditor can rely on, where you can always answer *"how do we know this?"* for any line in the document.

Two rules drive everything:

1. **Chain first.** On-chain facts (transactions, amounts, addresses, timestamps) are verified directly from public explorers and node APIs before any report is believed.
2. **Tag everything.** Every factual claim carries a visible provenance tag, so confirmed facts, protocol statements, third-party claims, and the author's own reasoning never blur together.

---

## The evidence tag system

| Tag | Meaning |
| --- | --- |
| `[VERIFIED]` | Confirmed directly against live blockchain data (explorer or node API). |
| `[PROTOCOL-REPORTED]` | Stated only in the affected protocol's own incident reports; not independently checkable on-chain. |
| `[REPORTED]` | From a named third party (a security firm, researcher, or news outlet); source is named inline. |
| `[INFERRED]` | The author's own analysis and reasoning, drawn from the verified facts. |

A claim never gets `[VERIFIED]` because a report said so — only because it was re-derived from the chain in that analysis.

---

## The workflow

Each post-mortem follows the same nine stages.

### 1. Intake and source collection
Gather everything available: the protocol's official incident reports, independent analyses (rekt.news, security firms), and the raw transaction hashes, addresses, and amounts each one cites. Record what each source claims, attributed to that source — not yet as fact.

### 2. Classify the incident
Place it in a taxonomy so the root-cause analysis knows what to look for:
code-level bug (logic, reentrancy, access control, math) · oracle / price manipulation · economic / design flaw · governance attack · bridge / cross-chain · key or access compromise · supply-chain / dependency · operational failure. One incident can be more than one.

### 3. On-chain verification (the core step)
Before editing anything, each on-chain claim is fetched from a public explorer or API and compared to the draft, producing a table: *claim → value on-chain → MATCH / MISMATCH / COULD NOT FETCH.* Numbers that can't be fetched are marked, never guessed. This is what earns a claim its `[VERIFIED]` tag.

### 4. Reconstruct the kill chain and timeline
Order events by on-chain timestamp. Build a minute-by-minute table (time · event · evidence/tx link · amount) and a compact kill-chain diagram. Mark which steps are chain-confirmed versus reported.

### 5. Trace the fund flow
Follow the money from the victim contract to its current resting place — intermediate hops, swaps (DEX), mixers (e.g. Tornado Cash), bridges, exchanges — and confirm current balances. State plainly what is recoverable and what is gone.

### 6. Root-cause and invariant analysis
Name the specific invariant that broke and *why*. For a code bug: the vulnerable snippet and the violated assumption. For a key/infra compromise: the kill chain and what was visible on-chain. Separate the mechanism the protocol *claims* from what the chain *proves*.

### 7. Detection and prevention
What monitoring or invariant would have caught this in real time, and what design change removes the entry point. Written as leverage-ordered, concrete measures — not platitudes.

### 8. Write the report
Assemble into a consistent structure (see below), keeping the voice precise and the tags in the text.

### 9. Open questions
End with what the public record does *not* settle — sourced to the protocol's own reports where possible — rather than papering over gaps. Honest unknowns are part of the analysis.

---

## Report structure

Every analysis uses the same skeleton so they're comparable:

1. **Header** — protocol, date, chains, loss.
2. **How to read this report** — the tag legend.
3. **Verification Method** — exactly which explorers/APIs were used, and the date checked.
4. **On-Chain Verification Summary** — the claim-vs-chain table.
5. **Hook** — a short narrative intro.
6. **TL;DR** — root cause, impact, status of funds, status of protocol.
7. **Background** — only what's needed to understand the hack.
8. **Root Cause** — the kill chain, the broken invariant, the sharpest detail.
9. **Kill Chain Diagram.**
10. **Attack Timeline** — table with tx links and amounts.
11. **Fund Flow.**
12. **Evidence** — the forensic proof.
13. **Detection and Prevention.**
14. **Fix and Remediation.**
15. **Lessons** — for protocols, auditors, researchers.
16. **Related Incidents.**
17. **References.**
18. **Open Questions.**

---

## Tooling

- **Bitcoin:** Blockstream.info API, Blockchain.info API, mempool.space.
- **Ethereum / EVM:** Etherscan, Blockscout API.
- **Protocol-specific explorers** (e.g. a project's own State Chain scanner) where relevant.
- Cross-checks against independent analytics (Bitquery, Defimon, and others) — always tagged `[REPORTED]`, never promoted to `[VERIFIED]` without an independent chain check.

---

## Analyses

| Incident | Date | Chains | Loss | Write-up |
| --- | --- | --- | --- | --- |
| Chainflip BTC & ETH vault exploit | 21 Nov 2026 | Bitcoin, Ethereum | ~$12.6M | [November Hacks / Chainflip](./November%20Hacks/Chainflip-BTC-ETH-Vault-Exploit.md) |

---

## Repository structure

```
Incident-Analysis/
├── README.md                 # this file — methodology and workflow
└── November Hacks/
    └── Chainflip-BTC-ETH-Vault-Exploit.md
```

New incidents are grouped into folders by month.

---

*Maintained by **M.L.V.Phani** · [LinkedIn](https://www.linkedin.com/in/m-l-v-phani) · [X](https://x.com/Laxx10033)*
