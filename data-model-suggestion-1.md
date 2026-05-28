# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Developer Experience Analytics · Created: 2026-05-11

## Philosophy

This model follows a traditional normalized relational approach, closely mirroring Apache DevLake's three-layer architecture (raw, tool, domain) but extending it with first-class survey, wellbeing, and AI-insight entities. Every concept — teams, repositories, deployments, pull requests, surveys, sentiment scores, DORA metrics — gets its own table with strict foreign key relationships.

The design is inspired by how Apache DevLake structures its domain layer (separate tables for `pull_requests`, `commits`, `cicd_pipelines`, `cicd_tasks`, `cicd_deployments`) but adds the qualitative and AI layers that DevLake lacks. The normalized structure makes cross-entity queries straightforward: "Show me all teams where survey satisfaction dropped AND deployment frequency declined in the same sprint."

**Best for:** Organizations that value data integrity above all, need complex ad-hoc SQL queries across metrics and surveys, and have experienced database teams comfortable with JOIN-heavy query patterns.

**Trade-offs:**
- (+) Full referential integrity — impossible to have orphaned metrics or dangling survey responses
- (+) Standard SQL tooling works out of the box — Grafana, Metabase, dbt all connect naturally
- (+) Clear audit trail through explicit junction tables and timestamps
- (+) Familiar to most backend engineers
- (-) High table count (~45 tables) increases migration complexity
- (-) JOIN-heavy queries for dashboards can be slow at scale without careful indexing
- (-) Schema changes for new metric types require migrations (vs. JSONB extensibility)
- (-) Time-range queries across many tables need careful query planning

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| DORA Metrics (Forsgren et al.) | Dedicated `dora_snapshots` table storing the four metrics per team per period |
| SPACE Framework (ACM 2021) | Five SPACE dimensions modeled as `metric_type` enum values in `metric_snapshots` |
| DevEx / DX Core 4 (ACM 2023) | Survey questions aligned with three DX dimensions stored in `survey_templates` |
| OpenTelemetry (OTLP) | CI/CD pipeline spans ingested into `cicd_pipelines` and `cicd_tasks` tables |
| ISO 8601 | All timestamps stored as `TIMESTAMPTZ` in UTC |
| ISO 3166-1 | Team jurisdictions for GDPR compliance stored as country codes |

---

## Domain: Organization & Access Control

```sql
CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan_tier       VARCHAR(50) NOT NULL DEFAULT 'free',  -- free, team, enterprise
    jurisdiction    CHAR(2),          -- ISO 3166-1 alpha-2 for GDPR context
    settings        JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    email           VARCHAR(320) NOT NULL,
    display_name    VARCHAR(255),
    role            VARCHAR(50) NOT NULL DEFAULT 'member',  -- admin, manager, member, viewer
    avatar_url      TEXT,
    timezone        VARCHAR(50) DEFAULT 'UTC',
    privacy_consent BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(org_id, email)
);

CREATE TABLE teams (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL,
    parent_team_id  UUID REFERENCES teams(id),  -- hierarchical teams
    manager_id      UUID REFERENCES users(id),
    description     TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(org_id, slug)
);

CREATE TABLE team_memberships (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    team_id         UUID NOT NULL REFERENCES teams(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    role            VARCHAR(50) NOT NULL DEFAULT 'member',  -- lead, member
    joined_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    left_at         TIMESTAMPTZ,
    UNIQUE(team_id, user_id)
);

CREATE INDEX idx_team_memberships_user ON team_memberships(user_id);
CREATE INDEX idx_team_memberships_team ON team_memberships(team_id);
CREATE INDEX idx_teams_org ON teams(org_id);
CREATE INDEX idx_users_org ON users(org_id);
```

## Domain: Data Source Integration

```sql
CREATE TABLE data_sources (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    provider        VARCHAR(50) NOT NULL,  -- github, gitlab, jira, pagerduty, slack, jenkins, circleci
    name            VARCHAR(255) NOT NULL,
    connection_config JSONB NOT NULL,      -- encrypted connection details
    status          VARCHAR(20) NOT NULL DEFAULT 'active',  -- active, paused, error
    last_sync_at    TIMESTAMPTZ,
    sync_interval   INTERVAL DEFAULT '1 hour',
    error_message   TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE repositories (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    data_source_id  UUID NOT NULL REFERENCES data_sources(id),
    external_id     VARCHAR(255) NOT NULL,  -- provider-specific ID
    name            VARCHAR(255) NOT NULL,
    full_name       VARCHAR(500),           -- e.g. "org/repo"
    default_branch  VARCHAR(255) DEFAULT 'main',
    language        VARCHAR(100),
    url             TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(data_source_id, external_id)
);

CREATE TABLE team_repositories (
    team_id         UUID NOT NULL REFERENCES teams(id),
    repository_id   UUID NOT NULL REFERENCES repositories(id),
    PRIMARY KEY (team_id, repository_id)
);

CREATE INDEX idx_repositories_org ON repositories(org_id);
CREATE INDEX idx_data_sources_org ON data_sources(org_id);
```

