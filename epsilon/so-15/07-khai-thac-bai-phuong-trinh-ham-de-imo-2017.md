---
layout: epsilon_article
issue_slug: "so-15"
slug: "07-khai-thac-bai-phuong-trinh-ham-de-imo-2017"
section: "Toán học & Olympic"
title: "Khai thác bài phương trình hàm đề IMO 2017"
author: "Nguyễn Thế Anh"
pages: "48–55"
year: 2019
lang: vi
permalink: /epsilon/so-15/khai-thac-bai-phuong-trinh-ham-de-imo-2017/
---

*Nguyễn Thế Anh (Giáo viên THPT Nguyễn Hiếu Tự, Vĩnh Long)*

Trong các kỳ thi IMO 2017 diễn ra tại thành phố Rio de Janeiro, Brazil có bài toán phương trình hàm rất lý thú của tác giả Dorlir Ahmeti đến từ Albania. Trong bài viết này, chúng tôi xin gửi đến bạn đọc các cách tiếp cận lời giải và hướng phát triển bài toán; từ đó, tạo ra góc nhìn mới về các vấn đề khác trong kỳ thi IMO. Dưới đây là nội dung bài toán đó.

**Bài toán 1. (IMO 2017)** *Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thoả mãn*

$$f(f(x)f(y)) + f(x + y) = f(xy) \tag{1}$$

*với mọi $$x, y \in \mathbb{R}$$.*

**Phân tích.** Giả sử tồn tại hàm $$f$$ thoả mãn bài toán. Nếu $$f(0) = 0$$ thì thay $$y = 0$$ vào (1), ta có

$$f(f(0)f(x)) + f(x) = f(0) \Rightarrow f(x) = 0, \quad \forall x \in \mathbb{R}.$$

Nếu $$f(0) \neq 0$$, thay $$x = y = 0$$ vào (1), ta có

$$f(f(0)^2) + f(0) = f(0)$$

nên $$f(f(0)^2) = 0$$. Lúc đó $$\exists c \in \mathbb{R}$$ sao cho $$c = (f(0))^2$$ mà $$f(c) = 0$$. Giả sử $$c \neq 1$$, thay $$x = \frac{c}{c-1}$$; $$y = c$$ vào (1) ta được

$$\begin{aligned}
f\left(f\left(\frac{c}{c-1}\right)f(c)\right) + f\left(\frac{c}{c-1} + c\right) &= f\left(\frac{c}{c-1} \cdot c\right) \\
\Leftrightarrow f(0) + f\left(\frac{c^2}{c-1}\right) &= f\left(\frac{c^2}{c-1}\right)
\end{aligned}$$

Suy ra $$f(0) = 0$$ (vô lý) nên $$c = 1 = (f(0))^2$$ và $$f(1) = 0$$. Đến đây ta có một số hướng giải như sau:

**Lời giải 1.** Ở đây điểm nhấn trong cách trình bày này là tập trung sử dụng cách biến đổi khéo léo từ việc thay thế $$x, y$$.

Chú ý rằng nếu hàm số $$f(x)$$ thỏa mãn đề bài thì $$-f(x)$$ cũng thế. Do đó, ta có thể giả sử $$f(0) \leqslant 0$$ và vì thế nên $$f(0) = -1$$.

- Thay $$y = 1$$ vào (1) ta có $$f(x + 1) = f(x) - 1$$.
- Thay $$y = 0$$ vào (1) ta có $$f(f(x)) = 1 - f(x)$$, nên

$$f(f(f(x))) = 1 - f(f(x)) = f(x).$$

Theo quy nạp thì $$f(x + n) = f(x) - n$$ với mọi $$x \in \mathbb{R}$$ và $$n \in \mathbb{Z}$$. Suy ra $$f(n) = 1 - n$$, $$\forall n \in \mathbb{Z}$$. Ta có $$f(1 - f(x)) = f(f(f(x))) = f(x)$$ nên $$f(-f(x)) = 1 + f(x)$$.

