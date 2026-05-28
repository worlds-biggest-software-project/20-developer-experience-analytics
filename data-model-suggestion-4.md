# Data Model Suggestion 4: Time-Series / Analytics-First (TimescaleDB)

> Project: Developer Experience Analytics · Created: 2026-05-11

## Philosophy

This model is designed around the premise that a developer experience analytics platform is fundamentally a time-series problem. The core question is always "how did metric X change over time for team Y?" — and the primary access pattern is range queries over temporal data with rollups from fine-grained to coarse-grained aggregations.

This architecture uses PostgreSQL with the TimescaleDB extension, which provides automatic time-based partitioning (hypertables), continuous aggregates (materialized rollups that refresh incrementally), and compression for historical data. The core data lives in append-optimized hypertables that automatically partition by time, while structural/reference data lives in standard PostgreSQL tables.

Real-world analytics platforms like Datadog, Grafana Cloud, and Prometheus use similar patterns: high-frequency metric ingestion into time-partitioned storage with pre-computed aggregations for dashboard rendering. TimescaleDB brings this pattern to PostgreSQL without requiring a separate TSDB.

**Best for:** Teams prioritizing dashboard performance, handling high-volume metric ingestion from many data sources, needing automatic data retention policies, and wanting built-in downsampling from minute-level to weekly/monthly rollups.

**Trade-offs:**
- (+) Exceptional time-range query performance — hypertables with chunk exclusion beat standard partitioning
- (+) Continuous aggregates provide sub-second dashboard rendering without manual rollup jobs
- (+) Built-in compression reduces storage 10-20x for historical data
- (+) Built-in retention policies automatically drop data older than configured thresholds
- (+) Native PostgreSQL — all standard tools, ORMs, and SQL work without modification
- (+) High-frequency ingestion: can handle thousands of metric points per second
- (-) Requires TimescaleDB extension — not available on all managed PostgreSQL services
- (-) Hypertables have some limitations (e.g., no foreign keys referencing hypertables)
- (-) Continuous aggregates add operational complexity (refresh policies, invalidation)
- (-) Survey/qualitative data does not naturally fit a time-series model — stored in standard tables
- (-) Less natural for ad-hoc relational queries across entity types

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| DORA Metrics (Forsgren et al.) | DORA values ingested as metric points in `metric_points` hypertable |
| SPACE Framework (ACM 2021) | SPACE dimension scores stored as tagged metric points |
| DevEx / DX Core 4 (ACM 2023) | Survey scores fed into metric pipeline after aggregation |
| OpenTelemetry (OTLP) | Pipeline spans stored in `pipeline_spans` hypertable with trace context |
| Prometheus Data Model | Metric naming follows `<namespace>_<name>_<unit>` convention |
| ISO 8601 | All timestamps as TIMESTAMPTZ in UTC |

---

## Reference Tables (Standard PostgreSQL)

```sql
CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan_tier       VARCHAR(50) NOT NULL DEFAULT 'free',
    settings        JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE teams (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL,
    parent_team_id  UUID REFERENCES teams(id),
    manager_id      UUID,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(org_id, slug)
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    email           VARCHAR(320) NOT NULL,
    display_name    VARCHAR(255),
    role            VARCHAR(50) NOT NULL DEFAULT 'member',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(org_id, email)
);

CREATE TABLE team_memberships (
    team_id         UUID NOT NULL REFERENCES teams(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    role            VARCHAR(50) DEFAULT 'member',
    joined_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    left_at         TIMESTAMPTZ,
    PRIMARY KEY (team_id, user_id)
);

CREATE TABLE data_sources (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    provider        VARCHAR(50) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    config          JSONB NOT NULL,
    status          VARCHAR(20) DEFAULT 'active',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE repositories (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    data_source_id  UUID NOT NULL REFERENCES data_sources(id),
    external_id     VARCHAR(255) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    full_name       VARCHAR(500),
    metadata        JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(data_source_id, external_id)
);

-- Metric definitions registry
CREATE TABLE metric_definitions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(150) NOT NULL UNIQUE,  -- e.g. dora_deployment_frequency
    display_name    VARCHAR(255) NOT NULL,
    framework       VARCHAR(30) NOT NULL,          -- dora, space, devex, custom, wellbeing
    category        VARCHAR(50) NOT NULL,          -- velocity, stability, satisfaction, activity, etc.
    unit            VARCHAR(30) NOT NULL,           -- per_day, seconds, ratio, score, count
    description     TEXT,
    aggregation     VARCHAR(20) DEFAULT 'avg',     -- avg, sum, min, max, p50, p90, last
    higher_is_better BOOLEAN,
    thresholds      JSONB,
    -- {
    --   "elite": {"min": 7.0},
    --   "high": {"min": 1.0, "max": 7.0},
    --   "medium": {"min": 0.14, "max": 1.0},
    --   "low": {"max": 0.14}
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_metric_defs_framework ON metric_definitions(framework);
```

