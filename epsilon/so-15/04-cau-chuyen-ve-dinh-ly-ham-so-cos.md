---
layout: epsilon_article
issue_slug: "so-15"
slug: "04-cau-chuyen-ve-dinh-ly-ham-so-cos"
section: "Toán học & Olympic"
title: "Câu chuyện về định lý hàm số Cos"
author: "Trần Nam Dũng"
pages: "23–33"
year: 2019
lang: vi
permalink: /epsilon/so-15/cau-chuyen-ve-dinh-ly-ham-so-cos/
---

*Trần Nam Dũng (Đại học Khoa học Tự nhiên, ĐHQG TP. HCM)*

## 1. Mở đầu

Khi học lớp 7, chúng ta được học về tiêu chuẩn bằng nhau của hai tam giác. Đó là tiêu chuẩn c-c-c, c-g-c và g-c-g. Thêm một chút nữa, khi học đến dựng hình, chúng ta cũng biết rằng một tam giác sẽ dựng được khi biết 3 cạnh, 2 cạnh và góc xen giữa hay 2 góc và cạnh xen giữa. Bản thân tôi rất thích thú với ý phát triển tiếp theo: Cái gì dựng được thì xác định được và mọi yếu tố đi kèm theo sẽ phải xác định được hay tính được theo các yếu tố ban đầu.

Như thế, do tam giác là dựng được khi biết 3 cạnh, nên các yếu tố liên quan như chu vi (hiển nhiên), diện tích, độ dài các đường đặc biệt, bán kính các đường tròn đặc biệt,... đều sẽ phải tính được theo 3 cạnh.

Từ đó mà ta có công thức Heron, các công thức tính độ dài trung tuyến

$$r = \frac{S}{p},\quad R = \frac{abc}{4S}, \dots$$

Những công thức này ta đã được biết từ cấp 2. Nhưng tam giác lại còn có thể dựng được khi biết hai cạnh và góc xen giữa, cũng như biết hai góc và cạnh xen giữa (do tổng ba góc bằng $$180^\circ$$ nên điều này cũng có nghĩa là ta biết cả 3 góc). Như vậy các yếu tố trong tam giác sẽ tính được theo hai cạnh và góc xen giữa. Điều này khá hiển nhiên với diện tích vì ta có công thức $$S = \frac{1}{2}bc\sin A$$. Nhưng chu vi thì sao? Để tìm chu vi, ta sẽ phải tìm cạnh thứ ba, và công thức để tìm độ dài cạnh thứ ba theo độ dài hai cạnh và góc xen giữa chính là định lý hàm số cos:

$$a^2 = b^2 + c^2 - 2bc\cos A.$$

Định lý này, một mặt khác cũng giúp chúng ta tìm được độ lớn các góc khi biết độ dài 3 cạnh của tam giác, một vấn đề mà ở trên ta chưa nhắc đến. Cụ thể

$$\cos A = \frac{b^2 + c^2 - a^2}{2bc}.$$

Cuối cùng để hoàn chỉnh bức tranh về 3 điều kiện bằng nhau của các tam giác, ta chú ý rằng trường hợp bằng nhau g-c-g hay cách xác định tam giác khi biết 2 góc và 1 cạnh dẫn chúng ta đến định lý hàm số sin

$$\frac{\sin A}{a} = \frac{\sin B}{b} = \frac{\sin C}{c} = \frac{1}{2R}.$$

## 2. Định lý hàm số cos, phép chứng minh và vài hệ quả

Có nhiều cách chứng minh định lý hàm số cos, trong đó cách ngắn gọn và hiện đại nhất là dùng véc-tơ và tích vô hướng. Tuy nhiên bản thân tôi thích chứng minh định lý hàm số cos bằng cách sử dụng định lý Pythagore. Tôi rất thích cái quan hệ biện chứng: *Định lý hàm số cos là mở rộng của định lý Pythagore, được chứng minh bằng cách sử dụng định lý Pythagore.*

Xét tam giác $$ABC$$ có $$BC = a$$, $$CA = b$$, $$AB = c$$. Xét trường hợp $$A$$ nhọn. Trong hai góc $$B$$ và $$C$$ có ít nhất một góc nhọn. Giả sử đó là $$C$$. Hạ đường cao $$BH$$ xuống $$AC$$. Khi đó $$AH = c\cos A$$, $$CH = b - c\cos A$$, $$BH = c\sin A$$.

Áp dụng định lý Pythagore cho tam giác $$BCH$$:

