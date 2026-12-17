---
layout: epsilon_article
issue_slug: "so-12"
slug: "02-toan-hoc-va-phat-hien-anh-gia-mao"
section: "Toán học và đời sống"
title: "Toán học và Phát hiện ảnh giả mạo"
author: "Đặng Nguyễn Đức Tiến"
pages: "5–14"
year: 2016
lang: vi
permalink: /epsilon/so-12/toan-hoc-va-phat-hien-anh-gia-mao/
---

*Đặng Nguyễn Đức Tiến (DCU, Ireland)*

## Giới thiệu

Với sự phát triển của công nghệ chỉnh sửa ảnh trên máy tính và điện thoại, khái niệm "thấy mới tin" đối với hình ảnh không còn tuyệt đối. Bài viết mở đầu loạt bài 2 kỳ giới thiệu tổng quan về ảnh giả mạo, quy trình giám định ảnh số và vai trò của toán học thông qua cuộc trao đổi giả định giữa Phóng viên (PV) và Chuyên gia giám định ảnh (GĐA).

## Phân loại ảnh gốc, ảnh chỉnh sửa và ảnh giả mạo

**Ảnh gốc** là dữ liệu thu nhận trực tiếp từ cảm biến máy ảnh, chưa qua bất kỳ phần mềm bên ngoài nào tác động. Mọi thao tác can thiệp sau khi trích xuất khỏi thiết bị chụp đều biến bức ảnh thành **ảnh đã chỉnh sửa** (ảnh sửa), được chia làm 3 nhóm:

1. **Nhóm 1 (không làm thay đổi thị giác):** thay đổi kích thước, thu nhỏ, hoặc nén lại dung lượng (ví dụ khi tải lên mạng xã hội).
   - Ảnh RAW từ cảm biến nếu được nén bằng phần mềm ngoài (JPEG, JPEG 2000...) sẽ tính là ảnh sửa.
   - Ảnh JPEG do chính phần mềm trên máy ảnh/điện thoại nén ngay lúc chụp vẫn là ảnh gốc (nén 1 lần). Nếu nén lại lần thứ 2 trở đi bằng phần mềm khác thì chắc chắn là ảnh sửa. Do đó, phát hiện số lần nén là bước rất quan trọng trong giám định.
2. **Nhóm 2 (làm đẹp thẩm mỹ):** tăng giảm độ sáng, cân bằng màu sắc, lọc màu... nhưng giữ nguyên nội dung cảnh vật.
3. **Nhóm 3 (thay đổi nội dung):** xoá đối tượng, cắt ghép thêm chi tiết (như bức ảnh lịch sử chụp tướng Grant năm 1864 ghép từ 3 ảnh khác nhau, hay vụ nhiếp ảnh gia Narciso Contreras xoá máy quay phim năm 2013 khiến Associated Press ngừng hợp tác).

Tùy lĩnh vực mà mức độ chấp nhận khác nhau: quảng cáo dùng nhiều nhóm 3, trong khi các cuộc thi nhiếp ảnh khắt khe có thể từ chối cả nhóm 1 hoặc giới hạn chặt nhóm 2. Ngoài ra, một bức ảnh "thật" về mặt kỹ thuật vẫn có thể không phản ánh sự thật nếu hiện trường được dàn dựng, hoặc ảnh được dựng hoàn toàn bằng đồ họa 3D máy tính (CGI, như tác phẩm của nghệ sĩ Mateusz Wielgus).

## Ba hướng tiếp cận phát hiện ảnh chỉnh sửa

1. **Kiểm tra siêu dữ liệu (Exif) và tính nhất quán:** đọc thông tin máy ảnh, thời gian chụp, khẩu độ, tên phần mềm chỉnh sửa (ví dụ Adobe Photoshop) hoặc đối chiếu tỉ lệ khung hình (Exif ghi 4:3 nhưng ảnh thực tế là 16:9). Tuy nhiên, Exif có thể bị sửa đổi có chủ ý.
2. **Bắt lỗi vật lý và ánh sáng:** tìm mâu thuẫn về đổ bóng, phản xạ, tỉ lệ kích thước do người ghép ảnh thường xử lý trên mặt phẳng 2D thay vì không gian 3D.
3. **Giám định ảnh (Image Forensics):** truy vết các dấu hiệu toán học và vật lý đặc trưng còn sót lại từ cảm biến, quang học ống kính, lượng tử hóa nén ảnh, bộ lọc... để tái dựng lịch sử tạo ảnh kèm độ tin cậy định lượng (ví dụ xác suất $$X\%$$ theo phương pháp $$A$$, $$Y\%$$ theo phương pháp $$B$$) chứ không chỉ phán đoán cảm tính.

## Sử dụng ảnh làm bằng chứng và vai trò của toán học

Để ảnh hoặc video có giá trị pháp lý trước tòa, trước hết phải đảm bảo tính toàn vẹn dữ liệu bằng các hàm băm mật mã (như SHA), sau đó kết hợp nhiều kỹ thuật giám định định lượng. Việc lấy ảnh chất lượng cao, chưa nén lại nhiều lần (tránh lấy lại từ video đã nén trên mạng) giúp bảo toàn dấu vết giám định.

Toán học giữ vai trò cốt lõi trong việc mô hình hóa quá trình tạo ảnh, xấp xỉ nhiễu cảm biến và xây dựng các độ đo kiểm định giả thuyết. Chẳng hạn:
- **Phát hiện nén nhiều lần:** phân tích phân bố chữ số đầu tiên của các hệ số biến đổi Cosine rời rạc (DCT) theo **luật Benford** (đã giới thiệu ở Epsilon số 5).
- **Vụ án ám sát Tổng thống John F. Kennedy (22/11/1963) và bức ảnh Lee Harvey Oswald:** Nhiều ý kiến từng nghi ngờ bức ảnh Oswald cầm súng trường là giả dựa trên 4 điểm: hướng bóng dưới mũi và bóng toàn thân, kích thước cằm, tư thế đứng mất thăng bằng, và tỉ lệ chiều dài súng trên chiều cao cơ thể (tỉ lệ thực tế là $$0.6493$$ trong khi đo trên ảnh 2D là $$0.5824$$). Từ năm 2009 đến 2015, Hany Farid và cộng sự đã dựng mô hình toán học 3D đầy đủ kèm phân bố khối lượng cơ thể và mô phỏng ánh sáng tự nhiên, chứng minh cả 4 chi tiết trên hoàn toàn nhất quán về mặt vật lý và hình học chiếu phối cảnh, qua đó khẳng định bức ảnh là thật.

## Công cụ trực tuyến tham khảo

Bạn đọc có thể tự thử nghiệm phân tích Exif và kiểm tra ảnh qua một số công cụ trực tuyến được giới thiệu tại thời điểm xuất bản bài viết:

- `http://29a.ch/photo-forensics/`
- `http://www.imageforensic.org/`
- `http://fotoforensics.com/`
- `http://www.getghiro.org/`
