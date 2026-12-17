---
layout: epsilon_article
issue_slug: "so-04"
slug: "01-ma-tran-ngau-nhien-tiep-theo"
section: "Toán học hiện đại"
title: "Ma trận ngẫu nhiên (tiếp theo)"
author: "Vũ Hà Văn"
pages: "5–24"
year: 2015
lang: vi
permalink: /epsilon/so-04/ma-tran-ngau-nhien-tiep-theo/
---

**Vũ Hà Văn** *(Đại học Yale, Mỹ)*

## 4. Xác suất suy biến: trường hợp đối xứng

Hoàn toàn tương tự, một cách tự nhiên ta đánh giá xác suất ma trận ngẫu nhiên đối xứng $$p_n^{\mathrm{sym}}$$ suy biến. Bài toán này được G. Kalai và N. Linial nhắc đến cho tác giả trong cuộc nói chuyện riêng vào khoảng năm 2004. Thật ngạc nhiên đối với chúng ta, vào thời điểm đó ngay cả một kết quả tương tự với định lý Komlós 1967 cũng chưa được biết đến. Theo Kalai và Linial, giả thuyết dưới đây được đưa ra bởi B. Weiss vào những năm 1980, nhưng hoàn toàn có thể là Komlós đã nghĩ về nó trước đó.

**Giả thuyết 1.** $$p_n^{\mathrm{sym}} = o(1)$$.

Khó khăn chính liên quan đến $$M_n^{\mathrm{sym}}$$ là các dòng không còn độc lập nữa. Chẳng hạn như dòng cuối cùng gần như đã được xác định bởi các dòng trước đó. Như vậy quy trình xếp các dòng được xét đến trong trường hợp không đối xứng không còn áp dụng được nữa.

Trong [16], Costello, Tao và Vũ tìm được một phương pháp để vượt qua được tính phụ thuộc. Hóa ra là phương pháp đúng để xây dựng ma trận đối xứng không phải là theo từng dòng (như trường hợp của $$M_n$$) mà là từ góc đến góc. Trong bước $$k$$, ta xét ma trận con bậc $$k$$ ở góc trên bên trái. Chiến thuật, theo ý tưởng của Komlós [38], là chứng minh rằng với xác suất cao, đối hạng của ma trận này, khi $$k$$ tăng sẽ có ứng xử như điểm cuối của một chuyển động ngẫu nhiên lệch trên tập hợp các số nguyên không âm với xu hướng mạnh đi về bên trái khi còn có thể. Điều này dẫn đến sự khẳng định của giả thuyết Weiss.

**Định lý 4.1.** $$p_n^{\mathrm{sym}} = o(1)$$.

Công cụ kỹ thuật chính trong chứng minh Định lý 4.1 là phiên bản (hai chiều) sau đây của Định lý 2.5.

**Định lý 4.2 (Littlewood-Offord hai chiều).** Giả sử $$a_{ij}$$ là các số thực khác $$0$$ và $$\xi_i$$, $$1 \le i, j \le n$$ là các biến ngẫu nhiên Bernoulli độc lập phân bố đều. Giả sử $$Q$$ là dạng toàn phương $$Q := \sum_{1 \le i, j \le n} a_{ij}\xi_i\xi_j$$. Khi đó với mọi giá trị $$a$$:

$$\mathbf{P}(Q = a) = O(n^{-1/4}).$$

Ta hãy xét bước cuối trong quá trình khi ma trận con bậc $$(n-1) \times (n-1)$$ đã được xây dựng. Để thu được $$M_n^{\mathrm{sym}}$$, ta bổ sung dòng ngẫu nhiên $$X = (\xi_1, \dots, \xi_n)$$ và chuyển vị của nó. Với điều kiện trên $$M_{n-1}^{\mathrm{sym}}$$, định thức của ma trận $$n \times n$$ thu được là

$$\sum_{1 \le i, j \le n-1} a_{ij}\xi_i\xi_j + \det M_{n-1},$$

trong đó $$a_{ij}$$ (đúng đến dấu) là các thừa số của $$M_{n-1}$$. Nếu $$M_n^{\mathrm{sym}}$$ là suy biến, thì định thức của nó bằng $$0$$, suy ra

$$Q := \sum_{1 \le i, j \le n-1} a_{ij}\xi_i\xi_j = -\det M_{n-1},$$

cho ta cơ sở để áp dụng Định lý 4.2.

Được thúc đẩy bởi trường hợp không đối xứng, một cách tự nhiên ta đưa ra giả thuyết:

**Giả thuyết 2.** $$p_n^{\mathrm{sym}} = (1/2 + o(1))^n$$.

