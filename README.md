# Last Man Standing

<img width="760" height="514" alt="teaser" src="https://github.com/user-attachments/assets/88607e63-80fb-4bca-aaac-985c82a7b79b" />

A cross-chain multiplayer arena. Four to eight players enter a lobby by staking
on-chain, then play a hidden-information elimination game off-chain in real
time. A quorum of attestors signs the result, the hub-chain escrow holds it open
to a veto for a challenge window, and then pays out the escrowed stakes.

Each round every surviving player secretly picks one of three actions:

| Action | Effect |
| --- | --- |
| ⚔️ Strike | Hit a chosen seat; a hit that lands heals you part of it |
| 🛡️ Guard | Block one striker and send a bigger hit back at it; any others still connect. Not two rounds running |
| ⚡ Charge | Load a much bigger next Strike, taking more damage while you do. Not while one is already loaded |

Strike beats Charge, Guard beats Strike, Charge beats Guard.

Choices are committed as hashes and opened together, so nobody can react to
anybody else. After the reveal the entire round is published, which is the point
of the game: within a few rounds the history tells you who always swings, who
guards whenever it can, who is charged, and who keeps coming after you. The
History tab lays every round out seat by seat, from the same public record
everyone else receives.

## Deployments (testnet)

Every contract is verified, so its source can be read on the explorer. The hub
is on Base Sepolia:

| Contract | Address |
| --- | --- |
| `GameEscrow`: stakes, results, payouts | [`0x4D5203D06f74ED3EE12cC99c09BDC2ae64199034`](https://sepolia.basescan.org/address/0x4D5203D06f74ED3EE12cC99c09BDC2ae64199034#code) |
| `ProtocolConfig`: every parameter | [`0x986F314ea9Ad5B9426864b188cE8d5CD26bD745B`](https://sepolia.basescan.org/address/0x986F314ea9Ad5B9426864b188cE8d5CD26bD745B#code) |
| `ChainlinkVrfAdapter`: match seeds | [`0x9D2EbbDb41Aa1F8e28c643aF497f56787B1b819F`](https://sepolia.basescan.org/address/0x9D2EbbDb41Aa1F8e28c643aF497f56787B1b819F#code) |
| `BridgeJoinReceiver`: joins bridged from spokes | [`0xe43AF39C1CE88c04dF1F05A44aC02dcBB610B36d`](https://sepolia.basescan.org/address/0xe43AF39C1CE88c04dF1F05A44aC02dcBB610B36d#code) |
| `ZapJoin`: join with any token | [`0xC2efAe29526edf6c71642F67e720b11755cD3db8`](https://sepolia.basescan.org/address/0xC2efAe29526edf6c71642F67e720b11755cD3db8#code) |
| `SessionKeyDelegate`: one-click play | [`0x1Ae1467837516856ee36b804d3207D6f5536768A`](https://sepolia.basescan.org/address/0x1Ae1467837516856ee36b804d3207D6f5536768A#code) |
| `LmsToken` | [`0xFf634B064C2634884C813eB1b7E5d2215EB89FB8`](https://sepolia.basescan.org/address/0xFf634B064C2634884C813eB1b7E5d2215EB89FB8#code) |
| `StakedLms` | [`0xaD7FFFF1F26093F9A7CFAd7b730209695f9B3bE9`](https://sepolia.basescan.org/address/0xaD7FFFF1F26093F9A7CFAd7b730209695f9B3bE9#code) |
| `LmsFaucet` | [`0xC59352Ce4f4Bf36F302582674ad700ddB09965fB`](https://sepolia.basescan.org/address/0xC59352Ce4f4Bf36F302582674ad700ddB09965fB#code) |
| `LmsGovernor` | [`0x95CFbC28eBBfCf76D978E084E5c1e2a39EB123CB`](https://sepolia.basescan.org/address/0x95CFbC28eBBfCf76D978E084E5c1e2a39EB123CB#code) |
| `TimelockController` | [`0xc4659ce639e4280cE97354B04b6b6980831a9052`](https://sepolia.basescan.org/address/0xc4659ce639e4280cE97354B04b6b6980831a9052#code) |
| `MultisigPhase` | [`0x5e29E1d1542E602149dEE87AA3648faD637d4656`](https://sepolia.basescan.org/address/0x5e29E1d1542E602149dEE87AA3648faD637d4656#code) |
| `RewardsDistributor`: play-mining | [`0x0a157457B3B5a9590c2e69BEcb00DBB15C90f79A`](https://sepolia.basescan.org/address/0x0a157457B3B5a9590c2e69BEcb00DBB15C90f79A#code) |
| `FeeRouter` | [`0x7B80f86ec6e1d1A92B94215665611369060aeEC4`](https://sepolia.basescan.org/address/0x7B80f86ec6e1d1A92B94215665611369060aeEC4#code) |
| `PlayerAvatars` | [`0x4b6b87A6d3bEAdc28d459d10997F31c0F3610aD3`](https://sepolia.basescan.org/address/0x4b6b87A6d3bEAdc28d459d10997F31c0F3610aD3#code) |

Spoke chains, which bridge stakes to the hub over Across:

| Chain | `SpokeRouter` |
| --- | --- |
| Arbitrum Sepolia | [`0xb6937a4EbFd1057F406e33F0E14fecd4f1972b4b`](https://sepolia.arbiscan.io/address/0xb6937a4EbFd1057F406e33F0E14fecd4f1972b4b#code) |
| OP Sepolia | [`0xAeBC6399e9d51680Fb99D136ceED3AFb09dBfB51`](https://sepolia-optimism.etherscan.io/address/0xAeBC6399e9d51680Fb99D136ceED3AFb09dBfB51#code) |
| Ethereum Sepolia | [`0x706AfEb6fDBD6c14e81daecc81721BB5eD46F2c5`](https://sepolia.etherscan.io/address/0x706AfEb6fDBD6c14e81daecc81721BB5eD46F2c5#code) |

The keys behind the [roles](#roles), on Base Sepolia. Each one is a separate
address, so the separation the roles depend on can be checked on-chain:

| Role | Address | Where it is set |
| --- | --- | --- |
| Safe | [`0x1Ff0052349A5b2f94204dbD9f4CC9057445A1b69`](https://sepolia.basescan.org/address/0x1Ff0052349A5b2f94204dbD9f4CC9057445A1b69) | Proposer and canceller on the timelock, through `MultisigPhase`. On testnet it is 1-of-1, signed by [`0xbf8Bc2B42Bd9465f3465692eA36B53a08959A75b`](https://sepolia.basescan.org/address/0xbf8Bc2B42Bd9465f3465692eA36B53a08959A75b) |
| Guardian | [`0x5693F912E21f8570AA41905CBa1a05729Db033b5`](https://sepolia.basescan.org/address/0x5693F912E21f8570AA41905CBa1a05729Db033b5) | `ProtocolConfig.guardian()` |
| Attestor | [`0xBD66c147433A6D658dF7463909BB6901104e838E`](https://sepolia.basescan.org/address/0xBD66c147433A6D658dF7463909BB6901104e838E) | `ProtocolConfig` attestor set version 1, threshold 1 of 1. Signs only, so it has no transactions |
| Matchmaker | [`0xDD9539bAd14779CD6f693fe818b2Cb91F24Fa626`](https://sepolia.basescan.org/address/0xDD9539bAd14779CD6f693fe818b2Cb91F24Fa626) | `ProtocolConfig.matchmaker()` |
| Keeper | [`0xB635F13E040B0612fA873b8b88a169849A7Dd379`](https://sepolia.basescan.org/address/0xB635F13E040B0612fA873b8b88a169849A7Dd379) | The server's config only. It sends permissionless calls, so the contracts do not name it |
| Session relayer | [`0x329D882cA37Dcc75557549205ec39e31BA1c6955`](https://sepolia.basescan.org/address/0x329D882cA37Dcc75557549205ec39e31BA1c6955) | The server's config only. It submits what session keys sign, so the contracts do not name it |

The attestor set can be rotated by governance, so the `AttestorSetUpdated`
events on `ProtocolConfig` are the source of truth, not this table. The full
registry, with the vesting contracts, the liquidity reserve and each chain's
deploy block, is in [contracts/deployments/](contracts/deployments/).

## How a staked match runs

```
join        players stake on the hub, or on a spoke chain that bridges the stake over
lockMatch   the seat list is final; randomness is requested (permissionless)
seeded      the oracle delivers the seed; the server opens the room
play        signed commit → signed reveal → resolve, round by round, off-chain
archive     the server stores the full transcript, and only then settles
settle      a quorum of attestor signatures proposes the ranking, history root and transcript hash
dispute     any seated player may object during the challenge window (+48 h)
finalize    once the window closes unvetoed, payouts are credited
withdraw    winners pull their balance
```

## Threat model

What there is to take or bend: the stakes and balances `GameEscrow` holds, the
fairness of a match (hidden moves, unbiased rolls), the LMS paid out for play,
control of governance, and the gas money in the server's keys. Who might try,
and what stands in the way:

- **A player** wants to see moves before committing, re-roll a round, or stall
  a table. Moves are committed as hashes that bind match, round and seat; the
  rolls come from the commitment set, fixed before anyone reveals; a missing
  reveal is a timeout that every strike lands on; a table that stops fighting
  takes a growing stall penalty; a lobby that never fills is refunded.
- **Several wallets with one owner** want to gang up inside a match or farm
  play-mining. Ganging up is not prevented — it costs the honest players at the
  table, and since every move is published, the table can see who never
  strikes whom. Farming is bounded
  by fees, not by wallets: see [Wash-trading economics](#wash-trading-economics).
- **The operator** wants to change a result. Every move is signed by its
  player's key, the transcript is archived and its hash signed, every player's
  browser replays it, and a dispute holds the payout for the guardian. What
  the operator *can* do is listed under [Trust model](#trust-model): censor
  moves, refund any live match, and know held moves early. It can never pay an
  address that did not stake: the ranking must be a permutation of the seats.
- **Whoever steals a server key** gets that key's role and nothing more
  ([Roles](#roles)): the attestor key signs results and aborts that disputes
  and refunds answer; the keeper key can do only what a stranger can; the
  matchmaker key decides rosters, so it could seat colluders together, but
  holds no stake; the relayer key holds gas money and cannot alter a call.
- **A compromised guardian** pauses play a week at a time, with a week of play
  between, and vetoes honest results into refunds, until governance replaces
  it. It cannot move a stake anywhere but back to its owner.
- **A compromised Safe**, before its phase ends, proposes anything — but every
  proposal waits out the 3-day timelock in public, longer than any match, so
  players can leave first. On testnet one person holds all three keys.
- **Someone buying governance** needs vested LMS, staked, at the proposal's
  snapshot, enough to clear a 1M-sLMS quorum floor, and the same timelock
  delay. The fee is capped at 10% in the contract, whatever passes.
- **Script in the player's page** could use the session key: sign moves for a
  day, and with one-click play on, stake up to 0.05 ETH a join and 0.25 ETH in
  all into lobbies — never withdraw to anyone else. The key is sealed in
  IndexedDB and the page ships a strict Content-Security-Policy.
- **The chain and the bridge.** Log scans stop a few blocks behind the head;
  the escrow checks the L2 sequencer feed where one exists; a VRF request that
  never comes back, or a lobby that never locks, ends in a refund. An Across
  deposit nobody fills waits for its deadline and is refunded on the spoke —
  except on Across's testnet, which may never refund it. A token payment is
  bounded by the `maxAmountIn` the player accepted, however the swap is
  sandwiched.

Practice bots are predictable on purpose: their moves derive from the match
seed, which the client receives, so a player who reads the code can call them.
Practice has no stakes, and staked matches never seat house bots.

Out of scope: a compromised wallet, and denial of service beyond per-socket rate
limits on one instance.

## Roles

Every key and contract with authority, and where it ends. Safe, guardian and
treasury are three separate addresses; `Deploy.s.sol` refuses to finish if any
two coincide.

| Role | Held by | Can | Cannot |
| --- | --- | --- | --- |
| Timelock | `TimelockController`, 3-day delay | Owns `ProtocolConfig`, `StakedLms`, `FeeRouter`, `RewardsDistributor`, `PlayerAvatars` and the VRF adapter. Every change waits out the delay, which is longer than a whole match. | Act without a queued proposal. |
| Treasury | The timelock | Receives the non-staker share of fees through `FeeRouter`. | Spend without a proposal. |
| Governor | `LmsGovernor`, voted by staked LMS | Proposes to the timelock. | Vote with unstaked or still-vesting LMS. |
| Safe | A 2-of-3 multisig. On testnet and the mainnet demo all three keys are the owner's, on separate devices; **real use needs independent signers.** | Through `MultisigPhase`, until its fixed `phaseEnd`: proposes to the timelock and cancels anything queued (the veto). Owns the VRF subscription. | Hold a timelock role itself; schedule a call on the timelock, or a `transferOwnership`/`renounceOwnership` anywhere; move LMS (any call on the token, `sweep`, `sweepStray`, `LiquidityReserve.setRecipient`, `recover` of LMS); do any of it after `phaseEnd`, when anyone can `retire()` the phase. |
| Multisig phase | `MultisigPhase`, holding the Safe's proposer and canceller roles on the timelock | Forwards the Safe's proposals and cancellations until `phaseEnd`: a date fixed at deploy, a year out by default (`MULTISIG_PHASE_END`), two years at most. After it, anyone calls `retire()`, which cancels what the Safe left pending and renounces both roles. | Schedule a call that is only ready after `phaseEnd`; be extended, or stopped from retiring, by anyone — the Safe included. |
| VRF subscription | Owned by the Safe, paid in native ETH | Funds every match's seed through `ChainlinkVrfAdapter`, which the timelock owns and only the escrow may request through. | Be spent by anyone but a registered consumer. |
| Liquidity reserve | `LiquidityReserve`, holding the 5% liquidity share | The Safe or the timelock sends LMS to a recipient the timelock has approved (the pool). | Stake, delegate or vote; pay the vault, the Safe or itself, even by a proposal. |
| Guardian | A hardware-wallet EOA | Pauses the escrow at once, for 7 days at most, then waits 7 days before it can pause again; vetoes a proposed result, which refunds every stake; dismisses a dispute it finds unfounded. | Redirect a stake, or keep a pause going: only governance extends one. |
| Operator | Runs the game server, and the keys below | Plays each match; refuses or drops moves. | Make up or alter a move (each is signed by its player's granted key); re-roll a round by dropping a reveal, or by restarting the server; get a result paid whose transcript it withholds, once a player disputes it and the guardian acts. |
| Attestor | The server's `ATTESTOR_PK`, in a process of its own | Signs a result, after replaying its transcript and checking the seed, rules and seats against the escrow; signs an abort, which refunds every seat of a live match; signs commit receipts in staked rooms. Sends no transactions. | Sign a result its transcript does not replay to. |
| Keeper | The server's `KEEPER_PK`, holding only gas money | Sends the attestor's signed results and aborts, and the permissionless `lockMatch`, `finalize`, `cancelMatch` and fee harvests. | Anything a stranger could not: every one of those checks signatures or deadlines, not the sender. |
| Matchmaker | The server's `MATCHMAKER_PK`, named in `ProtocolConfig` | Opens matchmade lobbies with the roster its queue put together: who plays whom in every lobby that earns play-mining. | Hold a stake, seat anyone off the roster, or sign a result. |
| Seated player | Their own wallet | Disputes a proposed result once, during the challenge window, holding the payout back 48 h for the guardian. | Hold a result back longer than one extension, or at all once the window has closed. |
| Session key | The player's browser, sealed in IndexedDB | Signs logins and moves until its grant expires, a day after it was signed. With one-click play on: joins lobbies and collects winnings for the player, at most 0.05 ETH a join and 0.25 ETH in all. | Call anything but `join` and `withdrawFor` on the escrow; withdraw to anyone but the player; outlive its grant or seven days; speak for the wallet through ERC-1271. |
| Session relayer | The server's `SESSION_RELAYER_PK`, holding only gas money | Submits the joins and withdrawals players' session keys signed, and players' signed withdrawals to a spoke, and opens lobbies for players on a spoke, paying the gas, up to `RELAY_QUOTA_PER_DAY` calls per wallet per day. | Change a call, send one the key did not sign, replay one, exceed a session's caps, bridge a balance anywhere its owner did not sign for, or seat anyone in a lobby it opened. |

The server's four keys are four addresses: it refuses to start if two of them
are the same key, and `Deploy.s.sol` keeps the matchmaker apart from the Safe,
the guardian and the timelock. Each signs through a `Signer` interface, which
is where a KMS would plug in; today every key is in the server's memory.

## Trust model

**Verifiable, not enforced.** One operator runs the server and, today, holds
the attestor key; a separate guardian can veto. The chain does not check a
single move. What it does is make the operator's every claim checkable:

- Your wallet grants your browser a key once; that key signs every commit and
  reveal. The server can drop a move, but not make one up or change one.
- The server signs a receipt for every commit it takes. The round's rolls come
  from the seed and the full set of commitments, so they are fixed before
  anyone reveals, and dropping a reveal cannot re-roll them.
- Before it settles, the server archives the transcript: every round, every
  signature, every grant. `settle` carries its hash, the attestors sign it, and
  the escrow stores it. A transcript that cannot be archived is never settled;
  the match is aborted and refunded instead.
- When the result is proposed, your browser reads the escrow, fetches the
  transcript by that hash, checks every signature and your own moves and
  receipts, and replays it to the stored root. If it does not hold up, one
  click disputes it: the payout waits 48 hours, and the evidence is saved for
  the guardian.

What you still trust, stated plainly:

- **The guardian decides disputes.** It can veto (refund everyone) or dismiss.
  A guardian that does neither lets the result pay out when the 48 hours end:
  that is the liveness assumption. A compromised guardian can void honest
  results, but never redirect a stake.
- **A dispute costs only gas, for now.** A losing player can hold back a payout
  for 48 hours for free, and the guardian has to answer each time. A bond is
  planned and deferred ([docs/TODO.md](docs/TODO.md), 3.1).
- **The operator can refund any live match.** `abortMatch` needs only the
  attestor quorum, which is the operator. It cannot take a stake, only send
  every stake back.
- **The attestors are not yet independent.** A quorum is one key today, so its
  signature says what the operator says. The transcript is what makes that
  checkable.
- **The server can censor.** It can refuse a commit before receipting it, or
  drop a reveal. A receipted commit that goes missing, or a sent reveal counted
  as missing, is provable; a commit refused outright is not.
- **Held moves are not secret.** "Reveal for me if I disconnect" hands the
  server your move at commit time, the one case where it knows a move before
  the reveal.

There is no on-chain fraud proof or attestor slashing; that is a deliberate
trust level while the rules are still moving. A match that blows its deadline
is cancelled and refunded. A server restart resumes a match where it was, from
a journal of every commit and reveal written before the commit's receipt goes
out, so the round and its rolls are the ones already committed to; only a
match the server has no journal for is refunded instead.

Around that core:

- **Cross-chain** — hub-and-spoke over Across. All value and match state live on
  the hub; `SpokeRouter` on other chains bridges a stake to the hub's
  `BridgeJoinReceiver`, which seats the player or credits them. A player with no gas
  on the hub can have their balance bridged home by signing for it.
- **Pay in any token** — `ZapJoin` swaps an ERC-20 for exactly the stake in ETH
  through Uniswap v4.
- **Governance** — every parameter lives in `ProtocolConfig`, owned by a
  timelock that `LmsGovernor` proposes to. Votes come from staked LMS (sLMS),
  which also earns the stakers' share of protocol fees in ETH via `FeeRouter`.
  Until a date fixed in `MultisigPhase`, a Safe can also propose and veto;
  a separate guardian key can pause for up to a week, but never trap funds.
  See [Roles](#roles).
- **Play-mining** — half the LMS supply goes to players over four years, each
  week shared out by the fees they paid, entirely on-chain through
  `RewardsDistributor`. Each week's reward vests over six months in
  `RewardVesting` and votes only once released and staked. Two caps: 10,000
  LMS per ETH of fees (the real bound on farming) and a per-wallet cap per
  week (which stops one wallet taking a quiet week, not sybils). Only
  matchmade lobbies count.
- **Matchmaking** — players queue with a stake range and a table-size range;
  when enough players' ranges overlap, the server's matchmaker key opens a
  lobby on the escrow at the lowest stake all of them accept, with exactly
  those players on its roster, and only they can take a seat in it, by any
  route. Short of a full table, an open lobby a player made inside someone's
  ranges takes them instead. A lobby a player opens is private: anyone with
  its id joins, and it earns no play-mining, because its creator could fill it
  with their own wallets. The queue cannot stop that either: several wallets
  with one owner queueing together in a quiet range can be matched with each other.
- **LMS fee discount** — a seat may pay up to half its fee in LMS at a
  governance-set rate (`joinWithLms`). The LMS is held with the stake, burned
  when the match settles and refunded if it does not.
- **Session grants** — a player's wallet signs one EIP-712 `SessionGrant`
  (SIWE-shaped: origin, chain, expiry) naming a key the browser keeps for a
  day. The key signs the login nonce and every commit and reveal, so
  reconnects need no prompt and every move is provably the player's. The
  grant alone cannot stake or spend. Contract wallets' grants are checked with
  ERC-1271, and play practice only: the server refuses their moves in a
  staked room. The key is kept in IndexedDB, sealed under a non-extractable
  WebCrypto key, and the page ships a strict Content-Security-Policy.
- **One-click play** — a burner or embedded wallet delegates to
  `SessionKeyDelegate` (EIP-7702) once and grants its session key a capped
  session: `join` and `withdrawFor` on the escrow only, 0.05 ETH a join and
  0.25 ETH in all. Joins and collecting winnings then need no prompt, and the
  server pays the gas, up to a daily quota per wallet. See [Wallets](#wallets).
- **Avatars** — a cosmetic ERC-721 collection, deployed per chain and owned by
  its timelock. Minting is free and limited to one per wallet, which stops one
  wallet taking the supply but not someone with many wallets. Every token's art is
  public before it is minted, and ids go in mint order, so a player can see what
  the next mint will draw and time it. Accepted: the art is cosmetic.
- **Match analyst** — after a match, Gemini writes a post-match analysis for
  the sidebar, with key moments checked against the published
  rounds and clickable to replay. Commentary only: it reads the archive after
  the result is signed and can never touch a match. See
  [Match analyst](#match-analyst) below.

For the full design — game rules, trust model, hashing,
cross-chain flow — see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md). For a
feature-by-feature reference of what each mechanism does and why it is there,
see [docs/FEATURES.md](docs/FEATURES.md). Why the big decisions went the way
they did is in [docs/adr/](docs/adr/README.md), one short record each.
Outstanding work is tracked in [docs/TODO.md](docs/TODO.md). What to do when a
contract has a bug or a key leaks, and how to move to fixed contracts, is in
[docs/MIGRATION.md](docs/MIGRATION.md). Hosting on Render's free tier, and what it
risks, is in [docs/HOSTING.md](docs/HOSTING.md).

## Wallets

Every wallet logs in the same way: it signs one session grant, and the browser's
session key signs logins and moves from then on. What differs is whether joins
and collecting winnings can be one click.

| Wallet | Logins and moves | Joins on Base | Collecting winnings | Joins from a spoke |
| --- | --- | --- | --- | --- |
| Burner (`VITE_DEV_KEY`, dev builds only) | Session key, no prompt | One click, relayed | One click, relayed | Its own transaction on the spoke |
| Privy embedded wallet (planned, deferred) | Session key, no prompt | One click, relayed, once the Privy check passes (see below) | One click, relayed, likewise | Its own transaction on the spoke |
| Injected (MetaMask, Rabby) | Session key, no prompt | Its own transaction | Its own transaction | Its own transaction on the spoke |
| Coinbase Smart Wallet | Practice only; the grant is checked through ERC-1271 | Not for play: a staked room refuses its moves | Its own transaction | Not for play, likewise |

One-click play needs a wallet that can sign an EIP-7702 authorization for *our*
delegate. An injected wallet will not be asked for one, and a smart wallet
already has code of its own.

A contract wallet cannot play for stakes at all. Its grant is valid only while
the wallet says so through ERC-1271, so the server refuses its moves in a
staked room (`GRANT_NOT_STAKEABLE`) and keeps it out of the queue: once a
transcript holds a grant the wallet stops vouching for, the attestor can no
longer sign that match's result.

**Privy is planned but deferred.** It is not in the client, and the first
deployments do not wait for it, so production one-click play is not available
yet. The plan is unchanged: adopt it if its embedded wallet signs that
authorization on Base Sepolia, and fall back to Turnkey, or to the normal flow,
if it does not ([docs/TODO.md](docs/TODO.md), 1.1). The delegate, the relayer and
the client's entry point for it are all in place, and the contracts are the same
either way. `npm run check:one-click` runs the whole one-click path on a local Prague anvil, with a
plain local account standing in for the embedded wallet.

The server relays only when `SESSION_RELAYER_PK` is set, and refuses a relayed
call that is outside the session's scope, comes from an account delegated
anywhere else, would revert, or is over the wallet's `RELAY_QUOTA_PER_DAY`. The
client then falls back to the wallet's own transaction. The same key submits
a player's signed withdrawal of their hub balance to a spoke, and opens a lobby
on the hub for a player on a spoke, within the same quota, so a player who
plays from a spoke never needs gas on the hub.

ERC-4337 (`validateUserOp`) is a stretch goal and not built. On its own it
would not let smart wallets play for stakes, for the reason above.

## Wash-trading economics

Play-mining pays LMS for fees paid, so the question is what a farmer — one
person running every wallet at a table — gets for their money. With the
defaults (a 5% fee, 10,000 LMS per ETH of fees, a 20,000 LMS per-wallet weekly
cap, and about 351,600 LMS a week in the first year):

- **The cost is the fee.** A farmer filling a 4-seat 0.001 ETH table wins its
  own pool back and is out the fees: 4 × 0.00005 = 0.0002 ETH. That buys at
  most 2 LMS, vesting over six months. Every LMS costs at least 1e-4 ETH of
  real fees, however many wallets earn it, so farming pays only if LMS is worth
  more than that six months later.
- **The budget dilutes.** A week's budget is split by fees paid, so in a busy
  week a farmer earns less than the cap and every fee they add lowers what each
  fee earns, theirs included. The per-ETH cap binds in a quiet week, where the
  split alone would hand the whole budget to whoever paid the little there was.
- **Fees come back only in part.** Half the fee goes to stakers (none on Base
  mainnet by default), so a farmer holding a share *s* of staked LMS recovers
  *s*/2 of what they pay; a farmer holding most of the stake already owns the
  protocol's fee stream anyway.
- **The per-wallet cap does not stop sybils.** It takes 2 ETH of fees in a week
  for one wallet to reach it; its job is stopping one wallet taking a quiet
  week, not stopping someone with many.
- **Only matchmade lobbies earn**, and the queue cannot tell two wallets with
  one owner apart: queueing together in a quiet range can still seat them
  together. A lobby a player opens is private and earns nothing, since its
  creator could fill it alone.
- **Recycling LMS earns nothing extra.** Paying part of a fee in LMS earns
  play-mining only on the ETH part, and that LMS is burned.

Governance can raise the cap if honest play earns too little, or set it to zero
to stop play-mining outright.

## Layout

```
packages/consensus  rules, hashing, EIP-712, and the frozen vectors pinning them to Solidity
packages/contracts  generated ABIs, chain table, deployment registry, contract call helpers
packages/api        wire messages and DTOs between browser and server
packages/engine     deterministic resolution kernel, match state machine, replay, bots, balance sim
packages/server     WebSocket gateway, authoritative rooms, attestor, chain bridge, fee keeper
packages/client     PixiJS arena, wallet login, round history, staking and governance screens
packages/harness    headless bot clients for load and chaos testing
contracts/          Foundry: escrow, config, governance, oracles, bridge router and receiver, zap, avatars, 7702 delegate
scripts/            mainnet-fork dev environment, balance sim, load generator
```

Dependencies only ever point one way: `contracts` uses `consensus`, `api` uses
both, and the engine uses only `consensus`; the server and the client use all of
them (the client replays every finished match with the engine); the harness uses
`consensus` and `api`. Nothing depends on the server,
which is what makes a match replayable by a third party.

## Running it locally

### What you need

- **Node.js 22.9 or newer** (`package.json`'s `engines`; the server's scripts
  use `--env-file-if-exists`), with npm, and **Git**.
- **[Foundry](https://getfoundry.sh)** (`forge`, `anvil`, `cast`) on `PATH`, for
  everything staked. Practice mode alone runs without it.
- Optional: a free **Alchemy API key**, so the forks below read from an archive
  node. Without one they use publicnode, which stops serving the fork block
  after a few minutes.
- Optional: a **`GEMINI_API_KEY`** for the [match analyst](#match-analyst).

### Get the code

```bash
git clone --recurse-submodules https://github.com/SiderProgrammer/last-man-standing
cd last-man-standing
npm install
```

The Solidity dependencies (`forge-std`, OpenZeppelin) are git submodules under
`contracts/lib/`. In a clone made without `--recurse-submodules`, run
`git submodule update --init` first, or nothing under `contracts/` compiles.

No `.env` is needed for any of the three ways to run it below.

### Every feature, in one command

```bash
npm run fork:base
```

This is the whole game: staked lobbies, matchmaking, settlement and disputes,
cross-chain joins, paying in tokens, one-click play, avatars, play-mining,
staking and governance. No testnet funds are needed. It forks Base (the hub)
and three spokes, Arbitrum One, OP Mainnet and Ethereum, keeping their chain
ids, and deploys the protocol on its production path. On the forks it plays the
Chainlink VRF node and the Across relayer itself. It funds eight players with
ETH on every chain, every token with a Uniswap v4 route (USDC, USDT, DAI,
cbBTC), LMS and staked sLMS, and then starts the server and the client. The
first start takes a few minutes. Ctrl+C stops everything, and every start is a
fresh deploy.

With an Alchemy key, which must have Base, Arbitrum, OP and Ethereum enabled:

```bash
ALCHEMY_API_KEY=<key> npm run fork:base
```

In PowerShell, run `$env:ALCHEMY_API_KEY="<key>"` first, then `npm run fork:base`.
`FORK_SPOKES=arb` forks one spoke instead of three, which starts faster.

When it prints `Ready`, open a tab per player. Each tab signs with its own
funded key, so no wallet extension is needed:

```
http://localhost:5176/?player=1   …   http://localhost:5176/?player=8
http://localhost:5176/?player=2&chain=arb     player 2, staking from Arbitrum
http://localhost:5176/?player=3&chain=op      player 3, from OP Mainnet
http://localhost:5176/?player=4&chain=eth     player 4, from Ethereum
```

Seats you do not want to play by hand can go to bots, which speak the real wire
protocol. Run this in a second terminal while the fork is up:

```bash
npm run play -- table --seats 6 --humans 2   # P1 opens a lobby, bots take seats 3-6
npm run play -- warp 1h                      # move time on every chain, e.g. past the challenge window
npm run play -- help                         # disputes, governance, rewards, withdrawals, ...
```

[docs/PLAYTEST.md](docs/PLAYTEST.md) is the checklist of every feature, for this
fork and for testnet (`npm run testnet -- up`).

### Practice only, no chain

```bash
npm run dev --workspace @lms/server     # ws://localhost:8787
npm run dev --workspace @lms/client     # http://localhost:5173
```

Run these in two terminals. Open the client and start a practice match against
house bots, as a guest or with a wallet. Nothing is staked or settled. The
server reads an optional root `.env` (`cp .env.example .env`), which documents
every setting. Variables already set in the shell take precedence.

### A lighter fork: `npm run dev:fork`

```bash
npm run dev:fork
```

This forks Ethereum mainnet as a single local chain (31337), with a plain
spoke beside it. The randomness oracle and the Across pools are mocks. It funds
one test wallet with 1000 USDC, USDT and DAI, opens two lobbies, and serves the
client on http://localhost:5174. Without a wallet extension, the page signs with
that wallet on its own. With one, add the network (`http://127.0.0.1:8545`,
chain id 31337) and rerun with `FORK_PLAYER=<your address>` to fund your own
account. `?chain=spoke` stakes from the spoke. `FORK_RPC_URL` replaces the
public RPC.

### Ports

| | Server | Client | Chains |
| --- | --- | --- | --- |
| `npm run fork:base` | 8791 | 5176 | 8645 Base, 8646 Arbitrum, 8647 OP, 8648 Ethereum |
| `npm run dev:fork` | 8788 | 5174 | 8545 hub, 8546 spoke |
| practice (`npm run dev`) | 8787 | 5173 | none |

Each mode uses its own ports, so they can run side by side. Each fork's
`FORK_*_PORT` variables move its ports.

### With a chain

The hub runs on Base (Base Sepolia for testnet). Set `DEPLOYER_PK` in `.env`.
On anything but a local node the script also requires `SAFE` (the governance
multisig), `GUARDIAN`, `ATTESTOR` (the address of the server's `ATTESTOR_PK`)
and `VRF_SUBSCRIPTION_ID`, a Chainlink VRF v2.5 subscription the Safe
owns and funds with ETH. The script deploys the VRF adapter, makes the escrow
its consumer and hands it to the timelock; the Safe then adds the adapter to
the subscription. The mocks it falls back to are for chain 31337 only. It also
deploys the `BridgeJoinReceiver` that takes cross-chain joins, on the Across
SpokePool `contracts/config/across.json` lists for the chain. Then:

```bash
forge script script/Deploy.s.sol --root contracts --rpc-url $RPC_URL --broadcast
```

On Base mainnet the config also reads Chainlink's sequencer uptime feed, so a
result cannot be finalised during an outage or within an hour after it.

Point the server at the deployment with `RPC_URL`, `ESCROW_ADDRESS`,
`ATTESTOR_PK` and `KEEPER_PK`, and `MATCHMAKER_PK` for the address the deploy
named with `MATCHMAKER`, and restart it. It watches the escrow, locks lobbies
once they fill, opens a room when the randomness oracle seeds the match,
submits the signed result, finalises it once the challenge window closes, and
cancels a match that can no longer finish. The optional features — one-click
play, token payment, avatars, the fee keeper, staking and governance screens, a
Postgres archive — each switch on with their own variables; `.env.example`
documents every one.

The server signs with its single `ATTESTOR_PK`; it does not yet gather
signatures from other attestors. The escrow enforces whatever quorum is
configured, so set `ATTESTOR` to that key's address alone (1 of 1) and leave
`ATTESTORS` unset until that collection exists.

**One server instance.** Rooms, the matchmaking queue, and every rate limit and
quota live in the server's memory, and its keys send transactions in nonce
order from one process. A second instance would split the rooms and the
queue, double every limit, and race the first for nonces. So it is one
instance by design: with Postgres, it takes a lock on the database at start
and a second server against the same database refuses to start. Scaling out
would mean moving rooms, queue and limits into shared storage first.

The VRF adapter has a fork test against the Base Sepolia coordinator
(`BASE_SEPOLIA_RPC_URL=… forge test --match-path test/fork/*`), the Across
router and receiver against the real SpokePools on Base, Arbitrum, Optimism and
Ethereum (`BASE_RPC_URL`, `ARBITRUM_RPC_URL`, `OPTIMISM_RPC_URL`, `MAINNET_RPC_URL`),
and `finalize` against Chainlink's sequencer uptime feed on Base, including the
grace period after its last outage (`BASE_RPC_URL`).
On testnet, a join from OP Sepolia was seated through Across's real pools, with our own
key as the relayer because Across's testnet relayers did not fill it;
[docs/ACROSS.md](docs/ACROSS.md) has the details. `npm run fork:base` runs the hub and
three spokes against Across's real pools, and `npm run dev:fork` a hub and one spoke with
mock pools; on either, open the client with `?chain=spoke` to stake from a spoke.
[docs/TESTNET.md](docs/TESTNET.md) walks through the testnet deployment, and
[docs/TODO.md](docs/TODO.md) lists what is still open.

## Tests

```bash
npm test                    # TypeScript: every package — includes chaos seeds
npm run typecheck           # whole monorepo, strict — including every test file
npm run sol:test            # Foundry: unit, fuzz, invariant
npm run sol:snapshot:check  # fail on gas drift against contracts/.gas-snapshot
npm run abis                # regenerate packages/contracts/src/abis/ after a contract change
npm run sim                 # bot matches under the current rules; fails if balance targets slip
npm run check:one-click     # one-click play end to end on a local Prague anvil (needs foundry)
```

CI (`.github/workflows/ci.yml`) runs all of the above, plus
`forge fmt --check`, a coverage report and Slither. The coverage job fails if any
contract that moves value has under 90% of its branches covered
(`scripts/coverage-gate.mjs` lists them). Slither fails only on findings
missing from `contracts/slither-baseline.json`, where every accepted finding has a
triage note. To add one, run Slither with `--json contracts/slither.json`, then
`node scripts/slither-baseline.mjs contracts/slither.json contracts/slither-baseline.json --update`,
and write the note.

The TypeScript and Solidity hashing implementations are pinned against each
other by frozen vectors in `packages/consensus/test/parity.test.ts` and
`contracts/test/unit/HashLib.t.sol`, so commitments, the rules hash and the
history root mean the same thing in both languages. Any on-chain verifier
depends on that, so those tests are the ones to watch.

The server is also tested under adversity: a seeded chaos suite plays real bot
clients over a simulated network that drops, stalls and resets connections
([docs/CHAOS_TESTING.md](docs/CHAOS_TESTING.md)), and a load generator opens
a thousand or more real WebSocket players against a running server
([docs/LOAD_TESTING.md](docs/LOAD_TESTING.md)).

## Match analyst

After a match ends, **Analyse match** asks the server for a written analysis:
a short narrative, three to six key moments, and advice for the player's seat.
Gemini gets the whole archived match in one prompt and answers in one
structured-output call, from a worker thread of its own, and every key
moment's round, seat, kind and target is checked against the round records
before anyone sees it — moments the history does not support are dropped and
counted. Clicking a moment rewinds the arena and plays that round again.
Design, trust boundaries and limits: [docs/ANALYST.md](docs/ANALYST.md).

```bash
GEMINI_API_KEY=… npm run dev --workspace @lms/server
```

Without a key the server runs as before and the panel says analysis is not
available. The analyst keeps to the Gemini free tier by default — 5 requests a
minute and 20 a day, enforced on the server. It sends the whole match in one
call, so that is about twenty analyses a day; set `ANALYST_RPM` and
`ANALYST_RPD` to your project's limits once billing is on. `.env.example` lists the other knobs: model, effort, per-wallet quota,
concurrency, daily budget and deadline.

test
