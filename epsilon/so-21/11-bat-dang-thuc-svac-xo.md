---
layout: epsilon_article
issue_slug: "so-21"
slug: "11-bat-dang-thuc-svac-xo"
section: "TOÁN OLYMPIC"
title: "Bất đẳng thức Svac-xơ"
author: "Nguyễn Song Thiên Long (THPT chuyên Bến Tre, Bến Tre)"
pages: "131–146"
year: 2022
lang: vi
permalink: /epsilon/so-21/11-bat-dang-thuc-svac-xo/
---

**Tóm tắt.** Bất đẳng thức luôn là một chủ đề hay và phổ biến trong các đề thi Olympic, đi cùng với đó là việc sử dụng các bất đẳng thức kinh điển cũng như các kĩ thuật biến đổi. Trong bài viết này, tôi xin giới thiệu về ứng dụng của bất đẳng thức *Svac-xơ*, một hệ quả của bất đẳng thức *Cauchy-Schwarz* trong việc giải các bài bất đẳng thức, khá đơn giản nhưng lại vô cùng hữu ích trong một số tình huống. Bất đẳng thức *Svac-xơ* có thể được áp dụng trực tiếp hoặc thông qua một số phép biến đổi và bất đẳng thức khác.

---

## 1. Giới thiệu

### 1.1. Kí hiệu trong bài viết

$$\sum$$ (hay $$\sum_{cyc}$$ với *cyc* là viết tắt của *cyclic*): tổng tuần hoàn. VD: $$\sum ab = ab + bc + ca$$

$$LHS$$ (*Left hand side*): vế trái.

### 1.2. Tên gọi

Có rất nhiều tên gọi cho bất đẳng thức này như: *Cauchy-Schwarz dạng Engle*, *Bunyakovsky dạng phân thức*, *bất đẳng thức cộng mẫu*, *AM-GM dạng cộng mẫu*, *Engle*, ... Trong bài viết này, tôi xin được gọi là bất đẳng thức *Svac-xơ*, cách đọc theo tiếng Đức của *Schwarz*[^1].

Thực chất, bất đẳng thức *Svac-xơ* là một hệ quả của bất đẳng thức *Cauchy-Schwarz* (hay còn gọi là bất đẳng thức *Bunyakovsky*).

[^1]: Karl Hermann Amandus Schwarz (25/1/1843-30/11/1921), là một nhà toán học người Đức.

### 1.3. Phát biểu

**(1) Dạng tổng quát:**

Cho hai dãy số thực $$(a_1, a_2, \dots, a_n)$$ và $$(b_1, b_2, \dots, b_n > 0)$$ thì ta luôn có

$$
\frac{a_1^2}{b_1} + \frac{a_2^2}{b_2} + \dots + \frac{a_n^2}{b_n} \geqslant \frac{(a_1 + a_2 + \dots + a_n)^2}{b_1 + b_2 + \dots + b_n}.
$$

Đẳng thức xảy ra khi $$\frac{a_1}{b_1} = \frac{a_2}{b_2} = \dots = \frac{a_n}{b_n}$$.

**(2) Dạng cụ thể:**

- Cho $$x, y > 0$$, ta có $$\frac{a^2}{x} + \frac{b^2}{y} \geqslant \frac{(a+b)^2}{x+y}$$. Đẳng thức xảy ra khi $$\frac{a}{x} = \frac{b}{y}$$.
- Cho $$x, y, z > 0$$, ta có $$\frac{a^2}{x} + \frac{b^2}{y} + \frac{c^2}{z} \geqslant \frac{(a+b+c)^2}{x+y+z}$$. Đẳng thức xảy ra khi $$\frac{a}{x} = \frac{b}{y} = \frac{c}{z}$$.

### 1.4. Chứng minh

**Cách 1.**

Cho $$a, b, x, y$$ là các số thực và $$x, y > 0$$. Khi đó

$$
\frac{a^2}{x} + \frac{b^2}{y} \geqslant \frac{(a+b)^2}{x+y}. \tag{1}
$$

Thật vậy, (1) được viết lại thành

$$
a^2 y(x+y) + b^2 x(x+y) \geqslant (a+b)^2 xy \Leftrightarrow (ay - bx)^2 \geqslant 0 \text{ (hiển nhiên)}
$$

Đẳng thức xảy ra khi và chỉ khi $$\frac{a}{x} = \frac{b}{y}$$. Vậy (1) được chứng minh.

Với 6 số $$a, b, c, x, y, z$$ là các số thực và $$x, y, z > 0$$. Áp dụng (1) hai lần ta có

$$
\frac{a^2}{x} + \frac{b^2}{y} + \frac{c^2}{z} \geqslant \frac{(a+b)^2}{x+y} + \frac{c^2}{z} \geqslant \frac{(a+b+c)^2}{x+y+z}
$$

Bằng phép qui nạp toán học với $$a_1, a_2, \dots, a_n$$ là các số thực bất kì và $$b_1, b_2, \dots, b_n$$ là các số thực dương, ta chứng minh được

$$
\frac{a_1^2}{b_1} + \frac{a_2^2}{b_2} + \dots + \frac{a_n^2}{b_n} \geqslant \frac{(a_1 + a_2 + \dots + a_n)^2}{b_1 + b_2 + \dots + b_n}.
$$

Đẳng thức xảy ra khi và chỉ khi $$\frac{a_1}{b_1} = \frac{a_2}{b_2} = \dots = \frac{a_n}{b_n}$$.

**Cách 2.**

Áp dụng bất đẳng thức *Bunyakovsky* cho hai bộ số

$$
\left(\frac{a_1}{\sqrt{b_1}}, \ \frac{a_2}{\sqrt{b_2}}, \ \dots, \ \frac{a_n}{\sqrt{b_n}}\right), \qquad (\sqrt{b_1}, \ \sqrt{b_2}, \ \dots, \ \sqrt{b_n}),
$$

ta có

$$
\left(\frac{a_1^2}{b_1} + \frac{a_2^2}{b_2} + \dots + \frac{a_n^2}{b_n}\right)(b_1 + b_2 + \dots + b_n) \geqslant (a_1 + a_2 + \dots + a_n)^2
$$

$$
\Rightarrow \frac{a_1^2}{b_1} + \frac{a_2^2}{b_2} + \dots + \frac{a_n^2}{b_n} \geqslant \frac{(a_1 + a_2 + \dots + a_n)^2}{b_1 + b_2 + \dots + b_n}.
$$

Đẳng thức xảy ra khi và chỉ khi $$\frac{a_1}{b_1} = \frac{a_2}{b_2} = \dots = \frac{a_n}{b_n}$$.

