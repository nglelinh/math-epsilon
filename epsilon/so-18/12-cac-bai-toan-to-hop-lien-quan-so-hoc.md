---
layout: epsilon_article
issue_slug: "so-18"
slug: "12-cac-bai-toan-to-hop-lien-quan-so-hoc"
section: "Toán học & Olympic"
title: "Các bài toán tổ hợp liên quan số học"
author: "Lê Phúc Lữ"
pages: "90–98"
year: 2020
lang: vi
permalink: /epsilon/so-18/cac-bai-toan-to-hop-lien-quan-so-hoc/
---

*Lê Phúc Lữ (Cao học Khoa học tự nhiên TPHCM)*

**Tóm tắt.** Trong bài viết này, tác giả giới thiệu một số bài toán tổ hợp nhưng có dùng các định lý, công thức liên quan đến số học như: số mũ đúng, tính tổng các ước,...

## 1. Kiến thức cần nhớ

Các tính chất sau được xét với các số nguyên dương $$a, b, n$$ và $$p$$ là số nguyên tố.

1. $$v_p(ab) = v_p(a) + v_p(b)$$, $$v_p(a^n) = n \cdot v_p(a)$$.
2. $$v_p\left(\frac{a}{b}\right) = v_p(a) - v_p(b)$$ nếu $$b \mid a$$.
3. $$v_p(a) \ge v_p(b)$$ với mọi số nguyên tố $$p$$ khi và chỉ khi $$b \mid a$$. Tính chất này cho ta một hướng tiếp cận định lượng cho bài toán chia hết thông thường.
4. $$v_p(a)$$ chẵn với mọi số nguyên tố $$p$$ khi và chỉ khi $$a$$ là số chính phương.
5. Công thức Legendre để tính số mũ của $$p$$ trong $$n!$$ là

$$v_p(n!) = \sum_{k=1}^{+\infty} \left\lfloor \frac{n}{p^k} \right\rfloor.$$

Tiếp theo là một số công thức về hàm số học.

Cho $$n = p_1^{a_1} p_2^{a_2} \cdots p_k^{a_k}$$ với $$p_1, p_2, \dots, p_k$$ là các số nguyên tố và các số mũ $$a_1, a_2, \dots, a_k$$ nguyên dương. Khi đó:

1. Tổng số ước của $$n$$ là $$\sigma(n) = \prod (1 + p_i + \dots + p_i^{a_i})$$ với tích lấy trên các ước nguyên tố của $$n$$.
2. Số các ước của $$n$$ là $$\tau(n) = (1 + a_1)(1 + a_2)\cdots(1 + a_k)$$.

## 2. Các bài toán chọn lọc

**Bài 1.** Gọi $$A$$ là tập hợp các ước dương của $$30^{10}$$. Hai số $$x, y \in A$$ gọi là liên kết với nhau nếu tồn tại $$k \in \mathbb{Z}^+$$ sao cho $$xy \mid (x^k + y^k)$$. Hỏi có bao nhiêu cặp có tính thứ tự, không nhất thiết phân biệt $$(x, y)$$ liên kết với nhau trong $$A$$?

*Lời giải.* Ta sẽ chứng minh điều kiện cần và đủ để có hai số $$x, y$$ liên kết là $$x, y$$ có cùng tập ước nguyên tố. Thật vậy, chiều thuận hiển nhiên vì $$x \mid y^k$$ và $$y \mid x^k$$ chứng tỏ $$x, y$$ không thể có các ước nguyên tố riêng; chiều đảo thì chỉ cần chọn $$k$$ đủ lớn để với $$p$$ là ước nguyên tố của $$xy$$ thì

$$v_p(xy) = v_p(x) + v_p(y) \le k \min\{v_p(x), v_p(y)\} \le v_p(x^k + y^k).$$

Xét sự có mặt của ước nguyên tố $$2$$ trong hai số $$x, y$$:
1. Nếu chúng cùng có số mũ $$0$$ thì có $$1$$ cách chọn.
2. Nếu chúng cùng có số mũ lớn hơn $$0$$ thì mỗi số có $$10$$ cách chọn nên tổng cộng có $$10^2 + 1 = 101$$ cách.

Do các ước nguyên tố $$2, 3, 5$$ độc lập nhau nên ta đếm được có tất cả

$$(10^2 + 1)^3 = 101^3$$

