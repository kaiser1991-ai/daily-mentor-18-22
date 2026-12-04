# La Bàn 18–22 — Cố Vấn Trưởng Thành & Điểm Tin Tinh Hoa

Tờ báo buổi sáng chạy hoàn toàn trên trình duyệt, dành cho người trẻ 18–22 tuổi Việt Nam. Mỗi ngày một bản tin 4 phút: **3 việc để làm**, **3 tin tinh hoa quét từ Internet**, **1 bí kíp giao tiếp** và **1 thử thách 24 giờ** — kèm cố vấn hỏi đáp 1-1 và tính năng nghe điểm tin.

Không backend, không build, không framework. Mở file là chạy.

---

## 1. Cấu trúc thư mục

```
daily-mentor-18-22/
├── index.html            # Toàn bộ SPA: HTML + CSS + JavaScript (1 file duy nhất)
├── manifest.webmanifest  # Khai báo PWA (tên, icon, standalone, theme)
├── sw.js                 # Service worker — Network-First, không cache API
├── icon-192.png          # Icon PWA / apple-touch-icon
├── icon-512.png          # Icon PWA (any + maskable)
├── icon-1024.png         # Icon độ phân giải cao
└── README.md
```

Mọi mã nguồn ứng dụng nằm trong `index.html`. Các file còn lại chỉ phục vụ cài đặt PWA và tài liệu.

---

## 2. Chạy thử

PWA và `localStorage` cần một origin HTTP(S), không chạy tốt bằng `file://`.

```bash
# Cách 1: Python
python -m http.server 8080
# mở http://localhost:8080

# Cách 2: Node
npx serve .
```

Trên iPhone: mở bằng Safari → **Chia sẻ** → **Thêm vào MH chính**. Ứng dụng chạy standalone, có icon riêng.

### Cấu hình API key

