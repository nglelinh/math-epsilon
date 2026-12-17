---
layout: epsilon_article
issue_slug: "so-04"
slug: "08-mot-bat-dang-thuc-thu-vi"
section: "Bất đẳng thức"
title: "Một bất đẳng thức thú vị"
author: "Nguyễn Văn Huyện"
pages: "101–108"
year: 2015
lang: vi
permalink: /epsilon/so-04/mot-bat-dang-thuc-thu-vi/
---

# Một bất đẳng thức thú vị

**Nguyễn Văn Huyện**  
*(Đại học GTVT, Tp. HCM)*


*Trong bài viết nhỏ này tác giả xin được giới thiệu với bạn đọc một bất đẳng thức rất thú vị, có thể phát biểu ở nhiều dạng khác nhau.*

**Bài toán 1.** *Tìm hằng số $$k$$ lớn nhất sao cho bất đẳng thức*

$$
\frac{1}{a^2} + \frac{1}{b^2} + \frac{1}{c^2} \ge \frac{k}{|ab + bc + ca|}, \tag{1}
$$

*luôn đúng với mọi số thực $$a, b, c$$ thỏa mãn $$abc \neq 0$$ và $$a + b + c = 0$$.*

*(Nguyễn Văn Huyện)*

**Lời giải 1.** Từ giả thiết, ta có $$c = -(a + b)$$, nên

$$
ab + bc + ca = ab - (a + b)^2 = -(a^2 + ab + b^2) < 0.
$$

Do đó ta có thể viết bất đẳng thức $$(1)$$ lại như sau

$$
\frac{1}{a^2} + \frac{1}{b^2} + \frac{1}{(a + b)^2} \ge \frac{k}{a^2 + ab + b^2}.
$$

Từ đây cho $$a = b$$, ta được $$k \le \frac{27}{4}$$. Ta sẽ đi chứng minh $$k_{\max} = \frac{27}{4}$$ tức chứng minh

$$
\frac{1}{a^2} + \frac{1}{b^2} + \frac{1}{(a + b)^2} \ge \frac{27}{4(a^2 + ab + b^2)}.
$$

Áp dụng bất đẳng thức AM-GM ta có

$$
a^2 + ab + b^2 \ge \frac{3}{4}(a + b)^2,
$$

nên

$$
\frac{27}{4(a^2 + ab + b^2)} \le \frac{9}{(a + b)^2}.
$$

Như vậy để hoàn tất lời giải thì ta cần chỉ ra

$$
\frac{1}{a^2} + \frac{1}{b^2} \ge \frac{8}{(a + b)^2}.
$$

Là một bất đẳng thức đúng vì

$$
\frac{1}{a^2} + \frac{1}{b^2} - \frac{8}{(a + b)^2} = \frac{(a - b)^2(a^2 + 4ab + b^2)}{a^2b^2(a + b)^2} \ge 0.
$$

Đẳng thức xảy ra khi $$(a, b, c)$$ là hoán vị của $$(t, t, -2t)$$ và $$(-t, -t, 2t)$$ với $$t > 0$$. Lời giải của ta được hoàn tất.

**Lời giải 2.** Ở đây, ta sẽ chứng minh

$$
\frac{1}{a^2} + \frac{1}{b^2} + \frac{1}{c^2} \ge \frac{27}{4|ab + bc + ca|}.
$$

Thật vậy, ta có biến đổi

$$
-(ab + bc + ca)\left(\frac{1}{a^2} + \frac{1}{b^2} + \frac{1}{c^2}\right) \ge \frac{27}{4}, \tag{1.1}
$$

Vì $$a + b + c = 0$$ nên $$a^2 + b^2 + c^2 = -2(ab + bc + ca)$$, do đó $$(1.1)$$ tương đương

$$
(a^2 + b^2 + c^2)\left(\frac{1}{a^2} + \frac{1}{b^2} + \frac{1}{c^2}\right) \ge \frac{27}{2}. \tag{1.2}
$$

Như vậy, thay vì chứng minh $$(1.1)$$ ta sẽ chứng minh $$(1.2)$$. Đặt

$$
u = \frac{a}{b} + \frac{b}{c} + \frac{c}{a}, \quad v = \frac{a}{c} + \frac{b}{a} + \frac{c}{b},
$$

