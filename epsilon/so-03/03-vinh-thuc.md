---
layout: epsilon_article
issue_slug: "so-03"
slug: "03-vinh-thuc"
section: "Toán học hiện đại"
title: "Vĩnh thức"
author: "Ngô Quang Hưng"
pages: "29–60"
year: 2015
lang: vi
permalink: /epsilon/so-03/vinh-thuc/
---

**Ngô Quang Hưng** *(Đại học Buffalo, Mỹ)*

## Tóm tắt nội dung

Vĩnh Thức, định thức, và định thức Pfaff là các đa thức đa biến trên các ma trận. Chúng có liên hệ mật thiết với nhau, và có ứng dụng trong Vật Lý thống kê, Kinh tế học, toán Tổ hợp, độ phức tạp tính toán, lý thuyết đồ thị, và thuật toán. Bài viết này điểm qua lịch sử và chứng minh của một số kết quả liên kết các đối tượng Tổ hợp kỳ thú này.

---

## 1. Vĩnh Thức

Gọi $$A = (a_{ij})$$ là một ma trận vuông $$n \times n$$. Vĩnh Thức[^1] của $$A$$ được định nghĩa như sau:

$$\mathrm{Perm}(A) = \sum_{\pi \in S_n} \prod_{i=1}^n a_{i\pi(i)},$$

trong đó $$S_n$$ là tập tất cả các hoán vị của $$[n]$$. Như vậy, công thức tính vĩnh thức rất giống công thức Leibniz để tính định thức của $$A$$, chỉ khác ở điểm duy nhất là ta không nhân $$\mathrm{sgn}(\pi)$$ vào mỗi số hạng trong tổng trên.

Hàm vĩnh thức có nhiều ứng dụng. Ví dụ, một vấn đề cơ bản trong toán Tổ hợp là tìm số cách lát một hình chữ nhật với các quân đô-mi-nô kích thước $$2 \times 1$$. Mỗi cách lát hoàn hảo tương ứng với một bắt cặp hoàn hảo[^2] của đồ thị lưới tương ứng. (Xem Hình 3.1.) Làm thế nào để ta đếm tổng số cách bắt cặp hoàn hảo của đồ thị lưới? Dễ thấy đồ thị lưới là đồ thị hai phần[^3]. Giả sử đồ thị hai phần này có $$n$$ đỉnh bên trái và $$n$$ đỉnh bên phải. (Nếu một bên có số đỉnh ít hơn thì ta thêm vào các đỉnh đơn lẻ cho hai bên bằng nhau.) Sau đó, ta xây dựng ma trận $$A = (a_{ij})$$ trong đó $$a_{ij} = 1$$ nếu đỉnh $$i$$ bên trái có cạnh đến đỉnh $$j$$ bên phải; và $$a_{ij} = 0$$ nếu không có cạnh $$ij$$ trong đồ thị. Khi đó, $$\mathrm{Perm}(A)$$ bằng đúng tổng số các cách bắt cặp hoàn hảo của đồ thị – và nó cũng là số cách lát đô-mi-nô mà ta cần tìm.

![Hình 3.1: Lợp hình chữ nhật 8x5 bằng các hình đô-mi-nô 2x1 và bắt cặp hoàn hảo tương ứng](/public/epsilon/so-03/figures/fig3-1.svg)

*Hình 3.1: Lợp hình chữ nhật $$8 \times 5$$ bằng các hình đô-mi-nô $$2 \times 1$$, và bắt cặp hoàn hảo tương ứng của đồ thị lưới.*

Vấn đề tìm số cách lát đô-mi-nô không phải là bài toán giải trí hoặc Tổ hợp thông thường. Đây là một vấn đề cơ bản trong Vật lý thống kê và Hoá học trạng thái rắn [17, 16, 18]. Chúng ta sẽ quay lại với mô hình dimer trong Vật lý dưới đây.

Vĩnh Thức khởi nguyên năm 1812, do các nhà Toán học người Pháp Jacques Philippe Marie Binet và Augustin-Louis Cauchy định nghĩa. Trong thế kỷ 19 đã có khoảng chục nhà toán học nghiên cứu các đẳng thức và bất đẳng thức liên quan đến vĩnh thức, bao gồm Arthur Cayley và Thomas Muir của Vương Quốc Anh. Cái tên “permanent” có lẽ bắt nguồn từ Cauchy (1812), nhưng người đầu tiên thật sự dùng và làm “chết tên” nó là Muir (1882). Tuy nhiên, các nghiên cứu về vĩnh thức chỉ thật sự “nóng” lên từ những năm 1960 do các đóng góp của toán học Hà Lan.

### 1.1. Giả định van der Waerden

Năm 1926, nhà Toán học người Hà Lan Bartel Leendert van der Waerden đặt một câu hỏi là vĩnh thức nhỏ nhất của một ma trận ngẫu nhiên kép[^4] là bao nhiêu [35]. Trực quan cho thấy ma trận $$J_n = \frac{1}{n} J$$ có lẽ là ma trận có vĩnh thức cực tiểu. (Ma trận $$J$$ là ma trận vuông $$n \times n$$ gồm toàn các số $$1$$.) Từ đó, bất đẳng thức sau đây được gọi là giả định van der Waerden[^5]:

$$\mathrm{Perm}(A) \ge \frac{n!}{n^n} \qquad (3.1)$$

với mọi ma trận ngẫu nhiên kép $$A$$ kích thước $$n \times n$$.

Van Lint [37] kể rằng, năm 1969 có một lần van der Waerden đến dự một buổi hội thảo về toán Tổ hợp. Ông vốn là dân Đại số, hầu như ít làm toán tổ hợp. Một diễn giả trẻ lên báo cáo một vấn đề liên quan đến giả định van der Waerden. Van der Waerden giơ tay lên hỏi “giả định đó nói gì vậy?” Cuối buổi diễn giả xuống ... xem bảng tên người đặt câu hỏi.

Van Lint, vốn là một nhà toán học cừ khôi cũng người Hà Lan, đã truy vấn van der Waerden xem giả định này có xuất phát điểm từ đâu. Van der Waerden nhớ lại rằng hồi 1926, ông nói chuyện với O. Schreier, và Schreier cho ông biết G. A. Miller có chứng minh rằng có một hệ đại diện chung[^6] cho các lớp kề[^7] trái và các lớp kề phải của một nhóm con $$H$$ của một nhóm hữu hạn $$G$$.

Van der Waerden quan sát rằng bộ các lớp kề trái là một phân hoạch $$(R_1, \dots, R_n)$$ của $$G$$, trong đó $$R_1 \cup \dots \cup R_n = G$$, và $$\lvert R_i \rvert = \lvert G \rvert / n$$ với mọi $$i \in [n]$$. Bộ các lớp kề phải là một phân hoạch $$(C_1, \dots, C_n)$$ của $$G$$, cũng thoả $$\lvert C_j \rvert = \lvert G \rvert / n$$ với mọi $$j \in [n]$$. Hệ đại diện chung cho hai bộ phân hoạch này là một bộ các phần tử $$S = \{g_1, \dots, g_n\} \subseteq G$$ sao cho $$\lvert R_i \cap S \rvert = \lvert C_j \cap S \rvert = 1$$, với mọi $$i, j \in [n]$$. Bây giờ nếu ta xây dựng ma trận $$A = (a_{ij})$$ trong đó $$a_{ij} = \lvert R_i \cap C_j \rvert$$ thì sự tồn tại của hệ đại diện chung tương đương với phát biểu $$\mathrm{Perm}(A) > 0$$. Do tổng của các hàng và các cột của $$A$$ đều bằng $$\lvert G \rvert / n$$, ta “thường hoá”[^8] $$A$$ bằng cách đặt $$a_{ij} = \frac{\lvert R_i \cap C_j \rvert}{\lvert G \rvert / n}$$. Khi đó $$A$$ là ma trận ngẫu nhiên kép. Ta có thể chứng minh $$\mathrm{Perm}(A) > 0$$ dễ dàng bằng định lý König-Hall. Nhưng một câu hỏi khác cũng tự nhiên không kém là giá trị nhỏ nhất $$\mathrm{Perm}(A)$$ có thể đạt tới là bao nhiêu. Đây chính là nguồn gốc của giả định van der Waerden.

Trong quyển *“Permanents”* (1978 [23]), Henryk Minc ghi rằng hồi ông nộp một số bài báo về vĩnh thức giữa thế kỷ 20 thì có một bình duyệt viên nói rằng “chế ra cái tên gì lố bịch thế”?

Giả thiết van der Waerden cuối cùng cũng được chứng minh, năm 1981, độc lập bởi hai bài báo khác nhau của G. P. Egorychev [8] và của D. I. Falikman [9]. Cả hai đều dùng một bất đẳng thức hình học gọi là bất đẳng thức Alexandroff-Fenchel [1]. Egorychev và Falikman được giải Fulkerson năm 1982 về bài này. Năm 2006, Leonid Gurvits [11] chứng minh một bất đẳng thức rất tổng quát với chứng minh ngắn gọn, bao gồm một hệ quả là Định lý van der Waerden.

### 1.2. Giả định Minc

Giả định van der Waerden nói về chặn dưới của vĩnh thức của một lớp các ma trận nhất định. Về chặn trên thì năm 1963 Minc [22] có một giả định như sau. Gọi $$A$$ là một ma trận $$01$$, nghĩa là $$a_{ij} \in \{0, 1\}$$ với mọi $$i, j \in [n]$$. Gọi $$m_i$$ là số số $$1$$ trên hàng $$i$$ của ma trận, thì ta có $$\mathrm{Perm}(A) \le \prod_{i=1}^n (m_i!)^{1/m_i}$$. Năm 1973 Lev M. Brègman [4] chứng minh được giả định này, và bây giờ nó thường được gọi là Định lý Brègman.[^9] Năm 1977, một nhà toán học lỗi lạc khác người Hà Lan, Alex Schrijver, trình bày một chứng minh cực gọn và thanh lịch [28]. Ngoài ra, Schrijver cũng tổng quát hoá định lý cho các ma trận nguyên không âm. Dưới đây chúng ta ghi lại chứng minh cho trường hợp ma trận $$01$$ của Schrijver.

**Định lý 1.1 (Định lý Brègman).** *Gọi $$A$$ là ma trận $$01$$ kích thước $$n \times n$$. Gọi $$m_i$$ là số các số $$1$$ trên hàng $$i$$ của $$A$$. Ta có,*

$$\mathrm{Perm}(A) \le \prod_{i=1}^n (m_i!)^{1/m_i}. \qquad (3.2)$$

*Chứng minh.* Cho một cặp $$i, j \in [n]$$, gọi $$A_{ij}$$ là ma trận đạt được bằng cách bỏ hàng $$i$$ và cột $$j$$ ra khỏi $$A$$. Từ định nghĩa (và từ giả thiết $$A$$ là ma trận $$01$$), dễ thấy

$$\mathrm{Perm}(A) = \sum_{j: a_{ij}=1} \mathrm{Perm}(A_{ij}), \quad \text{với mọi } i \in [n]. \qquad (3.3)$$

(Khai triển này giống như khai triển Laplace tính định thức.)

Do vế phải của (3.2) là một cái tích, ta thử chặn $$\mathrm{Perm}(A)$$ bằng cách chuyển vế phải của (3.3) thành một cái tích của các hàm của $$\mathrm{Perm}(A_{ij})$$, rồi sau đó áp dụng quy nạp. Cách tự nhiên nhất để chặn trên tổng bằng tích là dùng bất đẳng thức Jensen. Cụ thể hơn, từ tính lồi của hàm $$x \ln x$$ trên miền $$x > 0$$, bất đẳng thức Jensen cho ta biết