$$a^2 = BC^2 = BH^2 + CH^2 = (c\sin A)^2 + (b - c\cos A)^2 = c^2 + b^2 - 2bc\cos A.$$

Định lý được chứng minh.

Từ định lý hàm số cos và công thức $$\sin A = \frac{2S}{bc}$$, ta suy ra

$$\cot A = \frac{\cos A}{\sin A} = \frac{\frac{b^2+c^2-a^2}{2bc}}{\frac{2S}{bc}} = \frac{b^2 + c^2 - a^2}{4S}.$$

Đó chính là *định lý hàm số cot*.

Cũng từ $$\cos A = \frac{b^2 + c^2 - a^2}{2bc}$$, ta suy ra

$$\sin A = \sqrt{1 - \left(\frac{b^2 + c^2 - a^2}{2bc}\right)^2} = \frac{\sqrt{(a+b+c)(a+b-c)(b+c-a)(c+a-b)}}{2bc}.$$

Từ đó suy ra công thức tính diện tích tam giác theo độ dài các cạnh

$$S = \sqrt{p(p-a)(p-b)(p-c)}.$$

Đó chính là *công thức Heron*, và tất nhiên cũng từ đây thì ta suy ra

$$\frac{\sin A}{a} = \frac{\sin B}{b} = \frac{\sin C}{c} = \frac{2S}{abc},$$

chính là *định lý hàm số sin*.

## 3. Định lý Ptolemy

**Định lý Ptolemy.** *Cho tứ giác $$ABCD$$ nội tiếp một đường tròn, khi đó ta có đẳng thức*

$$AB \cdot CD + AD \cdot BC = AC \cdot BD.$$

Định lý Ptolemy có nhiều cách chứng minh khác nhau như cách chứng minh sử dụng tam giác đồng dạng, sử dụng phép nghịch đảo, sử dụng số phức, sử dụng lượng giác (thông qua định lý hàm số sin). Ở đây ta sẽ trình bày cách chứng minh sử dụng định lý hàm số cos.

Để tiện trình bày, ta đặt $$AB = a$$, $$BC = b$$, $$CD = c$$, $$DA = d$$, $$AC = x$$ và $$BD = y$$. Áp dụng định lý hàm số cos cho các tam giác $$ABC$$, $$ADC$$ ta có

$$\cos B = \frac{a^2 + b^2 - x^2}{2ab}, \quad \cos D = \frac{c^2 + d^2 - x^2}{2cd}.$$

Vì $$B + D = 180^\circ$$ nên $$\cos B + \cos D = 0$$. Từ đây ta tính được

$$x^2 = \frac{cd(a^2 + b^2) + ab(c^2 + d^2)}{ab + cd} = \frac{(ac + bd)(ad + bc)}{ab + cd}.$$

Hoàn toàn tương tự ta có

$$y^2 = \frac{(ac + bd)(ab + cd)}{ad + bc}.$$

Từ đây suy ra $$x^2 y^2 = (ac + bd)^2$$ tức là $$xy = ac + bd$$, và ta có điều phải chứng minh.

Chú ý là từ lời giải trên ta tính được

$$\cos B = \frac{a^2 + b^2 - c^2 - d^2}{2(ab + cd)},$$

và

$$\sin B = \frac{\sqrt{(a+b+c-d)(b+c+d-a)(c+d+a-b)(d+a+b-c)}}{2(ab + cd)}.$$

Từ đây, do

$$S_{ABCD} = S_{ABC} + S_{ADC} = \frac{1}{2}ab\sin B + \frac{1}{2}cd\sin D,$$

ta tìm được *công thức Heron cho tứ giác nội tiếp*

$$S = S_{ABCD} = \sqrt{(p-a)(p-b)(p-c)(p-d)},$$

với $$p = \frac{a+b+c+d}{2}$$ là nửa chu vi của tứ giác.

Sử dụng thêm định lý hàm số sin, ta sẽ tính được bán kính đường tròn ngoại tiếp tứ giác

$$R = \frac{\sqrt{(ab+cd)(ad+bc)(ac+bd)}}{4S}.$$

Phép chứng minh định lý Ptolemy và việc tính các đại lượng liên quan cho chúng ta một kết luận thú vị. Mặc dù không thể xác định một tứ giác khi biết độ dài 4 cạnh (theo thứ tự) của nó, nhưng tứ giác này sẽ xác định nếu ta biết thêm rằng nó là tứ giác nội tiếp. Có một điều thú vị là, trong tất cả các tứ giác có 4 cạnh $$a, b, c, d$$ (theo thứ tự) cho trước thì *tứ giác nội tiếp có diện tích lớn nhất*.

