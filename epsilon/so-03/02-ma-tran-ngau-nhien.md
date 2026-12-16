---
layout: epsilon_article
issue_slug: "so-03"
slug: "02-ma-tran-ngau-nhien"
section: "Toán học hiện đại"
title: "Ma trận ngẫu nhiên"
author: "Vũ Hà Văn"
pages: "9–28"
year: 2015
lang: vi
permalink: /epsilon/so-03/ma-tran-ngau-nhien/
---

**Vũ Hà Văn** *(Đại học Yale, Mỹ)*

## Lời giới thiệu

Lý thuyết ma trận ngẫu nhiên có mục tiêu chính là đưa ra những hiểu biết sâu sắc về các tính chất đa dạng của các ma trận mà các thành phần của chúng được chọn ngẫu nhiên từ các phân phối xác suất khác nhau.

Từ khi ra đời đến nay, lý thuyết ma trận ngẫu nhiên đã có những phát triển mạnh mẽ, thúc đẩy bởi những ứng dụng trong Thống kê và Giải tích số, Khoa học máy tính, Điều khiển tối ưu, và đặc biệt là các ứng dụng trong Vật lý hạt nhân.

Ở Việt Nam, lý thuyết ma trận ngẫu nhiên là một khái niệm tương đối mới. Năm 2009, người viết lời giới thiệu này, khi đang dạy cho đội tuyển Olympic Toán của Việt Nam chuẩn bị cho kỳ thi toán quốc tế IMO 2009, đã dẫn toàn bộ đội tuyển đến dự bài nói chuyện của GS Vũ Hà Văn về Ma trận ngẫu nhiên. Thú thực là mặc dù thầy và trò đều chỉ hiểu lõm bõm về những điều GS Văn nói, nhưng tất cả đều rất ấn tượng khi hàng loạt các giả thuyết đã được Vũ Hà Văn cùng Terence Tao chứng minh được với tốc độ chóng mặt.

Trong Epsilon số 3 này, được sự đồng ý của tác giả, chúng tôi trích giới thiệu nội dung 3 chương đầu trong bài báo cáo của GS Vũ Hà Văn tại Đại hội Toán học Thế giới 2014 (ICM 2014). Để giúp độc giả có thể nắm bắt được nội dung chính, chúng tôi cố gắng chú giải chi tiết nhất có thể, đồng thời đăng nguyên bản tiếng Anh để đối chiếu. Vì đây là lĩnh vực mới, ít có tài liệu tiếng Việt nên trong dịch thuật có thể có những chỗ chưa chuẩn, rất mong nhận được ý kiến đóng góp của bạn đọc để các phần sau được dịch tốt hơn.

*Ban Biên tập.*

---

## Tóm tắt nội dung

Trong bài viết này, chúng ta sẽ trao đổi về một số bài toán trong lý thuyết ma trận ngẫu nhiên có bản chất tổ hợp.

## 1. Mở đầu

Lý thuyết ma trận ngẫu nhiên là một mảnh đất màu mỡ trong toán học. Bên cạnh những vấn đề nội tại thú vị, ma trận ngẫu nhiên đóng một vai trò quan trọng trong nhiều lĩnh vực như Thống kê, Vật lý Toán, Tổ hợp, Khoa học Máy tính...

Trong khảo sát này, chúng tôi tập trung vào các bài toán có bản chất tổ hợp. Các bài toán này đặc biệt thú vị khi các ma trận được lấy mẫu từ một phân phối rời rạc. Các mô hình thông dụng nhất là:

- **(Bernoulli)** $$M_n$$: ma trận ngẫu nhiên bậc $$n$$ mà các thành phần là các biến ngẫu nhiên độc lập đồng nhất theo phân phối Bernoulli (nhận các giá trị $$\pm 1$$ với xác suất $$1/2$$). Ma trận này đôi khi còn được gọi là ma trận dấu ngẫu nhiên[^1]. Tổng cộng có tất cả $$N = 2^{n^2}$$ ma trận với tất cả các thành phần là $$\pm 1$$, mỗi ma trận có xác suất $$1/N$$.
- **(Bernoulli đối xứng[^2])** $$M_n^{\mathrm{sym}}$$: ma trận đối xứng ngẫu nhiên bậc $$n$$ mà các thành phần trên và trong đường chéo là các biến ngẫu nhiên độc lập đồng nhất theo phân phối Bernoulli. Số ma trận đối xứng với thành phần $$\pm 1$$ là $$M = 2^{n(n+1)/2}$$ và mỗi ma trận có xác suất $$1/M$$.
- **Ma trận kề của một đồ thị ngẫu nhiên.** Với mỗi đồ thị ta có một ma trận kề định nghĩa như sau: Giả sử đồ thị $$G$$ có $$n$$ đỉnh $$\{1, 2, \dots, n\}$$. Ma trận kề của $$G$$ là một ma trận đối xứng và tại vị trí $$ij$$ ta viết $$1$$ nếu $$ij$$ là cạnh của $$G$$ và $$0$$ trong trường hợp ngược lại.

Về các mô hình đồ thị ngẫu nhiên. Trong bài viết này, chúng tôi xét trên hai mô hình: Erdős-Rényi và đồ thị đều ngẫu nhiên. Chi tiết hơn về các mô hình này, xem [6, 35].

- **(Erdős-Rényi)** Ta ký hiệu $$G(n, p)$$ là đồ thị ngẫu nhiên trên $$n$$ đỉnh, được sinh ra bằng cách vẽ cạnh nối hai điểm bất kỳ với xác suất $$p$$ một cách độc lập.
- **(Đồ thị đều ngẫu nhiên[^3])** Đồ thị đều ngẫu nhiên có $$n$$ đỉnh với bậc $$d$$ thu được bằng cách chọn ngẫu nhiên với xác suất đều trên tập hợp tất cả các đơn đồ thị đều bậc $$d$$[^4] trên tập các đỉnh $$\{1, 2, \dots, n\}$$. Ta ký hiệu đồ thị này là $$G_{n,d}$$.

Có một chú ý quan trọng là các cạnh của $$G_{n,d}$$ không độc lập[^5]. Vì vậy, mô hình này thường khó nghiên cứu hơn mô hình $$G(n, p)$$. Ta ký hiệu $$A(n, p)$$ là ma trận kề của đồ thị ngẫu nhiên Erdős-Rényi $$G(n, p)$$, và $$A_{n,d}$$ là ma trận kề của $$G_{n,d}$$ tương ứng.

**Về ký hiệu:** Trong suốt bài này, $$n$$ luôn được giả sử là rất lớn. Các ký hiệu tiệm cận[^6] như $$o, O, \Theta$$ đều được hiểu khi $$n$$ tiến tới vô cùng. Ta viết $$A \ll B$$ nếu $$A = o(B)$$. $$c$$ ký hiệu cho hằng số chung[^7]. Tất cả các logarit đều là logarit tự nhiên nếu không nói khác đi.

## 2. Xác suất suy biến

Bài toán tổ hợp nổi tiếng nhất về ma trận ngẫu nhiên có lẽ là bài toán suy biến[^8]. Gọi $$p_n$$ là xác suất ma trận $$M_n$$ suy biến (một ma trận vuông suy biến nếu định thức bằng $$0$$). Hiển nhiên là:

$$p_n \ge 2^{-n}$$

vì vế phải là xác suất để hai dòng đầu của ma trận bằng nhau[^9].

Vì ta có thể chọn hai dòng (cột) bất kỳ (thay vì chỉ chọn 2 dòng đầu) và có thể thay dấu bằng bởi dấu bằng khi cùng nhân với $$\pm 1$$[^10], ta có được cận dưới tốt hơn một chút:

$$p_n \ge (4 - o(1))\binom{n}{2} 2^{-n} = \left(\frac{1}{2} + o(1)\right)^n \qquad (2.1)$$

Một giả thuyết được đặt ra là:

**Giả thuyết 2.1 (Giả thuyết về suy biến).** $$p_n = \left(\frac{1}{2} + o(1)\right)^n$$.

