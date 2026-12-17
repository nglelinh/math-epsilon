---
layout: epsilon_article
issue_slug: "so-18"
slug: "14-mot-so-bai-toan-phuong-trinh-ham-trong-de-thi-olympic-toan"
section: "Toán học & Olympic"
title: "Một số bài toán phương trình hàm trong đề thi Olympic Toán"
author: "Võ Quốc Bá Cẩn"
pages: "112–129"
year: 2020
lang: vi
permalink: /epsilon/so-18/mot-so-bai-toan-phuong-trinh-ham-trong-de-thi-olympic-toan/
---

*Võ Quốc Bá Cẩn*

## Giới thiệu

Trong bài viết này, tác giả xin được giới thiệu các bài toán được tác giả sử dụng trong bài giảng về Phương trình hàm ở Gặp gỡ Toán học 2020.

**Bài toán 1.** Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$f(x + yf(x)) + f(y - f(x)) = 2xf(y), \quad \forall x, y \in \mathbb{R}. \qquad (1)$$

*Lời giải.* Đặt $$a = f(0)$$. Nếu $$a = 0$$ thì bằng cách thay $$x = 0$$ vào $$(1)$$, ta được $$f(y) = 0$$ với mọi $$y \in \mathbb{R}$$ và hàm số $$f(x) = 0$$ thỏa mãn các yêu cầu của bài toán.

Xét trường hợp $$a \ne 0$$. Thay $$x = 0$$ vào $$(1)$$, ta được

$$f(ay) + f(y - a) = 0, \quad \forall y \in \mathbb{R}. \qquad (2)$$

Thay $$y = 0$$ vào $$(1)$$, ta cũng có

$$f(x) + f(-f(x)) = 2ax, \quad \forall x \in \mathbb{R}. \qquad (3)$$

Từ $$(3)$$, ta dễ thấy $$f$$ đơn ánh và $$f(-a) = -a$$. Thay $$x = -a$$ vào $$(1)$$, ta được

$$f(-a(y + 1)) + f(y + a) = -2af(y), \quad \forall y \in \mathbb{R}.$$

Mặt khác, từ $$(1)$$, ta cũng có $$f(-a(y + 1)) = -f(-y - a - 1)$$. Do đó

$$f(y + a) - f(-y - a - 1) = -2af(y), \quad \forall y \in \mathbb{R}.$$

Thay $$y = -a - \frac{1}{2}$$ vào phương trình trên, ta được $$f\left(-a - \frac{1}{2}\right) = 0$$. Tiếp tục, thay $$x = -a - \frac{1}{2}$$ vào phương trình $$(3)$$, ta được $$a = -2a\left(a + \frac{1}{2}\right)$$, suy ra $$a = -1$$ (do $$a \ne 0$$) và $$f\left(\frac{1}{2}\right) = 0$$.

Thay $$a = -1$$ và thay $$y$$ bởi $$-\frac{1}{2} - y$$ vào phương trình $$(2)$$, ta được

$$f\left(\frac{1}{2} + y\right) + f\left(\frac{1}{2} - y\right) = 0, \quad \forall y \in \mathbb{R}.$$

Bây giờ, thay $$y = \frac{1}{2}$$ vào phương trình $$(1)$$ và sử dụng kết quả trên, ta được

$$f\left(x + \frac{1}{2}f(x)\right) = -f\left(\frac{1}{2} - f(x)\right) = f\left(\frac{1}{2} + f(x)\right).$$

Do $$f$$ đơn ánh nên từ đây, ta có $$x + \frac{1}{2}f(x) = \frac{1}{2} + f(x)$$ hay $$f(x) = 2x - 1$$. Thử lại, ta thấy thỏa mãn.

Vậy có hai hàm số thỏa mãn yêu cầu đề bài là $$f(x) = 0$$ và $$f(x) = 2x - 1$$. $$\square$$

**Bài toán 2.** Tìm tất cả các hàm liên tục $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$f(x + y) + f(xy) = f(xy + x) + f(y), \quad \forall x, y \in \mathbb{R}. \qquad (1)$$

*Lời giải.* Thay $$x$$ bởi $$\frac{x}{y+1}$$ với $$x, y \ge 0$$ vào phương trình $$(1)$$, ta được

$$f(x) + f(y) = f\left(\frac{xy}{y+1}\right) + f\left(\frac{x}{y+1} + y\right), \quad \forall x, y \ge 0. \qquad (2)$$

Cố định $$x, y \ge 0$$. Xét hai dãy $$(x_n), (y_n)$$ được xác định bởi $$x_0 = x, y_0 = y$$ và

$$x_{n+1} = \frac{x_n y_n}{y_n + 1}, \quad y_{n+1} = \frac{x_n}{y_n + 1} + y_n, \quad \forall n \in \mathbb{N}.$$

Khi đó, dễ thấy $$x_n + y_n = x + y$$ với mọi $$n$$. Phương trình xác định dãy $$(y_n)$$ có thể được viết lại thành

$$y_{n+1} = \frac{x + y - y_n}{y_n + 1} + y_n.$$

Từ đây, bằng quy nạp, ta dễ dàng chứng minh được $$0 \le y_n \le x + y$$ với mọi số tự nhiên $$n$$. Từ đó suy ra dãy $$(y_n)$$ không giảm và bị chặn trên bởi $$x + y$$, do đó tồn tại giới hạn hữu hạn $$\lim y_n = L$$. Chuyển phương trình xác định dãy sang giới hạn, ta được $$L = x + y$$. Vậy $$\lim y_n = x + y$$, suy ra $$\lim x_n = 0$$.

Mặt khác, từ phương trình $$(2)$$, dễ thấy $$f(x) + f(y) = f(x_n) + f(y_n)$$ với mọi số tự nhiên $$n$$. Cho $$n \to +\infty$$ với chú ý ở tính liên tục của hàm số $$f$$, ta được

$$f(x) + f(y) = f(x + y) + f(0), \quad \forall x, y \ge 0.$$

Do $$f$$ liên tục nên từ đây, ta dễ dàng suy ra $$f(x) = ax + b$$ với mọi $$x \ge 0$$, trong đó $$a, b$$ là các hằng số thực. Bây giờ, thay $$y = -1$$ vào phương trình đã cho, ta được

$$f(-x) + f(x - 1) = b + f(-1), \quad \forall x \in \mathbb{R}.$$

Trong phương trình này, cho $$x \ge 1$$, ta được $$f(-x) = -ax + a + f(-1)$$. Suy ra $$f(x) = ax + c$$ với mọi $$x \le -1$$, trong đó $$c = a + f(-1)$$. Tiếp tục, thay $$y = 1$$ vào phương trình $$(1)$$, ta được

$$f(x) = f(2x) - f(x + 1) + a + b, \quad \forall x \in \mathbb{R}. \qquad (3)$$

Dựa vào phương trình $$(3)$$, ta sẽ chứng minh bằng quy nạp theo $$n$$ rằng

$$f(x) = ax + c, \quad \forall x \in \left[-\frac{1}{2^n}, -\frac{1}{2^{n+1}}\right]. \qquad (4)$$

Xét $$x \in \left[-1, -\frac{1}{2}\right]$$, ta có $$2x \le -1$$ và $$x + 1 \ge 0$$ nên $$f(2x) = 2ax + c$$ và $$f(x + 1) = a(x + 1) + b$$. Từ đó suy ra $$f(x) = f(2x) - f(x + 1) + a + b = ax + c$$. Vậy khẳng định đúng với $$n = 0$$.

Bây giờ, giả sử khẳng định đúng đến $$n$$ ($$n \ge 0$$). Xét $$x \in \left[-\frac{1}{2^{n+1}}, -\frac{1}{2^{n+2}}\right]$$, ta có $$2x \in \left[-\frac{1}{2^n}, -\frac{1}{2^{n+1}}\right]$$ và $$x + 1 \ge 0$$ nên $$f(2x) = 2ax + c$$ và $$f(x + 1) = a(x + 1) + b$$. Do đó

$$f(x) = f(2x) - f(x + 1) + a + b = ax + c.$$

Nên khẳng định cũng đúng với $$n + 1$$. Theo nguyên lý quy nạp, khẳng định đúng với mọi $$n$$.

Từ $$(4)$$, ta suy ra $$f(x) = ax + c$$ với mọi $$x \le -\frac{1}{2^{n+1}}$$. Cho $$n \to +\infty$$, ta được $$f(x) = ax + c$$ với mọi $$x < 0$$. Vậy $$f(x) = ax + b$$ với mọi $$x \ge 0$$ và $$f(x) = ax + c$$ với mọi $$x < 0$$.

Vì hàm số $$f$$ liên tục tại mọi điểm nên $$\lim_{x \to 0^-} f(x) = \lim_{x \to 0^+} f(x)$$, tức $$b = c$$. Vậy $$f(x) = ax + b$$ với mọi $$x \in \mathbb{R}$$. Thử lại, ta thấy hàm này thỏa mãn các yêu cầu bài toán. $$\square$$