Ta chứng minh sự kiện này bằng cách sử dụng công thức Heron cho tam giác. Thật vậy, giả sử $$x$$ là độ dài đường chéo $$AC$$. Khi đó diện tích tứ giác $$ABCD$$ bằng tổng diện tích hai tam giác $$ABC$$ và $$ACD$$.

Áp dụng công thức Heron tính diện tích tam giác, ta có

$$4S_{ABCD} = \sqrt{4a^2b^2 - (a^2 + b^2 - x^2)^2} + \sqrt{4c^2d^2 - (c^2 + d^2 - x^2)^2}.$$

Áp dụng bất đẳng thức

$$\sqrt{A^2 - B^2} + \sqrt{C^2 - D^2} \leqslant \sqrt{(A + C)^2 - (B + D)^2},$$

đúng với $$\lvert B\rvert \leqslant A$$, $$\lvert D\rvert \leqslant C$$. Ta có

$$\sqrt{4a^2b^2 - (a^2 + b^2 - x^2)^2} + \sqrt{4c^2d^2 - (x^2 - c^2 - d^2)^2} \leqslant \sqrt{(2ab + 2cd)^2 - (a^2 + b^2 - c^2 - d^2)^2}.$$

Dấu bằng xảy ra khi

$$\frac{2ab}{a^2 + b^2 - x^2} = \frac{2cd}{x^2 - c^2 - d^2},$$

tức là khi

$$x^2 = \frac{ab(c^2 + d^2) + cd(a^2 + b^2)}{ab + cd},$$

chính là độ dài đường chéo của tứ giác nội tiếp mà ta đã tính ở trên.

## 4. Định lý Napoleon

**Định lý Napoleon.** *Cho tam giác $$ABC$$. Dựng ra phía ngoài tam giác các tam giác đều $$BCA_1$$, $$CAB_1$$, $$ABC_1$$. Gọi $$A_2, B_2, C_2$$ là tâm các tam giác đều này. Tương tự, dựng các tam giác đều $$BCA_3$$, $$CAB_3$$, $$ABC_3$$ vào phía trong tam giác và gọi $$A_4, B_4, C_4$$ là tâm các tam giác này. Chứng minh rằng $$A_2B_2C_2$$ và $$A_4B_4C_4$$ là các tam giác đều và hiệu diện tích hai tam giác đều này bằng diện tích tam giác $$ABC$$.*

Áp dụng định lý hàm số cos, ta có

$$\begin{aligned}
B_2C_2^2 &= AB_2^2 + AC_2^2 - 2AB_2 \cdot AC_2 \cos(B_2AC_2) \\
&= \frac{c^2}{3} + \frac{b^2}{3} - \frac{2}{3}bc\cos(A + 60^\circ) \\
&= \frac{c^2}{3} + \frac{b^2}{3} - \frac{2}{3}bc\left(\frac{1}{2}\cos A - \frac{\sqrt{3}}{2}\sin A\right) \\
&= \frac{a^2 + b^2 + c^2}{6} + \frac{2S}{\sqrt{3}}.
\end{aligned}$$

Tương tự, ta cũng tính được $$C_2A_2^2$$, $$A_2B_2^2$$ bằng với $$\frac{a^2+b^2+c^2}{6} + \frac{2S}{\sqrt{3}}$$. Suy ra tam giác $$A_2B_2C_2$$ đều và có diện tích bằng

$$\left(\frac{a^2 + b^2 + c^2}{6} + \frac{2S}{\sqrt{3}}\right)\frac{\sqrt{3}}{4} = \frac{(a^2 + b^2 + c^2)\sqrt{3}}{24} + \frac{S}{2}.$$

Hoàn toàn tương tự ta chứng minh được tam giác $$A_4B_4C_4$$ đều và có diện tích bằng

$$\left(\frac{a^2 + b^2 + c^2}{6} - \frac{2S}{\sqrt{3}}\right)\frac{\sqrt{3}}{4} = \frac{(a^2 + b^2 + c^2)\sqrt{3}}{24} - \frac{S}{2}.$$

Từ đó suy ra kết luận thứ hai của bài toán.

## 5. Bài toán 5 đường tròn

