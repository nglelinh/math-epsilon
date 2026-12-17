---
layout: epsilon_article
issue_slug: "so-09"
slug: "23-cac-van-de-co-dien-va-hien-dai"
section: "Các vấn đề cổ điển và hiện đại"
title: "Các vấn đề cổ điển và hiện đại"
author: "Trần Nam Dũng"
pages: "199–205"
year: 2016
lang: vi
permalink: /epsilon/so-09/cac-van-de-co-dien-va-hien-dai/
---

*Trần Nam Dũng — Đại học Khoa học Tự nhiên - ĐHQG TP.HCM*

## Lời giới thiệu

Chuyên mục này dành cho các vấn đề cổ điển và hiện đại được trình bày dưới dạng các bài toán xâu chuỗi. Đó có thể là chuỗi các bài để giải bài toán đẳng chu, chứng minh đẳng thức Euler kỳ diệu $$1 + \frac{1}{2^2} + \frac{1}{3^2} + \cdots = \frac{\pi^2}{6}$$, một chuỗi bài toán vận trù... Cách trình bày xuất phát từ những vấn đề đơn giản, dễ hiểu, những khái niệm mới sẽ được định nghĩa luôn trong bài để có thể đọc tương đối độc lập. Và mỗi một chuỗi bài sẽ nêu ra những vấn đề nhất định, có thể là giải quyết một bài toán kinh điển hay nêu ra những giả thuyết mới, những vấn đề mới. Lời giải và thảo luận về các bài toán sẽ được đăng ở số $$N + 3$$.

Trong số này, chúng tôi xin giới thiệu với bạn đọc hai đề thi chính thức và hai đề đề nghị dành cho học sinh phổ thông trong kỳ thi Olympic Toán học sinh viên và học sinh toàn quốc diễn ra từ ngày 11/4/2016 – 17/4/2016 tại thành phố Quy Nhơn, tỉnh Bình Định.

---

## Đề thi chính thức — Chủ đề: Đại số

Mục tiêu của bài thi này là tìm hiểu một số trường hợp riêng của định lý Markov: Nếu $$P(x)$$ là một đa thức với hệ số thực và có bậc không vượt quá $$n$$ thì

$$\max_{|x| \leqslant 1} |P'(x)| \leqslant n^2 \max_{|x| \leqslant 1} |P(x)|.$$

Chứng minh của định lý Markov vượt quá chương trình toán THPT. Ta sẽ tìm cách chứng minh những trường hợp riêng khi $$n \leqslant 3$$ của định lý và khảo sát một số bài toán xung quanh các trường hợp đó.

Trong các bài toán dưới đây, biến số $$x$$ chỉ nhận giá trị thực.

### A - Bất đẳng thức Markov cho đa thức bậc nhất

**Bài PT. 1.** Giả sử $$a, b$$ là hai số thực sao cho $$\lvert ax + b \rvert \leqslant 1$$ khi $$\lvert x \rvert \leqslant 1$$. Chứng minh rằng:

(i) $$\lvert a \rvert \leqslant 1$$.

(ii) $$\lvert bx + a \rvert \leqslant 1$$ khi $$\lvert x \rvert \leqslant 1$$.

### B - Bất đẳng thức Markov cho các đa thức bậc hai và bậc ba

**Bài PT. 2.** Giả sử $$a, b, c$$ là ba số thực sao cho các giá trị của đa thức $$ax^2 + bx + c$$ tại $$1, 0, -1$$ đều thuộc đoạn $$[-1, 1]$$.

(i) Chứng minh rằng $$\lvert 2ax + b \rvert \leqslant 4$$ khi $$\lvert x \rvert \leqslant 1$$.

(ii) Chứng minh rằng $$\lvert cx^2 + bx + a \rvert \leqslant 2$$ khi $$\lvert x \rvert \leqslant 1$$.

**Bài PT. 3.** Giả sử $$a, b, c, d$$ là bốn số thực sao cho các giá trị $$\alpha, \beta, \gamma$$ và $$\delta$$ của đa thức $$ax^3 + bx^2 + cx + d$$ tương ứng tại $$-1, -\frac{1}{2}, \frac{1}{2}, 1$$ đều thuộc đoạn $$[-1, 1]$$.

