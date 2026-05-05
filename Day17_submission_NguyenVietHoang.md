# Day 17 Submission

**Student:** Nguyễn Việt Hoàng
**Date:** 2026-04-24
**Product idea:** VinBot là AI after-sales workflow agent cho chủ xe máy điện VinFast, giúp đi từ câu hỏi bảo hành/chẩn đoán đến lịch hẹn xác nhận trong một luồng chat.

---

## 1. MVP Boundary Sheet

**Riskiest Assumption:**

> Chủ xe máy điện VinFast sẽ tin tưởng đủ để hoàn tất luồng AI từ tư vấn đến đặt lịch trong một phiên, với tỷ lệ chuyển sang người thật không vượt mức chấp nhận của vận hành.

**In-Scope** (tối đa 3):

- [x] Tra cứu bảo hành xe + pin theo vehicle ID và battery ID - test giả định: user cần kết quả eligibility trong <= 60 giây để ra quyết định bước tiếp theo.
- [x] Chẩn đoán telemetry sơ bộ từ ODO, SOH, error code + policy gợi ý hành động - test giả định: AI giúp giảm phiên "không hành động" sau khi nhận kết quả chẩn đoán.
- [x] Tìm xưởng + giữ slot + xác nhận lịch hẹn (state machine `AVAILABLE -> PENDING -> CONFIRMED`) - test giả định: luồng liền mạch giúp tăng confirmed booking mà không làm tăng conflict slot.

**Out-of-Scope:**

- Thanh toán chi phí sửa chữa ngoài bảo hành - lý do bỏ: không cần để kiểm chứng core value "tư vấn đến đặt lịch".
- Authentication/2FA/account management - lý do bỏ: MVP giả định user đã đăng nhập, tránh scope creep về security platform.
- Native mobile app Android/iOS - lý do bỏ: web chat đã đủ để test hành vi sử dụng.
- Multimodal voice/image - lý do bỏ: text workflow đủ cho giai đoạn validate ban đầu.

**Non-Goals:**

- Không biến VinBot thành tổng đài CS đa năng xử lý mọi nghiệp vụ ngoài hậu mãi xe máy điện.
- Không tự động đưa ra cam kết tài chính/kỹ thuật vượt quá policy và guardrails hệ thống.

---

## 2. PRD Skeleton

### Problem Statement

> Chủ xe máy điện VinFast tại đô thị đang gặp quy trình hậu mãi phân mảnh (bảo hành, policy, chẩn đoán, đặt lịch), làm tăng thời gian xử lý, tăng phụ thuộc hotline thủ công, và làm giảm tỷ lệ chốt lịch hẹn trong cùng phiên hỗ trợ.

### Target User

> Chủ xe máy điện VinFast tại đô thị, đang trong hoặc cận hết hạn bảo hành, thường phát sinh câu hỏi khi xe báo lỗi/pin giảm hiệu năng, cần được hướng dẫn nhanh để chọn xưởng và chốt lịch.

### User Stories

**Story 1:**

> As a VinFast e-motorbike owner seeing a warning light, I want to check warranty eligibility and get a quick telemetry-based severity assessment, so that I can decide whether to continue riding or book service immediately.

**Story 2:**

> As a VinFast e-motorbike owner needing maintenance, I want to find a nearby service center and confirm an available slot in one flow, so that I can secure an appointment without calling multiple places.

### AI-Specific

**Model Selection:**

- Model: `gpt-4o-mini` for orchestration + function calling.
- Lý do chọn: ưu tiên latency thấp, chi phí hợp lý theo volume pilot, và khả năng tool-calling ổn định cho workflow nghiệp vụ có cấu trúc.
- Trade-offs chấp nhận: chất lượng diễn đạt không "sáng" bằng model lớn hơn trong một số hỏi đáp mở rộng.
- Trade-offs không chấp nhận: hallucination policy/bảo hành; gọi tool sai nghiệp vụ; response p95 vượt SLA vận hành.

**Data Requirements:**

- Nguồn: warranty DB (xe/pin), policy KB nội bộ, telemetry ruleset (ODO/SOH/error code), service center inventory + slot availability.
- Owner: After-sales operations team + product/engineering cùng quản trị schema và sync pipeline.
- Update frequency: slot và booking state real-time; policy daily/when changed; warranty status near-real-time.

**Fallback UX:**

- Chiến lược: Human-in-the-loop + Graceful Handover (hybrid).
- Trigger: confidence < 0.80, thông tin đầu vào thiếu/không hợp lệ, xung đột tool result, hoặc request ngoài phạm vi policy/safety.
- Hành động: AI thông báo rõ giới hạn, tóm tắt dữ liệu đã hiểu, khóa các khuyến nghị rủi ro cao, và chuyển ngay hotline `1900 23 23 89` với case high-risk.
- User options: bổ sung dữ liệu để AI thử lại, yêu cầu chuyển người thật ngay, hoặc nhận hướng dẫn self-service cho case low-risk.

### Success Metrics

- Primary metric: Booking Confirmation Rate (`CONFIRMED / sessions with booking intent`).
- Baseline metric: lấy trung bình 4 tuần liền trước pilot, cùng khung giờ và cùng cụm xưởng.
- Ngưỡng thành công: tăng >= 15% so với baseline sau 8 tuần pilot (mức 20% là stretch goal).
- Guardrail metrics: slot conflict rate <= 2%, escalation-to-human rate <= 35%, policy answer correction rate <= 3%.
- Timeframe đo lường: theo cohort tuần, review tuần 2 (early signal), tuần 4 (mid-pilot), tuần 8 (go/no-go).

### Dependencies & Constraints