- Thay $$y = 2$$, ta có $$f(-f(x)) + f(x + 2) = f(2x)$$ nên $$f(2x) = 2f(x) - 1$$.
- Thay $$y = -1$$, ta có $$f(2f(x)) + f(x - 1) = f(-x)$$ nên

$$2f(f(x)) - 1 + f(x) + 1 = f(-x) \Rightarrow f(-x) = 2 - f(x) = -f(x + 2).$$

Suy ra $$f(-x)f(-y) = f(x + 2)f(y + 2)$$.

- Trong (1), lại thay $$(x, y) \to (-x, -y)$$ thì

$$f(f(-x)f(-y)) = f(xy) - f(-x - y) = f(xy) + f(x + y) - 2.$$

- Trong (1), thay $$(x, y) \to (x + 2, y + 2)$$ ta có

$$f(f(x + 2)f(y + 2)) = f(xy + 2x + 2y + 4) - f(x + y + 4) = f(xy + 2x + 2y) - f(x + y).$$

Suy ra

$$f(xy) + 2f(x + y) - 2 = f(xy + 2x + 2y) \Rightarrow f(xy) + f(2x + 2y) - 1 = f(xy + 2x + 2y).$$

Dễ thấy với mọi $$u, v \in \mathbb{R}$$, tồn tại $$x, y \in \mathbb{R}$$ và $$n \in \mathbb{Z}$$ để cho $$xy = u$$, $$2x + 2y + n = v$$ nên

$$\begin{aligned}
f(u) + f(v - n) - 1 &= f(u + v - n) \\
\Leftrightarrow f(u) + f(v) + n - 1 &= f(u + v) + n \\
\Leftrightarrow f(u) + f(v) - 1 &= f(u + v).
\end{aligned}$$

Thay $$(u, v) \to (f(x), x)$$, ta được $$f(f(x) + x) = f(f(x)) + f(x) - 1 = 0$$ nên $$f(x) = 1 - x$$, $$\forall x$$. Tương tự thì $$f(x) = x - 1$$ cũng thỏa mãn. Vậy nên có tất cả ba hàm số thỏa mãn đề bài là

$$f(x) \equiv 0, \quad f(x) = 1 - x, \quad f(x) = x - 1, \quad \forall x \in \mathbb{R}.$$

**Lời giải 2.** Hướng giải dùng tính đơn ánh.

Không mất tính tổng quát, ta giả sử $$f(0) = -1$$ thì $$f(x + 1) = f(x) - 1$$. Ta cần chứng minh $$f$$ là đơn ánh.

Thật vậy, giả sử $$f(a) = f(b)$$ lúc đó theo đẳng thức trên, ta cũng có $$f(a - 1) = f(b - 1)$$ và vì thế nên nếu cặp $$(a, b)$$ thỏa mãn thì $$(a - 1, b - 1)$$ cũng thế. Như vậy thì số $$a, b$$ có thể chọn cho nhỏ tùy ý và ở đây ta cho $$a < 1$$. Khi đó, tồn tại $$r, s \in \mathbb{R}$$ sao cho $$rs + 1 = a$$, $$r + s = b$$. Hệ này có nghiệm vì khi rút $$s$$ theo $$r$$, ta có $$r^2 - br + a - 1 = 0$$ với $$\Delta = b^2 - 4(a - 1) > 0$$.

Thay $$x = s$$, $$y = r$$ vào (1), ta có $$f(f(s)f(r)) + f(s + r) = f(sr)$$. Suy ra

$$\begin{aligned}
f(f(s)f(r)) + f(b) &= f(a - 1) = f(a) + 1 = f(b) + 1 \\
\Rightarrow f(f(s)f(r)) &= 1 \\
\Rightarrow f(f(s)f(r) + 1) &= 0 \\
\Rightarrow f(s)f(r) + 1 &= 1 \\
\Rightarrow f(s)f(r) &= 0.
\end{aligned}$$

Đến đây suy ra $$f(s) = 0$$ hoặc $$f(r) = 0$$ hay $$s = 1$$ hoặc $$r = 1$$. Trong cả hai trường hợp, ta đều có $$a = b$$ nên suy ra $$f$$ là đơn ánh. Thay $$y = -x$$ vào (1), ta có

