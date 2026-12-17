---
layout: epsilon_article
issue_slug: "so-10"
slug: "02-bat-dang-thuc-khong-shannon"
section: "Toán học hiện đại"
title: "Bất đẳng thức không-Shannon"
author: "Ngô Quang Hưng"
pages: "6–14"
year: 2016
lang: vi
permalink: /epsilon/so-10/bat-dang-thuc-khong-shannon/
---

*Ngô Quang Hưng (LogicBlox)*

> **Tóm tắt:** Tiếp theo bài giới thiệu về entropy, các bất đẳng thức Shannon và vài ứng dụng trong Epsilon số 7, bài này giới thiệu một bất đẳng thức không-Shannon cùng với một số tính chất mà các bất đẳng thức mà hàm entropy phải thoả mãn. Trong hành trình nho nhỏ này, ta sẽ tình cờ gặp một mối quan hệ giữa lý thuyết số và lý thuyết thông tin, và giữa bất đẳng thức thông tin và quy hoạch tuyến tính.

Trước hết, xin tóm tắt lại một số ký hiệu đã được giới thiệu và dùng trong bài trước [5]. Ta chỉ xét các phân bố xác suất trên $$n$$ biến rời rạc $$X_0, \dots, X_n$$, trên các miền $$\chi_1, \dots, \chi_n$$ tương ứng. Ta dùng $$X_S = (X_i)_{i \in S}$$ để ký hiệu một bộ biến ngẫu nhiên có chỉ số trong tập $$S \subseteq [n]$$, và $$x_S = (x_i)_{i \in S} \in \prod_{i \in S} \chi_i$$ để ký hiệu một bộ giá trị cụ thể của các biến này. Entropy của một phân bố cho ta một con số $$H[X_S]$$ với mỗi tập con $$\emptyset \neq S \subseteq [n]$$. Do đó, ta viết $$H(S)$$ thay vì $$H[X_S]$$. Entropy của một phân bố cho trước là một hàm tập hợp $$H : 2^{[n]} - \{\emptyset\} \to \mathbb{R}_+$$. Hàm entropy $$H$$ cũng là một vector trên không gian $$\mathbb{R}_+^{2^n - 1}$$, tại vì có tất cả $$2^n - 1$$ tập con khác rỗng của $$[n]$$, và mỗi tập con là một toạ độ. Với một phân bố khác thì ta lại có entropy khác, nghĩa là một hàm tập hợp khác và một vector khác trong không gian $$\mathbb{R}_+^{2^n - 1}$$. Bài trước đã chứng minh định lý sau đây:

**Định lý 0.1.** Xét một phân bố xác suất liên kết của $$n$$ biến tuỳ ý. Entropy $$H$$ của phân bố này thoả ba tính chất sau đây:
- Tính không âm: $$H(S) \ge 0$$, $$\forall S \subseteq [n], S \neq \emptyset$$.
- Tính đơn điệu: $$H(S) \le H(T)$$, $$\forall S \subseteq T \subseteq [n]$$.
- Tính sub-modular: $$H(S \cup T) + H(S \cap T) \le H(S) + H(T)$$, $$\forall S, T \subseteq [n]$$.

Nói cách khác, entropy $$H$$ là một polymatroid.

Tất cả các bất đẳng thức được thoả mãn bởi mọi polymatroid thì tất nhiên cũng được thoả mãn bởi mọi hàm entropy. Ta gọi chúng là các *bất đẳng thức kiểu-Shannon*.

## 1. Bất đẳng thức Zhang-Yeung

Trong hơn nửa thế kỷ, tất cả các bất đẳng thức entropy mà chúng ta biết thì đều là bất đẳng thức kiểu Shannon. Năm 1998, Zhang và Yeung [7] khám phá ra một bất đẳng thức không chứng minh được bằng các tính chất của polymatroid:

$$2I(C; D) \le I(A; B) + I(A; C, D) + 3I(C; D \mid A) + I(C; D \mid B). \qquad (1)$$

Nhớ rằng thông tin tương hỗ là một hàm tuyến tính của entropy:

$$I(X; Y) = H(X) + H(Y) - H(XY),$$

$$I(X; Y \mid Z) = H(XZ) + H(YZ) - H(XYZ) - H(Z),$$

