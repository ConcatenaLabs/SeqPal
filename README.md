# SeqPal: tokenization-as-a-service on Sequentia

SeqPal is a proof-of-concept tokenization-as-a-service platform: issuers
structure, issue and service security tokens on Sequentia, with transfer
restrictions enforced through OpenAMP. **OpenAMP** is the open-source
policy-server layer for issuer-governed assets (KYC whitelists, categories,
velocity, vesting, freeze, clawback).

This repo is the SeqPal product PoC: a faithful front-end plus a Go backend
that **actually issues restricted assets on the Sequentia testnet** through a
live OpenAMP policy server. The token deployment, the setup fee and the escrow
are real; the identity verification, e-signature provider, incorporation and
registrar steps are simulated so the flow can be walked end to end.

## What is real vs simulated

**Real (on the Sequentia testnet):**

- A SeqPal ID is a Sequentia wallet the holder already has. Usually that is the
  wallet's OpenAMP enclave account — the secp256k1 key that wallet derives at `m/5/0`. SeqPal makes no
  key and holds none: only the x-only public key is registered with OpenAMP, from
  which the policy server derives the account id (AID) and the 2-of-2 enclave
  address restricted assets live in. A wallet that injects `window.sequentia` is
  asked directly; any other Sequentia wallet is linked by that public key and
  signs each statement out of band.
- A wallet with **no** OpenAMP account gets a SeqPal ID too, from the same
  "link another wallet" field: paste a public `pkh(...)` descriptor instead of an
  account id and it is proved with an ordinary signed message, which is a button
  a hardware or node wallet has always had. Attaching an OpenAMP account later
  keeps the same SeqPal ID.
- **What such an ID can do.** It holds a freely-tradable stock, which is an
  ordinary coin in an ordinary wallet, and claims the KYC-gated distributions
  attached to it. It holds a network-enforced (OpenDAMP) asset too, though that
  one is not ordinary: the coin sits at its own covenant address, and moving it
  means signing with the holding key through OpenDAMP tooling rather than
  pressing send in a wallet. It can issue a network-enforced asset, naming a
  holding key from a wallet it has linked. It cannot hold an OpenAMP restricted
  asset, and it cannot issue a freely-tradable one, which is supervised by a key
  that signs its freezes — a signature an ordinary wallet cannot make. Every
  path that needs an OpenAMP account says so.
- **How such an ID signs.** Its wallet is not in the browser to be asked, so
  wherever SeqPal wants a signature — a payout mandate, an offering document, a
  market-abuse acknowledgment, a listing authorization, a claim on a
  distribution — it shows the exact characters to sign and takes the signature
  back as a paste.
- One SeqPal ID holds as many **wallets** as its holder can prove, and signing in
  with any of them lands in the same account: a web wallet and a browser
  extension are one person, not two identities. Descriptor wallets are
  unlimited; an OpenAMP account is limited to one, because restricted assets
  settle in it and a second would leave no answer to which.
- A verified SeqPal ID can **ask to be admitted** to a network-enforced
  (OpenDAMP) asset's whitelist, per asset. The key it asks for must be one the ID
  controls -- recognised from a linked wallet, or proven by a signed message --
  so the credential proves eligibility rather than lending it to somebody else's
  key. The issuer decides; the key reaches the published list when the issuer
  publishes a policy change carrying it, and not before.
- Deploying an issuance mints a real OpenAMP restricted asset: the SeqPal backend
  (`seqpald`) registers the issuer's enclave key and calls OpenAMP's issuer API,
  which builds and broadcasts the issuance transaction on Sequentia. The returned
  asset id, txid, contract hash and enclave AID are shown on the issuance page.
