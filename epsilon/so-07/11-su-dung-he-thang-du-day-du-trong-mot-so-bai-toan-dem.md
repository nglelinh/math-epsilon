---
layout: epsilon_article
issue_slug: "so-07"
slug: "11-su-dung-he-thang-du-day-du-trong-mot-so-bai-toan-dem"
section: "Tổ hợp"
title: "Sử dụng hệ thặng dư đầy đủ trong một số bài toán đếm"
author: "Trần Ngọc Thắng"
pages: "103–110"
year: 2016
lang: vi
permalink: /epsilon/so-07/su-dung-he-thang-du-day-du-trong-mot-so-bai-toan-dem/
---

*Trần Ngọc Thắng (THPT Chuyên Vĩnh Phúc)*

Trong bài viết này, tác giả đưa ra một số ứng dụng của hệ thặng dư đầy đủ trong một số bài toán đếm liên quan đến tổ hợp số học. Các bài toán này có thể giải quyết theo một số hướng khác nhưng chúng ta có thể sử dụng kiến thức về hệ thặng dư đầy đủ làm cho lời giải được tự nhiên hơn và gần gũi với kiến thức và nhận thức của học sinh.

**Hệ thặng dư đầy đủ.** Cho số nguyên dương $$m > 1$$. Khi đó tập hợp các số nguyên $$\{a_1, a_2, \ldots, a_m\}$$ được gọi là một hệ thặng dư đầy đủ theo modulo $$m$$ nếu như

$$a_i \not\equiv a_j \pmod{m}, \quad \forall i \ne j \in \{1, 2, \ldots, m\}.$$

**Nhận xét.** Nếu $$\{a_1, a_2, \ldots, a_m\}$$ là hệ thặng dư đầy đủ modulo $$m$$ thì với mọi số nguyên $$x$$, tồn tại $$i \in \{1, 2, \ldots, m\}$$ sao cho $$x \equiv a_i \pmod{m}$$.

**Bổ đề.** Cho số nguyên $$a$$, số nguyên dương $$m$$ với $$(a, m) = 1$$ và $$\{a_1, a_2, \ldots, a_m\}$$ là hệ thặng dư đầy đủ modulo $$m$$. Khi đó $$\{aa_1, aa_2, \ldots, aa_m\}$$ là hệ thặng dư đầy đủ modulo $$m$$.

Bổ đề này chứng minh rất dễ dàng và ta thấy phát biểu của nó khá đơn giản nhưng lại có nhiều ứng dụng trong các bài toán đếm liên quan đến phần số học tổ hợp. Sau đây ta bắt đầu từ bài toán 1, đây là bài toán rất quan trọng liên quan đến tính chất chia hết của tổng các phần tử của các tập hợp con của một tập hợp.

**Bài 1.** Cho $$p$$ là một số nguyên tố và tập hợp $$A = \{1, 2, \ldots, p\}$$ với $$i, k$$ là các số tự nhiên thỏa mãn $$0 \le i \le p - 1$$, $$1 \le k \le p - 1$$. Chứng minh rằng số các tập con gồm $$k$$ phần tử của tập $$A$$ và tổng các phần tử của mỗi tập con đó đồng dư với $$i$$ theo modulo $$p$$ sẽ bằng $$\frac{C_p^k}{p}$$.

**Lời giải.** Kí hiệu $$A_i$$ là tập hợp các tập con có $$k$$ phần tử và tổng các phần tử của mỗi tập con đồng dư với $$i$$ theo modulo $$p$$. Xét hai số tự nhiên phân biệt

$$m, n \in \{0, 1, 2, \ldots, p - 1\}.$$

Xét $$\{a_1, a_2, \ldots, a_k\} \in A_n$$. Do $$(k, p) = 1$$ nên

$$\{kx \mid x = 0, 1, 2, \ldots, p - 1\}$$

