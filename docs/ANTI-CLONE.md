# Anti-Clone Verification Guide

This checklist explains how to verify official OSTVELLE addresses, transactions, and channels without trusting third-party messages.

## 1. Official address rule

- The live **Contracts** page (`/app/contracts`) is the sole canonical list of official addresses.
- Pre-launch, the OSTVELLE launch contract slot is intentionally empty (`Revealed at launch`). Any address shared elsewhere before that reveal is not official.
- Do not copy addresses from social replies, direct messages, screenshots, or unverified aggregators.

## 2. Shared read-only rail contracts (do not send funds)

Compare every character (case-insensitive hex or EIP-55 checksum):

- `SliceClaim`: `0xbdfda35a9ad5d5187aa42ac162faa332f390fe39`
- `AnswerEscrow`: `0xca2402fc4c50b1617d8d70c2cc495945ea5e2723`

Both addresses are displayed for read-only status inspection only. Sending ETH to either contract is irreversible and does not fund any job or pay any writer.

## 3. Verifying a `payWriter` signature prompt

When paying a writer from your wallet, check all four fields in your wallet confirmation prompt:

| Field | Expected value | Red flag |
| --- | --- | --- |
| Network / Chain ID | Robinhood Chain (`4663`) | Any other chain ID |
| Recipient (`to`) | Exact wallet address of the writer whose caption you picked | Any contract address, `SliceClaim`, `AnswerEscrow`, or unfamiliar wallet |
| Data (`input`) | Empty (`0x`) | Non-empty calldata, approval, `setApprovalForAll`, or contract call |
| Value | Exact job reward in ETH | Any mismatch with the job's stated reward |

## 4. Verifying a sign-in prompt

OSTVELLE sign-in uses free off-chain EIP-191 `personal_sign`. A legitimate sign-in message:
- Contains the exact site host, your wallet address, chain ID `4663`, and a fresh one-time nonce.
- States explicitly that the signature is free and moves no funds.
- Never requests a transaction, allowance, permit (`eth_signTypedData` spend approval), or recovery phrase.

## 5. Reporting impersonators or security issues

Report clone sites, forged contract claims, or security vulnerabilities through GitHub **Private vulnerability reporting** on this repository.
