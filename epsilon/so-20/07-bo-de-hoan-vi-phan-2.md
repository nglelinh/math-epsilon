---
layout: epsilon_article
issue_slug: "so-20"
slug: "07-bo-de-hoan-vi-phan-2"
section: "Chuyên đề Olympic"
title: "Bổ đề hoán vị (Phần 2)"
author: "Tạ Hồng Quảng, Nguyễn Văn Huyện"
pages: "39–51"
year: 2021
lang: vi
permalink: /epsilon/so-20/bo-de-hoan-vi-phan-2/
---

*Tạ Hồng Quảng, Nguyễn Văn Huyện*

Bất đẳng thức hoán vị luôn là một trong những chủ đề khó và thú vị, đặc biệt là các bài toán có dấu bằng không bình thường, lệch tâm, lệch biên, lượng giác,... chúng rất khó để tìm các đánh giá trung gian mà vẫn đảm bảo dấu bằng. Thông thường những bài toán dạng này chúng ta sử dụng kỹ thuật $$pqr$$ để đưa về khảo sát cực trị của hàm số theo $$q$$, theo $$r$$ hoặc phân tích về dạng tổng các bình phương, ...

Trong bài viết này, tác giả sẽ giới thiệu cách xử lý lớp bất đẳng thức hoán vị có dạng

$$f\left(\frac{a^k}{b} + \frac{b^k}{c} + \frac{c^k}{a}, \; ab + bc + ca, \; a + b + c\right) \geqslant 0, \quad k = 1, 2, 3.$$

Trường hợp $$k = 1$$ đã được giới thiệu trong [1], bài viết sẽ giới thiệu sơ về trường hợp $$k = 2$$ và tập trung khai thác $$k = 3$$.

Với $$a, b, c$$ là ba số thực dương, ký hiệu $$p = a + b + c$$, $$q = ab + bc + ca$$ và $$r = abc$$.

## 1. Trường hợp $$k = 2$$

**Bổ đề 1 (Võ Quốc Bá Cẩn).** *Giả sử $$a + b + c = 1$$ và đặt $$q = \frac{1 - t^2}{3}$$, với $$0 \leqslant t < 1$$. Chứng minh rằng*

$$\frac{a^2}{b} + \frac{b^2}{c} + \frac{c^2}{a} \geqslant \frac{1 + 2t + 5t^2 + 4t^3 - 3t^4}{(2t + 1)(1 - t^2)}. \tag{1}$$

*Lời giải.* Đặt

$$M = \frac{1 + 2t + 5t^2 + 4t^3 - 3t^4}{(2t + 1)(1 - t^2)},$$

ta cần chứng minh

$$\frac{a^2}{b} + \frac{b^2}{c} + \frac{c^2}{a} \geqslant M.$$

Chuyển sang $$pqr$$[^1] như sau

$$q(p^2 - 2q) - pr + p(a - b)(b - c)(c - a) \geqslant 2Mr,$$

hay là

$$q(1 - 2q) - (2M + 1)r \geqslant (a - b)(b - c)(a - c).$$

Ta chứng minh

$$q(1 - 2q) - (2M + 1)r \geqslant 0. \tag{2}$$

Thật vậy, ta có

$$q(1 - 2q) - (2M + 1)r = \frac{(2t^2 + 1)(1 - t^2)}{9} - \frac{3(1 + 2t + 3t^2 + 2t^3 - 2t^4)r}{(1 + 2t)(1 - t^2)}.$$

Mặt khác, từ

$$0 \leqslant 27(a - b)^2(b - c)^2(c - a)^2 = 4(p^2 - 3q)^3 - (2p^3 - 9pq + 27r)^2,$$

ta được

$$0 < r \leqslant r_0 = \frac{p(9q - 2p^2) + 2(p^2 - 3q)\sqrt{p^2 - 3q}}{27} = \frac{(1 + 2t)(1 - t)^2}{27}, \tag{3}$$

và

$$\frac{(2t^2 + 1)(1 - t^2)}{9} - \frac{3(1 + 2t + 3t^2 + 2t^3 - 2t^4)}{(1 + 2t)(1 - t^2)} \cdot \frac{(1 + 2t)(1 - t)^2}{27} = \frac{2t^3(2t + 1)(1 - t)}{9(t + 1)} > 0.$$

Cho nên (2) đúng. Quay trở lại bài toán, ta cần chứng minh

$$q(1 - 2q) - (2M + 1)r \geqslant (a - b)(b - c)(a - c),$$

hay là

$$q(1 - 2q) - (2M + 1)r \geqslant \sqrt{(a - b)^2(b - c)^2(c - a)^2}.$$

Bình phương hai vế và nhóm lại theo $$r$$ như sau

