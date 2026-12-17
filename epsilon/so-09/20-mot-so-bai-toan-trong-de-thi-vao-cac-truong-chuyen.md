---
layout: epsilon_article
issue_slug: "so-09"
slug: "20-mot-so-bai-toan-trong-de-thi-vao-cac-truong-chuyen"
section: "Đề thi - Lời giải"
title: "Một số bài toán trong đề thi vào các trường chuyên"
author: "Ban biên tập"
pages: "175–184"
year: 2016
lang: vi
permalink: /epsilon/so-09/mot-so-bai-toan-trong-de-thi-vao-cac-truong-chuyen/
---

*Ban biên tập (Lời giải: Trịnh Huy Vũ; Nhận xét: Trần Quang Hùng)*

Trong bài viết này, chúng tôi giới thiệu một số bài toán trích trong các đề thi vào các trường Chuyên trên toàn Quốc vừa diễn ra trong cuối tháng 5 và đầu tháng 6.

**Bài 0.1.** *(Trích đề thi vào 10 Chuyên Phan Bội Châu - Nghệ An)*
Giải phương trình

$$\sqrt{5 - 3x} + \sqrt{x + 1} = \sqrt{3x^2 - 4x + 4}.$$

**Lời giải.** Điều kiện: $$-1 \leqslant x \leqslant \frac{5}{3}$$.

Bình phương hai vế của phương trình ta được

$$2\sqrt{(5 - 3x)(x + 1)} = 3x^2 - 2x - 2.$$

Đặt $$t = \sqrt{(5 - 3x)(x + 1)} = \sqrt{-3x^2 + 2x + 5}$$, $$t \geqslant 0$$ ta có phương trình

$$t^2 + 2t - 3 = 0 \iff t = 1 \quad (\text{do } t \geqslant 0).$$

Suy ra

$$\sqrt{-3x^2 + 2x + 5} = 1 \iff 3x^2 - 2x - 4 = 0 \iff x = \frac{1 \pm \sqrt{13}}{6}.$$

Kết hợp điều kiện ta có: $$x = \frac{1 \pm \sqrt{13}}{6}$$ là nghiệm của phương trình.

**Bài 0.2.** *(Trích đề thi vào 10 Chuyên Toán PTNK)*
Tìm $$a \geqslant 1$$ để phương trình

$$ax^2 + (1 - 2a)x + 1 - a = 0$$

có hai nghiệm phân biệt $$x_1, x_2$$ thỏa mãn

$$x_2^2 - ax_1 = a^2 - a - 1 \tag{1}$$

**Lời giải.** Với bài toán liên quan đến nghiệm của phương trình bậc hai thì công cụ ta thường sử dụng là định lí Vi-ét. Với điều kiện $$x_2^2 - ax_1 = a^2 - a - 1$$ thì ta kết hợp với điều kiện

$$ax_2^2 + (1 - 2a)x_2 + 1 - a = 0 \tag{2}$$

để xử lí. Dựa vào định lí Vi-ét, ta có thể thay $$x_1 = \frac{2a - 1}{a} - x_2$$ để biến đổi (1) về đẳng thức chỉ chứa $$x_2$$ và $$a$$. Cụ thể:

$$\begin{aligned}
x_2^2 - ax_1 = a^2 - a - 1 &\iff x_2^2 - a\left(\frac{2a - 1}{a} - x_2\right) = a^2 - a - 1 \\
&\iff ax_2^2 + a^2 x_2 = a^3 + a^2 - 2a.
\end{aligned} \tag{3}$$

Kết hợp (2) với (3) ta được

$$\begin{aligned}
(a^2 + 2a - 1)x_2 &= a^3 + a^2 - 3a + 1 \\
&= (a - 1)(a^2 + 2a - 1) \\
&\iff x_2 = a - 1
\end{aligned}$$

(do $$a \geqslant 1$$ nên $$a^2 + 2a - 1 > 0$$).

Thay $$x_2 = a - 1$$ vào (2) ta tìm được $$a = 1, a = 3$$.

**Bài 0.3.** *(Trích đề thi vào Trường Chuyên Lê Quý Đôn Khánh Hòa)*
Giải hệ phương trình

$$\begin{cases}
(x^2 - xy)(xy - y^2) = 25 & (1) \\
\sqrt{x^2 - xy} + \sqrt{xy - y^2} = 3(x - y) & (2)
\end{cases}$$

**Lời giải.** Từ phương trình (2) ta có $$x - y \geqslant 0$$ nên $$x, y \geqslant 0$$. Hơn nữa $$x = y$$ không là nghiệm của hệ, do đó (2) tương đương với

$$\begin{aligned}
\sqrt{x} + \sqrt{y} = 3\sqrt{x - y} &\iff x + y + 2\sqrt{xy} = 9(x - y) \\
&\iff 4x - \sqrt{xy} - 5y = 0 \\
&\iff (\sqrt{x} + \sqrt{y})(4\sqrt{x} - 5\sqrt{y}) = 0 \\
&\iff y = \frac{16}{25} x \quad (\text{do } x = y = 0 \text{ không là nghiệm}).
\end{aligned}$$