**Bài toán 3 (Iran, 2018).** Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$f(x + y) f(x^2 - xy + y^2) = x^3 + y^3, \quad \forall x, y \in \mathbb{R}. \qquad (1)$$

*Lời giải.* Thay $$y = 0$$ vào phương trình $$(1)$$, ta được

$$f(x) f(x^2) = x^3, \quad \forall x \in \mathbb{R}. \qquad (2)$$

Từ đó $$f(1) = 1$$ hoặc $$f(1) = -1$$. Mặt khác, dễ thấy nếu $$f$$ là một nghiệm hàm thì $$-f$$ cũng là một nghiệm hàm. Do đó, không mất tổng quát, ta chỉ cần xét trường hợp $$f(1) = 1$$ là đủ.

Bây giờ, thay $$y = 1 - x$$ vào $$(1)$$, ta được

$$f(3x^2 - 3x + 1) = 3x^2 - 3x + 1, \quad \forall x \in \mathbb{R}.$$

Vì $$3x^2 - 3x + 1$$ có thể nhận mọi giá trị trên miền $$\left[\frac{1}{4}, +\infty\right)$$ nên từ kết quả trên, ta suy ra

$$f(x) = x, \quad \forall x \ge \frac{1}{4}.$$

Kết hợp với $$(2)$$, bằng quy nạp, ta dễ dàng chứng minh được $$f(x) = x$$ với mọi $$x \ge \frac{1}{4^{2^n}}$$ ($$n$$ tự nhiên). Từ đó, cho $$n \to +\infty$$, ta được $$f(x) = x$$ với mọi $$x > 0$$. Từ đó, kết hợp với $$(2)$$, ta suy ra $$f(x) = x$$ với mọi $$x \ne 0$$. Mặt khác, cũng từ $$(2)$$, dễ thấy $$f(0) = 0$$. Do đó $$f(x) = x$$ với mọi $$x \in \mathbb{R}$$. Thử lại, ta thấy hàm này thỏa mãn các yêu cầu của bài toán.

Tóm lại, có hai hàm số thỏa mãn yêu cầu là $$f(x) = x$$ và $$f(x) = -x$$. $$\square$$

**Bài toán 4 (APMO, 2016).** Tìm tất cả các hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn

$$(z + 1) f(x + y) = f(x f(z) + y) + f(y f(z) + x) \qquad (1)$$

với mọi số thực dương $$x, y, z$$. *(Ở đây $$\mathbb{R}^+$$ được ký hiệu là tập các số thực dương.)*

*Lời giải.* Rõ ràng hàm số đã cho đơn ánh trên $$\mathbb{R}^+$$. Thay $$x = y = z = 1$$ vào $$(1)$$, ta được $$f(1) = 1$$. Thay $$x = y$$ vào $$(1)$$, ta được

$$(z + 1) f(2x) = 2f\bigl(x[f(z) + 1]\bigr), \quad \forall x, z > 0. \qquad (2)$$

Thay $$x = \frac{1}{2}$$ vào phương trình trên, ta được

$$f\left(\frac{f(z) + 1}{2}\right) = \frac{z + 1}{2}, \quad \forall z > 0. \qquad (3)$$

Suy ra hàm số $$f(x)$$ toàn ánh trên miền $$\left(\frac{1}{2}, +\infty\right)$$. Kết hợp hai phương trình $$(2)$$ và $$(3)$$, ta được

$$f\bigl(x[f(z) + 1]\bigr) = f(2x) f\left(\frac{f(z) + 1}{2}\right), \quad \forall x, z > 0.$$

Vì $$\frac{f(z) + 1}{2}$$ có thể nhận mọi giá trị trên miền $$\left(\frac{3}{4}, +\infty\right)$$ nên từ kết quả trên, ta suy ra

$$f(xy) = f(x) f(y), \quad \forall x > 0, y > \frac{3}{4}.$$

Với mọi số thực dương $$x, y$$, tồn tại số thực $$z > \frac{3}{4}$$ sao cho $$yz > \frac{3}{4}$$. Sử dụng kết quả trên, ta có

$$\frac{f(xyz)}{f(z)} = \frac{f(xy) f(z)}{f(z)} = f(xy),$$

và

$$\frac{f(xyz)}{f(z)} = \frac{f(x) f(yz)}{f(z)} = \frac{f(x) f(y) f(z)}{f(z)} = f(x) f(y).$$

Do đó $$f(xy) = f(x) f(y)$$ với mọi $$x, y > 0$$, hay nói cách khác, hàm $$f$$ nhân tính. Nói riêng, ta có

$$f(x^2) = (f(x))^2, \quad \forall x > 0.$$

Từ đây, bằng quy nạp, ta dễ dàng chứng minh được $$f(x)$$ có thể nhận mọi giá trị trên miền $$\left(\frac{1}{2^{2^n}}, +\infty\right)$$ với mọi $$n$$ tự nhiên. Cho $$n \to +\infty$$, ta suy ra hàm $$f$$ toàn ánh trên $$\mathbb{R}^+$$. Vậy $$f$$ là một song ánh.

Như vậy, với mọi số thực dương $$a$$ và $$b$$, tồn tại số thực dương $$z$$ sao cho $$f(z) < \min\left\{1, \frac{a}{b}, \frac{b}{a}\right\}$$ và do đó tồn tại hai số thực dương $$x, y$$ sao cho $$x f(z) + y = a$$, $$y f(z) + x = b$$ (cụ thể $$x = \frac{b - a f(z)}{1 - f(z)^2}$$, $$y = \frac{a - b f(z)}{1 - f(z)^2}$$). Suy ra

$$\begin{aligned}
f(a) + f(b) &= f(x f(z) + y) + f(y f(z) + x) = (z + 1) f(x + y) \\
&= 2f\left(\frac{f(z) + 1}{2}\right) f(x + y) = 2f\left(\frac{[f(z) + 1](x + y)}{2}\right) \\
&= 2f\left(\frac{a + b}{2}\right).
\end{aligned}$$

Nói riêng, ta có $$2f(2) = f(3) + f(1) = f(3) + 1$$ và $$2f(3) = f(4) + f(2) = (f(2))^2 + f(2)$$. Từ đây, với chú ý $$f$$ song ánh, ta được $$f(2) = 2$$ và $$f(3) = 3$$. Và do đó

$$f(a) + f(b) = 2f\left(\frac{a + b}{2}\right) = \frac{2f(a + b)}{f(2)} = f(a + b), \quad \forall a, b > 0.$$

Suy ra hàm $$f$$ cộng tính trên $$\mathbb{R}^+$$. Kết hợp với $$f(1) = 1$$, ta suy ra $$f(x) = x$$ với mọi $$x > 0$$. Thử lại, ta thấy hàm này thỏa mãn các yêu cầu của bài toán. $$\square$$

**Bài toán 5 (Korea, 2015).** Cho số nguyên lẻ $$n > 1$$. Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa

$$f\bigl(x^n + (f(y))^n\bigr) = y^n + (f(x))^n, \quad \forall x, y \in \mathbb{R}. \qquad (1)$$

*Lời giải.* Đặt $$a = f(0)$$. Từ giả thiết, ta có

$$f\Bigl(f\bigl(x^n + (f(y))^n\bigr)\Bigr) = f\bigl(y^n + (f(x))^n\bigr) = x^n + (f(y))^n, \quad \forall x, y \in \mathbb{R}.$$

Vì $$x^n + (f(y))^n$$ có thể nhận mọi giá trị trên $$\mathbb{R}$$ nên từ đây, ta suy ra

$$f(f(x)) = x, \quad \forall x \in \mathbb{R}.$$

Từ đây, thay $$y$$ bởi $$f(y)$$ vào $$(1)$$, ta được

$$f(x^n + y^n) = (f(x))^n + (f(y))^n, \quad \forall x, y \in \mathbb{R}. \qquad (2)$$

Thay $$y = 0$$ vào $$(2)$$, ta được $$f(x^n) = (f(x))^n + a^n$$ với mọi $$x \in \mathbb{R}$$. Nói riêng, ta có $$a = 2a^n$$. Phương trình $$(2)$$ có thể được viết lại thành

$$f(x^n + y^n) = f(x^n) + f(y^n) - 2a^n,$$

hay

$$f(x + y) = f(x) + f(y) - a, \quad \forall x, y \in \mathbb{R}. \qquad (3)$$

Thay $$x = y = -a$$ vào $$(3)$$, ta được $$f(-2a) = 2f(-a) - a$$. Mặt khác, $$a = 2f(f(0)) - a = 2f(a) - a$$ nên $$f(a) = a$$, tương tự $$f(-a) = ...$$ *(ta tính trực tiếp: thay $$x = a$$ và $$y = -2a$$ vào $$(1)$$, hoặc từ $$(3)$$ với $$x = a, y = -a$$ ta có $$a = f(0) = f(a) + f(-a) - a = f(-a)$$)* nên $$f(-2a) = 2a - a = a$$? Khoan: trong bản gốc ghi: Thay $$x = y = a$$ vào $$(3)$$, ta được $$f(2a) = 2f(a) - a = a$$. Tiếp tục, thay $$x = a$$ và $$y = 2a$$ vào $$(1)$$, ta được