$$\left(\frac{t_1 + \dots + t_m}{m}\right) \ln\left(\frac{t_1 + \dots + t_m}{m}\right) \le \frac{t_1 \ln t_1 + \dots + t_m \ln t_m}{m},$$

miễn là $$t_i > 0$$ với mọi $$i \in [m]$$. Từ đó, ta chặn được tổng bằng tích:

$$(t_1 + \dots + t_m)^{t_1 + \dots + t_m} \le m^{t_1 + \dots + t_m} t_1^{t_1} \cdots t_m^{t_m}.$$

Và cũng dễ thấy rằng bất đẳng thức này đúng với mọi $$t_i \ge 0$$, chứ không cần $$t_i > 0$$ như trước nữa. Áp dụng vào (3.3), ta được một chặn trên cho $$\mathrm{Perm}(A)$$ mà vế phải là một tích:

$$\mathrm{Perm}(A)^{\mathrm{Perm}(A)} \le m_i^{\mathrm{Perm}(A)} \prod_{j: a_{ij}=1} \mathrm{Perm}(A_{ij})^{\mathrm{Perm}(A_{ij})}. \qquad (3.4)$$

Bất đẳng thức (3.4) đúng với mọi $$i \in [n]$$. Bước tự nhiên kế tiếp là ta nhân chúng với nhau để có vế phải đối xứng, và để cho các vế phải “trung hoà” lẫn nhau khi kích thước chúng khác nhau. Nói cách khác, ta dùng trung bình nhân của các vế phải:

$$\mathrm{Perm}(A)^{n\mathrm{Perm}(A)} \le \left(\prod_{i=1}^n m_i^{\mathrm{Perm}(A)}\right) \cdot \left(\prod_{i=1}^n \prod_{j: a_{ij}=1} \mathrm{Perm}(A_{ij})^{\mathrm{Perm}(A_{ij})}\right). \qquad (3.5)$$

Phát triển tự nhiên kế đến là áp dụng bất đẳng thức (3.2) cho $$\mathrm{Perm}(A_{ij})$$ bên vế phải. Tuy nhiên, điều phiền phức là có cả $$\mathrm{Perm}(A_{ij})$$ trên số mũ – áp dụng vào sẽ làm loạn vế phải. Cho nên, ta tìm cách viết lại thừa số thứ hai bên vế phải của (3.5) một chút. Định nghĩa,

$$S = \{\pi \in S_n \mid a_{i\pi(i)} = 1\}$$

$$S_{ij} = \{\pi \in S \mid \pi(i) = j\}.$$

Từ định nghĩa của vĩnh thức, dễ thấy rằng $$\lvert S \rvert = \mathrm{Perm}(A)$$ và $$\lvert S_{ij} \rvert = \mathrm{Perm}(A_{ij})$$ nếu $$a_{ij} = 1$$. Đây là một “diễn giải tổ hợp” của hàm vĩnh thức. Ngoài ra, nếu $$a_{ij} = 0$$ thì $$\lvert S_{ij} \rvert = 0$$. Do đó, ta có thể viết lại thừa số thứ hai bên vế phải của (3.5) như sau:

$$\begin{aligned}
\prod_{i=1}^n \prod_{j: a_{ij}=1} \mathrm{Perm}(A_{ij})^{\mathrm{Perm}(A_{ij})} &= \prod_{i=1}^n \prod_{j: a_{ij}=1} \mathrm{Perm}(A_{ij})^{\lvert S_{ij} \rvert} \\
&= \prod_{i=1}^n \prod_{j: a_{ij}=1} \mathrm{Perm}(A_{ij})^{\lvert S_{ij} \rvert} \prod_{j: a_{ij}=0} \mathrm{Perm}(A_{ij})^{\lvert S_{ij} \rvert} \\
&= \prod_{i=1}^n \prod_{j=1}^n \mathrm{Perm}(A_{ij})^{\lvert S_{ij} \rvert}.
\end{aligned}$$

Đến đây ta dùng cái mẹo “định trị một đại lượng bằng hai cách” cực kỳ phổ dụng trong toán Tổ hợp. Trong vế phải ở đẳng thức trên, với mỗi cặp $$(i, j)$$ thì $$\mathrm{Perm}(A_{ij})$$ xuất hiện $$\lvert S_{ij} \rvert$$ lần. Bây giờ tưởng tượng ta xây dựng một đồ thị hai phần mà các đỉnh bên trái là các cặp $$(i, j)$$, và các đỉnh bên phải là các hoán vị $$\pi \in S$$. Sau đó, ta nối đỉnh $$(i, j)$$ bên trái với đỉnh $$\pi$$ bên phải nếu và chỉ nếu $$\pi(i) = j$$. Với mỗi cạnh như vậy ta cho “cân nặng” bằng $$\mathrm{Perm}(A_{ij})$$, thì cái tích $$\prod_{i=1}^n \prod_{j=1}^n \mathrm{Perm}(A_{ij})^{\lvert S_{ij} \rvert}$$ chính là tích của cân nặng của các cạnh tưởng tượng nọ nhóm theo các đỉnh bên trái của đồ thị hai phần. Thế thì, một cách khác để nhóm cái tích các cân nặng này lại với nhau là nhóm theo các đỉnh $$\pi \in S$$ bên phải. Với mỗi đỉnh $$\pi$$ ta lấy $$n$$ cạnh kề với nó, đó là các cạnh nối $$\pi$$ với các đỉnh $$(i, \pi(i))$$ bên trái. Như vậy ta suy ra

$$\prod_{i=1}^n \prod_{j=1}^n \mathrm{Perm}(A_{ij})^{\lvert S_{ij} \rvert} = \prod_{\pi \in S} \prod_{i=1}^n \mathrm{Perm}(A_{i\pi(i)}).$$

Còn thừa số đầu tiên của vế phải của (3.5) thì dễ viết lại thành

$$\prod_{i=1}^n m_i^{\mathrm{Perm}(A)} = \prod_{i=1}^n m_i^{\lvert S \rvert} = \prod_{\pi \in S} \prod_{i=1}^n m_i.$$

Đến đây, ta có thể viết lại toàn bộ bất đẳng thức (3.5) ở dạng dễ chịu hơn nhiều:

$$\mathrm{Perm}(A)^{n\mathrm{Perm}(A)} \le \prod_{\pi \in S} \prod_{i=1}^n m_i \cdot \mathrm{Perm}(A_{i\pi(i)}). \qquad (3.6)$$

Vế phải của (3.6) đã rất cân đối, đến lúc ta áp dụng giả thiết quy nạp được rồi:

$$\prod_{i=1}^n \mathrm{Perm}(A_{i\pi(i)}) \le \prod_{i=1}^n \left( \prod_{\substack{k \ne i \\ a_{k\pi(i)} = 1}} ((m_k - 1)!)^{1/(m_k - 1)} \prod_{\substack{k \ne i \\ a_{k\pi(i)} = 0}} (m_k!)^{1/m_k} \right). \qquad (3.7)$$

Vế phải của bất đẳng thức này trông có vẻ kinh dị, nhưng lại có dạng rất đơn giản. Nó là tích “cân nặng” của các cặp $$i \ne k$$. Cân nặng này bằng $$((m_k - 1)!)^{1/(m_k - 1)}$$ nếu $$a_{k\pi(i)} = 1$$, và bằng $$(m_k!)^{1/m_k}$$ nếu $$a_{k\pi(i)} = 0$$. Vế phải của (3.7) nhóm các tích này theo $$i$$. Ta cũng có thể nhóm nó theo $$k$$ (nhớ dùng cái đồ thị hai phần tưởng tượng – bên trái là $$i$$, bên phải là $$k$$, và nối $$(i, k)$$ nếu $$i \ne k$$). Nhóm theo $$k$$ thì có cái lợi là cân nặng của một cặp $$i \ne k$$ chỉ phụ thuộc vào $$k$$. Lưu ý rằng $$\pi \in S$$, do đó $$a_{k\pi(k)} = 1$$. Do đó, số các $$i$$ sao cho $$i \ne k$$ và $$a_{k\pi(i)} = 1$$ chính là $$m_k - 1$$, và số các $$i$$ sao cho $$i \ne k$$ và $$a_{k\pi(i)} = 0$$ chính là $$n - m_k$$. Do đó, vế phải của (3.7) bằng

$$\prod_{k=1}^n \left( (m_k - 1)! \cdot (m_k!)^{\frac{n - m_k}{m_k}} \right).$$

Kết hợp với (3.6) nữa thì ta có

$$\begin{aligned}
\mathrm{Perm}(A)^{n\mathrm{Perm}(A)} &\le \prod_{\pi \in S} \left[ \prod_{i=1}^n m_i \right] \cdot \left[ \prod_{k=1}^n \left( (m_k - 1)! \cdot (m_k!)^{\frac{n - m_k}{m_k}} \right) \right] \\
&= \prod_{\pi \in S} \prod_{k=1}^n (m_k!)^{n/m_k} \\
&= \left( \prod_{k=1}^n (m_k!)^{1/m_k} \right)^{n\mathrm{Perm}(A)}.
\end{aligned}$$

Đó là chứng minh tuyệt vời của Alex Schrijver. $$\square$$

### 1.3. Độ phức tạp tính toán

Từ thế kỷ 18, Gauss đã cho chúng ta biết cách tính định thức trong thời gian $$O(n^3)$$. Chỉ khác nhau ở cái dấu, nhưng vĩnh thức khó tính hơn định thức nhiều. Năm 1979, Leslie Valiant định nghĩa lớp độ phức tạp $$\#\mathrm{P}$$ và chứng minh rằng vấn đề tính $$\mathrm{Perm}(A)$$ của một ma trận $$01$$ là vấn đề $$\#\mathrm{P}$$-khó [33]. Đây là một trong những công trình cột mốc mang đến giải Turing năm 2010 cho Valiant. Ông có hai con trai là Greg Valiant (giáo sư khoa Máy tính ở Stanford), và Paul Valiant (giáo sư khoa Máy tính ở Brown).

Ở đây chúng ta chỉ mô tả rất nôm na kết quả của Valiant. Một vấn đề quyết định[^10] là vấn đề mà câu trả lời là có hoặc không tồn tại lời giải. Lớp $$\mathrm{P}$$ là lớp các vấn đề quyết định mà ta có thể tìm lời giải hoặc trả lời không tồn tại lời giải trong thời gian đa thức. Ví dụ, cho một đồ thị $$G = (V, E)$$, vấn đề bắt cặp lớn nhất[^11] hỏi $$G$$ có tập cạnh không giao nhau có kích thước ít nhất $$k$$ hay không. Đây là vấn đề quyết định, và thuật toán trổ hoa[^12] của Edmonds năm 1965 giải nó trong thời gian $$O(\lvert V \rvert^4)$$ [7]. Lớp $$\mathrm{NP}$$ là lớp các vấn đề quyết định mà việc xác minh một lời giải có thật sự là lời giải hay không có thể làm nhanh được trong thời gian đa thức, nhưng việc tìm ra lời giải thì chưa chắc. Ví dụ, nếu ai đó tô màu một đồ thị $$G$$ và nói “đây là một tô màu hợp lệ dùng 3 màu” thì ta dễ dàng kiểm tra được trong thời gian đa thức xem người đó có thành thật hay không. Nhưng nếu cho trước đồ thị $$G$$ thì ta không biết cách nào để trả lời câu hỏi “có tồn tại cách tô $$G$$ dùng 3 màu hay không?” trong thời gian đa thức. Dễ thấy rằng $$\mathrm{P} \subseteq \mathrm{NP}$$, nhưng chứng minh $$\mathrm{P} \ne \mathrm{NP}$$ là một câu hỏi triệu đô. Hiện nay, để chứng minh một vấn đề quyết định nào đó là khó (nghĩa là khó có khả năng tồn tại thời gian đa thức để giải nó) thì thường là ta chứng minh rằng nó khó hơn tất cả các vấn đề trong $$\mathrm{NP}$$. Cụ thể hơn một chút, ta có thể chứng minh rằng nếu trả lời được câu hỏi “$$G$$ có tô bằng 3 màu được không?” một cách hiệu quả thì tất cả các vấn đề trong $$\mathrm{NP}$$ đều có thuật toán hiệu quả để giải. Vì thế, vấn đề tô 3 màu là vấn đề $$\mathrm{NP}$$-khó.

