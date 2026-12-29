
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

A DID can be served by several
[Decentralized Web Nodes](https://dwn-spec.pages.dev): a node on each of the
owner's devices, and one or more hosted nodes. The DWN Sync Protocol keeps
those nodes in agreement. It also lets a participant keep a local copy of a
shared context that lives on someone else's node.

Sync is driven by a **sync client**, typically the agent that runs next to a
local node. The client reads each node's message feed, works out what the
other node lacks, and delivers it. Nodes do not talk to each other and keep no
record of who is syncing with them.

This specification has two parts:

1. **What a node provides** so that it can be synced: replication fingerprints, an operation that admits a replicated message and reports precisely why it could not, and an operation that gives a role holder everything needed to accept a record from a shared context.
2. **What a sync client does**: what it syncs, how it tracks progress, how it pulls and pushes, how it stays live, and how it handles failure.

## Status of This Document

DWN Sync Protocol is a _DRAFT_ specification under development by
[Enbox](https://enbox.org). It is a companion to the
[DWN Specification](https://dwn-spec.pages.dev), which defines the messages
and interfaces used here, and to the
[DWN Transport Protocol](https://dwn-transport-spec.pages.dev), which defines
how they are carried. It describes the behavior implemented in
[enboxorg/enbox](https://github.com/enboxorg/enbox): the node side by
`@enbox/dwn-sdk-js`, and the client side by `@enbox/agent`.

The key words "****MUST****", "****MUST NOT****", "****REQUIRED****",
"****SHOULD****", "****SHOULD NOT****", "****RECOMMENDED****", "****MAY****",
and "****OPTIONAL****" in this document are to be interpreted as described in
[[spec:RFC2119]].

Requirements on nodes are what interoperability depends on. For the sync
client, this document separates the rules that correctness depends on from the
reference implementation's tuning values, which are marked as defaults.

## Terminology

Terms defined in the [DWN Specification](https://dwn-spec.pages.dev) (tenant,
record, module, message feed, progress token, latest state, role, permission
grant) are used with the same meaning.

[[def:Sync Client]]
~ The software that moves messages between two nodes. It holds whatever
credentials the sync requires and keeps all sync state.

[[def:Local Node, Remote Node]]
~ The two nodes a [[ref:Sync Client]] keeps in agreement. The local node is
the one the client runs beside; the remote node is reached over the transport.

[[def:Token Domain]]
~ The pair `(streamId, epoch)` of a progress token. Positions can only be
compared within one token domain.

[[def:Replication Fingerprint, Fingerprint, Fingerprints]]
~ A 32-byte digest of the set of messages a node holds in some part of a
tenant's feed. Two nodes holding the same set have the same fingerprint.

[[def:Dependency, Dependencies]]
~ A message that must be stored on a node before another message can be
accepted there: its module's configuration, its parent record, the role record
or grant that authorizes it, and so on.

[[def:Closure]]
~ A message together with all the [[ref:Dependencies]] the destination lacks,
ordered so that each is delivered before the messages that need it.

[[def:Sync Scope]]
~ The part of a tenant's data that a [[ref:Replication Link]] covers.

[[def:Replication Link]]
~ One sync relationship: a tenant, a remote endpoint, a [[ref:Sync Scope]],
and the authority under which the client reads it.

[[def:Checkpoint]]
~ A progress token recording how far a [[ref:Replication Link]] has been
processed in one direction. Each link has a pull checkpoint, in the remote
node's token domain, and a push checkpoint, in the local node's.

## Overview

| Specification | Defines |
|---------------|---------|
| [DWN Specification](https://dwn-spec.pages.dev) | Messages, modules, permissions, encryption, the message feed, `MessagesQuery`, `MessagesSubscribe`, `MessagesRead` |
| [DWN Transport Protocol](https://dwn-transport-spec.pages.dev) | The JSON-RPC methods `dwn.processMessage` and `dwn.applyReplicatedMessage`, over HTTP and WebSocket |
| **DWN Sync Protocol** (this document) | Fingerprints, replicated admission, replication support, and the sync client's behavior |
| [Enbox Connect Protocol](https://web5-connect-spec.pages.dev) | How an application obtains the grants that let it sync as a delegate |

Sync rests on three properties of a node:

- Every stored message has a position in the tenant's message feed, so a client can ask for "everything after position N".
- Messages are self-authenticating. A node accepts a message on its own merits, whoever delivers it, and re-validates every message it is given. A sync client is never trusted.
- The outcome of processing a message does not depend on the order in which messages arrive, apart from needing a message's [[ref:Dependencies]] first. Two nodes that have accepted the same set of messages hold the same state.

So the client's task is set reconciliation: make each node hold the union of
both feeds, delivering each message after its dependencies.

## What a Node Provides

### Feed Requirements

A node ****MUST**** implement the message feed, `MessagesQuery`,
`MessagesSubscribe`, and `MessagesRead` as defined in the
[DWN Specification](https://dwn-spec.pages.dev). Sync depends in particular on
these properties:

- Storing a message, demoting or removing the messages it supersedes, and updating the affected [[ref:Fingerprints]] happen as one atomic change, so any single write never leaves the feed and its fingerprints inconsistent.
- Re-storing an existing message is a no-op with one exception: completing a sole, dataless ancestry-only initial `RecordsWrite` whose record has not advanced to a newer write or delete (if it has advanced, the write conflicts without changing state). Completion atomically stores the data, marks the record as latest base state, moves its feed entry to a new head position without duplicating it, notifies active subscribers, and leaves fingerprints unchanged (its `messageCid` and domains do not change).
- A `MessagesQuery` page is taken against the head of the feed as it stood when the query began. Entries committed later appear in a later page, never in the middle of this one.
- Positions are sparse, and vacating a position when a message is superseded, removed, or moved by completion never invalidates a `ProgressToken` at that position. A client ****MUST NOT**** conclude from a gap in positions that a message is missing.

### Replication Fingerprints

A [[ref:Fingerprint]] lets a client compare the message CIDs held by two nodes.

Each stored feed message contributes `SHA-256(UTF-8(messageCid))`. The
fingerprint of a set of messages is the bytewise XOR of their contributions,
written as 64 lowercase hexadecimal characters. The fingerprint of an empty set
is 64 zeros. Because XOR is its own inverse, a node maintains fingerprints
incrementally: it XORs a message's contribution in when the message is stored
and again when it is removed.

A node maintains one fingerprint per **domain**. Every stored feed message
belongs to the global domain and possibly to others:

| Domain | Contains |
|--------|----------|
| `""` (global) | Every stored feed message of the tenant |
| `module:<uri>` | Every message of module `<uri>`: its records, their deletes, and its configurations |
| `perm:<uri>` | Permissions module records whose `module` tag is `<uri>` |
| `enc:<uri>` | Encryption module records whose `module` tag is `<uri>` |

A grant about module `M` is thus in three domains: global,
`module:https://identity.foundation/dwn/permissions`, and `perm:M` (and
similarly an Encryption module record at
`https://identity.foundation/dwn/modules/encryption` tagged with `module: M` is
in global, `module:https://identity.foundation/dwn/modules/encryption`, and
`enc:M`). The domains of a message never change while it is stored, which is one
reason the records of the built-in modules are immutable.

#### Which Requests Return a Fingerprint

`MessagesQuery` and `MessagesSubscribe` replies carry a `fingerprint` only when
the request's `filters` select whole domains:

- `filters` is empty: the fingerprint of the global domain.
- Every filter has exactly one property, `module`, and none names a built-in module (`https://identity.foundation/dwn/permissions` or `https://identity.foundation/dwn/modules/encryption`): the XOR of the `module:`, `perm:`, and `enc:` fingerprints of each distinct module named. This is the set of messages such a request returns to a requester with full access.
- Any other `filters`: no fingerprint. A node ****MUST NOT**** return a fingerprint that does not describe exactly what the filters select.

Role-authorized requests never carry a `fingerprint`, and role-authorized
`MessagesSubscribe` replies omit `head` as well. When a tenant's feed is empty,
an owner or delegate `MessagesSubscribe` reply sets `head` to
`{ streamId, epoch, position: "0" }` (omitting `messageCid`).

A fingerprint describes what the *node* holds for those filters, not what the
requester is allowed to see. It establishes agreement on stored message CIDs
only — not on whether an ancestry-only initial `RecordsWrite` has been
completed with its data.

#### Order of Observation

When a reply carries both a feed position and a fingerprint, the node
****MUST**** read the position first: `cursor` before `fingerprint` in a
`MessagesQuery` reply, and `head` before `fingerprint` in a `MessagesSubscribe`
reply. If a message is committed between the two reads, the fingerprint then
describes more than the position does, which a client sees as a mismatch and
resolves by reconciling. The opposite order could report agreement while
hiding a message.

For `MessagesSubscribe`, both are read after the subscription is active, so
that every message after `head` reaches the subscriber.

### Replicated Message Admission

A sync client does not deliver messages with the ordinary processing
operation, because a status code cannot tell a client *what to do next*. It
uses **replicated admission**, which processes a message by exactly the same
rules but reports a structured outcome. The transport exposes it as the
JSON-RPC method
[`dwn.applyReplicatedMessage`](https://dwn-transport-spec.pages.dev#dwnapplyreplicatedmessage)
(see the [DWN Transport Protocol](https://dwn-transport-spec.pages.dev)).

Inputs:

- the tenant and the message;
- the record data, for a `RecordsWrite` that has any. Omitting the data of an initial write asks the node to accept it as an ancestor only (over JSON-RPC, callers pass `params.ancestryOnly: true`, which is required over WebSocket; see the transport specification);
- `includeMaterializationConfirmation` — ****OPTIONAL****. Asks the node to say whether it holds the record's data. Because the answer reveals local state, a node ****MUST**** honor it only for a caller it trusts as local (see the transport specification).

#### Outcomes

| Kind | Other Properties | Meaning | Client Action |
|------|------------------|---------|---------------|
| `Applied` | `position?`, `ancestryOnly?: true` | The message was stored | Count it as delivered |
| `Duplicate` | `materialized?: true` | The identical message was already stored | Count it as delivered |
| `Superseded` | `currentWriteMaterialized?: true` | The message is valid but the node already holds state that replaces it | Count it as delivered |
| `Incomplete` | `missing` | The node lacks one or more [[ref:Dependencies]] | Deliver them, then retry |
| `Deferred` | `reason` | The node cannot decide right now | Retry later |
| `Invalid` | `reason` | The node will never accept this message | Not retry |

- `position` is the progress token at which the message entered the feed.
- `ancestryOnly`, `materialized`, and `currentWriteMaterialized` ****MUST**** be literal `true` when present (never `false`).
- `ancestryOnly: true` reports that an initial write was stored without its data. Such a record is not readable until its data arrives; it exists so that its descendants can be validated.
- `materialized: true` and `currentWriteMaterialized: true` report that the node holds the data of this write, or of the newer write that replaced it. Their absence means only that the node did not confirm it.
- `Deferred.reason` is one of `tenant-inactive`, `resolver-unavailable`, `record-data-unavailable`, or `storage`.

#### How a Node Decides

1. If the tenant is not active on the node: `Deferred` (`tenant-inactive`).
2. If the message is structurally invalid: `Invalid`.
3. If the identical message is already stored: `Duplicate`. For a `RecordsWrite` that arrived with data, or when confirmation was requested, the node first inspects the record's current state:
   - the stored message is the sole, dataless initial write awaiting data and data was supplied: the node completes it and reports `Applied` with its new `position` (if a concurrent completion or newer write supersedes it before commit, the node reports unconfirmed `Duplicate`);
   - the stored message is the record's current write and its local data is verified present: `Duplicate` with `materialized: true`;
   - the message arrived with data, is the record's current write (or no current state exists for a non-initial write), and local data is absent or wrong size: `Deferred` (`record-data-unavailable`);
   - a different write is current, confirmation was requested, and the current write's local data is verified present: `Superseded` with `currentWriteMaterialized: true`;
   - storage fails while inspecting local state for a write arriving with data: `Deferred` (`storage`);
   - otherwise: unconfirmed `Duplicate` (when a newer write or delete is already current and confirmation was not requested, a transport server ****MAY**** instead report unconfirmed `Superseded`).
4. Otherwise the node processes the message under ordinary DWN admission rules and maps the result:

   | Condition | Outcome |
   |-----------|---------|
   | Accepted as latest state (`202`) | `Applied` |
   | Accepted as an ancestry-only initial write (`204`) | `Applied` with `ancestryOnly: true` |
   | Superseded by equal or newer stored state (`409`) | `Superseded` (with `currentWriteMaterialized: true` if confirmation was requested and the current write's local data is confirmed) |
   | `RecordsWrite` whose timestamp is newer than an existing `RecordsDelete` | Validate as a write beaten by an existing delete (see below): `Superseded` if valid, otherwise map the validation failure to `Incomplete`, `Deferred`, or `Invalid` |
   | Parent record missing because the parent or an ancestor in `contextId` was pruned on this node | `Superseded` |
   | A signer's DID could not be resolved | `Deferred` (`resolver-unavailable`) |
   | Missing one or more [[ref:Dependencies]] (next table) | `Incomplete` |
   | Transient node or storage failure (`5xx`) | `Deferred` (`storage`) |
   | Any other failure | `Invalid`, with a diagnostic `reason` |

A write older than an existing delete conflicts (`409`) and maps directly to
`Superseded`. A write **newer** than an existing delete is validated under
normal `RecordsWrite` rules (including built-in module, payload, or prior-data
checks); failures map to `Incomplete`, `Deferred`, or `Invalid`. If valid, the
node retains the write without `encodedData` (`isLatestBaseState: false`),
updates the tombstone's indexes to the delete-wins state
([Record Identity, Contexts, and Retention](https://dwn-spec.pages.dev#record-identity-contexts-and-retention)),
and returns `Superseded`, so nodes converge on the same tombstone regardless of
arrival order.

#### Dependencies

`Incomplete.missing` is a non-empty array. When message processing fails due to
a missing [[ref:Dependency]], each entry identifies one prerequisite precisely
enough for the client to fetch it:

| Type | Properties | Missing Dependency |
|------|------------|--------------------|
| `Module` | `module` | Module configuration not installed (target module, composed `uses` target, Encryption `module` tag, or module graph needed for role/audience lookup) |
| `InitialWrite` | `recordId`, `module?` | The initial write of a record is missing for an update or a `RecordsDelete` |
| `Parent` | `recordId`, `module` | The direct parent record referenced by `parentId` is missing |
| `Ancestor` | `recordId`, `module?` | A more distant ancestor in the record's `contextId` chain is missing |
| `Role` | `module`, `modulePath`, `recipient`, `contextPrefix?` | The role record authorizing the author's invoked `moduleRole`, or the role record of a `$encryption/delivery` record's recipient, is missing |
| `Grant` | `permissionGrantId` | Missing or unmaterialized permission grant (invoked grant, revocation `parentId`, or Encryption `grantId` tag) |
| `EncryptionControl` | `module`, `modulePath` (`"$encryption/audience"` \| `"$encryption/delivery"`), `tags?`, `recipient?` | Missing encryption control record identified by tags (`modulePath: "$encryption/audience"` when an audience referenced by `roleAudience` or `$encryption/delivery` is missing) |
| `RecordData` | `recordId`, `dataCid`, `module?` | The prior record's data required by a data-less `RecordsWrite` update is missing |

When a record's parent or an ancestor in its chain is missing, the node checks
every ancestor named in the record's `contextId` and reports all that are absent
in one reply, root first, as `Ancestor` entries (followed by `Parent` when the
direct parent is missing). A client can then deliver the whole chain without one
round trip per level.

::: example An `Incomplete` Outcome Reporting a Missing Chain
```json
{
  "kind": "Incomplete",
  "missing": [
    {
      "type": "Ancestor",
      "recordId": "bafyreig3v56ki2375j2s4m5u7u6n4f3q2v5w7x8y9z2a3b4c5d6e7f8g9h",
      "module": "https://example.com/notes"
    },
    {
      "type": "Parent",
      "recordId": "bafyreih4w67lj3486k3t5n6v8v7o5g4r3w6x8y9z0a3b4c5d6e7f8g9h0i",
      "module": "https://example.com/notes"
    }
  ]
}
```
:::

When a message references more than one grant (for example, a Permissions
revocation naming both its parent grant in `descriptor.parentId` and an
authorizing `permissionGrantId`), `Grant.permissionGrantId` ****MUST****
identify the specific grant that is missing.

An entry ****MAY**** also carry `messageCid` (naming the exact message wanted)
and `terminal` (boolean indicating the dependency cannot be satisfied on this
destination).

### Replication Support

A participant in a shared context, syncing under a role, starts with nothing:
not the module definitions, not the ancestors of the records it may read, not
the role records that authorize what others wrote. Fetching each of those
through `Incomplete` replies would take many round trips, and some of them the
participant may not be allowed to query at all.

`RecordsRead` with `includeReplicationSupport: true` returns, in one reply,
everything the participant's node needs in order to accept the record being
read.

Nodes ****MUST**** validate the request in order:

1. Reject `publicAudience: true` with any `includeReplicationSupport` (even `false`) using status `400`.
2. Reject an unheld or non-`read` invoked role under ordinary `RecordsRead` authorization (`401` point read, `404` broad read).
3. Otherwise require read authorization to resolve a concrete active context-scoped role (`roleRecordId` and non-empty `contextIdPrefix`), even for the tenant or a published record; reject with `400` (`RecordsReadReplicationSupportUnsupported`) otherwise.

When `includeReplicationSupport: true`, this reply takes precedence over
transport inline-only read options (see the
[DWN Transport Protocol](https://dwn-transport-spec.pages.dev)). The reply is
that of an ordinary `RecordsRead`, live or deleted, with these differences:

- `entry.data` is omitted, and inline `encodedData` is detached from `entry.recordsWrite` and `entry.initialWrite` (both on deleted reads and on live updated reads). The client reads the data separately if it wants it.
- `roleRecordId` is always present.
- `support` is present: an array of `{ message, isLatestBaseState, encodedData? }`.

`support` contains, in this wire order:

1. **Module configurations** (at most 64; excluding built-in modules): for the record's module, every module it transitively `uses`, and any module referenced by other support messages, both the governing configuration (`isLatestBaseState: false` if historical) and the newest (`isLatestBaseState: true`). Because composing modules precede their `uses` targets in this array, clients ****MUST**** topologically order `support` (as in [Resolving Dependencies](#resolving-dependencies)) before admitting it.
2. **Ancestors**: the initial write of each ancestor of the record, without data (`isLatestBaseState: false`).
3. **The requester's role**: the active role record (`isLatestBaseState: true`, with its inline data); preceded by its initial write (`isLatestBaseState: false`, without data) if the role record has been updated.
4. **Authors' roles**: the initial write (`isLatestBaseState: false`, no data) of the role record authorizing each relevant message — the record's current write and `initialWrite` (or `initialWrite` and delete when deleted) and its ancestors — excluding any role `(module, modulePath, recipient, contextIdPrefix?)` already covered by items 2 or 3 (`contextIdPrefix` omitted for root-scoped roles).
5. **Encryption control**: for a **live** record, the current audience record for the requester's role in this context plus every audience record named by the record's `roleAudience` key entries (at most 16 total, each with its inline data); each audience record for the requester's own role is immediately followed by the requester's delivery record for it when one exists. For a **deleted** record, only the audience records explicitly named by `initialWrite.encryption.keyEncryption` (`roleAudience` entries, at most 16, each with its inline data), without the current role audience or delivery records.

For `RecordsWrite` entries in `support`, `isLatestBaseState: false` tells the
receiving client to admit them without data as ancestors only (historical
`ModulesConfigure` entries also carry `isLatestBaseState: false`).

If the support cannot be assembled within these bounds, if a live encrypted
record has no `roleAudience` entry matching the requester's role, or if an entry
that must carry inline data (`roleRecord`, `audienceRecord`, or `delivery`)
exceeds the inline limit (`30,000` bytes), the node rejects the request with
status `400` (`RecordsReadReplicationSupportUnsupported`).

::: example A `RecordsRead` Reply with Replication Support
```json
{
  "status": {
    "code": 200,
    "detail": "OK"
  },
  "roleRecordId": "bafyreif7k8l9m0n1o2p3q4r5s6t7u8v9w0x1y2z3a4b5c6d7e8f9g0h1i2",
  "entry": {
    "recordsWrite": {
      "recordId": "bafyreia1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6",
      "contextId": "bafyreic3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6a1b2/bafyreia1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6",
      "descriptor": {
        "interface": "Records",
        "method": "Write",
        "module": "https://example.com/chat",
        "modulePath": "thread/message",
        "parentId": "bafyreic3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6a1b2",
        "dataCid": "bafkreihdwdcefgh4dqkjv67uzcmw7ojee6xedzdetojuzjevtenxquvyku",
        "dataSize": 128,
        "dataFormat": "application/json",
        "dateCreated": "2026-01-15T10:05:00.000000Z",
        "messageTimestamp": "2026-01-15T10:05:00.000000Z"
      },
      "authorization": {
        "signature": {
          "payload": "eyJkZXNjcmlwdG9yQ2lkIjoiYmFmeXJlaWExYjJjMyJ9",
          "signatures": [
            {
              "protected": "eyJhbGciOiJFZERTQSIsImtpZCI6ImRpZDpleGFtcGxlOmFsaWNlI2tleS0xIn0",
              "signature": "MEUCIQDf1a2b3c4d5e6f7g8h9i0j1k2l3m4n5o6p7q8r9s0t1u2v3w"
            }
          ]
        }
      }
    }
  },
  "support": [
    {
      "isLatestBaseState": true,
      "message": {
        "descriptor": {
          "interface": "Modules",
          "method": "Configure",
          "messageTimestamp": "2026-01-15T09:00:00.000000Z",
          "definition": {
            "module": "https://example.com/chat",
            "published": true,
            "types": {
              "thread": { "dataFormats": ["application/json"] },
              "participant": { "dataFormats": ["application/json"] },
              "message": { "dataFormats": ["application/json"] }
            },
            "structure": {
              "thread": {
                "participant": { "$role": true },
                "message": {
                  "$actions": [
                    { "role": "thread/participant", "can": ["create", "read"] }
                  ]
                }
              }
            }
          }
        },
        "authorization": {
          "signature": {
            "payload": "eyJkZXNjcmlwdG9yQ2lkIjoiYmFmeXJlaW0xbjJvMyJ9",
            "signatures": [
              {
                "protected": "eyJhbGciOiJFZERTQSIsImtpZCI6ImRpZDpleGFtcGxlOmFsaWNlI2tleS0xIn0",
                "signature": "MEUCIQDg2b3c4d5e6f7g8h9i0j1k2l3m4n5o6p7q8r9s0t1u2v3w4x"
              }
            ]
          }
        }
      }
    },
    {
      "isLatestBaseState": false,
      "message": {
        "recordId": "bafyreic3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6a1b2",
        "contextId": "bafyreic3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6a1b2",
        "descriptor": {
          "interface": "Records",
          "method": "Write",
          "module": "https://example.com/chat",
          "modulePath": "thread",
          "dataCid": "bafkreid5e6f7g8h9i0j1k2l3m4n5o6p7q8r9s0t1u2v3w4x5y6z7a8b9c0",
          "dataSize": 64,
          "dataFormat": "application/json",
          "dateCreated": "2026-01-15T10:00:00.000000Z",
          "messageTimestamp": "2026-01-15T10:00:00.000000Z"
        },
        "authorization": {
          "signature": {
            "payload": "eyJkZXNjcmlwdG9yQ2lkIjoiYmFmeXJlaWMzZDRlNSJ9",
            "signatures": [
              {
                "protected": "eyJhbGciOiJFZERTQSIsImtpZCI6ImRpZDpleGFtcGxlOmFsaWNlI2tleS0xIn0",
                "signature": "MEUCIQDh3c4d5e6f7g8h9i0j1k2l3m4n5o6p7q8r9s0t1u2v3w4x5y"
              }
            ]
          }
        }
      }
    },
    {
      "isLatestBaseState": true,
      "message": {
        "recordId": "bafyreif7k8l9m0n1o2p3q4r5s6t7u8v9w0x1y2z3a4b5c6d7e8f9g0h1i2",
        "contextId": "bafyreic3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6a1b2/bafyreif7k8l9m0n1o2p3q4r5s6t7u8v9w0x1y2z3a4b5c6d7e8f9g0h1i2",
        "descriptor": {
          "interface": "Records",
          "method": "Write",
          "module": "https://example.com/chat",
          "modulePath": "thread/participant",
          "parentId": "bafyreic3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6a1b2",
          "recipient": "did:example:bob",
          "dataCid": "bafkreiab3c4d5e6f7g8h9i0j1k2l3m4n5o6p7q8r9s0t1u2v3w4x5y6z7a",
          "dataSize": 2,
          "dataFormat": "application/json",
          "dateCreated": "2026-01-15T10:01:00.000000Z",
          "messageTimestamp": "2026-01-15T10:01:00.000000Z"
        },
        "authorization": {
          "signature": {
            "payload": "eyJkZXNjcmlwdG9yQ2lkIjoiYmFmeXJlaWY3azhsOSJ9",
            "signatures": [
              {
                "protected": "eyJhbGciOiJFZERTQSIsImtpZCI6ImRpZDpleGFtcGxlOmFsaWNlI2tleS0xIn0",
                "signature": "MEUCIQDi4d5e6f7g8h9i0j1k2l3m4n5o6p7q8r9s0t1u2v3w4x5y6z"
              }
            ]
          }
        }
      },
      "encodedData": "e30"
    }
  ]
}
```
:::

## What a Sync Client Does

### Sync Scopes

A [[ref:Replication Link]] covers one [[ref:Sync Scope]]:

| Scope | MessagesQuery Filters | Fingerprint |
|-------|-----------------------|-------------|
| **Full** — everything the tenant has | `[]` | yes |
| **Module set** — one or more modules | `{ "module": <uri> }` for each module | yes |
| **Context** — one shared context in someone else's node | `{ "interface": "Records", "module": <uri>, "modulePath": <path>, "contextIdPrefix": <contextId> }` for each readable path | no |

A module-set scope ****SHOULD NOT**** name a built-in module
(`https://identity.foundation/dwn/permissions` or
`https://identity.foundation/dwn/modules/encryption`); their records travel with
the modules they are about, and nodes omit `fingerprint` when any filter targets
a built-in module. A module-set scope ****SHOULD**** include the transitive
closure of modules referenced by its modules' `uses`, `$ref`, and `$actions`
declarations. For a delegate link, listing a dependency with empty permission
scopes suffices to install it during
[Enbox Connect](https://web5-connect-spec.pages.dev), but delegated sync
requires active `Messages`/`Read` grants covering both the consuming module and
its dependencies; without them, the module-set link cannot be established.

::: example Two-Module Delegated Sync Scope
If module `A` (`https://example.com/chat`) `uses` module `B`
(`https://example.com/profile`), a delegate syncing `A` requests module-root
`Messages`/`Read` grants for both `A` and `B` (subject to user approval) and
configures a module-set scope containing `[A, B]`.
:::

### Authority

| Mode | Who | How requests are authorized | Scopes | Direction |
|------|-----|-----------------------------|--------|-----------|
| **Owner** | The tenant's own agent | Signed by the tenant | Full, module set | Pull and push |
| **Delegate** | An application acting for the tenant | `Messages`/`Read` grants from the tenant, invoked with `permissionGrantIds` | Full (unscoped grant) or module set (unscoped grant or grant per module) | Pull and push |
| **Role** | A participant in someone else's context | `moduleRole`, optionally through the participant's own delegate | Context | Pull only |

Grants narrowed to a module path or a context give access to messages without
their data, so they cannot back a full or module-set link.

A role link never pushes. A participant's own writes reach the context owner's
node the ordinary way, as messages addressed to that tenant.

Pushing needs no authority of its own. A node judges each delivered message by
its own signatures.

### Link State

For each link a client keeps a pull [[ref:Checkpoint]] and a push
[[ref:Checkpoint]]. Nodes keep nothing.

A client needs a stable way to recognize "the same link" across restarts, and
to notice when the link's scope or authority has changed so that old
checkpoints are not reused. The reference implementation derives two
identifiers, each the unpadded base64url SHA-256 of a JSON object serialized
with sorted keys:

- a **projection ID** from `{ scope, tenantDid, version: "replication-log-feed-v1" }`, where `scope` is `{ kind: "full" }`, `{ kind: "moduleSet", modules: [...] }`, or `{ contextId, kind: "context", module, modulePaths: [...] }` (with `modules` or `modulePaths` deduplicated and sorted lexicographically), identifying what is synced; and
- an **authorization epoch** from `{ kind: "owner", version }`, or `{ delegateDid, grants: [{ dateExpires, dateGranted?, id }, …], kind: "delegate", version }` (with `grants` sorted lexicographically by `id`), or `{ actorDid, kind: "role", moduleRole, roleRecordId, version }`, with `version: "messages-read-grants-v1"`, identifying the authority.

A link is then keyed by tenant, endpoint, projection ID, and authorization
epoch. These identifiers are local to the client and never appear on the wire.

### Checkpoint Rules

These rules are what make sync correct. A client ****MUST**** follow them.

1. **Compare within a domain only.** A token from another [[ref:Token Domain]] is neither ahead nor behind. If the node's domain changes, or a query answers with a `ProgressGap`, discard the checkpoint and start again from the beginning of the feed.
2. **Advance only on evidence.** A checkpoint moves forward only when
   - every entry of a `MessagesQuery` page up to the new position has been delivered or deliberately set aside (see [Failure Handling](#failure-handling)); or
   - an event from a live subscription has been fully admitted, and every earlier event of that subscription has been; or
   - the two nodes have just been shown to agree (see [Establishing a Baseline](#establishing-a-baseline)).
3. **Nothing else counts.** A subscription opening, an `eose`, a transport reconnecting, a message the client believes it has seen before, or a cursor on an event that has not been admitted, is not evidence of progress.
4. **Validate before use.** Before the first query with a stored checkpoint, check that it is well formed; if not, discard it.

Because `MessagesQuery` `cursor` is exclusive, a page whose entries cannot all
be resolved leaves the checkpoint strictly **before** the unresolved entry (at
the start of the page for pull, or at the last settled entry before the failure
for push), so that the unresolved entry is seen again.

### Pull

To bring the local node up to date with the remote node:

1. Query the remote feed after the pull checkpoint, with the link's filters. The default page size is 100.
2. On a role link, skip non-current `RecordsWrite` entries as described in [Following a Shared Context](#following-a-shared-context). For all other entries, the client ****MUST**** obtain any message it lacks.
   - For a current `RecordsWrite` (`isLatestBaseState: true`), the client ****MUST**** also obtain any missing record data, even if the local node already holds the same message as ancestry only.
   - A non-current write requires no payload.
   - Use `encodedData` when present. If the client needs data that the entry omits, fetch it with `MessagesRead` on owner and delegate links or `RecordsRead` on role links.
3. Deliver each message to the local node by replicated admission.
4. On `Incomplete`, fetch the missing [[ref:Dependencies]] from the remote node, deliver them first, and retry. See [Resolving Dependencies](#resolving-dependencies).
5. When the page is settled, advance the pull checkpoint to the reply's `cursor`. Repeat until `drained` is `true`.

When a client starts from an empty checkpoint against a local node that
already holds data, most entries will be duplicates. It ****MAY**** query with
`cidsOnly: true` to learn which messages are missing before fetching any, and
switch to full entries once several are. A matching local CID alone is not
enough to skip a latest data-bearing `RecordsWrite` that is still ancestry-only
locally (step 2).

### Push

To bring the remote node up to date with the local node:

1. Query the local feed after the push checkpoint, with the link's filters.
2. Deliver each entry to the remote node by replicated admission. Include the data for a current `RecordsWrite`, even if the remote node already holds the same message as ancestry only. A non-current write requires no payload.
3. On `Incomplete`, the remote node has said exactly what it lacks. Read those messages from the local node, deliver them first, and retry.
4. When the page is settled, advance the push checkpoint.

The remote node is the authority on what it needs. A client ****SHOULD NOT****
guess at dependencies in advance; it learns them from `Incomplete`.

### Resolving Dependencies

A missing dependency is fetched from the node that has it. With owner or
delegate authority:

| Dependency | Fetched with |
|------------|--------------|
| Any entry with `messageCid` | `MessagesRead` |
| `Module` | `ModulesQuery` for that module, selecting the newest configuration authored by the tenant |
| `InitialWrite`, `Parent`, `Ancestor`, `Grant` | `RecordsQuery` by `recordId` |
| `Role` | `RecordsQuery` by `module`, `modulePath`, `recipient`, and `contextId` |
| `EncryptionControl` | `MessagesQuery` filtered with `{ "module": <uri>, "modulePathPrefix": <modulePath> }`, selecting entries whose tags (and `recipient`, when specified) match |
| `RecordData` | `RecordsRead` of the record |

With role authority, a client fetches the whole support bundle for the record
with `RecordsRead` and `includeReplicationSupport: true`.

A fetched dependency can itself be incomplete. The client keeps resolving until
the [[ref:Closure]] is whole, then delivers it so that every message follows
what it depends on:

- a module's configuration before any record of that module, and after the configurations of the modules it uses;
- a parent record before its children;
- a record's initial write before its updates and its delete;
- a permission grant before any message that invokes it and before any grant key record that names it;
- a role record before any message that invokes the role and before any `$encryption/delivery` record addressed to that role holder; and
- an audience record before any message whose encryption refers to it and before any `$encryption/delivery` record referencing it.

The reference implementation gives up on a closure after 128 rounds.

Before delivering fetched messages, a client ****MUST**** verify that a
CID-addressed message has the CID it was asked for by and bound streamed payload
bytes to the declared `dataSize`; the destination node verifies `dataCid`, exact
`dataSize`, signatures, grants, and module rules on admission. For role-authorized
`RecordsRead` fetches, clients additionally verify response authenticity and
payload hashes before admitting support bundles.

On non-full scopes (module set or context), the client ****MUST**** verify that
each inbound root message belongs to the link's [[ref:Sync Scope]] before
admitting it, failing closed if a `RecordsDelete` cannot be associated with its
initial write. Dependencies fetched for an in-scope root inherit its
admissibility so cross-module prerequisites are not rejected.

### Establishing a Baseline

When a link's scope has a fingerprint, a client can establish both checkpoints
at once:

1. Open a `MessagesSubscribe` without a cursor on the remote node and on the local node, with the link's filters.
2. If both replies carry a `head` and a `fingerprint`, and the fingerprints are equal, the two nodes agree on message CIDs. Before adopting either `head`, the client ****MUST**** reconcile any changes since its last verified checkpoint, or start from the beginning of the feed (or otherwise establish equivalent state) if it has no verified checkpoint for that direction. If an initial write is current on one node and stored only as ancestry on the other, the client ****MUST**** transfer it with its data; a superseded initial write needs no payload.
3. Otherwise reconcile by [Pull](#pull) and [Push](#push) from the stored checkpoints.

This is sound because each node reads `head` before `fingerprint` and after its
subscription is active (see [Order of Observation](#order-of-observation)):
anything committed after `head` arrives on the subscription, and completing an
ancestry-only initial write moves it to a newer feed position. For example,
clients can inspect `isLatestBaseState` on `cidsOnly: true` feed entries to
compare initial-write completion without transferring payloads.

### Staying Live

After the baseline, a client keeps the two nodes in step with the two
subscriptions.

- **Remote events.** An event from the remote subscription is a message the local node may lack. The client admits it, with its closure, exactly as in [Pull](#pull), and then advances the pull checkpoint to the event's `cursor`. Events are handled strictly in order, and the transport acknowledgement of an event is withheld until it has been handled.
- **Local events.** An event from the local subscription means the local feed has grown. The client runs [Push](#push) from the push checkpoint. Bursts of events need only one push run.
- **Anything unclear becomes a durable run.** An event that arrives before the baseline is established, or that cannot be admitted directly, is not processed on its own. It triggers a [Pull](#pull) from the stored checkpoint instead.

Live subscriptions are always opened **without a cursor**. After a
disconnection the client reopens them, again without a cursor, and runs
[Pull](#pull) and [Push](#push) from the stored checkpoints to cover whatever
happened in between. The feed query, not subscription replay, is what closes
gaps.

**Echoes.** A client ****MAY**** suppress redundant live-wake transfers for
recently moved messages, but ****MUST NOT**** skip durable feed reconciliation
entries or advance a checkpoint without verified node state
([Checkpoint Rules](#checkpoint-rules)). To skip transferring a remote pull
entry as a recent push echo, the client ****MUST**** first verify the
message — and its data, for a latest data-bearing `RecordsWrite` — is durably
stored locally.

### Checking Convergence

Subscription events can be lost, and positions in a filtered feed are sparse,
so a client cannot prove from events alone that nothing was missed. It
****MUST**** check periodically. The default interval is five minutes.

- For a link whose scope has a fingerprint: query both nodes with `cidsOnly: true` and `limit: 1` and compare the fingerprints. If they are equal and the initial-write completion rule in [Establishing a Baseline](#establishing-a-baseline) is satisfied, the nodes agree; otherwise, reconcile.
- For a context link, which has no fingerprint: reconcile.

If the fingerprints still differ after a reconciliation, and the difference is
not explained by **quota-deferred** pushes that the client deliberately set
aside (see [Failure Handling](#failure-handling)), the checkpoints may be wrong
(permanent `Invalid` rejections do not suppress this check). The client resets
both and reconciles from the beginning. After three such mismatches in a row
that look the same, the reference implementation stops the link and reports it,
rather than loop.

A client ****SHOULD**** report a replica as up to date only while it has at
least one active link and every selected link is connected, has a baseline, and
has no pull work outstanding (reporting `"syncing"` when zero links are active
and `"error"` when any link is stopped).

### Following a Shared Context

A participant who has been given a role in a context on someone else's node
can keep a local copy of that context:

1. **Bootstrap.** Read the context's root record from the owner's node with `RecordsRead` and `includeReplicationSupport: true` (issuing a parallel ordinary `RecordsRead` when the root record's payload is needed), invoking the role. When the module offers several roles that can read the root, try them in the order their rules appear in the root path's `$actions`. Topologically order the returned `support`, admit it, and then admit the root record into the local node.
2. **Remember what was accepted.** Record the owner's DID, the exact endpoint used, the participant's DID, the root module, the context ID, the role, and the ID of the role record. If the participant stops following and later follows again, treat it as a new acceptance even if the role record is the same.
3. **Sync.** Open a context link for the module's paths that the role may read, authorized by that role, against that same endpoint. During role pulls, retained non-latest `RecordsWrite` feed entries (`isLatestBaseState: false`) are skipped.
4. **Extensions.** A module that attaches its own records beneath the context (see [Composition](https://dwn-spec.pages.dev#composition) in the DWN Specification) is synced by a separate context link to the same endpoint only after all four checks pass (an extension that fails verification is skipped without blocking the context):
   1. **Definitions.** Its transitive module definitions are available (at most 64 configurations), and any configuration fetched via `ModulesQuery` on the owner's node is published.
   2. **Attachment and role scope.** It attaches to this context and the accepted role can read at least one of its paths.
   3. **Remote proof.** The owner's node answers a role-authorized `MessagesQuery` for those paths invoking `moduleRole: "<usesAlias>:<rootRolePath>"` with the accepted `roleRecordId` (and, when acting through a delegate, delegated read grants cover those paths).
   4. **Local admission.** After admitting its configurations into the local node, the active local definition matches the verified owner configuration under [enforced module policy equality](https://dwn-spec.pages.dev#module-policy-equality). If any dependency configuration was superseded locally, the active local graph preserves the same readable role scope.

Every role-authorized reply names the role record that authorized it in
`roleRecordId`. A client ****MUST**** check that it is the role record it
accepted, and stop the link if it is not.

## Failure Handling

Four kinds of failure need different responses. A client ****MUST NOT****
treat one as another.

| Failure | Cause | Response |
|---------|-------|----------|
| **Quota** | The remote node refuses a push because the tenant is over its message or storage quota (see the [DWN Transport Protocol](https://dwn-transport-spec.pages.dev#error-codes)) | Set the message aside and let the push checkpoint pass it. Retry on a growing schedule (defaults: 30 seconds, then 1, 5, 15, and 30 minutes). Remember that it is deliberately undelivered, so that the resulting fingerprint difference is understood |
| **Deferral** | Admission answered `Deferred`, or a pull root could not be resolved (missing message or data, unfetchable dependencies, or closure round limit reached) | Hold the pull or push checkpoint strictly before this message and retry. On **pull**, an owner or delegate link gives up after a long window (default: 24 hours) and treats the message as a permanent rejection; **role links never give up**. On **push**, keep holding and retrying on backoff |
| **Rejection** | Admission answered `Invalid`, a missing-dependency entry has `terminal: true`, or a push received a terminal non-quota JSON-RPC error | On **owner and delegate** links, record the message as permanently failed for this endpoint and move on (forgetting the failure if the same message is later accepted). On **role** links, do not skip — **stop** the link |
| **Link trouble** | The transport or subscription fails, or a reconciliation run fails for a reason not tied to one message | On a transport or subscription failure, close the subscriptions, reconcile from the stored checkpoints, and reopen (default: 3 attempts — immediately, after 1 second, and after 3 seconds; 10 seconds thereafter if configured for more). On a non-terminal reconciliation failure while subscriptions remain live, keep them open and retry reconciliation (default: after 5 seconds). Reset checkpoints only on a `ProgressGap`, and keep retrying at each convergence check if recovery keeps failing |

A link is **stopped**, and needs intervention, when:

- its authority is gone: a grant was revoked or expired, or the role was removed (see [Error Codes](https://dwn-spec.pages.dev#error-codes) in the DWN Specification);
- an application or wallet explicitly pauses the identity (for example, an inactive Connect approval);
- on a role link, a reply's `roleRecordId` does not match what the client accepted, replication support is invalid or unsupported, or admission returns `Invalid` or a `terminal` missing dependency; or
- its fingerprints keep disagreeing, as described in [Checking Convergence](#checking-convergence).

## Security Considerations

1. **Nodes verify everything.** Sync clients and the transport are not trusted. A destination node recomputes CIDs, verifies signatures, and applies its module rules, grants, and encryption checks to every message, exactly as if the author had sent it.
2. **Check at the point of use.** A client ****MUST NOT**** infer agreement or delivery from a connection being up, an event having been received, a message looking familiar, or a fingerprint that covers something other than the link's scope.
3. **Confirmation of local data is a local privilege.** `includeMaterializationConfirmation` reveals whether a node holds a record's data. A node ****MUST**** refuse it to callers that are not trusted as local.
4. **Role links are pinned.** A context link is bound to the exact endpoint and role record that were accepted, checks `roleRecordId` on every reply, and never pushes.
5. **Bounds.** Pages are bounded (100 entries by default), closures are bounded (128 rounds), and support bundles are bounded (64 module configurations, 16 audience records), so that a misbehaving peer cannot make a client or node do unbounded work for one message.

## Conformance Test Vectors

Deterministic JSON test vectors for replication fingerprints, replicated
admission (`applyReplicatedMessage`), and `RecordsRead` replication support
live in [`test-vectors/`](https://github.com/enboxorg/dwn-sync-spec/tree/main/test-vectors).

## References

### Normative References

[DWN Specification](https://dwn-spec.pages.dev)
~ Messages, interfaces, the message feed, permissions, and encryption.

[DWN Transport Protocol](https://dwn-transport-spec.pages.dev)
~ The JSON-RPC binding of `dwn.processMessage` and `dwn.applyReplicatedMessage`.

[[spec]]

### Informative References

[Enbox Connect Protocol](https://web5-connect-spec.pages.dev)
~ How an application obtains the grants used for delegate sync.
