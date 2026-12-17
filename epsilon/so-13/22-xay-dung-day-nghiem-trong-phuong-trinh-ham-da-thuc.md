---
layout: epsilon_article
issue_slug: "so-13"
slug: "22-xay-dung-day-nghiem-trong-phuong-trinh-ham-da-thuc"
section: "Đại số"
title: "Xây dựng dãy nghiệm trong phương trình hàm đa thức"
author: "Kiều Đình Minh"
pages: "283–287"
year: 2017
lang: vi
permalink: /epsilon/so-13/xay-dung-day-nghiem-trong-phuong-trinh-ham-da-thuc/
---

*Kiều Đình Minh (THPT chuyên Hùng Vương, Phú Thọ)*

## Giới thiệu

Dãy số có nhiều ứng dụng rộng rãi trong Toán học. Việc xây dựng dãy số trong khi giải toán là quan trọng. Bài viết này chúng tôi đề cập đến việc xây dựng dãy nghiệm trong các bài toán giải phương trình hàm đa thức. Hy vọng bạn đọc sẽ tìm thấy nhiều điều bổ ích khi đọc bài viết này. Đặc biệt sẽ giúp ích cho các bạn học sinh chuẩn bị tham dự kỳ thi chọn học sinh giỏi Quốc gia.

---

**Bài toán 1.** Tìm tất cả các đa thức $$P(x) \in \mathbb{R}[x]$$ thỏa mãn $$P(0) = 0$$ và

$$P(x^2 + 1) = (P(x))^2 + 1, \quad \forall x \in \mathbb{R}.$$

*Lời giải.* Lập dãy $$(\alpha_n)$$ xác định bởi: $$\alpha_0 = 0$$, $$\alpha_{n+1} = \alpha_n^2 + 1$$, $$n = 0, 1, 2, \ldots$$ Khi đó $$(\alpha_n)$$ là dãy tăng. Mặt khác, bằng quy nạp ta chứng minh được $$P(\alpha_n) = \alpha_n$$. Do đó đa thức $$Q(x) = P(x) - x$$ có vô số nghiệm $$\alpha_n$$. Vậy $$Q(x) = 0, \forall x \in \mathbb{R}$$ hay $$P(x) = x, \forall x \in \mathbb{R}$$. Thử lại thỏa mãn. $$\square$$

*Nhận xét.* Mấu chốt của bài toán là biết sử dụng tính chất cơ bản của đa thức: Nếu $$P(x) = Q(x)$$ với vô số $$x$$ thì $$P(x) \equiv Q(x)$$ với mọi $$x$$. Từ đó xây dựng dãy số vô hạn $$(\alpha_n)$$ phù hợp.

---

**Bài toán 2.** Tìm tất cả các đa thức $$P(x) \in \mathbb{R}[x]$$ thỏa mãn $$P(0) = 6$$ và

$$P(x) = \sqrt{P(x^2 + 1) - 7} + 6, \quad \forall x \geqslant 0.$$

*Lời giải.* Từ giả thiết ta có $$P(x^2 + 1) = (P(x) - 6)^2 + 7$$ với mọi $$x$$. Lập dãy $$(\alpha_n)$$ xác định bởi

$$\alpha_0 = 0, \quad \alpha_{n+1} = \alpha_n^2 + 1, \quad n = 0, 1, \ldots$$

Bằng quy nạp ta chứng minh được $$P(\alpha_n) = \alpha_n + 6, \forall n \geqslant 0$$. Từ đó suy ra $$P(x) = x + 6$$. $$\square$$

---

**Bài toán 3.** Tìm tất cả các đa thức $$P(x) \in \mathbb{R}[x]$$ thỏa mãn

$$P(x)P(x + 1) = P(x^2 + 2), \quad \forall x \in \mathbb{R}.$$

*Lời giải.* Nếu $$P(x) \equiv c$$ thì $$c^2 = c$$, tức $$c = 0$$ hoặc $$c = 1$$. Ta có $$P(x) = 0$$, $$P(x) = 1$$.

Xét $$P(x) \neq c$$, kiểm tra trực tiếp đa thức $$P(x) = x^2 - x + 2$$ thỏa mãn bài toán. Ta thấy nếu $$P(x)$$ thỏa mãn thì $$(P(x))^n$$, $$n \in \mathbb{N}^*$$ cũng thỏa mãn.

