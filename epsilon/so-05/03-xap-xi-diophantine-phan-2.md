---
layout: epsilon_article
issue_slug: "so-05"
slug: "03-xap-xi-diophantine-phan-2"
section: "Toán học hiện đại"
title: "Xấp xỉ Diophantine trên R^n - Phần 2: Quy tắc Dirichlet và hình học của các số"
author: "Lý Ngọc Tuệ"
pages: "15–24"
year: 2015
lang: vi
permalink: /epsilon/so-05/xap-xi-diophantine-phan-2/
---

*Lý Ngọc Tuệ – Đại học Brandeis, Massachusetts, Mỹ*

## 1. Định lý Dirichlet

Trong phần trước [11], với công cụ chính là liên phân số, chúng ta đã có được câu trả lời cho câu hỏi: "Các số hữu tỉ có thể xấp xỉ các số vô tỉ tốt đến thế nào?" qua định lý sau của Euler:

**Định lý 1.1 (Euler 1748 [4]).** Với mọi số vô tỉ $$x \in \mathbb{R} \setminus \mathbb{Q}$$, tồn tại vô số số hữu tỉ $$\frac{p}{q} \in \mathbb{Q}$$ với $$q > 0$$ sao cho:

$$\left\lvert x - \frac{p}{q} \right\rvert < \frac{1}{q^2}. \qquad (1.1)$$

Tuy nhiên, cho đến tận bây giờ vẫn chưa có được một cách xây dựng liên phân số trong không gian nhiều chiều $$\mathbb{R}^n$$ có đầy đủ các tính chất để có thể trả lời câu hỏi về khả năng xấp xỉ các véc tơ trên $$\mathbb{R}^n$$ bằng các véc tơ hữu tỉ $$\mathbb{Q}^n$$. Phải đến gần 100 năm sau, Định lý 1.1 mới được mở rộng lên $$\mathbb{R}^n$$ bởi nhà toán học Peter Gustav Lejeune Dirichlet. Kết quả này được xem như là xuất phát điểm cho lý thuyết xấp xỉ Diophantine phát triển. Vì thế nên Định lý 1.1 vẫn thường được gọi là Định lý Dirichlet (trên $$\mathbb{R}$$).

Trên không gian véc tơ $$\mathbb{R}^n$$, giá trị tuyệt đối trên $$\mathbb{R}$$ trong bất đẳng thức (1.1) sẽ được thay thế bởi sup norm:

$$\|\vec{x}\| := \max\{\lvert x_1 \rvert, \dots, \lvert x_n \rvert\} \quad \text{với } \vec{x} = (x_1, \dots, x_n) \in \mathbb{R}^n.$$

Lưu ý rằng sup norm tương đương với Euclidean norm:

$$\|\vec{x}\|_2 := \sqrt{\vec{x} \cdot \vec{x}} = \sqrt{x_1^2 + x_2^2 + \dots + x_n^2}$$

vẫn thường dùng để định nghĩa khoảng cách trên $$\mathbb{R}^n$$ như sau:

$$\|\vec{x}\|_2 \le \|\vec{x}\| \le \sqrt{n} \cdot \|\vec{x}\|_2.$$

Định lý Dirichlet cho $$\mathbb{R}^n$$ có thể được phát biểu như sau:

**Định lý 1.2 (Dirichlet 1842 [3]).** Với mọi véc tơ $$\vec{x} \in \mathbb{R}^n \setminus \mathbb{Q}^n$$, tồn tại vô số véc tơ hữu tỉ $$\frac{\vec{p}}{q} = \left(\frac{p_1}{q}, \frac{p_2}{q}, \dots, \frac{p_n}{q}\right) \in \mathbb{Q}^n$$ với $$\vec{p} \in \mathbb{Z}^n$$ và $$q \in \mathbb{Z}$$, $$q \neq 0$$, sao cho:

$$\left\| \vec{x} - \frac{\vec{p}}{q} \right\| < \frac{1}{\lvert q \rvert^{1 + \frac{1}{n}}}. \qquad (1.2)$$

Dirichlet chứng minh Định lý 1.2 thông qua Định lý sau:

**Định lý 1.3 (Dirichlet 1842 [3]).** Với mọi $$Q \ge 1$$ và với mọi $$\vec{x} \in \mathbb{R}^n$$, tồn tại $$\vec{p} \in \mathbb{Z}^n$$ và $$q \in \mathbb{Z}$$, $$0 < \lvert q \rvert \le Q^n$$ sao cho:

$$\|q\vec{x} - \vec{p}\| < \frac{1}{Q}. \qquad (1.3)$$

*Chứng minh Định lý 1.2 dựa vào Định lý 1.3.* Với mỗi $$Q \ge 1$$ cố định, áp dụng Định lý 1.3, ta có thể tìm được $$\vec{p} \in \mathbb{Z}^n$$ và $$q \in \mathbb{Z}$$, $$0 < \lvert q \rvert \le Q^n$$ sao cho:

$$\left\| \vec{x} - \frac{\vec{p}}{q} \right\| = \frac{\|q\vec{x} - \vec{p}\|}{\lvert q \rvert} < \frac{1}{Q \lvert q \rvert} \le \frac{1}{\lvert q \rvert^{1 + \frac{1}{n}}}.$$

Vì $$\vec{x} \notin \mathbb{Q}^n$$, $$\left\| \vec{x} - \frac{\vec{p}}{q} \right\| \neq 0$$, nên với $$Q' > 0$$ sao cho

$$\frac{1}{Q'} < \left\| \vec{x} - \frac{\vec{p}}{q} \right\|,$$

$$\vec{p}'$$ và $$q'$$ tìm được theo Định lý 1.3 tương ứng với $$Q'$$ thỏa mãn điều kiện:

$$\left\| \vec{x} - \frac{\vec{p}'}{q'} \right\| < \frac{1}{Q' \lvert q' \rvert} \le \frac{1}{Q'} < \left\| \vec{x} - \frac{\vec{p}}{q} \right\|.$$

Điều này dẫn đến:

$$\frac{\vec{p}}{q} \neq \frac{\vec{p}'}{q'}.$$

Vì vậy, khi $$Q \to \infty$$, ta sẽ có được vô số $$\frac{\vec{p}}{q}$$ khác nhau thỏa mãn (1.2). $$\square$$

**Lưu ý 1.4.** Định lý 1.3 còn được gọi là *Định lý Dirichlet mạnh* và Định lý 1.2 còn được gọi là *Định lý Dirichlet yếu*.

Để chứng minh Định lý 1.3, Dirichlet sử dụng quy tắc nhốt thỏ vào chuồng (Dirichlet gọi là Nguyên tắc ngăn kéo - *Schubfachprinzip*), hay còn gọi là nguyên lý Dirichlet như sau:

**Nguyên lý Dirichlet.** Nếu như chúng ta có $$k$$ con thỏ bị nhốt trong $$l$$ cái chuồng, và $$k > l$$, thì sẽ có một chuồng có ít nhất $$2$$ con thỏ.

**Lưu ý 1.5.** Nguyên tắc trên đã được biết đến bởi các nhà toán học trước Dirichlet (ss. [8]), nhưng bài báo của Dirichlet là lần đầu tiên nguyên tắc này được áp dụng vào chứng minh một kết quả quan trọng trong toán, nên nó đã được gắn với tên của ông.

Để minh họa ý tưởng chính, chúng ta sẽ chứng minh Định lý 1.3 cho trường hợp $$n = 1$$ như sau:

*Chứng minh Định lý 1.3 với $$n = 1$$.* Với mỗi số thực $$x \in \mathbb{R}$$, chúng ta sử dụng ký hiệu phần nguyên và phần thập phân của $$x$$ như sau:

$$\lfloor x \rfloor := \max\{a \in \mathbb{Z} : a \le x\} \quad \text{và} \quad \{x\} := x - \lfloor x \rfloor.$$

Không mất tính tổng quát, ta có thể giả sử như $$Q$$ là một số nguyên dương (thay $$Q$$ bởi $$\lfloor Q \rfloor$$ nếu cần), và chia đoạn $$[0, 1)$$ ra thành $$Q$$ đoạn:

$$\left[0, \frac{1}{Q}\right), \left[\frac{1}{Q}, \frac{2}{Q}\right), \dots, \left[\frac{Q-1}{Q}, 1\right),$$

mỗi đoạn có độ dài $$\frac{1}{Q}$$.

Xét $$Q + 1$$ số thực $$0, \{x\}, \{2x\}, \dots, \{Qx\}$$. Vì $$Q + 1 > Q$$, theo Nguyên lý Dirichlet, tồn tại một đoạn $$\left[\frac{a}{Q}, \frac{a+1}{Q}\right)$$, $$0 \le a < Q$$ và $$0 \le q_1, q_2 \le Q$$, $$q_1 \neq q_2$$ sao cho:

$$\{q_1 x\}, \{q_2 x\} \in \left[\frac{a}{Q}, \frac{a+1}{Q}\right).$$

Vậy nếu đặt $$p_1 = \lfloor q_1 x \rfloor$$, $$p_2 = \lfloor q_2 x \rfloor$$, ta sẽ có được:

$$\lvert (q_1 x - p_1) - (q_2 x - p_2) \rvert = \lvert \{q_1 x\} - \{q_2 x\} \rvert < \frac{1}{Q}.$$

Và (1.3) sẽ thỏa mãn với $$q = q_1 - q_2$$ và $$p = p_1 - p_2$$. $$\square$$

Chứng minh trên có thể dễ dàng mở rộng ra cho $$n \ge 1$$ bất kỳ như sau:

*Chứng minh Định lý 1.3 với $$n \ge 1$$.* Tương tự như trên, ta có thể giả sử rằng $$Q > 0$$ là một số nguyên dương. Chia hình hộp vuông $$[0, 1)^n$$ ra thành $$Q^n$$ hình hộp vuông nhỏ hơn có độ dài mỗi cạnh bằng $$\frac{1}{Q}$$:

$$\left[\frac{a_1}{Q}, \frac{a_1+1}{Q}\right) \times \dots \times \left[\frac{a_n}{Q}, \frac{a_n+1}{Q}\right) \quad \text{với } 0 \le a_1, \dots, a_n < Q. \qquad (1.4)$$

Và xét $$Q^n + 1$$ véc tơ dạng:

$$0, (\{x_1\}, \dots, \{x_n\}), (\{2x_1\}, \dots, \{2x_n\}), \dots, (\{Q^n x_1\}, \dots, \{Q^n x_n\}).$$

Theo Nguyên lý Dirichlet, ta sẽ tìm được 2 véc tơ cùng nằm trong một hộp vuông nhỏ (1.4). Và lập luận tương tự như ở trên, ta có thể tìm được $$\vec{p} \in \mathbb{Z}^n$$ và $$q \in \mathbb{Z}$$ với $$0 < \lvert q \rvert \le Q^n$$ sao cho:

$$\|q\vec{x} + \vec{p}\| < \frac{1}{Q}. \qquad \square$$

**Bài tập 1.6.** Gọi $$M_{m,n}(\mathbb{R})$$ là tập các ma trận $$m$$ dòng $$n$$ cột với hệ số thực. Định lý 1.2 có thể được mở rộng ra $$M_{m,n}(\mathbb{R})$$ thành dạng mệnh đề như sau: Nếu như ma trận $$A \in M_{m,n}(\mathbb{R})$$ thỏa mãn $$A\vec{q} \notin \mathbb{Z}^m$$ với mọi $$\vec{q} \in \mathbb{Z}^n \setminus \{0\}$$, thì tồn tại vô số $$(\vec{p}, \vec{q}) \in \mathbb{Z}^m \times \mathbb{Z}^n$$ với $$\vec{q} \neq 0$$ và

$$\|A\vec{q} - \vec{p}\| < \frac{1}{\|\vec{q}\|^\kappa}.$$

Tìm $$\kappa$$ cho Định lý Dirichlet trên $$M_{m,n}(\mathbb{R})$$.

## 2. Hình học số của Minkowski

Cũng như trên $$\mathbb{R}$$, tính tối ưu của hàm $$\lvert q \rvert^{-\left(1 + \frac{1}{n}\right)}$$ trong Định lý 1.2 có thể được chứng minh bởi sự tồn tại của các véc tơ $$\vec{x}$$ *xấp xỉ kém* được định nghĩa bởi tính chất sau: tồn tại $$c > 0$$ sao cho với mọi véc tơ hữu tỉ $$\frac{\vec{p}}{q} \in \mathbb{Q}^n$$,

$$\left\| \vec{x} - \frac{\vec{p}}{q} \right\| > \frac{c}{\lvert q \rvert^{1 + \frac{1}{n}}}. \qquad (2.1)$$

Tuy nhiên không giống như trong trường hợp $$\mathbb{R}$$, khi $$n > 1$$, chúng ta không có được công cụ liên phân số để mô tả và qua đó chứng minh sự tồn tại của các véc tơ xấp xỉ kém. Tập các véc tơ xấp xỉ kém trên $$\mathbb{R}^n$$ là một đối tượng nghiên cứu quan trọng trong lý thuyết xấp xỉ Diophantine. Chúng tôi sẽ có một bài viết riêng về tập này trong một số báo sau.

Cũng bởi không có công cụ liên phân số hoàn thiện trong không gian nhiều chiều, chúng ta sẽ phải sử dụng công cụ khác để cải thiện hằng số $$1$$ trong Định lý 1.2. Công cụ mà chúng tôi sẽ giới thiệu trong phần còn lại của bài là Hình học các số (*Geometry of Numbers*) của Minkowski.

Hình học số (*Geometry of Numbers*) được phát triển vào cuối thế kỷ 19, đầu thế kỷ 20 bởi nhà toán học Hermann Minkowski [7] nhằm đưa đại số tuyến tính và hình học vào giải một số vấn đề trong lý thuyết số đại số. Hình học số của Minkowski nhanh chóng tìm được ứng dụng trong xấp xỉ Diophantine, và trở thành một trong những công cụ cơ bản vô cùng quan trọng.

Một số tài liệu tham khảo cho Hình học số: Cassels [2], Siegel [10], Gruber & Lekkerkerker [5].

### 2.1. Vật lồi (Convex Body)

Một trong những đối tượng nghiên cứu chính của Hình học các số là các tập lồi trong $$\mathbb{R}^n$$ được định nghĩa như sau: Tập hợp $$E \subseteq \mathbb{R}^n$$ được gọi là *tập lồi* nếu như với 2 điểm bất kỳ $$\vec{x}, \vec{y} \in E$$, đoạn thẳng nối $$\vec{x}$$ và $$\vec{y}$$ cũng nằm trong $$E$$:

$$\vec{x}, \vec{y} \in E \Rightarrow t\vec{x} + (1 - t)\vec{y} \in E \quad \text{với mọi } 0 \le t \le 1.$$

$$E$$ được gọi là *đối xứng tâm* nếu như:

$$\vec{x} \in E \Rightarrow -\vec{x} \in E.$$

**Bài tập 2.1.** Phân loại tất cả các tập lồi trên $$\mathbb{R}$$.

**Ví dụ 2.2.**
- (i) Tập $$\{(x, y) \in \mathbb{R}^2 : x^2 + y^2 \le 1\}$$ là một tập lồi trên $$\mathbb{R}^2$$.
- (ii) Tập $$\{(x, y) \in \mathbb{R}^2 : x^2 + y^2 = 1\}$$ không phải là một tập lồi trên $$\mathbb{R}^2$$.
- (iii) Tập $$\left\{\vec{x} \in \mathbb{R}^n : \sum_{i=1}^n \lvert x_i \rvert \le 1\right\}$$ là một tập lồi trên $$\mathbb{R}^n$$.
- (iv) Tập $$\left\{\vec{x} \in \mathbb{R}^n : \prod_{i=1}^n \lvert x_i \rvert < 1\right\}$$ không phải là một tập lồi trên $$\mathbb{R}^n$$ với $$n \ge 2$$.

**Bài tập 2.3.** Chứng minh ví dụ 2.2.

Với mỗi tập $$E \subset \mathbb{R}^n$$, ký hiệu $$\chi_E$$ là hàm đặc trưng của $$E$$:

$$\chi_E(\vec{x}) := \begin{cases} 1 & , \vec{x} \in E \\ 0 & , \vec{x} \notin E \end{cases}$$

và $$\mathrm{vol}(E)$$ là thể tích trên $$\mathbb{R}^n$$ của $$E$$ (độ đo Lebesgue của $$E$$):

$$\mathrm{vol}(E) = \int_{\mathbb{R}^n} \chi_E(\vec{x}) d(\vec{x}).$$

Định lý sau của Minkowski, một trong những kết quả căn bản trong Hình học các số, cho ta biết được điều kiện đủ để một tập lồi có chứa điểm có tọa độ nguyên:

**Định lý 2.4 (Định lý hình lồi của Minkowski).** Gọi $$E \subseteq \mathbb{R}^n$$ là một tập lồi, đối xứng tâm và bị chặn trên $$\mathbb{R}^n$$. Nếu như:
- (i) $$\mathrm{vol}(E) > 2^n$$, hoặc
- (ii) $$\mathrm{vol}(E) = 2^n$$ và $$E$$ compact,

thì $$E$$ có chứa ít nhất một điểm tọa độ nguyên khác $$0$$:

$$E \cap \mathbb{Z}^n \setminus \{0\} \neq \emptyset.$$

Để chứng minh Định lý 2.4, ta sẽ cần đến Quy tắc Blichfeldt trong Hình học số (Định lý 2.6) và Bổ đề sau:

**Bổ đề 2.5.** Giả sử như $$f(\vec{x})$$ là một hàm khả tích không âm trên $$\mathbb{R}^n$$ với:

$$\int_{\mathbb{R}^n} f(\vec{x}) d(\vec{x}) < \infty.$$

Tồn tại $$\vec{y} \in \mathbb{R}^n$$ sao cho:

$$\sum_{\vec{p} \in \mathbb{Z}^n} f(\vec{y} + \vec{p}) \ge \int_{\mathbb{R}^n} f(\vec{x}) d(\vec{x}).$$

*Chứng minh.* Nếu như chuỗi ở vế bên trái không bị chặn đều theo $$\vec{y}$$ thì kết luận của Bổ đề là hiển nhiên. Giả sử như chuỗi ở vế bên trái bị chặn đều theo $$\vec{y}$$, theo Định lý hội tụ mạnh của Lebesgue, ta có được:

$$\begin{aligned}
\int_{\mathbb{R}^n} f(\vec{x}) d(\vec{x}) &= \sum_{\vec{p} \in \mathbb{Z}^n} \int_{[0, 1)^n} f(\vec{x} + \vec{p}) d(\vec{x}) \\
&= \int_{[0, 1)^n} \sum_{\vec{p} \in \mathbb{Z}^n} f(\vec{x} + \vec{p}) d(\vec{x}) \\
&\le \mathrm{vol}([0, 1)^n) \cdot \sup_{\vec{x} \in [0, 1)^n} \sum_{\vec{p} \in \mathbb{Z}^n} f(\vec{x} + \vec{p}) \\
&= \sup_{\vec{x} \in [0, 1)^n} \sum_{\vec{p} \in \mathbb{Z}^n} f(\vec{x} + \vec{p}).
\end{aligned}$$

Nếu như:

$$\int_{\mathbb{R}^n} f(\vec{x}) d(\vec{x}) < \sup_{\vec{x} \in [0, 1)^n} \sum_{\vec{p} \in \mathbb{Z}^n} f(\vec{x} + \vec{p})$$

thì ta có thể tìm được $$\vec{y} \in [0, 1)^n$$ sao cho:

$$\int_{\mathbb{R}^n} f(\vec{x}) d(\vec{x}) \le \sum_{\vec{p} \in \mathbb{Z}^n} f(\vec{y} + \vec{p}) < \sup_{\vec{x} \in [0, 1)^n} \sum_{\vec{p} \in \mathbb{Z}^n} f(\vec{x} + \vec{p}).$$

Còn nếu như:

$$\int_{\mathbb{R}^n} f(\vec{x}) d(\vec{x}) = \sup_{\vec{x} \in [0, 1)^n} \sum_{\vec{p} \in \mathbb{Z}^n} f(\vec{x} + \vec{p})$$

thì

$$\mathrm{vol}\left(\left\{\vec{y} \in [0, 1)^n : \int_{\mathbb{R}^n} f(\vec{x}) d(\vec{x}) = \sum_{\vec{p} \in \mathbb{Z}^n} f(\vec{y} + \vec{p})\right\}\right) = 1,$$

nghĩa là hầu hết $$\vec{y} \in [0, 1)^n$$ thỏa mãn Bổ đề. $$\square$$

**Định lý 2.6 (Blichfeldt 1914 [1]).** Nếu như $$E$$ là một tập đo được trên $$\mathbb{R}^n$$ với $$\mathrm{vol}(E) > 1$$ thì tồn tại 2 véc tơ khác nhau $$\vec{x}_1, \vec{x}_2 \in E$$ sao cho $$\vec{x}_2 - \vec{x}_1 \in \mathbb{Z}^n$$.

*Chứng minh.* Áp dụng Bổ đề 2.5 với $$f = \chi_E$$, ta có thể tìm được $$\vec{y} \in \mathbb{R}^n$$ sao cho:

$$\sum_{\vec{p} \in \mathbb{Z}^n} \chi_E(\vec{y} + \vec{p}) \ge \int_{\mathbb{R}^n} \chi_E(\vec{x}) d(\vec{x}) = \mathrm{vol}(E) > 1.$$

Vì vậy, tồn tại $$\vec{p}_1, \vec{p}_2 \in \mathbb{Z}^n$$ khác nhau sao cho $$\vec{y} + \vec{p}_1, \vec{y} + \vec{p}_2 \in E$$. Đặt $$\vec{x}_1 = \vec{y} + \vec{p}_1$$, $$\vec{x}_2 = \vec{y} + \vec{p}_2$$, ta có được 2 véc tơ thỏa mãn Định lý. $$\square$$

*Chứng minh Định lý Vật lồi của Minkowski 2.4.* Đầu tiên ta sẽ chứng minh cho trường hợp $$\mathrm{vol}(E) > 2^n$$. Đặt $$S = \{\vec{x} : 2\vec{x} \in E\}$$, thể tích của $$S$$ là:

$$\mathrm{vol}(S) = \frac{1}{2^n} \mathrm{vol}(E) > 1.$$

Vì thế theo Định lý 2.6, ta có thể tìm được $$\vec{x}_1, \vec{x}_2 \in S$$ khác nhau sao cho $$\vec{x}_1 - \vec{x}_2 \in \mathbb{Z}^n$$. Vì $$S$$ cũng đối xứng tâm, $$-\vec{x}_2 \in S$$, và vì $$S$$ cũng là một tập lồi:

$$t\vec{x}_1 + (1 - t)(-\vec{x}_2) \in S \quad \text{với mọi } 0 \le t \le 1.$$

Với $$t = \frac{1}{2}$$,

$$\frac{1}{2}\vec{x}_1 - \frac{1}{2}\vec{x}_2 \in S.$$

Theo định nghĩa của tập $$S$$:

$$2\left(\frac{1}{2}\vec{x}_1 - \frac{1}{2}\vec{x}_2\right) = \vec{x}_1 - \vec{x}_2 \in E.$$

Vậy, véc tơ $$\vec{p} = \vec{x}_1 - \vec{x}_2$$ là một véc tơ tọa độ nguyên trong $$E$$.

Với trường hợp $$\mathrm{vol}(E) = 2^n$$ và $$E$$ compact, xét dãy $$E_k = \left(1 + \frac{1}{k}\right)E = \left\{\vec{x} : \frac{k}{1 + k}\vec{x} \in E\right\}$$. $$\mathrm{vol}(E_k) > 2^n$$ với mọi $$k$$, nên ta có thể áp dụng trường hợp đầu tiên cho $$E_k$$ để có được 1 dãy $$\vec{p}_k \in \mathbb{Z}^n \cap E_k$$. Vì các tập $$E_k$$ bị chặn đều, dãy $$\vec{p}_k$$ là một dãy bị chặn, nên theo Định lý Bolzano-Weierstrass, tồn tại một dãy con hội tụ. Vì $$\mathbb{Z}^n$$ là một tập rời rạc và $$E = \bigcap_{k=1}^\infty E_k$$, mỗi dãy con hội tụ của $$\vec{p}_k$$ sẽ cho ta 1 véc tơ tọa độ nguyên trong $$E$$. $$\square$$

**Lưu ý 2.7.** Điều kiện về thể tích trong Định lý 2.4 là tối ưu qua ví dụ sau: tập $$E = \{\vec{x} \in \mathbb{R}^n : \|\vec{x}\| < 1\}$$ là một tập lồi, đối xứng tâm và có thể tích bằng $$2^n$$, nhưng $$E \cap \mathbb{Z}^n = \{0\}$$.

### 2.2. Dạng tuyến tính (Linear Forms)

Xét hệ bất phương trình tuyến tính $$n$$ ẩn $$n$$ bất phương trình như sau:

$$\begin{matrix}
\lvert a_{1,1}x_1 & + & \dots & + & a_{1,n}x_n \rvert & < & c_1 \\
\vdots & & \ddots & & \vdots & & \vdots \\
\lvert a_{n-1,1}x_1 & + & \dots & + & a_{n-1,n}x_n \rvert & < & c_{n-1} \\
\lvert a_{n,1}x_1 & + & \dots & + & a_{n,n}x_n \rvert & \le & c_n
\end{matrix} \qquad (2.2)$$

Áp dụng kết quả về tập lồi cho phép ta tìm được nghiệm nguyên không hiển nhiên cho hệ bất phương trình tuyến tính trên:

**Định lý 2.8 (Định lý Dạng tuyến tính của Minkowski).** Giả sử như ma trận $$A = (a_{i,j})_{1 \le i, j \le n}$$ có $$\lvert \det(A) \rvert = 1$$, $$c_1, c_2, \dots, c_n > 0$$ và $$\prod_{i=1}^n c_i \ge 1$$. Thì hệ bất phương trình tuyến tính (2.2) có ít nhất 1 bộ nghiệm nguyên khác $$0$$.

*Chứng minh.* Với mỗi $$1 \le i \le n$$, gọi $$A_i = (a_{i,1}, a_{i,2}, \dots, a_{i,n})$$ véc tơ dòng thứ $$i$$ của ma trận $$A$$. Và với $$k = 1, 2, \dots$$, xét các hình bình hành nhiều chiều sau:

$$E_k := \left\{\vec{x} \in \mathbb{R}^n : \lvert A_i \cdot \vec{x} \rvert < c_i \text{ với } 1 \le i \le n - 1, \lvert A_n \cdot \vec{x} \rvert < c_n + \frac{1}{k}\right\}.$$

**Bài tập 2.9.** Chứng minh rằng các tập $$E_k$$ là tập lồi, đối xứng tâm, và có thể tích:

$$\mathrm{vol}(E_k) = 2^n c_1 c_2 \dots c_{n-1}\left(c_n + \frac{1}{k}\right) > 2^n.$$

Theo Định lý 2.4, ta có thể tìm được một dãy các véc tơ tọa độ nguyên $$\vec{z}_k \in E_k$$ khác $$0$$. Lập luận như trong chứng minh của Định lý 2.4 ta có được véc tơ tọa độ nguyên cần tìm. $$\square$$

Chúng ta có thể áp dụng Định lý Dạng tuyến tính để có một chứng minh khác cho Định lý Dirichlet:

*Chứng minh khác cho Định lý 1.3.* Với mỗi véc tơ $$\vec{x} \in \mathbb{R}^n$$, xét ma trận $$A \in M_{n+1, n+1}(\mathbb{R})$$ như sau:

$$A = \begin{pmatrix}
1 & 0 & \dots & 0 & -x_1 \\
0 & 1 & \dots & 0 & -x_2 \\
\vdots & \vdots & \ddots & \vdots & \vdots \\
0 & 0 & \dots & 1 & -x_n \\
0 & 0 & \dots & 0 & 1
\end{pmatrix} = \begin{pmatrix}
A_1 \\ A_2 \\ \vdots \\ A_n \\ A_{n+1}
\end{pmatrix}. \qquad (2.3)$$

Với mỗi $$Q \ge 1$$, áp dụng Định lý 2.8, ta có thể tìm được một véc tơ tọa độ nguyên:

$$\vec{z} = \begin{pmatrix} p_1 \\ \vdots \\ p_n \\ q \end{pmatrix} \in \mathbb{Z}^{n+1} \setminus \{0\}$$

sao cho

$$\lvert qx_i - p_i \rvert = \lvert A_i \cdot \vec{z} \rvert < \frac{1}{Q} \quad \text{với } 1 \le i \le n \quad \text{và} \quad \lvert q \rvert = \lvert A_{n+1} \cdot \vec{z} \rvert \le Q^n.$$

Ta chỉ cần phải chứng minh rằng $$q \neq 0$$. Giả sử như $$q = 0$$, vì $$\vec{z} \neq 0$$, nên tồn tại $$p_i \neq 0$$. Điều đó dẫn đến:

$$1 \le \lvert p_i \rvert = \lvert A_i \cdot \vec{z} \rvert < \frac{1}{Q} \le 1 \quad \text{(Vô lý)}.$$

Vậy ta có được véc tơ $$\vec{p} = (p_1, \dots, p_n) \in \mathbb{Z}^n$$ và $$q \in \mathbb{Z}$$, $$q \neq 0$$ cần tìm. $$\square$$

### 2.3. Cải thiện hằng số trong Định lý Dirichlet trên $$\mathbb{R}^n$$

**Định lý 2.10 (Minkowski 1910).** Với mọi véc tơ $$\vec{x} \in \mathbb{R}^n \setminus \mathbb{Q}^n$$, tồn tại vô số véc tơ hữu tỉ $$\frac{\vec{p}}{q} = \left(\frac{p_1}{q}, \frac{p_2}{q}, \dots, \frac{p_n}{q}\right) \in \mathbb{Q}^n$$ với $$\vec{p} \in \mathbb{Z}^n$$ và $$q \in \mathbb{Z}$$, $$q \neq 0$$, sao cho:

$$\left\| \vec{x} - \frac{\vec{p}}{q} \right\| < \frac{C_n}{\lvert q \rvert^{1 + \frac{1}{n}}} \quad \text{với } C_n = \frac{n}{n+1}. \qquad (2.4)$$

**Lưu ý 2.11.** Khi $$n = 1$$, ta có được $$C_1 = \frac{1}{2}$$, không phải là hằng số tối ưu $$\frac{1}{\sqrt{5}}$$ như trong Định lý của Hurwitz (xem trong [11]). Có một số kết quả cho ra hằng số cho Định lý Dirichlet tốt hơn Định lý 2.10, chẳng hạn như Blichfeldt [1] thay thế $$C_n$$ bằng:

$$\frac{n}{n+1} \cdot \left(1 + \left(\frac{n-1}{n+1}\right)^{n+3}\right)^{-\frac{1}{n}}.$$

Tuy nhiên hằng số tối ưu cho Định lý Dirichlet trên $$\mathbb{R}^n$$ với $$n \ge 2$$ vẫn là một câu hỏi mở quan trọng trong lý thuyết xấp xỉ Diophantine và Hình học số.

Để chứng minh Định lý 2.10, với mỗi $$Q > 0$$ và $$C > 0$$, xét tập hợp $$E_{Q,C}$$ được định nghĩa bởi:

$$E_{Q,C} = \{(\vec{y}, z) = (y_1, \dots, y_n, z) \in \mathbb{R}^{n+1} : Q^{-n}\lvert z \rvert + Q\|\vec{y}\| \le C\}.$$

**Bổ đề 2.12.** Với mỗi $$Q > 0$$ và $$C > 0$$, $$E_{Q,C}$$ là một tập compact, lồi, đối xứng tâm, và có thể tích:

$$\mathrm{vol}(E_{Q,C}) = \frac{(2C)^{n+1}}{n+1}.$$

*Chứng minh.* Xét hàm $$f : E_{Q,C} \to E_{1,C}$$, $$(\vec{y}, z) \mapsto (Q^{-1}\vec{y}, Q^n z)$$.

**Bài tập 2.13.** Chứng minh rằng $$f$$ là một hàm tuyến tính, với định thức bằng 1, và là song ánh giữa $$E_{Q,C}$$ và $$E_{1,C}$$.

Vậy nên $$f$$ và $$f^{-1}$$ sẽ bảo tồn các tính chất compact, lồi và đối xứng tâm, và ta chỉ cần chứng minh trường hợp $$Q = 1$$.

Tính compact và đối xứng tâm của tập $$E_{1,C}$$ là hiển nhiên. Gọi $$(\vec{y}, z)$$ và $$(\vec{y}', z')$$ là 2 điểm trong $$E_{1,C}$$, với $$0 \le t \le 1$$, áp dụng bất đẳng thức tam giác, ta có được:

$$\begin{aligned}
\lvert tz + (1-t)z' \rvert + \|t\vec{y} + (1-t)\vec{y}'\| &\le \lvert tz \rvert + \lvert (1-t)z' \rvert + \|t\vec{y}\| + \|(1-t)\vec{y}'\| \\
&= t(\lvert z \rvert + \|\vec{y}\|) + (1-t)(\lvert z' \rvert + \|\vec{y}'\|) \\
&\le C
\end{aligned}$$

Vậy $$t(\vec{y}, z) + (1-t)(\vec{y}', z') \in E_{1,C}$$.

Cuối cùng ta có thể tính thể tích của $$E_1$$ (cũng là của mọi $$E_Q$$):

$$\begin{aligned}
\mathrm{vol}(E_1) &= \int_{-C}^C \int_{\lvert z \rvert - C}^{C - \lvert z \rvert} \dots \int_{\lvert z \rvert - C}^{C - \lvert z \rvert} dy_1 \dots dy_n dz \\
&= 2^{n+1} \int_0^C (C - z)^n dz \\
&= \frac{(2C)^{n+1}}{n+1}. \qquad \square
\end{aligned}$$

*Chứng minh Định lý 2.10.* Đặt $$C = (n+1)^{\frac{1}{n+1}}$$ và ma trận $$A$$ được định nghĩa như trong (2.3). Theo Bổ đề 2.12, tập $$AE_{Q,C}$$ là tập compact, lồi, đối xứng tâm, và có thể tích $$\mathrm{vol}(AE_{Q,C}) = 2^{n+1}$$. Áp dụng Định lý 2.4, ta có thể tìm được một véc tơ tọa độ nguyên $$(\vec{p}_Q, q_Q)$$ khác $$0$$ nằm trong $$AE_{Q,C}$$, nghĩa là $$(\vec{p}_Q, q_Q)$$ thỏa mãn:

$$Q^{-n}\lvert q_Q \rvert + Q\|q_Q \vec{x} - \vec{p}_Q\| \le C.$$

Lưu ý rằng với mỗi véc tơ tọa độ nguyên $$(\vec{p}, q)$$, chỉ tồn tại hữu hạn $$Q > 0$$ thỏa mãn:

$$Q^{-n}\lvert q \rvert + Q\|q\vec{x} - \vec{p}\| = C.$$

Vậy nên ngoại trừ một số đếm được các $$Q > 0$$, bộ ba $$Q, \vec{p}_Q, q_Q$$ thỏa mãn bất đẳng thức:

$$Q^{-n}\lvert q_Q \rvert + Q\|q_Q \vec{x} - \vec{p}_Q\| < C. \qquad (2.5)$$

Với những bộ $$Q, \vec{p}_Q, q_Q$$ thỏa mãn (2.5), áp dụng bất đẳng thức trung bình cộng và trung bình nhân cho ta:

$$\begin{aligned}
\lvert q_Q \rvert \cdot \|q_Q \vec{x} - \vec{p}_Q\|^n &= n^n \cdot (Q^{-n}\lvert q_Q \rvert) \cdot \left(\frac{Q}{n}\|q_Q \vec{x} - \vec{p}_Q\|\right)^n \\
&\le n^n \cdot \left(\frac{Q^{-n}\lvert q_Q \rvert + Q\|q_Q \vec{x} - \vec{p}_Q\|}{n+1}\right)^{n+1} \\
&< n^n \left(\frac{C}{n+1}\right)^{n+1} \\
&= \left(\frac{n}{n+1}\right)^n = C_n^n,
\end{aligned}$$

tương đương với (2.4).

Nếu như ta chọn $$Q \le C$$ thì $$q_Q \neq 0$$, vì nếu như $$q_Q = 0$$, $$\vec{p}_Q \neq 0$$ và bất đẳng thức (2.5) dẫn đến:

$$\|q_Q \vec{x} - \vec{p}_Q\| = \|\vec{p}_Q\| < CQ^{-1} \le 1 \quad \text{(vô lý)}.$$

Lưu ý thêm rằng với mỗi $$(\vec{p}, q)$$, tập:

$$\{Q > 0 : (\vec{p}, q) \in AE_{Q,C}\} = \{Q > 0 : Q^{-n}\lvert q \rvert + Q\|q\vec{x} - \vec{p}\| \le C\}$$

bị chặn. Vì vậy khi $$Q \to \infty$$, ta có thể tìm được vô số $$(\vec{p}, q)$$ thỏa mãn (2.4). Và với lập luận tương tự như trong chứng minh của Định lý 1.2 dựa vào Định lý 1.3, ta có thể tìm được vô số véc tơ hữu tỉ $$\frac{\vec{p}}{q}$$ thỏa mãn (2.4). $$\square$$

## Tài liệu tham khảo

- [1] Blichfeldt, H., *A new principle in the geometry of numbers with some applications*, Trans. Amer. Math. Soc. 15 (1914), pp. 227-235.
- [2] Cassels, J. W. S., *An introduction to the Geometry of Numbers*, Springer (1959).
- [3] Dirichlet, L. G. P., *Verallgemeinerung eines Satzes aus der Lehre von den Kettenbrüchen nebst einigen Anwendungen auf die Theorie der Zahlen*, S. B. Preuss. Akad. Wiss. (1842), pp. 93–95.
- [4] Euler, L., *Introductio in analysin infinitorum I*, (1748).
- [5] Gruber, P., Lekkerkerker, C., *Geometry of Numbers*, North-Holland Mathematical Library (1987).
- [6] Hardy, G., Wright, E. M., *An introduction to the theory of numbers*, 5th ed., Clarendon Press (1979).
- [7] Minkowski, H., *Geometrie der Zahlen*, Teubner: Leipzig U. Berlin (1896 & 1910).
- [8] Rittaud, B., Heeffer, A., *The Pigeonhole Principle - Two centuries before Dirichlet*, The Mathematical Intelligencer 36, Springer (2014), pp. 27–29.
- [9] Schmidt, W. M., *Diophantine approximation*, Lectures Notes in Mathematics 785, Springer (1980).
- [10] Siegel, C. L., *Lectures on the Geometry of Numbers*, Springer-Verlag (1989).
- [11] Lý Ngọc Tuệ, *Xấp xỉ Diophantine trên R và Liên phân số*, Epsilon 4, (2015).