**Bài toán.** *Cho ba đường tròn bán kính $$R_1, R_2, R_3$$ đôi một tiếp xúc ngoài với nhau. Khi đó sẽ tồn tại hai đường tròn cùng tiếp xúc với cả 3 đường tròn này, gồm một đường tròn nhỏ có bán kính $$r$$ và một đường tròn lớn bán kính $$R$$ (đường tròn lớn có thể suy biến thành đường thẳng, khi đó ta coi $$R = \infty$$). Chứng minh rằng ta có hệ thức*

$$\frac{1}{r} \pm \frac{1}{R} = 2\left(\frac{1}{R_1} + \frac{1}{R_2} + \frac{1}{R_3}\right).$$

*Ở đây dấu $$+$$ hay dấu $$-$$ phụ thuộc đường tròn lớn tiếp xúc ngoài hay tiếp xúc trong với 3 đường tròn đã cho.*

Có nhiều cách tiếp cận để chứng minh định lý này. Ở đây ta đưa ra cách giải sử dụng định lý hàm số cos. Gọi $$O_1, O_2, O_3$$ lần lượt là tâm các đường tròn bán kính $$R_1, R_2, R_3$$ tương ứng, $$O$$ là tâm đường tròn nhỏ tiếp xúc 3 đường tròn nói trên. Gọi $$\alpha, \beta, \gamma$$ là số đo các góc $$O_2OO_3$$, $$O_3OO_1$$, $$O_1OO_2$$. Vì $$\alpha + \beta + \gamma = 360^\circ$$ nên ta dễ dàng chứng minh được

$$\cos^2\alpha + \cos^2\beta + \cos^2\gamma - 2\cos\alpha\cos\beta\cos\gamma = 1. \tag{1}$$

Áp dụng định lý hàm số cos cho tam giác $$O_2OO_3$$ với chú ý $$O_2O_3 = R_2 + R_3$$, $$OO_2 = r + R_2$$, $$OO_3 = r + R_3$$, ta được

$$\cos\alpha = \frac{(r + R_2)^2 + (r + R_3)^2 - (R_2 + R_3)^2}{2(r + R_2)(r + R_3)} = \frac{r^2 + rR_2 + rR_3 - R_2R_3}{(r + R_2)(r + R_3)}.$$

Tương tự

$$\cos\beta = \frac{r^2 + rR_3 + rR_1 - R_3R_1}{(r + R_3)(r + R_1)}, \quad \cos\gamma = \frac{r^2 + rR_1 + rR_2 - R_1R_2}{(r + R_1)(r + R_2)}.$$

Thay vào (1) rồi rút gọn, ta được

$$(R_1^2R_2^2 + R_2^2R_3^2 + R_3^2R_1^2 - 2R_1R_2R_3(R_1 + R_2 + R_3))r^2 - 2R_1R_2R_3(R_1R_2 + R_2R_3 + R_3R_1)r + R_1^2R_2^2R_3^2 = 0. \tag{2}$$

Đây chính là phương trình bậc 2 để tính $$r$$. Hoàn toàn tương tự, ta tìm được phương trình bậc 2 để tính $$R$$.

Nếu $$R_1^2R_2^2 + R_2^2R_3^2 + R_3^2R_1^2 - 2R_1R_2R_3(R_1 + R_2 + R_3) > 0$$ thì $$R$$ là nghiệm của (2), khi đó

$$\frac{1}{r} + \frac{1}{R} = \frac{r + R}{rR} = \frac{2R_1R_2R_3(R_1 + R_2 + R_3)}{R_1^2R_2^2R_3^2} = \frac{2}{R_1} + \frac{2}{R_2} + \frac{2}{R_3}.$$

Nếu $$R_1^2R_2^2 + R_2^2R_3^2 + R_3^2R_1^2 - 2R_1R_2R_3(R_1 + R_2 + R_3) < 0$$ thì $$-R$$ là nghiệm của (2), khi đó

$$\frac{1}{r} - \frac{1}{R} = \frac{r - R}{r(-R)} = \frac{2R_1R_2R_3(R_1 + R_2 + R_3)}{R_1^2R_2^2R_3^2} = \frac{2}{R_1} + \frac{2}{R_2} + \frac{2}{R_3}.$$

Chú ý điều kiện

$$R_1^2R_2^2 + R_2^2R_3^2 + R_3^2R_1^2 - 2R_1R_2R_3(R_1 + R_2 + R_3) = 0,$$

có thể biến đổi thành

