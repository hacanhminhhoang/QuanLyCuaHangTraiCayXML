# Kịch bản quay video demo

Thời lượng mục tiêu: **9–11 phút**, một mạch, không cắt ghép. Người quay vừa thao tác vừa nói.
Mỗi cảnh ghi: **Làm** (thao tác) – **Nói** (lời thoại gợi ý) – **Cho thấy** (điều người xem phải nhìn được).

## A. Chuẩn bị (không quay)

1. Khôi phục dữ liệu mẫu, để video khớp với số liệu bên dưới:

   ```bash
   git checkout -- QuanLyCuaHangTraiCay/Data
   ```

2. SSMS: chạy `Database/QLCuaHangTraiCay.sql` (F5) để có CSDL `QLCuaHangTraiCay`. Dùng SQL Express thì sửa `appsettings.json`.
3. Visual Studio: mở `QuanLyCuaHangTraiCay.sln`, F5 một lần cho chắc chạy được, rồi dừng.
   Mở sẵn 4 tab trong VS: `Data/TraiCay.xml`, `Data/TraiCay.xsd`, `Data/NhaCungCap.xsd`, `Class/FileXml.cs` (hàm `Luu`).
4. Trình duyệt: cửa sổ 1600×900 trở lên, zoom 100 %, tắt thanh dấu trang, tắt thông báo hệ thống (Focus Assist).
5. Phần mềm quay: OBS Studio hoặc Xbox Game Bar (Win + Alt + R). Cài đặt khuyên dùng ở mục C.
6. Tài khoản: **admin / admin** (Quản lý), **binh / 123** (Nhân viên).

Số liệu mẫu cần nhớ: Xoài cát Hòa Lộc (TC001) giá 65.000 đ, tồn 48 kg, nhà cung cấp NCC002;
Cam sành (TC006) 35.000 đ, tồn 80 kg; Kiwi vàng (TC007) tồn 20 kg; có sẵn HD001, HD002, PN001.

## B. Các cảnh

### Cảnh 1 – Giới thiệu (0:00 – 0:40)
- **Làm:** Để màn hình Visual Studio, mở Solution Explorer, lần lượt chỉ vào `Class/`, `Pages/`, `Data/`.
- **Nói:** "Nhóm em gồm … làm đề tài Quản lý cửa hàng trái cây bằng ASP.NET Core Razor Pages. Dữ liệu nằm trong 9 file XML ở thư mục Data, mỗi file có lược đồ XSD; hiển thị bằng XSLT và đồng bộ được với SQL Server. Lớp FileXml.cs chứa toàn bộ thao tác với XML."
- **Cho thấy:** cấu trúc project, thư mục Data đủ `.xml`, `.xsd`, `.xslt`.

### Cảnh 2 – Đăng nhập (0:40 – 1:30)
- **Làm:** F5. Nhập `admin` / `sai` → báo lỗi. Nhập lại `admin` / `admin` → vào Tổng quan. Chuyển sang VS mở `Data/TaiKhoan.xml`.
- **Nói:** "Sai tên hay sai mật khẩu đều báo chung một câu. Mật khẩu không lưu dạng thường mà lưu chuỗi băm SHA-256 64 ký tự, XSD chỉ chấp nhận đúng dạng này."
- **Cho thấy:** thông báo lỗi; cột MatKhau toàn ký tự hex.

### Cảnh 3 – Tổng quan (1:30 – 1:55)
- **Làm:** Chỉ vào thẻ doanh thu, biểu đồ 7 ngày, danh sách sắp hết hàng. Dữ liệu mẫu chỉ có hóa đơn tháng 11 nên doanh thu tháng này đang là 0, biểu đồ trống: không sao, cảnh 6 sẽ quay lại.
- **Nói:** "Trang tổng quan đọc HoaDon.xml và TraiCay.xml vào DataTable rồi tính doanh thu bằng LINQ; trái cây tồn dưới 20 sẽ hiện ở danh sách sắp hết hàng."

### Cảnh 4 – Thêm, sửa, xóa và kiểm tra XSD (1:55 – 4:00)
1. **Thêm:** Trái cây → Thêm mới. Mã tự sinh **TC009**; nhập *Bưởi da xanh*, *Bến Tre*, *kg*, *60000*, *40*, nhà cung cấp *HTX Trái cây Cái Bè*. Lưu.
   Chuyển sang VS, `TraiCay.xml` báo file thay đổi → Yes → thấy phần tử `<TraiCay>` mới ở cuối.
   - **Nói:** "Hàm Them tạo phần tử bằng CreateElement, rồi hàm Luu kiểm tra XSD trên bộ nhớ, hợp lệ mới ghi file."
2. **Sửa:** sửa giá TC009 thành *62000* → Lưu → thông báo "Đã sửa".
3. **Dữ liệu sai bị chặn:** Nhà cung cấp → Sửa NCC001 → SĐT nhập `12345` → Lưu.
   Trang báo không hợp lệ theo `NhaCungCap.xsd`, ô SĐT tô đỏ; mở "Chi tiết kỹ thuật". Chuyển sang VS mở `NhaCungCap.xsd`, chỉ vào `pattern 0[0-9]{9}`;
   mở `NhaCungCap.xml` cho thấy số cũ vẫn nguyên.
   - **Nói:** "Trình duyệt không chặn, nhưng server kiểm tra XSD trước khi ghi nên file không bị ghi dữ liệu sai."