là hệ thặng dư đầy đủ modulo $$p$$ nên suy ra tồn tại $$c \in \{0, 1, 2, \ldots, p - 1\}$$ sao cho $$kc \equiv m - n \pmod{p}$$.

Xét tập hợp $$\{a_1 + c, a_2 + c, \ldots, a_k + c\}$$, ta có

$$a_1 + c + a_2 + c + \cdots + a_k + c = a_1 + a_2 + \cdots + a_k + kc \equiv n + m - n \equiv m \pmod{p}.$$

Suy ra $$\{a_1 + c, a_2 + c, \ldots, a_k + c\}$$ tương ứng với một phần tử trong tập $$A_m$$. Do đó

$$\lvert A_n\rvert = \lvert A_m\rvert \implies \lvert A_i\rvert = \frac{\lvert A_0\rvert + \lvert A_1\rvert + \cdots + \lvert A_{p-1}\rvert}{p} = \frac{C_p^k}{p}.$$

Vậy bài toán 1 được chứng minh.

Sau đây ta đưa ra một số bài toán ứng dụng của bài toán 1. Đầu tiên ta xét bài toán Problem 6, IMO 1995. Đây là bài toán khó và sâu sắc, có một số lời giải bài toán này theo hướng sử dụng số phức, phân lớp tập hợp... nhưng dưới đây, chúng tôi sẽ giới thiệu một lời giải khác dựa vào bài toán 1 và cũng từ đó đưa ra lời giải tổng quát cho bài toán này.

**Bài 2 (IMO 1995).** Cho $$p$$ là số nguyên tố lẻ và tập hợp

$$X = \{1, 2, \ldots, 2p\}.$$

Tìm số tập con gồm $$p$$ phần tử của tập $$X$$ sao cho tổng các phần tử của mỗi tập con chia hết cho $$p$$?

**Lời giải.** Do $$p$$ là số nguyên tố lẻ nên

$$1 + 2 + \cdots + p = \frac{p(p + 1)}{2} \;\vdots\; p$$

và

$$p + 1 + p + 2 + \cdots + 2p = p^2 + \frac{p(p + 1)}{2} \;\vdots\; p,$$

suy ra hai tập hợp $$\{1, 2, \ldots, p\}$$ và $$\{p + 1, p + 2, \ldots, 2p\}$$ là hai tập thỏa mãn có $$p$$ phần tử và tổng các phần tử chia hết cho $$p$$.

Xét tập hợp $$A$$ với $$\lvert A\rvert = p$$ và

$$\sum_{x \in A} x \equiv 0 \pmod{p}, \quad A \ne \{1, 2, \ldots, p\}, \{p + 1, p + 2, \ldots, 2p\}.$$

Giả sử trong $$A$$ có $$k$$ phần tử được chọn từ $$\{1, 2, \ldots, p\}$$ và tổng các phần tử này đồng dư với $$i$$ theo modulo $$p$$ thì $$p - k$$ phần tử còn lại phải được chọn từ tập hợp $$\{p + 1, p + 2, \ldots, 2p\}$$ và tổng $$p - k$$ phần tử này phải đồng dư với $$p - i \pmod{p}$$.

Như vậy theo bài toán 1 thì mỗi cách chọn $$k$$ phần tử thuộc tập $$\{1, 2, \ldots, p\}$$ thì số cách chọn $$p - k$$ phần tử còn lại của $$A$$ bằng $$\frac{C_p^k \cdot C_p^{p-k}}{p}$$.

Do đó, số cách chọn tập $$A$$ với $$\lvert A\rvert = p$$ và $$\sum_{x \in A} x \equiv 0 \pmod{p}$$, $$A \ne \{1, 2, \ldots, p\}, \{p + 1, p + 2, \ldots, 2p\}$$ bằng

