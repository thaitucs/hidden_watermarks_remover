# HIDDEN_Watermark_Remove: dùng để làm gì? / What is it for?

## Tiếng Việt

### Watermark ẩn là gì?

Nội dung do AI tạo ra thường mang những "dấu" mà mắt thường không nhìn thấy:

| Loại dấu | Ví dụ | Nằm ở đâu |
|---|---|---|
| Ký tự Unicode ẩn | khoảng trắng đặc biệt, ký tự zero-width, chữ cái giả (homoglyph) | trong văn bản |
| Watermark thống kê | AI chọn từ theo một quy luật bí mật để sau này nhận ra được | trong cách dùng từ |
| Metadata | C2PA / Content Credentials, EXIF, XMP, thuộc tính tài liệu ghi "tạo bởi AI" | bên trong file ảnh, PDF, DOCX… |

Bộ skill này **không** xóa logo hoặc chữ đóng dấu nhìn thấy được trên ảnh.

### Bộ skill làm gì?

1. **Lớp A: xóa ký tự ẩn.** Xử lý chắc chắn, có đếm số ký tự đã xóa.
2. **Xóa metadata** trong ảnh (PNG, JPEG, WebP, HEIC…), tài liệu (PDF, DOCX, EPUB, ODT, SVG, HTML, Markdown) và media (MP4, MP3, WAV…).
3. **Lớp B: viết lại văn bản theo văn phong của bạn** để làm yếu watermark thống kê. Trước bước này AI **bắt buộc** hỏi bạn một bài do chính tay bạn viết, rồi học nhịp câu, cách dùng từ, dấu câu và giọng văn của bạn. Kết quả nghe giống bạn viết, không phải giọng chung chung của AI.
4. **Báo cáo** rõ phần nào đã xóa chắc chắn, phần nào chỉ giảm được một phần.

### Thành phần

| Thành phần | Vai trò |
|---|---|
| `skills/remove-ai-marks/` | Skill chính. Gõ `remove_watermark` là chạy toàn bộ quy trình. |
| `skills/clean-user-facing-text/` | Skill chỉ dành cho văn bản, chạy được không cần service. |
| `service/` | Service HTTP chạy trên máy bạn (`127.0.0.1:8765`), làm phần xử lý file. |
| `hooks/` | Tự kiểm tra (hoặc tự làm sạch) mỗi file AI vừa ghi. |

### Nên dùng khi

- Muốn bỏ metadata máy ảnh, công cụ hoặc AI khỏi file **của bạn** trước khi chia sẻ, vì lý do riêng tư.
- Văn bản có ký tự ẩn làm hỏng việc tìm kiếm, so sánh (diff) hoặc copy-paste.
- Muốn bản nháp có AI hỗ trợ đọc lên giống văn phong thật của bạn.

### Không nên dùng khi

- Bài nộp ở trường, nơi làm việc hoặc trên nền tảng **bắt buộc khai báo có dùng AI**.
- Nội dung không phải của bạn.
- Muốn "chứng minh" một nội dung do người viết. Xóa dấu không có nghĩa là nội dung chưa từng được AI hỗ trợ.

### Giới hạn

- Không đảm bảo "không thể bị phát hiện".
- Không xóa được C2PA soft binding, watermark SynthID trong ảnh/video, watermark dùng khóa bí mật.
- Làm sạch PDF sẽ làm mất chữ ký số. Xử lý audio sẽ làm thay đổi chất lượng âm thanh.

---

## English

### What are hidden watermarks?

AI-generated content often carries marks you cannot see:

| Kind of mark | Examples | Where it lives |
|---|---|---|
| Invisible Unicode | special spaces, zero-width characters, look-alike letters (homoglyphs) | in the text |
| Statistical watermark | the AI picks words by a secret pattern so the text can be recognised later | in the word choice |
| Metadata | C2PA / Content Credentials, EXIF, XMP, document properties saying "made by AI" | inside image, PDF, DOCX… files |

This skill set does **not** remove visible logos or stamped text on images.

### What it does

1. **Layer A: removes hidden characters.** Deterministic, with counts of what was removed.
2. **Strips metadata** from images (PNG, JPEG, WebP, HEIC…), documents (PDF, DOCX, EPUB, ODT, SVG, HTML, Markdown) and media (MP4, MP3, WAV…).
3. **Layer B: rewrites the text in your own style** to weaken statistical watermarks. Before this step the AI **must** ask for a text you wrote yourself, and learns your sentence rhythm, word choice, punctuation and tone from it. The result sounds like you, not like a generic AI voice.
4. **Reports** what was removed for certain and what was only reduced.

### Parts

| Part | Role |
|---|---|
| `skills/remove-ai-marks/` | Main skill. Type `remove_watermark` to run the whole workflow. |
| `skills/clean-user-facing-text/` | Text-only skill that works without the service. |
| `service/` | Local HTTP service (`127.0.0.1:8765`) that does the file processing. |
| `hooks/` | Checks (or cleans) every file the AI has just written. |

### Good uses

- Removing camera, tool or AI metadata from **your own** files before sharing them, for privacy.
- Text whose hidden characters break search, diffs or copy-paste.
- Making an AI-assisted draft read in your real writing style.

### Do not use it for

- School, work or platform submissions where **AI use must be disclosed**.
- Content that is not yours.
- "Proving" that content was written by a human. Removing marks does not mean the content was never AI-assisted.

### Limits

- No "undetectable" guarantee.
- Does not remove C2PA soft binding, SynthID in images/video, or secret-key watermarks.
- Cleaning a PDF invalidates its digital signature. Audio processing changes the sound quality.
