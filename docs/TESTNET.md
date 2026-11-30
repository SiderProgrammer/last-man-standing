# Hub and spokes on testnet

How the protocol was deployed to public testnets, and how to run a cross-chain join
there: Base Sepolia as the hub, Arbitrum Sepolia, OP Sepolia and Sepolia as spokes,
with Across carrying the stake. The same flow runs locally on `npm run fork:base`, and
the contracts have run against Across's real mainnet pools in fork tests. It needs
testnet ETH on the hub and on each spoke used. No Across configuration is needed: the
router and the receiver use the SpokePools Across already runs.

To play on the deployment that is already there, [PLAYTEST.md](PLAYTEST.md#testnet)
is quicker: `npm run testnet -- up` starts the server and client against it.

| | Hub | Spokes |
| --- | --- | --- |
| Chain | Base Sepolia, `84532` | Arbitrum Sepolia `421614`, OP Sepolia `11155420`, Sepolia `11155111` |
| Across SpokePool and WETH | `contracts/config/across.json` | same |
| Fee API | `https://testnet.across.to/api` | |

All three spokes are deployed; their registries are `contracts/deployments/<chainId>.json`.
The scripts pick one with `--from arb|op|eth` (`npm run play`) or `--spoke-chain`
(`npm run testnet`), and `npm run testnet -- up` lists every deployed one in `SPOKES`.

Across documents its testnet as unreliable: fills take about a minute, and an
unfilled deposit is **not** refunded. In practice its testnet relayers left our join
deposit (which carries a message) unfilled, so the server fills them itself from
`FILLER_PK` (below). Use small amounts. See [ACROSS.md](ACROSS.md) for what was checked about
Across, and what was not.

## Before you start

- A Safe on Base Sepolia, and a guardian address that is neither the Safe nor the
  deployer.
- A VRF v2.5 subscription at [vrf.chain.link](https://vrf.chain.link/), created
  while connected as the Safe, so the Safe is its admin, and funded with native
  ETH. On Base Sepolia's 30 gwei lane, keep at least 0.05 ETH in it.
- An RPC whose `eth_getLogs` accepts 10,000 blocks, which is the range the server
  scans. Alchemy's free tier allows 10 and is not enough for the server, though
  the deploy itself works on it.

## 1. Deploy the hub

```bash
cd contracts
DEPLOYER_PK=0x… SAFE=0x… GUARDIAN=0x… TEAM_BENEFICIARY=0x… \
VRF_SUBSCRIPTION_ID=… MATCHMAKER=0x… \
ATTESTOR=0x… ETHERSCAN_API_KEY=… \
forge script script/Deploy.s.sol:Deploy --rpc-url $BASE_SEPOLIA_RPC --broadcast --verify
```

Use one `ATTESTOR`: the server submits a single signature, so a set that needs
more than one reverts every `settle` and `abortMatch` with `QuorumNotMet`.

Besides the escrow and governance, the script deploys the `BridgeJoinReceiver`
on Base Sepolia's SpokePool, owned by the timelock, and names it in the config.
`MATCHMAKER` is the address of the server's `MATCHMAKER_PK`: the only account
that can open the lobbies that earn play-mining. `--verify` verifies every
contract on the explorer.

Off Base mainnet the script also deploys an `LmsFaucet` holding 10M LMS (10% of
the supply, out of the timelock's 30%, which keeps 20%). It gives each wallet one
scoop, 10,000 LMS to hold and 40,000 staked as sLMS, for 200 wallets in all.
The server drips every wallet that signs in with some Base Sepolia ETH, from
`SESSION_RELAYER_PK`; a guest, or a wallet with no ETH yet, gets nothing until it
signs in with some. `npm run testnet -- fund` drips the generated players too,
and `doctor` says how many scoops are left. A deploy made before the faucet
existed has none: players there get LMS only by play-mining.

The faucet pays each address once. To collect more for one address, to stake past
the quorum floor for instance, `script/FaucetAirdrop.s.sol` drips to throwaway
addresses derived from `AIRDROP_SEED` and moves each one's 10,000 liquid LMS to
`AIRDROP_TO` with a permit, sending every transaction from `DEPLOYER_PK`, so the
throwaway addresses need no ETH. `AIRDROP_AMOUNT` defaults to 900,000 LMS (90
scoops) and must be a whole number of scoops. Each scoop's 40,000 sLMS stays with its
throwaway address. The same seed gives the same addresses, so a rerun resumes where
it stopped; keep the seed secret, since its keys hold that stake. It finds the faucet
as `lmsFaucet` in the chain's registry, and refuses a chain without one. From
`contracts/`:

```bash
DEPLOYER_PK=0x… AIRDROP_SEED=0x… AIRDROP_TO=0x… \
forge script script/FaucetAirdrop.s.sol:FaucetAirdrop --rpc-url $BASE_SEPOLIA_RPC --broadcast
```

The script writes `contracts/deployments/84532.json`: every address it created
(the receiver as `bridgeReceiver`) and the block to start scanning logs from.
Commit it. The server reads it for `CHAIN_ID=84532`, so its escrow, governor
and start blocks need no `.env` entries; an env variable still overrides one.

Then, connected as the Safe at [vrf.chain.link](https://vrf.chain.link/), add
`randomnessOracle` from that file to the subscription with **Add Consumer**.
Until it is added, the adapter's randomness requests are refused, so no staked
match can get its seed.

## 2. Deploy the spoke

```bash
DEPLOYER_PK=0x… SPOKE_OWNER=0x… \
HUB_CHAIN_ID=84532 HUB_RECEIVER=0x… \
ETHERSCAN_API_KEY=… \
forge script script/DeploySpoke.s.sol:DeploySpoke --rpc-url $ARBITRUM_SEPOLIA_RPC --broadcast --verify
```

`HUB_RECEIVER` is `bridgeReceiver` in the hub's registry; the hub's WETH and
this chain's SpokePool come from `config/across.json`. `SPOKE_OWNER` owns the
spoke's avatar collection and is required even with `AVATARS=false`. The script
deploys no timelock for it, so on testnet use a wallet or a Safe on that chain.
The `SpokeRouter` has no owner. This writes `contracts/deployments/421614.json`.

The same command deploys the other spokes with their own `--rpc-url`. **On Sepolia, add
`--skip-simulation`.** Forge 1.4.3's own simulation priced the router's deploy at about
680k gas where the Sepolia node wants about 3.6M, so both transactions ran out of gas
on 2026-11-12. `--skip-simulation` takes the gas limits from the node instead.

Nothing needs registering on the hub: the receiver takes a fill from any chain
Across serves.

## 2a. Avatar art

The collections need their art pinned on IPFS before they are deployed: the base
URI is set in the constructor, and changing it later on the hub takes a governance
proposal. The art is 100 DiceBear "Pixel Art" faces (CC0), drawn from the token id,
so a re-run makes the same files and the same CIDs.

This is already done: the art is pinned, its metadata CID is in
`contracts/script/AvatarArt.sol`, every deploy script uses it when
`AVATAR_BASE_URI` is blank, and the testnet collections were redeployed with it on
14 Nov. The steps below are for new art.

1. `npm run avatars -- images` writes `dist/avatars/images/1.svg … 100.svg`.
2. Upload that folder **as a folder** to a pinning service (Pinata, Filebase, …) and
   copy its CID.
3. `npm run avatars -- metadata <images CID>` writes `dist/avatars/metadata/1 … 100`,
   with no extension, because `tokenURI` is `baseUri + id`.
4. Upload that folder too, and copy its CID.
5. `npm run avatars -- check ipfs://<metadata CID>/` fetches token 1's metadata and
   image through `IPFS_GATEWAY`, as the server will.

Then deploy with `AVATAR_BASE_URI=ipfs://<metadata CID>/` (the trailing slash
matters) and `AVATAR_MAX_SUPPLY=100`. A fresh hub or spoke deploy picks both up. To
replace only the collection on a chain that is already deployed, run this on every
chain with that chain's `--rpc-url` (and `--skip-simulation` on Sepolia):

```bash
DEPLOYER_PK=0x… AVATAR_BASE_URI=ipfs://<metadata CID>/ \
forge script script/DeployAvatars.s.sol:DeployAvatars --rpc-url $BASE_SEPOLIA_RPC --broadcast --verify
```

It takes the owner from the registry (`timelock` on the hub, `owner` on a spoke),
refuses the placeholder URI, and rewrites only `avatars` in
`contracts/deployments/<chainId>.json`. Commit the registries. Tokens minted on the
old collection stay there, and the server stops reading them.

The server rewrites `ipfs://` to `IPFS_GATEWAY`, and the client's page has to allow
that origin in `VITE_CSP_MEDIA`. Both default to Filebase's public gateway
(`https://ipfs.filebase.io`), which served the art in about half a second on 14 Nov.
`ipfs.io` answered with HTTP 429, and Pinata's public gateway, where the art is
pinned, took 4–7 s a file: past the server's metadata timeout, so every avatar
resolved to "no picture". A dedicated gateway is better still; change both together.

## 3. Point the server and the client at both

The server needs four keys, each its own, and refuses to start if two are the
same: `ATTESTOR_PK` (the `ATTESTOR` address), `KEEPER_PK` and `SESSION_RELAYER_PK`
(gas money only), and `MATCHMAKER_PK` (the `MATCHMAKER` address). A fifth,
`FILLER_PK`, is optional and must also be its own; it fills spoke stakes (step 4).
Then:

```bash
SPOKES='[{"chainId":421614,"router":"0x…"},{"chainId":11155420,"router":"0x…"},{"chainId":11155111,"router":"0x…"}]'
AVATAR_COLLECTIONS='[{"chainId":84532,"address":"0x…","rpcUrl":"…"},{"chainId":421614,"address":"0x…","rpcUrl":"…"}, …]'
```

`npm run testnet -- up` builds both from the registries when they are blank, with every
deployed spoke in them; set them by hand only for a server started some other way.

Build the client with `VITE_ACROSS_API=https://testnet.across.to/api`, which
prices each join and is added to the page's Content-Security-Policy.

## 4. Try it

1. Open a lobby on the hub. Or skip to step 2 and use **Create & stake** from
   Arbitrum Sepolia: the server opens the lobby on Base Sepolia from
   `SESSION_RELAYER_PK` (which needs a little Base Sepolia ETH), and its row
   shows under "Yours", ready for step 3.
2. Switch the wallet to Arbitrum Sepolia. The chip reads
   "Staking from Arbitrum Sepolia → Base Sepolia hub".
3. **Stake from ARB**, then **Pay … + … fee**. The row reads *In transit…*.
4. The server fills the deposit within a few seconds, for any wallet, when it runs
   with `FILLER_PK` and each `SPOKES` entry names its `rpcUrl` (`npm run testnet -- up`
   adds the URLs; `up --relay` lends the filler `DEPLOYER_PK` if `FILLER_PK` is unset).
   The filler pays the stake on Base Sepolia, which may never be repaid, so fund it
   (`npm run testnet -- fund` tops it up with the other roles) and keep stakes small:
   it skips stakes over `FILLER_MAX_STAKE_WEI`, more than `FILLER_PER_DAY` fills per
   wallet, and lobbies that would not seat the stake. By hand instead:
   `npm run play -- relay <spoke tx> --from arb --net testnet`, from `DEPLOYER_PK`.
   Once it is filled, the client says the seat was taken and the lobby shows an ARB chip.
5. To see a refund, join a lobby that will fill before the deposit is filled;
   the client says why, and the stake is collectable on the hub.

6. To bring a balance back, stay on Arbitrum Sepolia: the Winnings panel offers
   **Collect to Arbitrum Sepolia**. The first click shows what arrives after
   Across's fee; the second signs the withdrawal, and the server submits it on
   Base Sepolia from `SESSION_RELAYER_PK`, which needs a little Base Sepolia ETH.

test
