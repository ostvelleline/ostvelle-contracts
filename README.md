# OSTVELLE Contracts — Mainnet Rails and Anti-Clone Policy

Documentation only. This repository contains no Solidity, no deployment scripts, no contract source, and sends no transactions. OSTVELLE does not deploy, fund, upgrade, or control any smart contract. It prepares direct native ETH transfers between wallets on Robinhood Chain mainnet (chain ID `4663`) and reads the public state of two existing shared contracts.

## Mainnet settlement truth (chain ID `4663`)

| Action | Execution path | Custody / reversibility |
| --- | --- | --- |
| `payWriter` | Direct native ETH transfer (`data: "0x"`) from poster wallet to chosen writer wallet on chain `4663` | Non-custodial; irreversible once mined |
| `openJob` | Server record only (no transaction) | Free; reward stays in poster's wallet |
| `closeJob` | Server record only (no transaction, after deadline) | Free; nobody paid |
| `claimSquare` | Server record only (no transaction) | Free; off-chain grid square |

Rewards are never locked in escrow while a job is open. A reward is an offer from the poster until a confirmed `payWriter` transaction is verified and listed in Receipts.

## Shared read-only mainnet contracts (chain ID `4663`)

OSTVELLE reads public status from two existing contracts deployed on Robinhood Chain mainnet:

| Contract | Address | Role in OSTVELLE | Fund safety warning |
| --- | --- | --- | --- |
| `SliceClaim` | `0xbdfda35a9ad5d5187aa42ac162faa332f390fe39` | Read-only status display (`eth_getCode`, `eth_getBalance`, `receiptCount()`) | Does not hold caption rewards. Funds sent here cannot be returned. |
| `AnswerEscrow` | `0xca2402fc4c50b1617d8d70c2cc495945ea5e2723` | Read-only status display (`eth_getCode`, `eth_getBalance`, `receiptCount()`) | Can only forward funds to `SliceClaim`; no refund path; on mainnet only its responder can trigger it. Do not send funds here. |

Neither contract was deployed by OSTVELLE, and activity on either contract is excluded from OSTVELLE's `Stats` and `Receipts`.

## Observed mainnet snapshot

Read-only JSON-RPC observation taken `2026-12-23` at Robinhood Chain mainnet (`4663`) block `144608466`. This is a historical snapshot, not a live value; query the chain directly for current state.

| Item | Observed value |
| --- | --- |
| Chain ID | `4663` (Robinhood Chain mainnet) |
| Block number | `144608466` |
| `SliceClaim` deployed | `true` (`8,586` bytes runtime bytecode) |
| `SliceClaim` ETH balance | `0.011716575928284363 ETH` (`11716575928284363` wei) |
| `SliceClaim` `receiptCount()` | `0` |
| `AnswerEscrow` deployed | `true` (`7,517` bytes runtime bytecode) |
| `AnswerEscrow` ETH balance | `0 ETH` (`0` wei) |
| `AnswerEscrow` `receiptCount()` | `0` |

## Anti-clone policy

Impersonators and clone contracts appear quickly around any pre-launch project. Follow these rules:

1. **Single official source.** An address is official only if it appears on OSTVELLE's live Contracts page (`/app/contracts`).
2. **Pre-launch state.** No OSTVELLE launch contract address or launch symbol has been published anywhere in these repositories. Any external contract claiming to represent OSTVELLE prior to official reveal on `/app/contracts` is unofficial.
3. **Never send ETH to shared rail contracts.** Both `SliceClaim` and `AnswerEscrow` are read-only reference contracts. Sending ETH to them does not pay a writer and cannot be refunded.
4. **Verify every payout in your wallet.** Before signing `payWriter`, verify chain ID `4663`, exact recipient address matching the chosen writer, exact ETH value matching the job reward, and empty calldata (`0x`).
5. **No recovery phrase.** OSTVELLE never asks for a seed phrase or private key.

See [docs/RAILS-TRUTH.md](docs/RAILS-TRUTH.md) for the exact RPC read/verify sequence and [docs/ANTI-CLONE.md](docs/ANTI-CLONE.md) for the full verification checklist.

## What this repository is not

- Not smart contract source code and not an audit. Where documentation and on-chain state disagree, on-chain state is authoritative.
- Not a deployment kit. No contract is deployed, upgraded, or funded by this repository.
- Not an announcement of a launch address or launch asset.

## License

MIT — see [LICENSE](LICENSE).
