---
layout: epsilon_article
issue_slug: "so-04"
slug: "04-mo-hinh-hoa-bai-toan-sap-lich-dang-flowshop-bang-dai-so-maxplus"
section: "Toán học ứng dụng"
title: "Mô hình hóa bài toán sắp lịch dạng flowshop bằng đại số MaxPlus"
author: "Võ Nhật Vinh"
pages: "47–62"
year: 2015
lang: vi
permalink: /epsilon/so-04/mo-hinh-hoa-bai-toan-sap-lich-dang-flowshop-bang-dai-so-maxplus/
---

MÔ HÌNH HÓA BÀI TOÁN SẮP LỊCH DẠNG
FLOWSHOP BẰNG ĐẠI SỐ MAXPLUS
Võ Nhật Vinh
(Đại học François-Rabelais, Tours, Pháp)

Chuyện kể rằng ở một vương quốc nọ, nhà vua có rất nhiều cung tần mỹ nữ và họ đều để tóc
dài. Để chăm sóc cho mái tóc dài của các người đẹp, nhà vua ra lệnh cho một xưởng sản xuất
dầu gội tin cậy sản xuất các loại sản phẩm khác nhau để đáp ứng nhu cầu của các mỹ nữ này.
Hiện tại, nhu cầu của các người đẹp là bốn loại dầu gội mang hương bưởi, hương sen, hương
lài và hương chanh. Trong xưởng sản xuất, ba giai đoạn cần được lưu ý theo thứ tự là tách mùi
hương, pha trộn mùi và đóng chai. Mỗi loại dầu gội có thời gian đặc trưng để tách mùi hương,
để pha trộn mùi và để đóng chai khác nhau. Có thời điểm, xưởng sản xuất quan tâm đến thứ
tự các loại dầu gội cần được sản xuất để có thể hoàn thành tất cả các đơn hàng của các người
đẹp trong thời gian sớm nhất. Có thời điểm, xưởng sản xuất cân nhắc thứ tự các loại dầu gội để
tổng thời gian chờ đợi của các quý bà là ít nhất. Cũng có lúc, xưởng sản xuất phải lưu ý đến vai
trò khác nhau của các nhóm người đẹp. Vì vậy, xưởng sản xuất phải suy nghĩ tìm lời giải tối ưu
cho từng trường hợp.
Trong bài toán miêu tả phía trên, ta có bốn công việc cần hoàn thành (sản xuất bốn loại dầu
gội) trên một dây chuyền gồm ba máy (ba bước sản xuất). Nhiệm vụ của xưởng sản xuất là sắp
xếp thứ tự các sản phẩm để thời gian hoàn thành cuối cùng là nhanh nhất, hoăc để tổng thời
gian hoàn thành tất cả sản phẩm là ngắn nhấn. Khi các nhóm người đẹp có vai trò khác nhau
thì các sản phẩm yêu thích của các nhóm sẽ có trọng số khác nhau.

## 1. Giới thiệu chung

Câu hỏi về mối liên hệ giữa các ngành Toán Học, Tin Học và Kinh Doanh đã thúc đẩy tôi nghiên
cứu sâu hơn về lý thuyết sắp lịch (scheduling theory). Thực tế, bài toán sắp lịch được nghiên
cứu trong các khoa Tin Học bởi vì nó cần các kỹ thuật Tin Học cũng như các tài nguyên máy
tính để tìm ra các kết quả số. Tuy vậy, các bài toán sắp lịch lại là những trường hợp cụ thể của
các bài toán tối ưu hóa tổ hợp (Combinatorial Optimisation) mang đầy bản chất Toán Học. Vì
thế mà lý thuyết sắp lịch cũng được nghiên cứu trong các đơn vị nghiên cứu Toán Học. Ngoài
ra, sắp lịch nói riêng và vận trù học (Operations Research) nói chung được giảng dạy và nghiên
cứu trong các trường về kinh doanh tại Anh và Bắc Mỹ. Thực vậy, trong bài viết của mình Shah,
tác giả đã kết luận rằng sắp lịch quan trọng bởi hai lý do chính. Lý do thứ nhất liên quan đến các
rủi ro kinh tế quan trọng (ví dụ sự bồi thường do chậm trễ tiến độ) nếu như một lịch trình tồi tệ
được thực hiện. Lý do thứ hai liên quan đến sự nắm bắt các cơ hội (trong kinh doanh) nếu như
chúng ta có một kỹ thuật sắp lịch hiệu quả. Vì lẽ đó, ta có thể nói rằng sắp lịch có mối quan hệ
mật thiết với lĩnh vực kinh doanh, thương mại. Nói một cách khác, sắp lịch không chỉ đơn thuần
là một ngành khoa học lý thuyết (Toán Học) mà còn là một ngành khoa học ứng dụng (Kinh
Doanh). Trong khuôn khổ bài viết này, chúng ta sẽ quan tâm đến một dạng bài toán cụ thể trong

lý thuyết sắp lịch và có liên quan mật thiết với sản xuất theo dây chuyền: Bài toán sắp lịch dạng
flowshop.
Từ những năm 1950; các bài toán dạng flowshop đã không ngừng tiến triển và thu hút ngày càng
nhiều sự quan tâm của các nhà nghiên cứu bởi cả những lợi ích cũng như độ khó của chúng.
Thực tế, các bài toán dạng flowshop không chỉ đa dạng về các loại điều kiện ràng buộc mà còn
về các mục tiêu tối ưu. Chính sự đa dạng này khiến các bài toán dạng flowshop rất gần với các
bài toán thực tế. Dù vậy, ta quan tâm trong bài viết này một phương pháp tiếp cận có thể áp
dụng được cho một lớp bài toán thay vì từng bài toán riêng lẻ.
Trong luận án của mình, Lenté đã giới thiệu đại số MaxPlus để mô hình hóa một số bài toán
sắp lịch dạng flowshop. Phương pháp tiếp cận này đã được sử dụng để làm xuất hiện các quan
hệ tuyến tính trong các bài toán 2 máy (bài toán cơ bản, bài toán với ràng buộc độ trễ cố định
cùng thời gian chuẩn bị và tháo dỡ, bài toán không có độ trễ) cũng như trong các bài toán m
máy với ràng buộc độ trễ cố định cùng thời gian chuẩn bị và tháo dỡ. Lợi ích của MaxPlus là
đơn giản hóa các ký hiệu để dễ dàng làm nổi bật tính chất của các phép tính. Ngoài ra, MaxPlus
còn cho phép ta biến đổi bài toán dạng flowshop thành bài toán ma trận. Nói một cách khác,
chúng ta có thể thực hiện các phép tính và biến đổi trên ma trận.
Trong bài viết này, chúng ta sẽ mô hình hóa một lớp bài toán sắp lịch bằng cách sử dụng đại
số MaxPlus. Thật ra, chúng ta nhận thấy rằng độ trễ giữa các tác vụ (operations) thường được
xét đến trong các bài toán dạng flowshop. Các độ trễ này có thể được gây nên bởi thời gian sấy
khô, thời gian làm nguội hoặc thời gian bình ổn ... Một cách ẩn ý, chúng cũng có thể liên quan
đến các loại ràng buộc khác như thời gian chuẩn bị hoặc thời điểm nhàn rỗi. Vì vậy, chúng ta hy
vọng có thể mô hình hóa một lớp bài toán dạng flowshop với các điều kiện ràng buộc liên quan
đến độ trễ.
Sau phần giới thiệu chung này, chúng ta sẽ nhắc lại định nghĩa và các quy ước của bài toán dạng
flowshop, ký hiệu và các loại ràng buộc được nghiên cứu đến trong bài viết. Tiếp theo, sơ lược
và các tính chất của đại số MaxPlus sẽ được trình bày. Cuối cùng, với mỗi bài toán cụ thể, ma
trận công việc (job associated matrix) sẽ được thiết lập và từ đó, một bài toán trọng tâm (hàm
chứa nhiều bài toán khác) sẽ được chỉ ra.