1. Vào [aistudio.google.com/apikey](https://aistudio.google.com/apikey) tạo key miễn phí.
2. Trong app, bấm **⚙️** góc trên phải → dán key → **Lưu & đóng**.
3. Key chỉ lưu tại `localStorage` của trình duyệt trên thiết bị, không đi qua server nào khác ngoài Google.

---

## 3. Model & API

| Hạng mục | Giá trị |
|---|---|
| Model | `gemini-3.5-flash-lite` |
| Endpoint | `https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent?key=...` |
| Grounding | `tools: [{ googleSearch: {} }]` |
| Fallback | Nếu request kèm search thất bại → tự gọi lại **không** kèm `tools`, không hiện lỗi cho người dùng |
| Định dạng trả về | JSON thuần, `maxOutputTokens: 4096`; `safeParseJson()` lọc fence, sửa xuống dòng/ngoặc kép lỗi, tự đóng ngoặc khi bị cắt; nếu vẫn hỏng → gọi lại 1 lần với `responseMimeType: application/json`, không search |
| Chat | Cùng model, `temperature 0.85`, history 12 lượt gần nhất, cũng bật search + fallback |

Đổi model: sửa hằng số `MODEL` ở đầu khối `<script>` trong `index.html`. Nếu model không tồn tại, app báo lỗi 404 kèm hướng dẫn.

### Schema JSON của bản tin

```json
{
  "tasks": [
    { "category": "mind",   "title": "…", "detail": "…" },
    { "category": "body",   "title": "…", "detail": "…" },
    { "category": "social", "title": "…", "detail": "…" }
  ],
  "news": [
    { "topic": "tech",  "headline": "…", "bullets": ["…"], "lesson": "…", "source": "…" },
    { "topic": "money", "headline": "…", "bullets": ["…"], "lesson": "…", "source": "…" },
    { "topic": "psych", "headline": "…", "bullets": ["…"], "lesson": "…", "source": "…" }
  ],
  "talk": { "title": "…", "situation": "…", "tip": "…", "scripts": ["…", "…"] },
  "challenge": { "title": "…", "detail": "…", "metric": "…" },
  "briefing": "60–90 từ dùng cho audio"
}
```

`normalizeBulletin()` trong `index.html` là lớp phòng thủ: ép đúng 3 nhóm việc, đúng 3 chủ đề tin, cắt bullet tối đa 3, giới hạn độ dài chuỗi và loại dữ liệu rỗng trước khi render.

---

## 4. Lưu trữ trên thiết bị (localStorage)

| Key | Nội dung |
|---|---|
| `laban.apiKey` | Gemini API key |
| `laban.age` | Độ tuổi đang chọn (18–22) |
| `laban.theme` | `light` / `dark` |
| `laban.streak` | `{ count, last }` — chuỗi ngày hoàn thành đủ 3 việc |
| `laban.bulletin.YYYY-MM-DD` | `{ age, at, grounded, sources, data }` — cache bản tin theo ngày |
| `laban.tasks.YYYY-MM-DD` | `{ at, done: [bool,bool,bool] }` — tiến độ 3 việc gắn với lần xuất bản |
| `laban.note.YYYY-MM-DD` | Ghi chú sau thử thách 24h |

Quy tắc cache:
- Mở lại trong ngày → hiển thị bản tin đã lưu, **không gọi API**, kèm nhãn “Đã lưu trên máy”.
- **🔄 Làm mới bản tin** bỏ qua cache và gọi API mới.
- Đổi độ tuổi → nếu cache không khớp tuổi, bản tin cũ bị ẩn và yêu cầu xuất bản lại (một bản tin/ngày).
- Reset thủ công: xoá dữ liệu trang trong Safari Settings hoặc `localStorage.clear()`.

---

## 5. Quy tắc kỹ thuật (bắt buộc khi nâng cấp)

1. **Một file `index.html`**: không tách CSS/JS ra file riêng, không thêm thư viện ngoài. Mọi icon dùng emoji hoặc ký tự.
2. **Safari iOS 15 (iPhone 7 Plus, 375px)**:
   - Không dùng `color-mix()` (iOS 15 chưa hỗ trợ) — màu chủ đề dùng `rgba()` khai báo sẵn.
   - Không dùng thẻ `<dialog>` (chỉ có từ iOS 15.4) — modal tự dựng bằng `div` + `role="dialog"`.
   - Input/textarea đặt `font-size: 16px` để tránh Safari tự zoom.
   - Tôn trọng `env(safe-area-inset-*)` cho tai thỏ và thanh home.
   - Không tạo phần tử rộng quá viewport; kiểm tra ở 320–414px, tuyệt đối không tràn ngang.
3. **Render an toàn**: mọi nội dung từ AI đi qua `textContent` hoặc `esc()` trước khi vào DOM. Chỉ phần định dạng chat (in đậm, gạch đầu dòng) dùng `innerHTML` **sau khi đã escape**. Link nguồn chỉ nhận `http(s)` và có `rel="noopener noreferrer"`.
4. **Giọng đọc**: luôn đặt `utterance.lang = 'vi-VN'`; ưu tiên `voice` có `lang` bắt đầu bằng `vi`; tuyệt đối không gán giọng Anh cho văn bản tiếng Việt. Câu dài được chia thành nhiều utterance nối tiếp để iOS không cắt giữa chừng.
5. **Service worker**: chỉ Network-First cho tài nguyên cùng origin. Không cache request tới `generativelanguage.googleapis.com`; khi bump phiên bản, sửa `VERSION` trong `sw.js`.
6. **Không lưu key ở đâu khác** `localStorage`; không gửi key vào prompt, log hay URL ngoài endpoint Google.
7. **Chống lỗi API**: lỗi 400/401/403/404/429/5xx được map sang thông báo tiếng Việt dễ hiểu trong `humanError()`.
8. **Chống vỡ JSON**: mọi phản hồi bản tin đi qua `safeParseJson()` — lọc ```` ```json ````, trích object ngoài cùng, escape ký tự xuống dòng và ngoặc kép chưa escape bên trong chuỗi, tự đóng ngoặc nếu bị cắt cuối. Nếu vẫn không chuẩn hoá được mới gọi lại **1 lần** (JSON mode, không search). Luôn giữ `maxOutputTokens: 4096` cho bản tin.
9. **Ngày thực tế trong prompt**: `viPromptDate()` tạo chuỗi dạng `Thứ Sáu, ngày 04/12/2026` từ đồng hồ hệ thống; prompt nêu rõ mốc này + UTC+7 và yêu cầu chỉ lấy tin trong 7 ngày gần nhất.

---

## 6. Tính năng

- **Xuất bản bản tin theo ngày & độ tuổi** — prompt thay đổi theo tuổi 18/19/20/21/22 với bối cảnh riêng.
- **Google Search Grounding thời gian thực** — prompt truyền đúng ngày hệ thống (ví dụ “Thứ Sáu, ngày 04/12/2026”, UTC+7), AI tự tra tin 7 ngày gần nhất; nguồn trích dẫn hiển thị dưới thẻ tin.
- **4 chuyên mục** — La bàn 3 việc (checkbox + streak), Bản tin tinh hoa (3 mảng), Bí kíp giao tiếp (tình huống + câu thoại), Thử thách 24h (ghi chú tự lưu).
- **Nghe điểm tin** — `speechSynthesis`, giọng `vi-VN`, nút bật/dừng.
- **Mini Mentor Chat** — hỏi đáp 1-1, giữ ngữ cảnh 12 lượt, định dạng gạch đầu dòng.
- **Sáng/Tối** — tự theo hệ thống, có nút chuyển và ghi nhớ lựa chọn.
- **PWA** — cài ra màn hình chính, chạy offline với shell đã cache.

---

## 7. Ghi chú vận hành

- Nếu model `gemini-3.5-flash-lite` không khả dụng với key của bạn, đổi `MODEL` sang model flash đang mở, ví dụ `gemini-2.5-flash`.
- Grounding có thể bị một số key/khu vực từ chối; app tự fallback API thường nên bản tin vẫn tạo được (chỉ mất dấu “đã quét Internet”).
- Chi phí: mỗi lần xuất bản = 1 request (+1 request sửa JSON nếu cần). Mở lại trong ngày không tốn request. Chat = 1 request/lượt.
- Dữ liệu cá nhân không rời thiết bị, trừ nội dung bạn gửi cho Gemini.
