---
layout: epsilon_article
issue_slug: "so-23"
slug: "08-bai-toan-xay-dung-da-thuc"
section: "Toán học & Olympic"
title: "Bài toán xây dựng đa thức"
author: "Đào Xuân Luyện"
pages: "58–71"
year: 2023
lang: vi
permalink: /epsilon/so-23/bai-toan-xay-dung-da-thuc/
---

*Đào Xuân Luyện (Trường THPT chuyên Lê Quý Đôn, Bình Định)*

Các bài toán liên quan đến đa thức thường xuất hiện trong các đề thi học sinh giỏi các cấp, thi chọn đội tuyển học sinh thi học sinh giỏi quốc gia của các tỉnh thành trong cả nước, thi Olympic các cấp và thi học sinh giỏi quốc gia cũng như trong cuộc thi IMO. Trong quá trình giảng dạy, tác giả đã biên soạn tài liệu để giảng dạy, có bổ sung và sáng tác thêm. Các tài liệu tham khảo về vấn đề hiện nay đã có nhưng chưa hình thành nên một chủ đề trong giải một số dạng toán về đa thức. Nhằm trang bị thêm tài liệu giảng dạy và giúp cho các bạn đồng nghiệp, các học sinh chuẩn bị thi học sinh giỏi và những ai quan tâm đến vấn đề tham khảo, tác giả viết chủ đề *"Bài toán xây dựng đa thức"* nhằm giúp học sinh trực tiếp giảng dạy và các đồng nghiệp có nguồn để tham khảo và những người đọc quan tâm đến vấn đề hiểu tốt hơn và có cái nhìn tốt hơn về lý thuyết về đa thức cũng như ứng dụng nó.

## 1. Một số kết quả thường sử dụng trong bài viết

Ngoài phần lý thuyết cơ bản về đa thức như định nghĩa, các khái niệm như bậc, nghiệm, định lý Viète, định lý Bézout, định lý cơ bản của đại số, tính liên tục, tính khả vi,... ở đây bổ sung thêm một số kết quả sau.

**Định lý 1.** Giả sử $$A$$ là một trường, $$\alpha \in A$$, $$f(x) \in A[x]$$. Dư của phép chia $$f(x)$$ cho $$(x - \alpha)$$ là $$f(\alpha)$$.

**Định lý 2.** Ta có $$\alpha$$ là nghiệm của $$f(x)$$ khi và chỉ khi $$f(x)$$ chia hết cho $$(x - \alpha)$$. Giả sử $$A$$ là một trường, $$\alpha \in A$$, $$f(x) \in A[x]$$ và $$m$$ là một số tự nhiên lớn hơn hoặc bằng $$1$$, $$\alpha$$ là nghiệm bội cấp $$m$$ của $$f(x)$$ nếu và chỉ nếu $$f(x)$$ chia hết cho $$(x - \alpha)^m$$ và $$f(x)$$ không chia hết cho $$(x - \alpha)^{m+1}$$. Trong trường hợp $$m = 1$$ người ta còn gọi $$\alpha$$ là nghiệm đơn, $$m = 2$$, $$\alpha$$ gọi là nghiệm kép. Người ta coi một đa thức có một nghiệm bội cấp $$m$$ như một đa thức có $$m$$ nghiệm trùng nhau.

**Định lý 3 (Định lý Viète).**
- **(a)** Với $$a_n \ne 0$$, giả sử phương trình
  $$a_n x^n + a_{n-1} x^{n-1} + \dots + a_1 x + a_0 = 0 \qquad (1)$$
  có $$n$$ nghiệm $$x_1, x_2, \dots, x_n$$ thì
  $$\begin{cases}
  x_1 + x_2 + \dots + x_n = -\dfrac{a_{n-1}}{a_n} \\
  x_1 x_2 + x_1 x_3 + \dots + x_{n-1} x_n = \dfrac{a_{n-2}}{a_n} \\
  \dots \\
  x_1 x_2 \cdots x_n = (-1)^n \dfrac{a_0}{a_n}
  \end{cases} \qquad (2)$$
- **(b)** Ngược lại nếu các số $$x_1, x_2, \dots, x_n$$ thỏa mãn hệ trên thì chúng là nghiệm của phương trình $$(1)$$.

Hệ $$(2)$$ có $$n$$ thành phần và ở vế trái của thành phần thứ $$k$$ có $$C_n^k$$ số hạng.

**Định lý 4.** Một đa thức bậc $$n$$ có không quá $$n$$ nghiệm. Đa thức có vô số nghiệm là đa thức không. Nếu đa thức có bậc $$\le n$$ mà nhận giá trị bằng nhau tại $$n + 1$$ giá trị khác nhau của đối số thì đa thức đó là đa thức hằng. Hai đa thức bậc $$\le n$$ mà nhận $$n + 1$$ giá trị bằng nhau tại $$n + 1$$ giá trị khác nhau của đối số thì đồng nhất bằng nhau.

**Định lý 5.** Mọi đa thức $$f(x) \in \mathbb{C}[x]$$ bậc $$n$$ có đúng $$n$$ nghiệm (tính cả bội của nghiệm).

**Định lý 6.** Mọi đa thức $$f(x) \in \mathbb{R}[x]$$ có bậc $$n$$ và có hệ số chính (hệ số cao nhất) $$a_n \ne 0$$ đều có thể phân tích duy nhất thành nhân tử

$$f(x) = a_n \prod_{i=1}^m (x - \alpha_i) \prod_{k=1}^l (x^2 + b_k x + c_k),$$