### 1.5. Một số kết quả quen thuộc

- Cho $$a, b$$ là hai số thực. Khi đó $$2(a^2 + b^2) \geqslant (a+b)^2 \geqslant 4ab$$.
- Cho $$a, b, c$$ là các số thực. Khi đó $$3(a^2 + b^2 + c^2) \geqslant (a+b+c)^2 \geqslant 3(ab + bc + ca)$$.
- Cho $$a, b$$ là hai số thực dương. Khi đó $$\frac{1}{a} + \frac{1}{b} \geqslant \frac{4}{a+b}$$.
- Cho $$a, b, c$$ là các số thực dương. Khi đó $$\frac{1}{a} + \frac{1}{b} + \frac{1}{c} \geqslant \frac{9}{a+b+c}$$.
- Cho $$a, b, c$$ là ba số thực dương. Khi đó $$\frac{a}{b+c} + \frac{b}{a+c} + \frac{c}{a+b} \geqslant \frac{3}{2}$$. (BĐT Nesbitt)[^2]

[^2]: Hiện nay có hơn 49 cách chứng minh bất đẳng thức Nesbitt.

---

## 2. Ứng dụng bất đẳng thức Svac-xơ vào một số bài toán

**Bài toán 1 (Russia 1990).** *Cho $$n$$ số thực dương $$a_1, a_2, \dots, a_n$$, thỏa mãn $$a_1 + a_2 + \dots + a_n = 1$$. Chứng minh rằng*

$$
\frac{a_1^2}{a_1 + a_2} + \frac{a_2^2}{a_2 + a_3} + \dots + \frac{a_n^2}{a_n + a_1} \geqslant \frac{1}{2}
$$

*Lời giải.* Áp dụng bất đẳng thức *Svac-xơ*, ta có

$$
\frac{a_1^2}{a_1 + a_2} + \frac{a_2^2}{a_2 + a_3} + \dots + \frac{a_n^2}{a_n + a_1} \geqslant \frac{(a_1 + a_2 + \dots + a_n)^2}{2(a_1 + a_2 + \dots + a_n)} = \frac{1}{2}
$$

Đẳng thức xảy ra khi $$a_1 = a_2 = \dots = a_n = \frac{1}{n}$$. $$\square$$

**Bài toán 2.** *Cho các số thực dương $$a, b, c$$. Chứng minh rằng*

$$
\frac{a^3}{a^2 + ab + b^2} + \frac{b^3}{b^2 + bc + c^2} + \frac{c^3}{c^2 + ca + a^2} \geqslant \frac{a+b+c}{3}
$$

*Lời giải.* Ta tìm cách đưa vế trái về dạng dùng được bất đẳng thức *Svac-xơ*

$$
\begin{aligned}
LHS &= \frac{a^3}{a^2 + ab + b^2} + \frac{b^3}{b^2 + bc + c^2} + \frac{c^3}{c^2 + ca + a^2} \\
&= \frac{a^4}{a(a^2 + ab + b^2)} + \frac{b^4}{b(b^2 + bc + c^2)} + \frac{c^4}{c(c^2 + ca + a^2)} \\
&\geqslant \frac{(a^2 + b^2 + c^2)^2}{a^3 + b^3 + c^3 + ab(a+b) + bc(b+c) + ca(c+a)}
\end{aligned}
$$

Vì $$a^3 + b^3 + c^3 + ab(a+b) + bc(b+c) + ca(c+a) = (a+b+c)(a^2 + b^2 + c^2)$$ nên

$$
LHS \geqslant \frac{(a^2 + b^2 + c^2)^2}{(a+b+c)(a^2 + b^2 + c^2)} = \frac{a^2 + b^2 + c^2}{a+b+c}
$$

Ta cần chứng minh

$$
\frac{a^2 + b^2 + c^2}{a+b+c} \geqslant \frac{a+b+c}{3} \tag{2}
$$

Thật vậy

$$
\begin{aligned}
(2) &\Leftrightarrow 3(a^2 + b^2 + c^2) \geqslant (a+b+c)^2 \\
&\Leftrightarrow 2a^2 + 2b^2 + 2c^2 - 2ab - 2bc - 2ca \geqslant 0 \\
&\Leftrightarrow (a-b)^2 + (b-c)^2 + (c-a)^2 \geqslant 0 \text{ (luôn đúng)}
\end{aligned}
$$

Đẳng thức xảy ra khi $$a = b = c$$. $$\square$$

**Bài toán 3 (IMO 1995).** *Cho các số thực dương $$a, b, c$$ thỏa mãn $$abc = 1$$. Chứng minh rằng*

$$
\frac{1}{a^3(b+c)} + \frac{1}{b^3(c+a)} + \frac{1}{c^3(a+b)} \geqslant \frac{3}{2}
$$

*Lời giải.* Áp dụng bất đẳng thức *Svac-xơ*, ta có

$$
\begin{aligned}
LHS &= \frac{1}{a^3(b+c)} + \frac{1}{b^3(c+a)} + \frac{1}{c^3(a+b)} \\
&= \frac{\frac{1}{a^2}}{a(b+c)} + \frac{\frac{1}{b^2}}{b(c+a)} + \frac{\frac{1}{c^2}}{c(a+b)} \geqslant \frac{\left(\frac{1}{a} + \frac{1}{b} + \frac{1}{c}\right)^2}{2(ab + bc + ca)} = \frac{(ab + bc + ca)^2}{2(ab + bc + ca)}
\end{aligned}
$$

Suy ra $$LHS \geqslant \frac{ab + bc + ca}{2}$$. Áp dụng bất đẳng thức *AM-GM*, ta có

$$
LHS \geqslant \frac{ab + bc + ca}{2} \geqslant \frac{3\sqrt[3]{(abc)^2}}{2} = \frac{3}{2}
$$

Đẳng thức xảy ra khi $$a = b = c = 1$$. $$\square$$

Sau đây là một mở rộng của bài toán trên. Bài toán đã được đăng trên *Tạp chí Toán học và tuổi trẻ* chỉ với trường hợp $$k$$ là số nguyên lớn hơn 1.

**Bài toán 4 (Ngô Văn Thái).** *Cho ba số thực dương $$a, b, c$$ thỏa mãn $$abc = 1$$ và $$k \geqslant 2$$. Chứng minh rằng*

$$
\frac{1}{a^k(b+c)} + \frac{1}{b^k(c+a)} + \frac{1}{c^k(a+b)} \geqslant \frac{3}{2}
$$

*Lời giải.* Đặt vế trái của bài toán là $$J$$. Vì $$a, b, c > 0, abc = 1$$ nên

