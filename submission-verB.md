# Day 17 Submission — Version B (BTVN)
**Student:** Hà Huy Hoàng
**Date:** 24/04/2026
**Product idea:** ShopBot AI — chatbot tự động trả lời tin nhắn khách hàng trên Zalo/Facebook Messenger cho chủ shop nhỏ Việt Nam, giúp giảm tỷ lệ mất đơn do phản hồi chậm trong giờ cao điểm.

---

## 1. MVP Boundary Sheet

**Riskiest Assumption:**
> Chủ shop sẵn sàng để AI tự động trả lời khách hàng mà không xem lại từng tin nhắn — vì nếu AI trả lời sai thông tin tồn kho hoặc giá, uy tín shop bị ảnh hưởng ngay lập tức với khách hàng thật.

**In-Scope** (tối đa 3):
- [x] Auto-reply cho 3 loại câu hỏi lặp lại nhất: tồn kho ("Còn hàng không?"), giá ("Giá bao nhiêu?"), thông tin giao hàng ("Ship về [tỉnh] được không?") trên Zalo và Facebook Messenger — **tại sao không thể cắt:** Nếu bỏ auto-reply, sản phẩm trở thành notification tool thông thường — không giải quyết vấn đề mất đơn do phản hồi chậm, không test được core assumption về trust với AI messaging.
- [x] Dashboard tóm tắt hàng ngày: số tin AI đã xử lý tự động vs. số tin cần chủ shop can thiệp, kèm danh sách "hội thoại bị bỏ lỡ" (AI không đủ tự tin, đang chờ shop reply) — **tại sao không thể cắt:** Không có dashboard, chủ shop không có visibility về AI đang làm gì — trust không được xây dựng và không đo được Hypothesis 2. Đây là điều kiện kỹ thuật tối thiểu để vòng lặp "AI xử lý → shop thấy kết quả → shop tin tưởng thêm" hoạt động.

**Out-of-Scope:**
- Tích hợp Shopee/TikTok Shop — lý do bỏ: platform khác hoàn toàn, không test được core hypothesis về trust với messaging auto-reply; đây là tính năng mọi người trong team đang rất muốn làm
- AI upsell và cross-sell tự động — lý do bỏ: cần product catalog phức tạp và recommendation logic, rủi ro AI suggest sai sản phẩm gây mất khách; không cần thiết để test core hypothesis
- Quản lý đơn hàng end-to-end (order tracking, cập nhật trạng thái giao hàng) — lý do bỏ: ngoài scope messaging assistant, cần backend tích hợp riêng với đơn vị vận chuyển
- Voice message processing (tin nhắn âm thanh) — lý do bỏ: real-time audio transcription phức tạp gấp nhiều lần text, không cần cho core hypothesis về auto-reply văn bản

**Non-Goals:**
- Tự động chốt đơn và xử lý thanh toán — rủi ro tài chính trực tiếp, bắt buộc human confirm trong toàn bộ giai đoạn MVP
- Thay thế chủ shop trong hội thoại với khách VIP, khách khiếu nại, hoặc đơn hàng giá trị cao
- Hỗ trợ ngôn ngữ ngoài tiếng Việt — target user và khách hàng của họ 100% tiếng Việt trong giai đoạn này

---

## 2. PRD Skeleton

### Problem Statement
> Chủ shop nhỏ Việt Nam kinh doanh qua Zalo/Facebook Messenger đang mất 3–4 đơn hàng mỗi tuần vì không thể phản hồi kịp trong giờ cao điểm 19:00–23:00 — mỗi tin nhắn không được trả lời trong 10 phút có xác suất 60% chuyển sang shop đối thủ phản hồi nhanh hơn, tương đương 600k–1.2 triệu VND doanh thu bị mất mỗi tháng với một shop trung bình.

### Target User
> **Nguyễn Thị Mai**, 32 tuổi, chủ shop thời trang nữ TP.HCM. Bán hàng qua Zalo (kênh chính, ~70% doanh thu) và Facebook Page (~30%). Nhận 80–120 tin nhắn/ngày, cao điểm 19:00–23:00 khi đang bận chăm con và nấu ăn. Không có nhân viên CSKH. Dùng smartphone là chính. Không biết code nhưng thành thạo Zalo/Facebook ở mức business user. Mất khoảng 3 giờ/ngày chỉ để reply tin nhắn — phần lớn là các câu hỏi lặp đi lặp lại.