cặp liên kết nhau. Ngoài cách xử lý trên, ta có thể đếm thủ công bằng cách chia nhỏ các trường hợp. $$\square$$

**Bài 2 (USA MTS 2015).** Cho số nguyên dương $$n \ge 3$$. Người ta xếp $$n$$ số nguyên dương nào đó trên một đường tròn sao cho:
- (i) Tích của hai số không nằm cạnh nhau thì chia hết cho $$2015 \cdot 2016$$.
- (ii) Tích của hai số nằm cạnh nhau thì không chia hết cho $$2015 \cdot 2016$$.

Tìm giá trị lớn nhất của $$n$$.

*Lời giải.* Ta có

$$2015 = 5 \cdot 13 \cdot 31, \qquad 2016 = 2^5 \cdot 3^2 \cdot 7.$$

Đặt $$M = 2015 \cdot 2016$$ và $$N = \{2, 3, 5, 7, 13, 31\}$$.

Giả sử tồn tại $$n$$ số nguyên dương $$x_1, x_2, x_3, \dots, x_n$$ xếp trên vòng tròn thỏa mãn tính chất đã nêu, quy ước $$x_{n+1} \equiv x_1$$ và $$x_{n+2} \equiv x_2$$. Do $$x_i x_{i+1}$$ không chia hết cho $$M$$ với $$i = \overline{1, n}$$ nên tồn tại số nguyên tố $$p_i \in N$$ tương ứng mà

$$v_{p_i}(x_i x_{i+1}) < v_{p_i}(M) \Leftrightarrow v_{p_i}(x_i) + v_{p_i}(x_{i+1}) < v_{p_i}(M) \qquad (*)$$

Chú ý rằng các số $$p_i$$ này có thể trùng nhau. Ta sẽ chứng minh rằng $$p_i \ne p_j$$ với $$i, j$$ là hai chỉ số không kề nhau. Thật vậy, giả sử tồn tại $$i, j$$ không kề nhau sao cho $$p_i = p_j = p$$ (do $$n \ge 4$$ nên tồn tại các chỉ số $$i, j$$ như thế). Đặt $$a = v_p(M)$$ thì theo $$(*)$$, ta có

$$v_p(x_i) + v_p(x_{i+1}) < a \quad \text{và} \quad v_p(x_j) + v_p(x_{j+1}) < a.$$

Suy ra

$$v_p(x_i) + v_p(x_{i+1}) + v_p(x_j) + v_p(x_{j+1}) < 2a \qquad (1)$$

Mặt khác, do $$(i, j)$$, $$(i+1, j+1)$$ là các cặp số không kề nhau nên $$v_p(x_i) + v_p(x_j) \ge a$$, $$v_p(x_{i+1}) + v_p(x_{j+1}) \ge a$$. Suy ra

$$v_p(x_i) + v_p(x_{i+1}) + v_p(x_j) + v_p(x_{j+1}) \ge 2a \qquad (2)$$

Ta thấy $$(1), (2)$$ mâu thuẫn nhau nên nhận xét trên được chứng minh.

Tiếp theo, giả sử tồn tại $$i$$ mà $$p_i = p_{i+1} = p$$ (với các số $$p_i, p_j$$ định nghĩa như trên). Nếu $$v_p(M) = 1$$ thì do các cặp $$x_i x_{i+1}, x_{i+1} x_{i+2}$$ đều không chia hết cho $$M$$ nên dẫn đến $$x_i, x_{i+1}, x_{i+2}$$ đều không chia hết cho $$p$$. Suy ra $$x_i x_{i+2} \;\not\vdots\; M$$, mâu thuẫn vì $$x_i, x_{i+2}$$ không kề nhau. Do đó, ta phải có $$v_p(M) \ge 2$$. Từ đây suy ra, trong dãy các số $$p_1, p_2, \dots, p_n$$ với $$p_i \in N$$, mỗi số nguyên tố xuất hiện không quá $$2$$ lần và nếu nó xuất hiện $$2$$ lần thì bình phương của nó phải là ước của $$M$$. Nói cách khác, $$M$$ chia hết cho tích $$p_1 p_2 \cdots p_n$$.

Do $$M = 2^5 \cdot 3^2 \cdot 5 \cdot 7 \cdot 13 \cdot 31$$ nên để cho số lượng $$n$$ lớn nhất có thể, ta cho số $$2$$ xuất hiện $$2$$ lần, số $$3$$ xuất hiện $$2$$ lần, các ước nguyên tố còn lại xuất hiện $$1$$ lần, tức là có tổng cộng $$8$$ số. Ta lại có thể chọn các số như sau:

$$\frac{M}{2^5}, \frac{M}{2 \cdot 3}, \frac{M}{3^2}, \frac{M}{3 \cdot 5}, \frac{M}{5 \cdot 7}, \frac{M}{7 \cdot 13}, \frac{M}{13 \cdot 31}, \frac{M}{31 \cdot 2}$$

tương ứng với dãy số nguyên tố

$$p_1 = 2, p_2 = 3, p_3 = 3, p_4 = 5, p_5 = 7, p_6 = 13, p_7 = 31, p_8 = 2.$$

Rõ ràng dãy số này thỏa mãn các điều kiện đã cho. Vậy giá trị lớn nhất của $$n$$ là $$8$$. $$\square$$

**Bài 3 (Chuyên Sư phạm HN, 2014).** Xâu nhị phân là một dãy liên tiếp các ký tự $$0, 1$$ được xếp thành một hàng, còn bậc của nó là số xâu nhị phân không trùng với nó nhưng có cùng số lượng ký tự $$0, 1$$ với nó.

*Ví dụ:* xâu nhị phân $$001$$ có bậc $$2$$ vì có hai xâu nhị phân $$100, 010$$ có cùng số lượng $$0, 1$$ với nó.

Hỏi có bao nhiêu cách xếp $$66$$ số $$0$$ và $$33$$ số $$1$$ thành một dãy sao cho với mọi $$k = \overline{1, 99}$$ thì xâu nhị phân tính từ vị trí thứ $$1$$ đến vị trí thứ $$k$$ trong dãy đều có bậc chẵn?

*Lời giải.* Sử dụng định lý Legendre, ta chứng minh được công thức mạnh hơn là định giá $$p$$-adic. Cụ thể là $$v_p(n!) = \frac{n - s_p(n)}{p - 1}$$ với $$s_p(n)$$ là tổng các chữ số của $$n$$ trong hệ $$p$$ phân. Khi đó,

$$\begin{aligned}
v_p(C_n^k) &= v_p(n!) - v_p(k!) - v_p((n - k)!) \\
&= \frac{n - s_p(n)}{p - 1} - \frac{k - s_p(k)}{p - 1} - \frac{n - k - s_p(n - k)}{p - 1} \\
&= \frac{s_p(k) + s_p(n - k) - s_p(n)}{p - 1}.
\end{aligned}$$

Trong trường hợp $$p = 2$$, ta có $$v_2(C_n^k) = s_2(k) + s_2(n - k) - s_2(n)$$.

Trở lại bài toán, ta thấy rằng một xâu nhị phân có $$a$$ số $$0$$ và $$b$$ số $$1$$ thì có bậc là $$C_{a+b}^a - 1$$ (chính là số cách sắp xếp các số $$0, 1$$ lên đường thẳng). Do đó, ta cần sắp xếp các số $$0, 1$$ phù hợp sao cho tính từ đầu dãy đến vị trí thứ $$k$$, nếu có $$l$$ số $$0$$ thì $$C_k^l$$ là lẻ.

- *Nhận xét 1:* $$64$$ số đầu tiên là $$0$$. Thật vậy, nếu trong $$64$$ số đầu tiên có cả $$0$$ lẫn $$1$$ thì $$C_{64}^i$$ là số chẵn, không thỏa. Do đó, $$64$$ số đầu tiên phải giống nhau, và đều là $$0$$.
- *Nhận xét 2:* $$32$$ số tiếp theo là $$1$$. Tương tự trên, chú ý rằng $$2^5 \mid 96$$ nên nếu có một số $$0$$ rơi vào giữa $$32$$ số từ vị trí $$65 \to 96$$ thì ta có hai số $$C_{96}^{65}$$ hoặc $$C_{96}^{66}$$ đều chẵn.
- *Nhận xét 3:* Ba số cuối là $$001$$. Ta chỉ còn ba vị trí với ba số $$0, 0, 1$$ và dễ dàng kiểm tra được rằng nếu xếp theo hai cách kia là $$1, 0, 0$$ thì dẫn đến $$C_{98}^{65}$$ là số chẵn, không thỏa.

Vậy chỉ có đúng một cách xếp thỏa mãn đề bài. $$\square$$

