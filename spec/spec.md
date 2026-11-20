
DWN Sync Protocol
==================

**Specification Status:** Draft

**Latest Draft:**
  https://dwn-sync-spec.pages.dev
<!-- -->

**Editors:**
~ [Liran Cohen](https://www.linkedin.com/in/itsliran/) (Enbox)

**Participate:**
~ [GitHub repo](https://github.com/enboxorg/dwn-sync-spec)
~ [File a bug](https://github.com/enboxorg/dwn-sync-spec/issues)
~ [Commit history](https://github.com/enboxorg/dwn-sync-spec/commits/main)

------------------------------------

## Abstract

The DWN Sync Protocol defines durable message-feed replication between
[Decentralized Web Nodes (DWNs)](https://dwn-spec.pages.dev) as an independent
companion profile layered on top of the core DWN interfaces and the
[DWN Transport Protocol](https://dwn-transport-spec.pages.dev).

Separating synchronization into a companion specification lets a conforming DWN
implement or upgrade sync strategies independently of its core message, module,
permission, and encryption semantics. This specification defines both:

1. **Node-Side Sync Extension Primitives** — optional capabilities exposed by a
   DWN node to support efficient causal replication (replication feed sequence
   semantics and `completeData` repositioning, XOR-fold replication fingerprints,
   structured replicated message admission via `applyReplicatedMessage`, and
   role-authorized replication-support closures via `RecordsRead`).
2. **Agent-Side Sync Protocol** — canonical sync scopes, deterministic link
   identities, followed foreign contexts with composed module extensions,
   bidirectional pull/push reconciliation, cursorless live sync, fault tolerance
   (quota blocks, deferred pulls, dead letters, repair), and the request-bounded
   `sync-next` progress-store profile.

## Status of This Document

DWN Sync Protocol is a _DRAFT_ specification under development by
[Enbox](https://enbox.org). It is a companion specification to the
[DWN Specification](https://dwn-spec.pages.dev), the
[DWN Transport Protocol Specification](https://dwn-transport-spec.pages.dev),
and the [Enbox Connect Protocol Specification](https://web5-connect-spec.pages.dev),
reflecting the current implementation in
[enboxorg/enbox](https://github.com/enboxorg/enbox) (`@enbox/dwn-sdk-js`,
`@enbox/dwn-server`, `@enbox/dwn-clients`, and `@enbox/agent`).

The key words "****MUST****", "****MUST NOT****", "****REQUIRED****",
"****SHALL****", "****SHALL NOT****", "****SHOULD****", "****SHOULD NOT****",
"****RECOMMENDED****", "****MAY****", and "****OPTIONAL****" in this document
are to be interpreted as described in [[spec:RFC2119]].

## Terminology

[[def:Replication Feed]]
~ The store-owned, monotonically ordered per-tenant commit sequence backing
`MessagesQuery` and `MessagesSubscribe` on a DWN node. Assigns a monotonic
decimal `seq` position to each unique committed `messageCid`.

[[def:Progress Token]]
~ A structured, source-local replay cursor `{ streamId, epoch, position, messageCid? }`
defined in the [DWN Specification](https://dwn-spec.pages.dev). Position
comparisons ****MUST**** be numeric (BigInt-safe) and valid only within the same
[[ref:Token Domain]].

[[def:Token Domain]]
~ The exact `(streamId, epoch)` pair scoping a [[ref:Progress Token]]. A token
from a different token domain is neither newer nor older and requires resetting
or re-establishing the baseline.

[[def:Progress Gap]]
~ A `410` error (`code: "ProgressGap"`) returned when a requested
[[ref:Progress Token]] cannot be resumed (`stream_mismatch`, `epoch_mismatch`,
`token_too_new`, `message_mismatch`, or `token_too_old`).

[[def:Replication Fingerprint]]
~ A 32-byte XOR fold over `SHA-256(UTF-8(messageCid))` encoded as a 64-character
lowercase hexadecimal string, maintained across immutable canonical domains to
detect convergence or divergence between replicas without transferring full
inventories.

[[def:Dependency Closure]]
~ A root DWN message together with the transitive set of prerequisite messages
(`ModulesConfigure`, `initialWrite`, parent/ancestor records, active role
records, permission grants, encryption control records, or prior record data)
required for a destination node to validate and admit the root.

[[def:Sync Scope]]
~ The canonical data selection synchronized by a replication link: `full`
(entire tenant feed), `moduleSet` (sorted union of non-core module roots), or
`context` (role-authorized foreign context).

[[def:Projection ID]]
~ A deterministic unpadded base64url SHA-256 digest of `{ scope, tenantDid, version }`
identifying one tenant-and-scope projection independently of endpoint URL and
authorization grants.

[[def:Authorization Epoch]]
~ A deterministic unpadded base64url SHA-256 digest capturing the authority
backing a replication link (`owner`, `delegate`, or `role`).

[[def:Direction Checkpoint]]
~ A durable [[ref:Progress Token]] persisted per replication link independently
for pull (remote → local) and push (local → remote). Servers never store durable
per-peer sync checkpoints.

[[def:Followed Sync Source]]
~ A durable local catalog entry (`FollowedSyncSource`) for a shared foreign
context, keyed by `id` (the accepted role record ID) and combining its local
`acceptanceId`, `sourceDid`, pinned `remoteEndpoint`, `actorDid`, `rootModule`,
`contextId`, `roles`, and verified root/composed `modules` scopes.

[[def:Materialization Confirmation]]
~ Positive local observation (requested via `includeMaterializationConfirmation: true`)
that an exact duplicate `RecordsWrite` (`Duplicate.materialized: true`) or a
newer current write (`Superseded.currentWriteMaterialized: true`) has stored
record data. Absence of confirmation is inconclusive.

## Architecture and Layering

This specification sits between core DWN message semantics and application
runtimes:

| Companion Specification | Responsibility |
|---|---|
| [DWN Specification](https://dwn-spec.pages.dev) | Core message schemas, modules, composition, permissions, encryption, `Records*`, `Modules*`, `Messages*`, and wire subscription primitives (`ProgressToken`, `SubscriptionMessage`) |
| [DWN Transport Protocol](https://dwn-transport-spec.pages.dev) | HTTP binary framing (`application/vnd.enbox.dwn-rpc`), WebSocket subscriptions & flow control, REST read routes, tenant registration, server forwarding, and Local Node Profile |
| **DWN Sync Protocol** (this document) | Node-side replication extensions (`completeData` feed semantics, XOR fingerprints, `applyReplicatedMessage`, `RecordsRead` replication support) and agent-side reconciliation, live sync, followed contexts, and fault tolerance |
| [Enbox Connect Protocol](https://web5-connect-spec.pages.dev) | Wallet-to-application delegation handshake, grant issuance, and owner authentication proofs |

This protocol uses durable ordered message feeds (`MessagesQuery`,
`MessagesSubscribe`, `MessagesRead`), role-authorized context support
(`RecordsRead` with `includeReplicationSupport: true`), and structured
replicated admission (`applyReplicatedMessage`). Legacy `MessagesSync` and
Sparse Merkle Trees are not used.

## Node-Side Sync Extension Primitives

Conforming DWN nodes participating in this sync protocol implement four
node-side extensions on top of core DWN processing.

### Ordered Replication Feed and Data Completion

A sync-capable DWN integrates a durable [[ref:Replication Feed]] directly into
its message store (`MessageStore extends ReplicationFeedReader`):

- **Monotonic sequence assignment**: Every newly stored unique `messageCid` for
  a tenant receives a monotonic decimal `seq` position (`"1"`, `"2"`, ...).
- **Idempotent duplicate inserts**: Re-inserting an already-stored `messageCid`
  returns `{ status: "duplicate" }` without allocating a new `seq`.
- **Atomic state transitions (`commitLatestState`)**: Inserting a newer message,
  demoting retained writes in place (preserving their original `seq`), deleting
  superseded intermediate rows, and folding all [[ref:Replication Fingerprint]]
  deltas occur in a single atomic commit.
- **Data completion repositioning (`completeData`)**: When a sole ancestry-only
  (dataless initial) `RecordsWrite` receives its data, the `RecordsWrite`
  handler validates the payload against the signed `dataCid`/`dataSize`,
  persists external data when larger than inline size (`> 30,000` bytes),
  constructs the promoted latest-state indexes, and invokes
  `MessageStore.completeData`. `completeData` atomically persists any inline
  `encodedData`, replaces indexes to promote `isLatestBaseState: true`,
  **moves the live feed row to a new sequence position (`head + 1`)**, updates
  the CID-to-sequence index and tenant head, and emits a wake notification. This
  ensures resumed feed readers observe the newly materialized payload while
  fresh replays see the completed record once.
- **Sparse positions**: Displaced or purged rows leave gaps in numeric `seq`
  values. Consumers ****MUST**** treat [[ref:Progress Token]] values as
  high-water cursors and ****MUST NOT**** infer missing messages from numeric
  gaps alone.
- **Token domain identity**:
  - `streamId` — first 8 bytes of `SHA-256(UTF-8(tenantDid))` encoded as a
    16-character lowercase hexadecimal string.
  - `epoch` — persisted generation identifier (UUID v4) that rotates on any
    destructive reset or non-compatible backend migration.
- **Store operations**:
  - `logRead(tenant, { cursor?, filters?, limit? })` — returns ordered `events`
    strictly after `cursor.position`, the resulting `cursor`, and `drained: boolean`.
  - `logBounds(tenant)` — returns `{ oldest: position "0", latest: head }` or
    `undefined` when `head === 0`.
  - `fingerprint(tenant, scopes)` — returns the XOR-folded digest across the
    requested immutable scopes.
  - `epoch()` — returns the current stream epoch.
- **Gap detection (`410 ProgressGap`)**: Feed readers reject unreplayable
  cursors with `reason` in `"stream_mismatch"`, `"epoch_mismatch"`,
  `"token_too_new"`, `"message_mismatch"`, or `"token_too_old"`.
- **Live wake delivery**: Implementations supporting live subscriptions
  (`RecordsSubscribe` / `MessagesSubscribe`) pair the durable feed with wake
  notifications (e.g., `DurableEventLog` with in-process `EventEmitter` or
  cross-tab `BroadcastChannel` wakes plus an idle redrain timer, default
  `30,000` ms, to bound dropped-wake latency).

### Replication Fingerprints

A [[ref:Replication Fingerprint]] is a 32-byte XOR fold over
`SHA-256(UTF-8(messageCid))` contributions for every retained feed entry in the
selected scope set, encoded as a 64-character lowercase hexadecimal string (an
empty scope yields 64 zero characters).

Because XOR folds are maintained incrementally on insert and delete, the
fingerprint domains associated with a stored row ****MUST**** remain immutable
across updates (attempting to mutate a row's fingerprint scopes fails with
`MessageStoreFingerprintScopeMutation`; this is why `PermissionsModule` and
`EncryptionModule` records are `$immutable: true`).

#### Maintained Fingerprint Domains

| Domain String | Included Feed Messages |
|---|---|
| `""` (global) | Every retained feed message for the tenant |
| `"module:<moduleUri>"` | Messages indexed with `module === <moduleUri>` |
| `"perm:<moduleUri>"` | `PermissionsModule` records tagged with `tags.module === <moduleUri>` |
| `"enc:<moduleUri>"` | `EncryptionModule` records tagged with `tags.module === <moduleUri>` |

#### Canonical Scope Selection (`computeFingerprintScopes`)

`Messages.computeFingerprintScopes(filters)` produces fingerprint scopes **only**
for canonical sync scopes:

- Empty `filters: []` → `[""]` (global domain).
- Non-empty `filters` where **every** filter is strictly `{ "module": "<uri>" }`
  and **none** of the URIs is a built-in core module
  (`https://identity.foundation/dwn/permissions` or
  `https://identity.foundation/dwn/modules/encryption`) → returns
  `["module:<uri>", "perm:<uri>", "enc:<uri>"]` for each unique module URI.
- **Fail-closed**: If any filter targets a built-in core module or specifies any
  narrower field (`interface`, `method`, `modulePath`, `modulePathPrefix`,
  `contextIdPrefix`, `messageTimestamp`), `computeFingerprintScopes` returns
  `undefined` and `fingerprint` is omitted from the reply.

#### Subscribe-Reply Head-Before-Fingerprint Invariant

On owner and delegate `MessagesSubscribe` requests, after registering the live
listener, the node captures:
1. `head` — current log head (or empty-log anchor `{ streamId, epoch, position: "0" }` omitting `messageCid` when `head === 0`), and
2. `fingerprint` — computed **strictly after** capturing `head`.

Capturing `head` before `fingerprint` guarantees that if a concurrent write
commits between the two reads, the fingerprint advances ahead of `head` and a
consumer observes a mismatch (triggering durable reconciliation) rather than a
silent false match. Role-authorized `MessagesSubscribe` replies omit both `head`
and `fingerprint`.

### Replicated Message Admission (`applyReplicatedMessage`)

Sync engines admit messages into local and remote DWNs via
`Dwn.applyReplicatedMessage(tenant, message, options?)` — exposed over HTTP and
WebSocket as JSON-RPC method `dwn.applyReplicatedMessage` (see the
[DWN Transport Protocol](https://dwn-transport-spec.pages.dev)).

#### Options

- **SDK (`Dwn.applyReplicatedMessage`)**:
  - `dataStream` — Optional raw binary data stream. Omitting `dataStream` on an
    initial `RecordsWrite` admits it as ancestry-only (`204` →
    `Applied { ancestryOnly: true }`).
  - `includeMaterializationConfirmation?: boolean` — When `true`, requests
    positive confirmation that local record data exists on `Duplicate` or
    `Superseded` outcomes.
- **JSON-RPC wire (`dwn.applyReplicatedMessage`)**:
  - Binary payload via HTTP binary framing, or unpadded base64url
    `params.encodedData` over WebSocket (rather than inline `message.encodedData`).
  - `params.ancestryOnly?: true` — Wire-only flag for data-less initial
    `RecordsWrite` admission (`RecordsWrite.isInitialWrite(message)` with
    `dataCid` and `dataSize >= 0` and no inbound payload). Validated at the
    server RPC boundary (and permits data-less `RecordsWrite` over WebSocket)
    before calling `dwn.applyReplicatedMessage` without `dataStream`.
  - `params.includeMaterializationConfirmation?: boolean` — Over network
    transport, `true` ****MUST**** be sent over HTTP authenticated via the Local
    Node Profile (see the
    [DWN Transport Protocol](https://dwn-transport-spec.pages.dev)).

#### `ReplicationApplyResult`

| `kind` | Additional Fields | Semantics |
|---|---|---|
| `Applied` | `ancestryOnly?: true`, `position?: ProgressToken` | Message was admitted (`202`, or `204` sets `ancestryOnly: true`). Completing an ancestry-only write returns `Applied` without `ancestryOnly` and with the new `position`. |
| `Duplicate` | `materialized?: true` | Exact `messageCid` is already stored (idempotent success). `materialized: true` is set when `includeMaterializationConfirmation: true` **or** a data-bearing duplicate replay confirms the exact record's data is present locally. |
| `Superseded` | `currentWriteMaterialized?: true` | Valid message beaten by newer state, an existing `RecordsDelete` (for which a valid beaten `RecordsWrite` is still stored non-latest to preserve tombstone visibility metadata), or a locally pruned ancestor (`isRecordPruned`). `currentWriteMaterialized: true` is set when `includeMaterializationConfirmation: true` confirms a newer current write has local data. |
| `Incomplete` | `missing: DependencyRef[]` | Destination lacks prerequisite dependencies required to validate or admit the message. |
| `Invalid` | `reason: string` | Terminally invalid for the destination (not retryable). |
| `Deferred` | `reason`: `"record-data-unavailable" \| "resolver-unavailable" \| "storage" \| "tenant-inactive"` | Temporary failure; retryable without immediate dead-lettering. |

#### Structured `DependencyRef` Types

Each `DependencyRef` carries optional `messageCid?: string` and
`terminal?: boolean`:

1. `Module` — `{ type: "Module", module: string }`: Missing governing or composed `ModulesConfigure`.
2. `InitialWrite` — `{ type: "InitialWrite", recordId: string, module?: string }`: Missing initial write for an update or delete.
3. `Parent` — `{ type: "Parent", recordId: string, module: string }`: Missing direct physical parent record.
4. `Ancestor` — `{ type: "Ancestor", recordId: string, module?: string }`: Missing ancestor record (`contextId` segments are layer-batched root-first into a single `Incomplete` reply; `module` is omitted if unmapped in the resolved module graph).
5. `Role` — `{ type: "Role", module: string, modulePath: string, recipient: string, contextPrefix?: string }`: Missing active module role record.
6. `Grant` — `{ type: "Grant", permissionGrantId: string }`: Missing invoked permission grant (including a missing grant referenced by a `grantKey` or `wrappedGrantKey` write).
7. `EncryptionControl` — `{ type: "EncryptionControl", module: string, modulePath: "$encryption/audience" | "$encryption/delivery", tags?, recipient? }`: Missing source-module encryption control record.
8. `RecordData` — `{ type: "RecordData", recordId: string, dataCid: string, module?: string }`: Missing prior record data required to admit a data-less update.

### Role-Authorized Context Bootstrap (`RecordsRead` Replication Support)

When a foreign participant syncs a shared context under a `moduleRole`, it may
lack the governing module graph, physical ancestor chain, author role records,
or encryption control records needed to admit a target record locally.

Setting `descriptor.includeReplicationSupport: true` on `RecordsRead` instructs
the source node to return a bounded [[ref:Dependency Closure]] bundle alongside
the matched record (live or deleted):

- **Strict prerequisite**: ****MUST**** be an authenticated context-scoped
  `moduleRole` invocation resolving to a concrete active role assignment
  (`roleRecordId` and non-empty `contextIdPrefix`), even if the requester is the
  tenant or the record is published. Otherwise the node ****MUST**** reject with
  status `400` (`RecordsReadReplicationSupportUnsupported`).
- **Payload handling**: On live records, `entry.data` is omitted and inline
  `encodedData` is detached from `entry.recordsWrite`; on deleted records,
  inline `encodedData` is detached from `entry.initialWrite`. Callers fetch
  record bytes separately when needed.
- **Reply shape**: Returns `roleRecordId` and
  `support: RecordsReadReplicationSupportEntry[]`, where each entry has
  `{ isLatestBaseState: boolean, message: GenericMessage, encodedData?: string }`:
  1. **Module closure**: Governing and active `ModulesConfigure` messages (up to
     **64** configs, including transitive `uses` dependencies, excluding
     built-in core modules).
  2. **Physical ancestors**: Initial writes for the target record's physical
     ancestor chain (excluding the target record itself; `isLatestBaseState: false`,
     dataless).
  3. **Active requester role**: The active role assignment record
     (`isLatestBaseState: true`, with inline `encodedData`) plus its initial
     write if updated (`isLatestBaseState: false`, dataless).
  4. **Author-role proofs**: Initial writes for any role records needed to
     replay role-authored messages in `[target, ...ancestors, delete?]`
     (`isLatestBaseState: false`, dataless).
  5. **Encryption control**: Current and envelope-referenced
     `$encryption/audience` records (up to **16**, with inline `encodedData`)
     plus, for live reads, the requester's matching `$encryption/delivery`
     record(s) for each audience record matching `(resolvedRole.module, resolvedRole.modulePath, contextId)`.
  Any support entry requiring inline data (`roleRecord`, `audienceRecord`, or
  `delivery`) whose payload exceeds `30,000` bytes causes `400`
  (`RecordsReadReplicationSupportUnsupported`).

## Sync Scopes, Link Identity, and Authorization

### Canonical Sync Scopes

Sync agents support three canonical [[ref:Sync Scope]] variants:

1. **`full`** (`{ kind: "full" }`) — Full tenant replication feed (`filters: []`).
2. **`moduleSet`** (`{ kind: "moduleSet", modules: NonEmptyStringArray }`) —
   Canonical deduplicated, sorted union of module-root feeds (`{ module: uri }`
   per module; `Messages.computeFingerprintScopes` fails closed and omits
   `fingerprint` if any filter targets a built-in core module).
3. **`context`** (`{ kind: "context", module: string, contextId: string, modulePaths: NonEmptyStringArray }`) —
   Role-authorized, pull-only foreign context feed
   (`{ interface: "Records", module, modulePath, contextIdPrefix: contextId }` per path).

### Deterministic Link Identity

An exact replication link is keyed by
`(tenantDid, normalizedRemoteEndpoint, projectionId, authorizationEpoch)`.
Both `projectionId` and `authorizationEpoch` are computed as unpadded
`base64url(SHA-256(UTF-8(canonicalSortedJson)))`:

- **`projectionId`** (`version: "replication-log-feed-v1"`):
  Hashes `{ scope: canonicalScope, tenantDid, version }`. Independent of
  endpoint URL and permission grant IDs.
- **`authorizationEpoch`** (`version: "messages-read-grants-v1"`):
  - `owner`: `{ kind: "owner", version }`
  - `delegate`: `{ delegateDid, grants: [{ dateExpires, dateGranted, id }, ...], kind: "delegate", version }`
  - `role`: `{ actorDid, kind: "role", moduleRole, roleRecordId, version }`

For owned projections (`owner` / `delegate`), the durable link identity is
endpoint-independent across replicas, while each endpoint maintains its own
independent pull and push checkpoints. For foreign role links (`role`),
`buildCurrentLinkIdentityKey` binds the exact pinned `remoteEndpoint` as foreign
authority proof.

### Authorization Modes

| Mode | Direction | Mechanism | Notes |
|---|---|---|---|
| **Owner** | Bidirectional (pull & push) | Owner signs `Messages*` directly | Supports `full` and `moduleSet` scopes |
| **Delegate** | Bidirectional (pull & push) | Target-issued `Messages.Read` permission grant(s) invoked via `permissionGrantIds` | Module-wide or unscoped grants; subtree grants (`modulePath` or `contextId`) are `metadataOnly` and excluded from both `full` and `moduleSet` sync scopes |
| **Role** | Pull-only | `moduleRole` on `MessagesQuery` / `MessagesSubscribe` + `RecordsRead(includeReplicationSupport: true)` (optionally using `authorDelegatedGrant` when a delegate acts for `actorDid`) | Exact `{ interface: "Records", module, modulePath, contextIdPrefix }` filters; never pushes to foreign DWNs |

## Followed Contexts and Composed Extensions

Foreign participants follow shared contexts via `followSource` using pull-only
role authorization:

1. **Bootstrap & verification**: Issues `RecordsRead` with
   `includeReplicationSupport: true` (and parallel data read when needed)
   against the candidate remote endpoint, trying context-root direct-child
   `$role: true` rules granting `read` in the module's `$actions` preference
   order (`context role preference`). Verifies and admits the root module graph,
   ancestor chain, active role assignment (`roleRecordId`), author role proofs,
   and `$encryption/audience` + `$encryption/delivery` records.
2. **Durable catalog (`FollowedSyncSource`)**: Persists a local catalog row
   keyed by `id` (the accepted role record ID) with:
   - `acceptanceId` — local handle-fencing lifetime (re-following after removal
     creates a new `acceptanceId` even if the role record ID `id` is unchanged).
   - `remoteEndpoint` — exact pinned host endpoint URL.
   - `sourceDid`, `actorDid`, `rootModule`, `contextId`, `roles` — foreign
     context identity and active role metadata.
   - `modules` — map containing the root module scope and any explicitly
     selected composed consumer module extensions (`$ref` attachments).
3. **Composed consumer module links**: Each selected composed consumer module
   receives its own `context` replication link pinned to the root's accepted
   `remoteEndpoint` only after verifying:
   - Its published `ModulesConfigure` graph and exact `$ref` attachment to the
     root context;
   - Readable paths (`resolveModuleRoleScope`) and any required delegated grants;
   - A live role feed probe (`MessagesQuery` with `moduleRole`, verifying
     `reply.roleRecordId`).
   Unavailable optional extensions are recorded as `null` in
   `FollowedSyncSource.modules` without blocking the root context.

## Reconciliation Protocol and Live Sync

### Checkpoint and Token-Domain Invariants

Implementations ****MUST**** enforce the following checkpoint rules:

1. Compare [[ref:Progress Token]] positions **only** when both `streamId` and
   `epoch` match. A token from another [[ref:Token Domain]] is neither newer nor
   older and requires resetting/re-establishing the baseline.
2. Advance a [[ref:Direction Checkpoint]] **only** after:
   - a durable-feed page (or its contiguous prefix) has settled,
   - a complete authenticated live socket event has passed the same closure
     admission policy, or
   - equal paired-subscription `{ head, fingerprint }` snapshots establish the
     initial baseline.
   A transport lifecycle event, `eose` marker, echo-suppression hit, or
   unprocessed socket cursor is **never** checkpoint evidence.
3. Validate persisted checkpoints prior to first query; reset invalid tokens and
   rebuild from durable feed inventory.

### Startup Paired Subscription Snapshot (Owner / Delegate)

On live sync startup for owner and delegate links:

1. Open cursorless `MessagesSubscribe` subscriptions on both the remote and
   local DWNs.
2. Compare their reply `{ head, fingerprint }` snapshots (captured after live
   listeners are active, with `head` captured before `fingerprint`).
3. If both replies include valid `head` tokens and identical defined
   `fingerprint` values (including matching 64-zero empty-scope fingerprints),
   commit both pull and push checkpoints immediately without paging
   `MessagesQuery`.
4. Otherwise run durable pull and push reconciliation from persisted
   checkpoints.

### Pull Flow (Remote → Local)

1. Page remote `MessagesQuery` (default `limit: 100`) strictly after the
   persisted pull [[ref:Direction Checkpoint]].
2. On initial or post-`410` reset owner/delegate diff pulls when local storage
   already holds CIDs, dynamically toggle `cidsOnly` (starting with
   `cidsOnly: true`, re-reading the page with `cidsOnly: false` when more than
   one entry is missing locally); resumed cursor pulls never use `cidsOnly`.
3. For missing messages, large payloads (`> 30,000` bytes), or missing
   `DependencyRef`s returned by local `Incomplete`:
   - On owner/delegate links, fetch CID-addressed entries and large payloads via
     `MessagesRead`, and resolve non-CID `DependencyRef`s via `ModulesQuery`
     (`Module`), `RecordsQuery` (`Parent`, `Ancestor`, `InitialWrite`, `Role`,
     `Grant`), `MessagesQuery` (`EncryptionControl`), and `RecordsRead`
     (`RecordData`).
   - On role links, fetch target closure bundles via `RecordsRead` with
     `includeReplicationSupport: true`.
4. Order each [[ref:Dependency Closure]] topologically before admission (up to
   `MAX_ADMISSION_PASSES = 128`) and admit locally via
   `Dwn.applyReplicatedMessage`.
5. Advance the pull checkpoint to `reply.cursor` once the entire page settles
   (holding the checkpoint at the page start if any root is deferred).

### Push Flow (Local → Remote)

1. Page local `MessagesQuery` strictly after the persisted push
   [[ref:Direction Checkpoint]].
2. Send entries to the remote endpoint via **`dwn.applyReplicatedMessage`**:
   - Over HTTP binary framing (`application/vnd.enbox.dwn-rpc`) for streaming
     data, large messages, or requests carrying `includeMaterializationConfirmation: true`,
     `signal`, or `timeoutMs`; or
   - Opportunistically over an already-connected pooled WebSocket for
     non-`RecordsWrite` messages, `dataSize === 0`, `ancestryOnly: true`, or
     small inline `params.encodedData` writes whose complete UTF-8 JSON-RPC
     frame is `<= 64 KiB` (see the
     [DWN Transport Protocol](https://dwn-transport-spec.pages.dev)).
3. Treat the remote DWN as the **dependency authority**: when the remote returns
   `Incomplete { missing }`, read the requested local dependencies (including
   ancestry-only initial writes where applicable), push them in dependency
   order, and retry the root.
4. Advance the push checkpoint after the page (or its settled contiguous prefix)
   succeeds or transitions into tracked quota blocks.

### Live Sync, Settle Checks, Echo Suppression, and Drain

- **Cursorless live subscriptions**: Live remote pull and local push
  `MessagesSubscribe` streams open and reconnect **cursorless** (never relying
  on cursor-mode WS catch-up replay). When the transport client reconnects
  (including browser `online` / `visibilitychange` wake health checks owned by
  `WebSocketDwnRpcClient`), its `reconnected` signal causes the agent to
  schedule durable pull and push reconciliation passes from persisted
  checkpoints to close any gap.
- **Direct live admission & coalesced push wakes**: Complete remote socket
  events (`isLatestBaseState !== undefined`) are admitted in order through the
  per-link serializer (`SyncLinkExecutor`), advancing the pull checkpoint per
  event and gating WebSocket `rpc.ack` on handler completion. Incomplete events
  or events arriving before baseline/during recovery coalesce a durable pull
  wake. Local live write events coalesce a durable push wake resuming from the
  push checkpoint.
- **Probe-first periodic settle checks**: Run every **5 minutes** (`"5m"`) by
  default. Owner/delegate links probe remote and local fingerprints
  (`cidsOnly: true, limit: 1`) first and reconcile whenever fingerprints diverge;
  role links (which carry no fingerprints) reconcile directly (serving as the
  durable backstop for sparse feeds and dropped wakes).
- **Bidirectional echo suppression**: Tracks recently pulled and pushed CIDs per
  `(tenantDid, messageCid, remoteEndpoint)` (60-second TTL, 10,000-entry cap per
  direction) to avoid immediate transfer loops without treating cache hits as
  checkpoint evidence.
- **Convergence drain (`drainTo`)**: Verifies two consecutive stable convergence
  snapshots before reporting complete.
- **Pull currentness**: Application-facing `ReplicationCurrentness` reports
  `"caught-up"` only when every selected link is live, online, and pull-current
  (baseline established and no pending pull work); otherwise `"syncing"` or
  `"error"`.

## Fault Tolerance: Quota Blocks, Deferred Pulls, Dead Letters, and Repair

These four mechanisms handle distinct failure classes and ****MUST NOT**** be
conflated:

1. **Quota blocks (remote push quota rejections)**:
   - Triggered when a remote DWN rejects a push with JSON-RPC `-32600` carrying
     `TenantMessageQuotaExceeded` or `TenantStorageQuotaExceeded`.
   - Persisted durably per link as active quota blocks with exponential probe
     backoff (**`30s`**, **`1m`**, **`5m`**, **`15m`**, **`30m`**), transitioning
     `RemoteSyncStatus.state` to `"quota-blocked"`.
   - Allows the push checkpoint to advance past blocked roots while retaining
     historical resolved-omission records (`supersededAt`) so fingerprint
     comparisons can account for intentionally omitted CIDs without triggering
     spurious mismatch resets.
   - Probed directly when due, independent of feed pagination.
2. **Deferred pulls (temporary remote pull admission failures)**:
   - Triggered when a remote root returns `Deferred` (e.g.,
     `record-data-unavailable`, `resolver-unavailable`, `storage`,
     `tenant-inactive`).
   - Holds the pull checkpoint until the root succeeds, disappears, or exceeds
     **24 hours**.
   - After 24 hours, ordinary owner/delegate links dead-letter the root with
     `errorCode: "Deferred"` and advance the checkpoint. **Role links never
     dead-letter deferred pulls.**
3. **Dead letters (permanent admission failures)**:
   - Keyed by `(tenantDid, messageCid, remoteEndpoint)` for terminal `Invalid`
     outcomes (or expired ordinary deferred pulls).
   - Automatically cleared (`clearDeadLetterForTenant`) if the same CID later
     succeeds.
4. **Bounded repair and pause policy**:
   - Transient failures trigger bounded repair (`DEFAULT_MAX_REPAIR_ATTEMPTS = 3`,
     backoff **`1s`**, **`3s`**, **`10s`**): closes subscriptions, reconciles
     from current checkpoints (resetting checkpoints **only** on
     `410 ProgressGap`), and reopens subscriptions.
   - Exhausting transient repair keeps the link in `"repairing"` (retried on
     periodic settle checks or explicit `retryRemoteNow`).
   - A link transitions to **`"paused"`** on:
     - terminal authorization or role loss,
     - explicit `pauseIdentity(...)` (e.g., confirmed inactive wallet Connect
       approval),
     - role-link integrity errors (`RoleReplicationSupportError`,
       `RoleFeedAdmissionError`, `FollowedSourceRoleRecordMismatchError`), or
     - **3 consecutive identical unexplained verified fingerprint mismatches**
       (each mismatch resets both checkpoints before re-reconciling).

## Request-Bounded Sync Engine (`sync-next` Profile)

In addition to the contiguous-checkpoint engine above, Enbox defines a
request-bounded checkpoint-and-queue engine (`sync-next`,
`SyncNextProgressStore` + `SyncNextRunner`) that prevents a single stuck record
from stalling feed pagination:

### Progress Store Model

Per exact link `(tenantDid, normalizedRemoteEndpoint, projectionId, authorizationEpoch)`
distinguished by a `lifetimeId`:
1. Independent `pullCheckpoint` and `pushCheckpoint` tokens.
2. **Inbound quarantine** (`SyncNextQuarantineEntry`): Retains a structured
   clone of unresolved remote feed entries after the pull checkpoint advances,
   subject to a **`1 MiB` (`1,048,576` bytes)** per-entry serialized UTF-8 cap
   and a tenant-wide hard bound of **`10,000` entries** and **`64 MiB`**
   serialized UTF-8 size (including rows retained after a link retires).
3. **Outbound delivery obligations** (`SyncNextDeliveryObligation`):
   Endpoint-specific receipts (source receipt, retry outcome, optional
   `writeRecordId`, `wasLatestBaseState` flag — never duplicating record bodies)
   bounded at **`10,000` rows per link**.

Feed-page preparation (`prepareSyncNextFeedPage`) verifies strictly ascending
source receipt order, and atomic page commits (`commitPullPage` /
`commitPushPage`) execute under a cross-context lock verifying exact
token-domain continuity, `(previous, checkpoint]` bounds, receipt uniqueness,
and mutually exclusive + exhaustive settled/retained dispositions before
advancing checkpoints. Full reset clears checkpoints *before* clearing pending
rows so an interrupted reset cannot keep a checkpoint covering deleted work.

### Four Bounded Primitives and Runner Budget

1. **One-page pull intake**: Queries at most **100** remote feed entries,
   verifies CIDs and inline data, admits roots using received + local support,
   and atomically commits settled entries + new quarantine rows. Missing bodies
   or remote dependencies enter quarantine without extra point reads.
2. **One-row quarantine retry**: Retries the oldest retained quarantine row
   (ordered by durable attempt timestamp), first requesting local
   [[ref:Materialization Confirmation]] (`includeMaterializationConfirmation: true`)
   before fetching from remote; settles only the selected root CID.
3. **One-page push intake**: Queries at most **100** local feed entries, pushes
   via `dwn.applyReplicatedMessage`, and commits settled receipts + outbound
   obligations. A handled current `RecordsWrite` atomically covers older
   same-record write obligations through that source position on that link
   (`RecordsDelete` does not cover prior writes because the newest pre-delete
   write governs tombstone visibility).
4. **One-row delivery retry**: Retries the oldest outbound obligation by reading
   from the local DWN by CID (sending non-latest initial writes as
   `ancestryOnly: true`), verifying link lifetime and attempt timestamp on
   settlement.

`SyncNextRunner` composes these four primitives per direction under a shared
keyed endpoint permit with a default remote-request budget of **`32`** and
minimum of **`3`** (giving feed pages the full budget when the pending queue is
empty, or roughly half while reserving minimum attempt capacity — `2` requests
for role quarantine, `1` for ordinary pending recovery — with feed pages always
running before pending retries so a pathological record cannot starve fresh
traffic).

## Security Considerations

1. **End-to-end message integrity**: Replication feeds and sync relays are
   untrusted carriers. Every admitted message is re-verified by the destination
   DWN (CID recomputation, JWS signature verification, module rules, grants, and
   `encryptionCid` binding).
2. **Point-of-use verification**: Sync engines ****MUST NOT**** treat cached
   connectivity flags, unprocessed socket cursors, echo-suppression hits, or
   out-of-domain fingerprints as proof of convergence or delivery.
3. **Materialization confirmation privilege boundary**:
   `includeMaterializationConfirmation: true` reveals local data presence and is
   therefore restricted over network transport to authenticated Local Node
   Profile HTTP connections (see the
   [DWN Transport Protocol](https://dwn-transport-spec.pages.dev)).
4. **Role-link isolation**: Foreign role links are strictly pull-only, bind the
   pinned `remoteEndpoint` via `buildCurrentLinkIdentityKey`, validate active
   `roleRecordId` on every feed probe and bootstrap read, and never dead-letter
   deferred pulls prematurely.
5. **Quarantine trust boundary**: Local quarantine stores hold cloned feed
   entries within the same local storage trust boundary as the local DWN and
   re-validate CIDs and inline bytes on retry before DWN admission.
6. **Resource exhaustion bounds**: Bounded page sizes (`100`), bounded admission
   passes (`128`), bounded `RecordsRead` support bundles (`64` module configs,
   `16` audience records), bounded echo caches (`10,000`), and hard
   quarantine/obligation caps (`1 MiB` per entry, `10,000` rows / `64 MiB`
   tenant quarantine, `10,000` obligations per link) prevent unbounded memory
   or disk growth from malicious peers.

## Normative References

[DWN Specification](https://dwn-spec.pages.dev)
~ Enbox Decentralized Web Node Specification.

[DWN Transport Protocol Specification](https://dwn-transport-spec.pages.dev)
~ Enbox Decentralized Web Node Transport Protocol Specification.

[Enbox Connect Protocol Specification](https://web5-connect-spec.pages.dev)
~ Enbox Connect Protocol Specification.

[[spec:RFC2119]]
~ [Key words for use in RFCs to Indicate Requirement Levels](https://datatracker.ietf.org/doc/html/rfc2119). S. Bradner. March 1997.

[[spec:RFC4648]]
~ [The Base16, Base32, and Base64 Data Encodings](https://datatracker.ietf.org/doc/html/rfc4648). S. Josefsson. October 2006.

[[spec:RFC8259]]
~ [The JavaScript Object Notation (JSON) Data Interchange Format](https://datatracker.ietf.org/doc/html/rfc8259). T. Bray. December 2017.
