# Developer Experience Analytics — Development Plan

> Project: Candidate #020 · Plan Created: 2026-05-25

---

## Technology Decisions

### Decision 1: PostgreSQL + TimescaleDB as Primary Database

**Chosen:** Data Model Suggestion 4 (Time-Series / Analytics-First) as the foundation, with selected patterns from Suggestion 1 (normalized relational for reference entities) and Suggestion 3 (JSONB for extensible payloads).

**Rationale:**
- The platform's core access pattern is temporal: "How did metric X change over time for team Y?" TimescaleDB's hypertables with chunk exclusion outperform manual partitioning by 10-100x on range queries.
- Continuous aggregates eliminate the need for manual rollup cron jobs that Suggestion 1 would require.
- Built-in compression (10-20x) and retention policies solve the data lifecycle problem natively.
- Survey and reference data use standard PostgreSQL tables (not forced into time-series), following Suggestion 4's hybrid approach.
- JSONB is used for extensible event details and metric tags (from Suggestion 3), but structural entities use normalized columns (from Suggestion 1) for referential integrity.
- TimescaleDB is a PostgreSQL extension, so all standard tooling (Grafana, dbt, SQLAlchemy, Prisma) works without modification.

**Rejected alternatives:**
- *Suggestion 1 (Pure Normalized):* 45+ tables with JOIN-heavy dashboard queries would require manual rollup jobs and careful query tuning. Overkill for MVP.
- *Suggestion 2 (Event-Sourced CQRS):* Excellent audit trail, but projection management complexity and eventual consistency add significant engineering overhead for a small team. Could be adopted later as a write-path enhancement.
- *Suggestion 3 (Pure Hybrid JSONB):* Loses type safety and foreign-key guarantees on structural data. Good for MVP speed but creates technical debt at scale.

### Decision 2: Python (FastAPI) Backend

**Rationale:**
- FastAPI provides async HTTP and WebSocket support for real-time dashboard updates.
- Python has the strongest AI/ML ecosystem: scikit-learn (correlation analysis), VADER/transformers (sentiment), and LLM client libraries (Anthropic SDK, LangChain).
- Apache DevLake's plugin architecture is Go-based, but the AI/analytics layer benefits more from Python's data science libraries.
- SQLAlchemy 2.0 provides excellent PostgreSQL/TimescaleDB support with async drivers (asyncpg).
- Pydantic v2 (built into FastAPI) provides runtime validation of JSONB payloads.

### Decision 3: React + TypeScript Frontend with Recharts

**Rationale:**
- React is the dominant framework for data-heavy dashboards. The component model maps well to metric cards, trend charts, and insight feeds.
- Recharts renders time-series data efficiently and integrates cleanly with React state.
- TypeScript provides compile-time safety for the complex metric/survey/insight data structures.
- Tailwind CSS for utility-first styling. shadcn/ui for accessible component primitives.

### Decision 4: LLM Integration via Anthropic Claude API

**Rationale:**
- Claude provides strong narrative generation for causal analysis ("Why did lead time increase?").
- Prompt caching reduces cost for repeated team-context queries.
- Structured output (tool use) enables reliable extraction of contributing signals from metric data.
- Self-hosted option can swap to local models (Ollama/vLLM) for data-sovereignty deployments.

### Decision 5: Celery + Redis for Background Processing

**Rationale:**
- Data source sync jobs (GitHub, GitLab, Jira, PagerDuty webhooks) require reliable background processing.
- Celery Beat handles periodic tasks: survey campaigns, metric rollup validation, insight generation.
- Redis serves double duty as Celery broker and caching layer for dashboard queries.

### Decision 6: Docker Compose for Development, Kubernetes-Ready for Production

**Rationale:**
- Docker Compose enables single-command local development with PostgreSQL/TimescaleDB, Redis, and the application stack.
- Helm chart for production Kubernetes deployment.
- Self-hosted deployments are a key differentiator vs. DX/Swarmia/LinearB (all SaaS-only).

---

## Project Directory Structure

```
devex-analytics/
├── docker-compose.yml
├── docker-compose.prod.yml
├── Makefile
├── pyproject.toml
├── alembic.ini
├── .env.example
│
├── backend/
│   ├── __init__.py
│   ├── main.py                          # FastAPI application factory
│   ├── config.py                        # Pydantic Settings
│   ├── dependencies.py                  # Dependency injection
│   │
│   ├── models/                          # SQLAlchemy ORM models
│   │   ├── __init__.py
│   │   ├── base.py                      # Base model, mixins
│   │   ├── organization.py              # Organization, User, Team, TeamMembership
│   │   ├── data_source.py               # DataSource, Repository
│   │   ├── metric.py                    # MetricDefinition, MetricPoint (hypertable)
│   │   ├── engineering_event.py         # EngineeringEvent (hypertable)
│   │   ├── pipeline_span.py             # PipelineSpan (hypertable)
│   │   ├── sentiment.py                 # SentimentPoint (hypertable)
│   │   ├── survey.py                    # Survey, SurveyResponse
│   │   ├── insight.py                   # Insight
│   │   └── notification.py              # NotificationConfig
│   │
│   ├── schemas/                         # Pydantic request/response schemas
│   │   ├── __init__.py
│   │   ├── organization.py
│   │   ├── metric.py
│   │   ├── survey.py
│   │   ├── insight.py
│   │   └── dashboard.py
│   │
│   ├── api/                             # FastAPI routers
│   │   ├── __init__.py
│   │   ├── v1/
│   │   │   ├── __init__.py
│   │   │   ├── router.py                # v1 router aggregation
│   │   │   ├── organizations.py
│   │   │   ├── teams.py
│   │   │   ├── data_sources.py
│   │   │   ├── metrics.py               # DORA, SPACE, DevEx queries
│   │   │   ├── surveys.py
│   │   │   ├── insights.py
│   │   │   ├── wellbeing.py
│   │   │   ├── dashboards.py            # Pre-composed dashboard endpoints
│   │   │   └── webhooks.py              # GitHub/GitLab/PagerDuty webhook receivers
│   │   └── health.py
│   │
│   ├── services/                        # Business logic layer
│   │   ├── __init__.py
│   │   ├── dora.py                      # DORA metric computation
│   │   ├── space.py                     # SPACE framework computation
│   │   ├── pr_analytics.py              # PR cycle time breakdown
│   │   ├── wellbeing.py                 # Ambient wellbeing inference
│   │   ├── sentiment.py                 # PR comment sentiment analysis
│   │   ├── ai_code.py                   # AI-generated code detection
│   │   ├── correlation.py               # Metric correlation engine
│   │   ├── insight_generator.py         # LLM-powered causal narration
│   │   └── survey_aggregator.py         # Privacy-preserving survey aggregation
│   │
│   ├── connectors/                      # Data source connectors
│   │   ├── __init__.py
│   │   ├── base.py                      # Abstract connector interface
│   │   ├── github.py                    # GitHub REST + GraphQL
│   │   ├── gitlab.py                    # GitLab API
│   │   ├── jira.py                      # Jira Cloud REST API
│   │   ├── pagerduty.py                 # PagerDuty Events API
│   │   └── slack.py                     # Slack survey delivery + notifications
│   │
│   ├── tasks/                           # Celery background tasks
│   │   ├── __init__.py
│   │   ├── celery_app.py
│   │   ├── sync.py                      # Data source sync tasks
│   │   ├── compute.py                   # Metric computation tasks
│   │   ├── insights.py                  # AI insight generation tasks
│   │   ├── surveys.py                   # Survey campaign management
│   │   └── notifications.py            # Alert and digest delivery
│   │
│   └── migrations/                      # Alembic migrations
│       ├── env.py
│       └── versions/
│
├── frontend/
│   ├── package.json
│   ├── tsconfig.json
│   ├── vite.config.ts
│   ├── tailwind.config.ts
│   │
│   ├── src/
│   │   ├── main.tsx
│   │   ├── App.tsx
│   │   ├── api/                         # API client (react-query + fetch)
│   │   │   ├── client.ts
│   │   │   ├── metrics.ts
│   │   │   ├── surveys.ts
│   │   │   └── insights.ts
│   │   │
│   │   ├── components/
│   │   │   ├── ui/                      # shadcn/ui primitives
│   │   │   ├── layout/                  # Shell, Sidebar, Header
│   │   │   ├── charts/                  # Reusable chart components
│   │   │   │   ├── MetricTrendChart.tsx
│   │   │   │   ├── DoraGauge.tsx
│   │   │   │   ├── PrCycleTimeBreakdown.tsx
│   │   │   │   └── WellbeingRadar.tsx
│   │   │   ├── metrics/                 # Metric display components
│   │   │   ├── surveys/                 # Survey form + results
│   │   │   └── insights/               # AI insight cards
│   │   │
│   │   ├── pages/
│   │   │   ├── Dashboard.tsx
│   │   │   ├── TeamDetail.tsx
│   │   │   ├── DoraMetrics.tsx
│   │   │   ├── Surveys.tsx
│   │   │   ├── Insights.tsx
│   │   │   ├── Wellbeing.tsx
│   │   │   ├── Settings.tsx
│   │   │   └── DataSources.tsx
│   │   │
│   │   ├── hooks/                       # Custom React hooks
│   │   └── utils/                       # Formatters, constants
│   │
│   └── public/
│
├── tests/
│   ├── conftest.py                      # Shared fixtures, test DB setup
│   ├── unit/
│   │   ├── test_dora_computation.py
│   │   ├── test_pr_analytics.py
│   │   ├── test_sentiment.py
│   │   ├── test_wellbeing.py
│   │   ├── test_ai_code_detection.py
│   │   └── test_survey_aggregation.py
│   ├── integration/
│   │   ├── test_github_connector.py
│   │   ├── test_metric_pipeline.py
│   │   ├── test_insight_generation.py
│   │   └── test_webhook_ingestion.py
│   └── e2e/
│       ├── test_dashboard_flow.py
│       └── test_survey_flow.py
│
├── helm/
│   └── devex-analytics/
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
│
└── docs/
    ├── architecture.md
    ├── api-reference.md
    └── deployment.md
```

---

## Phase 1: Foundation — Database, Auth, and Org Model

**Duration:** 3 weeks

**Objective:** Establish the database schema, authentication, multi-tenant organization model, and development infrastructure. After this phase, the system can store organizations, teams, and users, and the development environment runs with a single command.

### Task 1.1: Development Infrastructure

**What:** Set up Docker Compose with PostgreSQL/TimescaleDB, Redis, and application containers. Configure Alembic for database migrations. Set up pytest with async test fixtures.

**Design:**

```yaml
# docker-compose.yml
services:
  db:
    image: timescale/timescaledb:latest-pg16
    environment:
      POSTGRES_DB: devex_analytics
      POSTGRES_USER: devex
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  api:
    build: .
    command: uvicorn backend.main:app --host 0.0.0.0 --port 8000 --reload
    volumes:
      - ./backend:/app/backend
    depends_on:
      - db
      - redis
    environment:
      DATABASE_URL: postgresql+asyncpg://devex:${DB_PASSWORD}@db:5432/devex_analytics
      REDIS_URL: redis://redis:6379/0

volumes:
  pgdata:
```

```python
# backend/config.py
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    database_url: str
    redis_url: str = "redis://localhost:6379/0"
    secret_key: str
    jwt_algorithm: str = "HS256"
    jwt_expiry_minutes: int = 60
    anthropic_api_key: str = ""
    environment: str = "development"

    class Config:
        env_file = ".env"
```

**Testing:**
- `docker compose up -d` starts all services without errors.
- Alembic `upgrade head` applies initial migration successfully.
- `pytest tests/ -x` runs with async fixtures against a test database.
- Health check endpoint (`GET /health`) returns `200` with database and Redis connectivity status.

### Task 1.2: Organization, User, and Team Models

**What:** Create the core multi-tenant entity models: organizations, users, teams, and team memberships. Implement CRUD API endpoints with team hierarchy support.

**Design:**

```python
# backend/models/organization.py
from sqlalchemy import Column, String, ForeignKey, Boolean, DateTime
from sqlalchemy.dialects.postgresql import UUID, JSONB
from sqlalchemy.orm import relationship
import uuid
from backend.models.base import Base, TimestampMixin

class Organization(Base, TimestampMixin):
    __tablename__ = "organizations"

    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    name = Column(String(255), nullable=False)
    slug = Column(String(100), nullable=False, unique=True)
    plan_tier = Column(String(50), nullable=False, default="free")
    settings = Column(JSONB, default={})

    teams = relationship("Team", back_populates="organization")
    users = relationship("User", back_populates="organization")


class User(Base, TimestampMixin):
    __tablename__ = "users"

    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    org_id = Column(UUID(as_uuid=True), ForeignKey("organizations.id"), nullable=False)
    email = Column(String(320), nullable=False)
    display_name = Column(String(255))
    role = Column(String(50), nullable=False, default="member")
    password_hash = Column(String(255))
    privacy_consent = Column(Boolean, default=False)

    organization = relationship("Organization", back_populates="users")
    memberships = relationship("TeamMembership", back_populates="user")


class Team(Base, TimestampMixin):
    __tablename__ = "teams"

    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    org_id = Column(UUID(as_uuid=True), ForeignKey("organizations.id"), nullable=False)
    name = Column(String(255), nullable=False)
    slug = Column(String(100), nullable=False)
    parent_team_id = Column(UUID(as_uuid=True), ForeignKey("teams.id"), nullable=True)
    manager_id = Column(UUID(as_uuid=True), ForeignKey("users.id"), nullable=True)

    organization = relationship("Organization", back_populates="teams")
    memberships = relationship("TeamMembership", back_populates="team")
    parent_team = relationship("Team", remote_side="Team.id")


class TeamMembership(Base):
    __tablename__ = "team_memberships"

    team_id = Column(UUID(as_uuid=True), ForeignKey("teams.id"), primary_key=True)
    user_id = Column(UUID(as_uuid=True), ForeignKey("users.id"), primary_key=True)
    role = Column(String(50), default="member")
    joined_at = Column(DateTime(timezone=True), nullable=False)
    left_at = Column(DateTime(timezone=True), nullable=True)

    team = relationship("Team", back_populates="memberships")
    user = relationship("User", back_populates="memberships")
```

