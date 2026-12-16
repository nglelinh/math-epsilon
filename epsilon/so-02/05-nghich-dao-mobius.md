---
layout: epsilon_article
issue_slug: "so-02"
slug: "05-nghich-dao-mobius"
section: "Chuyên đề"
title: "Nghịch đảo Möbius"
author: "Ngô Quang Hưng"
pages: "41–52"
year: 2015
lang: vi
permalink: /epsilon/so-02/nghich-dao-mobius/
---

*Ngô Quang Hưng (Đại học Buffalo, Mỹ)*

Phép nghịch đảo Möbius khởi nguyên là một công thức trong lý thuyết số. Đến những năm 1960 thì Giáo sư Gian-Carlo Rota cho chúng ta thấy công thức trong lý thuyết số là một trường hợp đặc biệt của một công thức áp dụng trên các tập thứ tự bán phần (poset). Công thức Möbius tổng quát có nhiều ứng dụng trong Toán và Máy Tính. Trong bài này ta rảo qua chứng minh của phép nghịch đảo Möbius trên các tập thứ tự bán phần và một vài ứng dụng của nó.

## 1. Ba ví dụ

### 1.1. Toán tổ hợp

Công thức inclusion-exclusion nói rằng, để đếm tổng số nhóc tì có Chí Phèo là bố hoặc thị Nở là mẹ, thì ta cộng số con của Chí Phèo với số con của thị Nở trừ đi số con chung. Nói cách khác, cho $$n$$ tập hợp hữu hạn $$A_1, \dots, A_n$$ thì ta có thể tính lực lượng của hội của chúng bằng công thức:

$$\left\lvert \bigcup_{i=1}^n A_i \right\rvert = \sum_{i=1}^n \lvert A_i \rvert - \sum_{1 \le i < j \le n} \lvert A_i \cap A_j \rvert + \sum_{1 \le i < j < k \le n} \lvert A_i \cap A_j \cap A_k \rvert - \dots + (-1)^{n-1} \lvert A_1 \cap \dots \cap A_n \rvert$$

Công thức này một số sách nói là của Abraham de Moivre; nhưng có vẻ nó xuất hiện năm 1854 từ một bài báo của Daniel da Silva, và lần nữa năm 1883 trong một bài báo của Joseph Sylvester [11].

**Bài tập 1.1.** Năm 1891, François Édouard Anatole Lucas (cha đẻ bài toán tháp Hà Nội) đặt câu hỏi sau đây: “cho một cái bàn tròn và $$m$$ cặp vợ chồng, có bao nhiêu cách để xếp họ ngồi nam nữ xen kẽ sao cho không cặp vợ chồng nào ngồi kề nhau?” Ta có thể dùng công thức IE để trả lời câu hỏi của Lucas.

### 1.2. Lý thuyết số

Trong lý thuyết số có một công thức gọi là công thức nghịch đảo Möbius [10], xinh hơn hoa hậu! Công thức này phát biểu như sau: Cho 2 hàm số $$f, g$$ bất kỳ trên miền số nguyên dương, ta có

$$f(n) = \sum_{d \mid n} g(d), \quad \forall n \ge 1$$

tương đương với

$$g(n) = \sum_{d \mid n} \mu(d) f(n/d), \quad \forall n \ge 1$$

trong đó $$\mu(d)$$ là hàm Möbius định nghĩa như sau

$$\mu(d) = \begin{cases} 1 & d \text{ là tích của một số chẵn các số nguyên tố khác nhau} \\ -1 & d \text{ là tích của một số lẻ các số nguyên tố khác nhau} \\ 0 & d \text{ có ước số là bình phương của một số nguyên tố} \end{cases}$$

August Ferdinand Möbius là một nhà thiên văn người Đức, từng là trợ lý của Gauss; ông cũng là tác giả của cái băng Möbius lừng danh trong hình học Tô-pô.

### 1.3. Hình tô-pô

