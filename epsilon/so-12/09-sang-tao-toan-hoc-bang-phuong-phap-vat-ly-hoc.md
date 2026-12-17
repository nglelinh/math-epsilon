---
layout: epsilon_article
issue_slug: "so-12"
slug: "09-sang-tao-toan-hoc-bang-phuong-phap-vat-ly-hoc"
section: "Toán học & Vật lý"
title: "Sáng tạo toán học bằng phương pháp vật lý học"
author: "Nguyễn Ngọc Giang"
pages: "63–71"
year: 2016
lang: vi
permalink: /epsilon/so-12/sang-tao-toan-hoc-bang-phuong-phap-vat-ly-hoc/
---

*Nguyễn Ngọc Giang (TP. Hồ Chí Minh)*

## Giới thiệu

Bên cạnh các kỹ thuật sáng tạo bài toán thuần túy toán học (khái quát hóa, đặc biệt hóa, tương tự hóa, bài toán đảo...), mối liên hệ mật thiết giữa toán học với vật lý học và tin học mở ra một hướng tiếp cận độc đáo: mô hình hóa và giải các bài toán cực trị hình học bằng các nguyên lý vật lý (quang hình học, tĩnh học, cực tiểu thế năng).

## Bài toán Héron và các thể hiện thực tế

**Bài toán 1 (Bài toán Héron).** *Trong mặt phẳng, cho trước một đường thẳng $$d$$ và hai điểm $$A, B$$ ở cùng một phía đối với $$d$$. Trên $$d$$ hãy tìm một điểm $$C$$ sao cho tổng khoảng cách $$AC + BC$$ nhỏ nhất.*

Nhiều bài toán thực tế trong sách giáo khoa là các dạng phát biểu khác nhau của Bài toán 1:
- **Bài toán 2** (Toán 8): Đi từ $$A$$ đến bờ sông $$d$$ lấy nước rồi đi tới $$B$$ với đường đi ngắn nhất.
- **Bài toán 3** (Hình học 11 nâng cao): Chạy từ $$A$$ đến mép nước biển $$d$$ rồi chạy đến $$B$$ với tổng quãng đường ngắn nhất.
- **Bài toán 4–8:** Chọn bến lấy nước từ trại $$A$$ đến bếp $$B$$; đặt nhà ga trên đường sắt nối hai địa điểm $$A, B$$; đặt bến xe trên quốc lộ nối hai kho hàng; đặt tháp nước trên bờ kênh cấp cho hai khu dân cư; cuộc thi chạy từ $$A$$ đến hàng rào $$d$$ hái hoa rồi về $$B$$ trong thời gian ngắn nhất.

## Hai cách giải vật lý cho bài toán Héron

### Cách 1: Nguyên lý Fermat trong Quang hình học

Nguyên lý Fermat phát biểu rằng quang lộ (hoặc thời gian truyền) của ánh sáng giữa hai điểm là một cực trị (thường là cực tiểu). Xem chuyển động theo đường gấp khúc $$ACB$$ như tia sáng xuất phát từ $$A$$ phản xạ trên "gương phẳng" $$d$$ rồi đi qua $$B$$. Theo định luật phản xạ ánh sáng, điểm tới tối ưu $$C'$$ thỏa mãn góc tới bằng góc phản xạ: $$\angle AC'N = \angle NC'B$$ (trong đó $$C'$$ là giao điểm của $$A'B$$ với $$d$$, với $$A'$$ đối xứng $$A$$ qua $$d$$). $$\square$$

![Hình 1 — Giải bài toán Héron bằng định luật phản xạ ánh sáng](/public/epsilon/so-12/figures/fig09-1.svg)

### Cách 2: Cân bằng tĩnh học và cực tiểu thế năng

Xét một vòng $$C$$ không khối lượng trượt không ma sát dọc theo thanh ngang cứng $$d$$. Buộc hai sợi chỉ nhẹ không giãn vào $$C$$, luồn qua hai ròng rọc đặt tại $$A$$ và $$B$$, đầu kia treo hai vật nặng bằng nhau $$C_1 = C_2$$.

![Hình 2 — Mô hình cơ học với vòng trượt và ròng rọc](/public/epsilon/so-12/figures/fig09-2.svg)

Vì hệ đạt cân bằng khi thế năng cực tiểu (hai vật nặng treo thấp nhất có thể), tổng $$AC_1 \cdot C_1 + BC_2 \cdot C_2$$ đạt cực đại, tương đương $$AC \cdot C_1 + BC \cdot C_2$$ đạt cực tiểu. Tại vị trí cân bằng, hợp lực tác dụng lên vòng $$C$$ bằng không:

$$\vec{N} + \vec{T}_1 + \vec{T}_2 = \vec{0}.$$

