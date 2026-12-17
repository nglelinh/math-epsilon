---
layout: epsilon_article
issue_slug: "so-19"
slug: "13-xung-quanh-bai-toan-phuong-trinh-ham-trong-de-thi-vmo-2020-2021"
section: "Toán học & Olympic"
title: "Xung quanh bài toán Phương trình hàm trong đề thi VMO 2020 - 2021"
author: "Võ Quốc Bá Cẩn"
pages: "99–114"
year: 2021
lang: vi
permalink: /epsilon/so-19/xung-quanh-bai-toan-phuong-trinh-ham-trong-de-thi-vmo-2020-2021/
---

*Võ Quốc Bá Cẩn*

Trong đề thi VMO 2020 – 2021, ngày thứ nhất, có bài toán phương trình hàm sau.

**Bài toán 1.** *Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn*

$$f(x)f(y) = f(xy - 1) + xf(y) + yf(x), \qquad \forall x, y \in \mathbb{R}. \tag{1}$$

Lời giải của chúng tôi cho bài toán này như sau.

**Lời giải.** Đặt $$a = f(1)$$. Thay $$y = 1$$ vào phương trình $$(1)$$, ta được

$$(a - 1)f(x) = f(x - 1) + ax, \qquad \forall x \in \mathbb{R}. \tag{2}$$

Nếu $$a = 1$$ thì ta có $$f(x - 1) = -x$$ với mọi số thực $$x$$, từ đó $$f(x) = -x - 1$$ với mọi số thực $$x$$. Tuy nhiên, khi thử lại, hàm này không thỏa mãn các yêu cầu bài toán. Do đó $$a \neq 1$$.

Từ phương trình $$(2)$$, ta dễ dàng tính được $$f(2) = \frac{3a}{a - 1}$$ và $$f(3) = \frac{3a^2}{(a - 1)^2}$$. Thay $$x = y = 2$$ vào phương trình $$(1)$$, ta được $$(f(2))^2 = f(3) + 4f(2)$$, hay

$$\left(\frac{3a}{a - 1}\right)^2 = \frac{3a^2}{(a - 1)^2} + \frac{12a}{a - 1}.$$

Giải phương trình trên, ta được $$a = 0$$ hoặc $$a = 2$$.

- **Trường hợp 1:** $$a = 2$$. Khi đó, phương trình $$(2)$$ có thể được viết lại thành

$$f(x) = f(x - 1) + 2x, \qquad \forall x \in \mathbb{R}.$$

Từ đó $$f(0) = 0$$. Ngoài ra, phương trình $$(1)$$ có thể được viết lại thành

$$f(x)f(y) = f(xy) - 2xy + xf(y) + yf(x), \qquad \forall x, y \in \mathbb{R}. \tag{3}$$

Thay $$y = \frac{1}{x} + 1$$ với $$x \neq 0$$ vào phương trình trên, ta được

$$f(x)\left[f\left(\frac{1}{x}\right) + \frac{2}{x} + 2\right] = f(x + 1) - 2x - 2 + x\left[f\left(\frac{1}{x}\right) + \frac{2}{x} + 2\right] + \left(\frac{1}{x} + 1\right)f(x),$$

hay

$$f(x)f\left(\frac{1}{x}\right) + \frac{1}{x}f(x) = 2x + 2 + xf\left(\frac{1}{x}\right), \qquad \forall x \neq 0.$$

Thay $$y = \frac{1}{x}$$ với $$x \neq 0$$ vào phương trình $$(3)$$, ta được

$$f(x)f\left(\frac{1}{x}\right) = xf\left(\frac{1}{x}\right) + \frac{1}{x}f(x), \qquad \forall x \neq 0.$$

Kết hợp với kết quả trên, ta được $$x^2 f(x) = 2x + 2$$ với mọi số thực $$x \neq 0$$. Từ đó $$f(x) = x^2 + x$$ với mọi số thực $$x \neq 0$$. Mà $$f(0) = 0$$ nên ta có $$f(x) = x^2 + x$$ với mọi số thực $$x$$. Hàm này thỏa mãn các yêu cầu bài toán.

- **Trường hợp 2:** $$a = 0$$. Khi đó, phương trình $$(2)$$ có thể được viết lại thành

$$f(x) = -f(x - 1), \qquad \forall x \in \mathbb{R}.$$

Từ đó $$f(0) = 0$$ và $$f(-1) = 0$$. Ngoài ra, phương trình $$(1)$$ có thể được viết lại thành

$$f(x)f(y) = -f(xy) + xf(y) + yf(x), \qquad \forall x, y \in \mathbb{R}. \tag{4}$$

Thay $$y = \frac{1}{x} + 1$$ với $$x \neq 0$$ vào phương trình trên, ta được

$$-f(x)f\left(\frac{1}{x}\right) = -f(x + 1) - xf\left(\frac{1}{x}\right) + \left(\frac{1}{x} + 1\right)f(x),$$

hay

$$-f(x)f\left(\frac{1}{x}\right) = -xf\left(\frac{1}{x}\right) + \left(\frac{1}{x} + 2\right)f(x), \qquad \forall x \neq 0.$$

Thay $$y = \frac{1}{x}$$ với $$x \neq 0$$ vào phương trình $$(4)$$, ta được

$$f(x)f\left(\frac{1}{x}\right) = xf\left(\frac{1}{x}\right) + \frac{1}{x}f(x), \qquad \forall x \neq 0.$$

Kết hợp hai kết quả trên lại, ta được $$(x^2 + 2)f(x) = 0$$ với mọi số thực $$x \neq 0$$. Từ đó $$f(x) = 0$$ với mọi số thực $$x \notin \{0, -1\}$$. Mà $$f(0) = f(-1) = 0$$ nên ta có $$f(x) = 0$$ với mọi số thực $$x$$. Hàm này thỏa mãn các yêu cầu bài toán.

Tóm lại, có hai hàm số thỏa mãn yêu cầu là $$f(x) = 0$$ và $$f(x) = x^2 + x$$.

Có thể thấy ý tưởng chính của lời giải là thiết lập một mối quan hệ "kiểu truy hồi" giữa $$f(x - 1)$$ và $$f(x)$$ để từ đó tính được giá trị của hàm số tại mọi điểm nguyên theo một tham số nào đó (chẳng hạn, trong bài toán này ta tính theo $$a = f(1)$$). Sau đó, bằng phép thế thích hợp, ta tìm được giá trị của tham số và thiết lập được những hệ thức quan trọng giúp ích cho việc giải bài toán.

Sử dụng ý tưởng này, ta có thể giải được nhiều bài toán phương trình hàm hay và khó trong các đề thi Olympic Toán. Chúng ta hãy cùng xem xét các bài toán sau.

**Bài toán 2 (IMO Shortlist, 2005).** *Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn*

$$f(x + y) + f(x)f(y) = f(xy) + 2xy + 1, \qquad \forall x, y \in \mathbb{R}. \tag{1}$$

**Lời giải.** Đặt $$a = f(1)$$. Thay $$y = 1$$ phương trình $$(1)$$, ta được

