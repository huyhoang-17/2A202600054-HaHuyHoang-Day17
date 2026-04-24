# Day 17 Submission
**Student:** Hà Huy Hoàng
**Date:** 24/04/2026
**Product idea:** AI IELTS Writing Coach — ứng dụng AI cung cấp feedback theo 4 tiêu chí IELTS cho bài Task 2 trong 60 giây, giúp sinh viên Việt Nam cải thiện band score mà không cần gia sư.

---

## 1. MVP Boundary Sheet

**Riskiest Assumption:**
> Sinh viên sẽ đọc và thay đổi cách viết dựa trên AI feedback — không chỉ submit để nhìn điểm rồi đóng app.

**In-Scope** (tối đa 3):
- [x] Submit bài Task 2 → nhận feedback theo 4 tiêu chí IELTS (Task Achievement, Coherence & Cohesion, Lexical Resource, Grammatical Range & Accuracy) kèm ví dụ trích dẫn trực tiếp từ bài trong vòng 60 giây — **tại sao không thể cắt:** Nếu bỏ criterion breakdown và trích dẫn trực tiếp, feedback trở thành "score tổng" — không khác Grammarly, không test được giả định cốt lõi rằng sinh viên học được gì cụ thể để thay đổi bài tiếp theo.
- [x] Lịch sử bài nộp 30 ngày kèm band score ước tính từng tiêu chí dưới dạng line chart đơn giản — **tại sao không thể cắt:** Không có feature này thì không đo được Hypothesis 2 (D30 retention), và sinh viên không có visual anchor để thấy tiến độ — habit loop bị đứt sau bài thứ 2-3.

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
> **Nguyễn Thị Lan**, 21 tuổi, sinh viên năm 3 đại học Kinh tế TP.HCM. Cần đạt IELTS 6.5 để tốt nghiệp và xin việc trong 8 tháng tới. Budget học: 200–300k VND/tháng. Đang tự ôn qua YouTube và sách Cambridge IELTS. Viết bài đều đặn nhưng không biết mình đang sai ở đâu vì không có người feedback. Dùng smartphone là chính, thỉnh thoảng dùng laptop.

### User Stories

**Story 1:**
> As a university student preparing for IELTS, I want to receive feedback on my Task 2 essay broken down by the 4 official IELTS Writing criteria with direct quotes from my text within 60 seconds of submission, so that I can identify exactly which skill is holding my band score back and practice it deliberately in my next essay.

**Story 2:**
> As a student who has been using the app for 2 weeks, I want to see a chart of my estimated band score per criterion across my last 10 essays, so that I can confirm I am actually improving and decide whether to shift my study focus — without needing to re-read every old feedback manually.

### AI-Specific

**Model Selection:**
- Model: Claude Haiku 4.5 (primary) / Claude Sonnet 4.6 (escalation)
- Lý do chọn: IELTS Task 2 feedback cần structured output nhất quán theo 4 tiêu chí với latency thấp. Haiku đủ capable cho task này với latency < 10 giây và cost ~$0.003/essay — phù hợp với pricing model 99k VND/tháng (50 bài). Escalate lên Sonnet khi bài có độ phức tạp cao hoặc Haiku confidence thấp.
- Trade-offs chấp nhận: Haiku đôi khi thiếu depth trong feedback Lexical Resource so với Sonnet — chấp nhận vì cost savings giúp giữ giá thấp cho sinh viên.
- Trade-offs không chấp nhận: Score inconsistency — nếu cùng một bài nộp 2 lần cho điểm khác nhau > 0.5 band, user mất tin tưởng hoàn toàn. Bắt buộc dùng `temperature = 0` và strict structured output schema với field `estimated_band` (float, 1 decimal) per criterion.

**Data Requirements:**
- Nguồn: (1) Seed corpus: 500 sample essays có band score từ Cambridge IELTS 9–18 (licensed) và British Council public samples; (2) Runtime data: student submissions (ẩn danh, opt-in)
- Owner: Product team sở hữu seed corpus; student owns their own submissions và có quyền export/delete bất cứ lúc nào
- Update frequency: Seed corpus cập nhật hàng quý khi có Cambridge IELTS bộ mới; prompt engineering review hàng tháng
- Rủi ro về data quality: AI score có thể drift nếu prompt thay đổi giữa các version — cần versioning prompt và A/B test trước mỗi deploy
- Quality control: Hàng tháng chạy "golden set" gồm 20 essays có human-graded band score (từ Cambridge IELTS Band Descriptors) qua prompt hiện tại. Nếu mean absolute deviation > 0.5 band trên bất kỳ criterion nào → đóng băng deploy mới và trigger prompt review trước khi tiếp tục.

