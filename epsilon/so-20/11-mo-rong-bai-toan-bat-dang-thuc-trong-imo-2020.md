---
layout: epsilon_article
issue_slug: "so-20"
slug: "mo-rong-bai-toan-bat-dang-thuc-trong-imo-2020"
section: "Chuyên đề Olympic"
title: "Mở rộng câu bất đẳng thức trong IMO - 2020"
author: "Ngô Văn Thái"
pages: "97–101"
year: 2021
lang: vi
permalink: /epsilon/so-20/mo-rong-bai-toan-bat-dang-thuc-trong-imo-2020/
---

## Giới thiệu

Nhiều năm trở lại đây dạng toán bất đẳng thức đại số không có mặt trong đề thi Olympic Toán học Quốc Tế (IMO). Kỳ thi IMO - 2020 đánh dấu sự trở lại của dạng toán này với cấu trúc lạ đẹp không quen thuộc, làm cho nhiều sỹ tử ngỡ ngàng lúng túng. Dạng toán chứng minh bất đẳng thức những năm trước đây là sở trường của đội tuyển Việt Nam, nó góp phần giúp cho thí sinh của chúng ta đạt thành tích cao qua các năm dự thi. Câu chứng minh bất đẳng thức thi IMO - 2020 theo tôi không phải là câu khó nhất trong số 6 câu của đề thi, nhưng đội tuyển của chúng ta chỉ có 3 em trên sáu em làm được trọn vẹn. Sau khi kết thúc kỳ thi IMO - 2020 tôi lướt trên mạng đọc thấy có một số thầy giáo đưa ra khá nhiều cách giải cho câu bất đẳng thức. Phải thừa nhận các cách giải đó rất tự nhiên, tường minh, ngắn gọn chứng tỏ những người giải rất giỏi về toán bất đẳng thức. Trong số những cách giải câu bất đẳng thức thi IMO - 2020 đã đăng, tôi thích nhất cách giải của thầy giáo Võ Quốc Bá Cẩn giáo viên trường THCS Archimedes Academy Hà Nội. Mấy ngày sau tôi cũng nhận được một mở rộng rất đẹp cho câu bất đẳng thức thi IMO - 2020 cùng với cách giải bằng phương pháp quy nạp Toán học khá hay của bạn Lê Khánh Sỹ ở tỉnh Long An (xin phép không trình bày cách giải đó trong bài viết này). Từ cách giải độc đáo của thầy giáo Võ Quốc Bá Cẩn và mở rộng đẹp của bạn Lê Khánh Sỹ cho câu bất đẳng thức thi IMO - 2020 đã gợi mở để tôi hoàn thành bài viết này. Sau đây là lời giải câu bất đẳng thức thi IMO - 2020 cùng với một số mở rộng đưa ra để bạn đọc tham khảo.

---

**Bài toán 1 (IMO 2020).** Cho các số thực dương $$a, b, c, d$$ thỏa mãn $$a \geqslant b \geqslant c \geqslant d$$ và $$a + b + c + d = 1$$. Chứng minh rằng

$$(a + 2b + 3c + 4d) a^a b^b c^c d^d < 1. \qquad (1)$$

**Lời giải.** *(Võ Quốc Bá Cẩn)* Sử dụng bất đẳng thức AM-GM suy rộng ta được

$$a^a b^b c^c d^d \leqslant a^2 + b^2 + c^2 + d^2.$$

Từ đây, có thể thấy rằng phép chứng minh sẽ được hoàn tất nếu ta chứng minh được

$$(a + 2b + 3c + 4d)(a^2 + b^2 + c^2 + d^2) < 1.$$

Xét các trường hợp sau:

- Nếu $$a < \frac{1}{2}$$, khi đó ta có

$$\mathrm{VT}_{(1)} \leqslant (a + 3b + 3c + 3d)(a^2 + ab + ac + ad) = (3 - 2a)a = 1 + (1 - a)(2a - 1) < 1.$$

- Nếu $$a \geqslant \frac{1}{2}$$, khi đó ta có

$$\mathrm{VT}_{(1)} \leqslant (a + 3b + 3c + 3d)\left[a^2 + (b + c + d)^2\right] = (3 - 2a)\left[a^2 + (1 - a)^2\right] = 1 - 2(2a - 1)(1 - a)^2 < 1.$$

