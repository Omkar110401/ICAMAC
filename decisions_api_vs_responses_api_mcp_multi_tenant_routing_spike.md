# Decisions API vs. Responses API — MCP Multi-Tenant Routing Spike

## 1. Executive Summary

* **Current State:** Incoming Model Context Protocol (MCP) client queries alongside tenant capability summaries are currently routed through Terra (`gpt-6.1-terra`) on the Responses API (`/v1/responses`). The pipeline relies on Structured Outputs with strict JSON schema parsing to extract an array of matching tenant IDs. No underlying query decomposition or parameter extraction is executed at this layer.
* **Proposed Spike:** Provision `gpt-6-luna` within a non-production APIM environment with targeted access to `POST /v1/decisions` to run a zero-risk shadow-mode evaluation directly against production Terra traffic.
* **Why It Fits:** Pure multi-label routing on the critical hot path represents the target operational envelope for the Decisions API. It provides significantly reduced latency, eliminates token generation overhead (`$0` output cost), outputs mathematically calibrated classification probabilities instead of self-reported stringified confidence, and strips out redundant JSON schema serialization and error-handling boilerplate.

---

## 2. Decisions API vs. Responses API for Routing

| Capability & Dimension | Decisions API (`gpt-6-luna`) | Responses / Generation API (`gpt-6.1-terra`) |
| :--- | :--- | :--- |
| **Best Fit** | Intent and queue routing, model-tier gating, strict policy checks, severity scoring | Tool calling with complex arguments, nested JSON generation, open-ended answers, token streaming |
| **Signal Quality** | True calibrated probabilities and confidence scores enabling direct numeric thresholding | Self-reported heuristic confidence strings/floats embedded in JSON text (unreliable for gating) |
| **Output Overhead** | Zero generated completion tokens (`$0` output cost on `gpt-6-luna`); `~150 ms` execution (`~10x` faster) | Incurs latency and cost for full output token generation, chain-of-thought/reasoning, and serialization |
| **Multi-Question Checks** | Parallel, isolated evaluations evaluated concurrently over shared input context | Requires sequential prompts or packing multiple classifications into a shared brittle JSON schema |
| **Schema & Parsing** | Strictly typed categorical or boolean values returned natively; zero parse failures | Requires strict JSON schemas, fallback parsing logic, repair loops, and refusal edge-case guards |

---

## 3. Model Availability: Why Only `gpt-6-luna`?

The `POST /v1/decisions` endpoint is engineered specifically for `gpt-6-luna`. General generative models such as `gpt-6.1-terra` remain bound to `/v1/responses`.

### Core Engineering & Practical Drivers

* **Aggressive Latency and Cost Reductions:** Luna delivers the primary value proposition of the Decisions API: `$0.10` per 1M input tokens, exactly `$0` for output tokens, and an estimated `~150 ms` round-trip latency (roughly a `10x` throughput improvement over standard Responses endpoints).
* **Bounded Operational Scope:** Multi-tenant gating and routing decisions represent closed classification problems. They do not require frontier-tier autoregressive text generation or deep parametric reasoning steps.
* **Dedicated Calibration Architecture:** The Decisions serving stack bypasses autoregressive token-by-token generation entirely, computing calibrated likelihood vectors directly from the prompt representations.
* **Architectural Separation:** Establish Luna on the Decisions API as the high-throughput, low-latency "front door" routing filter, reserving Terra on the Responses API strictly for edge-case resolution, ambiguous synthesis, or deep reasoning workloads.

---

## 4. Mapping to the Multi-Tenant MCP Routing Use Case

### Ingestion and Predicate Architecture

* **Shared Input Context:** Maintain the existing ingestion payload: pass the full raw MCP user query alongside standard capability manifests for all candidate tenants.
* **Parallel Boolean Predicates:** Replace the monolithic prompt instruction (*"Return a JSON object containing valid tenant IDs"*) with discrete, isolated boolean questions evaluated across the shared input. For example:
  > *"Given the tenant's capabilities, can Tenant X answer or help answer this question?"*
