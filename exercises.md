# Ngày 1 — Bài Tập & Phản Ánh
## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:
```bash
python template.py
```
Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
> Khi temperature tăng từ 0.0 lên 1.5, phản hồi trở nên sáng tạo và đa dạng hơn. Với temperature thấp, câu trả lời thường ngắn gọn, ổn định và ít thay đổi giữa các lần gọi. Khi temperature cao, mô hình tạo ra nhiều ý tưởng thú vị hơn nhưng đôi khi kém chính xác hoặc lan man hơn.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Đối với chatbot hỗ trợ khách hàng, tôi sẽ đặt temperature khoảng 0.2 đến 0.5 vì cần câu trả lời ổn định, rõ ràng và chính xác thay vì quá sáng tạo.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> Workload:

10.000 người dùng/ngày
mỗi người 3 lần gọi API
mỗi lần ~350 token

Tổng số token mỗi ngày:
10.000 × 3 × 350 = 10.500.000 token.

Chi phí GPT-4o:
10.500 × 0.010 ≈ 105 USD/ngày.

Chi phí GPT-4o-mini:
10.500 × 0.0006 ≈ 6.3 USD/ngày.

Như vậy GPT-4o đắt hơn khoảng 16–17 lần so với GPT-4o-mini.

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> GPT-4o đáng dùng khi cần chất lượng cao, ví dụ trợ lý AI phân tích tài liệu phức tạp hoặc hỗ trợ lập trình nâng cao. GPT-4o-mini phù hợp hơn cho chatbot cơ bản, FAQ hoặc các tác vụ cần tiết kiệm chi phí và phản hồi nhanh.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Streaming quan trọng nhất khi phản hồi dài hoặc người dùng cần cảm giác tương tác thời gian thực, ví dụ chatbot AI, trợ lý lập trình hoặc ứng dụng hỗ trợ khách hàng. Việc hiển thị từng phần nội dung giúp người dùng cảm thấy hệ thống phản hồi nhanh hơn và giảm thời gian chờ đợi. Ngược lại, non-streaming phù hợp hơn khi phản hồi ngắn, cần xử lý hoàn chỉnh trước khi hiển thị hoặc khi ứng dụng cần dữ liệu đầy đủ để xử lý tiếp, chẳng hạn như API backend hoặc các tác vụ phân tích tự động.


## Danh Sách Kiểm Tra Nộp Bài
- [ ] Tất cả tests pass: `pytest tests/ -v`
- [ ] `call_openai` đã triển khai và kiểm thử
- [ ] `call_openai_mini` đã triển khai và kiểm thử
- [ ] `compare_models` đã triển khai và kiểm thử
- [ ] `streaming_chatbot` đã triển khai và kiểm thử
- [ ] `retry_with_backoff` đã triển khai và kiểm thử
- [ ] `batch_compare` đã triển khai và kiểm thử
- [ ] `format_comparison_table` đã triển khai và kiểm thử
- [ ] `exercises.md` đã điền đầy đủ
- [ ] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 