**Bài 4 (TPHCM 2017).** Cho số nguyên dương $$n$$ chẵn và một bảng hình chữ nhật $$n$$ cột, nhiều hàng được điền số thỏa mãn đồng thời các điều kiện sau:
- i) Tổng tất cả các số của mỗi hàng là $$n$$.
- ii) Mỗi hàng được gán một bậc bằng $$a$$ và trên mỗi hàng, ta chỉ được điền các số là $$0$$ với $$a$$ (không có ràng buộc về vị trí của các số trên mỗi hàng). Không có hai hàng có bậc bằng nhau.
- iii) Không thể thêm một hàng mới nào vào bảng mà i), ii) vẫn được thỏa mãn.

Chứng minh rằng nếu trên bảng có lẻ số $$0$$ thì số lẻ lớn nhất trên bảng phải là số chính phương.

*Lời giải.* Giả sử trên một hàng có bậc là $$a$$, có tất cả $$b$$ số $$a$$ được điền thì tổng các số trên hàng là $$n = ab$$ hay $$a$$ là ước của $$n$$. Theo điều kiện ii), iii) thì số hàng của bảng chính là số ước dương của $$n$$.

Gọi $$\sigma(n), f(n)$$ lần lượt là tổng ước dương của $$n$$ và số các ước dương của $$n$$. Số các số khác $$0$$ trên một hàng có bậc bằng $$a$$ là $$\frac{n}{a}$$ nên số các số bằng $$0$$ trên hàng đó là $$n - \frac{n}{a}$$.

Tổng các số $$0$$ trên bảng là

$$\sum_{a \mid n} \left(n - \frac{n}{a}\right) = \sum_{a \mid n} (n - a) = n \cdot f(n) - \sum_{a \mid n} a = n \cdot f(n) - \sigma(n).$$

Do $$n$$ chẵn nên $$\sigma(n)$$ phải lẻ. Đặt $$n = 2^k \cdot q$$ với $$q$$ là số lẻ thì $$q$$ chính là ước lẻ lớn nhất của $$n$$, cũng chính là số lớn nhất có trên bảng. Tổng các ước $$\sigma(n)$$ của $$n$$ có dạng $$\prod_{p^\alpha \parallel n} \sigma(p^\alpha)$$.

1. Nếu $$p = 2$$ thì rõ ràng $$\sigma(2^k)$$ luôn là số lẻ.
2. Nếu $$p > 2$$ thì $$\sigma(p^\alpha) = 1 + p + \dots + p^\alpha$$ là số lẻ nên $$\alpha$$ phải chẵn.

Từ đó suy ra tất cả các ước nguyên tố lẻ của $$n$$ đều có số mũ chẵn. Từ đó suy ra $$q$$ là số chính phương, ta có đpcm. $$\square$$

**Bài 5 (IMO Shortlist 2016).** Cho số nguyên dương $$n > 1$$. Xét bảng ô vuông kích thước $$r \times s$$ thỏa mãn các điều kiện sau:
- i) Tất cả các ước nguyên dương của $$n$$ đều được điền đúng $$1$$ lần trên bảng và không có ô trống.
- ii) Tổng các số trên mỗi hàng bằng nhau.
- iii) Tổng các số trên mỗi cột bằng nhau.

*(Chứng minh không tồn tại bảng như vậy.)*

*Lời giải.* Trước hết, ta có nhận xét rằng $$r, s > 1$$ vì các ước đều phân biệt.

Tiếp theo, vì trên bảng có số $$n$$ nên tất cả các tổng của mỗi hàng, mỗi cột đều lớn hơn $$n$$.

Giả sử $$s \le r$$ và gọi $$a_1, a_2, \dots, a_r$$ là các ước lớn nhất của hàng $$1, 2, \dots, r$$. Ta giả sử tiếp $$a_r$$ là số nhỏ nhất trong đó thì $$a_r$$ sẽ không vượt quá ước lớn thứ $$r$$ của $$n$$ và tất nhiên sẽ không vượt quá $$\frac{n}{r}$$.

Suy ra tất cả các số của cột tương ứng sẽ không vượt quá $$\frac{n}{r}$$, có $$s$$ số như thế nên tổng các số trên cột đó sẽ không vượt quá $$s \cdot \frac{n}{r} \le r \cdot \frac{n}{r} = n$$, mâu thuẫn. $$\square$$