$$\sum_{k=1}^{p-1} \frac{C_p^k \cdot C_p^k}{p} = \frac{(C_p^0)^2 + (C_p^1)^2 + \cdots + (C_p^p)^2 - 2}{p} = \frac{C_{2p}^p - 2}{p}.$$

Do đó số các tập con thỏa mãn yêu cầu bài toán là:

$$\frac{C_{2p}^p - 2}{p} + 2.$$

---

**Bài 3 (Mở rộng IMO 1995).** Cho $$p$$ là một số nguyên tố lẻ, số nguyên dương $$m \ge p$$ và tập $$X = \{1, 2, \ldots, m\}$$. Tìm số tập con gồm $$p$$ phần tử của tập $$X$$ sao cho tổng các phần tử của mỗi tập con chia hết cho $$p$$?

**Lời giải.** Đặt $$m = pq + r$$, $$0 \le r < p \implies q = \left\lfloor \frac{m}{p} \right\rfloor$$.

Chia tập $$X$$ thành các tập như sau:

$$\begin{aligned}
A_1 &= \{1, 2, \ldots, p\} \\
A_2 &= \{p + 1, p + 2, \ldots, 2p\} \\
&\vdots \\
A_q &= \{(q - 1)p + 1, (q - 1)p + 2, \ldots, pq\} \\
A_{q+1} &= \{pq + 1, pq + 2, \ldots, pq + r\}
\end{aligned}$$

Do $$p$$ là số nguyên tố lẻ nên $$A_1, A_2, \ldots, A_q$$ là các tập thỏa mãn yêu cầu bài toán.

Xét tập hợp $$A \ne A_i$$, $$\forall i = 1, 2, \ldots, q$$ thỏa mãn yêu cầu bài toán, dễ thấy $$A \ne A_{q+1}$$.

Tập hợp $$A$$ gồm có $$i_1 + i_2 + \cdots + i_{q+1} = p$$ phần tử gồm $$i_k$$ phần tử thuộc tập $$A_k$$, $$k = 1, 2, \ldots, q + 1$$, kết hợp với $$A \ne A_i$$, $$\forall i = 1, 2, \ldots, q$$ nên $$0 \le i_1, i_2, \ldots, i_{q+1} < p$$. Theo bài toán 1 thì số tập hợp $$A$$ bằng

$$\sum \frac{C_p^{i_1} C_p^{i_2} \cdots C_p^{i_q} C_r^{i_{q+1}}}{p} = \frac{C_{pq+r}^p - q}{p} = \frac{C_m^p - \left\lfloor \frac{m}{p} \right\rfloor}{p},$$

trong đó tổng lấy theo các bộ $$(i_1, i_2, i_3, \ldots, i_{q+1})$$ số nguyên không âm và nhỏ hơn $$p$$, đồng thời thỏa mãn

$$i_1 + i_2 + i_3 + \cdots + i_{q+1} = p.$$

Vậy số tập thỏa mãn yêu cầu bài toán là

$$\frac{C_m^p - \left\lfloor \frac{m}{p} \right\rfloor}{p} + q = \frac{C_m^p - \left\lfloor \frac{m}{p} \right\rfloor}{p} + \left\lfloor \frac{m}{p} \right\rfloor.$$

---

**Bài 4 (Baltic Way 2014).** Cho $$p$$ là một số nguyên tố và $$n$$ là một số nguyên dương. Tìm số bộ sắp thứ tự $$(a_1, a_2, a_3, a_4)$$ thỏa mãn

$$a_1, a_2, a_3, a_4 \in \{0, 1, 2, \ldots, p^n - 1\} \quad \text{và} \quad p^n \mid (a_1a_2 + a_3a_4 + 1)!$$

**Lời giải.** Trước hết, ta thấy rằng:

Nếu $$x$$ là một số nguyên không chia hết cho $$p$$ thì

$$(x, p^n) = 1 \implies \{xk \mid k = 0, 1, 2, \ldots, p^n - 1\}$$