$$[q(1 - 2q) - (2M + 1)r]^2 \geqslant q^2(p^2 - 4q) - 2p(2p^2 - 9q)r - 27r^2,$$

hoặc

$$(M^2 + M + 7)r^2 + [(2M + 1)q^2 - (M + 5)q + 1]r + q^4 \geqslant 0. \tag{4}$$

Lưu ý rằng

$$\begin{aligned}
M^2 + M + 7 &= \frac{9(t^4 - t^3 + 2t + 1)^2}{(2t + 1)^2(t - 1)^2(t + 1)^2}, \\
(2M + 1)q^2 - (M + 5)q + 1 &= -\frac{2(1 - t^2)(t^4 - t^3 + 2t + 1)}{3(2t + 1)},
\end{aligned}$$

nên (4) tương đương với

$$\frac{9(t^4 - t^3 + 2t + 1)^2}{(2t + 1)^2(t - 1)^2(t + 1)^2} \cdot r^2 - \frac{2(1 - t^2)(t^4 - t^3 + 2t + 1)}{3(2t + 1)} \cdot r + \frac{(1 - t^2)^4}{81} \geqslant 0,$$

thu gọn thành

$$\frac{1}{81}\left[\frac{27(t^4 - t^3 + 2t + 1)}{(2t + 1)(1 - t^2)} \cdot r - (1 - t^2)^2\right]^2 \geqslant 0.$$

Đẳng thức xảy ra khi và chỉ khi $$a, b, c$$ là ba nghiệm của hệ

$$\begin{cases}
(a - b)(b - c)(c - a) \leqslant 0 \\
x^3 - x^2 + \dfrac{1 - t^2}{3} \cdot x - \dfrac{(2t + 1)(1 - t^2)^3}{27(t^4 - t^3 + 2t + 1)} = 0
\end{cases} \tag{5}$$

Chứng minh hoàn tất. $$\square$$

**Nhận xét.** Nếu $$a + b + c = 1$$, từ bất đẳng thức quen thuộc $$(a + b + c)^2 \geqslant 3(ab + bc + ca)$$ ta được $$q \leqslant \frac{1}{3}$$. Do đó ta luôn có thể đặt $$q = \frac{1 - t^2}{3} \leqslant \frac{1}{3}$$, với $$0 \leqslant t \leqslant 1$$, nhưng vì $$q > 0$$ nên chỉ có trường hợp $$0 \leqslant t < 1$$.

## 2. Các bài toán ứng dụng

**Bài toán 1 (Phạm Hữu Đức).** *Chứng minh rằng*

$$\frac{a^2}{b} + \frac{b^2}{c} + \frac{c^2}{a} + a + b + c \geqslant \frac{6(a^2 + b^2 + c^2)}{a + b + c}.$$

*Lời giải.* Chuẩn hóa $$a + b + c = 1$$ và đặt $$q = \frac{1 - t^2}{3}$$ với $$0 \leqslant t < 1$$, bất đẳng thức trở thành

$$\frac{a^2}{b} + \frac{b^2}{c} + \frac{c^2}{a} \geqslant 5 - 12q,$$

hay là

$$\frac{a^2}{b} + \frac{b^2}{c} + \frac{c^2}{a} \geqslant 4t^2 + 1.$$

Sử dụng (1), ta đưa bài toán về chứng minh

$$\frac{1 + 2t + 5t^2 + 4t^3 - 3t^4}{(2t + 1)(1 - t^2)} \geqslant 4t^2 + 1,$$

thu gọn thành

$$\frac{t^2[8t^3 + 1 + (t - 1)^2]}{(2t + 1)(1 - t^2)} \geqslant 0.$$

Hiển nhiên đúng, nên bài toán được chứng minh. Đẳng thức xảy ra khi $$a = b = c$$. $$\square$$

**Bài toán 2 (Michael Rozenberg).** *Chứng minh rằng*

$$\frac{a^2}{b} + \frac{b^2}{c} + \frac{c^2}{a} \geqslant \frac{37(a^2 + b^2 + c^2) - 19(ab + ac + bc)}{6(a + b + c)}.$$

*Lời giải.* Chuẩn hóa $$a + b + c = 1$$, và viết bất đẳng thức lại như sau

$$\frac{a^2}{b} + \frac{b^2}{c} + \frac{c^2}{a} \geqslant \frac{31}{6}t^2 + 1.$$

Sử dụng (1), ta đưa bài toán về chứng minh

$$\frac{1 + 2t + 5t^2 + 4t^3 - 3t^4}{(2t + 1)(1 - t^2)} \geqslant \frac{31}{6}t^2 + 1,$$

thu gọn thành

$$\frac{t^2(62t^3 + 13t^2 - 26t + 5)}{6(2t + 1)(1 - t^2)} \geqslant 0.$$

Lưu ý rằng

