# Data Model Suggestion 2: Event-Sourced / Audit-First (CQRS)

> Project: Developer Experience Analytics · Created: 2026-05-11

## Philosophy

This model treats the platform as a stream of immutable events rather than a set of mutable relational tables. Every change — a PR being opened, a deployment succeeding, a survey response submitted, a sentiment score computed — is recorded as an immutable event in a central event store. Read-optimized "projection" tables (materialized views) are rebuilt from the event stream to serve dashboards, reports, and AI analysis.

This architecture is a natural fit for a developer analytics platform because the core problem is inherently temporal: "What happened to this team's metrics over time, and why?" Event sourcing makes temporal queries native rather than bolted on. The immutable audit trail also satisfies compliance requirements (GDPR audit logs, SOC 2 change tracking) without additional instrumentation. Systems like Martin Fowler's Event Sourcing pattern, Azure Event Sourcing, and financial ledger systems use this approach.

The CQRS (Command Query Responsibility Segregation) pattern separates write operations (appending events) from read operations (querying projections). This means the write path is append-only and fast, while the read path uses denormalized projections tailored to specific dashboard needs.

**Best for:** Organizations that need complete audit trails, temporal "what was true on date X?" queries, strong compliance posture, and AI-powered analysis of change patterns over time.

**Trade-offs:**
- (+) Complete, immutable audit trail — every state change is recorded forever
- (+) Temporal queries are native: "What was this team's DORA level 6 months ago?" is a simple event replay
- (+) AI causal analysis benefits from rich event sequences rather than point-in-time snapshots
- (+) Write path is append-only — extremely fast ingestion from multiple data sources
- (+) Multiple read models can be built from the same event stream (dashboard view, export view, AI analysis view)
- (-) Higher storage requirements — events accumulate indefinitely
- (-) Read model projection logic adds complexity — bugs in projections require replay
- (-) Simple queries ("current team roster") require projection tables rather than direct reads
- (-) Event schema evolution requires careful versioning (upcasting)
- (-) Eventual consistency between event store and read projections

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| DORA Metrics (Forsgren et al.) | DORA values computed as projections from deployment and incident event streams |
| SPACE Framework (ACM 2021) | SPACE dimension scores projected from survey_response_submitted events |
| DevEx / DX Core 4 (ACM 2023) | Survey events carry DevEx dimension metadata for projection grouping |
| OpenTelemetry (OTLP) | Pipeline events modeled as spans with parent-child relationships |
| CloudEvents v1.0 (CNCF) | Event envelope format follows CloudEvents spec for interoperability |
| ISO 8601 | All event timestamps in UTC TIMESTAMPTZ |

---

## Core: Event Store

```sql
-- The single source of truth: an append-only event log
CREATE TABLE events (
    event_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id       UUID NOT NULL,            -- aggregate root ID (team, repo, campaign)
    stream_type     VARCHAR(50) NOT NULL,     -- team, repository, survey_campaign, user
    event_type      VARCHAR(100) NOT NULL,    -- e.g. pr_opened, deployment_succeeded, survey_submitted
    event_version   INTEGER NOT NULL DEFAULT 1,  -- schema version for upcasting
    org_id          UUID NOT NULL,
    team_id         UUID,                     -- NULL for org-level events
    occurred_at     TIMESTAMPTZ NOT NULL,     -- when the event actually happened in the source system
    recorded_at     TIMESTAMPTZ NOT NULL DEFAULT now(),  -- when we recorded it
    actor_type      VARCHAR(20),              -- user, system, integration
    actor_id        VARCHAR(255),             -- who/what caused this event
    payload         JSONB NOT NULL,           -- event-specific data
    metadata        JSONB DEFAULT '{}',       -- correlation_id, causation_id, source
    sequence_num    BIGINT NOT NULL,          -- monotonically increasing per stream
    UNIQUE(stream_id, sequence_num)
) PARTITION BY RANGE (occurred_at);

-- Monthly partitions for manageable data volumes
CREATE TABLE events_2026_01 PARTITION OF events
    FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
CREATE TABLE events_2026_02 PARTITION OF events
    FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');
-- ... (created dynamically by a partition management job)

CREATE INDEX idx_events_stream ON events(stream_id, sequence_num);
CREATE INDEX idx_events_type ON events(event_type, occurred_at);
CREATE INDEX idx_events_org ON events(org_id, occurred_at);
CREATE INDEX idx_events_team ON events(team_id, occurred_at) WHERE team_id IS NOT NULL;
CREATE INDEX idx_events_payload ON events USING GIN (payload jsonb_path_ops);
```