là hệ thặng dư đầy đủ modulo $$p^n$$. Ta xét các trường hợp:

1. Nếu $$a_1 \not\equiv 0 \pmod{p}$$ và với mỗi cách chọn $$a_3, a_4$$ thì tồn tại duy nhất một số $$a_2 \in \{0, 1, 2, \ldots, p^n - 1\}$$ thỏa mãn $$p^n \mid (a_1a_2 + a_3a_4 + 1)$$.

   Do đó, số bộ sắp thứ tự $$(a_1, a_2, a_3, a_4)$$ trường hợp này là số cách chọn $$a_1 \not\equiv 0 \pmod{p}$$ và $$a_3, a_4 \in \{0, 1, 2, \ldots, p^n - 1\}$$ suy ra số bộ là:

   $$\varphi(p^n) \cdot p^n \cdot p^n = p^{3n} - p^{3n-1}.$$

2. Nếu $$a_1 \equiv 0 \pmod{p} \implies a_3, a_4 \not\equiv 0 \pmod{p}$$ và với mỗi cách chọn $$a_3 \not\equiv 0 \pmod{p}$$, $$a_2 \in \{0, 1, 2, \ldots, p^n - 1\}$$ thì tồn tại duy nhất một số $$a_4 \in \{0, 1, 2, \ldots, p^n - 1\}$$ thỏa mãn

   $$p^n \mid (a_1a_2 + a_3a_4 + 1).$$

   Do đó số bộ sắp thứ tự $$(a_1, a_2, a_3, a_4)$$ trường hợp này là số cách chọn $$a_1 \equiv 0 \pmod{p}$$, $$a_3 \not\equiv 0 \pmod{p}$$, $$a_2 \in \{0, 1, 2, \ldots, p^n - 1\}$$ và là

   $$(p^n - \varphi(p^n)) \cdot p^n \cdot \varphi(p^n) = p^{3n-1} - p^{3n-2}.$$

Do đó số bộ sắp thứ tự thỏa mãn yêu cầu bài toán là

$$p^{3n} - p^{3n-1} + p^{3n-1} - p^{3n-2} = p^{3n} - p^{3n-2}.$$

---

**Bài 5 (Canada Mathematical Olympiad 2014).** Cho $$p$$ là một số nguyên tố lẻ. Tìm số bộ số nguyên có tính thứ tự $$(a_1, a_2, \ldots, a_p)$$ thỏa mãn đồng thời các điều kiện sau:

1. $$a_1, a_2, \ldots, a_p \in \{0, 1, 2, \ldots, p - 1\}$$;
2. $$a_1 + a_2 + \cdots + a_p$$ không chia hết cho $$p$$;
3. $$a_1a_2 + a_2a_3 + \cdots + a_{p-1}a_p + a_pa_1$$ chia hết cho $$p$$.

**Lời giải.** Kí hiệu $$A_i$$, $$i = 0, 1, \ldots, p - 1$$ là tập hợp các bộ sắp thứ tự $$(a_1, a_2, \ldots, a_p)$$ thỏa mãn điều kiện (1), (2) và thỏa mãn

$$a_1a_2 + a_2a_3 + \cdots + a_{p-1}a_p + a_pa_1 \equiv i \pmod{p}.$$

Xét bộ $$(a_1, a_2, \ldots, a_p) \in A_i$$. Do $$(2(a_1 + a_2 + \cdots + a_p), p) = 1$$ nên suy ra

$$\{2(a_1 + a_2 + \cdots + a_p)k \mid k = 0, 1, \ldots, p - 1\}$$

lập thành một hệ thặng dư đầy đủ, suy ra với mỗi số $$j \in \{0, 1, \ldots, p - 1\}$$ thì tồn tại số $$c \in \{0, 1, \ldots, p - 1\}$$ sao cho

$$2(a_1 + a_2 + \cdots + a_p)c \equiv j - i \pmod{p}.$$

