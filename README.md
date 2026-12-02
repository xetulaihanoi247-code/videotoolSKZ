# Tải video – PWA

Phòng dựng bỏ túi: nhập video gốc, băm chặt thành nhiều bản, đo % trùng, viết kịch bản và lưu video vào Ảnh. Chạy như app trên iPhone và Android, không cần máy chủ.

## Các tab
- **Tải lên:** chọn video từ máy, gắn mã sản phẩm + kênh. Video lưu trong IndexedDB ngay trên điện thoại.
- **Sản xuất:** tạo 1–5 bản băm chặt từ một video gốc (cắt đầu/cuối, lật ngang, phóng to, chỉnh màu, tăng tốc). Ghi lại bằng canvas + MediaRecorder, có âm thanh. Đo % trùng bằng dấu vân hình (dHash) so với video gốc.
- **Kịch bản:** ghi kịch bản theo mã sản phẩm, tự lưu, đếm chữ và ước thời lượng đọc.
- **Tải về:** lọc theo kênh / loại / trạng thái, xem trước, chọn nhiều video, lưu vào Ảnh qua bảng chia sẻ, xoá.
- **Cài đặt:** xem dung lượng, giữ dữ liệu cố định, nhập video từ API, dọn thư viện.

Lưu ý: iPhone xuất bản băm dạng .mp4; Chrome trên máy tính có thể xuất .webm. Dữ liệu chỉ nằm trên thiết bị đang dùng, không đồng bộ giữa các máy.

## Cấu trúc
```
index.html              giao diện + logic
manifest.webmanifest    tên app, icon, màu, chế độ standalone
sw.js                   service worker: mở được khi mất mạng (không cache video)
icons/                  icon 32, 180 (iOS), 192, 512, maskable 512
```

## Chạy thử trên máy
```bash
cd tai-video-ve-pwa
python3 -m http.server 8080
# mở http://localhost:8080
```
Service worker chạy được trên localhost. Mở bằng file:// thì không có.

## Đưa lên mạng (bắt buộc HTTPS để cài PWA)
**GitHub Pages:**
```bash
git init && git add . && git commit -m "Tải video PWA"
git branch -M main
git remote add origin https://github.com/<tài-khoản>/tai-video.git
git push -u origin main
```
Vào repo → Settings → Pages → Source: `main` / `root`. Vài phút sau có link `https://<tài-khoản>.github.io/tai-video/`.

Cloudflare Pages hoặc Vercel đều dùng được: kéo thả thư mục là xong.

## Cài lên điện thoại
- **iPhone:** mở link bằng Safari → nút Chia sẻ → “Thêm vào MH chính”.
- **Android:** Chrome sẽ hiện nút “Cài” trong app, hoặc menu ⋮ → “Cài đặt ứng dụng”.

## Nhập video từ API (tuỳ chọn)
Tab **Cài đặt** → nhập URL API trả về mảng JSON:
```json
[{ "id": "v1", "code": "MZ63W", "title": "…", "channel": "Ánh Trang Anh",
   "type": "goc", "variant": 0, "duration": 99, "sizeMB": 275.9, "dupPct": 3,
   "url": "https://…/video.mp4", "thumb": "https://…/thumb.jpg" }]
```
`type`: `goc` hoặc `bam`. API và máy chủ chứa video phải bật CORS cho tên miền của app, nếu không nút Tải sẽ báo lỗi.

## Cập nhật app
Sửa xong, tăng `VERSION` trong `sw.js` (vd `tvv-v3`) rồi đẩy lên. Điện thoại nhận bản mới ở lần mở tiếp theo.
