---
title: "Sự kiện 2"
linkTitle: "4.2 Sự kiện 2"
weight: 2
---

Event Name: From Coding Agents towards the Software Factory

Diễn giả: Mr. Anurag (Anu), CEO DurrowJones, và Mr. Nguyễn Hoài Nhân, AI Engineering Lead

Date & Time: 09:00, December 19, 2026

Location: 26th Floor, Bitexco Tower, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City

Role: Attendee

## Hình ảnh nội dung buổi event

![Hình ảnh sự kiện 11](/images/aws-report/event-11.png)

![Hình ảnh sự kiện 12](/images/aws-report/event-12.png)

![Hình ảnh sự kiện 13](/images/aws-report/event-13.png)

![Hình ảnh sự kiện 14](/images/aws-report/event-14.png)

![Hình ảnh sự kiện 15](/images/aws-report/event-15.png)

![Hình ảnh sự kiện 16](/images/aws-report/event-16.png)

![Hình ảnh sự kiện 17](/images/aws-report/event-17.png)

## Nội dung

### Phần 1, agent viết code và nút thắt là kiểm chứng

Nút thắt của phát triển phần mềm đã dịch từ hạ tầng (trước 2001) sang con người (2001–2022), và nay là niềm tin và quản trị, vì AI sinh code nhanh hơn người review kịp. Kỹ sư làm việc ở lớp "outer harness" quanh agent (CLAUDE.md, Skills, MCP, Hooks, Governance), và thiết kế vòng lặp Goal, Act, Observe, Adjust, Stop thay vì viết từng prompt riêng lẻ. Các rủi ro được nêu gồm speed gap, security gap, compliance gap, cost gap, comprehension debt, intent debt, và lớn nhất là "cognitive surrender" (ngừng suy nghĩ, tin mọi thứ AI nói).

### Phần 2, năm sự đánh đổi

Tốc độ và chất lượng, tự chủ và kiểm soát, sinh code và kiểm chứng, sức mạnh và an toàn (ví dụ PostHog từng xây 44 công cụ cố định rồi cho agent tự viết code trong sandbox), năng suất và học hỏi. Không có đáp án chung, phải chọn mức cân bằng theo bối cảnh dự án.

### Phần 3, Software Factory

Việc đến từ hàng đợi, mỗi agent có môi trường cô lập, kiểm chứng chạy trước khi người review. Mô hình của StrongDM theo hai luật "không người viết code, không người review code", DurrowJones thêm Luật 3: business phải phê duyệt. Quy trình của DurrowJones đi từ interview, triage, plan, test-driven, build, review, UAT, release đến production, với năm cổng do người duyệt. Mức tự chủ tùy dự án: rủi ro cao thì giữ nhiều cổng, rủi ro thấp thì cho agent tự chủ hơn, và nên bắt đầu nhiều cổng rồi chỉ bỏ bớt khi đã tin kết quả.

### Phần 4, thế hệ kỹ sư tiếp theo

Ba năng lực được minh họa bằng tính năng hoàn tiền một món ($20 trong đơn $60). Thứ nhất là tư duy hệ thống (thấy hoàn tiền chạm tới thanh toán, kho, sổ cái, thông báo, và ghi quyết định thành ADR). Thứ hai là phán đoán kỹ thuật (12 test xanh vẫn chưa xong, vì validation cho thấy mới chứng minh được 2 trên 4 tiêu chí chấp nhận, ví dụ đơn giảm 10% bị hoàn $20 thay vì $18). Thứ ba là làm chủ hệ thống (để lại as-built note, decision log, runbook).

## Kết quả và giá trị đạt được

Kiến thức: hiểu rằng khi AI sinh code nhanh thì giá trị của kỹ sư dịch sang thiết kế hệ thống, kiểm chứng và quản trị. Biết các rủi ro khi dùng AI agent và cách dùng vòng lặp có mục tiêu, có điểm dừng.

Bài học chính: bên viết code không nên là bên duy nhất kiểm tra, và "test xanh" chưa đồng nghĩa với "đã đúng yêu cầu". Quyết định kỹ thuật và hướng dẫn vận hành nên được ghi lại để người khác tiếp quản được.

Liên hệ với dự án của nhóm: khi dùng AI hỗ trợ viết code Lambda và tài liệu workshop, nhóm đã tự chạy lại từng request trên Postman để kiểm chứng thay vì tin hoàn toàn vào kết quả. Mục dọn dẹp tài nguyên và bảng lỗi thường gặp trong báo cáo cũng cùng tinh thần với runbook và decision log.

## Ảnh minh chứng

![Ảnh minh chứng sự kiện 2](/images/aws-report/event-18.png)
