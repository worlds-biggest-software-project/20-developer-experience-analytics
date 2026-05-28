# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: Developer Experience Analytics · Created: 2026-05-11

## Philosophy

This model uses a compact set of relational tables for core structural entities (organizations, teams, repositories, data sources) but stores all metrics, survey results, wellbeing signals, and AI insights in flexible JSONB columns within a small number of "wide" tables. The idea is that the structural skeleton rarely changes (teams have members, repos belong to teams), but the measurement layer evolves constantly — new metric types, new survey dimensions, new AI signal categories — and should not require schema migrations.

This approach is inspired by how platforms like Datadog and Mixpanel store arbitrary metric dimensions alongside fixed structural metadata. PostgreSQL's JSONB support (GIN indexes, containment operators, `jsonb_path_query`) makes it possible to query structured JSON nearly as efficiently as relational columns for the access patterns a DX analytics platform needs.

The hybrid approach is particularly well-suited to a DX analytics platform because the problem domain is inherently multi-framework: DORA has 4 metrics, SPACE has 5 dimensions, DevEx/DX Core 4 has 3 dimensions, and teams will want custom metrics. A relational model needs either a separate column for each metric (brittle) or a narrow EAV pattern (slow). JSONB lets each metric snapshot carry exactly the fields it needs.

**Best for:** Teams building an MVP rapidly, needing to support multiple metric frameworks without schema changes, deploying across organizations with different metric requirements, or operating in multi-jurisdiction contexts where data fields vary by region.

**Trade-offs:**
- (+) Very low table count (~16 tables) — simple to understand, deploy, and migrate
- (+) New metric types, survey dimensions, or AI signal categories require zero schema changes
- (+) Multi-framework support (DORA, SPACE, DevEx, custom) without table proliferation
- (+) JSONB GIN indexes provide fast containment and path queries
- (+) Rapid MVP development — can ship a working product with minimal migration overhead
- (-) JSONB fields lack compile-time type safety — validation must happen at application level
- (-) Complex JSONB queries can be less readable than SQL JOINs
- (-) No foreign key constraints inside JSONB — referential integrity relies on application logic
- (-) Reporting tools (Grafana, Metabase) handle JSONB less naturally than flat columns
- (-) Storage is slightly larger than normalized relational due to repeated key names in JSON

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| DORA Metrics (Forsgren et al.) | Stored as a `framework: "dora"` entry in `metric_snapshots.metrics` JSONB |
| SPACE Framework (ACM 2021) | Stored as a `framework: "space"` entry with five dimension scores |
| DevEx / DX Core 4 (ACM 2023) | Survey questions tagged with DevEx dimensions in `surveys.questions` JSONB |
| OpenTelemetry (OTLP) | Pipeline telemetry stored as spans in `pipeline_runs.spans` JSONB array |
| ISO 8601 | All timestamps as TIMESTAMPTZ |
| ISO 3166-1 | Organization jurisdiction stored as `settings.jurisdiction` |

---

## Domain: Organization & Access Control

```sql
CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan_tier       VARCHAR(50) NOT NULL DEFAULT 'free',
    settings        JSONB NOT NULL DEFAULT '{}',
    -- settings example:
    -- {
    --   "jurisdiction": "DE",
    --   "timezone": "Europe/Berlin",
    --   "privacy_level": "strict",
    --   "features_enabled": ["surveys", "wellbeing", "ai_insights"],
    --   "metric_frameworks": ["dora", "space", "devex"],
    --   "business_hours": {"start": "09:00", "end": "18:00"}
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    email           VARCHAR(320) NOT NULL,
    display_name    VARCHAR(255),
    role            VARCHAR(50) NOT NULL DEFAULT 'member',
    profile         JSONB DEFAULT '{}',
    -- profile example:
    -- {
    --   "avatar_url": "https://...",
    --   "timezone": "America/New_York",
    --   "privacy_consent": true,
    --   "notification_prefs": {"slack": true, "email": false},
    --   "linked_identities": [
    --     {"provider": "github", "username": "jdoe", "email": "j@example.com"},
    --     {"provider": "gitlab", "username": "jdoe"}
    --   ]
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(org_id, email)
);

CREATE TABLE teams (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL,
    parent_team_id  UUID REFERENCES teams(id),
    manager_id      UUID REFERENCES users(id),
    config          JSONB DEFAULT '{}',
    -- config example:
    -- {
    --   "agreements": {
    --     "max_pr_size_lines": 400,
    --     "review_sla_hours": 4,
    --     "max_meeting_hours_weekly": 10
    --   },
    --   "repositories": ["repo-uuid-1", "repo-uuid-2"],
    --   "metric_frameworks": ["dora", "space"],
    --   "survey_cadence": "biweekly"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(org_id, slug)
);

CREATE TABLE team_memberships (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    team_id         UUID NOT NULL REFERENCES teams(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    role            VARCHAR(50) DEFAULT 'member',
    joined_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    left_at         TIMESTAMPTZ,
    UNIQUE(team_id, user_id)
);

CREATE INDEX idx_teams_org ON teams(org_id);
CREATE INDEX idx_users_org ON users(org_id);
CREATE INDEX idx_memberships_user ON team_memberships(user_id);
CREATE INDEX idx_org_settings ON organizations USING GIN (settings);
```