ta thấy

$$
u + v = \frac{c + a}{b} + \frac{a + b}{c} + \frac{b + c}{a} = -3.
$$

Ta cần chứng minh

$$
u^2 - 2v + v^2 - 2u + 3 \ge \frac{27}{2},
$$

hay

$$
u^2 + v^2 - 2(u + v) + 3 \ge \frac{27}{2},
$$

$$
u^2 + v^2 \ge \frac{9}{2}.
$$

Áp dụng bất đẳng thức Cauchy-Schwarz, ta có

$$
u^2 + v^2 \ge \frac{(u + v)^2}{2} = \frac{9}{2}.
$$

Chứng minh hoàn tất.

Qua 2 lời giải trên ta thấy đây là một bài toán khá dễ và không có gì để bàn về những chứng minh của nó vì chúng ta chỉ cần sử dụng những kiến thức cơ bản. Tuy nhiên, chúng ta hãy cùng để ý đến nhưng phát triển tiếp theo sau đây.

Vì $$a + b + c = 0$$ nên

$$
2(ab + bc + ca) = -(a^2 + b^2 + c^2) < 0,
$$

nên $$(1.1)$$ còn một dạng tương đương sau

$$
-2(ab + bc + ca)\left(\frac{1}{a^2} + \frac{1}{b^2} + \frac{1}{c^2}\right) \ge \frac{27}{2}.
$$

Khai triển vế trái ra, ta được

$$
\frac{a}{b} + \frac{b}{c} + \frac{c}{a} + \frac{a}{c} + \frac{b}{a} + \frac{c}{b} + \frac{ab}{c^2} + \frac{bc}{a^2} + \frac{ca}{b^2} \le -\frac{27}{4},
$$

mà chúng ta đã biết

$$
\frac{a}{b} + \frac{b}{c} + \frac{c}{a} + \frac{a}{c} + \frac{b}{a} + \frac{c}{b} = -3,
$$

nên ta được

$$
\frac{ab}{c^2} + \frac{bc}{a^2} + \frac{ca}{b^2} \le -\frac{15}{4},
$$

và thu được bài toán mới sau đây.

**Bài toán 2.** *Với ba số thực $$a, b, c$$ thỏa mãn đồng thời các điều kiện $$abc \neq 0$$ và $$a + b + c = 0$$. Chứng minh rằng*

$$
\frac{ab}{c^2} + \frac{bc}{a^2} + \frac{ca}{b^2} \le -\frac{15}{4}. \tag{2}
$$

*(Nguyễn Đình Thi)*

**Lời giải 1.** Theo nguyên lí Dirichlet trong ba số $$a, b, c$$ sẽ có hai số cùng dấu, giả sử hai số đó là $$a, b$$ khi đó $$ab \ge 0$$. Đặt $$t = \frac{ab}{(a+b)^2}$$, ta sẽ được $$0 < t \le \frac{1}{4}$$.

Bằng một số biến đổi nhỏ, ta thấy

$$
\frac{bc}{a^2} + \frac{ca}{b^2} = \frac{c(a^3 + b^3)}{a^2b^2} = -\frac{(a + b)^2(a^2 - ab + b^2)}{a^2b^2} = -\frac{1}{t}\left(\frac{1}{t} - 3\right),
$$

nên bất đẳng thức $$(2)$$ được viết lại như sau

$$
t - \frac{1}{t}\left(\frac{1}{t} - 3\right) \le -\frac{15}{4},
$$

hay

$$
t^2 + \frac{15}{4}\cdot t - \frac{1}{t} + 3 \le 0.
$$

Vì $$0 < t \le \frac{1}{4}$$, nên ta có

$$
t^2 + \frac{15}{4}\cdot t - \frac{1}{t} + 3 \le \left(\frac{1}{4}\right)^2 + \frac{15}{4}\cdot \frac{1}{4} - 4 = 3 = 0.
$$

Chứng minh hoàn tất.

**Lời giải 2.** Ta cũng giả sử $$ab \ge 0$$, khi đó thay $$c = -a - b$$, vào vế trái của $$(2)$$ và áp dụng bất đẳng thức AM-GM, ta có