```python
# backend/schemas/organization.py
from pydantic import BaseModel, EmailStr
from uuid import UUID
from datetime import datetime

class TeamCreate(BaseModel):
    name: str
    slug: str
    parent_team_id: UUID | None = None

class TeamResponse(BaseModel):
    id: UUID
    name: str
    slug: str
    parent_team_id: UUID | None
    manager_id: UUID | None
    member_count: int = 0
    created_at: datetime

class OrganizationCreate(BaseModel):
    name: str
    slug: str

class OrganizationResponse(BaseModel):
    id: UUID
    name: str
    slug: str
    plan_tier: str
    teams: list[TeamResponse] = []
    created_at: datetime
```

**Testing:**
- Unit tests for CRUD operations: create org, add team, add member, remove member.
- Test team hierarchy: creating child teams, querying team tree.
- Test multi-tenancy isolation: org A cannot see org B's teams.
- Test slug uniqueness constraints.
- API integration tests: `POST /api/v1/organizations`, `POST /api/v1/teams`, `GET /api/v1/teams/{id}/members`.

### Task 1.3: Authentication and Authorization

**What:** Implement JWT-based authentication with role-based access control (admin, manager, member, viewer). Add middleware for org-scoped data isolation.

**Design:**

```python
# backend/api/v1/auth.py
from fastapi import APIRouter, Depends, HTTPException, status
from fastapi.security import OAuth2PasswordRequestForm
from backend.services.auth import AuthService, create_access_token
from backend.schemas.auth import TokenResponse, UserRegister

router = APIRouter(prefix="/auth", tags=["auth"])

@router.post("/register", response_model=TokenResponse)
async def register(payload: UserRegister, auth: AuthService = Depends()):
    user = await auth.register_user(
        email=payload.email,
        password=payload.password,
        org_slug=payload.org_slug,
        display_name=payload.display_name,
    )
    token = create_access_token(user_id=str(user.id), org_id=str(user.org_id), role=user.role)
    return TokenResponse(access_token=token, token_type="bearer")

@router.post("/login", response_model=TokenResponse)
async def login(form: OAuth2PasswordRequestForm = Depends(), auth: AuthService = Depends()):
    user = await auth.authenticate(email=form.username, password=form.password)
    if not user:
        raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED, detail="Invalid credentials")
    token = create_access_token(user_id=str(user.id), org_id=str(user.org_id), role=user.role)
    return TokenResponse(access_token=token, token_type="bearer")
```

```python
# backend/dependencies.py
from fastapi import Depends, HTTPException, status
from backend.services.auth import decode_token, get_current_user

class RequireRole:
    def __init__(self, *allowed_roles: str):
        self.allowed_roles = allowed_roles

    async def __call__(self, user=Depends(get_current_user)):
        if user.role not in self.allowed_roles:
            raise HTTPException(status_code=status.HTTP_403_FORBIDDEN, detail="Insufficient permissions")
        return user

require_admin = RequireRole("admin")
require_manager = RequireRole("admin", "manager")
require_member = RequireRole("admin", "manager", "member")
```

**Testing:**
- Unit tests for password hashing and JWT token creation/verification.
- Test role-based access: admin can create teams, member cannot.
- Test org isolation: user in org A receives 403 when accessing org B resources.
- Test token expiry and refresh flow.
- Integration tests for `/auth/register` and `/auth/login` endpoints.

---

## Phase 2: Data Ingestion — Connectors and Webhook Pipeline

**Duration:** 4 weeks

**Depends on:** Phase 1

**Objective:** Build the data source connector framework and implement GitHub as the first connector. After this phase, the system can connect to a GitHub organization, ingest commits, PRs, and deployments via both polling and webhooks, and store them as engineering events in the TimescaleDB hypertable.

### Task 2.1: Data Source Model and Connector Framework

**What:** Create the data source configuration model and an abstract connector interface that all provider-specific connectors will implement.

**Design:**

```python
# backend/models/data_source.py
from sqlalchemy import Column, String, ForeignKey, DateTime, Interval
from sqlalchemy.dialects.postgresql import UUID, JSONB
from backend.models.base import Base, TimestampMixin
import uuid

class DataSource(Base, TimestampMixin):
    __tablename__ = "data_sources"

    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    org_id = Column(UUID(as_uuid=True), ForeignKey("organizations.id"), nullable=False)
    provider = Column(String(50), nullable=False)  # github, gitlab, jira, pagerduty
    name = Column(String(255), nullable=False)
    config = Column(JSONB, nullable=False)  # encrypted connection config
    status = Column(String(20), nullable=False, default="active")
    sync_state = Column(JSONB, default={})
    sync_interval = Column(Interval, default="1 hour")


class Repository(Base, TimestampMixin):
    __tablename__ = "repositories"

    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    org_id = Column(UUID(as_uuid=True), ForeignKey("organizations.id"), nullable=False)
    data_source_id = Column(UUID(as_uuid=True), ForeignKey("data_sources.id"), nullable=False)
    external_id = Column(String(255), nullable=False)
    name = Column(String(255), nullable=False)
    full_name = Column(String(500))
    metadata = Column(JSONB, default={})
```

```python
# backend/connectors/base.py
from abc import ABC, abstractmethod
from dataclasses import dataclass
from datetime import datetime
from typing import AsyncIterator

@dataclass
class RawEvent:
    """Normalized event from any data source."""
    event_type: str          # pr_opened, pr_merged, deployment, incident_triggered, ...
    external_id: str
    occurred_at: datetime
    repository_id: str | None
    status: str | None
    duration_sec: float | None
    details: dict            # provider-specific payload

class BaseConnector(ABC):
    """Abstract connector that all data source integrations implement."""

    @abstractmethod
    async def validate_connection(self) -> bool:
        """Test that the configured credentials are valid."""
        ...

    @abstractmethod
    async def discover_repositories(self) -> list[dict]:
        """List all repositories accessible with the configured credentials."""
        ...

    @abstractmethod
    async def fetch_events(
        self, repository: str, since: datetime, until: datetime
    ) -> AsyncIterator[RawEvent]:
        """Yield normalized events for a repository in a time range."""
        ...

    @abstractmethod
    async def parse_webhook(self, headers: dict, body: bytes) -> list[RawEvent]:
        """Parse an incoming webhook payload into normalized events."""
        ...
```

**Testing:**
- Unit test: `BaseConnector` ABC enforces implementation of all abstract methods.
- Unit test: `RawEvent` dataclass serializes/deserializes correctly.
- Integration test: `DataSource` CRUD endpoints with encrypted config storage.
- Test: connecting a data source triggers repository discovery.

### Task 2.2: TimescaleDB Hypertables and Metric Definitions

**What:** Create the TimescaleDB hypertables for metric points, engineering events, pipeline spans, and sentiment. Seed the metric definitions registry with DORA, SPACE, DevEx, and wellbeing metrics.

**Design:**

```sql
-- Migration: create hypertables
CREATE EXTENSION IF NOT EXISTS timescaledb;

CREATE TABLE metric_points (
    time            TIMESTAMPTZ NOT NULL,
    org_id          UUID NOT NULL,
    team_id         UUID NOT NULL,
    metric_name     VARCHAR(150) NOT NULL,
    value           DOUBLE PRECISION NOT NULL,
    repository_id   UUID,
    tags            JSONB DEFAULT '{}',
    source          VARCHAR(50)
);

SELECT create_hypertable('metric_points', 'time',
    chunk_time_interval => INTERVAL '1 week');

CREATE INDEX idx_metric_points_team_metric
    ON metric_points(team_id, metric_name, time DESC);

CREATE TABLE engineering_events (
    time            TIMESTAMPTZ NOT NULL,
    org_id          UUID NOT NULL,
    team_id         UUID,
    repository_id   UUID,
    event_type      VARCHAR(50) NOT NULL,
    external_id     VARCHAR(255),
    status          VARCHAR(30),
    duration_sec    DOUBLE PRECISION,
    details         JSONB NOT NULL DEFAULT '{}'
);

SELECT create_hypertable('engineering_events', 'time',
    chunk_time_interval => INTERVAL '1 week');

CREATE INDEX idx_eng_events_team_type
    ON engineering_events(team_id, event_type, time DESC);

CREATE TABLE metric_definitions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(150) NOT NULL UNIQUE,
    display_name    VARCHAR(255) NOT NULL,
    framework       VARCHAR(30) NOT NULL,
    category        VARCHAR(50) NOT NULL,
    unit            VARCHAR(30) NOT NULL,
    aggregation     VARCHAR(20) DEFAULT 'avg',
    higher_is_better BOOLEAN,
    thresholds      JSONB,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Seed DORA metrics
INSERT INTO metric_definitions (name, display_name, framework, category, unit, aggregation, higher_is_better, thresholds) VALUES
('dora_deployment_frequency',  'Deployment Frequency',   'dora', 'velocity',  'per_day',  'avg',  true,
 '{"elite":{"min":7.0},"high":{"min":1.0},"medium":{"min":0.14},"low":{"max":0.14}}'),
('dora_lead_time',             'Lead Time for Changes',  'dora', 'velocity',  'seconds',  'p50',  false,
 '{"elite":{"max":86400},"high":{"max":604800},"medium":{"max":2592000},"low":{"min":2592000}}'),
('dora_change_failure_rate',   'Change Failure Rate',    'dora', 'stability', 'ratio',    'avg',  false,
 '{"elite":{"max":0.05},"high":{"max":0.10},"medium":{"max":0.15},"low":{"min":0.15}}'),
('dora_mttr',                  'Mean Time to Recovery',  'dora', 'stability', 'seconds',  'p50',  false,
 '{"elite":{"max":3600},"high":{"max":86400},"medium":{"max":604800},"low":{"min":604800}}');
```

```python
# backend/models/metric.py
from sqlalchemy import Column, String, Float, DateTime, text
from sqlalchemy.dialects.postgresql import UUID, JSONB
from backend.models.base import Base

class MetricPoint(Base):
    __tablename__ = "metric_points"

    time = Column(DateTime(timezone=True), primary_key=True, nullable=False)
    org_id = Column(UUID(as_uuid=True), primary_key=True, nullable=False)
    team_id = Column(UUID(as_uuid=True), nullable=False)
    metric_name = Column(String(150), nullable=False)
    value = Column(Float, nullable=False)
    repository_id = Column(UUID(as_uuid=True), nullable=True)
    tags = Column(JSONB, default={})
    source = Column(String(50))


class EngineeringEvent(Base):
    __tablename__ = "engineering_events"

    time = Column(DateTime(timezone=True), primary_key=True, nullable=False)
    org_id = Column(UUID(as_uuid=True), primary_key=True, nullable=False)
    team_id = Column(UUID(as_uuid=True), nullable=True)
    repository_id = Column(UUID(as_uuid=True), nullable=True)
    event_type = Column(String(50), nullable=False)
    external_id = Column(String(255))
    status = Column(String(30))
    duration_sec = Column(Float)
    details = Column(JSONB, nullable=False, default={})
```

**Testing:**
- Verify TimescaleDB extension is enabled and hypertables are created.
- Insert 10,000 metric points and verify chunk creation.
- Query metric points by team, metric name, and time range; verify chunk exclusion in `EXPLAIN ANALYZE`.
- Verify metric definitions seed data is present with correct thresholds.

### Task 2.3: GitHub Connector

**What:** Implement the GitHub connector using the REST and GraphQL APIs. Support repository discovery, commit/PR/deployment event ingestion, and webhook parsing.

**Design:**

```python
# backend/connectors/github.py
import httpx
from datetime import datetime
from typing import AsyncIterator
from backend.connectors.base import BaseConnector, RawEvent

class GitHubConnector(BaseConnector):
    def __init__(self, config: dict):
        self.token = config["access_token"]
        self.org_name = config.get("org_name")
        self.base_url = config.get("base_url", "https://api.github.com")
        self._client = httpx.AsyncClient(
            base_url=self.base_url,
            headers={"Authorization": f"Bearer {self.token}", "Accept": "application/vnd.github.v3+json"},
        )

    async def validate_connection(self) -> bool:
        resp = await self._client.get("/user")
        return resp.status_code == 200

    async def discover_repositories(self) -> list[dict]:
        repos = []
        page = 1
        while True:
            resp = await self._client.get(f"/orgs/{self.org_name}/repos", params={"page": page, "per_page": 100})
            data = resp.json()
            if not data:
                break
            repos.extend([{
                "external_id": str(r["id"]),
                "name": r["name"],
                "full_name": r["full_name"],
                "default_branch": r.get("default_branch", "main"),
                "language": r.get("language"),
                "url": r.get("html_url"),
            } for r in data])
            page += 1
        return repos

    async def fetch_events(
        self, repository: str, since: datetime, until: datetime
    ) -> AsyncIterator[RawEvent]:
        # Fetch merged PRs
        async for pr in self._fetch_pull_requests(repository, since, until):
            yield pr
        # Fetch deployments
        async for dep in self._fetch_deployments(repository, since, until):
            yield dep

    async def _fetch_pull_requests(
        self, repo_full_name: str, since: datetime, until: datetime
    ) -> AsyncIterator[RawEvent]:
        page = 1
        while True:
            resp = await self._client.get(
                f"/repos/{repo_full_name}/pulls",
                params={"state": "closed", "sort": "updated", "direction": "desc",
                         "per_page": 100, "page": page},
            )
            prs = resp.json()
            if not prs:
                break
            for pr in prs:
                if pr.get("merged_at"):
                    merged_at = datetime.fromisoformat(pr["merged_at"].replace("Z", "+00:00"))
                    if merged_at < since:
                        return
                    if merged_at <= until:
                        yield RawEvent(
                            event_type="pr_merged",
                            external_id=str(pr["number"]),
                            occurred_at=merged_at,
                            repository_id=repo_full_name,
                            status="merged",
                            duration_sec=None,
                            details={
                                "number": pr["number"],
                                "title": pr["title"],
                                "additions": pr.get("additions", 0),
                                "deletions": pr.get("deletions", 0),
                                "changed_files": pr.get("changed_files", 0),
                                "created_at": pr["created_at"],
                                "merged_at": pr["merged_at"],
                            },
                        )
            page += 1

    async def parse_webhook(self, headers: dict, body: bytes) -> list[RawEvent]:
        import json, hmac, hashlib
        event_type = headers.get("x-github-event", "")
        payload = json.loads(body)
        events = []

        if event_type == "pull_request" and payload.get("action") == "closed" and payload["pull_request"].get("merged"):
            pr = payload["pull_request"]
            events.append(RawEvent(
                event_type="pr_merged",
                external_id=str(pr["number"]),
                occurred_at=datetime.fromisoformat(pr["merged_at"].replace("Z", "+00:00")),
                repository_id=str(payload["repository"]["id"]),
                status="merged",
                duration_sec=None,
                details={
                    "number": pr["number"],
                    "title": pr["title"],
                    "additions": pr.get("additions", 0),
                    "deletions": pr.get("deletions", 0),
                },
            ))
        return events
```