**Fallback UX:**
- **Layer 0 — Expectation Management (baseline, luôn hiển thị):** Tất cả màn hình feedback đều có disclaimer cố định: *"Band score AI ước tính ±0.5 band — không tương đương điểm thi chính thức IELTS."* Giúp set đúng kỳ vọng từ giây đầu tiên, không phụ thuộc vào confidence score.
- **Layer 1 — Human-in-the-loop (triggered):**
  - Trigger: Khi AI phát hiện bất kỳ điều kiện sau: (1) essay dưới 120 từ, (2) ngôn ngữ không phải tiếng Anh chiếm > 20% nội dung, (3) nội dung trùng > 70% với known sample essays trong database, (4) `confidence_per_criterion` của bất kỳ tiêu chí nào < 0.70 trong structured output
  - Hành động: Hiển thị banner *"Bài viết này đang được xem xét thêm bởi team. Bạn sẽ nhận feedback chi tiết trong vòng 24 giờ."* — đồng thời push bài vào human review queue qua Slack webhook
  - User options: (a) Chờ feedback từ human reviewer; (b) Chỉnh sửa và nộp lại bài ngay lập tức; (c) Xem lại feedback các bài cũ trong lịch sử trong lúc chờ

### Success Metrics
- Primary metric: % user nộp bài viết thứ 5 trong vòng 30 ngày kể từ ngày activated (habit formation proxy)
- Ngưỡng thành công: ≥ 35% users đạt milestone bài thứ 5 trong D30
- Timeframe đo lường: Đo cohort D30 sau 6 tuần từ ngày launch, cần tối thiểu 100 activated users; thêm interim metric tuần 2: tỷ lệ session tự nguyện (no-notification) trong D14 ≥ 50%

### Dependencies & Constraints
- Anthropic API (Claude Haiku 4.5 / Sonnet 4.6) — cần rate limit đủ cho burst traffic 19:00–23:00, dự kiến 500 essay/giờ peak; set budget alert $150/tháng và test fallback với Haiku-only nếu Sonnet cost tăng đột ngột
- Cambridge IELTS content licensing — cần license để dùng sample essays làm few-shot examples trong prompt; nếu licensing không thành: fallback sang British Council public materials + student-submitted essays với consent
- Mobile-first constraint: 70% user dùng smartphone — phải optimize text input trên mobile keyboard, tối thiểu 250 từ có thể nhập thoải mái
- Budget constraint: Bootstrap, không có external funding — infrastructure cost phải < $200/tháng ở 1,000 active users

---

## 3. Hypothesis Table

### Hypothesis 1 (cho tính năng In-Scope #1: Real-time criterion feedback)
> "Chúng tôi tin rằng việc cung cấp feedback IELTS chia theo 4 tiêu chí cụ thể kèm ví dụ trích dẫn trực tiếp từ bài của sinh viên sẽ giúp sinh viên ôn IELTS giảm tỷ lệ lặp lại cùng loại lỗi, đo bằng sub-criterion improvement rate (tỷ lệ tiêu chí có điểm tăng từ bài 1 → bài 5) đạt ≥ 60% ở ít nhất 60% users trong cohort đầu tiên trong vòng 6 tuần kể từ ngày activation."

Riskiest assumption: Sinh viên thực sự đọc và apply feedback vào bài viết tiếp theo — không chỉ nhìn điểm rồi tắt app
Cách test cheapest: Recruit 15 sinh viên, cho dùng thử 2 tuần. Sau bài thứ 3, interview 5 người: *"Bạn có thể nói một thứ cụ thể bạn đã cố gắng thay đổi trong bài gần nhất so với bài trước không?"* — nếu < 3/5 trả lời được cụ thể, assumption sai, cần rethink feedback UX trước khi build tiếp.
Measurement window: Tính từ bài #1 của mỗi user, so sánh criterion scores bài 1 → bài 5 (không cần bài liên tiếp, tính trong window 30 ngày).

### Hypothesis 2 (cho tính năng In-Scope #2: Progress tracking)
> "Chúng tôi tin rằng việc hiển thị biểu đồ tiến độ band score theo từng tiêu chí sẽ giúp sinh viên duy trì lịch luyện viết đều đặn (ít nhất 2 bài/tuần) trong suốt 30 ngày đầu, đo bằng D30 retention của nhóm có progress chart ≥ 40% so với ≤ 25% ở nhóm không có feature này trong A/B test với tối thiểu 60 users mỗi nhóm."

Riskiest assumption: Progress tracking tạo động lực thực sự — không phải chỉ là tính năng "trông hay" nhưng không ảnh hưởng hành vi
Cách test cheapest: Landing page A/B test — variant A: "Nhận feedback ngay" vs variant B: "Nhận feedback + theo dõi tiến độ band score". Đo waitlist conversion rate. Nếu variant B không cao hơn ≥ 20%, feature này không đủ compelling để ở trong MVP. **Lưu ý cold start:** Cần ít nhất 120 users total cho A/B test in-product, dự kiến đạt sau 6–8 tuần launch — landing page conversion test là interim proxy trong giai đoạn này.

