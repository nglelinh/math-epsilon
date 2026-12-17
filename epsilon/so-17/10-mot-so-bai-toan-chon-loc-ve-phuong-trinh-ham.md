---
layout: epsilon_article
issue_slug: "so-17"
slug: "10-mot-so-bai-toan-chon-loc-ve-phuong-trinh-ham"
section: "Toán học & Olympic"
title: "Một số bài toán chọn lọc về phương trình hàm"
author: "Lê Phúc Lữ"
pages: "99–110"
year: 2020
lang: vi
permalink: /epsilon/so-17/mot-so-bai-toan-chon-loc-ve-phuong-trinh-ham/
---

*Lê Phúc Lữ*
*(Lớp Cao học Khoa học tự nhiên TPHCM)*

> **Tóm tắt.** Các bài tập này trích một phần trong các bài giảng về Phương trình hàm của tác giả cho các đội tuyển HSG, hướng tới kỳ thi VMO năm học 2019–2020. Trong phần Ví dụ là các bài toán về Phương trình hàm trên tập số thực thông thường, ở phần Bài tập bổ sung là các bài toán trên tập số thực dương và trên lớp hàm liên tục để bạn đọc có thể rèn luyện thêm.

### 1. Kiến thức cần nhớ

Đối với phương trình hàm trên tập số thực, ta cần chú ý:

- Phép thế, đổi biến thích hợp: $$x \to 0$$, $$x \leftrightarrow \pm y$$, $$x \to f(x)$$, ... thế biến để triệt tiêu các $$f(u), f(v)$$ ở hai vế nhằm tìm được các quan hệ mới.
- Đặt $$a = f(0)$$ để dễ biến đổi. "Đơn ánh tại điểm", tức là $$f(a) = 0 \to a = 0$$.
- Xét tính đơn ánh / toàn ánh của hàm số. Nếu $$f(f(x)) = x + 2019$$ thì suy ra điều gì?
- Chú ý rằng nên liệt kê các đẳng thức liên hệ thu được thông qua các phép thế để có thể liên kết chúng với nhau tạo ra các điều kiện mới.
- Hàm số $$f(x)$$ cộng tính suy ra được $$f(x) = ax$$ nếu thêm một trong các điều kiện:
  - $$f(x)$$ đơn điệu (sử dụng dãy kẹp, chuyển từ hữu tỷ sang vô tỷ).
  - $$f(x) \ge 0, \forall x \ge 0$$ (đưa về hàm đồng biến).
  - $$f(x^n) = f^n(x), \forall n \ge 1$$ (sử dụng đa thức để đồng nhất hệ số).
  - $$f\left(\frac{1}{x}\right) = \frac{1}{f(x)}, \forall x \neq 0$$ (tính bằng hai cách).
  - $$f(x^2) = x f(x)$$ (tính bằng hai cách).

### 2. Các bài toán chọn lọc

**Bài toán 1.** *Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn đồng thời các điều kiện:*
- *i) $$f(xy + f(x)) = x f(y) + f(x)$$ với mọi $$x, y \in \mathbb{R}$$.*
- *ii) Phương trình $$f(x) = 0$$ có không quá một nghiệm.*

**Lời giải.** Thay $$y = 0$$ thì $$f(f(x)) = x f(0) + f(x)$$. Nếu $$f(0) \neq 0$$ thì kéo theo $$f$$ đơn ánh. Lại thay $$x = 0$$ thì $$f(f(0)) = f(0) \implies f(0) = 0$$, vô lý. Do đó $$f(0) = 0$$ và $$f(f(x)) = f(x)$$.

Giả sử tồn tại $$a \neq b$$ sao cho $$f(a) = f(b) \neq 0$$. Suy ra

$$a f(b) + f(a) = f(ab + f(a)) = f(ab + f(b)) = b f(a) + f(b).$$

Do đó $$(a + 1)f(a) = (b + 1)f(a) \implies a = b$$ nên $$f$$ đơn ánh. Thay $$y = 0$$, ta có $$f(f(x)) = f(x)$$ nên $$f(x) = x$$. $$\square$$

**Bài toán 2.** *Xét hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn*

$$f(f(x)f(y)) = f(x + y) + f(xy)$$

*với mọi $$x, y \in \mathbb{R}$$. Gọi $$S$$ là tập hợp các số thực $$x_0$$ sao cho $$f(x_0) = f(-x_0)$$.*

1. *Chứng minh rằng nếu $$u, v \in S$$ thì $$u + v \in S$$.*
2. *Chứng minh rằng nếu $$u, v \in \mathbb{R}$$ mà $$f(u) = f(v)$$ thì $$u - v \in S$$.*

