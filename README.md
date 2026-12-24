# TMS - Hệ thống Quản lý Đào tạo (ICTU)

## Thông tin dự án
- **Môn học:** Phân tích và Quản lý Yêu cầu (AMS331)
- **Thời gian:** 12 tháng
- **Team:** 12 người (3 BA, 5 Dev, 2 QA, 1 PO, 1 RE Lead)
- **Mô hình:** Hybrid (upfront planning + Agile/Scrum)

## Cấu trúc quản lý yêu cầu

### Phân cấp yêu cầu
- **NEED** → Epic issue với label `NEED-01` / `NEED-02` / `NEED-03` & Milestone theo phase
- **FEAT** → Label `feature` + Epic issue (chứa Task List liên kết các UC con)
- **UC** → Issue với label `use-case` (mention FEAT cha)
- **SUPL** → Issue với label `non-functional` + label nhóm `FURPS+`

### Trạng thái yêu cầu
| Cột Projects | Ý nghĩa |
|---|---|
| Backlog | Chưa được ưu tiên cho sprint hiện tại |
| In Analysis | BA đang phân tích, làm rõ, viết acceptance criteria |
| Specified | Đã đặc tả đầy đủ, sẵn sàng cho developer (Ready for Dev) |
| In Development | Developer đang code (có branch/PR liên kết) |
| In Review | QA đang test; PR đang được review |
| Done | Đã hoàn thành, đã merge và verify |

### Traceability
- Mỗi Epic FEAT issue chứa task list liên kết đến các UC và SUPL liên quan.
- Mỗi UC issue mention rõ `FEAT ID` và số issue của FEAT cha.
- Mỗi PR (Pull Request) phải mention ít nhất 1 issue (vd: `Closes #2`).
- GitHub Actions (`check-traceability.yml`) tự động kiểm tra các UC chưa liên kết FEAT định kỳ vào 9h sáng thứ Hai hằng tuần.

### Liên kết nhanh
- [Kanban Board (GitHub Projects)](https://github.com/users/quockhoa26/projects/1)
- [Issue Templates](https://github.com/quockhoa26/tms-requirements/issues/new/choose)
- [Traceability Matrix (Wiki)](https://github.com/quockhoa26/tms-requirements/wiki/Traceability)
- [Traceability Matrix (Markdown)](docs/TRACEABILITY.md)
- [GitHub Actions Workflows](https://github.com/quockhoa26/tms-requirements/actions)