Công thức đa diện Euler phát biểu rằng $$v - e + f = 2$$, trong đó $$v, e, f$$ là tổng số đỉnh, cạnh, và mặt của một khối đa diện ba chiều. Euler khám phá ra công thức này năm 1752, nhưng có vẻ như Descartes cũng đã biết nó từ 1640. Trăm năm sau, năm 1852, Schläfli phát biểu công thức tổng quát cho các đa diện lồi trong không gian $$n$$-chiều, nhưng chứng minh đúng phải chờ đến người khổng lồ Henri Poincaré (1893, [4]).

Công thức Euler tổng quát, cũng gọi là công thức Euler–Poincaré, phát biểu như sau. Gọi $$F_i$$ là tổng số “mặt” $$i$$-chiều của đa diện $$n$$ chiều (“mặt” 0-chiều là đỉnh, mặt 1-chiều là cạnh, vân vân). Ta quy ước $$F_n = 1$$ và $$F_{-1} = 1$$ để viết cho tiện. Thì ta có công thức Euler–Poincaré

$$\sum_{i=-1}^n (-1)^i F_i = 0.$$

### 1.4. Gian-Carlo Rota

Năm 1964, trong bài đầu tiên của một chuỗi bài báo kinh điển đặt nền móng cho lý thuyết tổ hợp đại số [5], Gian-Carlo Rota cho chúng ta biết cả ba công thức trên chẳng qua là trường hợp đặc biệt của phương pháp tính nghịch đảo Möbius trên các tập hợp thứ tự một phần (partially ordered set, hay poset). Mà phương pháp nghịch đảo Möbius trên posets thì chẳng qua chỉ là phát biểu sau đây: nếu $$A$$ là một ma trận vuông khả nghịch, thì $$x = Ay$$ tương đương với $$y = A^{-1}x$$. Đại số tuyến tính muôn năm! Rota có quyển sách rất thú vị có nhiều giai thoại nổi tiếng trong giới chuyên môn tên là *“Indiscrete Thoughts”* [6].

Dưới đây chúng ta duyệt qua phương pháp của Rota, chứng minh cả ba công thức trên, và chứng minh bổ đề Sauer–Shelah để tự thưởng công.

## 2. Nghịch đảo Möbius trên posets

### 2.1. Tập hợp thứ tự bán phần (Poset)

Poset đại khái là một tập hợp mà ta có thể so sánh lớn nhỏ giữa một số cặp phần tử nhưng không nhất thiết là so được tất cả các cặp. Thứ tự lớn nhỏ này có tính bắc cầu (transitive) và không tạo ra thứ tự luẩn quẩn.

Cụ thể hơn, một poset (tập thứ tự bán phần) là một cặp $$(P, \preceq)$$ trong đó $$P$$ là một tập hợp và $$\preceq$$ là một quan hệ nhị phân (hay quan hệ hai ngôi) giữa các phần tử của $$P$$ thỏa mãn 3 tính chất:

1. $$x \preceq y$$ và $$y \preceq z$$ suy ra $$x \preceq z$$, với mọi $$x, y, z \in P$$ (tính bắc cầu – transitive).
2. $$x \preceq x$$, $$\forall x \in P$$ (tính phản xạ – reflexive).
3. $$x \preceq y$$ và $$y \preceq x$$ suy ra $$x = y$$ (tính phản xứng – antisymmetric).

**Ví dụ 2.1.** $$P = B_n$$ là tập tất cả các tập con của $$[n]$$ và quan hệ nhị phân là $$\subseteq$$, nghĩa là $$X \preceq Y$$ nếu và chỉ nếu $$X \subseteq Y$$. Cái poset này gọi là đại số Bool (Boolean algebra). Xem ví dụ trên Hình 5.1.

![Hình 5.1: Đại số Bool B3](/public/epsilon/so-02/figures/fig5-1-bool-b3.svg)

**Ví dụ 2.2.** $$P = D_n$$ là tập tất cả các ước số dương của $$n$$, quan hệ nhị phân là quan hệ “chia hết”, nghĩa là $$i \preceq j$$ nếu và chỉ nếu $$i \mid j$$. Ký hiệu $$i \mid j$$ nghĩa là $$j$$ chia hết cho $$i$$ (hay $$i$$ chia hết $$j$$). Xem ví dụ trên Hình 5.2.