### User Stories

**Story 1:**
> As a solo shop owner managing 100+ daily messages on Zalo and Facebook, I want the AI to automatically answer "in stock?", "price?", and "do you ship to [province]?" questions within 30 seconds even when I am occupied with family, so that customers receive an immediate response and I stop losing 3–4 sales per week to faster-responding competitors during the 7PM–11PM peak window.

**Story 2:**
> As a shop owner who has been using ShopBot for 1 week, I want to see a daily summary showing exactly how many messages AI handled fully, how many were flagged for my review, and which conversations are still waiting for my reply, so that I can judge whether the AI is trustworthy enough to leave running overnight without checking it manually.

### AI-Specific

**Model Selection:**
- Model: Claude Haiku 4.5 (primary) / Claude Haiku 4.5 with tighter system prompt (fallback nếu Sonnet cost tăng)
- Lý do chọn: Câu hỏi lặp lại từ khách mua hàng Việt Nam ngắn, context đơn giản (< 50 tokens input thực tế sau khi chuẩn hóa). Haiku đủ capable cho task intent classification + catalog lookup + reply generation với latency < 2 giây và cost ~$0.001/conversation. Không cần model lớn hơn vì không có multi-step reasoning.
- Trade-offs chấp nhận: Haiku đôi khi miss nuance trong câu hỏi ghép nhiều ý ("Còn size L màu đỏ không, giá bao nhiêu, ship Đà Nẵng được không?") — chấp nhận vì là edge case, fallback sang "nhờ chủ shop trả lời" theo đúng Fallback UX Layer 1.
- Trade-offs không chấp nhận: Hallucination về tồn kho, giá, hoặc thông tin giao hàng. AI chỉ được trả lời từ product catalog chủ shop đã nhập — không được generate thêm thông tin sản phẩm không có trong catalog. Đây là hard constraint vì sai thông tin = mất trust ngay lập tức.

**Data Requirements:**
- Nguồn: (1) Product catalog: chủ shop nhập thủ công qua form đơn giản (tên sản phẩm, giá, tồn kho từng size/màu, tỉnh thành giao được); (2) Conversation history: ẩn danh, opt-in consent, để cải thiện intent classification — không dùng cho training LLM, chỉ dùng để fine-tune intent classifier
- Owner: Chủ shop sở hữu toàn bộ data sản phẩm và hội thoại của shop mình — có quyền export CSV và delete bất cứ lúc nào; ShopBot không được bán data này cho bên thứ ba
- Update frequency: Product catalog update real-time khi shop nhập qua form; intent classifier fine-tune hàng tháng sau khi tích lũy đủ 10,000 conversations mới
- Rủi ro data quality: Chủ shop không update tồn kho kịp thời → AI trả lời "còn hàng" khi thực tế đã hết — đây là rủi ro nghiêm trọng nhất cho trust. Đây không phải lỗi AI mà là lỗi data freshness.
- Quality control: Hàng tuần chạy "golden set" gồm 20 conversations đã được chủ shop xác nhận "AI trả lời đúng" và 10 conversations AI sai (từ human review queue). Nếu precision trên golden set giảm > 5% so với tuần trước → đóng băng deploy mới và trigger review trước khi tiếp tục.

**Fallback UX:**
- **Layer 0 — Expectation Management (baseline, luôn hiển thị):** Mọi tin nhắn auto-reply đều được gắn tag nhỏ ở cuối: *"🤖 Trả lời tự động — Chủ shop sẽ xác nhận đơn hàng."* Hiển thị cho khách hàng thấy ngay từ tin nhắn đầu tiên. Giải quyết rủi ro "khách không biết đang chat với AI và mất tin tưởng vào shop" — rủi ro này tồn tại độc lập với việc AI đúng hay sai.