Đặt $$\deg P = n$$. Khi đó nếu $$n$$ lẻ thì $$P(x)$$ có nghiệm $$x_0$$ suy ra $$P(x_0) = 0$$ do đó $$P(x_0^2 + 2) = 0$$. Do đó dãy số dương $$(x_n) : x_{n+1} = x_n^2 + 2, \forall n = 0, 1, \ldots$$ cũng là nghiệm. Điều này không xảy ra. Vậy $$n = 2m$$, dễ thấy hệ số cao nhất của $$P(x)$$ bằng $$1$$.

Đặt $$P(x) = (x^2 - x + 2)^m + Q(x)$$, $$\deg Q = q < 2m$$, thay vào phương trình ban đầu có

$$(x^2 + x + 2)^m Q(x) + (x^2 - x + 2)^m Q(x + 1) + Q(x)Q(x + 1) = Q(x^2 + 2), \quad \forall x \in \mathbb{R}.$$

Nếu $$Q(x) \neq c$$ thì bằng cách so sánh bậc hai vế dẫn đến $$q = 2m$$ vô lý. Vậy $$Q(x) = c$$, do đó $$P(x) = (x^2 - x + 2)^m$$ (với $$c = 0$$).

Tóm lại $$P(x) = 0$$, $$P(x) = 1$$ hoặc $$P(x) = (x^2 - x + 2)^m$$, $$\forall m \in \mathbb{N}^*$$. $$\square$$

---

**Bài toán 4.** Tìm tất cả các đa thức $$P(x) \in \mathbb{R}[x]$$ thỏa mãn

$$P(x)P(x + 1) = P(x^2 + x + 1), \quad \forall x \in \mathbb{R}.$$

*Lời giải.* Nếu $$P(x) \equiv c$$ thì $$c^2 = c$$, tức $$c = 0$$ hoặc $$c = 1$$. Ta có $$P(x) = 0$$, $$P(x) = 1$$.

Xét $$\deg P = n \geqslant 1$$. Nếu $$n$$ lẻ thì $$P(x)$$ có nghiệm thực $$x_0$$. Lập dãy số $$(\alpha_n)$$ xác định bởi

$$\alpha_1 = x_0, \quad \alpha_{n+1} = \alpha_n^2 + \alpha_n + 1, \quad n = 1, 2, \ldots$$

Bằng quy nạp thì $$P(\alpha_n) = 0, \forall n = 1, 2, \ldots$$ Mà $$(\alpha_n)$$ tăng thực sự nên $$P(x) = 0$$ có vô số nghiệm, điều này là vô lý.

Nếu $$n$$ chẵn $$n = 2m$$: Đặt $$P(x) = Q(x) + (x^2 + 1)^m$$. Thay vào phương trình ban đầu và so sánh bậc hai vế, ta được $$P(x) = (x^2 + 1)^m$$.

Tóm lại $$P(x) \equiv 0$$, $$P(x) = 1$$ hoặc $$P(x) = (x^2 + 1)^m$$, $$\forall m \in \mathbb{N}^*$$. $$\square$$

---

**Bài toán 5.** Tìm tất cả các đa thức $$P(x) \in \mathbb{R}[x]$$ sao cho

$$P(x)P(2x^2) = P(2x^3 + x), \quad \forall x \in \mathbb{R}.$$

*Lời giải.* Dễ thấy $$P(x) = 0$$, $$P(x) = 1$$ thỏa mãn. Xét $$\deg P = n \geqslant 1$$. Nếu $$n$$ lẻ thì $$P(x)$$ có nghiệm $$x_0$$. Lập dãy $$(\alpha_n)$$ xác định bởi

$$\alpha_1 = x_0, \quad \alpha_{n+1} = 2\alpha_n^3 + \alpha_n, \quad n = 1, 2, \ldots$$

Ta có $$P(\alpha_n) = 0, \forall n = 1, 2, \ldots$$ Suy ra điều vô lý (khi $$x_0 \neq 0$$; trường hợp $$x_0 = 0$$ xét riêng dẫn tới $$P(0) = 0$$).

Xét $$n = 2m$$, đặt $$P(x) = Q(x) + (x^2 + 1)^m$$. Từ đó suy ra $$P(x) = (x^2 + 1)^m$$ (hoặc theo văn bản gốc $$P(x) = x^2 + 1$$). $$\square$$

---

**Bài toán 6.** Tìm tất cả các đa thức $$P(x) \in \mathbb{R}[x]$$ sao cho

$$P(x)P(2x^2) = P(x^3 + x), \quad \forall x \in \mathbb{R}.$$

*Lời giải.* Dễ có $$P(x) = 0$$, $$P(x) = 1$$ thỏa mãn. Nếu $$\deg P = n \geqslant 1$$. Đặt

$$P(x) = a_0 x^n + a_1 x^{n-1} + \cdots + a_{n-1}x + a_n, \quad a_0 \neq 0.$$