$$62t^3 + 13t^2 - 26t + 5 = \frac{31}{50}t(10t - 3)^2 + \frac{251}{5}\left(t - \frac{1579}{5020}\right)^2 + \frac{16759}{502000} > 0.$$

Đẳng thức xảy ra khi và chỉ khi $$a = b = c$$. Bài toán được chứng minh. $$\square$$

**Bài toán 3 (Tạ Hồng Quảng).** *Với $$a + b + c = 1$$, chứng minh rằng*

$$\frac{a^2}{b} + \frac{b^2}{c} + \frac{c^2}{a} \geqslant \frac{804q^2 - 633q + 127}{16(1 - 2q)}.$$

*Lời giải.* Bất đẳng thức tương đương với

$$\frac{a^2}{b} + \frac{b^2}{c} + \frac{c^2}{a} \geqslant \frac{268t^4 + 97t^2 + 16}{16(2t^2 + 1)}.$$

Sử dụng (1), ta cần chứng minh

$$\frac{1 + 2t + 5t^2 + 4t^3 - 3t^4}{(2t + 1)(1 - t^2)} \geqslant \frac{268t^4 + 97t^2 + 16}{16(2t^2 + 1)},$$

thu gọn thành

$$\frac{t^2(1 - 2t)^2(134t^3 + 177t^2 + 90t + 31)}{16(2t + 1)(2t^2 + 1)(1 - t^2)} \geqslant 0.$$

Đẳng thức xảy ra khi và chỉ khi $$t = 0$$ hoặc $$t = \frac{1}{2}$$, tức $$a = b = c$$ hoặc $$a, b, c$$ là nghiệm của

$$\begin{cases}
(a - b)(b - c)(c - a) \leqslant 0 \\
x^3 - x^2 + \dfrac{x}{4} - \dfrac{1}{62} = 0
\end{cases}$$

Chứng minh hoàn tất. $$\square$$

## 3. Bài tập rèn luyện

**Bài tập 1 (Tạ Hồng Quảng).** Với $$a + b + c = 1$$, chứng minh rằng

$$\frac{a^2}{b} + \frac{b^2}{c} + \frac{c^2}{a} + \frac{155(ab + bc + ca)}{32(a^2 + b^2 + c^2)} \geqslant \frac{307}{64}.$$

$$\frac{a^2}{b} + \frac{b^2}{c} + \frac{c^2}{a} + \frac{2945}{32}(ab + bc + ca) \geqslant \frac{3667}{128}.$$

**Bài tập 2 (Michael Rozenberg).** Tìm hằng số dương $$k$$ lớn nhất để bất đẳng thức luôn đúng

$$\frac{a^2}{b} + \frac{b^2}{c} + \frac{c^2}{a} \geqslant \frac{k(a^2 + b^2 + c^2) - (k - 3)(ab + bc + ca)}{a + b + c}.$$

**Bài tập 3.** Chứng minh rằng

$$\frac{a^2}{b} + \frac{b^2}{c} + \frac{c^2}{a} \geqslant \sqrt{\frac{61(a^2 + b^2 + c^2) - 46(ab + bc + ca)}{5}}.$$

**Bài tập 4 (Nguyễn Văn Thạch).** Chứng minh rằng

$$\frac{a^2}{b} + \frac{b^2}{c} + \frac{c^2}{a} \geqslant 3\sqrt{\frac{a^4 + b^4 + c^4}{a^2 + b^2 + c^2}}.$$

**Bài tập 5 (Võ Quốc Bá Cẩn).** Chứng minh rằng

$$\frac{a^2}{b} + \frac{b^2}{c} + \frac{c^2}{a} \geqslant 3\sqrt[6]{\frac{a^6 + b^6 + c^6}{3}}.$$

## 4. Trường hợp $$k = 3$$

**Bổ đề 2 (Tạ Hồng Quảng).** *Giả sử $$a + b + c = 1$$ và đặt $$q = \frac{1}{t^2 + 3}$$ với $$t \geqslant 0$$. Chứng minh rằng*

$$\frac{a^3}{b} + \frac{b^3}{c} + \frac{c^3}{a} \geqslant \frac{t^5 + t^4 + 2t^3 + 4t^2 + t + 1}{(t + 1)(t^2 + 3)}. \tag{6}$$

*Lời giải.* Đặt

$$M = \frac{t^5 + t^4 + 2t^3 + 4t^2 + t + 1}{(t + 1)(t^2 + 3)},$$

ta chứng minh

$$\frac{a^3}{b} + \frac{b^3}{c} + \frac{c^3}{a} \geqslant M.$$

Chuyển sang $$pqr$$ như sau

$$pq(p^2 - 3q) - (p^2 - 5q)r + (p^2 - q)(a - b)(b - c)(c - a) \geqslant 2Mr,$$

hay là

