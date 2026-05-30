# Data Model Suggestion 2: Event-Sourced / CQRS Model

> Project: Regulatory Change Management (431)
> Pattern: Event Sourcing with Command Query Responsibility Segregation (CQRS)
> Database: PostgreSQL (event store) + Read model projections
> Generated: 2026-05-25

---

## Rationale

Regulatory change management is an inherently event-driven domain. Regulations are published, amended, and repealed. Obligations are extracted, assigned, reviewed, and fulfilled. Impact assessments move through multi-stage workflows. Every one of these state transitions represents a meaningful business event that compliance teams need to audit, replay, and report on.

Event sourcing captures every state change as an immutable, append-only event rather than overwriting current state. This provides:

- **Complete audit trail by construction.** Regulatory environments (SOX, HIPAA, DORA) require comprehensive audit trails showing what changed, when, and by whom. In an event-sourced system, the audit trail is not a bolted-on afterthought --- it is the primary data store. You cannot have an incomplete audit trail because the events ARE the data.
- **Temporal queries.** "What was our obligation register on January 15?" is answered by replaying events up to that timestamp. This is essential for regulatory examinations where auditors ask for the compliance posture at a specific point in the past.
- **Workflow state machine integrity.** Impact assessments and remediation tasks follow defined workflow stages. Event sourcing captures every transition, making it impossible to lose workflow history or reach inconsistent states.
- **Regulatory change lineage.** The full provenance chain --- from regulatory text publication through obligation extraction through impact assessment through remediation --- is captured as a sequence of causally linked events.

CQRS complements event sourcing by separating the write path (commands that produce events) from the read path (query-optimized projections). Compliance dashboards, heat maps, and board reports read from denormalized projections that are purpose-built for each query pattern, while the event store remains the single source of truth.

---

## Architecture Overview

```
                    ┌─────────────┐
                    │   Commands  │
                    │  (API/UI)   │
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │  Command    │
                    │  Handlers   │
                    │  (Domain)   │
                    └──────┬──────┘
                           │ validate & produce events
                    ┌──────▼──────┐
                    │  Event      │
                    │  Store      │ ◄── Append-only, immutable
                    │ (PostgreSQL)│
                    └──────┬──────┘
                           │ publish events
                    ┌──────▼──────┐
                    │  Event      │
                    │  Bus        │ (Kafka / NATS / pg_notify)
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
       ┌──────▼──────┐ ┌──▼─────┐ ┌───▼────────┐
       │ Obligation  │ │ Dash-  │ │ Audit      │
       │ Register    │ │ board  │ │ Report     │
       │ Projection  │ │ Proj.  │ │ Projection │
       └─────────────┘ └────────┘ └────────────┘
              │            │            │
       ┌──────▼──────┐ ┌──▼─────┐ ┌───▼────────┐
       │  Read Model │ │ Read   │ │ Read Model │
       │  (Postgres) │ │ Model  │ │ (Postgres) │
       └─────────────┘ └────────┘ └────────────┘
                           │
                    ┌──────▼──────┐
                    │   Queries   │
                    │  (API/UI)   │
                    └─────────────┘
```

---

## Event Store Schema

### Core Event Store Tables

```sql
-- ============================================================
-- EVENT STORE
-- The single source of truth. Append-only, never updated or deleted.
-- ============================================================
CREATE TABLE events (
    event_id            BIGSERIAL PRIMARY KEY,
    event_type          VARCHAR(200) NOT NULL,              -- e.g., 'regulation.ingested', 'obligation.extracted'
    aggregate_type      VARCHAR(100) NOT NULL,              -- 'regulation','obligation','impact_assessment','task','policy','control'
    aggregate_id        UUID NOT NULL,                      -- ID of the domain aggregate
    organisation_id     UUID,                               -- NULL for global regulatory content
    version             INTEGER NOT NULL,                   -- Aggregate version for optimistic concurrency
    event_data          JSONB NOT NULL,                     -- The event payload
    metadata            JSONB NOT NULL DEFAULT '{}',        -- Correlation IDs, causation IDs, user info
    caused_by_event_id  BIGINT REFERENCES events(event_id), -- Causal chain
    user_id             UUID,                               -- Who triggered this event
    ip_address          INET,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (aggregate_type, aggregate_id, version)          -- Optimistic concurrency control
) PARTITION BY RANGE (created_at);

-- Monthly partitions for manageable archive/retention
CREATE TABLE events_2026_01 PARTITION OF events
    FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
CREATE TABLE events_2026_02 PARTITION OF events
    FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');
CREATE TABLE events_2026_03 PARTITION OF events
    FOR VALUES FROM ('2026-03-01') TO ('2026-04-01');
CREATE TABLE events_2026_04 PARTITION OF events
    FOR VALUES FROM ('2026-04-01') TO ('2026-05-01');
CREATE TABLE events_2026_05 PARTITION OF events
    FOR VALUES FROM ('2026-05-01') TO ('2026-06-01');
CREATE TABLE events_2026_06 PARTITION OF events
    FOR VALUES FROM ('2026-06-01') TO ('2026-07-01');
-- ... automated partition management via pg_partman

CREATE INDEX idx_events_aggregate ON events(aggregate_type, aggregate_id);
CREATE INDEX idx_events_type ON events(event_type);
CREATE INDEX idx_events_org ON events(organisation_id);
CREATE INDEX idx_events_created ON events(created_at);
CREATE INDEX idx_events_caused_by ON events(caused_by_event_id);
CREATE INDEX idx_events_user ON events(user_id);

-- ============================================================
-- SNAPSHOTS
-- Periodic aggregate state snapshots for efficient rebuild
-- (Avoids replaying thousands of events to rehydrate an aggregate)
-- ============================================================
CREATE TABLE snapshots (
    aggregate_type      VARCHAR(100) NOT NULL,
    aggregate_id        UUID NOT NULL,
    version             INTEGER NOT NULL,                   -- Event version this snapshot represents
    state               JSONB NOT NULL,                     -- Serialised aggregate state
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (aggregate_type, aggregate_id)
);

-- ============================================================
-- PROJECTIONS_CHECKPOINT
-- Tracks the last event processed by each projection
-- ============================================================
CREATE TABLE projection_checkpoints (
    projection_name     VARCHAR(200) PRIMARY KEY,
    last_event_id       BIGINT NOT NULL DEFAULT 0,
    last_processed_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    status              VARCHAR(50) NOT NULL DEFAULT 'running', -- 'running','paused','rebuilding','error'
    error_message       TEXT,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Event Type Catalogue

### Regulation Aggregate Events

```sql
-- Event types for the Regulation aggregate lifecycle
-- Each event_data payload is documented with its JSONB structure