**Lời giải.** 1) Ta có $$u \in S \to -u \in S$$. Do đó

$$f(u + v) + f(uv) = f(f(u)f(v)) = f(f(-u)f(-v)) = f(-u - v) + f(uv).$$

Suy ra $$f(u + v) = f(-(u + v))$$ nên $$u + v \in S$$.

2) Thay $$(x, y) = (u, 1), (v, 1)$$ ta có

$$f(u + 1) + f(u) = f(f(u)f(1)) = f(f(v)f(1)) = f(v + 1) + f(v).$$

Suy ra $$f(u + 1) = f(v + 1)$$. Thay $$(x, y) = (u + 1, -1), (v + 1, -1)$$ ta có

$$f(f(u + 1)f(-1)) = f(-u - 1) + f(u) \quad \text{và} \quad f(f(v + 1)f(-1)) = f(-v - 1) + f(v).$$

Suy ra $$f(-u - 1) = f(-v - 1)$$ nên $$f(-u) = f(-v)$$. Thay $$(x, y) = (u, -u), (v, -v)$$, ta có $$f(u^2) = f(v^2)$$ nên $$f(-u^2) = f(-v^2)$$. Thay $$(x, y) = (u, -v), (v, -v)$$, ta có

$$f(f(u)f(-v)) = f(u - v) + f(-uv) \quad \text{và} \quad f(f(v)f(-v)) = f(0) + f(-v^2).$$

Suy ra $$f(u - v) + f(-uv) = f(0) + f(-v^2)$$. Tương tự thì

$$f(v - u) + f(-uv) = f(0) + f(-u^2).$$

Mà $$f(u - v) = f(v - u)$$ nên $$u - v \in S$$. $$\square$$

**Bài toán 3.** *Tìm tất cả các hàm số $$f, g : \mathbb{R} \to \mathbb{R}$$ sao cho $$g(1) = -24$$ và*

$$f(x - 5f(y)) = x f(y) - y f(x) + g(x)$$

*với mọi $$x, y \in \mathbb{R}$$.*

**Lời giải.** Nếu $$f(x) \equiv 0$$ thì kéo theo $$g(x) \equiv 0$$, vô lý nên tồn tại $$a$$ để $$f(a) \neq 0$$.

Giả sử $$f(y_1) = f(y_2)$$ thì dễ thấy $$y_1 = y_2$$ nên $$f$$ đơn ánh. Nếu $$f(0) = 0$$ thì thay $$y = 0$$, ta có $$f(x) = g(x)$$, thay tiếp $$x = 0$$ thì có $$f(-5f(y)) = g(0) = f(0)$$ nên $$f(y) = 0, \forall y$$, vô lý.

Do đó, $$f(0) \neq 0$$, thay $$x = 0$$ thì có ngay $$f$$ toàn ánh. Giả sử $$f(u) = 0$$ thì thay $$x = u$$, ta có

$$f(u - 5f(y)) = u f(y) + g(u).$$

Điều này chứng tỏ $$f$$ tuyến tính. Đặt $$f(x) = ax + b$$ thì thay vào, ta có

$$\begin{aligned}
f(1 - 5(ay + b)) &= ay + b - y(a + b) + g(1) \\
\iff a(1 - 5ay - 5b) + b &= b - yb - 24 \\
\iff \begin{cases} 5a^2 = b \\ a - 5ab = -24 \end{cases} &\iff \begin{cases} a = 1 \\ b = 5 \end{cases}
\end{aligned}$$

Do đó $$f(x) = x + 5$$ (và $$g(x) = 5x^2 + 25x - 54$$? — kiểm tra lại: $$f(x - 5y - 25) = x(y+5) - y(x+5) + g(x) \implies g(x) = -24 - 20 = \dots$$: cụ thể $$x - 5y - 20 = 5x - 5y + g(x) \implies g(x) = -4x - 20$$, tại $$x = 1$$ thì $$g(1) = -24$$). $$\square$$

**Bài toán 4.**

1. *Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ sao cho với mọi $$x, y \in \mathbb{R}$$ thì*

$$f(x^2 - xy + f(y)) = f^2(x) - x f(y) + y.$$

2. *Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ sao cho với mọi $$x, y \in \mathbb{R}$$ thì*

$$f(x f(x) + f(y)) = f^2(x) + 4y.$$

**Lời giải.** 1) Thay $$x = 0$$, ta thấy $$f(f(y)) = f^2(0) + y$$ nên dễ thấy $$f$$ là song ánh trên $$\mathbb{R}$$. Giả sử $$a$$ là số thỏa mãn $$f(a) = 0$$. Thay $$x = y = a$$, ta có $$f(0) = a$$. Suy ra

