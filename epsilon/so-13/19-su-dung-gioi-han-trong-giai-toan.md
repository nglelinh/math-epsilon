---
layout: epsilon_article
issue_slug: "so-13"
slug: "19-su-dung-gioi-han-trong-giai-toan"
section: "Giải tích"
title: "Sử dụng giới hạn trong giải toán"
author: "Lê Phúc Lữ"
pages: "233–249"
year: 2017
lang: vi
permalink: /epsilon/so-13/su-dung-gioi-han-trong-giai-toan/
---

**Tác giả:** Lê Phúc Lữ *(FPT Software, TP. Hồ Chí Minh)*

Chúng ta đều biết rằng giới hạn dãy số là một nội dung đặc thù của giải tích. Tuy nhiên, không phải vì thế mà nó không thể ứng dụng ở các phân môn còn lại. Trong phương trình hàm, ta có thể dùng phép thế liên tục để xây dựng nhiều ràng buộc đối với các hàm số. Trong số học, ta có thể dùng giới hạn để kẹp giữa một đại lượng nào đó và từ đó ước lượng giá trị của nó. Trong bất đẳng thức, việc cho các biến tiến đến $$0^+$$ hoặc $$+\infty$$ cũng là cách quen thuộc để tìm hằng số tốt nhất. Và trong bài viết này, chúng ta sẽ cùng điểm qua một số tình huống như thế.

**Đố vui.** Harry Potter muốn luyện vàng từ cát. Biết rằng:

1. Từ $$a$$ gam cát, anh ấy có thể luyện ra $$b$$ gam chì.
2. Từ $$c$$ gam chì, anh ấy có thể luyện ra $$d$$ gam vàng.
3. Từ $$e$$ gam vàng, anh ấy có thể luyện ra $$f$$ gam cát.

Với $$a, b, c, d, e, f > 0$$ hãy tìm điều kiện giữa chúng để Harry Potter có thể luyện ra vô hạn lượng vàng từ một lượng cát tùy ý cho trước.

**Lời giải.** Để ý rằng từ $$1$$ gam cát, thông qua các quá trình cát $$\to$$ chì $$\to$$ vàng $$\to$$ cát, ta có được $$\frac{bdf}{ace}$$ gam cát. Ngoài ra, nếu muốn có vô hạn lượng vàng thì phải có vô hạn lượng cát và chì. Do đó, sau $$n$$ lần luyện, ta có $$\left(\frac{bdf}{ace}\right)^n$$ gam cát và để giá trị này tiến ra vô cực, cần có $$bdf > ace$$.

## 1. Giới hạn trong một số bài toán đại số, giải tích

Chúng ta bắt đầu chủ đề này bằng một bổ đề khá quan trọng dưới đây về chuỗi số (tổng của nhiều số hạng của dãy).

**Bài toán 1.** Đặt $$s_n = \frac{1}{1^k} + \frac{1}{2^k} + \cdots + \frac{1}{n^k}$$ với $$k > 0$$ và $$n$$ nguyên dương. Khi đó:

- Nếu $$k \leqslant 1$$ thì $$s_n \to +\infty$$.
- Nếu $$k > 1$$ thì $$s_n$$ bị chặn, tức là có giới hạn hữu hạn.

**Lời giải.** Trước hết, ta chứng minh rằng khi $$k = 1$$ thì $$s_n \to +\infty$$.

Thật vậy, bằng đạo hàm, dễ dàng có được $$\ln(x + 1) \leqslant x$$ với mọi $$x > 0$$. Thay $$x$$ bởi $$\frac{1}{n}$$, ta có $$\ln\frac{n+1}{n} \leqslant \frac{1}{n}$$ hay $$\frac{1}{n} \geqslant \ln(n + 1) - \ln n$$ với mọi $$n$$. Suy ra

$$s_n \geqslant \sum_{i=1}^{n}\left(\ln(i + 1) - \ln i\right) = \ln(n + 1),$$

mà $$\lim_{n\to+\infty}\ln(n + 1) = +\infty$$ nên khẳng định đúng. Từ đây dễ thấy rằng khẳng định cũng đúng với mọi $$k < 1$$ vì $$\frac{1}{n^k} > \frac{1}{n}$$ với $$k < 1$$.

Tiếp theo với $$k > 1$$, ta có thể dùng định lý Lagrange: Xét hàm số $$f(x) = x^{-k}$$ với $$x > 0,\; k > 1$$. Chọn hàm số $$F(x) = \frac{x^{1-k}}{1-k}$$ thì $$F'(x) = f(x)$$. Hàm số $$F(x)$$ liên tục trên các đoạn $$[n, n + 1]$$ và khả vi trên $$(n, n + 1)$$ nên áp dụng định lý Lagrange, ta có $$\exists c \in (n, n + 1)$$ để

$$F'(c) = \frac{F(n + 1) - F(n)}{n + 1 - n} \implies f(c) = F(n + 1) - F(n).$$

Chú ý rằng $$f(x)$$ là hàm nghịch biến nên $$f(c) > f(n + 1)$$ hay $$f(n + 1) < F(n + 1) - F(n)$$. Từ đó, cho $$n = 1, 2, 3, \ldots$$ ta thu được

$$\frac{1}{1^k} + \frac{1}{2^k} + \cdots + \frac{1}{n^k} < 1 + \sum_{i=1}^{n-1}\left(F(i + 1) - F(i)\right) = 1 + F(n) - F(1) = \frac{k - n^{1-k}}{k - 1}.$$

Dễ thấy $$\lim n^{1-k} = 0$$ vì $$1 - k < 0$$ nên giá trị của $$s_n$$ bị chặn.

*Nhận xét 1.* Chú ý rằng với $$k > 1$$ thì các dãy đó đều có giới hạn hữu hạn (tăng và bị chặn trên) nhưng tìm ra chính xác các giá trị đó là điều không dễ. Bằng cách tương tự, ta cũng giải quyết được các bài toán sau:

1. Chứng minh rằng $$\frac{1}{2\ln 2} + \frac{1}{3\ln 3} + \frac{1}{4\ln 4} + \cdots + \frac{1}{n\ln n} \to +\infty$$.
2. Chứng minh rằng $$\sum_{i=1}^{+\infty} \frac{1}{i\cdot \sqrt[n]{i+1}} > n$$ với mọi số nguyên dương $$n \geqslant 2$$.

**Bài toán 2.** Biết rằng với $$k$$ là số nguyên nào đó, đa thức $$P(x) = x^{n+1} + kx^n + 31x^2 + 12x + 2016$$ có nghiệm nguyên với vô hạn giá trị nguyên dương $$n \geqslant 3$$. Tìm $$k$$.

**Lời giải.** Đa thức này có nghiệm nguyên thì các nghiệm đó chỉ có thể là ước của $$2016$$. Giả sử $$a$$ là một nghiệm nguyên nào đó thì

$$a^{n+1} + ka^n + 31a^2 + 12a + 2016 = 0 \iff a + k = -\frac{31a^2 + 12a + 2016}{a^n}.$$

Với $$\lvert a \rvert \geqslant 2$$ thì khi $$n$$ đủ lớn (vì có vô hạn giá trị $$n$$), giá trị của vế phải sẽ không còn nguyên nữa (mẫu lớn hơn tử) và vì thế không thể thỏa mãn. Do đó, nghiệm nguyên ở đây chỉ có thể là $$1$$ hoặc $$-1$$. Ta xét các trường hợp:

1. Với $$a = 1$$, ta có $$1 + k + 31 + 12 + 2016 = 0 \iff k = -2060$$.
2. Với $$a = -1$$, ta có $$(-1)^{n+1} + k(-1)^n + 31 - 12 + 2016 = 0$$ hay $$k = \frac{-2035}{(-1)^n} + 1$$. Nếu $$n$$ chẵn thì ta có $$k = -2034$$; còn $$n$$ lẻ thì $$k = 2036$$. Tuy nhiên cũng có vô hạn số chẵn và lẻ nên khẳng định vẫn đúng.

Vậy có tất cả 3 giá trị $$k$$ là $$-2060,\; -2034,\; 2036$$.

*Nhận xét 2.* Tất nhiên lập luận trên chỉ áp dụng được với nghiệm nguyên. Khi hỏi trên nghiệm thực, dễ dàng thấy cho dù $$k$$ bằng bao nhiêu thì với $$n$$ lẻ, đa thức trên vẫn có nghiệm.

**Bài toán 3.** Cho dãy số thực dương $$(u_n)$$ xác định bởi

