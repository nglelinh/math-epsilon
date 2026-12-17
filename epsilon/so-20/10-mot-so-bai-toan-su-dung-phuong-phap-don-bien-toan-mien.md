---
layout: epsilon_article
issue_slug: "so-20"
slug: "mot-so-bai-toan-su-dung-phuong-phap-don-bien-toan-mien"
section: "Chuyên đề Olympic"
title: "Một số bài toán sử dụng phương pháp dồn biến toàn miền"
author: "Võ Quốc Bá Cẩn"
pages: "82–96"
year: 2021
lang: vi
permalink: /epsilon/so-20/mot-so-bai-toan-su-dung-phuong-phap-don-bien-toan-mien/
---

## Giới thiệu

Bài toán bất đẳng thức trong đề thi IMO 2021 (bài số 2, ngày thi thứ nhất) là một trong những bài toán khó nhất của kỳ thi năm nay. Trong 619 thí sinh tham dự cuộc thi, chỉ có 16 thí sinh đạt trọn vẹn điểm 7 và có đến 522 thí sinh đạt điểm 0 ở bài này.

Trong các ý tưởng tiếp cận bài toán hay và khó này, ý tưởng sử dụng phương pháp quy nạp kết hợp với phương pháp dồn biến toàn miền là một hướng đi hết sức tự nhiên. Dồn biến toàn miền là một phương pháp giảm biến rất hiệu quả đối với các bất đẳng thức nhiều biến. Trong bài viết này, chúng tôi sẽ giới thiệu một số bài toán có thể sử dụng phương pháp này để giải.

---

**Bài toán 1.** Cho số nguyên $$n \geqslant 4$$ và các số thực không âm $$a_1, a_2, \dots, a_n$$. Chứng minh rằng

$$\left(\sum_{i=1}^{n} a_i\right)^2 \geqslant 4 \sum_{i=1}^{n} a_i a_{i+1}, \qquad (1)$$

trong đó các chỉ số được xét theo chu kỳ $$n$$.

**Lời giải.** Ta sẽ chứng minh bằng quy nạp theo $$n$$. Với $$n = 4$$, bất đẳng thức $$(1)$$ trở thành

$$(a_1 + a_2 + a_3 + a_4)^2 \geqslant 4(a_1 a_2 + a_2 a_3 + a_3 a_4 + a_4 a_1),$$

hay

$$(a_1 + a_2 + a_3 + a_4)^2 \geqslant 4(a_1 + a_3)(a_2 + a_4).$$

Bất đẳng thức này hiển nhiên đúng theo bất đẳng thức AM-GM. Như vậy, khẳng định của bài toán đúng với $$n = 4$$. Bây giờ, giả sử khẳng định đúng đến $$n$$ ($$n \geqslant 4$$), ta sẽ chứng minh

$$\left(\sum_{i=1}^{n+1} a_i\right)^2 \geqslant 4 \sum_{i=1}^{n+1} a_i a_{i+1} \qquad (2)$$

với mọi số thực không âm $$a_1, a_2, \dots, a_{n+1}$$. Thay $$(a_1, \dots, a_{n+1})$$ bởi $$(x + b_1, \dots, x + b_{n+1})$$ với $$b_1, b_2, \dots, b_{n+1}$$ là các số thực không âm và $$x$$ là số thực thỏa mãn $$x \geqslant -\min\{b_1, b_2, \dots, b_{n+1}\}$$. Bất đẳng thức $$(2)$$ có thể được viết lại dưới dạng $$f(x) \geqslant 0$$, trong đó

$$f(x) = \left[\sum_{i=1}^{n+1} (x + b_i)\right]^2 - 4 \sum_{i=1}^{n+1} (x + b_i)(x + b_{i+1}).$$

Ta có

$$f'(x) = 2(n+1)\sum_{i=1}^{n+1} (x + b_i) - 8\sum_{i=1}^{n+1} (x + b_i) = 2(n-3)\sum_{i=1}^{n+1} a_i \geqslant 0.$$

Suy ra $$f(x)$$ là hàm đồng biến trên miền $$\left[-\min\{b_1, b_2, \dots, b_{n+1}\}, +\infty\right)$$. Từ đó $$f(x)$$ đạt giá trị nhỏ nhất tại $$x = -\min\{b_1, b_2, \dots, b_{n+1}\}$$. Như vậy, để chứng minh bất đẳng thức $$(2)$$, ta chỉ cần xét $$x = -\min\{b_1, b_2, \dots, b_{n+1}\}$$, tức trong các số $$a_i$$ có một số bằng $$0$$. Không mất tính tổng quát, giả sử $$a_{n+1} = 0$$. Khi đó, bất đẳng thức $$(2)$$ trở thành

$$\left(\sum_{i=1}^{n} a_i\right)^2 \geqslant 4 \sum_{i=1}^{n-1} a_i a_{i+1}.$$

Sử dụng giả thiết quy nạp, ta có

$$4 \sum_{i=1}^{n-1} a_i a_{i+1} \leqslant 4 \sum_{i=1}^{n} a_i a_{i+1} \leqslant \left(\sum_{i=1}^{n} a_i\right)^2.$$

Bất đẳng thức $$(2)$$ được chứng minh xong. Như vậy, khẳng định của bài toán cũng đúng đến $$n + 1$$. Theo nguyên lý quy nạp, ta có khẳng định đúng với mọi số nguyên $$n \geqslant 4$$. $$\square$$

---

**Bài toán 2.** Cho số nguyên $$n \geqslant 4$$ và các số thực không âm $$x_1, x_2, \dots, x_n$$. Chứng minh rằng

$$\left(\sum_{i=1}^{n} x_i\right)^2 \geqslant \min\left\{\frac{n}{3},\, \frac{8}{3}\right\} \sum_{i=1}^{n} x_i(x_{i+1} + x_{i+2} + x_{i+3}), \qquad (1)$$

trong đó các chỉ số được xét theo chu kỳ $$n$$.

**Lời giải.** Ta sẽ sử dụng quy nạp theo $$n$$. Với $$n = 4$$, bất đẳng thức $$(1)$$ trở thành

$$\left(\sum_{i=1}^{4} x_i\right)^2 \geqslant \frac{4}{3} \sum_{i=1}^{4} x_i(x_{i+1} + x_{i+2} + x_{i+3}).$$

Bất đẳng thức này đúng do

$$\sum_{i=1}^{4} x_i(x_{i+1} + x_{i+2} + x_{i+3}) = \left(\sum_{i=1}^{4} x_i\right)^2 - \sum_{i=1}^{4} x_i^2 \leqslant \left(\sum_{i=1}^{4} x_i\right)^2 - \frac{1}{4}\left(\sum_{i=1}^{4} x_i\right)^2 = \frac{3}{4}\left(\sum_{i=1}^{4} x_i\right)^2.$$

Với $$n = 5$$, bất đẳng thức $$(1)$$ trở thành

$$\left(\sum_{i=1}^{5} x_i\right)^2 \geqslant \frac{5}{3} \sum_{i=1}^{5} x_i(x_{i+1} + x_{i+2} + x_{i+3}).$$

Bất đẳng thức này đúng do

$$\left(\sum_{i=1}^{5} x_i\right)^2 - \frac{5}{3} \sum_{i=1}^{5} x_i(x_{i+1} + x_{i+2} + x_{i+3}) = \frac{1}{6} \sum_{i=1}^{5} (x_i - 2x_{i+2} + x_{i+4})^2 \geqslant 0.$$

Với $$n = 6$$, bất đẳng thức $$(1)$$ trở thành

$$\left(\sum_{i=1}^{6} x_i\right)^2 \geqslant 2 \sum_{i=1}^{6} x_i(x_{i+1} + x_{i+2} + x_{i+3}).$$

Bất đẳng thức này đúng do

$$\left(\sum_{i=1}^{6} x_i\right)^2 - 2 \sum_{i=1}^{6} x_i(x_{i+1} + x_{i+2} + x_{i+3}) = (x_1 - x_4)^2 + (x_2 - x_5)^2 + (x_3 - x_6)^2 \geqslant 0.$$

