---
layout: epsilon_article
issue_slug: "so-22"
slug: "10-ung-dung-cua-truong-huu-han-vao-giai-bai-toan-day-so"
section: "Toán học & Olympic"
title: "Ứng dụng của trường hữu hạn vào giải bài toán dãy số"
author: "Dương Thái Bảo"
pages: "124–135"
year: 2022
lang: vi
permalink: /epsilon/so-22/ung-dung-cua-truong-huu-han-vao-giai-bai-toan-day-so/
---

*Dương Thái Bảo*  
*Trường THPT Chuyên Nguyễn Quang Diêu, Đồng Tháp*

**Giới thiệu.** Sự khác biệt lớn nhất giữa tập số nguyên và tập số hữu tỉ hay số thực là ở chỗ **phép chia**. Bản chất của phép chia là phải có nghịch đảo. Rộng ra hơn một tí, chúng còn sự khác biệt ở phép toán lấy căn bậc hai. Chính vì phép chia và phép lấy căn không thực hiện được (chỉ một vài trường hợp đặc biệt như nghịch đảo của $$\pm 1$$ hay căn bậc hai của số chính phương) nên khi gặp một số bài toán dãy số mà ở đó công thức tổng quát có chứa căn chúng ta lại không thể sử dụng đồng dư. Những trở ngại này buộc chúng ta đưa bài toán từ xét trên tập số nguyên về trường hữu hạn $$\mathbb{Z}_p$$ hay trường mở rộng $$\mathbb{Z}_p[\sqrt{d}]$$ với $$d$$ không thặng dư chính phương modulo $$p$$. Thế nhưng trong bài viết này chúng ta cũng sẽ tiếp cận theo hướng dẫn dắt học sinh (đối tượng chưa được học về các khái niệm nhóm, vành, trường) nắm được tinh thần của trường hữu hạn.

## 1. Trường hữu hạn $$\mathbb{Z}_p$$

Bây giờ ta xét $$n > 1$$ là số nguyên và tập

$$\mathbb{Z}_n = \{\overline{0}, \overline{1}, \ldots, \overline{n-1}\}^1.$$

*(1) Ở một số tài liệu vẫn kí hiệu $$\mathbb{Z}_n = \{0, 1, \ldots, n - 1\}$$.*

Tập trên cũng có thể hiểu là hệ thặng dư đầy đủ modulo $$n$$. Lấy $$x, y \in \mathbb{Z}_n$$, ta định nghĩa

- $$x \pm y = z$$ với $$z$$ là số dư của $$x \pm y$$ khi chia cho $$n$$.
- $$xy = z$$ với $$z$$ là số dư của $$xy$$ khi chia cho $$n$$.

Cách định nghĩa các phép toán này hoàn toàn dựa trên phép toán của đồng dư. Hơn nữa, $$x \pm y, xy \in \mathbb{Z}_n$$ với mọi $$x, y \in \mathbb{Z}_n$$ - tính chất đóng. Lúc này tập $$\mathbb{Z}_n$$ cùng với hai phép toán "$$+$$" và "$$\times$$" được gọi là *vành* $$\mathbb{Z}_n$$. Bạn đọc hãy thử so sánh giữa $$\mathbb{Z}$$ và $$\mathbb{Z}_n$$. Mỗi người sẽ có một sự so sánh khác nhau, tuy nhiên chúng ta sẽ có cảm nhận $$\mathbb{Z}_n$$ như một sự phân hoạch $$\mathbb{Z}$$ thành $$n$$ lớp: $$i$$ là lớp các số chia $$n$$ dư $$i$$. Do đó thay vì làm việc trên toàn bộ tập $$\mathbb{Z}$$ ta chỉ cần làm việc với số đại diện $$0, 1, \ldots, n - 1$$.

Tập $$\mathbb{Z}$$ có một "điểm yếu": mỗi số thuộc $$\mathbb{Z}$$ không có nghịch đảo, chẳng hạn phương trình $$ax = 1$$ vô nghiệm trên $$\mathbb{Z}$$ nếu $$a \neq \pm 1$$. Bản thân $$\mathbb{Z}_n$$ cũng chẳng khá hơn: với $$n = 6$$, số $$4$$ không có nghịch đảo trong $$\mathbb{Z}_6$$ vì phương trình $$4x \equiv 1 \pmod 6$$ vô nghiệm. Trái lại, $$5$$ có nghịch đảo là $$5$$ vì $$5 \times 5 \equiv 1 \pmod 6$$. Khái niệm nghịch đảo hoàn toàn giống như khái niệm nghịch đảo theo modulo $$n$$. Vì thế số phần tử khả nghịch trong $$\mathbb{Z}_n$$ là $$\varphi(n)$$.