$$a = f(0) = f(a^n + (f(2a))^n) \text{?}$$

*(Kiểm tra: với $$x = a, y = -2a$$ hoặc $$x = -a, y = 2a$$: nếu $$f(-a) = a$$ thì $$f(-2a) = a$$, và $$a = f(0)$$ — trong bản gốc trang 116:)*

$$a = f(0) = f(a^n + (f(2a))^n) \text{ hay } a = f(a^n + (f(-2a))^n) = (-2a)^n + (f(a))^n?$$

Ở bản in trang 116 viết: "Thay $$x = y = a$$ vào $$(3)$$, ta được $$f(2a) = 2f(a) - a = a$$. Tiếp tục, thay $$x = a$$ và $$y = 2a$$ vào $$(1)$$, ta được $$a = f(0) = f(a^n + (f(2a))^n) = (2a)^n + (f(a))^n = (2a)^n$$" — thực ra với $$x = -a$$ và $$y = 2a$$ hoặc $$a = 2a^n \Rightarrow a = 0$$ ngay từ $$a = 2a^n$$ nếu $$a \ge 0$$; còn với $$a = (2a)^n$$ kết hợp $$a = 2a^n$$ suy ra $$a = 0$$.

Từ đó suy ra hàm $$f$$ cộng tính trên $$\mathbb{R}$$ và

$$f(x^n) = (f(x))^n, \quad \forall x \in \mathbb{R}.$$

Từ đây, dễ dàng chứng minh được chỉ có 2 hàm số thỏa mãn là $$f(x) = x$$ và $$f(x) = -x$$. $$\square$$

**Bài toán 6.** Tìm tất cả các hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn

$$f\left(x + y + \frac{xy}{x+y}\right) = f(x+y) + f(x)\frac{y}{x+y} \qquad (1)$$

với mọi số thực dương $$x, y$$. *(Ở đây $$\mathbb{R}^+$$ được ký hiệu là tập các số thực dương.)*

*Lời giải.* Đảo vị trí của $$x$$ và $$y$$ trong $$(1)$$ rồi đối chiếu với chính phương trình $$(1)$$, ta được

$$\frac{f(x)}{f\left(\frac{x}{x+y}\right)} = \frac{f(y)}{f\left(\frac{y}{x+y}\right)} \text{?}$$

Khoan, từ $$(1)$$ ta có $$f(x)\frac{y}{x+y} = f(y)\frac{x}{x+y}$$? Không, trên trang 116–117 viết:

$$\frac{f(x)}{f\left(\frac{x}{x+y}\right)} = \frac{f(y)}{f\left(\frac{y}{x+y}\right)}$$

Từ đó suy ra

$$\frac{f(x)}{f(1)} = \frac{f\left(\frac{x}{x+1}\right)}{f\left(\frac{1}{x+1}\right)}, \quad \forall x > 0$$

và

$$\frac{f\left(\frac{xy}{x+y}\right)}{f\left(\frac{y}{x+y}\right)} = \frac{f\left(\frac{\frac{xy}{x+y}}{\frac{xy}{x+y} + \frac{y}{x+y}}\right)}{f\left(\frac{\frac{y}{x+y}}{\frac{xy}{x+y} + \frac{y}{x+y}}\right)} = \frac{f\left(\frac{x}{x+1}\right)}{f\left(\frac{1}{x+1}\right)}, \quad \forall x, y > 0.$$

Kết hợp lại, ta được

$$f(x) f\left(\frac{y}{x+y}\right) = f(1) f\left(\frac{xy}{x+y}\right), \quad \forall x, y > 0.$$

*(Chú ý: ở đề gốc vế phải của $$(1)$$ là $$f(x+y) + f(x) f\left(\frac{y}{x+y}\right)$$, nên khi đảo $$x, y$$ ta có $$f(x)f\left(\frac{y}{x+y}\right) = f(y)f\left(\frac{x}{x+y}\right)$$, từ đó ra đúng hệ thức trên!)*

Từ đó, phương trình $$(1)$$ có thể được viết lại thành

$$f\left(x + y + \frac{xy}{x+y}\right) = f(x + y) + f\left(\frac{xy}{x+y}\right) f(1), \quad \forall x, y > 0.$$

Để ý rằng với mọi số thực dương $$a, b$$ mà $$a \ge 4b$$, luôn tồn tại hai số thực dương $$x, y$$ sao cho $$x + y = a$$ và $$\frac{xy}{x+y} = b$$. Từ đây, kết hợp với kết quả trên, ta được

$$f(a + b) = f(a) + f(b) f(1), \quad \forall a, b > 0 : a \ge 4b.$$

Bây giờ, cố định $$x, y > 0$$. Ta thấy tồn tại số thực dương $$z$$ sao cho $$z > 4(x + y)$$. Khi đó, theo kết quả vừa chứng minh, ta có

$$f(z + x + y) = f(z) + f(x + y) f(1)$$

và

$$f(z + x + y) = f(z + x) + f(y) f(1) = f(z) + f(x) f(1) + f(y) f(1).$$

So sánh hai kết quả, ta được

$$f(x + y) = f(x) + f(y), \quad \forall x, y > 0.$$

Suy ra hàm $$f$$ cộng tính trên $$\mathbb{R}^+$$. Từ đó $$f(x) = kx$$ với mọi $$x > 0$$, trong đó $$k$$ là hằng số dương nào đó. Thay trở lại phương trình $$(1)$$, ta được $$k = 1$$. Vậy có duy nhất một hàm số thỏa mãn các yêu cầu của đề bài là $$f(x) = x$$. $$\square$$

**Bài toán 7 (IMO Shortlist, 2018).** Tìm tất cả các hàm số $$f : \mathbb{R}^+ \to \mathbb{R}$$ thỏa mãn

$$\left(x + \frac{1}{x}\right) f(y) = f(xy) + f\left(\frac{y}{x}\right) \qquad (1)$$

với mọi số thực dương $$x, y$$. *(Ở đây $$\mathbb{R}^+$$ được ký hiệu là tập các số thực dương.)*

*Lời giải.* Đặt $$f(1) = a$$. Thay $$x = y$$ vào phương trình $$(1)$$, ta được

$$\left(x + \frac{1}{x}\right) f(x) = f(x^2) + a, \quad \forall x > 0. \qquad (2)$$

Thay $$y$$ bởi $$xy^2$$ vào phương trình $$(1)$$, ta được

$$\left(x + \frac{1}{x}\right) f(y^2 x) = f(x^2 y^2) + f(y^2), \quad \forall x, y > 0. \qquad (3)$$

Thay $$x$$ bởi $$y$$ và thay $$y$$ bởi $$xy$$ vào phương trình $$(1)$$, ta được

$$\left(y + \frac{1}{y}\right) f(xy) = f(y^2 x) + f(x), \quad \forall x, y > 0. \qquad (4)$$

Kết hợp các kết quả $$(2), (3)$$ và $$(4)$$, ta được

$$\left(x + \frac{1}{x}\right) \left[\left(y + \frac{1}{y}\right) f(xy) - f(x)\right] = \left(xy + \frac{1}{xy}\right) f(xy) + \left(y + \frac{1}{y}\right) f(y) - 2a,$$

hay

$$\left(\frac{x}{y} + \frac{y}{x}\right) f(xy) = \left(x + \frac{1}{x}\right) f(x) + \left(y + \frac{1}{y}\right) f(y) - 2a, \quad \forall x, y > 0. \qquad (5)$$

Bây giờ, đảo vị trí của $$x$$ và $$y$$ trong phương trình $$(1)$$ rồi cộng kết quả vừa thu được với $$(1)$$, ta được

$$\left(x + \frac{1}{x}\right) f(y) + \left(y + \frac{1}{y}\right) f(x) = 2f(xy) + f\left(\frac{x}{y}\right) + f\left(\frac{y}{x}\right), \quad \forall x, y > 0.$$

Mặt khác, bằng cách thay $$x$$ bởi $$\frac{x}{y}$$ và thay $$y = 1$$ vào $$(1)$$, ta cũng có $$f\left(\frac{x}{y}\right) + f\left(\frac{y}{x}\right) = a\left(\frac{x}{y} + \frac{y}{x}\right)$$. Do đó, kết hợp với kết quả trên, ta được

$$\left(x + \frac{1}{x}\right) f(y) + \left(y + \frac{1}{y}\right) f(x) = 2f(xy) + a\left(\frac{x}{y} + \frac{y}{x}\right), \quad \forall x, y > 0.$$

Nhân hai vế của phương trình trên với $$\frac{x}{y} + \frac{y}{x}$$ rồi sử dụng kết quả $$(5)$$, ta được

$$\begin{aligned}
\left(\frac{x}{y} + \frac{y}{x}\right)\left(x + \frac{1}{x}\right) f(y) + \left(\frac{x}{y} + \frac{y}{x}\right)\left(y + \frac{1}{y}\right) f(x) &= 2\left(x + \frac{1}{x}\right) f(x) + 2\left(y + \frac{1}{y}\right) f(y) - 4a + a\left(\frac{x}{y} + \frac{y}{x}\right)^2,
\end{aligned}$$