**Testing:**
- Unit tests with mocked HTTP responses: `validate_connection`, `discover_repositories`, `fetch_events`.
- Test pagination: mock 250 repos across 3 pages, verify all are returned.
- Test webhook parsing: `pull_request.closed` with `merged=true` produces `pr_merged` event.
- Test webhook parsing: `pull_request.closed` with `merged=false` produces no event.
- Integration test with VCR/recorded responses: full sync of a test repository.
- Test rate limit handling: mock 429 response, verify backoff and retry.

### Task 2.4: Sync Pipeline and Webhook Receiver

**What:** Build the Celery-based sync pipeline that periodically fetches events from configured data sources and writes them to the engineering_events hypertable. Build the webhook receiver endpoint that handles real-time event ingestion.

**Design:**

```python
# backend/tasks/sync.py
from celery import shared_task
from backend.connectors import get_connector
from backend.models.data_source import DataSource
from backend.models.metric import EngineeringEvent

@shared_task(bind=True, max_retries=3, default_retry_delay=60)
async def sync_data_source(self, data_source_id: str):
    """Sync a single data source: fetch new events since last sync."""
    async with get_db_session() as session:
        ds = await session.get(DataSource, data_source_id)
        connector = get_connector(ds.provider, ds.config)

        since = ds.sync_state.get("last_sync_at", ds.created_at)
        until = datetime.now(timezone.utc)

        for repo in await session.execute(
            select(Repository).where(Repository.data_source_id == ds.id)
        ):
            async for event in connector.fetch_events(repo.full_name, since, until):
                await session.execute(
                    insert(EngineeringEvent).values(
                        time=event.occurred_at,
                        org_id=ds.org_id,
                        team_id=resolve_team_id(repo, session),
                        repository_id=repo.id,
                        event_type=event.event_type,
                        external_id=event.external_id,
                        status=event.status,
                        duration_sec=event.duration_sec,
                        details=event.details,
                    ).on_conflict_do_nothing()
                )

        ds.sync_state = {**ds.sync_state, "last_sync_at": until.isoformat()}
        await session.commit()
```

```python
# backend/api/v1/webhooks.py
from fastapi import APIRouter, Request, HTTPException
from backend.connectors import get_connector

router = APIRouter(prefix="/webhooks", tags=["webhooks"])

@router.post("/github/{data_source_id}")
async def github_webhook(data_source_id: str, request: Request):
    body = await request.body()
    headers = dict(request.headers)

    async with get_db_session() as session:
        ds = await session.get(DataSource, data_source_id)
        if not ds or ds.provider != "github":
            raise HTTPException(status_code=404)

        connector = get_connector("github", ds.config)
        events = await connector.parse_webhook(headers, body)

        for event in events:
            await session.execute(
                insert(EngineeringEvent).values(
                    time=event.occurred_at,
                    org_id=ds.org_id,
                    repository_id=resolve_repo_id(event.repository_id, session),
                    event_type=event.event_type,
                    external_id=event.external_id,
                    status=event.status,
                    duration_sec=event.duration_sec,
                    details=event.details,
                ).on_conflict_do_nothing()
            )
        await session.commit()
    return {"processed": len(events)}
```

**Testing:**
- Integration test: trigger `sync_data_source` with mocked connector, verify events appear in `engineering_events` hypertable.
- Test idempotency: run sync twice with overlapping time ranges, verify no duplicate events (ON CONFLICT DO NOTHING).
- Test webhook endpoint: POST a GitHub `pull_request.closed` payload, verify event stored.
- Test webhook signature validation: invalid HMAC signature returns 401.
- Test Celery Beat schedule: verify periodic sync is registered for each active data source.
- Test error handling: connector raises exception, task retries up to 3 times.

---

## Phase 3: DORA Metrics Engine

**Duration:** 3 weeks

**Depends on:** Phase 2

**Objective:** Compute the four DORA metrics (deployment frequency, lead time for changes, change failure rate, MTTR) from ingested engineering events. Create TimescaleDB continuous aggregates for dashboard-ready rollups. After this phase, a team with connected GitHub data can see their DORA metrics at daily/weekly/monthly granularity.

### Task 3.1: DORA Metric Computation Service

**What:** Implement the core DORA metric computation logic that transforms raw engineering events into metric points.

**Design:**

```python
# backend/services/dora.py
from dataclasses import dataclass
from datetime import datetime, timedelta
from typing import Sequence
from statistics import median

@dataclass
class DORAResult:
    deployment_frequency: float      # deployments per day
    lead_time_seconds: float         # median seconds from first commit to production
    change_failure_rate: float       # ratio of failed deployments (0.0-1.0)
    mttr_seconds: float              # median seconds from incident trigger to resolution
    sample_size: int
    period_start: datetime
    period_end: datetime

    @property
    def df_level(self) -> str:
        if self.deployment_frequency >= 7.0:
            return "elite"
        if self.deployment_frequency >= 1.0:
            return "high"
        if self.deployment_frequency >= 0.14:
            return "medium"
        return "low"

    @property
    def lt_level(self) -> str:
        if self.lead_time_seconds <= 86400:
            return "elite"
        if self.lead_time_seconds <= 604800:
            return "high"
        if self.lead_time_seconds <= 2592000:
            return "medium"
        return "low"

    @property
    def cfr_level(self) -> str:
        if self.change_failure_rate <= 0.05:
            return "elite"
        if self.change_failure_rate <= 0.10:
            return "high"
        if self.change_failure_rate <= 0.15:
            return "medium"
        return "low"

    @property
    def mttr_level(self) -> str:
        if self.mttr_seconds <= 3600:
            return "elite"
        if self.mttr_seconds <= 86400:
            return "high"
        if self.mttr_seconds <= 604800:
            return "medium"
        return "low"

    @property
    def overall_level(self) -> str:
        levels = {"elite": 4, "high": 3, "medium": 2, "low": 1}
        scores = [levels[self.df_level], levels[self.lt_level],
                  levels[self.cfr_level], levels[self.mttr_level]]
        avg = sum(scores) / len(scores)
        if avg >= 3.5:
            return "elite"
        if avg >= 2.5:
            return "high"
        if avg >= 1.5:
            return "medium"
        return "low"


class DORAService:
    def __init__(self, session):
        self.session = session

    async def compute(
        self, team_id: str, period_start: datetime, period_end: datetime
    ) -> DORAResult:
        days = (period_end - period_start).days or 1

        deployments = await self._get_events(
            team_id, period_start, period_end,
            event_types=["deployment_succeeded", "deployment_failed"],
        )
        incidents = await self._get_events(
            team_id, period_start, period_end,
            event_types=["incident_resolved"],
        )
        pr_merges = await self._get_events(
            team_id, period_start, period_end,
            event_types=["pr_merged"],
        )

        # Deployment Frequency: successful deployments per day
        successful = [d for d in deployments if d.status == "success"]
        deployment_frequency = len(successful) / days

        # Lead Time: median seconds from PR creation to deployment
        lead_times = []
        for dep in successful:
            sha = dep.details.get("sha")
            linked_pr = self._find_pr_for_sha(pr_merges, sha)
            if linked_pr and linked_pr.details.get("created_at"):
                created = datetime.fromisoformat(linked_pr.details["created_at"])
                lead_times.append((dep.time - created).total_seconds())
        lead_time_seconds = median(lead_times) if lead_times else 0

        # Change Failure Rate: failed / total deployments
        total_deployments = len(deployments)
        failed_deployments = len([d for d in deployments if d.status == "failure"])
        change_failure_rate = failed_deployments / total_deployments if total_deployments else 0

        # MTTR: median time to recovery from incidents
        recovery_times = [
            i.details.get("time_to_recover_sec", 0) for i in incidents
            if i.details.get("time_to_recover_sec")
        ]
        mttr_seconds = median(recovery_times) if recovery_times else 0

        return DORAResult(
            deployment_frequency=deployment_frequency,
            lead_time_seconds=lead_time_seconds,
            change_failure_rate=change_failure_rate,
            mttr_seconds=mttr_seconds,
            sample_size=total_deployments,
            period_start=period_start,
            period_end=period_end,
        )
```

**Testing:**
- Unit tests with fixture data:
  - 14 successful deployments in 7 days = 2.0 deployment frequency (elite).
  - 1 failed out of 20 = 0.05 change failure rate (elite).
  - Median lead time of 4 hours = 14400 seconds (elite).
  - Median MTTR of 30 minutes = 1800 seconds (elite).
- Test edge cases: zero deployments, zero incidents, single deployment.
- Test level classification boundaries: verify each threshold (elite/high/medium/low).
- Test overall_level computation with mixed individual levels.

### Task 3.2: Continuous Aggregates for DORA Dashboard

**What:** Create TimescaleDB continuous aggregates that automatically roll up engineering events into daily and weekly DORA metric views. Build the Celery task that writes computed DORA results into the metric_points hypertable.

**Design:**

```sql
-- Continuous aggregate: daily deployment count per team
CREATE MATERIALIZED VIEW deployment_daily
WITH (timescaledb.continuous) AS
SELECT time_bucket('1 day', time) AS bucket,
       org_id,
       team_id,
       COUNT(*) FILTER (WHERE event_type = 'deployment_succeeded') AS success_count,
       COUNT(*) FILTER (WHERE event_type = 'deployment_failed') AS failure_count,
       COUNT(*) AS total_count
FROM engineering_events
WHERE event_type IN ('deployment_succeeded', 'deployment_failed')
GROUP BY bucket, org_id, team_id
WITH NO DATA;

SELECT add_continuous_aggregate_policy('deployment_daily',
    start_offset => INTERVAL '3 days',
    end_offset   => INTERVAL '1 hour',
    schedule_interval => INTERVAL '1 hour');

-- Continuous aggregate: daily PR merge metrics
CREATE MATERIALIZED VIEW pr_merge_daily
WITH (timescaledb.continuous) AS
SELECT time_bucket('1 day', time) AS bucket,
       org_id,
       team_id,
       COUNT(*) AS merged_count,
       AVG((details->>'cycle_time_sec')::double precision) AS avg_cycle_time_sec,
       AVG((details->>'additions')::double precision + (details->>'deletions')::double precision) AS avg_pr_size
FROM engineering_events
WHERE event_type = 'pr_merged'
GROUP BY bucket, org_id, team_id
WITH NO DATA;

SELECT add_continuous_aggregate_policy('pr_merge_daily',
    start_offset => INTERVAL '3 days',
    end_offset   => INTERVAL '1 hour',
    schedule_interval => INTERVAL '1 hour');
```

```python
# backend/tasks/compute.py
from celery import shared_task
from backend.services.dora import DORAService

@shared_task
async def compute_dora_metrics(team_id: str, period_type: str = "weekly"):
    """Compute DORA metrics for a team and write to metric_points."""
    async with get_db_session() as session:
        service = DORAService(session)
        period_end = datetime.now(timezone.utc)
        if period_type == "weekly":
            period_start = period_end - timedelta(weeks=1)
        elif period_type == "daily":
            period_start = period_end - timedelta(days=1)
        else:
            period_start = period_end - timedelta(days=30)

        result = await service.compute(team_id, period_start, period_end)

        metrics = [
            ("dora_deployment_frequency", result.deployment_frequency),
            ("dora_lead_time", result.lead_time_seconds),
            ("dora_change_failure_rate", result.change_failure_rate),
            ("dora_mttr", result.mttr_seconds),
        ]
        for name, value in metrics:
            await session.execute(
                insert(MetricPoint).values(
                    time=period_end, org_id=team.org_id, team_id=team_id,
                    metric_name=name, value=value, source="computed",
                    tags={"period_type": period_type, "level": getattr(result, f"{name.split('_')[-1]}_level", "")},
                )
            )
        await session.commit()
```

**Testing:**
- Integration test: insert 100 engineering events, run continuous aggregate refresh, verify deployment_daily and pr_merge_daily views contain correct counts.
- Test `compute_dora_metrics` task: insert fixture events for a team, run task, verify 4 metric points appear in metric_points.
- Test Celery Beat schedule: verify weekly DORA computation is registered for all active teams.
- Verify continuous aggregate refresh policy is active via `timescaledb_information.continuous_aggregate_stats`.

