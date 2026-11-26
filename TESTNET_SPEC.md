# .arc Naming Service — Testnet Build Spec

**Status:** Updated 2026-11-26. Pricing, lifecycle, and revenue structure now state
the decisions of 2026-11-15 (single source:
`2026-11-22-ownership-spec-pricing-and-splitter-updated.md` in the project
records, built from `2026-11-15-pricing-and-lifecycle-decisions.md`).
Supersedes the free-tier pricing locked 2026-10-01 and the nine-wallet revenue
structure approved 2026-10-05/06, wherever they conflict.
**Target:** Arc Testnet (chain ID 5042002). No audit required for testnet.
**Solidity:** compile with `evmVersion: "paris"` or earlier (Arc rejects PUSH0).

All decisions below are locked unless marked DEFERRED. Pricing is SET
(2026-11-15), no longer placeholder.

---

## 1. Contract set

| # | Contract | Pattern | Purpose |
|---|----------|---------|---------|
| 1 | Registry | UUPS | namehash → owner / resolver / TTL |
| 2 | Registrar | UUPS | registration, tiers, renewals, lifecycle, allowlist |
| 3 | Resolver | UUPS | addr / text / contenthash / multichain records |
| 4 | ReverseRegistrar | UUPS | reverse names, forward-verified |
| 5 | Paymaster | ERC-4337 verifying | collection pipe for all-in prices; fronts gas from the buffer float |
| 6 | Splitter | UUPS | divides all income four ways → taxes / security (SecOps) / buffer / family treasury |
| 7 | Marketplace | UUPS | resale listings, hold-scaled fee, clock reset |
| 8 | BrandVault | UUPS | reserved names, ROFR claims, scheduled auctions |
| 9 | AttestationRegistry | UUPS | education attestations (see §17) |
| 10 | RefillEscrow (repurposed) | UUPS | small float tank for the buffer (see §9) |

Retired by the 2026-11-15 decisions: the NineWalletSplitter and the three
RegionalWallets (deployed 2026-10-06 as a rollout structure, never wired into
the live contracts). They hold no role in the current design.

Upgrade key for all: admin (Douglas → family multisig). All upgrades behind 7-day timelock.

---

## 2. Registry

- ENS-style separation: registry holds ownership; resolver holds records.
- `owner(namehash)`, `resolver(namehash)`, `ttl(namehash)`; `setSubnodeOwner`, `setResolver`, `setOwner`, `setTTL`.
- Root node (`0x0…0` for `.arc`) owned by admin; two-step propose/accept transfer with 7-day delay. Never silent.

## 3. Registrar

**Pricing (SET 2026-11-15; one-time, no rent, no recurring fees anywhere):**
- By length: 3 chars $100 · 4 chars $25 · 5 chars $5 · 6 chars $1 · 7+ chars $0.10.
- 1–2 chars: locked, not registrable (until Phase 3+ special allocation).
- Bulk curve (per sender, by lifetime root-registration count; registrations
  only): name 1 $0.10 · names 2–100 $0.25 · names 101–1,000 $0.50 · names
  1,001+ $5.00. The two top bands are a deliberate wall (10,000 names ≈
  $45,475 total).
- Prices are all-in: the price covers the transaction itself (see §6).
- Family/verified allowlist: fee-exempt, gated on the orientation attestation
  (see §17; office manages the list, members hold keys).

**Lifecycle (REPLACED 2026-11-15 — exactly two years from last use to resale):**
- Any owner-initiated use (record update, transfer, subname creation) is
  activity and resets the last-use clock. The owner may also keep-click. No
  charge for renewal by activity, ever.
- **Year 1 — dormant:** a name with no activity for a year is dormant. It
  still resolves. Any activity or keep-click resets the clock.
- **Year 2 — held:** after a full year with no activity, the name is held.
  Resolution goes dark — the name stops answering — but its records are not
  erased. The previous owner may reclaim it during this year for $0.10, or
  for their original registration cost if that was higher. Reclaim restores
  the name exactly as it was.
- **After Year 2:** an unclaimed name returns to the pool and is sold again
  at normal pricing.
- Brand-vault names (Merkle proof of reservation) cannot register here and
  are exempt from the lifecycle release — see §8.

**Agent traffic (ADDED 2026-11-15):** permitted agent traffic carries a
$0.01 per-transaction fee, drawn at the permit line as a discipline and spam
floor. Human use of a name carries no protocol fee. Agent fees are ordinary
income through the Splitter.

**Anti-squat:** tier pricing + bulk wall + hold-scaled resale fee (see §7). No Harberger, no transfer restrictions.

## 4. Resolver

- Standard interfaces: `addr(bytes32)`, `addr(bytes32,uint256)` (multichain), `text(bytes32,string)`, `contenthash(bytes32)`, plus ABI/contenthash where applicable.
- UTS-46 normalization enforced at registration (homograph defense). Follow ENSIP text-record key conventions.

## 5. ReverseRegistrar

- `setName` / `claim`; resolvers MUST forward-verify (resolve the claimed name back to the caller) before displaying.

