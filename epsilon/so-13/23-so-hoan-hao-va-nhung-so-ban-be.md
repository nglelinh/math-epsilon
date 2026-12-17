---
layout: epsilon_article
issue_slug: "so-13"
slug: "23-so-hoan-hao-va-nhung-so-ban-be"
section: "Số học"
title: "Số hoàn hảo và những số bạn bè"
author: "Nguyễn Duy Liên"
pages: "288–298"
year: 2017
lang: vi
permalink: /epsilon/so-13/so-hoan-hao-va-nhung-so-ban-be/
---

*Nguyễn Duy Liên (Trường THPT chuyên Vĩnh Phúc)*

Phát minh ra những con số là một trong những thành tựu to lớn của nhân loại. Những con số xuất hiện ở tất cả các lĩnh vực, từ nghiên cứu khoa học đến kinh tế, tài chính, ... Trong bài viết này tôi muốn đưa đến các bạn một góc nhìn mới về những con số, một số ít bài toán xung quanh nó để các bạn thích và sắp thích những con số này để trải nghiệm.

Để nhìn nhận một cách đơn giản hơn về các con số này, tôi xin bổ sung một chút kiến thức nền cơ sở về số các ước, tổng các ước nguyên dương của một số nguyên dương.

**Định nghĩa 1.** Hàm tổng các ước số của số nguyên dương $$n$$, kí hiệu là $$\sigma$$ được xác định bởi $$\sigma(n)$$ bằng tổng mọi ước dương của $$n$$.

*Ví dụ:* $$\sigma(12) = 1 + 2 + 3 + 4 + 6 + 12 = 28$$.

**Định nghĩa 2.** Hàm số các ước số của số nguyên dương $$n$$, kí hiệu là $$\tau$$ được xác định bởi $$\tau(n)$$ bằng số các ước dương của $$n$$.

*Ví dụ:* $$\tau(1) = 1$$; $$\tau(2) = 2$$; $$\tau(12) = 6$$.

Ta có thể biểu diễn các hàm $$\tau(n), \sigma(n)$$ dưới dạng: $$\sigma(n) = \sum_{d \mid n} d$$ và $$\tau(n) = \sum_{d \mid n} 1$$.

**Định lý 1.** Với $$m, n$$ là hai số nguyên dương thỏa mãn $$(m, n) = 1$$ thì $$\sigma(mn) = \sigma(m)\sigma(n)$$.

*Chứng minh.* Nếu $$d$$ là ước của $$mn$$ thì theo định lý cơ bản của số học, $$d$$ có thể biểu diễn một cách duy nhất dưới dạng tích của một ước số của $$m$$ với một ước số của $$n$$ (vì $$n$$ và $$m$$ không có ước số chung khác $$1$$). Có nghĩa là mọi số hạng của $$\sigma(mn)$$ đều xuất hiện đúng một lần trong tích $$\sigma(m)\sigma(n)$$ (tích của tất cả các ước số của $$n$$ và $$m$$). Điều ngược lại cũng đúng, mọi tích như vậy đều là ước của $$mn$$, như vậy hai vế bằng nhau. Định lý được chứng minh. $$\square$$

Tương tự ta chứng minh cho hàm $$\tau(n)$$. Từ định lý trên đây suy ra rằng các hàm $$\tau(n), \sigma(n)$$ có tính chất nhân. Vì thế ta có thể viết công thức của chúng khi biết phân tích thành thừa số nguyên tố của $$n$$.

**Định lý 2.** Giả sử $$p$$ là số nguyên tố, $$\alpha$$ là số nguyên dương. Khi đó

$$\sigma(p^\alpha) = 1 + p + p^2 + \cdots + p^\alpha = \frac{p^{\alpha+1} - 1}{p - 1},$$

và $$\tau(p^\alpha) = \alpha + 1$$.

*Chứng minh.* Các ước của $$p^\alpha$$ là $$1, p, p^2, \ldots, p^\alpha$$. Do đó $$p^\alpha$$ có đúng $$\alpha + 1$$ ước dương. Cho nên ta có $$\tau(p^\alpha) = \alpha + 1$$. Mặt khác

$$\sigma(p^\alpha) = 1 + p + p^2 + \cdots + p^\alpha = \frac{p^{\alpha+1} - 1}{p - 1}.$$

Định lý được chứng minh. $$\square$$

**Định lý 3.** Giả sử số nguyên dương $$n$$ có phân tích ra thừa số nguyên tố $$n = p_1^{\alpha_1}p_2^{\alpha_2}\cdots p_s^{\alpha_s}$$, khi đó ta có đẳng thức sau

$$\sigma(n) = \prod_{j=1}^s \frac{p_j^{\alpha_j + 1} - 1}{p_j - 1} = \frac{p_1^{\alpha_1 + 1} - 1}{p_1 - 1} \cdot \frac{p_2^{\alpha_2 + 1} - 1}{p_2 - 1} \cdots \frac{p_s^{\alpha_s + 1} - 1}{p_s - 1},$$

và