### Task 3.3: DORA API Endpoints

**What:** Build REST API endpoints for querying DORA metrics with trend data, team comparison, and performance level classification.

**Design:**

```python
# backend/api/v1/metrics.py
from fastapi import APIRouter, Depends, Query
from backend.schemas.metric import DORADashboardResponse, MetricTrendResponse

router = APIRouter(prefix="/metrics", tags=["metrics"])

@router.get("/dora/{team_id}", response_model=DORADashboardResponse)
async def get_dora_dashboard(
    team_id: str,
    period_type: str = Query("weekly", enum=["daily", "weekly", "monthly"]),
    periods: int = Query(12, ge=1, le=52),
    session=Depends(get_session),
    user=Depends(require_member),
):
    """Return DORA metrics with trend data for a team."""
    ...

@router.get("/dora/compare", response_model=list[DORADashboardResponse])
async def compare_teams_dora(
    team_ids: list[str] = Query(...),
    period_type: str = Query("weekly"),
    periods: int = Query(12),
    session=Depends(get_session),
    user=Depends(require_manager),
):
    """Compare DORA metrics across multiple teams."""
    ...

@router.get("/trends/{team_id}/{metric_name}", response_model=MetricTrendResponse)
async def get_metric_trend(
    team_id: str,
    metric_name: str,
    period_type: str = Query("weekly"),
    periods: int = Query(12),
    session=Depends(get_session),
    user=Depends(require_member),
):
    """Return time-series trend for a specific metric."""
    ...
```

```python
# backend/schemas/metric.py
from pydantic import BaseModel
from datetime import datetime

class DORAMetricValue(BaseModel):
    value: float
    level: str         # elite, high, medium, low
    change_pct: float | None = None
    previous_value: float | None = None

class DORASnapshot(BaseModel):
    period_start: datetime
    period_end: datetime
    deployment_frequency: DORAMetricValue
    lead_time: DORAMetricValue
    change_failure_rate: DORAMetricValue
    mttr: DORAMetricValue
    overall_level: str
    sample_size: int

class DORADashboardResponse(BaseModel):
    team_id: str
    team_name: str
    current: DORASnapshot
    trend: list[DORASnapshot]
```

**Testing:**
- API test: `GET /api/v1/metrics/dora/{team_id}` returns current DORA snapshot + 12-week trend.
- API test: `GET /api/v1/metrics/dora/compare?team_ids=A&team_ids=B` returns side-by-side comparison.
- Test authorization: member of team A cannot view team B's DORA metrics (org isolation).
- Test period_type parameter: daily, weekly, monthly each return appropriate granularity.
- Test empty data: team with no deployments returns zeroes, not errors.

---

## Phase 4: PR Analytics and Frontend Dashboard

**Duration:** 4 weeks

**Depends on:** Phase 3

**Objective:** Build PR cycle time breakdown analytics and the React frontend with DORA dashboard, team overview, and metric trend charts. After this phase, users can view a working dashboard with real DORA metrics and PR analytics.

### Task 4.1: PR Cycle Time Analytics Service

**What:** Compute PR cycle time breakdown: time in draft, time waiting for review, time in review, time waiting for merge. Track reviewer load distribution using Gini coefficient.

**Design:**

```python
# backend/services/pr_analytics.py
from dataclasses import dataclass
from statistics import median
from collections import Counter

@dataclass
class PRCycleTimeBreakdown:
    total_cycle_time_sec: float
    draft_time_sec: float
    review_wait_time_sec: float
    review_time_sec: float
    merge_wait_time_sec: float

@dataclass
class PRAnalyticsResult:
    prs_opened: int
    prs_merged: int
    avg_pr_size_lines: float
    median_cycle_time: PRCycleTimeBreakdown
    p90_cycle_time: PRCycleTimeBreakdown
    review_load_gini: float          # 0=even distribution, 1=one person reviews everything
    ai_generated_pr_pct: float

class PRAnalyticsService:
    async def compute(self, team_id: str, period_start, period_end) -> PRAnalyticsResult:
        ...

    @staticmethod
    def gini_coefficient(values: list[int]) -> float:
        """Compute Gini coefficient for reviewer load distribution."""
        if not values or sum(values) == 0:
            return 0.0
        sorted_values = sorted(values)
        n = len(sorted_values)
        cumulative = sum((2 * i - n + 1) * v for i, v in enumerate(sorted_values))
        return cumulative / (n * sum(sorted_values))
```

**Testing:**
- Unit test: PR with `created_at=10:00, first_review_at=12:00, approved_at=14:00, merged_at=15:00` produces correct breakdown (2h review wait, 2h review, 1h merge wait).
- Unit test: Gini coefficient with even distribution `[10,10,10,10]` returns 0.0.
- Unit test: Gini coefficient with uneven distribution `[1,1,1,97]` returns ~0.72.
- Test AI-generated PR percentage: 3 of 10 PRs have `ai_generated_pct > 50` returns 30%.
- Integration test: insert PR events, compute analytics, verify against expected values.

### Task 4.2: React Frontend Setup and Layout

**What:** Initialize the React + TypeScript + Vite frontend with Tailwind CSS, shadcn/ui components, routing, and the application shell (sidebar, header, navigation).

**Design:**

```typescript
// frontend/src/App.tsx
import { BrowserRouter, Routes, Route, Navigate } from "react-router-dom";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { AppShell } from "./components/layout/AppShell";
import { Dashboard } from "./pages/Dashboard";
import { TeamDetail } from "./pages/TeamDetail";
import { DoraMetrics } from "./pages/DoraMetrics";
import { DataSources } from "./pages/DataSources";
import { Settings } from "./pages/Settings";
import { AuthProvider, RequireAuth } from "./auth";

const queryClient = new QueryClient({
  defaultOptions: {
    queries: { staleTime: 30_000, refetchOnWindowFocus: false },
  },
});

export function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <AuthProvider>
        <BrowserRouter>
          <Routes>
            <Route path="/login" element={<Login />} />
            <Route element={<RequireAuth><AppShell /></RequireAuth>}>
              <Route index element={<Navigate to="/dashboard" replace />} />
              <Route path="/dashboard" element={<Dashboard />} />
              <Route path="/teams/:teamId" element={<TeamDetail />} />
              <Route path="/dora" element={<DoraMetrics />} />
              <Route path="/data-sources" element={<DataSources />} />
              <Route path="/settings" element={<Settings />} />
            </Route>
          </Routes>
        </BrowserRouter>
      </AuthProvider>
    </QueryClientProvider>
  );
}
```

```typescript
// frontend/src/api/metrics.ts
import { useQuery } from "@tanstack/react-query";
import { apiClient } from "./client";

export interface DORAMetricValue {
  value: number;
  level: "elite" | "high" | "medium" | "low";
  change_pct: number | null;
  previous_value: number | null;
}

export interface DORASnapshot {
  period_start: string;
  period_end: string;
  deployment_frequency: DORAMetricValue;
  lead_time: DORAMetricValue;
  change_failure_rate: DORAMetricValue;
  mttr: DORAMetricValue;
  overall_level: string;
  sample_size: number;
}

export function useDORAMetrics(teamId: string, periodType = "weekly", periods = 12) {
  return useQuery({
    queryKey: ["dora", teamId, periodType, periods],
    queryFn: () =>
      apiClient.get<{ current: DORASnapshot; trend: DORASnapshot[] }>(
        `/api/v1/metrics/dora/${teamId}`,
        { params: { period_type: periodType, periods } }
      ),
  });
}
```

**Testing:**
- Vite build completes without TypeScript errors.
- Component renders: AppShell renders sidebar with navigation links.
- Route navigation: clicking "DORA Metrics" navigates to `/dora`.
- Auth guard: unauthenticated users are redirected to `/login`.
- React Query: API hook returns loading/error/data states correctly.

### Task 4.3: DORA Dashboard Components

**What:** Build the DORA metrics dashboard with gauge charts for current levels, trend sparklines, and team comparison views.

**Design:**

```typescript
// frontend/src/components/charts/DoraGauge.tsx
import { cn } from "@/utils/cn";

interface DoraGaugeProps {
  metricName: string;
  value: number;
  level: "elite" | "high" | "medium" | "low";
  unit: string;
  changePct: number | null;
}

const levelColors = {
  elite: "text-emerald-600 bg-emerald-50 border-emerald-200",
  high: "text-blue-600 bg-blue-50 border-blue-200",
  medium: "text-amber-600 bg-amber-50 border-amber-200",
  low: "text-red-600 bg-red-50 border-red-200",
};

export function DoraGauge({ metricName, value, level, unit, changePct }: DoraGaugeProps) {
  return (
    <div className={cn("rounded-lg border p-4", levelColors[level])}>
      <div className="text-sm font-medium text-gray-600">{metricName}</div>
      <div className="mt-1 text-2xl font-bold">{formatValue(value, unit)}</div>
      <div className="mt-1 flex items-center gap-2">
        <span className="text-xs font-semibold uppercase">{level}</span>
        {changePct !== null && (
          <span className={cn("text-xs", changePct > 0 ? "text-green-600" : "text-red-600")}>
            {changePct > 0 ? "+" : ""}{changePct.toFixed(1)}%
          </span>
        )}
      </div>
    </div>
  );
}
```

```typescript
// frontend/src/components/charts/MetricTrendChart.tsx
import { ResponsiveContainer, LineChart, Line, XAxis, YAxis, Tooltip, CartesianGrid } from "recharts";

interface MetricTrendChartProps {
  data: Array<{ period: string; value: number }>;
  unit: string;
  color?: string;
}

export function MetricTrendChart({ data, unit, color = "#3b82f6" }: MetricTrendChartProps) {
  return (
    <ResponsiveContainer width="100%" height={200}>
      <LineChart data={data} margin={{ top: 5, right: 5, bottom: 5, left: 5 }}>
        <CartesianGrid strokeDasharray="3 3" stroke="#f0f0f0" />
        <XAxis dataKey="period" tick={{ fontSize: 12 }} />
        <YAxis tick={{ fontSize: 12 }} tickFormatter={(v) => formatValue(v, unit)} />
        <Tooltip formatter={(v: number) => formatValue(v, unit)} />
        <Line type="monotone" dataKey="value" stroke={color} strokeWidth={2} dot={{ r: 3 }} />
      </LineChart>
    </ResponsiveContainer>
  );
}
```

**Testing:**
- Visual test: DoraGauge renders with correct color for each level (elite=green, low=red).
- Visual test: MetricTrendChart renders 12-week trend with data points.
- Component test: DoraGauge displays change percentage with correct sign (+/-).
- Component test: MetricTrendChart handles empty data gracefully (shows "No data" message).
- Integration test: Dashboard page fetches data from API and renders 4 DORA gauges + trend charts.

### Task 4.4: Data Source Configuration UI

**What:** Build the data source management page where users can connect GitHub/GitLab, configure sync settings, and view sync status.

**Design:**

```typescript
// frontend/src/pages/DataSources.tsx
interface DataSourceConfig {
  id: string;
  provider: "github" | "gitlab" | "jira" | "pagerduty";
  name: string;
  status: "active" | "paused" | "error";
  lastSyncAt: string | null;
  syncState: { records_synced: number; error: string | null };
}

export function DataSources() {
  const { data: sources } = useDataSources();
  return (
    <div>
      <PageHeader title="Data Sources" action={<AddSourceButton />} />
      <div className="grid gap-4 md:grid-cols-2">
        {sources?.map((ds) => (
          <DataSourceCard key={ds.id} source={ds} />
        ))}
      </div>
    </div>
  );
}
```

**Testing:**
- Component test: DataSources page renders cards for each configured source.
- Component test: "Connect GitHub" flow opens OAuth modal and creates data source on success.
- Component test: error status shows error message with retry button.
- Integration test: connecting a GitHub source triggers repository discovery and initial sync.

---

## Phase 5: Developer Surveys and Qualitative Signal

**Duration:** 3 weeks

**Depends on:** Phase 4

**Objective:** Implement the developer survey system aligned with DevEx/DX Core 4 framework dimensions. Surveys are delivered via Slack, responses are aggregated at team level (privacy-preserving), and dimension scores are fed into the metric pipeline. After this phase, teams can run periodic surveys and see qualitative signal alongside DORA metrics.

### Task 5.1: Survey Model and Template System

**What:** Create the survey data model with support for DevEx (feedback loops, cognitive load, flow state), SPACE, and custom framework dimensions. Build the template system with question types (Likert-5, Likert-7, NPS, free text).

**Design:**