![Hình 5.2: Poset các ước số của 60](/public/epsilon/so-02/figures/fig5-2-poset-60.svg)

**Ví dụ 2.3.** $$P$$ là tập tất cả các “mặt” (faces) của một đa diện (polytope) trong không gian $$n$$ chiều; và $$x \preceq y$$ nếu mặt $$x$$ chứa trong mặt $$y$$. Mặt rỗng cũng là một mặt với chiều $$-1$$, và toàn bộ đa diện là một mặt với số chiều bằng $$n$$. Poset này còn gọi là *face lattice* của polytope. Xem ví dụ trên Hình 5.3.

![Hình 5.3: Face lattice của hình Pyramid](/public/epsilon/so-02/figures/fig5-3-pyramid.svg)

### 2.2. Hàm Möbius của poset

Những điều ta viết sau đây đúng cho một trường $$K$$ tùy hỉ và các posets vô hạn (miễn là nó hữu hạn địa phương[^1]). Để cho đơn giản, ta phát biểu các kết quả với $$K = \mathbb{C}$$ và các posets hữu hạn thôi.

Gọi $$(P, \preceq)$$ là một poset hữu hạn. Ta xét các ma trận $$\alpha$$ kích thước $$\lvert P \rvert \times \lvert P \rvert$$ sao cho $$\alpha(x, y) = 0$$ nếu $$x \npreceq y$$. Khi $$x \preceq y$$ thì $$\alpha(x, y) \in \mathbb{C}$$ tùy hỉ. Tập các ma trận này gọi là *đại số kề* (incidence algebra) của $$P$$, ký hiệu là $$I(P)$$. Trong đại số kề thì ma trận $$\delta$$ định nghĩa bằng

$$\delta(x, y) = \begin{cases} 1 & x = y \\ 0 & x \neq y \end{cases}$$

là ma trận đơn vị.

**Định lý 2.4.** *Cho trước poset $$(P, \preceq)$$ trong đó $$P$$ hữu hạn. Xét một ma trận $$\alpha \in I(P)$$ tùy ý thì $$\alpha$$ khả nghịch nếu và chỉ nếu $$\alpha(x, x) \neq 0, \forall x \in P$$.*

*Chứng minh.* Nếu ta vẽ “đồ thị” của $$P$$ bằng cách xem $$P$$ như tập các đỉnh và vẽ một mũi tên từ $$x$$ đến $$y$$ nếu $$x \preceq y$$ (như trong Hình 5.1 và 5.2) thì ta có một đồ thị có hướng nhưng không có vòng tròn (directed acyclic graph). Do đó, tồn tại một cách liệt kê tất cả các phần tử của $$P$$ từ trái sang phải sao cho tất cả các mũi tên đều trỏ sang phải hoặc trỏ vào chính nó (loop trong đồ thị). Thứ tự này gọi là *trật tự tô-pô* (topological ordering) của đồ thị, là một bài tập cơ bản khi học các thuật toán duyệt đồ thị.

Nếu ta viết các ma trận $$\alpha \in I(P)$$ mà các hàng và cột đánh chỉ số theo thứ tự này thì ta có các ma trận tam giác trên (upper-triangular). Do đó $$\alpha$$ khả nghịch nếu và chỉ nếu $$\alpha(x, x) \neq 0, \forall x$$, nghĩa là các phần tử trên đường chéo khác không. Lưu ý rằng ma trận nghịch đảo cũng là ma trận tam giác trên, và do đó cũng thuộc về đại số kề. $$\blacksquare$$

Một thành viên quan trọng của đại số kề $$I(P)$$ là ma trận $$\zeta$$, gọi là *hàm zeta* của $$P$$, định nghĩa bằng

$$\zeta(x, y) = \begin{cases} 1 & x \preceq y \\ 0 & x \npreceq y \end{cases}$$