$$u_1, u_2 > 0 \quad \text{và} \quad u_{n+2} = \left\{(3 + 2\sqrt{2})^n\right\}u_{n+1} + \left\{(3 - 2\sqrt{2})^n\right\}u_n \quad \text{với } n = 1, 2, 3, \ldots$$

Chứng minh rằng tồn tại $$n$$ sao cho $$\lvert u_{n+2017} - u_n \rvert < \frac{1}{2016}$$, trong đó ký hiệu $$\{x\}$$ là phần lẻ của số thực $$x$$.

**Lời giải.** Ta có nhận xét rằng nếu 2 số vô tỷ $$x, y$$ thỏa mãn điều kiện $$x + y$$ nguyên thì $$\{x\} + \{y\} = 1$$.

Khai triển nhị thức Newton, dễ dàng có $$(3 + 2\sqrt{2})^n + (3 - 2\sqrt{2})^n \in \mathbb{Z}$$ với mọi $$n$$. Đặt $$q = 3 - 2\sqrt{2} \in (0; 1)$$ thì chú ý rằng $$0 < q^n < \frac{1}{2}$$ với mọi $$n$$:

$$u_{n+2} = (1 - q^n)u_{n+1} + q^n u_n \iff u_{n+2} - u_{n+1} = -q^n(u_{n+1} - u_n)$$

hay

$$\lvert u_{n+2} - u_{n+1} \rvert < \frac{1}{2}\lvert u_{n+1} - u_n \rvert < \cdots < \left(\frac{1}{2}\right)^n \lvert u_2 - u_1 \rvert.$$

Từ đó suy ra $$\lim \lvert u_{n+1} - u_n \rvert = 0$$. Do đó, tồn tại $$N$$ đủ lớn để $$\forall n > N$$ thì $$\lvert u_{n+1} - u_n \rvert < \frac{1}{2016 \cdot 2017}$$. Khi đó, ta có

$$\lvert u_{n+2017} - u_n \rvert \leqslant \lvert u_{n+2017} - u_{n+2016} \rvert + \lvert u_{n+2016} - u_{n+2015} \rvert + \cdots + \lvert u_{n+1} - u_n \rvert < \frac{1}{2016}.$$

*Nhận xét 3.* Ở bài này, để chứng minh $$\lim u_n$$ tồn tại là điều không dễ (và cũng chưa chắc đúng). Tuy nhiên, ta chỉ cần có một kết quả yếu hơn là $$\lim \lvert u_{n+1} - u_n \rvert = 0$$ là đủ.

**Bài toán 4.** Với $$a, b, c > 0$$, đặt $$m = \frac{a}{b} + \frac{b}{c} + \frac{c}{a}$$, $$n = \frac{a}{c} + \frac{c}{b} + \frac{b}{a}$$.

1. Chứng minh rằng tồn tại bộ $$a, b, c$$ để $$m \to +\infty,\; n \to +\infty,\; \frac{m}{n} \to +\infty$$.
2. Tìm tất cả các số $$k$$ để bất đẳng thức sau đúng với mọi $$m, n$$ (với cách đặt như trên):

$$(m - n)k^2 + (2m + n - 9)k - 15m + 2n + 39 \leqslant 0.$$

**Lời giải.** 1) Chọn $$a = 1,\; b = x,\; c = x^2$$ với $$x > 0$$ thì $$m = x^2 + \frac{2}{x}$$ và $$n = \frac{1}{x^2} + 2x$$. Khi đó, dễ thấy rằng nếu $$x \to +\infty$$ thì $$m \to +\infty,\; n \to +\infty,\; \frac{m}{n} \to +\infty$$ và bộ số ở trên thỏa mãn điều kiện.

2) Bất đẳng thức đã cho viết lại là

$$(k^2 + 2k - 15)m + (-k^2 + k + 2)n - 9k + 39 \leqslant 0 \qquad (*).$$

Chia hai vế cho $$n > 0$$, ta có

$$(k^2 + 2k - 15)\frac{m}{n} + (-k^2 + k + 2) + \frac{-9k + 39}{n} \leqslant 0.$$

Vì $$\frac{m}{n} \to +\infty$$ nên ta có điều kiện cần là $$k^2 + 2k - 15 \leqslant 0 \iff -5 \leqslant k \leqslant 3$$. Một cách tương tự, rõ ràng nếu cho $$a = 1,\; b = x^2,\; c = x$$ thì có $$m \to +\infty,\; n \to +\infty,\; \frac{n}{m} \to +\infty$$ nên khi chia hai vế cho $$m > 0$$, ta cũng cần có