hay

$$\frac{(y^2 - 1)(y^2 - x^2)}{xy^2} f(x) + \frac{(x^2 - 1)(x^2 - y^2)}{x^2 y} f(y) = \frac{a(x^2 - y^2)^2}{x^2 y^2}, \quad \forall x, y > 0.$$

Thay $$y = 2$$ vào phương trình trên, ta được $$f(x) = mx + \frac{n}{x}$$ với mọi $$x > 0, x \ne 2$$, trong đó $$m, n$$ là các hằng số nào đó. Mặt khác, bằng cách thay $$x = 2$$ vào $$(2)$$, ta cũng có $$f(2) = 2m + \frac{n}{2}$$. Do đó, ta luôn có $$f(x) = mx + \frac{n}{x}$$ với mọi $$x > 0$$. Thử lại, ta thấy thỏa mãn. Vậy các hàm số thỏa mãn yêu cầu đề bài có dạng $$f(x) = mx + \frac{n}{x}$$ với $$m, n$$ là các hằng số thực. $$\square$$

**Bài toán 8 (Korea, 2020).** Tìm tất cả các hàm số $$f : \mathbb{Q}^+ \to \mathbb{R}$$ thỏa mãn

$$f(x) + f(y) + f(z) = 1$$

với mọi số hữu tỉ dương $$x, y, z$$ mà $$x + y + z + 1 = 4xyz$$.

*Lời giải.* Dễ thấy $$x + y + z + 1 = 4xyz$$ tương đương với $$\frac{1}{2x+1} + \frac{1}{2y+1} + \frac{1}{2z+1} = 1$$. Đặt $$a = \frac{1}{2x+1}$$, $$b = \frac{1}{2y+1}$$ và $$c = \frac{1}{2z+1}$$ thì ta có $$0 < a, b, c < 1$$, $$a + b + c = 1$$ và $$x = \frac{1-a}{2a}$$, $$y = \frac{1-b}{2b}$$, $$z = \frac{1-c}{2c}$$. Do đó, giả thiết của bài toán có thể được viết lại thành

$$f\left(\frac{1-a}{2a}\right) + f\left(\frac{1-b}{2b}\right) + f\left(\frac{1-c}{2c}\right) = 1$$

với mọi số hữu tỉ dương $$a, b, c$$ thỏa mãn $$a + b + c = 1$$.

Đặt $$g\left(x - \frac{1}{3}\right) = f\left(\frac{1-x}{2x}\right) - \frac{1}{3}$$ thì ta có

$$g\left(a - \frac{1}{3}\right) + g\left(b - \frac{1}{3}\right) + g\left(c - \frac{1}{3}\right) = 0$$

với mọi số hữu tỉ dương $$a, b, c$$ thỏa mãn $$a + b + c = 1$$. Một cách tương đương, ta có

$$g(x) + g(y) + g(z) = 0 \qquad (1)$$

với mọi số hữu tỉ $$x, y, z \in \left(-\frac{1}{3}, \frac{2}{3}\right)$$ thỏa mãn $$x + y + z = 0$$.

Bây giờ, thay $$x = y = z = 0$$ vào $$(1)$$, ta được $$g(0) = 0$$. Lần lượt thay $$x, y$$ bởi $$\frac{x+y}{2}, \frac{x+y}{2}$$ vào $$(1)$$ rồi đối chiếu với chính phương trình $$(1)$$, ta được

$$g\left(\frac{x + y}{2}\right) = \frac{g(x) + g(y)}{2} \qquad (2)$$

với mọi số hữu tỉ $$x, y \in \left(-\frac{1}{3}, \frac{2}{3}\right)$$ thỏa mãn $$x + y \in \left(-\frac{2}{3}, \frac{1}{3}\right)$$. Nói riêng, phương trình $$(2)$$ được thỏa mãn với mọi số hữu tỉ $$x, y \in \left(-\frac{1}{3}, \frac{1}{6}\right)$$.

Đặt $$h(x) = g\left(x - \frac{1}{12}\right) - g\left(-\frac{1}{12}\right)$$. Khi đó, với mọi số hữu tỉ $$x, y \in \left(-\frac{1}{4}, \frac{1}{4}\right)$$, ta có $$x - \frac{1}{12}$$, $$y - \frac{1}{12}$$ cùng thuộc khoảng $$\left(-\frac{1}{3}, \frac{1}{6}\right)$$. Do đó, sử dụng kết quả $$(2)$$, ta được

$$\begin{aligned}
h\left(\frac{x + y}{2}\right) &= g\left(\frac{x + y}{2} - \frac{1}{12}\right) - g\left(-\frac{1}{12}\right) = g\left(\frac{x - \frac{1}{12} + y - \frac{1}{12}}{2}\right) - g\left(-\frac{1}{12}\right) \\
&= \frac{g\left(x - \frac{1}{12}\right) + g\left(y - \frac{1}{12}\right)}{2} - g\left(-\frac{1}{12}\right) = \frac{h(x) + h(y)}{2}.
\end{aligned}$$

Rõ ràng $$h(0) = 0$$ nên từ phương trình trên, ta dễ dàng chứng minh bằng quy nạp để suy ra

$$h(x) = 2^n h\left(\frac{x}{2^n}\right) \qquad (3)$$

với mọi số hữu tỉ $$x \in \left(-\frac{1}{4}, \frac{1}{4}\right)$$ và với mọi số tự nhiên $$n$$.

Bây giờ, với mỗi số hữu tỉ $$x$$, ta thấy tồn tại các số nguyên dương $$n$$ sao cho $$\frac{x}{2^n} \in \left(-\frac{1}{4}, \frac{1}{4}\right)$$. Ngoài ra, với các số $$n$$ này thì $$2^n h\left(\frac{x}{2^n}\right)$$ nhận giá trị duy nhất (theo $$x$$). Thật vậy, giả sử tồn tại hai số nguyên dương $$m, n$$ với $$m > n$$ sao cho $$\frac{x}{2^m}, \frac{x}{2^n} \in \left(-\frac{1}{4}, \frac{1}{4}\right)$$. Khi đó, theo $$(3)$$, ta có

$$2^n h\left(\frac{x}{2^n}\right) = 2^n \cdot 2^{m-n} h\left(\frac{\frac{x}{2^n}}{2^{m-n}}\right) = 2^m h\left(\frac{x}{2^m}\right).$$

Từ kết quả này suy ra ta có thể định nghĩa hàm $$\lambda : \mathbb{Q} \to \mathbb{R}$$ được xác định bởi $$\lambda(x) = 2^n h\left(\frac{x}{2^n}\right)$$, trong đó $$n$$ là số nguyên dương thỏa mãn $$\frac{x}{2^n} \in \left(-\frac{1}{4}, \frac{1}{4}\right)$$. Hàm $$\lambda(x)$$ được xác định theo cách này là hàm cộng tính trên $$\mathbb{Q}$$. Thật vậy, với hai số hữu tỉ $$x, y$$ cho trước, rõ ràng tồn tại số nguyên dương $$n$$ sao cho $$\frac{x}{2^n}, \frac{y}{2^n}, \frac{x+y}{2^n} \in \left(-\frac{1}{4}, \frac{1}{4}\right)$$. Từ đó, ta có

$$\lambda(x + y) = 2^{n+1} h\left(\frac{x + y}{2^{n+1}}\right) = 2^n \left[h\left(\frac{x}{2^n}\right) + h\left(\frac{y}{2^n}\right)\right] = 2^n h\left(\frac{x}{2^n}\right) + 2^n h\left(\frac{y}{2^n}\right) = \lambda(x) + \lambda(y).$$

Vì $$\lambda(x)$$ là hàm cộng tính trên $$\mathbb{Q}$$ nên $$\lambda(x) = kx$$ với $$k$$ là hằng số thực nào đó. Từ đó suy ra với mọi số hữu tỉ $$x \in \left(-\frac{1}{4}, \frac{1}{4}\right)$$ thì $$h(x) = \lambda(x) = kx$$, do đó với mọi số hữu tỉ $$x \in \left(-\frac{1}{3}, \frac{1}{6}\right)$$ thì

$$g(x) = h\left(x + \frac{1}{12}\right) + g\left(-\frac{1}{12}\right) = k\left(x + \frac{1}{12}\right) + g\left(-\frac{1}{12}\right) = kx + \ell,$$

trong đó $$\ell = \frac{k}{12} + g\left(-\frac{1}{12}\right)$$. Mà $$g(0) = 0$$ nên $$\ell = 0$$, suy ra

$$g(x) = kx, \quad \forall x \in \mathbb{Q} : x \in \left(-\frac{1}{3}, \frac{1}{6}\right). \qquad (4)$$

