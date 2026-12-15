# Phản tư và khai báo sử dụng AI · Lab Day 28 (Buổi 13)

## 1. Khai báo sử dụng công cụ AI

OpenAI Codex được dùng để đối chiếu yêu cầu, tạo fork, cài môi trường, sinh dữ liệu theo MSHV, soạn dự đoán trước khi chạy mô phỏng, triển khai mã CP1–CP5 và thử thách mở, chạy các bộ kiểm tra và soạn báo cáo từ bằng chứng. Phạm vi hỗ trợ này dựa trên xác nhận của học viên rằng mentor đã cho phép.

## 2. Kiểm chứng bằng số đo và kiểm thử đơn vị

- Với độ trễ `[20, 25, 40, 22]` ms, chỉ khung 40 ms vượt 33,3 ms. Tỷ lệ đúng là 1/4. Kiểm thử CP1 xác nhận B1 đã sửa, còn dữ liệu MSHV xác nhận hệ quả thực tế với 15,67% khung rớt dù trung bình là 27,27 ms.
- Kiểm thử CP5 xác nhận khi tỷ lệ thành công giảm từ 0,90 xuống 0,58 thì độ suy giảm là +0,32. Trên dữ liệu MSHV, chênh lệch ở đường cong trễ chưa vá là 0,00 vì hai đầu cùng đạt 65,00%. Hai phép đo kiểm tra được cả dấu của hàm lẫn cách đọc kết quả thật.
- Bộ điều khiển thử thách mở tính khoảng hở sau thời gian phản ứng, tăng khoảng đệm theo tốc độ tiếp cận và dành phanh khẩn cấp cho ca thiếu khoảng dừng. Phiên bản đầu không va chạm trên bản xem trước P1/P2 nhưng bị phạt nhiều lần phanh gắt. Tách giới hạn phanh êm khỏi điều kiện phanh khẩn cấp giúp giảm số lần vượt ngưỡng. Release Pack E1–E5 chưa có trên GitHub khi thực hiện bài, nên kết quả công khai chỉ kiểm chứng được bản xem trước.

Kiểm tra cuối đạt 26/26 test. Bộ chấm công khai đạt 70/70, trong đó thử thách mở đạt 15/15 trên P1/P2 và không ghi nhận va chạm.