$$-k^2 + k + 2 \leqslant 0 \iff \left[\begin{array}{l} k \geqslant 2 \\ k \leqslant -1. \end{array}\right.$$

Kết hợp lại, ta có $$k \in [-5; -1] \cup [2; 3]$$.

Để chứng minh điều kiện đủ, ta chú ý rằng

$$m = \frac{a}{b} + \frac{b}{c} + \frac{c}{a} \geqslant 3, \quad n = \frac{a}{c} + \frac{c}{b} + \frac{b}{a} \geqslant 3$$

theo BĐT AM-GM nên ta đưa về $$3(k^2 + 2k - 15) + 3(-k^2 + k + 2) - 9k + 39 \leqslant 0$$. Tuy nhiên, đây là đẳng thức ($$0 \leqslant 0$$) nên các số $$k$$ như trên thỏa mãn.

Vậy $$k \in [-5; -1] \cup [2; 3]$$.

*Nhận xét 4.* Ở bài toán trên, nếu đề thêm điều kiện $$abc = 1$$ và thay

$$m = a^2 c + c^2 b + b^2 a, \quad n = a^2 b + b^2 c + c^2 a$$

thì ta vẫn chọn được giá trị $$a, b, c$$ thỏa mãn các giới hạn. Chẳng hạn $$a = \frac{1}{x},\; b = \frac{1}{x^2},\; c = x^3$$. Từ lời giải trên, ta có thể giải quyết bài toán sau:

Tìm tất cả các số thực $$r$$ sao cho bất đẳng thức sau đúng với mọi số thực dương $$a, b, c$$:

$$\left(r + \frac{a}{a + b}\right)\left(r + \frac{b}{b + c}\right)\left(r + \frac{c}{c + a}\right) \geqslant \left(r + \frac{1}{2}\right)^3.$$

Đặt $$m = \frac{a}{b} + \frac{b}{c} + \frac{c}{a}$$, $$n = \frac{b}{a} + \frac{c}{b} + \frac{a}{c}$$. Bằng cách biến đổi thích hợp, ta đưa về

$$-\frac{1}{2}(m - n)r^2 - \frac{1}{4}(3m - n - 6)r - \frac{1}{8}(m + n - 6) \geqslant 0 \iff 4(m - n)r^2 + 2(3m - n - 6)r + (m + n - 6) \leqslant 0.$$

Đến đây, giải quyết tương tự bài toán trên và ta có được

$$\begin{cases} 4r^2 + 6r + 1 \leqslant 0 \\ -4r^2 - 2r + 1 \leqslant 0. \end{cases}$$

**Bài toán 5.** Tìm số thực $$k$$ lớn nhất sao cho

$$(a^2 + 2)(b^2 + 2)(c^2 + 2) \geqslant k(a^2 + b^2 + c^2) + (9 - k)(ab + bc + ca)$$

đúng với mọi $$a, b, c > 0$$.

**Lời giải.** Xét $$a = x,\; b = c = \frac{1}{x}$$ thì khi $$x \to +\infty$$, ta có $$b, c \to 0,\; a \to +\infty$$. Ta viết lại bất đẳng thức thành

$$\left(1 + \frac{2}{a^2}\right)(b^2 + 2)(c^2 + 2) \geqslant k\left(1 + \frac{b^2 + c^2}{a^2}\right) + (9 - k)\left(\frac{b + c}{a} + \frac{bc}{a^2}\right).$$

Chọn bộ như trên với $$x \to +\infty$$, ta có

$$(1 + 0)(0 + 2)(0 + 2) \geqslant k(1 + 0) + (9 - k)(0 + 0) \iff k \leqslant 4.$$

Ta sẽ chứng minh $$k = 4$$ thỏa mãn, tức là

$$(a^2 + 2)(b^2 + 2)(c^2 + 2) \geqslant 4(a^2 + b^2 + c^2) + 5(ab + bc + ca),$$

hay

$$a^2 b^2 c^2 + 2(a^2 b^2 + b^2 c^2 + c^2 a^2) + 8 \geqslant 5(ab + bc + ca).$$

Đặt $$ab = x,\; bc = y,\; ca = z$$ thì

$$xyz + 2(x^2 + y^2 + z^2) + 8 \geqslant 5(x + y + z).$$

*Bổ đề:* Với $$x, y, z > 0$$ thì

$$x^2 + y^2 + z^2 + 2xyz + 1 \geqslant 2(xy + yz + zx).$$

Khi đó, ta đưa bất đẳng thức đã cho về

$$2xyz + 4(x^2 + y^2 + z^2) + 16 \geqslant 10(x + y + z)$$

thì cần có

$$3(x^2 + y^2 + z^2) + 2(xy + yz + zx) + 15 \geqslant 10(x + y + z)$$

$$\iff (x + y + z - 1)^2 + 2(x - 1)^2 + 2(y - 1)^2 + 2(z - 1)^2 \geqslant 0.$$

Bất đẳng thức cuối đúng nên ta có đpcm. Vậy giá trị lớn nhất của $$k$$ là $$4$$.

*Nhận xét 5.* Bổ đề trên có thể chứng minh dễ dàng bằng cách áp dụng nguyên lý Dirichlet như sau: Không mất tính tổng quát, giả sử $$(x - 1)(y - 1) \geqslant 0$$ thì $$xy \geqslant x + y - 1 \implies 2xyz \geqslant 2xz + 2yz - 2z$$. Suy ra

$$x^2 + y^2 + z^2 + 2xyz + 1 \geqslant x^2 + y^2 + z^2 + 2xz + 2yz - 2z + 1 \geqslant 2xy + (z - 1)^2 + 2xz + 2yz - 2z + 1 \geqslant 2(xy + yz + zx).$$

Do đó, bổ đề được chứng minh.

**Bài toán 6.** Tìm tất cả các hàm số $$f : [1; +\infty) \to [1; +\infty)$$ thỏa mãn đồng thời:

i. $$f(x) \geqslant x$$ với mọi $$x \geqslant 1$$.

ii. $$f\left(\frac{f(x)}{x}\right) = x^2$$ với mọi $$x \geqslant 1$$.

**Lời giải.** Trong điều kiện i, thay $$x \to \frac{f(x)}{x}$$, ta có

$$f\left(\frac{f(x)}{x}\right) \geqslant \frac{f(x)}{x} \iff x^2 \geqslant \frac{f(x)}{x} \iff f(x) \leqslant x^3.$$

Giả sử ta đã có $$f(x) \geqslant x^a$$ thì dễ dàng biến đổi được $$f(x) \leqslant x^{\frac{a+2}{a}}$$. Tương tự, nếu có $$f(x) \leqslant x^b$$ thì ta cũng có $$f(x) \geqslant x^{\frac{b+2}{b}}$$.

Từ đó, xét dãy số

$$\begin{cases} u_1 = 1,\; u_2 = 3, \\ u_{n+1} = \dfrac{u_n + 2}{u_n}, \quad n = 1, 2, 3, \ldots \end{cases}$$

và bằng quy nạp, ta chứng minh được

$$x^{u_{2k-1}} \leqslant f(x) \leqslant x^{u_{2k}} \quad \text{với mọi } k \text{ nguyên dương}.$$

Hơn nữa, ta chứng minh được $$u_n > \frac{3}{2}$$ với mọi $$n > 1$$ nên

$$\lvert u_{n+1} - 2 \rvert = \frac{\lvert u_n - 2 \rvert}{u_n} < \frac{2}{3}\lvert u_n - 2 \rvert < \cdots < \left(\frac{2}{3}\right)^n \lvert u_1 - 2 \rvert.$$

Từ đây suy ra $$\lim u_n = 2$$ và theo nguyên lý kẹp, ta phải có $$f(x) = x^2$$ với mọi $$x \geqslant 1$$. Thử lại ta thấy thỏa, vì chú ý rằng $$f(x) = x^2 \geqslant x$$ với mọi $$x \geqslant 1$$.

*Nhận xét 6.* Bài toán sau đây vẫn có thể giải quyết tương tự: Tìm tất cả các hàm số $$f : \mathbb{Z}^+ \to \mathbb{Z}^+$$ sao cho $$f\left(\frac{f(n)}{n}\right) = n^2$$ với mọi $$n$$ nguyên dương.

**Bài toán 7.** Tìm tất cả các hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn

$$f\left(\sqrt{\frac{x^2 + xy + y^2}{3}}\right) = \frac{f(x) + f(y)}{2} \quad \text{với } x, y > 0.$$

**Lời giải.** Xét phép toán $$x * y = \sqrt{\frac{x^2 + xy + y^2}{3}}$$ thì theo đề bài, với $$x_1, x_2, x_3, x_4 > 0$$, ta có

$$f((x_i * x_j) * (x_k * x_l)) = \frac{f(x_1) + f(x_2) + f(x_3) + f(x_4)}{4}$$

với $$\{i, j, k, l\} = \{1, 2, 3, 4\}$$. Do đó, ta chọn $$(x_1, x_2, x_3, x_4) = (a^2, a, a, 1)$$ và đặt

$$\begin{cases} g(a) = (a^2 * a) * (a * 1) \\ h(a) = (a^2 * 1) * (a * a) \end{cases}$$

thì dễ thấy $$g(a) \neq h(a)$$ (với $$a \neq 1$$); $$f(c \cdot g(a)) = f(c \cdot h(a))$$ với mọi $$a > 0$$ và $$c$$ là số dương tùy ý.

Vì $$g(1) = h(1) = 1$$ và $$h(2) < g(2)$$ nên $$\frac{g(2)}{h(2)} = k > 1$$. Do tính liên tục của hàm số $$\frac{g(a)}{h(a)}$$ trên $$[1; 2]$$ nên nó có thể nhận hết các giá trị thuộc $$[1; k]$$.

Với mọi $$u, v > 0$$ mà $$\frac{u}{v} \in (1; k]$$ thì tồn tại $$x > 0$$ để $$\frac{g(x)}{h(x)} = \frac{u}{v}$$, chọn $$c = \frac{v}{h(x)}$$, ta có

$$f(u) = f\left(v \cdot \frac{g(x)}{h(x)}\right) = f\left(\frac{v}{h(x)} \cdot g(x)\right) = f\left(\frac{v}{h(x)} \cdot h(x)\right) = f(v).$$

Cố định $$x_0 \in \mathbb{R}^+$$ thì từ khẳng định trên, ta thấy rằng $$f(x) = f(x_0)$$ với mọi

$$x \in (x_0; kx_0] \cup (kx_0; k^2 x_0] \cup \cdots \cup (k^{n-1}x_0; k^n x_0]$$

với $$n$$ có thể lớn tùy ý. Cho $$n \to +\infty$$ thì $$f(x) = f(x_0)$$ với mọi $$x > x_0$$.

Chứng minh tương tự, ta cũng có $$f(x) = f(x_0)$$ với mọi

$$x \in [k^{-1}x_0; x_0) \cup [k^{-2}x_0; k^{-1}x_0) \cup \cdots \cup [k^{-n}x_0; k^{-n+1}x_0)$$

với $$n$$ có thể lớn tùy ý. Cho $$n \to +\infty$$ thì $$f(x) = f(x_0)$$ với mọi $$0 < x < x_0$$.

Vậy $$f(x)$$ là hàm hằng, thử lại ta thấy thỏa.

*Nhận xét 7.* Cách thêm biến cho bài này có thể là cách tốt nhất để tiếp cận, vì hầu như không thể lập luận với chỉ hai biến ban đầu. Ý tưởng mấu chốt là xây dựng được hai giá trị có tỉ lệ có thể lớn tùy ý mà $$f$$ tại chúng bằng nhau, từ đó cố định một số và đưa số còn lại ra vô cực.

**Bài toán 8.** Với mỗi số nguyên dương $$n$$, xét phương trình $$2^{n^2 x} = \log_2(n^2 x + 1)$$. Tìm điều kiện của $$a, b, c > 0$$ để với mỗi nghiệm $$x_n \neq 0$$ của phương trình trên thì ta luôn có

$$a^{x_n} + b^{x_n} + c^{x_n} \geqslant 4x_n + 3.$$

**Lời giải.** Trước hết, với $$a, b, c > 0$$, ta sẽ chứng minh rằng

$$\lim_{n\to+\infty}\left(\frac{\sqrt[n]{a} + \sqrt[n]{b} + \sqrt[n]{c}}{3}\right)^n = \sqrt[3]{abc}.$$

Đặt $$y = \left(\frac{\sqrt[n]{a} + \sqrt[n]{b} + \sqrt[n]{c}}{3}\right)^n \implies \ln y = n\ln\left(\frac{\sqrt[n]{a} + \sqrt[n]{b} + \sqrt[n]{c}}{3}\right)$$. Do đó theo quy tắc L'Hospital thì

$$\lim_{n\to+\infty}\ln y = \lim_{x\to 0^+}\frac{\ln\frac{a^x + b^x + c^x}{3}}{x} = \lim_{x\to 0^+}\frac{a^x\ln a + b^x\ln b + c^x\ln c}{a^x + b^x + c^x} = \ln\sqrt[3]{abc}.$$

Từ đây ta có $$\lim_{n\to+\infty} y = \sqrt[3]{abc}$$.

Trở lại bài toán, xét phương trình $$2^{n^2 x} = \log_2(n^2 x + 1)$$. Đặt $$t = n^2 x$$ thì

$$2^t = \log_2(t + 1) \iff 4^t = t + 1.$$

Khảo sát hàm số tương ứng, dễ thấy phương trình này có hai nghiệm là $$t = 0,\; t = -\frac{1}{2}$$. Do đó, $$x_n = -\frac{1}{2n^2}$$. Ta cần có

$$a^{-\frac{1}{2n^2}} + b^{-\frac{1}{2n^2}} + c^{-\frac{1}{2n^2}} \geqslant -\frac{2}{n^2} + 3 \iff \frac{a^{-\frac{1}{2n^2}} + b^{-\frac{1}{2n^2}} + c^{-\frac{1}{2n^2}}}{3} \geqslant -\frac{2}{3n^2} + 1.$$

Nếu lấy giới hạn trực tiếp sẽ không làm phát sinh điều kiện của $$a, b, c$$. Ta lấy mũ $$2n^2$$ hai vế rồi áp dụng bổ đề ở trên:

$$\left(\frac{\sqrt[2n^2]{1/a} + \sqrt[2n^2]{1/b} + \sqrt[2n^2]{1/c}}{3}\right)^{2n^2} \geqslant \left(-\frac{2}{3n^2} + 1\right)^{2n^2}.$$

Điều kiện đã cho đúng với mọi $$n$$ nên cũng phải đúng khi $$n \to +\infty$$. Ta có

$$\lim_{n\to+\infty}\left(\frac{\sqrt[2n^2]{1/a} + \sqrt[2n^2]{1/b} + \sqrt[2n^2]{1/c}}{3}\right)^{2n^2} = \frac{1}{\sqrt[3]{abc}}$$

và

$$\lim_{n\to+\infty}\left(-\frac{2}{3n^2} + 1\right)^{2n^2} = \lim_{n\to+\infty}\left(1 - \frac{2}{3n^2}\right)^{-\frac{3n^2}{2}\cdot\left(-\frac{4}{3}\right)} = e^{-\frac{4}{3}}.$$

Do đó, ta cần có $$\frac{1}{\sqrt[3]{abc}} \geqslant e^{-\frac{4}{3}} \iff abc \leqslant e^4$$.

Với $$abc \leqslant e^4$$ thì

$$a^{-\frac{1}{2n^2}} + b^{-\frac{1}{2n^2}} + c^{-\frac{1}{2n^2}} \geqslant 3\left(\sqrt[3]{abc}\right)^{-\frac{1}{2n^2}} \geqslant 3e^{-\frac{2}{3n^2}}.$$

Ta cần chứng minh điều kiện đủ là $$3e^{-\frac{2}{3n^2}} \geqslant -\frac{2}{n^2} + 3$$ hay $$e^t \geqslant t + 1$$ với $$t = -\frac{2}{3n^2}$$. Khảo sát hàm số này, ta có đpcm.

Vậy điều kiện cần tìm là $$abc \leqslant e^4$$.

*Nhận xét 8.* Trong bài trên, ta có sử dụng quy tắc L'Hospital là: Nếu hàm số $$f(x), g(x)$$ thỏa mãn $$f(c) = g(c) = 0$$ và giới hạn $$\lim_{x\to c}\frac{f'(x)}{g'(x)}$$ tồn tại thì $$\lim_{x\to c}\frac{f(x)}{g(x)} = \lim_{x\to c}\frac{f'(x)}{g'(x)}$$. Ta có thể viết quy tắc này theo kiểu sơ cấp hơn như sau:

$$\lim_{x\to c}\frac{f(x)}{g(x)} = \lim_{x\to c}\frac{\frac{f(x) - f(c)}{x - c}}{\frac{g(x) - g(c)}{x - c}} = \lim_{x\to c}\frac{f'(x)}{g'(x)}.$$

**Bài toán 9.** Cho dãy số $$(a_n)$$ xác định bởi công thức

$$\begin{cases} a_1 = \dfrac{2017}{2016}, \\ a_{n+1} = a_n + 2\sqrt{a_n} + \dfrac{n^2}{a_n}, \quad n \geqslant 1. \end{cases}$$

Hỏi có tồn tại hay không số nguyên dương $$n$$ để

$$\left[\frac{1}{a_1} + \frac{2}{a_2} + \frac{3}{a_3} + \cdots + \frac{n}{a_n}\right] = 2016,$$

trong đó kí hiệu $$[x]$$ là phần nguyên của số thực $$x$$?

**Lời giải.** Ta sẽ chứng minh bằng quy nạp rằng $$n^2 < a_n < (n + 1)^2$$ với mọi $$n$$. Xét hiệu

$$a_{n+1} - (n + 1)^2 = a_n - n^2 + 2(\sqrt{a_n} - n) + \frac{n^2}{a_n} - 1 = (a_n - n^2)\left(\frac{a_n - 1}{a_n} + \frac{2}{\sqrt{a_n} + n}\right).$$

Ngoài ra, $$a_1 > 1^2$$ nên bằng quy nạp, dễ dàng chứng minh được rằng $$a_n > n^2$$ với mọi $$n$$. Khi đó

$$a_{n+1} < a_n + 2\sqrt{a_n} + 1 \implies \sqrt{a_{n+1}} < \sqrt{a_n} + 1.$$

Ta cũng có $$a_1 = \frac{2017}{2016} < 2^2$$ nên cũng bằng quy nạp, ta có $$a_n < (n + 1)^2$$ với mọi $$n \geqslant 1$$. Từ đó, với mỗi $$n$$ nguyên dương, ta có

$$n^2 < a_n < (n + 1)^2 \implies \frac{n}{a_n} > \frac{n}{(n + 1)^2} > \frac{1}{4n}.$$

Đặt $$s_n = \frac{1}{a_1} + \frac{2}{a_2} + \frac{3}{a_3} + \cdots + \frac{n}{a_n}$$ thì $$s_n \geqslant \frac{1}{4}\left(\frac{1}{1} + \frac{1}{2} + \frac{1}{3} + \cdots + \frac{1}{n}\right)$$ nên $$s_n \to +\infty$$. Do đó, tồn tại $$n$$ để $$s_n \geqslant 2016$$.

Gọi $$n$$ là chỉ số đầu tiên để $$s_n \geqslant 2016$$ thì $$s_{n-1} < 2016$$. Ta phải có $$s_n < 2017$$ vì nếu không thì $$\frac{n}{a_n} = s_n - s_{n-1} > 1$$, mâu thuẫn. Điều này cho thấy rằng $$[s_n] = 2016$$. Vậy tồn tại số nguyên dương $$n$$ để $$[s_n] = 2016$$. Ta có đpcm.

*Nhận xét 9.* Ngoài cách đánh giá trên, ta có thể quy nạp để chứng minh $$n^2 \leqslant u_n \leqslant n(n + 1)$$ với mọi $$n \geqslant 1$$. Nếu thay công thức truy hồi thành

$$u_{n+1} = u_n + \frac{n}{u_n} \quad \text{và} \quad s_n = \sum_{i=1}^{n}\frac{1}{u_i}$$

thì ta cũng có bài toán tương tự vì $$n < u_n < n + 1$$.

**Bài toán 10.** Cho hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$f(x + y) \leqslant yf(x) + f(f(x)) \quad \text{với mọi } x, y.$$

1. Chứng minh rằng $$f(x) \leqslant 0$$ với mọi $$x$$.
2. Chứng minh rằng $$f(x) = 0$$ với mọi $$x \leqslant 0$$.

**Lời giải.** 1) Thay $$x = 0,\; y = f(x)$$ (cụ thể hơn là thế từ giả thiết $$f(f(x)) = f(0 + f(x)) \leqslant f(x)f(0) + f(f(0))$$), kết hợp với giả thiết, ta suy ra

