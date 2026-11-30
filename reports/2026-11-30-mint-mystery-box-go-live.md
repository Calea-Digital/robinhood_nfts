# MintABear mystery box: going live on mainnet

**For MINT (Iñigo, Lorenzo).** From Calea, 30 November 2026.

No new contract or worker code is needed. Everything below uses the contracts, deploy scripts, box
worker and `/nft/admin` page already in `mintdotio/NFT`. The only code change is the site's mainnet
addresses (section 6), plus a Release button if MINT wants one (section 2). The detailed references
are in that repository:

- `packages/contracts/docs/RUNBOOK.md`: the sections "Mystery box" and "Prize vault" (every command);
- `apps/box-worker/README.md`: the worker's setup, variables and alarms;
- `docs/post-mint/LAUNCH-CHECKLIST.md` §3 to §5, and `docs/post-mint/STAGING-TESTNET.md` (MINT's own).

## 1. Where things stand (read on-chain, 30 November)

| | State |
|---|---|
| Collection `MintABear` `0x655e88103f77a48E0b7875511318d3c5f79FcB28` (Robinhood Chain) | sold out, 4,444 of 4,444. Owned by MINT's admin `0x1530…6141`. Deploy block 93,422,005 |
| `Activation` `0xAbd272C95F20B59659E3E21Ed75A58652e93159b` | deployed, owned by the admin, **paused** (switch-on is MINT's) |
| `MysteryBox` (Robinhood Chain), `PrizeDraw` (Arbitrum One), `PrizeVault` (each prize chain) | **not deployed yet** |
| Box worker key | **not created yet**: the vault cannot be deployed without its address |
| VRF subscription on Arbitrum One | **not created yet** (`42161.json` reads 0) |
| Admin `0x1530…6141` on Arbitrum One | 0 ETH |
| MINT's testnet set (46630, Arbitrum Sepolia) | **has never run a cycle**: still cycle 1 (20 Nov 18:18 to 22 Nov 18:18 UTC, 10 prizes, 0 openings); the worker `0x35C1…DD05` has sent no transaction; cycle 1's prizes are still reserved on the three testnet vaults |
| The site (`apps/webapp/src/features/bears/deployments.ts`) | mainnet still names the Studio collection `0x96ba…4dD1`, which has no bears. It must name `0x655e…cB28` |

## 2. Decide on the call

1. **The first cycle:** start and end (at most 90 days; a short first cycle is easier to watch), and
   the prize list (at most 32 prizes, in the order they are won: section 8).
2. **Prize chains for the first cycle.** Recommended: **Robinhood Chain only.** One vault, no gas
   needed on Ethereum or ApeChain, and every winner already has gas on Robinhood Chain because they
   paid to open. A winner using a smart-account wallet can also always claim there; on another chain
   their account may not exist. Ethereum and ApeChain vaults can be added later at the same address.
3. **Who runs the three deploys** (Calea or MINT's developer). Either way the deployer keeps no role:
   every contract is built owned by the admin.
4. **Who owns the Chainlink VRF subscription.** Recommended: **MINT's admin**, as on MINT's testnet.
   Whoever owns it can stop the draw's random numbers (but cannot choose an outcome).
5. **Releasing a finished cycle** (section 8): a button on `/nft/admin` (the contracts client has
   `planRelease`), or by hand with `cast` or the block explorer.

## 3. Prerequisites (MINT)

**a. The worker key** (once, before the deploys):
- On a clean machine: `cast wallet new`. Store the private key **only** as the sealed Railway
  variable `WORKER_PRIVATE_KEY` on the worker service, and in MINT's password manager. Write down who
  created it and who can reach the backup.
- It is **never** the admin key, the prize wallet, or a testnet key.
- Send the **address only**, through a second channel; read back its first and last four characters
  on a call.
- Fund it with **0.02 ETH on Arbitrum One**. It signs winners' tickets for free; it pays gas only on
  Arbitrum (about 0.000003 ETH a relay).

**b. The VRF subscription on Arbitrum One** (if MINT owns it):
- From the admin wallet at vrf.chain.link, network **Arbitrum One**: create a subscription, fund it
  in **ETH** (native payment) with **0.1 ETH** to start. Send the subscription id (a long number).
- A request costs about 0.00001 ETH at today's prices (Arbitrum gas at 0.02 gwei, plus Chainlink's
  60% premium), so a cycle in which every bear opens costs about 0.045 ETH. A gas spike raises that,
  up to 100 times at the draw's 2 gwei cap.
- Keep the balance **above 0.02 ETH**, and well above the "Max Cost" the subscription page shows.
  Top it up after every cycle (section 9 says why).

**c. Gas for the admin on Arbitrum One: about 0.11 ETH.** That is 0.1 ETH to fund the subscription,
plus about 0.005 ETH of gas: creating the subscription, adding the consumer, `setWorker`, and the
draw's half of each cycle.

**d. The prize wallet `0xf6c0…83e3`** holds the prizes and gas on each prize chain (0.034 ETH on
Robinhood Chain today).

## 4. Deploy (the deployer; about one hour)

In `packages/contracts`, after `forge build`:

1. `script/config/vault.json`: set `signer` to the worker address. `script/config/42161.json`: set
   `subscriptionId` (a decimal string). The draw script refuses to deploy until the subscription exists.
2. Deploy, each verified on Sourcify as it goes. `$RPC` is a Robinhood Chain mainnet RPC and
   `$ARB_RPC` an Arbitrum One RPC. Add the deployer's signing flag to each command
   (`--account <keystore>` or `--ledger`). Any funded wallet can deploy: the configs make the admin
   the owner.
   ```shell
   # Robinhood Chain: the box, bound to the collection
   forge script script/Deploy.s.sol --rpc-url $RPC --broadcast --verify --verifier sourcify \
     --sig "runMysteryBox(string,address)" script/config/4663.json 0x655e88103f77a48E0b7875511318d3c5f79FcB28
   # Arbitrum One: the draw
   forge script script/Deploy.s.sol --rpc-url $ARB_RPC --broadcast --verify --verifier sourcify \
     --sig "runPrizeDraw(string)" script/config/42161.json
   # each prize chain (Robinhood Chain first): the vault, through the CREATE2 deployer
   forge script script/Deploy.s.sol --rpc-url $RPC --broadcast --verify --verifier sourcify \
     --sig "runPrizeVault(string)" script/config/vault.json
   ```
   Each script reads every value back and stops on any difference.
3. Write the vault address the script printed into `vault.json`'s `expectedVault` and commit both
   configs, so a later chain's vault lands at the same address or is refused.
4. `script/verify.sh 4663 --check` and `script/verify.sh 42161 --check` must both pass.
5. Hand over: the three addresses and their deploy blocks.

## 5. Connect (MINT's admin)

1. On the subscription page: **add the draw as a consumer.**
2. On the draw (Arbitrum One): `setWorker(<worker address>)`. Until then nothing is relayed.
3. Read back:
   - `PLAYABLE()` reads 4,444 on the box and on the draw;
   - `BEARS()` on the box reads `0x655e…cB28`;
   - `owner()` reads the admin on all three;
   - the vault's `signer()` reads the worker address.

## 6. The site and the worker (MINT's developer, Lorenzo)

1. **`deployments.ts`, mainnet:**
   - `bears` `0x655e…cB28` with `deployBlock` 93,422,005;
   - `activation` `0xAbd2…159b`;
   - `mysteryBox` with `boxDeployBlock`;
   - `draw`: chain 42161, address and deploy block.

   The vault has no entry there; it is the `BEARS_VAULT_ADDRESS` variable. `server/config.ts` refuses
   any other collection address on Robinhood Chain until this file changes.
2. **Railway, webapp:**
   - variables `BEARS_VAULT_ADDRESS`, `BEARS_PRIZE_CHAINS` (Robinhood Chain only for the first
     cycle), `BEARS_WORKER_URL`, `BEARS_RPC_URL` and `BEARS_DRAW_RPC_URL`;
   - serve `/nft/admin` only where MINT protects internal tools.
3. **Railway, a new `box-worker` service** from `apps/box-worker/railway.json`, with **one replica**
   and these variables:
   - mainnet RPCs;
   - `BEARS_ADDRESS` `0x655e…cB28`;
   - the box, draw and vault addresses and their deploy blocks;
   - `PRIZE_RPC_URLS`: Robinhood Chain only, for the first cycle;
   - `WORKER_PRIVATE_KEY`, sealed;
   - **`ALARM_WEBHOOK_URL`**, to a channel someone watches;
   - **`STALL_ALARM_SECONDS=2700`**. The worker relays an opening only once it is final on Robinhood
     Chain, which takes about 17 minutes today. On `release/1.5` the default is 300 seconds, so
     without this setting `relay-stalled` fires on every opening.

   `GET /ready` must answer 200.

## 7. Rehearse one full cycle on the testnet first

MINT's testnet set has the same contracts. Run one cycle there before mainnet's first:

1. Send `release(1)` to the testnet vault `0x5514…e155` on 46630, Sepolia and Curtis (anyone may,
   since cycle 1 has ended). Until then cycle 1's prizes are still reserved, and registering them for
   cycle 2 fails with `Unfunded`.
2. Start `box-worker-staging`, with `STALL_ALARM_SECONDS=2700` (testnet finality takes about 20
   minutes), and check its `/ready`.
3. Through `/nft/admin`'s wizard: list, fund, schedule on both chains, register, compare. Finish at
   least an hour before the cycle's start.
4. Testers need bears: the testnet mint is sold out, so send them bears.
5. Open boxes and see real Chainlink answers arrive, about 20 to 25 minutes after each opening. To
   see a win and a claim, use one of these:
   - a draw deployed with a small playable count (`BEARS_TESTNET_DRAW_PLAYABLE=30`);
   - the local chain (`bears:local`).
6. Let the cycle end, wait one hour, send `release`, and check nothing is still reserved.

## 8. Each cycle on mainnet (MINT's admin and prize wallet)

**Before `start`, in this order.** Finish at least an hour before `start`: the worker sees new terms
only once they are final (about 17 minutes), and it does not sign tickets until then.
1. Build the prize list on `/nft/admin` (at most 32). **The list's order is the order prizes are
   won:** the first winner gets prize 1, the second prize 2, and so on. Publish the list.
2. **Prize wallet:** fund the vault on each prize's chain.
3. **Admin:** schedule the cycle on the box (Robinhood Chain), then the same terms on the draw
   (Arbitrum One). Terms can be replaced until `start`, never after.
4. **Admin:** register the list on every vault, with the box's own `start`.
5. "Compare" must show the same terms on the box, the draw and every vault.

**During the cycle:** watch the worker's alarms.

| Alarm | Do |
|---|---|
| `outcome-stalled` | **check the VRF subscription's balance first**, and top it up (section 9) |
| `gas-low` | send ETH on Arbitrum One to the worker |
| `relay-stalled`, `not-the-worker`, `draw-paused` | follow the worker README's table |

**About an hour before `end`: close openings by pausing the box** (`setPaused(true)` on the box only).
- A late opening's ticket arrives about 35 to 40 minutes after it is made, and claims close one hour
  after `end`. An opening in the cycle's last minutes could lose its prize if finality slows down.
- Pausing the box moves no deadline and touches nothing else.
- Lift the pause once the next cycle is scheduled.

**After the cycle:**
- Winners can claim until one hour after `end` (`claimDeadline`).
- After that, send `release(cycleId)` to each vault: unclaimed prizes are freed for a later list or a
  withdrawal.
- The box refuses to schedule the next cycle until the current one has ended, so there is always a
  gap between cycles. Schedule the next one right after `end`.

## 9. Rules that must not be broken

- **Never let the VRF subscription run dry.**
  - Chainlink keeps an unpaid request for 24 hours, then drops it.
  - The draw never asks twice for the same opening, and it applies outcomes in order. So one dropped
    request stops the draw for every later opening, and that has no clean fix.
  - Keep the balance above 0.02 ETH. `outcome-stalled` (after 30 minutes) is the early warning.
- **Pause the box before the draw; lift the draw's pause first.** Otherwise an opening can be made
  that cannot be relayed.
- **Never pause a vault after a cycle's `end`.** The claim hour keeps running during a pause.
- **One worker, one replica.** The worker key is never the admin's and never goes in chat or a file.
  On a suspected leak: pause the vaults, then `setSigner` and `setWorker` to a new key, and fund it.
- **Prizes:**
  - no fee-on-transfer or rebasing tokens;
  - no token reachable through two addresses (DN404, ERC-404, double-entry ERC-20s);
  - list an NFT under the standard it implements.

## 10. What holders should know

- **One open per bear per cycle.** The shot belongs to the bear: a bear opened and then sold cannot
  be opened again in that cycle.
- **The result is decided by Chainlink.** Neither MINT nor the worker can choose it.
- **It is not instant.** The worker relays an opening only once it is final on Robinhood Chain (about
  17 minutes today). A result therefore shows about 20 minutes after opening. A winner's ticket shows
  about 35 to 40 minutes after, because the win must also be final on Arbitrum.
- **Odds:** at each open, the chance is (prizes left) / (bears not yet drawn), starting from 4,444.
  - Prizes are drawn as if every bear opens, so fewer openings means fewer wins. For example, with 20
    prizes and 1,000 openings, expect about 4 or 5 wins.
  - Prizes not won stay in the vault for a later cycle.
  - The `/nft` page says "every prize is won before the last box". That is true only if all 4,444
    bears open; change it to match these odds.
- **Claiming:** a winner claims on the prize's chain, paying gas there, **before one hour after the
  cycle ends**, or the prize carries over. Openings close about an hour before the end (section 8).

## 11. Known risks, accepted

- The admin wallet controls every contract, including the vaults' signer. Anyone holding that key
  could take reserved prizes. Use a hardware wallet.
- Anyone holding the worker key could claim the current cycle's unclaimed prizes. Such a claim
  matches no recorded win, so it is visible. The response is the leak procedure in section 9.
- The worker can delay a relay, which is visible, but cannot reorder openings or change an outcome.

After deployment Calea holds no role on any of these contracts. Calea also holds none on the VRF
subscription, unless decision 4 leaves the subscription with Calea.
