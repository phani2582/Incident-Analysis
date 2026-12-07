# Chainflip Vault Exploit â€” Incident Analysis

**Protocol:** Chainflip Â· **Date:** 21 November 2026 Â· **Chains:** Bitcoin + Ethereum Â· **Loss:** ~$12.6M

Dec 8, 2026 Â· by **M.L.V.Phani** Â· [LinkedIn](https://www.linkedin.com/in/m-l-v-phani) Â· [X](https://x.com/Laxx10033) Â· [Discord](https://discord.com/users/1430820687114928237)

---

## How to read this report

Every factual claim carries a tag:

- **[VERIFIED]** â€” I confirmed it against live blockchain data myself (see Verification Method).
- **[PROTOCOL-REPORTED]** â€” stated only in Chainflip's own incident reports; not independently checkable on-chain.
- **[REPORTED]** â€” from a named third party (rekt.news, Bitquery, and others).
- **[INFERRED]** â€” my own analysis, drawn from the verified facts.

## Verification Method

**Checked on 8 December 2026.** I did not take Chainflip's or rekt's numbers on trust; I pulled each on-chain fact from public explorers and compared.

- **Bitcoin:** Blockstream.info API and Blockchain.info API (mempool.space was unreachable at check time).
- **Ethereum:** Etherscan and Blockscout (`eth.blockscout.com`) API.
- **Chainflip State Chain:** `scan.chainflip.io` â€” the validator page is rendered client-side and could not be read programmatically, so every State-Chain-only claim here is tagged [PROTOCOL-REPORTED] and listed in Open Questions.

## On-Chain Verification Summary

| Claim in the draft | Value on-chain | Result |
| --- | --- | --- |
| BTC drain tx `20262de3â€¦` â€” time | Block 976863, 2026-11-21 06:41:01 UTC | âœ… MATCH |
| BTC drain tx `20262de3â€¦` â€” amount | 122.86137042 BTC out (from vault `bc1pypc0kfâ€¦`) | âœ… MATCH |
| Second BTC drain tx `bc010685â€¦` | Block 976894, 2026-11-21 11:24:18 UTC, 10.48283731 BTC out | âœ… MATCH |
| BTC held at `bc1qm777â€¦` | 122.86139024 BTC, 0 satoshis spent | âœ… NOT MOVED |
| BTC held at `bc1qp5r8â€¦` | 10.48283731 BTC, 0 satoshis spent | âœ… NOT MOVED |
| BTC total 133.34425053 | 122.86137042 + 10.48288011 (inputs) | âœ… MATCH |
| ETH drain tx `0xc928950fâ€¦` | Block 26461896, 2026-11-21 07:10:59 UTC | âœ… MATCH |
| ETH / USDC / USDT amounts | 520.2243399 ETH; 3,249,631.41 USDC; 758,141.33 USDT | âœ… MATCH |
| Signer wallet | `0x78fa4aC2â€¦2db0` (Etherscan label: "Chainflip Exploiter 1") | âœ… MATCH |
| Bounty OP_RETURN to `bc1qm777â€¦` | 3 messages, incl. `0f75dbd5â€¦` (the hash Chainflip cited) | âœ… EXISTS |
| ETH laundering path (swaps â†’ collector â†’ Tornado) | 2,909 ETH into Tornado via router `0xd90e2f92â€¦`, confirmed on Blockscout | âœ… VERIFIED |
| ETH governance (key change, vault suspension) | `setAggKeyWithAggKey` 08:53:35; Safe `execTransaction` 10:00:11 | âœ… VERIFIED |
| Validator `cFMH2â€¦EKe` (79s, 20,500 FLIP, 20 Nov) | Explorer client-rendered | âš ï¸ COULD NOT FETCH |

The USD figure (~$12.6M) is a price-derived number from Chainflip; on-chain I verified the **token quantities**, not the dollar value. Etherscan and Defimon put the Ethereum side alone at about $4.86M.

On the morning of 21 November 2026, Chainflip's Bitcoin and Ethereum vaults each signed away almost everything they held. The signatures were valid. The network had never asked for them.

The attacker never broke the cryptography and never touched the smart contracts. The day before, they had quietly registered as a validator â€” a slot anyone can buy â€” and used that foothold to reach the machines that guard the keys. [PROTOCOL-REPORTED] Chainflip adds that the attacker had been probing the network for weeks before that, leaving traces it is now using to hunt them. By the time a human raised the alarm, the token quantities I later confirmed on-chain were already gone â€” about $12.6M at that morning's prices â€” and the Bitcoin was sitting in an address with no lock anyone could turn. [VERIFIED] It is still sitting there today.

## TL;DR

- **Root cause** [PROTOCOL-REPORTED] â€” The attacker obtained enough **vault key shares** to forge valid signatures the protocol never requested. Chainflip says the shares were extracted through a **use-after-free memory flaw in libzmq** (ZeroMQ), the library validators use to talk to each other, and that the door was held open by **permissionless validator registration**: registering an account was enough for other validators to accept peer-to-peer connections from it. The forged signatures themselves are what I confirmed on-chain; the mechanism behind them is Chainflip's account.
- **Not a contract bug** [PROTOCOL-REPORTED] â€” Chainflip states the vault smart contracts, the threshold signature scheme, and the State Chain logic were not the cause. On-chain, the money left through signatures that are cryptographically valid.
- **Impact** [VERIFIED] â€” **133.34 BTC** plus **520.22 ETH, 3,249,631.41 USDC and 758,141.33 USDT**, every amount confirmed on the Bitcoin and Ethereum chains. That was about **$12.6M** at 21 November prices [PROTOCOL-REPORTED]; the Ethereum side alone was ~$4.86M [REPORTED: Etherscan, Defimon].
- **Status of funds** [VERIFIED] â€” The BTC has **not moved**: both holding addresses show zero satoshis spent. The Ethereum assets were swapped to ETH and ~**2,909 ETH** moved into Tornado Cash [REPORTED: rekt.news]. A 10%-bounty return offer, which I found on-chain as an OP_RETURN message, went unanswered.
- **Status of protocol** [PROTOCOL-REPORTED] â€” Paused. Chainflip says it will not relaunch "until the network is stronger than it was before."

## Background: what Chainflip is

Chainflip is a cross-chain swap protocol. You send it one asset on one chain and it sends you another asset on another chain â€” say, Bitcoin for Ethereum â€” without a wrapped token or a centralized custodian in the middle.

To do that, Chainflip holds real funds in **vaults**: a Bitcoin vault that is simply a Bitcoin address (on-chain, the Taproot address `bc1pypc0kfâ€¦`, which I confirmed as the source of both BTC drains [VERIFIED]), and an Ethereum vault that is a smart contract (`0xF5e10380â€¦Bcc`, confirmed as the drained contract [VERIFIED]). Nobody holds the private key to these vaults alone. Instead, the key is split across a set of up to **150 validators** using a **threshold signature scheme** (FROST). A transaction is signed only when enough validators cooperate â€” Chainflip's documents describe a 100-of-150 threshold. [PROTOCOL-REPORTED] The intent is that no single operator can move the money, and no single machine holds the whole key.

Two design facts matter for this incident, both from Chainflip's own documentation [PROTOCOL-REPORTED]:

1. **Validator registration is permissionless.** Anyone can buy a slot by staking FLIP. Chainflip's docs call validator slots "entirely permissionless" and note that these validators "jointly control all funds in the system."
2. **A new validator must talk to the existing ones to join.** To enter the active set, a newcomer has to open peer-to-peer connections to the current validators. So registration alone â€” before joining, before doing any real work â€” is enough to make every validator accept network traffic from you.

Hold those two facts. The entire attack lives in the gap between them.

## Root Cause

This was a **key-compromise drain delivered through a supply-chain vector**. No contract was tricked. Chainflip describes a kill chain in three moves. I can confirm the end of it â€” the drains â€” on-chain; the middle, how the keys were taken, rests on Chainflip's investigation.

**1. The door â€” permissionless registration** [PROTOCOL-REPORTED] The attacker funded an account with 20,500 FLIP and registered it as a validator 79 seconds later. The account never joined the active set. As Chainflip puts it, "registration alone was enough for validators to accept peer-to-peer connections from it." I could not read these timings on the Chainflip explorer (it renders client-side), so they stay [PROTOCOL-REPORTED].

**2. The weapon â€” a memory bug in libzmq** [PROTOCOL-REPORTED] Validators talk over a peer-to-peer layer built on **libzmq** (ZeroMQ). Chainflip says the attacker exploited a **use-after-free flaw in libzmq** to run code inside validator processes. A use-after-free lets a program keep using memory after it has been freed; an attacker who controls what lands there can hijack the program. Chainflip says the flaw "is corrected in libzmq 4.3.3 and later" and that validators now run **libzmq 4.3.4**.

**3. The payload â€” stolen key shares** [PROTOCOL-REPORTED] With code inside validator processes, Chainflip says the attacker read **vault key shares** out of memory on enough machines to cross the signing threshold, and could then sign vault transactions **offline**. What I can confirm is the result: on 21 November the Ethereum vault emitted a `transferBatch` signed by a fresh attacker wallet, and two Bitcoin vault spends settled â€” all with valid signatures. [VERIFIED]

### The invariant that broke

The protocol's core safety assumption is: *a valid vault signature exists only if the network agreed to produce it.* Threshold signing is meant to make the signature itself proof of consensus. If key shares can be copied off the machines, that equivalence breaks â€” a valid signature no longer means an approved transaction, and every on-chain check downstream trusts the signature. [INFERRED]

### The asymmetry that made Bitcoin worse

This is the sharpest detail in the incident, and it is visible on-chain. The Ethereum vault is a **contract**, so governance could suspend it. The Bitcoin vault is **just an address**: it honours any valid Schnorr signature, and there is no contract to pause. The record shows the consequence plainly â€” the first BTC drain confirmed at 06:41:01 UTC, and a **second** drain of 10.48283731 BTC confirmed at **11:24:18 UTC** from the same vault address, hours later. [VERIFIED] Chainflip says that second spend used the already-stolen key after a key rotation [PROTOCOL-REPORTED]; whatever the key mechanics, the chain shows the vault was still signable long after the alarm was raised.

## Kill Chain Diagram

Steps I confirmed on-chain are marked `[V]`; steps that rest on Chainflip's account are marked `[P]`.

```
[P] Register validator     20,500 FLIP; validator cFMH2...EKe (20 Nov)
        |                  "79 seconds after funding"
        v
[P] Gain P2P reach         registration alone => validators accept P2P
        |
        v
[P] Exploit libzmq         use-after-free => code exec in validator procs
        |
        v
[P] Copy key shares        read shares from enough machines to pass threshold
        |
        v
[P] Sign offline           forge valid signatures the network never requested
        |
        v
[V] Drain the vaults       BTC 06:41:01 UTC 122.86137042; ETH 07:10:59 UTC
        |                  520.22 ETH + 3.25M USDC + 758K USDT
        v
[V] Second BTC drain       11:24:18 UTC 10.48283731 BTC (no BTC kill switch)
```

The shape of the chain is the point: everything from registration to offline signing is [PROTOCOL-REPORTED], and only the final outflows are [VERIFIED]. The chain proves the money left through valid, unrequested signatures; it does not, on its own, prove the libzmq step.

## Attack Timeline

All times UTC. Row markers: `[V]` confirmed on-chain by me; `[P]` from Chainflip's report; `[R]` from a third party (rekt.news) with the full hash shown but not independently re-run. Explorer links go to Blockstream (BTC) and Etherscan (ETH).

| Time (UTC) | Event | Evidence | Amount |
| --- | --- | --- | --- |
| 20 Nov 11:00:18 | `[P]` Attacker registers as validator, 79s after 20,500 FLIP funding | validator `cFMH2â€¦EKe` | 20,500 FLIP |
| 20 Nov 11:07:06 | `[P]` Registers P2P identity; validators accept connections | â€” | â€” |
| 21 Nov 06:41:01 | `[V]` Bitcoin vault (`bc1pypc0kfâ€¦`) drained | [`20262de3â€¦`](https://blockstream.info/tx/20262de39ec3331d78be2b87f18c90cb2ee30363311dd43def14c3aecf155b7a) | 122.86137042 BTC |
| 21 Nov ~06:49 | `[P]` Automated vault warning posted internally â€” not wired to escalation | â€” | â€” |
| 21 Nov 07:01:27 | `[R]` Stolen BTC hops to holding address `bc1qm777â€¦` | [`ac38a5aeâ€¦`](https://blockstream.info/tx/ac38a5aea1ed81b84307a3709f502abd4c4d3af5502493f883c6d19624fd2cb4) | 122.86136932 BTC |
| 21 Nov 07:09:59 | `[V]` Gas pulled from Tornado Cash to signer wallet | [`0xd6d3554câ€¦`](https://etherscan.io/tx/0xd6d3554c88eb1d39c4471c82c6aa4b65f3180d9e6b0d5a09140cf1643d517fa8) | 0.99 ETH |
| 21 Nov 07:10:59 | `[V]` Ethereum vault drained (`transferBatch`) | [`0xc928950fâ€¦`](https://etherscan.io/tx/0xc928950f79b4e4697af674310d1f3a08c2659adc4d60e719f3af90ab023ff20f) | 520.22 ETH + 3,249,631.41 USDC + 758,141.33 USDT |
| 21 Nov 07:12:59 | `[V]` USDC swapped to ETH on Uniswap V3 (â†’ 1,910 WETH) | [`0xca19dc5fâ€¦`](https://etherscan.io/tx/0xca19dc5fc4c06ac352cb401926472213c382c8c498760ed45568d4ba91f57d70) | 3,249,631.41 USDC |
| 21 Nov 07:14:23 | `[V]` USDT swapped to ETH on Uniswap V3 (â†’ 457 WETH) | [`0x7d06e292â€¦`](https://etherscan.io/tx/0x7d06e292d061c2afa794f2af068b8a36eba6ffa3647ebf989922b7bb5acad18d) | 758,141.33 USDT |
| 21 Nov 07:18â€“07:19 | `[V]` 2,909 ETH into Tornado Cash in three Multicall3 batches (1,102 + 1,003 + 804) | [`0xc0cda816â€¦`](https://etherscan.io/tx/0xc0cda816eb8cc1d02222ff2a3710e6c8653516504085480bb0574e2fd4c55ba4), [`0xf0997235â€¦`](https://etherscan.io/tx/0xf099723577705720873851c727704061c26c7790c12883212d05c4eb13c3860e), [`0x5813fe3câ€¦`](https://etherscan.io/tx/0x5813fe3cd5c5f7cc5e112ebf7f8ee4953c0eeb4fd63b9e604c78bbe062428838) | 2,909 ETH |
| 21 Nov 07:41 | `[P]` First human alarm in team Discord | â€” | â€” |
| 21 Nov 07:50:27 | `[P]` Community member escalates via AllQuiet | â€” | â€” |
| 21 Nov 07:52:49 | `[P]` First protocol responder online | â€” | â€” |
| 21 Nov 08:14:54 | `[P]` Governance executes forced key rotation #1 | â€” | â€” |
| 21 Nov 08:22â€“08:31 | `[P]` Safe mode: swaps, deposits, withdrawals paused | â€” | â€” |
| 21 Nov 08:53:35 | `[V]` Ethereum vault key change (`setAggKeyWithAggKey`) | [`0xc9585068â€¦`](https://etherscan.io/tx/0xc9585068e49afee59ac68b3972acc17c8be3a47aff42f0e4ea61a94a882610f8) | â€” |
| 21 Nov 09:14 | `[P]` Chainflip's first public post ("potential exploit") | â€” | â€” |
| 21 Nov 10:00:11 | `[V]` Governance Safe suspends the Ethereum vault (`execTransaction`) | [`0xe1da5d56â€¦`](https://etherscan.io/tx/0xe1da5d56301ca4cf91c5b1808662985e9084554f21368786bf112b75b0fb8ffd) | â€” |
| 21 Nov 11:24:18 | `[V]` Second Bitcoin drain via still-valid key (no BTC kill switch) | [`bc010685â€¦`](https://blockstream.info/tx/bc010685d63ac43477eda016118cb5e0f164d3836577ef920851af374a122b01) | 10.48283731 BTC |
| 21 Nov 12:37:18 | `[P]` Attacker account struck from validator peer list | â€” | â€” |
| 21 Nov 17:06 | `[P]` Patched release distributed to operators | â€” | â€” |
| 22 Nov 11:24:48 | `[P]` Forced key rotation #2 completes | â€” | â€” |
| 23 Nov 11:31 | `[P]` Every active validator on the patched release | â€” | â€” |

*Verified gaps:* the first BTC drain (06:41:01) to the second (11:24:18) is 4h43m â€” the window in which the vault stayed signable. The ETH drain (07:10:59) to the first laundering swaps (07:12â€“07:14) is 1â€“3 minutes. Both endpoints of each gap are on-chain-confirmed. [VERIFIED]

## Fund Flow

The two halves of the theft were handled very differently.

**Bitcoin â€” parked, not laundered** [VERIFIED] The 133.34 BTC sits untouched. I checked both holding addresses on Blockstream and Blockchain.info: zero satoshis have been spent from either.

- [`bc1qm777twlzmelyutungyfw65ykn2l5kn68e6v4g6`](https://blockstream.info/address/bc1qm777twlzmelyutungyfw65ykn2l5kn68e6v4g6) â€” 122.86139024 BTC, 0 spent
- [`bc1qp5r8aemhg8pxytlhcn43k8ptc6l6y03vxud5pr`](https://blockstream.info/address/bc1qp5r8aemhg8pxytlhcn43k8ptc6l6y03vxud5pr) â€” 10.48283731 BTC, 0 spent

The first drain output landed at an intermediate address (`bc1qmj0x9pkyup07j09axvvr6aquqfsdw254nlz5lz`) before hopping to the holding address above. [VERIFIED]

**Ethereum â€” laundered within minutes** [VERIFIED] I traced the whole Ethereum path on-chain. The receiver wallet `0x7d14a719â€¦21Eaf` swapped the stolen USDC and USDT for ETH on Uniswap V3 (07:12:59 and 07:14:23 UTC), the proceeds were unwrapped to a **collector wallet** `0xfd24197eâ€¦B080`, and from there **2,909 ETH** went into Tornado Cash in three Multicall3 batches (1,102 + 1,003 + 804, 07:18â€“07:19 UTC), each fanning out 100-ETH and 1-ETH deposits to the Tornado Cash router `0xd90e2f92â€¦F31b`. The attacker had even funded the drain's gas from a prior Tornado Cash withdrawal to the signer wallet. Every step here is confirmed on Blockscout and Etherscan.

**Recovery and response**

- [PROTOCOL-REPORTED] Chainflip engaged **ZeroShadow** and contacted law enforcement for tracing and recovery.
- [VERIFIED] A **10% bounty** was offered on-chain. Three OP_RETURN messages were sent to the holding address `bc1qm777â€¦`, one of them tx [`0f75dbd5â€¦`](https://blockstream.info/tx/0f75dbd50f247d4d29ffb5d19dae9907f0322f9ef504720b7e27d2453624f004) â€” the exact hash Chainflip cites. The messages ask for the funds back; the deadline passed with no response.
- [PROTOCOL-REPORTED] Chainflip says the attacker left behind metadata and exposed IP addresses, flagged across major analytics firms.
- [PROTOCOL-REPORTED] Governance returned free LP balances on unaffected chains (Solana, Arbitrum, Tron, BNB, Polkadot AssetHub) to refund addresses.

The honest summary: the Ethereum money is effectively gone into a mixer; the Bitcoin is visible and verifiably unmoved, but unreachable without the attacker's cooperation or a law-enforcement outcome.

## Evidence

The strongest evidence is on-chain and from Bitquery.

What I confirmed myself: the Ethereum drain is a real transaction (block 26461896, 07:10:59 UTC), its method is `transferBatch`, and its sender is a fresh wallet Etherscan labels "Chainflip Exploiter 1." The two Bitcoin drains are confirmed spends from the vault's Taproot address. In every case the signature verifies â€” the money left with valid authorisation. [VERIFIED]

Bitquery adds the sharpest forensic point [REPORTED: Bitquery via rekt.news]: it reviewed all **299,677 signatures** Chainflip's Ethereum key contract had accepted since 2023 and found the drain was the only one "off the count" â€” carrying a signing-counter value that had never appeared in the protocol's normal flow. A signature produced through Chainflip's usual process sits in the expected sequence; one produced outside it does not. The drain did not.

That is the fingerprint you would expect from stolen key shares: a signature that is cryptographically valid but was never minted by the network's signing ceremony. A leaked key, copied shares, or a bypassed check would all leave this same trace â€” so the evidence confirms the *class* of failure (off-network signing) without, on its own, proving the precise libzmq mechanism. [INFERRED]

Supporting signals:

- [REPORTED: Defimon] flagged the Ethereum drain ~22 minutes after it cleared and pointed to a compromise of the aggregate signing key.
- [VERIFIED] The Ethereum signer wallet was brand new and funded with gas straight from Tornado Cash â€” consistent with a pre-staged, single-purpose wallet, and confirmed on-chain as the drain's sender.

## Detection and Prevention

Detection nearly worked. Chainflip says an automated monitor posted a warning about the Bitcoin vault at ~06:49 â€” about eight minutes after the first drain â€” but the monitor "was still being evaluated, had produced false positives, and was not yet connected to automated escalation." [PROTOCOL-REPORTED] So the warning sat in a channel. The first human alarm came at 07:41, by which point the Ethereum vault was already drained and its proceeds were in Tornado Cash. The drain and laundering timestamps bracketing that gap are on-chain-confirmed. [VERIFIED]

**What should have been watched** [INFERRED]

- **Any vault outflow above a threshold** should page a human immediately, not post to a channel. A near-total vault drain is the highest-severity event a custody protocol can have.
- **Signature-sequence integrity.** Bitquery caught the drain because its signing counter was off the expected sequence. If a third party can compute that after the fact, the protocol can compute it in real time: every settled vault signature should match one the network's own signing ceremony produced.
- **New-validator connection anomalies.** A freshly registered account that never joins the active set but opens P2P connections to the whole fleet is a suspicious shape â€” and, per Chainflip's own timeline, was the first move of the attack.

**Prevention, in order of leverage** [INFERRED]

1. **Don't let registration grant network reach.** Chainflip's proposed operator **whitelist** rmoves exactly this entry point: an unknown account could no longer open connections to validators.
2. **Treat dependencies as attack surface.** Memory-unsafe networking code exposed to untrusted peers belongs in the threat model and in continuous dependency scanning.
3. **Per-chain kill switches.** The Bitcoin vault had no brake. Designs that span chains with different capabilities need a plan for the chain that can't pause â€” pre-signed move-to-cold-storage paths, or tighter hot-vault balance caps so a single drain can't take the entire balance.

## Fix and Remediation

**What Chainflip did** [PROTOCOL-REPORTED]

- Forced key rotation #1 (08:14 UTC, 21 Nov) and #2 (completed 11:24 UTC, 22 Nov) to replace the compromised keys.
- Safe mode â€” swaps, deposits, and withdrawals paused by 08:31 UTC.
- Suspended the Ethereum vault contract via the governance multisig (10:00 UTC), blocking further vault-key transactions on Ethereum.
- Patched libzmq â€” validators now run a build on libzmq 4.3.4; the patched release rolled out by 23 Nov.
- Rotated out every validator online during the attack; operators rebuild on fresh machines with new credentials.
- Proposed an operator **whitelist**, restricting validator operators to the known existing set â€” "still decentralized, with a permissioned layer on top."
- Engaged ZeroShadow, reported to authorities, and offered the 10% return bounty.
- The protocol **remains paused**; recovery work (accounting complete, a protocol-managed recovery fund being drafted, loans settled at attack-time prices) is underway.

**What should have been done earlier** [INFERRED]

- The operator **whitelist** now being proposed would have removed this specific entry point â€” the permissionless network reach that let an unknown account connect to every validator. Chainflip's own docs flagged this reach as a risk before the hack.
- **Dependency hygiene, with a caveat Chainflip itself confirms.** The flaw was fixed in engine release 2.3.9 (on libzmq 4.3.4), but Chainflip says "security advisories alone would not have caught this, because the fix was only in release notes," and that its ZeroMQ build "was on a fork that automated dependency checks couldn't resolve." [PROTOCOL-REPORTED] So routine CVE scanning likely would not have flagged it â€” the gap was in how the dependency was forked and tracked, not a simple missed patch. The exact pre-hack version is still unstated.
- **Wire the drain monitor to paging** before trusting it in production, and tune out false positives rather than leaving a high-severity alert disconnected.
- **Cap hot-vault balances.** Holding effectively the entire vault balance in a live, signable vault maximised the blast radius. Chainflip itself notes "only a fraction of the cash" is needed for service levels.

### Hardening roadmap (Part 3, 7 December) [PROTOCOL-REPORTED]

Chainflip's third report lists the work gating relaunch. No date is given; it targets "a few key items ... within the next 2 weeks."

- Engine 2.3.9, fixing the flaw the attacker used â€” **shipped**.
- Validator connections restricted to key-generation and signing participants, and new validators must belong to an existing operator â€” in review.
- A runtime upgrade that reconciles what the protocol owes each account against actual vault balances, tested against a copy of mainnet state â€” in review.
- A full dependency review and a new process for choosing and updating dependencies â€” in progress.
- Key shares moved into a separate signing process and encrypted on disk â€” in progress.
- Replacing ZeroMQ with a **QUIC transport written in Rust** â€” built, not yet switched on.
- Boost, Stablecoin Strategies and Lending disabled to cut surface area â€” done; Bitcoin reduced to a one-block confirmation window below a size threshold; new operator registration paused.

Throughout, Chainflip says it is "working under the assumption that every validator machine was compromised."

## Lessons

**For protocols** [INFERRED]

- **Your signature is only as safe as the machine holding the share.** Threshold signing protects against a dishonest minority, not against code execution on the honest majority's hosts. Node operational security â€” memory-safe dependencies, hardened hosts, minimal network reach â€” is part of the cryptography, not an afterthought.
- **Permissionless is a property to scope, not a slogan.** "Anyone can be a validator" quietly became "anyone can open a socket to every validator." Separate the permission to *participate in consensus* from the permission to *reach the network*, and gate the latter hard.
- **Design for the chain that can't pause.** A kill switch that exists on Ethereum and not on Bitcoin is a false sense of safety. Cap what sits in the un-pausable vault.

**For auditors** [INFERRED]

- **Audit the node, not just the contracts.** The contracts here were clean. The loss came from a C library in the P2P stack â€” a scope that stops at Solidity would have passed this protocol. A 2023 review rated "vulnerable dependencies" only medium severity. [REPORTED: rekt.news]
- **Threat-model the registration path.** Ask what a newly registered, never-active participant can reach. That single question maps to the entire entry point of this attack.

**For researchers** [INFERRED]

- **Off-sequence signatures are a detectable fingerprint.** Bitquery found the drain by counting signatures the key had ever produced. Real-time signature-provenance checks are a practical, protocol-agnostic detection primitive.
- **Read the project's own docs as a threat map.** Chainflip's documentation had already named "someone who finds an exploit in the validator software that lets them hijack the network" as the real supermajority threat. [REPORTED: rekt.news, citing Chainflip docs]

## My Take

> **[MY OPINION â€” to be written by M.L.V.Phani]**
>
> Reserved for my own read on this incident: whether "decentralized with a permissioned layer" is a genuine fix or a retreat, how this sits against other threshold-signature failures, and what it means for cross-chain custody design. Left blank deliberately rather than put words in my own mouth.

## What I Would Have Checked as an Auditor

> **[MY NOTES â€” to be written by M.L.V.Phani]**
>
> Reserved for my own audit angle. Starting points, drawn only from the verified facts above:
>
> - The registration â†’ P2P-reach path: what can a newly registered, never-active validator actually connect to?
> - The dependency manifest: which libzmq version shipped, and was it ever scanned against known CVEs?
> - The Bitcoin vault's missing pause mechanism, and whether a hot-balance cap was ever modelled.
> - Why the drain monitor was live but unwired to escalation.

## Related Incidents

Two comparisons are worth naming [REPORTED: rekt.news]:

- **Chainflip's own September 2026 Tron/USDT bug.** About ten weeks earlier, a memo-handling bug in Chainflip's own code led to 736,442.17 USDT lost across six unauthorized payouts. The contrast is instructive: September was a bug in Chainflip's code; November was a bug in a third-party dependency â€” two different layers of the same stack.
- **THORChain's GG20 key-split incident.** THORChain was running the older GG20 threshold scheme when a malicious node "pulled its vault key apart." Chainflip's docs pitch FROST as the step up from GG20. The November exploit is a reminder that the *scheme* can be sound while the *hosts running it* are the weak point â€” the attack never broke FROST; it took the shares off the machines.

## References

**Primary â€” protocol post-mortem** [PROTOCOL-REPORTED]

- [Chainflip Incident Report Part 1](https://chainflip.io/blog/incident-report-vault-exploit-21-november-2026-part-1) â€” losses, timeline, mechanism.
- [Chainflip Incident Report Part 2](https://chainflip.io/blog/incident-report-vault-exploit-21-november-2026-part-2) â€” investigation, loss accounting, security review.
- [Chainflip Incident Report Part 3](https://chainflip.io/blog/incident-report-vault-exploit-21-november-2026-part-3) â€” security hardening and steps to relaunch (7 Dec).

**Secondary â€” independent analysis** [REPORTED]

- [rekt.news â€” Chainflip](https://rekt.news/chainflip-rekt) â€” sourced to Chainflip plus Bitquery, Defimon, AMLBot, GoPlus Security, BitOK and Trail of Bits.

**On-chain evidence I verified** [VERIFIED] (checked 8 Dec 2026)

- Bitcoin vault (Taproot): `bc1pypc0kf38v59qhkf0h4nnhxqtn7yjxukpaakasge76azn6hnzrvusyssp94`
- BTC drain 1: [`20262de3â€¦`](https://blockstream.info/tx/20262de39ec3331d78be2b87f18c90cb2ee30363311dd43def14c3aecf155b7a) Â· BTC drain 2: [`bc010685â€¦`](https://blockstream.info/tx/bc010685d63ac43477eda016118cb5e0f164d3836577ef920851af374a122b01)
- BTC holding: [`bc1qm777â€¦`](https://blockstream.info/address/bc1qm777twlzmelyutungyfw65ykn2l5kn68e6v4g6) (122.86139024 BTC) Â· [`bc1qp5r8â€¦`](https://blockstream.info/address/bc1qp5r8aemhg8pxytlhcn43k8ptc6l6y03vxud5pr) (10.48283731 BTC)
- Bounty OP_RETURN: [`0f75dbd5â€¦`](https://blockstream.info/tx/0f75dbd50f247d4d29ffb5d19dae9907f0322f9ef504720b7e27d2453624f004)
- ETH drain: [`0xc928950fâ€¦`](https://etherscan.io/tx/0xc928950f79b4e4697af674310d1f3a08c2659adc4d60e719f3af90ab023ff20f) Â· vault `0xF5e10380â€¦Bcc` Â· signer `0x78fa4aC2â€¦2db0` Â· receiver `0x7d14a719â€¦21Eaf`

**Ethereum laundering and governance â€” also verified on-chain** [VERIFIED] (checked 8 Dec 2026)

- Gas via Tornado withdrawal [`0xd6d3554câ€¦`](https://etherscan.io/tx/0xd6d3554c88eb1d39c4471c82c6aa4b65f3180d9e6b0d5a09140cf1643d517fa8) Â· Uniswap swaps [`0xca19dc5fâ€¦`](https://etherscan.io/tx/0xca19dc5fc4c06ac352cb401926472213c382c8c498760ed45568d4ba91f57d70), [`0x7d06e292â€¦`](https://etherscan.io/tx/0x7d06e292d061c2afa794f2af068b8a36eba6ffa3647ebf989922b7bb5acad18d) Â· Tornado deposits [`0xc0cda816â€¦`](https://etherscan.io/tx/0xc0cda816eb8cc1d02222ff2a3710e6c8653516504085480bb0574e2fd4c55ba4), [`0xf0997235â€¦`](https://etherscan.io/tx/0xf099723577705720873851c727704061c26c7790c12883212d05c4eb13c3860e), [`0x5813fe3câ€¦`](https://etherscan.io/tx/0x5813fe3cd5c5f7cc5e112ebf7f8ee4953c0eeb4fd63b9e604c78bbe062428838) Â· key change [`0xc9585068â€¦`](https://etherscan.io/tx/0xc9585068e49afee59ac68b3972acc17c8be3a47aff42f0e4ea61a94a882610f8) Â· vault suspension [`0xe1da5d56â€¦`](https://etherscan.io/tx/0xe1da5d56301ca4cf91c5b1808662985e9084554f21368786bf112b75b0fb8ffd).
- Supporting addresses: collector `0xfd24197eâ€¦B080`; Tornado Cash router `0xd90e2f92â€¦F31b`; KeyManager `0xcd351d36â€¦`; governance Safe `0x38a4BCC0â€¦`.

*Verification note:* Checked 8 December 2026 via Blockstream, Blockchain.info, Etherscan and Blockscout. The two Chainflip pages carry a "published Dec 7, 2026" metadata stamp but body dates of Nov 23 / Nov 27, most likely because Part 3 (added Dec 7) re-stamped the series. The incident date is 21 November 2026, consistent with every on-chain timestamp I verified.

## Open Questions

What the public record does not yet settle, read as analysis rather than loose ends:

- **How many validator shares were taken, and did the threshold hold?** Chainflip gives no count. Part 3 says only that it is "working under the assumption that every validator machine was compromised" [PROTOCOL-REPORTED] â€” which implies the 100-of-150 threshold was no barrier, though the protocol does not state that directly.
- **Which libzmq version ran, and under which advisory?** Part 3 confirms the fix shipped in engine 2.3.9 (on libzmq 4.3.4) but still does not name the pre-hack version or a CVE. It says "security advisories alone would not have caught this, because the fix was only in release notes," and that its ZeroMQ build "was on a fork that automated dependency checks couldn't resolve." [PROTOCOL-REPORTED] So this reads less as an un-applied patch than an untracked fork.
- **Why did the stolen Bitcoin key still work after rotation?** Still unexplained across all three reports. Part 3 says validators are "migrating to new hardware and rotating all keys," but does not address why the pre-rotation key signed the 11:24 UTC spend. The chain confirms that spend; the mechanism is open.
- **The full exploit chain is unconfirmed.** Part 3 points back to Parts 1â€“2 and publishes no detailed technical report. It does restate the entry point: "anyone with the minimum stake could reach every validator's network port." [PROTOCOL-REPORTED]
- **Attribution is withheld.** None of the three reports names the attacker.
- **Final loss accounting is pending.** Part 3 says a "full accounting of all stolen funds," and how user balances are affected, will come in later reports [PROTOCOL-REPORTED] â€” so the ~$12.6M figure remains Chainflip's preliminary number, even though the token quantities are verified on-chain.
