# Remix Studio: gói mang sang ChatGPT

Gói này chứa toàn bộ Remix Studio (app cắt ghép video quảng cáo 9:16) để bạn dùng ngay, hoặc đưa cho ChatGPT tiếp tục chỉnh sửa và phát triển.

## Trong gói có gì

| Thư mục / file | Là gì | Dùng khi nào |
|---|---|---|
| `1-mo-ngay/remix-studio.html` | **Bản chạy độc lập**, một file duy nhất | Mở bằng Chrome / Cốc Cốc / Edge là dùng được, không cần Claude hay ChatGPT. Đưa file này cho ChatGPT nếu muốn sửa giao diện hoặc tính năng. |
| `2-ban-claude/remix-studio-claude.html` | Bản đang chạy trên claude.ai | Tham khảo: có thêm AI của Claude và giọng VoiceStudio qua app Claude. |
| `3-ban-may-chu/` | Bản có máy chủ (Node.js) | Đưa lên Render hoặc chạy trên máy. Có AI viết kịch bản, giọng ElevenLabs, giọng Google. |
| `HUONG-DAN-CHATGPT.md` | File này | |

## Dùng ngay (không cần AI)

Mở `1-mo-ngay/remix-studio.html` bằng **Chrome hoặc Cốc Cốc trên máy tính**.

**Chạy được:**
- Remix video: tự tìm cảnh, ghép nhiều video, chống trùng
- Tạo Source Video theo phân cảnh
- Phụ đề: font, màu, kiểu chữ, có xem trước
- Tải giọng đọc lên (từ CapCut, ElevenLabs, VoiceStudio…)
- Sửa và dựng lại video, thư viện video, lịch đăng, nhật ký
- Tải video về máy

**Không chạy** (vì cần một AI phía sau):
- AI viết kịch bản
- AI chọn cảnh theo kịch bản
- Chế độ "thông minh" (bỏ cảnh có mặt người, zoom sản phẩm)
- Giọng VoiceStudio tự động

Bạn vẫn tự gõ kịch bản và dùng phụ đề bình thường.

## Đưa sang ChatGPT

1. Mở ChatGPT, tải lên file `1-mo-ngay/remix-studio.html`. Muốn ChatGPT làm cả phần máy chủ thì tải cả file zip.
2. Dán một trong các câu lệnh mẫu dưới đây.
3. ChatGPT sửa xong thì **tải file HTML mới về** và mở bằng trình duyệt để chạy. Khung xem trước (Canvas) của ChatGPT có thể không chạy hết được app dài khoảng 2.000 dòng, nhất là phần ghi video.

### Câu lệnh mẫu 1: để ChatGPT hiểu app trước khi sửa

```
Đây là mã nguồn web app "Remix Studio" (một file HTML, JavaScript thuần, không framework).
App cắt ghép video quảng cáo 9:16 ngay trong trình duyệt: tìm điểm chuyển cảnh bằng so sánh khung hình,
ghép nhiều video bằng canvas + MediaRecorder, phụ đề vẽ lên canvas, dữ liệu lưu IndexedDB.
Hãy đọc toàn bộ file, tóm tắt cấu trúc các phần chính và cách luồng "Bắt đầu tạo video" chạy,
rồi chờ tôi yêu cầu sửa. Khi sửa, giữ nguyên các tính năng đang có và trả lại TOÀN BỘ file HTML.
```

### Câu lệnh mẫu 2: sửa hoặc thêm tính năng

```
Trong file Remix Studio tôi gửi, hãy [mô tả thay đổi, ví dụ: thêm tùy chọn xuất video 720p cho điện thoại].
Chỉ sửa phần liên quan, giữ nguyên mọi tính năng khác, và trả lại toàn bộ file HTML hoàn chỉnh.
```

### Câu lệnh mẫu 3: nối phần AI với AI của bạn

Mọi chỗ app cần AI đều đi qua **một điểm nối duy nhất**: biến `sample`. Đó là một hàm `sample(prompt, {images, modelTier})` trả về `{text}`, và `sample.json(prompt, {images})` trả về object JSON. Trên claude.ai, hàm này do Claude cung cấp. Ở bản độc lập nó bằng `null`, nên các nút AI bị tắt.

Bản máy chủ (`3-ban-may-chu/public/index.html`) đã có sẵn bộ chuyển đổi `makeSample()`. Nó gửi yêu cầu tới đường `/api/ai` của máy chủ, máy chủ giữ khóa API rồi gọi AI.

```
Trong thư mục 3-ban-may-chu, file server.js có đường /api/ai đang gọi Claude API.
Hãy viết lại riêng đường /api/ai để gọi [tên AI bạn muốn dùng] bằng khóa API đọc từ biến môi trường,
giữ nguyên định dạng nhận vào {prompt, images (mảng base64 JPEG), tier} và trả về {text, truncated},
không đổi gì ở public/index.html. Khóa API chỉ nằm ở máy chủ, không bao giờ đưa vào file HTML.
```

## Bản đồ mã nguồn (để chỉ cho ChatGPT đúng chỗ)

Tìm theo tên hàm trong file HTML:

| Phần | Tên hàm / biến chính |
|---|---|
| Chuyển trang ở thanh bên | `route()`, `ROUTES` |
| Remix: chọn video | `addRemixFiles()`, `loadMany()`, `loadSource()` |
| Tìm điểm chuyển cảnh | `analyze()` (so sánh độ sáng khung 32×32, mỗi 0,25 giây) |
| Chia cảnh và lên kế hoạch | `segments()`, `planRemix()`, `planSource()`, `overlap()` (tính % trùng) |
| Chống trùng | `variation()` |
| AI: viết kịch bản, mô tả cảnh, chọn cảnh | `writeScripts()`, `sceneScript()`, `classify()`, `describeShots()`, `matchLines()`, `planFromScript()` |
| Vẽ khung hình và phụ đề | `drawFrame()`, `drawSubOn()`, `SUB_PRESETS`, `FONTS` |
| Ghi video | `renderVideo()` (canvas.captureStream + MediaRecorder, xuất MP4 hoặc WebM) |
| Giọng đọc | `renderVoiceRows()`, `synthRow()`, `rowVoice()`, `subsFromLines()` |
| Sửa và dựng lại video | `openEditor()`, `renderEditor()`, `rerender()` |
| Thư viện, lịch đăng, nhật ký | `renderLibrary()`, `renderPick()`, `renderLog()` |
| Lưu trữ | `DB` (IndexedDB: projects, clips, outputs, runs) |

## Giới hạn kỹ thuật cần biết

- Video được dựng **theo thời gian thực** trên trình duyệt: video 30 giây mất khoảng 30 giây, và phải giữ tab mở.
- Dữ liệu (dự án, clip, video đã tạo) lưu trên trình duyệt của máy đang dùng, không đồng bộ giữa các máy. Video tự xóa sau 7 ngày.
- Xuất MP4 cần Chrome, Cốc Cốc hoặc Edge bản mới. Trình duyệt cũ sẽ xuất WebM.
- Không đưa khóa API (Claude, OpenAI, ElevenLabs, Google) vào file HTML: ai mở file cũng đọc được khóa.