## 2. Bài toán dạng flowshop

### 2.1. Định nghĩa và quy ước

Một bài toán dạng flowshop m máy là một bài toán sắp xếp thứ tự cho n-công việc (job)
khi chúng lần lượt được xử lý trên m máy (machine). Mỗi công việc bao gồm m tác vụ
(operation) theo thứ tự định trước và hoàn toàn xác định: Tác vụ j của công việc i được xử lý
bởi máy j trong khoảng thời gian pij . Thứ tự các tác vụ của mỗi công việc là giống nhau. Mọi
công việc được quy ước là luôn ở trạng thái sẵn sàng để được xử lý cho đến khi chúng được xử
lý xong hoàn toàn. Tại mỗi thời điểm bất kỳ, mỗi máy chỉ xử lý một công việc và một công việc
chỉ được xử lý bởi duy nhất một máy. Trong phạm vi bài này, khi được xử lý, mỗi tác vụ sẽ được
xử lý liên tục cho đến khi hoàn tất. Ngoài ra, chúng ta xem xét bài toán với thứ tự các công việc
được xử lý trên mỗi máy là như nhau. Hình dưới đây thể hiện một bài toán dạng flowshop có 2
máy và 3 công việc.


Hình 4.1: Bài toán dạng flowshop 2 máy.

### 2.2. Ký hiệu

Ở đây ta sử dụng loại ký hiệu được đề xuất bởi Graham và các đồng tác giả để mô tả một bài toán sắp lịch: $$\alpha \mid \beta \mid \gamma$$. Trong loại ký hiệu này, $$\alpha$$ thể hiện dạng bài toán, $$\beta$$ thể hiện tập hợp các điều kiện ràng buộc và $$\gamma$$ thể hiện tiêu chí cần tối ưu. Bài viết này đề cập đến các bài toán dạng *flowshop* nên trường $$\alpha$$ chứa ký hiệu $$F_m$$, trong đó $$m$$ thể hiện số lượng máy của hệ thống và trường $$\gamma$$ có thể là bất cứ mục tiêu nào.

Ngoài ra, các ký hiệu dưới đây sẽ được sử dụng trong các phần kế tiếp.

- $$n$$ : Số lượng công việc cần sắp lịch.
- $$\mathcal{J} = \{J_1, J_2, \dots, J_n\}$$ : Tập hợp các công việc cần sắp lịch.
- $$\mathcal{M} = \{M_1, M_2, \dots, M_m\}$$ : Tập hợp các máy để xử lý các công việc (quy ước các máy được sắp theo thứ tự của quy trình sản xuất).
- $$J_i$$ : Công việc $$i$$ ($$i = 1, \dots, n$$) được đánh số ngẫu nhiên (trừ khi có quy ước khác).
- $$M_j$$ : Máy $$j$$ ($$j = 1, \dots, m$$) được đánh số theo thứ tự của quy trình sản xuất.
- $$O_{ij}$$ : Tác vụ $$j$$ của công việc $$J_i$$.
- $$p_{ij}$$ : Thời gian xử lý của tác vụ $$O_{ij}$$.
- $$\delta_j$$ : Thời điểm nhàn rỗi của máy $$M_j$$.
- $$\vec{\delta} = \{\delta_1, \delta_2, \dots, \delta_m\}$$ : Véc-tơ các thời điểm nhàn rỗi của các máy.
- $$\sigma$$ : Tập hợp có thứ tự các công việc $$(\sigma(1), \sigma(2), \dots, \sigma(n))$$ trong đó $$\sigma(i)$$ là công việc ở vị trí thứ $$i$$ của tập hợp.
- $$C_{ij}(\sigma)$$ : Thời điểm hoàn thành tác vụ $$O_{ij}$$.
- $$C_i(\sigma)$$ : Thời điểm hoàn thành công việc $$J_i$$ trên máy $$M_m$$.
- $$C_{\sigma(i)}$$ : Thời điểm hoàn thành công việc thứ $$i$$ của tập có thứ tự $$\sigma$$ (trên máy cuối cùng). Vì vậy, $$C_{\sigma(n)}$$ hay $$C(\sigma)$$ hay $$C_{\max}(\sigma)$$ còn được gọi là *makespan*.
- $$\vec{C}_i = \{C_{i1}, C_{i2}, \dots, C_{im}\}$$ : Véc-tơ các thời điểm hoàn thành của công việc $$J_i$$ trên các máy.
- $$S_{ij}$$ : Thời gian chuẩn bị cần thiết trước khi xử lý tác vụ $$O_{ij}$$.
- $$R_{ij}$$ : Thời gian tháo dỡ cần thiết sau khi xử lý tác vụ $$O_{ij}$$.
- $$\alpha_{ij}$$ : Độ trễ tối thiểu giữa hai tác vụ liên tiếp $$O_{i(j-1)}$$ và $$O_{ij}$$.
- $$\beta_{ij}$$ : Độ trễ tối đa giữa hai tác vụ liên tiếp $$O_{i(j-1)}$$ và $$O_{ij}$$.
- $$D_{ij}(\sigma)$$ : Thời điểm giải phóng máy $$M_j$$ khỏi công việc $$J_i$$.
- $$D_i$$ : Thời điểm giải phóng máy $$M_m$$ khỏi công việc $$J_i$$.
- $$D_{\sigma(i)}$$ : Thời điểm giải phóng máy $$M_m$$ khỏi công việc thứ $$i$$ của tập có thứ tự $$\sigma$$.
- $$\vec{D}_i = \{D_{i1}, D_{i2}, \dots, D_{im}\}$$ : Véc-tơ các thời điểm giải phóng các máy khỏi công việc $$J_i$$.

### 2.3. Các loại ràng buộc

Những phần trình bày dưới đây sẽ giới hạn những loại ràng buộc như sau:

- $$\mathrm{perm}$$ được sử dụng trong bài toán dạng *flowshop* và thể hiện thứ tự (một hoán vị) các công việc giống nhau trên tất cả các máy.
- $$\mathrm{no-wait}$$ xác định rằng không có bất kỳ độ trễ nào giữa thời điểm kết thúc và thời điểm bắt đầu của hai tác vụ liên tiếp nhau của cùng một công việc.
- $$\min\text{-delay}$$ ($$\max\text{-delay}$$ hay $$\min-\max/\text{delay}$$): xác định rằng có một độ trễ tối thiểu (tối đa hay cả tối thiểu lẫn tối đa) giữa thời điểm kết thúc và thời điểm bắt đầu của hai tác vụ liên tiếp nhau của cùng một công việc.
- $$S_{nsd}$$ thể hiện rằng mỗi một tác vụ cần có một khoảng thời gian chuẩn bị trước khi được xử lý và hoàn toàn không bị chi phối bởi thứ tự của công việc.
- $$R_{nsd}$$ thể hiện rằng mỗi một tác vụ cần có một khoảng thời gian tháo dỡ sau khi được xử lý xong và hoàn toàn không bị chi phối bởi thứ tự của công việc.

