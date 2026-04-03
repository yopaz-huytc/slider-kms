---
theme: default
title: Knowledge Management System
info: Knowledge Management System – Biến tài liệu thành trợ lý AI 24/7
class: text-center
transition: slide-left
mdc: true
fonts:
  sans: 'Be Vietnam Pro'
  mono: 'JetBrains Mono'
highlighter: shiki
---

<style>
/* ─── Global Theme ─── */
:root {
  --c-bg: #0a0e1a;
  --c-surface: #111827;
  --c-border: rgba(99,179,237,0.15);
  --c-accent: #63b3ed;
  --c-accent2: #68d391;
  --c-accent3: #f6ad55;
  --c-text: #e2e8f0;
  --c-muted: #718096;
}

/* Light mode override */
html.light .slidev-layout {
  background: #f8fafc !important;
  color: #1a202c !important;
}
html.light .slidev-layout::before {
  background-image:
    linear-gradient(rgba(0,0,0,0.04) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0,0,0,0.04) 1px, transparent 1px);
  background-size: 48px 48px;
}
html.light h1 {
  background: linear-gradient(135deg, #1a202c 0%, #2b6cb0 60%, #276749 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}
html.light .card {
  background: rgba(0,0,0,0.04);
  border-color: rgba(0,0,0,0.1);
}

.slidev-layout {
  background: var(--c-bg) !important;
  color: var(--c-text) !important;
  font-family: 'Be Vietnam Pro', sans-serif;
}

/* Animated grid background */
.slidev-layout::before {
  content: '';
  position: fixed;
  inset: 0;
  background-image:
    linear-gradient(rgba(99,179,237,0.04) 1px, transparent 1px),
    linear-gradient(90deg, rgba(99,179,237,0.04) 1px, transparent 1px);
  background-size: 48px 48px;
  pointer-events: none;
  z-index: 0;
}

.slidev-layout > * { position: relative; z-index: 1; }

/* ─── Typography ─── */
h1 {
  font-size: 2.8rem !important;
  font-weight: 800 !important;
  background: linear-gradient(135deg, #fff 0%, var(--c-accent) 60%, var(--c-accent2) 100%);
  -webkit-background-clip: text !important;
  -webkit-text-fill-color: transparent !important;
  background-clip: text !important;
  line-height: 1.15 !important;
  letter-spacing: -0.02em;
}

h2 {
  color: var(--c-accent) !important;
  font-weight: 600 !important;
}

h3 {
  color: var(--c-accent2) !important;
  font-weight: 600 !important;
  font-size: 1.1rem !important;
}

/* ─── Cards ─── */
.card {
  background: rgba(255,255,255,0.04);
  border: 1px solid var(--c-border);
  border-radius: 12px;
  padding: 1.25rem 1.5rem;
  backdrop-filter: blur(8px);
  transition: border-color 0.3s, transform 0.3s;
}
.card:hover {
  border-color: rgba(99,179,237,0.4);
  transform: translateY(-2px);
}

/* ─── Pill badge ─── */
.badge {
  display: inline-block;
  padding: 2px 12px;
  border-radius: 999px;
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.05em;
  text-transform: uppercase;
}
.badge-blue  { background: rgba(99,179,237,0.15); color: var(--c-accent); border: 1px solid rgba(99,179,237,0.3); }
.badge-green { background: rgba(104,211,145,0.15); color: var(--c-accent2); border: 1px solid rgba(104,211,145,0.3); }
.badge-orange{ background: rgba(246,173,85,0.15); color: var(--c-accent3); border: 1px solid rgba(246,173,85,0.3); }

/* ─── Animated list items ─── */
.v-click-hidden { opacity: 0; transform: translateX(-12px); }
li { margin-bottom: 0.5rem; line-height: 1.6; }

/* ─── Stat block ─── */
.stat-num {
  font-size: 2.8rem;
  font-weight: 800;
  background: linear-gradient(135deg, var(--c-accent), var(--c-accent2));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  line-height: 1;
}
.stat-label { color: var(--c-muted); font-size: 0.85rem; margin-top: 4px; }

/* ─── Code block ─── */
.slidev-code { background: #0d1117 !important; border: 1px solid var(--c-border) !important; border-radius: 10px !important; }

/* ─── Mermaid ─── */
.mermaid svg { background: transparent !important; }

/* ─── Timeline ─── */
.timeline-step {
  display: flex;
  align-items: center;
  gap: 1rem;
}
.timeline-dot {
  width: 36px; height: 36px; border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  font-size: 1.1rem; flex-shrink: 0;
  border: 2px solid var(--c-accent);
  background: rgba(99,179,237,0.1);
}
.timeline-arrow {
  font-size: 1.4rem; color: var(--c-accent);
  animation: pulse-arrow 1.5s ease-in-out infinite;
}
@keyframes pulse-arrow { 0%,100%{opacity:0.4;} 50%{opacity:1;} }

/* ─── Glow effect ─── */
.glow {
  box-shadow: 0 0 24px rgba(99,179,237,0.25);
}

/* ─── Bottom bar ─── */
.slide-footer {
  position: fixed; bottom: 1rem; right: 1.5rem;
  font-size: 0.7rem; color: var(--c-muted);
  display: flex; gap: 1rem; align-items: center;
}
</style>

<!-- ════════════════════════════════════════════
     SLIDE 1 – HERO
═══════════════════════════════════════════════ -->

<div class="flex flex-col items-center justify-center h-full gap-6" style="padding-top:1rem">

<div class="badge badge-blue">Yopaz KMS · 2026</div>

# 🚀 Knowledge Management System

<p style="font-size:1.35rem; color:#a0aec0; max-width:560px; line-height:1.6; margin:0">
Biến <strong style="color:#63b3ed">tài liệu doanh nghiệp</strong> thành<br>
<strong style="color:#68d391">trợ lý AI tự động 24/7</strong>
</p>

<div class="flex gap-4 mt-4">
  <div class="card glow" style="padding:0.6rem 1.4rem; text-align:center">
    <div class="stat-num">10×</div>
    <div class="stat-label">Tốc độ phản hồi</div>
  </div>
  <div class="card" style="padding:0.6rem 1.4rem; text-align:center">
    <div class="stat-num">80%</div>
    <div class="stat-label">Giảm câu hỏi lặp</div>
  </div>
  <div class="card" style="padding:0.6rem 1.4rem; text-align:center">
    <div class="stat-num">24/7</div>
    <div class="stat-label">Không cần nhân sự</div>
  </div>
</div>

</div>

<!--
🎤 Script:
- Xin chào mọi người, hôm nay em trình bày về AI Document Platform
- Đây là hệ thống giúp doanh nghiệp biến tài liệu thành trợ lý AI hoạt động 24/7
- Chỉ 3 con số: 10 lần nhanh hơn, giảm 80% câu hỏi lặp, và không cần nhân sự trực đêm
-->

---
layout: default
---

<!-- ════════════════════════════════════════════
     SLIDE 2 – VẤN ĐỀ
═══════════════════════════════════════════════ -->

# 😓 Vấn đề doanh nghiệp đang gặp

<div class="grid grid-cols-2 gap-4 mt-6">

<div v-click class="card" style="border-left: 3px solid #fc8181">
  <div style="font-size:1.5rem">📂</div>
  <h3 style="color:#fc8181 !important; margin:0.4rem 0">Tài liệu rải rác</h3>
  <p style="color:#a0aec0; font-size:0.9rem; margin:0">Drive, email, Notion, Zalo... không ai biết cái nào đúng nhất</p>
</div>

<div v-click class="card" style="border-left: 3px solid #f6ad55">
  <div style="font-size:1.5rem">⏱️</div>
  <h3 style="color:#f6ad55 !important; margin:0.4rem 0">Tìm kiếm mất thời gian</h3>
  <p style="color:#a0aec0; font-size:0.9rem; margin:0">Nhân viên mất 1–2 giờ/ngày chỉ để tìm thông tin</p>
</div>

<div v-click class="card" style="border-left: 3px solid #63b3ed">
  <div style="font-size:1.5rem">🙋</div>
  <h3 style="color:#63b3ed !important; margin:0.4rem 0">Trả lời thủ công</h3>
  <p style="color:#a0aec0; font-size:0.9rem; margin:0">Khách hỏi → phải có người trực → không scale được</p>
</div>

<div v-click class="card" style="border-left: 3px solid #68d391">
  <div style="font-size:1.5rem">🧠</div>
  <h3 style="color:#68d391 !important; margin:0.4rem 0">Tri thức bị lãng phí</h3>
  <p style="color:#a0aec0; font-size:0.9rem; margin:0">Tài liệu chất lượng cao nhưng không ai dùng được hết</p>
</div>

</div>

<!--
🎤 Script:
- Doanh nghiệp đang gặp 4 vấn đề cốt lõi — bấm từng cái để reveal
- Tài liệu phân tán, tìm kiếm chậm, phải trực để trả lời, tri thức bị lãng phí
- Đây không phải vấn đề của 1 công ty — đây là bài toán của hầu hết doanh nghiệp VN
-->

---

<!-- ════════════════════════════════════════════
     SLIDE 3 – GIẢI PHÁP
═══════════════════════════════════════════════ -->

# 💡 Giải pháp: 3 bước đơn giản

<div class="flex items-center justify-center gap-3 mt-8" style="flex-wrap:wrap">

<div v-click class="card glow" style="text-align:center; min-width:160px">
  <div style="font-size:2.5rem">📤</div>
  <div style="font-weight:700; font-size:1.1rem; margin:0.4rem 0; color:#63b3ed">1. Upload</div>
  <div style="color:#a0aec0; font-size:0.85rem">PDF, Word, Excel, URL...</div>
</div>

<div v-click class="timeline-arrow">→</div>

<div v-click class="card glow" style="text-align:center; min-width:160px">
  <div style="font-size:2.5rem">🤖</div>
  <div style="font-weight:700; font-size:1.1rem; margin:0.4rem 0; color:#68d391">2. AI học</div>
  <div style="color:#a0aec0; font-size:0.85rem">Đọc, hiểu, lập chỉ mục ngữ nghĩa</div>
</div>

<div v-click class="timeline-arrow">→</div>

<div v-click class="card glow" style="text-align:center; min-width:160px">
  <div style="font-size:2.5rem">💬</div>
  <div style="font-weight:700; font-size:1.1rem; margin:0.4rem 0; color:#f6ad55">3. Trả lời</div>
  <div style="color:#a0aec0; font-size:0.85rem">Chat tự nhiên, có nguồn trích dẫn</div>
</div>

</div>

<div v-click class="card mt-8" style="text-align:center; border-color:rgba(104,211,145,0.3); background:rgba(104,211,145,0.05)">
  <p style="margin:0; color:#68d391; font-weight:600">
    ✅ Không cần cài đặt phức tạp · Không cần training AI · Chạy được trong ngày
  </p>
</div>

<!--
🎤 Script:
- Giải pháp cực kỳ đơn giản: Upload → AI học → Trả lời
- Không cần kỹ thuật phức tạp, không cần training model
- Doanh nghiệp có thể chạy được ngay trong ngày
-->

---

<!-- ════════════════════════════════════════════
     SLIDE 4 – GIÁ TRỊ (2 đối tượng)
═══════════════════════════════════════════════ -->

# ⭐ Giá trị mang lại

<div class="grid grid-cols-2 gap-6 mt-6">

<div class="card" style="border-top: 3px solid #63b3ed">
  <div class="badge badge-blue mb-3">🏢 Cho Doanh Nghiệp</div>

  <div v-click class="flex items-start gap-2 mb-3">
    <span style="color:#68d391">▸</span>
    <span><strong>Giảm chi phí nhân sự</strong> – không cần team trực CSKH 24/7</span>
  </div>
  <div v-click class="flex items-start gap-2 mb-3">
    <span style="color:#68d391">▸</span>
    <span><strong>Trả lời nhất quán</strong> – không còn sai sót do con người</span>
  </div>
  <div v-click class="flex items-start gap-2 mb-3">
    <span style="color:#68d391">▸</span>
    <span><strong>Chuẩn hóa tri thức</strong> – tài liệu luôn được tìm thấy đúng</span>
  </div>
  <div v-click class="flex items-start gap-2">
    <span style="color:#68d391">▸</span>
    <span><strong>Scale không giới hạn</strong> – 1 hay 10,000 câu hỏi như nhau</span>
  </div>
</div>

<div class="card" style="border-top: 3px solid #f6ad55">
  <div class="badge badge-orange mb-3">💰 Cho Sales</div>

  <div v-click class="flex items-start gap-2 mb-3">
    <span style="color:#f6ad55">▸</span>
    <span><strong>Chatbot website</strong> – bán cho e-commerce, landing page</span>
  </div>
  <div v-click class="flex items-start gap-2 mb-3">
    <span style="color:#f6ad55">▸</span>
    <span><strong>AI nội bộ</strong> – bán cho HR, Legal, Finance dùng nội bộ</span>
  </div>
  <div v-click class="flex items-start gap-2 mb-3">
    <span style="color:#f6ad55">▸</span>
    <span><strong>CSKH tự động</strong> – giảm tải call center, hotline</span>
  </div>
  <div v-click class="flex items-start gap-2">
    <span style="color:#f6ad55">▸</span>
    <span><strong>Upsell dễ</strong> – thêm tài liệu = thêm gói, recurring revenue</span>
  </div>
</div>

</div>

<!--
🎤 Script:
- Phân ra 2 góc nhìn: kỹ thuật và kinh doanh
- Với doanh nghiệp: tiết kiệm chi phí + scale không giới hạn
- Với sales team: 3 gói sản phẩm rõ ràng có thể chào bán ngay
-->

---

<!-- ════════════════════════════════════════════
     SLIDE 5 – DEMO FLOW / EMBED WIDGET
═══════════════════════════════════════════════ -->
<script setup>
import { onMounted } from 'vue'
onMounted(() => {
  const s = document.createElement('script')
  s.src = 'https://dev.kms.yopaz.jp/dev-embed-widget/widget.js'
  s.setAttribute('data-embed-token', 'emb_8c5895b09ae344d4835f4a1709612526')
  s.defer = true
  document.head.appendChild(s)
})
</script>

# 🌐 Embed Widget – Điểm mạnh để bán hàng

<div class="grid grid-cols-2 gap-6 mt-4">

<div>

<div v-click class="card mb-3" style="border-left:3px solid #63b3ed">
  <div style="font-family:'JetBrains Mono',monospace; font-size:0.8rem; color:#68d391">
    &lt;script src="https://kms.platform/widget.js"<br>
    &nbsp;&nbsp;data-org="<span style="color:#f6ad55">your-org-id</span>"&gt;<br>
    &lt;/script&gt;
  </div>
</div>

<div v-click class="card mb-3">
  <div style="font-size:0.9rem">
    👉 Chỉ cần <strong style="color:#63b3ed">dán 3 dòng code</strong> vào website<br>
    là chatbot hiện lên ngay góc phải
  </div>
</div>

<div v-click class="card">
  <ul style="margin:0; padding-left:1rem; font-size:0.9rem">
    <li>User ẩn danh vẫn chat được</li>
    <li>Track session – analytics đầy đủ</li>
    <li>Customize màu sắc, logo thương hiệu</li>
    <li>Phục vụ marketing + CSKH cùng lúc</li>
  </ul>
</div>

</div>

<div v-click style="display:flex; align-items:center; justify-content:center">
  <div class="card glow" style="padding:0">
    <img src="/screenshots/widget-demo.png" class="rounded-xl border border-blue-500/20 shadow-2xl" />

  </div>
</div>

</div>

<!--
🎤 Script:
- Tính năng embed này là điểm mạnh nhất để bán hàng
- Khách hàng chỉ cần copy 3 dòng code, không cần dev
- Bên phải là giao diện chatbot thực tế hiển thị trên website
- Khách vào website → hỏi ngay → trả lời từ tài liệu của chính họ
-->

---

<!-- ════════════════════════════════════════════
     SLIDE 6 – AI HOẠT ĐỘNG NHƯ THẾ NÀO
═══════════════════════════════════════════════ -->

# 🧠 AI hoạt động như thế nào?

<div class="grid grid-cols-2 gap-6 mt-4">

<div>
<div class="badge badge-blue mb-3">Bước 1 – Xử lý tài liệu</div>

<div v-click class="flex flex-col gap-2">
  <div class="timeline-step">
    <div class="timeline-dot">📤</div>
    <div style="font-size:0.9rem"><strong>Upload</strong> – PDF, Word, URL, Excel</div>
  </div>
  <div style="padding-left:1.1rem; color:#718096; font-size:0.75rem">↓</div>
  <div class="timeline-step">
    <div class="timeline-dot">✂️</div>
    <div style="font-size:0.9rem"><strong>Chunk</strong> – Cắt thành đoạn nhỏ ~500 tokens</div>
  </div>
  <div style="padding-left:1.1rem; color:#718096; font-size:0.75rem">↓</div>
  <div class="timeline-step">
    <div class="timeline-dot">🔢</div>
    <div style="font-size:0.9rem"><strong>Embedding</strong> – Chuyển thành vector số học</div>
  </div>
  <div style="padding-left:1.1rem; color:#718096; font-size:0.75rem">↓</div>
  <div class="timeline-step">
    <div class="timeline-dot">🗄️</div>
    <div style="font-size:0.9rem"><strong>Vector DB</strong> – Lưu vào Milvus để search nhanh</div>
  </div>
</div>
</div>

<div>
<div class="badge badge-green mb-3">Bước 2 – Trả lời câu hỏi</div>

<div v-click class="flex flex-col gap-2">
  <div class="timeline-step">
    <div class="timeline-dot" style="border-color:#68d391">❓</div>
    <div style="font-size:0.9rem"><strong>User hỏi</strong> – Câu hỏi tự nhiên</div>
  </div>
  <div style="padding-left:1.1rem; color:#718096; font-size:0.75rem">↓</div>
  <div class="timeline-step">
    <div class="timeline-dot" style="border-color:#68d391">🔍</div>
    <div style="font-size:0.9rem"><strong>Semantic Search</strong> – Tìm đoạn liên quan nhất</div>
  </div>
  <div style="padding-left:1.1rem; color:#718096; font-size:0.75rem">↓</div>
  <div class="timeline-step">
    <div class="timeline-dot" style="border-color:#68d391">📝</div>
    <div style="font-size:0.9rem"><strong>Context</strong> – Gửi ngữ cảnh vào LLM</div>
  </div>
  <div style="padding-left:1.1rem; color:#718096; font-size:0.75rem">↓</div>
  <div class="timeline-step">
    <div class="timeline-dot" style="border-color:#68d391">✅</div>
    <div style="font-size:0.9rem"><strong>Trả lời</strong> – Câu trả lời chính xác + nguồn</div>
  </div>
</div>
</div>

</div>

<div v-click class="card mt-4" style="background:rgba(99,179,237,0.05); border-color:rgba(99,179,237,0.2); text-align:center">
  <span style="color:#a0aec0; font-size:0.85rem">💡 AI <strong style="color:#63b3ed">không tự bịa</strong> – chỉ trả lời dựa trên tài liệu bạn cung cấp · Có trích dẫn nguồn rõ ràng</span>
</div>

<!--
🎤 Script:
- Với tech: đây là RAG architecture chuẩn
- Với non-tech: giải thích đơn giản là AI đọc tài liệu, nhớ hết, rồi trả lời câu hỏi
- Điểm quan trọng: AI không bịa — chỉ dùng tài liệu của chính công ty bạn
-->

---

<!-- ════════════════════════════════════════════
     SLIDE 7 – KIẾN TRÚC (cho tech)
═══════════════════════════════════════════════ -->

# 🏗️ Kiến trúc hệ thống

<div class="grid grid-cols-3 gap-4 mt-4">

<div v-click class="card" style="border-top:3px solid #63b3ed; text-align:center">
  <div style="font-size:1.8rem">⚡</div>
  <div style="font-weight:700; color:#63b3ed; margin:0.3rem 0">Frontend</div>
  <div style="color:#a0aec0; font-size:0.85rem">Next.js 15<br>React + TailwindCSS<br>Socket.io client</div>
</div>

<div v-click class="card" style="border-top:3px solid #68d391; text-align:center">
  <div style="font-size:1.8rem">⚙️</div>
  <div style="font-weight:700; color:#68d391; margin:0.3rem 0">Backend</div>
  <div style="color:#a0aec0; font-size:0.85rem">FastAPI (Python)<br>PostgreSQL<br>Socket realtime</div>
</div>

<div v-click class="card" style="border-top:3px solid #f6ad55; text-align:center">
  <div style="font-size:1.8rem">🧠</div>
  <div style="font-weight:700; color:#f6ad55; margin:0.3rem 0">AI Layer</div>
  <div style="color:#a0aec0; font-size:0.85rem">Milvus Vector DB<br>OpenAI / Gemini LLM<br>Embedding model</div>
</div>

</div>

<div v-click class="card mt-4" style="padding:1rem 1.5rem">
  <div style="display:flex; gap:1rem; align-items:center; flex-wrap:wrap; justify-content:center; font-size:0.85rem; color:#a0aec0">
    <span>Next.js</span>
    <span style="color:#718096">⟷</span>
    <span style="color:#63b3ed">FastAPI</span>
    <span style="color:#718096">⟷</span>
    <span style="color:#68d391">PostgreSQL</span>
    <span style="color:#718096">+</span>
    <span style="color:#f6ad55">Milvus</span>
    <span style="color:#718096">+</span>
    <span style="color:#c084fc">LLM (OpenAI/Gemini)</span>
    <span style="color:#718096">+</span>
    <span style="color:#63b3ed">WebSocket</span>
  </div>
</div>

<div v-click class="grid grid-cols-3 gap-3 mt-3">
  <div class="card" style="text-align:center; padding:0.6rem; background:rgba(104,211,145,0.05)">
    <div style="color:#68d391; font-weight:600; font-size:0.85rem">✓ Multi-tenant</div>
    <div style="color:#718096; font-size:0.75rem">Mỗi org độc lập</div>
  </div>
  <div class="card" style="text-align:center; padding:0.6rem; background:rgba(99,179,237,0.05)">
    <div style="color:#63b3ed; font-weight:600; font-size:0.85rem">✓ Scalable</div>
    <div style="color:#718096; font-size:0.75rem">Horizontal scale</div>
  </div>
  <div class="card" style="text-align:center; padding:0.6rem; background:rgba(246,173,85,0.05)">
    <div style="color:#f6ad55; font-weight:600; font-size:0.85rem">✓ Realtime</div>
    <div style="color:#718096; font-size:0.75rem">Streaming response</div>
  </div>
</div>

<!--
🎤 Script:
- Đây là stack chuẩn production
- Frontend Next.js, Backend FastAPI Python, Vector DB Milvus
- Hệ thống multi-tenant, scalable, và có realtime streaming
- Có thể swap LLM provider dễ dàng: OpenAI, Gemini, hoặc self-host
-->

---

<!-- ════════════════════════════════════════════
     SLIDE 8 – FLOW USER (sequence)
═══════════════════════════════════════════════ -->

# 🔄 Trải nghiệm người dùng – Realtime

<div class="grid grid-cols-2 gap-6 mt-4">

<div>

<div v-click class="card mb-3" style="border-left:3px solid #63b3ed">
  <div style="display:flex; align-items:center; gap:0.5rem; margin-bottom:0.3rem">
    <span style="color:#63b3ed; font-weight:700; font-size:0.85rem">USER</span>
    <span style="color:#718096; font-size:0.8rem">→ Frontend</span>
  </div>
  <div style="font-size:0.9rem">"Yopaz là công ty như thế nào ?"</div>
</div>

<div v-click class="card mb-3" style="border-left:3px solid #68d391">
  <div style="display:flex; align-items:center; gap:0.5rem; margin-bottom:0.3rem">
    <span style="color:#68d391; font-weight:700; font-size:0.85rem">BACKEND</span>
    <span style="color:#718096; font-size:0.8rem">→ AI xử lý</span>
  </div>
  <div style="font-size:0.9rem">Search vector DB → tìm thấy <strong style="color:#63b3ed">3 đoạn liên quan</strong> → gửi vào LLM</div>
</div>

<div v-click class="card mb-3" style="border-left:3px solid #f6ad55">
  <div style="display:flex; align-items:center; gap:0.5rem; margin-bottom:0.3rem">
    <span style="color:#f6ad55; font-weight:700; font-size:0.85rem">LLM</span>
    <span style="color:#718096; font-size:0.8rem">→ Streaming về</span>
  </div>
  <div style="font-size:0.9rem">Trả lời từng từ một qua WebSocket → hiển thị realtime</div>
</div>

<div v-click class="card" style="border-left:3px solid #c084fc">
  <div style="display:flex; align-items:center; gap:0.5rem; margin-bottom:0.3rem">
    <span style="color:#c084fc; font-weight:700; font-size:0.85rem">KẾT QUẢ</span>
  </div>
  <div style="font-size:0.9rem">Câu trả lời đầy đủ + <strong style="color:#68d391">trích dẫn nguồn tài liệu</strong></div>
</div>

</div>

<div v-click>

<div class="card" style="background:#0d1117; padding:0; overflow:hidden">
  <div style="background:#1a2744; padding:0.6rem 1rem; font-size:0.8rem; color:#63b3ed; font-weight:600">
    💬 Demo trả lời
  </div>
  <div style="padding:1rem; font-size:0.85rem; line-height:1.7">
    <span style="color:#a0aec0">Yopaz là một công ty trách nhiệm hữu hạn (CÔNG TY TNHH YOPAZ). Công ty này có ban hành "NỘI QUY CÔNG TY" để điều chỉnh các hoạt động nội bộ. Nội quy được xây dựng dựa trên Bộ luật Lao động của Việt Nam và Điều lệ tổ chức và hoạt động của Công ty TNHH Yopaz. Nội quy bao gồm các quy định chính như: * Thời gian làm việc. * Trang phục làm việc. * Giữ gìn trật tự, an ninh, an toàn, vệ sinh tại nơi làm việc. * Quy tắc ứng xử và tác phong của cán bộ nhân viên. * Nguyên tắc bảo mật thông tin. * Các thỏa thuận đóng góp quỹ sinh hoạt công ty, bao gồm các hình thức xử lý vi phạm.</span>
    <br><br>
    <div style="border-top:1px solid rgba(99,179,237,0.15); padding-top:0.5rem; font-size:0.75rem; color:#718096">
      📄 [Source 137]
    </div>
  </div>
</div>

</div>

</div>

<!--
🎤 Script:
- Đây là flow thực tế từ lúc user gõ đến lúc nhận trả lời
- Chỉ 2-3 giây — nhanh hơn search Google
- Quan trọng: có trích dẫn nguồn → khách hàng có thể verify
-->

---

<!-- ════════════════════════════════════════════
     SLIDE 9 – TÍNH NĂNG
═══════════════════════════════════════════════ -->

# 🧩 Tính năng chính

<script setup>
import { ref } from 'vue';

const activeImg = ref(null);

const features = [
  { icon: '📂', label: 'ナレッジベース', sub: 'Folder · PDF/URL/Text · Phân quyền 3 cấp',       color: '#63b3ed', img: '/screenshots/core-feature-1.png', show:true },
  { icon: '💬', label: 'Chat AI + Staff',    sub: 'AI tự trả lời hoặc chuyển Staff tiếp nhận', color: '#68d391', img: '/screenshots/core-feature-2.png', show:true },
  { icon: '🎫', label: 'Support Ticket (Dự kiến)', sub: 'Chat thread · AI hoặc Staff · 有人対応', color: '#68d391', img: '/screenshots/core-feature-3.png', show:true },
  { icon: '🌐', label: 'Embed Widget',        sub: 'Nhúng vào website · Token quản lý dễ dàng',    color: '#c084fc', img: '/screenshots/core-feature-4.png',  show:true },
  { icon: '🏢', label: 'Quản lý tổ chức',    sub: '組織管理 · Phòng ban · User & phân quyền',     color: '#63b3ed', img: '/screenshots/core-feature-5.png',  show:true  },
  { icon: '📊', label: 'Dashboard (Dự kiến)', sub: 'Hiệu suất · Câu hỏi phổ biến · Analytics',  color: '#68d391', img: '/screenshots/core-feature-6.png',  show:true },
]
</script>

<div class="grid grid-cols-3 gap-4 mt-4">
  <div
    v-for="f in features"
    :key="f.label"
    v-click
    class="card"
    style="text-align:center; cursor:pointer; transition: transform 0.2s"
    @click="activeImg = f.img"
    @mouseenter="$event.currentTarget.style.transform='scale(1.03)'"
    @mouseleave="$event.currentTarget.style.transform='scale(1)'"
  >
    <div style="font-size:2rem">{{ f.icon }}</div>
    <div :style="`font-weight:700; color:${f.color}; margin:0.4rem 0`">{{ f.label }}</div>
    <div style="color:#a0aec0; font-size:0.82rem">{{ f.sub }}</div>
    <div v-if="f.show" :style="`font-size:0.7rem; color:${f.color}; margin-top:0.4rem; opacity:0.7`">🖼 Xem ảnh</div>
  </div>
</div>

<!-- Lightbox overlay -->
<Teleport to="body">
  <div
    v-if="activeImg"
    @click="activeImg = null"
    style="
      position:fixed; inset:0; z-index:9999;
      background:rgba(0,0,0,0.85);
      display:flex; align-items:center; justify-content:center;
      cursor:zoom-out;
      backdrop-filter: blur(4px);
    "
  >
    <div @click.stop style="position:relative; max-width:85vw; max-height:85vh">
      <img
        :src="activeImg"
        style="
          max-width:85vw; max-height:82vh;
          border-radius:12px;
          border: 1px solid rgba(99,179,237,0.3);
          box-shadow: 0 0 60px rgba(99,179,237,0.2);
          object-fit:contain;
        "
      />
      <button
        @click="activeImg = null"
        style="
          position:absolute; top:-14px; right:-14px;
          background:#1a202c; border:1px solid rgba(99,179,237,0.3);
          color:#fff; border-radius:50%;
          width:32px; height:32px; font-size:1rem;
          cursor:pointer; display:flex; align-items:center; justify-content:center;
        "
      >✕</button>
    </div>
  </div>
</Teleport>

<!--
🎤 Script:
- 6 tính năng core, bấm từng cái để reveal
- Điểm bán hàng quan trọng: hỗ trợ tiếng Việt tốt
- Analytics giúp khách biết khách hàng họ đang hỏi gì nhiều nhất
-->
---

<!-- ════════════════════════════════════════════
     SLIDE 10b – QUẢN LÝ TỔ CHỨC
═══════════════════════════════════════════════ -->

# 🏢 Quản lý tổ chức – 2 cấp Admin

<div class="grid grid-cols-2 gap-6 mt-4">

<div class="card" style="border-top:3px solid #63b3ed">
  <div class="badge badge-blue mb-3">👑 System Admin</div>

  <div v-click class="flex items-start gap-2 mb-3">
    <span style="color:#63b3ed">▸</span>
    <span><strong>組織管理</strong> – Tạo & cấu hình tổ chức <span class="badge badge-green" style="font-size:0.65rem">✓ Live</span></span>
  </div>
  <div v-click class="flex items-start gap-2 mb-3">
    <span style="color:#63b3ed">▸</span>
    <span><strong>ユーザー管理</strong> – Quản lý user toàn hệ thống <span class="badge badge-green" style="font-size:0.65rem">✓ Live</span></span>
  </div>
  <div v-click class="flex items-start gap-2 mb-3">
    <span style="color:#718096">▸</span>
    <span style="color:#718096"><strong>組織サポート</strong> – Tiếp nhận support từ org <span class="badge" style="font-size:0.65rem; background:rgba(113,128,150,0.15); color:#718096; border:1px solid rgba(113,128,150,0.3)">Roadmap</span></span>
  </div>
  <div v-click class="flex items-start gap-2">
    <span style="color:#718096">▸</span>
    <span style="color:#718096"><strong>通知</strong> – Gửi thông báo toàn hệ thống <span class="badge" style="font-size:0.65rem; background:rgba(113,128,150,0.15); color:#718096; border:1px solid rgba(113,128,150,0.3)">Roadmap</span></span>
  </div>
</div>

<div class="card" style="border-top:3px solid #68d391">
  <div class="badge badge-green mb-3">🏢 Org Admin</div>

  <div v-click class="flex items-start gap-2 mb-2">
    <span style="color:#68d391">▸</span>
    <span><strong>ナレッジベース</strong> – Folder, file, visibility <span class="badge badge-green" style="font-size:0.65rem">✓ Live</span></span>
  </div>
  <div v-click class="flex items-start gap-2 mb-2">
    <span style="color:#68d391">▸</span>
    <span><strong>Chat + 有人対応</strong> – AI & Staff ticket <span class="badge badge-green" style="font-size:0.65rem">✓ Live</span></span>
  </div>
  <div v-click class="flex items-start gap-2 mb-2">
    <span style="color:#68d391">▸</span>
    <span><strong>Embed Widget</strong> – Token & cấu hình widget <span class="badge badge-green" style="font-size:0.65rem">✓ Live</span></span>
  </div>
  <div v-click class="flex items-start gap-2 mb-2">
    <span style="color:#68d391">▸</span>
    <span><strong>部門 & ユーザー管理</strong> – Phòng ban & nhân sự <span class="badge badge-green" style="font-size:0.65rem">✓ Live</span></span>
  </div>
  <div v-click class="flex items-start gap-2">
    <span style="color:#718096">▸</span>
    <span style="color:#718096"><strong>Dashboard · 問い合わせ</strong> – Thống kê & inquiry <span class="badge" style="font-size:0.65rem; background:rgba(113,128,150,0.15); color:#718096; border:1px solid rgba(113,128,150,0.3)">Roadmap</span></span>
  </div>
</div>

</div>

<div v-click class="card mt-4" style="text-align:center; padding:0.6rem; background:rgba(104,211,145,0.05); border-color:rgba(104,211,145,0.2)">
  <span style="font-size:0.85rem; color:#a0aec0">
    🟢 <strong style="color:#68d391">Đã live:</strong> 6 tính năng &nbsp;·&nbsp;
    ⚙️ <strong style="color:#718096">Roadmap:</strong> 4 tính năng
  </span>
</div>

---

<!-- ════════════════════════════════════════════
     SLIDE 10 – MULTI-TENANT
═══════════════════════════════════════════════ -->

# 🏢 Multi-tenant – Bán cho nhiều khách cùng lúc

<div class="grid grid-cols-3 gap-4 mt-6">

<div v-click class="card glow" style="text-align:center">
  <div style="font-size:1.8rem">🏪</div>
  <div style="font-weight:700; color:#63b3ed; margin:0.4rem 0">Công ty A</div>
  <div style="font-size:0.8rem; color:#a0aec0">Knowledge: Sản phẩm, giá<br>
  <span style="color:#68d391">✓ Tách biệt hoàn toàn</span></div>
</div>

<div v-click class="card glow" style="text-align:center">
  <div style="font-size:1.8rem">🏥</div>
  <div style="font-weight:700; color:#68d391; margin:0.4rem 0">Bệnh viện B</div>
  <div style="font-size:0.8rem; color:#a0aec0">Knowledge: Quy trình, thuốc<br>
  <span style="color:#68d391">✓ Tách biệt hoàn toàn</span></div>
</div>

<div v-click class="card glow" style="text-align:center">
  <div style="font-size:1.8rem">🏫</div>
  <div style="font-weight:700; color:#f6ad55; margin:0.4rem 0">Trường C</div>
  <div style="font-size:0.8rem; color:#a0aec0">Knowledge: Giáo trình, nội quy<br>
  <span style="color:#68d391">✓ Tách biệt hoàn toàn</span></div>
</div>

</div>

<div v-click class="card mt-6" style="text-align:center; padding:1rem 2rem">
  <div style="display:flex; justify-content:center; gap:3rem; flex-wrap:wrap">
    <div>
      <div class="stat-num">1</div>
      <div class="stat-label">Hạ tầng duy nhất</div>
    </div>
    <div>
      <div class="stat-num">∞</div>
      <div class="stat-label">Khách hàng</div>
    </div>
    <div>
      <div class="stat-num">0</div>
      <div class="stat-label">Rò rỉ dữ liệu</div>
    </div>
  </div>
</div>

<!--
🎤 Script:
- Multi-tenant nghĩa là 1 hệ thống phục vụ nhiều khách hàng
- Mỗi org có knowledge riêng, không bị lẫn lộn
- Cho sales: 1 hạ tầng → bán cho nhiều khách → margin cao
-->

---

<!-- ════════════════════════════════════════════
     SLIDE 11 – USE CASE + PRICING GỢI Ý
═══════════════════════════════════════════════ -->

# 💼 Use Case & Cơ hội bán hàng

<div class="grid grid-cols-3 gap-4 mt-4">

<div v-click class="card" style="border-top:3px solid #63b3ed">
  <div style="font-size:1.5rem; margin-bottom:0.5rem">🌐</div>
  <div style="font-weight:700; color:#63b3ed; margin-bottom:0.5rem">Chatbot Website</div>
  <div style="font-size:0.85rem; color:#a0aec0; margin-bottom:0.8rem">E-commerce, Landing page, B2B website muốn tư vấn khách tự động</div>
  <div class="badge badge-blue">Target: Marketing team</div>
</div>

<div v-click class="card" style="border-top:3px solid #68d391">
  <div style="font-size:1.5rem; margin-bottom:0.5rem">🏢</div>
  <div style="font-weight:700; color:#68d391; margin-bottom:0.5rem">AI Nội bộ</div>
  <div style="font-size:0.85rem; color:#a0aec0; margin-bottom:0.8rem">HR, Legal, Finance cần tra cứu nội quy, hợp đồng, quy trình nhanh</div>
  <div class="badge badge-green">Target: HR / Legal / Ops</div>
</div>

<div v-click class="card" style="border-top:3px solid #f6ad55">
  <div style="font-size:1.5rem; margin-bottom:0.5rem">📞</div>
  <div style="font-weight:700; color:#f6ad55; margin-bottom:0.5rem">CSKH Tự động</div>
  <div style="font-size:0.85rem; color:#a0aec0; margin-bottom:0.8rem">Giảm tải hotline, tự động trả lời 80% câu hỏi thường gặp</div>
  <div class="badge badge-orange">Target: CSKH Manager</div>
</div>

</div>

<div v-click class="card mt-4" style="background:rgba(104,211,145,0.05); border-color:rgba(104,211,145,0.2)">
  <div style="display:flex; align-items:center; gap:1rem; flex-wrap:wrap">
    <div style="font-size:1rem">💡</div>
    <div style="font-size:0.9rem"><strong style="color:#68d391">Upsell path:</strong> <span style="color:#a0aec0">Bắt đầu với chatbot website → Mở rộng ra AI nội bộ → Thêm CSKH → Recurring MRR tăng dần</span></div>
  </div>
</div>

<!--
🎤 Script:
- 3 use case với 3 target buyer rõ ràng, sales có thể tiếp cận đúng người
- Bắt đầu nhỏ rồi upsell — đây là cách xây MRR bền vững
-->

---

<!-- ════════════════════════════════════════════
     SLIDE 12 – KẾT LUẬN
═══════════════════════════════════════════════ -->

<div class="flex flex-col items-center justify-center h-full gap-5">

<div class="badge badge-green">Tóm tắt</div>

# 🎯 Đây không chỉ là chatbot

<p style="color:#a0aec0; font-size:1.1rem; max-width:600px; text-align:center; line-height:1.7; margin:0">
  Đây là <strong style="color:#63b3ed">nền tảng AI</strong> giúp doanh nghiệp<br>
  <strong style="color:#68d391">tận dụng tri thức của chính họ</strong> để phục vụ tốt hơn,<br>
  nhanh hơn, và <strong style="color:#f6ad55">tiết kiệm hơn</strong>
</p>

<div class="grid grid-cols-3 gap-4 mt-2">
  <div v-click class="card" style="text-align:center">
    <div style="font-size:1.5rem">⚡</div>
    <div style="color:#63b3ed; font-weight:600; margin:0.3rem 0; font-size:0.9rem">Setup trong ngày</div>
    <div style="color:#718096; font-size:0.8rem">Không cần training AI</div>
  </div>
  <div v-click class="card" style="text-align:center">
    <div style="font-size:1.5rem">🔐</div>
    <div style="color:#68d391; font-weight:600; margin:0.3rem 0; font-size:0.9rem">Dữ liệu an toàn</div>
    <div style="color:#718096; font-size:0.8rem">Multi-tenant, phân quyền</div>
  </div>
  <div v-click class="card" style="text-align:center">
    <div style="font-size:1.5rem">📈</div>
    <div style="color:#f6ad55; font-weight:600; margin:0.3rem 0; font-size:0.9rem">ROI rõ ràng</div>
    <div style="color:#718096; font-size:0.8rem">Đo được bằng số</div>
  </div>
</div>

</div>

<!--
🎤 Script:
- Kết lại: đây là platform, không phải chatbot đơn thuần
- 3 điểm bán: nhanh setup, an toàn, ROI đo được
- Sẵn sàng cho Q&A
-->

---

<!-- ════════════════════════════════════════════
     SLIDE 13 – Q&A
═══════════════════════════════════════════════ -->

<div class="flex flex-col items-center justify-center h-full gap-6">

<div style="font-size:4rem; animation: bounce 2s ease-in-out infinite">🙋</div>

# Q&A

<p style="color:#a0aec0; font-size:1.1rem; margin:0">Câu hỏi nào cũng welcome!</p>

<div class="grid grid-cols-2 gap-4 mt-4" style="max-width:500px; width:100%">
  <div class="card" style="text-align:center; padding:0.8rem">
    <div style="color:#718096; font-size:0.8rem; margin-bottom:0.2rem">Về kỹ thuật</div>
    <div style="font-size:0.9rem">Architecture, security, performance...</div>
  </div>
  <div class="card" style="text-align:center; padding:0.8rem">
    <div style="color:#718096; font-size:0.8rem; margin-bottom:0.2rem">Về kinh doanh</div>
    <div style="font-size:0.9rem">Pricing, roadmap, use case...</div>
  </div>
</div>

</div>

<style scoped>
@keyframes bounce {
  0%,100% { transform: translateY(0); }
  50% { transform: translateY(-12px); }
}
</style>

<!--
🎤 Script:
- Cảm ơn mọi người đã theo dõi
- Mình sẵn sàng trả lời câu hỏi về bất kỳ khía cạnh nào
-->