Cận trên từ [16] là $$n^{-1/8}$$ và có thể dễ dàng cải thiện thành $$n^{-1/4}$$. Costello [13] cải thiện được cận trên thành $$n^{-1/2+\epsilon}$$ và Nguyen [52] đẩy xa hơn thành $$n^{-\omega(1)}$$.

Cận trên tốt nhất cho đến thời điểm này là $$\exp(-n^c)$$, với hằng số nhỏ $$c > 0$$ nào đó, thuộc về Vershynin [76]. Phép chứng minh ba kết quả cuối cùng, bên cạnh các chứng minh khác, làm cho việc sử dụng các kết quả kiểu định lý ngược Littlewood-Offord trở nên tinh vi; xem [53] cho một khảo sát của vấn đề này.

## 5. Hạng và đối hạng

Xác suất suy biến chính là xác suất để ma trận ngẫu nhiên có đối hạng ít nhất là $$1$$. Thế đối hạng lớn hơn $$1$$ thì sao? Giả sử $$p_{n,k}$$ ký hiệu xác suất để $$M_n$$ có đối hạng ít nhất là $$k$$. Dễ dàng chứng minh được rằng

$$p_{n,k} \ge \left(\frac{1}{2} + o(1)\right)^{kn}. \qquad (1.1)$$

Điều này dẫn đến giả thuyết rằng đánh giá này là chặt cho hằng số $$k$$. Trong [37], Kahn, Komlós và Szemerédi chứng minh được rằng

**Định lý 5.1.** Tồn tại hàm số $$\epsilon(k)$$ dần đến $$0$$ cùng với $$k$$ sao cho

$$p_{n,k} \le \epsilon^n.$$

Trong Bourgain và các tác giả khác [9], các tác giả xem xét trường hợp của $$M_n$$ trong đó $$l$$ dòng đầu cố định và $$n - l$$ dòng tiếp theo ngẫu nhiên. Gọi $$L$$ là ma trận con xác định bởi $$l$$ dòng đầu và ký hiệu mô hình này bởi $$M_n(L)$$. Rõ ràng $$\mathrm{corank}\, M_n(L) \ge \mathrm{corank}\, L$$. Các tác giả của [9] chứng minh được rằng ([9], Định lý 1.4):

**Định lý 5.2.** Tồn tại hằng số dương $$c$$ sao cho

$$\mathbf{P}(\mathrm{corank}\, M_n(L) > \mathrm{corank}\, L) \le (1 - c)^n.$$

Chúng ta hãy quay trở lại với mô hình đối xứng $$M_n^{\mathrm{sym}}$$ và nhìn nó dưới góc nhìn mới này, khai thác mối liên hệ với đồ thị ngẫu nhiên Erdős-Rényi $$G(n, 1/2)$$. Ta có thể thấy rằng

$$M_n^{\mathrm{sym}} = 2A(n, 1/2) - J_n,$$

trong đó $$J_n$$ là ma trận bậc $$n$$ gồm toàn $$1$$ (ở đây ta cho phép $$G(n, 1/2)$$ có khuyên, do đó các thành phần trên đường chéo của $$A(n, 1/2)$$ có thể là $$1$$. Nếu ta cố định mọi thành phần đường chéo bằng $$0$$, phân tích không thay đổi gì đáng kể). Vì $$J_n$$ có hạng bằng $$1$$, từ 4.1 suy ra rằng với xác suất $$1 - o(1)$$, $$A(n, 1/2)$$ có đối hạng ít nhất là $$1$$.

Ta có thể đưa đối hạng về $$0$$ bởi một lý luận kỹ thuật hơn một chút. Xét $$M_{n+1}^{\mathrm{sym}}$$ thay vì $$M_n^{\mathrm{sym}}$$ và chuẩn hóa sao cho các dòng và cột đầu tiên đều là $$-1$$. Cộng ma trận này với $$J_{n+1}$$, ta được ma trận có dạng

$$\begin{pmatrix} 0 & 0 \\ 0 & M_n^{\mathrm{sym}} + J_n \end{pmatrix}$$

Như vậy ta có thể kết luận

**Hệ quả 5.3.** Với xác suất $$1 - o(1)$$, $$\mathrm{corank}\, A(n, 1/2) = 0$$.

Từ góc nhìn đồ thị ngẫu nhiên, một cách tự nhiên ta đặt câu hỏi là mệnh đề này có còn đúng cho các mật độ $$p$$ khác. Rõ ràng câu trả lời sẽ là phủ định với $$p$$ rất nhỏ. Thật vậy, nếu $$p < (1 - \epsilon)\log n / n$$ thì $$G(n, p)$$ có, với xác suất cao, những đỉnh cô lập (xem [6, 35]) có nghĩa là ma trận kề của nó sẽ có những dòng toàn $$0$$ và do đó suy biến. Costello và Vũ [14] chứng minh được rằng $$\log n / n$$ là điểm chia đúng.

