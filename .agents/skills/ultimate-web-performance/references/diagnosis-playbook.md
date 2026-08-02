# Diagnosis Playbook

Read only the section matching the measured symptom. These are hypotheses to test, not automatic fixes.

## LCP or initial render

Break LCP into stages before touching code:

1. **Server response delay** — origin work, redirects, cache misses, geography, connection setup.
2. **Resource discovery delay** — LCP resource hidden behind CSS/JS/client rendering or requested at low priority.
3. **Resource load duration** — bytes, format, compression, CDN/origin throughput.
4. **Element render delay** — render-blocking CSS, fonts, JavaScript/hydration, main-thread work, visibility/animation gates.

Common experiments:

- cache or shorten the server path demonstrated by spans;
- render/discover the LCP content earlier;
- set correct priority for the confirmed LCP resource and remove competing mistaken priority;
- right-size/compress the specific image or font;
- reduce blocking work directly preceding the LCP paint.

Avoid blanket preload/preconnect additions. Each consumes bandwidth or connection capacity and needs waterfall evidence.

## INP or interaction lag

Decompose the slow interaction:

1. **Input delay** — earlier main-thread work blocks the handler.
2. **Processing duration** — event callbacks or synchronous framework work are expensive.
3. **Presentation delay** — style, layout, paint, or a large render/commit delays the next frame.

Trace the actual interaction and attribute the longest segment. Candidate experiments include shipping/executing less startup JavaScript, removing unnecessary work from the handler, yielding non-critical continuation work, narrowing state updates, reducing DOM/render scope, batching DOM reads and writes, or moving suitable compute off the main thread.

Do not add memoization without profiler evidence. It can add comparison and memory cost without changing the critical interaction.

## CLS

Use shift clusters and element attribution. Investigate:

- images, video, embeds, ads, and iframes without reserved geometry;
- content inserted above existing content;
- font fallback and late font swaps;
- animations that change layout rather than composite;
- hydration or responsive markup that changes after first paint.

Confirm that a visual movement is unexpected and user-visible before treating it as a defect.

## Network and bundles

Start from executed work and critical chains, not package reputation.

- Compare production chunk graphs and transfer sizes.
- Identify route-critical versus deferred modules.
- Use coverage carefully: code unused in one recording may serve another route or state.
- Test dynamic import boundaries against actual user timing; splitting can exchange execution cost for a request waterfall.
- Verify tree-shaking and side-effect metadata before rewriting imports.
- Attribute third-party cost by bytes, main-thread time, network priority, and business requirement.

For React/Next.js projects, consult the relevant installed `vercel-react-best-practices` rules after identifying the category.

## Fonts and images

- Identify which assets are above the fold and which one is the actual LCP candidate.
- Check intrinsic dimensions and responsive selection at representative viewports/densities.
- Compare decoded dimensions with rendered dimensions.
- Inspect font subsets, weights, fallback metrics, discovery, and render behavior.
- Do not lazy-load the confirmed LCP image; do not eagerly load every image.

## Rendering, animation, and scrolling

Use trace frames and rendering events to distinguish JavaScript, style, layout, paint, raster, and compositing cost.

- Find forced synchronous layout and its read/write call sites.
- Check DOM size only when trace or style/layout duration makes it relevant.
- Prefer compositor-friendly changes when visual equivalence is preserved.
- Test on representative hardware; a desktop trace can hide mobile GPU/CPU limits.

## Server, API, database, and cache

Only pursue these when they materially contribute to the web journey.

- Find sequential request/query waterfalls and dependency edges.
- Look for N+1 behavior at realistic cardinality.
- Inspect slow query plans and returned row/payload size before adding indexes.
- Separate compute time, queueing, pool wait, external dependency, and network transit.
- Verify cache keys, invalidation, personalization, authorization, and staleness requirements before caching.
- Treat concurrency and tail latency as separate from a single local request time.

## Hydration and client rendering

Correlate hydration work with the user-visible delay.

- Determine what HTML is available before JavaScript.
- Identify components or data boundaries forcing unnecessary client execution.
- Check serialization/payload size and duplicate client fetches.
- Prefer moving work off the critical path over hiding it behind a loading state.
- Preserve SEO, accessibility, and behavior while changing rendering boundaries.

## Build and developer performance

Only include build/HMR speed when the user explicitly places developer performance in scope. Measure cold and warm builds separately, inspect module graph/compiler traces, and avoid presenting faster local builds as faster end-user performance.