Cho $$x = 0$$ thì $$P(0) = a_n = 0$$ hoặc $$P(0) = a_n = 1$$.

Nếu $$a_n = 0$$ thì $$P(x) = x^m Q(x)$$, $$Q(0) \neq 0$$, $$m \in \mathbb{N}^*$$. Thay vào phương trình ta có

$$(2x^2)^m Q(x)Q(2x^2) = (x^2 + 1)^m Q(x^3 + x),$$

thì $$Q(0) = 0$$, trái với giả thiết. Vậy $$a_n = 1$$. Đồng nhất hệ số cao nhất ta được $$a_0 = \frac{1}{2^n}$$.

Nếu $$n$$ lẻ thì $$P(x)$$ có nghiệm $$x_0$$. Lập dãy số $$(\alpha_n)$$ xác định bởi

$$\alpha_1 = x_0 \neq 0, \quad \alpha_{n+1} = \alpha_n^3 + \alpha_n, \quad n = 1, 2, \ldots$$

Thì dãy $$(\alpha_n)$$ đơn điệu tăng khi $$x_0 > 0$$ và đơn điệu giảm khi $$x_0 < 0$$. Từ đó, nếu đa thức đã cho có một nghiệm thực khác $$0$$ thì nó sẽ có vô số nghiệm thực. Điều này không thể xảy ra. Vậy $$P(x) \neq 0, \forall x \in \mathbb{R}$$. Suy ra $$P(x)$$ chỉ có nghiệm phức $$z_1, z_2, \ldots, z_n$$ và $$\lvert z_1 \rvert \cdot \lvert z_2 \rvert \cdots \lvert z_n \rvert = 2^n$$. Do đó tồn tại $$z_k$$ với $$\lvert z_k \rvert \geqslant 2$$. Điều này dẫn đến $$\lvert z_k^2 + 1 \rvert \geqslant \lvert z_k^2 \rvert - 1 \geqslant 3$$ và vì vậy $$\lvert z_k^3 + z_k \rvert > \lvert z_k \rvert$$. Ta thu được $$P(x)$$ có vô số nghiệm, điều này không thể xảy ra.

Tóm lại $$P(x) \equiv 0$$, $$P(x) \equiv 1$$. $$\square$$

---

**Bài toán 7.** Tìm tất cả các đa thức $$P(x) \in \mathbb{R}[x]$$ thỏa mãn $$P(0) = 0$$ *(nguyên văn: $$P(x) = 0$$)* và

$$P(x^2 - x + 1) = (P(x))^2 - P(x) + 1, \quad \forall x \in \mathbb{R}.$$

*Lời giải.* Thay $$x$$ bởi $$x - 1$$ ta được

$$P((x - 1)^2 - (x - 1) + 1) = (P(x - 1))^2 - P(x - 1) + 1,$$

tương đương

$$P(x^2 - x + 1) = (P(1 - x))^2 - P(1 - x) + 1$$

*(từ việc thay $$x$$ bởi $$1 - x$$)*. Theo giả thiết, ta có

$$(P(x))^2 - P(x) + 1 = (P(1 - x))^2 - P(1 - x) + 1,$$

hay là

$$\left[P(1 - x) + P(x) - 1\right]\left[P(1 - x) - P(x)\right] = 0.$$

Do đó một trong hai đa thức $$P(1 - x) + P(x) - 1$$ hoặc $$P(1 - x) - P(x)$$ có vô hạn nghiệm, hay $$P(1 - x) + P(x) - 1 = 0, \forall x \in \mathbb{R}$$ hoặc $$P(1 - x) - P(x) = 0, \forall x \in \mathbb{R}$$.

Thay $$x = 0$$ và $$x = 1$$ vào phương trình đã cho, ta có $$P(1) = 1$$, vậy

$$P(1 - x) + P(x) - 1 = 0, \quad \forall x \in \mathbb{R}.$$

Thay $$x = \frac{1}{2}$$ vào phương trình trên, ta có $$P\left(\frac{1}{2}\right) = \frac{1}{2}$$.

Chú ý rằng với $$x \in (0, 1)$$ thì $$0 < x < x^2 - x + 1 < 1$$ *(khi $$x \in (0, 1)$$ thực chất $$x^2 - x + 1 \in \left[\frac{3}{4}, 1\right)$$ và từ $$x_0 = \frac{1}{2}$$ dãy tăng về $$1$$)*. Xét dãy số $$(x_n)$$ xác định bởi