### Event Type Catalog

```sql
-- Registry of all known event types with their JSON schema
CREATE TABLE event_type_registry (
    event_type      VARCHAR(100) PRIMARY KEY,
    category        VARCHAR(50) NOT NULL,    -- scm, cicd, survey, wellbeing, ai, admin
    description     TEXT,
    payload_schema  JSONB NOT NULL,          -- JSON Schema for payload validation
    current_version INTEGER NOT NULL DEFAULT 1,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Example entries:
-- event_type: 'pr_opened'
-- category: 'scm'
-- payload_schema: {
--   "type": "object",
--   "properties": {
--     "repository_id": {"type": "string"},
--     "pr_number": {"type": "integer"},
--     "title": {"type": "string"},
--     "author_email": {"type": "string"},
--     "additions": {"type": "integer"},
--     "deletions": {"type": "integer"},
--     "draft": {"type": "boolean"},
--     "ai_generated_pct": {"type": "number"}
--   }
-- }
```

### Event Types by Domain

```
SCM Events:
  - commit_pushed           { sha, repo_id, author, additions, deletions, ai_generated_pct }
  - pr_opened               { repo_id, pr_number, title, author, additions, deletions, draft }
  - pr_review_requested     { repo_id, pr_number, reviewer }
  - pr_review_submitted     { repo_id, pr_number, reviewer, state, sentiment_score }
  - pr_approved             { repo_id, pr_number, reviewer }
  - pr_merged               { repo_id, pr_number, merge_sha, time_to_merge_sec }
  - pr_closed               { repo_id, pr_number, reason }

CI/CD Events:
  - pipeline_started        { repo_id, pipeline_name, trigger_type, environment }
  - pipeline_completed      { repo_id, pipeline_name, status, duration_sec }
  - task_started            { pipeline_id, task_name, task_type }
  - task_completed          { pipeline_id, task_name, status, duration_sec }
  - deployment_started      { repo_id, environment, sha }
  - deployment_succeeded    { repo_id, environment, sha, duration_sec }
  - deployment_failed       { repo_id, environment, sha, error }
  - deployment_rolled_back  { repo_id, environment, sha, rollback_reason }

Incident Events:
  - incident_triggered      { external_id, severity, title, source }
  - incident_acknowledged   { external_id }
  - incident_resolved       { external_id, time_to_recover_sec }

Survey Events:
  - survey_campaign_created { template_id, team_id, period_start, period_end }
  - survey_delivered        { campaign_id, user_id, channel }
  - survey_response_submitted { campaign_id, user_id, answers: [{question_id, dimension, value}] }
  - survey_campaign_closed  { campaign_id, response_rate }

Wellbeing Events:
  - wellbeing_assessed      { team_id, period, signals: {sentiment, responsiveness, ...}, index }
  - sentiment_analyzed      { pr_id, comment_index, score, label }

AI Events:
  - insight_generated       { team_id, type, severity, title, narrative, signals, actions }
  - insight_acknowledged    { insight_id, user_id }
  - correlation_detected    { team_id, metric_a, metric_b, coefficient, p_value }
  - ai_code_assessed        { team_id, repo_id, period, ai_pct, tool_detected }

Admin Events:
  - org_created             { name, plan }
  - team_created            { name, parent_id }
  - team_member_added       { user_id, role }
  - team_member_removed     { user_id }
  - data_source_connected   { provider, name }
  - data_source_synced      { provider, records_fetched }
```

