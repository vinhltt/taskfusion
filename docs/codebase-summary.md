# Codebase Summary - Task Manager Bot

**Phiên bản:** 1.0.0 (MVP)
**Cập nhật:** 2025-11-29

---

## Tổng Quan

Project này là một **Personal Task Manager Bot** sử dụng GitHub Actions làm serverless scheduler để:
1. Đồng bộ GitHub Issues về Notion database
2. Gửi thông báo hàng ngày qua Telegram

---

## Cấu Trúc Thư Mục

```
taskfusion/
├── .github/
│   └── workflows/
│       ├── sync.yml              # Workflow đồng bộ (mỗi 15 phút)
│       └── notify.yml            # Workflow thông báo (7:30 AM)
│
├── src/
│   ├── sources/                  # API clients cho external sources
│   │   └── github.ts             # GitHub Issues fetcher
│   │
│   ├── services/                 # Business logic services
│   │   ├── notion.ts             # Notion CRUD operations
│   │   └── telegram.ts           # Telegram notifications
│   │
│   ├── types/                    # TypeScript type definitions
│   │   ├── task.ts               # Common Task interface
│   │   ├── github.ts             # GitHub-specific types
│   │   └── notion.ts             # Notion-specific types
│   │
│   ├── config/                   # Configuration
│   │   ├── accounts.ts           # Multi-account & multi-project config
│   │   └── env.ts                # Environment variables
│   │
│   ├── utils/                    # Shared utilities
│   │   ├── retry.ts              # Retry với exponential backoff
│   │   ├── logger.ts             # Logging utility
│   │   └── date.ts               # Date formatting
│   │
│   ├── sync.ts                   # Entry point: npm run sync
│   └── notify.ts                 # Entry point: npm run notify
│
├── tests/                        # Unit tests (mirror src/)
│   ├── sources/
│   ├── services/
│   └── utils/
│
├── docs/                         # Documentation
│   ├── project-overview-pdr.md
│   ├── codebase-summary.md
│   ├── code-standards.md
│   └── system-architecture.md
│
├── package.json
├── tsconfig.json
├── .env.example
└── README.md
```

---

## Mô Tả Chi Tiết Các Thư Mục

### `.github/workflows/`
Chứa GitHub Actions workflow files:

| File | Mô tả | Schedule |
|------|-------|----------|
| `sync.yml` | Đồng bộ issues từ GitHub → Notion | `*/15 * * * *` (15 phút) |
| `notify.yml` | Gửi summary qua Telegram | `30 0 * * *` (7:30 AM UTC+7) |

### `src/sources/`
API clients để fetch data từ external sources:

| File | Mô tả | Dependencies |
|------|-------|--------------|
| `github.ts` | Fetch GitHub Issues với pagination, retry | `@octokit/rest` |

**Mở rộng trong tương lai:**
- `jira.ts` - Jira Cloud integration
- `backlog.ts` - Backlog integration

### `src/services/`
Business logic services:

| File | Mô tả | Dependencies |
|------|-------|--------------|
| `notion.ts` | CRUD operations cho Notion database | `@notionhq/client` |
| `telegram.ts` | Gửi notifications qua Telegram | `node-telegram-bot-api` |

### `src/types/`
TypeScript type definitions:

| File | Nội dung |
|------|----------|
| `task.ts` | `Task`, `TaskStatus`, `TaskSource` interfaces |
| `github.ts` | `GitHubIssue`, `GitHubLabel` types |
| `notion.ts` | `NotionPage`, `NotionProperties` types |

### `src/config/`
Configuration files:

| File | Nội dung |
|------|----------|
| `accounts.ts` | Multi-account & multi-project configuration |
| `env.ts` | Type-safe environment variables |

**accounts.ts structure:**
```typescript
interface AccountConfig {
  id: string;              // "work", "personal", "freelance"
  name: string;            // "Company A", "Personal"
  username: string;        // GitHub username for this account
  tokenEnvVar: string;     // "GITHUB_TOKEN_WORK"
  projects: ProjectConfig[];
}

interface ProjectConfig {
  id: string;              // "frontend", "backend"
  name: string;            // "Frontend App"
  owner: string;           // GitHub org/user
  repo: string;            // Repository name
  enabled: boolean;        // Toggle sync on/off
}
```

### `src/utils/`
Shared utilities:

| File | Chức năng |
|------|-----------|
| `retry.ts` | Retry với exponential backoff |
| `logger.ts` | Structured logging |
| `date.ts` | Date formatting cho Vietnam timezone |

---

## Entry Points

### `src/sync.ts`
```
npm run sync
```
- Loop qua tất cả accounts trong config
- Với mỗi account, fetch issues từ enabled projects
- Transform thành common Task schema (với account/project context)
- Upsert vào Notion database
- Log kết quả sync per account

### `src/notify.ts`
```
npm run notify
```
- Query Notion cho tasks due today/overdue
- Format message theo template
- Gửi qua Telegram Bot API