$$
J = \frac{\left(\frac{1}{a}\right)^{k-1}}{ab+ac} + \frac{\left(\frac{1}{b}\right)^{k-1}}{bc+ba} + \frac{\left(\frac{1}{c}\right)^{k-1}}{ca+cb} = \frac{\left(\frac{1}{a}\right)^{k-1}}{\frac{1}{b}+\frac{1}{c}} + \frac{\left(\frac{1}{b}\right)^{k-1}}{\frac{1}{c}+\frac{1}{a}} + \frac{\left(\frac{1}{c}\right)^{k-1}}{\frac{1}{a}+\frac{1}{b}}
$$

Khi $$k = 2$$ thì $$J = \frac{\frac{1}{a}}{\frac{1}{b}+\frac{1}{c}} + \frac{\frac{1}{b}}{\frac{1}{c}+\frac{1}{a}} + \frac{\frac{1}{c}}{\frac{1}{a}+\frac{1}{b}} \geqslant \frac{3}{2}$$ (BĐT Nesbitt).

Khi $$k > 2$$, không mất tính tổng quát $$0 < a \leqslant b \leqslant c$$, suy ra

$$
\left(\frac{1}{a}\right)^{k-2} \geqslant \left(\frac{1}{b}\right)^{k-2} \geqslant \left(\frac{1}{c}\right)^{k-2} > 0; \ \frac{\frac{1}{a}}{\frac{1}{b}+\frac{1}{c}} \geqslant \frac{\frac{1}{b}}{\frac{1}{c}+\frac{1}{a}} \geqslant \frac{\frac{1}{c}}{\frac{1}{a}+\frac{1}{b}} > 0
$$

Theo bất đẳng thức *Chebyshev*

$$
J \geqslant \frac{1}{3}\left(\frac{\frac{1}{a}}{\frac{1}{b}+\frac{1}{c}} + \frac{\frac{1}{b}}{\frac{1}{c}+\frac{1}{a}} + \frac{\frac{1}{c}}{\frac{1}{a}+\frac{1}{b}}\right)\left[\left(\frac{1}{a}\right)^{k-2} + \left(\frac{1}{b}\right)^{k-2} + \left(\frac{1}{c}\right)^{k-2}\right]
$$

Mà theo bất đẳng thức *Nesbitt* thì

$$
\frac{\frac{1}{a}}{\frac{1}{b}+\frac{1}{c}} + \frac{\frac{1}{b}}{\frac{1}{c}+\frac{1}{a}} + \frac{\frac{1}{c}}{\frac{1}{a}+\frac{1}{b}} \geqslant \frac{3}{2}
$$

Mặt khác, theo bất đẳng thức *AM-GM*, ta được

$$
\left(\frac{1}{a}\right)^{k-2} + \left(\frac{1}{b}\right)^{k-2} + \left(\frac{1}{c}\right)^{k-2} \geqslant 3\sqrt[3]{\left(\frac{1}{abc}\right)^{k-2}} = 3
$$

Suy ra $$J \geqslant \frac{1}{3} \cdot \frac{3}{2} \cdot 3 = \frac{3}{2}$$. Đẳng thức xảy ra khi $$a = b = c = 1$$. $$\square$$

**Bài toán 5 (Đại học Sư phạm).** *Cho $$a, b, c$$ là các số thực dương. Chứng minh rằng*

$$
\left(\frac{a}{a+2b}\right)^2 + \left(\frac{b}{b+2c}\right)^2 + \left(\frac{c}{c+2a}\right)^2 \geqslant \frac{1}{3}
$$

*Lời giải.* Áp dụng bất đẳng thức *Bunyakovsky*, ta có

$$
(a + 2b)^2 \leqslant 3(a^2 + 2b^2)
$$

Do đó, ta cần chứng minh

$$
\frac{a^2}{a^2 + 2b^2} + \frac{b^2}{b^2 + 2c^2} + \frac{c^2}{c^2 + 2a^2} \geqslant 1
$$

Áp dụng bất đẳng thức *Svac-xơ*, ta được

$$
\frac{a^2}{a^2 + 2b^2} + \frac{b^2}{b^2 + 2c^2} + \frac{c^2}{c^2 + 2a^2} \geqslant \frac{(a^2 + b^2 + c^2)^2}{a^2(a^2 + 2b^2) + b^2(b^2 + 2c^2) + c^2(c^2 + 2a^2)} = 1
$$

Đẳng thức xảy ra khi $$a = b = c$$. $$\square$$

**Bài toán 6 (Thổ Nhĩ Kì 2011).** *Cho các số thực dương $$a, b, c$$ thỏa mãn $$a^2 + b^2 + c^2 \geqslant 3$$. Chứng minh rằng*

$$
\frac{(a+1)(b+2)}{(b+1)(b+5)} + \frac{(b+1)(c+2)}{(c+1)(c+5)} + \frac{(c+1)(a+2)}{(a+1)(a+5)} \geqslant \frac{3}{2}
$$

*Lời giải.* Áp dụng bất đẳng thức *AM-GM*, ta có

$$
(b+1)(b+5) = \frac{3(b+1)(b+5)}{3} \leqslant \frac{[3(b+1) + (b+5)]^2}{12} = \frac{4(b+2)^2}{3}
$$

Do đó

$$
\frac{(a+1)(b+2)}{(b+1)(b+5)} \geqslant \frac{3}{4} \cdot \frac{a+1}{b+2}
$$

Tương tự với hai bất đẳng thức còn lại, ta cần chứng minh

$$
\frac{a+1}{b+2} + \frac{b+1}{c+2} + \frac{c+1}{a+2} \geqslant 2
$$

Áp dụng bất đẳng thức *Svac-xơ*, ta có

$$
\begin{aligned}
\frac{a+1}{b+2} + \frac{b+1}{c+2} + \frac{c+1}{a+2} &\geqslant \frac{(a+1+b+1+c+1)^2}{(a+1)(b+2) + (b+1)(c+2) + (c+1)(a+2)} \\
&= \frac{(a+b+c+3)^2}{ab+bc+ca + 3(a+b+c) + 6}
\end{aligned}
$$

Mặt khác

$$
(a+b+c+3)^2 - 2[ab+bc+ca + 3(a+b+c) + 6] = a^2 + b^2 + c^2 - 3 \geqslant 0
$$

Vậy ta suy ra được điều phải chứng minh. Đẳng thức xảy ra khi $$a = b = c = 1$$. $$\square$$

**Bài toán 7.** *Cho ba số thực dương $$a, b, c$$ thỏa mãn $$abc = 1$$. Chứng minh rằng*

