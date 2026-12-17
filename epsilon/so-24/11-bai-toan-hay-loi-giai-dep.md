---
layout: epsilon_article
issue_slug: "so-24"
slug: "11-bai-toan-hay-loi-giai-dep"
section: "Bài toán hay – Lời giải đẹp"
title: "Bài toán hay – Lời giải đẹp"
author: "Trần Nam Dũng"
pages: "127–131"
year: 2023
lang: vi
permalink: /epsilon/so-24/bai-toan-hay-loi-giai-dep/
---

*Trần Nam Dũng*  
*GV trường PTNK – ĐHQG TP. HCM*

**Giới thiệu.** Chuyên mục này được lấy cảm hứng từ bài viết của thầy Nguyễn Duy Liên ở số báo trước về bài toán số 6 trong kỳ thi IMO 2001 với 5 cách giải khác nhau. Mục này sẽ để dành viết về những bài toán hay, lời giải đẹp và những câu chuyện thú vị xung quanh những bài toán và lời giải đó.

Tên của chuyên mục được mượn từ tên của một nhóm những người yêu toán trên Facebook do anh Nguyễn Văn Lợi sáng lập: *"Bài toán hay – Lời giải đẹp – Đam mê toán học"*. Chuyên mục ghi nhận các đề cử của bạn đọc và sẽ chọn đăng mỗi kỳ 1, 2 bài toán.

Số này chúng tôi giới thiệu bài viết của thầy Ngô Văn Thái về một bài toán bất đẳng thức ở VMO 2011 với nhiều mở rộng thú vị. Trong đề toán thi học sinh giỏi Quốc gia (VMO) lớp 12 năm 2011, câu đầu tiên của ngày thi thứ nhất là câu chứng minh bất đẳng thức một biến rất gọn, hay. Sau này tôi được biết tác giả đề xuất bài toán đó cùng lời giải đẹp của đáp án là thầy Trần Nam Dũng, giảng viên trường Đại học KHTN, ĐHQG-HCM. Nội dung bài viết này xin giới thiệu đề bài cùng lời giải của chính tác giả đề toán và một số mở rộng để bạn đọc tham khảo.

---

Trước hết, ta bắt đầu bằng bài toán sau đây:

**Bài toán 1.** Cho $$x$$ là số thực dương và $$n$$ là số nguyên dương. Chứng minh rằng

$$\frac{x^n(x^{n+1} + 1)}{x^n + 1} \le \left(\frac{x + 1}{2}\right)^{2n+1}. \tag{*}$$

Đẳng thức xảy ra khi nào?

**Lời giải (Cách 1 — Sử dụng phương pháp quy nạp Toán học).** Với $$n = 1$$ thì $$(*)$$ có dạng

$$\frac{x(x^2 + 1)}{x + 1} \le \left(\frac{x + 1}{2}\right)^3$$

hay

$$(x + 1)^4 \ge 8x(x^2 + 1).$$

Bất đẳng thức này đúng vì

$$(x + 1)^4 - 8x(x^2 + 1) = (x - 1)^4 \ge 0.$$

Dấu bằng của $$(*)$$ xảy ra khi và chỉ khi $$x = 1$$.

Như vậy $$(*)$$ đã đúng với $$n = 1$$. Giả sử $$(*)$$ đúng với $$n = k$$ ($$k \in \mathbb{N}, k \ge 1$$) và dấu bằng xảy ra khi và chỉ khi $$x = 1$$.

Bây giờ ta chứng minh $$(*)$$ cũng đúng với $$n = k + 1$$, tức là phải chứng minh

$$\frac{x^{k+1}(x^{k+2} + 1)}{x^{k+1} + 1} \le \left(\frac{x + 1}{2}\right)^{2(k+1)+1}.$$

Thật vậy, theo giả thiết quy nạp thì

$$\left(\frac{x + 1}{2}\right)^{2k+1} \ge \frac{x^k(x^{k+1} + 1)}{x^k + 1}.$$

Suy ra

$$\left(\frac{x + 1}{2}\right)^{2(k+1)+1} = \left(\frac{x + 1}{2}\right)^2 \left(\frac{x + 1}{2}\right)^{2k+1} \ge \left(\frac{x + 1}{2}\right)^2 \frac{x^k(x^{k+1} + 1)}{x^k + 1}.$$