```python
# backend/models/survey.py
from sqlalchemy import Column, String, ForeignKey, Date, Boolean, DateTime
from sqlalchemy.dialects.postgresql import UUID, JSONB
from backend.models.base import Base, TimestampMixin
import uuid

class Survey(Base, TimestampMixin):
    __tablename__ = "surveys"

    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    org_id = Column(UUID(as_uuid=True), ForeignKey("organizations.id"), nullable=False)
    team_id = Column(UUID(as_uuid=True), nullable=False)
    template_name = Column(String(255), nullable=False)
    framework = Column(String(30), nullable=False)  # devex, space, dx_core4, custom
    period_start = Column(Date, nullable=False)
    period_end = Column(Date, nullable=False)
    status = Column(String(20), nullable=False, default="draft")
    delivery_channel = Column(String(20), default="slack")
    questions = Column(JSONB, nullable=False)
    results = Column(JSONB, default={})  # team-aggregated scores only


class SurveyResponse(Base):
    __tablename__ = "survey_responses"

    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    survey_id = Column(UUID(as_uuid=True), ForeignKey("surveys.id"), nullable=False)
    user_id = Column(UUID(as_uuid=True), ForeignKey("users.id"), nullable=False)
    answers = Column(JSONB, nullable=False)
    submitted_at = Column(DateTime(timezone=True), nullable=False)
    is_anonymous = Column(Boolean, default=True)


# Default DevEx survey template
DEVEX_TEMPLATE = {
    "framework": "devex",
    "questions": [
        {
            "id": "fl1", "dimension": "feedback_loops",
            "text": "How satisfied are you with the speed of your CI/CD pipelines?",
            "type": "likert_5", "required": True,
        },
        {
            "id": "fl2", "dimension": "feedback_loops",
            "text": "How quickly can you get feedback on a code change from a colleague?",
            "type": "likert_5", "required": True,
        },
        {
            "id": "cl1", "dimension": "cognitive_load",
            "text": "How often do you feel overwhelmed by the complexity of your tasks?",
            "type": "likert_5", "required": True,
        },
        {
            "id": "cl2", "dimension": "cognitive_load",
            "text": "How easy is it to understand the codebase you work with?",
            "type": "likert_5", "required": True,
        },
        {
            "id": "fs1", "dimension": "flow_state",
            "text": "How often do you get uninterrupted focus time during your workday?",
            "type": "likert_5", "required": True,
        },
        {
            "id": "fs2", "dimension": "flow_state",
            "text": "How often do meetings or interruptions break your concentration?",
            "type": "likert_5", "required": True,
        },
        {
            "id": "open1", "dimension": "general",
            "text": "What is the biggest friction point in your daily workflow?",
            "type": "free_text", "required": False,
        },
    ],
}
```

**Testing:**
- Unit test: create survey from DevEx template, verify 7 questions with correct dimensions.
- Unit test: validate survey response against template — missing required answer raises validation error.
- API test: `POST /api/v1/surveys` creates a draft survey campaign for a team.
- API test: `POST /api/v1/surveys/{id}/responses` submits a response.
- Test: survey with `is_anonymous=True` does not expose user identity in aggregated results.

### Task 5.2: Privacy-Preserving Survey Aggregation

**What:** Implement the aggregation service that computes team-level dimension scores from individual responses without exposing individual data. Enforce minimum response thresholds (minimum 5 responses) before reporting scores.

**Design:**

```python
# backend/services/survey_aggregator.py
from statistics import mean, stdev

MINIMUM_RESPONSES_FOR_REPORTING = 5

class SurveyAggregator:
    async def aggregate(self, survey_id: str) -> dict:
        """Aggregate individual responses into team-level dimension scores.

        Privacy guarantees:
        - Never returns individual responses
        - Requires minimum 5 responses before reporting scores
        - Free-text responses are theme-extracted, not returned verbatim
        """
        responses = await self._get_responses(survey_id)
        survey = await self._get_survey(survey_id)

        if len(responses) < MINIMUM_RESPONSES_FOR_REPORTING:
            return {
                "response_rate": len(responses) / await self._team_size(survey.team_id),
                "total_responses": len(responses),
                "insufficient_data": True,
                "message": f"Minimum {MINIMUM_RESPONSES_FOR_REPORTING} responses required for team-level reporting",
            }

        dimension_scores = {}
        for question in survey.questions:
            dim = question["dimension"]
            if question["type"] == "free_text":
                continue
            values = [
                r.answers.get(question["id"])
                for r in responses
                if r.answers.get(question["id"]) is not None
            ]
            if values:
                if dim not in dimension_scores:
                    dimension_scores[dim] = {"values": [], "n": 0}
                dimension_scores[dim]["values"].extend(values)
                dimension_scores[dim]["n"] = len(set(r.id for r in responses))

        results = {}
        for dim, data in dimension_scores.items():
            vals = data["values"]
            results[dim] = {
                "avg": round(mean(vals), 2),
                "std_dev": round(stdev(vals), 2) if len(vals) > 1 else 0,
                "n": data["n"],
            }

        return {
            "response_rate": round(len(responses) / await self._team_size(survey.team_id), 2),
            "total_responses": len(responses),
            "dimension_scores": results,
        }
```

**Testing:**
- Unit test: 10 responses with Likert scores, verify correct dimension averages.
- Unit test: 3 responses (below minimum) returns `insufficient_data: True`, no scores.
- Unit test: verify free-text responses are never included in aggregated output.
- Unit test: verify individual user IDs never appear in aggregated results.
- Integration test: full survey lifecycle — create, deliver, collect 8 responses, aggregate, verify dimension scores written to metric_points.

### Task 5.3: Slack Survey Delivery

**What:** Implement Slack integration for survey delivery using Slack Block Kit interactive messages. Users respond directly in Slack without leaving their workflow.

**Design:**

```python
# backend/connectors/slack.py
import httpx

class SlackConnector:
    def __init__(self, bot_token: str):
        self.token = bot_token
        self._client = httpx.AsyncClient(
            base_url="https://slack.com/api",
            headers={"Authorization": f"Bearer {self.token}"},
        )

    async def deliver_survey(self, user_slack_id: str, survey_id: str, questions: list[dict]) -> bool:
        """Send a survey via Slack DM using Block Kit."""
        blocks = self._build_survey_blocks(survey_id, questions)
        resp = await self._client.post("/chat.postMessage", json={
            "channel": user_slack_id,
            "text": "Developer Experience Survey",
            "blocks": blocks,
        })
        return resp.json().get("ok", False)

    def _build_survey_blocks(self, survey_id: str, questions: list[dict]) -> list[dict]:
        blocks = [
            {"type": "header", "text": {"type": "plain_text", "text": "Developer Experience Check-in"}},
            {"type": "section", "text": {"type": "mrkdwn", "text": "Your responses are anonymous and aggregated at team level."}},
        ]
        for q in questions:
            if q["type"].startswith("likert"):
                scale = 5 if q["type"] == "likert_5" else 7
                blocks.append({
                    "type": "section",
                    "text": {"type": "mrkdwn", "text": q["text"]},
                    "accessory": {
                        "type": "static_select",
                        "action_id": f"survey_{survey_id}_{q['id']}",
                        "options": [
                            {"text": {"type": "plain_text", "text": str(i)}, "value": str(i)}
                            for i in range(1, scale + 1)
                        ],
                    },
                })
        return blocks

    async def send_notification(self, channel_id: str, text: str, blocks: list[dict] | None = None):
        """Send a notification or digest to a Slack channel."""
        await self._client.post("/chat.postMessage", json={
            "channel": channel_id,
            "text": text,
            "blocks": blocks or [],
        })
```

**Testing:**
- Unit test: `_build_survey_blocks` generates valid Slack Block Kit JSON for a 7-question DevEx survey.
- Unit test: Likert-5 question produces 5 options, Likert-7 produces 7 options.
- Integration test with mocked Slack API: `deliver_survey` sends DM and returns True on success.
- Test interaction handler: Slack action callback `survey_{id}_{question_id}` stores the response.
- Test: survey campaign with 12 team members triggers 12 Slack DMs.

### Task 5.4: Survey-to-Metric Correlation

**What:** After survey aggregation, feed dimension scores into the metric pipeline and compute correlation coefficients between survey scores and DORA metrics.

**Design:**

```python
# backend/services/correlation.py
from scipy.stats import pearsonr
from dataclasses import dataclass

@dataclass
class CorrelationResult:
    metric_a: str
    metric_b: str
    coefficient: float    # Pearson r: -1.0 to 1.0
    p_value: float
    sample_size: int
    significant: bool     # p_value < 0.05

class CorrelationService:
    async def compute_survey_metric_correlations(
        self, team_id: str, periods: int = 8
    ) -> list[CorrelationResult]:
        """Compute correlations between survey dimension scores and DORA metrics
        over the last N periods."""
        survey_metrics = ["devex_cognitive_load", "devex_flow_state", "devex_feedback_loops"]
        dora_metrics = ["dora_deployment_frequency", "dora_lead_time",
                        "dora_change_failure_rate", "dora_mttr"]

        results = []
        for survey_metric in survey_metrics:
            survey_values = await self._get_metric_series(team_id, survey_metric, periods)
            for dora_metric in dora_metrics:
                dora_values = await self._get_metric_series(team_id, dora_metric, periods)
                if len(survey_values) >= 4 and len(dora_values) >= 4:
                    aligned_survey, aligned_dora = self._align_series(survey_values, dora_values)
                    if len(aligned_survey) >= 4:
                        r, p = pearsonr(aligned_survey, aligned_dora)
                        results.append(CorrelationResult(
                            metric_a=survey_metric, metric_b=dora_metric,
                            coefficient=round(r, 4), p_value=round(p, 6),
                            sample_size=len(aligned_survey), significant=p < 0.05,
                        ))
        return results
```

**Testing:**
- Unit test: perfect positive correlation (r=1.0) when both series increase linearly.
- Unit test: perfect negative correlation (r=-1.0) when series move inversely.
- Unit test: fewer than 4 data points returns empty results (insufficient data).
- Integration test: insert 8 periods of survey scores and DORA metrics, verify correlations computed correctly.
- Test significance: random data produces p_value > 0.05 (not significant).

---

## Phase 6: Ambient Wellbeing Inference

**Duration:** 3 weeks

**Depends on:** Phase 4

**Objective:** Build the AI-powered ambient wellbeing inference system that derives team wellbeing signals from behavioral data without requiring surveys. After this phase, teams have a continuously updated wellbeing index derived from PR sentiment, review responsiveness, after-hours patterns, and context-switching frequency.

### Task 6.1: PR Comment Sentiment Analysis

**What:** Implement sentiment analysis of PR review comments using a transformer-based model (VADER for speed, with optional upgrade to a fine-tuned model). Store sentiment scores at PR level without author attribution.

**Design:**

```python
# backend/services/sentiment.py
from dataclasses import dataclass
from vaderSentiment.vaderSentiment import SentimentIntensityAnalyzer

@dataclass
class SentimentResult:
    score: float           # -1.0 to 1.0 (compound score)
    label: str             # positive, neutral, negative, frustrated
    confidence: float

class SentimentAnalyzer:
    def __init__(self):
        self.analyzer = SentimentIntensityAnalyzer()
        # Code review-specific lexicon adjustments
        self.analyzer.lexicon.update({
            "nit": -0.5, "nitpick": -0.5,
            "lgtm": 2.0, "LGTM": 2.0,
            "ship it": 2.0, "looks good": 1.5,
            "blocker": -1.5, "blocking": -1.0,
            "hack": -0.8, "hacky": -1.0,
            "elegant": 1.5, "clean": 1.0,
            "confusing": -1.0, "unclear": -0.8,
        })

    def analyze(self, text: str) -> SentimentResult:
        scores = self.analyzer.polarity_scores(text)
        compound = scores["compound"]

        if compound >= 0.3:
            label = "positive"
        elif compound <= -0.5:
            label = "frustrated"
        elif compound <= -0.2:
            label = "negative"
        else:
            label = "neutral"

        return SentimentResult(
            score=compound,
            label=label,
            confidence=abs(compound),
        )

    async def analyze_pr_comments(self, pr_id: str, comments: list[str]) -> list[SentimentResult]:
        """Analyze all comments on a PR. No author attribution stored."""
        return [self.analyze(comment) for comment in comments if comment.strip()]
```

```python
# Store sentiment as time-series points (no author)
async def store_sentiment_points(session, org_id, team_id, repo_id, pr_external_id, results, occurred_at):
    for i, result in enumerate(results):
        await session.execute(
            insert(SentimentPoint).values(
                time=occurred_at,
                org_id=org_id,
                team_id=team_id,
                repository_id=repo_id,
                pr_external_id=pr_external_id,
                comment_index=i,
                sentiment_score=result.score,
                sentiment_label=result.label,
                confidence=result.confidence,
            )
        )
```

**Testing:**
- Unit test: "LGTM, looks great!" returns positive sentiment (score > 0.3).
- Unit test: "This is completely wrong and needs to be rewritten" returns frustrated (score < -0.5).
- Unit test: "Can you rename this variable?" returns neutral.
- Unit test: code-review-specific lexicon works: "This is a bit hacky" returns negative.
- Test privacy: `analyze_pr_comments` output contains no author information.
- Integration test: ingest PR with 5 comments, store sentiment points, verify aggregation at team level.

### Task 6.2: Wellbeing Signal Computation

**What:** Build the composite wellbeing index from five ambient signals: PR sentiment, review responsiveness, after-hours commit ratio, context-switching frequency, and rework ratio.

**Design:**

```python
# backend/services/wellbeing.py
from dataclasses import dataclass

@dataclass
class WellbeingSignals:
    pr_sentiment_avg: float              # -1.0 to 1.0
    review_responsiveness_hours: float   # median hours to first review
    after_hours_commit_ratio: float      # ratio of commits outside business hours
    context_switch_frequency: float      # avg repo switches per developer per day
    rework_ratio: float                  # ratio of revert/fix commits

@dataclass
class WellbeingResult:
    signals: WellbeingSignals
    wellbeing_index: float               # 0-100 composite score
    trend: str                           # improving, stable, declining
    confidence: float                    # 0.0-1.0

class WellbeingService:
    # Weights for composite index (sum to 1.0)
    WEIGHTS = {
        "sentiment": 0.25,
        "responsiveness": 0.20,
        "after_hours": 0.25,
        "context_switching": 0.15,
        "rework": 0.15,
    }

    # Normalization ranges (maps raw signal to 0-100)
    NORMALIZERS = {
        "sentiment":         lambda v: max(0, min(100, (v + 1.0) * 50)),      # -1..1 -> 0..100
        "responsiveness":    lambda v: max(0, min(100, 100 - (v / 24) * 100)), # 0..24h -> 100..0
        "after_hours":       lambda v: max(0, min(100, (1.0 - v) * 100)),      # 0..1 -> 100..0
        "context_switching": lambda v: max(0, min(100, 100 - (v / 10) * 100)), # 0..10 -> 100..0
        "rework":            lambda v: max(0, min(100, (1.0 - v) * 100)),      # 0..1 -> 100..0
    }

    def compute_index(self, signals: WellbeingSignals) -> float:
        """Compute composite wellbeing index (0-100)."""
        normalized = {
            "sentiment": self.NORMALIZERS["sentiment"](signals.pr_sentiment_avg),
            "responsiveness": self.NORMALIZERS["responsiveness"](signals.review_responsiveness_hours),
            "after_hours": self.NORMALIZERS["after_hours"](signals.after_hours_commit_ratio),
            "context_switching": self.NORMALIZERS["context_switching"](signals.context_switch_frequency),
            "rework": self.NORMALIZERS["rework"](signals.rework_ratio),
        }
        return sum(normalized[k] * self.WEIGHTS[k] for k in self.WEIGHTS)

    def compute_trend(self, current_index: float, previous_index: float | None) -> str:
        if previous_index is None:
            return "stable"
        delta = current_index - previous_index
        if delta > 5:
            return "improving"
        if delta < -5:
            return "declining"
        return "stable"
```