Với $$n = 7$$, bất đẳng thức $$(1)$$ trở thành

$$\left(\sum_{i=1}^{7} x_i\right)^2 \geqslant \frac{7}{3} \sum_{i=1}^{7} x_i(x_{i+1} + x_{i+2} + x_{i+3}).$$

Bất đẳng thức này đúng do

$$\begin{aligned}
\sum_{i=1}^{7} x_i(x_{i+1} + x_{i+2} + x_{i+3}) &= \sum_{1 \leqslant i < j \leqslant 7} x_i x_j = \frac{1}{2}\left(\sum_{i=1}^{7} x_i\right)^2 - \frac{1}{2} \sum_{i=1}^{7} x_i^2 \\
&\leqslant \frac{1}{2}\left(\sum_{i=1}^{7} x_i\right)^2 - \frac{1}{14}\left(\sum_{i=1}^{7} x_i\right)^2 = \frac{3}{7}\left(\sum_{i=1}^{7} x_i\right)^2.
\end{aligned}$$

Với $$n = 8$$, bất đẳng thức $$(1)$$ trở thành

$$\left(\sum_{i=1}^{8} x_i\right)^2 \geqslant \frac{8}{3} \sum_{i=1}^{8} x_i(x_{i+1} + x_{i+2} + x_{i+3}).$$

Đặt $$y_1 = x_1 + x_5$$, $$y_2 = x_2 + x_6$$, $$y_3 = x_3 + x_7$$ và $$y_4 = x_4 + x_8$$, ta có

$$\begin{aligned}
\sum_{i=1}^{8} x_i(x_{i+1} + x_{i+2} + x_{i+3}) &= \sum_{1 \leqslant i < j \leqslant 4} y_i y_j = \frac{1}{2}\left(\sum_{i=1}^{4} y_i\right)^2 - \frac{1}{2} \sum_{i=1}^{4} y_i^2 \\
&\leqslant \frac{1}{2}\left(\sum_{i=1}^{4} y_i\right)^2 - \frac{1}{8}\left(\sum_{i=1}^{4} y_i\right)^2 = \frac{3}{8}\left(\sum_{i=1}^{4} y_i\right)^2 \\
&= \frac{3}{8}\left(\sum_{i=1}^{8} x_i\right)^2.
\end{aligned}$$

Như vậy, bất đẳng thức $$(1)$$ cũng đúng trong trường hợp $$n = 8$$. Bây giờ, giả sử bất đẳng thức $$(1)$$ đúng đến $$n$$ ($$n \geqslant 8$$), ta sẽ chứng minh

$$\left(\sum_{i=1}^{n+1} x_i\right)^2 \geqslant \frac{8}{3} \sum_{i=1}^{n+1} x_i(x_{i+1} + x_{i+2} + x_{i+3}) \qquad (2)$$

với mọi số thực không âm $$x_1, \dots, x_{n+1}$$. Thay $$(x_1, x_2, \dots, x_{n+1})$$ bởi $$(x + b_1, x + b_2, \dots, x + b_{n+1})$$ với $$b_1, b_2, \dots, b_{n+1}$$ là các số thực không âm và $$x$$ là số thực thỏa mãn $$x \geqslant -\min\{b_1, b_2, \dots, b_{n+1}\}$$. Bất đẳng thức $$(2)$$ có thể được viết lại dưới dạng $$f(x) \geqslant 0$$, trong đó

$$f(x) = \left[\sum_{i=1}^{n+1} (x + b_i)\right]^2 - \frac{8}{3} \sum_{i=1}^{n+1} (x + b_i)(3x + b_{i+1} + b_{i+2} + b_{i+3}).$$

Ta có

$$f'(x) = 2(n+1)\sum_{i=1}^{n+1} (x + b_i) - 14\sum_{i=1}^{n+1} (x + b_i) = 2(n-6)\sum_{i=1}^{n+1} x_i \geqslant 0.$$

Suy ra $$f(x)$$ là hàm đồng biến trên miền $$\left[-\min\{b_1, b_2, \dots, b_{n+1}\}, +\infty\right)$$. Từ đó $$f(x)$$ đạt giá trị nhỏ nhất tại $$x = -\min\{b_1, b_2, \dots, b_{n+1}\}$$. Như vậy, để chứng minh bất đẳng thức $$(2)$$, ta chỉ cần xét $$x = -\min\{b_1, b_2, \dots, b_{n+1}\}$$, tức trong các số $$x_i$$ có một số bằng $$0$$. Không mất tính tổng quát, giả sử $$x_{n+1} = 0$$. Khi đó, bất đẳng thức $$(2)$$ trở thành

$$\left(\sum_{i=1}^{n} x_i\right)^2 \geqslant \frac{8}{3}\left[\sum_{i=1}^{n-3} x_i(x_{i+1} + x_{i+2} + x_{i+3}) + x_{n-2}(x_{n-1} + x_n) + x_{n-1}(x_n + x_1) + x_n(x_1 + x_2)\right]. \qquad (3)$$

Chú ý rằng $$x_{n-2}(x_{n-1} + x_n) \leqslant x_{n-2}(x_{n-1} + x_n + x_1)$$, $$x_{n-1}(x_n + x_1) \leqslant x_{n-1}(x_n + x_1 + x_2)$$ và $$x_n(x_1 + x_2) \leqslant x_n(x_1 + x_2 + x_3)$$. Từ các bất đẳng thức này và giả thiết quy nạp, ta có

$$\mathrm{VP}_{(3)} \leqslant \frac{8}{3}\sum_{i=1}^{n} x_i(x_{i+1} + x_{i+2} + x_{i+3}) \leqslant \left(\sum_{i=1}^{n} x_i\right)^2.$$

Bất đẳng thức $$(2)$$ được chứng minh. Điều này chứng tỏ khẳng định của bài toán cũng đúng với $$n + 1$$. Theo nguyên lý quy nạp, ta có khẳng định đúng với mọi số nguyên $$n \geqslant 4$$. $$\square$$

---

**Bài toán 3.** Cho số nguyên $$n \geqslant 3$$ và các số thực không âm $$a_1, a_2, \dots, a_n$$ thỏa mãn $$a_1 + a_2 + \dots + a_n = 3$$. Chứng minh rằng

$$\sum_{i=1}^{n} a_i^2 a_{i+1} + \frac{1}{n^2 - 7n + 13} \sum_{1 \leqslant i < j < k \leqslant n} a_i a_j a_k \leqslant 4,$$

trong đó các chỉ số được xét theo chu kỳ $$n$$.

**Lời giải.** Bất đẳng thức cần chứng minh tương đương với

$$\sum_{i=1}^{n} a_i^2 a_{i+1} + \frac{1}{n^2 - 7n + 13} \sum_{1 \leqslant i < j < k \leqslant n} a_i a_j a_k \leqslant \frac{4}{27}\left(\sum_{i=1}^{n} a_i\right)^3. \qquad (1)$$

Bỏ qua điều kiện $$a_1 + a_2 + \dots + a_n = 3$$, ta sẽ chứng minh bất đẳng thức $$(1)$$ đúng với mọi số thực không âm $$a_1, a_2, \dots, a_n$$ bằng quy nạp theo $$n$$. Với $$n = 3$$, ta phải chứng minh

$$a_1^2 a_2 + a_2^2 a_3 + a_3^2 a_1 + a_1 a_2 a_3 \leqslant \frac{4}{27}(a_1 + a_2 + a_3)^3.$$

Không mất tính tổng quát, giả sử $$a_2$$ nằm giữa $$a_1$$ và $$a_3$$. Khi đó, ta có $$a_3(a_2 - a_1)(a_2 - a_3) \leqslant 0$$, suy ra $$a_2^2 a_3 + a_3^2 a_1 \leqslant a_1 a_2 a_3 + a_2 a_3^2$$. Sử dụng đánh giá này kết hợp với bất đẳng thức AM-GM, ta được

