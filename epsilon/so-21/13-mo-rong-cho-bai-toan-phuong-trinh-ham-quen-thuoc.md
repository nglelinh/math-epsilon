---
layout: epsilon_article
issue_slug: "so-21"
slug: "13-mo-rong-cho-bai-toan-phuong-trinh-ham-quen-thuoc"
section: "TOÁN OLYMPIC"
title: "Mở rộng cho bài toán phương trình hàm quen thuộc"
author: "Đoàn Quang Đăng (Lớp 12 Toán, THPT chuyên Bến Tre)"
pages: "153–166"
year: 2022
lang: vi
permalink: /epsilon/so-21/13-mo-rong-cho-bai-toan-phuong-trinh-ham-quen-thuoc/
---

## Tóm tắt

Trong kỳ thi IMO năm 1992 có bài toán phương trình hàm sau:

"Tìm tất cả hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn $$f(x^2 + f(y)) = y + f(x)^2, \forall x, y \in \mathbb{R}$$."

Khi đọc đề bài, ta sẽ nghĩ đến vấn đề là nếu thay $$x^2, f(x)^2$$ bởi $$x^n, f(x)^n$$ thì bài toán có thể giải quyết theo tư duy cũ đã có được hay không. Hay trong đề thi VMO 2004 có bài toán: "Xác định tất cả các số thực $$\alpha$$ sao cho có một và chỉ một hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn $$f(x^2 + y + f(y)) = f(x)^2 + \alpha y, \forall x, y \in \mathbb{R}$$."

Câu hỏi đặt ra ở đây là: Liệu có mở rộng hay tổng quát hóa được các bài toán dạng như trên hay không? Liệu ta có thể tổng quát bài toán thành $$f(x^n + y + f(y)) = f(x)^n + \alpha y$$ hay không? Trong bài viết lần này, tôi xin được giới thiệu với bạn đọc một số bài toán được tổng quát, mở rộng từ các bài toán quen thuộc.

---

## 1. Các bài toán có lời giải

Như đã đề cập ở trên, trong kỳ thi IMO năm 1992 có bài toán phương trình hàm sau:

"Tìm tất cả hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn $$f(x^2 + f(y)) = y + f(x)^2, \forall x, y \in \mathbb{R}$$."

Tôi xin giới thiệu một cách mở rộng cho bài toán trên như sau:

**Bài toán 1.** *Cho trước số nguyên $$n \geqslant 2$$. Tìm tất cả hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn*

$$
f(x^n + f(y)) = y + f(x)^n
$$

*với mọi $$x, y \in \mathbb{R}$$.*

*Lời giải.* Giả sử tồn tại hàm số thỏa mãn yêu cầu bài toán.

Ký hiệu $$P(x, y)$$ chỉ khẳng định $$f(x^n + f(y)) = y + f(x)^n, \forall x, y \in \mathbb{R}$$.

Đặt $$a = f(0)$$.

**Trường hợp 1:** $$n$$ chẵn. Từ $$P(0, y)$$ ta thu được $$f(f(y)) = y + a^n, \forall y \in \mathbb{R}$$, suy ra $$f$$ là một song ánh. Khi đó tồn tại $$b$$ sao cho $$f(b) = 0$$. Từ $$P(0, 0)$$ suy ra $$f(a) = a^n$$. Khi đó từ $$P(b, a)$$ ta được

$$
f(b^n + f(a)) = f(b^n + a^n) = a = f(0) \Rightarrow a^n + b^n = 0 \Rightarrow \begin{cases} a = 0 \\ b = 0 \end{cases}.
$$

Tóm lại $$f(0) = 0$$ và $$f(f(y)) = y, \forall y \in \mathbb{R}$$. Cho $$y = 0$$ vào phương trình ban đầu ta được $$f(x^n) = f(x)^n, \forall x \in \mathbb{R}$$. Ta viết $$P(x, y)$$ lại thành $$f(x^n + y) = f(x^n) + f(y), \forall x, y \in \mathbb{R}$$. Do $$n$$ chẵn nên $$x^n$$ có thể nhận mọi giá trị không âm, suy ra

$$
f(x + y) = f(x) + f(y), \forall x \geqslant 0, y \in \mathbb{R}.
$$

Thay $$y$$ bởi $$-x$$ vào đẳng thức trên thu được $$f$$ là hàm lẻ. Với $$x < 0, y \in \mathbb{R}$$ ta có

$$
-f(x + y) = f(-x - y) = f(-x) + f(-y) = -f(x) - f(y) \Rightarrow f(x + y) = f(x) + f(y).
$$

Tóm lại $$f(x + y) = f(x) + f(y), \forall x, y \in \mathbb{R}$$. Mặt khác, từ $$f(x^n) = f(x)^n, \forall x \in \mathbb{R}$$ ta được $$f(x) \geqslant 0, \forall x \geqslant 0$$, suy ra $$f(x) = ax, \forall x \in \mathbb{R}$$. Thay lại vào phương trình ban đầu dễ dàng tìm được $$a = 1$$. Vậy với $$n$$ chẵn thì có duy nhất hàm số $$f(x) = x, \forall x \in \mathbb{R}$$ thỏa mãn yêu cầu bài toán.

**Trường hợp 2:** $$n$$ lẻ ($$n \geqslant 3$$). Từ phương trình ban đầu ta suy ra

$$
f(f(x)^n + y) = f(f(x^n + f(y))) = x^n + f(y) + a^n, \forall x, y \in \mathbb{R}.
$$

Trong phương trình trên, thay $$y$$ bởi $$f(y)$$ thì được

$$
x^n + y + 2a^n = x^n + f(f(y)) + a^n = f(f(x)^n + f(y)) = y + f(f(x))^n = y + (x + a^n)^n
$$

hay $$x^n + 2a^n = (x + a^n)^n, \forall x \in \mathbb{R}$$. So sánh hệ số đứng trước $$x^{n-1}$$ hai vế ta suy ra $$a = 0$$. Vậy $$f(0) = 0$$ và $$f(f(y)) = y, \forall y \in \mathbb{R}$$. Cho $$y = 0$$ vào phương trình ban đầu ta được $$f(x^n) = f(x)^n, \forall x \in \mathbb{R}$$. Khi đó từ $$P(x, f(y))$$ ta suy ra

$$
f(x^n + y) = f(x^n) + f(y), \forall x, y \in \mathbb{R}.
$$

Do $$n$$ lẻ nên $$x^n$$ có thể nhận mọi giá trị trên tập số thực. Suy ra

