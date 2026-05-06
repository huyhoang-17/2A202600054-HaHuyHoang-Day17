# Day 17 Submission — Version A (End-of-session snapshot)
**Student:** Hà Huy Hoàng
**Date:** 24/04/2026
**Product idea:** ShopBot AI — chatbot tự động trả lời tin nhắn khách hàng trên Zalo/Facebook Messenger cho chủ shop nhỏ Việt Nam, giúp giảm tỷ lệ mất đơn do phản hồi chậm trong giờ cao điểm.

---

## 1. MVP Boundary Sheet

**Riskiest Assumption:**
> Chủ shop sẵn sàng để AI tự động trả lời khách hàng mà không xem lại từng tin nhắn — vì nếu AI trả lời sai thông tin tồn kho hoặc giá, uy tín shop bị ảnh hưởng ngay lập tức với khách hàng thật.

**In-Scope** (tối đa 3):
- [x] Auto-reply cho 3 loại câu hỏi lặp lại nhất: tồn kho ("Còn hàng không?"), giá ("Giá bao nhiêu?"), thông tin giao hàng ("Ship về [tỉnh] được không?") trên Zalo và Facebook Messenger — test giả định: chủ shop có tin tưởng để bật auto-reply và giữ nó bật không?
- [x] Dashboard tóm tắt hàng ngày: số tin AI đã xử lý tự động vs. số tin cần chủ shop can thiệp — test giả định: visibility về hiệu quả AI có tăng trust và giúp shop tiếp tục dùng sản phẩm không?

**Out-of-Scope:**
- Tích hợp Shopee/TikTok Shop — lý do bỏ: platform khác hoàn toàn, không test được core hypothesis về trust với messaging auto-reply
- AI upsell và cross-sell tự động — lý do bỏ: cần product catalog phức tạp, rủi ro AI suggest sai sản phẩm gây mất khách
- Quản lý đơn hàng end-to-end (order tracking, cập nhật trạng thái) — lý do bỏ: ngoài scope messaging assistant, cần backend tích hợp riêng
- Voice message processing — lý do bỏ: real-time audio phức tạp gấp nhiều lần text, không cần cho core hypothesis

**Non-Goals:**
- Tự động chốt đơn và xử lý thanh toán — rủi ro tài chính trực tiếp, bắt buộc human confirm trong giai đoạn này
- Thay thế chủ shop trong hội thoại với khách VIP hoặc khiếu nại/đổi trả
- Hỗ trợ ngôn ngữ ngoài tiếng Việt trong giai đoạn MVP

---

## 2. PRD Skeleton

### Problem Statement
> Chủ shop nhỏ Việt Nam kinh doanh qua Zalo/Facebook Messenger đang mất 3–4 đơn hàng mỗi tuần vì không thể phản hồi kịp trong giờ cao điểm 19:00–23:00 — mỗi tin nhắn không được trả lời trong 10 phút có xác suất 60% chuyển sang shop đối thủ phản hồi nhanh hơn.

### Target User
> **Nguyễn Thị Mai**, 32 tuổi, chủ shop thời trang nữ TP.HCM. Bán hàng qua Zalo (kênh chính) và Facebook Page. Nhận 80–120 tin nhắn/ngày, cao điểm 19:00–23:00 khi đang bận chăm con. Không có nhân viên CSKH. Không biết code nhưng thành thạo Zalo/Facebook. Mất khoảng 3 giờ/ngày chỉ để reply tin nhắn.

### User Stories

**Story 1:**
> As a solo shop owner managing 100+ daily messages on Zalo and Facebook, I want the AI to automatically answer "in stock?", "price?", and "do you ship to [province]?" questions within 30 seconds even when I am occupied, so that customers receive an immediate response and I stop losing sales to faster competitors during peak hours.

**Story 2:**
> As a shop owner in week 1 of using ShopBot, I want to see a daily summary of how many messages AI handled fully versus how many were flagged for my review, so that I can judge whether the AI is actually saving me time and decide whether to keep it running.

### AI-Specific

**Model Selection:**
- Model: Claude Haiku 4.5
- Lý do chọn: Câu hỏi lặp lại từ khách mua hàng Việt Nam ngắn, context đơn giản (< 50 tokens input). Haiku đủ capable cho task này với latency < 2 giây và cost ~$0.001/conversation — giữ COGS thấp, phù hợp pricing model cho thị trường SME Việt Nam.
- Trade-offs chấp nhận: Haiku đôi khi miss nuance trong câu hỏi ghép nhiều ý ("Còn size L màu đỏ không, giá bao nhiêu, ship Đà Nẵng được không?") — chấp nhận vì là edge case, fallback sang "nhờ chủ shop trả lời".
- Trade-offs không chấp nhận: Hallucination về tồn kho và giá. AI chỉ được trả lời từ product catalog chủ shop đã nhập — không được generate thêm thông tin sản phẩm không có trong catalog.