$$f(x + y) \leqslant f(x)(y + f(0)) + f(f(0)). \qquad (*)$$

Giả sử tồn tại $$c \in \mathbb{R}$$ sao cho $$f(c) > 0$$ thì trong đánh giá trên, thay $$x = c,\; y \to -\infty$$, ta có $$\lim_{x\to-\infty} f(x) = -\infty$$. Do đó, với $$x_0$$ âm đủ nhỏ thì

$$f(x_0)(c - x_0 + f(0)) + f(f(0)) < 0.$$

Tuy nhiên, khi đó thì

$$0 < f(c) = f(x_0 + c - x_0) \leqslant f(x_0)(c - x_0 + f(0)) + f(f(0)) < 0,$$

mâu thuẫn. Suy ra $$f(x) \leqslant 0$$ với mọi $$x \in \mathbb{R}$$.

2) Trong $$(*)$$, thay $$y = f(0) - x$$, ta có

$$f(f(0)) \leqslant f(x)(2f(0) - x) + f(f(0)) \quad \text{hay} \quad f(x)(2f(0) - x) \geqslant 0.$$

Khi đó với $$x < 2f(0)$$ thì $$f(x) \geqslant 0$$, theo câu 1) thì lại có $$f(x) \leqslant 0,\; \forall x$$ nên