$$(\sqrt{R_1R_2} + \sqrt{R_2R_3} - \sqrt{R_1R_3})(\sqrt{R_2R_3} + \sqrt{R_1R_3} - \sqrt{R_1R_2})(\sqrt{R_1R_2} - \sqrt{R_2R_3} + \sqrt{R_1R_3})(\sqrt{R_1R_2} + \sqrt{R_2R_3} + \sqrt{R_1R_3}) = 0.$$

Như vậy sẽ tương đương với

$$\sqrt{R_1R_2} + \sqrt{R_2R_3} - \sqrt{R_1R_3} = 0,$$

hoặc

$$-\sqrt{R_1R_2} + \sqrt{R_2R_3} + \sqrt{R_1R_3} = 0, \quad \sqrt{R_1R_2} - \sqrt{R_2R_3} + \sqrt{R_1R_3} = 0.$$

Về mặt hình học, các điều kiện này tương đương với tròn bán kính $$R_2$$ tiếp xúc với các đường tròn bán kính $$R_1, R_3$$ và tiếp xúc với tiếp tuyến chung của hai đường tròn này (các trường hợp còn lại cũng tương tự). Lúc này thì đường tiếp tuyến chung của ba đường tròn chính là *"đường tròn"* với bán kính $$R = \infty$$ tiếp xúc với cả ba đường tròn.

Trường hợp $$R_1^2R_2^2 + R_2^2R_3^2 + R_3^2R_1^2 - 2R_1R_2R_3(R_1 + R_2 + R_3) > 0$$, tương ứng với trường hợp tồn tại đường tròn bán kính $$R$$ tiếp xúc trong với ba đường tròn bán kính $$R_1, R_2, R_3$$ (và chứa cả 3 đường tròn).

Trường hợp $$R_1^2R_2^2 + R_2^2R_3^2 + R_3^2R_1^2 - 2R_1R_2R_3(R_1 + R_2 + R_3) < 0$$, tương ứng với trường hợp tồn tại đường tròn bán kính $$R$$ tiếp xúc ngoài với cả 3 đường tròn bán kính $$R_1, R_2, R_3$$ (nhưng không phải là đường tròn nhỏ bị kẹp giữa 3 đường tròn — đường tròn nhỏ này là đường tròn bán kính $$r$$).

## 6. Bài toán Việt Nam TST 1983

Trong kỳ thi chọn đội tuyển Việt Nam dự IMO 1983 có bài toán hình học sau. Không có nhiều thí sinh giải được bài này, vì lời giải bằng hình học thuần túy dường như khó tìm được. Người viết bài này đã giải được nó nhờ áp dụng định lý hàm số cos và các lý luận giải tích.

**(Việt Nam TST 1983).** *Cho 3 tia $$Ox, Oy, Oz$$ (không có hai tia nào trùng nhau hoặc đối nhau) và một đoạn thẳng có độ dài $$p$$. Chứng minh rằng tồn tại duy nhất bộ 3 điểm $$A, B, C$$ thuộc $$Ox, Oy, Oz$$ tương ứng sao cho chu vi của các tam giác $$OAB, OBC, OCA$$ đều bằng nhau và bằng $$2p$$.*

Gọi góc giữa các tia $$(Oy, Oz)$$, $$(Oz, Ox)$$, $$(Ox, Oy)$$ lần lượt là $$\alpha, \beta, \gamma$$. Giả sử đã dựng được các điểm $$A, B, C$$ thỏa mãn điều kiện đề bài. Đặt $$OA = x$$, $$OB = y$$, $$OC = z$$. Điều kiện chu vi tam giác $$OAB$$ bằng $$2p$$ có thể viết lại thành

$$x + y + \sqrt{x^2 + y^2 - 2xy\cos\gamma} = 2p.$$

Biến đổi tương đương đẳng thức này, ta được

$$x^2 + y^2 - 2xy\cos\gamma = 4p^2 - 4p(x + y) + x^2 + y^2 + 2xy,$$

tương đương với

$$p(x + y - p) = xy\cos^2\frac{\gamma}{2}.$$

Tương tự, ta có

$$p(y + z - p) = yz\cos^2\frac{\alpha}{2}, \quad p(z + x - p) = zx\cos^2\frac{\beta}{2}.$$

Từ phương trình thứ nhất và phương trình thứ ba ta rút ra được

$$y = \frac{p(p - x)}{p - x\cos^2\frac{\gamma}{2}}, \quad z = \frac{p(p - x)}{p - x\cos^2\frac{\beta}{2}}.$$