Chiếu lên phương đường thẳng $$d$$ (do $$\vec{N} \perp d$$ và $$\lvert \vec{T}_1 \rvert = \lvert \vec{T}_2 \rvert$$), ta được

$$\lvert \vec{T}_1 \rvert \cos\alpha = \lvert \vec{T}_2 \rvert \cos\beta \implies \alpha = \beta.$$

## Khái quát hóa bài toán Héron

**Bài toán 9.** *Trong mặt phẳng, cho đường thẳng $$d$$ và hai điểm $$A, B$$ cùng phía đối với $$d$$. Cho hai số dương $$m, M$$. Tìm $$C \in d$$ sao cho $$m \cdot AC + M \cdot BC$$ đạt giá trị nhỏ nhất.*

*Lời giải.* Thay hai vật nặng trong Cách 2 bởi $$m$$ và $$M$$. Điều kiện cân bằng theo phương ngang cho ta

$$m \cos\alpha = M \cos\beta \iff \frac{\cos\alpha}{\cos\beta} = \frac{M}{m}. \quad \square$$

**Bài toán 10.** *Bạn Tú đi từ $$A$$ với vận tốc $$v_1$$ đến bờ sông $$d$$ lấy nước rồi đi tiếp tới $$B$$ với vận tốc $$v_2$$. Tìm đường đi tốn ít thời gian nhất.*

*Lời giải.* Áp dụng Bài toán 9 với $$m = \frac{1}{v_1}$$, $$M = \frac{1}{v_2}$$ (hoặc định luật khúc xạ/phản xạ tổng quát theo góc tới và góc phản xạ bổ phụ với $$\alpha, \beta$$), điều kiện cực tiểu là $$\frac{\cos\alpha}{\cos\beta} = \frac{v_1}{v_2}$$ (trong bản in ghi $$\frac{\sin\alpha}{\sin\beta} = \frac{v_1}{v_2}$$ nếu $$\alpha, \beta$$ đo với pháp tuyến). $$\square$$

## Điểm Fermat và bài toán trọng số Steiner

**Bài toán 11.** *Cho tam giác $$ABC$$. Tìm điểm $$X$$ sao cho $$AX + BX + CX$$ nhỏ nhất.*

*Lời giải cơ học.* Khi tất cả các góc của $$\triangle ABC$$ đều nhỏ hơn $$120^\circ$$, đặt ba ròng rọc tại $$A, B, C$$ trên bảng thẳng đứng, nối ba sợi chỉ tại điểm chung $$X$$ và treo ba vật nặng bằng nhau $$D_1, D_2, D_3$$. Khi cân bằng (thế năng cực tiểu, nên $$AX + BX + CX$$ nhỏ nhất), ba lực căng có độ lớn bằng nhau $$\lvert \vec{T}_1 \rvert = \lvert \vec{T}_2 \rvert = \lvert \vec{T}_3 \rvert$$ và $$\vec{T}_1 + \vec{T}_2 + \vec{T}_3 = \vec{0}$$, do đó đôi một tạo với nhau góc $$120^\circ$$. (Nếu tam giác có một góc $$\ge 120^\circ$$, chẳng hạn tại $$A$$, thì điểm tối ưu trùng với đỉnh $$A$$.) $$\square$$

![Hình 3 — Mô hình ròng rọc tìm điểm Fermat](/public/epsilon/so-12/figures/fig09-3.svg)

**Bài toán 12 (Vấn đề trọng số Steiner).** *Cho $$n$$ điểm $$A_1, A_2, \dots, A_n$$ trong mặt phẳng với các trọng số dương $$W_1, W_2, \dots, W_n$$. Tìm điểm $$P$$ sao cho tổng*

$$l = W_1 PA_1 + W_2 PA_2 + \dots + W_n PA_n$$

*đạt giá trị nhỏ nhất.*

*Lời giải cơ học.* Khoan các lỗ tại $$A_1, \dots, A_n$$ trên một mặt bàn nằm ngang cách mặt đất độ cao $$h$$. Buộc $$n$$ sợi chỉ chung tại điểm $$P$$ trên mặt bàn, luồn qua các lỗ và treo các vật nặng tương ứng $$W_1, \dots, W_n$$ ở độ cao $$h_i$$ so với mặt đất (chiều dài đoạn dây rủ xuống dưới mặt bàn là $$l_i = h - h_i$$).

![Hình 4 — Mô hình trọng số Steiner với n = 5](/public/epsilon/so-12/figures/fig09-4.svg)

Tổng thế năng của hệ là $$\sum W_i h_i$$. Vì chiều dài mỗi dây cố định nên $$C = \sum W_i(PA_i + l_i)$$ là hằng số, suy ra