$$f(f(0)) = 0 = f^2(0) \quad \text{nên} \quad f(0) = 0.$$

Tiếp theo, thay $$y = 0$$, ta có $$f(x^2) = f^2(x)$$. Lại thay $$x = y$$, ta có

$$f(f(x)) = f^2(x) - x f(x) + x \quad \text{hay} \quad f^2(x) = x f(x).$$

Suy ra $$f(x)(x - f(x)) = 0$$. Mà $$f(0) = 0$$ và $$f$$ là song ánh nên $$f(x) \neq 0, \forall x \neq 0$$, thế nên ta có $$f(x) = x, \forall x \neq 0$$. Thử lại thấy thỏa.

2) Thay $$x = 0$$, ta có $$f(f(y)) = f^2(0) + 4y$$ nên $$f$$ là song ánh. Giả sử $$f(u) = 0$$ thì thay $$x = u$$, ta có $$f(f(y)) = 4y$$ nên $$f(4x) = 4f(x)$$. Do đó $$f(0) = 0$$. Thay $$y = 0$$, ta có $$f(x f(x)) = f^2(x)$$. Thay $$(x, y) \to (f(x), 0)$$, ta có

$$f(4x f(x)) = 16x^2 \quad \text{nên} \quad f(x f(x)) = 4x^2.$$

Do đó $$f^2(x) = 4x^2$$, kéo theo $$f(x) = 2x \lor f(x) = -2x, \forall x \in \mathbb{R}$$. Giả sử có $$x, y \neq 0$$ sao cho $$f(x) = 2x, f(y) = -2y$$, thay vào đề bài, ta có $$f(2x^2 - 2y) = 4x^2 + 4y$$. Do đó, ta phải có

$$4x^2 + 4y = 2(2x^2 - 2y) \lor -2(2x^2 - 2y)$$

nên $$xy = 0$$, vô lý. (Do đó $$f(x) = 2x$$ hoặc $$f(x) = -2x$$ với mọi $$x \in \mathbb{R}$$.) $$\square$$

**Bài toán 5.** *Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn*

$$f(x) f(y f(x) - 1) = x^2 f(y) - f(x)$$

*với mọi $$x, y \in \mathbb{R}$$.*

**Lời giải.** Nếu tồn tại $$u \neq 0$$ để $$f(u) = 0$$ thì thay $$x = u$$, ta có ngay $$f(x) = 0, \forall x$$.

Nếu $$f(u) = 0$$ kéo theo $$u = 0$$ thì thay $$x = y = 1$$, ta có

$$f(1) f(f(1) - 1) = 0 \quad \text{nên} \quad f(1) = 1 \lor f(0) = 0.$$

Thay $$x = 1$$, suy ra $$f(y - 1) = f(y) - 1$$. Từ đó suy ra

$$f(x)(f(y f(x)) - 1) = x^2 f(y) - f(x) \quad \text{nên} \quad f(x) f(y f(x)) = x^2 f(y).$$

Thay $$y = 1$$ thì

$$f(x) f(f(x)) = x^2.$$

Thay $$x \to x + 1$$ thì $$(f(x) + 1)(f(f(x)) + 1) = (x + 1)^2$$ nên

$$f(x) + f(f(x)) = 2x.$$

Giải hệ tổng–tích này, ta có $$f(x) = f(f(x)) = x$$. Thử lại ta thấy thỏa. $$\square$$

**Bài toán 6.** *Xét hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn*

$$f(x^2) + f(xy) = f(f(x)) + y f(x) + x f(y) \quad \text{với mọi } x, y.$$

1. *Chứng minh rằng $$f$$ là hàm hằng.*
2. *Khẳng định còn đúng không nếu điều kiện đề bài đổi thành*

$$f(x^2) + f(xy) = f(f(x)) + y f(x) + \lvert x \rvert f(y)\text{?}$$

**Lời giải.** 1) Thay $$x = 0$$, ta có $$2f(0) = f(f(0)) + y f(0)$$; nếu $$f(0) \neq 0$$ thì $$y = 2 - \frac{f(f(0))}{f(0)}$$ là hằng số, vô lý. Do đó $$f(0) = 0$$. Thay $$y = 0$$, ta có

$$f(x^2) = f(f(x)) \quad \text{với mọi } x. \tag{*}$$

Do đó, ta viết lại điều kiện đã cho là $$f(xy) = y f(x) + x f(y)$$ với mọi $$x, y \in \mathbb{R}$$.