$$
f(x + y) = f(x) + f(y), \forall x, y \in \mathbb{R}.
$$

Đặt $$c = f(1)$$. Dễ dàng chứng minh được $$f(x) = cx, \forall x \in \mathbb{Q}$$. Với $$x \in \mathbb{R}, y \in \mathbb{Q}$$ ta tính $$f((x + y)^n)$$ bằng hai cách. Trước hết, ta có

$$
f((x + y)^n) = f(x + y)^n = [f(x) + xy]^n = \sum_{i=0}^{n} C_n^i f(x)^{n-i} (cy)^i.
$$

*(Lưu ý: theo nguyên bản, tác giả viết $$f(x+y) = f(x) + cy$$ để thu được tổng $$\sum_{i=0}^n C_n^i f(x)^{n-i}(cy)^i$$.)*

Mặt khác ta cũng có $$f((x + y)^n) = f\left(\sum_{i=0}^n C_n^i x^{n-i} y^i\right) = \sum_{i=0}^n f(C_n^i x^{n-i} y^i) = \sum_{i=0}^n C_n^i y^i f(x^{n-i})$$.

Suy ra

$$
\sum_{i=0}^n C_n^i f(x)^{n-i} (cy)^i = \sum_{i=0}^n C_n^i y^i f(x^{n-i}), \forall x \in \mathbb{R}, y \in \mathbb{Q}.
$$

Cố định $$x$$, so sánh hệ số đứng trước $$y^{n-2}$$ hai vế ta được $$c^{n-2} f(x)^2 = f(x^2), \forall x \in \mathbb{R}$$. Dễ thấy $$c^n = c \Rightarrow c \in \{-1; 0; 1\}$$. Nếu $$c = 1$$ thì $$f(x)^2 = f(x^2), \forall x \in \mathbb{R}$$, suy ra $$f(x) \geqslant 0, \forall x \geqslant 0$$, do đó $$f(x) = x, \forall x \in \mathbb{R}$$, thử lại thấy hàm số này thỏa mãn.

Nếu $$c = 0$$ thì $$f(x^2) = 0, \forall x \in \mathbb{R} \Rightarrow f(x) = 0, \forall x \geqslant 0$$, kết hợp với $$f$$ lẻ ta thu được $$f(x) = 0, \forall x \in \mathbb{R}$$, thử lại thấy hàm số này không thỏa mãn.

Nếu $$c = -1$$ thì $$f(x^2) = -f(x)^2, \forall x \in \mathbb{R}$$, suy ra $$f(x) \leqslant 0, \forall x \geqslant 0$$ do đó $$f(x) = -x, \forall x \in \mathbb{R}$$, thử lại thấy hàm số này thỏa mãn.

Vậy $$f(x) = x, \forall x \in \mathbb{R}$$ là hàm số thỏa mãn yêu cầu, và với $$n$$ lẻ thì có thêm hàm số $$f(x) = -x, \forall x \in \mathbb{R}$$. $$\blacksquare$$

Trong đề thi chọn học sinh giỏi quốc gia VMO 2016 có bài toán: Xác định tất cả các số thực $$\alpha$$ sao cho có một và chỉ một hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$
f(x^2 + y + f(y)) = f(x)^2 + \alpha y, \forall x, y \in \mathbb{R}.
$$

Ta tổng quát bài toán theo cách sau:

**Bài toán 2.** *Cho trước $$n \in \mathbb{N}^*$$. Tìm tất cả các số thực $$a$$ để tồn tại hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn*

$$
f(x^{2n} + y + f(y)) = f(x)^{2n} + ay
$$

*với mọi $$x, y \in \mathbb{R}$$.*

*Lời giải.* Với $$a = 0$$ thì dễ thấy có hai hàm số $$f(x) = 0, x \in \mathbb{R}$$ và $$f(x) = 1, x \in \mathbb{R}$$ thỏa mãn phương trình ban đầu. Ta xét $$a \neq 0$$, giả sử tồn tại hàm số thỏa mãn yêu cầu bài toán.

Ký hiệu $$P(x, y)$$ chỉ khẳng định $$f(x^{2n} + y + f(y)) = f(x)^{2n} + ay, \forall x, y \in \mathbb{R}$$.

Từ $$P(0, y)$$ ta suy ra

$$
f(y + f(y)) = f(0)^{2n} + ay, \forall y \in \mathbb{R}. \tag{1}
$$

Ta có nhận xét rằng vế phải của đẳng thức (1) có thể nhận mọi giá trị trên tập số thực, do đó $$f$$ là toàn ánh. Từ đó suy ra tồn tại $$x_0 \in \mathbb{R} : f(x_0) = 0$$.

Từ $$P(x, 0)$$ ta thu được

$$
f(x^{2n} + f(0)) = f(x)^{2n}, \forall x \in \mathbb{R}. \tag{2}
$$

Lần lượt thay $$x$$ bởi $$x_0$$ và bởi $$-x_0$$ vào (2) thì được

$$
\begin{cases}
f(x_0^{2n} + f(0)) = f(x_0)^{2n} = 0 \\
f(x_0^{2n} + f(0)) = f(-x_0)^{2n}
\end{cases}
$$

từ đó suy ra $$f(-x_0) = 0$$.

Tiếp tục thay $$y$$ bởi $$x_0$$ và bởi $$-x_0$$ vào (1) ta được

$$
\begin{cases}
f(x_0 + f(x_0)) = f(0)^{2n} + ax_0 \\
f(-x_0 + f(-x_0)) = f(0)^{2n} - ax_0
\end{cases}
$$

suy ra

$$
\begin{cases}
0 = f(0)^{2n} + ax_0 \\
0 = f(0)^{2n} - ax_0
\end{cases}
$$

hay $$x_0 = 0$$ và $$f(x_0) = 0$$. Vậy

$$
f(x) = 0 \Leftrightarrow x = 0. \tag{3}
$$

Ta viết các phương trình (1), (2) lại thành

$$
f(x + f(x)) = ax, \forall x \in \mathbb{R} \tag{4}
$$

và

$$
f(x^{2n}) = f(x)^{2n}, \forall x \in \mathbb{R}. \tag{5}
$$

Khi đó $$P(x, y)$$ trở thành $$f(x^{2n} + y + f(y)) = f(x^{2n}) + ay, \forall x, y \in \mathbb{R}$$. Do $$x^{2n}$$ có thể nhận mọi giá trị không âm nên từ đẳng thức trên ta suy ra