Chúng ta biết rằng $$\varphi(n) \leqslant n - 1$$, dấu "$$=$$" chỉ xảy ra khi và chỉ khi $$n$$ là số nguyên tố. Khi $$n$$ là một số nguyên tố thì ta nói $$\mathbb{Z}_n$$ là *trường* $$\mathbb{Z}_n$$ - mọi số khác không đều khả nghịch. Xét $$p$$ là số nguyên tố, lấy $$x, y \in \mathbb{Z}_p$$ với $$y \neq 0$$, ta định nghĩa "phép chia" như sau: $$\dfrac{x}{y} = z$$ với $$z$$ là tích của $$x$$ với nghịch đảo của $$y$$ (theo mod $$p$$). Ở đây $$y \neq 0$$ ta có thể hiểu là $$p \nmid y$$, do đó $$y$$ có nghịch đảo.

Sau khi mô tả được tập $$\mathbb{Z}_p$$ có hai phép toán cơ bản là cộng và nhân, chúng ta sẽ nói thêm một tí về việc chuyển khái niệm trên $$\mathbb{Z}$$ sang khái niệm trên $$\mathbb{Z}_p$$: với $$a \in \mathbb{Z}$$, khi đó

- $$p \mid a$$ khi và chỉ khi $$a = 0$$ trên $$\mathbb{Z}_p$$.
- $$a \equiv b \pmod p$$ khi và chỉ khi $$a = b$$ trên $$\mathbb{Z}_p$$.
- $$a$$ là thặng dư chính phương modulo $$p$$ khi và chỉ khi tồn tại $$x \in \mathbb{Z}_p$$ thỏa $$a = x^2$$.
- $$p \nmid a$$ khi và chỉ khi tồn tại $$a' \in \mathbb{Z}_p$$ sao cho $$aa' = 1$$ ($$a'$$ cũng chính là nghịch đảo theo modulo $$p$$).

Nghiệm nguyên thủy $$g$$ của modulo $$p$$ có tính chất

$$\{g, g^2, \ldots, g^{p-1}\}$$

là hệ thặng dư thu gọn mod $$p$$. Điều này viết lại thành

**Định lý 1.** *Tồn tại một số $$x \in \mathbb{Z}_p^*$$ sao cho*

$$\mathbb{Z}_p^* = \{x, x^2, \ldots, x^{p-1}\}.$$

Số $$x$$ ở đây còn được gọi là *phần tử sinh* của $$\mathbb{Z}_p^*$$.

**Ví dụ 1 (VMO 2011).** *Cho dãy số $$\{a_n\}$$ thỏa mãn*

$$\begin{cases} a_0 = 1, a_1 = -1 \\ a_n = 6a_{n-1} + 5a_{n-2}, \quad \forall n \geqslant 2. \end{cases}$$

*Chứng minh rằng $$a_{2011} - 2010 \mathrel{\vdots} 2011$$.*

*Lời giải.* Bài toán hoàn toàn có thể giải dựa vào công thức tổng quát của dãy

$$\begin{aligned}
a_n &= \dfrac{(7 - 2\sqrt{14})(3 + \sqrt{14})^n + (7 + 2\sqrt{14})(3 - \sqrt{14})^n}{14} \\
&= \dfrac{(-7 + \sqrt{14})(3 + \sqrt{14})^{n-1} - (7 + \sqrt{14})(3 - \sqrt{14})^{n-1}}{14} \\
&= -u_n + 2v_n
\end{aligned}$$

với

$$u_n = \dfrac{(3 + \sqrt{14})^{n-1} + (3 - \sqrt{14})^{n-1}}{2}, \quad v_n = \dfrac{(3 + \sqrt{14})^{n-1} - (3 - \sqrt{14})^{n-1}}{2\sqrt{14}}.$$

Từ đây xét đồng dư theo từng dãy $$\{u_n\}$$ và $$\{v_n\}$$.

Công việc trên có điểm chưa hay là việc tách $$u_n$$ và $$v_n$$, hơn nữa việc tổng quát của bài toán sẽ khó khăn. Bây giờ ta sẽ xét dãy $$\{a_n\}$$ trên trường $$\mathbb{Z}_p$$. Ấy thế, để cho người đọc dễ dàng tiếp cận, chúng ta sẽ viết dưới dạng đồng dư.

Xét phương trình đồng dư $$X^2 - 6X - 5 \equiv 0 \pmod p$$, khi đó $$(X - 3)^2 \equiv 14 \pmod p$$. Ta dễ dàng kiểm tra được $$14$$ là thặng dư bậc hai modulo $$p$$ (với $$p = 2011$$, dùng tính chất của kí hiệu Legendre). Tức là tồn tại $$a \in \left\{1, \ldots, \frac{p-1}{2}\right\}$$ sao cho $$a^2 \equiv 14 \pmod p$$. Lúc này phương trình đang xét có hai nghiệm

$$\left[\begin{aligned} X &\equiv 3 + a \pmod p \\ X &\equiv 3 - a \pmod p \end{aligned}\right.$$

Tiếp theo ta xét dãy $$\{X_n\}$$ thỏa $$X_n = c_1(3 + a)^n + c_2(3 - a)^n$$ với mọi $$n \geqslant 0$$, trong đó $$c_1, c_2$$ là hai số nguyên ta sẽ chọn để

$$\begin{cases} X_0 \equiv 1 \pmod p \\ X_1 \equiv -1 \pmod p \end{cases}.$$

Giải hệ này ta được

$$\begin{cases} c_1 \equiv \dfrac{a - 4}{2a} \pmod p \\ c_2 \equiv \dfrac{a + 4}{2a} \pmod p \end{cases}.$$

Bằng qui nạp ta dễ dàng chứng minh được rằng

$$X_{n+2} \equiv 6X_{n+1} + 5X_n \pmod p \quad \text{và} \quad a_n \equiv X_n \pmod p, \quad \forall n \geqslant 0.$$

Tuy nhiên, ta có

$$\begin{aligned}
X_p &= c_1(3 + a)^p + c_2(3 - a)^p \\
&\equiv c_1(3 + a) + c_2(3 - a) \pmod p \\
&\equiv \dfrac{(a - 4)(3 + a)}{2a} + \dfrac{(a + 4)(3 - a)}{2a} \pmod p \\
&\equiv -1 \pmod p.
\end{aligned}$$

Vậy $$a_p - (p - 1)$$ chia hết cho $$p$$.

Trong ý tưởng thực hiện lời giải trên, cách tìm dãy $$\{X_n\}$$ thực ra là chúng ta đang tìm $$\{a_n\}$$ trên trường $$\mathbb{Z}_p$$. Lúc này có một điều thú vị $$\sqrt{14}$$ không là số nguyên tuy nhiên nó lại "tồn tại" trong $$\mathbb{Z}_p$$! Vậy trong $$\mathbb{Z}_n$$ có căn bậc $$m$$ của một số nguyên? Xét $$n, m > 1$$ là hai số nguyên.

**Định nghĩa 1.** *Cho $$a$$ là số nguyên, nếu phương trình đồng dư $$X^m \equiv a \pmod n$$ có nghiệm thì ta nói $$a$$ có căn bậc $$m$$ trong $$\mathbb{Z}_n$$. Kí hiệu $$\sqrt[m]{a}$$ là một căn bậc $$m$$ của $$a$$ theo mod $$n$$.*

**Nhận xét 1.** *Cho $$p$$ là số nguyên tố, khi đó nếu $$a$$ là thặng dư chính phương mod $$p$$ thì $$a$$ có căn bậc hai trong $$\mathbb{Z}_p$$. Ngược lại $$a$$ không có căn bậc hai.*

Việc dùng kí hiệu căn ở đây là dạng hình thức. Tuy nhiên các tính chất của mũ trong $$\mathbb{Z}_n$$ có thể thực hiện như trong tập số thực. Điển hình nhất, ở ví dụ trên, việc kí hiệu $$\frac{a+4}{2a}$$ chỉ là hình thức. Chúng ta phải hiểu đó là tích của $$a + 4$$ với nghịch đảo của $$2a$$ theo mod $$p$$. Việc tương đồng về phép toán giữa tập số hữu tỉ và $$\mathbb{Z}_p$$ cho phép chúng ta viết như thế.

Chúng ta biết rằng số nguyên $$a$$ làm cho phương trình $$X^2 \equiv a \pmod p$$ với $$p$$ là số nguyên tố, có nghiệm thì $$a$$ được gọi là thặng dư chính phương. Tuy nhiên ở khía cạnh ngược lại, nghiệm của phương trình này thì chưa được khai thác nhiều.

**Ví dụ 2 (VMO 2020).** *Cho dãy số $$(a_n)$$ xác định bởi $$a_1 = 5, a_2 = 13$$ và*

$$a_{n+2} = 5a_{n+1} - 6a_n \text{ với mọi } n \geqslant 2.$$

*Chứng minh rằng nếu $$p$$ là ước nguyên tố của $$a_{2^k}$$ thì $$p - 1$$ chia hết cho $$2^{k+1}$$ với mọi số tự nhiên $$k$$.*

**Ví dụ 3.** *Cho $$k$$ là số nguyên dương và dãy số $$\{x_n\}$$ thỏa*

$$\begin{cases} x_0 = 1, x_1 = 3 \\ x_{n+2} = 6x_{n+1} - x_n, \quad \forall n \geqslant 0 \end{cases}.$$

*Gọi $$p$$ là ước nguyên tố lẻ của $$x_{2^k}$$. Chứng minh rằng*

a) $$2$$ *là thặng dư chính phương mod* $$p$$.

b) $$2^{k+3}$$ *là ước của* $$p - 1$$.

