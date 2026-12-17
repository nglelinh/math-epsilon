---
layout: epsilon_article
issue_slug: "so-06"
slug: "03-xap-xi-diophantine-voi-do-do-dinh-ly-khintchine"
section: "Toán học hiện đại"
title: "Xấp xỉ Diophantine với độ đo - Định lý Khintchine"
author: "Lý Ngọc Tuệ (Đại học Brandeis, Massachusetts, Mỹ)"
pages: "21–31"
year: 2015
lang: vi
permalink: /epsilon/so-06/xap-xi-diophantine-voi-do-do-dinh-ly-khintchine/
---

## 1. Giới thiệu

Trong phần 1 [5], chúng ta đã có được câu trả lời cho câu hỏi về khả năng xấp xỉ số thực bởi số hữu tỉ qua Định lý Dirichlet:

**Định lý 1.1 (Dirichlet 1948).** *Với mọi số vô tỉ $$x \in \mathbb{R} \setminus \mathbb{Q}$$, tồn tại vô số số hữu tỉ $$\frac{p}{q} \in \mathbb{Q}$$ sao cho:*

$$\left\lvert x - \frac{p}{q} \right\rvert < \frac{1}{q^2}, \tag{1.1}$$

và mở rộng kết quả này ra không gian véc tơ $$\mathbb{R}^n$$ trong phần 2 [6]. Mặt khác, Định lý Dirichlet được chứng minh là tối ưu qua sự tồn tại của các số/véc tơ xấp xỉ kém. Nói một cách khác, với mọi số vô tỉ $$x$$, ta có thể tìm được vô số nghiệm hữu tỉ $$\frac{p}{q}$$ cho bất đẳng thức (1.1). Tuy nhiên, Định lý Dirichlet xét chung tất cả các số vô tỉ, nếu như xét riêng biệt từng số vô tỉ thì hàm xấp xỉ $$\frac{1}{q^2}$$ có thể không phải là tối ưu. Chẳng hạn như các *số Liouville* $$\mathcal{L}$$ được định nghĩa như sau: một số vô tỉ $$x$$ được gọi là một số Liouville $$x \in \mathcal{L}$$ nếu như với mọi $$n \ge 1$$, tồn tại một số hữu tỉ $$\frac{p}{q} \in \mathbb{Q}$$ sao cho:

$$\left\lvert x - \frac{p}{q} \right\rvert < \frac{1}{q^n}. \tag{1.2}$$

Vào năm 1844, nhà toán học Joseph Liouville đã chứng minh rằng tập $$\mathcal{L}$$ không rỗng, và là ví dụ đầu tiên về số siêu việt (transcendental numbers). Lưu ý rằng nếu như $$x \in \mathcal{L}$$ là một số Liouville thì với mọi $$n \ge 1$$, bất đẳng thức (1.2) có vô số nghiệm $$\frac{p}{q} \in \mathbb{Q}$$.

Trong phần này, chúng ta sẽ đưa thêm yếu tố độ đo vào vấn đề về khả năng xấp xỉ số thực bởi số hữu tỉ. Nói một cách cụ thể hơn, nếu như ta thay "Với mọi số" trong Định lý Dirichlet bằng "Với hầu hết mọi số (theo độ đo Lebesgue)" thì ta có thể thay hàm số xấp xỉ $$\frac{1}{q^2}$$ bằng hàm số nào?

Câu hỏi này đã được A. Y. Khintchine trả lời hoàn toàn vào năm 1924 [1] và mở rộng ra cho không gian véc tơ $$\mathbb{R}^n$$ vào năm 1926 [2]. Kết quả này sau đấy đã được A. V. Groshev chứng minh cho không gian ma trận $$M_{m,n}(\mathbb{R})$$ vào năm 1938.

Để giới thiệu kết quả của Khintchine, chúng ta cần một số ký hiệu sau: Hàm số $$\psi$$ được gọi là một *hàm xấp xỉ* nếu như $$\psi : [1, \infty) \to (0, \infty)$$ là một hàm không tăng. Ta gọi số thực $$x \in \mathbb{R}$$ là một số *$$\psi$$-xấp xỉ được* ($$\psi$$-approximable) nếu như tồn tại vô số số hữu tỉ $$\frac{p}{q} \in \mathbb{Q}$$ với $$q > 0$$ sao cho:

$$\left\lvert x - \frac{p}{q} \right\rvert < \frac{\psi(q)}{q}. \tag{1.3}$$