Giả thuyết 2.1 vẫn là bài toán mở, nhưng ta có thể phát biểu những giả thuyết chính xác hơn (xem [4]), dựa vào những "niềm tin" sau:

**Hiện tượng I.**[^11] *Lý do chủ yếu để một ma trận ngẫu nhiên suy biến là sự phụ thuộc của một số ít hàng/cột.*

Thực sự thì ngay cả việc chứng minh $$p_n = o(1)$$ đã là không đơn giản. Kết quả này lần đầu tiên được chứng minh bởi Komlós [38] vào năm 1967 (trong phần 3 của bài này, chúng tôi sẽ đưa ra một chứng minh ngắn gọn cho định lý Komlós). Sau đó Komlós (xem [6]) tìm được chứng minh mới cho cận trên: $$p_n = O(n^{-1/2})$$. Trong một bài báo quan trọng, Kahn, Komlós và Szemerédi [37] lần đầu tiên đã đưa ra được cận trên theo hàm mũ:

**Định lý 2.2.** $$p_n \le .999^n$$.

Lập luận của Kahn, Komlós và Szemerédi đã được đơn giản hóa bởi Tao và Vũ trong bài báo [66] năm 2004, dẫn đến một cận trên tốt hơn 1 chút $$O(.958^n)$$. Sau đó ít lâu, các tác giả này [67] kết hợp cách tiếp cận trong [37] với ý tưởng của các định lý đảo (xem [71, chương 7] hay [53]) đã đạt kết quả rất quan trọng:

**Định lý 2.3.** $$p_n \le (3/4 + o(1))^n$$.

Không dừng lại ở đó, Bourgain, Vũ và Wood ở bài báo [9] đã dùng thêm một ý tưởng về không gian có chiều phân số để tiếp tục cải thiện cận trên:

**Định lý 2.4.** $$p_n \le \left(\frac{1}{\sqrt{2}} + o(1)\right)^n$$.

Hai phương pháp trên [67, 9] cho phép chúng ta thu được các cận trên của $$p_n$$ trực tiếp từ các ước tính lượng giác đơn giản. Ví dụ cận trên $$3/4$$ có được từ:

$$\lvert \cos x \rvert \le \frac{3}{4} + \frac{1}{4}\cos 2x,$$

trong khi cận $$1/\sqrt{2}$$ thu được từ

$$\lvert \cos x \rvert^2 = \frac{1}{2} + \frac{1}{2}\cos 2x.$$

Định lý 2.2 ở [9] đã đưa ra một mối liên hệ hình thức giữa các ước lượng suy biến và các ước lượng lượng giác. Các liên hệ này mặc dù chưa thể dùng để giải bài toán suy biến tổng quát, nhưng có thể sử dụng để ước tính khá chính xác các cận trên trong một số trường hợp, chẳng hạn như xác suất suy biến của ma trận ngẫu nhiên với các thành phần $$(0, \pm 1)$$.

Để kết thúc mục này, chúng tôi đề cập đến một công cụ rất hữu ích: định lý Littlewood-Offord-Erdős. Gọi $$v = \{v_1, \dots, v_n\}$$ là tập hợp gồm $$n$$ số thực khác $$0$$ và $$\xi_1, \dots, \xi_n$$ là các biến ngẫu nhiên Bernoulli độc lập phân bố đồng nhất. Định nghĩa $$S := \sum_{i=1}^n \xi_i v_i$$ và $$p_v(a) = \mathbf{P}(S = a)$$ và $$p_v = \sup_{a \in \mathbb{Z}} p_v(a)$$.

Vào những năm 1940, Littlewood và Offord đã đưa ra cách ước tính $$p_v$$ (ở [45]) như thành tố kỹ thuật chính trong các nghiên cứu của họ về nghiệm thực của đa thức ngẫu nhiên. Erdős, bằng cách cải thiện kết quả của Littlewood và Offord, đã chứng minh định lý sau mà chúng ta gọi là bất đẳng thức quả bóng nhỏ Erdős-Littlewood-Offord (xem [53] để rõ hơn về cái tên này).