Thay vào (1) ta tìm được nghiệm của hệ: $$(x; y) = \left(\frac{25}{6}; \frac{8}{3}\right)$$.

**Bài 0.4.** *(Trích đề thi vào Trường Chuyên Lê Quý Đôn Vũng Tàu)*
Cho đa thức $$f(x) = x^2 + bx + c$$. Biết $$b, c$$ là các hệ số dương và $$f(x)$$ có nghiệm. Chứng minh

$$f(2) \geqslant 9\sqrt[3]{c}.$$

**Lời giải.** Từ giả thiết $$f(x)$$ có nghiệm ta có:

$$\Delta = b^2 - 4c \geqslant 0 \implies b^2 \geqslant 4c \iff b \geqslant 2\sqrt{c}.$$

Và $$f(2) = 2b + c + 4 \geqslant 4\sqrt{c} + c + 4$$. Do đó, để chứng minh bài toán ta chỉ cần chứng minh được:

$$c + 4\sqrt{c} + 4 \geqslant 9\sqrt[3]{c}. \tag{1}$$

Để chứng minh (1) ta có thể sử dụng bất đẳng thức Cô-si hoặc biến đổi tương đương. Chẳng hạn ta dùng bất đẳng thức Cô-si như sau

$$c + 4\sqrt{c} + 4 = 2\left(\sqrt{c} + \sqrt{c} + 1\right) + (c + 1 + 1) \geqslant 2 \cdot 3\sqrt[3]{c} + 3\sqrt[3]{c} = 9\sqrt[3]{c}.$$

**Bài 0.5.** *(Trích đề thi vào 10 Trường Chuyên Lý Tự Trọng - Cần Thơ)*
Cho $$a, b, c$$ là độ dài ba cạnh của một tam giác thỏa mãn $$2ab + 3bc + 4ca = 5abc$$. Tìm GTNN của biểu thức

$$P = \frac{7}{a + b - c} + \frac{6}{b + c - a} + \frac{5}{c + a - b}.$$

**Lời giải.** Từ giả thiết ta có $$\frac{3}{a} + \frac{4}{b} + \frac{2}{c} = 5$$. Nhận thấy $$(a + b - c) + (b + c - a) = 2b$$, $$(b + c - a) + (c + a - b) = 2c$$, $$(c + a - b) + (a + b - c) = 2a$$ và $$7 = 4 + 3$$, $$6 = 4 + 2$$, $$5 = 3 + 2$$ nên ta phân tích

$$P = 4\left(\frac{1}{a + b - c} + \frac{1}{b + c - a}\right) + 3\left(\frac{1}{a + b - c} + \frac{1}{c + a - b}\right) + 2\left(\frac{1}{b + c - a} + \frac{1}{c + a - b}\right).$$

Áp dụng bất đẳng thức $$\frac{1}{x} + \frac{1}{y} \geqslant \frac{4}{x + y}$$ $$\forall x, y > 0$$, ta có

$$P \geqslant \frac{16}{2b} + \frac{12}{2a} + \frac{8}{2c} = 2\left(\frac{3}{a} + \frac{4}{b} + \frac{2}{c}\right) = 10.$$

Đẳng thức xảy ra khi $$a = b = c = \frac{9}{5}$$.

Vậy GTNN của $$P$$ bằng $$10$$.

**Bài 0.6.** *(Trích đề thi vào Trường Chuyên Lê Hồng Phong, Nam Định)*
Cho $$x, y, z$$ là các số thực thỏa mãn $$(x - y)(x - z) = 1$$ và $$y \neq z$$. Chứng minh:

$$\frac{1}{(x - y)^2} + \frac{1}{(y - z)^2} + \frac{1}{(z - x)^2} \geqslant 4.$$

**Lời giải.** Ta có $$(x - y) + (y - z) + (z - x) = 0$$, nên đặt $$a = x - y$$, $$b = x - z$$ ta có $$y - z = a - b$$ và $$ab = 1$$. Khi đó

$$\begin{aligned}
P &= \frac{1}{a^2} + \frac{1}{b^2} + \frac{1}{(a - b)^2} \\
&= ab\left(\frac{1}{a^2} + \frac{1}{b^2} + \frac{1}{a^2 + b^2 - 2ab}\right) \\
&= \frac{a}{b} + \frac{b}{a} + \frac{1}{\frac{a}{b} + \frac{b}{a} - 2} \\
&= t + \frac{1}{t - 2} \quad \left(\text{với } t = \frac{a}{b} + \frac{b}{a}\right) \\
&= \frac{(t - 3)^2}{t - 2} + 4 \geqslant 4.
\end{aligned}$$

Đẳng thức xảy ra chẳng hạn khi

$$\begin{cases}
y = x - \frac{\sqrt{5} - 1}{2} \\
z = x - \frac{\sqrt{5} + 1}{2}
\end{cases}$$