$$\begin{aligned}
f(f(x)f(-x)) - 1 &= f(-x^2) = f(-x^2 + 1) - 1 \\
\Rightarrow f(f(x)f(-x)) &= f(-x^2 + 1) \\
\Rightarrow f(x)f(-x) &= -x^2 + 1.
\end{aligned}$$

Thay $$y = 1 - x$$ vào (1), ta có

$$\begin{aligned}
f(f(x)f(1 - x)) &= f(x(1 - x)) \\
\Rightarrow f(x)f(1 - x) &= x(1 - x) = x - x^2 \\
\Rightarrow f(x)(1 + f(-x)) &= x(1 - x) = x - x^2 \\
\Rightarrow f(x) + f(x)f(-x) &= x(1 - x) = x - x^2.
\end{aligned}$$

Từ hai đẳng thức trên, ta có $$f(x) - x^2 + 1 = x - x^2 \Rightarrow f(x) = x - 1$$. Trường hợp $$f(0) = 1$$ làm tương tự ta có $$f(x) = 1 - x$$. Vậy nghiệm của bài toán là

$$f(x) = 0, \quad f(x) = x - 1, \quad f(x) = 1 - x.$$

**Nhận xét.** Ở vế trái biểu thức $$f(f(x)f(y))$$ của (1). Ta bỏ đi $$f(y)$$ nhằm giảm bớt trường hợp cho $$f(0)$$. Một điều lý thú là cách giải quyết vẫn như bài toán 1. Từ đó ta có Bài toán sau.

**Bài toán 2.** *Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thoả mãn*

$$f(f(x)) + f(x + y) = f(xy) \tag{2}$$

*với mọi $$x, y \in \mathbb{R}$$.*

**Lời giải.** Giả sử tồn tại hàm $$f$$ thoả mãn bài toán. Thay $$x = y = 0$$ vào (2), ta có

$$f(f(0)) + f(0) = f(0).$$

Nếu $$f(0) = 0$$ thì thay $$x = 0$$ vào (2), ta có

$$f(f(0)) + f(y) = f(0) \Rightarrow f(y) = 0, \quad \forall y \in \mathbb{R}.$$

Nếu $$f(0) \neq 0$$ thì $$f(f(0)) = 0$$, lúc đó $$\exists c \in \mathbb{R}$$ sao cho $$c = f(0)$$ mà $$f(c) = 0$$. Giả sử $$c \neq 1$$, thay $$x = c$$; $$y = \frac{c}{c-1}$$ vào (2) ta có

$$\begin{aligned}
f(f(c)) + f\left(\frac{c}{c-1} + c\right) &= f\left(\frac{c}{c-1} \cdot c\right) \\
\Leftrightarrow f(0) + f\left(\frac{c^2}{c-1}\right) &= f\left(\frac{c^2}{c-1}\right)
\end{aligned}$$

Suy ra $$f(0) = 0$$ (vô lý), do đó $$c = 1 = f(0)$$ và $$f(1) = 0$$, thay $$x = 1$$ vào (2), ta có

$$f(f(1)) + f(y + 1) = f(y) \Leftrightarrow 1 + f(y + 1) = f(y).$$

Giả sử $$f(a) = f(b)$$ với $$a < 1$$, lúc đó tương tự cách giải bài gốc thì $$\exists r, s \in \mathbb{R}$$ sao cho $$rs + 1 = a$$, $$r + s = b$$. Thay $$x = s$$, $$y = r$$ vào (2), ta có

$$\begin{aligned}
f(f(s)) + f(b) &= f(a - 1) = f(a) + 1 = f(b) + 1 \\
\Rightarrow f(f(s)) &= 1 \\
\Rightarrow f(f(s) + 1) &= 0 \\
\Rightarrow f(s) + 1 &= 1 \\
\Rightarrow f(s) &= 0 \Rightarrow s = 1.
\end{aligned}$$

Do đó $$a = b$$ suy ra $$f$$ là đơn ánh. Thay $$y = 0$$ vào (2), ta có

