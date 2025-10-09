# Speed Rail Wiki Home

## Mục lục
- [1. What — Speed Rail là gì](#1-what--speed-rail-là-gì)
- [2. Why — Tại sao cần Speed Rail](#2-why--tại-sao-cần-speed-rail)
- [3. How — Speed Rail hoạt động như thế nào](#3-how--speed-rail-hoạt-động-như-thế-nào)
- [4. Who — Ai sẽ sử dụng Speed Rail](#4-who--ai-sẽ-sử-dụng-speed-rail)
- [5. Where — Speed Rail được sử dụng ở đâu](#5-where--speed-rail-được-sử-dụng-ở-đâu)
- [6. Business Model Canvas](#6-business-model-canvas)

---

## 1. What — Speed Rail là gì
"Speed Rail" là một công cụ trực quan, đơn giản, và dễ hình dung được thiết kế đặc biệt để tính toán và mô phỏng lượt đi của nhân vật. Cốt lõi của ứng dụng là cho phép người dùng dự đoán chính xác thứ tự hành động của đội hình mình trong các trận đấu. Nó sẽ là một công cụ có thể dùng trên điện thoại và hiệu quả hơn nhiều so với việc tính toán thủ công.

---

## 2. Why — Tại sao cần Speed Rail
Vấn đề này tồn tại đã lâu vì nhiều lý do:
- Thiếu công cụ công khai: Người chơi thông thường không có động lực hoặc kỹ năng để tạo ra một công cụ cho cộng đồng.
- Vấn đề bị xem nhẹ: Mặc dù rất cần thiết cho việc tối ưu, speedtuning lại ít được chú trọng so với việc tối đa hóa sát thương.
- Người chơi chuyên sâu tự giải quyết: Những người chơi meta có thể tự tính nhẩm hoặc tạo công cụ cá nhân, nên họ không có nhu cầu lớn để phát triển một giải pháp công khai.

"Speed Rail" ra đời để lấp đầy khoảng trống này, cung cấp một giải pháp mà cả người mới và người chơi có kinh nghiệm đều có thể sử dụng.

---

## 3. How — Speed Rail hoạt động như thế nào
Sau khi trải qua việc [Phân tích thị trường](Market-research) và [Khảo sát thị trường](Survey-research). Việc phát triển ứng dụng sẽ được chia làm hai giai đoạn:
### 3.1. Chức năng cốt lõi (Core Feature):
- Xây dựng một giao diện đơn giản nơi người dùng có thể nhập chỉ số
- SPD của nhân vật và xem các lượt đi của họ được biểu diễn trên một thanh thời gian (timeline) dựa trên Action Value (AV).
- Áp dụng công thức tính AV cơ bản (AV = 10000 / SPD) để xác định khoảng cách giữa các lượt.
- Cho phép tối đa 4 nhân vật cùng 1 lúc để mô phỏng một đội hình hoàn chỉnh.

Userflow Diagram của chức năng thêm nhân vật và quản lý nhân vật:

![alt](https://github.com/Custom-group-1/Speed-Rail/blob/60d8d675d549d83f4cd1ba2f5a90883869d70e7e/Resources/Images/CharacterFlow.png)

![alt](https://github.com/Custom-group-1/Speed-Rail/blob/60d8d675d549d83f4cd1ba2f5a90883869d70e7e/Resources/Images/userflowDiagram.png)

### 3.2. Chức năng nâng cao:
- Tùy chỉnh môi trường: Cho phép người dùng điều chỉnh tổng AV của mỗi chu kỳ (cycle) và chia trận đấu thành nhiều Wave (ví dụ: Wave 1, Wave 2 trong Sảnh Đường Lãng Quên).
- Mô phỏng hiệu ứng động: Người dùng có thể bấm vào một lượt đi bất kỳ và thiết lập các hiệu ứng như đẩy nhanh lượt (Action Advance) hoặc thay đổi SPD tạm thời (ví dụ: hiệu ứng của điểm kỹ năng).
- Cơ sở dữ liệu tự động: Tích hợp một database lưu trữ SPD của kẻ địch trong các chế độ chơi như Sảnh Đường Lãng Quên hoặc Kể Chuyện Hư Cấu, tự động cập nhật theo từng mùa. Điều này giúp người dùng speedtune một cách chính xác nhất với môi trường game thực tế.

---

## 4. Who — Ai sẽ sử dụng Speed Rail
Đối tượng mục tiêu là tất cả người chơi Honkai: Star Rail có hứng thú với việc speedtuning, từ những người mới bắt đầu muốn hiểu cơ chế cho đến những người chơi chuyên sâu muốn tối ưu hóa từng hành động.

---

## 5. Where — Speed Rail được sử dụng ở đâu
Là một ứng dụng web, "Speed Rail" có thể được truy cập mọi lúc, mọi nơi, trên cả máy tính và thiết bị di động.

---

## 6. Business Model Canvas
![Business Model Canvas](https://github.com/Custom-group-1/Speed-Rail/blob/c8dd6b9e5007a5e0ffb91c9b15d57733afe91abe/Resources/Images/Assignment%20%231%20-%20Project%20Setup%20(Business%20Canvas).png)

---

## 7. Hướng dẫn cài đặt & sử dụng
Will update in future!!!
