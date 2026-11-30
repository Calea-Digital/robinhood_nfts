# Brief: the call with MINT on the mystery box handover (30 November 2026)

Private. MINT gets `2026-11-30-mint-mystery-box-go-live.md` (no private references in it).

**MINT's message:** the NFT sold out "yesterday", the art reveal is "today", and they want the box live
"next week". The drop was on 26 November, so the message is from Friday 27 November, and **"next
week" means this week (30 Nov to 4 Dec)**.

## What was read on-chain this morning

- **The sold-out collection is ours:** `MintABear` `0x655e…cB28`, 4,444/4,444, owner MINT's admin.
  The Studio clone `0x96ba…` has 0 minted. The reveal is fully on-chain:
  `baseURI` `web3://0xecd6…9b24:4663/tokenJSON/`, which returns JSON with an SVG image.
- `Activation` `0xAbd2…159b` is still **paused**.
- **Nothing for the box exists on mainnet.** No box, draw or vault. There is no worker key (MINT has
  owed us its address since 3 November), `42161.json`'s subscription is 0, and `vault.json`'s signer
  is zero.
- **MINT's testnet set has never run a cycle.** The box is still on cycle 1 (ended 22 Nov, 0
  openings), the draw is at `nextToResolve` 1, the worker `0x35C1…` has nonce 0, and testnet vault
  `released(1)` is false. **What we told them on 24 November has not been acted on.**
- **MINT's site still pins the Studio clone.** On mainnet `deployments.ts` names `0x96ba…`, and
  `server/config.ts` refuses any other collection on 4663. `0x655e` appears nowhere in MINT's code
  (newest branch `mnt-1186-holder-hub-review-fixes`). Holders' `/nft` cannot show their bears until
  MINT changes this.
- **`/nft/admin` still has no "Release cycle" step** (`CycleWizard.tsx` has no `release`).
- **Gas:**
  - our deployer `0x7672…04Aa`: 0.0099 ETH on 4663, 0.099 ETH on Arbitrum One. Enough to deploy all three.
  - admin: 0.0017 ETH on 4663, **0 on Arbitrum One**.
  - prize wallet: 0.034 ETH on 4663, 0 on Arbitrum One.
- MINT's `release/1.5` changed the worker and the client a little (finality wait, review fixes). Our
  gates have not run on their branches. The contracts are unchanged since `c94c036`.
- **Results took ~20 min under MINT's `release/1.5` worker, tickets ~40.** It read every chain at
  its `finalized` head: ~19 min behind on 4663, ~20 on Arbitrum One, ~15 on the testnets (measured
  30 Nov). MINT's testers reported the 20 minutes the same day.
  - **Fixed in mintdotio/NFT#57 into `release/1.5`** (branch `mnt/RAF-29-posted`, `b0b89fa`; `reports/2026-11-30-message-to-mint-box-speed.md`).
    The worker reads Robinhood Chain and Arbitrum One at the newest block posted to Ethereum
    (NodeInterface `findBatchContainingBlock`): 32–82 s and 66–193 s behind. A result shows in
    ~1–1.5 min, and a claimable ticket 2–5 min after opening. RAF-29 and RAF-18 were modified to say so.
  - Relaying at `latest` (MINT's Claude's suggestion) was rejected. A dropped or reordered opening
    can stop the draw for good: a re-opened bear meets `AlreadyResolved`, and only `resolve`
    advances the draw.
  - Close openings ~15 min before `end` (pause the box): tickets take minutes, claims run to
    `end` + 1 h.
- **`STALL_ALARM_SECONDS`:** 300 on mainnet and 900 on staging, set explicitly. The default is 300 on
  `release/1.5`; MINT's unmerged `mnt-1186` branch raises it to 1800.
- **VRF cost** (Arbitrum One coordinator, read today: native premium 60%, no flat fee, gas 0.02 gwei):
  about 0.00001 ETH a request, about 0.045 ETH for a cycle where every bear opens. It can be up to 100
  times more at the 2 gwei cap of the key hash. Recommend 0.1 ETH to start and a floor of 0.02 ETH.
- **MINT's `/nft` copy** says "every prize is won before the last box", which is true only if all
  4,444 bears open.

## Testnet mystery-box contracts (checked 30 November)

