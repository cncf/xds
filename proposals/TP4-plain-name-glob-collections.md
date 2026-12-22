TP4: Glob Collections for Plain (Non-xdstp) Resource Names
----
* Author(s): wbpcode
* Approver: TBD
* Implemented in: Envoy (prototype in envoyproxy/envoy#49951)
* Last updated: 2026-12-22

## Abstract

This xRFC extends the glob collection mechanism defined in [xRFC TP1](TP1-xds-transport-next.md) to
plain (non-`xdstp://`) resource names in Delta xDS. A client may subscribe to `<prefix>/*` to
receive all current and future resources under `<prefix>/`, using the exact same Delta xDS
semantics as TP1 glob collections (including signaling an empty collection via `removed_resources`),
without requiring an `xdstp://` URI naming migration.

## Background

With plain (non-`xdstp://`) resource names, xDS currently supports only two subscription forms:
exact resource names and the top-level wildcard `*`. There is no wire-level way to subscribe to a
subset of resources under a namespace or prefix.

This gap shows up in several Envoy and control-plane use cases:

1. **VHDS (`<route_config_name>/<host>`):** On ADS, all route configurations share a single
   `VirtualHost` subscription stream. Without wire-level `<prefix>/*` support, clients cannot scope
   subscriptions and readiness per route configuration.
2. **Namespace-scoped collections (e.g., CDS):** Control planes serving mixed fleets (e.g.,
   full-push gateways vs. scoped sidecars) need to subscribe clients to specific resource
   collections without overloading the single top-level wildcard `*`.
3. **Bridging the gap between conventional plain-name xDS and `xdstp://`:** Today, major xDS
   control planes (Istio, Envoy Gateway, `go-control-plane` `SnapshotCache`) use plain resource
   names, and full `xdstp://` support is not yet universally implemented across clients. Requiring
   full `xdstp://{authority}/{type}/...` URIs just to use glob collections imposes a heavy
   migration cost:
   - Control planes must handle `xdstp://` URI grammar and percent-encoding (for example, Istio's
     cluster names such as `outbound|80||svc.ns.svc.cluster.local` contain `|`).
   - Renaming resources to `xdstp://` ripples across cross-resource references (listeners, routes,
     filters, tracers, access loggers) and users' observability/metrics keyed by resource name.
   - Control planes must maintain dual naming schemes during migration.

Allowing TP1 glob collection semantics on plain names decouples **collection support** from
**federation (`xdstp://` authorities and directives)**, bridging the gap between conventional
plain-name xDS and `xdstp://` without diverging from TP1's semantics.

### Related Proposals:
* [xRFC TP1: xDS Transport Next](TP1-xds-transport-next.md)

## Proposal

### 1. Syntax and Scope

For non-`xdstp://` resource names in Delta xDS, a resource name ending in `/*` with a non-empty
prefix denotes a **plain-name glob collection**:

```
<prefix>/*
```

- `<prefix>` is any non-empty string.
- Bare `*` remains the standard top-level wildcard subscription as defined in the base xDS
  transport protocol.
- An empty prefix (`/*`) is **invalid**: clients must not subscribe to `/*`, and servers must
  reject it.
- A mid-path wildcard (`a/*/b`) is **not** a glob collection (it is treated as an ordinary exact
  resource name).
- `xdstp://` URIs continue to follow TP1 rules unchanged. A client must not mix a plain-name glob
  and an `xdstp://` glob for the same logical collection on the same stream.
- Conceptually, `<prefix>/*` on a stream for resource type `T` can be viewed as the prefix-elided
  short form of `xdstp://{authority}/{T}/<prefix>/*` (with no authority or directives).
  Subscriptions that need federation or directives must use the full `xdstp://` spelling.

### 2. Matching Semantics

`<prefix>/*` matches member resources whose name has `<prefix>/` followed by a single resource
identifier segment (matching TP1's one-level glob rule, i.e., no additional `/` in `<id>`, so
stripping the last `/` segment yields `<prefix>`).

The server returns each matched member resource under its own plain resource name (e.g.,
`<prefix>/<id>`).

### 3. Transport Protocol Variant

Plain-name glob collections are supported in **Delta (Incremental) xDS only**, matching TP1 glob
collections. They are not supported in SotW xDS.

### 4. Empty Collection Readiness and Removal (TP1 Parity)

Consistent with TP1, if no resources currently exist in the glob collection `<prefix>/*`, the
management server must reply with a `DeltaDiscoveryResponse` in which `<prefix>/*` is listed in
`removed_resources`. This provides an unambiguous per-collection readiness signal on shared ADS
streams.

Upon receiving `<prefix>/*` in `removed_resources`, the client must drop all member resources it
currently holds under `<prefix>/` (except any retained by an independent exact-name subscription)
and treat the collection as empty/ready. To remove resources from a non-empty collection, the
server may remove individual members by name (`<prefix>/<id>`) or list `<prefix>/*` in
`removed_resources` to clear the entire collection at once.

If resources matching `<prefix>/*` are created later while the client remains subscribed to
`<prefix>/*`, the server pushes them in subsequent `DeltaDiscoveryResponse` messages.

### 5. Subscription Lifecycle, Reconnects, and Interaction with Exact Names

All normal incremental xDS protocol semantics apply, except where noted below.

- **Legacy wildcard suppression:** Subscribing to `<prefix>/*` is an explicit non-empty
  subscription and disables legacy empty-list wildcard on the stream.
- **Combining `<prefix>/*` with exact names:** Unlike legacy wildcard `*`, membership in
  `<prefix>/*` is deterministic from the resource name prefix. If a client is subscribed to both
  `<prefix>/*` and `<prefix>/<id>` and unsubscribes from `<prefix>/<id>`, the server does not need
  to re-send `<prefix>/<id>`; the client retains `<prefix>/<id>` as long as it remains subscribed
  to `<prefix>/*`.
- **Unsubscribing from `<prefix>/*`:** The client sends `<prefix>/*` in
  `resource_names_unsubscribe`. The server stops pushing updates for resources matched solely by
  that glob.
- **Reconnects (`initial_resource_versions`):** On stream reconnect, the client re-subscribes to
  `<prefix>/*` in `resource_names_subscribe` and includes the known versions of received member
  resources (`<prefix>/<id>`) in `initial_resource_versions`. The glob name `<prefix>/*` itself
  never holds a version and is never placed in `initial_resource_versions`.

### 6. Validation and Backward Compatibility

Individual resource names ending in `/*` are **disallowed**. Allowing an individual resource to be
named `<prefix>/*` creates an unresolvable ambiguity on the wire: if a client subscribes to
`<prefix>/*` and receives both an individual resource literally named `<prefix>/*` and
`<prefix>/<id>`, the server cannot signal deletion of the individual `<prefix>/*` resource without
sending `<prefix>/*` in `removed_resources`, which instructs the client to remove the entire
collection (including `<prefix>/<id>`).

To enforce this cleanly across both sides:

- **Control plane:** Management servers must not serve individual resources whose names end in
  `/*`, must reject subscriptions to `/*`, and treat any subscription `<prefix>/*` with a non-empty
  `<prefix>` as a glob collection.
- **Data plane:** In any configuration or dynamic/on-demand lookup expecting an individual resource
  locator (e.g., on-demand VHDS), the client must reject locators ending in `/*`. In any
  configuration expecting a glob collection locator, the client must reject locators not ending in
  `/*` (unless plain-name list collections are supported in the future).

With these restrictions in place, any existing deployment using an individual resource name ending
in `/*` must rename that resource before upgrading either the data plane or the control plane to a
version supporting this xRFC.

As in TP1, clients are expected to have knowledge ahead of time (via out-of-band configuration or
deployment rollout) on whether their management server supports plain-name glob collections before
subscribing to `<prefix>/*`. A Delta server without TP4 support treats `<prefix>/*` as an ordinary
non-existent resource name and replies with `<prefix>/*` in `removed_resources`, which a TP4
client would otherwise interpret as a valid empty collection.

## Rationale

### Why not require full `xdstp://` URIs?
Federation (authorities) and directives are orthogonal to collection subscriptions. Decoupling glob
collections from `xdstp://` URIs allows existing Envoy control planes and production deployments to
adopt TP1 collection semantics immediately without renaming resources or breaking existing configs
and observability.

### Why not TP1 list collections (`CollectionEntry`) only?
Plain-name list collections (`CollectionEntry`) are complementary and can also be supported without
`xdstp://` names, particularly when collection members do not share a common prefix; they are out
of scope for this xRFC and can be addressed in a separate follow-up xRFC if needed. Glob collections
(`<prefix>/*`) are much simpler to implement on both clients and control planes (for example,
`go-control-plane` already has initial `/*` prefix-glob support in `Subscription` and
`LinearCache`, though with some differences noted below) and map directly onto existing prefixed
resource types like VHDS (`<route_config_name>/*`).

### Why mirror TP1 instead of defining a separate Envoy-only syntax?
Reusing TP1's exact glob collection semantics (`/*` final segment, Delta-only, empty collection via
`removed_resources`) avoids creating a competing subscription standard, provides an incremental
path to move toward `xdstp://` support in the future, and ensures control-plane work is directly
reusable if/when a deployment adopts full `xdstp://` URIs later.

## Implementation

1. **Envoy:** Prototype implementation in envoyproxy/envoy#49951.
2. **`go-control-plane`:** Initial `/*` prefix-glob subscription tracking exists in `Subscription`
   and `LinearCache` (envoyproxy/go-control-plane#1411), which currently uses `strings.HasPrefix`
   (matching multiple levels), allows prefix matching on SotW, and treats `/*` as prefix `/`.
   Follow-up work is needed to align `Subscription`/`LinearCache` with TP4 (strict one-level
   matching, Delta-only enforcement, rejecting `/*`, and empty-glob `removed_resources` signaling)
   and to add glob collection support to `SnapshotCache`.
3. **Istio / Envoy Gateway:** Can adopt `<prefix>/*` incrementally for VHDS and scoped collections.
