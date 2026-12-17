---
layout: epsilon_article
issue_slug: "so-14"
slug: "08-phuong-phap-them-bien-trong-giai-phuong-trinh-ham"
section: "Toán học & Olympic"
title: "Phương pháp thêm biến trong giải phương trình hàm"
author: "Võ Quốc Bá Cẩn"
pages: "66–78"
year: 2018
lang: vi
permalink: /epsilon/so-14/phuong-phap-them-bien-trong-giai-phuong-trinh-ham/
---

*Võ Quốc Bá Cẩn*  
*(Archimedes Academy)*

## Giới thiệu

Đôi khi, trong quá trình xử lý các bài toán phương trình hàm, ta có thể thêm một vài biến phụ vào để phép thế trở nên linh hoạt hơn, từ đó phát hiện được nhiều tính chất thú vị của hàm giúp ích cho việc giải toán. Bài viết này, chúng tôi xin giới thiệu cùng bạn đọc một số bài toán được xử lý bằng phương pháp này.

**Bài toán 1.** Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn
$$f\left(y + f(x)\right) = f(x)f(y) + f\left(f(x)\right) + f(y) - xy,\qquad \forall x, y \in \mathbb{R}.$$

*Lời giải.* Thay $$y$$ bởi $$y + f(z)$$ vào phương trình hàm đã cho và khai triển vế phải, ta được
$$\begin{aligned}
f\left(y + f(x) + f(z)\right) &= \left(f(x) + 1\right) f\left(y + f(z)\right) + f\left(f(x)\right) - x\left(y + f(z)\right) \\
&= \left(f(x) + 1\right)\left[\left(f(z) + 1\right)f(y) + f\left(f(z)\right) - yz\right] + f\left(f(x)\right) - xy - x f(z) \\
&= A + f(x) f\left(f(z)\right) - yz f(x) - x f(z),
\end{aligned}$$
trong đó $$A = \left(f(x) + 1\right)\left(f(z) + 1\right)f(y) + f\left(f(x)\right) + f\left(f(z)\right) - y(x + z)$$. Đảo vị trí của $$x$$ và $$z$$ trong phương trình trên với chú ý giá trị của các biểu thức $$f\left(y + f(x) + f(z)\right)$$ và $$A$$ vẫn không đổi, ta được
$$f(x) f\left(f(z)\right) - yz f(x) - x f(z) = f(z) f\left(f(x)\right) - yx f(z) - z f(x).$$
Xem hai vế ở phương trình là hai đa thức ẩn $$y$$. Hai đa thức này có giá trị bằng nhau với mọi $$y$$ nên đồng nhất với nhau, từ đó ta có
$$z f(x) = x f(z),\qquad \forall x, z \in \mathbb{R}.$$
Suy ra $$f(x) = kx$$ ($$k$$ là hằng số thực nào đó) với mọi $$x \in \mathbb{R}$$. Tiếp theo, ta sẽ tìm giá trị của $$k$$. Thay $$f(x) = kx$$ trở lại phương trình hàm đã cho, ta được
$$k(y + kx) = k^2 xy + k^2 x + ky - xy,\qquad \forall x, y \in \mathbb{R},$$
hay
$$xy(k^2 - 1) = 0,\qquad \forall x, y \in \mathbb{R}.$$
Do đó $$k = \pm 1$$. Vậy có hai hàm số thỏa mãn yêu cầu là $$f(x) = x$$ và $$f(x) = -x$$.

**Bài toán 2 (IMO Shortlist, 2007).** Tìm tất cả các hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn
$$f\left(x + f(y)\right) = f(x + y) + f(y),\qquad \forall x, y > 0.$$

*Lời giải.* Thay $$y$$ bởi $$y + f(z)$$ vào phương trình đã cho rồi khai triển hai vế, ta được
$$\begin{aligned}
f\left(x + f\left(y + f(z)\right)\right) &= f\left(x + y + f(z)\right) + f\left(y + f(z)\right) \\
&= f(x + y + z) + f(y + z) + 2f(z).
\end{aligned}$$
Mặt khác, ta lại có
$$\begin{aligned}
f\left(x + f\left(y + f(z)\right)\right) &= f\left(x + f(y + z) + f(z)\right) \\
&= f\left(x + z + f(y + z)\right) + f(z) \\
&= f(x + y + 2z) + f(y + z) + f(z).
\end{aligned}$$
Đối chiếu hai phép khai triển trên, ta được
$$f(x + y + 2z) = f(x + y + z) + f(z),\qquad \forall x, y, z > 0.$$
Một cách tương đương, ta có
$$f(x + y) = f(x) + f(y),\qquad \forall x > y > 0.$$
Từ đây, với mọi $$x, y > 0$$ và $$z > x + y$$, ta đều có
$$f(z + x + y) = f(z) + f(x + y),$$
và
$$f(z + x + y) = f\left((z + x) + y\right) = f(z + x) + f(y) = f(z) + f(x) + f(y).$$
Do đó
$$f(x + y) = f(x) + f(y),\qquad \forall x, y > 0.$$
Như thế, $$f$$ là hàm cộng tính từ $$\mathbb{R}^+$$ vào $$\mathbb{R}^+$$. Suy ra $$f(x) = kx$$ ($$k$$ là hằng số dương nào đó) với mọi $$x > 0$$. Thay trở lại phương trình đã cho, ta được
$$k(x + ky) = k(x + y) + ky,\qquad \forall x, y > 0,$$
hay
$$k(k - 2)y = 0,\qquad \forall y > 0.$$
Do đó $$k = 2$$. Vậy có duy nhất một hàm số thỏa mãn yêu cầu là $$f(x) = 2x$$.

**Bài toán 3 (IMO Shortlist, 2011).** Tìm tất cả các cặp hàm số $$f, g : \mathbb{R} \to \mathbb{R}$$ thỏa mãn
$$g\left(f(x + y)\right) = f(x) + (2x + y)g(y),\qquad \forall x, y \in \mathbb{R}.$$

