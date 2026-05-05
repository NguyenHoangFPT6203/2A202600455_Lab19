# AI VC Critique Log — VinBot

## 1. Pitch gốc (Trước Critique)

- **Pitch Memo:** [pitch_memo.md](./pitch_memo.md)
- **Twitter Pitch:** "VinBot là AI agent hậu mãi cho chủ xe điện VinFast: tra bảo hành, chẩn đoán lỗi, đặt lịch xưởng trong 1 luồng chat. Mục tiêu pilot 8 tuần: +15% CONFIRMED/booking-intent, slot conflict <=2%, escalation <=35%. Gọi Seed 3,0 tỷ VND cho 12 tháng."

---

## 2. Critique Tập Trung Vào Tính Thực Tế

### 1. THE 8-SECOND TEST

**Feedback:** Câu mở đầu rõ bài toán và use case, nhưng chưa nêu stage của dự án. Với Seed VC, cần nói rõ đây là pre-revenue/pilot-stage để tránh tạo kỳ vọng sai.

### 2. THE INSIGHT TEST

**Feedback:** Insight "đứt gãy giữa chẩn đoán và hành động" là hợp lý và khớp Day17. Tuy nhiên, không được đẩy thành claim "độc quyền dữ liệu" khi dữ liệu hiện tại là dữ liệu mô phỏng theo artefact kỹ thuật.

### 3. THE OPENAI THREAT

**Feedback:** Moat hiện tại nên trình bày là "workflow integration + operational reliability" (state machine, TTL, guardrails, handover), không phải "model superiority". Điểm phòng thủ này thực tế hơn ở giai đoạn pilot.

### 4. THE NUMBERS TEST

**Feedback:** Chỉ dùng số có nguồn:

- Day17: mục tiêu +15% `CONFIRMED / booking-intent` sau 8 tuần; guardrails `<=2%`, `<=35%`, `<=3%`; các mốc `<=60s`, `>=85%`.
- Day18 base assumptions: ARPU 550k, COGS 260k, churn 5%, CAC 1.6M.
  Không dùng các số chưa có baseline production.

### 5. THE WEAKEST LINE

**Feedback:** Câu yếu nhất trước đây là các claim định lượng không có nguồn trực tiếp (ví dụ rút từ "2 giờ xuống 30 giây", hoặc phạm vi scale chưa có căn cứ). Đã loại bỏ để tránh over-claim.

---

## 3. Decision Log (Accept / Reject / Partial)

| Point         | Decision   | Lý do & Hành động                                                                               |
| ------------- | ---------- | ----------------------------------------------------------------------------------------------- |
| 8-second test | **Accept** | Bổ sung rõ stage: seed/pilot, tránh hiểu nhầm là đã scale production.                           |
| Insight test  | **Accept** | Giữ insight chính; bỏ claim "data moat độc quyền" vì chưa có bằng chứng pháp lý/đối tác.        |
| OpenAI threat | **Accept** | Reframe moat sang workflow + vận hành: state machine, TTL 5 phút, guardrails, hotline handover. |
| Numbers test  | **Accept** | Đồng bộ toàn bộ số theo Day17-Day18; thêm nhãn "mục tiêu kiểm chứng" thay vì "kết quả đã đạt".  |
| Weakest line  | **Accept** | Xóa các câu định lượng suy diễn không có nguồn.                                                 |

---

## 4. Pitch Final (Sau Critique)

**Twitter Pitch (278 characters):**
VinBot là AI agent hậu mãi cho chủ xe điện VinFast: tra bảo hành, chẩn đoán lỗi, đặt lịch xưởng trong 1 luồng chat. Mục tiêu pilot 8 tuần: +15% CONFIRMED/booking-intent, slot conflict <=2%, escalation <=35%. Gọi Seed 3,0 tỷ VND cho 12 tháng.

**Pitch Memo Revision:**

- Đã gắn rõ audience là Seed VC.
- Đã chuyển "traction" thành "hiện trạng + mục tiêu kiểm chứng".
- Đã đồng bộ logic Product -> Metric -> Ask theo Day17-Day18, không dùng số thiếu nguồn.