$$
\frac{a^4}{(a+b)^2(a+c)} + \frac{b^4}{(b+c)^2(b+a)} + \frac{c^4}{(c+a)^2(c+b)} \geqslant \frac{3}{8}
$$

*Lời giải.* Áp dụng bất đẳng thức *Svac-xơ*, ta có

$$
\sum \frac{a^4}{(a+b)^2(a+c)} \geqslant \frac{\left(\sum \frac{a^2}{a+b}\right)^2}{2(a+b+c)} \tag{3}
$$

Mặt khác, áp dụng bất đẳng thức *Svac-xơ*, ta có

$$
\sum \frac{a^2}{a+b} \geqslant \frac{(a+b+c)^2}{2(a+b+c)} = \frac{a+b+c}{2} \tag{4}
$$

Từ (3) và (4) ta suy ra được

$$
\sum \frac{a^4}{(a+b)^2(a+c)} \geqslant \frac{\left(\frac{a+b+c}{2}\right)^2}{2(a+b+c)} = \frac{a+b+c}{8} \geqslant \frac{3\sqrt[3]{abc}}{8} = \frac{3}{8}.
$$

Đẳng thức xảy ra khi $$a = b = c = 1$$. $$\square$$

**Bài toán 8 (Samin Riasa).** *Cho $$a, b, c$$ là độ dài ba cạnh của một tam giác. Chứng minh rằng*

$$
\frac{a}{3a-b+c} + \frac{b}{3b-c+a} + \frac{c}{3c-a+b} \geqslant 1
$$

*Lời giải.* Ta có

$$
4\sum \frac{a}{3a-b+c} = \sum \frac{4a}{3a-b+c} = 3 + \sum \frac{a+b-c}{3a-b+c}
$$

Áp dụng bất đẳng thức *Svac-xơ*, ta được

$$
\sum \frac{a+b-c}{3a-b+c} = \sum \frac{(a+b-c)^2}{(a+b-c)(3a-b+c)} \geqslant \frac{(a+b+c)^2}{\sum (a+b-c)(3a-b+c)} = 1
$$

Vậy ta suy ra được điều phải chứng minh. Đẳng thức xảy ra khi $$a = b = c$$. $$\square$$

**Bài toán 9 (Phạm Kim Hùng).** *Cho $$a, b, c$$ là các số thực không âm. Chứng minh rằng*

$$
\frac{a^2 - bc}{2a^2 + b^2 + c^2} + \frac{b^2 - ca}{2b^2 + c^2 + a^2} + \frac{c^2 - ab}{2c^2 + a^2 + b^2} \geqslant 0
$$

*Lời giải.* Ta để ý rằng

$$
1 - \frac{2(c^2 - ab)}{2c^2 + a^2 + b^2} = \frac{(a+b)^2}{2c^2 + a^2 + b^2}.
$$

Do đó, bất đẳng thức cần chứng minh trở thành

$$
\sum \frac{(a+b)^2}{a^2 + b^2 + 2c^2} \leqslant 3 \tag{5}
$$

Áp dụng bất đẳng thức *Svac-xơ*, ta có

$$
\frac{(a+b)^2}{a^2 + b^2 + 2c^2} \leqslant \frac{a^2}{a^2 + c^2} + \frac{b^2}{b^2 + c^2}
$$

Như vậy

$$
LHS(5) \leqslant \sum \frac{a^2}{a^2 + c^2} + \sum \frac{b^2}{b^2 + c^2} = 3
$$

Vậy ta có điều phải chứng minh. Đẳng thức xảy ra khi $$a = b = c$$ hoặc $$a = b, c = 0$$ và các hoán vị của nó. $$\square$$

**Bài toán 10.** *Cho $$a, b, c$$ là các số thực dương. Chứng minh rằng*

$$
\frac{(a+b)a^3}{a^2 + ab + b^2} + \frac{(b+c)b^3}{b^2 + bc + c^2} + \frac{(c+a)c^3}{c^2 + ca + a^2} \geqslant \frac{2}{9}(a+b+c)^2
$$

*Lời giải.* Áp dụng bất đẳng thức *Bunyakovsky*, ta có

$$
\left[\sum \frac{(a+b)a^3}{a^2 + ab + b^2}\right]\left[\sum \frac{a(a^2 + ab + b^2)}{a+b}\right] \geqslant (a^2 + b^2 + c^2)^2
$$

Mặt khác, ta có

$$
\sum \frac{a(a^2 + ab + b^2)}{a+b} = \sum a(a+b) - \sum \frac{a^2 b}{a+b}
$$

Áp dụng bất đẳng thức *Svac-xơ*, ta được

$$
\sum \frac{a^2 b}{a+b} = \sum \frac{a^2 b^2}{ab + b^2} \geqslant \frac{(ab + bc + ca)^2}{\sum a^2 + \sum ab}
$$

Vì vậy

$$
\sum \frac{a(a^2 + ab + b^2)}{a+b} = \sum a(a+b) - \sum \frac{a^2 b}{a+b} \leqslant \sum a(a+b) - \frac{(ab + bc + ca)^2}{\sum a^2 + \sum ab} = \frac{\sum a^2 \left(\sum a\right)^2}{\sum a^2 + \sum ab}
$$

Do đó

$$
\begin{aligned}
LHS &\geqslant \frac{(a^2 + b^2 + c^2)^2}{\sum \frac{a(a^2 + ab + b^2)}{a+b}} \geqslant \frac{\left(\sum a^2 + \sum ab\right)\sum a^2}{\left(\sum a\right)^2} \\
&\geqslant \frac{\left(\sum a^2 + \sum ab\right)\left(\sum a\right)^2}{3\left(\sum a\right)^2} = \frac{1}{3}\left(\sum a^2 + \sum ab\right) \geqslant \frac{2}{9}(a+b+c)^2
\end{aligned}
$$

Đẳng thức xảy ra khi $$a = b = c$$. $$\square$$

**Bài toán 11 (Japan TST 2004).** *Cho $$a, b, c$$ là các số thực dương thỏa $$a + b + c = 1$$. Chứng minh rằng*

$$
\frac{1+a}{1-a} + \frac{1+b}{1-b} + \frac{1+c}{1-c} \leqslant \frac{2a}{b} + \frac{2b}{c} + \frac{2c}{a}
$$

*Lời giải.* Ta viết lại bất đẳng thức cần chứng minh dưới dạng

$$
\frac{3}{2} + \sum \frac{a}{b+c} \leqslant \sum \frac{a}{b} \Leftrightarrow \sum\left(\frac{a}{b} - \frac{a}{b+c}\right) \geqslant \frac{3}{2} \Leftrightarrow \sum \frac{ac}{b(b+c)} \geqslant \frac{3}{2}
$$

