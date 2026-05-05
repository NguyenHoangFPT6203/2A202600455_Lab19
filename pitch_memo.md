# PITCH MEMO — VinBot

**Audience chọn:** Seed VC (giai đoạn ý tưởng + pilot, chưa có số production dài hạn)

**1. THE PROBLEM**
Quy trình hậu mãi xe máy điện hiện bị phân mảnh: tra cứu bảo hành, giải thích policy, chẩn đoán mã lỗi và đặt lịch xưởng đang tách rời theo nhiều bước. Theo PRD Day 17, sự phân mảnh này làm tăng phụ thuộc hotline thủ công và làm giảm tỷ lệ chốt lịch trong cùng phiên hỗ trợ.

**2. THE INSIGHT**
Điểm nghẽn lớn nhất không nằm ở khâu trả lời câu hỏi, mà ở đoạn chuyển từ "biết tình trạng xe" sang "thực hiện đặt lịch". Nếu không hoàn tất được hành động trong một phiên, người dùng thường rơi vào trạng thái trì hoãn hoặc rời phiên.

**3. THE SOLUTION**
VinBot là AI after-sales workflow agent cho một luồng end-to-end trong web chat:

- Tra cứu bảo hành xe và pin theo ID (`lookup_warranty`).
- Chẩn đoán sơ bộ từ ODO/SOH/error code + policy (`diagnose_telemetry`).
- Tìm xưởng, giữ slot, xác nhận lịch theo state machine `AVAILABLE -> PENDING -> CONFIRMED` (`find_service_center`, `create_appointment`), với TTL 5 phút cho `PENDING`.
- Có guardrails và handover hotline `1900 23 23 89` khi confidence < 0.80, thiếu dữ liệu, hoặc request vượt policy.

**4. WHY NOW**
Về kỹ thuật, dự án đã có nền tảng đủ để chạy pilot: web chat + FastAPI, function-calling cho 4 tool nghiệp vụ, và bộ dữ liệu mô phỏng có policy/lịch xưởng. Về triển khai, kế hoạch Day 17 đã chốt rollout 2 pha (assist trước, booking automation sau) để giảm rủi ro vận hành.

**5. TRACTION / PROOF (HIỆN TRẠNG + MỤC TIÊU KIỂM CHỨNG)**
Hiện trạng: pre-revenue, chưa có production cohort; các chỉ số dưới đây là mục tiêu kiểm chứng đã định nghĩa ở Day 17.

- Pilot 100 phiên đầu: `median time-to-eligibility <= 60s` cho `>= 75%` phiên hợp lệ.
- Shadow mode 200 case lịch sử: agreement `>= 85%` giữa AI và kết luận agent cho nhóm lỗi top-volume.
- Metric chính 8 tuần pilot: `CONFIRMED / booking-intent sessions` tăng `>= 15%` so với baseline 4 tuần trước pilot.
- Guardrails: slot conflict `<= 2%`, escalation-to-human `<= 35%`, policy correction `<= 3%`.
- PMF early signal: `>= 30%` booking-intent sessions đạt Aha Moment trong 30 ngày; retention tuần 4 của nhóm đạt Aha cao hơn `>= 10 điểm %`.

**6. THE ASK (SEED)**
Theo mô hình Day 18 (base-case), đề xuất gọi **3,0 tỷ VND Seed** để đảm bảo runway 12 tháng cho pilot + mở rộng. Mục tiêu dùng vốn: hoàn thiện tích hợp dữ liệu/vận hành, chạy pilot theo cohort tuần, và đạt đủ bằng chứng để sẵn sàng vòng tiếp theo.
