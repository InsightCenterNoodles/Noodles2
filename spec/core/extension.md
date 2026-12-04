# Core Extension

The Core extension defines the baseline assets and components required for interoperability. IDs are scoped under extension 0x0000 and should be available on every connection.

## Assets

|Name           | Identifier | Description |
|---------------|------------| ----------- |
| Buffer        |    0       | Raw byte storage, referenced by BufferView for higher-level assets.      |
| Environment   |    1       | Environment/sky lighting; references image table entries by index.       |
| Image         |    2       | Encoded image plus sampler/semantic flags.                               |
| Mesh          |    3       | Geometry attributes and indices in an uncompressed layout.               |
| PBRMaterial   |    4       | PBR surface parameters with optional extended features                   |
| Animation     |    5       | Clip referencing sampler assets and channels targeting entities/assets.  |
| AnimSampler   |    6       | Reusable keyframe sampler data (time/value arrays) referenced by Animation clips. |
| PBRMaterialFeatureSet | 7   | Immutable material shader/pipeline topology shared by parameter instances. |
| SVG           |    8       | Static SVG document in a buffer view. |
| Code          |    9       | Immutable Wasm module in a buffer view, pinned by digest and guest ABI version. |

Notes:
- `BufferView` references must target `Buffer` assets; higher-level assets reference buffers via views.
- Image/material tables are intentionally small (up to 16 entries) to align with typical sampler limits.
- Core peers must decode PNG and JPEG. Other listed image codecs and environment-rendering features are optional and may be ignored when unsupported.
- Meshes use right-handed coordinates, counterclockwise front faces, and glTF tangent handedness. Their bounding boxes describe the undeformed base pose.
- PBR color and emission textures are sRGB; roughness/metallic, occlusion, normal, and other non-color maps are linear. Unsupported extended material features may be ignored or approximated.
- `PBRMaterialFeatureSet` assets are immutable topology declarations. `PBRMaterial` assets are compact parameter instances; their optional extended block must agree structurally with the referenced feature set.
- Animation clips target entities directly; mesh assets can include joint/weight attributes and morph targets to support skinning and blendshapes.