$$\begin{aligned}
a_1^2 a_2 + a_2^2 a_3 + a_3^2 a_1 + a_1 a_2 a_3 &\leqslant a_1^2 a_2 + a_1 a_2 a_3 + a_2 a_3^2 + a_1 a_2 a_3 = a_2(a_3 + a_1)^2 \\
&= 4 \cdot a_2 \cdot \frac{a_3 + a_1}{2} \cdot \frac{a_3 + a_1}{2} \leqslant 4\left(\frac{a_2 + \frac{a_3 + a_1}{2} + \frac{a_3 + a_1}{2}}{3}\right)^3 \\
&= \frac{4}{27}(a_1 + a_2 + a_3)^3.
\end{aligned}$$

Như vậy, bất đẳng thức $$(1)$$ đúng với $$n = 3$$. Bây giờ, giả sử bất đẳng thức $$(1)$$ đúng đến $$n$$ ($$n \geqslant 3$$), ta sẽ chứng minh bất đẳng thức (trường hợp $$n + 1$$ biến của bài toán)

$$\sum_{i=1}^{n+1} a_i^2 a_{i+1} + \frac{1}{n^2 - 5n + 7} \sum_{1 \leqslant i < j < k \leqslant n+1} a_i a_j a_k \leqslant \frac{4}{27}\left(\sum_{i=1}^{n+1} a_i\right)^3 \qquad (2)$$

cũng đúng với mọi $$a_1, a_2, \dots, a_{n+1} \geqslant 0$$. Thay $$(a_1, a_2, \dots, a_{n+1})$$ bởi $$(x + b_1, x + b_2, \dots, x + b_{n+1})$$ với $$b_1, b_2, \dots, b_{n+1}$$ là các số thực không âm và $$x$$ là số thực thỏa mãn $$x \geqslant -\min\{b_1, b_2, \dots, b_{n+1}\}$$. Bất đẳng thức $$(2)$$ có thể được viết lại dưới dạng $$f(x) \geqslant 0$$, trong đó

$$f(x) = \frac{4}{27}\left[\sum_{i=1}^{n+1} (x + b_i)\right]^3 - \sum_{i=1}^{n+1} (x + b_i)^2 (x + b_{i+1}) - \frac{1}{n^2 - 5n + 7} \sum_{1 \leqslant i < j < k \leqslant n+1} (x + b_i)(x + b_j)(x + b_k).$$

Ta có

$$\begin{aligned}
f'(x) &= \frac{4}{9}(n+1)\left[\sum_{i=1}^{n+1} (x + b_i)\right]^2 - \sum_{i=1}^{n+1} (x + b_i)^2 - 2\sum_{i=1}^{n+1} (x + b_i)(x + b_j) \\
&\qquad - \frac{n - 1}{n^2 - 5n + 7} \sum_{1 \leqslant i < j \leqslant n+1} (x + b_i)(x + b_j) \\
&= \frac{4}{9}(n+1)\left(\sum_{i=1}^{n+1} a_i\right)^2 - \sum_{i=1}^{n+1} a_i^2 - 2\sum_{i=1}^{n+1} a_i a_{i+1} - \frac{n - 1}{n^2 - 5n + 7} \sum_{1 \leqslant i < j \leqslant n+1} a_i a_j.
\end{aligned}$$

Vì $$\sum_{i=1}^{n+1} a_i^2 + 2\sum_{i=1}^{n+1} a_i a_{i+1} \leqslant \left(\sum_{i=1}^{n+1} a_i\right)^2$$ và $$\sum_{1 \leqslant i < j \leqslant n+1} a_i a_j \leqslant \frac{n}{2(n+1)}\left(\sum_{i=1}^{n+1} a_i\right)^2$$ nên

$$\begin{aligned}
f'(x) &\geqslant \left[\frac{4}{9}(n+1) - 1 - \frac{n(n-1)}{2(n+1)(n^2 - 5n + 7)}\right]\left(\sum_{i=1}^{n+1} a_i\right)^2 \\
&= \frac{(n-2)\left[(n-3)(8n^2 - 2n - 11) + 2\right]}{18(n+1)(n^2 - 5n + 7)}\left(\sum_{i=1}^{n+1} a_i\right)^2 \geqslant 0.
\end{aligned}$$

Suy ra $$f(x)$$ là hàm đồng biến trên miền $$\left[-\min\{b_1, b_2, \dots, b_{n+1}\}, +\infty\right)$$. Từ đó $$f(x)$$ đạt giá trị nhỏ nhất tại $$x = -\min\{b_1, b_2, \dots, b_{n+1}\}$$. Như vậy, để chứng minh bất đẳng thức $$(2)$$, ta chỉ cần xét $$x = -\min\{b_1, b_2, \dots, b_{n+1}\}$$, tức trong các số $$a_i$$ có một số bằng $$0$$. Không mất tính tổng quát, giả sử $$a_{n+1} = 0$$. Khi đó, bất đẳng thức $$(2)$$ trở thành

$$\sum_{i=1}^{n-1} a_i^2 a_{i+1} + \frac{1}{n^2 - 5n + 7} \sum_{1 \leqslant i < j < k \leqslant n} a_i a_j a_k \leqslant \frac{4}{27}\left(\sum_{i=1}^{n} a_i\right)^3. \qquad (3)$$

Vì $$n^2 - 5n + 7 \geqslant n^2 - 7n + 13$$ và $$\sum_{i=1}^{n-1} a_i^2 a_{i+1} \leqslant \sum_{i=1}^{n} a_i^2 a_{i+1}$$ nên theo giả thiết quy nạp, ta có

$$\mathrm{VT}_{(3)} \leqslant \sum_{i=1}^{n} a_i^2 a_{i+1} + \frac{1}{n^2 - 7n + 13} \sum_{1 \leqslant i < j < k \leqslant n} a_i a_j a_k \leqslant \frac{4}{27}\left(\sum_{i=1}^{n} a_i\right)^3 = \mathrm{VP}_{(3)}.$$

Bất đẳng thức $$(2)$$ được chứng minh xong. Như vậy, bất đẳng thức $$(1)$$ cũng đúng đến $$n + 1$$. Theo nguyên lý quy nạp, ta có bất đẳng thức $$(1)$$ đúng với mọi số nguyên $$n \geqslant 3$$. $$\square$$

---

**Bài toán 4 (Iran, 2006).** Cho số nguyên dương $$n$$ và các số thực $$x_1, x_2, \dots, x_n$$. Chứng minh rằng

$$\sum_{i=1}^{n} \sum_{j=1}^{n} \lvert x_i + x_j \rvert \geqslant n \sum_{i=1}^{n} \lvert x_i \rvert.$$

**Lời giải.** Ta sẽ chứng minh khẳng định đã cho bằng quy nạp theo $$n$$. Với $$n = 1$$ và $$n = 2$$, khẳng định hiển nhiên đúng. Giả sử khẳng định đúng đến $$n$$ ($$n \geqslant 2$$), ta sẽ chứng minh

$$\sum_{i=1}^{n+1} \sum_{j=1}^{n+1} \lvert x_i + x_j \rvert \geqslant (n+1) \sum_{i=1}^{n+1} \lvert x_i \rvert \qquad (1)$$

với mọi số thực $$x_1, x_2, \dots, x_{n+1}$$. Thay $$(x_1, x_2, \dots, x_{n+1})$$ bởi $$(x + a_1, x + a_2, \dots, x + a_{n+1})$$ với $$x$$ là số thực nào đó. Bất đẳng thức $$(1)$$ có thể được viết lại dưới dạng $$f(x) \geqslant 0$$, trong đó

$$f(x) = \sum_{i=1}^{n+1} \sum_{j=1}^{n+1} \lvert 2x + a_i + a_j \rvert - (n+1) \sum_{i=1}^{n+1} \lvert x + a_i \rvert.$$

