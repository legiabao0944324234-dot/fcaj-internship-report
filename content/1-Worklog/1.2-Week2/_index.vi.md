---
title: "Tuần 2 — Quản lý truy cập với AWS IAM"
date: 2026-11-30
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
translationKey: "worklog-week-2"
---

**Thời gian:** 21/09/2026 – 25/09/2026 (DD/MM/YYYY).  

### Mục tiêu tuần 2:

- Hiểu mô hình phân quyền của AWS và áp dụng nguyên tắc quyền tối thiểu.

### Các công việc trong tuần:

| Thứ | Ngày | Hoạt động học tập / dự án | Kết quả / điểm kiểm chứng |
|---|---|---|---|
| Thứ Hai | 21/09/2026 | Tìm hiểu IAM user, group và tài khoản gốc (root); vì sao không dùng root hằng ngày | Giải thích được vì sao tài khoản gốc chỉ dùng cho việc thiết lập ban đầu và nên tạo user riêng. |
| Thứ Ba | 22/09/2026 | Tìm hiểu IAM policy (JSON): Effect, Action, Resource, Condition | Đọc một policy JSON và chỉ ra ai được làm gì trên tài nguyên nào, trong điều kiện nào. |
| Thứ Tư | 23/09/2026 | Tìm hiểu IAM role và AWS STS: cấp quyền tạm thời, role cho dịch vụ (ví dụ role cho EC2) | Giải thích vì sao máy chủ EC2 nên dùng role thay vì lưu khóa truy cập trong mã. |
| Thứ Năm | 24/09/2026 | Tìm hiểu MFA, chính sách mật khẩu và nguyên tắc quyền tối thiểu | Liệt kê được các lớp bảo vệ tài khoản (MFA, mật khẩu) và áp dụng quyền tối thiểu cho một ví dụ cụ thể. |
| Thứ Sáu | 25/09/2026 | Tổng hợp ghi chú về IAM và đối chiếu với tài liệu chính thức | Đối chiếu từng ghi chú với tài liệu chính thức và sửa chỗ chưa chính xác. |

### Kết quả đạt được tuần 2:

- Nắm cách tổ chức quyền truy cập bằng user, group, role và policy, và vì sao không dùng tài khoản gốc (root) cho công việc hằng ngày.
- Đọc và hiểu được một IAM policy dạng JSON qua các thành phần Effect, Action, Resource và Condition.
- Hiểu role và AWS STS cấp quyền tạm thời như thế nào, và vì sao dịch vụ (ví dụ máy chủ EC2) nên dùng role thay vì khóa truy cập cố định.
- Biết bảo vệ tài khoản bằng MFA và chính sách mật khẩu.
- Hiểu nguyên tắc quyền tối thiểu: chỉ cấp đúng hành động trên đúng tài nguyên cần thiết; đã đối chiếu ghi chú với tài liệu AWS chính thức.