Các vấn đề quyết định là các vấn đề tính toán 1 bit thông tin: bit 0 (trả lời không) hoặc bit 1 (trả lời có). Đây là giải pháp kỹ thuật để chứng minh độ khó. Nhưng tất nhiên các vấn đề thực tế không chỉ là các vấn đề mà output chỉ có 1 bit thông tin. Ví dụ ta cần tính xác suất mà một mạng máy tính là liên thông, cho biết trước xác suất lỗi của các kết nối. Bài toán này gọi là vấn đề độ tin cậy[^13] của một mạng. Hoặc, ta cần tính $$\mathrm{Perm}(A)$$ của một ma trận $$A$$ cho trước. Rõ ràng là trên thực tế có hàng tỉ các vấn đề như vậy. Lớp $$\#\mathrm{P}$$ được Valiant định nghĩa để nắm bắt độ khó của việc tính một con số (thay vì chỉ một bit thông tin): $$\#\mathrm{P}$$ là lớp các vấn đề mà câu trả lời là số lời giải của một vấn đề $$\mathrm{NP}$$. Ví dụ, vấn đề tìm số cách tô đồ thị dùng 3 màu hay vấn đề tìm số tập cạnh không giao nhau với kích thước $$n/2$$ là các vấn đề trong lớp $$\#\mathrm{P}$$.

Rõ ràng là nếu ta đếm được số lời giải, thì ta sẽ quyết định được là có lời giải hay không. Do đó, các vấn đề trong $$\#\mathrm{P}$$ khó hơn các vấn đề tương ứng trong $$\mathrm{NP}$$. Đếm số cách tô 3 màu khó hơn xác minh xem có cách tô 3 màu hay không. Đếm số cách bắt cặp hoàn hảo khó hơn xác minh xem có cách bắt cặp hoàn hảo hay không. Tương tự như $$\mathrm{NP}$$-khó, $$\#\mathrm{P}$$-khó là lớp các vấn đề mà – nếu ta giải được bất kỳ vấn đề nào trong lớp này một cách hiệu quả, thì ta giải được tất cả các vấn đề trong lớp $$\#\mathrm{P}$$ một cách hiệu quả, và do đó ta cũng giải được tất cả các vấn đề trong $$\mathrm{NP}$$ một cách hiệu quả.

Tóm lại, một thuật toán thời gian đa thức cho bất kỳ vấn đề $$\#\mathrm{P}$$-khó nào sẽ dẫn đến hệ quả là $$\mathrm{P} = \mathrm{NP}$$. Trong ngữ cảnh của bài viết này thì điều này có nghĩa là rất khó có khả năng tồn tại một thuật toán tính $$\mathrm{Perm}(A)$$ trong thời gian đa thức – cho dù ma trận $$A$$ là ma trận $$01$$. Không tính được hiệu quả thì ta có hai chọn lựa tự nhiên: một là tìm thuật toán xấp xỉ nó (trong thời gian đa thức), hai là tìm lớp các ma trận $$A$$ mà vẫn tồn tại thuật toán hiệu quả. Chọn lựa thứ hai dẫn ta đến câu hỏi của Pólya và khái niệm định thức Pfaff. Tuy nhiên, trước khi thảo luận câu hỏi của Pólya và định thức Pfaff, ta cần chuẩn bị một ít kiến thức nền về hoán vị.

---

## 2. Vài quan sát cơ bản về hoán vị

Cho hoán vị $$\pi \in S_n$$. Ta có thể biểu diễn $$\pi$$ thành dạng một đồ thị có hướng, với tập đỉnh $$[n]$$, và cạnh $$(i, \pi(i))$$. Đồ thị này là một tập hợp các chu trình không giao nhau, và các chu trình này phủ toàn bộ $$[n]$$. (Xem Hình 3.2.)

![Hình 3.2: Hoán vị và cấu trúc chu trình của nó](/public/epsilon/so-03/figures/fig3-2.svg)

$$\pi = (8\ 3\ 6\ 1\ 2\ 5\ 7\ 4)$$

*Hình 3.2: Hoán vị và cấu trúc chu trình của nó. Hoán vị này có một chu trình chẵn.*

Một *nghịch thế*[^14] của $$\pi$$ là một cặp $$(i, j)$$ sao cho $$i < j$$ và $$\pi(i) > \pi(j)$$. Gọi $$\mathrm{Inv}(\pi)$$ là tổng số các nghịch thế của $$\pi$$. Dấu của $$\pi$$ được định nghĩa là

$$\mathrm{sgn}(\pi) = (-1)^{\mathrm{Inv}(\pi)}.$$

Một *chuyển vị kề*[^15] là hoán vị $$\pi = (1 \cdots i-1\ i+1\ i\ i+2 \cdots n)$$ với $$i \in [n - 1]$$ nào đó; hoán vị này thường được viết là $$(i\ i+1)$$. Nếu ta hợp thành $$\pi$$ và một chuyển vị kề $$(i\ i+1)$$ thì ta được hoán vị

$$\sigma = \pi \circ (i\ i+1) = (\pi(1) \cdots \pi(i-1)\ \pi(i+1)\ \pi(i)\ \pi(i+2) \cdots \pi(n)).$$

Mọi hoán vị $$\sigma$$ tuỳ ý đều có thể đạt đến từ một hoán vị $$\pi$$ tuỳ ý bằng cách áp dụng nhiều chuyển vị kề. Điều này tương đương với thuật toán *sắp xếp bong bóng*[^16]. Trong thuật toán sắp xếp bong bóng, ta dùng chuyển vị kề để phần tử nhỏ nhất trong một dãy số cho trước “nổi” lên đầu tiên, rồi phần tử nhỏ nhì nổi lên vị trí thứ nhì, vân vân. Nghĩa là mọi hoán vị đều chuyển về hoán vị đơn vị được bằng chuyển vị kề. Và như thế thì mọi hoán vị đều chuyển về hoán vị khác được dùng chuyển vị kề.

Dễ thấy rằng $$\mathrm{sgn}(\sigma) = -\mathrm{sgn}(\pi)$$ nếu $$\sigma$$ là hợp thành của $$\pi$$ và một chuyển vị kề. Còn chuyển vị kề thay đổi cấu trúc chu trình của một giao hoán $$\pi$$ như thế nào? Nếu $$i$$ và $$i + 1$$ nằm trên cùng một chu trình của $$\pi$$, thì sau khi chuyển vị chu trình này sẽ bị bẻ thành hai chu trình. Nếu $$i$$ và $$i + 1$$ nằm trên hai chu trình khác nhau thì hai chu trình này sẽ được trộn thành một chu trình.

Các khẳng định vừa rồi cũng đúng cho chuyển vị bất kỳ $$(i\ j)$$, không nhất thiết là chuyển vị kề. Từ đó, ta chứng minh được bài tập sau đây, là một bài tập cơ bản của toán Tổ hợp đếm.

**Bài tập 2.1.** *Chứng minh rằng $$\mathrm{sgn}(\pi) = (-1)^{e(\pi)}$$, trong đó $$e(\pi)$$ là số các chu trình chẵn trong cấu trúc chu trình của $$\pi$$. (Chu trình chẵn là một chu trình có một số chẵn các đỉnh.)*

Một tính chất thú vị nữa của các hoán vị là hai hoán vị liên hợp có cấu trúc chu trình giống hệt nhau. Cụ thể hơn, hoán vị $$\pi$$ và $$\sigma$$ gọi là hai *hoán vị liên hợp*[^17] nếu $$\pi = \tau \circ \sigma \circ \tau^{-1}$$ với $$\tau$$ là một hoán vị nào đó. Ví dụ, nếu $$\pi = (i\ i+1) \circ \sigma \circ (i\ i+1)^{-1}$$ thì cấu trúc chu trình của $$\pi$$ và cấu trúc chu trình của $$\sigma$$ giống y nhau, chỉ đổi chỗ $$i$$ và $$i + 1$$. Hình 3.3 minh hoạ điều này.

![Hình 3.3: Cấu trúc chu trình của hoán vị liên hợp](/public/epsilon/so-03/figures/fig3-3.svg)

*Hình 3.3: Cấu trúc chu trình của $$\sigma = (5\ 7) \circ \pi \circ (5\ 7)^{-1}$$, $$\pi$$ là hoán vị ở Hình 3.2.*

---

## 3. Câu hỏi của Pólya

Năm 1913, George Pólya [24] quan sát rằng

$$\det \begin{bmatrix} a & b \\ c & d \end{bmatrix} = \mathrm{Perm} \begin{bmatrix} a & b \\ -c & d \end{bmatrix},$$

nghĩa là với mọi ma trận $$2 \times 2$$ thì có cách đổi dấu một (vài) phần tử của ma trận để biến vĩnh thức thành định thức. Pólya thắc mắc là điều này có đúng với mọi ma trận hay không? Cụ thể hơn, câu hỏi của Pólya như sau. Cho trước một ma trận $$A = (a_{ij})$$. Có tồn tại một ma trận $$B = (b_{ij})$$ sao cho $$b_{ij} = \pm a_{ij}$$, với mọi $$i, j \in [n]$$, **và**, với mọi hoán vị $$\pi \in S_n$$ ta có

$$\prod_{i=1}^n a_{i\pi(i)} = \mathrm{sgn}(\pi) \prod_{i=1}^n b_{i\pi(i)}. \qquad (3.8)$$

Trong đó, $$\mathrm{sgn}(\pi) \in \{+1, -1\}$$ là dấu của hoán vị $$\pi$$, đã định nghĩa trong phần trước. Theo khai triển Leibniz thì

$$\det(B) = \sum_{\pi \in S_n} \mathrm{sgn}(\pi) \prod_{i=1}^n b_{i\pi(i)}.$$

Do đó, nếu tồn tại ma trận $$B$$ như trên thì $$\mathrm{Perm}(A) = \det(B)$$. Từ nay, ma trận $$B$$ thoả tính chất này sẽ được gọi là ma trận Pólya của ma trận $$A$$.

Cũng trong năm đó, Gábor Szegő[^18] [31] trả lời là không, vì với mọi $$n \ge 3$$ luôn tồn tại một ma trận $$n \times n$$ không có ma trận Pólya tương ứng.

**Bài tập 3.1.** *Gọi $$J_3$$ là ma trận $$3 \times 3$$ gồm toàn các số $$1$$. Chứng minh rằng $$J_3$$ không có ma trận Pólya. Dựa vào đó, chứng minh rằng với mọi $$n \ge 3$$, tồn tại ma trận $$n \times n$$ không có ma trận Pólya tương ứng.*

Câu hỏi tự nhiên tiếp theo, cũng là câu hỏi chính của phần này của bài viết, như sau:

**Câu hỏi 3.2 (Câu hỏi của Pólya).** *Ma trận $$A$$ phải như thế nào thì mới có ma trận Pólya cho nó?*

Giả sử $$A$$ có ma trận Pólya $$B$$. Thì ta có thể viết $$B = A \circ L$$ là tích Hadamard của $$A$$ và một ma trận $$L = (\ell_{ij})$$. Trong đó $$b_{ij} = a_{ij}\ell_{ij}$$ với mọi $$i, j \in [n]$$, $$\ell_{ij} \in \{-1, 0, 1\}$$, và $$\ell_{ij} \ne 0$$ nếu $$a_{ij} \ne 0$$. Từ (3.8) ta suy ra ma trận $$L$$ phải thoả mãn tính chất sau đây. Nếu $$\prod_{i=1}^n a_{i\pi(i)} \ne 0$$ thì

