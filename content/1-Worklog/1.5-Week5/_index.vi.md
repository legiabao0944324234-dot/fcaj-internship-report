---
title: "Tuần 5 — Xác thực người dùng với Amazon Cognito"
date: 2026-11-30
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
translationKey: "worklog-week-5"
---

**Thời gian:** 12/10/2026 – 16/10/2026 (DD/MM/YYYY).  

### Mục tiêu tuần 5:

- Hiểu luồng xác thực người dùng cho ứng dụng web.

### Các công việc trong tuần:

| Thứ | Ngày | Hoạt động học tập / dự án | Kết quả / điểm kiểm chứng |
|---|---|---|---|
| Thứ Hai | 12/10/2026 | Tìm hiểu Cognito user pool: thuộc tính người dùng, xác minh email | Mô tả được các thuộc tính của user pool và cách xác minh email của người dùng. |
| Thứ Ba | 13/10/2026 | Tìm hiểu app client và luồng đăng ký, đăng nhập | Vẽ luồng đăng ký rồi đăng nhập giữa người dùng, app client và Cognito. |
| Thứ Tư | 14/10/2026 | Tìm hiểu token ID, access và refresh (JWT) và cách kiểm tra token ở backend | Phân biệt ID token, access token và refresh token, và nêu backend cần kiểm tra những gì ở token. |
| Thứ Năm | 15/10/2026 | Tìm hiểu đăng nhập liên kết với Google (federated sign-in) | Mô tả các bước đăng nhập bằng Google và nơi Cognito nhận kết quả. |
| Thứ Sáu | 16/10/2026 | Phân biệt user pool và identity pool; tổng hợp ghi chú | Giải thích khi nào dùng user pool và khi nào dùng identity pool. |

### Kết quả đạt được tuần 5:

- Nắm luồng đăng ký và đăng nhập của Amazon Cognito qua user pool và app client, gồm cả xác minh email.
- Hiểu ba loại token (ID, access, refresh) dạng JWT và vai trò của từng loại.
- Biết backend kiểm tra token như thế nào trước khi cho phép gọi API.
- Hiểu đăng nhập liên kết với Google (federated sign-in) và nơi nó nằm trong luồng xác thực.
- Phân biệt user pool (xác thực người dùng) với identity pool (cấp quyền truy cập dịch vụ AWS).
