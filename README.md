# S-Studio

**Xem và bàn giao mô hình IFC trên Windows, giao diện tiếng Việt, không cần cài thêm phần mềm nào.**

### [⬇ Tải S-Studio 1.1](https://github.com/steve-trantn/Sstudio/releases/download/v1.1/S-Studio_1.1.zip) &nbsp;(265 MB, Windows 10/11 64 bit)

![Giao diện S-Studio: mô hình tuyến đường trên nền ảnh bay](docs/giao_dien.jpg)

| | |
|---|---|
| **Xem mô hình** | Cây cấu trúc, thuộc tính, ẩn / hiện, bóng mờ, độ trong suốt từng lớp |
| **Kiểm tra nhanh** | Mặt cắt, đo tọa độ, cao độ, chiều dài |
| **Ảnh bay** | Lấy ảnh nền theo tỉnh, phủ ảnh lên địa hình, cắt địa hình theo công trình, xuất IFC có ảnh |
| **Bàn giao** | Gộp nhiều mô hình, xuất HTML 3D bấm đúp là xem, kiểm IFC trước khi giao |


## Chạy

- Giải nén cả tệp zip, bấm đúp S-Studio.exe. Giữ nguyên cả thư mục, không tách riêng tệp .exe.
- Lần đầu Windows có thể báo "Windows protected your PC" (phần mềm chưa ký số): bấm More info > Run anyway.

## 1. Ảnh nền (cần mạng)

- Chọn tỉnh, khoanh vùng trên bản đồ, Tải ảnh, rồi Lưu ra file hoặc Chèn vào CAD đang mở (ZWCAD / AutoCAD).
- Nền Google / Esri cần khoá riêng của bạn. Đọc "Điều kiện dùng ảnh" trước khi đưa vào hồ sơ.

## 2. Dán ảnh, gộp mô hình

- Thêm các tệp IFC, chọn ảnh bay (GeoTIFF, hoặc .jpg kèm .jgw cùng tên), chọn lớp địa hình.
- "Dán ảnh và gộp mô hình": ra tệp .glb. "Xuất IFC có ảnh": ra tệp _ANH.ifc trong thư mục IFC_CO_ANH.
- "Độ nét": Nét (bằng ảnh gốc, tệp lớn nhất), Vừa (ô 30 cm), Nhẹ (ô 50 cm).
- "Chia tệp": Mỗi km một tệp, Một tệp duy nhất, hoặc Nhiều tệp nhỏ (khi phần mềm xem IFC mở tệp lớn bị trống khung).
- "Cắt địa hình theo IFC": chọn IFC công trình, điền khoảng rộng thêm (m). Địa hình và ảnh chỉ giữ phần quanh công trình đó, tệp gốc không bị sửa.
- Địa hình lớn: điền "Làm thử ô (m)", ví dụ 300, để thử trước.
- IFC có khai báo tọa độ (IfcMapConversion) thì tự dời, xoay về đúng vị trí thật.
- Ảnh phải cùng kinh tuyến trục với IFC.
- IFC chỉ lưu màu từng tam giác nên soi gần sẽ kém nét hơn ảnh gốc.

## 3. Xem IFC

Mở: "Mở IFC" (chọn được nhiều tệp). "Gần đây" mở lại nhanh. "Dự án" đặt tên cho bộ tệp đang mở.  
Chuột: trái xoay, giữa kéo, lăn phóng vào chỗ con trỏ. Bấm đối tượng để xem thuộc tính bên phải; muốn tới gần thì chuột phải > Zoom tới (hoặc bấm đúp trên cây)  
(bấm đúp một dòng để chép). Giữ Ctrl rồi bấm để chọn nhiều.  
Bên trái: cây cấu trúc (có ô Tìm) và danh sách Lớp.  

"Tốc độ mở" (góc phải): Tự động, Nhẹ (không hiện cốt thép) hoặc Đầy đủ (hiện hết chi tiết). Góc dưới ghi card đồ họa đang dùng.  
Tệp đã mở được lưu sẵn trong máy (tối đa 8 mô hình, 2 GB), lần sau mở lại rất nhanh; xoá ở menu "Tốc độ mở".  

Thanh công cụ:

- 3D, Bằng, Đứng, Bên: các góc nhìn.
- Ẩn, Chỉ hiện, Hiện hết (hiện lại mọi thứ, bỏ cả làm mờ và trong suốt). "Bóng mờ": phần đã ẩn vẫn hiện mờ.
- Tọa độ, Đo dài, Xóa đo: đo trên mô hình, tự bắt đỉnh gần nhất.
- Mặt cắt: cắt ngang tuyến, dọc tuyến hoặc cắt bằng; kéo thanh trượt; "Đảo phía" để đổi phần giữ lại.
- Phủ ảnh: phủ ảnh bay gốc lên địa hình để xem và chụp cho rõ. Lần đầu mất vài phút, lần sau mở là có ngay.
- Chụp ảnh: lưu khung nhìn ra PNG / JPG. Bảng, Toàn khung: rộng chỗ xem.
Chuột phải lên mô hình: zoom tới, ẩn, chỉ hiện, ẩn cả lớp, đặt mặt cắt theo mặt đó, độ trong suốt, chép GlobalId.  

## 4. Xuất HTML 3D

- Ra một tệp .html, người nhận bấm đúp là xem được bằng trình duyệt, không cần phần mềm.

## Kiểm IFC

- Thêm tệp hoặc cả thư mục, bấm "Kiểm IFC". Ra báo cáo HTML và CSV, không sửa tệp IFC. Chọn được BEP (.docx) để đối chiếu.
- Kiểm: tệp dở dang, GlobalId trùng, thiếu màu, thuộc tính, tọa độ, đối tượng chồng khít, đường dẫn máy.
- Không kiểm va chạm, không so với bản vẽ.

## Ghi chú

- Có bản mới thì góc dưới bên trái hiện nút "Cập nhật". Bấm vào, phần mềm tải về, đóng rồi tự mở lại.
- Máy có hai card đồ họa: phần mềm tự chọn card rời (đổi ở Cài đặt Windows > Hiển thị > Đồ họa).
- Mô hình .glb làm bằng bản cũ hơn có thể thiếu thông tin IFC.

## Liên hệ

**Ứng dụng AI vào công việc của doanh nghiệp:** đào tạo AI, làm app theo yêu cầu, triển khai BIM hạ tầng. S-Studio là một app được làm theo cách này.

Nguyên (Steve Tran) · 0987 779 228 · [Facebook](https://web.facebook.com/s.trantrungnguyen)
