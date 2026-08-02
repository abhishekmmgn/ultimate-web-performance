# Measurement Protocol

Use this protocol to make before/after comparisons reproducible. Adapt it to the target; do not collect every metric by default.

## 1. Select the metric from the symptom

| User symptom | Primary evidence | Supporting evidence |
|---|---|---|
| Main content appears late | Field LCP; lab LCP breakdown | TTFB, resource delay/duration, render delay, request chain |
| Click, tap, or typing lags | Field INP; lab interaction trace | Input delay, handler duration, presentation delay, long tasks |
| Content jumps | Field/lab CLS | Shift clusters, unstable elements, font/image/ad timing |
| Navigation feels slow | User timing or navigation span | Request waterfall, server timing, rendering/commit time |
| API-backed UI waits | End-to-end journey duration | Server spans, query count/time, cache hit rate, payload size |
| Scrolling/animation stutters | Frame/long-animation-frame evidence | Main-thread work, style/layout/paint, compositing |
| Download/startup is heavy | Transfer and executed bytes | Chunk graph, coverage, parse/compile/evaluation time |

Core Web Vitals are field metrics. Lab tools can reproduce LCP and CLS. A load-only Lighthouse run reports TBT as a lab diagnostic; it does not measure real interaction INP.

## 2. Record conditions

Capture enough detail for another agent to repeat the run:

- exact commit/worktree state and production or development build;
- URL, route parameters, account/role, dataset, viewport, browser version;
- device/CPU and network conditions, including whether throttling is simulated;
- cold/warm HTTP cache, application cache, service worker, CDN, and backend cache state;
- extension/incognito state and other meaningful environmental noise;
- exact action sequence and wait condition;
- command/tool version and output artifact path.

Do not compare measurements whose important conditions differ.

## 3. Field before lab

When field data is available:

1. Segment by route/template, device class, geography, and relevant release.
2. Use distribution/percentiles rather than averages. For Core Web Vitals, verify the current official aggregation rule before reporting compliance.
3. Check sample size and time window.
4. Use field evidence to choose the user journey and metric for lab reproduction.

Field data may lag releases and may mix page populations. State those limits explicitly.

## 4. Reproduce in the lab

### Load

- Measure a production build.
- Navigate from a defined starting state.
- Capture a performance trace and network waterfall together when possible.
- Identify the LCP element and break the metric into server response, discovery/resource, and render components.
- Inspect critical request chains, connection setup, priority, caching, compression, and bytes.

### Interaction

- Load the page, reach a stable state, and perform the exact slow action.
- Record from before input until the next paint and any resulting async work.
- Separate input delay, handler work, and presentation delay.
- Attribute long tasks to call frames/modules and rendering work to affected elements.

### Server/data

- Trace from incoming request through external calls and database queries.
- Record p50/p95/p99 where existing telemetry supports it.
- Check query count as well as duration; one fast N+1 sequence may become slow at production cardinality.
- Record cache hit/miss state, connection pool behavior, payload size, and concurrency assumptions.

## 5. Sample and summarize

- Warm up tooling separately from measured runs when appropriate.
- Use repeated samples; five is a useful minimum for a quick local comparison, but high-noise or high-stakes cases need more.
- Preserve raw values.
- Prefer median plus min/max or interquartile range for skewed timings.
- Randomize or alternate baseline/candidate order when environmental drift is likely.
- A delta inside normal variation is inconclusive, not a win.

## 6. Validate the candidate

Use the same measurement recipe. Compare:

- primary metric and predicted subpart;
- run-to-run variation;
- secondary performance metrics;
- transferred/executed bytes and server cost where relevant;
- correctness, visual behavior, accessibility, SEO, and data freshness guards.

Classify the result:

| Result | Decision |
|---|---|
| Clear improvement beyond noise; guards pass | Keep |
| Directionally better but inconclusive | Revise or collect more samples |
| No meaningful movement | Revert unless it removes complexity independently |
| Primary metric improves but another material metric or correctness regresses | Revert or redesign |

## 7. Current primary references

Verify date-sensitive details against primary sources:

- Web Vitals overview: https://web.dev/articles/vitals
- Core Web Vitals tooling workflow: https://web.dev/articles/vitals-tools
- Chrome DevTools Performance panel: https://developer.chrome.com/docs/devtools/performance
- Lighthouse performance scoring: https://developer.chrome.com/docs/lighthouse/performance/performance-scoring