## Domain: Source Code & Code Review (DevLake-aligned)

```sql
CREATE TABLE commits (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    repository_id   UUID NOT NULL REFERENCES repositories(id),
    sha             VARCHAR(40) NOT NULL,
    author_email    VARCHAR(320),
    author_name     VARCHAR(255),
    authored_at     TIMESTAMPTZ NOT NULL,
    committer_email VARCHAR(320),
    committed_at    TIMESTAMPTZ NOT NULL,
    message         TEXT,
    additions       INTEGER DEFAULT 0,
    deletions       INTEGER DEFAULT 0,
    files_changed   INTEGER DEFAULT 0,
    ai_generated_pct DECIMAL(5,2),  -- estimated % of AI-generated code (0.00-100.00)
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(repository_id, sha)
);

CREATE TABLE pull_requests (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    repository_id   UUID NOT NULL REFERENCES repositories(id),
    external_id     VARCHAR(255) NOT NULL,
    number          INTEGER NOT NULL,
    title           TEXT,
    author_email    VARCHAR(320),
    author_name     VARCHAR(255),
    state           VARCHAR(20) NOT NULL,  -- open, closed, merged
    draft           BOOLEAN DEFAULT false,
    additions       INTEGER DEFAULT 0,
    deletions       INTEGER DEFAULT 0,
    files_changed   INTEGER DEFAULT 0,
    comments_count  INTEGER DEFAULT 0,
    review_comments INTEGER DEFAULT 0,
    created_at_source TIMESTAMPTZ NOT NULL,
    first_review_at TIMESTAMPTZ,
    approved_at     TIMESTAMPTZ,
    merged_at       TIMESTAMPTZ,
    closed_at       TIMESTAMPTZ,
    time_to_first_review INTERVAL,    -- computed: first_review_at - created_at_source
    time_in_review  INTERVAL,          -- computed: approved_at - first_review_at
    time_to_merge   INTERVAL,          -- computed: merged_at - created_at_source
    ai_generated_pct DECIMAL(5,2),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(repository_id, external_id)
);

CREATE TABLE pr_reviews (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    pull_request_id UUID NOT NULL REFERENCES pull_requests(id),
    reviewer_email  VARCHAR(320),
    reviewer_name   VARCHAR(255),
    state           VARCHAR(20) NOT NULL,  -- approved, changes_requested, commented
    submitted_at    TIMESTAMPTZ NOT NULL,
    body            TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE pr_commits (
    pull_request_id UUID NOT NULL REFERENCES pull_requests(id),
    commit_id       UUID NOT NULL REFERENCES commits(id),
    PRIMARY KEY (pull_request_id, commit_id)
);

CREATE INDEX idx_commits_repo_date ON commits(repository_id, authored_at);
CREATE INDEX idx_pull_requests_repo ON pull_requests(repository_id);
CREATE INDEX idx_pull_requests_merged ON pull_requests(merged_at) WHERE merged_at IS NOT NULL;
CREATE INDEX idx_pull_requests_state ON pull_requests(state);
CREATE INDEX idx_pr_reviews_pr ON pr_reviews(pull_request_id);
```

## Domain: CI/CD & Deployments (DevLake-aligned)