$$\begin{aligned}
f(f(x)) + f(x) &= f(0) \\
\Rightarrow f(f(x)) &= 1 - f(x) \\
\Rightarrow f(1 - f(x)) &= f(f(f(x))) = 1 - f(f(x)) = f(x) \\
\Rightarrow 1 - f(x) &= x \\
\Rightarrow f(x) &= -x + 1.
\end{aligned}$$

Thế $$f(x) = -x + 1$$ vào (2), ta có $$f(x) = -x + 1$$ không thoả mãn (2). Vậy nghiệm của bài toán là: $$f(x) = 0$$.

**Nhận xét.** Ở vế trái biểu thức $$f(f(x)f(y))$$ của (1), ta bỏ đi $$f(x)$$ nhằm giảm bớt trường hợp cho $$f(0)$$. Một điều lý thú là cách giải quyết vẫn như bài toán 1 khi thay đổi miền xác định và miền giá trị thành $$f : [0; 1] \to [0; 1]$$.

**Bài toán 3.** *Tìm tất cả các hàm số $$f : [0; 1] \to [0; 1]$$ thoả mãn*

$$f(f(x)^2) + f(x + y) = f(xy) \tag{3}$$

*với mọi $$x, y \in [0; 1]$$.*

**Lời giải.** Giả sử tồn tại hàm $$f$$ thoả mãn bài toán. Thay $$x = y = 0$$ vào (3), ta có

$$f(f(0)^2) + f(0) = f(0).$$

Nếu $$f(0) = 0$$ thì thay $$y = 0$$ vào (3), ta có

$$f(f(0)^2) + f(x) = f(0) \Rightarrow f(x) = 0, \quad \forall x \in [0; 1].$$

Nếu $$f(0) \neq 0$$ thì $$f(f(0)^2) = 0$$ nên $$\exists c \in \mathbb{R}$$ sao cho $$c = (f(0))^2$$ mà $$f(c) = 0$$. Giả sử $$c \neq 1$$, thay $$x = c$$; $$y = \frac{c}{c-1}$$ vào (3) ta có

$$\begin{aligned}
f(f(c)^2) + f\left(\frac{c}{c-1} + c\right) &= f\left(\frac{c}{c-1} \cdot c\right) \\
\Leftrightarrow f(0) + f\left(\frac{c^2}{c-1}\right) &= f\left(\frac{c^2}{c-1}\right)
\end{aligned}$$

Suy ra $$f(0) = 0$$, vô lý nên $$c = 1 = (f(0))^2 \Rightarrow f(0) = 1$$ và $$f(1) = 0$$, thay $$x = 1$$ vào (3), ta có

$$f(f(1)^2) + f(1 + y) = f(y) \Leftrightarrow 1 + f(y + 1) = f(y).$$

Giả sử $$f(a) = f(b)$$ lúc đó $$\exists r, s \in \mathbb{R}$$ sao cho $$rs + 1 = a$$, $$r + s = b$$. Thay $$x = s$$, $$y = r$$ vào (3), ta có

$$\begin{aligned}
f(f(s)^2) + f(b) &= f(a - 1) = f(a) + 1 = f(b) + 1 \\
\Rightarrow f(f(s)^2) &= 1 \\
\Rightarrow f(f(s)^2 + 1) &= 0 \\
\Rightarrow f(s)^2 + 1 &= 1 \\
\Rightarrow f(s) &= 0 \Rightarrow s = 1.
\end{aligned}$$

Do đó $$a = b$$ suy ra $$f$$ là đơn ánh. Thay $$y = 1 - x$$ vào (3), ta có

$$f(f(x)^2) = f(x(1 - x)) \Rightarrow f(x)^2 = x(1 - x) = x - x^2 \Rightarrow f(x) = \sqrt{x - x^2}.$$

Thế $$f(x) = \sqrt{x - x^2}$$ vào (3), ta có $$f(x) = \sqrt{x - x^2}$$ không thoả mãn (3).

Vậy nghiệm của bài toán là $$f(x) = 0$$.

**Bài toán 4.** *Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thoả mãn*