---

## 4. PMF Scorecard

**Aha Moment:**
> Khoảnh khắc sinh viên submit bài thứ 3, nhìn vào biểu đồ và thấy Lexical Resource tăng từ 5.0 → 5.5, kèm AI note: *"Bài này bạn đã dùng đúng 4 academic collocations mới (evidently, in contrast, significantly, attributed to) — đây là cải thiện rõ ràng so với 2 bài trước."* — Họ screenshot và gửi cho bạn bè cùng ôn.

**Actionable Metric:**
> **"5th Essay Rate"** — tỷ lệ user nộp bài viết thứ 5 trong vòng 30 ngày kể từ ngày activated
> Cách đo: event tracking `essay_submitted` với điều kiện `user_essay_count = 5` trong time window `activation_date + 30 days`, chỉ tính users không nhận push notification trong 48h trước đó (organic return). Secondary metric: tỷ lệ session tự nguyện (no-notification) trong D14.

**PMF Method:**
> **Primary — Retention Curve:** weekly cohort retention sau D7, D14, D30. Ngưỡng thành công: D30 retention > 30% (B2C learning app benchmark; Duolingo đạt ~40% ở mature cohorts).
>
> **Secondary — Sean Ellis Test:** Sau D30, survey users *"Bạn sẽ cảm thấy thế nào nếu không còn dùng được AI IELTS Coach nữa?"* Ngưỡng: ≥ 35% trả lời "Very disappointed" (dùng 35% thay vì 40% standard vì B2C student context có switching cost thấp hơn). Chạy lần đầu ở cohort tháng 2, sau khi có ≥ 50 active users D30.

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

5. **[COLD START GAP] Hypothesis 2 cần 120 users cho A/B test — ở giai đoạn bootstrap, có thể mất 2–3 tháng để có đủ sample** — Action: **Accept** — Lý do: Đúng, và đây là rủi ro thực. Đã thêm landing page A/B test (conversion rate giữa variant có/không có progress chart messaging) làm interim proxy trước khi đủ user in-product. Ghi rõ measurement window trong Hypothesis 2.

6. **[DEPENDENCY GAP] Không đề cập đến rủi ro Anthropic API pricing thay đổi ảnh hưởng unit economics** — Action: **Accept** — Lý do: Pricing stability là constraint thực sự ở giai đoạn bootstrap. Đã thêm vào Dependencies: set budget alert $150/tháng và test fallback với Haiku-only để có model pricing không phụ thuộc vào Sonnet availability.

**Thay đổi lớn nhất giữa Version A và Version B:**
> Ba thay đổi cốt lõi: (1) Fallback UX từ single-layer (Human-in-the-loop triggered) lên dual-layer — thêm Expectation Management baseline luôn chạy, vì rủi ro ở sản phẩm này không chỉ là "khi AI sai" mà là "user không biết AI có thể sai"; (2) Data Requirements bổ sung Quality Control plan cụ thể với golden set và threshold — vì toàn bộ measurement framework phụ thuộc vào AI scoring nhất quán; (3) Hypothesis 2 bổ sung cold start gap và interim proxy — vì đây là thực tế bootstrap mà Version A bỏ qua.

---

## 6. Self-assessment

Mắt xích nào trong [MVP Boundary → PRD → Hypothesis → PMF] bạn đang yếu nhất?
> **Hypothesis** — Cả 2 hypothesis đều phụ thuộc vào AI scoring đủ nhất quán để làm baseline so sánh giữa các bài. Nếu score bài 1 và bài 5 của cùng 1 sinh viên chênh lệch vì prompt drift chứ không phải vì sinh viên giỏi lên, toàn bộ measurement framework sẽ sai. Version B đã thêm golden set monthly check nhưng vẫn chưa có kế hoạch validate AI scoring so với human examiner trước launch. Đây là điểm mù lớn nhất còn tồn tại.

Open questions bạn muốn giải đáp tiếp:
1. Làm thế nào để validate rằng AI IELTS scoring đủ nhất quán so với human examiner trước khi launch — mà không cần thuê 10 IELTS examiner chấm lại toàn bộ test set? (Hypothesis: dùng 20-essay golden set từ Cambridge IELTS published band descriptors, đo mean absolute deviation — nhưng chưa biết threshold nào là "acceptable" trước khi đưa cho user thật.)
2. Mô hình pricing nào có activation rate cao hơn với sinh viên Việt Nam: subscription (99k/tháng cho 50 bài) hay pay-per-essay (3k/bài)? Pay-per-essay loại bỏ rào cản đăng ký nhưng có thể giảm commitment — cần A/B test sớm trước khi optimize habit loop.