$$
\begin{aligned}
\frac{ab}{c^2} + \frac{bc}{a^2} + \frac{ca}{b^2} &= \frac{ab}{(a + b)^2} - \frac{b(a + b)}{a^2} - \frac{a(a + b)}{b^2} \\
&= \frac{ab}{(a + b)^2} - \left(\frac{a^2}{b^2} + \frac{b^2}{a^2} + \frac{a}{b} + \frac{b}{a}\right) \\
&\le \frac{1}{4} - (2 + 2) = -\frac{15}{4}.
\end{aligned}
$$

Chứng minh hoàn tất.

Do $$a + b + c = 0$$ nên ta có đẳng thức quen thuộc $$a^3 + b^3 + c^3 = 3abc$$. Sử dụng kết quả này, ta có biến đổi

$$
\frac{a^2}{bc} + \frac{b^2}{ca} + \frac{c^2}{ab} = \frac{a^3 + b^3 + c^3}{abc} = 3,
$$

dẫn đến

$$
\begin{aligned}
9 - 2\left(\frac{ab}{c^2} + \frac{bc}{a^2} + \frac{ca}{b^2}\right) &= \left(\frac{a^2}{bc} + \frac{b^2}{ca} + \frac{c^2}{ab}\right)^2 - 2\left(\frac{ab}{c^2} + \frac{bc}{a^2} + \frac{ca}{b^2}\right) \\
&= \frac{a^4}{b^2c^2} + \frac{b^4}{c^2a^2} + \frac{c^4}{a^2b^2}.
\end{aligned}
$$

Mặt khác

$$
9 - 2\left(\frac{ab}{c^2} + \frac{bc}{a^2} + \frac{ca}{b^2}\right) \ge \frac{33}{2},
$$

nên

$$
\frac{a^4}{b^2c^2} + \frac{b^4}{c^2a^2} + \frac{c^4}{a^2b^2} \ge \frac{33}{2}.
$$

Vì $$a + b + c = 0$$, nên ta có thể đặt $$a = x - y, \; b = y - z, \; c = z - x$$ (với $$x, y, z$$ là các số thực) và có được một bất đẳng thức khá đẹp mắt sau.

**Bài toán 3.** *Cho ba số thực $$x, y, z$$ thỏa mãn $$(x - y)(y - z)(z - x) \neq 0$$. Chứng minh rằng*

$$
\frac{(x - y)^4}{(y - z)^2(z - x)^2} + \frac{(y - z)^4}{(z - x)^2(x - y)^2} + \frac{(z - x)^4}{(x - y)^2(y - z)^2} \ge \frac{33}{2}. \tag{3}
$$

*(Võ Quốc Bá Cẩn, Mongolia 2010)*

**Lời giải.** Giả sử $$x > y > z$$. Áp dụng bất đẳng thức AM-GM, ta có

$$
x - z = (x - y) + (y - z) \ge 2\sqrt{(x - y)(y - z)},
$$

suy ra

$$
\frac{(z - x)^4}{(x - y)^2(y - z)^2} \ge 16.
$$

Nên để chứng minh $$(3)$$, ta chỉ cần chứng minh

$$
\frac{(x - y)^4}{(y - z)^2(z - x)^2} + \frac{(y - z)^4}{(z - x)^2(x - y)^2} \ge \frac{1}{2},
$$

tương đương với

$$
\frac{(x - y)^4}{(y - z)^2} + \frac{(y - z)^4}{(x - y)^2} \ge \frac{(z - x)^2}{2}.
$$

Nhưng theo bất đẳng thức Cauchy-Schwarz, thì

$$
\begin{aligned}
\frac{(x - y)^4}{(y - z)^2} + \frac{(y - z)^4}{(x - y)^2} &\ge \frac{[(x - y)^2 + (y - z)^2]}{(y - z)^2 + (x - y)^2} \\
&= (x - y)^2 + (y - z)^2 \\
&\ge \frac{(x - y + y - z)^2}{2} \\
&= \frac{(z - x)^2}{2}.
\end{aligned}
$$

Đẳng thức xảy ra khi $$a + b = 2c, \; b + c = 2a, \; c + a = 2b$$. Chứng minh hoàn tất.

**Nhận xét.** Ta có đẳng thức

