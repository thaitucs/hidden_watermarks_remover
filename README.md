# HIDDEN_Watermark_Remove

Bộ skill cho Claude Code giúp xóa **watermark ẩn của AI** khỏi văn bản và file của chính bạn, đồng thời **giữ đúng văn phong của bạn** khi viết lại.
A Claude Code skill set that removes **hidden AI watermarks** from your own text and files, and **keeps your own writing style** when it rewrites.

Muốn biết bộ skill này dùng để làm gì? Xem [README_PURPOSE.md](README_PURPOSE.md).
What is it for? See [README_PURPOSE.md](README_PURPOSE.md).

---

## Tiếng Việt

### 1. Cần có

- **Python 3.10+** (Windows: lệnh `py`; macOS/Linux: `python3`)
- **Claude Code**
- Docker: không bắt buộc

### 2. Cài đặt (chỉ làm 1 lần)

Trong Claude Code, gõ:

```
/plugin marketplace add D:/Pro-code/HIDDEN_Watermark_Remove
/plugin install hidden-watermark-remove@hidden-watermark-remove
```

(Thay `D:/Pro-code/HIDDEN_Watermark_Remove` bằng đường dẫn thư mục của bạn.)

### 3. Sử dụng: chỉ cần gõ `remove_watermark`

```
remove_watermark D:/tai-lieu/bai-viet.docx
```

Bạn có thể ghi kèm một file, một thư mục, hoặc dán thẳng đoạn văn. Gõ `remove_watermark` không kèm gì thì AI sẽ hỏi bạn muốn xử lý gì.

AI sẽ tự làm hết các bước:

1. Hỏi bạn **một bài viết do chính tay bạn viết** (nên dài 150–500 từ). **Đây là bước bắt buộc**, để AI giữ đúng văn phong của bạn.
2. Tự khởi động service xử lý.
3. Kiểm tra file và xóa dấu ẩn: ký tự Unicode vô hình, metadata AI, C2PA/EXIF.
4. Viết lại văn bản theo văn phong của bạn, giữ nguyên mọi dữ kiện.
5. Lưu kết quả thành file `*.cleaned.*` cạnh file gốc và báo cáo đã xóa những gì.

> Nếu bạn không gửi bài mẫu, AI chỉ xóa dấu ẩn và metadata, **không viết lại** văn bản.

### 4. Tùy chọn

- Hook mặc định chạy ở chế độ `check`: sau mỗi lần AI ghi file, hook chỉ báo nếu file còn dấu AI. Đặt biến môi trường `WATERMARKS_HOOK_MODE=clean` để hook tự xóa luôn.
- Tự chạy service bằng tay: `py service/scripts/server.py --host 127.0.0.1 --port 8765`

### 5. Lưu ý

- Chỉ dùng cho nội dung **của bạn** hoặc nội dung bạn được phép xử lý.
- Công cụ không đảm bảo "không thể bị phát hiện". Vẫn còn những loại dấu không xóa được: C2PA soft binding, watermark SynthID trong ảnh/video, watermark có khóa bí mật.
- Làm sạch PDF sẽ làm mất chữ ký số.

---

## English

### 1. Requirements

- **Python 3.10+** (Windows: `py`; macOS/Linux: `python3`)
- **Claude Code**
- Docker is optional

### 2. Install (once)

In Claude Code, type:

```
/plugin marketplace add D:/Pro-code/HIDDEN_Watermark_Remove
/plugin install hidden-watermark-remove@hidden-watermark-remove
```

(Replace the path with your own folder path.)

### 3. Use: just type `remove_watermark`

```
remove_watermark D:/docs/article.docx
```

You can add a file, a folder, or pasted text after it. If you type `remove_watermark` on its own, the AI asks what to clean.

The AI then does everything:

1. Asks for **a text you wrote yourself** (ideally 150–500 words). **This step is required** so the AI keeps your writing style.
2. Starts the cleaning service.
3. Inspects the input and strips hidden marks: invisible Unicode, AI metadata, C2PA/EXIF.
4. Rewrites the prose in your style and keeps every fact.
5. Saves the result as `*.cleaned.*` next to the original and reports what was removed.

> If you don't send a writing sample, the AI only strips hidden marks and metadata and **does not rewrite** the text.

### 4. Options

- The hook runs in `check` mode by default: after the AI writes a file, it only reports AI marks that are still there. Set `WATERMARKS_HOOK_MODE=clean` to have the hook strip them automatically.
- Start the service manually: `py service/scripts/server.py --host 127.0.0.1 --port 8765`

### 5. Notes

- Use it only on content **you own** or are allowed to process.
- No "undetectable" guarantee. Some marks are not removed: C2PA soft binding, SynthID in images/video, secret-key watermarks.
- Cleaning a PDF invalidates its digital signature.