**Bài 6 (Hàn Quốc, 1997).** Cho các số nguyên tố $$p_1, p_2, \dots, p_k$$ phân biệt và các số tự nhiên bất kì $$n_1, n_2, \dots, n_k$$ đều lớn hơn $$1$$. Chứng minh rằng số cặp số $$(x, y)$$ không có thứ tự, nguyên tố cùng nhau và thỏa mãn đẳng thức sau

$$x^3 + y^3 = p_1^{n_1} p_2^{n_2} \cdots p_k^{n_k}$$

sẽ không vượt quá $$2^{k+1}$$.

*Lời giải.* Ta có $$x^3 + y^3 = (x + y)\left(\frac{x^3 + y^3}{x + y}\right)$$ và $$\gcd\left(x + y, \frac{x^3 + y^3}{x + y}\right) = d$$ thì $$d \in \{1, 3\}$$. Ta sẽ chứng minh rằng số cặp $$(x, y)$$ không có thứ tự thỏa mãn sẽ không vượt quá số cách chọn $$x + y$$ và $$\frac{x^3 + y^3}{x + y}$$. Thật vậy:

$$\begin{cases} x + y = a \\ x^3 + y^3 = b \end{cases} (a, b \in \mathbb{Z}) \Leftrightarrow \begin{cases} y = a - x \\ x^3 + (a - x)^3 = b \end{cases}$$

Ta có

$$x^3 + (a - x)^3 = b \Leftrightarrow x^2 - ax + \frac{a^3 - b}{3a} = 0$$

nên phương trình này có không quá hai nghiệm là $$x_0, a - x_0$$ tương ứng với hai nghiệm của hệ ban đầu là $$(x_0, a - x_0), (a - x_0, x_0)$$. Do không có tính thứ tự nên hai nghiệm này được coi như một nghiệm và nhận xét được chứng minh. Tiếp theo, ta sẽ xét hai trường hợp sau:

- Nếu $$3 \notin \{p_1, p_2, p_3, \dots, p_k\}$$ thì với mỗi $$p_i^{n_i}$$ sẽ chỉ thuộc về số $$\frac{x^3 + y^3}{x + y}$$ hoặc $$x + y$$, tức là có $$2$$ cách chọn và khi đó, số cặp $$(x, y)$$ sẽ không vượt quá $$2^k$$.
- Nếu $$3 \in \{p_1, p_2, \dots, p_k\}$$ thì giả sử không mất tính tổng quát, có thể giả sử $$p_1 = 3$$. Khi đó, với $$1 < i \le k$$ thì có $$2$$ cách chọn tương tự như trên cho số $$p_i^{n_i}$$ và với $$i = 1$$, ta có $$4$$ cách chọn là $$3^{n_1}$$ thuộc hoàn toàn về một trong hai số trên hoặc $$3$$ thuộc về một số và $$3^{n_1 - 1}$$ thuộc về số còn lại. Do đó, trong trường hợp này, số cặp $$(x, y)$$ sẽ không quá $$2^{k+1}$$.

Do đó, trong mọi trường hợp, ta đều có đpcm. $$\square$$

**Bài 7 (VMO Mock test 2020).** Với $$k$$ là số nguyên lớn hơn $$1$$, trên bảng có viết sẵn các số

$$1, 2, 3, \dots, 10^k, 10^k + 1.$$

Ở mỗi bước, cho phép xóa đi hai số $$a, b$$ bất kỳ có sẵn trên bảng rồi thay bởi $$f(a, b)$$, trong đó $$f$$ là một hàm hai biến. Gọi $$x$$ là số nguyên dương thu được sau $$10^k$$ bước. Chứng minh rằng với mọi cách chọn cặp số ở mỗi bước:

1. Nếu $$f(a, b) = \gcd(2020ab, a^2 + 506ab + b^2)$$ thì $$x = 1$$.
2. Nếu $$f(a, b) = \gcd(a^2 b^2 + 2019, a^2 + b^2 + 2021)$$ thì $$x$$ không phải số chính phương.

*Lời giải.*

**1)** Ta xét các trường hợp sau:
- Nếu $$a, b$$ cùng lẻ thì $$f(a, b)$$ chẵn.
- Nếu $$a, b$$ cùng chẵn thì $$f(a, b)$$ chẵn.
- Nếu $$a, b$$ khác tính chẵn lẻ thì $$f(a, b)$$ lẻ.