(i) Chứng minh rằng với mọi số thực $$A, B$$ ta có $$\lvert A + B \rvert + \lvert A - B \rvert = 2 \max\{\lvert A \rvert, \lvert B \rvert\}$$.

(ii) Bằng cách biểu diễn $$3ax^2 + 2bx + c$$ theo $$\alpha, \beta, \gamma, \delta$$ và $$x$$, hãy chứng minh bất đẳng thức $$\lvert 3ax^2 + 2bx + c \rvert \leqslant 9$$ khi $$\lvert x \rvert \leqslant 1$$.

(iii) Chứng minh rằng $$\lvert dx^3 + cx^2 + bx + a \rvert \leqslant 4$$ khi $$\lvert x \rvert \leqslant 1$$.

### C - Hai bất đẳng thức khác cho các tam thức

**Bài PT. 4.** Cho $$a, b, c$$ là ba số thực và $$n$$ là một số nguyên dương. Giả sử rằng đa thức $$f(x) = ax^{2n} + bx + c$$ có các giá trị tại $$1, 0, -1$$ đều thuộc đoạn $$[-1, 1]$$. Chứng minh

(i) $$\lvert f(x) \rvert \leqslant \frac{2n - 1}{\sqrt[2n - 1]{4^n n^{2n}}}$$ khi $$\lvert x \rvert \leqslant 1$$.

(ii) Với mỗi $$1 \leqslant M < \infty$$ ta có $$\lvert f(x) \rvert \leqslant 2M^{2n} - 1$$ khi $$1 \leqslant \lvert x \rvert \leqslant M$$.

---

## Đề thi chính thức — Chủ đề: Số học

Thí sinh được sử dụng kết quả của các câu trước trong chứng minh của câu sau.

Sự phân bố của số nguyên tố trong tập hợp số tự nhiên, cách xây dựng các số nguyên tố là những bài toán được quan tâm từ rất lâu trong Số học. Dưới đây chúng ta sẽ tìm cách chứng minh trường hợp đặc biệt của một trong những kết quả đẹp nhất của Số học: Định lý Dirichlet về sự tồn tại vô hạn số nguyên tố trong một cấp số cộng mà số hạng đầu tiên và công sai nguyên tố cùng nhau.

### A - Khái niệm cấp

**Bài PT. 5.** Cho $$a, n$$ là các số nguyên nguyên tố cùng nhau với $$n \geqslant 2$$. Chứng minh rằng tồn tại một số nguyên dương $$c$$ nhỏ nhất với tính chất $$a^c \equiv 1 \pmod n$$.

Số nguyên $$c$$ được gọi là cấp của $$a$$ modulo $$n$$ và được kí hiệu là $$\operatorname{ord}_n(a)$$.

**Bài PT. 6.** Chứng minh rằng với mọi số nguyên dương $$k$$, $$a^k \equiv 1 \pmod n$$ khi và chỉ khi $$\operatorname{ord}_n(a) \mid k$$.

**Bài PT. 7.** Chứng minh rằng $$\operatorname{ord}_n(a) \mid \varphi(n)$$, trong đó $$\varphi$$ kí hiệu hàm số phi của Euler, định nghĩa bởi công thức: $$\varphi(1) = 1$$ và với $$n > 1$$,

$$\varphi(n) = \prod_{p \text{ là ước nguyên tố của } n} \left(1 - \frac{1}{p}\right).$$

(Nhắc lại rằng kí hiệu $$x \mid y$$ nghĩa là $$x$$ là một ước của $$y$$).

### B - Sự tồn tại số nguyên tố trong một số cấp số cộng

**Bài PT. 8.** Chứng minh rằng tồn tại vô hạn số nguyên tố có dạng $$4k + 3$$.

**Bài PT. 9.** (i) Chứng minh rằng ước nguyên tố lẻ của một số có dạng $$n^2 + 1$$ luôn đồng dư với $$1$$ modulo $$4$$.