cho nên bất đẳng thức (1) là một bất đẳng thức entropy. Bất đẳng thức này cho thấy sự tồn tại của một bất đẳng thức đúng với mọi entropy nhưng không đúng với mọi polymatroids. Làm thế nào mà Zhang-Yeung tìm ra và chứng minh được rằng:
1. Bất đẳng thức (1) không suy ra được từ các tính chất của polymatroid?
2. Tất cả các hàm entropy đều phải thoả bất đẳng thức (1)?

### 1.1. Quy hoạch tuyến tính

Ta đi đường vòng để trả lời câu hỏi đầu tiên. Nếu đi đường thẳng thì chỉ cần chỉ ra một polymatroid không thoả mãn bất đẳng thức (1) là xong. Một bất đẳng thức suy ra được từ các tính chất của polymatroids nếu và chỉ nếu nó được thoả mãn bởi tất cả các polymatroids. Nhưng nói vậy thì quá mù mờ, ta cần một phương pháp có hệ thống nào để kiểm tra xem một bất đẳng thức kiểu như $$H(AB) + H(AC) + H(BC) \ge 2H(ABC)$$ có được thoả mãn bởi tất cả các polymatroids (trên 3 biến) hay không.

Nhớ rằng, như đã viết ở trên, một hàm tập hợp $$h : 2^{[n]} \to \mathbb{R}_+$$ cũng được xem như một vector $$\mathbf{h} \in \mathbb{R}_+^{2^n - 1}$$ (vì $$h(\emptyset) = 0$$ trong ngữ cảnh của ta). Ta dùng các tập con không rỗng của $$[n]$$ để đánh chỉ số các toạ độ của vector $$\mathbf{h}$$. Một hàm tập hợp là một polymatroid nếu và chỉ nếu nó nằm trong đa diện $$P = \{\mathbf{M}\mathbf{h} \ge \mathbf{0}, \mathbf{h} \ge \mathbf{0}\}$$, trong đó $$\mathbf{M}$$ là ma trận của các tính chất đơn điệu và sub-modular ở trên. Ví dụ, với tính chất sub-modular trên tập $$S, T$$ thì sẽ có một hàng của ma trận $$\mathbf{M}$$ tương ứng với bất đẳng thức

$$h(S) + h(T) - h(S \cup T) - h(S \cap T) \ge 0.$$

Hàng này của ma trận $$\mathbf{M}$$ có hai số $$1$$ ở các toạ độ $$S, T$$, và hai số $$-1$$ ở các toạ độ $$S \cup T$$ và $$S \cap T$$.

Một bất đẳng thức tuyến tính sẽ có dạng $$\mathbf{c}^T \mathbf{h} \ge 0$$, trong đó $$\mathbf{c} \in \mathbb{R}^{2^n - 1}$$ là một vector hệ số. Ví dụ, trong bất đẳng thức

$$h(AB) + h(AC) + h(BC) - 2h(ABC) \ge 0$$

thì vector $$\mathbf{c}$$ có ba số $$1$$ ở các toạ độ $$AB, AC, BC$$, và một số $$-2$$ ở toạ độ $$ABC$$. Câu hỏi thứ nhất ở trên tương đương với câu hỏi: “làm thế nào để biết là $$\mathbf{c}^T \mathbf{h} \ge 0$$ đúng với mọi $$\mathbf{h} \in P$$?” Lưu ý rằng vector $$\mathbf{0} \in P$$, ta có

$$\mathbf{c}^T \mathbf{h} \ge 0, \forall \mathbf{h} \in P \text{ nếu và chỉ nếu } \min\{\mathbf{c}^T \mathbf{h} \mid \mathbf{M}\mathbf{h} \ge \mathbf{0}, \mathbf{h} \ge \mathbf{0}\} = 0.$$

Bài toán $$\min\{\mathbf{c}^T \mathbf{h} \mid \mathbf{M}\mathbf{h} \ge \mathbf{0}, \mathbf{h} \ge \mathbf{0}\}$$ là một bài toán quy hoạch tuyến tính cơ bản. Và ta có thể giải nó (bằng máy tính) để kiểm tra xem bất đẳng thức $$\mathbf{c}^T \mathbf{h} \ge 0$$ có đúng với mọi polymatroids hay không. Một cách khác là ta dùng tính chất đối ngẫu của quy hoạch tuyến tính; tính chất này nói rằng

$$\min\{\mathbf{c}^T \mathbf{x} \mid \mathbf{A}\mathbf{x} \ge \mathbf{b}, \mathbf{x} \ge \mathbf{0}\} = \max\{\mathbf{b}^T \mathbf{y} \mid \mathbf{A}^T \mathbf{y} \le \mathbf{c}, \mathbf{y} \ge \mathbf{0}\},$$