Vậy GTNN của $$P$$ bằng $$4$$.

**Bài 0.7.** *(Trích đề thi vào Trường Chuyên KHTN Vòng 2)*
1) Với $$x, y$$ là những số nguyên thỏa mãn đẳng thức $$\frac{x^2 - 1}{2} = \frac{y^2 - 1}{3}$$. Chứng minh rằng: $$x^2 - y^2 \vdots 40$$.
2) Tìm tất cả các cặp số nguyên $$(x; y)$$ thỏa mãn đẳng thức: $$x^4 + 2x^2 = y^3$$.

**Lời giải.** 1) Đề bài yêu cầu chứng minh $$x^2 - y^2 \vdots 40 = 8 \cdot 5$$ nên ta cần chứng minh $$x^2 - y^2 \vdots 5$$ và $$x^2 - y^2 \vdots 8$$.

Ta biết: Nếu $$x, y$$ cùng lẻ thì $$x^2 - y^2 \vdots 8$$ nên ta đi chứng minh $$x, y$$ lẻ.

Sử dụng tính chất tỉ lệ thức ta có:

$$\frac{x^2 - 1}{2} = \frac{y^2 - 1}{3} = y^2 - x^2$$

nên $$\frac{x^2 - 1}{2}$$ và $$\frac{y^2 - 1}{3}$$ là số nguyên.

Do đó $$x$$ là số lẻ, suy ra $$\frac{x^2 - 1}{2}$$ là số chẵn do đó $$\frac{y^2 - 1}{3}$$ là số chẵn do đó $$y^2$$ là số lẻ. Suy ra $$x^2 - y^2 \vdots 8$$.

Để chứng minh $$x^2 - y^2 \vdots 5$$ ta chứng minh $$x^2$$ và $$y^2$$ có cùng số dư khi chia cho $$5$$.

Từ giả thiết ta suy ra $$\frac{x^2 - 1}{2} = \frac{y^2 - 1}{3} = \frac{x^2 + y^2 - 2}{5}$$, từ đây ta có $$x^2 + y^2 - 2 \vdots 5$$.

Do $$a^2 \equiv 0, 1, -1 \pmod 5$$ nên ta có $$x^2 \equiv y^2 \equiv 1 \pmod 5 \implies x^2 - y^2 \vdots 5$$.

2) Ta có

$$x^4 + 2x^2 = y^3 \iff (x^2 + 1)^2 = (y + 1)(y^2 - y + 1).$$

Gọi $$d = (y + 1, y^2 - y + 1) = (y + 1, (y + 1)(y - 2) + 3) = (y + 1, 3) \implies d \mid 3$$.

Do $$d \mid x^2 + 1$$ và không tồn tại $$x$$ để $$x^2 + 1 \vdots 3$$ nên ta có $$d = 1$$.

Từ đó suy ra

$$\begin{cases}
y + 1 = m^2 \\
y^2 - y + 1 = n^2
\end{cases}$$

Mặt khác, ta có $$y + 1 > 0 \implies y \geqslant 0$$.

- Với $$y = 0$$ ta có $$x = 0$$.
- Xét $$y > 0$$, ta có

$$(m^2 - 2)^2 = y^2 - 2y + 1 < y^2 - y + 1 = n^2 < (y + 1)^2 = m^4.$$

Suy ra $$n = m^2 - 1 = y \implies y^2 - y + 1 = y^2 \implies y = 1$$ (không thỏa).

Vậy $$x = y = 0$$ là cặp nghiệm cần tìm.

**Bài 0.8.** *(Trích đề thi vào Trường Chuyên Lê Hồng Phong Nam Định)*
Trên bảng ban đầu ta ghi số $$2$$ và số $$4$$. Ta thực hiện cách viết thêm các số lên bảng như sau: nếu trên bảng đã có hai số, giả sử là $$a, b$$; với $$a \neq b$$, ta viết thêm lên bảng số có giá trị là $$a + b + ab$$. Hỏi với cách thực hiện như vậy, trên bảng có thể xuất hiện số $$2016$$ được hay không? Giải thích.

**Lời giải.** Ta có $$a + b + ab + 1 = (a + 1)(b + 1)$$, do đó các số ghi trên bảng ngoài hai số $$2$$ và $$4$$ thì các số khác khi cộng thêm $$1$$ ta được một hợp số. Tuy nhiên $$2016 + 1 = 2017$$ là số nguyên tố, nên $$2016$$ không thể xuất hiện trên bảng.

**Bài 0.9.** *(Trích đề thi vào Trường Chuyên Toán PTNK)*
Với mỗi số nguyên dương $$m > 1$$, kí hiệu $$s(m)$$ là ước nguyên dương lớn nhất của $$m$$ và khác $$m$$. Cho số tự nhiên $$n > 1$$, đặt $$n_0 = n$$ và lần lượt tính các số

