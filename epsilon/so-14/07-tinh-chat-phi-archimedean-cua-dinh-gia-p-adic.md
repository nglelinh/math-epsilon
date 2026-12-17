---
layout: epsilon_article
issue_slug: "so-14"
slug: "07-tinh-chat-phi-archimedean-cua-dinh-gia-p-adic"
section: "Toán học & Olympic"
title: "Tính chất Phi Archimedean của Định giá P-Adic"
author: "Nguyễn Song Minh"
pages: "55–65"
year: 2018
lang: vi
permalink: /epsilon/so-14/tinh-chat-phi-archimedean-cua-dinh-gia-p-adic/
---

*Nguyễn Song Minh*

## Giới thiệu

Khái niệm về định giá $$p$$-adic (hay còn gọi là số mũ đúng), là một khái niệm quan trọng trong Số học vì nó giúp chuyển hóa các vấn đề Số học sang ngôn ngữ Giải tích để tìm cách giải quyết. Bài viết này có nội dung chính bàn đến một tính chất căn bản của định giá $$p$$-adic, đó là tính phi Archimedean. Phần đầu bài viết trình bày lại những khái niệm, quy tắc và tính chất căn bản. Phần còn lại là các bài toán áp dụng.

### Các quy ước và ký hiệu

Trong bài viết này, chúng ta sử dụng các ký hiệu với ý nghĩa được quy ước thống nhất như sau:

- $$\gcd(a, b)$$: Ước số chung lớn nhất của $$a, b \in \mathbb{Z}$$.
- $$m \nmid a$$: Số nguyên $$a$$ không chia hết cho số nguyên $$m \neq 0$$.
- $$\lfloor x\rfloor$$: Số nguyên lớn nhất không vượt quá số thực $$x$$ (phần nguyên của $$x$$).
- $$\varphi(m)$$: Phi hàm Euler.
- $$v_p(x)$$: Hàm định giá $$p$$-adic.
- $$\mathbb{P}$$: Tập hợp chứa tất cả các số nguyên tố.

## 1. Mở đầu

Với hai số nguyên dương $$a$$ và $$m$$, theo định lý cơ bản của Số học, ta luôn có biểu diễn sau đây:
$$a = \prod_{p \in \mathbb{P}} p^{v_p(a)}, \qquad m = \prod_{p \in \mathbb{P}} p^{v_p(m)}.$$
Ở đó, các bộ số tự nhiên $$\left(v_p(a)\right)_{p \in \mathbb{P}}$$ và $$\left(v_p(m)\right)_{p \in \mathbb{P}}$$ xác định duy nhất, theo nghĩa nếu $$a = m$$ thì điều kiện cần và đủ là $$v_p(a) = v_p(m),\; \forall p \in \mathbb{P}$$.

Việc kiểm tra quan hệ $$m \mid a$$, giờ đây quy về xem xét tính đúng sai của đánh giá
$$v_p(a) \ge v_p(m),\; \forall p \in \mathbb{P}.$$

Việc xem xét quan hệ $$a \equiv b \pmod{m}$$ với $$a > b$$ và $$a, b \in \mathbb{N}^*$$, quy về kiểm tra bất đẳng thức
$$v_p(a - b) \ge v_p(m),\; \forall p \in \mathbb{P}.$$

Như vậy, nhiều định tính cơ bản trong Số học sẽ được kiểm soát qua các đánh giá định lượng với $$v_p$$. Lý do đó cho ta thấy là rất cần quan tâm đến định nghĩa sau.

**Định nghĩa 1 (Định giá $$p$$-adic trên $$\mathbb{N}^*$$).** Nếu số nguyên dương $$m$$ có phân tích ra thừa số nguyên tố ở dạng
$$m = \prod_{p \in \mathbb{P}} p^{v_p(m)},$$
trong đó $$v_p(m) \in \mathbb{N}$$, thì với mỗi một số nguyên tố $$p$$ cố định, $$v_p(m)$$ được gọi là định giá $$p$$-adic của $$m$$.