- **The most there will ever be.** The deploy asks the issuer for the most of
  the token that will ever be created, the initial supply included, and says
  what it means: more can be created later only up to that number, and nobody,
  the issuer and the platform included, can ever raise it. It defaults to the
  initial supply, so the supply is final unless the issuer chooses otherwise,
  because the power to create more is the power to dilute every holder. The
  policy server holds the token's reissuance token in a supply cap of the room
  above the initial supply from the issuance itself, and mints only through it
  (`seqpald/supplycap.go`). Wherever the supply is shown, the page shows what
  was created at issuance and since, what can still be created, and that
  maximum; a mint past it is refused in plain words and nothing is built. New
  tokens are always created in the open. A network-enforced token's supply is
  final, and the deploy says so instead of asking.
- Clawback is on by default, and the on-chain contract commits to a `terms_hash`
  binding the issuance's rule configuration (structure, jurisdiction matrix, deal
  terms) to the asset.
- Confidentiality is a per-transfer choice, not an asset property. Every deploy
  is a transparent mint (Sequentia is transparent by default), and any holder may
  move any restricted asset confidentially in a given transfer, blinding that
  transfer's amount and asset tag on-chain while the issuer and registrar still
  see everything through the policy server's blinding keys. The capability is
  gated per deployment (`SEQPALD_CONFIDENTIAL`); without it a confidential
  transfer is refused with a 501, never silently downgraded. Supervised
  (freely-tradable) assets are always transparent, by consensus.
- The setup fee is a real gate: it is invoiced in USDX, seqpald's chain watcher
  confirms that the amount owed has arrived -- a short payment leaves the
  invoice unpaid -- and `POST /api/deploy` is refused with a 402 until it
  has. What it costs is the PUBLISHED price for that offering: the schedule on
  the pricing page, applied to the issuance's own committed terms -- its
  structure, whether it is public, the target raise, whether debt is secured --
  which is the same arithmetic, from the same answers, that the checkout screen
  showed the issuer. A test holds the two together, so neither moves alone.
  `SEQPALD_SETUP_FEE_USD` overrides that schedule where a deployment needs to
  (zero waives the fee, and marks itself paid); unset, which is the normal case,
  the platform charges what it publishes.
- Verification fees are the same kind of gate, on the account rather than on an
  offering. The identity-verification provider bills per check whether it clears
  or refuses, so an identity check (`SEQPALD_KYC_FEE_USD`) and each business
  check (`SEQPALD_KYB_FEE_USD`) are invoiced and collected before the check is
  submitted; submitting without paying is refused with a 402. They are payable on
  the same rails as every other fee, and one paid check covers a resubmission the
  provider asks for. A fee of zero charges nothing and the gate simply opens.
- The Escrow and Settlement Fee is charged for TIME, and it is the published
  schedule: 0.25% a month on the funds held, accrued daily, with a $5,000
  minimum and a cap of 3% of the funds, which over a typical four-month window
  is about 1% of the raise. The minimum and the cap belong to the OFFERING, so
  two investors in one raise share one fee between them, apportioned by what
  each accrued. Because it is charged for time, its amount is not knowable when
  the money arrives -- only when it leaves -- so the clock starts at deposit
  confirmation and the amount is fixed at release and never recomputed. On USDX
  it is an output of the release, paid out of the raise, and it is never taken
  from a subscriber's money: a cancel or a refund out of the escrow covenant
  returns the whole payment less its network fee, so a USDX offering that fails
  pays the platform nothing out of escrow. On the native-BTC rail a refund
  withholds it, because it is payable whether or not the offering closes. A fee larger than the funds
  it comes out of takes what is there and records the rest as owed rather than
  pretending it was smaller.
  `SEQPALD_ESCROW_FEE_BPS` overrides the schedule with a flat rate where a
  deployment needs that; unset, the platform charges what it publishes.