$$pq(p^2 - 3q) + (5q - p^2 - 2M)r \geqslant (p^2 - q)(a - b)(b - c)(a - c),$$

hoặc

$$q(1 - 3q) + (5q - 1 - 2M)r \geqslant (1 - q)(a - b)(b - c)(a - c).$$

Ta chứng minh

$$q(1 - 3q) + (5q - 1 - 2M)r \geqslant 0. \tag{7}$$

Thật vậy, với $$q = \frac{1}{t^2 + 3}$$, ta có $$r \leqslant \frac{q^2}{3p} = \frac{1}{3(t^2 + 3)^2}$$, và

$$\begin{aligned}
q(1 - 3q) + (5q - 1 - 2M)r &= \frac{t^2}{(t^2 + 3)^2} - \frac{t^2(2t^3 + 2t^2 + 5t + 9) \cdot r}{(t + 1)(t^2 + 3)} \\
&= \frac{t^2}{t^2 + 3}\left(\frac{1}{t^2 + 3} - \frac{(2t^3 + 2t^2 + 5t + 9) \cdot r}{t + 1}\right),
\end{aligned}$$

đồng thời

$$\frac{1}{t^2 + 3} - \frac{2t^3 + 2t^2 + 5t + 9}{t + 1} \cdot \frac{1}{3(t^2 + 3)^2} = \frac{t(t^2 + t + 4)}{3(t + 1)(t^2 + 3)^2} \geqslant 0.$$

Cho nên bất đẳng thức (7) đúng. Quay trở lại bài toán, ta cần chứng minh

$$q(1 - 3q) + (5q - 1 - 2M)r \geqslant (1 - q)(a - b)(b - c)(a - c),$$

hay là

$$q(1 - 3q) + (5q - 1 - 2M)r \geqslant (1 - q)\sqrt{(a - b)^2(b - c)^2(c - a)^2}.$$

Bình phương hai vế và nhóm lại theo $$r$$ như sau

$$[q(1 - 3q) + (5q - 1 - 2M)r]^2 \geqslant (1 - q)^2(a - b)^2(b - c)^2(c - a)^2,$$

$$[q(1 - 3q) + (5q - 1 - 2M)r]^2 \geqslant (1 - q)^2[q^2(1 - 4q) + 2(9q - 2)r - 27r^2],$$

tương đương với

$$[13q^2 - (5M + 16)q + M^2 + M + 7]r^2 - [12q^3 - (3M + 14)q^2 + (M + 7)q - 1]r + q^5 \geqslant 0.$$

Thay giá trị của $$q$$ và $$M$$ theo $$t$$, ta được

$$\begin{aligned}
13q^2 - (5M + 16)q + M^2 + M + 7 &= \frac{(t^4 + t^3 + t^2 + 3t + 3)^2}{(t + 1)^2(t^2 + 3)}, \\
12q^3 - (3M + 14)q^2 + (M + 7)q - 1 &= \frac{2(t^4 + t^3 + t^2 + 3t + 3)}{(t + 1)(t^2 + 3)^3}.
\end{aligned}$$

Do đó bất đẳng thức cần chứng minh trở thành

$$\frac{(t^4 + t^3 + t^2 + 3t + 3)^2}{(t + 1)^2(t^2 + 3)} \cdot r^2 - \frac{2(t^4 + t^3 + t^2 + 3t + 3)}{(t + 1)(t^2 + 3)^3} \cdot r + \frac{1}{(t^2 + 3)^5} \geqslant 0,$$

thu gọn lại dưới dạng

$$\frac{1}{t^2 + 3}\left[\frac{t^4 + t^3 + t^2 + 3t + 3}{t + 1} \cdot r - \frac{1}{(t^2 + 3)^2}\right]^2 \geqslant 0.$$

Đẳng thức xảy ra khi và chỉ khi $$a, b, c$$ là ba nghiệm của

$$\begin{cases}
(a - b)(b - c)(c - a) \leqslant 0 \\
x^3 - x^2 + \dfrac{x}{t^2 + 3} - \dfrac{t + 1}{(t^4 + t^3 + t^2 + 3t + 3)(t^2 + 3)^2} = 0
\end{cases} \tag{8}$$

Chứng minh hoàn tất. $$\square$$

**Nhận xét.** Tương tự như trên, với $$a + b + c = 1$$ ta có thể đặt $$q = \frac{1}{t^2 + 3} \leqslant \frac{1}{3}$$, với $$t \geqslant 0$$.

## 5. Các bài toán ứng dụng

**Bài toán 4 (Michael Rozenberg).** *Chứng minh rằng*

$$\frac{a^3}{b} + \frac{b^3}{c} + \frac{c^3}{a} + 2(ab + bc + ca) \geqslant 3(a^2 + b^2 + c^2). \tag{9}$$