$$f(x) = 0 \quad \text{với mọi } x < 2f(0).$$

Ta sẽ chứng minh $$f(0) = 0$$ để kết thúc bài toán. Trong $$(*)$$, thay $$y = -f(0),\; x = 3f(0) - 1$$ thì

$$f(2f(0) - 1) \leqslant f(f(0)).$$

Mà $$f(2f(0) - 1) = 0$$ nên $$f(f(0)) \geqslant 0$$ hay $$f(f(0)) = 0$$. Trong giả thiết, thay $$y = 0$$, ta được $$f(x) \leqslant f(f(x))$$ nên

$$f(0) \leqslant f(f(0)) = 0 \implies f(0) \leqslant 0.$$

Hơn nữa, nếu $$f(0) < 0$$ thì lấy $$x = 0$$ trong $$f(x) = 0$$ với $$x < 2f(0)$$ không trực tiếp suy ra, nhưng với $$f(f(0)) = 0$$ và nếu $$f(0) < 0$$: thực ra thay $$x = 0$$ vào $$f(x) = 0$$ với mọi $$x < 2f(0)$$ không đúng khi $$f(0) < 0$$, mà thay $$y = -f(0)$$ và $$x$$ bất kì âm đủ nhỏ vào $$(*)$$ ta có $$f(x - f(0)) \leqslant f(x)\cdot 0 + f(f(0)) = 0$$; đồng thời nếu $$f(0) < 0$$ thì $$2f(0) < f(0) < 0$$, từ $$f(x + y) \leqslant yf(x) + f(f(x))$$ cho $$x = f(0) < 0$$ và $$y = -f(0)$$ cho $$f(0) \leqslant -f(0)f(f(0)) + f(f(f(0))) = f(0)$$ (và từ $$f(x) = 0$$ với $$x < 2f(0)$$, chọn $$x_1 < 2f(0)$$ và $$y_1 = -x_1$$ ta được $$f(0) \leqslant 0 + f(0)$$... thực ra nếu $$f(0) < 0$$, chọn $$x = 2f(0) - 1 < 2f(0)$$ thì $$f(x) = 0$$, và thay $$y = -x$$ vào giả thiết: $$f(0) \leqslant -xf(x) + f(f(x)) = f(0)$$, còn muốn suy ra $$f(0)=0$$ thì chỉ cần: nếu $$f(0) < 0$$, thay $$x < 2f(0)$$ và $$y = 0$$ vào $$f(x) \leqslant f(f(x))$$ không mâu thuẫn, nhưng thay $$x = f(0)$$... Thực ra trong bài gốc IMO 2011: từ $$f(0) \leqslant f(f(0)) \leqslant f(f(f(0))) = f(0)$$? Nếu $$f(0) < 0$$ thì $$f(f(0)) = 0$$ nên $$f(0) \leqslant 0$$; để chứng minh $$f(0) = 0$$, giả sử $$f(0) < 0$$ thì chọn $$x = f(0) - 1 < 2f(0)$$ nên $$f(x) = 0$$, suy ra $$f(0) = f(f(0))$$? Không, nếu $$f(0) < 0$$ thì với mọi $$x \leqslant 0$$ ta muốn $$f(x) = 0$$. Trong bài gốc tác giả viết:)

Mà $$f(2f(0) - 1) = 0$$ nên $$f(f(0)) \geqslant 0$$ hay $$f(f(0)) = 0$$. Trong giả thiết, thay $$y = 0$$, ta được $$f(x) \leqslant f(f(x))$$ nên

$$f(0) \leqslant f(f(0)) \leqslant f(f(f(0))) = f(0).$$

Suy ra $$f(0) = f(f(0)) = 0$$. Từ đây ta có đpcm.

*Nhận xét 10.* Đây là bài toán rất thú vị trong đề IMO 2011. Ta có thể xây dựng được một hàm số thỏa mãn đề bài như sau: Xét $$g : (0; +\infty) \to (0; +\infty)$$ mà $$g(x + y) \geqslant yg(x)$$ với $$x, y > 0$$ và

$$f(x) = \begin{cases} g(x), & x > 0 \\ 0, & x \leqslant 0 \end{cases}$$

(chẳng hạn $$g(x) = 0$$, tức hàm hằng $$0$$, hoặc các hàm âm phù hợp).

## 2. Giới hạn trong một số bài toán số học, tổ hợp

Trong phần tiếp theo, chúng ta sẽ phân tích tiếp một số bài toán tổ hợp, số học cần dùng đến giới hạn để giải quyết.

**Bài toán 11.** Cho dãy số nguyên dương $$(a_n)$$ tăng ngặt thỏa mãn các điều kiện:

1. Các số hạng của dãy đều lớn hơn $$1$$.
2. Các số hạng của dãy đôi một nguyên tố cùng nhau.
3. Tổng $$\lim_{n\to+\infty}\sum_{i=1}^{n}\frac{1}{\sqrt{a_i a_{i+1}}} = +\infty$$.

Chứng minh rằng trong dãy này có vô hạn số nguyên tố.

**Lời giải.** Giả sử ngược lại rằng dãy này có hữu hạn số nguyên tố. Khi đó, giả sử với $$n \geqslant N$$ thì tất cả các số hạng $$a_n$$ đều là hợp số. Với mỗi $$a_n$$, ta gọi $$p_n$$ là ước nguyên tố nhỏ nhất của nó thì $$a_n \geqslant p_n^2$$ và các số $$p_n$$ đều phân biệt (do các số hạng của dãy nguyên tố cùng nhau). Do đó

$$\frac{1}{\sqrt{a_i a_{i+1}}} \leqslant \frac{1}{\sqrt{p_i^2 p_{i+1}^2}} = \frac{1}{p_i p_{i+1}} \leqslant \frac{1}{2}\left(\frac{1}{p_i^2} + \frac{1}{p_{i+1}^2}\right).$$

Suy ra

$$\sum_{i=1}^{n}\frac{1}{\sqrt{a_i a_{i+1}}} = \sum_{i=1}^{N-1}\frac{1}{\sqrt{a_i a_{i+1}}} + \sum_{i=N}^{n}\frac{1}{\sqrt{a_i a_{i+1}}} = c + \sum_{i=N}^{n}\frac{1}{\sqrt{a_i a_{i+1}}},$$

trong đó $$c$$ là hằng số. Thay đánh giá ở trên vào, ta có

$$\sum_{i=1}^{n}\frac{1}{\sqrt{a_i a_{i+1}}} \leqslant c + \frac{1}{2}\sum_{i=N}^{n}\left(\frac{1}{p_i^2} + \frac{1}{p_{i+1}^2}\right) = c + \frac{1}{2}\left(\frac{1}{p_N^2} + \frac{1}{p_{n+1}^2}\right) + \frac{1}{p_{N+1}^2} + \frac{1}{p_{N+2}^2} + \cdots + \frac{1}{p_n^2}.$$