- Escrow and settlement on USDX (Sequentia). The escrow is enforced by the
  network, not by a wallet of this platform. Before the first subscription the
  issuer opens the offering's escrow: it names a release key from its OWN
  Sequentia wallet, a minimum raise and a close (a block height), and signs those
  terms with the release key; they are fixed from then on. Each subscriber pays
  to an address of their own subscription, derived from those terms and the
  subscriber's refund address by the `sequentia/subscription-escrow` covenant
  template of
  [`sequentia-contracts`](https://github.com/ConcatenaLabs/sequentia-contracts).
  No SeqPal wallet holds a key to it, and seqpald credits it by reading the
  chain. The money can go three ways and no other:
  - to the issuer, after the close, in a release the issuer signs whose first
    output pays the issuer's payout address at least the minimum. The release
    SeqPal builds is ONE transaction over every delivered subscription: the
    raise to the issuer, the platform's escrow fee, anything a subscriber paid
    beyond their subscription back to them, and the network fee;
  - back to the subscriber, by a cancel the issuer signs, at any time;
  - back to the subscriber from the deadline (the close plus
    `SEQPALD_ESCROW_DEADLINE_DAYS`, 14 days by default), by anyone, with no
    signature. seqpald broadcasts it unprompted for every subscription whose
    tokens were not delivered, and the subscriber can fetch the finished refund
    transaction and broadcast it themselves.

  At closing the tokens leave the offering's escrow enclave first, by a
  transfer seqpald signs with the escrow enclave key and the policy server
  co-signs, and only then is the issuer handed the release to sign: the
  transaction itself, never a digest, which a Sequentia node wallet checks and
  signs with `signopenamptransfer`, or which a browser wallet's contract engine
  rebuilds, shows and signs from the issuance page when the release key is that
  wallet's contract key. seqpald verifies every signature against the
  release key before it broadcasts. So the money depends on nobody's goodwill:
  it leaves escrow only by one of those three ways, and the deadline returns it
  if nobody acts. The tokens depend on SeqPal and the policy server. The network
  cannot see the tokens, so an issuer that signed a release on its own after the
  close would take the raise whether or not they had gone out; SeqPal never asks
  for that signature before delivering. The issuer depends on its own signature
  for the raise, and on signing it before the deadline. A subscription whose
  tokens cannot be delivered goes into a cancel instead.
  Nothing is shown as final at 0-conf.
- Escrow and settlement on native tBTC (Bitcoin testnet4, on only when
  `SEQPALD_BTC_RPC_URL` is set) is custodial: each subscriber pays an address of
  the platform's `seqpal-btc-escrow` wallet, and at closing seqpald delivers the
  tokens and pays the issuer, or refunds the subscriber, from that wallet. Bitcoin
  script cannot check an offering's minimum, so this rail has no covenant.
- Distributions are paid by the issuer, in one payment from its own wallet, in
  USDX or any other unrestricted asset; a restricted token is refused as the
  paid asset, because its transfer rules would not travel with it. After the
  record-date snapshot there are two ways to pay:
  - **to the holders' wallets** (where `SEQPALD_PAYOUT_URL` names a payment
    service): seqpald names each holder by the key of its SeqPal ID, which its
    own wallet holds, and gives the issuer a payment list. The issuer's wallet
    pays it and hands back a payment reference, which seqpald records only when
    the payment names exactly the list. Each holder's wallet collects its share
    by itself the next time it opens; what nobody collects by the deadline
    comes back to the issuer, and seqpald records each share as paid,
    collected or returned. `seqpald/PAYOUTS.md` has the details;
  - **in one on-chain transaction**: seqpald lists one output per holder -- the
    holder's registered payout address and their net after withholding -- and
    the issuer's own wallet funds and signs that transaction. seqpald checks
    that every holder's output is in it exactly before it broadcasts it, and
    records the one txid on every holder's row.

  Either way nothing is deposited with the platform, and the withheld amounts
  stay with the issuer.
- A refund after the escrow released an offering's money (the offering unwound
  after closing) is paid the same way, to the subscribers' wallets, from the
  issuer's own wallet: each subscriber gets what it deposited. It moves no
  tokens; taking those back is a clawback. Money still in the escrow covenant is
  refunded by the covenant itself. Corporate-action dividends are paid
  differently: the issuer funds a deposit into the platform's servicing wallet,
  and each holder's claim is paid from it.

**Simulated (kept faithful to the intended product):**

- The identity-verification provider: a check is submitted, nothing is granted
  while it is open, and the decision arrives on a signed callback. The provider
  is simulated; the seam it plugs into is the one a real provider will use.
