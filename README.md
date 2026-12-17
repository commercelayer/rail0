<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/rail0_payoff_white.svg">
  <img src="assets/rail0_payoff_black.svg" alt="rail0 — Permissionless stablecoin payments for commerce" width="420">
</picture>

A single immutable smart contract implementing the full **authorize → capture → refund**
lifecycle for stablecoin payments — no owner, no admin, no fees, no privileged operator.

[**rail0.xyz**](https://rail0.xyz) · [Clients](#clients) · [Protocol](#protocol) · [Examples](#examples) · [Development](#development)

---

_rail0_ is a peer-to-peer protocol: buyer (`payer`) and merchant (`payee`) transact directly, with no processor, gateway, or operator in between. The contract custodies nothing outside the active escrow window, takes no fee, and routes every captured token to the merchant in full. It is immutable and permissionless — anyone can deploy it, anyone can use it. Buyer-funded operations need a single off-chain signature (an **EIP-3009 `ReceiveWithAuthorization`**); the merchant submits the transaction and pays gas. No allowance, no separate intent typehash, no smart-account wallet, no bundler.

<br>
<br>

<div align="center">
  <img src="assets/rail0_protocol_desktop.svg" alt="rail0 protocol flow: the payer authorizes into the rail0 escrow, the payee captures, and refund / void / release return funds to the payer" width="760">
</div>

## At a glance

- **One immutable contract.** No owner, admin, pauser, or upgrade path. Code and token allowlist are fixed at deploy time.
- **No protocol fee.** Every captured token reaches the merchant in full; the contract routes nothing to anyone else.
- **One signature, no allowance.** Buyers sign an EIP-3009 `ReceiveWithAuthorization` off-chain; merchants submit and pay gas. No `approve`, no standing allowance for either party.
- **Card-network primitives on-chain.** `authorize → capture → refund`, plus `charge`, `void`, `release`, and a signal-only `dispute`.
- **Time-based recourse only.** `release` (after `authorizationExpiry`) and the merchant's discretionary `refund` are the only paths that return funds to the buyer; there is no arbitration layer.
- **Portable.** Runs on any EVM that compiles Solidity 0.8.39 with EIP-3009-capable tokens.

## Clients

The contract needs nothing but a wallet and an RPC — the [Examples](#examples) below call it with `cast`. For an application, the official clients wrap the full lifecycle through the rail0 gateway: payment records and webhooks off-chain, the EIP-3009 and transaction signing locally, and one vocabulary everywhere — `authorize → capture`, `charge`, `void`, `release`, `refund`, `dispute`. Every SDK is generated from the same gateway API schema, so they carry the same types and the same error codes; the CLI and the Agent Skill sit on top of the Go SDK.

| Client | Install | Source |
| --- | --- | --- |
| TypeScript SDK — `@commercelayer/rail0-sdk` (Node and browser, no node builtins) | `npm install @commercelayer/rail0-sdk` | [commercelayer/rail0-ts](https://github.com/commercelayer/rail0-ts) |
| Go SDK — `github.com/commercelayer/rail0-go` (Go ≥ 1.26) | `go get github.com/commercelayer/rail0-go` | [commercelayer/rail0-go](https://github.com/commercelayer/rail0-go) |
| Ruby SDK — `rail0-sdk` gem (`require "rail0"`) | `gem install rail0-sdk` | [commercelayer/rail0-ruby](https://github.com/commercelayer/rail0-ruby) |
| CLI — `rail0` (alias `r0`), a static binary built on the Go SDK | `curl -fsSL https://raw.githubusercontent.com/commercelayer/rail0-cli/main/install.sh \| sh` | [commercelayer/rail0-cli](https://github.com/commercelayer/rail0-cli) |
| Claude Agent Skill — `rail0-payments`, drives payments from an AI agent through the `rail0` CLI | `npx skills add commercelayer/rail0-skill` | [commercelayer/rail0-skill](https://github.com/commercelayer/rail0-skill) |

Each repository's README is the reference for that client; this page documents the contract they all settle on.

## Supported chains

_rail0_ has two hard requirements — any chain and token that meet them can run it:

- **EVM-compatible.** Solidity 0.8.39 must compile and execute on the chain, targeting
  the **Cancun** fork — the contract uses `MCOPY` and, for its reentrancy lock, EIP-1153
  transient storage (`TLOAD`/`TSTORE`). Both are pinned in `foundry.toml`
  (`evm_version = "cancun"`), so a chain that predates Cancun is not a supported target.
- **EIP-3009-capable tokens.** Each accepted token must expose `receiveWithAuthorization` (used by `authorize`, `charge`, and `refund` alike).

Beyond those, _rail0_ is **best on stablecoin-native chains with sub-second finality** — there the merchant pays gas in the asset being settled and checkout confirms instantly — but neither is required; on any other EVM chain gas is simply paid in that chain's native token.

### Testnets

| Chain     | Network  | Stablecoin(s) | Status   | HyperSync | Version | _rail0_ address |
|-----------|----------|---------------|----------|-----------|---------|-----------------|
| Arbitrum  | Sepolia  | USDC          | **Live** | yes       | 1.4.0   | [`0xE6E6…9B1c`](https://arbitrum-sepolia.blockscout.com/address/0xE6E694Dc786Dc8a43152a4547b56A2433e7e9B1c) |
| Arc       | Testnet  | USDC, EURC    | **Live** | yes       | 1.4.0   | [`0xE6E6…9B1c`](https://testnet.arcscan.app/address/0xE6E694Dc786Dc8a43152a4547b56A2433e7e9B1c) |
| Avalanche | Fuji     | USDC          | **Live** | yes       | 1.4.0   | [`0xE6E6…9B1c`](https://testnet.snowtrace.io/address/0xE6E694Dc786Dc8a43152a4547b56A2433e7e9B1c) |
| Base      | Sepolia  | USDC          | **Live** | yes       | 1.4.0   | [`0xE6E6…9B1c`](https://base-sepolia.blockscout.com/address/0xE6E694Dc786Dc8a43152a4547b56A2433e7e9B1c) |
| Celo      | Sepolia  | USDC, USD₮    | **Live** | **no**    | 1.3.0   | [`0x13a4…Ba1F`](https://celo-sepolia.blockscout.com/address/0x13a46eDDBE6105f5c055A2C8729b773C9C7BBa1F) |
| Ethereum  | Sepolia  | USDC, PYUSD   | **Live** | yes       | 1.4.0   | [`0x13a4…Ba1F`](https://eth-sepolia.blockscout.com/address/0x13a46eDDBE6105f5c055A2C8729b773C9C7BBa1F) |
| Monad     | Testnet  | USDC          | **Live** | yes       | 1.4.0   | [`0xE6E6…9B1c`](https://testnet.monadexplorer.com/address/0xE6E694Dc786Dc8a43152a4547b56A2433e7e9B1c) |
| Optimism  | Sepolia  | USDC          | **Live** | yes       | 1.4.0   | [`0xE6E6…9B1c`](https://testnet-explorer.optimism.io/address/0xE6E694Dc786Dc8a43152a4547b56A2433e7e9B1c) |
| Polygon   | Amoy     | USDC          | **Live** | yes       | 1.4.0   | [`0xE6E6…9B1c`](https://amoy.polygonscan.com/address/0xE6E694Dc786Dc8a43152a4547b56A2433e7e9B1c) |
| Sei       | Testnet  | USDC          | **Live** | yes       | 1.4.0   | [`0xE6E6…9B1c`](https://testnet.seistream.app/address/0xE6E694Dc786Dc8a43152a4547b56A2433e7e9B1c) |
| Sonic     | Testnet  | USDC          | **Live** | yes       | 1.4.0   | [`0xE6E6…9B1c`](https://testnet.sonicscan.org/address/0xE6E694Dc786Dc8a43152a4547b56A2433e7e9B1c) |
| Unichain  | Sepolia  | USDC          | **Live** | **no**    | 1.3.0   | [`0x13a4…Ba1F`](https://sepolia.uniscan.xyz/address/0x13a46eDDBE6105f5c055A2C8729b773C9C7BBa1F) |
| World Chain | Sepolia | USDC          | **Live** | **no**    | 1.3.0   | [`0x13a4…Ba1F`](https://sepolia.worldscan.org/address/0x13a46eDDBE6105f5c055A2C8729b773C9C7BBa1F) |
| Plasma    | Testnet  | USDT0         | Planned  | **no**    | —       | — |

### Mainnets

| Chain       | Network  | Stablecoin(s) | Status            | HyperSync | Version | _rail0_ address |
|-------------|----------|---------------|-------------------|-----------|---------|-----------------|
| Arc         | Mainnet  | USDC, EURC    | **Live**          | yes       | 1.4.0   | [`0x13a4…Ba1F`](https://explorer.arc.io/address/0x13a46eDDBE6105f5c055A2C8729b773C9C7BBa1F) |
| Arbitrum    | Mainnet  | USDC          | Planned           | yes       | —       | — |
| Avalanche   | Mainnet  | USDC, EURC    | Planned           | yes       | —       | — |
| Base        | Mainnet  | USDC, EURC    | Planned           | yes       | —       | — |
| Celo        | Mainnet  | USDC, USD₮    | Planned           | yes       | —       | — |
| Ethereum    | Mainnet  | USDC, PYUSD   | Planned           | yes       | —       | — |
| Monad       | Mainnet  | USDC          | Planned           | yes       | —       | — |
| Optimism    | Mainnet  | USDC          | Planned           | yes       | —       | — |
| Polygon     | Mainnet  | USDC          | Planned           | yes       | —       | — |
| Sei         | Mainnet  | USDC          | Planned           | yes       | —       | — |
| Sonic       | Mainnet  | USDC          | Planned           | yes       | —       | — |
| Unichain    | Mainnet  | USDC          | Planned           | yes       | —       | — |
| World Chain | Mainnet  | USDC, EURC    | Planned           | yes       | —       | — |
| Tempo       | —        | TIP-20        | Awaiting EIP-3009 | yes       | —       | — |

**Arc mainnet (5042) is the first mainnet deployment**, and rail0's production chain:
RAIL0 1.4.0 at `0x13a46eDDBE6105f5c055A2C8729b773C9C7BBa1F`, deployed 2026-11-05 in block
29655929 (tx `0x9d948ab0…e93b493b4`). It accepts USDC (`0x3600…0000`, the ERC-20 interface of
Arc's native gas coin) and EURC (`0xbEf5…21c1`). It was built from the `v1.4.0` tag with solc
0.8.31, the same bytecode as the testnet 1.4.0 deployments (immutables aside), so it verifies
with those settings. The address is the 1.3.0 one on the testnets because the deployer was at
nonce 0 on this chain, as on Ethereum Sepolia: the address alone is no proof of the code, and
`VERSION()` is.

Tempo is the one entry whose status is not about scheduling: TIP-20 does not
implement EIP-3009, so _rail0_ cannot run there at all until that changes.

**USDT0 does implement EIP-3009**, so it needs no contract change — only a deployment whose
allowlist names it. Verified on-chain on Arbitrum (`0xFd086bC7CD5C481DCC9C85ebE478A1C0b69FCbb9`)
and Plasma (`0xB8CE59FC3717ada4C02eaDF9682A9e934F625ebb`): the standard
`ReceiveWithAuthorization` typehash, `receiveWithAuthorization(…, v, r, s)` enforcing
`to == msg.sender`, 6 decimals, and an EIP-712 domain with **name = the token's `name()`** —
`USD₮0` on Arbitrum, `USDT0` on Plasma, so check it per chain — and **version `"1"`** (USDC and
EURC use `"2"`). It has no ERC-2612 `permit`. Legacy USDT (Ethereum `0xdAC1…1ec7`) has neither,
and _rail0_ cannot use it.

Integrators should pin the _rail0_ address per chain and not assume cross-deployment compatibility.
Note the **version column**: the EIP-712 domain binds it, so a payment signed against one version
does not verify against another, and a gateway that builds the domain from one global version can
only serve chains that agree on it.

**The HyperSync column is about tooling, not about _rail0_.** The contract is indifferent to how it
is indexed; the *reference* indexer reads exclusively through
[HyperSync](https://docs.envio.dev/docs/HyperSync/hypersync-supported-networks), so a chain without
it can carry the contract and still not be served by the reference gateway. Every value above was
checked by querying that chain's own HyperSync endpoint, not read off a list.

That is exactly the case of **Celo Sepolia**, and the reason is worth recording because it is not the
obvious one: its tokens *do* implement EIP-3009 (verified on-chain against the deployment's own
allowlist) — the blocker is purely indexing. **Plasma's testnet** has the same gap, and so do
**Unichain Sepolia** and **World Chain Sepolia** — which is why both are listed Live above with
HyperSync `no`: the contract is deployed and verified on each, and the reference indexer cannot
watch either.

The pattern is worth naming, because it caught us twice: HyperSync serves several of these chains'
MAINNETS and not their testnets. Measured 2026-08-28 — `https://<chainId>.hypersync.xyz/height`
answers 200 for Unichain (130) and World Chain (480) and fails to connect for Unichain Sepolia
(1301) and World Chain Sepolia (4801), in the same request loop. So the gap is testnet-only: easy to
assume away in either direction. Any of them is liftable without touching the contract, by indexing
that chain another way.

**Every mainnet above is HyperSync-covered**, Celo, Unichain and World Chain included — checked the
same way, one request per chain id. Which is why the mainnet column reads `yes` throughout and the
`no`s are all testnets. Their tokens were checked too: USDC on each carries the three canonical
EIP-3009 typehashes with a matching EIP-712 domain, EURC where the table names it, and Celo's USD₮
carries them as well (with no `version()` getter, so a client has to be told its domain version
rather than reading it).

Being indexable is not being ready, though, and for two of them finality is the reason: Unichain
mainnet reaches `safe` in 5m08s and World Chain in 2m40s, against roughly 2 minutes on Base and
Optimism and effectively zero on Arc, Sei, Sonic, Monad and Avalanche. `Planned` here means the
contract can run there, not that a checkout on it would feel like one.

## Protocol

A payment moves through two sequential time windows defined by the configuration the buyer and merchant agree on up front. It is opened with either `authorize` (escrow funds for later capture) or `charge` (pay through immediately, no hold) — the buyer signs the intent off-chain and the merchant submits.

- Until **`authorizationExpiry`**, the merchant can `capture` the escrowed funds — partially or in full, across one or more calls — or, while nothing has been captured yet, `void` the hold and return it to the buyer.
- After **`authorizationExpiry`**, either the payer or the payee may submit `release` to return the remaining escrow to the buyer.
- Until **`refundExpiry`**, the merchant can `refund` any captured portion back to the buyer.
- While the refund window is open, the buyer can raise a `dispute` against captured funds — a signal-only open/close record that moves no money.

The expiries must satisfy `refundExpiry − authorizationExpiry ≥ MIN_REFUND_WINDOW` (1 day), so every payment keeps a usable refund/dispute window. The window for opening the payment is bounded by `authorizationExpiry` itself — _rail0_ pins the buyer's EIP-3009 `validBefore` to that timestamp at submission, so one field controls both the submission deadline and (for `authorize`) the merchant's capture window. Every fund-moving operation is merchant-submitted, with one exception: `release`, which either the payer or the payee may submit. The buyer's `dispute` / `closeDispute` signal is payer-submitted.

### Lifecycle

#### Authorize

```solidity
function authorize(bytes32 paymentId, Payment calldata p, uint8 v, bytes32 r, bytes32 s) external;
```

Buyer escrows `p.amount` of the stablecoin in the contract, holding it for the merchant to capture later.

The buyer signs an **EIP-3009 `ReceiveWithAuthorization`** over the token's domain with `from = p.payer`, `to = address(rail0)`, `value = p.amount`, `validAfter = 0`, `validBefore = p.authorizationExpiry`, and `nonce = keccak256(_AUTHORIZE_NONCE_PREFIX, paymentId, configHash)`. The merchant submits. The contract validates the config (expiries in order, at least `MIN_REFUND_WINDOW` apart, and not in the past, addresses non-zero, payer and payee distinct, token allowlisted), records the payment state, then calls `token.receiveWithAuthorization(...)` with the deterministic nonce and pinned validity window. The receive variant matters: the token enforces `msg.sender == to`, so the buyer's signature is spendable only through _rail0_ — lifted from the mempool, it is worthless to anyone else. The token's own EIP-712 check verifies the signature; if any Payment term was tampered, the recovered signer won't match `p.payer` and the token reverts. The deterministic nonce is what binds the buyer's signature to the exact terms — no separate intent typehash needed. Once authorized, the merchant may `capture` (one or more times, up to `p.amount`) before `authorizationExpiry`, or `void` the hold — but only while nothing has been captured yet; otherwise `release` opens after `authorizationExpiry`.

#### Charge

```solidity
function charge(bytes32 paymentId, Payment calldata p, uint8 v, bytes32 r, bytes32 s) external;
```

Buyer authorizes and pays through in a single call — no escrow hold.

Same EIP-3009 pattern as `authorize` (including `validAfter = 0` and `validBefore = p.authorizationExpiry`), but the nonce is derived with `_CHARGE_NONCE_PREFIX`. An authorize-signature cannot be reused for `charge` (and vice versa) because the derived nonces differ. Here `authorizationExpiry` doubles only as the submission deadline — there is no escrow window. Instead of leaving funds in the contract, `charge` immediately transfers `p.amount` to `payee`. State is recorded with `capturableAmount = 0` and `refundableAmount = p.amount`, so refunds remain available until `refundExpiry`. Use this when there is nothing to capture later — digital goods, instant services, etc.

#### Capture

```solidity
function capture(bytes32 paymentId, Payment calldata p, uint256 amount) external;
```

Merchant pulls funds from escrow into their wallet.

Only `p.payee` may call. Must run before `p.authorizationExpiry`, with `0 < amount ≤ capturableAmount`. State updates atomically: `capturableAmount -= amount`, `refundableAmount += amount`, so refunds remain available against the captured slice until `refundExpiry`. The captured `amount` is sent to `payee` in full via a single ERC-20 `transfer`. Captures may be partial and repeated up to `p.amount`.

#### Void

```solidity
function void(bytes32 paymentId, Payment calldata p) external;
```

Merchant cancels the authorization, returning all currently-escrowed funds to the buyer.

Only `p.payee` may call, and only while the authorization is fully intact — **no amount has been captured yet** (`capturableAmount == p.amount`). There is no deadline within that constraint. The entire escrow is sent back to the buyer in a single `transfer` call, and `capturableAmount` is zeroed. Once any (even partial) capture has occurred, void reverts `AlreadyCaptured` — a partly-captured authorization can no longer be cancelled, and the buyer recovers the uncaptured remainder via `release` after `authorizationExpiry` instead. `void` reverts `NothingToVoid` when there is no escrow at all. Typical use: payment rejected, fraud detected, or fulfillment canceled before any capture happened.

#### Release

```solidity
function release(bytes32 paymentId, Payment calldata p) external;
```

Buyer's safety net — return escrowed funds to the buyer if the merchant never captured.

**Only the payer or the payee may call** — funds always go to `p.payer` regardless of which submits, so there is no theft potential. Only callable after `block.timestamp >= p.authorizationExpiry`. Returns the full remaining `capturableAmount` (all-or-nothing) and zeroes that slot. This is the buyer's only on-chain recourse if the merchant disappears — _rail0_ has no arbitration layer, so setting a sensible `authorizationExpiry` matters: it is the timestamp at which the merchant's right to capture ends and the buyer's right to recover begins.

#### Refund

```solidity
function refund(bytes32 paymentId, Payment calldata p, uint256 amount, uint8 v, bytes32 r, bytes32 s) external;
```

Merchant reverses a prior capture, sending `amount` of the stablecoin back to the buyer.

Captured funds live in the merchant's wallet (not the contract), so `refund` pulls them back using the **same EIP-3009 pattern as `authorize`/`charge`** — symmetric, no allowance. The merchant (`p.payee`) signs an EIP-3009 `ReceiveWithAuthorization` with `from = p.payee`, `to = address(rail0)`, `value = amount`, `validAfter = 0`, `validBefore = p.refundExpiry`, and `nonce = keccak256(_REFUND_NONCE_PREFIX, paymentId, configHash, capturableAmount, refundableAmount)`. **Only `p.payee`** may submit. The contract checks the caller, that the payment exists, that `block.timestamp < p.refundExpiry` and `0 < amount ≤ refundableAmount`, decrements `refundableAmount -= amount`, then calls `token.receiveWithAuthorization(...)` to pull funds from the merchant into _rail0_ and immediately forwards them to `p.payer`.

The refund nonce encodes **both current balances** — `capturableAmount` and `refundableAmount` — so each partial refund has a unique, deterministic nonce. The pair determines how much of the payment has left the two live buckets, and that quantity never falls: a capture moves value *between* them and leaves it unchanged, while every refund raises it. So no two refunds of a payment can derive the same nonce. A stale signature (made against earlier balances) produces a different nonce than the one the merchant signed — the token recovers a mismatched signer and reverts. Use `refundNonce(paymentId, configHash, capturableAmount, refundableAmount)` to compute it off-chain.

Encoding `refundableAmount` alone was **not** sufficient, and this is worth knowing if you have integrated against an earlier version: that balance is not monotonic — a capture raises it — so a capture between two refunds could put it back to a value already used. The nonce then repeated, the token rejected it as spent, and with the escrow exhausted the payee had no way to move the balance to a fresh value. The residual became permanently non-refundable.

#### Dispute / Close dispute

```solidity
function dispute(bytes32 paymentId, Payment calldata p, bytes32 reason) external;
function closeDispute(bytes32 paymentId, Payment calldata p, bytes32 reason) external;
```

Buyer-driven dispute signal with an on-chain open/close lifecycle. **It has no fund effect** — opening or closing a dispute never moves, blocks, or escrows anything. It is a permanent, censorship-resistant on-chain record that the buyer is contesting a payment; off-chain systems react to it, typically by issuing a `refund`. These are the only payer-only entrypoints — plain calls authenticated by `msg.sender`, and because they make no external calls they are **not** `nonReentrant`.

`dispute` opens a dispute. **Only the payer** may call, only while `block.timestamp < p.refundExpiry`, and only on funds the merchant actually holds (`refundableAmount > 0`; a pure uncaptured authorization is cancelled via `void`, never disputed — `NothingToDispute` otherwise). Reverts `AlreadyDisputed` if one is already open. Sets `disputed = true` and emits `PaymentDisputed(paymentId, payer, payee, reason)`. `reason` is a caller-supplied `bytes32` code whose meaning lives off-chain.

`closeDispute` withdraws an open dispute. **Only the payer** may call — the merchant cannot dismiss a buyer's dispute; its only way to close one is a **full `refund`** (bringing `refundableAmount` to 0), which auto-closes the dispute and emits `DisputeClosed(..., closedBy = payee, REASON_FULL_REFUND)`. A manual withdrawal has no window restriction and emits `DisputeClosed(..., closedBy = payer, reason)`. Reopening within the refund window is allowed; each open and close emits its event.

A dispute opened but never resolved before `refundExpiry` stays `disputed == true` permanently — like every time bound in _rail0_, `refundExpiry` is a guard, not a state transition. Off-chain systems read `disputed && now ≥ refundExpiry` to interpret it as "contested, never resolved on-chain within the window."

**Past `refundExpiry` the two parties no longer hold the same options.** `closeDispute` has no window, so the payer can always withdraw. The merchant's only close path is the full-refund auto-close, which lives inside `refund` and dies with it at `refundExpiry`. So a dispute opened in the last moments of the window — even one the merchant would gladly refund — can from then on be cleared **only by the buyer**. This is an accepted property, not an oversight; see the Security model note below.

### The `Payment` struct

A payment's terms are committed at authorization time and immutable thereafter. The struct is passed in calldata on every call and verified against a stored hash.

| Field                  | Type      | Meaning                                                          |
|------------------------|-----------|------------------------------------------------------------------|
| `payer`                | `address` | Buyer. Source of escrowed funds; signer of the EIP-3009 authorization. |
| `payee`                | `address` | Merchant. Submits `authorize` / `charge`, then `capture`, `void`, `refund` (and may submit `release`). Recipient of captured funds. |
| `token`                | `address` | ERC-20 stablecoin. Must be in the deployment's allowlist.        |
| `amount`               | `uint120` | Exact amount the buyer commits to pay; signed as the EIP-3009 `value`. |
| `authorizationExpiry`  | `uint48`  | Cutoff for `capture`; `release` opens after this timestamp.      |
| `refundExpiry`         | `uint48`  | Cutoff for `refund`.                                             |

### State model

Per `paymentId`, the contract keeps two storage entries:

- `_state[paymentId]` — a packed slot containing `exists`, `capturableAmount`, `refundableAmount`, and `disputed`. Once `exists` is set it never resets, preventing payment-ID reuse.
- `_configHash[paymentId]` — the EIP-712 digest of the `Payment` struct, set on first call and never mutated.

`capturableAmount` is funds **held in escrow** by the contract. `refundableAmount` is funds **already paid to the merchant** that are still reversible. `capture` moves money from the first bucket to the second (and out to the merchant); `refund` drains the second. `disputed` is a buyer-controlled signal flag with no fund effect. All four fields pack into a single 256-bit slot, so the flag adds no extra storage cost.

### Token allowlist

Each deployment is constructed with a fixed list of accepted ERC-20 token addresses. `authorize`/`charge` revert with `TokenNotAccepted` if `p.token` is not in the allowlist. The allowlist is set in the constructor and **cannot be modified afterward** — adding a new stablecoin requires a new deployment.

A `TokenAccepted(address indexed token)` event is emitted from the constructor for each entry, so an indexer can reconstruct the allowlist from the deployment transaction's logs. `isAcceptedToken(address)` is a public view for the single-token query, and `acceptedTokens()` returns the full allowlist in constructor order for enumeration (e.g. off-chain config sync).

- One deployment per `(chain, set of accepted tokens)`. A single deployment can accept multiple stablecoins (e.g. USDC + EURC) if listed at construction.
- The contract is versioned (`VERSION` constant, also in the EIP-712 domain); bumping it invalidates prior signatures, so version changes also require a new deployment.

### Config commitment (EIP-712)

The `Payment` struct is hashed with EIP-712 typed-data encoding using the domain `EIP712Domain(name="RAIL0", version=VERSION, chainId, verifyingContract)` — `version` is the contract's `VERSION` constant (`"1.4.0"` today), so it moves with every release. The digest is stored at `_configHash[paymentId]` on first call (`authorize`/`charge`) and re-checked on every subsequent call via `_loadAndVerify`. Tampering with any field causes a `PaymentMismatch` revert.

Buyer-initiated operations don't introduce a separate _rail0_-domain signing typehash. Instead, _rail0_ derives a deterministic EIP-3009 nonce from the operation context:

```solidity
authorizeNonce = keccak256(keccak256("RAIL0.AUTHORIZE"), paymentId, configHash)
chargeNonce    = keccak256(keccak256("RAIL0.CHARGE"),    paymentId, configHash)
```

The buyer signs the token's standard `ReceiveWithAuthorization` digest with this nonce; _rail0_ recomputes the nonce from the supplied Payment and calls the token. Tamper with any field and the recomputed nonce differs, the recovered signer differs from `p.payer`, and the token reverts. The `configHash` inside the nonce provides the same term-binding an EIP-712 intent typehash would, without needing one. Distinct prefixes ensure an authorize-signature can't be reused for charge.

The domain separator is cached at construction and rebuilt automatically if `block.chainid` changes (chain-fork safety). Helpers exposed to off-chain signers:

- `DOMAIN_SEPARATOR()` — current EIP-712 domain separator (for `Payment` hashing; the buyer signs over the _token's_ domain).
- `hashPayment(p)` — Payment digest (also stored on-chain as configHash).
- `authorizeNonce(paymentId, configHash)` / `chargeNonce(paymentId, configHash)` — EIP-3009 nonces for `authorize` / `charge`.
- `refundNonce(paymentId, configHash, capturableAmount, refundableAmount)` — EIP-3009 nonce for `refund`; encodes BOTH current balances, so each partial refund has a distinct, replay-proof nonce. Both are needed: `refundableAmount` alone is not monotonic (a capture raises it), so it could revisit a value already spent.

### Allowance requirements

_rail0_ does not custody anything outside the active escrow window, and **no allowance grant ever happens for either party** — every wallet-to-contract movement uses an EIP-3009 signature:

- **Buyer.** `receiveWithAuthorization` moves funds from the buyer's wallet to _rail0_ atomically based on the signature alone (for `authorize` / `charge`). The buyer never calls `approve` and broadcasts no transaction to fund a payment — they only sign. (They may optionally broadcast `release` after `authorizationExpiry`.)
- **Merchant.** Captured funds live in the merchant's wallet; `refund` pulls them back via `receiveWithAuthorization` against a signature the merchant produces off-chain. Nothing is required for `capture` / `void` / `release` (those distribute funds _rail0_ already holds).

### Events

Every lifecycle event — fund-moving and dispute alike — indexes `paymentId`, `payer`, and `payee`, so indexers can filter by any party without a separate join:

```solidity
event TokenAccepted(address indexed token);

event PaymentAuthorized(bytes32 indexed paymentId, address indexed payer, address indexed payee, Payment payment);
event PaymentCharged   (bytes32 indexed paymentId, address indexed payer, address indexed payee, Payment payment);
// The four fund-moving events carry the delta (`amount`) AND the escrow balances
// as they stand AFTER the operation, so each event is self-sufficient: an indexer
// reads the balance instead of folding every prior event over its own database —
// a fold that silently misreports a partial capture as full whenever the event
// stream has a gap. Free to emit: the values are already in memory for the state
// write, so only the log payload grows (~0.3% of a capture).
event PaymentCaptured  (bytes32 indexed paymentId, address indexed payer, address indexed payee, uint256 amount, uint120 capturableAmount, uint120 refundableAmount);
event PaymentVoided    (bytes32 indexed paymentId, address indexed payer, address indexed payee, uint256 amount, uint120 capturableAmount, uint120 refundableAmount);
event PaymentReleased  (bytes32 indexed paymentId, address indexed payer, address indexed payee, uint256 amount, uint120 capturableAmount, uint120 refundableAmount);
event PaymentRefunded  (bytes32 indexed paymentId, address indexed payer, address indexed payee, uint256 amount, uint120 capturableAmount, uint120 refundableAmount);

// Dispute signal — no fund effect. `reason` is a caller-supplied bytes32 code (meaning off-chain).
event PaymentDisputed  (bytes32 indexed paymentId, address indexed payer, address indexed payee, bytes32 reason);
event DisputeClosed    (bytes32 indexed paymentId, address indexed payer, address indexed payee, address closedBy, bytes32 reason);
```

`DisputeClosed` records the actor in `closedBy` — the payer on a manual withdrawal, or the refund submitter (payee) on a full-refund auto-close; in the latter case `reason` is the reserved constant `REASON_FULL_REFUND` (`keccak256("rail0.dispute.full_refund")`). To correlate token transfers with a `paymentId`, indexers join the token's `Transfer` events with _rail0_'s lifecycle events on transaction hash and log ordering.

### Errors

| Error                       | Cause                                                              |
|-----------------------------|--------------------------------------------------------------------|
| `NotPayee`                  | Caller is not the merchant on `authorize`/`charge`/`capture`/`void`/`refund`. |
| `NotPayer`                  | Caller is not the buyer on `dispute`/`closeDispute`.              |
| `NotPayerOrPayee`           | `release` caller is neither the payer nor the payee.              |
| `PaymentAlreadyExists`      | `paymentId` was already used.                                      |
| `PaymentNotFound`           | `paymentId` has no state.                                          |
| `PaymentMismatch`           | The `Payment` struct passed in does not match the stored hash.     |
| `InvalidAmount`             | `p.amount == 0`.                                                   |
| `InvalidExpiries`           | Expiries are zero, out of order, or less than `MIN_REFUND_WINDOW` (1 day) apart. |
| `AuthorizationExpired`      | `timestamp >= authorizationExpiry`; `authorize`/`charge`/`capture`.|
| `AuthorizationNotExpired`   | `release` called before `authorizationExpiry`.                     |
| `RefundExpired`             | `block.timestamp >= p.refundExpiry` at `refund` or `dispute`.      |
| `ZeroAddress`               | `payer`, `payee`, or `token` is the zero address.                  |
| `SelfPayment`               | `payer == payee` — a payment can't be sent from an address to itself. |
| `InvalidCaptureAmount`      | `amount == 0` or `amount > capturableAmount`.                      |
| `InvalidRefundAmount`       | `amount == 0` or `amount > refundableAmount`.                      |
| `NothingToVoid`             | `void` called with `capturableAmount == 0`.                        |
| `AlreadyCaptured`           | `void` called after any (even partial) capture (`capturableAmount != p.amount`). |
| `NothingToRelease`          | `release` called with `capturableAmount == 0`.                     |
| `NothingToDispute`          | `dispute` called with `refundableAmount == 0`.                     |
| `AlreadyDisputed`           | `dispute` called while a dispute is already open.                 |
| `NotDisputed`               | `closeDispute` called with no open dispute.                        |
| `TokenNotAccepted`          | `p.token` is not in the deployment's allowlist.                    |
| `DuplicateToken`            | Constructor `acceptedTokens` contained the same address twice.     |
| `TransferFailed`            | A token `transfer` returned `false` or reverted.                   |
| `Reentrancy`                | A nested call attempted to reenter a guarded entrypoint.           |

### Security model

- **No privileged roles.** No owner, pauser, or upgrade path. Contract code and token allowlist are fixed at deploy time.
- **Curated trust boundary.** The deployer chooses which tokens _rail0_ processes. Including a hostile or non-standard ERC-20 is the deployer's risk to manage — the contract trusts allowlisted tokens to behave like standard ERC-20s.
- **Reentrancy guard.** Every entrypoint that makes an external token call (`authorize`, `charge`, `capture`, `void`, `release`, `refund`) is `nonReentrant`. `dispute`/`closeDispute` make no external calls and hold no guard by design — the only fund-moving dispute path is the full-refund auto-close, which executes inside `refund`'s effects phase, already under its guard and ahead of any transfer.
- **Checks-Effects-Interactions.** All state mutations occur before external transfers; even if the reentrancy guard were bypassed (it can't be), CEI ordering already prevents same-payment double-spending.
- **SafeERC20-style transfers.** `_safeTransfer` accepts both bool-returning and non-returning ERC-20s and reverts with `TransferFailed` on any failure (compatible with USDT-mainnet-style tokens). Inbound pulls use EIP-3009, which revert token-side on an invalid signature.
- **Mempool front-running.** Every signature-funded operation uses `receiveWithAuthorization`, never `transferWithAuthorization`. The receive variant requires `msg.sender == to`, and every signature names _rail0_ as `to` — so a signature lifted from a pending transaction cannot be submitted straight to the token. With the transfer variant an attacker could do exactly that, landing the buyer's funds at the contract with no payment state and no payout path (see #35).
- **Frozen-merchant escape hatch.** If the merchant is frozen by the token issuer (e.g. USDC blacklist) after authorization, `capture` reverts, but the buyer's escrow is not stuck: `void` (by the merchant, only while nothing has been captured) and `release` (after `authorizationExpiry`, by payer or payee) send funds directly to the buyer — `release` covers the partly-captured case where `void` is no longer available.
- **Frozen-buyer escrow lock — accepted risk.** The mirror of the case above has **no** escape hatch. Every buyer-bound payout is a transfer to `payer` with no alternate recipient, so if the token issuer freezes the *buyer* after authorization, `void` and `release` both revert inside the transfer. While `authorizationExpiry` has not passed the funds can still move — `capture` settles to the (unfrozen) merchant — but once it passes, `capture` is closed too and the escrow has no on-chain path out at all. There is no admin, sweep or reassignment function by design, so this is permanent. The only mitigation is timing: capture within the authorization window. Pinned by `test_FrozenBuyer_EscrowIsStuckAfterExpiry`, so the behaviour cannot change silently.
- **Partial-capture escrow freeze — accepted trade-off.** After _any_ partial capture the uncaptured remainder cannot be returned before `authorizationExpiry`, even when both parties want it returned. The three paths are each closed for their own reason: `void` requires the escrow fully intact (`AlreadyCaptured`), `release` requires expiry (`AuthorizationNotExpired`), and `refund` can only draw on the refundable bucket the capture created — never on the escrow. So a 100-unit authorization with 40 captured leaves the buyer's 60 held until the window ends, with no on-chain way to hand it back early. Note the lever this gives the merchant: capturing **one base unit** is enough to disable `void` and pin the escrow for the whole window, at the cost of settling that one unit. Accepted rather than fixed because the freeze is time-bound, not permanent — `release` opens at expiry and returns the remainder to the buyer, so no funds are lost, only immobilized — and because the alternatives (a partial `void`, or a consensual early-release path needing both signatures) each add a fund-moving entrypoint to a contract whose surface is deliberately small. The mitigation is choosing `authorizationExpiry` to match the fulfilment window rather than the maximum the protocol allows. Pinned by `test_PartialCapture_FreezesTheRemainderUntilExpiry`, which asserts both guards together and the exit at expiry, so the behaviour cannot change silently.
- **Merchant refund-window exposure.** `refundExpiry` has no upper bound and is the `validBefore` pinned into the merchant's refund signature — a signed-but-unsubmitted refund stays valid until that deadline. No standing allowance is held (refunds use a per-refund signature). Best practice is bounded refund windows aligned with consumer-protection requirements (typically 14–30 days), not far-future `refundExpiry`.
- **Caller-supplied `paymentId`.** The contract enforces uniqueness (`PaymentAlreadyExists`) but does not generate IDs. Use a collision-resistant scheme (UUID, `keccak256(payer, payee, nonce)`, etc.).
- **Disputes are signal, not arbitration.** The protocol has no arbitration layer: the only on-chain mechanisms that move funds back to the buyer are `release` (uncaptured escrow, after `authorizationExpiry`) and the merchant's discretionary `refund`. The `dispute` lifecycle adds a censorship-resistant record with **no fund effect**. Because a dispute carries no financial payoff, friendly-fraud abuse is structurally neutralized on-chain; detection and reaction belong off-chain.
- **A dispute opened at the edge of the window is buyer-closable only — accepted.** `dispute` is allowed right up to `refundExpiry`, and the merchant's only way to clear the flag is the full-refund auto-close inside `refund`, which is itself gated on `refundExpiry` (`test_Refund_RevertsAtRefundExpiry`). Open a dispute in the final block of the window and from the next one the merchant has **no on-chain action that closes it**: `closeDispute` is payer-only, deliberately and without a window, because withdrawing is always benign (`test_CloseDispute_AllowedAfterRefundExpiry`). No funds are affected — the flag never had a fund effect — but every off-chain reader shows a permanently contested payment and only the buyer can change that. Accepted rather than fixed because both alternatives are worse: requiring a minimum gap before `refundExpiry` would withdraw the buyer's protection exactly late in the window, which is when a buyer is most likely to notice a problem, and letting a refund close a dispute after `refundExpiry` would mean a fund-moving path outliving its own deadline. The mitigation is the same one that serves the refund window generally — react to `PaymentDisputed` well before the deadline rather than at it.
- **Test coverage.** A comprehensive Foundry suite (`contracts/test/RAIL0.t.sol`) covers the full lifecycle, allowlist construction, every revert path (incl. `AlreadyCaptured` on `void` after a capture), submitter-authorization gates, the dispute open/close lifecycle, EIP-712 hashing determinism, EIP-3009 nonce derivation and signature verification, `_safeTransfer` failure handling, boundary conditions, and reentrancy attempts via a malicious mock token. **No external audit has been completed yet — formal audits are underway and reports will be published once available.**

### Limits

- Per-payment amounts are capped at `type(uint120).max` (≈ 1.3 × 10³⁰ at 6 decimals — effectively unbounded for stablecoins).
- An authorization cannot be topped up or extended; needing more requires a new `paymentId`.
- `release` and `void` are all-or-nothing — they always return the entire remaining `capturableAmount`.
- `paymentId` slots are never deleted; reusing an ID always reverts. State grows monotonically (~64 bytes per payment); the contract is immutable, so it assumes its host chain prices state acceptably.
- The token allowlist is fixed at deployment; new stablecoins require a new deployment.

### Considered for a future version

Ideas evaluated and deliberately left out of the current contract, recorded so the next version
starts from the analysis rather than from scratch.

- **`multicall` — several operations in one transaction** (#107). A standard
  `multicall(bytes[] calls)` that `delegatecall`s each entry point in turn: atomic (one failure
  reverts the batch with the inner custom error), `msg.sender` preserved so the `NotPayee` /
  `NotPayer` gates hold, no new fund-moving path, ~400 bytes of bytecode. The contract is already
  compatible: the reentrancy lock releases at the end of each guarded call, so two guarded calls
  can share a transaction (`test_Reentrancy_TwoGuardedCallsInOneTransaction`); `multicall` itself
  must not be `nonReentrant`, and no function is `payable`, so `msg.value` reuse cannot arise. Uses
  beyond settlement batching: capturing several payments at once, authorize + capture of the same
  payment in one transaction, or any client composing operations atomically.
  *Why not now:* it saves the 21k base fee per extra operation, which on Arc (gas paid in USDC,
  20 gwei base fee) is about 0.0004 USDC — cents for a whole settlement run — while the off-chain
  half is the larger one: one transaction hash would cover several payments, so the reference
  gateway's sync (one row per transaction hash), its prepare/broadcast path and the SDKs would
  all need batch support. *Revisit* for a merchant settling at high volume on a chain where gas is
  expensive, or if another use needs atomic composition.

## Examples

End-to-end `cast` recipes. Examples use `--private-key` for readability — in production prefer `cast wallet import <name>` once, then `--account <name>` (never put long-lived keys on the command line).

### Setup

```sh
export RPC=https://rpc.example.network
export RAIL0=0x...                  # the _rail0_ deployment
export TOKEN=0x...                  # an accepted stablecoin
export PAYER=0x...                  # buyer wallet
export PAYEE=0x...                  # merchant wallet
export PAYER_KEY=0x...              # buyer signing key (signs EIP-3009 off-chain)
export PAYEE_KEY=0x...              # merchant signing key (submits txs)

export AMOUNT=100000000             # 100 USDC at 6 decimals
export AUTH_EXPIRY=1736294400       # authorize-by / capture-by deadline (Unix seconds)
export REFUND_EXPIRY=1738972800     # refund-by deadline (Unix seconds)

# (payer, payee, token, amount, authorizationExpiry, refundExpiry)
export PAYMENT="($PAYER,$PAYEE,$TOKEN,$AMOUNT,$AUTH_EXPIRY,$REFUND_EXPIRY)"
export PAYMENT_TYPE='(address,address,address,uint120,uint48,uint48)'
export PAYMENT_ID=$(cast keccak "payment-12345")
```

### Authorize (buyer signs EIP-3009, merchant submits)

```sh
# 1. Compute the deterministic EIP-3009 nonce _rail0_ expects
CONFIG_HASH=$(cast call $RAIL0 "hashPayment($PAYMENT_TYPE)(bytes32)" "$PAYMENT" --rpc-url $RPC)
NONCE=$(cast call $RAIL0 "authorizeNonce(bytes32,bytes32)(bytes32)" $PAYMENT_ID $CONFIG_HASH --rpc-url $RPC)

# 2. Build the EIP-3009 ReceiveWithAuthorization digest (over the TOKEN's domain).
#    NOT TransferWithAuthorization: the typehashes are distinct even though the field
#    list is identical, and rail0 spends the signature via receiveWithAuthorization.
#    _rail0_ pins validAfter = 0 and validBefore = p.authorizationExpiry, so the 5th and
#    6th args below must be exactly 0 and $AUTH_EXPIRY. value = $AMOUNT (= p.amount).
TOKEN_DOMAIN=$(cast call $TOKEN "DOMAIN_SEPARATOR()(bytes32)" --rpc-url $RPC)
RWA_TYPEHASH=$(cast keccak \
  "ReceiveWithAuthorization(address from,address to,uint256 value,uint256 validAfter,uint256 validBefore,bytes32 nonce)")
STRUCT_HASH=$(cast keccak $(cast abi-encode \
  "f(bytes32,address,address,uint256,uint256,uint256,bytes32)" \
  $RWA_TYPEHASH $PAYER $RAIL0 $AMOUNT 0 $AUTH_EXPIRY $NONCE))
DIGEST=$(cast keccak 0x1901${TOKEN_DOMAIN:2}${STRUCT_HASH:2})

# 3. Buyer signs the raw digest; split into v, r, s
SIG=$(cast wallet sign --no-hash --private-key $PAYER_KEY $DIGEST)
R=0x${SIG:2:64}; S=0x${SIG:66:64}; V=0x${SIG:130:2}

# 4. Merchant submits and pays gas — amount lives inside $PAYMENT
cast send $RAIL0 "authorize(bytes32,$PAYMENT_TYPE,uint8,bytes32,bytes32)" \
  $PAYMENT_ID "$PAYMENT" $V $R $S \
  --rpc-url $RPC --private-key $PAYEE_KEY
```

In production, the buyer's wallet renders this as a standard EIP-3009 `ReceiveWithAuthorization` prompt and signs via `eth_signTypedData_v4`.

### Charge (one-shot pay-through)

Identical to Authorize but the buyer derives the nonce with `chargeNonce` (so an authorize-signature can't be repurposed for charge):

```sh
NONCE=$(cast call $RAIL0 "chargeNonce(bytes32,bytes32)(bytes32)" $PAYMENT_ID $CONFIG_HASH --rpc-url $RPC)

# Build digest with the new nonce, sign, split, then:
cast send $RAIL0 "charge(bytes32,$PAYMENT_TYPE,uint8,bytes32,bytes32)" \
  $PAYMENT_ID "$PAYMENT" $V $R $S \
  --rpc-url $RPC --private-key $PAYEE_KEY
```

### Capture (merchant)

```sh
# Full capture
cast send $RAIL0 "capture(bytes32,$PAYMENT_TYPE,uint256)" \
  $PAYMENT_ID "$PAYMENT" 100000000 \
  --rpc-url $RPC --private-key $PAYEE_KEY

# Partial capture (repeatable up to p.amount)
cast send $RAIL0 "capture(bytes32,$PAYMENT_TYPE,uint256)" \
  $PAYMENT_ID "$PAYMENT" 30000000 \
  --rpc-url $RPC --private-key $PAYEE_KEY
```

### Refund (merchant signs EIP-3009 and submits)

Pulls from the merchant's own wallet back to the buyer — no allowance, no `approve`.

```sh
# 1. Refund nonce for the CURRENT balances (here: nothing left in escrow, a full
#    50000000 refundable). Read them from getPaymentState — both go into the nonce.
NONCE=$(cast call $RAIL0 "refundNonce(bytes32,bytes32,uint120,uint120)(bytes32)" \
  $PAYMENT_ID $CONFIG_HASH 0 50000000 --rpc-url $RPC)

# 2. EIP-3009 digest over the TOKEN's domain. value = 50000000, validAfter = 0,
#    validBefore = $REFUND_EXPIRY.
STRUCT_HASH=$(cast keccak $(cast abi-encode \
  "f(bytes32,address,address,uint256,uint256,uint256,bytes32)" \
  $RWA_TYPEHASH $PAYEE $RAIL0 50000000 0 $REFUND_EXPIRY $NONCE))
DIGEST=$(cast keccak 0x1901${TOKEN_DOMAIN:2}${STRUCT_HASH:2})

# 3. Merchant signs; split into v, r, s
SIG=$(cast wallet sign --no-hash --private-key $PAYEE_KEY $DIGEST)
R=0x${SIG:2:64}; S=0x${SIG:66:64}; V=0x${SIG:130:2}

# 4. Merchant submits — funds always reach $PAYER
cast send $RAIL0 "refund(bytes32,$PAYMENT_TYPE,uint256,uint8,bytes32,bytes32)" \
  $PAYMENT_ID "$PAYMENT" 50000000 $V $R $S \
  --rpc-url $RPC --private-key $PAYEE_KEY
```

### Void / Release

```sh
# Void — merchant returns the full escrow to the buyer; allowed only while nothing has been captured yet (else reverts AlreadyCaptured — use release instead)
cast send $RAIL0 "void(bytes32,$PAYMENT_TYPE)" \
  $PAYMENT_ID "$PAYMENT" --rpc-url $RPC --private-key $PAYEE_KEY

# Release — after authorizationExpiry, payer or payee returns escrow to $PAYER
cast send $RAIL0 "release(bytes32,$PAYMENT_TYPE)" \
  $PAYMENT_ID "$PAYMENT" --rpc-url $RPC --private-key $PAYER_KEY
```

### Reading state

```sh
# Payment state: (bool exists, uint120 capturable, uint120 refundable, bool disputed)
cast call $RAIL0 "getPaymentState(bytes32)((bool,uint120,uint120,bool))" $PAYMENT_ID --rpc-url $RPC

# Stored config hash
cast call $RAIL0 "getConfigHash(bytes32)(bytes32)" $PAYMENT_ID --rpc-url $RPC

# Domain separator and allowlist check
cast call $RAIL0 "DOMAIN_SEPARATOR()(bytes32)" --rpc-url $RPC
cast call $RAIL0 "isAcceptedToken(address)(bool)" $TOKEN --rpc-url $RPC
cast call $RAIL0 "acceptedTokens()(address[])" --rpc-url $RPC
```

#### `getPaymentState` is a cross-version compatibility surface

It is not only a convenience view. **`getPaymentState(bytes32)` returns `(bool exists, uint120 capturableAmount, uint120 refundableAmount, bool disputed)`, and other repos depend on that shape.**

rail0-indexer settles payments that are still open on a **superseded** deployment by reading the transaction receipt — decoding the tx's own log when its event shape is one the sweeper knows, and falling back to this view when it is not — never the indexed events, because an indexer declares one event list per contract name and it is the current version's, so an older deployment's fund events match no declared signature and are not indexed. Reading state instead of events is what makes that path version-agnostic, and it is the only reason activating a new contract version does not strand every in-flight payment on the previous one.

So a version that changes this shape breaks settlement for payments it never touches. Before shipping one:

- the indexer's sweeper needs a **per-version read in place first** — before the new version is activated, not after;
- the deadline is not "the next release". A payment stays bound to the deployment it was opened on for up to the gateway's `AUTHORIZATION_TTL` (7 days by default), so the window is that long from the **last** payment opened on the old deployment;
- the failure is **silent**. Those payments stop confirming in real time *and* through the fallback; nothing reverts and no alert names the cause.

The same applies to anything else that reads this view — the gateway lists its selector in its ABI registry alongside the write operations for exactly this reason.

## Development

### Release branch

Changes go into `release/milestone`, the branch of the next release (GitHub
milestone "Next release"): every pull request targets it and carries the
milestone. One pull request `release/milestone` -> `main` carries the release:
it needs an approving review and is merged with a merge commit (never deleting
`release/milestone`). The version tag `vX.Y.Z` is set only on `main`, after that
review, and `main` is what is deployed.

The contract lives at `contracts/src/RAIL0.sol`. The Foundry workspace is rooted at `contracts/`.

### Prerequisites

- [Foundry](https://book.getfoundry.sh/) (`forge`, `cast`, `anvil`) — CI pins the toolchain at `v1.7.1` (`.github/workflows/ci.yml`), since `forge fmt` / `forge lint` output moves between releases; use the same version locally.

### Cloning

The repo uses `forge-std` as a git submodule (pinned to `v1.17.0` in `contracts/foundry.lock`) — clone with `--recurse-submodules` (or run `git submodule update --init --recursive` after cloning).

### Build & test

```sh
cd contracts
forge build
forge test
forge fmt --check && forge lint   # also enforced by CI (with forge build --sizes and forge test -vvv)
```

The test suite (`contracts/test/RAIL0.t.sol`) is self-contained — it includes mock ERC-20 implementations for the standard EIP-3009 case, a `transfer` that returns `false`, one that reverts, one with a short return value, a blacklisting (frozen-address) token, and a reentrant token, plus a mocked non-returning `transfer`, so no fork or RPC is needed.

### Deployment

A Foundry deploy script lives at `contracts/script/Deploy.s.sol`. The token allowlist is read from `RAIL0_ACCEPTED_TOKENS` (comma-separated, no spaces) and is **immutable** after deployment — list every stablecoin this deployment should accept up front.

```sh
cast wallet import deployer --interactive          # one-time, prompts for key
export RAIL0_ACCEPTED_TOKENS=0x...,0x...

forge script script/Deploy.s.sol \
  --rpc-url $RPC \
  --account deployer \
  --broadcast
```

See `contracts/.env.example` for the full set of environment variables (`RPC`, `VERIFIER_URL`, `RAIL0_ACCEPTED_TOKENS`, and the optional `ETHERSCAN_API_KEY`). The script logs the address, `VERSION`, chain id, `DOMAIN_SEPARATOR` and the allowlist — the values a deployment record needs.

`contracts/foundry.toml` names an RPC and a verifier for a **subset** of the live chains under `[rpc_endpoints]` / `[etherscan]` (`arbitrum-sepolia`, `arc-testnet`, `base-sepolia`, `celo-sepolia`, `optimism-sepolia`, `polygon-amoy`), so on those `--rpc-url <alias>` resolves by name and verification picks its endpoint up from `[etherscan]`; the Blockscout verifiers need no key, Polygon Amoy goes through Etherscan V2 and reads `ETHERSCAN_API_KEY`. Every other chain takes explicit `--rpc-url` / `--verifier-url` flags.

The script uses plain `CREATE`, so the deployed address derives from `(deployer, nonce)` and not
from the code. Two chains share an address only when the deployer's nonce happens to match on
both. For a while that produced a tidy rule — the deployer had been used for deploys and nothing
else, one per chain, so nonce 0 carried every 1.3.0 deployment and nonce 1 every 1.4.0 one.

**Ethereum Sepolia broke that rule on 2026-09-22**, and the table above now shows the
consequence. The deployer had never deployed on that chain, so it was still at nonce 0 there and
1.4.0 landed on `0x13a4…Ba1F` — the same address that carries **1.3.0** on Celo, Unichain and
World Chain Sepolia. One address, two different versions, in one table.

That is the whole point rather than an anomaly: the shared address was always a property of how
the wallet had been used, not a guarantee the tooling provides, and one stray transaction from it
on a single chain moves the next deploy there. A shared address is **not** evidence of identical
code — verify each deployment on its own, with the reads below.

#### Development deployments: a dedicated deployer

A deployment that only one environment uses — a **development** contract on Arc testnet, say,
so local work stops landing on the contract staging indexes — must be made with a **dedicated
development deployer**: a separate key, imported under its own name (`cast wallet import
deployer-dev --interactive`) and funded on that chain only. **Never** use the main deployer
(`0x134a…378d`) for it.

The reason is the paragraph above. The main deployer's nonces are what put each release at one
address on every chain; a development deploy from it on Arc is one more transaction there, which
moves the next release on Arc to a different address from every other chain. A dedicated key
keeps the main deployer's nonces aligned, and makes the development contract's address
unambiguous: it can never collide with, or be mistaken for, a release address.

The same script deploys it (`--account deployer-dev`), with the same allowlist and the same
verification reads as any other deployment. Which environment uses which deployment is the
gateway's concern (`environments:` on its `config/seeds.yml` contract rows), not the contract's.

#### Verification

The deployed bytecode is reproducible only from the exact build settings in
`contracts/foundry.toml`, each pinned there rather than inherited from forge's defaults:

| setting | value |
| --- | --- |
| `solc` | `0.8.39` (the **1.4.0** deployments: `0.8.31`) |
| `evm_version` | `cancun` |
| `optimizer` / `optimizer_runs` | `true` / `10_000` |
| `via_ir` | `true` |

`optimizer_runs` moved from `200` to `10_000` in 1.4.0, so a **1.3.x** deployment verifies at
`200` and a **1.4.0** one at `10_000`. Likewise the compiler: the **1.4.0** deployments were built
with `solc 0.8.31` and verify only with it (set `solc` and the pragmas back to `0.8.31`, or check
out the `v1.4.0` tag); later releases use `0.8.39`. The same source at the wrong runs count compiles to
different bytecode and the verifier rejects it with no hint as to why.

```sh
forge verify-contract <address> src/RAIL0.sol:RAIL0 \
  --constructor-args $(cast abi-encode "constructor(address[])" "[$RAIL0_ACCEPTED_TOKENS]") \
  --rpc-url $RPC --verifier <sourcify|etherscan> --verifier-url <...>
```

### Layout

```
contracts/
├── foundry.toml                   # build settings, fmt/lint config, RPC + verifier aliases
├── foundry.lock                   # forge-std pin (lib/forge-std is a submodule)
├── .env.example                   # deploy-time environment variables
├── src/
│   ├── RAIL0.sol                  # the protocol contract
│   └── interfaces/
│       ├── IERC20.sol             # minimal ERC-20 (bool and non-returning transfer)
│       └── IEIP3009.sol           # EIP-3009 subset (receiveWithAuthorization only)
├── script/
│   └── Deploy.s.sol               # deploy script (reads RAIL0_ACCEPTED_TOKENS)
└── test/
    └── RAIL0.t.sol                # full test suite (lifecycle + meta-tx auth + reentrancy)
```

## License

MIT — see [LICENSE](LICENSE).