$$\mathrm{sgn}(\pi) \prod_{i=1}^n \ell_{i\pi(i)} = 1, \qquad (3.9)$$

nghĩa là tất cả các số hạng khác $$0$$ trong khai triển Leibniz của định thức của $$L$$ đều bằng $$1$$.

Một ma trận $$L$$ với các phần tử trong tập $$\{-1, 0, 1\}$$ được gọi là ma trận *không kỳ dị về dấu*[^19] nếu nó thoả điều kiện là tất cả các số hạng khác $$0$$ trong khai triển định thức của $$L$$ đều có cùng dấu, và tồn tại ít nhất một số hạng khác $$0$$. Tập các cặp $$(i, j)$$ sao cho $$a_{ij} \ne 0$$ được gọi là *giàn tựa*[^20] của $$A$$. Phân tích vừa rồi cho thấy câu hỏi của Pólya tương đương với câu hỏi sau đây:

**Câu hỏi 3.3.** *Cho trước một ma trận $$A$$, khi nào thì tồn tại một ma trận $$L$$ có cùng giàn tựa như $$A$$, và $$L$$ là ma trận không kỳ dị về dấu.*

Một điều rất thú vị là đây là câu hỏi có ứng dụng trong Kinh Tế học, được chính Paul Samuelson (Nobel Kinh tế, 1970) đặt ra trong quyển *“Nền tảng của phân tích Kinh Tế”* năm 1947 [27].

Để tìm cách trả lời câu hỏi 3.3, ta sắp xếp nó lại thành một bài toán Tổ hợp. Trước hết, xây dựng một đồ thị hai phần $$G = (R \cup C, E)$$, trong đó $$R = [n]$$ là tập các hàng của $$A$$, $$C = [n]$$ là tập các cột của $$A$$, và có một cạnh $$(i, j) \in E$$ trong đồ thị $$G$$ nếu và chỉ nếu $$a_{ij} \ne 0$$. Mỗi ma trận $$L$$ có cùng giàn tựa như $$A$$ tương ứng với một phép gán các hệ số $$\{-1, +1\}$$ vào các cạnh của đồ thị $$G$$. Bất kể ta gán hệ số như thế nào, khai triển định thức của $$L$$ có một số hạng khác $$0$$ nếu và chỉ nếu tồn tại một bắt cặp hoàn hảo trong đồ thị $$G$$; tại vì mỗi số hạng khác $$0$$ trong khai triển định thức tương ứng với một bắt cặp hoàn hảo. Như vậy, không mất tính tổng quát ta có thể giả sử là $$G$$ có ít nhất một bắt cặp hoàn hảo. Bắt cặp hoàn hảo (nếu có) của một đồ thị hai phần $$G$$ có thể tính được bằng nhiều thuật toán, ví dụ như thuật toán nới dài đường dẫn[^21] hoặc thuật toán Hopcroft–Karp [12] với thời gian chạy là $$O\left(\sqrt{\lvert V(G) \rvert} \lvert E(G) \rvert\right) = O(n^{5/2})$$.

Gọi $$\pi \in S_n$$ là một bắt cặp hoàn hảo của $$G$$, nghĩa là các cạnh $$(i, \pi(i))$$ thuộc về bắt cặp này. Nếu ta xáo trộn các hàng hoặc các cột của một ma trận $$L$$ thì ta không thay đổi tính chất không kỳ dị về dấu của nó. Do đó, không mất tính tổng quát ta có thể giả sử $$\pi(i) = i$$ bằng cách đánh số lại các đỉnh trong tập $$R$$. Còn nữa, khi ta nhân một hàng hoặc một cột bất kỳ của $$L$$ với giá trị $$-1$$ thì ta cũng không thay đổi tính chất không kỳ dị về dấu của $$L$$. Do đó, ta có thể giả sử rằng phép gán hệ số vào các cạnh của $$G$$ gán số $$1$$ cho tất cả các cạnh $$(i, i)$$ của $$G$$.

Tiếp tục với hành trình sắp xếp lại bài toán. Bây giờ ta xây dựng một đồ thị có hướng $$D = ([n], E(D))$$ bằng hai bước: (1) định hướng tất cả các cạnh $$(i, j) \in E(G)$$, $$i \in R$$, $$j \in C$$, bằng cách đổi nó thành một mũi tên từ $$i$$ đến $$j$$; và (2) sau đó nhập đỉnh $$i \in R$$ và đỉnh $$i \in C$$ của $$G$$ làm một. Sau khi làm điều này thì đồ thị $$D$$ có $$n$$ đỉnh, mỗi đỉnh $$i$$ có một cái *vòng*[^22] là một mũi tên trỏ từ $$i$$ đến $$i$$. Tại vì, ở trong $$G$$ thì có mũi tên từ $$i \in R$$ vào $$i \in C$$. Ngoài ra, mọi hoán vị $$\pi \in S_n$$ sao cho $$(i, \pi(i)) \in E(G)$$, $$\forall i \in [n]$$, tương ứng với một bộ các chu trình không giao nhau của đồ thị $$D$$, và các chu trình này phủ toàn bộ các đỉnh của $$D$$. Một tập các chu trình (có hướng) như vậy của $$D$$ được gọi là một *phủ chu trình*[^23] của $$D$$.

Tóm lại, bài toán của ta đã chuyển từ gán hệ số $$\{-1, 1\}$$ vào các cạnh vô hướng của $$G$$ thành việc gán hệ số $$w : E(D) \to \{-1, 1\}$$ vào các cạnh có hướng của $$D$$. Với phủ chu trình $$\pi$$, định nghĩa “cân nặng” của nó là

$$w(\pi) = \mathrm{sgn}(\pi) \prod_{i=1}^n w(i, \pi(i)).$$

(Ở đây ta lạm dụng ký hiệu, và dùng luôn $$w$$ để ký hiệu hàm cân nặng của các phủ chu trình.) Và ta muốn tìm một phép gán hệ số sao cho $$w(\pi) = 1$$, với mọi phủ chu trình $$\pi$$ của $$D$$. Thật ra bài toán chỉ đòi hỏi các số hạng này cùng dấu, nhưng vì $$\pi(i) = i$$ là một trong các phủ chu trình, và cân nặng của nó bằng $$1$$, nên ta biết tất cả các cân nặng của các phủ chu trình đều phải bằng $$1$$.

Mặc dù đã chuyển vấn đề từ ma trận về vấn đề đồ thị phần nào dễ hình dung hơn, chúng ta vẫn tuyệt nhiên không biết cách nào để (bằng thuật toán) kiểm tra xem có phép gán hệ số như mong muốn hay không. Vazirani và Yannakakis [40] lại sắp xếp tiếp bài toán này.

**Bổ đề 3.4 (Vazirani-Yannakakis, 1988).** *Cho một đồ thị có hướng $$D = ([n], E)$$ với $$n$$ vòng $$(i, i) \in E$$. Tồn tại một phép gán hệ số $$w : E \to \{-1, 1\}$$ sao cho tất cả các phủ chu trình của $$D$$ đều có cân nặng bằng $$1$$ nếu và chỉ nếu tồn tại một phép gán hệ số $$w : E \to \{-1, 1\}$$ sao cho, với mỗi chu trình $$C$$ của $$D$$, thì có một số lẻ các cạnh của $$C$$ với hệ số bằng $$1$$.*

*Chứng minh.* Giả sử tồn tại phép gán hệ số sao cho mỗi chu trình $$C$$ của $$D$$ đều có một số lẻ các cạnh với hệ số bằng $$1$$. Như vậy, một chu trình lẻ có một số chẵn các hệ số $$-1$$; và một chu trình chẵn có một số lẻ các hệ số $$-1$$. Gọi $$\pi$$ là một phủ chu trình bất kỳ của $$D$$. Từ Bài tập 2.1, ta biết $$\mathrm{sgn}(\pi) = (-1)^c$$ trong đó $$c$$ là số các chu trình chẵn của $$\pi$$. Từ đó, dễ thấy $$w(\pi) = 1$$.

Ngược lại, giả sử tồn tại một phép gán hệ số sao cho tất cả các phủ chu trình đều có cân nặng là $$1$$. Gọi $$C$$ là một chu trình bất kỳ của $$D$$. Nếu ta lấy $$C$$, cùng với các vòng $$(i, i)$$ với mọi $$i \notin C$$, thì ta có một phủ chu trình $$\pi$$. Nếu $$C$$ là chu trình lẻ, thì $$\mathrm{sgn}(\pi) = 1$$ – do $$\pi$$ không có chu trình chẵn. Vì thế, phải có một số chẵn các hệ số $$-1$$ trên chu trình $$C$$. Ngược lại, nếu $$C$$ là chu trình chẵn thì $$\mathrm{sgn}(\pi) = -1$$. Vì thế, phải có một số lẻ các hệ số $$-1$$ trên $$C$$. $$\square$$

Đến đây thì vấn đề rõ ràng hơn một chút. Tuy nhiên, kể cả khi ai đó cho ta một phép gán hệ số thì ta cũng không biết cách nào để kiểm tra một cách hiệu quả xem phép gán hệ số đó có tốt hay không. Tại vì, tổng số các chu trình của một đồ thị cho trước có thể là hàm mũ. Ta không thể đi kiểm tra từng chu trình một được. Đó là chưa nói đến chuyện phải đi qua tất cả các phép gán hệ số $$\{-1, 1\}$$.

**Định nghĩa 3.5.** *Một đồ thị có hướng $$D$$ được gọi là đồ thị chẵn nếu, với mọi phép gán hệ số $$\{-1, 1\}$$ vào các cạnh của $$D$$, luôn tồn tại một chu trình của $$D$$ có một số chẵn các hệ số $$1$$.*

Bổ đề Vazirani-Yannakakis ở trên đã cho ta biết câu hỏi của Pólya tương đương với câu hỏi kiểm tra xem một đồ thị có hướng có phải đồ thị chẵn hay không. Năm 1987, Paul Seymour và Carsten Thomassen [29] nghiên cứu các ma trận không kỳ dị về dấu, và đã chứng minh rằng, tồn tại một đồ thị có hướng $$H$$ sao cho $$D$$ là đồ thị chẵn nếu và chỉ nếu $$H$$ có một chu trình với một số chẵn các cạnh. Và $$H$$ có thể xây dựng được từ $$D$$ trong thời gian đa thức. Như vậy, ta có

**Định lý 3.6.** *Câu hỏi của Pólya tương đương về mặt thuật toán với bài toán xác minh xem một đồ thị có hướng $$H$$ có một chu trình với số chẵn các cạnh hay không.*

Chứng minh định lý trên không tầm thường, mặc dù cũng không phải quá khó. Xem thêm phần Chú Thích ở cuối bài và các tham khảo từ đó. Câu hỏi của Pólya đã trở thành một câu hỏi rất rõ ràng về mặt tổ hợp, nhưng ta vẫn hoàn toàn không biết cách trả lời câu hỏi trong thời gian đa thức.

Cuối cùng, đến năm 1999 thì Robertson, Seymour, và Thomas [26] thiết kế thuật toán trả lời câu hỏi này trong thời gian đa thức. Bài báo này ở tờ *Annals of Mathematics*. Như vậy là sau 86 năm, câu hỏi của Pólya đã được trả lời thoả đáng. Không những thế, như sẽ được đề cập ở phần tới của bài, câu hỏi này có liên quan mật thiết đến một đối tượng đại số tuyến tính khác – *định thức Pfaff* – quyến rũ không kém định thức và vĩnh thức.