$$
\sum \frac{(x - y)^4}{(y - z)^2(z - x)^2} - \frac{33}{2} = \frac{(x + y - 2z)^2(y + z - 2x)^2(z + x - 2y)^2}{2(x - y)^2(y - z)^2(z - x)^2}.
$$

Ta còn có một kết quả tương tự

$$
\frac{(y - z)^2(z - x)^2}{(x - y)^4} + \frac{(z - x)^2(x - y)^2}{(y - z)^4} + \frac{(x - y)^2(y - z)^2}{(z - x)^4} \ge \frac{129}{16}.
$$

Lại sử dụng đẳng thức $$a^3 + b^3 + c^3 = 3abc$$, ta biến đổi $$(2)$$ như sau

$$
\frac{ab}{c^2} + \frac{bc}{a^2} + \frac{ca}{b^2} \le -\frac{15}{4},
$$

$$
abc\left(\frac{1}{c^3} + \frac{1}{a^3} + \frac{1}{b^3}\right) \le -\frac{15}{4},
$$

tương đương với

$$
\frac{a^3 + b^3 + c^3}{3} \cdot \left(\frac{1}{c^3} + \frac{1}{a^3} + \frac{1}{b^3}\right) \le -\frac{15}{4},
$$

$$
(a^3 + b^3 + c^3)\left(\frac{1}{a^3} + \frac{1}{b^3} + \frac{1}{c^3}\right) \le -\frac{45}{4}.
$$

Đến đây đổi biến $$a = x - y, \; b = y - z, \; c = z - x$$ ta có bài toán sau.

**Bài toán 4.** *Với $$x, y, z$$ là ba số thực đôi một khác nhau. Chứng minh rằng*

$$
\left[(x - y)^3 + (y - z)^3 + (z - x)^3\right]\left[\frac{1}{(x - y)^3} + \frac{1}{(y - z)^3} + \frac{1}{(z - x)^3}\right] \le -\frac{45}{4}. \tag{4}
$$

*(Nguyễn Văn Huyện)*

**Lời giải.** Đặt $$a = x - y, \; b = y - z, \; c = z - x$$ thì $$a + b + c = 0$$. Sử dụng hằng đẳng thức quen thuộc

$$
x^3 + y^3 + z^3 - 3xyz = (x + y + z)(x^2 + y^2 + z^2 - xy - yz - zx),
$$

ta được $$a^3 + b^3 + c^3 = 3abc$$, và

$$
a^3b^3 + b^3c^3 + c^3a^3 = 3a^2b^2c^2 + (ab + bc + ca)^3 = 3a^2b^2c^2 - \frac{(a^2 + b^2 + c^2)^3}{8}.
$$

Ta đưa bài toán về chứng minh

$$
9 - \frac{3(a^2 + b^2 + c^2)^3}{8a^2b^2c^2} \le -\frac{45}{4},
$$

hay

$$
(a^2 + b^2 + c^2)^3 \ge 54a^2b^2c^2. \tag{4.1}
$$

Thay $$a = -(b + c)$$ vào $$(4.1)$$ ta được

$$
4(b^2 + bc + c^2)^3 \ge 27b^2c^2(b + c)^2.
$$

Nhưng đây là một bất đẳng thức đúng vì

$$
4(b^2 + bc + c^2)^3 - 27b^2c^2(b + c)^2 = (b - c)^2(2b + c)^2(2c + b)^2 \ge 0.
$$

Chứng minh hoàn tất.

Quay trở $$(1.2)$$ vì $$a + b + c = 0$$ nên ta đặt $$a = x - y, \; b = y - z, \; c = z - x$$ và viết $$(1.2)$$ lại dưới dạng

$$
\left[(x - y)^2 + (y - z)^2 + (z - x)^2\right]\left[\frac{1}{(x - y)^2} + \frac{1}{(y - z)^2} + \frac{1}{(z - x)^2}\right] \ge \frac{27}{2},
$$

hay

$$
(x^2 + y^2 + z^2 - xy - yz - zx)\left[\frac{1}{(x - y)^2} + \frac{1}{(y - z)^2} + \frac{1}{(z - x)^2}\right] \ge \frac{27}{4},
$$

và dẫn đến một bài toán sau.

**Bài toán 5.** *Cho $$a, b, c$$ là các số thực đôi một khác nhau, chứng minh rằng*

