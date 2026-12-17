---
layout: epsilon_article
issue_slug: "so-17"
slug: "08-phuong-phap-gian-tiep-giai-cac-bai-toan-dinh-luong"
section: "Toán học & Olympic"
title: "Phương pháp gián tiếp giải các bài toán định lượng"
author: "Trần Nam Dũng"
pages: "76–86"
year: 2020
lang: vi
permalink: /epsilon/so-17/phuong-phap-gian-tiep-giai-cac-bai-toan-dinh-luong/
---

*Trần Nam Dũng*
*(Thành phố Hồ Chí Minh)*

> *There are direct paths to a successful goal.*
> *But there are plenty of indirect paths, too.*

Định lý Vi-ét cho phương trình bậc hai nói riêng và cho phương trình đa thức bậc $$n$$ nói chung cho chúng ta một ví dụ về việc có thể tính toán các biểu thức liên quan đến nghiệm mà không cần biết đến giá trị của các nghiệm này. Trong bài viết này, chúng ta sẽ mở rộng ý tưởng này để nghiên cứu tính chất của các đối tượng mà không cần biết công thức tường minh của các đối tượng đó.

Chúng ta bắt đầu từ một bài toán lấy từ đề thi tuyển sinh của trường Đại học Độc lập Moscow (IUM), năm 1998:

**Bài toán 1.** *Tính tích phân từ $$0$$ đến $$2$$ của hàm số $$g(x)$$, biết $$g(a)$$ là nghiệm của phương trình*

$$x^5 + x = a.$$

**Lời giải.** Ta biết là $$g(a)$$ xác định một cách duy nhất theo $$a$$, ví dụ $$g(0) = 0$$, $$g(2) = 1$$. Thế nhưng ta không có công thức cho $$g(x)$$. Không có công thức $$g(x)$$ thì làm sao có thể tính

$$\int_0^2 g(x)\,dx \text{ ?}$$

Nếu cứ bó tư duy của mình vào công thức tính $$g(x)$$ thì chắc chắn ta sẽ không giải được. Ta phải khai thác định nghĩa của $$g(x)$$, theo như định nghĩa, $$g(x)$$ chính là hàm ngược của hàm

$$f(x) = x^5 + x.$$

Hai hàm ngược nhau thì có tính chất gì? Tính chất cơ bản là nếu $$f(x) = y$$ thì $$g(y) = x$$, tức là đồ thị của hai hàm ngược nhau sẽ đối xứng với nhau qua đường thẳng $$y = x$$.

![Đồ thị đối xứng của hàm f(x) và hàm ngược g(x)](/public/epsilon/so-17/figures/fig08-1.svg)

Từ đây dễ dàng suy ra

$$\int_0^2 g(y)\,dy + \int_0^1 f(x)\,dx = S(OCAB) = 2.$$

Nhưng

$$\int_0^1 f(x)\,dx = \int_0^1 (x^5 + x)\,dx = \left(\frac{x^6}{6} + \frac{x^2}{2}\right)\Bigg|_0^1 = \frac{2}{3}.$$

Suy ra

$$\int_0^2 g(x)\,dx = \int_0^2 g(y)\,dy = 2 - \frac{2}{3} = \frac{4}{3}.$$

**Bài tập 1.** *Cho hàm số $$f(x)$$ liên tục trên $$\mathbb{R}$$ và thỏa mãn $$f^3(x) + 2f(x) = 1 - x$$ với mọi $$x \in \mathbb{R}$$. Tính tích phân*

$$\int_{-2}^1 f(x)\,dx.$$

Như vậy, ở Bài toán 1, mặc dù ta không có công thức cho hàm $$g(x)$$, nhưng nhờ vào mối quan hệ của nó với một hàm đã biết $$f(x)$$, ta vẫn có thể thực hành tính toán trên $$g(x)$$. Áp dụng ý tưởng này vào dãy số, ta có thể nghiên cứu được tính chất của các dãy số mà không biết công thức tường minh của nó (thậm chí không có cả công thức truy hồi).

**Bài toán 2 (VMO 2002).** *Cho $$n$$ là số nguyên dương. Chứng minh rằng phương trình*