## 3. Đại số MaxPlus

### 3.1. Tổng quát

Phần này sẽ giới thiệu sơ lược về đại số MaxPlus, chi tiết có thể được tham khảo trong các tài liệu Gaubert 1992 và Gunawardena 1998. Đại số MaxPlus được xây dựng dựa trên tập hợp $$E = \mathbb{R} \cup \{-\infty\}$$ được trang bị hai luật trong ký hiệu là $$\oplus$$ và $$\otimes$$. Trong đại số này, toán tử cộng $$\oplus$$ biểu diễn phép so sánh lớn nhất và toán tử nhân $$\otimes$$ biểu diễn phép cộng thông thường. Toán tử $$\oplus$$ có tính lũy đẳng, giao hoán, kết hợp và có phần tử trung hòa ký hiệu là $$\mathbf{0}$$ (tương ứng với $$-\infty$$). Toán tử $$\otimes$$ có tính kết hợp, phân phối đối toán tử $$\oplus$$, có phần tử trung hòa ký hiệu là $$\mathbf{1}$$ (tương ứng với $$0$$) và nhận $$\mathbf{0}$$ làm phần tử hấp thu.

**Bổ đề 3.1.** *Với mọi $$a \in \mathbb{R}_{\max}$$ và $$a \ne \mathbf{0}$$, tồn tại nghịch đảo của phần tử $$a$$ được ký hiệu là $$a^{-1}$$ hoặc $$\frac{\mathbf{1}}{a}$$ sao cho: $$a \otimes a^{-1} = a^{-1} \otimes a = \mathbf{1}$$ (ta có thể lưu ý rằng với ký hiệu thông thường, phần tử nghịch đảo này chính là phần tử đối của $$a$$).*

Tồn tại một mối liên hệ giữa toán tử quan hệ thứ tự của các số thực với toán tử $$\oplus$$: Với mọi $$a, b \in \mathbb{R}_{\max}$$, $$a \ge b \Leftrightarrow a \oplus b = a$$. Chúng ta cũng có thể viết trong bài này theo cách: $$a \otimes b = a \cdot b = ab$$.

### 3.2. Phép tính ma trận

Trong đại số MaxPlus, ta có thể định nghĩa tổng và tích của các ma trận.

**Định nghĩa 1.** Cho $$A$$ là một ma trận kích cỡ $$m \times n$$, cho $$B$$ là một ma trận kích cỡ $$m \times n$$, ký hiệu $$[.]_{\ell, c}$$ là phần tử trên dòng thứ $$\ell$$ và cột thứ $$c$$. Ta định nghĩa $$A \oplus B$$ bằng:

$$[A \oplus B]_{\ell, c} = [A]_{\ell, c} \oplus [B]_{\ell, c} \quad (1 \le \ell \le m, \; 1 \le c \le n).$$

Dưới đây là một ví dụ về tính tổng của hai ma trận:

$$\begin{pmatrix} 2 & 3 \\ 4 & 5 \end{pmatrix} \oplus \begin{pmatrix} 2 & 6 \\ 2 & 3 \end{pmatrix} = \begin{pmatrix} 2 \oplus 2 & 3 \oplus 6 \\ 4 \oplus 2 & 5 \oplus 3 \end{pmatrix} = \begin{pmatrix} 2 & 6 \\ 4 & 5 \end{pmatrix}.$$

**Định nghĩa 2.** Cho $$A$$ là một ma trận kích thước $$m \times p$$, cho $$B$$ là một ma trận kích thước $$p \times n$$, ký hiệu $$[.]_{\ell, c}$$ là phần tử trên dòng $$\ell$$ và cột $$c$$. Ta định nghĩa $$A \otimes B$$ bằng:

$$[A \otimes B]_{\ell, c} = \bigoplus_{k=1}^{p} [A]_{\ell, k} \otimes [B]_{k, c} \quad (1 \le \ell \le m, \; 1 \le c \le n).$$

Tích của hai ma trận được minh họa bằng ví dụ dưới đây:

$$\begin{aligned}
\begin{pmatrix} 2 & 3 \\ 4 & 5 \end{pmatrix} \otimes \begin{pmatrix} 2 & 6 \\ 2 & 3 \end{pmatrix} &= \begin{bmatrix} (2 \otimes 2) \oplus (3 \otimes 2) & (2 \otimes 6) \oplus (3 \otimes 3) \\ (4 \otimes 2) \oplus (5 \otimes 2) & (4 \otimes 6) \oplus (5 \otimes 3) \end{bmatrix} \\
&= \begin{pmatrix} 4 \oplus 5 & 8 \oplus 6 \\ 6 \oplus 7 & 10 \oplus 8 \end{pmatrix} = \begin{pmatrix} 5 & 8 \\ 7 & 10 \end{pmatrix}.
\end{aligned}$$

Theo định nghĩa 2, hai bổ đề dưới đây được phát biểu như sau:

**Bổ đề 3.2.** *Với mọi $$j \in \{1, \dots, n\}$$, thì*

$$[A \otimes B]_{1j} \ge [A]_{11} \otimes [B]_{1j}.$$

Theo như ví dụ bên trên, ta kết luận rằng:

$$\begin{aligned}
[A \otimes B]_{11} &= 5 \ge 2 \otimes 2 = [A]_{11} \otimes [B]_{11} \; (= 4), \\
[A \otimes B]_{12} &= 8 \ge 2 \otimes 6 = [A]_{11} \otimes [B]_{12} \; (= 8).
\end{aligned}$$

**Bổ đề 3.3.** *Với mọi $$\{\ell, j\} \in \{1, \dots, n\}$$, thì*

$$\begin{aligned}
[A \otimes B]_{1j} &\ge [A]_{1\ell} \otimes [B]_{\ell j}, \\
[A \otimes B]_{\ell j} &\ge [A]_{\ell\ell} \otimes [B]_{\ell j}.
\end{aligned}$$

Vẫn theo ví dụ phía trên, ta có:

$$\begin{aligned}
[A \otimes B]_{11} &= 5 \ge 3 \otimes 2 = [A]_{12} \otimes [B]_{21} \; (= 5), \\
[A \otimes B]_{12} &= 8 \ge 3 \otimes 3 = [A]_{12} \otimes [B]_{22} \; (= 6), \\
[A \otimes B]_{21} &= 7 \ge 4 \otimes 2 = [A]_{21} \otimes [B]_{11} \; (= 6), \\
[A \otimes B]_{21} &= 7 \ge 5 \otimes 2 = [A]_{22} \otimes [B]_{21} \; (= 7), \\
[A \otimes B]_{22} &= 10 \ge 4 \otimes 6 = [A]_{21} \otimes [B]_{12} \; (= 10), \\
[A \otimes B]_{22} &= 10 \ge 5 \otimes 3 = [A]_{22} \otimes [B]_{22} \; (= 8).
\end{aligned}$$

### 3.3. Toán tử ngôi sao

**Định nghĩa 3.** Với mọi $$a \in \mathbb{R}_{\max}$$, toán tử ngôi sao được định nghĩa:

$$a^* = \lim_{q \to \infty} (\mathbf{1} \oplus a \oplus a^2 \oplus \dots \oplus a^q).$$

Đây là một ví dụ về toán tử ngôi sao trong $$\overline{\mathbb{R}}_{\max}$$:

$$2^* = \mathbf{1} \oplus 2 \oplus 4 \oplus 6 \oplus \dots = \infty.$$

**Định nghĩa 4.** Cho $$A$$ là một ma trận kích thước $$m \times m$$, toán tử ngôi sao được định nghĩa như sau:

$$A^* = \lim_{q \to \infty} (\mathbf{1} \oplus A \oplus A^2 \oplus \dots \oplus A^q).$$

**Bổ đề 3.4.** *Với mọi $$a, b \in \mathbb{R}_{\max}$$, $$ba^*$$ là nghiệm nhỏ nhất của bất phương trình $$x \ge b \oplus xa$$ và $$a^* b$$ là nghiệm nhỏ nhất của bất phương trình $$x \ge b \oplus ax$$. Ngoài ra, các nghiệm này làm thỏa mãn dấu đẳng thức, $$ba^*$$ vì vậy cũng là nghiệm nhỏ nhất của phương trình $$x = b \oplus xa$$ và $$a^* b$$ là nghiệm nhỏ nhất của phương trình $$x = b \oplus ax$$.*

*Kết quả này cũng được áp dụng vào các phép tính ma trận ($$X \ge B \oplus AX$$).*

Đối với số thực, ví dụ sau thỏa mãn Bổ đề 3.4:

$$(-2)^* = \mathbf{1} \oplus (-2) \oplus (-4) \oplus (-6) \oplus \dots = \mathbf{1}.$$

Vì vậy, nghiệm nhỏ nhất của phương trình $$x = b \oplus (-2)x$$ là

$$x = (-2)^* b = \mathbf{1} b = b.$$

Đối với các ma trận gồm các thành phần trong $$\overline{\mathbb{R}}_{\max}$$, ta có thể nhận được nghiệm nhỏ nhất của phương trình $$X = B \oplus AX$$:

$$\begin{pmatrix} x_1 \\ x_2 \end{pmatrix} = \begin{pmatrix} 12 \\ 15 \end{pmatrix} \oplus \begin{pmatrix} \mathbf{0} & -2 \\ 2 & \mathbf{0} \end{pmatrix} \begin{pmatrix} x_1 \\ x_2 \end{pmatrix}.$$

Bằng cách viết lại dưới dạng $$\overline{X} = \overline{B} \oplus A\overline{X}$$:

$$\begin{pmatrix} x_{1,1} & x_{1,2} \\ x_{2,1} & x_{2,2} \end{pmatrix} = \begin{pmatrix} 12 & \mathbf{0} \\ 15 & \mathbf{0} \end{pmatrix} \oplus \begin{pmatrix} \mathbf{0} & -2 \\ 2 & \mathbf{0} \end{pmatrix} \begin{pmatrix} 12 & \mathbf{0} \\ 15 & \mathbf{0} \end{pmatrix} \begin{pmatrix} x_{1,1} & x_{1,2} \\ x_{2,1} & x_{2,2} \end{pmatrix},$$

nghiệm nhỏ nhất là $$\overline{X} = A^* \overline{B}$$. Ta có

$$A^2 = \begin{pmatrix} \mathbf{1} & \mathbf{0} \\ \mathbf{0} & \mathbf{1} \end{pmatrix}.$$

Thế nên

$$\overline{X} = \begin{pmatrix} \mathbf{1} & -2 \\ 2 & \mathbf{1} \end{pmatrix} \begin{pmatrix} 12 & \mathbf{0} \\ 15 & \mathbf{0} \end{pmatrix} = \begin{pmatrix} 13 & \mathbf{0} \\ 15 & \mathbf{0} \end{pmatrix},$$

và nghiệm nhỏ nhất của phương trình ban đầu là $$X = \begin{pmatrix} 13 \\ 15 \end{pmatrix}$$.

### 3.4. Ứng dụng của đại số MaxPlus trong bài toán sắp lịch

Đại số MaxPlus được dùng trong các hệ thống điều khiển, nhất là các hệ thống có liên hệ với
mạng Petri nhưng rất hiếm khi được sử dụng trong lý thuyết sắp lịch. Tuy nhiên, chúng ta cũng
có thể tham khảo một vài nghiên cứu có liên quan của Giffler đối với bài toán sắp lịch dự án, của
Hanen và Munier đối với các bài toán máy song song có chu kỳ, của Gaubert và Mairesses, và
của Cohen cùng các đồng tác giả. Cohen đối với bài toán dạng flowshop có chu kỳ, của Gaubert
và của Houssin đối với các bài toán dạng jobshop có chu kỳ.
Trong luận án của mình, Lenté đã chứng minh rằng các bài toán dạng flowshop m máy với
ràng buộc hoán vị .perm/ có thể được mô hình hóa bằng đại số MaxPlus. Cụ thể hơn, mỗi công
việc $$J_i$$ có thể được đặc trưng hoàn toàn bằng một ma trận $$T_i$$ tương ứng. Ma trận $$T_i$$ này hoàn
toàn đặc trưng được các ràng buộc của bài toán. Cũng trong nghiên cứu này, tác giả đã chứng
minh được rằng đại số MaxPlus cho phép ta biểu diễn một tập có thứ tự các công việc dưới dạng
tích của các ma trận.
Trong Bouquard and Lenté, các tác giả cũng sử dụng đại số MaxPlus để mô hình hóa bài toán
dạng flowshop 2 máy với độ trễ tối đa và tối thiểu .F2 j permI min max /delay j Cmax /; sau
đó đã chỉ ra các chặn dưới và chặn trên bằng cách giảm nhẹ các ma trận MaxPlus. Kết quả này
sau đó được mở rộng ra cho trường hợp m máy trong Augusto et al 2006:
Trong Vo and Lenté 2013; đại số này lại một lần nữa cho phép ta chứng minh sự tương đương
giữa hai bài toán: Bài toán với ràng buộc độ trễ (tối đa và tối thiểu) Fm j permI min max /delay j
và bài toán với ràng buộc gồm độ trễ (tối đa và tối thiểu) và thời gian chuẩn bị và tháo dỡ
Fm j permI min

max /delayI Snsd I Rnsd j ;