Áp dụng bất đẳng thức *Svac-xơ*, ta có

$$
\sum \frac{ac}{b(b+c)} = \sum \frac{a^2 c^2}{abc(b+c)} \geqslant \frac{(ab + bc + ca)^2}{2abc(a+b+c)}
$$

Ta cần chứng minh $$(ab + bc + ca)^2 \geqslant 3abc(ab + bc + ca)$$. Thật vậy,

$$
\begin{aligned}
(ab + bc + ca)^2 &= (ab)^2 + (bc)^2 + (ca)^2 + 2abc(a+b+c) \\
&\geqslant ab \cdot bc + bc \cdot ca + ca \cdot ab + 2abc(a+b+c) \\
&= 3abc(a+b+c)
\end{aligned}
$$

Đẳng thức xảy ra khi $$a = b = c = \frac{1}{3}$$. $$\square$$

**Bài toán 12 (China MO 2007).** *Cho $$a, b, c$$ là các số thực dương thỏa mãn $$abc = 1$$. Chứng minh rằng*

$$
\frac{a^k}{a+b} + \frac{b^k}{b+c} + \frac{c^k}{c+a} \geqslant \frac{3}{2}, \ \forall k \geqslant 2
$$

*(Chú ý: trong bản gốc in nhầm mẫu phân thức giữa là $$c+a$$.)*

*Lời giải.* Với giả thiết đã cho, áp dụng bất đẳng thức *Svac-xơ*, ta có

$$
LHS \geqslant \frac{\left(a^{\frac{k}{2}} + b^{\frac{k}{2}} + c^{\frac{k}{2}}\right)^2}{2(a+b+c)}
$$

Không mất tính tổng quát, giả sử

$$
a \geqslant b \geqslant c > 0 \Rightarrow a^{\frac{k-2}{2}} \geqslant b^{\frac{k-2}{2}} \geqslant c^{\frac{k-2}{2}}, \ \forall k \geqslant 2.
$$

Theo bất đẳng thức *Chebyshev* thì

$$
a^{\frac{k}{2}} + b^{\frac{k}{2}} + c^{\frac{k}{2}} \geqslant \frac{1}{3}(a+b+c)\left(a^{\frac{k-2}{2}} + b^{\frac{k-2}{2}} + c^{\frac{k-2}{2}}\right)
$$

Mặt khác, theo bất đẳng thức *AM-GM* và $$abc = 1$$, ta được

$$
a + b + c \geqslant 3\sqrt[3]{abc} = 3; \ a^{\frac{k-2}{2}} + b^{\frac{k-2}{2}} + c^{\frac{k-2}{2}} \geqslant 3\sqrt[3]{(abc)^{\frac{k-2}{2}}} = 3
$$

Suy ra

$$
LHS \geqslant \frac{\left(a^{\frac{k}{2}} + b^{\frac{k}{2}} + c^{\frac{k}{2}}\right)^2}{2(a+b+c)} \geqslant \frac{(a+b+c)^2\left(a^{\frac{k-2}{2}} + b^{\frac{k-2}{2}} + c^{\frac{k-2}{2}}\right)^2}{18(a+b+c)} \geqslant \frac{3 \cdot 9}{18} = \frac{3}{2}
$$

Vậy ta có điều phải chứng minh. Đẳng thức xảy ra khi $$a = b = c = 1$$. $$\square$$

**Bài toán 13 (Bất đẳng thức Vasile Cirtoaje).** *Cho $$a, b, c$$ là ba số thực dương. Chứng minh rằng*

$$
\frac{a^2}{a^2 + ab + b^2} + \frac{b^2}{b^2 + bc + c^2} + \frac{c^2}{c^2 + ca + a^2} \geqslant 1 \tag{6}
$$

*Lời giải.* Áp dụng bất đẳng thức *Svac-xơ*, ta có

$$
\begin{aligned}
\frac{a^2}{a^2 + ab + b^2} + \frac{c^2}{c(a+b+c)} &\geqslant \frac{(a+c)^2}{a^2 + b^2 + c^2 + ab + bc + ca} \\
\frac{b^2}{b^2 + bc + c^2} + \frac{a^2}{a(a+b+c)} &\geqslant \frac{(b+a)^2}{a^2 + b^2 + c^2 + ab + bc + ca} \\
\frac{c^2}{c^2 + ca + a^2} + \frac{b^2}{b(a+b+c)} &\geqslant \frac{(c+b)^2}{a^2 + b^2 + c^2 + ab + bc + ca}
\end{aligned}
$$

Cộng vế theo vế của ba bất đẳng thức trên, ta được

$$
\frac{a^2}{a^2 + ab + b^2} + \frac{b^2}{b^2 + bc + c^2} + \frac{c^2}{c^2 + ca + a^2} \geqslant \frac{(a+b)^2 + (b+c)^2 + (c+a)^2}{a^2 + b^2 + c^2 + ab + bc + ca} - \frac{a^2 + b^2 + c^2}{a+b+c} \cdot \dots
$$

*(Cụ thể hơn: $$\frac{a}{a+b+c} + \frac{b}{a+b+c} + \frac{c}{a+b+c} = 1$$, nên $$\frac{(a+b)^2+(b+c)^2+(c+a)^2}{a^2+b^2+c^2+ab+bc+ca} - 1 = \frac{a^2+b^2+c^2+ab+bc+ca}{a^2+b^2+c^2+ab+bc+ca} = 1$$).*

Vậy ta có điều phải chứng minh. Đẳng thức xảy ra khi $$a = b = c$$. $$\square$$

**Nhận xét.** Từ bất đẳng thức (6), ta đưa về bất đẳng thức tương đương

$$
\frac{1}{1 + \frac{b}{a} + \left(\frac{b}{a}\right)^2} + \frac{1}{1 + \frac{c}{b} + \left(\frac{c}{b}\right)^2} + \frac{1}{1 + \frac{a}{c} + \left(\frac{a}{c}\right)^2} \geqslant 1
$$

Bây giờ ta đặt $$x = \frac{b}{a}, y = \frac{c}{b}, z = \frac{a}{c}$$ thì (6) được phát biểu dưới dạng mới sau đây:

*Cho $$x, y, z$$ là ba số thực dương thỏa mãn $$xyz = 1$$. Chứng minh rằng*

$$
\frac{1}{x^2 + x + 1} + \frac{1}{y^2 + y + 1} + \frac{1}{z^2 + z + 1} \geqslant 1
$$

