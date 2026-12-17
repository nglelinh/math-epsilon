---
layout: epsilon_article
issue_slug: "so-10"
slug: "15-dinh-ly-cauchy-davenport-va-ung-dung"
section: "Toán sơ cấp"
title: "Định lý Cauchy-Davenport và ứng dụng"
author: "Trần Minh Hiền"
pages: "135–155"
year: 2016
lang: vi
permalink: /epsilon/so-10/dinh-ly-cauchy-davenport-va-ung-dung/
---

**Tác giả:** Trần Minh Hiền (Trường THPT chuyên Quang Trung, Bình Phước)

## Giới thiệu

Nội dung của chuyên đề này trình bày một số cách chứng minh định lý Cauchy - Davenport và nêu một số ứng dụng của nó. Để có được sự so sánh sự khác nhau giữa các kết quả trên $$\mathbb{Z}$$ và trên $$\mathbb{Z}_p$$ (tập các số dư theo modulo $$p$$, $$p$$ nguyên tố), trong phần 1 trình bày một số kết quả khá quen thuộc của các tập tổng trên $$\mathbb{Z}$$. Bạn đọc quan tâm đến các kết quả sâu hơn về nội dung này có thể tham khảo tài liệu [3]. Về các kết quả hay trên $$\mathbb{Z}_p$$ bạn đọc có thể tham khảo các kết quả trong [1], [2]. Trong toàn bộ chuyên đề này, thống nhất ký hiệu:

$$A + B = \{a + b \mid a \in A, b \in B\}, \qquad c \cdot A = \{c \cdot a \mid a \in A\}.$$

Lời giải của một số bài tập có thể tương đối dài, nhưng trong đó chứa nhiều giải thích quan trọng để bạn đọc hiểu rõ hơn về ý tưởng.

---

## 1. Một số đánh giá tập tổng trên $$\mathbb{Z}$$

**Định lý 1.** Cho $$A$$ là một tập gồm $$k$$ số nguyên. Khi đó $$\lvert 2A \rvert \geqslant 2k - 1$$. Nếu $$A$$ là một tập gồm $$k$$ số nguyên và nếu $$\lvert 2A \rvert = 2k - 1$$ thì $$A$$ phải là một cấp số cộng.

*Lời giải.* Đặt $$A = \{a_0, a_1, \dots, a_{k-1}\}$$ với $$a_0 < a_1 < a_2 < \dots < a_{k-1}$$. Khi đó tập $$2A$$ sẽ chứa $$k$$ số nguyên $$2a_i$$, với $$i = 0, 1, 2, \dots, k-1$$ và $$k-1$$ số nguyên $$a_{i-1} + a_i$$, với $$i = 1, 2, \dots, k-1$$. Do:

$$2a_{i-1} < a_{i-1} + a_i < 2a_i, \qquad \forall i = 1, 2, \dots, k-1$$

Từ đây suy ra $$\lvert 2A \rvert \geqslant 2k - 1$$.

Nếu $$\lvert 2A \rvert = 2k - 1$$, khi đó mọi phần tử của $$2A$$ hoặc có dạng $$2a_i$$ hoặc $$a_{i-1} + a_i$$. Do:

$$a_{i-1} + a_i < a_{i-1} + a_{i+1} < a_i + a_{i+1}, \qquad a_{i-1} + a_i < 2a_i < a_i + a_{i+1}, \qquad \forall i = 1, 2, \dots, k-1$$

nên suy ra:

$$2a_i = a_{i-1} + a_{i+1} \Rightarrow a_i - a_{i-1} = a_{i+1} - a_i, \qquad \forall i = 1, 2, \dots, k-1$$

Điều này chứng tỏ $$A$$ là một cấp số cộng. Định lý được chứng minh.

Tổng quát hơn, ta có đánh giá sau đây.

**Định lý 2.** Cho $$n \geqslant 2$$ và $$A_1, A_2, \dots, A_n$$ là các tập hợp hữu hạn số nguyên. Khi đó:

$$\lvert A_1 \rvert + \lvert A_2 \rvert + \dots + \lvert A_n \rvert - (n - 1) \leqslant \lvert A_1 + A_2 + \dots + A_n \rvert \leqslant \lvert A_1 \rvert \cdot \lvert A_2 \rvert \cdots \lvert A_n \rvert.$$

*Lời giải.* Bất đẳng thức $$\lvert A_1 + A_2 + \dots + A_n \rvert \leqslant \lvert A_1 \rvert \cdot \lvert A_2 \rvert \cdots \lvert A_n \rvert$$ là hiển nhiên, do số biểu diễn dạng $$a_1 + a_2 + \dots + a_n$$ ($$a_i \in A_i$$) là $$\lvert A_1 \rvert \cdot \lvert A_2 \rvert \cdots \lvert A_n \rvert$$.

Ta chứng minh bất đẳng thức còn lại bằng quy nạp. Với $$n = 2$$, đặt:

$$A_1 = \{a_0, a_1, \dots, a_{k-1}\}, \qquad A_2 = \{b_0, \dots, b_{l-1}\}$$

với $$a_0 < a_1 < \dots < a_{k-1}$$; $$b_0 < b_1 < \dots < b_{l-1}$$. Giả sử $$\lvert A_1 \rvert = k \leqslant l = \lvert A_2 \rvert$$. Khi đó tập $$A_1 + A_2$$ chứa $$(2k - 1) + (l - k)$$ các phần tử phân biệt sau:

$$a_0 + b_0 < a_0 + b_1 < a_1 + b_1 < a_1 + b_2 < \dots < a_i + b_i < a_i + b_{i+1} < a_{i+1} + b_{i+1} < \dots < a_{k-1} + b_{k-1} < a_{k-1} + b_k < a_{k-1} + b_{k+1} < \dots < a_{k-1} + b_{l-1}.$$

Do đó:

$$\lvert A_1 + A_2 \rvert \geqslant (2k - 1) + (l - k) = \lvert A_1 \rvert + \lvert A_2 \rvert - 1.$$

Vậy $$n = 2$$ định lý đúng. Giả sử kết luận đúng cho mọi $$\leqslant n - 1$$ tập hữu hạn các số nguyên. Khi đó với $$n$$ tập thì:

$$\begin{aligned}
\lvert A_1 + A_2 + \dots + A_n \rvert &= \lvert (A_1 + A_2 + \dots + A_{n-1}) + A_n \rvert \\
&\geqslant \lvert A_1 + A_2 + \dots + A_{n-1} \rvert + \lvert A_n \rvert - 1 \\
&\geqslant \lvert A_1 \rvert + \lvert A_2 \rvert + \dots + \lvert A_{n-1} \rvert - (n - 2) + \lvert A_n \rvert - 1 \\
&= \lvert A_1 \rvert + \lvert A_2 \rvert + \dots + \lvert A_n \rvert - (n - 1).
\end{aligned}$$

Chứng tỏ kết luận đúng với $$n$$. Theo phương pháp quy nạp thì bài toán đúng cho với mọi $$n$$ tập hữu hạn các số nguyên.

**Bổ đề 1.** Cho $$A, B$$ là hai tập hợp hữu hạn các số nguyên và $$\lvert A \rvert = \lvert B \rvert = k$$. Nếu $$\lvert A + B \rvert = \lvert A \rvert + \lvert B \rvert - 1$$ thì $$A$$ và $$B$$ là hai cấp số cộng có cùng công sai.

*Lời giải.* Đặt $$A = \{a_0, a_1, a_2, \dots, a_{k-1}\}$$ và $$B = \{b_0, b_1, b_2, \dots, b_{k-1}\}$$ với $$a_0 < a_1 < \dots < a_{k-1}$$, $$b_0 < b_1 < \dots < b_{k-1}$$. Khi đó $$A + B$$ chứa một dãy gồm $$2k - 1$$ số nguyên tăng dần sau:

$$a_0 + b_0 < a_0 + b_1 < a_1 + b_1 < a_1 + b_2 < \dots < a_{i-1} + b_i < a_i + b_i < a_i + b_{i+1} < a_{i+1} + b_{i+1} < \dots < a_{k-1} + b_{k-1}.$$

Do $$\lvert A + B \rvert = 2k - 1$$, suy ra dãy số nguyên trên chứa toàn bộ các phần tử của tập $$A + B$$. Do:

$$a_{i-1} + b_i < a_i + b_i < a_i + b_{i+1} \quad \text{và} \quad a_{i-1} + b_i < a_{i-1} + b_{i+1} < a_i + b_{i+1}$$

dẫn đến:

$$a_{i-1} + b_{i+1} = a_i + b_i \Rightarrow a_i - a_{i-1} = b_{i+1} - b_i, \qquad \forall i = 1, 2, \dots, k-2 \quad (1).$$

Tương tự, bất đẳng thức:

$$a_{i-1} + b_{i-1} < a_{i-1} + b_i < a_i + b_i \quad \text{và} \quad a_{i-1} + b_{i-1} < a_i + b_{i-1} < a_i + b_i$$

dẫn đến:

$$a_{i-1} + b_i = a_i + b_{i-1} \Rightarrow a_i - a_{i-1} = b_i - b_{i-1}, \qquad \forall i = 1, 2, \dots, k-1 \quad (2).$$

Từ (1) và (2), đặt $$q = a_1 - a_0$$ thì:

$$a_i - a_{i-1} = b_i - b_{i-1} = q, \qquad \forall i = 1, 2, \dots, k-1.$$

Chứng tỏ $$A, B$$ là hai cấp số cộng có cùng công sai $$q$$.

Tổng quát hơn ta có kết quả sau. Bạn đọc quan tâm chứng minh của nó tham khảo bổ đề 1.3, trang 10, tài liệu tham khảo [3].

**Định lý 3.** Cho $$A, B$$ là hai tập hữu hạn các số nguyên, với $$\lvert A \rvert = k \geqslant 2, \lvert B \rvert = l \geqslant 2$$. Nếu $$\lvert A + B \rvert = k + l - 1$$ thì $$A, B$$ là hai cấp số cộng có cùng công sai.

---

## 2. Định lý Cauchy - Davenport

Trong phần này, nếu không chú thích gì thêm thì tất cả các tập hợp được lấy là các tập con trong trường $$\mathbb{Z}_p$$, tập chứa hệ thặng dư đầy đủ modulo $$p$$.

**Định lý 4 (Định lý Cauchy - Davenport).** Cho $$p$$ là số nguyên tố và $$A, B$$ là hai tập con của $$\mathbb{Z}_p$$. Khi đó:

$$\lvert A + B \rvert \geqslant \min\{p, \lvert A \rvert + \lvert B \rvert - 1\}.$$

### 2.1. Chứng minh thông qua phép biến đổi Davenport

Cho $$B$$ là tập con của $$\mathbb{Z}_p$$, $$0 \in B$$, $$\lvert B \rvert \geqslant 2$$ và $$A + B \neq \mathbb{Z}_p$$. Khi đó ta có một số nhận xét sau:

- $$A + B$$ là tập con thực sự của $$A + 2B$$. Thật vậy, với $$x \in A + B$$, khi đó:

  $$x = a + b \quad (a \in A, b \in B) \Rightarrow x = \underbrace{a}_{\in A} + \underbrace{b}_{\in B} + \underbrace{0}_{\in B} \in A + 2B.$$

  Vậy $$A + B \subseteq A + 2B$$. Mặt khác nếu $$A + B = A + 2B$$ thì ta sẽ có $$A + 2B = A + 3B$$. Thật vậy:
  - $$x \in A + 2B$$ thì $$x = a + b_1 + b_2$$ ($$a \in A; b_1, b_2 \in B$$) nên:

    $$x = \underbrace{a}_{\in A} + \underbrace{b_1}_{\in B} + \underbrace{b_2}_{\in B} + \underbrace{0}_{\in B} \in A + 3B.$$

    Do đó $$x \in A + 3B$$ nên $$A + 2B \subset A + 3B$$.
  - $$x \in A + 3B$$ thì $$x = a + b_1 + b_2 + b_3$$ ($$a \in A; b_1, b_2, b_3 \in B$$). Do $$a + b_1 + b_2 \in A + 2B$$ mà $$A + 2B = A + B$$ nên xảy ra:

    $$a + b_1 + b_2 = a' + b' \quad (a' \in A, b' \in B).$$

    Khi đó $$x = a + b_1 + b_2 + b_3 = \underbrace{a'}_{\in A} + \underbrace{b'}_{\in B} + \underbrace{b_3}_{\in B} \in A + 2B$$. Do đó $$A + 3B \subset A + 2B$$.

  Và hoàn toàn tương tự ta có $$A + B = A + 2B = A + 3B = \dots$$. Nhưng khi đó với $$a \in A$$ và $$0 \neq b \in B$$ ($$b$$ tồn tại do $$\lvert B \rvert \geqslant 2$$) thì $$a + nb \in A + B, \forall n = 0, 1, 2, \dots$$. Điều này phải xảy ra $$A + B = \mathbb{Z}_p$$, trái với giả thiết.

- Đặt $$X = (A + 2B) \setminus (A + B)$$, khi đó $$X \neq \emptyset$$. Đặt:

  $$B_x^* = \{b \in B \mid x - b \in A + B\}, \qquad B_x = B \setminus B_x^*.$$

  Khi đó tập $$B_x$$ được gọi là biến đổi Davenport của tập $$B$$.
  - Khi đó $$0 \notin B_x^* \neq \emptyset$$. Thật vậy, nếu $$0 \in B_x^*$$ thì $$x - 0 \in A + B$$ hay $$x \in A + B$$, mâu thuẫn do $$x \in X$$. Ngoài ra $$B_x^* \neq \emptyset$$ vì với $$x \in X$$, khi đó:

    $$x = \underbrace{a}_{\in A} + \underbrace{b_1}_{\in B} + \underbrace{b_2}_{\in B},$$

    do đó:

    $$x - b_1 = a + b_2 \in A + B \Rightarrow b_1 \in B_x^*.$$

  - Ta có $$0 \in B_x \subset B$$, và $$(A + B_x) \cup (x - B_x^*) \subset A + B \quad (1)$$ (tính chất này hiển nhiên do định nghĩa của hai tập $$B_x, B_x^*$$). Ngoài ra ta có $$(A + B_x) \cap (x - B_x^*) = \emptyset \quad (2)$$. Thật vậy, giả sử có:

    $$\underbrace{a}_{\in A} + \underbrace{b_x}_{\in B_x} = x - \underbrace{b_x^*}_{\in B_x^* \subset B} \Rightarrow x - b_x = \underbrace{a}_{\in A} + \underbrace{b_x^*}_{\in B} \in A + B.$$

    Do đó $$x - b_x \in A + B \Rightarrow b_x \in B_x^*$$ (theo định nghĩa của $$B_x^*$$), mâu thuẫn với $$b_x \in B_x$$.
  - Từ (1) và (2) ta có:

    $$\lvert A + B \rvert \geqslant \lvert A + B_x \rvert + \lvert x - B_x^* \rvert.$$

    Vì $$\lvert x - B_x^* \rvert = \lvert B_x^* \rvert = \lvert B \rvert - \lvert B_x \rvert$$ nên ta được:

    $$\lvert A + B \rvert \geqslant \lvert A + B_x \rvert + \lvert B \rvert - \lvert B_x \rvert \quad (*).$$

**Chứng minh định lý 4.** Giả sử định lý không đúng, khi đó tồn tại hai tập con $$A, B$$ của $$\mathbb{Z}_p$$ mà $$A + B \neq \mathbb{Z}_p \quad (3)$$ và:

$$\lvert A + B \rvert \leqslant \lvert A \rvert + \lvert B \rvert - 2 \quad (4).$$

Kết quả (3) và (4) sẽ không thay đổi nếu thay $$B$$ bởi $$-b + B$$ (với $$b \in B$$ tùy ý). Thật vậy, (3) suy ra các phần tử của $$A + B$$ không lập thành một hệ thặng dư modulo $$p$$, khi đó các phần tử của tập $$A + (-b + B)$$ chẳng qua là các phần tử của tập $$A + B$$ tịnh tiến sang trái $$b$$ đơn vị nên cũng không thể lập thành một hệ thặng dư đầy đủ modulo $$p$$. Còn tính chất (4) hiển nhiên khi thay $$B$$ bởi $$-b + B$$ vì $$\lvert -b + B \rvert = \lvert B \rvert$$.

Do đó, ta có thể giả sử $$0 \in B$$. Trong tất cả các cặp $$A, B$$ thỏa mãn (3), (4) ta chọn cặp $$A, B$$ mà $$\lvert B \rvert$$ nhỏ nhất. Khi đó $$\lvert B \rvert \geqslant 2$$ (vì nếu $$\lvert B \rvert \leqslant 1$$, khi đó $$\lvert A + B \rvert = \lvert A \rvert$$, còn $$\lvert A \rvert + \lvert B \rvert - 2 \leqslant \lvert A \rvert - 1$$ thì (4) không xảy ra). Vậy ta đã có $$0 \in B, \lvert B \rvert \geqslant 2, A + B \neq \mathbb{Z}_p$$. Do đó tồn tại phép biến đổi Davenport $$B_x$$ của $$B$$ để $$(*)$$ xảy ra. Do $$1 \leqslant \lvert B_x \rvert < \lvert B \rvert$$ và $$B_x \subset B$$ nên $$A + B_x \subset A + B$$, suy ra $$\lvert A + B_x \rvert \leqslant \lvert A + B \rvert < p$$. Kết hợp $$(*)$$ và (4) ta có:

$$\lvert A + B_x \rvert \leqslant \lvert A + B \rvert - \lvert B \rvert + \lvert B_x \rvert \leqslant \lvert A \rvert + \lvert B_x \rvert - 2,$$

tức (4) lại đúng cho $$B_x$$, mà $$B_x \subset B$$, mâu thuẫn với tính nhỏ nhất của $$\lvert B \rvert$$. Vậy điều phản chứng là sai. Định lý được chứng minh hoàn toàn.

---

### 2.2. Chứng minh bằng đa thức nhiều biến

**Bổ đề 2.** Cho đa thức $$P(x_1, x_2, \dots, x_n)$$ là một đa thức $$n$$ biến hệ số thực với bậc của $$P$$ theo biến $$x_i$$ lớn nhất là $$t_i$$, $$1 \leqslant i \leqslant n$$. Gọi $$S_1, S_2, \dots, S_n$$ là các tập con của $$\mathbb{R}$$ và $$\lvert S_i \rvert = t_i + 1, \forall i = 1, 2, \dots, n$$. Nếu $$P(s_1, s_2, \dots, s_n) = 0$$ với mọi $$(s_1, s_2, \dots, s_n) \in S_1 \times S_2 \times \dots \times S_n$$ thì $$P \equiv 0$$.

*Lời giải.* Ta chứng minh bằng quy nạp theo $$n$$, số các biến của đa thức $$P$$. Với $$n = 1$$, $$P(x_1)$$ là đa thức một biến $$x_1$$, có bậc là $$t_1$$. Vì $$P(x_1) = 0$$ tại $$\lvert S_1 \rvert = t_1 + 1$$ điểm, nên theo tính chất của đa thức một biến thì $$P \equiv 0$$. Vậy bổ đề đúng cho $$n = 1$$. Giả sử bổ đề đúng cho mọi đa thức $$n-1$$ biến, $$n \geqslant 2$$. Xét đa thức $$P(x_1, x_2, \dots, x_n)$$ là đa thức $$n$$ biến. Ta viết đa thức này như là đa thức một biến $$x_n$$:

$$P_n(x_n) = P(x_1, x_2, \dots, x_n) = \sum_{i=0}^{t_n} Q_i(x_1, \dots, x_{n-1}) x_n^i.$$

Vì đa thức $$P_n$$ là đa thức một biến $$x_n$$, có bậc $$t_n$$ và bằng $$0$$ tại $$t_n + 1$$ điểm trong $$S_n$$. Do đó lại theo tính chất đa thức một biến ta được:

$$P_n \equiv 0 \Rightarrow Q_i(x_1, x_2, \dots, x_{n-1}) = 0, \qquad \forall i = 0, 1, \dots, t_n.$$

(Đến đây mới chứng tỏ được các đa thức $$n-1$$ biến $$Q_i$$ ($$i = 0, 1, \dots, t_n$$) bằng $$0$$ tại các điểm của $$S_1 \times S_2 \times \dots \times S_{n-1}$$. Tiếp theo phải chứng minh các đa thức này đồng nhất $$0$$.) Nhưng với mỗi $$i = 0, 1, \dots, t_n$$ thì:

$$Q_i(x_1, x_2, \dots, x_{n-1}) = 0, \qquad \forall (x_1, x_2, \dots, x_{n-1}) \in S_1 \times S_2 \times \dots \times S_{n-1}$$

nên theo giả thiết quy nạp thì $$Q_i \equiv 0, \forall i = 0, 1, \dots, t_n$$. Từ đó chứng tỏ $$P \equiv 0$$. Kết luận bài toán đúng với $$n$$. Theo phương pháp quy nạp, bổ đề đúng cho mọi đa thức $$n$$ biến.

**Định lý 5.** Cho đa thức $$P(x_1, x_2, \dots, x_n)$$ là một đa thức $$n$$ biến hệ số thực. Gọi $$S_1, S_2, \dots, S_n$$ là các tập con của $$\mathbb{R}$$. Định nghĩa đa thức:

$$Q_i(x_i) = \prod_{s \in S_i} (x_i - s).$$

Nếu $$P(s_1, s_2, \dots, s_n) = 0$$ với mọi $$(s_1, s_2, \dots, s_n) \in S_1 \times S_2 \times \dots \times S_n$$, thì tồn tại các đa thức $$R_1, \dots, R_n \in \mathbb{R}[x_1, \dots, x_n]$$ với $$\deg R_i \leqslant \deg P - \deg Q_i$$ sao cho:

$$P = R_1 Q_1 + R_2 Q_2 + \dots + R_n Q_n.$$