$$\frac{1}{x - 1} + \frac{1}{4x - 1} + \cdots + \frac{1}{n^2 x - 1} = \frac{1}{2} \tag{1}$$

*chỉ có một nghiệm duy nhất thuộc $$(1, +\infty)$$, ký hiệu là $$x_n$$. Chứng minh rằng khi $$n$$ dần đến vô cùng, $$x_n$$ dần đến $$4$$.*

**Lời giải.** Đặt

$$f_n(x) = \frac{1}{x - 1} + \frac{1}{4x - 1} + \cdots + \frac{1}{n^2 x - 1} - \frac{1}{2},$$

thì $$f_n$$ là hàm liên tục trên $$(1, +\infty)$$ và có đạo hàm luôn âm. Hơn nữa

$$\lim_{x \to 1^+} f_n(x) = +\infty, \quad \lim_{x \to +\infty} f_n(x) = -\frac{1}{2},$$

nên phương trình $$f_n(x) = 0$$ có nghiệm duy nhất $$x_n$$.

Ta cũng lưu ý rằng

$$f_{n+1}(x) = f_n(x) + \frac{1}{(n+1)^2 x - 1}.$$

Cho nên

$$f_{n+1}(x_n) = f_n(x_n) + \frac{1}{(n+1)^2 x_n - 1} > 0.$$

Từ đây suy ra $$x_{n+1} > x_n$$. Tiếp theo, ta để ý

$$\begin{aligned}
f_n(4) &= \frac{1}{4 - 1} + \frac{1}{4 \cdot 4 - 1} + \cdots + \frac{1}{4n^2 - 1} - \frac{1}{2} \\
&= \frac{1}{2}\left(\frac{1}{1} - \frac{1}{3}\right) + \frac{1}{2}\left(\frac{1}{3} - \frac{1}{5}\right) + \cdots + \frac{1}{2}\left(\frac{1}{2n - 1} - \frac{1}{2n + 1}\right) - \frac{1}{2} \\
&= -\frac{1}{4n + 2}.
\end{aligned}$$

Suy ra $$x_n < 4$$. Như vậy dãy số $$(x_n)$$ tăng và bị chặn trên bởi $$4$$, suy ra $$(x_n)$$ có giới hạn hữu hạn. Để chứng minh $$\lim_{n \to \infty} x_n = 4$$, ta dùng định lý Lagrange để đánh giá khoảng cách giữa $$x_n$$ và $$4$$.

Cụ thể, áp dụng định lý Lagrange, ta có

$$\frac{1}{4n + 2} = \lvert f_n(x_n) - f_n(4) \rvert = \lvert x_n - 4 \rvert \lvert f_n'(c) \rvert,$$

trong đó $$c$$ nằm giữa $$x_n$$ và $$4$$. Nhưng

$$\lvert f_n'(c) \rvert = \frac{1}{(c - 1)^2} + \frac{4}{(4c - 1)^2} + \cdots + \frac{n^2}{(n^2 c - 1)^2} > \frac{1}{9}.$$

Suy ra

$$\frac{1}{4n + 2} > \frac{1}{9} \lvert x_n - 4 \rvert.$$

Cho $$n$$ dần đến vô cùng, ta suy ra điều phải chứng minh. $$\square$$

**Bài tập 2 (IMU 1999).** *Gọi $$x_n$$ là nghiệm của phương trình*

$$\frac{1}{x} + \frac{1}{x - 1} + \cdots + \frac{1}{x - n} = 0$$

*nằm trong khoảng $$(0, 1)$$.*

*a) Chứng minh rằng dãy $$\{x_n\}$$ hội tụ.*

*b) Tìm giới hạn của $$x_n$$ khi $$n$$ dần đến vô cùng.*

**Bài tập 3 (VMO 2007).** *Cho số thực $$a > 2$$ và*

$$f_n(x) = a^{10} x^{n+10} + x^n + \cdots + x + 1.$$

*a) Chứng minh rằng với mọi số nguyên dương $$n$$, phương trình $$f_n(x) = a$$ chỉ có duy nhất một nghiệm dương.*

