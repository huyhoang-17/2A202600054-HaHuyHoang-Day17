# Day 17 Submission
**Student:** Hà Huy Hoàng
**Date:** 24/04/2026
**Product idea:** AI IELTS Writing Coach — ứng dụng AI cung cấp feedback theo 4 tiêu chí IELTS cho bài Task 2 trong 60 giây, giúp sinh viên Việt Nam cải thiện band score mà không cần gia sư.

---

## 1. MVP Boundary Sheet

**Riskiest Assumption:**
> Sinh viên sẽ đọc và thay đổi cách viết dựa trên AI feedback — không chỉ submit để nhìn điểm rồi đóng app.

**In-Scope** (tối đa 3):
- [x] Submit bài Task 2 → nhận feedback theo 4 tiêu chí IELTS (Task Achievement, Coherence & Cohesion, Lexical Resource, Grammatical Range & Accuracy) kèm ví dụ trích dẫn trực tiếp từ bài trong vòng 60 giây — test giả định: sinh viên có đọc và hiểu feedback cụ thể không
- [x] Lịch sử bài nộp 30 ngày kèm band score ước tính từng tiêu chí dưới dạng line chart — test giả định: sinh viên có quay lại luyện đủ nhiều lần để tạo thói quen không

**Out-of-Scope:**
- Luyện IELTS Speaking — lý do bỏ: cần real-time voice processing, tăng technical complexity gấp 3x, không test được giả định cốt lõi
- Flashcard từ vựng tích hợp — lý do bỏ: add-on tốt nhưng không thiết yếu để test feedback loop
- Model essay gợi ý cho từng đề — lý do bỏ: rủi ro cao (sinh viên copy thay vì học), không cần thiết cho core hypothesis
- Mock test IELTS đầy đủ 4 kỹ năng — lý do bỏ: quá lớn cho MVP, sai focus của giai đoạn này

**Non-Goals:**
- Thay thế hoàn toàn gia sư IELTS — sản phẩm là coach hỗ trợ, không phải replacement
- Cam kết tương quan 1:1 với band score IELTS chính thức
- Chấm bài IELTS Task 1 (Academic/General Training) trong giai đoạn này

---

## 2. PRD Skeleton

### Problem Statement
> Sinh viên đại học Việt Nam chuẩn bị IELTS viết 2-3 bài Task 2 mỗi tuần nhưng không nhận được feedback cụ thể — vì gia sư cá nhân quá đắt (300–500k VND/buổi) và các công cụ như Grammarly chỉ sửa ngữ pháp bề mặt — khiến họ lặp lại cùng một lỗi trong nhiều tháng và band score không cải thiện.

### Target User
> **Nguyễn Thị Lan**, 21 tuổi, sinh viên năm 3 Đại học Kinh tế TP.HCM. Cần đạt IELTS 6.5 để tốt nghiệp và xin việc trong 8 tháng tới. Budget học: 200–300k VND/tháng. Đang tự ôn qua YouTube và sách Cambridge IELTS. Viết bài đều đặn nhưng không biết mình đang sai ở đâu vì không có người feedback. Dùng smartphone là chính, thỉnh thoảng dùng laptop.

### User Stories

**Story 1:**
> As a university student preparing for IELTS, I want to receive feedback on my Task 2 essay broken down by the 4 official IELTS Writing criteria with direct quotes from my text within 60 seconds of submission, so that I can identify exactly which skill is holding my band score back and practice it deliberately.

**Story 2:**
> As a student who has been using the app for 2 weeks, I want to see a chart of my estimated band score per criterion across my last 10 essays, so that I can confirm I am actually improving and decide whether to shift my study focus.

### AI-Specific

**Model Selection:**
- Model: Claude Haiku 4.5 (primary) / Claude Sonnet 4.6 (escalation)
- Lý do chọn: IELTS Task 2 feedback cần structured output nhất quán theo 4 tiêu chí với latency thấp. Haiku đủ capable cho task này với latency < 10 giây và cost ~$0.003/essay — phù hợp với pricing model 99k VND/tháng (50 bài). Escalate lên Sonnet khi bài có độ phức tạp cao hoặc Haiku confidence thấp.
- Trade-offs chấp nhận: Haiku đôi khi thiếu depth trong feedback Lexical Resource so với Sonnet — chấp nhận vì cost savings giúp giữ giá thấp cho sinh viên.
- Trade-offs không chấp nhận: Score inconsistency — nếu cùng một bài nộp 2 lần cho điểm khác nhau > 0.5 band, user mất tin tưởng hoàn toàn. Bắt buộc dùng `temperature = 0` và strict structured output schema.