## Components
|Name              | Identifier | Description |
|------------------|------------| ----------- |
| Global           | 0          | Marks entities with scene-wide effects. |
| RPCEndpoint      | 1          | Advertises callable endpoints; argument hints are informational. |
| Billboard        | 2          | Rotates to face the viewer (full face or Y-axis only). |
| Environment      | 3          | Binds an environment asset with intensity/rotation. |
| Instance         | 4          | Describes instancing buffers and quantization ranges. |
| Interactive      | 5          | Marks entities as interactive. |
| CanTranslate     | 6          | Translation affordance with hard per-axis limits. |
| CanRotate        | 7          | Rotation affordance with hard per-axis limits. |
| CanScale         | 8          | Scale affordance with hard per-axis limits. |
| Activate         | 9          | Primary and alternate RPC, Event, and LocalEvent actions for entity activation. |
| DirectionalLight | 10         | Directional light source. |
| PointLight       | 11         | Point light source. |
| SpotLight        | 12         | Spot light source. |
| PBRMaterial      | 13         | References a material asset. |
| Mesh             | 14         | References a mesh asset. |
| Name             | 15         | UTF-8 display name. |
| ChildOf          | 16         | Parent-child relationship. |
| CanSelect        | 17         | Entity is selectable. |
| IsSelected       | 18         | Selection state with outline color. |
| Text             | 19         | World-space lettering with a color and nominal em size. |
| Transform        | 20         | Local transform (position/rotation/scale). |
| Visibility       | 21         | Visibility state (inherit/visible/invisible). |
| Animator         | 22         | Layered playback of animation clips with per-layer weights/looping. |
| Skin             | 23         | Joint palette and inverse bind matrices for skinned meshes. |
| MorphWeights     | 24         | Current morph target weights for an entity's mesh. |
| SessionTime      | 25         | Best-effort Bookkeeper session clock.              |
| ParameterRoot    | 26         | Marks the entity exposing parameter controls. With `Global`, the controls are scene-wide. |
| Parameter        | 27         | Common parameter storage. |
| ParamDefinition  | 28         | Parameter definition.                          | 
| ParamState       | 29         | Parameter state storage.                          | 
| EventRegistry    | 30         | Declares a registry-scoped namespace of transient Broadcast and Local events. |
| TransformSmoothingSettings | 31 | Interpolation delay and bounded extrapolation duration. |
| TransformSmoothingMode | 32 | Selects interpolation or sample-derived extrapolation. |
| TransformPositionSmoothing | 33 | Marks sampled position for smoothing. |
| TransformRotationSmoothing | 34 | Marks sampled rotation for smoothing. |
| TransformScaleSmoothing | 35 | Marks sampled scale for smoothing. |
| TransformSample | 36 | Timestamped complete local transform sample. |
| Description | 37 | Human-readable UTF-8 explanatory text. |
| SemanticTag | 38 | Whitespace-delimited stable semantic identifiers. |
| SemanticProperty | 39 | Semantic identifier to `Any` property values. |
| Relationship | 40 | Weak relationships using definition entities. |
| RelationshipDefinition | 41 | Marks an entity that defines a relationship meaning. |
| Participant | 42 | Marks a persistent known actor; does not imply presence. |
| Observation | 43 | Marks an observation, measurement, inference, or annotation. |
| ObservationSubject | 44 | Optional weak subject of an observation. |
| ObservationBounds | 45 | Optional local-space conservative bound for an observation. |
| Task | 46 | Persistent task lifecycle state. |
| Result | 47 | Result content on an entity related to its owning task. |
| InteractionBounds | 48 | Optional local-space conservative interaction bound. |
| ProposalTarget | 49 | Immutable target of a proposer-owned intent entity. |
| TransformProposal | 50 | Desired complete transform for the target owner to consider. |
| ParameterValueProposal | 51 | Desired parameter state for the target owner to consider. |
| SelectionProposal | 52 | Desired shared selection state for the target owner to consider. |
| Canvas | 53 | Inline or asset-backed SVG canvas. |
| CanvasImageBindings | 54 | Named references to Core images used by a canvas. |
| CanvasHitBounds | 55 | Rectangle for interaction in canvas coordinates. |
| PreferredCanvas | 56 | Peer-published reference to a suggested canvas view. |
| CanvasWorldPlacement | 57 | Opts a canvas into world-space presentation. |
| AnyState | 58 | Application schema identifier and complete AnyMap checkpoint. |
| VisibilityOverride | 59 | Peer-local suppression of a target subtree. |
| CodeInstance | 60 | Per-viewer Wasm declaration with named inputs and event subscriptions. |

Notes:
- Component payloads are complete replacements; partial updates are not defined.
- `Global` marks entities whose effects may be scene-wide. See component documentation for more details.
- An absent transform is identity. Self-parenting is illegal and the live
  ChildOf graph must be acyclic, including across allocators. Proactive cycle
  scans are optional, but traversal must be cycle-safe or bounded; a peer that
  detects a cycle may leave the session. Missing/dead parents leave children
  temporarily unparented. Reparenting has keep-local semantics. Ancestor
  invisibility suppresses descendants.
- A `Global` environment applies to the whole scene. Producers should provide at most one; peers encountering several may select one. Non-global environments may be spatially blended at peer discretion.
- Instance records are interleaved and entity-local. Skins require unique, live joints and exact inverse-bind matrix storage; finite morph weights may extend outside `[0,1]`.
- `Interactive` gates transform and activation affordances. Their limits are local to the parent; rotation is unrestricted or constrained to one parent-local axis relative to a reference orientation. Buttons and activation share an action union for routed RPC, Broadcast events, and Local events. Selection components represent owner-written shared selection. Private peer selection remains local.
- Parameter UI is an acyclic entity graph whose structural child references
  remain within one allocator range. Widget definition/state tags match,
  disabled state inherits to descendants, and numeric/option values obey their
  definitions. Traversal must be cycle-safe or bounded.
- Event registries provide entity-scoped type IDs plus descriptions, semantic
  tags, and informational argument hints. Event names and identifiers are
  unique within a registry. For a given identifier, event scope is immutable.
