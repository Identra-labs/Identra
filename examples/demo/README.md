# Testnet demo credential

This directory contains one testnet demo credential. Every claim value is clearly fake and exists only to exercise the Merkle and presentation flow.

- `claims.json` contains five claims and their 32-byte salts.
- `presentation.json` reveals only `age_over_18` and `country`, with a proof for each.

The credential was issued as credential ID `1` in the credential registry documented in [../../docs/DEPLOYMENTS.md](../../docs/DEPLOYMENTS.md). The presentation root is the root stored on-chain for that credential.

## Verify

Install dependencies and build the SDK from the repository root:

```bash
npm ci
npm run build
```

Read the real root and status from the credential registry with the commands in `docs/DEPLOYMENTS.md`. The SDK verifier accepts the supplied root and status; it does not query the chain itself. The recorded result for this presentation is:

```json
{"proofsValid":true,"accepted":true,"status":"Valid","failedClaims":[]}
```

The JSON field meanings and proof-step rules are documented in [../../docs/PRESENTATION_FORMAT.md](../../docs/PRESENTATION_FORMAT.md).
