---
title: "Sự kiện 1"
linkTitle: "4.1 Sự kiện 1"
weight: 1
---

Event Name: Building Resilient Cloud Architecture with DevOps and Chaos Engineering on AWS

Date & Time: 09:00, December 12, 2026

Location: 26th Floor, Bitexco Tower, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City

Role: Attendee

## Hình ảnh nội dung buổi event

![Hình ảnh sự kiện 1](/images/aws-report/event-01.png)

![Hình ảnh sự kiện 2](/images/aws-report/event-02.png)

![Hình ảnh sự kiện 3](/images/aws-report/event-03.png)

![Hình ảnh sự kiện 4](/images/aws-report/event-04.png)

![Hình ảnh sự kiện 5](/images/aws-report/event-05.png)

![Hình ảnh sự kiện 6](/images/aws-report/event-06.png)

![Hình ảnh sự kiện 7](/images/aws-report/event-07.png)

![Hình ảnh sự kiện 8](/images/aws-report/event-08.png)

![Hình ảnh sự kiện 9](/images/aws-report/event-08.png)

![Hình ảnh sự kiện 10](/images/aws-report/event-09.png)

## Nội dung

### Build (xây dựng an toàn)

+ Platform Engineering: lập trình viên đi theo "Golden Path" qua cổng Backstage để triển khai lên ECS Fargate, coi hạ tầng như một sản phẩm.

+ Ephemeral Environments: mỗi pull request có một môi trường tạm riêng (PR #01, #02, #03), khi merge hoặc đóng PR thì môi trường tự động được dọn dẹp, không giữ lâu dài.

+ Snyk với 4 loại quét (mã nguồn, thư viện, container, IaC) theo tư duy shift-left, tức là phát hiện lỗi ngay trong IDE, ở bước PR và CI.

### Deploy (triển khai an toàn)

So sánh ba chiến lược Rolling (cập nhật dần, ít tốn thêm hạ tầng), Blue/green (rollback tức thì) và Canary (mở lưu lượng dần dần).

### Release (phát hành an toàn)

Dùng LaunchDarkly với feature flag, có kill switch tắt tính năng trong vài giây, và nguyên tắc "Deploy ≠ Release": đưa code lên trước, bật tính năng sau.

### Break

Chủ động gây lỗi có kiểm soát. Quy trình gồm xác định trạng thái ổn định (steady state), nêu giả thuyết (hypothesis), rồi chạy thí nghiệm có kiểm soát (controlled experiment) bằng AWS FIS (Fault Injection Service).

### Heal

Hệ thống tự phục hồi theo chuỗi CloudWatch (phát hiện) → EventBridge (kích hoạt) → Step Functions (điều phối) → Lambda và SSM Automation (thực thi sửa lỗi).

### Guardrails (rào chắn)

Least privilege, human approval (con người phê duyệt) và audit trail (lưu vết kiểm toán), áp dụng cho cả ba giai đoạn.

## Kết quả và giá trị đạt được

Kiến thức: hiểu cách tách việc triển khai code khỏi việc phát hành tính năng, biết ba chiến lược deploy và khi nào dùng mỗi loại, hiểu vì sao nên kiểm tra bảo mật sớm (shift-left) thay vì để đến cuối.

Liên hệ với dự án của nhóm: workshop CRUD API với Lambda và DynamoDB có mục dọn dẹp tài nguyên, tương đồng với ý tưởng môi trường tạm tự dọn dẹp. Các điểm có thể cải tiến sau này là quét bảo mật cho code Lambda, thu hẹp quyền IAM, và dùng IaC để dựng và xóa môi trường nhanh hơn.

## Ảnh minh chứng

![Ảnh minh chứng sự kiện 1](/images/aws-report/event-10.png)