Xét bộ $$(a_1 + c, a_2 + c, \ldots, a_p + c)$$, ta thấy bộ này thỏa mãn điều kiện (2). Tiếp theo ta kiểm tra điều kiện (3):

$$\begin{aligned}
(a_1 + c)(a_2 + c) + (a_2 + c)(a_3 + c) + \cdots + (a_p + c)(a_1 + c) &= a_1a_2 + a_2a_3 + \cdots + a_pa_1 + 2c(a_1 + a_2 + \cdots + a_p) + pc^2 \\
&\equiv i + j - i \equiv j \pmod{p}.
\end{aligned}$$

Suy ra $$(a_1 + c, a_2 + c, \ldots, a_p + c)$$ thỏa mãn điều kiện (2), (3). Do đó, bằng cách xét theo $$\bmod p$$ thì mỗi bộ $$(a_1 + c, a_2 + c, \ldots, a_p + c)$$ tương ứng với một bộ thuộc $$A_j$$.

Từ đó suy ra

$$\lvert A_0\rvert = \lvert A_1\rvert = \cdots = \lvert A_{p-1}\rvert = \frac{\lvert A_0\rvert + \lvert A_1\rvert + \cdots + \lvert A_{p-1}\rvert}{p}. \tag{*}$$

Chú ý rằng $$\lvert A_0\rvert + \lvert A_1\rvert + \cdots + \lvert A_{p-1}\rvert$$ là số bộ $$(a_1, a_2, \ldots, a_p)$$ thỏa mãn điều kiện (2), dễ thấy số bộ này bằng $$p^{p-1}(p - 1)$$, kết hợp với (*) ta có

$$\lvert A_0\rvert = \frac{\lvert A_0\rvert + \lvert A_1\rvert + \cdots + \lvert A_{p-1}\rvert}{p} = \frac{p^{p-1}(p - 1)}{p} = p^{p-2}(p - 1).$$

Vậy số bộ cần tìm bằng $$p^{p-2}(p - 1)$$.

Tiếp theo, ta xét một bài toán tương tự bên dưới:

**Bài 6.** Cho $$p$$ là một số nguyên tố lẻ. Tìm số bộ số nguyên có tính thứ tự $$(a_1, a_2, \ldots, a_p)$$ thỏa mãn đồng thời các điều kiện sau:

1. $$a_1, a_2, \ldots, a_p \in \{0, 1, 2, \ldots, p - 1\}$$;
2. $$a_1 + a_2 + \cdots + a_p$$ không chia hết cho $$p$$;
3. $$a_1^2 + a_2^2 + \cdots + a_p^2$$ chia hết cho $$p$$.

**Lời giải.** Kí hiệu $$A_i$$, $$i = 0, 1, \ldots, p - 1$$ là tập hợp các bộ sắp thứ tự $$(a_1, a_2, \ldots, a_p)$$ thỏa mãn điều kiện (1), (2) và thỏa mãn

$$a_1^2 + a_2^2 + \cdots + a_p^2 \equiv i \pmod{p}.$$

Xét bộ $$(a_1, a_2, \ldots, a_p) \in A_i$$. Từ điều kiện $$(2(a_1 + a_2 + \cdots + a_p), p) = 1$$, ta suy ra

$$\{2(a_1 + a_2 + \cdots + a_p)k \mid k = 0, 1, \ldots, p - 1\}$$

lập thành một hệ thặng dư đầy đủ, suy ra với mỗi số $$j \in \{0, 1, \ldots, p - 1\}$$ thì tồn tại số $$c \in \{0, 1, \ldots, p - 1\}$$ sao cho

$$2(a_1 + a_2 + \cdots + a_p)c \equiv j - i \pmod{p}.$$

Xét bộ $$(a_1 + c, a_2 + c, \ldots, a_p + c)$$, ta thấy bộ này thỏa mãn điều kiện (2). Tiếp theo ta kiểm tra điều kiện (3):