với $$\alpha_i, b_k, c_k \in \mathbb{R}$$, $$l, m, n \in \mathbb{N}^*$$ thỏa mãn $$n = m + 2l$$ và $$b_k^2 - 4c_k < 0$$.

## 2. Một số bài toán

Sau đây là một số bài toán sử dụng cách xây dựng đa thức để giải:

**Bài toán 1.** Có tồn tại hay không một đa thức $$P(x)$$ bậc $$2023$$ sao cho $$P(x^2 - 2022)$$ chia hết cho $$P(x)$$.

**Phân tích:** Các bài toán về tồn tại đa thức thường hay xây dựng đa thức để thỏa mãn. Một trong những dạng đa thức thường hay sử dụng là đa thức dạng lũy thừa của một nhị thức bậc nhất. Trong bài này, chúng ta cũng xây dựng theo hướng đó, cụ thể là xây dựng đa thức có dạng $$P(x) = (x + a)^{2023}$$.

**Lời giải 1.** Xét đa thức $$P(x) = (x + a)^{2023}$$, khi đó

$$P(x^2 - 2022) = (x^2 - 2022 + a)^{2023} = \left[(x + a)^2 - 2a(x + a) + a^2 + a - 2022\right]^{2023}.$$

Nếu chọn được $$a$$ sao cho $$a^2 + a - 2022 = 0$$, tức

$$a = \frac{-1 + \sqrt{8089}}{2} \quad \text{hoặc} \quad a = \frac{-1 - \sqrt{8089}}{2},$$

thì $$P(x^2 - 2022) = (x^2 - a^2)^{2023}$$? (Chính xác hơn: với $$a^2 + a - 2022 = 0$$, ta có $$x^2 - 2022 + a = x^2 - a^2 = (x + a)(x - a)$$, nên $$P(x^2 - 2022) = (x + a)^{2023}(x - a)^{2023}$$ chia hết cho $$P(x)$$).

Vậy

$$P(x) = \left(x + \frac{-1 + \sqrt{8089}}{2}\right)^{2023} \quad \text{hoặc} \quad P(x) = \left(x + \frac{-1 - \sqrt{8089}}{2}\right)^{2023}$$

thỏa mãn điều kiện bài toán.

Trong lời giải trên chúng ta tìm đa thức dưới dạng lũy thừa của một nhị thức bậc nhất, theo hướng suy nghĩ ta có thể tìm đa thức dưới dạng là tích của các đa thức bậc nhất. Theo nghĩa đó ta có lời giải tiếp theo như sau:

**Lời giải 2.** Ta tìm đa thức dưới dạng

$$P_{2023}(x) = \prod_{k=1}^{2023} (x - a_k),\quad a_k \in \mathbb{R}.$$

Ta có

$$P_{2023}(x^2 - 2022) = \prod_{k=1}^{2023} (x^2 - 2022 - a_k). \qquad (1)$$

Nếu chọn $$a_k$$ sao cho

$$-2022 - a_k = -a_k^2, \qquad (2)$$

(để tích $$(1)$$ có dạng $$\prod_{k=1}^{2023} (x^2 - a_k^2) = P_{2023}(x) \prod_{k=1}^{2023} (x + a_k)$$), thì

$$P_{2023}(x^2 - 2022) = \prod_{k=1}^{2023} (x - a_k)(x + a_k) \;\vdots\; \prod_{k=1}^{2023} (x - a_k),$$

chia hết cho $$P_{2023}(x)$$. Tuy nhiên dễ dàng thấy rằng

$$a_k = \frac{1 + \sqrt{8089}}{2} \quad \text{hoặc} \quad a_k = \frac{1 - \sqrt{8089}}{2}$$

thỏa $$(2)$$.

**Bài toán 2.** Chứng minh rằng với mỗi số thực $$a > 1$$ và mỗi $$n \in \mathbb{N}^*$$, tồn tại đa thức

$$P(x) = x^n + a_1 x^{n-1} + \dots + a_n \in \mathbb{R}[x],$$

thỏa mãn các điều kiện sau:
- **(i)** $$\lvert a_i\rvert = a^{k_i}$$, $$k_i \in \mathbb{N}$$, $$i = 1, 2, \dots, n$$.
- **(ii)** Tất cả các nghiệm của đa thức $$P(x)$$ đều là các số thực khác nhau. Ngoài ra, khi $$n$$ chẵn thì số các nghiệm dương bằng số các nghiệm âm, khi $$n$$ lẻ thì giá trị tuyệt đối của hiệu giữa số các nghiệm dương và số các nghiệm âm bằng $$1$$.

**Phân tích:** Bài toán cần xây dựng đa thức $$P(x)$$ có các hệ số thỏa mãn một điều kiện cho trước và có đủ nghiệm thực theo bậc của nó. Chúng ta quy nạp theo bậc của nó. Vì hệ số cao nhất của đa thức là $$1$$ và các hệ số thỏa mãn điều kiện (i) nên chúng ta xây dựng đa thức theo đa thức ban đầu bằng cách cộng thêm đơn thức bậc lớn hơn giả thiết quy nạp là $$1$$ và để bảo đảm điều kiện hệ số thỏa (i) thì ta nhân đa thức giả thiết quy nạp với lũy thừa của $$a$$ là $$a^k$$, điều chỉnh mũ $$k$$ để bảo đảm điều kiện (ii).

**Lời giải.** Ta chứng minh bằng quy nạp theo $$n \in \mathbb{N}^*$$:

- Trường hợp $$n = 1$$, lấy $$P(x) = x \pm a^k$$; khi $$n = 2$$, lấy $$P(x) = x^2 + a^k x - a^l$$.
- Giả sử kết quả đúng đến $$2n \ge 2$$. Xét đa thức $$Q(x)$$ có hệ số bậc cao nhất bằng $$1$$, có bậc $$2n$$ và có các nghiệm là

  $$x_1 < x_2 < \dots < x_n < 0 < x_{n+1} < x_{n+2} < \dots < x_{2n}.$$

  Do tính liên tục của $$Q(x)$$ nên nó không đổi dấu trong các khoảng $$(-\infty; x_1), (x_i; x_{i+1}), (x_{2n}; +\infty)$$ và $$\lim_{x \to \pm\infty} Q(x) = +\infty$$, vì vậy tồn tại một dãy các số thực

  $$y_1 < x_1 < y_2 < x_2 < \dots < y_n < x_n < y_{n+1} < 0 < x_{n+1} < y_{n+2} < x_{n+2} < \dots < x_{2n} < y_{2n+1}$$

  đồng thời $$Q(y_i)$$ có dấu $$+, -, +, -, \dots$$ bắt đầu với $$Q(y_1) > 0$$.

  Xét đa thức $$P(x) = x^{2n+1} + a^k Q(x)$$, ở đây ta chọn $$k \in \mathbb{N}$$ đủ lớn sao cho $$P(y_i)$$ cùng dấu với $$Q(y_i)$$. Do bậc của $$P(x)$$ là lẻ nên $$\lim_{x \to \pm\infty} P(x) = \pm\infty$$ và do tính liên tục của $$P(x)$$ nên $$P(x)$$ có $$n + 1$$ nghiệm âm và $$n$$ nghiệm dương $$z_i$$ thỏa mãn

  $$-\infty < z_1 < y_1 < z_2 < y_2 < \dots < y_n < z_{n+1} < y_{n+1} < 0 < z_{n+2} < y_{n+2} < \dots < z_{2n+1} < y_{2n+1}.$$

  Suy ra điều phải chứng minh.
- Trường hợp đa thức $$Q(x)$$ có hệ số bậc cao nhất bằng $$1$$, có bậc $$2n + 1$$ thì xét đa thức $$P(x) = x^{2n+2} - a^k Q(x)$$, và lập luận tương tự như trên ta cũng suy ra đa thức $$P(x)$$ có $$n + 1$$ nghiệm âm và $$n + 1$$ nghiệm dương.

Chứng minh hoàn tất.

**Bài toán 3.** Tìm tất cả đa thức $$P(x) \in \mathbb{R}[x]$$ thỏa mãn

$$P^2(x) = 3P(x^2 - 5) + 1,\quad \forall x \in \mathbb{R}. \qquad (3)$$

**Phân tích:** Chúng ta nhận thấy nếu đa thức $$P(x)$$ là hằng số thì nếu $$P(x) = b$$ thì $$b$$ là nghiệm của phương trình $$b^2 = 3b + 1$$, ta dễ dàng tìm ra số $$b$$ và đa thức $$P(x) = b, x \in \mathbb{R}$$ thỏa yêu cầu bài toán, tuy nhiên việc tìm đa thức có bậc dương (nếu có) đòi hỏi chúng ta cần phải viết dạng tổng quát của đa thức $$P(x)$$ sao cho $$P(a) = b$$ với $$a$$ là số thực nào đó. Một cách tự nhiên, ta cần chọn $$a$$ sao cho $$a$$ thỏa $$a = a^2 - 5$$.

**Lời giải.** Trước hết chúng ta thấy

$$x^2 - 5 = x \Leftrightarrow x = \frac{1 - \sqrt{21}}{2} \quad \text{hoặc} \quad x = \frac{1 + \sqrt{21}}{2}.$$

Giả sử đa thức $$P(x)$$ thỏa mãn yêu cầu bài toán. Trong $$(3)$$ thay $$x = a$$ ta có:

$$P^2(a) = 3P(a^2 - 5) + 1 \Leftrightarrow P^2(a) - 3P(a) - 1 = 0 \Leftrightarrow P(a) = \frac{3 - \sqrt{13}}{2} \quad \text{hoặc} \quad P(a) = \frac{3 + \sqrt{13}}{2}.$$

Giả sử $$P(x)$$ là đa thức khác hằng, khi đó $$P(x) \not\equiv b$$ với $$b \in \left\{\frac{3 - \sqrt{13}}{2}, \frac{3 + \sqrt{13}}{2}\right\}$$ và $$b$$ thỏa $$b^2 - 3b - 1 = 0$$.

Do $$P(a) = b$$ nên ta viết $$P(x)$$ dưới dạng

$$P(x) = (x - a)^n \cdot Q(x) + b,\quad Q(a) \ne 0.$$

Thay vào $$(3)$$, ta được

$$\left((x - a)^n Q(x) + b\right)^2 = 3\left[(x^2 - 5 - a)^n \cdot Q(x^2 - 5) + b\right] + 1$$

và

$$(x - a)^{2n} \cdot Q^2(x) + 2b(x - a)^n \cdot Q(x) + b^2 = 3(x^2 - a - 5)^n Q(x^2 - 5) + 3b + 1. \qquad (4)$$

Vì $$b^2 = 3b + 1$$, $$a^2 = a + 5$$ nên $$(4)$$ được viết thành

$$(x - a)^{2n} \cdot Q^2(x) + 2b(x - a)^n \cdot Q(x) = 3(x^2 - a^2)^n Q(x^2 - 5),$$

hay

$$(x - a)^n \cdot Q^2(x) + 2b \cdot Q(x) = 3(x + a)^n \cdot Q(x^2 - 5).$$