-- regulation.ingested
-- Raised when a new regulatory update is captured from a content source
{
    "event_type": "regulation.ingested",
    "event_data": {
        "regulation_id": "uuid",
        "source": "federal_register",
        "external_id": "2026-01234",
        "title": "Final Rule: Enhanced Climate Risk Disclosures",
        "regulation_type": "final_rule",
        "regulatory_body_id": "uuid",
        "jurisdiction_ids": ["uuid"],
        "topic_ids": ["uuid"],
        "industry_ids": ["uuid"],
        "publication_date": "2026-05-20",
        "effective_date": "2026-11-01",
        "summary": "...",
        "full_text_url": "https://...",
        "source_language": "en",
        "urgency": "high"
    }
}

-- regulation.classified
-- Raised after AI classification assigns topics, industries, and urgency
{
    "event_type": "regulation.classified",
    "event_data": {
        "regulation_id": "uuid",
        "assigned_topics": [{"topic_id": "uuid", "relevance_score": 0.95}],
        "assigned_industries": ["uuid"],
        "urgency": "high",
        "classification_model": "gpt-4o-2026-05",
        "confidence": 0.92
    }
}

-- regulation.amended
-- Raised when a regulation is updated or amended
{
    "event_type": "regulation.amended",
    "event_data": {
        "regulation_id": "uuid",
        "amendment_type": "correction",
        "change_summary": "Corrected effective date from Nov 1 to Dec 1",
        "new_effective_date": "2026-12-01",
        "source_url": "https://...",
        "version_number": 2
    }
}

-- regulation.superseded
{
    "event_type": "regulation.superseded",
    "event_data": {
        "regulation_id": "uuid",
        "superseded_by_id": "uuid",
        "reason": "Replaced by comprehensive climate disclosure framework"
    }
}

-- regulation.repealed
{
    "event_type": "regulation.repealed",
    "event_data": {
        "regulation_id": "uuid",
        "repeal_date": "2026-12-31",
        "reason": "Congressional Review Act disapproval"
    }
}

-- regulation.embedding_generated
{
    "event_type": "regulation.embedding_generated",
    "event_data": {
        "regulation_id": "uuid",
        "embedding_model": "text-embedding-3-large",
        "embedding_dimensions": 1536,
        "embedding_hash": "sha256:..."
    }
}
```

### Obligation Aggregate Events

```sql
-- obligation.extracted
-- Raised when an obligation is parsed from regulatory text (by AI or human)
{
    "event_type": "obligation.extracted",
    "event_data": {
        "obligation_id": "uuid",
        "regulation_id": "uuid",
        "obligation_code": "DORA-ART17-01",
        "title": "ICT risk management framework establishment",
        "description": "Financial entities shall establish an ICT risk management framework...",
        "obligation_type": "requirement",
        "source_text": "Article 17(1): Financial entities shall...",
        "source_section": "Article 17(1)",
        "extraction_method": "ai_extracted",
        "ai_confidence_score": 0.94,
        "compliance_deadline": "2025-01-17",
        "recurring_frequency": "continuous"
    }
}

-- obligation.reviewed
-- Human review of AI-extracted or manually created obligation
{
    "event_type": "obligation.reviewed",
    "event_data": {
        "obligation_id": "uuid",
        "reviewer_id": "uuid",
        "review_outcome": "confirmed",         -- 'confirmed','modified','rejected'
        "modifications": {
            "title": "ICT risk management framework — establishment and governance",
            "priority": "critical"
        },
        "review_notes": "Confirmed AI extraction. Added governance scope."
    }
}