Đặt $$M = \max\left\{-\frac{a_i + a_j}{2},\, -a_i\right\}$$ và $$m = \min\left\{-\frac{a_i + a_j}{2},\, -a_i\right\}$$. Với $$x \geqslant M$$, ta có $$f(x)$$ là hàm bậc nhất và đồng biến theo $$x$$ nên $$f(x)$$ đạt giá trị nhỏ nhất tại $$x = M$$. Như vậy, ta chỉ cần chứng minh $$f(M) \geqslant 0$$, hay nói cách khác, ta chỉ cần chứng minh bất đẳng thức $$(1)$$ trong trường hợp $$x_i = 0$$ hoặc $$x_i + x_j = 0$$ với $$i, j$$ là các chỉ số nào đó.

Với $$x \leqslant m$$, ta có $$f(x)$$ là hàm bậc nhất và nghịch biến theo $$x$$ nên $$f(x)$$ đạt giá trị nhỏ nhất tại $$x = m$$. Như vậy, ta chỉ cần chứng minh $$f(m) \geqslant 0$$, hay nói cách khác, ta chỉ cần chứng minh bất đẳng thức $$(1)$$ trong trường hợp $$x_i = 0$$ hoặc $$x_i + x_j = 0$$ với $$i, j$$ là các chỉ số nào đó.

Với $$m \leqslant x \leqslant M$$, ta có thể chia đoạn $$[m, M]$$ thành từng đoạn nhỏ, trong đó đầu mút của mỗi đoạn nhỏ đều là $$-a_i$$ hoặc $$-\frac{a_i + a_j}{2}$$, để khử dấu giá trị tuyệt đối trong các số hạng của $$f(x)$$. Ứng với mỗi đoạn nhỏ, ta thấy hàm số $$f(x)$$ thu được là một hàm tuyến tính theo $$x$$ (một trường hợp riêng của hàm lồi và hàm lõm), do đó $$f(x)$$ sẽ đạt giá trị nhỏ nhất tại một trong hai đầu mút của mỗi đoạn. Như vậy, để chứng minh bất đẳng thức $$f(x) \geqslant 0$$, ta chỉ cần xét $$x$$ nhận giá trị tại đầu mút của mỗi đoạn nhỏ, hay nói cách khác, ta chỉ cần chứng minh bất đẳng thức $$(1)$$ trong trường hợp $$x_i = 0$$ hoặc $$x_i + x_j = 0$$ với $$i, j$$ là các chỉ số nào đó.

Tóm lại, trong mọi trường hợp, ta chỉ cần chứng minh bất đẳng thức $$(1)$$ khi tồn tại chỉ số $$i$$ sao cho $$x_i = 0$$ hoặc tồn tại hai chỉ số $$i, j$$ phân biệt sao cho $$x_i + x_j = 0$$.

**Trường hợp 1: Tồn tại chỉ số $$i$$ sao cho $$x_i = 0$$.** Giả sử $$x_{n+1} = 0$$, khi đó ta có

$$\mathrm{VT}_{(1)} = 2\sum_{i=1}^{n+1} \lvert x_i \rvert + 2\sum_{1 \leqslant i < j \leqslant n+1} \lvert x_i + x_j \rvert = 2\sum_{i=1}^{n} \lvert x_i \rvert + \sum_{i=1}^{n} \sum_{j=1}^{n} \lvert x_i + x_j \rvert$$

và

$$\mathrm{VP}_{(1)} = \sum_{i=1}^{n} \lvert x_i \rvert + n \sum_{i=1}^{n} \lvert x_i \rvert.$$

Theo giả thiết quy nạp, ta có

$$\sum_{i=1}^{n} \sum_{j=1}^{n} \lvert x_i + x_j \rvert \geqslant n \sum_{i=1}^{n} \lvert x_i \rvert.$$

Mặt khác, ta cũng có $$2\sum_{i=1}^{n} \lvert x_i \rvert \geqslant \sum_{i=1}^{n} \lvert x_i \rvert$$. Do đó, bất đẳng thức $$(1)$$ đúng trong trường hợp này.

**Trường hợp 2: Tồn tại hai chỉ số $$i, j$$ phân biệt sao cho $$x_i + x_j = 0$$.** Không mất tính tổng quát, giả sử $$x_n + x_{n+1} = 0$$, khi đó ta có

$$\begin{aligned}
\mathrm{VT}_{(1)} &= 2\sum_{i=1}^{n+1} \lvert x_i \rvert + 2\sum_{1 \leqslant i < j \leqslant n+1} \lvert x_i + x_j \rvert \\
&= 2\sum_{i=1}^{n+1} \lvert x_i \rvert + 2\sum_{1 \leqslant i < j \leqslant n-1} \lvert x_i + x_j \rvert + 2\sum_{i=1}^{n} \lvert x_i + x_{n+1} \rvert + 2\sum_{i=1}^{n-1} \lvert x_i + x_n \rvert \\
&= 4\lvert x_n \rvert + \sum_{i=1}^{n-1} \sum_{j=1}^{n-1} \lvert x_i + x_j \rvert + 2\sum_{i=1}^{n-1} (\lvert x_n + x_i \rvert + \lvert x_n - x_i \rvert)
\end{aligned}$$

và

$$\mathrm{VP}_{(1)} = (n-1)\sum_{i=1}^{n-1} \lvert x_i \rvert + 2\sum_{i=1}^{n-1} \lvert x_i \rvert + 2(n+1)\lvert x_n \rvert.$$

Theo giả thiết quy nạp, ta có

$$\sum_{i=1}^{n-1} \sum_{j=1}^{n-1} \lvert x_i + x_j \rvert \geqslant (n-1)\sum_{i=1}^{n-1} \lvert x_i \rvert.$$

Mặt khác, ta lại có

$$\begin{aligned}
4\lvert x_n \rvert + 2\sum_{i=1}^{n-1} (\lvert x_n + x_i \rvert + \lvert x_n - x_i \rvert) &= 4\lvert x_n \rvert + 2\sum_{i=1}^{n-1} (2\max\{\lvert x_n \rvert,\, \lvert x_i \rvert\}) \\
&\geqslant 4\lvert x_n \rvert + 2\sum_{i=1}^{n-1} (\lvert x_n \rvert + \lvert x_i \rvert) \\
&= 2(n+1)\lvert x_n \rvert + 2\sum_{i=1}^{n-1} \lvert x_i \rvert.
\end{aligned}$$

Do đó, bất đẳng thức $$(1)$$ cũng đúng trong trường hợp này. Tóm lại, bất đẳng thức $$(1)$$ luôn đúng trong mọi trường hợp. Suy ra khẳng định bài toán cũng đúng trong trường hợp $$n + 1$$ số. Theo nguyên lý quy nạp, ta có khẳng định đúng với mọi số nguyên dương $$n$$. $$\square$$

---

**Bài toán 5 (IMO, 2021).** Cho số nguyên dương $$n$$ và các số thực $$a_1, a_2, \dots, a_n$$. Chứng minh rằng

$$\sum_{i=1}^{n} \sum_{j=1}^{n} \sqrt{\lvert a_i + a_j \rvert} \geqslant \sum_{i=1}^{n} \sum_{j=1}^{n} \sqrt{\lvert a_i - a_j \rvert}.$$

**Lời giải.** Trước hết, ta chứng minh bổ đề sau.

**Bổ đề.** *Cho các số thực $$a_1 \leqslant a_2 \leqslant \dots \leqslant a_n$$. Khi đó, hàm số*

$$f(x) = \sqrt{\lvert x - a_1 \rvert} + \sqrt{\lvert x - a_2 \rvert} + \dots + \sqrt{\lvert x - a_n \rvert}$$

*đạt giá trị nhỏ nhất tại $$x = a_i$$ với $$i$$ là một số nào đó thuộc $$\{1, 2, \dots, n\}$$.*