Ví dụ $$v_2(2016) = 5$$, $$v_3(2016) = 2$$ và $$v_7(2016) = 1$$ còn
$$v_{11}(2016) = v_{17}(2016) = v_{2017}(2016) = 0.$$

Với số nguyên tố $$p$$ và số nguyên dương $$m$$ cho trước, nếu ta đặt
$$\prod_{q \in \mathbb{P} \setminus \{p\}} q^{v_q(m)} = m_0, \qquad v_p(m) = k,$$
thì $$p \nmid m_0$$ và có được $$m = p^k m_0$$.

Như vậy, về bản chất thì $$k = v_p(m)$$ là số lớn nhất trong các số tự nhiên $$t$$ thỏa mãn $$p^t \mid m$$. Vì $$p^t \mid 0$$ với $$t$$ lớn thỏa ý, nên ta mở rộng được khái niệm định giá $$p$$-adic lên $$\mathbb{N}$$ với quy ước
$$v_p(0) = +\infty,\; \forall p \in \mathbb{P}.$$

Nếu quy ước thêm rằng $$v_p(a) = v_p(-a)$$ với $$a \in \mathbb{Z} \setminus \mathbb{N}$$, ta mở rộng được khái niệm định giá $$p$$-adic trên $$\mathbb{Z}$$, vẫn với bản chất $$v_p(m) = k$$, nếu $$m = p^k m_0$$ với $$k \in \mathbb{N}$$, $$m_0 \in \mathbb{Z}$$ và $$p \nmid m_0$$.

Bây giờ, với một số hữu tỷ $$r \neq 0$$ bất kỳ, ta thấy luôn tồn tại duy nhất số nguyên $$k$$ và $$a, b \in \mathbb{Z}^*$$ thỏa $$p \nmid ab$$ và $$r = p^k \frac{a}{b}$$. Nhờ vậy, ta mở rộng được khái niệm lên $$\mathbb{Q}$$, như sau đây.

**Định nghĩa 2 (Định giá $$p$$-adic trên $$\mathbb{Q}$$).** Cho trước một số nguyên tố $$p$$ và số hữu tỷ $$r$$.

i. Nếu $$r = 0$$, thì định giá $$p$$-adic của $$r$$ là $$v_p(0) = +\infty$$.
ii. Nếu $$r \neq 0$$ thì định giá $$p$$-adic của $$r$$ ký hiệu là $$v_p(r)$$ và ta có $$v_p(r) = k$$ khi và chỉ khi $$r = p^k \frac{a}{b}$$, trong đó $$k \in \mathbb{Z}$$ và $$a, b \in \mathbb{Z}^*$$ với $$p \nmid ab$$.

Ở một góc nhìn khác, nếu số hữu tỷ $$r$$ viết được dưới dạng phân số là $$r = \frac{m}{n}$$ với $$m, n \in \mathbb{Z}$$ thì ta sẽ có được
$$v_p(r) = v_p(m) - v_p(n).$$

## 2. Các tính chất cơ bản

Với $$p$$ là một số nguyên tố, $$x, y$$ là các số hữu tỷ bất kỳ và $$a, b, m$$ là các số nguyên với $$m \neq 0$$. Khi đó, chúng ta có các tính chất và quy tắc cơ bản như sau:

1. $$v_p(xy) = v_p(x) + v_p(y)$$ và $$v_p(x^n) = n v_p(x)$$ với $$n \in \mathbb{N}^*$$.
2. $$v_p\left(\frac{x}{y}\right) = v_p(x) - v_p(y)$$, $$v_p(1) = 0$$.
3. $$v_p(\gcd(a, b)) = \min\{v_p(a), v_p(b)\}$$.
4. $$v_p(\operatorname{lcm}(a, b)) = \max\{v_p(a), v_p(b)\}$$.
5. $$x \in \mathbb{Z}$$ khi và chỉ khi $$v_p(x) \ge 0,\; \forall p \in \mathbb{P}$$.
6. $$a \mid b$$ khi và chỉ khi $$v_p(a) \le v_p(b),\; \forall p \in \mathbb{P}$$.
7. $$a \equiv b \pmod{m}$$ khi và chỉ khi $$v_p(a - b) \ge v_p(m),\; \forall p \in \mathbb{P}$$.
8. $$v_p(x + y) \ge \min\{v_p(x), v_p(y)\}$$ và khi $$v_p(x) < v_p(y)$$ thì $$v_p(x + y) = v_p(x)$$.