---

## Read Projections (Materialized Views)

These tables are rebuilt from events. They can be dropped and recreated at any time by replaying the event stream.

### Projection: Current Organization State

```sql
CREATE TABLE proj_organizations (
    id              UUID PRIMARY KEY,
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan_tier       VARCHAR(50) NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE TABLE proj_teams (
    id              UUID PRIMARY KEY,
    org_id          UUID NOT NULL,
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL,
    parent_team_id  UUID,
    manager_id      UUID,
    member_count    INTEGER DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE TABLE proj_team_members (
    team_id         UUID NOT NULL,
    user_id         UUID NOT NULL,
    role            VARCHAR(50),
    joined_at       TIMESTAMPTZ,
    PRIMARY KEY (team_id, user_id)
);

CREATE TABLE proj_data_sources (
    id              UUID PRIMARY KEY,
    org_id          UUID NOT NULL,
    provider        VARCHAR(50) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    status          VARCHAR(20) NOT NULL,
    last_sync_at    TIMESTAMPTZ,
    total_syncs     INTEGER DEFAULT 0,
    total_records   BIGINT DEFAULT 0
);
```

### Projection: DORA Dashboard

```sql
-- Projected from deployment_succeeded, deployment_failed, incident_resolved events
CREATE TABLE proj_dora_metrics (
    team_id                 UUID NOT NULL,
    period_start            DATE NOT NULL,
    period_type             VARCHAR(20) NOT NULL,  -- daily, weekly, monthly
    deployment_frequency    DECIMAL(10,4),
    lead_time_seconds       DECIMAL(14,2),
    change_failure_rate     DECIMAL(5,4),
    mttr_seconds            DECIMAL(14,2),
    df_level                VARCHAR(10),
    lt_level                VARCHAR(10),
    cfr_level               VARCHAR(10),
    mttr_level              VARCHAR(10),
    overall_level           VARCHAR(10),
    sample_size             INTEGER,
    projected_at            TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (team_id, period_start, period_type)
);

-- Projected from pr_opened, pr_merged, pr_review_submitted events
CREATE TABLE proj_pr_metrics (
    team_id                 UUID NOT NULL,
    period_start            DATE NOT NULL,
    period_type             VARCHAR(20) NOT NULL,
    prs_opened              INTEGER DEFAULT 0,
    prs_merged              INTEGER DEFAULT 0,
    avg_pr_size_lines       DECIMAL(10,2),
    median_cycle_time_sec   DECIMAL(14,2),
    median_review_wait_sec  DECIMAL(14,2),
    median_review_time_sec  DECIMAL(14,2),
    review_load_gini        DECIMAL(5,4),    -- Gini coefficient of review distribution (0=equal, 1=concentrated)
    ai_generated_pr_pct     DECIMAL(5,2),
    projected_at            TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (team_id, period_start, period_type)
);
```

### Projection: Wellbeing Dashboard

```sql
-- Projected from wellbeing_assessed, sentiment_analyzed events
CREATE TABLE proj_wellbeing_dashboard (
    team_id                  UUID NOT NULL,
    period_start             DATE NOT NULL,
    period_type              VARCHAR(20) NOT NULL,
    wellbeing_index          DECIMAL(5,2),
    wellbeing_trend          VARCHAR(20),
    pr_sentiment_avg         DECIMAL(5,4),
    review_responsiveness_hr DECIMAL(10,2),
    after_hours_ratio        DECIMAL(5,4),
    context_switch_freq      DECIMAL(8,2),
    rework_ratio             DECIMAL(5,4),
    confidence               DECIMAL(5,4),
    projected_at             TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (team_id, period_start, period_type)
);

-- Projected from survey_response_submitted events
CREATE TABLE proj_survey_scores (
    team_id                 UUID NOT NULL,
    campaign_id             UUID NOT NULL,
    dimension               VARCHAR(50) NOT NULL,
    avg_score               DECIMAL(5,2),
    response_count          INTEGER,
    response_rate           DECIMAL(5,2),
    projected_at            TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (team_id, campaign_id, dimension)
);
```