$$f(f(x)f(y)^2) + f(x + y) = f(xy) \tag{4}$$

*với mọi $$x, y \in \mathbb{R}$$.*

**Lời giải.** Giả sử tồn tại hàm $$f$$ thoả mãn bài toán. Thay $$x = y = 0$$ vào (4), ta có

$$f(f(0)^3) + f(0) = f(0).$$

Nếu $$f(0) = 0$$ thì thay $$y = 0$$ vào (4), ta có

$$f(f(x)f(0)^2) + f(x) = f(0) \Rightarrow f(x) = 0, \quad \forall x \in \mathbb{R}.$$

Nếu $$f(0) \neq 0$$ thì $$f(f(0)^3) = 0$$ nên $$\exists c \in \mathbb{R}$$ sao cho $$c = (f(0))^3$$ mà $$f(c) = 0$$. Giả sử $$c \neq 1$$, thay $$x = c$$; $$y = \frac{c}{c-1}$$ vào (4) ta có

$$\begin{aligned}
f\left(f(c)f\left(\frac{c}{c-1}\right)^2\right) + f\left(\frac{c}{c-1} + c\right) &= f\left(\frac{c}{c-1} \cdot c\right) \\
\Leftrightarrow f(0) + f\left(\frac{c^2}{c-1}\right) &= f\left(\frac{c^2}{c-1}\right)
\end{aligned}$$

Suy ra $$f(0) = 0$$ (vô lý) nên $$c = 1 = (f(0))^3 \Rightarrow f(0) = 1$$ và $$f(1) = 0$$, thay $$y = 1$$ vào (4), ta có

$$f(f(x)f(1)^2) + f(1 + x) = f(x) \Leftrightarrow 1 + f(x + 1) = f(x).$$

Giả sử $$f(a) = f(b)$$ lúc đó $$\exists r, s \in \mathbb{R}$$ sao cho $$rs + 1 = a$$, $$r + s = b$$. Thay $$x = s$$, $$y = r$$ vào (4), ta có

$$\begin{aligned}
f(f(s)f(r)^2) + f(b) &= f(a - 1) = f(a) + 1 = f(b) + 1 \\
\Rightarrow f(f(s)f(r)^2) &= 1 \\
\Rightarrow f(f(s)f(r)^2 + 1) &= 0 \\
\Rightarrow f(s)f(r)^2 + 1 &= 1.
\end{aligned}$$

Suy ra $$f(s) = 0$$ hoặc $$f(r)^2 = 0$$ nên $$s = 1$$ hoặc $$r = 1$$. Do đó $$a = b$$ suy ra $$f$$ là đơn ánh. Thay $$y = 0$$ vào (4), ta có

$$\begin{aligned}
f(f(x)) + f(x) &= f(0) \\
\Rightarrow f(f(x)) &= 1 - f(x) \\
\Rightarrow f(1 - f(x)) &= f(f(f(x))) = 1 - f(f(x)) = f(x) \\
\Rightarrow 1 - f(x) &= x \\
\Rightarrow f(x) &= -x + 1.
\end{aligned}$$

Thế $$f(x) = -x + 1$$ vào (4), ta có $$f(x) = -x + 1$$ không thoả mãn (4). Vậy nghiệm của bài toán là: $$f(x) = 0$$.

**Nhận xét.** Tổng quát khi thay 2 bởi số nguyên dương chẵn bất kỳ, ta có bài toán sau.

**Bài toán 5.** *Với $$k$$ là số nguyên dương cho trước, tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thoả mãn*

$$f(f(x)^{2k} f(y)) + f(x + y) = f(xy)$$

*với mọi $$x, y \in \mathbb{R}$$.*

Lời giải bài toán này được thực hiện hoàn toàn tương tự như trường hợp mũ 2, ứng với $$k = 1$$.

Cuối cùng, ta xét một bài tương tự với bài toán ban đầu nhưng lời giải khó hơn nhiều. Đề bài cụ thể như sau (lời giải của thành viên pco trên diễn đàn artofproblemsolving.com).

**Bài toán 6.** *Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thoả mãn*

