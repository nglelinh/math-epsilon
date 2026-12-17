---
layout: epsilon_article
issue_slug: "so-16"
slug: "11-mot-so-bat-dang-thuc-dien-tich-trong-tam-giac"
section: "Hình học"
title: "Một số bất đẳng thức diện tích trong tam giác"
author: "Trần Quang Hùng"
pages: "140–147"
year: 2019
lang: vi
permalink: /epsilon/so-16/mot-so-bat-dang-thuc-dien-tich-trong-tam-giac/
---

*Trần Quang Hùng, Hà Nội*

## Tóm tắt

Trong bài viết này chúng tôi sẽ thiết lập những bất đẳng thức về diện tích trong tam giác. Các bài toán này chủ yếu thuộc về phần các hệ thức lượng trong tam giác. Tuy nhiên chúng tôi lại giải quyết các bài toán này dựa trên một số kiến thức bất đẳng thức đại số đơn giản hoặc các kiến thức về hình học thuần túy, phù hợp với chương trình hình học cấp THCS ở Việt Nam.

**Bài toán 1.** Cho tam giác $$ABC$$ và $$X, Y, Z$$ là các điểm bất kỳ trên đoạn $$BC, CA, AB$$. Chứng minh rằng

$$\frac{1}{S_{AYZ}} + \frac{1}{S_{BZX}} + \frac{1}{S_{CXY}} \geqslant \frac{3}{S_{XYZ}}.$$

![Tam giác ABC với các điểm X, Y, Z trên các cạnh BC, CA, AB](/public/epsilon/so-16/figures/fig11-1.svg)

*Lời giải.* Đặt $$\frac{BX}{BC} = x$$, $$\frac{CY}{CA} = y$$, $$\frac{AZ}{AB} = z$$, $$S_{ABC} = S$$ thì $$0 < x, y, z < 1$$. Ta có

$$\frac{S_{AYZ}}{S} = z(1 - y), \quad \frac{S_{BZX}}{S} = x(1 - z), \quad \frac{S_{CXY}}{S} = y(1 - x).$$

Do đó $$S_{XYZ} = S - S_{AYZ} - S_{BZX} - S_{CXY} = S - S(z(1 - y) + x(1 - z) + y(1 - x)) = S(xyz + (1 - x)(1 - y)(1 - z))$$. Ta cần chứng minh

$$\begin{aligned}
&\frac{1}{S_{AYZ}} + \frac{1}{S_{BZX}} + \frac{1}{S_{CXY}} \geqslant \frac{3}{S_{XYZ}} \\
&\iff \frac{S}{z(1 - y)} + \frac{S}{x(1 - z)} + \frac{S}{y(1 - x)} \geqslant \frac{3S}{xyz + (1 - x)(1 - y)(1 - z)} \\
&\iff \frac{xy}{1 - y} + \frac{yz}{1 - z} + \frac{zx}{1 - x} \geqslant \frac{3}{1 + \frac{(1 - x)(1 - y)(1 - z)}{xyz}}.
\end{aligned}$$

Đặt $$\frac{1 - x}{x} = a > 0$$, $$\frac{1 - y}{y} = b > 0$$, $$\frac{1 - z}{z} = c > 0$$ ta đưa về chứng minh bất đẳng thức đại số

$$\frac{1}{(a + 1)b} + \frac{1}{(b + 1)c} + \frac{1}{(c + 1)a} \geqslant \frac{3}{1 + abc}.$$

Thật vậy ta có

$$\begin{aligned}
(1 + abc)\left(\frac{1}{b(1 + a)} + \frac{1}{c(1 + b)} + \frac{1}{a(1 + c)}\right) + 3 &= \frac{1 + abc + b + ab}{b + ab} + \frac{1 + abc + c + bc}{c + bc} + \frac{1 + abc + a + ca}{a + ca} \\
&= \frac{1 + b}{ab + b} + \frac{1 + c}{bc + c} + \frac{1 + a}{ca + a} + \frac{a(c + 1)}{a + 1} + \frac{b(a + 1)}{b + 1} + \frac{c(b + 1)}{c + 1} \\
&\geqslant \frac{3}{\sqrt[3]{abc}} + 3\sqrt[3]{abc} \geqslant 6.
\end{aligned}$$

