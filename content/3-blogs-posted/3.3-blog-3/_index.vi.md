---
title: "Blog 3: Architecture & Performance"
linkTitle: "3.3 Blog 3: Architecture & Performance"
weight: 3
---

Bài viết bắt đầu bằng việc giải thích hiện tượng Cold Start và Warm Start. Lần gọi đầu tiên (hoặc sau một thời gian không hoạt động), Lambda phải khởi tạo môi trường thực thi mới nên độ trễ cao hơn. Các lần gọi liên tiếp sau đó tái sử dụng môi trường đã có (Warm Start) nên phản hồi nhanh hơn, và điều này ảnh hưởng trực tiếp đến độ trễ của API.

Từ đó, bài đưa ra kỹ thuật tối ưu mã Python: khởi tạo boto3.resource('dynamodb') ở ngoài hàm lambda_handler. Khi đó, kết nối và đối tượng bảng chỉ được tạo một lần trong giai đoạn khởi tạo và được tái sử dụng qua nhiều lần gọi, thay vì tạo lại mỗi request. Cách làm này giảm thời gian xử lý và tiết kiệm tài nguyên.

Phần cuối so sánh hiệu năng giữa GetItem và Scan. GetItem truy vấn trực tiếp theo khóa chính nên thời gian gần như ổn định dù dữ liệu tăng lớn. Ngược lại, Scan phải quét toàn bảng nên chậm dần và tốn chi phí hơn khi lượng dữ liệu tăng. Bài khuyến nghị ưu tiên truy vấn theo khóa và chỉ dùng Scan khi thật sự cần liệt kê toàn bộ dữ liệu.

