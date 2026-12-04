# Proposed data model

The catalog describes typical seasonal patterns and site characteristics. The following is a logical schema for versioned static JSON. IDs are stable lowercase slugs unless specified. Month values are integers 1 through 12. Quantities use Celsius and meters. The implementation will define the corresponding Zod schemas.

## Entities

| Entity | Fields |
| --- | --- |
| Catalog | `schemaVersion`, `jurisdictions[]`, `destinations[]`, `sites[]`, `species[]`, `sources[]`, `conditions[]`, `encounters[]`, `siteFacts[]` |
| Jurisdiction | `id` as lowercase ISO 3166-1 alpha-2 code, `name` |
| Destination | `id`, `name`, `aliases[]`, `regionId`, `jurisdictionId`, optional `subdivision` |
| Named site | `id`, `destinationId`, `name`, `aliases[]` |
| Species | `id`, `commonName`, `scientificName`, `aliases[]` |
| Source | `id`, `url`, `title`, `publisher`, optional `reuseNotes` |
| Conditions | `place`, `month`, optional `rating`, `temperatureC`, `visibilityM`, `current`. Each populated metric is a separate sourced claim. |
| Encounter | `place`, `speciesId`, `months[]`, `seasonType` as `documented` or `peak`, optional `coveredSiteIds[]` for destination-level evidence, and `evidence[]` |
| Site facts | `siteId`, `months` as `all` or an explicit month list, optional `depthM`, `minimumLevel`, `certification`, `additionalRequirements`. Each populated field is a separate sourced claim. |

A `place` is a discriminated reference with `kind` equal to `destination` or `site` and an `id`. A claim is `{ value, evidence[] }`. Each evidence entry has `sourceId`, `lastVerifiedOn` in YYYY-MM-DD, and an optional `locator` or `note` explaining how the source supports the claim. Include measurement context when relevant, such as surface temperature versus temperature at a specified depth. Keep observation periods in the evidence note when reported. A verification date records when a contributor checked the source.

## Interpretation

- Condition ratings are `optimal`, `generally-favorable`, or `limited`. Publish a rating only when the source supports that interpretation and a reviewer can trace the mapping. Missing ratings render as unknown. A limited rating needs a sourced reason, such as seasonal exposure or restricted access. Optimum wildlife timing has no effect on condition ratings.
- Temperature, visibility, and depth are tagged values representing a single value or an ordered min/max range. State whether site depth refers to a site maximum, a commonly dived range, or another supported measure. Preserve original precision when converting units.
- Current is a sourced description. Experience levels are ordered `beginner`, `intermediate`, and `advanced` for filtering. Preserve local certification and additional requirements in the underlying claim and detail view. Month-specific facts override applicable general facts field by field.
- Keep documented encounters and peak seasons distinct. Missing encounter evidence means unknown. A general species presence claim needs explicit seasonal timing to populate monthly cells. Months with stated year-round encounters can use all twelve values.
- Omit missing metrics. Apply a seasonal range only to months explicitly supported by the source and preserve the seasonal context in the evidence. Regional measurements may be described as regional context when appropriately labeled. For example, NOAA's World Ocean Atlas publishes gridded climatology at specified depths. [NOAA World Ocean Atlas temperature documentation](https://repository.library.noaa.gov/view/noaa/60599/noaa_60599_DS1.pdf)
- Prefer sources with direct geographic and seasonal scope, including marine agencies, park managers, published studies, and local operators for site-specific facts. Resolve material disagreements through editorial review or leave the disputed value unpublished. Record reuse terms before importing any third-party data and keep published notes in contributors' own words.

## Validation

Require unique IDs per entity type, valid foreign keys, canonical month lists, valid calendar dates, and HTTP(S) source URLs. Reject duplicate conditions for the same place and month, overlapping same-priority site facts for the same field and month, duplicate or conflicting encounter assertions for the same place, species, and month, empty evidence lists, reversed ranges, and negative depth or visibility. Validate that covered sites belong to the claimed destination. Require every published destination to have at least one named site and one sourced seasonal claim at destination or site scope. Review evidence quality and reuse terms manually.