Mặt khác, tổng phía sau không vượt quá $$s_n = \frac{1}{1^2} + \frac{1}{2^2} + \frac{1}{3^2} + \cdots + \frac{1}{n^2}$$ (với $$n$$ đủ lớn). Nhưng cho dù $$n \to +\infty$$ thì tổng trên vẫn bị chặn nên tổng $$\sum_{i=1}^{n}\frac{1}{\sqrt{a_i a_{i+1}}}$$ bị chặn, mâu thuẫn với tính chất đã cho của dãy.

Do đó, điều giả sử là sai và dãy này chứa vô hạn số nguyên tố.

*Nhận xét 11.* Dãy số đã cho là tồn tại. Thật vậy, ta có thể chọn $$a_n$$ là số nguyên tố thứ $$n$$. Sau đó, dùng kết quả $$\frac{1}{2} + \frac{1}{3} + \frac{1}{5} + \frac{1}{7} + \cdots \to +\infty$$ với tổng tính trên các số nguyên tố. Tuy nhiên, việc chứng minh này không đơn giản. Ta có thể dùng khai triển Taylor để chứng minh

$$\sum_{p \leqslant n}\frac{1}{p} \geqslant \ln\ln n \to +\infty.$$

Các bạn có thể tìm hiểu thêm với từ khóa: *"divergence of the sum of the reciprocals of primes"*.

Ngoài ra, cùng với việc phân bố của số nguyên tố, người ta còn ước lượng được phân bố của các số square-free bằng giới hạn. Một số được gọi là số square-free nếu nó không chia hết cho bình phương của bất kỳ số nguyên tố nào. Gọi $$s_n$$ là số các số square-free không vượt quá $$n$$ thì $$\lim_{n\to+\infty}\frac{s_n}{n} = \frac{6}{\pi^2}$$. Để chứng minh được điều này, cần biến đổi về $$\lim_{n\to+\infty}\frac{s_n}{n} = \prod_{p}\left(1 - \frac{1}{p^2}\right)$$ và dùng bổ đề Euler $$\zeta(s) = \sum_{n=1}^{+\infty}\frac{1}{n^s} = \prod_{p\text{ prime}}\frac{1}{1 - p^{-s}}$$. Bổ đề này có thể chứng minh bằng lập luận biến đổi đơn giản như sau:

$$\zeta(s) = \sum_{n=1}^{+\infty}\frac{1}{n^s} = 1 + \frac{1}{2^s} + \frac{1}{3^s} + \frac{1}{4^s} + \frac{1}{5^s} + \cdots$$

$$\implies \frac{1}{2^s}\zeta(s) = \frac{1}{2^s} + \frac{1}{4^s} + \frac{1}{6^s} + \frac{1}{8^s} + \frac{1}{10^s} + \cdots$$

$$\implies \left(1 - \frac{1}{2^s}\right)\zeta(s) = 1 + \frac{1}{3^s} + \frac{1}{5^s} + \frac{1}{7^s} + \frac{1}{9^s} + \cdots$$

Sau lần nhân đầu tiên, tất cả các số hạng chẵn bị triệt tiêu. Ta tiếp tục nhân với $$\left(1 - \frac{1}{3^s}\right)$$ thì tất cả các số hạng chia hết cho $$3$$ bị triệt tiêu, và cứ như thế. Từ đó, ta suy ra rằng

$$1 = \zeta(s)\left(1 - \frac{1}{2^s}\right)\left(1 - \frac{1}{3^s}\right)\left(1 - \frac{1}{5^s}\right)\cdots \implies \zeta(s) = \sum_{n=1}^{+\infty}\frac{1}{n^s} = \prod_{p\text{ prime}}\frac{1}{1 - p^{-s}}.$$

**Bài toán 12.** Trong mặt phẳng tọa độ, tại mỗi điểm mà tung độ và hoành độ đều là các số tự nhiên, có đặt một gốc cây có bán kính là $$10^{-6}$$. Một người đứng tại gốc tọa độ $$O$$ và nhìn vào góc phần tư thứ nhất của mặt phẳng theo một hướng cố định. Hỏi tầm nhìn của người này có bị giới hạn bởi gốc cây nào hay không?

**Lời giải.** Trước hết, ta sẽ chứng minh bổ đề quan trọng sau: Với mỗi số vô tỷ $$\alpha > 0$$ và số nguyên dương $$N$$, tồn tại $$p \in \mathbb{N},\; q \in \mathbb{Z}^+$$ sao cho $$\lvert q\alpha - p \rvert < \frac{1}{N}$$.

Thật vậy, xét các phần lẻ $$\{\alpha\}, \{2\alpha\}, \{3\alpha\}, \ldots, \{(N + 1)\alpha\}$$ và $$N$$ khoảng $$\left[0; \frac{1}{N}\right), \left[\frac{1}{N}; \frac{2}{N}\right), \ldots, \left[\frac{N - 1}{N}; 1\right)$$.

Do có $$N$$ đoạn mà có $$N + 1$$ số nên phải tồn tại hai số thuộc cùng khoảng, giả sử là $$\{r\alpha\}, \{s\alpha\}$$ với $$1 \leqslant r < s \leqslant N + 1$$. Khi đó

$$\lvert \{r\alpha\} - \{s\alpha\} \rvert < \frac{1}{N} \quad \text{hay} \quad \lvert (s - r)\alpha - ([s\alpha] - [r\alpha]) \rvert < \frac{1}{N}.$$

Đặt $$q = s - r,\; p = [s\alpha] - [r\alpha]$$, ta có đpcm.

Trở lại bài toán, giả sử người này nhìn theo hướng của đường thẳng $$y = kx$$ với $$k > 0$$. Khi đó, một điểm có tọa độ $$(x_0; y_0)$$ cách đường thẳng một khoảng $$\frac{\lvert y_0 - kx_0 \rvert}{\sqrt{1 + k^2}}$$. Ta thấy rằng nếu $$k$$ là số hữu tỷ thì bài toán hiển nhiên vì đường thẳng này luôn đi qua một điểm nguyên nào đó.

Nếu $$k$$ vô tỷ thì theo bổ đề trên, tồn tại các số $$p, q$$ để $$\lvert qk - p \rvert < \frac{1}{10^6}$$. Khi đó, ta chọn $$x_0 = q,\; y_0 = p$$ thì khoảng cách từ điểm $$(x_0; y_0)$$ sẽ nhỏ hơn

$$\frac{1}{10^6\sqrt{1 + k^2}} < 10^{-6}.$$

Do đó, tầm nhìn của người này luôn bị giới hạn bởi một gốc cây nào đó.

*Nhận xét 12.* Trong đề thi THPT của Pháp vừa qua, có một bài toán tương tự như sau: Một nhà thám hiểm đang khám phá một khu rừng và phát hiện ra rằng tất cả các thân cây trong đó đều có cùng bán kính. Đây quả thật là một điều rất thú vị! Tạm thời bỏ qua chiều cao của các cây, ta đặt khu rừng vào trong mặt phẳng tọa độ vuông góc như sau:

- Nhà thám hiểm đang đứng tại gốc tọa độ và muốn tìm một góc nhìn xuyên qua khu rừng.
- Các thân cây được xem như các vòng tròn có bán kính $$R > 0$$ và tọa độ tâm đặt tại các điểm nguyên $$(a, b)$$ với $$a, b$$ là các số LẺ. Do tính đối xứng nên ta có thể giả sử $$a > 0,\; b > 0$$, tức là chỉ xét các điểm thuộc góc phần tư thứ nhất.

Ta nói rằng nhà thám hiểm có thể "nhìn xuyên qua" khu rừng nếu như có một tia xuất phát từ vị trí đứng của anh ta (tại gốc tọa độ) và đi qua khu rừng mà không cắt bất cứ gốc cây nào (ở đây là các hình tròn).

Xét đường đi của nhà thám hiểm là $$y = mx$$ với $$m > 0$$. Ta gọi hàng đầu tiên là tất cả các cây có tâm nằm ở vị trí $$(1, \alpha)$$ hoặc $$(\alpha, 1)$$ với $$\alpha$$ là số lẻ. Chứng minh rằng nếu người quan sát có thể nhìn xuyên qua hàng đầu tiên này thì có thể nhìn xuyên qua cả khu rừng.

**Bài toán 13.** Với mỗi số thực $$x \in \left(\frac{1}{2}; 1\right)$$, các số nguyên dương $$n$$ sao cho $$[nx]$$ là số chẵn được viết thành một dãy tăng $$a_1 < a_2 < a_3 < \cdots$$