*b) Ký hiệu nghiệm dương duy nhất này là $$x_n$$, chứng minh rằng dãy số $$\{x_n\}$$ có giới hạn hữu hạn khi $$n$$ dần đến vô cùng.*

**Bài tập 4 (Ninh Bình 2013).** *Cho phương trình (ẩn $$x$$, tham số $$n$$ nguyên dương)*

$$x + 2x^2 + \cdots + nx^n - \frac{3}{4} = 0.$$

*a) Chứng minh rằng với mỗi số nguyên dương $$n$$ phương trình có $$1$$ nghiệm dương duy nhất, kí hiệu nghiệm đó là $$x_n$$.*

*b) Chứng minh rằng $$\lim_{n \to \infty} x_n = \frac{1}{3}$$.*

Để viết phương trình đường thẳng đi qua $$2$$ điểm hay phương trình đường tròn đi qua $$3$$ điểm, theo phương pháp trực tiếp ta sẽ phải đi tìm tọa độ các điểm đó, rồi từ đó bằng cách này cách khác thực thi nhiệm vụ. Cách làm này, một mặt sẽ dẫn đến những tính toán khá phức tạp (đặc biệt là trong trường hợp đường tròn), một mặt là có thể bất khả thi (nếu phương trình để tìm tọa độ điểm có bậc cao thì không giải được ra nghiệm đẹp). Trong các tình huống đó, ta lại dùng định nghĩa của các điểm (thường các điểm sẽ được định nghĩa bằng cách quỹ tích tương giao) để chỉ ra phương trình đường thẳng hay đường tròn chứa các điểm đã cho, từ đó tìm ra lời giải của bài toán.

Chúng ta hãy minh họa ý tưởng này qua một ví dụ khá kinh điển, lấy từ đề thi của trường Đại học Ngoại thương những năm 90 của thế kỷ trước.

**Bài toán 3.** *Cho ellip $$(E): \frac{x^2}{9} + y^2 = 1$$, và parabol $$(P): y = x^2 - 2x$$.*

*a) Chứng minh rằng $$(E)$$ và $$(P)$$ cắt nhau tại $$4$$ điểm phân biệt $$A, B, C, D$$.*

*b) Chứng minh rằng $$A, B, C, D$$ cùng nằm trên một đường tròn. Tìm tâm và bán kính đường tròn đó.*

**Lời giải.** a) Phương trình hoành độ giao điểm của $$(E)$$ và $$(P)$$ có dạng

$$\frac{x^2}{9} + (x^2 - 2x)^2 - 1 = 0.$$

Đặt

$$f(x) = \frac{x^2}{9} + (x^2 - 2x)^2 - 1,$$

thì ta có

$$f(-1) = 8 + \frac{1}{9} > 0, \quad f(0) = -1 < 0, \quad f(1) = \frac{1}{9} > 0, \quad f(2) = -\frac{8}{9} < 0, \quad f(3) = 9 > 0.$$

Do đó phương trình hoành độ giao điểm có $$4$$ nghiệm phân biệt

$$-1 < x_1 < 0 < x_2 < 1 < x_3 < 2 < x_4 < 3.$$

Suy ra $$(E)$$ và $$(P)$$ cắt nhau tại $$4$$ điểm phân biệt $$A, B, C, D$$.

b) Để chứng minh $$4$$ điểm $$A, B, C, D$$ cùng nằm trên một đường tròn, nếu làm theo phương pháp trực tiếp, ta sẽ phải đi tìm tọa độ $$4$$ điểm $$A, B, C, D$$ rồi viết phương trình đường tròn đi qua $$A, B, C$$ cuối cùng chứng minh $$D$$ nằm trên đường tròn vừa viết. Để tìm được tọa độ các điểm $$A, B, C, D$$ ta phải giải phương trình hoành độ giao điểm. Đó là một phương trình bậc $$4$$ mà nói chung là ta ... không biết giải. Thực ra không biết trong trường hợp này lại là điều may mắn, bởi nếu biết (mà đúng là có cách giải thật), ta sẽ bị sa đà vào một hướng đi vô cùng mờ mịt với những tính toán khủng khiếp (kiểu như tính

$$\frac{1}{\sqrt{5}}\left(\left(\frac{1 + \sqrt{5}}{2}\right)^{10} - \left(\frac{1 - \sqrt{5}}{2}\right)^{10}\right),$$

bằng phương pháp khai triển theo nhị thức Newton).