### Seed Metric Definitions

```sql
INSERT INTO metric_definitions (name, display_name, framework, category, unit, aggregation, higher_is_better) VALUES
-- DORA
('dora_deployment_frequency',  'Deployment Frequency',   'dora', 'velocity',   'per_day',  'avg',  true),
('dora_lead_time',             'Lead Time for Changes',  'dora', 'velocity',   'seconds',  'p50',  false),
('dora_change_failure_rate',   'Change Failure Rate',    'dora', 'stability',  'ratio',    'avg',  false),
('dora_mttr',                  'Mean Time to Recovery',  'dora', 'stability',  'seconds',  'p50',  false),
-- SPACE
('space_satisfaction',         'Satisfaction Score',     'space', 'satisfaction', 'score',  'avg',  true),
('space_performance_quality',  'Code Quality Score',     'space', 'performance',  'score',  'avg',  true),
('space_activity_commits',     'Commit Activity',        'space', 'activity',     'count',  'sum',  NULL),
('space_activity_prs_merged',  'PRs Merged',             'space', 'activity',     'count',  'sum',  NULL),
('space_communication_review_turnaround', 'Review Turnaround', 'space', 'communication', 'seconds', 'p50', false),
('space_efficiency_flow_ratio','Flow Ratio',             'space', 'efficiency',   'ratio',  'avg',  true),
-- DevEx
('devex_feedback_ci_time',     'CI Feedback Time',       'devex', 'feedback_loops',  'seconds', 'p50', false),
('devex_feedback_review_wait', 'Review Wait Time',       'devex', 'feedback_loops',  'seconds', 'p50', false),
('devex_cognitive_load',       'Cognitive Load Score',   'devex', 'cognitive_load',  'score',   'avg', false),
('devex_flow_state',           'Flow State Score',       'devex', 'flow_state',      'score',   'avg', true),
-- Wellbeing
('wellbeing_sentiment',        'PR Sentiment',           'wellbeing', 'sentiment',      'score', 'avg', true),
('wellbeing_responsiveness',   'Review Responsiveness',  'wellbeing', 'responsiveness', 'seconds', 'p50', false),
('wellbeing_after_hours',      'After-Hours Ratio',      'wellbeing', 'burnout_risk',   'ratio', 'avg', false),
('wellbeing_context_switching','Context Switches/Day',   'wellbeing', 'focus',          'count', 'avg', false),
('wellbeing_rework_ratio',     'Rework Ratio',           'wellbeing', 'quality',        'ratio', 'avg', false),
('wellbeing_composite_index',  'Wellbeing Index',        'wellbeing', 'composite',      'score', 'avg', true),
-- AI Code
('ai_code_generated_pct',     'AI-Generated Code %',    'custom', 'ai_adoption',    'ratio', 'avg', NULL),
('ai_code_failure_rate',       'AI Code Failure Rate',   'custom', 'ai_stability',   'ratio', 'avg', false);
```

---

## Hypertables (TimescaleDB Time-Series)

### Core Metric Points

```sql
-- Primary metric ingestion table — all metrics flow here
CREATE TABLE metric_points (
    time            TIMESTAMPTZ NOT NULL,
    org_id          UUID NOT NULL,
    team_id         UUID NOT NULL,
    metric_name     VARCHAR(150) NOT NULL,  -- references metric_definitions.name
    value           DOUBLE PRECISION NOT NULL,
    repository_id   UUID,                    -- NULL for team-level metrics
    tags            JSONB DEFAULT '{}',      -- additional dimensions
    -- tags example: {"environment": "production", "branch": "main"}
    source          VARCHAR(50)              -- github, gitlab, survey, ai_inference
);

-- Convert to hypertable with weekly partitioning
SELECT create_hypertable('metric_points', 'time',
    chunk_time_interval => INTERVAL '1 week');

-- Add space partitioning by org for multi-tenant isolation
SELECT add_dimension('metric_points', 'org_id', number_partitions => 4);

-- Indexes
CREATE INDEX idx_metric_points_team_metric ON metric_points(team_id, metric_name, time DESC);
CREATE INDEX idx_metric_points_org ON metric_points(org_id, time DESC);
CREATE INDEX idx_metric_points_tags ON metric_points USING GIN (tags jsonb_path_ops);
```