$$x_0 = \frac{1}{2} \in (0, 1), \quad x_n = x_{n-1}^2 - x_{n-1} + 1, \quad \forall n \geqslant 1.$$

Bằng quy nạp, ta được $$P(x_n) = x_n, \forall n \geqslant 0$$. Suy ra đa thức $$Q(x) = P(x) - x$$ có vô số nghiệm. Do đó $$Q(x) \equiv 0, \forall x \in \mathbb{R}$$ suy ra $$P(x) = x, \forall x \in \mathbb{R}$$. $$\square$$

*Nhận xét.* Dãy số $$(x_n) : x_0 = 0, x_n = x_{n-1}^2 - x_{n-1} + 1, \forall n \geqslant 1$$ là tuần hoàn nên ta không thể làm tương tự như các thí dụ trên. Mấu chốt của bài toán này là chỉ ra được $$P\left(\frac{1}{2}\right) = \frac{1}{2}$$.

---

**Bài toán 8.** Xét tập hợp các đa thức $$P(x) \neq 0$$ có hệ số thực và thỏa mãn

$$P(x^2 - 1) = P(x)P(-x), \quad \forall x \in \mathbb{R}.$$

Hãy tìm trong tập hợp đó một đa thức có bậc bé nhất nhưng có nghiệm lớn nhất.

*Lời giải.* Gọi $$x_0$$ là một nghiệm của $$P(x)$$. Khi đó $$P(x_0^2 - 1) = P(x_0)P(-x_0) = 0$$, suy ra $$x_0^2 - 1$$ cũng là nghiệm của $$P(x)$$.

Xét $$x_0 > \frac{1 + \sqrt{5}}{2}$$ ta có $$x_0^2 - 1 > x_0$$, thành thử từ một nghiệm $$x_0 > \frac{1 + \sqrt{5}}{2}$$ ta xây dựng được một dãy vô hạn các nghiệm phân biệt của $$P(x)$$. Điều này vô lý vì $$P(x)$$ là một đa thức khác $$0$$ nên có số nghiệm là hữu hạn.

Như vậy nếu $$x_0$$ là một nghiệm của $$P(x)$$ thì $$x_0 \leqslant \frac{1 + \sqrt{5}}{2}$$.

Xét đa thức $$P(x) = x^2 - x - 1$$, ta có

$$P(x^2 - 1) = (x^2 - 1)^2 - (x^2 - 1) - 1 = x^4 - 3x^2 + 1,$$

$$P(x)P(-x) = (x^2 - x - 1)(x^2 + x - 1) = x^4 - 3x^2 + 1.$$

Hơn nữa $$\frac{1 + \sqrt{5}}{2}$$ là một nghiệm của $$P(x) = x^2 - x - 1$$.

Xét đa thức bậc nhất $$P(x) = ax + b$$ $$(a^2 + b^2 > 0)$$ thì $$P(x)$$ không thỏa mãn đề bài. Tóm lại $$P(x) = x^2 - x - 1$$. $$\square$$

---

**Bài toán 9.** Chứng minh rằng nếu đa thức $$P(x)$$ thỏa mãn

$$P(2x^2 - 1) = \frac{1}{2}(P(x))^2 - 1, \quad \forall x \in \mathbb{R},$$

thì $$P(x)$$ phải là hằng số.

*Lời giải.* Xây dựng dãy $$u_1 = 1$$, $$u_2 = -1$$, $$u_n = \sqrt{\frac{u_{n-1} + 1}{2}}$$, $$\forall n \geqslant 3$$.

Ta có $$u_n < u_{n+1} < 1, \forall n \geqslant 2$$ và $$P(u_n) = \frac{1}{2}(P(u_{n+1}))^2 - 1, \forall n \geqslant 1$$.

Chú ý rằng $$P(u_n) \neq 0, \forall n \geqslant 1$$. Vì nếu $$P(u_n) = 0$$ thì suy ra $$P(u_{n-1}), P(u_{n-2}), \ldots, P(u_1)$$ là hữu tỷ, nhưng $$P(1) = 1 \pm \sqrt{3}$$. Lấy đạo hàm hai vế của phương trình đã cho, ta có

$$4x \cdot P'(2x^2 - 1) = P(x)P'(x).$$

Cho $$x = 1$$ do $$P(1) \neq 4$$ ta có $$P'(u_1) = P'(1) = 0$$. Suy ra $$0 = P'(u_2) = P'(u_3) = \cdots$$ Vì vậy $$P'(x)$$ là đa thức $$0$$ và vì vậy $$P(x)$$ là đa thức hằng. $$\square$$

---

**Bài toán 10.** Cho $$P(x), Q(x) \in \mathbb{R}[x]$$ thỏa mãn

