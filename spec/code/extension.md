# Code extension

The optional Code extension (`0x0002`) depends on Core. A peer that implements
the wire extension MUST preserve its content in snapshots even when local
policy disables execution. `CodeInstanceComponent` declares a per-viewer
instance. Owner-side application logic runs in the native peer.

| Kind | Name | Identifier | Meaning |
| --- | --- | --- | --- |
| Asset | Code | 0 | Immutable module bytes identified by a buffer view, SHA-256, and guest ABI version. |
| Component | CodeInstance | 0 | Binds a module to named scene inputs and exact event subscriptions. |

## Activation and authority

Presence of a `CodeAsset` is independent of activation. An instance declaration
MUST be on a replicated entity. A host MAY decline execution under local policy.
When enabled, it creates at most one instance per live declaration on that peer,
after the snapshot boundary and once the module and its named entity/asset
bindings resolve. Bindings and subscriptions are keyed by name and exact event
ID respectively. Events before successful initialization are not replayed.
Durable application state belongs in ordinary ECS state, such as a bound
`AnyStateComponent`.

The host MUST validate the exact buffer slice and SHA-256 before instantiating
it. Replacing the backing buffer can make an immutable CodeAsset unavailable.
Changing the module or ABI version requires a new CodeAsset ID. When a
declaration is removed or changed, or its CodeAsset is removed or ceases to
resolve to the pinned bytes, any running instance MUST stop. The host MAY
start a new instance once activation conditions are met.

The host allocates IDs from the peer-local namespace. Each instance MUST have
disjoint allocation authority from the host and other instances. The guest may
read its own local content and explicitly bound shared entities and assets.
It may also read live asset dependencies of those shared inputs where exposed
by their typed references, such as a mesh's backing buffers. It may write only
local entities and assets allocated to that instance. In particular, receiving
an ID as an event argument grants no read or write authority. A guest visibility
override may target its own local entity or a bound shared entity. A guest
cannot create a CodeInstance declaration through local commands.
Guest-authored BufferAssets MUST use inline content. The host resolves and
fetches authorized bound assets under its ordinary asset policy.

Both Local and Broadcast event emission are available through the host. The
host validates the registry and scope and applies its event admission policy.
For a Broadcast event the host supplies its own NodeID as source and uses
ordinary broadcast dispatch. A Local event stays on the dispatching peer and can
reach any of its subscribed instances under host policy. The two paths use
bounded queues and MUST NOT reenter an executing guest. A subscription grants
delivery of matching events and does not expose a transport stream.

Stopping an instance ends its subscriptions and pending notifications and
removes the entities and assets in its slice, including visibility overrides.
The shared scene remains usable when execution is unavailable. Controls whose
behavior depends on the unavailable instance SHOULD be indicated as unavailable
when the host knows that dependency.

## Guest ABI version 1

The executable uses core WebAssembly 1.0 with one 32-bit linear memory exported as
`memory`. The host supplies the imports below under `noodles_v1`. The ABI
requires no WASI, filesystem, networking, engine-specific handles, threads, or
native code generation. Guests MUST perform host API calls from the exported
callbacks. A module start function MUST NOT call these imports. The host MUST
bound module loading, guest memory and execution, command bytes, and queued
work. Exact limits are implementation-defined.

```c
/* Guest exports */
int32_t noodles_init(uint32_t input_len);
int32_t noodles_on_event(uint32_t input_len);
int32_t noodles_on_buffer(uint32_t input_len); /* optional */

/* Host imports from noodles_v1 */
int32_t read_input(uint8_t *dst, uint32_t capacity);
int32_t read_component(uint64_t entity, uint32_t component_type,
                       uint8_t *dst, uint32_t capacity);
int32_t read_asset(uint32_t asset_type, uint64_t asset,
                   uint8_t *dst, uint32_t capacity);
int32_t read_buffer(uint64_t buffer, uint64_t offset,
                    uint8_t *dst, uint32_t length);
int32_t alloc_local_entity(uint64_t *out_id);
int32_t alloc_local_asset(uint32_t asset_type, uint64_t *out_id);
int32_t submit(const uint8_t *commands, uint32_t length);
```

Pointers are unsigned 32-bit offsets into exported memory. Entity and asset
IDs are bit patterns in Wasm `i64`. A type argument packs the extension in the
low 16 bits and the type identifier in the high 16 bits, matching the
little-endian byte layout of the type ID. Allocation writes an eight-byte
little-endian ID. The host MUST check all input and output memory ranges and
sizes before use.

Each callback's `input_len` is the byte length of the corresponding JAW record
in [wasm_abi.jaw](wasm_abi.jaw). Init receives `CodeInitInput`. Event delivery
receives `CodeEventInput`, and buffer completion receives `CodeBufferInput`.
The host makes the encoded record available only during that callback.
`read_input` copies it to memory chosen by the guest. If capacity is smaller
than `input_len`, it returns a short-buffer status without writing. A guest may
retain its copy across callbacks.

`read_component` and `read_asset` copy a complete JAW component or asset
payload. A zero capacity probes the required size without writing. A positive
capacity smaller than the payload reports a short buffer without writing.
On success these reads and `read_input` return the byte count. Reads see
committed state from the callback boundary. For a bound PeerLocal parameter,
reading its ParamState returns the effective local value.

Successful `read_buffer` copies exactly the requested range and returns its
byte count. It reports an invalid range if that range exceeds a known buffer's
bounds. If the range is valid but its bytes are being loaded, it returns
`Pending`. Hosts MUST arrange a queued completion for the requesting instance
if it exports `noodles_on_buffer`. The completion identifies the BufferAsset
and indicates Ready or Unavailable for the requested revision. Pending reads
may be coalesced by instance and buffer revision. The guest MUST reread the
current state and bytes after a notification, since the asset or the user's
selection may have changed in the meantime. A deleted or superseded pending
revision completes as Unavailable. A zero-length valid range succeeds without
waiting for bytes.

Allocation and submit return zero on success. The table defines negative
import results.

| Value | Status |
| --- | --- |
| -1 | Invalid argument, range, encoding, or pointer. |
| -2 | Target or value is absent or unavailable. |
| -3 | Access or operation denied. |
| -4 | Destination capacity is too small. |
| -5 | Buffer bytes pending. |
| -6 | Host resource limit reached. |

Successful byte counts MUST fit in a signed 32-bit result. IDs reserved by an
allocation call may be used by later callbacks from the same instance. Creating
a local entity or asset requires a reservation, and deleting it consumes the ID
for the rest of the session.

`submit` copies a complete JAW `CodeCommandList` into host staging. It may be
called more than once per callback. Commands are checked in submission and
operation order, including earlier staged creates and deletes. If the callback
returns zero and all staged commands pass validation and admission, the host
commits local content before presenting the scene and queues the emissions in
submission order. A host executing off the scene thread MUST check that the
instance is still live and that the staged commands are still valid when they
reach the commit boundary. If the batch fails validation or admission, a submit
fails, the callback returns nonzero, or the guest traps or exceeds its execution
budget, the host MUST discard the callback's staged writes and emissions and
stop the instance. This staging rule applies only to guest commands.
Replicated `ContentBatch` keeps its normal incremental semantics.
