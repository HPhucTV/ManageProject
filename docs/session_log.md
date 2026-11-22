# Session Log – Dự án `QL09-W` (`SCRUM`)

Tệp ghi nhận nhật ký các phiên làm việc (quyết định đã chốt, thay đổi tài liệu/code, việc đang dở và bước tiếp theo) để **PM**, **BA**, **Dev Fullstack**, **Dev AI** và AI Agent không bị mất ngữ cảnh giữa các phiên.

---

## Quy ước ghi nhận mỗi phiên
```markdown
## [YYYY-MM-DD HH:mm] – Phiên #<n> | Người tham gia / Vai trò: <PM / BA / Dev Fullstack / Dev AI / Agent>
- **Sprint / Jira Keys:** <Sprint x | SCRUM-xx>
- **Đã hoàn thành:**
  - ...
- **Quyết định kỹ thuật / Nghiệp vụ đã chốt:**
  - ...
- **Vấn đề / Blocker (nếu có):**
  - ...
- **Bước tiếp theo (Next Actions):**
  - ...
```

---

## [2026-11-17 19:47] – Phiên #1 | Vai trò: PM + AI Assistant
- **Sprint / Jira Keys:** `Sprint 0` | Khởi tạo toàn bộ khung tài liệu `SCRUM-1` → `SCRUM-90`
- **Đã hoàn thành:**
  - Phân tích `Software Requirements Specification (SRS)` v1.0 (`FR-01`→`FR-18`) và `Product Backlog` v1.0 (`EP-00`→`EP-09`, `US-01`→`US-54`, 202 SP MVP + 50 SP Dự phòng).
  - Chuyển đổi toàn bộ tài liệu sang định dạng Markdown thuần trong thư mục `docs/` và dọn bỏ các bản `.docx`.
  - Xây dựng `docs/roadmap.md` điều chỉnh theo đội hình 4 người (**PM**, **BA**, **Dev Fullstack**, **Dev AI**) và Tech Stack chuẩn (**ReactJS**, **Python FastAPI**, **PostgreSQL**, **Ollama**).
  - Xây dựng `docs/taskboard.md` chuẩn hóa 90 issue Jira (`SCRUM-1`→`SCRUM-90`) kèm phân vùng thư mục chạy song song 0% conflict.
  - Tạo `AGENTS.md`, `docs/session_log.md` và cập nhật `README.md`.
  - Hoàn thành Brainstorming (Phương án B) và bổ sung 3 tài liệu kỹ thuật cốt lõi:
    1. `docs/database_schema.md` (11 bảng Core + 3 bảng AI, `btree_gist` exclusion constraint chống trùng bàn).
    2. `docs/api_contract.md` (Hợp đồng REST API Core & `/api/v1/chat/*`, mã lỗi HTTP/nghiệp vụ, bridge `check_table_availability()`).
    3. `docs/ai_ollama_spec.md` (Khung chọn model Ollama `qwen2.5:7b`, pipeline 5 lớp Guardrails/PII/RAG/GMT+7 và bộ 35 câu test chuẩn `TC-AI-01`→`TC-AI-35`).
- **Quyết định kỹ thuật / Nghiệp vụ đã chốt:**
  - Jira Project Key chính thức: **`SCRUM`** (giữ nguyên mã đề tài `QL09-W`).
  - Tech Stack cố định: **ReactJS** (FE) · **Python FastAPI** (BE Core & AI Router) · **PostgreSQL** (DB) · **Ollama** (mô hình có sẵn, không fine-tune).
  - Phân tách cứng vùng sở hữu code giữa **Dev Fullstack** và **Dev AI** (khóa mount router & import model từ Sprint 1; chốt API Contract `/api/v1/chat/messages` từ Sprint 0).
- **Vấn đề / Blocker (nếu có):**
  - Chưa có source code ứng dụng; đang ở giai đoạn khởi động Sprint 0 (`M1`).
