---
title: "Tuần 4 — Máy chủ và lưu trữ: EC2, EBS, Systems Manager"
date: 2026-11-30
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
translationKey: "worklog-week-4"
---

**Thời gian:** 05/10/2026 – 09/10/2026 (DD/MM/YYYY).  

### Mục tiêu tuần 4:

- Hiểu vòng đời và cách quản trị một máy chủ EC2.

### Các công việc trong tuần:

| Thứ | Ngày | Hoạt động học tập / dự án | Kết quả / điểm kiểm chứng |
|---|---|---|---|
| Thứ Hai | 05/10/2026 | Tìm hiểu AMI, loại instance và cách chọn cấu hình phù hợp | Lập bảng kiểm cấu hình instance và phân biệt AMI với dung lượng CPU/RAM. |
| Thứ Ba | 06/10/2026 | Tìm hiểu key pair, Security Group cho instance và Elastic IP | Giải thích đường kết nối tới máy chủ: key pair, Security Group và địa chỉ IP cố định. |
| Thứ Tư | 07/10/2026 | Tìm hiểu Amazon EBS: loại volume, snapshot, gắn volume vào instance | Nêu được dữ liệu trên EBS còn hay mất khi dừng hoặc xóa instance và cách kiểm tra DeleteOnTermination. |
| Thứ Năm | 08/10/2026 | Tìm hiểu AWS Systems Manager và Session Manager: quản trị máy chủ không cần mở cổng SSH | Giải thích vì sao Session Manager an toàn hơn mở cổng SSH và cần những quyền nào. |
| Thứ Sáu | 09/10/2026 | Tổng hợp ghi chú về EC2, EBS, Systems Manager | Viết lại quy trình vận hành một máy chủ từ khởi tạo đến kết nối an toàn. |

### Kết quả đạt được tuần 4:

- Nắm cách chọn cấu hình EC2 phù hợp: AMI quyết định hệ điều hành và phần mềm ban đầu, loại instance quyết định CPU và RAM.
- Hiểu vai trò của key pair, Security Group của instance và Elastic IP khi kết nối tới máy chủ.
- Hiểu Amazon EBS: các loại volume, snapshot và cách gắn volume vào instance; dữ liệu trên EBS khác dữ liệu tạm của instance.
- Biết quản trị máy chủ bằng Systems Manager Session Manager mà không cần mở cổng SSH, giảm bề mặt tấn công.
- Tổng hợp được ghi chú nối EC2, EBS và Systems Manager thành một quy trình vận hành máy chủ an toàn.