Thay vào phương trình thứ hai, ta được

$$p\left(\frac{p(p - x)}{p - x\cos^2\frac{\gamma}{2}} + \frac{p(p - x)}{p - x\cos^2\frac{\beta}{2}} - p\right) = \frac{p^2(p - x)^2\cos^2\frac{\alpha}{2}}{\left(p - x\cos^2\frac{\gamma}{2}\right)\left(p - x\cos^2\frac{\beta}{2}\right)},$$

hay là

$$\frac{p - x}{p - x\cos^2\frac{\gamma}{2}} + \frac{p - x}{p - x\cos^2\frac{\beta}{2}} - 1 - \frac{(p - x)^2\cos^2\frac{\alpha}{2}}{\left(p - x\cos^2\frac{\gamma}{2}\right)\left(p - x\cos^2\frac{\beta}{2}\right)} = 0. \tag{3}$$

Bài toán quy về việc chứng minh phương trình (3) có nghiệm duy nhất $$x$$ với $$0 < x < p$$.

**Lời giải năm 1983.** Đặt $$f(x)$$ là biểu thức ở vế trái (xem $$x$$ là ẩn số, còn lại là tham số) thì $$f$$ là hàm liên tục trên $$[0, p]$$ và ta có $$f(p) = -1$$ và

$$f(0) = 1 + 1 - 1 - \cos^2\frac{\alpha}{2} = \sin^2\frac{\alpha}{2} > 0.$$

Do đó theo tính chất của hàm liên tục, tồn tại $$x_0 \in (0, p)$$ sao cho $$f(x_0) = 0$$.

Để chứng minh phương trình $$f(x) = 0$$ chỉ có một nghiệm duy nhất, ta chứng minh $$f(x)$$ là hàm giảm trên $$(0, p)$$. Sử dụng hằng đẳng thức $$u + v - 1 - uv = -(1 - u)(1 - v)$$, ta viết $$f(x)$$ lại dưới dạng

$$f(x) = -\frac{x}{p - x\cos^2\frac{\beta}{2}} \cdot \frac{x}{p - x\cos^2\frac{\gamma}{2}} \cdot \sin^2\frac{\beta}{2} \cdot \sin^2\frac{\gamma}{2} + \frac{p - x}{p - x\cos^2\frac{\beta}{2}} \cdot \frac{p - x}{p - x\cos^2\frac{\gamma}{2}}\sin^2\frac{\alpha}{2}.$$

Ta có $$\frac{x}{p - x\cos^2\frac{\beta}{2}}$$, $$\frac{x}{p - x\cos^2\frac{\gamma}{2}}$$ là các hàm số tăng trên $$[0, p]$$ còn $$\frac{p - x}{p - x\cos^2\frac{\beta}{2}}$$, $$\frac{p - x}{p - x\cos^2\frac{\gamma}{2}}$$ là các hàm số giảm trên $$[0, p]$$ (có thể tính đạo hàm của các hàm số này) và các biểu thức này đều dương nên suy ra $$f(x)$$ là hàm số giảm.

Vậy phương trình $$f(x) = 0$$ có nghiệm duy nhất $$x_0$$ thuộc $$(0, p)$$.

Lời giải này khá cồng kềnh và thực sự là rất... dũng cảm. Cái hàm $$f(x)$$ khủng khiếp ấy mà dám đi chứng minh là hàm giảm. Thực sự thì nếu tính đạo hàm trực tiếp thì đúng là kinh khủng. Ở đây ta đã biết tách $$f(x) = -Ag(x)h(x) + Bs(x)t(x)$$ với $$A, B > 0$$, $$g(x), h(x), s(x), t(x) > 0$$, $$g'(x) > 0$$, $$h'(x) > 0$$, $$s'(x) < 0$$, $$t'(x) < 0$$, từ đó suy ra

$$f'(x) = -A\big[g'(x)h(x) + g(x)h'(x)\big] + B\big[s'(x)t(x) + s(x)t'(x)\big] < 0.$$

Trong điều kiện phòng thi, thực sự không có thời gian để trau chuốt tìm lời giải đẹp hơn.

Sau này, khi giải lại bài này cùng các học sinh, tôi đã tìm ra cách giải gọn hơn, không cần dùng đến giải tích. Thậm chí còn giải ra luôn nghiệm tường minh.

**Cách 1.** Cụ thể thì phương trình (3) có thể biến đổi thành phương trình bậc hai