Các quy tắc và tính chất này đều chứng minh rất đơn giản, qua việc trực tiếp sử dụng định nghĩa về định giá $$p$$-adic trên $$\mathbb{Q}$$. Trong các tính chất đã nêu, bốn tính chất đầu tiên cho ta các quy tắc rất tiện lợi để tính toán định giá. Ba tính chất kế tiếp, thực chất là các điều kiện tương đương, chúng giúp ta chuyển hóa các định tính Số học căn bản thành định lượng theo $$v_p$$. Riêng tính chất cuối cùng, còn được gọi là **tính chất phi Archimedean**, nhờ tính chất này ta hình thành được chuẩn $$p$$-adic trên $$\mathbb{Q}$$ bởi công thức sau đây $$\lVert x\rVert_p = p^{-v_p(x)}$$. Khi ta có chuẩn $$p$$-adic, ta có được các không gian siêu metric với metric $$d(x, y) = \lVert x - y\rVert_p$$. Các không gian siêu metric có một tính chất thú vị là một hình cầu mở (hoặc hình cầu đóng) vừa là một tập mở vừa là một tập đóng và hai hình cầu cứ có điểm chung thì sẽ có một hình cầu chứa hình cầu còn lại. Những tư tưởng hiện đại nhưng rất căn bản này là nền tảng để chúng ta soi xét nhiều bài toán Olympiad.

## 3. Một số bài toán áp dụng

**Bài toán 1.** Cho trước số nguyên tố $$p$$, và $$n$$ (với $$n > 1$$) phân số tối giản $$\frac{a_1}{b_1}, \frac{a_2}{b_2}, \dots, \frac{a_n}{b_n}$$. Biết rằng tổng $$n$$ phân số đó là một số nguyên, đồng thời tồn tại số nguyên dương $$m$$ và chỉ số $$j$$ thỏa $$p^m \mid b_j$$. Chứng minh rằng tồn tại chỉ số $$k \neq j$$ sao cho $$p^m \mid b_k$$.

*Lời giải.* Đặt $$\frac{a_i}{b_i} = r_i$$ và giả sử không tồn tại chỉ số $$k \neq j$$ sao cho $$p^m \mid b_k$$, khi đó
$$v_p(r_j) \le -m < v_p(r_k),\; \forall k \neq j.$$
Từ đây theo tính chất phi Archimedean, ta có
$$v_p\left(\sum_{1 \le i \le n} r_i\right) = v_p(r_j) \le -m < 0.$$
Vậy không thể xảy đến việc $$\sum_{1 \le i \le n} r_i \in \mathbb{Z}$$, trái với giả thiết ban đầu.

**Bài toán 2.** Cho trước các số nguyên dương $$a$$ và $$n$$ lớn hơn $$1$$, giả sử rằng với mỗi số nguyên dương $$m$$ đều tồn tại một số nguyên dương $$r_m$$ sao cho
$$a \equiv r_m^n \pmod{m}.$$
Chứng minh rằng tồn tại số nguyên dương $$\alpha$$ sao cho $$a = \alpha^n$$.

*Lời giải.* Từ giả thiết bài toán, ta thấy rằng sẽ tồn tại $$r \in \mathbb{N}^*$$ sao cho $$a \equiv r^n \pmod{a^2}$$. Như vậy với mọi số nguyên tố $$p$$, ta sẽ có
$$2v_p(a) = v_p(a^2) \le v_p(a - r^n).$$
Ta xét hai trường hợp sau:

1. Nếu $$v_p(a) \neq v_p(r^n)$$, khi đó theo tính chất phi Archimedean ta có
$$2v_p(a) \le v_p(a - r^n) \le \min\{v_p(a), v_p(r^n)\} \le v_p(a).$$
Điều đó dẫn đến là $$v_p(a) = 0$$, để có $$n \mid v_p(a)$$.
2. Nếu $$v_p(a) = v_p(r^n)$$, thế thì $$v_p(a) = v_p(r^n) = n v_p(r)$$, để lại có $$n \mid v_p(a)$$.