*Chứng minh.* Với $$x \geqslant a_n$$, ta có $$f(x) = \sqrt{x - a_1} + \sqrt{x - a_2} + \dots + \sqrt{x - a_n}$$ là hàm đồng biến theo $$x$$ nên trên miền $$[a_n, +\infty)$$, $$f(x)$$ đạt giá trị nhỏ nhất tại $$x = a_n$$.

Với $$x \leqslant a_1$$, ta có $$f(x) = \sqrt{a_1 - x} + \sqrt{a_2 - x} + \dots + \sqrt{a_n - x}$$ là hàm nghịch biến theo $$x$$ nên trên miền $$(-\infty, a_1]$$, $$f(x)$$ đạt giá trị nhỏ nhất tại $$x = a_1$$.

Xét trường hợp tồn tại $$k \in \{1, 2, \dots, n-1\}$$ sao cho $$a_k \leqslant x \leqslant a_{k+1}$$, ta có

$$f(x) = \sqrt{x - a_1} + \dots + \sqrt{x - a_k} + \sqrt{a_{k+1} - x} + \dots + \sqrt{a_n - x}.$$

Lúc này, bằng tính toán trực tiếp, ta thấy

$$f'(x) = \frac{1}{2}\left(\frac{1}{\sqrt{x - a_1}} + \dots + \frac{1}{\sqrt{x - a_k}} - \frac{1}{\sqrt{a_{k+1} - x}} - \dots - \frac{1}{\sqrt{a_n - x}}\right)$$

là một hàm nghịch biến theo $$x$$ nên $$f(x)$$ là một hàm lõm trên $$[a_k, a_{k+1}]$$. Từ đó suy ra, trên miền $$[a_k, a_{k+1}]$$, hàm số $$f(x)$$ đạt giá trị nhỏ nhất khi $$x \in \{a_k, a_{k+1}\}$$. Bổ đề được chứng minh. $$\blacksquare$$

Trở lại bài toán, ta sẽ chứng minh khẳng định đã cho bằng quy nạp theo $$n$$. Với $$n = 1$$, khẳng định hiển nhiên đúng. Với $$n = 2$$, ta phải chứng minh

$$\sqrt{2\lvert a_1 \rvert} + \sqrt{2\lvert a_2 \rvert} + 2\sqrt{\lvert a_1 + a_2 \rvert} \geqslant 2\sqrt{\lvert a_1 - a_2 \rvert},$$

hay

$$\sqrt{\lvert a_1 \rvert} + \sqrt{\lvert a_2 \rvert} \geqslant \sqrt{2}\left(\sqrt{\lvert a_1 - a_2 \rvert} - \sqrt{\lvert a_1 + a_2 \rvert}\right).$$

Không mất tính tổng quát, giả sử $$\lvert a_1 \rvert \geqslant \lvert a_2 \rvert$$. Với chú ý ở hai bất đẳng thức $$\lvert x \rvert - \lvert y \rvert \leqslant \lvert x - y \rvert$$ và $$\sqrt{\lvert x \rvert} + \sqrt{\lvert y \rvert} \geqslant \sqrt{\lvert x \rvert + \lvert y \rvert}$$, ta có

$$\begin{aligned}
\sqrt{2}\left(\sqrt{\lvert a_1 - a_2 \rvert} - \sqrt{\lvert a_1 + a_2 \rvert}\right) &= \frac{\sqrt{2}(\lvert a_1 - a_2 \rvert - \lvert a_1 + a_2 \rvert)}{\sqrt{\lvert a_1 - a_2 \rvert} + \sqrt{\lvert a_1 + a_2 \rvert}} \leqslant \frac{\sqrt{2}\lvert (a_1 - a_2) - (a_1 + a_2) \rvert}{\sqrt{\lvert a_1 - a_2 \rvert + \lvert a_1 + a_2 \rvert}} \\
&= \frac{2\sqrt{2}\lvert a_2 \rvert}{\sqrt{\lvert a_1 + a_2 \rvert + \lvert a_1 - a_2 \rvert}} \leqslant 2\sqrt{\lvert a_2 \rvert} \leqslant \sqrt{\lvert a_1 \rvert} + \sqrt{\lvert a_2 \rvert},
\end{aligned}$$

trong đó đánh giá thứ hai đúng do $$\lvert a_1 + a_2 \rvert + \lvert a_1 - a_2 \rvert \geqslant \lvert (a_1 + a_2) - (a_1 - a_2) \rvert = 2\lvert a_2 \rvert$$. Như vậy, khẳng định đã cho cũng đúng với $$n = 2$$.

Bây giờ, giả sử khẳng định đúng đến $$n \geqslant 2$$, ta sẽ chứng minh

$$\sum_{i=1}^{n+1} \sum_{j=1}^{n+1} \sqrt{\lvert a_i + a_j \rvert} \geqslant \sum_{i=1}^{n+1} \sum_{j=1}^{n+1} \sqrt{\lvert a_i - a_j \rvert} \qquad (1)$$

với mọi số thực $$a_1, a_2, \dots, a_{n+1}$$. Thay $$(a_1, a_2, \dots, a_{n+1})$$ bởi $$(x + x_1, x + x_2, \dots, x + x_{n+1})$$ với $$x$$ là số thực nào đó. Bất đẳng thức $$(1)$$ trở thành

$$\sum_{i=1}^{n+1} \sum_{j=1}^{n+1} \sqrt{\lvert 2x + x_i + x_j \rvert} \geqslant \sum_{i=1}^{n+1} \sum_{j=1}^{n+1} \sqrt{\lvert x_i - x_j \rvert}.$$

Vế phải của bất đẳng thức trên không phụ thuộc vào $$x$$, còn vế trái là một hàm có dạng như trong bổ đề. Do đó, theo bổ đề trên, ta chỉ cần xét bất đẳng thức $$x = -\frac{x_i + x_j}{2}$$ với $$i, j \in \{1, 2, \dots, n+1\}$$. Điều này cũng có nghĩa là ta chỉ cần xét bất đẳng thức $$(1)$$ tại trường hợp tồn tại $$i, j \in \{1, 2, \dots, n+1\}$$ sao cho $$a_i + a_j = 0$$. Có hai khả năng xảy ra.

**Khả năng 1: $$i = j$$.** Lúc này, ta thấy tồn tại $$i \in \{1, 2, \dots, n+1\}$$ sao cho $$a_i = 0$$. Không mất tính tổng quát, ta có thể giả sử $$a_{n+1} = 0$$. Khi đó, ta có

$$\begin{aligned}
\mathrm{VT}_{(1)} &= \sum_{i=1}^{n+1} \sqrt{2\lvert a_i \rvert} + 2\sum_{1 \leqslant i < j \leqslant n+1} \sqrt{\lvert a_i + a_j \rvert} \\
&= \sum_{i=1}^{n} \sqrt{2\lvert a_i \rvert} + 2\sum_{1 \leqslant i < j \leqslant n} \sqrt{\lvert a_i + a_j \rvert} + 2\sum_{i=1}^{n} \sqrt{\lvert a_i + a_{n+1} \rvert} \\
&= \sum_{i=1}^{n} \sum_{j=1}^{n} \sqrt{\lvert a_i + a_j \rvert} + 2\sum_{i=1}^{n} \sqrt{\lvert a_i \rvert}
\end{aligned}$$

và

$$\begin{aligned}
\mathrm{VP}_{(1)} &= 2\sum_{1 \leqslant i < j \leqslant n+1} \sqrt{\lvert a_i - a_j \rvert} \\
&= 2\sum_{1 \leqslant i < j \leqslant n} \sqrt{\lvert a_i - a_j \rvert} + 2\sum_{i=1}^{n} \sqrt{\lvert a_i - a_{n+1} \rvert} \\
&= \sum_{i=1}^{n} \sum_{j=1}^{n} \sqrt{\lvert a_i - a_j \rvert} + 2\sum_{i=1}^{n} \sqrt{\lvert a_i \rvert}.
\end{aligned}$$

Bất đẳng thức $$(1)$$ trở thành