(ii) Chứng minh rằng tồn tại vô hạn số nguyên tố có dạng $$4k + 1$$.

**Bài PT. 10.** (i) Chứng minh rằng ước nguyên tố khác $$3$$ của số tự nhiên có dạng $$n^2 - n + 1$$ phải đồng dư với $$1$$ modulo $$6$$.

(ii) Chứng minh rằng tồn tại vô hạn số nguyên tố có dạng $$6k + 1$$.

### C - Sự tồn tại số nguyên tố trong cấp số cộng có dạng $$nk + 1$$

Trong các bài tập sau đây, ta cố định một số nguyên $$k \geqslant 3$$.

Với $$a$$ là một số nguyên khác $$0$$ và $$p$$ là một số nguyên tố, ta dùng kí hiệu $$v_p(a)$$ để chỉ số mũ đúng của $$p$$ trong phân tích của $$a$$ ra thừa số nguyên tố, nói cách khác $$p^{v_p(a)} \mid a$$ nhưng $$p^{v_p(a)+1} \nmid a$$.

**Bài PT. 11.** Giả sử $$p$$ là một ước nguyên tố của $$k^k - 1$$. Ký hiệu $$c$$ là cấp của $$k$$ modulo $$p$$. Chứng minh rằng $$v_p(k^c - 1) = v_p(k^k - 1)$$.

Ta nhắc lại rằng một số nguyên dương được gọi là không có ước chính phương nếu trong phân tích ra thừa số nguyên tố của nó, mỗi số nguyên tố đều xuất hiện với số mũ $$\leqslant 1$$. Như vậy, các số nguyên dương không có ước chính phương đầu tiên là $$1, 2, 3, 5, 6, 7, 10, 11, 13, 14, 15, 17, \ldots$$

**Bài PT. 12.** Kí hiệu $$D$$ là tập tất cả các ước nguyên dương $$d$$ của $$k$$ sao cho $$d < k$$ mà $$\frac{k}{d}$$ là một số nguyên không có ước chính phương. Kí hiệu $$D_1 = \{d \in D \mid \text{số ước nguyên tố của } \frac{k}{d} \text{ là lẻ}\}$$, $$D_2 = \{d \in D \mid \text{số ước nguyên tố của } \frac{k}{d} \text{ là chẵn}\}$$. Đặt

$$A = \prod_{d \in D_1} (k^d - 1), \quad B = \prod_{d \in D_2} (k^d - 1).$$

Chứng minh rằng với mọi số nguyên tố $$p$$ mà $$p \mid k^k - 1$$ nhưng $$p \not\equiv 1 \pmod k$$ thì ta có

$$v_p(A) = v_p(B) + v_p(k^k - 1).$$

(Ta qui ước $$A = 1$$ nếu $$D_1 = \varnothing$$ và tương tự $$B = 1$$ nếu $$D_2 = \varnothing$$).

**Bài PT. 13.** Chứng minh rằng $$k^k - 1$$ có một ước nguyên tố dạng $$nk + 1$$.

**Bài PT. 14.** Chứng minh rằng tồn tại vô hạn số nguyên tố có dạng $$nk + 1$$.

---

## Đề thi đề nghị — Chủ đề: Đại số

Trong các phương pháp giải toán bất đẳng thức và cực trị, phương pháp hàm số là một phương pháp hiệu quả và có tầm áp dụng rộng. Có thể kể đến việc sử dụng tính đơn điệu của hàm số, khảo sát hàm số, bất đẳng thức Jensen, bất đẳng thức Karamata, phương pháp tiếp tuyến... Thậm chí phương pháp dồn biến, một phương pháp có vẻ ngoài thuần đại số cũng mang hơi hướng của phương pháp hàm số.

Qua việc giải loạt bài toán dưới đây, chúng ta sẽ hiểu sâu hơn về tầm áp dụng của các phương pháp hàm số, cũng như rèn luyện khả năng áp dụng đồng thời nhiều phương pháp để xử lý những tình huống phức tạp. Mục tiêu cuối cùng của chúng ta là giải quyết bài toán sau:

Với $$n$$ là số nguyên dương cho trước và $$x_1, x_2, \ldots, x_n$$ là các số thực không âm thỏa mãn điều kiện $$x_1 + x_2 + \cdots + x_n = 1$$. Tìm giá trị lớn nhất của biểu thức

$$P = \frac{3x_1 + 1}{5x_1^2 - 2x_1 + 1} + \frac{3x_2 + 1}{5x_2^2 - 2x_2 + 1} + \cdots + \frac{3x_n + 1}{5x_n^2 - 2x_n + 1}.$$

Trong lời giải bài toán này, chúng ta sẽ sử dụng các tính chất cơ bản sau đây của hàm số lồi và hàm số lõm.

Xét hàm số $$f(x)$$ có đạo hàm bậc $$2$$ trên đoạn $$[a, b]$$.

- Nếu $$f''(x) \leqslant 0$$ trên $$[a, b]$$ thì với mọi $$x_1, x_2, \ldots, x_n$$ thuộc $$[a, b]$$ ta có

$$f(x_1) + f(x_2) + \cdots + f(x_n) \leqslant n f\left(\frac{x_1 + x_2 + \cdots + x_n}{n}\right). \quad (\text{Bất đẳng thức Jensen})$$

- Nếu $$f''(x) \geqslant 0$$ trên $$[a, b]$$ thì với $$x, y, z, t$$ thuộc $$[a, b]$$ mà $$x \leqslant y \leqslant z \leqslant t$$ và $$x + t = y + z$$ thì $$f(y) + f(z) \leqslant f(x) + f(t)$$.

1) Hãy giải bài toán khi $$n = 2$$.

2) Đặt $$f(x) = \frac{3x + 1}{5x^2 - 2x + 1}$$, hãy tính $$f'(x)$$. Chứng minh rằng với $$3 \leqslant n \leqslant 9$$ thì ta có bất đẳng thức

$$f(x) \leqslant f'\left(\frac{1}{n}\right)\left(x - \frac{1}{n}\right) + f\left(\frac{1}{n}\right),$$

với mọi $$x \in [0, 1]$$. Từ đó suy ra lời giải bài toán trong trường hợp $$3 \leqslant n \leqslant 9$$.

3) Xét $$n = 10$$, hãy tìm một hằng số $$x^* > 0$$ sao cho bất đẳng thức

$$f(x) \leqslant f'\left(\frac{1}{10}\right)\left(x - \frac{1}{10}\right) + f\left(\frac{1}{10}\right),$$

đúng với mọi $$x \in [x^*, 1]$$ ($$x^*$$ không nhất thiết phải là số nhỏ nhất thỏa mãn điều kiện này). Từ đó giải bài toán trong hai trường hợp sau

- $$\min\{x_1, x_2, \ldots, x_{10}\} \geqslant x^*$$.
- $$\min\{x_1, x_2, \ldots, x_{10}\} < x^*$$.

4) Tính $$f''(x)$$, chứng minh rằng phương trình $$f''(x) = 0$$ có $$2$$ nghiệm $$\alpha, \beta$$ thuộc $$[0, 1]$$ với

$$\frac{1}{15} < \alpha < \frac{1}{2} < \beta < 1.$$

5) Hãy sử dụng 4) và các tính chất của hàm lồi, lõm ở phần dẫn nhập, giải bài toán trong trường hợp $$n > 10$$.

---

## Đề thi đề nghị — Chủ đề: Hình học

Hình học tam giác luôn hấp dẫn và kỳ bí. Các nhà toán học từ thời cổ đại cho đến tận ngày nay vẫn không ngừng phát hiện ra những tính chất tuyệt đẹp liên quan đến tam giác. Nhà toán học vĩ đại Leonhard Euler là người đã đóng góp nhiều kết quả đẹp về tam giác như công thức Euler $$IO^2 = R^2 - 2Rr$$, định lý Euler về tam giác Pedal, đường thẳng Euler, đường tròn Euler, ...

Trong bài toán này, chúng ta sẽ đề cập tới một kết quả ít nổi tiếng hơn và cũng khó hơn, đó là định lý Feuerbach về 5 đường tròn.