*Lời giải.* Đặt $$t_i = \lvert S_i \rvert - 1$$. Ta xét thuật toán sau đây: "Nếu có một đơn thức $$c x_1^{m_1} \cdots x_n^{m_n}$$ trong $$P$$ mà $$m_i > t_i$$, với một chỉ số $$i$$ nào đó, thì ta thay thế đại lượng $$x_i^{m_i}$$ bởi $$x_i^{m_i} - x_i^{m_i - (t_i + 1)} Q_i(x_i)$$".

- Do $$\deg Q_i = t_i + 1$$ và $$Q_i$$ là đa thức monic, khi đó đơn thức $$x_1^{m_1} \cdots x_n^{m_n}$$ sẽ được thay thế bởi một số đơn thức khác, nhưng tất cả các đơn thức đó đều có bậc nhỏ hơn $$m_1 + m_2 + \dots + m_n$$.
- Do đó, sau mỗi bước của thuật toán này, tổng các bậc của tất cả các đơn thức trong $$P$$ sẽ giảm thực sự. Nhưng do tổng ban đầu là hữu hạn, nên thuật toán này sẽ kết thúc sau một số hữu hạn lần thực hiện.

Gọi $$\overline{P}$$ là đa thức cuối cùng nhận được sau khi thực hiện thuật toán trên. Khi đó phép biến đổi:

$$c x_1^{m_1} \cdots x_i^{m_i} \cdots x_n^{m_n} \mapsto c x_1^{m_1} \cdots \left(x_i^{m_i} - x_i^{m_i - (t_i + 1)} Q_i(x_i)\right) \cdots x_n^{m_n}$$

tương ứng là một phép trừ của đa thức $$P$$ cho một đa thức có dạng $$R_i' \cdot Q_i$$, với:

$$R_i' = c x_1^{m_1} \cdots x_i^{m_i - (t_i + 1)} \cdots x_n^{m_n} \quad \text{và} \quad \deg R_i' = m_1 + \dots + m_n - (t_i + 1) \leqslant \deg P - \deg Q_i.$$

Do đó quá trình này thực hiện cho tất cả các đơn thức trong $$P$$, khi đó:

$$P = \overline{P} + R_1 \cdot Q_1 + \dots + R_n \cdot Q_n$$