$$
(a^2 + b^2 + c^2 - ab - bc - ca)\left[\frac{1}{(a - b)^2} + \frac{1}{(b - c)^2} + \frac{1}{(c - a)^2}\right] \ge \frac{27}{4}. \tag{5}
$$

**Lời giải.** Giả sử $$a > b > c$$, áp dụng bất đẳng thức Cauchy-Schwarz, ta có

$$
\begin{aligned}
a^2 + b^2 + c^2 - ab - bc - ca &= \frac{1}{2}\left[(a - b)^2 + (b - c)^2 + (c - a)^2\right] \\
&\ge \frac{1}{2}\left[\frac{(a - b + b - c)^2}{2} + (c - a)^2\right] \\
&= \frac{3}{4}\cdot(c - a)^2,
\end{aligned}
$$

và theo bất đẳng thức AM-GM, thì

$$
\frac{1}{(a - b)^2} + \frac{1}{(b - c)^2} \ge \frac{2}{(a - b)(b - c)} \ge \frac{8}{(a - b + b - c)^2} = \frac{8}{(c - a)^2}.
$$

Nhân hai bất đẳng thức này lại với nhau, ta được

$$
(a^2 + b^2 + c^2 - ab - bc - ca)\left[\frac{1}{(a - b)^2} + \frac{1}{(b - c)^2} + \frac{1}{(c - a)^2}\right] \ge \frac{27}{4}.
$$

Chứng minh hoàn tất.

**Nhận xét.**

(1) Bài toán $$(5)$$ là một kết quả mạnh hơn của bất đẳng thức nổi tiếng

$$
(a^2 + b^2 + c^2)\left[\frac{1}{(a - b)^2} + \frac{1}{(b - c)^2} + \frac{1}{(c - a)^2}\right] \ge \frac{9}{2}. \tag{5.1}
$$

*(Đào Hải Long)*

Thật vậy vì

$$
\begin{aligned}
a^2 + b^2 + c^2 &= \frac{(a - b)^2 + (b - c)^2 + (c - a)^2 + (a + b + c)^2}{3} \\
&\ge \frac{(a - b)^2 + (b - c)^2 + (c - a)^2}{3},
\end{aligned}
$$

nên ta cần chứng minh

$$
\left[\frac{(a - b)^2 + (b - c)^2 + (c - a)^2}{3}\right]\left[\frac{1}{(a - b)^2} + \frac{1}{(b - c)^2} + \frac{1}{(c - a)^2}\right] \ge \frac{9}{2},
$$

hay

$$
(a^2 + b^2 + c^2 - ab - bc - ca)\left[\frac{1}{(a - b)^2} + \frac{1}{(b - c)^2} + \frac{1}{(c - a)^2}\right] \ge \frac{27}{4}.
$$

Đây chính là bất đẳng thức $$(5)$$.

(2) Ta có thể tổng quát $$(5)$$ như sau

$$
\left[a^2 + b^2 + c^2 + k(ab + bc + ca)\right]\left[\frac{1}{(a - b)^2} + \frac{1}{(b - c)^2} + \frac{1}{(c - a)^2}\right] \ge \frac{9(2 - k)}{4},
$$

với mọi số thực $$k$$ thuộc $$(-1, 2)$$.

*(Trần Nam Dũng, Hello IMO 2007)*

Từ bất đẳng thức $$(4.1)$$ ta cho $$a^2 + b^2 + c^2 = 1$$, ta sẽ được bài toán sau

**Bài toán 6.** *Cho ba số thực $$a, b, c$$ thỏa mãn $$a + b + c = 0$$ và $$a^2 + b^2 + c^2 = 1$$. Chứng minh rằng*

$$
a^2b^2c^2 \le \frac{1}{54}.
$$

*(Ailen MO 2009)*

**Lời giải.** Đặt $$p = a + b + c, \; q = ab + bc + ca, \; r = abc$$, khai triển bất đẳng thức hiển nhiên

$$
(a - b)^2(b - c)^2(c - a)^2 \ge 0,
$$

ta được

$$
p^2q^2 - 4q^3 + 2p(9q - 2p^2)r - 27r^2 \ge 0.
$$

Do $$p = a + b + c = 0$$, nên