**Định lý 5.4.** Với mọi hằng số $$\epsilon > 0$$, với xác suất $$1 - o(1)$$,

$$\mathrm{corank}\, A(n, (1 + \epsilon)\log n / n) = 0.$$

Với $$p < \log n / n$$, đối hạng của $$A(n, p)$$ không còn bằng $$0$$ như ở trên. Ứng xử của biến ngẫu nhiên này chưa được hiểu một cách hoàn toàn. Trong trường hợp khi $$p = c \log n / n$$ với hằng số $$0 < c < 1$$, Costello và các tác giả khác [15] đã chứng minh được rằng với xác suất $$1 - o(1)$$, đối hạng được xác định bởi các đồ thị con nhỏ, điều này tương thích với Hiện tượng I. Ví dụ,

**Định lý 5.5.** Với mọi hằng số $$\epsilon > 0$$ và $$(1/2 + \epsilon)\log n / n < p < (1 - \epsilon)\log n / n$$, với xác suất $$1 - o(1)$$, $$\mathrm{corank}\, A(n, p)$$ bằng số các đỉnh cô lập trong $$G(n, p)$$.

Với các phạm vi khác của $$p$$, ta cần chú ý đến số các sơ-ri (sơ-ri là cặp các đỉnh bậc $$1$$ có cùng kề với $$1$$ đỉnh) và số các đồ thị con nhỏ khác. Kết quả chính của [15] cho công thức chính xác của đối hạng thông qua các tham số này.

Khi $$p = c/n$$, $$c > 1$$, $$G(n, p)$$ bao gồm một thành phần lớn và rất nhiều các thành phần nhỏ. Có lý khi ta tập trung vào thành phần lớn mà ta sẽ ký hiệu là $$\mathrm{Giant}(n, p)$$. Vì $$\mathrm{Giant}(n, p)$$ chứa những sơ-ri, ma trận kề của $$\mathrm{Giant}(n, p)$$ là suy biến (với xác suất cao). Tuy nhiên, nếu ta nhìn vào $$k$$-lõi ($$k$$-core) của $$\mathrm{Giant}(n, p)$$, với $$k \ge 3$$, thì có vẻ có lý rằng đồ thị con này sẽ có hạng đầy đủ.

Bordenave, Lelarge và Salez [8] đã chứng minh được kết quả liên quan dưới đây:

**Giả thuyết 3.** Cho $$k$$ là số nguyên cố định không nhỏ hơn $$3$$. Với xác suất $$1 - o(1)$$, ma trận kề của $$k$$-lõi của $$\mathrm{Giant}(n, p)$$ không suy biến.

**Định lý 5.6.** Xét $$G(n, c/n)$$ với hằng số $$c > 0$$ nào đó. Khi đó với xác suất $$(1 - o(1))n$$,

$$\mathrm{rank}(A(n, c/n)) = (2 - q - e^{-cq} - cqe^{-cq} + o(1))n,$$

trong đó $$0 < q < 1$$ là nghiệm nhỏ nhất của phương trình $$q = \exp(-c \exp(-cq))$$.

Để kết thúc mục này, ta hãy xét đồ thị ngẫu nhiên $$G_{n,d}$$. Với $$d = 2$$, $$G_{n,d}$$ bản chất là hợp của các vòng tròn rời nhau. Không khó khăn để chứng minh rằng với xác suất $$1 - o(1)$$, một trong các vòng tròn này sẽ có độ dài chia hết cho $$4$$ và vì thế ma trận kề của nó không suy biến (thực sự, đối hạng sẽ là $$\Theta(n)$$ khi số các vòng tròn có độ dài chia hết cho $$4$$ có bậc như thế).

Thật bối rối nhưng giả thuyết sau vẫn hoàn toàn mở:

**Giả thuyết 4.** Với mọi $$3 \le d \le n/2$$, xác suất $$1 - o(1)$$ $$A_{n,d}$$ không suy biến.

## 6. Định thức và vĩnh thức

Ta hãy bắt đầu từ câu hỏi cơ bản:

*Định thức của $$M_n$$ lớn như thế nào?*

Đây là động cơ thực sự của các nghiên cứu nguyên thủy của Komlós, như tiêu đề của các bài báo [38, 39] đã cho thấy. Tuy nhiên, các kết quả của ông (và các định lý khác trong Mục 2) không cho ta một đánh giá không tầm thường nào cho $$\lvert\det M_n\rvert$$, chờ đợi rằng $$\lvert\det M_n\rvert > 0$$ với xác suất lớn. Khi tất cả các hàng của $$M_n$$ có chiều dài $$\sqrt{n}$$, từ bất đẳng thức Hadamard suy ra rằng $$\lvert\det M_n\rvert \le n^{n/2}$$. Một giả thuyết được đưa ra là với xác suất gần bằng $$1$$, $$\lvert\det M_n\rvert$$ gần với cận trên này.