$$n_1 = n_0 - s(n_0), \quad n_2 = n_1 - s(n_1), \quad \ldots, \quad n_{i+1} = n_i - s(n_i), \quad \ldots$$

Chứng minh rằng tồn tại số nguyên dương $$k$$ để $$n_k = 1$$ và tính $$k$$ khi $$n = 2^{16} \cdot 14^{17}$$.

**Lời giải.** Ta thấy dãy $$n_0, n_1, \ldots$$ là dãy giảm, do đó đến một lúc nào đó giá trị của dãy bằng $$1$$. Nên để chứng minh ý thứ nhất của bài toán ta có thể dùng phương pháp phản chứng.

Nếu không tồn tại $$k$$ để $$n_k = 1$$ thì dãy các số $$n_1, n_2, \ldots, n_{i+1}, \ldots$$ là dãy giảm và chứa vô hạn số nguyên dương không vượt quá $$n$$. Điều này vô lí. Suy ra tồn tại $$k$$ để $$n_k = 1$$.

Ta phân tích $$n = 2^{16} \cdot 14^{17} = 2^{33} \cdot 7^{17}$$.

Bằng cách thử một số trường hợp đặc biệt ta rút ra được các nhận xét sau:

- NX 1: Với $$n_0 = 2t$$ thì $$n_1 = t$$. Suy ra: Nếu $$n_0 = 2^\alpha$$ thì $$n_t = 2^{\alpha - t}$$ nên $$n_\alpha = 1$$.
- NX 2: Nếu $$n_0 = 3t$$, $$(t, 2) = 1$$ thì $$n_2 = t$$.
- NX 3: Nếu $$n_0 = 7t$$, $$t$$ không có ước nguyên tố nhỏ hơn $$7$$ thì $$n_4 = t$$. Suy ra $$n = 7^\alpha$$ thì $$n_{4\alpha} = 1$$.

Từ các nhận xét trên ta có:

Với $$n = 2^{33} \cdot 7^{17}$$ thì $$n_{33} = 7^{17}$$ nên $$n_{4 \cdot 17 + 33} = 1$$ hay $$k = 4 \cdot 17 + 33 = 101$$.

**Bài 0.10.** *(Trích đề thi vào Trường Chuyên KHTN Vòng 2)*
Cho tập hợp $$A = \{1, 2, 3, \ldots, n\}$$. Chứng minh rằng tồn tại một hoán vị của $$A$$ là

$$B = \{a_1, a_2, a_3, \ldots, a_n\}$$

sao cho với mọi $$1 \leqslant i < j < k \leqslant n$$ thì $$a_i + a_k \neq 2a_j$$.

**Lời giải.** Ta sẽ chứng minh bài toán bằng quy nạp một kết quả mạnh hơn là:

Cho tập hợp $$A = \{1, 2, \ldots, n\}$$. Chứng minh rằng tồn tại một hoán vị của $$A$$ là $$B = \{a_1, a_2, \ldots, a_n\}$$ được xếp trên đường tròn sao cho trung bình cộng của hai số bất kì không được đặt nằm giữa hai số đó.

Rõ ràng yêu cầu $$1 \leqslant i < j < k \leqslant n$$ thì $$a_i + a_k \neq 2a_j$$ thể hiện tính chất là trung bình cộng của hai số không nằm giữa hai số đó và trong trường hợp này là xét khi các số đặt trên một đường thẳng; bài toán vừa phát biểu rõ ràng là mạnh hơn.

Ta chứng minh rằng với mọi $$n = 2^m$$, $$m = 0, 1, 2, \ldots$$ thì có thể sắp xếp các số $$\{1, 2, 3, \ldots, n\}$$ lên đường tròn sao cho điều kiện được thoả mãn và sẽ quy nạp theo $$m$$.

- Với $$m = 0$$, hiển nhiên kết quả đúng.
- Giả sử $$(a_1, a_2, a_3, \ldots, a_{2^m})$$ là một cách sắp xếp thoả điều kiện. Xét các số $$1, 2, 3, \ldots, 2^{m+1}$$. Ta có cách sắp xếp sau

$$(b_1, b_2, \ldots, b_{2^m}, \ldots, b_{2^{m+1}}) = (2a_1 - 1, 2a_2 - 1, \ldots, 2a_{2^m} - 1, 2a_1, \ldots, 2a_{2^m})$$

cũng thoả điều kiện.

Thật vậy, xét hai số $$b_i, b_j$$ bất kỳ. Nếu $$b_i, b_j$$ cùng tính chẵn lẻ thì theo giả thiết quy nạp, trung bình cộng của $$b_i, b_j$$ không nằm ở giữa chúng. Còn nếu $$b_i, b_j$$ khác tính chẵn lẻ thì trung bình cộng của chúng không phải là số nguyên và tất nhiên không thuộc dãy đã cho.

Do đó, trong trường hợp $$n = 2^{m+1}$$, ta đã điền được thỏa mãn đề bài nên theo nguyên lí quy nạp thì có thể sắp xếp với mọi số tự nhiên $$n$$ có dạng $$n = 2^m$$.