- **Layer 1 — Human-in-the-loop (triggered):**
  - Trigger: Khi AI phát hiện bất kỳ điều kiện sau trong structured output: (1) `intent_confidence < 0.75` trên bất kỳ intent nào, (2) intent classifier trả về label `complaint` hoặc `return_request`, (3) Thông tin khách hỏi không có trong product catalog (field `catalog_match = false`), (4) Khách đề cập > 3 sản phẩm riêng biệt trong cùng 1 tin nhắn
  - Hành động: AI gửi tin nhắn đến khách *"Chờ mình 1 chút, chủ shop sẽ trả lời bạn ngay nhé! 🙏"* → đồng thời push notification tới chủ shop qua Zalo kèm nội dung tin nhắn gốc và lý do AI không tự xử lý
  - User (chủ shop) options: (a) Reply thủ công ngay; (b) Chọn quick reply từ template gợi ý dựa trên context; (c) Đánh dấu "để sau" nếu đang bận — AI sẽ gửi reminder sau 15 phút

### Success Metrics
- Primary metric: Auto-resolution rate — % hội thoại AI xử lý hoàn toàn, không cần chủ shop can thiệp
- Ngưỡng thành công: ≥ 60% auto-resolution rate trong rolling 7 ngày đầu hoạt động
- Secondary metric: Precision — % AI-handled conversations không bị chủ shop phải correct lại sau khi xem dashboard (đo trust quality, không chỉ quantity)
- Timeframe đo lường: Đo sau 2 tuần activation, cohort đầu tiên gồm 30 shops; interim check sau D7

### Dependencies & Constraints
- Zalo Official Account API — cần partner approval, dự kiến 4–6 tuần; **rủi ro thực**: Zalo lịch sử restrict API với account mới và có thể thay đổi chính sách mà không báo trước; **fallback**: launch với Facebook Messenger API trước (approval ~1 tuần), add Zalo sau khi có partner status
- Anthropic API Claude Haiku 4.5 — cần rate limit đủ cho burst traffic 19:00–23:00, dự kiến 200 conversations/giờ peak ở scale 100 shops; set budget alert $120/tháng
- Product catalog storage — Airtable free tier đủ cho giai đoạn MVP (1,000 records/base); nâng lên Supabase khi > 50 shops
- Budget constraint: Bootstrap, không có external funding — infrastructure cost phải < $150/tháng ở 100 active shops; test fallback với Haiku-only nếu cost tăng đột ngột

---

## 3. Hypothesis Table

### Hypothesis 1 (cho tính năng In-Scope #1: Auto-reply)
> "Chúng tôi tin rằng auto-reply tức thời cho 3 loại câu hỏi lặp lại nhất sẽ giúp chủ shop nhỏ Việt Nam không còn mất đơn trong giờ cao điểm.
> Chúng tôi sẽ biết mình đúng khi thấy auto-resolution rate ≥ 60% và ≥ 70% shops trong cohort đầu xác nhận 'không còn bỏ lỡ đơn buổi tối' trong survey cuối tuần 2, trong vòng 4 tuần kể từ ngày launch."

Riskiest assumption: Chủ shop tin tưởng AI đủ để giữ auto-reply bật ngay cả sau lần đầu AI trả lời sai — không tắt tính năng vì sợ mất khách
Cách test cheapest: Concierge MVP 3 ngày — người thật đóng giả AI để reply tin nhắn cho 5 chủ shop thử nghiệm (không code gì). Đo: có shop nào "tắt AI" sau 1–2 lần trả lời sai không? Trust level survey cuối ngày 3: "Bạn có tiếp tục để AI reply thay bạn không?" — nếu < 3/5 trả lời "Có", trust assumption sai, cần redesign fallback UX trước khi build tiếp.
Measurement window: Tính từ ngày activation của mỗi shop, rolling 7-day auto-resolution rate, đo vào D7 và D14.

### Hypothesis 2 (cho tính năng In-Scope #2: Dashboard)
> "Chúng tôi tin rằng dashboard tóm tắt hàng ngày sẽ xây dựng trust và giúp chủ shop tiếp tục dùng ShopBot trong 30 ngày.
> Chúng tôi sẽ biết mình đúng khi thấy D30 retention ≥ 40% (shop vẫn kết nối và AI vẫn đang active) trong cohort đầu tiên, trong A/B test giữa nhóm có dashboard và nhóm không có dashboard."

