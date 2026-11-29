---
title: "Buổi Meet up First Cloud AI Journey (24/10/2026) – 5 phiên chia sẻ về Voice AI, AWS RAM, Security Agent, AgentCore và Kiro Crew"
menuTitle: "Sự kiện 3: Meet up FCAJ"
date: 2026-10-24
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
translationKey: "event-report-4-3"
---

**Thời gian:** 24/10/2026 (Thứ Bảy), 09:00–12:00  
**Địa điểm:** Tầng 26, Bitexco, TP. Hồ Chí Minh  
**Hình thức:** Tham dự trực tiếp  
**Vai trò:** Người tham dự

### Mục tiêu khi tham dự

- Tìm hiểu cách xây dựng tác tử giọng nói (voice agent) và kiến trúc triển khai thực tế trên AWS.
- Nắm cách chia sẻ tài nguyên giữa nhiều tài khoản AWS bằng AWS Resource Access Manager (AWS RAM).
- Tìm hiểu cách AWS Security Agent hỗ trợ kiểm thử xâm nhập ứng dụng web.
- Tìm hiểu hạ tầng đưa tác tử AI lên môi trường thực tế với Amazon Bedrock AgentCore.
- Xem cách Kiro Crew vận hành tác tử AI hỗ trợ rà soát mã và kiểm tra hệ thống.

### Diễn giả nổi bật

- Kiệt Trần (Revve AI) – phiên 1: Hear, Think, Speak, xây dựng tổng đài voice-AI tiếng Việt trên AWS.
- Long Huỳnh (Styl Solutions) – phiên 2: AWS Resource Access Manager.
- Thịnh Nguyễn (DevSecOps/Cloud Engineer, Styl Solutions) – phiên 3: AWS Pentest với Security Agent.
- Xuân An (Leader AWS Student Builder Group HCMUTE) – phiên 4: Amazon Bedrock AgentCore.
- Khoa Kiều (Tech Lead ACB) và Nghĩa Danh (AWS Community Builder) – phiên 5: Kiro Crew.

### Nội dung đáng chú ý

#### Ba cách xây dựng tác tử giọng nói

Theo slide "Voice AI 101", có ba hướng: **Cascade** (ASR → LLM → TTS), trong đó phần văn bản ở giữa là điểm kiểm soát của người xây dựng; **Speech-to-Speech (S2S)** dùng một mô hình giọng nói duy nhất, ví dụ Amazon Nova 2 Sonic, hoạt động bán song công (luân phiên lượt nói, người gọi ngắt lời thì bot dừng); và **S2S song công hoàn toàn**, vừa nghe vừa nói, ví dụ OpenAI Realtime hoặc Gemini Live.

#### Giải phẫu một cuộc gọi

Slide "Revve on AWS" mô tả luồng xử lý: người gọi (PSTN/web) → máy chủ SIP trên EC2 với IP tĩnh → máy chủ media (phòng WebRTC) → nhóm worker tác tử giọng nói chạy trên EKS, gồm khử ồn, phát hiện giọng nói và lượt nói (VAD), chuyển giọng nói thành văn bản (STT), LLM cùng công cụ điều phối luồng hội thoại (gọi Bedrock qua PrivateLink), rồi chuyển văn bản thành giọng nói (TTS) và trả âm thanh về cho người gọi. Một số con số trên slide: thời gian chờ kết thúc lượt nói 0,3–1,8 giây với cấu hình mặc định cho tiếng Việt; token đầu tiên của LLM khoảng 0,47 giây khi có prompt cache; cần khoảng 0,3 giây người gọi nói thì mới tính là ngắt lời, còn các từ đệm như "vâng", "dạ" không làm bot dừng. Sau cuộc gọi, hệ thống lưu ghi âm vào S3, tạo bản chép lời, tóm tắt, chấm điểm QC và gửi webhook tới CRM của ngân hàng. Theo bài tổng hợp của chương trình, phiên này có phần demo trực tiếp một AI gọi điện phỏng vấn sơ tuyển vị trí Cloud Engineer bằng tiếng Việt.

#### Kiến trúc Revve on AWS

Theo sơ đồ, hệ thống chạy trong một Region, bên trong tài khoản AWS của khách hàng. Mạng ngân hàng kết nối qua Direct Connect hoặc Site-to-Site VPN vào Transit Gateway; VPC nhiều AZ gồm các subnet công khai (WAF, ALB, NLB cho TURN/WebRTC, máy chủ SIP, NAT gateway), cụm EKS, các subnet dữ liệu riêng (ElastiCache Redis, RDS PostgreSQL Multi-AZ) và các dịch vụ cấp Region như Bedrock qua PrivateLink, S3, ECR, Secrets Manager, KMS, CloudWatch, GuardDuty. Slide chia thành năm luồng: web và softphone, cuộc gọi điện thoại, LLM trên Bedrock, dữ liệu, và API của ngân hàng.

#### AWS RAM: chia sẻ thay vì nhân bản

Tài liệu AWS mô tả AWS RAM giúp chia sẻ tài nguyên an toàn giữa các tài khoản AWS, trong tổ chức hoặc theo đơn vị tổ chức (OU). Slide tổng kết năm ý: chia sẻ chứ không nhân bản (một tài nguyên, một chủ sở hữu, một bộ chính sách); nắm cấu trúc của resource share (tài nguyên, quyền được quản lý và principal, theo từng Region); tận dụng AWS Organizations (chia sẻ theo OU, không cần lời mời); áp dụng đặc quyền tối thiểu theo nhiều lớp (customer managed permission, IAM phía bên dùng và SCP); và vận hành như mã với IaC, EventBridge và CloudTrail.

#### Hai kiến trúc mạng nhiều tài khoản