Thay $$x = a$$, ta có

$$2b \cdot Q(a) = 3(2a)^n \cdot Q(a^2 - 5) \Rightarrow 2b \cdot Q(a) = 3(2a)^n \cdot Q(a) \Rightarrow 2b = 3 \cdot (2a)^n.$$

Hay $$3 \pm \sqrt{13} = 3(1 \pm \sqrt{21})^n$$, điều này không xảy ra với mọi số nguyên dương $$n$$. Do đó $$P(x) \equiv b$$. Thử lại $$P(x) = b$$ thỏa mãn yêu cầu bài toán.

Vậy $$P(x) \equiv \frac{3 - \sqrt{13}}{2}$$ hoặc $$P(x) \equiv \frac{3 + \sqrt{13}}{2}$$.

Trong lời giải trên, việc chọn ra các số $$a$$ là quan trọng và tìm ra số $$b$$ để từ đó dựng nên đa thức $$P(x)$$ có dạng $$P(x) = (x - a)^n \cdot Q(x) + b$$ với $$n \in \mathbb{Z}^+$$, $$Q(a) \ne 0$$. Số $$a$$ có được là nghiệm của phương trình liên quan đến các biểu thức chứa $$x$$ trong yêu cầu bài toán, đó là phương trình $$x^2 - 5 = x$$ và số $$b$$ là giá trị của đa thức $$P(x)$$ tại $$x = a$$. Sử dụng cách thức xử lý chúng ta có thể sáng tác nhiều bài toán tương tự.

Bạn đọc có thể thử sức với bài toán sau: Tìm tất cả các đa thức $$P(x)$$ với hệ số thực thỏa mãn với mọi số thực $$x$$ sao cho

$$P^2(x) = 2P(x^2 - 3) + 1.$$

Tương tự như trên, có 2 đa thức thỏa mãn yêu cầu đề bài là $$P(x) = 1 + \sqrt{2}$$ và $$P(x) = 1 - \sqrt{2}$$.

**Bài toán 4 (Romania 1990).** Tìm tất cả các đa thức $$P \in \mathbb{R}[x]$$ thỏa mãn

$$2P(2x^2 - 1) = [P(x)]^2 - 2,\quad \forall x \in \mathbb{R}.$$

**Phân tích:** Chúng ta có thể giải quyết bài toán và trình bày lời giải tương tự như bài toán 3, ở đây ta xét thêm một cách trình bày lời giải của bài toán này, mặc dù về cơ bản vẫn giống về ý tưởng.

**Lời giải.** Giả sử $$P(x) \not\equiv P(1)$$, đặt

$$P(x) = (x - 1)^n Q(x) + P(1),\quad Q(1) \ne 0, n \in \mathbb{N}^*.$$

Khi đó, từ giả thiết suy ra

$$2^{n+1}(x - 1)^n(x + 1)^n Q(2x^2 - 1) + 2P(1) = (x - 1)^{2n}[Q(x)]^2 + 2(x - 1)^n Q(x)P(1) + [P(1)]^2 - 2.$$

Thay $$x = 1$$, suy ra $$2P(1) = P^2(1) - 2$$, và

$$2^{n+1}(x + 1)^n Q(2x^2 - 1) = (x - 1)^n Q^2(x) + 2Q(x)P(1).$$

Cho $$x = 1$$, ta được

$$Q(1) \cdot \left(2^{2n+1} - P(1)\right) = 0. \qquad (5)$$

Lại cho $$x = 1$$ vào $$2P(2x^2 - 1) = P^2(x) - 2, \forall x \in \mathbb{R}$$, ta giải ra được $$P(1) = 1 \pm \sqrt{3} \notin \mathbb{Q}$$, nên từ $$(5)$$ suy ra $$Q(1) = 0$$ (mâu thuẫn).

Như vậy $$P(x) \equiv P(1)$$ là đa thức hằng và $$P(x) = 1 \pm \sqrt{3}$$.

**Bài toán 5.** Tìm cặp đa thức hệ số nguyên $$P(x), Q(x)$$ khác đa thức không sao cho

$$\frac{P\left(\sqrt{2} + \sqrt{17} + \sqrt{19}\right)}{Q\left(\sqrt{2} + \sqrt{17} + \sqrt{19}\right)} = \sqrt{2} + \sqrt{17}.$$

**Phân tích:** Để giải quyết bài toán ta tìm cách tách $$\sqrt{19}$$, khi đó nếu đặt $$a = \sqrt{2} + \sqrt{17} + \sqrt{19}$$ thì $$\sqrt{2} + \sqrt{17} = a - \sqrt{19}$$ và tìm cách xây dựng đa thức để loại bỏ $$\sqrt{2} + \sqrt{17}$$. Thông thường như vậy ta thường xây dựng trực tiếp đa thức tích các nhị thức bậc nhất để loại $$\sqrt{2} + \sqrt{17}$$.

**Lời giải.** Đặt $$a = \sqrt{2} + \sqrt{17} + \sqrt{19} \Rightarrow \sqrt{2} + \sqrt{17} = a - \sqrt{19}$$. Xét đa thức