Do đó $$\frac{1}{(a + 1)b} + \frac{1}{(b + 1)c} + \frac{1}{(c + 1)a} \geqslant \frac{3}{1 + abc}$$. Ta có điều phải chứng minh. $$\square$$

*Nhận xét.* Bất đẳng thức đại số

$$\frac{1}{(a + 1)b} + \frac{1}{(b + 1)c} + \frac{1}{(c + 1)a} \geqslant \frac{3}{1 + abc}$$

sử dụng trong bài toán trên cũng là một bất đẳng thức đại số kinh điển ở trong thập niên trước. Nó đã xuất hiện trong cuộc thi Balkan 2006 và tạp chí Crux, xem [1]. Bất đẳng thức hình học trong bài toán trên là một thể hiện hình học đặc sắc của bất đẳng thức đại số này.

Bài toán tiếp theo dưới đây là một bài toán cực trị hình học đẹp mắt, ứng dụng bất đẳng thức diện tích trên.

**Bài toán 2.** Cho tam giác $$ABC$$, giả sử có các điểm $$X, Y, Z$$ thuộc đoạn $$BC, CA, AB$$ sao cho các tam giác $$AYZ, BZX, CXY$$ có diện tích bằng nhau. Tìm vị trí $$X, Y, Z$$ sao cho diện tích tam giác $$XYZ$$ bé nhất.

*Lời giải.* Đặt $$S_{AYZ} = S_{BZX} = S_{CXY} = S_x$$ thì $$S_{XYZ} = S_{ABC} - 3S_x$$. Mặt khác theo bài trước thì

$$\frac{1}{S_{AYZ}} + \frac{1}{S_{BZX}} + \frac{1}{S_{CXY}} \geqslant \frac{3}{S_{XYZ}}.$$

Nên $$\frac{3}{S_x} \geqslant \frac{3}{S_{XYZ}}$$ suy ra $$S_{XYZ} \geqslant S_x = \frac{S_{ABC} - S_{XYZ}}{3}$$ do đó $$S_{XYZ} \geqslant \frac{3}{4}S_{ABC}$$. Dấu bằng xảy ra khi $$X, Y, Z$$ là trung điểm $$BC, CA, AB$$. $$\square$$

*Nhận xét.* Mặc dù bài toán này lời giải đơn giản vì sử dụng bài toán 1, nhưng rõ ràng đây là một bài toán cực trị hay nói cách khác là tối ưu trong hình học rất thú vị. Tác giả bài viết rất quan tâm tới lời giải nào cho bài toán này mà không sử dụng bài toán 1.

Một hệ quả cũng rất quan trọng khác của bài toán 1 là bài toán đã xuất hiện trong kỳ thi IMO năm 1966 ở dưới đây, các bạn hãy làm nó như một bài luyện tập.

**Bài toán 3 (IMO 1966, P6 [5]).** Cho $$ABC$$ là một tam giác. Lấy $$P, Q, R$$ là ba điểm lần lượt nằm trong các cạnh $$BC, CA, AB$$ của tam giác này. Chứng minh rằng ít nhất một trong các tam giác $$AQR, BRP, CPQ$$ có diện tích bé hơn hoặc bằng một phần tư diện tích của tam giác $$ABC$$.

**Bài toán 4.** Cho tam giác $$ABC$$ có diện tích $$S$$ và các số thực dương $$x, y, z$$. Đặt $$BC = a$$, $$CA = b$$, $$AB = c$$.

a) Chứng minh rằng $$xa^2 + yb^2 + zc^2 \geqslant 4\sqrt{xy + yz + zx}\,S$$.