-- obligation.control_mapped
{
    "event_type": "obligation.control_mapped",
    "event_data": {
        "obligation_id": "uuid",
        "control_id": "uuid",
        "organisation_id": "uuid",
        "coverage_assessment": "partial",
        "mapped_by": "uuid",
        "notes": "Existing IT risk policy covers 60% of Article 17 requirements"
    }
}

-- obligation.policy_mapped
{
    "event_type": "obligation.policy_mapped",
    "event_data": {
        "obligation_id": "uuid",
        "policy_id": "uuid",
        "organisation_id": "uuid",
        "coverage_assessment": "partial",
        "mapped_by": "uuid"
    }
}

-- obligation.status_changed
{
    "event_type": "obligation.status_changed",
    "event_data": {
        "obligation_id": "uuid",
        "old_status": "active",
        "new_status": "under_review",
        "reason": "Source regulation amended — obligation scope may have changed"
    }
}

-- obligation.compliance_achieved
{
    "event_type": "obligation.compliance_achieved",
    "event_data": {
        "obligation_id": "uuid",
        "organisation_id": "uuid",
        "achieved_at": "2026-05-20T14:30:00Z",
        "evidence_references": ["task-uuid-1", "task-uuid-2"],
        "certified_by": "uuid",
        "notes": "All remediation tasks completed and controls verified"
    }
}
```

### Impact Assessment Aggregate Events

```sql
-- impact_assessment.initiated
{
    "event_type": "impact_assessment.initiated",
    "event_data": {
        "assessment_id": "uuid",
        "regulation_id": "uuid",
        "organisation_id": "uuid",
        "assessment_code": "IA-2026-0042",
        "title": "DORA Article 17 Impact Assessment",
        "assigned_to": "uuid",
        "due_date": "2026-06-15",
        "workflow_template_id": "uuid",
        "ai_impact_score": 87.5,
        "ai_impact_summary": "High impact across IT operations and third-party management..."
    }
}

-- impact_assessment.ai_scored
{
    "event_type": "impact_assessment.ai_scored",
    "event_data": {
        "assessment_id": "uuid",
        "ai_impact_score": 87.5,
        "overall_impact": "high",
        "affected_business_units": ["uuid-1", "uuid-2"],
        "ai_model": "claude-opus-4-2025-04-16",
        "ai_summary": "This regulation requires significant changes to...",
        "scoring_factors": {
            "operational_impact": 0.9,
            "financial_impact": 0.7,
            "reputational_impact": 0.5,
            "deadline_urgency": 0.85
        }
    }
}

-- impact_assessment.questionnaire_completed
{
    "event_type": "impact_assessment.questionnaire_completed",
    "event_data": {
        "assessment_id": "uuid",
        "respondent_id": "uuid",
        "business_unit_id": "uuid",
        "responses": [
            {"question_id": "uuid", "answer": "yes", "score": 5, "notes": "..."},
            {"question_id": "uuid", "answer": "3", "score": 3, "notes": "..."}
        ],
        "aggregate_score": 4.2,
        "completed_at": "2026-05-22T10:15:00Z"
    }
}

-- impact_assessment.workflow_stage_completed
{
    "event_type": "impact_assessment.workflow_stage_completed",
    "event_data": {
        "assessment_id": "uuid",
        "stage_id": "uuid",
        "stage_name": "Business Unit Review",
        "completed_by": "uuid",
        "action_taken": "approved",
        "comments": "Impact confirmed. Proceeding to executive review.",
        "next_stage_id": "uuid",
        "completed_at": "2026-05-22T16:00:00Z"
    }
}

-- impact_assessment.approved
{
    "event_type": "impact_assessment.approved",
    "event_data": {
        "assessment_id": "uuid",
        "approved_by": "uuid",
        "overall_impact": "high",
        "human_summary": "Significant operational impact requiring policy updates...",
        "estimated_effort_hours": 240,
        "estimated_cost": 150000.00,
        "currency_code": "USD",
        "remediation_plan_summary": "Three-phase implementation over 6 months..."
    }
}

-- impact_assessment.rejected
{
    "event_type": "impact_assessment.rejected",
    "event_data": {
        "assessment_id": "uuid",
        "rejected_by": "uuid",
        "reason": "Insufficient analysis of third-party vendor impact",
        "returned_to_stage_id": "uuid"
    }
}
```

### Remediation Task Aggregate Events

```sql
-- task.created
{
    "event_type": "task.created",
    "event_data": {
        "task_id": "uuid",
        "organisation_id": "uuid",
        "assessment_id": "uuid",
        "obligation_id": "uuid",
        "title": "Update ICT risk management policy to address DORA Article 17",
        "description": "...",
        "task_type": "policy_update",
        "priority": "high",
        "assigned_to": "uuid",
        "assigned_by": "uuid",
        "due_date": "2026-07-15"
    }
}

