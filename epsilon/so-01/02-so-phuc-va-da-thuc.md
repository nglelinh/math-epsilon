---
layout: epsilon_article
issue_slug: "so-01"
slug: "02-so-phuc-va-da-thuc"
section: "Chuyên đề"
title: "Số phức và đa thức"
author: "Trần Nam Dũng (ĐHKHTN, ĐHQG Tp HCM)"
pages: "9–20"
year: 2015
lang: vi
permalink: /epsilon/so-01/so-phuc-va-da-thuc/
---

## Tóm tắt

Trong kỳ thi chọn học sinh giỏi Toán Quốc gia năm học 2014–2015 vừa qua, có 2 bài toán có thể giải rất hiệu quả và ngắn gọn nếu dùng đến số phức. Thế nhưng, số học sinh nắm vững số phức để sử dụng một cách hiệu quả lại không nhiều, và các bạn đã rất vất vả giải các bài toán đã cho bằng các phương pháp khác.

Trong bài viết nhỏ này, chúng tôi muốn giới thiệu trước hết là các ứng dụng của số phức trong bài toán về đa thức, sau đó là ứng dụng của số phức và đa thức trong các bài toán tổ hợp đếm.

## 1. Số phức trong các bài toán về đa thức

Nghiệm của đa thức đóng vai trò quan trọng trong việc xác định một đa thức. Cụ thể nếu đa thức $$P(x)$$ bậc $$n$$ có $$n$$ nghiệm $$x_1, x_2, \ldots, x_n$$ thì $$P(x)$$ có dạng $$P(x) = c(x - x_1)(x - x_2)\cdots(x - x_n)$$. Tuy nhiên, nếu chỉ xét các nghiệm thực thì trong nhiều trường hợp sẽ không có đủ số nghiệm.

Hơn nữa, trong các bài toán phương trình hàm đa thức, nếu chỉ xét các nghiệm thực thì lời giải sẽ là không hoàn chỉnh. Định lý cơ bản của đại số vì vậy đóng một vai trò hết sức quan trọng trong dạng toán này. Và ta sử dụng cách phát biểu đơn giản nhất của nó: một đa thức với hệ số phức (thực) luôn có ít nhất một nghiệm phức. Dưới đây ta xem xét một số áp dụng.

**Bài toán 1.** *Tìm tất cả các đa thức $$P(x)$$ khác hằng sao cho:*

$$P(x) \cdot P(x + 1) = P(x^2 + x + 1). \tag{1}$$

*Lời giải.* Giả sử $$\alpha$$ là nghiệm của $$P(x) = 0$$. Khi đó $$\alpha^2 + \alpha + 1$$ cũng là nghiệm. Thay $$x$$ bằng $$x - 1$$ trong $$(1)$$, ta thấy rằng

$$P(x - 1) \cdot P(x) = P(x^2 - x + 1).$$

Vì $$P(\alpha) = 0$$ nên $$\alpha^2 - \alpha + 1$$ cũng là nghiệm của $$P(x) = 0$$.

Chọn $$\alpha$$ là nghiệm có mô-đun lớn nhất (nếu tồn tại vài nghiệm với mô-đun lớn nhất, ta chọn một trong số các nghiệm đó). Cách chọn $$\alpha$$ như vậy suy ra $$\lvert\alpha^2 + \alpha + 1\rvert \leqslant \lvert\alpha\rvert$$ và $$\lvert\alpha^2 - \alpha + 1\rvert \leqslant \lvert\alpha\rvert$$ vì cả $$\alpha^2 + \alpha + 1$$ và $$\alpha^2 - \alpha + 1$$ đều là nghiệm của $$P(x) = 0$$.

Ta nhận xét rằng $$\alpha \neq 0$$. Tiếp theo, ta có

$$2\lvert\alpha\rvert = \lvert(\alpha^2 + \alpha + 1) - (\alpha^2 - \alpha + 1)\rvert \leqslant \lvert\alpha^2 + \alpha + 1\rvert + \lvert\alpha^2 - \alpha + 1\rvert \leqslant 2\lvert\alpha\rvert.$$

Vế đầu và vế cuối của bất đẳng thức trên bằng nhau nên dấu bằng phải xảy ra, từ đây ta suy ra $$\alpha^2 + \alpha + 1 = -\lambda(\alpha^2 - \alpha + 1)$$ với một hằng số dương $$\lambda$$ nào đó. Hơn nữa từ tính lớn nhất của $$\lvert\alpha\rvert$$ ta cũng có $$\lvert\alpha^2 + \alpha + 1\rvert = \lvert\alpha^2 - \alpha + 1\rvert = \lvert\alpha\rvert$$. Như vậy $$\lambda = 1$$ và ta có

$$\alpha^2 + \alpha + 1 = -(\alpha^2 - \alpha + 1)$$

suy ra $$\alpha^2 + 1 = 0$$. Từ đó $$\alpha = \pm i$$ và $$x^2 + 1$$ là thừa số của $$P(x)$$. Như vậy ta có thể viết $$P(x)$$ dưới dạng:

$$P(x) = (x^2 + 1)^m \cdot Q(x)$$