## 6. Paymaster (ERC-4337 verifying) — collection pipe

Prices are all-in (DECIDED 2026-11-15): gas is inside the price. The
paymaster stops being a subsidy and becomes the collection pipe — it fronts
gas at a flat price while real gas varies; the buffer (§9) eats the
difference on expensive transactions and refills on cheap ones.

- Sponsorship as a free service is retired. Transfers, record updates, and
  subnames carry no protocol fee, and their gas is the user's own (on Arc, a
  fraction of a cent).
- The paymaster's EntryPoint deposit is funded from the buffer float
  (RefillEscrow as float tank, §9), not from a sponsor pool.
- Fail-closed validation stays: the paymaster only touches operations on its
  allowlist, and it can never take names or block user-paid transactions.
- Contract-level collection mechanics (charge point, flat-price quoting,
  caps under the new model) are set in the pre-mainnet drips-and-pricing
  pass, before the audit scope freeze, and the new flows go through security
  review again (decision of 2026-11-15).

## 7. Marketplace

- Optional listing contract: seller sets price → buyer pays → atomic transfer.
- Commons fee on each sale, scaled by seller hold duration along the locked
  quadratic decay curve: 20% of sale price at day 0 falling to a 2% floor at
  two years (`feeBps = 200 + 1800*(730-daysHeld)^2/730^2`). LOCKED.
- Fee → Splitter. P2P transfers unrestricted (no royalty enforcement off-venue).
- Every resale resets the name's last-use clock and hold-clock: the buyer
  starts the lifecycle fresh. Vault claim/auction wins do the same.

## 8. BrandVault

- Merkle root of reserved names (testnet: small sample list; mainnet: Fortune 1000 + famous marks + Arc ecosystem incl. `circle.arc`).
- Vault-held reservations do not expire: the Registrar exempts vault-owned names from the lifecycle release (enforced on-chain).
- ROFR: mark holder claims at tier price. Verification manual at first (corporate domain / USPTO record → allowlisted address).
- Unclaimed names: public English auctions in scheduled batches; rate enforced on-chain (e.g. max N new auctions / month — PLACEHOLDER).
- Claims and auctions are mutually exclusive per name (a live auction blocks its claim; a pending claim blocks its auction).
- Claim and auction winners get a fresh last-use clock and a restarted hold-clock, same as marketplace sales.
- Proceeds → Splitter.
- Competing claimants (Delta rule): first verified wins the bare name; runner-up offered descriptive variant + same package.
- Brand packages (product, mostly off-chain at first): name + on-chain verified-org mark + subname fleet + revocability choice + API + support. Package revenue is Ownership income and runs through the Splitter. Price PLACEHOLDER.

## 9. Splitter

- Receives ALL Ownership income: registrations (length tiers and bulk
  bands), short-name prices, reclaim payments, agent fees, marketplace fees,
  auction proceeds, B2B/package revenue, sponsor placements. (The October
  build's outsider matching fee is not carried forward — the 2026-11-15
  decisions do not include it, and whitepaper v2.0 removes it.)
- Divides FOUR ways (SET 2026-11-15): **Taxes 30% · SecOps (security fund)
  40% · Buffer 5% · Family treasury 25%.**
  - Taxes: a reserve set aside off the top for the tax bill. All Splitter
    receipts are business income at receipt; the bucket is the reserve, paid
    out as quarterly estimates if amounts become material.
  - SecOps: audits, bounties, monitoring.
  - Buffer: the shock absorber for all-in pricing (§6).
  - Family treasury: DJ's personal bonus for making the service — NOT a
    business-overhead account; once split, its contents are unencumbered.
    It is a family wallet DJ assigns and manages himself — not a Lodestar
    account (Lodestar never moves assets) — and it carries no timelock for
    DJ's own moves. Wallet assignment and succession are handled in Eight
    Bells (DEFERRED).
- **Buffer mechanics (established 2026-11-15):**
  - RefillEscrow is repurposed as a small float tank for the buffer.
  - The Buffer address carries a holding cap; overflow routes onward to
    SecOps in the same transaction.
  - SecOps carries its own working cap; its overflow routes onward to the
    family treasury. Chain: Buffer → SecOps → Family treasury.
  - Above-limit refills are held, watcher-warned, and released only on DJ's
    manual (guardian) approval.
  - Cap and threshold numbers are calibration, set at build time.
- Percentage changes: admin, timelocked.
- Wallet addresses are deploy-time parameters; the family treasury address
  is assigned by DJ (see above). Ownership of the other wallets (Douglas /
  trust / entity) DEFERRED to trust-law review.

## 10. Subnames

- Parent owner authorizes creation. Subnames carry no protocol fee; gas is the user's own.
- Subname expiry ≤ parent expiry (bound to parent).
- Revocability: parent-level setting, default revocable; flippable to permanent.
- Parent-set pricing, free default.
- ScriptGuard's mixed-script block applies to `registerSubname()` identically
  to `register()` (decided 2026-10-13; built, tested, and live since the
  2026-10-21 timelock batch — standing behavior, not new work).

