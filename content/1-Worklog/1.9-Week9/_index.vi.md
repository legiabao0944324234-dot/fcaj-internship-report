---
title: "Tuần 9 — Xác định dịch vụ AWS và ngân sách cho dự án"
date: 2026-11-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
translationKey: "worklog-week-9"
---

**Thời gian:** 09/11/2026 – 13/11/2026 (DD/MM/YYYY).  

### Mục tiêu tuần 9:

- Xác định các dịch vụ AWS cần dùng cho Alphabet Universe và lập kế hoạch triển khai trong ngân sách credit 200 USD.

### Các công việc trong tuần:

| Thứ | Ngày | Hoạt động học tập / dự án | Kết quả / điểm kiểm chứng |
|---|---|---|---|
| Thứ Hai | 09/11/2026 | Rà lại kiến trúc và các tính năng của Alphabet Universe để xác định chức năng nào cần dịch vụ AWS nào | Mỗi tính năng của ứng dụng gắn được với một dịch vụ AWS cụ thể. |
| Thứ Ba | 10/11/2026 | Lập danh sách dịch vụ AWS cho dự án, chia thành bắt buộc, nên có và không dùng | Mỗi dịch vụ trong danh sách có lý do được xếp vào nhóm của nó. |
| Thứ Tư | 11/11/2026 | Ước tính chi phí từng dịch vụ (Free Tier, Billing, CloudFront, RDS, Cognito) và đối chiếu với ngân sách credit 200 USD | Tổng chi phí ước tính nằm trong ngân sách credit 200 USD. |
| Thứ Năm | 12/11/2026 | Lên các bước triển khai theo thứ tự (mạng, máy chủ, xác thực, lưu trữ, giám sát) và soạn báo cáo tiến độ cho mentor | Kế hoạch có thứ tự rõ ràng; báo cáo nêu việc đã xong và việc còn lại. |
| Thứ Sáu | 13/11/2026 | Bật CloudTrail để ghi lại thao tác trên tài khoản, lưu nhật ký vào một bộ chứa S3 riêng; tìm hiểu vị trí của phần nhận diện cử chỉ tay (chạy trong trình duyệt) trong kiến trúc | CloudTrail ghi được thao tác mới và nhật ký vào đúng bộ chứa; chỉ ra phần cử chỉ tay chạy ở trình duyệt. |

### Kết quả đạt được tuần 9:

- Có danh sách dịch vụ AWS cho dự án, chia thành bắt buộc, nên có, không dùng, mỗi nhóm có lý do.
- Có bảng ước tính chi phí nằm trong ngân sách credit 200 USD.
- Có kế hoạch triển khai theo thứ tự từ mạng đến giám sát và báo cáo tiến độ cho mentor.
- Bật được CloudTrail với bộ chứa S3 riêng cho nhật ký.
- Hiểu phần nhận diện cử chỉ tay chạy trong trình duyệt và vị trí của nó trong kiến trúc, không cần dịch vụ AI của AWS.