Ta sẽ không đi theo hướng đó mà dựa vào định nghĩa hình học của $$A, B, C, D$$ để tìm ra phương trình đường tròn đi qua $$A, B, C, D$$.

![Ellip (E), parabol (P) và đường tròn đi qua 4 giao điểm A, B, C, D](/public/epsilon/so-17/figures/fig08-2.svg)

Cụ thể, ta thấy tọa độ của $$A$$ thỏa mãn hệ phương trình

$$\begin{cases}
\dfrac{x_A^2}{9} + y_A^2 - 1 = 0 \\
y_A - x_A^2 + 2x_A = 0
\end{cases}$$

Nếu ta nhân phương trình thứ hai với $$\frac{8}{9}$$ rồi cộng với phương trình đầu thì ta được

$$\frac{x_A^2}{9} + y_A^2 - 1 - \frac{8}{9}y_A + \frac{8}{9}x_A^2 - \frac{16}{9}x_A = 0.$$

(Lưu ý: thực chất là nhân phương trình thứ hai với $$-\frac{8}{9}$$ rồi cộng với phương trình đầu, ta được phương trình trên.) Hay là

$$\left(x_A - \frac{8}{9}\right)^2 + \left(y_A - \frac{4}{9}\right)^2 = \frac{161}{81}.$$

Các đẳng thức tương tự, hiển nhiên cũng đúng với $$B, C, D$$. Như vậy bốn điểm $$A, B, C, D$$ cùng nằm trên đường tròn có phương trình

$$\left(x - \frac{8}{9}\right)^2 + \left(y - \frac{4}{9}\right)^2 = \frac{161}{81}.$$

Tức là đường tròn tâm tại điểm $$I\left(\frac{8}{9}; \frac{4}{9}\right)$$, bán kính $$\frac{\sqrt{161}}{9}$$. $$\square$$

**Bài toán 4.** *Tìm tất cả các giá trị của tham số $$m$$ để đồ thị của hàm số $$y = x^3 + 2x^2 + mx - 3$$ cắt parabol $$y = x^2 + x - 1$$ tại ba điểm $$A, B, C$$ phân biệt sao cho bán kính đường tròn ngoại tiếp tam giác $$ABC$$ bằng $$\frac{3}{\sqrt{2}}$$.*

**Lời giải.** Tương tự như bài trên, mục tiêu của chúng ta không phải là giải hệ phương trình

$$y = x^3 + 2x^2 + mx - 3, \quad y = x^2 + x - 1,$$

mà tìm phương trình đường tròn chứa cả $$3$$ giao điểm. Đầu tiên ta thấy $$x_A, x_B, x_C$$ là nghiệm của phương trình hoành độ giao điểm

$$x^3 + x^2 + (m - 1)x - 2 = 0.$$

Ta đang cần mối quan hệ giữa $$x$$ và $$y$$ không còn chứa $$x^3$$. Làm thế nào? Ý tưởng là ta sẽ lấy $$y^2 = (x^2 + x - 1)^2$$ và chia cho $$x^3 + x^2 + (m - 1)x - 2$$ sẽ được phần dư có dạng $$ax^2 + bx + c$$.

Như thế

$$y^2 = (x^3 + x^2 + (m - 1)x - 2)Q(x) + ax^2 + bx + c.$$

Thay tọa độ điểm $$A$$ vào thì được

$$y_A^2 = ax_A^2 + bx_A + c.$$

Cuối cùng dùng phương trình $$y_A = x_A^2 + x_A - 1$$ để điều chỉnh cho hệ số của $$x_A^2, y_A^2$$ bằng nhau.

Đi vào chi tiết

$$(x^2 + x - 1)^2 = (x^3 + x^2 + (m - 1)x - 2)(x + 1) - (m + 1)x^2 - (m - 1)x + 3.$$

