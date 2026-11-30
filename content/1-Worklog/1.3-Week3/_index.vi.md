---
title: "Tuần 3 — Mạng trên AWS với Amazon VPC"
date: 2026-11-30
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
translationKey: "worklog-week-3"
---

**Thời gian:** 28/09/2026 – 02/10/2026 (DD/MM/YYYY).  

### Mục tiêu tuần 3:

- Hiểu cách thiết kế mạng riêng ảo và kiểm soát lưu lượng vào ra.

### Các công việc trong tuần:

| Thứ | Ngày | Hoạt động học tập / dự án | Kết quả / điểm kiểm chứng |
|---|---|---|---|
| Thứ Hai | 28/09/2026 | Tìm hiểu VPC và dải CIDR; chia subnet theo Availability Zone | Chọn được dải CIDR và cách chia subnet cho một ứng dụng nhỏ, có giải thích số lượng địa chỉ. |
| Thứ Ba | 29/09/2026 | Tìm hiểu subnet công khai và riêng tư, route table | Chỉ ra subnet nào là công khai nhờ route table và subnet nào là riêng tư. |
| Thứ Tư | 30/09/2026 | Tìm hiểu Internet Gateway và NAT Gateway; luồng ra Internet của từng loại subnet | Vẽ đường đi ra Internet của một máy chủ trong subnet công khai và của một máy trong subnet riêng tư. |
| Thứ Năm | 01/10/2026 | Tìm hiểu Security Group và Network ACL: stateful so với stateless | Giải thích vì sao Security Group chỉ cần mở chiều vào còn Network ACL phải khai báo cả hai chiều. |
| Thứ Sáu | 02/10/2026 | Vẽ lại sơ đồ một VPC mẫu có subnet, route table, Internet Gateway và Security Group | Vẽ lại một VPC mẫu và đọc ra được vai trò của từng thành phần trên sơ đồ. |

### Kết quả đạt được tuần 3:

- Nắm cách dựng một mạng VPC cơ bản: chọn dải CIDR và chia subnet theo Availability Zone.
- Phân biệt subnet công khai với subnet riêng tư và vai trò của route table trong việc quyết định đường đi của lưu lượng.
- Hiểu Internet Gateway và NAT Gateway cho phép lưu lượng ra Internet như thế nào ở từng loại subnet.
- Phân biệt Security Group (stateful, gắn vào tài nguyên) với Network ACL (stateless, áp dụng cho subnet) khi kiểm soát truy cập.
- Vẽ lại được sơ đồ một VPC mẫu gồm subnet, route table, Internet Gateway và Security Group.