Every address below was checked for code, and its owner read. To make sure nothing is missing,
MINT's admin's contract creations were listed on the explorers, and every transaction both deployers
sent on Arbitrum Sepolia was scanned. There is no other box or draw.

**Ours.** Owner: the rehearsal wallet `0x7672D1F3C832796D378827019a9f9Bf4D80404Aa`. Retired, not
handed over.

| Contract | Chain | Address | Notes |
|---|---|---|---|
| `MysteryBox` | Robinhood testnet (46630) | `0xA15a5B96849435B0030F1F6D6E3f886c8C0d55a7` | bound to our test `MintABear` `0x8108AE7e4EB89CcCE253B8aD93d7c46250790A05` |
| `PrizeDraw` | Arbitrum Sepolia (421614) | `0x8108AE7e4EB89CcCE253B8aD93d7c46250790A05` | from the 15 Oct rehearsal; playable count 4,444; its worker is still our deleted throwaway key `0x18D2…1Eff` |
| `PrizeDraw` (test) | Arbitrum Sepolia (421614) | `0x1E0F58140e30FFEf81A050f0079309c124290823` | from the worker test on 19 Oct; playable count 4, so that wins occur; its worker is the rehearsal wallet; still a consumer of the rehearsal VRF subscription |
| `PrizeVault` | Robinhood testnet (46630) only | `0xAE51fA4E8f5089fE0D3017589fDa851475bF383d` | not deployed on Sepolia, Curtis or Base Sepolia |

**MINT's.** Owner: MINT's testnet admin `0x2689f84287c601828470b94278E54fe75145F5e7`. Deployed on
20 November.

| Contract | Chain | Address | Notes |
|---|---|---|---|
| `MysteryBox` | Robinhood testnet (46630) | `0x7A3010B23Cf7528064EA4FB7F7C7422f8DF7AbBA` | bound to TestABear `0xeda2Bc13211d361048e24bf34f86ba8FaCa2AD73`; still on cycle 1, with 0 openings |
| `PrizeDraw` | Arbitrum Sepolia (421614) | `0xbA0A8A1AAC1516d6d6234151D54dabf74498420D` | playable count 4,444; its worker `0x35C1fbcf3d8a71e55AB63472e9EE6bC91d6DDD05` has never sent a transaction |
| `PrizeVault` | Robinhood testnet (46630) | `0x5514c86E08Dd67a7d325E73986cb9f0AB6d1e155` | same address on every chain; signer is their worker `0x35C1…DD05` |
| `PrizeVault` | Sepolia (11155111) | `0x5514c86E08Dd67a7d325E73986cb9f0AB6d1e155` | |
| `PrizeVault` | Curtis (33111) | `0x5514c86E08Dd67a7d325E73986cb9f0AB6d1e155` | not deployed on Base Sepolia, although `vault-testnet.json` lists it |

The testnet rehearsal (agenda item 5) uses MINT's set only. If MINT's site still lists ours
(`deployments.ts`' testnet defaults name our box and draw), every `BEARS_*` variable on staging must be
set to MINT's.

## Decide before the call (yours)

1. **Who runs the three deploys.** Deploying is not new development: the scripts exist, guard every
   value and read it back. MINT's `LAUNCH-CHECKLIST.md` §2 already says "Contracts Calea deploys (ask
   Calea)".
   - **Recommended: Calea deploys,** about one hour, with our funded deployer. The deployer keeps no
     role. It is the quickest way to "this week" and the least risky.
   - The alternative: MINT's developer runs the same commands from the RUNBOOK, as they did with
     `bears:testnet`.
   - Either way, say it clearly. If Calea deploys, is it in scope, or billed?
2. **The VRF subscription owner (CQ-17 said Calea holds it, funds it and invoices MINT).** With no
   renewed contract, holding it is an open-ended obligation, and a lever over MINT's draw that MINT
   may not want us to have.
   - **Recommended: MINT's admin creates and owns it,** as MINT did on its testnet.
   - This reverses CQ-17, so record it afterwards.
3. **What help Calea gives after the handover:** none, or a fixed number of hours, or support during
   cycle 1. Decide before they ask on the call.

## Agenda (about 45 minutes)

1. **Congratulate them; confirm the facts** (2 min). The sold-out collection is `0x655e`, so the box,
   draw and vault are built against it, and `Activation` v1 works as specified. **Activation v2 is
   dropped for good.**