Riskiest assumption: Dashboard là lý do chủ shop giữ lại — không phải họ ở lại đơn giản vì auto-reply feature hoạt động tốt
Cách test cheapest: Landing page A/B test — variant A: "Tự động trả lời khách" vs variant B: "Tự động trả lời khách + thấy ngay AI đang làm gì mỗi ngày". Đo waitlist signup rate. Nếu variant B không cao hơn ≥ 15%, dashboard không đủ compelling để ở trong MVP.
**Lưu ý cold start:** A/B test in-product cần tối thiểu 60 shops (30/nhóm) để có signal — ở giai đoạn bootstrap 30 shops đầu, sample quá nhỏ. Landing page conversion test là interim proxy trong giai đoạn đầu; A/B test in-product chạy ở cohort tháng 2 khi có đủ shops.

---

## 4. PMF Scorecard

**Aha Moment:**
> Chủ shop thức dậy buổi sáng, mở app, thấy thông báo: *"Tối qua AI đã xử lý 23 tin nhắn — 0 tin cần bạn can thiệp. 3 khách hỏi đơn hàng đã được chuyển cho bạn."* → Họ chụp màn hình và gửi vào group các chủ shop quen biết.
>
> **Hành vi cụ thể đo Aha Moment:** Lần đầu tiên chủ shop mở dashboard sau ngủ dậy mà không phải vào vì lo lắng (session không có notification trước đó) — event `dashboard_viewed` từ 6:00–9:00 sáng mà không có `missed_conversation_alert` trong 8 giờ trước.

**Actionable Metric:**
> **"7-day auto-resolution rate"** — tỷ lệ hội thoại được AI xử lý hoàn toàn trong rolling 7 ngày liên tiếp, không cần chủ shop can thiệp
> Cách đo: event `conversation_resolved_by_ai` / `total_conversations` per shop per day, tính rolling 7-day average; loại trừ conversations do chủ shop tự initiate và conversations đến ngoài giờ hoạt động shop đã setup
>
> **Secondary metric — Precision:** % AI-handled conversations không bị chủ shop đánh dấu "AI sai" hoặc phải send correction message sau
> Cách đo: tracking `shop_corrected_ai_reply` event / `ai_resolved_conversations` per week; target ≥ 90%

**PMF Method:**
> **Primary — Retention Curve:** D7, D14, D30 shop retention (vẫn kết nối và AI vẫn đang active, không phải chỉ tài khoản còn tồn tại)
> Ngưỡng thành công: D30 retention > 40% (B2B SaaS handbook benchmark > 30%; dùng 40% vì switching cost thực: chủ shop đã nhập toàn bộ product catalog, việc rời đi có nghĩa là mất công setup lại)
>
> **Secondary — Sean Ellis Test:** Sau D30 của cohort đầu (khi đủ ≥ 40 active shops), survey: *"Bạn sẽ cảm thấy thế nào nếu không còn dùng được ShopBot nữa?"*
> Ngưỡng: ≥ 40% trả lời "Rất thất vọng" (Very disappointed)

**Vanity Metrics tôi sẽ không dùng:**
- Tổng số tin nhắn AI đã xử lý (inflate bởi 1–2 shops có volume rất cao, không phản ánh giá trị thực với majority of users)
- Tổng số shops đăng ký (không phản ánh ai thực sự dùng và tin tưởng sản phẩm)
- App rating (ít signal thực với B2B tool — chủ shop không có thói quen rate tool business)

---

## 5. AI Critique Log

**Điểm AI chỉ ra:**

1. **[SCOPE CREEP] Dashboard trong In-Scope là nice-to-have** — Action: **Partial** — Lý do: AI đúng rằng core hypothesis là trust với auto-reply, không phải tracking. Tuy nhiên dashboard không chỉ là "nice-to-have" — đây là điều kiện kỹ thuật để đo Hypothesis 2 và để chủ shop xây dựng trust theo thời gian. Giữ lại nhưng thu nhỏ: chỉ cần 3 số tổng + danh sách conversations chờ xử lý, bỏ filter/export/analytics phức tạp.

2. **[AI FALLBACK HOLE] Không có gì notify khách hàng rằng họ đang chat với AI — nếu AI sai, khách mất tin tưởng cả shop** — Action: **Accept** — Lý do: Đúng hoàn toàn và đây là điểm quan trọng nhất. Rủi ro không chỉ là "khi AI sai" mà là "khách không biết đang nói chuyện với AI và mất tin tưởng vào shop". Đã thêm Layer 0 Expectation Management — tag "🤖 Trả lời tự động" trên mọi auto-reply. Đây là thay đổi lớn nhất giữa Version A và Version B.

