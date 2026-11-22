# Quản lý Dự án: Website đặt bàn & đặt món trước cho nhà hàng tích hợp Chatbot AI (`QL09-W`)

Tài liệu quản lý, đặc tả và phân công công việc theo mô hình **Scrum (8 tuần: Sprint 0 → Sprint 7)** trên **Jira (Project Key: `SCRUM`)**.

## Cơ cấu nhóm & Tech Stack
- **Nhóm 4 thành viên (`SRS v1.1`):** **PM/SM:** Trần Hoàng Phúc · **PO/BA:** Võ Đăng Khoa · **Dev Fullstack:** Nguyễn Văn Tiến · **Dev AI:** Nguyễn Đoàn Trường Vũ *(GVHD/Sponsor: Nguyễn Hữu Trung)*
- **Frontend:** ReactJS (Responsive SPA + Chat Widget)
- **Backend:** Python FastAPI (Core REST API + AI Router `/api/v1/chat/*`)
- **Database:** PostgreSQL
- **Chatbot AI:** Mô hình **Ollama có sẵn** (không fine-tune/train; dùng RAG thời gian thực từ PostgreSQL + Guardrails + PII Redaction)

## Cấu trúc tài liệu

| Tài liệu | Đường dẫn | Mục đích |
| :--- | :--- | :--- |
| **Hướng dẫn AI Agent** | [`AGENTS.md`](./AGENTS.md) | Quy tắc ngắn gọn cho agent/dev: vùng file sở hữu, hard rules, chuẩn Git/Jira `SCRUM` |
| **Đặc tả yêu cầu (SRS)** | [`docs/Software Requirements Specification (SRS).md`](./docs/Software%20Requirements%20Specification%20(SRS).md) | `SRS v1.1 (21/11/2026)`: KPI, kiến trúc 5 lớp AI, `NFR-01`→`NFR-06`, `FR-01`→`FR-18`, DoD *(nguồn: [`Software_Requirements_Specification_SRS_QL09-W_v1.1.docx`](./docs/Software_Requirements_Specification_SRS_QL09-W_v1.1.docx))* |
| **Product Backlog** | [`docs/Product Backlog.md`](./docs/Product%20Backlog.md) | 10 Epic, 54 User Story (`202 SP` MVP + `50 SP` Dự phòng), mốc M1–M6 |
| **Project Roadmap** | [`docs/roadmap.md`](./docs/roadmap.md) | Lộ trình 8 tuần, biểu đồ Gantt, phân chia task 4 vai trò & hợp đồng kỹ thuật |
| **Jira Taskboard (`SCRUM`)** | [`docs/taskboard.md`](./docs/taskboard.md) | Bảng 90 issue sẵn sàng đẩy lên Jira (`SCRUM-1`→`SCRUM-90`) & quy tắc chạy song song không conflict |
| **Thiết kế CSDL (ERD & Schema)** | [`docs/database_schema.md`](./docs/database_schema.md) | Schema PostgreSQL 14 bảng (đáp ứng ERD `≥ 8` bảng `NFR-04`, tách Core vs AI), `btree_gist` chống trùng bàn & backup hằng ngày |
| **Hợp đồng REST API & Bridge** | [`docs/api_contract.md`](./docs/api_contract.md) | Đặc tả `/api/v1/*`, JSON contract cho `ChatWidget`, SLA `NFR-01` (trang `≤ 3s`, API `≤ 2s`, AI `≤ 5s` p95), hàm `check_table_availability()` |
| **Đặc tả AI Ollama & Bộ Eval** | [`docs/ai_ollama_spec.md`](./docs/ai_ollama_spec.md) | Model Ollama self-host (`0 VNĐ`), 5 lớp quyết định (`SRS §1.6.4`), `≤ 5s` p95 & bộ 35 câu test (`≥ 80%` pass bắt buộc, `≥ 90%` mục tiêu nội bộ) |
| **Nhật ký phiên làm việc** | [`docs/session_log.md`](./docs/session_log.md) | Ghi nhận tiến độ, quyết định đã chốt và bước tiếp theo giữa các phiên |