**Bài toán 14 (Nguyễn Văn Thạch).** *Cho ba số thực dương $$a, b, c$$. Chứng minh rằng*

$$
\frac{a^3}{a^3 + abc + b^3} + \frac{b^3}{b^3 + abc + c^3} + \frac{c^3}{c^3 + abc + a^3} \geqslant 1
$$

*Lời giải.* Bất đẳng thức thuần nhất nên ta chuẩn hóa $$abc = 1$$.

Đặt $$a = \sqrt[3]{\frac{x}{y}}, \ b = \sqrt[3]{\frac{y}{z}}, \ c = \sqrt[3]{\frac{z}{x}}$$ với mọi $$x, y, z > 0$$. Ta có

$$
\frac{a^3}{a^3 + abc + b^3} = \frac{\frac{x}{y}}{\frac{x}{y} + 1 + \frac{y}{z}} = \frac{x^2}{x^2 + xy + yz}
$$

Như vậy, bất đẳng thức cần chứng minh trở thành

$$
\frac{x^2}{x^2 + xy + yz} + \frac{y^2}{y^2 + yz + zx} + \frac{z^2}{z^2 + zx + xy} \geqslant 1
$$

Áp dụng bất đẳng thức *Svac-xơ*, ta có

$$
\frac{x^2}{x^2 + xy + yz} + \frac{y^2}{y^2 + yz + zx} + \frac{z^2}{z^2 + zx + xy} \geqslant \frac{(x+y+z)^2}{x^2 + y^2 + z^2 + 2(xy + yz + zx)} = 1
$$

Vậy ta có điều phải chứng minh. Đẳng thức xảy ra khi $$x = y = z$$ hay $$a = b = c = 1$$. $$\square$$

**Bài toán 15 (Phạm Kim Hùng).** *Cho $$a, b, c$$ là các số thực không âm. Chứng minh rằng*

$$
\frac{a^2}{a^2 + 2(a+b)^2} + \frac{b^2}{b^2 + 2(b+c)^2} + \frac{c^2}{c^2 + 2(c+a)^2} \geqslant \frac{1}{3}
$$

*Lời giải.* Đặt $$x = \frac{b}{a}, y = \frac{c}{b}, z = \frac{a}{c}$$. Ta cần chứng minh

$$
\sum \frac{1}{1 + 2(x+1)^2} \geqslant \frac{1}{3}
$$

Vì $$xyz = 1$$ nên tồn tại các số thực dương $$m, n, p$$ thỏa mãn

$$
x = \frac{np}{m^2}, \qquad y = \frac{mp}{n^2}, \qquad z = \frac{mn}{p^2}
$$

Bất đẳng thức cần chứng minh trở thành

$$
\sum \frac{m^4}{m^4 + 2(m^2 + np)^2} \geqslant \frac{1}{3} \tag{7}
$$

Áp dụng bất đẳng thức *Svac-xơ*, ta có

$$
LHS(7) \geqslant \frac{(m^2 + n^2 + p^2)^2}{m^4 + n^4 + p^4 + 2(m^2 + np)^2 + 2(n^2 + pm)^2 + 2(p^2 + mn)^2}
$$

Mặt khác,

$$
3\left(\sum m^2\right)^2 - \sum m^4 - 2\sum (m^2 + np)^2 = \sum m^2(n - p)^2 \geqslant 0
$$

Ta suy ra được điều phải chứng minh. Đẳng thức xảy ra khi $$a = b = c$$. $$\square$$

**Bài toán 16 (Lê Minh Cường).** *Cho $$k$$ và $$a, b, c$$ là các số thực dương thỏa mãn $$2k^2 \leqslant 2k + 1$$. Chứng minh rằng*

$$
\left(\frac{a}{ka+b}\right)^2 + \left(\frac{b}{kb+c}\right)^2 + \left(\frac{c}{kc+a}\right)^2 \geqslant \frac{3}{(k+1)^2}
$$

*Lời giải.* Đặt $$\frac{b}{a} = \frac{yz}{x^2}, \frac{c}{b} = \frac{zx}{y^2}, \frac{a}{c} = \frac{xy}{z^2}$$. Bất đẳng thức cần chứng minh trở thành

$$
\frac{x^4}{(kx^2 + yz)^2} + \frac{y^4}{(ky^2 + zx)^2} + \frac{z^4}{(kz^2 + xy)^2} \geqslant \frac{3}{(k+1)^2}
$$

Áp dụng bất đẳng thức *Svac-xơ*, ta có

$$
LHS \geqslant \frac{(x^2 + y^2 + z^2)^2}{(kx^2 + yz)^2 + (ky^2 + zx)^2 + (kz^2 + xy)^2}
$$

Ta cần chứng minh rằng

$$
(k+1)^2(x^2 + y^2 + z^2)^2 \geqslant 3\left[(kx^2 + yz)^2 + (ky^2 + zx)^2 + (kz^2 + xy)^2\right]
$$

Thật vậy,

$$
\begin{aligned}
&(k+1)^2(x^2 + y^2 + z^2)^2 \geqslant 3\left[(kx^2 + yz)^2 + (ky^2 + zx)^2 + (kz^2 + xy)^2\right] \\
\Leftrightarrow\ &(k+1)^2 \sum x^4 + 2(k+1)^2 \sum x^2 y^2 \geqslant 3k^2 \sum x^4 + 6kxyz \sum x + 3\sum x^2 y^2 \\
\Leftrightarrow\ &(2k + 1 - 2k^2)\sum x^4 + (2k^2 + 4k - 1)\sum x^2 y^2 \geqslant 6kxyz(x+y+z)
\end{aligned}
$$

Ta có

$$
\begin{aligned}
(2k + 1 - 2k^2)\sum x^4 + (2k^2 + 4k - 1)\sum x^2 y^2 &\geqslant (2k + 1 - 2k^2)\sum x^2 y^2 + (2k^2 + 4k - 1)\sum x^2 y^2 \\
&\geqslant 6k\sum x^2 y^2 \geqslant 6kxyz(x+y+z)
\end{aligned}
$$

Vậy ta có điều phải chứng minh. Đẳng thức xảy ra khi $$a = b = c$$. $$\square$$

**Bài toán 17 (Phạm Quốc Sang).** *Cho $$a, b, c$$ là các số thực dương và $$k \geqslant 2$$. Chứng minh rằng*

$$
\frac{a}{b^2 + kbc + c^2} + \frac{b}{c^2 + kca + a^2} + \frac{c}{a^2 + kab + b^2} \geqslant \frac{9}{(k+2)(a+b+c)}
$$