Trong hai bài này thì bài sau khó hơn ở chỗ phương trình đặc trưng cho nghiệm vô tỉ. Tuy nhiên chúng ta vẫn có cách khắc phục để lời giải bài sau **không khác gì mấy** lời giải bài trước.

*Lời giải.* Ta có công thức tổng quát của dãy số

$$x_n = \dfrac{(1 + \sqrt{2})^{2n} + (1 - \sqrt{2})^{2n}}{2}, \quad \forall n \geqslant 0.$$

Từ đây ta có

$$2x_{2^{k-1}}^2 = 1 + x_{2^k}^2 \equiv 1 \pmod p$$

suy ra $$2$$ là thặng dư chính phương mod $$p$$.

Xét phương trình đồng dư $$X^2 - 6X + 1 \equiv 0 \pmod p$$, khi đó $$(X - 3)^2 \equiv 8 \pmod p$$. Do $$2$$ cũng là thặng dư chính phương mod $$p$$ nên tồn tại số nguyên $$a$$ để $$a^2 \equiv 2 \pmod p$$. Lúc này nghiệm của phương trình là

$$\left[\begin{aligned} X &\equiv 3 + 2a \pmod p \\ X &\equiv 3 - 2a \pmod p \end{aligned}\right.$$

Chú ý rằng $$(a + 1)^2 = a^2 + 2a + 1 \equiv 3 + 2a \pmod p$$, tương tự ta có $$(a - 1)^2 \equiv 3 - 2a \pmod p$$.

Xét dãy $$\{X_n\}$$ thỏa $$X_n = c_1(1 + a)^{2n} + c_2(1 - a)^{2n}$$ với mọi $$n \geqslant 0$$, trong đó $$c_1, c_2$$ là hai số nguyên thỏa

$$\begin{cases} c_1 + c_2 \equiv 1 \pmod p \\ c_1(3 + 2a) + c_2(3 - 2a) \equiv 3 \pmod p \end{cases}$$

hay

$$\begin{cases} c_1 \equiv \frac{1}{2} \pmod p \\ c_2 \equiv \frac{1}{2} \pmod p \end{cases}.$$

Gọi $$c$$ là nghịch đảo của $$2$$ theo mod $$p$$, $$x = 1 + a$$ và $$y = 1 - a$$. Ta có

$$X_n = c\left(x^{2n} + y^{2n}\right), \quad \forall n \geqslant 0.$$

Dễ dàng nhận thấy $$X_{n+2} = 6X_{n+1} - X_n$$ và $$x_n \equiv X_n \pmod p$$ với mọi $$n \geqslant 0$$.

Đặt $$h = \operatorname{ord}_p(x)$$, vì $$x^2y^2 \equiv 1 \pmod p$$ nên

$$X_{2^k} \equiv 0 \pmod p \Leftrightarrow x^{2^{k+1}} + y^{2^{k+1}} \equiv 0 \pmod p \Leftrightarrow x^{2^{k+2}} \equiv -1 \pmod p$$

suy ra

$$x^{2^{k+3}} \equiv 1 \pmod p.$$

Rõ ràng $$h \mid 2^{k+3}$$, nếu $$h = 2^t$$ với $$t \leqslant k + 2$$ thì do $$x^{2^t} \equiv 1 \pmod p$$ nên ta cứ bình phương $$s$$ lần để được $$t + s = k + 2$$, lúc này ta có điều mâu thuẫn. Vậy $$h = 2^{k+3}$$. $$\square$$

## 2. Trường hữu hạn $$\mathbb{F}_{p^2}$$

Xét $$p$$ là số nguyên tố lẻ và số nguyên dương $$d$$ không là thặng dư chính phương modulo $$p$$. Đặt

$$\mathbb{F}_{p^2} := \mathbb{Z}_p[\sqrt{d}] = \{a + b\sqrt{d} : a, b \in \mathbb{Z}_p\}.$$

rõ ràng $$\mathbb{Z}_p[\sqrt{d}]$$ có đúng $$p^2$$ phần tử. Chúng ta định nghĩa các phép toán trên $$\mathbb{F}_{p^2}$$ như sau: $$x = a + b\sqrt{d}, y = m + n\sqrt{d} \in \mathbb{F}_{p^2}$$

- $$x = y$$ khi và chỉ khi $$a = m, b = n$$.
- $$x \pm y = a \pm m + (b \pm n)\sqrt{d}$$.
- $$xy = am + bnd + (an + bm)\sqrt{d}$$.

Từ định nghĩa này chúng ta thấy rằng: với mọi $$x, y \in \mathbb{F}_{p^2}$$ thì

- $$x \pm y \in \mathbb{F}_{p^2}$$.
- $$xy \in \mathbb{F}_{p^2}$$.

Lúc này xét $$x \in \mathbb{F}_{p^2}^*$$, tức là tồn tại $$a, b \in \mathbb{Z}_p$$ không đồng thời bằng $$0$$ sao cho $$x = a + b\sqrt{d}$$. Khi đó $$a^2 - db^2 \in \mathbb{Z}_p^*$$. Thật vậy, nếu $$a^2 - db^2 \equiv 0 \pmod{p^2}$$ thì $$a^2 - db^2 \equiv 0 \pmod p$$. Nếu $$b = 0$$ thì suy ra $$a = 0$$ (mâu thuẫn với $$x \neq 0$$), do đó $$b \neq 0$$. Vì thế ta có

$$d \equiv \left(ab^{-1}\right)^2 \pmod p.$$

Điều này mâu thuẫn với giả thiết $$d$$ không là thặng dư chính phương. Tiếp đến ta xét

$$y = \left(a^2 - db^2\right)^{-1}(a - b\sqrt{d}) \in \mathbb{F}_{p^2}^*$$

suy ra $$xy = 1$$. Điều này chứng tỏ nếu $$x \neq 0$$ thì $$x$$ luôn có nghịch đảo trong $$\mathbb{F}_{p^2}$$. Điều này giúp cho $$\mathbb{F}_{p^2}$$ có tính chất hoàn toàn tương tự như $$\mathbb{Z}_p$$, vì thế nó cũng được gọi là trường.

Trong $$\mathbb{Z}_p$$, mọi số khác $$0$$ đều có cấp và cấp của nó là ước của $$p - 1$$. Lấy bất kì $$x \in \mathbb{F}_{p^2}^*$$, xét dãy

$$x, x^2, \ldots, x^{p^2 - 1}.$$

lúc này các số trên đều thuộc $$\mathbb{F}_{p^2}^*$$. Nếu tồn tại $$x^n = 1$$ thì ta chọn ra số $$n$$ bé nhất thỏa mãn điều này. Ngược lại, tồn tại $$n < m$$ sao cho $$x^m = x^n$$, kéo theo $$x^{m-n} = 1$$. Vì thế ta sẽ luôn chọn được số nguyên dương bé nhất để $$x^n = 1$$, rõ ràng $$n \leqslant p^2 - 1$$.

**Định nghĩa 2.** *Số nguyên dương bé nhất thỏa mãn $$x^n = 1$$ thì được gọi là bậc của $$x$$ trong $$\mathbb{F}_{p^2}^*$$. Kí hiệu $$\operatorname{ord}(x)$$.*

Gọi $$h = \operatorname{ord}(x)$$, lúc này tồn tại $$q, r$$ với $$0 \leqslant r < h$$ sao cho $$p^2 - 1 = hq + r$$. Khi đó

$$1 = x^{p^2 - 1} = x^{hq + r} = (x^h)^q \cdot x^r = x^r$$

suy ra $$r = 0$$.

**Mệnh đề 1.** *Cấp của mọi phần tử khác $$0$$ đều là ước của $$p^2 - 1$$ và $$x^{p^2 - 1} = 1$$ với mọi $$x \in \mathbb{F}_{p^2}^*$$.*

**Mệnh đề 2.** *Cho $$x \in \mathbb{F}_{p^2}^*$$ và $$k > 1$$ là số nguyên dương*

$$\operatorname{ord}(x^k) = \dfrac{\operatorname{ord}(x)}{\gcd(\operatorname{ord}(x), k)}.$$

*Chứng minh.* Để thuận tiện cho chứng minh, ta kí hiệu

$$t = \operatorname{ord}(x) \quad \text{và} \quad d = \gcd(\operatorname{ord}(x), k),$$

khi đó

$$(x^k)^{\frac{t}{d}} = (x^t)^{\frac{k}{d}} = 1.$$

Đặt $$t' = \operatorname{ord}(x^k)$$, lúc này ta có $$x^{kt'} = 1$$ suy ra