**Giả thuyết 5.** Gần như chắc chắn rằng $$\lvert\det M_n\rvert = n^{(1/2 - o(1))n}$$.

Giả thuyết này được hỗ trợ bởi nhận xét quen thuộc sau đây của Turán.

**Tính chất 6.1.**

$$\mathbf{E}((\det M_n)^2) = n!.$$

Để kiểm tra điều này, chú ý rằng

$$(\det M_n)^2 = \sum_{\pi, \sigma \in S_n} (-1)^{\mathrm{sign}\,\pi + \mathrm{sign}\,\sigma} \prod_{i=1}^n \xi_{i\pi(i)} \xi_{i\sigma(i)}.$$

Theo tính tuyến tính của kỳ vọng và sự kiện $$\mathbf{E}(\xi_i) = 0$$, ta có

$$\mathbf{E}(\det M_n)^2 = \sum_{\pi \in S_n} 1 = n!.$$

Từ đây theo bất đẳng thức Markov ta suy ra rằng với mọi hàm số $$\omega(n)$$ dần đến vô cùng cùng với $$n$$, ta có

$$\lvert\det M_n\rvert \le \omega(n)\sqrt{n!},$$

với xác suất dần đến $$1$$.

Một khẳng định của Girko (kết quả chính của [31, 30]) suy ra rằng $$\lvert\det M_n\rvert$$ thường là gần với $$\sqrt{n!}$$. Tuy nhiên, chứng minh của tác giả này có thể chứa một số khoảng trống chưa xử lý được (xem [54] để biết chi tiết).

Trong [66], Tao và Vũ đã xác lập được cận dưới tương ứng, qua đó khẳng định Giả thuyết 5.

**Định lý 6.1.** Với xác suất $$1 - o(1)$$,

$$\lvert\det M_n\rvert \ge \sqrt{n!} \exp(-29\sqrt{n\log n}).$$

Ta phác họa ngắn gọn phép chứng minh thông qua một bổ đề hữu ích.

Trước hết ta coi $$\lvert\det M_n\rvert$$ như thể tích của khối lăng trụ căng trên $$n$$ véc-tơ ngẫu nhiên $$\{-1, 1\}$$. Thể tích này là tích của các khoảng cách từ véc-tơ thứ $$(d + 1)$$ đến không gian con sinh bởi $$d$$ véc-tơ đầu, trong đó $$d$$ chạy từ $$0$$ đến $$n - 1$$.

Ta có thể có được một sự kiểm soát chặt chẽ về khoảng cách này (như một biến ngẫu nhiên) nhờ vào bổ đề dưới đây, được chứng minh bằng cách sử dụng bất đẳng thức của Talagrand [66, 79].

**Bổ đề 6.2.** Cho $$W$$ là một không gian con cố định chiều $$1 \le d \le n - 4$$ và $$X$$ là một véc-tơ ngẫu nhiên $$\pm 1$$. Khi đó với mọi $$t > 0$$:

$$\mathbf{P}(\lvert\mathrm{dist}(X, W) - \sqrt{n - d}\rvert \ge t + 1) \le 4\exp(-t^2 / 16). \qquad (1.2)$$

Tuy nhiên bổ đề không áp dụng được khi $$d$$ rất gần với $$n$$. Trong trường hợp này, ta cần sử dụng tính ngẫu nhiên của $$W$$, trong một góc nhìn tương tự như chứng minh ở Mục 3.

Bổ đề 6.2 xuất hiện trong nhiều nghiên cứu khác và có thể sử dụng để chứng minh nhiều bất đẳng thức tập trung (concentration inequalities) khác (ví dụ như bất đẳng thức dạng Hanson-Wright cho sự tập trung của dạng toàn phương ngẫu nhiên); xem chi tiết ở [79].

Một cách tự nhiên khác để đánh giá $$\lvert\det M_n\rvert$$ là nhìn nó như tích của các giá trị suy biến của $$M_n$$. Theo luật Marchenko-Pastur [5], ta biết (một cách tiệm cận) hầu hết các giá trị suy biến. Trở ngại chính là những giá trị ít ỏi còn lại có thể rất nhỏ.

