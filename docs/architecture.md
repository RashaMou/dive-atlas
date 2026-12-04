# Dive Atlas architecture

## Application boundaries

Publish a React and TypeScript SPA built with Vite. Use Tailwind CSS for layout and styling and shadcn/ui for controls and panels. Use a semantic table for the heatmap with scoped headers and actionable cells. Keep filter and projection logic in pure TypeScript functions and cover them with Vitest.

Commit versioned JSON in one catalog initially. At build time, run Zod shape checks and cross-record validation before publishing. Import the catalog into the build, derive lookup indexes on startup, and keep data, query logic, and UI in separate modules. Bundled data gives each deployment a consistent snapshot. Every data correction requires a rebuild and catalog growth increases startup cost. Measure before adopting static per-region files, which would add request and loading states.

Keep the dataset in metric units and convert only for display if unit switching is approved. Use a neutral, labeled unknown state. Project destination-level conditions from explicit destination evidence. Show site evidence in detail panels and keep its scope visible. An inferred rollup could increase apparent coverage but would require a defensible way to handle conflicting sites and gaps.

## Filter and URL behavior

Use query parameters on one page. A proposed URL is `/scuba/?region=caribbean&country=bq&month=5&species=example-species&level=beginner&view=wildlife&q=reef&destination=example-destination`. IDs are stable and the example identifiers are illustrative. Parse with URLSearchParams and validate against the catalog. Omit defaults when serializing. Ignore unsupported keys and invalid values. Drop an incompatible geography selection when its parent changes.

Push history entries for committed control and panel changes. Replace the current entry during live search edits after the first search change creates a history entry. Reparse on browser navigation. Keep focus, scroll, and transient control state local.

- Geography matches the destination's explicit region and jurisdiction. Search matches normalized names and aliases.
- A month alone focuses the comparison and leaves all destinations visible. With a species filter, wildlife view, or experience filter, it scopes applicable seasonal evidence or site eligibility to that month. Without a selected month, seasonal matching can use any month.
- In the conditions view, a species filter affects which rows appear. Cell colors still show conditions. In the wildlife view, cells show documented seasonal evidence for the selected species, or any cataloged species when unselected.
- Experience represents the diver's level. A compatible site has a sourced minimum at or below that level, subject to any applicable month-specific requirements. When both experience and wildlife are selected, require a compatible named site and wildlife evidence applicable to that site in a common eligible month. A destination-wide wildlife record can qualify only if its source expressly covers that site. Unknown eligibility does not satisfy an active experience filter. Treat certification and additional requirements as separate detail fields.
- Selecting a cell sets the destination and month. If the combination no longer matches active row filters, keep the opened destination panel addressable and indicate that it falls outside the filtered results.

## Deployment

Use an independent GitHub repository and publish the Vite output from the Dive Atlas Netlify site. For production, build with `base: '/scuba/'` and publish the output at the upstream site's root. On the Netlify site serving rasha.dev, redirect the exact `/scuba` path to `/scuba/`, then add a 200 proxy rewrite from `/scuba/*` to `https://<atlas-site>.netlify.app/:splat` ahead of any catch-all. The rewrite strips the prefix upstream while the browser continues to request `/scuba/` URLs. Resolve any host files that shadow the proxy during staging. [Vite public base path](https://vite.dev/guide/build#public-base-path) · [Netlify proxy rewrites](https://docs.netlify.com/manage/routing/redirects/rewrites-proxies/)

Keep detail state in the query string so the upstream needs only its root document and static assets. Use Vite-managed imports or base-aware URLs for static resources. Standalone branch previews can use a root-base build. Exercise the production artifact through a staging host proxy to validate both sites together.

Verify slash normalization with existing query parameters, direct shared links, reloads, history navigation, asset content types, missing asset 404s, and deploy/rollback behavior through the public path. The proxy and preview setup remain untested until the two sites are available.