**Testing:**
- Unit test: all signals at ideal values produce wellbeing index near 100.
- Unit test: all signals at worst values produce wellbeing index near 0.
- Unit test: high after-hours ratio (0.4) significantly reduces index.
- Unit test: trend detection: index dropped from 80 to 70 = "declining".
- Unit test: trend detection: index changed from 75 to 77 = "stable" (within threshold).
- Integration test: compute wellbeing for a team from actual engineering events and sentiment points.

### Task 6.3: Wellbeing Dashboard and TimescaleDB Pipeline

**What:** Create the Celery task that periodically computes wellbeing signals and writes them to metric_points. Build the wellbeing dashboard frontend component with a radar chart showing all five signal dimensions.

**Design:**

```sql
-- Hypertable for sentiment points
CREATE TABLE sentiment_points (
    time            TIMESTAMPTZ NOT NULL,
    org_id          UUID NOT NULL,
    team_id         UUID NOT NULL,
    repository_id   UUID,
    pr_external_id  VARCHAR(255),
    comment_index   INTEGER,
    sentiment_score DOUBLE PRECISION NOT NULL,
    sentiment_label VARCHAR(20),
    confidence      DOUBLE PRECISION
);

SELECT create_hypertable('sentiment_points', 'time',
    chunk_time_interval => INTERVAL '1 month');

-- Continuous aggregate: daily sentiment rollup
CREATE MATERIALIZED VIEW sentiment_daily
WITH (timescaledb.continuous) AS
SELECT time_bucket('1 day', time) AS bucket,
       org_id, team_id,
       AVG(sentiment_score) AS avg_sentiment,
       COUNT(*) FILTER (WHERE sentiment_label = 'frustrated') AS frustrated_count,
       COUNT(*) AS total_count
FROM sentiment_points
GROUP BY bucket, org_id, team_id
WITH NO DATA;

SELECT add_continuous_aggregate_policy('sentiment_daily',
    start_offset => INTERVAL '3 days',
    end_offset   => INTERVAL '1 day',
    schedule_interval => INTERVAL '1 day');
```

```typescript
// frontend/src/components/charts/WellbeingRadar.tsx
import { ResponsiveContainer, RadarChart, PolarGrid, PolarAngleAxis, Radar } from "recharts";

interface WellbeingRadarProps {
  signals: {
    sentiment: number;       // 0-100 normalized
    responsiveness: number;
    after_hours: number;
    context_switching: number;
    rework: number;
  };
  previousSignals?: typeof signals;
}

export function WellbeingRadar({ signals, previousSignals }: WellbeingRadarProps) {
  const data = [
    { dimension: "Sentiment", current: signals.sentiment, previous: previousSignals?.sentiment },
    { dimension: "Responsiveness", current: signals.responsiveness, previous: previousSignals?.responsiveness },
    { dimension: "Work-Life", current: signals.after_hours, previous: previousSignals?.after_hours },
    { dimension: "Focus", current: signals.context_switching, previous: previousSignals?.context_switching },
    { dimension: "Code Quality", current: signals.rework, previous: previousSignals?.rework },
  ];

  return (
    <ResponsiveContainer width="100%" height={300}>
      <RadarChart data={data}>
        <PolarGrid />
        <PolarAngleAxis dataKey="dimension" tick={{ fontSize: 12 }} />
        <Radar name="Current" dataKey="current" stroke="#3b82f6" fill="#3b82f6" fillOpacity={0.3} />
        {previousSignals && (
          <Radar name="Previous" dataKey="previous" stroke="#94a3b8" fill="none" strokeDasharray="5 5" />
        )}
      </RadarChart>
    </ResponsiveContainer>
  );
}
```

**Testing:**
- Integration test: run wellbeing computation task, verify 6 metric_points created (5 signals + composite index).
- Component test: WellbeingRadar renders 5-dimension radar chart with correct labels.
- Component test: previous-period overlay renders as dashed line.
- API test: `GET /api/v1/wellbeing/{team_id}` returns current signals + trend.
- Test privacy: wellbeing API never returns individual developer data.

---

## Phase 7: AI-Generated Causal Narration

**Duration:** 3 weeks

**Depends on:** Phases 3, 5, 6

**Objective:** Build the LLM-powered insight generation system that explains metric changes with causal narration. After this phase, engineering managers receive weekly AI-generated team health summaries that explain why DORA metrics changed and recommend specific actions.

### Task 7.1: Insight Generation Service

**What:** Build the service that collects contributing signals (metric changes, PR patterns, CI data, survey changes) and generates LLM-powered causal narratives.

**Design:**

```python
# backend/services/insight_generator.py
from anthropic import AsyncAnthropic
from dataclasses import dataclass

@dataclass
class ContributingSignal:
    signal: str
    current_value: float
    previous_value: float
    change_pct: float
    unit: str

@dataclass
class Insight:
    insight_type: str           # weekly_summary, dora_degradation, wellbeing_alert
    severity: str               # info, warning, critical
    title: str
    narrative: str
    contributing_signals: list[ContributingSignal]
    recommended_actions: list[str]
    llm_model: str
    llm_confidence: float

class InsightGenerator:
    def __init__(self, api_key: str):
        self.client = AsyncAnthropic(api_key=api_key)

    async def generate_weekly_summary(
        self, team_id: str, team_name: str,
        dora_current: dict, dora_previous: dict,
        wellbeing_current: dict, wellbeing_previous: dict,
        pr_analytics: dict, survey_scores: dict | None,
    ) -> Insight:
        signals = self._compute_contributing_signals(
            dora_current, dora_previous, wellbeing_current, wellbeing_previous, pr_analytics,
        )
        significant_changes = [s for s in signals if abs(s.change_pct) > 10]

        prompt = self._build_prompt(team_name, significant_changes, survey_scores)

        response = await self.client.messages.create(
            model="claude-sonnet-4-20250514",
            max_tokens=1500,
            system="You are a developer experience analyst. Generate concise, actionable weekly health summaries for engineering teams. Focus on WHY metrics changed, not just WHAT changed. Recommend specific, actionable interventions. Never reference individual developers by name. Keep the tone supportive, not punitive.",
            messages=[{"role": "user", "content": prompt}],
        )

        narrative = response.content[0].text
        title = self._extract_title(narrative)
        actions = self._extract_actions(narrative)
        severity = self._classify_severity(significant_changes)

        return Insight(
            insight_type="weekly_summary",
            severity=severity,
            title=title,
            narrative=narrative,
            contributing_signals=significant_changes,
            recommended_actions=actions,
            llm_model=response.model,
            llm_confidence=0.85,
        )

    def _build_prompt(self, team_name: str, signals: list[ContributingSignal], survey_scores: dict | None) -> str:
        signal_text = "\n".join([
            f"- {s.signal}: {s.previous_value}{s.unit} -> {s.current_value}{s.unit} ({s.change_pct:+.1f}%)"
            for s in signals
        ])
        survey_text = ""
        if survey_scores:
            survey_text = "\n\nLatest survey dimension scores:\n" + "\n".join([
                f"- {dim}: {score['avg']}/5.0 (previous: {score.get('previous', 'N/A')})"
                for dim, score in survey_scores.items()
            ])

        return f"""Generate a weekly health summary for team "{team_name}".

Significant metric changes this week:
{signal_text}
{survey_text}

Format your response as:
1. A one-sentence headline summarizing the most important change
2. A 2-3 sentence explanation of WHY the change likely occurred, connecting the signals
3. 2-3 specific, actionable recommendations

Do not mention individual developer names. Aggregate to team level only."""

    def _classify_severity(self, signals: list[ContributingSignal]) -> str:
        max_degradation = max(
            (abs(s.change_pct) for s in signals
             if s.change_pct > 0 and s.signal in ["dora_lead_time", "dora_change_failure_rate", "dora_mttr"]),
            default=0,
        )
        if max_degradation > 50:
            return "critical"
        if max_degradation > 25:
            return "warning"
        return "info"
```

**Testing:**
- Unit test: `_compute_contributing_signals` identifies signals with >10% change.
- Unit test: `_classify_severity` returns "critical" when lead time increased 60%.
- Unit test: `_classify_severity` returns "info" when all changes are <25%.
- Unit test: `_build_prompt` includes team name, signal changes, and survey scores.
- Integration test with mocked LLM: generate weekly summary, verify Insight dataclass fields.
- Test privacy: prompt never contains individual developer names or emails.
- Test: narrative references specific signals (e.g., "PR size grew 40%") from contributing_signals.

### Task 7.2: Insight Storage and API

**What:** Store generated insights in the database and expose them via REST API with filtering by type, severity, and acknowledgment status.

**Design:**

```python
# backend/models/insight.py
from sqlalchemy import Column, String, Date, Boolean, DateTime, Text, ForeignKey
from sqlalchemy.dialects.postgresql import UUID, JSONB, ARRAY
from backend.models.base import Base
import uuid

class Insight(Base):
    __tablename__ = "insights"

    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    org_id = Column(UUID(as_uuid=True), ForeignKey("organizations.id"), nullable=False)
    team_id = Column(UUID(as_uuid=True), nullable=False)
    period_start = Column(Date, nullable=False)
    period_end = Column(Date, nullable=False)
    insight_type = Column(String(50), nullable=False)
    severity = Column(String(20))
    title = Column(String(500))
    narrative = Column(Text)
    contributing_signals = Column(JSONB)
    recommended_actions = Column(ARRAY(Text))
    is_acknowledged = Column(Boolean, default=False)
    acknowledged_by = Column(UUID(as_uuid=True), ForeignKey("users.id"), nullable=True)
    acknowledged_at = Column(DateTime(timezone=True), nullable=True)
    llm_model = Column(String(100))
    llm_confidence = Column(String(10))
    created_at = Column(DateTime(timezone=True), nullable=False)
```

```python
# backend/api/v1/insights.py
from fastapi import APIRouter, Depends, Query

router = APIRouter(prefix="/insights", tags=["insights"])

@router.get("/{team_id}")
async def list_insights(
    team_id: str,
    insight_type: str | None = Query(None),
    severity: str | None = Query(None),
    acknowledged: bool | None = Query(None),
    limit: int = Query(20, le=100),
    session=Depends(get_session),
    user=Depends(require_member),
):
    """List AI-generated insights for a team with optional filtering."""
    ...

@router.post("/{insight_id}/acknowledge")
async def acknowledge_insight(
    insight_id: str,
    session=Depends(get_session),
    user=Depends(require_manager),
):
    """Mark an insight as acknowledged by a manager."""
    ...
```

**Testing:**
- API test: `GET /api/v1/insights/{team_id}` returns paginated insights.
- API test: filter by `severity=critical` returns only critical insights.
- API test: `POST /api/v1/insights/{id}/acknowledge` sets acknowledged_by and acknowledged_at.
- Test authorization: only managers can acknowledge insights.
- Test: insights are returned in reverse chronological order.

### Task 7.3: Scheduled Insight Generation and Notifications

**What:** Build the Celery Beat task that generates weekly insights for all active teams and sends notifications via Slack.

**Design:**

```python
# backend/tasks/insights.py
from celery import shared_task

@shared_task
async def generate_weekly_insights():
    """Run weekly for all active teams: compute metrics, generate insights, notify."""
    async with get_db_session() as session:
        teams = await get_all_active_teams(session)

        for team in teams:
            try:
                dora_current = await dora_service.compute(team.id, this_week_start, this_week_end)
                dora_previous = await dora_service.compute(team.id, last_week_start, last_week_end)
                wellbeing_current = await wellbeing_service.compute(team.id, this_week_start, this_week_end)
                wellbeing_previous = await wellbeing_service.compute(team.id, last_week_start, last_week_end)
                pr_analytics = await pr_service.compute(team.id, this_week_start, this_week_end)
                survey_scores = await survey_service.get_latest_scores(team.id)

                insight = await insight_generator.generate_weekly_summary(
                    team_id=str(team.id),
                    team_name=team.name,
                    dora_current=dora_current.__dict__,
                    dora_previous=dora_previous.__dict__,
                    wellbeing_current=wellbeing_current.__dict__,
                    wellbeing_previous=wellbeing_previous.__dict__,
                    pr_analytics=pr_analytics.__dict__,
                    survey_scores=survey_scores,
                )

                # Store insight
                await session.execute(insert(InsightModel).values(...))

                # Notify via Slack
                notification_config = await get_notification_config(team.id)
                if notification_config:
                    await slack.send_notification(
                        channel_id=notification_config["slack_channel"],
                        text=f"Weekly Health Summary for {team.name}",
                        blocks=build_insight_slack_blocks(insight),
                    )
            except Exception as e:
                logger.error(f"Failed to generate insight for team {team.id}: {e}")
                continue

        await session.commit()
```

