# Dependency-Heavy Next.js Application Triage

Use this reference for Next.js applications with many UI systems, data clients, third-party SDKs, and media-rich features. The goal is to find route-specific cost without assuming every declared dependency ships to every user.

## Build a route cost map

For the measured route, classify relevant code and dependencies:

| Boundary | Questions |
|---|---|
| Server Component | What executes on the server? What data is serialized into the client payload? |
| Client Component | Where does the nearest `"use client"` boundary begin? Which imports become reachable from it? |
| Route handler/action | Which SDK, database, AI, CMS, or external calls contribute to response time? |
| Build time only | Is the package used by code generation, preprocessing, or static generation rather than runtime? |
| Deferred feature | Is it required for initial render, later interaction, or a different route entirely? |

Confirm reachability using the production build/chunk graph, trace, or request waterfall. Do not infer bundle cost from `package.json` alone.

## Use existing project tooling first

Look for:

- a configured Next.js bundle analyzer and production build scripts;
- Playwright journeys that can reproduce authenticated routes and interactions;
- Web Vitals/RUM or product analytics instrumentation;
- route/server timings, database logs, and platform traces;
- existing image, font, caching, and third-party script configuration.

Run tools in the project's supported mode. A dependency being installed does not mean its analyzer or test configuration is valid for the current framework version; verify the actual scripts and configuration.

## Client-bundle candidates

Interactive maps, charts, carousels, drag-and-drop, animation, rich CMS widgets, video players, PDF/canvas generation, fuzzy search, large parsers, and broad icon/component libraries can be expensive when route-critical. For each candidate:

1. Prove it is in the measured route's client graph.
2. Determine transferred, parsed, evaluated, and main-thread cost.
3. Determine whether it is required before the target user milestone.
4. Test the smallest suitable boundary: server rendering, direct import, dynamic import, interaction-triggered load, worker, or feature isolation.
5. Remeasure; a new chunk can create a later waterfall or interaction delay.

Do not lazy-load content that defines the route's LCP or first required interaction merely because a library is large.

## Client/server boundary leaks

Pay special attention to:

- large client boundaries that pull otherwise static descendants into the client graph;
- server-capable SDKs or Node-oriented utilities imported through client-reachable modules;
- environment-conditional imports whose final build reachability is unclear;
- duplicated libraries or major versions that actually appear in the same runtime graph;
- large objects serialized from Server Components to Client Components;
- browser polyfills introduced by packages intended for server use.

Use final build evidence. Source-level import names alone can mislead because framework transforms, package exports, tree-shaking, and side-effect metadata affect output.

## Data and navigation paths

Applications combining Server Components, Supabase/GraphQL clients, React Query, CMS data, and browser fetching can accidentally fetch the same data more than once or serialize more than the client needs.

Map the actual dependency graph:

`navigation -> server render/route -> external and database calls -> RSC/HTML -> hydration -> client refetch`

Check for:

- sequential work that has no true dependency;
- server fetch followed by an immediate client refetch;
- query keys or cache scopes that prevent safe deduplication;
- unbounded result sets or oversized GraphQL selections;
- authentication/session checks repeated across the same request path;
- cache misses caused by incorrect keys or dynamic rendering choices;
- loading boundaries that improve paint timing but create layout instability or hide a slower completion milestone.

Preserve authorization, freshness, and invalidation semantics when changing cache or fetch behavior.

## Server and third-party work

AWS, AI, payments, email, geocoding, image recognition, and CMS management calls may dominate a user journey even though they never enter the browser bundle.

- Trace their contribution to the user-visible request.
- Separate necessary synchronous results from work that can safely run later.
- Check payload size, retries, concurrency limiting, regional distance, cold starts, and connection reuse.
- Avoid moving work to the background when the user-visible response or correctness depends on its result.
- Do not replace SDKs or rewrite integrations until profiling identifies meaningful cost.

Third-party browser code such as analytics, media, maps, and CMS widgets should be evaluated for both network/main-thread cost and product requirements. Delaying it may affect consent, attribution, analytics completeness, or feature readiness; make that tradeoff explicit.

## React-specific implementation

After measurement identifies a React/Next.js cause, consult the relevant `vercel-react-best-practices` rule rather than copying its entire catalog into context. Typical categories include waterfalls, bundle boundaries, server serialization, client fetch deduplication, rerenders, and rendering work.

The ultimate performance skill remains the authority for prioritization and verification: a best-practice-shaped change is still an experiment until the target metric moves.

