# Rails Truth — RPC Reads and Direct Payment Verification

This document describes every JSON-RPC call OSTVELLE performs against Robinhood Chain mainnet (`4663`) and what each call verifies.

## Network parameters

| Field | Value |
| --- | --- |
| Network name | Robinhood Chain |
| Chain ID | `4663` (`0x1237`) |
| Native currency | Ether (`ETH`, 18 decimals) |
| Public RPC | `https://rpc.mainnet.chain.robinhood.com` |
| Block explorer | `https://robinhoodchain.blockscout.com` |

The server checks `eth_chainId` before trusting any read or preparing any payment. If the RPC endpoint reports any chain ID other than `4663`, the request fails immediately.

## Read-only status calls

For each shared contract (`SliceClaim` at `0xbdfda35a9ad5d5187aa42ac162faa332f390fe39` and `AnswerEscrow` at `0xca2402fc4c50b1617d8d70c2cc495945ea5e2723`), the server batches three read-only calls (cached 30 seconds):

| Method | Purpose | Displayed as |
| --- | --- | --- |
| `eth_getCode` | Confirms non-empty runtime bytecode (`code.length > 2`) | Live / No contract found |
| `eth_getBalance` | Reads current ETH balance in wei | Formatted ETH balance |
| `eth_call` (`receiptCount()`) | Selector `0x` + first 4 bytes of `keccak256("receiptCount()")` | Contract receipt count |

If any call in the batch fails or returns an error, live contract details are omitted rather than guessed or fabricated.

## Payment preparation (`POST /api/tx/prepare`)

Only `payWriter` produces a wallet transaction. Server-recorded actions (`openJob`, `closeJob`, `claimSquare`) are rejected by the transaction preparation route.

1. Verify `eth_chainId === 4663`.
2. Construct a plain native ETH transfer:
   - `from`: authenticated poster address (EIP-191 verified session)
   - `to`: chosen caption writer's address
   - `data`: `"0x"` (empty calldata; never a contract interaction)
   - `value`: exact job reward in wei (hex-encoded)
3. Dry-run with `eth_call` to catch obvious balance/execution errors before prompting the wallet.
4. Read `eth_getTransactionCount(from, "latest")` and store that integer as `prepared.nonce`.

## Payment verification (`POST /api/tx/confirm`)

When the poster submits a transaction hash, the server confirms it on-chain before writing a receipt:

1. Fetch `eth_getTransactionReceipt(hash)`.
   - Missing receipt: returns `{ state: "pending" }`.
   - `receipt.status !== "0x1"`: returns `{ state: "failed" }`.
2. Fetch `eth_getTransactionByHash(hash)` and require ALL five invariants:
   - `Number(tx.nonce) >= prepared.nonce` (prevents replaying an older transfer of the same amount to the same writer)
   - `tx.from.toLowerCase() === prepared.tx.from.toLowerCase()`
   - `tx.to?.toLowerCase() === prepared.tx.to.toLowerCase()`
   - `tx.input.toLowerCase() === "0x"` (matches `prepared.tx.data`)
   - `BigInt(tx.value) === BigInt(prepared.tx.value)`
3. Only after all checks pass is the receipt recorded and counted in `Stats` and `Receipts`.

## Why shared contracts are not used for payouts

- `SliceClaim` has no user withdrawal or reward-release path; ETH sent to it cannot be recovered.
- `AnswerEscrow` forwards funds only to `SliceClaim`, has no refund path, and on mainnet can only be triggered by its responder.
- Routing caption rewards directly from poster to writer keeps payouts simple, non-custodial, zero-fee, and independently verifiable on the block explorer.