$$\begin{aligned}
H(x) &= \left(x - \sqrt{2} - \sqrt{17} - \sqrt{19}\right)\left(x + \sqrt{2} + \sqrt{17} - \sqrt{19}\right) \\
&\quad \cdot \left(x + \sqrt{2} - \sqrt{17} - \sqrt{19}\right)\left(x - \sqrt{2} + \sqrt{17} - \sqrt{19}\right) \\
&= \left[\left(x - \sqrt{19}\right)^2 - \left(\sqrt{2} + \sqrt{17}\right)^2\right]\left[\left(x - \sqrt{19}\right)^2 - \left(\sqrt{2} - \sqrt{17}\right)^2\right] \\
&= \left(x - \sqrt{19}\right)^4 - 38\left(x - \sqrt{19}\right)^2 + 225 \\
&= x^4 - 4\sqrt{19}x^3 + 114x^2 - 76\sqrt{19}x + 361 - 38(x^2 - 2\sqrt{19}x + 19) + 225 \\
&= x^4 + 76x^2 - 136 - 4x^3\sqrt{19}.
\end{aligned}$$

Đặt $$A(x) = x^4 + 76x^2 - 136$$, $$Q(x) = 4x^3$$. Rõ ràng theo cách đặt thì

$$H(a) = 0 \Rightarrow A(a) - Q(a)\sqrt{19} = 0.$$

Do đó ta có

$$\frac{A(a)}{Q(a)} = \sqrt{19} \Rightarrow \frac{A(a)}{Q(a)} = a - \left(\sqrt{2} + \sqrt{17}\right).$$

Suy ra

$$\sqrt{2} + \sqrt{17} = a - \frac{A(a)}{Q(a)} = a - \frac{a^4 + 76a^2 - 136}{4a^3} = \frac{3a^4 - 76a^2 + 136}{4a^3}.$$

Vì vậy, nếu chọn $$P(x) = 3x^4 - 76x^2 + 136$$, $$Q(x) = 4x^3$$, thì ta có

$$\frac{P\left(\sqrt{2} + \sqrt{17} + \sqrt{19}\right)}{Q\left(\sqrt{2} + \sqrt{17} + \sqrt{19}\right)} = \sqrt{2} + \sqrt{17}.$$

Bằng cách tương tự, chúng ta có thể sáng tác nhiều bài toán khác:
- Tìm cặp đa thức hệ số nguyên $$P(x), Q(x)$$ khác đa thức không sao cho
  $$\frac{P(\sqrt{2} + \sqrt{5})}{Q(\sqrt{2} + \sqrt{5})} = \sqrt{5}.$$
- Tìm cặp đa thức hệ số nguyên $$P(x), Q(x)$$ khác đa thức không sao cho
  $$\frac{P(\sqrt{2} + \sqrt{5} + \sqrt{7})}{Q(\sqrt{2} + \sqrt{5} + \sqrt{7})} = \sqrt{2} + \sqrt{7}.$$

**Bài toán 6.** Cho $$f(x) = ax^2 + bx + c \in \mathbb{R}[x]$$ là đa thức bậc hai thỏa mãn điều kiện $$f(x) \ge 0$$, với mọi $$x \ge 0$$. Chứng minh rằng tồn tại đa thức $$P(x) \in \mathbb{R}[x]$$ sao cho đa thức $$f(x) \cdot P(x)$$ có tất cả các hệ số đều không âm.

**Lời giải.** Do $$f(x) \ge 0, \forall x \ge 0$$ nên

$$a > 0,\quad c = f(0) \ge 0,\quad \Delta_f = b^2 - 4ac \le 0.$$

- Nếu $$b \ge 0$$ thì chọn $$P(x) = 1$$ thì ta được điều phải chứng minh.
- Nếu $$b < 0$$ thì ta tìm $$P(x)$$ dưới dạng $$P(x) = (x + 1)^n$$, $$n \ge 2$$. Khi đó

  $$\begin{aligned}
  f(x) \cdot P(x) &= (ax^2 + bx + c) \cdot (x + 1)^n = (ax^2 + bx + c) \cdot \sum_{k=0}^n C_n^k x^k \\
  &= a x^{n+2} + (b + an) x^{n+1} + \sum_{k=2}^n \left(a C_n^{k-2} + b C_n^{k-1} + c C_n^k\right) x^k + (b + cn)x + c.
  \end{aligned}$$

  Như vậy, ta cần chọn $$n$$ sao cho

  $$\begin{cases}
  b + an \ge 0 & (1) \\
  b + cn \ge 0 & (2) \\
  a C_n^{k-2} + b C_n^{k-1} + c C_n^k \ge 0,\ \forall k \ge 2 & (3)
  \end{cases}$$

  Nhận thấy với $$n > \max\left\{-\frac{b}{a}; -\frac{b}{c}\right\}$$ (khi $$c > 0$$) thì $$(1)$$ và $$(2)$$ thỏa mãn. Ta biến đổi $$(3)$$:

  $$g(k) = (a - b + c)k^2 - [a - b(n + 2) + c(2n + 3)]k + c(n + 1)(n + 2) \ge 0,\quad \forall k \ge 2.$$

  Chú ý rằng hệ số của $$k^2$$ là $$a - b + c > 0$$ (do $$a > 0, b < 0, c \ge 0$$), do đó để $$(3)$$ đúng với mọi $$k \ge 2$$, ta chọn $$n$$ sao cho biệt thức $$\Delta_g$$ của tam thức bậc hai $$g(k)$$ không dương.

  Rõ ràng $$\Delta_g$$ cũng là một tam thức bậc hai theo $$n$$ có hệ số của $$n^2$$ là

  $$(b - 2c)^2 - 4c(a - b + c) = b^2 - 4ac \le 0,$$

  nên $$\lim_{n \to \infty} \Delta_g = -\infty$$ (nếu $$b^2 - 4ac < 0$$; còn nếu $$b^2 - 4ac = 0$$ thì kiểm tra trực tiếp). Do đó với $$n$$ đủ lớn thì $$\Delta_g \le 0$$. Từ đó suy ra tồn tại $$n$$ đồng thời thỏa mãn $$(1), (2), (3)$$, và ta thu được điều phải chứng minh.