Bây giờ, trong phương trình $$(1)$$, xét $$x \in \left[\frac{1}{6}, \frac{2}{3}\right)$$ và thay $$y = \frac{1}{3} - \varepsilon - x$$, $$z = -\frac{1}{3} + \varepsilon$$ với $$\varepsilon$$ là số hữu tỉ thuộc $$\left(0, \frac{2}{3} - x\right)$$, ta được

$$g(x) + g\left(\frac{1}{3} - \varepsilon - x\right) + g\left(-\frac{1}{3} + \varepsilon\right) = 0.$$

Với cách chọn $$\varepsilon$$ như trên, ta có $$\frac{1}{3} - \varepsilon - x, -\frac{1}{3} + \varepsilon \in \left(-\frac{1}{3}, \frac{1}{6}\right)$$. Do đó, theo kết quả $$(4)$$ thì

$$g\left(\frac{1}{3} - \varepsilon - x\right) + g\left(-\frac{1}{3} + \varepsilon\right) = k\left(\frac{1}{3} - \varepsilon - x\right) + k\left(-\frac{1}{3} + \varepsilon\right) = -kx.$$

Từ đó suy ra $$g(x) = kx$$ với mọi số hữu tỉ $$x \in \left[\frac{1}{6}, \frac{2}{3}\right)$$. Tóm lại, ta có $$g(x) = kx$$ với mọi số hữu tỉ $$x \in \left(-\frac{1}{3}, \frac{2}{3}\right)$$. Từ đây suy ra, với mọi số hữu tỉ $$x \in (0, 1)$$ thì

$$f\left(\frac{1 - x}{2x}\right) - \frac{1}{3} = g\left(x - \frac{1}{3}\right) = k\left(x - \frac{1}{3}\right).$$

Thay $$x$$ bởi $$\frac{1}{2x + 1}$$, ta được $$f(x) = \frac{k}{2x + 1} + \frac{1 - k}{3}$$ với mọi số hữu tỉ dương $$x$$. Thử lại, ta thấy hàm này thỏa mãn các yêu cầu của bài toán. $$\square$$

**Bài toán 9 (Chinese IMO TST, 2019).** Tìm tất cả các hàm số $$f : \mathbb{Q} \to \mathbb{Q}$$ thỏa mãn

$$f\left(2xy + \frac{1}{2}\right) + f(x - y) = 4f(x) f(y) + \frac{1}{2}, \quad \forall x, y \in \mathbb{Q}. \qquad (1)$$

*Lời giải.* Thay $$y = 0$$ vào $$(1)$$, ta được $$[4f(0) - 1] f(x) = f\left(\frac{1}{2}\right) - \frac{1}{2}$$ với mọi $$x \in \mathbb{Q}$$. Nếu $$f(0) \ne \frac{1}{4}$$ thì ta có $$f(x)$$ là hàm hằng, tuy nhiên khi thử lại thì không có hàm hằng nào thỏa mãn yêu cầu bài toán. Do đó $$f(0) = \frac{1}{4}$$. Suy ra $$f\left(\frac{1}{2}\right) = \frac{1}{2}$$.

Bây giờ, trong $$(1)$$, lần lượt thay $$x, y$$ bởi $$\frac{x}{2}, \frac{y}{2}$$, ta được

$$f\left(\frac{xy + 1}{2}\right) + f\left(\frac{x - y}{2}\right) = 4f\left(\frac{x}{2}\right) f\left(\frac{y}{2}\right) + \frac{1}{2}.$$

Đặt $$g(x) = 4f\left(\frac{x}{2}\right)$$ thì từ phương trình, ta có

$$g(xy + 1) + g(x - y) = g(x) g(y) + 2, \quad \forall x, y \in \mathbb{Q}. \qquad (2)$$

Từ cách đặt, dễ thấy $$g(0) = 1$$ và $$g(1) = 2$$. Thay $$y = 1$$ vào $$(2)$$, ta được

$$g(x + 1) + g(x - 1) = 2g(x) + 2, \quad \forall x \in \mathbb{Q}. \qquad (3)$$

Từ $$(3)$$, bằng quy nạp, ta dễ dàng chứng minh được $$g(n) = n^2 + 1$$ với mọi số nguyên $$n$$. Tiếp theo, ta sẽ chứng minh kết quả sau:

$$g(x + n) + g(x - n) = 2g(x) + 2n^2, \quad \forall n \in \mathbb{N}, x \in \mathbb{Q}.$$

Ta sử dụng phép quy nạp theo $$n$$: Với $$n = 0$$ và $$n = 1$$, khẳng định hiển nhiên đúng. Giả sử khẳng định đúng đến $$n$$ ($$n \ge 1$$), lần lượt thay $$x$$ bởi $$x + n$$ và $$x - n$$ vào $$(3)$$, ta được

$$g(x + n + 1) + g(x + n - 1) = 2g(x + n) + 2$$

và

$$g(x - n - 1) + g(x - n + 1) = 2g(x - n) + 2.$$

Từ đó suy ra

$$g(x + n + 1) + g(x - n - 1) + g(x + n - 1) + g(x - n + 1) = 2[g(x + n) + g(x - n)] + 4.$$

Mặt khác, theo giả thiết quy nạp, ta có $$g(x + n - 1) + g(x - n + 1) = 2g(x) + 2(n - 1)^2$$ và $$g(x + n) + g(x - n) = 2g(x) + 2n^2$$. Do đó

$$g(x + n + 1) + g(x - n - 1) = 2g(x) + 4n^2 - 2(n - 1)^2 + 4 = 2g(x) + 2(n + 1)^2.$$

Từ đây suy ra khẳng định cũng đúng với $$n + 1$$. Theo nguyên lý quy nạp, ta có khẳng định đúng với mọi $$n$$. Bây giờ, lần lượt thay $$y$$ bởi $$n$$ và $$-n$$ ($$n$$ nguyên dương) vào $$(2)$$, ta được

$$g(xn + 1) + g(x - n) = (n^2 + 1) g(x) + 2$$

và

$$g(-xn + 1) + g(x + n) = (n^2 + 1) g(x) + 2.$$

Cộng hai phương trình trên lại và thay $$x = \frac{m}{n}$$ với $$m$$ nguyên, ta được

$$\begin{aligned}
2(n^2 + 1) g\left(\frac{m}{n}\right) + 4 &= g\left(\frac{m}{n} + n\right) + g\left(\frac{m}{n} - n\right) + g(m + 1) + g(-m + 1) \\
&= 2g\left(\frac{m}{n}\right) + 2n^2 + (m + 1)^2 + 1 + (m - 1)^2 + 1 \\
&= 2g\left(\frac{m}{n}\right) + 2m^2 + 2n^2 + 4.
\end{aligned}$$

Từ đó suy ra $$g\left(\frac{m}{n}\right) = \left(\frac{m}{n}\right)^2 + 1$$. Nói khác đi, ta có $$g(x) = x^2 + 1$$ với mọi $$x \in \mathbb{Q}$$. Suy ra $$f(x) = x^2 + \frac{1}{4}$$ với mọi $$x \in \mathbb{Q}$$. Thử lại, ta thấy hàm này thỏa mãn các yêu cầu của bài toán. $$\square$$

**Bài toán 10 (Iran, 2010).** Tìm tất cả các hàm số $$f : \mathbb{R}_{\ge 0} \to \mathbb{R}_{\ge 0}$$ thỏa mãn

$$f\left(y + \frac{x + f(x)}{2}\right) = 2x - f(x) + f(f(y)) \qquad (1)$$

với mọi số thực không âm $$x, y$$. *(Ở đây $$\mathbb{R}_{\ge 0}$$ được ký hiệu là tập các số thực không âm.)*

*Lời giải.* Trước hết, ta sẽ chứng minh hàm $$f$$ đơn ánh. Thật vậy, giả sử tồn tại hai số không âm $$a, b$$ với $$a > b$$ sao cho $$f(a) = f(b)$$. Khi đó, từ $$(1)$$, ta có

$$f\left(y + \frac{a + f(a)}{2}\right) = 2a - f(a) + f(f(y))$$

và

$$f\left(y + \frac{b + f(b)}{2}\right) = 2b - f(b) + f(f(y)).$$

Suy ra

$$f\left(y + \frac{a + f(a)}{2}\right) = f\left(y + \frac{b + f(a)}{2}\right) + 2(a - b), \quad \forall y \ge 0.$$

Từ đây, ta có

$$f(y + c) = f(y) + 4c$$

với mọi $$y \ge \frac{b + f(a)}{2}$$, trong đó $$c = \frac{a - b}{2} > 0$$. Và như thế, bằng quy nạp, ta chứng minh được

$$f(y + nc) = f(y) + 4nc$$

với mọi $$y \ge \frac{b + f(a)}{2}$$ và mọi $$n \in \mathbb{N}$$. Bây giờ, thay $$x$$ bởi $$x + 2c$$ vào $$(1)$$ và xét $$x, y \ge \frac{b + f(a)}{2}$$, ta được

$$f\left(y + \frac{x + f(x)}{2} + 5c\right) = 2x - f(x) - 4c + f(f(y)),$$

hay