b) Chứng minh rằng $$\sqrt{\frac{yz}{x}}a^2 + \sqrt{\frac{zx}{y}}b^2 + \sqrt{\frac{xy}{z}}c^2 \geqslant 4\sqrt{x + y + z}\,S$$.

![Tam giác ABC với đường cao AH](/public/epsilon/so-16/figures/fig11-2.svg)

*Lời giải.* a) Tam giác $$ABC$$ phải có ít nhất hai góc nhọn. Giả sử đó là $$B, C$$, vẽ đường cao $$AH$$ thì $$H$$ nằm giữa $$B, C$$. Ta có

$$\begin{aligned}
xa^2 + yb^2 + zc^2 &= xa^2 + y(HA^2 + HB^2) + z(HA^2 + HC^2) \\
&= xa^2 + (y + z)HA^2 + \frac{HB^2}{1/y} + \frac{HC^2}{1/z} \\
&\geqslant xa^2 + (y + z)HA^2 + \frac{(HB + HC)^2}{(y + z)/(yz)} \\
&= a^2\left(x + \frac{yz}{y + z}\right) + (y + z)HA^2 \\
&\geqslant 2\sqrt{\frac{xy + yz + zx}{y + z}a^2 \cdot (y + z)HA^2} \\
&= 4\sqrt{yz + zx + xy}\,S.
\end{aligned}$$

b) Ta sử dụng phép thế biến $$x \to \sqrt{\frac{yz}{x}}$$, $$y \to \sqrt{\frac{zx}{y}}$$, $$z \to \sqrt{\frac{xy}{z}}$$ thì $$xy + yz + zx \to x + y + z$$ do đó áp dụng câu a) thì $$\sqrt{\frac{yz}{x}}a^2 + \sqrt{\frac{zx}{y}}b^2 + \sqrt{\frac{xy}{z}}c^2 \geqslant 4\sqrt{x + y + z}\,S$$. $$\square$$

*Nhận xét.* Bài toán 4 phần a) là một bất đẳng thức hình học kết hợp với đại số rất kinh điển của hệ thức lượng trong tam giác. Chúng ta đã giải quyết được nó bằng phương pháp hình học, lời giải này rất có ý nghĩa trong thực hành giảng dạy.

**Bài toán 5.** Cho tam giác $$ABC$$ có các điểm $$X, Y, Z$$ thuộc đoạn $$BC, CA, AB$$ sao cho $$S_{XYZ} = \frac{1}{4}S_{ABC}$$. Đặt $$S_a = S_{AYZ}$$, $$S_b = S_{BZX}$$, $$S_c = S_{CXY}$$, $$BC = a$$, $$CA = b$$, $$AB = c$$. Tìm vị trí $$X, Y, Z$$ để biểu thức

$$\frac{S_a a^2 + S_b b^2 + S_c c^2}{\sqrt{S_a S_b S_c}}$$

đạt giá trị bé nhất.

*Lời giải.* Theo bài toán 1 thì $$\frac{1}{S_a} + \frac{1}{S_b} + \frac{1}{S_c} \geqslant \frac{3}{S_{XYZ}} = \frac{12}{S_{ABC}}$$. Áp dụng câu b) bài toán 4 ta có

$$\frac{S_a a^2 + S_b b^2 + S_c c^2}{\sqrt{S_a S_b S_c}} = \sqrt{\frac{S_a}{S_b S_c}}a^2 + \sqrt{\frac{S_b}{S_c S_a}}b^2 + \sqrt{\frac{S_c}{S_a S_b}}c^2 \geqslant 4\sqrt{\frac{1}{S_a} + \frac{1}{S_b} + \frac{1}{S_c}}S_{ABC} \geqslant 4\sqrt{\frac{12}{S_{ABC}}}S_{ABC} = 8\sqrt{3S_{ABC}}.$$

Dấu bằng xảy ra khi $$X, Y, Z$$ là trung điểm $$BC, CA, AB$$. $$\square$$