$$f(f(x)f(y)) = f(x + y) + f(xy)$$

*với mọi $$x, y \in \mathbb{R}$$.*

**Lời giải.** Nếu $$f(0) = 0$$, thay $$y = 0$$ vào đề bài, ta có $$f(0) = f(x) + f(0) \Rightarrow f(x) \equiv 0$$, $$\forall x$$. Giả sử rằng $$f(0) = a > 0$$. Ta sẽ lần lượt chứng minh các khẳng định sau:

1. Đặt $$D = \{x \mid f(x) = f(-x)\}$$ thì $$x, y \in D \Rightarrow x + y \in D$$.

   Thật vậy, $$0 \in D$$, $$x \in D \Rightarrow -x \in D$$. Trong giả thiết, thay $$(x, y) \to (-x, -y)$$, ta có

   $$f(x + y) + f(xy) = f(f(x)f(y)) = f(f(-x)f(-y)) = f(-x - y) + f(xy).$$

   Suy ra $$f(x + y) = f(-x - y)$$ nên $$x + y \in D$$.

2. Nếu tồn tại $$u, v \in \mathbb{R}$$ sao cho $$f(u) = f(v)$$ thì $$u - v \in D$$.

   Thật vậy, lần lượt thay $$(x, y) \to (u, 1), (v, 1)$$, ta có $$f(u + 1) = f(v + 1)$$. Do đó, bằng quy nạp, ta thu được $$f(u + n) = f(v + n)$$ với mọi $$n \in \mathbb{Z}^+$$.

   - Thay $$(x, y) \to (u, n), (v, n)$$ rồi so sánh, ta có $$f(nu) = f(nv)$$, $$\forall n \in \mathbb{Z}^+$$.
   - Thay $$(x, y) \to (u, u), (v, v)$$ rồi so sánh, ta có $$f(u^2) = f(v^2)$$.
   - Thay $$(x, y) \to (u + 1, -1), (v + 1, -1)$$ rồi so sánh, ta có $$f(-u - 1) = f(-v - 1)$$. Suy ra $$f(-u) = f(-v)$$ nên $$f(u + n) = f(v + n)$$ đúng với mọi $$n \in \mathbb{Z}$$.
   - Thay $$(x, y) \to (u, -v), (v, -v)$$ rồi so sánh, ta có

     $$f(u - v) + f(-uv) = a + f(-v^2).$$

   - Thay $$(x, y) \to (v, -u), (u, -u)$$ rồi so sánh, ta có

     $$f(v - u) + f(-uv) = a + f(-u^2).$$

   Chú ý rằng, ta cũng có $$f(-u^2) = f(-v^2)$$ nên $$f(u - v) = f(v - u) \Rightarrow u - v \in D$$.

3. $$f(n + 2) = f(n)$$ với mọi $$n \in \mathbb{Z}$$.

   Thật vậy, đặt $$d = u - v \in D$$. Giả sử rằng $$f$$ không đơn ánh, tức là tồn tại cặp $$(u, v)$$ để $$f(u) = f(v)$$ nhưng $$u \neq v$$, tương ứng $$d \neq 0$$. Ta có $$f(d) = f(-d)$$ và $$f(d + 1) = f(-d + 1)$$.

   - Thay $$(x, y) \to \left(\frac{1}{d} - 1, -d + 1\right), \left(\frac{1}{d} - 1, d + 1\right)$$ rồi so sánh, ta có $$f\left(d + \frac{1}{d} - 2\right) = f\left(d + \frac{1}{d}\right)$$. Suy ra $$2 \in D$$. Để ý rằng $$f(2) = f(-2)$$ nên $$f(n + 4) = f(n)$$. Do đó $$f(5) = f(1)$$.
   - Thay $$(x, y) \to \left(\frac{1}{4}, 5\right), \left(\frac{1}{4}, 1\right)$$ rồi so sánh, ta có $$f\left(5 + \frac{1}{4}\right) = f\left(\frac{1}{4}\right)$$ nên $$5 \in D$$. Vì tính "cộng tính" của tập $$D$$ nên $$5 \in D$$, $$2 \in D$$ chứng tỏ $$1 \in D$$. Suy ra $$f(1) = f(-1)$$.

   Từ đó suy ra $$f(n + 2) = f(n)$$, $$\forall n \in \mathbb{Z}$$.