nếu như một trong hai bài toán có hàm mục tiêu hữu hạn. Bài toán $$\min\{\mathbf{c}^T \mathbf{h} \mid \mathbf{M}\mathbf{h} \ge \mathbf{0}, \mathbf{h} \ge \mathbf{0}\}$$ có quy hoạch đối ngẫu của nó viết là

$$\min\{\mathbf{c}^T \mathbf{h} \mid \mathbf{M}\mathbf{h} \ge \mathbf{0}, \mathbf{h} \ge \mathbf{0}\} = \max\{\mathbf{0}^T \mathbf{y} \mid \mathbf{M}^T \mathbf{y} \le \mathbf{c}, \mathbf{y} \ge \mathbf{0}\}.$$

Bài toán đối ngẫu có hàm mục tiêu hữu hạn (bằng $$0$$) nếu và chỉ nếu nó có nghiệm! Như vậy, ta vừa chứng minh được bổ đề sau[^1]:

**Bổ đề 1.1.** *Bất đẳng thức $$\mathbf{c}^T \mathbf{h} \ge 0$$ đúng với mọi polymatroid $$\mathbf{h}$$ nếu và chỉ nếu hệ bất phương trình sau đây có nghiệm:*

$$\mathbf{M}^T \mathbf{y} \le \mathbf{c}, \quad \mathbf{y} \ge \mathbf{0}.$$

*Trong đó, $$\mathbf{M}$$ là ma trận của các bất đẳng thức sub-modularity và đơn điệu.*

Nói cách khác, bất đẳng thức $$\mathbf{c}^T \mathbf{h} \ge 0$$ đúng nếu mà chỉ nếu ta tìm được các hệ số $$\mathbf{y}$$ không âm và tổ hợp tuyến tính dùng các hệ số $$\mathbf{y}$$ của các bất đẳng thức sub-modularity và đơn điệu “suy ra” $$\mathbf{c}^T \mathbf{h} \ge 0$$ được. “Đối ngẫu trong quy hoạch tuyến tính” nghe có vẻ hơi vang vang, nhưng nó là một tính chất đơn giản; nếu hệ bất phương trình có nghiệm thì ta suy ra được rằng

$$\mathbf{c}^T \mathbf{h} \ge (\mathbf{M}^T \mathbf{y})^T \mathbf{h} = \mathbf{y}^T \mathbf{M}\mathbf{h} \ge \mathbf{y}^T \mathbf{0} = 0.$$

Tất nhiên, chứng minh trực tiếp chiều ngược lại của bổ đề trên mà không dùng quy hoạch tuyến tính thì khó hơn một chút; và làm việc này không cần thiết lắm trong ngữ cảnh của bài viết. Tóm lại, Bổ đề 1.1 cho chúng ta một thuật toán để kiểm tra xem một bất đẳng thức kiểu (1) có phải là bất đẳng thức Shannon hay không? Ta chỉ cần kiểm tra xem hệ bất phương trình tuyến tính tương ứng có nghiệm hay không; bất kỳ một LP-solver nào (như cplex, Gurobi) đều làm được điều này dễ dàng.

### 1.2. Lên không gian nhiều chiều hơn

Bây giờ ta quay lại câu hỏi thứ hai: làm thế nào để chứng minh rằng (1) là một bất đẳng thức mà tất cả các hàm entropy trên 4 biến đều phải thoả? Đây thật sự là câu hỏi mấu chốt cần một phát kiến tuyệt vời của Zhang và Yeung. Đại khái, họ xây dựng một biến ngẫu nhiên thứ 5, gọi là $$R$$, và dùng một bất đẳng thức kiểu Shannon cho phân bố $$(A, B, C, D, R)$$. Biến $$R$$ có một tính chất đặc biệt, mà nhờ đó khi ta “chiếu” bất đẳng thức kiểu Shannon từ không gian $$(A, B, C, D, R)$$ xuống không gian $$(A, B, C, D)$$ thì ta có bất đẳng thức (1).

