# Phased implementation plan

## Decisions for owner review

| Decision | Proposed starting point | Trade-off or review needed |
| --- | --- | --- |
| Geographic boundaries and launch coverage | Assign one editorial region per destination and store jurisdiction independently. Approve an explicit destination shortlist across all three regions. | This accommodates US Caribbean jurisdictions while requiring an explicit inclusion policy for places at regional boundaries. Set the minimum launch count and regional balance. |
| Heatmap row and evidence policy | Use destination rows with direct destination evidence and named sites in details. | This keeps claim scope clear but may produce sparse rows where data exists mainly at site level. Review site rows or a documented aggregation rule after the data pilot. |
| Ratings | Use the three condition labels plus unknown. Review example source-to-label mappings before importing the catalog. | Categorical ratings are readable and require editorial judgment. Metric-only views would reduce judgment and make annual comparisons harder. |
| Wildlife display | Offer a separate wildlife view with an optional single species selection. | Separate legends reduce confusion. An overlay would make simultaneous comparison easier and increase visual density. |
| Experience and month | Filter by diver experience using site-level evidence. Use month to focus the annual view and scope wildlife and applicable site eligibility. | Users can compare the full year while filtering. Review the experience vocabulary and behavior for sites with specialized requirements. |
| Units | Store metric values. Decide whether to offer a unit toggle at launch. | Supporting both unit systems helps the initial audience and adds display and testing work. |
| Catalog packaging | Bundle one validated catalog and measure the production payload. | Simple atomic deploys suit a small launch dataset. Approve a size budget after measuring the pilot and split by region if needed. |
| Licensing and stewardship | Choose a code license and a compatible policy for the original dataset and contributions. Assign a data maintainer and review cadence. | Sources may impose different reuse terms. The maintainer needs a process for corrections, broken links, and stale claims. |
| Host integration | Keep the independent Netlify site and configure the prefix-stripping proxy on rasha.dev. | Releases are independent, while public availability depends on both sites and access to the host routing configuration. Confirm host ownership and staging access. |

## Delivery sequence

1. **Review and data pilot.** Resolve launch decisions, confirm representative named destinations and sites across the three regions, and sample the available evidence. Exercise missing metrics, conflicting sources, site-specific requirements, and wildlife timing that differs from favorable diving. Exit when the shortlist and publication rules are approved.
2. **Foundation and validation.** Scaffold the React, TypeScript, and Vite project. Configure Tailwind, shadcn/ui, Vitest, and base-aware builds. Implement the Zod catalog schema, referential validation, and invalid-data fixtures. Exit when bad catalog edits fail the build and a small reviewed catalog passes.
3. **Annual comparison and shareable state.** Build heatmap, view controls, search, filters, and URL history. Add tests for combined site/month matches, unknown states, stale links, and URL round-tripping. Exit when all 12 months remain visible in the comparison model and supported links restore state.
4. **Details, launch dataset, and accessibility.** Add destination and site details and load the approved catalog. Review claim provenance and geography, test keyboard and screen-reader navigation, and verify touch targets, contrast, and mobile scrolling. Exit when the product acceptance criteria pass against the launch dataset.
5. **Deploy and verify.** Connect the independent GitHub repository to Netlify, enable builds and previews, and verify the production artifact through a staging proxy. Configure the rasha.dev rewrite after staging passes. Check direct links, assets, missing resources, refresh, and rollback at the public path. Exit when the public URL passes those checks and the maintainer can publish a catalog correction through the normal contribution workflow.