**Testing:**
- Integration test: trigger `generate_weekly_insights` with 3 teams, verify 3 insights stored.
- Test: team with no engineering events in the period gets an "info" severity insight (not skipped).
- Test: Slack notification includes insight title, severity badge, and top 3 recommended actions.
- Test error isolation: failure on team 2 does not prevent team 3 from being processed.
- Test: Celery Beat schedule registers the task for Monday 9:00 AM UTC.

---

## Phase 8: AI-Code Contribution Tracking

**Duration:** 2 weeks

**Depends on:** Phase 3

**Objective:** Implement detection of AI-generated code (Copilot, Cursor, CodeWhisperer) in commits and PRs. Correlate AI code contribution rates with DORA stability metrics. After this phase, teams can see what percentage of their code is AI-generated and whether it affects deployment stability.

### Task 8.1: AI Code Detection Heuristics

**What:** Build a heuristic-based AI code detection system that identifies AI-generated code from commit metadata, PR patterns, and code style signatures.

**Design:**

```python
# backend/services/ai_code.py
from dataclasses import dataclass
import re

@dataclass
class AICodeAssessment:
    ai_generated_pct: float             # 0-100
    ai_tool_detected: str | None        # copilot, cursor, codewhisperer, unknown
    confidence: float                   # 0.0-1.0
    signals: list[str]                  # which heuristics fired

class AICodeDetector:
    # Known AI tool commit message patterns
    AI_COMMIT_PATTERNS = [
        (r"🤖.*generated", "copilot"),
        (r"Co-authored-by:.*\[bot\]", "copilot"),
        (r"Generated by.*Copilot", "copilot"),
        (r"Cursor generated", "cursor"),
        (r"Generated by.*Cursor", "cursor"),
        (r"ai-generated", "unknown"),
    ]

    # PR description patterns
    AI_PR_PATTERNS = [
        (r"Generated (with|by|using) (GitHub )?Copilot", "copilot"),
        (r"Generated (with|by|using) Cursor", "cursor"),
        (r"AI-assisted", "unknown"),
    ]

    def assess_commit(self, message: str, diff_stats: dict) -> AICodeAssessment:
        """Assess whether a commit contains AI-generated code."""
        signals = []
        tool = None

        # Check commit message patterns
        for pattern, detected_tool in self.AI_COMMIT_PATTERNS:
            if re.search(pattern, message, re.IGNORECASE):
                signals.append(f"commit_message_match:{pattern}")
                tool = detected_tool

        # Heuristic: very large single-file additions with no deletions
        if diff_stats.get("additions", 0) > 200 and diff_stats.get("deletions", 0) == 0:
            if diff_stats.get("files_changed", 0) == 1:
                signals.append("large_single_file_addition")

        ai_pct = min(100, len(signals) * 40) if signals else 0
        confidence = min(1.0, len(signals) * 0.3)

        return AICodeAssessment(
            ai_generated_pct=ai_pct,
            ai_tool_detected=tool,
            confidence=confidence,
            signals=signals,
        )

    async def assess_team_period(
        self, team_id: str, period_start, period_end, session
    ) -> dict:
        """Compute team-level AI code contribution stats for a period."""
        events = await get_pr_events(session, team_id, period_start, period_end)
        total_additions = sum(e.details.get("additions", 0) for e in events)
        ai_additions = sum(
            e.details.get("additions", 0) for e in events
            if e.details.get("ai_generated_pct", 0) > 50
        )
        ai_pct = (ai_additions / total_additions * 100) if total_additions > 0 else 0

        return {
            "total_lines_added": total_additions,
            "ai_generated_lines": ai_additions,
            "ai_generated_pct": round(ai_pct, 1),
            "ai_pr_count": sum(1 for e in events if e.details.get("ai_generated_pct", 0) > 50),
            "human_pr_count": sum(1 for e in events if e.details.get("ai_generated_pct", 0) <= 50),
        }
```

**Testing:**
- Unit test: commit with "Co-authored-by: copilot[bot]" detects copilot.
- Unit test: commit with "Generated by Cursor" detects cursor.
- Unit test: commit with no AI signals returns 0% AI-generated.
- Unit test: large single-file addition (300 lines, 0 deletions, 1 file) flags heuristic.
- Integration test: team with 10 PRs (3 AI-flagged), verify `ai_generated_pct` is approximately 30%.

### Task 8.2: AI Code Stability Correlation

**What:** Correlate AI-code contribution rates with DORA change failure rate and compute comparative metrics (AI vs. human code failure rates).

**Design:**

```python
# Extension to backend/services/ai_code.py

class AIStabilityCorrelator:
    async def compute(self, team_id: str, periods: int = 12, session=None) -> dict:
        """Compute AI code stability correlation over N periods."""
        ai_pct_series = []
        cfr_series = []

        for period_start, period_end in generate_weekly_periods(periods):
            ai_stats = await ai_detector.assess_team_period(team_id, period_start, period_end, session)
            dora = await dora_service.compute(team_id, period_start, period_end)
            ai_pct_series.append(ai_stats["ai_generated_pct"])
            cfr_series.append(dora.change_failure_rate)

        if len(ai_pct_series) >= 4:
            r, p = pearsonr(ai_pct_series, cfr_series)
        else:
            r, p = 0, 1.0

        return {
            "correlation_coefficient": round(r, 4),
            "p_value": round(p, 6),
            "significant": p < 0.05,
            "periods_analyzed": periods,
            "avg_ai_pct": round(sum(ai_pct_series) / len(ai_pct_series), 1),
            "avg_cfr": round(sum(cfr_series) / len(cfr_series), 4),
        }
```

**Testing:**
- Unit test: team with increasing AI code and increasing failure rate shows positive correlation.
- Unit test: team with stable AI code and stable failure rate shows no correlation.
- Integration test: compute stability correlation for a team with 12 weeks of data.
- API test: `GET /api/v1/metrics/ai-code/{team_id}` returns AI code stats and DORA correlation.

---

## Phase 9: GitLab, Jira, and PagerDuty Connectors

**Duration:** 3 weeks

**Depends on:** Phase 2

**Objective:** Extend the data ingestion layer with GitLab (VCS + CI/CD), Jira (issue tracking for lead time), and PagerDuty (incident management for MTTR) connectors. After this phase, teams using GitLab + Jira + PagerDuty have full DORA metric coverage.

### Task 9.1: GitLab Connector

**What:** Implement the GitLab connector supporting repository discovery, merge request ingestion, pipeline/deployment events, and webhook parsing.

**Design:**

```python
# backend/connectors/gitlab.py
class GitLabConnector(BaseConnector):
    def __init__(self, config: dict):
        self.token = config["access_token"]
        self.base_url = config.get("base_url", "https://gitlab.com/api/v4")
        self._client = httpx.AsyncClient(
            base_url=self.base_url,
            headers={"PRIVATE-TOKEN": self.token},
        )

    async def validate_connection(self) -> bool:
        resp = await self._client.get("/user")
        return resp.status_code == 200

    async def discover_repositories(self) -> list[dict]:
        projects = []
        page = 1
        while True:
            resp = await self._client.get("/projects", params={
                "membership": True, "per_page": 100, "page": page,
            })
            data = resp.json()
            if not data:
                break
            projects.extend([{
                "external_id": str(p["id"]),
                "name": p["name"],
                "full_name": p["path_with_namespace"],
                "default_branch": p.get("default_branch", "main"),
                "url": p.get("web_url"),
            } for p in data])
            page += 1
        return projects

    async def fetch_events(self, project_id: str, since, until) -> AsyncIterator[RawEvent]:
        # Fetch merged MRs
        async for mr in self._fetch_merge_requests(project_id, since, until):
            yield mr
        # Fetch pipeline/deployment events
        async for pipeline in self._fetch_pipelines(project_id, since, until):
            yield pipeline

    async def parse_webhook(self, headers: dict, body: bytes) -> list[RawEvent]:
        import json
        payload = json.loads(body)
        event_type = payload.get("object_kind", "")
        events = []
        if event_type == "merge_request" and payload.get("object_attributes", {}).get("action") == "merge":
            mr = payload["object_attributes"]
            events.append(RawEvent(
                event_type="pr_merged",
                external_id=str(mr["iid"]),
                occurred_at=datetime.fromisoformat(mr["merged_at"]),
                repository_id=str(payload["project"]["id"]),
                status="merged",
                duration_sec=None,
                details={"number": mr["iid"], "title": mr["title"]},
            ))
        return events
```

**Testing:**
- Unit tests with mocked responses: validate connection, discover projects, fetch MRs.
- Test MR-to-PR event mapping: GitLab merge request maps to standardized `pr_merged` event.
- Test pipeline-to-deployment mapping: production pipeline maps to `deployment_succeeded`.
- Test webhook parsing: `merge_request` hook with `action=merge` produces correct event.
- Integration test: full sync of a GitLab project with recorded responses.

### Task 9.2: Jira Connector

**What:** Implement the Jira connector for issue tracking, enabling lead time computation from issue creation to deployment.

**Design:**

```python
# backend/connectors/jira.py
class JiraConnector(BaseConnector):
    def __init__(self, config: dict):
        self.base_url = config["base_url"]  # e.g., https://company.atlassian.net
        self.email = config["email"]
        self.api_token = config["api_token"]
        self._client = httpx.AsyncClient(
            base_url=f"{self.base_url}/rest/api/3",
            auth=(self.email, self.api_token),
        )

    async def fetch_events(self, project_key: str, since, until) -> AsyncIterator[RawEvent]:
        jql = f'project = "{project_key}" AND updated >= "{since.strftime("%Y-%m-%d")}" ORDER BY updated ASC'
        start_at = 0
        while True:
            resp = await self._client.get("/search", params={
                "jql": jql, "startAt": start_at, "maxResults": 50,
                "fields": "summary,status,assignee,created,resolutiondate,issuetype,priority,customfield_10016",
            })
            data = resp.json()
            for issue in data["issues"]:
                fields = issue["fields"]
                yield RawEvent(
                    event_type="issue_updated",
                    external_id=issue["key"],
                    occurred_at=datetime.fromisoformat(fields["updated"]),
                    repository_id=None,
                    status=fields["status"]["name"],
                    duration_sec=None,
                    details={
                        "key": issue["key"],
                        "summary": fields["summary"],
                        "type": fields["issuetype"]["name"],
                        "priority": fields.get("priority", {}).get("name"),
                        "created": fields["created"],
                        "resolved": fields.get("resolutiondate"),
                        "story_points": fields.get("customfield_10016"),
                    },
                )
            if start_at + 50 >= data["total"]:
                break
            start_at += 50
```

**Testing:**
- Unit test with mocked Jira API: fetch issues from a project, verify event mapping.
- Test JQL construction: date range filter produces correct JQL.
- Test pagination: 120 issues across 3 pages all returned.
- Integration test: compute issue lead time (created_at to resolved_at).

### Task 9.3: PagerDuty Connector

**What:** Implement the PagerDuty connector for incident management, enabling MTTR computation.

**Design:**

```python
# backend/connectors/pagerduty.py
class PagerDutyConnector(BaseConnector):
    def __init__(self, config: dict):
        self.api_key = config["api_key"]
        self._client = httpx.AsyncClient(
            base_url="https://api.pagerduty.com",
            headers={"Authorization": f"Token token={self.api_key}", "Content-Type": "application/json"},
        )

    async def fetch_events(self, service_id: str, since, until) -> AsyncIterator[RawEvent]:
        offset = 0
        while True:
            resp = await self._client.get("/incidents", params={
                "service_ids[]": service_id,
                "since": since.isoformat(),
                "until": until.isoformat(),
                "offset": offset, "limit": 100,
                "sort_by": "created_at:asc",
            })
            data = resp.json()
            for incident in data["incidents"]:
                yield RawEvent(
                    event_type="incident_resolved" if incident["status"] == "resolved" else "incident_triggered",
                    external_id=incident["id"],
                    occurred_at=datetime.fromisoformat(incident["created_at"]),
                    repository_id=None,
                    status=incident["status"],
                    duration_sec=self._compute_tttr(incident) if incident["status"] == "resolved" else None,
                    details={
                        "title": incident["title"],
                        "severity": incident.get("urgency", "high"),
                        "acknowledged_at": incident.get("last_status_change_on"),
                        "resolved_at": incident.get("resolved_at") or incident.get("last_status_change_on"),
                        "time_to_recover_sec": self._compute_tttr(incident),
                    },
                )
            if not data.get("more"):
                break
            offset += 100
```

**Testing:**
- Unit test: resolved incident with 30-minute duration produces correct `time_to_recover_sec`.
- Unit test: triggered (unresolved) incident produces `incident_triggered` event type.
- Test pagination: 250 incidents across 3 pages all returned.
- Integration test: compute MTTR from PagerDuty incident events.

---

## Phase 10: Notification System and Engineering Agreements

**Duration:** 2 weeks

**Depends on:** Phases 5, 7

**Objective:** Build the configurable notification system for metric threshold alerts and weekly digests. Implement engineering agreements (team-set norms with automated compliance tracking). After this phase, teams receive Slack alerts when metrics cross thresholds and can set their own engineering norms.

### Task 10.1: Notification Configuration and Delivery

**What:** Build the notification rules engine that triggers Slack/email alerts based on metric thresholds and delivers weekly team digests.

**Design:**

```python
# backend/models/notification.py
class NotificationConfig(Base, TimestampMixin):
    __tablename__ = "notification_configs"

    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    org_id = Column(UUID(as_uuid=True), ForeignKey("organizations.id"), nullable=False)
    team_id = Column(UUID(as_uuid=True), nullable=True)
    is_active = Column(Boolean, default=True)
    config = Column(JSONB, nullable=False)
    # config structure:
    # {
    #   "rules": [
    #     {"metric": "dora_lead_time", "condition": "above", "threshold": 604800, "channels": [...]},
    #     {"type": "weekly_digest", "day": "monday", "time": "09:00", "channels": [...]}
    #   ]
    # }
```