$$t' \ \Big|\ \dfrac{t}{d} \tag{1}$$

Mặt khác khác vì $$x^{kt'} = (x^k)^{t'} = 1$$ nên $$t \mid kt'$$ suy ra

$$\dfrac{t}{d} \ \Big|\ \dfrac{k}{d}t'.$$

Vì

$$\gcd\left(\dfrac{t}{d}, \dfrac{k}{d}\right) = 1$$

nên

$$\dfrac{t}{d} \ \Big|\ t'. \tag{2}$$

Từ $$(1)$$ và $$(2)$$ ta có $$t' = \dfrac{t}{d}$$. $$\square$$

Từ tính chất này ta thấy $$\operatorname{ord}(x^k) = \operatorname{ord}(x)$$ khi và chỉ khi $$\gcd(k, d) = 1$$ (với $$d = \operatorname{ord}(x)$$).

**Mệnh đề 3.** *Cho $$x \in \mathbb{F}_{p^2}^*$$ có cấp là $$d$$, khi đó $$x^k$$ có cấp là $$d$$ khi và chỉ khi $$\gcd(k, d) = 1$$.*

Mọi phần tử của $$\mathbb{Z}_p$$ đều có thể biểu diễn thành lũy thừa của nghiệm nguyên thủy. Bây giờ chúng ta cũng sẽ đi tìm một số thuộc $$\mathbb{F}_{p^2}^*$$ có tính chất tương tự như nghiệm nguyên thủy.