*Lời giải.* Đặt $$p = a+b+c, q = ab+bc+ca, r = abc$$. Vì vậy $$pq \geqslant 9r$$ và $$p^2 \geqslant 3q$$.

Áp dụng bất đẳng thức *Svac-xơ*, ta có

$$
\sum \frac{a}{b^2 + kbc + c^2} = \sum \frac{a^2}{ab^2 + kabc + ac^2} \geqslant \frac{(a+b+c)^2}{\sum ab(a+b) + 3kabc}
$$

Ta cần chứng minh

$$
\begin{aligned}
&\frac{(a+b+c)^2}{\sum ab(a+b) + 3kabc} \geqslant \frac{9}{(k+2)(a+b+c)} \\
\Leftrightarrow\ &(k+2)(a+b+c)^3 \geqslant 9(a+b+c)(ab+bc+ca) + 27(k-1)abc \\
\Leftrightarrow\ &(k+2)p^3 \geqslant 9pq + 27(k-1)r \\
\Leftrightarrow\ &p(k+2)(p^2 - 3q) \geqslant 0 \text{ (đúng)}
\end{aligned}
$$

Vậy ta có điều phải chứng minh. Đẳng thức xảy ra khi $$a = b = c$$. $$\square$$

**Bài toán 18.** *Cho các số thực dương $$a, b, c$$. Chứng minh rằng*

$$
\sqrt{a^2 + 2bc} + \sqrt{b^2 + 2ca} + \sqrt{c^2 + 2ab} \leqslant \sqrt{a^2 + b^2 + c^2} + 2\sqrt{ab + bc + ca}
$$

*Lời giải.* Đặt

$$
\begin{aligned}
A &= \sqrt{a^2 + 2bc}, \quad B = \sqrt{b^2 + 2ca}, \quad C = \sqrt{c^2 + 2ab}, \\
D &= \sqrt{a^2 + b^2 + c^2}, \quad E = \sqrt{ab + bc + ca}
\end{aligned}
$$

Bất đẳng thức cần chứng minh trở thành

$$
A + B + C \leqslant D + 2E,
$$

hay

$$
(D - A) + (D - B) + (D - C) \leqslant 2(D - E) \tag{8}
$$

Để ý rằng

$$
D - A = \frac{D^2 - A^2}{D + A} = \frac{(b-c)^2}{D + A},
$$

và

$$
2(D - E) = \frac{2(D^2 - E^2)}{D + E} = \frac{(b-c)^2 + (c-a)^2 + (a-b)^2}{D + E}.
$$

Ta có thể viết (8) dưới dạng

$$
\frac{(b-c)^2}{D+A} + \frac{(c-a)^2}{D+B} + \frac{(a-b)^2}{D+C} \geqslant \frac{(b-c)^2 + (c-a)^2 + (a-b)^2}{D+E}
$$

Nếu $$a = b = c$$, bất đẳng thức hiển nhiên đúng. Xét trường hợp ba số này không đồng thời bằng nhau. Áp dụng bất đẳng thức *Svac-xơ*, ta có

$$
\frac{(b-c)^2}{D+A} + \frac{(c-a)^2}{D+B} + \frac{(a-b)^2}{D+C} \geqslant \frac{\left[(b-c)^2 + (c-a)^2 + (a-b)^2\right]^2}{(b-c)^2(D+A) + (c-a)^2(D+B) + (a-b)^2(D+C)}
$$

Ta quy về chứng minh

$$
(b-c)^2(E - A) + (c-a)^2(E - B) + (a-b)^2(E - C) \geqslant 0
$$

Áp dụng bất đẳng thức *AM-GM*, ta được $$\frac{E}{2} + \frac{A^2}{2E} \geqslant A$$. Do đó

$$
\begin{aligned}
\sum\left[(b-c)^2(E - A)\right] &\geqslant \sum\left[(b-c)^2\left(\frac{E}{2} - \frac{A^2}{2E}\right)\right] \\
&= -\frac{1}{2E}\sum\left[(b-c)^2(a-b)(a-c)\right] \\
&= \frac{(a-b)(b-c)(c-a)}{2E}\sum(b-c) = 0
\end{aligned}
$$

Vậy ta có điều phải chứng minh. Đẳng thức xảy ra khi $$a = b$$, hoặc $$b = c$$, hoặc $$c = a$$. $$\square$$

**Bài toán 19 (Phạm Quốc Sang).** *Cho các số thực $$a, b, c$$ khác 0. Chứng minh rằng*

$$
\frac{a^2 + 3bc}{b^2 + c^2} + \frac{b^2 + 3ca}{c^2 + a^2} + \frac{c^2 + 3ab}{a^2 + b^2} \geqslant 0
$$

*Lời giải.* Theo nguyên lí Dirichlet, trong ba số thực $$a, b, c$$ khác 0 luôn tồn tại hai số cùng dấu. Không mất tính tổng quát, giả sử $$bc > 0$$. Sử dụng bất đẳng thức *Svac-xơ* và *AM-GM*, ta có

$$
\frac{b^2}{c^2+a^2} + \frac{c^2}{a^2+b^2} + \frac{a^2}{b^2+c^2} + \frac{2b^2 c^2}{(b^2+c^2)^2} \geqslant \frac{(b^2+c^2)^2}{2b^2 c^2 + a^2(b^2+c^2)} + \frac{2b^2 c^2 + a^2(b^2+c^2)}{(b^2+c^2)^2} \geqslant 2
$$

Ta cần chứng minh

$$
\begin{aligned}
&2 + \frac{3bc}{b^2+c^2} - \frac{2b^2 c^2}{(b^2+c^2)^2} + \frac{3ca}{c^2+a^2} + \frac{3ab}{a^2+b^2} \geqslant 0 \\
\Leftrightarrow\ &\left(\frac{3}{2} + \frac{3ca}{c^2+a^2}\right) + \left(\frac{3}{2} + \frac{3ab}{a^2+b^2}\right) \geqslant \left(1 - \frac{2bc}{b^2+c^2}\right) - \left[\frac{bc}{b^2+c^2} - \frac{2b^2 c^2}{(b^2+c^2)^2}\right] \\
\Leftrightarrow\ &\frac{(c+a)^2}{c^2+a^2} + \frac{(a+b)^2}{a^2+b^2} \geqslant \frac{2}{3} \cdot \frac{(b^2 - bc + c^2)(b-c)^2}{(b^2+c^2)^2}.
\end{aligned}
$$

Ta đi chứng minh dãy bất đẳng thức sau