Từ đây suy ra

$$y_A^2 = -(m + 1)x_A^2 - (m - 1)x_A + 3.$$

Nhân đẳng thức $$y_A = x_A^2 + x_A - 1$$ với $$m$$ rồi cộng với đẳng thức trên vế theo vế thì được

$$y_A^2 + my_A = -x_A^2 + x_A + 3 - m,$$

Suy ra

$$\left(y_A + \frac{m}{2}\right)^2 + \left(x_A + \frac{1}{2}\right)^2 = \frac{m^2 - 4m + 13}{4}.$$

Đây chính là phương trình đường tròn đi qua $$A, B, C$$, vì hiển nhiên, tọa độ $$B, C$$ cũng thỏa mãn phương trình này.

Để đường tròn trên có bán kính bằng $$\frac{3}{\sqrt{2}}$$, thì ta cần có

$$\frac{m^2 - 4m + 13}{4} = \frac{9}{2} \iff m^2 - 4m - 5 = 0.$$

Giải ra ta được $$m = 5$$ hoặc $$m = -1$$. Với $$m = 5$$ thì phương trình hoành độ giao điểm là $$x^3 + x^2 + 4x - 2 = 0$$ chỉ có một nghiệm thực, loại; với $$m = -1$$ phương trình hoành độ giao điểm là

$$x^3 + x^2 - 2x - 2 = 0 \iff (x + 1)(x^2 - 2) = 0,$$

có $$3$$ nghiệm phân biệt, nhận. $$\square$$

**Bài tập 5.** *Cho hai hàm số $$y = x^2 - 2x$$ và $$y = x^3 - x^2 - (m + 4)x + m - 1$$, với $$m$$ là tham số. Có bao nhiêu giá trị của $$m$$ để đồ thị của hai hàm số đã cho cắt nhau tại ba điểm phân biệt và ba điểm đó nằm trên một đường tròn bán kính bằng $$\sqrt{5}$$.*

**Bài toán 5.** *Chứng minh rằng với mọi số thực $$m$$, đồ thị hàm số $$y = f(x) = \frac{x + m}{x^2 + 1}$$ có ba điểm uốn thẳng hàng.*

**Lời giải.** Tính đạo hàm bậc hai của $$f(x)$$, ta có (bỏ qua phép chứng minh phương trình $$x^3 + 3mx^2 - 3x - m = 0$$ luôn có ba nghiệm phân biệt)

$$f''(x) = \frac{2(x^3 + 3mx^2 - 3x - m)}{(x^2 + 1)^2}.$$

Ta chứng minh ba điểm uốn thẳng hàng bằng cách chỉ ra phương trình đường thẳng chứa ba điểm uốn đó. Gọi ba điểm uốn là $$A, B, C$$. Xét điểm $$A$$ có tọa độ $$(x_A, y_A)$$, với

$$x_A^3 + 3mx_A^2 - 3x_A - m = 0,$$

và

$$y_A = \frac{x_A + m}{x_A^2 + 1}.$$

Với $$\alpha$$ là một hằng số nào đó, ta có

$$x_A + \alpha y_A = x_A + \frac{\alpha(x_A + m)}{x_A^2 + 1} = \frac{x_A^3 + x_A + \alpha x_A + \alpha m}{x_A^2 + 1} = \frac{-3mx_A^2 + (\alpha + 4)x_A + m + \alpha m}{x_A^2 + 1}.$$

Ta muốn vế phải là một hằng số nên chọn $$\alpha = -4$$ và được $$x_A - 4y_A + 3m = 0$$. Đây chính là phương trình đường thẳng chứa $$A, B, C$$. Nghĩa là $$A, B, C$$ thẳng hàng. $$\square$$

**Bài tập 6.** *Cho hàm số $$f(x) = \frac{x^3 - 3x^2 + 3x + 5}{x + 1}$$, xác định trên $$\mathbb{R} \setminus \{-1\}$$.*

*a) Chứng minh rằng hàm số $$y = f(x)$$ có $$3$$ điểm cực trị không thẳng hàng.*