$$\begin{aligned}
(a_1 + c)^2 + (a_2 + c)^2 + \cdots + (a_p + c)^2 &= a_1^2 + a_2^2 + \cdots + a_p^2 + 2c(a_1 + a_2 + \cdots + a_p) + pc^2 \\
&\equiv i + j - i \equiv j \pmod{p}.
\end{aligned}$$

Suy ra $$(a_1 + c, a_2 + c, \ldots, a_p + c)$$ thỏa mãn điều kiện (2), (3). Do đó, bằng cách xét theo $$\bmod p$$ thì mỗi bộ $$(a_1 + c, a_2 + c, \ldots, a_p + c)$$ tương ứng với một bộ thuộc $$A_j$$.

Từ đó suy ra

$$\lvert A_0\rvert = \lvert A_1\rvert = \cdots = \lvert A_{p-1}\rvert = \frac{\lvert A_0\rvert + \lvert A_1\rvert + \cdots + \lvert A_{p-1}\rvert}{p}. \tag{*}$$

Ta cũng chú ý rằng $$\lvert A_0\rvert + \lvert A_1\rvert + \cdots + \lvert A_{p-1}\rvert$$ là số bộ $$(a_1, a_2, \ldots, a_p)$$ thỏa mãn điều kiện (2), dễ thấy số bộ này bằng $$p^{p-1}(p - 1)$$, kết hợp với (*) ta có

$$\lvert A_0\rvert = \frac{\lvert A_0\rvert + \lvert A_1\rvert + \cdots + \lvert A_{p-1}\rvert}{p} = \frac{p^{p-1}(p - 1)}{p} = p^{p-2}(p - 1).$$

Vậy số bộ cần tìm bằng $$p^{p-2}(p - 1)$$.

---

**Bài 7 (Mở rộng Canada Mathematical Olympiad 2014).** Cho $$p$$ là một số nguyên tố lẻ và số nguyên dương $$n$$. Tìm số bộ số nguyên, sắp thứ tự $$(a_1, a_2, \ldots, a_p)$$ thỏa mãn đồng thời các điều kiện sau:

1. $$a_1, a_2, \ldots, a_p \in \{1, 2, \ldots, np\}$$;
2. $$a_1 + a_2 + \cdots + a_p$$ không chia hết cho $$p$$;
3. $$a_1a_2 + a_2a_3 + \cdots + a_{p-1}a_p + a_pa_1$$ chia hết cho $$p$$.

*(Bài toán 7 hoàn toàn tương tự bài toán 5.)*

## Tài liệu tham khảo

[1] Nguyễn Văn Mậu (chủ biên), *Chuyên đề chọn lọc Tổ hợp và Toán rời rạc*, NXB Giáo dục, 2008.
[2] Nguyễn Văn Mậu (chủ biên), *Toán Rời rạc và một số vấn đề liên quan*, Tài liệu bồi dưỡng giáo viên hè 2007, Trường ĐHKHTN - ĐHQG Hà Nội.
[3] Trần Nam Dũng (chủ biên), *Chuyên đề toán học số 8, 9*, Trường PTNK - ĐHQG TP. Hồ Chí Minh.
[4] Le Hai Chau - Le Hai Khoi, *Selected Problems of the Vietnamese Mathematical Olympiad (1962 - 2009)*, World Scientific.
[5] Tạp chí Toán học tuổi trẻ, Crux - Canada, AMM - USA.
[6] Titu Andreescu - Zuming Feng, *A path to combinatorics for undergraduates*, Birkhäuser.
[7] Arthur Engel, *Problem - Solving Strategies*, Springer.
[8] Titu Andreescu and Zuming Feng, *102 combinatorial problems from the training of the USA IMO team*.
[9] Các nguồn tài liệu từ internet: `www.mathlinks.org`, `www.imo.org.yu`.