*Lời giải.* Chuẩn hóa $$a + b + c = 1$$ và đặt $$q = \frac{1}{t^2 + 3}$$ với $$t \geqslant 0$$, khi đó

$$3(a^2 + b^2 + c^2) - 2(ab + bc + ca) = 3p^2 - 8q = 3 - 8q = 3 - \frac{8}{t^2 + 3}.$$

Sử dụng (6), ta đưa bài toán về chứng minh

$$\frac{t^5 + t^4 + 2t^3 + 4t^2 + t + 1}{(t + 1)(t^2 + 3)} \geqslant 3 - \frac{8}{t^2 + 3},$$

thu gọn thành

$$\frac{t^2(t^3 + t^2 - t + 1)}{(t + 1)(t^2 + 3)} \geqslant 0. \tag{10}$$

Dễ thấy (10) đúng nên ta có điều phải chứng minh. Đẳng thức xảy ra khi $$a = b = c$$. $$\square$$

**Bài toán 5 (Sladjan Stankovik).** *Chứng minh rằng*

$$(a - b)^2\left(\frac{a}{b} - \frac{2}{3}\right) + (b - c)^2\left(\frac{b}{c} - \frac{2}{3}\right) + (c - a)^2\left(\frac{c}{a} - \frac{2}{3}\right) \geqslant 0.$$

*Lời giải.* Bất đẳng thức tương đương với

$$3\left(\frac{a^3}{b} + \frac{b^3}{c} + \frac{c^3}{a}\right) + 7(ab + bc + ca) \geqslant 10(a^2 + b^2 + c^2).$$

Chuẩn hóa $$a + b + c = 1$$ và viết lại dưới dạng

$$3\left(\frac{a^3}{b} + \frac{b^3}{c} + \frac{c^3}{a}\right) + \frac{27}{t^2 + 3} \geqslant 10.$$

Sử dụng (6), ta đưa bài toán về chứng minh

$$\frac{3(t^5 + t^4 + 2t^3 + 4t^2 + t + 1)}{(t + 1)(t^2 + 3)} + \frac{27}{t^2 + 3} \geqslant 10,$$

thu gọn lại thành

$$\frac{t^2(3t^3 + 3t^2 - 4t + 2)}{(t + 1)(t^2 + 3)} \geqslant 0.$$

Bài toán được chứng minh. $$\square$$

**Bài toán 6 (Trần Quốc Anh).** *Chứng minh rằng bất đẳng thức dưới đây luôn đúng*

$$\frac{a^3}{b} + \frac{b^3}{c} + \frac{c^3}{a} \geqslant (k + 1)(a^2 + b^2 + c^2) - k(ab + bc + ca),$$

*với mọi $$0 \leqslant k \leqslant k_0$$, với $$k_0$$ là nghiệm dương của phương trình $$k^3 - 5k^2 + 26k - 51 = 0$$.*

*Lời giải.* Chuẩn hóa $$a + b + c = 1$$, ta có

$$(k + 1)(a^2 + b^2 + c^2) - k(ab + bc + ca) = k + 1 - \frac{3k + 2}{t^2 + 3}.$$

Sử dụng (6), ta đưa bài toán về chứng minh

$$\frac{t^5 + t^4 + 2t^3 + 4t^2 + t + 1}{(t + 1)(t^2 + 3)} \geqslant k + 1 - \frac{3k + 2}{t^2 + 3},$$

hay là

$$\frac{t^2[t^3 + t^2 + (1 - k)t + 3 - k]}{(t + 1)(t^2 + 3)} \geqslant 0.$$

Ta chứng minh

$$f(k) = t^3 + t^2 + (1 - k)t + 3 - k \geqslant 0.$$

Thật vậy:

- Nếu $$0 \leqslant k < \frac{2}{3}$$, thì hiển nhiên $$f(k) \geqslant 0$$.
- Nếu $$\frac{2}{3} \leqslant k \leqslant k_0$$, đặt $$m^2 = 3k - 2$$, ta có

$$\begin{aligned}
f(k) &= f\left(\frac{m^2 + 2}{3}\right) = t^3 + t^2 - \frac{(m^2 - 1)t}{3} + \frac{7 - m^2}{3} \\
&= \frac{2(31 - 3m^2 - m^3)}{27} + \frac{(3t + 2m + 1)(m - 3t - 1)^2}{27}.
\end{aligned}$$

Lưu ý rằng $$k \leqslant k_0 < 3$$, nên

$$31 - 3m^2 - m^3 = 37 - 9k - \sqrt{(3k - 2)^3} = -\frac{27(k^3 - 5k^2 + 26k - 51)}{37 - 9k + \sqrt{(3k - 2)^3}} = 0.$$

Do đó

$$f(k) = \frac{(3t + 2m + 1)(m - 3t - 1)^2}{27} \geqslant 0.$$