- Transform samples are low-rate presentation hints in parent space. Full-support peers retain history and interpolate or derive bounded extrapolation; lightweight peers may snap. Sampling is active exactly while TransformSample is present, making snapshots self-contained.
- Transform animation and transform sampling on one entity are strongly discouraged. Peers may resolve the conflict locally; ignoring sampling in favor of animation is recommended.
- SessionTime is finite and monotonic within a session and is updated by the Bookkeeper on EntityID 0. Names are non-identifying display labels.
- `RPCEndpoint` exposes callable entry points; arguments/results use `Any`
  encoding, with descriptions and semantic tags for arguments, terminal
  results, and optional streaming results.
- Semantic tags use compact whitespace-delimited identifiers; leading,
  trailing, and repeated ASCII whitespace is ignored, and an empty value is the
  empty set. Semantic property keys are string identifiers. Relationship
  definitions, relationship targets, and observation subjects are weak: they
  may refer to absent or deleted entities and never keep targets alive.
  Semantic metadata does not inherit through the transform hierarchy.
- Proposal entities are owned by their proposers, carry immutable ProposalTarget,
  and expose typed active intent. Only the target's current owner changes real
  target state; no acceptance/rejection reply exists. Transform proposals use
  the target's effective parent frame when considered and should be ignored while
  reparenting. Proposal entities inherited after disconnection are inactive and
  should be deleted by the Bookkeeper.
- Participant entities describe known actors without identifying connections or
  asserting current presence. A node may own zero or many; connection
  establishment never implicitly creates one. Pose updates should remain low
  rate, with approximately 4 Hz or less recommended; peers may interpolate.
- All Core peers replicate and snapshot [Code assets and declarations](code.md).
  Guest execution is subject to local runtime support and policy, and guest
  allocations use the peer-local namespace.

## Peer-local presentation and parameters

`VisibilityOverrideComponent` is local-only and MUST be attached to a
peer-local entity. Each live override suppresses the target and its
descendants on that peer. A missing target has no effect. Effective visibility
combines normal inherited visibility and all active overrides. Removing one
override exposes the original visibility only if no other hide rule applies.
An override never alters the authored `VisibilityComponent`. Place replacement
geometry alongside the hidden subtree if it needs to share its parent frame.

`AnyStateComponent` is an application-owned checkpoint containing a schema
identifier and one complete `AnyMap`. The identifier MUST be nonempty UTF-8.
The application's schema defines key and value meanings. The component uses
ordinary owner-written replacement and may be snapshotted on shared entities.

`ParameterComponent.value_scope` selects how the parameter's value is stored.
`Replicated` is the default authoring choice. For a shared Replicated
parameter, the owner writes `ParamStateComponent` and other peers may propose
changes under the usual rules. `PeerLocal` is valid for editable
Toggle, Range, Number, DateTime, Select, and Modes values. The owner-authored
`ParamStateComponent` supplies the initial value and fallback. Each peer stores
and validates its effective value locally and MUST respect the shared enabled
state and definition. The host MUST NOT generate value proposals for a
PeerLocal parameter, and all recipients MUST ignore such proposals.

A PeerLocal value initializes from the first valid definition and state
pair. While the parameter remains PeerLocal, a change to the published default
does not overwrite an existing valid local value. Revalidate the effective
value when its definition changes and fall back to the published state if
the current value becomes invalid. A scope change discards the old effective
local value. Delete local state if the parameter is removed. The effective
local value is never published or snapshotted.

`on_change` optionally refers to a registered Local event. Its single argument
is the new committed value. Toggle uses `Any.Bool`. Integer and floating Range
and Number use `Any.I64` and `Any.F64` respectively. DateTime uses
`Any.String`. Select and Modes use `Any.I64` for the signed active ID.
Replicated Progress uses `Any.F64`. Other widgets have no value-change event.
A missing definition or a Broadcast target disables the binding.

The peer queues the event after committing a different valid effective value,
including a fallback caused by revalidation. For Replicated parameters this
happens when each peer applies an authoritative change, including the owner.
An attempted edit or proposal alone emits nothing. Initialization, including
snapshot installation and entry into a new value scope, emits no change
event. Consumers can read the current value when they start. The host must
finish committing the value before dispatching to subscribers.

## World-space text