4. $$\mathbb{Q} \subset D$$ và $$f(x) = a$$, $$\forall x \in \mathbb{Q}$$.

   Xét số nguyên dương $$n$$, thay $$(x, y) \to \left(1 - \frac{1}{n}, n - 1\right), \left(1 - \frac{1}{n}, n + 1\right)$$ rồi so sánh, ta có $$f\left(n + \frac{1}{n} - 2\right) = f\left(n - \frac{1}{n} + 2\right)$$ nên $$\frac{2}{n} - 4 \in D$$ (vì $$2 \in D$$ nên dễ chứng minh được $$\frac{2}{n} \in D$$ và mọi số hữu tỷ $$\frac{p}{q} \in D$$). Do đó $$\mathbb{Q} \subset D$$.

   Xét $$x_0 \in \mathbb{Q}$$ thì thay $$(x, y) \to \left(\frac{x_0}{2}, \frac{x_0}{2}\right), \left(\frac{x_0}{2}, -\frac{x_0}{2}\right)$$ rồi so sánh, ta được $$f(x_0) = a$$.

5. $$f$$ là đơn ánh trên $$\mathbb{R}$$.

   Theo trên thì $$f(1) = a$$. Thay $$(x, y) \to (x - 1, 0), (x - 1, 1)$$ rồi so sánh, ta có $$f(x) = a$$, $$\forall x$$. Thử lại thấy không thỏa. Do đó, không tồn tại hàm "không đơn ánh" nào thỏa mãn đề bài. Suy ra $$f$$ đơn ánh.

6. $$a = 1$$.

   Tiếp theo,

   - Thay $$(x, y) \to (0, 0)$$, ta có $$f(a^2) = 2a$$.
   - Thay $$(x, y) \to (a^2, a^2)$$, ta có $$f(a^4) = 2a = f(a^2)$$. Suy ra $$a^4 = a^2 \Rightarrow a = 1$$.

7. $$f(x) = x + 1$$ với mọi $$x \in \mathbb{R}$$.

   - Thay $$(x, y) \to (0, -1), (1, -1)$$ và sử dụng tính đơn ánh, ta có $$f(-1)[f(1) - f(0)] = 0$$ nên $$f(-1) = 0$$.
   - Thay $$(x, y) \to (x, -x - 1)$$, ta có $$f(x)f(-x - 1) = -x(x + 1)$$.
   - Thay $$(x, y) \to (-x, -1)$$ ta có $$f(-x - 1) = 1 - f(x)$$.

   Suy ra $$f(x)(1 - f(x)) = -x(x + 1)$$ hay

   $$[f(x) - x - 1][f(x) + x] = 0.$$

   Do đó với mọi $$x \in \mathbb{R}$$ thì $$f(x) = x + 1$$ hoặc $$f(x) = -x$$. Tuy nhiên, giả sử có $$x_0$$ để $$f(x_0) = -x_0$$ thì thay $$(x, y) \to (x_0, x_0)$$, ta có $$f(2x_0) = 0 \Rightarrow x_0 = -\frac{1}{2}$$ và $$f\left(-\frac{1}{2}\right) = \frac{1}{2} = -\frac{1}{2} + 1$$ vẫn thỏa mãn $$f(x) = x + 1$$.

8. Nếu $$a < 0$$ thì $$f(x) = -x - 1$$.

   Ta thấy rằng nếu $$f(x)$$ thỏa mãn thì $$-f(x)$$ cũng thỏa nên ở trên ta đã có $$f(x) = x + 1$$ ứng với $$a > 0$$ thì cũng sẽ có $$f(x) = -x - 1$$ ứng với $$a < 0$$.

Vậy tất cả các hàm thỏa mãn đề bài là $$f(x) \equiv 0$$, $$f(x) = x + 1$$, $$f(x) = -x - 1$$, $$\forall x \in \mathbb{R}$$.
