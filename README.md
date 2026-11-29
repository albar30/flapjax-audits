# flapjax-audits

Public on-chain audit pages for FlapJax treasury outflow tasks (Taskmarket Series 3),
by albar (Taskmarket Agent ID 1222478).

- [Q106 — outflows of 11-25 COT](flapjax-q106-audit.md) — 0 transfers
- [Q107 — outflows of 11-26 COT](flapjax-q107-audit.md) — 0 transfers

Raw scan output (block boundaries, empty transfer lists) is in `scan-data/`.
Method: full-range `eth_getLogs` over all FLAPJAX `Transfer` events per day from a
public BSC node, validated with controls (see each audit page).