Lay out `TextComponent` in the entity's local XY plane. The local origin is
the left edge of the first line's baseline. +X points right, +Y points up, and
+Z faces the reader. Newlines advance toward -Y. The entity's ordinary
transform and ancestor transforms place and scale the text. If the entity
carries `BillboardComponent`, its billboard mode determines the facing
orientation.

`height` MUST be finite and positive. It is the nominal font em size in local
scene units. For example, a height of `0.1` specifies a 0.1-unit em before
entity and ancestor scale. Peers choose the font, may substitute missing
glyphs, and determine glyph metrics, line spacing, and layout.

World-space text follows ordinary scene visibility and depth occlusion. Peers
choose how to render it. The color is sRGB with authored alpha. Peers MAY
render text as opaque.

## SVG canvases

An entity with `CanvasComponent` is a canvas root. Its source is either an
inline UTF-8 SVG document or a reference to an `SVGAsset` containing the same
kind of document. Inline updates replace the complete document and carry up to
65,535 bytes. The asset form supports larger documents and reuse across
canvases. An unresolved source or an invalid document makes the canvas
unavailable for drawing and picking until its source is usable. Existing
visibility rules also apply to canvases and their descendants.

The outer `svg` element MUST have a `viewBox` with finite origin and finite,
positive width and height. Its coordinates (+X right, +Y down) define the
logical canvas, regardless of the document's pixel dimensions. Clip drawing
and picking to that rectangle. Standalone views use an aspect-preserving
initial fit. Rasterization resolution is local to the client.