Tiếp theo ta chứng minh bất đẳng thức sau

$$\left(\frac{x + 1}{2}\right)^2 \cdot \frac{x^k(x^{k+1} + 1)}{x^k + 1} \ge \frac{x^{k+1}(x^{k+2} + 1)}{x^{k+1} + 1}$$

hay

$$\begin{aligned}
\frac{(x + 1)^2}{4x} &\ge \frac{(x^{k+2} + 1)(x^k + 1)}{(x^{k+1} + 1)^2} \\
\iff \frac{(x + 1)^2}{4x} - 1 &\ge \frac{(x^{k+2} + 1)(x^k + 1)}{(x^{k+1} + 1)^2} - 1 \\
\iff \frac{(x - 1)^2}{4x} &\ge \frac{x^k(x - 1)^2}{(x^{k+1} + 1)^2} \\
\iff (x - 1)^2\left[(x^{k+1} + 1)^2 - 4x^{k+1}\right] &\ge 0 \\
\iff (x - 1)^2(x^{k+1} - 1)^2 &\ge 0.
\end{aligned}$$

Bất đẳng thức cuối cùng này hiển nhiên đúng, dấu đẳng thức xảy ra khi và chỉ khi $$x = 1$$.

Vậy nên ta có

$$\frac{x^{k+1}(x^{k+2} + 1)}{x^{k+1} + 1} \le \left(\frac{x + 1}{2}\right)^{2(k+1)+1}.$$

Đến đây theo nguyên lý quy nạp Toán học, ta có được ngay điều cần phải chứng minh.

**Lời giải (Cách 2 — Cách giải này của thầy Võ Quốc Bá Cẩn).** Thay $$x = \frac{a}{b}$$ thì bất đẳng thức trở thành

$$\frac{a^n b^n(a^{n+1} + b^{n+1})}{a^n + b^n} \le \left(\frac{a + b}{2}\right)^{2n+1} \tag{**}$$

với mọi $$a, b > 0$$. Vì bất đẳng thức $$(**)$$ là thuần nhất nên ta chỉ cần chứng minh nó đúng trong điều kiện chuẩn hóa $$a + b = 2$$. Xét

$$f_n(a, b) = a^n + b^n - a^n b^n(a^{n+1} + b^{n+1}).$$

Ta sẽ chứng minh $$f_n(a, b) \ge 0$$ với mọi $$a, b > 0, a + b = 2$$. Sử dụng bất đẳng thức AM-GM ta có

$$ab(a^{n-1} + b^{n-1})(a^{n+1} + b^{n+1}) \le \left(\frac{(a^n b + ab^n) + (a^{n+1} + b^{n+1})}{2}\right)^2 = \left(\frac{(a + b)(a^n + b^n)}{2}\right)^2 = (a^n + b^n)^2.$$

Từ đó suy ra

$$a^{n+1} + b^{n+1} \le \frac{(a^n + b^n)^2}{ab(a^{n-1} + b^{n-1})}.$$

Suy ra

$$\begin{aligned}
f_n(a, b) &\ge a^n + b^n - \frac{a^n b^n(a^n + b^n)^2}{ab(a^{n-1} + b^{n-1})} \\
&= \frac{a^n + b^n}{a^{n-1} + b^{n-1}}\bigl(a^{n-1} + b^{n-1} - a^{n-1} b^{n-1}(a^n + b^n)\bigr) \\
&= \frac{a^n + b^n}{a^{n-1} + b^{n-1}} f_{n-1}(a, b).
\end{aligned}$$

Áp dụng bất đẳng thức này nhiều lần liên tiếp ta được

$$f_n(a, b) \ge \frac{a^n + b^n}{2} f_0(a, b) = \frac{a^n + b^n}{2}\bigl(2 - (a + b)\bigr) = 0.$$

Đó chính là điều cần chứng minh.

---

Sử dụng phương pháp ở Cách 1, ta có thể khái quát bất đẳng thức VMO-2011 thành bất đẳng thức mở rộng sau:

**Bài toán 2.** Cho $$x$$ là số thực dương, $$k$$ là số thực tùy ý và $$n$$ là số nguyên dương. Chứng minh rằng

$$x^n \cdot \frac{(x^{k-1} + 1)(x^{k+n} + 1)}{(x^k + 1)(x^{k+n-1} + 1)} \le \left(\frac{x + 1}{2}\right)^{2n}.$$