$$\left(\cos^2\frac{\alpha}{2} + \cos^2\frac{\beta}{2} \cdot \cos^2\frac{\gamma}{2} - \cos^2\frac{\beta}{2} - \cos^2\frac{\gamma}{2}\right)x^2 + 2p\sin^2\frac{\alpha}{2}x - p^2\sin^2\frac{\alpha}{2} = 0.$$

Lại đặt vế trái là $$f(x)$$ thì

$$f(0) = -p^2\sin^2\frac{\alpha}{2} < 0, \quad f(p) = p^2\sin^2\frac{\beta}{2} \cdot \sin^2\frac{\gamma}{2} > 0,$$

nên theo định lý về dấu của tam thức bậc hai, phương trình $$f(x) = 0$$ có nghiệm thuộc $$(0, p)$$. Ta có

$$f'(x) = 2\left(\cos^2\frac{\alpha}{2} + \cos^2\frac{\beta}{2} \cdot \cos^2\frac{\gamma}{2} - \cos^2\frac{\beta}{2} - \cos^2\frac{\gamma}{2}\right)x + 2p\sin^2\frac{\alpha}{2}.$$

Vì $$f'(x)$$ là hàm bậc nhất và

$$f'(0) = 2p\sin^2\frac{\alpha}{2} > 0,$$

$$f'(p) = 2\left(\cos^2\frac{\alpha}{2} + \cos^2\frac{\beta}{2} \cdot \cos^2\frac{\gamma}{2} - \cos^2\frac{\beta}{2} - \cos^2\frac{\gamma}{2}\right)p + 2p\sin^2\frac{\alpha}{2} = 2p\sin^2\frac{\beta}{2} \cdot \sin^2\frac{\gamma}{2} > 0.$$

Nên suy ra $$f'(x) > 0$$ với mọi $$x$$ thuộc $$[0, p]$$. Suy ra phương trình $$f(x) = 0$$ có nghiệm duy nhất thuộc $$(0, p)$$.

**Cách 2.** Đặt $$X = \frac{x}{p}$$, $$Y = \frac{y}{p}$$, $$Z = \frac{z}{p}$$. Phương trình

$$p(x + y - p) = xy\cos^2\frac{\gamma}{2},$$

có thể viết lại thành

$$X + Y - 1 = XY\cos^2\frac{\gamma}{2},$$

hay là

$$(1 - X)(1 - Y) = XY\sin^2\frac{\gamma}{2}.$$

Tương tự ta có các đẳng thức

$$(1 - Y)(1 - Z) = YZ\sin^2\frac{\alpha}{2}, \quad (1 - Z)(1 - X) = ZX\sin^2\frac{\beta}{2}.$$

Nhân các hệ thức này vế theo vế rồi khai căn, ta được

$$(1 - X)(1 - Y)(1 - Z) = XYZ\sin\frac{\alpha}{2}\sin\frac{\beta}{2}\sin\frac{\gamma}{2},$$

từ đây suy ra

$$1 - Z = \frac{Z\sin\frac{\alpha}{2}\sin\frac{\beta}{2}}{\sin\frac{\gamma}{2}},$$

do đó

$$Z = \frac{\sin\frac{\gamma}{2}}{\sin\frac{\gamma}{2} + \sin\frac{\alpha}{2}\sin\frac{\beta}{2}}.$$

Tương tự tìm được $$X, Y$$.

## 7. Một bài toán đại số giải bằng hình học

Ở trên, ta đã giải một bài toán hình học bằng phương pháp đại số thông qua định lý hàm số cos. Bây giờ, ở chiều ngược lại, ta cùng đến với một bài toán thuần túy đại số nhưng đã được giải khá hiệu quả bằng phương pháp hình học.

**Bài toán.** *Cho $$a, b, c, d$$ là các số thực dương thỏa mãn $$a^2 + d^2 - ad = b^2 + c^2 + bc$$ và $$a^2 + b^2 = c^2 + d^2$$. Tìm giá trị của*

$$\frac{ab + cd}{ad + bc}.$$

Thoạt nhìn thì đây là bài toán đại số thuần túy, chả có một tí hình học nào. Sau một hồi biến đổi đại số, tình hình có vẻ rối. Về nguyên tắc thì với 4 ẩn số thuần nhất, ta cần 3 phương trình mới giải được. Mà ở đây chỉ có 2.

