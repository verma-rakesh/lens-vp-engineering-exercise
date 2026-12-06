# Exercise 4: Namespace schema

![Namespace model](diagrams/namespace-model.svg)

Example records: [`examples/namespace-records.yaml`](examples/namespace-records.yaml)

---

First and foremost, the namespace is not just for access. It is the address system the whole platform uses: alert routing, per-agency settings, retention and CJIS audit, reporting, logs and monitoring, data placement, user roles, developer API access and billing. Renaming later touches every system, so it is worth getting right early, while keeping it simple for where LENS is today.

## Key design decision

Keep **jurisdictions** (geography) separate from **agencies** (LENS's customers).

- Each customer agency is a **tenant**. Everything it brings to LENS (cameras, alerts, users, settings) belongs to it.
- The agency owns its data decisions and confirms in its contract that it is authorized to share its feeds; LENS processes them on its behalf.
- Geography is an **attribute** used for routing and reporting, not for access. A county does not automatically see a city's data just because the city sits inside it.
- Names and access are separate concerns: names identify things, access comes from ownership (and later, explicit agreements) in a policy layer. But the top of the name usually becomes the tenant boundary for storage, retention, audit and settings, so names lead with the owning agency.

From my time in public safety software at CentralSquare: one shared dispatch system often serves many agencies, each with its own rules and data, and any sharing between them is configured explicitly. Where agencies run separate systems, they connect them deliberately (CAD-to-CAD). Jurisdiction is decided by the map, and criminal justice agencies already have a national ID, the FBI-assigned ORI. I would apply the same thinking to LENS.

## Example namespace

The three agencies are a state DOT (camera owner), a county sheriff (regional dispatch) and a city police department (alert recipient), plus a state highway patrol as LENS's current type of customer. Codes are illustrative except `06`, California's state FIPS code.

```
Jurisdictions (geography only, official FIPS codes)
  jurisdictions/us/06                       State of California
  jurisdictions/us/06/county:06999          Example County
  jurisdictions/us/06/place:0699999         Example City

Agencies (customer tenants, flat siblings)
  agencies/us-ca-chp               state highway patrol                 ORI=<assigned>
  agencies/us-ca-dot               state DOT
  agencies/us-ca-06999-sheriff     county sheriff (regional dispatch)   ORI=<assigned>
  agencies/us-ca-0699999-pd        city police                          ORI=<assigned>

Resources (owned by the customer agency; nest only where ownership is real)
  agencies/us-ca-chp/divisions/southern/sites/la-comm-center
  agencies/us-ca-chp/cameras/cam-0412          source=dot:cam-0412 (optional)
  agencies/us-ca-06999-sheriff/sites/regional-dispatch
  agencies/us-ca-0699999-pd/cameras/cam-0021
  agencies/us-ca-0699999-pd/alerts/alt-01JF7Q
  agencies/us-ca-0699999-pd/users/u-7f3k       (IDs, never personal names)

Shared platform
  platform/hazard-types/disabled-vehicle@v3
  platform/models/disabled-vehicle@v12
```

The same names are used everywhere:

| Surface | Example |
| --- | --- |
| Evidence storage | `evidence/us-ca-0699999-pd/2026/12/05/alt-01JF7Q/` |
| Event stream | message key `us-ca-0699999-pd` |
| Metrics and logs | `agency="us-ca-0699999-pd", camera="cam-0021"` |
| API scope | `agencies/us-ca-0699999-pd/alerts:read` |

## Design rules

- Permanent internal IDs, with readable names as aliases. Names can change; IDs never do.
- No personal or sensitive data in any name.
- Deny by default.
- Lowercase, URL-safe names; retired IDs are never reused.
- A central registry is the source of truth. It also maps each agency's existing IDs (camera numbers, CAD incident numbers) to LENS names, so onboarding is a lookup, not a rewrite.
- One small team owns the schema, with a design review for every change.

## Extending it, only when needed

- **Sharing between LENS customers**, for example a city PD sharing alerts with the county's regional dispatch, becomes an explicit agreement: who, what, purpose, how long.
- **The same camera from two customers:** the optional `source` field lets LENS detect it and process the camera once instead of twice.
- **New agency types** (transit, fire, tribal, federal, other states or countries) are new attribute values and registry entries, not a new schema.
- **Mergers and renames** use aliases, so history stays auditable.
- **Hazard types and models** are versioned.

## Considerations

CJIS audit, the agency's retention rules and public records requests all key off the agency, so they live in the schema, not in a policy document.

## Opportunities

- Routing alerts to the agency responsible for each stretch of road.
- Roll-up insights by county or state, including hazard patterns for road owners, supporting LENS's goal of fixing root causes in infrastructure.
- The namespace as the product surface for the Developer Center, where partners build on the same names and rules.

## Alternatives considered

| Option | Example | Why not chosen (for now) |
| --- | --- | --- |
| Jurisdiction-first path | `us/ca/example-county/example-city/agencies/pd/cameras/cam-0021` | Readable and matches how government thinks, but agencies that span places (state agencies, regional dispatch) don't sit on one node, annexations and mergers change paths, and tooling tempts teams to grant access by prefix. Workable only with permanent IDs and a firm rule that access never comes from the path. |
| Geography as the security boundary (prefix-based access) | grant `county/06999/*` | Simple, but inheritance leaks data: the county would see the city's alerts. Two agencies in the same county would also share a prefix. |
| Full agreements model from day one | owner → grantee agreements for every camera | More precise about camera ownership and rights, but more complexity than an early-stage company needs. Kept as an extension when cross-customer sharing appears. |