*b) Gọi $$A, B, C$$ là ba điểm cực trị. Tính diện tích tam giác $$ABC$$ và tính bán kính đường tròn ngoại tiếp tam giác $$ABC$$.*

Trong hình học giải tích phương pháp phân đôi tọa độ cho chúng ta một cách giải các bài toán tiếp tuyến, tiếp diện nhanh chóng và tiện lợi, tránh được những tính toán trực tiếp.

**Bài toán 6 (Định lý về cực – đối cực của ellip).** *Cho ellip $$(E): \frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$$. Một đường thẳng $$d$$ nằm ngoài ellip. Từ một điểm $$A$$ bất kỳ trên $$d$$, kẻ các tiếp tuyến đến $$(E)$$, tiếp xúc với $$(E)$$ tại $$T_1, T_2$$. Chứng minh rằng đường thẳng $$T_1 T_2$$ luôn đi qua một điểm cố định.*

**Lời giải.** Giả sử $$(x_i, y_i)$$ là tọa độ của $$T_i$$ với $$i = 1, 2$$. Phương trình tiếp tuyến của $$(E)$$ tại $$T_1$$ có dạng

$$\frac{x_1 x}{a^2} + \frac{y_1 y}{b^2} = 1.$$

Tiếp tuyến này đi qua $$A(x_A, y_A)$$ nên ta có

$$\frac{x_1 x_A}{a^2} + \frac{y_1 y_A}{b^2} = 1.$$

Hoàn toàn tương tự ta có

$$\frac{x_2 x_A}{a^2} + \frac{y_2 y_A}{b^2} = 1.$$

Nhưng điều này có nghĩa là gì?

Điều này có nghĩa là các điểm $$T_1, T_2$$ đều nằm trên đường thẳng

$$\frac{x_A x}{a^2} + \frac{y_A y}{b^2} = 1!$$

Tức là

$$\frac{x_A x}{a^2} + \frac{y_A y}{b^2} = 1,$$

chính là phương trình đường thẳng đi qua $$T_1, T_2$$! Thật như là ảo thuật! Ta đã viết được phương trình đường thẳng $$T_1 T_2$$ mà không cần tìm tọa độ của $$T_1, T_2$$.

Và hơn thế nữa, nếu đường thẳng $$d$$ có phương trình $$Ax + By + C = 0$$ thì viết lại $$d$$ dưới dạng $$\alpha x + \beta y = 1$$, ta thấy tất cả các đường thẳng $$T_1 T_2$$ sẽ đi qua điểm $$(\alpha a^2, \beta b^2)$$.

Điểm $$P(\alpha a^2, \beta b^2)$$ được gọi là *cực* của đường thẳng $$d$$ có phương trình $$\alpha x + \beta y = 1$$. Còn đường thẳng $$d$$ được gọi là *đối cực* của điểm $$P$$. $$\square$$

**Bài tập 7.** *Cho ellip $$(E): \frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$$. Tìm quỹ tích những điểm $$M$$ trong mặt phẳng ellip mà từ đó có thể kẻ hai tiếp tuyến vuông góc đến $$(E)$$.*

Một cách tổng quát, phương pháp phân đôi tọa độ cho chúng ta công thức sau đây để viết phương trình tiếp tuyến của một đường cong bậc hai. Xét đường cong

$$(C): ax^2 + 2bxy + cy^2 + 2dx + 2ey + f = 0.$$

Giả sử $$A(x_A, y_A)$$ là một điểm thuộc $$(C)$$. Khi đó phương trình tiếp tuyến của $$(C)$$ tại $$A$$ có dạng

$$ax_A x + b(x_A y + y_A x) + cy_A y + d(x + x_A) + e(y + y_A) + f = 0.$$

Công thức này có được bằng cách lấy vi phân hai vế phương trình của $$(C)$$ để được

$$(ax + by + d)\,dx + (bx + cy + e)\,dy = 0.$$

Từ đó phương trình tiếp tuyến có dạng

$$(ax_A + by_A + d)(x - x_A) + (bx_A + cy_A + e)(y - y_A) = 0.$$

Từ đây, với chú ý