**Data Requirements:**
- Nguồn: (1) Product catalog: chủ shop nhập thủ công qua form đơn giản (tên sản phẩm, giá, tồn kho, tỉnh giao được); (2) Conversation history: ẩn danh, opt-in, để cải thiện intent classification
- Owner: Chủ shop sở hữu toàn bộ data sản phẩm và hội thoại của shop mình — có quyền export/delete bất cứ lúc nào
- Update frequency: Product catalog update real-time khi shop nhập; intent model review hàng tháng
- Rủi ro data quality: Chủ shop không update tồn kho kịp thời → AI trả lời "còn hàng" khi thực tế đã hết — đây là rủi ro nghiêm trọng nhất cho trust

**Fallback UX:**
- Chiến lược: Human-in-the-loop
- Trigger: (1) Intent confidence < 0.75 trong structured output, (2) Câu hỏi về khiếu nại/đổi trả, (3) Thông tin khách hỏi không có trong product catalog, (4) Khách đề cập > 3 sản phẩm cùng lúc
- Hành động: AI gửi tin nhắn "Chờ mình 1 chút, chủ shop sẽ trả lời bạn ngay nhé!" → đồng thời push notification tới chủ shop qua Zalo
- User options: (a) Reply thủ công ngay; (b) Chọn quick reply từ template gợi ý có sẵn; (c) Đánh dấu "để sau" nếu đang bận

### Success Metrics
- Primary metric: Auto-resolution rate — % hội thoại AI xử lý hoàn toàn, không cần chủ shop can thiệp
- Ngưỡng thành công: ≥ 60% auto-resolution rate trong 7 ngày đầu hoạt động
- Timeframe đo lường: Đo sau 2 tuần activation, cohort đầu tiên gồm 30 shops

### Dependencies & Constraints
- Zalo Official Account API — cần partner approval, dự kiến 4–6 tuần; backup: Facebook Messenger API ít restricted hơn
- Anthropic API Claude Haiku 4.5 — cần rate limit đủ cho burst traffic 19:00–23:00, dự kiến 200 conversations/giờ peak ở scale 100 shops
- Product catalog storage — Airtable hoặc Google Sheets free tier đủ cho giai đoạn MVP
- Budget constraint: Bootstrap — infrastructure cost < $150/tháng ở 100 active shops

---

## 3. Hypothesis Table

### Hypothesis 1 (cho tính năng In-Scope #1: Auto-reply)
> "Chúng tôi tin rằng auto-reply tức thời cho 3 loại câu hỏi lặp lại nhất sẽ giúp chủ shop nhỏ Việt Nam không còn mất đơn trong giờ cao điểm.
> Chúng tôi sẽ biết mình đúng khi thấy auto-resolution rate ≥ 60% và ≥ 70% shops trong cohort đầu xác nhận 'không còn bỏ lỡ đơn buổi tối' sau 2 tuần dùng thử."

Riskiest assumption: Chủ shop tin tưởng AI đủ để giữ auto-reply bật ngay cả sau lần đầu AI trả lời sai — không tắt tính năng vì sợ mất khách
Cách test cheapest: Concierge MVP 3 ngày — người thật đóng giả AI để reply tin nhắn cho 5 chủ shop. Đo: có shop nào tắt "AI" sau 1–2 lần trả lời sai không? Trust level survey cuối ngày 3.

### Hypothesis 2 (cho tính năng In-Scope #2: Dashboard)
> "Chúng tôi tin rằng dashboard tóm tắt hàng ngày sẽ xây dựng trust và giúp chủ shop tiếp tục dùng ShopBot trong 30 ngày.
> Chúng tôi sẽ biết mình đúng khi thấy D30 retention ≥ 40% (shop vẫn kết nối và AI vẫn đang active) trong cohort đầu tiên."

Riskiest assumption: Dashboard là lý do chủ shop giữ lại — không phải họ ở lại vì auto-reply feature hoạt động tốt
Cách test cheapest: A/B test in-product — nhóm A có dashboard, nhóm B không có — đo shop active sau D14.

---