Gọi $$\psi(d)$$ là tập hợp các phần tử thuộc $$\mathbb{F}_{p^2}^*$$ mà có cấp là $$d$$ (hay số phần tử có cấp $$d$$). Chú ý rằng mỗi phần tử thuộc $$\mathbb{F}_{p^2}^*$$ đều thuộc đúng một $$\psi(d)$$, suy ra

$$\sum_{0 < d \mid p^2 - 1} \psi(d) = p^2 - 1.$$

Nếu $$x$$ có cấp là $$d$$ thì tất cả

$$x, x^2, \ldots, x^d$$

đều phân biệt và có cấp là ước của $$d$$. Nói cách khác, tất cả đều là nghiệm của phương trình $$X^d = 1$$, mà phương trình này chỉ có tối đa $$d$$ nghiệm nên dãy trên là tất cả các nghiệm của phương trình. Nếu $$a \neq x$$ cũng có cấp là $$d$$ thì $$a$$ là nghiệm của phương trình $$X^d = 1$$, suy ra tồn tại $$k$$ để $$a = x^k$$. Theo tính chất trên thì $$\gcd(k, d) = 1$$. Vậy số phần tử có cấp là $$d$$ bằng $$\varphi(d)$$, suy ra

$$\psi(d) = \varphi(d)$$

