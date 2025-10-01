# Nghiên cứu Thị trường

## Mục lục
- [1. Các công cụ hiện có](#1-các-công-cụ-hiện-có)
- [2. Tổng quan](#2-tổng-quan)
- [3. Insight chính](#3-insight-chính)

---

## 1. Các công cụ hiện có

### a. Fribbels Star Rail Optimizer
Fribbels Star Rail Optimizer là một công cụ toàn diện được thiết kế để giúp người chơi tối ưu hóa việc xây dựng nhân vật trong game Honkai: Star Rail. Công cụ này cung cấp một số tính năng nâng cao để tối đa hóa tiềm năng của nhân vật:
- Tối ưu hóa Di vật (Relic Optimizer): Đây là chức năng cốt lõi của công cụ. Nó cho phép bạn nhập tất cả các di vật của mình từ trong game và tìm ra sự kết hợp tốt nhất cho mỗi nhân vật dựa trên các chỉ số và bộ mong muốn. Nó giúp đạt được các mốc chỉ số quan trọng như Tấn công, Tỷ lệ Bạo kích và Sát thương Bạo kích.
- Tính toán Sát thương (Damage Calculator): Tính năng này cho phép tính toán sát thương chi tiết với các thiết lập đội hình, hiệu ứng và các chuỗi kỹ năng có thể tùy chỉnh. Đây là nơi "luân chuyển kỹ năng nâng cao" (advanced rotations) được áp dụng, vì bạn có thể mô phỏng các chuỗi kỹ năng khác nhau để tìm ra chuỗi nào mang lại lượng sát thương cao nhất.
- Chấm điểm Di vật (Relic Scorer): Công cụ sẽ xếp hạng từng di vật của bạn, cho chúng điểm từ SSS đến F. Điều này giúp bạn nhanh chóng xác định di vật nào đáng để nâng cấp và di vật nào có thể dùng làm nguyên liệu.
- Trưng bày Nhân vật (Character Showcase): Bạn có thể xem trước chỉ số của nhân vật với các cách xây dựng khác nhau, và thậm chí xây dựng trước các nhân vật trong tương lai để xem tiềm năng của họ.
Về cơ bản, hướng dẫn về "luân chuyển kỹ năng nâng cao" là một phần của chức năng lớn hơn của công cụ tính toán sát thương, cho phép người chơi tinh chỉnh chiến lược chiến đấu của mình bằng cách thử nghiệm và tối ưu hóa việc sử dụng kỹ năng kết hợp với trang bị của họ.

![FribbelsSRO_UI](https://github.com/Custom-group-1/Speed-Rail/blob/9a53e02bb3c27d629375b8f1954e5b4afccd4007/Resources/Images/FribbelsUI.png)

### Hạn chế của Fribbels HSR Optimizer

- Ưu tiên Sát thương Tối đa, bỏ qua Tính Thực tế trong Chiến đấu. Công cụ này được thiết kế với mục tiêu chính là tìm ra build có sát thương lý thuyết cao nhất. Tuy nhiên, điều này dẫn đến một nhược điểm lớn: 
  - Mô phỏng rotation quá đơn giản: Trình tính toán sát thương thường giả định một chuỗi hành động (rotation) rất cơ bản và lý tưởng. Nó không tính đến các yếu tố phức tạp trong thực chiến như việc lãng phí Giá trị Hành động (Action Value). Trong game, việc có tốc độ cao giúp bạn đi nhiều lượt hơn, nhưng nếu các lượt đi đó không được tối ưu do cơ chế của game, build có sát thương trên giấy tờ cao nhất chưa chắc đã hiệu quả bằng một build cân bằng hơn về tốc độ.
  - Bỏ qua tầm quan trọng của tốc độ: Vì chỉ tập trung vào việc tối đa hóa con số sát thương trong một vòng rotation giả định, công cụ có thể đề xuất những build thiếu tốc độ, khiến nhân vật hành động chậm chạp và mất đi cơ hội tấn công hoặc hỗ trợ trong các trận đấu kéo dài.

- Yêu cầu tinh chỉnh phức tạp và tốn thời gian. Đây là một công cụ dành cho những người chơi chuyên sâu (hardcore), không thân thiện với người dùng thông thường:
  - Quá nhiều tùy chỉnh thủ công: Để có được kết quả chính xác, người chơi phải tự mình nhập và tinh chỉnh rất nhiều thông số, từ chỉ số nhân vật, các mảnh di vật, cho đến việc thiết kế chi tiết từng bước trong chuỗi rotation.
  - Tốn thời gian và công sức: Quá trình thiết lập và thử nghiệm các rotation khác nhau để tìm ra phương án tối ưu nhất đòi hỏi rất nhiều thời gian và kiến thức sâu về cơ chế game. Đối với những người chơi không quen với việc "theorycrafting" (lập giả thuyết và tính toán), việc sử dụng công cụ này có thể trở nên quá sức và không hiệu quả.

- **Link:**  
  [Truy cập công cụ](https://fribbels.github.io/hsr-optimizer)

---

### b. Excel

Bên cạnh công cụ hiện có được đề ra bên trên thì cũng có một bộ phận nhỏ sử dụng Excel như 1 công cụ để tính toán lượt hành động của nhân vật trong trận đấu

Điểm mạnh của Excel là hỗ trợ công cụ tính toán thống kê nhanh chóng giúp người dùng có khả năng tự tùy chỉnh việc tính toán theo ý. Tuy nhiên điểm yếu của giải pháp này cũng rất rõ ràng khi tất cả mọi thứ trên đây đều phải thao tác thủ công, chưa kể đến việc khó dùng với đa số mọi người nên tuy nó có thể tính toán chính xác nhưng lại không đáp ứng được nhu cầu mà nhóm hướng đến.
![ExcelExample](https://github.com/Custom-group-1/Speed-Rail/blob/ed4f1d21c75bf9178888c883b872a8942c113dbc/Resources/Images/ExcelExample.png)
- **Link:**  
  _(Không có link cố định — thường là file nội bộ hoặc cộng đồng chia sẻ)_

---

## 2. Tổng quan

| Giải pháp                     | Dễ sử dụng (1–5) | Hình dung lượt              | Mức độ phù hợp cho người chơi | Ghi chú                                                |
|-------------------------------|------------------|------------------------------|-------------------------------|--------------------------------------------------------|
| Fribbels Star Rail Optimizer  | 1                | Có, nhưng cực kỳ đơn giản.   | Thấp                          | UI cực kỳ phức tạp, mô tả rotation sơ xài.             |
| Excel                         | 3                | Không                        | Thấp                          | Tính thủ công cao, không phù hợp nhu cầu chính.        |

---

## 3. Insight chính

Từ đó ta có vấn đề cốt lõi (Pain Point) là người chơi Honkai: Star Rail gặp khó khăn trong việc speedtuning (tinh chỉnh tốc độ). Các lời khuyên thường quá chung chung hoặc quá phức tạp, và người chơi không có công cụ để hình dung được các khái niệm trừu tượng như Giá trị Hành động (Action Value - AV) hay hiệu ứng đẩy lượt. Điều này tạo ra một rào cản lớn cho những ai muốn tối ưu hóa đội hình và tiếp cận meta của game.
Để giải quyết vấn đề này, giải pháp là phát triển một ứng dụng web chuyên biệt mang tên "Speed Rail".