Tóm lại, ta luôn có $$n \mid v_p(a)$$ với mọi số nguyên tố $$p$$, vì thế $$\alpha = \prod_{p \in \mathbb{P}} p^{\frac{1}{n}v_p(a)} \in \mathbb{N}^*$$ và ta có điều cần chứng minh từ đẳng thức
$$a = \left(\prod_{p \in \mathbb{P}} p^{\frac{1}{n}v_p(a)}\right)^n.$$
Chứng minh hoàn tất.

**Bài toán 3.** Tìm tất cả các đa thức $$P(x)$$ hệ số nguyên thỏa mãn
$$2^n \mid P(3^n),\; \forall n \in \mathbb{N}.$$

*Lời giải.* Cố định mỗi số nguyên dương $$k$$, khi đó do $$P(x) \in \mathbb{Z}[x]$$ nên với $$a, b \in \mathbb{Z}$$ ta có
$$v_2(a - b) \le v_2(P(a) - P(b)).$$
Kéo theo đánh giá sau đây với mọi số nguyên dương $$n$$:
$$v_2(3^{2^n} - 1) = v_2(3^{2^n + k} - 3^k) \le v_2(P(3^{2^n + k}) - P(3^k)).$$
Theo định lý Euler thì $$2^n \mid (3^{2^n} - 1)$$, cho nên có
$$n \le v_2(3^{2^n} - 1) \le v_2(P(3^{2^n + k}) - P(3^k)),\; \forall n \in \mathbb{N}^*. \qquad (1)$$
Bây giờ nếu $$P(3^k) \neq 0$$, ta chọn $$n > c = v_2(P(3^k))$$, thế thì theo bất đẳng thức Bernoulli ta có $$1 + n \le 2^n$$ và kết hợp giả thiết mà suy ra
$$c < 1 + n < 1 + n + k < 2^n + k \le v_2(P(3^{2^n + k})).$$
Theo tính chất phi Archimedean và đánh giá $$(1)$$, ta có mâu thuẫn là
$$n \le v_2(P(3^{2^n + k}) - P(3^k)) = v_2(P(3^k)) = c.$$
Tổng kết các suy luận trên cho ta thấy $$P(3^k) = 0$$ với mọi số nguyên dương $$k$$, từ đó đa thức $$P(x)$$ có vô số nghiệm nên nó phải là đa thức $$0$$.

**Bài toán 4.** Xét các số hữu tỷ dương $$x_1, x_2, \dots, x_n$$ thỏa mãn $$x_i + \frac{1}{p_i}$$ là các số nguyên dương với $$p_i = \frac{x_1 x_2 \dots x_n}{x_i}$$, $$\forall i = \overline{1, n}$$.

i. Chứng minh rằng $$x_1 x_2 \dots x_n = 1$$.
ii. Có bao nhiêu bộ số $$(x_1, x_2, \dots, x_n)$$ thỏa mãn đề bài?

*Lời giải.* Đặt $$p_1 p_2 \dots p_n = a$$, từ giả thiết ta có đánh giá sau với mọi số nguyên tố $$p$$:
$$0 \le v_p\left(x_i + \frac{1}{p_i}\right) = v_p\left(x_i + \frac{x_i}{a}\right) = v_p(x_i) + v_p(1 + a) - v_p(a). \qquad (2)$$
Lấy tổng lại với lưu ý là $$v_p(a) = (n - 1)\sum_{1 \le i \le n} v_p(x_i)$$, ta có
$$0 \le n v_p(1 + a) - (n - 1) v_p(a). \qquad (3)$$