### Projection: AI Insights Feed

```sql
-- Projected from insight_generated, insight_acknowledged events
CREATE TABLE proj_insights (
    id              UUID PRIMARY KEY,
    org_id          UUID NOT NULL,
    team_id         UUID NOT NULL,
    period_start    DATE NOT NULL,
    insight_type    VARCHAR(50) NOT NULL,
    severity        VARCHAR(20),
    title           VARCHAR(500),
    narrative       TEXT,
    contributing_signals JSONB,
    recommended_actions TEXT[],
    is_acknowledged BOOLEAN DEFAULT false,
    acknowledged_by UUID,
    acknowledged_at TIMESTAMPTZ,
    generated_at    TIMESTAMPTZ NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_insights_team ON proj_insights(team_id, generated_at DESC);
CREATE INDEX idx_proj_insights_type ON proj_insights(insight_type, severity);
```

### Projection: Metric Correlations

```sql
-- Projected from correlation_detected events
CREATE TABLE proj_correlations (
    team_id             UUID NOT NULL,
    period_start        DATE NOT NULL,
    metric_a            VARCHAR(100) NOT NULL,
    metric_b            VARCHAR(100) NOT NULL,
    correlation_coeff   DECIMAL(6,4),
    p_value             DECIMAL(10,8),
    sample_size         INTEGER,
    insight_id          UUID,
    projected_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (team_id, period_start, metric_a, metric_b)
);
```

---

## Infrastructure: Projection Management

```sql
-- Tracks the last event processed by each projection
CREATE TABLE projection_checkpoints (
    projection_name VARCHAR(100) PRIMARY KEY,
    last_event_id   UUID NOT NULL,
    last_occurred_at TIMESTAMPTZ NOT NULL,
    events_processed BIGINT DEFAULT 0,
    last_projected_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    status          VARCHAR(20) DEFAULT 'active'  -- active, rebuilding, paused
);

-- Snapshot store for long-running aggregates (avoids full replay)
CREATE TABLE aggregate_snapshots (
    stream_id       UUID NOT NULL,
    stream_type     VARCHAR(50) NOT NULL,
    snapshot_at     TIMESTAMPTZ NOT NULL,
    version         BIGINT NOT NULL,        -- event sequence_num at snapshot time
    state           JSONB NOT NULL,          -- serialized aggregate state
    PRIMARY KEY (stream_id, version)
);

CREATE INDEX idx_snapshots_latest ON aggregate_snapshots(stream_id, version DESC);
```

---

## Example Queries

### Temporal query: "What was Team Alpha's DORA level 3 months ago?"

```sql
-- Replay deployment events up to a point in time
WITH deployment_events AS (
    SELECT payload->>'environment' AS env,
           payload->>'status' AS status,
           occurred_at
    FROM events
    WHERE team_id = 'team-alpha-uuid'
      AND event_type IN ('deployment_succeeded', 'deployment_failed')
      AND occurred_at BETWEEN '2026-01-01' AND '2026-02-01'
),
freq AS (
    SELECT COUNT(*) / 31.0 AS deployment_frequency
    FROM deployment_events
    WHERE env = 'production'
),
cfr AS (
    SELECT COUNT(*) FILTER (WHERE status = 'failed')::DECIMAL
         / NULLIF(COUNT(*), 0) AS change_failure_rate
    FROM deployment_events
    WHERE env = 'production'
)
SELECT f.deployment_frequency, c.change_failure_rate
FROM freq f, cfr c;
```

### Event replay: Rebuild DORA projection from scratch