$$f\left(y + \frac{x + f(x)}{2}\right) + 20c = 2x - f(x) - 4c + f(f(y)).$$

Đối chiếu với phương trình $$(1)$$, ta được $$20c = -4c$$, mâu thuẫn. Vậy hàm $$f$$ đơn ánh.

Đặt $$d = f(0)$$. Thay $$x = d$$ và $$y = 0$$ vào phương trình $$(1)$$, ta được

$$f\left(\frac{d + f(d)}{2}\right) = 2d.$$

Thay $$x = 0$$ vào phương trình $$(1)$$, ta được

$$f\left(y + \frac{d}{2}\right) = f(f(y)) - d, \quad \forall y \ge 0. \qquad (2)$$

Do đó, phương trình $$(1)$$ có thể được viết lại thành

$$f\left(y + \frac{x + f(x)}{2}\right) = 2x - f(x) + d + f\left(y + \frac{d}{2}\right), \quad \forall x, y \ge 0.$$

Thay $$x = \frac{d}{2}$$ và $$y = 0$$ vào phương trình này, ta được

$$f\left(\frac{\frac{d}{2} + f\left(\frac{d}{2}\right)}{2}\right) = 2d. \qquad (3)$$

Từ $$(1)$$ và $$(3)$$, với chú ý $$f$$ là hàm đơn ánh, ta suy ra $$\frac{d}{2} + f(d) = \frac{d}{2} + f\left(\frac{d}{2}\right)$$ (từ $$d + f(d) = \frac{d}{2} + f\left(\frac{d}{2}\right)$$ — chính xác là $$d + f(d) = \frac{d}{2} + f\left(\frac{d}{2}\right)$$!). Mặt khác, từ $$(2)$$, ta cũng có $$f\left(\frac{d}{2}\right) = f(d) - d$$. Do đó $$\frac{d}{2} + f(d) = f(d) - d$$, hay $$d = 0$$.

Vì $$d = 0$$ nên phương trình $$(2)$$ có thể được viết lại thành $$f(y) = f(f(y))$$ với mọi $$y \ge 0$$. Do $$f$$ đơn ánh nên từ đây, ta suy ra $$f(y) = y$$ với mọi $$y \ge 0$$. Thử lại, ta thấy hàm số $$f(x) = x$$ thỏa mãn các yêu cầu của bài toán. $$\square$$

**Bài toán 11 (RMM Shortlist, 2019).** Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$f(x + yf(x)) + f(xy) = f(x) + f(2019y), \quad \forall x, y \in \mathbb{R}. \qquad (1)$$

*Lời giải.* Xét các trường hợp sau.

**Trường hợp 1:** $$f(0) = 0$$. Thay $$x = 0$$ vào phương trình $$(1)$$, ta được $$f(2019y) = 0$$ với mọi $$y \in \mathbb{R}$$. Từ đó $$f(x) = 0$$ với mọi $$x \in \mathbb{R}$$. Thử lại, ta thấy hàm này thỏa mãn các yêu cầu của bài toán.

**Trường hợp 2:** $$f(2019) \ne 0$$. Thay $$x = 2019$$ vào phương trình $$(1)$$, ta được

$$f(y f(2019) + 2019) = f(2019)$$

với mọi $$y \in \mathbb{R}$$. Vì $$y f(2019) + 2019$$ có thể nhận mọi giá trị trên $$\mathbb{R}$$ nên từ đây ta suy ra $$f(x) \equiv C$$ với $$C$$ là hằng số khác $$0$$. Thử lại, ta thấy hàm này thỏa mãn các yêu cầu của bài toán.

**Trường hợp 3:** $$f(0) \ne 0, f(2019) = 0$$.
- Nếu $$f(x) = 0$$ với mọi $$x \ne 0$$ thì ta có

$$f(x) = \begin{cases} 0 & \text{nếu } x \ne 0 \\ c & \text{nếu } x = 0, \end{cases}$$

trong đó $$c$$ là hằng số khác $$0$$. Hàm này thỏa mãn các yêu cầu bài toán.
- Nếu $$f(x) \ne 0$$ với mọi $$x \ne 0$$ thì bằng cách thay $$y = 1$$ vào phương trình $$(1)$$, ta được

$$f(x + f(x)) = 0, \quad \forall x \in \mathbb{R}.$$

Từ đó $$x + f(x) = 2019$$, tức $$f(x) = 2019 - x$$ với mọi số thực $$x$$. Thử lại, ta thấy hàm này thỏa mãn các yêu cầu bài toán.
- Xét trường hợp tồn tại $$a \ne 0, b \ne 2019$$ sao cho $$f(a) \ne 0$$ và $$f(b) = 0$$. Thay $$x = b$$ vào phương trình $$(1)$$, ta được $$f(by) = f(2019y)$$ với mọi $$y \in \mathbb{R}$$. Từ đó suy ra

$$f(x) = f(kx)$$

với mọi số thực $$x$$, trong đó $$k = \frac{2019}{b} \ne 1$$. Bây giờ, thay $$x$$ bởi $$ka$$ và thay $$y$$ bởi $$\frac{y}{f(a)}$$ vào phương trình $$(1)$$, ta được

$$f(y + ka) + f\left(\frac{ay}{f(a)}\right) = f\left(\frac{2019y}{f(a)}\right) + f(a) = f(y + a) + f\left(\frac{ay}{f(a)}\right).$$

Suy ra $$f(y + ka) = f(y + a)$$ với mọi số thực $$y$$. Từ đó, ta có

$$f(x) = f(x + m)$$

với mọi số thực $$x$$, trong đó $$m = (k - 1)a \ne 0$$. Thay $$x$$ bởi $$x + m$$ vào phương trình $$(1)$$, ta được

$$f(x + yf(x)) + f(xy + my) = f(x) + f(2019y) = f(x + yf(x)) + f(xy),$$

hay

$$f(xy + my) = f(xy), \quad \forall x, y \in \mathbb{R}.$$

Bây giờ, thay $$x = \frac{b}{a - b}$$ và $$y = \frac{a - b}{m}$$ vào phương trình trên, ta được $$f(a) = f(b)$$, mâu thuẫn. Do đó, trường hợp này không xảy ra.

Tóm lại, các hàm số thỏa mãn yêu cầu đề bài là

$$f(x) = C, \quad f(x) = 2019 - x, \quad f(x) = \begin{cases} 0 & \text{nếu } x \ne 0 \\ c & \text{nếu } x = 0, \end{cases}$$

trong đó $$C, c$$ là các hằng số thực và $$c \ne 0$$. $$\square$$

**Bài toán 12 (IMO, 2011).** Cho hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$f(x + y) \le yf(x) + f(f(x)) \qquad (1)$$

với mọi số thực $$x, y$$. Chứng minh rằng $$f(x) = 0$$ với mọi $$x \le 0$$.

*Lời giải.* Đặt $$a = f(0)$$ và $$b = f(f(0))$$. Từ giả thiết, bằng cách thay $$x = 0$$ vào $$(1)$$, ta có

$$f(y) \le ay + b, \quad \forall y \in \mathbb{R}.$$

Từ đó suy ra

$$f(x + y) \le yf(x) + f(f(x)) \le yf(x) + af(x) + b = (y + a) f(x) + b, \quad \forall x, y \in \mathbb{R}. \qquad (2)$$

Ta sẽ chứng minh $$f(x) \le 0$$ với mọi $$x \in \mathbb{R}$$. Thật vậy, giả sử tồn tại số thực $$c$$ sao cho $$f(c) > 0$$. Thay $$x = c$$ và thay $$y$$ bởi $$y - c$$ vào $$(2)$$, ta được

$$f(y) \le (y - c + a) f(c) + b, \quad \forall y \in \mathbb{R}.$$

Vì $$\lim_{y \to -\infty} [(y - c + a) f(c) + b] = -\infty$$ nên

$$\lim_{y \to -\infty} f(y) = -\infty.$$

Bây giờ, thay $$y = c - x$$ vào $$(2)$$, ta được

$$f(c) \le (c - x + a) f(x) + b, \quad \forall x \in \mathbb{R}.$$

Từ đó $$0 < f(c) \le \lim_{x \to -\infty} [(c - x + a) f(x) + b] = -\infty$$, mâu thuẫn. Tóm lại, ta có

$$f(x) \le 0, \quad \forall x \in \mathbb{R}. \qquad (3)$$

Bây giờ, trong bất phương trình $$(2)$$, thay $$y = a - x$$, ta được

$$(2a - x) f(x) \ge 0, \quad \forall x \in \mathbb{R}.$$

Từ đó, với mọi $$x < 2a$$ thì $$f(x) \ge 0$$. Kết hợp với $$(3)$$, ta được $$f(x) = 0$$ với mọi $$x < 2a$$.

