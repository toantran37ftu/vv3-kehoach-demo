# vv3-kehoach-demo

Demo App Kế hoạch sản xuất (single-file HTML). Mở `index.html` trong trình duyệt.

## Lưu dữ liệu

Dữ liệu nhập (đơn hàng, lệnh SX, lịch Gantt, gắn PO...) tự lưu vào `localStorage` của trình duyệt đang dùng.
Cuối menu bên trái, mục *Dữ liệu đã lưu*, có:

- **Xuất dữ liệu**: tải file JSON chứa toàn bộ dữ liệu (để sao lưu hoặc chuyển sang máy khác).
- **Nhập dữ liệu**: nạp lại file JSON đã xuất.
- **Xoá, về dữ liệu mẫu**: xoá dữ liệu đã lưu, quay về dữ liệu mẫu.

Lưu ý: dữ liệu chỉ nằm trên trình duyệt/máy đó; xoá dữ liệu duyệt web sẽ mất.
