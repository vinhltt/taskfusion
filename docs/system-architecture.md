# System Architecture - Task Manager Bot

**Phiên bản:** 1.0.0 (MVP)
**Cập nhật:** 2025-11-29

---

## Tổng Quan Kiến Trúc

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           TASK MANAGER BOT                                  │
│                         (Serverless Architecture)                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌─────────────────┐                                                       │
│   │  GitHub Actions │  ◄── Serverless Scheduler (Free Tier)                │
│   │    (Cron)       │                                                       │
│   └────────┬────────┘                                                       │
│            │                                                                │
│            ▼                                                                │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │                      APPLICATION LAYER                          │      │
│   │  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐         │      │
│   │  │   sync.ts   │    │  notify.ts  │    │  config/    │         │      │
│   │  │  (Entry)    │    │  (Entry)    │    │  (Config)   │         │      │
│   │  └──────┬──────┘    └──────┬──────┘    └─────────────┘         │      │
│   │         │                  │                                    │      │
│   │         ▼                  ▼                                    │      │
│   │  ┌─────────────────────────────────────────────────────┐       │      │
│   │  │                 SERVICE LAYER                        │       │      │
│   │  │  ┌──────────┐   ┌──────────┐   ┌──────────┐         │       │      │
│   │  │  │ sources/ │   │services/ │   │  utils/  │         │       │      │
│   │  │  │ github   │   │ notion   │   │  retry   │         │       │      │
│   │  │  └────┬─────┘   │ telegram │   │  logger  │         │       │      │
│   │  │       │         └────┬─────┘   └──────────┘         │       │      │
│   │  └───────┼──────────────┼──────────────────────────────┘       │      │
│   └──────────┼──────────────┼──────────────────────────────────────┘      │
│              │              │                                              │
│              ▼              ▼                                              │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │                    EXTERNAL SERVICES                            │      │
│   │  ┌──────────┐   ┌──────────┐   ┌──────────┐                    │      │
│   │  │  GitHub  │   │  Notion  │   │ Telegram │                    │      │
│   │  │REST API  │   │   API    │   │ Bot API  │                    │      │
│   │  └──────────┘   └──────────┘   └──────────┘                    │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Kiến Trúc Chi Tiết

### 1. Scheduler Layer (GitHub Actions)

```yaml
# Cron Schedule
┌───────────── minute (0-59)
│ ┌───────────── hour (0-23)
│ │ ┌───────────── day of month (1-31)
│ │ │ ┌───────────── month (1-12)
│ │ │ │ ┌───────────── day of week (0-6)
│ │ │ │ │
│ │ │ │ │
* * * * *

# Sync Workflow
*/15 * * * *     # Mỗi 15 phút

# Notify Workflow
30 0 * * *       # 00:30 UTC = 07:30 UTC+7 (Vietnam)
```

**Đặc điểm:**
- Stateless execution (không lưu state giữa các lần chạy)
- Ephemeral environment (tạo mới mỗi lần)
- 6-hour max runtime (đủ cho task này)
- 2000 minutes/month free tier