---

## Data Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                   SYNC FLOW (Multi-Account)                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  GitHub Actions (cron)                                          │
│       │                                                         │
│       ▼                                                         │
│  src/sync.ts                                                    │
│       │                                                         │
│       ├──► src/config/accounts.ts (load accounts & projects)  │
│       │                                                         │
│       │    FOR EACH account:                                    │
│       │    ┌─────────────────────────────────────────────────┐ │
│       │    │                                                 │ │
│       │    │  Get token: process.env[account.tokenEnvVar]   │ │
│       │    │       │                                         │ │
│       │    │       ▼                                         │ │
│       │    │  FOR EACH project in account.projects:         │ │
│       │    │       │                                         │ │
│       ├────┼──► src/sources/github.ts                       │ │
│       │    │         │                                       │ │
│       │    │         └──► GitHub REST API                   │ │
│       │    │                   │                             │ │
│       │    │                   ▼                             │ │
│       │    │         GitHubIssue[] + context                │ │
│       │    │                                                 │ │
│       ├────┼──► src/types/task.ts (transform with context)  │ │
│       │    │         │                                       │ │
│       │    │         ▼                                       │ │
│       │    │       Task[] (with accountId, projectId)       │ │
│       │    │                                                 │ │
│       │    └─────────────────────────────────────────────────┘ │
│       │                                                         │
│       └──► src/services/notion.ts                              │
│                 │                                               │
│                 └──► Notion API (upsert all tasks)             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                       NOTIFY FLOW                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  GitHub Actions (cron 7:30 AM)                                  │
│       │                                                         │
│       ▼                                                         │
│  src/notify.ts                                                  │
│       │                                                         │
│       ├──► src/services/notion.ts                              │
│       │         │                                               │
│       │         └──► Notion API (query)                        │
│       │                   │                                     │
│       │                   ▼                                     │
│       │         Task[] (due today/overdue)                     │
│       │                                                         │
│       └──► src/services/telegram.ts                            │
│                 │                                               │
│                 └──► Telegram Bot API                          │
│                           │                                     │
│                           ▼                                     │
│                     Message sent                                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Dependencies

### Production Dependencies

| Package | Version | Mục đích |
|---------|---------|----------|
| `@octokit/rest` | ^20.x | GitHub REST API client |
| `@notionhq/client` | ^2.x | Notion API client |
| `node-telegram-bot-api` | ^0.64.x | Telegram Bot API |
| `dotenv` | ^16.x | Environment variables |
| `date-fns` | ^3.x | Date manipulation |
| `date-fns-tz` | ^3.x | Timezone support |

### Dev Dependencies

| Package | Mục đích |
|---------|----------|
| `typescript` | TypeScript compiler |
| `ts-node` | Run TypeScript directly |
| `jest` | Testing framework |
| `@types/*` | Type definitions |
| `eslint` | Linting |
| `prettier` | Code formatting |

---

## Environment Variables

### GitHub Tokens (Multi-Account)
| Variable | Mô tả | Bắt buộc |
|----------|-------|----------|
| `GITHUB_TOKEN_WORK` | PAT cho work account | Tùy config |
| `GITHUB_TOKEN_PERSONAL` | PAT cho personal account | Tùy config |
| `GITHUB_TOKEN_FREELANCE` | PAT cho freelance account | Tùy config |

*Tên biến được định nghĩa trong `accounts.ts` qua field `tokenEnvVar`*

### Other Services
| Variable | Mô tả | Bắt buộc |
|----------|-------|----------|
| `NOTION_API_KEY` | Notion Integration Token | ✅ |
| `NOTION_DATABASE_ID` | ID của Notion database | ✅ |
| `TELEGRAM_BOT_TOKEN` | Telegram Bot Token | ✅ |
| `TELEGRAM_CHAT_ID` | Chat ID để gửi notification | ✅ |
| `TZ` | Timezone (default: Asia/Ho_Chi_Minh) | ❌ |

---

## Scripts

| Script | Command | Mô tả |
|--------|---------|-------|
| `build` | `tsc` | Compile TypeScript |
| `sync` | `ts-node src/sync.ts` | Chạy sync |
| `notify` | `ts-node src/notify.ts` | Chạy notification |
| `test` | `jest` | Chạy tests |
| `lint` | `eslint src/` | Lint code |

---

## Mở Rộng Trong Tương Lai

### Phase 2: Jira Integration
```
src/sources/
├── github.ts
└── jira.ts          # NEW: Jira Cloud API client
```

### Phase 3: Backlog Integration
```
src/sources/
├── github.ts
├── jira.ts
└── backlog.ts       # NEW: Backlog API client
```

### Phase 4: Two-way Sync
```
src/
├── sync.ts
├── notify.ts
└── reverse-sync.ts  # NEW: Notion → External sources
```

---

**Cập nhật lần cuối:** 2025-11-29