- The card/fiat payment rail (its settlements are marked `funds_simulated`).
- The e-signature provider: documents and subscription agreements are signed in
  the holder's own wallet, over the content hash, not through a vendor. The
  signature itself is real either way it is made — see below for how to check
  one.
- Próspera incorporation and the RFSA registry (a filing gets a number and a
  public lookup from a simulated registry).
- The brokerage-custody relationship for Depository Receipts.

The browser keeps no key material at all: `localStorage` holds UI preferences
and, for a wallet linked by hand, the public key of the account signed in
(`seqpal.signer.v1`). Accounts, issuances and subscriptions are records in
seqpald's database and on chain. Clearing browser storage costs you a reconnect
and nothing else — the key is in your wallet, backed up by your wallet's own
recovery.

## What the product covers

- **Marketing site** — landing page, products (with a "how it fits together"
  architecture view), the four issuance structures, and the published fee schedule.
- **SeqPal ID** — the consolidated KYC/KYB and accreditation passport, and your
  login. Created by a natural person (individual KYC); corporate entities (KYB)
  are linked on top. When signed in, it lists the live offerings you're eligible
  to access (the auto-whitelist network effect).
- **Issuer Dashboard** — gated behind a SeqPal ID; lists your issuances, their
  lifecycle status, and placement-portal state.
- **The seven-step issuer onboarding flow** (the centrepiece):
  1. Identity & principal — who applies/owns the new LLC (issuing as an individual
     is Native Equity only; SPV / Debt / DR require a corporate KYB principal). The
     flow records the new LLC as the issuer.
  2. Structure — choose an issuance structure (KYB-only ones are locked for
     individual applicants).
  3. Holders & enforcement — who may hold the token and the enforcement
     election (below).
  4. Data room — dynamic deal-term inputs per structure; private vs public offering.
  5. Documents — generate the document package and sign it with the issuer key.
  6. Tokenomics & compliance — name the asset and configure the
     jurisdiction/accreditation policy (Appendix C matrix, per-issuance caps, and
     the public-offering overlay) baked into the token.
  7. Checkout & deploy — pay the setup fee in USDX, then deploy.
- **Enforcement election** (step 3) — three models, recorded on the issuance
  and sent with the deploy:
  - *SeqPal enforces your rules* (`serviced`, the default) — an OpenAMP
    restricted asset; the policy server co-signs every transfer off-chain, with
    zero consensus changes.
  - *The network enforces your rules* (`network`) — OpenDAMP: the rules are
    published as on-chain covenants enforced by Sequentia consensus. A
    deployment capability (`SEQPALD_DAMP`); refused with a 501 where it is unset.
  - *Freely tradable* (`bearer`) — a node-level supervised asset: an ordinary
    bearer token with on-chain freeze/unfreeze under the issuer's supervision
    key plus a recovery key in a second wallet, always transparent.

  A restricted asset stays on the chain: every holding, transfer and trade of
  one is an on-chain transaction. A deploy electing `tree` is refused with a 400
  naming `enclave-1 was retired: restricted assets stay on the chain` and the
  `serviced` election, and an issuance stored with `tree` reads as `serviced`.
- **Issuance lifecycle** — draft → documents generated and issuer-signed → RFSA
  filing (simulated registry, public lookup) → setup fee paid in USDX → deploy
  (the real mint) → broadcast → confirmed → anchored, shown as a timeline.
  Próspera incorporation and brokerage custody are off-platform checklist items
  SeqPal does not observe. Nothing is labelled final at 0-conf.
- **Automated Transfer Agent** — schedule distributions (dividend/coupon/yield),
  process corporate actions, and mint/redeem Depository Receipts, with an activity
  log; a Registry of Members and a Secondary Market card (assets can be listed on
  Sequentia-native venues such as SeqDEX with asset-level KYC).
- **Whitelabel Placement Portal** — a branded fundraising portal on the issuer's
  own domain (CNAME, escrow, operator terms), plus the public investor-facing
  portal with real SeqPal ID eligibility gating, subscription, e-sign, and escrow.