3. **[VANITY METRIC TRAP] Auto-resolution rate có thể inflate nếu AI chỉ handle câu hỏi dễ và skip câu khó** — Action: **Accept** — Lý do: Valid. Một AI luôn escalate tất cả về human sẽ có auto-resolution rate = 0% nhưng precision = 100%. Đã thêm Secondary metric "Precision" (% AI-handled không bị shop correct sau) để đo chất lượng song song với khối lượng.

4. **[HYPOTHESIS WEAKNESS] Hypothesis 2 cần 60 shops cho A/B test — ở giai đoạn bootstrap 30 shops đầu, không đủ sample** — Action: **Accept** — Lý do: Đúng, và đây là blind spot thực. Đã thêm landing page A/B test làm interim proxy (đo conversion rate có/không có dashboard messaging) và ghi rõ cold start gap trong Hypothesis 2 — A/B test in-product sẽ chạy ở cohort tháng 2.

5. **[DEPENDENCY GAP] Zalo OA API risk không có fallback rõ ràng** — Action: **Accept** — Lý do: Zalo lịch sử restrict third-party, và đây là platform risk thực sự ảnh hưởng đến toàn bộ go-to-market. Đã thêm explicit fallback: launch với Facebook Messenger API trước (approval ~1 tuần), bổ sung Zalo sau khi có partner status. Thứ tự này không ảnh hưởng core hypothesis — Facebook Messenger cũng là kênh chủ shop dùng.

6. **[DATA GAP] Không có kế hoạch kiểm tra AI quality theo thời gian — prompt drift có thể làm precision giảm dần mà không phát hiện kịp** — Action: **Accept** — Lý do: Đây là vấn đề hệ thống, không phải edge case. Toàn bộ trust framework phụ thuộc vào AI precision ổn định. Đã thêm weekly golden set spot-check vào Data Requirements: 20 conversations "đúng" + 10 conversations "sai" từ human review queue; nếu precision drop > 5% → đóng băng deploy mới.

**Thay đổi lớn nhất giữa Version A và Version B:**
> Ba thay đổi cốt lõi: (1) Fallback UX từ single-layer (Human-in-the-loop triggered) lên dual-layer — thêm Layer 0 Expectation Management luôn chạy, vì rủi ro lớn nhất ở ShopBot là "khách không biết đang chat với AI" chứ không chỉ là "AI trả lời sai"; (2) Data Requirements bổ sung Quality Control plan với weekly golden set — vì toàn bộ trust và measurement framework đều phụ thuộc vào AI precision không bị drift; (3) Hypothesis 2 bổ sung cold start gap và interim landing page test — vì đây là thực tế bootstrap mà Version A bỏ qua khi thiết kế A/B test không khả thi ở quy mô 30 shops.

---

## 6. Self-assessment

Mắt xích nào trong [MVP Boundary → PRD → Hypothesis → PMF] bạn đang yếu nhất?
> **Dependencies** — Toàn bộ sản phẩm phụ thuộc vào Zalo OA API, nhưng hiện chưa biết cụ thể giới hạn nào của Zalo API sẽ ảnh hưởng đến auto-reply flow. Version B đã thêm Facebook Messenger làm fallback, nhưng chưa verify rằng Facebook Messenger API cho phép gửi tin nhắn tự động theo hướng dùng mình đang thiết kế (không phải broadcast, mà là reactive reply). Đây là điểm mù lớn nhất còn tồn tại trước khi build.

Open questions bạn muốn giải đáp tiếp:
1. Facebook Messenger API Platform Policy có cho phép auto-reply trong cửa sổ 24h khi khách chủ động nhắn không, và giới hạn nào áp dụng với business account của SME Việt Nam — cần verify trực tiếp trước khi commit tech stack?
2. Pricing model nào align tốt hơn với value chủ shop nhận được: subscription flat fee (199k/tháng, không giới hạn tin) hay tiền theo số tin nhắn AI xử lý thành công (1k VND/conversation handled) — model nào tạo incentive align tốt hơn giữa ShopBot và chủ shop?