**Bài toán 7.** Cho đa thức

$$g(x) = a_n x^n + a_{n-1} x^{n-1} + \dots + a_1 x + a_0,\quad n \ge 3$$

thỏa mãn $$g(x) > 0$$ với mọi $$x > 0$$. Chứng minh rằng tồn tại số tự nhiên $$m$$ sao cho đa thức $$Q(x) = g(x)(x + 1)^m$$ có các hệ số đều không âm.

**Lời giải.** Ta xét 2 trường hợp:

- Khi $$\deg g(x) = n = 2k$$ thì ta có thể phân tích

  $$g(x) = \prod_{i=1}^k (a_i x^2 + b_i x + c_i),$$

  trong đó $$a_i x^2 + b_i x + c_i > 0, \forall x > 0$$. Theo bài toán 6, với mỗi đa thức $$a_i x^2 + b_i x + c_i$$ đều tồn tại số tự nhiên $$m_i$$ sao cho đa thức

  $$Q_i(x) = (a_i x^2 + b_i x + c_i)(x + 1)^{m_i}$$

  có các hệ số đều không âm. Từ đó

  $$\prod_{i=1}^k Q_i(x) = \prod_{i=1}^k (a_i x^2 + b_i x + c_i)(x + 1)^{m_i} = g(x)(x + 1)^{m_1 + \dots + m_k}$$

  có các hệ số đều không âm. Chọn $$m = m_1 + m_2 + \dots + m_k$$, ta được điều phải chứng minh.
- Khi $$\deg g(x) = n = 2k + 1$$ thì $$g(x)$$ có ít nhất một nghiệm không dương là $$-a$$, $$(a \ge 0)$$. Khi đó $$g(x) = (x + a)h(x)$$, với $$h(x) > 0, \forall x > 0$$ và $$\deg h(x) = 2k$$. Theo trường hợp trên, tồn tại số tự nhiên $$m$$ sao cho $$h(x)(x + 1)^m$$ có các hệ số đều không âm, suy ra đa thức $$g(x)(x + 1)^m$$ cũng có các hệ số đều không âm.

**Bài toán 8.** Cho $$2n$$ số thực đôi một khác nhau $$a_1, a_2, \dots, a_n$$ và $$b_1, b_2, \dots, b_n$$. Điền vào bảng $$n \times n$$ theo quy tắc ô $$(i; j)$$ (hàng $$i$$ và cột $$j$$) là số $$a_i + b_j$$. Chứng minh rằng nếu tích tất cả các số trên các cột bằng nhau thì tích các số ở mỗi hàng cũng bằng nhau.

**Phân tích:** Yêu cầu bài toán là chứng minh nếu tích tất cả các số trên các cột bằng nhau thì tích các số ở mỗi hàng cũng bằng nhau nên nghĩ đến việc xây dựng đa thức có chứa các thừa số.

**Lời giải.** Xét đa thức

$$P(x) = (x + a_1)(x + a_2)\cdots(x + a_n).$$

Rõ ràng $$P(b_j), j = \overline{1, n}$$ là tích các số ở cột thứ $$j$$. Theo giả thiết, ta có

$$P(b_1) = P(b_2) = \dots = P(b_n) = C = \text{const}.$$

Do đó đa thức $$G(x) = P(x) - C$$ là đa thức bậc $$n$$, hệ số cao nhất bằng $$1$$ và có $$n$$ nghiệm phân biệt $$b_1, b_2, \dots, b_n$$. Suy ra

$$G(x) = (x + a_1)(x + a_2)\cdots(x + a_n) - C = (x - b_1)(x - b_2)\cdots(x - b_n).$$

Lần lượt thay $$x = -a_j, j = \overline{1, n}$$ vào đẳng thức trên, ta được

$$-C = (-a_j - b_1)(-a_j - b_2)\cdots(-a_j - b_n),$$

hay

$$(a_j + b_1)(a_j + b_2)\cdots(a_j + b_n) = (-1)^{n+1} \cdot C = \text{const}.$$

Vế trái đẳng thức trên là tích các số ở hàng $$j$$. Từ đây dễ dàng suy ra điều phải chứng minh.

Để xây dựng được đa thức như bài giải là vấn đề rất khó, người giải phải có những tư duy rất giỏi mới nghĩ đến được cách xây dựng này.

**Bài toán 9.** Cho số nguyên $$m > 2$$. Chứng minh rằng với mọi số tự nhiên $$n \ge 3$$ thì số

$$\frac{m^{2^n - 1} - 1}{m - 1} - m^n$$

luôn có một ước số dương có dạng $$m^a + 1$$, với $$a$$ là số tự nhiên.

**Lời giải.** Ta có

$$\frac{m^{2^n - 1} - 1}{m - 1} - m^n = \frac{m^{2^n - 1} + m^n - m^{n+1} - 1}{m - 1}.$$

Đặt $$n + 1 = 2^r \cdot s$$, trong đó $$r, s \in \mathbb{N}$$, $$r < n$$ và $$s$$ lẻ. Xét đa thức

$$P(m) = m^{2^n - 1} + m^n - m^{n+1} - 1 = m^n \left(m^{2^r(2^{n-r} - s)} + 1\right) - \left(m^{2^r \cdot s} + 1\right).$$

Do $$s$$ và $$2^{n-r} - s$$ đều lẻ nên $$P(m)$$ chia hết cho $$m^{2^r} + 1$$, hay $$P(m) = (m^{2^r} + 1) \cdot Q(m)$$, trong đó $$Q(m) \in \mathbb{Z}[m]$$.