$$
-4q^3 - 27r^2 \ge 0,
$$

hay

$$
4(ab + bc + ca)^3 + 27a^2b^2c^2 \le 0. \tag{6.1}
$$

Mặt khác vì $$a + b + c = 0$$ nên

$$
a^2 + b^2 + c^2 = (a + b + c)^2 - 2(ab + bc + ca) = -2(ab + bc + ca).
$$

Bất đẳng thức $$(6.1)$$ lúc này trở thành

$$
(a^2 + b^2 + c^2)^3 \ge 54a^2b^2c^2.
$$

Theo giả thiết $$a^2 + b^2 + c^2 = 1$$, nên ta được

$$
a^2b^2c^2 \le \frac{1}{54}.
$$

Bài toán được chứng minh.

**Bài toán 7.** *Cho $$a, b, c$$ là ba số thực bất kỳ. Chứng minh rằng*

$$
(a - b)^3(b - c)^3 + (b - c)^3(c - a)^3 + (c - a)^3(a - b)^3 + \frac{15}{4}(a - b)^2(b - c)^2(c - a)^2 \le 0.
$$

*(Bao Qian Liu, Nguyễn Văn Huyện)*

**Lời giải.** Đặt $$x = a - b, \; y = b - c, \; z = c - a$$ thì $$x + y + z = 0$$. Ta cần chứng minh

$$
x^3y^3 + y^3z^3 + z^3x^3 + \frac{15}{4}x^2y^2z^2 \le 0.
$$

Ta có

$$
\begin{aligned}
x^3y^3 + y^3z^3 + z^3x^3 &= (xy + yz + zx)^3 - 3(xy + yz)(yz + zx)(zx + xy) \\
&= (xy + yz + zx)^3 + 3x^2y^2z^2.
\end{aligned}
$$

Bất đẳng thức trở thành

$$
(xy + yz + zx)^3 + 27x^2y^2z^2 \le 0.
$$

Dễ thấy đây chính là bất đẳng thức $$(6.1)$$; nên ta có điều phải chứng minh. Tuy nhiên tác giả lại mong muốn tìm được một lời giải độc lập cho mỗi bài toán, khi đó những dạng phát biểu khác nhau của $$(1)$$ mới có nhiều ý nghĩa.

Từ giả thiết ta có $$x^2 = (y + z)^2 \ge 4yz$$. Suy ra

$$
\begin{aligned}
4(xy + yz + zx)^3 + 27x^2y^2z^2 &= 4\left[xy + z(x + y)\right]^3 + 27x^2y^2z^2 \\
&= 4(xy - z^2)^3 + 27\cdot(xy)^2\cdot z^2 \\
&\le 4\left(\frac{z^2}{4} - z^2\right)^3 + 27\cdot\left(\frac{z^2}{4}\right)^2\cdot z^2.
\end{aligned}
$$

Dễ thấy

$$
4\left(\frac{z^2}{4} - z^2\right)^3 + 27\cdot\left(\frac{z^2}{4}\right)^2\cdot z^2 = -\frac{27}{16}\cdot z^6 + \frac{27}{16}\cdot z^6 = 0.
$$

Đẳng thức xảy ra khi $$a + b = 2c, \; b + c = 2a, \; c + a = 2b$$. Chứng minh hoàn tất.

**Nhận xét.** Từ chứng minh trên ta thấy

$$
-4\sum (a - b)^3(b - c)^3 = 15\prod (a - b)^2 + \prod (a + b - 2c)^2.
$$

Thông qua mỗi chuỗi các bài toán ở trên bạn đọc chắc hẳn có thể đồng đồng ý với tác giả rằng đây là một bất đẳng thức hết sức thú vị, một bài toán có thể phát biểu ở nhiều dạng và quan trọng hơn ở dạng đó ta lại tìm được $$1$$ hoặc $$2$$ lời giải độc lập với nhau. Giải được một bài toán là điều hết sức thú vị, nhưng khi phân tích và phát hiện ra được nguồn gốc, xuất xứ của bài toán đó lại càng thú vị hơn. Đến đây, tác giả xin tạm dừng bài viết của mình, mong rằng bạn đọc cũng sẽ tìm được những bài toán thú vị như bất đẳng thức này.