---

## 4. Định thức Pfaff

Cũng như vĩnh thức và định thức, định thức Pfaff là một đa thức đa biến, với các biến là các phần tử của một ma trận vuông. Trong phần này của bài viết, tôi sẽ giải thích tại sao Định thức Pfaff liên quan đến định thức, đến tổng số cách bắt cặp hoàn hảo của một đồ thị cho trước, và do đó liên đới đến vĩnh thức.

### 4.1. Định thức Pfaff

Gọi $$n$$ là một số nguyên dương chẵn. Gọi $$\mathcal{F}_n$$ là tập tất cả các phân hoạch của $$[n]$$ thành $$n/2$$ cặp số. Như vậy, mỗi thành viên $$F \in \mathcal{F}_n$$ là một tập $$n/2$$ cặp $$(i, j)$$, $$i < j$$, sao cho tất cả các số trong $$[n]$$ đều thuộc về một cặp nào đó của $$F$$. Hai cặp $$(i, j), (i', j') \in F$$ được gọi là hai cặp *cắt nhau*[^24] nếu

$$i < i' < j < j'.$$

Đơn giản là nếu ta vẽ hai cung từ $$i$$ đến $$j$$ và từ $$i'$$ đến $$j'$$ thì chúng cắt nhau, như hình sau đây.

![Hai cung cắt nhau](/public/epsilon/so-03/figures/fig3-crossing.svg)

Gọi $$\chi(F)$$ là tổng số cặp cắt nhau trong $$F$$.

Định thức Pfaff được định nghĩa như sau. Gọi $$A = (a_{ij})$$ là một ma trận *phản xứng*[^25], nghĩa là $$A = -A^T$$, thì định thức Pfaff của $$A$$, ký hiệu là $$\mathrm{Pf}(A)$$, được định nghĩa là

$$\mathrm{Pf}(A) = \sum_{F \in \mathcal{F}_n} (-1)^{\chi(F)} \prod_{(i, j) \in F} a_{ij}. \qquad (3.10)$$

**Bài tập 4.1.** *Có một cách khác để định nghĩa “dấu” của một thành viên $$F \in \mathcal{F}_n$$. Giả sử $$F = \left\{ \{i_1, j_1\}, \dots, \{i_{n/2}, j_{n/2}\} \right\}$$, trong đó $$i_\ell < j_\ell$$ với mọi $$\ell \in [n/2]$$. Gọi $$\pi$$ là hoán vị sau đây*

$$\pi = \begin{pmatrix} 1 & 2 & 3 & 4 & \cdots & n-1 & n \\ i_1 & j_1 & i_2 & j_2 & \cdots & i_{n/2} & j_{n/2} \end{pmatrix}$$

*Chứng minh rằng $$(-1)^{\chi(F)} = \mathrm{sgn}(\pi)$$. (Trong một số sách bạn đọc sẽ thấy họ dùng $$\mathrm{sgn}(\pi)$$ thay vì $$(-1)^{\chi(F)}$$ để định nghĩa định thức Pfaff.)*

Theo quyển *“Chứng minh và khẳng định”*[^26] của David M. Bressoud [5] thì các tổng dạng định thức Pfaff xuất hiện đầu tiên từ một bài báo của Johann Friedrich Pfaff từ năm 1815. Ông mô tả một phương pháp giải một hệ $$2n$$ phương trình vi phân bậc nhất bằng cách dùng biến và phương trình phụ trợ. Các phương trình phụ trợ này gồm tổng của một số tỉ lệ mà tử số là các định thức Pfaff. Lúc đó Pfaff đã gần 50 tuổi, và công trình của ông cũng không được đọc rộng rãi cho đến khi Carl Gustav Jacob Jacobi viết một bài về phương pháp của Pfaff. Định thức Pfaff liên hệ mật thiết đến các ma trận phản xứng. Các người khổng lồ Poisson, Lagrange, Laplace, và Monge đã làm việc với các ma trận này trong nửa đầu thế kỷ 18. Nhưng phải đến Jacobi mới nhận ra được liên hệ giữa định thức Pfaff và định thức của một ma trận. Mà kể cả như vậy, thì cũng phải chờ đến Arthur Cayley (1847) thì người ta mới biết đến đẳng thức quan trọng $$\det(A) = \mathrm{Pf}(A)^2$$. Trên Wikipedia thì nói đẳng thức này do Thomas Muir chứng minh trong quyển sách của ông về định thức năm 1882. Nhưng tôi tin Bressoud đúng! Duyệt nhanh qua quyển sách của Muir thì hơi khó khẳng định vì ông không viết theo kiểu ai đã chứng minh cái gì.

Chúng ta chứng minh đẳng thức này ở đây dùng phương pháp tổ hợp của John Stembridge [30]; đây là một bài báo thật sự là tuyệt hảo trong toán tổ hợp đếm.

**Định lý 4.2 (Cayley, 1847).** *Gọi $$A$$ là một ma trận phản xứng $$n \times n$$ với $$n$$ chẵn. Ta có,*

$$\det(A) = \mathrm{Pf}(A)^2.$$

*Chứng minh của John Stembridge.* Trước hết, chúng ta viết lại vế trái của đẳng thức trên dùng thêm kiến thức là $$A$$ là ma trận phản xứng. Khi ta khai triển định thức

$$\det(A) = \sum_{\pi \in S_n} \mathrm{sgn}(\pi) \prod_{i=1}^n a_{i\pi(i)}$$