```sql
CREATE TABLE cicd_pipelines (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    repository_id   UUID NOT NULL REFERENCES repositories(id),
    data_source_id  UUID NOT NULL REFERENCES data_sources(id),
    external_id     VARCHAR(255) NOT NULL,
    name            VARCHAR(255),
    type            VARCHAR(50),          -- build, test, deploy, release
    status          VARCHAR(20) NOT NULL, -- success, failure, cancelled, running
    duration_sec    DECIMAL(12,2),
    started_at      TIMESTAMPTZ,
    finished_at     TIMESTAMPTZ,
    environment     VARCHAR(100),         -- production, staging, development
    trigger_type    VARCHAR(50),          -- push, pull_request, schedule, manual
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(data_source_id, external_id)
);

CREATE TABLE cicd_tasks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    pipeline_id     UUID NOT NULL REFERENCES cicd_pipelines(id),
    external_id     VARCHAR(255),
    name            VARCHAR(255),
    status          VARCHAR(20) NOT NULL,
    duration_sec    DECIMAL(12,2),
    started_at      TIMESTAMPTZ,
    finished_at     TIMESTAMPTZ,
    type            VARCHAR(50),          -- build, test, lint, deploy, security_scan
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE deployments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    repository_id   UUID NOT NULL REFERENCES repositories(id),
    pipeline_id     UUID REFERENCES cicd_pipelines(id),
    environment     VARCHAR(100) NOT NULL,  -- production, staging
    sha             VARCHAR(40),
    status          VARCHAR(20) NOT NULL,   -- success, failure, rollback
    deployed_at     TIMESTAMPTZ NOT NULL,
    finished_at     TIMESTAMPTZ,
    rolled_back_at  TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE incidents (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    data_source_id  UUID NOT NULL REFERENCES data_sources(id),
    external_id     VARCHAR(255) NOT NULL,
    title           TEXT,
    severity        VARCHAR(20),           -- critical, high, medium, low
    status          VARCHAR(20) NOT NULL,  -- triggered, acknowledged, resolved
    deployment_id   UUID REFERENCES deployments(id),  -- linked deployment that caused it
    created_at_source TIMESTAMPTZ NOT NULL,
    acknowledged_at TIMESTAMPTZ,
    resolved_at     TIMESTAMPTZ,
    time_to_recover INTERVAL,              -- computed: resolved_at - created_at_source
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(data_source_id, external_id)
);

CREATE INDEX idx_pipelines_repo ON cicd_pipelines(repository_id);
CREATE INDEX idx_pipelines_finished ON cicd_pipelines(finished_at);
CREATE INDEX idx_deployments_repo_env ON deployments(repository_id, environment);
CREATE INDEX idx_deployments_date ON deployments(deployed_at);
CREATE INDEX idx_incidents_org ON incidents(org_id);
CREATE INDEX idx_incidents_resolved ON incidents(resolved_at);
```

## Domain: Issue Tracking

```sql
CREATE TABLE issues (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    data_source_id  UUID NOT NULL REFERENCES data_sources(id),
    external_id     VARCHAR(255) NOT NULL,
    key             VARCHAR(100),          -- e.g. PROJ-123
    title           TEXT,
    type            VARCHAR(50),           -- story, bug, task, epic
    status          VARCHAR(50),           -- todo, in_progress, done
    priority        VARCHAR(20),
    assignee_email  VARCHAR(320),
    created_at_source TIMESTAMPTZ NOT NULL,
    started_at      TIMESTAMPTZ,           -- moved to in_progress
    completed_at    TIMESTAMPTZ,
    lead_time       INTERVAL,              -- completed_at - created_at_source
    cycle_time      INTERVAL,              -- completed_at - started_at
    story_points    DECIMAL(5,1),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(data_source_id, external_id)
);

CREATE TABLE issue_commits (
    issue_id        UUID NOT NULL REFERENCES issues(id),
    commit_id       UUID NOT NULL REFERENCES commits(id),
    PRIMARY KEY (issue_id, commit_id)
);

CREATE INDEX idx_issues_org ON issues(org_id);
CREATE INDEX idx_issues_completed ON issues(completed_at);
```

## Domain: DORA Metrics & SPACE Framework

