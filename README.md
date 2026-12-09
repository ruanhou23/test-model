# test-model — Chạy thử model dịch Thông Ngôn (GGUF)

Trang web tĩnh để nạp và chạy thử các model dịch Thông Ngôn sau khi huấn luyện
(Qwen3-0.6B / Qwen3-1.7B, Qwen2.5-3B, định dạng GGUF Q4_K_M), chạy hoàn toàn trong
trình duyệt bằng [wllama](https://github.com/ngxson/wllama) (llama.cpp → WebAssembly).
Không cần server, không gửi dữ liệu đi đâu.

## Cách dùng

1. Mở trang web (xem mục "Chạy trang" bên dưới).
2. Nạp model:
   - **Từ file:** tải file `.gguf` từ Google Drive về máy rồi chọn file
     (0.6B ~400 MB, 1.7B ~1,1 GB, 3B ~1,9 GB).
   - **Từ URL:** dán link trực tiếp tới file `.gguf`
     (ví dụ link Hugging Face `.../resolve/main/*.gguf`).
3. Chọn ngôn ngữ nguồn/đích, lĩnh vực, nhập câu rồi bấm **Dịch**.
   Kết quả chạy ra từng token (streaming), kèm tốc độ token/giây.

## Chạy trang

### Cách 1: GitHub Pages (khuyên dùng)

Vào **Settings → Pages → Build and deployment → Deploy from a branch**,
chọn Branch `main`, Folder `/ (root)`, bấm **Save**. Trang sẽ chạy ở:

`https://ruanhou23.github.io/test-model/`

### Cách 2: Chạy local

```sh
python3 -m http.server 8000
```

rồi mở <http://localhost:8000>

Lưu ý: đừng mở file `index.html` trực tiếp bằng `file://` — ES module và
Web Worker của wllama cần chạy qua HTTP.

## Prompt dùng để test

Trang dùng đúng định dạng lúc huấn luyện để kết quả test trung thực:

- System prompt: "Bạn là Thông Ngôn. Dịch tự nhiên, chính xác ngữ cảnh, giữ đúng số liệu và thuật ngữ. Phân biệt chính xác tiếng Trung Giản thể (zh-CN) và Phồn thể (zh-TW). Chỉ trả về câu dịch."
- User: `[lĩnh-vực] nguồn->đích: câu cần dịch`, ví dụ `[factory] vi->zh-CN: Lô hàng 500 chiếc này lỗi mối hàn, dừng dây chuyền ngay lập tức!`
- Nhiệt độ 0.0 (dịch xác định, không sáng tạo), tối đa 256 token.
- Mọi thẻ `<think>...</think>` (nếu model lỡ sinh ra) sẽ bị lược bỏ trước khi hiển thị.

## Ngôn ngữ và lĩnh vực

Ngôn ngữ: vi, zh-CN, zh-TW, en, ja, ko.
Lĩnh vực: factory (xưởng), hospital (bệnh viện), admin (hành chính), general (đời thường).

## Ghi chú kỹ thuật

- wllama 3.4.1 qua CDN (jsdelivr). Bản WASM đơn luồng chạy được ở mọi trình duyệt,
  không cần header COOP/COEP; nếu trình duyệt hỗ trợ WebGPU thì model sẽ offload lên GPU.
- Lần đầu nạp model từ URL sẽ tải toàn bộ file .gguf về bộ nhớ trình duyệt nên cần mạng tốt.
- File `.nojekyll` để GitHub Pages không xử lý trang bằng Jekyll.