Rõ ràng nếu có thể điền số đúng với số $$a$$ thì với $$b < a$$, ta cũng có thể xóa bớt một số số và quy tắc của đề bài vẫn được thỏa mãn.

Như thế ta có thể sắp xếp các số với mọi số tự nhiên $$n$$. Ta có đpcm.

**Bài 0.11.** *(Trích đề thi vào 10 Chuyên Toán khu vực TP Hà Nội)*
Cho $$2017$$ số hữu tỉ dương được viết trên đường tròn. Chứng minh rằng tồn tại hai số cạnh nhau được viết trên đường tròn sao cho khi bỏ hai số đó thì $$2015$$ số còn lại không thể chia thành hai nhóm sao cho tổng các số ở mỗi nhóm bằng nhau.

**Lời giải.** Ta thấy nếu bộ $$x_1, x_2, \ldots, x_{2017}$$ thỏa yêu cầu bài toán thì bộ $$kx_1, kx_2, \ldots, kx_{2017}$$ cũng thỏa yêu cầu bài toán với $$k$$ là số hữu tỉ dương bất kì. Do đó, ta chỉ cần chứng minh bài toán với $$2017$$ số nguyên dương và trong đó có ít nhất một số lẻ (vì các số đó đều là chẵn thì ta chia mỗi số cho $$2$$).

- Nếu $$2017$$ số đó đều lẻ thì ta có thể bỏ hai số liên tiếp bất kì và $$2015$$ số còn lại không thể chia thành hai nhóm có tổng các phần tử bằng nhau (vì tổng của $$2015$$ số đó là số lẻ).
- Nếu trong $$2017$$ số có ít nhất một số chẵn thì sẽ tồn tại hai số liên tiếp nhau khác tính chẵn lẻ và hai số liên tiếp nhau cùng tính chẵn lẻ. Do đó, nếu tổng của $$2017$$ số đã cho là số chẵn thì ta xóa hai số liên tiếp nhau mà khác tính chẵn lẻ, nếu tổng đó là số lẻ thì ta xóa hai số liên tiếp nhau cùng tính chẵn lẻ. Khi đó tổng của $$2015$$ số còn lại là số lẻ, nên không thể chia thành hai nhóm có tổng bằng nhau.

**Bài 0.12** *(THPT chuyên KHTN 2016 vòng 1)*. Cho tam giác $$ABC$$ nhọn nội tiếp đường tròn $$(O)$$ với $$AB < AC$$. Phân giác của $$\angle BAC$$ cắt $$BC$$ tại $$D$$ và cắt $$(O)$$ tại $$E$$ khác $$A$$. $$M$$ là trung điểm của đoạn thẳng $$AD$$. Đường thẳng $$BM$$ cắt $$(O)$$ tại $$P$$ khác $$B$$. Giả sử các đường thẳng $$EP$$ và $$AC$$ cắt nhau tại $$N$$.

1) Chứng minh rằng tứ giác $$APNM$$ nội tiếp và $$N$$ là trung điểm của $$AC$$.
2) Giả sử đường tròn $$(K)$$ ngoại tiếp tam giác $$EMN$$ cắt đường thẳng $$AC$$ tại $$Q$$ khác $$N$$. Chứng minh rằng $$B$$ và $$Q$$ đối xứng qua $$AE$$.
3) Giả sử $$(K)$$ cắt đường thẳng $$BM$$ tại $$R$$ khác $$M$$. Chứng minh rằng $$RA \perp RC$$.

![Hình 20.1](/public/epsilon/so-09/figures/fig20-01.svg)

**Lời giải.** 1) Do tứ giác $$ABEP$$ nội tiếp nên $$\angle MPN = \angle BPE = \angle BAE$$. Mà $$AE$$ lại là phân giác của $$\angle BAC$$, do vậy $$\angle BAE = \angle EAC = \angle MAN$$. Suy ra $$\angle MPN = \angle MAN$$. Vậy tứ giác $$APNM$$ nội tiếp.

Do $$P \in (O)$$ nên $$\angle APB = \angle ACB$$. Mặt khác, $$\angle APM = \angle ANM$$ (do tứ giác $$APNM$$ nội tiếp). Suy ra $$\angle ACB = \angle ANM$$. Do đó ta được $$MN \parallel BC$$. Mà $$M$$ lại là trung điểm của $$AD$$ nên theo tính chất đường trung bình suy ra $$N$$ là trung điểm của $$AC$$.

2) Do $$EMNQ$$ và $$APNM$$ là các tứ giác nội tiếp nên $$\angle EQC = \angle EMN = \angle APE = 180^\circ - \angle ABE$$. Suy ra $$\angle AQE = \angle ABE$$, kết hợp với $$\angle QAE = \angle BAE$$ ta được $$\angle AEB = \angle AEQ$$. Ta được $$\triangle AEB = \triangle AEQ$$ (g.c.g). Từ đó suy ra $$B, Q$$ đối xứng qua $$AE$$.