**Data Requirements:**
- Nguồn: (1) Seed corpus: 500 sample essays có band score từ Cambridge IELTS 9–18 (licensed) và British Council public samples; (2) Runtime data: student submissions (ẩn danh, opt-in)
- Owner: Product team sở hữu seed corpus; student owns their own submissions và có quyền export/delete bất cứ lúc nào
- Update frequency: Seed corpus cập nhật hàng quý khi có Cambridge IELTS bộ mới; prompt engineering review hàng tháng
- Rủi ro về data quality: AI score có thể drift nếu prompt thay đổi giữa các version — cần versioning prompt và A/B test trước mọi deploy

**Fallback UX:**
- Chiến lược: Human-in-the-loop
- Trigger: Khi AI phát hiện bất kỳ điều kiện sau: (1) essay dưới 120 từ, (2) ngôn ngữ không phải tiếng Anh chiếm > 20% nội dung, (3) nội dung trùng > 70% với known sample essays trong database, (4) `confidence_per_criterion` của bất kỳ tiêu chí nào < 0.70 trong structured output
- Hành động: Hiển thị banner "Bài viết này đang được xem xét thêm bởi team. Bạn sẽ nhận feedback chi tiết trong vòng 24 giờ." — đồng thời push bài vào human review queue qua Slack webhook
- User options: (a) Chờ feedback từ human reviewer; (b) Chỉnh sửa và nộp lại bài ngay lập tức; (c) Xem lại feedback các bài cũ trong lịch sử trong lúc chờ

### Success Metrics
- Primary metric: % user nộp bài thứ 5 trong vòng 30 ngày kể từ ngày activated (habit formation proxy)
- Ngưỡng thành công: ≥ 35% users đạt milestone bài thứ 5 trong D30
- Timeframe đo lường: Đo cohort D30 sau 6 tuần từ ngày launch, cần tối thiểu 100 activated users

### Dependencies & Constraints
- Anthropic API (Claude Haiku 4.5 / Sonnet 4.6) — cần rate limit đủ cho burst traffic 19:00–23:00, dự kiến 500 essay/giờ peak
- Cambridge IELTS content licensing — cần license để dùng sample essays làm few-shot examples trong prompt
- Mobile-first constraint: 70% user dùng smartphone → phải optimize text input trên mobile keyboard, tối thiểu 250 từ có thể nhập thoải mái
- Budget constraint: Bootstrap, không có external funding — infrastructure cost phải < $200/tháng ở 1,000 active users

---

## 3. Hypothesis Table

### Hypothesis 1 (cho tính năng In-Scope #1: Real-time criterion feedback)
> "Chúng tôi tin rằng việc cung cấp feedback IELTS chia theo 4 tiêu chí cụ thể kèm ví dụ trích dẫn trực tiếp từ bài của sinh viên sẽ giúp sinh viên ôn IELTS giảm tỷ lệ lặp lại cùng loại lỗi xuống dưới 40% sau 5 bài luyện liên tiếp.
> Chúng tôi sẽ biết mình đúng khi thấy sub-criterion improvement rate (tỷ lệ tiêu chí có điểm tăng từ bài 1 → bài 5) đạt ≥ 60% ở ít nhất 60% users trong cohort đầu tiên trong vòng 6 tuần."

Riskiest assumption: Sinh viên thực sự đọc và apply feedback vào bài viết tiếp theo — không chỉ nhìn điểm rồi tắt app
Cách test cheapest: Recruit 15 sinh viên, cho dùng thử 2 tuần. Sau bài thứ 3, interview 5 người: "Bạn có thể nói một thứ cụ thể bạn đã cố gắng thay đổi trong bài gần nhất so với bài trước không?" — nếu < 3/5 trả lời được cụ thể, assumption sai, cần rethink feedback UX.

### Hypothesis 2 (cho tính năng In-Scope #2: Progress tracking)
> "Chúng tôi tin rằng việc hiển thị biểu đồ tiến độ band score theo từng tiêu chí sẽ giúp sinh viên duy trì lịch luyện viết đều đặn (ít nhất 2 bài/tuần) trong suốt 30 ngày đầu.
> Chúng tôi sẽ biết mình đúng khi thấy D30 retention của nhóm có progress chart ≥ 40% so với ≤ 25% ở nhóm không có feature này trong A/B test với tối thiểu 60 users mỗi nhóm."

Riskiest assumption: Progress tracking tạo động lực thực sự — không phải chỉ là tính năng "trông hay" nhưng không ảnh hưởng hành vi
Cách test cheapest: Landing page A/B test — variant A: "Nhận feedback ngay" vs variant B: "Nhận feedback + theo dõi tiến độ band score". Đo waitlist conversion rate. Nếu variant B không cao hơn ≥ 20%, feature này không đủ compelling để ở trong MVP.