với mọi ước $$d$$ của $$p^2 - 1$$. Vậy $$\psi(p^2 - 1) = \varphi(p^2 - 1)$$.

**Mệnh đề 4.** *Tồn tại $$x \in \mathbb{F}_{p^2}^*$$ để $$\operatorname{ord}(x) = \varphi(p^2 - 1)$$ (tức $$\operatorname{ord}(x) = p^2 - 1$$). Nói cách khác, mọi phần tử thuộc $$\mathbb{F}_{p^2}^*$$ đều được biểu diễn thành một lũy thừa của $$x$$.*

**Ví dụ 4 (IMO SL 2003).** *Cho dãy số $$a_0, a_1, a_2, \ldots$$ được định nghĩa như sau*

$$a_0 = 2, \qquad a_{k+1} = 2a_k^2 - 1 \quad \text{với mọi } k \geqslant 0.$$

*Chứng minh rằng nếu $$p$$ là ước nguyên tố lẻ của $$a_n$$ thì $$2^{n+3}$$ là ước của $$p^2 - 1$$.*

*Lời giải.* Xét phương trình $$a + \dfrac{1}{a} = 4$$, khi đó ta chọn $$a = 2 + \sqrt{3}$$ kéo theo $$\dfrac{1}{a} = 2 - \sqrt{3}$$. Chú ý rằng

$$a_0 = \dfrac{a + \frac{1}{a}}{2}$$

suy ra

$$a_1 = 2a_0^2 - 1 = \dfrac{a^2 + \frac{1}{a^2}}{2}.$$

Tiếp tục ta thu được

$$a_n = \dfrac{a^{2^n} + \frac{1}{a^{2^n}}}{2} = \dfrac{(2 + \sqrt{3})^{2^n} + (2 - \sqrt{3})^{2^n}}{2}, \quad \forall n \geqslant 0.$$

Bây giờ xét ước nguyên tố lẻ $$p$$ của $$a_n$$. Vì $$p \mid a_n = 2a_{n-1}^2 - 1$$ nên

$$2a_{n-1}^2 \equiv 1 \pmod p$$

kéo theo $$2$$ là thặng dư chính phương modulo $$p$$. Thế nên $$p \equiv \pm 1 \pmod 8$$ hay $$8 \mid p^2 - 1$$.

Nếu $$3$$ là thặng dư chính phương modulo $$p$$ thì ta sẽ xét dãy $$\{a_n\}$$ trên trường $$\mathbb{Z}_p$$. Mặt khác tồn tại $$x \in \mathbb{Z}_p$$ sao cho $$x^2 = 3$$. Khi đó

$$a_n = \dfrac{(2 + x)^{2^n} + (2 - x)^{2^n}}{2} = 0$$

vì $$2 - x = \dfrac{1}{2 + x}$$ nên suy ra

$$(2 + x)^{2^{n+1}} = -1$$

mà $$2$$ là thặng dư chính phương nên tồn tại $$y \in \mathbb{Z}_p$$ sao cho $$y^2 = 2$$, suy ra

$$2 + x = \dfrac{4 + 2x}{2} = \dfrac{(x + 1)^2}{2} = \left(\dfrac{1 + x}{y}\right)^2.$$

Đặt $$z = \dfrac{1 + x}{y}$$, ta có