1. Hỏi có tồn tại số nguyên dương $$m$$ để $$m, m + 1, m + 2$$ đều không thuộc dãy hay không?
2. Chứng minh rằng $$\sum_{i=1}^{n}\frac{1}{a_{i+1}^2 - a_i^2} \to +\infty$$ khi $$n \to +\infty$$.

**Lời giải.** 1) Câu trả lời là phủ định. Thật vậy, giả sử có số $$m$$ để $$[mx], [(m + 1)x], [(m + 2)x]$$ đều là các số lẻ. Khi đó, ta có hai trường hợp:

- Nếu $$\{mx\} \geqslant \frac{1}{2}$$ thì $$[(m + 1)x] = [[mx] + \{mx\} + x] = [mx] + [\{mx\} + x]$$. Vì $$\{mx\} \geqslant \frac{1}{2}$$ và $$x > \frac{1}{2}$$ nên ta có $$1 < \{mx\} + x < 2$$ hay $$[\{mx\} + x] = 1$$. Từ đó suy ra $$[(m + 1)x]$$ là số chẵn, mâu thuẫn.
- Nếu $$\{mx\} < \frac{1}{2}$$ thì để có $$[mx], [(m + 1)x]$$ đều lẻ, ta phải có $$[mx] = [(m + 1)x]$$, tức là $$[\{mx\} + x] = 0$$. Suy ra $$[(m + 2)x] = [mx] + [\{mx\} + 2x]$$. Tuy nhiên, do $$2x > 1$$ nên $$[\{mx\} + 2x] \geqslant 1$$, mà $$\{mx\} + 2x < \frac{1}{2} + 2 = 2{,}5$$ và thực tế $$\{mx\} + x < 1 \implies \{mx\} + 2x < 2$$ nên $$[\{mx\} + 2x] = 1$$, suy ra $$[(m + 2)x]$$ chẵn, mâu thuẫn.

Do đó, không tồn tại $$m$$ thỏa mãn.

2) Theo câu 1), trong ba số bất kỳ liên tiếp, luôn có ít nhất một số thuộc dãy. Điều này chứng tỏ hai số hạng liên tiếp của dãy hơn kém nhau không quá $$3$$ đơn vị.

Chú ý rằng $$a_1 = 1$$ vì $$[x] = 0$$ nên ta có $$a_n \leqslant 1 + 3(n - 1) = 3n - 2$$ với mọi $$n$$. Do đó

$$a_{i+1}^2 - a_i^2 = (a_{i+1} - a_i)(a_{i+1} + a_i) \leqslant 3[3(i + 1) - 2 + 3i - 2] = 3(6i - 1) \leqslant 18i.$$

Từ đó ta có

$$\sum_{i=1}^{n}\frac{1}{a_{i+1}^2 - a_i^2} \geqslant \frac{1}{18}\left(\frac{1}{1} + \frac{1}{2} + \frac{1}{3} + \cdots + \frac{1}{n}\right).$$

Đến đây dễ dàng có đpcm.

*Nhận xét 13.* Bài toán tổng quát sau vẫn đúng: Với mỗi số thực $$x \in (0; 1)$$ và số nguyên dương $$m > 2$$, các số nguyên dương $$n$$ sao cho $$[nx]$$ chia hết cho $$m$$ được viết thành một dãy tăng $$a_1 < a_2 < a_3 < \cdots$$ Khi đó, tổng tương tự như trên vẫn tiến được về vô cực.

Thật vậy, do $$(0; 1) = \bigcup_{k=1}^{+\infty}\left[\frac{1}{k+1}; \frac{1}{k}\right)$$ nên với $$x \in (0; 1)$$ thì tồn tại $$k > 0$$ để $$\frac{1}{k+1} \leqslant x < \frac{1}{k}$$. Khi đó, bằng cách tương tự, ta chứng minh được rằng trong không quá $$d = f(k, m)$$ số nguyên liên tiếp, luôn tồn tại một số thuộc dãy đã cho. Từ đó, có thể xấp xỉ nó với một cấp số cộng và có đánh giá như trên.

**Bài toán 14.** Cho các số vô tỷ dương $$\alpha, \beta > 1$$ sao cho hai dãy số:

$$[\alpha], [2\alpha], [3\alpha], \ldots \quad \text{và} \quad [\beta], [2\beta], [3\beta], \ldots$$

là phân hoạch của tập hợp số nguyên dương. Chứng minh rằng

$$\frac{1}{\alpha} + \frac{1}{\beta} = 1.$$

**Lời giải.** Với mỗi số nguyên dương $$k$$, gọi $$m, n$$ là các số nguyên dương thỏa mãn

$$[m\alpha] \leqslant k < [(m + 1)\alpha] \quad \text{và} \quad [n\beta] \leqslant k < [(n + 1)\beta].$$

Khi đó, đặt $$A = \{[i\alpha],\; 1 \leqslant i \leqslant m\}$$ và $$B = \{[j\beta],\; 1 \leqslant j \leqslant n\}$$ thì $$\lvert A \rvert = m,\; \lvert B \rvert = n$$ và $$A \cap B = \varnothing,\; A \cup B = \{1, 2, 3, \ldots, k\}$$ theo định nghĩa của đề bài. Do đó $$m + n = k$$.

Theo bất đẳng thức phần nguyên thì $$m\alpha - 1 < k < (m + 1)\alpha$$ nên

$$\frac{m}{k + 1} < \frac{1}{\alpha} < \frac{m + 1}{k}.$$

Tương tự $$\frac{n}{k + 1} < \frac{1}{\beta} < \frac{n + 1}{k}$$. Suy ra

$$\frac{m + n}{k + 1} < \frac{1}{\alpha} + \frac{1}{\beta} < \frac{m + n + 2}{k} \quad \text{hay} \quad \frac{k}{k + 1} < \frac{1}{\alpha} + \frac{1}{\beta} < \frac{k + 2}{k}.$$

Cho $$k \to +\infty$$, ta thu được $$\frac{1}{\alpha} + \frac{1}{\beta} = 1$$.

*Nhận xét 14.* Đây là định lý đảo của định lý Beatty về phân hoạch của tập hợp số nguyên dương. Ở định lý thuận, ta được cho trước đẳng thức $$\frac{1}{\alpha} + \frac{1}{\beta} = 1$$ với $$\alpha, \beta$$ vô tỷ và cần chứng minh sự phân hoạch. Ta có thể chứng minh phản chứng rằng:

1. Nếu có $$m, n, k$$ để $$[m\alpha] = [n\beta] = k$$ thì vô lý.
2. Nếu có $$m, n, k$$ để $$[m\alpha] < k < [(m + 1)\alpha]$$ và $$[n\beta] < k < [(n + 1)\beta]$$ thì cũng vô lý.

Định lý này có nhiều ứng dụng, chẳng hạn ta có một bài trong đề APMO: Với mỗi số nguyên dương gọi $$a_n, b_n$$ là số chữ số viết trong hệ nhị phân và hệ 5-phân của $$10^n$$. Chứng minh rằng với mỗi số nguyên dương $$k \geqslant 2$$ thì có một số có $$k$$ chữ số xuất hiện ở đúng một trong hai dãy $$(a_n), (b_n)$$ (hay đúng hơn là mỗi số nguyên dương $$\geqslant 2$$ xuất hiện đúng một lần trong hợp hai dãy số chữ số). Bài toán có thể được giải quyết dễ dàng với chú ý rằng: số chữ số của $$n$$ viết trong hệ $$k$$-phân là $$[\log_k n] + 1$$; ngoài ra $$\alpha = \log_2 10,\; \beta = \log_5 10$$ thỏa mãn $$\frac{1}{\alpha} + \frac{1}{\beta} = 1$$.

**Bài toán 15.** Cho các số nguyên dương $$a, b$$ sao cho $$\gcd(a, b) = 1$$. Gọi $$t_n$$ là số cách viết số nguyên dương $$n > ab$$ thành dạng $$n = au + bv$$ với $$u, v \in \mathbb{Z}^+$$. Chứng minh

$$\lim_{n\to+\infty}\frac{t_n}{n} = \frac{1}{ab}.$$

**Lời giải.** Với mỗi số nguyên dương $$n$$, tồn tại duy nhất số nguyên dương $$k$$ sao cho $$kab < n \leqslant (k + 1)ab$$.

Để có cặp $$(u, v)$$ thỏa mãn thì phải có số $$u$$ sao cho

$$\begin{cases} u < \dfrac{n}{a} \\ au \equiv n \pmod b. \end{cases}$$

