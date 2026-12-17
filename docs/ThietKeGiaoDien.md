# Thiết kế giao diện

Giao diện được thiết kế lại bằng skill **UI/UX Pro Max** (v2.15.0, nguồn: <https://github.com/nextlevelbuilder/ui-ux-pro-max-skill>),
theo đúng quy trình của skill: phân tích yêu cầu → sinh hệ thống thiết kế → tra cứu từng mảng → triển khai → kiểm tra.
Toàn bộ nằm trong một file CSS thuần `QuanLyCuaHangTraiCay/wwwroot/css/site.css`, không dùng framework.

## 1. Skill để dùng lại

Skill đã được đưa thẳng vào repo tại `.claude/skills/ui-ux-pro-max/` (mã nguồn mở, giấy phép MIT, kèm file `LICENSE`).
Mở repo bằng Claude Code là skill tự có; gõ yêu cầu như
*"Dùng skill ui-ux-pro-max thiết kế lại trang X, giữ nguyên logic, theo design-system/fruit-store/MASTER.md"*.

- Hệ thống thiết kế đã chốt: [`design-system/fruit-store/MASTER.md`](../design-system/fruit-store/MASTER.md) (skill đọc file này trước khi làm một trang).
- Tra cứu trực tiếp (cần Python 3), chạy ở thư mục gốc repo:

```bash
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "fruit grocery store inventory admin" --design-system --density 7 --motion 3 --variance 4
```

- Dùng cho dự án khác: chép thư mục `.claude/skills/ui-ux-pro-max` vào `~/.claude/skills/`, hoặc cài từ nguồn:
  `/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill` rồi `/plugin install ui-ux-pro-max@ui-ux-pro-max-skill`.

## 2. Phân tích yêu cầu

| Mục | Quyết định |
|---|---|
| Sản phẩm | Ứng dụng quản trị bán hàng và kho cho cửa hàng trái cây nhỏ (không phải trang landing) |
| Người dùng | Nhân viên bán hàng và chủ cửa hàng, không chuyên kỹ thuật; chủ yếu dùng máy tính, thỉnh thoảng điện thoại |
| Ngôn ngữ | Tiếng Việt, nên font phải đủ dấu |
| Phong cách | Flat + Data-Dense Dashboard: phẳng, không đổ bóng, mật độ vừa phải |
| Núm chỉnh của skill | `--density 7 --motion 3 --variance 4` (dày dữ liệu, chuyển động rất nhẹ, bố cục cân bằng) |

Các truy vấn đã chạy (kèm cách dùng kết quả):

| Truy vấn | Kết quả được dùng | Kết quả bị loại |
|---|---|---|
| `--design-system "fruit grocery store inventory sales admin dashboard fresh"` | Phong cách Flat, palette xanh lá + hổ phách ("Fresh green + food amber") | Pattern "Product Demo + Features" (là mẫu trang landing, không hợp ứng dụng quản trị) |
| `--domain typography "friendly food retail clean readable"` | Cặp **Be Vietnam Pro + Noto Sans** ("Vietnamese Friendly") | Fira Code (monospace, quá "kỹ thuật" cho cửa hàng trái cây) |
| `--domain style "admin dashboard data-dense inventory"` | Data-Dense Dashboard: lưới KPI, bảng gọn, hàng sáng khi rê chuột | |
| `--domain ux` (bảng, lỗi biểu mẫu, điều hướng, xác nhận xóa, skip link, target size) | Các quy tắc ở mục 5 | |
| `--domain chart "daily revenue trend comparison"` | Biểu đồ cột có nhãn giá trị trực tiếp + tóm tắt cho trình đọc màn hình | |

## 3. Token thiết kế

Mọi component dùng token ngữ nghĩa (`--color-primary`, `--color-border-strong`, `--sp-4`…), không viết mã màu thô.
Tỉ lệ tương phản WCAG được tính bằng chương trình cho từng cặp màu, cả hai chế độ:

| Cặp | Sáng | Tối | Yêu cầu |
|---|---|---|---|
| Chữ chính trên thẻ | 17.9 : 1 | 14.2 : 1 | ≥ 4.5 |
| Chữ phụ trên thẻ | 7.6 : 1 | 8.1 : 1 | ≥ 4.5 |
| Chữ trên nút chính | 5.5 : 1 (trắng / `#047857`) | 8.4 : 1 | ≥ 4.5 |
| Liên kết trên nền trang | 5.0 : 1 | 12.0 : 1 | ≥ 4.5 |
| Viền ô nhập trên thẻ | 4.6 : 1 | 4.8 : 1 | ≥ 3 (viền cũ chỉ ~1.5 : 1, không đạt) |
| Vòng focus trên thanh bên | 8 : 1 (`#a7f3d0`) | 12.6 : 1 | ≥ 3 |

Palette skill đề xuất dùng `#059669` với chữ đen trên nút; nhóm đổi sang `#047857` để giữ chữ trắng mà vẫn ≥ 4.5 : 1.

- **Font:** Be Vietnam Pro (tiêu đề, số liệu lớn) và Noto Sans (nội dung), cỡ gốc 16 px, dòng 1.5, số dùng `tabular-nums`.
- **Khoảng cách:** thang 4/8 px (`--sp-1` … `--sp-10`); bo góc 8 px (điều khiển) và 12 px (thẻ).
- **Chuyển động:** 150–220 ms, chỉ đổi màu nền/viền/vị trí; tắt hoàn toàn khi người dùng bật *giảm chuyển động*.
- **Chế độ tối:** thiết kế cùng lúc với chế độ sáng (`prefers-color-scheme`), màu tối được chọn lại chứ không đảo ngược.

## 4. Thành phần

- **Thanh bên** có biểu tượng + nhãn (bộ Phosphor, SVG, không dùng emoji), mục hiện tại tô sáng và có `aria-current`; trên màn hình ≤ 1024 px thành menu kéo ra mở bằng nút ☰ (Esc hoặc bấm nền mờ để đóng, focus trả về nút).
- **Thẻ số liệu, biểu đồ cột 7 ngày, danh sách "Cần nhập thêm"** ở trang Tổng quan; số tiền không bị ngắt dòng.
- **Bảng:** có `caption` và `scope` cho trình đọc màn hình, hàng sáng khi rê chuột, vùng cuộn ngang thao tác được bằng bàn phím.
- **Nhãn tồn kho** dùng màu + biểu tượng + chữ ("15 · Sắp hết", "0 · Hết hàng"), không chỉ dựa vào màu.
- **Biểu mẫu:** nhãn luôn hiện, dấu `*` cho ô bắt buộc, lỗi hiện ngay dưới ô (`aria-describedby`), khung tóm tắt lỗi tự nhận focus và có liên kết tới ô sai; nút hiện/ẩn mật khẩu.
- **Thông báo** có biểu tượng (thành công/lỗi), `role="status"` và `role="alert"`.
- Liên kết "Bỏ qua điều hướng", `lang="vi"`, mục tiêu bấm ≥ 24 px (≥ 44 px trên điện thoại).
- Hai trang XSLT (danh sách, hóa đơn) dùng cùng bảng màu và hỗ trợ chế độ tối; bản in luôn nền trắng.

## 5. Kiểm tra

- **axe-core** (WCAG 2.0/2.1/2.2 A–AA và best-practice) quét 15 trang × chế độ sáng/tối × máy tính/điện thoại: ban đầu phát hiện 3 nhóm lỗi cấu trúc (role của biểu đồ, hai vùng "complementary" trùng tên, vùng cuộn ngang không dùng được bằng bàn phím) và 1 nhóm do thiếu `caption`; đã sửa hết, kết quả cuối **0 vi phạm**.
- Xem trực tiếp ảnh chụp từng trang (sáng, tối, điện thoại, menu kéo ra): phát hiện và sửa số tiền bị ngắt dòng, thanh bên bị cắt ở màn hình thấp, bảng nhập hàng bị hẹp.
- Toàn bộ bộ kiểm thử cũ (logic, trình duyệt, RSS, SQL Server) vẫn đạt; thêm 6 test thủ công nhóm L trong [KiemThu.md](KiemThu.md).

## 6. Chỉnh sửa lần 2 (theo góp ý)

Chạy lại skill với núm `--density 7 --motion 3 --variance 4`; skill chọn pattern *App Shell* (thanh lọc → dải KPI → bảng → chi tiết)
và nêu anti-pattern "màu nhạt, năng lượng thấp". Các thay đổi:

- Bỏ toàn bộ dòng chữ xám giải thích dưới tiêu đề trang và trong thẻ (Tổng quan, Danh mục, Lập hóa đơn, Hóa đơn, Nhập hàng, Phiếu nhập, Dữ liệu XML, Đăng nhập, trang XSLT).
- Nội dung rộng tối đa 1760 px thay vì 1280 px: màn hình 1920 px không còn khoảng trống bên phải.
- Tiêu đề trang cao cố định, thẻ số liệu và lưới 2 cột căn đều nhau; thanh lọc căn giữa theo chiều dọc.
- Nút phụ đổi thành viền xanh đậm, nút nền nhạt giữ chữ màu chính (hết "nút bị nhạt"); khung lỗi XSD không còn viền focus xanh.
- Hóa đơn và Phiếu nhập có dải 3 KPI (tổng tiền, số chứng từ, trung bình); Tổng quan có trạng thái trống cho biểu đồ.
- Nhập hàng: chọn nhà cung cấp ngay trên tiêu đề; Đổi mật khẩu: bố cục 2 thẻ (form + thông tin tài khoản).
- Điện thoại: trang không còn bị kéo rộng ngang (do `.sr-only` trong ô bảng thoát khỏi vùng cuộn), bảng cuộn ngang gọn.
- Ảnh trong báo cáo Word được chụp lại theo đúng giao diện thật (khung 1600 px, không còn khoảng trống góc dưới trái).
- Trang XSLT: số tiền và ngày theo kiểu Việt Nam (`xsl:decimal-format`, `1.095.000`, `dd/MM/yyyy`); thêm `lang="vi"`, vùng `<main>` và sửa thứ bậc tiêu đề.
  axe-core quét lại 17 trang (kể cả 2 trang XSLT) × sáng/tối × máy tính/điện thoại = 68 lượt: **0 vi phạm**.
- Slide thuyết trình: thay ảnh chụp mới, cập nhật số liệu kiểm thử (83 test thủ công, 236 kiểm tra tự động, 13 lỗi đã sửa).

