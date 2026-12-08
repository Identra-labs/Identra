# Presentation format

`examples/demo/presentation.json` uses the `identra-presentation-v1` format. It carries only the credential identifier, the claimed Merkle root, two or more revealed claims, the corresponding salts, and one proof per revealed claim.

```json
{
  "format": "identra-presentation-v1",
  "credential_id": 1,
  "claims_root": "<64 lowercase hex characters>",
  "revealed_claims": {
    "claim_key": "claim value"
  },
  "salts": {
    "claim_key": "<64 lowercase hex characters>"
  },
  "proofs": {
    "claim_key": [
      {
        "sibling": "<64 lowercase hex characters>",
        "is_left": false
      }
    ]
  }
}
```

`claims_root` is the 32-byte root recorded by `credential-registry.issue`. Each salt is 32 bytes and is encoded as lowercase hexadecimal. Each proof step contains a 32-byte sibling hash and `is_left`. When `is_left` is `true`, the sibling is the left child and the current hash is the right child. When it is `false`, the current hash is the left child and the sibling is the right child.

The SDK hashes a leaf as:

```text
SHA-256(0x00 || salt || len4(key_utf8) || key_utf8 || len4(value_utf8) || value_utf8)
```

It hashes an internal node as:

```text
SHA-256(0x01 || left_hash || right_hash)
```

Leaves are sorted by the UTF-8 bytes of their keys. An odd level duplicates its final node before hashing the next level. A verifier must fetch the credential root and status independently, convert the JSON proof steps to SDK `ProofStep` values, and call `verifyDisclosure`. A presentation is accepted only when all supplied proofs are valid, at least one claim is revealed, and the independently fetched status is `Valid`.
