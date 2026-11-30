# Proposal

## Why

MINT measured about 20 minutes from opening a box to seeing its result on the testnet (30 November
2026). MINT's worker change of 19 November reads every chain at its `finalized` head. That is about
19 minutes behind on Robinhood Chain and 20 on Arbitrum One, so a result took ~20 minutes and a
winner's ticket ~40. Ethereum's own finality accounts for ~13 of each wait.

RAF-29 said the worker relays once the sequencer confirms an opening. Relaying at that point would
show a result in seconds, but a sequencer fault that drops or reorders a relayed opening could stop
the draw for good: the draw takes only the next opening, refuses a bear relayed twice in a cycle
(`AlreadyResolved`), and has no skip, void or re-request.

A block whose batch is on Ethereum can no longer be dropped or reordered by the sequencer. On
mainnet that point comes 30 s to 3 min after the block (measured 30 November: Robinhood Chain
32–82 s, Arbitrum One 66–193 s). The person chose it (30 November 2026): a result in about a
minute, and a claimable ticket 2–5 minutes after the opening.

## What Changes

- **RAF-29:** the worker relays an opening once Robinhood Chain has posted it to Ethereum. The
  technical note names the settled head (NodeInterface `findBatchContainingBlock`, with the
  finalised head where an RPC serves no NodeInterface) and says the worker never reads the latest
  block. The Scenario is unchanged.
- **RAF-18:** the ticket is signed once the win is posted to Ethereum, and every chain is read at
  its settled head. The Scenario is unchanged.

## Capabilities

### New Capabilities
- None.

### Modified Capabilities
- `mystery-box` (RAF): RAF-29's statement and note; RAF-18's step 5 and note.