Tóm lại trong mọi trường hợp bất đẳng thức bài ra đều đúng. $$\square$$

---

## 1. Một số mở rộng

Cho $$n$$ số thực dương $$a_1, a_2, \dots, a_n$$ ($$n \in \mathbb{N}$$) có tổng bằng $$1$$.

**Mở rộng 1.** Với $$n \geqslant 3$$, giả sử $$a_1 = \max\{a_1, a_2, \dots, a_n\}$$. Chứng minh rằng

$$\left[a_1 + 3(a_2 + a_3 + \dots + a_n)\right] a_1^{a_1} a_2^{a_2} \cdots a_n^{a_n} < 1. \qquad (2)$$

**Lời giải.** Áp dụng bất đẳng thức AM-GM suy rộng ta được

$$a_1^{a_1} a_2^{a_2} \cdots a_n^{a_n} \leqslant a_1^2 + a_2^2 + \dots + a_n^2.$$

Suy ra

$$\mathrm{VT}_{(2)} \leqslant \left[a_1 + 3(a_2 + \dots + a_n)\right](a_1^2 + a_2^2 + \dots + a_n^2) = (3 - 2a_1)(a_1^2 + a_2^2 + \dots + a_n^2). \qquad (3)$$

Nếu $$a_1 = a_2 = \dots = a_n = \frac{1}{n}$$, thì

$$\mathrm{VT}_{(3)} = \left[\frac{1}{n} + 3\left(\frac{n - 1}{n}\right)\right]\left(\frac{1}{n}\right) = \frac{3n - 2}{n^2} < 1, \quad \forall n \geqslant 3.$$

Nếu $$n$$ số $$a_1, a_2, \dots, a_n$$ không bằng nhau tất cả và dùng giả thiết đã cho sẽ được

$$(a_1^2 + a_2^2 + \dots + a_n^2) < (a_1^2 + a_1 a_2 + \dots + a_1 a_n) = a_1,$$

$$a_1^2 + a_2^2 + \dots + a_n^2 < a_1^2 + (a_2 + \dots + a_n)^2 = a_1^2 + (1 - a_1)^2.$$

Do đó

$$\mathrm{VP}_{(3)} < (3 - 2a_1)a_1 = 1 + (1 - a_1)(2a_1 - 1) < 1, \quad \frac{1}{n} < a_1 < \frac{1}{2},$$

$$\mathrm{VP}_{(3)} < (3 - 2a_1)\left[a_1^2 + (1 - a_1)^2\right] = 1 - 2(2a_1 - 1)(1 - a_1)^2 \leqslant 1, \quad \frac{1}{2} \leqslant a_1 < 1.$$

Tóm lại $$\mathrm{VP}_{(3)} < 1$$ khi $$a_1 \in \left[\frac{1}{n}; 1\right)$$. Vậy

$$\mathrm{VT}_{(2)} \leqslant \mathrm{VP}_{(3)} < 1.$$

Chứng minh hoàn tất. $$\square$$

---

**Mở rộng 2.** Với $$n \geqslant 3$$, giả sử $$a_1 = \max\{a_1, a_2, \dots, a_n\}$$. Chứng minh rằng với $$k \geqslant 3$$, ta có

$$\left[a_1 + k(a_2 + a_3 + \dots + a_n)\right] a_1^{a_1} a_2^{a_2} \cdots a_n^{a_n} < \frac{k}{3}. \qquad (4)$$

**Lời giải.** Khi $$k = 3$$ chính là bất đẳng thức $$(2)$$.

Xét $$k > 3$$, khi đó

$$\begin{aligned}
\mathrm{VT}_{(4)} &= \left[a_1 + 3(a_2 + a_3 + \dots + a_n) + (k - 3)(a_2 + a_3 + \dots + a_n)\right] a_1^{a_1} a_2^{a_2} \cdots a_n^{a_n} \\
&= \left[a_1 + 3(a_2 + a_3 + \dots + a_n)\right] a_1^{a_1} a_2^{a_2} \cdots a_n^{a_n} + (k - 3)(a_2 + a_3 + \dots + a_n) a_1^{a_1} a_2^{a_2} \cdots a_n^{a_n}.
\end{aligned}$$

Theo $$(2)$$, ta được