Như vậy, bài toán về cơ bản đưa về việc đánh giá chặn dưới cho giá trị suy biến nhỏ nhất. Vấn đề này đã được nêu ra đầu tiên bởi Goldstine và von Neumann vào những năm 1940 [33] và đã được nghiên cứu trong [20, 55, 57, 67, 73] (xem [46, 59] và tài liệu tham khảo ở đó liên quan đến ma trận chữ nhật). Đặc biệt, Rudelson và Vershynin [57] chứng minh được

**Định lý 6.3.** Tồn tại các hằng số $$C, \epsilon > 0$$ sao cho

$$\mathbf{P}(\sqrt{n}\sigma_{\min}(M_n) \le t) \le Ct$$

với mọi $$t \le (1 - \epsilon)^n$$, trong đó $$\sigma_{\min}$$ là giá trị suy biến nhỏ nhất.

Định lý 6.3 có thể coi như một sự làm mạnh của Định lý 2.2; xem [56, 53] để biết thảo luận chi tiết. Đánh giá này là chặt tính đến hằng số $$C$$. Trong [73] phân bố giới hạn của $$\sqrt{n}\sigma_{\min}(M_n)$$ được xác định, từ đó suy ra giá trị chính xác của $$C$$ trong phạm vi $$t$$ nhỏ và giải quyết được giả thuyết của Edelman và một phần giả thuyết của Spielman và Teng [[61], Giả thuyết 2]. Bây giờ ta xem xét mô hình đối xứng $$M_n^{\mathrm{sym}}$$. Một lần nữa, theo bất đẳng thức Hadamard

$$\lvert\det M_n^{\mathrm{sym}}\rvert \le n^{n/2}.$$

**Giả thuyết 6.** Với xác suất $$1 - o(1)$$,

$$\lvert\det M_n^{\mathrm{sym}}\rvert = n^{(1/2 - o(1))n}.$$

Đồng nhất thức Turán không còn đúng nữa bởi sự tương quan bị phá vỡ do tính đối xứng. Tuy nhiên, ta vẫn có thể chứng minh được

$$\mathbf{E}(\det M_n^{\mathrm{sym}})^2 = n^{(1 + o(1))n}.$$

Mặt khác, chứng minh chặn dưới cho $$\lvert\det M_n^{\mathrm{sym}}\rvert$$ khó khăn hơn nhiều. Bài toán tìm chặn dưới cho giá trị suy biến nhỏ nhất được giải quyết mới đây bởi Nguyễn [51] và Vershynin [76], mặc dù, không giống như trong trường hợp không đối xứng, chúng ta vẫn không biết sự phân bố giới hạn của tham số này. Các kết quả của Nguyễn và Vershynin, kết hợp với luật nửa vòng tròn Wigner, xác nhận Giả thuyết 6.

**Định lý 6.4.** Với xác suất $$1 - o(1)$$,

$$\lvert\det M_n^{\mathrm{sym}}\rvert = n^{(1/2 - o(1))n}.$$

Bây giờ ta chuyển sang khái niệm liên quan: vĩnh thức. Nhắc lại định nghĩa hình thức của định thức của ma trận $$M$$ (với các hệ số $$m_{ij}$$, $$1 \le i, j \le n$$)

$$\det M := \sum_{\pi \in S_n} (-1)^{\mathrm{sign}\,\pi} \prod_{i=1}^n m_{i\pi(i)}.$$

Vĩnh thức của ma trận $$M$$ được định nghĩa là

$$\mathrm{Per}\, M := \sum_{\pi \in S_n} \prod_{i=1}^n m_{i\pi(i)}. \qquad (1.3)$$

Dễ thấy rằng đồng nhất thức Turán vẫn đúng, cụ thể là

$$\mathbf{E}(\mathrm{Per}\, M_n)^2 = n!.$$

Điều này gợi ý là $$\lvert\mathrm{Per}\, M_n\rvert$$ sẽ bằng $$n^{(1/2 - o(1))n}$$. Tuy nhiên, điều này sẽ khó chứng minh hơn nhiều. Giả thuyết dưới đây, được coi như phiên bản vĩnh thức của kết quả kinh điển của Komlós $$p_n = o(1)$$, vẫn còn là mở cho đến gần đây:

**Giả thuyết 7.** $$\mathbf{P}(\mathrm{Per}\, M_n = 0) = o(1)$$.

Nguyên nhân của mọi khó khăn ở đây là vĩnh thức, không giống như định thức, không có một sự giải thích hình học tốt (giống như thể tích trong trường hợp định thức).

Năm 2007, Tao và Vũ đã tìm được một cách tiếp cận hoàn toàn tổ hợp để tấn công bài toán vĩnh thức [69], dựa vào định nghĩa hình thức (1.3) và sử dụng kỹ thuật martingale từ lý thuyết tổ hợp xác suất. Họ đã chứng minh