Một cách nôm na hơn, gọi $$\Gamma_n^*$$ là tập tất cả các hàm entropies $$H$$ của $$n$$ biến, và $$\Gamma_n$$ là tập tất cả các hàm polymatroids của $$n$$ biến. Định lý 0.1 cho ta biết $$\Gamma_n^* \subseteq \Gamma_n$$. Ngoài ra, $$\Gamma_n$$ là một tập lồi, và $$\Gamma_n^*$$ không phải là tập đóng, nhưng bao đóng của nó cũng là một tập lồi. Một bất đẳng thức như $$\mathbf{c}^T \mathbf{h} \ge 0$$, nếu đúng với mọi polymatroid, thì chẳng qua là vì $$\mathbf{c}^T \mathbf{h}$$ là một siêu phẳng nằm ngoài $$\Gamma_n$$; vector $$\mathbf{c}$$ là một pháp tuyến của siêu phẳng này. Một bất đẳng thức như (1) đúng với $$\Gamma_n^*$$ nhưng không đúng với $$\Gamma_n$$ thì phải là một siêu phẳng nằm ngoài tập $$\Gamma_n^*$$ và cắt vào trong $$\Gamma_n$$. Ở trên ta đã chứng minh rằng cái siêu phẳng tương ứng với (1) cắt $$\Gamma_4$$. Để chứng minh rằng nó nằm ngoài $$\Gamma_4^*$$, ta tìm một siêu phẳng nằm ngoài $$\Gamma_5$$ sao cho “hình chiếu” của nó xuống không gian $$(A, B, C, D)$$ chính là siêu phẳng tương ứng với (1).

Cụ thể hơn, ta ghi lại toàn bộ phương pháp của Zhang-Yeung dùng một chứng minh mới hơn [2].

**Bổ đề 1.2.** *Gọi $$A, B, C, D$$ là bốn biến từ một phân bố liên kết nào đó. Thì, tồn tại một biến ngẫu nhiên $$R$$ phân bố liên kết với $$A, B, C, D$$, với các tính chất như sau:*
*(i) Phân bố ngoại vi của $$(A, B, C)$$ và $$(A, B, R)$$ giống hệt nhau (với $$C$$ thay bằng $$R$$)*
*(ii) $$I(CD; R \mid AB) = 0$$.*

*Tóm tắt.* Gọi $$p(a, b, c, d)$$ là hàm cân nặng xác suất của phân bố liên kết của $$(A, B, C, D)$$. Gọi $$R$$ là một biến ngẫu nhiên mới có cùng miền với $$C$$, và định nghĩa hàm cân nặng xác suất

$$p'(a, b, c, d, r) = \frac{p(a, b, c, d) \sum_d p(a, b, r, d)}{\sum_{c, d} p(a, b, c, d)}.$$

Dễ thấy rằng $$\sum_r p'(a, b, c, d, r) = p(a, b, c, d)$$: nghĩa là phân bố ngoại vi trên $$(A, B, C, D)$$ của $$p'$$ chính là phân bố cũ của $$(A, B, C, D)$$. Và từ đó ta cũng có $$p'$$ là một hàm cân nặng xác suất (tổng bằng $$1$$). Từ đây, kết thúc chứng minh bổ đề chỉ còn là cơ bắp.

Ta viết lại bất đẳng thức (1) một chút. Trước hết, chuyển $$I(C; D)$$ sang vế phải và sắp xếp lại, dễ thấy bất đẳng thức (1) tương đương với bất đẳng thức sau đây:

$$\begin{aligned}
I(C; D) &\le I(A; B) + 2I(C; D \mid A) + I(C; D \mid B) + I(A; C, D) + I(C; D \mid A) - I(C; D) \\
&= I(A; B) + 2I(C; D \mid A) + I(C; D \mid B) + H(A) + H(CD) - H(ACD) \\
&\quad + H(AC) + H(AD) - H(ACD) - H(A) - H(C) - H(D) + H(CD) \\
&= I(A; B) + 2I(C; D \mid A) + I(C; D \mid B) \\
&\quad + H(CD) + H(AC) - H(ACD) - H(D) + H(AD) + H(CD) - H(ACD) - H(C) \\
&= I(A; B) + 2I(C; D \mid A) + I(C; D \mid B) + I(A; D \mid C) + I(A; C \mid D).
\end{aligned}$$

Sau đó, đổi biến $$A \leftrightarrow C$$ và $$B \leftrightarrow D$$ thì ta có (1) tương đương với (2) dưới đây.

**Định lý 1.3 (Zhang-Yeung).** *Gọi $$A, B, C, D$$ là các biến ngẫu nhiên từ một phân bố liên kết bất kỳ, thì*

$$I(A; B) \le 2I(A; B \mid C) + I(A; C \mid B) + I(B; C \mid A) + I(A; B \mid D) + I(C; D). \qquad (2)$$

