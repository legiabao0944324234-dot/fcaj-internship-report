---
title: "Cloud Mastery"
menuTitle: "Sự kiện 4: Cloud Mastery"
date: 2026-11-14
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
translationKey: "event-report-4-4"
---

**Thời gian:** 14/11/2026 (Thứ Bảy)  
**Địa điểm:** Tầng 26, Bitexco, TP. Hồ Chí Minh  
**Hình thức:** Tham dự trực tiếp  
**Vai trò:** Người tham dự

### Mục tiêu khi tham dự

- Hiểu khoảng cách giữa AI trong học thuật và AI trong doanh nghiệp.
- Nắm bốn trụ cột khi đưa ứng dụng AI vào vận hành thực tế: bảo mật, khả năng mở rộng, độ tin cậy và chi phí.
- Biết cách Amazon Bedrock AgentCore vận hành tác tử AI (Runtime, Identity, Gateway, Memory, Observability).
- Làm quen với các mẫu thiết kế hệ thống nhiều tác tử (multi-agent).

### Nội dung đáng chú ý

#### AI học thuật khác AI doanh nghiệp

Slide dùng phép so sánh với nhà hàng: nấu ngon một món cho vài người (học thuật) khác hẳn việc phục vụ hàng trăm khách mỗi ngày đúng chất lượng, đúng giá (doanh nghiệp). Mô hình chạy tốt trong notebook chưa phải là sản phẩm.

#### Bốn trụ cột của AI cấp doanh nghiệp

Theo slide, bốn trụ cột gồm: **bảo mật** (mã hóa với KMS, phân quyền với IAM, rào chắn nội dung với Guardrails), **mở rộng linh hoạt** (Lambda, Auto Scaling, Load Balancer), **độ tin cậy** và **chi phí**.

#### Vai trò của đám mây và bộ công cụ AWS

Đám mây cung cấp hạ tầng co giãn theo nhu cầu, trả theo mức dùng. Slide giới thiệu bộ công cụ AWS cho AI, trong đó có Lambda, Amazon Bedrock và AgentCore.

#### Dùng AI một cách khôn ngoan

Slide đề xuất dùng một mô hình lớn làm bộ điều phối, giao việc đơn giản cho các mô hình nhỏ rẻ hơn, và dùng bộ nhớ đệm (caching) để giảm chi phí gọi mô hình. Trường hợp Cox Automotive được dùng làm ví dụ thực tế.

#### AgentCore Identity và Gateway

Tài liệu AWS mô tả AgentCore Runtime có xác thực đầu vào (inbound) bằng IAM SigV4 hoặc OAuth và xác thực đầu ra (outbound) để tác tử truy cập dịch vụ bên thứ ba; AgentCore Identity quản lý thông tin xác thực an toàn, tránh để lộ trong mã hoặc nhật ký của tác tử. Slide minh họa Gateway ủy quyền bằng OAuth2 với Amazon Cognito.

#### AgentCore Memory và Observability

Theo tài liệu AWS, Memory giúp tác tử giữ ngữ cảnh qua các tương tác, gồm bộ nhớ ngắn hạn và dài hạn; Observability cung cấp nhật ký và giám sát theo thời gian thực để gỡ lỗi và tối ưu.

#### Các mẫu hệ thống nhiều tác tử

Slide trình bày bốn mẫu: định tuyến/giám sát viên (routing/supervisor), tuần tự, song song, và đánh giá–tối ưu (evaluator–optimizer). Mỗi mẫu đánh đổi giữa độ phức tạp, độ trễ và chi phí.

### Bài học rút ra

- Đưa AI vào thực tế là bài toán hệ thống: bảo mật, mở rộng, độ tin cậy và chi phí quan trọng không kém chất lượng mô hình.
- IAM, Cognito, KMS và CloudWatch em dùng trong **Alphabet Universe** chính là các mảnh của bốn trụ cột này.
- Chi phí gọi mô hình cần được thiết kế từ đầu (mô hình nhỏ, bộ nhớ đệm), không phải xử lý sau.

### Trải nghiệm cá nhân

Buổi chia sẻ giúp em nhìn lại dự án nhóm theo góc độ vận hành: ứng dụng chạy được chưa đủ, còn cần phân quyền đúng, giám sát được và kiểm soát được chi phí. (Bản nháp, em chỉnh lại theo trải nghiệm thực tế.)

### Ảnh tham dự sự kiện

{{< event-photo file="event-04-01.jpg" alt="Ảnh check-in tại sự kiện (14/11/2026, Bitexco, TP. Hồ Chí Minh)" caption="Ảnh check-in tại sự kiện (14/11/2026, Bitexco, TP. Hồ Chí Minh)" >}}

{{< event-photo file="event-04-02.jpg" alt="Ảnh check-in tại sự kiện (14/11/2026, Bitexco, TP. Hồ Chí Minh)" caption="Ảnh check-in tại sự kiện (14/11/2026, Bitexco, TP. Hồ Chí Minh)" >}}