```sql
-- Truncate and rebuild
TRUNCATE proj_dora_metrics;

INSERT INTO proj_dora_metrics (team_id, period_start, period_type, deployment_frequency, ...)
SELECT team_id,
       date_trunc('week', occurred_at)::DATE AS period_start,
       'weekly' AS period_type,
       COUNT(*) FILTER (WHERE event_type = 'deployment_succeeded') / 7.0,
       ...
FROM events
WHERE event_type IN ('deployment_succeeded', 'deployment_failed',
                     'incident_triggered', 'incident_resolved')
GROUP BY team_id, date_trunc('week', occurred_at);
```

### Causal investigation: "What events preceded this DORA degradation?"

```sql
-- Get all events for Team Alpha in the week before lead time spiked
SELECT event_type,
       occurred_at,
       payload->>'pr_number' AS pr,
       payload->>'additions' AS additions,
       payload->>'reviewer' AS reviewer,
       payload->>'duration_sec' AS duration
FROM events
WHERE team_id = 'team-alpha-uuid'
  AND occurred_at BETWEEN '2026-03-01' AND '2026-03-08'
ORDER BY occurred_at;
-- Feed this event sequence to the LLM for causal narration
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store (write side) | 2 | events (partitioned), event_type_registry |
| Projection: Org State | 4 | proj_organizations, proj_teams, proj_team_members, proj_data_sources |
| Projection: DORA Dashboard | 2 | proj_dora_metrics, proj_pr_metrics |
| Projection: Wellbeing | 2 | proj_wellbeing_dashboard, proj_survey_scores |
| Projection: AI Insights | 2 | proj_insights, proj_correlations |
| Infrastructure | 2 | projection_checkpoints, aggregate_snapshots |
| **Total** | **14** | Plus monthly partitions of events table |

---

## Key Design Decisions

1. **Single event store as sole source of truth.** All data enters the system as immutable events appended to the `events` table. Projection tables are derived and disposable — they can be rebuilt at any time by replaying the event stream. This guarantees a complete audit trail and enables temporal queries without additional infrastructure.

2. **JSONB payloads with schema registry.** Event payloads are stored as JSONB for flexibility, but each event type has a registered JSON Schema in `event_type_registry`. This balances the flexibility of schemaless events with the safety of validated payloads. Schema evolution is handled through the `event_version` field and upcasting logic.

3. **Monthly partitioning of the event store.** Events are partitioned by `occurred_at` using PostgreSQL native partitioning. This enables efficient time-range queries (the most common access pattern) and makes it easy to archive or compress old partitions. A partition management job creates future partitions automatically.

4. **Projection tables are prefixed `proj_`.** This naming convention makes it instantly clear which tables are derived (droppable/rebuildable) vs. authoritative (the event store). Any table starting with `proj_` can be truncated and rebuilt from events.

5. **Privacy-preserving by event design, not just projection design.** Wellbeing events (`wellbeing_assessed`) are emitted at team-level granularity — the event itself never contains per-developer data. Sentiment events store PR-level scores without author attribution. Even a full event replay cannot reconstruct individual developer surveillance data.

6. **AI causal narration feeds directly from event sequences.** The event store provides the ideal input for LLM-based causal analysis: a chronologically ordered sequence of typed events for a team over a time window. The LLM can identify patterns like "3 pr_review_submitted events from the same reviewer preceded by long gaps" directly from the event stream, rather than needing complex JOIN queries across multiple tables.

7. **Aggregate snapshots prevent full-replay performance issues.** For long-running aggregates (teams with years of history), `aggregate_snapshots` stores periodic state snapshots. Rebuilding a projection starts from the latest snapshot rather than replaying all events from day one.

8. **CloudEvents-compatible event envelope.** The event structure (event_id, stream_type, event_type, occurred_at, payload, metadata) maps cleanly to the CNCF CloudEvents v1.0 specification, enabling future event streaming via Kafka, NATS, or CloudEvents-compatible middleware without schema translation.