**Định lý 2.5 (Bất đẳng thức quả bóng nhỏ).** *Giả sử $$v_1, \dots, v_n$$ là các số thực khác $$0$$ và $$\xi_1, \dots, \xi_n$$ là các biến ngẫu nhiên Bernoulli độc lập phân bố đồng nhất. Khi đó:*

$$p_v \le \frac{\binom{n}{\lfloor n/2 \rfloor}}{2^n} = O(n^{-1/2}).$$

Định lý 2.5 là một kết quả kinh điển trong tổ hợp và có rất nhiều những mở rộng và hệ quả sâu xa (xem [7, 34, 53], [71, Chương 7] và các tài liệu tham khảo ở đó).

Để độc giả có thể cảm nhận được làm sao bất đẳng thức quả bóng nhỏ có thể có ích trong việc đánh giá $$p_n$$, ta xếp các dòng của $$M_n$$ từng dòng một từ trên xuống dưới. Giả sử rằng $$n - 1$$ dòng đầu là độc lập và tạo thành một siêu phẳng với véc-tơ pháp tuyến $$v = (v_1, \dots, v_n)$$. Khi đó, xác suất để $$M_n$$ suy biến là:

$$\mathbf{P}(X \cdot v = 0) = \mathbf{P}(\xi_1 v_1 + \dots + \xi_n v_n = 0),$$

trong đó $$X = (\xi_1, \dots, \xi_n)$$ là dòng cuối cùng.

Trong phần 3, độc giả sẽ thấy một ứng dụng của định lý 2.5 dẫn đến kết quả gốc của Komlós: $$p_n = o(1)$$. Để thu được các đánh giá mạnh hơn các kết quả ở định lý 2.3 và 2.4, ta cần thiết lập các định lý Littlewood-Offord đảo, dựa trên nguyên lý tổng quát sau:

**Hiện tượng II.** *Nếu $$\mathbf{P}(X \cdot v = 0)$$ là tương đối lớn thì các hệ số $$v_1, \dots, v_n$$ có một cấu trúc cộng tính mạnh.*

Các định lý này được thúc đẩy bởi các định lý đảo kiểu Freiman trong tổ hợp cộng tính[^12] mà việc thảo luận nằm ngoài phạm vi của khảo sát này. Độc giả quan tâm có thể xem chi tiết ở [53].

## 3. Một chứng minh đơn giản của định lý Komlós $$p_n = o(1)$$

Ta hãy bắt đầu từ một tính chất đơn giản. Từ đây về sau véc-tơ Bernoulli được hiểu là véc-tơ với tọa độ $$\pm 1$$.

**Tính chất 3.1.** *Cho $$H$$ là không gian con $$1 \le d \le n$$ chiều. Khi đó $$H$$ chứa nhiều nhất $$2^d$$ véc-tơ Bernoulli.*

Để thấy điều này, ta chú ý rằng trong không gian con $$d$$ chiều, tồn tại một tập hợp $$d$$ tọa độ xác định các tọa độ còn lại[^13]. Tính chất này suy ra:

$$p_n \le \sum_{i=1}^{n-1} \mathbf{P}(X_{i+1} \in H_i) \le \sum_{i=1}^{n-1} 2^{i-n} \le 1 - \frac{2}{2^n}.$$

Rất không hay là điều này đối nghịch với kết quả chúng ta muốn chứng minh, nhưng đừng vội nản chí, màn hay hãy còn ở phần sau! Để thu được cận trên $$o(1)$$ mong muốn, ta cần chứng minh rằng tổng của một số hạng tử cuối, chẳng hạn $$\log\log n$$, không vượt quá (chẳng hạn) $$\frac{1}{\log^{1/3} n}$$. Để chứng minh điều này, ta sẽ sử dụng tính chất $$H_i$$ được sinh bởi các véc-tơ ngẫu nhiên.

Bổ đề sau sẽ suy ra định lý Komlós thông qua định lý cận hợp[^14]:

**Bổ đề 3.1.** *Cho $$H$$ là không gian con sinh bởi $$d$$ véc-tơ ngẫu nhiên, trong đó $$d \ge n - \log\log n$$. Khi đó với xác suất ít nhất $$1 - \frac{1}{n}$$, $$H$$ chứa nhiều nhất $$\frac{2^n}{\log^{1/3} n}$$ véc-tơ Bernoulli.*

Ta nói rằng tập hợp $$S$$ gồm $$d$$ véc-tơ là $$k$$-phổ dụng nếu với bất kỳ tập $$k$$ chỉ số khác nhau $$1 \le i_1, \dots, i_k \le n$$ và bất kỳ tập dấu $$\varepsilon_1, \dots, \varepsilon_k$$ ($$\varepsilon_j = \pm 1$$) nào, tồn tại một véc-tơ $$v$$ thuộc $$S$$ sao cho dấu của tọa độ thứ $$i_j$$ của $$v$$ bằng $$\varepsilon_j$$, với mọi $$1 \le j \le k$$.

**Tính chất 3.2.** *Nếu $$d \ge n/2$$ thì $$1 - \frac{1}{n}$$ là xác suất thấp nhất cho tập hợp gồm $$d$$ véc-tơ ngẫu nhiên là $$k$$-phổ dụng với $$k := \log n / 10$$.*

Để chứng minh điều này, ta chú ý rằng xác suất thất bại, theo định lý cận hợp, sẽ không vượt quá

$$\binom{n}{k} \left(1 - \frac{1}{2^k}\right)^d \le n^k \left(1 - \frac{1}{2^k}\right)^{n/2} \le n^{-1}.$$

Nếu $$S$$ là $$k$$-phổ dụng, thì một véc-tơ $$v$$ khác $$0$$ trong phần bù trực giao của không gian con sinh bởi $$S$$ sẽ có nhiều hơn $$k$$ tọa độ khác $$0$$ (nếu không, sẽ có một véc-tơ trong $$S$$ có tích trong[^15] dương với $$v$$). Nếu ta cố định véc-tơ $$v$$ này và giả sử $$X$$ là véc-tơ ngẫu nhiên Bernoulli thì theo định lý 2.5

$$\mathbf{P}(X \in \mathrm{Span}(S)) \le \mathbf{P}(X \cdot v = 0) = O\left(\frac{1}{k^{1/2}}\right) \le \frac{1}{\log^{1/3} n},$$

và bổ đề 3.1 cùng định lý được chứng minh.

---

*Phần bài viết sẽ được tiếp tục giới thiệu ở các số Epsilon tiếp theo. Chúng tôi cũng đính kèm bản gốc tiếng Anh để bạn đọc tiện theo dõi ở phần sau.*

---

## Nguyên bản tiếng Anh

**(Van H. Vu)** *(Yale University)*

**Keywords.** General mathematics, collection of articles.

**Abstract.** In this survey, we discuss several problems in Random Matrix theory of combinatorial nature.

### 1. Introduction

The theory of random matrices is a very rich topic in mathematics. Beside being interesting in its own right, random matrices play fundamental role in various areas such as statistics, mathematical physics, combinatorics, theoretical computer science, etc.

In this survey, we focus on problems of combinatorial nature. These problems are most interesting when the matrix is sampled from a discrete distribution. The most popular models are:

- **(Bernoulli)** $$M_n$$: random matrix of size $$n$$ whose entries are i.i.d. Bernoulli random variables (taking values $$\pm 1$$ with probability $$1/2$$). This is sometimes referred to as the random sign matrix.
- **(Symmetric Bernoulli)** $$M_n^{\mathrm{sym}}$$: random symmetric matrix of size $$n$$ whose (upper triangular) entries are i.i.d. Bernoulli random variables.
- **Adjacency matrix of a random graph.** This matrix is symmetric and at position $$ij$$ we write $$1$$ if $$ij$$ is an edge and zero otherwise.
- **Laplacian of a random graph.**