*Chứng minh.* Gọi $$R$$ là biến ngẫu nhiên từ Bổ đề 1.2. Lưu ý rằng thông tin tương hỗ (giữa hai biến) và thông tin tương hỗ có điều kiện là các đại lượng không âm. Ta có

$$\begin{aligned}
I(A; B) &\le I(A; B) \\
&\quad + I(C; R \mid A) + I(C; D \mid R) + I(AB; R \mid CD) + I(D; R \mid B) \\
&\quad + I(A; B \mid RD) + I(D; R \mid A) + I(R; C \mid B) + I(A; B \mid CR) + I(C; R \mid ABD) \\
&= 2I(A; B \mid C) + I(A; C \mid B) + I(B; C \mid A) + I(A; B \mid D) + I(C; D) \\
&\quad + 2I(CD; R \mid AB) & (= 0) \\
&\quad + I(A; B \mid R) - I(A; B \mid C) & (= 0) \\
&\quad + I(A; R \mid B) - I(A; C \mid B) & (= 0) \\
&\quad + I(B; R \mid A) - I(B; C \mid A). & (= 0)
\end{aligned}$$

## 2. Bất đẳng thức thông tin và bất đẳng thức nhóm

**Định nghĩa 2.1 (Bất đẳng thức thông tin).** Nếu bất đẳng thức

$$\mathbf{c}^T \mathbf{h} \ge 0,$$

đúng với mọi $$\mathbf{h} \in \Gamma_n^*$$ thì nó gọi là một *bất đẳng thức thông tin*.

Do tất cả các hàm entropy đều là polymatroid, tất cả các bất đẳng thức Shannon đều là các bất đẳng thức thông tin. Ngược lại, có một số vô hạn [4] các bất đẳng thức thông tin không phải là bất đẳng thức Shannon. Ví dụ cụ thể là bất đẳng thức (1). Bổ đề 1.1 đã cho ta biết cách (bằng một thuật toán) kiểm tra xem một bất đẳng thức có phải là bất đẳng thức Shannon hay không. Từ đó nảy ra câu hỏi rất tự nhiên là: có kết quả nào cho chúng ta một thuật toán xác minh một bất đẳng thức thông tin không? Tiếc rằng cho đến nay chưa có kết quả nào như vậy. Tuy nhiên, có một kết quả thú vị của Chan và Yeung [1] liên kết bất đẳng thức thông tin và cái gọi là “bất đẳng thức nhóm”.

**Định nghĩa 2.2 (Hàm đặc tính nhóm).** Gọi $$h : 2^{[n]} - \{\emptyset\} \to \mathbb{R}_+$$ là một hàm tập hợp. Hàm này được gọi là *hàm đặc tính nhóm*[^2] nếu tồn tại một nhóm hữu hạn $$G$$, và $$n$$ nhóm con $$G_1, \dots, G_n$$, sao cho

$$h(S) = \log_2 \frac{\lvert G \rvert}{\lvert G_S \rvert}, \quad \forall S \subseteq [n], S \neq \emptyset.$$

Trong đó, $$G_S = \bigcap_{i \in S} G_i$$ là một nhóm con của $$G$$. Gọi $$\Upsilon_n$$ là tập tất cả các hàm đặc tính nhóm vừa định nghĩa.

**Định nghĩa 2.3 (Bất đẳng thức nhóm).** Nếu bất đẳng thức $$\mathbf{c}^T \mathbf{h} \ge 0$$ đúng với mọi $$\mathbf{h} \in \Upsilon_n$$, thì nó được gọi là một *bất đẳng thức nhóm*. Cụ thể hơn, một bất đẳng thức nhóm là bất đẳng thức có dạng

$$\sum_{\emptyset \neq S \subseteq [n]} c(S) \cdot \log_2 \frac{\lvert G \rvert}{\lvert G_S \rvert} \ge 0, \qquad (3)$$

sao cho nó đúng với mọi nhóm hữu hạn $$G$$ và $$n$$ nhóm con $$G_1, \dots, G_n$$. (Nhớ rằng $$G_S = \bigcap_{i \in S} G_i$$.)

Ta đã gặp nhiều bất đẳng thức thông tin [5], nhưng chưa gặp bất đẳng thức nhóm nào. Đòi hỏi (3) đúng với mọi nhóm hữu hạn và $$n$$ nhóm con có vẻ rất mạnh. Có tồn tại bất đẳng thức nhóm nào hay không? Trước hết ta xét một ví dụ đơn giản:

**Ví dụ 2.4.** Gọi $$G$$ là một nhóm hữu hạn bất kỳ, và $$G_1, G_2$$ là hai nhóm con. Ta có

$$\log_2 \frac{\lvert G \rvert}{\lvert G_1 \rvert} + \log_2 \frac{\lvert G \rvert}{\lvert G_2 \rvert} - \log_2 \frac{\lvert G \rvert}{\lvert G_1 \cap G_2 \rvert} \ge 0.$$

Để chứng minh bất đẳng thức này, ta viết nó ở dạng khác: $$\lvert G \rvert \cdot \lvert G_1 \cap G_2 \rvert \ge \lvert G_1 \rvert \cdot \lvert G_2 \rvert$$. Định nghĩa $$G_1 \circ G_2 = \{a \circ b \mid a \in G_1, b \in G_2\}$$[^3], thì ta có thể chứng minh

$$\lvert G_1 \rvert \cdot \lvert G_2 \rvert = \lvert G_1 \times G_2 \rvert = \lvert G_1 \circ G_2 \rvert \cdot \lvert G_1 \cap G_2 \rvert \le \lvert G \rvert \cdot \lvert G_1 \cap G_2 \rvert.$$

**Bài tập 2.5.** Chứng minh rằng $$\lvert G_1 \times G_2 \rvert = \lvert G_1 \circ G_2 \rvert \cdot \lvert G_1 \cap G_2 \rvert$$, với mọi nhóm con $$G_1, G_2$$ của một nhóm $$G$$ hữu hạn.

Kết quả rất đẹp của Chan và Yeung [1] là định lý sau đây:

**Định lý 2.6.** *Bất đẳng thức $$\mathbf{c}^T \mathbf{h} \ge 0$$ là bất đẳng thức thông tin nếu và chỉ nếu nó là bất đẳng thức nhóm.*

*Chứng minh.* Trước khi chứng minh, ta thảo luận một chút về kết quả này. Thoạt nhìn, nó hơi có vẻ lừa đảo vì nó chỉ chuyển từ một câu hỏi khó về lý thuyết thông tin sang một câu hỏi khó trong lý thuyết nhóm. Nó không cho chúng ta thông tin gì về phương pháp để xác minh xem một bất đẳng thức có phải là bất đẳng thức thông tin hay bất đẳng thức nhóm hay không. Mặt khác, liên hệ này lại rất thú vị. Để chứng minh một bất đẳng thức nhóm mới, ta chỉ cần chứng minh bất đẳng thức thông tin mới mà không cần biết gì về lý thuyết nhóm. Quyển sách của Yeung [6] có một vài ví dụ bất đẳng thức nhóm mới chứng minh được bằng lý thuyết thông tin mà trước đó các nhà đại số chưa biết. Ngược lại, nhờ định lý này mà các nhà lý thuyết thông tin có thể “cầu cứu” các nhà đại số, nhờ họ chứng minh hộ bất đẳng thức cho mình.

Bây giờ ta chứng minh định lý. Gọi $$\overline{\Gamma}_n^*$$ là bao đóng của tập $$\Gamma_n^*$$, và $$\operatorname{conv}(\Upsilon_n)$$ là bao đóng lồi của tập $$\Upsilon_n$$. Ta quan sát rằng

- Bất đẳng thức $$\mathbf{c}^T \mathbf{h} \ge 0$$ là bất đẳng thức thông tin nếu và chỉ nếu $$\Gamma_n^* \subseteq \{\mathbf{h} \in \mathbb{R}^{2^n - 1} \mid \mathbf{c}^T \mathbf{h} \ge 0\}$$. Do tập $$\{\mathbf{h} \in \mathbb{R}^{2^n - 1} \mid \mathbf{c}^T \mathbf{h} \ge 0\}$$ là tập đóng và lồi, điều này tương đương với

$$\overline{\Gamma}_n^* \subseteq \{\mathbf{h} \in \mathbb{R}^{2^n - 1} \mid \mathbf{c}^T \mathbf{h} \ge 0\}. \qquad (4)$$

- Tương tự như vậy, bất đẳng thức $$\mathbf{c}^T \mathbf{h} \ge 0$$ là bất đẳng thức nhóm nếu và chỉ nếu

$$\operatorname{conv}(\Upsilon_n) \subseteq \{\mathbf{h} \in \mathbb{R}^{2^n - 1} \mid \mathbf{c}^T \mathbf{h} \ge 0\}. \qquad (5)$$