*Lời giải.* Đặt $$f(0) = b$$ và $$g(0) = a$$. Từ phương trình hàm đã cho, dễ thấy
$$g\left(f(x)\right) = f(x) + 2ax,\qquad \forall x \in \mathbb{R}$$
và
$$g\left(f(y)\right) = b + y g(y),\qquad \forall y \in \mathbb{R}.$$
Từ đó suy ra
$$f(x) = x g(x) + b - 2ax,\qquad \forall x \in \mathbb{R}.$$
Bây giờ, thay $$x$$ bởi $$x + z$$ vào phương trình hàm đã cho, ta được
$$\begin{aligned}
g\left(f(x + y + z)\right) &= f(x + z) + (2x + 2z + y)g(y) \\
&= (x + z)g(x + z) + b - 2a(x + z) + (2x + 2z + y)g(y).
\end{aligned}$$
Thay $$y$$ bởi $$y + z$$ vào phương trình hàm đã cho, ta cũng có
$$\begin{aligned}
g\left(f(x + y + z)\right) &= f(x) + (2x + y + z)g(y + z) \\
&= x g(x) + b - 2ax + (2x + y + z)g(y + z).
\end{aligned}$$
Đối chiếu hai kết quả trên, ta được
$$x g(x) + b - 2ax + (2x + y + z)g(y + z) = (x + z)g(x + z) + b - 2a(x + z) + (2x + 2z + y)g(y).$$
Trong phương trình này, cho $$x = y$$ và rút gọn thành
$$x g(x + z) = (x + z)g(x) - az,\qquad \forall x, z \in \mathbb{R}.$$
Trong phương trình này, thay $$x = 1$$ và $$z = x - 1$$, ta được
$$g(x) = x g(1) - a(x - 1) = kx + a,\qquad \forall x \in \mathbb{R},$$
trong đó $$k = g(1) - a$$. Suy ra $$f(x) = x g(x) + b - 2ax = kx^2 - ax + b$$ với mọi $$x \in \mathbb{R}$$. Thay trở lại phương trình đã cho, ta được
$$k\left(k(x + y)^2 - a(x + y) + b\right) + a = kx^2 - ax + b + (2x + y)(ky + a),\qquad \forall x, y \in \mathbb{R}.$$
So sánh hệ số của $$x^2$$ ở hai vế, ta được $$k^2 = k$$. Suy ra $$k = 0$$ hoặc $$k = 1$$.

- Với $$k = 0$$, ta có $$a = -ax + b + (2x + y)a$$ với mọi $$x, y \in \mathbb{R}$$. So sánh hệ số của $$y$$ ở hai vế, ta được $$a = 0$$. Từ đó ta cũng có $$b = 0$$. Vậy trong trường hợp này, ta có $$f(x) \equiv 0$$ và $$g(x) \equiv 0$$. Thử lại thỏa mãn.
- Với $$k = 1$$, ta có
$$(x + y)^2 - a(x + y) + b + a = x^2 - ax + b + (2x + y)(y + a),\qquad \forall x, y \in \mathbb{R},$$
hay
$$-ay + a = 2ax + ay,\qquad \forall x, y \in \mathbb{R}.$$
So sánh hệ số của $$x$$ và $$y$$ ở hai vế, ta được $$a = 0$$, và thử lại vào phương trình đầu cho $$b = 0$$. Vậy trong trường hợp này, ta có $$f(x) = x^2$$ và $$g(x) = x$$. Thử lại thỏa mãn.

Tóm lại, có hai cặp hàm số $$\left(f(x), g(x)\right)$$ thỏa mãn yêu cầu đề bài là $$(0, 0)$$ và $$(x^2, x)$$.

**Bài toán 4.** Tìm tất cả các hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn
$$f\left(\frac{x}{x - y}\right) = f\left(x f(x)\right) - f\left(x f(y)\right),\qquad \forall x > y > 0.$$

*Lời giải.* Nếu có $$a > b > 0$$ sao cho $$f(a) = f(b)$$ thì ta có
$$f\left(\frac{a}{a - b}\right) = f\left(a f(a)\right) - f\left(a f(b)\right) = 0,$$
mâu thuẫn. Do đó $$f$$ đơn ánh. Từ giả thiết, ta suy ra
$$f\left(\frac{x}{x - y}\right) + f\left(x f(y)\right) = f\left(\frac{x}{x - z}\right) + f\left(x f(z)\right) = f\left(x f(x)\right)$$
với mọi $$x > \max\{y, z\} > 0$$. Không mất tính tổng quát, ta chỉ cần xét $$y \ge z > 0$$. Trong phương trình trên, chọn $$x = z + \frac{1}{f(y)}$$ thì ta có $$x f(y) = \frac{x}{x - z}$$. Suy ra
$$f\left(\frac{x}{x - y}\right) = f\left(x f(z)\right).$$
Do $$f$$ đơn ánh nên ta có $$\frac{x}{x - y} = x f(z)$$, hay $$x = y + \frac{1}{f(z)}$$. Từ đó suy ra
$$z + \frac{1}{f(y)} = y + \frac{1}{f(z)},\qquad \forall z \ge y > 0.$$
Như thế, ta có $$f(x) = \frac{1}{x + c}$$ ($$c$$ là hằng số thực nào đó) với mọi $$x > 0$$. Vì $$f(x) > 0$$ với mọi $$x > 0$$ nên $$c \ge 0$$. Thay trở lại phương trình hàm ban đầu, ta được
$$\frac{x - y}{x + c(x - y)} = \frac{x + c}{x + c(x + c)} - \frac{y + c}{x + c(y + c)},\qquad \forall x > y > 0.$$
Cho $$x = y + 1$$, ta được
$$\frac{1}{y + 1 + c} = \frac{y + 1 + c}{y + 1 + c(y + 1 + c)} - \frac{y + c}{y + 1 + c(y + c)},\qquad \forall y > 0.$$
Trong phương trình trên, cho $$y \to 0^+$$, ta được
$$\frac{1}{1 + c} = \frac{1 + c}{1 + c + c^2} - \frac{c}{1 + c^2}.$$
Giải phương trình này, ta được $$c = 0$$. Từ đó suy ra $$f(x) = \frac{1}{x}$$ với mọi $$x > 0$$. Thử lại ta thấy thỏa mãn. Vậy có duy nhất một hàm số thỏa mãn yêu cầu là $$f(x) = \frac{1}{x}$$.

