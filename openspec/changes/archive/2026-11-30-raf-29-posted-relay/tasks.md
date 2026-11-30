# Tasks

## 1. Spec

- [x] 1.1 Validate and lint. Verify: `openspec validate raf-29-posted-relay` passes, and both MODIFIED blocks keep their Kind line and Scenario.
- [x] 1.2 Archive; re-render the generated prose; check the client document; commit the named paths; `/mnt:board`. Verify: RAF-29's and RAF-18's Tasks refreshed, nothing created, the validator OK.

## 2. Code

- [x] 2.1 In MINT's repository, off `release/1.5`: the worker reads each chain at its settled head (`SettledHead`), and the box page polls a waiting win's ticket every 3 s. Verify: the worker relays from a posted block before it is final and not before, issues a ticket likewise, falls back to `finalized` without NodeInterface, and never takes an RPC failure for "not posted".
