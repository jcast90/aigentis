# Engineering Design Doc

## Database Schema

```sql
-- ENGINEERING_DOC_SCHEMA_START

CREATE TABLE PREFIX_users (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  email text UNIQUE NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE PREFIX_ai_agents (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id uuid NOT NULL REFERENCES PREFIX_users(id) ON DELETE CASCADE,
  agent_name text NOT NULL, -- e.g. "ChatGPT", "Claude"
  agent_identifier text NOT NULL, -- unique agent source identifier per user
  created_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE(user_id, agent_identifier)
);

CREATE TYPE approval_status_enum AS ENUM ('Pending', 'Approved', 'Rejected');

CREATE TABLE PREFIX_ai_actions (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id uuid NOT NULL REFERENCES PREFIX_users(id) ON DELETE CASCADE,
  agent_id uuid NOT NULL REFERENCES PREFIX_ai_agents(id) ON DELETE CASCADE,
  prompt_snippet text NOT NULL,
  full_prompt text NOT NULL,
  response text NOT NULL,
  timestamp timestamptz NOT NULL DEFAULT now(),
  cost_usd numeric(10,4) NOT NULL DEFAULT 0,
  approval_status approval_status_enum NOT NULL DEFAULT 'Pending',
  flagged boolean NOT NULL DEFAULT false,
  flag_rule_id uuid NULL,
  created_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE PREFIX_flagging_rules (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id uuid NOT NULL REFERENCES PREFIX_users(id) ON DELETE CASCADE,
  rule_name text NOT NULL,
  agent_filter text NULL, -- nullable, filter by agent_identifier
  user_filter text NULL, -- nullable, filter by user email or id
  prompt_keywords text[] NULL, -- nullable array of keywords to match in prompt
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE PREFIX_slack_approvers (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id uuid NOT NULL REFERENCES PREFIX_users(id) ON DELETE CASCADE,
  slack_user_id text NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE PREFIX_slack_notifications (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  ai_action_id uuid NOT NULL REFERENCES PREFIX_ai_actions(id) ON DELETE CASCADE,
  slack_approver_id uuid NOT NULL REFERENCES PREFIX_slack_approvers(id) ON DELETE CASCADE,
  message_ts text NOT NULL, -- Slack message timestamp for updating
  status approval_status_enum NOT NULL DEFAULT 'Pending',
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);

-- ENGINEERING_DOC_SCHEMA_END
```

---

## Page Specs

#### PAGE: ActivityFeed
- **Route**: /dashboard/activity-feed
- **Table**: PREFIX_ai_actions
- **Fields**:

| Field           | Type       | Description                       |
|-----------------|------------|---------------------------------|
| id              | uuid       | Unique action ID                 |
| user_id         | uuid       | User who triggered the action   |
| agent_id        | uuid       | AI agent source ID              |
| prompt_snippet  | text       | Truncated prompt text            |
| timestamp       | timestamptz| When action occurred             |
| cost_usd        | numeric    | Cost in USD                     |
| approval_status | enum       | Pending, Approved, Rejected     |
| flagged         | boolean    | Whether action is flagged        |

- **Stats Cards**:
  - Total actions today
  - Number of flagged actions
  - Number of approved vs rejected actions
- **CRUD**: Read only (no create/update/delete by user)
- **Icon**: ChatBubbleOvalLeftEllipsis

#### PAGE: CostReport
- **Route**: /dashboard/cost-report
- **Table**: PREFIX_ai_actions
- **Fields**:

| Field       | Type       | Description                     |
|-------------|------------|---------------------------------|
| user_id     | uuid       | User who triggered the action   |
| agent_id    | uuid       | AI agent source ID              |
| cost_usd    | numeric    | Cost in USD                     |
| timestamp   | timestamptz| Action timestamp                |

- **Stats Cards**:
  - Total cost this month
  - Average cost per agent
  - Top 5 users by spend
- **CRUD**: Read only (aggregated)
- **Icon**: CurrencyDollar

#### PAGE: Approvals
- **Route**: /dashboard/approvals
- **Table**: PREFIX_ai_actions, PREFIX_flagging_rules
- **Fields**:

| Field           | Type       | Description                       |
|-----------------|------------|---------------------------------|
| id              | uuid       | AI action ID                    |
| user_id         | uuid       | User who triggered action       |
| agent_id        | uuid       | AI agent source ID              |
| flag_rule_id    | uuid       | Flagging rule that triggered    |
| timestamp       | timestamptz| When action occurred             |
| approval_status | enum       | Pending, Approved, Rejected     |

- **Stats Cards**:
  - Number of pending approvals
  - Number of approved actions
  - Number of rejected actions
- **CRUD**: Read, Update (approve/reject), Delete flagging rules
- **Icon**: ShieldCheck

---

## venture.config.json

