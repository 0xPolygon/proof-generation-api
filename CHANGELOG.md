# proof-generation-api

## 2.1.3

### Patch Changes

- [#112](https://github.com/0xPolygon/proof-generation-api/pull/112) [`a8a0298`](https://github.com/0xPolygon/proof-generation-api/commit/a8a0298bb159f9309fc828b58717f335f6068623) Thanks [@MaximusHaximus](https://github.com/MaximusHaximus)! - Run on `@polygonlabs/maticjs` 4.1.0, which validates every contract read against the contract's ABI, and on `@polygonlabs/verror` 1.2.2 and `@polygonlabs/logger` 4.0.1, which keep RPC credentials out of logged and returned errors. Proof responses are unchanged.

## 2.1.2

### Patch Changes

- [#108](https://github.com/0xPolygon/proof-generation-api/pull/108) [`7a3e14e`](https://github.com/0xPolygon/proof-generation-api/commit/7a3e14e15fda83ae8d02432fed81584269791ef9) Thanks [@MaximusHaximus](https://github.com/MaximusHaximus)! - Runs on the stable 4.0.0 release of the PoS bridge SDK instead of a pre-release build; no change to responses.

## 2.1.1

### Patch Changes

- [#104](https://github.com/0xPolygon/proof-generation-api/pull/104) [`f46caf8`](https://github.com/0xPolygon/proof-generation-api/commit/f46caf815ac3ae1b6c81b733aae4d3747cb48a4d) Thanks [@MaximusHaximus](https://github.com/MaximusHaximus)! - Requests for a fast merkle proof over a block range wider than 65536 blocks now get an immediate `400` "Block range too large: end - start + 1 must be at most 65536" instead of being retried against every RPC provider. Exit-payload requests for the all-zero transaction hash get the existing `404` "Incorrect burn transaction" without any RPC call, and a transaction that every configured provider reports as unknown is now asked about once per provider rather than twice before the same `404` is returned.

## 2.1.0

### Minor Changes

- [#102](https://github.com/0xPolygon/proof-generation-api/pull/102) [`715ce53`](https://github.com/0xPolygon/proof-generation-api/commit/715ce53cee963cdb992b9a973dc1853286cdd0c6) Thanks [@MaximusHaximus](https://github.com/MaximusHaximus)! - Migrate to `@polygonlabs/maticjs` 4.0 (exact prerelease pin) from the frozen `@maticnetwork/maticjs` 3.x line. API responses are unchanged byte-for-byte, with one exception: an exit-payload request for a burn transaction that is still pending (submitted but not yet in a block) now gets an immediate `404` "Burn transaction has not been checkpointed yet", the same answer as for a mined burn awaiting its checkpoint. It used to fail after exhausting retries. Retry-warning log lines replace the `errorEvent` field (empty for SDK errors; the full error, including any RPC-library event, is still logged under `err`) with `errorType` (the SDK's legacy error type); `errorCode` now carries the name of the SDK condition behind the failure (for example `LogNotFoundInReceiptError`), or the RPC library's code for raw RPC failures as before.

## 2.0.4

### Patch Changes

- [#99](https://github.com/0xPolygon/proof-generation-api/pull/99) [`bb2c936`](https://github.com/0xPolygon/proof-generation-api/commit/bb2c9361891b58f80dd91f0147810507581b08e4) Thanks [@MaximusHaximus](https://github.com/MaximusHaximus)! - Requests with a malformed JSON body now get a `400` response with the parse error message instead of a `500`, and the failure is logged as a single structured JSON line rather than a multi-line plain-text stack trace.

## 2.0.3

### Patch Changes

- [#97](https://github.com/0xPolygon/proof-generation-api/pull/97) [`703e0b7`](https://github.com/0xPolygon/proof-generation-api/commit/703e0b771251146c6f0ffd96d0e87aef88dc607d) Thanks [@shan8851](https://github.com/shan8851)! - Reject exit-payload requests with 503 and a `Retry-After` header when a server is already handling too many, so other endpoints stay responsive under load.

## 2.0.2

### Patch Changes

- [#95](https://github.com/0xPolygon/proof-generation-api/pull/95) [`83e3d51`](https://github.com/0xPolygon/proof-generation-api/commit/83e3d51593f140699eedb7a151b693a7ba2b8eaf) Thanks [@shan8851](https://github.com/shan8851)! - Return 404 immediately for exit-payload requests whose event log is not in the burn transaction receipt instead of retrying, report exhausted RPC failures as 5xx instead of a misleading 404, limit concurrent receipt fetches, and fail slow RPC calls after 10s with a 20s overall retry budget so requests no longer hang for minutes.

  Also upgrades `@polygonlabs/logger` to 4.x and `@polygonlabs/verror` to 1.2.x, which redact RPC URLs from more error shapes before they reach logs.

## 2.0.1

### Patch Changes

- [#93](https://github.com/0xPolygon/proof-generation-api/pull/93) [`46e34fa`](https://github.com/0xPolygon/proof-generation-api/commit/46e34fae091213503156cf6219118c694d5d0ce2) Thanks [@shan8851](https://github.com/shan8851)! - Rebuild on Node 24.22.1, whose bundled trust store rejects certificate chains signed by the compromised eMudhra intermediate CA keys. No application code changes.

## 2.0.0

### Major Changes

- [#89](https://github.com/0xPolygon/proof-generation-api/pull/89) [`58a7e8b`](https://github.com/0xPolygon/proof-generation-api/commit/58a7e8bd4c7212544177f2c1e41ef6e530604c88) Thanks [@shan8851](https://github.com/shan8851)! - Remove the zkEVM proof-generation endpoints (`/zkevm/mainnet` and `/zkevm/testnet` routes) — the underlying chains are sunset and their infrastructure no longer answers. PoS (v1) endpoints are unchanged.

  ## Breaking changes
  - Removed `GET /api/zkevm/{network}/bridge`
  - Removed `GET /api/zkevm/{network}/merkle-proof`
  - Removed the `ZKEVM_MAINNET_URL` and `ZKEVM_TESTNET_URL` environment variables — they are no longer recognized configuration

### Patch Changes

- [#88](https://github.com/0xPolygon/proof-generation-api/pull/88) [`4c4cbf8`](https://github.com/0xPolygon/proof-generation-api/commit/4c4cbf8bdfe349e585d2c79126f9100d115f9ec1) Thanks [@shan8851](https://github.com/shan8851)! - Update @polygonlabs/logger to 3.x, which sanitises RPC fetch errors so provider URLs with token query strings never reach logs or serialised error output.

## 1.0.5

### Patch Changes

- ad94c34: Fix exit proofs failing on-chain for Bor state-sync transactions, and
  harden the checkpoint binary search against edge cases and reorg races.

  Both fixes come from `@maticnetwork/maticjs@3.9.10`
  ([matic.js#465](https://github.com/0xPolygon/matic.js/pull/465)),
  adopted here by bumping the pin from `3.9.7` to `^3.9.10`.
  - Exit proofs derived from a Bor state-sync transaction (which always
    has `cumulativeGasUsed = 0`) now encode the receipt with the canonical
    RLP empty byte string (`0x80`) instead of the literal `0x00`. The
    buggy encoding previously made every such proof return `200 OK` here
    but revert on-chain with `INVALID_RECEIPT_MERKLE_PROOF`. `lst-api`
    has been carrying a client-side `fixExitProofEncoding` workaround
    for this; it can drop the workaround once this rolls.
  - The checkpoint binary search no longer returns a slot that does not
    actually contain the burn block. Previously a burn block past every
    existing checkpoint silently produced a proof embedding an unrelated
    header, and the two reads inside the search used different block
    tags, opening a race against an un-finalised checkpoint that could
    reorg out before submission. Both reads now use the same block tag
    and the converged slot is range-verified.

## 1.0.4

### Patch Changes

- ac53590: All routes now emit a structured debug log on every incoming request.

  Each entry includes the full set of parameters needed to replay the request — `burnTxHash`, `eventSignature`, `tokenIndex` for exit-payload routes; `blockNumber` for block-included; `start`/`end`/`number` for merkle-proof; `net_id`/`deposit_cnt` for zkEVM routes — as individual structured fields rather than interpolated strings. This makes them extractable from a Datadog log export CSV for corpus building during incident investigation.

## 1.0.3

### Patch Changes

- 3afcd07: Upgrade ethers from the hard-pinned 5.5.1 to ^5.8.0.

  The pin was introduced incidentally in a September 2025 commit that added eRPC request headers. There is no compatibility reason to stay below 5.8.0 — `@maticnetwork/maticjs-ethers` declares `"ethers": "^5.5.1"`, so 5.8.x is within its supported range, and the `StaticJsonRpcProvider({ url, headers })` constructor syntax used by this service is unchanged across the 5.x series.

## 1.0.2

### Patch Changes

- 9647a44: Enforce coupled RPC array length at startup; document provider-pairing constraint in README, .env.example, and CLAUDE.md
- 7de8ede: Fix memory leak causing OOMKill under load.

  Each proof generation request previously created new `ethers.js` provider instances and a `POSClient` on every attempt, including retries. These held HTTP connection pools and event emitters that the GC could not promptly reclaim, causing working-set memory to grow monotonically under concurrent traffic until the container hit its 2 GiB limit.

  Two changes address this:
  - **Provider singleton cache** — `POSClient` instances are now cached by RPC endpoint pair for the lifetime of the process. All requests and retries share the same initialised client rather than creating new ones.
  - **`StaticJsonRpcProvider` instead of `JsonRpcProvider`** — the static variant makes no background block-polling calls and holds no cached chain state, making it safe to keep alive indefinitely. The regular provider's 4-second polling loop was accumulating memory in long-lived cached instances.

  Additionally, the 1-second sleep between RPC retries has been removed. Retries switch to a different provider immediately — there is no reason to wait before trying a healthy endpoint.

- ee9fa21: Sync OpenAPI spec version with package.json; rewrite route descriptions to reflect current architecture
- 0cd3878: Replace Winston with the shared pino logger and migrate errors to VError.

  The logger now uses `@polygonlabs/logger` (pino-based), pre-configured for
  Datadog log ingestion and automatic Sentry capture on `logger.error({ err })`
  calls. Log fields are structured — the `err` key triggers VError cause-chain
  unwrapping and Sentry exception capture; other error fields are no longer
  silently swallowed.

  The custom `InfoError(type, message)` class is replaced with a
  `@polygonlabs/verror` hierarchy (`BlockNotIncludedError`, `IncorrectTxError`,
  `TxNotCheckpointedError`, `ZKEVMServiceError`). Error names are now visible in
  Sentry grouping rather than all appearing as a generic class.

## 1.0.1

### Patch Changes

- 4e5633e: Allow `http://` RPC URLs; enforce `https://` only for `rpc.polygon.tools`

## 1.0.0

### Major Changes

- 479c1bc: Migrate runtime and stack to current team standards.
  - **Node 24 native TypeScript** — removed Bun, ts-node, and tsx; the service now runs `.ts` files directly via Node 24's built-in type stripping. No transpile or build step required at runtime.
  - **Express v5** — upgraded from Express v4. Route handlers are now fully async-safe; unhandled promise rejections propagate correctly without wrapper middleware.
  - **OpenAPI spec** — Zod schemas serve dual duty as runtime validators and OpenAPI source of truth via `@asteasolutions/zod-to-openapi`. Interactive API docs served at `/docs` via `@scalar/express-api-reference`. Spec artifact committed at `openapi.json` and validated in CI.
  - **Environment validation** — `@t3-oss/env-core` with Zod validates all required env vars at startup; service fails fast on missing or malformed config rather than crashing at first use.
  - **Changesets release pipeline** — versioning, changelog, and Docker image publishing are now driven by changesets. Image tags are semver (e.g. `1.0.0`) rather than generated timestamps.
