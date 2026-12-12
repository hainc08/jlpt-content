# jlpt-content

Nội dung dùng chung cho các app JLPT của ManabiHub, phục vụ qua GitHub Pages
(Settings → Pages → Deploy from branch `main`, thư mục `/ (root)`).

| Đường dẫn | Dùng cho |
|---|---|
| `exams/n5/` … `exams/n1/` | App **JLPT Thi Thử** — đề thi, cập nhật không cần build lại app |
| `bunpo/` | Trang hỗ trợ và chính sách quyền riêng tư của app **Bunpo** |

Địa chỉ: `https://hainc08.github.io/jlpt-content/exams/<level>/index.json`

Hướng dẫn: [exams/HUONG_DAN.md](exams/HUONG_DAN.md) (đề thi).
Mỗi lần push, workflow **exams-check** kiểm tra đề (✅/❌).

App Kanji JLPT và Bunpo **không** tải nội dung từ đây: dữ liệu nằm sẵn trong app (Apple 5.6). Thư mục `kanji/` và `grammar/` đã xóa ngày 12/12/2026.