- Thay $$x = y = 1$$ thì $$f(1) = 2f(1)$$ nên $$f(1) = 0$$.
- Thay $$x = y = -1$$ thì $$f(1) = -2f(-1)$$ nên $$f(-1) = 0$$.
- Thay $$y = -1$$ thì $$f(-x) = -f(x)$$ nên $$f$$ là hàm số lẻ.

Cuối cùng, trong $$(*)$$ thay $$x \to -x$$ thì

$$f(f(x)) = f(x^2) = f(f(-x)) = f(-f(x)) = -f(f(x)).$$

Suy ra $$f(f(x)) = f(x^2) = 0, \forall x$$ nên $$f(x) = 0, \forall x > 0$$; mà $$f(-x) = -f(x)$$ nên ta cũng có $$f(x) = 0, \forall x < 0$$. Điều này chứng tỏ $$f(x) \equiv 0$$ là hàm hằng.

2) Câu trả lời là phủ định. Thật vậy, xét hàm số:

$$f(x) = \begin{cases} 0, & \forall x \ge 0 \\ -x, & \forall x < 0. \end{cases}$$

Khi đó, $$f(x^2) = 0$$ và $$f(f(x)) = f(0) = 0, \forall x \ge 0$$ và $$f(f(x)) = f(-x) = 0, \forall x < 0$$ nên ta luôn có $$f(f(x)) = 0, \forall x$$, điều kiện ban đầu trở thành

$$f(xy) = y f(x) + \lvert x \rvert f(y).$$

Dễ dàng kiểm tra nếu $$x = 0$$ hoặc $$y = 0$$ thì đẳng thức trên đúng. Ta xét các trường hợp sau:

- Nếu $$x > 0, y > 0$$ thì dễ thấy tất cả các số hạng đều bằng $$0$$, thỏa mãn.
- Nếu $$x > 0, y < 0$$ thì $$-xy = 0 + x(-y)$$, đúng.
- Nếu $$x < 0, y < 0$$ thì $$0 = y(-x) + (-x)(-y)$$, đúng.
- Nếu $$x < 0, y > 0$$ thì $$-xy = y(-x) + (-x) \cdot 0$$, cũng đúng.

Do đó, hàm số đã nêu thỏa mãn điều kiện đề bài. $$\square$$

**Bài toán 7.** *Với các số thực $$m, n$$, giả sử tồn tại hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn*

$$f(x + m \cdot f(xy)) = f(x) + n \cdot x f(y)$$

*với mọi $$x, y \in \mathbb{R}$$.*

1. *Chứng minh rằng nếu $$f$$ là hàm toàn ánh và $$f(1) = 1$$ thì phải có $$m = n$$.*
2. *Ứng với $$m = n = 1$$, tìm tất cả các hàm số thỏa mãn đề bài.*

**Lời giải.** 1) Trước hết, ta thấy nếu $$m = 0$$ thì $$n \cdot x f(y) = 0, \forall x, y \in \mathbb{R}$$, kéo theo $$n = 0$$. Còn nếu $$n = 0$$ thì

$$f(x + m \cdot f(x)f(y)) = f(x) \quad \text{với mọi } x, y \in \mathbb{R}.$$

Nếu $$m \neq 0$$ thì xét $$x_0$$ sao cho $$f(x_0) \neq 0$$, chọn $$y$$ để $$f(y) = -\frac{x_0}{f(x_0)m}$$ thay vào, ta có $$f(0) = f(x_0)$$, kéo theo $$f(x)$$ là hàm hằng, không thỏa mãn tính chất toàn ánh. Điều này cho ta thấy $$m = 0$$ và $$n = 0$$.

Cuối cùng, xét $$mn \neq 0$$. Gọi $$x_0$$ là số thực thỏa mãn $$f(x_0) = 0$$ thì cho $$x = x_0$$, ta có

$$f(x_0 + m \cdot f(x_0)) = f(x_0) + n \cdot x_0 f(1) \implies x_0 = 0$$

hay $$f(0) = 0$$. Thay $$x = 1$$ vào đề bài, ta có $$f(1 + m f(y)) = 1 + n f(y)$$ nên $$f$$ tuyến tính, mà $$f(0) = 0, f(1) = 1$$ kéo theo $$f(x) = x$$, thay vào thì có ngay $$m = n$$.

2) Ta có

$$f(x + f(xy)) = f(x) + x f(y).$$

Cho $$x = y = -1$$, ta có $$f(-1 + f(1)) = 0$$ nên tồn tại $$u$$ để $$f(u) = 0$$. $$(*)$$ Thay $$x = u, y = 1$$, ta có $$0 = m u f(1) \implies u f(1) = 0$$. Ta xét hai trường hợp:

1. Nếu $$f(1) = 0$$ thì thay $$x = \frac{1}{y}, y \neq 0$$, ta có $$f(y) = 0, \forall y \neq 0$$. Tiếp tục thay $$y = 0$$ thì

   $$f(x + f(0)) = f(x) + x f(0).$$

   Chọn $$x \neq 0, x \neq -f(0)$$ thì dễ dàng có được $$f(0) = 0$$ nên ta có $$f(x) = 0, \forall x \in \mathbb{R}$$.

2. Nếu $$f(1) \neq 0$$ thì $$u = 0$$ hay $$f(0) = 0$$. Thay vào $$(*)$$, ta có $$f(1) = 1$$. Với $$x, y \neq 0$$, đặt $$z = x + y f\left(\frac{x}{y}\right)$$ thì trong đề bài, thay $$x \to \frac{x}{y}, y \to 1$$, ta có

   $$f\left(\frac{x}{y} + f\left(\frac{x}{y}\right)\right) = f\left(\frac{x}{y}\right) + \frac{x}{2y}$$

   hay

   $$f\left(\frac{z}{y}\right) = f\left(\frac{x}{y}\right) + \frac{x}{2y}.$$

   Thay $$x \to y, y \to \frac{x}{y}$$, ta có

   $$f(y + f(x)) = f(y) + y f\left(\frac{x}{y}\right).$$

   Cuối cùng, thay $$x \to y, y \to \frac{z}{y}$$ ta có

   $$f(y + m f(z)) = f(y) + y f\left(\frac{z}{y}\right) = f(y) + y f\left(\frac{x}{y}\right) + x.$$

   Do đó $$f(y + f(z)) = f(y + f(x)) + x$$. Thay $$y = -f(x)$$ thì $$f(-f(x) + f(z)) = x$$ nên $$f$$ toàn ánh. Thay $$x \to 1, y \to x$$ thì

   $$f(1 + f(x)) = f(1) + f(x).$$

   Vì $$f$$ toàn ánh nên đặt $$t = f(x) + 1$$, ta có $$f(t) = t + f(1) - 1$$ với mọi $$t \in \mathbb{R}$$. Thay vào đề bài, ta có $$f(1) = 1$$ nên $$f(x) = x, \forall x \in \mathbb{R}$$.

Vậy tất cả các hàm cần tìm là $$f(x) = 0$$, $$f(x) = x$$. $$\square$$

**Bài toán 8.** *Cho hàm số $$f : \mathbb{R} \to \mathbb{R}^+$$ thỏa mãn*

$$f(x - y) f(y - z) f(z - x) = 8 \quad \text{và} \quad f(x) \ge 2, \forall x \ge 0.$$

*Xác định $$f(x)$$.*

**Lời giải.** Đặt $$f(x) = 2^{g(x) + 1}$$ thì có $$g(x) \ge 0, \forall x \ge 0$$ và

$$g(x - y) + g(y - z) + g(z - x) = 0.$$

Suy ra $$g(x) + g(y) + g(z) = 0$$ với mọi $$x + y + z = 0$$. Suy ra $$g$$ là hàm lẻ và cộng tính. Suy ra $$g(x) = ax$$ nên $$f(x) = 2^{ax + 1}$$ với $$a \ge 0$$. $$\square$$

**Bài toán 9.** *Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ sao cho*

$$f(x + y^2 + z^3) = f(x) + f(y)^2 + f(z)^3$$

*với mọi $$x, y, z$$.*

**Lời giải.** Thay $$x = y = z = 0$$ có $$f(0)^2 + f(0)^3 = 0$$ nên $$f(0) = 0$$ hoặc $$f(0) = -1$$.

1. Nếu $$f(0) = 0$$ thì thay $$z = 0$$ là có $$f(x + y^2) = f(x) + f(y)^2 \ge f(x)$$ nên $$f$$ đồng biến. Ngoài ra, ta cũng có

   $$f(x + z^3) = f(x) + f(z)^3.$$

   Suy ra $$f(z^3) = f(z)^3$$ nên $$f(x + z^3) = f(x) + f(z^3)$$, chứng tỏ $$f$$ cộng tính và $$f(x) = ax$$ (thử lại được $$a = 1$$ hoặc $$a = 0$$; kết luận ở dưới cho $$f(x) = x$$).

