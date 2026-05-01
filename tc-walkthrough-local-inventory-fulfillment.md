# Tech Council Walkthrough: Store-Based Local Inventory & Fulfillment

**RFC:** `rfc-local-inventory-fulfillment.md`
**New capability:** `dev.ucp.shopping.locations`
**Extended capabilities:** `fulfillment`, `catalog.search`, `catalog.lookup`, `order`

---

## The Problem in One Sentence

- Today: `variant.availability` is a single global boolean
- Today: only `shipping` and `pickup` are supported method types
- Today: `retail_location` is just `{id, name, address}` — no hours, no geo, no capabilities
- **Result:** UCP can't express "in stock at Store A for curbside, ships same-day from Store C"

---

## What Changes

- New capability:
  - `dev.ucp.shopping.locations`
- Enriched store model:
  - Geo, hours, exception hours, status, distance, phone, format, capabilities
- Location-aware catalog:
  - `catalog.search` and `catalog.lookup` can filter by location and fulfillment method
- Per-location, per-method availability — with business opt-in (`discloses_location_availability`)
- New fulfillment method types:
  - `curbside` = stay in your car, geofence triggers "I'm here." 
  - `local_delivery` = same-day/next-day from a nearby store, distinct from carrier shipping.
- New local fulfillment lifecycle events:
  - `ready_for_pickup`
  - `arrived`
  - `picked_up`
  - `arrived_at_store`
  - `out_for_local_delivery`
- Enriched `retail_location` — geo, weekly hours, exception hours, timezone, status, capabilities
  - *`exception_hours` is first-class so holidays and remodels override the weekly schedule cleanly. `capabilities` lets stores declare services like pharmacy or fresh grocery.*
- Quantity-aware fulfillment:
  - One line item can split across methods, such as 2 pickup and 3 shipped
- Eligibility-aware fulfillment:
  - Member-only options can depend on eligibility claims
- Pickup windows, hold durations, order cutoff times
- Post-purchase events** for pickup/curbside/local delivery — `ready_for_pickup`, `arrived`, `picked_up`, etc.
  - Today's events are shipment-centric and the spec wrongly requires `tracking_number` for non-shipping events; this fixes both.

---

## Questions for the Council
- Are `curbside` and `local_delivery` ready to become base UCP fulfillment methods?
- Are substitution, variable-weight pricing, or over-authorization blockers for this RFC?
- Is the expectation.destination breaking change acceptable? Changing destination from only postal_address to postal_address | retail_location is the real compatibility risk.
  
---

## Out of Scope (Future RFCs)
- Substitution / backup items
- Variable-weight / random-weight pricing
- Over-authorization for substitutions and weight variance
- Age verification / pharmacy / regulated-item handoff
- Internal order routing / allocation logic