i. Nếu $$v_p(a) > 0$$, theo tính chất phi Archimedean ta có $$v_p(1 + a) = v_p(1) = 0$$. Vậy nên từ $$(3)$$, có mâu thuẫn với tình huống đang xét là $$0 \le -(n - 1) v_p(a)$$.  
Còn nếu $$v_p(a) < 0$$, theo tính chất phi Archimedean lại có $$v_p(1 + a) = v_p(a)$$. Và lại từ $$(3)$$, có mâu thuẫn với tình huống đang xét là
$$0 \le n v_p(1 + a) - (n - 1) v_p(a) = v_p(a).$$
Tóm lại là luôn phải có $$v_p(a) = 0$$ với mọi $$p \in \mathbb{P}$$, kết hợp $$a > 0$$ ta có được $$a = 1$$ (suy ra $$x_1 x_2 \dots x_n = 1$$).

ii. Từ $$a = 1$$, với mỗi số nguyên tố $$p$$ lẻ và mọi chỉ số $$i$$ theo $$(2)$$ có
$$0 \le v_p(x_i), \qquad 0 \le 1 + v_2(x_i).$$
Vậy, các số hữu tỷ đó có dạng $$x_i = 2^{-1 + k_i}$$ với $$k_i \in \mathbb{N}$$ và từ $$a = 1$$ ta có ràng buộc
$$k_1 + k_2 + \dots + k_n = n.$$
Mỗi bộ $$(k) = (k_1, k_2, \dots, k_n) \in \mathbb{N}^n$$ sẽ tương ứng với một bộ số hữu tỷ dương thỏa yêu cầu, vì thế theo bài toán chia kẹo Euler ta có số bộ cần tìm là $$N = \binom{2n - 1}{n - 1}$$.

Lời giải hoàn tất.

**Bài toán 5.** Cho $$a_1, a_2, \dots$$ là một dãy vô hạn các số nguyên dương. Giả sử tồn tại số nguyên dương $$N$$ sao cho
$$\frac{a_1}{a_2} + \frac{a_2}{a_3} + \dots + \frac{a_{n-1}}{a_n} + \frac{a_n}{a_1} \in \mathbb{Z},\; \forall n \ge N.$$
Chứng minh rằng tồn tại số nguyên dương $$M$$ sao cho $$a_{m+1} = a_m,\; \forall m \ge M$$.

*Lời giải.* Từ giả thiết, ta có ngay $$\frac{a_n}{a_{n+1}} + \frac{a_{n+1} - a_n}{a_1} \in \mathbb{Z},\; \forall n \ge N$$. Vì thế, với mọi số nguyên tố $$p$$ và số nguyên dương $$n \ge N$$ ta có
$$v_p\left(\frac{a_n}{a_{n+1}} + \frac{a_{n+1} - a_n}{a_1}\right) \ge 0,\; \forall n \ge N. \qquad (4)$$
Giả sử tồn tại số nguyên tố $$p$$ sao cho $$v_p(a_n) < v_p(a_{n+1})$$, với $$n \ge N$$. Do $$v_p\left(\frac{a_n}{a_{n+1}}\right) < 0$$ nên từ tính chất của định giá phi Archimedean và $$(4)$$ ta có
$$v_p\left(\frac{a_n}{a_{n+1}}\right) = v_p\left(\frac{a_{n+1} - a_n}{a_1}\right) < 0.$$
Từ đó có
$$0 > v_p(a_n) - v_p(a_{n+1}) = v_p(a_{n+1} - a_n) - v_p(a_1) = v_p(a_n) - v_p(a_1).$$
Tức là
$$v_p(a_n) < v_p(a_{n+1}) = v_p(a_1).$$
Nếu $$p$$ là số nguyên tố thỏa mãn $$v_p(a_n) > v_p(a_{n+1})$$, với $$n \ge N$$. Từ $$(4)$$ và tính chất phi Archimedean có
$$0 \le v_p\left(\frac{a_{n+1} - a_n}{a_1}\right) = v_p(a_{n+1} - a_n) - v_p(a_1) = v_p(a_{n+1}) - v_p(a_1).$$
Như vậy lại có đánh giá
$$v_p(a_1) \le v_p(a_{n+1}) < v_p(a_n).$$
Tóm lại là với $$n \ge N$$ thì nếu $$v_p(a_n) < v_p(a_{n+1})$$ sẽ có
$$v_p(a_n) < v_p(a_{n+1}) = v_p(a_1). \qquad (5)$$
Còn nếu $$v_p(a_n) > v_p(a_{n+1})$$ và $$n \ge N$$, thì sẽ có
$$v_p(a_1) \le v_p(a_{n+1}) < v_p(a_n). \qquad (6)$$
Với mỗi số nguyên tố $$p$$, ta xét hai trường hợp:

1. Nếu tồn tại $$k \ge N$$ sao cho $$v_p(a_k) < v_p(a_{k+1})$$ thế thì theo $$(5)$$ có $$v_p(a_{k+1}) = v_p(a_1)$$. Từ đây $$v_p(a_{k+2}) = v_p(a_1)$$, bởi nếu $$v_p(a_{k+2}) > v_p(a_1) = v_p(a_{k+1})$$ sẽ mâu thuẫn với $$(5)$$ còn nếu $$v_p(a_{k+2}) < v_p(a_1) = v_p(a_{k+1})$$ lại mâu thuẫn với $$(6)$$. Truy toán sẽ cho ta
$$v_p(a_n) = v_p(a_1),\; \forall n \ge k + 1.$$
2. Nếu không tồn tại $$k \ge N$$ sao cho $$v_p(a_k) < v_p(a_{k+1})$$ thì có nghĩa là
$$v_p(a_n) \ge v_p(a_{n+1}),\; \forall n \ge N.$$

Những suy luận trên cho thấy với số nguyên tố $$p$$ bất kỳ, sẽ tồn tại $$N_p$$ để có
$$v_p(a_{n+1}) \le v_p(a_n),\; \forall n \ge N_p.$$
Nhưng do giá trị của $$v_p(a_n)$$ là các số tự nhiên, nên việc không xảy ra dấu bằng chỉ ở hữu hạn chỉ số. Từ đó, với mỗi số nguyên tố $$p$$, đều tồn tại $$M_p$$ đủ lớn sao cho
$$v_p(a_{n+1}) = v_p(a_n),\; \forall n \ge M_p.$$
Cũng từ $$(5)$$ và $$(6)$$ ta lại thấy ngay là với mọi số nguyên tố $$p$$ thì
$$v_p(a_{n+1}) \le \max\{v_p(a_n), v_p(a_1)\} \le \max\{v_p(a_N), v_p(a_1)\},\; \forall n \ge N.$$
Từ đó thấy dãy $$\{a_n\}_{n \in \mathbb{N}^*}$$ chỉ có hữu hạn ước nguyên tố. Chọn $$M = \max M_p$$ với $$p$$ chạy khắp tập các ước nguyên tố của $$\{a_n\}_{n \in \mathbb{N}^*}$$, ta có điều cần chứng minh.

**Bài toán 6.** Chứng minh rằng tồn tại vô số các bộ ba số hữu tỷ $$(a, b, c)$$ thỏa mãn
$$a + b + c = abc = 6.$$

*Lời giải.* Giả sử bộ ba số hữu tỷ $$(a, b, c)$$ thỏa yêu cầu, khi đó có $$c \neq 0$$ đặt $$c = -\frac{6}{m}$$ và có
$$a + b = 6 + \frac{6}{m}, \qquad ab = -m \neq 0.$$
Vậy nên theo Viète, $$a, b$$ là nghiệm của đa thức $$P(x) = mx^2 - (6m + 6)x - m^2$$, đa thức này cần có hai nghiệm hữu tỷ cho nên phải tồn tại $$r \in \mathbb{Q}$$ sao cho
$$\Delta'_P = 9(m + 1)^2 + m^3 = r^2.$$
Đến đây thế $$m + 3 = x$$, ta quy bài toán về đi chứng minh có vô số $$(x, y) \in \mathbb{Q}^2$$ thỏa
$$x^3 - 9x + 9 = y^2.$$
Xét đường cong elliptic có phương trình $$(E) : y^2 = x^3 - 9x + 9$$, ta cần chứng tỏ trên $$(E)$$ có vô số điểm hữu tỷ. Trước tiên, ta thấy $$M_0(0, 3)$$ là một điểm như thế.

