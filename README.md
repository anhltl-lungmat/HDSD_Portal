# Baokim Portal B2B — Giao diện & Trung tâm trợ giúp (HDSD)

Bộ giao diện tĩnh cho Portal B2B của Baokim, gồm trang chủ và Trung tâm trợ giúp (Hướng dẫn sử dụng).

## Cấu trúc thư mục

| File | Mô tả |
|------|-------|
| `index.html` | Trang chủ Portal B2B (HTML tĩnh, CSS nội tuyến — chạy độc lập) |
| `help-center.html` | Trung tâm trợ giúp / HDSD (ứng dụng React render bằng Babel) |
| `styles.css` | Bảng style dùng chung cho Trung tâm trợ giúp |
| `data.js` | Lớp dữ liệu: danh mục, bài viết hướng dẫn, FAQ |
| `components.jsx` | Các component giao diện dùng lại (header, footer, thẻ, icon…) |
| `pages.jsx` | Các trang/màn hình của Trung tâm trợ giúp |

## Cách chạy

Vì `help-center.html` nạp các file `.jsx`/`.js` qua đường dẫn tương đối, cần phục vụ qua một web server (mở trực tiếp bằng `file://` sẽ bị chặn CORS).

```bash
# Cách 1 — Python
python3 -m http.server 8000

# Cách 2 — Node
npx serve .
```

Sau đó mở `http://localhost:8000/index.html`.

> `index.html` có thể mở trực tiếp bằng trình duyệt vì là HTML tĩnh thuần.

## Công nghệ

- HTML / CSS thuần
- React 18 + Babel Standalone (biên dịch JSX ngay trên trình duyệt, không cần bước build)
- Font: Be Vietnam Pro, Sora (Google Fonts)

## Ghi chú

Đây là bản dựng giao diện (prototype) phục vụ trình bày & nghiệm thu. Khi đưa vào sản phẩm thật, nên thay Babel-on-the-fly bằng một bước build (Vite/Next…) để tối ưu hiệu năng.