## Domain: Data Sources & Repositories

```sql
CREATE TABLE data_sources (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    provider        VARCHAR(50) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    config          JSONB NOT NULL,
    -- config example:
    -- {
    --   "base_url": "https://api.github.com",
    --   "auth_method": "oauth",
    --   "sync_interval_minutes": 60,
    --   "scopes": ["repos", "pull_requests", "workflows"],
    --   "webhook_secret_ref": "vault://github/webhook-secret"
    -- }
    status          VARCHAR(20) NOT NULL DEFAULT 'active',
    sync_state      JSONB DEFAULT '{}',
    -- sync_state example:
    -- {
    --   "last_sync_at": "2026-05-10T14:30:00Z",
    --   "last_cursor": "cursor_abc123",
    --   "records_synced": 15420,
    --   "error": null
    -- }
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
    -- metadata example:
    -- {
    --   "default_branch": "main",
    --   "language": "TypeScript",
    --   "url": "https://github.com/org/repo",
    --   "team_ids": ["team-uuid-1"],
    --   "tags": ["backend", "core"]
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(data_source_id, external_id)
);

CREATE INDEX idx_data_sources_org ON data_sources(org_id);
CREATE INDEX idx_repos_org ON repositories(org_id);
CREATE INDEX idx_repos_metadata ON repositories USING GIN (metadata);
```

## Domain: Engineering Activity (Unified Activity Table)

```sql
-- Single table for all engineering activities: commits, PRs, reviews, deployments, incidents
-- The 'type' field determines which JSONB fields are populated
CREATE TABLE activities (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    repository_id   UUID REFERENCES repositories(id),
    data_source_id  UUID NOT NULL REFERENCES data_sources(id),
    external_id     VARCHAR(255) NOT NULL,
    type            VARCHAR(30) NOT NULL,  -- commit, pull_request, review, pipeline, deployment, incident
    status          VARCHAR(30),
    occurred_at     TIMESTAMPTZ NOT NULL,  -- primary timestamp for the activity
    resolved_at     TIMESTAMPTZ,           -- for incidents/PRs: when closed/merged/resolved

    -- Common fields extracted for indexing
    author_email    VARCHAR(320),
    team_id         UUID,                  -- denormalized for fast team queries

    -- Type-specific data in JSONB
    details         JSONB NOT NULL DEFAULT '{}',
    -- For type='commit':
    -- {
    --   "sha": "abc123",
    --   "message": "feat: add user auth",
    --   "additions": 150,
    --   "deletions": 30,
    --   "files_changed": 5,
    --   "ai_generated_pct": 35.5,
    --   "pr_ids": ["pr-uuid"]
    -- }
    --
    -- For type='pull_request':
    -- {
    --   "number": 42,
    --   "title": "Add user authentication",
    --   "state": "merged",
    --   "draft": false,
    --   "additions": 300,
    --   "deletions": 50,
    --   "files_changed": 8,
    --   "comments_count": 5,
    --   "review_comments": 12,
    --   "first_review_at": "2026-05-10T10:00:00Z",
    --   "approved_at": "2026-05-10T14:00:00Z",
    --   "merged_at": "2026-05-10T15:00:00Z",
    --   "time_to_first_review_sec": 7200,
    --   "cycle_time_sec": 86400,
    --   "ai_generated_pct": 40.0,
    --   "reviewers": ["alice@example.com", "bob@example.com"]
    -- }
    --
    -- For type='deployment':
    -- {
    --   "environment": "production",
    --   "sha": "abc123",
    --   "pipeline_name": "deploy-prod",
    --   "duration_sec": 180,
    --   "trigger": "merge",
    --   "rollback": false
    -- }
    --
    -- For type='pipeline':
    -- {
    --   "name": "ci-main",
    --   "trigger_type": "push",
    --   "duration_sec": 420,
    --   "tasks": [
    --     {"name": "build", "status": "success", "duration_sec": 120},
    --     {"name": "test", "status": "success", "duration_sec": 180},
    --     {"name": "lint", "status": "success", "duration_sec": 60}
    --   ],
    --   "environment": "ci"
    -- }
    --
    -- For type='incident':
    -- {
    --   "title": "API latency spike",
    --   "severity": "high",
    --   "deployment_id": "deploy-uuid",
    --   "acknowledged_at": "2026-05-10T16:05:00Z",
    --   "time_to_recover_sec": 1800
    -- }

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(data_source_id, external_id, type)
);

CREATE INDEX idx_activities_org_type ON activities(org_id, type, occurred_at);
CREATE INDEX idx_activities_team ON activities(team_id, type, occurred_at);
CREATE INDEX idx_activities_repo ON activities(repository_id, type, occurred_at);
CREATE INDEX idx_activities_author ON activities(author_email, occurred_at);
CREATE INDEX idx_activities_details ON activities USING GIN (details jsonb_path_ops);

-- Partial indexes for common queries
CREATE INDEX idx_activities_deployments ON activities(team_id, occurred_at)
    WHERE type = 'deployment';
CREATE INDEX idx_activities_prs_merged ON activities(team_id, occurred_at)
    WHERE type = 'pull_request' AND status = 'merged';
CREATE INDEX idx_activities_incidents ON activities(org_id, occurred_at)
    WHERE type = 'incident';
```

