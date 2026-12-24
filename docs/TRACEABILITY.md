# Traceability Matrix — TMS (Hệ thống Quản lý Đào tạo — ICTU)

Ma trận truy vết hai chiều giữa **NEED → FEAT → UC → SUPL** cho dự án TMS.

| REQ ID | NEED | FEAT | UC | SUPL | Priority | Status | Milestone |
| :---: | :--- | :--- | :--- | :--- | :---: | :---: | :--- |
| [#4](https://github.com/quockhoa26/tms-requirements/issues/4) | NEED-01: Tự động hóa đăng ký môn học | — | — | — | P0-Critical | In Development | v1.0 - MVP (Đăng ký môn) |
| [#1](https://github.com/quockhoa26/tms-requirements/issues/1) | NEED-01 (#4) | FEAT-01: Đăng ký môn học trực tuyến | #2, #8 | #3 | P1-High | In Analysis | v1.0 - MVP (Đăng ký môn) |
| [#2](https://github.com/quockhoa26/tms-requirements/issues/2) | NEED-01 (#4) | FEAT-01 (#1) | UC-DK-01: Sinh viên đăng ký môn học | #3 | P1-High | Specified | v1.0 - MVP (Đăng ký môn) |
| [#8](https://github.com/quockhoa26/tms-requirements/issues/8) | NEED-01 (#4) | FEAT-01 (#1) | UC-DK-02: Hủy đăng ký môn học | — | P1-High | Specified | v1.0 - MVP (Đăng ký môn) |
| [#3](https://github.com/quockhoa26/tms-requirements/issues/3) | NEED-01 (#4) | FEAT-01 (#1), FEAT-02 (#6) | — | SUPL-P-01: Hiệu năng đăng ký môn học | P1-High | Specified | v1.0 - MVP (Đăng ký môn) |
| [#6](https://github.com/quockhoa26/tms-requirements/issues/6) | NEED-01 (#4) | FEAT-02: Xếp thời khóa biểu tự động | #10 | #3 | P1-High | In Analysis | v1.1 - Thời khóa biểu & Cảnh báo |
| [#10](https://github.com/quockhoa26/tms-requirements/issues/10) | NEED-01 (#4) | FEAT-02 (#6) | UC-TKB-01: Xếp thời khóa biểu tự động | #3 | P1-High | In Development | v1.1 - Thời khóa biểu & Cảnh báo |
| [#5](https://github.com/quockhoa26/tms-requirements/issues/5) | NEED-02: Minh bạch thông tin đào tạo | — | — | — | P1-High | Backlog | v2.0 - Tối ưu & Mở rộng |
| [#7](https://github.com/quockhoa26/tms-requirements/issues/7) | NEED-02 (#5) | FEAT-03: Tra cứu CTĐT & lịch sử học tập | #9 | — | P2-Medium | Backlog | v2.0 - Tối ưu & Mở rộng |
| [#9](https://github.com/quockhoa26/tms-requirements/issues/9) | NEED-02 (#5) | FEAT-03 (#7) | UC-DK-03: Xem lịch sử đăng ký & CTĐT | — | P2-Medium | Backlog | v2.0 - Tối ưu & Mở rộng |

## Kiểm tra độ phủ Traceability
- **Tổng số NEED:** 2 (`#4`, `#5`) — 100% đã phân rã xuống FEAT.
- **Tổng số FEAT:** 3 (`#1`, `#6`, `#7`) — 100% liên kết ngược về NEED và có Task List tới UC con.
- **Tổng số UC:** 4 (`#2`, `#8`, `#9`, `#10`) — 100% mention `FEAT ID` của FEAT cha.
- **Tổng số SUPL:** 1 (`#3`) — liên kết tới FEAT-01 (`#1`) và FEAT-02 (`#6`).
- **Tự động kiểm tra GAP:** Workflow [Check Traceability](../.github/workflows/check-traceability.yml) chạy định kỳ mỗi 9h sáng thứ Hai hoặc chạy thủ công qua tab **Actions**.