$$\mathrm{VT}_{(4)} < 1 + (k - 3)(a_2 + a_3 + \dots + a_n) a_1^{a_1} a_2^{a_2} \cdots a_n^{a_n}.$$

Đến đây bài toán sẽ được chứng minh nếu chứng minh được

$$(a_2 + a_3 + \dots + a_n) a_1^{a_1} a_2^{a_2} \cdots a_n^{a_n} < \frac{1}{3}. \qquad (5)$$

Nếu $$a_1 = a_2 = \dots = a_n = \frac{1}{n}$$, thì

$$\mathrm{VT}_{(5)} = \left(\frac{n - 1}{n}\right)\left(\frac{1}{n}\right) = \frac{n - 1}{n^2} = \frac{1}{n} - \frac{1}{n^2} < \frac{1}{3}, \quad \forall n \geqslant 3.$$

Nếu $$n$$ số $$a_1, a_2, \dots, a_n$$ không bằng nhau tất cả, sử dụng giả thiết đã cho sẽ được

$$a_1^{a_1} a_2^{a_2} \cdots a_n^{a_n} < a_1^{a_1} a_1^{a_2} \cdots a_1^{a_n} = a_1^{a_1 + a_2 + \dots + a_n} = a_1.$$

Suy ra $$\mathrm{VT}_{(5)} < (1 - a_1)a_1$$. Nhưng

$$(1 - a_1)a_1 - \frac{1}{3} = -\left(a_1 - \frac{1}{2}\right)^2 - \frac{1}{12} < 0.$$

Do đó $$\mathrm{VT}_{(5)} < \frac{1}{3}$$. Vậy

$$\mathrm{VT}_{(4)} < 1 + \frac{k - 3}{3} = \frac{k}{3}.$$

Bài toán được chứng minh. $$\square$$

**Lời giải khác (cho $$k \geqslant 4$$).** Lời giải bài toán trong trường hợp $$k \geqslant 4$$ không cần dựa vào $$(2)$$ bất đẳng thức AM-GM suy rộng.

Từ giả thiết đã cho:

Nếu $$a_1 = a_2 = \dots = a_n = \frac{1}{n}$$ thì

$$\mathrm{VT}_{(4)} = \left[\frac{1}{n} + k\left(\frac{n - 1}{n}\right)\right]\left(\frac{1}{n}\right) = \frac{kn - (k - 1)}{n^2} = \frac{k}{n} - \frac{k - 1}{n^2} < \frac{k}{3}, \quad \forall n \geqslant 3,\, k \geqslant 4.$$

Nếu $$n$$ số $$a_1, a_2, \dots, a_n$$ không bằng nhau tất cả sẽ được

$$a_1^{a_1} a_2^{a_2} \cdots a_n^{a_n} < a_1^{a_1} a_1^{a_2} \cdots a_1^{a_n} = a_1^{a_1 + a_2 + \dots + a_n} = a_1.$$

Suy ra $$\mathrm{VT}_{(4)} < \left[k - (k - 1)a_1\right] a_1$$. Đến đây bài toán sẽ được chứng minh nếu chứng minh được

$$\left[k - (k - 1)a_1\right] a_1 \leqslant \frac{k}{3}, \quad \frac{1}{n} < a_1 < 1, \quad k \geqslant 4.$$

Thật vậy

$$\left[k - (k - 1)a_1\right] a_1 \leqslant \frac{k}{3} \Leftrightarrow 3(k - 1)a_1^2 - 3k a_1 + k \geqslant 0.$$

Xét tam thức bậc hai

$$f(a_1) = 3(k - 1)a_1^2 - 3k a_1 + k.$$

Có

$$\Delta = 9k^2 - 12k(k - 1) = 3k(4 - k) \leqslant 0, \quad \forall k \geqslant 4.$$

Mà hệ số của $$a_1^2$$ là $$3(k - 1) > 0$$. Do đó

$$f(a_1) = 3(k - 1)a_1^2 - 3k a_1 + k \geqslant 0,$$

với $$\frac{1}{n} < a_1 < 1$$, $$k \geqslant 4$$. $$\square$$

---

**Mở rộng 3.** Với $$n \geqslant 4$$, giả sử $$a_1 \geqslant a_2 \geqslant \dots \geqslant a_n$$. Chứng minh rằng