- Tích hợp OpenAI API function calling + FastAPI backend.
- Cần data contract thống nhất giữa warranty/policy/booking systems.
- Cần event tracking tối thiểu: `intent_detected`, `eligibility_resolved`, `diagnosis_shown`, `booking_pending`, `booking_confirmed`, `handover_triggered`.
- Constraint pháp lý: không tư vấn tài chính/kỹ thuật vượt policy được phê duyệt.
- Constraint vận hành: phải đảm bảo TTL 5 phút cho `PENDING` để tránh double-booking.
- Constraint pilot: rollout theo 2 pha (pha 1: read/assist, pha 2: booking automation) để giảm rủi ro hệ thống.

---

## 3. Hypothesis Table

### Hypothesis 1 (cho tính năng In-Scope #1: tra cứu bảo hành)

> "Chúng tôi tin rằng tra cứu bảo hành xe + pin theo ID ngay trong chat sẽ giúp chủ xe giảm thời gian xác định quyền lợi.
> Chúng tôi sẽ biết mình đúng khi thấy median time-to-eligibility <= 60 giây cho >= 75% phiên hợp lệ trong 4 tuần."

Riskiest assumption: user cung cấp đúng ID hoặc hệ thống có thể map ID sai định dạng về hồ sơ đúng.
Cách test cheapest: pilot 100 phiên đầu, đo first-attempt match rate; nếu < 85% thì thêm bước xác minh ID trước khi truy vấn.

### Hypothesis 2 (cho tính năng In-Scope #2: chẩn đoán telemetry + policy)

> "Chúng tôi tin rằng chẩn đoán telemetry sơ bộ kèm policy gợi ý hành động sẽ giúp user ra quyết định rõ ràng hơn.
> Chúng tôi sẽ biết mình đúng khi thấy >= 60% phiên có warning code chuyển sang hành động rõ ràng ('Đặt lịch ngay' hoặc 'Theo dõi theo hướng dẫn') trong 6 tuần."

Riskiest assumption: ruleset chẩn đoán đủ chính xác cho nhóm lỗi phổ biến chiếm phần lớn lưu lượng.
Cách test cheapest: shadow mode trên 200 case lịch sử; mục tiêu agreement >= 85% với kết luận agent ở nhóm lỗi top-volume.

### Hypothesis 3 (cho tính năng In-Scope #3: tìm xưởng + đặt lịch)

> "Chúng tôi tin rằng luồng tìm xưởng + giữ slot + xác nhận trong một phiên sẽ giúp tăng conversion booking confirmed.
> Chúng tôi sẽ biết mình đúng khi thấy `CONFIRMED / booking-intent sessions` tăng >= 15% và tỷ lệ rời phiên giảm >= 10% trong 8 tuần."

Riskiest assumption: slot inventory đủ chuẩn near-real-time để AI không tạo kỳ vọng sai cho user.
Cách test cheapest: rollout 1-2 cụm xưởng, đo slot conflict rate, pending-timeout rate, và abandonment trước/sau.

---

## 4. PMF Scorecard

**Aha Moment:**

> User nhận được kết quả "đã xác nhận lịch hẹn" trong cùng phiên mà không cần gọi thêm hotline.

**Actionable Metric:**

> One-session Resolution to Confirmed Booking Rate = `% phiên có ý định bảo dưỡng/sửa chữa đạt trạng thái CONFIRMED trong cùng phiên`.

**PMF Method:**

> Aha Moment tracking + Retention Curve (đối với user quay lại bảo dưỡng định kỳ).
> Ngưỡng thành công: >= 30% booking-intent sessions đạt Aha Moment trong 30 ngày đầu pilot; tuần 4 retention của nhóm đã đạt Aha Moment cao hơn ít nhất 10 điểm % so với nhóm chưa đạt.

**Vanity Metrics tôi sẽ không dùng:**

- Tổng số tin nhắn chat.
- Số lượt truy cập web chat.
- Số lượt click nút "Tìm xưởng" không dẫn đến confirmed.

---

## 5. AI Critique Log

**Điểm AI chỉ ra:**

1. In-Scope ban đầu quá rộng (thêm loyalty/reminder) - Action: Accept - Lý do: không cần để test core giá trị trong pilot.
2. Fallback trigger mơ hồ chỉ viết "khi AI không tự tin" - Action: Accept - Lý do: đã bổ sung ngưỡng confidence, mismatch data, và out-of-scope triggers cụ thể.
3. Metric "tổng booking tạo mới" dễ bị inflation - Action: Accept - Lý do: chuyển metric chính sang `% confirmed trên booking-intent sessions` và thêm guardrail để tránh tối ưu lệch.

**Thay đổi lớn nhất giữa Version A và Version B:**

> Cắt scope về 3 tính năng bắt buộc, hạ ngưỡng mục tiêu về mức khả thi cho pilot, và bổ sung guardrail metrics để đảm bảo tăng trưởng không đánh đổi độ an toàn vận hành.

---

## 6. Self-assessment

Mắt xích nào trong [MVP Boundary -> PRD -> Hypothesis -> PMF] bạn đang yếu nhất?

> PMF, vì chưa có dữ liệu production dài hạn để xác nhận retention flattening và Sean Ellis threshold.

Open questions bạn muốn giải đáp tiếp:

1. Ngưỡng confidence tối ưu cho fallback để cân bằng giữa tự động hóa và an toàn nghiệp vụ là bao nhiêu?
2. Event instrumentation nào giúp tìm được Aha Moment nhanh nhất mà không tăng nhiều chi phí tracking?
3. Trong 3 In-Scope tính năng, thứ tự rollout nào tối ưu nhất để cải thiện conversion sau 2 tuần đầu?