Đẳng thức xảy ra khi và chỉ khi $$t = 0$$ hoặc $$t = \frac{\sqrt{3k - 2} - 1}{3}$$.

- Với $$t = 0$$, ta được $$a = b = c$$.
- Với $$t = \frac{\sqrt{3k - 2} - 1}{3}$$, phần này bạn đọc có thể dựa vào (8) để tìm $$a, b, c$$.

Chứng minh hoàn tất. $$\square$$

**Nhận xét.** Giá trị cụ thể của $$k_0$$ là

$$k_0 = \frac{\sqrt[3]{1828 + 372\sqrt{93}}}{6} - \frac{106}{3\sqrt[3]{1828 + 372\sqrt{93}}} + \frac{5}{3} \approx 2{,}581.$$

Trường hợp $$k = 2$$ ta được bất đẳng thức (9).

**Bài toán 7 (Tạ Hồng Quảng, Nguyễn Văn Huyện).** *Với $$a + b + c = 1$$, chứng minh rằng*

$$\frac{a^3}{b} + \frac{b^3}{c} + \frac{c^3}{a} + \frac{1417(ab + bc + ca)}{144} \geqslant \frac{65}{18} + \frac{(4 - 13q)^2}{1 + 141q}.$$

*Lời giải.* Ta viết bất đẳng thức lại như sau

$$\frac{a^3}{b} + \frac{b^3}{c} + \frac{c^3}{a} + \frac{1417}{144(t^2 + 3)} \geqslant \frac{65}{18} + \frac{(2t - 1)^2(2t + 1)^2}{(t^2 + 144)(t^2 + 3)}.$$

Sử dụng (6), ta cần chứng minh

$$\frac{t^5 + t^4 + 2t^3 + 4t^2 + t + 1}{(t + 1)(t^2 + 3)} + \frac{1417}{144(t^2 + 3)} \geqslant \frac{65}{18} + \frac{(2t - 1)^2(2t + 1)^2}{(t^2 + 144)(t^2 + 3)},$$

thu gọn thành

$$\frac{(36t^3 + 72t^2 + 5t + 1)(2t - 1)^2}{144(t + 1)(t^2 + 3)} \geqslant \frac{(2t - 1)^2(2t + 1)^2}{(t^2 + 144)(t^2 + 3)},$$

hay là

$$\frac{t^2(2t - 1)^2(36t^3 + 72t^2 + 4613t + 9217)}{144(t + 1)(t^2 + 3)(t^2 + 144)} \geqslant 0.$$

Đẳng thức xảy ra khi và chỉ khi $$t = 0$$ hoặc $$t = \frac{1}{2}$$, tức $$a = b = c$$ hoặc $$a, b, c$$ là nghiệm của

$$\begin{cases}
(a - b)(b - c)(c - a) \leqslant 0 \\
x^3 - x^2 + \dfrac{4}{13}x - \dfrac{384}{13351} = 0
\end{cases}$$

Chứng minh hoàn tất. $$\square$$

**Bài toán 8 (Nguyễn Văn Huyện).** *Với $$a + b + c = 1$$, chứng minh rằng*

$$4\left(\frac{a^3}{b} + \frac{b^3}{c} + \frac{c^3}{a}\right) + 18(ab + bc + ca) \geqslant 19(a^2 + b^2 + c^2) + \frac{3(1 - 4q)^2}{3 - 8q}.$$

*Lời giải.* Viết bất đẳng thức lại như sau

$$4\left(\frac{a^3}{b} + \frac{b^3}{c} + \frac{c^3}{a}\right) + 56q - 19 \geqslant \frac{3(1 - 4q)^2}{3 - 8q},$$

hay là

$$4\left(\frac{a^3}{b} + \frac{b^3}{c} + \frac{c^3}{a}\right) - \frac{19t^2 + 1}{t^2 + 3} \geqslant \frac{3(t - 1)^2(t + 1)^2}{(3t^2 + 1)(t^2 + 3)}.$$

Áp dụng (6), ta cần chứng minh

$$\frac{4(t^5 + t^4 + 2t^3 + 4t^2 + t + 1)}{(t + 1)(t^2 + 3)} - \frac{19t^2 + 1}{t^2 + 3} \geqslant \frac{3(t - 1)^2(t + 1)^2}{(3t^2 + 1)(t^2 + 3)},$$

tương đương với

$$\frac{(4t^3 + 12t^2 + 9t + 3)(t - 1)^2}{(t + 1)(t^2 + 3)} \geqslant \frac{3(t - 1)^2(t + 1)^2}{(3t^2 + 1)(t^2 + 3)},$$

thu gọn thành

$$\frac{4t^2(t - 1)^2(3t^3 + 9t^2 + 7t + 3)}{(t + 1)(t^2 + 3)(3t^2 + 1)} \geqslant 0.$$