```json VENTURE_CONFIG
{
  "name": "agent-audit",
  "tagline": "Lightweight AI agent governance for mid-market companies",
  "description": "Track, approve, and control AI agent actions and costs with a simple self-serve SaaS tool.",
  "domain": "agent-audit.com",
  "flags": {
    "waitlistMode": false,
    "mvpReady": true
  },
  "brand": {},
  "landing": {
    "headline": "Govern Your AI Agents with Confidence",
    "subheadline": "Real-time audit trails, approvals, and cost tracking for AI workflows.",
    "painStats": [
      {
        "stat": "50%",
        "label": "of AI usage is unapproved"
      }
    ],
    "steps": [
      {
        "title": "Connect Your AI Agents",
        "desc": "Use our API proxy to intercept all AI requests and responses."
      },
      {
        "title": "Monitor Activity",
        "desc": "View searchable, real-time feeds of AI actions and costs."
      },
      {
        "title": "Enforce Compliance",
        "desc": "Create flagging rules and approve actions via Slack notifications."
      }
    ],
    "painPoints": [
      "Lack of visibility into AI agent actions",
      "Uncontrolled AI spending and compliance risks",
      "Complex enterprise tools that are slow to deploy"
    ],
    "pricing": [
      {
        "plan": "Starter",
        "price": "$29",
        "period": "/mo",
        "desc": "Up to 5 AI agents, 90-day logs, basic dashboards",
        "features": [
          "Up to 5 AI agent sources",
          "90-day log retention",
          "Basic activity feed dashboard",
          "Cost and usage reporting"
        ],
        "highlighted": false
      },
      {
        "plan": "Growth",
        "price": "$49",
        "period": "/mo",
        "desc": "Up to 25 AI agents, 1-year logs, approval workflows, Slack notifications",
        "features": [
          "Up to 25 AI agent sources",
          "1-year log retention",
          "Approval workflows with flagging rules",
          "Slack DM notifications for approvals"
        ],
        "highlighted": true
      },
      {
        "plan": "Compliance",
        "price": "$99",
        "period": "/mo",
        "desc": "Unlimited agents, custom log retention, SOC 2 export, API access",
        "features": [
          "Unlimited AI agent sources",
          "Custom log retention",
          "SOC 2 audit log export",
          "API access for integrations"
        ],
        "highlighted": false
      }
    ],
    "finalCta": {
      "headline": "Start governing your AI agents today",
      "subheadline": "Sign up now and get full control without complexity."
    }
  },
  "dashboard": {
    "navItems": [
      {
        "label": "Dashboard",
        "href": "/dashboard",
        "icon": "LayoutDashboard"
      },
      {
        "label": "Activity Feed",
        "href": "/dashboard/activity-feed",
        "icon": "ChatBubbleOvalLeftEllipsis"
      },
      {
        "label": "Cost Report",
        "href": "/dashboard/cost-report",
        "icon": "CurrencyDollar"
      },
      {
        "label": "Approvals",
        "href": "/dashboard/approvals",
        "icon": "ShieldCheck"
      },
      {
        "label": "Settings",
        "href": "/dashboard/settings",
        "icon": "Settings"
      }
    ],
    "features": [
      {
        "name": "Activity Feed",
        "slug": "activity-feed",
        "description": "View real-time searchable feed of AI agent actions.",
        "table": "PREFIX_ai_actions",
        "fields": [
          {
            "name": "prompt_snippet",
            "type": "text",
            "label": "Prompt Snippet",
            "required": true
          },
          {
            "name": "timestamp",
            "type": "datetime",
            "label": "Timestamp",
            "required": true
          },
          {
            "name": "cost_usd",
            "type": "float",
            "label": "Cost (USD)",
            "required": true
          },
          {
            "name": "approval_status",
            "type": "enum",
            "label": "Approval Status",
            "required": true
          }
        ],
        "crud": {
          "create": false,
          "read": true,
          "update": false,
          "delete": false
        },
        "stats": [
          {
            "label": "Total Actions Today",
            "field": "count"
          },
          {
            "label": "Flagged Actions",
            "field": "flagged_count"
          },
          {
            "label": "Approved vs Rejected",
            "field": "approval_status_counts"
          }
        ],
        "defaultSort": "timestamp DESC",
        "searchable": ["prompt_snippet", "user_id", "agent_id"]
      },
      {
        "name": "Cost Report",
        "slug": "cost-report",
        "description": "Aggregated AI usage costs by user and agent.",
        "table": "PREFIX_ai_actions",
        "fields": [
          {
            "name": "user_id",
            "type": "text",
            "label": "User",
            "required": true
          },
          {
            "name": "agent_id",
            "type": "text",
            "label": "Agent Source",
            "required": true
          },
          {
            "name": "cost_usd",
            "type": "float",
            "label": "Total Cost",
            "required": true
          },
          {
            "name": "timestamp",
            "type": "datetime",
            "label": "Time Period",
            "required": true
          }
        ],
        "crud": {
          "create": false,
          "read": true,
          "update": false,
          "delete": false
        },
        "stats": [
          {
            "label": "Total Cost This Month",
            "field": "sum_cost"
          },
          {
            "label": "Average Cost Per Agent",
            "field": "avg_cost_agent"
          },
          {
            "label": "Top 5 Users by Spend",
            "field": "top_users"
          }
        ],
        "defaultSort": "timestamp DESC",
        "searchable": ["user_id", "agent_id"]
      },
      {
        "name": "Approvals",
        "slug": "approvals",
        "description": "Manage flagged AI actions and approval workflow.",
        "table": "PREFIX_ai_actions",
        "fields": [
          {
            "name": "id",
            "type": "text",
            "label": "Action ID",
            "required": true
          },
          {
            "name": "user_id",
            "type": "text",
            "label": "User",
            "required": true
          },
          {
            "name": "agent_id",
            "type": "text",
            "label": "Agent Source",
            "required": true
          },
          {
            "name": "flag_rule_id",
            "type": "text",
            "label": "Flagging Rule",
            "required": false
          },
          {
            "name": "timestamp",
            "type": "datetime",
            "label": "Timestamp",
            "required": true
          },
          {
            "name": "approval_status",
            "type": "enum",
            "label": "Approval Status",
            "required": true
          }
        ],
        "crud": {
          "create": true,
          "read": true,
          "update": true,
          "delete": true
        },
        "stats": [
          {
            "label": "Pending Approvals",
            "field": "pending_count"
          },
          {
            "label": "Approved Actions",
            "field": "approved_count"
          },
          {
            "label": "Rejected Actions",
            "field": "rejected_count"
          }
        ],
        "defaultSort": "timestamp DESC",
        "searchable": ["user_id", "agent_id", "flag_rule_id"]
      }
    ]
  }
}
```