## Domain: Metrics (Framework-Agnostic)

```sql
-- Single metrics table supporting DORA, SPACE, DevEx, and custom frameworks
CREATE TABLE metric_snapshots (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    team_id         UUID NOT NULL,    -- denormalized: no FK for query performance
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    period_type     VARCHAR(20) NOT NULL,  -- daily, weekly, monthly, quarterly
    framework       VARCHAR(30) NOT NULL,  -- dora, space, devex, custom

    -- All metric values in JSONB — structure varies by framework
    metrics         JSONB NOT NULL,
    -- For framework='dora':
    -- {
    --   "deployment_frequency": 2.3,
    --   "deployment_frequency_unit": "per_day",
    --   "lead_time_seconds": 43200,
    --   "change_failure_rate": 0.05,
    --   "mttr_seconds": 3600,
    --   "levels": {
    --     "df": "elite", "lt": "high", "cfr": "elite", "mttr": "high",
    --     "overall": "high"
    --   },
    --   "sample_size": 47
    -- }
    --
    -- For framework='space':
    -- {
    --   "satisfaction": {"score": 4.2, "responses": 12},
    --   "performance": {"code_quality_score": 87, "defect_density": 0.3},
    --   "activity": {"commits": 145, "prs_merged": 23, "reviews_given": 67},
    --   "communication": {"review_turnaround_hr": 3.2, "pr_comments_per_pr": 4.1},
    --   "efficiency": {"flow_ratio": 0.72, "meeting_load_hr": 8.5, "ci_wait_min": 12}
    -- }
    --
    -- For framework='devex':
    -- {
    --   "feedback_loops": {"ci_time_min": 12, "deploy_time_min": 8, "review_wait_hr": 3},
    --   "cognitive_load": {"survey_score": 3.8, "context_switches_day": 5.2},
    --   "flow_state": {"focus_time_ratio": 0.65, "interruption_rate": 2.3}
    -- }
    --
    -- For framework='custom':
    -- {
    --   "framework_name": "team-alpha-kpis",
    --   "values": {"sprint_velocity": 34, "bug_escape_rate": 0.02, ...}
    -- }

    -- Computed deltas from previous period
    deltas          JSONB DEFAULT '{}',
    -- {
    --   "deployment_frequency": {"previous": 1.8, "change_pct": 27.8},
    --   "lead_time_seconds": {"previous": 86400, "change_pct": -50.0}
    -- }

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(team_id, period_start, period_type, framework)
);

CREATE INDEX idx_metrics_team_period ON metric_snapshots(team_id, period_start);
CREATE INDEX idx_metrics_framework ON metric_snapshots(framework, period_start);
CREATE INDEX idx_metrics_values ON metric_snapshots USING GIN (metrics jsonb_path_ops);
```