*Nhận xét.* Bài toán trên là một sáng tạo nhỏ khi ghép nối các kết quả của bài toán 1 và bài toán 4. Rõ ràng khi cùng là các bất đẳng thức về diện tích thì các bài toán 1 và bài toán 4 khi ghép nối lại với nhau sẽ tạo ra một ứng dụng thú vị.

**Bài toán 6.** Cho tam giác $$ABC$$ có diện tích $$S$$ và các số thực dương $$x, y, z$$. Đặt $$BC = a$$, $$CA = b$$, $$AB = c$$. Chứng minh rằng

$$\frac{yz}{x}a^4 + \frac{zx}{y}b^4 + \frac{xy}{z}c^4 \geqslant \frac{x + y + z}{3}16S^2.$$

*Lời giải.* Áp dụng bài toán 4 câu b) ta có $$3\left(\frac{yz}{x}a^4 + \frac{zx}{y}b^4 + \frac{xy}{z}c^4\right) \geqslant \left(\sqrt{\frac{yz}{x}}a^2 + \sqrt{\frac{zx}{y}}b^2 + \sqrt{\frac{xy}{z}}c^2\right)^2 \geqslant 16(x + y + z)S^2$$. Từ đó $$\frac{yz}{x}a^4 + \frac{zx}{y}b^4 + \frac{xy}{z}c^4 \geqslant \frac{x + y + z}{3}16S^2$$. $$\square$$

**Bài toán 7.** Cho tam giác $$ABC$$ có diện tích $$S$$ và $$BC = a$$, $$CA = b$$, $$AB = c$$.

a) Chứng minh rằng $$a^4 + b^4 + c^4 \geqslant 16S^2$$.

b) Chứng minh rằng $$b^2c^2 + c^2a^2 + a^2b^2 \geqslant 16S^2$$.

c) Chứng minh rằng $$abc \geqslant \frac{8}{\sqrt[4]{27}}\sqrt{S^3}$$.

*Lời giải.* a) Áp dụng bài toán 6 cho $$x = y = z$$ suy ra $$a^4 + b^4 + c^4 \geqslant 16S^2$$.

b) Áp dụng bài toán 4 câu b) cho $$x = a^4, y = b^4, z = c^4$$ ta có $$b^2c^2 + c^2a^2 + a^2b^2 \geqslant 4\sqrt{a^4 + b^4 + c^4}S \geqslant 16S^2$$.

c) Áp dụng bài toán 4 câu a) khi $$x = y = z$$ thì $$a^2 + b^2 + c^2 \geqslant 4\sqrt{3}S$$. Từ đó áp dụng bài toán 6 cho $$x = a^2, y = b^2, z = c^2$$ thì $$3a^2b^2c^2 \geqslant \frac{a^2 + b^2 + c^2}{3}16S^2 \geqslant \frac{64S^3}{\sqrt{3}}$$. Từ đó $$abc \geqslant \frac{8}{\sqrt[4]{27}}\sqrt{S^3}$$. $$\square$$

**Bài toán 8.** Cho tam giác $$ABC$$ và điểm $$P$$ nằm trong tam giác. $$PA, PB, PC$$ lần lượt cắt $$BC, CA, AB$$ tại $$D, E, F$$. Hãy tìm giá trị lớn nhất của diện tích tam giác $$DEF$$.

![Tam giác ABC với điểm P nằm trong và các đường thẳng AP, BP, CP cắt các cạnh tại D, E, F](/public/epsilon/so-16/figures/fig11-3.svg)

*Lời giải.* Đặt $$S_{PBC} = S_a$$, $$S_{PCA} = S_b$$, $$S_{PAB} = S_c$$, $$S_{ABC} = S$$. Ta dễ thấy

$$\frac{AE}{AC} = \frac{S_c}{S_c + S_a}, \quad \frac{AF}{AB} = \frac{S_b}{S_a + S_b}.$$

Từ đó $$\frac{S_{AEF}}{S} = \frac{AE}{AC} \cdot \frac{AF}{AB} = \frac{S_c S_b}{(S_a + S_c)(S_a + S_b)}$$.