4. **Chặn xóa khi đang dùng:** Trái cây → Xóa **TC001** → báo đang được dùng trong ChiTietHoaDon.xml.
   Xóa **TC009** vừa thêm → thành công.
   - **Nói:** "XSD không kiểm tra khóa ngoại giữa các file, nên chương trình tự kiểm tra bằng hàm DangDuocDung."

### Cảnh 5 – Hiển thị bằng XSLT (4:00 – 4:40)
- **Làm:** Trái cây → **Xem bằng XSLT** (tab mới). Quay lại, gõ `Xoài` vào ô tìm → Xem bằng XSLT lần nữa → chỉ còn 1 dòng.
- **Nói:** "Một file DanhSach.xslt dùng chung cho mọi danh mục, nhận tham số tiêu đề và từ khóa."

### Cảnh 6 – Lập hóa đơn (4:40 – 6:00)
- **Làm:** Lập hóa đơn → khách *Phạm Thu Hà* → Xoài **2**, Cam sành **3** → tổng tạm hiện 235.000 đ → Lưu. Mã **HD003**.
  Bấm **In hóa đơn** (tab mới, trang XSLT). Quay về VS mở `TraiCay.xml`: tồn Xoài **48 → 46**, Cam **80 → 77**.
- **Nói:** "Đơn giá lấy lại từ TraiCay.xml ở server, không tin giá gửi từ trình duyệt. Chương trình kiểm tra tồn kho mọi dòng rồi mới ghi 3 file và trừ kho. Hóa đơn in bằng HoaDon.xslt, dùng hàm document() lấy tên khách và tên trái cây từ các file khác."
- **Cho thấy:** hóa đơn in có số tiền dạng 235.000, ngày dd/MM/yyyy; tồn kho đã giảm. Bấm **Tổng quan**: doanh thu hôm nay 235.000 đ, biểu đồ có cột hôm nay.

### Cảnh 7 – Nhập hàng (6:00 – 6:50)
- **Làm:** Nhập hàng → nhà cung cấp *HTX Trái cây Cái Bè* → Xoài **10** kg, giá nhập **50000** → Lưu → Phiếu nhập: có **PN002**. VS: tồn Xoài **46 → 56**.
- **Nói:** "Một phiếu chỉ gồm trái cây của đúng nhà cung cấp đó; lưu phiếu thì cộng tồn kho."

### Cảnh 8 – Đồng bộ SQL Server (6:50 – 8:20) *(cần SQL Server; không có thì bỏ cảnh này)*
1. Dữ liệu XML → bảng kiểm tra: 9 file đều **Hợp lệ**.
2. **Cập nhật CSDL từ XML** → xác nhận → thành công. SSMS: `SELECT * FROM HoaDon` → có **HD003**.
   - **Nói:** "Chương trình kiểm tra XSD cả 9 file, rồi trong một transaction xóa từ bảng con lên bảng cha và chèn lại bằng SqlBulkCopy."
3. SSMS: `UPDATE TraiCay SET DonGia = 70000 WHERE MaTC = 'TC001'`. Về web bấm **Tạo XML từ CSDL** → VS mở `TraiCay.xml`: giá Xoài thành **70000**.

### Cảnh 9 – RSS (8:20 – 8:45)
- **Làm:** Bấm **RSS bảng giá** ở thanh bên.
- **Nói:** "Nguồn tin RSS 2.0 công khai, tạo bằng RSS.xslt, chỉ ghi Còn hàng hoặc Hết hàng chứ không lộ số tồn."

### Cảnh 10 – Phân quyền (8:45 – 9:40)
- **Làm:** Đăng xuất → đăng nhập **binh / 123**. Thanh bên không có Nhân viên, Tài khoản, Dữ liệu XML; trang Hóa đơn không có nút Xóa.
  Gõ thẳng `/DuLieu` trên thanh địa chỉ → trang **Không có quyền**.
- **Nói:** "Phân quyền được kiểm tra ở server trong Program.cs, không chỉ ẩn menu."

### Cảnh 11 – Kết thúc (9:40 – 10:10)
- **Làm:** (tùy chọn) F12 → chế độ điện thoại để thấy giao diện co giãn. Mở lại Solution Explorer.
- **Nói:** "Hạn chế: ghi nhiều file XML chưa có transaction, mã giới hạn 999. Hướng phát triển: nhập file XML của nhà cung cấp có kiểm tra XSD. Cảm ơn thầy đã theo dõi."

Sau khi quay xong: chạy lại `git checkout -- QuanLyCuaHangTraiCay/Data` để trả dữ liệu mẫu.

## C. Cài đặt quay và dung lượng

- GitHub **từ chối file trên 100 MB** (tải qua giao diện web còn giới hạn 25 MB), nên video phải nhỏ hơn 100 MB mới đưa được vào thư mục `BaoCao`.
- OBS: Output → Recording, định dạng **MP4**, bộ mã **x264** (hoặc NVENC), **1920×1080, 30 fps**, chế độ CBR **1500 kbps**.
  10 phút ≈ 110 MB, nên hoặc giữ video dưới 9 phút, hoặc đặt 1200 kbps (10 phút ≈ 90 MB). Màn hình chữ tĩnh vẫn nét ở mức này.
- Quay xong mà vẫn quá 100 MB: nén lại bằng HandBrake, preset *Fast 1080p30*, chỉnh *Avg Bitrate* 1200.
- Đặt tên không dấu, không cách: `BaoCao/Demo_QuanLyCuaHangTraiCay.mp4`.
- Thu âm: tai nghe có micro, phòng yên tĩnh; nói chậm, tách từng cảnh bằng một nhịp nghỉ.