**Bài toán 5 (IMC, 1999).** Tìm tất cả các hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn
$$f(x + y) = f(x) f\left(y f(x)\right),\qquad \forall x, y > 0.$$

*Lời giải.* Thay $$y$$ bởi $$y + z$$ vào phương trình đã cho, ta được
$$f(x + y + z) = f(x) f\left((y + z)f(x)\right),\qquad \forall x, y, z > 0.$$
Thay $$x$$ bởi $$x + z$$ vào phương trình đã cho, ta được
$$f(x + y + z) = f(x + z) f\left(y f(x + z)\right),\qquad \forall x, y, z > 0.$$
Từ hai kết quả trên, ta suy ra
$$f(x + z) f\left(y f(x + z)\right) = f(x) f\left((y + z)f(x)\right),\qquad \forall x, y, z > 0.$$
Giả sử tồn tại $$x_0, z_0 > 0$$ sao cho $$f(x_0 + z_0) > f(x_0)$$. Trong phương trình trên, ta thay $$x = x_0$$, $$z = z_0$$ và $$y = \frac{z_0 f(x_0)}{f(x_0 + z_0) - f(x_0)}$$ thì có $$y f(x_0 + z_0) = (y + z_0)f(x_0)$$. Suy ra $$f(x_0 + z_0) = f(x_0)$$, mâu thuẫn. Do đó $$f(x + z) \le f(x)$$ với mọi $$x, z > 0$$, tức $$f$$ không tăng. Xét các trường hợp sau:

- **Trường hợp 1:** $$f$$ giảm ngặt. Thay $$y$$ bởi $$\frac{y}{f(x)}$$ vào phương trình đã cho, ta được
$$f\left(x + \frac{y}{f(x)}\right) = f(x) f(y),\qquad \forall x, y > 0.$$
Đảo vị trí của $$x$$ và $$y$$ trong phương trình trên với chú ý $$f$$ giảm ngặt, ta được
$$x + \frac{y}{f(x)} = y + \frac{x}{f(y)},\qquad \forall x, y > 0.$$
Thay $$y = 1$$ vào phương trình trên, ta được $$x + \frac{1}{f(x)} = 1 + \frac{x}{f(1)}$$, hay $$f(x) = \frac{1}{kx + 1}$$ với mọi $$x > 0$$, trong đó $$k = \frac{1}{f(1)} - 1$$. Do $$f$$ giảm ngặt từ $$\mathbb{R}^+$$ vào $$\mathbb{R}^+$$ nên dễ thấy $$k > 0$$. Thử lại, ta thấy hàm số $$f(x) = \frac{1}{kx + 1}$$ thỏa mãn các yêu cầu của bài toán.

- **Trường hợp 2:** Tồn tại $$0 < a < b$$ sao cho $$f(a) = f(b)$$. Lần lượt thay $$x = a$$ và $$x = b$$ vào phương trình đã cho, ta được
$$f(y + a) = f(a) f\left(y f(a)\right) = f(b) f\left(y f(b)\right) = f(y + b),\qquad \forall y > 0.$$
Từ đó suy ra $$f(y) = f(y + b - a)$$ với mọi $$y > a$$. Do $$f$$ không tăng nên từ đây ta suy ra $$f(x) = C$$ ($$C$$ là hằng số dương nào đó) với mọi $$x > a$$. Bây giờ, trong phương trình hàm đã cho, ta cố định $$x$$ và cho $$y > \max\left\{a, \frac{a}{f(x)}\right\}$$ thì có
$$C = f(x + y) = f(x) f\left(y f(x)\right) = C f(x),$$
suy ra $$f(x) = 1$$ với mọi $$x > 0$$. Hàm này thỏa mãn các yêu cầu của bài toán.

Tóm lại, các hàm số thỏa mãn yêu cầu có dạng $$f(x) = \frac{1}{kx + 1}$$ với $$k \ge 0$$ là hằng số nào đó.

**Bài toán 6 (Germany TST, 2007).** Tìm tất cả các hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn
$$f\left(\frac{f(x)}{y f(x) + 1}\right) = \frac{x}{x f(y) + 1},\qquad \forall x, y > 0.$$