2. **The timeline** (5 min). Is the target cycle 1 open by Friday 4 December, or the week after? Propose:
   - Mon–Tue: worker key, subscription and gas; the testnet cycle starts.
   - Wed: mainnet deploy, connect, site and worker live.
   - Thu: fund, schedule and register.
   - Cycle 1 opens Fri 4 Dec at the earliest, or **Mon 7 Dec, which is more realistic** given the testnet run.
3. **Get their answers on the five decisions** in §2 of MINT's document (10 min):
   - the first cycle's dates;
   - the prize list;
   - **prize chains: recommend Robinhood Chain only** (it also makes the smart-account question
     moot for cycle 1);
   - who deploys;
   - who owns the subscription;
   - release by button or by hand.
4. **Blockers, each with a name and a date** (10 min):
   - **the worker key's address**: Iñigo, today or tomorrow; it is the hard blocker for the vault;
   - the VRF subscription id;
   - Arbitrum ETH: about 0.11 for the admin (0.1 to fund the subscription) and 0.02 for the worker;
   - `deployments.ts` and the Railway worker service: Lorenzo.
5. **The testnet rehearsal** (5 min). One full cycle on their testnet set before mainnet:
   `release(1)` first, start the staging worker, real VRF answers, one win claimed. Insist on it:
   nothing of the box has ever run on their side.
6. **The rules they must own** (10 min). Go through §9 and §10 aloud. Spend the time on:
   - **The subscription must never run dry.** Chainlink drops an unpaid request after 24 h; our
     draw never re-requests and applies in order, so one dropped request stops the draw for good.
     Fund it with 0.1 ETH and keep it above 0.02 ETH.
   - **Results take about a minute, and tickets 2–5 minutes, once our worker PR is deployed.**
     Without it, ~20 and ~40. Close openings about 15 minutes before `end` by pausing the box, and
     finish registering at least 15 minutes before `start`. Their copy must not promise an instant
     result.
   - **The odds are low if few bears open.** The pool is drawn as if all 4,444 open: 20 prizes and
     1,000 openings give about 4–5 wins. Their marketing must not promise more, and the page's
     "every prize is won before the last box" must go.
   - **The claim window is one hour after `end`.**
   - **The list's order is the order prizes are won**: the first winner gets prize 1.
   - **No back-to-back cycles.** The box refuses to schedule the next cycle until the current one has
     ended, so they schedule it right after `end`.
   - **`STALL_ALARM_SECONDS`** set explicitly: 300 on mainnet, 900 on staging.
7. **Calea's role from here** (3 min): what you decided in point 3 above. After deployment, Calea
   holds no role on-chain.

## Corrections to MINT's own `LAUNCH-CHECKLIST.md` (say on the call; it is their file)

- §0 says the drop "opens 25 Nov" and the collection is the Studio one: both are outdated.
- §2 lists `Activation` as "Calea deploys". It has been live since 20 Oct, owned by the admin and
  paused; only the switch-on is left.
- §2 says "Calea creates the Chainlink VRF subscription". That depends on decision 2.
- §2 lists `BearDrop` as Calea's. It is out of scope: they run it off-chain (24 Nov).
- §3 treats `0x18D2…1Eff` as compromised Railway key. It was Calea's own throwaway testnet key,
  never on Railway; MINT closed the item on 24 Nov. Harmless, but don't let it confuse the new key.

## Not the box, but ask in one line each

- `Activation`'s switch-on date: it is paused, so the holder hub's level-up cannot work.
- `royaltyInfo` on `0x655e`: on 25 Nov it read `(0x0, 0)`, and OpenSea's 6.9% was its own setting.
- The royalty router: still waiting on the contract renewal.

## After the call

- Record in HANDOVER: the answers, CQ-17 if MINT takes the subscription, who deploys, and the dates.
- If Calea deploys: fill `vault.json`'s signer and `42161.json`'s subscription on a `mnt/OPS-2-…`
  branch off `feat/contracts`; run the deploys; run `verify.sh --check` on 4663 and 42161; read back;
  send the addresses and blocks.
- Fold the open items into `openspec/decisions.md` through `/opsx:propose`, then `/mnt:board`
  (HANDOVER's 25 November step 5 is still pending).