-- task.assigned
{
    "event_type": "task.assigned",
    "event_data": {
        "task_id": "uuid",
        "assigned_to": "uuid",
        "assigned_by": "uuid",
        "reason": "Reassigned to policy team lead"
    }
}

-- task.status_changed
{
    "event_type": "task.status_changed",
    "event_data": {
        "task_id": "uuid",
        "old_status": "open",
        "new_status": "in_progress",
        "changed_by": "uuid",
        "notes": "Started drafting policy updates"
    }
}

-- task.comment_added
{
    "event_type": "task.comment_added",
    "event_data": {
        "task_id": "uuid",
        "comment_id": "uuid",
        "author_id": "uuid",
        "comment_text": "Draft policy section on ICT third-party risk ready for review",
        "is_internal": false
    }
}

-- task.escalated
{
    "event_type": "task.escalated",
    "event_data": {
        "task_id": "uuid",
        "escalated_to": "uuid",
        "escalation_reason": "overdue",
        "days_overdue": 5,
        "escalation_count": 1
    }
}

-- task.completed
{
    "event_type": "task.completed",
    "event_data": {
        "task_id": "uuid",
        "completed_by": "uuid",
        "actual_hours": 32.5,
        "completion_notes": "Policy updated, reviewed, and published",
        "evidence_attachments": ["uuid-1", "uuid-2"],
        "completed_at": "2026-07-10T09:00:00Z"
    }
}

-- task.external_synced
{
    "event_type": "task.external_synced",
    "event_data": {
        "task_id": "uuid",
        "integration_type": "jira",
        "external_ticket_id": "COMP-1234",
        "external_ticket_url": "https://company.atlassian.net/browse/COMP-1234",
        "sync_direction": "push",
        "synced_fields": ["status", "assignee", "due_date"]
    }
}
```

### Horizon Scanning Events

```sql
-- horizon_scan.alert_created
{
    "event_type": "horizon_scan.alert_created",
    "event_data": {
        "alert_id": "uuid",
        "alert_type": "proposed_rule",
        "title": "Proposed Rule: AI Model Risk Management for Financial Institutions",
        "summary": "Federal Reserve proposes enhanced model risk management...",
        "source_url": "https://...",
        "expected_effective_date": "2027-06-01",
        "confidence_level": "likely",
        "jurisdiction_ids": ["uuid"],
        "topic_ids": ["uuid"],
        "industry_ids": ["uuid"]
    }
}