Ta có $$kb < \frac{n}{a} \leqslant (k + 1)b$$ nên $$u < (k + 1)b$$, số lượng các số $$u$$ thỏa mãn

$$\begin{cases} au \equiv n \pmod b \\ u < (k + 1)b \end{cases}$$

cũng chính là giá trị $$t_n$$ (chính xác là sai khác tối đa 1 đơn vị ở khoảng đầu/cuối). Với mỗi $$m$$, trong dãy số $$ma, (m + 1)a, (m + 2)a, \ldots, (m + b - 1)a$$ lập thành một hệ thặng dư đầy đủ modulo $$b$$ vì $$\gcd(a, b) = 1$$ nên nó có chứa đúng một số đồng dư $$n$$ theo modulo $$b$$. Chú ý rằng $$u < (k + 1)b$$ nên

$$u \leqslant (k + 1)b - 1 \implies 0 < ua \leqslant [(k + 1)b - 1]a.$$

Ta tiến hành chia các bội của $$a$$ trong $$(0; ((k + 1)b - 1)a]$$ thành $$k + 1$$ đoạn là

$$(0, (b - 1)a],\quad [ba, (2b - 1)a],\quad \ldots,\quad [kba, ((k + 1)b - 1)a].$$

Trong mỗi đoạn, có đúng một số đồng dư $$n$$ modulo $$b$$ nên trong $$k$$ đoạn đầu (hoặc $$k$$ đoạn cuối), ta có đánh giá $$k - 1 \leqslant t_n \leqslant k + 1$$ (trong bài: $$k \leqslant t_n \leqslant k + 1$$) nên

$$\frac{k}{n} \leqslant \frac{t_n}{n} \leqslant \frac{k + 1}{n}.$$

Do $$kab < n \leqslant (k + 1)ab$$ nên ta có $$\frac{1}{ab} - \frac{1}{n} \leqslant \frac{k}{n} \leqslant \frac{t_n}{n} \leqslant \frac{k + 1}{n} < \frac{1}{ab} + \frac{1}{n}$$. Cho $$n \to +\infty$$, dễ dàng có được $$\lim_{n\to+\infty}\frac{t_n}{n} = \frac{1}{ab}$$.

**Bài toán 16.** Cho hai số hữu tỷ dương phân biệt $$u, v$$ thỏa mãn $$u^n - v^n$$ là số nguyên với vô hạn giá trị $$n$$ nguyên dương. Chứng minh rằng $$u, v$$ là các số nguyên.

**Lời giải.** Đặt $$u = \frac{x}{z},\; v = \frac{y}{z}$$ với $$\gcd(x, y, z) = 1$$. Theo giả thiết thì $$x^n - y^n \equiv 0 \pmod{z^n}$$ đúng với vô hạn giá trị $$n$$.

Nếu $$z > 1$$ và giả sử $$z$$ có một ước nguyên tố $$p$$ lẻ. Gọi $$r$$ là số nguyên dương nhỏ nhất để $$x^r \equiv y^r \pmod p$$ thì $$r \mid n$$ hay $$n = rk,\; k \in \mathbb{Z}^+$$. Đặt $$a = v_p(k),\; b = v_p(x^r - y^r)$$ thì

$$v_p(x^n - y^n) = v_p\left((x^r)^k - (y^r)^k\right) = v_p(x^r - y^r) + v_p(k) \leqslant b + v_p(n) = a + b.$$

Tuy nhiên, $$v_p(x^n - y^n) \geqslant v_p(z^n) \geqslant n$$. Do đó, $$a + b \geqslant n$$ nên

$$p^n \leqslant p^{a+b} = p^a p^b \leqslant n p^b,$$

điều này không thể đúng với vô hạn $$n$$. Do đó, $$z$$ không có ước nguyên tố lẻ và nó phải là lũy thừa của $$2$$, suy ra $$x, y$$ cùng lẻ.

Ta có

$$2^n \mid x^n - y^n = (x - y)(x^{n-1} + x^{n-2}y + \cdots + xy^{n-2} + y^{n-1}).$$

Khi đó, nếu $$n$$ lẻ thì nhân tử thứ hai của vế phải lẻ, dẫn đến $$2^n \mid x - y$$ với vô hạn giá trị lẻ của $$n$$, không thể xảy ra được.

Suy ra $$n$$ chẵn, đặt $$s = v_2(x^2 - y^2),\; c = v_2(n)$$ thì

$$v_2(x^n - y^n) = c + s - 1 \implies n \leqslant c + s - 1 \leqslant \log_2 n + s - 1.$$

Tuy nhiên, với $$n$$ đủ lớn thì đánh giá trên sẽ sai. Vậy $$u, v$$ phải đều là các số nguyên dương.

*Nhận xét 15.* Cách tiếp cận trên cũng khá phổ biến với các bài toán yêu cầu chứng minh một số hữu tỷ thỏa mãn điều kiện cho trước với vô hạn giá trị $$n$$ thì phải là số nguyên, chẳng hạn:

- Một hằng số chia hết cho $$p^n$$ với vô hạn $$n$$.
- Dùng định lý LTE với chú ý $$v_p(n) \leqslant \log_p(n)$$, ta so sánh $$n$$ với $$\log_p(n)$$.

**Bài toán 17.** Hỏi có bao nhiêu bộ số nguyên có tính thứ tự $$(a, b, c, d, e, f)$$ thỏa mãn đồng thời các điều kiện sau:

i. Các số $$a, b, c, d, e, f \in [-2016, 2016]$$ và $$abcdef \neq 0$$.

ii. $$a^n + b^n + c^n + d^n + e^n + f^n = 0$$ với vô hạn giá trị $$n$$ nguyên dương?

**Lời giải.** Ta thấy ii) chỉ đúng với $$n$$ lẻ vì nếu $$n$$ chẵn thì có $$a = b = c = d = e = f = 0$$, không thỏa mãn.

Trước hết, ta sẽ chứng minh rằng trong 6 số này sẽ có ba cặp có tổng bằng $$0$$. Thật vậy, không mất tính tổng quát, giả sử $$a \leqslant b \leqslant c \leqslant d \leqslant e \leqslant f$$ thì rõ ràng $$a < 0 < f$$. Nếu như $$\lvert f \rvert > \lvert a \rvert$$ thì

$$\lim_{n\to+\infty} f^n \left[\left(\frac{a}{f}\right)^n + \left(\frac{b}{f}\right)^n + \left(\frac{c}{f}\right)^n + \left(\frac{d}{f}\right)^n + \left(\frac{e}{f}\right)^n + 1\right] = +\infty.$$

Tương tự nếu $$\lvert f \rvert < \lvert a \rvert$$ thì giới hạn ở trên bằng $$-\infty$$, cũng không thỏa.

Do đó phải có $$\lvert f \rvert = \lvert a \rvert$$ hay $$a + f = 0$$. Còn lại 4 số là $$b, c, d, e$$ nên thực hiện tương tự, ta có $$b + e = c + d = 0$$.

Tiếp theo, để đếm số bộ này, ta thấy rằng trong các số, phải có 3 số dương và 3 số âm. Ta xét các trường hợp:

- Nếu có 3 số dương giống nhau thì 3 số âm cũng phải giống nhau, số bộ là $$C_{2016}^1 \cdot \frac{6!}{3!3!} = 2016 \cdot C_6^3$$.
- Nếu có 3 số dương khác nhau thì 3 số âm cũng phải khác nhau, số bộ là $$C_{2016}^3 \cdot 6!$$.
- Nếu có 2 số dương giống nhau thì 2 số âm nào đó cũng phải tương ứng giống nhau, số bộ là $$2 \cdot C_{2016}^2 \cdot \frac{6!}{2!2!} = C_{2016}^2 \cdot 360$$.

Vậy đáp số là

$$2016 \cdot C_6^3 + C_{2016}^3 \cdot 6! + C_{2016}^2 \cdot 360.$$

*Nhận xét 16.* Kết quả ở trên không chỉ đúng cho số nguyên mà cũng đúng với số thực tùy ý.

## Tài liệu

1. Nguyễn Đình Toàn, *Các bài toán đề nghị trường Đông TPHCM*, 2012–2013.
2. Đỗ Minh Khoa, *Các bài toán trên group "Bài toán hay – Lời giải đẹp"*.
3. Trần Hoàng Anh, *Ý tưởng phát triển, mở rộng một số bài toán*.
4. Vũ Văn Tân, *Các bài toán thi Olympic chọn lọc*.