Mà $$P(1) = 0$$ nên $$Q(1) = 0$$, hay $$Q(m) = (m - 1) \cdot H(m)$$, trong đó $$H(m) \in \mathbb{Z}[m]$$. Suy ra

$$\frac{m^{2^n - 1} - 1}{m - 1} - m^n = \frac{P(m)}{m - 1} = (m^{2^r} + 1) \cdot H(m),$$

từ đó suy ra điều phải chứng minh.

Trong bài đã xây dựng đa thức để phân tích được số đã cho là tích của hai số nguyên dương, trong đó có một thừa số theo yêu cầu của đề bài.

**Bài toán 10 (Bài P118 – Tạp chí Pi).** Cho số nguyên dương $$k$$ và đa thức hệ số nguyên $$P(x)$$ khác hằng và không có nghiệm nguyên. Tìm đa thức hệ số nguyên $$Q(x)$$ thỏa mãn

$$Q\left(\left\lfloor \frac{n}{k} \right\rfloor\right) \equiv 0 \pmod{P(n)},\quad \forall n \in \mathbb{N}^*.$$

**Phân tích:**
- Theo yêu cầu bài toán, chúng ta cần nghĩ đến việc xây dựng đa thức $$Q(x)$$ sao cho $$Q\left(\left\lfloor \frac{n}{k} \right\rfloor\right)$$ là một tích trong đó có chứa thừa số $$P(n)$$.
- Xuất phát từ hệ thức quen thuộc $$\left\lfloor \frac{n}{k} \right\rfloor \le \frac{n}{k} < \left\lfloor \frac{n}{k} \right\rfloor + 1$$, ta có thể xây dựng đa thức sau và kiểm tra nó thỏa yêu cầu bài toán:
  $$Q(x) = P(kx) \cdot P(kx + 1) \cdots P(kx + k - 1).$$

**Lời giải.** Ta sẽ chứng minh $$Q(x) = P(kx) \cdot P(kx + 1) \cdots P(kx + k - 1)$$ thỏa mãn yêu cầu đề bài. Thật vậy, do $$P(x) \in \mathbb{Z}[x]$$ khác hằng nên $$Q(x) \in \mathbb{Z}[x]$$ khác đa thức $$0$$.

Với mọi số nguyên dương $$n$$, ta có

$$\left\lfloor \frac{n}{k} \right\rfloor \le \frac{n}{k} < \left\lfloor \frac{n}{k} \right\rfloor + 1 \Rightarrow k \cdot \left\lfloor \frac{n}{k} \right\rfloor \le n < k \cdot \left\lfloor \frac{n}{k} \right\rfloor + k,$$

nên $$n \in \left\{ k\left\lfloor \frac{n}{k} \right\rfloor;\; k\left\lfloor \frac{n}{k} \right\rfloor + 1;\; \dots;\; k\left\lfloor \frac{n}{k} \right\rfloor + k - 1 \right\}$$. Do đó trong các số

$$P\left(k\left\lfloor \frac{n}{k} \right\rfloor\right),\; P\left(k\left\lfloor \frac{n}{k} \right\rfloor + 1\right),\; \dots,\; P\left(k\left\lfloor \frac{n}{k} \right\rfloor + k - 1\right)$$

luôn có một số là $$P(n)$$. Chú ý rằng $$P(x)$$ không có nghiệm nguyên nên $$P(n) \ne 0, \forall n \in \mathbb{N}^*$$. Từ đó suy ra $$Q\left(\left\lfloor \frac{n}{k} \right\rfloor\right) \;\vdots\; P(n), \forall n \in \mathbb{N}^*$$. Bài toán được chứng minh.

**Bài toán 11.** Giả sử đa thức hệ số hữu tỷ $$f(x)$$ bậc không bé hơn $$2$$ và dãy số $$a_1, a_2, \dots$$ là dãy số hữu tỉ thỏa mãn điều kiện $$f(a_{n+1}) = a_n, \forall n \ge 1$$. Chứng minh rằng tồn tại số nguyên dương $$N$$ để với mọi số nguyên dương $$n$$ thì $$N a_n$$ là số nguyên.

**Lời giải.** Ta chứng minh $$(a_n)$$ bị chặn, tức là tồn tại số thực $$M$$ sao cho $$\lvert a_n\rvert \le M, \forall n \ge 1$$.

Thật vậy, do $$\deg f \ge 2$$ nên $$\lim_{x \to \infty} \frac{\lvert f(x)\rvert}{\lvert x\rvert} = +\infty$$, do đó tồn tại số thực $$M$$ (có thể chọn $$M \ge \lvert a_1\rvert$$) sao cho khi $$\lvert x\rvert \ge M$$ thì $$\lvert f(x)\rvert \ge \lvert x\rvert$$.

Ta sẽ chứng minh $$\lvert a_n\rvert \le M, \forall n \ge 1$$. Giả sử tồn tại $$a_n$$ sao cho $$\lvert a_n\rvert > M$$, khi đó

$$\lvert a_{n-1}\rvert = \lvert f(a_n)\rvert \ge \lvert a_n\rvert > M \Rightarrow \lvert a_{n-2}\rvert = \lvert f(a_{n-1})\rvert \ge \lvert a_{n-1}\rvert > M \Rightarrow \dots \Rightarrow \lvert a_1\rvert > M,$$

trái với cách chọn $$M$$, vô lý. Vậy $$(a_n)$$ bị chặn.

Do $$f(x) \in \mathbb{Q}[x]$$ nên ta có thể viết $$f(x)$$ dưới dạng