3) Do $$ERMN$$ và $$APNM$$ là các tứ giác nội tiếp nên $$\angle ERB = \angle MNE = \angle EAP = \angle EBR$$. Suy ra tam giác $$EBR$$ cân tại $$E$$, kết hợp với $$EB = EC$$ (do $$E$$ là trung điểm cung $$BC$$ không chứa $$A$$), ta được $$ER = EC$$. Mặt khác ta cũng có $$\angle REN = \angle PMN = \angle PAC = \angle NEC$$. Từ đó suy ra $$\triangle REN = \triangle CEN$$ (c.g.c), do đó $$NR = NC = NA$$. Suy ra $$\angle ARC = 90^\circ$$ hay $$RA \perp RC$$.

**Nhận xét 1.** *Đây là bài toán mới và nằm ở đề chung cho các thí sinh, ý 1) khá nhẹ nhàng ý 2) khó hơn một chút và ý 3) có tính phân loại. Cấu trúc đề bài chặt chẽ với 3 câu, ý 2) dùng ý 1) và ý 3) dùng cả ý 1) và 2). Kết quả này cũng nằm trong một bài toán có ý nghĩa khi thu gọn lại đề bài như sau*

**Bài 0.13** *(THPT chuyên KHTN 2016 vòng 2)*. Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. Phân giác $$AD$$ cắt $$(O)$$ tại $$E$$ khác $$A$$. $$N$$ là trung điểm $$AC$$. Đường tròn ngoại tiếp tam giác $$EMN$$ cắt $$MB$$ tại $$R$$ khác $$M$$. Chứng minh rằng $$RA \perp RC$$.

**Bài 0.14** *(THPT chuyên KHTN 2016 vòng 2)*. Cho hình vuông $$ABCD$$ nội tiếp đường tròn tâm $$(O)$$. $$P$$ là điểm thuộc cung nhỏ $$AD$$ của đường tròn $$(O)$$ và $$P$$ khác $$A, D$$. Các đường thẳng $$PB, PC$$ lần lượt cắt $$AD$$ tại $$M, N$$. Đường trung trực của $$AM$$ cắt đường thẳng $$AC, PB$$ lần lượt tại $$E, K$$. Đường trung trực $$DN$$ cắt các đường thẳng $$BD, PC$$ lần lượt tại $$F, L$$.

1) Chứng minh rằng ba điểm $$K, O, L$$ thẳng hàng.
2) Chứng minh rằng đường thẳng $$PO$$ đi qua trung điểm của đoạn thẳng $$EF$$.
3) Giả sử đường thẳng $$EK$$ cắt đường thẳng $$BD$$ tại $$S$$, các đường thẳng $$FL$$ và $$AC$$ cắt nhau tại $$T$$, đường thẳng $$ST$$ cắt các đường thẳng $$PB, PC$$ lần lượt tại $$U$$ và $$V$$. Chứng minh rằng bốn điểm $$K, L, U, V$$ cùng thuộc một đường tròn.

![Hình 20.2](/public/epsilon/so-09/figures/fig20-02.svg)

**Lời giải.** 1) Gọi $$G, H$$ lần lượt là trung điểm của $$AM$$ và $$DN$$. Ta có $$GK \parallel AB (\perp AM)$$ và $$HL \parallel DC (\perp DN)$$. Do vậy theo tính chất đường trung bình suy ra $$K, L$$ tương ứng là trung điểm của $$MB$$ và $$NC$$. Từ đây ta có $$OK$$ và $$OL$$ là đường trung bình của $$\triangle BMD$$ và $$\triangle CNA$$. Suy ra $$OK \parallel MD$$ và $$OL \parallel AN$$. Do đó, $$K, O, L$$ thẳng hàng (tiên đề Euclid).

2) Xét các tam giác $$AME$$ và $$DNF$$ lần lượt cân tại $$E, F$$, có $$\angle EAM = \angle FDN = 45^\circ$$ nên $$\triangle AME$$ và $$\triangle DNF$$ là các tam giác vuông cân, do đó $$ME \perp OA$$ và $$NF \perp OD$$. Đặt $$ME$$ cắt $$PO$$ tại $$I$$. Áp dụng định lý Thales cho $$MN \parallel BC$$ và $$MI \parallel BD (\perp OA)$$, ta được

$$\frac{PI}{PO} = \frac{PM}{PB} = \frac{PN}{PC}.$$

Suy ra $$IN \parallel OC$$ và $$IN \perp OD$$. Từ đó, $$I, N, F$$ thẳng hàng. Ta được $$OEIF$$ là hình chữ nhật. Vì vậy $$IO$$ đi qua trung điểm $$EF$$. Mà $$I \in PO$$, nên ta được $$PO$$ đi qua trung điểm $$EF$$.

