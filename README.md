# Task Manager Bot

[![Security](https://img.shields.io/badge/Security-Enabled-green?logo=github)](SECURITY.md)
[![CodeQL](https://github.com/your-username/taskfusion/actions/workflows/codeql.yml/badge.svg)](https://github.com/your-username/taskfusion/actions/workflows/codeql.yml)
[![Dependabot](https://img.shields.io/badge/Dependabot-Enabled-blue?logo=dependabot)](https://github.com/your-username/taskfusion/security/dependabot)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Bot quản lý task cá nhân - tự động đồng bộ GitHub Issues về Notion và gửi thông báo hàng ngày qua Telegram.

## Tính Năng

- **Multi-account**: Hỗ trợ nhiều GitHub accounts (work, personal, freelance)
- **Multi-project**: Quản lý nhiều repos trong mỗi account
- **Sync tự động**: Đồng bộ GitHub Issues mỗi 15 phút
- **Centralized dashboard**: Quản lý tất cả tasks trên Notion
- **Daily notification**: Nhận summary qua Telegram lúc 7:30 AM
- **Zero cost**: Chạy hoàn toàn trên free tier (GitHub Actions)

## Tech Stack

| Component | Technology |
|-----------|------------|
| Runtime | Node.js 20 |
| Language | TypeScript |
| Scheduler | GitHub Actions |
| Database | Notion |
| Notification | Telegram Bot |

## Quick Start

### 1. Clone repository

```bash
git clone https://github.com/your-username/taskfusion.git
cd taskfusion
npm install
```

### 2. Cấu hình environment variables

```bash
cp .env.example .env
```

Điền các giá trị sau vào `.env`:

**GitHub Tokens (mỗi account một token):**
| Variable | Mô tả | Cách lấy |
|----------|-------|----------|
| `GITHUB_TOKEN_WORK` | PAT cho work account | [github.com/settings/tokens](https://github.com/settings/tokens) |
| `GITHUB_TOKEN_PERSONAL` | PAT cho personal account | Tạo với account personal |
| `GITHUB_TOKEN_FREELANCE` | PAT cho freelance account | Tạo với account freelance |

**Các services khác:**
| Variable | Mô tả | Cách lấy |
|----------|-------|----------|
| `NOTION_API_KEY` | Notion integration token | [notion.so/my-integrations](https://www.notion.so/my-integrations) |
| `NOTION_DATABASE_ID` | ID của Notion database | Copy từ URL database |
| `TELEGRAM_BOT_TOKEN` | Bot token | Chat với @BotFather |
| `TELEGRAM_CHAT_ID` | Chat ID | Chat với @userinfobot |

### 3. Cấu hình accounts & projects

Chỉnh sửa `src/config/accounts.ts`:

```typescript
export const ACCOUNTS: AccountConfig[] = [
  {
    id: 'work',
    name: 'Company A',
    username: 'your-work-username',
    tokenEnvVar: 'GITHUB_TOKEN_WORK',
    projects: [
      {
        id: 'frontend',
        name: 'Frontend App',
        owner: 'company-a',
        repo: 'frontend',
        enabled: true
      },
      {
        id: 'backend',
        name: 'Backend API',
        owner: 'company-a',
        repo: 'backend-api',
        enabled: true
      }
    ]
  },
  {
    id: 'personal',
    name: 'Personal',
    username: 'your-personal-username',
    tokenEnvVar: 'GITHUB_TOKEN_PERSONAL',
    projects: [
      {
        id: 'side-project',
        name: 'Side Project',
        owner: 'your-username',
        repo: 'side-project',
        enabled: true
      }
    ]
  }
];
```

### 4. Setup Notion Database

Tạo database với các properties sau:

| Property | Type | Mô tả |
|----------|------|-------|
| Title | Title | Task title |
| Account | Select | work / personal / freelance |
| Account Name | Text | "Company A", "Personal" |
| Project | Select | frontend / backend / mobile |
| Project Name | Text | "Frontend App", "Backend API" |
| Source | Select | GitHub / Jira / Backlog |
| Status | Select | Open / In Progress / Done / Closed |
| Priority | Select | High / Medium / Low |
| Assignee | Text | Username hoặc "Unassigned" |
| Labels | Multi-select | GitHub labels |
| Due Date | Date | Deadline |
| External URL | URL | Link to issue |
| External ID | Text | Unique ID cho dedup |
| Last Synced | Date | Thời gian sync gần nhất |
| Created At | Date | Ngày tạo issue |

### 5. Chạy thử

```bash
# Sync
npm run sync

# Notification
npm run notify
```

## GitHub Actions Setup

### 1. Thêm secrets

Vào **Settings → Secrets and variables → Actions**, thêm:

**GitHub tokens (mỗi account):**
- `GITHUB_TOKEN_WORK`
- `GITHUB_TOKEN_PERSONAL`
- `GITHUB_TOKEN_FREELANCE`

**Các services khác:**
- `NOTION_API_KEY`
- `NOTION_DATABASE_ID`
- `TELEGRAM_BOT_TOKEN`
- `TELEGRAM_CHAT_ID`

### 2. Enable workflows

Workflows sẽ tự động chạy sau khi push code:

- **Sync**: Mỗi 15 phút
- **Notify**: 7:30 AM (UTC+7)

## Cấu Trúc Project

```
taskfusion/
├── .github/workflows/    # GitHub Actions
│   ├── sync.yml
│   └── notify.yml
├── src/
│   ├── sources/          # API clients
│   │   └── github.ts
│   ├── services/         # Business logic
│   │   ├── notion.ts
│   │   └── telegram.ts
│   ├── types/            # TypeScript types
│   ├── config/           # Configuration
│   ├── utils/            # Utilities
│   ├── sync.ts           # Entry: sync
│   └── notify.ts         # Entry: notify
├── docs/                 # Documentation
└── tests/                # Unit tests
```

## Scripts

| Script | Mô tả |
|--------|-------|
| `npm run build` | Compile TypeScript |
| `npm run sync` | Chạy đồng bộ |
| `npm run notify` | Gửi notification |
| `npm run test` | Chạy tests |
| `npm run lint` | Lint code |

## Telegram Message Format

```
📅 Task Summary - 29/11/2025 (Thứ 6)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🏢 WORK - Company A (3 tasks)

🔴 [Frontend App] Fix login redirect bug
   └─ github.com/company-a/frontend/issues/142

🟡 [Backend API] Add rate limiting
   └─ github.com/company-a/backend/issues/89

🟢 [Backend API] Update docs
   └─ github.com/company-a/backend/issues/91

━━━━━━━━━━━━━━━━━━━━━━━━━━━━

👤 PERSONAL (1 task)

🟡 [Side Project] Implement feature X
   └─ github.com/your-username/side-project/issues/12

━━━━━━━━━━━━━━━━━━━━━━━━━━━━

💼 FREELANCE - Client X (2 tasks)

🔴 [Mobile App] Fix crash on login
   └─ github.com/client-x/mobile/issues/45

━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📊 Total: 6 tasks | 2 high priority

🔗 View all in Notion
```

## Roadmap

- [x] **Phase 1 (MVP)**: GitHub Issues → Notion → Telegram
- [ ] **Phase 2**: Jira Cloud integration
- [ ] **Phase 3**: Backlog integration
- [ ] **Phase 4**: Two-way sync

## Tài Liệu

- [Project Overview & PDR](docs/project-overview-pdr.md)
- [Codebase Summary](docs/codebase-summary.md)
- [Code Standards](docs/code-standards.md)
- [System Architecture](docs/system-architecture.md)
- [Security Policy](SECURITY.md)

## Bảo Mật

Dự án này được thiết kế với bảo mật là ưu tiên hàng đầu:

- **Secret Scanning**: Tự động phát hiện tokens/keys bị commit
- **CodeQL Analysis**: Static code analysis tìm vulnerabilities
- **Dependabot**: Tự động cập nhật dependencies có lỗ hổng
- **Minimal Permissions**: Tokens chỉ cần quyền read-only

Xem chi tiết tại [SECURITY.md](SECURITY.md).

### Báo Cáo Lỗ Hổng

Nếu phát hiện lỗ hổng bảo mật, **KHÔNG** tạo public issue. Vui lòng sử dụng [GitHub Security Advisories](../../security/advisories/new) để báo cáo riêng tư.

## Troubleshooting

### Sync không chạy
- Kiểm tra GitHub Actions logs
- Verify secrets đã được thêm đúng
- Check rate limits

### Telegram không nhận được message
- Verify `TELEGRAM_CHAT_ID` đúng
- Check bot token còn valid
- Đảm bảo đã chat với bot trước

### Notion không cập nhật
- Kiểm tra integration đã được connect với database
- Verify `NOTION_DATABASE_ID` đúng
- Check Notion API logs

## License

MIT