**Định lý 6.5.** Với xác suất $$1 - o(1)$$,

$$\lvert\mathrm{Per}\, M_n\rvert = n^{(1/2 - o(1))n}.$$

Mảnh ghép còn thiếu cuối cùng là định lý tương tự Định lý 6.5 cho trường hợp đối xứng.

**Giả thuyết 8.** Với xác suất $$1 - o(1)$$,

$$\lvert\mathrm{Per}\, M_n^{\mathrm{sym}}\rvert = n^{(1/2 - o(1))n}.$$

Được thúc đẩy bởi bài toán suy biến, ta cũng quan tâm đến việc tìm một đánh giá tốt cho xác suất để vĩnh thức bằng $$0$$. Các đánh giá hiện nay mới chỉ ở bậc đa thức theo $$n$$.

Có một số nghiên cứu khác liên quan đến sự phân bố của $$\log\lvert\det M_n\rvert$$ và $$\log\lvert\det M_n^{\mathrm{sym}}\rvert$$; xem [31, 30, 54, 63] và các tài liệu tham khảo trong đó.

---

## Tài liệu tham khảo

1. N. Alon, *Eigenvalues and expanders*, Combinatorica **6** (1986), no. 2, 83–96.
2. N. Alon and V. Milman, $$\lambda_1$$-isoperimetric inequalities for graphs, and superconcentrators, J. Combin. Theory Ser. B **38** (1985), no. 1, 73–88.
3. N. Alon and J. Spencer, *The probabilistic method*, 3rd ed., John Wiley & Sons Inc., Hoboken, NJ, 2008.
4. R. Arratia and S. DeSalvo, *On the singularity of random Bernoulli matrices—novel integer partitions and lower bound expansions*, Ann. Comb. **17** (2013), no. 2, 251–274.
5. Z. Bai and J. Silverstein, *Spectral analysis of large dimensional random matrices*, 2nd ed., Springer Series in Statistics, Springer, New York, 2010.
6. B. Bollobás, *Random graphs*, 2nd ed., Cambridge Studies in Advanced Mathematics, 73, Cambridge University Press, Cambridge, 2001.
7. B. Bollobás, *Combinatorics: Set systems, hypergraphs, families of vectors and combinatorial probability*, Cambridge University Press, Cambridge, 1986.
8. C. Bordenave, M. Lelarge, and J. Salez, *The rank of diluted random graphs*, Ann. Probab. **39** (2011), no. 3, 1097–1121.
9. J. Bourgain, V. Vu, and P. M. Wood, *On the singularity probability of discrete random matrices*, J. Funct. Anal. **258** (2010), no. 2, 559–603.
10. S. Brooks and E. Lindenstrauss, *Non-localization of eigenfunctions on large regular graphs*, Israel J. Math. **193** (2013), no. 1, 1–14.
11. F. R. K. Chung, R. L. Graham, and R. M. Wilson, *Quasirandom graphs*, Combinatorica **9** (1989), no. 4, 345–362.
12. F. Chung, *Spectral graph theory*, CBMS series, no. 92, 1997.
13. K. Costello, *Bilinear and quadratic variants on the Littlewood-Offord problem*, Israel J. Math. **194** (2013), no. 1, 359–394.
14. K. Costello and V. Vu, *The ranks of random graphs*, Random Structures and Algorithms **33** (2008), 269–285.
15. K. Costello and V. Vu, *The rank of sparse random matrices*, Combin. Probab. Comput. **19** (2010), no. 3, 321–342.
16. K. Costello, T. Tao, and V. Vu, *Random symmetric matrices are almost surely singular*, Duke Math. J. **135** (2006), no. 2, 395–413.
17. Y. Dekel, J. Lee, and N. Linial, *Eigenvectors of random graphs: Nodal domains*, Approximation, Randomization, and Combinatorial Optimization. Algorithms and Techniques, pp. 436–448, 2008.
18. I. Dumitriu and S. Pal, *Sparse regular random graphs: spectral density and eigenvectors*, Ann. Probab. **40** (2012), no. 5, 2197–2235.
19. A. Edelman, E. Kostlan, and M. Shub, *How many eigenvalues of a random matrix are real?*, J. Amer. Math. Soc. **7** (1994), no. 1, 247–267.
20. A. Edelman, *Eigenvalues and condition numbers of random matrices*, SIAM J. Matrix Anal. Appl. **9** (1988), 543–560.
21. P. Erdős, *On a lemma of Littlewood and Offord*, Bull. Amer. Math. Soc. **51** (1945), 898–902.
22. L. Erdős, A. Knowles, H.-T. Yau, and J. Yin, *Spectral statistics of Erdős-Rényi graphs I: Local semicircle law*, Ann. Probab. **41** (2013).
23. L. Erdős, A. Knowles, H.-T. Yau, and J. Yin, *Spectral statistics of Erdős-Rényi graphs II: Eigenvalue spacing and the extreme eigenvalues*, Comm. Math. Phys. **314** (2012), no. 3, 587–640.
24. L. Erdős, B. Schlein, and H.-T. Yau, *Wegner estimate and level repulsion for Wigner random matrices*, Int. Math. Res. Not. IMRN (2010), no. 3, 436–479.
25. L. Erdős and H.-T. Yau, *Universality of local spectral statistics of random matrices*, Bull. Amer. Math. Soc. (N.S.) **49** (2012), no. 3, 377–414.
26. J. Friedman, *On the second eigenvalue and random walks in random $$d$$-regular graphs*, Technical Report CX-TR-17288, Princeton University, August 1988.
27. J. Friedman, *A proof of Alon's second eigenvalue conjecture and related problems*, Mem. Amer. Math. Soc. **195** (2008), no. 910, viii+100 pp.
28. J. Friedman and D.-E. Kohler, *The Relativized Second Eigenvalue Conjecture of Alon*, preprint.
29. Z. Füredi and J. Komlós, *The eigenvalues of random symmetric matrices*, Combinatorica **1** (1981), no. 3, 233–241.
30. V. L. Girko, *A refinement of the central limit theorem for random determinants*, Teor. Veroyatnost. i Primenen. **42** (1997), no. 1, 63–73; translation in Theory Probab. Appl. **42** (1997), no. 1, 121–129 (1998).
31. V. L. Girko, *A central limit theorem for random determinants*, Teor. Veroyatnost. i Mat. Statist. **21** (1979), 35–39, 164.
32. A. Guionnet and O. Zeitouni, *Concentration of the spectral measure for large matrices*, Electron. Comm. Probab. **5** (2000), 119–136.
33. H. Goldstine and J. von Neumann, *Numerical inverting of matrices of high order*, Bull. Amer. Math. Soc. **53** (1947), 1021–1099.
34. G. Halász, *Estimates for the concentration function of combinatorial number theory and probability*, Period. Math. Hungar. **8** (1977), no. 3–4, 197–211.
35. S. Janson, T. Łuczak, and A. Ruciński, *Random Graphs*, Wiley-Interscience, 2000.
36. J. Kahn and E. Szemerédi, STOC 1989.
37. J. Kahn, J. Komlós, and E. Szemerédi, *On the probability that a random $$\pm 1$$ matrix is singular*, J. Amer. Math. Soc. **8** (1995), 223–240.
38. J. Komlós, *On the determinant of $$(0, 1)$$ matrices*, Studia Sci. Math. Hungar. **2** (1967), 7–22.
39. J. Komlós, *On the determinant of random matrices*, Studia Sci. Math. Hungar. **3** (1968), 387–399.
40. M. Krivelevich and B. Sudakov, *Pseudo-random graphs*, More sets, graphs and numbers, 199–262, Bolyai Soc. Math. Stud., 15, Springer, Berlin, 2006.
41. A. Lubotzky, R. Phillips, and P. Sarnak, *Ramanujan graphs*, Combinatorica **8** (1988), no. 3, 261–277.
42. G. A. Margulis, *Explicit group-theoretical constructions of combinatorial schemes and their application to the design of expanders and superconcentrators* [in Russian], Problemy Peredachi Informatsii **24** (1988), 51–60.
43. B. D. McKay, *The expected eigenvalue distribution of a large regular graph*, Linear Algebra and its Applications **40** (1981), 203–216.
44. P. Mitra, *Entrywise bounds for eigenvectors of random graphs*, Electron. J. Combin. **16** (2009), no. 1, Research Paper 131.
45. J. E. Littlewood and A. C. Offord, *On the number of real roots of a random algebraic equation. III*, Rec. Math. [Mat. Sbornik] N.S. **12** (1943), 277–286.
46. A. Litvak, A. Pajor, M. Rudelson, and N. Tomczak-Jaegermann, *Smallest singular value of random matrices and geometry of random polytopes*, Adv. Math. **195** (2005), no. 2, 491–523.
47. A. Marcus, D. Spielman, and N. Srivastava, *Interlacing Families I: Bipartite Ramanujan Graphs of All Degrees*, preprint.
48. K. Maples, *Symmetric random matrices over finite fields announcement*, April 15, 2013, preprint.
49. A. Nilli, *On the second eigenvalue of a graph*, Discrete Mathematics **91** (1991), 207–210.
50. A. Nilli, *Tight estimates for eigenvalues of regular graphs*, Electronic J. Combinatorics **11** (2004), N9, 4pp.
51. H. Nguyen, *On the least singular value of random symmetric matrices*, Electron. J. Probab. **17** (2012), no. 53.
52. H. Nguyen, *Inverse Littlewood-Offord problems and the singularity of random symmetric matrices*, Duke Math. J. **161** (2012), no. 4, 545–586.
53. H. Nguyen and V. Vu, *Small probability, inverse theorems, and applications*, Erdős' 100th Anniversary Proceeding, Bolyai Society Mathematical Studies, Vol. 25, 2013.
54. H. Nguyen and V. Vu, *Random matrices: Law of the determinant*, Annals of Probability **42** (2014), no. 1, 146–167.
55. M. Rudelson, *Invertibility of random matrices: norm of the inverse*, Ann. of Math. (2) **168** (2008), no. 2, 575–600.
56. M. Rudelson, *Lecture notes on non-asymptotic random matrix theory*, notes from the AMS Short Course on Random Matrices, 2013.
57. M. Rudelson and R. Vershynin, *The Littlewood-Offord problem and invertibility of random matrices*, Adv. Math. **218** (2008), no. 2, 600–633.
58. M. Rudelson and R. Vershynin, *Delocalization of eigenvectors of random matrices with independent entries*, preprint.
59. O. N. Feldheim and S. Sodin, *A universality result for the smallest eigenvalues of certain sample covariance matrices*, Geom. Funct. Anal. **20** (2010), no. 1, 88–123.
60. A. Sárközy and E. Szemerédi, *Über ein Problem von Erdős und Moser*, Acta Arithmetica **11** (1965), 205–208.
61. D. Spielman and S.-H. Teng, *Smoothed analysis of algorithms*, Proceedings of the International Congress of Mathematicians, Vol. I (Beijing, 2002), 597–606, Higher Ed. Press, Beijing, 2002.
62. B. Sudakov and V. Vu, *Local resilience of graphs*, Random Structures Algorithms **33** (2008), no. 4, 409–433.
63. T. Tao and V. Vu, *A central limit theorem for the determinant of a Wigner matrix*, Adv. Math. **231** (2012), no. 1, 74–101.
64. T. Tao and V. Vu, *Random matrices: universal properties of eigenvectors*, Random Matrices Theory Appl. **1** (2012), no. 1.
65. T. Tao and V. Vu, *Random matrices: Universality of the local eigenvalues statistics*, Acta Math. **206** (2011), no. 1, 127–204.
66. T. Tao and V. Vu, *On random $$\pm 1$$ matrices: Singularity, Determinant*, Random Structures Algorithms **28** (2006), no. 1, 1–23.
67. T. Tao and V. Vu, *On the singularity probability of random Bernoulli matrices*, J. Amer. Math. Soc. **20** (2007), no. 3, 603–628.
68. T. Tao and V. Vu, *Inverse Littlewood-Offord theorems and the condition number of random matrices*, Annals of Math. **169** (2009), 595–632.
69. T. Tao and V. Vu, *On the permanent of random Bernoulli matrices*, Advances in Mathematics **220** (2009), 657–669.
70. T. Tao and V. Vu, *Random matrices: Universality of local spectral statistics of non-Hermitian matrices*, to appear in Annals of Probability.
71. T. Tao and V. Vu, *Additive Combinatorics*, Cambridge Univ. Press, 2006.
72. T. Tao and V. Vu, *Random matrices: The Universality phenomenon for Wigner ensembles*, preprint, to appear in AMS lecture notes on Random Matrices, 2013.
73. T. Tao and V. Vu, *Random matrices: the distribution of the smallest singular values*, Geom. Funct. Anal. **20** (2010), no. 1, 260–297.
74. T. Tao and V. Vu, *Random matrices: universal properties of eigenvectors*, Random Matrices Theory Appl. **1** (2012), no. 1.
75. L. Tran, V. Vu, and K. Wang, *Sparse random graphs: Eigenvalues and Eigenvectors*, Random Structures Algorithms **42** (2013), no. 1, 110–134.
76. R. Vershynin, *Invertibility of symmetric random matrices*, Random Structures and Algorithms **44** (2014), 135–182.
77. E. P. Wigner, *On the distribution of the roots of certain symmetric matrices*, Annals of Mathematics **67** (1958), no. 2, 325–327.
78. N. C. Wormald, *Models of random regular graphs*, in *Surveys in Combinatorics*, 1999, J. D. Lamb and D. A. Preece, eds, pp. 239–298.
79. V. Vu and K. Wang, *Random projection, random quadratic forms, and random eigenvectors*, to appear in Random Structures and Algorithms.
80. M. Wood, *The distribution of sandpile groups of random graphs*, preprint.