---

## Implementation Roadmap

### Phase 1 — MVP Build (Month 1)

**Pages/Components to Build:**
- /dashboard/activity-feed (ActivityFeed page)
- /dashboard/cost-report (CostReport page)
- /dashboard/approvals (Approvals page)
- /dashboard/settings (basic user settings)
- /intercept/openai (API proxy endpoint to capture AI agent requests/responses)
- Auth pages (sign up, sign in with Supabase Auth: magic link + password)
- Pricing and billing pages (Stripe Checkout integration)
- Email notifications via Resend for signup and billing

**Database Tables Needed:**
- PREFIX_users
- PREFIX_ai_agents
- PREFIX_ai_actions
- PREFIX_flagging_rules
- PREFIX_slack_approvers (initial empty, optional)
- PREFIX_slack_notifications (initial empty)

**External Integrations Required:**
- Supabase Auth for user management
- Supabase PostgreSQL for data storage
- Stripe Checkout + Customer Portal + webhooks for payments
- Resend for transactional emails

**Definition of "Shippable":**
- API proxy endpoint securely accepts and stores AI agent actions with metadata
- Activity Feed page displays real-time actions with filters and pagination
- Cost Report page shows aggregated cost data with charts and CSV export
- Approvals page allows flagging rules creation and manual approval/rejection
- Stripe billing fully functional with Starter and Growth plans
- User authentication and onboarding flows complete
- Basic UI styling with Tailwind CSS + shadcn/ui components
- Deployment on Vercel with environment variables configured

---

### Phase 2 — Traction Features (Month 3)

**New Pages/Components:**
- Slack integration setup page in /dashboard/settings for approver configuration
- Slack DM notification service for flagged actions with Accept/Reject buttons
- Enhanced flagging rules UI with real-time application to incoming actions
- Export CSV reports for cost and audit logs

**Schema Migrations Needed:**
- Add columns to PREFIX_flagging_rules for more complex filters if needed
- Add indexes on PREFIX_ai_actions.timestamp and approval_status for performance

**API Endpoints to Add:**
- Slack webhook endpoint to receive approval responses and update approval status
- Flagging rules CRUD API with real-time validation
- CSV export endpoints for cost reports and audit logs

---

### Phase 3 — Growth Features (Month 6)

**Performance Work:**
- Implement caching layers for dashboard queries (e.g., Redis or Supabase Edge functions)
- Optimize database queries with materialized views or summary tables for cost reports

**New Integrations:**
- Add optional OAuth login providers via Supabase Auth (Google, GitHub)
- Add webhook system for external integrations (e.g., notify other systems on approvals)

**Analytics/Observability:**
- Add usage metrics tracking (number of intercepted actions per user, approval workflow stats)
- Integrate error reporting and monitoring (e.g., Sentry)

---

### Phase 4 — Scale Features (Month 9)

**Enterprise Features:**
- Add roles and permissions schema (PREFIX_roles, PREFIX_user_roles)
- Add audit log table for all user and system actions
- Implement export jobs for SOC 2 audit log export (background processing)

**Infrastructure:**
- Job queue and background workers for processing flagging rules and Slack notifications
- Webhook delivery retries and dead letter queue

**Security Hardening:**
- Enforce stricter API rate limits and IP whitelisting for proxy endpoint
- Add encryption at rest for sensitive data
- Security audit and penetration testing

---

### Phase 5 — Platform Features (Month 12)

**Public API Design:**
- Design and document RESTful API for AI action ingestion and reporting

**Webhook System:**
- Full webhook management UI and delivery status tracking

**Multi-tenant Improvements:**
- Support multiple organizations per account with scoped data access

**Integration Marketplace:**
- Build UI and backend to support third-party integrations (Zapier, Slack advanced, etc.)

---

# Engineering Design Doc End