## Checking a signature yourself

Every e-signature this platform records is kept with the thing that checks it, so
anyone can check it without asking SeqPal to be believed. (The signature and what
verifies it are what make it checkable; the log-head anchor made at the same
moment timestamps it against Bitcoin, but the document hash is not itself written
on chain.) `GET /api/documents/{hash}/signatures`
returns each one with the thing it is checked against:

```json
{
  "doc_hash": "…",
  "tag": "openamp-document-v1",
  "signatures": [
    { "signer_aid": "…", "xonly": "…",   "sig": "<128 hex>" },
    { "signer_aid": "…", "address": "tb1…", "sig": "<base64>" }
  ]
}
```

A signature with an `xonly` is a BIP340 signature over the tagged hash of the
document hash: `taggedHash(tag, doc_hash_bytes)`, tagged as BIP340 specifies
(`sha256(sha256(tag) || sha256(tag) || msg)`), verified against that key.

A signature with an `address` is an ordinary signed message, which any Sequentia
or Bitcoin node checks directly. The message is the tag, a newline, and the
document hash prefixed by `hex:`:

```
sequentia-cli verifymessage <address> <sig> "$(printf 'openamp-document-v1\nhex:%s' <doc_hash>)"
```

The same two forms apply everywhere this platform records a signature — the
payout mandates, the market-abuse acknowledgment and the public listing
authorization each carry either a key or an address for the same reason. Which
form a holder produces depends only on what their wallet can do, and neither is
worth more than the other.

## Architecture

```
Browser (React SPA, served by seqpald)
  ├── seqpald  /seqpal/api/*   sessions (BIP340 challenge), issuances, documents,
  │     │                      RFSA, fees, escrow and closing, P2P transfers,
  │     │                      servicing, enforcement consoles
  │     ├── OpenAMP issuer API   (bearer token, never in the browser)
  │     ├── Sequentia node RPC + electrs   (chain watcher, supervision RPCs,
  │     │                                   bearer mints, escrow covenant reads
  │     │                                   and broadcasts)
  │     └── Bitcoin testnet4 RPC           (native tBTC escrow rail)
  └── OpenAMP public API  /openamp/v1/*   (register key, assets, balances,
        │                                  addresses, transparency log)
        └── Sequentia node (broadcast issuance tx)
```

- `src/` — the React + Vite single-page app (`src/lib/api.js` and
  `src/lib/openamp.js` talk to `seqpald` and OpenAMP's public endpoints,
  same-origin behind Caddy in production at `/seqpal/` and `/openamp/`).
- `seqpald/` — the Go backend (its own Go module) serving both the built SPA
  with history-API fallback and `/api/*`, plus the platform's books and records:
  a SQLite database (accounts, issuances, subscriptions, documents, the
  hash-chained audit log) and the per-offering escrow enclave key used to settle
  closings. Holder keys never leave the holder's wallet. `seqpald` also holds
  the OpenAMP issuer bearer token, which must never reach a browser, and is the
  only party that calls the issuer API.
- `scripts/` — `live-probe.sh`, the `e2e/` driver, the `regenesis/` runbook
  scripts, and regtest proofs against a real Sequentia node:
  `regtest-escrow.sh` (the escrow covenant and single-transaction
  distributions), `regtest-payouts.sh` (distributions and refunds paid to
  wallets against a payment service), and `regtest-supply-cap.sh` (token supply
  caps through the UI against a real `openampd`).
- `seqpald/M*-CONTRACT.md` — per-milestone contracts, each paired with a
  matching `m*_test.go`.