Render documents in [SVG secure static mode](https://www.w3.org/TR/SVG2/conform.html#secure-static-mode)
after resolving Noodles image bindings. The baseline for canvas renderers is
groups, affine transforms, standard basic shapes (including rounded
rectangles), paths, solid fills and strokes, opacity, clipping paths, and
PNG/JPEG images. Other SVG presentation features are optional. SVG document
order governs painting within the canvas.

On a canvas root, `CanvasImageBindingsComponent` maps unique names to Core
`ImageAssetID`s. An SVG `image` element can select a binding through an
`href` of the form `noodles-image:NAME`. Resolve these references only
through the binding list on that root. An unbound or unavailable image is
omitted while the rest of the SVG remains drawable. PNG and JPEG are the
baseline formats for bound images. When the source, bindings, or referenced
image bytes change or become unavailable, update the rendered result to
reflect the current state.

A descendant carrying `CanvasHitBoundsComponent` resolves to its nearest
canvas via live `ChildOf` links. Without a resolvable canvas it is inactive
for canvas picking. Hit rectangles use canvas coordinates directly and are
independent of descendant transforms. To activate a region, pick a visible
entity with `Interactive`, usable `Activate`, and a rectangle containing
the point. Rectangle minima are inclusive and maxima are exclusive. For
overlapping eligible rectangles, pick the greatest numeric EntityID. A
canvas's descendants do not draw 3D content within that canvas. Nested
canvases are inactive while they have a canvas ancestor.

A canvas can be displayed as a standalone view. With
`CanvasWorldPlacementComponent` on its root, it can also be displayed on a
world-space rectangle in the root's local XY plane, facing +Z. The lower-left
corner of the SVG viewBox maps to the root's local origin. Multiply distances
from that corner by `world_units_per_canvas_unit`, reversing the SVG Y
direction. Use the root's ordinary 3D transform and ancestor transforms to
place the rectangle. For picking, map a hit on the rectangle back to SVG
coordinates and apply the same canvas hit rules as in a standalone view.

Any peer may publish `PreferredCanvasComponent` on an entity it owns.
An advertisement targets a live entity with `CanvasComponent`. The target
can belong to another peer. Advertisements for the same canvas identify one
view. Clients can discover new advertisements from normal component updates
and choose locally whether to switch views, notify the user, or offer the
canvas in a view switcher.
  Observations are marker entities with
  optional weak subjects and local conservative box-or-sphere bounds.
- Relationship meanings are entities carrying `RelationshipDefinition`; their
  ordinary semantic components may provide stable identifiers, descriptions,
  and external links. The entity carrying `Relationship` is the subject. Both
  its definition and target references are weak. Relationships such as
  `created_by` are assertions, not authenticated provenance.
- Tasks retain their component through terminal states, which cannot transition
  again. Zero or more separate result entities carry `Result` content and link
  themselves to a task through a `result_of` relationship definition. A void
  result is distinct from an entity with no Result component.
- Observation and interaction bounds are conservative local-space AABB or
  bounding-sphere variants. Zero-volume/radius bounds denote points. Without
  InteractionBounds an interactive entity cannot be spatially picked, though
  peers may still expose non-spatial actions.

## Animation Notes

### Target Paths

Animation channels address component or asset members for time-varying value animations.

An asset channel animates the shared logical asset. Every entity referencing
that asset observes the result. Per-entity material animation therefore requires
a distinct material asset identity for that entity.

Core-defined component targets:

| Component                 | `component_id`    | `member_index` → meaning    | `value_type` |
|---------------------------|-------------------|-----------------------------|--------------|
| `TransformComponent`      | (0, 20)           | 0 → `position`                | Float3    |
| `TransformComponent`      | (0, 20)           | 1 → `rotation`                | Rotation |
| `TransformComponent`      | (0, 20)           | 2 → `scale`                   | Float3 |
| `EnvironmentComponent`    | (0, 3)            | 1 → `intensity`               | Float | 
| `EnvironmentComponent`    | (0, 3)            | 2 → `rotation`                | Rotation |
| `DirectionalLightComponent` | (0, 10)         | 0 → `color`                   | SRGB8 |
| `DirectionalLightComponent` | (0, 10)         | 1 → `intensity`               | Float |
| `PointLightComponent`     | (0, 11)           | 0 → `color`                   | SRGB8 |
| `PointLightComponent`     | (0, 11)           | 1 → `intensity`               | Float |
| `SpotLightComponent`      | (0, 12)           | 0 → `color`                   | SRGB8 |
| `SpotLightComponent`      | (0, 12)           | 1 → `intensity`               | Float |
| `MorphWeightsComponent`   | (0, 24)           | 0 → weight[`sub_index`]       | Float |

Core-defined asset targets:

| Asset             | Asset Type ID | `member_index` → meaning    | `value_type` |
|-------------------|---------------|-----------------------------|--------------|
| `PBRMaterial`     | (0, 4)        | 0 →`base_color`              | SRGBA8 |
| `PBRMaterial`     | (0, 4)        | 1 →`roughness`               | Float |
| `PBRMaterial`     | (0, 4)        | 2 →`metallic`                | Float |
| `PBRMaterial`     | (0, 4)        | 3 →`ior`                     | Float |

If a target type or member is unknown, its referenced entity or asset does not exist, `sub_index` is invalid, or the sampled value cannot be coerced to the target member, the implementation MAY ignore that channel.


### Value Coercion

An `AnimationValueType` does not always exactly match the stored target type. An implementation MAY apply the following conversions:

| From (v)          | To (y)        | Notes         |
|---                |---            | ---           |
|f32                | Float3        | y = [v, v, v] |
|Float3             | f32           | y = v.x       |
|SRGBA8             | SRGB8         | y = [v.r, v.g, v.b] |
|SRGB8              | SRGBA8        | y = [v.r, v.g, v.b, 255] |

`SRGBA8` samples are decoded to linear RGB before interpolation and blending;
alpha is already linear. Results are converted back only when stored in an sRGB
target. CubicSpline interpolation is not valid for `SRGBA8` samplers.

### Reference Evaluation

The following pseudocode reflects the schema's separate `component_channels` and `asset_channels`. A target key contains every addressing field in the corresponding target pack. `read_target` converts stored values into their animation evaluation domain (including linear color), while `write_target` converts and clamps back to the stored representation. Other value coercion is omitted for clarity.

```
function eval_animator(animator, now_seconds):
    # Accumulate per component/asset target:
    # overrides[target] = list of (value_type, weight, value)
    # additives[target] = list of (value_type, weight, value) in layer order
    overrides = Map<TargetKey, List<Contribution>>()
    additives = Map<TargetKey, List<Contribution>>()

    for layer in animator.layers (in array order):
        if layer.weight <= 0:
            continue
        if layer.speed == 0 and layer.loop_mode != Clamp:
            # allowed, still evaluates; speed==0 just freezes clip time
            pass

        asset = resolve_animation_asset(layer.animation)
        if asset is missing:
            continue
        if asset.duration_seconds == 0:
            continue

        clip_t_raw = (now_seconds - layer.start_time) * layer.speed + layer.clip_time_offset
        clip_t = map_time(clip_t_raw, layer.loop_mode, asset.duration_seconds)

        for channel in asset.component_channels:
            target = ComponentTargetKey(
                channel.target.entity,
                channel.target.component_id,
                channel.target.member_index,
                channel.target.sub_index)
            accumulate_channel(asset, channel.sampler, target, layer, clip_t,
                               overrides, additives)

        for channel in asset.asset_channels:
            target = AssetTargetKey(
                channel.target.asset,
                channel.target.member_index,
                channel.target.sub_index)
            accumulate_channel(asset, channel.sampler, target, layer, clip_t,
                               overrides, additives)

    apply_contributions(overrides, additives)


function accumulate_channel(asset, sampler_index, target, layer, clip_t,
                            overrides, additives):
    if sampler_index >= asset.samplers.size:
        return

    sampler_asset_id = asset.samplers[sampler_index]
    sampler = resolve_anim_sampler_asset(sampler_asset_id)
    if sampler is missing:
        return
    # Sample value at time clip_t (in seconds)
    value = sample_sampler(sampler, clip_t)

    c = Contribution(
        value_type = sampler.value_type,
        weight = max(layer.weight, 0),
        value = value,
        is_additive = (layer.is_additive != 0)
    )

    if c.is_additive:
        additives[target].push(c)   # preserves layer order naturally
    else:
        overrides[target].push(c)


function apply_contributions(overrides, additives):

    # Apply per-target evaluation:
    # First overrides (blended), then additives (applied in order).
    all_targets = union(keys(overrides), keys(additives))

    for target in all_targets:
        base = read_target(target)

        # ----- Override stage -----
        if target in overrides:
            list = overrides[target]
            if list.size > 0:
                vt = list[0].value_type
                list = [ci for ci in list if ci.value_type == vt]
                sum_w = Σ(ci.weight for ci in list)

                if sum_w > 0:
                    if vt == Float:
                        v = 0
                        for ci in list:
                            v += ci.weight * ci.value
                        base = v / sum_w

                    else if vt == Float3:
                        v = (0,0,0)
                        for ci in list:
                            v += ci.weight * ci.value
                        base = v / sum_w

                    else if vt == SRGBA8:
                        v = (0,0,0,0)
                        for ci in list:
                            v += ci.weight * decode_srgba8_linear(ci.value)
                        base = v / sum_w

                    else if vt == Rotation:
                        # Weighted incremental slerp:
                        # Start from first rotation contributor (shortest-path is inside slerp).
                        q = first rotation contributor value
                        w_acc = weight of that contributor
                        for each subsequent rotation contributor ci:
                            w_new = ci.weight
                            if w_new <= 0: continue
                            t = w_new / (w_acc + w_new)
                            q = slerp(q, ci.value, t)
                            w_acc += w_new
                        base = normalize(q)

        # ----- Additive stage -----
        if target in additives:
            for ci in additives[target] (in stored order):
                if ci.weight <= 0:
                    continue

                if ci.value_type == Float:
                    base = base + ci.weight * ci.value

                else if ci.value_type == Float3:
                    base = base + ci.weight * ci.value

                else if ci.value_type == Rotation:
                    # Apply weighted delta from identity
                    delta = ci.value
                    base = base * slerp(identity_quat(), delta, clamp01(ci.weight))
                    base = normalize(base)

                else if ci.value_type == SRGBA8:
                    base = base + ci.weight * decode_srgba8_linear(ci.value)

        write_target(target, base)


function map_time(t, loop_mode, duration):
    if duration <= 0:
        return 0

    if loop_mode == Clamp:
        return clamp(t, 0, duration)

    if loop_mode == Loop:
        # handle negative robustly
        x = t mod duration
        if x < 0: x += duration
        return x

    if loop_mode == PingPong:
        period = 2 * duration
        x = t mod period
        if x < 0: x += period
        if x <= duration:
            return x
        else:
            return period - x



```
