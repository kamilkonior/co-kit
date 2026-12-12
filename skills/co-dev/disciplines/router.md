# Discipline Router

Read each discipline file in full before acting when it governs the active surface or risk (more than one may apply). Leave non-matching or merely tangential files unread, and do not load disciplines for pure local internals that touch none of these domains.

- `data-and-state.md` — persistent storage, schemas, domain state lifecycles, derived views or data retention and deletion
- `contracts.md` — cross-boundary or public interfaces such as APIs, RPCs, CLIs, SDKs, webhooks, event schemas, wire formats or plugin SPIs
- `concurrency-and-distribution.md` — concurrent execution, shared mutable state, transactions, async tasks, background workers, queues or brokers, locks or leases, consistency boundaries, durable workflows or cross-process coordination
- `security-and-privacy.md` — authentication, sessions or tokens, authorization or delegation, multi-tenancy or workload isolation, secrets or cryptography, personal or sensitive data or erasure, security audit logs, untrusted parsing, uploads or execution, or outbound egress boundaries
- `interaction.md` — human-operated interactive surfaces such as web, mobile or desktop GUIs, interactive TUIs, dashboards or multi-step user workflows
- `scale-and-performance.md` — latency-sensitive hot paths, high-throughput or skewed workloads, high-volume or fast-growing datasets, bulk or large payloads, caching or precomputation, fan-out topologies, partitioning or sharding, or material infrastructure, egress or metered-API costs
- `operability.md` — long-lived services, workers, pipelines, scheduled jobs, deployed clients or shared infrastructure, or deploy compatibility, runtime controls, process lifecycle, observability, backup, replay or reconciliation, configuration, upgrade or teardown seams
- `probabilistic-systems.md` — non-deterministic, statistical, fuzzy or drifting components such as ML models, LLMs, agentic loops, RAG, ranked search, recommenders, classifiers or forecasters, or their prompts, feature or retrieval pipelines, thresholds, guardrails or evals