Đẳng thức xảy ra khi và chỉ khi $$t = 0$$ hoặc $$t = 1$$, tức $$a = b = c$$ hoặc $$a, b, c$$ là nghiệm của

$$\begin{cases}
x^3 - x^2 + \dfrac{x}{4} - \dfrac{1}{72} = 0 \\
(a - b)(b - c)(c - a) \leqslant 0
\end{cases} \tag{11}$$

Chứng minh hoàn tất. $$\square$$

**Bài toán 9 (Tạ Hồng Quảng).** *Với $$a + b + c = 2$$, chứng minh rằng*

$$\frac{a^3}{b} + \frac{b^3}{c} + \frac{c^3}{a} \geqslant \frac{(q + 4)(3 - 2q)}{q}.$$

*Lời giải.* Viết lại bài toán dưới dạng điều kiện $$a + b + c = 1$$

$$\frac{a^3}{b} + \frac{b^3}{c} + \frac{c^3}{a} \geqslant \frac{(q + 1)(3 - 8q)}{4q},$$

hay là

$$\frac{a^3}{b} + \frac{b^3}{c} + \frac{c^3}{a} \geqslant \frac{(t^2 + 4)(3t^2 + 1)}{4(t^2 + 3)}.$$

Sử dụng (6), ta cần chứng minh

$$\frac{t^5 + t^4 + 2t^3 + 4t^2 + t + 1}{(t + 1)(t^2 + 3)} \geqslant \frac{(t^2 + 4)(3t^2 + 1)}{4(t^2 + 3)},$$

thu gọn thành

$$\frac{t^2(t - 1)^2(t + 3)}{4(t + 1)(t^2 + 3)} \geqslant 0.$$

Đẳng thức xảy ra khi và chỉ khi $$t = 0$$ hoặc $$t = 1$$. $$\square$$

**Bài toán 10 (Nguyễn Văn Huyện).** *Với $$a + b + c = 1$$, chứng minh rằng*

$$9\left(\frac{a^3}{b} + \frac{b^3}{c} + \frac{c^3}{a}\right) + 221(ab + bc + ca) \geqslant 94(a^2 + b^2 + c^2) + \frac{17(1 - 7q)^2}{17 - 49q}.$$

*Lời giải.* Viết bất đẳng thức lại như sau

$$9\left(\frac{a^3}{b} + \frac{b^3}{c} + \frac{c^3}{a}\right) + \frac{409}{t^2 + 3} \geqslant 94 + \frac{17(t - 2)^2(t + 2)^2}{(17t^2 + 2)(t^2 + 3)}.$$

Sử dụng (6), ta cần chứng minh

$$\frac{9(t^5 + t^4 + 2t^3 + 4t^2 + t + 1)}{(t + 1)(t^2 + 3)} + \frac{409}{t^2 + 3} \geqslant 94 + \frac{17(t - 2)^2(t + 2)^2}{(17t^2 + 2)(t^2 + 3)},$$

thu gọn thành

$$\frac{(9t^3 + 45t^2 + 68t + 34)(t - 2)^2}{(t + 1)(t^2 + 3)} \geqslant \frac{17(t - 2)^2(t + 2)^2}{(17t^2 + 2)(t^2 + 3)},$$

hay là

$$\frac{t^2(t - 2)^2(153t^3 + 765t^2 + 1157t + 583)}{(t + 1)(t^2 + 3)(17t^2 + 2)} \geqslant 0.$$

Đẳng thức xảy ra khi $$t = 0$$ hoặc $$t = 2$$, tức $$a = b = c$$ hoặc $$a, b, c$$ là nghiệm của

$$\begin{cases}
x^3 - x^2 + \dfrac{x}{7} - \dfrac{3}{1813} = 0 \\
(a - b)(b - c)(c - a) \leqslant 0
\end{cases}$$

Chứng minh hoàn tất. $$\square$$

**Bài toán 11 (Nguyễn Văn Huyện).** *Chứng minh rằng*

$$\frac{a^3}{b} + \frac{b^3}{c} + \frac{c^3}{a} + 39(ab + bc + ca) \geqslant 13(a^2 + b^2 + c^2).$$

*Lời giải.* Chuẩn hóa $$a + b + c = 1$$, ta viết bất đẳng thức lại như sau

$$\frac{a^3}{b} + \frac{b^3}{c} + \frac{c^3}{a} + \frac{65}{t^2 + 3} \geqslant 13.$$

Áp dụng (6), ta cần chứng minh

$$\frac{t^5 + t^4 + 2t^3 + 4t^2 + t + 1}{(t + 1)(t^2 + 3)} + \frac{65}{t^2 + 3} \geqslant 13,$$

thu gọn thành

