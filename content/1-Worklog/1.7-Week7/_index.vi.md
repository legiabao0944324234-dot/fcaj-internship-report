---
title: "Tuần 7 — Phân phối nội dung, bảo vệ web, hosting và nhận diện cử chỉ tay"
date: 2026-11-30
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
translationKey: "worklog-week-7"
---

**Thời gian:** 26/10/2026 – 30/10/2026 (DD/MM/YYYY).  

### Mục tiêu tuần 7:

- Hiểu cách đưa ứng dụng ra Internet an toàn.
- Tìm hiểu cách tính năng nhận diện cử chỉ tay của dự án chạy trên trình duyệt.

### Các công việc trong tuần:

| Thứ | Ngày | Hoạt động học tập / dự án | Kết quả / điểm kiểm chứng |
|---|---|---|---|
| Thứ Hai | 26/10/2026 | Tìm hiểu Amazon CloudFront: origin, behavior, bộ nhớ đệm, HTTPS | Mô tả luồng một yêu cầu đi qua CloudFront tới origin và vai trò của bộ nhớ đệm. |
| Thứ Ba | 27/10/2026 | Tìm hiểu Origin Access Control giữa CloudFront và S3 | Giải thích vì sao bucket chỉ nên nhận truy cập từ CloudFront và Origin Access Control làm việc đó như thế nào. |
| Thứ Tư | 28/10/2026 | Tìm hiểu AWS WAF: web ACL, managed rule group, chế độ Count và Block | Phân biệt chế độ Count với Block và vì sao nên thử bằng Count trước khi chặn. |
| Thứ Năm | 29/10/2026 | Tìm hiểu AWS Amplify Hosting: kết nối kho mã, build và triển khai giao diện | Mô tả chuỗi kết nối kho mã, build và triển khai giao diện trên Amplify. |
| Thứ Sáu | 30/10/2026 | Tìm hiểu cách nhận diện cử chỉ tay chạy trong trình duyệt (MediaPipe) mà thành viên AI của nhóm sử dụng, và vị trí của nó trong kiến trúc | Chỉ ra phần nhận diện cử chỉ tay chạy ở đâu và vì sao không cần dịch vụ AI của AWS. |

### Kết quả đạt được tuần 7:

- Nắm cách phát hành ứng dụng qua HTTPS: CloudFront với origin, behavior và bộ nhớ đệm.
- Hiểu Origin Access Control giữa CloudFront và S3 để bucket chỉ nhận truy cập qua CloudFront.
- Hiểu AWS WAF với web ACL, managed rule group và hai chế độ Count (chỉ ghi nhận) và Block (chặn).
- Hiểu AWS Amplify Hosting: kết nối kho mã, tự động build và triển khai giao diện.
- Hiểu luồng nhận diện cử chỉ tay chạy ngay trong trình duyệt (MediaPipe) của thành viên AI trong nhóm và vị trí của nó trong kiến trúc: phần này không cần dịch vụ AI của AWS.