$$P\left(1 + x + Q(x) + (Q(x))^2\right) = Q\left(1 + x + P(x) + (P(x))^2\right), \quad \forall x \in \mathbb{R}.$$

Chứng minh rằng nếu phương trình $$P(x) = Q(x)$$ có nghiệm thực thì $$P(x) = Q(x), \forall x \in \mathbb{R}$$.

*Lời giải.* Giả sử $$a \in \mathbb{R}$$ mà $$P(a) = Q(a)$$. Xét

$$b = 1 + a + Q(a) + (Q(a))^2 = 1 + a + P(a) + (P(a))^2.$$

Từ giả thiết suy ra $$P(b) = Q(b)$$. Chú ý rằng $$b = \frac{3}{4} + a + \left(Q(a) + \frac{1}{2}\right)^2 > a$$. Do đó xét dãy số $$(x_n)$$ xác định bởi

$$x_0 = a, \quad x_{n+1} = 1 + x_n + Q(x_n) + (Q(x_n))^2, \quad n = 0, 1, 2, \ldots$$

Bằng quy nạp thì $$(x_n)$$ là dãy số vô hạn tăng. Từ đó $$P(x_n) = Q(x_n), n = 1, 2, \ldots$$ Suy ra $$P(x) = Q(x), \forall x \in \mathbb{R}$$. $$\square$$

---

## Bài tập tự luyện

Trên đây, chúng tôi đã trình bày một số tình huống khác nhau cơ bản về việc xây dựng dãy nghiệm để giải các bài toán phương trình hàm đa thức. Chúng tôi hy vọng nhận được những trao đổi và góp ý chân thành từ phía bạn đọc để bài viết này đầy đủ hơn nữa. Cuối cùng xin gửi đến các bạn một số bài toán tự luyện tập.

**Bài tập 1.** Tìm tất cả các đa thức $$P(x) \in \mathbb{R}[x]$$ thỏa mãn:
- $$P(0) = 0, \quad P(x^3 + 1) = (P(x))^3 + 1, \quad \forall x \in \mathbb{R}.$$
- $$P(x)P(x - 1) = P(x^2), \quad \forall x \in \mathbb{R}.$$
- $$P(x)P(x + 1) = P(x^2 + x), \quad \forall x \in \mathbb{R}.$$
- $$P(x)P(3x^2) = P(3x^3 + x), \quad \forall x \in \mathbb{R}.$$
- $$P(x)P(2x^2 - 1) = P(x^2)P(2x - 1), \quad \forall x \in \mathbb{R}.$$

**Bài tập 2.** Chứng minh rằng không tồn tại đa thức $$P(x) \in \mathbb{R}[x]$$ có bậc $$998$$ sao cho

$$(P(x))^2 - 1 = P(x^2 + 1), \quad \forall x \in \mathbb{R}.$$

**Bài tập 3.** Cho $$P(x), Q(x) \in \mathbb{R}[x]$$ có bậc lẻ và thỏa mãn

$$P\left(1 + x + (Q(x))^2\right) = Q\left(1 + x + (P(x))^2\right), \quad \forall x \in \mathbb{R}.$$

Chứng minh rằng $$P(x) \equiv Q(x), \forall x \in \mathbb{R}$$.

**Bài tập 4.** Cho $$P(x), Q(x) \in \mathbb{R}[x]$$ khác hằng số thỏa mãn

$$P(-1) + P(0) + P(1) = Q(-1) + Q(0) + Q(1),$$

và

$$P\left(1 + x^2 + (Q(x))^4\right) = Q\left(1 + x^2 + (P(x))^4\right), \quad \forall x \in \mathbb{R}.$$

Chứng minh rằng $$P(x) \equiv Q(x), \forall x \in \mathbb{R}$$.

**Bài tập 5.** Với mỗi đa thức $$P(x) \in \mathbb{R}[x]$$, kí hiệu $$A_P$$ là tập hợp các số thực $$x$$ sao cho $$P(x) = 0$$. Tìm số phần tử nhiều nhất có thể có của $$A_P$$ khi $$P(x)$$ thuộc tập hợp các đa thức hệ số thực với bậc ít nhất là $$1$$ và thỏa mãn

$$P(x^2 - 1) = P(x)P(-x), \quad \forall x \in \mathbb{R}.$$

**Bài toán 11.** Tìm tất cả các đa thức $$P(x) \in \mathbb{C}[x]$$ chỉ với các không điểm thực và thỏa mãn

$$P(x^2 - 1) = P(x)P(-x), \quad \forall x \in \mathbb{R}.$$
