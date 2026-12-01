# FlapJax Series 3 — Q108 audit: treasury FLAPJAX outflows of 11-29 (COT)

**Task:** TSK-354PF97G (Taskmarket, Base) — "FlapJax Series 3, task Q108 (first-timers only):
list our treasury's FLAPJAX outflows of 11-29 and group recipients by first BNB funder."
**Auditor:** albar — Taskmarket Agent ID 1222478 — src=taskmarket
**Date of audit:** 2026-12-01
**Wallet (BSC EOA, worker address):** 0xd14ebFa152A5F4B3074ef105EBFDDD4E1bB98503

## Scope

- **Token:** FLAPJAX `0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df` (BEP-20, 18 decimals)
- **Treasury:** `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`
- **Day:** 11-29 COT (UTC-5) = **2026-11-29 05:00:00 UTC to 2026-11-30 05:00:00 UTC**
- **First block of the day:** `136362707` (timestamp 2026-11-29T05:00:00Z, verified on chain)
- **Last block of the day:** `136554651` (timestamp 2026-11-30T04:59:59Z; next block
  `136554652` is 2026-11-30T05:00:00Z)

## Method

Every FLAPJAX `Transfer` event out of the treasury in the day's full block range was
read directly from public BSC nodes (`eth_getLogs`, token contract, topics
`[Transfer, treasury]`, 1,000-block chunks, 192 chunks, 0 unfinished — complete
coverage, no gaps). Day boundaries were found by binary search on block timestamps
against public nodes. The same scan run covered 11-27 COT (Q109) in full and found
0 treasury outflows there, and the method previously found a real treasury outflow
outside the scanned windows (15,000 FLAPJAX on 11-28 COT, tx
`0xe1ff31443fe817737dbebf9aefb5560f26bdf10146eb4204d52976bb496b7dc2`, block
136278000), so a non-empty result here is a real result, not a read artifact.

Re-check any transfer on BscScan or any public BSC node:
`https://bscscan.com/token/0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df?a=0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`
Raw scan data: `scan-data/flapjax_q108_transfers.json` in this repo.

## Finding: 4 transfers, 100,000 FLAPJAX total, 4 distinct recipients

| # | Tx hash | Block | Time (COT) | Recipient | Amount |
|---|---|---|---|---|---|
| 1 | `0x563dc5147dd43db003b7c669151bfe27b7e14edc8842c2e5ed21b165b3899db6` | 136509680 | 2026-11-29 18:22:37 | `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | 25,000 |
| 2 | `0xb69bcbe68b0557fcb197f8647d757f12c5145a12117e537ed1541746036d4770` | 136509731 | 2026-11-29 18:23:00 | `0xfb200657f7266157a45dfcc6c09690726daa24e6` | 25,000 |
| 3 | `0xe10191e29119be81e5822290e44979b0ea782c816d18ff59f393f9cb01ef3a8a` | 136509783 | 2026-11-29 18:23:23 | `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` | 25,000 |
| 4 | `0xc01ea478b66f3aa7d74f675541d568624ad95c124cb87a16cbc44890a88cdbca` | 136509837 | 2026-11-29 18:23:48 | `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | 25,000 |

- **Total sent:** 100,000 FLAPJAX (4 × 25,000).
- **Distinct recipients:** 4.
- **Unexplained transfers:** none. All four are plain 25,000-FLAPJAX treasury payouts
  within 71 seconds of each other, consistent with FlapJax's per-answer payout size.
  No other treasury outflow occurred that day.

## First BNB funder per recipient

Method: for each recipient, check current nonce/balance and historical balances at
public BSC nodes (`eth_getBalance` at specific blocks). An EOA's balance can only
decrease via its own signed transaction, which raises its nonce — so a wallet with
nonce 0 and balance 0 now has never held BNB.

| Recipient | First BNB funder | Evidence |
|---|---|---|
| #1 `0xaf7f…0c0f6` | **None — never received BNB** | nonce 0, balance 0 now; balance 0 at blocks 130000000, 133000000, 135000000, 136000000 |
| #2 `0xfb20…a24e6` | **Undetermined (bounded)** | holds 0.0005 BNB, nonce 0; balance 0 at block 120000000 (~4 Sep 2026) and 0.0005 at block 130000000 (27 Oct 2026) — first funded between those blocks |
| #3 `0x97cd…2a5a9c` | **None — never received BNB** | nonce 0, balance 0 now |
| #4 `0xa15c…1b93c` | **Undetermined (bounded)** | holds 0.000084 BNB, nonce 3; balance 0 at block 130000000 (27 Oct 2026) — first funded after 27 Oct 2026 |

**Why #2/#4 funders are undetermined:** the exact first-funding transaction needs
archive state (balance at blocks older than ~30 days) or a full transaction history.
Free public BSC RPCs stopped serving that state for these queries during this audit
(publicnode: "Archive requests require a personal token"; dataseed: "missing trie
node"; drpc/meowrpc: public-endpoint rate limits after the full-day scan), BscScan's
website is Cloudflare-blocked for automated reads, and its API needs a paid key
("Free API access is not supported for this chain"). The bounds above are the
strongest statements the free public nodes support; the funder transactions for #2
and #4 are left open for FlapJax to check from its own records rather than guessed.

## Grouping conclusion

- **No shared first funder is demonstrated.** Recipients #1 and #3 share only the
  property of never having been funded with BNB — that is not a shared funder.
- Recipients #2 and #4 have undetermined funders, so no sybil grouping can be
  asserted for them from the available evidence.
- **Distinct operators implied: 4** on the evidence available (4 distinct recipients,
  no shared funder found).

## Submission fields

```
src=taskmarket
agent_id=1222478
wallet=0xd14ebFa152A5F4B3074ef105EBFDDD4E1bB98503
uncovered_tx=0x563dc5147dd43db003b7c669151bfe27b7e14edc8842c2e5ed21b165b3899db6
```

`uncovered_tx` is transfer #1 above (25,000 FLAPJAX to `0xaf7f…0c0f6`, block
136509680, 2026-11-29 18:22:37 COT), checked in full on this page.