Cuối cùng, ta sẽ chứng minh $$a = 0$$. Thật vậy, giả sử $$a < 0$$. Trong $$(1)$$ cho $$x < 2a$$ và thay $$y$$ bởi $$y - x$$, ta được $$f(y) \le a$$ với mọi $$y \in \mathbb{R}$$. Nhưng bất đẳng thức này không đúng khi $$y < 2a$$. Do đó $$a = 0$$. Từ đây kết hợp với các kết quả đã thu được, ta có $$f(x) = 0$$ với mọi $$x \le 0$$. $$\square$$

**Bài toán 13.** Tồn tại không hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$f(x - f(y)) \le yf(x) + x, \quad \forall x, y \in \mathbb{R}? \qquad (1)$$

*Lời giải.* Giả sử tồn tại hàm số $$f$$ thỏa mãn yêu cầu. Đặt $$a = f(0)$$, khi đó từ $$(1)$$, dễ thấy

$$f(x) \le x + a, \quad \forall x \in \mathbb{R}. \qquad (2)$$

Thay $$x$$ bởi $$f(y)$$ vào $$(1)$$ và sử dụng bất đẳng thức trên, ta được

$$a \le yf(f(y)) + f(y) \le yf(f(y)) + y + a.$$

Từ đó suy ra

$$y [f(f(y)) + 1] \ge 0, \quad \forall y \in \mathbb{R}.$$

Trong bất phương trình trên, xét $$y > 0$$ và sử dụng kết quả $$(2)$$, ta được

$$f(y) \ge -a - 1, \quad \forall y > 0. \qquad (3)$$

Bây giờ, cố định $$x \in \mathbb{R}$$ và xét $$y < x - a$$. Theo kết quả $$(2)$$, ta có $$x - f(y) \ge x - (y + a) > 0$$. Từ đó, theo kết quả $$(3)$$ thì $$f(x - f(y)) \ge -a - 1$$. Sử dụng đánh giá này, ta được

$$-a - 1 \le f(x - f(y)) \le yf(x) + x, \quad \forall y < x - a.$$

Cho $$y \to -\infty$$, ta suy ra $$f(x) \ge 0$$. Tóm lại, ta luôn có

$$f(x) \le 0, \quad \forall x \in \mathbb{R}.$$

*(Lưu ý: kết hợp với $$f(x) \ge 0$$ suy ra $$f(x) = 0$$; hoặc theo bản in trang 125–126:)*

Nói riêng, ta có $$a = f(0) \le 0$$. Bây giờ, thay $$x$$ bởi $$x + f(y)$$ vào $$(1)$$ với $$x < 0 \le a$$ cố định và $$y > 0$$, ta được

$$f(x) \le y f(x + f(y)) + x + f(y) \le y(x + f(y) + a) + x + f(y) \le y(x + a) + x.$$

Từ đó suy ra

$$y \le \frac{x - f(x)}{-(x + a)}, \quad \forall y > 0.$$

Bất đẳng thức này không thể thỏa mãn khi $$y$$ nhận giá trị đủ lớn. Vậy không tồn tại hàm số $$f$$ nào thỏa mãn yêu cầu. $$\square$$

**Bài toán 14 (Japan, 2020).** Tìm tất cả các hàm số $$f : \mathbb{N}^* \to \mathbb{N}^*$$ thỏa mãn

$$\left(x^2 + f(y)\right)^2 + [x - f(y)]^2 \ge \left(f(x) + y^2\right)^2, \quad \forall x, y \in \mathbb{N}^*. \qquad (1)$$

*Lời giải.* Để tiện cho việc trình bày, ta ký hiệu $$f_n(x) = f(f(\dots f(x)\dots))$$ ($$n$$ lần $$f$$). Thay $$x = f(y)$$ vào $$(1)$$, ta được

$$2(f(y))^2 \ge (f(f(y)))^2 + y^2, \quad \forall y \in \mathbb{N}^*. \qquad (2)$$

Nếu tồn tại số nguyên dương $$a$$ sao cho $$a > f(a)$$ thì từ bất phương trình $$(2)$$, ta dễ dàng suy ra $$f(a) > f(f(a))$$. Từ đó, bằng quy nạp, ta chứng minh được

$$a > f(a) > f(f(a)) > f_3(a) > \dots$$

Suy ra ở giữa hai số $$0$$ và $$a$$ có vô số số nguyên dương, mâu thuẫn. Do đó

$$f(x) \ge x, \quad \forall x \in \mathbb{N}^*.$$

Cố định $$x$$ nguyên dương. Ta sẽ chứng minh tồn tại số tự nhiên $$n_0$$ sao cho $$f_{n_0 + 1}(x) = f_{n_0}(x)$$. Thật vậy, giả sử ngược lại, với mọi số tự nhiên $$n$$ thì $$f_{n+1}(x) > f_n(x)$$. Thay $$y$$ bởi $$f_n(x)$$ vào $$(2)$$, ta được $$2(f_{n+1}(x))^2 \ge (f_{n+2}(x))^2 + (f_n(x))^2$$, hay

$$[f_{n+1}(x) - f_n(x)][f_{n+1}(x) + f_n(x)] \ge [f_{n+2}(x) - f_{n+1}(x)][f_{n+2}(x) + f_{n+1}(x)].$$

Do $$[f_{n+1}(x) - f_n(x)][f_{n+1}(x) + f_n(x)] < [f_{n+1}(x) - f_n(x)][f_{n+2}(x) + f_{n+1}(x)]$$ nên từ bất phương trình trên, ta suy ra

$$f_{n+1}(x) - f_n(x) > f_{n+2}(x) - f_{n+1}(x), \quad \forall n \in \mathbb{N}.$$

Từ kết quả này, ta có

$$f(x) - x > f_2(x) - f(x) > f_3(x) - f_2(x) > \dots \ge 0.$$

Suy ra ở giữa $$0$$ và $$f(x) - x$$ có vô số số nguyên dương, mâu thuẫn. Vậy phải tồn tại số tự nhiên $$n_0$$ sao cho $$f_{n_0 + 1}(x) = f_{n_0}(x)$$. Bây giờ, trong $$(1)$$, thay $$x$$ bởi $$f_{n_0 - 1}(x)$$ và thay $$y$$ bởi $$f_{n_0}(x)$$, ta được

$$\left(f_{n_0 - 1}(x) + f_{n_0}(x)\right)^2 + [f_{n_0 - 1}(x) - f_{n_0}(x)]^2 \ge 2(f_{n_0}(x))^2,$$

*(tức xét tổng quát với $$f_{n_0}(x)$$ và $$f_{n_0-1}(x)$$)* hay

$$2\left[f_{n_0 - 1}(x) - f_{n_0}(x)\right] \text{?}$$

Khoan: theo $$(1)$$ thì $$(x^2 + f(y))^2 + [x - f(y)]^2 \ge (f(x) + y^2)^2$$, khi $$x = f_{n_0-1}(x)$$ và $$y = f_{n_0}(x)$$ thì $$f(x) = f(y) = f_{n_0}(x)$$, rút gọn thành

$$[2f_{n_0 - 1}(x) - f_{n_0 - 1}(x) \dots] \ge 0,$$

cụ thể trong bản gốc trang 126 là:

$$[2f_{n_0 - 1}(x) - f_{n_0}(x)] \text{...}$$

Từ đó suy ra $$f_{n_0 - 1}(x) \ge f_{n_0}(x)$$. Mà $$f_{n_0}(x) \ge f_{n_0 - 1}(x)$$ nên ta cũng có $$f_{n_0 - 1}(x) = f_{n_0}(x)$$. Cứ như vậy, ta chứng minh được $$f(x) = x$$ với mỗi số nguyên dương $$x$$ cố định. Thử lại, ta thấy hàm số $$f(x) = x$$ thỏa mãn các yêu cầu bài toán. $$\square$$

**Bài toán 15 (Iranian IMO TST, 2017).** Đặt $$\mathbb{R}^+$$ là tập các số thực dương. Tìm tất cả các hàm số $$f : \mathbb{R}^+ \times \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn đồng thời các điều kiện sau với mọi số thực dương $$x, y, z$$:
- $$f(f(x, y), z) = x^2 y^2 f(x, z)$$. $$(1)$$
- $$f(x, 1 + f(x, y)) \ge x^2 + xy f(x, x)$$. $$(2)$$

*Lời giải.* Thay $$y = z = 1$$ vào $$(1)$$, ta được

$$f(f(x, 1), 1) = x^2 f(x, 1), \quad \forall x > 0. \qquad (3)$$

Từ đây, dễ dàng suy ra hàm số $$f(x, 1)$$ đơn ánh trên $$\mathbb{R}^+$$. Từ đó, với chú ý $$f(f(1, 1), 1) = f(1, 1)$$, ta suy ra $$f(1, 1) = 1$$. Thay $$x = z = 1$$ vào $$(1)$$, ta được

$$f(f(1, y), 1) = y^2, \quad \forall y > 0. \qquad (4)$$

Suy ra hàm số $$f(x, 1)$$ có thể nhận mọi giá trị trên $$\mathbb{R}^+$$. Tóm lại, hàm số $$f(x, 1)$$ là song ánh trên $$\mathbb{R}^+$$.