-- horizon_scan.alert_promoted
-- A horizon scan alert becomes an actual regulation
{
    "event_type": "horizon_scan.alert_promoted",
    "event_data": {
        "alert_id": "uuid",
        "regulation_id": "uuid",
        "promotion_reason": "Final rule published in Federal Register"
    }
}
```

---

## Read Model Projections

### Projection 1: Obligation Register (Primary Working View)

```sql
-- ============================================================
-- READ MODEL: Current obligation register
-- Rebuilt by replaying obligation.* and regulation.* events
-- ============================================================
CREATE TABLE rm_obligation_register (
    obligation_id       UUID PRIMARY KEY,
    regulation_id       UUID NOT NULL,
    regulation_title    VARCHAR(2000),
    regulation_type     VARCHAR(50),
    regulatory_body     VARCHAR(500),
    obligation_code     VARCHAR(100) NOT NULL,
    title               VARCHAR(1000) NOT NULL,
    description         TEXT,
    obligation_type     VARCHAR(50),
    source_section      VARCHAR(200),
    status              VARCHAR(50) NOT NULL,
    priority            VARCHAR(20),
    compliance_deadline DATE,
    recurring_frequency VARCHAR(50),
    next_due_date       DATE,
    extraction_method   VARCHAR(50),
    ai_confidence_score NUMERIC(3,2),
    jurisdiction_names  TEXT[],
    topic_names         TEXT[],
    industry_names      TEXT[],
    -- Per-organisation compliance status stored separately
    last_event_id       BIGINT NOT NULL,                    -- Track projection position
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_or_regulation ON rm_obligation_register(regulation_id);
CREATE INDEX idx_rm_or_status ON rm_obligation_register(status);
CREATE INDEX idx_rm_or_deadline ON rm_obligation_register(compliance_deadline);
CREATE INDEX idx_rm_or_priority ON rm_obligation_register(priority);

-- Per-organisation compliance status for each obligation
CREATE TABLE rm_obligation_compliance (
    obligation_id       UUID NOT NULL,
    organisation_id     UUID NOT NULL,
    compliance_status   VARCHAR(50) NOT NULL DEFAULT 'not_assessed', -- 'not_assessed','compliant','partially_compliant','non_compliant','not_applicable'
    mapped_controls     INTEGER NOT NULL DEFAULT 0,
    control_gaps        INTEGER NOT NULL DEFAULT 0,
    mapped_policies     INTEGER NOT NULL DEFAULT 0,
    open_tasks          INTEGER NOT NULL DEFAULT 0,
    completed_tasks     INTEGER NOT NULL DEFAULT 0,
    last_reviewed_at    TIMESTAMPTZ,
    last_reviewed_by    UUID,
    last_event_id       BIGINT NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (obligation_id, organisation_id)
);

CREATE INDEX idx_rm_oc_org ON rm_obligation_compliance(organisation_id);
CREATE INDEX idx_rm_oc_status ON rm_obligation_compliance(compliance_status);
```

### Projection 2: Compliance Dashboard (Aggregated Metrics)

```sql
-- ============================================================
-- READ MODEL: Compliance dashboard metrics
-- Pre-computed aggregations for real-time dashboards
-- ============================================================
CREATE TABLE rm_compliance_dashboard (
    organisation_id     UUID NOT NULL,
    dimension_type      VARCHAR(50) NOT NULL,               -- 'overall','jurisdiction','topic','industry','business_unit'
    dimension_value     VARCHAR(255) NOT NULL DEFAULT '_all',
    total_obligations   INTEGER NOT NULL DEFAULT 0,
    compliant           INTEGER NOT NULL DEFAULT 0,
    partially_compliant INTEGER NOT NULL DEFAULT 0,
    non_compliant       INTEGER NOT NULL DEFAULT 0,
    not_assessed        INTEGER NOT NULL DEFAULT 0,
    compliance_pct      NUMERIC(5,2),
    open_assessments    INTEGER NOT NULL DEFAULT 0,
    overdue_assessments INTEGER NOT NULL DEFAULT 0,
    open_tasks          INTEGER NOT NULL DEFAULT 0,
    overdue_tasks       INTEGER NOT NULL DEFAULT 0,
    critical_items      INTEGER NOT NULL DEFAULT 0,
    last_event_id       BIGINT NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (organisation_id, dimension_type, dimension_value)
);

CREATE INDEX idx_rm_cd_org ON rm_compliance_dashboard(organisation_id);
```

### Projection 3: Regulatory Change Feed (Recent Activity)

```sql
-- ============================================================
-- READ MODEL: Regulatory change feed
-- Denormalized view of recent regulatory activity for the feed UI
-- ============================================================
CREATE TABLE rm_regulatory_feed (
    id                  UUID PRIMARY KEY,
    regulation_id       UUID NOT NULL,
    event_type          VARCHAR(100) NOT NULL,              -- 'new_regulation','amendment','obligation_extracted','assessment_initiated'
    title               VARCHAR(2000) NOT NULL,
    summary             TEXT,
    regulation_type     VARCHAR(50),
    urgency             VARCHAR(20),
    jurisdiction_names  TEXT[],
    topic_names         TEXT[],
    industry_names      TEXT[],
    source_body         VARCHAR(500),
    effective_date      DATE,
    publication_date    DATE,
    obligation_count    INTEGER DEFAULT 0,
    event_timestamp     TIMESTAMPTZ NOT NULL,
    last_event_id       BIGINT NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_rf_timestamp ON rm_regulatory_feed(event_timestamp DESC);
CREATE INDEX idx_rm_rf_urgency ON rm_regulatory_feed(urgency);
CREATE INDEX idx_rm_rf_jurisdictions ON rm_regulatory_feed USING GIN(jurisdiction_names);
CREATE INDEX idx_rm_rf_topics ON rm_regulatory_feed USING GIN(topic_names);
```

### Projection 4: Task Board (Active Work Items)

```sql
-- ============================================================
-- READ MODEL: Task board for remediation tracking
-- ============================================================
CREATE TABLE rm_task_board (
    task_id             UUID PRIMARY KEY,
    organisation_id     UUID NOT NULL,
    assessment_id       UUID,
    obligation_id       UUID,
    regulation_title    VARCHAR(2000),
    obligation_code     VARCHAR(100),
    title               VARCHAR(1000) NOT NULL,
    description         TEXT,
    task_type           VARCHAR(50),
    status              VARCHAR(50) NOT NULL,
    priority            VARCHAR(20),
    assigned_to_id      UUID,
    assigned_to_name    VARCHAR(255),
    assigned_by_name    VARCHAR(255),
    business_unit       VARCHAR(255),
    due_date            DATE,
    days_until_due      INTEGER,                            -- Computed
    is_overdue          BOOLEAN DEFAULT FALSE,
    escalation_count    INTEGER DEFAULT 0,
    comment_count       INTEGER DEFAULT 0,
    attachment_count    INTEGER DEFAULT 0,
    external_ticket_id  VARCHAR(200),
    external_ticket_url VARCHAR(2048),
    created_at          TIMESTAMPTZ NOT NULL,
    last_event_id       BIGINT NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_tb_org ON rm_task_board(organisation_id);
CREATE INDEX idx_rm_tb_status ON rm_task_board(status);
CREATE INDEX idx_rm_tb_assigned ON rm_task_board(assigned_to_id);
CREATE INDEX idx_rm_tb_due ON rm_task_board(due_date);
CREATE INDEX idx_rm_tb_overdue ON rm_task_board(is_overdue) WHERE is_overdue = TRUE;
CREATE INDEX idx_rm_tb_priority ON rm_task_board(priority);
```

### Projection 5: Audit Report (Examination-Ready)

```sql
-- ============================================================
-- READ MODEL: Audit report projection
-- Chronological record of all compliance-relevant actions
-- ============================================================
CREATE TABLE rm_audit_trail (
    event_id            BIGINT PRIMARY KEY,
    organisation_id     UUID NOT NULL,
    event_type          VARCHAR(200) NOT NULL,
    aggregate_type      VARCHAR(100) NOT NULL,
    aggregate_id        UUID NOT NULL,
    aggregate_title     VARCHAR(1000),                      -- Denormalized for readability
    actor_id            UUID,
    actor_name          VARCHAR(255),
    actor_role          VARCHAR(50),
    action_summary      TEXT NOT NULL,                      -- Human-readable summary of what happened
    details             JSONB,                              -- Relevant event data subset
    regulation_ref      VARCHAR(500),                       -- Related regulation title
    obligation_ref      VARCHAR(200),                       -- Related obligation code
    event_timestamp     TIMESTAMPTZ NOT NULL
) PARTITION BY RANGE (event_timestamp);

CREATE TABLE rm_audit_trail_2026_q1 PARTITION OF rm_audit_trail
    FOR VALUES FROM ('2026-01-01') TO ('2026-04-01');
CREATE TABLE rm_audit_trail_2026_q2 PARTITION OF rm_audit_trail
    FOR VALUES FROM ('2026-04-01') TO ('2026-07-01');
CREATE TABLE rm_audit_trail_2026_q3 PARTITION OF rm_audit_trail
    FOR VALUES FROM ('2026-07-01') TO ('2026-10-01');
CREATE TABLE rm_audit_trail_2026_q4 PARTITION OF rm_audit_trail
    FOR VALUES FROM ('2026-10-01') TO ('2027-01-01');

CREATE INDEX idx_rm_at_org ON rm_audit_trail(organisation_id);
CREATE INDEX idx_rm_at_aggregate ON rm_audit_trail(aggregate_type, aggregate_id);
CREATE INDEX idx_rm_at_type ON rm_audit_trail(event_type);
CREATE INDEX idx_rm_at_actor ON rm_audit_trail(actor_id);
CREATE INDEX idx_rm_at_timestamp ON rm_audit_trail(event_timestamp);

-- ============================================================
-- READ MODEL: Compliance snapshot history
-- Pre-computed point-in-time compliance metrics
-- ============================================================
CREATE TABLE rm_compliance_history (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id     UUID NOT NULL,
    snapshot_date       DATE NOT NULL,
    snapshot_type       VARCHAR(20) NOT NULL,               -- 'daily','weekly','monthly'
    total_obligations   INTEGER NOT NULL,
    compliant           INTEGER NOT NULL,
    non_compliant       INTEGER NOT NULL,
    in_progress         INTEGER NOT NULL,
    not_assessed        INTEGER NOT NULL,
    compliance_pct      NUMERIC(5,2),
    open_tasks          INTEGER NOT NULL,
    overdue_tasks       INTEGER NOT NULL,
    new_regulations     INTEGER NOT NULL DEFAULT 0,
    closed_assessments  INTEGER NOT NULL DEFAULT 0,
    -- Breakdown by dimension (pre-computed)
    by_jurisdiction     JSONB DEFAULT '{}',
    by_topic            JSONB DEFAULT '{}',
    by_business_unit    JSONB DEFAULT '{}',
    last_event_id       BIGINT NOT NULL,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, snapshot_date, snapshot_type)
);

CREATE INDEX idx_rm_ch_org_date ON rm_compliance_history(organisation_id, snapshot_date);
```

---

## Command Handlers (Domain Logic)

### Example: Ingest Regulation Command

```python
# Pseudocode illustrating command handler pattern

class IngestRegulationCommand:
    source: str
    external_id: str
    title: str
    regulation_type: str
    regulatory_body_id: UUID
    jurisdiction_ids: list[UUID]
    publication_date: date
    effective_date: date | None
    summary: str
    full_text_url: str

class RegulationAggregate:
    def __init__(self):
        self.id = None
        self.status = None
        self.version = 0
        self.uncommitted_events = []

    def ingest(self, cmd: IngestRegulationCommand):
        """Handle ingestion of a new regulation."""
        # Validate: check for duplicate external_id
        # Business rule: reject if already ingested from same source
        if self.status is not None:
            raise DuplicateRegulationError(cmd.external_id)

        self._apply(RegulationIngestedEvent(
            regulation_id=uuid4(),
            source=cmd.source,
            external_id=cmd.external_id,
            title=cmd.title,
            regulation_type=cmd.regulation_type,
            regulatory_body_id=cmd.regulatory_body_id,
            jurisdiction_ids=cmd.jurisdiction_ids,
            publication_date=cmd.publication_date,
            effective_date=cmd.effective_date,
            summary=cmd.summary,
            full_text_url=cmd.full_text_url,
            urgency="normal"
        ))

    def amend(self, amendment_type, change_summary, new_effective_date=None):
        """Handle amendment to an existing regulation."""
        if self.status in ('repealed', 'superseded'):
            raise InvalidRegulationStateError(
                f"Cannot amend regulation in '{self.status}' state"
            )

        self._apply(RegulationAmendedEvent(
            regulation_id=self.id,
            amendment_type=amendment_type,
            change_summary=change_summary,
            new_effective_date=new_effective_date,
            version_number=self.version + 1
        ))

    def _apply(self, event):
        """Apply event to aggregate state and track for persistence."""
        self._handle(event)
        self.uncommitted_events.append(event)

    def _handle(self, event):
        """Update aggregate state from event (used for replay too)."""
        match event:
            case RegulationIngestedEvent():
                self.id = event.regulation_id
                self.status = event.regulation_type  # 'proposed_rule', 'final_rule', etc.
                self.version += 1
            case RegulationAmendedEvent():
                self.version += 1
            case RegulationRepealedEvent():
                self.status = 'repealed'
                self.version += 1
```

### Event Store Repository

```python
class EventStoreRepository:
    async def save(self, aggregate):
        """Persist uncommitted events with optimistic concurrency."""
        for event in aggregate.uncommitted_events:
            await self.db.execute("""
                INSERT INTO events (
                    event_type, aggregate_type, aggregate_id,
                    organisation_id, version, event_data, metadata,
                    user_id, created_at
                ) VALUES ($1, $2, $3, $4, $5, $6, $7, $8, now())
            """,
                event.event_type,
                event.aggregate_type,
                event.aggregate_id,
                event.organisation_id,
                event.version,
                json.dumps(event.to_dict()),
                json.dumps(event.metadata),
                event.user_id
            )
        aggregate.uncommitted_events.clear()

    async def load(self, aggregate_type, aggregate_id):
        """Rehydrate aggregate from events (with snapshot optimisation)."""
        aggregate = self._create_aggregate(aggregate_type)

        # Try loading from snapshot first
        snapshot = await self.db.fetchrow("""
            SELECT version, state FROM snapshots
            WHERE aggregate_type = $1 AND aggregate_id = $2
        """, aggregate_type, aggregate_id)

        start_version = 0
        if snapshot:
            aggregate.restore_from_snapshot(snapshot['state'])
            start_version = snapshot['version']

        # Replay events after snapshot
        events = await self.db.fetch("""
            SELECT event_type, event_data, version
            FROM events
            WHERE aggregate_type = $1 AND aggregate_id = $2
              AND version > $3
            ORDER BY version ASC
        """, aggregate_type, aggregate_id, start_version)

        for event_row in events:
            event = self._deserialize_event(event_row)
            aggregate._handle(event)

        return aggregate
```

---

## Projection Rebuilding

One of the most powerful features of event sourcing is the ability to rebuild any read model from scratch by replaying events.

```python
class ObligationRegisterProjection:
    """Builds the obligation register read model from events."""

    HANDLED_EVENTS = [
        'obligation.extracted',
        'obligation.reviewed',
        'obligation.status_changed',
        'obligation.control_mapped',
        'obligation.policy_mapped',
        'obligation.compliance_achieved',
        'regulation.ingested',
        'regulation.amended',
        'regulation.repealed',
    ]

    async def rebuild(self):
        """Full rebuild: truncate and replay all events."""
        await self.db.execute("TRUNCATE rm_obligation_register")
        await self.db.execute("TRUNCATE rm_obligation_compliance")
        await self.db.execute("""
            UPDATE projection_checkpoints
            SET last_event_id = 0, status = 'rebuilding'
            WHERE projection_name = 'obligation_register'
        """)
        await self.process_from(event_id=0)

    async def process_from(self, event_id: int):
        """Process events from a given position."""
        batch_size = 1000
        while True:
            events = await self.db.fetch("""
                SELECT event_id, event_type, aggregate_type,
                       aggregate_id, event_data, created_at
                FROM events
                WHERE event_id > $1
                  AND event_type = ANY($2)
                ORDER BY event_id ASC
                LIMIT $3
            """, event_id, self.HANDLED_EVENTS, batch_size)

            if not events:
                break

            for event in events:
                await self._handle_event(event)
                event_id = event['event_id']

            await self.db.execute("""
                UPDATE projection_checkpoints
                SET last_event_id = $1, last_processed_at = now(), status = 'running'
                WHERE projection_name = 'obligation_register'
            """, event_id)
```

---

## Pros and Cons

### Pros

1. **Audit trail is inherent, not bolted on.** Every state change is an immutable event. Regulatory examiners can see the exact sequence of events that led to the current compliance state, with full provenance including who triggered each action and what the system state was at each point. This directly satisfies ISO 37301 audit trail requirements and SOX Section 404 internal control documentation.

2. **Temporal queries are trivial.** "What was our compliance posture on March 15?" requires replaying events to that date. In a traditional CRUD system, this requires complex point-in-time snapshots or temporal tables. In an event-sourced system, it is the natural query pattern.

3. **Causal tracing across the compliance lifecycle.** The caused_by_event_id field creates an explicit causal chain: regulation ingested -> obligation extracted -> impact assessment initiated -> task created -> task completed -> compliance achieved. This chain is the full regulatory change lifecycle and is invaluable for compliance reporting.

4. **Read model flexibility.** New dashboards, reports, or integrations can be built by creating new projections that replay existing events. Want a board-ready compliance report view? Write a new projection. No schema migration required. This is critical for an RCM platform that must adapt to different organisations' reporting needs.

5. **Corrective actions without data loss.** If an AI obligation extraction was wrong, the correction is a new event (obligation.reviewed with modifications), not an UPDATE that overwrites the original extraction. The original extraction and the correction are both preserved, showing the complete review process.

6. **Natural fit for multi-stage workflows.** Impact assessment workflows with multiple stages, approvals, rejections, and escalations produce a sequence of events that perfectly captures the workflow history. Each stage completion is an event, making workflow analytics (average time per stage, bottleneck identification) straightforward.

### Cons

1. **Significant implementation complexity.** Event sourcing requires building event store infrastructure, aggregate hydration, projection management, snapshot handling, and idempotent event processing. This is substantially more complex than a CRUD application. The team must understand eventual consistency, projection lag, and event versioning.

2. **Eventual consistency in read models.** When a regulation is ingested, the regulatory feed projection and obligation register projection may not update simultaneously. There is a window (typically milliseconds to seconds, but potentially longer under load) where the read model is stale. For a compliance platform where users expect to see their changes immediately, this requires careful UX design (e.g., optimistic UI updates, "processing" indicators).

3. **Event schema evolution is hard.** When the event schema for regulation.ingested needs a new field, all historical events lack that field. Unlike database columns where you can backfill with defaults, events are immutable. You need event upcasting (transforming old event schemas to new ones during replay) or versioned event handlers. In a regulatory domain where requirements evolve constantly, event schema changes will be frequent.

4. **Query complexity for ad hoc analysis.** Compliance officers who want to run ad hoc queries ("show me all high-priority obligations from DORA that have control gaps") must query the read model projections, not the event store. If the needed projection does not exist, someone must build it. In a traditional relational model, this is just a SQL query.

5. **Storage volume.** An active RCM system generates many events per regulation: ingested, classified, obligations extracted (potentially dozens per regulation), each obligation mapped to controls, each mapping reviewed. At scale (thousands of regulations, hundreds of thousands of events), the event store grows substantially. Events are never deleted (that defeats the purpose), so storage must be managed with partitioning and archival.

6. **Debugging is harder.** When something looks wrong in a compliance dashboard, debugging requires tracing through the event sequence and projection logic rather than simply querying the current state table. This requires tooling and expertise that may not exist on a compliance-focused engineering team.

---

## Technology Recommendations

| Component | Recommendation | Rationale |
|-----------|---------------|-----------|
| Event store | PostgreSQL 16+ | Proven, ACID, partitioning, JSONB for event payloads |
| Event bus | Apache Kafka or NATS JetStream | Durable event streaming with consumer groups for projections |
| Read model store | PostgreSQL (same or separate instance) | Familiar query patterns for projections |
| Snapshot store | PostgreSQL (same as event store) | Co-locate with events for transactional consistency |
| Projection framework | Custom or Marten (.NET) / EventStoreDB | EventStoreDB is purpose-built but adds operational complexity |
| Caching | Redis | Projection cache, session state |
| Search | OpenSearch | Full-text regulatory content search across projections |
| Monitoring | Grafana + custom metrics | Projection lag monitoring, event throughput |

---

## Migration and Scaling Considerations

### Initial Deployment (MVP)
- PostgreSQL as both event store and read model store (single database, separate schemas)
- pg_notify for event publication to projections (simple, no external message broker)
- 3-4 core projections: obligation register, regulatory feed, task board, audit trail
- Snapshots every 100 events per aggregate
- Estimated capacity: 500,000 events/month

### Growth Phase (v1.1 - v2.0)
- Introduce Kafka or NATS for durable event streaming with consumer groups
- Separate read model database instance for query isolation
- Additional projections for compliance dashboards, board reporting, and peer benchmarking
- Implement event upcasting framework for schema evolution
- Projection rebuild tooling with progress tracking and error handling
- Estimated capacity: 5M events/month

### Enterprise Scale
- Partitioned event store by organisation_id for large tenants
- Multi-region event replication with Kafka MirrorMaker or NATS superclusters
- Archive cold event partitions to object storage (S3/GCS) with on-demand replay
- Dedicated projection clusters with independent scaling per projection
- CDC from projections to analytics warehouse (Snowflake/BigQuery) for cross-tenant analytics
- Event store compaction: create "epoch events" that summarise long aggregate histories while preserving full detail in archives

### Migration from Event-Sourced to Other Models
- Read model projections are standard relational tables. If event sourcing proves too complex, the projections can become the primary data store with traditional CRUD operations, while retaining the event store as an append-only audit log only.
- This provides a graceful downgrade path: keep the events for audit purposes but stop using them as the source of truth for application state.
