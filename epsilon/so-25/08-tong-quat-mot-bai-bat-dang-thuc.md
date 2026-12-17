---
layout: epsilon_article
issue_slug: "so-25"
slug: "08-tong-quat-mot-bai-bat-dang-thuc"
section: "Toán học & Olympic"
title: "Tổng quát một bài bất đẳng thức"
author: "Võ Quốc Bá Cẩn"
pages: "93–103"
year: 2025
lang: vi
permalink: /epsilon/so-25/tong-quat-mot-bai-bat-dang-thuc/
---

*Võ Quốc Bá Cẩn, Hà Nội*

## 1. Giới thiệu

Năm 1994, trên tạp chí *Crux Mathematicorum*, mục *Problems*, tác giả Ji Chen đề xuất bài toán bất đẳng thức thú vị sau (bài 1940) [1].

**Bài toán 1.** Cho các số thực dương $$a, b, c$$. Chứng minh rằng:

$$(ab + bc + ca)\left[\frac{1}{(a + b)^2} + \frac{1}{(b + c)^2} + \frac{1}{(c + a)^2}\right] \ge \frac{9}{4}. \qquad (1)$$

Một kết quả đẹp, chặt cho ba biến số $$a, b, c$$. Bài toán sau đó được sử dụng lại trong đề thi Olympic Toán của Iran năm 1996 [2].

Năm 2007, trên diễn đàn *Mathlinks* (bây giờ là *Art of Problem Solving*), tác giả Phạm Kim Hùng đề xuất bài toán dưới đây [3].

**Bài toán 2.** Cho các số thực dương $$a, b, c$$. Chứng minh rằng:

$$(ab + bc + ca)\left[\frac{1}{(a + 2b)^2} + \frac{1}{(b + 2c)^2} + \frac{1}{(c + 2a)^2}\right] \ge 1. \qquad (2)$$

Năm 2009, trên diễn đàn *Art of Problem Solving*, tác giả Vasile Cirtoaje đề xuất một tổng quát cho bài toán 1 [2].

**Bài toán 3.** Cho các số thực dương $$a, b, c, x, y, z$$. Chứng minh rằng:

$$\frac{2}{(a + b)(x + y)} + \frac{2}{(b + c)(y + z)} + \frac{2}{(c + a)(z + x)} \ge \frac{9}{(b + c)x + (c + a)y + (a + b)z}. \qquad (3)$$

Tuy nhiên, kết quả của tác giả Vasile Cirtoaje không thực sự sát với dạng gốc của bài toán 1. Một cách tự nhiên, ta đặt ra câu hỏi liệu kết quả sau đây có đúng không?

**Bài toán 4.** Cho các số thực dương $$a, b, c$$. Khi đó, với mọi số thực không âm $$k$$, ta đều có:

$$(ab + bc + ca)\left[\frac{1}{(a + kb)^2} + \frac{1}{(b + kc)^2} + \frac{1}{(c + ka)^2}\right] \ge \frac{9}{(1 + k)^2}. \qquad (4)$$

Kết quả là khẳng định! Và trong bài viết này, chúng tôi sẽ trình bày chứng minh chi tiết cho bài toán trên.

## 2. Lời giải của một số trường hợp riêng

### 2.1. Lời giải bài toán 1

Không mất tính tổng quát, giả sử $$a \ge b \ge c$$. Ta sẽ chứng minh:

$$\frac{1}{(a + b)^2} + \frac{1}{(b + c)^2} + \frac{1}{(c + a)^2} \ge \frac{1}{4ab} + \frac{2}{(b + c)(c + a)}.$$

Bất đẳng thức này tương đương với:

$$\frac{1}{(b + c)^2} + \frac{1}{(c + a)^2} - \frac{2}{(b + c)(c + a)} \ge \frac{1}{4ab} - \frac{1}{(a + b)^2},$$

hay

$$\frac{(a - b)^2}{(b + c)^2(c + a)^2} \ge \frac{(a - b)^2}{4ab(a + b)^2}.$$

Vì $$(b + c)^2 \le 4b^2 \le 4ab$$ và $$(c + a)^2 \le (a + b)^2$$ nên bất đẳng thức cuối hiển nhiên đúng.