**Định nghĩa 2.5 (Hàm Möbius của một poset).** Hàm Möbius của poset $$(P, \preceq)$$, ký hiệu là $$\mu$$, chính là ma trận nghịch đảo của hàm zeta $$\zeta$$. (Theo Định lý 2.4 thì $$\zeta$$ khả nghịch.)

Kế đến ta mô tả một công thức đệ quy để tính hàm Möbius của một poset. Từ định nghĩa của phép nhân ma trận, với $$\alpha, \beta \in I(P)$$ bất kỳ ta có

$$(\alpha \beta)(x, y) = \sum_{z \in P} \alpha(x, z)\beta(z, y) = \sum_{x \preceq z \preceq y} \alpha(x, z)\beta(z, y),$$

tại vì nếu $$x \npreceq z$$ thì $$\alpha(x, z) = 0$$, còn nếu $$z \npreceq y$$ thì $$\beta(z, y) = 0$$. Do đó, từ $$\mu \zeta = \delta$$ ta suy ra

$$\delta(x, y) = \sum_{x \preceq z \preceq y} \mu(x, z)\zeta(z, y) = \sum_{x \preceq z \preceq y} \mu(x, z).$$

Hay viết cụ thể hơn thì với mọi $$x, y \in P$$ ta có

$$\sum_{x \preceq z \preceq y} \mu(x, z) = \begin{cases} 1 & \text{nếu } x = y \\ 0 & \text{nếu } x \neq y. \end{cases} \qquad (5.1)$$

Đẳng thức (5.1) suy ra công thức quy nạp để tính $$\mu(x, y)$$:

$$\mu(x, y) = \begin{cases} 1 & x = y \\ -\sum_{x \preceq z \prec y} \mu(x, z) & x \prec y \\ 0 & x \npreceq y \end{cases}$$

Từ công thức này ta suy ra giá trị hàm Möbius cho ba posets ở trên. Hai đẳng thức đầu thì dễ (làm bài tập), cái thứ ba thì khó.

1. Nếu $$P = B_n$$ là tập tất cả các tập con của $$[n]$$ (đại số Bool), thì

   $$\mu(A, B) = \begin{cases} (-1)^{\lvert B \rvert - \lvert A \rvert} & A \subseteq B \\ 0 & A \nsubseteq B \end{cases}$$

2. Nếu $$P = D_n$$ là tập tất cả các ước số của $$n$$, thì

   $$\mu(x, y) = \begin{cases} (-1)^r & \text{nếu } y/x \text{ là tích của } r \text{ số nguyên tố khác nhau} \\ 0 & \text{nếu không phải thế.} \end{cases}$$

3. Nếu $$P$$ là face-lattice của một đa diện $$n$$ chiều thì

   $$\mu(A, B) = \begin{cases} (-1)^{\dim(B) - \dim(A)} & \text{nếu } A \subseteq B \\ 0 & \text{nếu không.} \end{cases} \qquad (5.2)$$

### 2.3. Nghịch đảo Möbius

Xét hai hàm số $$f, g : P \to \mathbb{C}$$ bất kỳ. Ta có thể xem chúng như hai vectors trong không gian $$\mathbb{C}^{\lvert P \rvert}$$. Công thức nghịch đảo Möbius trên poset nói hai điều rất đơn giản:

$$f = \zeta g \iff g = \mu f, \qquad (5.3)$$

và, xoay ngang các vectors ra thì

$$f = g \zeta \iff g = f \mu. \qquad (5.4)$$

Để hiểu ý nghĩa tổ hợp của sự tương đương này, ta viết rõ ràng hơn một chút vì ta biết $$\zeta(x, y)$$ và $$\mu(x, y)$$ bằng $$0$$ nếu $$x \npreceq y$$. Quan hệ (5.3) nói rằng:

$$f(x) = \sum_{x \preceq y} g(y), \ \forall x \in P \iff g(x) = \sum_{x \preceq y} \mu(x, y) f(y), \ \forall x \in P. \qquad (5.5)$$