Tập các số $$\psi$$-xấp xỉ được được ký hiệu là $$\mathbf{WA}(\psi)$$.

Định lý Dirichlet trên $$\mathbb{R}$$ có thể được viết lại theo ký hiệu mới này như sau:

$$\text{Nếu như } \psi(q) = \frac{1}{q} \text{ thì } \mathbf{WA}(\psi) = \mathbb{R}.$$

Định lý Khintchine cho tập số thực $$\mathbb{R}$$ được phát biểu như sau:

**Định lý 1.2 (Khintchine 1924).** *Giả sử như $$\psi$$ là một hàm xấp xỉ sao cho $$q\psi(q)$$ là một hàm không tăng, và ký hiệu $$\lambda(E)$$ là độ đo Lebesgue của tập $$E$$.*

*(i) Nếu như chuỗi $$\sum_{n=1}^{\infty} \psi(n)$$ hội tụ thì $$\lambda(\mathbf{WA}(\psi)) = 0$$.*

*(ii) Nếu như chuỗi $$\sum_{n=1}^{\infty} \psi(n)$$ phân kỳ thì $$\lambda(\mathbb{R} \setminus \mathbf{WA}(\psi)) = 0$$.*

Nói một cách khác, nếu như chuỗi $$\sum_{n=1}^{\infty} \psi(n)$$ hội tụ thì với hầu hết tất cả các số thực, bất đẳng thức (1.3) có vô số nghiệm hữu tỉ; còn nếu như chuỗi này phân kỳ, với hầu hết tất cả các số thực, bất đẳng thức (1.3) chỉ có hữu hạn nghiệm hữu tỉ. *(Lưu ý: trong nguyên bản bài báo tác giả viết ngược hai vế ở câu diễn giải này — theo phát biểu của Định lý 1.2, khi chuỗi hội tụ thì $$\lambda(\mathbf{WA}(\psi)) = 0$$, tức hầu hết các số chỉ có hữu hạn nghiệm; khi chuỗi phân kỳ thì $$\lambda(\mathbb{R} \setminus \mathbf{WA}(\psi)) = 0$$, tức hầu hết các số có vô số nghiệm.)*

**Lưu ý 1.3.** Các kết quả dạng như Định lý 1.2 trong lý thuyết xấp xỉ Diophantine thường được gọi là các *Định luật 0-1*.

**Lưu ý 1.4.** Một số hệ quả trực tiếp thú vị của Định lý Khintchine như sau:

(i) Tập các số xấp xỉ kém $$\mathbf{BA}$$ có độ đo Lebesgue bằng 0.

(ii) Với hầu hết mọi số thực $$x$$, bất phương trình:

$$\left\lvert x - \frac{p}{q} \right\rvert < \frac{1}{q^2 \log q}$$

có vô số nghiệm hữu tỉ.

(iii) Với $$\epsilon > 0$$ bất kỳ và với hầu hết mọi số thực $$x$$, bất phương trình:

$$\left\lvert x - \frac{p}{q} \right\rvert < \frac{1}{q^2 (\log q)^{1+\epsilon}}$$

chỉ có hữu hạn nghiệm hữu tỉ.

Trong phần còn lại của bài này, chúng ta sẽ giới thiệu tóm tắt về độ đo Lebesgue, và công cụ chính để chứng minh Định lý 1.2: Bổ đề Borel-Cantelli trong lý thuyết xác suất và liên phân số.

## 2. Phần hội tụ của Định lý Khintchine

Có rất nhiều tài liệu tham khảo cho phần này. Ở đây chúng tôi chỉ giới thiệu một số định nghĩa và tính chất cơ bản để dẫn đến Bổ đề Borel-Cantelli.

### 2.1. Độ đo Lebesgue

Độ đo Lebesgue trên không gian $$\mathbb{R}^n$$ là mở rộng của khái niệm độ dài ($$n = 1$$), diện tích ($$n = 2$$), và thể tích ($$n \ge 3$$). Trên $$\mathbb{R}$$, các đoạn thẳng $$(a, b)$$ là thước đo cơ bản để đo độ dài của một tập hợp, và độ đo đoạn $$(a, b)$$ được định nghĩa bởi: $$\lambda((a, b)) := b - a$$. Độ đo (ngoài) của một tập $$E \subseteq \mathbb{R}$$ bất kỳ được xây dựng bằng cách sử dụng một số đếm được các đoạn thẳng để phủ lên tập $$E$$ với tổng độ dài càng nhỏ càng tốt:

$$\lambda(E) := \inf\left\{\sum_{i=1}^{\infty} \lambda(I_i) : E \subseteq \bigcup_{i=1}^{\infty} I_i \text{ với } I_i \text{ là các đoạn thẳng}\right\}.$$

Một tập con $$E \subseteq \mathbb{R}$$ được gọi là một *tập đo được* nếu như với mọi $$A \subseteq \mathbb{R}$$:

$$\lambda(A) = \lambda(A \cap E) + \lambda(A \cap (\mathbb{R} \setminus E)).$$

Tập các tập đo được tạo thành một *$$\sigma$$-đại số* thỏa mãn các tính chất sau:

($$\sigma 1$$) Tập rỗng $$\emptyset$$ và $$\mathbb{R}$$ là các tập đo được.

($$\sigma 2$$) Nếu như $$E$$ là một tập đo được thì phần bù $$\mathbb{R} \setminus E$$ cũng là một tập đo được.

($$\sigma 3$$) Nếu như $$A_1, A_2, \dots$$ là các tập đo được thì $$\bigcup_{i=1}^{\infty} A_i$$ cũng là một tập đo được.

Độ đo Lebesgue trên các tập đo được thỏa mãn các tính chất sau:

(M0) $$\lambda(\emptyset) = 0$$.

(M1) Nếu như $$A \subseteq B$$ là 2 tập đo được thì $$\lambda(A) \le \lambda(B)$$.

(M2) Nếu như $$A_1, A_2, \dots$$ là một dãy các tập đo được rời nhau từng cặp thì:

$$\lambda\left(\bigcup_{i=1}^{\infty} A_i\right) = \sum_{i=1}^{\infty} \lambda(A_i).$$

**Lưu ý 2.1.** Áp dụng Tiên đề chọn (Axiom of Choice), ta có thể xây dựng được tập con của $$\mathbb{R}$$ không đo được chẳng hạn như tập Vitaly hoặc tập Bernstein. Tập không đo được dẫn đến một số nghịch lý như nghịch lý Banach-Tarski. Mặt khác, nếu như ta bỏ Tiên đề chọn, Solovay [4] chứng minh rằng tồn tại một mô hình của tập số thực mà trong đó, mọi tập con đều là tập đo được.

**Lưu ý 2.2.** Ta nói một tính chất $$P$$ thỏa mãn với hầu hết mọi số $$x$$, nếu như tập $$\{x \in \mathbb{R} : x \text{ không thỏa mãn tính chất } P\}$$ có độ đo Lebesgue bằng 0.

**Bài tập 2.3.** Chứng minh rằng $$\lambda([a, b]) = b - a$$.

**Bài tập 2.4.** Chứng minh rằng nếu $$E \subseteq \mathbb{R}$$ là một tập đếm được thì $$\lambda(E) = 0$$.

**Bài tập 2.5.** Tìm độ đo Lebesgue của tập Cantor:

$$\mathcal{C} := \left\{x \in [0, 1] : x = \sum_{i=1}^{\infty} \frac{a_i}{3^i}, a_i \in \{0, 2\}\right\}.$$

**Bài tập 2.6.** Tìm độ đo Lebesgue của tập Liouville $$\mathcal{L}$$.

### 2.2. Tập limsup và Bổ đề Borel-Cantelli

Gọi $$X$$ là một không gian bất kỳ. Một họ $$\mathscr{B}$$ các tập con của $$X$$ thỏa mãn các tính chất tương tự như ($$\sigma 1$$)–($$\sigma 3$$) được gọi là một *$$\sigma$$-đại số của các tập đo được trên $$X$$*. Một hàm không âm $$\mu : \mathscr{B} \to \mathbb{R}_{\ge 0}$$ thỏa mãn các tính chất như M(0)–M(2) được gọi là một *độ đo trên $$X$$*. Bộ 3 $$(X, \mathscr{B}, \mu)$$ được gọi là một *không gian đo*.

Nếu như $$0 < \mu(X) < \infty$$, ta có thể thay độ đo $$\mu$$ bằng độ đo $$\mu'(E) = \frac{\mu(E)}{\mu(X)}$$ để cho $$\mu'(X) = 1$$. Không gian đo $$(X, \mathscr{B}, \mu)$$ với $$\mu(X) = 1$$ được gọi là một *không gian xác suất*. Trong lý thuyết xác suất, các tập đo được $$E \in \mathscr{B}$$ tương ứng với các sự kiện, và độ đo $$\mu(E)$$ của $$E$$ tương ứng với xác suất để sự kiện $$E$$ xảy ra.