**Kiến trúc 1 – Shared VPC với chia sẻ subnet:** tài khoản mạng (chủ VPC) sở hữu VPC, subnet, bảng định tuyến, NACL, gateway và trả phí NAT, Transit Gateway, endpoint và IPv4 công khai; các tài khoản ứng dụng chạy EC2, RDS, Lambda trong subnet được chia sẻ, tự quản security group và không thấy tài nguyên của nhau. Lợi ích theo slide: ít VPC hơn, dùng IPv4 hiệu quả hơn, không cần peering trong cùng ranh giới tin cậy và tách bạch trách nhiệm. Tài liệu AWS cũng nêu điều kiện: các tài khoản phải thuộc AWS Organizations và cần bật chia sẻ tài nguyên từ tài khoản quản lý. **Kiến trúc 2 – Hub-and-spoke:** tài khoản mạng tạo Transit Gateway, Resolver rule và prefix list một lần rồi chia sẻ qua RAM cho Workloads OU; các tài khoản spoke gắn VPC vào Transit Gateway dùng chung, còn đội mạng quản lý bảng định tuyến nên Prod và Dev vẫn tách biệt. Slide "Enterprise blueprint" đặt RAM vào landing zone: Infrastructure OU và Security OU chia sẻ xuống Workloads OU, và tài khoản mới tạo nhận ngay bộ nền dùng chung.

#### AWS Security Agent và nút thắt bảo mật

Slide "The Security Bottleneck" nêu bốn hạn chế của cách làm thủ công: kiểm thử xâm nhập mất nhiều tuần, chi phí cao do mức giá theo ngày của chuyên gia, kết quả thiếu nhất quán vì độ phủ phụ thuộc người thực hiện, và mỗi đợt kiểm toán bên thứ ba tốn khoảng 5.000–20.000 USD. Theo tài liệu AWS, AWS Security Agent cung cấp kiểm thử xâm nhập theo yêu cầu bằng các tác tử AI chuyên biệt, phát hiện, xác minh và báo cáo lỗ hổng qua các kịch bản tấn công nhiều bước. Bài tổng hợp của chương trình cho biết phiên này trình bày cách đánh giá an toàn từ sớm: rà soát mã Terraform, gắn vào pull request trên GitLab/GitHub để bắt lỗi, và cho Security Agent đóng vai người dùng thật để pentest tự động trên môi trường SIT/UAT trước khi triển khai.

#### Amazon Bedrock AgentCore

Theo bài tổng hợp của chương trình, phiên này đưa ra cái nhìn tổng thể về hai tầng để đưa tác tử AI lên môi trường thực tế: Agent Runtime (chạy MicroVM trên EC2 Spot để tiết kiệm chi phí) và hệ thống bộ nhớ (Memory), phân tầng thành bộ nhớ ngắn hạn đồng bộ và dài hạn bất đồng bộ để tác tử hiểu sâu ngữ cảnh người dùng.

#### Kiro Crew và demo PR Standard Reviewer

Theo bài tổng hợp, phiên này tập trung vào bài toán cho tác tử AI chạy liên tục hỗ trợ rà soát mã và kiểm tra hệ thống, gồm ba phần kỹ thuật: Artifacts (tự động thu thập dữ liệu thực tế và dựng biểu đồ thống kê ngay trong khung chat), quản trị cửa sổ ngữ cảnh (cơ chế Auto Compact khi ngữ cảnh chạm ngưỡng 70–90% và tính năng chia nhỏ ngữ cảnh để xem lượng token từng thành phần tiêu thụ), và quản lý bộ nhớ cùng lớp chặn bảo mật (dọn bộ nhớ đệm cũ để tránh phình chi phí, không để AI tự ý xóa hạ tầng hay làm lộ thông tin xác thực). Trong ảnh chụp màn hình demo ứng dụng Kiro Crew với tính năng "PR Standard Reviewer", mỗi phát hiện kèm lý do và gợi ý sửa, ví dụ: mã trạng thái trả về chưa đúng ngữ nghĩa HTTP (401 cho thiếu hoặc sai token, 403 cho trường hợp đã xác thực nhưng không đủ quyền) và response chưa theo cấu trúc chuẩn gồm status, code, message, data, metadata.

### Bài học rút ra

- Với mô hình Cascade, văn bản ở giữa là điểm để kiểm soát và kiểm tra; Amazon Polly trong dự án Alphabet Universe chính là khối chuyển văn bản thành giọng nói trong một chuỗi như vậy.
- Chia sẻ tài nguyên qua AWS RAM kết hợp đặc quyền tối thiểu và ghi vết bằng CloudTrail cho thấy cách quản lý nhiều tài khoản gọn hơn, liên quan đến IAM và CloudTrail em đã học.
- Kiểm thử bảo mật nên chạy thường xuyên chứ không chỉ định kỳ; công cụ tự động giúp mở rộng phạm vi, nhưng kết quả vẫn cần người đánh giá.

### Trải nghiệm cá nhân

Buổi meet up giúp em thấy các dịch vụ AWS đã học riêng lẻ (VPC, S3, IAM, CloudTrail, Polly...) được ghép lại trong các hệ thống thực tế như thế nào, từ hệ thống gọi thoại của một ngân hàng đến mạng nhiều tài khoản, kiểm thử bảo mật và hạ tầng cho tác tử AI.

### Ảnh tham dự sự kiện

{{< event-photo file="event-03-01.jpg" alt="Ảnh check-in tại sự kiện (24/10/2026, Bitexco, TP. Hồ Chí Minh)" caption="Ảnh check-in tại sự kiện (24/10/2026, Bitexco, TP. Hồ Chí Minh)" >}}