Đẳng thức xảy ra khi nào?

**Lời giải.** Với giả thiết đã cho, hiển nhiên ta có

$$(x - 1)^2(x^{k+i} - 1)^2 \ge 0, \quad \forall i \in \mathbb{R}.$$

Nhưng bất đẳng thức này lại tương đương với các bất đẳng thức sau

$$(x - 1)^2\left[(x^{k+i} + 1)^2 - 4x^{k+i}\right] \ge 0$$

$$\iff \frac{(x - 1)^2}{4x} \ge \frac{x^{k+i-1}(x - 1)^2}{(x^{k+i} + 1)^2}$$

$$\iff \frac{(x - 1)^2}{4x} + 1 \ge \frac{x^{k+i-1}(x - 1)^2}{(x^{k+i} + 1)^2} + 1$$

$$\iff \frac{(x + 1)^2}{4x} \ge \frac{(x^{k+i+1} + 1)(x^{k+i-1} + 1)}{(x^{k+i} + 1)^2}$$

$$\iff \left(\frac{1 + x}{2\sqrt{x}}\right)^2 \ge \frac{(x^{k+i+1} + 1)(x^{k+i-1} + 1)}{(x^{k+i} + 1)^2}.$$

Suy ra

$$\prod_{i=0}^{n-1} \left(\frac{1 + x}{2\sqrt{x}}\right)^2 \ge \prod_{i=0}^{n-1} \frac{(x^{k+i-1} + 1)(x^{k+i+1} + 1)}{(x^{k+i} + 1)^2}$$

hay

$$\left(\frac{x + 1}{2}\right)^{2n} \ge x^n \cdot \frac{(x^{k-1} + 1)(x^{k+n} + 1)}{(x^k + 1)(x^{k+n-1} + 1)}.$$

Dấu đẳng thức của Bài toán 2 xảy ra khi và chỉ khi $$x = 1$$. Bài toán 2 được chứng minh.

Từ Bài toán 2 cho $$k = 1$$, hoặc $$k = -n$$, ta được bài VMO-2011.

Từ Bài toán 2, đặt $$x = \frac{a}{b}$$ ta lại được bài toán tương đương như sau:

**Bài toán 3.** Cho $$a, b$$ là hai số thực dương, $$k$$ là số thực tùy ý và $$n$$ là số nguyên dương. Chứng minh rằng

$$a^n b^n \frac{(a^{k-1} + b^{k-1})(a^{k+n} + b^{k+n})}{(a^k + b^k)(a^{k+n-1} + b^{k+n-1})} \le \left(\frac{a + b}{2}\right)^{2n}.$$

Đẳng thức xảy ra khi nào?

Bài toán 3 này, trong trường hợp $$k = 1$$, có thể dùng để chứng minh kết quả đẹp khác như sau:

**Bài toán 4.** Cho $$a, b$$ là các số thực dương có tổng bằng $$2$$ và $$n$$ là số nguyên dương lớn hơn $$1$$. Khi đó ta có bất đẳng thức

$$(ab)^{n(n-1)/2}(a^n + b^n) \le 2.$$

Với Bài toán 4 này, nảy sinh một câu hỏi: Với số nguyên dương $$n > 1$$ cho trước, tìm số $$k$$ nguyên dương nhỏ nhất thỏa mãn điều kiện

$$(ab)^k(a^n + b^n) \le 2$$

với mọi $$a, b > 0, a + b = 2$$.

Cuối cùng, có một bài toán mở rộng được đặt ra theo hướng này:

**Bài toán 5.** Cho số nguyên dương $$n$$ lớn hơn $$1$$. Tìm số $$k$$ nguyên dương nhỏ nhất sao cho bất đẳng thức

$$(abc)^k \cdot (a^n + b^n + c^n) \le 3$$

đúng với mọi $$a, b, c > 0$$ và $$a + b + c = 3$$.

Hoặc một bài toán đặc biệt hóa theo hướng này *(đây là một bài toán trên tạp chí Pi năm 2022)*:

**Bài toán 6.** Cho $$x, y$$ là hai số thực dương thỏa mãn $$x + y = 2$$. Tìm số nguyên dương $$k$$ lớn nhất để bất đẳng thức sau luôn đúng

$$x^3 + y^3 + (xy)^k \ge 3.$$