$$\tau(n) = \prod_{j=1}^s (\alpha_j + 1) = (\alpha_1 + 1)(\alpha_2 + 1)\cdots(\alpha_s + 1).$$

*Chứng minh.* Do hai hàm $$\tau(n), \sigma(n)$$ đều có tính chất nhân nên ta có

$$\sigma(n) = \sigma(p_1^{\alpha_1})\cdot \sigma(p_2^{\alpha_2})\cdots \sigma(p_s^{\alpha_s}), \qquad \tau(n) = \tau(p_1^{\alpha_1})\cdot \tau(p_2^{\alpha_2})\cdots \tau(p_s^{\alpha_s}).$$

Chứng minh hoàn tất. $$\square$$

**Định lý 4.** Nếu $$N'$$ là ước của $$N$$ thì $$\frac{\sigma(N')}{N'} \leqslant \frac{\sigma(N)}{N}$$, dấu bằng khi và chỉ khi $$N' = N$$.

*Chứng minh.* Chú ý rằng nếu $$d \mid N$$ thì $$kd = N$$ với $$k$$ nào đó, vì thế $$k = \frac{N}{d} \mid N$$; lập luận này cũng đúng cho điều ngược lại, vì thế $$d \mid N$$ khi và chỉ khi $$\frac{N}{d} \mid N$$, từ đó suy ra

$$\sigma(N) = \sum_{d \mid N} d = \sum_{d \mid N} \frac{N}{d} = N \sum_{d \mid N} \frac{1}{d}.$$

Do đó nếu $$N'$$ là ước thực sự của $$N$$ thì ta có

$$\frac{\sigma(N)}{N} = \sum_{d \mid N} \frac{1}{d} > \sum_{d \mid N'} \frac{1}{d} = \frac{\sigma(N')}{N'}.$$

Định lý được chứng minh. $$\square$$

Từ đó ta có hệ quả.

**Định lý 5.** Số $$N$$ là hoàn hảo khi và chỉ khi $$\sum_{d \mid N} \frac{1}{d} = 2$$.

---

## 1. Số hoàn hảo và số Mersenne

**Định nghĩa 3.** Số nguyên dương $$n$$ được gọi là số hoàn hảo (*perfect*) nếu $$2n = \sigma(n)$$.

*Ví dụ:* $$2 \cdot 6 = 1 + 2 + 3 + 6$$ nên $$6$$ là số hoàn hảo, hoặc $$2 \cdot 28 = 1 + 2 + 4 + 7 + 14 + 28$$ nên $$28$$ là số hoàn hảo.

Sáu số hoàn hảo đầu tiên là $$6, 28, 496, 8128, 33550336, 8589869056$$.

Từ định nghĩa trên và công thức thu được trong quá trình chứng minh Định lý 4, ta suy ra:

**Định lý 6.** Số $$N$$ là hoàn hảo khi và chỉ khi $$\sum_{d \mid N} \frac{1}{d} = 2$$.

Định lý sau mô tả toàn bộ các số hoàn hảo chẵn.

**Định lý 7.** Số nguyên dương chẵn $$n$$ là số hoàn hảo nếu và chỉ nếu $$n = 2^{m-1}(2^m - 1)$$ trong đó $$m$$ là số nguyên dương sao cho $$2^m - 1$$ là số nguyên tố.

*Chứng minh.* Trước tiên, giả sử $$n = 2^{m-1}(2^m - 1)$$, trong đó $$2^m - 1$$ là số nguyên tố. Vì $$2^m - 1$$ là số lẻ nên ta có $$(2^{m-1}, 2^m - 1) = 1$$. Do $$\sigma$$ là hàm có tính chất nhân nên $$\sigma(2^{m-1}) = 2^m - 1$$, $$\sigma(2^m - 1) = 2^m$$ vì $$2^m - 1$$ là số nguyên tố.

Vậy $$\sigma(n) = 2^m(2^m - 1) = 2n$$ và $$n$$ là số hoàn hảo. Ngược lại, giả sử $$n$$ là số hoàn hảo chẵn. Ta viết $$n = 2^s t$$, $$s, t \in \mathbb{Z}^+$$, $$(t, 2) = 1$$. Vì $$(2^s, t) = 1$$, theo tính chất nhân ta được

$$\sigma(n) = \sigma(2^s t) = \sigma(2^s)\sigma(t) = (2^{s+1} - 1)\sigma(t).$$

Do $$n$$ là số hoàn hảo nên $$\sigma(n) = 2n = 2^{s+1}t$$. Từ đó ta có

$$(2^{s+1} - 1)\sigma(t) = 2^{s+1}t. \qquad (1)$$

Do $$(2^{s+1} - 1, 2^{s+1}) = 1$$, từ (1) suy ra $$2^{s+1} \mid \sigma(t)$$. Như vậy tồn tại số nguyên $$q$$ sao cho $$\sigma(t) = 2^{s+1}q$$.

Do đó từ (1) ta được $$(2^{s+1} - 1)2^{s+1}q = 2^{s+1}t$$ suy ra $$(2^{s+1} - 1)q = t$$. Vậy $$q \mid t$$ và $$q \neq t$$. Từ đó ta có

$$t + q = (2^{s+1} - 1)q + q = 2^{s+1}q = \sigma(t).$$

Nếu $$q \neq 1$$ thì tồn tại ít nhất ba ước nguyên dương khác nhau của $$t$$ cụ thể là $$1, q, t$$. Khi đó $$\sigma(t) \geqslant 1 + q + t$$, mâu thuẫn. Vậy $$q = 1$$, và $$t = 2^{s+1} - 1$$ suy ra $$\sigma(t) = t + 1$$, nên $$t$$ là số nguyên tố, vì $$t$$ không có ước dương nào ngoài $$1$$ và $$t$$. Vậy $$n = 2^s(2^{s+1} - 1)$$ trong đó $$2^{s+1} - 1$$ là số nguyên tố. $$\square$$

Từ định lý này ta thấy rằng, để tìm các số hoàn hảo chẵn, ta tìm các số nguyên tố dạng $$2^m - 1$$. Trước tiên ta có nhận xét rằng nếu số có dạng như trên là số nguyên tố, thì số mũ $$m$$ phải là số nguyên tố.

**Định lý 8.** Nếu $$2^m - 1$$ là số nguyên tố thì $$m$$ là số nguyên tố.

*Chứng minh.* Giả sử ngược lại $$m = ab$$, trong đó $$1 < a < m$$, $$1 < b < m$$ khi đó

$$2^m - 1 = 2^{ab} - 1 = (2^a - 1)\left[2^{a(b-1)} + 2^{a(b-2)} + \cdots + 2^a + 1\right].$$

Vì mỗi nhân tử ở vế phải đều lớn hơn $$1$$, nên $$2^m - 1$$ là hợp số (mâu thuẫn). $$\square$$

**Định lý 9.** Nếu $$n$$ là số nguyên dương thì $$M_n = 2^n - 1$$ được gọi là số Mersenne thứ $$n$$. Đặc biệt nếu $$p$$ là số nguyên tố và $$M_p = 2^p - 1$$ cũng là số nguyên tố thì $$M_p$$ được gọi là số nguyên tố Mersenne.

*Ví dụ:* $$M_7 = 2^7 - 1 = 127$$ là một số nguyên tố Mersenne, trong khi $$M_{11} = 2^{11} - 1 = 2047 = 23 \cdot 89$$ là hợp số.

Các số Mersenne có vai trò quan trọng trong việc tìm ra những số nguyên tố lớn (vấn đề có nhiều ứng dụng trong lý thuyết thông tin, mật mã, ...). Vì thế người ta nghiên cứu rất nhiều thuật toán để xác định xem một số Mersenne có phải là số nguyên tố hay không.

**Định lý 10.** Giả sử $$p$$ là một số nguyên tố lẻ. Khi đó mọi ước của số Mersenne $$M_p = 2^p - 1$$ đều có dạng $$2kp + 1$$, trong đó $$k$$ là số nguyên dương.

*Chứng minh.* Giả sử $$q$$ là một ước nguyên tố của $$M_p = 2^p - 1$$. Theo định lý Fermat ta có $$q \mid (2^{q-1} - 1)$$, ta có $$(2^{q-1} - 1, 2^p - 1) = 2^{(p, q-1)} - 1$$. Vì $$q$$ là ước chung của $$2^p - 1$$ và $$2^{q-1} - 1$$ nên $$(2^{q-1} - 1, 2^p - 1) > 1$$.

Vậy $$(p, q - 1) = p$$ (ngược lại $$(p, q - 1) = 1$$ suy ra $$(2^p - 1, 2^{q-1} - 1) = 1$$). Do đó $$p \mid q - 1$$. Tức là tồn tại số nguyên dương $$m$$ để $$q - 1 = mp$$. Vì $$q$$ lẻ nên $$m$$ chẵn, giả sử $$q = mp + 1 = 2kp + 1$$. Vậy $$q = mp + 1 = 2kp + 1$$. $$\square$$

Nhờ định lý này để kiểm tra số Mersenne $$M$$ có phải là số nguyên tố hay không, ta không cần chia nó cho mọi số nguyên tố bé hơn $$\sqrt{M}$$, mà chỉ cần chia cho các số nguyên tố có dạng đã nói trong định lý và nhỏ hơn $$\sqrt{M}$$.

*Ví dụ:* $$M_{13} = 2^{13} - 1 = 8191$$; để xem $$8191$$ có phải là số nguyên tố hay không, ta chỉ cần xem $$8191$$ có ước nguyên tố nào dạng $$26k + 1$$ và bé hơn $$\sqrt{8191} = 90,50\ldots$$ hay không. Như vậy chỉ cần làm phép chia $$8191$$ cho $$53$$ và $$79$$ suy ra $$8191$$ là số nguyên tố Mersenne.

$$M_{23} = 2^{23} - 1 = 8388607$$, $$\sqrt{M_{23}} = 2896,309\ldots$$, số nguyên tố bé nhất có dạng $$46k + 1$$ là $$47$$. Làm phép chia $$8388607$$ cho $$47$$ ta được $$8388607 = 47 \cdot 178481$$. Vậy số Mersenne $$M_{23}$$ không phải là số nguyên tố.

**Ví dụ 1.** Cho $$a, b$$ là hai số hoàn hảo chẵn. Chứng minh $$a^2 + b^2$$ không là số chính phương.

*Lời giải.* Vì $$a, b$$ là hai số hoàn hảo chẵn nên $$a = 2^{p-1}(2^p - 1)$$, $$b = 2^{q-1}(2^q - 1)$$ trong đó $$p, q, 2^p - 1, 2^q - 1$$ là các số nguyên tố. Giả sử rằng $$p > q \geqslant 2$$ và $$a^2 + b^2$$ là số chính phương, cho nên

$$c^2 = a^2 + b^2 = 2^{2(q-1)}\left[2^{2(p-q)}(2^p - 1)^2 + (2^q - 1)^2\right], \qquad c \in \mathbb{Z}^+.$$

Từ đây suy ra

$$2^{2(p-q)}(2^p - 1)^2 + (2^q - 1)^2 = d^2, \qquad d \in \mathbb{Z}^+. \qquad (2)$$

Từ đây thấy rằng:
- Nếu $$p, q$$ cùng lẻ từ (2) suy ra $$2 \equiv d^2 \pmod{3}$$, vô lý.
- Nếu $$p, q$$ khác tính chẵn lẻ vậy $$q = 2$$, $$p \geqslant 3$$, $$p$$ lẻ. Đẳng thức (2) trở thành

$$2^{2(p-2)}(2^p - 1)^2 + 9 = d^2. \qquad (3)$$

Suy ra $$(d, 3) = 1$$ với $$d$$ lẻ. Khi đó từ (3) ta được

$$(d - 3)(d + 3) = \left[2^{p-2}(2^p - 1)\right]^2, \qquad (4)$$

mà $$(d - 3, d + 3) = 2$$ nên

$$\begin{cases} d - 3 = 2x^2 \\ d + 3 = 2y^2 \end{cases} \qquad x, y \in \mathbb{Z}^+, \, y > x.$$

Suy ra $$y^2 - x^2 = 3 \implies y = 2, x = 1 \implies d = 5$$. Thay vào (4) ta được

$$16 = \left[2^{p-2}(2^p - 1)\right]^2 \iff 4 = 2^{p-2}(2^p - 1),$$

vô lý. Từ đó suy ra điều phải chứng minh. $$\square$$

Mặc dù các số hoàn hảo và số Mersenne đã được nghiên cứu hàng trăm năm nay, nhưng vẫn tồn tại nhiều giả thuyết chưa được chứng minh:
- Không tồn tại số tự nhiên lẻ nào là số hoàn hảo.
- Tồn tại vô hạn số nguyên tố Mersenne.

---

## 2. Số thừa và số thiếu

**Định nghĩa 4.** Số nguyên dương $$n$$ được gọi là số thừa (*abundant*) nếu $$\sigma(n) > 2n$$, và được gọi là số thiếu (*deficient*) nếu $$\sigma(n) < 2n$$.

Sáu số nguyên dương thừa đầu tiên là $$12, 18, 20, 24, 30, 36$$.
Sáu số nguyên dương thiếu đầu tiên là $$1, 2, 3, 4, 5, 7$$.

**Ví dụ 2.** Chứng minh rằng mọi lũy thừa của số nguyên tố là số thiếu.

*Lời giải.* Gọi $$p$$ là số nguyên tố, $$k$$ là số nguyên dương thì

$$n = p^k \implies \sigma(p^k) = \frac{p^{k+1} - 1}{p - 1}.$$

Ta có $$2p^k - 1 < p^{k+1}$$ vì $$p \geqslant 2$$ suy ra

$$p^{k+1} - 1 < 2p^{k+1} - 2p^k = 2p^k(p - 1) \iff \frac{p^{k+1} - 1}{p - 1} < 2p^k = 2n.$$

Vậy $$n$$ là số thiếu. $$\square$$

**Ví dụ 3.** Chứng minh rằng mọi bội của một số thừa hoặc số hoàn hảo mà khác chính nó là một số thừa.

*Lời giải.* Gọi $$n$$ là số thừa (hoặc số hoàn hảo), theo định nghĩa $$\frac{\sigma(n)}{n} \geqslant 2$$. Xét một bội của $$n$$ là $$N$$ ($$N \neq n$$), suy ra $$n$$ là ước thực sự của $$N$$. Theo Định lý 4 ta có

$$\frac{\sigma(N)}{N} > \frac{\sigma(n)}{n} \geqslant 2 \iff \sigma(N) > 2N,$$

suy ra $$N$$ là số thừa. $$\square$$

**Ví dụ 4.** Chứng minh rằng nếu $$n = 2^{m-1}(2^m - 1)$$ với $$m$$ là số nguyên dương thỏa mãn $$2^m - 1$$ là hợp số thì $$n$$ là số thừa.

*Lời giải.* Ta có

$$\sigma(n) = \sigma\left(2^{m-1}(2^m - 1)\right) = \sigma(2^{m-1})\sigma(2^m - 1) > (2^m - 1)(2^m - 1 + 1) = 2^m(2^m - 1) = 2n,$$

do đó $$n$$ là số thừa. $$\square$$

---

## 3. Cặp số bạn bè

**Định nghĩa 5.** Hai số nguyên dương $$m, n$$ được gọi là cặp số bạn bè (*amicable pair*) nếu $$\sigma(m) = \sigma(n) = m + n$$.

**Ví dụ 5.** Chứng minh rằng mỗi cặp số nguyên dương sau đây là cặp số bạn bè:
- $$220, 284$$
- $$1184, 1210$$
- $$79750, 88730$$

*Lời giải.* Ta có

$$\sigma(220) = 504 = \sigma(284), \qquad \sigma(1184) = 2394 = \sigma(1210), \qquad \sigma(79750) = 168480 = \sigma(88730).$$

Từ đó thu được điều phải chứng minh. $$\square$$

**Ví dụ 6.** Cho $$n \geqslant 2$$ là số nguyên dương sao cho $$3 \cdot 2^{n-1} - 1$$, $$3 \cdot 2^n - 1$$ và $$3^2 \cdot 2^{2n-1} - 1$$ đều là các số nguyên tố. Chứng minh rằng $$2^n(3 \cdot 2^{n-1} - 1)(3 \cdot 2^n - 1)$$ và $$2^n(3^2 \cdot 2^{2n-1} - 1)$$ là cặp số bạn bè.

*Lời giải.* Đặt $$x = 2^n(3 \cdot 2^{n-1} - 1)(3 \cdot 2^n - 1)$$, $$y = 2^n(3^2 \cdot 2^{2n-1} - 1)$$. Ta có

$$\begin{aligned}
\sigma(x) &= \sigma\left(2^n(3 \cdot 2^{n-1} - 1)(3 \cdot 2^n - 1)\right) \\
&= \sigma(2^n)\sigma(3 \cdot 2^{n-1} - 1)\sigma(3 \cdot 2^n - 1) \\
&= \frac{2^{n+1} - 1}{2 - 1}\left(3 \cdot 2^{n-1} - 1 + 1\right)\left(3 \cdot 2^n - 1 + 1\right) \\
&= 3^2 \cdot 2^{2n-1}(2^{n+1} - 1).
\end{aligned}$$

$$\begin{aligned}
\sigma(y) &= \sigma\left(2^n(3^2 \cdot 2^{2n-1} - 1)\right) \\
&= \sigma(2^n)\sigma(3^2 \cdot 2^{2n-1} - 1) \\
&= (2^{n+1} - 1)\left(3^2 \cdot 2^{2n-1} - 1 + 1\right) \\
&= 3^2 \cdot 2^{2n-1}(2^{n+1} - 1).
\end{aligned}$$

$$\begin{aligned}
x + y &= 2^n(3 \cdot 2^{n-1} - 1)(3 \cdot 2^n - 1) + 2^n(3^2 \cdot 2^{2n-1} - 1) \\
&= 2^n\left(3^2 \cdot 2^{2n} - 3^2 \cdot 2^{n-1}\right) \\
&= 3^2 \cdot 2^{2n-1}(2^{n+1} - 1).
\end{aligned}$$

Vậy $$\sigma(x) = \sigma(y) = x + y$$, nên ta có $$x, y$$ là cặp số bạn bè. $$\square$$

**Ví dụ 7.** Cho $$n, s > 1$$ là các số nguyên dương. Chứng minh rằng $$n$$ và $$(2^s - 1)n + 1$$ không phải là cặp số bạn bè.

*Lời giải.* Đặt $$m = (2^s - 1)n + 1$$, giả sử $$m, n$$ là cặp số bạn bè.

- Nếu $$n$$ lẻ thì $$m$$ chẵn, ta có $$\sigma(n) = m + n$$ lẻ suy ra $$n$$ là số chính phương, $$\sigma(m) = m + n$$ lẻ suy ra $$m = 2^k a^2$$ với $$a, k \in \mathbb{Z}^+, (a, 2) = 1$$.

$$\sigma(m) = \sigma(2^k)\sigma(a^2) = 2^s n + 1 = m + n.$$

Ta có

$$\sigma(m) \geqslant 1 + \frac{m}{2} + m \iff 2^s n + 1 \geqslant \frac{3}{2}\left[(2^s - 1)n + 1\right] + 1 \text{?}$$

Chính xác theo văn bản:

$$\sigma(m) \geqslant 1 + \frac{m}{2} + m \iff 2^s n + 1 \geqslant \left[(2^s - 1)n + 1\right] + \frac{(2^s - 1)n + 1}{2} + 1. \qquad (5)$$

Vì $$s > 1$$ nên $$\frac{(2^s - 1)n + 1}{2} \geqslant n$$. Từ (5) suy ra

$$2^s n + 1 \geqslant (2^s - 1)n + 1 + n + 1 = 2^s n + 2,$$

vô lý.

- Nếu $$n$$ chẵn thì $$m$$ lẻ, từ đó $$\sigma(m) = m + n$$ lẻ suy ra $$m = (2^s - 1)n + 1 = a^2$$ với $$a \in \mathbb{Z}^+, (a, 2) = 1$$, $$\sigma(n) = m + n$$ lẻ suy ra $$n = 2^k b^2$$ với $$b, k \in \mathbb{Z}^+, (b, 2) = 1$$.

Ta có $$2^k \mid n$$ suy ra $$\sigma(2^k) \mid \sigma(n) \iff (2^{k+1} - 1) \mid (a^2 + 2^k b^2)$$, do đó

$$(2^{k+1} - 1) \mid (2a^2 + 2^{k+1}b^2) = 2a^2 + b^2 + (2^{k+1} - 1)b^2.$$

Suy ra tiếp $$(2^{k+1} - 1) \mid (2a^2 + b^2)$$. Giả sử $$p$$ là số nguyên tố $$p \mid (2^{k+1} - 1) \implies p \mid (2a^2 + b^2)$$, do $$(m, n) = 1 \implies (a, b) = 1 \implies p \nmid a, p \nmid b$$.

Mà $$2a^2 + b^2 \equiv 0 \pmod{p} \iff b^2 \equiv (-2)a^2 \pmod{p} \implies \left(\frac{-2}{p}\right) = 1 \implies \left[\begin{array}{l} p \equiv 1 \pmod{8} \\ p \equiv 3 \pmod{8} \end{array}\right.$$

mà $$4 \mid n$$ suy ra $$k \geqslant 2$$, nên $$2^{k+1} - 1 \equiv 7 \pmod{8}$$ phải có ít nhất một ước nguyên tố $$p \equiv 5 \pmod{8}$$ hoặc $$p \equiv 7 \pmod{8}$$ (vô lý).

Vậy $$n$$ và $$(2^s - 1)n + 1$$ không phải là cặp số bạn bè. $$\square$$

---

## 4. $$k$$-hoàn hảo và $$k$$-thừa

**Định nghĩa 6.** Một số nguyên dương $$n$$ được gọi là $$k$$ hoàn hảo (*k-perfect*) nếu $$\sigma(n) = kn$$, chú ý số hoàn hảo được gọi là $$2$$ hoàn hảo.

Một số nguyên dương $$n$$ được gọi là $$k$$ thừa (*k-abundant*) nếu $$\sigma(n) > (k + 1)n$$.

*Ví dụ:*
- Số $$120 = 2^3 \cdot 3 \cdot 5$$ là số $$3$$ hoàn hảo do $$\sigma(120) = 360 = 3 \cdot 120$$.
- Số $$30240 = 2^5 \cdot 3^3 \cdot 5 \cdot 7$$ là số $$4$$ hoàn hảo do $$\sigma(30240) = 120960 = 4 \cdot 30240$$.
- Số $$908107200$$ là số $$4$$ thừa do $$\sigma(908107200) > 5 \cdot 908107200$$.

**Ví dụ 8.** Tìm tất cả các số $$3$$ hoàn hảo có dạng $$n = 2^k \cdot 3 \cdot p$$, với $$p$$ là số nguyên tố lẻ và $$k$$ là số nguyên dương.

*Lời giải.*
- Nếu $$k = 1$$ từ $$\sigma(n) = 3n \iff \sigma(2 \cdot 3 \cdot p) = 3 \cdot 2 \cdot 3 \cdot p \implies p = 2$$ (loại).
- Nếu $$k = 2$$ từ $$\sigma(n) = 3n \iff \sigma(2^2 \cdot 3 \cdot p) = 3 \cdot 2^2 \cdot 3 \cdot p \implies 2p = 7$$ (loại).
- Nếu $$k > 2$$, ta có $$3n = 3 \cdot 2^k \cdot 3 \cdot p$$ và

$$\sigma(n) = \sigma(2^k \cdot 3 \cdot p) = (2^{k+1} - 1) \cdot 4 \cdot (p + 1) \quad (\text{với } p > 3).$$

Mà $$3n = \sigma(n)$$, dẫn đến $$3 \cdot 2^k \cdot 3 \cdot p = (2^{k+1} - 1) \cdot 4 \cdot (p + 1)$$, hay là $$9 \cdot 2^{k-2} \cdot p = (2^{k+1} - 1)(p + 1)$$, dẫn đến

$$p\left(2^{k-2} + 1\right) = 2^{k+1} - 1. \qquad (6)$$

Từ (6) ta thấy $$p < 8$$:
- Nếu $$p = 3$$ thì (6) $$\iff 5 \cdot 2^{k-2} = 4$$ (vô lý do vế trái chia hết cho $$5$$).
- Nếu $$p = 5$$ thì (6) $$\iff 3 \cdot 2^{k-2} = 6 \iff k = 3 \implies n = 2^3 \cdot 3 \cdot 5 = 120$$ thỏa mãn.
- Nếu $$p = 7$$ thì (6) $$\iff 2^{k-2} = 8 \iff k = 5 \implies n = 2^5 \cdot 3 \cdot 7 = 672$$ thỏa mãn.

Vậy có hai số $$3$$ hoàn hảo thỏa mãn là $$120$$ và $$672$$. $$\square$$

**Ví dụ 9.** Chứng minh rằng nếu $$n$$ là số $$3$$ hoàn hảo và $$3$$ không là ước của $$n$$ thì số $$3n$$ là số $$4$$ hoàn hảo.

*Lời giải.* Theo giả thiết ta có $$\sigma(n) = 3n$$ và $$(n, 3) = 1$$, nên ta có

$$\sigma(3n) = \sigma(3)\sigma(n) = 4(3n),$$

hay số $$3n$$ là số $$4$$ hoàn hảo. $$\square$$

---

## 5. Số siêu hoàn hảo

**Định nghĩa 7.** Số nguyên dương $$n$$ được gọi là siêu hoàn hảo (*superperfect*) nếu $$\sigma(\sigma(n)) = 2n$$.

Số $$16$$ là số siêu hoàn hảo bởi vì $$\sigma(\sigma(16)) = \sigma(31) = 32 = 2 \cdot 16$$.

**Ví dụ 10.** Chứng minh rằng nếu $$n = 2^q$$, $$q \in \mathbb{Z}^+$$ và $$2^{q+1} - 1$$ là số nguyên tố thì $$n$$ là số siêu hoàn hảo.

*Lời giải.* Vì $$\sigma(2^q) = 2^{q+1} - 1 = m$$ là một số nguyên tố, suy ra $$\sigma(m) = m + 1 = 2^{q+1} = 2n$$, do đó $$\sigma(\sigma(n)) = 2n$$.

Vậy nếu $$n = 2^q$$, $$q \in \mathbb{Z}^+$$ và $$2^{q+1} - 1$$ là số nguyên tố thì $$n$$ là số siêu hoàn hảo. $$\square$$

**Ví dụ 11.** Chứng minh rằng mọi số siêu hoàn hảo chẵn có dạng $$n = 2^q$$, $$q \in \mathbb{Z}^+$$ với $$2^{q+1} - 1$$ là một số nguyên tố.

*Lời giải.* Nhận xét nếu $$r, s \in \mathbb{Z}^+$$ thì $$\sigma(rs) \geqslant 1 + r + s + rs$$.

Giả sử rằng $$n = 2^q t$$ là siêu hoàn hảo với $$t$$ là số nguyên dương lẻ và $$t > 1$$. Ta có

$$2n = 2^{q+1}t = \sigma(\sigma(2^q t)) = \sigma\left((2^{q+1} - 1)\sigma(t)\right) \geqslant (2^{q+1} - 1)\sigma(t) + (2^{q+1} - 1) + \sigma(t) + 1 > 2^{q+1}\sigma(t) \geqslant 2^{q+1}(t + 1),$$

dẫn đến $$t > t + 1$$, vô lí. Vậy điều giả sử là sai, ta có điều phải chứng minh. $$\square$$

**Ví dụ 12.** Chứng minh rằng nếu $$n = p^2$$, $$p$$ là số nguyên tố lẻ thì $$n$$ không là số siêu hoàn hảo.

*Lời giải.* Giả sử rằng $$n$$ là số siêu hoàn hảo. Ta có

$$2n = \sigma(\sigma(n)) \iff 2p^2 = \sigma(p^2 + p + 1).$$

Giả sử rằng $$q = p^2 + p + 1 = p_1^{\alpha_1} \cdot p_2^{\alpha_2} \cdots p_k^{\alpha_k}$$, $$\alpha_i \in \mathbb{N}^*$$ và $$p_i$$ ($$i = 1, 2, \ldots, k$$) là số nguyên tố lẻ:

$$2p^2 = \sigma(p^2 + p + 1) = \prod_{i=1}^k \sigma(p_i^{\alpha_i}) = \prod_{i=1}^k \frac{p_i^{\alpha_i + 1} - 1}{p_i - 1}. \qquad (7)$$

Nếu $$\alpha_i$$ lẻ khi đó

$$v_2\left(\frac{p_i^{\alpha_i + 1} - 1}{p_i - 1}\right) = v_2\left(p_i^{\alpha_i} + p_i^{\alpha_i - 1} + \cdots + p_i + 1\right) \geqslant 1,$$

và $$v_2(2p^2) = 1$$ nên có duy nhất một $$\alpha_i$$ lẻ chẳng hạn $$\alpha_1$$, từ đó suy ra

$$q = p_1^{\alpha_1} \cdot t^2, \qquad (8)$$

với $$t$$ là số nguyên dương lẻ và $$(t, p_1) = 1$$.

Ta có (7) tương đương với

$$2p^2 = \sigma(q) = \sigma(p_1^{\alpha_1} t^2) = (1 + p_1 + \cdots + p_1^{\alpha_1})\sigma(t^2),$$

tức là

$$\begin{cases} 1 + p_1 + \cdots + p_1^{\alpha_1} = 2p \\ \sigma(t^2) = p \end{cases} \quad (9) \qquad \text{hoặc} \qquad \begin{cases} 1 + p_1 + \cdots + p_1^{\alpha_1} = 2p^2 \\ t = 1 \end{cases} \quad (10)$$

- **Trường hợp (9):** Do $$\alpha_1$$ lẻ suy ra $$2p$$ chia hết cho $$(p_1 + 1)$$ do đó $$2p = 1 + p_1$$ hay $$\alpha_1 = 1$$. Từ (8) ta có $$p^2 + p + 1 = (2p - 1)t^2$$. Suy ra

$$p^2 + (1 - 2t^2)p + t^2 + 1 = 0 \implies \Delta_p = (1 - 2t^2)^2 - 4(t^2 + 1) = 4\left(t^2 - 1\right)^2 - 7 = a^2, \quad a \in \mathbb{Z}^+,$$

tương đương $$(2t^2 - 2 + a)(2t^2 - 2 - a) = 7$$. Suy ra $$t^2 = 3$$, vô lý.

- **Trường hợp (10):** Ta có

$$2p^2 \text{ chia hết cho } (p_1 + 1) \iff \begin{cases} p_1 + 1 = 2p \vee p_1 + 1 = 2p^2 \\ q = p_1^{\alpha_1} \end{cases}$$

Xét hai trường hợp:
  - $$p_1 + 1 = 2p \implies \alpha_1 = 1 \implies q = p_1 = 2p - 1$$. Từ (8) ta có $$p^2 + p + 1 = 2p - 1$$ hay $$p^2 - p + 2 = 0$$, vô lý.
  - $$p_1 + 1 = 2p^2 \implies q = 2p^2 - 1$$. Từ (8) ta có $$p^2 + p + 1 = 2p^2 - 1 \iff p^2 - p - 2 = 0 \implies p = 2$$, vô lý.

Vậy điều giả sử là sai, từ đó ta có điều phải chứng minh. $$\square$$

---

## 6. Bài tập tự luyện

**Bài tập 1.** Tìm số hoàn hảo thứ 7 và thứ 8.

**Bài tập 2.** Tìm số nguyên dương thừa lẻ nhỏ nhất.

**Bài tập 3.** Chứng minh rằng mọi ước của một số thiếu hoặc số hoàn hảo (khác chính nó nếu là số hoàn hảo) là số thiếu.

**Bài tập 4.** Chứng minh rằng $$(n, \varphi(n))$$ không là cặp số bạn bè (với $$n \in \mathbb{Z}^+$$ và $$\varphi(n)$$ là hàm Euler của $$n$$).

**Bài tập 5.** Chứng minh rằng số $$14182439040 = 2^7 \cdot 3^4 \cdot 5 \cdot 7 \cdot 11^2 \cdot 17 \cdot 19$$ là số $$5$$ hoàn hảo *(nguyên văn: $$141824339040$$)*.

**Bài tập 6.** Tìm một số nguyên $$3$$ thừa.

**Bài tập 7.** Chứng minh rằng với mọi số nguyên dương $$k$$ tồn tại vô hạn số nguyên $$k$$ thừa.

**Bài tập 8.**
- a) Chứng minh rằng nếu $$n$$ là số hoàn hảo lẻ thì $$n = p^\alpha m^2$$ với $$p$$ là số nguyên tố lẻ, $$\alpha, m$$ là các số nguyên dương sao cho $$p \equiv \alpha \equiv 1 \pmod{4}$$.
- b) Sử dụng giả thiết phần a) chứng minh rằng nếu $$n$$ là số hoàn hảo lẻ thì $$n \equiv 1 \pmod{4}$$.