Bây giờ, sử dụng kết quả trên, ta có:

$$\begin{aligned}
\mathrm{VT}_{(1)} &\ge (ab + bc + ca)\left[\frac{1}{4ab} + \frac{2}{(b + c)(c + a)}\right] = \frac{1}{4} + \frac{c(a + b)}{4ab} + \frac{2(ab + bc + ca)}{(b + c)(c + a)} \\
&= \frac{9}{4} + \frac{c(a + b)}{4ab} - \frac{2c^2}{(b + c)(c + a)} = \frac{9}{4} + \frac{c[(a + b)(b + c)(c + a) - 8abc]}{4ab(b + c)(c + a)} \ge \frac{9}{4},
\end{aligned}$$

vì $$(a + b)(b + c)(c + a) \ge 2\sqrt{ab} \cdot 2\sqrt{bc} \cdot 2\sqrt{ca} = 8abc$$, theo bất đẳng thức AM-GM.

### 2.2. Lời giải bài toán 2

Xét hai trường hợp sau.

**Trường hợp 1:** $$4(ab + bc + ca) \ge a^2 + b^2 + c^2$$. Sử dụng bất đẳng thức Cauchy-Schwarz, ta có:

$$\sum \frac{1}{(a + 2b)^2} \ge \frac{\left[\sum (a + 2c)\right]^2}{\sum (a + 2b)^2(a + 2c)^2} = \frac{9\left(\sum a\right)^2}{\sum (a + 2b)^2(a + 2c)^2}.$$

Như vậy, để chứng minh bất đẳng thức $$(2)$$, ta sẽ chứng minh:

$$9\left(\sum a\right)^2 \left(\sum ab\right) \ge \sum (a + 2b)^2(a + 2c)^2.$$

Dễ thấy $$\sum (a + 2b)^2(a + 2c)^2 = \left(\sum a\right)^4 + 18\left(\sum ab\right)^2$$, do đó bất đẳng thức trên có thể được viết lại thành:

$$9\left(\sum a\right)^2\left(\sum ab\right) \ge \left(\sum a\right)^4 + 18\left(\sum ab\right)^2,$$

hay

$$\left(\sum a^2 - \sum ab\right)\left(4\sum ab - \sum a^2\right) \ge 0.$$

Bất đẳng thức này đúng vì $$\sum a^2 \ge \sum ab$$ và $$4\sum ab \ge \sum a^2$$.

**Trường hợp 2:** $$a^2 + b^2 + c^2 > 4(ab + bc + ca)$$. Không mất tính tổng quát, giả sử $$a = \max\{a, b, c\}$$. Nếu $$a < 2(b + c)$$, ta có $$a^2 + b^2 + c^2 - 4(ab + bc + ca) = a(a - 2b - 2c) + b(b - a) + c(c - a) - 4bc \le 0$$, mâu thuẫn. Do đó $$a \ge 2(b + c)$$.

Bây giờ, sử dụng bất đẳng thức AM-GM, ta có:

$$\sum \frac{1}{(a + 2b)^2} > \frac{1}{(a + 2b)^2} + \frac{1}{(b + 2c)^2} \ge \frac{2}{(a + 2b)(b + 2c)} = \frac{2}{2(ab + bc + ca) - b(a - 2b - 2c)} \ge \frac{1}{ab + bc + ca}.$$

### 2.3. Lời giải bài toán 3

Bất đẳng thức cần chứng minh tương đương với:

$$\sum \frac{2[(b + c)x + (c + a)y + (a + b)z]}{(b + c)(y + z)} \ge 9. \qquad (5)$$

Chú ý rằng:

$$\begin{aligned}
\mathrm{VT}_{(5)} &= \sum \frac{2[a(y + z) + x(b + c) + cy + bz]}{(b + c)(y + z)} \\
&= 2\sum \frac{a}{b + c} + 2\sum \frac{x}{y + z} + \sum \frac{2(bz + cy)}{(b + c)(y + z)} \\
&= 2\sum \frac{a}{b + c} + 2\sum \frac{x}{y + z} + 3 - \sum \frac{(b - c)(y - z)}{(b + c)(y + z)}.
\end{aligned}$$