```sql
CREATE TABLE dora_snapshots (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id                  UUID NOT NULL REFERENCES organizations(id),
    team_id                 UUID NOT NULL REFERENCES teams(id),
    period_start            DATE NOT NULL,
    period_end              DATE NOT NULL,
    period_type             VARCHAR(20) NOT NULL,  -- daily, weekly, monthly, quarterly

    -- DORA Four Metrics
    deployment_frequency    DECIMAL(10,4),    -- deployments per day
    lead_time_seconds       DECIMAL(14,2),    -- median seconds from commit to production
    change_failure_rate     DECIMAL(5,4),     -- ratio (0.0000 - 1.0000)
    mttr_seconds            DECIMAL(14,2),    -- median seconds to recover

    -- DORA Performance Level (per 2024 report thresholds)
    df_level                VARCHAR(10),      -- elite, high, medium, low
    lt_level                VARCHAR(10),
    cfr_level               VARCHAR(10),
    mttr_level              VARCHAR(10),
    overall_level           VARCHAR(10),

    sample_size             INTEGER,          -- number of deployments in period
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(team_id, period_start, period_type)
);

CREATE TABLE metric_snapshots (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    team_id         UUID NOT NULL REFERENCES teams(id),
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    period_type     VARCHAR(20) NOT NULL,

    -- Metric identification
    metric_category VARCHAR(50) NOT NULL,   -- dora, space, devex, custom
    metric_name     VARCHAR(100) NOT NULL,  -- e.g. pr_cycle_time, review_wait_time, ci_flakiness
    metric_unit     VARCHAR(50),            -- seconds, count, ratio, score

    -- Values
    value           DECIMAL(14,4) NOT NULL,
    previous_value  DECIMAL(14,4),
    change_pct      DECIMAL(8,4),           -- percent change from previous period
    p50_value       DECIMAL(14,4),          -- median
    p90_value       DECIMAL(14,4),          -- 90th percentile
    sample_size     INTEGER,

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(team_id, period_start, period_type, metric_name)
);

CREATE INDEX idx_dora_team_period ON dora_snapshots(team_id, period_start);
CREATE INDEX idx_dora_org ON dora_snapshots(org_id, period_start);
CREATE INDEX idx_metric_snapshots_team ON metric_snapshots(team_id, period_start);
CREATE INDEX idx_metric_snapshots_category ON metric_snapshots(metric_category, metric_name);
```

## Domain: Developer Surveys (DX Core 4 aligned)

```sql
CREATE TABLE survey_templates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    name            VARCHAR(255) NOT NULL,
    framework       VARCHAR(50) NOT NULL,  -- devex, space, dx_core4, custom
    is_active       BOOLEAN DEFAULT true,
    cadence         VARCHAR(20) NOT NULL,  -- weekly, biweekly, monthly, quarterly
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE survey_questions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    template_id     UUID NOT NULL REFERENCES survey_templates(id),
    dimension       VARCHAR(50) NOT NULL,  -- feedback_loops, cognitive_load, flow_state (DevEx)
                                            -- satisfaction, performance, activity, communication, efficiency (SPACE)
    question_text   TEXT NOT NULL,
    question_type   VARCHAR(20) NOT NULL,  -- likert_5, likert_7, nps, free_text, multiple_choice
    display_order   INTEGER NOT NULL,
    is_required     BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE survey_campaigns (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    template_id     UUID NOT NULL REFERENCES survey_templates(id),
    team_id         UUID NOT NULL REFERENCES teams(id),
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'draft',  -- draft, active, closed
    response_rate   DECIMAL(5,2),
    delivered_via   VARCHAR(20) DEFAULT 'slack',  -- slack, email, in_app
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE survey_responses (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    campaign_id     UUID NOT NULL REFERENCES survey_campaigns(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    submitted_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    is_anonymous    BOOLEAN DEFAULT true,
    UNIQUE(campaign_id, user_id)
);

CREATE TABLE survey_answers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    response_id     UUID NOT NULL REFERENCES survey_responses(id),
    question_id     UUID NOT NULL REFERENCES survey_questions(id),
    numeric_value   INTEGER,                -- for Likert/NPS
    text_value      TEXT,                    -- for free text
    choice_value    VARCHAR(255),            -- for multiple choice
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(response_id, question_id)
);

-- Aggregated survey scores at team level (privacy-preserving)
CREATE TABLE survey_dimension_scores (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    campaign_id     UUID NOT NULL REFERENCES survey_campaigns(id),
    team_id         UUID NOT NULL REFERENCES teams(id),
    dimension       VARCHAR(50) NOT NULL,
    avg_score       DECIMAL(5,2),
    response_count  INTEGER,
    previous_score  DECIMAL(5,2),
    change_pct      DECIMAL(8,4),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(campaign_id, dimension)
);

CREATE INDEX idx_survey_responses_campaign ON survey_responses(campaign_id);
CREATE INDEX idx_survey_answers_response ON survey_answers(response_id);
CREATE INDEX idx_survey_dimension_team ON survey_dimension_scores(team_id);
```

## Domain: Ambient Wellbeing Inference