- **Bước tiếp theo (Next Actions):**
  - Đẩy Epics (`SCRUM-1`→`SCRUM-10`) và Sprint 0–1 từ `docs/taskboard.md` lên Jira.
  - Khởi tạo cấu trúc monorepo (`frontend/`, `backend/`, `ollama/`) ở Sprint 0 (`SCRUM-13`, `SCRUM-14`) bám sát `docs/database_schema.md`, `docs/api_contract.md` và `docs/ai_ollama_spec.md`.

---

## [2026-11-22 18:05] – Phiên #2 | Vai trò: PM + AI Assistant
- **Sprint / Jira Keys:** `Sprint 0` | Đồng bộ toàn bộ bộ tài liệu theo `SRS v1.1 (21/11/2026)`
- **Đã hoàn thành:**
  - Chuyển thể `docs/Software_Requirements_Specification_SRS_QL09-W_v1.1.docx` (giữ nguyên file `.docx` gốc trong `docs/`), ghi đè `docs/Software Requirements Specification (SRS).md` với 33 bảng định dạng Markdown chuẩn.
  - Đối chiếu toàn bộ khác biệt `SRS v1.0` → `SRS v1.1` và đồng bộ đầy đủ sang `docs/Product Backlog.md`, `docs/roadmap.md`, `docs/taskboard.md`, `docs/ai_ollama_spec.md`, `docs/api_contract.md`, `docs/database_schema.md` và `README.md`.
- **Quyết định kỹ thuật / Nghiệp vụ đã chốt (`SRS v1.1`):**
  - **Nhân sự & GVHD chính thức:** Trần Hoàng Phúc (`PM/SM`), Võ Đăng Khoa (`PO/BA`), Nguyễn Văn Tiến (`Dev Fullstack`), Nguyễn Đoàn Trường Vũ (`AI Dev`); GVHD/Sponsor: `Nguyễn Hữu Trung`.
  - **Kiến trúc Chatbot 5 lớp (`§1.6.4`) & Make-or-Buy (`§1.7`):** Self-host Ollama trên VPS (`0 VNĐ` API cost); SMS dùng cho mốc nhắc lịch quan trọng `2h` (`FR-10`).
  - **Chỉ tiêu định lượng `NFR-01`..`NFR-06` & KPI nghiệm thu (`§1.5`, `§1.9`, `§3`):**
    - Tải trang `≤ 3s` (4G), API thường dùng `≤ 2s`, chịu tải `≥ 50 concurrent users` (`US-18`, `0%` trùng bàn), ERD `≥ 8` bảng (hệ thống hiện thiết kế 14 bảng), backup DB hằng ngày + test restore (`NFR-05`).
    - Chatbot phản hồi `≤ 5s` cho `95%` truy vấn (hard timeout fallback `12s`); độ chính xác bắt buộc `≥ 80%` trên `≥ 30` câu test (`US-40`, giữ mục tiêu nội bộ `≥ 90%`).
    - Bộ dữ liệu mẫu ẩn danh `≥ 30–50` món (`US-16`); thực đơn hiển thị trạng thái `Đang bán` và `Tạm hết` (ẩn `Ngừng bán`, khóa đặt với `Tạm hết`); `≥ 40` test case chức năng/API (`US-39`); UAT hài lòng `≥ 4/5` (`US-41`); video demo `5–7 phút` (`US-45`); `US-46` (`FR-15`) là Backlog dự phòng ưu tiên `#1`.
- **Vấn đề / Blocker (nếu có):**
  - Không có blocker kỹ thuật; cần xác nhận lại quy ước chỉ giữ hay xóa file `docs/Software_Requirements_Specification_SRS_QL09-W_v1.1.docx` khi không còn cần bản nháp `.docx`.
- **Bước tiếp theo (Next Actions):**
  - Tạo 10 Epic & Sprint 0–1 trên Jira (`SCRUM`) theo `docs/taskboard.md` v1.1.
  - Khởi tạo monorepo (`SCRUM-13`, `SCRUM-14`) và dữ liệu mẫu `≥ 30–50` món (`US-16`).