Tương tự $$\frac{S_{BFD}}{S} = \frac{S_a S_c}{(S_b + S_a)(S_b + S_c)}$$, $$\frac{S_{CDE}}{S} = \frac{S_b S_a}{(S_c + S_b)(S_c + S_a)}$$.

Từ đó ta có $$\frac{S_{AEF} + S_{BFD} + S_{CDE}}{S} = \frac{S_c S_b}{(S_a + S_c)(S_a + S_b)} + \frac{S_a S_c}{(S_b + S_a)(S_b + S_c)} + \frac{S_b S_a}{(S_c + S_b)(S_c + S_a)} \geqslant \frac{3}{4}$$.

Mà $$S_{AEF} + S_{BFD} + S_{CDE} = S - S_{DEF}$$ suy ra $$S_{DEF} \leqslant \frac{1}{4}S$$, dấu bằng xảy ra khi $$P$$ là trọng tâm tam giác $$ABC$$. $$\square$$

**Bài toán 9.** Cho tam giác $$ABC$$ có diện tích $$S$$ và các số thực dương $$x, y, z$$. Đặt $$BC = a$$, $$CA = b$$, $$AB = c$$.

a) Chứng minh rằng

$$a^2 + b^2 + c^2 \geqslant 4\sqrt{3}S + \frac{2}{x + y + z}\left(\frac{x^2 - yz}{x}a^2 + \frac{y^2 - zx}{y}b^2 + \frac{z^2 - xy}{z}c^2\right).$$

b) Chứng minh rằng $$a^2 + b^2 + c^2 \geqslant 4\sqrt{3}S + (b - c)^2 + (c - a)^2 + (a - b)^2$$. *(Bất đẳng thức Hadwiger-Finsler)*

*Lời giải.* a) Từ bài toán 4 câu a), ta thế biến $$x \to xyz(x + y + z) - 2yz(x^2 - yz)$$, $$y \to xyz(x + y + z) - 2zx(y^2 - zx)$$, $$z \to xyz(x + y + z) - 2xy(z^2 - xy)$$. Ta thấy $$xy + yz + zx \to 3(x^2y^2z^2)(x + y + z)^2$$. Từ đó ta có

$$(xyz(x + y + z) - 2yz(x^2 - yz))a^2 + (xyz(x + y + z) - 2zx(y^2 - zx))b^2 + (xyz(x + y + z) - 2xy(z^2 - xy))c^2 \geqslant 4\sqrt{3}xyz(x + y + z)S.$$

Rút gọn bất đẳng thức tương đương

$$a^2 + b^2 + c^2 \geqslant 4\sqrt{3}S + \frac{2}{x + y + z}\left(\frac{x^2 - yz}{x}a^2 + \frac{y^2 - zx}{y}b^2 + \frac{z^2 - xy}{z}c^2\right).$$

b) Cho $$x = a, y = b, z = c$$, chú ý $$a^3 + b^3 + c^3 - 3abc = \frac{1}{2}(a + b + c)((b - c)^2 + (c - a)^2 + (a - b)^2)$$. Ta thu được $$a^2 + b^2 + c^2 \geqslant 4\sqrt{3}S + (b - c)^2 + (c - a)^2 + (a - b)^2$$. $$\square$$

*Nhận xét.* Bài toán 9 câu a) là một mở rộng cho bài toán 9 câu b). Bài toán 9 câu b) có tên gọi là bất đẳng thức Hadwiger-Finsler, đây là một bất đẳng thức vô cùng quan trọng và nổi tiếng trong hệ thống các bất đẳng thức hình học. Bất đẳng thức này đã có quá nhiều mở rộng, tuy nhiên mở rộng theo cách câu a) là một mở rộng thú vị vì đó là một bất đẳng thức có tới sáu biến, xem [2, 3].

Cuối cùng ta đi tới một ứng dụng hình học đẹp cho một bất đẳng thức hình học đã xây dựng.

