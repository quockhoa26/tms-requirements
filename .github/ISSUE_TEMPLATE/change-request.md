---
name: Change Request
about: Đề xuất thay đổi một yêu cầu đã được phê duyệt
title: '[CR] '
labels: ['change-request']
assignees: ''
---

## Yêu cầu bị ảnh hưởng
UC/FEAT ID: 

## Mô tả thay đổi
<!-- Thay đổi từ A -> B -->

## Lý do thay đổi
<!-- Tại sao cần thay đổi? -->

## Phân tích tác động (Impact Analysis)
- [ ] Ảnh hưởng đến yêu cầu khác: <!-- liệt kê -->
- [ ] Ảnh hưởng đến thiết kế: <!-- có/không -->
- [ ] Ảnh hưởng đến test case: <!-- có/không -->
- [ ] Tác động đến lịch trình: <!-- ước tính -->

## Đề xuất
- [ ] Chấp nhận
- [ ] Từ chối
- [ ] Hoãn đến phiên bản sau

## Quyết định của CCB
<!-- Điền sau khi CCB họp -->
Người phê duyệt: 
Ngày: 
Quyết định: 
```[cite: 17, 18]

*Kiểm tra:* File `change-request.md` xuất hiện cùng cấp với `feature-request.md`, `user-story.md`, `bug-report.md`.

---

### 2. Tạo file `config.yml`
1. Vẫn trong `.github/ISSUE_TEMPLATE/`, nhấn **Add file → Create new file**.
2. Gõ tên file: `config.yml`.
3. Dán nội dung sau (đã gắn sẵn tài khoản `quockhoa26` của bạn) rồi nhấn **Commit changes... → Commit changes**:

```yaml
blank_issues_enabled: false
contact_links:
  - name: Xem Kanban Board
    url: https://github.com/quockhoa26/tms-requirements/projects/1
    about: Xem trạng thái các yêu cầu trên Kanban board
  - name: Xem Traceability Matrix
    url: https://github.com/quockhoa26/tms-requirements/wiki/Traceability
    about: Xem ma trận traceability NEED-FEAT-UC-SUPL
  - name: Câu hỏi về quy trình RE
    url: https://github.com/quockhoa26/tms-requirements/discussions
    about: Đặt câu hỏi về quy trình RE trong GitHub Discussions
```[cite: 18, 19, 46]

*Kiểm tra:* Vào tab **Issues → New issue**. Bạn sẽ thấy 4 mẫu yêu cầu (Feature Request, User Story, Bug Report, Change Request) và 3 liên kết nhanh ở bên dưới[cite: 18, 19].

---

Xong 2 file này là hoàn tất Bước 2, bạn nhắn **"tiếp"** để chuyển sang **Bước 3: Thiết lập bộ Labels** nhé!