*Lời giải.* Từ giả thiết, dễ thấy $$f$$ là một đơn ánh. Thay $$x$$ bởi $$\frac{f(x)}{z f(x) + 1}$$ vào phương trình đã cho rồi khai triển hai vế, ta được
$$f\left(\frac{\frac{x}{x f(z) + 1}}{y \frac{x}{x f(z) + 1} + 1}\right) = \frac{\frac{f(x)}{z f(x) + 1}}{\frac{f(x)}{z f(x) + 1} f(y) + 1},$$
hay
$$f\left(\frac{x}{xy + x f(z) + 1}\right) = \frac{f(x)}{f(x)f(y) + z f(x) + 1},\qquad \forall x, y, z > 0.$$
Thay $$y$$ bởi $$f(y)$$ vào phương trình trên, ta được
$$f\left(\frac{x}{x\left[f(y) + f(z)\right] + 1}\right) = \frac{f(x)}{f(x)\left[f\left(f(y)\right) + z\right] + 1},\qquad \forall x, y, z > 0. \qquad (1)$$
Đảo vị trí của $$y$$ và $$z$$ trong phương trình trên với chú ý giá trị của biểu thức $$f\left(\frac{x}{x[f(y) + f(z)] + 1}\right)$$ vẫn không đổi, ta được
$$f\left(f(y)\right) + z = f\left(f(z)\right) + y,\qquad \forall y, z > 0.$$
Từ đó suy ra $$f\left(f(x)\right) = x + c$$ ($$c$$ là một hằng số thực nào đó) với mọi $$x > 0$$. Từ đó, phương trình $$(1)$$ có thể được viết lại thành
$$f\left(\frac{x}{x\left[f(y) + f(z)\right] + 1}\right) = \frac{f(x)}{f(x)(y + z + c) + 1} = \frac{f(x)}{f(x) f\left(f(y + z)\right) + 1}.$$
Thay $$x$$ bởi $$f(x)$$ và $$y$$ bởi $$f(y + z)$$ vào phương trình đã cho, ta được
$$f\left(\frac{x + c}{(x + c)f(y + z) + 1}\right) = \frac{f(x)}{f(x) f\left(f(y + z)\right) + 1},\qquad \forall x, y, z > 0.$$
Kết hợp với kết quả trên, ta được
$$f\left(\frac{x}{x\left[f(y) + f(z)\right] + 1}\right) = f\left(\frac{x + c}{(x + c)f(y + z) + 1}\right),\qquad \forall x, y, z > 0.$$
Do $$f$$ đơn ánh nên ta có
$$\frac{x}{x\left[f(y) + f(z)\right] + 1} = \frac{x + c}{(x + c)f(y + z) + 1},\qquad \forall x, y, z > 0,$$
hay
$$x\left[(x + c)f(y + z) + 1\right] = (x + c)\left(x\left[f(y) + f(z)\right] + 1\right),\qquad \forall x, y, z > 0.$$
Xem hai vế của phương trình trên là các đa thức ẩn $$x$$. Hai đa thức này có giá trị bằng nhau với mọi $$x > 0$$ nên đồng nhất với nhau, từ đó bằng cách so sánh hệ số của $$x^2$$ ở hai vế, ta suy ra
$$f(y + z) = f(y) + f(z),\qquad \forall y, z > 0.$$
Kết quả này chứng tỏ $$f$$ là hàm cộng tính từ $$\mathbb{R}^+$$ vào $$\mathbb{R}^+$$. Suy ra $$f(x) = kx$$ ($$k$$ là hằng số dương nào đó). Thay trở lại phương trình đã cho, ta được
$$\frac{k^2 x}{kxy + 1} = \frac{x}{kxy + 1},\qquad \forall x, y > 0.$$
Do đó $$k = 1$$. Vậy có duy nhất một hàm số thỏa mãn yêu cầu là $$f(x) = x$$.

**Bài toán 7.** Tìm tất cả các hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn
$$f\left(x f(x) + f(y)\right) = y + f^2(x),\qquad \forall x, y > 0.$$

*Lời giải.* Từ giả thiết, dễ thấy $$f$$ đơn ánh. Đặt $$f(1) = a$$, ta có
$$f\left(f(y) + a\right) = y + a^2,\qquad \forall y > 0. \qquad (1)$$
Suy ra hàm $$f$$ có thể nhận mọi giá trị trên $$(a^2, +\infty)$$. Thay $$y$$ bởi $$f^2(y)$$ vào phương trình hàm đã cho, ta được
$$f\left(x f(x) + f\left(f^2(y)\right)\right) = f^2(y) + f^2(x),\qquad \forall x, y > 0.$$
Đảo vị trí của $$x$$ và $$y$$ trong phương trình trên với chú ý $$f$$ đơn ánh, ta được
$$x f(x) + f\left(f^2(y)\right) = y f(y) + f\left(f^2(x)\right),\qquad \forall x, y > 0.$$
Từ đó suy ra $$x f(x) = f\left(f^2(x)\right) + c$$ ($$c$$ là một hằng số thực nào đó) với mọi $$x > 0$$. Từ đây, kết hợp với $$(1)$$ và giả thiết, ta có
$$\begin{aligned}
f\left(y + f^2(x) + a\right) &= f\left(f\left(x f(x) + f(y)\right) + a\right) \\
&= x f(x) + f(y) + a^2 \\
&= f\left(f^2(x)\right) + f(y) + a^2 + c.
\end{aligned}$$
Do $$f(x)$$ có thể nhận mọi giá trị trên $$(a^2, +\infty)$$ nên ta có
$$f(x + y + a) = f(x) + f(y) + a^2 + c,\qquad \forall x > a^4,\; y > 0.$$
Từ đây, với mọi $$x, y > 0$$ và với mọi $$z > a^4$$, ta có
$$\begin{aligned}
f(z + x + y + 2a) &= f\left((z + x + a) + y + a\right) \\
&= f(z + x + a) + f(y) + a^2 + c \\
&= f(z) + f(x) + f(y) + 2(a^2 + c)
\end{aligned}$$
và
$$\begin{aligned}
f(z + x + y + 2a) &= f\left(z + (x + y + a) + a\right) \\
&= f(z) + f(x + y + a) + a^2 + c.
\end{aligned}$$
Kết hợp hai kết quả trên lại, ta được
$$f(x + y + a) = f(x) + f(y) + a^2 + c,\qquad \forall x, y > 0.$$
Trong phương trình trên, ta lần lượt thay $$x, y$$ bởi $$\frac{x + y}{2}, \frac{x + y}{2}$$ thì có
$$f(x + y + a) = 2f\left(\frac{x + y}{2}\right) + a^2 + c,\qquad \forall x, y > 0.$$
Từ đó suy ra
$$2f\left(\frac{x + y}{2}\right) = f(x) + f(y),\qquad \forall x, y > 0.$$
Với mọi $$x, y, z > 0$$, ta có
$$4f\left(\frac{x + y + z}{2}\right) = 2\left[f(z + x) + f(y)\right] = f(2z) + f(2x) + 2f(y).$$
Đảo vị trí của $$x$$ và $$y$$ trong phương trình trên, ta được
$$f(2x) + 2f(y) = f(2y) + 2f(x),\qquad \forall x, y > 0.$$
Từ đó suy ra $$f(2x) = 2f(x) + m$$ ($$m$$ là hằng số thực nào đó) với mọi $$x > 0$$. Đặt $$g(x) = f(x) + m$$ thì ta có $$g(2x) = 2g(x)$$ và
$$g(x + y) = 2g\left(\frac{x + y}{2}\right) = 2f\left(\frac{x + y}{2}\right) + 2m = g(x) + g(y),\qquad \forall x, y > 0.$$
Từ phương trình trên, bằng quy nạp ta chứng minh được $$g(nx) = n g(x)$$ với mọi $$n \in \mathbb{Z}^+$$ và với mọi $$x > 0$$. Do $$g(nx) = f(nx) + m > m$$ nên ta có
$$g(x) > \frac{m}{n},\qquad \forall x > 0,\; n \in \mathbb{Z}^+.$$
Cho $$n \to +\infty$$, ta được $$g(x) \ge 0$$ với mọi $$x > 0$$. Từ đó, ta suy ra $$g$$ là hàm cộng tính từ $$\mathbb{R}^+$$ vào $$\mathbb{R}_{\ge 0}$$. Theo tính chất của hàm cộng tính, ta có $$g(x) = kx$$ ($$k$$ là hằng số không âm nào đó) với mọi $$x > 0$$. Suy ra $$f(x) = kx - m$$ với mọi $$x > 0$$. Thay kết quả này trở lại phương trình đã cho, ta được
$$k(kx^2 - mx + ky - m) - m = y + (kx - m)^2,\qquad \forall x, y > 0.$$
So sánh hệ số của $$y$$ ở hai vế, ta được $$k^2 = 1$$, hay $$k = 1$$ (do $$k \ge 0$$). Từ đó, ta có
$$x^2 - mx - 2m = (x - m)^2,\qquad \forall x > 0.$$
So sánh hệ số của $$x$$ ở hai vế, ta được $$m = 0$$. Như vậy, ta có $$f(x) = x$$ với mọi $$x > 0$$. Thử lại, ta thấy thỏa mãn. Vậy có duy nhất một hàm số thỏa mãn yêu cầu là $$f(x) = x$$.

