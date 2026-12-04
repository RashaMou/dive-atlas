# Dive Atlas product requirements

## Purpose

Help divers compare destinations across the year and explore named sites, using sourced information about typical diving conditions and seasonal wildlife. The primary user is a diver narrowing down where and when to travel.

## MVP scope

- Cover the US, Caribbean, and Middle East with specific dive destinations and named sites under each destination. A destination might be an island, coastal town, or marine park. Country and state are geographic metadata.
- Show an annual heatmap with destination rows and January through December columns. The default view shows typical diving conditions. A wildlife view uses its own evidence and legend.
- Filter by region, country or territory, month, marine species, and diver experience. Search destination names, site names, and aliases. Combine filter categories with AND. Use one value per category for the MVP.
- Open a destination detail panel with named sites, relevant months, water temperature, underwater visibility, currents, depth, experience requirements, and wildlife evidence where available. Display scope, units, source links, and last-verified dates alongside the relevant claims.
- Support keyboard and touch operation, readable color contrast, and screen-reader access to destination, month, and cell meaning. Use labels or symbols alongside color. On narrow screens keep row names visible during horizontal scrolling and present details in a full-width panel.
- Encode filters, search, view, and selected destination in shareable URLs. A shared link restores the same selection given the same dataset.

Typical seasonal information supports trip planning. The interface should direct divers to confirm local conditions, access, and site requirements before diving. Live forecasts, bookings, accounts, maps, and community submissions are outside the MVP.

## Acceptance criteria

| Scenario | Expected behavior |
| --- | --- |
| Browse an unfiltered catalog | All published destinations are discoverable and the annual view shows 12 months. Missing evidence has a visible unknown state. |
| Select a month | Matching uses the selected month where seasonality is relevant. The annual comparison remains visible with that month highlighted. |
| Search for a site alias | Its parent destination appears and the details identify the matching site. |
| Combine species, month, and experience | A result has evidence satisfying the filters at a compatible geographic scope. An unmatched combination has an empty state and reset action. |
| Compare conditions and wildlife | A wildlife season can appear in a month with limited or unknown conditions. Each view explains its own legend. |
| Open a cell | Details retain the destination and month context and link published claims to their evidence. |
| Open a copied URL or use Back | Valid state is restored and stale identifiers cause graceful fallback. |
| Use a narrow screen or keyboard | Annual values, filters, and details remain usable, including focus return after closing details. |
| Encounter incomplete coverage | Unknown metrics and unpublished months remain distinguishable from sourced limitations. |
