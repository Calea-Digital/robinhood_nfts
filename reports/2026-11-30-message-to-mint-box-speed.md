Hi all,

Thanks for testing the box. You're right that 20 minutes is too long. Below: where the time goes, answers to your two questions, and the fix, which is ready. With it, a result shows about a minute after opening, and a winner can claim about 3–5 minutes after opening. No contract changes, nothing to redeploy.

**Where the 20 minutes go**

Measured on mainnet on 30 November:

| Step | Time |
|---|---|
| Holder opens a box on Robinhood Chain | ~1 s |
| **Worker waits until that block is `finalized`** | **~19 min** |
| Worker relays the opening to the draw on Arbitrum One | 2–5 s |
| Chainlink answers (86 requests on our lane in the last 3 hours: 2 s median, 3 s slowest) | ~2 s |
| Page shows the result | ~2 s |
| **Worker waits until the win's block is `finalized` on Arbitrum One** | **~20 min** |
| Worker signs the ticket; page shows it | ≤15 s |

So a result takes about 20 minutes and a ticket about 40. On the testnets `finalized` trails by about 15 minutes, which matches what you saw.

Both waits come from the worker change of 19 November (commit `73e6067`, "enforce worker finality"). On Robinhood Chain and Arbitrum One, `finalized` means the block's batch is on Ethereum **and** Ethereum has finalised it. Ethereum's own finality is about 13 minutes, and it is paid twice in a row. Everything else adds up to under 15 seconds.

**Your two questions**

1. *Relay from `latest` and keep finality for tickets?* It would show results in about 10 seconds. But tickets would still take about 20 minutes, and it would bring back the exposure in question 2, which has no recovery. We don't recommend it as stated. The fix below is about a minute slower on results and much faster on tickets.

2. *If a relayed opening were reorged out on Robinhood Chain, what happens on the draw?* The draw doesn't notice. It has recorded opening N (bear T, opener A) and expects N+1. On Robinhood Chain the box's count rolls back and bear T can be opened again. Then one of three things happens:
   - The same transaction comes back at index N. No harm.
   - Another bear takes index N on the box. The draw never draws it, so that holder waits forever. T's result stands on the draw with no opening behind it, and if it won, a prize is paid for it.
   - Bear T opens again in the same cycle, at index M: the holder retries, or the dropped transaction lands later. The draw refuses M (`AlreadyResolved`), and since it accepts only the next index, **every later opening in the cycle is stuck for good**.

   **Recovery today:** none. The draw has no skip, void or re-request; only `resolve` moves it forward. A replacement draw restarts the cycle's prize pool and prize numbering, which no longer match the vaults.

   **Smallest change that would add one:** a contract change, an owner-only `voidOpening(openIndex)` that moves the draw past a stuck opening without requesting a number. It needs a new review, and it lets the admin deny an opening its draw (visibly, on-chain). With the fix below this case can't happen in practice, so we don't propose it.

**The fix: wait until the block is posted to Ethereum, not until Ethereum finalises it**

Robinhood Chain and Arbitrum One both serve Arbitrum's NodeInterface (`0x…C8`), which tells whether a block's batch is on Ethereum yet. From that moment the sequencer can no longer drop or reorder the block. Only an Ethereum reorg could, and the same batch would simply be posted again. This keeps the protection the 19 November change was after, without the ~13-minute wait for Ethereum finality.

- **Worker:**
  - Each chain is now read at its *settled head*: the newest block posted to Ethereum.
  - Chains without NodeInterface (Ethereum, Base) are read at `finalized`.
  - It still never acts on `latest`, and it still checks every checkpoint before it relays or signs.
  - If NodeInterface stops answering, the worker falls back to the finalised head: it slows down but never stops. A new `head-lagging` alarm says so.
  - Log searches re-read the last 6,000 blocks, so a win or claim that an RPC's log index serves late is still found.
  - Receipts are polled every 250 ms instead of every 4 s, which saves about 3 s on every relay.
  - It logs which mode each chain uses on its first pass.
- **Box page:**
  - While an opening is being relayed, it now says it is being posted to Ethereum, about a minute.
  - Once a win shows, it checks for the ticket every 3 seconds instead of every 15, for up to 15 minutes after the opening.
  - The "about a minute" ticket note now says "usually within three minutes".
- **Checks:**
  - box-worker: 53 tests pass, 16 of them new. Among them is a fake Nitro node, so viem's real error handling is covered.
  - webapp: 153 tests and the production build pass.
  - The change had an independent code review and an adversarial pass. Every finding is fixed and tested.
  - Checked against the live Robinhood Chain, Arbitrum One, both testnets and Ethereum RPCs.
- **Pull request** into `release/1.5`: https://github.com/mintdotio/NFT/pull/57. It touches only `apps/box-worker` and the box page: no contracts, no dependencies, no lockfile change.
  - Your branch `mnt-1186-holder-hub-review-fixes` edits neighbouring lines (the stall default, the draw-head check, the box page), so whichever merges second needs a small merge.
  - The settled head never moves backwards, which covers the case that branch handles for the finalised head.

**New times, measured on 30 November**

| | Today | With the fix |
|---|---|---|
| Result shown | ~20 min | **~40 s – 1.6 min** (usually ~1.3 min) |
| Ticket ready, after the result | ~20 min | **~1.2 – 3.5 min** |
| Winner can claim, from opening | ~40 min | **~2 – 5 min** (usually ~3.5 min) |

Batches reached Ethereum after 32–96 s on Robinhood Chain and 35–200 s on Arbitrum One. Most holders don't win, so they are done once the result shows, in about a minute.

**The testnets are slower.** Robinhood testnet posted batches only every 3–6 minutes, so a result there takes about 3–7 minutes. That is a testnet effect; judge the speed by the mainnet figures.

**What you need to do**

1. Merge the pull request and redeploy the worker and the webapp.
2. Set `STALL_ALARM_SECONDS` explicitly: 300 on mainnet, 900 on staging. This replaces the 2700 in our go-live notes. Your `mnt-1186` branch raises the default to 1800, which would hide a real stall for half an hour.
3. After deploying, check the worker's first log lines. They must say *"once its batch is on the parent chain"* for Robinhood Chain and for Arbitrum. If one warns that the RPC *"serves no NodeInterface"*, that provider doesn't serve it, and that chain falls back to the slow finalised head (`head-lagging` fires): use another provider for it. The public RPCs serve it.
4. **Test it on staging before mainnet.** Open a few boxes on the testnet set and time them. Expect a result in about 3–7 minutes there, and a winner's ticket 1–3 minutes after that. To see a win, use the draw with a small playable count (`BEARS_TESTNET_DRAW_PLAYABLE=30`). Please send us the times you see, and any alarm the worker raises.
5. Close openings about 15 minutes before a cycle's `end` instead of an hour. Tickets now arrive within minutes, and claims stay open until `end` + 1 hour.

**Why not 5 seconds, like the Alley**

The Alley runs on Robinhood Chain alone, and the only randomness its documents describe is the hash of a block, which the sequencer can influence. There is no second chain and nothing to wait for. Our draw is decided by Chainlink on Arbitrum One, which nobody can influence. The cost of that is the hop between chains and about a minute for the opening to reach Ethereum first. Relaying from `latest` would cut that to about 10 seconds, but only by accepting the stuck-draw risk in question 2.

Best,
Calea