```sql
CREATE TABLE wellbeing_signals (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    team_id         UUID NOT NULL REFERENCES teams(id),
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    period_type     VARCHAR(20) NOT NULL,  -- daily, weekly

    -- Ambient signals (team-aggregated, never per-individual)
    pr_sentiment_score       DECIMAL(5,4),  -- -1.0 to 1.0 (VADER compound)
    pr_sentiment_sample_size INTEGER,
    review_responsiveness    DECIMAL(10,2), -- median hours to first review
    after_hours_commit_ratio DECIMAL(5,4),  -- ratio of commits outside business hours
    context_switch_frequency DECIMAL(8,2),  -- avg repo switches per developer per day
    rework_ratio             DECIMAL(5,4),  -- ratio of commits that revert/fix recent changes

    -- Derived wellbeing index
    wellbeing_index          DECIMAL(5,2),  -- 0-100 composite score
    wellbeing_trend          VARCHAR(20),   -- improving, stable, declining
    confidence               DECIMAL(5,4),  -- model confidence (0-1)

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(team_id, period_start, period_type)
);

CREATE TABLE pr_comment_sentiments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    pull_request_id UUID NOT NULL REFERENCES pull_requests(id),
    comment_index   INTEGER NOT NULL,       -- position in thread
    sentiment_score DECIMAL(5,4),           -- -1.0 to 1.0
    sentiment_label VARCHAR(20),            -- positive, neutral, negative, frustrated
    tone_markers    TEXT[],                 -- array of detected tones
    analyzed_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    -- Note: no author attribution stored — privacy by design
    UNIQUE(pull_request_id, comment_index)
);

CREATE INDEX idx_wellbeing_team_period ON wellbeing_signals(team_id, period_start);
CREATE INDEX idx_pr_sentiments_pr ON pr_comment_sentiments(pull_request_id);
```

## Domain: AI Code Contribution Tracking

```sql
CREATE TABLE ai_code_analysis (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    team_id         UUID NOT NULL REFERENCES teams(id),
    repository_id   UUID NOT NULL REFERENCES repositories(id),
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,

    total_lines_added       INTEGER,
    ai_generated_lines      INTEGER,
    ai_generated_pct        DECIMAL(5,2),  -- 0.00 to 100.00
    ai_tool_detected        VARCHAR(50),   -- copilot, cursor, codewhisperer, unknown
    ai_pr_count             INTEGER,       -- PRs with >50% AI code
    human_pr_count          INTEGER,

    -- Correlation with DORA stability
    ai_change_failure_rate  DECIMAL(5,4),
    human_change_failure_rate DECIMAL(5,4),
    ai_review_time_avg_sec  DECIMAL(10,2),
    human_review_time_avg_sec DECIMAL(10,2),

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(team_id, repository_id, period_start)
);

CREATE INDEX idx_ai_code_team ON ai_code_analysis(team_id, period_start);
```

## Domain: AI Insights & Causal Narration

```sql
CREATE TABLE ai_insights (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    team_id         UUID NOT NULL REFERENCES teams(id),
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    insight_type    VARCHAR(50) NOT NULL,  -- weekly_summary, dora_degradation, wellbeing_alert,
                                           -- review_bottleneck, ai_code_impact
    severity        VARCHAR(20),           -- info, warning, critical
    title           VARCHAR(500) NOT NULL,
    narrative       TEXT NOT NULL,          -- LLM-generated causal explanation
    contributing_signals JSONB,            -- structured list of signals that triggered this insight
    -- Example: [{"signal": "pr_size_increase", "value": 42, "unit": "pct"},
    --           {"signal": "reviewer_concentration", "value": 0.8, "unit": "ratio"}]
    recommended_actions TEXT[],            -- array of suggested interventions
    acknowledged_by UUID REFERENCES users(id),
    acknowledged_at TIMESTAMPTZ,
    llm_model       VARCHAR(100),          -- model used to generate insight
    llm_confidence  DECIMAL(5,4),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE metric_correlations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    team_id         UUID NOT NULL REFERENCES teams(id),
    period_start    DATE NOT NULL,
    metric_a_name   VARCHAR(100) NOT NULL,
    metric_b_name   VARCHAR(100) NOT NULL,
    correlation_coeff DECIMAL(6,4),        -- Pearson r: -1.0 to 1.0
    p_value         DECIMAL(10,8),
    sample_size     INTEGER,
    insight_id      UUID REFERENCES ai_insights(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_insights_team_period ON ai_insights(team_id, period_start);
CREATE INDEX idx_insights_type ON ai_insights(insight_type);
CREATE INDEX idx_correlations_team ON metric_correlations(team_id, period_start);
```

## Domain: Notifications & Digests