$$\sum W_i PA_i = C - \sum W_i(h - h_i) = \left(C - \sum W_i h\right) + \sum W_i h_i.$$

Do đó, tại vị trí cân bằng tĩnh học của hệ (thế năng $$\sum W_i h_i$$ nhỏ nhất), tổng $$l = \sum W_i PA_i$$ đạt cực tiểu. (Hiện nay vẫn chưa có lời giải đại số/hình học đóng tổng quát cho bài toán trọng số Steiner.) $$\square$$

**Bài toán 13 (Ứng dụng thực tế của Bài toán 12).** *Cho tam giác không tù $$ABC$$ là ba địa điểm nhận sản phẩm với khối lượng tương ứng $$m, n, p$$. Đặt nhà máy ở đâu để tổng chi phí vận chuyển (tỉ lệ thuận với tích khối lượng và quãng đường) là nhỏ nhất?*

## Bài toán xây cầu qua sông song song

**Bài toán 14 (Hình học 11 nâng cao).** *Hai thôn $$A, B$$ nằm ở hai bên một con sông có hai bờ là hai đường thẳng song song. Xây cầu $$MN$$ vuông góc với bờ sông sao cho $$AM + BN$$ ngắn nhất.*

**Bài toán 15 (Mở rộng).** *Trên hai bờ sông song song $$d_1, d_2$$ có 5 khu dân cư: $$A_1, A_2, A_3$$ ở một bên và $$B_1, B_2$$ ở bên kia. Xây cầu $$CD$$ vuông góc với bờ sông sao cho tổng khoảng cách $$A_1C + A_2C + A_3C + B_1D + B_2D$$ nhỏ nhất.*

![Hình 5 — Mô hình thanh trượt CD vuông góc với hai bờ sông song song](/public/epsilon/so-12/figures/fig09-5.svg)

*Lời giải cơ học.* Đặt thanh cứng $$CD$$ trượt không ma sát và luôn vuông góc với hai đường ray song song $$d_1, d_2$$. Luồn 5 sợi chỉ qua các ròng rọc tại $$A_1, A_2, A_3, B_1, B_2$$ buộc vào $$C$$ và $$D$$ với 5 vật nặng bằng nhau. Tại vị trí cân bằng, hợp lực bằng không:

$$\vec{T}_1 + \vec{T}_2 + \vec{T}_3 + \vec{T}_4 + \vec{T}_5 + \vec{N}_1 + \vec{N}_2 = \vec{0}.$$

Chiếu lên phương song song với $$d_1, d_2$$ (do $$\vec{N}_1, \vec{N}_2 \perp d_1, d_2$$ và các lực căng bằng nhau), ta thu được điều kiện cân bằng:

$$\cos\alpha_1 + \cos\alpha_2 + \cos\alpha_3 + \cos\beta_1 + \cos\beta_2 = 0, \tag{1}$$

trong đó các góc được đo theo chiều ngược kim đồng hồ với $$0 \le \alpha_i \le \pi$$ ($$i=1,2,3$$) và $$\pi \le \beta_j \le 2\pi$$ ($$j=1,2$$).

- Với Bài toán 14 (mỗi bên 1 thôn), đẳng thức (1) trở thành $$\cos\alpha + \cos\beta = 0 \implies \beta = \pi + \alpha$$, tức là $$AC \parallel BD$$, trùng với lời giải phép tịnh tiến quen thuộc. $$\square$$

![Hình 6 — Trường hợp mỗi bờ một khu dân cư: AC song song BD](/public/epsilon/so-12/figures/fig09-6.svg)

## Bài tập luyện tập

**Bài toán 16.** *Cho hai điểm $$A, B$$ nằm khác phía đối với đường thẳng $$d$$ và hai vận tốc $$u, v$$. Tìm thời gian nhỏ nhất để đi từ $$A$$ tới $$B$$, biết vận tốc từ $$A$$ tới $$d$$ là $$u$$ và từ $$d$$ tới $$B$$ là $$v$$.*

**Bài toán 17.** *Có hai kho chứa xăng hình tròn ở cùng một phía đối với đường quốc lộ. Hãy xác định vị trí đặt trạm bơm bên đường quốc lộ sao cho tổng độ dài đường ống nối tới hai bồn xăng là ngắn nhất.*

## Tài liệu tham khảo

1. Nguyễn Bá Đô, Đặng Hùng Thắng, Hoàng Văn Trung (2005), *Một số vấn đề toán học chưa giải quyết được*, Nhà xuất bản Giáo dục.
2. Tạp chí *Vật lý và Tuổi trẻ*.
3. Tạp chí *Tin học và Nhà trường*.
4. Tạp chí *Kvant*.