### Engineering Events

```sql
-- Individual engineering events (PRs, deployments, incidents)
CREATE TABLE engineering_events (
    time            TIMESTAMPTZ NOT NULL,  -- when the event occurred
    org_id          UUID NOT NULL,
    team_id         UUID,
    repository_id   UUID,
    event_type      VARCHAR(50) NOT NULL,  -- pr_opened, pr_merged, deployment, incident_triggered, etc.
    external_id     VARCHAR(255),
    status          VARCHAR(30),
    duration_sec    DOUBLE PRECISION,
    details         JSONB NOT NULL DEFAULT '{}'
    -- For event_type='pr_merged':
    -- {
    --   "number": 42, "title": "Add auth", "additions": 300, "deletions": 50,
    --   "cycle_time_sec": 86400, "review_wait_sec": 7200, "reviewers": 2,
    --   "ai_generated_pct": 35.0
    -- }
    --
    -- For event_type='deployment':
    -- {
    --   "environment": "production", "sha": "abc123", "trigger": "merge"
    -- }
    --
    -- For event_type='incident_resolved':
    -- {
    --   "severity": "high", "time_to_recover_sec": 1800
    -- }
);

SELECT create_hypertable('engineering_events', 'time',
    chunk_time_interval => INTERVAL '1 week');

CREATE INDEX idx_eng_events_team_type ON engineering_events(team_id, event_type, time DESC);
CREATE INDEX idx_eng_events_repo ON engineering_events(repository_id, event_type, time DESC);
CREATE INDEX idx_eng_events_details ON engineering_events USING GIN (details jsonb_path_ops);
```

### Pipeline Spans (OpenTelemetry-aligned)

```sql
-- CI/CD pipeline telemetry modeled as OTLP spans
CREATE TABLE pipeline_spans (
    time            TIMESTAMPTZ NOT NULL,  -- span start time
    org_id          UUID NOT NULL,
    repository_id   UUID,
    trace_id        VARCHAR(32) NOT NULL,  -- OTLP trace ID (pipeline run)
    span_id         VARCHAR(16) NOT NULL,  -- OTLP span ID (task)
    parent_span_id  VARCHAR(16),            -- parent task (NULL for root pipeline span)
    span_name       VARCHAR(255) NOT NULL,  -- pipeline or task name
    span_kind       VARCHAR(20),            -- pipeline, job, step
    status          VARCHAR(20) NOT NULL,   -- success, failure, cancelled
    duration_ms     DOUBLE PRECISION,
    attributes      JSONB DEFAULT '{}',
    -- {
    --   "ci.provider": "github_actions",
    --   "ci.pipeline.name": "ci-main",
    --   "ci.task.type": "test",
    --   "ci.trigger": "push",
    --   "ci.environment": "ci"
    -- }
    events          JSONB DEFAULT '[]'      -- span events (errors, annotations)
);

SELECT create_hypertable('pipeline_spans', 'time',
    chunk_time_interval => INTERVAL '1 week');

CREATE INDEX idx_spans_trace ON pipeline_spans(trace_id, time);
CREATE INDEX idx_spans_repo ON pipeline_spans(repository_id, time DESC);
CREATE INDEX idx_spans_attributes ON pipeline_spans USING GIN (attributes jsonb_path_ops);
```

### Sentiment Time Series

```sql
-- PR comment sentiment scores as a time series
CREATE TABLE sentiment_points (
    time            TIMESTAMPTZ NOT NULL,
    org_id          UUID NOT NULL,
    team_id         UUID NOT NULL,
    repository_id   UUID,
    pr_external_id  VARCHAR(255),
    comment_index   INTEGER,
    sentiment_score DOUBLE PRECISION NOT NULL,  -- -1.0 to 1.0
    sentiment_label VARCHAR(20),                -- positive, neutral, negative, frustrated
    confidence      DOUBLE PRECISION
    -- Note: no author_email — privacy by design
);

SELECT create_hypertable('sentiment_points', 'time',
    chunk_time_interval => INTERVAL '1 month');

CREATE INDEX idx_sentiment_team ON sentiment_points(team_id, time DESC);
```