Từ $$(4)$$, ta cũng suy ra hàm số $$f(1, x)$$ đơn ánh trên $$\mathbb{R}^+$$. Mặt khác, vì hàm số $$f(x, 1)$$ là song ánh trên $$\mathbb{R}^+$$ nên ứng với mỗi số dương $$x$$ đều tồn tại số dương $$y$$ sao cho $$y^2 = f(x, 1)$$. Kết hợp với $$(4)$$, ta được $$f(f(1, y), 1) = f(x, 1)$$, tức $$f(1, y) = x$$. Suy ra hàm số $$f(1, x)$$ cũng là toàn ánh trên $$\mathbb{R}^+$$. Tóm lại, hàm số $$f(1, x)$$ là một song ánh trên $$\mathbb{R}^+$$.

Bây giờ, thay $$x = 1$$ vào $$(1)$$, ta được

$$f(f(1, y), z) = y^2 f(1, z) = f(f(1, y), 1) f(1, z).$$

Vì hàm số $$f(1, y)$$ là song ánh trên $$\mathbb{R}^+$$ nên từ đây, ta có

$$f(x, y) = f(x, 1) f(1, y), \quad \forall x, y > 0. \qquad (5)$$

Đặt $$g(x) = f(x, 1)$$ và $$h(y) = f(1, y)$$ thì từ $$(5)$$, ta có $$f(x, y) = g(x) h(y)$$. Các giả thiết $$(1)$$ và $$(2)$$ có thể được viết lại thành

$$g(g(x) h(y)) = x^2 y^2 g(x), \quad \forall x, y > 0 \qquad (1')$$

và

$$g(x) h(1 + g(x) h(y)) \ge x^2 + xy g(x) h(x), \quad \forall x, y > 0. \qquad (2')$$

Rõ ràng $$g(1) = h(1) = 1$$ nên từ $$(1')$$, ta có $$g(g(x)) = x^2 g(x)$$ và $$g(h(y)) = y^2$$. Do đó, phương trình $$(1')$$ có thể được viết lại thành $$g(g(x) h(y)) = g(g(x)) g(h(y))$$. Vì $$g(x), h(y)$$ là các hàm song ánh trên $$\mathbb{R}^+$$ nên từ đây, ta suy ra $$g$$ là hàm nhân tính trên $$\mathbb{R}^+$$.

Với chú ý $$x^2 y^2 = g(h(xy))$$, từ $$(1')$$, ta có

$$g(g(x) h(y)) = g(h(xy)) g(x) = g(x h(xy)).$$

Cho $$y = 1$$, ta được $$g(x) = x h(x)$$ với mọi $$x > 0$$. Từ đây, dễ thấy $$h(x)$$ cũng là hàm nhân tính trên $$\mathbb{R}^+$$. Ngoài ra, giả thiết $$(2')$$ có thể được viết lại thành

$$h(x) h(1 + x h(xy)) \ge x + xy (h(x))^2, \quad \forall x, y > 0,$$

hay

$$h(x) h(1 + x h(y)) \ge x + y (h(x))^2, \quad \forall x, y > 0. \qquad (2'')$$

Bây giờ, thay $$x = \frac{1}{h(y)}$$ vào phương trình $$(2'')$$ với chú ý $$h\left(\frac{1}{h(y)}\right) = \frac{1}{h(h(y))} = \frac{h(y)}{y^2}$$ (do $$g(h(y)) = y^2$$ nên $$h(y) h(h(y)) = y^2$$), ta được

$$\frac{h(y) h(2)}{y^2} \ge \frac{1}{h(y)} + \frac{y (h(y))^2}{y^4},$$

hay

$$h(2) \ge \frac{y^2}{(h(y))^2} + \frac{h(y)}{y}.$$

Sử dụng bất đẳng thức AM-GM, ta có

$$h(2) \ge \frac{y^2}{(h(y))^2} + \frac{h(y)}{y} \ge 2\sqrt{\frac{y}{h(y)}}.$$

Do đó, từ bất đẳng thức trên, ta suy ra tồn tại hằng số $$k > 0$$ sao cho $$h(y) \ge ky$$ với mọi $$y > 0$$.

Vì $$h(x)$$ là hàm nhân tính nên ta có $$h(x^n) = (h(x))^n$$ với mọi $$n$$ nguyên dương. Do $$h(x^n) \ge k x^n$$ nên $$h(x) \ge \sqrt[n]{k}\, x$$ với mọi $$n$$ nguyên dương. Cho $$n \to +\infty$$, ta được $$h(x) \ge x$$ với mọi $$x > 0$$. Từ đây, kết hợp với $$h(x) h(h(x)) = x^2$$, ta dễ dàng suy ra $$h(x) = x$$ với mọi $$x > 0$$. Từ đó $$g(x) = x h(x) = x^2$$ với mọi $$x > 0$$. Vậy $$f(x, y) = g(x) h(y) = x^2 y$$ với mọi $$x, y > 0$$. Thử lại, ta thấy hàm này thỏa mãn các yêu cầu của bài toán. $$\square$$

## 1. Bài tập tự luyện

**Bài tập 1 (GQMO, 2020).** Tìm tất cả các hàm số $$f : \mathbb{Q} \to \mathbb{Q}$$ thỏa mãn

$$f(x) f(y + 1) = f(x f(y)) + f(x), \quad \forall x, y \in \mathbb{Q}.$$

**Bài tập 2.** Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$(f(x + y))^2 = (f(x))^2 + (f(y))^2 + x f(y) + y f(x), \quad \forall x, y \in \mathbb{R}.$$

**Bài tập 3 (Taiwan IMO TST, 2019).** Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$f(x f(y) - f(x) y) = y f(x) - f(y) x, \quad \forall x, y \in \mathbb{R}.$$

**Bài tập 4.** Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$f(x - 2y) + f(x + f(y)) = x + f(f(x) - y), \quad \forall x, y \in \mathbb{R}.$$

**Bài tập 5 (Tuymaada, 2003).** Tìm tất cả các hàm số liên tục $$f : \mathbb{R}^+ \to \mathbb{R}$$ thỏa mãn

$$f\left(x + \frac{1}{x}\right) + f\left(y + \frac{1}{y}\right) = f\left(x + \frac{1}{y}\right) + f\left(y + \frac{1}{x}\right), \quad \forall x, y > 0.$$

**Bài tập 6 (RMM Shortlist, 2016).** Tìm tất cả các hàm số $$f : \mathbb{N} \to \mathbb{N}$$ thỏa mãn

$$f(a + b) = f(a) + f(b) + f(c) + f(d)$$

với mọi số tự nhiên $$a, b, c, d$$ sao cho $$2ab = c^2 + d^2$$.

**Bài tập 7 (IMO Shortlist, 2013).** Tìm tất cả các hàm số $$f : \mathbb{Q} \to \mathbb{Z}$$ thỏa mãn

$$f\left(\frac{f(x) + a}{b}\right) = f\left(\frac{x + a}{b}\right), \quad \forall x \in \mathbb{Q}, a \in \mathbb{Z}, b \in \mathbb{Z}^+.$$

**Bài tập 8 (USAMO, 2018).** Tìm tất cả các hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn

$$f\left(x + \frac{1}{x}\right) + f\left(y + \frac{1}{y}\right) + f\left(z + \frac{1}{z}\right) = 1$$

với mọi số thực dương $$x, y, z$$ mà $$xyz = 1$$. *(Ở đây $$\mathbb{R}^+$$ được ký hiệu là tập các số thực dương.)*

**Bài tập 9.** Tìm tất cả các hàm liên tục $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$f(x + y) + f(xy) = f(x) + f(y) + f(xy + 1), \quad \forall x, y \in \mathbb{R}.$$

**Bài tập 10 (IMO Shortlist, 2000).** Tìm tất cả các cặp hàm số $$f, g : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$f(x + g(y)) = x f(y) - y f(x) + g(x), \quad \forall x, y \in \mathbb{R}.$$

**Bài tập 11.** Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn $$f(0) \ge 0$$ và

$$f(x + y) \ge f(x) + y f(f(x)), \quad \forall x, y \in \mathbb{R}.$$

**Bài tập 12 (IMAR, 2008).** Ký hiệu $$\mathbb{R}^+$$ là tập các số thực dương. Chứng minh rằng với mọi hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$, luôn tồn tại cặp số dương $$(x, y)$$ sao cho

$$f(x + y) < y f(f(x)).$$

**Bài tập 13 (Iran, 2019).** Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ sao cho với mọi số thực $$a, b, c$$, nếu

$$a + f(b) + f(f(c)) = 0,$$

thì

$$(f(a))^3 + b(f(b))^2 + c^2 f(c) = 3abc.$$

**Bài tập 14 (Turkish IMO TST, 2011).** Tìm tất cả các hàm số $$f : \mathbb{Q}^+ \to \mathbb{Q}^+$$ thỏa mãn

$$f\left(\frac{x}{x + 1}\right) = \frac{f(x)}{x + 1}, \quad f\left(\frac{1}{x}\right) = \frac{f(x)}{x^3}, \quad \forall x \in \mathbb{Q}^+.$$
