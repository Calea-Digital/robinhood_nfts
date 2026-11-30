# MintABear — handover

Written 2026-09-15, current as of the session of 30 November, late. Read this first when resuming; the next session starts from "Next, in this order (written 30 November, late)" below, after the entry "Session of 30 November, late", which follows the 30 November evening one.

## Where things stand

**The code now lives in MINT's repository, `~/trees/NFT` (`github.com/mintdotio/NFT`)**, as
`packages/contracts` (Foundry) and `packages/contracts-client`. This repository is the private
workspace: the spec, the board tooling, the `/mnt:*` commands and these docs. Start sessions here
with `../NFT` added (CLAUDE.md, "Two repositories", has the rules). The port is in two PRs:
- **PR A, `feat/contracts`**: merged into `release/1.1` as mintdotio/NFT#12 (2026-10-07). It holds
  the contracts and the client, with the client kept outside the pnpm workspace, so `pnpm-lock.yaml`
  and every Railway-watched path are untouched; Railway therefore built nothing for it, and the
  first build that clones the repository with its submodules is the next change under a watched
  path. `feat/contracts` is the code integration branch Task branches come off.
- **PR B, `feat/contracts-client-workspace`**: merged into `release/1.1` as mintdotio/NFT#20
  (17 October). The client is in MINT's pnpm workspace; no app imports it yet. MNT-154 is Done
  (the person's Privy login on staging, 19 October).
- **The vault PR, mintdotio/NFT#25**: merged into `release/1.1` on 19 October at 11:03 UTC by
  lcampanis (`d860438`), with `feat/contracts` `dbd2c66`: the prize vault (RAF-35…37),
  `runPrizeVault` (OPS-2) and `verify.sh` for the vault (OPS-3).
- **The client PR, mintdotio/NFT#26**: merged into `release/1.1` on 19 October at 12:17 UTC, with
  `feat/contracts` `6cc0708`: the client's vault calls and list builder (DEL-6, MNT-174) and
  RAF-27's quote.
- **The worker PR, mintdotio/NFT#28**: merged into `release/1.1` on 20 October at 13:49 UTC.
  It holds `apps/box-worker` in the pnpm workspace (RAF-18, MNT-59) and the mainnet config
  (`be600b9`). MINT creates the worker's Railway service from `apps/box-worker/railway.json`.
- **The hardening PR, mintdotio/NFT#32**: merged into `release/1.1` on 20 October at 15:21 UTC by
  lcampanis (`ff2468f`). It carries the six fixes from the pre-production review ("Pre-production
  review", below). MINT merged its own fix of the `/claim` path just before, as #31 (`b1edbc0`,
  Iñigo); the two changes are the same line, and both tests remain.
- **The BearDrop PR, mintdotio/NFT#43**: open into `release/1.1` from `feat/contracts` `c94c036`.
  It carries BearDrop (DST-1…6, MNT-210, MNT-211) and two webapp fixes (MNT-212, MNT-213), so
  merging it redeploys staging.
- **`feat/contracts`** is `c94c036`, pushed, checked out in `~/trees/NFT`. GitHub deletes the
  branch when a PR from it merges, so the next push recreates it.

`release/1.0` is production and is never touched. Nothing of the code remains in this
repository, and its CI runs only the spec checks.

**The specification lives in `openspec/`** (v2.6: the MINT–Calea calls of 21 and
28 September 2026, MINT's replies of 28 and 29 September, the tranche-1 review of 23–24 September,
and the readability pass of 29 September):
- `openspec/specs/<family>/spec.md` carries every requirement with its Kind and its Scenario.
- `openspec/decisions.md` is the `CQ-n` register that belongs to MINT.
- `docs/SPECIFICATION.md` and `docs/OPEN-QUESTIONS.md` are the prose views MINT reads. The
  narrative is edited in place; the requirement and register blocks are generated between markers
  by `docs/tools/spec_tools/`, and CI fails when they are stale.

MINT has one combined document in `docs/client/`, generated from those two files by
`docs/tools/build_client_doc.py`. Never edit the `.pages` by hand. The output name carries the
version line in full, suffix included, so each draft is its own file.
- **The current one** is `MintABear-Specification-v2.6.pages` (built 29 September 2026, 25 pages,
  down from v2.5's 48). It is written for MINT's decision-makers: §10 first, with what is settled
  and the open items O1–O7 soonest first, then where the work stands and the changes since v2.5.
  Each requirement is a plain statement; its `*Technical note.*` stays in `openspec/` and on the
  board. Settled questions get no callout, an open one gets one yellow line pointing to §10, and
  the retired requirements are an appendix. `MintABear-Whitelist-Options.pages` is the brief on the two registry
  options MINT answered with the off-chain register; its source is
  `docs/tools/build_whitelist_options.py`.
- **`MintABear-Operational-v2.6.pages`** is its extract for a call: everything before §1 Scope,
  built with `build_client_doc.py --operational`.
- **`v1.0` to `v2.5`** stay beside them as the records MINT answered, decided against and last
  received.

**The board (YouTrack MNT) follows `openspec/`** through `docs/tools/board.sh`. The work loop that
picks requirements off it is in `CLAUDE.md` ("Specification and board"), and its pick order is
`openspec/changes/tranche-2/tasks.md` (tranche 1's has only OPS-4 left).

To check a client-document build without opening Pages, export it to PDF through `osascript` and
render or count text per page with a short Swift PDFKit script. A table that does not fit the rest
of a page moves whole to the next one, so a heading left alone on a page means the table after it
is too tall; a one-cell callout taller than the space left is clipped at the page edge instead —
v2.1's CQ-18 and CQ-9 callouts are cut off that way — so read each callout's last line too.

Both calls are folded in.

**The call of 28 September** answered most of v2.3's O1–O9:
- **Mystery box:** cycles the owner schedules; 222 excluded ids (which ones, to follow); the draw
  on Arbitrum One; prizes in MINT's own wallet (superseded on 15 October: prize vaults, CQ-22).
- **Status links** are off-chain, so ACT-9 is retired.
- **Addresses:** the admin `0x1530…6141` and the royalty receiver `0xf7E7…0e63`.
- **$MNTD's interface** is known from the reference token.
- **The repository recommendation** is accepted.
- **The whitelist** is off-chain, in MINT's backend: no contract (MINT's reply, same day).

MINT first asked for a whitelist its admin imports from a CSV. Calea built that as a variant,
WL-7 `WhitelistImport`, beside the voucher registry WL-3 `WhitelistClaim`, and sent a brief on
both (`docs/client/MintABear-Whitelist-Options.pages`). MINT answered with an off-chain register,
which Calea accepted with five conditions (WL-8, CQ-18 resolved): a free signature for pasted
wallets, one merged row per wallet, a counter that cannot over-claim, a freeze 48 hours before the
whitelist stage, and the whitelist stage first. Both contracts stay in the repository, unused.
Spec v2.5 records it. In v2.6, §10 lists seven open items, O1–O7, soonest first, each with what it holds up and Calea's fallback; `build_client_doc.py` refuses to build when they disagree with the register.

**29 September** (spec v2.6):
- **CQ-14 resolved:** the repository is `https://github.com/mintdotio/NFT`, and Calea has access.
- **CQ-13 withdrawn, DEL-7 retired:** no existing MINT contract is reviewed. Tranche 1's internal
  audit runs on 30 September and 1 October.
- **CQ-18, other channels:** getminted.io is a general whitelist checker. Spots from
  collaborations and giveaways come on top of the 1,000 wagering spots, which keep two per wallet
  and two per account.
- **CQ-24 resolved:** the 1,000 wagering spots are guaranteed, and the other channels are capped
  at 3,222. The CSV totals at most 4,222, and with the team's 222 minted first every row has a
  bear. `compare` is to refuse a CSV over 4,222 (`tasks.md` 2.6).
Two decisions are new: CQ-22 (who sends a payout, push or request) and CQ-23 (who operates the
worker).

**The mystery box runs in cycles** (§6):
- `MysteryBox` on 4663 records each cycle's window, prize count and prize-list hash. Every bear
  plays, the team's 222 included (CQ-20, 12 October). It checks ownership and spends a bear for the cycle.
- `PrizeDraw` on Arbitrum One carries the same cycle terms, takes one VRF word per open in
  `openIndex` order, applies a fixed pool drawn without replacement per cycle, and records each
  payout (`recordPayout` → `PrizePaid`; RAF-33).
- Prizes sit in a `PrizeVault` on each prize chain (Robinhood Chain, Ethereum, ApeChain; Base when
  a cycle first uses it), funded from MINT's prize wallet `0xf6c0…83e3` during cycle setup. A
  winner claims with the worker's signed ticket until one hour after the cycle's end; unclaimed
  prizes carry over (CQ-22, 15 October; RAF-35 to RAF-37, not built yet).

RAF-32 (cycles), RAF-27 to RAF-30, RAF-8, RAF-33 (custody and the payout record) and RAF-34
(pause) carry it. RAF-2 to 6, 11, 15 and 24 to 26 and 31 are retired.

**Tranche 1's code** is on `main` up to `8fc37ac` (merged, never pushed). `tranche-1` carries
WL-7 and specs v2.4, v2.5 and v2.6 on top. **The paired review of every tranche-1 Task is complete**
(`reports/tranche-1-review-log.md`):
- COL-1…13, WL-1, 3, 4, 5, ACT-1…14, OPS-2, 3, 6 and the non-spec MNT-92…94, 96…98 are Done;
- with them, the Defects the review raised (MNT-99…112, 115…118, 120…130);
- and the architecture change MNT-113 (`Activation` burns $MNTD itself, spec v2.2).

An integrity check of spec, prose, client document, code and board ran first (the log's
"Integrity check"), and three tranche-end `solidity-auditor` passes after (the log's
"Tranche-end pass"); `reports/tranche-1-review.md` summarises it all.

**WL-7** (MNT-134, merge `451554c`, Canceled: retired in v2.5) was built on 28 September by the developer, with
tests and self-review (`reports/wl-7-diff-review.md`). It is not deployed: the whitelist went off-chain the same day (WL-8). With it:
242 contract tests and 133 client tests; 200 rows cost 14.0M gas to add.

OPS-4's testnet rehearsal ran on 15 October (MNT-64, Done; Sourcify on 46630 for MNT-95); its mainnet
half is Subtask MNT-164.

Each Task carries a claim comment, a summary with its commits and gates, a `Reviewed — Done`
comment and logged time. The human merges `tranche-1` into `main`.

| | |
|---|---|
| Contracts | `MintABear`, `Activation`; tranche 2 is `MysteryBox` (4663), `PrizeDraw` (Arbitrum One) and `PrizeVault` (every prize chain, one CREATE2 address). No whitelist contract: `WhitelistClaim` and `WhitelistImport` are removed (MNT-160) |
| Scripts | `Deploy.s.sol` (OPS-2: `runCollection`, `runActivation`, `runMysteryBox`, `runPrizeDraw`, `runPrizeVault`), `verify.sh` (OPS-3), `Enforcement.s.sol` (OPS-6), `WhitelistExport.s.sol` (WL-4), `RehearsalAllowList.s.sol` (OPS-4, 46630 only); `packages/contracts/docs/RUNBOOK.md` in NFT: ownership handover, whitelist into Studio, transfer enforcement, royalties, Activation, the mystery box, the testnet rehearsal |
| Tests | 313 contract tests, 15 `verify.test.sh` cases and 134 client tests on `feat/contracts` `dbd2c66` (2026-10-19), all passing; 100% line, branch and function coverage (gate ≥90 / ≥80). Work-item Scenarios with no quoting test: the operational OPS-1, OPS-3 (live), OPS-4 (run on the testnets, below) and OPS-5; DEL-3 (the auditor's) and DEL-9 (the repository); DEL-6 (the client's tests carry tree leaves under DEL-6 but none quotes its Scenario); RAF-18 (the worker, on `mnt/RAF-18`) |
| Gates | in NFT, run locally by `/mnt:done` (MINT's CI, since 17 October, never builds `packages/contracts*`): `fmt --check`, `build --sizes` (no warnings), `test`, coverage, Slither, `verify.sh` dry run and verdict test, the client check (`pnpm install --frozen-lockfile` at the workspace root with pnpm 12, then `pnpm run check`); here, in CI: spec lint and generated prose; the scenario-quote check (44/0) and the tree check (26/0) — all green (2026-10-17, `c5f053b`). The two checks default to `~/trees/NFT`; pass `--code-root <worktree>/packages` when the branch is elsewhere. Slither refuses to overwrite a `--json` file: delete it first |
| Slither | 47 results on `feat/contracts` `dbd2c66`, no High or Critical; 4 accepted Mediums: `locked-ether` on `Activation`, `MysteryBox`, `PrizeDraw`, and `reentrancy-no-eth` on `PrizeDraw.resolve`'s request (both below and in the NatSpec); `PrizeVault` adds only `timestamp` Lows (its windows) |

Requirements amended since v2.1, each through an archived OpenSpec change:
- **23 September:** ACT-5 (after a transfer the weight reads the level-0 weight) and OPS-2
  (`WhitelistClaim` takes MINT's admin as owner).
- **24 September, in the tranche-1 review:**
  - COL-10 (ownership is never renounced);
  - WL-3 (the voucher's index is the account's allocation; renounce refused);
  - WL-1 (thresholds make the account eligible);
  - spec v2.2: `Activation` burns $MNTD itself (ACT-1…14, OPS-1, 2, 4, DEL-8).
- **28 September:**
  - WL-7 (the owner-imported registry);
  - spec v2.5, MINT's reply: the whitelist off-chain (WL-8 added; WL-3, WL-6, WL-7 retired;
    WL-1, 2, 4, 5, COL-11, OPS-1, 2, 4, 5, DEL-6, 8, 9, 10 modified);
  - spec v2.4, the call of that day: RAF-32 to RAF-34 added, RAF-2…6, 11, 15, 24…26, 31 retired,
    RAF-8, 14, 16…19, 27…30 modified; ACT-9 and ACT-11 retired, ACT-15 added, ACT-5, 12, 13, 14
    modified; WL-2…5, COL-3, 6, 8, OPS-1…5, 7 and DEL-6, 8, 9, 10, 12 modified.
- **29 September:** spec v2.6, the readability pass and MINT's replies of that day: every active
  requirement restated as a plain statement plus a `*Technical note.*` (Scenarios unchanged),
  COL-7 renamed "Enforced royalties", DEL-7 retired, and the new Purpose line of every family
  (`openspec/changes/archive/2026-09-29-client-readability-v2-6/`).

Submodule pins: `forge-std` `bf647bd` (v1.16.2), `seadrop` `757590f`, `solady` `acd959a`
(v0.1.26). The chain's contract size limit is ~96 KB; every contract clears even Ethereum's
24,576.

**The external security review of 6 October** (`packages/contracts/audit/Mint-Security-Audit-Report.md` in NFT,
its links re-pointed there: no Critical, High or Medium; three Low, three Informational) is
answered in `packages/contracts/audit/Audit-Response.md` beside it. Every finding is fixed on `tranche-1`, one Defect each,
MNT-147 to MNT-152, all Done on the reviewer's word (2026-10-06). The one contract change is L-01 (spec change
`act-two-step-ownership`): `Activation` is constructed owned by MINT's admin and paused, and
ownership moves only by Solady's two-step handover. Its constructor is therefore
`Activation(owner, bears, mntd, thresholdsWhole, weights)`, and this is the bytecode the internal
audit takes.
Agreed at the review, still to act on:
- `spec_version` stays 2.6 until the next client document; the ACT-12, ACT-15 and OPS-2 changes
  ride with it.
- `WhitelistClaim` and `WhitelistImport` are removed (CQ-18, 12 October), with the client's
  mint calls (CQ-19): MNT-160, Done. Every bear plays (CQ-20, 12 October): MNT-161, Done.
- CLAUDE.md is to point to NFT's `packages/contracts/docs/DESIGN.md` rather than restate it, now
  that the contracts have moved (CQ-14).

## Next session — tranche 2 continues

**Where the code is** (2026-10-09, end of day). `feat/contracts` in `../NFT` is at `7bf67e8`
(the mystery-box docs merged onto `bc89abb`), pushed, and in PR #13. Every gate is green there:
- fmt, 0 warnings;
- 328 tests, coverage 100/100;
- Slither 51 with no High or Critical;
- `verify.sh` and its test;
- the client's 180;
- quotes 40/0.

Since PR A (NFT#12) it holds, all Done on the person's accept:
- the whitelist fixes: `compare` decides UTF-8 from the bytes (MNT-155), and the client's input
  edges (MNT-156);
- `MysteryBox` (4663): cycles of at most 90 days (RAF-32), every bear playing (RAF-27; the exclusion
  removed on MNT-161's branch, CQ-20), one shot per bear per cycle (RAF-28), the pause
  (RAF-34);
- `PrizeDraw` (Arbitrum One): worker relays strictly in order, one Chainlink VRF v2.5 word per
  opening and never re-requested, a callback that only stores the word, outcomes applied in order
  (`applyOutcomes` for anyone; `resolve` applies at most 16), the win rule, a constructor
  `firstOpenIndex` so a replacement draw continues the sequence, terms fixed from the cycle's
  start, the pause (RAF-8, RAF-29, RAF-30, RAF-34);
- every event of both contracts checked against its documented signature through two cycles
  (RAF-16);
- `applyOutcomes` refuses with `InsufficientGas` when it stops for gas with the next word stored,
  so a wallet's gas estimate applies every ready outcome (Defect MNT-157, found in RAF-16's fork
  run; INV-29);
- the payout record on `PrizeDraw`: `recordPayout` by the worker, once per applied win, refused
  with `NotAWin`, `AlreadyPaid` or `InvalidPayout`, readable with `payoutOf`, not suspended by the
  pause (RAF-33, ungated from CQ-22 on 9 October; INV-30);
- every public read of both contracts asserted by value in an open cycle (RAF-17, MNT-58):
  - RAF-17's note names every read, and says no other public read exists (change
    `raf-17-name-every-read`, which also names `InsufficientGas` in RAF-29).
  - Both interfaces are pinned from their artifacts through `BaseTest._assertInterface`, which
    ACT-12's pin now uses too, and which refuses a duplicated entry.
  - The fixed cost of each read is INV-31, for the auditor.
- a deterministic test for every RAF-19 acceptance case (MNT-60):
  - `MysteryBox.tree.md`, "Acceptance cases (RAF-19)", maps all 12 cases to their tests.
  - The gaps filled: a second word for a stored opening; a full cycle of losing words, forced
    wins at the tail, then `CycleExhausted`; and, on both contracts together, a started cycle's
    terms fixed and a sold bear's outcome kept with the seller.
  - The box-and-draw suites share `MysteryBoxAndDrawBase`.
- the client's mystery-box calls (Defect MNT-158, DEL-6, `tasks.md` line 3.5), widened at the person's word to the admin page and the worker:
  - the page: `open`, shots left (one Multicall3 call over the wallet's bear ids; ERC721A cannot list them), outcomes, odds, payouts;
  - MINT's admin page: a cycle on both chains (the draw's half simulated first), pauses, `setWorker`;
  - the worker: `nextOpening` and `relay` (checked against the box's `BoxOpened`, looked up backwards in pages of `logBlockRange`; nothing scanned before `openCount` reaches it), `applyOutcomes`, payout records.
  - The draw is a second client, `draw: { publicClient, walletClient?, address }`, on Arbitrum One. Every draw write asks the wallet's chain first.
  - `ContractPaused` and `InvalidWindow` are decoded by function; `explainError(error, functionName?)` for calls sent outside the library.
  - Self-review report: `reports/del-6-158-diff-review.md`.

The PR from `feat/contracts` into `release/1.1` is mintdotio/NFT#13 (below); it touches no
Railway-watched path.

**14 October: PR #13 is merged.** mintdotio/NFT#13 merged into `release/1.1` as `f1f9ce6` (the
person, 13:25 UTC), approved by lcampanis on `7bf67e8`. The merge deleted the remote
`feat/contracts`; it was restored by fast-forwarding to `f1f9ce6`, which also brings MINT's #14
(`apps/claim`) and #15 (RainbowKit, and a `pnpm-lock.yaml` change). `feat/contracts` and
`release/1.1` are the same commit, and `packages/` is unchanged since `7bf67e8`. MNT-160 and MNT-161
(based on `7bf67e8`) merge into it after review and reach staging in a follow-up PR. The two
post-merge checks, a real Chainlink answer after a worker relay and the admin page's
`scheduleCycle` from one Privy wallet, run in the rehearsal (22–28 October).

**9 October, evening: the PR is open and the questions are ready for MINT.**
- **PR into `release/1.1`:** https://github.com/mintdotio/NFT/pull/13, from `feat/contracts` at
  `7bf67e8` (pushed; 0 commits behind `release/1.1`). Merging is the person's.
  - Every gate is green on that head: fmt; 0 warnings; 328 tests; coverage 100/100; Slither 51 with
    no High or Critical; `verify.sh` and its test; the client's 180; quotes 40/0; tree check 26/0.
  - No Railway-watched path, so merging does not redeploy staging.
  - After merging: a real Chainlink callback after a worker relay (46630 and Arbitrum Sepolia),
    and the admin page's `scheduleCycle` with one Privy wallet.
  - Then `git merge origin/release/1.1` on `feat/contracts`.
- **The questions document:** `docs/client/MintABear-Questions-2026-10-12.pages`, 9 pages, built
  by `docs/tools/build_mint_questions.py`.
  - 15 questions, each with Calea's recommendation and the default if MINT doesn't answer on
    Monday, then a checklist.
  - The person sends it. After the meeting:
    - fold the answers into `decisions.md`;
    - run `/mnt:board`;
    - act on the defaults for anything left unanswered.
- **Integrity check:** `reports/integrity-check-2026-10-09-b.md`.
  - Done: IC-2 (NFT's README, DESIGN and RUNBOOK describe the mystery box; MNT-159, merged
    `7bf67e8`), IC-3 (CLAUDE.md) and IC-7 (`docs/tools/check_tree_tests.py`, in `/mnt:done`).
  - Still standing: IC-1 (decisions overdue), IC-4 (MINT's multisig task MNT-146 against CQ-12),
    IC-5 (MNT-154 and PR B), IC-6 (WL-1/WL-5 Tasks), IC-9, IC-10.
- **The whitelist register is live** on `nft.getminted.io` (API `mintabear-api.mint.io`) since
  1 October; 147 of 1,000 wagering spots claimed on 14 October. Its rules are WL-1 and WL-8, and
  the 27 October hand-off is WL-5: other channels loaded before 12:00 UTC, freeze and export by
  MINT's CTO at 12:00, list and sha256 to Iñigo and Calea by 14:00. CQ-1 records the window.
  Open with MINT: `?since=` on the wager API.
- **Not yet in the ai-stack templates:** `check_tree_tests.py`'s line in `/mnt:done`.

**Session of 15 October (run 14 October): done.** Report: `reports/integrity-check-2026-10-15.md`.
- MNT-160 and MNT-161 reviewed and accepted; `feat/contracts` is `10279d5` (local, not pushed).
- In Review, each with its gates green:
  - `mnt/OPS-4-prep` `8e8203b`: MNT-162 (simulations on Cancun) and `tasks.md` 0.5 (`46630.json`, `4663.json`, `RehearsalAllowList`);
  - `mnt/OPS-2-163` `55fc4bc`: MNT-163 and 0.4, the box's and the draw's deploy entry points, the draw always 4,444. Stacked on `mnt/OPS-4-prep`;
  - `mnt/RAF-14` `73273fa`: MNT-55 and 4.1.
- In Progress:
  - `mnt/RAF-18` `ce7606a`: MNT-59, the worker up to prize distribution, gated by CQ-22;
  - `feat/contracts-client-workspace` `7087acc`: PR B, MNT-154. Its lockfile is +345 / −0 with no version moving, the images build and the apps' tests pass.

**Session of 15 October (the follow-up): done.** Prompt for the next session:
`docs/prompts/2026-10-16-integrity-then-next.md`.
- **Reviewed, accepted and merged into `feat/contracts`, all Done:** MNT-162 `98aa18f`, MNT-163
  `56edbd4`, MNT-55 (RAF-14) `08f33ef`, MNT-64 (OPS-4) `3649aad`, MNT-165 (RUNBOOK: the burn
  command, the record check within Robinhood Chain's 10,000,000-block log range) `5300d35`, MNT-169
  (DEL-6: `units.balanceOf`) `5afada1`.
- **PR mintdotio/NFT#17** is open from `feat/contracts` (`5afada1`, pushed, 20 commits, 0 behind
  `release/1.1` `f1f9ce6`) into `release/1.1`. It carries MNT-160, 161, 162, 163, 55, 64, 165 and
  169, touches only `packages/contracts` and `packages/contracts-client` (no Railway-watched path),
  and its description lists them by Spec Ref with the gates on `5afada1`. Merging is the person's
  or lcampanis's. Afterwards `git merge origin/release/1.1` on `feat/contracts`, never a rebase:
  the branch is pushed. MINT's own PR #16 (`feat/swap`) is also open against `release/1.1` and
  touches none of our files.
- **The testnet rehearsal (OPS-4) ran end to end** on 46630 and Arbitrum Sepolia:
  `reports/ops-4-rehearsal-2026-10-15.md`.
  - The collection, the whitelist on SeaDrop, a burn through `Activation` and its reset on
    transfer.
  - Two mystery-box cycles with real Chainlink words: three losses and three wins, each paid on
    46630 and recorded. Every outcome was recomputed from its word.
  - The six `BoxOpened` match the six `OutcomeRecorded`, and all four contracts are Sourcify
    `exact_match`.
  - The Sepolia leg was skipped on the person's word: the payout was on 46630, which OPS-4's note
    allows.
  - The mainnet half is Subtask MNT-164 (Studio takeover, `compare` against Studio's root, one
    team-bear sale, `verify.sh 4663`), on 19 October before the drop page.
- **The testnet contracts stay live,** listed under "Verified on-chain facts". They are owned by the
  rehearsal wallet `0x7672…04Aa`, which holds bears 1–3 and 998,334 test $MNTD. `Activation` is
  paused. The draw's worker is a deleted throwaway key, so set it again (`setWorker`) before RAF-18's
  testnet run. The keystore was removed; re-import it with `cast wallet import rehearsal --interactive`,
  and keep a mode-600 password file passed by path.
- **CQ-22 resolved, option B: winners claim from a prize vault** (MINT, 15 October). The change is
  archived as `2026-10-15-raf-prize-vault-claims`, with the grilling record in its proposal.
  - RAF-35, 36 and 37 were added (board MNT-166, 167, 168). RAF-32, 33, 14, 16, 17, 34 and 18,
    OPS-2, 3 and 7 and DEL-6 and 8 were modified.
  - `/mnt:board` ran: 3 created, 12 refreshed, the validator OK. Manifest
    `MNT-20261015T133143Z-2f44947b.json` in the bridge's `manifests/`.
  - MNT-59 (RAF-18) is In Progress with a stale plan: its payout step now signs tickets, serves them,
    watches `PrizeClaimed` and records claims.
- **MINT's prompts for building UI on the client:** `docs/client/MINT-prompt-1-contracts-client-general.md`,
  `-2-mystery-box-admin.md` and `-3-level-up-page.md`. They are self-contained for MINT's AI
  assistant and follow MINT's `AGENTS.md`. They state that PR #17 and PR B must land before an app
  can import the client. Not yet sent to MINT; that is the person's call.
- **Defect MNT-170** (DEL-6): the client accepts a malformed address. `planTransfer` returns `ok`
  for `to: '0x123'`, and the reads answer `UNKNOWN_ERROR`. It is `tasks.md` 3.7, first in the pick
  order.
- Name and symbol confirmed: `MintABear` / `BEAR`. VRF settings confirmed: ETH payment, 300,000
  callback gas, 3 confirmations.

**Session prompted for 16 October (run 15 October): done.** Report: `reports/integrity-check-2026-10-16.md`.
- **The integrity check** found IC-1 to IC-18, sorted by what blocks the next Task. The board, `tasks.md` and git agree. The drift is in prose: the vault change of 15 October did not reach RAF-27, OPS-1, OPS-4, three register entries (CQ-8, CQ-11, CQ-20), NFT's README, DESIGN, RUNBOOK, the client README, `PrizeDraw`'s NatSpec, this file or the SPECIFICATION narrative.
  - **Fixed on the person's word** (`e3954b8`): IC-1 (`../NFT` means the worktree holding the branch, `--code-root` for the checks), IC-2 (the client gate is `pnpm run check` in the package), IC-3 (`/mnt:done` allows the tree check) and IC-4 (PR B is pushed).
  - **Still open, each waiting on the person's word:** IC-5 to IC-18. The ones that need a decision: IC-6's OPS-3 (Sourcify or Arbiscan on Arbitrum), IC-9 (re-run ai-stack's `install.sh` here: it brings `fold_archive.py`, `schema_drift.sh` and `board.sh`'s synced-tree marker, without which the board-reminder hook fires after every commit touching `openspec/`), IC-10 (`PrizeDraw`'s NatSpec now or with 5.2: it changes the bytecode against the rehearsal deploy), IC-16 (MNT-95's state) and IC-18 (worktrees).
- **Done, reviewed and merged into `feat/contracts`:**
  - **MNT-170** (DEL-6, `tasks.md` 3.7), merge `ba32aac`, pushed and in #17. The client refuses a malformed, bad-checksum or all-caps address with `INVALID_ARGUMENT` before any RPC call (`requireAddress`). `bears`, `activation` and `mntd` are checked at creation; `mysteryBox`, `draw.address` and `seaDrop` when a call uses them, an empty one counting as absent. The exported plans and reads check the addresses people supply. Two review rounds.
  - **MNT-171** (DEL-6, `tasks.md` 3.8, filed in MNT-170's review), merge `6eccd31`, **local, not pushed**. Every write asks the wallet its chain first through the exported `checkWalletChain`, the draw's included: `WRONG_CHAIN` for another network (also when the wallet switches as it signs), `NO_WALLET` for a wallet that cannot be asked. A wallet with no `chain` (Privy's provider) now writes; before, every write failed as `UNKNOWN_ERROR`. The draw's wrong-chain refusal changed from `INVALID_ARGUMENT` to `WRONG_CHAIN`.
- **PR mintdotio/NFT#17** is at `ba32aac`: MNT-170 is in, MNT-171 is not. Still approved by lcampanis (14:14 UTC, on `5afada1`; GitHub kept the approval after the push), mergeable and clean. Its description lists the address checks, and says the rehearsal ran these contracts and the address checks ran on a fork.
- **Waiting on MINT, by the person's decision:** the merge of #17 and of MINT's own #16 (`feat/swap`, which changes `pnpm-lock.yaml` and `pnpm-workspace.yaml`, the same files as PR B).
- **Worktrees:** `~/trees/NFT` is on PR B (`feat/contracts-client-workspace` `7087acc`). `~/trees/NFT-every-bear` holds `feat/contracts` `6eccd31` and the untracked testnet broadcasts (keep them). `~/trees/NFT-wl-removal` holds `mnt/DEL-6-171`, merged; reuse it for the next Task branch. Two anvil forks from an earlier session still run on ports 8547 (46630) and 8548 (Arbitrum Sepolia).

**Session of 16 October: done.**
- **#17 merged** into `release/1.1` as `617217f` (15 October, 17:51 UTC), with `ba32aac`. GitHub deleted the remote `feat/contracts` again.
- **`feat/contracts` is `e67bd96`, local and not pushed:** `git merge origin/release/1.1` onto `6eccd31`. The tree is unchanged, and every gate is green (259; coverage 100/100; Slither 41; `verify.sh` and its test; client 134; quotes 41/0; trees 26/0). It is 4 ahead of `release/1.1`: MNT-171 and the merge.
- **PR B is mintdotio/NFT#20,** from `feat/contracts-client-workspace` `363b269` (pushed) into `release/1.1`, carrying MNT-171 on the person's word. The person judged that MNT-171 does not deserve a PR of its own: no app can import the client before PR B.
  - The lockfile is +345 / −0 against `617217f` with no version moving, and `--frozen-lockfile` passes.
  - Both images build (they need `VITE_PRIVY_APP_ID` and `VITE_WHITELIST_API_URL` as build args), and both Dockerfile installs pass in a clean export.
  - `pnpm -r test` passes: whitelist-api 68 needs its Postgres (`pnpm db:up`, Docker running).
  - Merging redeploys staging, since `pnpm-lock.yaml` is Railway-watched. Then: a Privy login, plus MNT-170's and MNT-171's hand checks. MNT-154 has the comment.
- **#16 is not a prerequisite** (IC-5). It shares only the lockfile with PR B (its `pnpm-workspace.yaml` edit is a different hunk), and whichever merges second regenerates it. #18 (`feat/privy-wallets`) touches only `apps/mintabear/src/host/privy.tsx`.
- **Spec change `vault-prose-alignment`, archived** (`c01ef31`, board manifest `MNT-20261016T140712Z-2ce2986a.json`: 8 refreshed, 0 created, validator OK). It closes IC-6 and IC-7:
  - RAF-27, OPS-1, OPS-4 and OPS-5 describe the vaults;
  - OPS-3 is Sourcify on Arbitrum too (the person's choice; `verify.sh` already does it);
  - CQ-8, CQ-11 and CQ-20 carry "Superseded (MINT, 15 October 2026, CQ-22)";
  - `config.yaml`'s context names `PrizeVault`.
  R-2 (RAF-27's Scenario title "Opening freezes the odds") is not done. `openspec validate` treats a renamed Scenario as a dropped one, so it needs a separate change plus the quote at `MysteryBox.t.sol:224`.
- **IC-8:** `tranche-2/tasks.md` 5.1–5.3 now name RAF-32's and RAF-33's vault clauses and RAF-16's vault events, and the Tests row above lists every requirement with no quoting test. Still open: `check_scenario_quotes.py` printing them.
- **Cleanup:** worktree `~/trees/NFT-wl-removal` removed. Every merged local branch is deleted in NFT (six kept: `main`, `release/1.0`, `release/1.1`, `feat/contracts`, `feat/contracts-client-workspace`, `mnt/RAF-18`) and here (only `main`). Remote branches are untouched. The ones not in use: here `tranche-1`, `chore/foundry-project-setup`, `mnt/none-client-doc-v2.2`, `audit/security-review`; in NFT, `feat/whitelist-backend`.
- **Worktrees:** `~/trees/NFT` is on PR B. `~/trees/NFT-every-bear` holds `feat/contracts` and the untracked testnet broadcasts (keep). Give each new Task its own worktree off `feat/contracts`.

**Session of 16–17 October (after the 16 October block above): done.** Prompt for the next session: `docs/prompts/2026-10-18-integrity-then-next.md`.
- **The prize vault contract is complete and accepted.** It is merged into `feat/contracts`, local and not pushed:
  - **MNT-166, RAF-35** (the vault and the cycle's prize list): merge `bc7642f`. The self-review's hardening went through spec change `raf-35-review-hardening`: `InvalidPrize`, a 90-day `InvalidWindow`, `KindMismatch`, a bounded balance read, and CQ-11's `setSigner` limit, accepted below.
  - **MNT-167, RAF-36** (the claim): merge `48470a3`. Spec change `raf-36-claim-window-from-start`: the window runs from `start`, and RAF-17 names `eip712Domain()`. The review asked for stronger tests, now in.
  - **MNT-168, RAF-37** (carry-over and withdrawal): merge `6517f4e`. Spec change `raf-37-release-and-withdraw-refusals`, plus `released()` in RAF-17. The self-review fixed F1: a withdrawal of more than the vault holds is refused, because some tokens read the maximum as "everything". The review asked for helpers, the released flag in `Cycle` (about 19,600 gas saved per release) and the reserved native and ERC-1155 withdrawals pinned, now in.
  - Each has a report in `reports/raf-3{5,6,7}-diff-review.md`, an adversarial pass, a fork run in review, and planted breakages: every one caught.
- **PR #20 (PR B) merged on 17 October at 08:37 UTC**, with MINT's #18, #19, #21 and #22. MNT-171 and the client-in-workspace are in `release/1.1`. `feat/contracts` was brought level with `git merge origin/release/1.1`:
  - It is now **`c5f053b`**, 0 behind and 10 ahead (the vault). Local, **not pushed**.
  - Gates green there: 308 tests, coverage 100%, Slither 47 with no High or Critical, `verify.sh`, quotes 44/0, trees 26/0.
  - The client passes 134 tests **inside MINT's workspace** after `pnpm install --frozen-lockfile`.
- **MINT's workspace is on pnpm 12** (`packageManager: pnpm@12.14.0`, `allowBuilds`, `minimumReleaseAge`). This machine's Corepack can't verify pnpm 12's key, so use `npx pnpm@12.14.0` until `npm install -g corepack@latest`, which is the person's call. CLAUDE.md and `/mnt:done` now give the workspace install.
- **Integrity check of 16 October:** `reports/integrity-check-2026-10-16-b.md`. IC-19 (CQ-10's resolution), IC-20 (the lockfile) and IC-21 (`mnt/RAF-18`'s base).
  - IC-20 is moot: the PRs have merged.
  - IC-21 stands: `mnt/RAF-18` is now far behind `release/1.1`.
- **The operating rules the reviews produced are on `tasks.md` 5.4 (runbook) and 5.6 (list builder):**
  - compare each vault's `cycle(cycleId)` with the box's and the draw's terms before `start`;
  - never pause the vault after `end`;
  - re-issue tickets after `setSigner`;
  - never list a token that reaches one ledger through two addresses (DN404, ERC-404, double-entry-point);
  - the list builder refuses unknown kinds, wrong standards (ERC-165) and chains with no vault.
- **Hand checks deferred** to 5.4 (the vault on 46630: register, claim, release, withdraw) and to staging after 5.6 (MINT's admin page `manifestHash` against the box and the vault; a claim from the play page). Still to do for PR #20 on staging: a Privy login, MNT-170's pasted address, and MNT-171's `WRONG_CHAIN`. After them the person ticks `tasks.md` 0.3 and closes MNT-154.
- **Worktrees:** `~/trees/NFT` (still on `feat/contracts-client-workspace`, now merged; switch it to `feat/contracts` and move the broadcasts there, then remove `NFT-every-bear`) and `~/trees/NFT-every-bear` (`feat/contracts` `c5f053b`, with the untracked testnet broadcasts and a pnpm workspace install).
- **Commits here** are on `main` and not pushed this session.

**Session of 19 October: done.** Report: `reports/integrity-check-2026-10-18.md`.
- **Integrity check** (IC-22 to IC-26): MINT's restructure of 17 October (#21, #22: one Next.js
  `apps/webapp`, Node 24, pnpm 12, CI that skips our packages) had left our descriptions of NFT
  stale. Board, `tasks.md`, git and the specs agreed; nothing private in NFT.
- **MNT-172, OPS-2 (5.4), Done**, merge `40a66d8`: `runPrizeVault` through the CREATE2 deployer
  from `vault.json` (4663, 1, 33139, 8453; MINT's admin; signer unset until MINT's worker key
  exists) or `vault-testnet.json` (the four testnets; the rehearsal wallet as owner and signer);
  refuses an unlisted chain, a missing deployer, a moved `expectedVault`; reads back address,
  owner, signer, pause, EIP-712 domain. RUNBOOK "Prize vault" with the review rules and the
  lost-admin-key fallback (a new salt, a per-chain address). Self-review
  `reports/ops-2-172-diff-review.md`.
- **MNT-173, OPS-3 (5.5), Done**, merge `dbd2c66`: `verify.sh` reads the vault's `CREATE2`, on every
  prize chain and testnet (all on Sourcify); a contract created inside a call is reported after the
  known ones are checked, never skipped. Fixtures are forge's own `runPrizeVault` records.
- **PR mintdotio/NFT#25** merged (11:03 UTC). **MNT-174, DEL-6 (5.6), Done**, merge `244eec0`: the
  client's vault calls (`src/prizeVault.ts`; facade `vaults`, `prizeVault`, `vaultAdmin`,
  `worker.signTicket`; 23 error codes). Review fixes: USDT-style funding, a duplicate NFT refused,
  `register` held to the box's cycle, signatures read as the vault reads them (64-byte compact yes,
  v 0/1 no). Self-review `reports/del-6-174-diff-review.md`. `feat/contracts` then merged
  `release/1.1` (`6cc0708`, gates green: 313, client 143) and is **PR #26**. IC-10 closed with it.
- **The vault on real 46630** (the person's hand check, from the rehearsal wallet, keystore
  `rehearsal`): `0xAE51fA4E8f5089fE0D3017589fDa851475bF383d`, Sourcify `exact_match` with the
  other three (`verify.sh 46630 --check` exit 0). Cycle 1 (11:08–11:13 UTC, claims to 12:13:02):
  funded 0.001 ETH and 10 test $MNTD; registered (manifest
  `0xc185…70be`); prize 2 claimed with a signed ticket (tx `0x1838…b9af`), a replay refused
  `AlreadyClaimed`. An early `release` was refused with `ClaimWindowOpen`. After the window: `release` (tx `0x7e5a…f9fa`; a second one refused with `AlreadyReleased`) and `withdraw` of the freed 0.001 ETH (tx `0x3ce6…7851`); the vault is empty and reserves nothing. MNT-172's and MNT-173's hand checks are closed.
- **Docs:** CLAUDE.md and `/mnt:review` describe `apps/webapp`, Railway's watch paths and MINT's CI
  (IC-22), the vaults (IC-13) and the vault's lint note (IC-26); the SPECIFICATION narrative
  describes the vault (IC-15); CQ-10's resolution names the claim window (IC-19, change
  `cq-10-vault-resolution`, board refreshed); MINT's three prompts target `apps/webapp` and the
  built vault (IC-24, `9368c9f`; not sent).
- **Spec tools re-installed** from ai-stack `49d235e` (IC-9): `board.sh` records the synced tree,
  so the reminder hook is quiet once the board carries `openspec/`. `fold_archive.py` is installed
  but **must not run here**: it replaces a register entry whole, and this project's decisions
  deltas list changed fields only (it would drop CQ-10's history — dry-run shown). Fold by hand;
  the hook and `/mnt:grill` say so. The schema copy is left older than ai-stack's master for the
  same reason.
- **R-2 stays open:** OpenSpec 1.13 refuses a renamed Scenario in a MODIFIED block (no escape in
  its validator). Options for the person: edit `spec.md` and `MysteryBox.t.sol:224`'s quote
  directly, outside the flow, or keep the title.
- **Housekeeping:** MNT-95 Done (the person). Worktrees: only `~/trees/NFT`, on `feat/contracts`,
  with the testnet broadcasts in `packages/contracts/broadcast/` (keep; `runPrizeVault` for 46630
  is there now). `apps/claim/` in it is MINT's old build output, untracked; leave it.

**Session of 19 October, afternoon and evening: done.**
- **MNT-59, RAF-18 (4.2), Done**, merge `a4f89fc`:
  - The worker branch was brought level: `feat/contracts` merged in, with `pnpm-workspace.yaml`
    resolved to `feat/contracts`' version.
  - The worker joins the pnpm workspace on Node 24 and pnpm 12. The lockfile is +22 / −0; pnpm
    re-resolved `@scure/bip32`'s `@noble/curves` to 1.9.1, and I held it at 1.9.7.
  - New payout step `vaultClaims`. It signs a winner's ticket only when the prize chain's vault
    carries the draw's `manifestHash`, its cycle has started, and it trusts the worker. Tickets are
    served at `GET /tickets/:openIndex` and `?wallet=`.
  - It records each claim with `recordPayout` and the claim's own transaction, and retires wins
    once recorded or expired.
  - Each chain is read once per pass and a failing chain is contained. At start it refuses a chain
    without the vault, or a chain listed twice.
  - New alarms: `not-the-signer`, `prize-chain-unconfigured`, `prize-chain-failing`,
    `terms-mismatch`.
  - The Docker image links the client's `viem` peer to the worker's.
  - Self-review: `reports/raf-18-diff-review.md`. The review's fixes A–I are in `74a5105`.
- **RAF-18's Scenario passed on the testnets** with the person, 18:00–18:30 UTC. Box and vault
  were on 46630; the draw on Arbitrum Sepolia was a test `PrizeDraw` at
  `0x1E0F58140e30FFEf81A050f0079309c124290823` with `PLAYABLE` 4 so that wins occur, on the
  rehearsal subscription.
  - Cycles 3 and 4 ran: four wins were claimed and recorded with their claims' transactions, a
    relay out of turn was refused with `OutOfOrder`, and bear 1 opened in both cycles.
  - Gas measured: about 135,000 per relay and 75,500 per record (now in the worker's README).
  - Left there: the test draw is still a consumer of the rehearsal subscription, and cycles 3 and 4
    each hold one unwon prize (1 test $MNTD) until released.
- **PR #26 merged** (12:17 UTC). **`feat/contracts` `9643adc` is PR #28**, the worker. Gates green
  there: 313 forge tests, coverage 100/100, Slither 47, verify 15/15, client 143, worker 28,
  webapp 89, Docker image built.
- **The person's keystore `rehearsal`** (the rehearsal wallet) signs every testnet step; Claude
  prepares the commands and reads the chains.
- **`tasks.md` for tranche 2 has no unticked line.**

**Mainnet deploy: MintABear and Activation (20 October, done).** Prompt:
`docs/prompts/2026-10-20-mainnet-deploy.md`.
- **Deployer: the rehearsal wallet `0x7672D1F3C832796D378827019a9f9Bf4D80404Aa`** (keystore
  `rehearsal`), not `0x0e15…6ff2`: the person's choice on the day. It holds no role afterwards.
  It had 0.01 ETH on 4663; both deploys cost about 0.00013 ETH, and it is at nonce 5.
- **Config:** `4663.json`'s `mntd` is MINT's $MNTD `0x62Ed…a967` (CQ-2, resolved), with the
  config test pinning it: NFT `mnt/OPS-2-mainnet` at `3cb2c27`, merged into `feat/contracts` as
  `be600b9` on the person's approval and pushed (20 October), so it is in the open PR #28 (head
  `feat/contracts`). 313 tests pass; both checks here pass.
- **Read back on 4663:**
  - `MintABear`: `maxSupply` 4444, validator V3, owner the deployer, pending owner MINT's admin
    (`PotentialOwnerUpdated`), no drop configured, royalties and URIs empty.
  - `Activation`: `BEARS`, `MNTD`, 18 decimals, thresholds 1,666…41,666 × 10^18, weights 100…200,
    owner MINT's admin, paused.
  - `verify.sh 4663 --check`: both `exact_match`.
- **Broadcast files:** NFT's untracked `broadcast/Deploy.s.sol/4663/` holds only the real runs
  (`run-1792496308501.json`, `run-1792496478742.json` and the `-latest` copies). An anvil fork of
  4663 also reports chain id 4663, so a fork rehearsal writes into the real directory. Its files
  are moved to the session scratchpad. Rehearse on a fork with a different `--chain-id`, or move
  the files out after.
- **Forge's broadcast mislabels hashes:** `runCollection-latest.json` pairs some transaction
  hashes with the wrong call (all four landed in one block). The hashes in "Verified on-chain
  facts" are read from the chain.

**Pre-production review of `release/1.1` (20 October, afternoon).**
- **Scope:** every surface a user can reach on staging, MINT's code included:
  - the webapp's `/nft`, `/claim`, `/mntd`, `/swap` and their API routes;
  - `apps/whitelist-api` and the shared packages;
  - our client and `apps/box-worker`;
  - the 4663 deployment, read back.
- **Report:** `reports/2026-10-20-release-1.1-review.md`. The attack scripts and the stack launcher
  are in `reports/2026-10-20-phase2/`.
- **Phase 1, static review** (three parallel reviewers, each finding verified by hand): 2 High,
  8 Medium, 11 Low, 6 Info.
  - **The worst, H-1:** `/claim` fetched `/api/vesting`, while the route is `/api/claim/vesting`, so
    nobody could load an allocation, on staging or app.getminted.io. The bug came in with the
    consolidation `d81a1fe` (16 October).
  - **The whitelist register held up:** row locks, DB constraints, single-use challenges, the
    freeze and the CSV caps.
- **Phase 2, adversarial QA:** run on a local stack, the webapp as a production build on testnet
  46630, through the public routes only.
  - The whitelist path held against 23 attacks: auth forgery, route escapes, body tricks, wallet
    theft and replay, races (8 parallel claims give exactly 2 spots; two accounts racing for one
    wallet give one winner), and per-visitor limits.
  - The claim, transaction-status and Relay routes held against 29 of 30. The 30th was Info: a
    mis-checksummed address is normalised on a public read.
- **Fixes:** six branches, each with a test that fails without it. The person accepted each one;
  they were merged into `feat/contracts` and shipped as #32:

  | Branch | Findings |
  |---|---|
  | `mnt/defect-claim-vesting-path` | H-1 |
  | `mnt/defect-worker-hardening` | H-2 (a malformed request killed the worker), M-5, M-6, M-7, L-4, L-10 |
  | `mnt/defect-claim-minblock` | M-2 |
  | `mnt/defect-proxy-hops` | M-3: production refuses `APP_TRUSTED_PROXY_HOPS=0` |
  | `mnt/defect-swap-stale-quote` | M-1 |
  | `mnt/defect-swap-token-override` | L-11: production refuses a foreign `SWAP_MNTD_ADDRESS` |

- **Gates on `ca8235e`:**

  | Suite | Result |
  |---|---|
  | forge | 313 |
  | client | 143 |
  | webapp | 95, now 96 with #31 |
  | worker | 34 |
  | whitelist API | 69 |
  | core / server-kit / whitelist-client | 12 / 7 / 3 |

  `next build` also passes with no env set.
- **Board:** 21 Defects (Work Kind Defect, `MNT Claude`).
  - MNT-175 to 185 are fixed and In Review; Done is the person's.
  - MNT-186 to 196 are Open. Three wait on MINT: MNT-187 (smart-account openers on prize chains,
    RAF-36, a decision), MNT-188 (what a wager-API 404 means, WL-1) and MNT-186 (staging env).
    The rest are Lows to schedule.
- **MINT's answers today:**
  - Production's whitelist API keeps the live register's database. `release/1.0` and `1.1` share
    migrations 001 to 003, so there is no schema change. Testing app.getminted.io therefore writes
    to the real register.
  - The production claim env is `CLAIM_CHAIN_ID=4663`, Distributor `0xFC53…B601` (checked: its
    `TOKEN()` is $MNTD). `CLAIM_CLAIMS_ENABLED` is MINT's switch for when releases open.
  - Calea told MINT to drop `SWAP_MNTD_ADDRESS`, `CLAIM_TOKEN_ADDRESS` and
    `LOCKED_STAKING_ADDRESS` from production (all redundant or dangerous), and that
    `SWAP_RELAY_API_KEY` and `MNTD_POOL_ID` are missing.
- **Worktrees:**
  - `~/trees/NFT-qa`: detached, the integration checkout of the stack.
  - `~/trees/NFT-worker`: the merged worker branch.
  - `~/trees/NFT-fix`: `feat/contracts`.
  - Remove the first two when Phase 4 is done. The six `mnt/defect-*` branches are merged and can
    be deleted.
- **Lesson:** every suite was green on `release/1.1` while H-1 was live. No test tied a browser
  call to a route. Both #31 and #32 now add one.

**After #32 (20 October, evening).**
- **Both hosts serve #32**, confirmed at 15:34 UTC:
  - app.getminted.io: `/ready` ready, claim on 4663; `/api/claim/vesting` answers mainnet
    allocations, so MINT's "We could not load your allocation" is fixed in production.
  - Staging: `/ready` ready, claim and `/mntd` staking on 46630.
  - Both `/ready` answers mean MINT set `APP_TRUSTED_PROXY_HOPS=1` and cleared
    `SWAP_MNTD_ADDRESS`; either missing would have kept the old build.
- **MetaMask pass, `/nft` on staging** (the person signs, from `0x7672…04Aa`, logged in with that
  wallet through Privy). Every check passed with no console error:
  - the signed-out view;
  - the login (`/me` 200);
  - binding the NFT wallet with a free signature (challenge → signature → bind, shows ✓);
  - the binding surviving a reload;
  - a pasted wallet the person doesn't own (`0xA10D…`), refused in the browser before any request
    ("You connected 0x7672…, not the pasted wallet…");
  - cancel restoring the panel;
  - logout resetting to the signed-out view.

  The nav's network reads "Robinhood Chain" (mainnet) on staging, which is MNT-186.
- **MetaMask pass, `/mntd` on staging (testnet LockedStaking `0x33ae…f283`).** MINT sent
  `0x7672…` 10,000,000 `0x15CF…` MNTD.
  - Approve exactly 100 (`0x92bc…dbfd`, allowance read back 1e20).
  - `stake(100, 1 day)`: lsMNTD 0.27397 = 100/365; MNTD 9,999,900; allowance 0.
  - Position view: no early exit, no second position.
  - `getReward()` twice; the second started with the wallet on mainnet, the page switched it to
    46630 itself, and it went through (`0x5a5b…ec06`).
  - **Unlocks 21 Oct 2026 about 19:35 UTC: test the withdraw (`exit`) after that.**
  - The very first Approve failed with "could not be sent" and reached no wallet; it isn't
    reproducible. Filed as **MNT-197**: the panel discards the cause. MNT-198 is the hero showing
    through the nav.
  - A second wallet extension owns `window.ethereum` on the person's browser; MetaMask comes in
    through EIP-6963.
- **The resilience PR, mintdotio/NFT#33** (open, from `feat/contracts` `eba2524`): MNT-197, 191 and 192,
  all in MINT's webapp, each with a test that fails without it, and all In Review. Webapp 101/101;
  `next build` passes with no env set; no Railway change needed.
  - MNT-197: staking errors are logged to the console and named for the holder.
  - MNT-191: a failed Relay chain list is cached for 60 s.
  - MNT-192: `/ready` answers 200 with `"claim": "unavailable"` when only the claim RPC is down,
    and 503 for broken configuration.

  Merging it redeploys staging. After it merges, fast-forward `feat/contracts` to `release/1.1`.
- **Pricing report for the CEO:** `reports/2026-10-20-MintABear-work-for-MINT.pdf`, with its HTML
  source beside it; regenerate with Chrome headless `--print-to-pdf`. It has three parts:
  - the contracted scope, delivered;
  - DEL-10's items, beyond the SoW but already listed;
  - extras A–G: the whitelist register, whitelist and TGE go-live support, the web-app review,
    rework from MINT's changes, the monorepo move, decision support.

  Board-logged time covers only E and F (about 23 h, a lower bound). A–D and G need the person's
  day estimates.
- The local QA stack is stopped (`docker compose stop`, no volumes removed).

**29 October: MINT's new requests.**
- **BearDrop, holders' $MNTD claimed per bear** (MINT asked so as not to airdrop; billed as an extra, DEL-13).
  Grilled and specified in two rounds, archived as `2026-10-29-dst-bear-drop`. The new family is DST
  (`openspec/specs/distribution`, §6a), with OPS-2 and DEL-6 modified.
  - MINT's answers resolve CQ-25 to CQ-28: 500 $MNTD for each of the 4,444 bears, the team's included
    (2,222,000), 90 days, rounds left open, no external review.
  - Board: milestone MNT-199; DST-1 to DST-6 are MNT-200 to MNT-205; CQ-25 to CQ-28 are MNT-206 to
    MNT-209, Done.
  - Pick order: `openspec/changes/tranche-3/tasks.md`, DST-5 first.
  - Dates: testnet run by 12 Nov; mainnet 13–14 Nov (deploy, load, check, handover); MINT funds and opens.
- **Whitelist extended to 7 November**, and the OpenSea stage moves with it (archived
  `2026-10-29-wl-5-campaign-to-7-november`). CQ-1 is back to follow-up as §10's O1, needed by 3 November,
  with the default: close 7 Nov 12:00 UTC, stage 9 Nov 12:00 UTC.
- **The worker key after Railway's incident.** MINT has a call on Tuesday 3 November at 23:00, timezone
  unconfirmed. The brief is `reports/2026-11-03-call-worker-key.md`.
  - Nothing on mainnet is exposed: no draw, vault or box is deployed, `vault.json`'s signer is unset, and
    `42161.json`'s subscription is 0.
  - The testnet draw's worker is `0x18D2…1Eff` (10 txs, about 0 ETH).
  - The recommendation: treat that key as burned, have MINT make a fresh mainnet key, and deploy the
    vaults with its address.
- **On-chain, 29 October:** `MintABear` 0 minted, `baseURI` empty, and its owner is still the rehearsal
  wallet `0x7672…04Aa`, because MINT's admin has not called `acceptOwnership()`. `Activation` is paused
  and owned by the admin.
- **Board read-back:** one pre-existing problem. MNT-188 (Spec Ref WL-1, informative) is open; Cancel or
  close is the person's call.
- **§10 repaired:** commit `133c8ff` had left "listed i### Open items" garbled in `SPECIFICATION.md`.

**3 November: the call with MINT (Iñigo; notes pasted by the person).**
- **The worker key.** The person explained both roles and the leak risk; Iñigo confirmed the key must be
  separate from the prize wallet `0xf6c0…83e3`.
  - **Decided:** a fresh **hot wallet** (an EOA, Iñigo's choice over a MINT multisig, for speed), one key
    for both roles (worker and every vault's signer). The KMS option was not taken up. Keys can be
    rotated later (`setWorker`, `setSigner`).
  - **Sent:** the instructions, `reports/2026-11-03-mint-worker-key-instructions.md` (MINT-facing,
    no private references), went to MINT after the call.
  - **MINT's next step:** Iñigo creates the wallet and sends its **address** encrypted (SSH or an
    encrypted message). Calea then writes it into `vault.json`'s `signer` and deploys the draw, the
    vaults and the box with it (brief's §6); MINT's admin calls `setWorker`.
  - **Not answered on the call:** whether `0x18D2…1Eff` is the Railway key and where else it lives;
    Railway's hardening (secrets rotated, 2FA, members, audit log); who holds the new key's backup.
    These are in the instructions' closing questions; chase them if Iñigo's reply leaves them out.
- **The NFT launch: tentatively 10 November.** MINT decides by mid-week (about 5 November) whether to
  keep it or move it to 12, 13 or 15 November. Not recorded in CQ-1 yet: the notes don't say whether
  "launch" means the whitelist stage or the public stage, and the date isn't final. CQ-1 stays
  follow-up; its `Needed by` (3 November) has passed.
  - The whitelist campaign still closes on 7 November; a 10 November stage leaves the 48 hours after
    the freeze.
  - The first mystery-box cycle (was 4 November) is moot until holders have bears: after the launch.
- **MINT's frontend has not started.** Iñigo has been on the token and Kitsune. He has the three
  Markdown prompts Calea sent in chat earlier (one general, two for the UI), will set the site up
  locally and on staging, and will tell Calea when it is ready for the mainnet deploy and the UI
  integration. Calea's mainnet deploys of the box wait for that and for the key's address.
- **The mainnet contract deploy:** the person offered to deploy "the latest contract PR" to mainnet or to
  leave it to Lorenzo (lcampanis). Who does it was not settled.
- **Not raised on the call:** `acceptOwnership()` on `MintABear`; BearDrop round 1's list and checksum
  (sha256 `6161d7ad…c910`); the whitelist close hour; Activation's switch-on; the first royalty split
  (5 November); MNT-187; PR #43's merge.

**20 November: state read before the call with MINT.** The brief is
`reports/2026-11-20-call-contract-state.md`; every value in it was read on-chain that morning. The
call's outcomes are in the 24 November entry below.
- **The collection that mints is MINT's, not ours.** MINT's site (`release/1.5`,
  `apps/webapp/src/features/bears/deployments.ts`) and its `docs/post-mint/LAUNCH-CHECKLIST.md` name
  `0x96ba687Ad4F1F5213E676cEb7556c48F02ab4dD1` on 4663: a stock OpenSea Studio clone that MINT's admin
  created on 23 September. It has no `transferNonce`, `exists` or `MAX_BEARS`; its validator and
  `royaltyInfo` read zero; its public stage is 26 November, 18:00 to 20:00 UTC.
  - Our `MintABear` `0x655e…cB28` is unused, still owned by `0x7672…04Aa`, the offer to the admin
    never accepted.
  - `Activation` `0xAbd2…159b` is bound to ours and cannot work with the Studio collection. The box,
    the draw, the vaults and `BearDrop` can; `Deploy.s.sol`'s `_requireCollection` refuses the Studio
    address.
  - Open with MINT: whether the Studio collection is final, and the reset rule for an `Activation`
    without the counter.
- **Nothing else is deployed on mainnet.** `42161.json`'s subscription is 0 and `vault.json`'s signer
  is unset: the new worker key's address has not arrived.
- **No key needs rotating on-chain.** `0x18D2…1Eff`, the testnet draw's worker, is Calea's own
  throwaway key from the 15 October rehearsal (its report lists it; the chain shows one `setWorker`,
  by Calea's wallet that day, and no transaction from the key since 12:39 UTC). It was never the
  Railway key, though the 29 October brief asked MINT whether it was and MINT's checklist repeats it
  as fact. No key MINT held has ever had a role on a draw or a vault. MINT speaks of a key compromised
  by "the Relay incident" and of transferring ownership; which key they mean is open, and so are
  Railway's hardening and the new mainnet worker address. The testnet draw needs `setWorker` again
  before any staging run, since that key is deleted.
- **The whitelist register is frozen** (MINT's report: 750 spots, export sha256 matching). The CSV
  and its sha256 have not reached Calea, and the allowlist root on the Studio collection is zero.
- **MINT's branches moved:** production is `release/1.4`, staging is `release/1.5`; `feat/contracts`
  `c94c036` is in both (PR #43 merged on 2 November). Calea's pull requests target `release/1.5`.
  Node 24.22.3, Next 16.4.6. CLAUDE.md still names `release/1.1` and `release/1.0`.
- **MINT edited the worker and the client** in its PRs #52 and #53 and added
  `test/mocks/MockRoyaltyRouter.sol`; our gates have not run on `release/1.5`.
- **New asks in MINT's checklist:** a royalty router ("Calea's to write and audit"), a `BearDrop`
  with a wagering voucher, 888 $MNTD per bear against our list's 500, royalties of 6.9% against the
  specification's 5%.

**24 November: the call's answers, `Activation` for the Studio collection, MINT's testnet set.**

MINT's answers to the brief's §8, as the person relayed them on 24 November:
1. **The Studio collection `0x96ba…4dD1` is final.** MINT knows it differs from the audited
   `MintABear` (no supply cap in code, holders can burn, no transfer counter) and keeps it.
2. **`Activation` is redone for it, keeping the old rule:** a transfer always returns the level to
   zero, even when the bear comes back to a wallet that held a higher level. Parked until
   25 November; what was established is below.
3. **No key was compromised.** The item is closed; nothing to rotate.
4. **The mainnet worker key's address:** not available yet. Open.
5. **Royalties are 6.9%.** The specification says 5%; COL-6 is to be amended.
6. **The stage times, the team mint and the whitelist stage:** MINT's, outside Calea's scope.
7. **`BearDrop`:** 888 $MNTD per bear, unlocked by a wagering voucher, run off-chain by MINT.
   Outside Calea's scope; our on-chain `BearDrop` (DST-1…6) is not used on mainnet.
8. **The royalty router:** open. MINT has not renewed its contract with Calea, so Calea builds
   nothing until it does; once signed, the router is Calea's to deliver.
9. **The first mystery-box cycle (date, prize chains) and `Activation`'s switch-on:** open.
10. **The admin's gas on Arbitrum One** (about 0.002 ETH for `setWorker`): open.

None of this is in `openspec/` yet (step 3 below).

**`Activation` for the Studio collection: what was established (decision on 25 November).**
- `0x96ba…` is an EIP-1167 clone of OpenSea's `ERC721SeaDropCloneable` at `0x09a2…dd6a` (21,257 B;
  the source is `lib/seadrop/src/clones/`). It exposes no per-token transfer state: no counter, no
  `explicitOwnershipOf` or `tokensOfOwner`, and ERC721A's ownership timestamp is internal. After
  A→B→A everything a contract can read about the bear is as it was, so no design gives free
  transfers and an automatic reset together.
- **The clone calls its transfer validator with STATICCALL** (bytecode offset `0x2fbf`), although
  its `getTransferValidationFunction` reports `isViewFunction = false`. Proven on a fork of mainnet
  in `reports/2026-11-24-validator-poc/` (`forge test -vvvv` there): with a validator that
  increments a nonce set on `0x96ba…`, every transfer reverts `StateChangeDuringStaticCall`, the
  bear stays and the nonce stays 0; a read-only validator runs on the owner's `transferFrom`,
  `safeTransferFrom` and an operator's transfer. A validator can refuse a transfer and never record
  one, so the proposal the person was sent on 24 November ("a custom transfer validator that
  increments a nonce per NFT") fails its own first condition. Mints and burns skip the validator;
  the admin's `setTransferValidator(0)` is the only way around it.
- **Options weighed:**
  - reset by anyone: `reset(id)` clears a record whose owner no longer holds the bear, and a
    watcher calls it on every `Transfer`; a round trip completed before anyone resets keeps the
    level;
  - **the return guard**: a read-only validator MINT's admin sets on `0x96ba…`, refusing the bear's
    return to the wallet that burned while that record stands; anyone's `reset` clears it, and the
    bear arrives at level 0. Sales stay free; airtight while the admin keeps it set; how OpenSea
    handles a validator that is not Limit Break's is unproven on mainnet, and 46630 cannot show it;
  - the full lock: no activated bear moves until its holder's `release(id)` zeroes it; an
    activated bear listed on OpenSea fails to fill;
  - the strict rule off-chain, from `BearActivated` and `Transfer` events;
  - custody (a stake), which moves bears out of holders' wallets and reworks the box, the split,
    the Status link and `/nft`;
  - rejected: an approval marker (the owner re-approves), a wrapper NFT, a counting validator
    (STATICCALL).
- **Recommended, the person's choice pending:** reset by anyone, the return guard, and a refusal
  for a bear held by a token-bound account of the collection. Bear ids bounded in `Activation`,
  since the clone's `maxSupply` can be raised; a burned bear (`ownerOf` reverts) reads as cleared.
- **GoatStreet** (`0xc211…c929`, Cashmere Labs, the same Studio implementation, Limit Break v5
  validator `0x721C008f…42e3`) uses reset by anyone. `GoatSoftStake` `0x29A2…2969` (verified on
  Sourcify) records the owner, anyone may `kick(id)`, and its NatSpec accepts the gap ("nothing on
  the collection calls into here"). It refuses goats held by the collection's own ERC-6551
  accounts, since a basket parked in one goat's wallet would keep its levels when that goat is
  sold, and it treats a reverting `ownerOf` as a burned goat. Its levels are holding time, not burns.
- **Importing our `MintABear` `0x655e…` into OpenSea instead** is possible in principle: it is
  SeaDrop v1-native, SeaDrop v1 is live on 4663, and OpenSea already indexes it as `mintabear`. It
  needs the admin's `acceptOwnership()` and OpenSea support linking it to Studio, unproven and of
  unknown turnaround. Not pursued: MINT keeps the Studio collection. Rehearsal unknowns 1 and 2
  (Studio taking over our contract; SignedZone orders under V3) are moot with it. Overtaken on
  25 November: MINT asked for exactly this (the 25 November entry).
- **Testnet for v2 (the person's choice):** a new stock `ERC721SeaDropCloneable` on 46630 set up
  like mainnet's, a new `MysteryBox` for it (a box's collection is fixed), v2 and the guard, owned
  by MINT's testnet admin. Before `/nft` works with a stock collection, the client's bear reads
  (`transferNonce`, `exists` in `activation.ts`) and `events.ts`'s `TransferNonceAdvanced` reset
  must change.

**MINT's testnet set, checked 24 November.** MINT ran its own `bears:testnet`; its admin, owner
and prize wallet is `0x2689f84287c601828470b94278E54fe75145F5e7`. Every contract from our code is
byte-identical to our build (immutables masked; `release/1.5`'s contract sources are `c94c036`'s
plus a test mock), and the admin owns each:

| Contract | Address | Read on 24 November |
|---|---|---|
| TestABear (46630), our `MintABear` | `0xeda2Bc13211d361048e24bf34f86ba8FaCa2AD73` | royalty 690 bps to the test router; no validator; 4,444 of 4,444 minted |
| `Activation` | `0x2285D701dd8529Ff773813a5D6f059c97780c9Da` | bears TestABear, $MNTD `0xaaD5…e595` (MINT's testnet token), unpaused |
| `MysteryBox` | `0x7A3010B23Cf7528064EA4FB7F7C7422f8DF7AbBA` | cycle 1, nothing opened |
| `BearDrop` | `0x31e51460901e3b9Fb75106D56c84FD9FB55174a6` | one round, 600,000 $MNTD owed |
| `PrizeVault` (46630, Sepolia, Curtis) | `0x5514c86E08Dd67a7d325E73986cb9f0AB6d1e155` | signer the worker `0x35C1…DD05` on all three |
| `PrizeDraw` (Arbitrum Sepolia) | `0xbA0A8A1AAC1516d6d6234151D54dabf74498420D` | worker `0x35C1fbcf3d8a71e55AB63472e9EE6bC91d6DDD05`, playable 4,444; VRF subscription 0.02 ETH native, the draw its consumer, no requests yet |
| Rewards router (test) | `0xaaA321bbC78C1CD12a4Da0b10E25CAbB227D1A20` | MINT's mock; not compared |
| Prize NFTs | Owls `0x434A…0279`, Foxes `0x0eb9…9Bd6` (46630); Frogs `0x51b6…5C4F`, Whales `0xf045…9309` (Sepolia); Tigers `0xeda2…AD73` (Curtis) | MINT's mocks; not compared |

The admin holds gas on all four chains (0.099 ETH on 46630, 0.030 on Arbitrum Sepolia, 0.038 on
Sepolia, 0.42 APE on Curtis). The gaps, told to the person:
- **No cycle is open.** Cycle 1 ran from 20 November 18:18 to 22 November 18:18 UTC with no
  openings; the admin schedules cycle 2 on both chains and registers it on the vaults
  (`/nft/admin`).
- **Cycle 1's prizes are still reserved** on all three vaults (`released(1)` reads false), so
  registering them again for cycle 2 fails `Unfunded` until someone sends `release(1)` to
  `0x5514…e155` on each chain; anyone may, since the window closed on 22 November at 19:18 UTC.
  Neither MINT's admin page nor its worker ever calls `release` (the client has `planRelease`), so
  on mainnet too a finished cycle's unclaimed prizes carry over only if someone sends it by hand:
  a "Release cycle" step belongs on `/nft/admin` before the first mainnet cycle.
- **The mint is sold out,** so MINT's testnet doc's "Mint 3 test bears" fails; testers need bears
  sent to them.
- **The worker has never sent a transaction** (nonce 0; 0.01 ETH on Arbitrum Sepolia, enough for
  hundreds of relays): check its service runs.
- **Staging must set every `BEARS_*` address:** `deployments.ts`'s testnet defaults are our retired
  set below.
- **TestABear has the counter,** so the testnet does not exercise the Studio collection.

**Our rehearsal set is retired, not handed over** (the person, 24 November). `MintABear`
`0x8108…0A05`, `Activation` `0x3895…ef2f`, `MysteryBox` `0xA15a…55a7` and `PrizeVault`
`0xae51…383d` on 46630, and `PrizeDraw` `0x8108…0A05` on Arbitrum Sepolia, stay owned by
`0x7672…04Aa`. MINT's own testnet doc calls them unusable, and MINT is to be told they are retired.

**25 November: MINT's admin owns our `MintABear`; the drop is to move to it.**
- **The ask.** Iñigo, in chat at 12:03: send ownership of "the collection contract you created" to
  `0x153052B43c8fD4ec01f14D1Edd8660778daa6141` and it can show up on OpenSea drops, where he sets
  up the new page. The contract meant is our `MintABear` `0x655e…cB28` (the person), so mainnet
  would have `MintABear` and `Activation` as built.
- **Our half was already done.** The deploy offered ownership to that same address on 20 October
  (`PotentialOwnerUpdated`, block 93,422,005, tx
  `0x02a673abde66eff470b46669848b972c205f1a2313107c527c7ca920b57a3788`), and the offer still
  stood: only the owner can change it, and the deployer `0x7672…04Aa` had sent nothing since
  (nonce 5). Simulated first: `acceptOwnership()` from the admin passed (34,458 gas, under
  0.000001 ETH); from anyone else it reverts `NotNextOwner()`.
- **Done by MINT's admin:**
  - `acceptOwnership()`: block 123,004,350, tx
    `0xa104abb641563e773d3f02004a28efedc9297a7cdbe32f07fefea834f1cd4f91`
    (`OwnershipTransferred(0x7672…04Aa, 0x1530…6141)`);
  - `updateAllowedSeaDrop([0x00005EA0…4bf5])`, the RUNBOOK's step 2: block 123,004,846, tx
    `0x85c574bf42db58637655b984e90618b29bf6646b98e311265da23f992ac551d6`
    (`AllowedSeaDropUpdated` with SeaDrop v1 alone).
- **Read back, the RUNBOOK's "Ownership handover" (simulated calls, nothing sent):**
  - `owner()` is the admin; no offer is pending (a second `acceptOwnership` reverts
    `NotNextOwner`); an owner call from `0x7672…04Aa` reverts `OnlyOwner`. Calea holds no role on
    mainnet.
  - SeaDrop v1 mints (`mintSeaDrop` simulated from it); any other caller reverts
    `OnlyAllowedSeaDrop`.
  - `maxSupply` 4,444, validator V3 `0x721C…cd1B`, 0 minted.
  - SeaDrop's state for the collection is empty: creator payout, allowlist root, fee recipients,
    signers, payers, token-gated tokens, public drop. Nothing was set before the handover.
  - `Activation` `0xAbd2…159b`: owner the admin, paused, `BEARS` `0x655e…`, $MNTD `0x62Ed…a967`.
- **What it changes once MINT confirms the drop is on `MintABear`:**
  - **`Activation` v2 is not needed.** v1's counter gives MINT's rule as it stands: any transfer,
    a return to the burner included, reads level 0. The 24 November analysis and the validator
    proof stay as the record of why the Studio collection could not.
  - **The testnet already matches mainnet:** TestABear is our `MintABear`. The 24 November gap
    "TestABear has the counter" and point 5 of the testnet message fall away, and no stock clone
    or v2 goes to 46630.
  - **The box, the draw and the vaults deploy against `0x655e…`;** `_requireCollection` accepts it
    as it is.
  - **Rehearsal unknowns 1 and 2 are live again:** Studio taking over our contract (Iñigo's page
    shows it) and OpenSea's sales under V3 (one team bear listed and sold before the page is
    public; OPS-6's `setTransferValidator(0)` lifts enforcement in one call if sales fail).
- **Still on MINT's side before the drop:**
  - **The Studio collection's public stage still stands** on SeaDrop v1 for `0x96ba…`:
    26 November, 18:00 to 20:00 UTC, one per wallet, fee 1,000 bps, fee recipients restricted.
    It opens without an OpenSea page; if the drop has moved, it must be removed.
  - **Studio on `MintABear`:** `baseURI` (the clone's is `ipfs://bafkreic4…svhy`), `contractURI`,
    royalties at 6.9%, the creator payout and the stages are all empty. `maxSupply` stays 4,444.
  - **MINT's site** names `0x96ba…` (`deployments.ts`, `LAUNCH-CHECKLIST.md`); it needs
    `0x655e…cB28` with deploy block 93,422,005.

**Mainnet smoke test, 25 November afternoon (read-only; nothing sent).** Read at block 123,142,353
(15:20 UTC). The message to MINT is `reports/2026-11-25-message-to-mint-mainnet-check.md` (the
person sends it).
- **Studio configured the drop on `MintABear`** (admin txs `0xecdb7f6e…7308`, block 123,109,237, and
  `0x2260878b…66b5`, block 123,109,621):
  - SeaDrop v1's public stage: 26 November 18:00 to 20:00 UTC, free, one per wallet;
  - OpenSea's fee recipient `0x0000a26b…a719` the only one allowed; payer `0x0729…97f7`; creator
    payout the admin; `maxSupply` written again as 4,444;
  - OpenSea's signer `0xfCe4…F8C3` for the allowlist stages, allowed 26 November 15:00 to
    27 November 20:00 UTC.
  - The drop JSON (`ipfs://bafkreigbng…cube`): Team 15–16 (444 per wallet), GTD 16–17 (5), FCFS
    17–18 (1), Public 18–20 (1), each capped at 4,444. The preview is
    `opensea.io/collection/mint-a-bear`.
  - The allowlists are signed by OpenSea's server, with no Merkle root on-chain, so `compare` (WL-4)
    cannot check them.
- **Simulated** (`eth_call` with `--block.time`):
  - `mintPublic` at 18:01 passes; a second bear, 15:01, 20:01 and another fee recipient are refused.
  - V3 at level 0, list 0: the holder's own transfer and Payment Processor pass; Seaport without
    SignedZone's authorization fails `CallerMustBeWhitelisted`.
- **Fork test** (`reports/2026-11-25-mainnet-smoke/`, `forge test` there on a fork of 4663, nothing
  broadcast):
  public mint; burn refused while paused; the admin's unpause on the fork; 1,666 $MNTD burned →
  level 1, weight 110, supply down by the amount; A→B → level 0, nonce 1; B→A → still 0, nonce 2;
  Seaport as operator refused.
- **Metadata:** `baseURI` is the pre-reveal JSON (`ipfs://bafkreic4…svhy`, "Mint A Bear Pre-reveal"),
  whose `image` is an MP4 (1.36 MB). `contractURI` and the provenance hash are empty; SeaDrop refuses
  `setProvenanceHash` after the first mint.
- **On-chain royalties are unset:** `royaltyInfo` reads (0x0, 0); OpenSea shows 6.9% from its own
  setting.
- **`Activation`** is paused since construction and was never opened (its only events are the
  constructor's).
- **MINT's site** (`release/1.5`): `deployments.ts` pins mainnet's `bears` to `0x96ba…`, and
  `server/config.ts` refuses any other `BEARS_ADDRESS` on 4663. Re-pointing it is a code change.
- **The Studio collection was postponed, not closed** (admin txs `0xdf16ad8c…`, `0x992e5182…`,
  `0x24b4d9a3…`): its public stage now opens 6 July 2027, 14:00 to 16:00 UTC, with OpenSea's
  signer allowed 6–7 July 2027. `setMaxSupply(0)` on it closes every mint route while nothing is
  minted there.

**Session of 30 November, evening: the mystery box's speed. Done.**
- **MINT measured ~20 min from opening to result on the testnet.** The cause is MINT's worker change
  of 19 November (`73e6067`, in their security hardening): every chain is read at `finalized`, about
  15–20 min behind on mainnet, twice in a row (relay, then ticket). Result ~20 min, ticket ~40.
  Chainlink VRF on Arbitrum One answers in ~2 s (86 requests on our lane, measured).
- **Fix: mintdotio/NFT#57**, open into `release/1.5` from `mnt/RAF-29-posted` (`b0b89fa`, worktree
  `~/trees/NFT-posted`).
  - `SettledHead` in `apps/box-worker/src/finality.ts`: the newest block posted to Ethereum, via
    NodeInterface `0x…C8` `findBatchContainingBlock`.
    - Nitro's bare `execution reverted` means "not posted". `0x` means the chain has no NodeInterface,
      and it is read at `finalized`.
    - Any later failure takes the finalised head for that read; `head-lagging` alarms.
  - Log searches re-read the last 6,000 blocks; receipts are polled every 250 ms.
  - The page polls a waiting win's ticket every 3 s, for up to 15 min.
  - Gates: box-worker 53 tests (16 new), webapp 153, and the build. A senior review and an
    adversarial pass ran, and every finding is fixed; 19 planted breakages were caught.
  - Measured: Robinhood posts in 32–96 s and Arbitrum One in 35–200 s, so a result takes ~1 min and a
    claimable ticket 2–5 min. The Robinhood testnet posts every 3–6 min.
- **Why not `latest`** (MINT's Claude's suggestion): a dropped or reordered relayed opening stops the
  draw for good. A re-opened bear meets `AlreadyResolved`, and only `resolve` advances the draw.
- **Spec:** RAF-29 and RAF-18 modified (`9914fcc`, archive `2026-11-30-raf-29-posted-relay`); the
  board refreshed MNT-43 and MNT-59. The read-back flags MNT-188 (Spec Ref WL-1, informative,
  unresolved), which predates this change: the person cancels or closes it.
- **Reports:**
  - The reply to MINT: `reports/2026-11-30-message-to-mint-box-speed.md`.
  - The go-live notes: stall alarm 300 on mainnet and 900 on staging; openings close 15 min before
    `end`; the new timings.
  - The call brief.
- **Node 24 for MINT's gates:** `export PATH=$HOME/.nvm/versions/node/v24.22.3/bin:$PATH`; nvm's
  default stays 23. The worktree's `packages/contracts/out` is a copy from `~/trees/NFT` (same sources).

**Session of 30 November, late: where the minutes go, and a VRF on Robinhood Chain to try.**
- **With #57, per step** (mainnet, from `open` confirming; wallet approvals left out):

  | Step | Time |
  |---|---|
  | Robinhood Chain posts the opening's batch to Ethereum | 32–96 s, median ~68 s |
  | Worker's next pass (every 3 s); finds and rechecks the opening | 0–3 s; under 1 s |
  | `resolve` on Arbitrum One (receipt polled every 250 ms) | ~1 s |
  | Chainlink answers, the callback records the outcome | ~2 s, 3 s at most |
  | Page reads the outcome (every 2 s) | 0–2 s |
  | **Result shown**; a loser is done here | **~40 s – 1.8 min, usually ~1.3 min** |
  | Arbitrum One posts the outcome's batch to Ethereum | 35–200 s, median ~117 s |
  | Worker's next pass; signs the ticket (no transaction); page polls every 3 s | 0–3 s; ~1 s; 0–3 s |
  | **Claimable** | **~1.3–5.3 min, usually ~3.3 min** |

  The two postings are ~95% of it. Posting and Chainlink are measured on mainnet; the worker's and
  the page's steps come from the code. Nothing has run end to end with #57 yet.
- **The reply to MINT understates two ends.** Its "40 s – 1.6 min" result and "1.2–3.5 min" from
  result to ticket come from the 12-sample run. With the full ranges the same message quotes, a
  result can take ~1.8 min and a ticket can follow ~40 s after it. Fix before sending, if it has not gone.
- **Ethereum (and Base) prizes early in a cycle wait longer; MINT's documents do not say so yet.**
  The worker signs no ticket until the prize chain's settled head has passed the cycle's `start`
  (`apps/box-worker/src/vault-claims.ts:248`). Ethereum's is its finalised head, ~13–19 min behind,
  so an Ethereum prize won in a cycle's first ~15–20 min waits that long for its ticket. Prizes are
  won in list order: put the Robinhood Chain and ApeChain prizes first. Belongs in the go-live notes,
  section 8.
- **Blockhash VRF** (`https://blockhash.xyz/docs/vrf`, guide `/guides/robinhood-chain-prevrandao-vrf`):
  a fork of Chainlink's VRF v2.5 on Robinhood Chain, where Chainlink has no VRF (its v2.5 list,
  rechecked 30 November, has CCIP and Data Feeds only there). Addresses and on-chain state are in
  "Verified on-chain facts".
  - **Trust as Chainlink's, different key holder.** The coordinator checks each proof, so the key
    holder cannot choose a number. It can see it before delivering, and can withhold it. The draw
    never re-requests, so withholding stops the box rather than re-rolling an outcome. The risk is liveness:
    - a single unnamed operator;
    - an EOA owner that can deregister the key;
    - source not verified;
    - one request ever on mainnet.
  - **Conditions before any mainnet use:**
    - verified source, and our diff against Chainlink's v2.5 coordinator;
    - a named operator with a service agreement;
    - the owner behind a multisig;
    - some mainnet record.
  - **The person's decision (30 November):** try it on the testnet on 1 December, show MINT how it
    behaves, and leave the approach to MINT. No spec change until MINT decides: RAF-8 and CQ-17
    name Chainlink on Arbitrum One.
- **What "the same interface" covers** (checked 30 November):
  - **`PrizeDraw` needs no change.** Its one coordinator call (`requestRandomWords`, native payment in
    `extraArgs`) and its callback (`rawFulfillRandomWords`) are Chainlink's, and Blockhash keeps both.
    The coordinator, key hash and subscription are constructor arguments.
  - **`Deploy.s.sol` refuses it.** `_requireCoordinatorAccepts` wants nine words from `s_config`
    (`NoCoordinator`). Blockhash answers six: `0, 2500000, 0, 38900, 0, 60`. The first two are the
    minimum confirmations and the maximum callback gas, as in Chainlink's.
    `s_provingKeys`, `MAX_REQUEST_CONFIRMATIONS` (200) and `getSubscription` answer as Chainlink's do.
  - **The worker takes it by configuration.** Set `ARBITRUM_RPC_URL` to the Robinhood RPC, and
    `DRAW_ADDRESS` and `DRAW_DEPLOY_BLOCK` to the new draw; it identifies chains by RPC.
  - **It is not faster as it stands.** The worker still waits for the box's block to be posted before
    it relays, and for the outcome's block before it signs. The Robinhood testnet posts every 3–6 min,
    so that is slower than today's testnet path. The speed comes only when nothing waits:
    - **For the trial:** the worker reads `latest` when the draw shares the box's chain. A worker
      change; a dropped opening can still strand the draw, accepted for a test.
    - **For production:** `open` requests the number in its own transaction (the box and the draw
      merged, or the box calling the coordinator), so the opening and its request stand or fall
      together. A contract change, a review, and MINT's spec decision.
    - With either, a result shows ~3–5 s after the opening, and a Robinhood Chain prize's ticket a
      few seconds later.
  - **The webapp refuses it.** `server/config.ts` takes `BEARS_DRAW_CHAIN_ID` only when it equals
    the chain `deployments.ts` pins for the home chain: Arbitrum Sepolia for 46630. A draw on 46630
    therefore needs `deployments.ts`' testnet `draw` entry and `DEFAULT_DRAW_CHAIN` changed, which
    is MINT's code. The box page's "posted to Ethereum, then relayed" copy changes with the trial's mode.

**Next, in this order (written 30 November, late):**
1. **Decide at the start (the person):**
   - **Which testnet set.** Ours, retired: box `0xA15a…55a7`, test `MintABear` `0x8108…`, vault
     `0xAE51…383d`, every role the rehearsal wallet `0x7672…04Aa`. No MINT action, but it needs that
     keystore, test ETH on 46630 and a few test bears. Or MINT's: box `0x7A30…AbBA`, vault
     `0x5514…e155`, every role MINT's testnet admin `0x2689…F5e7`, so MINT schedules and registers.
   - **How MINT sees it.** On their staging, which needs the webapp change in their repository, or
     through our local run and a report with timings.
   - Recommendation: our set, run locally, then the report; staging once MINT wants it hands-on.
2. **Branch** `mnt/blockhash-vrf` off `mnt/RAF-29-posted` (#57's worker), in a new worktree
   `~/trees/NFT-blockhash`. Track it on the board as a `NONE` Task.
3. **Deploy script:** let `_requireCoordinatorAccepts` take Blockhash's six-word `s_config` (keep
   `NoCoordinator` for a wallet or another contract), with its test. A draw config for 46630
   (`script/config/46630.json` is the box's, so a new name): coordinator
   `0x000094b5303272ea593137ca65b4B15200bFb10C`, key hash
   `0x465935d015973a8fd1c8e626980e7b1db70d4773afcf5b11d3de4ff20ee87803`, native payment,
   confirmations 1. Wins need a small `playable` (the 19 October worker test's draw used 4), and
   `runPrizeDraw` fixes it at 4,444, so the trial's draw is created outside it.
4. **Subscription** on Blockhash's coordinator (46630), from the draw's owner: `createSubscription`,
   `fundSubscriptionWithNative`, then create the draw, `addConsumer`, and `setWorker`.
5. **Worker:** the `latest` mode when the box's and the draw's chain ids match, logged on the first
   pass, with tests. The default stays the posted head.
6. **Run a cycle:** schedule it on the box and the draw, register it on the vault (prizes on 46630),
   open boxes, and time each step (opening → result → ticket → claim) over at least ten openings.
7. **Report to MINT:** the measured timings beside #57's; the trust findings above; what production
   would take (the opening requesting its own number, a review, the spec change). MINT decides.
8. **Then the 30 November list below.** #57 stands whichever way MINT decides, until a switch ships.

**Next, in this order (written 30 November):**
1. **The person sends MINT the reply** (`reports/2026-11-30-message-to-mint-box-speed.md`).
2. **MINT reviews and merges #57,** then tests on staging: results in ~3–7 min there, and the worker's
   first log lines saying "once its batch is on the parent chain". `mnt-1186` conflicts mechanically
   with #57; whichever merges second resolves it.
3. **Then the 25 November list below** (steps 5–7) and the go-live notes' deploys.

**Next, in this order (written 25 November):**
1. **The person sends MINT the mainnet message** today. Before 26 November 15:00 UTC, on MINT's
   side: the provenance hash (if wanted), the site's `deployments.ts`, the Team list, the
   pre-reveal image. Then the testnet message with its point 5 rewritten
   (`reports/2026-11-24-message-to-mint-testnet.md`), unless it already went out.
2. **During the drop (26 November):** read `totalSupply` and the first `SeaDropMint` events after
   15:00. After the Team stage, check that one team bear's OpenSea resale went through under V3
   (unknown 2); if it fails, the admin's `setTransferValidator(0)`.
3. **Read back MINT's fixes:** `royaltyInfo` (690 bps and the receiver), `provenanceHash`, `maxSupply`
   0 on `0x96ba…`, the site's `deployments.ts`.
4. **Drop the 24 November list's steps 1 and 2** (`Activation` v2, the client for a stock
   collection) once the drop runs on `0x655e…`; the decision bullet "Mainnet's collection" below is
   then settled.
5. **The register and the specification** (`/opsx:propose` → archive → commit → `/mnt:board`): the
   24 November list's step 4, without an `Activation` change; COL-5's provenance and COL-6's 6.9% as
   MINT sets them; ACT-15's opening date (29 October) replaced by the switch-on as an open question.
6. **The mainnet worker key's address:** `vault.json`'s `signer`, the Arbitrum One subscription and
   `42161.json`, then the draw, the vault and the box against `0x655e…`.
7. **`Activation`'s switch-on** (open; MINT's): after the site's burn flow works on mainnet, MINT's
   Status boost reads `Activation`, and one small burn with a team bear has passed in a window the
   admin opens and closes (unknown 4).

**Earlier: next, in this order (written 24 November):**
1. **`Activation` v2.** The person picks the mechanism (recommendation above). Then the spec
   change through `/opsx:propose`: the reset rule of COL-3, COL-4, ACT-4 and ACT-5 for a collection
   without the counter, the guard as a requirement, and OPS-2's `_requireCollection`, which refuses
   `0x96ba…` today. Build on `mnt/<ref>` off `feat/contracts`, run the gates, then deploy on
   46630: the stock clone, v2, the guard set on the clone and a new box, owned by `0x2689…F5e7`.
2. **The client for a stock collection:** the bear reads in `activation.ts` and the reset event in
   `events.ts`.
3. **Tell MINT:** the testnet gaps above, and that our rehearsal set is retired. The message is
   written, `reports/2026-11-24-message-to-mint-testnet.md` (the person sends it); follow up on the
   missing "Release cycle" step on `/nft/admin`, needed before the first mainnet cycle.
4. **The register and the specification** (`/opsx:propose` → archive → commit → `/mnt:board`):
   COL-6 at 6.9%; `BearDrop` out of scope (DST, DEL-13); the royalty router as a commercial item,
   open; the worker key, the first cycle, `Activation`'s switch-on and the admin's gas as open
   questions; CQ-1's stages as MINT's.
5. **The mainnet worker key's address** (unchanged since 3 November): `vault.json`'s `signer`, the
   Arbitrum One subscription and `42161.json`, then the draw, the vault and the box against
   `0x96ba…`, after step 1's `_requireCollection` change.

**Earlier: next, in this order (written 3 November, after the call):**
1. **Wait for the worker key's address from Iñigo** (encrypted). On arrival: confirm it by reading back
   its first and last four characters with him, write it into `vault.json`'s `signer`, create the VRF
   subscription on Arbitrum One (CQ-17: Calea holds and funds it) and fill `42161.json`, then deploy per
   the brief's §6. The testnet draw's worker moves off `0x18D2…1Eff` once MINT confirms it is the Railway
   key.
2. **Send MINT the follow-up questions**, `reports/2026-11-03-questions-for-mint-after-call.md` (the
   person sends them): the launch date and which stage it means; `acceptOwnership()`; the old key and
   Railway's hardening; who deploys to mainnet; BearDrop round 1's checksum; MNT-187; PR #43.
3. **CQ-1:** once MINT fixes the date (about 5 November), record it through `/opsx:propose` → archive →
   commit → `/mnt:board`, with the whitelist stage, the public stage, the first cycle and Activation's
   switch-on.
4. Then the 30 October list below, from its step 1 (PR #43), skipping its step 4 (the call).

**Earlier: next, in this order (written 30 October, end of day):**

**State.**
- **Code:** `feat/contracts` `c94c036` is pushed and is the head of the open PR mintdotio/NFT#43 into
  `release/1.1`. The PR's title and description cover:
  - BearDrop;
  - MNT-212: the swap button refuses an amount above the balance;
  - MNT-213: a staking write waits for the wallet to settle;
  - the staging hand checks.

  Merging it redeploys staging (`apps/webapp/**`). Gates:
  - webapp `pnpm check` 116/116 and `next build` on `c94c036`;
  - contracts and client on `f7d8c69` (unchanged since): 358 tests, Slither 54 with no High or
    Critical, client 155/155.
- **Board:** the In Review lane is empty.
  - Done on 30 October: the 14 Defects from 20 October (MNT-175…185, 191, 192, 197), MNT-212 and
    MNT-213.
  - Open from today: MNT-214 (`/claim` has MNT-213's settle race).
  - Still open from before: MNT-186…190, 193…196.
- **Worktrees:**
  - `~/trees/NFT` is on `feat/contracts`. Leave the person's untracked `apps/claim/` and
    `packages/contracts/broadcast/` alone.
  - `~/trees/NFT-fix` is on the merged `mnt/OPS-2-210`; switch it before reusing.
  - `~/trees/NFT-qa` and `~/trees/NFT-worker` are old.
- **Production** moved: app.getminted.io redirects (301) to `getminted.io`; staging is
  `mintabear-app.mintstage.io`, and `/swap` there redirects to `/earn`.

**Steps:**
1. **PR #43 merges** (MINT's or the person's step). Then bring `feat/contracts` level:
   `git -C ~/trees/NFT fetch origin && git -C ~/trees/NFT merge origin/release/1.1`. Push only on
   the person's word.
2. **Staging hand checks** once it is deployed (the person signs; the PR lists them):
   - `/earn` swap:
     - 0.01 ETH against a smaller balance reads "Not enough ETH", disabled;
     - flipped on 0 MNTD, "Not enough MNTD";
     - below the balance, "Swap ETH for MNTD".
   - `/mntd`:
     - Approve right after login opens MetaMask on the first click;
     - Lock with MetaMask on mainnet shows the switch, then the prompt;
     - with MetaMask locked, Claim reads "Your wallet did not answer…" within ~3 s;
     - a `[staking] … retried while the wallet settled` console line names the real error.

   Record the results on MNT-212 and MNT-213, which are Done with these checks deferred.
3. **Before the mystery box opens (4 November):**
   - MINT decides MNT-187;
   - Calea fixes MNT-190 and MNT-195 (item 3 of the 20 October list).
4. **The 3 November call:**
   - the worker key;
   - the mint dates (CQ-1);
   - `acceptOwnership`;
   - the first cycle's date;
   - BearDrop round 1's list checksum (item 3 below).
5. **Testnet run, `tasks.md` 4.1, by 12 November**, with the BearDrop checks in item 1 below:
   - first decide the test $MNTD on 46630 (`0x6357…` in `46630.json`, or `0x15CF…`, which staging
     uses);
   - `verify.sh 46630 --check`;
   - `owner()` read before funding;
   - `load` and `check` timed with `--offline`;
   - `decimals()` reads 18.
6. **Schedule the Lows** with the person: MNT-189…196 and MNT-214. MNT-214's proposal is to move
   `settle` and `sendSettled` from `features/mntd/staking.ts` into `packages/wallet` for `/claim`,
   `/mntd` and `/swap`.
7. **Mainnet on 13–14 November (4.2).** Confirm MINT's admin is a key wallet for round 1, or use
   the runbook's Safe path.

**Earlier: next, in this order (written 29 October):**
1. **BearDrop: resume here.** State at the end of 30 October's review. Nothing is pushed.

   **`feat/contracts` `f0ba784`**, in `~/trees/NFT` (local, `packages/contracts` only). The whole
   contract side of BearDrop is reviewed, accepted, merged and Done: DST-5, 1, 2, 4, 3 (29 October),
   then DST-6, MNT-205 (merge `18b4c05`), and OPS-2, Defect MNT-210 (merge `f0ba784`), both on 30 October.
   - **Gates on `f0ba784`:** 358 tests; dry run matches `verify-dry-run.expected`; `verify.test.sh`
     17/17. On the branch: coverage 98.8% lines, Slither 54 with no High or Critical; quotes 50/0; tree 26/0.
   - **`~/trees/NFT-fix`** is on `mnt/OPS-2-210` (merged); switch it before reusing.
   - **`~/trees/NFT`** has the person's untracked `apps/claim/` and `packages/contracts/broadcast/`:
     leave them.

   **What the 30 October review changed** (details in each Task's comments):
   - **DST-6:**
     - `load` zeroes every bear the file leaves out, so loading the corrected list is the whole
       correction;
     - `decodeBatch(answer, asked)` refuses a short Multicall3 answer (`BatchSizeMismatch`).
   - **MNT-210:**
     - `verify.sh` verifies the BearDrop `runBearDrop` creates;
     - each read-back is pinned;
     - `deployBearDrop` refuses forge's default sender (`DefaultSender`);
     - the runbook takes `openRound`'s `LIST_HASH` from `check`'s output (`hash` assumes 18 decimals),
       lists BearDrop's non-admin steps, and gives a Safe owner's path for a later round;
     - DESIGN says about 150M gas.
   - **Fork run of the whole runbook section on 46630:** deploy through claim, the refusals, close and
     withdraw, all as written. Round 1's list: sha256 `6161d7ad…c910`, `listHash` `0x54e0…adba`.

   **MNT-211 (DEL-6, the client's `drop` module) is Done**, merged as `f7d8c69` (30 October), after
   eight review fixes in `1e21eb6`. The changes:
   - `unclaimed` means the round can still pay;
   - `load` sends only what changes;
   - shortfalls are given in whole $MNTD;
   - BearDrop is recognised by its functions, and its reverts decode under `BearDrop.<fn>`;
   - a claim carries at most 1,000 bears (`MAX_CLAIM_BATCH`).

   **`feat/contracts` `f7d8c69` is ready for the PR into `release/1.1`.** It is 28 commits ahead of
   `ae733f4`, and every Task in it is Done: DST-1 to DST-6, MNT-210, MNT-211.
   - **Full gates green:** 358 tests, coverage 98.6% lines, Slither 54 with no High or Critical, dry
     run and `verify.test.sh` 17/17, client 155/155, quotes 51/0, tree 26/0.
   - It touches no Railway-watched path, and no private reference.
   - The person's untracked `apps/claim/` and `packages/contracts/broadcast/` (real rehearsal
     broadcasts) sit in `~/trees/NFT`: never delete them; clean only files a run itself wrote.

   **The PR is open: mintdotio/NFT#43**, from `feat/contracts` `f7d8c69` (pushed 30 October) into
   `release/1.1`. Merging is MINT's step. Afterwards, bring `feat/contracts` level with
   `git merge origin/release/1.1`, and push only on the person's word.

   **Next:**
   1. Done 30 October: the 14 In Review Defects from 20 October are closed
      (`docs/prompts/2026-10-30-close-in-review-defects.md`).
   2. After #43 merges, the testnet run (4.1). What MNT-211 covered:
      - the id lookup, a wallet's claimable bears (Multicall3), the claim, and the admin calls;
      - `listHash` must equal `OK_HASH` (`keccak256(abi.encode([7, 8], [100e18, 50.5e18]))` =
        `0xc0cf…ed65`);
      - the README tells buyers to read `claimed` before buying, and that a seller can claim before a
        sale settles.

      The RUNBOOK already names the `drop` module (item 6 of MNT-210's review): MNT-211 makes it true.
   2. Then one PR from `feat/contracts` into `release/1.1`, on the person's word. It touches no
      Railway-watched path.
   3. The testnet run, `tasks.md` 4.1, by 12 November. Decide which test $MNTD BearDrop uses on
      46630: `46630.json` names `0x6357…`, while staging's web app uses `0x15CF…`. Hand checks deferred
      to it:
      - `script/verify.sh 46630 --check` names the BearDrop as verified;
      - `owner()` reads the admin before funding;
      - time `load` and `check` on the public RPC with `--offline`;
      - `decimals()` of $MNTD reads 18.
   4. Mainnet on 13–14 November (4.2). Confirm with MINT that its admin is a key wallet for round 1, or
      follow the runbook's Safe path.

   **Open notes for the reviewer:**
   - I-2 (`listHash` unchecked on-chain) and I-3 (no bound on `start`) were kept on the person's word.
   - The pause never moves `end`: the RUNBOOK says never to pause near a window's end.
   - Informational, left as they are:
     - DST-6's `check` reads amounts at `latest` but the round at the fork block;
     - `csvRows`'s file-reading code is still repeated in `WhitelistExport`;
     - `RUNBOOK.md`'s whitelist step lists the readable paths without `test/fixtures/bear-drop-csv/`.
2. **The 3 November call** (the brief's §7): the worker key; the mint dates (CQ-1); `acceptOwnership`;
   the first cycle's date.
3. **BearDrop round 1's list:** Calea writes 4,444 rows of 500 and sends MINT its checksum to confirm.
4. **Testnet run by 12 Nov, mainnet 13–14 Nov.**
5. The items below, from 20 October, that are still open.

**Earlier: next, in this order (written 20 October, evening):**
1. **Give the QA wallet an allocation (MINT, asked):**
   - `0x7672…04Aa` needs testnet MNTD **`0x15CF…211C`**, the token staging's claim and
     LockedStaking `0x33ae…f283` use. It holds only `0x6357…`, which staging doesn't use.
   - It also needs an allocation. Quickest is `transferOwnership(0x7672…)` from `0xA10D…04B5` on
     vesting wallet `0x6810…148C` or `0xAA22…1471`.
   - The MNTD arrived (10,000,000 `0x15CF…`); the allocation for `/claim` has not (Distributor still
     4 rows, at 19:40 UTC).
2. **Resume the MetaMask pass once funded:**
   - `/claim`: view, claim, rejection, wrong network, pending across reload.
   - `/mntd`: withdraw (`exit`) after the 21 Oct unlock; approve, lock and claim are done.
   - `/swap`: UI only. Change the amount after a quote; the button must drop to "Getting a
     quote…" (MNT-184).
   - `/nft`: claims at $50 and $100. These need wagering on mintstage.io by the `0x7672…` account,
     or MINT's credit.
   - `/nft`: an account switch with a second login.
   - Check the chain before starting (`cast` balance of `0x15CF…` and `/api/claim/vesting` for
     the wallet).
3. **Before the mystery box opens (4 November):**
   - MINT decides MNT-187 (smart-account openers on prize chains; a message to send).
   - Calea fixes MNT-190 (the worker re-reads an overlap of blocks) and MNT-195 (the client's
     event reads paged, `mntd` only on request) on their own branches, as one PR, next week.
4. **Board:** all 14 In Review Defects from 20 October are Done (30 October): MNT-175 to 185, 191,
   192 and 197. Each has a `Reviewed — accepted` comment naming its merge commit in
   `release/1.1` and the test that pins it. Both suites passed on a clean `origin/release/1.1`
   `ae733f4`: webapp 108/108, box-worker 34/34. `/ready` was ready on staging and production.
   - Production moved: app.getminted.io now redirects (301) to `getminted.io`.
   - MNT-184's `/swap` check on staging passed: `/swap` now redirects to `/earn`. After a quote,
     both changing the amount and flipping the direction disabled the button and showed "Getting a
     quote…" within one render, until the new quote arrived. Nothing was sent.
   - New Defects, both Done on 30 October, merged into `feat/contracts` and pushed (`c94c036`, in PR #43):
     - MNT-212, merge `75dc706`: the Swap button reads "Not enough <symbol>" above the pay
       token's balance and asks Relay for no quote then. Each side's balance is read once and
       refreshed every 15 s and after a swap.
     - MNT-213, merge `c94c036`, after three review rounds: before a staking write the page polls
       wagmi's `getConnectorClient` for the staking chain and account. Each attempt is bounded
       by the time left of 3 s.
       - A wallet that never settles is not written to and gets a plain reason.
       - If the wallet is on another network than wagmi reported, the page switches once.
       - A network or connection refusal is retried once.
       - Deferred, not filed: writing through the probe's client.
       - The same race in `/claim` is MNT-214, Open, a Low to schedule (proposal: move `settle` and
         `sendSettled` into `packages/wallet`).
     - `feat/contracts` `c94c036`: webapp `pnpm check` 116/116, `next build` passes.
     - PR #43 into `release/1.1` now carries both; its title and description list them and the
       staging checks. Merging it redeploys staging (`apps/webapp/**`). Merging is MINT's or the
       person's step.
     - Hand checks on staging after it merges:
       - `/earn`: "Not enough ETH" and "Not enough MNTD";
       - `/mntd`: Approve right after login; Lock from mainnet; a locked MetaMask reads "did not
         answer".
     - Their worktrees are removed. The branches `mnt/defect-swap-balance` and
       `mnt/defect-staking-retry` are merged and kept.
   - Not done, and not filed: moving the Relay chain list off the shared layout (MNT-191).

   MINT answers MNT-187 and MNT-188. Schedule the Lows (MNT-189 to 196).
5. **Waiting on MINT:**
   - MINT's admin `acceptOwnership` on `MintABear` `0x655e…cB28`, then the RUNBOOK's "Ownership
     handover" (reset the allowed-SeaDrop list, read SeaDrop's state). Calea reads back `owner`.
     At 15:00 UTC the owner was still the rehearsal wallet.
   - Studio (Iñigo): provenance, metadata, royalties (5% to `0xf7E7…0e63`, COL-6), drop stages.
     `baseURI` is empty and royalties are unset today.
   - The worker's Railway service: MINT's key, funded on Arbitrum One, then `setWorker` and
     `setSigner`. The mainnet key also goes into `vault.json`'s `signer`.
   - MNT-146's multisig, against CQ-12. With vaults, moving the admin is also a handover on every
     vault.
   - MNT-164, OPS-4's mainnet checks, when MINT announces the mainnet deployment.
6. **Calea:**
   - The `Activation` burn on mainnet (rehearsal item 4), in a window MINT's admin opens and closes
     again, before 29 October.
   - The VRF subscription on Arbitrum One (CQ-17), into `42161.json`.
   - The worker's hand checks:
     - the client's fund, register and claim for a new cycle on the 46630 vault;
     - a ticket signed by the real worker key;
     - a wrong second prize RPC, which now retries under `startup-failed` instead of being refused
       at start;
     - an RPC that stops answering mid-run (`prize-chain-failing`; the other chain carries on).
   - Send MINT's prompts when the person says.
   - Optionally, remove the test draw from the rehearsal subscription.
7. **Dates:**
   - The whitelist campaign closes 27 October 12:00 UTC. The CSV goes to Iñigo and Calea by 14:00,
     then `compare`.
   - The stage opens 29 October 12:00 UTC.
   - `Activation` is deployed and paused; MINT's admin unpauses it at switch-on, 29 October (ACT-15).

### Tranche 2 — the mystery box

- **Done** (on `feat/contracts`): RAF-32, RAF-27, RAF-28, RAF-34 (`MysteryBox`); RAF-8, RAF-29,
  RAF-30, RAF-33 and Defect MNT-157 (`PrizeDraw`); RAF-16, RAF-17, RAF-19 and RAF-14 (both); the
  client's calls for the page, the admin page and the worker (Defect MNT-158, DEL-6); MNT-160
  (the whitelist registries removed), MNT-161 (every bear plays), MNT-162 and MNT-163
  (`Deploy.s.sol`: Cancun simulations, the box's and the draw's entry points); OPS-4's testnet
  rehearsal (MNT-64), two cycles included.
- **Done since:** RAF-35…37 (`PrizeVault`), OPS-2's and OPS-3's vault Defects (MNT-172, MNT-173),
  DEL-6's vault calls (MNT-174) and RAF-18, the worker (MNT-59): all of tranche 2's lines.

The things to get right:
- **`PrizeDraw` must refuse an `openIndex` out of turn**, so the worker cannot choose which open
  meets which state of the pool.
- **The win rule** is `(word mod idsLeft) < prizesLeft` per cycle, with both counters
  decremented on every resolution.
- **Each cycle's terms are fixed from its `start`**, and match across the two chains
  (`CycleScheduled` on both).
- **A bear is spent per cycle**, not for good.

### Integration

DEL-6 is built (MNT-69; usability pass MNT-131): `packages/contracts-client`, the typed TypeScript client
over the tranche-1 ABIs (viem 2, tested against anvil), and the reference royalty split with the
dead-address exclusion (`bin/split.ts`). Its `README.md` is the portal team's reference: a quick
start through the `createMintABearClient` facade, the error codes with the message each shows a
holder, the voucher backend's rules, events and indexing, and the split. `examples/` holds one
runnable file per flow (mint, whitelist, burn, transfer, errors, indexing and split).
It moves unchanged into MINT's repository, `github.com/mintdotio/NFT` (CQ-14). The mystery
box's calls for the play page, MINT's admin page and the worker are in it too (Defect MNT-158). Its whitelist claim and import modules are not delivered. Calea's part of the UI is the call
surface, review of contract-touching pull requests, and clarifications; the rest is MINT's.

## For the portal team

The call surface after tranche 1 is ACT-14 and COL-12 in the spec, plus the mint's reads; after
tranche 2, RAF-17. Four constraints:

0. **The client library is Calea's deliverable and it is TypeScript** (DEL-6, D9). It is typed
   against the ABIs, covers every call the app makes, and carries its own tests and the revert
   reasons a caller has to handle. MINT builds the page on getminted.io against it. It lives in
   `packages/contracts-client`, and its `README.md` is the reference for everything below.
1. **The whitelist is MINT's backend** (WL-8), and holders mint on OpenSea's drop page, which
   serves each wallet's proof (CQ-19). getminted.io sends no mint; it reads the mint's progress
   (`mint.publicStage`, `mint.allowListRoot`, `mint.stats`).
2. **Activation is approve, then one click.** Approve `Activation` on $MNTD, then call
   `burn(tokenId, amount)` with `amount` from `costToReach(tokenId, targetLevel)`. Anything above
   the level-5 remainder is refused, so nothing is destroyed for nothing. Status links are MINT's,
   kept against the Privy account; `levelOf` is what Status reads.
3. **Reads are free; poll them.** `levelOf`, `weightOf`, `costToReach`, `snapshot`; after tranche 2, `odds`, `outcomeOf` and, per bear, `opened`, from which the client library counts a wallet's shots left in one Multicall3 call (a scan of all 4,444 bears on-chain would cost about 23M gas per read).
4. **There is a reset event.** `TransferNonceAdvanced` fires on every non-mint transfer, in the
   same transaction as `Transfer`. Index it as the reset.

## Decisions that should not be relitigated

- **Mainnet's collection is moving to our `MintABear` `0x655e…cB28`.** MINT kept its Studio
  collection `0x96ba…4dD1` on 24 November, then asked on 25 November for an OpenSea drop on ours,
  and its admin accepted ownership (the 25 November entry). Nothing is minted on either. The
  transfer counter, the validator set at deploy, no burn and the supply cap in code below hold on
  `0x655e…`; the Studio collection has none of them. Settled once MINT confirms the drop page is on
  `0x655e…` and the Studio collection's stage is removed.
- **The transfer counter, not a callback.** A callback fails open or bricks transfers; the
  counter can do neither. The client accepted it on 2026-09-15.
- **`solc 0.8.17`.** Forced by SeaDrop's exact pragma. See `CLAUDE.md`.
- **Transfer validator set at deploy; the fallback is one owner call.** MINT wants royalties
  enforced always. Limit Break V3 is on 4663 and OpenSea's SignedZone is an authorizer on its
  default list; OpenSea's off-chain handling on this chain is proven on testnet and with one
  team-bear sale on mainnet before the drop page is published. Never security level 5 or above.
  COL-7, OPS-6.
- **No burn.** MINT's decision; `BurnDisabled` stays. Supply is 4,444 forever.
- **Supply capped in code.** `MAX_BEARS` on the mint path refuses the mint whatever the
  Studio-writable `maxSupply` says, so raising it cannot increase the supply delivered (COL-2).
- **`Activation` burns $MNTD itself.** $MNTD is native to Robinhood Chain (CQ-2), so the token is
  a constructor argument and there is no crediter to point elsewhere: no key can record a level
  without a burn. Calea's decision of 24 September (spec v2.2); a different token address means a
  new `Activation`.
- **A burn is recorded only for the bear's current owner.** `burn` reads `ownerOf` and the
  counter in the same call, so an approved operator cannot spend an owner's $MNTD, and a burn
  never lands on a bear that has changed hands.
- **Cycles set by the owner, one shot per bear per cycle.** MINT's decision of 28 September:
  the owner schedules each cycle's window and prizes, and every bear gets a shot again in the
  next cycle. Exclusions are fixed for good before the first cycle.
- **Instant reveal, one word per open.** MINT's decision of 21 September, confirmed on the
  28th. Robinhood Chain makes
  no randomness, so the only arrangement in which an instant outcome is unpredictable to
  everyone — MINT included — is a fresh Chainlink word per open. A pre-committed seed was
  offered and refused for that reason. The cost is one VRF request per open.
- **Resolution strictly in `openIndex` order.** It is what stops the worker choosing which open
  meets which state of the pool. Without it the worker could reorder relays and shift individual
  odds. Do not relax it for latency.
- **A fixed pool drawn without replacement, per cycle.** `(word mod idsLeft) < prizesLeft`. It
  gives every holder the same odds going in. A cycle that ends with bears unopened awards fewer
  prizes, and the rest roll forward (MINT's option (a), 28 September).
- **Winners claim from a prize vault** (MINT, 15 October, CQ-22, option B). One `PrizeVault` per
  prize chain at one address; the full prize list registered on every vault against
  `manifestHash`, funded before registration; the worker's key signs tickets; only the winner
  claims, paying gas there; the window closes one hour after the cycle's end and unclaimed prizes
  carry over. `PrizeDraw` still records each claim with `recordPayout`.
- **Fuzz and invariant harnesses are the internal auditor's.** The developer writes
  deterministic unit tests; the SoW's "fuzzing report" is the auditor's output.
- **Final-state prose in specs and docs.** No "was / now".

## Accepted risks

- **The collection's owner can add a minter.** `updateAllowedSeaDrop` is SeaDrop's owner-only
  setting, so the owner — Calea until `acceptOwnership`, then MINT's admin — could allow its own
  address and mint bears outside Studio's stages, without fee or allowlist, up to `MAX_BEARS`.
  Canonical SeaDrop as the only allowed minter (COL-1) is a deployment and ownership property,
  not a constant. MINT's admin is one EOA, `0x1530…6141` (CQ-12, confirmed 12 October), not a Safe, so the mitigation
  is that key alone and the runbook's handover, which resets the list to canonical SeaDrop
  straight after acceptance.
- **One EOA owns every contract** (MINT, 12 October 2026, CQ-12). A compromise of `0x1530…6141` controls the
  collection's settings, the pause of `Activation`, and
  the mystery box's cycles. It cannot move a holder's bear, record a level
  without a burn, or change an outcome.
- **The whitelist is MINT's word** (WL-8). The register, its counter and its rules are in MINT's
  backend, and nothing public shows how the list was made. The one check is that Studio's root is
  exactly MINT's final CSV (WL-4). MINT's decision, 28 September.
- **Slither "locked ether"** on `Activation`, `MysteryBox` and `PrizeDraw` : Solady marks ownership
  functions `payable`, and anyone can call `requestOwnershipHandover` and
  `cancelOwnershipHandover`, so anyone could lock their own ETH by attaching value; neither
  contract withdraws it. The loss is only ever the sender's own. Accepted, and said in each
  contract's NatSpec.
- **Slither "reentrancy-no-eth"** on `PrizeDraw`: `openingOfRequest` is written after the
  coordinator's `requestRandomWords`, since the request id is its return value. The coordinator is
  Chainlink's, fixed at construction, answers in a later transaction, and a callback made during
  the request would find no opening and be ignored. Accepted, and said in the NatSpec.
- **`Activation` calls $MNTD, which is outside this codebase.** The record is written before
  `burnFrom`, and `burn` is `nonReentrant`: a token that calls back cannot burn again, and any
  revert undoes the record. The reference token is OpenZeppelin 5.5 `ERC20Burnable`, which reverts
  on failure (CQ-2); Fork-3 confirms the deployed one.
- **Reading owners over an untransferred mint batch is expensive.** ERC721A records one owner
  per mint batch, and `ownerOf` walks back to the batch's start, so `snapshot` (which reads the
  owner of every id) costs roughly the square of an untransferred batch's length. Measured on the
  unit fixture: `snapshot(1..4444)` 56.2M gas when wallets mint two each; with all 4,444 in one
  batch, 50 ids at its end cost 55.9M and the full range runs out of gas. `weightOf` does not walk
  (2,451 gas). A holder cannot lengthen a batch; the mint pattern decides it. Accepted; the
  mitigations are the split script's (DEL-6: owners from indexed `Transfer` events at the closing
  block and weights from `weightOf`, or `snapshot` paged by a gas budget) and team and treasury
  mints of at most about 200 bears per transaction (ACT-10).
- **Every holder pre-approves OpenSea's conduit.** SeaDrop's base (`ERC721AConduitPreapproved`)
  answers `isApprovedForAll(anyHolder, 0x1E0049783F008A0085193E00003D00cd54003c71)` with true, and
  no holder can revoke it. The conduit is not deployed on 4663 (verified read-only, 2026-09-24),
  and only OpenSea's conduit creator can deploy it at that address; if it ever exists, its owner
  could move any bear — each move still advancing the counter. Accepted as trust in OpenSea, like
  Studio itself; Fork-2 and the rehearsal check that the address still has no code, or who owns it
  and what the validator's list allows it.
- **A sale arranged outside a marketplace pays no creator earnings.** At level 0 the holder's own
  transfers pass, so a direct or escrow-mediated sale settles without royalties (COL-7). Inherent
  to every level that lets holders move their bears; the level is settled.
- **The worker's key signs claim tickets** (the person's choice, 15 October). Whoever holds it can
  sign tickets naming their own address and claim the current cycle's unclaimed registered prizes,
  on every chain, until the window closes; nothing outside the registered list, nothing twice.
  Such a claim matches no `OutcomeRecorded`, so it is visible. Mitigation: the key is a secret in
  MINT's Railway project; on a suspected leak, pause the vaults, `setSigner` and `setWorker`.
- **The owner's `setSigner` is immediate** (the person's choice, 16 October, MNT-166's
  self-review; CQ-11). The rule that the owner withdraws only what is not reserved binds
  `withdraw`, not the owner. A compromised admin key can name its own key as every vault's
  signer, sign tickets naming itself and claim the reserved prizes of every cycle whose window is
  open. A delay on `setSigner`, or a signer fixed per cycle, would close this, at the cost of the
  instant rotation that answers a leaked worker key. Accepted with the single admin EOA, which
  already controls every contract.
- **A token that reaches one ledger through two addresses** (DN404 or ERC-404 pairs, double-entry-point ERC-20s) gets past the vault's per-address kind lock (MNT-168's review, F2). Never listed as a prize: DESIGN says so, and the runbook (5.4) and the list builder (5.6) carry it.
- **A one-hour claim window.** A winner who is offline, or screened on Robinhood Chain, for an hour
  after the cycle's end loses the prize to carry-over; a winner needs gas on the prize's chain
  (MINT's stated requirement).
- **The worker relays each open and records each payout.** It cannot change an outcome, because
  Chainlink decides it, and it cannot reorder, because `PrizeDraw` refuses an `openIndex` out of
  turn. It can delay one, which is visible as a `BoxOpened` with no `OutcomeRecorded`. It relays an
  open once the 4663 sequencer has confirmed its block. Each relay names the bear (`tokenId`), and
  `PrizeDraw` refuses an id outside the collection, a bear already resolved in the cycle and a
  relay once the cycle has no ids left, so even an invented relay names a real bear once, cannot
  take the pool below zero, and shows as an `OutcomeRecorded` that matches no `BoxOpened`. Nothing
  on Arbitrum can prove an open happened. Accepted; the alternative is cross-chain messaging, and
  4663 has no endpoint. MINT runs it from a key MINT creates (CQ-23, 12 October); Calea builds it and keeps no role.
- **Calea holds the VRF subscription** (CQ-17, 12 October). A Calea wallet on Arbitrum One owns and
  funds it and invoices MINT, after the handover too. The holder can stop the draw's numbers (not
  funding, removing the consumer, cancelling) but cannot choose an outcome; it can hand the
  subscription to MINT with the coordinator's two-step transfer, keeping its id.
- **One VRF request per open is a real cost.** At up to one request per playable bear per cycle,
  the subscription is funded for a cycle's worth and watched with a balance alarm. On Arbitrum a
  request costs the network fee plus Chainlink's premium. Accepted as the price of an instant
  outcome nobody can foresee.
- **A holder whose address cannot receive on a prize chain** (a contract wallet on 4663) is MINT's
  to settle by hand; there is no on-chain nomination. The UI warns before the open.

## Verified on-chain facts

Measured against chain 4663 on 2026-09-10 and 2026-09-15; Chainlink and ApeChain facts on
2026-09-18; Arbitrum, MINT's addresses and the reference $MNTD on 2026-09-28. Do not re-research
these.

| | Address / value |
|---|---|
| Robinhood Chain mainnet | chain id **4663**, RPC `https://rpc.mainnet.chain.robinhood.com` |
| Testnet | chain id **46630**, RPC `https://rpc.testnet.chain.robinhood.com` |
| Canonical SeaDrop | `0x00005EA00Ac477B1030CE78506496e8C2dE24bf5` |
| Seaport 1.6 | `0x0000000000000068F116a894984e2DB1123eB395` — deployed |
| OpenSea Conduit | `0x1E0049783F008A0085193E00003D00cd54003c71` — **not deployed**; orders use conduitKey 0 |
| ConduitController | `0x00000000F9490004C11Cef243f5400493c00Ad63` — deployed |
| OpenSea SignedZone | `0x000056F7000000EcE9003ca63978907a00FFD100` — deployed; authorizer on validator list 0 |
| Limit Break validator V3 | `0x721C002B0059009a671D00aD1700c9748146cd1B` — deployed; V1/V2 absent |
| ERC-6551 registry | `0x000000006551c19487814612e58FE06813775758` — byte-identical to Ethereum |
| CREATE2 deployer | `0x4e59b44847b379578588920cA78FbF26c0B4956C` — present |
| LayerZero EndpointV2 | absent at its canonical address |
| Chainlink VRF v2.5 | Ethereum `0xD7f86b4b8Cae7D942340FF628F82735b7a20893a` (code present); Base `0xd5D517aBE5cF79B7e95eC98dB0f0277788aFF634` (not used); **none on 4663, none on ApeChain** (Chainlink supported-networks page; 4663 rechecked 30 November) |
| Blockhash VRF (Chainlink v2.5 fork) | Same addresses on 4663 and 46630: coordinator `0x000094b5303272ea593137ca65b4B15200bFb10C` (`BlockhashVRFCoordinator 1.0.0`, 21 KB, no proxy, not on Sourcify), direct-funding wrapper `0x000080f2c8C4D801110C1e3372233Ca1c102b10c`, blockhash store `0x00002393E695B5dC5b6aa34F75fB713005C0B10C`. Key hash 4663 `0x6df443054896ff7d88f233fa88e6914c33e4c058e4bce37eeb8634885b4f4a85`, 46630 `0x465935d015973a8fd1c8e626980e7b1db70d4773afcf5b11d3de4ff20ee87803` (registered, max gas price 50 gwei). Owner on 4663 the EOA `0x0000Dc93110dd95d54e6925B8d2Fcd45D7b0b10c`, on 46630 `0xFF4dbD33333dAEED1Bf6D83251C675Fdc67e86CE`. On 4663 one subscription (the owner's, for the wrapper) and one request ever; three subscriptions on 46630. Minimum confirmations 0, maximum 200; callback gas up to 2,500,000; paid in ETH, gas plus 60%. Read 30 November |
| ApeChain | chain id **33139**, RPC `https://rpc.apechain.com/http`; Curtis testnet 33111 |
| Chainlink VRF v2.5, Arbitrum | Arbitrum One (42161) `0x3C0Ca683b403E37668AE3DC4FB62F4B29B6f7a3e`, LINK `0xf97f4df75117a78c1A5a0DBb814Af92458539FB4`; Arbitrum Sepolia (421614) `0x5CE8D5A2BC84beb22a398CCA51996F7930313D61`; both answer `getActiveSubscriptionIds` with 256-bit ids and `MAX_NUM_WORDS` 500 |
| MINT's admin | `0x153052B43c8fD4ec01f14D1Edd8660778daa6141` — EOA; transactions on 4663 and Ethereum |
| Royalty receiver | `0xf7E70F5ef311232dBd1b0E4dFB1e3e8FBE7b0e63` — EOA, unused |
| Prize wallet | `0xf6c02F0fDAC5c03EE9f1cc60A5D9875Efc4c83e3` — EOA; active on 4663 and Ethereum, nothing on Arbitrum or ApeChain |
| OpenSea contracts on 46630 | SeaDrop, Seaport 1.6, ConduitController and validator V3 deployed; OpenSea's SignedZone not deployed; OpenSea itself does not support the chain (read 2026-10-14) |
| Testnet $MNTD (46630) | `0x63573eD184850Df903C908314Bc6aA3fD6d0128B` — the one MINT funded the rehearsal wallet from (1,000,000), named in `46630.json`; `0x15CFC2be2Dc468E3f173c560C493A71C3fE4211C` is a second deployment of the same runtime (only the EIP-712 immutables differ). Both the reference token's code, 18 decimals (read 2026-10-14 and 15) |
| Rehearsal deployments (2026-10-15) | 46630: `MintABear` `0x8108AE7e4EB89CcCE253B8aD93d7c46250790A05`, `Activation` `0x389578ECe1E63DBEe48c9b22504D1Af29E2aef2f`, `MysteryBox` `0xA15a5B96849435B0030F1F6D6E3f886c8C0d55a7`; Arbitrum Sepolia: `PrizeDraw` `0x8108AE7e4EB89CcCE253B8aD93d7c46250790A05` (same address as the collection: deployer nonce 0 on both). All owned by the rehearsal wallet `0x7672D1F3C832796D378827019a9f9Bf4D80404Aa`; VRF subscription `19717353…670789` (in `421614.json`). Sourcify `exact_match` |
| Mainnet $MNTD (4663) | `0x62Ed300A5916aeD339a65E04754392763982a967` — MINT's (CQ-2): "MNTD", 18 decimals, 1,000,000,000 supply, no owner, no proxy, `burnFrom`; Sourcify `exact_match` (`src/token/MNTD.sol:MNTD`, solc 0.8.28, OZ 5.6.1); deployed by `0x928C591b9d1D79C35b85adb93Dd9634fe761F6c5`, block 92,969,522; runtime equal to the testnet $MNTD's but for the EIP-712 immutables (read 2026-10-20) |
| Mainnet deployments (2026-10-20) | 4663, deployer `0x7672…04Aa`: `MintABear` `0x655e88103f77a48E0b7875511318d3c5f79FcB28`, block 93,422,005, creation tx `0x1eaf5964e848ad78def7194c015c41cd44ad9414a4513a1fae4e12b3a995d44b`; `Activation` `0xAbd272C95F20B59659E3E21Ed75A58652e93159b`, block 93,423,642, tx `0xc62fcd3e6c74f919cf18823186f845af636f1c9affdbeac26f5baaa88eed059a`. Both Sourcify `exact_match`. Both owned by MINT's admin: `Activation` from construction, `MintABear` since its `acceptOwnership()` on 2026-11-25 (block 123,004,350) |
| Reference $MNTD | Base Sepolia `0xa21273093af1b3b880b73afd54514bb3d6269968`: OpenZeppelin 5.5 `ERC20 + ERC20Burnable + ERC20Permit`, 18 decimals, 1,000,000,000 minted once, no owner, no proxy; solc 0.8.28, `cancun` |

- **Contract size limit is ~96 KB**, four times Ethereum's.
- **`block.number` returns the L1 Ethereum height.** Key logic on `block.timestamp`. Block time ~100 ms.
- **The block header's `gasLimit` reads 2^50** — Arbitrum-style; the per-transaction gas limit is what binds, so long loops (the draw) are chunked.
- **No usable randomness on 4663.** `block.prevrandao` is constant; no Chainlink. Randomness lives on Arbitrum One.
- **`block.blobbasefee` reverts.** The one unsupported opcode.
- **Sequencer-level compliance screening is active.** No part of the system may break when one holder cannot transact.
- **Mainnet Blockscout's API sits behind a bot challenge.** Verify through Sourcify (4663 and 46630).
- **OpenSea supports the chain** and Studio drops run there. Creator earnings are enforced only for validated collections; otherwise the buyer chooses.

## Unknowns to settle by rehearsal

1. Live again since 25 November, when MINT's admin took our `MintABear` for an OpenSea drop: does OpenSea Studio attach to and manage a contract we deployed ourselves, validator set? Iñigo's drop page on `0x655e…` answers it. (OpenSea does not support 46630)
2. Live again for the same reason: does OpenSea emit SignedZone-restricted orders for a Limit-Break-validated collection on 4663? (mainnet: one team bear listed and sold before the drop page is published)
3. The whitelist on mainnet (19 October, before any stage opens): `compare` passes over a test CSV against the root Studio set, which shows Studio builds its tree like `script/lib/AllowListTree.sol`, each wallet's limit included (MNT-164). The 46630 half passed on 15 October: the owner set the root with `RehearsalAllowList.set`, `compare` matched, a two-spot wallet minted two and a one-spot wallet was refused its second.
4. A burn through `Activation` against the real token on mainnet between 20 and 28 October (the 46630 half passed on 15 October: a burn to level 1 against the test $MNTD, and the reset on transfer). The pause has no exemption, so that rehearsal runs in a window the owner opens and closes again; holders' access opens on 29 October (ACT-15, §8).
5. Settled on 15 October: two mystery-box cycles on 46630 and Arbitrum Sepolia, scheduling on both chains, relays in order (one out of turn refused), real Chainlink words, wins and losses, payouts recorded with `recordPayout`, the same bears opened again in the second cycle. Gas: `open` 62,112; `resolve` 155,322 for a cycle's first relay, then about 136k; `recordPayout` 75,492; a VRF request about 0.0000081 ETH at Arbitrum Sepolia's prices.
6. Moot while MINT's admin is an EOA: does Safe's web interface support chain 4663?

## Open questions with the client

Twenty-four are in `docs/OPEN-QUESTIONS.md`, each with the section it affects, when it is
needed, the answer where one exists, and the default otherwise:
- **resolved or closed (24):** all of them; CQ-2 on 20 October with the mainnet $MNTD.

§10 has no open item. Tranche 1's code is written. The whitelist root check over a CSV is
needed by 27 October; the rehearsal is ready to run; tranche 2 waits on the excluded
ids.

Open with MINT since the call (24 November), not in the register yet: the mainnet worker key's
address; the royalty router (commercial, until MINT renews its contract); the first cycle's date
and prize chains; `Activation`'s switch-on; the admin's gas on Arbitrum One. `Activation` for the
Studio collection is not needed if the drop moves to our `MintABear` (25 November); MINT to confirm.

## Related documents

- `openspec/specs/`, `openspec/decisions.md`, `openspec/changes/tranche-2/` — the specification and the tranche's pick order.
- `docs/SPECIFICATION.md`, `docs/OPEN-QUESTIONS.md` (generated views), `docs/client/`, `docs/tools/build_client_doc.py`, `docs/tools/board.sh`.
- `packages/contracts/test/<Suite>.tree.md` in NFT — one branching tree per test suite, leaves citing requirement IDs, with
  the auditor's INV-N and Fork-N obligations numbered once across all trees.
- `packages/contracts/docs/RUNBOOK.md` in NFT — operating steps: the ownership handover (COL-10), the whitelist into Studio (WL-4), transfer enforcement (OPS-6), royalties (COL-6) and `Activation` — the read-back, the control check, the pause around rehearsals and switch-on, and the mint batch size (OPS-2, ACT-15).
- `packages/contracts/test/SeaDropIntegration.t.sol` in NFT and its tree — the boundary with OpenSea Studio.
- `docs/MintABear-Questionnaire-v2.0.docx` — the client questionnaire the original build answered.
- `~/.claude/plans/i-am-starting-a-tidy-sloth.md` — the original decision log, item by item.
- `~/.claude/plans/mutable-sparking-candy.md` — the re-specification session: fact base,
  design tree, the SoW digest.
- `~/.claude/plans/in-previous-session-we-ticklish-thacker.md` — the answer intake: MINT's
  answers mapped to questions, the v2.0 design (whitelist registry, mystery box hub, prize
  vaults), and the assumptions made.