3) Đặt $$PO$$ cắt $$ST$$ tại $$J$$. Do $$IM \parallel OB$$ và $$IN \parallel OC$$ nên $$\angle IMP = \angle OBP = \angle OPM$$ và $$\angle INP = \angle OCP = \angle IPN$$, vì vậy $$IP = IM = IN$$ hay $$I$$ là tâm ngoại tiếp của $$\triangle PMN$$. Mặt khác, từ $$ME \parallel SB$$ và $$KM = KB$$, áp dụng định lý Thales suy ra $$KE = KS$$ và $$\triangle OES$$ vuông cân tại $$O$$. Tương tự $$FL = LT$$ và $$\triangle OFT$$ vuông cân tại $$O$$. Từ đó ta được $$\triangle OEF = \triangle OST$$. Suy ra $$\angle OTS = \angle OFE = \angle POF = 90^\circ - \angle POE = 90^\circ - \angle JOT$$, vì vậy $$\angle OJT = 90^\circ$$ hay $$PO \perp ST$$. Từ đó suy ra $$\angle PVU = 90^\circ - \angle IPV = \frac{1}{2}\angle PIN = \angle PMN = \angle PKL$$ (do $$I$$ là tâm ngoại tiếp $$\triangle PMN$$ và $$MN \parallel KL$$). Do đó ta được tứ giác $$KLVU$$ nội tiếp.

**Nhận xét 2.** *Đây là bài toán mới và nằm ở đề thi vào các lớp chuyên toán, ý 1) khá nhẹ nhàng, ý 2) khó hơn một chút và ý 3) có tính phân loại. Cả ý 2) và ý 3) đều đòi hỏi phải dựng thêm hình phụ để làm bài, mục đích này làm đề thi trở nên rất khác biệt so với các đề trường khác. Cấu trúc đề bài chặt chẽ với 3 câu, ý 2) dùng ý 1) và ý 3) dùng ý 2). Kết quả này cũng nằm trong một bài toán có ý nghĩa khi thu gọn lại đề bài như sau*

**Bài 0.15.** Cho hình vuông $$ABCD$$ nội tiếp trong đường tròn $$(O)$$. $$P$$ là một điểm thuộc cung nhỏ $$AD$$ của $$(O)$$. $$PB, PC$$ lần lượt cắt đoạn $$AD$$ tại $$M, N$$. Trung trực của $$AM, DN$$ lần lượt cắt $$BD, AC$$ tại $$S, T$$. $$ST$$ cắt $$PC, PB$$ lần lượt tại $$U, V$$. Chứng minh rằng đường tròn đường kính $$UV$$ tiếp xúc $$(O)$$.

**Bài 0.16** *(THPT chuyên ĐHSP 2016 vòng 1)*. Cho ba điểm phân biệt $$A, M, B$$ thẳng hàng và $$M$$ nằm giữa $$A$$ và $$B$$. Trên cùng một nửa mặt phẳng bờ là đường thẳng $$AB$$ dựng hai tam giác đều $$AMC$$ và $$BMD$$. Gọi $$P$$ là giao điểm của $$AD$$ và $$BC$$.

1) Chứng minh $$AMPC$$ và $$BMPD$$ là các tứ giác nội tiếp.
2) Chứng minh rằng $$\sqrt{CP \cdot CB} + \sqrt{DP \cdot DA} = AB$$.
3) Đường nối tâm của hai đường tròn ngoại tiếp các tứ giác $$AMPC$$ và $$BMPD$$ cắt $$PA$$ và $$PB$$ tại $$E$$ và $$F$$. Chứng minh $$CDFE$$ là hình thang.

![Hình 20.3](/public/epsilon/so-09/figures/fig20-03.svg)

**Lời giải.** 1) Ta có $$MC = MA$$, $$MB = MD$$ và $$\angle CMB = \angle AMD = 120^\circ$$, do đó $$\triangle MCB = \triangle MAD$$ (c.g.c). Từ đó suy ra $$\angle MCP = \angle MAP$$ và $$\angle MBP = \angle MDP$$. Vậy $$AMPC$$ và $$BMPD$$ là các tứ giác nội tiếp.

2) Do $$\angle CMD = 180^\circ - \angle AMC - \angle BMD = 60^\circ = \angle MBD$$ nên $$CM$$ tiếp xúc với đường tròn ngoại tiếp $$\triangle BMD$$. Ta được $$\angle CMP = \angle MBP$$, suy ra $$\triangle CPM \sim \triangle CMB$$ (g.g), suy ra $$\frac{CP}{CM} = \frac{CM}{CB}$$ hay $$CM^2 = CP \cdot CB$$. Chứng minh tương tự ta cũng được $$DM^2 = DP \cdot DA$$.

Vậy $$\sqrt{CP \cdot CB} + \sqrt{DP \cdot DA} = CM + DM = AM + BM = AB$$.

