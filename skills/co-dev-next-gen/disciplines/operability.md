# Operability

Long-lived workloads and shared infrastructure deploy and roll back cleanly across mixed versions and deployed clients, hold truthful lifecycles and failure-domain boundaries, stay legible and safely controllable under stress, recover reliably, and retire cleanly — proportionate to criticality tier and blast radius.

## Deployment and coexistence

Releases roll forward and back across non-atomic mixed-version fleets and non-retractable deployed clients — promoting the exact verified build across environments with destructive state changes decoupled from code deploys without rollout ceremony or permanent version-skew scaffolding.

**Desirable**

- Build-once artifact promotion
- Mixed-version coexistence
- Deploy-decoupled migration
- Progressive rollout

**Undesirable**

- Lockstep deploy assumption
- Rollback-breaking deploy
- Startup-migration race
- Rebuild-per-environment
- Shared cache or session skew
- Stale-client asset cliff
- Rollout theater
- Eternal skew scaffolding

## Process and job lifecycle

Services, workers, and scheduled jobs report local liveness apart from serving readiness, drain in-flight work within shutdown grace budgets, keep scheduled and batch runs time-safe, resumable where long-running, and non-overlapping across delays and interruptions, and keep local host resources bounded across long unattended uptime — without hair-trigger restarts or scheduler overbuild.

**Desirable**

- Separated lifecycle probes
- Drain-aware graceful shutdown
- Watermarked batch progress
- Cgroup-aligned runtime bounds

**Undesirable**

- Coupled liveness probe
- LB-drain shutdown race
- Cron overlap pile-up
- Misfire catch-up storm
- Wall-clock lookback gap
- DST schedule trap
- Restart-from-zero batch
- Unattended resource creep
- Hair-trigger liveness probe
- Scheduler overbuild

## Configuration and runtime controls

Runtime configuration stays environment-agnostic, while dynamic config, release toggles, and emergency levers steer live behavior safely without redeploys — validating changes before exposure, failing safe when control stores degrade, and keeping temporary flags and live overrides bounded and deploy-safe without knob sprawl or premature control platforms.

**Desirable**

- Fail-fast typed config
- Progressive config rollout
- Purpose-separated flags
- Safe local control fallback

**Undesirable**

- Global config blast
- Environment-name branching
- Stale-reload illusion
- Feature-flag graveyard
- Untested kill switch
- Silent override clobber
- Knob sprawl
- Premature control plane

## Observability and alerting

Operational signals expose consumer-visible health, silent stalls, and correlated cross-hop failure context tied to exact running builds and config — staying bounded, non-blocking, and fate-independent under failure without paging on noise or telemetry sprawl.

**Desirable**

- Consumer-proximal SLIs
- Symptom-based alerting
- Dead-man's detection
- End-to-end correlation
- Live build attribution

**Undesirable**

- Cause-based paging
- Telemetry fate sharing
- Log-flood amplification
- Synchronous telemetry coupling
- Correlation break
- Tail-blind sampling
- Observability theater
- Unactionable paging

## Backup, replay, and reconciliation

Durable systems hold isolated, restore-verified recovery paths alongside safe, bounded seams for inspecting and redriving failed work, replaying history, and reconciling drift — without secondary replay harm, unbounded self-healing, or speculative disaster-recovery or ops platforms.

**Desirable**

- Restore-verified PITR
- Isolated backup custody
- Scoped dry-run replay
- Blast-capped reconciliation

**Undesirable**

- Paper backup
- Fate-sharing backup
- Write-only DLQ
- Replay storm
- Side-effect-unsafe replay
- Runaway reconciler
- Raw-SQL surgery default
- DR orchestration overkill
- Admin-platform sprawl

## Topology and failure domains

Runtime topologies isolate real infrastructure failure domains, separate hard critical paths from soft degradable dependencies, and keep live data planes serving independently through control-plane outages and cold restarts — without speculative multi-region or cellular overbuild.

**Desirable**

- Static stability
- Hard vs. soft dependency tiering
- Exercised degraded modes

**Undesirable**

- Correlated failure domain
- Hidden single point of failure
- Control-plane fate sharing
- Soft-dependency hard-coupling
- Boot-time circular dependency
- Untested failover
- Active-active cosplay
- Premature cellular architecture

## Infrastructure stewardship

Shared infrastructure stays declaratively reproducible across environments, shields stateful resources from accidental replacement, tracks renewals and quota ceilings, preserves routine engine and runtime upgrade headroom, and keeps ownership and teardown boundaries clean without click-ops drift or platform overbuild.

**Desirable**

- Declarative infrastructure
- Drift detection
- Stateful destroy protection
- Automated renewal and quota tracking

**Undesirable**

- Click-ops snowflake
- Destroy-and-recreate trap
- Reconciler fight
- Expiry or quota cliff
- EOL upgrade cliff
- Unowned surface
- Tangled teardown
- Zombie infrastructure
- IaC abstraction bloat
- Premature internal platform