![Đường cong elliptic y^2 = x^3 - 9x + 9 và tiếp tuyến tại M_n cắt đường cong tại M_{n+1}](/public/epsilon/so-14/figures/fig07-1.svg)

Giả sử $$M_n(x_n, y_n)$$ là một điểm hữu tỷ trên $$(E)$$, khi đó tiếp tuyến tại $$M_n$$ có phương trình là
$$(T_n) : y = \left(\frac{3x_n^2 - 9}{2y_n}\right)(x - x_n) + y_n.$$
Hoành độ giao điểm của tiếp tuyến đó với $$(E)$$ là nghiệm phương trình
$$\left[\left(\frac{3x_n^2 - 9}{2y_n}\right)(x - x_n) + y_n\right]^2 = x^3 - 9x + 9.$$
Sau biến đổi, phương trình trở thành
$$(x - x_n)^2 \left[x - \left(\frac{3x_n^2 - 9}{2y_n}\right)^2 + 2x_n\right] = 0.$$
Vì thế, tiếp tuyến và đường cong sẽ còn có một điểm chung là
$$M_{n+1}(x_{n+1}, y_{n+1}) = \left(\frac{(3x_n^2 - 9)^2}{4y_n^2} - 2x_n,\; \left(\frac{3x_n^2 - 9}{2y_n}\right)(x_{n+1} - x_n) + y_n\right).$$
Do $$y_n^2 = x_n^3 - 9x_n + 9$$, nên có $$x_{n+1} = f(x_n)$$ với
$$f(x) = \frac{(3x^2 - 9)^2}{4(x^3 - 9x + 9)} - 2x = \frac{x^4 + 18x^2 - 72x + 81}{4(x^3 - 9x + 9)}.$$
Ta có $$x_1 = f(0) = \frac{9}{4}$$, nên $$v_2(x_1) = -2$$. Bây giờ giả sử $$x \in \mathbb{Q}$$ và $$v_2(x) \le -2$$ khi đó rõ ràng có các đánh giá sau:
$$4v_2(x) = v_2(x^4) < 1 + 2v_2(x) = v_2(18x^2),$$
$$4v_2(x) = v_2(x^4) < 3 + v_2(x) = v_2(72x),$$
$$4v_2(x) = v_2(x^4) < 0 = v_2(81),$$
$$3v_2(x) = v_2(x^3) < v_2(x) = v_2(9x),$$
$$3v_2(x) = v_2(x^3) < 0 = v_2(9).$$
Từ đó theo tính chất phi Archimedean ta có
$$v_2(f(x)) = v_2\left(\frac{x^4 + 18x^2 - 72x + 81}{4(x^3 - 9x + 9)}\right) = v_2(x^4 + 18x^2 - 72x + 81) - v_2(x^3 - 9x + 9) - 2 = v_2(x^4) - v_2(x^3) - 2 = v_2(x) - 2.$$
Như vậy, với $$x_1 = \frac{9}{4}$$ và $$x_{n+1} = f(x_n)$$ với $$n \in \mathbb{N}$$, ta có được
$$-2 = v_2(x_1) > v_2(x_2) > \dots > v_2(x_n) > \dots$$
Vậy nên các điểm $$M_n$$ là đôi một phân biệt, và ta có điều phải chứng minh.

## 4. Bài tập

Sau đây là các bài toán để tự luyện tập thêm.

**Bài tập 1.** Cho các số nguyên dương $$a, b, c$$ thỏa mãn $$\gcd(a, b, c) = 1$$ và
$$a \mid bc, \qquad b \mid ca, \qquad c \mid ab.$$
Chứng minh rằng $$\frac{bc}{a}$$ là một số chính phương.

**Bài tập 2.** Cho các số nguyên dương $$a, b, m$$ lớn hơn $$1$$ và số nguyên tố $$p$$ thỏa mãn
$$p^m = ab + 1.$$
Chứng minh rằng $$p(a - 1)(b + 1)$$ không là số chính phương.