```sql
CREATE TABLE notification_rules (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    team_id         UUID REFERENCES teams(id),      -- NULL = org-wide
    metric_name     VARCHAR(100) NOT NULL,
    condition       VARCHAR(20) NOT NULL,            -- above, below, change_pct_above
    threshold       DECIMAL(14,4) NOT NULL,
    channel         VARCHAR(20) NOT NULL DEFAULT 'slack',  -- slack, email, in_app
    channel_target  VARCHAR(255),                    -- Slack channel ID or email
    is_active       BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE notifications_sent (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    rule_id         UUID REFERENCES notification_rules(id),
    insight_id      UUID REFERENCES ai_insights(id),
    channel         VARCHAR(20) NOT NULL,
    recipient       VARCHAR(255),
    status          VARCHAR(20) NOT NULL,            -- sent, delivered, failed
    sent_at         TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_notification_rules_org ON notification_rules(org_id);
```

## Domain: Sync & Pipeline Management

```sql
CREATE TABLE sync_jobs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    data_source_id  UUID NOT NULL REFERENCES data_sources(id),
    status          VARCHAR(20) NOT NULL,  -- pending, running, success, failure
    records_fetched INTEGER DEFAULT 0,
    records_created INTEGER DEFAULT 0,
    records_updated INTEGER DEFAULT 0,
    started_at      TIMESTAMPTZ,
    finished_at     TIMESTAMPTZ,
    error_message   TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_sync_jobs_source ON sync_jobs(data_source_id, created_at DESC);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organization & Access Control | 4 | organizations, users, teams, team_memberships |
| Data Source Integration | 3 | data_sources, repositories, team_repositories |
| Source Code & Code Review | 4 | commits, pull_requests, pr_reviews, pr_commits |
| CI/CD & Deployments | 4 | cicd_pipelines, cicd_tasks, deployments, incidents |
| Issue Tracking | 2 | issues, issue_commits |
| DORA & SPACE Metrics | 2 | dora_snapshots, metric_snapshots |
| Developer Surveys | 5 | survey_templates, survey_questions, survey_campaigns, survey_responses, survey_answers, survey_dimension_scores |
| Ambient Wellbeing | 2 | wellbeing_signals, pr_comment_sentiments |
| AI Code Tracking | 1 | ai_code_analysis |
| AI Insights | 2 | ai_insights, metric_correlations |
| Notifications | 2 | notification_rules, notifications_sent |
| Sync & Pipeline | 1 | sync_jobs |
| **Total** | **32** | |

---

## Key Design Decisions

1. **Team-level aggregation is enforced structurally.** Wellbeing signals, DORA snapshots, and survey dimension scores are keyed by `team_id`, never by `user_id`. Individual survey responses exist for collection but are only surfaced as team aggregates through `survey_dimension_scores`. This is privacy-by-design, not just policy.

2. **DevLake alignment for SCM/CI/CD entities.** The `commits`, `pull_requests`, `cicd_pipelines`, `cicd_tasks`, and `deployments` tables mirror DevLake's domain layer naming and structure, making it straightforward to import from or coexist with a DevLake installation.

3. **DORA metrics are pre-computed snapshots, not live queries.** Rather than computing deployment frequency from raw data on every dashboard load, `dora_snapshots` stores pre-aggregated values. This trades storage for query performance — dashboards read from snapshots; a background job computes them.

4. **AI-generated code percentage tracked at commit and PR level.** The `ai_generated_pct` field on both `commits` and `pull_requests` enables the 2024 DORA report finding (AI adoption vs. stability) to be analyzed per-team, per-repository.

5. **Sentiment scores stored without author attribution.** The `pr_comment_sentiments` table deliberately omits author information. Sentiment is aggregated at the PR level and then rolled up to team level in `wellbeing_signals`. This prevents using sentiment as individual surveillance.

6. **`metric_snapshots` provides extensibility within the relational model.** New metric types (SPACE dimensions, custom metrics, framework-specific scores) can be added as rows with different `metric_category` and `metric_name` values without schema changes. This is the normalized-relational equivalent of JSONB extensibility.

7. **Survey framework alignment through `dimension` fields.** Survey questions and dimension scores use string-typed dimensions that map directly to DevEx (feedback_loops, cognitive_load, flow_state) and SPACE (satisfaction, performance, activity, communication, efficiency) frameworks. Multiple frameworks can coexist in the same survey.

8. **AI insights store both narrative and structured signals.** The `ai_insights` table combines the LLM-generated narrative (`narrative` column) with the structured contributing signals (`contributing_signals` JSONB). This allows dashboards to show both the human-readable explanation and the underlying data points.