Suy ra số lượng số lẻ hoặc giữ nguyên, hoặc giảm đi $$2$$ đơn vị; mà ban đầu có lẻ số lẻ nên số $$x$$ cuối cùng phải lẻ. Giả sử $$x > 1$$, gọi $$p$$ là một ước nguyên tố của $$x$$.

Nếu $$p = 5$$ thì vì $$5 \mid \gcd(2020ab, a^2 + 506ab + b^2)$$ nên $$5 \mid a^2 + ab + b^2$$.

Ta có bổ đề quen thuộc sau: Nếu $$p = 3k + 2$$ là số nguyên tố và $$p \mid a^2 + ab + b^2$$ thì $$p \mid a, b$$ (chứng minh dễ dàng bằng định lý Fermat nhỏ, chú ý $$a^3 \equiv b^3 \pmod p$$).

Từ đó suy ra các số trước đó đã sinh ra $$a, b$$ cũng chia hết cho $$5$$, kéo theo tất cả các số ban đầu chia hết cho $$5$$; vô lý. Tương tự với $$101$$.

Còn nếu $$p \ne 5, 101$$ thì $$p \mid ab$$, $$p \mid a^2 + 506ab + b^2$$ sẽ kéo theo $$p \mid a, b$$. Tương tự trên cũng suy ra vô lý.

Vậy nên $$x$$ là số lẻ và không có ước nguyên tố lẻ nào, chứng tỏ rằng $$x = 1$$.

**2)** Vì $$a^2 \equiv 1 \pmod 3$$ nếu $$3 \nmid a$$ và $$a^2 \equiv 0 \pmod 3$$ nếu $$3 \mid a$$ nên ta có:
- Nếu $$3 \mid a, 3 \mid b$$ thì $$3 \nmid f(a, b)$$.
- Nếu có đúng một trong hai số $$a, b$$ chia hết cho $$3$$ thì $$3 \mid f(a, b)$$.
- Nếu $$3 \nmid a, 3 \nmid b$$ thì $$3 \nmid f(a, b)$$.

Gọi $$T$$ là số lượng số chia hết cho $$3$$. Sau mỗi bước tính chẵn lẻ của $$T$$ không đổi, mà ban đầu $$T = \frac{10^k - 1}{3}$$ lẻ nên $$x$$ chia hết cho $$3$$. Ngoài ra, $$x$$ không chia hết cho $$9$$ vì nếu ngược lại, do tồn tại $$a, b$$ sao cho $$x = f(a, b) \mid a^2 b^2 + 2019$$ nên $$2019$$ chia hết cho $$9$$, điều này vô lí.

Vậy nên $$x$$ không phải là số chính phương. $$\square$$

**Bài 8 (Đề nghị HSG TPHCM 2019).** Xét một tam giác Pascal có $$2019$$ dòng được bố trí theo dạng tam giác đều và với mỗi số $$1 \le k \le 2019$$ thì dòng thứ $$k$$ có đúng $$k$$ số. Biết rằng ngoại trừ các số ở dòng dưới cùng thì mỗi số ở trên sẽ bằng tổng của hai số kề với nó ở hàng liền dưới. Gọi $$S$$ là số ở đỉnh trên cùng của tam giác và $$a_0, a_1, \dots, a_{2018}$$ là các số ở dòng dưới cùng.

- (a) Chứng minh rằng $$S = C_{2018}^0 a_0 + C_{2018}^1 a_1 + \dots + C_{2018}^{2018} a_{2018}$$.
- (b) Hỏi có bao nhiêu cách cho mỗi số $$a_0, a_1, \dots, a_{2018}$$ nhận giá trị $$0$$ hoặc $$1$$ để $$S$$ chia hết cho $$1009$$?

*Lời giải.*

**(a)** Ta sẽ chứng minh bằng quy nạp rằng nếu tam giác Pascal có $$n + 1$$ dòng và các số ở dòng cuối là $$a_0, a_1, \dots, a_n$$ thì số ở dòng trên cùng sẽ là

$$S = C_n^0 a_0 + C_n^1 a_1 + \dots + C_n^n a_n.$$

Với $$n = 1$$, ta thấy tam giác có hai dòng và hiển nhiên $$S = a_0 + a_1 = C_1^0 a_0 + C_1^1 a_1$$.

