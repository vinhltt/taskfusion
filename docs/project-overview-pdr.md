# Tổng Quan Dự Án & Yêu Cầu Phát Triển Sản Phẩm (PDR)

**Tên Dự Án:** Personal Task Manager Bot
**Phiên bản:** 1.0.0 (MVP)
**Cập nhật lần cuối:** 2025-11-29
**Trạng thái:** Planning

---

## Mục Lục
- [Tầm Nhìn Dự Án](#tầm-nhìn-dự-án)
- [Mục Tiêu](#mục-tiêu)
- [Phạm Vi MVP](#phạm-vi-mvp)
- [Chỉ Số Thành Công](#chỉ-số-thành-công)
- [Yêu Cầu Chức Năng](#yêu-cầu-chức-năng)
- [Yêu Cầu Phi Chức Năng](#yêu-cầu-phi-chức-năng)
- [Ràng Buộc Kỹ Thuật](#ràng-buộc-kỹ-thuật)
- [Giả Định & Phụ Thuộc](#giả-định--phụ-thuộc)
- [Lộ Trình Sản Phẩm](#lộ-trình-sản-phẩm)

---

## Tầm Nhìn Dự Án

Tạo một hệ thống quản lý task thống nhất, tự động tổng hợp tasks từ nhiều nguồn bên ngoài (GitHub Issues, Jira, Backlog) vào một Notion database tập trung và cung cấp thông báo tổng hợp hàng ngày qua Telegram.

### Vấn Đề Cần Giải Quyết
Developers và project managers thường làm việc trên nhiều nền tảng khác nhau (GitHub, Jira, Backlog), gây khó khăn trong việc:
- Có được cái nhìn tổng quan về tất cả tasks được giao
- Nhớ kiểm tra nhiều nền tảng hàng ngày
- Ưu tiên công việc giữa các dự án khác nhau
- Theo dõi thay đổi trạng thái task theo thời gian thực

### Giải Pháp
Một serverless bot có khả năng:
1. Tự động đồng bộ tasks từ các nguồn bên ngoài về Notion
2. Duy trì một nguồn dữ liệu duy nhất trong Notion
3. Gửi thông báo tổng hợp hàng ngày qua Telegram
4. Chạy hoàn toàn trên hạ tầng miễn phí (GitHub Actions)

---

## Mục Tiêu

### Mục Tiêu Chính
1. **Tập trung hóa**: Tổng hợp tất cả tasks vào một Notion database duy nhất
2. **Tự động hóa**: Loại bỏ việc theo dõi task thủ công qua nhiều nền tảng
3. **Tăng khả năng nhìn thấy**: Cung cấp tổng hợp task hàng ngày mà không cần query thủ công
4. **Tiết kiệm chi phí**: Chạy hoàn toàn trên các dịch vụ miễn phí (GitHub Actions, Notion, Telegram)

### Mục Tiêu Phụ
1. Cho phép lọc và ưu tiên task trong Notion
2. Theo dõi thay đổi trạng thái task theo thời gian
3. Cung cấp khả năng mở rộng cho các tích hợp tương lai (Jira, Backlog)
4. Duy trì độ mới của dữ liệu (đồng bộ mỗi 15 phút)

### Ngoài Phạm Vi MVP
- Two-way sync (Notion → Nguồn bên ngoài)
- Tạo/chỉnh sửa task từ bot
- Real-time webhooks (sử dụng scheduled sync thay thế)
- User authentication/hỗ trợ multi-user
- Mobile app hoặc web interface
- Phân tích hoặc báo cáo task

---

## Phạm Vi MVP

### Trong Phạm Vi
- **Nguồn duy nhất**: Chỉ GitHub Issues
- **Multi-Account**: Hỗ trợ nhiều GitHub accounts (work, personal, freelance)
- **Multi-Project**: Nhiều repos trong mỗi account
- **Lọc Task**: Issues được gán cho user HOẶC issues chưa được gán
- **Tần suất Sync**: Mỗi 15 phút
- **Thông báo hàng ngày**: Tổng hợp qua Telegram lúc 7:30 AM
- **Thuộc tính Task**: Title, status, labels, assignee, due date, URL, account, project
- **Chống trùng lặp**: Ngăn task bị duplicate bằng external ID

### Ngoài Phạm Vi (Các Giai Đoạn Tương Lai)
- Tích hợp Jira (Phase 2)
- Tích hợp Backlog (Phase 3)
- Two-way sync (Phase 4)
- Lịch thông báo tùy chỉnh
- Đồng bộ comments/lịch sử task
- Xử lý attachments

---

## Chỉ Số Thành Công

### Chỉ Số Kỹ Thuật
- **Độ tin cậy Sync**: 99%+ số lần sync thành công
- **Độ trễ Sync**: < 2 phút mỗi lần thực thi sync
- **Độ chính xác dữ liệu**: 100% khớp giữa GitHub và Notion
- **Gửi thông báo**: 99%+ gửi đúng giờ (7:30 AM ±5 phút)

### Chỉ Số Người Dùng
- **Thời gian tiết kiệm**: Giảm 70% thời gian kiểm tra task hàng ngày
- **Khả năng nhìn thấy Task**: 100% tasks được gán có thể xem trong Notion
- **Độ mới dữ liệu**: Tasks được cập nhật trong vòng 15 phút sau khi thay đổi

### Chỉ Số Vận Hành
- **Chi phí**: $0/tháng (sử dụng free tier)
- **Uptime**: 99%+ (độ tin cậy của GitHub Actions)
- **Bảo trì**: < 2 giờ/tháng

---

## Yêu Cầu Chức Năng

### FR-1: Đồng Bộ GitHub Issues (Multi-Account)
**Độ ưu tiên:** P0 (Critical)
**Mô tả:** Fetch và sync GitHub Issues từ nhiều accounts và repositories đã cấu hình

**Tiêu Chí Chấp Nhận:**
- FR-1.1: Sync issues từ tất cả accounts và repositories đã cấu hình
- FR-1.2: Sử dụng token riêng cho mỗi account (từ `tokenEnvVar`)
- FR-1.3: Lọc issues được gán cho authenticated user
- FR-1.4: Bao gồm cả issues chưa được gán
- FR-1.5: Trích xuất tất cả thuộc tính cần thiết (title, status, labels, assignee, account, project, etc.)
- FR-1.6: Chạy tự động mỗi 15 phút qua GitHub Actions
- FR-1.7: Xử lý API rate limits một cách graceful (5000 requests/hour)

**Edge Cases:**
- Repository chuyển thành private → Log error, skip repo
- Issue bị xóa → Xóa khỏi Notion hoặc đánh dấu closed
- API rate limit exceeded → Retry với exponential backoff
- Token hết hạn → Log error, skip account, tiếp tục với accounts khác

---

### FR-2: Quản Lý Notion Database
**Độ ưu tiên:** P0 (Critical)
**Mô tả:** Tạo, cập nhật và quản lý tasks trong Notion database

**Tiêu Chí Chấp Nhận:**
- FR-2.1: Upsert tasks (tạo nếu mới, cập nhật nếu đã tồn tại)
- FR-2.2: Sử dụng external_id để chống trùng lặp (format: `{source}_{accountId}_{projectId}_{issue_number}`)
- FR-2.3: Cập nhật tất cả thuộc tính task mỗi lần sync
- FR-2.4: Ghi lại timestamp sync gần nhất
- FR-2.5: Giữ nguyên các chỉnh sửa thủ công trong Notion không xung đột với sync

**Thuộc Tính Task (Notion Schema):**
| Property | Type | Bắt buộc | Nguồn |
|----------|------|----------|-------|
| Title | Title | Có | Issue title |
| Account | Select | Có | Account ID (work/personal/freelance) |
| Account Name | Text | Có | Tên account (Company A, Personal) |
| Project | Select | Có | Project ID |
| Project Name | Text | Có | Tên project |
| Source | Select | Có | Cố định: "GitHub" |
| Status | Select | Có | Issue state (open/closed) |
| Priority | Select | Không | Phân tích từ labels |
| Assignee | Text | Không | GitHub username hoặc "Unassigned" |
| Labels | Multi-select | Không | Tất cả issue labels |
| Due Date | Date | Không | Milestone due date |
| External URL | URL | Có | GitHub issue URL |
| External ID | Text | Có | Unique identifier |
| Last Synced | Date | Có | Timestamp hiện tại |
| Created At | Date | Có | Issue created_at |

---

### FR-3: Thông Báo Telegram Hàng Ngày
**Độ ưu tiên:** P0 (Critical)
**Mô tả:** Gửi tổng hợp task hàng ngày lúc 7:30 AM qua Telegram

**Tiêu Chí Chấp Nhận:**
- FR-3.1: Chạy hàng ngày lúc 7:30 AM (timezone có thể cấu hình)
- FR-3.2: Query Notion lấy tasks due today hoặc overdue
- FR-3.3: Nhóm tasks theo account và project
- FR-3.4: Format thành message dễ đọc với markdown
- FR-3.5: Bao gồm tổng số task và phân loại theo priority
- FR-3.6: Gửi qua Telegram Bot API

**Định Dạng Message:**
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

📊 Total: 4 tasks | 1 high priority

🔗 View all in Notion
```

---

### FR-4: Quản Lý Cấu Hình (Multi-Account)
**Độ ưu tiên:** P0 (Critical)
**Mô tả:** Quản lý danh sách accounts, projects và cấu hình sync

**Tiêu Chí Chấp Nhận:**
- FR-4.1: Lưu cấu hình accounts trong `src/config/accounts.ts`
- FR-4.2: Hỗ trợ cấu trúc nested: Account → Projects
- FR-4.3: Cho phép thêm/xóa accounts và projects dễ dàng
- FR-4.4: Validate format cấu hình khi khởi động
- FR-4.5: Load secrets từ environment variables

**Configuration Schema:**
```typescript
interface AccountConfig {
  id: string;              // "work", "personal", "freelance"
  name: string;            // "Company A", "Personal"
  username: string;        // GitHub username cho account này
  tokenEnvVar: string;     // "GITHUB_TOKEN_WORK"
  projects: ProjectConfig[];
}

interface ProjectConfig {
  id: string;              // "frontend", "backend"
  name: string;            // "Frontend App"
  owner: string;           // GitHub org/user
  repo: string;            // Tên repository
  enabled: boolean;        // Bật/tắt sync
  labels?: string[];       // Tùy chọn: chỉ sync các labels cụ thể
}
```

---

## Yêu Cầu Phi Chức Năng

### NFR-1: Hiệu Năng
- Thời gian thực thi sync: < 2 phút cho 3 accounts với 10 repos mỗi account
- Notion API calls: Batch updates khi có thể
- Sử dụng bộ nhớ: < 512 MB mỗi lần thực thi
- GitHub API rate limit: Giữ dưới 4000 requests/hour/token

### NFR-2: Độ Tin Cậy
- Retry các API calls thất bại 3 lần với exponential backoff
- Log tất cả errors vào GitHub Actions logs
- Tiếp tục sync các accounts/repos khác nếu một cái fail
- Validate dữ liệu trước khi ghi vào Notion

### NFR-3: Bảo Mật
- Lưu tất cả secrets trong GitHub Secrets
- Không bao giờ log credentials nhạy cảm
- Sử dụng fine-grained GitHub tokens với permissions tối thiểu
- Validate webhook signatures (nếu thêm trong tương lai)

### NFR-4: Khả Năng Bảo Trì
- TypeScript strict mode được bật
- Documentation inline đầy đủ
- Kiến trúc modular (dễ thêm nguồn mới)
- Patterns xử lý lỗi nhất quán
- Unit tests cho core logic (>70% coverage)

### NFR-5: Khả Năng Mở Rộng
- Hỗ trợ tối đa 10 accounts
- Hỗ trợ tối đa 20 repositories mỗi account
- Xử lý tối đa 2000 issues tổng cộng
- Pagination cho result sets lớn
- Thuật toán chống trùng lặp hiệu quả

---

## Ràng Buộc Kỹ Thuật

### Ràng Buộc Nền Tảng
- **GitHub Actions**: 2000 phút/tháng free tier (đủ cho cron 15 phút)
- **Notion API**: Rate limit 3 requests/giây
- **Telegram Bot API**: Rate limit 30 messages/giây (không vấn đề cho single user)
- **GitHub API**: 5000 requests/giờ cho authenticated users (mỗi token)

### Ràng Buộc Công Nghệ
- Node.js 20+ (GitHub Actions runner)
- TypeScript 5+
- Không có external databases (stateless, Notion là DB)
- Không có persistent storage (môi trường GitHub Actions ephemeral)

### Ràng Buộc Vận Hành
- Phải chạy hoàn toàn trên các dịch vụ miễn phí
- Không cần bảo trì server
- Thay đổi cấu hình chỉ qua code commits
- Secrets được quản lý trong GitHub repository settings

---

## Giả Định & Phụ Thuộc

### Giả Định
1. User có quyền truy cập đến các GitHub repositories được theo dõi
2. User có Notion workspace với API integration được bật
3. User có tài khoản Telegram và có thể tạo bot qua BotFather
4. GitHub Actions được bật cho repository
5. Kết nối internet ổn định trong các khung thời gian sync

### Phụ Thuộc Bên Ngoài
| Dịch vụ | Mục đích | Giới hạn Free Tier | Phương án dự phòng |
|---------|----------|--------------------|--------------------|
| GitHub Actions | Scheduler | 2000 phút/tháng | Giảm tần suất sync |
| Notion API | Database | 1000 blocks/tháng | Archive tasks cũ |
| Telegram Bot API | Notifications | Không giới hạn | Email notifications |
| GitHub REST API | Fetch issues | 5000 req/giờ/token | Giảm tần suất sync |

### Phụ Thuộc Nội Bộ
- `@notionhq/client` - Notion SDK
- `@octokit/rest` - GitHub SDK
- `node-telegram-bot-api` - Telegram SDK
- TypeScript toolchain
- `date-fns` / `date-fns-tz` - Xử lý date và timezone

---

## Lộ Trình Sản Phẩm

### Phase 1: MVP (Hiện tại)
**Mục tiêu:** GitHub Issues → Notion → Telegram (Multi-Account)

- ✅ GitHub Issues sync (multi-account, multi-project)
- ✅ Notion database CRUD
- ✅ Telegram notifications (nhóm theo account)
- ✅ GitHub Actions cron jobs
- ✅ Basic error handling

### Phase 2: Tích Hợp Jira
**Mục tiêu:** Thêm Jira như nguồn thứ hai

- Thêm Jira API client
- Map Jira issues sang Task schema chung
- Xử lý các trường đặc thù của Jira (story points, sprints)
- Cập nhật định dạng notification cho multi-source tasks

### Phase 3: Tích Hợp Backlog
**Mục tiêu:** Thêm Backlog như nguồn thứ ba

- Thêm Backlog API client
- Hỗ trợ ký tự tiếng Nhật trong task titles
- Xử lý workflow states đặc thù của Backlog

### Phase 4: Tính Năng Nâng Cao
**Mục tiêu:** Two-way sync và các tính năng nâng cao

- Notion → External sync (cập nhật status, assignee)
- Lịch notification tùy chỉnh
- Sync comments task
- Xử lý attachments
- Báo cáo tổng hợp hàng tuần/tháng

---

## Đánh Giá Rủi Ro

### Rủi Ro Kỹ Thuật
| Rủi ro | Khả năng | Tác động | Giảm thiểu |
|--------|----------|----------|------------|
| GitHub Actions quota exceeded | Thấp | Cao | Theo dõi usage, giảm tần suất nếu cần |
| Notion API rate limit | Trung bình | Trung bình | Implement request batching |
| API breaking changes | Thấp | Cao | Pin SDK versions, theo dõi changelogs |
| Data sync conflicts | Trung bình | Trung bình | Sử dụng last-write-wins strategy |
| Token hết hạn không phát hiện | Trung bình | Cao | Log chi tiết, kiểm tra token validity |

### Rủi Ro Vận Hành
| Rủi ro | Khả năng | Tác động | Giảm thiểu |
|--------|----------|----------|------------|
| Quên rotate secrets | Cao | Cao | Document lịch rotation |
| Cấu hình repos sai | Trung bình | Thấp | Validate config khi khởi động |
| Nhầm lẫn timezone | Trung bình | Thấp | Sử dụng UTC, document rõ ràng |
| Nhầm lẫn giữa các accounts | Trung bình | Trung bình | Log chi tiết account/project |

---

## Tuân Thủ & Bảo Mật

### Xử Lý Dữ Liệu
- **Dữ liệu cá nhân**: GitHub usernames, task titles (có thể chứa thông tin nhạy cảm)
- **Lưu trữ**: Notion (workspace của user), không lưu trữ bên thứ ba
- **Thời gian giữ**: Vô thời hạn (user kiểm soát Notion database)
- **Truy cập**: Chỉ single user (không hỗ trợ multi-tenant)

### Biện Pháp Bảo Mật
- Secrets được lưu trong GitHub Secrets (mã hóa at rest)
- API tokens sử dụng permissions tối thiểu cần thiết
- Không log task content (chỉ metadata)
- HTTPS cho tất cả API communications
- Tokens được phân tách theo account (isolation)

---

## Phụ Lục

### Thuật Ngữ
- **External ID**: Unique identifier cho tasks từ nguồn bên ngoài (vd: `github_work_frontend_123`)
- **Sync**: Quá trình fetch tasks từ nguồn bên ngoài và upsert vào Notion
- **Upsert**: Tạo nếu chưa tồn tại, cập nhật nếu đã tồn tại
- **Deduplication**: Ngăn chặn các bản ghi task trùng lặp sử dụng external ID
- **Account**: Đại diện cho một GitHub account (work, personal, freelance)
- **Project**: Đại diện cho một repository trong một account

### Tham Khảo
- [GitHub REST API Documentation](https://docs.github.com/en/rest)
- [Notion API Documentation](https://developers.notion.com/)
- [Telegram Bot API Documentation](https://core.telegram.org/bots/api)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)

---

**Lịch Sử Phiên Bản:**
- v1.0.0 (2025-11-29): PDR ban đầu cho MVP phase (multi-account support)