2. Nếu $$f(0) = -1$$ thì thay vào có

   $$f(y^2) = f(y)^2 - 2 \quad \text{nên suy ra} \quad f(x)^2 = f(-x)^2.$$

   Thay $$y = 0$$, dễ dàng có $$f(x) + f(-x) = -2$$. Giải ra có $$f(x) = f(-x) = -1, \forall x$$.

Vậy có hai hàm số thỏa mãn đề bài là $$f(x) = x$$ và $$f(x) = -1$$. $$\square$$

**Bài toán 10.** *Tìm tất cả hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn điều kiện $$f(0) = 0$$ và*

$$f(x + y^3) + f(x^2 + y) = x f(x) + x + f(f(y + y^3))$$

*với mọi $$x, y \in \mathbb{R}$$.*

**Lời giải.** Thế $$x = 0$$, ta có $$f(y) + f(y^3) = f(f(y + y^3))$$ nên viết lại đề bài thành

$$f(x + y^3) + f(x^2 + y) = x f(x) + x + f(y) + f(y^3). \tag{*}$$

Thay $$x \to x^3, -x^3$$, ta có

$$f(x^3 + y^3) + f(x^6 + y) = x^3 f(x^3) + x^3 + f(y) + f(y^3)$$

và

$$f(-x^3 + y^3) + f(x^6 + y) = -x^3 f(-x^3) - x^3 + f(y) + f(y^3).$$

Suy ra

$$f(x^3 + y^3) - f(-x^3 + y^3) = x^3\bigl(f(x^3) + f(-x^3) + 2\bigr).$$

Đổi $$x^3, y^3 \to x, y$$ ta có

$$f(x + y) - f(y - x) = x(f(x) + f(-x) + 2). \tag{**}$$

Thay $$y = 0$$, ta có $$f(x) - f(-x) = x(f(x) + f(-x) + 2)$$ nên $$(**)$$ viết lại thành

$$f(x + y) - f(y - x) = f(x) - f(-x).$$

Thay $$x = y$$, ta có $$f(x) - f(-x) = f(2x)$$ nên $$f(x + y) - f(y - x) = f(2x)$$ với mọi $$x, y$$. Từ đây suy ra $$f$$ cộng tính. Từ đây cũng có $$f$$ là hàm lẻ. Thay lại vào $$(*)$$, ta có

$$f(x) + f(x^2) = x f(x) + x.$$

Thay $$x \to -x$$, ta có $$-f(x) + f(x^2) = x f(x) - x$$ nên $$f(x) = x$$.

Thử lại thấy thỏa. Vậy tất cả các hàm số cần tìm là $$f(x) = x$$. $$\square$$

### 3. Bài tập tự luyện

**Bài 1.** *Tìm tất cả các hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn:*

1. $$f(xy) + f(x + y) = x + y + xy, \forall x, y \in \mathbb{R}^+$$.
2. $$x^2(f(x) + f(y)) = (x + y)f(y f(x)), \forall x, y > 0$$.

**Bài 2.** *Tìm tất cả các hàm $$f, g : \mathbb{R}^+ \to \mathbb{R}^+$$ sao cho $$f(1) = g(1)$$ và với mọi $$x, y > 0$$ thì*

$$\begin{aligned}
f(g(x) + y) &= f(x) + g(y) \\
g(f(x) + y) &= g(x) + f(y)
\end{aligned}$$

*Chứng minh rằng $$f(x) = g(x), \forall x \in \mathbb{R}^+$$.*

**Gợi ý.** Chứng tỏ rằng $$f(x) \ge x, g(x) \ge x$$ với mọi $$x > 0$$.

**Bài 3.** *Tìm tất cả các hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ sao cho $$f(f(x) + 2y) = f(2x + y) + 2y$$ với mọi $$x, y > 0$$.*

**Gợi ý.** Nếu tồn tại $$a > 0, b \in \mathbb{R}$$ thỏa $$f(x + a) = f(x) + b$$ với mọi $$x > 0$$ thì $$a = b$$.

**Bài 4.** *Tìm tất cả các hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn*

$$f\bigl(3f^2(xy) + (xy)^2\bigr) = (x f(y) + y f(x))^2$$

*với mọi $$x, y > 0$$.*

**Gợi ý.** Biến đổi thích hợp đưa về $$x f(y) + y f(x) = cxy + f(xy)$$.

**Bài 5.** *Tìm tất cả hàm $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ sao cho*

$$f(x + f(y)) = f(x) - x + f(x + y)$$

*với mọi $$x, y > 0$$.*

**Gợi ý.** Dùng phương pháp thêm biến

$$(x, y) \to \left(z, \frac{f(y)}{2} + x\right), \left(y, \frac{f(z)}{2} + x\right)$$