trong đó $$Q(x)$$ là đa thức không chia hết cho $$x^2 + 1$$. Thế ngược trở lại vào phương trình $$(1)$$, ta thấy $$Q(x)$$ cũng thoả mãn:

$$Q(x) \cdot Q(x + 1) = Q(x^2 + x + 1).$$

Nếu $$Q(x) = 0$$ lại có nghiệm thì lý luận trên đây suy ra nghiệm có mô-đun lớn nhất của nó phải là $$\pm i$$. Điều này không thể xảy ra vì $$x^2 + 1$$ không chia hết $$Q(x)$$. Ta suy ra rằng $$Q(x)$$ là một hằng số, giả sử là $$c$$. Thay vào phương trình của $$Q$$, ta được $$c = 1$$. Như vậy lớp các đa thức thoả mãn phương trình $$(1)$$ là $$P(x) = (x^2 + 1)^m$$ với $$m$$ là một số nguyên dương nào đó. $$\square$$

**Bài toán 2.** *Tìm tất cả các đa thức $$P(x)$$ khác hằng sao cho:*

$$P(x) \cdot P(x + 1) = P(x^2).$$

*Lời giải.* Giả sử $$\alpha$$ là nghiệm của $$P(x) = 0$$. Khi đó từ phương trình suy ra $$\alpha^2, \alpha^4, \alpha^8, \ldots$$ cũng là nghiệm của $$P(x) = 0$$. Từ đây suy ra rằng $$\lvert\alpha\rvert = 0$$ hoặc $$\lvert\alpha\rvert = 1$$, vì nếu ngược lại ta sẽ thu được dãy vô hạn các nghiệm của $$P(x)$$. Tương tự, bằng cách thay $$x = \alpha - 1$$, ta suy ra $$(\alpha - 1)^2$$ cũng là nghiệm của $$P(x)$$. Bằng các lý luận tương tự, ta cũng được $$\lvert(\alpha - 1)^2\rvert = 0$$ hoặc $$\lvert(\alpha - 1)^2\rvert = 1$$.

Giả sử rằng $$\lvert\alpha\rvert = 1$$ và $$\lvert(\alpha - 1)^2\rvert = 1$$. Viết $$\alpha = \cos\varphi + i\cdot\sin\varphi$$, ta có

$$\begin{aligned}
1 - \alpha &= (1 - \cos\varphi) - i\cdot\sin\varphi \\
&= 2\cdot\sin^2\frac{\varphi}{2} - 2i\cdot\sin\frac{\varphi}{2}\cdot\cos\frac{\varphi}{2} \\
&= 2\cdot\sin\frac{\varphi}{2}\cdot\left(\sin\frac{\varphi}{2} - i\cdot\cos\frac{\varphi}{2}\right)
\end{aligned}$$

nên $$(1 - \alpha)^2 = -4\cdot\sin^2\frac{\varphi}{2}\cdot(\cos\varphi + i\cdot\sin\varphi)$$, suy ra

$$\lvert(1 - \alpha)^2\rvert = 4\cdot\sin^2\frac{\varphi}{2} = 2 - 2\cdot\cos\varphi.$$

Do $$\lvert(1 - \alpha)^2\rvert = 1$$ nên $$2\cdot\cos\varphi = 1$$. Từ đây suy ra $$\cos\varphi = \frac{1}{2}$$, ta tính được $$\varphi = \frac{\pi}{3}$$ hoặc $$\frac{5\pi}{3}$$. Giả sử $$\varphi = \frac{\pi}{3}$$.

Xét $$\alpha^2$$ cũng là nghiệm của $$P(x) = 0$$. Như vậy $$(\alpha^2 - 1)^2$$ cũng là nghiệm của $$P(x) = 0$$ và $$\lvert(\alpha^2 - 1)^2\rvert = 2 - 2\cdot\cos\frac{2\pi}{3} = 3$$. Mâu thuẫn vì mọi nghiệm của $$P(x) = 0$$ có mô-đun bằng $$0$$ hoặc $$1$$. Tương tự với trường hợp $$\varphi = \frac{5\pi}{3}$$.

Như vậy, ta có thể kết luận rằng $$\alpha = 0$$, hoặc $$\alpha - 1 = 0$$. Từ đây $$P(x)$$ có dạng $$cx^m(1 - x)^n$$, với $$c$$ là một hằng số khác $$0$$ nào đó và $$m, n$$ là các số nguyên không âm không đồng thời bằng $$0$$.

Thay vào phương trình đã cho, ta dễ dàng kiểm tra được rằng $$c = 1$$ và $$m = n$$. Như vậy lớp các đa thức thoả mãn điều kiện đã cho là $$P(x) = x^m(1 - x)^m$$ trong đó $$m$$ là một số tự nhiên. $$\square$$

Nghiệm phức của đa thức với hệ số nguyên, trong nhiều trường hợp là chìa khoá để chứng minh tính bất khả quy (trên $$\mathbb{Z}$$ và $$\mathbb{Q}$$) của đa thức đó. Chúng ta tìm hiểu các lý luận mẫu trong vấn đề này thông qua các ví dụ sau:

**Bài toán 3 (IMO, 1993).** *Chứng minh rằng với mọi $$n > 1$$, đa thức $$x^n + 5x^{n-1} + 3$$ không thể phân tích thành tích của hai đa thức có bậc không nhỏ hơn $$1$$ với hệ số nguyên.*

*Lời giải.* Giả sử $$x_1, x_2, \ldots, x_n$$ là tất cả các nghiệm của $$P(x)$$. Khi đó ta có $$P(x) = (x - x_1)(x - x_2)\cdots(x - x_n)$$. Suy ra $$3 = (-1)^n x_1 x_2 \cdots x_n$$. Ta có với mỗi $$i$$ thì $$x_i^n + 5x_i^{n-1} + 3 = 0$$, suy ra

$$3 = \lvert x_i\rvert^{n-1} \cdot \lvert x_i + 5\rvert, \quad i = 1, 2, \ldots, n. \tag{1}$$

Giả sử ngược lại rằng đa thức $$P(x)$$ khả quy, tức là $$P(x) = Q(x) \cdot S(x)$$ với $$Q(x), S(x)$$ là các đa thức không hằng với hệ số nguyên. Thế thì rõ ràng $$Q(x)$$ sẽ là tích của một số thừa số $$x - x_i$$ và $$S(x)$$ là tích của các thừa số còn lại.

Không mất tính tổng quát, giả sử:

$$Q(x) = (x - x_1)\cdots(x - x_k), \quad S(x) = (x - x_{k+1})\cdots(x - x_n).$$

Suy ra $$\lvert x_1 x_2 \cdots x_k\rvert$$ và $$\lvert x_{k+1} \cdots x_n\rvert$$ là các số nguyên có tích là $$3$$. Như vậy một số bằng $$1$$ và một số bằng $$3$$. Không mất tính tổng quát, giả sử $$\lvert x_1 x_2 \cdots x_k\rvert = 3$$ và $$\lvert x_{k+1} \cdots x_n\rvert = 1$$.

Trong $$(1)$$ cho $$i$$ chạy từ $$1$$ đến $$k$$ rồi nhân vế theo vế, ta được

$$3^k = \lvert x_1 \cdots x_k\rvert^{n-1} \cdot \lvert(x_1 + 5)\cdots(x_k + 5)\rvert = 3^{n-1}\lvert Q(-5)\rvert.$$

Suy ra $$k \geqslant n - 1$$. Như vậy $$S(x)$$ là nhị thức bậc nhất, suy ra $$P(x)$$ có nghiệm nguyên. Nhưng nghiệm nguyên của $$P(x)$$ chỉ có thể là $$-1, 1, -3, 3$$. Kiểm tra lại thì chúng đều không là nghiệm của $$P(x)$$. Mâu thuẫn. Điều này chứng tỏ điều giả sử là sai, tức là đa thức $$P(x)$$ bất khả quy. $$\square$$

**Bài toán 4 (Nhật Bản, 1999).** *Chứng minh rằng đa thức:*

$$f(x) = (x^2 + 1^2)(x^2 + 2^2)\cdots(x^2 + n^2) + 1$$

*không thể phân tích thành tích của hai đa thức hệ số nguyên bậc lớn hơn hay bằng $$1$$.*

*Lời giải.* Giả sử ngược lại $$f(x) = g(x) \cdot h(x)$$ với $$g(x), h(x)$$ là các đa thức với hệ số nguyên có bậc lớn hơn hay bằng $$1$$. Khi đó, để ý rằng $$f(\pm ki) = 1$$ với $$k = 1, 2, \ldots, n$$, ta có

$$1 = g(ki) \cdot h(ki), \quad k = \pm 1, \pm 2, \ldots, \pm n.$$

Chú ý rằng $$1$$ chỉ có $$4$$ cách phân tích thành tích của các số nguyên trong $$\mathbb{Z}[i]$$ là $$1 \cdot 1$$, $$(-1) \cdot (-1)$$, $$i \cdot (-i)$$ và $$(-i) \cdot i$$ nên ta có với mọi $$k \in \{\pm 1, \pm 2, \ldots, \pm n\}$$ thì

$$(g(ki), h(ki)) \in \{(1, 1), (-1, -1), (i, -i), (-i, i)\}.$$

Như vậy trong mọi trường hợp ta đều có $$g(ki) = \overline{h(ki)} = h(-ki)$$. Như thế đa thức $$g(x) - h(-x)$$ có $$2n$$ nghiệm phân biệt, trong khi bậc của nó nhỏ hơn $$2n$$. Vậy ta phải có $$g(x) - h(-x)$$ là đa thức hằng $$0$$, tức là $$g(x) = h(-x)$$. Từ đó $$\deg(g) = \deg(h) = n$$.

Vì $$f(x)$$ là đa thức đơn khởi nên ta có thể giả sử $$g(x), h(x)$$ đơn khởi. Khi đó đa thức $$g^2(x) - h^2(x)$$ có bậc nhỏ hơn $$2n$$. Đa thức này có ít nhất $$2n$$ nghiệm $$ki$$ với $$k \in \{\pm 1, \pm 2, \ldots, \pm n\}$$. Suy ra $$g^2(x) - h^2(x) = 0$$. Ta không thể có $$g(x) = -h(x)$$ vì $$g$$ và $$h$$ đơn khởi. Vậy ta phải có $$g(x) = h(x)$$. Như thế $$f(x) = g^2(x)$$.