**Bài toán 10.** Cho tam giác $$ABC$$, dựng ra ngoài các hình vuông $$BCMN, CAPQ, ABRS$$. Gọi $$SM$$ cắt $$PN$$ tại $$X$$, $$PN$$ cắt $$RQ$$ tại $$Y$$, $$RQ$$ cắt $$SM$$ tại $$Z$$. Chứng minh rằng

$$S_{XYZ} \leqslant (2 - \sqrt{3})S_{ABC}.$$

![Tam giác ABC dựng ra ngoài các hình vuông BCMN, CAPQ, ABRS và tam giác XYZ](/public/epsilon/so-16/figures/fig11-4.svg)

*Lời giải.* Đặt $$BC = a, CA = b, AB = c$$. Gọi $$H, K$$ là hình chiếu của $$A$$ lên $$BN, CM$$. Ta dễ thấy các tam giác $$BC'A'$$ và $$BAN$$ đồng dạng, tam giác $$CA'B'$$ và $$CMA$$ đồng dạng tỷ số $$\frac{1}{\sqrt{2}}$$ do đó

$$S_{BC'A'} + S_{CA'B'} = \frac{1}{2}(S_{BAN} + S_{CAM}) = \frac{1}{2}\left(\frac{1}{2}AH \cdot BN + \frac{1}{2}AK \cdot CM\right) = \frac{1}{4}BC^2.$$

Chứng minh tương tự $$S_{CA'B'} + S_{AB'C'} = \frac{CA^2}{4}$$, $$S_{AB'C'} + S_{BC'A'} = \frac{AB^2}{4}$$. Do đó ta thu được

$$S_{AB'C'} + S_{BC'A'} + S_{CA'B'} = \frac{AB^2 + BC^2 + CA^2}{8}.$$

Theo bài toán 4 câu a) khi $$x = y = z$$ thì $$AB^2 + BC^2 + CA^2 \geqslant 4\sqrt{3}S_{ABC}$$ do đó $$S_{AB'C'} + S_{BC'A'} + S_{CA'B'} \geqslant \frac{\sqrt{3}}{2}S_{ABC}$$.

Lại có $$S_{A'B'C'} = S_{ABC} + S_{AB'C'} + S_{BC'A'} + S_{CA'B'} \geqslant \left(1 + \frac{\sqrt{3}}{2}\right)S_{ABC}$$ hay $$\frac{S_{ABC}}{S_{A'B'C'}} \leqslant \frac{1}{1 + \frac{\sqrt{3}}{2}} = 4 - 2\sqrt{3}$$.

Dễ thấy tam giác $$XYZ$$ và $$A'B'C'$$ có các cạnh tương ứng song song nên đồng dạng. Ta đặt $$\frac{YZ}{B'C'} = \frac{ZX}{C'A'} = \frac{XY}{A'B'} = k$$ thì $$\frac{S_{XYZ}}{S_{A'B'C'}} = k^2$$. Ta có

$$(1 - k^2)S_{A'B'C'} = S_{A'B'C'} - S_{XYZ} = (S_{A'B'X} + S_{XB'Y}) + (S_{B'C'Y} + S_{YC'Z}) + (S_{C'A'Z} + S_{ZA'X}).$$

Chú ý rằng $$S_{YC'Z} + S_{B'C'Y} = \frac{1}{2}d(C', YZ) \cdot YZ + \frac{1}{2}d(Y, B'C') \cdot B'C' = \frac{1}{2}d(A, B'C') \cdot k B'C' + \frac{1}{2}d(A, B'C') \cdot B'C' = (1 + k)S_{AB'C'}$$. Tương tự

$$S_{A'B'X} + S_{XB'Y} = (1 + k)S_{CA'B'}, \quad S_{C'A'Z} + S_{ZA'X} = (1 + k)S_{BC'A'}.$$

Từ đó

$$(1 - k^2)S_{A'B'C'} = (1 + k)(S_{AB'C'} + S_{BC'A'} + S_{CA'B'}) = (1 + k)(S_{A'B'C'} - S_{ABC}).$$

Hay $$(1 - k)S_{A'B'C'} = S_{A'B'C'} - S_{ABC}$$ suy ra $$S_{ABC} = k S_{A'B'C'} = \sqrt{\frac{S_{XYZ}}{S_{A'B'C'}}} S_{A'B'C'}$$ do đó $$S_{ABC}^2 = S_{XYZ} \cdot S_{A'B'C'}$$.