**Bài toán 8.** Tìm tất cả các hàm số $$f : \mathbb{Z}^+ \to \mathbb{Z}^+$$ thỏa mãn
$$f(a + b) = f(a) + f(b) + f(c) + f(d)$$
với mọi $$a, b, c, d$$ nguyên dương sao cho $$c^2 + d^2 = 2ab$$.

Ý tưởng chính cho lời giải bài toán trên là tìm các số nguyên dương $$a, b, c, d, e, g$$ (trong đó $$\{c, d\} \neq \{e, g\}$$) thỏa mãn $$2ab = c^2 + d^2 = e^2 + g^2$$. Khi đó, ta sẽ có
$$f(c) + f(d) = f(e) + f(g).$$
Ngoài ra, nếu chọn $$c, d, e, g$$ là các biểu thức có dạng tuyến tính bậc nhất theo $$n$$ thì ta có thể hoàn tất lời giải bằng phương pháp quy nạp theo $$n$$.

Ý tưởng biểu diễn một số thành tổng hai bình phương theo hai cách khác nhau gợi ta nghĩ đến đồng nhất thức Lagrange như sau: Với mọi số nguyên $$m, n, p, q$$, ta có
$$(m^2 + n^2)(p^2 + q^2) = (mp + nq)^2 + (mq - np)^2 = (mp - nq)^2 + (mq + np)^2.$$
Chọn $$m = p = 2$$ và $$q = 4$$, ta được
$$(4n + 4)^2 + (2n - 8)^2 = (4n - 4)^2 + (2n + 8)^2 = 20(n^2 + 4).$$
Dựa trên đẳng thức này và một số tính chất riêng của hàm $$f$$, ta thu được lời giải như sau.

*Lời giải.* Đặt $$f(1) = k$$. Thay $$a = b = c = d = n$$ vào phương trình đã cho, ta được
$$f(2n) = 4f(n),\qquad \forall n \in \mathbb{Z}^+. \qquad (1)$$
Thay $$a = 10$$, $$b = n^2 + 4$$, $$c = 4n + 4$$ và $$d = 2n - 8$$ ($$n > 4$$), ta được
$$\begin{aligned}
f(n^2 + 14) &= f(10) + f(n^2 + 4) + f(4n + 4) + f(2n - 8) \\
&= f(10) + f(n^2 + 4) + 16f(n + 1) + 4f(n - 4).
\end{aligned}$$
Mặt khác, thay $$a = 10$$, $$b = n^2 + 4$$, $$c = 4n - 4$$ và $$d = 2n + 8$$, ta cũng có
$$\begin{aligned}
f(n^2 + 14) &= f(10) + f(n^2 + 4) + f(4n - 4) + f(2n + 8) \\
&= f(10) + f(n^2 + 4) + 16f(n - 1) + 4f(n + 4).
\end{aligned}$$
Kết hợp hai kết quả trên, ta được
$$f(n + 4) + 4f(n - 1) = f(n - 4) + 4f(n + 1),\qquad \forall n > 4. \qquad (2)$$
Bây giờ, ta sẽ tính giá trị của $$f(2), f(3), f(4), \dots, f(8)$$. Từ $$(1)$$, dễ thấy $$f(2) = 4k$$, $$f(4) = 16k$$ và $$f(8) = 64k$$. Do $$2 \cdot 5 \cdot 1 = 3^2 + 1^2$$ nên ta có
$$4f(3) = f(6) = f(5 + 1) = f(5) + f(1) + f(3) + f(1) = f(5) + f(3) + 2k.$$
Mặt khác, ta cũng có $$2 \cdot 4 \cdot 1 = 2^2 + 2^2$$ nên
$$f(5) = f(4 + 1) = f(4) + f(1) + f(2) + f(2) = 25k.$$
Kết hợp với kết quả ở trên, ta được $$f(3) = 9k$$. Suy ra $$f(6) = 4f(3) = 36k$$.