$$f(x) = \frac{b_d x^d + b_{d-1} x^{d-1} + \dots + b_0}{c},$$

trong đó $$b_0, b_1, \dots, b_d, c \in \mathbb{Z}$$. Giả sử $$a_1 = \frac{r}{s}$$, $$r, s \in \mathbb{Z}$$. Ta đặt $$N = s \cdot b_d$$. Bằng quy nạp, ta chứng minh $$N a_n \in \mathbb{Z}, \forall n \ge 1$$. Thật vậy, ta có

$$N a_1 = s \cdot b_d \cdot \frac{r}{s} = r \cdot b_d \in \mathbb{Z}.$$

Giả sử $$N a_n \in \mathbb{Z}$$ với $$n$$ nào đó. Xét đa thức

$$P(x) = \frac{c \cdot N^d}{b_d} \cdot \left(f\left(\frac{x}{N}\right) - a_n\right).$$

Rõ ràng $$P(x) \in \mathbb{Z}[x]$$ và có hệ số bậc cao nhất của $$x$$ bằng $$1$$. Chú ý rằng $$f(a_{n+1}) = a_n$$ nên $$P(N a_{n+1}) = 0$$, hay $$N a_{n+1}$$ là nghiệm hữu tỉ của $$P(x)$$, và do đó là nghiệm nguyên. Phép quy nạp hoàn tất, bài toán được giải quyết.

Ý tưởng hay trong việc giải quyết bài toán là xây dựng đa thức hệ số nguyên có hệ số cao nhất bằng $$1$$ và nhận $$N a_{n+1}$$ làm nghiệm. Việc xây dựng không dễ chút nào.

**Bài toán 12.** Chứng minh rằng mọi đa thức mônic (là đa thức có hệ số cao nhất bằng $$1$$) hệ số thực bậc $$n$$ đều có thể biểu diễn bằng trung bình cộng của hai đa thức mônic hệ số thực bậc $$n$$, trong đó mỗi đa thức có $$n$$ nghiệm thực.

**Lời giải.** Gọi $$f(x)$$ là đa thức monic bậc $$n$$ hệ số thực.

Nếu $$n = 1$$ thì $$f(x) = x + a$$. Xét $$f_1(x) = x$$, $$f_2(x) = x + 2a$$, rõ ràng mỗi đa thức có một nghiệm thực và $$f(x) = \frac{f_1(x) + f_2(x)}{2}$$.

Nếu $$n > 1$$, xét đa thức $$g(x) = (x - 2)(x - 4)\cdots(x - 2(n - 1))$$ có bậc $$n - 1$$ và các đa thức

$$P(x) = x^n - k \cdot g(x),\quad Q(x) = -x^n + k \cdot g(x) + 2 \cdot f(x).$$

Ta chứng minh với $$k$$ đủ lớn, $$P(x)$$ và $$Q(x)$$ có $$n$$ nghiệm thực.

Thật vậy, xét các giá trị của $$g(x)$$ tại $$n$$ điểm $$1, 3, \dots, 2n - 1$$, những giá trị này đan dấu và có giá trị tuyệt đối nhỏ nhất bằng $$1$$ (vì nhiều nhất hai trong các thừa số có giá trị tuyệt đối bằng $$1$$ và các thừa số còn lại có giá trị tuyệt đối lớn hơn $$2$$). Mặt khác, tồn tại hằng số $$c > 0$$ sao cho

$$\lvert x\rvert^n < c \quad \text{và} \quad \lvert 2 \cdot f(x) - x^n\rvert < c$$

với $$0 \le x \le 2n$$. Lấy $$k > c$$ thì $$P(x), Q(x)$$ có giá trị đan dấu tại $$n$$ điểm $$x = 1, 3, \dots, 2n - 1$$, nên $$P(x), Q(x)$$ đều có ít nhất $$n - 1$$ nghiệm thực. Mà chúng là các đa thức bậc $$n$$ nên mỗi đa thức đều có đủ $$n$$ nghiệm thực. Mặt khác, rõ ràng chúng là mônic và trung bình cộng của chúng là $$f(x)$$ nên ta thu được điều phải chứng minh.

Việc xây dựng các đa thức $$P(x), Q(x)$$ đảm bảo được $$f(x)$$ là trung bình cộng của hai đa thức $$P(x)$$ và $$Q(x)$$, nhưng việc các đa thức đó có đủ $$n$$ nghiệm thực cần có đa thức $$g(x)$$ và hệ số $$k$$ để "hiệu chỉnh".

Trên đây là một số bài toán mà quá trình giải có xây dựng đa thức, hy vọng sẽ là nguồn tài liệu tham khảo cho những bạn quan tâm đến vấn đề.

## Tài liệu

1. Hà Huy Khoái, *Số học*, NXB Giáo dục.
2. Lê Anh Vinh (chủ biên), *Định hướng bồi dưỡng học sinh năng khiếu Toán*, NXB Giáo dục.
3. Nguyễn Văn Mậu, *Đa thức đại số và phân thức hữu tỉ*, NXB Giáo dục.
4. Trần Nam Dũng (chủ biên), *Các phương pháp giải toán qua các kỳ thi Olympic*.
5. Tạp chí *Toán học và Tuổi trẻ*, NXB Giáo dục.
6. Tạp chí *Pi*, NXB Giáo dục.
7. Tạp chí *Epsilon*.
8. Các đề thi học sinh giỏi và chọn đội tuyển của các tỉnh.
9. Các đề thi học sinh giỏi và đề đề nghị của cuộc thi Olympic Đồng bằng Bắc Bộ.