**Bài tập 3.** Cho số nguyên dương $$a$$ lớn hơn $$1$$, tìm tất cả các số nguyên tố $$p$$ và $$q$$ thỏa mãn
$$pq \mid (a^{p-q} + 1).$$

**Bài tập 4.** Cho các số hữu tỷ $$a$$ và $$b$$ phân biệt, giả sử tồn tại vô số số nguyên dương $$n$$ thỏa mãn
$$a^n - b^n \in \mathbb{Z}.$$
Chứng minh rằng $$a$$ và $$b$$ đều là các số nguyên.

**Bài tập 5.** Tìm các số nguyên dương $$a, b, c$$ sao cho $$ab - c$$, $$bc - a$$ và $$ca - b$$ đều là các số nguyên dương không có ước nguyên tố lẻ.

**Bài tập 6.** Cho $$f : \mathbb{Z} \to \mathbb{Z}$$ là một hàm số khác hàm hằng thỏa mãn điều kiện là với các số nguyên phân biệt $$a$$ và $$b$$ bất kỳ thì
$$(a - b) \mid (f(a) - f(b)).$$
Chứng minh rằng tồn tại một tập vô hạn $$S$$ chứa các số nguyên tố, sao cho với mỗi $$p \in S$$ đều tồn tại $$m \in \mathbb{Z}$$ sao cho $$p \mid f(m)$$.

**Bài tập 7.** Với mỗi số nguyên dương $$n$$, ký hiệu
$$f(n) = \left(\frac{2^{v_2(n)}}{n}\right)^{v_2\binom{n}{2}}.$$
Chứng minh rằng nếu $$m$$ là một số nguyên dương, và $$a$$ là số nguyên dương lẻ không vượt quá $$m$$ bất kỳ thì
$$a \mid \prod_{1 \le k \le m} f(k).$$

**Bài tập 8.** Cho trước các số nguyên dương $$a, b$$ nguyên tố cùng nhau, dãy $$\{x_n\}_{n \in \mathbb{Z}^+}$$ xác định bởi $$x_1 = a$$, $$x_2 = b$$ và
$$x_{n+2} = \frac{x_{n+1}^2 + x_n^2}{x_{n+1} + x_n},\; \forall n \in \mathbb{N}^*.$$
Chứng minh rằng $$x_n \notin \mathbb{Z},\; \forall n \ge 3$$.

**Bài tập 9.** Với mỗi số thực $$x$$, ta ký hiệu $$\lVert x\rVert$$ là khoảng cách từ $$x$$ đến số nguyên gần $$x$$ nhất. Chứng minh rằng với các số nguyên dương $$a, b$$ luôn tồn tại số nguyên tố $$p$$ và số nguyên dương $$k$$ thỏa mãn
$$\left\lVert \frac{a}{p^k}\right\rVert + \left\lVert \frac{b}{p^k}\right\rVert + \left\lVert \frac{a + b}{p^k}\right\rVert = 1.$$

**Bài tập 10.** Chứng minh rằng với $$n$$ là số nguyên dương thì
$$\operatorname{lcm}\left(\binom{n}{0}, \binom{n}{1}, \dots, \binom{n}{n}\right) = \frac{\operatorname{lcm}(1, 2, \dots, n, n + 1)}{n + 1}.$$

**Bài tập 11.** Cho số nguyên dương $$n \ge 2$$; với mỗi $$s \subset \{1, 2, \dots, n\}$$ và $$s \neq \emptyset$$ ta ký hiệu $$\pi(s) = \prod_{e \in s} e$$. Chứng minh rằng với $$k$$ là số nguyên dương nhỏ hơn $$n$$ thì
$$\prod_{j=k}^n \operatorname{lcm}\left(1, 2, \dots, \left\lfloor \frac{n}{j}\right\rfloor\right) = \gcd\left(\pi(s) : \lvert s\rvert = n - k\right).$$

## Tài liệu

[1] www.mathscope.org  
[2] www.artofproblemsolving.com  
[3] www.mathoverflow.net  
[4] www.math.stackexchange.com  
[5] J. Dieudonné, *Cơ sở giải tích hiện đại*.