$$z^{2^{n+2}} = -1 \quad \text{và} \quad z^{2^{n+3}} = 1.$$

Lúc này $$\operatorname{ord}(z) = 2^i$$ với $$i \leqslant n + 3$$. Nếu $$i \leqslant n + 2$$ thì ta bình phương hai vế $$z^i = 1$$ (tức $$z^{2^i} = 1$$) cho đến khi nào bằng với $$n + 2$$ ta sẽ gặp ngay mâu thuẫn. Vì thế $$\operatorname{ord}(z) = 2^{n+3}$$. Vậy $$2^{n+3} \mid p - 1$$, suy ra điều phải chứng minh.

Nếu $$3$$ không là thặng dư chính phương thì ta sẽ xét dãy $$\{a_n\}$$ trên trường

$$\mathbb{F}_{p^2} = \{u + v\sqrt{3} \mid u, v \in \mathbb{Z}_p\}.$$

Vì $$a_n = 0$$ nên

$$(2 + \sqrt{3})^{2^n} + (2 - \sqrt{3})^{2^n} = 0$$

mà $$2 - \sqrt{3} \neq 0$$ trên $$\mathbb{F}_{p^2}$$ nên

$$(2 + \sqrt{3})^{2^{n+1}} = -1.$$

Mặt khác, $$2 = y^2 = (y + 0\sqrt{3})^2$$ nên $$2$$ cũng là số chính phương trong $$\mathbb{F}_{p^2}$$. Đặt $$z = \dfrac{1 + \sqrt{3}}{y}$$, khi đó $$z^{2^{n+2}} = -1$$. Lập luận tương tự như trên ta cũng có $$\operatorname{ord}(z) = 2^{n+3}$$. Vì thế $$2^{n+3} \mid p^2 - 1$$.

Vậy cả hai trường hợp ta đều có điều phải chứng minh. $$\square$$

**Ví dụ 5 (China TST 2008).** *Dãy số $$\{x_n\}$$ được định nghĩa $$x_1 = 2, x_2 = 12$$ và $$x_{n+2} = 6x_{n+1} - x_n$$, với mọi $$n \geqslant 1$$. Gọi $$p$$ là số nguyên tố lẻ, $$q$$ là ước nguyên tố của $$x_p$$. Chứng minh rằng nếu $$q \neq 2, 3$$ thì $$q \geqslant 2p - 1$$.*

*Lời giải.* Ta có công thức tổng quát cho dãy số

$$x_n = \dfrac{(\sqrt{2} + 1)^{2n} - (\sqrt{2} - 1)^{2n}}{2\sqrt{2}}, \quad \forall n \geqslant 1.$$

Gọi $$p$$ là số nguyên tố lẻ và $$q$$ là ước nguyên tố của $$x_p$$. Tiếp theo chúng ta có thể thực hiện giống như trong ví dụ 4 là xét trên $$\mathbb{Z}_q$$ và $$\mathbb{F}_{q^2}$$ để chứng minh $$p \mid q^2 - 1$$. Khi đó $$p \mid q - 1$$ hoặc $$p \mid q + 1$$, mà $$p$$ là số nguyên tố lẻ nên

$$p \ \Big|\ \dfrac{q - 1}{2} \quad \text{hoặc} \quad p \ \Big|\ \dfrac{q + 1}{2} \tag{*}$$

suy ra

$$p \leqslant \dfrac{q - 1}{2} \quad \text{hoặc} \quad p \leqslant \dfrac{q + 1}{2}.$$

Vậy từ cả hai ta có $$q \geqslant 2p - 1$$.

Ngoài ra chúng ta có thể tiếp cận bài toán theo hướng sau: vì $$x_p = 0$$ (trong cả $$\mathbb{Z}_q$$ hay $$\mathbb{F}_{q^2}$$) nên

$$\left(\dfrac{\sqrt{2} + 1}{\sqrt{2} - 1}\right)^{2p} = 1$$

mà $$p$$ là số nguyên dương bé nhất thỏa điều trên nên $$p$$ là cấp của $$\left(\dfrac{\sqrt{2} + 1}{\sqrt{2} - 1}\right)^2$$. Giả sử $$x_n = 0$$, khi đó

$$\left(\dfrac{\sqrt{2} + 1}{\sqrt{2} - 1}\right)^{2n} = 1$$

suy ra $$n$$ phải chia hết cho cấp của $$\left(\dfrac{\sqrt{2} + 1}{\sqrt{2} - 1}\right)^2$$ hay $$p \mid n$$. Thế nên ta chỉ cần chứng minh $$x_{\frac{q-1}{2}}$$ hoặc $$x_{\frac{q+1}{2}}$$ chia hết cho $$q$$ (tức $$x_{\frac{p-1}{2}}$$ hoặc $$x_{\frac{p+1}{2}}$$ tương ứng vai trò $$p, q$$) là có thể dẫn đến $$(*)$$. Để làm được điều này chúng ta cũng chứng minh $$x_{\frac{q-1}{2}} = 0$$ trên $$\mathbb{Z}_q$$ hoặc $$x_{\frac{q+1}{2}} = 0$$ trên $$\mathbb{F}_{q^2}$$. $$\square$$