### 2. Configuration Model (Multi-Account, Multi-Project)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    MULTI-ACCOUNT CONFIGURATION                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  src/config/accounts.ts                                                     │
│  ─────────────────────────────────────────────────────────────────────────  │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │  interface AccountConfig {                                          │   │
│  │    id: string;              // Unique identifier: "work", "personal"│   │
│  │    name: string;            // Display name: "Company A"            │   │
│  │    username: string;        // GitHub username for this account     │   │
│  │    tokenEnvVar: string;     // Env var name: "GITHUB_TOKEN_WORK"    │   │
│  │    projects: ProjectConfig[];                                       │   │
│  │  }                                                                  │   │
│  │                                                                     │   │
│  │  interface ProjectConfig {                                          │   │
│  │    id: string;              // Unique identifier: "frontend"        │   │
│  │    name: string;            // Display name: "Frontend App"         │   │
│  │    owner: string;           // GitHub org/user: "company-a"         │   │
│  │    repo: string;            // Repository name: "frontend"          │   │
│  │    enabled: boolean;        // Toggle sync on/off                   │   │
│  │    labels?: string[];       // Optional: only sync specific labels  │   │
│  │  }                                                                  │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  Example Configuration:                                                     │
│  ─────────────────────────────────────────────────────────────────────────  │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │  export const ACCOUNTS: AccountConfig[] = [                         │   │
│  │    {                                                                │   │
│  │      id: 'work',                                                    │   │
│  │      name: 'Company A',                                             │   │
│  │      username: 'vinhltt-work',                                      │   │
│  │      tokenEnvVar: 'GITHUB_TOKEN_WORK',                              │   │
│  │      projects: [                                                    │   │
│  │        {                                                            │   │
│  │          id: 'frontend',                                            │   │
│  │          name: 'Frontend App',                                      │   │
│  │          owner: 'company-a',                                        │   │
│  │          repo: 'frontend',                                          │   │
│  │          enabled: true                                              │   │
│  │        },                                                           │   │
│  │        {                                                            │   │
│  │          id: 'backend',                                             │   │
│  │          name: 'Backend API',                                       │   │
│  │          owner: 'company-a',                                        │   │
│  │          repo: 'backend-api',                                       │   │
│  │          enabled: true                                              │   │
│  │        }                                                            │   │
│  │      ]                                                              │   │
│  │    },                                                               │   │
│  │    {                                                                │   │
│  │      id: 'personal',                                                │   │
│  │      name: 'Personal',                                              │   │
│  │      username: 'vinhltt',                                           │   │
│  │      tokenEnvVar: 'GITHUB_TOKEN_PERSONAL',                          │   │
│  │      projects: [                                                    │   │
│  │        {                                                            │   │
│  │          id: 'taskfusion',                                        │   │
│  │          name: 'Task Manager',                                      │   │
│  │          owner: 'vinhltt',                                          │   │
│  │          repo: 'taskfusion',                                      │   │
│  │          enabled: true                                              │   │
│  │        }                                                            │   │
│  │      ]                                                              │   │
│  │    },                                                               │   │
│  │    {                                                                │   │
│  │      id: 'freelance',                                               │   │
│  │      name: 'Freelance - Client X',                                  │   │
│  │      username: 'vinhltt-freelance',                                 │   │
│  │      tokenEnvVar: 'GITHUB_TOKEN_FREELANCE',                         │   │
│  │      projects: [                                                    │   │
│  │        {                                                            │   │
│  │          id: 'mobile-app',                                          │   │
│  │          name: 'Mobile App',                                        │   │
│  │          owner: 'client-x',                                         │   │
│  │          repo: 'mobile-app',                                        │   │
│  │          enabled: true                                              │   │
│  │        }                                                            │   │
│  │      ]                                                              │   │
│  │    }                                                                │   │
│  │  ];                                                                 │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  Hierarchical Structure:                                                    │
│  ─────────────────────────────────────────────────────────────────────────  │
│                                                                             │
│  ACCOUNTS                                                                   │
│  ├── work (vinhltt-work)                                                   │
│  │   ├── frontend (company-a/frontend)                                     │
│  │   ├── backend (company-a/backend-api)                                   │
│  │   └── docs (company-a/documentation)                                    │
│  │                                                                         │
│  ├── personal (vinhltt)                                                    │
│  │   ├── taskfusion (vinhltt/taskfusion)                               │
│  │   └── blog (vinhltt/blog)                                               │
│  │                                                                         │
│  └── freelance (vinhltt-freelance)                                         │
│      └── mobile-app (client-x/mobile-app)                                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3. Application Layer