---

## Continuous Aggregates (Materialized Rollups)

```sql
-- Hourly metric rollups (auto-refreshed)
CREATE MATERIALIZED VIEW metric_hourly
WITH (timescaledb.continuous) AS
SELECT time_bucket('1 hour', time) AS bucket,
       org_id,
       team_id,
       metric_name,
       AVG(value) AS avg_value,
       MIN(value) AS min_value,
       MAX(value) AS max_value,
       percentile_agg(value) AS pct_agg,  -- for p50/p90 calculation
       COUNT(*) AS sample_count
FROM metric_points
GROUP BY bucket, org_id, team_id, metric_name
WITH NO DATA;

SELECT add_continuous_aggregate_policy('metric_hourly',
    start_offset    => INTERVAL '3 hours',
    end_offset      => INTERVAL '1 hour',
    schedule_interval => INTERVAL '1 hour');

-- Daily metric rollups
CREATE MATERIALIZED VIEW metric_daily
WITH (timescaledb.continuous) AS
SELECT time_bucket('1 day', time) AS bucket,
       org_id,
       team_id,
       metric_name,
       AVG(value) AS avg_value,
       MIN(value) AS min_value,
       MAX(value) AS max_value,
       percentile_agg(value) AS pct_agg,
       COUNT(*) AS sample_count
FROM metric_points
GROUP BY bucket, org_id, team_id, metric_name
WITH NO DATA;

SELECT add_continuous_aggregate_policy('metric_daily',
    start_offset    => INTERVAL '3 days',
    end_offset      => INTERVAL '1 day',
    schedule_interval => INTERVAL '1 day');

-- Weekly DORA dashboard view
CREATE MATERIALIZED VIEW dora_weekly
WITH (timescaledb.continuous) AS
SELECT time_bucket('1 week', time) AS bucket,
       org_id,
       team_id,
       metric_name,
       AVG(value) AS avg_value,
       percentile_agg(value) AS pct_agg,
       COUNT(*) AS sample_count
FROM metric_points
WHERE metric_name LIKE 'dora_%'
GROUP BY bucket, org_id, team_id, metric_name
WITH NO DATA;

SELECT add_continuous_aggregate_policy('dora_weekly',
    start_offset    => INTERVAL '2 weeks',
    end_offset      => INTERVAL '1 week',
    schedule_interval => INTERVAL '1 day');

-- Weekly wellbeing composite
CREATE MATERIALIZED VIEW wellbeing_weekly
WITH (timescaledb.continuous) AS
SELECT time_bucket('1 week', time) AS bucket,
       org_id,
       team_id,
       metric_name,
       AVG(value) AS avg_value,
       COUNT(*) AS sample_count
FROM metric_points
WHERE metric_name LIKE 'wellbeing_%'
GROUP BY bucket, org_id, team_id, metric_name
WITH NO DATA;

SELECT add_continuous_aggregate_policy('wellbeing_weekly',
    start_offset    => INTERVAL '2 weeks',
    end_offset      => INTERVAL '1 week',
    schedule_interval => INTERVAL '1 day');

-- Daily sentiment rollup
CREATE MATERIALIZED VIEW sentiment_daily
WITH (timescaledb.continuous) AS
SELECT time_bucket('1 day', time) AS bucket,
       org_id,
       team_id,
       AVG(sentiment_score) AS avg_sentiment,
       COUNT(*) FILTER (WHERE sentiment_label = 'positive') AS positive_count,
       COUNT(*) FILTER (WHERE sentiment_label = 'negative') AS negative_count,
       COUNT(*) FILTER (WHERE sentiment_label = 'frustrated') AS frustrated_count,
       COUNT(*) AS total_count
FROM sentiment_points
GROUP BY bucket, org_id, team_id
WITH NO DATA;

SELECT add_continuous_aggregate_policy('sentiment_daily',
    start_offset    => INTERVAL '3 days',
    end_offset      => INTERVAL '1 day',
    schedule_interval => INTERVAL '1 day');
```

---

