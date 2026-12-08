# Testnet deployment and demo

This record contains the deployment and demo run completed on Stellar Testnet on 2026-12-08.

## Network and versions

- Network: `testnet`
- RPC URL: `https://soroban-testnet.stellar.org`
- Network passphrase: `Test SDF Network ; September 2015`
- Rust: `rustc 1.93.0 (254b59607 2026-01-19)`
- Target: `wasm32v1-none`
- Stellar CLI: `stellar 30.0.1 (f2a7b74175c34585f3b30a1abf42a2d41cbcc390)`
- Node.js: `v26.13.0`
- npm: `11.20.0`

## Contracts

The contracts were built with:

```bash
stellar contract build
```

The resulting Wasm hashes were:

- `identity_registry.wasm`: `2b2ad17890cfaad0c2af17ac2928093e232572c93ae4e3eb3520df8751a9b26d`
- `credential_registry.wasm`: `d65b4796600e992949ec96ee8448bf95bc8c8e8c66d249213b71eb68ee736b31`

Deployment commands:

```bash
stellar contract deploy \
  --wasm target/wasm32v1-none/release/identity_registry.wasm \
  --source-account identra-demo-admin \
  --network testnet \
  --alias identra-demo-identity

stellar contract deploy \
  --wasm target/wasm32v1-none/release/credential_registry.wasm \
  --source-account identra-demo-admin \
  --network testnet \
  --alias identra-demo-credential
```

Deployed contract IDs:

- Identity registry: `CD3AHBNMHXAWIKSA46IM2OIBXEU67INJAIBAGB3FYSZMT3HUNFYTLRRS`
- Credential registry: `CDUPEKKPSMHQEOHX4E3IICUN4ITF7RRRCLOCTZFYD7WMYXNONHPQ5EKB`

The named identities used were `identra-demo-admin`, `identra-demo-issuer`, and `identra-demo-holder`. Their private material is not part of this repository.

## Initialization and registration

The following state-changing commands were run with `--send=yes`:

```bash
stellar contract invoke --id CD3AHBNMHXAWIKSA46IM2OIBXEU67INJAIBAGB3FYSZMT3HUNFYTLRRS \
  --source-account identra-demo-admin --network testnet --send=yes -- \
  init --admin "$(stellar keys address identra-demo-admin)"

stellar contract invoke --id CDUPEKKPSMHQEOHX4E3IICUN4ITF7RRRCLOCTZFYD7WMYXNONHPQ5EKB \
  --source-account identra-demo-admin --network testnet --send=yes -- \
  init --admin "$(stellar keys address identra-demo-admin)"

stellar contract invoke --id CD3AHBNMHXAWIKSA46IM2OIBXEU67INJAIBAGB3FYSZMT3HUNFYTLRRS \
  --source-account identra-demo-holder --network testnet --send=yes -- \
  create_identity --owner "$(stellar keys address identra-demo-holder)" \
  --metadata_hash f82e5105c836c1d4b4bae0434d08fe11b137b77166cc51f68e7d5ac49911cafe

stellar contract invoke --id CDUPEKKPSMHQEOHX4E3IICUN4ITF7RRRCLOCTZFYD7WMYXNONHPQ5EKB \
  --source-account identra-demo-admin --network testnet --send=yes -- \
  add_issuer --issuer "$(stellar keys address identra-demo-issuer)"

stellar contract invoke --id CDUPEKKPSMHQEOHX4E3IICUN4ITF7RRRCLOCTZFYD7WMYXNONHPQ5EKB \
  --source-account identra-demo-issuer --network testnet --send=yes -- \
  register_schema --caller "$(stellar keys address identra-demo-issuer)" \
  --version 1 \
  --schema_hash 8d8878d16cd1a95e4753f4a43948b177ba056fc4c8820def4f4f08ba1ea33c94
```

Real transaction hashes:

- Identity initialization: `eaada5101d72d74bf09f4829f2cdbd85d786139468388f263bdff5e21c1a0e05`
- Credential initialization: `4f60408ece3ef02fac3c66bb011059ec84e41f6a0eae5e9bbb4c11ace87cdf5f`
- Identity creation: `cfd9742bfa1960c29f80919468f4071e47c7a1090f6dfeab8bb8496b77c50dd3`
- Issuer approval: `b5cd3e549427656a19b3d89146182f20e960c378928f83c40557d12caeeee351`
- Schema registration: `f6d41821683566e750e82d0e5cc535d2044587707808a6c8da12ad10f57f834d`

The real CLI return values included identity ID `1` and schema ID `1`.

## Demo credential

The five clearly fake claims, their salts, and the generated root are in [examples/demo/claims.json](../examples/demo/claims.json). The root is:

```text
641e90a5caef474b0d6aa3fdc951775b5674dddde0963db17fe1b36ba3d37c21
```

Exactly one credential was issued:

```bash
stellar contract invoke --id CDUPEKKPSMHQEOHX4E3IICUN4ITF7RRRCLOCTZFYD7WMYXNONHPQ5EKB \
  --source-account identra-demo-issuer --network testnet --send=yes -- \
  issue \
  --issuer "$(stellar keys address identra-demo-issuer)" \
  --subject "$(stellar keys address identra-demo-holder)" \
  --schema_id 1 \
  --claims_root 641e90a5caef474b0d6aa3fdc951775b5674dddde0963db17fe1b36ba3d37c21 \
  --expiry 1828273392
```

The real issue transaction hash was `342e39a7012893ddf837d174fc05169f4fd3db1a8bc3c7b90a260b9f07db4d21`, and the contract returned credential ID `1`.

Read-only CLI verification returned:

```json
{"claims_root":"641e90a5caef474b0d6aa3fdc951775b5674dddde0963db17fe1b36ba3d37c21","expiry":1828273392,"id":1,"issuer":"GBLQVBW3FE5IJVTQIGXFDLERWSZSJRAMSOCFDPOS42KY4H7LUY6EO6HX","revoked":false,"schema_id":1,"subject":"GCOAM7ZTLCKWKY4QOSMOCCFA72CYPGT4NOLXALUDKP6C423PPAF6UAN4"}
```

The `status` read returned:

```json
"Valid"
```

The two-claim presentation is in [examples/demo/presentation.json](../examples/demo/presentation.json). The SDK verification result, using the root and status returned by the CLI reads, was:

```json
{"proofsValid":true,"accepted":true,"status":"Valid","failedClaims":[]}
```

The SDK currently verifies supplied on-chain values; it does not fetch contract state itself. Therefore the chain reads above were performed with the Stellar CLI, then passed to the SDK verifier.
