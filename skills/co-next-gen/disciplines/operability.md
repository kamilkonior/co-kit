# Operability

Long-lived workloads and shared infrastructure deploy and evolve safely, stay observable and controllable in unattended operation, isolate failures, recover reliably, and retire cleanly.

## Deployment and coexistence

Releases promote the same tested build through environments and roll forward or back across mixed-version fleets and deployed clients, decoupling destructive state shifts from code deploys.

**Desirable**

- Build-once artifact promotion
- Mixed-version coexistence
- Deploy-decoupled migration
- Progressive rollout

**Undesirable**

- Lockstep deploy
- Rollback-breaking deploy
- Startup-migration race
- Cache or session skew
- Stale-client asset cliff
- Over-engineered rollout
- Stale compatibility bridge

## Process and job lifecycle

Processes, workers, and scheduled jobs report health accurately, drain or checkpoint work within shutdown budgets, bound host footprints over long uptime, and absorb schedule drift.

**Desirable**

- Separated lifecycle probes
- Graceful shutdown drain
- Watermarked batch progress
- Cgroup-aligned runtime bounds

**Undesirable**

- Dependency-coupled liveness
- Shutdown drain race
- Cron overlap pile-up
- Misfire catch-up storm
- Wall-clock lookback gap
- DST schedule trap
- Unbounded disk or log creep
- Hair-trigger liveness probe
- Scheduler overbuild

## Configuration and runtime controls

Code stays free of environment-name branching while runtime configuration validates upfront, and runtime toggles and kill switches roll out safely, fail safe locally, and retire cleanly.

**Desirable**

- Fail-fast typed config
- Purpose-separated flags
- Last-known-good fallback

**Undesirable**

- Global config blast
- Environment-name branching
- Stale-reload illusion
- Untested kill switch
- Silent override clobber
- Feature-flag graveyard
- Config-knob sprawl
- Premature control plane

## Observability and alerting

Operational signals surface user-visible degradation, silent stalls, and actionable failure context without blocking the workload, sharing its fate, or collapsing monitoring under cardinality spikes.

**Desirable**

- Consumer-proximal SLIs
- Symptom-based alerting
- Dead-man's switch
- End-to-end correlation
- Live build attribution

**Undesirable**

- Metric cardinality explosion
- Telemetry fate sharing
- Synchronous telemetry coupling
- Log-flood amplification
- Tail-blind sampling
- Unactionable paging
- Telemetry sprawl

## Backup, replay, and reconciliation

Durable systems keep isolated, restore-verified backups alongside bounded, side-effect-safe seams for replaying failed work and reconciling drift.

**Desirable**

- Restore-verified backups
- Isolated backup custody
- Scoped dry-run replay
- Blast-capped reconciliation

**Undesirable**

- Cross-store RPO mismatch
- Write-only DLQ
- Replay storm
- Stale-replay side effects
- Runaway reconciler
- Manual database surgery
- Premature DR automation
- Premature admin tooling

## Topology and failure domains

Runtime topologies isolate failure domains, keep serving paths independent of control-plane outages and cold restarts, and contain soft-dependency failures via exercised degraded modes.

**Desirable**

- Static stability
- Hard vs. soft dependency tiering
- Exercised degraded modes

**Undesirable**

- Correlated failure domain
- Hidden single point of failure
- Control-plane fate sharing
- Circular boot dependency
- Untested failover
- Speculative active-active
- Premature cellular architecture

## Infrastructure stewardship

Shared infrastructure stays declaratively reproducible, shields stateful resources from accidental replacement, and stays ahead of renewals, quotas, upgrades, ownership, and teardown.

**Desirable**

- Declarative infrastructure
- Drift detection
- Stateful destroy protection

**Undesirable**

- Snowflake infrastructure
- Monolithic IaC state
- Destroy-and-recreate trap
- Reconciler fight
- Expiry or quota cliff
- EOL upgrade cliff
- Unowned surface
- Tangled teardown
- Zombie infrastructure
- IaC abstraction bloat