## Data Lifecycle Policies

```sql
-- Compress metric_points older than 2 weeks
ALTER TABLE metric_points SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'org_id, team_id, metric_name',
    timescaledb.compress_orderby = 'time DESC'
);
SELECT add_compression_policy('metric_points', INTERVAL '2 weeks');

-- Compress engineering events older than 1 month
ALTER TABLE engineering_events SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'org_id, team_id, event_type',
    timescaledb.compress_orderby = 'time DESC'
);
SELECT add_compression_policy('engineering_events', INTERVAL '1 month');

-- Compress pipeline spans older than 2 weeks
ALTER TABLE pipeline_spans SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'org_id, repository_id',
    timescaledb.compress_orderby = 'time DESC'
);
SELECT add_compression_policy('pipeline_spans', INTERVAL '2 weeks');

-- Compress sentiment points older than 1 month
ALTER TABLE sentiment_points SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'org_id, team_id',
    timescaledb.compress_orderby = 'time DESC'
);
SELECT add_compression_policy('sentiment_points', INTERVAL '1 month');

-- Retention: drop raw metric points older than 2 years (aggregates are retained)
SELECT add_retention_policy('metric_points', INTERVAL '2 years');
SELECT add_retention_policy('engineering_events', INTERVAL '2 years');
SELECT add_retention_policy('pipeline_spans', INTERVAL '6 months');
SELECT add_retention_policy('sentiment_points', INTERVAL '1 year');
```

---

## Survey Tables (Standard PostgreSQL — not time-series)

```sql
-- Surveys don't fit the time-series pattern — use standard tables
CREATE TABLE surveys (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    team_id         UUID NOT NULL,
    framework       VARCHAR(30) NOT NULL,
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    status          VARCHAR(20) DEFAULT 'draft',
    questions       JSONB NOT NULL,
    results         JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE survey_responses (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    survey_id       UUID NOT NULL REFERENCES surveys(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    answers         JSONB NOT NULL,
    submitted_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(survey_id, user_id)
);

-- After survey aggregation, scores are fed into metric_points as:
-- INSERT INTO metric_points (time, org_id, team_id, metric_name, value, source)
-- VALUES (now(), org, team, 'devex_cognitive_load', 3.2, 'survey');
-- VALUES (now(), org, team, 'space_satisfaction', 4.1, 'survey');
```

## AI Insights (Standard PostgreSQL)

```sql
CREATE TABLE insights (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    team_id         UUID NOT NULL,
    generated_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    insight_type    VARCHAR(50) NOT NULL,
    severity        VARCHAR(20),
    title           VARCHAR(500),
    narrative       TEXT,
    contributing_signals JSONB,
    recommended_actions TEXT[],
    is_acknowledged BOOLEAN DEFAULT false,
    acknowledged_by UUID,
    acknowledged_at TIMESTAMPTZ
);

CREATE INDEX idx_insights_team ON insights(team_id, generated_at DESC);
```

## Notification Configuration

```sql
CREATE TABLE notification_configs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    team_id         UUID,
    config          JSONB NOT NULL,
    is_active       BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Example Queries

### Dashboard: DORA trend for last 12 weeks (reads from continuous aggregate)

```sql
SELECT bucket AS week,
       metric_name,
       avg_value,
       approx_percentile(0.5, pct_agg) AS p50,
       approx_percentile(0.9, pct_agg) AS p90,
       sample_count
FROM dora_weekly
WHERE team_id = 'team-uuid'
  AND bucket >= now() - INTERVAL '12 weeks'
ORDER BY bucket, metric_name;
```

### Compare two teams' deployment frequency over time

```sql
SELECT bucket AS week,
       team_id,
       avg_value AS deploy_freq
FROM dora_weekly
WHERE metric_name = 'dora_deployment_frequency'
  AND team_id IN ('team-a-uuid', 'team-b-uuid')
  AND bucket >= now() - INTERVAL '6 months'
ORDER BY bucket, team_id;
```

### Wellbeing trend with anomaly detection

```sql
WITH weekly AS (
    SELECT bucket, avg_value,
           LAG(avg_value) OVER (ORDER BY bucket) AS prev_value
    FROM wellbeing_weekly
    WHERE team_id = 'team-uuid'
      AND metric_name = 'wellbeing_composite_index'
      AND bucket >= now() - INTERVAL '6 months'
)
SELECT bucket,
       avg_value,
       prev_value,
       CASE WHEN prev_value > 0 
            THEN ((avg_value - prev_value) / prev_value * 100)
            ELSE NULL END AS change_pct,
       CASE WHEN avg_value < prev_value * 0.85 THEN 'anomaly' ELSE 'normal' END AS status
