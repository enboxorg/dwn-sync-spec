# DWN Sync Protocol Test Vectors

Language-agnostic, deterministic JSON conformance test vectors for the
[DWN Sync Protocol Specification](https://dwn-sync-spec.pages.dev).

All messages are signed by offline `did:jwk` identities from
[`dwn-spec/test-vectors/identities.json`](https://github.com/enboxorg/dwn-spec/blob/main/test-vectors/identities.json).

## Files

| File | Coverage |
|---|---|
| [`fingerprints.json`](./fingerprints.json) | `SHA-256(UTF-8(messageCid))` contributions, XOR composition & self-inverse removal, empty-set fingerprint (`00..00`), and live `MessagesQuery` fingerprints across global (`""`), `module:`, `perm:`, multi-module sets, and omitted built-in / narrowed filters |
| [`replicated-admission.json`](./replicated-admission.json) | Live `applyReplicatedMessage` scenarios covering `Applied`, `Applied` (`ancestryOnly: true`), completion moving feed position across two nodes (preserving CID & fingerprint, cursor replay, and post-completion `RecordsRead`), `Duplicate` (`materialized: true`), `Superseded` (`currentWriteMaterialized: true`), `Incomplete` (`Module`, multi-level `Ancestor` + `Parent`, `InitialWrite`, Permissions revocation `Grant`), `Deferred` (`tenant-inactive`), and `Invalid` |
| [`replication-support.json`](./replication-support.json) | Live `RecordsRead` with `includeReplicationSupport: true` on an encrypted role-authorized record returning ordered `support` entries (`ModulesConfigure`, ancestor, active role, audience, delivery) without `entry.data`, plus `400 RecordsReadReplicationSupportUnsupported` for a tenant read without a role |

## Scenario Format

Each scenario starts from one or more fresh, empty DWNs targeting `tenant` (multi-node scenarios list `nodes` and target each step with `node`; an inactive `TenantGate` is used when `tenantInactive: true`). Steps execute sequentially with `operation: "processMessage"`, `"applyReplicatedMessage"`, or `"queryFeedFromCursor"` (which injects a previously captured cursor via `cursorRef` into `descriptorTemplate` and signs with `signer` from `identities.json`), optional `dataBase64Url` / `dataPresent` / `includeMaterializationConfirmation`, optional `capturePositionAs` / `captureCursorAs` captures, and expected assertions under `expect`.
