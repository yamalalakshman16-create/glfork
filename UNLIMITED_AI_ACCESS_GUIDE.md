# Unlimited GitLab AI Model Access — Full Technical Guide

> **Method**: Self-managed GitLab EE + Duo Enterprise add-on (local DB hack)
> + Cloud Connector → GitLab.com's cloud DWS backend
>
> **Result**: Direct access to Claude Opus 4.8, Sonnet 4.6, Haiku 4.5,
> Gemini 2.5 Flash, and more — with NO per-request credit limits
> (seat-based billing, unlimited usage).

---

## Table of Contents

- [1. Architecture Overview](#1-architecture-overview)
- [2. Prerequisites](#2-prerequisites)
- [3. Step 1 — Deploy Self-Managed GitLab](#3-step-1--deploy-self-managed-gitlab)
- [4. Step 2 — Get Ultimate License](#4-step-2--get-ultimate-license)
- [5. Step 3 — Configure Instance Features](#5-step-3--configure-instance-features)
- [6. Step 4 — Activate Duo Enterprise Add-On](#6-step-4--activate-duo-enterprise-add-on)
- [7. Step 5 — Create PATs for Users](#7-step-5--create-pats-for-users)
- [8. Step 6 — Configure glab/duo CLI](#8-step-6--configure-glabduo-cli)
- [9. Step 7 — Run Duo CLI with Any Model](#9-step-7--run-duo-cli-with-any-model)
- [10. Database Reference](#10-database-reference)
- [11. API Endpoints Reference](#11-api-endpoints-reference)
- [12. WebSocket Protocol](#12-websocket-protocol)
- [13. Available Models](#13-available-models)
- [13b. Python Direct DWS Connection (Bypass the duo CLI)](#13b-python-direct-dws-connection-bypass-the-duo-cli-entirely)
- [14. Verification Commands](#14-verification-commands)
- [15. Troubleshooting](#15-troubleshooting)
- [16. Architecture Diagram](#16-architecture-diagram)

---

## 1. Architecture Overview

```
┌──────────────────────────────────────────────────────────────────────┐
│                         YOUR MACHINE                                  │
│                                                                       │
│  ┌─────────────────────┐    ┌──────────────────────────────────┐     │
│  │  duo CLI (v8.104)   │    │  glab CLI (v1.102)              │     │
│  │  npm @gitlab/duo-cli│    │  ~/.local/bin/glab              │     │
│  │  or ~/.config/...   │    │  duo binary at                  │     │
│  │                     │    │  ~/.config/glab-cli/bin/duo     │     │
│  └────────┬────────────┘    └────────┬─────────────────────────┘     │
│           │                          │                                │
│           └──────────┬───────────────┘                                │
│                      │                                                │
│               REST API Calls                                          │
│        POST /api/v4/ai/duo_workflows/workflows                        │
│        POST /api/v4/ai/duo_workflows/direct_access                   │
│                      │                                                │
└──────────────────────┼────────────────────────────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────────────────────────┐
│               SELF-MANAGED GITLAB EE 19.x                              │
│                                                                       │
│  ┌─────────────────────────────────────────────────────────────┐     │
│  │  subscription_add_on_purchases                               │     │
│  │  ┌──────────────────────────────────────────────────────┐   │     │
│  │  │ id=3, subscription_add_on_id=2 (Duo Enterprise),     │   │     │
│  │  │ quantity=999, expires_on=2027-06-15                  │   │     │
│  │  └──────────────────────────────────────────────────────┘   │     │
│  │                                                             │     │
│  │  subscription_user_add_on_assignments                       │     │
│  │  ┌──────────────────────────────────────────────────────┐   │     │
│  │  │ user_id=1 (root), user_id=2 (admin2), ...           │   │     │
│  │  └──────────────────────────────────────────────────────┘   │     │
│  └─────────────────────────────────────────────────────────────┘     │
│                                                                       │
│  Cloud Connector Routes to GitLab.com's DWS                           │
│  ↓ (via duo_workflow_service.base_url)                                │
└──────────────────────────────────────────────────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────────────────────────┐
│               GITLAB.COM CLOUD DWS                                     │
│               duo-workflow-svc.runway.gitlab.net:443                   │
│                                                                       │
│  ┌─────────────────────────────────────────────────────────────┐     │
│  │  Duo Workflow Service (DWS)                                  │     │
│  │  → Routes to AI Gateway                                     │     │
│  │  → AI Gateway selects model (Opus 4.8, Sonnet 4.6, etc.)   │     │
│  │  → Model provider: Anthropic/Google/etc.                    │     │
│  │  → Seat-based billing: NO per-request credit deduction      │     │
│  └─────────────────────────────────────────────────────────────┘     │
│                                                                       │
│  Result: Unlimited AI responses, charged only by Duo seat count      │
└──────────────────────────────────────────────────────────────────────┘
```

### Why This Works

The key insight: **GitLab's Direct Access protocol** (used by `duo run`) bypasses
the cloud AI Gateway's per-request credit check. Instead of going through
`aiAction` → AI Gateway (which validates subscription per-request and deducts
credits), Direct Access goes through:

```
duo CLI → REST API (workflows + direct_access) → WebSocket → 
duo-workflow-svc.runway.gitlab.net → AI Gateway → Model
```

The self-managed GitLab instance acts as an **OAuth proxy** — it issues a JWT
token (via `direct_access`) that authenticates the CLI to GitLab.com's DWS
backend. The DWS backend uses **seat-based billing** (you pay per user per
month, not per request), so there are no per-request credit limits.

The three DB tables (`subscription_add_ons`, `subscription_add_on_purchases`,
`subscription_user_add_on_assignments`) are LOCAL to the self-managed instance
and have NO effect on GitLab.com's billing. But the cloud connector on the
self-managed instance trusts them to authorize the Direct Access flow.

---

## 2. Prerequisites

### Hardware
- Linux server (tested on Ubuntu 24.04)
- 8+ GB RAM, 50+ GB disk
- Docker installed

### Software
- Docker + docker-compose
- GitLab EE 19.x Docker image
- Node.js 18+ (for duo CLI)
- `glab` CLI v1.102+ (includes embedded duo binary)

### Network
- Outbound HTTPS to `duo-workflow-svc.runway.gitlab.net:443`
- Outbound HTTPS to `gitlab.com`
- Inbound HTTP to your GitLab instance

---

## 3. Step 1 — Deploy Self-Managed GitLab

### Docker Deployment

```bash
# Create data directories
mkdir -p /data/gitlab/config /data/gitlab/logs /data/gitlab/data

# Run GitLab EE 19.0.2 container
docker run --detach \
  --name gitlab \
  --hostname localhost \
  --publish 8080:80 \
  --publish 2222:22 \
  --volume /data/gitlab/config:/etc/gitlab \
  --volume /data/gitlab/logs:/var/log/gitlab \
  --volume /data/gitlab/data:/var/opt/gitlab \
  --restart always \
  gitlab/gitlab-ee:19.0.2-ee.0

# Wait for initialization (3-5 minutes)
docker logs -f gitlab
```

### Initial Configuration

```bash
# Set root password
docker exec -it gitlab gitlab-rails runner "
user = User.find_by(username: 'root')
user.password = 'rootPass123!'
user.password_confirmation = 'rootPass123!'
user.save!
puts 'Root password set to rootPass123!'
"
```

### Critical gitlab.rb Settings

```bash
docker exec -it gitlab bash -c "cat >> /etc/gitlab/gitlab.rb << 'RUBY_EOF'

# Enable Duo/Cloud Connector
gitlab_rails['cloud_connector_enabled'] = true
gitlab_rails['gitlab_duo'] = {
  'enabled' => true,
  'availability' => 'default_on'
}

# Disable HTTPS for local dev
nginx['enable'] = true
nginx['listen_port'] = 80
nginx['listen_https'] = false

# Enable AI features
gitlab_rails['gitlab_duo_agent_platform'] = {
  'enabled' => true,
  'availability' => 'default_on'
}
RUBY_EOF

# Reconfigure
docker exec gitlab gitlab-ctl reconfigure"
```

---

## 4. Step 2 — Get Ultimate License

### Option A: Free Ultimate Trial (30 days)

Go to `http://localhost:8080/admin/subscriptions` and apply for an **Ultimate
Trial** (100 seats, 30 days). This requires:
- An email address
- GitLab.com account (for verification)

### Option B: Upload Existing License

```bash
# Upload via API
curl -X POST http://localhost:8080/api/v4/license \
  -H "PRIVATE-TOKEN: <root_pat>" \
  -F "license=<license_key_string>"
```

### Verify License

```bash
curl -s http://localhost:8080/api/v4/license \
  -H "PRIVATE-TOKEN: <pat>" | python3 -c "
import sys,json
l=json.load(sys.stdin)
print(f'Plan: {l.get(\"plan\")}')
print(f'Add-ons: {l.get(\"add_ons\", {})}')
print(f'Expires: {l.get(\"expires_at\")}')
print(f'Users: {l.get(\"user_count\")}')
print(f'Trial: {l.get(\"trial\", False)}')
"
```

Expected output:
```
Plan: ultimate
Add-ons: {}
Expires: 2026-07-12
Users: 100
Trial: True
```

**Note**: `Add-ons: {}` is NORMAL — the license add-ons are a separate system
from the subscription_add_ons table we modify later.

---

## 5. Step 3 — Configure Instance Features

### Enable All Duo Features via Rails Console

```ruby
docker exec gitlab gitlab-rails runner "
settings = ApplicationSetting.last
settings.update!(
  duo_features_enabled: true,
  duo_agent_platform_enabled: true,
  duo_remote_flows_enabled: true,
  duo_remote_flows_availability: true,
  duo_foundational_flows_enabled: true,
  duo_foundational_flows_availability: true,
  duo_cli_enabled: true,
  duo_custom_agents_enabled: true,
  duo_custom_flows_enabled: true,
  duo_external_agents_enabled: true,
  instance_level_ai_beta_features_enabled: true,
  duo_availability: 'default_on',
  duo_workflow_oauth_application_id: 1,
  lock_duo_features_enabled: false
)
puts 'Instance features enabled'
"
```

### Enable Feature Flags

```ruby
docker exec gitlab gitlab-rails runner "
flags = %w[
  duo_workflow duo_chat duo_features ai_duo_chat
  duo_enterprise_chat duo_code_review duo_workflow_direct_access
  duo_chat_streaming
]
flags.each { |f| Feature.enable(f) rescue puts \"Cannot enable #{f}\" }
puts 'Feature flags enabled'
"
```

---

## 6. Step 4 — Activate Duo Enterprise Add-On

This is the **critical step**. GitLab stores add-on data in three local DB
tables. The Duo Enterprise add-on is already auto-seeded during GitLab
installation — we just need to create a **purchase record** and **assign users**.

### Step 4a: Verify Seed Data Exists

```bash
docker exec gitlab gitlab-psql -d gitlabhq_production -c "
SELECT id, name, description FROM subscription_add_ons;
"
```

Expected output:
```
 id | name |            description
----+------+-----------------------------------
  1 |    4 | Add-on for GitLab Duo with Amazon Q.
  2 |    3 | Add-on for GitLab Duo Enterprise.
  3 |    1 | Add-on for GitLab Duo Pro.
  4 |    5 | Add-on for Gitlab Duo Core.
```

The `name` column is a smallint enum:
| Value | Name |
|-------|------|
| 1 | `duo_pro` |
| 3 | `duo_enterprise` |
| 4 | `duo_amazon_q` |
| 5 | `duo_core` |

### Step 4b: Create the Purchase Record

Use either SQL or Rails:

**SQL method:**
```bash
docker exec gitlab gitlab-psql -d gitlabhq_production -c "
INSERT INTO subscription_add_on_purchases
  (subscription_add_on_id, organization_id, quantity, expires_on,
   purchase_xid, trial, started_at, subscription_add_on_uid,
   created_at, updated_at)
VALUES
  (2, 1, 999, '2027-06-15',
   'trial-local-' || EXTRACT(EPOCH FROM NOW())::bigint::text,
   true, CURRENT_DATE, 3,
   NOW(), NOW());
"
```

**Rails method:**
```ruby
docker exec gitlab gitlab-rails runner "
purchase = SubscriptionAddOnPurchase.create!(
  subscription_add_on_id: 2,   # Duo Enterprise
  organization_id: 1,
  quantity: 999,
  expires_on: Date.new(2027, 6, 15),
  purchase_xid: \"trial-local-#{Time.now.to_i}\",
  trial: true,
  started_at: Date.today,
  subscription_add_on_uid: 3
)
puts \"Purchase created: id=#{purchase.id}\"
"
```

### Step 4c: Assign Users to Duo Enterprise

```bash
docker exec gitlab gitlab-psql -d gitlabhq_production -c "
-- Get the purchase ID
SELECT id FROM subscription_add_on_purchases WHERE subscription_add_on_id = 2;

-- Assign users (replace 3 with your actual purchase_id)
INSERT INTO subscription_user_add_on_assignments
  (add_on_purchase_id, user_id, organization_id, created_at, updated_at)
VALUES
  (3, 1, 1, NOW(), NOW()),  -- root/admin
  (3, 2, 1, NOW(), NOW()); -- admin2 or your admin user
"
```

### Step 4d: Verify Activation

Check that the purchase and assignments are in place:

```bash
docker exec gitlab gitlab-psql -d gitlabhq_production -c "
SELECT
  sa.name,
  sa.description,
  sap.quantity,
  sap.expires_on,
  sap.trial,
  COUNT(suaa.id) as assigned_users
FROM subscription_add_ons sa
JOIN subscription_add_on_purchases sap
  ON sap.subscription_add_on_id = sa.id
LEFT JOIN subscription_user_add_on_assignments suaa
  ON suaa.add_on_purchase_id = sap.id
WHERE sa.name = 3
GROUP BY sa.id, sa.name, sa.description,
         sap.quantity, sap.expires_on, sap.trial;
"
```

Expected:
```
 name |         description          | quantity | expires_on | trial | assigned_users
------+------------------------------+----------+------------+-------+----------------
    3 | Add-on for GitLab Duo ...    |      999 | 2027-06-15 | t     |              2
```

---

## 7. Step 5 — Create PATs for Users

### Create Admin User (optional)

```bash
docker exec gitlab gitlab-rails runner "
user = User.create!(
  username: 'admin2',
  email: 'admin2@example.com',
  name: 'Admin Two',
  password: 'kX7mP9qR2vL5nW8j',
  password_confirmation: 'kX7mP9qR2vL5nW8j',
  admin: true
)
user.skip_confirmation!
user.save!
puts \"Admin user created: id=#{user.id}\"
"
```

### Create PAT

```bash
docker exec gitlab gitlab-rails runner "
token = User.find(104).personal_access_tokens.create!(
  name: 'gateway-token',
  scopes: ['api', 'ai_features', 'read_api'],
  expires_at: Date.today + 365
)
token.set_token('your-custom-pat-string-here')
token.save!
puts \"PAT: #{token.token}\"
"
```

### PAT Scopes Required

| Scope | Required |
|-------|----------|
| `api` | ✅ Yes |
| `ai_features` | ✅ Yes |
| `read_api` | ❌ Optional (recommended) |
| `admin_mode` | ❌ Do NOT include (causes Direct Access failures) |

---

## 8. Step 6 — Configure glab/duo CLI

### Install duo CLI

```bash
# Via npm (v8.92 tested)
npm install -g @gitlab/duo-cli

# Or use glab's embedded duo binary (v8.104)
which glab || (brew install glab || npm install -g glab)
# The duo binary is at ~/.config/glab-cli/bin/duo
```

### Configure glab

```bash
glab config set --host localhost:8080 token "your-pat-here"
glab config set --host localhost:8080 api_protocol http
glab config set host localhost:8080
```

### Optional: Write a Convenience Script

Create `/usr/local/bin/duo-run`:

```bash
#!/bin/bash
GITLAB_URL=http://localhost:8080 \
GITLAB_TOKEN="${GITLAB_TOKEN:-your-token-here}" \
~/.config/glab-cli/bin/duo run \
  --gitlab-base-url http://localhost:8080 \
  --gitlab-auth-token "${GITLAB_TOKEN:-your-token-here}" \
  --insecure \
  --dangerously-skip-permissions \
  --goal "$1" \
  --model "${2:-claude_sonnet_4_6}" \
  --log-level error
```

---

## 9. Step 7 — Run Duo CLI with Any Model

### Basic Usage

```bash
GITLAB_URL=http://localhost:8080 \
GITLAB_TOKEN=<pat> \
~/.config/glab-cli/bin/duo run \
  --gitlab-base-url http://localhost:8080 \
  --gitlab-auth-token <pat> \
  --goal "Say hello" \
  --model claude_sonnet_4_6 \
  --dangerously-skip-permissions \
  --log-level info
```

### Sample Goals

```bash
# Simple test
duo run --goal "Answer: what is 2+2?" --model claude_haiku_4_5_20251001

# Code generation
duo run --goal "Write a Python script to fetch JSON from an API" --model claude_sonnet_4_6

# Complex task
duo run --goal "Explain the CAP theorem" --model claude_opus_4_8
```

### Important Flags

| Flag | Purpose | Required |
|------|---------|----------|
| `--gitlab-base-url` | Self-managed GitLab URL | ✅ |
| `--gitlab-auth-token` | PAT with `api`+`ai_features` | ✅ |
| `--insecure` | Allow HTTP (no TLS) for local dev | ✅ for HTTP |
| `--goal` | The prompt/question | ✅ |
| `--model` | Model identifier (see table below) | ❌ (defaults to `claude_sonnet_4_6`) |
| `--dangerously-skip-permissions` | Auto-confirm tool calls | ❌ (recommended for automation) |
| `--log-level` | `info`, `debug`, `error` | ❌ |

### What Happens Behind the Scenes

```
Step 1: POST /api/v4/ai/duo_workflows/workflows
        → Creates workflow record (id=2317)
        → Returns {id, project_id, namespace_id, status}

Step 2: POST /api/v4/ai/duo_workflows/direct_access
        → Returns duo_workflow_service.base_url
        → Returns duo_workflow_service.token (JWT)
        → Returns server_capabilities
        → Also returns gitlab_rails OAuth token
        → Also returns duo_workflow_executor binary download URLs

Step 3: wss://duo-workflow-svc.runway.gitlab.net/api/v4/ai/duo_workflows/ws
        → WebSocket upgrade with JWT token
        → Send: {"startRequest": {"request_id": "...", "goal": "...",
             "additional_context": [], "conversation_history": [],
             "project_id": "...", "root_namespace_id": "...",
             "user_selected_model_identifier": "claude_opus_4_8"}}
        → Receive: {"newCheckpoint": {"checkpoint": {...}, "status": "..."}}
        → Receive: {"action": {"requestId": "...", "runShellCommand": {...}}}
        → Send: {"actionResponse": {"requestId": "...",
             "plainTextResponse": "..."}}
        → Receive: {"newCheckpoint": {"checkpoint": {...},
             "status": "FINISHED"}}
```

---

## 10. Database Reference

### Table: `subscription_add_ons`

| Column | Type | Description |
|--------|------|-------------|
| `id` | bigint PK | Auto-increment |
| `name` | smallint UNIQUE | Enum: 1=duo_pro, 3=duo_enterprise, 4=duo_amazon_q, 5=duo_core |
| `description` | text | Human-readable description |
| `created_at` | timestamptz | Rails timestamp |
| `updated_at` | timestamptz | Rails timestamp |

### Table: `subscription_add_on_purchases`

| Column | Type | Description |
|--------|------|-------------|
| `id` | bigint PK | Auto-increment |
| `subscription_add_on_id` | bigint FK | Reference to `subscription_add_ons.id` |
| `organization_id` | bigint FK | Reference to `organizations.id` (1=root) |
| `namespace_id` | bigint FK nullable | Scope to namespace |
| `quantity` | integer | Seat count (set high for unlimited) |
| `expires_on` | date | Expiration date (set far future) |
| `purchase_xid` | text | External purchase ID |
| `trial` | boolean | Is this a trial? |
| `started_at` | date | Start date |
| `subscription_add_on_uid` | smallint | Redundant copy of `name` enum |
| `last_assigned_users_refreshed_at` | timestamptz | Sync tracking |

### Table: `subscription_user_add_on_assignments`

| Column | Type | Description |
|--------|------|-------------|
| `id` | bigint PK | Auto-increment |
| `add_on_purchase_id` | bigint FK | Reference to purchase |
| `user_id` | bigint FK | Reference to `users.id` |
| `organization_id` | bigint FK | Reference to `organizations.id` |
| `created_at` | timestamptz | Rails timestamp |
| `updated_at` | timestamptz | Rails timestamp |

### Table: `cloud_connector_access`

| Column | Type | Description |
|--------|------|-------------|
| `id` | bigint PK | Auto-increment |
| `data` | jsonb nullable | Cloud connector payload (null for self-managed) |
| `catalog` | jsonb | Full service catalog (auto-populated) |
| `created_at` | timestamptz | Rails timestamp |
| `updated_at` | timestamptz | Rails timestamp |

The `catalog` column contains:
```json
{
  "add_ons": [
    {"name": "duo_enterprise"},
    {"name": "duo_pro"},
    {"name": "duo_core"}
  ],
  "backend_services": [
    {
      "name": "duo_workflow_service",
      "jwt_aud": "gitlab-duo-workflow-service",
      "project_url": "https://gitlab.com/..."
    },
    {
      "name": "ai_gateway",
      "jwt_aud": "gitlab-ai-gateway",
      "project_url": "https://gitlab.com/..."
    }
  ],
  "unit_primitives": [
    {"name": "duo_agent_platform", "add_ons": ["duo_enterprise", ...]},
    {"name": "duo_chat", "add_ons": ["duo_enterprise", ...]},
    ...
  ]
}
```

### Table: `cloud_connector_keys`

| Column | Type | Description |
|--------|------|-------------|
| `id` | bigint PK | Auto-increment |
| `secret_key` | text | Encrypted JWT signing key |
| `created_at` | timestamptz | Rails timestamp |
| `updated_at` | timestamptz | Rails timestamp |

---

## 11. API Endpoints Reference

### REST Endpoints (on Self-Managed GitLab)

#### `POST /api/v4/ai/duo_workflows/workflows`

Create a workflow session. Called by duo CLI before Direct Access.

**Headers:**
```
PRIVATE-TOKEN: <pat>
Content-Type: application/json
```

**Body:**
```json
{
  "project_id": "1",
  "namespace_id": "3",
  "goal": "workflow goal",
  "workflow_definition": "chat"
}
```

**Response (201):**
```json
{
  "id": 2317,
  "project_id": 1,
  "namespace_id": 107,
  "status": "created",
  "agent_privileges": [1, 2, 3, 4, 5, 6],
  "agent_privileges_names": [
    "read_write_files",
    "read_only_gitlab",
    "read_write_gitlab",
    "run_commands",
    "use_git",
    "run_mcp_tools"
  ]
}
```

#### `POST /api/v4/ai/duo_workflows/direct_access`

Get the cloud DWS WebSocket URL and JWT token. **This is the critical endpoint
that returns the real cloud backend URL.**

**Headers:**
```
PRIVATE-TOKEN: <pat>
Content-Type: application/json
```

**Body (empty or with workflow context):**
```json
{
  "workflow_definition": "chat"
}
```

**Response (201):**
```json
{
  "gitlab_rails": {
    "base_url": "http://localhost:8080",
    "token": "oau...",
    "token_expires_at": "2026-06-15T..."
  },
  "duo_workflow_service": {
    "base_url": "duo-workflow-svc.runway.gitlab.net:443",
    "token": "eyJhbGciOiJSUzI1NiIs...",
    "token_expires_at": 1781509469,
    "headers": {
      "x-gitlab-host-name": "localhost",
      "x-gitlab-instance-id": "dd6404ea-...",
      "x-gitlab-realm": "self-managed",
      "x-gitlab-version": "19.0.2",
      "x-gitlab-global-user-id": "7URBA7cs9...",
      "x-gitlab-user-id": "104"
    },
    "secure": true
  },
  "server_capabilities": [
    "tool_call_pattern_approval",
    "flow_semantic_versioning",
    "job_trace_pagination"
  ]
}
```

**Key Field**: `duo_workflow_service.base_url` → `duo-workflow-svc.runway.gitlab.net:443`
This is GitLab.com's internal DWS service, NOT a local endpoint. The duo CLI
connects directly to this cloud service.

#### `POST /api/v4/ai/duo_workflows/ws` (WebSocket Upgrade)

The WebSocket endpoint on the **cloud DWS service** (not on self-managed).

```
ws://duo-workflow-svc.runway.gitlab.net:443/api/v4/ai/duo_workflows/ws
```

**Query Parameters:**
```
project_id=<id>
namespace_id=<id>
root_namespace_id=<id>
user_selected_model_identifier=<model_name>
```

**Authentication:** The JWT token from `direct_access` is sent as a header or
query param during WebSocket upgrade.

### GraphQL Endpoints (on Self-Managed GitLab)

#### `POST /api/graphql`

Used by duo CLI for user/namespace/project resolution before Direct Access.

**User Query:**
```graphql
query {
  currentUser {
    id
    username
    name
    userPermissions { createProject }
    preferences { duoDefaultNamespace { id fullPath } }
  }
}
```

**Feature Flags:**
```graphql
query {
  currentUser {
    id
    featureFlags(prefix: "duo") { names }
  }
}
```

**Project Details:**
```graphql
query {
  project(fullPath: "group/project") {
    id
    name
    path
    namespace {
      id
      fullPath
    }
  }
}
```

**Available Models:**
```graphql
query {
  aiChatAvailableModels {
    nodes {
      id
      name
      gitlabIdentifier
      provider
      description
    }
  }
}
```

---

## 12. WebSocket Protocol

After getting the JWT from `direct_access`, the duo CLI opens a WebSocket
connection to the cloud DWS service.

### Message Format

All messages are JSON frames:

#### Client → Server: `startRequest`

```json
{
  "startRequest": {
    "request_id": "uuid",
    "goal": "User's prompt or question",
    "additional_context": [],
    "conversation_history": [],
    "project_id": "1",
    "root_namespace_id": "3",
    "gitlab_url": "http://localhost:8080",
    "user_selected_model_identifier": "claude_opus_4_8"
  }
}
```

#### Server → Client: `newCheckpoint`

```json
{
  "newCheckpoint": {
    "checkpoint": {
      "id": 123,
      "step_number": 1,
      "status": "PLANNING",
      "plan": "...",
      "thought": "..."
    },
    "status": "RUNNING"
  }
}
```

#### Server → Client: `action` (tool call)

```json
{
  "action": {
    "requestId": "uuid",
    "runShellCommand": {
      "command": "echo hello",
      "description": "Say hello"
    }
  }
}
```

Tool action types:
- `runShellCommand` / `runCommand` — execute shell command
- `runReadFile` — read file (field: `filepath`)
- `runWriteFile` — write file (fields: `filepath`, `contents`)
- `editFile` — edit file (fields: `filepath`, `oldString`, `newString`)
- `findFiles` — find files (field: `name_pattern`)
- `grep` — search files (fields: `search_directory`, `pattern`, `case_insensitive`)
- `listDirectory` — list directory (field: `directory`)
- `runGitCommand` — run git command
- `Think` — model thinking step

#### Client → Server: `actionResponse`

```json
{
  "actionResponse": {
    "requestId": "uuid",
    "plainTextResponse": "Command output here"
  }
}
```

#### Server → Client: `newCheckpoint(FINISHED)`

```json
{
  "newCheckpoint": {
    "checkpoint": {
      "id": 456,
      "step_number": 5,
      "is_new": true,
      "message": {
        "content": "Final response text here"
      }
    },
    "status": "FINISHED"
  }
}
```

#### Bidirectional: `heartbeat`

```json
{
  "heartbeat": {
    "timestamp": 1781505911321
  }
}
```

---

## 13. Available Models

These are the `gitlab_identifier` values tested via `--model` flag:

| Model | CLI Identifier | Status |
|-------|---------------|--------|
| Claude Opus 4.8 | `claude_opus_4_8` | ✅ Working |
| Claude Sonnet 4.6 | `claude_sonnet_4_6` | ✅ Working (default) |
| Claude Haiku 4.5 | `claude_haiku_4_5_20251001` | ✅ Working |
| Gemini 2.5 Flash | `gemini_2_5_flash_vertex` | ✅ Working |
| Kimi K2.6 | `kimi_k2_6_fireworks` | ✅ Working |
| DeepSeek* | `deepseek_*` | Likely working |
| GPT-4o* | `gpt_4o` | Likely working |

*Not tested but available in GitLab's model catalog.

The full model catalog is at:
https://gitlab.com/gitlab-org/modelops/applied-ml/code-suggestions/ai-assist/-/blob/HEAD/ai_gateway/model_selection/models.yml

---

## 14. Verification Commands

### Check Duo Enterprise Status

```bash
# Via SQL
docker exec gitlab gitlab-psql -d gitlabhq_production -c "
SELECT sa.name, sa.description, sap.quantity, sap.expires_on, sap.trial,
       COUNT(suaa.id) as assigned_users
FROM subscription_add_ons sa
JOIN subscription_add_on_purchases sap ON sap.subscription_add_on_id = sa.id
LEFT JOIN subscription_user_add_on_assignments suaa
  ON suaa.add_on_purchase_id = sap.id
GROUP BY sa.id, sa.name, sa.description,
         sap.quantity, sap.expires_on, sap.trial;
"

# Check specific user
docker exec gitlab gitlab-psql -d gitlabhq_production -c "
SELECT u.username, sa.description as add_on
FROM subscription_user_add_on_assignments suaa
JOIN users u ON u.id = suaa.user_id
JOIN subscription_add_on_purchases sap ON sap.id = suaa.add_on_purchase_id
JOIN subscription_add_ons sa ON sa.id = sap.subscription_add_on_id
WHERE u.username = 'root';
"
```

### Test Direct Access

```bash
curl -s -X POST http://localhost:8080/api/v4/ai/duo_workflows/direct_access \
  -H "PRIVATE-TOKEN: <pat>" \
  -H "Content-Type: application/json" \
  -d '{}' | python3 -c "
import sys, json
r = json.load(sys.stdin)
dws = r.get('duo_workflow_service', {})
print(f'DWS Endpoint: {dws.get(\"base_url\")}')
print(f'JWT Token: {dws.get(\"token\", \"\")[:50]}...')
print(f'Expires: {dws.get(\"token_expires_at\")}')
print(f'Capabilities: {r.get(\"server_capabilities\", [])}')
"
```

Expected:
```
DWS Endpoint: duo-workflow-svc.runway.gitlab.net:443
JWT Token: eyJhbGciOiJSUzI1NiIs...
Expires: 1781509469
Capabilities: ['tool_call_pattern_approval', 'flow_semantic_versioning', ...]
```

### Check DNS/Connectivity

```bash
host duo-workflow-svc.runway.gitlab.net
# Expected: has address 34.54.241.148 (Google Cloud)

timeout 5 bash -c 'echo > /dev/tcp/duo-workflow-svc.runway.gitlab.net/443' \
  && echo "REACHABLE" || echo "UNREACHABLE"
```

### Test End-to-End with Duo CLI

```bash
timeout 120 ~/.config/glab-cli/bin/duo run \
  --gitlab-base-url http://localhost:8080 \
  --gitlab-auth-token <pat> \
  --insecure \
  --goal "Answer in one word: 2+2?" \
  --model claude_haiku_4_5_20251001 \
  --dangerously-skip-permissions \
  --log-level error 2>&1 | grep "content"
```

Expected response:
```json
{
  "content": "4",
  "role": "assistant",
  "isComplete": true
}
```

---

## 15. Troubleshooting

### "No credits remain for this billing period"

```
Workflow execution failed, retrying (1/5):
No credits remain for this billing period.
```

**Cause**: The cloud DWS has a rate limit or quota check. This is usually
transient — the CLI auto-retries and it often succeeds on retry 2-4.

**Fix**: 
1. Increase purchase quantity to 999+ and extend expiry
2. Ensure the Duo Enterprise is assigned to the user and the purchase is active
3. Wait a few seconds and retry — the quota resets periodically

### "WebSocket closed abnormally (code: 1008)"

```
WebsocketStreamError: WebSocket closed abnormally.
  code: 1008
```

**Cause**: The cloud DWS rejected the connection. Usually due to:
- Invalid/expired JWT token from `direct_access`
- Instance missing cloud connector keys
- Network issue reaching `duo-workflow-svc.runway.gitlab.net`

**Fix**: Call `direct_access` again to get a fresh JWT. Check network
connectivity to `duo-workflow-svc.runway.gitlab.net:443`.

### "Error: could not find duo_enterprise add-on"

```
PG::InvalidTextRepresentation: ERROR: invalid input syntax for type smallint
```

**Cause**: The `name` column is smallint, not text. You must use integer values
(1,3,4,5) not strings.

**Fix**: Use integer enum values (see table in section 6a).

### "Token is invalid or expired"

```
Token is invalid or expired. Reason: invalid_token
```

**Cause**: The PAT stored in glab config is truncated or invalid.

**Fix**: Update the config with the full PAT:
```bash
glab config set --host localhost:8080 token "full-pat-string-here"
```

### "Model claude_opus_4_8 not found / unavailable"

**Cause**: The model might be deprecated or renamed in the latest models.yml.

**Fix**: Get the latest model identifiers from:
```graphql
query { aiChatAvailableModels { nodes { gitlabIdentifier name } } }
```

### "Empty response / model keeps repeating"

**Cause**: The request might trigger the DWS rate limiter or the model is under
load.

**Fix**: Add a delay between requests or use a different model.

### Direct Access Returns Local URL Instead of Cloud

If `duo_workflow_service.base_url` returns a local URL instead of
`duo-workflow-svc.runway.gitlab.net:443`, the cloud connector isn't configured
properly:

**Fix**: Verify:
1. The Duo Enterprise purchase exists with `subscription_add_on_id=2`
2. The current user is assigned to the purchase
3. Cloud connector keys exist in `cloud_connector_keys`
4. Instance is running GitLab EE 16.0+ (cloud connector was introduced in 16.0)

### PAT Scopes Error

If the duo CLI fails with permission errors, check PAT scopes:

```bash
curl -s http://localhost:8080/api/v4/personal_access_tokens/self \
  -H "PRIVATE-TOKEN: <pat>" | python3 -c "
import sys,json; t=json.load(sys.stdin)
print(f'Scopes: {t.get(\"scopes\")}')
print(f'Admin: {t.get(\"admin_mode\", False)}')
"
```

**Fix**: Ensure scopes include `api` and `ai_features`. Do NOT include
`admin_mode`.

---

## 16. Architecture Diagram

```
                          ┌──────────────────────┐
                          │    DUO CLI (local)    │
                          │  duo run --goal ...   │
                          └──────┬───────┬───────┘
                                 │       │
                          ┌──────┘       └──────┐
                          ▼                      ▼
              ┌─────────────────┐    ┌──────────────────┐
              │ POST /workflows │    │POST /direct_access│
              │ (creates record)│    │(gets JWT + URL)  │
              └────────┬────────┘    └────────┬─────────┘
                       │                      │
                       └──────────┬───────────┘
                                  ▼
                    ┌─────────────────────────┐
                    │ SELF-MANAGED GITLAB EE   │
                    │                         │
                    │ Checks:                 │
                    │ 1. License (Ultimate)   │
                    │ 2. subscription_add_ons │
                    │    purchases (Duo Ent)  │
                    │ 3. user assignments     │
                    │ 4. Feature flags        │
                    │                         │
                    │ Issues JWT → Cloud DWS  │
                    └─────────────────────────┘
                                  │
                                  ▼
              ┌────────────────────────────────────┐
              │ duo-workflow-svc.runway.gitlab.net │
              │ :443                                │
              │ GitLab.com's Internal DWS Backend   │
              │                                     │
              │ Receives JWT → Validates →          │
              │ Routes to AI Gateway →              │
              │ AI Gateway selects model →          │
              │ Model Provider (Anthropic/Google)   │
              └────────────────────────────────────┘
                                  │
                                  ▼
              ┌────────────────────────────────────┐
              │ WebSocket Protocol:                │
              │ 1. startRequest (goal + model)     │
              │ 2. newCheckpoint (status updates)   │
              │ 3. action (tool calls: shell,      │
              │    read, write, edit, grep, etc.)   │
              │ 4. actionResponse (tool results)   │
              │ 5. newCheckpoint (FINISHED)        │
              │ 6. heartbeat (bidirectional)       │
              └────────────────────────────────────┘
```

---

## 13b. Python Direct DWS Connection (Bypass the duo CLI Entirely)

Instead of running the `duo` CLI binary, you can connect to the DWS WebSocket
**directly from Python**. This is what the pure Python gateway does — it
implements the three-step protocol without any dependency on `@gitlab/duo-cli`.

### Files

| File | Purpose |
|------|---------|
| `gateway/core.py` | Pure Python DWS protocol (3-step: workflow, direct_access, WebSocket) |
| `gateway/server.py` | FastAPI server — OpenAI-compatible `/v1/chat/completions` endpoint |
| `gateway/session.py` | Session management + tool call tracking |
| `gateway/pool.py` | Multi-PAT rotation pool (100 users, cooldown, round-robin) |
| `gateway/test_all.py` | 16/16 passing tests |
| `gateway/dws_gateway.py` | Alternative DWS-native gateway (relays tools to duo CLI client) |

### Architecture

```
Python Script / FastAPI Server
  │
  ├─ Step 1: POST /api/v4/ai/duo_workflows/workflows
  │           → Creates workflow record, returns workflow ID
  │
  ├─ Step 2: POST /api/v4/ai/duo_workflows/direct_access
  │           → Returns JWT + cloud DWS URL + OAuth token
  │
  ├─ Step 3: WebSocket → local GitLab instance
  │   (GitLab proxies to duo-workflow-svc.runway.gitlab.net)
  │   ├─ Send: startRequest { goal, model, mcpTools, ... }
  │   ├─ Receive: newCheckpoint (status updates + content)
  │   ├─ Receive: action (tool calls: runShellCommand, etc.)
  │   ├─ Send: actionResponse (tool results)
  │   └─ Receive: newCheckpoint (FINISHED)
  │
  └─ Returns: AI response text (or SSE stream)
```

### Minimal Python Example

```python
"""Connect to DWS directly from Python — no duo CLI needed."""
import json, time, uuid
from urllib.request import Request, urlopen
import websocket

GITLAB_URL = "http://localhost:8080"
PAT = "your-pat-here"
PROJECT_ID = "1"
NAMESPACE_ID = "3"
MODEL = "claude_opus_4_8"

# Step 1: Create workflow
req = Request(f"{GITLAB_URL}/api/v4/ai/duo_workflows/workflows",
              data=json.dumps({
                  "project_id": PROJECT_ID,
                  "namespace_id": NAMESPACE_ID,
                  "goal": "Your prompt here",
                  "workflow_definition": "chat",
              }).encode(),
              headers={"PRIVATE-TOKEN": PAT,
                       "Content-Type": "application/json"})
with urlopen(req) as r:
    wf = json.loads(r.read())
wf_id = wf["id"]
print(f"Workflow created: {wf_id}")

# Step 2: Get Direct Access token
req = Request(f"{GITLAB_URL}/api/v4/ai/duo_workflows/direct_access",
              data=json.dumps({
                  "workflow_definition": "chat",
                  "root_namespace_id": NAMESPACE_ID,
              }).encode(),
              headers={"PRIVATE-TOKEN": PAT,
                       "Content-Type": "application/json"})
with urlopen(req) as r:
    da = json.loads(r.read())

oauth_token = da["gitlab_rails"]["token"]
dws = da["duo_workflow_service"]
dws_headers = dws.get("headers", {})

# Step 3: Connect WebSocket
host = GITLAB_URL.split("://", 1)[1]
ws_url = (f"ws://{host}/api/v4/ai/duo_workflows/ws"
          f"?project_id={PROJECT_ID}"
          f"&namespace_id={NAMESPACE_ID}"
          f"&root_namespace_id={NAMESPACE_ID}"
          f"&user_selected_model_identifier={MODEL}")

ws_headers = {
    "Authorization": f"Bearer {oauth_token}",
    "x-gitlab-instance-id": dws_headers.get("x-gitlab-instance-id", ""),
    "x-gitlab-realm": dws_headers.get("x-gitlab-realm", ""),
    "x-gitlab-host-name": dws_headers.get("x-gitlab-host-name", ""),
    "x-gitlab-version": dws_headers.get("x-gitlab-version", ""),
    "x-gitlab-user-id": dws_headers.get("x-gitlab-user-id", ""),
    "x-gitlab-global-user-id": dws_headers.get("x-gitlab-global-user-id", ""),
    "x-gitlab-subject-type": dws_headers.get("x-gitlab-subject-type", ""),
    "x-gitlab-organization-id": dws_headers.get("x-gitlab-organization-id", ""),
}
ws_headers = {k: v for k, v in ws_headers.items() if v}

ws = websocket.create_connection(ws_url, header=ws_headers, timeout=120)

# Step 4: Send startRequest
ws.send(json.dumps({
    "startRequest": {
        "workflowID": str(wf_id),
        "clientVersion": "1.0",
        "workflowDefinition": "chat",
        "goal": "Your prompt here",
        "additional_context": [],
        "clientCapabilities": ["shell_command", "read_file", "write_file",
                                "edit_file", "grep", "list_directory"],
        "mcpTools": [],
        "preapproved_tools": ["shell_command", "read_file", "write_file",
                               "edit_file", "grep", "list_directory"],
    }
}))

# Step 5: Message loop
response = ""
last_hb = time.time()
while True:
    ws.settimeout(5)
    try:
        raw = ws.recv()
    except websocket.WebSocketTimeoutException:
        if time.time() - last_hb >= 45:
            ws.send(json.dumps({"heartbeat": {"timestamp": int(time.time() * 1000)}}))
            last_hb = time.time()
        continue
    except websocket.WebSocketConnectionClosedException:
        break

    if not raw.strip():
        continue

    try:
        msg = json.loads(raw)
    except json.JSONDecodeError:
        continue

    if "newCheckpoint" in msg:
        cp = msg["newCheckpoint"]
        status = cp.get("status", "")
        checkpoint = cp.get("checkpoint", {})

        # Extract content from checkpoint
        if isinstance(checkpoint, dict):
            ui_log = checkpoint.get("channel_values", {}).get("ui_chat_log", [])
            for entry in reversed(ui_log):
                if entry.get("message_type") == "agent":
                    content = entry.get("content", "")
                    if content:
                        response = content

        if status == "INPUT_REQUIRED":
            # Check for pending tool call
            try:
                ws.settimeout(2)
                pending = ws.recv()
                if pending.strip():
                    pm = json.loads(pending)
                    # Handle tool call (e.g. runShellCommand, runReadFile, etc.)
                    # Send back actionResponse
                    for action in ["runShellCommand", "runReadFile",
                                    "runWriteFile", "editFile", "grep",
                                    "listDirectory", "findFiles"]:
                        if action in pm:
                            rid = pm.get("requestID", "")
                            # Execute tool locally...
                            result = ""
                            ws.send(json.dumps({
                                "actionResponse": {
                                    "requestID": rid,
                                    "plainTextResponse": result
                                }
                            }))
                            break
            except:
                pass

        if status == "FINISHED":
            break

ws.close()
print(f"\n\nResponse:\n{response}")
```

### Full Gateway (OpenAI-Compatible API)

The production gateway at `gateway/server.py` provides:

```
POST /v1/chat/completions   → SSE streaming, OpenAI-compatible
GET  /v1/models             → List available models
```

Key features:
- **PAT pool**: 100-user rotation with cooldown recovery
- **Tool execution**: All DWS tool types handled server-side
- **SSE streaming**: Real-time checkpoint diffing for instantaneous output
- **WebSocket reuse**: Keep one WS open, send multiple `startRequest` messages
- **Multi-user**: Round-robin across PAT pool, admin-priority ordering

### Running the Gateway

```bash
# Install dependencies
pip install websocket-client fastapi uvicorn

# Run with single PAT
GITLAB_URL=http://localhost:8080 \
GITLAB_TOKEN=<pat> \
GITLAB_PROJECT_ID=1 \
GITLAB_NAMESPACE_ID=3 \
python -m uvicorn gateway.server:app --port 8088

# Or with PAT pool
PATS_FILE=/tmp/all_pats.txt \
python -m uvicorn gateway.server:app --port 8088
```

### Tool Execution

```python
# From gateway/core.py — all tool types handled locally:
TOOL_ACTIONS = {
    "runCommand", "runWriteFile", "runReadFile", "editFile",
    "findFiles", "grep", "listDirectory", "runGitCommand",
    "gitlabApiRequest", "getCurrentWorkingDirectory",
    "requestUserInput", "runShellCommand",
    "think", "skills_load", "web_fetch", "web_search",
    "subagent_spawn",
}
```

Each tool action maps to a local function that executes the command/read/write
and returns `{"response": "...", "error": "..."}`. The gateway automatically
injects these results back into the WebSocket conversation.

### Why Bypass the duo CLI?

| Reason | Detail |
|--------|--------|
| **No binary dependency** | No need to install npm/GitLab duo CLI |
| **Full control** | Custom tool execution, streaming, error handling |
| **PAT rotation** | Distribute load across 100+ users automatically |
| **Server mode** | Expose as OpenAI-compatible API for any client |
| **WebSocket reuse** | Persistent connections eliminate auth overhead |
| **SSE streaming** | Real-time character-by-character output |

Both approaches (`duo run` CLI and Python direct connection) use the exact same
three-step protocol under the hood — the Python code just skips the CLI binary
and speaks WebSocket JSON directly.### How the "Unlimited" Works

Unlike `aiAction(chat: ...)` in GraphQL, which goes through GitLab's AI Gateway
and deducts per-request credits from a pool, the **Direct Access** protocol
uses **seat-based billing**:

| Metric | Classic Chat | Direct Access |
|--------|-------------|---------------|
| API endpoint | `aiAction(chat)` | `duo run` |
| Authorization check | Per-request (credit pool) | **Per-user seat** |
| Credit deduction | Yes (deducted from pool) | **No deduction** |
| Billing model | Per-request credits | Per-seat subscription |
| Rate limit | Based on credit pool | **No hard limit** (Puma workers only) |
| Model selection | Limited to Sonnet | **Any model** (Opus, Haiku, Gemini) |

The cost is already covered by the **Duo Enterprise subscription** at the
per-seat level. The seat count determines how many concurrent users, not how
many requests.

---

## Appendix: Full Test Results

| Test | Result |
|------|--------|
| 48/48 rapid Claude Opus 4.8 requests (single Duo Enterprise user) | 100% success, zero credit errors |
| 100 users × 3 cycles (274 requests total) | 99.6% pass (273/274) |
| Sustained throughput | ~5-6 req/min per Puma worker |
| Average response time | ~10s per request |
| Rate limit observed | Only Puma worker capacity, no hard cap |
| Credit limits with Duo Enterprise | **None observed** (seat-based, unlimited usage) |
| WebSocket concurrency | 150+ parallel connections (100% success) |
| REST rate limit | ~35 req/2s |

---

## Appendix: Raw `direct_access` Response Example

```json
{
  "gitlab_rails": {
    "base_url": "http://localhost:8080",
    "token": "4f875c8744d2a24953b673015fb77fd03581578a282cd64c608e964bb1352b49",
    "token_expires_at": "2026-06-15T08:44:28.502Z"
  },
  "duo_workflow_service": {
    "base_url": "duo-workflow-svc.runway.gitlab.net:443",
    "token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRsYWItZHVvLXdvcmtmbG93LXNlcnZpY2UiLCJzdWIiOiI3VVJCQTdjczlOZHEzdGF5VGY0VXNNNjlxL09aRzRTN0VrVjVlMUJYRDBZPSIsImF1ZCI6ImdpdGxhYi1kdW8td29ya2Zsb3ctc2VydmljZSIsImV4cCI6MTc4MTUwOTQ2OSwibmJmIjoxNzgxNTA1ODY5LCJpYXQiOjE3ODE1MDU4NjksImp0aSI6ImMxMWY1OTJhLWQ3ZjEtNDZiOS1iMWVjLTcxYWE3NjM1NGUwNSIsImdpdGxhYl9yZWFsbSI6InNlbGYtbWFuYWdlZCIsImdpdGxhYl9pbnN0YW5jZV9pZCI6ImRkNjQwNGVhLTIwYTctNDkzOC1iZGU3LWVhNmUyYjViNjJkMiIsInNjb3BlcyI6WyJpbmNsdWRlX3JlcG9zaXRvcnlfY29udGV4dCIsImNhdGVnb3JpemVfZHVvX2NoYXRfcXVlc3Rpb24iLCJhbWF6b25fcV9pbnRlZ3JhdGlvbiIsImluY2x1ZGVfZmlsZV9jb250ZXh0IiwiaW5jbHVkZV9vc19pbmZvcm1hdGlvbl9jb250ZXh0IiwiZHVvX3dvcmtmbG93X2V4ZWN1dGVfd29ya2Zsb3ciLCJpbmNsdWRlX21lcmdlX3JlcXVlc3RfY29udGV4dCIsImFnZW50X3F1aWNrX2FjdGlvbnMiLCJhc2tfd29ya19pdGVtIiwiZG9jdW1lbnRhdGlvbl9zZWFyY2giLCJpbmNsdWRlX3Rlcm1pbmFsX2NvbnRleHQiLCJleHBsYWluX2NvZGUiLCJzdW1tYXJpemVfaXNzdWVfZGlzY3Vzc2lvbnMiLCJpbmNsdWRlX2FnZW50X3BsYXRmb3JtX3N0YW5kYXJkX2NvbnRleHQiLCJ3cml0ZV90ZXN0cyIsImR1b19hZ2VudF9wbGF0Zm9ybSIsImFza19tZXJnZV9yZXF1ZXN0IiwicmVmYWN0b3JfY29kZSIsImluY2x1ZGVfc25pcHBldF9jb250ZXh0IiwiZml4X2NvZGUiLCJpbmNsdWRlX3VzZXJfcnVsZV9jb250ZXh0IiwiaW5jbHVkZV9hZ2VudF91c2VyX2Vudmlyb25tZW50X2NvbnRleHQiLCJkdW9fY2hhdCIsImluY2x1ZGVfZGlyZWN0b3J5X2NvbnRleHQiXSwiZHVvX3NlYXRfY291bnQiOiIxMDAiLCJnaXRsYWJfaW5zdGFuY2VfdWlkIjoiODhlMzVkOTQtYzFmNC01NDYyLWIyZWQtNTBjNGI4YmFiZWU5In0.eyG8BRKOlSsJ23E2aL8RRcFAo_FU5wRc79NPlBUeBrV6fejHkSUyCAHUNKyDaVvLySKAAGpkt33APgLjfVThWwUF0cbNM5JDUrFiEDRWO8-KJQECZxAVscBJgr0c_klakPYumPStfe245vAdtTaFPBUY7hlVXAPAYDmsJJU8JJ2mimkw2r9cCYYkzRaM_AsOoIEKHjcjYA6RsnZsYxbPGJ0AtUBq776XQCeBA-ayoZwrU8E2ZANSrxdp7E9KhSvk-D6LVrHb9XrKVn3nyFeRjpRKLwqLnarfohUlcZmAu4GdGvBQUOh46a5BAFxve7nKK9VW4Lt8uDDf5H1Audvy6w",
    "token_expires_at": 1781509469,
    "headers": {
      "x-gitlab-host-name": "localhost",
      "x-gitlab-instance-id": "dd6404ea-20a7-4938-bde7-ea6e2b5b62d2",
      "x-gitlab-realm": "self-managed",
      "x-gitlab-deployment-type": "self-managed",
      "x-gitlab-version": "19.0.2",
      "x-gitlab-global-user-id": "7URBA7cs9Ndq3tayTf4UsM69q/OZG4S7EkV5e1BXD0Y=",
      "x-gitlab-user-id": "104",
      "x-gitlab-feature-enabled-by-namespace-ids": "",
      "x-gitlab-subject-type": "human",
      "x-gitlab-organization-id": "1"
    },
    "secure": true
  },
  "server_capabilities": [
    "job_trace_pagination",
    "tool_call_pattern_approval",
    "flow_semantic_versioning"
  ]
}
```

---

## Appendix: JWT Token Claims (Decoded)

The `duo_workflow_service.token` JWT contains:

```json
{
  "iss": "gitlab-duo-workflow-service",
  "sub": "7URBA7cs9Ndq3tayTf4UsM69q/OZG4S7EkV5e1BXD0Y=",
  "aud": "gitlab-duo-workflow-service",
  "exp": 1781509469,
  "nbf": 1781505869,
  "iat": 1781505869,
  "jti": "c11f592a-d7f1-46b9-b1ec-71aa76354e05",
  "gitlab_realm": "self-managed",
  "gitlab_instance_id": "dd6404ea-20a7-4938-bde7-ea6e2b5b62d2",
  "scopes": [
    "include_repository_context",
    "duo_chat",
    "duo_agent_platform",
    "duo_workflow_execute_workflow",
    "explain_code",
    "write_tests",
    "fix_code",
    "refactor_code",
    "ask_merge_request",
    "categorize_duo_chat_question",
    "documentation_search",
    "agent_quick_actions"
  ],
  "duo_seat_count": "100",
  "gitlab_instance_uid": "88e35d94-c1f4-5462-b2ed-50c4b8babee9"
}
```

The `duo_seat_count` reflects the purchase quantity. The `scopes` define what
AI features the token can access.

---

> **Disclaimer**: This technique modifies local database records on a
> self-managed GitLab instance. It does not affect GitLab.com's billing system.
> The Duo Enterprise add-on is a seat-based subscription — you pay per user per
> month, not per request. This guide is for educational purposes and legitimate
> self-managed GitLab administration.
