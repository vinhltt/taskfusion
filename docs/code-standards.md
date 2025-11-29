# Quy Chuẩn Code & Best Practices

**Dự án:** Personal Task Manager Bot
**Ngôn ngữ:** TypeScript
**Cập nhật:** 2025-11-29

---

## Mục Lục
- [Nguyên Tắc Chung](#nguyên-tắc-chung)
- [Quy Chuẩn TypeScript](#quy-chuẩn-typescript)
- [Quy Tắc Đặt Tên](#quy-tắc-đặt-tên)
- [Tổ Chức File](#tổ-chức-file)
- [Cấu Trúc Code](#cấu-trúc-code)
- [Xử Lý Lỗi](#xử-lý-lỗi)
- [Quy Chuẩn Bảo Mật](#quy-chuẩn-bảo-mật)
- [Pattern Tích Hợp API](#pattern-tích-hợp-api)
- [Quy Chuẩn Testing](#quy-chuẩn-testing)
- [Yêu Cầu Documentation](#yêu-cầu-documentation)

---

## Nguyên Tắc Chung

### Giá Trị Cốt Lõi
1. **Đơn giản**: Viết code đơn giản, dễ đọc thay vì abstractions phức tạp
2. **Type Safety**: Tận dụng tối đa hệ thống type của TypeScript
3. **Maintainability**: Code phải dễ hiểu và dễ sửa đổi
4. **Modularity**: Components phải loosely coupled và highly cohesive
5. **Testability**: Viết code dễ test

### Triết Lý Phát Triển
- **Fail Fast**: Validate input sớm, throw errors rõ ràng
- **Explicit Over Implicit**: Rõ ràng về ý định
- **DRY (Don't Repeat Yourself)**: Tách common patterns
- **YAGNI (You Aren't Gonna Need It)**: Không over-engineer cho nhu cầu tương lai
- **Separation of Concerns**: Tách business logic khỏi I/O operations

---

## Quy Chuẩn TypeScript

### Cấu Hình TypeScript
```json
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "strictFunctionTypes": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noImplicitReturns": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "target": "ES2022",
    "module": "commonjs",
    "moduleResolution": "node",
    "outDir": "./dist",
    "rootDir": "./src"
  }
}
```

### Định Nghĩa Types

#### Luôn Định Nghĩa Types
```typescript
// ✅ Tốt: Types rõ ràng
interface Task {
  id: string;
  title: string;
  status: TaskStatus;
  createdAt: Date;
}

function createTask(data: TaskInput): Task {
  // Implementation
}

// ❌ Xấu: Implicit any
function createTask(data) {
  // Implementation
}
```

#### Dùng Enums Cho Tập Cố Định
```typescript
// ✅ Tốt: Type-safe enums
enum TaskStatus {
  Open = 'open',
  InProgress = 'in_progress',
  Done = 'done',
  Closed = 'closed'
}

// ❌ Xấu: Magic strings
const status = 'open'; // Không type safety
```

#### Dùng Union Types Cho Variants
```typescript
// ✅ Tốt: Discriminated unions
type TaskSource =
  | { type: 'github'; owner: string; repo: string; issueNumber: number }
  | { type: 'jira'; projectKey: string; issueKey: string }
  | { type: 'backlog'; projectId: number; issueId: number };

// ❌ Xấu: Optional properties
interface TaskSource {
  type: string;
  owner?: string;
  repo?: string;
  issueNumber?: number;
  projectKey?: string;
  // Quá nhiều optional fields
}
```

#### Dùng Readonly Cho Immutability
```typescript
// ✅ Tốt: Ngăn mutations
interface Config {
  readonly accounts: readonly AccountConfig[];
  readonly notionDatabaseId: string;
}

// ❌ Xấu: Mutable config
interface Config {
  accounts: AccountConfig[];
  notionDatabaseId: string;
}
```

---

## Quy Tắc Đặt Tên

### Quy Tắc Chung
- **camelCase**: Variables, functions, methods
- **PascalCase**: Classes, interfaces, types, enums
- **UPPER_SNAKE_CASE**: Constants, environment variables
- **kebab-case**: Tên file, tên thư mục

### Variables
```typescript
// ✅ Tốt: Tên mô tả rõ ràng
const githubApiToken = process.env.GITHUB_TOKEN;
const unassignedIssues = issues.filter(i => !i.assignee);
const syncStartTime = Date.now();

// ❌ Xấu: Viết tắt không rõ nghĩa
const token = process.env.GITHUB_TOKEN;
const uIssues = issues.filter(i => !i.assignee);
const t = Date.now();
```

### Functions
```typescript
// ✅ Tốt: Pattern động từ-danh từ
async function fetchGitHubIssues(repo: RepoConfig): Promise<Issue[]> {}
function formatTaskTitle(issue: GitHubIssue): string {}
async function upsertNotionTask(task: Task): Promise<void> {}

// ❌ Xấu: Mục đích không rõ
async function getStuff(repo: RepoConfig): Promise<Issue[]> {}
function format(issue: GitHubIssue): string {}
```

### Interfaces & Types
```typescript
// ✅ Tốt: Tên rõ ràng, mô tả
interface GitHubIssue {
  number: number;
  title: string;
  state: 'open' | 'closed';
}

interface NotionTaskProperties {
  title: string;
  status: TaskStatus;
  externalId: string;
}

type SyncResult = {
  success: boolean;
  tasksCreated: number;
  tasksUpdated: number;
  errors: string[];
};

// ❌ Xấu: Tên quá chung
interface Data {
  number: number;
  title: string;
}
```

### Files & Directories
```typescript
// ✅ Tốt: Tổ chức rõ ràng
src/
  sources/
    github.ts          // GitHub API client
  services/
    notion.ts          // Notion service
    telegram.ts        // Telegram service
  types/
    task.ts            // Task-related types
    github.ts          // GitHub-specific types
  config/
    accounts.ts        // Multi-account configuration
  utils/
    retry.ts           // Retry utility
    logger.ts          // Logging utility

// ❌ Xấu: Tổ chức không rõ
src/
  gh.ts
  n.ts
  stuff.ts
```

---

## Tổ Chức File

### Cấu Trúc Project
```
taskfusion/
├── .github/
│   └── workflows/
│       ├── sync.yml              # Sync workflow
│       └── notify.yml            # Notification workflow
├── src/
│   ├── sources/                  # External API clients
│   │   └── github.ts
│   ├── services/                 # Business logic services
│   │   ├── notion.ts
│   │   └── telegram.ts
│   ├── types/                    # TypeScript type definitions
│   │   ├── task.ts
│   │   ├── github.ts
│   │   └── notion.ts
│   ├── config/                   # Configuration files
│   │   ├── accounts.ts
│   │   └── env.ts
│   ├── utils/                    # Shared utilities
│   │   ├── retry.ts
│   │   ├── logger.ts
│   │   └── date.ts
│   ├── sync.ts                   # Sync entry point
│   └── notify.ts                 # Notify entry point
├── tests/                        # Test files (mirror src/)
│   ├── sources/
│   │   └── github.test.ts
│   ├── services/
│   │   └── notion.test.ts
│   └── utils/
│       └── retry.test.ts
├── docs/                         # Documentation
├── package.json
├── tsconfig.json
├── .env.example
└── README.md
```

### Giới Hạn Kích Thước File
- **Tối đa 300 dòng** mỗi file (không tính tests)
- **Tối đa 50 dòng** mỗi function
- **Tối đa 5 parameters** mỗi function (dùng objects nếu nhiều hơn)
- Tách file lớn thành modules nhỏ hơn

### Tổ Chức Import
```typescript
// ✅ Tốt: Nhóm và sắp xếp
// 1. Node built-ins
import { promisify } from 'util';
import * as fs from 'fs';

// 2. External dependencies
import { Octokit } from '@octokit/rest';
import { Client as NotionClient } from '@notionhq/client';

// 3. Internal absolute imports
import { Task, TaskStatus } from '@/types/task';
import { logger } from '@/utils/logger';

// 4. Relative imports
import { AccountConfig } from './config/accounts';

// ❌ Xấu: Thứ tự ngẫu nhiên
import { AccountConfig } from './config/accounts';
import { Octokit } from '@octokit/rest';
import { Task } from '@/types/task';
import * as fs from 'fs';
```

---

## Cấu Trúc Code

### Cấu Trúc Function
```typescript
// ✅ Tốt: Rõ ràng, single responsibility
async function syncGitHubIssues(account: AccountConfig): Promise<SyncResult> {
  // 1. Validate input
  validateAccountConfig(account);

  // 2. Fetch data
  const issues = await fetchIssuesFromGitHub(account);

  // 3. Transform data
  const tasks = issues.map(issue => transformGitHubIssueToTask(issue, account));

  // 4. Persist data
  const result = await upsertTasksToNotion(tasks);

  // 5. Return result
  return {
    success: true,
    tasksCreated: result.created,
    tasksUpdated: result.updated,
    errors: result.errors
  };
}

// ❌ Xấu: Multiple responsibilities, flow không rõ
async function doSync(account) {
  const octokit = new Octokit({ auth: process.env.GITHUB_TOKEN });
  const notion = new NotionClient({ auth: process.env.NOTION_TOKEN });
  const issues = await octokit.issues.listForRepo({ ... });
  // Mọi thứ trộn lẫn...
}
```

### Cấu Trúc Class
```typescript
// ✅ Tốt: Separation of concerns rõ ràng
class GitHubClient {
  private readonly octokit: Octokit;
  private readonly rateLimiter: RateLimiter;

  constructor(token: string) {
    this.octokit = new Octokit({ auth: token });
    this.rateLimiter = new RateLimiter({ requestsPerHour: 4000 });
  }

  /**
   * Fetch tất cả issues cho một repository
   */
  async fetchIssues(project: ProjectConfig): Promise<GitHubIssue[]> {
    await this.rateLimiter.waitIfNeeded();

    const response = await this.octokit.issues.listForRepo({
      owner: project.owner,
      repo: project.repo,
      state: 'all',
      per_page: 100
    });

    return response.data;
  }

  /**
   * Fetch issues được assign cho user cụ thể
   */
  async fetchAssignedIssues(username: string): Promise<GitHubIssue[]> {
    await this.rateLimiter.waitIfNeeded();

    const response = await this.octokit.search.issuesAndPullRequests({
      q: `assignee:${username} is:issue`,
      per_page: 100
    });

    return response.data.items;
  }
}
```

### Module Exports
```typescript
// ✅ Tốt: Named exports (tree-shakeable)
export { GitHubClient } from './sources/github';
export { NotionService } from './services/notion';
export type { Task, TaskStatus } from './types/task';

// ❌ Xấu: Default exports (khó refactor)
export default GitHubClient;
```

---

## Xử Lý Lỗi

### Patterns Xử Lý Lỗi

#### Dùng Custom Error Classes
```typescript
// ✅ Tốt: Custom error types
export class GitHubApiError extends Error {
  constructor(
    message: string,
    public readonly statusCode: number,
    public readonly response?: unknown
  ) {
    super(message);
    this.name = 'GitHubApiError';
  }
}

export class NotionSyncError extends Error {
  constructor(
    message: string,
    public readonly taskId: string,
    public readonly cause?: Error
  ) {
    super(message);
    this.name = 'NotionSyncError';
  }
}

// Usage
throw new GitHubApiError('Rate limit exceeded', 429, response);

// ❌ Xấu: Generic errors
throw new Error('Something went wrong');
```

#### Xử Lý Lỗi Ở Level Phù Hợp
```typescript
// ✅ Tốt: Xử lý lỗi ở nơi có thể recover
async function syncAllAccounts(accounts: AccountConfig[]): Promise<SyncSummary> {
  const results: SyncResult[] = [];

  for (const account of accounts) {
    try {
      const result = await syncAccountIssues(account);
      results.push(result);
    } catch (error) {
      logger.error(`Không thể sync ${account.name}`, error);
      results.push({
        success: false,
        accountId: account.id,
        error: error instanceof Error ? error.message : 'Lỗi không xác định'
      });
      // Tiếp tục với account tiếp theo
    }
  }

  return { results, totalAccounts: accounts.length };
}

// ❌ Xấu: Để error kill toàn bộ sync
async function syncAllAccounts(accounts: AccountConfig[]): Promise<SyncSummary> {
  const results = await Promise.all(
    accounts.map(account => syncAccountIssues(account))
  );
  // Nếu một account fail, tất cả fail
}
```

#### Dùng Result Types Cho Expected Failures
```typescript
// ✅ Tốt: Result type cho expected failures
type Result<T, E = Error> =
  | { success: true; data: T }
  | { success: false; error: E };

async function fetchWithRetry<T>(
  fn: () => Promise<T>,
  maxRetries: number
): Promise<Result<T>> {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      const data = await fn();
      return { success: true, data };
    } catch (error) {
      if (attempt === maxRetries) {
        return {
          success: false,
          error: error instanceof Error ? error : new Error('Lỗi không xác định')
        };
      }
      await sleep(Math.pow(2, attempt) * 1000);
    }
  }

  throw new Error('Unreachable');
}

// Usage
const result = await fetchWithRetry(() => fetchIssues(project), 3);
if (result.success) {
  console.log(result.data);
} else {
  logger.error(result.error);
}
```

#### Validate Inputs Sớm
```typescript
// ✅ Tốt: Validate ở entry points
function validateAccountConfig(account: unknown): asserts account is AccountConfig {
  if (typeof account !== 'object' || account === null) {
    throw new Error('Account config phải là object');
  }

  const a = account as Record<string, unknown>;

  if (typeof a.id !== 'string' || a.id.trim() === '') {
    throw new Error('Account id phải là string không rỗng');
  }

  if (typeof a.username !== 'string' || a.username.trim() === '') {
    throw new Error('Account username phải là string không rỗng');
  }
}

// ❌ Xấu: Giả định input valid
function syncAccount(account: any) {
  const issues = await fetchIssues(account.username);
  // Crash nếu username undefined
}
```

---

## Quy Chuẩn Bảo Mật

### Nguyên Tắc Bảo Mật Cốt Lõi

1. **Defense in Depth**: Nhiều lớp bảo vệ, không phụ thuộc một lớp duy nhất
2. **Least Privilege**: Chỉ cấp quyền tối thiểu cần thiết
3. **Fail Secure**: Khi có lỗi, fail về trạng thái an toàn
4. **Input Validation**: Validate tất cả input từ bên ngoài
5. **Secure by Default**: Cấu hình mặc định phải an toàn

### Quản Lý Secrets

#### Không Bao Giờ Hardcode Secrets
```typescript
// ❌ TUYỆT ĐỐI KHÔNG làm điều này
const GITHUB_TOKEN = "ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx";
const NOTION_KEY = "secret_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx";
const config = {
  password: "super_secret_password",
  apiKey: "sk-1234567890"
};

// ✅ Luôn sử dụng environment variables
const GITHUB_TOKEN = process.env.GITHUB_TOKEN;
const NOTION_KEY = process.env.NOTION_API_KEY;

// ✅ Validate environment variables khi khởi động
function validateEnv(): void {
  const required = ['GITHUB_TOKEN', 'NOTION_API_KEY', 'TELEGRAM_BOT_TOKEN'];
  const missing = required.filter(key => !process.env[key]);

  if (missing.length > 0) {
    throw new Error(`Missing required env vars: ${missing.join(', ')}`);
  }
}
```

#### Không Log Secrets
```typescript
// ❌ NGUY HIỂM: Log sensitive data
logger.info(`Connecting with token: ${token}`);
logger.debug(`API response: ${JSON.stringify(response)}`); // Có thể chứa tokens

// ✅ Chỉ log metadata an toàn
logger.info(`Connecting to GitHub API for account: ${accountId}`);
logger.debug(`API response status: ${response.status}, items: ${response.data.length}`);

// ✅ Mask sensitive data nếu cần log
function maskToken(token: string): string {
  if (token.length <= 8) return '***';
  return `${token.substring(0, 4)}...${token.substring(token.length - 4)}`;
}
logger.debug(`Using token: ${maskToken(token)}`); // ghp_...xxxx
```

### Input Validation & Sanitization

#### Validate External Input
```typescript
// ✅ Validate input từ API responses
interface GitHubIssueResponse {
  number: number;
  title: string;
  state: string;
  html_url: string;
}

function validateGitHubIssue(data: unknown): GitHubIssueResponse {
  if (typeof data !== 'object' || data === null) {
    throw new ValidationError('Invalid issue data: not an object');
  }

  const issue = data as Record<string, unknown>;

  if (typeof issue.number !== 'number' || issue.number <= 0) {
    throw new ValidationError('Invalid issue number');
  }

  if (typeof issue.title !== 'string' || issue.title.trim() === '') {
    throw new ValidationError('Invalid issue title');
  }

  if (typeof issue.state !== 'string' || !['open', 'closed'].includes(issue.state)) {
    throw new ValidationError('Invalid issue state');
  }

  if (typeof issue.html_url !== 'string' || !isValidUrl(issue.html_url)) {
    throw new ValidationError('Invalid issue URL');
  }

  return issue as GitHubIssueResponse;
}

// ✅ Validate URLs
function isValidUrl(url: string): boolean {
  try {
    const parsed = new URL(url);
    return ['http:', 'https:'].includes(parsed.protocol);
  } catch {
    return false;
  }
}
```

#### Sanitize Output
```typescript
// ✅ Sanitize trước khi gửi qua Telegram (Markdown injection)
function sanitizeMarkdown(text: string): string {
  // Escape các ký tự đặc biệt của Markdown
  return text
    .replace(/\\/g, '\\\\')
    .replace(/`/g, '\\`')
    .replace(/\*/g, '\\*')
    .replace(/_/g, '\\_')
    .replace(/\[/g, '\\[')
    .replace(/\]/g, '\\]');
}

// ✅ Giới hạn độ dài để tránh DoS
function truncateString(str: string, maxLength: number): string {
  if (str.length <= maxLength) return str;
  return str.substring(0, maxLength - 3) + '...';
}

const safeTitle = truncateString(sanitizeMarkdown(issue.title), 200);
```

### Xử Lý Lỗi An Toàn

#### Không Expose Internal Details
```typescript
// ❌ Expose internal errors ra bên ngoài
try {
  await notionClient.createPage(data);
} catch (error) {
  // Gửi full stack trace cho user
  await telegram.sendMessage(`Error: ${error.stack}`);
}

// ✅ Log internal, trả về generic message
try {
  await notionClient.createPage(data);
} catch (error) {
  // Log chi tiết cho debugging
  logger.error('Notion API error', {
    error: error instanceof Error ? error.message : 'Unknown error',
    taskId: task.externalId,
    // Không log sensitive data
  });

  // Trả về message generic
  throw new SyncError('Failed to sync task to Notion');
}
```

#### Error Messages Không Chứa Sensitive Info
```typescript
// ❌ Leak thông tin nhạy cảm
throw new Error(`Auth failed for token ${token} on repo ${repo}`);

// ✅ Generic nhưng vẫn hữu ích
throw new AuthenticationError(
  `Authentication failed for account: ${accountId}. Please verify your token.`
);
```

### API Security

#### Rate Limiting Awareness
```typescript
// ✅ Respect rate limits để tránh bị block
class RateLimiter {
  private requestCount = 0;
  private resetTime = Date.now();
  private readonly maxRequests: number;
  private readonly windowMs: number;

  constructor(maxRequests: number, windowMs: number) {
    this.maxRequests = maxRequests;
    this.windowMs = windowMs;
  }

  async waitIfNeeded(): Promise<void> {
    const now = Date.now();

    if (now > this.resetTime) {
      this.requestCount = 0;
      this.resetTime = now + this.windowMs;
    }

    if (this.requestCount >= this.maxRequests) {
      const waitTime = this.resetTime - now;
      await sleep(waitTime);
      this.requestCount = 0;
      this.resetTime = Date.now() + this.windowMs;
    }

    this.requestCount++;
  }
}

// Usage
const notionLimiter = new RateLimiter(3, 1000); // 3 requests per second
await notionLimiter.waitIfNeeded();
await notionClient.createPage(data);
```

#### Validate API Responses
```typescript
// ✅ Không tin tưởng API response mù quáng
async function fetchIssues(project: ProjectConfig): Promise<Task[]> {
  const response = await octokit.issues.listForRepo({
    owner: project.owner,
    repo: project.repo,
    state: 'all'
  });

  // Validate response structure
  if (!Array.isArray(response.data)) {
    throw new ApiError('Invalid API response: expected array');
  }

  // Validate và transform từng item
  return response.data
    .filter(item => {
      try {
        validateGitHubIssue(item);
        return true;
      } catch (error) {
        logger.warn(`Skipping invalid issue: ${error.message}`);
        return false;
      }
    })
    .map(item => transformToTask(item));
}
```

### Dependency Security

#### npm Audit
```bash
# Chạy trong CI và local
npm audit

# Fix automatically (nếu có thể)
npm audit fix

# Xem chi tiết
npm audit --json
```

#### Lock File
```typescript
// ✅ Luôn commit package-lock.json
// Đảm bảo reproducible builds và prevent supply chain attacks

// ❌ Không ignore lock file
// .gitignore không được có: package-lock.json
```

#### Minimal Dependencies
```typescript
// ✅ Chỉ install những gì thực sự cần
// Mỗi dependency là một attack surface

// ❌ Tránh dependencies với quá nhiều transitive deps
// Kiểm tra: npm ls --all
```

### Security Code Review Checklist

Trước khi merge code, kiểm tra:

#### Secrets & Credentials
- [ ] Không có hardcoded secrets, tokens, passwords
- [ ] Environment variables được sử dụng cho tất cả credentials
- [ ] Không log sensitive data
- [ ] Error messages không chứa credentials

#### Input Validation
- [ ] Tất cả external input được validate
- [ ] URLs được validate trước khi sử dụng
- [ ] String lengths được giới hạn
- [ ] Type checking được thực hiện

#### API Security
- [ ] Rate limiting được implement
- [ ] API responses được validate
- [ ] Errors không expose internal details
- [ ] HTTPS được sử dụng cho tất cả requests

#### Dependencies
- [ ] `npm audit` không có critical/high vulnerabilities
- [ ] Chỉ dependencies cần thiết được thêm vào
- [ ] `package-lock.json` được commit

---

## Pattern Tích Hợp API

### GitHub API Integration
```typescript
// ✅ Tốt: Pagination và error handling đúng cách
class GitHubClient {
  async fetchAllIssues(project: ProjectConfig): Promise<GitHubIssue[]> {
    const issues: GitHubIssue[] = [];
    let page = 1;
    const perPage = 100;

    while (true) {
      const response = await this.retryWithBackoff(async () => {
        return this.octokit.issues.listForRepo({
          owner: project.owner,
          repo: project.repo,
          state: 'all',
          per_page: perPage,
          page
        });
      });

      if (response.data.length === 0) break;

      issues.push(...response.data);

      if (response.data.length < perPage) break;

      page++;
    }

    return issues;
  }

  private async retryWithBackoff<T>(
    fn: () => Promise<T>,
    maxRetries = 3
  ): Promise<T> {
    for (let attempt = 1; attempt <= maxRetries; attempt++) {
      try {
        return await fn();
      } catch (error) {
        if (attempt === maxRetries) throw error;

        // Exponential backoff
        const delay = Math.pow(2, attempt) * 1000;
        await sleep(delay);
      }
    }

    throw new Error('Unreachable');
  }
}
```

### Notion API Integration
```typescript
// ✅ Tốt: Batch operations và deduplication
class NotionService {
  async upsertTasks(tasks: Task[]): Promise<UpsertResult> {
    const existingTasks = await this.findExistingTasks(
      tasks.map(t => t.externalId)
    );

    const toCreate: Task[] = [];
    const toUpdate: Array<{ pageId: string; task: Task }> = [];

    for (const task of tasks) {
      const existing = existingTasks.get(task.externalId);
      if (existing) {
        toUpdate.push({ pageId: existing.id, task });
      } else {
        toCreate.push(task);
      }
    }

    // Batch operations
    const created = await this.batchCreate(toCreate);
    const updated = await this.batchUpdate(toUpdate);

    return {
      created: created.length,
      updated: updated.length,
      errors: []
    };
  }

  private async batchCreate(tasks: Task[]): Promise<string[]> {
    const BATCH_SIZE = 10; // Respect rate limits
    const results: string[] = [];

    for (let i = 0; i < tasks.length; i += BATCH_SIZE) {
      const batch = tasks.slice(i, i + BATCH_SIZE);
      const promises = batch.map(task => this.createPage(task));
      const batchResults = await Promise.all(promises);
      results.push(...batchResults);

      // Rate limiting: 3 requests/second
      if (i + BATCH_SIZE < tasks.length) {
        await sleep(1000);
      }
    }

    return results;
  }
}
```

### Telegram API Integration
```typescript
// ✅ Tốt: Message formatting và error handling
class TelegramService {
  async sendTaskSummary(tasks: Task[]): Promise<void> {
    const message = this.formatTaskSummary(tasks);

    try {
      await this.bot.sendMessage(this.chatId, message, {
        parse_mode: 'Markdown',
        disable_web_page_preview: true
      });
    } catch (error) {
      logger.error('Không thể gửi Telegram notification', error);
      throw new TelegramError('Gửi notification thất bại', error);
    }
  }

  private formatTaskSummary(tasks: Task[]): string {
    // Group by account
    const byAccount = this.groupByAccount(tasks);

    let message = `📅 Task Summary - ${this.formatDate(new Date())}\n\n`;

    for (const [accountId, accountTasks] of byAccount) {
      const account = accountTasks[0];
      message += `━━━━━━━━━━━━━━━━━━━━━━━━━━━━\n\n`;
      message += `🏢 ${account.accountName} (${accountTasks.length} tasks)\n\n`;

      for (const task of accountTasks) {
        const priority = this.getPriorityEmoji(task.priority);
        message += `${priority} [${task.projectName}] ${task.title}\n`;
        message += `   └─ ${task.externalUrl}\n\n`;
      }
    }

    return message;
  }
}
```

---

## Quy Chuẩn Testing

### Unit Testing
```typescript
// ✅ Tốt: Test coverage đầy đủ
describe('GitHubClient', () => {
  let client: GitHubClient;
  let mockOctokit: jest.Mocked<Octokit>;

  beforeEach(() => {
    mockOctokit = createMockOctokit();
    client = new GitHubClient('fake-token', mockOctokit);
  });

  describe('fetchIssues', () => {
    it('nên fetch tất cả issues từ repository', async () => {
      const mockIssues = createMockIssues(5);
      mockOctokit.issues.listForRepo.mockResolvedValue({
        data: mockIssues,
        status: 200
      } as any);

      const result = await client.fetchIssues({ owner: 'test', repo: 'repo' });

      expect(result).toHaveLength(5);
      expect(mockOctokit.issues.listForRepo).toHaveBeenCalledWith({
        owner: 'test',
        repo: 'repo',
        state: 'all',
        per_page: 100
      });
    });

    it('nên xử lý API errors với retry', async () => {
      mockOctokit.issues.listForRepo
        .mockRejectedValueOnce(new Error('Rate limit'))
        .mockRejectedValueOnce(new Error('Rate limit'))
        .mockResolvedValueOnce({ data: [], status: 200 } as any);

      await expect(client.fetchIssues({ owner: 'test', repo: 'repo' }))
        .resolves.toBeDefined();

      expect(mockOctokit.issues.listForRepo).toHaveBeenCalledTimes(3);
    });

    it('nên throw sau max retries', async () => {
      mockOctokit.issues.listForRepo.mockRejectedValue(new Error('Network error'));

      await expect(client.fetchIssues({ owner: 'test', repo: 'repo' }))
        .rejects.toThrow('Network error');
    });
  });
});
```

### Yêu Cầu Test Coverage
- **Tối thiểu 70% overall coverage**
- **100% coverage** cho critical paths (sync, upsert, notification)
- **Test edge cases**: Empty results, API errors, rate limits
- **Test error handling**: Retries, timeouts, invalid data

---

## Yêu Cầu Documentation

### Function Documentation
```typescript
/**
 * Sync GitHub issues cho một account về Notion
 *
 * Fetch tất cả issues từ các projects đã enable của account
 * và upsert chúng vào Notion database. Dùng external_id để deduplication.
 *
 * @param account - Account configuration (id, username, projects)
 * @returns Sync result bao gồm counts và errors
 * @throws {GitHubApiError} Khi GitHub API request fail sau retries
 * @throws {NotionSyncError} Khi Notion upsert fail
 *
 * @example
 * ```typescript
 * const result = await syncAccountIssues(workAccount);
 * console.log(`Tạo mới: ${result.tasksCreated}, Cập nhật: ${result.tasksUpdated}`);
 * ```
 */
async function syncAccountIssues(account: AccountConfig): Promise<SyncResult> {
  // Implementation
}
```

### File Headers
```typescript
/**
 * @file github.ts
 * @description GitHub API client để fetch issues và pull requests
 *
 * Cung cấp methods cho:
 * - Fetch repository issues với pagination
 * - Search issues được assign across repositories
 * - Rate limit handling và automatic retries
 *
 * @see https://docs.github.com/en/rest/issues
 */

import { Octokit } from '@octokit/rest';
// ...
```

---

## Code Review Checklist

Trước khi submit code, đảm bảo:

### Type Safety
- [ ] Không có `any` types (dùng `unknown` nếu cần)
- [ ] Tất cả function parameters đều có types
- [ ] Tất cả return types đều explicit
- [ ] Dùng enums cho tập giá trị cố định

### Xử Lý Lỗi
- [ ] Validate input ở entry points
- [ ] Xử lý errors ở level phù hợp
- [ ] Custom error types cho các loại failure khác nhau
- [ ] Retry logic cho transient failures

### Code Quality
- [ ] Functions dưới 50 dòng
- [ ] Files dưới 300 dòng
- [ ] Tên variable/function mô tả rõ ràng
- [ ] Không có magic numbers hoặc strings

### Testing
- [ ] Unit tests đã viết
- [ ] Edge cases được cover
- [ ] Error cases được test
- [ ] Mocks được dùng đúng cách

### Documentation
- [ ] Public functions được document
- [ ] Logic phức tạp có comments giải thích
- [ ] Examples được cung cấp khi cần
- [ ] README được update nếu cần

---

**Cập nhật lần cuối:** 2025-11-29
**Phiên bản:** 1.0.0