$$\sum_{i=1}^{n} \sum_{j=1}^{n} \sqrt{\lvert a_i + a_j \rvert} \geqslant \sum_{i=1}^{n} \sum_{j=1}^{n} \sqrt{\lvert a_i - a_j \rvert}.$$

Đây chính là trường hợp $$n$$ số của bài toán, và do đó bất đẳng thức này đúng theo giả thiết quy nạp.

**Khả năng 2: $$i \neq j$$.** Không mất tính tổng quát, giả sử $$a_n + a_{n+1} = 0$$. Ta có

$$\begin{aligned}
\mathrm{VT}_{(1)} &= \sum_{i=1}^{n+1} \sqrt{2\lvert a_i \rvert} + 2\sum_{1 \leqslant i < j \leqslant n+1} \sqrt{\lvert a_i + a_j \rvert} \\
&= \sum_{i=1}^{n+1} \sqrt{2\lvert a_i \rvert} + 2\sum_{1 \leqslant i < j \leqslant n-1} \sqrt{\lvert a_i + a_j \rvert} + 2\sum_{i=1}^{n-1} \sqrt{\lvert a_i + a_n \rvert} + 2\sum_{i=1}^{n} \sqrt{\lvert a_i + a_{n+1} \rvert} \\
&= \sum_{i=1}^{n-1} \sum_{j=1}^{n-1} \sqrt{\lvert a_i + a_j \rvert} + 2\sqrt{2\lvert a_n \rvert} + 2\sum_{i=1}^{n-1} \sqrt{\lvert a_i + a_n \rvert} + 2\sum_{i=1}^{n-1} \sqrt{\lvert a_i - a_n \rvert}
\end{aligned}$$

và

$$\begin{aligned}
\mathrm{VP}_{(1)} &= 2\sum_{1 \leqslant i < j \leqslant n+1} \sqrt{\lvert a_i - a_j \rvert} \\
&= 2\sum_{1 \leqslant i < j \leqslant n-1} \sqrt{\lvert a_i - a_j \rvert} + 2\sum_{i=1}^{n-1} \sqrt{\lvert a_i - a_n \rvert} + 2\sum_{i=1}^{n} \sqrt{\lvert a_i - a_{n+1} \rvert} \\
&= \sum_{i=1}^{n-1} \sum_{j=1}^{n-1} \sqrt{\lvert a_i - a_j \rvert} + 2\sqrt{2\lvert a_n \rvert} + 2\sum_{i=1}^{n-1} \sqrt{\lvert a_i + a_n \rvert} + 2\sum_{i=1}^{n-1} \sqrt{\lvert a_i - a_n \rvert}.
\end{aligned}$$

Bất đẳng thức $$(1)$$ trở thành

$$\sum_{i=1}^{n-1} \sum_{j=1}^{n-1} \sqrt{\lvert a_i + a_j \rvert} \geqslant \sum_{i=1}^{n-1} \sum_{j=1}^{n-1} \sqrt{\lvert a_i - a_j \rvert}.$$

Đây chính là trường hợp $$n - 1$$ số của bài toán, và do đó bất đẳng thức này đúng theo giả thiết quy nạp. Tóm lại, khẳng định đã cho cũng đúng với $$n + 1$$. Theo nguyên lý quy nạp, ta có khẳng định đúng với mọi $$n$$ nguyên dương. Phép chứng minh được hoàn tất. $$\square$$

---

**Bài toán 6.** Cho số nguyên $$n \geqslant 3$$ và các số thực không âm $$a_1, a_2, \dots, a_n$$ thỏa mãn $$(S - a_1) \cdots (S - a_n) \neq 0$$ với $$S = a_1 + a_2 + \dots + a_n$$. Chứng minh rằng

$$\frac{a_1}{\sqrt{S - a_n}} + \frac{a_2}{\sqrt{S - a_1}} + \dots + \frac{a_n}{\sqrt{S - a_{n-1}}} \leqslant \frac{5}{4}\sqrt{S}. \qquad (1)$$

**Lời giải.** Ta sẽ sử dụng phép quy nạp theo $$n$$. Với $$n = 3$$, bất đẳng thức $$(1)$$ trở thành

$$\frac{a_1}{\sqrt{a_1 + a_2}} + \frac{a_2}{\sqrt{a_2 + a_3}} + \frac{a_3}{\sqrt{a_3 + a_1}} \leqslant \frac{5}{4}\sqrt{a_1 + a_2 + a_3}. \qquad (2)$$

Đặt $$x = \sqrt{\frac{a_1 + a_2}{2}}$$, $$y = \sqrt{\frac{a_2 + a_3}{2}}$$ và $$z = \sqrt{\frac{a_3 + a_1}{2}}$$. Khi đó, ta có $$a_1 = x^2 + y^2 - z^2$$, $$a_2 = y^2 + z^2 - x^2$$ và $$a_3 = z^2 + x^2 - y^2$$. Không mất tính tổng quát, giả sử $$x = \max\{x, y, z\}$$. Từ đây, với chú ý $$a_1, a_2, a_3 \geqslant 0$$, ta có $$\sqrt{y^2 + z^2} \geqslant x \geqslant \max\{y, z\}$$. Bất đẳng thức $$(2)$$ có thể được viết lại thành

$$\frac{x^2 + y^2 - z^2}{x} + \frac{y^2 + z^2 - x^2}{y} + \frac{z^2 + x^2 - y^2}{z} \leqslant k\sqrt{x^2 + y^2 + z^2},$$

trong đó $$k = \frac{5\sqrt{2}}{4}$$. Bất đẳng thức này tương đương với

$$x + y + z + \frac{(x - y)(y - z)(x - z)(x + y + z)}{xyz} \leqslant k\sqrt{x^2 + y^2 + z^2}. \qquad (3)$$

Với $$y < z$$, ta thấy vế trái của bất đẳng thức trên luôn nhỏ hơn hoặc bằng

$$x + y + z \leqslant \sqrt{3(x^2 + y^2 + z^2)} < k\sqrt{x^2 + y^2 + z^2}.$$

Xét trường hợp $$\sqrt{y^2 + z^2} \geqslant x \geqslant y \geqslant z > 0$$. Thay $$(x, y, z)$$ bởi $$(t + a, t + b, t + c)$$ với $$a \geqslant b \geqslant c > 0$$, và $$t$$ là số thực thỏa mãn các điều kiện $$t > -c$$ và $$(t + b)^2 + (t + c)^2 \geqslant (t + a)^2$$, tức $$t \geqslant a - b - c + \sqrt{2(a - b)(a - c)} = t_0$$. Bất đẳng thức $$(3)$$ có thể được viết dưới dạng

$$h(t) = f(t) - (a - b)(b - c)(a - c) g(t) \geqslant 0,$$

trong đó

$$f(t) = k(t + c)\sqrt{(t + a)^2 + (t + b)^2 + (t + c)^2} - (t + c)(3t + a + b + c)$$

và

$$g(t) = \frac{3t + a + b + c}{(t + a)(t + b)}.$$

Ta có

$$\begin{aligned}
g'(t) &= \frac{3(t + a)(t + b) - (3t + a + b + c)(2t + a + b)}{(t + a)^2 (t + b)^2} \\
&= \frac{3xy - (x + y + z)(x + y)}{x^2 y^2} < \frac{3xy - (x + y)^2}{x^2 y^2} \leqslant \frac{3xy - 4xy}{x^2 y^2} < 0
\end{aligned}$$

nên $$g(t)$$ là hàm nghịch biến trên miền $$[t_0, +\infty)$$. $$(4)$$

Mặt khác, ta cũng có