Từ đây suy ra $$g^2(0) = f(0) = (n!)^2 + 1$$. Điều này là không thể vì $$g(0)$$ là số nguyên và $$n \geqslant 1$$. $$\square$$

**Bài toán 5.** *Chứng minh rằng nếu đa thức $$P(x) = (x^2 - 7x + 6)^{2n} + 13$$ có thể phân tích thành tích của hai đa thức $$Q(x), S(x)$$ với hệ số nguyên thì $$Q(x)$$ và $$S(x)$$ đều có bậc $$2n$$.*

*Lời giải.* Thật vậy, giả sử $$P(x) = Q(x) \cdot S(x)$$. Gọi $$x_1, x_2, \ldots, x_{4n}$$ là các nghiệm phức của $$P(x)$$ thì $$Q(x)$$ và $$S(x)$$ sẽ là tích của các thừa số $$(x - x_i)$$. Đánh số lại nếu cần, ta giả sử:

$$Q(x) = (x - x_1)(x - x_2)\cdots(x - x_k) \text{ với } 1 \leqslant k < 4n.$$

Ta có $$\left[(x_i - 1)(x_i - 6)\right]^{2n} = -13$$. Từ đây suy ra

$$\lvert(x_i - 1)(x_i - 6)\rvert = 13^{\frac{1}{2n}}. \tag{*}$$

Mặt khác, $$(1 - x_1)\cdots(1 - x_k) = Q(1)$$ nguyên nên $$\lvert(1 - x_1)\cdots(1 - x_k)\rvert$$ cũng nguyên. Tương tự $$\lvert(6 - x_1)\cdots(6 - x_k)\rvert$$ nguyên. Từ đây suy ra $$m = \lvert(x_1 - 1)(x_1 - 6)(x_2 - 1)(x_2 - 6)\cdots(x_k - 1)(x_k - 6)\rvert$$ nguyên. Nhưng theo $$(*)$$ thì $$m = 13^{\frac{k}{2n}}$$. Suy ra $$k = 2n$$. Vậy $$Q(x), S(x)$$ đều phải có bậc là $$2n$$. $$\square$$

Chú ý từ kết quả bài toán này dễ dàng suy ra kết quả bài 2 của đề thi học sinh giỏi Toán Quốc gia năm học 2013–2014:

**Bài toán 6 (VMO, 2014).** *Cho đa thức $$P(x) = (x^2 - 7x + 6)^{2n} + 13$$ với $$n$$ là số nguyên dương. Chứng minh rằng đa thức $$P(x)$$ không thể biểu diễn được dưới dạng tích của $$n + 1$$ đa thức khác hằng số với hệ số nguyên.*

Nếu đa thức $$P(x)$$ chia hết cho đa thức $$Q(x)$$ thì mọi nghiệm của $$Q(x)$$ đều là nghiệm của $$P(x)$$. Tính chất đơn giản này là chìa khoá để giải nhiều bài toán về sự chia hết của đa thức. Chúng ta xem xét một số ví dụ.

**Bài toán 7.** *Với giá trị nào của $$n$$ thì đa thức $$x^{2n} + x^n + 1$$ chia hết cho đa thức $$x^2 + x + 1$$?*

*Lời giải.* Ta có $$\varepsilon = -\frac{1}{2} + i\frac{\sqrt{3}}{2} = \cos\frac{2\pi}{3} + i\cdot\sin\frac{2\pi}{3}$$ là nghiệm của đa thức $$Q(x) = x^2 + x + 1$$. Vì đa thức $$x^2 + x + 1$$ là bất khả quy nên đa thức $$P(x) = x^{2n} + x^n + 1$$ chia hết cho $$Q(x)$$ khi và chỉ khi $$P(\varepsilon) = 0$$. Điều này tương đương với

$$\cos\frac{4n\pi}{3} + i\cdot\sin\frac{4n\pi}{3} + \cos\frac{2n\pi}{3} + i\cdot\sin\frac{2n\pi}{3} + 1 = 0,$$

hay

$$\begin{cases}
\cos\dfrac{2n\pi}{3} \cdot \left(2\cdot\cos\dfrac{2n\pi}{3} + 1\right) = 0 \\
\sin\dfrac{2n\pi}{3} \cdot \left(2\cdot\cos\dfrac{2n\pi}{3} + 1\right) = 0
\end{cases}$$

Từ hệ phương trình trên, ta dễ dàng suy ra $$2\cdot\cos\frac{2n\pi}{3} + 1 = 0$$, tức $$n$$ phải là số không chia hết cho $$3$$. Vậy với $$n = 3k + 1$$ hoặc $$n = 3k + 2$$ thì $$P(x)$$ chia hết cho $$Q(x)$$. $$\square$$

Trong ví dụ dưới đây, một lần nữa, căn của đơn vị lại đóng vai trò then chốt trong việc đi đến lời giải.

**Bài toán 8 (USAMO, 1976).** *Cho $$P(x), Q(x), R(x), S(x)$$ là các đa thức sao cho*

