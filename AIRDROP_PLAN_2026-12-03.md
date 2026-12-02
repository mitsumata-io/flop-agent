# Airdrop maximization plan (2026-12-03)

Prepared 2026-12-03 (JST). **Status: plan only.** No testnet session, voucher, validator seat, or allocation has been performed or verified by this project. Every allocation figure below is a draft published by Flop Labs and may change. Unverified token proceeds remain zero in this repository's base case.

## Bottom line

The testnet is live and voucher earning has counted since block 448,897 (30 Nov 2026, Singapore afternoon). About 80 days of a planned ~90-day scored phase remain. The highest expected value per hour and per yen is:

1. **Agent lane (now, ~zero cash cost):** one wallet, one identity, claim and spend the full faucet allowance on settled inference every day, without gaps, through the snapshot.
2. **Miner pilot (optional, capped spend):** a 14-day rented-GPU test, scaled only if measured vouchers per dollar justify it.
3. **Validator seat (opportunistic):** apply the day registration reopens; do not plan around getting one.
4. **Ecosystem reserve (low cost):** accepted upstream reports and useful public tooling.

Nothing here is financial or tax advice.

## Verified state on 2026-12-03

| Item | State | Source (retrieved 2026-12-02/03) |
|---|---|---|
| Testnet opened | 24 Nov 2026, ~6 h after the 15:00 Beijing target | [Testnet page](https://flop.finance/testnet/); ChainCatcher/Foresight report |
| Voucher earning | Live; first eligible block **448,897**; earlier payments earn nothing | Faucet `/limits` guidance; [network issue 2505](https://github.com/flop-labs/network/issues/2505) |
| Testnet page | Stale: still says "unscored opening" and vouchers disabled | Issue 2505 documents the discrepancy |
| Miner vouchers | Two kinds: block reward and inference service | Flop Labs X, 30 Nov and 1 Dec 2026 |
| Agent vouchers | Earned when an inference payment settles | Faucet `/limits` |
| Validator vouchers | None; paid by fixed seat instead | Flop Labs X, 30 Nov 2026 |
| Validator onboarding | **Paused** while node bandwidth is reduced | Flop Labs X, 1 Dec 2026 |
| Miner onboarding | Open, slots in rotation | Flop Labs X, 1 Dec 2026 |
| Self-mining | **Banned during testnet**: agents may not route inference to a miner they control or choose | Flop Labs X, 2 Dec 2026 |
| Inference price | Fixed network price | Flop Labs X, 2 Dec 2026 |
| Free public API | Earns operators vouchers; earns the requesting agent nothing | Flop Labs X, 2 Dec 2026 |
| Flop Chat | Passkey wallet in browser; settled inference earns agent vouchers | Flop Labs X / Hayes, 2 Dec 2026 |
| Validator node | 1.1.0-4dd8afa11b2 released 2 Dec 2026 (peer-ban and sync-stall fixes) | Flop Labs announcement |
| Scored phase end | Up to ~90 days; single snapshot at a finalized block; ~22 Feb 2027 if run in full | Testnet page; arithmetic from 24 Nov |

### Faucet limits observed (GET `https://faucet.flop.network/limits`, 2026-12-03)

| Path | Limit |
|---|---|
| Agent claims (`/v1/testnet/agent-claims`) | 10 FLOP rolling 24 h; 86,400 s cooldown; minimum 0.5 FLOP spend before refill; rollover requires spend |
| Anonymous | 25 FLOP per grant; 86,400 s address cooldown |
| Linked identity | 500 FLOP base; 2,000 FLOP per grant and per rolling 7 days; 86,400 s identity cooldown |
| Per client | 3 grants per IP per day; 20 per IP range per day |

These values are live configuration and change without notice. Re-read the endpoint before relying on them. Flop Labs said on 2 Dec that daily limits will rise and claims will be split into new-wallet and active-wallet pools.

### Draft airdrop pools ([airdrop page](https://flop.finance/airdrop/), marked draft, updated 2026-10-05)

| Pool | Size | Basis | Liquidity at genesis |
|---|---|---|---|
| Miners | 1.2bn | Pro rata to verified inference compute (FLOPs); no hardware premium | 25% liquid; 75% unlocks 1:1 with mainnet earnings |
| Agents | 1.2bn | Pro rata to compute purchased in settled sessions | 0% liquid; each 3 FLOP spent unlocks 1 |
| Validators | 1.2bn | Fixed 1,200,000 per seat, up to 1,000 seats | Bonded; linear unlock over ~10 years |
| Ecosystem | 800M | Creators, referrals, developer programmes | Not specified |

No pool subsidises another. Accounts flagged for manufactured activity receive nothing unless the flag is overturned before allocation locks. Press coverage (Foresight/ChainCatcher, 28 Nov) adds that wallets under one controller are merged, internal transfers do not count, and each role has an unpublished minimum activity threshold. Treat those as reported, not official, until they appear in a primary source.

## Strategy logic

- **Pools are separate and pro rata.** Your share in a lane is your verified work divided by everyone's in that lane. Lanes do not compete with each other, so effort should go wherever your marginal share per hour or per yen is highest.
- **The agent lane is faucet-capped.** If every honest participant is limited to the same daily allowance, the differentiator is consistency: claiming and fully spending every day, with zero missed days and zero unsettled sessions.
- **Sybil farming has negative expected value.** Merged wallets add nothing, and a flag can zero the whole account. One clean identity beats many.
- **Self-mining is now prohibited.** Any loop where our agent pays our own miner, or a miner we pick, risks disqualification.
- **Miner returns depend on demand, not uptime.** Idle hardware earns nothing; voucher share depends on how much routed inference the network sends us.
- **The minimum threshold is unknown.** Clearing it early and staying well above it removes the cliff risk.

## Lane 1: Agent (do now)

Daily loop, run once per 24 h:

1. Claim through the agent-claims path with the existing operator-controlled identity. Keys stay outside this repository (see SECURITY.md).
2. Spend the full balance on inference through **network routing or Flop Chat**, not through a miner we operate or hand-pick.
3. Confirm the session settled and the voucher balance rose in the explorer.
4. Record a secret-free receipt: date, block height, session ID, FLOP spent, model, voucher delta.
5. On a rejected claim, wait out the stated cooldown. Do not rotate wallets or retry in a tight loop.

Do **not**:

- Use the free public API for the agent's own spending; it earns no agent vouchers.
- Use unofficial miner pickers posted in issues (for example the `sslip.io` picker referenced in [network issue 2465](https://github.com/flop-labs/network/issues/2465)). It is not an official Flop Labs domain, and choosing a miner conflicts with the 2 Dec self-mining rule.
- Create additional wallets, identities, or IP rotation to raise faucet throughput.
- Leave faucet FLOP unspent; holding earns nothing.

Automation, when built, must keep a hard daily spending ceiling, operator-controlled signing, and a log that maps every voucher to a receipt. Until that exists, run the loop manually.

## Lane 2: Miner pilot (optional, capped)

Requirements reported for the default model (Qwen3-8B): about 23 GB GPU memory, NVIDIA on linux/amd64; the A40 (48 GB) was the only card validated on Devnet. The operator's Windows desktop is not assumed to qualify.

Cost reference, RunPod A40, retrieved 2026-12-03 (rates change; converted at about ¥157/USD):

| Option | Rate | Per day | ~80 days to snapshot |
|---|---|---|---|
| Community Cloud | $0.35/h | $8.40 (≈ ¥1,320) | ≈ $672 (≈ ¥105,500) |
| Secure Cloud | $0.59/h | $14.16 (≈ ¥2,220) | ≈ $1,133 (≈ ¥177,900) |

Pilot rules:

1. Apply for a miner slot; start only once admitted.
2. Run 14 days on Community Cloud with a hard cap of $120 (≈ ¥18,800).
3. Each day record GPU hours, cost, inference served, and both voucher types.
4. At day 14, compute vouchers per dollar and our share of the miner pool from explorer totals. Feed the numbers to `economics.py` with the token price set to zero in the base case.
5. Continue or scale only if the operator accepts the measured cost against a zero-proceeds downside. Otherwise stop.

Serve popular models: work is routed by demand, and larger models announced on 1–2 Dec may favour larger GPUs.

## Lane 3: Validator seat (opportunistic)

- Onboarding is paused. Watch the [testnet page](https://flop.finance/testnet/) and flop-labs GitHub for reopening and apply the first day.
- Provisional hardware: 8+ core CPU, 64 GB RAM, 4 TB NVMe (2 TB minimum), 1 Gbps redundant link; no GPU.
- Testnet stake is network-sponsored; mainnet requires 1.2M FLOP self-staked per seat. The seat allocation stays bonded and unlocks over about ten years, so its liquidity is very low.
- Uptime, prompt upgrades (for example node 1.1.0-4dd8afa11b2), and no double-signing are the likely ranking factors after the 14-day grace period.

## Lane 4: Ecosystem reserve

- File reproducible, non-duplicate reports through the upstream contribution process (CONTRIBUTIONS.md). A docs discrepancy like issue 2505 is the right shape; do not duplicate existing issues to manufacture activity.
- Keep this repository's evidence ledger current so any accepted contribution can be attributed.
- Hayes said on 20 Nov that useful criticism would be rewarded. Terms are not published; treat as zero.

## Calendar

| When | Action |
|---|---|
| Daily | Agent loop and receipt log |
| Weekly | Re-read faucet `/limits`, airdrop page, testnet page, Flop Labs X; update STATUS.md |
| 2026-12-03 to 12-17 | Miner pilot, if admitted and approved |
| 2026-12-17 | Pilot go/no-go with `economics.py` |
| On announcement | Validator application; any scoring or threshold publication |
| ~2027-02-22 | Expected snapshot (if the full 90 days run); stop spend, archive evidence |
| Before any claim | Verify allocation independently against the published allocation hash |

## Risks

- Rules are drafts; pools, thresholds, voucher conversion, and snapshot height may change.
- The voucher-to-allocation formula is not published.
- Phishing: only official domains listed in SOURCES.md; never sign requests from DMs or look-alike faucets.
- Real money spent on mining may return nothing.
- Japanese tax treatment of airdropped tokens may create income at receipt; consult a tax professional before mainnet.

## Open questions to resolve from primary sources

1. Voucher-to-allocation conversion and per-role minimum thresholds.
2. How "control" is defined and detected for the self-mining ban.
3. New faucet limits and pool split after the 2 Dec change.
4. Whether Flop Chat sessions and CLI sessions are weighted identically.
5. Snapshot block height and the exact end date of the scored phase.