$$\begin{aligned}
f'(t) &= k\sqrt{(t + a)^2 + (t + b)^2 + (t + c)^2} + \frac{k(t + c)(3t + a + b + c)}{\sqrt{(t + a)^2 + (t + b)^2 + (t + c)^2}} - (6t + a + b + 4c) \\
&= k\sqrt{x^2 + y^2 + z^2} + \frac{kz(x + y + z)}{\sqrt{x^2 + y^2 + z^2}} - (x + y + 4z) \\
&> \sqrt{3(x^2 + y^2 + z^2)} + \frac{\sqrt{3}z(x + y + z)}{\sqrt{x^2 + y^2 + z^2}} - (x + y + 4z) \\
&= \left(\sqrt{x^2 + y^2 + z^2} - \sqrt{3}z\right)\left(\sqrt{3} - \frac{x + y + z}{\sqrt{x^2 + y^2 + z^2}}\right) \geqslant 0.
\end{aligned}$$

Do đó $$f(t)$$ là hàm đồng biến trên miền $$[t_0, +\infty)$$. $$(5)$$

Từ $$(4)$$ và $$(5)$$, ta suy ra $$h(t)$$ là hàm đồng biến trên miền $$[t_0, +\infty)$$. Suy ra $$h(t)$$ đạt giá trị nhỏ nhất tại $$t = t_0$$. Như vậy, để chứng minh bất đẳng thức $$h(t) \geqslant 0$$, ta chỉ cần xét trường hợp $$t = t_0$$, hay nói cách khác, ta chỉ cần xét trường hợp $$x^2 = y^2 + z^2$$ là đủ. Điều này tương đương với việc xét bất đẳng thức $$(2)$$ tại $$a_2 = 0$$. Lúc này, bất đẳng thức $$(2)$$ trở thành

$$\sqrt{a_1} + \frac{a_3}{\sqrt{a_3 + a_1}} \leqslant \frac{5}{4}\sqrt{a_1 + a_3},$$

hay

$$\sqrt{\frac{a_1}{a_3 + a_1}} + \frac{a_3}{a_3 + a_1} \leqslant \frac{5}{4}.$$

Sử dụng bất đẳng thức AM-GM, ta có

$$\sqrt{\frac{a_1}{a_3 + a_1}} + \frac{a_3}{a_3 + a_1} \leqslant \frac{a_1}{a_3 + a_1} + \frac{1}{4} + \frac{a_3}{a_3 + a_1} = \frac{5}{4}.$$

Như vậy, ta đã chứng minh được bất đẳng thức $$(1)$$ đúng với $$n = 3$$. Bây giờ, giả sử bất đẳng thức $$(1)$$ đúng đến $$n$$ ($$n \geqslant 4$$), ta sẽ chứng minh nó cũng đúng trong trường hợp $$n + 1$$ biến số. Không mất tính tổng quát, giả sử $$a_{n+1} = \max\{a_1, a_2, \dots, a_{n+1}\}$$. Đặt $$b_1 = a_1 + a_{n+1}$$, $$b_2 = a_2$$, $$b_3 = a_3, \dots, b_n = a_n$$, lúc này rõ ràng $$S = b_1 + b_2 + \dots + b_n$$. Ta có

$$\begin{aligned}
\frac{a_1}{\sqrt{S - a_{n+1}}} + \frac{a_{n+1}}{\sqrt{S - a_n}} &\leqslant \frac{a_1}{\sqrt{S - a_n}} + \frac{a_{n+1}}{\sqrt{S - a_n}} = \frac{b_1}{\sqrt{S - b_n}}, \\
\frac{a_2}{\sqrt{S - a_1}} &\leqslant \frac{a_2}{\sqrt{S - a_1 - a_{n+1}}} = \frac{b_2}{\sqrt{S - b_1}}, \\
\frac{a_3}{\sqrt{S - a_2}} &= \frac{b_3}{\sqrt{S - b_2}}, \\
&\dots \\
\frac{a_{n-1}}{\sqrt{S - a_{n-2}}} &= \frac{b_{n-1}}{\sqrt{S - b_{n-2}}}.
\end{aligned}$$

Sử dụng các đánh giá trên, kết hợp với giả thiết quy nạp, ta được

$$\frac{a_1}{\sqrt{S - a_{n+1}}} + \frac{a_2}{\sqrt{S - a_1}} + \dots + \frac{a_{n+1}}{\sqrt{S - a_n}} \leqslant \frac{b_1}{\sqrt{S - b_n}} + \frac{b_2}{\sqrt{S - b_1}} + \dots + \frac{b_n}{\sqrt{S - b_{n-1}}} \leqslant \frac{5}{4}\sqrt{S}.$$

Như vậy, khẳng định của bài toán cũng đúng trong trường hợp $$n + 1$$ biến số. Theo nguyên lý quy nạp, ta có khẳng định đúng với mọi số nguyên $$n \geqslant 3$$. $$\square$$

---

**Bài toán 7.** Cho $$a, b, c$$ là các số thực không âm có tổng bằng $$3$$. Chứng minh rằng với mọi $$k > 0$$, ta có

$$a^k b + b^k c + c^k a \leqslant \max\left\{3,\, \frac{3^{k+1} k^k}{(k+1)^{k+1}}\right\}.$$

**Lời giải.** Để giải bài toán này, ta sẽ xét ba trường hợp như sau.

**Trường hợp 1: $$0 < k \leqslant 1$$.** Sử dụng bất đẳng thức Bernoulli kết hợp với kết quả cơ bản

$$ab + bc + ca \leqslant \frac{(a + b + c)^2}{3},$$

ta được

$$\begin{aligned}
a^k b + b^k c + c^k a &= b[1 + (a - 1)]^k + c[1 + (b - 1)]^k + a[1 + (c - 1)]^k \\
&\leqslant b[1 + k(a - 1)] + c[1 + k(b - 1)] + a[1 + k(c - 1)] \\
&= k(ab + bc + ca) + 3 - 3k \leqslant k \cdot \frac{(a + b + c)^2}{3} + 3 - 3k = 3.
\end{aligned}$$

**Trường hợp 2: $$1 < k < 2$$.** Trong trường hợp này, bằng cách sử dụng kết quả đơn giản (bạn đọc có thể tự chứng minh): *Nếu $$x \geqslant y \geqslant z \geqslant 0$$ và $$m > 1$$, thì*

$$x^m y + y^m z + z^m x \geqslant x y^m + y z^m + z x^m, \qquad (*)$$

dễ dàng nhận thấy rằng ta chỉ cần xét bài toán trong trường hợp $$a \geqslant b \geqslant c \geqslant 0$$ là đủ.

Bây giờ đặt $$K = \max\left\{3,\, \frac{3^{k+1} k^k}{(k+1)^{k+1}}\right\}$$, $$a = c + s$$ và $$b = c + t$$ ($$s \geqslant t \geqslant 0$$), bất đẳng thức cần chứng minh có thể viết lại thành

$$g(c) = K\left(c + \frac{s + t}{3}\right)^{k+1} - (c + s)^k (c + t) - (c + t)^k c - c^k (c + s) \geqslant 0.$$

Ta có

$$\begin{aligned}
g'(c) &= K(k+1)\left(c + \frac{s + t}{3}\right)^k - k\left[(c + s)^{k-1}(c + t) + (c + t)^{k-1} c + c^{k-1}(c + s)\right] \\
&\qquad - \left[(c + s)^k + (c + t)^k + c^k\right] \\
&\geqslant 3(k+1)\left(c + \frac{s + t}{3}\right)^k - k\left[(c + s)^{k-1}(c + t) + (c + t)^{k-1} c + c^{k-1}(c + s)\right] \\
&\qquad - \left[(c + s)^k + (c + t)^k + c^k\right] \\
&= 3(k+1)\left(\frac{a + b + c}{3}\right)^k - k(a^{k-1} b + b^{k-1} c + c^{k-1} a) - (a^k + b^k + c^k).
\end{aligned}$$

Ta sẽ chứng minh $$g'(c) \geqslant 0$$ bằng cách chứng minh

$$3(k+1)\left(\frac{a + b + c}{3}\right)^k \geqslant k(a^{k-1} b + b^{k-1} c + c^{k-1} a) + (a^k + b^k + c^k).$$