$$P(x^5) + x\cdot Q(x^5) + x^2\cdot R(x^5) = (x^4 + x^3 + x^2 + x + 1)\cdot S(x). \tag{1}$$

*Chứng minh rằng $$P(x)$$ chia hết cho $$x - 1$$.*

*Lời giải.* Đặt $$\omega = e^{\frac{2\pi i}{5}}$$ thì $$\omega^5 = 1$$. Thay $$x$$ lần lượt bằng $$\omega, \omega^2, \omega^3, \omega^4$$, ta được các phương trình:

$$\begin{aligned}
P(1) + \omega \cdot Q(1) + \omega^2 \cdot R(1) &= 0, \\
P(1) + \omega^2 \cdot Q(1) + \omega^4 \cdot R(1) &= 0, \\
P(1) + \omega^3 \cdot Q(1) + \omega^6 \cdot R(1) &= 0, \\
P(1) + \omega^4 \cdot Q(1) + \omega^8 \cdot R(1) &= 0.
\end{aligned}$$

Nhân các phương trình từ 1 đến 4 lần lượt với $$-\omega, -\omega^2, -\omega^3, -\omega^4$$, ta được các phương trình sau:

$$\begin{aligned}
-\omega \cdot P(1) - \omega^2 \cdot Q(1) - \omega^3 \cdot R(1) &= 0, \\
-\omega^2 \cdot P(1) - \omega^4 \cdot Q(1) - \omega \cdot R(1) &= 0, \\
-\omega^3 \cdot P(1) - \omega \cdot Q(1) - \omega^4 \cdot R(1) &= 0, \\
-\omega^4 \cdot P(1) - \omega^3 \cdot Q(1) - \omega^2 \cdot R(1) &= 0.
\end{aligned}$$

Cộng tất cả 8 phương trình lại theo vế và sử dụng tính chất của $$\omega$$ là $$1 + \omega + \omega^2 + \omega^3 + \omega^4 = 0$$, ta được $$5\cdot P(1) = 0$$, tức $$x - 1 \mid P(x)$$. $$\square$$

**Bài toán 9 (VMO, 2015).** *Cho dãy đa thức $$f_n(x)$$ được xác định bởi $$f_0(x) = 2$$, $$f_1(x) = 3x$$, $$f_n(x) = 3x \cdot f_{n-1}(x) + (1 - x - 2x^2)f_{n-2}(x)$$ với mọi $$n \geqslant 2$$. Tìm tất cả các giá trị $$n$$ để đa thức $$f_n(x)$$ chia hết cho đa thức $$x^3 - x^2 + x$$.*

*Lời giải.* Với mỗi $$x$$ cố định, ta xét dãy số $$a_i = f_i(x)$$, khi đó ta có $$a_0 = 2$$, $$a_1 = 3x$$, $$a_n = 3xa_{n-1} + (1 - x - 2x^2)a_{n-2}$$ với mọi $$n \geqslant 2$$. Xét phương trình đặc trưng $$X^2 - 3xX + 2x^2 - x - 1 = 0$$ có hai nghiệm là $$x + 1$$ và $$2x - 1$$. Từ đó ta có dạng tổng quát của $$(a_n)$$ là $$a_n = c_1(x + 1)^n + c_2(2x - 1)^n$$. Từ các điều kiện ban đầu ta suy ra $$c_1 = c_2 = 1$$, tức là $$a_n = (x + 1)^n + (2x - 1)^n$$. Điều này đúng với mọi giá trị của $$x$$, do đó ta có $$f_n(x) = (x + 1)^n + (2x - 1)^n$$.

Bây giờ, ta tìm $$n$$ sao cho $$f_n(x) = (x + 1)^n + (2x - 1)^n$$ chia hết cho đa thức $$Q(x) = x^3 - x^2 + x$$. Vì $$0$$ và $$\alpha = \frac{1 + i\sqrt{3}}{2}$$ là nghiệm của $$Q(x)$$ nên điều này xảy ra khi và chỉ khi $$0$$ và $$\alpha$$ là nghiệm của $$f_n(x)$$. Để có điều này ta phải có:

i) $$1^n + (-1)^n = 0$$, suy ra $$n$$ lẻ.

ii) $$\left(\frac{3 + i\sqrt{3}}{2}\right)^n + (i\sqrt{3})^n = 0$$, tức $$\left(\frac{\sqrt{3} + i}{2}\right)^n + i^n = 0$$. Chuyển các số phức sang dạng lượng giác và dùng công thức lũy thừa, ta được $$\cos\frac{n\pi}{6} + i\cdot\sin\frac{n\pi}{6} + \cos\frac{n\pi}{2} + i\cdot\sin\frac{n\pi}{2} = 0$$, tức $$n$$ phải là số chia hết cho $$3$$.

Kết hợp hai điều kiện i) và ii), ta suy ra điều kiện cần và đủ để $$f_n(x)$$ chia hết cho $$Q(x)$$ là $$n = 6m + 3$$ với $$m$$ nguyên không âm. $$\square$$

## 2. Số phức và đa thức trong bài toán đếm