Đẳng thức này ta hiểu như sau. Giả sử ta có hàm $$g$$ gán một con số $$g(y)$$ vào mỗi thành viên $$y \in P$$, và $$f$$ gán vào mỗi $$x \in P$$ một con số là tổng của các $$g(y)$$ sao cho $$x \preceq y$$, thì vế phải của (5.3) cho ta cách tính $$g$$ dựa trên $$f$$.

Đối ngẫu lại, quan hệ (5.4) nói rằng:

$$f(x) = \sum_{y \preceq x} g(y), \ \forall x \in P \iff g(x) = \sum_{y \preceq x} \mu(y, x) f(y), \ \forall x \in P. \qquad (5.6)$$

**Ví dụ 2.6.** Để có công thức Euler–Poincaré, ta áp dụng (5.5) trong đó $$g(y) = 1$$ với $$y = P$$ và $$g(y) = 0$$ với mọi $$y$$ còn lại trong $$P$$. Khi đó, rõ ràng là tất cả các $$f(x)$$ đều bằng $$1$$. Dùng (5.2), ta có

$$0 = g(\emptyset) = \sum_{\text{mặt } B} (-1)^{\dim(B) - \dim(\emptyset)} f(B) = \sum_{\text{mặt } B} (-1)^{\dim(B)+1} = -\sum_{i=-1}^n (-1)^i F_i.$$

**Ví dụ 2.7.** Áp dụng (5.6) cho poset $$P = D_n$$, ta có ngay công thức nghịch đảo Möbius cổ điển trong lý thuyết số ở trên.

**Ví dụ 2.8.** Còn công thức inclusion-exclusion thì sao? Cách hiểu sau đây sẽ hữu dụng trong nhiều trường hợp. Giả sử ta có một tập “bi ve” $$U = A_1 \cup \dots \cup A_n$$. Mỗi viên bi có nhiều màu. Các màu được đánh số từ $$1$$ đến $$n$$. Gọi $$A_i$$ là tập các viên bi có màu $$i$$. Với $$X \subseteq [n]$$ tùy ý, gọi $$g(X)$$ là số tất cả các viên bi chỉ có đúng các màu trong $$X$$ mà thôi. Khi đó,

$$f(X) = \sum_{X \subseteq Y} g(Y)$$

chính là số các viên bi mà mỗi viên có ít nhất các màu trong $$X$$, và $$f(\emptyset) = \lvert U \rvert$$. Do đó,

$$f(X) = \left\lvert \bigcap_{i \in X} A_i \right\rvert.$$

Áp dụng (5.5) cho poset $$P = B_n$$ ta kết luận

$$0 = g(\emptyset) = \sum_{Y \subseteq [n]} (-1)^{\lvert Y \rvert} \left\lvert \bigcap_{i \in Y} A_i \right\rvert.$$

Chuyển $$f(\emptyset) = \lvert U \rvert$$ sang một vế là ta có công thức inclusion-exclusion.

## 3. Bổ đề Sauer–Shelah

Chúng ta tự thưởng công bằng cách chứng minh một bổ đề tổ hợp quan trọng gọi là bổ đề Sauer–Shelah [7, 8]. Bổ đề này có ứng dụng sâu sắc trong lý thuyết học máy, cụ thể là lý thuyết “chiều Vapnik–Chervonenkis” (VC dimension) [13, 12].

Gọi $$\mathcal{F}$$ là một bộ các tập con của $$[n]$$. Với $$S \subseteq [n]$$ bất kỳ, định nghĩa “hình chiếu” của $$\mathcal{F}$$ lên $$S$$ là tập

$$\Pi_{\mathcal{F}}(S) = \{F \cap S \mid F \in \mathcal{F}\}.$$

Ta nói $$\mathcal{F}$$ “băm nát” $$S$$ nếu $$\lvert \Pi_{\mathcal{F}}(S) \rvert = 2^{\lvert S \rvert}$$.

**Bổ đề 3.1 (Bổ đề Sauer–Shelah).** *Cho trước $$\mathcal{F}$$ là một bộ các tập con của $$[n]$$. Gọi $$d$$ là kích thước lớn nhất của một tập $$S \subseteq [n]$$ bị $$\mathcal{F}$$ băm nát, thì*