$$
f(x + y + f(y)) = f(x) + ay, \forall x \geqslant 0, y \in \mathbb{R}. \tag{6}
$$

Với $$x \geqslant 0$$ ta thay $$y$$ bởi $$\frac{-f(x)}{a}$$ vào phương trình (6) thì được

$$
f\left(x + \frac{-f(x)}{a} + f\left(\frac{-f(x)}{a}\right)\right) = f(x) + a \cdot \frac{-f(x)}{a} = 0, \forall x \geqslant 0.
$$

Suy ra

$$
x + \frac{-f(x)}{a} + f\left(\frac{-f(x)}{a}\right) = 0 \Leftrightarrow -x = \frac{-f(x)}{a} + f\left(\frac{-f(x)}{a}\right), \forall x \geqslant 0. \tag{7}
$$

Từ (7), lấy $$f$$ hai vế thu được $$f(-x) = f\left(\frac{-f(x)}{a} + f\left(\frac{-f(x)}{a}\right)\right), \forall x \geqslant 0$$. Mặt khác từ (4) ta cũng có $$f\left(\frac{-f(x)}{a} + f\left(\frac{-f(x)}{a}\right)\right) = -f(x), \forall x \geqslant 0$$, suy ra $$f(-x) = -f(x), \forall x \geqslant 0$$ hay $$f$$ là hàm lẻ.

Từ đẳng thức (7) ta có nhận xét rằng hàm $$g(x) = x + f(x), \forall x \in \mathbb{R}$$ có thể nhận mọi giá trị bé hơn hoặc bằng $$0$$. Chú ý rằng do $$f$$ là hàm lẻ nên hiển nhiên $$g$$ cũng là hàm lẻ, suy ra $$g(x)$$ là toàn ánh.

Do đó với $$x \geqslant 0, y \in \mathbb{R}$$ tùy ý thì $$\exists y_0 \in \mathbb{R}$$ sao cho $$g(y_0) = y_0 + f(y_0) = y$$. Khi đó từ (4) và (6) ta suy ra

$$
f(x + y) = f(x + y_0 + f(y_0)) = f(x) + ay_0 = f(x) + f(y_0 + f(y_0)) = f(x) + f(y).
$$

Tóm lại $$f(x + y) = f(x) + f(y), \forall x \geqslant 0, y \in \mathbb{R}$$. Do $$f$$ là hàm lẻ nên với $$x < 0, y \in \mathbb{R}$$ ta có

$$
-f(x + y) = f(-x - y) = f(-x) + f(-y) = -f(x) - f(y) \Rightarrow f(x + y) = f(x) + f(y).
$$

Do đó

$$
f(x + y) = f(x) + f(y), \forall x, y \in \mathbb{R}. \tag{8}
$$

Từ (8) và (5) ta dễ dàng suy ra $$f(x) = kx, \forall x \in \mathbb{R}$$ với $$k$$ là hằng số.

Thay vào $$P(x, y)$$ ta được $$k(x^{2n} + y + ky) = (kx)^{2n} + ay, \forall x, y \in \mathbb{R}$$

$$
\Leftrightarrow (k^{2n} - k)x^{2n} + (a - k^2 - k)y = 0, \forall x, y \in \mathbb{R} \Leftrightarrow \begin{cases} k^{2n} - k = 0 \\ a = k^2 + k \end{cases}.
$$

Giải hệ trên ta dễ dàng tìm được $$a = 2$$ (do $$a \neq 0$$ nên $$k = 1$$). Vậy tất cả giá trị cần tìm là $$a \in \{0; 2\}$$. $$\blacksquare$$

Ta đến với một bài toán phương trình hàm cũng khá quen thuộc sau:

**Bài toán 3.** *Cho trước số nguyên dương $$n$$. Tìm tất cả hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn*

$$
f(xf(y) - nf(x)) = (n + 1)f(x) + xy
$$

*với mọi $$x, y \in \mathbb{R}$$. (Với trường hợp $$n = 2$$ thì bài toán chính là đề thi VMO 2017).*

*Lời giải.* Giả sử tồn tại hàm số thỏa mãn yêu cầu bài toán.

Ký hiệu $$P(x, y)$$ chỉ khẳng định $$f(xf(y) - nf(x)) = (n + 1)f(x) + xy, \forall x, y \in \mathbb{R}$$.

Từ $$P(1, y)$$ ta suy ra $$f(f(y) - nf(1)) = (n + 1)f(1) + y, \forall y \in \mathbb{R}$$. Từ đây ta suy ra $$f$$ là một song ánh. Do đó tồn tại duy nhất số thực $$a$$ sao cho $$f(a) = 0$$.

Từ $$P(a, y)$$ ta suy ra

$$
f(af(y)) = ay, \forall y \in \mathbb{R}. \tag{1}
$$

Từ (1), cho $$y = 0$$ ta được