Mặt khác, sử dụng bất đẳng thức AM-GM, ta lại có:

$$\frac{(b - c)(y - z)}{(b + c)(y + z)} \le \frac{1}{2}\left[\frac{(b - c)^2}{(b + c)^2} + \frac{(y - z)^2}{(y + z)^2}\right] = 1 - \frac{2bc}{(b + c)^2} - \frac{2yz}{(y + z)^2}.$$

Do đó:

$$\begin{aligned}
\mathrm{VT}_{(5)} &\ge 2\sum \frac{a}{b + c} + 2\sum \frac{x}{y + z} + \sum \frac{2bc}{(b + c)^2} + \sum \frac{2yz}{(y + z)^2} \\
&= 2\left(\sum ab\right)\left[\sum \frac{1}{(b + c)^2}\right] + 2\left(\sum xy\right)\left[\sum \frac{1}{(y + z)^2}\right].
\end{aligned}$$

Bây giờ, sử dụng kết quả bài toán 1, ta có ngay kết quả cần chứng minh.

### 2.4. Lời giải bài toán 4 với $$k \ge \frac{49 + 9\sqrt{17}}{32}$$

Trước hết, ta chứng minh bổ đề sau.

**Bổ đề.** Cho các số thực dương $$a, b, c$$. Khi đó, với mọi số thực $$k \ge \frac{49 + 9\sqrt{17}}{32}$$, ta đều có:

$$\sqrt{\frac{a}{b + kc}} + \sqrt{\frac{b}{c + ka}} + \sqrt{\frac{c}{a + kb}} \ge \frac{3}{\sqrt{1 + k}}. \qquad (6)$$

*Chứng minh.* Đặt $$x = \sqrt{\frac{(k + 1)a}{b + kc}}$$, $$y = \sqrt{\frac{(k + 1)b}{c + ka}}$$ và $$z = \sqrt{\frac{(k + 1)c}{a + kb}}$$. Khi đó, ta có:

$$\begin{cases} (k + 1)a - x^2 b - k x^2 c = 0, \\ k y^2 a - (k + 1)b + y^2 c = 0, \\ z^2 a + k z^2 b - (k + 1)c = 0. \end{cases}$$

Hệ phương trình này có vô số nghiệm $$(a, b, c)$$ nên định thức của nó phải bằng $$0$$. Từ đó, ta chứng minh được:

$$k(x^2 y^2 + y^2 z^2 + z^2 x^2) + (k^2 - k + 1) x^2 y^2 z^2 = (k + 1)^2. \qquad (7)$$

Giả sử $$x + y + z < 3$$. Đặt $$x + y + z = 3t$$ với $$0 < t < 1$$ và đặt $$m = \frac{x}{t}$$, $$n = \frac{y}{t}$$, $$p = \frac{z}{t}$$, ta có $$m + n + p = 3$$. Khi đó:

$$\mathrm{VT}_{(7)} = k t^4 \sum m^2 n^2 + (k^2 - k + 1) t^6 m^2 n^2 p^2 < k \sum m^2 n^2 + (k^2 - k + 1) m^2 n^2 p^2.$$

Kết hợp với $$(7)$$, ta được $$k\sum m^2 n^2 + (k^2 - k + 1) m^2 n^2 p^2 > (k + 1)^2$$, hay:

$$k\left(\sum m^2 n^2 - 3 m^2 n^2 p^2\right) > (k + 1)^2(1 - m^2 n^2 p^2).$$

Do $$k \ge \frac{49 + 9\sqrt{17}}{32}$$ nên $$(k + 1)^2 \ge \frac{81}{16} k$$. Kết hợp với bất đẳng thức trên, ta được:

$$16\left(\sum m^2 n^2 - 3 m^2 n^2 p^2\right) > 81(1 - m^2 n^2 p^2),$$

hay

$$16\sum m^2 n^2 + 33 m^2 n^2 p^2 > 81. \qquad (8)$$