**Model of random graphs.** We consider two models: Erdős-Rényi and random regular graphs. For more information about these models, see [6, 35].

- **(Erdős-Rényi)** We denote by $$G(n, p)$$ a random graph on $$n$$ vertices, generated by drawing an edge between any two vertices with probability $$p$$, independently.
- **(Random regular graph)** A random regular graph on $$n$$ vertices with degree $$d$$ is obtained by sampling uniformly over the set of all simple $$d$$-regular graphs on the vertex set $$\{1, \dots, n\}$$. We denote this graph by $$G_{n,d}$$.

It is important to notice that the edges of $$G_{n,d}$$ are not independent. Because of this, this model is usually harder to study, compared to $$G(n, p)$$.

We denote by $$A(n, p)$$ ($$L(n, p)$$) the adjacency (laplacian) matrix of the Erdős-Rényi random graph $$G(n, p)$$ and by $$A_{n,d}$$ ($$L_{n,d}$$) the adjacency (laplacian) matrix of $$G_{n,d}$$, respectively.

**Notation.** In the whole paper, we assume that $$n$$ is large. The asymptotic notation such as $$o, O, \Theta$$ is used under the assumption that $$n \to \infty$$. We write $$A \ll B$$ if $$A = o(B)$$. $$c$$ denotes a universal constant. All logarithms have natural base, if not specified otherwise.

### 2. The singular probability

The most famous combinatorial problem concerning random matrices is perhaps the "singularity" problem. Let $$p_n$$ be the probability that $$M_n$$ is singular. Trivially,

$$p_n \ge 2^{-n},$$

as the RHS is the probability that the first two rows are equal.

By choosing any two rows (columns) and also replacing equal by equal up to sign, one can have a slightly better lower bound

$$p_n \ge (4 - o(1))\binom{n}{2} 2^{-n} = \left(\frac{1}{2} + o(1)\right)^n. \qquad (1)$$

It has been conjectured, for quite sometime, that

**Conjecture 2.1 [Singularity Conjecture].** $$p_n = \left(\frac{1}{2} + o(1)\right)^n$$.

Conjecture 2.1 is still open, but one can formulate even more precise conjectures (see [4]), based on the following belief

**Phenomenon I.** *The dominating reason for singularity is the dependency between a few rows/columns.*

It is already non-trivial to prove that $$p_n = o(1)$$. This was first done by Komlós [38] in 1967 and in Section 3, we will give a short proof of this fact. Later, Komlós (see [6]) found a new proof which gave quantitative bound $$p_n = O(n^{-1/2})$$. In an important paper, Kahn, Komlós and Szemerédi [37] proved the first exponential bound.

**Theorem 2.2.** $$p(n) \le .999^n$$.

Their arguments were simplified by Tao and Vu in 2004 [66], resulting in a slightly better bound $$O(.958^n)$$. Shortly afterwards, these authors [67] combined the approach from [37] with the idea of inverse theorems (see [71, Chapter 7] or [53] for surveys) to obtain a more significant improvement

**Theorem 2.3.** $$p(n) \le (3/4 + o(1))^n$$.

With an additional twist, Bourgain, Vu and Wood [9] improved the bound further

**Theorem 2.4.** $$p(n) \le \left(\frac{1}{\sqrt{2}} + o(1)\right)^n$$.

The method from [67, 9] enables one to deduce bounds on $$p_n$$ directly from simple trigonometrical estimates. For instance, the $$3/4$$-bound comes from the fact that

$$\lvert \cos x \rvert \le \frac{3}{4} + \frac{1}{4}\cos 2x,$$

while the $$1/\sqrt{2}$$ bound comes from

$$\lvert \cos x \rvert^2 = \frac{1}{2} + \frac{1}{2}\cos 2x.$$

[9, Theorem 2.2] provides a formal connection between singularity estimates and trigonometrical estimates of this type, which, while not yet solve the Singularity Conjecture, does lead to sharp bounds in other situations, such as singularity of random matrices with $$(0, \pm 1)$$ entries.

