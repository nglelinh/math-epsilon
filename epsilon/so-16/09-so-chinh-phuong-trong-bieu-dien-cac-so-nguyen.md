---
layout: epsilon_article
issue_slug: "so-16"
slug: "09-so-chinh-phuong-trong-bieu-dien-cac-so-nguyen"
section: "Toán học & Olympic"
title: "Số chính phương trong biểu diễn các số nguyên"
author: "Nguyễn Quang Minh"
pages: "80–99"
year: 2019
lang: vi
permalink: /epsilon/so-16/so-chinh-phuong-trong-bieu-dien-cac-so-nguyen/
---

*Nguyễn Quang Minh (Saint Joseph's Institution, Singapore)*

## Giới thiệu

Không ít các nhà toán học kể từ thời của Diophantus đã băn khoăn với câu hỏi: những số nào có thể biểu diễn được dưới dạng tổng của hai số chính phương. Thế nhưng sau khi bài toán được giải quyết, mọi người lại đề ra một loạt câu hỏi liên quan đến biểu diễn số qua tổng các bình phương và bên cạnh các kết quả sâu sắc đã được khai phá, nhiều giả thuyết vẫn còn bỏ ngõ cho đến ngày nay. Trong bài viết này, xin được cùng bạn đọc lược lại một số kết quả căn bản liên quan đến chủ đề này.

## 1. Tổng hai số chính phương

Qua lá thư gửi ngày 9/12/1632, nhà toán học người Hà Lan A. Girard (1595 – 1632) tuyên bố rằng, mọi số nguyên tố có dạng $$4n + 1$$, số chính phương, tích của những số nguyên tố như vậy và các số chính phương, cũng như hai lần những số như vậy đều biểu diễn được dưới dạng tổng hai số chính phương. Ít lâu sau, trong một lá thư khác gửi cho Mersenne vào ngày 25/12/1640, Fermat nhìn lại kết quả trên và bổ sung thêm nhiều nhận xét liên quan. Ông cũng tuyên bố rằng đã chứng minh chặt chẽ kết quả ấy nhưng lại không ghi ra. Sau nhiều nỗ lực đáng kể, chứng minh đầu tiên thuộc về Euler và được công bố vào năm 1754. Trong phần này, sau khi làm quen với một số bài toán và bổ đề, ta sẽ khai phá nhận xét trên của Girard.

**Ví dụ 1 (Putnam Mathematical Competition 2000).** Chứng minh rằng tồn tại vô số số nguyên $$n$$ sao cho mỗi số $$n, n + 1$$ và $$n + 2$$ đều là tổng của hai số chính phương.

*Lời giải.* Ta sẽ chứng minh rằng: với mọi số nguyên dương $$m$$ không phải là số chính phương, tồn tại vô số bộ $$m + 1$$ số nguyên liên tiếp mà mỗi số trong đó là tổng của $$m$$ số chính phương. Thật vậy, do phương trình Pell

$$x^2 - my^2 = 1$$

có nghiệm $$(x_n, y_n)$$ (với $$n \geqslant 0$$) nên bộ số $$(x_n^2 - 1, x_n^2, x_n^2 + 1, \dots, x_n^2 + m - 1)$$ có tính chất như đề bài với mọi $$n \geqslant 0$$ (lưu ý rằng $$0$$ được tính là một số chính phương).

**Ví dụ 2 (IMO Shortlist 1978).** Chứng minh rằng với mọi số nguyên dương $$x, y, z$$ thoả mãn $$xy - z^2 = 1$$, luôn tồn tại các số nguyên không âm $$a, b, c, d$$ sao cho

$$x = a^2 + b^2, \quad y = c^2 + d^2, \quad z = ac + bd.$$

Từ đó chứng minh rằng mọi số nguyên tố $$p = 4q + 1$$ luôn có thể biểu diễn dưới dạng tổng hai số chính phương.

*Lời giải.* Xét số nguyên dương $$z_0$$. Giả sử mệnh đề đúng với mọi bộ ba số $$(x, y, z)$$ (với $$z < z_0$$), ta sẽ chứng minh rằng nó cũng đúng với $$z = z_0$$.

Dễ thấy ta chỉ cần xét bộ số $$(x_0, y_0, z_0)$$ với $$z_0 > 1$$ và $$x_0 < y_0$$. Đặt

$$x = x_0, \quad y = x_0 + y_0 - 2z_0, \quad z = z_0 - x_0.$$

Khi đó $$(x, y, z)$$ là các số nguyên dương thoả mãn $$xy - z^2 = 1$$ và $$z < z_0$$. Theo giả thiết, tồn tại các số nguyên $$a, b, c, d$$ sao cho

$$x = a^2 + b^2, \quad y = c^2 + d^2, \quad z = ac + bd.$$

Từ đó ta tính được

$$x_0 = a^2 + b^2, \quad y_0 = (a + c)^2 + (b + d)^2, \quad z_0 = a(a + c) + b(b + d).$$

Tiếp theo, nếu đặt $$z = (2q)!$$ và áp dụng định lý Wilson, ta có

$$\begin{aligned}
z^2 = (2q)!(2q)(2q - 1)\dots 1 &\equiv (2q)![-(2q + 1)][-(2q + 2)]\dots(-4q) \\
&\equiv (-1)^{2q}(4q)! \equiv -1 \pmod p.
\end{aligned}$$

Vậy $$p$$ là ước của $$z^2 + 1$$, do đó theo kết quả trên thì $$p$$ có thể được biểu diễn dưới dạng tổng hai số chính phương. $$\square$$

*Nhận xét.* Sử dụng các kiến thức liên quan đến vành số nguyên Gauss, ta chứng minh được kết quả tổng quát hơn như sau: Nếu $$a, b, c, d$$ là các số nguyên dương sao cho $$a^2 + b^2 = cd$$, khi đó tồn tại các số nguyên $$x, y, z, w, t$$ thoả mãn

$$a = t(xz - yw), \quad b = t(xw + yz), \quad c = t(x^2 + y^2), \quad d = t(z^2 + w^2).$$

Tiếp theo, ta sẽ chứng minh bổ đề quan trọng sau của nhà toán học người Na Uy, Axel Thue (1863 – 1922).

**Bổ đề 1 (Thue).** Nếu $$p$$ là số nguyên tố và $$a$$ là số nguyên không chia hết cho $$p$$ thì phương trình đồng dư

$$ax \equiv y \pmod p$$

có nghiệm $$x_0, y_0$$, với $$0 < \lvert x_0\rvert, \lvert y_0\rvert < \sqrt{p}$$.

*Lời giải.* Đặt $$b = \lfloor \sqrt{p} \rfloor$$ thì ta thấy rằng tồn tại $$(b + 1)^2 > p$$ số nguyên có dạng $$ax - y$$, trong đó $$x, y \in \{0, 1, \dots, b\}$$. Vậy tồn tại hai cặp $$(x_1, y_1) \neq (x_2, y_2)$$ sao cho

$$ax_1 - y_1 \equiv ax_2 - y_2 \pmod p.$$

Đặt $$x_0 = x_1 - x_2$$, $$y_0 = y_1 - y_2$$. Khi đó

$$ax_0 \equiv y_0 \pmod p,$$

và $$0 < \lvert x_0\rvert, \lvert y_0\rvert < \sqrt{p}$$. $$\square$$

Bổ đề sau tổng quát hoá một trường hợp riêng có lẽ đã quen thuộc với nhiều bạn đọc.

**Bổ đề 2.** Giả sử $$p = (2k + 1)2^t + 1$$ là một số nguyên tố, với $$t$$ là số nguyên dương và $$k$$ là số tự nhiên. Nếu $$x, y$$ là các số tự nhiên mà $$x^{2^t} + y^{2^t} \mathrel{\vdots} p$$ thì $$x$$ và $$y$$ đều chia hết cho $$p$$.

*Lời giải.* Giả sử $$x$$ và $$y$$ đều không chia hết cho $$p$$. Theo định lý Fermat nhỏ, ta có

$$x^{p-1} + y^{p-1} \equiv 2 \pmod p.$$

Mặt khác,

$$x^{p-1} + y^{p-1} = \left(x^{2^t}\right)^{2k+1} + \left(y^{2^t}\right)^{2k+1} \mathrel{\vdots} x^{2^t} + y^{2^t} \mathrel{\vdots} p,$$

dẫn đến mâu thuẫn. Ta hoàn tất chứng minh. $$\square$$

**Định lý 1 (Fermat).** Số nguyên tố $$p$$ có thể biểu diễn được dưới dạng tổng của hai số chính phương khi và chỉ khi $$p = 2$$ hoặc $$p \equiv 1 \pmod 4$$.

*Lời giải.* Nếu $$p = 2$$ thì $$p = 1^2 + 1^2$$.

Ta thấy rằng, từ Bổ đề 2 cho trường hợp $$t = 1$$, số nguyên tố $$p$$ không thể biểu diễn dưới dạng tổng của hai số chính phương nếu $$p \equiv 3 \pmod 4$$.

Nếu $$p = 4k + 1$$ thì theo tiêu chuẩn Euler:

$$\left(\frac{-1}{p}\right) = (-1)^{\frac{p-1}{2}} = 1,$$

hay tồn tại số nguyên $$a$$ thoả mãn $$a^2 \equiv -1 \pmod p$$. Mặt khác, theo Bổ đề Thue thì tồn tại các số nguyên $$x, y$$, với $$0 < \lvert x_0\rvert, \lvert y_0\rvert < \sqrt{p}$$ và

$$ax \equiv y \pmod p \Rightarrow a^2x^2 \equiv -x^2 \equiv y^2 \pmod p.$$

Vậy $$2p > (x^2 + y^2) \mathrel{\vdots} p$$, suy ra $$p = x^2 + y^2$$. Hoàn tất chứng minh. $$\square$$

Có nhiều cách phân tích số nguyên tố dạng $$4k + 1$$ thành tổng hai bình phương, trong đó nhà toán học Gauss chỉ ra một cách xây dựng đơn giản vào năm 1825, dựa trên định lý sau.

**Định lý 2.** Nếu $$p = 4k + 1$$ là số nguyên tố thì $$p = x^2 + y^2$$, với $$0 < \lvert x_0\rvert, \lvert y_0\rvert < \sqrt{p}$$ và

$$x \equiv \frac{1}{2}\binom{2k}{k} \pmod p, \quad y \equiv (2k)!x \pmod p.$$

Gauss đã không chứng minh điều này, và các chứng minh của Cauchy và Jacobsthal sau đó đều không đơn giản.

Tiếp theo, ta quan tâm đến số cách biểu diễn một số nguyên dương dưới dạng tổng hai số chính phương, và bắt đầu với đồng nhất thức mang nhiều ứng dụng sau.

**Đồng nhất thức 1.** Với $$x_1, x_2, y_1, y_2, d$$ là các số thực thì

$$(x_1^2 + dy_1^2)(x_2^2 + dy_2^2) = (x_1x_2 \pm dy_1y_2)^2 + d(x_1y_2 \mp x_2y_1)^2.$$

**Định lý 3.** Giả sử $$a, b$$ là các số tự nhiên cho trước, khi đó không có quá một cách biểu diễn số nguyên tố $$p$$ thành dạng $$ax^2 + by^2$$, với $$x, y$$ là các số tự nhiên. Trường hợp $$a = b = 1$$ thì ta bỏ qua tính thứ tự của các thành phần.

*Lời giải.* Giả sử số nguyên tố $$p$$ có hai cách phân tích

$$p = ax^2 + by^2 = am^2 + bn^2,$$

trong đó $$x, y, m, n$$ là các số tự nhiên. Ta nhận được

$$p^2 = (axm + byn)^2 + ab(xn - ym)^2 = (axm - byn)^2 + ab(xn + ym)^2.$$

Ngoài ra,

$$(axm + byn)(xn + ym) = mn(ax^2 + by^2) + xy(am^2 + bn^2) = p(mn + xy).$$

Vì vậy có ít nhất một thừa số ở vế trái của đẳng thức trên chia hết cho $$p$$.

Nếu $$p \mid (axm + byn)$$ thì ta suy ra $$xn - ym = 0$$ nên $$p = axm + byn$$, dẫn đến

$$px = ax^2m + byxn = m(ax^2 + by^2) = pm \Rightarrow x = m, \; y = n.$$

Nếu $$p \mid (xn + ym)$$ thì ta suy ra $$axm - byn = 0$$ và $$p^2 = ab(xn + ym)^2$$. Dễ thấy $$a = b = 1$$ nên $$p = xn + ym$$ và $$xm - yn = 0$$. Suy ra

$$px = x^2n + xym = n(x^2 + y^2) = pn \Rightarrow x = n, \; y = m.$$

Hoàn tất chứng minh. $$\square$$

**Bổ đề 3.** Số tự nhiên có dạng $$4k + 1 > 1$$ là số nguyên tố khi và chỉ khi nó có đúng một cách biểu diễn (không tính các hoán vị) dưới dạng tổng của hai số chính phương nguyên tố cùng nhau.

*Lời giải.* Theo Định lý 1 và 3, điều kiện cần dễ dàng được chứng minh. Để chứng minh điều kiện đủ, ta chứng minh bổ đề sau.

**Bổ đề 4.** Nếu hai số tự nhiên có dạng $$4k + 1 > 1$$ là tổng của hai số chính phương thì tích của chúng không thoả mãn các điều kiện của Bổ đề 3.

*Lời giải.* Giả sử $$m = a^2 + b^2$$, $$n = c^2 + d^2$$, với $$a, b, c, d$$ nguyên. Ta có

$$mn = (ac + bd)^2 + (ad - bc)^2 = (ac - bd)^2 + (ad + bc)^2.$$

Giả sử hai biểu diễn này chỉ sai khác thứ tự hạng tử thì $$ac + bd = ad + bc$$ hoặc $$ac + bd = \lvert ac - bd\rvert$$.

Trong trường hợp đầu, ta suy ra $$a = b$$ hoặc $$c = d$$, vô lý do $$m, n$$ lẻ. Trong trường hợp sau, $$ac + bd = ac - bd$$ hoặc $$ac + bd = bd - ac$$. Cả hai đều chỉ ra hai số chính phương có tổng là $$mn$$ không nguyên tố cùng nhau, trái với điều kiện trong Bổ đề 3. Bổ đề được chứng minh. $$\square$$

Trở lại Bổ đề 3. Giả sử $$s = 4k + 1 > 1$$ thoả mãn các điều kiện trong Bổ đề 3 và là hợp số.

Gọi $$p$$ là ước nguyên tố của $$s$$. Nếu $$p$$ có dạng $$4t + 3$$, theo Định lý 1, hai số chính phương có tổng bằng $$s$$ đều chia hết cho $$p$$ nên không nguyên tố cùng nhau, trái với giả thiết. Vậy $$p$$ có dạng $$4t + 1$$ và là tổng của hai số chính phương. Kết hợp với Bổ đề 4, ta suy ra điều mâu thuẫn với giả thiết. Bổ đề được chứng minh. $$\square$$

**Bổ đề 5.** Nếu $$p$$ là số nguyên tố có dạng $$4t + 1$$ thì với $$k = 1, 2, \dots$$ thì số $$p^k$$ có đúng một cách biểu diễn thành tổng hai bình phương các số tự nhiên nguyên tố cùng nhau.

*Lời giải.* Theo Bổ đề 3 thì bài toán đúng với $$k = 1$$.

Giả sử bổ đề đúng đến giá trị $$k$$ nào đó. Khi đó tồn tại các số tự nhiên $$c, d$$ nguyên tố cùng nhau thoả $$p^k = c^2 + d^2$$. Cũng tồn tại các số tự nhiên $$a, b$$ nguyên tố cùng nhau mà $$p = a^2 + b^2$$. Vì vậy

$$p^{k+1} = (ac + bd)^2 + (ad - bc)^2 = (ad + bc)^2 + (ac - bd)^2.$$

Nếu mỗi số $$ad - bc$$ và $$ac - bd$$ đều chia hết cho $$p$$ thì $$cd(a^2 - b^2) \mathrel{\vdots} p$$. Do $$p^k = c^2 + d^2$$ và $$(c, d) = 1$$ nên $$(c, p) = (d, p) = 1$$ và $$(a^2 - b^2) \mathrel{\vdots} p$$, cùng với $$p = a^2 + b^2$$, ta suy ra $$a, b$$ cùng chia hết cho $$p$$, trái giả thiết.

Vậy ít nhất một trong hai số $$ad - bc$$ và $$ac - bd$$ không chia hết cho $$p$$. Giả sử số đó là $$ad - bc$$ thì $$ac + bd$$ cũng không chia hết cho $$p$$ và chúng nguyên tố cùng nhau, cho ta cách biểu diễn cần tìm. Theo nguyên lý quy nạp thì bài toán đúng với mọi $$k$$ nguyên dương.

Bây giờ giả sử số $$p^k$$ nào đó có hai cách biểu diễn phân biệt. Đặt

$$p^k = a^2 + b^2 = c^2 + d^2,$$

với $$(a, b) = (c, d) = 1$$ và $$a \geqslant b, c \geqslant d, a > c$$. Ta có

$$p^{2k} = (ac + bd)^2 + (ad - bc)^2 = (ad + bc)^2 + (ac - bd)^2,$$

và

$$(ac + bd)(ad + bc) = (ab + cd)p^k.$$

Do đó có ít nhất một trong hai số $$ac + bd$$ và $$ad + bc$$ chia hết cho $$p$$. Nếu cả hai số đều chia hết cho $$p$$ thì tương tự như trên, ta suy ra điều mâu thuẫn. Vậy có đúng một trong hai số chia hết cho $$p^k$$.

Nếu $$(ac + bd) \mathrel{\vdots} p^k$$ thì $$ad - bc = 0$$, mà $$(a, b) = (c, d) = 1$$ nên $$a = c$$, vô lý. Tương tự với trường hợp còn lại. Bổ đề được chứng minh hoàn toàn. $$\square$$

**Bổ đề 6.** Nếu $$m, n$$ là các số tự nhiên lẻ nguyên tố cùng nhau và mỗi số là tổng của hai số chính phương nguyên tố cùng nhau thì tích của chúng có ít nhất hai cách biểu diễn thành tổng hai số chính phương nguyên tố cùng nhau (không tính các hoán vị).

*Lời giải.* Giả sử $$m, n$$ là các số tự nhiên lẻ nguyên tố cùng nhau và $$a, b, c, d$$ là các số tự nhiên thoả mãn $$(a, b) = (c, d) = 1$$ và $$m = a^2 + b^2$$, $$n = c^2 + d^2$$, với $$a \geqslant b, c \geqslant d$$. Khi đó

$$mn = (ac + bd)^2 + (ad - bc)^2 = (ad + bc)^2 + (ac - bd)^2.$$

Dễ thấy các biểu diễn $$mn$$ trên là phân biệt. Ta cần chứng minh $$(ac + bd, ad - bc) = 1$$ và $$(ad + bc, ac - bd) = 1$$.

Giả sử $$ac + bd$$ và $$ad - bc$$ có ước nguyên tố chung $$p$$. Vậy $$m$$ hoặc $$n$$ chia hết cho $$p$$. Giả sử $$m$$ chia hết cho $$p$$ thì từ đẳng thức

$$(ac + bd)(ad + bc) = cdm + abn,$$

ta thấy $$a$$ hoặc $$b$$ chia hết cho $$p$$. Lại có $$m = a^2 + b^2$$ nên $$a$$ và $$b$$ cùng chia hết cho $$p$$, vô lý. Tương tự cho các trường hợp còn lại. Bổ đề được chứng minh. $$\square$$

Từ các bổ đề trên, ta thu được định lý sau.

**Định lý 4.** Số nguyên dương $$n$$ có thể biểu diễn dưới dạng $$q$$ hoặc $$2q$$, với $$q$$ là tích các số nguyên tố có dạng $$4m + 1$$ khi và chỉ khi $$n$$ là tổng của hai số chính phương nguyên tố cùng nhau.

Các kết quả trên có dạng tổng quát như sau, nhưng do khuôn khổ bài viết, cách chứng minh có thể được tham khảo tại [2].

**Định lý 5.** Đặt $$r(n)$$ là số cách biểu diễn số tự nhiên $$n > 1$$ thành tổng của hai số chính phương nguyên tố cùng nhau (không tính thứ tự thành phần). Khi đó

$$r(n) = 0$$

nếu $$n \mathrel{\vdots} 4$$ hoặc tồn tại số nguyên tố $$p \equiv 3 \pmod 4$$ là ước của $$n$$; nếu không thì

$$r(n) = 2^{d-1},$$

trong đó $$d$$ là số ước nguyên tố lẻ phân biệt của $$n$$.

**Định lý 6.** Đặt $$n = 2^r \prod p_i^{s_i} \prod q_i^{t_i}$$, với $$p_i \equiv 1 \pmod 4$$ và $$q_i \equiv 3 \pmod 4$$. Số $$n$$ có thể biểu diễn được dưới dạng tổng hai số chính phương khi và chỉ khi $$t_i$$ chẵn với mọi $$i$$.

*Lời giải.* Giả sử $$n$$ có thể biểu diễn dưới dạng tổng hai số chính phương và tồn tại $$t_i$$ lẻ sao cho

$$n = x^2 + y^2 = q_i^{t_i} b,$$

với $$(b, q_i) = 1$$. Theo Bổ đề 2 thì $$x = q_i x_1$$, $$y = q_i x_2$$, dẫn đến $$x_1^2 + y_1^2 = q_i^{t_i - 2} b$$. Sau một số hữu hạn bước lặp lại, ta thu được

$$x_k^2 + y_k^2 = q_i b,$$

dẫn đến điều vô lý.

Đặt $$\mathbb{D} = \{n \mid n \in \mathbb{N}, n = x^2 + y^2\}$$. Giả sử $$t_i$$ chẵn với mọi $$i$$. Do $$2 \in \mathbb{D}$$, $$p_i \in \mathbb{D}$$ nên theo Đồng nhất thức 1 thì tồn tại số nguyên $$x, y$$ thoả mãn $$x^2 + y^2 = 2^r \prod p_i^{s_i}$$. Do $$t_i$$ chẵn với mọi $$i$$ nên $$\prod q_i^{t_i} = h^2$$ và $$n = (xh)^2 + (yh)^2$$, hoàn tất chứng minh. $$\square$$

**Ví dụ 3 (American Mathematical Monthly).** Chứng minh rằng tồn tại dãy các số nguyên liên tiếp có độ dài lớn bất kì sao cho không có số nào là tổng của hai số chính phương.

*Lời giải.* Do có vô hạn số nguyên tố có dạng $$4k + 3$$ nên với $$n$$ lớn bất kì, tồn tại $$n$$ số nguyên tố có dạng $$4k + 3$$, đặt là $$p_1, p_2, \dots, p_n$$. Theo Định lý Thặng dư Trung Hoa thì tồn tại $$x$$ sao cho

$$\begin{cases}
x \equiv p_1 - 1 \pmod{p_1^2} \\
x \equiv p_2 - 2 \pmod{p_2^2} \\
\dots \\
x \equiv p_n - n \pmod{p_n^2}
\end{cases}$$

Kết hợp với Định lý 6, ta thu được mỗi số $$x + 1, x + 2, \dots, x + n$$ không thể biểu diễn dưới dạng tổng của hai số chính phương do $$x + i$$ chia hết cho $$p_i$$ nhưng không chia hết cho $$p_i^2$$. $$\square$$

**Ví dụ 4 (Korean MO 2017).** Tìm tất cả các số nguyên tố $$p$$ sao cho tồn tại số nguyên $$n$$ và số nguyên dương $$k, m$$ sao cho

$$\frac{(mk^2 + 2)p - (m^2 + 2k^2)}{mp + 2} = n^2.$$

*Lời giải.* Sau một vài biến đổi đại số cơ bản, bài toán tương đương với việc tìm các số nguyên tố $$p$$ sao cho tồn tại các số nguyên $$a, b, c$$ với ít nhất hai trong ba số này không âm sao cho

$$p = \frac{a^2 + b^2 + c^2}{2 + abc}.$$

Ta sẽ chứng minh $$p$$ không có dạng $$4k + 3$$. Cố định số nguyên tố $$p$$, ta giả sử $$(a, b, c)$$ là một nghiệm của phương trình trên với tổng $$a + b + c$$ nhỏ nhất. Viết lại dưới dạng phương trình bậc hai:

$$a^2 - (bcp)a + (b^2 + c^2 - 2p) = 0.$$

Nếu $$abc = 0$$, không mất tính tổng quát, cho $$c = 0$$ thì $$p = \frac{a^2 + b^2}{2}$$, suy ra $$p = 2$$ (loại do không tồn tại $$m, k, n$$ tương ứng) hoặc $$p \equiv 1 \pmod 4$$.

Nếu không, giả sử $$a \geqslant b \geqslant c$$. Trường hợp $$c < 0$$, dễ thấy $$2 + abc > 0$$, suy ra $$(a, b, c) = (1, 1, -1)$$ và $$p = 3$$. Trường hợp $$c > 0$$ thì

$$a = \frac{pbc - \sqrt{(pbc)^2 - 4b^2 - 4c^2 + 8p}}{2}.$$

Do $$a \geqslant b$$ nên

$$\begin{gathered}
pbc - \sqrt{(pbc)^2 - 4b^2 - 4c^2 + 8p} \geqslant 2b, \\
2b^2 + c^2 \geqslant 2p + pb^2c.
\end{gathered}$$

Do $$b \geqslant c > 0$$ nên

$$3b^2 \geqslant 2b^2 + c^2 > pb^2c,$$

suy ra $$p = 2$$ (loại do không tồn tại $$m, k, n$$ tương ứng). Vậy $$p = 3$$ hoặc $$p \equiv 1 \pmod 4$$.

Với $$(m, k, n) = (4, 1, 0)$$ thì $$p = 3$$. Với $$p \equiv 1 \pmod 4$$ thì tồn tại các số nguyên dương $$x, y$$ sao cho $$x^2 + y^2 = p$$. Ta chọn $$(m, k, n) = (p(x^2 - y^2), x, y)$$. Kết thúc bài toán. $$\square$$

## 2. Các số nguyên tố có dạng $$x^2 \pm ny^2$$

Xác định các số nguyên tố có dạng $$x^2 \pm ny^2$$ là một vấn đề thú vị và không hề đơn giản, bạn đọc có thể đọc các nghiên cứu một cách chi tiết tại [5]. Trong phần này, xin chỉ đi qua các kết quả kinh điển với lời giải sơ cấp, và mở đầu là giả thuyết của Fermat trong một lá thư gửi cho Pascal vào năm 1654.

**Định lý 7.** Số nguyên tố lẻ $$p$$ có thể biểu diễn được dưới dạng $$a^2 + 2b^2$$ với duy nhất một cặp số tự nhiên $$(a, b)$$ khi và chỉ khi $$p \equiv 1, 3 \pmod 8$$.

*Lời giải.* Nếu $$p = a^2 + 2b^2$$ thì đặt $$b'$$ là nghịch đảo modulo $$p$$ của $$b$$, ta có

$$(ab')^2 \equiv -2(bb')^2 \equiv -2 \pmod p,$$

hay $$-2$$ là số chính phương modulo $$p$$. Áp dụng các tính chất của thặng dư bình phương:

$$1 = \left(\frac{-2}{p}\right) = \left(\frac{-1}{p}\right)\left(\frac{2}{p}\right) = (-1)^{\frac{p-1}{2}} \cdot (-1)^{\frac{p^2-1}{8}} = (-1)^{\frac{(p-1)(p+5)}{8}}.$$

Từ đó ta suy ra được $$p \equiv 1 \pmod 8$$ hoặc $$p \equiv 3 \pmod 8$$.

Ngược lại, giả sử $$p \equiv 1, 3 \pmod 8$$. Khi đó tồn tại $$n \in \mathbb{N}$$ sao cho $$n^2 \equiv -2 \pmod p$$. Theo Bổ đề Thue thì tồn tại $$a, b$$ nguyên với $$0 < a, b < \sqrt{p}$$ sao cho $$(nb - a) \mathrel{\vdots} p$$, suy ra

$$(n^2b^2 - a^2) \mathrel{\vdots} p \Rightarrow 3p > a^2 + 2b^2 = pk, \quad k \in \{1, 2\}.$$

Nếu $$k = 1$$ thì ta có điều cần chứng minh. Nếu $$k = 2$$ thì $$b$$ chẵn và $$p = a^2 + 2\left(\frac{b}{2}\right)^2$$.

Để chứng minh tính duy nhất của cặp số $$(a, b)$$, giả sử tồn tại $$a, b, a', b' \in \mathbb{N}$$ sao cho

$$p = a^2 + 2b^2 = a'^2 + 2b'^2,$$

và $$nb - a = pw$$, $$nb' - a' = pz$$, với $$w, z \in \mathbb{Z}$$. Theo Đồng nhất thức 1,

$$p^2 = (aa' + 2bb')^2 + 2(a'b - ab')^2.$$

Vậy $$0 < aa' + 2bb' \leqslant p$$. Mặt khác,

$$aa' + 2bb' = (nb - pw)(nb' - pz) + 2bb' = bb'(n^2 + 2) + p(pwz - nbz - wnb'),$$

nên $$(aa' + 2bb') \mathrel{\vdots} p$$, có nghĩa là $$aa' + 2bb' = p$$ và $$a'b - ab' = 0$$. Từ đây dễ dàng thu được $$a = a'$$ và $$b = b'$$. Hoàn tất chứng minh. $$\square$$

*Nhận xét.* Nếu $$p$$ là số nguyên tố có dạng $$8k - 1$$ hoặc $$8k - 3$$ và $$(a^2 + 2b^2) \mathrel{\vdots} p$$, thì $$a$$ và $$b$$ cùng chia hết cho $$p$$.

Từ đó ta đi đến định lý sau.

**Định lý 8.** Số nguyên dương $$n$$ có thể biểu diễn được dưới dạng $$a^2 + 2b^2$$ với $$a, b$$ là các số nguyên khi và chỉ khi với mọi ước nguyên tố $$p$$ của $$n$$ mà $$p \equiv 5, 7 \pmod 8$$, số mũ của $$p$$ trong phân tích $$n$$ ra thừa số nguyên tố là số chẵn.

*Lời giải.* Đặt $$n = s^2 m$$ với $$m$$ không có ước chính phương. Giả sử với mọi ước nguyên tố $$p \equiv 5, 7 \pmod 8$$ của $$n$$, số mũ của $$p$$ trong phân tích $$n$$ ra thừa số nguyên tố là số chẵn. Theo Định lý 7, mọi ước nguyên tố của $$m$$ đều có dạng $$x^2 + 2y^2$$, nên theo Đồng nhất thức 1 thì ta có điều cần chứng minh.

Giả sử $$n = x^2 + 2y^2$$ với $$(x, y) = d$$. Xét ước nguyên tố $$p$$ của $$n$$ thoả $$p \equiv 5, 7 \pmod 8$$. Đặt $$v_p(n) = c$$ và $$v_p(d) = r$$. Ta sẽ chứng minh $$c = 2r$$ là số chẵn.

Đặt $$x = da, y = db$$. Khi đó $$n = d^2(a^2 + 2b^2) = d^2t$$, ta suy ra $$v_p(t) = c - 2r$$. Giả sử rằng $$c > 2r$$. Nếu $$p$$ là ước của $$ab$$ thì từ $$(a^2 + 2b^2) \mathrel{\vdots} p$$, ta suy ra $$(a, b) \geqslant p$$, mâu thuẫn. Vậy $$p$$ không là ước của $$ab$$.

Đặt $$u = ab^{p-2}$$ thì

$$b^2(u^2 + 2) \equiv (ab^{p-1})^2 + 2b^2 \equiv a^2 + 2b^2 \equiv 0 \pmod p.$$

Vậy $$(u^2 + 2) \mathrel{\vdots} p$$ hay $$-2$$ là số chính phương modulo $$p$$, vô lý do $$p \equiv 5, 7 \pmod 8$$. Ta hoàn tất chứng minh. $$\square$$

**Định lý 9.** Số nguyên tố lẻ $$p$$ có thể biểu diễn được dưới dạng $$\pm p = a^2 - 2b^2$$ với vô số cặp số nguyên $$(a, b)$$ khi và chỉ khi $$p \equiv 1, 7 \pmod 8$$.

*Lời giải.* Nếu $$\pm p = a^2 - 2b^2$$ và $$p \equiv 3, 5 \pmod 8$$ thì do $$a$$ lẻ nên $$b^2 \equiv 2, 3 \pmod 4$$, vô lý. Tiếp tục, để ý rằng $$p \equiv 1, 7 \pmod 8$$ tương đương với $$2$$ là số chính phương modulo $$p$$, tương tự như cách chứng minh Định lý 7, ta suy ra được $$p = 2b^2 - a^2$$. Mặt khác,

$$p = 2b^2 - a^2 = (a + 2b)^2 - 2(a + b)^2.$$

Tiếp theo, ta sử dụng hai dãy số của Theon Thành Smyrna (thế kỉ I-II), được biết đến là hai dãy số cạnh và đường chéo

$$s_1 = d_1 = 1, \quad s_{n+1} = s_n + d_n, \quad d_{n+1} = 2s_n + d_n, \quad \forall n \in \mathbb{N}.$$

Bằng quy nạp, ta có $$d_n^2 - 2s_n^2 = (-1)^n$$. Do đó

$$p = (d_{2n}^2 - 2s_{2n}^2)(x^2 - 2y^2) = (d_{2n}x - 2s_{2n}y)^2 - 2(d_{2n}y + s_{2n}x)^2.$$

Vậy có vô số cách biểu diễn số nguyên tố $$p$$ dưới mỗi dạng trên. $$\square$$

*Nhận xét.* Nếu $$p$$ là số nguyên tố có dạng $$8k - 3$$ hoặc $$8k + 3$$ và $$(a^2 - 2b^2) \mathrel{\vdots} p$$, thì $$a$$ và $$b$$ cùng chia hết cho $$p$$.

**Định lý 10.** Chứng minh rằng số nguyên tố $$p$$ có thể biểu diễn dưới dạng $$p = x^2 + 3y^2$$, với $$x, y$$ là các số nguyên khi và chỉ khi $$p = 3$$ hoặc $$p \equiv 1 \pmod 3$$.

*Lời giải.* Dễ thấy rằng nếu $$p = x^2 + 3y^2$$ thì $$p = 3$$ hoặc $$p \equiv 1 \pmod 3$$.

Ngược lại, giả sử $$p = 3$$ hoặc là số nguyên tố có dạng $$3k + 1$$. Để ý rằng $$3 = 0^2 + 3 \cdot 1^2$$. Mặt khác, khi $$p$$ là số nguyên tố có dạng $$3k + 1$$, tồn tại số nguyên $$a$$ sao cho $$a^2 \equiv -3 \pmod p$$. Mặt khác, áp dụng Bổ đề Thue thì tồn tại $$x, y$$ nguyên thoả mãn $$0 < x, y < \sqrt{p}$$ và $$p \mid (a^2 y^2 - x^2)$$. Từ đó suy ra $$4p > x^2 + 3y^2 = hp$$, với $$h \in \{1, 2, 3\}$$.

Nếu $$h = 1$$ thì ta suy ra điều phải chứng minh. Nếu $$h = 2$$ thì $$x^2 + 3y^2 = 2p \equiv 2 \pmod 3$$, vô lý. Nếu $$h = 3$$ thì $$x$$ chia hết cho $$3$$ và $$p = y^2 + 3\left(\frac{x}{3}\right)^2$$. $$\square$$

Bằng kiến thức toán cao cấp, các nhà toán học đã chứng minh được định lý sau.

**Định lý 11.** Số nguyên dương $$n$$ có thể biểu diễn dưới dạng $$n = x^2 + 3y^2$$, với $$x, y$$ nguyên khi và chỉ khi mọi ước nguyên tố dạng $$3k - 1$$ của $$n$$ đều có số mũ chẵn.

Áp dụng Định lý 6, ta suy ra được định lý sau.

**Định lý 12.** Số nguyên tố $$p$$ có thể biểu diễn được dưới dạng $$x^2 + 4y^2$$, với $$x, y$$ là các số tự nhiên khi và chỉ khi $$p \equiv 1 \pmod 4$$.

Một số kết quả liên quan: Với $$x, y$$ là các số nguyên dương và $$p, q$$ là số nguyên tố thì:

$$\begin{aligned}
p = x^2 - 3y^2 &\iff p \equiv 1 \pmod{12} \\
p = 3x^2 - y^2 &\iff p \equiv 11 \pmod{12} \\
p = x^2 + 5y^2 &\iff p \equiv 1, 9 \pmod{20} \\
p = x^2 - 5y^2 &\iff p \equiv 1, 4 \pmod 5 \\
p = x^2 + 6y^2 &\iff p \equiv 1, 7 \pmod{24} \\
p = x^2 + 7y^2 &\iff p \equiv 1, 2, 4 \pmod 7 \\
p = x^2 + 15y^2 &\iff p \equiv 1, 4 \pmod{15}
\end{aligned}$$

và $$p, q \equiv 3, 7 \pmod{20} \Rightarrow pq = x^2 + 5y^2$$.

**Ví dụ 5 (Korea TST 2014).** Cho $$p > 5$$ là số nguyên tố. Giả sử tồn tại số nguyên $$k$$ sao cho $$k^2 + 5$$ chia hết cho $$p$$. Chứng minh rằng tồn tại các số nguyên $$m, n$$ sao cho $$p^2 = m^2 + 5n^2$$.

*Lời giải.* Ta sẽ chứng minh rằng tồn tại số nguyên $$h$$ thoả mãn $$(h^2 + 5) \mathrel{\vdots} p^2$$. Theo giả thiết, tồn tại số nguyên $$a$$ sao cho $$k^2 = ap - 5$$. Đặt $$h = k + pt$$, với $$t \in \mathbb{Z}$$. Do

$$h^2 = ap - 5 + 2kpt + p^2t^2,$$

để $$(h^2 + 5) \mathrel{\vdots} p^2$$, ta xác định $$t$$ sao cho $$(a + 2kt) \mathrel{\vdots} p$$. Dễ thấy $$t$$ tồn tại do $$(2k, p) = 1$$.

Xét tập hợp

$$S = \{x + yh \mid 0 \leqslant x \leqslant \lfloor\sqrt[4]{5}p\rfloor, \; 0 \leqslant y \leqslant \lfloor\sqrt[4]{5}p\rfloor, \; x, y \in \mathbb{Z}\}.$$

Do $$\lvert S\rvert > p^2$$ nên tương tự cách chứng minh Bổ đề Thue, tồn tại các số nguyên $$m, n$$ sao cho $$m \equiv nh \pmod{p^2}$$, kết hợp với $$(h^2 + 5) \mathrel{\vdots} p^2$$, ta thu được $$5p^2 > m^2 + 5n^2 \mathrel{\vdots} p^2$$.

Bằng cách xét modulo $$5$$, ta có $$m^2 + 5n^2 \neq 2p^2, 3p^2$$. Nếu $$m^2 + 5n^2 = p^2$$ hoặc $$4p^2$$ thì lần lượt các cặp số $$(m, n)$$ và $$\left(\frac{m}{2}, \frac{n}{2}\right)$$ thoả mãn. $$\square$$

## 3. Tổng ba số chính phương

Diophantus nêu lên giả thuyết rằng, mọi số nguyên có dạng $$8m + 7$$ đều không là tổng của ba số chính phương, và điều này được chứng minh bởi Descartes vào năm 1638. Fermat là người đầu tiên nêu lên rằng một số nguyên dương có thể biểu diễn được dưới dạng tổng của ba số chính phương khi và chỉ khi nó không có dạng $$4^n(8m + 7)$$. Legendre chứng minh điều này vào năm 1798, và Gauss làm gọn lại vào năm 1801. Ngoài ra, trong quyển *Disquisitiones* của mình, Gauss đi xa hơn bằng cách đếm số cách biểu diễn như vậy của một số nguyên bất kì. Cũng đáng chú ý rằng, vào năm 1957, sử dụng định lý Minkowski, Ankerny chứng minh lại định lý sau theo cách đơn giản hơn.

**Định lý 13 (Gauss).** Một số nguyên dương có thể biểu diễn được dưới dạng tổng của ba số chính phương khi và chỉ khi nó không có dạng $$4^n(8m + 7)$$.

**Ví dụ 6.** Chứng minh rằng số tự nhiên là tổng ba bình phương các số hữu tỉ khi và chỉ khi nó là tổng ba bình phương các số nguyên.

*Lời giải.* Giả sử số tự nhiên $$n$$ là tổng ba bình phương các số hữu tỉ thì quy đồng các số hữu tỉ đó, ta có thể viết $$m^2n = a^2 + b^2 + c^2$$, với $$a, b, c, m$$ là các số nguyên. Nếu $$n = 4^l(8k + 7)$$ với $$k, l$$ là các số nguyên không âm thì $$m^2n = 4^r(8t + 7)$$ với $$r, t$$ là các số nguyên không âm. Nhưng theo Định lý 13 thì điều này vô lý. Vậy $$n$$ không có dạng $$4^l(8k + 7)$$ và là tổng của ba số chính phương. Điều kiện trong bài cũng là điều kiện đủ. $$\square$$

**Định lý 14.** Một số nguyên dương có dạng $$a^2 + b^2 + 2c^2$$ với $$a, b, c$$ nguyên khi và chỉ khi nó không có dạng $$4^k(16n + 14)$$, với $$k, n$$ là các số tự nhiên.

*Lời giải.* Giả sử $$t$$ là số nguyên không âm tuỳ ý thì theo Định lý 13, tồn tại $$x, y, z$$ nguyên sao cho $$4t + 2 = x^2 + y^2 + z^2$$. Dễ thấy trong các số $$x, y, z$$, có đúng hai số lẻ và một số chẵn, giả sử $$x, y$$ lẻ và $$z$$ chẵn. Khi đó

$$2t + 1 = \left(\frac{x + y}{2}\right)^2 + \left(\frac{x - y}{2}\right)^2 + 2\left(\frac{z}{2}\right)^2.$$

Vậy mọi số lẻ đều có dạng $$a^2 + b^2 + 2c^2$$. Nếu $$m \neq 4^k(8m + 7)$$ thì $$m = x^2 + y^2 + z^2$$ theo Định lý 13. Vì vậy

$$2m = (x + y)^2 + (x - y)^2 + 2z^2.$$

Còn nếu $$m = 4^k(16n + 14) = x^2 + y^2 + 2z^2$$ thì $$x, y$$ cùng tính chẵn lẻ và

$$4^k(8n + 7) = (x + y)^2 + (x - y)^2 + z^2,$$

điều này vô lý. $$\square$$

Ta cũng có hai định lý tương tự sau.

**Định lý 15.** Một số nguyên dương có dạng $$a^2 + 2b^2 + 2c^2$$, với $$a, b, c$$ nguyên khi và chỉ khi nó không có dạng $$4^k(8n + 7)$$, với $$k, n$$ là các số tự nhiên.

**Định lý 16.** Một số nguyên dương có dạng $$a^2 + 2b^2 + 4c^2$$, với $$a, b, c$$ nguyên khi và chỉ khi nó không có dạng $$4^k(16n + 14)$$, với $$k, n$$ là các số tự nhiên.

Tất cả các bộ số nguyên dương $$(a, b, c)$$, với $$a \leqslant b \leqslant c$$ sao cho mọi số lẻ đều có thể biểu diễn dưới dạng $$ax^2 + by^2 + cz^2$$ là $$(1, 1, 2)$$, $$(1, 2, 3)$$ và $$(1, 2, 4)$$. Hơn nữa,

**Định lý 17.** Không tồn tại các số nguyên dương $$(a, b, c)$$, với $$a \leqslant b \leqslant c$$ sao cho mọi số nguyên dương đều có thể biểu diễn dưới dạng $$ax^2 + by^2 + cz^2$$, trong đó $$x, y, z$$ là các số nguyên.

*Lời giải.* Thật vậy, để biểu diễn được số $$1$$ như yêu cầu thì $$a = 1$$, để biểu diễn số $$2$$ thì phải có $$b = 1$$ hoặc $$b = 2$$. Lại thấy, $$x^2 + y^2 + cz^2$$ khác $$7$$ nếu $$c = 1$$, khác $$14$$ nếu $$c = 2$$, khác $$6$$ nếu $$c = 3$$ và khác $$3$$ nếu $$c > 3$$. Hơn nữa, $$x^2 + 2y^2 + cz^2$$ khác $$7$$ nếu $$c = 2$$, khác $$10$$ nếu $$c = 3$$ hoặc $$5$$, khác $$14$$ nếu $$c = 4$$ và khác $$5$$ nếu $$c > 5$$. Hoàn tất chứng minh. $$\square$$

Trong phần còn lại của chuyên mục, xin được giới thiệu tới bạn đọc hai phương pháp vô cùng hữu dụng để biết xem một bộ số $$(a, b, c)$$ có thể biểu diễn những số nguyên nào.

**Bổ đề 7.** Cho $$k$$ là số nguyên dương. Đặt $$a_1, \dots, a_k$$ là các số nguyên dương với $$a_1 \leqslant a_2 \leqslant \dots \leqslant a_k$$. Xét

$$q := a_1x_1^2 + \dots + a_kx_k^2, \quad q_1 = 0,$$

và với $$i = 2, \dots, k$$ thì

$$q_i := a_1x_1^2 + \dots + a_{i-1}x_{i-1}^2.$$

Nếu dạng $$q$$ biểu diễn số nguyên dương $$n$$ nhưng tồn tại $$i \in \{1, 2, \dots, k\}$$ sao cho $$q_i$$ không biểu diễn được số $$n$$ thì $$a_i \leqslant n$$.

*Lời giải.* Tồn tại các số nguyên $$y_1, \dots, y_k$$ sao cho

$$n = a_1y_1^2 + \dots + a_ky_k^2.$$

Xét chỉ số $$i$$ và số nguyên dương $$n$$ sao cho dạng $$q$$ biểu diễn số $$n$$ nhưng $$q_i$$ thì không. Theo giả thiết bài toán thì $$(y_i, \dots, y_k) \neq (0, \dots, 0)$$, do đó

$$n = a_1y_1^2 + \dots + a_ky_k^2 \geqslant a_iy_i^2 + \dots + a_ky_k^2 \geqslant a_i(y_i^2 + \dots + y_k^2) \geqslant a_i.$$

Bổ đề được chứng minh. $$\square$$

**Định lý 18.** Nếu với một bộ ba số nguyên dương $$(a, b, c)$$, các số $$1, 3, 5$$ và $$15$$ có thể biểu diễn dưới dạng $$ax^2 + by^2 + cz^2$$, trong đó $$x, y, z$$ là các số nguyên thì mọi số lẻ cũng có thể biểu diễn dưới dạng này.

*Lời giải.* Xét các số nguyên dương $$a, b, c$$, với $$a \leqslant b \leqslant c$$ sao cho dạng $$ax^2 + by^2 + cz^2$$ biểu diễn các số $$1, 3, 5$$ và $$15$$. Do $$1$$ có dạng trên nên theo Bổ đề 7, $$a = 1$$.

Lại do $$3$$ có dạng $$x^2 + by^2 + cz^2$$ nên theo Bổ đề 7, $$1 \leqslant b \leqslant 3$$. Khi $$b = 1$$, do $$3$$ có dạng $$x^2 + y^2 + cz^2$$ nên theo Bổ đề 7, $$1 \leqslant c \leqslant 3$$. Khi $$b = 2$$, do $$5$$ có dạng $$x^2 + 2y^2 + cz^2$$ nên theo Bổ đề 7, $$2 \leqslant c \leqslant 5$$. Khi $$b = 3$$ thì $$5$$ có dạng $$x^2 + 3y^2 + cz^2$$ nên theo Bổ đề 7, $$3 \leqslant c \leqslant 5$$. Vậy ta thu được 10 bộ số $$(a, b, c)$$, loại bỏ các bộ không biểu diễn đủ cả bốn số $$1, 3, 5$$ và $$15$$, ta còn lại ba dạng

$$x^2 + y^2 + 2z^2, \quad x^2 + 2y^2 + 3z^2, \quad x^2 + 2y^2 + 4z^2.$$

Nhưng theo nhận xét trên thì ta suy ra điều phải chứng minh. $$\square$$

Bằng phương pháp tương tự, ta cũng có định lý sau.

**Định lý 19.** Nếu với một bộ ba số nguyên dương $$(a, b, c)$$, các số $$2, 6, 10, 14$$ và $$30$$ có thể biểu diễn dưới dạng $$ax^2 + by^2 + cz^2$$, trong đó $$x, y, z$$ là các số nguyên thì mọi số tự nhiên chia $$4$$ dư $$2$$ cũng có thể biểu diễn dưới dạng này.

## 4. Biểu diễn số dạng $$a^2 + b^2 - dc^2$$

Sau đây, ta quan tâm đến một trường hợp đặc biệt của biểu diễn số qua các bình phương. Ta gọi một số nguyên dương $$d$$ là *đặc biệt* nếu mọi số nguyên đều có thể biểu diễn dưới dạng $$m = a^2 + b^2 - dc^2$$, trong đó $$a, b, c$$ là các số nguyên dương.

**Bổ đề 8.** Mọi số đặc biệt đều không chia hết cho $$4$$.

*Lời giải.* Giả sử $$d$$ là một số đặc biệt chia hết cho $$4$$. Khi đó tồn tại các số nguyên dương $$a, b, c$$ sao cho $$a^2 + b^2 - dc^2 = 3$$, suy ra $$a^2 + b^2 \equiv 3 \pmod 4$$, trái với Định lý 6. $$\square$$

**Bổ đề 9.** Mọi số đặc biệt đều là tổng của hai số chính phương.

*Lời giải.* Xét số đặc biệt $$d$$. Tồn tại các số nguyên dương $$a, b, c$$ sao cho

$$a^2 + b^2 = d(c^2 + 1).$$

Để ý rằng $$d(c^2 + 1)$$ và $$c^2 + 1$$ đều là tổng của hai số chính phương, nên suy ra từ Định lý 6, $$d$$ cũng là tổng của hai số chính phương. $$\square$$

**Bổ đề 10.** Mọi số đặc biệt đều không có ước nguyên tố dạng $$4k + 3$$.

*Lời giải.* Giả sử $$p = 4k + 3$$ là ước nguyên tố của số đặc biệt $$d$$. Do $$d$$ là tổng của hai số chính phương theo Bổ đề 9, $$d \mathrel{\vdots} p^2$$. Lại tồn tại các số nguyên dương $$a, b, c$$ sao cho

$$a^2 + b^2 - dc^2 = p,$$

nên suy ra $$(a^2 + b^2) \mathrel{\vdots} p^2$$. Do đó $$p \mathrel{\vdots} p^2$$, vô lý. Vậy điều giả sử là sai, $$d$$ không có ước nguyên tố dạng $$4k + 3$$. $$\square$$

Dựa vào các bổ đề trên, ta đã chứng minh rằng: nếu một số nguyên là đặc biệt thì nó là $$1$$, hoặc tích của các số nguyên tố dạng $$4m + 1$$, hoặc là hai lần những số như vậy. Ta sẽ chứng minh chiều ngược lại cũng đúng, tức là: nếu $$d$$ có dạng $$q$$ hoặc $$2q$$, trong đó $$q = 1$$ hoặc $$q$$ là tích của các số nguyên tố dạng $$4m + 1$$ thì $$d$$ là số đặc biệt.

Thật vậy, ta có $$d = 1$$ là số đặc biệt dựa vào hai đồng nhất thức sau:

$$\begin{aligned}
2k - 1 &= (2t)^2 + (2t^2 - k)^2 - (2t^2 - k + 1)^2, \\
2k &= (2t^2 - 2t - k)^2 + (2t - 1)^2 - (2t^2 - 2t - k + 1)^2.
\end{aligned}$$

Xét $$d > 1$$ lẻ. Theo Định lý 4 thì $$d = x^2 + y^2$$, với $$(x, y) = 1$$. Đặt $$a = xk + \alpha$$, $$b = yk + \beta$$, $$c = k$$, trong đó $$\alpha, \beta$$ là các số nguyên. Ta có

$$a^2 + b^2 - dc^2 = 2(x\alpha + y\beta)k + \alpha^2 + \beta^2.$$

Xét cặp nghiệm $$(\alpha, \beta)$$ của phương trình

$$x\alpha + y\beta = 1.$$

Phương trình trên có một nghiệm nguyên $$(\alpha_0, \beta_0)$$. Ta đặt $$\alpha_1 = \alpha_0 + y$$ và $$\beta_1 = \beta_0 - x$$, thì $$(\alpha_1, \beta_1)$$ là một nghiệm khác. Ta lại chứng minh được $$\alpha_0^2 + \beta_0^2 \not\equiv \alpha_1^2 + \beta_1^2 \pmod 2$$. Xét hai đồng nhất thức

$$(xk + \alpha_i)^2 + (yk + \beta_i)^2 - (x^2 + y^2)k^2 = 2k + \alpha_i^2 + \beta_i^2,$$

trong đó $$i = 0, 1$$, biểu diễn mọi số nguyên chẵn lẫn lẻ, nên mọi số nguyên đều có dạng $$a^2 + b^2 - dc^2$$, với $$a, b, c$$ nguyên. Để tránh trường hợp $$a, b$$ hoặc $$c$$ bằng $$0$$, ta đặt $$\alpha_n = \alpha_0 + ny$$ và $$\beta_n = \beta_0 - nx$$ để tạo ra nhiều đồng nhất thức. Với $$n$$ đủ lớn thì những giá trị $$m$$ không thoả mãn có thể được biểu diễn với các đồng nhất thức mới này.

Bây giờ xét $$d$$ chẵn. Lại theo Định lý 4 thì $$d = x^2 + y^2$$, với $$(x, y) = 1$$ và $$x, y$$ lẻ. Tương tự trường hợp trước, nếu $$x\alpha + y\beta = 1$$ thì $$\alpha^2 + \beta^2$$ lẻ và mọi số lẻ đều có thể biểu diễn được. Xét phương trình tuyến tính

$$x\alpha + y\beta = 2.$$

Chọn một cặp nghiệm $$(\alpha_0, \beta_0)$$ và xây dựng cặp nghiệm $$(\alpha_1, \beta_1)$$ theo cách tương tự, ta chứng minh được

$$\alpha_1^2 + \beta_1^2 \equiv \alpha_0^2 + \beta_0^2 + 2 \pmod 4.$$

Ta có hai đồng nhất thức

$$(xk + \alpha_i)^2 + (yk + \beta_i)^2 - (x^2 + y^2)k^2 = 4k + \alpha_i^2 + \beta_i^2,$$

trong đó $$i = 0, 1$$, biểu diễn mọi số nguyên có dạng $$4m$$ và $$4m + 2$$, nên mọi số nguyên đều có dạng $$a^2 + b^2 - dc^2$$, với $$a, b, c$$ nguyên. Các trường hợp ngoại lệ có thể được giải quyết tương tự như khi $$d = q$$.

Kết hợp các kết quả trên, ta đi đến kết luận sau.

**Định lý 20.** Một số nguyên là đặc biệt khi và chỉ khi nó có dạng $$q$$ hoặc $$2q$$, trong đó $$q = 1$$ hoặc $$q$$ là tích của các số nguyên tố dạng $$4m + 1$$.

## 5. Tổng bốn số chính phương

Bachet vào năm 1621 lần đầu tiên nêu giả thuyết rằng mọi số tự nhiên đều là tổng của bốn số chính phương, và kiểm tra điều này đến số $$325$$. Mười lăm năm sau, Fermat tuyên bố rằng ông đã tìm ra cách chứng minh, nhưng như thường lệ, không đưa ra bất kì chi tiết nào. Phải đến năm 1772, Lagrange chứng minh một cách đầy đủ giả thuyết trên, đồng thời thừa nhận ông có được ý tưởng từ Euler, người đã dành 40 năm vật lộn với bài toán. Một năm sau đó, Euler công bố cách chứng minh đơn giản hơn. Trước hết, ta hãy cùng đến với một số kết quả cần thiết sau.

**Đồng nhất thức 2.** Với $$x, y, z, w, a, b, c, d$$ là các số thực thì

$$(x^2 + y^2 + z^2 + w^2)(a^2 + b^2 + c^2 + d^2) = r^2 + s^2 + t^2 + u^2,$$

trong đó

$$\begin{aligned}
r &= xa + yb + zc + wd, \\
s &= xb - ya + zd - wc, \\
t &= xc - yd - za + wb, \\
u &= xd + yc - zb - wa.
\end{aligned}$$

Thực ra, trong một bài viết vào ngày 4/5/1748, Euler chỉ ra nhiều đồng nhất thức như vậy, với Đồng nhất thức 2 chỉ là một trường hợp đặc biệt. Vào năm 1751, Euler tiếp tục với chứng minh bổ đề sau.

**Bổ đề 11.** Với $$p$$ là số nguyên tố, luôn tồn tại $$x, y \in \mathbb{Z}$$ sao cho $$p$$ là ước của $$x^2 + y^2 + 1$$.

*Lời giải.* Xét hai tập hợp $$A = \left\{x^2 \mid x = 0, 1, \dots, \frac{p-1}{2}\right\}$$ và $$B = \left\{-y^2 - 1 \mid y = 0, 1, \dots, \frac{p-1}{2}\right\}$$. Dễ thấy mỗi phần tử trong cùng một tập hợp đều phân biệt theo modulo $$p$$, mà $$\lvert A\rvert + \lvert B\rvert = p + 1$$ nên tồn tại $$x, y \in \left\{0, 1, \dots, \frac{p-1}{2}\right\}$$ sao cho $$x^2 + y^2 + 1 \equiv 0 \pmod p$$. $$\square$$

**Định lý 21.** Mọi số nguyên tố $$p$$ đều có thể biểu diễn dưới dạng tổng của 4 số chính phương.

*Lời giải.* Với nhận xét rằng $$2 = 0^2 + 0^2 + 1^2 + 1^2$$, ta chỉ cần xét khi $$p$$ lẻ. Đặt $$k$$ là số nguyên dương nhỏ nhất sao cho $$kp$$ là tổng của bốn số chính phương, giả sử

$$kp = x^2 + y^2 + z^2 + w^2.$$

Theo cách chứng minh Bổ đề 11, ta suy ra được $$k < p$$. Ta sẽ chỉ ra $$k = 1$$.

Nếu $$k$$ là số chẵn thì ta có thể sắp xếp lại các số $$x, y, z, w$$ sao cho

$$x \equiv y \pmod 2, \quad z \equiv w \pmod 2.$$

Ta thấy

$$\frac{k}{2} \cdot p = \left(\frac{x - y}{2}\right)^2 + \left(\frac{x + y}{2}\right)^2 + \left(\frac{z - w}{2}\right)^2 + \left(\frac{z + w}{2}\right)^2,$$

mâu thuẫn với cách chọn $$k$$.

Giả sử $$k$$ là số lẻ lớn hơn $$1$$. Khi đó ta chọn các số nguyên $$a, b, c, d$$ sao cho

$$a \equiv x \pmod k, \quad b \equiv y \pmod k, \quad c \equiv z \pmod k, \quad d \equiv w \pmod k,$$

và $$\lvert a\rvert, \lvert b\rvert, \lvert c\rvert, \lvert d\rvert < \frac{k}{2}$$. Khi đó

$$a^2 + b^2 + c^2 + d^2 = nk,$$

với $$n$$ là số nguyên không âm. Ta có

$$0 \leqslant nk = a^2 + b^2 + c^2 + d^2 < 4\left(\frac{k}{2}\right)^2 = k^2.$$

Ta không thể có $$n = 0$$ vì nếu $$n = 0$$ thì $$x, y, z, w$$ là bội số của $$k$$, suy ra $$p$$ chia hết cho $$k$$, vô lý. Từ đó suy ra $$0 < n < k$$. Kết hợp hai đẳng thức

$$k^2np = (x^2 + y^2 + z^2 + w^2)(a^2 + b^2 + c^2 + d^2) = r^2 + s^2 + t^2 + u^2,$$

với

$$\begin{aligned}
r &= xa + yb + zc + wd, \\
s &= xb - ya + zd - wc, \\
t &= xc - yd - za + wb, \\
u &= xd + yc - zb - wa.
\end{aligned}$$

Ta thấy rằng $$r, s, t, u$$ đều chia hết cho $$k$$ và

$$np = \left(\frac{r}{k}\right)^2 + \left(\frac{s}{k}\right)^2 + \left(\frac{t}{k}\right)^2 + \left(\frac{u}{k}\right)^2,$$

mâu thuẫn với cách chọn $$k$$. Từ đó suy ra $$k = 1$$, hoàn tất chứng minh. $$\square$$

Từ Định lý 21 và Đồng nhất thức 2, ta thu được kết quả số học kinh điển sau.

**Định lý 22 (Legendre).** Mọi số nguyên dương đều có thể biểu diễn dưới dạng tổng của 4 số chính phương.

**Định lý 23.** Mọi số tự nhiên đều có dạng $$x^2 + y^2 + z^2 + 4t^2$$, với $$x, y, z, t$$ nguyên.

*Lời giải.* Ta chỉ cần chứng minh định lý với các số nguyên dương $$n$$ không chia hết cho $$4$$. Theo Định lý 22 thì tồn tại $$x, y, z, w$$ sao cho $$n = x^2 + y^2 + z^2 + w^2$$. Dễ thấy tồn tại một số chẵn trong các số $$x, y, z, w$$ và suy ra điều cần chứng minh. $$\square$$

**Định lý 24.** Mọi số tự nhiên đều có dạng $$x^2 + 2y^2 + 2z^2 + 4t^2$$, với $$x, y, z, t$$ nguyên.

*Lời giải.* Dễ thấy Định lý đúng với các số $$0, 1, 2$$. Ta chỉ cần chứng minh định lý với các số nguyên tố $$p > 2$$. Lần lượt xét $$z = t = 0$$ và $$y = z = 0$$, ta thấy rằng mọi số nguyên tố chia $$8$$ dư $$1, 3, 5$$ đều có dạng trên theo Định lý 7 và Định lý 12. Xét $$p \equiv 7 \pmod 8$$. Theo Định lý 22 thì tồn tại $$x, y, z, t$$ nguyên sao cho

$$p = x^2 + y^2 + z^2 + t^2.$$

Ta có thể giả sử $$y, z$$ lẻ và $$t$$ chẵn, khi đó

$$p = x^2 + 2\left(\frac{y - z}{2}\right)^2 + 2\left(\frac{y + z}{2}\right)^2 + 4\left(\frac{t}{2}\right)^2.$$

Hoàn tất chứng minh. $$\square$$

**Định lý 25.** Mọi số tự nhiên đều có dạng $$x^2 + 2y^2 + 3z^2 + 6t^2$$, với $$x, y, z, t$$ nguyên.

*Lời giải.* Giả sử $$n$$ là số tự nhiên thì theo Định lý 22, tồn tại các số nguyên $$a, b, c, d$$ mà

$$n = a^2 + b^2 + c^2 + d^2.$$

Bằng phép đổi dấu thích hợp, ta có thể giả sử $$a + b + c = 3z$$ chia hết cho $$3$$. Lại giả sử trong ba số $$a, b, c$$ thì $$a + b = 2k$$ là số chẵn. Ta có

$$3(a^2 + b^2 + c^2) = (a + b + c)^2 + 2\left(\frac{a + b}{2} - c\right)^2 + 6\left(\frac{a - b}{2}\right)^2,$$

Ta lại có $$k - c = 3t$$ chia hết cho $$3$$ và đặt $$a - b = 2y$$. Viết lại ta được

$$a^2 + b^2 + c^2 = 3z^2 + 6t^2 + 2y^2,$$

nên $$n = d^2 + 2y^2 + 3z^2 + 6t^2$$. $$\square$$

Hai nhà toán học Ramanujan và Dickson xác định được có tất cả 54 bộ số nguyên dương $$(a, b, c, d)$$ sao cho mọi số tự nhiên đều có dạng $$ax^2 + by^2 + cz^2 + dt^2$$. Ngoài các bộ số được giới thiệu ở trên, một vài bộ số khác là $$(1, 1, 2, 2), (1, 1, 3, 3), (1, 2, 4, 8), (1, 2, 5, 10), (1, 1, 2, 8), \dots$$

## 6. Tổng các bình phương dương

Ta nói một số có tính chất $$S_m$$ nếu nó là tổng bình phương của $$m$$ số nguyên dương. Sử dụng Định lý 13, ta chứng minh được định lý sau.

**Định lý 26.** Số nguyên dương $$n$$ có tính chất $$S_4$$ khi và chỉ khi $$n$$ không thuộc dãy các số

$$1, 3, 5, 9, 11, 17, 29, 41, 2 \cdot 4^h, 6 \cdot 4^h, 14 \cdot 4^h,$$

với $$h = 0, 1, 2, \dots$$

Do khuôn khổ bài viết nên bạn đọc có thể tham khảo lời giải tại [6]. Tiếp theo, chú ý rằng $$3, 9, 11, 17, 29, 41, 6 \cdot 4^h, 14 \cdot 4^h$$ đều có tính chất $$S_3$$ còn $$1, 5$$ và các số $$2^n$$, với $$n = 1, 2, \dots$$ thì không.

**Định lý 27.** Số nguyên dương $$n$$ có tính chất $$S_3$$ hay $$S_4$$ khi và chỉ khi nó không phải là số $$1, 5$$ và $$2 \cdot 4^h$$, với $$h = 0, 1, 2, \dots$$

**Định lý 28.** Tất cả các số tự nhiên không có tính chất $$S_5$$ là

$$1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 12, 15, 18, 33.$$

*Lời giải.* Từ Định lý 26 thì mọi số lẻ lớn hơn $$41$$ đều có tính chất $$S_4$$. Vậy mọi số chẵn lớn hơn $$42$$ và mọi số lẻ lớn hơn $$45$$ đều có tính chất $$S_5$$. Ta cũng có các số $$4, 7, 10, 12, 15, 16, 18, 19, 20, 21, 22, 23, 25, 26, 27, 28, 30, 31, 33, 34, 35, 36, 37, 38, 39, 40, 42, 43, 44$$ đều có tính chất $$S_4$$. Do đó cộng thêm $$1$$ hoặc $$4$$ vào các số đó ta nhận được các số $$S_5$$. Ta kiểm tra các số còn lại, $$1, 2, 3, 4, 6, 7, 9, 10, 12, 15, 18, 33$$ không có tính chất $$S_5$$. $$\square$$

Ta kết thúc phần lý thuyết của bài viết bằng kết quả sau.

**Định lý 29.** Nếu $$m \geqslant 6$$ là số tự nhiên thì tất cả các số nguyên dương không có tính chất $$S_m$$ là $$1, 2, 3, \dots, m - 1, m + 1, m + 2, m + 4, m + 5, m + 7, m + 10, m + 13$$.

*Lời giải.* Xét số nguyên dương $$n \leqslant m + 13$$. Giả sử tồn tại các số nguyên dương $$a_1 \geqslant a_2 \geqslant \dots \geqslant a_m$$ và

$$n = a_1^2 + a_2^2 + \dots + a_m^2.$$

Do $$a_1^2 + (m - 1) \leqslant n \leqslant m + 13$$ nên $$a_1 \leqslant 3$$. Nếu $$a_1 = 1$$ thì $$m = n$$. Giả sử $$a_1 = 2$$ thì chỉ có nhiều nhất ba trong các số $$a_2, a_3, \dots, a_m$$ bằng $$2$$ vì $$n \leqslant m + 13$$. Từ đó tìm được tương ứng $$n = m + 3, m + 6, m + 9, m + 12$$. Bây giờ xét $$a_1 = 3$$ thì $$a_2 \leqslant 2$$. Nếu $$a_2 = 1$$ thì $$n = m + 8$$. Nếu $$a_2 = 2$$ thì $$a_3 = a_4 = \dots = a_m = 1$$ và $$n = m + 11$$.

Xét số nguyên dương $$n > m + 13$$. Nếu $$n = m + 28$$ thì $$n = 2 \cdot 3^2 + 4 \cdot 2^2 + (m - 6) \cdot 1^2$$ nên có tính chất $$S_m$$. Nếu không thì $$n - (m - 5) > 18$$ và khác $$33$$. Theo Định lý 28 thì số này có tính chất $$S_5$$ nên $$n = [n - (m - 5)] + (m - 5) \cdot 1^2$$ có tính chất $$S_m$$. Ta hoàn tất chứng minh. $$\square$$

## 7. Bài tập tự luyện

**Bài tập 1.** Với $$n$$ là số nguyên dương bất kì, chứng minh rằng nếu đồ thị của phương trình đường tròn $$x^2 + y^2 = n$$ đi qua một điểm hữu tỉ thì nó đi qua một điểm nguyên và vô số điểm hữu tỉ khác.

**Bài tập 2.** Chứng minh rằng với mọi số nguyên tố $$p$$ và số nguyên $$k$$, tồn tại số nguyên $$n \equiv k \pmod p$$ sao cho $$n$$ là tổng của hai số chính phương.

**Bài tập 3.** Cho $$p > 5$$ là một số nguyên tố và $$a$$ là số nguyên dương không chia hết cho $$p$$. Chứng minh rằng một trong các số sau có thể biểu diễn dưới dạng tổng hai số chính phương

$$p + a, \quad 2p + a, \quad 3p + a, \quad \dots, \quad \frac{p - 3}{2} \cdot p + a.$$

**Bài tập 4 (Iran MO 2013, vòng 3).** Cho $$p > 3$$ là số nguyên tố. Chứng minh rằng tồn tại các số nguyên $$x, y$$ sao cho

$$p = 2x^2 + 3y^2$$

khi và chỉ khi $$p \equiv 5, 11 \pmod{24}$$.

**Bài tập 5 (Iran TST 2019).** Cho số nguyên dương $$n$$, định nghĩa tập hợp $$S_n$$ gồm các số nguyên như sau

$$S_n = \{x^2 + ny^2 \mid x, y \in \mathbb{Z}\}.$$

Tìm tất cả các số nguyên dương $$n$$ sao cho tồn tại một phần tử của $$S_n$$ không thuộc bất kì tập hợp nào trong các tập hợp $$S_1, S_2, \dots, S_{n-1}$$.

**Bài tập 6.** Hỏi có thể có nhiều nhất bao nhiêu số tự nhiên liên tiếp mà mỗi số đều biểu diễn được dưới dạng tổng của ba số chính phương?

**Bài tập 7.** Chứng minh rằng một số nguyên dương có dạng $$x^2 + 2y^2 + 9z^2$$, với $$x, y, z$$ nguyên, nếu nó chia $$8$$ dư $$4$$.

## Tài liệu

[1] Hardy, Wright, *An Introduction to the Theory of Numbers*, Oxford, 1954.

[2] Richard A. Mollin, *Fundamental Number Theory with Applications*, Chapman and Hall/CRC, 2008.

[3] Dorin Andrica, Ion Cucurezeanu, Titu Andreescu, *An Introduction to Diophantine Equations: A Problem-Based Approach*, Springer, 2010.

[4] Peter D. Schumer, *Introduction to Number Theory*, Brooks - Cole Publishing Co., 1995.

[5] David A. Cox, *Primes of the Form $$x^2 + ny^2$$*, Wiley – Interscience, 1997.

[6] W. Sierpinski, *Elementary theory of numbers*, Polish Scientific Publishers, 1988.

[7] Peter Cho-Ho Lam, *Representation of Integers Using $$a^2 + b^2 - dc^2$$*, Journal of Integer Sequences, Vol. 18, 2015.

[8] Kenneth S. Williams, *A "Four Integers" Theorem and a "Five Integers" Theorem*, American Mathematical Monthly, 2015.

[9] L. E. Dickson, *Integers represented by positive ternary quadratic forms*, Bulletin of the American Mathematical Society, 1927.

[10] Trang web Art of Problem Solving: `https://artofproblemsolving.com/community`