```
┌─────────────────────────────────────────────────────────────────┐
│                      APPLICATION LAYER                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ENTRY POINTS                                                   │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                                                          │  │
│  │  sync.ts                       notify.ts                 │  │
│  │  ─────────                     ───────────               │  │
│  │  1. Load config                1. Query Notion           │  │
│  │  2. Fetch from sources         2. Filter due/overdue     │  │
│  │  3. Transform to Task          3. Format message         │  │
│  │  4. Upsert to Notion           4. Send via Telegram      │  │
│  │  5. Log results                5. Log results            │  │
│  │                                                          │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  SHARED TYPES                                                   │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                                                          │  │
│  │  interface Task {                                        │  │
│  │    // Identity                                           │  │
│  │    externalId: string;      // github_work_frontend_123  │  │
│  │    externalUrl: string;     // https://github.com/...    │  │
│  │                                                          │  │
│  │    // Account & Project (Multi-account support)          │  │
│  │    accountId: string;       // "work", "personal"        │  │
│  │    accountName: string;     // "Company A"               │  │
│  │    projectId: string;       // "frontend"                │  │
│  │    projectName: string;     // "Frontend App"            │  │
│  │                                                          │  │
│  │    // Content                                            │  │
│  │    title: string;                                        │  │
│  │    source: TaskSource;      // 'GitHub' | 'Jira' | ...   │  │
│  │    status: TaskStatus;      // 'Open' | 'Closed' | ...   │  │
│  │    priority: Priority;      // 'High' | 'Medium' | 'Low' │  │
│  │    assignee: string | null;                              │  │
│  │    labels: string[];                                     │  │
│  │    dueDate?: Date;                                       │  │
│  │    createdAt: Date;                                      │  │
│  │    updatedAt: Date;                                      │  │
│  │  }                                                       │  │
│  │                                                          │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3. Service Layer

```
┌─────────────────────────────────────────────────────────────────┐
│                       SERVICE LAYER                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  SOURCES (Data Fetchers)                                        │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                                                          │  │
│  │  GitHubClient                                            │  │
│  │  ─────────────                                           │  │
│  │  - fetchAssignedIssues(username)                         │  │
│  │  - fetchUnassignedIssues(repos)                          │  │
│  │  - fetchAllIssues(repo)                                  │  │
│  │                                                          │  │
│  │  Features:                                               │  │
│  │  • Pagination handling                                   │  │
│  │  • Rate limit awareness                                  │  │
│  │  • Retry with exponential backoff                        │  │
│  │  • Search API for cross-repo queries                     │  │
│  │                                                          │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  SERVICES (Business Logic)                                      │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                                                          │  │
│  │  NotionService                  TelegramService          │  │
│  │  ─────────────                  ───────────────          │  │
│  │  - upsertTask(task)             - sendMessage(text)      │  │
│  │  - findByExternalId(id)         - sendTaskSummary(tasks) │  │
│  │  - queryDueTasks(date)          - formatMessage(tasks)   │  │
│  │  - updateStatus(id, status)                              │  │
│  │                                                          │  │
│  │  Features:                      Features:                │  │
│  │  • Deduplication                • Markdown formatting    │  │
│  │  • Batch operations             • Character limit (4096) │  │
│  │  • Rate limiting (3 req/s)      • Emoji support          │  │
│  │                                                          │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Data Flow Diagrams

### Sync Flow (Chi tiết)