```python
# backend/tasks/notifications.py
@shared_task
async def evaluate_notification_rules():
    """Run after each metric computation cycle. Check all active rules."""
    async with get_db_session() as session:
        configs = await get_active_configs(session)
        for config in configs:
            for rule in config.config.get("rules", []):
                if rule.get("type") == "weekly_digest":
                    continue  # handled by separate scheduled task
                metric_name = rule["metric"]
                condition = rule["condition"]
                threshold = rule["threshold"]
                team_id = config.team_id

                current_value = await get_latest_metric(session, team_id, metric_name)
                if should_trigger(current_value, condition, threshold):
                    for channel in rule["channels"]:
                        await send_alert(channel, metric_name, current_value, threshold, team_id)
```

**Testing:**
- Unit test: `should_trigger` returns True when lead_time=700000 with condition="above", threshold=604800.
- Unit test: `should_trigger` returns False when deployment_frequency=2.0 with condition="below", threshold=1.0.
- Integration test: insert metric point above threshold, run evaluate_notification_rules, verify Slack message sent.
- Test: weekly digest task generates summary and sends to configured channel on Monday 9:00.
- API test: CRUD endpoints for notification configuration.

### Task 10.2: Engineering Agreements

**What:** Implement team-set engineering norms (e.g., max PR size, review SLA, meeting load) with automated compliance tracking. Inspired by Swarmia's "engineering agreements" feature.

**Design:**

```python
# backend/services/agreements.py
from dataclasses import dataclass

@dataclass
class Agreement:
    metric_name: str
    target_value: float
    condition: str          # below, above
    unit: str
    description: str

@dataclass
class AgreementCompliance:
    agreement: Agreement
    actual_value: float
    compliant: bool
    delta_pct: float

class AgreementsService:
    DEFAULT_AGREEMENTS = [
        Agreement("pr_size_avg_lines", 400, "below", "lines", "Average PR size under 400 lines"),
        Agreement("review_wait_hours_p50", 4, "below", "hours", "Median review wait under 4 hours"),
        Agreement("meeting_hours_weekly", 10, "below", "hours", "Less than 10 hours of meetings per week"),
    ]

    async def evaluate(self, team_id: str, period_start, period_end) -> list[AgreementCompliance]:
        team = await self._get_team(team_id)
        agreements = team.config.get("agreements", self.DEFAULT_AGREEMENTS)
        results = []
        for agreement in agreements:
            actual = await self._get_metric_value(team_id, agreement.metric_name, period_start, period_end)
            if agreement.condition == "below":
                compliant = actual <= agreement.target_value
            else:
                compliant = actual >= agreement.target_value
            delta_pct = ((actual - agreement.target_value) / agreement.target_value) * 100 if agreement.target_value else 0
            results.append(AgreementCompliance(
                agreement=agreement, actual_value=actual, compliant=compliant, delta_pct=round(delta_pct, 1),
            ))
        return results
```

**Testing:**
- Unit test: PR size of 350 with target 400 is compliant.
- Unit test: PR size of 520 with target 400 is non-compliant with delta_pct=30%.
- API test: `GET /api/v1/teams/{id}/agreements` returns compliance status for all agreements.
- API test: `PUT /api/v1/teams/{id}/agreements` updates team agreements (manager only).
- Integration test: evaluate agreements against real metric data.

---

## Phase 11: Pipeline Observability (OpenTelemetry)

**Duration:** 2 weeks

**Depends on:** Phase 2

**Objective:** Add CI/CD pipeline observability using the OpenTelemetry span model. After this phase, teams can drill into pipeline performance, identify slow stages, and track CI flakiness as a contributing signal for DORA and wellbeing analysis.

### Task 11.1: Pipeline Span Ingestion

**What:** Create the pipeline_spans hypertable and build ingestion from GitHub Actions and GitLab CI pipeline data.

**Design:**

```sql
CREATE TABLE pipeline_spans (
    time            TIMESTAMPTZ NOT NULL,
    org_id          UUID NOT NULL,
    repository_id   UUID,
    trace_id        VARCHAR(32) NOT NULL,
    span_id         VARCHAR(16) NOT NULL,
    parent_span_id  VARCHAR(16),
    span_name       VARCHAR(255) NOT NULL,
    span_kind       VARCHAR(20),
    status          VARCHAR(20) NOT NULL,
    duration_ms     DOUBLE PRECISION,
    attributes      JSONB DEFAULT '{}'
);

SELECT create_hypertable('pipeline_spans', 'time',
    chunk_time_interval => INTERVAL '1 week');

ALTER TABLE pipeline_spans SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'org_id, repository_id',
    timescaledb.compress_orderby = 'time DESC'
);
SELECT add_compression_policy('pipeline_spans', INTERVAL '2 weeks');
SELECT add_retention_policy('pipeline_spans', INTERVAL '6 months');
```

**Testing:**
- Integration test: ingest 50 pipeline spans from a GitHub Actions workflow, verify trace hierarchy.
- Test: query pipeline performance breakdown (average duration per stage).
- Test: CI flakiness ratio (failed runs / total runs) computed from pipeline spans.
- Test compression and retention policies are applied correctly.

### Task 11.2: Pipeline Analytics Dashboard

**What:** Build the pipeline analytics page showing build time trends, stage breakdown, and flakiness tracking.

**Design:**

```typescript
// frontend/src/pages/PipelineAnalytics.tsx
export function PipelineAnalytics() {
  const { data } = usePipelineMetrics(teamId);
  return (
    <div className="space-y-6">
      <MetricTrendChart data={data.buildTimeTrend} unit="minutes" />
      <PipelineStageBreakdown stages={data.stages} />
      <FlakinessTable pipelines={data.flakyPipelines} />
    </div>
  );
}
```

**Testing:**
- Component test: PipelineStageBreakdown renders stacked bar chart with correct stage durations.
- Component test: FlakinessTable sorts by flakiness rate descending.
- API test: `GET /api/v1/pipelines/{team_id}/analytics` returns stage breakdown and flakiness.

---

## Phase 12: Production Hardening and Deployment

**Duration:** 3 weeks

**Depends on:** All previous phases

**Objective:** Prepare the platform for production deployment: Helm chart for Kubernetes, data lifecycle policies, security hardening, monitoring, and documentation. After this phase, the platform can be deployed to production with confidence.

### Task 12.1: Helm Chart and Kubernetes Deployment

**What:** Create a production-ready Helm chart with configurable resource limits, secrets management, and horizontal pod autoscaling.

**Design:**

```yaml
# helm/devex-analytics/values.yaml
replicaCount:
  api: 2
  worker: 2

image:
  repository: ghcr.io/org/devex-analytics
  tag: latest

database:
  host: timescaledb.default.svc.cluster.local
  port: 5432
  name: devex_analytics
  existingSecret: devex-db-credentials

redis:
  host: redis.default.svc.cluster.local
  port: 6379

ingress:
  enabled: true
  className: nginx
  hosts:
    - host: devex.example.com
      paths:
        - path: /api
          pathType: Prefix
          service: api
        - path: /
          pathType: Prefix
          service: frontend

autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 8
  targetCPUUtilizationPercentage: 70
```

**Testing:**
- Helm lint passes without errors.
- Helm template renders valid Kubernetes manifests.
- Deployment to staging cluster succeeds with health checks passing.
- Horizontal pod autoscaler scales from 2 to 4 pods under load.

### Task 12.2: Data Lifecycle and Compression Policies

**What:** Configure TimescaleDB compression and retention policies for all hypertables. Implement data anonymization for GDPR compliance.

**Design:**

```sql
-- Compression policies
ALTER TABLE metric_points SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'org_id, team_id, metric_name',
    timescaledb.compress_orderby = 'time DESC'
);
SELECT add_compression_policy('metric_points', INTERVAL '2 weeks');

ALTER TABLE engineering_events SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'org_id, team_id, event_type',
    timescaledb.compress_orderby = 'time DESC'
);
SELECT add_compression_policy('engineering_events', INTERVAL '1 month');

-- Retention policies
SELECT add_retention_policy('metric_points', INTERVAL '2 years');
SELECT add_retention_policy('engineering_events', INTERVAL '2 years');
SELECT add_retention_policy('sentiment_points', INTERVAL '1 year');
SELECT add_retention_policy('pipeline_spans', INTERVAL '6 months');
```

```python
# backend/services/gdpr.py
class GDPRService:
    async def anonymize_user(self, user_id: str, session):
        """GDPR right to erasure: anonymize all user data."""
        # Remove from survey responses
        await session.execute(
            update(SurveyResponse)
            .where(SurveyResponse.user_id == user_id)
            .values(user_id=ANONYMOUS_USER_ID, answers={})
        )
        # Remove user record
        await session.execute(
            update(User)
            .where(User.id == user_id)
            .values(email="anonymized@deleted", display_name="Deleted User", password_hash=None)
        )
        await session.commit()
```

**Testing:**
- Verify compression policies are active via `timescaledb_information.compression_settings`.
- Verify retention policies are active via `timescaledb_information.drop_chunks_policies`.
- Test GDPR anonymization: anonymize a user, verify no PII remains in surveys or user record.
- Test: engineering_events and metric_points do not contain PII (no user_id columns).

### Task 12.3: Monitoring, Logging, and Security

**What:** Add structured logging, Prometheus metrics, health check endpoints, and security headers.

**Design:**

```python
# backend/main.py (middleware additions)
from fastapi.middleware.cors import CORSMiddleware
from prometheus_fastapi_instrumentator import Instrumentator
import structlog

app = FastAPI(title="DevEx Analytics", version="1.0.0")

# CORS
app.add_middleware(CORSMiddleware, allow_origins=settings.cors_origins, ...)

# Prometheus metrics
Instrumentator().instrument(app).expose(app, endpoint="/metrics")

# Structured logging
structlog.configure(
    processors=[
        structlog.processors.TimeStamper(fmt="iso"),
        structlog.processors.JSONRenderer(),
    ],
)

# Security headers
@app.middleware("http")
async def security_headers(request, call_next):
    response = await call_next(request)
    response.headers["X-Content-Type-Options"] = "nosniff"
    response.headers["X-Frame-Options"] = "DENY"
    response.headers["Strict-Transport-Security"] = "max-age=31536000; includeSubDomains"
    return response
```

**Testing:**
- Test: `/health` endpoint returns database and Redis connectivity status.
- Test: `/metrics` endpoint returns Prometheus-formatted metrics.
- Test: structured logs include request_id, org_id, and duration_ms.
- Test: CORS rejects requests from unlisted origins.
- Test: security headers are present on all responses.
- Load test: 100 concurrent dashboard queries complete within 500ms p95.

---

## Phase Dependency Graph

```
Phase 1: Foundation
    |
    v
Phase 2: Data Ingestion ──────────────────────────────┐
    |                                                  |
    v                                                  v
Phase 3: DORA Metrics ─────────┐              Phase 9: GitLab/Jira/PD
    |                          |              Phase 11: Pipeline OTEL
    v                          |
Phase 4: PR Analytics + UI     |
    |          |               |
    v          v               v
Phase 5: Surveys    Phase 6: Wellbeing    Phase 8: AI Code
    |                  |
    v                  v
Phase 7: AI Causal Narration
    |
    v
Phase 10: Notifications + Agreements
    |
    v
Phase 12: Production Hardening
```

**Critical path:** Phases 1 -> 2 -> 3 -> 4 -> 7 -> 12

**Parallelizable pairs:**
- Phase 5 (Surveys) and Phase 6 (Wellbeing) can run in parallel after Phase 4.
- Phase 8 (AI Code) can start after Phase 3, independent of Phases 4-7.
- Phase 9 (Additional Connectors) can start after Phase 2, independent of Phases 3-8.
- Phase 11 (Pipeline OTEL) can start after Phase 2, independent of other phases.

---

## Definition of Done

Each phase is considered complete when:

1. **Code complete:** All tasks in the phase have merged to main via reviewed PRs.
2. **Tests pass:** Unit tests, integration tests, and any e2e tests pass in CI. Minimum 80% code coverage on new code.
3. **API documented:** All new endpoints have OpenAPI schema documentation (auto-generated from FastAPI + Pydantic).
4. **Database migrated:** Alembic migration runs cleanly on a fresh database and against the existing schema.
5. **Privacy verified:** No endpoint or query returns individual developer data. Team-level aggregation enforced.
6. **Performance validated:** Dashboard queries complete within 500ms p95 with 6 months of data for 10 teams.
7. **Docker Compose updated:** `docker compose up` starts the complete stack with all new services.
8. **Changelog entry:** Phase deliverables documented in CHANGELOG.md.

### MVP (Minimum Viable Product) = Phases 1-4

After Phase 4, the platform provides:
- Multi-tenant organization and team management
- GitHub data source connection with automated sync
- DORA four metrics with performance level classification
- PR cycle time breakdown analytics
- Interactive dashboard with trend charts
- Team comparison views
- Self-hosted via Docker Compose

### v1.0 = Phases 1-7

After Phase 7, the platform adds:
- Developer surveys with DevEx/SPACE framework alignment
- Privacy-preserving survey aggregation
- Slack survey delivery
- Survey-to-metric correlation
- Ambient wellbeing inference (sentiment, responsiveness, after-hours, context-switching, rework)
- AI-generated weekly team health summaries with causal narration
- Actionable recommendations from LLM analysis

### v1.1 = Phases 1-12

Full platform with:
- All v1.0 features
- AI code contribution tracking with DORA stability correlation
- GitLab, Jira, and PagerDuty connectors
- Notification rules and weekly digests
- Engineering agreements with compliance tracking
- CI/CD pipeline observability (OpenTelemetry spans)
- Production-ready Kubernetes deployment
- Data lifecycle management (compression, retention, GDPR)
- Monitoring and security hardening