## 4. PMF Scorecard

**Aha Moment:**
> Chủ shop thức dậy buổi sáng, mở app, thấy thông báo: *"Tối qua AI đã xử lý 23 tin nhắn — 0 tin cần bạn can thiệp. 3 khách hỏi đơn hàng đã được chuyển cho bạn."* → Họ chụp màn hình và gửi vào group các chủ shop quen biết.

**Actionable Metric:**
> **"7-day auto-resolution rate"** — tỷ lệ hội thoại được AI xử lý hoàn toàn trong rolling 7 ngày liên tiếp, không cần chủ shop can thiệp
> Cách đo: event `conversation_resolved_by_ai` / `total_conversations` per shop per day, tính rolling 7-day average; loại trừ conversations do chủ shop tự initiate

**PMF Method:**
> Retention Curve — D7, D14, D30 shop retention (vẫn kết nối và AI đang active)
> Ngưỡng thành công: D30 retention > 40% (B2B SaaS benchmark > 30%; dùng 40% vì có switching cost thực khi setup lại catalog)

**Vanity Metrics tôi sẽ không dùng:**
- Tổng số tin nhắn AI đã xử lý (inflate bởi 1–2 shops có volume rất cao)
- Tổng số shops đăng ký (không phản ánh ai thực sự dùng và tin tưởng sản phẩm)
- App rating (ít signal thực với B2B tool — chủ shop hiếm khi rate)

---

## 5. AI Critique Log

**Điểm AI chỉ ra:**

1. **[SCOPE CREEP] Dashboard trong In-Scope là nice-to-have** — Action: **Partial** — Lý do: AI đúng rằng core hypothesis là trust với auto-reply, không phải tracking. Tuy nhiên dashboard là điều kiện kỹ thuật để đo Hypothesis 2. Giữ lại nhưng thu nhỏ: chỉ cần 3 số tổng trên màn hình đầu, bỏ filter và export.

2. **[AI FALLBACK HOLE] Không có gì notify khách hàng rằng họ đang chat với AI — nếu AI sai, khách mất tin tưởng cả shop** — Action: **Accept** — Lý do: Đúng hoàn toàn. Rủi ro không chỉ là "khi AI sai" mà là "khách không biết đang nói chuyện với AI". Cần thêm Layer 0: mọi tin nhắn auto-reply đều có tag nhỏ "🤖 Trả lời tự động" — sẽ implement trong Version B.

3. **[VANITY METRIC TRAP] Auto-resolution rate có thể inflate nếu AI chỉ handle những câu hỏi dễ và bỏ qua câu khó** — Action: **Accept** — Lý do: Valid. Cần đo song song "coverage" (% conversations AI attempted) và "precision" (% AI-handled conversations không bị chủ shop phải correct lại) — đã bổ sung vào Success Metrics trong Version B.

4. **[HYPOTHESIS WEAKNESS] Hypothesis 2 dùng A/B test nhưng không có kế hoạch reach đủ sample size** — Action: **Accept** — Lý do: Ở giai đoạn bootstrap 30 shops, split 15/15 quá nhỏ để đạt statistical significance. Cần interim proxy — sẽ dùng Concierge MVP tracking thay thế trong giai đoạn đầu.

**Thay đổi lớn nhất giữa Version A và Version B:**
> Fallback UX từ single-layer (Human-in-the-loop) lên dual-layer — thêm Layer 0 Expectation Management luôn chạy, vì rủi ro lớn nhất ở ShopBot không phải là "AI trả lời sai" mà là "khách hàng không biết đang nói chuyện với AI và mất tin tưởng vào chủ shop".

---

## 6. Self-assessment

Mắt xích nào trong [MVP Boundary → PRD → Hypothesis → PMF] bạn đang yếu nhất?
> **Hypothesis** — Cả 2 hypothesis đều phụ thuộc vào việc có đủ shops trong cohort đầu tiên để đo. Ở quy mô 30 shops, mọi số liệu đều quá nhỏ để kết luận. Chưa có kế hoạch rõ ràng để recruit đủ shops trước khi chạy measurement.

Open questions bạn muốn giải đáp tiếp:
1. Zalo Official Account API có cho phép third-party gửi tin nhắn tự động không bị rate limit không, hay cần partner tier riêng mà SME không đủ điều kiện đăng ký?
2. Pricing model nào align tốt hơn với value chủ shop nhận được: subscription flat fee (199k/tháng) hay tiền theo số tin nhắn AI xử lý thành công (1k/conversation handled)?