Đặt $$Q = mn + np + pm$$ và $$R = mnp$$, khi đó dễ thấy $$Q \le 3$$, $$R \le 1$$ (theo AM-GM) và $$R \ge \frac{4Q - 9}{3}$$ (theo bất đẳng thức Schur).

- Nếu $$Q < \frac{9}{4}$$, ta có $$\mathrm{VT}_{(8)} \le 16\sum m^2 n^2 + 33 mnp = 16Q^2 - 63R < 16Q^2 < 81$$.
- Nếu $$\frac{9}{4} \le Q \le 3$$, ta có $$\mathrm{VT}_{(8)} \le 16\sum m^2 n^2 + 33 mnp = 16Q^2 - 63R \le 16Q^2 - 21(4Q - 9) = 4(4Q - 9)(Q - 3) + 81 \le 81$$.

Cả hai trường hợp đều dẫn đến mâu thuẫn với $$(8)$$. Như vậy, ta phải có $$x + y + z \ge 3$$. Bổ đề được chứng minh. $$\blacksquare$$

Trở lại bài toán: Sử dụng bất đẳng thức Cauchy-Schwarz và bất đẳng thức $$(6)$$, ta có:

$$\mathrm{VT}_{(4)} = \frac{1}{1 + k}\left[\sum a(b + kc)\right]\left[\sum \frac{1}{(b + kc)^2}\right] \ge \frac{1}{1 + k}\sum \left(\sqrt{\frac{a}{b + kc}}\right)^2 \ge \frac{9}{(1 + k)^2}.$$

## 3. Lời giải của bài toán tổng quát

Với $$k = 0$$, bất đẳng thức hiển nhiên đúng theo bất đẳng thức AM-GM. Với $$k > 0$$, không mất tính tổng quát, ta có thể giả sử $$k \ge 1$$ (bằng cách đổi vai trò $$k \leftrightarrow 1/k$$ nếu cần). Bất đẳng thức cần chứng minh có thể được viết lại dưới dạng:

$$\left(\sum ab\right)\left[\sum (a + kb)^2(b + kc)^2\right] \ge \frac{9}{(k + 1)^2}\prod (a + kb)^2.$$

Không mất tính tổng quát, giả sử $$c = \min\{a, b, c\}$$. Đặt $$a = a_1 + x$$, $$b = b_1 + x$$, $$c = c_1 + x$$ với $$x > -c_1$$, và $$u = a_1 - b_1 = a - b$$, $$v = b_1 - c_1 = b - c$$. Bất đẳng thức trên trở thành $$f(x) \ge 0$$, trong đó:

$$\begin{aligned}
f(x) &= \left[\sum (x + a_1)(x + b_1)\right]\left\{\sum [(k + 1)x + a_1 + k b_1]^2 [(k + 1)x + b_1 + k c_1]^2\right\} \\
&\quad - \frac{9}{(k + 1)^2}\prod [(k + 1)x + a_1 + k b_1]^2 = A(a, b, c).
\end{aligned}$$

Bằng tính toán trực tiếp, ta có:

$$f^{(4)}(x) = 24(5k^2 - 8k + 5)(k + 1)^2\left(\sum a_1^2 - \sum a_1 b_1\right) \ge 0.$$

Do đó $$f'''(x)$$ là hàm không giảm trên miền $$(-c_1, +\infty)$$, nên $$f'''(x) \ge f'''(-c_1)$$ với mọi $$x > -c_1$$. Vì

$$\frac{f'''(x)}{24(k + 1)} = -3\sum (a + kb)^2(b + kc) - 3\sum (a + kb)(b + kc)^2 + (k + 1)^3\left(\sum a\right)^3 + (k + 1)^3\left(\sum a\right)\left(\sum ab\right) - 18\prod (a + kb) = P(a, b, c),$$

nên ta dễ thấy:

$$\begin{aligned}
f'''(-c_1) &= P(u, v, 0) \\
&= (u^3 + u^2 v + u v^2 + v^3)k^3 + 3uv(u - 2v)k^2 + 3uv(v - 2u)k + u^3 + u^2 v + u v^2 + v^3 \\
&\ge (u^3 + u^2 v + u v^2 + v^3)(2k^2 - k) + 3uv(u - 2v)k^2 + 3uv(v - 2u)k + u^3 + u^2 v + u v^2 + v^3 \\
&= (2u^3 + 5u^2 v - 4u v^2 + 2v^3)k^2 - (u^3 + 7u^2 v - 2u v^2 + v^3)k + u^3 + u^2 v + u v^2 + v^3 \\
&\ge (2u^3 + 5u^2 v - 4u v^2 + 2v^3)(2k - 1) - (u^3 + 7u^2 v - 2u v^2 + v^3)k + u^3 + u^2 v + u v^2 + v^3 \\
&= 3(u^3 + u^2 v - 2u v^2 + v^3)k - u^3 - 4u^2 v + 5u v^2 - v^3 \\
&\ge 3(u^3 + u^2 v - 2u v^2 + v^3) - u^3 - 4u^2 v + 5u v^2 - v^3 = 2u^3 - u^2 v - 2u v^2 + 2v^3 \ge 0.
\end{aligned}$$

Như vậy $$f'''(x) \ge 0$$, suy ra $$f''(x)$$ không giảm trên $$(-c_1, +\infty)$$ và $$f''(x) \ge f''(-c_1)$$. Vì

$$f''(x) = -12\sum (a + kb)^2(b + kc)^2 + 8(k + 1)\left(\sum a\right)\left[\sum (a + kb)^2(b + kc) + \sum (a + kb)(b + kc)^2\right] + 4(k + 1)^4\left(\sum a\right)^2\left(\sum ab\right) - 72(k + 1)\left(\sum a\right)\prod (a + kb) = Q(a, b, c),$$

nên ta có:

$$\begin{aligned}
f''(-c_1) &= Q(u, v, 0) \\
&= 12uv(u^2 + uv + v^2)k^4 + 8(u^4 + 4u^3 v - 5u v^3 + v^4)k^3 + 4(u^4 - 2u^3 v - 15u^2 v^2 - 2u v^3 + v^4)k^2 + 8(u^4 - 5u^3 v + 4u v^3 + v^4)k + 12uv(u^2 + uv + v^2) \\
&\ge 12uv(u^2 + uv + v^2)(4k^3 - 6k^2 + 4k - 1) + 8(u^4 + 4u^3 v - 5u v^3 + v^4)k^3 + 4(u^4 - 2u^3 v - 15u^2 v^2 - 2u v^3 + v^4)k^2 + 8(u^4 - 5u^3 v + 4u v^3 + v^4)k + 12uv(u^2 + uv + v^2) \\
&= 4k\left[2(u^4 + 10u^3 v + 6u^2 v^2 + u v^3 + v^4)k^2 + (u^4 - 20u^3 v - 33u^2 v^2 - 20u v^3 + v^4)k + 2(u^4 + u^3 v + 6u^2 v^2 + 10u v^3 + v^4)\right].
\end{aligned}$$

Biểu thức trong ngoặc là tam thức bậc hai theo $$k$$ có hệ số cao nhất và hệ số tự do không âm, với biệt thức:

$$\Delta = -15(u^8 + v^8) - 216uv(u^6 + v^6) - 18u^2 v^2(u^4 + v^4) + 48u^3 v^3(u^2 + v^2) - 333u^4 v^4 \le 0$$

(chú ý $$u^6 + v^6 \ge u^2 v^2(u^2 + v^2)$$). Như vậy $$f''(-c_1) \ge 0$$, suy ra $$f'(x) \ge f'(-c_1)$$ với mọi $$x > -c_1$$. Vì

$$f'(x) = 2\left(\sum a\right)\left[\sum (a + kb)^2(b + kc)^2\right] + 2(k + 1)\left(\sum ab\right)\left[\sum (a + kb)^2(b + kc) + \sum (a + kb)(b + kc)^2\right] - \frac{18}{k + 1}\left[\sum (a + kb)(b + kc)\right]\prod (a + kb) = R(a, b, c),$$

nên:

$$\begin{aligned}
\frac{k + 1}{2}f'(-c_1) &= \frac{k + 1}{2}R(u, v, 0) \\
&\ge (4u^5 + 31u^4 v + 40u^3 v^2 - 36u^2 v^3 - 3u v^4 + 4v^5)k^2 \\
&\quad + (-3u^5 - 41u^4 v - 76u^3 v^2 + 38u^2 v^3 + 10u v^4 - 3v^5)k \\
&\quad + u^5 + 15u^4 v + 30u^3 v^2 - 8u^2 v^3 - 2u v^4 + v^5.
\end{aligned}$$

Biểu thức cuối là tam thức bậc hai theo $$k$$ có hệ số cao nhất và hệ số tự do không âm, với biệt thức:

$$\Delta = -7u^{10} - 118u^9 v - 363u^8 v^2 + 156u^7 v^3 + 996u^6 v^4 - 582u^5 v^5 - 666u^4 v^6 + 192u^3 v^7 + 120u^2 v^8 - 16u v^9 - 7v^{10} \le 0.$$

Như vậy $$f'(-c_1) \ge 0$$, suy ra $$f(x) \ge f(-c_1)$$ với mọi $$x > -c_1$$. Ta chỉ cần chứng minh $$f(-c_1) \ge 0$$, hay $$A(u, v, 0) \ge 0$$.

Với $$uv = 0$$, bất đẳng thức hiển nhiên đúng. Với $$uv > 0$$, bất đẳng thức $$A(u, v, 0) \ge 0$$ tương đương với:

$$uv\left[\frac{1}{(u + kv)^2} + \frac{1}{k^2 u^2} + \frac{1}{v^2}\right] \ge \frac{9}{(k + 1)^2}. \qquad (9)$$

Sử dụng bất đẳng thức AM-GM, ta có:

$$\begin{aligned}
\frac{1}{(u + kv)^2} + \frac{1}{k^2 u^2} + \frac{1}{v^2} &= \frac{1}{(u + kv)^2} + \frac{(u + kv)^2}{(k + 1)^4 u^2 v^2} + \left[\frac{1}{k^2} - \frac{k^2}{(k + 1)^4}\right]\frac{1}{u^2} + \left[1 - \frac{1}{(k + 1)^4}\right]\frac{1}{v^2} - \frac{2k}{(k + 1)^4 uv} \\
&\ge \left[\frac{2}{(k + 1)^2} + 2\sqrt{\left[\frac{1}{k^2} - \frac{k^2}{(k + 1)^4}\right]\left[1 - \frac{1}{(k + 1)^4}\right]} - \frac{2k}{(k + 1)^4}\right]\frac{1}{uv}.
\end{aligned}$$

Như vậy, để chứng minh $$(9)$$, ta sẽ chứng minh:

$$2\sqrt{\left[\frac{1}{k^2} - \frac{k^2}{(k + 1)^4}\right]\left[1 - \frac{1}{(k + 1)^4}\right]} - \frac{2k}{(k + 1)^4} \ge \frac{7}{(k + 1)^2},$$

hay

$$2\sqrt{(k + 2)(2k + 1)(k^2 + 2k + 2)(2k^2 + 2k + 1)} \ge \sqrt{k}(7k^2 + 16k + 7).$$

Bất đẳng thức cuối đúng vì $$\mathrm{VT}^2 - \mathrm{VP}^2 = (16k^2 + 39k + 16)(k^2 - 1)^2 \ge 0$$. Như vậy $$f(x) \ge f(-c_1) \ge 0$$. Bất đẳng thức $$(4)$$ được chứng minh xong.

## 4. Lời bình

Có thể thấy lời giải trên mặc dù đã giải quyết được trọn vẹn bài toán 4, nhưng lời giải vẫn quá phức tạp và cần sử dụng rất nhiều tính toán. Chúng tôi hy vọng trong thời gian tới sẽ có những lời giải gọn đẹp hơn cho bài toán này.

## Tài liệu tham khảo

1. Ji Chen, *Problem 1940*, Crux Mathematicorum, 1994.
2. Topic *"Famous 1996 Iran Inequality"*, Art of Problem Solving.
3. Topic *"Super hard inequality of Hungkhtn"*, Art of Problem Solving.