để đưa về $$f(x + u) = f(x + v) + w$$ hay $$f(x + u - v) = f(x) + w$$. Từ đó chứng minh rằng $$w = 2(u - v)$$ để suy ra $$f(x) - 2x = \text{const}$$.

**Bài 6.** *Tìm tất cả các hàm $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ sao cho*

$$f(f(xy) - xy) + x f(y) + y f(x) = f(xy) + f(x)f(y), \quad \forall x, y > 0.$$

**Gợi ý.** Sử dụng các phép thế

$$(x, y) \to (x + f(z), y), (x, z), (x + y, z)$$

để thu được các đẳng thức rồi cộng lại, từ đó chứng minh rằng $$f(x) - x = \text{const}$$.

**Bài 7.** *Tìm tất cả các hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn*

$$f(x)^2 - f(y)f(z) = f(x^y)f(y)f(z)[f(y^z) - f(z^x)]$$

*với mọi số thực $$x, y, z > 0$$ phân biệt.*

**Gợi ý.** Đổi vai trò $$(x, y, z)$$ cho nhau rồi cộng lại, dùng bất đẳng thức AM–GM.

**Bài 8.** *Cho hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn $$f(x + y) = f(x) + f(y), \forall x, y \in \mathbb{R}$$.*

1. *Cho biết rằng $$f(x^{2020}) = f(x)^{2020}$$. Chứng minh rằng $$f(x) = ax, \forall x$$.*
2. *Cho biết rằng $$f(x^{2019}) = f(x)^{2019}$$. Chứng minh rằng $$f(x) = ax, \forall x$$.*

**Gợi ý.** 1) Từ giả thiết suy ra $$f(x) \ge 0, \forall x \ge 0$$ nên $$f$$ đồng biến. Ta có $$f(x) = ax, \forall x \in \mathbb{Q}$$ nên xét dãy để chỉ ra $$f(x) = ax, \forall x \in \mathbb{R}$$.
2) Tính bằng hai cách biểu thức $$f(x + y)^{2019}$$.

**Bài 9.** *Cho hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn:*

$$f(x + y) = f(x) + f(y), \forall x, y \quad \text{và} \quad \lvert f(x) - x \rvert \le 2019$$

*với mọi $$x$$. Chứng minh rằng $$f(x) = x$$.*

**Gợi ý.** Ta có $$f(2x) = 2f(x)$$ nên $$f(2^n x) = 2^n f(x)$$. Giả sử $$f(x_0) = x_0 + \varepsilon$$ thì

$$f(2^n x_0) = 2^n x_0 + 2^n \varepsilon$$

với $$\varepsilon \neq 0$$. Thay vào đề, ta có $$\lvert 2^n \varepsilon \rvert \le 2019, \forall n$$, vô lý.

**Bài 10.** *Cho hàm số $$f : \mathbb{R} \to \mathbb{R}$$ liên tục và thỏa mãn $$f(x + f(y + z)) + f(y + f(z + x)) + f(z + f(x + y)) = 0$$ với mọi $$x, y, z \in \mathbb{R}$$.*

1. *Chứng minh rằng $$f(0) = 0$$.*
2. *Cho biết rằng $$f(2019) \neq 0$$, chứng minh rằng $$f$$ là hàm số toàn ánh. Từ đó tìm tất cả các hàm số thỏa mãn đề bài.*

**Gợi ý.** 1) Cho $$x = y = z$$, ta có

$$f(x + f(2x)) = 0 \quad \text{nên} \quad f\left(-\frac{x}{2} + f(x)\right) = 0.$$

Lại thay $$x \to f(x) - \frac{x}{2}$$ thì $$f\left(\frac{x}{4} - \frac{1}{2}f(x)\right) = 0$$, cứ như thế thì có $$f(0) = 0$$.
2) Ta có

$$f(f(2x) - x) = -2f(x)$$

nên nếu có $$f(x_0) \neq 0$$ thì xét dãy để có $$f(x) \to \pm\infty$$, và do tính liên tục nên nó toàn ánh. Cho $$y = z = 0$$ thì $$f(x) + 2f(f(x)) = 0$$ nên $$f(x) = -\frac{x}{2}$$.

**Bài 11.** *Xét các hàm số $$f : \mathbb{R}^+ \to \mathbb{R}$$ sao cho với mọi $$x, y > 0$$ thì:*

- *i) $$f(x) + f(y) \le f\left(\frac{x+y}{2}\right)$$.*
- *ii) $$(x + y)[y f(x) + x f(y)] \ge xy f(x + y)$$.*