To conclude this section, let us mention a very useful tool, the Littlewood-Offord-Erdős theorem. Let $$v = \{v_1, \dots, v_n\}$$ be a set of $$n$$ non-zero real numbers and $$\xi_1, \dots, \xi_n$$ be i.i.d. random Bernoulli variables. Define $$S := \sum_{i=1}^n \xi_i v_i$$ and $$p_v(a) = \mathbf{P}(S = a)$$ and $$p_v = \sup_{a \in \mathbb{Z}} p_v(a)$$.

The problem of estimating $$p_v$$ came from a paper of Littlewood and Offord in the 1940s [45], as a key technical ingredient in their study of real roots of random polynomials. Erdős, improving a result of Littlewood and Offord, proved the following theorem, which we will refer to as the Erdős-Littlewood-Offord small ball inequality; see [53] for an explanation of this name.

**Theorem 2.5 (Small ball inequality).** *Let $$v_1, \dots, v_n$$ be non-zero numbers and $$\xi_i$$ be i.i.d. Bernoulli random variables. Then*

$$p_v \le \frac{\binom{n}{\lfloor n/2 \rfloor}}{2^n} = O(n^{-1/2}).$$

Theorem 2.5 is a classical result in combinatorics and has many non-trivial extensions with far reaching consequences (see [7, 34, 53], [71, Chapter 7] and the references therein).

To give the reader a feeling about how small ball estimates can be useful in estimating $$p_n$$, let us expose the rows of $$M_n$$ one by one from top to bottom. Assume that the first $$n - 1$$ rows are independent and form a hyperplane with normal vector $$v = (v_1, \dots, v_n)$$. Conditioned on these rows, the probability that $$M_n$$ is singular is

$$\mathbf{P}(X \cdot v = 0) = \mathbf{P}(\xi_1 v_1 + \dots + \xi_n v_n = 0),$$

where $$X = (\xi_1, \dots, \xi_n)$$ is the last row.

In Section 3, the reader will see an application of Theorem 2.5 that leads to Komlós' original result $$p_n = o(1)$$. In order to obtain the stronger estimates in Theorems 2.3 and 2.4, one needs to establish Inverse (or structural) Littlewood-Offord theorems, based on the following general principle

**Phenomenon II.** *If $$\mathbf{P}(X \cdot v = 0)$$ is relatively large, then the coefficients $$v_1, \dots, v_n$$ possess a strong additive structure.*

These theorems are motivated by inverse theorems of Freiman type in Additive Combinatorics, the discussion of which is beyond the scope of this survey. The interested reader is referred to [53] for a detailed discussion.

### 3. A simple proof of Komlós' Theorem

Let us start with a simple fact. Here and later Bernoulli vectors mean vectors with coordinates $$\pm 1$$.

**Fact 3.1.** *Let $$H$$ be a subspace of dimension $$1 \le d \le n$$. Then $$H$$ contains at most $$2^d$$ Bernoulli vectors.*

To see this, notice that in a subspace of dimension $$d$$, there is a set of $$d$$ coordinates which determine the others. This fact implies

$$p_n \le \sum_{i=1}^{n-1} \mathbf{P}(X_{i+1} \in H_i) \le \sum_{i=1}^{n-1} 2^{i-n} \le 1 - \frac{2}{2^n}.$$

While this bound is quite the opposite of what we want to prove, notice that the loss comes at the end. Thus, to obtain the desired upper bound $$o(1)$$, it suffices to show that the sum of the last (say) $$\log\log n$$ terms contributes at most (say) $$\frac{1}{\log^{1/3} n}$$. To do this, we will exploit the fact that the $$H_i$$ are spanned by random vectors.

The following lemma implies the theorem via the union bound.

**Lemma 3.1.** *Let $$H$$ be the subspace spanned by $$d$$ random vectors, where $$d \ge n - \log\log n$$. Then with probability at least $$1 - \frac{1}{n}$$, $$H$$ contains at most $$\frac{2^n}{\log^{1/3} n}$$ Bernoulli vectors.*