FROM weekly
ORDER BY bucket;
```

### Pipeline performance breakdown

```sql
SELECT span_name,
       AVG(duration_ms) AS avg_duration_ms,
       percentile_disc(0.5) WITHIN GROUP (ORDER BY duration_ms) AS p50_ms,
       percentile_disc(0.9) WITHIN GROUP (ORDER BY duration_ms) AS p90_ms,
       COUNT(*) AS runs,
       COUNT(*) FILTER (WHERE status = 'failure') AS failures
FROM pipeline_spans
WHERE repository_id = 'repo-uuid'
  AND parent_span_id IS NULL  -- root spans only (pipeline level)
  AND time >= now() - INTERVAL '30 days'
GROUP BY span_name
ORDER BY avg_duration_ms DESC;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Reference (standard PostgreSQL) | 7 | organizations, teams, users, team_memberships, data_sources, repositories, metric_definitions |
| Time-Series Hypertables | 4 | metric_points, engineering_events, pipeline_spans, sentiment_points |
| Continuous Aggregates | 5 | metric_hourly, metric_daily, dora_weekly, wellbeing_weekly, sentiment_daily |
| Survey (standard PostgreSQL) | 2 | surveys, survey_responses |
| AI & Notifications | 2 | insights, notification_configs |
| **Total** | **20** | 7 standard + 4 hypertables + 5 continuous aggregates + 4 standard |

---

## Key Design Decisions

1. **All quantitative metrics flow through a single `metric_points` hypertable.** Whether the value is a DORA deployment frequency, a SPACE satisfaction score, a wellbeing sentiment average, or an AI-code percentage, it enters the system as a row in `metric_points` with a `metric_name` tag. This unified ingestion path means every metric gets automatic partitioning, compression, retention, and continuous aggregation for free.

2. **Continuous aggregates replace manual rollup jobs.** Instead of a cron job that computes weekly DORA metrics into a separate table, TimescaleDB's continuous aggregates incrementally materialize the rollups. The `dora_weekly` view updates automatically as new data arrives, and dashboard queries read from the materialized view — not from raw data.

3. **Survey scores are bridged into the metric pipeline.** After a survey campaign closes and team-level scores are aggregated, the dimension scores are inserted as `metric_points` (e.g., `devex_cognitive_load = 3.2`). This means survey-derived metrics appear in the same dashboard views and continuous aggregates as quantitative metrics, enabling cross-framework correlation without special-case query logic.

4. **Pipeline spans follow OpenTelemetry's trace/span model.** The `pipeline_spans` hypertable stores CI/CD telemetry using OTLP-compatible fields (trace_id, span_id, parent_span_id, attributes). This means pipeline data from GitHub Actions (via the OpenTelemetry GitHub Action), Jenkins (via the OTel plugin), or any OTLP-compatible CI system can be ingested directly without transformation.

5. **Compression segmented by org_id and team_id.** TimescaleDB compression is configured to segment by the columns that appear in most WHERE clauses. This means that when querying a single team's metrics, only that team's compressed blocks are decompressed — other tenants' data is never touched.

6. **Separate retention policies per data type.** Raw metric points are retained for 2 years, pipeline spans for 6 months, and sentiment points for 1 year. Continuous aggregates (which are much smaller) are retained indefinitely. This tiered approach balances storage cost with analytical utility.

7. **`metric_definitions` registry provides schema for schemaless metric names.** While metric_points uses string-typed `metric_name` for flexibility, the `metric_definitions` table provides display names, units, aggregation methods, and threshold definitions. This gives dashboards the metadata they need to render metrics correctly without hardcoding framework knowledge.

8. **Standard PostgreSQL tables for non-time-series data.** Surveys, insights, notification configs, and reference data (orgs, teams, users) use standard PostgreSQL tables with normal foreign keys. Not everything is a time series — forcing survey responses into a hypertable would add complexity without benefit. The boundary is clear: if the primary access pattern is "over time," it's a hypertable; if it's "by ID," it's a standard table.