Giả sử khẳng định đúng với $$n$$. Ta thêm vào bên dưới tam giác Pascal có $$n + 1$$ dòng một dòng mới gồm $$n + 2$$ số là $$b_0, b_1, \dots, b_{n+1}$$. Khi đó, theo giả thiết quy nạp thì

$$S = C_n^0 a_0 + C_n^1 a_1 + \dots + C_n^n a_n = C_n^0(b_0 + b_1) + C_n^1(b_1 + b_2) + \dots + C_n^n(b_n + b_{n+1}).$$

Với $$1 \le i \le n$$ thì hệ số của $$b_i$$ trong $$S$$ sẽ là $$C_n^{i-1} + C_n^i = C_{n+1}^i$$ nên từ đó suy ra

$$S = C_{n+1}^0 b_0 + C_{n+1}^1 b_1 + \dots + C_{n+1}^{n+1} b_{n+1}.$$

Theo nguyên lý quy nạp thì khẳng định đúng. Thay $$n = 2018$$, ta có điều phải chứng minh.

**(b)** Với $$p$$ là số nguyên tố lẻ, ta có các tính chất sau:
- i) $$C_{2p}^p \equiv 2 \pmod p$$.
- ii) $$C_{2p}^k \equiv 0 \pmod p$$ với $$1 \le k \le 2p - 1$$ và $$k \ne p$$.

*Chứng minh i):* Ta có

$$C_{2p}^p - 2 = \frac{(2p)!}{p! p!} - 2 = \frac{(p+1)(p+2)\cdots(2p-1)(2p)}{p!} - 2 = 2 \frac{(p+1)(p+2)\cdots(2p-1) - (p-1)!}{(p-1)!}.$$

Tử số đồng dư với $$1 \cdot 2 \cdot 3 \cdots (p-1) - (p-1)! = 0$$ theo modulo $$p$$ nên $$C_{2p}^p \equiv 2 \pmod p$$.

*Chứng minh ii):* Do $$C_{2p}^k = C_{2p}^{2p-k}$$ nên ta có thể giả sử $$1 \le k < p$$. Biến đổi tương tự trên thì

$$C_{2p}^k = \frac{(2p - k + 1)(2p - k + 2)\cdots(2p - 1)(2p)}{k!}.$$

Ta thấy tử số chia hết cho $$p$$ trong khi $$(p, k!) = 1$$ vì $$1 \le k < p$$ nên mẫu số không chia hết cho $$p$$, tức là biểu thức trên chia hết cho $$p$$.

Từ đó ta thấy rằng, để $$1009 \mid S$$ thì $$a_0 + a_{2018} + 2a_{1009}$$ phải chia hết cho $$1009$$. Điều này chỉ xảy ra khi tất cả các số này bằng $$0$$. Các giá trị còn lại ta có thể chọn tùy ý là $$0$$ hoặc $$1$$ nên có tất cả $$2^{2016}$$ cách. $$\square$$

**Bài 9 (Nữ sinh Trung Quốc 2012).** Mỗi ô của bảng hình chữ nhật $$n \times 4$$ được điền các số $$1$$ và $$-1$$. Biết rằng tổng các số mỗi hàng và mỗi cột đều bằng $$0$$. Gọi $$f(n)$$ là số cách điền thỏa mãn.
- (a) Tính $$f(4)$$.
- (b) Chứng minh rằng với mọi $$p$$ là số nguyên tố lẻ thì $$f(2p) \equiv 6 \pmod{2p}$$.

*Lời giải.* Ta nhận xét rằng các cách điền các số $$1, -1$$ ở mỗi cột của bảng sẽ có một trong các dạng là:

`XXOO`, `OOXX`, `XOXO`, `OXOX`, `XOOX`, `OXXO`.

Gọi số cột có các dạng trên lần lượt là $$a, b, c, d, e, f$$ với tổng là $$2p$$. So sánh số lượng số $$0$$ (tức `O`) ở các hàng, ta có hệ:

$$\begin{cases}
a + c + e = b + d + f \\
a + d + f = b + c + e \\
a + d + e = b + c + f \\
a + c + f = b + d + e
\end{cases}$$

Từ hệ này dễ dàng suy ra $$a = b$$, $$c = d$$, $$e = f$$. Số cách điền có dạng

$$M = \sum_{a=b, c=d, e=f, a+b+c+d+e+f=2p} \frac{(2p)!}{a! b! c! d! e! f!} = \sum_{a+c+e=p} \frac{(2p)!}{(a! c! e!)^2}.$$

