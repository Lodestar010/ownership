# Ownership — Arc Naming Service


**Yours outright and freely.**


Ownership is an ENS-style naming service native to Arc, Circle's public blockchain network, offering `.arc` names through 9 UUPS-upgradeable smart contracts governed by a 7-day timelock, with a guardian role limited to emergency actions. Ownership is an independent, self-funded project — not a Circle product.


## Links


- X: https://x.com/Ownership010
- Telegram: https://t.me/ownership010channel
- YouTube: https://www.youtube.com/@Lodestar010
- Discord: https://discord.gg/FxwBSR2Ew
- GitHub: https://github.com/Lodestar010/ownership
- Whitepaper: [2026-10-06-Ownership-Whitepaper.docx](whitepaper/2026-10-06-Ownership-Whitepaper.docx) ([mobile HTML](whitepaper/2026-10-06-Ownership-Whitepaper-mobile.html))

## What it is


- **9 UUPS-upgradeable contracts** — registry, registrar, resolver, reverse registrar, marketplace, brand vault, fee splitter, attestation registry, and an ERC-4337 paymaster — all behind a **7-day timelock**.
- **Priced once, held outright** — names are bought once, priced in tiers by length (longer names sit in the lowest tier; each step shorter costs more; one- and two-character names are locked), with no rent. Every price is all-in, covering the transaction itself: the ERC-4337 paymaster collects the price as the transaction runs. Transfers, record updates, and subnames carry no protocol fee for human use; permitted agent traffic is metered per transaction.
- **Two years from last use** — a name in use renews at no charge; after a year untouched it is held for a year so its owner can reclaim it, then it returns to the pool.
- **Marketplace** — resale fees fall the longer a name is held, highest on a fast resale and lowest after two years; peer-to-peer transfers are unrestricted.
- **On-chain brand protection** — a Merkle-reserved vault guards trademarked names.
- **did:arc** — a W3C-compatible decentralized identity method anchored to Arc, defined in [DID_ARC_METHOD_SPEC.md](DID_ARC_METHOD_SPEC.md).


## Status


**Testnet only — contracts unaudited.**


Live on Arc testnet (chain ID `5042002`). Arc mainnet is live; names there will be registered fresh, and testnet names do not carry over. Verified deployment addresses: [deployments/arc-testnet-addresses.md](deployments/arc-testnet-addresses.md). Full testnet spec: [TESTNET_SPEC.md](TESTNET_SPEC.md).


## For developers


Contract ABIs and TypeScript types are published on npm as [`@lodestarfo/arc-naming-contracts`](https://www.npmjs.com/package/@lodestarfo/arc-naming-contracts) (source in [`packages/arc-naming-contracts`](packages/arc-naming-contracts)).


```bash
npm install
npx hardhat compile
npx hardhat test
```


> Note: Arc rejects the `PUSH0` opcode — contracts are compiled with `evmVersion: "paris"` (see `hardhat.config.ts`).


## Brand


Brand identity, colors, and logo usage live in [brand/IDENTITY.md](brand/IDENTITY.md); social-ready artwork in [brand/social](brand/social).


## License


AGPLv3 — see [LICENSE](LICENSE). Commercial dual-licensing available on request.