Ta cũng có $$7^2 + 1^2 = 5^2 + 5^2 = 2 \cdot 25 \cdot 1$$ nên
$$f(26) = f(25) + f(1) + f(5) + f(5) = f(25) + f(1) + f(7) + f(1),$$
suy ra $$f(7) = 2f(5) - f(1) = 49k$$. Như vậy, ta chứng minh được $$f(n) = kn^2$$ với $$n \in \{1, 2, \dots, 8\}$$. Kết hợp với $$(2)$$, ta dễ dàng quy nạp được $$f(n) = kn^2$$ với mọi $$n$$ nguyên dương. Thử lại, ta thấy hàm này thỏa mãn các yêu cầu của bài toán. Vậy có duy nhất một hàm số thỏa mãn yêu cầu là $$f(n) = kn^2$$ ($$k$$ là hằng số nguyên dương nào đó).

**Bài toán 9.** Tìm tất cả các cặp hàm số $$f, g : \mathbb{R} \to \mathbb{R}$$ thỏa mãn
$$f(x^3 + 2y) + f(x + y) = g(x + 2y),\qquad \forall x, y \in \mathbb{R}. \qquad (1)$$

*Lời giải.* Từ giả thiết, ta cũng có
$$f(z^3 + 2t) + f(z + t) = g(z + 2t),\qquad \forall z, t \in \mathbb{R}. \qquad (2)$$
Ta sẽ chứng minh rằng, với mọi $$a, b \in \mathbb{R}$$, hệ phương trình sau luôn có nghiệm $$(x, y, z, t)$$ với $$x, y, z, t \in \mathbb{R}$$:
$$\begin{cases}
x + 2y = a, \\
z + 2t = b, \\
x^3 + 2y = z + t, \\
x + y = z^3 + 2t.
\end{cases}$$
Từ các phương trình thứ nhất và thứ hai, ta lần lượt có $$x = a - 2y$$ và $$z = b - 2t$$. Thay vào phương trình thứ ba, ta được $$(a - 2y)^3 + 2y = b - t$$, suy ra
$$t = b - 2y - (a - 2y)^3.$$
Thay $$x = a - 2y$$, $$z = b - 2t$$, $$t = b - 2y - (a - 2y)^3$$ vào phương trình thứ tư của hệ, ta được
$$a - y = (b - 2t)^3 + 2t = \left(b - 2\left[b - 2y - (a - 2y)^3\right]\right)^3 + 2\left[b - 2y - (a - 2y)^3\right].$$
Đây là phương trình bậc 9 ẩn $$y$$ nên luôn có ít nhất một nghiệm thực $$y_0$$. Từ đó suy ra hệ luôn có ít nhất một nghiệm thực $$(x_0, y_0, z_0, t_0)$$ với $$x_0 = a - 2y_0$$, $$z_0 = b - 2t_0$$ và $$t_0 = b - 2y_0 - (a - 2y_0)^3$$. Khẳng định được chứng minh.

Từ khẳng định vừa chứng minh và các phương trình $$(1), (2)$$, ta dễ dàng suy ra $$g(a) = g(b)$$ với mọi $$a, b \in \mathbb{R}$$. Do đó $$g(x) \equiv C$$. Thay trở lại $$(1)$$, ta được
$$f(x^3 + 2y) + f(x + y) = C,\qquad \forall x, y \in \mathbb{R}.$$
Thay $$y = x - x^3$$ vào phương trình trên, ta được
$$f(2x - x^3) = \frac{C}{2},\qquad \forall x \in \mathbb{R}.$$
Do $$2x - x^3$$ có thể nhận mọi giá trị trên $$\mathbb{R}$$ nên từ đây, ta có $$f(x) = \frac{C}{2}$$ với mọi $$x \in \mathbb{R}$$. Thử lại, ta thấy $$f(x) = \frac{C}{2}$$ và $$g(x) = C$$ thỏa mãn yêu cầu. Vậy cặp hàm số $$f, g$$ thỏa mãn yêu cầu là $$f(x) = \frac{C}{2}$$ và $$g(x) = C$$ ($$C$$ là một hằng số thực nào đó).

**Bài toán 10.** Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn đồng thời các điều kiện sau với mọi bộ số thực $$(a, b, c)$$:

a) Nếu $$a + b + c \ge 0$$ thì $$f(a^3) + f(b^3) + f(c^3) \ge 3f(abc)$$.
b) Nếu $$a + b + c \le 0$$ thì $$f(a^3) + f(b^3) + f(c^3) \le 3f(abc)$$.