**(a)** Ta có $$f(4) = \sum_{a+c+e=2} \frac{24}{(a! c! e!)^2}$$. Xét trực tiếp các trường hợp (một số bằng $$2$$ và hai số bằng $$0$$, hoặc hai số bằng $$1$$ và một số bằng $$0$$), ta đếm được $$f(4) = 270$$.

**(b)** Do $$p$$ nguyên tố nên chỉ khi có một số (trong ba số $$a, c, e$$) bằng $$p$$ và hai số bằng $$0$$ thì phân số mới không chia hết cho $$p$$, còn lại đều chia hết cho $$p$$.

Do đó, theo $$\bmod p$$, số $$M$$ đồng dư với $$3 C_{2p}^p$$. Bằng cách khai triển trực tiếp, dễ thấy $$C_{2p}^p - 2$$ chia hết cho $$p$$ nên ta có $$M \equiv 6 \pmod p$$, ngoài ra dễ thấy $$M$$ chẵn nên $$M \equiv 6 \pmod{2p}$$. $$\square$$

**Bài 10 (Dựa theo IMO Shortlist 2001).** Một bộ $$5$$ số nguyên dương có thứ tự $$(m, n, p, q, r)$$ được gọi là "tốt" nếu chúng là các số hạng liên tiếp của một cấp số cộng có công sai không chia hết cho $$5$$.
1. Hỏi từ $$100$$ số nguyên dương đầu tiên, ta cần chọn ra ít nhất bao nhiêu số để chắc chắn rằng trong đó, luôn tồn tại một bộ tốt?
2. Hỏi trong một dãy $$(a_1, a_2, \dots, a_{100})$$ gồm $$100$$ số nguyên dương bất kỳ (không nhất thiết phân biệt), có thể chọn ra được nhiều nhất bao nhiêu bộ tốt? Hai bộ được xem là khác nhau nếu có một phần tử trong bộ này có số thứ tự khác tất cả số thứ tự các phần tử trong bộ kia.

*Lời giải.* Gọi $$k$$ là công sai của cấp số cộng trong đề bài thì rõ ràng $$(k, 5) = 1$$. Ta có

$$x_b = x_a + k, \quad x_c = x_a + 2k, \quad x_d = x_a + 3k, \quad x_e = x_a + 4k.$$

Suy ra các số này lập thành một hệ thặng dư đầy đủ modulo $$5$$, tức là có đúng một số chia hết cho $$5$$ và có số dư là $$0, 1, 2, 3, 4$$.

**(a)** Trong các số nguyên dương $$1 \to 100$$, ta chọn tất cả các số chia $$5$$ dư $$0, 1, 2, 3$$ thì thu được $$80$$ số và rõ ràng không có hệ thặng dư đầy đủ modulo $$5$$ nào tạo thành nên chắc chắn sẽ không có bộ tốt. Do đó, cần lấy ít nhất $$81$$ số.

Ta cần chứng minh rằng khi lấy $$81$$ số thì luôn thỏa mãn. Thật vậy, trong các số $$1 \to 100$$, ta chia thành $$20$$ bộ, mỗi bộ gồm $$5$$ số liên tiếp thì khi lấy $$81$$ số, ta đã bỏ đi $$19$$ số; tức là có một bộ vẫn còn giữ nguyên các phần tử của nó, và đó rõ ràng là bộ tốt. Vì thế nên GTNN cần tìm là $$81$$.

**(b)** Gọi $$A, B, C, D, E$$ lần lượt là số lượng số của dãy chia $$5$$ dư $$0, 1, 2, 3, 4$$ thì

$$A + B + C + D + E = 100.$$

Khi đó, số bộ $$5$$ số thỏa mãn đề bài sẽ là

$$m \le ABCDE \le \left(\frac{A + B + C + D + E}{5}\right)^5 = 20^5.$$

Để xây dựng dãy số thỏa mãn, ta chỉ cần xét $$a_1 \to a_{20}$$ bằng $$1$$, $$a_{21} \to a_{40}$$ bằng $$2$$, $$a_{41} \to a_{60}$$ bằng $$3$$, $$a_{61} \to a_{80}$$ bằng $$4$$ và $$a_{81} \to a_{100}$$ bằng $$5$$. Dễ thấy trong dãy này, giá trị của $$m = 20^5$$.

Vậy giá trị lớn nhất cần tìm là $$20^5$$. $$\square$$