(ở đây $$R_i$$ là tổng của các đa thức $$R_i'$$ ở trên; mỗi đơn thức trong $$P$$ có $$m_i > t_i$$ ta đều có một $$R_i'$$. Thực hiện thuật toán cho tất cả các đơn thức này, ta sẽ được các $$R_i'$$ khác nhau). Vì các $$R_i'$$ có bậc đều $$\leqslant \deg P - \deg Q_i$$ nên ta có:

$$\deg R_i \leqslant \deg P - \deg Q_i.$$

Vì $$\overline{P}$$ nhận được ở bước cuối cùng của thuật toán trên, nên mỗi biến $$x_i$$ trong $$\overline{P}$$ có lũy thừa cao nhất là $$t_i$$. Vì $$Q_i(x_i) = 0, \forall x_i \in S_i$$ nên suy ra:

$$\overline{P}(s_1, s_2, \dots, s_n) = P(s_1, s_2, \dots, s_n) = 0, \qquad \forall (s_1, s_2, \dots, s_n) \in S_1 \times S_2 \times \dots \times S_n.$$

Theo bổ đề 2 thì $$\overline{P} \equiv 0$$, do đó:

$$P = R_1 Q_1 + R_2 Q_2 + \dots + R_n Q_n.$$

**Định lý 6 (Combinatorial Nullstellensatz).** Cho đa thức $$P(x_1, \dots, x_n) \in \mathbb{R}[x_1, \dots, x_n]$$ có bậc $$\deg P = t_1 + \dots + t_n$$, với $$t_i$$ là các số nguyên không âm và hệ số của đơn thức $$x_1^{t_1} \cdots x_n^{t_n}$$ khác $$0$$. Nếu $$S_1, \dots, S_n$$ là các tập con của $$\mathbb{R}$$ thỏa $$\lvert S_i \rvert > t_i$$, khi đó tồn tại một bộ $$(s_1, \dots, s_n) \in S_1 \times S_2 \times \dots \times S_n$$ sao cho:

$$P(s_1, s_2, \dots, s_n) \neq 0.$$

*Lời giải.* Ta chỉ cần chứng minh kết luận bài toán trong trường hợp $$\lvert S_i \rvert = t_i + 1$$ (vì nếu $$\lvert S_i \rvert > t_i + 1$$ thì hiển nhiên kết luận bài toán đúng, nếu ta chứng minh được khẳng định với $$\lvert S_i \rvert = t_i + 1$$). Giả sử kết luận bài toán không đúng, tức là:

$$P(s_1, s_2, \dots, s_n) = 0, \qquad \forall (s_1, \dots, s_n) \in S_1 \times S_2 \times \dots \times S_n.$$

Khi đó, theo định lý 5 thì:

$$P = R_1 \cdot Q_1 + R_2 \cdot Q_2 + \dots + R_n \cdot Q_n$$

với $$\deg R_i \leqslant \deg P - \deg Q_i, \forall i = 1, 2, \dots, n$$. Theo giả thiết, hệ số của $$x_1^{t_1} \cdots x_n^{t_n}$$ ở vế phải khác $$0$$. Tuy nhiên, do $$\deg (R_i \cdot Q_i) \leqslant \deg P$$ và một đơn thức trong $$R_i \cdot Q_i$$ có bậc $$t_1 + \dots + t_n$$ khi và chỉ khi (theo cách xây dựng trong định lý 5), chúng ta lấy $$R_i$$ nhân với $$x_i^{t_i+1}$$ trong khai triển:

$$Q_i(x_i) = \prod_{s \in S_i} (x_i - s) = x_i^{t_i+1} + \underbrace{\dots}_{\text{các thừa số còn lại có bậc } \leqslant t_i}.$$

Từ đây suy ra mọi đơn thức trong $$R_1 \cdot Q_1 + \dots + R_n \cdot Q_n$$ mà có tổng bậc bằng $$t_1 + \dots + t_n$$ đều phải chia hết cho $$x_i^{t_i+1}$$, với một chỉ số $$i \in \{1, 2, \dots, n\}$$. Do đó đơn thức $$x_1^{t_1} \cdots x_n^{t_n}$$ nằm trong $$R_1 \cdot Q_1 + \dots + R_n \cdot Q_n$$ có tổng bậc bằng $$t_1 + \dots + t_n$$ cũng phải chia hết cho $$x_i^{t_i+1}$$. Điều này chỉ xảy ra được khi hệ số của $$x_1^{t_1} \cdots x_n^{t_n}$$ bằng $$0$$. Điều này trái với giả thiết. Vậy điều phản chứng là sai. Định lý được chứng minh.

*Chú ý:* Các định lý trên đúng cho đa thức trên trường $$\mathbb{R}$$, nó cũng vẫn đúng trên trường $$\mathbb{Z}_p$$.

Trước khi áp dụng định lý 6 để chứng minh định lý 4 ta sẽ thấy một ứng dụng đẹp của nó trong bài toán khá nổi tiếng sau: IMO 2007.

**Ví dụ 1 (IMO 2007).** Cho $$n$$ là một số nguyên dương. Đặt:

$$S = \{(x, y, z) \mid x, y, z \in \{0, 1, \dots, n\}, x + y + z > 0\}$$

là một tập chứa $$(n + 1)^3 - 1$$ điểm trong không gian ba chiều. Xác định số mặt phẳng ít nhất, sao cho hợp của chúng chứa $$S$$, nhưng không chứa điểm $$(0, 0, 0)$$.

*Lời giải.* Dễ dàng nhận thấy $$3n$$ mặt phẳng có phương trình $$x + y + z = i, \forall i = 1, 2, \dots, 3n$$ là đạt được yêu cầu bài toán. Ta chứng minh $$3n$$ chính là số mặt phẳng nhỏ nhất cần tìm. Giả sử ngược lại, tồn tại các mặt phẳng $$P_1, P_2, \dots, P_k$$ ($$k \leqslant 3n - 1$$) mà hợp của chúng phủ hết tập $$S$$ và không chứa điểm $$(0, 0, 0)$$. Mỗi mặt phẳng $$P_i$$ xác định bởi một phương trình:

$$a_i x + b_i y + c_i z + d_i = 0.$$

Nhận thấy $$d_i \neq 0$$ do $$(0, 0, 0) \notin P_i$$. Hợp của các mặt phẳng $$P_i$$ phủ hết các điểm của $$S$$ nếu và chỉ nếu:

$$P(x, y, z) = \prod_{i=1}^k (a_i x + b_i y + c_i z + d_i) = 0, \qquad \forall (x, y, z) \in S.$$

Vì $$(0, 0, 0) \notin P_i$$ nên $$P(0, 0, 0) \neq 0$$. Đặt $$S_1 = S_2 = S_3 = \{0, 1, 2, \dots, n\}$$. Khi đó:

$$S \cup \{(0, 0, 0)\} = S_1 \times S_2 \times S_3.$$

Xét đa thức:

$$Q(x, y, z) = P(x, y, z) - c \cdot \prod_{i=1}^n (x - i)(y - i)(z - i),$$

với $$c$$ là hằng số và bằng $$c = \frac{P(0, 0, 0)}{(-1)^{3n} (n!)^3}$$.

- Nhận thấy $$Q(x, y, z) = 0, \forall (x, y, z) \in S_1 \times S_2 \times S_3 \quad (*)$$.
- Lại do $$k < 3n$$ nên $$\deg Q = 3n$$. Hệ số của $$x^n y^n z^n$$ trong $$Q$$ là $$-c \neq 0$$. Theo định lý 6, tồn tại một điểm $$(x_0, y_0, z_0) \in S_1 \times S_2 \times S_3$$ để $$Q(x_0, y_0, z_0) \neq 0$$, mâu thuẫn với $$(*)$$.

Từ đó chứng tỏ điều phản chứng sai. Bài toán được chứng minh.

**Chứng minh định lý 4 bằng định lý 6.** Nếu $$\lvert A \rvert + \lvert B \rvert - 1 \geqslant p$$. Khi đó $$A + B = \mathbb{Z}_p$$. Thật vậy, do $$\lvert A \rvert + \lvert B \rvert > p$$ nên với mọi $$x \in \mathbb{Z}_p$$ thì tập $$A \cap (x - B) \neq \emptyset$$ (vì nếu $$A \cap (x - B) = \emptyset$$ thì $$A, x - B$$ đều là tập con của $$\mathbb{Z}_p$$ nên $$p \geqslant \lvert A \rvert + \lvert x - B \rvert = \lvert A \rvert + \lvert B \rvert > p$$, vô lý). Từ đó mọi phần tử $$x \in \mathbb{Z}_p$$ đều có thể viết dưới dạng $$x = a + b, a \in A, b \in B$$ hay $$x \in A + B$$. Chứng tỏ $$\mathbb{Z}_p \subset A + B$$, suy ra $$A + B = \mathbb{Z}_p$$, định lý đúng trong trường hợp này.

Nếu $$\lvert A \rvert + \lvert B \rvert \leqslant p$$. Giả sử kết luận bài toán không đúng, tức là $$\lvert A + B \rvert \leqslant \lvert A \rvert + \lvert B \rvert - 2$$. Đặt $$C$$ là tập hợp sao cho $$A + B \subset C$$ và $$\lvert C \rvert = \lvert A \rvert + \lvert B \rvert - 2$$. Xét đa thức:

$$P(x, y) = \prod_{c \in C} (x + y - c)$$

thì $$\deg P = \lvert A \rvert + \lvert B \rvert - 2$$. Vì $$A + B \subset C$$ nên:

$$P(a, b) = 0, \qquad \forall (a, b) \in A \times B. \quad (*)$$

Mặt khác, hệ số của $$x^{\lvert A \rvert - 1} y^{\lvert B \rvert - 1}$$ trong $$P$$ là $$\binom{\lvert A \rvert + \lvert B \rvert - 2}{\lvert A \rvert - 1}$$. Vì $$\lvert A \rvert + \lvert B \rvert - 2 < p$$ nên hệ số này khác $$0$$ trong $$\mathbb{Z}_p$$. Do đó theo định lý 6 tồn tại $$(a, b) \in A \times B$$ sao cho $$P(a, b) \neq 0$$, mâu thuẫn với $$(*)$$. Vậy điều phản chứng không đúng. Chứng tỏ kết luận đúng trong trường hợp này.

**Định lý 7.** Cho $$p$$ là số nguyên tố, $$A, B$$ là hai tập con khác rỗng của $$\mathbb{Z}_p$$. Định nghĩa:

$$A \hat{+} B = \{a + b \mid a \in A, b \in B, a \neq b\}.$$

Khi đó:

$$\lvert A \hat{+} B \rvert \geqslant \min\{p, \lvert A \rvert + \lvert B \rvert - 3\}. \qquad (1)$$

Nếu $$\lvert A \rvert \neq \lvert B \rvert$$ thì ta có kết quả mạnh hơn:

$$\lvert A \hat{+} B \rvert \geqslant \min\{p, \lvert A \rvert + \lvert B \rvert - 2\}. \qquad (2)$$

*Lời giải.*

- Nếu $$\lvert A \rvert = 1$$ hoặc $$\lvert B \rvert = 1$$, khi đó bất đẳng thức (2) hiển nhiên. Xét $$\lvert A \rvert, \lvert B \rvert \geqslant 2$$. Trong trường hợp $$\lvert A \rvert = \lvert B \rvert$$, khi đó ta lấy tập $$B' = B \setminus \{b\}$$, với $$b$$ là một phần tử bất kỳ của $$B$$. Khi đó áp dụng (2) cho hai tập $$A$$ và $$B'$$ ta được bất đẳng thức (1).
- Từ đó ta chỉ cần chứng minh (2).
  - Trường hợp $$\lvert A \rvert + \lvert B \rvert - 2 \geqslant p$$. Nếu $$p = 2$$ hiển nhiên. Xét $$p > 2$$ thì $$p$$ lẻ. Ta sẽ chứng minh $$A \hat{+} B = \mathbb{Z}_p$$. Thật vậy, xét $$g \in \mathbb{Z}_p$$ là một phần tử tùy ý. Đặt $$C = g - B$$, thì $$\lvert C \rvert = \lvert B \rvert$$. Khi đó $$\lvert A \rvert + \lvert C \rvert = \lvert A \rvert + \lvert B \rvert \geqslant p + 2$$. Theo công thức:

    $$\lvert X \cup Y \rvert + \lvert X \cap Y \rvert = \lvert X \rvert + \lvert Y \rvert$$

    ta có:

    $$\lvert \mathbb{Z}_p \rvert + \lvert A \cap C \rvert \geqslant \lvert A \cup C \rvert + \lvert A \cap C \rvert = \lvert A \rvert + \lvert C \rvert \geqslant p + 2 \Rightarrow \lvert A \cap C \rvert \geqslant 2.$$

    Gọi $$x, y$$ là hai phần tử phân biệt của $$A \cap C$$. Vì $$C = g - B$$, nên tồn tại hai phần tử $$b_x, b_y \in B$$ sao cho:

    $$x + b_x = y + b_y = g.$$

    Ta sẽ có được kết luận bài toán nếu chỉ ra được $$x \neq b_x$$ hoặc $$y \neq b_y$$ (khi đó $$g \in A \hat{+} B$$). Giả sử cả hai điều trên đều không xảy ra, khi đó $$x + x = y + y = g \Rightarrow 2(x - y) = 0$$. Suy ra $$2 \vdots p$$, vô lý do $$p$$ nguyên tố lẻ.
  - Xét trường hợp $$\lvert A \rvert + \lvert B \rvert - 2 < p$$. Giả sử kết luận của định lý không đúng, tức là $$\lvert A \hat{+} B \rvert < \lvert A \rvert + \lvert B \rvert - 2$$. Gọi $$C$$ là một tập hợp trong $$\mathbb{Z}_p$$ có $$\lvert A \rvert + \lvert B \rvert - 3$$ phần tử và $$A \hat{+} B \subset C$$. Xét đa thức:

    $$P(x, y) = (x - y) \prod_{c \in C} (x + y - c).$$

    Nhận thấy rằng với mọi $$a \in A, b \in B$$ thì $$P(a, b) = 0$$. Mặt khác, ta có $$\deg P = \lvert C \rvert + 1 = \lvert A \rvert + \lvert B \rvert - 2$$. Đặt $$m = \lvert A \rvert, n = \lvert B \rvert$$. Do $$\lvert A \rvert \neq \lvert B \rvert$$, nên hệ số của $$x^{\lvert A \rvert - 1} y^{\lvert B \rvert - 1}$$ trong $$P$$ là:

    $$\binom{m+n-3}{m-2} - \binom{m+n-3}{m-1} = \frac{(m+n-3)!}{(m-2)!(n-1)!} - \frac{(m+n-3)!}{(m-1)!(n-2)!} = \frac{(m+n-3)!}{(m-1)!(n-2)!}(m - n),$$

    là khác $$0$$ (theo modulo $$p$$) do $$m + n - 3 < p$$ và $$m \neq n$$. Do đó theo định lý 6 tồn tại $$(a, b) \in A \times B$$ sao cho $$P(a, b) \neq 0$$, mâu thuẫn. Vậy điều giả sử là sai. Trường hợp này đã được chứng minh.

Vậy định lý được chứng minh hoàn toàn.

**Định lý 8 (Định lý Cauchy - Davenport tổng quát).** Giả sử $$p$$ là số nguyên tố và $$A_1, A_2, \dots, A_n$$ là các tập con của $$\mathbb{Z}_p$$ ($$n \geqslant 2$$). Khi đó:

$$\lvert A_1 + A_2 + \dots + A_n \rvert \geqslant \min\{p, \lvert A_1 \rvert + \lvert A_2 \rvert + \dots + \lvert A_n \rvert - (n - 1)\}.$$

*Lời giải.* Ta chứng minh bằng phương pháp quy nạp. Với $$n = 2$$, kết quả trên là định lý 4. Giả sử định lý đúng với $$n - 1$$. Khi đó, với $$n$$ tập $$A_1, \dots, A_n$$ thì:

$$\begin{aligned}
\lvert A_1 + A_2 + \dots + A_n \rvert &= \lvert (A_1 + \dots + A_{n-1}) + A_n \rvert \\
&\geqslant \min\{p, \lvert A_1 + \dots + A_{n-1} \rvert + \lvert A_n \rvert - 1\} \quad \text{(áp dụng cho } n = 2 \text{ tập)} \\
&\geqslant \min\{p, \min\{p, \lvert A_1 \rvert + \lvert A_2 \rvert + \dots + \lvert A_{n-1} \rvert - (n - 2)\} + \lvert A_n \rvert - 1\} \quad \text{(giả thiết quy nạp cho } n-1 \text{ tập)}.
\end{aligned}$$

- Nếu $$\min\{p, \lvert A_1 \rvert + \lvert A_2 \rvert + \dots + \lvert A_{n-1} \rvert - (n - 2)\} = p \quad (*)$$, khi đó:

  $$\min\{p, \min\{p, \lvert A_1 \rvert + \lvert A_2 \rvert + \dots + \lvert A_{n-1} \rvert - (n - 2)\} + \lvert A_n \rvert - 1\} = \min\{p, p + \lvert A_n \rvert - 1\} = p \quad (1) \quad (\text{do } \lvert A_n \rvert \geqslant 1).$$

  Mặt khác từ $$(*)$$ thì $$\lvert A_1 \rvert + \lvert A_2 \rvert + \dots + \lvert A_{n-1} \rvert - (n - 2) \geqslant p$$ nên:

  $$\lvert A_1 \rvert + \lvert A_2 \rvert + \dots + \lvert A_{n-1} \rvert + \lvert A_n \rvert - (n - 1) \geqslant p + \lvert A_n \rvert - 1 \geqslant p$$

  $$\Rightarrow \min\{p, \lvert A_1 \rvert + \lvert A_2 \rvert + \dots + \lvert A_n \rvert - (n - 1)\} = p. \quad (2)$$

  Từ (1) và (2) suy ra:

  $$\min\{p, \min\{p, \lvert A_1 \rvert + \lvert A_2 \rvert + \dots + \lvert A_{n-1} \rvert - (n - 2)\} + \lvert A_n \rvert - 1\} = \min\{p, \lvert A_1 \rvert + \lvert A_2 \rvert + \dots + \lvert A_n \rvert - (n - 1)\}. \quad (3)$$

- Nếu $$\min\{p, \lvert A_1 \rvert + \lvert A_2 \rvert + \dots + \lvert A_{n-1} \rvert - (n - 2)\} = \lvert A_1 \rvert + \lvert A_2 \rvert + \dots + \lvert A_{n-1} \rvert - (n - 2)$$ thì:

  $$\min\{p, \min\{p, \lvert A_1 \rvert + \lvert A_2 \rvert + \dots + \lvert A_{n-1} \rvert - (n - 2)\} + \lvert A_n \rvert - 1\} = \min\{p, \lvert A_1 \rvert + \lvert A_2 \rvert + \dots + \lvert A_{n-1} \rvert + \lvert A_n \rvert - (n - 1)\}. \quad (4)$$

Trong cả hai trường hợp (3) và (4) ta đều có:

$$\lvert A_1 + A_2 + \dots + A_n \rvert \geqslant \min\{p, \lvert A_1 \rvert + \lvert A_2 \rvert + \dots + \lvert A_n \rvert - (n - 1)\}$$

tức định lý đúng cho $$n$$. Theo phương pháp quy nạp ta có điều phải chứng minh.

**Định lý 9 (Định lý Vosper).** Cho $$p$$ là số nguyên tố và $$A, B$$ là hai tập con của $$\mathbb{Z}_p$$ sao cho $$\lvert A \rvert, \lvert B \rvert \geqslant 2$$ và $$\lvert A + B \rvert \leqslant p - 2$$. Khi đó $$\lvert A + B \rvert = \lvert A \rvert + \lvert B \rvert - 1$$ khi và chỉ khi $$A, B$$ là hai cấp số cộng có cùng công sai.

*Chú ý:* Bạn đọc cần tìm hiểu chứng minh định lý này, có thể tham khảo một chứng minh khá sơ cấp trong định lý 3.2 tài liệu tham khảo [4]. Ngoài ra trong tài liệu này, định lý 3.1 cũng cung cấp thêm một cách chứng minh sơ cấp bằng quy nạp, thông qua phép biến đổi $$e$$. Chính cách chứng minh này cho ta một lời giải cho bài tập 11 ở mục 4.

---

## 3. Một số ứng dụng

**Ví dụ 2 (Poland 2003).** Chứng minh rằng với mọi số nguyên tố $$p > 3$$, tồn tại các số nguyên $$x, y, k$$ sao cho $$0 < 2k < p$$ và $$x^2 + y^2 = kp + 3$$.

*Lời giải.* Kết quả của bài toán không thay đổi nếu thay $$x, y$$ bởi $$p - x, p - y$$. Do đó ta sẽ chỉ ra các số $$x, y$$ trong miền $$0 \leqslant x, y < \frac{p}{2}$$ thỏa mãn điều kiện bài toán. Khi $$x, y$$ nằm trong miền này thì hiển nhiên phần thương $$k$$ sẽ thỏa $$2k < p$$, vì:

$$x^2 + y^2 < \frac{p^2}{4} + \frac{p^2}{4} = \frac{p^2}{2}.$$

Đặt $$S$$ là tập chứa tất cả bình phương theo modulo $$p$$. Chú ý $$x^2 \equiv (p - x)^2 \pmod p, \forall x \in \left\{1, 2, \dots, \left\lfloor \frac{p}{2} \right\rfloor\right\}$$. Do đó $$\lvert S \rvert = \frac{p+1}{2}$$. Theo định lý 4 thì:

$$\lvert S + S \rvert \geqslant \min\{p, 2\lvert S \rvert - 1\} = \min\left\{p, 2 \cdot \frac{p+1}{2} - 1\right\} = p \Rightarrow \lvert S + S \rvert = p.$$

Điều này chứng tỏ mọi thặng dư modulo $$p$$ đều có thể viết được thành tổng của hai số chính phương. Và bài toán là trường hợp đặc biệt với kết quả bằng $$3$$.

**Ví dụ 3.** Cho $$p$$ là số nguyên tố. Cho trước $$p - 1$$ số nguyên sao cho không có số nào chia hết cho $$p$$. Chứng minh rằng ta có thể đổi dấu một vài số trong chúng để tổng của các số thu được chia hết cho $$p$$.

*Lời giải.* Gọi $$p - 1$$ số nguyên là $$a_1, a_2, \dots, a_{p-1}$$. Với mỗi $$i = 1, 2, \dots, p - 1$$, đặt:

$$A_i = \{a_i, -a_i\} \pmod p.$$

Khi đó $$\lvert A_i \rvert = 2, \forall i = 1, 2, \dots, p - 1$$ vì $$a_i \not\equiv -a_i \pmod p$$ (với $$p > 2$$; nếu $$p=2$$ thì $$p-1=1$$ hiển nhiên không có tổng chia hết, hoặc đổi dấu chính nó? Thực tế bài toán xét $$p > 2$$ lẻ). Áp dụng định lý 8 ta có:

$$\lvert A_1 + A_2 + \dots + A_{p-1} \rvert \geqslant \min\{p, \lvert A_1 \rvert + \dots + \lvert A_{p-1} \rvert - (p - 2)\} = \min\{p, p\} = p.$$

Từ đây suy ra:

$$\lvert A_1 + A_2 + \dots + A_{p-1} \rvert = p$$

hay tập $$A_1 + A_2 + \dots + A_{p-1}$$ chứa một hệ thặng dư đầy đủ modulo $$p$$. Đây chính là kết luận của bài toán.

**Ví dụ 4.** Giả sử $$p > 2$$ là số nguyên tố và cho $$p - 1$$ số nguyên $$a_1, a_2, \dots, a_{p-1}$$ thỏa mãn $$a_1 \cdots a_{p-1} \not\vdots p$$ và $$a_1 + a_2 + \dots + a_{p-1} \not\vdots p$$. Chứng minh rằng có thể chia tập này thành hai nhóm rời nhau để tổng các phần tử của hai nhóm đồng dư với nhau theo modulo $$p$$.

*Lời giải.* Đặt $$A_i = \{0, a_i\} \pmod p$$. Thì do $$a_i \not\vdots p, \forall i = 1, 2, \dots, p - 1$$ nên $$\lvert A_i \rvert = 2, \forall i = 1, 2, \dots, p - 1$$. Theo định lý 8 thì:

$$\lvert A_1 + A_2 + \dots + A_{p-1} \rvert \geqslant \min\{p, \lvert A_1 \rvert + \dots + \lvert A_{p-1} \rvert - (p - 2)\} = \min\{p, 2(p - 1) - (p - 2)\} = p.$$

Do đó $$A_1 + A_2 + \dots + A_{p-1} = \mathbb{Z}_p$$. Khi đó tồn tại $$b_i \in A_i, i = 1, 2, \dots, p - 1$$ sao cho:

$$b_1 + b_2 + \dots + b_{p-1} \equiv \frac{a_1 + a_2 + \dots + a_{p-1}}{2} \pmod p.$$

Vì mỗi phần tử $$b_i \in A_i$$ thì $$b_i$$ hoặc bằng $$0$$, hoặc bằng $$a_i$$. Tuy nhiên do $$a_1 + a_2 + \dots + a_{p-1} \not\equiv 0 \pmod p$$ nên tồn tại một số phần tử $$b_i$$ khác $$0$$. Gọi các phần tử đó là $$a_{j_1}, \dots, a_{j_k}$$, thì thay vào ta có:

$$a_{j_1} + \dots + a_{j_k} \equiv \frac{a_1 + a_2 + \dots + a_{p-1}}{2} \pmod p$$

hay:

$$2(a_{j_1} + \dots + a_{j_k}) \equiv a_1 + \dots + a_{p-1} \pmod p$$

hay:

$$a_{j_1} + \dots + a_{j_k} \equiv (a_1 + \dots + a_{p-1}) - (a_{j_1} + \dots + a_{j_k}) \pmod p.$$

Bài toán được chứng minh.

**Ví dụ 5 (USAMO 2009).** Cho $$n$$ là số nguyên dương. Xác định tập con $$A$$ lớn nhất của tập $$\{-n, -n + 1, \dots, n - 1, n\}$$ sao cho trong $$A$$ không tồn tại ba phần tử $$a, b, c$$ (không nhất thiết phân biệt) mà $$a + b + c = 0$$.

*Phân tích và hướng dẫn giải.* Nhận xét $$0 \notin A$$ (vì nếu $$0 \in A$$ thì $$0 = 0 + 0 + 0$$, mâu thuẫn với tính chất của tập $$A$$). Đặt:

$$A^+ = A \cap \{1, 2, \dots, n\}, \qquad A^- = A \cap \{-n, -n + 1, \dots, -1\}.$$

- Nhận xét $$A^+ + A^-$$ và $$-A$$ là hai tập con rời nhau của $$\{-n, -n + 1, \dots, n - 1, n\}$$. Thật vậy, nếu $$(A^+ + A^-) \cap (-A) \neq \emptyset$$, khi đó tồn tại số $$c$$ mà:

  $$c = i + j = -k \quad (i \in \{1, 2, \dots, n\} \cap A, j \in \{-n, -n + 1, \dots, -1\} \cap A, k \in A) \Rightarrow i + j + k = 0,$$

  mâu thuẫn với định nghĩa của tập $$A$$.
- Vì $$A^+ + A^-$$ và $$-A$$ là hai tập con rời nhau của tập $$\{-n, -n + 1, \dots, n - 1, n\}$$ (tập này có $$2n + 1$$ phần tử) nên:

  $$\lvert A^+ + A^- \rvert + \underbrace{\lvert -A \rvert}_{=\lvert A \rvert} \leqslant 2n + 1 \Rightarrow 2n + 1 \geqslant \lvert A^+ + A^- \rvert + \lvert A \rvert.$$

  Ngoài ra theo định lý 2 thì:

  $$\lvert A^+ + A^- \rvert \geqslant \lvert A^+ \rvert + \lvert A^- \rvert - 1.$$

  Do đó:

  $$2n + 1 \geqslant \underbrace{\lvert A^+ \rvert + \lvert A^- \rvert}_{=\lvert A \rvert} - 1 + \lvert A \rvert = 2\lvert A \rvert - 1 \Rightarrow \lvert A \rvert \leqslant n + 1.$$

Đến đây dự đoán tập $$A$$ lớn nhất có $$n + 1$$ phần tử. Việc tiếp theo cần chỉ ra một tập $$A$$ có $$n + 1$$ phần tử. Để thỏa mãn bài toán, ta chỉ cần lấy tập $$A$$ gồm các phần tử lớn nhất và nhỏ nhất của tập đề bài. Đó là tập:

$$A = \left\{\underbrace{-n, -n + 1, \dots, -\left\lfloor \frac{n}{2} \right\rfloor - 1}_{\text{phần âm}}, \underbrace{\left\lfloor \frac{n}{2} \right\rfloor + 1, \dots, n}_{\text{phần dương}}\right\}.$$

Lấy ba phần tử $$a, b, c$$ tùy ý của tập $$A$$ này. Nếu cả ba phần tử cùng thuộc phần âm, hoặc phần dương của tập $$A$$ thì hiển nhiên $$a + b + c \neq 0$$. Nếu hai số thuộc phần dương, giả sử $$a, b$$, và một số $$c$$ thuộc phần âm, khi đó $$c \geqslant -n$$ và:

$$a + b \geqslant \left\lfloor \frac{n}{2} \right\rfloor + 1 + \left\lfloor \frac{n}{2} \right\rfloor + 1 = 2\left(\left\lfloor \frac{n}{2} \right\rfloor + 1\right) > 2 \cdot \frac{n}{2} = n \geqslant -c \Rightarrow a + b + c > 0.$$

Tương tự kiểm tra nếu hai số thuộc phần âm, một số thuộc phần dương thì tập $$A$$ này thỏa mãn đề bài. Trở ngại duy nhất còn lại là tập $$A$$ này có $$n + 1$$ phần tử chỉ khi $$n$$ lẻ. Còn nếu $$n$$ chẵn, thì tập $$A$$ này chỉ có $$n$$ phần tử, không đạt được tới $$n + 1$$ phần tử. Tuy nhiên ta sẽ chỉ ra nếu $$n$$ chẵn thì tập $$A$$ không thể có $$n + 1$$ phần tử được như dưới đây. Thật vậy, giả sử $$\lvert A \rvert = n + 1$$ vẫn đúng với $$n$$ chẵn. Do $$A^- \subset \{-n, \dots, -1\}$$ và $$A^+ \subset \{1, 2, \dots, n\}$$ nên:

$$A^+ + A^- \subseteq \{-n + 1, -n + 2, \dots, n - 2, n - 1\}.$$

Lại vì $$A^+ + A^-$$ và $$-A$$ là hai tập hợp rời nhau của tập $$2n + 1$$ phần tử $$\{-n, -n + 1, \dots, n - 1, n\}$$ nên $$2n + 1 = \lvert A^+ + A^- \rvert + \lvert -A \rvert$$ chỉ có thể xảy ra khi $$-n, n \in -A$$, tức là $$-n, n \in A$$. Vì $$-n \in A$$, theo cấu trúc tập $$A$$ và định nghĩa tập $$A^+$$, thì trong mỗi cặp phần tử sau đây ($$n$$ chẵn):

$$\{1, n - 1\}, \{2, n - 2\}, \dots, \left\{\frac{n}{2} - 1, \frac{n}{2} + 1\right\}, \left\{\frac{n}{2}\right\}$$

chỉ có nhiều nhất một phần tử trong mỗi cặp thuộc vào $$A^+$$. Dẫn đến $$\lvert A^+ \rvert \leqslant \frac{n}{2}$$, tương tự $$\lvert A^- \rvert \leqslant \frac{n}{2}$$. Do đó:

$$\lvert A \rvert = \lvert A^+ \rvert + \lvert A^- \rvert \leqslant \frac{n}{2} + \frac{n}{2} = n$$

mâu thuẫn với $$\lvert A \rvert = n + 1$$. Vậy bài toán được chứng minh hoàn toàn.

**Ví dụ 6 (Việt Nam TST 2012).** Cho số nguyên tố $$p \geqslant 17$$. Chứng minh rằng $$t = 3$$ là số nguyên dương lớn nhất thỏa mãn điều kiện: Với các số nguyên bất kỳ $$a, b, c, d$$ sao cho số $$abc$$ không chia hết cho $$p$$ và $$a + b + c$$ chia hết cho $$p$$ thì tồn tại các số nguyên $$x, y, z$$ thuộc tập $$\left\{0, 1, 2, \dots, \left\lfloor \frac{p}{t} \right\rfloor - 1\right\}$$ sao cho $$ax + by + cz + d \vdots p$$.

*Lời giải.* Nhận xét: Nếu $$\{u_1, \dots, u_k\}$$ chứa một hệ thặng dư đầy đủ modulo $$p$$ thì tập $$d + \{u_1, \dots, u_k\}$$ cũng chứa một hệ thặng dư đầy đủ modulo $$p$$.

Đặt $$k = \left\lfloor \frac{p}{t} \right\rfloor - 1$$, và $$A = \{0, 1, 2, \dots, k\}$$. Đặt:

$$S = \{ax + by + cz \mid 0 \leqslant x, y, z \leqslant k\} = aA + bA + cA \pmod p.$$

- Với $$t = 3$$, theo yêu cầu bài toán và nhận xét ở trên thì bài toán tương đương với việc chứng minh nếu $$t = 3$$ thì $$S$$ chứa một hệ thặng dư đầy đủ modulo $$p$$, tức cần chứng minh $$\lvert S \rvert = p$$. Đặt $$C = \{ax + by + cz \mid -1 \leqslant x, y, z \leqslant 1\}$$. Do $$a + b + c \equiv 0 \pmod p$$ nên với mỗi bộ $$(x, y, z \in A)$$ thì:

  $$ax + by + cz \equiv a(x - k) + b(y - k) + c(z - k) \pmod p.$$

  Tức là mỗi bộ $$(x, y, z) \in A^3$$ tương ứng với bộ $$(x - k, y - k, z - k)$$, nên ta thực hiện đối xứng tập $$A$$ để sử dụng tập $$C$$, bằng cách đặt $$L = \left\lfloor \frac{k}{2} \right\rfloor$$ và xét tập:

  $$S' = \{ax + by + cz \mid -L \leqslant x, y, z \leqslant L\}$$

  thì:

  $$\lvert S \rvert \geqslant \lvert S' \rvert \qquad \text{(dấu bằng xảy ra khi và chỉ khi } k \text{ chẵn)}.$$

- Khi đó tập $$S'$$ viết được dưới dạng:

  $$S' = \underbrace{C + C + \dots + C}_{L \text{ lần}}.$$

  Theo định lý 8 ta có:

  $$\lvert S' \rvert \geqslant \min\{p, L \cdot \lvert C \rvert - (L - 1)\}. \qquad (*)$$

  Để có được kết luận bài toán là $$\lvert S \rvert = p$$, ta cần chỉ ra $$\lvert S' \rvert = p$$, do đó theo $$(*)$$ ta sẽ cần chứng minh:

  $$L \lvert C \rvert - (L - 1) \geqslant p. \qquad (**)$$

- Với chú ý $$a, b, c$$ không chia hết cho $$p$$ nên tập $$\{0, a, b, c, -a, -b, -c, a - b, b - c, c - a\}$$ gồm $$10$$ phần tử đôi một phân biệt theo modulo $$p$$ nằm trong tập $$C$$. Do đó $$\lvert C \rvert \geqslant 10$$. Vậy để có $$(**)$$ ta sẽ chứng minh:

  $$10L - (L - 1) \geqslant p \iff 9L + 1 \geqslant p. \qquad (***)$$

  Vì $$p$$ nguyên tố, nên xét hai trường hợp:
  - $$p$$ dạng $$p = 6a + 1$$. Do $$p \geqslant 17$$ nên $$a \geqslant 3$$. Khi đó $$k = \left\lfloor \frac{p}{3} \right\rfloor - 1 = 2a - 1$$, nên $$L = \left\lfloor \frac{k}{2} \right\rfloor = a - 1$$. Do đó $$(***)$$ tương đương:

    $$9(a - 1) + 1 \geqslant 6a + 1 \Rightarrow a \geqslant 3 \quad \text{(đúng)}.$$

  - $$p$$ dạng $$p = 6a + 5$$. Do $$p \geqslant 17$$ nên $$a \geqslant 2$$. Khi đó $$k = \left\lfloor \frac{p}{3} \right\rfloor - 1 = 2a$$, nên $$L = \left\lfloor \frac{k}{2} \right\rfloor = a$$. Do đó $$(***)$$ tương đương:

    $$9a + 1 \geqslant 6a + 5 \iff a \geqslant \frac{4}{3} \Rightarrow a \geqslant 2 \quad \text{(đúng, do } a \text{ nguyên)}.$$

  Vậy trong mọi trường hợp của $$p$$ thì $$(***)$$ đều đúng. Vậy bài toán được chứng minh trong trường hợp $$t = 3$$.

- Ta chứng minh $$t = 4$$ không thỏa mãn. Thật vậy, chọn $$a = b = 1, c = -2$$ và $$d = \frac{p - 1}{2}$$. Khi đó với $$x, y, z \in A = \left\{0, 1, 2, \dots, \left\lfloor \frac{p}{4} \right\rfloor - 1\right\}$$ thì:

  $$\underbrace{-2\left(\left\lfloor \frac{p}{4} \right\rfloor - 1\right) + \frac{p - 1}{2}}_{x = y = 0, z = \lfloor p/4 \rfloor - 1} \leqslant x + y - 2z + \frac{p - 1}{2} \leqslant \underbrace{2\left(\left\lfloor \frac{p}{4} \right\rfloor - 1\right) + \frac{p - 1}{2}}_{x = y = \lfloor p/4 \rfloor - 1, z = 0}$$

  hay:

  $$\frac{3}{2} \leqslant x + y - 2z + \frac{p - 1}{2} \leqslant p - \frac{5}{2}.$$

  Trong khoảng giá trị $$\left(\frac{3}{2}, p - \frac{5}{2}\right)$$ không có số nào chia hết cho $$p$$, tức không tồn tại $$x, y, z$$ thỏa mãn.

Bài toán được chứng minh.

**Ví dụ 7 (IMO Shortlist 2007).** Cho $$X$$ là tập hợp gồm $$10000$$ số nguyên, không có số nào trong chúng chia hết cho $$47$$. Chứng minh rằng tồn tại một tập con $$Y$$ của $$X$$ gồm $$2007$$ phần tử sao cho $$a - b + c - d + e \not\vdots 47, \forall a, b, c, d, e \in Y$$.

*Phân tích và hướng dẫn giải.*

- Một tập $$M$$ gồm các số nguyên được gọi là tốt nếu $$47 \nmid a - b + c - d + e, \forall a, b, c, d, e \in M$$.
- Nhận thấy tập $$J = \{-9, -7, -5, -3, -1, 1, 3, 5, 7, 9\}$$ là một tập tốt. Thật vậy, với mọi phần tử $$a, b, c, d, e \in J$$ thì số $$a - b + c - d + e$$ là số lẻ và:

  $$-45 = (-9) - 9 + (-9) - 9 + (-9) \leqslant a - b + c - d + e \leqslant 9 - (-9) + 9 - (-9) + 9 = 45$$

  nhưng không có số nguyên lẻ nào chia hết cho $$47$$ nằm trong tập $$\{-45, -43, \dots, 43, 45\}$$.
- Với mỗi $$k = 1, 2, \dots, 46$$, thì các tập hợp $$A_k = \{x \in X \mid \exists j \in J : kx \equiv j \pmod{47}\}$$ đều là tập tốt. Thật vậy, giả sử tồn tại một tập $$A_k$$ không tốt ($$k \in \{1, 2, \dots, 46\}$$). Khi đó tồn tại $$5$$ phần tử $$x_1, x_2, x_3, x_4, x_5 \in A_k$$ sao cho:

  $$x_1 - x_2 + x_3 - x_4 + x_5 \equiv 0 \pmod{47} \Rightarrow k(x_1 - x_2 + x_3 - x_4 + x_5) \equiv 0 \pmod{47}.$$

  Dẫn đến $$kx_1 - kx_2 + kx_3 - kx_4 + kx_5 \equiv 0 \pmod{47}$$. Theo định nghĩa của $$x_1, \dots, x_5$$, thì tồn tại $$j_1, \dots, j_5 \in J$$ sao cho:

  $$j_1 - j_2 + j_3 - j_4 + j_5 \equiv kx_1 - kx_2 + kx_3 - kx_4 + kx_5 \equiv 0 \pmod{47}$$

  chứng tỏ $$J$$ là tập không tốt, mâu thuẫn.
- Mỗi phần tử $$x \in X$$ thuộc đúng $$10$$ tập $$A_k$$. Thật vậy, vì $$47$$ là số nguyên tố, tập $$\{1, 2, \dots, 46\}$$ lập thành một hệ thặng dư thu gọn modulo $$47$$, do $$x \in X$$ nên $$(x, 47) = 1$$, do đó $$\{x, 2x, \dots, 46x\}$$ cũng lập thành một hệ thặng dư thu gọn modulo $$47$$. Do đó với $$j \in J$$ (gồm có $$10$$ giá trị $$j$$) thì tương ứng sẽ tồn tại $$10$$ chỉ số $$k \in \{1, 2, \dots, 46\}$$ (các $$j$$ khác nhau thì $$k$$ cũng khác nhau) để $$kx \equiv j \pmod{47}$$. Do đó $$x$$ sẽ thuộc vào đúng $$10$$ tập $$A_k$$ ($$k \in \{1, 2, \dots, 46\}$$).
- Do đó:

  $$\sum_{k=1}^{46} \lvert A_k \rvert = 10 \lvert X \rvert = 100000.$$

  Theo nguyên lý trung bình, tồn tại một chỉ số $$k$$ sao cho:

  $$\lvert A_k \rvert \geqslant \frac{100000}{46} > 2173 > 2007,$$

  tức tập $$A_k$$ này chính là tập cần tìm.

Ta có điều phải chứng minh.

Trong lời giải trên, ta không thấy sử dụng định lý Cauchy - Davenport. Hãy nhìn kỹ lời giải trên, thì bước đầu tiên chỉ ra tập $$J$$ là quan trọng nhất. Tập $$J$$ là tập tốt có đúng $$10$$ phần tử. Thực sự thì tập chứa các số dư khác nhau khi chia cho $$47$$ mà là tập tốt thì chỉ chứa tối đa $$10$$ phần tử. Thật vậy, nếu $$\lvert J \rvert \geqslant 11$$, thì theo định lý 8 thì, do $$5\lvert J \rvert - 4 \geqslant 5 \times 11 - 4 = 51 > 47$$:

$$\lvert J + J + J + (-J) + (-J) \rvert \geqslant \min\{5\lvert J \rvert - 4, 47\} = 47$$

do đó sẽ tồn tại $$a, b, c, d, e \in J$$ sao cho $$a - b + c - d + e \vdots 47$$, suy ra tập $$J$$ không tốt. Vậy $$\lvert J \rvert \leqslant 10$$. Để $$\lvert J \rvert = 10$$ thì theo định lý 9, $$J$$ phải là một cấp số cộng.

**Ví dụ 8 (Định lý Erdős - Ginzburg - Ziv).** Cho $$n \geqslant 1$$ và $$a_0, a_1, \dots, a_{2n-2}$$ là một dãy gồm $$2n - 1$$ số nguyên (không nhất thiết phân biệt). Chứng minh rằng tồn tại một dãy con gồm $$n$$ số $$a_{i_1}, \dots, a_{i_n}$$ sao cho:

$$a_{i_1} + a_{i_2} + \dots + a_{i_n} \equiv 0 \pmod n.$$

*Phân tích và hướng dẫn giải.*

- Trước tiên ta chứng minh kết luận bài toán trong trường hợp $$n = p$$ là số nguyên tố. Gọi $$a_i' \in \mathbb{Z}, 0 \leqslant a_i' < p$$ sao cho $$a_i \equiv a_i' \pmod p$$ (thực hiện lấy modulo các phần tử của dãy). Ta có thể đánh lại chỉ số cho các số $$a_i$$ để:

  $$0 \leqslant a_0' \leqslant a_1' \leqslant \dots \leqslant a_{2p-2}' \leqslant p - 1.$$

  - Nếu $$a_i' \equiv a_{i+p-1}' \pmod p$$ với một chỉ số $$i \in [1, p - 1]$$ thì theo thứ tự trên xảy ra:

    $$a_i' \equiv a_{i+1}' \equiv \dots \equiv a_{i+p-1}' \pmod p$$

    dẫn đến:

    $$a_i + a_{i+1} + \dots + a_{i+p-1} \equiv p a_i \equiv 0 \pmod p.$$

  - Nếu $$a_i' \not\equiv a_{i+p-1}' \pmod p$$ với mọi $$i \in [1, p - 1]$$. Khi đó đặt $$A_i = \{a_i', a_{i+p-1}'\}$$ thì $$\lvert A_i \rvert = 2, \forall i = 1, 2, \dots, p - 1$$. Áp dụng định lý 8 ta có:

    $$\lvert A_1 + A_2 + \dots + A_{p-1} \rvert \geqslant \min\{p, \lvert A_1 \rvert + \dots + \lvert A_{p-1} \rvert - (p - 2)\} = \min\{p, 2(p - 1) - (p - 2)\} = p.$$

    Từ đây suy ra:

    $$A_1 + A_2 + \dots + A_{p-1} = \mathbb{Z}_p.$$

    Từ đó tồn tại một lớp các đồng dư $$a_{j_i}' \in A_i$$, $$i = 1, 2, \dots, p - 1$$, với $$j_i \in \{i, i + p - 1\}$$ sao cho:

    $$-a_0' \equiv a_{j_1}' + a_{j_2}' + \dots + a_{j_{p-1}}' \pmod p.$$

    Suy ra:

    $$a_{j_1} + a_{j_2} + \dots + a_{j_{p-1}} + a_0 \equiv 0 \pmod p.$$

    Vậy bài toán đúng trong trường hợp $$n$$ nguyên tố.

- Ta chứng minh kết luận bài toán trong trường hợp tổng quát bằng phương pháp quy nạp. Nếu $$n = 1$$, bài toán hiển nhiên đúng. Giả sử với $$n > 1$$ và kết luận bài toán đúng cho mọi số nguyên dương nhỏ hơn $$n$$. Ta sẽ chứng minh bài toán đúng với $$n$$. Nếu $$n$$ nguyên tố, bài toán đúng theo ý trên. Nếu $$n$$ hợp số, đặt:

  $$n = uv \qquad (1 < u \leqslant v < n).$$

  Khi đó theo giả thiết quy nạp, bài toán đúng cho $$u$$ và $$v$$.
  - Từ dãy số $$a_0, \dots, a_{2n-2}$$ có độ dài $$2n - 1 = 2uv - 1$$, theo giả thiết quy nạp, luôn tồn tại một dãy con $$a_{1, i_1}, \dots, a_{1, i_v}$$ sao cho:

    $$a_{1, i_1} + \dots + a_{1, i_v} \equiv 0 \pmod v.$$

  - Khi đó còn lại $$2n - 1 - v = (2u - 1)v - 1$$ số nguyên nằm trong dãy ban đầu, nhưng không thuộc vào dãy con ở trên. Do $$2u - 1 \geqslant 2$$, lại áp dụng giả thiết quy nạp, từ dãy độ dài $$(2u - 1)v - 1 \geqslant 2v - 1$$ số nguyên, luôn tồn tại một dãy con $$a_{2, i_1}, \dots, a_{2, i_v}$$ sao cho:

    $$a_{2, i_1} + \dots + a_{2, i_v} \equiv 0 \pmod v.$$

  - Khi đó còn lại $$2n - 1 - 2v = (2u - 2)v - 1$$ số nguyên trong dãy và không thuộc vào hai dãy con ở trên. Cứ tiếp tục quá trình trên, với $$j = 1, 2, \dots, 2u - 1$$, ta nhận được $$2u - 1$$ các dãy con đôi một rời nhau $$a_{j, i_1}, \dots, a_{j, i_v}$$ độ dài $$v$$ sao cho:

    $$a_{j, i_1} + \dots + a_{j, i_v} \equiv 0 \pmod v.$$

    Khi đó:

    $$a_{j, i_1} + \dots + a_{j, i_v} = b_j v \quad (b_j \in \mathbb{Z}), \qquad \forall j = 1, 2, \dots, 2u - 1.$$

  - Do giả thiết đúng cho $$u$$, nên từ một dãy $$b_1, b_2, \dots, b_{2u-1}$$ độ dài $$2u - 1$$ sẽ có một dãy con $$b_{j_1}, \dots, b_{j_u}$$ sao cho:

    $$b_{j_1} + b_{j_2} + \dots + b_{j_u} \equiv 0 \pmod u,$$

    tức là:

    $$b_{j_1} + b_{j_2} + \dots + b_{j_u} = cu \quad (c \in \mathbb{Z}).$$

    Khi đó:

    $$\sum_{r=1}^u \sum_{s=1}^v a_{j_r, i_s} = \sum_{r=1}^u b_{j_r} v = cuv = cn \equiv 0 \pmod n.$$

Định lý được chứng minh hoàn toàn.

**Ví dụ 9 (China TST 2016).** Cho $$m, n$$ là các số nguyên dương thỏa mãn $$n \geqslant m \geqslant 1$$ và $$S$$ là một tập hợp gồm có $$n$$ số tự nhiên. Chứng minh rằng $$S$$ chứa ít nhất $$2^{n-m+1}$$ tập con phân biệt, mà mỗi tập đó có tổng các phần tử chia hết cho $$m$$ (tập rỗng xem như là tập con thỏa mãn).

Trước khi chứng minh, ta cần sử dụng một số kết quả quen thuộc cho bởi các nhận xét sau:

*Nhận xét 1:* Trong $$n$$ số nguyên tùy ý, luôn tồn tại một số hoặc một vài số mà tổng của chúng chia hết cho $$n$$. Đây là một tính chất quen thuộc chứng minh bằng Dirichlet.

*Nhận xét 2:* Cho $$p$$ là số nguyên tố và $$Q = \{a_1, a_2, \dots, a_{p-1}\}$$ là tập hợp chứa các số nguyên không chia hết cho $$p$$. Khi đó tập:

$$R = \left\{S(A) = \sum_{x \in A} x \;\middle|\; A \subseteq Q\right\}$$

chứa một hệ thặng dư đầy đủ modulo $$p$$. Ở đây $$S(\emptyset) = 0$$.

*Chứng minh.* Ta có thể lấy các phần tử của $$Q$$ theo modulo $$p$$ mà không làm thay đổi bài toán. Xét các tập:

$$A_1 = \{0, a_1\}, \quad A_2 = \{0, a_2\}, \quad \dots, \quad A_{p-1} = \{0, a_{p-1}\}$$

thì do $$a_i \not\vdots p, \forall i = 1, 2, \dots, p - 1$$ nên $$\lvert A_i \rvert = 2, i = 1, 2, \dots, p - 1$$. Theo định lý 8 thì:

$$\lvert A_1 + A_2 + \dots + A_{p-1} \rvert \geqslant \min\{p, \lvert A_1 \rvert + \dots + \lvert A_{p-1} \rvert - (p - 2)\} = \min\{p, 2(p - 1) - (p - 2)\} = p.$$

Chứng tỏ $$A_1 + \dots + A_{p-1} = \mathbb{Z}_p$$. Mặt khác, các phần tử trong $$A_1 + A_2 + \dots + A_{p-1}$$ là các phần tử trong $$R$$ (phần tử $$0 + 0 + \dots + 0$$ trong $$A_1 + \dots + A_{p-1}$$ ứng với việc chọn tập $$A = \emptyset \subseteq Q$$).

*Lời giải.* Ý tưởng của bài toán là ta sẽ chia tập $$S$$ thành hai tập $$A, B$$. Mỗi tập con $$A'$$ trong $$A$$ đều tìm được một tập con $$B'$$ trong $$B$$ mà tổng các số của hai tập con này chia hết cho $$m$$. Đồng nghĩa với việc $$S(A') \equiv -S(B') \pmod m$$.

- Trước tiên ta chứng minh nếu $$m = p$$ nguyên tố, bài toán hiển nhiên đúng. Thật vậy:
  - Nếu trong $$S$$ có ít nhất $$p - 1$$ số nguyên không chia hết cho $$m$$. Gọi $$Q = \{a_1, a_2, \dots, a_{p-1}\}$$ là tập chứa $$p - 1$$ số nguyên không chia hết cho $$p$$. Khi đó:

    $$S = Q \cup (S \setminus Q).$$

    Tập $$S \setminus Q$$ có $$n - (p - 1) = n - p + 1$$ phần tử nên có $$2^{n - p + 1}$$ tập con. Mỗi tập con $$A \subseteq (S \setminus Q)$$, do nhận xét 2, tồn tại một tập con $$B \subseteq Q$$ sao cho:

    $$S(A) \equiv -S(B) \pmod p \Rightarrow S(A) + S(B) \equiv 0 \pmod p \Rightarrow S(A \cup B) \equiv 0 \pmod p.$$

    Vậy cứ một tập con $$A \subseteq (S \setminus Q)$$, luôn tìm được một tập dạng $$A \cup B \subseteq S$$ để $$S(A \cup B) \vdots p$$. Mà có $$2^{n - p + 1}$$ tập $$A$$ nên tương ứng có $$2^{n - p + 1}$$ tập con trong $$S$$ thỏa mãn đề bài.
  - Nếu trong $$S$$ có $$< p - 1$$ số nguyên không chia hết cho $$m$$. Dẫn đến trong $$S$$ có $$\geqslant n - p + 1$$ số chia hết cho $$m$$. Trong trường hợp này hiển nhiên mọi tập con của tập chứa $$n - p + 1$$ số này đều chia hết cho $$p$$, tức là cũng có ít nhất $$2^{n - p + 1}$$ tập thỏa mãn bài toán.

- Trong trường hợp $$m$$ tùy ý. Ta chứng minh khẳng định bài toán bằng quy nạp. Với $$m = 1$$ bài toán hiển nhiên đúng. Giả sử bài toán đúng cho mọi giá trị nguyên dương $$< m$$. Xét với số nguyên dương $$m$$. Đặt $$m = p \cdot k$$, với $$p$$ nguyên tố và $$k \geqslant 1$$. Một tập $$A \subseteq S$$ được gọi là tập "gần tốt tối thiểu" nếu $$S(A) \vdots k$$ nhưng $$S(A) \not\vdots m$$ và $$\lvert A \rvert$$ nhỏ nhất. Khi đó theo nhận xét 1 thì một tập $$A$$ là gần tốt tối thiểu thì $$\lvert A \rvert \leqslant k$$.
  - Nếu trong tập $$S$$ chỉ có tối đa $$t < p - 1$$ tập gần tốt tối thiểu. Gọi các tập này là $$S_1, \dots, S_t$$. Khi đó xét phân hoạch của $$S$$:

    $$S = S_1 \cup S_2 \cup \dots \cup S_t \cup N \qquad (N = S \setminus (S_1 \cup S_2 \cup \dots \cup S_t)).$$

    Vì mỗi tập $$\lvert S_i \rvert$$ chỉ có tối đa $$k$$ phần tử. Nên tập $$N$$ có:

    $$\lvert N \rvert \geqslant n - tk > n - (p - 1)k = n - m + k \geqslant k.$$

    Áp dụng giả thiết quy nạp, thì tập $$N$$ chứa:

    $$2^{\lvert N \rvert - k + 1} \geqslant 2^{n - m + 1}$$

    tập con phân biệt chia hết cho $$k$$. Tuy nhiên vì có tối đa $$t$$ tập gần tốt tối thiểu, do đó $$2^{n - m + 1}$$ tập con này mặc dù chia hết cho $$k$$, không thể là tập gần tốt tối thiểu, tức mỗi tập con này có tổng chia hết cho $$m$$. Kết luận bài toán được chứng minh trong trường hợp này.
  - Nếu trong tập $$S$$ có $$\geqslant p - 1$$ tập gần tốt tối thiểu. Chọn ra $$p - 1$$ tập gần tốt tối thiểu phân biệt, ký hiệu là $$B_1, \dots, B_{p-1}$$. Khi đó xét phân hoạch của $$S$$:

    $$S = B_1 \cup B_2 \cup \dots \cup B_{p-1} \cup M \qquad (M = S \setminus (B_1 \cup B_2 \cup \dots \cup B_{p-1})).$$

    Vì mỗi tập $$\lvert B_i \rvert$$ chỉ có tối đa $$k$$ phần tử. Nên tập $$M$$ có:

    $$\lvert M \rvert \geqslant n - (p - 1)k = n - m + k \geqslant k.$$

    Áp dụng giả thiết quy nạp, thì tập $$M$$ chứa:

    $$2^{\lvert M \rvert - k + 1} \geqslant 2^{n - m + 1}$$

    tập con phân biệt chia hết cho $$k$$. Do định nghĩa của $$B_1, \dots, B_{p-1}$$, đặt:

    $$S(B_1) = r_1 k, \quad S(B_2) = r_2 k, \quad \dots, \quad S(B_{p-1}) = r_{p-1} k \quad (r_i \in \mathbb{Z}^+, i = 1, 2, \dots, p - 1)$$

    và các $$r_i \not\vdots p, \forall i = 1, 2, \dots, p - 1$$. Đặt $$Q = \{r_1, \dots, r_{p-1}\}$$, theo nhận xét 2, tập:

    $$R = \{S(A) \mid A \subseteq Q\}$$

    chứa một hệ thặng dư đầy đủ modulo $$p$$. Do đó tập tổng của các hợp từ $$B_1, B_2, \dots, B_{p-1}$$ sẽ chứa hệ thặng dư $$\{k, 2k, \dots, pk\} \pmod m$$. Do đó lấy bất kỳ một tập con $$A \subseteq M$$ (khi đó $$S(A) \vdots k$$), luôn tồn tại một tập con $$B$$ lập từ các $$B_i$$ sao cho:

    $$S(B) \equiv -S(A) \pmod m \Rightarrow S(A \cup B) \equiv 0 \pmod m,$$

    tức tập $$A \cup B$$ thỏa mãn. Vì có $$\geqslant 2^{n - m + 1}$$ tập $$A \subseteq M$$ mà $$S(A) \vdots k$$, nên có $$\geqslant 2^{n - m + 1}$$ tập thỏa mãn yêu cầu bài toán.

Tổng hợp các kết quả trên, bài toán được chứng minh hoàn toàn.

Lời giải cho trường hợp $$m = p$$ là một trường hợp riêng cho lời giải $$m$$ tổng quát. Tuy nhiên tác giả vẫn trình bày ở đây, để cho thấy cách làm với $$m$$ tổng quát, dựa vào cách làm với $$m = p$$ nguyên tố.

---

## 4. Bài tập tự luyện

**Bài tập 1 (Bosnia and Herzegovina TST 2012).** Chứng minh rằng với mọi số nguyên tố $$p$$ lẻ, luôn tồn tại số nguyên dương $$m < p$$ và các số nguyên $$x_1, x_2, x_3$$ sao cho:

$$x_1^2 + x_2^2 + x_3^2 = mp.$$

**Bài tập 2.** Cho $$k, n$$ là các số nguyên dương và $$p$$ là số nguyên tố. Chứng minh rằng tồn tại các số nguyên $$a_1, \dots, a_k$$ sao cho:

$$a_1^k + a_2^k + \dots + a_k^k \equiv n \pmod p.$$

**Bài tập 3 (Belarus MO).** Cho số nguyên tố $$p$$ và gọi $$x, y, z \in \{0, 1, 2, \dots, p - 1\}$$ thỏa mãn $$x^2 + y^2 + z^2 \vdots p$$. Gọi $$S(p)$$ là số bộ ba $$(x, y, z)$$ thỏa mãn điều kiện trên. Chứng minh rằng $$S(p) \geqslant 2p - 1$$.

**Bài tập 4 (Ukrainian TST 2007).** Tìm tất cả các số nguyên tố $$p$$, sao cho tồn tại số nguyên $$n$$, để phương trình sau vô nghiệm nguyên $$x^3 + y^3 \equiv n \pmod p$$.

**Bài tập 5 (Tuymaada 2008).** Cho $$250$$ số nguyên dương không vượt quá $$501$$. Chứng minh rằng với mọi số nguyên dương $$t$$, tồn tại bốn số nguyên $$a_1, a_2, a_3, a_4$$ trong $$250$$ số đã cho mà $$a_1 + a_2 + a_3 + a_4 - t \vdots 23$$.

**Bài tập 6.** Cho $$p > 3$$ là số nguyên tố. Tập $$\{1, 2, \dots, p - 1\}$$ được phân hoạch thành $$3$$ tập con rời nhau $$A, B, C$$. Chứng minh rằng tồn tại $$x, y, z$$ lần lượt thuộc ba tập $$A, B, C$$ sao cho $$x + y - z \vdots p$$.

**Bài tập 7 (APMO 2014).** Tìm tất cả các số nguyên dương $$n$$ sao cho với mọi số nguyên $$k$$, tồn tại số nguyên $$a$$ sao cho $$a^3 + a - k \vdots n$$.

**Bài tập 8 (Crux 2013, Vol 39, CC9).** Cho $$k \geqslant 3$$ là số nguyên. Đặt $$n = \frac{k(k + 1)}{2}$$ và $$S$$ là tập con của $$\mathbb{Z}_n$$ có $$\lvert S \rvert = k$$ (hoặc theo đề gốc). Chứng minh rằng $$S + S \neq \mathbb{Z}_n$$.

**Bài tập 9 (IMO 2003 (general)).** Cho $$n$$ là số nguyên dương $$\geqslant 2$$. Cho $$A$$ là một tập con chứa $$n + 1$$ phần tử của tập $$S = \{1, 2, \dots, n^3\}$$. Chứng minh rằng tồn tại $$n$$ phần tử $$t_1, t_2, \dots, t_n$$ trong $$S$$ sao cho các tập:

$$A_j = \{x + t_j \mid x \in A\}, \qquad \forall j = 1, 2, \dots, n$$

đôi một rời nhau.

**Bài tập 10 (USA TSTST 2013).** Cho $$p$$ là số nguyên tố. Cho graph $$G$$ đầy đủ $$1000p$$ đỉnh. Trên mỗi cạnh của graph ta gán một số nguyên. Chứng minh rằng trong $$G$$ tồn tại một chu trình mà tổng các số được đánh trên các cạnh nằm trong chu trình đó chia hết cho $$p$$.

**Bài tập 11 (Romanian TST 2010).** Cho $$X, Y$$ là các tập con hữu hạn của nửa khoảng $$[0, 1)$$ sao cho $$0 \in X \cap Y$$ và không tồn tại $$x \in X, y \in Y$$ sao cho $$x + y = 1$$. Chứng minh rằng tập $$\{x + y - [x + y] : x \in X, y \in Y\}$$ có ít nhất $$\lvert X \rvert + \lvert Y \rvert - 1$$ phần tử.

---

## Tài liệu

1. A. Frimu and M. Teleuca, *Applications of combinatorial Nullstellensatz*, Gazeta Matematică, 2011.
2. O. J. Rødseth, *Sumsets mod p*, lecture notes.
3. M. B. Nathanson, *Additive Number Theory — Inverse Problems and the Geometry of Sumsets*, Springer, 1996.
4. H. Lee, *Combinatorial Number Theory*, lecture notes.
5. Website: http://artofproblemsolving.com.