Để chứng minh rằng (4) tương đương với (5), ta chứng minh $$\overline{\Gamma}_n^* = \operatorname{conv}(\Upsilon_n)$$ bằng hai bước. Bổ đề 2.7 chứng minh rằng $$\Upsilon_n \subseteq \Gamma_n^*$$; do đó $$\operatorname{conv}(\Upsilon_n) \subseteq \overline{\Gamma}_n^*$$ vì $$\overline{\Gamma}_n^*$$ là một hình nón lồi [6]. Bổ đề 2.8 chứng minh chiều ngược lại $$\overline{\Gamma}_n^* \subseteq \operatorname{conv}(\Upsilon_n)$$.

**Bổ đề 2.7.** *Ta có $$\Upsilon_n \subseteq \Gamma_n^*$$, nghĩa là mọi hàm đặc tính nhóm đều là hàm entropy.*

*Chứng minh.* Gọi $$h \in \Upsilon_n$$ là một hàm đặc tính nhóm, và $$G$$ là một nhóm hữu hạn với các nhóm con $$G_1, \dots, G_n$$ sao cho $$h(S) = \log_2 \frac{\lvert G \rvert}{\lvert G_S \rvert}$$ với mọi $$\emptyset \neq S \subseteq [n]$$. Xét không gian xác suất $$\Omega = G$$ với phân bố đều $$p(g) = \frac{1}{\lvert G \rvert}$$ với mọi $$g \in G$$. Với mọi $$i \in [n]$$, định nghĩa biến ngẫu nhiên $$X_i : \Omega \to 2^G$$ như sau $$X_i(g) = gG_i$$ – là lớp trái[^4] của nhóm $$G_i$$. Với một tập $$S \subseteq [n]$$ và bộ $$(g_i)_{i \in S}$$ bất kỳ, dễ thấy

$$\begin{aligned}
\operatorname{Prob}[X_i = g_i G_i, \forall i \in S] &= \operatorname{Prob}_{g \in \Omega}[g G_i = g_i G_i, \forall i \in S] \\
&= \operatorname{Prob}_{g \in \Omega}[g \in g_i G_i, \forall i \in S] \\
&= \frac{\lvert \bigcap_{i \in S} g_i G_i \rvert}{\lvert G \rvert}.
\end{aligned}$$

Nếu $$\bigcap_{i \in S} g_i G_i \neq \emptyset$$, lấy một phần tử $$a \in \bigcap_{i \in S} g_i G_i$$ tuỳ ý, thì ta có

$$\bigcap_{i \in S} g_i G_i = \bigcap_{i \in S} a G_i = a \bigcap_{i \in S} G_i = a G_S.$$

Vậy thì $$\bigcap_{i \in S} g_i G_i$$ hoặc là tập rỗng hoặc có kích thước bằng đúng $$\lvert G_S \rvert$$. Hơn nữa, có tổng cộng $$\lvert G \rvert / \lvert G_S \rvert$$ tập không rỗng như thế. Do đó,

$$\frac{\lvert \bigcap_{i \in S} g_i G_i \rvert}{\lvert G \rvert} = \begin{cases} \frac{\lvert G_S \rvert}{\lvert G \rvert} & \text{nếu } \bigcap_{i \in S} g_i G_i \neq \emptyset \\ 0 & \text{nếu } \bigcap_{i \in S} g_i G_i = \emptyset. \end{cases}$$

Từ đó, dễ thấy $$H[X_S] = \log_2(\lvert G \rvert / \lvert G_S \rvert)$$ và $$h \in \Gamma_n^*$$.

**Bổ đề 2.8.** *Ta có $$\overline{\Gamma}_n^* \subseteq \operatorname{conv}(\Upsilon_n)$$, với mọi $$n \ge 1$$.*

*Chứng minh.* Ta theo trình bày của Lun [3]. Gọi $$h \in \Gamma_n^*$$ là một hàm entropy tuỳ ý, nghĩa là có $$n$$ biến ngẫu nhiên $$X_1, \dots, X_n$$ sao cho $$H(S) = h(S)$$. Để đơn giản, ta giả sử là miền $$\chi_i$$ của biến $$X_i$$ là miền hữu hạn, và cụ thể hơn là các xác suất đều là số hữu tỉ. (Trong trường hợp tổng quát, ta dùng một chuỗi số hữu tỉ tiến đến số vô tỉ.) Ta chứng minh rằng tồn tại một chuỗi $$f^{(r)} \in \Upsilon_n$$ sao cho $$\lim_{r \to \infty} f^{(r)} / r = h$$.