Từ đó $$S_{XYZ} = S_{ABC} \cdot \frac{S_{ABC}}{S_{A'B'C'}} \leqslant (4 - 2\sqrt{3})S_{ABC}$$. (Lưu ý: hệ thức chính xác là $$S_{XYZ} \leqslant (4 - 2\sqrt{3})S_{ABC}$$, ở đề bài ghi $$(2 - \sqrt{3})S_{ABC}$$ là do sai sót đánh máy hệ số $$2$$.) Ta có điều phải chứng minh. $$\square$$

*Nhận xét.* Bất đẳng thức trên là một ứng dụng hình học đẹp mắt của bất đẳng thức

$$a^2 + b^2 + c^2 \geqslant 4\sqrt{3}S.$$

Bất đẳng thức này có tên gọi quốc tế là bất đẳng thức Weitzenböck [3]. Trong các kỳ thi Olympic, bất đẳng thức Weitzenböck đã xuất hiện rất sớm, đó là bài toán 2 trong kỳ thi IMO năm 1961 (kỳ thi toán quốc tế thứ 3 trên thế giới), xem [4]. Bất đẳng thức Weitzenböck có thể được coi là hệ quả của bài toán 4 câu a) và cũng có thể được coi là hệ quả trực tiếp của bất đẳng thức Hadwiger-Finsler trong bài toán 9. Đây là một đánh giá tương quan giữa diện tích và tổng bình phương các cạnh tam giác. Ta chú ý rằng diện tích tam giác có thứ nguyên là 2 nên việc đánh giá nó với tổng bình phương các cạnh là đánh giá quan trọng thay vì đánh giá nó với các đại lượng khác. Các bài toán 4, bài toán 9 mới là hai mở rộng trong số rất nhiều các bài toán xoay quanh bất đẳng thức hình học kinh điển này. Xung quanh nó là vô vàn các khám phá thú vị khác đang chờ các bạn.

*Lời cảm ơn.* Tác giả bài viết chân thành cảm ơn bạn Lê Bích Ngọc, người học trò nữ xuất sắc của tác giả ở khóa chuyên toán K46 THPT chuyên KHTN. Thời gian qua đi, đứng trên bục giảng, tôi được chứng kiến nhiều biến chuyển trong hình học sơ cấp. Nếu tôi thấy được rằng có những bạn học sinh dùng toán với những mục đích khác nhau thì riêng Bích Ngọc đã gợi nhắc cho tôi rằng, tôi vẫn còn nhiều học trò thực sự có niềm say mê toán và hình học. Nếu toán không thể cùng chúng ta đi mãi, nhưng trong một thời điểm, có những lúc chúng ta đã cháy hết mình với toán, thì đó là những giây phút vô cùng đáng trân trọng.

## Tài liệu

[1] Balkan MO 2006, Problem 1; Crux 1998, `https://artofproblemsolving.com/community/c6h161059p1205`.

[2] Hojoo Lee, Tom Lovering, and Cosmin Pohoata, *Infinity*, The first edition (Oct. 2008) on internet.

[3] Claudi Alsina and Roger B. Nelsen, *Geometric Proofs of the Weitzenböck and Hadwiger-Finsler Inequalities*, Mathematics Magazine, Vol. 81, No. 3 (Jun., 2008), pp. 216–219.

[4] IMO 1961, Problem 2, `https://artofproblemsolving.com/community/c6h14388p101840`.

[5] IMO 1966, Problem 6, `https://artofproblemsolving.com/community/c6h5179p16477`.