3) Gọi $$I, J$$ lần lượt là tâm ngoại tiếp của các tứ giác $$AMPC$$ và $$BMPD$$. Ta có $$\angle EPM = \angle FPM = 60^\circ$$ nên $$E, F$$ đối xứng qua $$PM$$ và $$PEMF$$ là hình thoi. Do đó theo định lý Thales ta được $$\frac{AE}{AP} = \frac{AM}{AB} = \frac{PF}{PB}$$ hay $$\frac{AE}{PF} = \frac{AP}{PB}$$. Mặt khác ta có $$\angle PIA = 2\angle PMA = 2\angle PDB = \angle PJB$$ hay $$\triangle PIA \sim \triangle BJP$$, suy ra $$\frac{IA}{JP} = \frac{AP}{PB} = \frac{AE}{PF}$$, suy ra $$\triangle IAE \sim \triangle JPF$$ (c.g.c).

Từ đó ta được $$\frac{IE}{JF} = \frac{IA}{JP} = \frac{IC}{JD}$$, kết hợp $$\angle CIE = \angle DJF$$ (do $$IC \parallel JD (\perp AB)$$), ta được $$\triangle CIE \sim \triangle DJF$$ (c.g.c), suy ra $$\angle CEI = \angle DFJ$$. Do vậy, $$CE \parallel DF$$ hay $$CDFE$$ là hình thang.

**Nhận xét 3.** *Cấu hình của đề ra không mới nhưng ý 3) mới và phù hợp với phân loại. Bài toán có ba ý đúng theo cấu trúc một bài toán thi hình học rõ ràng kết hợp với hai ý đầu dễ và ý 3) phân loại phù hợp cho một đề thi chung. Kết quả này cũng nằm trong một bài toán có ý nghĩa khi tổng quát như sau*

**Bài 0.17.** Cho tam giác $$ABC$$ với $$D$$ thuộc đoạn $$BC$$. $$E, F$$ thuộc đoạn $$CA, AB$$ sao cho $$DE \parallel AB, DF \parallel AC$$. Đường tròn $$(K), (L)$$ ngoại tiếp tam giác $$DCF$$ và $$DBE$$ cắt nhau tại $$G$$ khác $$D$$. $$KL$$ cắt $$GB, GC$$ tại $$M, N$$. Chứng minh rằng $$FM \parallel EN$$.

**Nhận xét 4.** *Các năm gần đây, phần hình học trong một số đề thi vào các lớp chuyên toán ở các trường chuyên có truyền thống có nhiều bài toán hình mới có nội dung khác các đề thi vào lớp 10 thông thường. Là một giáo viên theo sát đội tuyển và có tham gia vào công việc bồi dưỡng học sinh giỏi thì tôi cũng có một đôi lời bàn. Việc các trường đổi mới đề thi theo phong cách sát hơn cho các đối tượng học sinh giỏi không làm mất đi tính truyền thống của đề thi cấp 2 vào cấp 3, vì mục đích chính của thi vào trường chuyên là để lọc ra học sinh giỏi toán. Như khảo sát qua điểm số một số trường thì vẫn có luôn điểm 10 toán chuyên và phổ đề 8, 9 khá cao, điều đó cho thấy đề thi vẫn phù hợp. Mặt khác như đáp án đã công bố thì rõ ràng các bài toán đó nằm hoàn toàn trong chương trình cấp 2. Một số ý kiến cho rằng các bài toán đó phù hợp hơn khi giải trên máy tính với các công cụ hình học mạnh có trên mạng, liệu rằng có mất tính khách quan khi bắt học sinh phải tự vẽ hình và giải. Trả lời cho ý kiến này khá đơn giản, bản thân tôi là một người hay ra đề hình thì đối với tôi máy tính hoàn toàn chỉ là công cụ để giúp đỡ con người chứ chắc chắn không thay con người ra đề. Chẳng hạn khi bạn cộng hoặc nhân hai số lớn để đỡ mất thời gian thì bấm máy tính bỏ túi, đối với các bài toán hình cũng vậy, nếu thiếu thời gian vẽ tay căn chỉnh tay thì dùng máy cho đỡ mất thời gian. Nhưng một đề hình hay là hoàn toàn nằm ở tính chất hình mà người ra đề đạt được và muốn kiểm tra kiến thức đó của học sinh. Sự thực rằng một học sinh có tư duy hình tốt thì cũng không cần vẽ hình bằng thước và compa cũng có thể nghĩ ra lời giải và viết lại. Tất nhiên rằng với các bài toán phức tạp như hiện nay thì sự tưởng tượng là chưa đủ mà phải nhìn hình vẽ, nhưng điều đó không có nghĩa là máy tính đã thay thế con người, nó chỉ đóng vai trò hỗ trợ. Vậy nên cái việc có máy tính hay không có máy tính khi giải hình cũng không quan trọng bằng người giải có tư duy hình học sắc xảo tới đâu.*

*Lời giải 3 bài toán trên là của em Trịnh Huy Vũ, học sinh lớp 12 A1 Toán, THPT chuyên KHTN. Phần nhận xét là của Trần Quang Hùng, giáo viên THPT chuyên KHTN.*
