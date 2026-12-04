# Block Zero (BLOZ) — CPU-mineable Bitcoin-style blockchain

[![Latest release](https://img.shields.io/github/v/release/Rexemre/blockzero-core?include_prereleases&label=wallet)](https://github.com/Rexemre/blockzero-core/releases/latest)
[![License: MIT](https://img.shields.io/github/license/Rexemre/blockzero-core)](COPYING)
[![Mainnet](https://img.shields.io/badge/mainnet-live-brightgreen)](https://explorer.bloz.org)
[![Discord](https://img.shields.io/badge/chat-Discord-5865F2)](https://discord.gg/FbJzrwAU2W)

**Block Zero (BLOZ) is a proof-of-work cryptocurrency you mine with an ordinary CPU.** It is built on the Bitcoin Core v31 codebase and swaps SHA-256 for **RandomX**, so a laptop or desktop is competitive and ASIC/GPU farms get no head start. Fair launch, no premine, no presale. Windows, Linux and macOS wallet with built-in mining.

**[Website](https://bloz.org)** · **[Explorer](https://explorer.bloz.org)** · **[Pool](https://pool.bloz.org)** · **[Bridge](https://bridge.bloz.org)** · **[Discord](https://discord.gg/FbJzrwAU2W)** · **[Telegram](https://t.me/+OQfWSKdVG8k3ZWRk)**

---

## Quick start

1. **Download the wallet** from the [latest release](https://github.com/Rexemre/blockzero-core/releases/latest)
   - Windows: `blockzero-windows-x64-setup.exe` (one-click installer)
   - Linux: `.AppImage` or `.tar.gz` (x64 and arm64)
   - macOS (Apple Silicon): `macos-arm64.tar.gz`
2. **Open the wallet, go to the *Mining* tab (Alt+5), press *Start mining*.** Mined coins arrive in the same wallet; the payout address is created for you.

That is all you need. Want more control? Use [XMRig on the pool](https://github.com/Rexemre/blockzero-docs/blob/main/how-to-mine.md), [solo mining](https://github.com/Rexemre/blockzero-docs/blob/main/how-to-mine.md#pool-vs-solo--which-should-i-pick) with your own node, or build from source (below). Mining uses electricity and warms your computer; stop any time.

---

## What is Block Zero?

An independent layer-1 blockchain with its own genesis block, rules and coin (**BLOZ**). It keeps what makes Bitcoin solid — UTXO model, script, SegWit, Taproot, the wallet, the P2P network — and changes how blocks are mined.

- **RandomX proof-of-work.** The CPU-optimized algorithm also used by Monero. It needs large fast memory and general-purpose instructions, which suits ordinary processors and is hostile to ASICs and GPUs.
- **Fair launch.** Mined openly from block 1: no premine, no presale, no team allocation at launch. A share of every block (20 % by default, 10 % consensus minimum) goes to the publicly auditable [Development Fund](https://bloz.org/community/fund/).
- **Bitcoin Core engine.** Tracks upstream Bitcoin Core v31 ([UPSTREAM.md](UPSTREAM.md)).
- **Built-in mining.** The wallet downloads a checksum-verified XMRig build and mines to the official pool, or you point any RandomX miner at the pool or your node.

Block Zero is not Bitcoin and not a token on someone else's chain.

## Chain parameters

| Property | Value |
|---|---|
| Consensus engine | Bitcoin Core v31 (UTXO, SegWit, Taproot) |
| Proof-of-work | RandomX (CPU-friendly, ASIC/GPU-resistant) |
| Block time | 10 minutes (target) |
| Difficulty retarget | every **72 blocks** (~12 hours) |
| Initial block reward | 50 BLOZ |
| Halving | every 210,000 blocks |
| Maximum supply | 21,000,000 BLOZ |
| Coinbase maturity | 100 blocks |
| Smallest unit | **rex** — 1 BLOZ = 100,000,000 rex (8 decimals) |
| Ticker | BLOZ (mainnet) · TBLOZ (testnet; smallest unit trex) |
| Address prefix (bech32) | `bz1…` (mainnet) · `tbz1…` (testnet) |
| P2P / RPC port | 8210 / 8211 (mainnet) · 18210 / 18211 (testnet) |
| Mainnet genesis | `44c1a8c852b3eda21966e1ddb6b0807e22488dffe8a270bf24bf1fa2d66c13bd` (2026-06-06 06:06:06 UTC) |
| Testnet genesis | `7462293eec16a92c54a74362af6825688135e2955250024dcc3668ff4f55cfce` ([details](artifacts/genesis/testnet.json)) |

Public seed: `217.160.46.61:8210`. Live chain data: [explorer.bloz.org](https://explorer.bloz.org).

## Ways to mine

| Method | Best for | Guide |
|---|---|---|
| Wallet *Mining* tab | Beginners, one click | [How to use the wallet](https://github.com/Rexemre/blockzero-docs/blob/main/how-to-use-wallet.md) |
| Pool with XMRig (`pool.bloz.org:3334`, algo `rx/blockzero`, 0 % pool fee, PPLNS) | Steady payouts, any CPU | [How to mine BLOZ](https://github.com/Rexemre/blockzero-docs/blob/main/how-to-mine.md) |
| Solo with your own node | Running your own infrastructure | [Node guide](https://github.com/Rexemre/blockzero-docs/blob/main/node-guide.md) |

Do not mine inside WSL2: RandomX runs roughly 10× slower there.

## Ecosystem

| | |
|---|---|
| [Pool](https://pool.bloz.org) | RandomX pool, PPLNS, paid out automatically to your `bz1…` address |
| [Explorer](https://explorer.bloz.org) | Blocks, transactions, addresses, network charts |
| [Bridge](https://bridge.bloz.org) | Wrap BLOZ 1:1 into wBLOZ (BEP-20) on BNB Smart Chain and back |
| [Staking](https://bloz.org/staking/) | Staking on bloz.org |
| [Game Hub](https://bloz.org/games/) | Games on bloz.org, e.g. [Plappy](https://bloz.org/plappy/) |
| [Fund transparency](https://bloz.org/community/fund/) | Income and payments of the development fund |

## Build from source

```bash
git clone --recurse-submodules https://github.com/Rexemre/blockzero-core.git
cd blockzero-core
cmake -B build
cmake --build build -j$(nproc) --target bitcoind bitcoin-cli bitcoin-qt
```

See [doc/build-unix.md](doc/build-unix.md) and [doc/build-windows-msvc.md](doc/build-windows-msvc.md). Binary names (`bitcoind`, `bitcoin-cli`, `bitcoin-qt`) are kept from upstream.

## Repositories

| Repo | Purpose |
|------|---------|
| **blockzero-core** (here) | Node, wallet, consensus, RandomX proof-of-work |
| [blockzero-docs](https://github.com/Rexemre/blockzero-docs) | Guides, specs, FAQ, changelog |
| [blockzero-ops](https://github.com/Rexemre/blockzero-ops) | Mining scripts, XMRig build, pool miner, seed/explorer runbooks |
| [blockzero-wallet](https://github.com/Rexemre/blockzero-wallet) | Wallet quick reference |
| [blockzero-bridge](https://github.com/Rexemre/blockzero-bridge) | BLOZ ↔ wBLOZ bridge contracts and relayer (BSC) |

## Contributing and security

See [CONTRIBUTING.md](CONTRIBUTING.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) and [SECURITY.md](SECURITY.md). Release history: [CHANGELOG.md](CHANGELOG.md).

*This is software documentation, not financial advice. Cryptocurrencies are volatile; mine and trade only what you can afford to lose.*