Chúng ta đều biết rằng trong một tam giác bất kỳ, có $$4$$ đường tròn tiếp xúc đồng thời với các đường thẳng chứa $$3$$ cạnh của tam giác là đường tròn nội tiếp và $$3$$ đường tròn bàng tiếp. Chúng ta cũng biết rằng trong một tam giác, chân $$3$$ đường cao, trung điểm $$3$$ cạnh và trung điểm các đoạn nối trực tâm $$H$$ với các đỉnh cùng nằm trên một đường tròn, gọi là đường tròn 9 điểm Euler. Chúng ta cũng biết rằng tâm đường tròn Euler $$E$$ là trung điểm của đoạn $$OH$$ với $$O$$ là tâm đường tròn ngoại tiếp tam giác $$ABC$$ và bán kính đường tròn Euler bằng một nửa bán kính đường tròn ngoại tiếp. Nhưng kết quả tuyệt đẹp sau thì chúng ta ít biết hơn, và nếu biết cũng ít ai biết cách chứng minh.

**Định lý Feuerbach:** Đường tròn 9 điểm Euler tiếp xúc với đường tròn nội tiếp và các đường tròn bàng tiếp của tam giác.

Mục tiêu của loạt bài toán này là chứng minh định lý trên. Có nhiều cách khác nhau để chứng minh định lý này. Ở đây chúng ta sẽ sử dụng phép nghịch đảo.

Nhắc lại, phép nghịch đảo tâm $$A$$ bán kính $$k$$ là phép biến hình biến điểm $$M$$ thành điểm $$M'$$ trên tia $$AM$$ thỏa mãn điều kiện $$AM \cdot AM' = k^2$$. Ta ký hiệu phép nghịch đảo này là $$\operatorname{Inv}(A, k^2)$$.

Phép nghịch đảo tâm $$A$$ bán kính $$k$$ có các tính chất cơ bản sau:

- Nếu $$A$$ thuộc đường tròn $$C(O; r)$$ tâm $$O$$ bán kính $$r$$ thì phép nghịch đảo (tâm $$A$$ bán kính $$k$$) biến $$C(O; r)$$ thành đường thẳng $$l$$ vuông góc với $$OA$$.
- Nếu $$l$$ là một đường thẳng không qua $$A$$ thì ảnh của $$l$$ qua phép nghịch đảo là một đường tròn mà đường thẳng $$l$$ vuông góc với đường thẳng nối $$A$$ với tâm đường tròn đó.
- Nếu $$A$$ không nằm trên $$C(O; r)$$ thì ảnh của $$C(O; r)$$ qua phép nghịch đảo là đường tròn $$C'(O'; r')$$ với

$$r' = r \frac{k^2}{\lvert AO^2 - r^2 \rvert}.$$

- Nếu $$M', N'$$ tương ứng là ảnh của $$M$$ và $$N$$ qua phép nghịch đảo tâm $$A$$ bán kính $$k$$ thì

$$M'N' = MN \cdot \frac{k^2}{AM \cdot AN}.$$

- Cho $$A$$ là một điểm không nằm trên đường tròn $$C(O; r)$$. Gọi $$PC(A)$$ là phương tích của điểm $$A$$ đối với đường tròn $$C$$. Khi đó phép nghịch đảo tâm $$A$$ bán kính $$k$$ với $$k^2 = PC(A)$$ sẽ biến $$C(O; r)$$ thành chính nó.

1) Cho tam giác $$ABC$$. Xét $$\operatorname{Inv}$$ là phép nghịch đảo tâm $$A$$ bán kính $$k$$ như một ánh xạ từ $$\mathbb{R}^2 \setminus \{A\}$$ vào $$\mathbb{R}^2 \setminus \{A\}$$. Chứng minh rằng nếu $$C(O; R)$$ là đường tròn ngoại tiếp tam giác $$ABC$$ thì $$\operatorname{Inv}(C(O; R))$$ là đường thẳng $$l$$ đối song song đường thẳng $$BC$$ đối với góc $$\angle BAC$$ (tức là $$l$$ và $$BC$$ tạo với phân giác của góc $$\angle BAC$$ những góc đồng vị bù nhau).

