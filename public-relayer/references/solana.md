# Public Relayer — Solana Sponsored Transactions

Gas abstraction on Solana: the user signs a transaction whose **fee payer is the relayer**, and pays the network fee in an SPL token (USDC) with a transfer inside the same transaction. The user needs no SOL. Read this when the client builds Solana transactions; the EVM 7710 flow in `SKILL.md` does not apply here.

Endpoint: the same JSON-RPC URL as EVM (`POST /relayers`). Solana devnet runs on the Dev relayer, `https://relayer.1shotapi.dev/relayers`; Solana mainnet on `https://relayer.1shotapi.com/relayers` once it is enabled there (check `relayer_getCapabilities`).

## Contents

- [Methods](#methods)
- [Flow](#flow)
- [Transaction rules](#transaction-rules)
- [Units](#units)
- [Status and webhooks](#status-and-webhooks)
- [Errors](#errors)
- [Example (`@solana/kit`)](#example-solanakit)

## Methods

| Method | Purpose |
| --- | --- |
| `relayer_getCapabilities(["solana:devnet"])` | The fee payer, accepted payment tokens with their fee receiver token accounts, and limits. |
| `relayer_getFeeData({ chainId, token })` | A rate quote (`rate` = token units per SOL, `minFee`, signed `context`) before a transaction exists. |
| `relayer_estimateSolanaTransaction({ chainId, transaction, token? })` | Policy check, exact fee, required payment and a signed quote for a built transaction; simulates on the platform. Stores nothing. |
| `relayer_sendSolanaTransaction({ chainId, transaction, context?, taskId?, destinationUrl?, memo? })` | Submits the user-signed transaction. Returns a `taskId`. |
| `relayer_getStatus({ id, logs })` | Same method as EVM; works for Solana tasks. |

Chain ids are `SolanaChainId` strings: `"solana:mainnet"`, `"solana:devnet"` (`"solana:testnet"` gives `4206`).

Capabilities result for a Solana chain:

```ts
type SolanaCapability = {
  feePayer: string; // base58; set as the transaction's fee payer
  tokens: Array<{
    mint: string;
    symbol: string;
    decimals: number;
    tokenProgram: string; // SPL Token program
    feeReceiverTokenAccount: string; // the payment transfer's destination
  }>;
  limits: {
    maxComputeUnitLimit: number;
    maxComputeUnitPrice: string; // micro-lamports per CU (legacy, v0)
    maxPriorityFeeLamports: string; // total priority fee (v1)
    maxSignatures: number; // required signatures, the fee payer's included
  };
};
```

Estimate result:

```ts
type SolanaEstimate = {
  success: boolean; // platform simulation; amounts and context are filled either way
  feePayer: string;
  feeLamports: string; // network fee the relayer pays
  paymentTokenAddress: string; // mint
  requiredPaymentAmount: string; // token atoms; put this in the transfer
  context: string; // signed quote; pass to send
  error: string | null; // why the simulation failed
};
```

## Flow

1. **Capabilities**: read `feePayer`, the token and its `feeReceiverTokenAccount`, and `limits`. Cache per session.
2. **Build** a message (legacy, v0 or v1) with:
   - fee payer = `feePayer`;
   - a Compute Budget `SetComputeUnitLimit`, and `SetComputeUnitPrice` for legacy and v0 (v1 sets both in its message config), within `limits`;
   - your app's instructions;
   - a top-level SPL `TransferChecked` (or `Transfer`) from the user's token account to `feeReceiverTokenAccount`, with a placeholder amount such as `1`.
3. **Estimate** with the unsigned (or user-signed) transaction. If `success` is false, read `error` and fix the transaction; an expired blockhash means fetch a new one.
4. **Rebuild** with `amount = requiredPaymentAmount` (same blockhash or a fresh one).
5. **Sign as the user only.** Leave the fee payer's signature slot empty (`partiallySignTransaction` in `@solana/kit`). Every other required signer must sign.
6. **Send** with `context` from the estimate, within the quote's lifetime (~30 s) and before the blockhash expires (~60–90 s).
7. **Track** with `relayer_getStatus` every 2 s or a `destinationUrl` webhook. Solana is fast: a task often goes from Pending straight to Confirmed between polls.

## Transaction rules

The relayer rejects (on estimate and send) a transaction that:

- does not decode, or exceeds 1232 bytes (4096 for v1) — `-32602` / `4207`;
- has a different fee payer — `-32602`;
- uses the fee payer in any instruction (as a source, authority or writable account) — `-32602`;
- needs more than `maxSignatures` signatures, has no compute unit limit, or exceeds the compute limits — `-32602`;
- has no payment transfer to a fee receiver, pays in another token, or loads the payment accounts from an address lookup table — `4202` / `-32602`;
- references a sanctioned account — `4215`.

Send also checks:

- every signature except the fee payer's is present and valid — `4201`;
- the payment is at least the required amount at the `context` rate (without `context`, at the current rate) — `4200`;
- the quote is unexpired and for this chain — `4204` / `4217`;
- the task id is valid and new, and the same message is not already in flight — `4213` / `4214`.

## Units

- `feeLamports`: lamports (10⁻⁹ SOL). Fee = 5,000 per signature + `ceil(CU limit × CU price / 10⁶)` for legacy and v0, or + the total priority fee for v1. A plain transfer with a 20,000 CU limit at 1,000 µlamports and two signatures costs 10,020 lamports.
- `requiredPaymentAmount`: token atoms (integer string, safe for `BigInt`). It is at least `minFee`, which `getFeeData` reports as a human decimal (`"0.01"`), not atoms.
- `rate`: payment token per SOL.

## Status and webhooks

`relayer_getStatus` for a Solana task:

| Code | Meaning for Solana |
| --- | --- |
| 100 Pending | Accepted, not yet broadcast. |
| 110 Submitted | Broadcast; `hash` is the base58 signature. Often skipped by polling. |
| 200 Confirmed | Landed and succeeded. `receipt.transactionHash` is the signature, `receipt.gasUsed` is the fee in lamports, `receipt.blockHash` and `receipt.blockNumber` are `null`. |
| 400 Rejected | Never landed (refused by the policy or simulation, or the blockhash expired). No fee or payment was charged; `message` says why. Build, sign and send a new transaction. |
| 500 Reverted | Landed and failed on chain. The payment transfer rolled back with the transaction; `message` holds the program error. |

With `destinationUrl`, the relayer sends one signed webhook when the task reaches a final state: `type` `0` for Confirmed, `1` for Rejected or Reverted (check `data.status`). There is no Submitted webhook for Solana. Verification is the same as EVM (JWKS, sorted-key JSON, Ed25519); see `schemas.md`.

## Errors

The estimate and send methods share a per-IP rate limit counted per JSON-RPC call (a batch of n costs n). Over it, every request in the body gets `4203` with `data.retryAfterSeconds`; wait that long. `getCapabilities`, `getFeeData` and `getStatus` are not limited.

| Code | Typical fix |
| --- | --- |
| -32602 | Fix the transaction shape (fee payer, compute budget, payment transfer, size). |
| 4200 | Rebuild the transfer with `requiredPaymentAmount` from a fresh estimate. |
| 4201 | Sign with every required signer except the fee payer. |
| 4202 | Pay with a token from `relayer_getCapabilities`, to its `feeReceiverTokenAccount`. |
| 4203 | Back off for `data.retryAfterSeconds`. |
| 4204 | Re-estimate and send within ~30 s. |
| 4206 | Use a chain listed by `relayer_getCapabilities`. |
| 4214 | Omit `taskId`, or the same signed transaction was already sent: poll its task instead. |
| 4215 | The transaction references a sanctioned address. |

## Example (`@solana/kit`)

```ts
import {
  address,
  appendTransactionMessageInstructions,
  compileTransaction,
  createSolanaRpc,
  createTransactionMessage,
  getBase64EncodedWireTransaction,
  partiallySignTransaction,
  pipe,
  setTransactionMessageFeePayer,
  setTransactionMessageLifetimeUsingBlockhash,
  type KeyPairSigner,
} from "@solana/kit";
import {
  getSetComputeUnitLimitInstruction,
  getSetComputeUnitPriceInstruction,
} from "@solana-program/compute-budget";
import {
  findAssociatedTokenPda,
  getTransferCheckedInstruction,
  TOKEN_PROGRAM_ADDRESS,
} from "@solana-program/token";

const RELAYER = "https://relayer.1shotapi.dev/relayers";
const CHAIN = "solana:devnet";
const rpc = createSolanaRpc("https://api.devnet.solana.com");

async function relayer<T>(method: string, params: unknown): Promise<T> {
  const res = await fetch(RELAYER, {
    method: "POST",
    headers: { "content-type": "application/json" },
    body: JSON.stringify({ jsonrpc: "2.0", id: 1, method, params }),
  });
  const json = await res.json();
  if (json.error) throw new Error(`${method}: [${json.error.code}] ${json.error.message}`);
  return json.result as T;
}

export async function relaySponsored(user: KeyPairSigner) {
  const caps = await relayer<Record<string, any>>("relayer_getCapabilities", [CHAIN]);
  const { feePayer, tokens } = caps[CHAIN];
  const token = tokens[0];
  const [source] = await findAssociatedTokenPda({
    owner: user.address,
    mint: address(token.mint),
    tokenProgram: TOKEN_PROGRAM_ADDRESS,
  });
  const { value: lifetime } = await rpc.getLatestBlockhash().send();

  const build = async (amount: bigint) => {
    const message = pipe(
      createTransactionMessage({ version: 0 }),
      (m) => setTransactionMessageFeePayer(address(feePayer), m),
      (m) => setTransactionMessageLifetimeUsingBlockhash(lifetime, m),
      (m) =>
        appendTransactionMessageInstructions(
          [
            getSetComputeUnitLimitInstruction({ units: 20_000 }),
            getSetComputeUnitPriceInstruction({ microLamports: 1000n }),
            // ...your app's instructions here...
            getTransferCheckedInstruction({
              source,
              mint: address(token.mint),
              destination: address(token.feeReceiverTokenAccount),
              authority: user,
              amount,
              decimals: token.decimals,
            }),
          ],
          m,
        ),
    );
    // The user signs; the fee payer's slot stays empty for the relayer's platform to fill.
    const signed = await partiallySignTransaction([user.keyPair], compileTransaction(message));
    return getBase64EncodedWireTransaction(signed);
  };

  const estimate = await relayer<any>("relayer_estimateSolanaTransaction", {
    chainId: CHAIN,
    transaction: await build(1n),
  });
  if (!estimate.success) throw new Error(estimate.error);

  const taskId = await relayer<string>("relayer_sendSolanaTransaction", {
    chainId: CHAIN,
    transaction: await build(BigInt(estimate.requiredPaymentAmount)),
    context: estimate.context,
    memo: "order-1234",
  });

  for (;;) {
    const status = await relayer<any>("relayer_getStatus", { id: taskId, logs: false });
    if (status.status >= 200) return status; // 200 Confirmed, 400 Rejected, 500 Reverted
    await new Promise((r) => setTimeout(r, 2000));
  }
}
```

The relayer repository's `scripts/RelaySolanaSponsored.ts` runs this flow against devnet, including an expired-blockhash case.