Số phức có những ứng dụng rất hiệu quả trong các bài toán đếm. Và vai trò trung tâm trong kỹ thuật ứng dụng số phức vào các bài toán đếm tiếp tục là căn nguyên thuỷ của đơn vị. Chú ý là nếu $$\varepsilon$$ là căn nguyên thuỷ bậc $$n$$ của đơn vị thì ta có

i) $$1 + \varepsilon + \cdots + \varepsilon^{n-1} = 0$$.

ii) $$1 + \varepsilon^k + \cdots + \varepsilon^{k(n-1)} = 0$$ với $$(k, n) = 1$$.

Đây chính là tính chất quan trọng của căn nguyên thuỷ thường được sử dụng trong giải toán.

**Bài toán 10 (Chọn đội tuyển PTNK, 2009).** *Tìm số tất cả các số có $$n$$ chữ số lập từ các chữ số $$3, 4, 5, 6$$ và chia hết cho $$3$$.*

*Lời giải.* Gọi $$c_n$$ là số các số có $$n$$ chữ số lập từ các chữ số $$3, 4, 5, 6$$ và chia hết cho $$3$$. Gọi $$\alpha$$ là một nghiệm của phương trình $$\alpha^2 + \alpha + 1 = 0$$. Khi đó $$\alpha^3 = 1$$ và $$\alpha^{2k} + \alpha^k + 1$$ nhận giá trị $$= 0$$ nếu $$k$$ không chia hết cho $$3$$ và $$= 3$$ nếu $$k$$ chia hết cho $$3$$.

Xét đa thức $$P(x) = (x^3 + x^4 + x^5 + x^6)^n$$. Dễ thấy $$c_n$$ chính là bằng tổng các hệ số của các số mũ chia hết cho $$3$$ trong khai triển của $$P(x)$$. Nói cách khác, nếu $$P(x) = \sum_{k=0}^{6n} a_k x^k$$ thì $$c_n = \sum_{k=0}^{2n} a_{3k}$$. Mặt khác ta có

$$P(1) + P(\alpha) + P(\alpha^2) = \sum_{k=0}^{6n} a_k(1 + \alpha^k + \alpha^{2k}) = 3\sum_{k=0}^{2n} a_{3k}.$$

Cuối cùng, do $$P(1) = 4^n$$, $$P(\alpha) = P(\alpha^2) = 1$$ nên ta có

$$c_n = \sum_{k=0}^{2n} a_{3k} = \frac{4^n + 2}{3}. \quad \square$$

**Bài toán 11 (VMO, 2015).** *Cho $$K \in \mathbb{N}^*$$. Tìm số các số tự nhiên $$n$$ không vượt quá $$10^K$$ thỏa mãn đồng thời các điều kiện sau:*

*i) $$n$$ chia hết cho $$3$$.*

*ii) Tất cả các chữ số trong biểu diễn thập phân của $$n$$ đều thuộc tập hợp $$A = \{2, 0, 1, 5\}$$.*

*Lời giải.* Vì $$10^K$$ không chia hết cho $$3$$ nên ta chỉ cần xét các số từ $$0$$ cho đến $$99\cdots 9$$ ($$K$$ chữ số $$9$$). Bổ sung các chữ số $$0$$ vào trước nếu cần thiết, ta đưa về xét các số có dạng $$\overline{a_1 a_2 \cdots a_K}$$ với $$a_i$$ thuộc $$\{2, 0, 1, 5\}$$. Ta cần đếm các số như vậy và chia hết cho $$3$$. Chú ý là $$\overline{a_1 \cdots a_K}$$ chia hết cho $$3$$ khi và chỉ khi $$a_1 + \cdots + a_K$$ chia hết cho $$3$$, ta đưa bài toán về việc đếm số các bộ $$(a_1, a_2, \ldots, a_K) \in A^K$$ sao cho $$a_1 + a_2 + \cdots + a_K$$ chia hết cho $$3$$.

Tiếp theo, hoàn toàn tương tự như ở bài trên, xét đa thức:

$$P(x) = (x^2 + 1 + x + x^5)^K.$$

Ta có

$$P(x) = (x^2 + x + 1 + x^5)^K = \sum_{(a_1, a_2, \ldots, a_K) \in A^K} x^{a_1 + a_2 + \cdots + a_K}.$$

Tổng các hệ số của $$P(x)$$ bằng số các bộ $$(a_1, \ldots, a_K) \in A^K$$ và bằng $$4^K$$. Hơn nữa số các bộ $$(a_1, \ldots, a_K) \in A^K$$ sao cho $$a_1 + a_2 + \cdots + a_K$$ chia hết cho $$3$$ bằng tổng các hệ số của các số mũ chia hết cho $$3$$ trong $$P(x)$$.

Đặt $$P(x) = a_0 + a_1 x + a_2 x^2 + a_3 x^3 + a_4 x^4 + \cdots$$. Ta cần tính:

$$S = a_0 + a_3 + a_6 + \cdots.$$

Gọi $$\varepsilon$$ là nghiệm của phương trình $$x^2 + x + 1 = 0$$ thì ta có $$\varepsilon^3 = 1$$. Từ đó dễ dàng suy ra $$1 + \varepsilon^k + \varepsilon^{2k}$$ nhận giá trị bằng $$0$$ với mọi $$k$$ không chia hết cho $$3$$ và bằng $$3$$ với $$k$$ chia hết cho $$3$$. $$(*)$$