*Lời giải.* Để ý rằng, nếu hàm số $$f$$ thỏa mãn yêu cầu thì hàm số $$g$$ với $$g(x) = f(x) - C$$ ($$C$$ là hằng số nào đó) cũng thỏa mãn yêu cầu. Do đó, không mất tính tổng quát, ta chỉ cần xét trường hợp $$f(0) = 0$$. Từ giả thiết, ta suy ra
$$f(a^3) + f(b^3) + f(c^3) = 3f(abc) \qquad (1)$$
với mọi $$a, b, c \in \mathbb{R}$$ mà $$a + b + c = 0$$. Thay $$c = 0$$ vào $$(1)$$, ta được
$$f(-a^3) = f(b^3) = -f(a^3),$$
suy ra $$f$$ là hàm lẻ. Từ đây, thay $$c = -(a + b)$$ vào $$(1)$$, ta được
$$f\left((a + b)^3\right) = f(a^3) + f(b^3) + 3f\left(ab(a + b)\right),\qquad \forall a, b > 0. \qquad (2)$$
Thay $$b$$ bởi $$b + c$$ vào phương trình trên và khai triển vế phải, ta được
$$\begin{aligned}
f\left((a + b + c)^3\right) &= f(a^3) + f\left((b + c)^3\right) + 3f\left(a(b + c)(a + b + c)\right) \\
&= f(a^3) + f(b^3) + f(c^3) + 3\left[f\left(bc(b + c)\right) + f\left(a(b + c)(a + b + c)\right)\right].
\end{aligned}$$
Đảo vị trí của $$a$$ và $$c$$ trong dãy đẳng thức trên, ta được
$$f\left(bc(b + c)\right) + f\left(a(b + c)(a + b + c)\right) = f\left(ab(a + b)\right) + f\left(c(a + b)(a + b + c)\right). \qquad (3)$$
Tiếp theo, ta sẽ chứng minh rằng với mọi $$0 < x < y$$, hệ phương trình sau luôn có nghiệm $$(a, b, c)$$ với $$a, b, c > 0$$:
$$\begin{cases}
bc(b + c) = x, \\
a(b + c)(a + b + c) = y, \\
ab(a + b) = c(a + b)(a + b + c).
\end{cases} \qquad (4)$$
Hệ phương trình này tương đương với
$$\begin{cases}
bc(b + c) = x, \\
a(b + c)(a + b + c) = y, \\
ab = c(a + b + c).
\end{cases}$$
Từ phương trình thứ hai và phương trình thứ ba, ta có $$a^2 b(b + c) = cy$$. Kết hợp với phương trình thứ nhất, ta được $$a^2 x = c^2 y$$. Suy ra $$c = ka$$ với $$k = \sqrt{\frac{x}{y}}$$. Ngoài ra, từ phương trình thứ nhất và phương trình thứ hai, ta cũng có $$xa(a + b + c) = ybc$$. Suy ra $$k^2(a + b + ka) = b$$, hay $$b = \frac{k^2(1 + k)}{1 - k^2} a = \frac{k^2 a}{1 - k}$$. Thay $$c = ka$$ và $$b = \frac{k^2 a}{1 - k}$$ vào phương trình thứ nhất của hệ, ta giải ra được $$a = \sqrt[3]{\frac{x(1 - k)^2}{k^3(1 - k + k^2)}}$$. Như thế, hệ $$(4)$$ luôn có nghiệm $$(a, b, c)$$ với $$a, b, c > 0$$. Kết hợp kết quả này với $$(3)$$ và chú ý
$$ab(a + b) + c(a + b)(a + b + c) = bc(b + c) + a(b + c)(a + b + c) = x + y,$$
ta được
$$f(x) + f(y) = 2f\left(\frac{x + y}{2}\right),\qquad \forall x, y > 0,\; x < y.$$
Dễ thấy $$f(x) + f(x) = 2f\left(\frac{x + x}{2}\right)$$ nên ta có
$$f(x) + f(y) = 2f\left(\frac{x + y}{2}\right),\qquad \forall x, y > 0. \qquad (5)$$
Từ đây, với mọi $$x, y, z > 0$$, ta có
$$4f\left(\frac{x + y + z}{2}\right) = 2\left[f(x + z) + f(y)\right] = f(2x) + f(2z) + 2f(y).$$
Đảo vị trí của $$x$$ và $$y$$ trong đẳng thức trên, ta được $$f(2x) + 2f(y) = f(2y) + 2f(x)$$ với mọi $$x, y > 0$$. Suy ra $$f(2x) = 2f(x) + M$$ ($$M$$ là hằng số thực nào đó) với mọi $$x > 0$$. Do đó
$$f(8x) = 2f(4x) + M = 4f(2x) + 3M = 8f(x) + 7M,\qquad \forall x > 0.$$
Mặt khác, từ $$(2)$$, ta cũng có $$f(8x) = 2f(x) + 3f(2x)$$. Suy ra
$$8f(x) + 7M = 2f(x) + 3\left(2f(x) + M\right),$$
và do đó $$M = 0$$. Như vậy, ta có $$f(2x) = 2f(x)$$ với mọi $$x > 0$$. Kết hợp với $$(5)$$, ta được
$$f(x + y) = f(x) + f(y),\qquad \forall x, y > 0.$$
Mặt khác, từ điều kiện a) của bài toán và $$f(0) = 0$$, ta dễ dàng suy ra $$f(a) \ge 0$$ với mọi $$a \ge 0$$. Như vậy, $$f$$ là hàm cộng tính trên $$\mathbb{R}^+$$ và $$f(x) \ge 0$$ với mọi $$x > 0$$ nên ta có $$f(x) = \ell x$$ ($$\ell$$ là hằng số không âm nào đó) với mọi $$x > 0$$. Mà $$f$$ lẻ nên $$f(x) = \ell x,\; \forall x \in \mathbb{R}$$. Thử lại, ta thấy thỏa mãn.

Vậy các hàm số thỏa mãn yêu cầu có dạng $$f(x) = \ell x + C$$ ($$\ell, C$$ là các hằng số thực, $$\ell \ge 0$$).

**Bài toán 11.** Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn
$$f\left(x + f(y)\right) = f(y^2 + 3) + 2x f(y) + f(x) - 3,\qquad \forall x, y \in \mathbb{R}.$$

*Lời giải.* Dễ thấy $$f(x) \equiv 0$$ không thỏa mãn phương trình đã cho nên tồn tại $$y_0 \in \mathbb{R}$$ sao cho $$f(y_0) \neq 0$$. Thay $$y = y_0$$ vào phương trình đã cho, ta được
$$f\left(x + f(y_0)\right) - f(x) = 2x f(y_0) + f(y_0^2 + 3) - 3,\qquad \forall x \in \mathbb{R}.$$
Vế phải của phương trình trên là một hàm bậc nhất ẩn $$x$$ nên nó có thể nhận mọi giá trị trên $$\mathbb{R}$$. Từ đó suy ra hiệu $$f(u) - f(v)$$ có thể nhận mọi giá trị trên $$\mathbb{R}$$.