## Domain: Surveys

```sql
CREATE TABLE surveys (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    team_id         UUID NOT NULL,
    template_name   VARCHAR(255) NOT NULL,
    framework       VARCHAR(30) NOT NULL,  -- devex, space, dx_core4, custom
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'draft',
    delivery_channel VARCHAR(20) DEFAULT 'slack',

    -- Template definition in JSONB
    questions       JSONB NOT NULL,
    -- [
    --   {
    --     "id": "q1",
    --     "dimension": "cognitive_load",
    --     "text": "How often do you feel overwhelmed by the complexity of your tasks?",
    --     "type": "likert_5",
    --     "required": true
    --   },
    --   {
    --     "id": "q2",
    --     "dimension": "flow_state",
    --     "text": "How often do you get uninterrupted focus time during your work day?",
    --     "type": "likert_5",
    --     "required": true
    --   }
    -- ]

    -- Aggregated results (team-level only — privacy-preserving)
    results         JSONB DEFAULT '{}',
    -- {
    --   "response_rate": 0.83,
    --   "total_responses": 10,
    --   "total_delivered": 12,
    --   "dimension_scores": {
    --     "cognitive_load": {"avg": 3.2, "median": 3, "std_dev": 0.8, "n": 10},
    --     "flow_state": {"avg": 3.8, "median": 4, "std_dev": 0.6, "n": 10},
    --     "feedback_loops": {"avg": 2.9, "median": 3, "std_dev": 1.1, "n": 10}
    --   },
    --   "previous_scores": {
    --     "cognitive_load": 3.5,
    --     "flow_state": 3.6,
    --     "feedback_loops": 3.1
    --   },
    --   "free_text_themes": ["slow CI", "too many meetings", "good code review culture"]
    -- }

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Individual responses stored separately with minimal PII
CREATE TABLE survey_responses (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    survey_id       UUID NOT NULL REFERENCES surveys(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    submitted_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    answers         JSONB NOT NULL,
    -- [
    --   {"question_id": "q1", "value": 3},
    --   {"question_id": "q2", "value": 4},
    --   {"question_id": "q3", "text": "CI is too slow, waiting 20 min for builds"}
    -- ]
    is_anonymous    BOOLEAN DEFAULT true,
    UNIQUE(survey_id, user_id)
);

CREATE INDEX idx_surveys_team ON surveys(team_id, period_start);
CREATE INDEX idx_surveys_org ON surveys(org_id, status);
CREATE INDEX idx_survey_responses_survey ON survey_responses(survey_id);
```

## Domain: Wellbeing & Sentiment

```sql
CREATE TABLE wellbeing_snapshots (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    team_id         UUID NOT NULL,
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    period_type     VARCHAR(20) NOT NULL,

    -- All signals and derived scores in JSONB
    signals         JSONB NOT NULL,
    -- {
    --   "pr_sentiment": {
    --     "avg_score": 0.42,
    --     "sample_size": 35,
    --     "positive_pct": 0.65,
    --     "negative_pct": 0.08,
    --     "frustrated_pct": 0.05
    --   },
    --   "review_responsiveness": {
    --     "median_hours": 2.8,
    --     "p90_hours": 8.4,
    --     "load_gini": 0.35
    --   },
    --   "after_hours": {
    --     "commit_ratio": 0.12,
    --     "weekend_ratio": 0.04
    --   },
    --   "context_switching": {
    --     "avg_repo_switches_per_day": 3.2,
    --     "avg_branch_switches_per_day": 5.1
    --   },
    --   "rework": {
    --     "revert_ratio": 0.03,
    --     "fix_commit_ratio": 0.08
    --   },
    --   "composite": {
    --     "wellbeing_index": 74.5,
    --     "trend": "stable",
    --     "confidence": 0.82
    --   }
    -- }

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(team_id, period_start, period_type)
);

CREATE INDEX idx_wellbeing_team ON wellbeing_snapshots(team_id, period_start);
CREATE INDEX idx_wellbeing_signals ON wellbeing_snapshots USING GIN (signals jsonb_path_ops);
```

## Domain: AI Insights & Correlations

