1. Thông số đầu vào
Số hóa đơn/ngày: 10,000

Input trung bình: 1,500 tokens/lượt

Output trung bình: 500 tokens/lượt

👉 Tổng tokens/ngày:

Input: 
10
,
000
×
1
,
500
=
15
,
000
,
000
 tokens

Output: 
10
,
000
×
500
=
5
,
000
,
000
 tokens

2. Chi phí Mô hình A (DeepSeek Chat - Direct API)
Giá Input: $0.14 / 1M tokens

Giá Output: $0.28 / 1M tokens

👉 Tính toán:

Input: 
15
𝑀
×
0.14
=
2.1
 USD/ngày

Output: 
5
𝑀
×
0.28
=
1.4
 USD/ngày

Tổng/ngày = 3.5 USD

Tổng/tháng (30 ngày) = 105 USD

3. Chi phí Mô hình B (Gemini qua OpenRouter - Aggregator)
Giá Input: $0.075 / 1M tokens

Giá Output: $0.30 / 1M tokens

👉 Tính toán:

Input: 
15
𝑀
×
0.075
=
1.125
 USD/ngày

Output: 
5
𝑀
×
0.30
=
1.5
 USD/ngày

Tổng/ngày = 2.625 USD

Tổng/tháng (30 ngày) = 78.75 USD

4. Điều chỉnh chi phí Mô hình B (có retry do lỗi 0.5%)
Retry gây thêm 5% tổng Input tokens/ngày

Input tăng: 
15
𝑀
×
1.05
=
15.75
𝑀
 tokens

Chi phí Input mới: 
15.75
𝑀
×
0.075
=
1.18125
 USD/ngày

Output giữ nguyên: 1.5 USD/ngày

Tổng/ngày = 2.68125 USD

Tổng/tháng (30 ngày) ≈ 80.44 USD

⚖️ Phân tích phi tài chính
Mô hình A (Direct API - DeepSeek Chat)
Ưu điểm:

Trực tiếp, không qua trung gian → latency thấp hơn.

Ít rủi ro về vendor lock-in vì dùng API gốc.

SLA ổn định hơn, ít phụ thuộc vào aggregator.

Nhược điểm:

Giá cao hơn (105 USD/tháng).

Mô hình có thể hạn chế về chất lượng so với Gemini.

Mô hình B (Aggregator - Gemini qua OpenRouter)
Ưu điểm:

Giá rẻ hơn (80.44 USD/tháng sau khi tính retry).

Dùng Gemini 2.5 Flash → chất lượng cao, tối ưu cho trích xuất thông tin.

Nhược điểm:

Vendor lock-in: phụ thuộc vào OpenRouter, nếu aggregator thay đổi chính sách hoặc ngừng dịch vụ sẽ ảnh hưởng hệ thống.

Latency cao hơn: request phải qua aggregator → thêm độ trễ.

SLA kém ổn định hơn: có tỷ lệ lỗi/mất kết nối (0.5%), phải retry → tăng chi phí và độ trễ.