We say that a set $$S$$ of $$d$$ vectors is $$k$$-universal if for any set of $$k$$ different indices $$1 \le i_1, \dots, i_k \le n$$ and any set of signs $$\varepsilon_1, \dots, \varepsilon_k$$ ($$\varepsilon_j = \pm 1$$), there is a vector $$v$$ in $$S$$ such that the sign of the $$i_j$$th coordinate of $$v$$ matches $$\varepsilon_j$$, for all $$1 \le j \le k$$.

**Fact 3.2.** *If $$d \ge n/2$$, then with probability at least $$1 - \frac{1}{n}$$, a set of $$d$$ random vectors is $$k$$-universal, for $$k := \log n / 10$$.*

To prove this, notice that the failure probability is, by the union bound, at most

$$\binom{n}{k} \left(1 - \frac{1}{2^k}\right)^d \le n^k \left(1 - \frac{1}{2^k}\right)^{n/2} \le n^{-1}.$$

If $$S$$ is $$k$$-universal, then any non-zero vector $$v$$ in the orthogonal complement of the subspace spanned by $$S$$ should have more than $$k$$ non-zero coordinates (otherwise, there would be a vector in $$S$$ having positive inner product with $$v$$). If we fix such $$v$$ and let $$X$$ be a random Bernoulli vector, then by Theorem 2.5,

$$\mathbf{P}(X \in \mathrm{Span}(S)) \le \mathbf{P}(X \cdot v = 0) = O\left(\frac{1}{k^{1/2}}\right) \le \frac{1}{\log^{1/3} n},$$

proving Lemma 3.1 and the theorem.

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

---

[^1]: Random sign matrix. Toàn bộ chú thích trong bài này đều của Ban Biên tập.
[^2]: Symmetric Bernoulli.
[^3]: Random regular graph.
[^4]: Đồ thị đều bậc $$d$$ ($$d$$-regular graph) là đồ thị mà mọi đỉnh đều có bậc bằng $$d$$. Ví dụ đồ thị đều bậc $$0$$ có mọi đỉnh đều là đỉnh cô lập, đồ thị đầy đủ $$K_n$$ là đồ thị đều bậc $$n - 1$$.
[^5]: Nghĩa là xác suất tồn tại của các cạnh của $$G_{n,d}$$ không độc lập với nhau, trong khi xác suất ở các cạnh của $$G(n, p)$$ là độc lập.
[^6]: Asymptotic notation.
[^7]: Universal constant. Đôi khi vẫn được dịch là hằng số phổ dụng hay hằng số độc lập.
[^8]: Singularity problem.
[^9]: Ma trận có 2 dòng bất kỳ bằng nhau có định thức bằng $$0$$.
[^10]: Nghĩa là ta có thể chọn 2 dòng (hoặc cột) bất kỳ có cùng trị tuyệt đối thay vì bằng nhau.
[^11]: Ở đây tác giả dùng "Phenomenon" nên chúng tôi đối dịch là "Hiện tượng". Đây là một cách dùng lạ, vì nó mang tính trực giác nhiều cho vấn đề đang xét.
[^12]: Additive Combinatorics.
[^13]: Trong không gian $$d$$ chiều, có thể dùng $$d$$ véc-tơ cơ sở để biểu diễn mọi véc-tơ trong không gian đó.
[^14]: Union bound. Còn được gọi bất đẳng thức Boole, phát biểu rằng với mọi tập hữu hạn hoặc đếm được thì xác suất để ít nhất một sự kiện xảy ra nhỏ hơn tổng xác suất của tất cả các sự kiện, nghĩa là nếu $$E_1, E_2, \dots, E_n, \dots$$ là các sự kiện thì: $$\mathbf{P}\{\exists i : E_i \text{ xảy ra}\} = \mathbf{P}\left\{\bigcup_{i=1}^{\infty} E_i\right\} \le \sum_{i=1}^{\infty} \mathbf{P}\{E_i\}$$. Ở một số tài liệu union bound còn được gọi là định lý tổng xác suất.
[^15]: Inner product.