$$\frac{(t + 3)(t^2 - t - 3)^2}{(t + 1)(t^2 + 3)} \geqslant 0.$$

Đẳng thức xảy ra khi và chỉ khi $$t = \frac{1 + \sqrt{13}}{2}$$, tức $$a, b, c$$ là nghiệm của

$$\begin{cases}
x^3 - x^2 + \dfrac{13 - \sqrt{13}}{78}x + \dfrac{3 - \sqrt{13}}{702} = 0 \\
(a - b)(b - c)(c - a) \leqslant 0
\end{cases}$$

Chứng minh hoàn tất. $$\square$$

**Bài toán 12 (Tạ Hồng Quảng).** *Với $$a + b + c = 1$$, chứng minh rằng*

$$4\left(\frac{a^3}{b} + \frac{b^3}{c} + \frac{c^3}{a}\right) + 56q \geqslant 19 + \frac{(292 - 795q)(1 - 4q)^2}{27q(3 - 8q)}.$$

*Lời giải.* Ta viết bất đẳng thức lại như sau

$$4\left(\frac{a^3}{b} + \frac{b^3}{c} + \frac{c^3}{a}\right) + \frac{56}{t^2 + 3} - 19 \geqslant \frac{(292t^2 + 81)(t - 1)^2(t + 1)^2}{27(3t^2 + 1)(t^2 + 3)}.$$

Áp dụng (6), ta cần chứng minh

$$\frac{4(t^5 + t^4 + 2t^3 + 4t^2 + t + 1)}{(t + 1)(t^2 + 3)} + \frac{56}{t^2 + 3} - 19 \geqslant \frac{(292t^2 + 81)(t - 1)^2(t + 1)^2}{27(3t^2 + 1)(t^2 + 3)},$$

hay là

$$\frac{(4t^3 + 12t^2 + 9t + 3)(t - 1)^2}{(t + 1)(t^2 + 3)} \geqslant \frac{(292t^2 + 81)(t - 1)^2(t + 1)^2}{27(3t^2 + 1)(t^2 + 3)},$$

thu gọn thành

$$\frac{8t^2(t - 1)^2(2t - 1)^2(t + 4)}{27(t + 1)(t^2 + 3)(3t^2 + 1)} \geqslant 0.$$

Đẳng thức xảy ra khi và chỉ khi $$t = 0$$, $$t = \frac{1}{2}$$ hoặc $$t = 1$$. $$\square$$

## 6. Bài tập rèn luyện

**Bài tập 6 (Tạ Hồng Quảng, Nguyễn Văn Huyện).** Với $$a + b + c = 1$$, chứng minh rằng

$$\frac{a^3}{b} + \frac{b^3}{c} + \frac{c^3}{a} + \frac{28q^2}{3(1 - 2q)} \geqslant \frac{29}{12} + \frac{37(1 - 4q)^2}{37 - 99q}.$$

**Bài tập 7 (Tạ Hồng Quảng).** Chứng minh rằng

$$\left(\frac{a^3}{b} + \frac{b^3}{c} + \frac{c^3}{a}\right)^2 + \frac{45}{2}(ab + bc + ca)^2 \geqslant \frac{95}{8}(a^2 + b^2 + c^2)^2.$$

**Bài tập 8 (Tạ Hồng Quảng).** Chứng minh rằng

$$\frac{a^3}{b} + \frac{b^3}{c} + \frac{c^3}{a} + \frac{28(ab + bc + ca)^2}{(a + b + c)^2} \geqslant 3(a + b + c)^2.$$

**Bài tập 9 (Tạ Hồng Quảng).** Chứng minh rằng

$$\frac{a^3}{b} + \frac{b^3}{c} + \frac{c^3}{a} + \frac{12(ab + bc + ca)^2}{(a + b + c)^2} \geqslant 4(a^2 + b^2 + c^2).$$

**Bài tập 10 (Tạ Hồng Quảng).** Với $$a + b + c = 1$$, chứng minh rằng

$$\frac{a^3}{b} + \frac{b^3}{c} + \frac{c^3}{a} + \frac{2863(ab + bc + ca)^2}{18} \geqslant \frac{907}{126}.$$

Kết thúc bài viết, xin chân thành cám ơn các độc giả đã dành thời gian theo dõi, hy vọng trong số các bạn sẽ có người tìm được giải pháp tương tự cho $$k > 3$$.

## Tài liệu tham khảo

[1] `https://nguyenhuyenag.files.wordpress.com/2020/07/bo-de-hoan-vi.pdf`

[2] `https://artofproblemsolving.com/community/c6t243f6h432676`

[3] *Chuyên đề Bất Đẳng Thức Hiện Đại*, Võ Quốc Bá Cẩn.

---

[^1]: Xem thêm tại: `https://wp.me/p7ChCZ-ht`