```sql
CREATE TABLE insights (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    team_id         UUID NOT NULL,
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    insight_type    VARCHAR(50) NOT NULL,
    severity        VARCHAR(20),

    -- Full insight content in JSONB
    content         JSONB NOT NULL,
    -- {
    --   "title": "Lead time increased 2.3 days — PR size spike from 3 large features",
    --   "narrative": "This sprint, average PR size grew from 240 to 420 lines...",
    --   "contributing_signals": [
    --     {"signal": "pr_size_avg_lines", "current": 420, "previous": 240, "change_pct": 75},
    --     {"signal": "reviewer_concentration_gini", "current": 0.78, "previous": 0.35},
    --     {"signal": "ci_flakiness_rate", "current": 0.12, "previous": 0.03}
    --   ],
    --   "recommended_actions": [
    --     "Enable gitStream rules to auto-split PRs >300 lines",
    --     "Add 2 more reviewers to the authentication service rotation"
    --   ],
    --   "correlations": [
    --     {"metric_a": "pr_size", "metric_b": "lead_time", "r": 0.87, "p": 0.001},
    --     {"metric_a": "reviewer_load", "metric_b": "review_wait_time", "r": 0.92, "p": 0.0003}
    --   ],
    --   "llm_model": "claude-opus-4-20250514",
    --   "llm_confidence": 0.89
    -- }

    is_acknowledged BOOLEAN DEFAULT false,
    acknowledged_by UUID REFERENCES users(id),
    acknowledged_at TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_insights_team ON insights(team_id, period_start DESC);
CREATE INDEX idx_insights_type_severity ON insights(insight_type, severity);
CREATE INDEX idx_insights_content ON insights USING GIN (content jsonb_path_ops);
```

## Domain: AI Code Analysis

```sql
CREATE TABLE ai_code_snapshots (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    team_id         UUID NOT NULL,
    repository_id   UUID REFERENCES repositories(id),
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,

    analysis        JSONB NOT NULL,
    -- {
    --   "total_lines_added": 5200,
    --   "ai_generated_lines": 1820,
    --   "ai_generated_pct": 35.0,
    --   "ai_tools_detected": {
    --     "copilot": {"lines": 1200, "prs": 8},
    --     "cursor": {"lines": 520, "prs": 3},
    --     "unknown": {"lines": 100, "prs": 1}
    --   },
    --   "stability_correlation": {
    --     "ai_change_failure_rate": 0.08,
    --     "human_change_failure_rate": 0.03,
    --     "ai_review_time_avg_sec": 5400,
    --     "human_review_time_avg_sec": 3200
    --   }
    -- }

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(team_id, repository_id, period_start)
);

CREATE INDEX idx_ai_code_team ON ai_code_snapshots(team_id, period_start);
```

## Domain: Notifications

```sql
CREATE TABLE notification_configs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    team_id         UUID,
    is_active       BOOLEAN DEFAULT true,
    config          JSONB NOT NULL,
    -- {
    --   "rules": [
    --     {
    --       "metric": "deployment_frequency",
    --       "condition": "below",
    --       "threshold": 1.0,
    --       "channels": [{"type": "slack", "target": "#eng-metrics"}]
    --     },
    --     {
    --       "type": "weekly_digest",
    --       "day": "monday",
    --       "time": "09:00",
    --       "channels": [{"type": "slack", "target": "#team-alpha"}]
    --     },
    --     {
    --       "type": "insight_alert",
    --       "min_severity": "warning",
    --       "channels": [{"type": "slack", "target": "#eng-leads"}]
    --     }
    --   ]
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Example Queries

### Query DORA metrics with JSONB path expressions

```sql
-- Get deployment frequency trend for a team over the last 12 weeks
SELECT period_start,
       metrics->>'deployment_frequency' AS deploy_freq,
       metrics->'levels'->>'overall' AS dora_level,
       deltas->'deployment_frequency'->>'change_pct' AS change_pct
FROM metric_snapshots
WHERE team_id = 'team-uuid'
  AND framework = 'dora'
  AND period_type = 'weekly'
  AND period_start >= CURRENT_DATE - INTERVAL '12 weeks'
ORDER BY period_start;
```

### Cross-framework correlation: survey scores vs. DORA metrics

```sql
-- Correlate DevEx survey cognitive load with DORA lead time
SELECT m.period_start,
       m.metrics->>'lead_time_seconds' AS lead_time,
       s.results->'dimension_scores'->'cognitive_load'->>'avg' AS cognitive_load