**Bài tập 9.** Chứng minh rằng nếu $$n = p^\alpha m^2$$ (với $$p$$ là số nguyên tố lẻ, $$\alpha, m$$ là các số nguyên dương) là số hoàn hảo lẻ thì $$p \equiv n \pmod{8}$$.

**Bài tập 10.** Cho $$n$$ là số nguyên dương. Xét dãy số nguyên dương $$n_1, n_2, n_3, \ldots$$ xác định bởi

$$n_1 = \sigma(n) - n, \qquad n_{k+1} = \sigma(n_k) - n_k \quad \text{với } k = 1, 2, 3, \ldots$$

- a) Chứng minh rằng nếu $$n$$ là số hoàn hảo thì $$n = n_1 = n_2 = n_3 = \cdots$$
- b) Chứng minh rằng nếu $$n$$ và $$m$$ là cặp số bạn bè thì $$n_1 = m, n_2 = n, n_3 = m, n_4 = n, \ldots$$ và hơn nữa tuần hoàn với chu kỳ $$2$$.
- c) Tìm dãy số nguyên được tạo thành nếu $$n = 12496 = 2^4 \cdot 11 \cdot 71$$.

---

## Tài liệu

1. Kenneth H. Rosen, *Elementary Number Theory and Its Applications*.
2. Hà Huy Khoái, *Số học*.
3. *Tạp chí Epsilon*, số 7, năm 2016.
