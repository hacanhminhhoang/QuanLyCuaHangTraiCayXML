# Fruit Store — Design System (MASTER)

Nguồn sự thật chung cho mọi trang. Skill `ui-ux-pro-max` (thư mục `.claude/skills/ui-ux-pro-max/`) đọc file này
trước khi thiết kế/chỉnh một trang; quy tắc riêng của trang (nếu có) đặt ở `pages/<ten-trang>.md` và được ưu tiên hơn file này.

File này được **biên tập lại bằng tay** từ kết quả của skill, không ghi nguyên văn bản `--persist`
(bản sinh tự động gợi ý đổ bóng, font Rubik, hiệu ứng GSAP — không hợp dự án, xem mục "Đã loại").

## Truy vấn đã dùng

```bash
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "fruit grocery store inventory admin" --design-system --density 7 --motion 3 --variance 4
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "vietnamese friendly readable" --domain typography
```

## Quyết định

| Mục | Giá trị |
|---|---|
| Pattern | App Shell: thanh bên + thanh lọc + dải KPI + bảng dữ liệu + khung chi tiết |
| Thứ tự khối | Tiêu đề (1 nút chính) → Thanh lọc/tìm → Dải KPI → Bảng → Chi tiết |
| Phong cách | Flat, không đổ bóng, viền 1 px, bo 8/12 px |
| Màu | Xanh lá `#047857` (chính, chữ trắng 5.5:1) + hổ phách `#b45309` (mã chứng từ, tổng tiền) |
| Font | Be Vietnam Pro (tiêu đề, số) + Noto Sans (nội dung) — đủ dấu tiếng Việt |
| Mật độ | `--density 7`: bảng gọn, ô nhập/nút cao 42 px (44 px trên điện thoại) |
| Chuyển động | 150–220 ms, chỉ đổi màu; tắt khi bật *giảm chuyển động* |
| Chế độ tối | Có, theo `prefers-color-scheme` |

Token: xem `:root` trong `QuanLyCuaHangTraiCay/wwwroot/css/site.css` (không viết mã màu thô trong component).

## Quy tắc của dự án

1. **Không** viết dòng chữ xám giải thích kỹ thuật dưới tiêu đề trang (đây là đồ án báo cáo; chữ phụ chỉ dùng cho số liệu như "Tổng: …", "Hiển thị x / y dòng").
2. Nội dung lấp đầy màn hình: `.noi-dung` rộng tối đa 1760 px (đầy màn 1920 px); lưới 2 cột dùng `minmax(0, …fr)`.
3. Mỗi màn hình **một** nút chính (nền xanh); nút phụ là viền xanh (`.nut`), nút thứ ba là nền nhạt (`.nut-nhe`) nhưng chữ vẫn đậm màu chính.
4. Tiêu đề trang cao cố định 42 px dù có nút hay không, để các trang thẳng hàng khi chuyển qua lại.
5. Trang danh sách chứng từ (Hóa đơn, Phiếu nhập) có dải 3 KPI ngay dưới thanh lọc.
6. Danh sách rỗng luôn có trạng thái trống (biểu tượng + câu + liên kết hành động).
7. Nút gửi form POST bị khóa ngay sau lần bấm đầu (chống tạo trùng chứng từ).
8. Ô nào lược đồ XSD bắt buộc thì form phải có `*` và `required` (cờ `TuyChon` trong cấu hình danh mục cho ô được để trống).
9. Bảng nằm trong `.cuon-ngang` (cuộn ngang, `position: relative`); trên điện thoại ô bảng không xuống dòng.
10. Số tiền dùng khoảng trắng không ngắt trước "đ".

## Ảnh chụp cho báo cáo

Chụp ở khung 1600 px, `deviceScaleFactor: 2`, chiều cao khung = chiều cao nội dung (không chụp `fullPage` với thanh bên 100vh,
tránh khoảng trống ở góc dưới bên trái). Có sẵn hóa đơn mẫu trong ngày để Tổng quan có số liệu.

## Đã loại

- Font Rubik + Nunito Sans: Rubik không có bộ ký tự tiếng Việt (`data/google-fonts.csv`).
- Đổ bóng nhiều lớp, 3D, GSAP: skill tự liệt kê là anti-pattern cho phong cách Flat / mật độ cao.
- `#059669` với chữ trắng: chỉ 3.8:1, dưới chuẩn 4.5:1.