FROM metric_snapshots m
JOIN surveys s ON s.team_id = m.team_id
  AND s.period_start = m.period_start
WHERE m.team_id = 'team-uuid'
  AND m.framework = 'dora'
  AND m.period_type = 'monthly'
ORDER BY m.period_start;
```

### Find teams with declining wellbeing

```sql
SELECT team_id,
       signals->'composite'->>'wellbeing_index' AS index,
       signals->'composite'->>'trend' AS trend,
       signals->'after_hours'->>'commit_ratio' AS after_hours
FROM wellbeing_snapshots
WHERE period_type = 'weekly'
  AND period_start = CURRENT_DATE - 7
  AND signals->'composite'->>'trend' = 'declining'
ORDER BY (signals->'composite'->>'wellbeing_index')::DECIMAL;
```

### JSONB containment: find activities with high AI code percentage

```sql
SELECT id, occurred_at, details->>'ai_generated_pct' AS ai_pct
FROM activities
WHERE type = 'pull_request'
  AND team_id = 'team-uuid'
  AND (details->>'ai_generated_pct')::DECIMAL > 50.0
  AND occurred_at >= CURRENT_DATE - INTERVAL '30 days'
ORDER BY occurred_at DESC;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organization & Access Control | 4 | organizations, users, teams, team_memberships |
| Data Sources & Repositories | 2 | data_sources, repositories |
| Engineering Activity | 1 | activities (unified: commits, PRs, deployments, incidents) |
| Metrics | 1 | metric_snapshots (DORA, SPACE, DevEx, custom in JSONB) |
| Surveys | 2 | surveys, survey_responses |
| Wellbeing & Sentiment | 1 | wellbeing_snapshots |
| AI Insights | 1 | insights |
| AI Code Analysis | 1 | ai_code_snapshots |
| Notifications | 1 | notification_configs |
| **Total** | **14** | |

---

## Key Design Decisions

1. **Unified `activities` table replaces 5+ separate tables.** Instead of separate tables for commits, pull_requests, reviews, pipelines, deployments, and incidents, a single `activities` table uses the `type` column to discriminate and the `details` JSONB column to hold type-specific data. This reduces table count dramatically and simplifies ingestion pipelines — all activity types flow through the same write path.

2. **Framework-agnostic `metric_snapshots` with JSONB `metrics` column.** Rather than a separate table per framework (dora_snapshots, space_snapshots, devex_snapshots), one table stores all frameworks. The `framework` column selects the schema, and the `metrics` JSONB carries framework-specific values. Adding a new framework (e.g., Flow Framework) requires zero schema changes.

3. **Survey templates embedded in the survey record.** Rather than normalizing survey_templates and survey_questions into separate tables, the questions are stored as a JSONB array on the `surveys` table. This means each survey campaign is a self-contained document — no JOINs needed to render a survey, and historical surveys preserve their exact question set even if templates evolve.

4. **Aggregated results stored alongside survey definitions.** The `surveys.results` JSONB column stores team-aggregated dimension scores directly. This avoids the need for a separate aggregation table and ensures dashboard queries are single-table reads. Individual `survey_responses` exist for computation but are never queried by dashboards.

5. **Partial indexes on the activities table for common query patterns.** Since the `activities` table is heterogeneous, partial indexes (e.g., `WHERE type = 'deployment'`) ensure that deployment-frequency queries only scan deployment records, not the entire activities table. This gives performance comparable to separate tables.

6. **GIN indexes on all JSONB columns using `jsonb_path_ops`.** The `jsonb_path_ops` operator class is optimized for containment queries (`@>`) and `jsonb_path_query`, which are the primary access patterns for dashboards filtering by specific metric values or signal thresholds.

7. **No sentiment detail table — sentiment rolled into wellbeing snapshots.** PR-level sentiment analysis results are computed transiently and aggregated into the `wellbeing_snapshots.signals` JSONB. Individual PR comment sentiments are not persisted, reducing storage and eliminating any risk of sentiment-based individual surveillance.

8. **Notification rules as JSONB configuration.** Rather than a normalized rule table with condition columns, notification rules are stored as a JSONB array in `notification_configs`. This allows complex rule definitions (compound conditions, multiple channels, time-based triggers) without schema changes. The application layer validates rules against a JSON Schema.