```
┌──────────────────────────────────────────────────────────────────────────┐
│                           SYNC WORKFLOW                                  │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  Step 1: TRIGGER                                                         │
│  ──────────────────────────────────────────────────────────────────────  │
│                                                                          │
│  GitHub Actions Cron (*/15 * * * *)                                      │
│       │                                                                  │
│       ▼                                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  ubuntu-latest runner                                           │    │
│  │  • Checkout code                                                 │    │
│  │  • Setup Node.js 20                                              │    │
│  │  • npm ci                                                        │    │
│  │  • npm run sync                                                  │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                          │
│  Step 2: FETCH (Multi-Account Loop)                                      │
│  ──────────────────────────────────────────────────────────────────────  │
│                                                                          │
│  ┌──────────────────────┐                                                │
│  │  Load accounts.ts    │                                                │
│  └────────┬─────────────┘                                                │
│           │                                                              │
│           ▼                                                              │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │  FOR EACH account IN ACCOUNTS:                                    │   │
│  │  ────────────────────────────────────────────────────────────────│   │
│  │                                                                   │   │
│  │  1. Get token from env: process.env[account.tokenEnvVar]         │   │
│  │  2. Create GitHubClient with token                                │   │
│  │  3. Get enabled projects: account.projects.filter(p => p.enabled)│   │
│  │                                                                   │   │
│  │  FOR EACH project IN enabledProjects:                            │   │
│  │  ────────────────────────────────────────────────────────────────│   │
│  │                                                                   │   │
│  │  GET /search/issues?q=                                            │   │
│  │    is:issue                                                       │   │
│  │    is:open                                                        │   │
│  │    (assignee:{account.username} OR no:assignee)                  │   │
│  │    repo:{project.owner}/{project.repo}                           │   │
│  │                                                                   │   │
│  │  Response: { items: GitHubIssue[], total_count: number }         │   │
│  │                                                                   │   │
│  │  Transform with context:                                          │   │
│  │    - accountId: account.id                                        │   │
│  │    - accountName: account.name                                    │   │
│  │    - projectId: project.id                                        │   │
│  │    - projectName: project.name                                    │   │
│  │                                                                   │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  Step 3: TRANSFORM                                                       │
│  ──────────────────────────────────────────────────────────────────────  │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  GitHubIssue + Context          Task                            │    │
│  │  ─────────────────────────────────────────────────────────────  │    │
│  │  {                              {                               │    │
│  │    // From GitHub API             // Generated ID with context  │    │
│  │    number: 123,                   externalId:                   │    │
│  │    title: "Fix bug",                "github_work_frontend_123", │    │
│  │    state: "open",        ──►      externalUrl: "https://...",   │    │
│  │    assignee: { login },                                         │    │
│  │    labels: [...],                 // Account context            │    │
│  │    created_at: "...",             accountId: "work",            │    │
│  │    html_url: "...",               accountName: "Company A",     │    │
│  │                                                                 │    │
│  │    // From Config Context         // Project context            │    │
│  │    account.id: "work",            projectId: "frontend",        │    │
│  │    account.name: "Company A",     projectName: "Frontend App",  │    │
│  │    project.id: "frontend",                                      │    │
│  │    project.name: "Frontend App"   // Content                    │    │
│  │  }                                title: "Fix bug",             │    │
│  │                                   source: "GitHub",             │    │
│  │                                   status: "Open",               │    │
│  │                                   assignee: "username",         │    │
│  │                                   labels: [...],                │    │
│  │                                   createdAt: Date               │    │
│  │                                 }                               │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                          │
│  Step 4: UPSERT                                                          │
│  ──────────────────────────────────────────────────────────────────────  │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  For each Task:                                                  │    │
│  │                                                                  │    │
│  │  1. Query Notion: filter by external_id                         │    │
│  │     POST /databases/{id}/query                                   │    │
│  │     { filter: { property: "External ID", equals: "..." } }      │    │
│  │                                                                  │    │
│  │  2. If exists:                                                   │    │
│  │     PATCH /pages/{page_id}                                       │    │
│  │     { properties: { ...updated } }                               │    │
│  │                                                                  │    │
│  │  3. If not exists:                                               │    │
│  │     POST /pages                                                  │    │
│  │     { parent: { database_id }, properties: { ...new } }         │    │
│  │                                                                  │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                          │
│  Step 5: LOG                                                             │
│  ──────────────────────────────────────────────────────────────────────  │
│                                                                          │
│  Console output:                                                         │
│  [2025-11-29T07:30:00] Sync completed                                    │
│  [2025-11-29T07:30:00] Created: 5, Updated: 12, Errors: 0               │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

### Notify Flow (Chi tiết)

```
┌──────────────────────────────────────────────────────────────────────────┐
│                          NOTIFY WORKFLOW                                 │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  Step 1: TRIGGER (7:30 AM UTC+7)                                         │
│  ──────────────────────────────────────────────────────────────────────  │
│                                                                          │
│  GitHub Actions Cron (30 0 * * *)                                        │
│       │                                                                  │
│       ▼                                                                  │
│  npm run notify                                                          │
│                                                                          │
│  Step 2: QUERY NOTION                                                    │
│  ──────────────────────────────────────────────────────────────────────  │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  POST /databases/{id}/query                                      │    │
│  │  {                                                               │    │
│  │    filter: {                                                     │    │
│  │      and: [                                                      │    │
│  │        { property: "Status", select: { does_not_equal: "Done" } │    │
│  │        },                                                        │    │
│  │        { or: [                                                   │    │
│  │          { property: "Due Date", date: { on_or_before: today }  │    │
│  │          },                                                      │    │
│  │          { property: "Assignee", equals: username }             │    │
│  │        ]}                                                        │    │
│  │      ]                                                           │    │
│  │    },                                                            │    │
│  │    sorts: [                                                      │    │
│  │      { property: "Priority", direction: "descending" },         │    │
│  │      { property: "Due Date", direction: "ascending" }           │    │
│  │    ]                                                             │    │
│  │  }                                                               │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                          │
│  Step 3: FORMAT MESSAGE                                                  │
│  ──────────────────────────────────────────────────────────────────────  │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                                                                  │    │
│  │  📅 Task Summary - 29/11/2025 (Thứ 6)                           │    │
│  │                                                                  │    │
│  │  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━                                   │    │
│  │                                                                  │    │
│  │  👤 ASSIGNED TO ME (3)                                          │    │
│  │                                                                  │    │
│  │  🔴 [frontend] Fix login redirect bug                           │    │
│  │     └─ github.com/company-a/frontend/issues/142                 │    │
│  │                                                                  │    │
│  │  🟡 [backend] Add rate limiting to API                          │    │
│  │     └─ github.com/company-a/backend/issues/89                   │    │
│  │                                                                  │    │
│  │  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━                                   │    │
│  │                                                                  │    │
│  │  📊 Total: 5 tasks | 1 high priority                            │    │
│  │                                                                  │    │
│  │  🔗 View all in Notion                                          │    │
│  │                                                                  │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                          │
│  Step 4: SEND TELEGRAM                                                   │
│  ──────────────────────────────────────────────────────────────────────  │
│                                                                          │
│  POST https://api.telegram.org/bot{token}/sendMessage                    │
│  {                                                                       │
│    chat_id: "{TELEGRAM_CHAT_ID}",                                        │
│    text: "{formatted_message}",                                          │
│    parse_mode: "Markdown",                                               │
│    disable_web_page_preview: true                                        │
│  }                                                                       │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## Notion Database Schema

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        NOTION DATABASE                                  │
│                       "Task Manager"                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  PROPERTIES                                                             │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ┌─────────────────┬────────────────┬───────────────────────────────┐  │
│  │ Property        │ Type           │ Purpose                       │  │
│  ├─────────────────┼────────────────┼───────────────────────────────┤  │
│  │ Title           │ title          │ Task/Issue title              │  │
│  │ Account         │ select         │ work / personal / freelance   │  │
│  │ Account Name    │ rich_text      │ "Company A", "Personal"       │  │
│  │ Project         │ select         │ frontend / backend / mobile   │  │
│  │ Project Name    │ rich_text      │ "Frontend App", "Backend API" │  │
│  │ Source          │ select         │ GitHub / Jira / Backlog       │  │
│  │ Status          │ select         │ Open / In Progress / Done     │  │
│  │ Priority        │ select         │ 🔴 High / 🟡 Medium / 🟢 Low  │  │
│  │ Assignee        │ rich_text      │ Username or "Unassigned"      │  │
│  │ Labels          │ multi_select   │ GitHub labels                 │  │
│  │ Due Date        │ date           │ Deadline/Milestone            │  │
│  │ External URL    │ url            │ Link to original issue        │  │
│  │ External ID     │ rich_text      │ Unique ID for dedup           │  │
│  │ Last Synced     │ date           │ Last sync timestamp           │  │
│  │ Created At      │ date           │ Issue creation date           │  │
│  └─────────────────┴────────────────┴───────────────────────────────┘  │
│                                                                         │
│  VIEWS                                                                  │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  📋 All Tasks       │ Table    │ Sort by Created At DESC               │
│  📅 Today           │ Table    │ Filter: Due Date = Today              │
│  🔥 High Priority   │ Table    │ Filter: Priority = High               │
│  👤 Assigned to Me  │ Table    │ Filter: Assignee != "Unassigned"      │
│  ❓ Unassigned      │ Table    │ Filter: Assignee = "Unassigned"       │
│  🏢 By Account      │ Board    │ Group by Account                      │
│  📁 By Project      │ Board    │ Group by Project                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## External ID Format