cũng như làm xuất hiện bài toán trọng tâm. Ngoài ra, trong Voo et al 2014; bằng cách sử dụng
các ma trận MaxPlus, các
P tác giả đã tìm ra được các chặn dưới cho tổng các thời điểm hoàn
thành (Fm j permI ˇ j
Ci / từ các chặn dưới của mỗi thời điểm hoàn thành của từng công
việc. Một kết quảPtương tự cũng đã được tìm ra với tổng trọng số các thời điểm hoàn thành
(Fm j permI ˇ j
wi Ci / nhờ vào đại số MaxPlus trong Vo and Lenté 2014. Những chi tiết về
ứng dụng của đại số MaxPlus trong bài toán dạng flowshop cũng như các kết quả trên đây được
trình bày cụ thể trong Vo and Lenté 2015:


## 4. Mô hình hóa bằng đại số MaxPlus

Phần này sẽ tập trung trình bày việc sử dụng đại số MaxPlus để mô hình hóa bài toán dạng *flowshop*, cụ thể là giới thiệu các ma trận MaxPlus tương ứng với mỗi công việc. Các kết quả chính sẽ được giới thiệu, các phép tính chi tiết có thể được tham khảo trong Vo and Lenté 2015.

### 4.1. Nguyên tắc chung

Các mô hình đã được thực hiện cho đến lúc này (Lenté 2011) đều đưa đến một kết luận: Với mỗi công việc $$J_i$$, tồn tại một ma trận MaxPlus tương ứng $$T_i$$ kích thước $$m \times m$$ được định nghĩa hoàn toàn bởi các dữ liệu của công việc $$J_i$$ và các điều kiện ràng buộc của bài toán. Ma trận này biểu diễn mối quan hệ tuyến tính MaxPlus kết nối các thời điểm nhàn rỗi của các máy trước và sau khi thực thi một công việc. Các kết quả này, đã được chứng minh trong các nghiên cứu cho đến lúc này, được tóm tắt bởi mệnh đề sau đây.

**Mệnh đề 4.1.** *Cho một công việc $$J_i$$, tồn tại một ma trận MaxPlus $$T_i$$ kích thước $$m \times m$$ sao cho*

$$\vec{D}_i = \vec{\delta} \otimes T_i, \qquad (4.1)$$

*trong đó $$\vec{\delta}$$ là véc-tơ các thời điểm nhàn rỗi của các máy trước khi thực thi công việc $$J_i$$ và $$\vec{D}_i$$ là véc-tơ các thời điểm nhàn rỗi của các máy sau khi thực thi.*

Tất cả hệ số của ma trận $$T_i$$ được tính trực tiếp từ công việc $$J_i$$ và các điều kiện ràng buộc của bài toán, và ngược lại, ma trận này hoàn toàn đặc trưng cho công việc $$J_i$$ cũng như các điều kiện ràng buộc của bài toán flowshop.

Các hệ số của ma trận $$T_i$$ được ký hiệu $$t_{\ell c}^i$$.

$$T_i = \begin{pmatrix} t_{11}^i & t_{12}^i & \dots & t_{1m}^i \\ t_{21}^i & t_{22}^i & \dots & t_{2m}^i \\ \dots & \dots & \dots & \dots \\ t_{m1}^i & t_{m2}^i & \dots & t_{mm}^i \end{pmatrix}.$$

Cần lưu ý rằng các thời điểm các máy được giải phóng sau khi thực hiện một công việc không nhất thiết trùng với thời điểm kết thúc các tác vụ. Điều này có thể vì nhiều lý do, ví dụ như thời gian tháo dỡ (xem hình dưới) hoặc các điều kiện ràng buộc về sự tắc nghẽn.

Ngay khi ta thiết lập được các ma trận $$T_i$$, ta cũng có thể định nghĩa các ma trận tương ứng với các tập có thứ tự các công việc.

**Định nghĩa 5** *(Ma trận tương ứng với tập có thứ tự các công việc).* Cho $$\sigma$$ là một tập có thứ tự của $$\nu$$-công việc: Ma trận tương ứng của nó $$T_\sigma$$ được định nghĩa bởi

$$T_\sigma = \bigotimes_{i=1}^{\nu} T_{\sigma(i)}.$$

Giống như các ma trận $$T_i$$, các ma trận $$T_\sigma$$ định nghĩa quan hệ tuyến tính MaxPlus giữa các thời điểm nhàn rỗi của các máy trước và sau khi thực hiện tập có thứ tự các công việc.

**Mệnh đề 4.2.** *Cho $$\vec{D}_\sigma$$ là véc-tơ các thời điểm các máy được giải phóng bởi tập có thứ tự các công việc $$\sigma$$, ta có quan hệ sau:*

$$\vec{D}_\sigma = \vec{\delta} \otimes T_\sigma.$$

![Hình 4.2: Bài toán flowshop với ràng buộc độ trễ, thời gian thiết lập, tháo dỡ](/public/epsilon/so-04/figures/fig04-2.svg)

*Hình 4.2: Bài toán flowshop với ràng buộc độ trễ, thời gian thiết lập, tháo dỡ.*

### 4.2. Ma trận tương ứng với mỗi công việc

#### 4.2.1. Bài toán cơ bản

Ta gọi bài toán cơ bản dạng *flowshop* là một bài toán dạng *flowshop* hoán vị và không có thêm điều kiện ràng buộc khác. Bài toán này được ký hiệu $$F_m \mid \mathrm{perm} \mid \gamma$$ trong đó $$\gamma$$ là một tiêu chí bất kỳ. Mệnh đề sau đã được thiết lập trong Lenté 2001.

**Mệnh đề 4.3.** *Với mọi công việc $$J_i$$, ma trận $$T_i$$ thể hiện mối liên hệ giữa các thời điểm nhàn rỗi và kết thúc sớm nhất của một công việc được định nghĩa bởi:*

$$T_i = \begin{pmatrix} p_{i1} & p_{i1} p_{i2} & \dots & p_{i1} p_{i2} \cdots p_{im} \\ \mathbf{0} & p_{i2} & \dots & p_{i2} p_{i3} \cdots p_{im} \\ \dots & \dots & \dots & \dots \\ \mathbf{0} & \mathbf{0} & \dots & p_{im} \end{pmatrix} \qquad (4.2)$$

*Lời giải.* Với mọi công việc $$J_i$$, các thời điểm kết thúc của $$m$$-tác vụ trên $$m$$-máy được thể hiện bởi các bất phương trình sau:

$$\begin{aligned}
C_{i1} &\ge \delta_1 + p_{i1} && (4.3) \\
C_{i2} &\ge \max\{C_{i1} + p_{i2}, \; \delta_2 + p_{i2}\} && (4.4) \\
C_{ij} &\ge \max\{C_{i(j-1)} + p_{ij}, \; \delta_j + p_{ij}\} \quad (2 < j \le m) && (4.5)
\end{aligned}$$

Bằng ký hiệu MaxPlus ta có

$$\begin{aligned}
C_{i1} &\ge \delta_1 p_{i1} && (4.6) \\
C_{i2} &\ge C_{i1} p_{i2} \oplus \delta_2 p_{i2} && (4.7) \\
C_{ij} &\ge C_{i(j-1)} p_{ij} \oplus \delta_j p_{ij} \quad (2 < j \le m) && (4.8)
\end{aligned}$$

Vì vậy, viết lại hệ bất phương trình trên dưới dạng ma trận, ta có $$\vec{C}_i \ge \vec{\delta} T_i$$ trong đó ma trận $$T_i$$ được định nghĩa trong đẳng thức (4.2). Nghiệm nhỏ nhất của bất phương trình này tương ứng với dấu đẳng thức $$\vec{C}_i = \vec{\delta} T_i$$. Mối quan hệ này thể hiện sự liên hệ giữa các thời điểm nhàn rỗi và kết thúc sớm nhất của công việc $$J_i$$. Chi tiết có thể xem thêm trong Lenté 2001.

Lưu ý là trong trường hợp này, các thời điểm kết thúc của các tác vụ cũng chính là các thời điểm giải phóng các máy khỏi các tác vụ đó. Vì vậy, nghiệm trên có thể được viết lại là $$\vec{D}_i = \vec{\delta} T_i$$. $$\square$$

#### 4.2.2. Bài toán với ràng buộc độ trễ tối thiểu

Với bài toán với ràng buộc độ trễ tối thiểu ($$F_m \mid \mathrm{perm}, \min\text{-delay} \mid \gamma$$ trong đó $$\gamma$$ là một tiêu chí bất kỳ), cùng một cách thức, ta có thể có ma trận tương ứng với công việc $$J_i$$ (Lenté 2001):

$$T_i = \begin{pmatrix} p_{i1} & p_{i1}\alpha_{i2}p_{i2} & \dots & p_{i1}\alpha_{i2}p_{i2}\cdots\alpha_{im}p_{im} \\ \mathbf{0} & p_{i2} & \dots & p_{i2}\alpha_{i3}p_{i3}\cdots\alpha_{im}p_{im} \\ \dots & \dots & \dots & \dots \\ \mathbf{0} & \mathbf{0} & \dots & p_{im} \end{pmatrix} \qquad (4.9)$$

và ta có thể thấy trong trường hợp này thì $$\vec{D}_i = \vec{C}_i = \vec{\delta} T_i$$.

#### 4.2.3. Bài toán với ràng buộc độ trễ tối thiểu và tối đa

Một bài toán dạng *flowshop* với ràng buộc độ trễ là một bài toán dạng *flowshop* với sự có mặt của các độ trễ giữa hai tác vụ liên tiếp nhau của cùng một công việc. Mỗi một độ trễ phải bị chặn bởi một giới hạn dưới (độ trễ tối thiểu) và một giới hạn trên (độ trễ tối đa). Loại bài toán này được ký hiệu $$F_m \mid \mathrm{perm}, \min-\max/\text{delay} \mid \gamma$$ trong đó $$\gamma$$ là một tiêu chí bất kỳ. Mệnh đề dưới đây giới thiệu ma trận tương ứng với mỗi công việc trong dạng bài toán *flowshop* này. Kết quả này đã được trình bày trong Bouquard and Lenté 2006 cho trường hợp $$2$$-máy và trong Augusto et al 2006 cho trường hợp $$3$$-máy. Phần dưới đây sẽ chứng minh kết quả này cho trường hợp tổng quát $$m$$-máy.

**Mệnh đề 4.4.** *Ma trận $$T_i$$ tương ứng với công việc $$J_i$$ được định nghĩa bởi:*

$$[T_i]_{\ell, c} = \begin{cases} p_{i\ell} \displaystyle\bigotimes_{k=\ell+1}^{c} p_{ik} \alpha_{ik} & \text{nếu } \ell < c \\ p_{i\ell} & \text{nếu } \ell = c \\ \dfrac{\mathbf{1}}{\beta_{i\ell}} \displaystyle\bigotimes_{k=c+1}^{\ell-1} \dfrac{\mathbf{1}}{p_{ik} \beta_{ik}} & \text{nếu } c < \ell - 1 \\ \dfrac{\mathbf{1}}{\beta_{i\ell}} & \text{nếu } c = \ell - 1 \end{cases} \qquad (4.10)$$

Trong trường hợp cụ thể $$3$$-máy, ma trận này được biểu diễn như sau:

$$T_i = \begin{pmatrix} p_{i1} & p_{i1}\alpha_{i2}p_{i2} & p_{i1}\alpha_{i2}p_{i2}\alpha_{i3}p_{i3} \\ \dfrac{\mathbf{1}}{\beta_{i2}} & p_{i2} & p_{i2}\alpha_{i3}p_{i3} \\ \dfrac{\mathbf{1}}{\beta_{i2}p_{i2}\beta_{i3}} & \dfrac{\mathbf{1}}{\beta_{i3}} & p_{i3} \end{pmatrix} \qquad (4.11)$$

*Lời giải.* Phần chứng minh được thực hiện theo hai bước: Đầu tiên, ta sẽ thiết lập một công thức ma trận để định nghĩa $$T_i$$ và sau đó, ta sẽ tính toán các hệ số.

*Bước thứ nhất: Công thức tính $$T_i$$.* Các mối liên hệ giữa các thời điểm nhàn rỗi của các máy, các độ trễ, các thời gian xử lý tác vụ và các thời điểm giải phóng các máy được minh họa bằng hình dưới đây. Chúng được thể hiện cụ thể hơn trong các bất phương trình sau.

Lưu ý rằng trong trường hợp này, các thời điểm giải phóng các máy cũng là các thời điểm hoàn thành các tác vụ.

![Hình 4.3: Mối liên hệ giữa các thời điểm giải phóng trên ba máy liên tiếp](/public/epsilon/so-04/figures/fig04-3.svg)

*Hình 4.3: Mối liên hệ giữa các thời điểm giải phóng khỏi các tác vụ trên ba máy liên tiếp.*

$$\begin{aligned}
D_{ik} &\ge D_{i(k-1)}\alpha_{ik} p_{ik} \quad (2 \le k \le m), && (4.12) \\
D_{ik} &\ge D_{i(k+1)} \frac{\mathbf{1}}{p_{i(k+1)}\beta_{i(k+1)}} \quad (1 \le k \le m - 1), && (4.13) \\
D_{ik} &\ge \delta_k p_{ik} \quad (1 \le k \le m). && (4.14)
\end{aligned}$$

Nhắc lại rằng mối quan hệ tuyến tính mà chúng ta đang kỳ vọng sẽ được viết dưới dạng:

$$\vec{D}_i = \vec{\delta} T_i, \qquad (4.15)$$

trong đó $$T_i$$ là ma trận tương ứng với công việc $$J_i$$.

Bằng cách đặt các ma trận $$A_i$$ và $$P_i$$ (trong bản in viết $$B_i$$) như dưới đây, ta có thể thiết lập công thức của $$T_i$$ (xem Mệnh đề 4.5).

**Định nghĩa 6.**

$$\begin{aligned}
a_{ik} &= \alpha_{i(k+1)} p_{i(k+1)} \quad (1 \le k \le m - 1) \\
b_{ik} &= \frac{\mathbf{1}}{\beta_{ik} p_{ik}} \quad (2 \le k \le m)
\end{aligned}$$

$$P_i = \begin{pmatrix} p_{i1} & \mathbf{0} & \dots & \mathbf{0} \\ \mathbf{0} & p_{i2} & \dots & \dots \\ \dots & \dots & \dots & \mathbf{0} \\ \mathbf{0} & \dots & \mathbf{0} & p_{im} \end{pmatrix}, \qquad A_i = \begin{pmatrix} \mathbf{0} & a_{i1} & \mathbf{0} & \dots & \mathbf{0} \\ b_{i2} & \mathbf{0} & a_{i2} & \dots & \dots \\ \mathbf{0} & b_{i3} & \dots & \dots & \mathbf{0} \\ \dots & \dots & \dots & \dots & a_{i(m-1)} \\ \mathbf{0} & \dots & \mathbf{0} & b_{im} & \mathbf{0} \end{pmatrix}.$$

$$\square$$

**Mệnh đề 4.5.** *Ma trận $$T_i$$ tương ứng với công việc $$J_i$$ được định nghĩa bởi:*

$$T_i = P_i A_i^* \qquad (4.16)$$

*trong đó*

$$A_i^* = \lim_{q \to \infty} (\mathbf{1} \oplus A_i \oplus A_i^2 \oplus \dots \oplus A_i^q). \qquad (4.17)$$

*Lời giải (của Mệnh đề 4.5).* Các bất phương trình (4.12), (4.13) và (4.14) được viết lại dưới dạng ma trận như sau:

$$\vec{D}_i \ge \vec{D}_i A_i \oplus \vec{\delta} P_i \qquad (4.18)$$

Sử dụng Bổ đề 3.4, véc-tơ nhỏ nhất $$\vec{D}_i$$ thỏa mãn bất phương trình (4.18) được xác định bởi:

$$\vec{D}_i = \vec{\delta} P_i A_i^* \qquad (4.19)$$

So sánh kết quả này với mối quan hệ tuyến tính được kỳ vọng trong đẳng thức (4.15), ta rút ra được: $$T_i = P_i A_i^*$$, và đây là kết quả chứng minh của Mệnh đề 4.5. $$\square$$

*Giai đoạn 2:* ta sẽ tiếp tục tính các hệ số của ma trận $$A_i^*$$ rồi đến các hệ số của ma trận $$T_i$$. Chi tiết của phần này được trình bày trong [14].

Các hệ số của ma trận $$A_i^*$$ được xác định bởi:

$$[A_i^*]_{\ell, c} = \begin{cases} \displaystyle\bigotimes_{k=\ell}^{c-1} a_{ik} & \text{nếu } \ell < c \\ \mathbf{1} & \text{nếu } \ell = c \\ \displaystyle\bigotimes_{k=c+1}^{\ell} b_{ik} & \text{nếu } c < \ell \end{cases} \qquad (4.20)$$

Từ đó, ta có thể tính được $$T_i$$ nhờ mối liên hệ $$T_i = P_i A_i^*$$ (xem Mệnh đề 4.5):

$$[T_i]_{\ell, c} = \begin{cases} p_{i\ell} \displaystyle\bigotimes_{k=\ell+1}^{c} p_{ik}\alpha_{ik} & \text{nếu } \ell < c \\ p_{i\ell} & \text{nếu } \ell = c \\ \dfrac{\mathbf{1}}{\beta_{i\ell}} \displaystyle\bigotimes_{k=c+1}^{\ell-1} \dfrac{\mathbf{1}}{p_{ik}\beta_{ik}} & \text{nếu } c < \ell - 1 \\ \dfrac{\mathbf{1}}{\beta_{i\ell}} & \text{nếu } c = \ell - 1 \end{cases}$$

Điều này kết thúc phần chứng minh của Mệnh đề 4.4.

#### 4.2.4. Bài toán với ràng buộc độ trễ tối đa và tối thiểu cùng thời gian chuẩn bị và tháo dỡ

Chúng ta trở lại với bài toán ngay phía trên nhưng lần này có xem xét đến cả ràng buộc về thời gian chuẩn bị và tháo dỡ. Hình 4.4 dưới đây minh họa cho các ràng buộc về độ trễ và thời gian chuẩn bị, thời gian tháo dỡ liên quan đến tác vụ thứ $$k$$ của công việc $$J_i$$. Những ràng buộc này được liên kết lại trong phương trình thể hiện bởi các công thức (4.21), (4.22) và (4.23). Chúng sẽ phục vụ cho việc xác định mối quan hệ tuyến tính MaxPlus giữa các thời điểm nhàn rỗi của các máy ($$\delta_k$$) và các thời điểm các máy được giải phóng ($$D_{ik}$$).

![Hình 4.4: Mối liên hệ giữa các thời điểm giải phóng có thời gian thiết lập và tháo dỡ](/public/epsilon/so-04/figures/fig04-4.svg)

*Hình 4.4: Mối liên hệ giữa các thời điểm giải phóng các máy khỏi các tác vụ trên ba máy liên tiếp.*

$$\begin{aligned}
D_{ik} &\ge D_{i(k-1)} \alpha_{ik} p_{ik} \frac{R_{ik}}{R_{i(k-1)}} \quad (2 \le k \le m) && (4.21) \\
D_{ik} &\ge D_{i(k+1)} \frac{\mathbf{1}}{p_{i(k+1)}\beta_{i(k+1)}} \frac{R_{ik}}{R_{i(k+1)}} \quad (1 \le k \le m - 1) && (4.22) \\
D_{ik} &\ge \delta_k S_{ik} p_{ik} R_{ik} \quad (1 \le k \le m) && (4.23)
\end{aligned}$$

Cùng một cách thức như ở bài toán phía trên, ta có Mệnh đề sau.

**Mệnh đề 4.6.** *Ma trận $$T_i$$ tương ứng với công việc $$J_i$$ được xác định như sau:*

$$[T_i]_{\ell, c} = \begin{cases} S_{i\ell} p_{i\ell} R_{ic} \displaystyle\bigotimes_{k=\ell+1}^{c} p_{ik}\alpha_{ik} & \text{nếu } \ell < c \\ S_{i\ell} p_{i\ell} R_{ic} & \text{nếu } \ell = c \\ \dfrac{S_{i\ell} R_{ic}}{\beta_{i\ell}} \displaystyle\bigotimes_{k=c+1}^{\ell-1} \dfrac{\mathbf{1}}{p_{ik}\beta_{ik}} & \text{nếu } c < \ell - 1 \\ \dfrac{S_{i\ell} R_{ic}}{\beta_{i\ell}} & \text{nếu } c = \ell - 1 \end{cases} \qquad (4.24)$$

*Lời giải.* Phần chứng minh này được thực hiện tương tự như trường hợp bài toán chỉ có ràng buộc về độ trễ tối đa và tối thiểu. $$\square$$

### 4.3. Bài toán trọng tâm

Những định nghĩa về các ràng buộc liên quan đến độ trễ mang đến cho chúng ta những sự liên hệ giữa chúng:

- Chỉ có ràng buộc độ trễ tối thiểu: độ trễ tối đa được xem như vô cùng.
- Chỉ có ràng buộc độ trễ tối đa: độ trễ tối thiểu được xem như bị triệt tiêu.
- Chỉ có ràng buộc độ trễ cố định: độ trễ tối thiểu và độ trễ tối đa được ấn định giá trị như nhau.

Nói cách khác, ta có thể quy các bài toán dạng *flowshop* với ràng buộc độ trễ về một bài toán duy nhất với ràng buộc bao gồm cả độ trễ tối thiểu và độ trễ tối đa.

Sau đây, ta sẽ xem xét bài toán với ràng buộc độ trễ tối thiểu và tối đa cùng với thời gian chuẩn bị và tháo dỡ ($$F_m \mid \mathrm{perm}; \min-\max\text{ delay}; S_{nsd}; R_{nsd} \mid \gamma$$). Ma trận tương ứng với mỗi công việc $$J_i$$ đã được xác định như sau:

$$T_i = \begin{pmatrix} S_{i1}p_{i1}R_{i1} & S_{i1}p_{i1}\alpha_{i2}p_{i2}R_{i2} & \dots & S_{i1}p_{i1}\alpha_{i2}p_{i2}\dots\alpha_{im}p_{im}R_{im} \\ \dfrac{S_{i2}R_{i1}}{\beta_{i2}} & S_{i2}p_{i2}R_{i2} & \dots & S_{i2}p_{i2}\alpha_{i3}p_{i3}\dots\alpha_{im}p_{im}R_{im} \\ \vdots & \ddots & \ddots & \vdots \\ \dfrac{S_{im}R_{i1}}{\beta_{i2}p_{i2}\dots\beta_{i(m-1)}p_{i(m-1)}\beta_{im}} & \dots & \dfrac{S_{im}R_{i(m-1)}}{\beta_{im}} & S_{im}p_{im}R_{im} \end{pmatrix}$$

Bằng cách sử dụng các ký hiệu mới $$\overline{p}_{ik}, \overline{\alpha}_{ik}$$ và $$\overline{\beta}_{ik}$$ như sau:

$$\begin{cases} \overline{p}_{ik} = S_{ik} p_{ik} R_{ik} & (1 \le k \le m) \\ \overline{\beta}_{ik} = \dfrac{\beta_{ik}}{S_{ik} R_{i(k-1)}} & (2 \le k \le m) \\ \overline{\alpha}_{ik} = \dfrac{\alpha_{ik}}{S_{ik} R_{i(k-1)}} & (2 \le k \le m) \end{cases} \qquad (4.25)$$

ma trận $$T_i$$ trở thành:

$$T_i = \begin{pmatrix} \overline{p}_{i1} & \overline{p}_{i1}\overline{\alpha}_{i2}\overline{p}_{i2} & \dots & \overline{p}_{i1}\overline{\alpha}_{i2}\overline{p}_{i2}\dots\overline{\alpha}_{im}\overline{p}_{im} \\ \dfrac{\mathbf{1}}{\overline{\beta}_{i2}} & \overline{p}_{i2} & \dots & \overline{p}_{i2}\overline{\alpha}_{i3}\overline{p}_{i3}\dots\overline{\alpha}_{im}\overline{p}_{im} \\ \vdots & \ddots & \ddots & \vdots \\ \dfrac{\mathbf{1}}{\overline{\beta}_{i2}\overline{p}_{i2}\dots\overline{\beta}_{i(m-1)}\overline{p}_{i(m-1)}\overline{\beta}_{im}} & \dots & \dfrac{\mathbf{1}}{\overline{\beta}_{im}} & \overline{p}_{im} \end{pmatrix}$$

Ma trận này cũng là ma trận tương ứng với mỗi công việc trong bài toán dạng *flowshop* với ràng buộc độ trễ tối thiểu và tối đa. Trong trường hợp này, ta vừa làm xuất hiện một bài toán trọng tâm.

Tóm lại, từ tập hợp các bài toán với các ràng buộc liên quan đến độ trễ, thời gian chuẩn bị và thời gian tháo dỡ, ta có thể quy về một bài toán duy nhất với ràng buộc độ trễ tối thiểu và độ trễ tối đa. Bài toán trọng tâm này giúp ta tập trung toàn bộ thời gian để giải quyết một bài toán duy nhất, thay vì giải quyết nhiều bài toán riêng lẻ.

## 5. Kết luận

Bài viết này giới thiệu việc sử dụng đại số MaxPlus để mô hình hóa bài toán dạng flowshop. Ta
có thể xây dựng các ma trận hoàn toàn đặc trưng các công việc. Các kết quả thu được đã xác
nhận mối quan hệ tuyến tính MaxPlus giữa các thời điểm nhàn rỗi của các máy trước và sau
khi thực hiện công việc. Ưu điểm của đại số MaxPlus là cho phép ta đơn giản hóa các ký hiệu
tính toán. Các kết quả này cũng giúp ta thực hiện việc nghiên cứu các bài toán ma trận thay vì
nghiên cứu trực tiếp trên các bài toán dạng flowshop. Điều này cho phép ta có thể xây dựng các
chặn dưới của các tiêu chí nhờ vào các phép tính trên ma trận.
Ngoài ra, chúng ta đã tìm ra được một bài toán trọng tâm với ràng buộc độ trễ tối thiểu và tối đa.
Bài toán này cho phép ta tránh việc trùng lặp các nghiên cứu trên các bài toán dạng flowshop
với các ràng buộc khác nhau. Bài toán trọng tâm này cho phép thay thế các bài toàn có ràng
buộc liên quan độ trễ và thời gian chuẩn bị, tháo dỡ.


## Tài liệu tham khảo

[1] Augusto, V., Lenté, C., and Bouquard, J.-L. (2006). Résolution d’un flowshop avec delais
minimaux et maximaux. In MOSIM.
[2] Bouquard, J.-L. and Lenté, C. (2006). Two-machine flow shop scheduling problems with
minimal and maximal delays. 4or, 4(1):15–28.
[3] Cohen, G., Dubois, D., Quadrat, J.-P., and Viot, M. (1985). A linear system-theoretic view
of discret-event processes and its use for performance evaluation in manufacturing. IEEE
Trans. Automatic Control, 30:210–220.
[4] Gaubert, S. (1992). Théorie des systèmes linéaires dans les dioı̈des. PhD thesis.
[5] Gaubert, S. and Mairesse, J. (1999). Modeling and analysis of timed Petri nets using heaps
of pieces. IEEE Trans. Automatic Control, 44(4):683–698.
[6] Giffler, B. (1963). Schedule algebras and their use in formulating general systems simulations. In Industrial scheduling. Prentice Hall, New Jersey.
[7] Graham, R. L., Lawler, E. L., Lenstra, J. K., and Rinnooy Kan, A. H. (1979). Optimization
and approximation in deterministic sequencing and scheduling: A survey. Annals of Discrete
Mathematics, 5(2):287–326.
[8] Gunawardena, J. (1998). Idempotency. Publications of the Newton Institute.
[9] Hanen, C. and Munier, A. (1995). Cyclic scheduling on parallel processors: an overview.
John Wiley.
[10] Houssin, L. (2011). Cyclic Jobshop Problem and (max, Plus) Algebra. In Sergio, B.,
editor, World IFAC Congres, number Ifac, pages 2717–2721.
[11] Lenté, C. (2001). Analyse Max-Plus de problèmes d’ordonnancement de type Flowshop.
PhD thesis, Université François Rabelais de Tours.
[12] Lenté, C. (2011). Mathématiques, Ordonnancement et Santé. Habilitation à diriger des
recherches, Université François Rabelais de Tours.
[13] Shah, N. (1996). Mathematical programming techniques for crude oil scheduling. Computers & Chemical Engineering, 20(96):S1227–S1232.
[14] Vo, N. V. (2015). Approche algébrique de problèmes d’ordonnancement de type flowshop
avec contraintes de délais. PhD thesis, Université François Rabelais de Tours.
[15] Vo, N. V., Fouillet, P., and Lenté, C. (2014). General lower bounds for the total completion
time in a flowshop scheduling problem - MaxPlus approach. In Proceedings of the 3rd
International Conference on Operations Research and Enterprise Systems, Angers, France.
SciTePress - Science and Technology Publications.
[16] Vo, N. V. and Lenté, C. (2013). Equivalence between Two Flowshop Problems - MaxPlus
Approach. In Proceedings of the 2nd International Conference on Operations Research
and Enterprise Systems, pages 174–177, Barcelona. SciTePress - Science and Technology
Publications.

[17] Vo, N. V. and Lenté, C. (2014). From MaxPlus algebra to general lower bounds for the total
weighted completion time in flowshop scheduling problems. Lecture Notes in Management
Science, 6:128–137.
