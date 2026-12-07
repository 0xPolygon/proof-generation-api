---
'proof-generation-api': patch
---

Run on `@polygonlabs/maticjs` 4.1.0, which validates every contract read against the contract's ABI, and on `@polygonlabs/verror` 1.2.2 and `@polygonlabs/logger` 4.0.1, which keep RPC credentials out of logged and returned errors. Proof responses are unchanged.