---

## 4. PMF Scorecard

**Aha Moment:**
> Khoảnh khắc sinh viên submit bài thứ 3, nhìn vào biểu đồ và thấy Lexical Resource tăng từ 5.0 → 5.5, kèm AI note: *"Bài này bạn đã dùng đúng 4 academic collocations mới (evidently, in contrast, significantly, attributed to) — đây là cải thiện rõ ràng so với 2 bài trước."* → Họ screenshot và gửi cho bạn bè cùng ôn.

**Actionable Metric:**
> **"5th Essay Rate"** — tỷ lệ user nộp bài viết thứ 5 trong vòng 30 ngày kể từ ngày activated
> Cách đo: event tracking `essay_submitted` với điều kiện `user_essay_count = 5` trong time window `activation_date + 30 days`, chỉ tính users không nhận push notification trong 48h trước đó (organic return)

**PMF Method:**
> Retention Curve — weekly cohort retention sau D7, D14, D30
> Ngưỡng thành công: D30 retention > 30% (B2C learning app benchmark; Duolingo đạt ~40% ở mature cohorts)

**Vanity Metrics tôi sẽ không dùng:**
- Tổng số bài essay đã được chấm (bị inflate bởi 1 user spam nộp nhiều lần)
- Tổng lượt đăng ký (không phản ánh ai thực sự dùng sản phẩm)
- Average AI feedback rating (users thường rate 5 sao hoặc 1 sao — ít signal thực sự)

---

## 5. AI Critique Log

**Điểm AI chỉ ra:**

1. **[SCOPE CREEP] Progress tracking trong In-Scope là nice-to-have** — Action: **Partial** — Lý do: AI đúng rằng core hypothesis là về feedback quality, không phải tracking. Tuy nhiên progress chart là điều kiện kỹ thuật để đo Hypothesis 2 (D30 retention). Giữ lại nhưng thu nhỏ: chỉ cần line chart đơn giản, bỏ filter/export.

2. **[AI FALLBACK HOLE] Trigger "AI confidence thấp" chưa được định nghĩa bằng số cụ thể** — Action: **Accept** — Lý do: Đúng hoàn toàn. Đã update: dùng `confidence_per_criterion: [0.0–1.0]` trong structured output schema, trigger human review khi bất kỳ tiêu chí nào < 0.70.

3. **[VANITY METRIC TRAP] "5th Essay Rate" có thể bị inflate bởi push notification** — Action: **Partial** — Lý do: Valid. Đã bổ sung điều kiện "organic return" (không nhận notification trong 48h trước). Thêm metric phụ: tỷ lệ session tự nguyện (no-notification) trong D14.

4. **[HYPOTHESIS WEAKNESS] Error repeat rate trong Hypothesis 1 khó đo tự động một cách đáng tin cậy** — Action: **Accept** — Lý do: "Error pattern matching" cần NLP tagger riêng — quá phức tạp cho MVP. Đã thay bằng sub-criterion improvement rate đo trực tiếp từ AI scoring output mỗi bài.

**Thay đổi lớn nhất giữa Version A và Version B:**
> Hypothesis 1 metric thay đổi từ "error repeat rate" (khó đo, cần NLP tagger) sang "sub-criterion improvement rate" (đo được ngay từ scoring output). Fallback UX trigger được cụ thể hóa từ "confidence thấp" sang threshold số `< 0.70` trên structured output field.

---

## 6. Self-assessment

Mắt xích nào trong [MVP Boundary → PRD → Hypothesis → PMF] bạn đang yếu nhất?
> **Hypothesis** — Cả 2 hypothesis đều phụ thuộc vào AI scoring đủ nhất quán để làm baseline so sánh giữa các bài. Nếu score bài 1 và bài 5 của cùng 1 sinh viên chênh lệch vì prompt drift chứ không phải vì sinh viên giỏi lên, toàn bộ measurement framework sẽ sai. Hiện chưa có kế hoạch rõ ràng để validate AI scoring consistency trước launch.

Open questions bạn muốn giải đáp tiếp:
1. Làm thế nào để validate rằng AI IELTS scoring đủ nhất quán so với human examiner trước khi launch — mà không cần thuê 10 IELTS examiner chấm lại toàn bộ test set?
2. Mô hình pricing nào có activation rate cao hơn với sinh viên Việt Nam: subscription (99k/tháng cho 50 bài) hay pay-per-essay (3k/bài)?