Ta có

$$\begin{aligned}
P(1) &= a_0 + a_1 + a_2 + a_3 + a_4 + \cdots, \\
P(\varepsilon) &= a_0 + a_1\varepsilon + a_2\varepsilon^2 + a_3\varepsilon^3 + a_4\varepsilon^4 + \cdots, \\
P(\varepsilon^2) &= a_0 + a_1\varepsilon^2 + a_2\varepsilon^4 + a_3\varepsilon^6 + a_4\varepsilon^8 + \cdots.
\end{aligned}$$

Áp dụng tính chất $$(*)$$, ta suy ra

$$P(1) + P(\varepsilon) + P(\varepsilon^2) = 3a_0 + 3a_3 + 3a_6 + \cdots$$

Suy ra $$S = \frac{P(1) + P(\varepsilon) + P(\varepsilon^2)}{3} = \frac{4^K + \varepsilon^K + \varepsilon^{2K}}{3}$$. Cuối cùng, lại áp dụng tính chất $$(*)$$, ta suy ra $$S = \frac{4^K - 1}{3}$$ nếu $$K$$ không chia hết cho $$3$$ và $$S = \frac{4^K + 2}{3}$$ nếu $$K$$ chia hết cho $$3$$. $$\square$$

Khi ta làm việc với các tập con, tức là các tổ hợp không lặp thì mô hình những đa thức trên đây không sử dụng được nữa. Với các bài toán này, ta cần đến một mô hình khác.

**Bài toán 12.** *Cho $$X = \{0, 1, \ldots, 25\}$$. Tìm số các tập con $$7$$ phần tử có tổng các phần tử chia hết cho $$19$$.*

*Lời giải.* Với mỗi tập con $$A \subset X$$, gọi $$S(A)$$ là tổng các phần tử của $$A$$. Ta cũng quy ước $$S(\emptyset) = 0$$. Với mỗi $$i = 0, 1, \ldots, 18$$, đặt:

$$P(i) = \{A \subset X \mid \lvert A\rvert = 7 \text{ và } S(A) \equiv i \pmod{19}\}.$$

Ta cần tính $$\lvert P(0)\rvert$$. Gọi $$a$$ là căn nguyên thủy bậc $$19$$ của $$1$$. Khi đó $$1 + a + a^2 + \cdots + a^{18} = 0$$ và $$x^{19} - 1 = (x - 1)(x - a)\cdots(x - a^{18})$$.

Xét đa thức $$Q(x) = (x - 1)(x - a)(x - a^2)\cdots(x - a^{25})$$. Ta tính hệ số của $$x^{19}$$ trong $$Q(x)$$ bằng 2 cách. Một mặt, nếu khai triển $$Q(x)$$ ra thì để được $$x^{19}$$, ta cần lấy $$x$$ từ $$19$$ dấu ngoặc, còn $$7$$ dấu ngoặc khác sẽ lấy các số có dạng $$a^k$$ với $$k$$ thuộc $$\{0, 1, \ldots, 25\}$$. Như thế, ta sẽ có tổng các số có dạng $$a^{S(A)}$$ với $$A$$ chạy qua tất cả các tập con $$7$$ phần tử của $$X$$. Chú ý rằng $$a^{S(A)}$$ chỉ phụ thuộc vào số dư khi chia $$S(A)$$ cho $$19$$ (đó là lý do tại sao ta lấy căn bậc $$19$$ của đơn vị) nên từ đây dễ dàng suy ra tổng nói trên bằng:

$$-\left[\lvert P(0)\rvert + \lvert P(1)\rvert\cdot a + \cdots + \lvert P(18)\rvert\cdot a^{18}\right].$$

Mặt khác, $$Q(x) = (x^{19} - 1)(x - 1)(x - a)\cdots(x - a^6)$$. Suy ra hệ số của $$x^{19}$$ bằng $$-1 \cdot a \cdot a^2 \cdots a^6 = -a^2$$. Từ đây suy ra

$$\lvert P(0)\rvert + \lvert P(1)\rvert a + [\lvert P(2)\rvert - 1]a^2 + \cdots + \lvert P(18)\rvert a^{18} = 0.$$

Điều này đúng với mọi $$a$$ là nghiệm của phương trình:

$$1 + x + x^2 + \cdots + x^{18} = 0.$$

Suy ra đa thức $$\lvert P(0)\rvert + \lvert P(1)\rvert x + [\lvert P(2)\rvert - 1]x^2 + \cdots + \lvert P(18)\rvert x^{18}$$ tỷ lệ với đa thức $$1 + x + \cdots + x^{18}$$ và vì thế:

$$\lvert P(0)\rvert = \lvert P(1)\rvert = \lvert P(2)\rvert - 1 = \cdots = \lvert P(18)\rvert.$$

Như vậy, tất cả các $$\lvert P(i)\rvert$$, $$i \neq 2$$, bằng nhau và bằng $$\frac{C_{19}^7 - 1}{19}$$. Riêng $$\lvert P(2)\rvert$$ lớn hơn đúng $$1$$ đơn vị! Vậy đáp số là $$\frac{C_{19}^7 - 1}{19}$$. $$\square$$