$$(a_1 + 2a_2 + 3a_3 + \dots + n a_n) a_1^{a_1} a_2^{a_2} \cdots a_n^{a_n} < \frac{n + 2}{6}. \qquad (6)$$

**Lời giải.** Khi $$n = 4$$ ta được bất đẳng thức $$(1)$$.

Xét $$n > 4$$ và từ giả thiết ta có

$$(a_1 + 2a_2 + 3a_3 + \dots + n a_n) \leqslant \left[a_1 + \frac{n + 2}{2}(a_2 + \dots + a_n)\right].$$

Do đó

$$\mathrm{VT}_{(6)} \leqslant \left[a_1 + \frac{n + 2}{2}(a_2 + \dots + a_n)\right] a_1^{a_1} a_2^{a_2} \cdots a_n^{a_n}.$$

Sử dụng $$(4)$$, ta được

$$\left[a_1 + \frac{n + 2}{2}(a_2 + \dots + a_n)\right] a_1^{a_1} a_2^{a_2} \cdots a_n^{a_n} < \frac{n + 2}{6}.$$

Vậy

$$(a_1 + 2a_2 + 3a_3 + \dots + n a_n) a_1^{a_1} a_2^{a_2} \cdots a_n^{a_n} < \frac{n + 2}{6}.$$

Chứng minh hoàn tất. $$\square$$

---

Trước khi kết thúc bài viết tác giả xin đề nghị đọc giả tham gia giải các bài toán mở rộng sau:

**Mở rộng 4.** Với $$n \geqslant 3$$, giả sử $$a_1 = \max\{a_1, a_2, \dots, a_n\}$$. Gọi $$(x_1, x_2, \dots, x_n)$$ là một hoán vị tùy ý của $$(a_1, a_2, \dots, a_n)$$. Chứng minh rằng

$$\left[a_1 + k(a_2 + a_3 + \dots + a_n)\right] a_1^{x_1} a_2^{x_2} \cdots a_n^{x_n} < \frac{k}{3}, \quad k \geqslant 3.$$

**Mở rộng 5.** Với $$n \geqslant 4$$, giả sử $$a_1 \geqslant a_2 \geqslant \dots \geqslant a_n$$. Gọi $$(x_1, x_2, \dots, x_n)$$ là một hoán vị tùy ý của $$(a_1, a_2, \dots, a_n)$$. Chứng minh rằng

$$\left[a_1 + 2a_2 + 3a_3 + \dots + n a_n\right] a_1^{x_1} a_2^{x_2} \cdots a_n^{x_n} < \frac{n + 2}{6}.$$

Cho $$n$$ số thực dương $$a_1, a_2, \dots, a_n$$ ($$n \in \mathbb{N}$$) thỏa mãn $$\sum_{i=1}^{n} a_i^{\alpha} = 1$$, $$\alpha > 0$$.

**Mở rộng 6.** Với $$n \geqslant 3$$, giả sử $$a_1 = \max\{a_1, a_2, \dots, a_n\}$$. Chứng minh rằng

$$\left[a_1 + k(a_2 + a_3 + \dots + a_n)\right] (a_1^{\alpha + 1} + a_2^{\alpha + 1} + \dots + a_n^{\alpha + 1}) < \frac{k}{3}, \quad k \geqslant 3.$$

**Mở rộng 7.** Với $$n \geqslant 4$$, giả sử $$a_1 \geqslant a_2 \geqslant \dots \geqslant a_n$$. Chứng minh rằng

$$\left[a_1 + 2a_2 + 3a_3 + \dots + n a_n\right] a_1^{a_1^{\alpha}} a_2^{a_2^{\alpha}} \cdots a_n^{a_n^{\alpha}} < \frac{n + 2}{6}.$$

---

## Tài liệu tham khảo

1. Trần Nam Dũng, 2017, *Phương pháp giải toán qua các bài toán Olympic*, Nhà xuất bản Thế giới.
2. Ngô Văn Thái, 2020, *Một số bất đẳng thức trong các kỳ thi Olympic Toán học Quốc Tế*, Tạp chí Epsilon Việt Nam.
3. Tạp chí Toán học và Tuổi trẻ Việt Nam.
4. Tạp chí Pi Việt Nam.
5. Tạp chí Epsilon Việt Nam.
6. Các tài liệu tổng hợp từ mạng Internet.