$$\lvert \mathcal{F} \rvert \le \Phi_d(n) = \sum_{i=0}^d \binom{n}{i}.$$

*Chứng minh.* Ta chứng minh bổ đề này bằng “phương pháp chiều” (Đại số tuyến tính vạn tuế!). Gọi $$\binom{[n]}{\le d}$$ là tập tất cả các tập con của $$[n]$$ với kích thước bé hơn hoặc bằng $$d$$. Với mỗi $$F \in \mathcal{F}$$, định nghĩa một hàm số $$h_F : \binom{[n]}{\le d} \to \mathbb{R}$$ như sau:

$$h_F(X) = \begin{cases} 1 & X \subseteq F \\ 0 & X \nsubseteq F. \end{cases}$$

Các hàm $$h_F$$ là các vectors trong không gian $$\mathbb{R}^{\Phi_d(n)}$$. Có tất cả $$\lvert \mathcal{F} \rvert$$ vectors $$h_F$$, do đó nếu chúng độc lập tuyến tính thì $$\lvert \mathcal{F} \rvert \le \Phi_d(n)$$.

Giả sử chúng không độc lập tuyến tính, nghĩa là tồn tại các hệ số $$\alpha_F$$ sao cho

$$\sum_{F \in \mathcal{F}} \alpha_F h_F = 0 \qquad (5.7)$$

và các hệ số này không cùng bằng $$0$$. Để cho tiện, ta mở rộng định nghĩa và gán $$\alpha_X = 0$$ với mọi $$X \in 2^{[n]} \setminus \mathcal{F}$$.

Từ (5.7), với $$X \in \binom{[n]}{\le d}$$ bất kỳ ta có $$\sum_{F \in \mathcal{F}} \alpha_F h_F(X) = 0$$, hay nói cách khác với $$X \in \binom{[n]}{\le d}$$ tùy ý ta có $$\sum_{X \subseteq Y} \alpha_Y = 0$$. Định nghĩa $$\beta_X = \sum_{X \subseteq Y} \alpha_Y$$, thì ta vừa thấy rằng $$\beta_X = 0, \forall X \in \binom{[n]}{\le d}$$.

Gọi $$Y$$ là tập con lớn nhất của $$[n]$$ sao cho $$\beta_Y \neq 0$$. (Nếu ta lấy tập $$F \in \mathcal{F}$$ có kích thước lớn nhất sao cho $$\alpha_F \neq 0$$ thì $$\alpha_F = \beta_F \neq 0$$, do đó tồn tại tập $$Y$$ lớn nhất như định nghĩa.) Dĩ nhiên $$\lvert Y \rvert \ge d + 1$$. Ta chứng minh rằng $$Y$$ bị $$\mathcal{F}$$ băm nát, từ đó dẫn đến điều vô lý.

Để chứng minh $$Y$$ bị băm nát thì ta cần chứng minh, với $$Z \subseteq Y$$ tùy ý, tồn tại $$F \in \mathcal{F}$$ sao cho $$F \cap Y = Z$$. Để chứng minh điều này thì chỉ cần chứng minh

$$\sum_{A \subseteq [n], \, A \cap Y = Z} \alpha_A \neq 0$$

là xong, tại vì $$\alpha_A = 0, \forall A \notin \mathcal{F}$$. Đến đây ta xét poset $$B_m$$ gồm tất cả các tập con của $$Y - Z$$ (đặt $$m = \lvert Y - Z \rvert$$). Poset này là đại số Bool bậc $$m$$. Với mỗi phần tử $$W \subseteq Y - Z$$, định nghĩa

$$g(W) = \sum_{X : \, X \cap Y = Z \cup W} \alpha_X.$$

Và định nghĩa, với mọi $$V \subseteq Y - Z$$,

$$f(V) = \sum_{V \subseteq W \subseteq Y - Z} g(W).$$

(Lưu ý rằng ta sẽ dùng dạng (5.5) của nghịch đảo Möbius.) Dễ thấy rằng