$$
\frac{(c+a)^2}{c^2+a^2} + \frac{(a+b)^2}{a^2+b^2} \geqslant \frac{(b-c)^2}{(b+c)^2} \geqslant \frac{2}{3} \cdot \frac{(b^2 - bc + c^2)(b-c)^2}{(b^2+c^2)^2}
$$

Với bất đẳng thức bên trái, ta xét hai trường hợp sau.

1. $$a^2 \leqslant bc$$. Áp dụng bất đẳng thức *Svac-xơ*, ta có

$$
\begin{aligned}
\frac{(c+a)^2}{c^2+a^2} + \frac{(a+b)^2}{a^2+b^2} &\geqslant \frac{(c+a-a-b)^2}{(c^2+a^2) + (a^2+b^2)} = \frac{(b-c)^2}{2a^2 + b^2 + c^2} \\
&\geqslant \frac{(b-c)^2}{2bc + b^2 + c^2} = \frac{(b-c)^2}{(b+c)^2}
\end{aligned}
$$

2. $$a^2 > bc$$. Áp dụng bất đẳng thức *Svac-xơ*, ta có

$$
\begin{aligned}
\frac{(c+a)^2}{c^2+a^2} + \frac{(a+b)^2}{a^2+b^2} &\geqslant \frac{[b(c+a) - c(a+b)]^2}{b^2(c^2+a^2) + c^2(a^2+b^2)} \\
&= \frac{a^2(b-c)^2}{2b^2 c^2 + a^2(b^2+c^2)} \\
&\geqslant \frac{a^2(b-c)^2}{2a^2 bc + a^2(b^2+c^2)} = \frac{(b-c)^2}{(b+c)^2}
\end{aligned}
$$

Với bất đẳng thức thứ hai, ta viết dưới dạng sau

$$
3(b^2+c^2)^2 \geqslant 2(b^2 - bc + c^2)(b+c)^2
$$

Theo bất đẳng thức *AM-GM*, ta có

$$
\begin{aligned}
2(b^2 - bc + c^2)(b+c)^2 &\leqslant \frac{1}{4} \cdot \left[2(b^2 - bc + c^2) + (b+c)^2\right]^2 \\
&= \frac{9}{4}(b^2+c^2)^2 \leqslant 3(b^2+c^2)^2
\end{aligned}
$$

Ta thu được điều phải chứng minh. Đẳng thức xảy ra khi $$a = t, b = c = -t$$ và các hoán vị của nó, trong đó $$t$$ là một số thực khác 0. $$\square$$

---

## 3. Bài tập

**Bài tập 1.** Cho $$a, b, c, x, y, z$$ là các số thực sao cho

$$
(a+b+c)(x+y+z) = 3 \quad \text{và} \quad (a^2+b^2+c^2)(x^2+y^2+z^2) = 4
$$

Chứng minh rằng $$ax + by + cz \geqslant 0$$.

**Bài tập 2 (USAMO 2003).** Cho ba số thực dương $$a, b, c$$. Chứng minh rằng

$$
\frac{(2a+b+c)^2}{2a^2 + (b+c)^2} + \frac{(2b+c+a)^2}{2b^2 + (c+a)^2} + \frac{(2c+a+b)^2}{2c^2 + (a+b)^2} \leqslant 8
$$

**Bài tập 3 (Phạm Quốc Sang).** Cho $$a, b, c$$ là các số thực dương thỏa mãn $$ab + bc + ca = 3abc$$. Chứng minh rằng

$$
\frac{a+b}{a^2 + ab + b^2} + \frac{b+c}{b^2 + bc + c^2} + \frac{c+a}{c^2 + ca + a^2} \leqslant 2
$$

**Bài tập 4 (Chọn đội tuyển KHTN HN 2021).** Cho các số thực dương $$a, b, c$$. Chứng minh rằng

$$
\sqrt[3]{\frac{a^4}{b^2(a^2 - ab + b^2)}} + \sqrt[3]{\frac{b^4}{c^2(b^2 - bc + c^2)}} + \sqrt[3]{\frac{c^4}{a^2(c^2 - ca + a^2)}} \geqslant 3
$$

**Bài tập 5 (Trung Âu 2012).** Cho các số thực dương $$a, b, c$$ thỏa mãn $$abc = 1$$. Chứng minh

$$
\sqrt{9 + 16a^2} + \sqrt{9 + 16b^2} + \sqrt{9 + 16c^2} \geqslant 3 + 4(a+b+c)
$$

**Bài tập 6 (Vasile Cirtoaje, Crux).** Cho $$a, b, c, d$$ là bốn số thực dương thỏa mãn $$abcd = r^4 \geqslant 1$$. Chứng minh rằng

$$
\frac{ab+1}{a+1} + \frac{bc+1}{b+1} + \frac{cd+1}{c+1} + \frac{da+1}{d+1} \geqslant \frac{4(1+r^2)}{1+r}
$$

## Tài liệu tham khảo

[1] HOÀNG MINH QUÂN, *Ứng dụng bất đẳng thức Cauchy-Schwarz dạng Engle trong chứng minh bất đẳng thức*, Hà Nội, 2012.

[2] LÊ ANH VINH (CHỦ BIÊN), *Định hướng Bồi dưỡng học sinh năng khiếu Toán - Đại số*, Nhà xuất bản Đại học Quốc gia Hà Nội, 2021.

[3] LÊ HOÀNH PHÒ, VÀ TRẦN NAM DŨNG, *Tuyển chọn các chuyên đề toán phổ thông (Tập 2)*, Nhà xuất bản Đại học Quốc gia Hà Nội, 2020.

[4] NGUYỄN NGỌC SƠN, CHU ĐÌNH NGHIỆP, LÊ HẢI TRUNG, VÀ VÕ QUỐC BÁ CẨN, *Các chủ đề Bất đẳng thức ôn thi vào lớp 10*, Nhà xuất bản Đại học Quốc gia Hà Nội, 2019.

[5] NGÔ VĂN THÁI, VÀ ĐÀO VĂN NAM, *Mở rộng bất đẳng thức Vasile Cirtoaje*, 2021.

[6] NGÔ VĂN THÁI, *Phát triển mở rộng câu bất đẳng thức thi quốc tế năm 1995*, 2021.

[7] NGÔ VĂN THÁI, *Mở rộng một bất đẳng thức Trung Quốc*, 2021.

[8] PHAM KIM HUNG, *Secrets in inequalities (volume 1)*, GIL Publishing House, 2007.

[9] PHAM QUOC SANG, AND LE MINH CUONG, *The art of Mathematics (Vol 3)*, Ho Chi Minh, 2017.

[10] TRẦN NAM DŨNG, *Lời giải và bình luận đề thi các tỉnh, các trường đại học năm học 2009-2010*.