$$
f(af(0)) = 0 = f(a) \Rightarrow af(0) = a \Rightarrow \left[\begin{array}{l} a = 0 \\ f(0) = 1 \end{array}\right..
$$

Nếu $$a = 0$$ thì $$f(a) = f(0) = 0$$, khi đó từ $$P(x, 0)$$ ta suy ra

$$
f(-nf(x)) = (n + 1)f(x), \forall x \in \mathbb{R}.
$$

Kết hợp với $$f$$ là song ánh ta suy ra $$f(x) = -\frac{n + 1}{n}x, \forall x \in \mathbb{R}$$.

Thử lại ta thấy hàm số này không thỏa mãn yêu cầu bài toán. Do đó $$a \neq 0$$ và $$f(0) = 1$$. Thay $$y = a$$ vào (1) ta được

$$
f(af(a)) = f(0) = 1 = a^2 \Rightarrow \left[\begin{array}{l} a = 1 \\ a = -1 \end{array}\right..
$$

**Trường hợp 1:** $$a = 1$$. Khi đó $$f(0) = 1, f(1) = 0$$. Từ $$P(1, y)$$ ta suy ra

$$
f(f(y)) = y, \forall y \in \mathbb{R}. \tag{2}
$$

Từ $$P(x, f(y))$$ ta suy ra

$$
f(xy - nf(x)) = (n + 1)f(x) + xf(y), \forall x, y \in \mathbb{R}. \tag{3}
$$

Với $$x \neq 0$$, ta thay $$y$$ bởi $$\frac{nf(x)}{x}$$ vào (3) thì được

$$
1 = (n + 1)f(x) + xf\left(\frac{nf(x)}{x}\right), \forall x \neq 0 \Rightarrow f\left(\frac{nf(x)}{x}\right) = \frac{1 - (n + 1)f(x)}{x}, \forall x \neq 0.
$$

Khi đó từ $$P\left(x, \frac{nf(x)}{x}\right)$$ ta suy ra

$$
f(1 - (2n + 1)f(x)) = (2n + 1)f(x), \forall x \neq 0.
$$

Suy ra $$f(x) = -x + 1, \forall x \neq -2n$$. Từ đây ta suy ra $$f(2n + 1) = -2n$$ kết hợp với (2) ta thu được $$2n + 1 = f(f(2n + 1)) = f(2n)$$. Do đó $$f(x) = -x + 1, \forall x \in \mathbb{R}$$. Thử lại ta thấy hàm số này thỏa mãn yêu cầu bài toán.

**Trường hợp 2:** $$a = -1$$. Khi đó $$f(0) = 1, f(-1) = 0$$. Từ $$P(-1, y)$$ ta suy ra

$$
f(-f(y)) = -y, \forall y \in \mathbb{R}. \tag{4}
$$

Từ $$P(x, -f(y))$$ ta suy ra

$$
f(-xy - nf(x)) = (n + 1)f(x) - xf(y), \forall x, y \in \mathbb{R}. \tag{5}
$$

Với $$x \neq 0$$, ta thay $$y$$ bởi $$\frac{-nf(x)}{x}$$ vào (5) thì được

$$
1 = (n + 1)f(x) - xf\left(\frac{-nf(x)}{x}\right), \forall x \neq 0 \Rightarrow f\left(\frac{-nf(x)}{x}\right) = \frac{(n + 1)f(x) - 1}{x}, \forall x \neq 0.
$$

Khi đó từ $$P\left(x, \frac{-nf(x)}{x}\right)$$ ta suy ra

$$
f(f(x) - 1) = f(x), \forall x \neq 0.
$$

Suy ra $$f(x) = x + 1, \forall x \neq 0$$. Kết hợp với $$f(0) = 1$$ ta suy ra $$f(x) = x + 1, \forall x \in \mathbb{R}$$. Thử lại ta thấy hàm số này không thỏa mãn yêu cầu bài toán.

Vậy tất cả hàm số thỏa mãn yêu cầu bài toán là $$f(x) = -x + 1, \forall x \in \mathbb{R}$$. $$\blacksquare$$

**Bài toán 4.** *Cho trước số nguyên dương $$n$$. Tìm tất cả hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa*

$$
f(y + nxf(y)) = nyf(x) + f(y)
$$

*với mọi $$x, y \in \mathbb{R}$$.*

*Lời giải.* Giả sử tồn tại hàm số thỏa mãn yêu cầu bài toán.

Ký hiệu $$P(x, y)$$ chỉ khẳng định $$f(y + nxf(y)) = nyf(x) + f(y), \forall x, y \in \mathbb{R}$$.

Xét $$y \neq 0$$, từ $$P(0, y)$$ suy ra $$f(0) = 0$$.

Dễ thấy $$f(0) \equiv 0$$ thỏa mãn yêu cầu bài toán. Ta xét $$f$$ không đồng nhất $$0$$.

Giả sử tồn tại $$a \neq 0 : f(a) = 0$$. Từ $$P(x, a)$$ suy ra $$naf(x) = 0, \forall x \in \mathbb{R}$$ hay $$f(x) = 0, \forall x \in \mathbb{R}$$, vô lý. Vậy $$f(x) = 0 \Leftrightarrow x = 0$$.

Từ $$P\left(-\frac{1}{n}; -\frac{1}{n}\right)$$ ta thu được $$f\left(-\frac{1}{n}\right) = -\frac{1}{n}$$. Khi đó từ $$P\left(-\frac{1}{n}, \frac{1}{n}\right)$$ ta suy ra

$$
f\left(\frac{1}{n} - f\left(\frac{1}{n}\right)\right) = f\left(\frac{1}{n}\right) - \frac{1}{n}.
$$

Từ $$P\left(\frac{1}{n}, \frac{1}{n} - f\left(\frac{1}{n}\right)\right)$$ ta được

$$
n\left(\frac{1}{n} - f\left(\frac{1}{n}\right)\right) \cdot f\left(\frac{1}{n}\right) + f\left(\frac{1}{n}\right) - \frac{1}{n} = 0 \Leftrightarrow \left(f\left(\frac{1}{n}\right) - \frac{1}{n}\right) = 0 \Leftrightarrow f\left(\frac{1}{n}\right) = \frac{1}{n}.
$$

*(Lưu ý: ở đây nhân tử $$1 - nf(1/n)$$ không triệt tiêu đồng thời với $$f(1/n) \neq 0$$; giải phương trình bậc hai theo $$f(1/n)$$ cho $$f(1/n) = \frac{1}{n}$$).*

Khi đó từ $$P\left(x, \frac{1}{n}\right)$$ ta được $$f\left(x + \frac{1}{n}\right) = f(x) + \frac{1}{n}, \forall x \in \mathbb{R}$$.

Từ $$P\left(x + \frac{1}{n}, y\right)$$ ta được

$$
f(y + nxf(y) + f(y)) = nyf(x) + y + f(y) = f(nxf(y) + y) + y, \forall x, y \in \mathbb{R}.
$$

Ta thay $$x$$ bởi $$\frac{x - y}{nf(y)}$$ vào đẳng thức trên thì được

$$
f(x + f(y)) = f(x) + y, \forall x \in \mathbb{R}, y \neq 0.
$$

Đẳng thức trên hiển nhiên đúng với $$y = 0$$, do đó

$$
f(x + f(y)) = f(x) + y, \forall x, y \in \mathbb{R}.
$$

Cho $$x = 0$$ vào đẳng thức trên ta được $$f(f(y)) = y, \forall y \in \mathbb{R}$$. Từ đó ta dễ dàng thu được

$$
f(x + y) = f(x) + f(y), \forall x, y \in \mathbb{R}.
$$

Từ $$P(x, f(y))$$ kết hợp với $$f$$ cộng tính ta suy ra ngay $$f(xy) = f(x)f(y), \forall x, y \in \mathbb{R}$$. Suy ra $$f(x) = x, \forall x \in \mathbb{R}$$. Thử lại ta thấy hàm số này thỏa mãn. $$\blacksquare$$

Tiếp theo ta đến với một bài toán mới mẻ và thú vị sau:

**Bài toán 5 (Baltic Way 2021).** *Cho $$n$$ là số nguyên dương. Tìm tất cả hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn*

$$
f(x)^n f(x + y) = f(x)^{n+1} + x^n f(y)
$$

*với mọi $$x, y \in \mathbb{R}$$.*

*Lời giải.* Giả sử tồn tại hàm số thỏa mãn yêu cầu bài toán.

Ký hiệu $$P(x, y)$$ chỉ khẳng định

$$
f(x)^n f(x + y) = f(x)^{n+1} + x^n f(y), \forall x, y \in \mathbb{R}.
$$

Nếu tồn tại $$u \neq 0$$ sao cho $$f(u) = 0$$, thì từ $$P(u, x)$$ ta suy ra $$f(x) = 0, \forall x \in \mathbb{R}$$. Thử lại ta thấy hàm số này thỏa mãn yêu cầu bài toán.

Ta xét trường hợp $$f(x) \neq 0, \forall x \neq 0$$. Từ $$P(1, 0)$$ ta suy ra $$f(0) = 0$$. Từ $$P(x, -x)$$ ta thu được

$$
f(x)^{n+1} + x^n f(-x) = 0, \forall x \in \mathbb{R} \Rightarrow f(-x) = -x^{-n} f(x)^{n+1}, \forall x \neq 0.
$$

Mặt khác từ $$P(-x, x)$$ ta cũng thu được $$f(-x)^{n+1} + (-x)^n f(x) = 0, \forall x \in \mathbb{R}$$.

Từ hai đẳng thức trên ta suy ra $$f(x)^{n^2 + 2n} = x^{n^2 + 2n}, \forall x \neq 0$$.

Nếu $$n$$ lẻ thì ta suy ra $$f(x) = x, \forall x \in \mathbb{R}$$. Thử lại ta thấy hàm số này thỏa mãn. Nếu $$n$$ chẵn thì với mọi $$x \in \mathbb{R}$$ ta có $$f(x) = x \lor f(x) = -x$$.

Giả sử tồn tại $$u, v \neq 0$$ sao cho $$f(u) = u, f(v) = -v$$. Từ $$P(u, v)$$ ta suy ra $$f(u + v) = u - v$$, điều này vô lý do $$f(u + v) = u + v \lor f(u + v) = -u - v$$ khi đó ta đều thu được $$u = 0, v = 0$$.

Do đó $$f(x) = x, \forall x \in \mathbb{R}$$ hoặc $$f(x) = -x, \forall x \in \mathbb{R}$$. Thử lại ta thấy hai hàm số này thỏa mãn yêu cầu bài toán.

Vậy tất cả hàm số thỏa mãn yêu cầu bài toán là $$f(x) = 0, \forall x \in \mathbb{R}$$, $$f(x) = x, \forall x \in \mathbb{R}$$ và $$f(x) = -x, \forall x \in \mathbb{R}$$ (theo biến đổi trên, với mọi $$n \in \mathbb{N}^*$$ khi $$n$$ chẵn mới có nghiệm $$f(x) = -x$$; với $$n$$ lẻ chỉ có $$f(x) = 0$$ và $$f(x) = x$$). $$\blacksquare$$

Đến đây, tôi xin giới thiệu một số hướng khai thác bài toán phương trình hàm.

Ta xin giới thiệu một bài toán quen thuộc sau:

**Bài toán 6 (IMO Shortlist 2005).** *Tìm tất cả các hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn*

$$
f(x) \cdot f(y) = 2f(x + y \cdot f(x))
$$

*với mọi $$x, y > 0$$.*

*Lời giải.* Giả sử tồn tại hàm số thỏa mãn

$$
f(x) \cdot f(y) = 2f(x + y \cdot f(x)), \forall x, y > 0. \tag{1}
$$

Với mọi số thực dương $$x, y, z$$ sử dụng (1) ta có

$$
\begin{aligned}
f(x) \cdot f(y) \cdot f(z) &= 2f(z) \cdot f(x + y \cdot f(x)) \\
&= 4f(z + (x + y \cdot f(x)) \cdot f(z)) \\
&= 4f(z + x \cdot f(z) + y \cdot f(z) \cdot f(x)) \\
&= 4f(z + x \cdot f(z) + 2y \cdot f(z + x \cdot f(z))) \\
&= 2f(z + x \cdot f(z)) \cdot f(2y) \\
&= f(z) \cdot f(x) \cdot f(2y).
\end{aligned}
$$

Do $$f(x), f(z) > 0$$ nên ta suy ra

$$
f(y) = f(2y), \forall y > 0. \tag{2}
$$

Ta chứng minh $$f(x)$$ là hàm tăng trên $$(0; +\infty)$$ (3).

Thật vậy, giả sử tồn tại $$x_2 > x_1 > 0$$ sao cho $$f(x_1) > f(x_2)$$. Đặt $$y = \frac{x_2 - x_1}{f(x_1) - f(x_2)} > 0$$, khi đó $$x_1 + y \cdot f(x_1) = x_2 + y \cdot f(x_2) > 0$$ suy ra $$2f(x_1 + y \cdot f(x_1)) = 2f(x_2 + y \cdot f(x_2))$$.

Sử dụng (1) ta thu được $$f(x_1) \cdot f(y) = f(x_2) \cdot f(y) \Leftrightarrow f(x_1) = f(x_2)$$, mâu thuẫn.

Ta chứng minh $$f$$ là hàm hằng trên $$(0; +\infty)$$. Thật vậy, với $$a > 0$$ tùy ý, từ (2) ta có

$$
f(a) = f(2a) = f(2^2 a) = \dots = f(2^n a), \forall n \in \mathbb{N}^*.
$$

Do $$\lim_{n \to +\infty} 2^n a = +\infty$$ nên với $$0 < a < b$$ tồn tại số nguyên dương $$n$$ sao cho $$a < b < 2^n a$$. Khi đó từ (3) ta suy ra $$f(a) \leqslant f(b) \leqslant f(2^n a) \Rightarrow f(a) = f(b)$$. Tóm lại $$f(x) = c, \forall x > 0$$. Thay lại vào (1) ta tìm được $$c = 2$$.

Vậy tất cả hàm số thỏa mãn yêu cầu bài toán là $$f(x) = 2, \forall x > 0$$. $$\blacksquare$$

Câu hỏi đặt ra là: Liệu ta có thể thay số $$2$$ bởi một số nguyên hay một số thực khác hay không? Hướng tiếp cận trên liệu có giải quyết được nếu ta đổi phương trình ban đầu thành $$f(x) \cdot f(y) = \beta f(x + y \cdot f(x))$$ hay không?

Ta xét bài toán sau: Cho trước số thực $$\beta$$. Tìm tất cả các hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn

$$
f(x) \cdot f(y) = \beta f(x + y \cdot f(x)) \text{ với mọi } x, y > 0.
$$

Với trường hợp $$\beta = 1$$ thì không khó để nhận ra hàm số $$f(x) = ax + 1$$ thỏa mãn yêu cầu bài toán. Tuy nhiên hàm số này lại không thỏa đối với trường hợp $$\beta > 1$$. Do đó ta sẽ chia bài toán trên thành 2 bài toán nhỏ (2 trường hợp) như sau:

**Bài toán 7.** *Tìm tất cả hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn*

$$
f(x)f(y) = f(x + yf(x))
$$

*với mọi $$x, y > 0$$.*

*Lời giải.* Giả sử tồn tại hàm số thỏa mãn yêu cầu bài toán.

Ký hiệu $$P(x, y)$$ chỉ khẳng định $$f(x)f(y) = f(x + yf(x)), \forall x, y > 0$$.

Ta chứng minh $$f(x) \geqslant 1, \forall x > 0$$. Thật vậy, giả sử tồn tại $$x_0 > 0 : f(x_0) \in (0; 1)$$, khi đó từ $$P\left(x_0, \frac{x_0}{1 - f(x_0)}\right)$$ ta suy ra $$f(x_0) f\left(\frac{x_0}{1 - f(x_0)}\right) = f\left(\frac{x_0}{1 - f(x_0)}\right) \Rightarrow f(x_0) = 1$$, mâu thuẫn. Vậy $$f(x) \geqslant 1, \forall x > 0$$.

**Trường hợp 1:** Tồn tại $$a > 0 : f(a) = 1$$. Từ $$P(a, y)$$ ta suy ra

$$
f(a)f(y) = f(a + yf(a)) \Rightarrow f(y) = f(y + a), \forall y > 0.
$$

Hơn nữa ta có $$f(x + yf(x)) = f(x)f(y) \geqslant f(x), \forall x, y > 0$$ hay $$f$$ là hàm không giảm trên $$(0; +\infty)$$. Bằng quy nạp ta chứng minh được $$f(x) = f(x + an), \forall x > 0, \forall n \in \mathbb{N}$$. Với $$y > x > 0$$ ta chọn $$n = \left[\frac{y - x}{a}\right] \Rightarrow n \leqslant \frac{y - x}{a} < n + 1 \Rightarrow x + an \leqslant y < x + a(n + 1)$$. Vì $$f$$ không giảm nên ta suy ra

$$
f(x + an) = f(y) = f(x + a(n + 1)) \Rightarrow f(x) \leqslant f(y) \leqslant f(x) \Rightarrow f(x) = f(y).
$$

Do đó $$f$$ là hàm hằng trên $$(0; +\infty)$$. Thay vào ta tìm được $$f(x) = 1, \forall x > 0$$.

**Trường hợp 2:** $$f(x) > 1, \forall x > 0$$. Khi đó $$f(x + yf(x)) = f(x)f(y) > f(x), \forall x, y > 0$$. Suy ra $$f$$ tăng nghiêm ngặt trên $$(0; +\infty)$$. Từ $$P(x, y), P(y, x)$$ ta suy ra

$$
\begin{aligned}
f(x + yf(x)) &= f(y + xf(y)) \Rightarrow x + yf(x) = y + xf(y) \\
\Rightarrow \frac{f(x)}{x} - \frac{1}{x} &= \frac{f(y)}{y} - \frac{1}{y}, \forall x, y > 0 \Rightarrow f(x) = ax + 1, \forall x > 0
\end{aligned}
$$

với $$a > 0$$ là hằng số. Thử lại ta thấy hàm số này thỏa mãn yêu cầu bài toán. $$\blacksquare$$

**Bài toán 8.** *Cho trước số thực $$\beta > 1$$. Tìm tất cả hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn*

$$
f(x)f(y) = \beta \cdot f(x + yf(x))
$$

*với mọi $$x, y > 0$$.*

*Lời giải.* Giả sử tồn tại hàm số thỏa mãn yêu cầu bài toán.

Ký hiệu $$P(x, y)$$ chỉ khẳng định $$f(x)f(y) = \beta \cdot f(x + yf(x)), \forall x, y > 0$$.

Ta chứng minh $$f(x) \geqslant 1, \forall x > 0$$. Giả sử tồn tại $$x_0 : f(x_0) \in (0; 1)$$, khi đó từ $$P\left(x_0, \frac{x_0}{1 - f(x_0)}\right)$$ ta suy ra $$f(x_0) = \beta > 1$$, mâu thuẫn. Vậy $$f(x) \geqslant 1, \forall x > 0$$.

Tiếp theo ta chứng minh $$f(x) \geqslant \beta, \forall x > 0$$. Giả sử tồn tại $$y_0 > 0 : f(y_0) \in (1; \beta)$$ (hoặc $$f(y_0) = 1$$), ta xét dãy $$(x_n)_{n \in \mathbb{N}^*}$$ xác định bởi

$$
\begin{cases}
x_1 > 0 \\
x_{n+1} = x_n + y_0 f(x_n), \forall n \in \mathbb{N}^*
\end{cases}
$$

khi đó

$$
f(x_{n+1}) = f(x_n + y_0 f(x_n)) = \frac{f(y_0)}{\beta} f(x_n) = \dots = \left(\frac{f(y_0)}{\beta}\right)^n f(x_1).
$$

Do $$\lim_{n \to +\infty} \left(\frac{f(y_0)}{\beta}\right)^n = 0 \Rightarrow \lim_{n \to +\infty} f(x_n) = 0$$, mâu thuẫn với $$f(x_n) \geqslant 1, \forall n \in \mathbb{N}^*$$.

Từ $$P(x, y)$$ ta suy ra $$f(x) \leqslant f(x + yf(x)), \forall x, y > 0$$ hay $$f$$ tăng (không giảm) trên $$\mathbb{R}^+$$.

Giả sử $$f(x) > \beta, \forall x > 0$$ khi đó $$f$$ là hàm tăng nghiêm ngặt trên $$\mathbb{R}^+$$. Từ $$P(y, x), P(x, y)$$ ta suy ra

$$
\begin{aligned}
f(x + yf(x)) &= f(y + xf(y)) \Rightarrow x + yf(x) = y + xf(y) \\
\Rightarrow \frac{1}{x} - \frac{f(x)}{x} &= \frac{1}{y} - \frac{f(y)}{y}, \forall x, y > 0 \Rightarrow f(x) = ax + 1, \forall x > 0
\end{aligned}
$$

với $$a > 0$$ là hằng số. Thử lại ta thấy hàm số này không thỏa mãn yêu cầu bài toán.

Do đó tồn tại $$x_1 > 0 : f(x_1) = \beta$$. Do hàm $$f$$ không giảm nên từ đây ta suy ra $$f(x) = \beta, \forall x \in (0; x_1]$$.

Từ $$P(x_1, x_1)$$ ta thu được $$f((\beta + 1)x_1) = \beta$$, lập luận tương tự ta cũng thu được $$f(x) = \beta, \forall x \in [x_1; (\beta + 1)x_1]$$. Thực hiện liên tục ta thu được $$f(x) = \beta, \forall x > 0$$.

Thử lại ta thấy hàm số này thỏa mãn yêu cầu bài toán.

Vậy tất cả hàm số thỏa mãn yêu cầu bài toán là $$f(x) = \beta, \forall x > 0$$. $$\blacksquare$$

Ta đến với một hướng mở rộng khác. Xét bài toán sau:

**Bài toán 9.** *Tìm tất cả hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn*

$$
f(f(x) + x^2 + y) = x^2 + f(x) + f(y)
$$

*với mọi $$x, y \in \mathbb{R}$$.*

*Lời giải.* Giả sử tồn tại hàm số thỏa mãn yêu cầu bài toán.

Ký hiệu $$P(x, y)$$ chỉ khẳng định $$f(f(x) + x^2 + y) = x^2 + f(x) + f(y), \forall x, y \in \mathbb{R}$$.

Đặt $$U = \{f(x) + x^2 : x \in \mathbb{R}\}$$. Khi đó ta có $$f(x + u) = f(x) + u, \forall x \in \mathbb{R}, u \in U$$.

Từ $$P(x, -x^2 - f(x))$$ ta suy ra $$f(0) - x^2 - f(x) = f(-x^2 - f(x)), \forall x \in \mathbb{R}$$.

Khi đó từ $$P(x + u, -x^2 - f(x))$$ ta suy ra

$$
f(f(x + u) + (x + u)^2 - x^2 - f(x)) = f(2ux + u^2) + u = 2ux + u^2 + f(0) + u, \forall x \in \mathbb{R}, u \in U.
$$

Suy ra $$f(2ux + u^2) = 2ux + u^2 + f(0), \forall x \in \mathbb{R}, u \in U$$.

**Trường hợp 1.** $$U = \{0\}$$ thì ta suy ra ngay $$f(x) = -x^2, \forall x \in \mathbb{R}$$.

Thử lại ta thấy hàm số này thỏa mãn yêu cầu bài toán.

**Trường hợp 2.** Tồn tại $$u \in U$$ sao cho $$u \neq 0$$. Khi đó hàm số $$g(x) = 2xu + u^2$$ là toàn ánh trên $$\mathbb{R}$$. Suy ra $$f(x) = x + c, \forall x \in \mathbb{R}$$.

Thử lại ta thấy hàm số này thỏa mãn yêu cầu bài toán.

Vậy tất cả hàm số thỏa mãn yêu cầu bài toán là $$f(x) = x + c, \forall x \in \mathbb{R}$$ và $$f(x) = -x^2, \forall x \in \mathbb{R}$$ ($$c$$ là hằng số thực). $$\blacksquare$$

Ở hướng tiếp cận trên ta nhận thấy đa thức $$(x + u)^2 - x^2$$ có bậc lẻ nên có thể nhận mọi giá trị trên tập số thực. Trên cơ sở đó ta có thể mở rộng bài toán như sau:

**Bài toán 10.** *Cho đa thức $$P(x)$$ hệ số thực có bậc chẵn. Tìm tất cả hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn*

$$
f(f(x) + P(x) + y) = f(x) + P(x) + f(y)
$$

*với mọi $$x, y \in \mathbb{R}$$.*

*Lời giải.* Giả sử tồn tại hàm số thỏa mãn yêu cầu bài toán.

Ký hiệu $$P(x, y)$$ chỉ khẳng định $$f(f(x) + P(x) + y) = f(x) + P(x) + f(y), \forall x, y \in \mathbb{R}$$. Đặt $$U = \{f(x) + P(x) : x \in \mathbb{R}\}$$. Khi đó ta có $$f(x + u) = f(x) + u, \forall x \in \mathbb{R}, u \in U$$.

Từ $$P(x, -P(x) - f(x))$$ ta suy ra

$$
f(0) - P(x) - f(x) = f(-P(x) - f(x)), \forall x \in \mathbb{R}.
$$

Khi đó từ $$P(x + u, -P(x) - f(x))$$ ta suy ra

$$
f(P(x + u) - P(x)) = P(x + u) - P(x) + f(0), \forall x \in \mathbb{R}, u \in U.
$$

**Trường hợp 1.** $$U = \{0\}$$ thì ta suy ra ngay $$f(x) = -P(x), \forall x \in \mathbb{R}$$.

Thử lại ta thấy hàm số này thỏa mãn yêu cầu bài toán.

**Trường hợp 2.** Tồn tại $$u \in U$$ sao cho $$u \neq 0$$.

Khi đó chú ý rằng $$P(x + u) - P(x)$$ là một đa thức có bậc lẻ nên có thể nhận mọi giá trị thực. Suy ra $$f(x) = x + c, \forall x \in \mathbb{R}$$.

Thử lại ta thấy hàm số này thỏa mãn yêu cầu bài toán.

Vậy tất cả hàm số thỏa mãn yêu cầu bài toán là

$$
f(x) = x + c, \forall x \in \mathbb{R} \text{ và } f(x) = -P(x), \forall x \in \mathbb{R} \text{ (}c \text{ là hằng số thực).} \quad \blacksquare
$$

**Bài toán 11.** *Cho đa thức hệ số thực $$P(x)$$ có $$\deg P = n > 1$$ và $$P(x) > 0, \forall x > 0$$. Tìm tất cả hàm số*

$$
f : \mathbb{R}^+ \to \mathbb{R}^+ \text{ thỏa mãn } f(f(x) + P(x) + 2y) = f(x) + P(x) + 2f(y)
$$

*với mọi $$x, y \in \mathbb{R}^+$$.*

*Lời giải.* Giả sử tồn tại hàm số thỏa mãn yêu cầu bài toán.

Đặt $$U = \{f(x) + P(x) : x \in \mathbb{R}^+\}$$.

Chú ý rằng do $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ nên $$f(x) + P(x)$$ không thể là hàm hằng, từ đó suy ra $$U$$ chứa vô hạn phần tử.

Ký hiệu $$P(x, u)$$ chỉ khẳng định $$f(2x + u) = 2f(x) + u$$ đúng với mọi $$x > 0$$ và $$u \in U$$.

Với $$u > v \in U$$, từ $$P(x, u)$$ và $$P(x, v)$$ ta suy ra

$$
f(2x + u) = f(2x + v) + u - v, \forall x > 0.
$$

Suy ra $$f(x + u - v) = f(x) + u - v, \forall u > v \in U, x > v$$.

Từ đẳng thức trên ta suy ra

$$
(f(x + u - v) + P(x + u - v)) - (f(x) + P(x)) = u - v + P(x + u - v) - P(x)
$$

với mọi $$x > v, u > v \in U$$. Ta có nhận xét rằng vế trái của đẳng thức trên là $$u_1 - u_2$$ với $$u_1 > u_2$$ là phần tử của tập hợp $$U$$.

Còn vế phải là đa thức có bậc $$n - 1$$ có thể nhận mọi giá trị $$t > M$$ với $$M > 0$$ nào đó.

Do đó với mọi $$t > 0$$ đủ lớn thì ta có thể viết $$t$$ dưới dạng $$t = u_1 - u_2$$.

Khi đó từ $$f(x + u_1 - u_2) = f(x) + u_1 - u_2, \forall x > u_2, u_1 \geqslant u_2 \in U$$ ta suy ra

$$
f(x + y) = f(x) + y \text{ với mọi } x, y \text{ đủ lớn.}
$$

Do đó $$f(y) = y + c$$ với mọi $$y$$ đủ lớn, $$c$$ là hằng số.

Với $$x > 0$$ bất kỳ, ta chọn $$u \in U$$ đủ lớn thì được $$f(2x + u) = 2x + u + c$$.

Kết hợp với $$f(2x + u) = 2f(x) + u$$ ta suy ra $$f(x) = x + \frac{c}{2}$$.

Thay lại vào phương trình ban đầu ta dễ dàng tìm được $$c = 0$$.

Vậy tất cả hàm số thỏa mãn yêu cầu bài toán là $$f(x) = x, \forall x > 0$$. $$\blacksquare$$

---

## 2. Các bài toán rèn luyện

**Bài 1.** Cho $$n$$ nguyên dương. Tìm tất cả hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$
f(x + nf(xy)) = f(x) + nxf(y), \forall x, y \in \mathbb{R}.
$$

**Bài 2.** Cho số nguyên lẻ $$n > 1$$. Tìm tất cả hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$
f(x^n + f(y)^n) = y^n + f(x)^n, \forall x, y \in \mathbb{R}.
$$

**Bài 3.** Cho trước số nguyên dương $$n$$. Tìm tất cả hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$
f(xf(y) + nf(x)) = (n + 1)f(x) + xy \text{ với mọi } x, y \in \mathbb{R}.
$$

**Bài 4.** Với số nguyên dương $$n$$, xét hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$
2020[(x + y)f(x + y) - f(x^2 + y^2)] = x f^n(y) + y f^n(x)
$$

với mọi $$x, y \in \mathbb{R}$$, trong đó ký hiệu $$f^n(x) = f(f(\dots f(x)\dots))$$ là hàm hợp $$n$$ lần của $$f$$. Chứng minh rằng với mọi $$n \in \mathbb{Z}^+$$ thì có không quá $$3$$ hàm số phân biệt thỏa mãn.

**Bài 5.** Cho trước số nguyên dương $$n$$. Tìm tất cả hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$
f(f(x) + nx + y) = f(x^2) + f(y) + 2x^2 y \text{ với mọi } x, y \in \mathbb{R}.
$$

**Bài 6.** Tìm tất cả hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn

$$
f(nx + f(x) + y) = f((n + 1)x) + f(y), \text{ với mọi } x, y > 0.
$$

**Bài 7.** Cho trước số nguyên dương $$n$$. Tìm tất cả hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$
f(nx^3 + y + f(y)) = 2y + nx^2 f(x) \text{ với mọi } x, y \in \mathbb{R}.
$$

**Bài 8.** Cho trước số nguyên dương $$n$$. Tìm tất cả hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$
f(x - f(y)) = f(x + y^{2n}) + f(f(y) + y^{2n}) + 1 \text{ với mọi } x, y \in \mathbb{R}.
$$

**Bài 9.** Cho số nguyên dương $$n \geqslant 2$$. Tìm tất cả hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$
f(x^n + 2f(y)) = f(x)^n + y + f(y) \text{ với mọi } x, y \in \mathbb{R}.
$$

**Bài 10.** Cho $$\alpha, \beta$$ là các số thực dương. Tìm tất cả các hàm số $$f : (1; +\infty) \to \mathbb{R}$$ thỏa mãn

$$
f(x)f(y) = y^\alpha f\left(\frac{x}{2}\right) + x^\beta f\left(\frac{y}{2}\right) \text{ với mọi } x, y > 2.
$$

**Bài 11.** Cho $$P(x)$$ là một đa thức hệ số thực có bậc chẵn. Tìm tất cả hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$
f(x) = f(x + P(y) + f(y)) \text{ với mọi } x, y \in \mathbb{R}.
$$

**Bài 12.** Cho số nguyên dương $$n \geqslant 2$$. Tìm tất cả hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn

$$
f(x)f(y)f(z) = nf(z + xyf(z)) \text{ với mọi } x, y, z > 0.
$$

---

## Tài liệu

[1] Lê Anh Vinh (chủ biên), *Định Hướng Bồi Dưỡng Học Sinh Năng Khiếu Toán - Đại Số*.  
[2] Nguyễn Tài Chung, *Chuyên Khảo Phương Trình Hàm*.  
[3] Titu Andreescu, Iurie Boreico, Oleg Mushkarov, and Nikolai Nikolov, *Topics in Functional Equations – 3rd Edition*.  
[4] Diễn đàn *Art of Problem Solving*.  
[5] Nhóm *Hướng tới Olympic Toán VN*.