$$f(V) = \beta_{Z \cup V}, \quad \forall V \in B_m.$$

Do $$Y$$ là tập lớn nhất với $$\beta_Y \neq 0$$, ta có $$f(V) = 0, \forall V \neq Y - Z$$, và $$f(Y - Z) = \beta_Y \neq 0$$. Theo nghịch đảo Möbius ta có

$$\sum_{A \subseteq [n], \, A \cap Y = Z} \alpha_A = g(\emptyset) = \sum_{V \subseteq Y - Z} (-1)^{\lvert V \rvert} f(V) = (-1)^{\lvert Y - Z \rvert} \beta_Y \neq 0. \qquad \blacksquare$$

## 4. Chú thích

Bộ sách của Stanley [10, 9] là tham khảo quan trọng nhất cho toán tổ hợp đếm bao gồm nghịch đảo Möbius, tổ hợp tô-pô. Sách của Vapnik [12] nói về lý thuyết học máy xác suất và lý thuyết chiều Vapnik–Chervonenkis. Một tham khảo tuyệt vời khác cho toán Tổ hợp là quyển sách của van Lint và Wilson [11]. Trong ngành máy tính, nghịch đảo Möbius có ứng dụng trong cơ sở dữ liệu [2], thuật toán [3, 1].

## Tài liệu tham khảo

1. Björklund, A., Husfeldt, T., Kaski, P., and Koivisto, M. *Trimmed moebius inversion and graphs of bounded degree*. Theory Comput. Syst. 47, 3 (2010), 637–654.
2. Dalvi, N. N., and Suciu, D. *The dichotomy of probabilistic inference for unions of conjunctive queries*. J. ACM 59, 6 (2012), 30.
3. Nederlof, J. *Fast polynomial-space algorithms using möbius inversion: Improving on steiner tree and related problems*. In Automata, Languages and Programming, 36th International Colloquium, ICALP 2009, Rhodes, Greece, July 5-12, 2009, Proceedings, Part I (2009), S. Albers, A. Marchetti-Spaccamela, Y. Matias, S. E. Nikoletseas, and W. Thomas, Eds., vol. 5555 of Lecture Notes in Computer Science, Springer, pp. 713–725.
4. Poincaré, H. *Sur la généralisation d’un théorème d’Euler relatif aux polyèdres*. Comptes rendus hebdomadaires de l’Académie des sciences de Paris 117 (1893), 144–145.
5. Rota, G.-C. *On the foundations of combinatorial theory. I. Theory of Möbius functions*. Z. Wahrscheinlichkeitstheorie und Verw. Gebiete 2 (1964), 340–368.
6. Rota, G. C., and Palombi, F. *Indiscrete thoughts*. Birkhäuser, 1996.
7. Sauer, N. *On the density of families of sets*. J. Combinatorial Theory Ser. A 13 (1972), 145–147.
8. Shelah, S. *A combinatorial problem; stability and order for models and theories in infinitary languages*. Pacific J. Math. 41 (1972), 247–261.
9. Stanley, R. P. *Enumerative combinatorics. Vol. 2*, vol. 62 of Cambridge Studies in Advanced Mathematics. Cambridge University Press, Cambridge, 1999.
10. Stanley, R. P. *Enumerative combinatorics. Volume 1*, second ed., vol. 49 of Cambridge Studies in Advanced Mathematics. Cambridge University Press, Cambridge, 2012.
11. van Lint, J. H., and Wilson, R. M. *A course in combinatorics*, second ed. Cambridge University Press, Cambridge, 2001.
12. Vapnik, V. N. *The Nature of Statistical Learning Theory*. Springer-Verlag New York, Inc., New York, NY, USA, 1995.
13. Vapnik, V. N., and Chervonenkis, A. Y. *Theory of uniform convergence of frequencies of events to their probabilities and problems of search for an optimal solution from empirical data*. Avtomat. i Telemeh., 2 (1971), 42–53.

---

[^1]: Nghĩa là số các thành viên nằm giữa một cặp $$x$$ và $$y$$ là hữu hạn với mọi cặp $$x, y$$.