$$f(x + 1) = (1 - a)f(x) + 2x + 1, \qquad \forall x \in \mathbb{R}. \tag{2}$$

Từ đây, ta dễ dàng tính được $$f(2) = -a^2 + a + 3$$. Mặt khác, bằng cách thay $$x = y = 2$$ vào phương trình $$(1)$$, ta lại có $$(f(2))^2 = 9$$. Do đó $$(-a^2 + a + 3)^2 = 9$$, hay $$a \in \{-2, 0, 1, 3\}$$.

- **Trường hợp 1:** $$a = 1$$. Hệ thức $$(2)$$ có thể được viết lại thành $$f(x + 1) = 2x + 1$$ với mọi số thực $$x$$. Từ đó $$f(x) = 2(x - 1) = 2x - 1$$ với mọi số thực $$x$$. Thử lại, ta thấy thỏa mãn.
- **Trường hợp 2:** $$a = 0$$. Hệ thức $$(2)$$ có thể được viết lại thành

$$f(x + 1) = f(x) + 2x + 1, \qquad \forall x \in \mathbb{R}. \tag{2'}$$

Thay $$y$$ bởi $$y + 1$$ vào phương trình $$(1)$$ rồi sử dụng hệ thức $$(2')$$, ta được

$$f(x + y) + 2(x + y) + 1 + f(x)\left[f(y) + 2y + 1\right] = f(xy + x) + 2(xy + x) + 1, \qquad \forall x, y \in \mathbb{R}.$$

Đối chiếu kết quả này với chính phương trình $$(1)$$, ta được

$$f(xy + x) = (2y + 1)f(x) + f(xy) + 2y + 1, \qquad \forall x, y \in \mathbb{R}.$$

Thay $$y = \frac{1}{x}$$ với $$x \neq 0$$ vào phương trình trên và sử dụng hệ thức $$(2')$$, ta được

$$\left(\frac{2}{x} + 1\right)f(x) + \frac{2}{x} + 1 = f(x + 1) = f(x) + 2x + 1,$$

từ đó $$f(x) = x^2 - 1$$ với mọi $$x \neq 0$$. Mặt khác, từ $$(2')$$, ta cũng dễ thấy $$f(0) = -1 = 0^2 - 1$$ nên $$f(x) = x^2 - 1$$ với mọi số thực $$x$$. Thử lại, ta thấy thỏa mãn.

- **Trường hợp 3:** $$a = -2$$. Hệ thức $$(2)$$ có thể được viết lại thành

$$f(x + 1) = 3f(x) + 2x + 1, \qquad \forall x \in \mathbb{R}. \tag{2''}$$

Thay $$y$$ bởi $$y + 1$$ vào phương trình $$(1)$$ rồi sử dụng hệ thức $$(2'')$$, ta được

$$3f(x + y) + 2(x + y) + 1 + f(x)\left[3f(y) + 2y + 1\right] = f(xy + x) + 2(xy + x) + 1, \qquad \forall x, y \in \mathbb{R}.$$

Đối chiếu kết quả này với chính phương trình $$(1)$$, ta được

$$f(xy + x) = (2y + 1)f(x) + 3f(xy) + 4xy + 2y + 3, \qquad \forall x, y \in \mathbb{R}.$$

Thay $$y = \frac{1}{x}$$ với $$x \notin \{0, 1\}$$ vào phương trình trên và sử dụng hệ thức $$(2'')$$, ta được

$$\left(\frac{2}{x} + 1\right)f(x) + \frac{2}{x} + 1 = f(x + 1) = 3f(x) + 2x + 1,$$

từ đó $$f(x) = -x - 1$$ với mọi số thực $$x \notin \{0, 1\}$$. Mặt khác, từ $$(2'')$$, dễ thấy $$f(0) = -1 = -0 - 1$$. Ngoài ra, ta cũng có $$f(1) = -2 = -1 - 1$$ nên $$f(x) = -x - 1$$ với mọi số thực $$x$$. Thử lại, ta thấy hàm này thỏa mãn các yêu cầu bài toán.

- **Trường hợp 4:** $$a = 3$$. Hệ thức $$(2)$$ có thể được viết lại thành

$$f(x + 1) = -2f(x) + 2x + 1, \qquad \forall x \in \mathbb{R}. \tag{2'''}$$

Thay $$y$$ bởi $$y + 1$$ vào phương trình $$(1)$$ rồi sử dụng hệ thức $$(2''')$$, ta được

$$-2f(x + y) + 2(x + y) + 1 + f(x)\left[-2f(y) + 2y + 1\right] = f(xy + x) + 2(xy + x) + 1, \qquad \forall x, y \in \mathbb{R}.$$

Đối chiếu kết quả này với chính phương trình $$(1)$$, ta được

$$f(xy + x) = (2y + 1)f(x) - 2f(xy) - 6xy + 2y - 2, \qquad \forall x, y \in \mathbb{R}.$$

Thay $$y = \frac{1}{x}$$ với $$x \notin \left\{0, -\frac{2}{3}\right\}$$ vào phương trình trên, ta được

$$\left(\frac{2}{x} + 1\right)f(x) + \frac{2}{x} - 14 = f(x + 1) = -2f(x) + 2x + 1,$$

từ đó $$f(x) = \frac{2x^2 + 15x - 2}{3x + 2}$$ với mọi số thực $$x \notin \left\{0, -\frac{2}{3}\right\}$$. Suy ra $$f(-1) = 15$$. Mặt khác, từ $$(2''')$$, ta dễ dàng tính được $$f(0) = -1$$ và $$f(-1) = 0 \neq 15$$, mâu thuẫn.

Vậy các hàm số thỏa mãn yêu cầu là $$f(x) = 2x - 1$$, $$f(x) = x^2 - 1$$ và $$f(x) = -x - 1$$.

**Bài toán 3.** *Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn*

$$f(xy) = f(x)f(y) - f(x + y) + 1, \qquad \forall x, y \in \mathbb{R}. \tag{1}$$

**Lời giải.** Đặt $$a = f(1)$$. Thay $$y = 1$$ vào phương trình $$(1)$$, ta được

$$f(x + 1) = (a - 1)f(x) + 1, \qquad \forall x \in \mathbb{R}. \tag{2}$$

Từ đó, ta tính được $$f(2) = a^2 - a + 1$$ và $$f(4) = a^4 - 3a^3 + 4a^2 - 2a + 1$$. Mặt khác, từ $$(1)$$, ta lại có $$2f(4) = (f(2))^2 + 1$$ nên $$2(a^4 - 3a^3 + 4a^2 - 2a + 1) = (a^2 - a + 1)^2 + 1$$, hay $$a(a - 2)(a - 1)^2 = 0$$. Suy ra $$a \in \{0, 1, 2\}$$.

- **Trường hợp 1:** $$a = 1$$. Hệ thức $$(2)$$ có thể được viết lại thành $$f(x + 1) = 1$$ với mọi số thực $$x$$. Từ đó, ta có $$f(x) = 1$$ với mọi số thực $$x$$. Hàm này thỏa mãn các yêu cầu bài toán.
- **Trường hợp 2:** $$a = 0$$. Hệ thức $$(2)$$ có thể được viết lại thành

$$f(x + 1) + f(x) = 1, \qquad \forall x \in \mathbb{R}. \tag{2'}$$

Từ đó, ta có $$f(0) = 1$$ và $$f(x + 2) = 1 - f(x + 1) = f(x)$$ với mọi số thực $$x$$. Thay $$y = 2$$ vào phương trình $$(1)$$, ta được $$f(2x) = f(x)f(2) - f(x + 2) + 1 = f(x) - f(x + 2) + 1 = 1$$ với mọi số thực $$x$$. Suy ra $$f(x) = 1$$ với mọi số thực $$x$$, mâu thuẫn vì $$f(1) = 0$$.

- **Trường hợp 3:** $$a = 2$$. Hệ thức $$(2)$$ có thể được viết lại thành

$$f(x + 1) = f(x) + 1, \qquad \forall x \in \mathbb{R}. \tag{2''}$$

Thay $$y$$ bởi $$y + 1$$ vào phương trình $$(1)$$ và sử dụng hệ thức $$(2'')$$, ta được

$$f(xy + x) = f(x)\left[f(y) + 1\right] - f(x + y), \qquad \forall x, y \in \mathbb{R}.$$

Đối chiếu kết quả này với chính phương trình $$(1)$$, ta được

$$f(x + xy) = f(x) + f(xy) - 1, \qquad \forall x, y \in \mathbb{R}.$$

Thay $$y$$ bởi $$\frac{y}{x}$$ với $$x \neq 0$$ vào phương trình trên, ta được

$$f(x + y) = f(x) + f(y) - 1, \qquad \forall x \neq 0, y \in \mathbb{R}.$$

Mặt khác, từ $$(2'')$$, ta dễ dàng suy ra $$f(0) = 1$$ nên $$f(0 + y) = f(0) + f(y) - 1$$. Do đó, ta có

$$f(x + y) = f(x) + f(y) - 1, \qquad \forall x, y \in \mathbb{R}.$$

Đặt $$g(x) = f(x) - 1$$ thì từ kết quả trên, ta dễ dàng suy ra $$g$$ là hàm cộng tính trên $$\mathbb{R}$$. Ngoài ra, từ phương trình $$(1)$$, ta cũng có

$$g(xy) = \left[g(x) + 1\right]\left[g(y) + 1\right] - g(x + y) - 1 = g(x)g(y) + g(x) + g(y) - g(x + y) = g(x)g(y).$$

Suy ra $$g$$ cũng là hàm nhân tính trên $$\mathbb{R}$$. Hàm $$g$$ vừa cộng tính vừa nhân tính trên $$\mathbb{R}$$ và $$g(1) = 1$$ nên $$g(x) = x$$ với mọi số thực $$x$$. Do đó $$f(x) = x + 1$$ với mọi số thực $$x$$. Thử lại, ta thấy hàm này thỏa mãn các yêu cầu bài toán.

Vậy các hàm số thỏa mãn yêu cầu là $$f(x) = 1$$ và $$f(x) = x + 1$$.

**Bài toán 4 (Bulgaria, 2005).** *Tìm tất cả các hàm số $$f : \mathbb{R}^* \to \mathbb{R}^*$$ thỏa mãn*

$$f(x^2 + y) = \left(f(x)\right)^2 + \frac{f(xy)}{f(x)} \tag{1}$$

*với mọi số thực $$x, y \neq 0$$ sao cho $$x^2 + y \neq 0$$. (Ở đây $$\mathbb{R}^*$$ được ký hiệu là tập các số thực khác $$0$$.)*

**Lời giải.** Đặt $$a = f(1)$$. Thay $$x = 1$$ vào phương trình $$(1)$$, ta được

$$f(y + 1) = \frac{1}{a}f(y) + a^2, \qquad \forall y \notin \{0, -1\}. \tag{2}$$

Từ đây, ta dễ dàng tính được $$f(2) = a^2 + 1$$ và $$f(5) = \frac{a^5 + a^4 + a^3 + a^2 + 1}{a^3}$$. Mặt khác, thay $$x = 2$$ và $$y = 1$$ vào phương trình $$(1)$$, ta lại có $$f(5) = (f(2))^2 + 1$$. Do đó

$$\frac{a^5 + a^4 + a^3 + a^2 + 1}{a^3} = (a^2 + 1)^2 + 1,$$

hay

$$(a^3 - 1)(a^2 + a + 1)^2 = 0.$$

Suy ra $$a = 1$$. Hệ thức $$(2)$$ có thể được viết lại thành

$$f(y + 1) = f(y) + 1, \qquad \forall y \notin \{0, -1\}. \tag{2'}$$

Thay $$y$$ bởi $$y + 1$$ với $$y \notin \{0, -1, -x^2, -x^2 - 1\}$$ vào phương trình $$(1)$$ và sử dụng hệ thức $$(2')$$, ta được

$$f(x^2 + y) + 1 = \left(f(x)\right)^2 + \frac{f(xy + x)}{f(x)}.$$

Đối chiếu với chính phương trình $$(1)$$, ta được

$$f(xy + x) = f(xy) + f(x), \qquad \forall x, y \in \mathbb{R}^*, \, y \notin \{0, -1, -x^2, -x^2 - 1\}.$$

Thay $$y$$ bởi $$\frac{y}{x}$$ vào phương trình trên, ta được

$$f(x + y) = f(x) + f(y), \qquad \forall x, y \in \mathbb{R}^*, \, y \notin \{0, -x, -x^3, -x^3 - x\}. \tag{3}$$

Từ đây, dễ dàng suy ra hàm $$f$$ cộng tính trên $$\mathbb{R}^+$$. Mặt khác, thay $$y = 1$$ (xét $$x > 0$$) vào phương trình $$(1)$$ và sử dụng hệ thức $$(2')$$, ta được $$f(x^2) + 1 = f(x^2 + 1) = (f(x))^2 + 1$$. Suy ra $$f(x^2) = (f(x))^2 > 0$$ với mọi số thực $$x > 0$$. Nói riêng, ta có $$f(x) > 0$$ với mọi số thực $$x > 0$$. Do đó, với mọi $$x > y > 0$$, ta có $$f(x) = f(x - y + y) = f(x - y) + f(y) > f(y)$$. Suy ra hàm $$f$$ cộng tính và tăng ngặt trên $$\mathbb{R}^+$$. Từ đó, kết hợp với $$f(1) = 1$$, ta được $$f(x) = x$$ với mọi số thực $$x > 0$$.

Bây giờ, trong $$(3)$$, ta cố định $$x \in \mathbb{R}^*$$ và chọn $$y > 0$$ đủ lớn sao cho $$y + x > 0$$ và $$y \notin \{-x^3, -x^3 - x\}$$, ta dễ dàng tính được $$f(x) = f(x + y) - f(y) = (x + y) - y = x$$. Do đó $$f(x) = x$$ với mọi $$x \in \mathbb{R}^*$$. Thử lại, ta thấy hàm này thỏa mãn các yêu cầu bài toán.

Trong một số tình huống, để tăng tính hiệu quả, thay vì đi tìm mối quan hệ giữa $$f(x + 1)$$ và $$f(x)$$, ta có thể đi tìm mối quan hệ giữa $$f(x + c)$$ và $$f(x)$$ với $$c$$ là hằng số thực nào đó.

**Bài toán 5.** *Tìm tất cả các hàm số $$f : \mathbb{N}^* \to \mathbb{N}^*$$ thỏa mãn*

$$f\left(x^2 + f(y)\right) = y + \left(f(x)\right)^2, \qquad \forall x, y \in \mathbb{N}^*. \tag{1}$$

**Lời giải.** Đặt $$a = f(1)$$. Từ phương trình $$(1)$$, ta được

$$f\left(f(y) + 1\right) = y + a^2, \qquad \forall y \in \mathbb{N}^*.$$

Thay $$y$$ bởi $$f(y) + 1$$ vào phương trình trên, ta được

$$f(y + a^2 + 1) = f(y) + a^2 + 1, \qquad \forall y \in \mathbb{N}^*.$$

Từ đó, bằng quy nạp, ta chứng minh được

$$f\left(y + n(a^2 + 1)\right) = f(y) + n(a^2 + 1), \qquad \forall y, n \in \mathbb{N}^*. \tag{2}$$

Bây giờ, thay $$x$$ bởi $$x + a^2 + 1$$ vào $$(1)$$ và sử dụng kết quả $$(2)$$ ở trên, ta được

$$f\left((x + a^2 + 1)^2 + f(y)\right) = y + \left(f(x) + a^2 + 1\right)^2, \qquad \forall x, y \in \mathbb{N}^*.$$

Mặt khác, cũng theo kết quả $$(2)$$, ta có

$$\begin{aligned}
f\left((x + a^2 + 1)^2 + f(y)\right) &= f\left(x^2 + f(y) + 2x(a^2 + 1) + (a^2 + 1)^2\right) \\
&= f\left(x^2 + f(y)\right) + 2x(a^2 + 1) + (a^2 + 1)^2 \\
&= y + \left(f(x)\right)^2 + 2x(a^2 + 1) + (a^2 + 1)^2.
\end{aligned}$$

Do đó

$$\left(f(x)\right)^2 + 2x(a^2 + 1) + (a^2 + 1)^2 = \left(f(x) + a^2 + 1\right)^2, \qquad \forall x \in \mathbb{N}^*.$$

Từ đây, ta dễ dàng suy ra $$f(x) = x$$ với mọi số nguyên dương $$x$$. Thử lại, ta thấy hàm số này thỏa mãn các yêu cầu bài toán.

**Bài toán 6.** *Tìm tất cả các hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn*

$$f\left(xf(x) + f(y)\right) = \left(f(x)\right)^2 + y \tag{1}$$

*với mọi số thực $$x, y > 0$$. (Ở đây $$\mathbb{R}^+$$ được ký hiệu là tập các số thực dương.)*

**Lời giải.** Đặt $$a = f(1)$$. Từ giả thiết, ta có

$$f\left(f(y) + a\right) = y + a^2, \qquad \forall y > 0 \tag{2}$$

và

$$f\left(xf(x) + a\right) = f^2(x) + 1, \qquad \forall x > 0. \tag{3}$$

Từ $$(2)$$, dễ thấy $$f$$ đơn ánh và $$f$$ có thể nhận mọi giá trị trên $$(a^2, +\infty)$$. Kết hợp $$(2)$$ và $$(3)$$, ta có

$$f\left(f^2(x) + 1 + a\right) = f\left(f\left(xf(x) + a\right)\right) = xf(x) + a + a^2, \qquad \forall x > 0.$$

Từ đây, kết hợp với $$(2)$$ và $$(1)$$, ta được

$$f\left(f\left(f^2(x) + a + 1\right) + f(y) - a - a^2\right) = f^2(x) + f\left(f(y) + a\right) - a^2.$$

Do $$f^2(x) + a + 1$$ có thể nhận mọi giá trị trên $$(a^4 + a + 1, +\infty)$$ và $$f(y) + a$$ có thể nhận mọi giá trị trên $$(a^2 + a, +\infty)$$ nên từ phương trình trên, ta có

$$f\left(f(x) + y - 2a - a^2\right) = x + f(y) - 1 - a - a^2 \tag{4}$$

với mọi $$x, y > a^4 + a + 1$$. Trong $$(2)$$, thay $$y$$ bởi $$f(y) + a$$, ta được

$$f(y + a + a^2) = f(y) + a + a^2, \qquad \forall y > 0.$$

Từ đó, bằng quy nạp, ta chứng minh được

$$f\left(y + n(a + a^2)\right) = f(y) + n(a + a^2), \qquad \forall y > 0, \, n \in \mathbb{N}^*.$$

Cố định $$x > a^4 + a + 1$$ và $$y > 0$$. Rõ ràng tồn tại số nguyên dương $$n_1$$ sao cho $$n_1(a + a^2) > a^4 + a + 1$$. Bây giờ, thay $$y$$ bởi $$f\left(y + (n_1 + 1)(a + a^2)\right) + a = f(y) + (n_1 + 1)(a + a^2) + a$$ vào phương trình $$(4)$$ và sử dụng kết quả $$(2)$$, ta được

$$f\left(f(x) + f(y) + n_1(a + a^2)\right) = x + y + n_1(a + a^2) + a^2 - 1,$$

hay

$$f\left(f(x) + f(y)\right) = x + y + a^2 - 1, \qquad \forall x > a^4 + a + 1, \, y > 0.$$

Tiếp tục, cố định $$x, y > 0$$ và thay $$x$$ bởi $$x + n_1(a + a^2)$$ vào phương trình trên, ta được

$$f\left(f(x) + f(y) + n_1(a + a^2)\right) = x + y + n_1(a + a^2) + a^2 - 1,$$

hay

$$f\left(f(x) + f(y)\right) = x + y + a^2 - 1, \qquad \forall x, y > 0.$$

Thay $$(x, y)$$ bởi $$\left(\frac{x + y}{2}, \frac{x + y}{2}\right)$$ vào phương trình trên và đối chiếu, ta suy ra hàm $$f$$ thỏa mãn phương trình hàm Jensen. Ta được

$$f\left(\frac{x + y}{2}\right) = \frac{f(x) + f(y)}{2}, \qquad \forall x, y > 0. \tag{5}$$

Phương trình $$(5)$$ được gọi là phương trình hàm Jensen. Với miền $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thì nghiệm của phương trình hàm này có dạng $$f(x) = mx + b$$ với $$m, b$$ là các hằng số thực không âm thỏa mãn $$m + b > 0$$. Một trong các phương pháp thông dụng để giải phương trình này là thêm biến.

Với mọi số thực $$x, y, z > 0$$, ta có

$$f\left(\frac{x + y + z}{2}\right) = \frac{f(x) + f(y + z)}{2} = \frac{f(x) + \frac{f(2y) + f(2z)}{2}}{2} = \frac{2f(x) + f(2y) + f(2z)}{4}.$$

Bằng cách đảo vị trí của $$x$$ và $$y$$, ta thu được

$$f(2x) - 2f(x) = f(2y) - 2f(y), \qquad \forall x, y > 0.$$

Từ đó suy ra tồn tại hằng số $$b$$ sao cho $$f(2x) - 2f(x) = -b$$ với mọi số thực $$x > 0$$. Phương trình $$(5)$$ có thể được viết lại thành

$$f(x + y) + b = f(x) + f(y), \qquad \forall x, y > 0.$$

Đặt $$g(x) = f(x) - b$$. Khi đó, dễ thấy hàm $$g$$ cộng tính từ $$\mathbb{R}^+$$ vào $$(-b, +\infty)$$. Vì $$g$$ cộng tính nên bằng quy nạp, ta dễ dàng chứng minh được

$$g(nx) = ng(x), \qquad \forall x > 0, \, n \in \mathbb{N}^*.$$

Do $$g(nx) > -b$$ nên ta có $$g(x) > -\frac{b}{n}$$ với mọi số thực $$x > 0$$ và với mọi số nguyên dương $$n$$. Cho $$n \to +\infty$$, ta được $$g(x) \geqslant 0$$ với mọi số thực $$x > 0$$. Từ đó, với mọi số thực $$x > y > 0$$, ta có

$$g(x) = g(x - y + y) = g(x - y) + g(y) \geqslant g(y).$$

Suy ra hàm $$g$$ không giảm và cộng tính từ $$\mathbb{R}^+$$ vào $$[0, +\infty)$$ (ta vừa chứng minh $$g(x) \geqslant 0$$ với mọi $$x > 0$$ ở trên). Và vì thế, ta có $$g(x) = mx$$ với mọi số thực $$x > 0$$, trong đó $$m$$ là hằng số thực không âm (do $$g$$ không giảm), hay $$f(x) = mx + b$$ với mọi số thực $$x > 0$$. Vì $$f(x) > 0$$ với mọi $$x > 0$$ nên $$mx + b > 0$$ với mọi $$x > 0$$, tức ta phải có $$b \geqslant 0$$ và $$m + b > 0$$.

Bây giờ, thay kết quả này trở lại phương trình $$(1)$$ và đồng nhất hệ số, ta được $$f(x) = x$$ với mọi $$x > 0$$. Hàm này thỏa mãn các yêu cầu bài toán.

**Bài toán 7.** *Tìm tất cả các hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn*

$$f\left(x + f(xy)\right) = f(x) + xf(y) \tag{1}$$

*với mọi số thực $$x, y > 0$$. (Ở đây $$\mathbb{R}^+$$ được ký hiệu là tập các số thực dương.)*

**Lời giải.** Đặt $$a = f(1)$$. Thay $$x = 1$$ vào phương trình $$(1)$$, ta được

$$f\left(f(y) + 1\right) = f(y) + a, \qquad \forall y > 0. \tag{2}$$

Nói riêng, ta có $$f(1 + a) = 2a$$. Thay $$x = 1 + a$$ và thay $$y$$ bởi $$\frac{y}{1 + a}$$ vào phương trình $$(1)$$, ta được

$$f\left(1 + a + f(y)\right) = 2a + (1 + a)f\left(\frac{y}{1 + a}\right), \qquad \forall y > 0.$$

Mặt khác, theo $$(2)$$, ta lại có

$$f\left(1 + a + f(y)\right) = f\left(1 + f\left(1 + f(y)\right)\right) = a + f\left(1 + f(y)\right) = 2a + f(y).$$

Do đó

$$f(y) = (1 + a)f\left(\frac{y}{1 + a}\right), \qquad \forall y > 0.$$

Thay $$y = 1 + a$$ vào phương trình trên, ta được $$2a = a(1 + a)$$. Từ đó $$a = 1$$ và như thế ta có

$$f(y) = 2f\left(\frac{y}{2}\right), \qquad \forall y > 0. \tag{3}$$

Phương trình $$(2)$$ có thể được viết lại thành

$$f\left(f(y) + 1\right) = f(y) + 1, \qquad \forall y > 0.$$

Từ đây, bằng quy nạp, ta dễ dàng chứng minh được $$f(n) = n$$ và

$$f\left(f(y) + n\right) = f(y) + n, \qquad \forall y > 0, \, n \in \mathbb{N}^*. \tag{4}$$

Lần lượt thay $$y$$ bởi $$\frac{1}{x}$$ và $$\frac{2}{x}$$ vào phương trình $$(1)$$ với chú ý ở kết quả $$(3)$$, ta được

$$f(x + 1) = f(x) + xf\left(\frac{1}{x}\right), \qquad \forall x > 0$$

và

$$f(x + 2) = f(x) + 2xf\left(\frac{1}{x}\right), \qquad \forall x > 0.$$

Từ đó suy ra

$$f(x + 2) - f(x + 1) = xf\left(\frac{1}{x}\right), \qquad \forall x > 0.$$

Thay $$x$$ bởi $$f(x)$$ vào phương trình trên và sử dụng kết quả $$(4)$$, ta suy ra

$$f\left(\frac{1}{f(x)}\right) = \frac{1}{f(x)}, \qquad \forall x > 0.$$

Thay $$x$$ bởi $$\frac{1}{f(x)}$$ vào phương trình và sử dụng chính kết quả này, ta được

$$f\left(f(x)\right) = f(x), \qquad \forall x > 0. \tag{5}$$

Bây giờ, ta sẽ chứng minh hàm $$f$$ đơn ánh. Thật vậy, giả sử tồn tại hai số thực $$u > v > 0$$ sao cho $$f(u) = f(v)$$. Thay $$y$$ bởi $$\frac{u}{x}$$ và $$\frac{v}{x}$$ vào phương trình $$(1)$$ rồi đối chiếu các kết quả với nhau, ta được

$$f\left(\frac{u}{x}\right) = f\left(\frac{v}{x}\right), \qquad \forall x > 0.$$

Từ đó suy ra $$f(x) = f(kx)$$ với mọi số thực $$x > 0$$, trong đó $$k = \frac{u}{v} > 1$$. Thay $$y$$ bởi $$\frac{y}{x}$$ vào phương trình $$(1)$$ và sử dụng kết quả này, ta được

$$f\left(x + f(y)\right) = f(x) + xf\left(\frac{y}{x}\right) = f(kx) + xf\left(\frac{y}{x}\right).$$

Thay $$x = \frac{f(y)}{k - 1}$$ vào phương trình trên, ta được $$\frac{f(y)}{k - 1} f\left(\frac{(k - 1)y}{f(y)}\right) = 0$$, mâu thuẫn. Vậy $$f$$ đơn ánh.

Từ đây, kết hợp với kết quả $$(5)$$, ta suy ra $$f(x) = x$$ với mọi số thực $$x > 0$$. Thử lại, ta thấy hàm này thỏa mãn các yêu cầu bài toán.

**Bài toán 8 (VMO, 2017).** *Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn hệ thức*

$$f\left(xf(y) - f(x)\right) = 2f(x) + xy \tag{1}$$

*với mọi số thực $$x, y$$.*

**Lời giải.** Thay $$x = 1$$ vào phương trình $$(1)$$, ta được

$$f\left(f(y) - f(1)\right) = y + 2f(1), \qquad \forall y \in \mathbb{R}. \tag{2}$$

Từ đây có thể thấy hàm $$f$$ là một song ánh. Do đó, tồn tại duy nhất số thực $$a$$ để $$f(a) = 0$$. Thay $$x = a$$ vào phương trình $$(1)$$, ta được

$$f\left(af(y)\right) = ay, \qquad \forall y \in \mathbb{R}. \tag{3}$$

Trong phương trình $$(3)$$, cho $$y = 0$$, ta được $$f\left(af(0)\right) = 0 = f(a)$$. Từ đó, do $$f$$ đơn ánh nên ta có $$af(0) = a$$. Suy ra $$a = 0$$ hoặc $$f(0) = 1$$.

Xét trường hợp $$a = 0$$, tức $$f(0) = 0$$. Thay $$y = 0$$ vào phương trình $$(1)$$, ta được $$f(-f(x)) = 2f(x)$$. Do $$f$$ toàn ánh nên ta có $$f(x) = -2x$$ với mọi $$x \in \mathbb{R}$$. Tuy nhiên, khi thử lại, hàm này không thỏa mãn phương trình $$(1)$$. Do đó $$a \neq 0$$, suy ra $$f(0) = 1$$.

Thay $$x = 0$$ vào phương trình $$(1)$$, ta được $$f(-1) = 2$$. Thay $$y = a$$ vào $$(3)$$, ta được $$a^2 = f(0) = 1$$, suy ra $$a = 1$$ (do $$f(-1) = 2$$), tức $$f(1) = 0$$. Từ đó, phương trình $$(2)$$ có thể viết lại dưới dạng

$$f\left(f(y)\right) = y, \qquad \forall y \in \mathbb{R}. \tag{2'}$$

Bây giờ, lần lượt thay $$y$$ bởi $$f(y)$$ và thay $$x$$ bởi $$f(x)$$ vào phương trình $$(1)$$, kết hợp với $$(2')$$, ta thu được các kết quả sau

$$f\left(xy - f(x)\right) = 2f(x) + xf(y), \qquad \forall x, y \in \mathbb{R} \tag{3}$$

và

$$f\left(f(x)f(y) - x\right) = 2x + yf(x), \qquad \forall x, y \in \mathbb{R}. \tag{4}$$

Thay $$x = -1$$ vào hai phương trình $$(3)$$ và $$(4)$$, ta được

$$f(-y - 2) = 4 - f(y) \Rightarrow f(y - 2) + f(-y) = 4, \qquad \forall y \in \mathbb{R} \tag{5}$$

và

$$f\left(2f(y) + 1\right) = -2 + 2y \Rightarrow f(2y - 2) = 2f(y) + 1, \qquad \forall y \in \mathbb{R}. \tag{6}$$

Thay $$y = 0$$ vào phương trình $$(3)$$, ta được

$$f\left(f(x) - x\right) = 2x \Rightarrow f(x) - x = f(2x), \qquad \forall x \in \mathbb{R}. \tag{7}$$

Thay $$y = 1$$ vào phương trình $$(1)$$, ta được

$$f\left(-f(x)\right) = 2f(x) + x \Rightarrow f(-x) = 2x + f(x), \qquad \forall x \in \mathbb{R}. \tag{8}$$

Kết hợp hai kết quả $$(5)$$ và $$(8)$$, ta được

$$4 - f(x - 2) = 2x + f(x) \Rightarrow f(x) + f(x - 2) = 4 - 2x, \qquad \forall x \in \mathbb{R}. \tag{9}$$

Kết hợp hai kết quả $$(6)$$ và $$(7)$$, ta được

$$f(2x) = f(x) - x = 2f(x + 1) + 1 \Rightarrow 2f(x) + x = f(x - 1), \qquad \forall x \in \mathbb{R}.$$

Thay kết quả này vào phương trình $$(9)$$, ta được

$$4 - 2x = f(x) + 2f(x - 1) + x - 1 = f(x) + 2\left[2f(x) + x\right] + x - 1 = 5f(x) + 3x - 1.$$

Từ đó suy ra $$f(x) = -x + 1$$ với $$x \in \mathbb{R}$$. Thử lại, ta thấy hàm này thỏa mãn các yêu cầu bài toán.

**Bài toán 9.** *Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn*

$$f\left(x + xy + f(y)\right) = \left[f(x) + \frac{1}{2}\right]\left[f(y) + \frac{1}{2}\right], \qquad \forall x, y \in \mathbb{R}. \tag{1}$$

**Lời giải.** Giả sử $$f(-1) \neq -\frac{1}{2}$$. Khi đó, thay $$y = -1$$ vào phương trình $$(1)$$, ta được

$$f\left(f(-1)\right) = \left[f(x) + \frac{1}{2}\right]\left[f(-1) + \frac{1}{2}\right], \qquad \forall x \in \mathbb{R}. \tag{2}$$

Suy ra $$f$$ là hàm hằng, tức $$f(x) = c$$ với mọi số thực $$x$$, trong đó $$c$$ là hằng số thực. Tuy nhiên, khi thử lại, hàm này không thỏa mãn yêu cầu bài toán. Do đó $$f(-1) = -\frac{1}{2}$$. Từ $$(2)$$, ta suy ra $$f\left(-\frac{1}{2}\right) = 0$$.

Thay $$y = -\frac{1}{2}$$ và $$x = 0$$ vào phương trình $$(1)$$, ta được $$f(0) = \frac{1}{2}\left[f(0) + \frac{1}{2}\right]$$. Từ đó $$f(0) = \frac{1}{2}$$. Thay $$y = 0$$ vào phương trình $$(1)$$, ta được

$$f\left(x + \frac{1}{2}\right) = f(x) + \frac{1}{2}, \qquad \forall x \in \mathbb{R}. \tag{3}$$

Giả sử tồn tại số thực $$a \neq -\frac{1}{2}$$ sao cho $$f(a) = 0$$. Từ $$(3)$$, ta suy ra $$f\left(a - \frac{1}{2}\right) = -\frac{1}{2}$$. Thay $$y = a - \frac{1}{2}$$ vào phương trình $$(1)$$, ta được

$$f\left(\left(a + \frac{1}{2}\right)x - \frac{1}{2}\right) = 0, \qquad \forall x \in \mathbb{R}.$$

Vì $$\left(a + \frac{1}{2}\right)x - \frac{1}{2}$$ là hàm bậc nhất theo $$x$$ nên có thể nhận mọi giá trị trên $$\mathbb{R}$$. Do đó, từ kết quả trên, ta suy ra $$f(x) = 0$$ với mọi $$x \in \mathbb{R}$$, mâu thuẫn vì $$f(-1) = -\frac{1}{2}$$. Do đó, $$f(x) = 0$$ khi và chỉ khi $$x = -\frac{1}{2}$$.

Bây giờ, thay $$x = -1$$ vào phương trình $$(1)$$, ta được

$$f\left[f(y) - y - 1\right] = 0, \qquad \forall y \in \mathbb{R}.$$

Kết hợp với kết quả trên, ta được $$f(y) = y + \frac{1}{2}$$ với mọi $$y \in \mathbb{R}$$. Thử lại, ta thấy hàm số $$f(x) = x + \frac{1}{2}$$ thỏa mãn các yêu cầu bài toán.

**Bài toán 10.** *Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn*

$$f(x)f\left(yf(x) - 2\right) = x^2 f(y) - 2f(x), \qquad \forall x, y \in \mathbb{R}. \tag{1}$$

**Lời giải.** Rõ ràng $$f(x) \equiv 0$$ là một nghiệm của phương trình đã cho. Xét trường hợp $$f(x) \not\equiv 0$$. Thay $$x = y = \sqrt{2}$$ vào phương trình $$(1)$$, ta được

$$f\left(\sqrt{2}\right)f\left(\sqrt{2}f\left(\sqrt{2}\right) - 2\right) = 0. \tag{2}$$

Giả sử tồn tại số thực $$a \neq 0$$ sao cho $$f(a) = 0$$. Thay $$x = a$$ vào phương trình $$(1)$$, ta được $$a^2 f(y) = 0$$ với mọi số thực $$y$$. Từ đó $$f(y) = 0$$ với mọi số thực $$y$$, mâu thuẫn. Do đó, ta phải có $$f(x) \neq 0$$ với mọi số thực $$x \neq 0$$. Kết hợp với $$(2)$$, ta suy ra $$f(0) = 0$$ và $$f\left(\sqrt{2}\right) = \sqrt{2}$$.

Bây giờ, thay $$x = \sqrt{2}$$ vào phương trình $$(1)$$, ta được

$$f\left(\sqrt{2}y - 2\right) = \sqrt{2}f(y) - 2, \qquad \forall y \in \mathbb{R}. \tag{3}$$

Thay $$y = \sqrt{2}$$ vào phương trình $$(1)$$ và sử dụng kết quả trên, ta được

$$f(x)f\left(f(x)\right) = x^2, \qquad \forall x, y \in \mathbb{R}. \tag{4}$$

Thay $$x$$ bởi $$\sqrt{2}f(x) - 2$$ vào phương trình trên và sử dụng kết quả $$(3)$$, ta được

$$\left[\sqrt{2}f(x) - 2\right]\left[\sqrt{2}f\left(f(x)\right) - 2\right] = \left(\sqrt{2}x - 2\right)^2, \qquad \forall x \in \mathbb{R}.$$

Kết hợp với $$(4)$$, ta được

$$f(x) + f\left(f(x)\right) = 2x, \qquad \forall x \in \mathbb{R}. \tag{5}$$

Từ $$(4)$$ và $$(5)$$, ta suy ra $$f(x) = f\left(f(x)\right) = x$$ với mọi số thực $$x$$. Thử lại, ta thấy hàm số $$f(x) = x$$ thỏa mãn các yêu cầu bài toán.

Vậy các hàm số thỏa mãn yêu cầu là $$f(x) = 0$$ và $$f(x) = x$$.

**Bài toán 11 (Iran, 2010).** *Tìm tất cả các hàm số $$f : \mathbb{R}_{\geqslant 0} \to \mathbb{R}_{\geqslant 0}$$ thỏa mãn*

$$f\left(y + \frac{x + f(x)}{2}\right) = 2x - f(x) + f\left(f(y)\right) \tag{1}$$

*với mọi số thực không âm $$x, y$$. (Ở đây $$\mathbb{R}_{\geqslant 0}$$ được ký hiệu là tập các số thực không âm.)*

**Lời giải.** Trước hết, ta sẽ chứng minh hàm $$f$$ đơn ánh. Thật vậy, giả sử tồn tại hai số không âm $$a, b$$ với $$a > b$$ sao cho $$f(a) = f(b)$$. Khi đó, từ $$(1)$$, ta có

$$f\left(y + \frac{a + f(a)}{2}\right) = 2a - f(a) + f\left(f(y)\right)$$

và

$$f\left(y + \frac{b + f(b)}{2}\right) = 2b - f(b) + f\left(f(y)\right).$$

Suy ra

$$f\left(y + \frac{a + f(a)}{2}\right) = f\left(y + \frac{b + f(a)}{2}\right) + 2(a - b), \qquad \forall y \geqslant 0.$$

Từ đây, ta có

$$f(y + c) = f(y) + 4c$$

với mọi $$y \geqslant \frac{b + f(a)}{2}$$, trong đó $$c = \frac{a - b}{2} > 0$$. Và như thế, bằng quy nạp, ta chứng minh được

$$f(y + nc) = f(y) + 4nc$$

với mọi $$y \geqslant \frac{b + f(a)}{2}$$ và mọi $$n \in \mathbb{N}$$. Bây giờ, thay $$x$$ bởi $$x + 2c$$ vào $$(1)$$ và xét $$x, y \geqslant \frac{b + f(a)}{2}$$, ta được

$$f\left(y + \frac{x + f(x)}{2} + 5c\right) = 2x - f(x) - 4c + f\left(f(y)\right),$$

hay

$$f\left(y + \frac{x + f(x)}{2}\right) + 20c = 2x - f(x) - 4c + f\left(f(y)\right).$$

Đối chiếu với phương trình $$(1)$$, ta được $$20c = -4c$$, mâu thuẫn. Vậy hàm $$f$$ đơn ánh.

Đặt $$d = f(0)$$. Thay $$x = d$$ và $$y = 0$$ vào phương trình $$(1)$$, ta được

$$f\left(\frac{d + f(d)}{2}\right) = 2d. \tag{1'}$$

Thay $$x = 0$$ vào phương trình $$(1)$$, ta được

$$f\left(y + \frac{d}{2}\right) = f\left(f(y)\right) - d, \qquad \forall y \geqslant 0. \tag{2}$$

Do đó, phương trình $$(1)$$ có thể được viết lại thành

$$f\left(y + \frac{x + f(x)}{2}\right) = 2x - f(x) + d + f\left(y + \frac{d}{2}\right), \qquad \forall x, y \geqslant 0.$$

Thay $$x = \frac{d}{2}$$ và $$y = 0$$ vào phương trình này, ta được

$$f\left(\frac{\frac{d}{2} + f\left(\frac{d}{2}\right)}{2}\right) = 2d. \tag{3}$$

Từ $$(1')$$ và $$(3)$$, với chú ý $$f$$ là hàm đơn ánh, ta suy ra $$\frac{d}{2} + f(d) = \frac{d}{2} + f\left(\frac{d}{2}\right)$$. Mặt khác, từ $$(2)$$, ta cũng có $$f\left(\frac{d}{2}\right) = f(d) - d$$. Do đó $$\frac{d}{2} + f(d) = f(d) - d$$, hay $$d = 0$$.

Vì $$d = 0$$ nên phương trình $$(2)$$ có thể được viết lại thành $$f(y) = f\left(f(y)\right)$$ với mọi $$y \geqslant 0$$. Do $$f$$ đơn ánh nên từ đây, ta suy ra $$f(y) = y$$ với mọi $$y \geqslant 0$$. Thử lại, ta thấy hàm số $$f(x) = x$$ thỏa mãn các yêu cầu của bài toán.

**Bài toán 12 (IMO Shortlist, 2012).** *Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn $$f(-1) \neq 0$$ và*

$$f(1 + xy) - f(x + y) = f(x)f(y), \qquad \forall x, y \in \mathbb{R}. \tag{1}$$

**Lời giải.** Đặt $$f(-1) = m$$. Thay $$x = y = 1$$ vào phương trình $$(1)$$, ta được $$f(1) = 0$$. Thay $$y = -1$$ và thay $$x$$ bởi $$x + 1$$ vào phương trình $$(1)$$, ta được

$$f(-x) = f(x) + mf(x + 1), \qquad \forall x \in \mathbb{R}. \tag{2}$$

Bây giờ, thay $$y$$ bởi $$-y$$ vào phương trình $$(1)$$ và sử dụng kết quả trên, ta được

$$\begin{aligned}
f(1 - xy) &= f(x)f(-y) + f(x - y) = f(x)f(y) + mf(x)f(y + 1) + f(x - y) \\
&= f(x)f(y) + mf(1 + x + xy) - mf(1 + x + y) + f(x - y),
\end{aligned}$$

hay

$$f(1 - xy) - f(x)f(y) + mf(1 + x + y) = mf(1 + x + xy) + f(x - y), \qquad \forall x, y \in \mathbb{R}. \tag{3}$$

Đảo vị trí của $$x$$ và $$y$$ trong $$(3)$$ rồi đối chiếu kết quả thu được với $$(3)$$, ta được

$$mf(1 + x + xy) + f(x - y) = mf(1 + y + xy) + f(y - x), \qquad \forall x, y \in \mathbb{R}.$$

Từ đây, kết hợp với kết quả $$(2)$$, ta được

$$m\left[f(1 + x + xy) - f(1 + y + xy)\right] = f(y - x) - f(x - y) = mf(x - y + 1),$$

hay

$$f(1 + x + xy) = f(1 + y + xy) + f(x - y + 1), \qquad \forall x, y \in \mathbb{R}.$$

Thay $$y$$ bởi $$y - 1$$ vào phương trình trên, ta được

$$f(1 + xy) = f(y - x + xy) + f(x - y + 2), \qquad \forall x, y \in \mathbb{R}. \tag{4}$$

Chú ý rằng với mọi số thực $$a \geqslant 0$$ và với mọi số thực $$b$$, luôn tồn tại hai số thực $$x, y$$ sao cho $$xy = a$$ và $$x - y = b$$. Do đó, từ phương trình $$(4)$$, ta suy ra

$$f(1 + b) = f(b - a) + f(a + 2), \qquad \forall a \geqslant 0, \, b \in \mathbb{R}. \tag{5}$$

Từ $$(2)$$, bằng cách cho $$x = 1$$, ta được $$f(2) = 1$$. Từ đó, bằng cách thay $$a = 0$$ vào phương trình $$(5)$$, ta được

$$f(b + 1) = f(b) + 1, \qquad \forall b \geqslant 0. \tag{6}$$

Bây giờ, trong phương trình $$(5)$$, xét $$a \geqslant 0$$ và sử dụng kết quả trên, ta được

$$1 + f(b) = f(1 + b) = f(b - a) + f(a + 2) = f(b - a) + f(a + 1) + 1 = f(b - a) + f(a) + 2,$$

hay

$$f(b) = f(b - a) + f(a) + 1, \qquad \forall a, b \geqslant 0.$$

Từ đó suy ra

$$g(b) = g(b - a) + g(a), \qquad \forall a, b \geqslant 0, \tag{7}$$

trong đó $$g(x) = f(x) + 1$$. Thay $$b$$ bởi $$b + a$$ vào phương trình $$(7)$$, ta suy ra hàm $$g$$ cộng tính trên $$[0, +\infty)$$. Bây giờ, xét $$x, y \geqslant 0$$, từ phương trình $$(1)$$, ta có

$$\begin{aligned}
1 + g(xy) - g(x + y) &= 1 + f(xy) - f(x + y) = f(1 + xy) - f(x + y) = f(x)f(y) \\
&= \left[g(x) - 1\right]\left[g(y) - 1\right] = g(x)g(y) - g(x) - g(y) + 1 \\
&= g(x)g(y) - g(x + y) + 1.
\end{aligned}$$

Từ đó suy ra $$g(xy) = g(x)g(y)$$ với mọi $$x, y \geqslant 0$$. Như vậy, hàm $$g$$ vừa cộng tính vừa nhân tính trên miền $$[0, +\infty)$$. Kết hợp với $$g(1) = f(1) + 1 = 1$$, ta được $$g(x) = x$$ với mọi số thực $$x \geqslant 0$$. Từ đây, kết hợp với $$(7)$$, ta được $$g(b - a) = b - a$$ với mọi số thực $$a, b \geqslant 0$$. Vì biểu thức $$b - a$$ có thể nhận mọi giá trị trên $$\mathbb{R}$$ nên từ đây, ta suy ra $$g(x) = x$$ với mọi số thực $$x$$. Từ đó $$f(x) = x - 1$$ với mọi số thực $$x$$. Thử lại, ta thấy hàm này thỏa mãn các yêu cầu bài toán.

## Bài tập tự luyện

**Bài toán 1 (KHTN, 2013).** Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$f(x + y) + f(x)f(y) = f(x) + f(y) + f(xy) + 2xy, \qquad \forall x, y \in \mathbb{R}.$$

**Bài toán 2 (MEMO, 2010).** Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$f(x + y) + f(x)f(y) = f(xy) + (y + 1)f(x) + (x + 1)f(y), \qquad x, y \in \mathbb{R}.$$

**Bài toán 3 (KHTN, 2010).** Tìm tất cả các hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn

$$f(x^3 + y) = \left(f(x)\right)^3 + \frac{f(xy)}{f(x)}$$

với mọi số thực $$x, y > 0$$. (Ở đây $$\mathbb{R}^+$$ được ký hiệu là tập các số thực dương.)

**Bài toán 4.** Tìm tất cả các hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn

$$f\left(x^2 + f(y)\right) = y + \left(f(x)\right)^2$$

với mọi số thực $$x, y > 0$$. (Ở đây $$\mathbb{R}^+$$ được ký hiệu là tập các số thực dương.)

**Bài toán 5.** Tìm tất cả các hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn

$$f\left(x^2 + y + f(y)\right) = 2y + \left(f(x)\right)^2$$

với mọi số thực $$x, y > 0$$. (Ở đây $$\mathbb{R}^+$$ được ký hiệu là tập các số thực dương.)

**Bài toán 6.** Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$f(x)f\left(yf(x) - 1\right) = x^2 f(y) - f(x), \qquad \forall x, y \in \mathbb{R}.$$

**Bài toán 7 (IMO Shortlist, 2009).** Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$f\left(xf(x + y)\right) = f\left(yf(x)\right) + x^2, \qquad \forall x, y \in \mathbb{R}.$$

**Bài toán 8 (IMO, 2015).** Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$f\left(x + f(x + y) + f(xy)\right) = x + f(x + y) + yf(x), \qquad \forall x, y \in \mathbb{R}.$$
