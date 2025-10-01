# YT Comment Pro — GitHub Pages

Trang web client-side để tải bình luận YouTube, lọc nâng cao, xuất Excel.

## Tính năng
- Dán URL hoặc VIDEO_ID → tải comment (tùy chọn cả replies)
- Bộ lọc nâng cao: loại rác/quảng cáo/icon-only, min likes, min ký tự, chỉ tiếng Việt, include/exclude keyword, lọc theo ngày, loại trùng lặp
- Sắp xếp theo thời gian hoặc độ phù hợp
- Lịch sử tìm kiếm + đề xuất video liên quan
- Xuất Excel: Author, PublishedAt, Likes, Text

## Cấu hình API key
- Mặc định ô nhập API key xuất hiện trên UI. Nếu muốn nhúng sẵn key trong mã, mở `index.html` → tìm:
  ```js
  const EMBEDDED_API_KEY = "";
  ```
  và thay bằng chuỗi key của bạn. Khi đó ô nhập sẽ ẩn.
- Khuyến nghị giới hạn key bằng **HTTP referrer**: `https://<username>.github.io/*`.

## Deploy
1. Upload `index.html` + `README.md` vào repo public.
2. Settings → Pages → Deploy from a branch → main / (root).
3. Mở `https://<username>.github.io/<repo>/`.