```
┌─────────────────────────────────────────────────────────────────┐
│                    EXTERNAL ID CONVENTION                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Format: {source}_{accountId}_{projectId}_{issue_number}       │
│                                                                 │
│  Examples:                                                      │
│  ─────────────────────────────────────────────────────────────  │
│  github_work_frontend_123        ← Company A frontend issue     │
│  github_work_backend_456         ← Company A backend issue      │
│  github_personal_taskmanager_1   ← Personal project issue       │
│  github_freelance_mobile_789     ← Freelance client issue       │
│  jira_work_sprint_PROJ-123       (future)                       │
│  backlog_freelance_api_456       (future)                       │
│                                                                 │
│  Components:                                                    │
│  ─────────────────────────────────────────────────────────────  │
│  • source:      Platform name (github, jira, backlog)          │
│  • accountId:   Account identifier from config                  │
│  • projectId:   Project identifier from config                  │
│  • issueNumber: Original issue number from platform             │
│                                                                 │
│  Purpose:                                                       │
│  • Deduplication: Prevent duplicate tasks                       │
│  • Multi-account: Same repo in different accounts = different ID│
│  • Tracking: Link back to original source                       │
│  • Idempotency: Same issue → same Notion page                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Rate Limiting Strategy

```
┌─────────────────────────────────────────────────────────────────────────┐
│                       RATE LIMITING                                     │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  GitHub REST API                                                        │
│  ─────────────────────────────────────────────────────────────────────  │
│  Limit: 5000 requests/hour (authenticated)                              │
│  Strategy:                                                              │
│  • Use Search API for cross-repo queries (1 call vs N calls)           │
│  • Check X-RateLimit-Remaining header                                   │
│  • Exponential backoff on 403                                           │
│                                                                         │
│  Notion API                                                             │
│  ─────────────────────────────────────────────────────────────────────  │
│  Limit: 3 requests/second                                               │
│  Strategy:                                                              │
│  • Batch queries (find all existing → compare → upsert)                │
│  • Add 350ms delay between requests                                     │
│  • Retry on 429 with Retry-After header                                │
│                                                                         │
│  Telegram Bot API                                                       │
│  ─────────────────────────────────────────────────────────────────────  │
│  Limit: 30 messages/second (to same chat)                              │
│  Strategy:                                                              │
│  • Only 1 message/day → no concern                                     │
│  • Split long messages if > 4096 chars                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Error Handling

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      ERROR HANDLING STRATEGY                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Retry Strategy                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  Attempt 1 ──► Fail ──► Wait 1s ──► Attempt 2 ──► Fail ──► Wait 2s     │
│      │                                 │                                │
│      ▼                                 ▼                                │
│   Success                          Attempt 3 ──► Fail ──► Log & Skip   │
│                                        │                                │
│                                        ▼                                │
│                                     Success                             │
│                                                                         │
│  Error Types                                                            │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Error                    │ Action                               │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │ Network timeout          │ Retry 3x with backoff                │   │
│  │ Rate limit (429)         │ Wait & retry                         │   │
│  │ Auth failed (401/403)    │ Log error, abort                     │   │
│  │ Not found (404)          │ Skip this repo/issue                 │   │
│  │ Server error (5xx)       │ Retry 3x with backoff                │   │
│  │ Invalid data             │ Log error, skip item                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Graceful Degradation                                                   │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  • If 1 repo fails → continue with other repos                         │
│  • If Notion fails → log but don't crash                               │
│  • If Telegram fails → task still synced, notification missed          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Security & Threat Model

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         SECURITY MODEL                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Secrets Management                                                     │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ┌──────────────────────┐     ┌──────────────────────┐                 │
│  │   GitHub Secrets     │     │   Runtime Injection   │                 │
│  │   (Encrypted)        │ ──► │   (Environment Vars)  │                 │
│  └──────────────────────┘     └──────────────────────┘                 │
│                                                                         │
│  Secrets (Multi-Account):                                               │
│  ─────────────────────────────────────────────────────────────────────  │
│  GitHub Tokens (one per account):                                       │
│  • GITHUB_TOKEN_WORK      - PAT for work account                       │
│  • GITHUB_TOKEN_PERSONAL  - PAT for personal account                   │
│  • GITHUB_TOKEN_FREELANCE - PAT for freelance account                  │
│                                                                         │
│  Other Services:                                                        │
│  • NOTION_API_KEY         - Integration token (specific DB access)     │
│  • TELEGRAM_BOT_TOKEN     - Bot API token                              │
│  • TELEGRAM_CHAT_ID       - Personal chat ID                           │
│                                                                         │
│  Access Control                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  GitHub Token Permissions:                                              │
│  • repos: read-only (issues, metadata)                                 │
│  • No write access needed for MVP                                      │
│                                                                         │
│  Notion Integration:                                                    │
│  • Only connected to specific database                                 │
│  • Cannot access other workspaces                                      │
│                                                                         │
│  Data Protection                                                        │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  • No sensitive data logging (titles may contain PII)                  │
│  • HTTPS for all API calls                                             │
│  • Ephemeral runtime (no persistent storage)                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Threat Model

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          THREAT MODEL                                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ATTACK SURFACE                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │  External Inputs:                                               │   │
│  │  ├── GitHub API Responses (issue data, user info)              │   │
│  │  ├── Notion API Responses (page data, database queries)        │   │
│  │  ├── Environment Variables (tokens, config)                    │   │
│  │  └── Configuration Files (accounts.ts)                         │   │
│  │                                                                 │   │
│  │  Trust Boundaries:                                              │   │
│  │  ├── GitHub Actions Runner ←→ GitHub API                       │   │
│  │  ├── GitHub Actions Runner ←→ Notion API                       │   │
│  │  ├── GitHub Actions Runner ←→ Telegram API                     │   │
│  │  └── Repository ←→ Contributors (opensource)                   │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  THREAT CATEGORIES (STRIDE)                                             │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ┌──────────────────┬──────────────────────────────────────────────┐   │
│  │ Threat           │ Mitigation                                   │   │
│  ├──────────────────┼──────────────────────────────────────────────┤   │
│  │ Spoofing         │ • Token-based auth cho tất cả APIs          │   │
│  │                  │ • Validate API response sources              │   │
│  │                  │ • HTTPS only                                 │   │
│  ├──────────────────┼──────────────────────────────────────────────┤   │
│  │ Tampering        │ • Input validation cho API responses        │   │
│  │                  │ • Immutable config (readonly types)         │   │
│  │                  │ • Signed commits (optional)                 │   │
│  ├──────────────────┼──────────────────────────────────────────────┤   │
│  │ Repudiation      │ • GitHub Actions logs (audit trail)         │   │
│  │                  │ • Structured logging với timestamps         │   │
│  │                  │ • Last Synced field trong Notion            │   │
│  ├──────────────────┼──────────────────────────────────────────────┤   │
│  │ Info Disclosure  │ • Secrets trong GitHub Secrets (encrypted)  │   │
│  │                  │ • Không log sensitive data                  │   │
│  │                  │ • Generic error messages                    │   │
│  │                  │ • Secret scanning enabled                   │   │
│  ├──────────────────┼──────────────────────────────────────────────┤   │
│  │ Denial of Service│ • Rate limiting cho API calls              │   │
│  │                  │ • Retry với exponential backoff             │   │
│  │                  │ • Timeout limits                            │   │
│  │                  │ • Input length validation                   │   │
│  ├──────────────────┼──────────────────────────────────────────────┤   │
│  │ Elevation of     │ • Minimal token permissions (read-only)     │   │
│  │ Privilege        │ • Notion integration scoped to database    │   │
│  │                  │ • Separate tokens per account               │   │
│  └──────────────────┴──────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Opensource Security Considerations

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    OPENSOURCE SECURITY                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Risks Khi Public Repository                                            │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ┌──────────────────┬──────────────────────────────────────────────┐   │
│  │ Risk             │ Mitigation                                   │   │
│  ├──────────────────┼──────────────────────────────────────────────┤   │
│  │ Secret Exposure  │ • GitHub Secret Scanning enabled            │   │
│  │ (git history)    │ • .gitignore cho .env files                 │   │
│  │                  │ • Pre-commit hooks check secrets            │   │
│  │                  │ • Rotate tokens ngay khi exposed            │   │
│  ├──────────────────┼──────────────────────────────────────────────┤   │
│  │ Malicious PRs    │ • Required code reviews                     │   │
│  │                  │ • CI runs on PRs (không có secrets)         │   │
│  │                  │ • Branch protection rules                   │   │
│  │                  │ • CodeQL analysis trên PRs                  │   │
│  ├──────────────────┼──────────────────────────────────────────────┤   │
│  │ Dependency       │ • Dependabot enabled                        │   │
│  │ Vulnerabilities  │ • npm audit trong CI                        │   │
│  │                  │ • Lock file committed                       │   │
│  │                  │ • Minimal dependencies                      │   │
│  ├──────────────────┼──────────────────────────────────────────────┤   │
│  │ Supply Chain     │ • Pin dependency versions                   │   │
│  │ Attacks          │ • Verify package integrity                  │   │
│  │                  │ • Review transitive deps                    │   │
│  └──────────────────┴──────────────────────────────────────────────┘   │
│                                                                         │
│  GitHub Security Features (FREE for Public Repos)                       │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │  ✅ Secret Scanning                                            │   │
│  │     Phát hiện tokens/keys bị commit                            │   │
│  │                                                                 │   │
│  │  ✅ CodeQL Analysis                                            │   │
│  │     Static code analysis, tìm vulnerabilities                  │   │
│  │                                                                 │   │
│  │  ✅ Dependabot Alerts                                          │   │
│  │     Cảnh báo dependencies có CVE                               │   │
│  │                                                                 │   │
│  │  ✅ Dependabot Security Updates                                │   │
│  │     Tự động tạo PR fix vulnerabilities                         │   │
│  │                                                                 │   │
│  │  ✅ Dependency Graph                                           │   │
│  │     Visualize và audit dependencies                            │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Workflow Permissions                                                   │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │  # Minimal permissions trong workflows                         │   │
│  │  permissions:                                                  │   │
│  │    contents: read        # Chỉ đọc code                        │   │
│  │    actions: read         # Đọc workflow info                   │   │
│  │    security-events: write # Cho CodeQL upload                  │   │
│  │                                                                 │   │
│  │  # Fork PRs không có access đến secrets                        │   │
│  │  # Chỉ maintainers có thể trigger workflows với secrets       │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Security Boundaries

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      SECURITY BOUNDARIES                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│                    ┌──────────────────────┐                             │
│                    │   PUBLIC INTERNET    │                             │
│                    └──────────┬───────────┘                             │
│                               │                                         │
│  ═══════════════════════════════════════════════════ TRUST BOUNDARY 1   │
│                               │                                         │
│      ┌────────────────────────┼────────────────────────┐               │
│      │                        ▼                        │               │
│      │    ┌──────────────────────────────────┐        │               │
│      │    │       GITHUB ACTIONS RUNNER       │        │               │
│      │    │    (Ephemeral, Isolated, Secure)  │        │               │
│      │    │                                   │        │               │
│      │    │  ┌─────────────────────────────┐ │        │               │
│      │    │  │    APPLICATION CODE          │ │        │               │
│      │    │  │  (TypeScript, Node.js 20)    │ │        │               │
│      │    │  └─────────────────────────────┘ │        │               │
│      │    │              │                   │        │               │
│      │    │  ════════════════════════════    │  TRUST BOUNDARY 2       │
│      │    │              │                   │        │               │
│      │    │  ┌───────────┴───────────┐      │        │               │
│      │    │  │   GITHUB SECRETS      │      │        │               │
│      │    │  │   (Encrypted at Rest) │      │        │               │
│      │    │  │   - GITHUB_TOKEN_*    │      │        │               │
│      │    │  │   - NOTION_API_KEY    │      │        │               │
│      │    │  │   - TELEGRAM_*        │      │        │               │
│      │    │  └───────────────────────┘      │        │               │
│      │    │                                   │        │               │
│      │    └──────────────────────────────────┘        │               │
│      │         GITHUB INFRASTRUCTURE                   │               │
│      └─────────────────────────────────────────────────┘               │
│                                                                         │
│  ═══════════════════════════════════════════════════ TRUST BOUNDARY 3   │
│                               │                                         │
│      ┌────────────────────────┼────────────────────────┐               │
│      │                        ▼                        │               │
│      │  ┌──────────┐  ┌──────────┐  ┌──────────┐      │               │
│      │  │ GitHub   │  │  Notion  │  │ Telegram │      │               │
│      │  │   API    │  │   API    │  │   API    │      │               │
│      │  └──────────┘  └──────────┘  └──────────┘      │               │
│      │            EXTERNAL APIs (HTTPS)                │               │
│      └─────────────────────────────────────────────────┘               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘

Key Points:
• Trust Boundary 1: Internet ↔ GitHub Infrastructure (GitHub handles)
• Trust Boundary 2: Application ↔ Secrets (GitHub Secrets encryption)
• Trust Boundary 3: Runner ↔ External APIs (HTTPS, token auth)
• Ephemeral runner: Không persistent state giữa các runs
• Secrets không bao giờ exposed trong logs
```

---

## Scalability

```
┌─────────────────────────────────────────────────────────────────────────┐
│                       SCALABILITY LIMITS                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Current Capacity (Multi-Account)                                       │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │ Metric                    │ Limit            │ Bottleneck      │    │
│  ├────────────────────────────────────────────────────────────────┤    │
│  │ Accounts                  │ Unlimited        │ Token mgmt      │    │
│  │ Projects per account      │ 30               │ Search API      │    │
│  │ Total projects            │ Unlimited        │ Sync time       │    │
│  │ Issues per sync           │ 1000/account     │ Pagination      │    │
│  │ Notion pages              │ Unlimited        │ Rate limit      │    │
│  │ Sync frequency            │ 5 min            │ GitHub Actions  │    │
│  │ Users                     │ 1                │ Design          │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  Future Scaling Options                                                 │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  If > 30 repos:                                                         │
│  • Split into multiple Search API calls                                │
│  • Or use per-repo fetch (more API calls but no limit)                 │
│                                                                         │
│  If > 1000 issues:                                                      │
│  • Pagination already implemented                                       │
│  • Consider archiving old closed issues                                │
│                                                                         │
│  If multi-user needed:                                                  │
│  • Deploy separate instance per user                                   │
│  • Or migrate to proper backend with auth                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

**Cập nhật lần cuối:** 2025-11-29