* **Elimination of Parsing Overhead:** Retain underlying domain routing boundaries and capability scope definitions, but strip out markdown guards, formatting schema definitions, and few-shot formatting artifacts.

### Multi-Label Routing Behavior

Consider candidate tenants: **Tenant X** (domains `a, b, c`), **Tenant Y** (domains `p, q, r`), and **Tenant Z** (domains `p, m, n`).

* **Independent Domain Overlap:** If an incoming request spans domains `(a/r)`, the Decisions API independently scores Tenant X high, Tenant Y high, and Tenant Z low, returning `[X, Y]`.
* **Shared Domain Coverage:** If a request touches domain `(a/p)`, Tenant X evaluates high for `a`, while both Tenant Y and Tenant Z evaluate high for `p`. The API natively emits `[X, Y, Z]`.

### Optimization for Recall Over Precision

The downstream MCP response aggregator is intentionally built to synthesize answers from all responding tenants while cleanly marking non-answering tenants as *"out of scope"* or *"data not found"*. Consequently:

* A **false positive** costs only one additional downstream API lookup.
* A **false negative** degrades user experience by dropping valid context the client requested.

### Thresholding Strategy and Fallback Boundaries

* **Inclusion Threshold ($T_{\text{include}}$):** Because queries can validly require parallel execution across multiple tenants, a single non-exclusive threshold (such as $T_{\text{include}} \in [0.4, 0.5]$, tuned against recorded query traffic) is sufficient. Single-winner softmax competition or manual reranking passes are unnecessary.
* **Constrained Terra Safety Net:** Retain Terra on Responses solely as a narrow exception pathway when all tenant predicates score below borderline confidence on unusual queries.
* **Context Preservation Warning:** If invoking Terra for disambiguation, never isolate only the low-confidence tenants (e.g., passing only `[Y, Z]`) to ask for the closest match. Without the full context of higher-scoring tenants (such as Tenant X), the model lacks comparative perspective.
* **Scale Considerations:** Parallel boolean predicates scale linearly for small-to-moderate tenant registries. If the tenant registry expands into hundreds of endpoints, incorporate an upstream semantic retrieval pass (vector embeddings or BM25) to pre-filter candidates before dispatching to Decisions.

---

## 5. Pitch for Manager & Shadow-Mode Spike Plan

> *"Right now we're using a heavy generative model (Terra on Responses) to do pure multi-label routing—returning a list of tenant IDs with no decomposition or extraction. OpenAI's Decisions API on `gpt-6-luna` is built specifically for this. I'd like to deploy `gpt-6-luna` in our non-prod APIM and run a quick shadow-mode spike to measure latency, cost, and routing accuracy against Terra."*

### Key Talking Points

* **Hot-Path Efficiency:** Eliminates significant token serialization cost and latency overhead on every inbound client interaction.
* **Reliable Probabilities:** Yields mathematically calibrated probability outputs suitable for numeric thresholding, replacing fragile JSON-wrapped string approximations.
* **Drop-in Compatibility:** Fits the existing routing topology—no query decomposition required, and downstream synthesizers already tolerate broader inclusion.
* **Zero Blast Radius:** Completely verifiable via passive asynchronous shadow mode against historical and staging traffic.

### Spike Execution Steps

1. **APIM Infrastructure Provisioning:** Configure `gpt-6-luna` within the non-production APIM gateway with access routes established for `POST /v1/decisions`.
2. **Traffic Replay Pipeline:** Fork representative staging queries asynchronously to execute both the legacy Terra Responses workflow and the parallel Decisions boolean pipeline.
3. **Core Validation Metrics:**
   * **Recall Fidelity:** Ensure Luna captures all valid routing targets identified by Terra, maintaining zero dropped responses.
   * **Latency Distribution:** Measure delta across p50, p95, and p99 routing execution phases.
   * **Cost Profile:** Project operational run-rate per 1,000 queries compared against legacy Terra token consumption.