Với một dãy các tập con $$E_1, E_2, \dots$$ của $$X$$, ta định nghĩa tập limsup của dãy này như sau:

$$\limsup_{n \to \infty} E_n := \bigcap_{n=1}^{\infty} \bigcup_{k=n}^{\infty} E_k = \{x \in X : \text{có vô số } i\text{'s sao cho } x \in E_i\}.$$

Nói cách khác, nếu như $$E = \limsup_{n \to \infty} E_n$$ là sự kiện "có vô số sự kiện $$E_n$$ xảy ra". Bổ đề Borel–Cantelli có thể được phát biểu như sau:

**Bổ đề 2.7 (Bổ đề Borel-Cantelli).** *Cho $$(X, \mathscr{B}, \mu)$$ là một không gian xác suất, và $$E_1, E_2, \dots, \in \mathscr{B}$$ là các sự kiện. Nếu như chuỗi $$\sum_{n=1}^{\infty} \mu(E_n)$$ hội tụ, thì:*

$$\mu\left(\limsup_{n \to \infty} E_n\right) = 0.$$

**Bài tập 2.8.** Chứng minh Bổ đề 2.7.

**Bài tập 2.9.** Tìm phản ví dụ cho mệnh đề đảo của Bổ đề 2.7.

Trở lại với Định lý Khintchine, để áp dụng được Bổ đề Borel-Cantelli, ta cần có một không gian xác suất, và biểu diễn tập có số $$\psi$$-xấp xỉ được $$\mathbf{WA}(\psi)$$ dưới dạng một tập limsup.

**Bài tập 2.10.** Chứng minh rằng $$x \in \mathbf{WA}(\psi)$$ khi và chỉ khi $$x + 1 \in \mathbf{WA}(\psi)$$.

Áp dụng bài tập trên, để chứng minh Định lý Khintchine, ta chỉ cần tập trung vào các số nằm trong đoạn $$[0, 1)$$. Giới hạn độ đo Lebesgue trên đoạn $$[0, 1)$$ sẽ cho ta một không gian xác suất.

Đặt

$$E_n = \left\{x \in \mathbb{R} : \left\lvert x - \frac{p}{n} \right\rvert < \frac{\psi(n)}{n}\right\},$$

ta có thể biểu diễn tập $$\mathbf{WA}(\psi)$$ dưới dạng một tập limsup như sau:

$$\mathbf{WA}(\psi) = \limsup_{n \to \infty} E_n.$$

**Bài tập 2.11.** Tìm độ đo Lebesgue của $$E_n \cap [0, 1]$$ (tập này chỉ bao gồm hữu hạn các đoạn thẳng).

**Bài tập 2.12.** Chứng minh rằng nếu như chuỗi $$\sum_{n=1}^{\infty} \psi(n)$$ hội tụ thì chuỗi $$\sum_{n=1}^{\infty} \lambda(E_n \cap [0, 1))$$ hội tụ.

Áp dụng Bài tập 2.10 và Bổ đề Borel-Cantelli, ta có được phần hội tụ của Định lý Khintchine.

## 3. Phần phân kỳ của Định lý Khintchine

Để chứng minh phần phân kỳ của Định lý 1.2, chúng ta sẽ sử dụng công cụ tốt nhất cho xấp xỉ mà ta có được trên tập số thực: liên phân số.

### 3.1. Một số điều cơ bản của Liên phân số

Nhắc lại trong phần 1 [5], chúng ta gọi một liên phân số hữu hạn có độ dài $$(n + 1)$$ là một biểu thức có dạng:

$$[a_0; a_1, \dots, a_n] := a_0 + \cfrac{1}{a_1 + \cfrac{1}{\ddots + \cfrac{1}{a_n}}}$$

với một dãy số thực hữu hạn $$a_0 \in \mathbb{R}, a_1, \dots, a_n \in \mathbb{R} \setminus \{0\}$$.

Khi $$a_0 \in \mathbb{Z}, a_1, \dots, a_n \in \mathbb{N}$$, ta gọi biểu thức trên là một *liên phân số đơn hữu hạn*. Với mọi dãy $$a_0 \in \mathbb{Z}, a_1, a_2, \dots \in \mathbb{N}$$, dãy các liên phân số đơn hữu hạn $$[a_0; a_1, \dots, a_n]$$ là một dãy hội tụ khi $$n \to \infty$$, và ta ký hiệu giới hạn này là:

$$[a_0; a_1, \dots] := \lim_{n \to \infty} [a_0; a_1, \dots, a_n].$$

Mỗi số vô tỉ $$x \in \mathbb{R} \setminus \mathbb{Q}$$ có thể được biểu diễn duy nhất dưới dạng một liên phân số đơn vô hạn:

$$x = [a_0; a_1, \dots].$$

Với cách biểu diễn như trên, phân số hội tụ thứ $$n$$ của $$x$$ là:

$$\frac{p_n}{q_n} = \frac{p_n(x)}{q_n(x)} = [a_0; a_1, \dots, a_n],$$

với $$\frac{p_n}{q_n}$$ ở dạng tối giản.

Đặt $$x_{n+1} = [a_{n+1}; a_{n+2}, \dots]$$, chúng ta có được công thức sau:

**Bổ đề 3.1.** *Với mọi $$n \ge 0$$:*

$$x = \frac{x_{n+1} p_n + p_{n-1}}{x_{n+1} q_n + q_{n-1}}.$$

Tuy trông có vẻ phức tạp, nhưng biểu diễn số thực bằng liên phân số có tính chất sau giống với biểu diễn các số trong hệ thập phân:

**Bổ đề 3.2.** *Giả sử như $$x = [a_0; a_1, \dots]$$ và $$y = [b_0; b_1, \dots]$$.*

$$\frac{p_n}{q_n} < y < \frac{p_n + p_{n-1}}{q_n + q_{n-1}} \quad \text{khi và chỉ khi } b_0 = a_0, \dots, b_n = a_n.$$

*Hay nói một cách khác, tập các số có biểu diễn liên phân số có phần đầu cố định*

$$J(a_0, a_1, \dots, a_n) := \{y = [a_0; a_1, \dots, a_n, r] : r \in \mathbb{R}, r \ge 1\}$$

*là một đoạn thẳng:*

$$J(a_0, a_1, \dots, a_n) = \left(\frac{p_n}{q_n}, \frac{p_n + p_{n-1}}{q_n + q_{n-1}}\right),$$

*và $$J(a_0, \dots, a_n) \cap J(b_0, \dots, b_n) \neq \emptyset$$ khi và chỉ khi $$b_0 = a_0, \dots, b_n = a_n$$.*

**Bài tập 3.3.** Chứng minh Bổ đề 3.2.

**Bổ đề 3.4.** *Với ký hiệu như trên, với mọi $$a_0 \in \mathbb{Z}, a_1, \dots, a_n, k \in \mathbb{N}$$:*

$$\frac{1}{3k^2} < \frac{\lambda(J(a_0, \dots, a_n, k))}{\lambda(J(a_0, \dots, a_n))} < \frac{2}{k^2}.$$

*Chứng minh.* Áp dụng Bổ đề 3.1 và 3.2, và đẳng thức:

$$p_n q_{n-1} - p_{n-1} q_n = (-1)^n,$$

ta có được:

$$\begin{aligned}
\lambda(J(a_0, \dots, a_n)) &= \left\lvert \frac{p_n}{q_n} - \frac{p_n + p_{n-1}}{q_n + q_{n-1}} \right\rvert \\
&= \frac{1}{q_n(q_n + q_{n-1})} \\
&= \frac{1}{q_n^2 \left(1 + \frac{q_{n-1}}{q_n}\right)}.
\end{aligned}$$

$$\begin{aligned}
\lambda(J(a_0, \dots, a_n, k)) &= \left\lvert \frac{p_n k + p_{n-1}}{q_n k + q_{n-1}} - \frac{p_n(k + 1) + p_{n-1}}{q_n(k + 1) + q_{n-1}} \right\rvert \\
&= \frac{1}{(q_n k + q_{n-1})(q_n(k + 1) + q_{n-1})} \\
&= \frac{1}{q_n^2 k^2 \left(1 + \frac{q_{n-1}}{k q_n}\right)\left(1 + \frac{1}{k} + \frac{q_{n-1}}{k q_n}\right)}.
\end{aligned}$$

Lưu ý rằng $$\frac{q_{n-1}}{k q_k} \le \frac{q_{n-1}}{q_k} < 1$$. $$\square$$

### 3.2. Định luật 0-1 của Liên phân số

Vận dụng một số tính chất cơ bản của liên phân số ở trên, chúng ta sẽ chứng minh một Định luật 0-1 của Liên phân số. Định luật này là một trong 2 bổ đề quan trọng dùng để chứng minh phần phân kỳ của Định lý Khintchine.

**Định lý 3.5.** *Giả sử như $$f(n)$$ là một hàm số dương bất kỳ, đặt:*

$$F_n = \{x = [a_0; a_1, \dots] : a_n \ge f(n)\}.$$

*(i) Nếu như chuỗi $$\sum_{n=1}^{\infty} \frac{1}{f(n)}$$ hội tụ thì $$\lambda\left(\limsup_{n \to \infty} F_n\right) = 0$$.*

*(ii) Nếu như chuỗi $$\sum_{n=1}^{\infty} \frac{1}{f(n)}$$ phân kỳ thì $$\lambda\left(\mathbb{R} \setminus \limsup_{n \to \infty} F_n\right) = 0$$.*

*Chứng minh.* Chúng ta sẽ chứng minh phần phân kỳ, còn phần hội tụ để dành làm bài tập dành cho độc giả. Lưu ý rằng trong cả 2 trường hợp, chúng ta có thể giới hạn các số $$x \in [0, 1)$$.

Xét một dãy $$a_1, \dots, a_{m+n}$$ bất kỳ sao cho với $$1 \le i \le n$$:

$$a_{m+i} \le f(m + i).$$

Ta có được:

$$\begin{aligned}
\lambda\left(\bigcup_{k \ge f(m+n+1)} J(0, a_1, \dots, a_{m+n}, k)\right) &= \sum_{k \ge f(m+n+1)} \lambda(J(0, a_1, \dots, a_{m+n}, k)) && \text{(Bổ đề 3.2)} \\
&> \frac{1}{3} \lambda(J(0, a_1, \dots, a_{m+n})) \sum_{k \ge f(m+n+1)} \frac{1}{k^2} && \text{(Bổ đề 3.4)} \\
&> \frac{1}{3} \lambda(J(0, a_1, \dots, a_{m+n})) \int_{f(m+n+1)+1}^{\infty} \frac{dx}{x^2} \\
&= \frac{1}{3(f(m + n + 1) + 1)} \lambda(J(0, a_1, \dots, a_{m+n})).
\end{aligned}$$

Mặt khác,

$$J(0, a_1, \dots, a_{m+n}) = \bigcup_{k=1}^{\infty} J(0, a_1, \dots, a_{m+n}, k).$$

Từ đó ta suy ra:

$$\lambda\left(\bigcup_{k < f(m+n+1)} J(0, a_1, \dots, a_{m+n}, k)\right) < \left(1 - \frac{1}{3(f(m + n + 1) + 1)}\right) \lambda(J(0, a_1, \dots, a_{m+n})).$$

Đặt

$$E_{m,n} = \bigcup_{\substack{(a_1, \dots, a_{m+n}) \in \mathbb{N}^{m+n} \\ a_{m+i} < f(m+i),\, 1 \le i \le n}} J(0, a_1, \dots, a_{m+n}),$$

bất đẳng thức trên cho ta:

$$\lambda(E_{m,n+1}) < \left(1 - \frac{1}{3(f(m + n + 1) + 1)}\right) \lambda(E_{m,n}).$$

Lần lượt áp dụng bất đẳng thức này, ta có được:

$$\begin{aligned}
\lambda(E_{m,n}) &< E_{m,1} \prod_{i=2}^{n} \left(1 - \frac{1}{3(f(m + i) + 1)}\right) \\
&< E_{m,1} \exp\left(-\sum_{i=2}^{n} \frac{1}{3(f(m + i) + 1)}\right) \qquad (1 + x < e^x)
\end{aligned}$$

**Bài tập 3.6.** Chứng minh rằng chuỗi $$\sum_{n=1}^{\infty} \frac{1}{f(n)}$$ phân kỳ ($$\to \infty$$) dẫn đến chuỗi

$$\sum_{i=2}^{n} \frac{1}{3(f(m + i) + 1)}$$

phân kỳ ($$\to \infty$$) với mọi $$m$$.

Vì vậy, vế phải hội tụ về 0 khi $$n$$ tiến đến $$+\infty$$, và với mọi $$m, n$$, ta có được:

$$\lambda(E_{m,n}) = 0.$$

Lưu ý rằng $$[0, 1) \setminus \bigcup_{n=m+1}^{\infty} F_n = \bigcup_{n=1}^{\infty} E_{m,n}$$,

$$\begin{aligned}
\lambda\left([0, 1) \setminus \limsup_{m \to \infty} F_m\right) &= \lambda\left([0, 1) \setminus \bigcap_{m=1}^{\infty} \bigcup_{n=m}^{\infty} F_n\right) \\
&= \lambda\left(\bigcup_{m=0}^{\infty} \left([0, 1) \setminus \bigcup_{n=m+1}^{\infty} F_n\right)\right) \\
&= \lambda\left(\bigcup_{m=0}^{\infty} \bigcup_{n=1}^{\infty} E_{m,n}\right) \\
&\le \sum_{m=0}^{\infty} \sum_{n=1}^{\infty} \lambda(E_{m,n}) = 0. \qquad \square
\end{aligned}$$

**Bài tập 3.7.** Chứng minh rằng:

$$\lambda\left(\bigcup_{k \ge f(n+1)} J(a_0, \dots, a_n, k)\right) < \frac{4}{f(n + 1)} \lambda(J(a_0, \dots, a_n)).$$

**Bài tập 3.8.** Áp dụng bài tập 3.7 để chứng minh rằng

$$\lambda(F_{n+1} \cap [0, 1)) < \frac{4}{f(n + 1)}.$$

Và từ đó suy ra phần hội tụ của Định lý 3.5.

### 3.3. Chứng minh phần phân kỳ của Định lý Khintchine

**Bổ đề 3.9.** *Tồn tại một hằng số tuyệt đối $$C > 0$$ sao cho với hầu hết mọi số $$x = [a_0; a_1, \dots]$$, tồn tại $$N > 0$$ sao cho với mọi $$n \ge N$$,*

$$q_n < e^{Cn}.$$

*Chứng minh.* Đặt

$$E_n(g) = \bigcup_{a_1 a_2 \dots a_n \ge g} J(0, a_1, \dots, a_n).$$

Vì

$$\lambda(J(0, a_1, \dots, a_n)) = \left\lvert \frac{p_n}{q_n} - \frac{p_n + p_{n-1}}{q_n + q_{n-1}} \right\rvert = \frac{1}{q_n(q_n + q_{n-1})} < \frac{1}{q_n^2} < \frac{1}{(a_1 a_2 \dots a_n)^2}$$

ta có được cận trên cho độ đo của $$E_n(g)$$:

$$\lambda(E_n(g)) < \sum_{a_1 a_2 \dots a_n \ge g} \frac{1}{(a_1 a_2 \dots a_n)^2}.$$

Tích ở bên tay phải có thể bị chặn bởi tích phân như sau:

$$\begin{aligned}
\prod_{i=1}^{n} \frac{1}{a_i^2} &= \prod_{i=1}^{n} \left(1 + \frac{1}{a_i}\right) \frac{1}{a_i(a_i + 1)} \\
&\le 2^n \prod_{i=1}^{n} \frac{1}{a_i(a_i + 1)} \\
&= 2^n \prod_{i=1}^{n} \int_{a_i}^{a_i + 1} \frac{dx_i}{x_i^2} \\
&= 2^n \int_{a_1}^{a_1 + 1} \int_{a_2}^{a_2 + 1} \cdots \int_{a_n}^{a_n + 1} \frac{dx_1 dx_2 \dots dx_n}{x_1^2 x_2^2 \dots x_n^2}
\end{aligned}$$

Gọi $$I_n(g)$$ là tích phân:

$$\int \int \cdots \int \frac{dx_1 dx_2 \dots dx_n}{x_1^2 x_2^2 \dots x_n^2}$$

trên miền:

$$x_1, \dots, x_n \ge 1, \quad \text{và} \quad x_1 x_2 \dots x_n \ge g,$$

ta có được:

$$\lambda(E_n(g)) < 2^n I_n(g).$$

**Bài tập 3.10.** Chứng minh rằng khi $$g \le 1$$, $$I_n(g) = 1$$.

**Bài tập 3.11.** Chứng minh rằng khi $$g > 1$$,

$$I_n(g) = \frac{1}{g} \sum_{i=0}^{n-1} \frac{(\ln g)^i}{i!}.$$

Đặt $$g = e^{An}$$, với một hằng số $$A > 1$$ bất kì, ta có được:

$$\begin{aligned}
\lambda(E_n(e^{An})) &< e^{n(\ln 2 - A)} \sum_{i=0}^{n-1} \frac{(An)^i}{i!} \\
&< e^{n(\ln 2 - A)} n \frac{(An)^n}{n!} \\
&< B e^{n(\ln 2 - A)} \frac{n (An)^n}{n^n e^{-n} \sqrt{n}} \qquad \text{(công thức Stirling)} \\
&< B' \sqrt{n} e^{-n(A - \ln A - \ln 2 - 1)}.
\end{aligned}$$

Với $$A$$ đủ lớn,

$$A - \ln A - \ln 2 - 1 > 0,$$

và khi đó, chuỗi $$\sum_{n=1}^{\infty} \lambda(E_n(e^{An}))$$ hội tụ. Theo Bổ đề Borel-Cantelli, với hầu hết mọi số $$x$$ trong đoạn $$[0, 1)$$, $$x$$ chỉ nằm trong hữu hạn các tập $$E_n(e^{An})$$. Hay nói một cách khác, với hầu hết mọi số trong khoảng $$[0, 1)$$, với mọi $$n$$ đủ lớn,

$$a_1 a_2 \dots a_n < e^{An}.$$

Khi đó,

$$q_n = a_n q_{n-1} + q_{n-2} < 2 a_n q_{n-1} < \dots < 2^n a_n a_{n-1} \dots a_1 < 2^n e^{An} = e^{Cn}$$

với $$C = A + \ln 2$$. $$\square$$

*Chứng minh Định lý Khintchine.* Giả sử như chuỗi $$\sum_{n=1}^{\infty} \psi(n)$$ phân kỳ, đặt:

$$f(x) = e^{Cx} \psi(e^{Cx}),$$

với $$C$$ là hằng số có được từ Bổ đề 3.9. Tích phân:

$$\int_a^b f(x) dx = \frac{1}{C} \int_{Ca}^{Cb} \psi(u) du$$

với $$0 < a < b$$ tiến đến vô cùng khi $$b \to \infty$$, và vì hàm $$f(x)$$ không tăng theo giả thuyết, ta có được chuỗi $$\sum_{n=1}^{\infty} f(n)$$ phân kỳ.

Áp dụng Định lý 3.5, với hầu hết mọi số $$x = [a_0; a_1, \dots]$$, tồn tại vô số chỉ số $$n$$ sao cho:

$$a_{n+1} \ge \frac{1}{f(n)}.$$

Từ đó suy ra:

$$\left\lvert x - \frac{p_n}{q_n} \right\rvert \le \frac{1}{q_n q_{n+1}} \le \frac{1}{a_{n+1} q_n^2} \le \frac{f(n)}{q_n^2}$$

Theo Bổ đề 3.9, với hầu hết mọi số $$x = [a_0; a_1, \dots]$$ và với mọi $$n$$ đủ lớn,

$$q_n < e^{Cn} \iff n > \frac{\ln q_n}{C}.$$

Vì vậy, ta có được, hầu hết mọi $$x = [a_0; a_1, \dots]$$, tồn tại vô số chỉ số $$n$$ sao cho:

$$\left\lvert x - \frac{p_n}{q_n} \right\rvert \le \frac{f(n)}{q_n^2} \le \frac{f\left(\frac{\ln q_n}{C}\right)}{q_n^2} = \frac{\psi(q_n)}{q_n},$$

tức là $$x \in \mathbf{WA}(\psi)$$. $$\square$$

## Tài liệu tham khảo

1. A. Y. Khintchine, *Einige Sätze über Kettenbrüche, mit Anwendungen auf die Theorie der Diophantischen Approximationen*, Math. Ann. **92** (1924), pp. 115–125.
2. A. Y. Khintchine, *Zur metrischen Theorie der Diophantischen Approximationen*, Math. Zeitschrift **24** (1926), pp. 706–713.
3. A. Y. Khintchine, *Continued Fractions* (1935).
4. R. M. Solovay, *A model of set-theory in which every set of reals is Lebesgue measurable*, Ann. of Math. **92** (1970), pp. 1–56.
5. Lý Ngọc Tuệ, *Xấp xỉ Diophantine trên $$\mathbb{R}$$ và Liên phân số*, Epsilon **4**, (2015).
6. Lý Ngọc Tuệ, *Xấp xỉ Diophantine trên $$\mathbb{R}^n$$ - Quy tắc Dirichlet và Hình học của số*, Epsilon **5**, (2015).