Bây giờ, thay $$x$$ bởi $$x - f(y)$$ vào phương trình đã cho, ta được
$$f\left(x - f(y)\right) = f(x) - f(y^2 + 3) - 2\left(x - f(y)\right)f(y) + 3,\qquad \forall x, y \in \mathbb{R}.$$
Trong phương trình trên, ta thay $$x$$ bởi $$x + f(z)$$ thì được
$$\begin{aligned}
f\left(x + f(z) - f(y)\right) &= f\left(x + f(z)\right) - f(y^2 + 3) - 2\left(x + f(z) - f(y)\right)f(y) + 3 \\
&= f(x) + f(z^2 + 3) + 2x f(z) - f(y^2 + 3) - 2\left(x + f(z) - f(y)\right)f(y) \\
&= f(x) + 2x\left[f(z) - f(y)\right] + f(z^2 + 3) - f(y^2 + 3) + 2f(y)\left[f(y) - f(z)\right].
\end{aligned}$$
Đảo vị trí của $$y$$ và $$z$$ trong phương trình trên rồi cộng phương trình thu được và phương trình trên lại theo vế, ta được
$$f\left(x + f(z) - f(y)\right) + f\left(x + f(y) - f(z)\right) = 2f(x) + 2\left[f(y) - f(z)\right]^2.$$
Do hiệu $$f(y) - f(z)$$ có thể nhận mọi giá trị trên $$\mathbb{R}$$ nên từ đây ta có
$$f(x + y) + f(x - y) = 2f(x) + 2y^2,\qquad \forall x, y \in \mathbb{R}.$$
Đặt $$f(0) = a$$ và $$g(x) = f(x) - x^2 - a$$ thì ta có $$g(0) = 0$$ và
$$g(x + y) + g(x - y) = 2g(x),\qquad \forall x, y \in \mathbb{R}.$$
Thay $$x = y$$ vào phương trình này, ta được $$g(2x) = 2g(x)$$ với mọi $$x \in \mathbb{R}$$ nên ta có
$$g(x + y) + g(x - y) = g(2x),\qquad \forall x, y \in \mathbb{R}.$$
Lần lượt thay $$x, y$$ bởi $$\frac{x + y}{2}, \frac{x - y}{2}$$ vào phương trình trên, ta suy ra $$g$$ là hàm cộng tính.

Tiếp theo, thay $$x = 0$$ vào phương trình đã cho, ta được
$$f\left(f(y)\right) = f(y^2 + 3) + a - 3,\qquad \forall y \in \mathbb{R}.$$
Thay $$f(y) = g(y) + y^2 + a$$ vào và rút gọn với chú ý $$g$$ cộng tính, ta được
$$g\left(g(y)\right) + g^2(y) + 2(y^2 + a)g(y) + 2(a - 3)(y^2 + a + 2) + g(a) - g(3) = 0.$$
Thay $$y = 0$$ vào phương trình trên, ta được
$$2(a - 3)(a + 2) + g(a) - g(3) = 0.$$
Từ đó suy ra
$$g\left(g(y)\right) + g^2(y) + 2(y^2 + a)g(y) + 2(a - 3)y^2 = 0,\qquad \forall y \in \mathbb{R}.$$
Thay $$y$$ bởi $$ny$$ ($$n \in \mathbb{Z}$$) vào phương trình trên, ta được
$$n g\left(g(y)\right) + n^2 g^2(y) + 2n(n^2 y^2 + a)g(y) + 2n^2(a - 3)y^2 = 0,\qquad \forall y \in \mathbb{R},\; n \in \mathbb{Z}.$$
Ta xem vế trái là một đa thức ẩn $$n$$. Đa thức này có giá trị bằng $$0$$ tại vô hạn giá trị của $$n$$ nên nó phải đồng nhất bằng $$0$$. Từ đó suy ra hệ số của $$n^3$$ phải bằng $$0$$, hay ta có $$2y^2 g(y) = 0$$ với mọi $$y \in \mathbb{R}$$. Kết hợp với $$g(0) = 0$$, ta suy ra $$g(y) = 0$$ với mọi $$y \in \mathbb{R}$$. Từ đây với chú ý $$2(a - 3)(a + 2) + g(a) - g(3) = 0$$, ta tính được $$a = 3$$ hoặc $$a = -2$$. Suy ra $$f(x) = x^2 + 3$$ với mọi $$x \in \mathbb{R}$$ hoặc $$f(x) = x^2 - 2$$ với mọi $$x \in \mathbb{R}$$.

Thử lại, ta thấy chỉ có hàm $$f(x) = x^2 + 3$$ thỏa mãn yêu cầu. Vậy có duy nhất một hàm số thỏa mãn yêu cầu là $$f(x) = x^2 + 3$$.

---

Trên đây, chúng tôi đã giới thiệu cùng bạn đọc một số bài toán hay giải được bằng phương pháp thêm biến. Rất mong sẽ nhận được trao đổi đóng góp xây dựng từ bạn đọc gần xa. Dưới đây là một số bài tập khác cũng có thể giải bằng phương pháp này:

**Bài tập 1.** Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn
$$f(x + y) = f(x)f(y)f(xy),\qquad \forall x, y \in \mathbb{R}.$$

**Bài tập 2 (IMO Shortlist, 2005).** Tìm tất cả các hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn
$$f(x)f(y) = 2f\left(x + y f(x)\right),\qquad \forall x, y > 0.$$

**Bài tập 3.** Tìm tất cả các hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn
$$f\left(x + f(y)\right) = f(x) + f(x + y) - x,\qquad \forall x, y > 0.$$

**Bài toán 4.** Tìm tất cả các hàm số $$f$$ liên tục, $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn
$$f(x + y) + f(xy) = f(x) + f(y) + f(xy + 1),\qquad \forall x, y \in \mathbb{R}.$$

**Bài tập 5.** Tìm tất cả các hàm số $$f : \mathbb{Z}^+ \to \mathbb{Z}^+$$ thỏa mãn
$$f\left(f^2(m) + 2f^2(n)\right) = m^2 + 2n^2,\qquad \forall m, n \in \mathbb{Z}^+.$$

**Bài tập 6.** Cho hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn $$f(0) = 0$$ và
$$f(x) + f(y) = f(x + y - xy) + f(xy),\qquad \forall x, y \in \mathbb{R}.$$
Chứng minh rằng $$f$$ là hàm cộng tính.