1. *Chứng minh rằng $$f(2^n x) = 4^n f(x), \forall x > 0$$.*
2. *Đặt $$g(x) = \frac{f(x)}{x}$$, chứng minh rằng $$g(nx) = n g(x), \forall n \in \mathbb{Z}^+, x > 0$$.*
3. *Tìm tất cả các hàm số $$f(x)$$ thỏa mãn đề bài.*

**Bài 12.** *Tìm tất cả các song ánh $$f : \mathbb{R} \to \mathbb{R}$$ liên tục sao cho:*

- *i) $$f(f(x)) = 4f(x) - 3x$$ với mọi số thực $$x$$.*
- *ii) $$\lim_{x \to -\infty} (3x - f(x)) = -\infty$$ và $$\lim_{x \to +\infty} (3x - f(x)) = +\infty$$.*

**Bài 13.** *Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ liên tục và thỏa mãn:*

1. $$f(f(f(x))) = 2x - f(x)$$ với mọi $$x$$.
2. $$f(f(x)) = a f(x) + bx$$ với mọi số thực $$x$$, trong đó $$a, b \in \left(0; \frac{1}{2}\right)$$.

**Bài 14.** *Tìm tất cả các hàm số liên tục $$f : [-1; 1] \to [-1; 1]$$ sao cho:*

1. $$f(x) = f(4x^3 - 3x)$$ với mọi $$-1 \le x \le 1$$.
2. $$2f(x) = f(x^2) + f\left(\frac{x+1}{2}\right)$$ với mọi $$-1 \le x \le 1$$.

**Bài 15.**

1. *Cho các hàm số liên tục $$f, g : \mathbb{R} \to \mathbb{R}$$ thỏa mãn $$f(x) \in \mathbb{Q}$$ khi và chỉ khi $$g(x) \notin \mathbb{Q}$$. Chứng minh rằng $$f, g$$ là các hàm hằng.*
2. *Giả sử $$f$$ là hàm số liên tục thỏa mãn*

$$f(x) + f\left(x + \frac{2019}{2}\right) \in \mathbb{Q} \iff f(x + 11) + f(x + 4) + f(x + 2019) \notin \mathbb{Q}.$$

*Chứng minh rằng phương trình $$x^{11} - 4x + 2019 = f(x)$$ có nghiệm.*

**Bài 16 (PTH sau các phép biến đổi).** *Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ liên tục sao cho:*

1. $$f(x^3) - f(x) = x(x^2 - 1)$$.
2. $$f(x) - x = f(f(x) - x)$$ và $$f(0) = 0$$.
3. $$f(x) + f(x^2 + 2x) = x^2 + 3x + 4026$$ với mọi $$x$$.

**Bài 17.** *Tìm tất cả các hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ liên tục sao cho:*

- *i) $$f(2x) = 2f(x)$$.*
- *ii) $$f\bigl(f^3(x)(e^{f(x)} - 1)\bigr) = x^2(e^x - 1)f(x)$$ với mọi $$x > 0$$.*
- *iii) $$f(e - 1) = (e - 1)f(1)$$.*
- *iv) $$f(k) \in \mathbb{Z}^+, \forall k \in \mathbb{Z}^+$$.*

**Bài 18.** *Tìm tất cả các hàm số liên tục $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn*

$$f(x^3 + y^3 + x f^2(x) + y f^2(y)) = \frac{f(x) + f(y)}{2}$$

*với mọi $$x, y \in \mathbb{R}$$.*

**Gợi ý.** Đặt $$g(x) = x(x^2 + f^2(x))$$ (trong bài viết gốc ghi $$x(x^2 + f(x^2))$$) thì $$g$$ cũng liên tục, lẻ và $$g(0) = 0$$. Ta viết lại thành

$$2f(g(x) + g(y)) = f(x) + f(y).$$

Ta chứng minh rằng $$g(x)$$ không bị chặn để suy ra $$g(x)$$ toàn ánh trên $$\mathbb{R}$$. Từ đó tìm được hai hàm là $$f(x) = 0$$ và $$f(x) = \frac{1}{2} - x$$.

### Tài liệu

1. Phạm Văn Ninh, *Các bài toán về phương trình hàm liên tục*, 2019.
2. Group "Hướng tới Olympic Toán VN" trên Facebook.
3. Group "Bài toán hay - Lời giải đẹp" trên Facebook.
4. Võ Quốc Bá Cẩn, *Xây dựng dãy số trong giải phương trình hàm* (Tạp chí Epsilon).
5. artofproblemsolving.com.
6. Nguyễn Trọng Tuấn, *Đề thi chọn đội tuyển PTNK 2018*.
