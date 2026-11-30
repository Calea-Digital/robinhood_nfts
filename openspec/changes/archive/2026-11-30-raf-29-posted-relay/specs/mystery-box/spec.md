## MODIFIED Requirements

### Requirement: RAF-18 — Worker sequence
**Kind:** work-item
A cycle runs in this order:
1. For each cycle, MINT publishes the prize list. On MINT's admin page it sends the prizes from
   the prize wallet to the vault on each prize chain, registers the list on every vault, and
   schedules the cycle on both game chains, all with the same fingerprint.
2. Holders open boxes inside the window.
3. The worker carries each opening to the draw, in order.
4. Random numbers arrive and outcomes are recorded.
5. For each win the worker signs a claim ticket, once the win is posted to Ethereum like the
   opening (RAF-29), and serves it to the page; the winner claims on
   the prize's chain until one hour after the cycle's end (CQ-22), and the worker records
   each claim on the draw.
6. After the window, unclaimed prizes are released for a later cycle, and MINT schedules the
   next cycle whenever it is ready.

MINT's page shows the cycle's window, its prize list, the live odds, a wallet's shots left, its
outcomes, its tickets with the claim button and deadline, and its payouts.

The worker is a service Calea builds and MINT runs on its own infrastructure (MINT, 12 October
2026, CQ-23), with Calea's instructions: how to create its wallet, fund it and start it. MINT
creates the worker's key, which Calea never sees, and MINT's admin authorises its address on the
draw and as the vaults' signer. The wallet holds only ETH on Arbitrum One for gas. The worker
keeps no state of its own: on every start it reads from every chain where it stands, so a
restart or a redeploy can't skip or repeat an opening, a ticket or a record. It raises an alarm
when its gas runs low and when an opening waits too long for its outcome.

*Technical note.* A service in MINT's repository (`apps/box-worker`), packaged like the whitelist
API: a Dockerfile, Railway configuration and a health check. It reads `BoxOpened` on Robinhood
Chain and `nextToResolve`, `nextToApply` and `openCount` on both game chains, and calls `resolve`,
`applyOutcomes` and `recordPayout` on `PrizeDraw` through the client library (DEL-6). It reads every chain at its settled head (RAF-29's note): Robinhood Chain's box, Arbitrum One's
draw, and each prize chain's vault. For each `OutcomeRecorded` that won, it signs the EIP-712 ticket of RAF-36 and serves it at
`GET /tickets/:openIndex` and by wallet; it watches each vault's `PrizeClaimed` and records the
claim's transaction with `recordPayout`. The key is a secret in MINT's Railway project; MINT's
admin sets the address with `setWorker` and each vault's `setSigner`. Its gas per relay is
measured on Arbitrum Sepolia in the rehearsal (OPS-4).

#### Scenario: The sequence runs end to end
- **WHEN** the sequence runs on the testnets through two cycles, from funding and scheduling to the payout records
- **THEN** each step succeeds in the listed order, a relay offered out of turn is refused, each win is claimed from its vault with the worker's ticket and recorded, and a bear opened in cycle 1 opens again in cycle 2

### Requirement: RAF-29 — Resolution, in order
**Kind:** work-item
The worker carries each opening to the draw on Arbitrum One, which decides openings strictly in
the order they were made. It refuses one out of turn, so the worker can't choose which opening
meets which state of the prize pool. It can only delay one, and a delay is visible. Each opening
gets its own random number. Several can be in flight at once, but results are applied in order.
Each relay names the bear that opened, so every result can be matched to its opening on Robinhood
Chain, and the draw refuses a bear relayed twice in one cycle, a relay with no opener, and a relay
once a cycle's bears are all relayed. The worker relays an opening once Robinhood Chain
has posted it to Ethereum, about a minute after it is made: from then on the sequencer can no
longer drop or reorder it. An opening relayed earlier and then dropped by a sequencer fault could
stop the draw for good, since the draw takes only the next opening and refuses a bear relayed
twice in one cycle. A random number is never lost to a failed delivery: the draw stores
each number as it arrives, and anyone can apply the stored numbers in order, so a cycle's last
results are recorded even when no further opening follows.

*Technical note.* `resolve(uint64 openIndex, uint64 cycleId, uint256 tokenId, address opener)` on
`PrizeDraw`, relayed from `BoxOpened`. It refuses any `openIndex` but the next unresolved one
(`OutOfOrder`); a cycle it has not been given or one earlier than the last it resolved
(`UnknownCycle`); a `tokenId` outside 1 to `MAX_BEARS` (`InvalidTokenId`); a zero `opener`
(`InvalidOpener`); a `tokenId` already resolved in that cycle (`AlreadyResolved`); and any resolve
once the cycle has accepted `PLAYABLE` relays (`CycleExhausted`). It requests one Chainlink word
and emits `DrawRequested(openIndex, requestId)`. The VRF callback stores the word for its
`openIndex` and never reverts for a request the draw made; outcomes are applied in `openIndex`
order, so an open waits only on the words of the opens before it. The callback applies pending
outcomes within the gas it has, `resolve` applies at most `RESOLVE_APPLY_LIMIT` (16), and
`applyOutcomes(maxCount)`, open to anyone, applies up to `maxCount` more; none of them can change
an outcome, only when it is recorded. `applyOutcomes` reverts with `InsufficientGas` when it stops
for gas with fewer than `maxCount` applied and the next opening's word stored, so a wallet's gas
estimate applies every ready outcome up to `maxCount`; the callback and `resolve` stop quietly
instead. A delayed open shows as a `BoxOpened` with no `OutcomeRecorded`; a relayed open that
matches no `BoxOpened` on 4663 is visible the same way. The worker reads the box at Robinhood
Chain's settled head, never at the latest block: the newest block for which Arbitrum's NodeInterface
(`0x…C8`) answers `findBatchContainingBlock`, which reverts for a block not yet posted. Through an
RPC that serves no NodeInterface it reads the finalised head. An open made before its cycle's `end` is
resolved even if the word arrives after it.

#### Scenario: Relays are accepted only in order
- **GIVEN** opens 1 and 2 recorded and neither resolved
- **WHEN** the worker calls `resolve(2, cycleId, tokenId, opener)`
- **THEN** it reverts with `OutOfOrder`
- **AND** `resolve(1, cycleId, tokenId, opener)` requests one Chainlink word and emits `DrawRequested`
