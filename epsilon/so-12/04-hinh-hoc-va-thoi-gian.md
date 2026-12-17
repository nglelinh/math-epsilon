---
layout: epsilon_article
issue_slug: "so-12"
slug: "04-hinh-hoc-va-thoi-gian"
section: "Toán học & Vật lý"
title: "Hình học và Thời gian"
author: "Nguyễn Ái Việt"
pages: "23–35"
year: 2016
lang: vi
permalink: /epsilon/so-12/hinh-hoc-va-thoi-gian/
---

*Nguyễn Ái Việt (Viện Công nghệ Thông tin, Đại học Quốc gia Hà Nội)*

## Mở đầu

Bài viết [1] giới thiệu cách thời gian được đưa vào hình học hiện đại để trở thành **hình học không-thời gian** (hình học Minkowski) và vai trò của nó trong vật lý cũng như công nghệ hiện đại. Trong hình học Euclid truyền thống, thời gian là đại lượng bên ngoài, độc lập với không gian. Khi chuyển động với vận tốc lớn gần bằng vận tốc ánh sáng, quan niệm này sụp đổ và đòi hỏi một cấu trúc hình học mới.

## Phép cộng vận tốc cổ điển và nghịch lý ánh sáng

Trong cơ học cổ điển, nếu một đoàn tàu chạy với vận tốc $$v = 60\text{ km/h}$$, hành khách đi bộ trên tàu với vận tốc $$v' = 3\text{ km/h}$$ và bắn viên đạn vận tốc $$2000\text{ km/h}$$ thì vận tốc tổng hợp đối với người đứng trên sân ga đơn giản là phép cộng đại số các vận tốc.

Tuy nhiên, xét nguồn sáng đặt trên đoàn tàu chuyển động với vận tốc $$v$$, phát ra tia sáng có vận tốc $$c \approx 300\,000\text{ km/s}$$. Theo nguyên lý cộng vận tốc cổ điển, người trên sân ga phải đo được vận tốc ánh sáng là $$c + v$$, nhưng thực tế lại không phải vậy.

## Thí nghiệm Michelson–Morley và phép biến đổi Lorentz

Năm 1887, thí nghiệm **Michelson–Morley** chứng minh ánh sáng truyền theo mọi phương với vận tốc không đổi $$c$$, hoàn toàn không phụ thuộc vào chuyển động của nguồn sáng hay người quan sát. Để giải thích kết quả này, Hendrik Lorentz (cùng đóng góp của Poincaré và Einstein) chỉ ra rằng thời gian và không gian đo được bởi hai người quan sát chuyển động tương đối với nhau (tọa độ $$(t, x)$$ trên sân ga và $$(t', x')$$ trên tàu) liên hệ qua **phép biến đổi Lorentz**:

$$x' = \beta(-vt + x), \qquad t' = \beta\left(t - \frac{v}{c^2}x\right), \tag{1}$$

trong đó $$\beta = \frac{1}{\sqrt{1 - v^2/c^2}}$$ là hệ số Lorentz. Phép biến đổi (1) bảo toàn đại lượng bất biến

$$x^2 - c^2 t^2 = x'^2 - c^2 t'^2. \tag{2}$$

Khi đại lượng bất biến này bằng $$0$$, đối tượng chuyển động với vận tốc ánh sáng trong cả hai hệ quy chiếu:

$$u = \frac{x}{t} = u' = \frac{x'}{t'} = c. \tag{3}$$

Từ (1) suy ra công thức cộng vận tốc tương đối tính:

$$\frac{x'}{t'} = \frac{-v + x/t}{1 - \frac{v}{c^2}\frac{x}{t}}, \tag{4}$$

hay viết tường minh theo $$u = x/t$$ và $$u' = x'/t'$$:

$$u' = \frac{-v + u}{1 - \frac{v}{c^2}u}, \qquad u = \frac{u' + v}{1 + \frac{v}{c^2}u'}. \tag{5}$$

Khi vận tốc rất nhỏ so với $$c$$ ($$v/c^2 \approx 0$$), ta thu lại công thức cộng vận tốc cổ điển $$u = u' + v$$. Khái niệm "thời gian địa phương" của Lorentz được Henri Poincaré đánh giá là một trong những ý tưởng tài tình nhất.

## Hệ quy chiếu và bất biến

### Biến đổi tọa độ không gian

Trong mặt phẳng Euclid, khi quay hệ trục tọa độ đi một góc $$\theta$$, tọa độ điểm $$P(x_1, x_2)$$ chuyển thành $$(x_1', x_2')$$ theo công thức

$$x_1' = \cos\theta\, x_1 + \sin\theta\, x_2, \qquad x_2' = \sin\theta\, x_1 - \cos\theta\, x_2, \tag{6}$$

và khoảng cách từ gốc tọa độ (cũng như giữa hai điểm $$P, Q$$ bất kỳ) là bất biến:

$$OP^2 = x_1^2 + x_2^2 = x_1'^2 + x_2'^2. \tag{7}$$

![Hình 1 — Phép quay không gian bảo toàn khoảng cách](/public/epsilon/so-12/figures/fig04-1.svg)

Tổng quát trong không gian Euclid $$n$$ chiều có $$\frac{n(n-1)}{2}$$ phép quay độc lập. Khả năng áp dụng hình học Euclid gắn liền với tính đồng nhất và đẳng hướng của không gian vật lý; khi có trường hấp dẫn mạnh làm cong không gian, ta phải chuyển sang hình học Riemann.

### Hệ quy chiếu và phép quay hyperbole

Khi ghép thêm thời gian thành 4 tọa độ, bất biến khoảng cách Euclid được thay bởi **bất biến khoảng không-thời gian** giữa hai sự kiện $$(x_1, x_2, x_3, t)$$ và $$(y_1, y_2, y_3, \tau)$$:

$$ds^2 = (y_1 - x_1)^2 + (y_2 - x_2)^2 + (y_3 - x_3)^2 - c^2(\tau - t)^2. \tag{8}$$

Trong không gian 3 chiều, có 3 phép quay không gian và 3 phép biến đổi Lorentz độc lập. Poincaré nhận ra phép biến đổi Lorentz chính là **phép quay hyperbole** trong mặt phẳng $$(ct, x)$$:

$$ct' = \cosh\theta\, ct - \sinh\theta\, x, \qquad x' = -\sinh\theta\, ct + \cosh\theta\, x. \tag{9}$$

Liên hệ với công thức De Moivre $$e^{i\theta} = \cos\theta + i\sin\theta$$ (10), khi xét biến thuần ảo $$\zeta = -i\theta$$ ta có:

$$e^{\zeta} = \cosh\zeta + \sinh\zeta, \tag{11}$$

$$\cosh x = \frac{e^x + e^{-x}}{2}, \qquad \sinh x = \frac{e^x - e^{-x}}{2}, \tag{12}$$

thỏa mãn đồng nhất thức hyperbole

$$\cosh^2\zeta - \sinh^2\zeta = 1. \tag{13}$$

Nhờ (13), khoảng không-thời gian $$x^2 - c^2 t^2$$ bất biến qua phép biến đổi (9), và phép biến đổi Lorentz (1) ứng với tham số góc hyperbole $$\theta$$ xác định bởi

$$\tanh\theta = \frac{\sinh\theta}{\cosh\theta} = \frac{v}{c}. \tag{14}$$

## Không gian Minkowski

Năm 1907, Hermann Minkowski thống nhất không gian và thời gian thành không gian 4 chiều với tọa độ $$(x_1, x_2, x_3, x_0 = ct)$$ và mêtric bất biến

$$ds^2 = dx_1^2 + dx_2^2 + dx_3^2 - dx_0^2. \tag{15}$$

Chỉ một dấu trừ trước $$dx_0^2$$ tạo nên sự khác biệt căn bản so với $$\mathbb{R}^4$$ Euclid (tương đương việc xem chiều thời gian như một chiều ảo $$ict$$). Cấu trúc Minkowski thống nhất các đại lượng vật lý 3 chiều thành các vector 4 chiều:

1. **Vector năng–xung lượng:** mở rộng động lượng $$\vec{p} = m\vec{v}$$ thành $$\vec{p} = (p_1, p_2, p_3, p_0) = (p_x, p_y, p_z, E)$$, đặt nền tảng cho cơ học lượng tử tương đối tính.
2. **Thống nhất điện trường và từ trường:** biểu diễn $$\vec{E} = (E_x, E_y, E_z)$$ và $$\vec{B} = (B_x, B_y, B_z)$$ qua vector thế năng điện từ 4 chiều $$\vec{A} = (A_1, A_2, A_3, A_0)$$:

   $$\vec{E} = (F_{01}, F_{02}, F_{03}), \quad \vec{B} = (F_{12}, F_{23}, F_{31}), \quad F_{\mu\nu} = -F_{\nu\mu} = \partial_\mu A_\nu - \partial_\nu A_\mu, \tag{16}$$

   khiến các phương trình Maxwell thu gọn thành phương trình sóng đối với $$A_\mu$$:

   $$\left(\frac{\partial^2}{\partial x^2} + \frac{\partial^2}{\partial y^2} + \frac{\partial^2}{\partial z^2} - \frac{1}{c^2}\frac{\partial^2}{\partial t^2}\right) A_\mu = 0. \tag{17}$$

Từ không gian Minkowski, Einstein tiến tới thuyết tương đối rộng (1915) trên không gian Riemann cong, còn Dirac và Yang–Mills phát triển các phương trình nền tảng của vật lý hạt hiện đại.

## Hình học không-thời gian và thực tế

### Công thức năng lượng của Einstein

Bất biến của vector năng–xung lượng trong không gian Minkowski cho ta (với bất biến Casimir của nhóm Poincaré theo E. P. Wigner [3]):

$$p^2 = p_1^2 + p_2^2 + p_3^2 - E^2 = -m^2 c^4, \tag{18}$$

tức là trong hệ tọa độ Descartes:

$$E = \sqrt{m^2 c^4 + p_x^2 + p_y^2 + p_z^2}. \tag{19}$$

Khi xung lượng bằng $$0$$ (vật đứng yên), ta thu được công thức nổi tiếng

$$E = mc^2, \tag{20}$$

giải thích nguồn năng lượng khổng lồ giải phóng trong phản ứng phân hạch (1938) và nhiệt hạch, đồng thời đặt ra bài toán đạo đức khoa học khi công thức này bị ứng dụng vào vũ khí hạt nhân.

### Quan niệm mới về thời gian, khoảng cách và tính đồng thời

Trong không gian Minkowski, **tính đồng thời** phụ thuộc vào hệ quy chiếu: một tia sáng phát ra từ giữa toa tàu đang chạy sẽ chạm hai đầu toa tàu cùng lúc đối với người trên tàu, nhưng đối với người đứng trên sân ga thì tia sáng chạm đuôi tàu sớm hơn vì đuôi tàu tiến lại gần nguồn sáng còn đầu tàu lùi ra xa.

![Hình 2 — Tính đồng thời phụ thuộc vào hệ quy chiếu](/public/epsilon/so-12/figures/fig04-2.svg)

Tương tự, thời gian trôi đi và độ dài vật thể cũng co giãn giữa các hệ quy chiếu khác nhau (nghịch lý anh em sinh đôi, hay mô hình hóa câu chuyện Từ Thức gặp tiên), nhưng **quan hệ nhân quả** luôn được bảo toàn trong mọi hệ quy chiếu.

### Công nghệ GPS và mở rộng không-thời gian

Hệ thống định vị toàn cầu GPS gồm 24 vệ tinh chuyển động ở độ cao khoảng $$20\,000\text{ km}$$ với vận tốc $$14\,000\text{ km/h}$$. Theo thuyết tương đối hẹp, đồng hồ trên vệ tinh chạy chậm hơn khoảng $$7\text{ }\mu\text{s/ngày}$$ (bài viết ghi ngược dấu ở câu đầu nhưng tổng kết lại hiệu ứng hấp dẫn làm đồng hồ vệ tinh chạy nhanh hơn $$45\text{ }\mu\text{s/ngày}$$, tổng cộng nhanh hơn khoảng $$38\text{ }\mu\text{s/ngày}$$). Để đạt độ chính xác định vị $$15\text{ m}$$, sai số thời gian phải dưới $$50\text{ ns}$$; nếu bỏ qua hiệu chỉnh tương đối tính (hình học không-thời gian và hình học Riemann), sai số sẽ tích lũy khoảng $$10\text{ km}$$ mỗi ngày.

Ngày nay, các nghiên cứu vật lý lý thuyết còn mở rộng hình học không-thời gian với nhiều chiều không gian hơn, nhiều chiều thời gian hơn, cũng như khảo sát độ cong, độ xoắn và cấu trúc tôpô ở cả thang đo vũ trụ lẫn thang đo vi mô.

## Tài liệu tham khảo

1. Nguyễn Ái Việt, *Cấu trúc không thời gian: Tập 1. Thuyết tương đối hẹp và đối xứng không thời gian* (sẽ xuất bản).
2. E. Hecht, *American Journal of Physics*, 79(6) (2011), 591–600.
3. V. Bargmann, E. P. Wigner, *Proc. Natl. Acad. Sci.* 34(5) (1948), 211–223.
4. C. M. Will, *Stable clocks and general relativity* (1995), arXiv:gr-qc/9504017.