Các biểu thức $$a^2 + d^2 - ad$$, $$b^2 + c^2 + bc$$ gợi đến các ý tưởng hình học. Cụ thể là định lý hàm số cos với các góc $$60^\circ$$ và $$120^\circ$$. Theo gợi ý này, lời giải thứ nhất đã được tìm ra.

**Cách 1.** Dựng tam giác $$ABD$$ có $$AB = a$$, $$AD = d$$ và $$\angle BAD = 60^\circ$$. Theo định lý hàm số cos thì $$BD^2 = a^2 + d^2 - ad = b^2 + c^2 + bc$$. Vì $$(b - c)^2 < b^2 + c^2 + bc < (b + c)^2$$ nên ta dựng được tam giác $$BDC$$ sao cho $$BC = c$$, $$DC = b$$ ($$C$$ và $$A$$ nằm khác phía đối với đường thẳng $$BD$$).

Lại áp dụng định lý hàm số cos ta suy ra $$\angle BCD = 120^\circ$$. Vì

$$\angle BAD + \angle BCD = 60^\circ + 120^\circ = 180^\circ,$$

nên tứ giác $$ABCD$$ nội tiếp. Áp dụng định lý Ptolemy ta suy ra $$ab + cd = AC \cdot BD$$.

Vì $$a^2 + b^2 = c^2 + d^2$$ nên tứ giác $$ABCD$$ có hai đường chéo vuông góc, suy ra

$$AC \cdot BD = 2S_{ABCD}.$$

Tức là ta có

$$ab + cd = 2S_{ABCD}. \tag{4}$$

Cuối cùng, áp dụng công thức tính diện tích tam giác theo hai cạnh và góc xen giữa ta có

$$2S_{ABCD} = 2S_{ABD} + 2S_{BCD} = ad\sin 60^\circ + bc\sin 120^\circ = (ad + bc)\frac{\sqrt{3}}{2}. \tag{5}$$

Từ (4) và (5) ta suy ra $$\frac{ab + cd}{ad + bc} = \frac{\sqrt{3}}{2}$$.

Khá hài lòng. Nhưng có vẻ vẫn còn phức tạp quá. Giải gì mà dùng hết tất cả các kiến thức hình học thế này?

Suy nghĩ một chút, ta thấy bước dựng tam giác $$BDC$$ có thể làm khác đi một chút, để tận dụng điều kiện $$a^2 + b^2 = c^2 + d^2$$ một cách đơn giản hơn. Cụ thể là ta dựng tam giác $$BDC$$ sao cho $$BC = b$$, $$DC = c$$ ($$C$$ và $$A$$ nằm khác phía đối với đường thẳng $$BD$$). Cũng tương tự như trên $$ABCD$$ là tứ giác nội tiếp. Áp dụng định lý hàm số cos vào các tam giác $$ADC$$ và $$ABC$$, ta có

$$AC^2 = c^2 + d^2 - 2cd\cos D = a^2 + b^2 - 2ab\cos B.$$

Suy ra $$cd\cos D = ab\cos B$$. Vì $$B$$ và $$D$$ bù nhau nên từ đây suy ra $$\cos B = \cos D = 0$$, tức là $$B = D = 90^\circ$$. Bây giờ thì chỉ cần tính diện tích tứ giác $$ABCD$$ bằng hai cách là ra

$$S_{ABCD} = S_{ABC} + S_{ADC} = S_{BCD} + S_{BAD}.$$

$$\frac{ab}{2} + \frac{cd}{2} = \frac{ad\sin 60^\circ}{2} + \frac{bc\sin 120^\circ}{2}.$$

Suy ra $$\frac{ab + cd}{ad + bc} = \frac{\sqrt{3}}{2}$$. Đó chính là cách giải thứ hai.

**Nhận xét.** Thực ra có cách giải thuần túy đại số rất đẹp cho bài toán này, cụ thể như sau. Ta có

$$ad + bc = a^2 + d^2 - b^2 - c^2 = 2(a^2 - c^2) = 2(d^2 - b^2).$$

Mặt khác

$$(a^2 - c^2)(d^2 - b^2) = (ad + bc)^2 - (ab + cd)^2.$$

Từ đó

$$\frac{(ad + bc)^2}{4} = (ad + bc)^2 - (ab + cd)^2,$$

cho nên

$$(ab + cd)^2 = \frac{3}{4}(ad + bc)^2.$$

Suy ra

$$P = \frac{ab + cd}{ad + bc} = \frac{\sqrt{3}}{2}.$$

Tuy nhiên thì cách giải dùng hình học vẫn rất độc đáo.