Từ lý thuyết và các ví dụ bên trên ta có thể chuyển định lí về dãy số nguyên: cho dãy số nguyên $$\{x_n\}$$ thỏa $$x_{n+2} = ax_{n+1} - x_n$$ với mọi $$n \geqslant 1$$. Khi đó nó có công thức tổng quát

$$x_n = c \cdot \left(\lambda^n - \dfrac{1}{\lambda^n}\right), \quad \forall n \geqslant 1$$

trong đó $$c, \lambda \in \mathbb{Q}[\sqrt{\Delta}]$$, $$\Delta = a^2 - 4$$. Với $$p$$ là số nguyên tố lẻ, nếu $$\Delta$$ là thặng dư chính phương modulo $$p$$ thì xét $$\mathbb{Z}_p$$ và ngược lại xét $$\mathbb{F}_{p^2}$$. Lúc này định lí trên được phát biểu lại thành: **nếu $$k$$ là chỉ số bé nhất để $$p \mid x_k$$ thì với mọi $$n$$ mà $$p \mid x_n$$ ta có $$k \mid n$$.**

**Nhận xét 2.** *Cho $$p$$ là số nguyên tố lẻ và $$\Delta$$ là số nguyên bất kì. Xét $$\mathbb{Z}_p$$ và*

$$\mathbb{F}_{p^2} = \{a + b\sqrt{\Delta} \mid a, b \in \mathbb{Z}_p\}.$$

*Ở các vấn đề trên chúng ta thường phân chia ra hai trường hợp là $$\Delta$$ là thặng dư chính phương và ngược lại. Khi $$\Delta$$ không là thặng dư chính phương thì $$\mathbb{F}_{p^2}$$ mới trở thành trường. Tuy nhiên khi $$\Delta$$ là thặng dư chính phương thì $$\sqrt{\Delta}$$ thuộc $$\mathbb{Z}_p$$, lúc này ta có thể xem*

$$\mathbb{F}_{p^2} = \mathbb{Z}_p$$

*mà không gây ra hiểu lầm.*

## 3. Bài tập đề nghị

**Bài tập 1.** *Cho dãy số $$(a_n)$$ thỏa mãn*

$$\begin{cases} a_0 = 1, a_1 = 4 \\ a_{n+1} = 2a_n + 3a_{n-1}, \quad \forall n \geqslant 1 \end{cases}.$$

*Chứng minh rằng trong dãy số trên không có số nào là bội của $$2017$$.*

**Bài tập 2.** *Cho $$p \equiv \pm 3 \pmod 8$$ là số nguyên tố. Gọi tập $$\{x_1, \ldots, x_{p^2 - 1}\}$$ là tập tất cả các số có dạng $$a + b\sqrt{2}$$ với $$a, b$$ là các số không âm không vượt quá $$p - 1$$ và không đồng thời bằng $$0$$.*

a) *Chứng minh rằng tồn tại các số nguyên $$u, v$$ sao cho*

$$\prod_{i=1}^{p^2 - 1} x_i = u + v\sqrt{2}.$$

b) *Tìm số dư của $$u, v$$ khi chia cho $$p$$.*

**Bài tập 3 (Iran MO round 3 2005).** *Cho $$k$$ là một số nguyên và $$p \equiv 3 \pmod 4$$ là một số nguyên tố, chúng ta định nghĩa dãy $$\{a_n\}_{n=0}^\infty$$ như sau*

$$a_0 = 0, \quad a_1 = 1, \quad a_n = 2ka_{n-1} - (k^2 + 1)a_{n-2} \quad (n \geqslant 2).$$

*Chứng minh rằng $$a_{n + p^2 - 1} \equiv a_n \pmod p$$ với mọi $$n \geqslant 0$$.*

**Bài tập 4 (Poland 2005, IMO Shortlist 2004).** *Cho $$k$$ là số nguyên lớn hơn $$1$$ và $$m = 4k^2 - 5$$. Chứng minh rằng tồn tại các số nguyên dương $$a$$ và $$b$$ sao cho dãy $$(x_n)$$ được định nghĩa bởi*

$$x_0 = a, \quad x_1 = b, \quad x_{n+2} = x_{n+1} + x_n \quad \text{với} \quad n = 0, 1, 2, \ldots,$$

*có tất cả các số hạng đều nguyên tố với $$m$$.*

## Tài liệu tham khảo

[1] Z. X. Wan, *Lectures on Finite Fields and Galois Rings*, 2003.

[2] `https://artofproblemsolving.com/community`