## 11. Key-compromise playbook (no new code)

No global kill-switch. On suspected compromise: (1) pause paymaster (instant — stops sponsor drain), (2) tighten registrar caps (instant), (3) rotate paymaster signer + admin keys, (4) timelocked recovery actions, (5) unpause. The 7-day timelocks on root transfer, loosening, withdrawals, and upgrades are the detection windows — a thief cannot move silently.

## 12. Phases

- **Phase 0 (now):** testnet. Demo app, placeholder-era names, sample vault list. The 2026-11-15 pricing/lifecycle/splitter decisions are applied to the testnet contracts in the update this spec describes, ahead of the pre-mainnet pass.
- **Phase 1:** family alpha, mainnet, allowlist. Requires audit first.
- **Phase 2:** verified users/partners.
- **Phase 3:** public, paymaster live as collection pipe. 1–2 chars unlock via special allocation.

**Gate:** no mainnet deployment holding the real root before audit (contest sweep → fix → traditional audit → bounty).

## 13. Explicitly deferred (not testnet blockers)

- Paymaster collection mechanics and buffer cap/threshold calibration — pre-mainnet drips-and-pricing pass (see §6, §9).
- Family treasury wallet assignment and succession — DJ, in Eight Bells.
- Trademark dispute process beyond the vault (needed before public phase).
- IPFS pinning strategy (needed before frontend/DID launch).
- Wallet/root ownership (trust-law review).
- Succession re-walk (tracked separately).

## 14. Anti-impersonation stack

Goal: curb misspelled/imposter scam names (e.g. `nkie.arc`). A "must be a real word" rule was considered and rejected — dictionaries are incomplete and centralized; it would block brands, tags, and new slang.
- Brand vault reserves exact brand strings (see §8). Typosquats are NOT reserved (infinite game).
- UTS-46 confusable detection blocks visual spoofs at registration (see §3).
- Verified-org mark (see §8): wallets display verified names distinctly; imposters cannot fake the mark.
- Wallet similarity warnings (Site 1 wallet requirement): warn when the user enters a name within small edit distance of a verified name.
- Dispute process for bad-faith typosquatting: deferred to pre-public phase.

## 15. Deploy checklist (testnet)
- [ ] Deploy registry, registrar, resolver, reverse registrar, paymaster, splitter, marketplace, brand vault
- [ ] Wire deploy-time params: admin, splitter wallets, paymaster signer, vault address, tier + bulk pricing (SET 2026-11-15), sample Merkle root
- [ ] Register test names incl. subnames; exercise lifecycle (dormant → held → reclaim → pool), resale, auction
- [ ] Measure real gas per operation; record in §13 follow-up
- [ ] Demo app resolves names via standard interfaces

## 16. Indexing (no trusted servers)

Query layer is layered; the protocol never depends on any indexer.

1. **Owner-scoped queries** ("my names", "my listings"): plain RPC `eth_getLogs`
   with filters on contract events. Zero infrastructure.
2. **Global queries** (search, browse): permissionless IPFS snapshots. An
   open-source publisher script (we run the first instance; anyone can run one)
   reads chain events, builds the full dataset hourly, and publishes a
   content-addressed snapshot with a Merkle tree over entries. Clients use
   snapshots as *hints* for search/browse and MUST confirm against the chain
   (`eth_call` or Merkle proof) before anything affecting funds or ownership.
   No canonical publisher, no API keys. Lying publishers are caught by
   recomputation; clients can switch publishers freely.
3. **Marketplace**: keep on-chain enumeration of active listings (small dataset,
   readable without any indexer).
4. Third-party indexers (The Graph-style) are allowed as a convenience for devs,
   never required by the protocol.

**Contract requirement:** all state-changing events MUST carry indexed parameters
for the fields indexers filter on (namehash, owner, etc.). Marketplace MUST
expose on-chain enumeration of active listings.

## 17. Education attestations (soulbound, on-chain)

Education tracks (orientation; role tracks for successor trustee, office
management, name holder) complete with a non-transferable on-chain attestation.
There is no token: the `AttestationRegistry` (UUPS, 9th contract) keeps a
per-account bitmap of completed tracks. `ISSUER_ROLE` (whoever runs the
education program — the builder on testnet, the family office on mainnet)
mints and revokes; both are idempotent. Admin is the 7-day timelock.

Tracks: 0 = orientation, 1 = successor, 2 = management, 3 = name holder.
New tracks may be appended; existing ids are stable.

**Gating (locked):** the Registrar's family-allowlist free path requires the
allowlist AND a live orientation attestation (`isFamilyFree`). Allowlisted
accounts without the attestation pay as outsiders — the gate withholds the
benefit, never the registration itself. Successor/management designations
gate on their tracks when those contracts are built. Rule: gate the
designation, never the emergency claim.

**Contract requirement:** `Attested`/`Revoked` events carry indexed
`account` and `track` (§16). The Registrar MUST consult the registry on the
free path and fail closed (unwired registry = nobody free).