Node and consensus conventions live in the
[`Sequentia`](https://github.com/ConcatenaLabs/Sequentia) repository, and the
policy server lives in [`openamp`](https://github.com/ConcatenaLabs/openamp).

## Running locally

```bash
npm install
npm run dev      # http://localhost:5173; proxies /seqpal and /openamp to LOCAL backends
                 # (127.0.0.1:8730 and :8722). Set VITE_SEQPAL_API / VITE_OPENAMP_API to
                 # aim at the live testnet; that mints real assets.
npm run preview  # preview the production build
npm test         # eslint (no-undef) + node --test (pure-logic + signed-statement unit suite)
npm run build    # production build to dist/
```

To build and test the Go backend, or run it against your own node:

```bash
cd seqpald && go build ./... && go test ./...
go build -o seqpald .
OPENAMPD_URL=http://127.0.0.1:8722 OPENAMPD_ISSUER_TOKEN=<token> ./seqpald
```

CI (`.github/workflows/tests.yml`) runs `npm run build`, `npm test`, and
`cd seqpald && go build ./... && go test ./...` on every pull request and on
`main`. Tests requiring a regtest node, a payment-service harness, or a browser
skip themselves when those dependencies are absent.

`eslint` intentionally enforces only `no-undef`: Vite resolves only module
boundaries, so an unbound identifier inside a module compiles without error and
surfaces as a `ReferenceError` at runtime. Keeping the linter scoped to
`no-undef` ensures real breakage is never buried under style noise.

Every configuration variable is listed in `seqpald/DEPLOY.md`, which also
documents deployment to the testnet box.

## Engineering invariants

### Custody, wallets, and identities

- **SeqPal is never a wallet.** It generates no keys, holds no holder keys,
  unlocks none, and stores no key-at-rest format; only x-only public keys or
  public `pkh(...)` descriptors reach `seqpald`. `src/lib/statements.js` defines
  signable bytes, `src/lib/wallet.js` requests wallet signatures via
  `openampGetIdentity`, `openampSignTagged`, and `openampSignSpend`, and
  `test/logic.test.js` fails if a signer or key generator appears under `src/`.
- **Never hand a wallet a raw digest to sign.** Application statements are
  domain-tagged, and enclave spends pass the full transaction so the wallet
  recomputes every sighash itself. Because the enclave key is half of the 2-of-2
  guarding restricted assets, signing raw digests over it creates a signing
  oracle.
- **Account identity types and wallet links.** `accounts.identity` records how
  an account was created (`aid` for an OpenAMP enclave account, `xpub` for a
  descriptor-backed wallet). `requireEnclave` refuses OpenAMP paths for
  descriptor-only accounts, and `handleDeploy` refuses `serviced` and `bearer`
  deploys for them (serviced mints into an enclave; bearer requires a BIP340
  freeze signature). Only `network` deploys are permitted without an enclave,
  and `initialHolderKey` accepts only the account's own enclave key or a key
  verified by `keyDerivesFromAccount` from a linked wallet.
  `POST /api/auth/attach-enclave` upgrades an `xpub` account in place while
  keeping its account id. Descriptor handling (`getdescriptorinfo`,
  `deriveaddresses`, `verifymessage`) runs on the node without a wallet.
- **Linked wallets and enclave checks.** `account_wallets` stores all wallets
  linked to one SeqPal ID; signing in with any linked wallet resolves to that
  account via `AccountByDescriptor` or `AccountByEnclaveKey`. Always check
  `s.hasEnclave(acct)` rather than reading `acct.Identity` directly.
- **Two account IDs.** `accounts.aid` is the permanent SeqPal account id, while
  `openampd` only knows the account id derived from the enclave key; the two
  coincide only for accounts founded on an enclave. Never pass `acct.AID`
  directly to `openampd` — resolve it through `enclaveAIDOf` or `openampAIDFor`
  (`seqpald/wallets.go`), which return an empty string when no enclave is
  attached, and use `writeCategoriesFor(claimsAID, enclaveAID)`.
- **Canonicalizing stored descriptors.** `toPKH` strips the descriptor checksum,
  and `deriveaddresses` rejects descriptors without a checksum. Always pass
  stored descriptors through `pkhForm` before deriving addresses or verifying
  key ownership.
- **Whitelist requests.** `whitelist_requests` requires proving control of the
  requested key (`descriptor` derived from a linked wallet, or `signature` from
  that key). Approval records the issuer's decision; `included` is set only by
  `noteWhitelistInclusions` when a published unfreeze policy change includes the
  key (a freeze removes keys).
- **Dual signable statement forms.** `signable` / `signableOf`
  (`seqpald/statement_proof.go`) return `sign_this` (canonical bytes for tagged
  signing), `tag`, and `sign_this_message` (plain message text for ordinary
  wallets), and `verifyAccountStatement` accepts either. Every holder-signed
  flow (mandates, closing, market-abuse, documents, attestations, holding
  proofs) must use `signable`/`verifyAccountStatement` (paired with
  `OfflineSignature` in the SPA) rather than `verifyKeyStatement(acct.XOnly, ...)`,
  which fails for descriptor-only accounts. `verifyKeyStatement` is reserved for
  statements that must come from one specific key (holding-proof outpoints and
  whitelist-request keys).
- **Issuer API boundary.** Never add a route that proxies a browser request
  directly to OpenAMP's bearer-gated issuer endpoints, and never move holder key
  material server-side.

### Identity verification and compliance

- **Asynchronous provider seam.** SeqPal runs no internal watchlist or
  synchronous verification. `POST /api/id/verify` records claims as `submitted`
  without granting eligibility and submits a check to `s.idv`. Outcomes arrive
  at `POST /api/id/verify/callback` (authenticated by
  `SEQPALD_IDV_CALLBACK_SECRET` and idempotent) and take effect exclusively in
  `applyAdjudication`: clear verifies and stamps categories, reject refuses and
  freezes, and resubmission moves to `needs_info`. Refusals are terminal
  (`handleIDVerify` rejects over `refused` and `submitted`; only `needs_info`
  permits another attempt).
- **Verification fee gating and locking.** `requireVerificationFee` gates both
  submit paths on an unspent account-scoped `fee_invoices` row (`kyc`, or `kyb`
  per business, keyed by `aid` and `subject`) before calling the provider,
  returning 402 with no writes if unpaid. Each paid invoice covers one check
  (`check_id`) plus any provider-requested resubmission
  (`continuesAnOpenCheck`). Both submit paths acquire `verifyMu` for the account
  before reading check or fee state so concurrent submissions cannot reuse a
  single payment. `GET /api/id/fees` is read-only. Submitted state is never
  treated as verified anywhere, including on the passport or entity views (an
  entity's `submitted` and `verified` states come from its verification check,
  never from treasury key provisioning).
- **Check kind separation and business adjudication.** Business checks are filed
  under the controller's account id, so `LatestVerificationCheck` takes a `kind`
  (personal identity queries pass `"identity"`). `applyAdjudication` branches on
  `check.Kind` first: `applyBusinessAdjudication` records the outcome on the
  entity's check and freezes the entity treasury on refusal without affecting
  the controller's personal claims or enclave. `POST /api/id/entities/{id}/verify`
  must not re-submit an already-open check.
- **Reconciliation and rollback.** `runIDVReconcileCron` polls
  `idvProvider.PollCheck` for checks outstanding past `SEQPALD_IDV_GRACE_SECS`.
  `CompleteVerificationCheck` records only the first outcome, so all steps
  before it in `applyAdjudication` must remain idempotent. If submitting to the
  provider fails, `handleIDVerify` restores the prior claims state (deleting
  newly written claims if none existed). On refusal, `applyAdjudication` returns
  an error if the policy-server freeze or category strip fails so the callback
  returns 500 and reconciliation retries.
- **Compliance across all account types.** Update and refuse the claims record
  first (the sole enforcement path for descriptor-only IDs), then call
  `freezeAtPolicyServer` and `stampCategories`, which treat accounts without an
  enclave as a no-op rather than failing the compliance action.

### Fees, escrow, deploy, and payouts

- **Fee crediting and uniqueness.** `watchFeeDeposits` credits an invoice only
  when confirmed deposits at a quoted address satisfy `FeeQuote.covers`. Quotes
  are stored per rail, watched concurrently, and reused on re-quote; quoting
  acquires `st.LockFee(invoice)` and re-reads the row before updating. Unique
  indexes prevent duplicate account fees (`aid, kind, subject`), offering fees
  (`issuance_id, kind`), and enclave keys (`kind, ref_id`). The enclave-key
  migration never deletes duplicates and intentionally prevents startup if any
  exist.
- **Published pricing and escrow fee accounting.** `publishedSetupFeeUSD`
  computes setup fees from an offering's committed terms (`structure`,
  `is_public`, `raise`, `unit`, `fields.collateral`), matching
  `src/data/pricing.js` (verified by `seqpald/pricing_consistency_test.go`). An
  unpriced structure is an error rather than a free deploy, and
  `SEQPALD_SETUP_FEE_USD` is an override. Escrow fees accrue from `escrow_from`,
  are fixed once at release by `escrowFeeFor` (never repriced on retry,
  reconcile, or refund), apply the offering-level minimum and cap across all
  escrowed funds, and record any shortfall as owed rather than taking more than
  the funds held.
- **Deploy idempotency.** `handleDeploy` acquires `st.LockIssuance` before
  checking `DeployByIdem` so concurrent requests cannot mint duplicate assets.
- **Escrow covenant and closing order.** USDX subscriptions use the
  `sequentia/subscription-escrow` template vendored in `seqpald/covenants/`
  (`seqpald/escrow_covenant.go`, `seqpald/M14-CONTRACT.md`). `seqpald` reads
  covenant UTXOs directly via `scantxoutset` and `gettxout` rather than through
  `seqpal-escrow`. Closing delivers tokens first and releases funds second, and
  network fees on covenant spends are paid in the payment asset out of the
  escrowed coins.
- **Distributions and wallet payouts.** Wallet payouts (`seqpald/payouts.go`,
  `seqpald/PAYOUTS.md`) record a payment reference only when the payment
  service's public status matches the exact asset, enclave keys, and amounts.
  Single-transaction distributions (`seqpald/distribution_tx.go`) verify every
  holder's output and persist the raw transaction bytes and txid before
  broadcasting. `restrictedAsset` rejects restricted assets (including any asset
  known to the policy server) as the paid asset for wallet payouts. User-facing
  SPA pages must not name the payment service or its protocol (enforced by
  `test/payouts.test.js`); repository docs may.
- **Custodial paths.** The remaining custodial flows are the native tBTC rail
  (`seqpal-btc-escrow`), corporate-action dividend claims funded through
  `seqpal-escrow`, and legacy subscriptions or distribution runs funded into
  `seqpal-escrow` prior to the escrow covenant.

### Gotchas, secrets, and deployment

- **`precision: 0` is a real value, not unset.** Integer-only assets use
  precision `0`; distinguish an explicit `0` from an absent field on both sides
  of the SeqPal/OpenAMP boundary rather than substituting a default.
- **External issuer keys only.** Every deploy uses an external issuer key; there
  is no platform-held issuer key path.
- **`terms_hash` stability.** Changing any input to `terms_hash` changes every
  derived asset id.
- **Public copy is substantive.** User-facing copy reflects regulatory and
  licensing positioning; treat copy changes as substantive rather than cosmetic.
- **Secrets and vendoring.** Keep `seqpald/seqpald`, `seqpald/*.db*`,
  `seqpald/sanctions-cache/`, `*.env`, and `seqpald/vendor/` gitignored. The
  repository is public; supply configuration and the OpenAMP issuer token via
  server environment files only. `seqpald/vendor/` is intentionally omitted so
  builds resolve from the Go module cache.
- **Pull-only deployment.** The server pulls this repository from GitHub and
  builds locally (see `seqpald/DEPLOY.md`). Do not edit source directly on the
  server or copy binaries onto it.

## Tech

Vite · React · React Router · Tailwind CSS · `@noble/curves` (secp256k1) · Go (seqpald).

---

*This is a testnet proof of concept. Nothing here is legal, tax or investment
advice, or an offer to sell or a solicitation to buy any security.*