Sử dụng $$(*)$$ một lần nữa với $$x = a^{k-1}$$, $$y = b^{k-1}$$, $$z = c^{k-1}$$ và $$m = \frac{1}{k - 1} > 1$$, ta được

$$(a^{k-1})^{\frac{1}{k-1}} b^{k-1} + (b^{k-1})^{\frac{1}{k-1}} c^{k-1} + (c^{k-1})^{\frac{1}{k-1}} a^{k-1} \geqslant a^{k-1} (b^{k-1})^{\frac{1}{k-1}} + b^{k-1} (c^{k-1})^{\frac{1}{k-1}} + c^{k-1} (a^{k-1})^{\frac{1}{k-1}},$$

hay

$$a^{k-1} b + b^{k-1} c + c^{k-1} a \leqslant a b^{k-1} + b c^{k-1} + c a^{k-1}.$$

Như vậy, bất đẳng thức $$g'(c) \geqslant 0$$ sẽ được chứng minh nếu ta có

$$6(k+1)\left(\frac{a + b + c}{3}\right)^k \geqslant 2(a^k + b^k + c^k) + k \sum a^{k-1}(b + c).$$

Do tính thuần nhất nên ta có thể giả sử $$a + b + c = 3$$ (chú ý rằng khi $$a = b = c = 0$$ thì bất đẳng thức trên hiển nhiên đúng). Bất đẳng thức trên trở thành

$$6(k+1) \geqslant 2(a^k + b^k + c^k) + k \sum a^{k-1}(3 - a),$$

hay

$$(2 - k)(a^k + b^k + c^k) + k(a^{k-1} + b^{k-1} + c^{k-1}) \leqslant 6(k + 1).$$

Ta viết được bất đẳng thức này dưới dạng $$h(a) + h(b) + h(c) \leqslant 0$$, trong đó

$$h(a) = (2 - k)a^k + 3k a^{k-1} - k(2k - 1)(a - 1) - 2(k + 1).$$

Lần lượt tính đạo hàm cấp một và cấp hai của $$h(a)$$, ta được

$$h'(a) = k(2 - k)a^{k-1} + 3k(k - 1)a^{k-2} - k(2k - 1),$$

và

$$\begin{aligned}
h''(a) &= k(2 - k)(k - 1)a^{k-2} + 3k(k - 1)(k - 2)a^{k-3} \\
&= k(k - 1)(2 - k)a^{k-3}(a - 3).
\end{aligned}$$

Do $$1 < k < 2$$ và $$0 \leqslant a \leqslant 3$$ nên $$h''(a) \leqslant 0$$. Điều này chứng tỏ $$h'(a)$$ là hàm nghịch biến trên $$[0, 3]$$. Do $$h'(1) = 0$$ nên ta có $$h'(a) > 0$$ với $$a \in [0, 1)$$ và $$h'(a) < 0$$ với $$a \in (1, 3]$$. Từ đây suy ra $$h(a)$$ tăng thực sự trên $$[0, 1]$$ và giảm thực sự trên $$[1, 3]$$. Qua những lập luận này, ta dễ dàng nhận thấy $$h(a)$$ đạt cực đại tại $$a = 1$$, tức ta có $$h(a) \leqslant h(1) = 0$$ với mọi $$a \in [0, 3]$$.

Hoàn toàn tương tự, ta cũng có $$h(b) \leqslant 0$$ và $$h(c) \leqslant 0$$, do đó $$h(a) + h(b) + h(c) \leqslant 0$$. Vậy ta đã chứng minh được $$g'(c) \geqslant 0$$. Từ đó suy ra $$g(c)$$ là hàm tăng với mọi $$c \geqslant 0$$, và ta có

$$\begin{aligned}
g(c) \geqslant g(0) &= K\left(\frac{s + t}{3}\right)^{k+1} - s^k t = K\left(\frac{s + t}{3}\right)^{k+1} - k^k \cdot \left(\frac{s}{k}\right)^k \cdot t \\
&\geqslant K\left(\frac{s + t}{3}\right)^{k+1} - k^k \left(\frac{k \cdot \frac{s}{k} + t}{k + 1}\right)^{k+1} \\
&= \frac{1}{3^{k+1}}\left[K - \frac{3^{k+1} k^k}{(k+1)^{k+1}}\right](s + t)^{k+1} \geqslant 0.
\end{aligned}$$

**Trường hợp 3: $$k \geqslant 2$$.** Không mất tính tổng quát, ta có thể giả sử $$a = \max\{a, b, c\}$$. Áp dụng bất đẳng thức Bernoulli, ta được

$$\begin{aligned}
b(a + c)^k &= a^k b\left(1 + \frac{c}{a}\right)^k \geqslant a^k b\left(1 + \frac{kc}{a}\right) \\
&\geqslant a^k b\left(1 + \frac{2c}{a}\right) = a^k b + a^{k-1} bc + a^{k-2} abc \\
&\geqslant a^k b + b^{k-1} bc + c^{k-2} ac^2 = a^k b + b^k c + c^k a.
\end{aligned}$$

Mặt khác, theo bất đẳng thức AM-GM, ta lại có

$$\begin{aligned}
b(a + c)^k &= k^k \cdot \left(\frac{a + c}{k}\right)^k \cdot b \leqslant k^k \left(\frac{k \cdot \frac{a + c}{k} + b}{k + 1}\right)^{k+1} \\
&= \frac{3^{k+1} k^k}{(k+1)^{k+1}} \leqslant \max\left\{3,\, \frac{3^{k+1} k^k}{(k+1)^{k+1}}\right\}.
\end{aligned}$$

Kết hợp hai bất đẳng thức này lại với nhau, ta dễ dàng suy ra

$$a^k b + b^k c + c^k a \leqslant b(a + c)^k \leqslant \max\left\{3,\, \frac{3^{k+1} k^k}{(k+1)^{k+1}}\right\}.$$

Bài toán được chứng minh xong. $$\square$$

---

Qua các bài toán trên, có thể thấy được dồn biến toàn miền là một công cụ rất hiệu quả để xử lý các bất đẳng thức nhiều biến. Để kết lại bài viết này, chúng tôi xin nêu thêm các bài toán khác cũng có thể giải được bằng phương pháp này. Bạn đọc hãy cùng thử sức nhé!

**Bài toán 8.** Tìm hằng số $$k$$ nhỏ nhất sao cho bất đẳng thức

$$\frac{a}{\sqrt{a + 2b}} + \frac{b}{\sqrt{b + 2c}} + \frac{c}{\sqrt{c + 2a}} \leqslant k\sqrt{a + b + c}$$

đúng với mọi số thực không âm $$a, b, c$$ thỏa mãn $$(a + 2b)(b + 2c)(c + 2a) > 0$$.

**Bài toán 9.** Cho số nguyên $$n \geqslant 3$$ và các số thực không âm $$x_1, x_2, \dots, x_n$$. Chứng minh rằng

$$\left(\sum_{i=1}^{n} x_i\right)^2 \geqslant \min\left\{\frac{n}{2},\, 3\right\} \sum_{i=1}^{n} x_i(x_{i+1} + x_{i+2}).$$

**Bài toán 10.** Cho các số thực không âm $$a, b, c, d$$ thỏa mãn $$a + b + c + d = 4$$. Chứng minh rằng với mọi số thực dương $$k$$, ta luôn có bất đẳng thức

$$(abc)^k + (bcd)^k + (cda)^k + (dab)^k \leqslant \max\left\{4,\, \left(\frac{4}{3}\right)^{3k}\right\}.$$

**Bài toán 11 (USAMO, 2000).** Cho số nguyên dương $$n$$ và các số thực không âm $$a_1, b_1, a_2, b_2, \dots, a_n, b_n$$. Chứng minh bất đẳng thức sau

$$\sum_{i=1}^{n} \sum_{j=1}^{n} \min\{a_i a_j,\, b_i b_j\} \leqslant \sum_{i=1}^{n} \sum_{j=1}^{n} \min\{a_i b_j,\, a_j b_i\}.$$
