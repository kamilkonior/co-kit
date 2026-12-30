# Operability

Long-lived workloads, deployed clients, and shared infrastructure deploy safely, stay observable and controllable unattended, isolate failures, recover reliably, and age and retire cleanly.

## Deployment

Releases promote immutable builds across environments, roll forward or back across mixed-version fleets and deployed clients, and keep destructive state shifts decoupled.

**Desirable**

- Build-once artifact promotion
- Mixed-version coexistence
- Deploy-decoupled migration

**Undesirable**

- Lockstep deploy
- Rollback-breaking deploy
- Startup-migration race
- Cache or session skew
- Stale-client asset cliff
- Over-engineered rollout

## Process lifecycle

Processes report health accurately, drain or checkpoint in-flight work within shutdown budgets, and bound long-uptime host footprints and voluntary disruptions.

**Desirable**

- Separated lifecycle probes
- Graceful shutdown drain
- Cgroup-aligned runtime bounds

**Undesirable**

- Dependency-coupled liveness
- Shallow readiness probe
- Shutdown drain race
- Swallowed SIGTERM
- Unbounded disk or log creep
- Deadlocking disruption budget
- Hair-trigger liveness probe

## Scheduled jobs

Scheduled jobs and batch pipelines handle schedule drift, overlaps, reruns, and missing upstream inputs safely while bounding duration and catch-up.

**Desirable**

- Watermarked batch progress
- Backfill-safe reruns

**Undesirable**

- Cron overlap pile-up
- Stuck-lock permanent halt
- Wall-clock lookback gap
- DST schedule trap
- Misfire catch-up storm
- Silent empty-input pass
- Runaway batch job
- Scheduler overbuild

## Runtime configuration

Boot config parameterizes environments explicitly and validates fail-fast; live config and kill switches propagate safely, reload coherently, fail safe locally, and retire cleanly.

**Desirable**

- Fail-fast boot config
- Purpose-separated flags
- Last-known-good fallback

**Undesirable**

- Global config blast
- Environment-name branching
- Torn or stale reload
- Untested kill switch
- Silent override clobber
- Feature-flag graveyard
- Config-knob sprawl

## Observability

Operational signals surface user-visible degradation, silent stalls, and correlated failure context with bounded volume and cardinality, staying non-blocking and fate-isolated from serving paths.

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

## State recovery

Durable state recovers cleanly through isolated, restore-verified backups to real RPO and RTO and bounded, dry-runnable, side-effect-safe replay and reconciliation seams.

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

## Failure domains

Topologies isolate failure domains, keep serving paths statically stable across control-plane loss, survive cold boot, surface gray failures, and exercise relied-upon degraded modes and failover.

**Desirable**

- Static stability
- Hard vs. soft dependency tiering
- Exercised degraded modes

**Undesirable**

- Correlated failure domain
- Hidden single point of failure
- Control-plane fate sharing
- Circular boot dependency
- Gray-failure blindness
- Untested failover
- Speculative active-active

## Infrastructure as code

Shared infrastructure stays declaratively reproducible within isolated state and environment boundaries, guarding stateful resources against accidental replacement and controller conflicts.

**Desirable**

- Plan-diff review
- Drift detection
- Stateful destroy protection

**Undesirable**

- Snowflake infrastructure
- Monolithic IaC state
- Cross-environment bleed
- Destroy-and-recreate trap
- Reconciler fight
- IaC abstraction bloat

## System lifespan

Deployed systems stay ahead of renewal, quota, and platform EOL horizons and keep resource ownership scoped for verified, clean teardown.

**Desirable**

- Automated renewal
- Lifecycle-scoped ownership

**Undesirable**

- Expiry or quota cliff
- EOL upgrade cliff
- Tangled teardown
- Zombie infrastructure
- Speculative platform churn
