# UX exercise — MoMo Moni AI

## Sản phẩm: MoMo — Moni AI Assistant (phân loại chi tiêu)

## 4 paths

### 1. AI đúng
- User hỏi: "Tháng này tôi tiêu bao nhiêu tiền ăn uống rồi?" hoặc "Số dư ví còn mấy đồng?".

- Moni trích xuất data lập tức và trả về con số chính xác.

- UI: Hiện text trả lời ngắn gọn kèm theo một mini-chart (biểu đồ nhỏ) minh họa rõ ràng. User hài lòng vì nhanh gọn.

### 2. AI không chắc
- User hỏi: "Với tốc độ này, tháng tới tôi sẽ tiêu khoảng bao nhiêu?"
- Moni đưa ra một con số trung bình cộng đơn giản, kèm câu rào trước: "Đây chỉ là dự báo dựa trên lịch sử...".
- UI: Chỉ hiện một đoạn text chung chung.
- Vấn đề: AI không tính toán được các yếu tố mùa vụ (ví dụ: tháng sau là Tết) hoặc các hóa đơn sắp đến hạn. Lời khuyên thiếu chiều sâu, khiến user tự hỏi "Dự báo kiểu gì vậy sao đơn giản thế?".

### 3. AI sai
- User hỏi: "Tôi đã đóng tiền điện tháng trước chưa?" hoặc "Tiền nước tháng trước là bao nhiêu?".
- Moni hiểu sai ý định (intent), thay vì tra cứu lịch sử giao dịch đã thanh toán, bot lại gọi ra hóa đơn chưa thanh toán của tháng này, hoặc báo "Không tìm thấy hóa đơn".
- Sửa: User phải thoát khung chat, tự bấm vào icon "Thanh toán hóa đơn" ngoài màn hình chính để tự xem lịch sử.
- Vấn đề: AI xử lý mốc thời gian ("tháng trước", "kỳ trước") và phân biệt trạng thái hóa đơn (đã đóng/chưa đóng) rất kém.

### 4. User mất niềm tin
- User hỏi xin lời khuyên: "Làm sao để tiết kiệm tiền mua xe máy?".
- Moni bị lỗi hệ thống, thay vì trả lời ngôn ngữ tự nhiên, bot văng ra màn hình các đoạn mã lệnh thô, ví dụ: [tool_call: search_saving_tips, parameters: {"goal": "motorbike", "user_balance": 5000000}] hoặc lỗi JSON.
- Vấn đề: Việc lộ "tool calling" (mã gọi hàm ẩn của AI) phá vỡ hoàn toàn ảo giác (illusion) về một "trợ lý thông minh như người thật". User nhận ra đây chỉ là một cỗ máy nhiều lỗi và dừng sử dụng bot cho các câu hỏi phức tạp.

## Path yếu nhất: Path 3 + 4
- Lỗi hiển thị kỹ thuật (lộ tool) là một lỗi UX nghiêm trọng nhất (fatal error), giết chết sự tin tưởng ngay lập tức.
- Khi AI sai ở các tác vụ cần tra cứu logic như hóa đơn, bot không có luồng sửa sai (fallback) mà để user tự "bơi" về lại màn hình chính để tự tra thủ công.

## Gap marketing vs thực tế
- Marketing: "Moni giúp quản lý chi tiêu thông minh"
- Gap lớn nhất: Trải nghiệm thiếu sự "con người". Marketing hứa hẹn một người tư vấn, nhưng thực tế user đang nói chuyện với một giao diện dòng lệnh (CLI) thỉnh thoảng bị rò rỉ mã code.

## Sketch
(Ảnh đính kèm: sketch.png)
- As-is: User hỏi tư vấn → Hệ thống lỗi xử lý NLP → Trả về đoạn text chứa code [tool_calling...] trên UI → User bối rối, mất niềm tin.
- To-be: User hỏi tư vấn → Lỗi hệ thống xảy ra → Error Handler (Bộ lọc lỗi) chặn không cho code hiển thị ra UI → UI trả về câu xin lỗi mượt mà: "Moni đang cần thêm thời gian để phân tích dữ liệu này. Trong lúc đó, bạn tham khảo tính năng Quỹ Nhóm nhé!" kèm theo một Nút (Button) dẫn đến tính năng liên quan.