2) Cho tam giác $$ABC$$. Đường tròn nội tiếp tam giác $$ABC$$ tâm $$I$$ bán kính $$r$$ tiếp xúc với các cạnh $$BC, CA, AB$$ tại $$P, Q, R$$ tương ứng. Đặt $$p = \frac{a + b + c}{2}$$ là nửa chu vi của tam giác:

a) Chứng minh rằng $$CP = CQ = p - c$$, $$BP = BR = p - b$$, $$AR = AQ = p - a$$.

b) Giả sử đường tròn bàng tiếp góc $$A$$ tâm $$I_a$$ bán kính $$r_a$$ tiếp xúc với cạnh $$BC$$ và các cạnh $$CA, AB$$ nối dài ở $$P_a, Q_a, R_a$$. Chứng minh rằng $$BP_a = p - c$$ và $$CP_a = p - b$$.

c) Gọi $$A_3$$ là chân đường phân giác trong của góc $$A$$. Chứng minh rằng

$$BA_3 = \frac{ac}{b + c}, \quad CA_3 = \frac{ab}{b + c}.$$

d) Gọi $$A_1$$ là trung điểm cạnh $$BC$$ và $$A_2$$ là chân đường cao hạ từ $$A$$ xuống $$BC$$. Chứng minh

$$A_1 A_2 = \frac{\lvert b^2 - c^2 \rvert}{2a}.$$

3) Cho $$C(O; r)$$ là đường tròn tâm $$O$$ bán kính $$r$$ và $$A$$ là một điểm không thuộc $$C$$. Xét phép nghịch đảo tâm $$A$$ bán kính $$k$$ với $$k^2 = PC(A)$$ là phương tích của điểm $$A$$ đối với đường tròn $$C(O; r)$$. Khi đó đường tròn $$C(O; r)$$ bất biến đối với phép nghịch đảo $$\operatorname{Inv}(A; PC(A))$$.

4) Trong tam giác $$ABC$$ gọi $$A_1, A_2, A_3$$ lần lượt là trung điểm cạnh $$BC$$, chân đường cao hạ từ đỉnh $$A$$ và chân đường phân giác trong góc $$A$$, $$P$$ là tiếp điểm của đường tròn nội tiếp với $$BC$$. Chứng minh rằng $$A_1 P^2 = A_1 A_2 \cdot A_1 A_3$$.

5) Xét tam giác $$ABC$$ với các điểm $$A_1, A_2, A_3, P, P_a$$ được ký hiệu như trên. Xét phép nghịch đảo tâm $$A_1$$ bán kính $$k$$ với $$k^2 = A_1 P^2$$, được ký hiệu là $$\operatorname{Inv}$$.

a) Chứng minh rằng $$C(I; r)$$ và $$C(I_a; r_a)$$ đều bất biến đối với $$\operatorname{Inv}$$.

b) Giả sử $$C_9$$ là đường tròn 9 điểm Euler và $$d$$ là ảnh của $$C_9$$ qua phép nghịch đảo $$\operatorname{Inv}$$, $$d = \operatorname{Inv}(C_9)$$, chứng minh rằng $$d$$ đối song song đường thẳng $$BC$$ đối với góc $$\angle BAC$$.

c) Chứng minh rằng $$d$$ đi qua $$A_3$$.

d) Gọi $$B'C'$$ là tiếp tuyến chung thứ hai của hai đường tròn $$C(I; r)$$ và $$C(I_a; r_a)$$ với $$B'$$ thuộc $$AB$$, $$C'$$ thuộc $$AC$$ (tiếp tuyến chung thứ nhất chính là $$BC$$). Chứng minh rằng $$B'C'$$ đối song song $$BC$$ đối với góc $$\angle BAC$$, suy ra $$d = B'C'$$ và từ đó suy ra $$C_9$$ tiếp xúc với $$C(I; r)$$ và $$C(I_a; r_a)$$.