Cuối cùng, ta áp dụng hiệu quả phương pháp trên đây vào một bài toán thi vô địch Quốc tế, một bài toán đẹp của IMO 1995.

**Bài toán 13 (IMO, 1995).** *Cho $$p$$ là một số nguyên tố lẻ. Tìm số các tập con $$A$$ của tập hợp $$\{1, 2, \ldots, 2p\}$$, biết rằng:*

*i) $$A$$ chứa đúng $$p$$ phần tử;*

*ii) Tổng các phần tử của $$A$$ chia hết cho $$p$$.*

*Lời giải.* Xét đa thức $$P(x) = x^{p-1} + x^{p-2} + \cdots + x + 1$$. Đa thức này có $$p - 1$$ nghiệm phức phân biệt. Gọi $$\alpha$$ là một nghiệm bất kỳ của $$P(x)$$. Chú ý rằng $$\alpha, \alpha^2, \ldots, \alpha^{p-1}$$ là $$p - 1$$ nghiệm phân biệt của $$P(x)$$ và $$\alpha^p = 1$$. Do đó, theo định lý Vieta:

$$x^p - 1 = (x - 1)(x - \alpha)(x - \alpha^2)\cdots(x - \alpha^{p-1}).$$

Xét đa thức $$Q(x) = (x - \alpha)(x - \alpha^2)\cdots(x - \alpha^{2p})$$ và gọi:

$$H = \{A \subset \{1, 2, \ldots, 2p\} \mid \lvert A\rvert = p\}.$$

Giả sử $$Q(x) = \sum_{i=0}^{2p} a_i x^i$$. Khi đó:

$$a_p = -\sum_{A \in H} \alpha^{S(A)}, \quad S(A) = \sum_{x \in A} x.$$

Vì nếu $$S(A) \equiv i \pmod p$$ thì $$\alpha^{S(A)} = \alpha^i$$ nên

$$a_p = -\sum_{i=0}^{p-1} n_i \alpha^i,$$

trong đó $$n_i$$ là số các $$A \in H$$ sao cho $$S(A) \equiv i \pmod p$$. Mặt khác, $$Q(x) = (x^p - 1)^2$$, suy ra $$a_p = -2$$. Thành thử:

$$\sum_{i=0}^{p-1} n_i \alpha^i = 2. \tag{*}$$

Xét đa thức $$R(x) = \sum_{i=1}^{p-1} n_i x^i + n_0 - 2$$. Từ đẳng thức $$(*)$$ suy ra $$\alpha$$ là một nghiệm của $$R(x)$$. Vì $$\deg P = \deg R$$ và $$\alpha$$ là một nghiệm bất kỳ của $$P(x)$$ nên $$P(x)$$ và $$R(x)$$ chỉ sai khác nhau hằng số nhân. Từ đó $$n_{p-1} = n_{p-2} = \cdots = n_1 = n_0 - 2$$, suy ra

$$n_0 - 2 = \frac{n_{p-1} + n_{p-2} + \cdots + n_1 + n_0 - 2}{p} = \frac{C_{2p}^p - 2}{p}.$$

Vậy đáp số của bài toán là $$n_0 = 2 + \frac{C_{2p}^p - 2}{p}$$. $$\square$$

## 3. Bài tập

**Bài toán 1.** Tìm tất cả các đa thức $$P(x)$$ thỏa mãn điều kiện:

$$P(x) \cdot P(x + 1) = P(x^2 + 1).$$

**Bài toán 2.** Cho $$n$$ là số nguyên dương. Chứng minh rằng đa thức $$x^n + 4$$ khả quy khi và chỉ khi $$n$$ chia hết cho $$4$$.

**Bài toán 3.** Chứng minh rằng đa thức $$(x^2 - 7x + 6)^{2n} + 13$$ bất khả quy với mọi $$n$$ nguyên dương. (Chú ý rằng bài này mới chỉ là giả thiết, bạn đọc có thể phủ định bài toán nếu kết quả sai.)

**Bài toán 4.** Với giá trị nào của $$n$$ thì đa thức $$(x + 1)^n + x^n + 1$$ chia hết cho đa thức $$x^2 + x + 1$$?

**Bài toán 5.** Có bao nhiêu tập con của $$X = \{1, 2, \ldots, 2015\}$$ có tổng các phần tử chia hết cho $$3$$?

**Bài toán 6 (IMO 2014 Training Camp).** Có bao nhiêu số tự nhiên có $$9$$ chữ số không chứa chữ số $$0$$ và chia hết cho $$11$$?

**Bài toán 7.** Cho ba số nguyên dương $$m, n, p$$, trong đó $$m > 1$$ và $$n + 2 \equiv 0 \pmod m$$. Tìm số bộ $$(x_1, x_2, \ldots, x_p)$$ gồm $$p$$ số nguyên dương sao cho tổng $$(x_1 + x_2 + \cdots + x_p)$$ chia hết cho $$m$$, trong đó mỗi số $$x_1, x_2, \ldots, x_p$$ đều không lớn hơn $$m$$.