thì sẽ có nhiều cặp số hạng bù trừ lẫn nhau vì $$A$$ là ma trận phản xứng. Cụ thể hơn, giả sử có một chu trình $$C$$ của $$\pi$$ là chu trình lẻ (như chu trình $$(1\ 8\ 4)$$ trong Hình 3.2). Gọi $$\pi'$$ là hoán vị có các chu trình giống hệt như $$\pi$$, ngoại trừ chu trình lẻ $$C$$ bị đảo chiều. Khi đó, $$\mathrm{sgn}(\pi) = \mathrm{sgn}(\pi')$$, và $$\prod_{i=1}^n a_{i\pi(i)} = -\prod_{i=1}^n a_{i\pi'(i)}$$. Như vậy hai số hạng tương ứng với $$\pi$$ và $$\pi'$$ bù trừ lẫn nhau. Ta có thể bắt cặp các hoán vị trong $$S_n$$ bằng cách này. Nếu $$\pi$$ có một chu trình lẻ, thì ta lấy chu trình lẻ có chứa số bé nhất trong các chu trình lẻ, rồi đảo chiều chu trình lẻ này để lấy $$\pi'$$. Đây là một bắt cặp hoàn hảo giữa các hoán vị có (ít nhất một) chu trình lẻ. Do đó, gọi $$E_n \subseteq S_n$$ là tập tất cả các hoán vị của $$[n]$$ với toàn chu trình chẵn, ta có

$$\det(A) = \sum_{\pi \in E_n} (-1)^{e(\pi)} \prod_{i=1}^n a_{i\pi(i)}. \qquad (3.11)$$

(Nhớ rằng, như đã định nghĩa trong Bài tập 2.1, $$e(\pi)$$ là số chu trình chẵn của $$\pi$$.) Bây giờ ta viết lại vế phải của đẳng thức cần chứng minh.

$$\begin{aligned}
\mathrm{Pf}(A)^2 &= \left( \sum_{F \in \mathcal{F}_n} (-1)^{\chi(F)} \prod_{(i,j) \in F} a_{ij} \right) \cdot \left( \sum_{F' \in \mathcal{F}_n} (-1)^{\chi(F')} \prod_{(i',j') \in F'} a_{i'j'} \right) \\
&= \sum_{(F, F') \in \mathcal{F}_n \times \mathcal{F}_n} (-1)^{\chi(F)+\chi(F')} \left[ \prod_{(i,j) \in F} a_{ij} \right] \cdot \left[ \prod_{(i',j') \in F'} a_{i'j'} \right] \\
&= \sum_{(F, F') \in \mathcal{F}_n \times \mathcal{F}_n} (-1)^{\chi(F)+\chi(F')} \prod_{(i,j) \in F \cup F'} a_{ij}.
\end{aligned}$$

Kế hoạch là tìm một song ánh giữa $$E_n$$ và $$\mathcal{F}_n \times \mathcal{F}_n$$ sao cho, với mỗi $$\pi \in E_n$$ có duy nhất một cặp $$(F, F')$$ tương ứng (và ngược lại) để có đẳng thức sau đây là xong:

$$(-1)^{e(\pi)} \prod_{i=1}^n a_{i\pi(i)} = (-1)^{\chi(F)+\chi(F')} \prod_{(i,j) \in F \cup F'} a_{ij}. \qquad (3.12)$$

Tìm một song ánh giữa $$E_n$$ và $$\mathcal{F}_n \times \mathcal{F}_n$$ là điều rất dễ dàng. Một cặp $$(F, F') \in \mathcal{F}_n \times \mathcal{F}_n$$ là một cặp (có thứ tự) bắt cặp hoàn hảo các số trong $$[n]$$. Ta gọi các cạnh của $$F$$ là cạnh xanh và cạnh của $$F'$$ là cạnh đỏ. Có tất cả $$n/2$$ cạnh xanh, $$n/2$$ cạnh đỏ, và tập các cạnh cùng màu là một bắt cặp hoàn hảo. Khi ta vẽ cả các cạnh xanh và đỏ vào cùng một đồ thị với $$[n]$$ là tập đỉnh, thì mỗi đỉnh có bậc bằng đúng $$2$$. Cụ thể hơn thì mỗi đỉnh kề với một cạnh xanh và một cạnh đỏ. Do đó, tập $$n$$ cạnh này tạo thành một phủ chu trình của $$[n]$$. Mỗi chu trình trong phủ chu trình này có chiều dài chẵn, vì nếu ta đi vòng theo mỗi chu trình ta gặp các màu xanh và đỏ luân phiên nhau.

Cho đến đây thì ta vẫn chưa được một hoán vị vì phủ chu trình này chưa có hướng. Để định hướng cho mỗi chu trình thì ta bắt đầu từ đỉnh nhỏ nhất của chu trình, và đi theo cạnh xanh trước. Dễ thấy đây là song ánh, vì cho trước một phủ chu trình $$\pi \in E_n$$, ta làm ngược lại: đi từ đỉnh nhỏ nhất của mỗi chu trình, và tô màu xanh đỏ thay phiên nhau cho các cạnh. Hình 3.4 minh họa song ánh này. Ta gọi song ánh này là *song ánh Stembridge*.

![Hình 3.4: Song ánh giữa En và Fn x Fn](/public/epsilon/so-03/figures/fig3-4.svg)

Tương ứng với hoán vị $$\pi = (5\ 4\ 1\ 2\ 7\ 6\ 8\ 3)$$

*Hình 3.4: Song ánh giữa $$E_n$$ và $$\mathcal{F}_n \times \mathcal{F}_n$$.*

Như vậy, điều duy nhất còn lại để chứng minh là chứng minh rằng $$\mathrm{sgn}(\pi)$$ có cùng “dấu” với cặp ảnh $$(F, F')$$ của nó trong song ánh Stembridge. Với $$\pi \in E_n$$, gọi $$r(\pi) = \lvert \{i \mid \pi(i) < i\} \rvert$$ thì đẳng thức cần chứng minh (3.12) tương đương với

$$e(\pi) + r(\pi) \equiv \chi(F) + \chi(F') \pmod{2}. \qquad (3.13)$$

Ví dụ, đẳng thức này tất nhiên là đúng với $$\pi = (2\ 1\ 4\ 3 \dots n\ n-1)$$ vì khi đó $$e(\pi) = n/2$$ và $$r(\pi) = n/2$$.

Bây giờ giả sử (3.13) đúng với một hoán vị $$\pi$$ nào đó, ta chứng minh là nó cũng đúng với hoán vị liên hợp $$\sigma = (i\ i+1) \circ \pi \circ (i\ i+1)^{-1}$$. Gọi $$(F, F')$$ là ảnh của $$\pi$$. Ta phân biệt hai trường hợp:

- Nếu $$i$$ và $$i + 1$$ nằm kề nhau trong cùng một chu trình của $$\pi$$, thì hoán chuyển $$i$$ và $$i + 1$$ ta sẽ thay đổi $$r(\pi) \bmod 2$$, nhưng giữ nguyên $$e(\pi)$$. Không khó để thấy rằng ta cũng thay đổi hoặc là $$\chi(F) \bmod 2$$ hoặc là $$\chi(F') \bmod 2$$, nhưng không thay đổi cả hai. Ví dụ, nếu giữa $$i$$ và $$i + 1$$ có một cạnh màu xanh, thì hoán chuyển vị trí của $$i$$ và $$i + 1$$ sẽ không thay đổi số điểm cắt nhau của các cạnh màu xanh. Còn $$i$$ và $$i + 1$$ sẽ kề với hai cạnh màu đỏ khác nhau. Nếu chúng không cắt nhau thì sẽ cắt nhau sau khi hoán chuyển, và nếu chúng đã cắt nhau thì sẽ không cắt nhau sau khi hoán chuyển.
- Nếu $$i$$ và $$i + 1$$ không nằm kề nhau trong cùng một chu trình của $$\pi$$ thì hoán chuyển $$i$$ và $$i + 1$$ sẽ giữ $$r(\pi)$$ (và $$e(\pi)$$) nguyên trạng; nhưng lần này cả $$\chi(F)$$ và $$\chi(F')$$ đều thay đổi.

Như vậy, để chứng minh (3.13) đúng cho $$\pi$$, ta chỉ cần chứng minh (3.13) đúng cho $$\sigma$$ – miễn là ta có thể chuyển $$\pi$$ thành $$\sigma$$ bằng (nhiều lần) đổi chỗ hai số nguyên liên tiếp. Mà bằng cách đổi chỗ hai số nguyên liên tiếp thì ta có thể chuyển $$\pi$$ thành một hoán vị mà chu trình thứ nhất $$C_1$$ chứa các số nguyên nhỏ nhất $$\{1, 2, \dots, \lvert C_1 \rvert\}$$, chu trình thứ hai chứa các số nguyên kế tiếp, theo cùng thứ tự, vân vân. Dễ thấy rằng (3.13) đúng với $$\sigma$$ thoả tính chất này. $$\square$$

### 4.2. Định hướng Pfaff

Gọi $$A = (a_{ij})$$ là ma trận kề[^27] của một đồ thị vô hướng $$G = (V, E)$$, nghĩa là $$a_{ij} = 1$$ nếu $$ij$$ là một cạnh. Mỗi số hạng $$(-1)^{\chi(F)} \prod_{ij \in F} a_{ij}$$ của khai triển định thức Pfaff của $$A$$ khác $$0$$ nếu và chỉ nếu $$F$$ là một bắt cặp hoàn hảo của $$G$$. Tiếc là $$A$$ là ma trận đối xứng chứ không phải ma trận phản xứng. Năm 1961, các nhà Vật lý Pieter Kasteleyn [14, 15] (người Hà Lan), Harold Neville Vazeille Temperley và Michael Fisher [32] (người Anh) nhận ra một ý tưởng đơn giản. Giả sử ta định hướng các cạnh $$ij$$ của $$G$$, và gán $$a_{ij} = 1$$ nếu $$i \to j$$ còn $$a_{ij} = -1$$ nếu $$j \to i$$, thì ma trận $$A$$ của định hướng của $$G$$ là ma trận phản xứng. Khi đó, nếu tồn tại một định hướng của $$G$$ sao cho tất cả các số hạng khác $$0$$ của khai triển định thức Pfaff của $$A$$ đều có cùng dấu, thì khi đó Định Lý 4.2 sẽ cho ta cách đếm nhanh số các bắt cặp hoàn hảo của đồ thị $$G$$ dùng định thức! Một định hướng của $$G$$ thoả tính chất này gọi là *định hướng Pfaffian* của đồ thị. Và, thuật toán này bây giờ ta gọi là thuật toán FKT.

Hai câu hỏi ta cần trả lời là:

- Khi nào thì tồn tại một định hướng Pfaff cho $$G$$?
- Nếu biết định hướng Pfaff tồn tại, thì làm thế nào để tìm nó một cách hiệu quả?

Để tìm cách trả lời các câu hỏi này, ta tìm một miêu tả mang tính tổ hợp hơn của định hướng Pfaff. Một chu trình $$C$$ của $$G$$ là một *chu trình tốt* nếu nó có số chẵn các đỉnh và có một bắt cặp hoàn hảo trong đồ thị $$G - C$$. Cho một định hướng $$\vec{G}$$ của $$G$$ thì chu trình $$C$$ được gọi là *chu trình định hướng lẻ* nếu đi vòng quanh $$C$$ theo một chiều nhất định thì số mũi tên xuôi chiều ta thấy là số lẻ. Tất nhiên, vì $$C$$ chẵn nên khi ta đi theo chiều ngược lại thì số mũi tên xuôi chiều cũng là số lẻ.

**Bổ đề 4.3.** *Cho $$\vec{G}$$ là một định hướng của $$G$$, thì $$\vec{G}$$ là định hướng Pfaff nếu và chỉ nếu tất cả các chu trình tốt của $$G$$ đều được $$\vec{G}$$ định hướng lẻ.*

*Chứng minh.* Gọi $$A$$ là ma trận kề của $$\vec{G}$$, nghĩa là $$a_{ij} = 1$$ nếu $$(i, j) \in E(\vec{G})$$, $$a_{ij} = -1$$ nếu $$(j, i) \in E(\vec{G})$$, ngoài ra thì $$a_{ij} = 0$$. Gọi $$F$$ và $$F'$$ là hai bắt cặp hoàn hảo của $$G$$, thì $$\vec{G}$$ là định hướng Pfaff nếu và chỉ nếu

$$(-1)^{\chi(F)} \prod_{(i,j) \in F} a_{ij} = (-1)^{\chi(F')} \prod_{(i',j') \in F'} a_{i'j'},$$

với mọi cặp $$(F, F')$$. Đẳng thức này tương đương với

$$(-1)^{\chi(F)+\chi(F')} \prod_{(i,j) \in F \cup F'} a_{ij} = 1. \qquad (3.14)$$

Lưu ý rằng $$F, F' \in \mathcal{F}_n$$, và nếu $$(i, j) \in F \cup F'$$ thì $$i < j$$. Gọi $$\pi$$ là ảnh của $$(F, F')$$ trong song ánh Stembridge. Từ đẳng thức (3.13), ta suy ra (3.14) tương đương với

$$(-1)^{e(\pi)+r(\pi)} \prod_{(i,j) \in F \cup F'} a_{ij} = 1. \qquad (3.15)$$

Đến đây, ta bắt đầu chứng minh chiều thuận của bổ đề. Giả sử $$\vec{G}$$ là một định hướng Pfaff của $$G$$. Gọi $$C$$ là một chu trình tốt. Gọi $$M$$ là một bắt cặp hoàn hảo của $$G - C$$. Ta có thể tách $$C$$ ra thành hai bắt cặp $$C_1$$ và $$C_2$$ bằng cách đi vòng theo $$C$$, bỏ một cạnh vào $$C_1$$, cạnh kế vào $$C_2$$, luân phiên nhau. Định nghĩa $$F = M \cup C_1$$ và $$F' = M \cup C_2$$, thì $$F$$ và $$F'$$ là hai bắt cặp hoàn hảo của $$G$$. Gọi $$\pi$$ là ảnh của cặp $$(F, F')$$ qua song ánh Stembridge, thì như phân tích ở trên đẳng thức (3.15) được thoả mãn. Gọi $$V(C)$$ là tập các đỉnh của $$C$$, và $$E(C)$$ là tập các cạnh. Định nghĩa

$$r(C) = \lvert \{i \in V(C) \mid \pi(i) < i\} \rvert.$$

Dễ thấy rằng

$$\begin{aligned}
e(\pi) &= \lvert M \rvert + 1 \\
r(\pi) &= \lvert M \rvert + r(C).
\end{aligned}$$

Định nghĩa

$$s(i, j) = \begin{cases} 1 & i < j \\ -1 & j \ge i \end{cases}.$$

Do $$A$$ là ma trận phản xứng, nếu $$i < j$$ ta có $$a_{ij} = s(i, j)a_{ij}$$ và nếu $$j < i$$ ta có $$a_{ji} = s(i, j)a_{ij}$$. Vì thế,

$$\begin{aligned}
\prod_{(i,j) \in F \cup F'} a_{ij} &= \prod_{\substack{ij \in E(C) \\ i < j}} a_{ij} \cdot \prod_{ij \in M} a_{ij}^2 \\
&= \prod_{i \in V(C)} s(i, \pi(i)) \cdot a_{i\pi(i)} \\
&= (-1)^{r(C)} \prod_{i \in V(C)} a_{i\pi(i)}.
\end{aligned}$$

Các đẳng thức vừa rồi, cộng với đẳng thức (3.15) dẫn đến $$\prod_{i \in V(C)} a_{i\pi(i)} = -1$$, nghĩa là $$C$$ được định hướng lẻ.

Cho chiều ngược lại, giả sử mọi chu trình tốt đều được định hướng lẻ. Ta chứng minh đẳng thức (3.15) đúng với mọi cặp bắt cặp hoàn hảo $$F$$ và $$F'$$. Dễ thấy rằng $$F \cup F'$$ là hội của $$k$$ chu trình tốt $$C_1 \cup \dots \cup C_k$$. Tương tự như trên,

$$e(\pi) + r(\pi) \equiv \sum_{\ell=1}^k (r(C_\ell) + 1) \pmod{2}.$$

Và

$$\prod_{(i,j) \in F \cup F'} a_{ij} = \prod_{\ell=1}^k \left[ (-1)^{r(C_\ell)} \prod_{i \in V(C_\ell)} a_{i\pi(i)} \right] = \prod_{\ell=1}^k \left[ (-1)^{r(C_\ell)} \cdot (-1) \right].$$

Do đó (3.15) đã được chứng minh. $$\square$$

Bạn đọc hẳn đã nhận ra sự tương đồng giữa bài toán tìm định hướng Pfaff của một đồ thị và câu hỏi của Pólya. Điều này không phải là ngẫu nhiên. Hai bài toán này tương đương với nhau (về mặt thuật toán) nếu $$G$$ là đồ thị hai phần; xem chứng minh trong bài của Vazirani và Yannakakis [40].

Tuy nhiên, kết quả của FKT đi một bước theo hướng khác, rất đẹp. Họ chứng minh rằng luôn tồn tại một định hướng Pfaff nếu $$G$$ là *đồ thị phẳng*,[^28] nghĩa là ta có thể vẽ $$G$$ trên mặt phẳng sao cho không có cạnh nào giao cạnh nào.

**Định lý 4.4 (FKT, 1961).** *Nếu $$G$$ là một đồ thị phẳng thì luôn tồn tại định hướng Pfaff cho nó.*

*Chứng minh.* Ta xét một cách vẽ $$G$$ trên mặt phẳng tuỳ ý.[^29] Không mất tính tổng quát ta giả sử $$G$$ là đồ thị liên thông. Đồ thị $$G$$ sẽ chia mặt phẳng ra thành nhiều *mặt*[^30], trong đó phần vô hạn ngoài $$G$$ được gọi là mặt vô hạn của $$G$$. Các mặt còn lại là các mặt hữu hạn. Nếu $$G$$ không phải là cây thì sẽ có ít nhất một mặt hữu hạn, và mặt vô hạn giáp ranh với một số mặt hữu hạn. Xem Hình 3.5.

![Hình 3.5: Một đồ thị phẳng, 12 đỉnh, 15 cạnh, 5 mặt](/public/epsilon/so-03/figures/fig3-5.svg)

*Hình 3.5: Một đồ thị phẳng, 12 đỉnh, 15 cạnh, 5 mặt.*

Trước hết, ta chứng minh rằng tồn tại cách định hướng các cạnh của $$G$$ sao cho điều sau đây đúng: khi ta đi theo chiều kim đồng hồ vòng quanh một mặt hữu hạn bất kỳ, thì tổng số mũi tên xuôi chiều ta gặp là số lẻ. Tạm gọi tính chất này là *tính chất lẻ địa phương* của các mặt. Lưu ý rằng, do ta đang làm việc với một cách vẽ $$G$$ cụ thể trên mặt phẳng, ta có thể dùng “thuận chiều kim đồng hồ” mà không ngượng mồm. Với một đồ thị chưa được vẽ trên mặt phẳng, khái niệm “thuận chiều kim đồng hồ” không có định nghĩa rõ ràng.

Ta chứng minh khẳng định này bằng quy nạp. Nếu $$G$$ là cây thì tất nhiên điều này đúng vì không có mặt hữu hạn nào. Nếu $$G$$ không phải là cây. Gọi $$e$$ là một cạnh nằm ở biên giới giữa một mặt vô hạn và một mặt hữu hạn (ví dụ cạnh $$e$$ trong Hình 3.5). Theo quy nạp thì ta có thể định hướng tất cả các cạnh của $$G - e$$ cho thoả tính chất “lẻ địa phương” ở trên. Bây giờ, ta ráp cạnh $$e$$ vào lại và định hướng $$e$$ sao cho mặt hữu hạn chứa $$e$$ cũng lẻ địa phương.

Kế đến, ta chứng minh rằng một định hướng lẻ địa phương là định hướng Pfaff. Theo Bổ Đề 4.3, ta chỉ cần chứng minh rằng mọi chu trình tốt của $$\vec{G}$$ đều được định hướng lẻ. Gọi $$C$$ là một chu trình như thế. Giả sử $$C$$ phủ $$f$$ mặt hữu hạn bên trong nó. Gọi $$w_C$$ là số cạnh thuận chiều kim đồng hồ vòng theo $$C$$. Với mỗi mặt hữu hạn $$F_i$$, $$i \in [f]$$, bên trong $$C$$, gọi $$w_i$$ là số cạnh thuận chiều kim đồng hồ trên mặt đó. Thì ta có $$w_i$$ là lẻ với mọi $$i \in [f]$$; do đó $$\sum_{i=1}^f w_i \equiv f \pmod{2}$$. Trong cái tổng $$\sum_i w_i$$ thì mỗi cạnh *bên trong* $$C$$ được đếm đúng một lần, vì nó thuận chiều với một mặt kề nó thì sẽ ngược chiều với mặt bên kia. Do đó, nếu ta gọi $$e_C$$ là tổng số cạnh trên chu trình $$C$$, và $$e_I$$ là tổng số cạnh bên trong $$C$$, thì ta có

$$\sum_{i=1}^f w_i \equiv w_C + e_I \equiv w_C + (e_I + e_C) \pmod{2}.$$

(Nhớ là $$C$$ là chu trình tốt, nên nó là chu trình chẵn.) Gọi $$v$$ là tổng số đỉnh nằm trên $$C$$ hoặc nằm trong $$C$$, thì $$v$$ là số chẵn vì $$G - C$$ có một bắt cặp hoàn hảo; nghĩa là các đỉnh bên trong $$C$$ có thể bắt cặp hoàn hảo với nhau. Theo công thức Euler thì $$v - (e_C + e_I) + (f + 1) = 2$$. (Vì ta phải đếm cả mặt vô hạn trong công thức Euler.) Do đó

$$w_C \equiv \sum_{i=1}^f w_i - (e_I + e_C) \equiv f - (e_I + e_C) \equiv v - 1 \equiv 1 \pmod{2}. \qquad \square$$

Công thức sau đây là một trong các công thức trong toán Tổ hợp đếm mà một số nguyên (mình cần đếm) lại biểu diễn thành hàm của các số vô tỉ. Công thức Fibonacci là một ví dụ khác. Nhưng công thức “ngầu” nhất có lẽ là công thức của Ramanujan đếm tổng số phân hoạch của một số nguyên – nó bao gồm tích phân Cauchy trên miền số phức.

**Định lý 4.5.** *Gọi $$G$$ là một đồ thị lưới $$m \times n$$ với $$mn$$ là số chẵn. Thì, tổng số cách bắt cặp hoàn hảo của $$G$$ là*

$$2^{\frac{mn}{2}} \prod_{k=1}^m \prod_{\ell=1}^n \left( \cos^2\left(\frac{\pi k}{m+1}\right) + \cos^2\left(\frac{\pi \ell}{n+1}\right) \right)^{\frac{1}{4}}.$$

*Chứng minh.* Không mất tính tổng quát, ta giả sử $$n$$ chẵn. Định hướng như trong Hình 3.6 thoả mãn tính chất là các mặt hữu hạn đều được định hướng lẻ. Do đó, đây cũng là định hướng Pfaff của đồ thị lưới. Ta sẽ đánh số các đỉnh như trong hình; mỗi hàng có $$n = 8$$ đỉnh và mỗi cột có $$m = 5$$ đỉnh.

![Hình 3.6: Định hướng Pfaff của đồ thị lưới 5x8](/public/epsilon/so-03/figures/fig3-6.svg)

*Hình 3.6: Định hướng Pfaff của đồ thị lưới $$5 \times 8$$.*

Ma trận kề của định hướng này có thể viết dưới dạng sau đây.

$$A = \begin{bmatrix}
X & I_n & & & & \\
-I_n & -X & I_n & & & \\
& -I_n & X & I_n & & \\
& & -I_n & -X & I_n & \\
& & & & \ddots & I_n \\
& & & & -I_n & (-1)^{m-1}X
\end{bmatrix}$$

trong đó, $$X$$ là ma trận $$n \times n$$ có dạng:

$$X = \begin{bmatrix}
0 & 1 & & & & \\
-1 & 0 & 1 & & & \\
& -1 & 0 & 1 & & \\
& & -1 & 0 & 1 & \\
& & & & \ddots & 1 \\
& & & & -1 & 0
\end{bmatrix}$$

Ma trận $$X$$ là ma trận kề của các hàng của đồ thị lưới. Hàng thứ nhất các mũi tên trỏ từ nhỏ đến lớn, ta có $$X$$. Hàng thứ hai có các mũi tên trỏ ngược lại, ta có $$-X$$, và luân phiên như vậy. Ma trận $$I$$ là ma trận đơn vị, chỉ ra sự kề nhau của các đỉnh của các hàng cạnh nhau trên ma trận lưới.

Chúng ta cần tính $$\det(A)$$. Để đơn giản hoá bài toán, ta viết lại $$A$$ một chút. Nếu ta nhân một hàng nào đó của $$A$$ với $$-1$$ hoặc một cột nào đó với $$-1$$ thì ta chỉ thay đổi dấu của $$\det(A)$$ chứ không thay đổi trị tuyệt đối. Ta tìm cách nhân để cho ma trận $$A$$ đối xứng. Các ma trận đối xứng thì dễ tìm trị đặc trưng. Và định thức thì bằng tích của các trị đặc trưng.

Để biến $$A$$ thành ma trận đối xứng, ta đổi dấu khối $$n$$ cột thứ nhất của $$A$$, rồi đổi dấu khối $$n$$ hàng thứ ba và thứ tư, rồi đổi dấu khối $$n$$ cột thứ tư và thứ năm, rồi đổi dấu khối hàng thứ 7 và thứ 8, vân vân. Ta sẽ đạt được ma trận

$$M = \begin{bmatrix}
-X & I_n & & & & \\
I_n & -X & I_n & & & \\
& I_n & -X & I_n & & \\
& & I_n & -X & I_n & \\
& & & & \ddots & I_n \\
& & & & I_n & -X
\end{bmatrix}$$

Định nghĩa $$Y$$ là ma trận $$m \times m$$

$$Y = \begin{bmatrix}
0 & 1 & & & & \\
1 & 0 & 1 & & & \\
& 1 & 0 & 1 & & \\
& & 1 & 0 & 1 & \\
& & & & \ddots & 1 \\
& & & & 1 & 0
\end{bmatrix}$$

Thì dễ thấy

$$M = -I_m \otimes X + Y \otimes I_n,$$

trong đó $$\otimes$$ là tích Kronecker của hai ma trận. Ma trận $$M$$ còn được gọi là tổng Kronecker của hai ma trận $$-X$$ và $$Y$$. Nhờ Bài tập 4.6, tác vụ kế tiếp của ta là đi tìm bộ trị đặc trưng của $$X$$ và $$Y$$.

Cả $$X$$ và $$Y$$ đều là các ma trận Toeplitz có ba đường chéo. Theo Bài tập 4.7 thì $$Y$$ có bộ trị đặc trưng là $$2 \cos\frac{k\pi}{m+1}$$, $$k \in [m]$$, và $$X$$ có bộ trị đặc trưng là $$2i \cos\frac{\ell\pi}{n+1}$$, $$\ell \in [n]$$. Như vậy, với mỗi $$k \in [m]$$ và $$\ell \in [n]$$ ta có một trị đặc trưng cho $$M$$ là $$2\left(\cos\frac{k\pi}{m+1} - i \cos\frac{\ell\pi}{n+1}\right)$$. Do $$\cos\frac{\ell\pi}{n+1} = -\cos\frac{(n+1-\ell)\pi}{n+1}$$, khi nhân tất cả các trị đặc trưng này với nhau ta được

$$2^{mn} \prod_{k=1}^m \prod_{\ell=1}^n \left(\cos^2\frac{k\pi}{m+1} + \cos^2\frac{\ell\pi}{n+1}\right)^{1/2}. \qquad \square$$

**Bài tập 4.6.** *Gọi $$A$$ là ma trận $$n \times n$$, $$B$$ là ma trận $$m \times m$$, $$\alpha$$ là một trị đặc trưng của $$A$$, và $$\beta$$ là một trị đặc trưng của $$B$$. Chứng minh rằng $$\alpha + \beta$$ là một trị đặc trưng của tổng Kronecker*

$$A \oplus B := I_m \otimes A + B \otimes I_n.$$

*Bội của trị đặc trưng $$(\alpha + \beta)$$ là gì?*

**Bài tập 4.7.** *Chứng minh một kết quả cơ bản của đại số tuyến tính, được dùng rất phổ biến trong các phương trình vi phân và phương trình sai phân. Ma trận $$n \times n$$*

$$Z = \begin{bmatrix}
a & c & & & & \\
b & a & c & & & \\
& b & a & c & & \\
& & b & a & c & \\
& & & & \ddots & c \\
& & & & b & a
\end{bmatrix}$$

*có bộ trị đặc trưng là $$a + 2\sqrt{bc} \cos\frac{k\pi}{n+1}$$, $$1 \le k \le n$$. Gợi ý: giả sử $$v = (v_1, \dots, v_n)$$ là một vector đặc trưng với trị đặc trưng $$\lambda$$. Từ phương trình $$Zv = \lambda v$$, ta có phương trình sai phân*

$$b v_{k-1} + a v_k + c v_{k+1} = \lambda v_k, \quad \text{với } k \in [n],$$

*trong đó các điều kiện biên là $$v_0 = 0, v_{n+1} = 0$$. Từ đó tìm được $$n$$ nghiệm $$\lambda$$. Hỏi: các vectors đặc trưng là gì? Có phụ thuộc vào $$a, b, c$$ không?*

---

## 5. Chú thích

Nhiều bài báo và sách chú giải các chứng minh khác nhau của giả thiết van der Waerden [39, 19, 36, 37, 38]. Các chứng minh này đều khá ngắn gọn và dễ hiểu.

Có hai chứng minh khác của định lý Brègman, đều dựa trên chứng minh của Schrijver. Một chứng minh dùng phương pháp xác suất trong sách của Alon và Spencer [2]. Chứng minh kia dùng entropy có điều kiện của Radhakrishnan [25]. Tuy nhiên các chứng minh này không tự nhiên như chứng minh của Schrijver.

Quyển của Arora và Barak [3] là tham khảo hiện đại về độ phức tạp tính toán. Đọc thêm Mark Jerrum [13] để biết thêm về $$\#\mathrm{P}$$ và các cách xấp xỉ các vấn đề $$\#\mathrm{P}$$-khó.

Quyển sách của Lovász và Plummer [20] vẫn là một trong những tham khảo tốt nhất về định thức Pfaff trong toán Tổ hợp.

William McCuaig [21] liệt kê khoảng 40 câu hỏi tương đương với câu hỏi của Pólya.

Quyển *“Chứng minh và khẳng định”* của David M. Bressoud [5] là một quyển sách tuyệt hảo về một bài toán nổi tiếng trong tổ hợp đếm. Trong đó có mô tả vai trò của định thức Pfaff trong một chứng minh một giả định gọi là giả định ma trận đảo dấu[^31].

Kasteleyn cũng là chữ K trong bất đẳng thức FKG có rất nhiều ứng dụng trong toán Tổ hợp mà chúng ta sẽ tìm dịp viếng thăm.

Như đã viết, chúng ta biết cách kiểm tra trong thời gian đa thức xem một đồ thị hai phần có định hướng Pfaff hay không. Nhưng bài toán này vẫn là bài toán mở cho đồ thị tổng quát: chúng ta không biết vấn đề này nằm trong $$\mathrm{P}$$ hay nó là $$\mathrm{NP}$$-khó.

Định thức Pfaff đóng vai trò quan trọng trong Holographic algorithms [34, 6], và trong các mô hình đồ thị xác suất phẳng trong học máy [10].

---

## Tài liệu tham khảo

1. ALEXANDROFF, A. *Über die Oberflächenfunktion eines konvexen Körpers*. (Bemerkung zur Arbeit “Zur Theorie der gemischten Volumina von konvexen Körpern”). Rec. Math. N.S. [Mat. Sbornik] **6**(48) (1939), 167–174.
2. ALON, N., AND SPENCER, J. H. *The probabilistic method*, second ed. Wiley-Interscience Series in Discrete Mathematics and Optimization. Wiley-Interscience [John Wiley & Sons], New York, 2000. With an appendix on the life and work of Paul Erdős.
3. ARORA, S., AND BARAK, B. *Computational complexity*. Cambridge University Press, Cambridge, 2009. A modern approach.
4. BRÈGMAN, L. M. *Certain properties of nonnegative matrices and their permanents*. Dokl. Akad. Nauk SSSR **211** (1973), 27–30.
5. BRESSOUD, D. M. *Proofs and confirmations*. MAA Spectrum. Mathematical Association of America, Washington, DC; Cambridge University Press, Cambridge, 1999. The story of the alternating sign matrix conjecture.
6. CAI, J., AND LU, P. *Holographic algorithms: From art to science*. J. Comput. Syst. Sci. **77**, 1 (2011), 41–61.
7. EDMONDS, J. *Paths, trees, and flowers*. Canad. J. Math. **17** (1965), 449–467.
8. EGORYCHEV, G. P. *The solution of van der Waerden's problem for permanents*. Adv. in Math. **42**, 3 (1981), 299–305.
9. FALIKMAN, D. I. *Proof of the van der Waerden conjecture on the permanent of a doubly stochastic matrix*. Mat. Zametki **29**, 6 (1981), 931–938, 957.
10. GLOBERSON, A., AND JAAKKOLA, T. *Approximate inference using planar graph decomposition*. In Advances in Neural Information Processing Systems 19, Proceedings of the Twentieth Annual Conference on Neural Information Processing Systems, Vancouver, British Columbia, Canada, December 4–7, 2006 (2006), B. Schölkopf, J. C. Platt, and T. Hoffman, Eds., MIT Press, pp. 473–480.
11. GURVITS, L. *Hyperbolic polynomials approach to Van der Waerden/Schrijver-Valiant like conjectures: sharper bounds, simpler proofs and algorithmic applications*. In STOC'06: Proceedings of the 38th Annual ACM Symposium on Theory of Computing. ACM, New York, 2006, pp. 417–426.
12. HOPCROFT, J. E., AND KARP, R. M. *An $$n^{5/2}$$ algorithm for maximum matchings in bipartite graphs*. SIAM J. Comput. **2** (1973), 225–231.
13. JERRUM, M. *Counting, sampling and integrating: algorithms and complexity*. Lectures in Mathematics ETH Zürich. Birkhäuser Verlag, Basel, 2003.
14. KASTELEYN, P. W. *The statistics of dimers on a lattice: I. The number of dimer arrangements on a quadratic lattice*. Physica **27** (Dec. 1961), 1209–1225.
15. KASTELEYN, P. W. *Dimer statistics and phase transitions*. J. Mathematical Phys. **4** (1963), 287–293.
16. KENYON, C., RANDALL, D., AND SINCLAIR, A. *Approximating the number of monomer-dimer coverings of a lattice*. J. Statist. Phys. **83**, 3–4 (1996), 637–659.
17. KENYON, R. *An introduction to the dimer model*. In School and Conference on Probability Theory, ICTP Lect. Notes, XVII. Abdus Salam Int. Cent. Theoret. Phys., Trieste, 2004, pp. 267–304 (electronic).
18. KENYON, R. *The dimer model*. In Exact methods in low-dimensional statistical physics and quantum computing. Oxford Univ. Press, Oxford, 2010, pp. 341–361.
19. KNUTH, D. E. *A permanent inequality*. Amer. Math. Monthly **88**, 10 (1981), 731–740, 798.
20. LOVÁSZ, L., AND PLUMMER, M. D. *Matching theory*. North-Holland Publishing Co., Amsterdam, 1986. Annals of Discrete Mathematics, 29.
21. MCCUAIG, W. *Pólya's permanent problem*. Electron. J. Combin. **11**, 1 (2004), Research Paper 79, 83 pp. (electronic).
22. MINC, H. *Upper bounds for permanents of $$(0, 1)$$-matrices*. Bull. Amer. Math. Soc. **69** (1963), 789–791.
23. MINC, H. *Permanents*, vol. 6 of Encyclopedia of Mathematics and its Applications. Addison-Wesley Publishing Co., Reading, Mass., 1978. With a foreword by Marvin Marcus.
24. PÓLYA, G. *Aufgabe 424*. Arch. Math. Phys. **20** (1913), 271.
25. RADHAKRISHNAN, J. *Entropy and counting*. Computational Mathematics, Modelling and Algorithms (2003).
26. ROBERTSON, N., SEYMOUR, P. D., AND THOMAS, R. *Permanents, Pfaffian orientations, and even directed circuits*. Ann. of Math. (2) **150**, 3 (1999), 929–975.
27. SAMUELSON, P. A. *Foundations of Economic Analysis*, first edition ed. Harvard University Press Cambridge, Mass.; London, England, 1947.
28. SCHRIJVER, A. *A short proof of Minc's conjecture*. J. Combinatorial Theory Ser. A **25**, 1 (1978), 80–83.
29. SEYMOUR, P., AND THOMASSEN, C. *Characterization of even directed graphs*. J. Combin. Theory Ser. B **42**, 1 (1987), 36–45.
30. STEMBRIDGE, J. R. *Nonintersecting paths, Pfaffians, and plane partitions*. Adv. Math. **83**, 1 (1990), 96–131.
31. SZEGŐ, G. *Lösung zu 424*. Arch. Math. Phys. **21** (1913), 291–292.
32. TEMPERLEY, H. N. V., AND FISHER, M. *Dimer problem in statistical mechanics—an exact result*. Philosophical Magazine **6** (Aug. 1961), 1061–1063.
33. VALIANT, L. G. *The complexity of computing the permanent*. Theoret. Comput. Sci. **8**, 2 (1979), 189–201.
34. VALIANT, L. G. *Holographic algorithms*. SIAM J. Comput. **37**, 5 (2008), 1565–1594.
35. VAN DER WAERDEN, B. B. *Aufgabe 45*. Jahresber. Dtsch. Math.-Ver **35** (1926), 117.
36. VAN LINT, J. H. *Notes on Egoritsjev's proof of the van der Waerden conjecture*. Linear Algebra Appl. **39** (1981), 1–8.
37. VAN LINT, J. H. *The van der Waerden conjecture: two proofs in one year*. Math. Intelligencer **4**, 2 (1982), 72–77.
38. VAN LINT, J. H. *The van der Waerden conjecture*. In Combinatorics '81 (Rome, 1981), vol. 18 of Ann. Discrete Math. North-Holland, Amsterdam-New York, 1983, pp. 575–580.
39. VAN LINT, J. H., AND WILSON, R. M. *A course in combinatorics*, second ed. Cambridge University Press, Cambridge, 2001.
40. VAZIRANI, V. V., AND YANNAKAKIS, M. *Pfaffian orientations, 0-1 permanents, and even cycles in directed graphs*. Discrete Appl. Math. **25**, 1–2 (1989), 179–190. Combinatorics and complexity (Chicago, IL, 1987).

---

[^1]: Permanent. Sau thảo luận với các anh Phạm Hi Đức và Phùng Hồ Hải, tôi quyết định chọn từ vĩnh thức để dịch permanent.
[^2]: Perfect matching. Còn được gọi là cặp ghép hoàn hảo (ban Biên tập).
[^3]: Bipartite graph.
[^4]: Doubly stochastic matrix. Một ma trận vuông gọi là “ngẫu nhiên kép” nếu nó không âm, và tổng mỗi hàng và mỗi cột đều bằng 1.
[^5]: Van der Waerden conjecture.
[^6]: Common system of representatives.
[^7]: Coset.
[^8]: Normalize.
[^9]: Đây cũng chính là Brègman của phân kỳ Brègman (Bregman divergence) trong xác suất thống kê.
[^10]: Decision problem.
[^11]: Maximum matching. Còn được gọi là cặp ghép cực đại (ban Biên tập).
[^12]: Blossom algorithm.
[^13]: Reliability.
[^14]: Inversion. Còn được dịch là cặp trật tự ngược (ban Biên tập).
[^15]: Adjacent transposition.
[^16]: Bubble sort. Còn được gọi là sắp xếp nổi bọt (ban Biên tập).
[^17]: Conjugate permutations.
[^18]: Pólya thì không cần phải giới thiệu. Bản thân Szegő cũng là một nhà Toán học lớn người Hungary, đã từng kèm thêm cho John von Neumann.
[^19]: Sign nonsingular.
[^20]: Support.
[^21]: Augmenting path algorithm. Còn được gọi là Thuật toán tìm đường tăng (luồng) (ban Biên tập).
[^22]: Loop.
[^23]: Cycle cover.
[^24]: Crossing.
[^25]: Anti-symmetric, cũng gọi là skew-symmetric.
[^26]: Proofs and confirmations.
[^27]: Adjacency matrix.
[^28]: Planar graph.
[^29]: Embedding of $$G$$.
[^30]: Face.
[^31]: Alternating sign matrix conjecture.