$$ax_A^2 + 2bx_A y_A + cy_A^2 + 2dx_A + 2ey_A + f = 0,$$

ta có công thức như trên.

Phương pháp phân đôi tọa độ tiếp tục đúng trong không gian để giúp chúng ta viết phương trình tiếp diện của đường cong bậc hai tại một điểm thuộc đường cong.

**Bài toán 7.** *Trong không gian với hệ tọa độ $$Oxyz$$, cho đường thẳng $$d: \frac{x - 13}{-1} = \frac{y + 1}{1} = \frac{z}{4}$$ và mặt cầu $$(S): x^2 + y^2 + z^2 - 2x - 4y - 6z - 67 = 0$$. Qua $$d$$ dựng các tiếp diện với $$(S)$$ tiếp xúc với $$(S)$$ lần lượt tại $$T_1, T_2$$. Viết phương trình đường thẳng $$T_1 T_2$$.*

**Lời giải.** Giả sử $$T_1$$ có tọa độ là $$(x_1, y_1, z_1)$$. Phương trình tiếp diện của $$(S)$$ tại $$T_1$$ có dạng

$$x_1 x + y_1 y + z_1 z - x - x_1 - 2y - 2y_1 - 3z - 3z_1 - 67 = 0.$$

Vì tiếp diện này đi qua $$d$$ nên ta có

$$x_1(13 - t) + y_1(-1 + t) + z_1 \cdot 4t - (13 - t) - x_1 - 2(-1 + t) - 2y_1 - 3 \cdot 4t - 3z_1 - 67 = 0, \quad \forall t,$$

hay

$$12x_1 - 3y_1 - 3z_1 - 78 + t(-x_1 + y_1 + 4z_1 - 13) = 0, \quad \forall t.$$

Từ đó suy ra $$T_1 = (x_1, y_1, z_1)$$ nằm trên đường thẳng cho bởi phương trình

$$\begin{cases}
12x - 3y - 3z - 78 = 0 \\
-x + y + 4z - 13 = 0
\end{cases}$$

Tương tự, $$T_2$$ cũng nằm trên đường thẳng này. Từ đó, phương trình đường thẳng $$T_1 T_2$$ là (sau khi rút gọn)

$$\begin{cases}
4x - y - z - 26 = 0 \\
-x + y + 4z - 13 = 0
\end{cases}$$

Chuyển về dạng chính tắc $$\frac{x - 8}{-1} = \frac{y - 1}{5} = \frac{z - 5}{1}$$. $$\square$$

**Bài tập 8.** *Trong không gian $$Oxyz$$ cho đường thẳng $$d: \frac{x - 3}{1} = \frac{y}{1} = \frac{z - 3}{1}$$ và mặt cầu $$(S): x^2 + y^2 + z^2 = 4$$. Hai mặt phẳng phân biệt qua $$d$$, tiếp xúc $$(S)$$ tại $$A, B$$. Viết phương trình đường thẳng $$AB$$.*

**Bài tập 9.** *Cho hai hàm số $$y = f(x)$$ và $$y = f(f(x))$$ có đồ thị lần lượt là $$(C)$$ và $$(C')$$. Đường thẳng $$x = 2$$ cắt $$(C)$$ và $$(C')$$ lần lượt tại $$M$$ và $$N$$. Biết phương trình tiếp tuyến của $$(C)$$ tại điểm $$M$$ là $$y = 2x - 2$$. Viết phương trình tiếp tuyến của $$(C')$$ tại điểm $$N$$.*

**Bài tập 10.** *Cho số thực $$a$$ thỏa điều kiện $$(a - 1)^3 = 9a$$, đặt $$b = a^2 + a$$. Chứng minh rằng*

$$(b + 1)^3 = 27b^2.$$

*Trong bài viết trên tôi đã sử dụng một số tư liệu từ tài liệu cá nhân, tạp chí Pi, trang web của IMU, đề thi đại học và đề thi HSG. Một số bài tập trên trang Facebook của Nhóm VD-VDC tôi đã sử dụng nhưng đổi từ dạng trắc nghiệm sang tự luận.*