Gọi $$q$$ là mẫu số chung của các xác suất $$\operatorname{Prob}[X_{[n]} = x_{[n]}]$$. Chọn $$r = q, 2q, 3q, \dots$$ là một bội số của $$q$$, và $$A$$ là một ma trận $$n \times r$$ sao cho mỗi cột $$x_{[n]}$$ của $$A$$ xuất hiện đúng $$r \cdot \operatorname{Prob}[X_{[n]} = x_{[n]}]$$ lần.

Với $$\emptyset \neq S \subseteq [n]$$, gọi $$A_S$$ là ma trận con của $$A$$ xây dựng bằng cách lấy các hàng số $$i$$ của $$A$$ với $$i \in S$$. Dễ thấy rằng, một cột $$x_S$$ xuất hiện trong $$A_S$$ đúng $$r \cdot \operatorname{Prob}[X_S = x_S]$$ lần.

Gọi $$G = S_r$$ là nhóm hoán vị của các cột của $$A$$. Gọi $$G_i$$ là nhóm các hoán vị các cột của $$A$$ sao cho hàng thứ $$i$$ của $$A$$ không thay đổi. Vậy thì $$G_S$$ là nhóm các hoán vị làm cho ma trận $$A_S$$ không đổi. Dễ thấy rằng

$$\lvert G_S \rvert = \prod_{x_S \in \prod_{i \in S} \chi_i} (r \cdot \operatorname{Prob}[X_S = x_S])!$$

Dùng xấp xỉ Stirling, ta có

$$\begin{aligned}
\lim_{r \to \infty} \frac{1}{r} \log_2 \frac{\lvert G \rvert}{\lvert G_S \rvert} &= \lim_{r \to \infty} \frac{1}{r} \log_2 \frac{r!}{\prod_{x_S} (r \cdot \operatorname{Prob}[X_S = x_S])!} \\
&= \lim_{r \to \infty} \frac{1}{r} \left( r \log_2 r - \sum_{x_S} (r \cdot \operatorname{Prob}[X_S = x_S]) \log_2(r \cdot \operatorname{Prob}[X_S = x_S]) + O(\log_2 r) \right) \\
&= \lim_{r \to \infty} \left( \log_2 r - \sum_{x_S} \operatorname{Prob}[X_S = x_S] \log_2(r \cdot \operatorname{Prob}[X_S = x_S]) \right) \\
&= \lim_{r \to \infty} \left( - \sum_{x_S} \operatorname{Prob}[X_S = x_S] \log_2 \operatorname{Prob}[X_S = x_S] \right) \\
&= - \sum_{x_S} \operatorname{Prob}[X_S = x_S] \log_2 \operatorname{Prob}[X_S = x_S] \\
&= H[X_S] \\
&= h(S).
\end{aligned}$$

Định nghĩa $$f^{(r)} = \log_2 \frac{\lvert G \rvert}{\lvert G_S \rvert}$$ thì ta có $$\lim_{r \to \infty} f^{(r)} / r = h$$.

## Tài liệu

[1] CHAN, T. H., AND YEUNG, R. W. On a relation between information inequalities and group theory. *IEEE Trans. Information Theory* 48, 7 (2002), 1992–1995.

[2] DOUGHERTY, R., FREILING, C. F., AND ZEGER, K. Non-shannon information inequalities in four random variables. *CoRR* abs/1104.3602 (2011).

[3] LUN, D. S. A relationship between information inequalities and group theory, 2002.

[4] MATUS, F. Infinitely many information inequalities. In *2007 IEEE International Symposium on Information Theory* (June 2007), pp. 41–44.

[5] NGÔ QUANG HƯNG. Bất đẳng thức kiểu Shannon và vài ứng dụng. *Epsilon*, 7 (Feb 2016).

[6] YEUNG, R. W. *A first course in information theory*. Information Technology: Transmission, Processing and Storage. Kluwer Academic/Plenum Publishers, New York, 2002. With a foreword by Toby Berger, With 1 CD-ROM.

[7] ZHANG, Z., AND YEUNG, R. W. On characterization of entropy function via information inequalities. *IEEE Trans. Inform. Theory* 44, 4 (1998), 1440–1452.

[^1]: Đây chẳng qua là một dạng của bổ đề Farkas.
[^2]: Group-characterizable function.
[^3]: $$G_1 \circ G_2$$ không nhất thiết là nhóm con của $$G$$.
[^4]: Left coset.
