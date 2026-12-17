---
layout: epsilon_article
issue_slug: "so-09"
slug: "06-he-mat-ma-khoa-cong-khai-dua-tren-duong-cong-elliptic"
section: "Toán học ứng dụng"
title: "Hệ mật mã khóa công khai dựa trên đường cong Elliptic - Tổng quan về hệ mật mã khóa công khai"
author: "Đặng Minh Tuấn"
pages: "25–43"
year: 2016
lang: vi
permalink: /epsilon/so-09/he-mat-ma-khoa-cong-khai-dua-tren-duong-cong-elliptic/
---

*Đặng Minh Tuấn (Vietkey)*

*Trong số này, Epsilon trân trọng gửi đến độc giả phần đầu tiên của chuyên đề về hệ mật mã khóa công khai dựa trên đường cong Elliptic của tác giả Đặng Minh Tuấn. Phần sau của chuyên đề sẽ được chuyển tải ở tạp chí số 10.*

*Sau đây là toàn văn của lời mở đầu và chương 1 của loạt chuyên đề.*

## Lời mở đầu

Tháng 3 năm 2016, Bộ Ngoại Giao Hoa Kỳ, đứng đầu là bộ trưởng John Kerry, đã dẫn một đoàn đại biểu tới các nước ASEAN trong đó có Việt Nam để thảo luận về phát triển Fintech và đặc biệt là về công nghệ Blockchain[^1]. Tháng 9 năm 2015, Ủy ban giao dịch hàng hoá tương lai Mỹ công bố, Bitcoin đã chính thức được đưa vào danh sách hàng hóa được phép giao dịch tại Mỹ[^2]. Công nghệ Blockchain và Bitcoin là công nghệ tiền số ra đời năm 2009 và ngày càng có nhiều quốc gia và các tổ chức, doanh nghiệp cho phép lưu hành và thanh toán bằng loại tiền số này trong không gian mạng Internet toàn cầu. Tháng 4-2016, giá trị thương mại của Bitcoin đã lên đến 6.5 tỷ USD[^3]. Nền tảng cơ sở của Bitcoin chính là lý thuyết về mật mã mà cụ thể ở đây là hàm băm và lý thuyết về chữ ký số dựa trên Hệ mật đường cong Elliptic (ECC).

Bên cạnh việc sử dụng trong tiền số Bitcoin[^4], ECC còn được ứng dụng rất nhiều trong thực tiễn ngành Công nghệ thông tin [1]. Các trang Web bảo mật https (http-secure) thường được dùng trong thanh toán điện tử hay ứng dụng riêng tư như gmail đều sử dụng các giao thức TLS (Transport Layer Security) mà trước đó là SSL (Secure Socket Layer). Trong các giao thức này ECC được sử dụng để trao đổi khóa phiên. Các giao dịch remote access được sử dụng rất nhiều trong thế giới Unix, Linux là SSH (Secure SHell) cũng sử dụng ECC để trao đổi khóa. Ưu điểm của hệ mật sử dụng đường cong Elliptic (ECC) là có độ dài khóa nhỏ (160 bit tương đương với khóa độ dài 1024 Bit trong hệ mật RSA), do sử dụng độ dài khóa nhỏ nên tài nguyên phục vụ cho ECC thường nhỏ hơn rất nhiều, bên cạnh đó hiệu năng tính toán cũng được nâng cao rõ rệt. Hiện nay ECC đang là xu thế để thay thế RSA.

Cơ sở toán học của hệ mật ECC là nhóm giao hoán Abel các điểm nằm trên đường cong Elliptic. Ngoài việc đường cong Elliptic là cơ sở cho hệ mật ECC, hệ mật ID-Based, đường cong Elliptic (EC) còn là công cụ hữu hiệu để phân tích số nguyên ra thừa số nguyên tố [2, 3, 4], hoặc dùng để kiểm tra tính nguyên tố của số nguyên [3]. EC cũng là cơ sở để chứng minh định lý Fermat nổi tiếng đã tồn tại nhiều trăm năm qua.

Đường cong Elliptic là một trường hợp đặc biệt của phương trình Diophant. Lý thuyết về đường cong Elliptic (EC) rất phong phú và đồ sộ. Trong [5] tác giả Serge Lang đã phát biểu về phương diện học thuật: “Có thể viết vô tận về đường cong Elliptic”. Các lý thuyết và khái niệm liên quan tới EC có thể liệt kê một số như dưới đây:

- Lý thuyết nhóm, vành, trường trong đại số trừu tượng [3, 6];
- Đa tạp Affine, đa tạp Jacobian và đa tạp xạ ảnh trong hình học đại số [7, 8];
- Điểm Torsion, Divisor, cặp song tuyến tính Weil, Tate-Lichtenbaum [3];
- Lý thuyết trường Galois, tự đồng cấu-ánh xạ Frobenius [3, 9];
- Lý thuyết Baker-Feldman, Baker-Tijdeman và lý thuyết Kummer [5];
- Số $$p$$-adic, Isogenies, hàm Sigma và hàm Zeta [5, 7, 10, 3, 4];
- Nhóm đối đồng điều, đối đồng điều Galois và đối đồng điều phi giao hoán (Topo đại số) [8, 4];
- Nhóm Mordell–Weil, Selmer và nhóm Shafarevich–Tate [8, 11];
- Phương pháp hình học và Tựa tuyến tính (Quasilinear) [12].

Với ý nghĩa to lớn cả về thực tiễn và học thuật, EC là nền tảng toán học quan trọng trong đại số hiện đại cũng như lý thuyết mật mã hiện đại. EC cũng là nền tảng quan trọng trong chính phủ điện tử và thương mại điện tử. Chính vì những điều này mà Chuyên đề “Hệ mật mã khóa công khai dựa trên đường cong Elliptic” được lựa chọn để trình bày báo cáo.

Với khối lượng kiến thức và khái niệm đồ sộ như đã liệt kê ở trên việc nghiên cứu và đào sâu về đường cong Elliptic gặp không ít khó khăn cho những người làm Công nghệ thông tin (CNTT) mà toán học không phải là chuyên môn chính. Mục tiêu của chuyên đề này là tổng hợp những khái niệm và kiến thức cơ bản nhất của EC liên quan đến cơ sở toán học của Hệ mật dựa trên đường cong Elliptic. Đồng thời người viết cũng chứng minh lại một số định lý và bổ đề theo cách dễ hiểu hơn, tránh dùng đến các khái niệm quá phức tạp và xa lạ với chuyên ngành CNTT. Các phép toán của đường cong Elliptic được trình bày trong báo cáo phần lớn được cài đặt bằng phần cứng sử dụng công nghệ FPGA (Field-Programmable Gate Array) của Xilinx trong khuôn khổ Đề tài cấp Nhà nước KC01-18 (đã được nghiệm thu trong năm 2014) do người viết báo cáo làm chủ nhiệm đề tài, kết quả được công bố tại [13].

Phạm vi của chuyên đề cũng được giới hạn với những khái niệm và lý thuyết đủ cho các ứng dụng cơ bản của EC, các phát triển của EC thành hệ mật ID-Based, hoặc các ứng dụng về chữ ký số tập thể, chữ ký số nhóm, chữ ký ngưỡng, chữ ký ủy nhiệm, chữ ký số mù sẽ không được đề cập đến trong khuôn khổ của báo cáo này.

Báo cáo chuyên đề được kết cấu thành 02 chương, chương 1 trình bày các khái niệm, định nghĩa cơ bản về đường cong Elliptic (Phương trình của EC, nhóm cộng Abel các điểm trên đường cong, chứng minh định lý về nhóm...). Chương 2 trình bày về Hệ mật dựa trên đường cong Elliptic và một số ứng dụng trong mã hóa, xác thực chữ ký số, trao đổi khóa dựa trên bài toán khó Logarithm rời rạc.

### Ký hiệu

| Ký hiệu | Ý nghĩa |
|---|---|
| $$\mathbb{N}$$ | tập hợp số tự nhiên |
| $$\mathbb{N}^*$$ | tập hợp số tự nhiên khác $$0$$ |
| $$\mathbb{Z}$$ | trường số nguyên |
| $$\mathbb{Q}$$ | trường số hữu tỉ |
| $$\operatorname{char}(K)$$ | đặc số của trường $$K$$ |
| $$\equiv$$ | dấu đồng dư |
| $$\infty$$ | dương vô cùng (tương đương với $$+\infty$$) |
| $$\gcd$$ | ước số chung lớn nhất |
| $$\deg$$ | bậc của đa thức |
| $$\det$$ | định thức |
| RSA | Hệ mã công khai dựa trên bài toán phân tích ra thừa số nguyên tố do Rivest-Shamir-Adleman phát triển |
| EC | Đường cong Elliptic (Elliptic Curve) |
| ECC | Hệ mật dựa trên đường cong Elliptic (Elliptic Curve Cryptography) |
| ECDLP | Elliptic Curve Logarithm Problem |
| ECDH | Thuật toán Elliptic Curve Diffie–Hellman |
| ECDSA | The Elliptic Curve Digital Signature Algorithm |
| ECIES | The Elliptic Curve Integrated Encryption System |
| ECMQV | Elliptic Curve Menezes–Qu–Vanstone protocol |

## 1. Tổng quan về đường cong Elliptic

Năm 250 sau Công nguyên, Diophant khi giải bài toán tìm số tầng của tháp các quả cầu mà khi trải ra mặt đất có thể xếp thành một hình vuông đã dẫn đến giải phương trình ($$y$$ là số quả cầu trên $$1$$ cạnh hình vuông; $$x$$ là số tầng của tháp):

$$y^2 = 1^2 + 2^2 + 3^2 + \cdots + x^2 = \frac{x(x + 1)(2x + 1)}{6}$$

Phương trình $$y^2 = x(x + 1)(2x + 1)/6$$ là một dạng của đường cong Elliptic.

Năm 1637, nhà toán học và vật lý học người Pháp Pierre de Fermat công bố định lý Fermat cuối cùng khi viết trên lề bản copy công trình của Diophant: Phương trình sau đây là vô nghiệm:

$$x^n + y^n = z^n, \quad n > 2$$

Hơn ba thế kỷ, đã có rất nhiều nhà toán học cố gắng chứng minh định lý này song đều thất bại, mãi cho đến năm 1994, Andrew Wiles, giáo sư trường Princeton đã gây một tiếng vang lớn trong cộng đồng toán học thế giới vào thời điểm đó khi sử dụng đường cong Elliptic có dạng $$y^2 = x(x - a^n)(x + b^n)$$ cùng với lý thuyết về Modul để chứng minh định lý Fermat cuối cùng.

Năm 1987, trong [14], Lenstra đề xuất thuật toán phân tích số nguyên ra thừa số nguyên tố sử dụng đường cong Elliptic, đó là thuật toán tương đối nhanh, chạy với thời gian dưới hàm mũ và là thuật toán nhanh thứ 3 trong việc phân tích ra thừa số nguyên tố, sau phương pháp sàng đa thức toàn phương và phương pháp sàng trường số tổng quát.

Trong lĩnh vực mật mã, vào năm 1985, Victor S. Miller công bố bài báo đầu tiên về ứng dụng đường cong EC trong mật mã “Use of Elliptic Curves in Cryptography” [15] và sau đó là Neal Koblitz với “Elliptic curve cryptosystem” [16] vào năm 1987. Từ đó cho đến nay đã có rất nhiều công bố nghiên cứu về EC về lý thuyết và trong thực tiễn càng ngày ứng dụng ECC càng được sử dụng rộng rãi, và đã được đưa thành các tiêu chuẩn.

Một số tiêu chuẩn liên quan đến đường cong Elliptic:

- **IEEE 1363:** Tiêu chuẩn này bao gồm gần như tất cả các thuật toán về các hệ khóa công khai trong đó có ECDH, ECDSA, ECMQV và ECIES. Trong phần phụ lục có cả các thuật toán cơ bản về lý thuyết số liên quan đến hệ mật khóa công khai.
- **ANSI X9.62 và X9.63:** Các chuẩn này tập trung vào đường cong Elliptic và cụ thể về ECDSA trong X9.62 và ECDH, ECMQV và ECIES trong X9.63. Các chuẩn này cũng xác định khuôn dạng các dữ liệu và danh mục các đường cong khuyến cáo sử dụng.
- **FIPS 186.2:** Tiêu chuẩn của NIST cho chữ ký số, mô tả chi tiết về thuật toán DSA algorithm.
- **SECG:** Là tiêu chuẩn được biên soạn bởi nhóm các doanh nghiệp dẫn dắt bởi công ty Certicom, gần như là ánh xạ của các chuẩn ANSI nhưng được tiếp cận trên môi trường Web từ Website `http://www.secg.org/`
- **ISO 15946-2:** Tiêu chuẩn mô tả về ECDSA và ECIES (còn được gọi là ECIES-KEM).
- **RFC 3278:** “Use of Elliptic Curve Cryptography (ECC) Algorithms in Cryptographic Message Syntax (CMS)” là khuyến nghị sử dụng thuật toán ECC trong mã hóa thông điệp văn bản.

## 2. Phương trình Weierstraß của đường cong Elliptic

Trong tài liệu này, đa phần số các đường cong Elliptic sẽ được nghiên cứu dưới dạng sau:

$$y^2 = x^3 + Ax + B, \tag{2.1}$$

Trong đó $$A$$ và $$B$$ là các hằng số. Các giá trị của $$x, y, A, B$$ thường là các giá trị trên một trường nào đó, ví dụ như $$\mathbb{R}$$ (số thực), $$\mathbb{Q}$$ (số hữu tỷ), $$\mathbb{C}$$ (số phức), hoặc trường hữu hạn $$\mathbb{F}_q$$, với $$q = p^n$$ trong đó $$p$$ là số nguyên tố với $$n \geqslant 1$$. Nếu $$K$$ là một trường có $$A, B \in K$$, khi đó ta nói đường cong Elliptic được định nghĩa trên trường $$K$$. Điểm $$(x, y)$$ trên đường cong Elliptic với $$(x, y) \in K^2$$ được gọi là điểm $$K$$–Hữu tỷ. Dạng tổng quát phương trình Weierstrass của đường cong Elliptic sẽ được biểu diễn dưới dạng:

$$y^2 + a_1 xy + a_3 y = x^3 + a_2 x^2 + a_4 x + a_6, \tag{2.2}$$

Trong đó $$a_1, \ldots, a_6$$ là các hằng số. Dạng (2.2) thường được sử dụng với các trường $$K$$ có đặc số $$\operatorname{char}(K)$$ bằng $$2$$ hoặc $$3$$. Khi $$K$$ có $$\operatorname{char}(K)$$ khác $$2$$ có thể biến đổi (2.2) thành dạng sau:

$$\left(y + \frac{a_1 x}{2} + \frac{a_3}{2}\right)^2 = x^3 + \left(a_2 + \frac{a_1^2}{4}\right)x^2 + \left(a_4 + \frac{a_1 a_3}{2}\right)x + \left(\frac{a_3^2}{4} + a_6\right),$$

Có thể viết lại như sau:

$$y_1^2 = x^3 + a'_2 x^2 + a'_4 x + a'_6,$$

Với $$y_1 = y + a_1 x/2 + a_3/2$$ và với các hằng số $$a'_2, a'_4, a'_6$$. Khi $$K$$ có $$\operatorname{char}(K)$$ khác $$3$$ có thể dùng phép thế $$x_1 = x + a'_2/3$$ và ta có:

$$y_1^2 = x_1^3 + Ax_1 + B,$$

Trong đó $$A, B$$ là các hằng số nào đó. Đường cong (2.1) có định thức $$\Delta = -16(4A^3 + 27B^2)$$. Đường cong này sẽ suy biến và không có đủ $$3$$ nghiệm phân biệt khi $$\Delta = 0$$, trong tài liệu này chúng ta chỉ xét các đường cong có $$\Delta \neq 0$$.

## 3. Cộng các điểm trên đường cong Elliptic

Xét hai điểm $$P_1 = (x_1, y_1)$$ và $$P_2 = (x_2, y_2)$$ trên đường cong Elliptic $$E : y^2 + a_1 xy + a_3 y = x^3 + a_2 x^2 + a_4 x + a_6$$. Phép cộng giữa hai điểm trên đường cong $$E$$ được định nghĩa như sau:

$$P_3(x_3, y_3) = P_1(x_1, y_1) + P_2(x_2, y_2) \tag{3.1}$$

Trong đó $$P_3(x_3, y_3) = -P'_3(x_3, y'_3)$$, điểm $$P'_3(x_3, y'_3)$$ là giao điểm của đường cong $$E$$ và đường thẳng đi qua $$P_1$$ và $$P_2$$. Vì $$2$$ điểm $$P_3(x_3, y_3)$$ và $$-P'_3(x_3, y'_3)$$ đều nằm trên đường cong $$E$$ nên $$(x_3, y_3)$$ và $$(x_3, y'_3)$$ phải thỏa mãn phương trình (2.2). Công thức để tính các giá trị $$(x_3, y_3)$$ sẽ được chứng minh ở dưới đây.

Trong các tài liệu cơ bản và nâng cao được tham chiếu nhiều về đường cong Elliptic như [3, 7, 8] người viết vẫn chưa thỏa mãn với các dẫn dắt và chứng minh công thức tổng quát cho các giá trị $$(x_3, y_3)$$, do đó các công thức này sẽ được chứng minh chi tiết trong tài liệu này. Đường thẳng đi qua $$2$$ điểm $$P_1$$ và $$P_2$$ có phương trình là:

$$y = \lambda x + \mu \tag{3.2}$$

Trong đó $$\lambda$$ là hệ số góc của đường thẳng đi qua $$P_1, P_2$$. Ta có:

$$y_1 = \lambda x_1 + \mu \tag{3.3}$$
$$y_2 = \lambda x_2 + \mu \tag{3.4}$$
$$y'_3 = \lambda x_3 + \mu \tag{3.5}$$

![Hình 6.1: Phép cộng trên đường cong Elliptic](/public/epsilon/so-09/figures/fig06-01.svg)

### 3.1. Trường hợp 2 điểm không trùng nhau $$P_1 \neq P_2$$

Từ (3.3) và (3.4) suy ra: $$y_1 - y_2 = \lambda(x_1 - x_2)$$, khi $$P_1 \neq P_2$$, nghĩa là $$x_1 \neq x_2$$ ta có công thức:

$$\lambda = \frac{y_1 - y_2}{x_1 - x_2} \tag{3.6}$$

$$\mu = y_1 - \lambda x_1 = y_1 - \frac{y_1 - y_2}{x_1 - x_2} \times x_1 = \frac{x_1 y_2 - x_2 y_1}{x_1 - x_2} \tag{3.7}$$

Tiếp theo thay $$y$$ ở (3.2) vào phương trình (2.2) ta có:

$$(\lambda x + \mu)^2 + (a_1 x + a_3)(\lambda x + \mu) = x^3 + a_2 x^2 + a_4 x + a_6 \tag{3.8}$$

Từ đó dẫn đến phương trình $$r(x) = 0$$ với:

$$r(x) = x^3 + (a_2 - \lambda^2 - a_1\lambda)x^2 + (a_4 - 2\lambda\mu - a_3\lambda - a_1\mu)x + a_6 - \mu^2 - a_3\mu \tag{3.9}$$

Biết rằng $$r(x)$$ có $$3$$ nghiệm phân biệt nên có thể viết:

$$\begin{aligned}
r(x) &= (x - x_1)(x - x_2)(x - x_3) \\
&= (x^2 - (x_1 + x_2)x + x_1 x_2)(x - x_3) \\
&= x^3 - (x_1 + x_2)x^2 + x_1 x_2 x - x_3 x^2 + (x_1 + x_2)x_3 x - x_1 x_2 x_3 \\
&= x^3 - (x_1 + x_2 + x_3)x^2 + (x_1 x_2 + x_1 x_3 + x_2 x_3)x - x_1 x_2 x_3
\end{aligned} \tag{3.10}$$

Đồng nhất các hệ số $$x^2$$ của $$r(x)$$ ở $$2$$ phương trình (3.9) và (3.10) ta có: $$x_1 + x_2 + x_3 = -(a_2 - \lambda^2 - a_1\lambda)$$ từ đây có thể tính được $$x_3$$ theo công thức sau:

$$x_3 = \lambda^2 + a_1\lambda - a_2 - x_1 - x_2 \tag{3.11}$$

Đến đây cần phải tính tiếp giá trị $$y_3$$, lúc này $$x_3$$ đã tính xong nên có thể coi là hằng số, có thể viết lại (2.2) thành dạng sau:

$$y^2 + (a_1 x_3 + a_3)y - (x_3^3 + a_2 x_3^2 + a_4 x_3 + a_6) = 0 \tag{3.12}$$

Phương trình bậc $$2$$ này có $$2$$ nghiệm là:

$$y_3, y'_3 = \frac{-(a_1 x_3 + a_3) \pm \sqrt{\Delta}}{2 \times 1} \tag{3.13}$$

Cộng $$2$$ nghiệm này ta sẽ có: $$y'_3 + y_3 = -a_1 x_3 - a_3$$, mặt khác do $$y'_3$$ nằm trên đường thẳng $$P_1, P_2$$ nên $$y'_3 = \lambda x_3 + \mu$$. Từ đây có thể tính được $$y_3$$ theo công thức[^5]:

$$y_3 = -\lambda x_3 - \mu - a_1 x_3 - a_3 \tag{3.14}$$

Thay $$\mu$$ từ (3.7) ta có thể tính $$y_3$$ dưới dạng sau:

$$y_3 = \lambda(x_1 - x_3) - y_1 - a_1 x_3 - a_3 \tag{3.15}$$

### 3.2. Trường hợp 2 điểm trùng nhau $$P_1 = P_2$$

Khi này $$x_1 = x_2$$ và $$y_1 = y_2$$ do đó công thức tính $$\lambda$$ ở (3.7) không sử dụng được vì xuất hiện phép chia số $$0$$. Trong trường hợp này $$\lambda$$ chính là hệ số góc của đường thẳng tiếp tuyến đường cong $$E$$ tại $$P_1$$ hay $$P_2$$. Hệ số góc của tiếp tuyến của $$E$$ chính là đạo hàm $$\frac{dy}{dx}$$, sử dụng các quy tắc lấy đạo hàm của tích, đạo hàm của hàm số hợp và lấy đạo hàm $$2$$ vế của phương trình (2.2) theo $$dx$$ ta có:

$$\begin{aligned}
\frac{d(y^2 + a_1 xy + a_3 y)}{dx} &= \frac{d(x^3 + a_2 x^2 + a_4 x + a_6)}{dx} \\
\frac{d(y^2)}{dx} + \frac{d(a_1 xy)}{dx} + \frac{d(a_3 y)}{dx} &= 3x^2 + 2a_2 x + a_4 \\
\frac{d(y^2)}{dy} \times \frac{dy}{dx} + a_1\left(\frac{d(xy)}{dx}\right) + a_3\frac{dy}{dx} &= 3x^2 + 2a_2 x + a_4 \\
2y\frac{dy}{dx} + a_1\left(y + x\frac{dy}{dx}\right) + a_3\frac{dy}{dx} &= 3x^2 + 2a_2 x + a_4 \\
(2y + a_1 x + a_3)\frac{dy}{dx} &= 3x^2 + 2a_2 x + a_4 - a_1 y \\
\frac{dy}{dx} &= \frac{3x^2 + 2a_2 x + a_4 - a_1 y}{2y + a_1 x + a_3}
\end{aligned}$$

Như vậy với điểm $$P_1(x_1, y_1)$$ ta có:

$$\lambda = \frac{3x_1^2 + 2a_2 x_1 + a_4 - a_1 y_1}{2y_1 + a_1 x_1 + a_3} \tag{3.16}$$

Trong tất cả các trường hợp điểm $$P_3$$ là tổng của $$2$$ điểm $$P_1, P_2$$ sẽ là điểm có tọa độ là:

$$P_3(x_3, y_3) = (\lambda^2 + a_1\lambda - a_2 - x_1 - x_2, \lambda(x_1 - x_3) - y_1 - a_1 x_3 - a_3) \tag{3.17}$$

Với đường cong $$E$$ dạng (2.1), khi đó $$a_1 = a_3 = a_2 = 0$$ và $$P_3$$ sẽ được tính theo công thức:

$$P_3(x_3, y_3) = (\lambda^2 - x_1 - x_2, \lambda(x_1 - x_3) - y_1) \tag{3.18}$$

Trong trường hợp $$P_1 = P_2$$, (3.16) sẽ được biến đổi thành:

$$\lambda = \frac{3x_1^2 + a_4}{2y_1} \tag{3.19}$$

## 4. Nhân vô hướng các điểm trên đường cong Elliptic

Với $$n \in \mathbb{N} \setminus \{0\}$$ định nghĩa phép nhân vô hướng của điểm $$P$$ nằm trên đường cong $$E$$ là phép cộng $$n$$ lần chính bản thân điểm $$P$$:

$$P \mapsto nP = \underbrace{P + P + \cdots + P}_{n \text{ lần}} = Q$$

Để tối ưu phép nhân vô hướng, có thể sử dụng phương pháp Nhân đôi-và-cộng, đầu tiên biểu diễn số $$n$$ dưới dạng: $$n = n_0 + 2n_1 + 2^2 n_2 + \cdots + 2^m n_m$$ với $$[n_0 \ldots n_m] \in \{0, 1\}$$, sau đó áp dụng thuật toán:

```text
Algorithm 1 Phương pháp Nhân đôi-và-cộng
1: Q <- 0
2: for i = 0 to m do
3:     if n_i = 1 then
4:         Q <- CộngĐiểm(Q, P)
5:     end if
6:     P <- NhânĐôi(P)
7: end for
8: return Q
```

Ngoài phương pháp Nhân đôi-và-cộng, có thể sử dụng phương pháp Trượt-cửa-sổ. Các phương pháp này cho phép nhân vô hướng một cách tối ưu.

Lưu ý của người viết:

- Không tồn tại phép nhân $$2$$ điểm trên đường cong $$E$$, có nghĩa là không tồn tại $$P \times Q$$ với $$P, Q \in E$$.
- Không tồn tại thuật toán chia vô hướng $$Q : n$$. Biết rằng $$Q = nP$$, bài toán tìm số $$n$$ là bài toán Logarithm rời rạc sẽ được đề cập tới ở chương sau. Đây là bài toán khó, thông thường phải thử lần lượt $$n = 1, 2, \ldots, n - 1$$ phép cộng điểm $$P$$, cho đến khi tổng bằng $$Q$$, tuy nhiên có một số thuật toán tối ưu hơn để tìm $$n$$ nhưng vẫn không thể giải được bài toán này trong thời gian đa thức vì thế dựa vào độ khó này có thể xây dựng ra hệ mật đường cong Elliptic với các giao thức cho mã hóa, xác thực và trao đổi khóa.

![Hình 6.2: Ví dụ về tính chất kết hợp trên đường cong Elliptic](/public/epsilon/so-09/figures/fig06-02.svg)

## 5. Nhóm (+) của các điểm trên đường cong Elliptic

Xét đường cong Elliptic $$E$$ được định nghĩa bởi phương trình $$y^2 = x^3 + Ax + B$$. Xét $$3$$ điểm nằm trên đường cong $$E$$ là $$P_1, P_2, P_3$$ lần lượt có các tọa độ là $$(x_1, y_1), (x_2, y_2), (x_3, y_3)$$.

Để các điểm trên đường cong Elliptic tạo thành nhóm $$(+)$$, “điểm vô cùng” ($$\infty$$) sẽ được thêm vào đường cong, kí hiệu là $$O$$, điểm này sẽ nằm ở trên cùng và dưới cùng của trục $$y$$. Một trong những thuộc tính quan trọng nhất của đường cong Elliptic là tồn tại nhóm các điểm với phép cộng nằm trên đường cong.

**Định lý 5.1.** Phép cộng với các điểm $$P, P_1, P_2, P_3$$ trên đường cong $$E$$ thỏa mãn các tính chất của nhóm:

1. (Giao hoán): $$P_1 + P_2 = P_2 + P_1$$;
2. (Điểm đơn vị): $$P + \infty = P$$;
3. (Điểm nghịch đảo): Tồn tại $$P'$$ của $$P$$ sao cho $$P + P' = \infty$$;
4. (Kết hợp): $$(P_1 + P_2) + P_3 = P_1 + (P_2 + P_3)$$.

**Chứng minh.** (1. Tính chất giao hoán) của phép cộng $$2$$ điểm $$P_1, P_2$$ là hiển nhiên từ công thức tính tọa độ của điểm tổng, các giá trị có giao hoán thì giá trị tính bởi công thức này cũng không thay đổi, hoặc về mặt hình học đường thẳng đi qua $$P_1, P_2$$ dù có xuất phát từ $$P_1$$ hay $$P_2$$ thì đều như nhau và cùng cắt đường cong $$E$$ tại một điểm chung duy nhất.

(2. Điểm đơn vị) không cần phải chứng minh vì nó xuất phát từ định nghĩa. Có thể lý giải rõ hơn về điểm $$(\infty)$$ và cách định nghĩa phép cộng trên $$E$$ (theo quan điểm của người viết) như sau: Khi đường cong $$E$$ không suy biến, nó sẽ cắt một đường thẳng được định nghĩa bởi phương trình (3.2) ở $$3$$ điểm, thực vậy theo các phép biến đổi ở mục 3.1 (trang 30) phương trình (3.9) $$r(x)$$ sẽ có $$3$$ nghiệm phân biệt. Mặt khác $$E$$ đối xứng qua trục $$x$$ do phương trình (2.1) có thành phần $$y^2$$ nên luôn tồn tại hai giá trị $$y, -y$$ thỏa mãn (2.1), cũng do tính đối xứng này nên đường cong $$E$$ sẽ cắt các đường thẳng song song với trục $$y$$ ở $$2$$ điểm, vì nếu cắt thêm $$1$$ điểm nữa thì sẽ phải cắt thành $$4$$ điểm do tính đối xứng, điều này là mâu thuẫn vì phương trình bậc $$3$$ chỉ có tối đa $$3$$ nghiệm. Ở trường hợp này nếu cộng $$2$$ điểm nằm trên đường song song trục $$y$$ sẽ không tìm được điểm thứ $$3$$ do vậy $$P_1 + P_2$$ sẽ không tồn tại. Chính vì để nhóm các điểm trên $$E$$ có tính đóng bắt buộc chúng ta phải định nghĩa thêm điểm $$\infty$$ coi như là điểm thứ $$3$$ nằm trên đường cong $$E$$, và nó sẽ nằm ở vô cực ở $$2$$ đầu trục $$y$$.

Tiếp theo, có thể lý giải (của người viết[^6]) về phép định nghĩa phép cộng $$2$$ điểm trên $$E$$ như sau. Để thỏa mãn tính chất tồn tại điểm đơn vị theo định nghĩa về nhóm $$G$$ với mọi giá trị $$a \in G$$ tồn tại $$e \in G$$ sao cho

$$a \bullet e = e \bullet a = a \tag{5.1}$$

Xét điểm $$P$$ trên đường cong $$E$$, khi đó cần tính $$P + \infty$$, dễ thấy điểm này chắc chắn phải nằm trên cùng đường thẳng song song trục $$y$$ vì nếu không sẽ cắt $$E$$ ở $$2$$ điểm nữa cùng với $$\infty$$ tạo thành $$4$$ điểm và điều này là phi lý. Nếu đã nằm trên đường song song $$y$$ thì nó sẽ cắt $$E$$ ở điểm đối xứng qua trục $$x$$, nếu coi điểm cắt này là tổng $$P + \infty$$ thì như vậy sẽ tồn tại $$P + \infty = P'$$ và điều kiện (5.1) sẽ không được thỏa mãn. Vì vậy sẽ phải định nghĩa điểm tổng không phải là giao trực tiếp với $$E$$ mà phải lấy là điểm đối xứng để đối xứng của điểm đối xứng sẽ quay lại chính $$P$$ và ta có $$P + \infty = P$$.

(3. Điểm nghịch đảo) Cũng từ nhận xét rằng luôn tồn tại $$2$$ điểm $$P, P'$$ nằm trên cùng đường thẳng song song với trục $$y$$ và sẽ cắt đường cong $$E$$ ở điểm $$\infty$$, coi $$2$$ điểm này là nghịch đảo của nhau và sẽ luôn có: $$P + P' = \infty$$.

(4. Tính chất kết hợp) Chứng minh $$(P_1 + P_2) + P_3 = P_1 + (P_2 + P_3)$$ khác hẳn với $$3$$ điều kiện khác về nhóm, và nó đặc biệt phức tạp. Có $$2$$ cách chứng minh điều này là dùng phương pháp hình học hoặc đại số. Có thể tham khảo chứng minh bằng hình học qua các tài liệu [3], [17] và [4], tuy nhiên chứng minh bằng phương pháp hình học tương đối khó hiểu với một số định lý trong không gian xạ ảnh. Dưới đây là một số điểm được sử dụng để chứng minh bằng phương pháp đại số. Trước tiên tính các điểm tổng sau:

$$\begin{aligned}
P_{12} &= P_1 + P_2 \\
P_{32} &= P_3 + P_2 \\
P_{123} &= (P_1 + P_2) + P_3 = P_{12} + P_3 \\
P_{321} &= (P_3 + P_2) + P_1 = P_{32} + P_1
\end{aligned}$$

Từ các công thức tính giá trị tọa độ $$(x, y)$$ của điểm tổng, có thể dễ dàng biến đổi tính điểm:

$$\lambda_{12} = \frac{y_2 - y_1}{x_2 - x_1} \tag{5.2}$$
$$\lambda_{32} = \frac{y_2 - y_3}{x_2 - x_3} \tag{5.3}$$

$$x_{12} = \lambda_{12}^2 - x_1 - x_2 = \frac{(y_2 - y_1)^2}{(x_2 - x_1)^2} - x_1 - x_2 \tag{5.4}$$

$$y_{12} = \lambda_{12}(x_1 - x_{12}) - y_1 = -\lambda_{12}^3 + (2x_1 + x_2)\lambda_{12} - y_1 = -\frac{(y_2 - y_1)^3}{(x_2 - x_1)^3} + \frac{(2x_1 + x_2)(y_2 - y_1)}{x_2 - x_1} - y_1 \tag{5.5}$$

$$x_{32} = \lambda_{32}^2 - x_3 - x_2 = \frac{(y_2 - y_3)^2}{(x_2 - x_3)^2} - x_3 - x_2 \tag{5.6}$$

$$y_{32} = \lambda_{32}(x_3 - x_{32}) - y_3 = -\lambda_{32}^3 + (2x_3 + x_2)\lambda_{32} - y_3 = -\frac{(y_2 - y_3)^3}{(x_2 - x_3)^3} + \frac{(2x_3 + x_2)(y_2 - y_3)}{x_2 - x_3} - y_3 \tag{5.7}$$

$$\lambda_{123} = \frac{y_{12} - y_3}{x_{12} - x_3} \tag{5.8}$$
$$\lambda_{321} = \frac{y_{32} - y_1}{x_{32} - x_1} \tag{5.9}$$

Cuối cùng cách tính tọa độ của các điểm $$P_{123}, P_{321}$$ theo tọa độ $$3$$ điểm $$P_1(x_1, y_1), P_2(x_2, y_2), P_3(x_3, y_3)$$ được biểu diễn dưới các dạng công thức từ (5.10) đến (5.13).

$$x_{123} = \frac{\left(-\dfrac{(y_2 - y_1)^3}{(x_2 - x_1)^3} + \dfrac{(2x_1 + x_2)(y_2 - y_1)}{x_2 - x_1} - y_1 - y_3\right)^2}{\left(\dfrac{(y_2 - y_1)^2}{(x_2 - x_1)^2} - x_1 - x_2 - x_3\right)^2} - \frac{(y_2 - y_1)^2}{(x_2 - x_1)^2} + x_1 + x_2 - x_3 \tag{5.10}$$

$$\begin{aligned}
y_{123} &= \frac{\left(-\dfrac{(y_2 - y_1)^3}{(x_2 - x_1)^3} + \dfrac{(2x_1 + x_2)(y_2 - y_1)}{x_2 - x_1} - y_1 - y_3\right)^3}{\left(\dfrac{(y_2 - y_1)^2}{(x_2 - x_1)^2} - x_1 - x_2 - x_3\right)^3} \\
&\quad + \frac{\left(\dfrac{2(y_2 - y_1)^2}{(x_2 - x_1)^2} - 2x_1 - 2x_2 + x_3\right)\left(-\dfrac{(y_2 - y_1)^3}{(x_2 - x_1)^3} + \dfrac{(2x_1 + x_2)(y_2 - y_1)}{x_2 - x_1} - y_1 - y_3\right)}{\dfrac{(y_2 - y_1)^2}{(x_2 - x_1)^2} - x_1 - x_2 - x_3} \\
&\quad + \frac{(y_2 - y_1)^3}{(x_2 - x_1)^3} - \frac{(2x_1 + x_2)(y_2 - y_1)}{x_2 - x_1} + y_1
\end{aligned} \tag{5.11}$$

$$x_{321} = \frac{\left(-\dfrac{(y_2 - y_3)^3}{(x_2 - x_3)^3} + \dfrac{(2x_3 + x_2)(y_2 - y_3)}{x_2 - x_3} - y_3 - y_1\right)^2}{\left(\dfrac{(y_2 - y_3)^2}{(x_2 - x_3)^2} - x_3 - x_2 - x_1\right)^2} - \frac{(y_2 - y_3)^2}{(x_2 - x_3)^2} + x_3 + x_2 - x_1 \tag{5.12}$$

$$\begin{aligned}
y_{321} &= \frac{\left(-\dfrac{(y_2 - y_3)^3}{(x_2 - x_3)^3} + \dfrac{(2x_3 + x_2)(y_2 - y_3)}{x_2 - x_3} - y_3 - y_1\right)^3}{\left(\dfrac{(y_2 - y_3)^2}{(x_2 - x_3)^2} - x_3 - x_2 - x_1\right)^3} \\
&\quad + \frac{\left(\dfrac{2(y_2 - y_3)^2}{(x_2 - x_3)^2} - 2x_3 - 2x_2 + x_1\right)\left(-\dfrac{(y_2 - y_3)^3}{(x_2 - x_3)^3} + \dfrac{(2x_3 + x_2)(y_2 - y_3)}{x_2 - x_3} - y_3 - y_1\right)}{\dfrac{(y_2 - y_3)^2}{(x_2 - x_3)^2} - x_3 - x_2 - x_1} \\
&\quad + \frac{(y_2 - y_3)^3}{(x_2 - x_3)^3} - \frac{(2x_3 + x_2)(y_2 - y_3)}{x_2 - x_3} + y_3
\end{aligned} \tag{5.13}$$

Cần phải chứng minh rằng $$P_{123} = P_{321}$$ điều này có nghĩa cần phải chứng minh:

$$dx = x_{123} - x_{321} = 0 \tag{5.14}$$
$$dy = y_{123} - y_{321} = 0 \tag{5.15}$$

Triển khai vế trái của (5.14), sẽ được một phân số mà tử số và mẫu số bao gồm tổng cộng $$1446$$ thành phần, tương tự vế trái của (5.15) có tất cả $$10081$$ thành phần có dạng $$n_k x_1^{i_1} x_2^{i_2} x_3^{i_3} y_1^{j_1} y_2^{j_2} y_3^{j_3}$$, trong đó số mũ $$i_1, i_2, i_3, j_1, j_2, j_3$$ nằm trong khoảng $$[0..12]$$ và $$n_k$$ là hệ số của thành phần biểu thức trên. Có thể kiểm tra tính đúng đắn của (5.14) và (5.15) bằng phần mềm Maple với các ràng buộc sau:

$$y_1^2 = x_1^3 + Ax_1 + B \tag{5.16}$$
$$y_2^2 = x_2^3 + Ax_2 + B \tag{5.17}$$
$$y_3^2 = x_3^3 + Ax_3 + B \tag{5.18}$$

## 6. Đường cong Elliptic trên trường hữu hạn $$\mathbb{F}_q$$

### 6.1. Trường hữu hạn $$\mathbb{F}_q$$

Các ứng dụng về mật mã của đường cong Elliptic đa số chỉ sử dụng các đường cong trên trường hữu hạn.

Xét $$\mathbb{F}_q$$ là một trường hữu hạn (hữu hạn số phần tử số nguyên dương):

$$\mathbb{F}_q = \{0, 1, 2, \ldots, q - 1\}$$

$$q$$ là một số nguyên tố hoặc có dạng $$q = p^m$$ với $$p$$ là một số nguyên tố và $$m$$ là một số nguyên dương. Khi này $$p$$ được gọi là đặc số $$\operatorname{char}(q) = p$$ và $$m$$ là bậc mở rộng của $$\mathbb{F}_q$$.

Trong thực tế và đặc biệt trong các thiết bị phần cứng [18], người ta thường sử dụng trường hữu hạn $$\mathbb{F}_{2^m}$$. Khi đó phép cộng trong trường này đơn giản chỉ là phép toán XOR (Exclusive OR). Nhiều tài liệu cho thấy làm việc với $$\mathbb{F}_{2^m}$$ hiệu quả hơn 40% so với làm việc với trường $$\mathbb{F}_q$$. Nhóm thực hiện Đề tài cấp Nhà nước KC01.18 do người viết làm chủ nhiệm đề tài đã cài đặt toàn bộ các phép toán về đường cong Elliptic trên trường $$\mathbb{F}_{2^m}$$ cho Chip Spartan 6 của Xilinx cho bài toán xác thực và trao đổi khóa phiên trong thiết bị VPN IPSec.

Trường $$\mathbb{F}_{2^m}$$ thường được biểu diễn dưới dạng tổ hợp tuyến tính của các vector gồm $$m$$ phần tử $$\{\alpha_0, \alpha_1, \ldots, \alpha_{m-1}\}$$, mọi phần tử $$\alpha \in \mathbb{F}_{2^m}$$ đều có thể được biểu diễn dưới dạng:

$$\alpha = a_0 \alpha_0 + a_1 \alpha_1 + \cdots + a_{m-1} \alpha_{m-1}, \quad a_i \in \{0, 1\}$$

Có nhiều phương pháp để xây dựng cơ sở của $$\mathbb{F}_{2^m}$$: đa thức cơ sở và cơ sở chuẩn tắc. Các thuật toán để thực hiện các phép toán trên EC có thể tìm thấy trong [19].

#### 6.1.1. Đa thức cơ sở

Xét đa thức $$f(x) = x^m + f_{m-1}x^{m-1} + \cdots + f_2 x^2 + f_1 x + f_0$$ (với $$f_i \in \mathbb{F}_2, i = 0, \ldots, m - 1$$) là một đa thức bất khả quy bậc $$m$$ trên trường $$\mathbb{F}_2$$, nghĩa là không thể phân tích $$f(x)$$ thành các đa thức thừa số khác có bậc nhỏ hơn $$m$$. $$f(x)$$ gọi là đa thức rút gọn. Trường hữu hạn $$\mathbb{F}_{2^m}$$ sẽ là tập tất cả các đa thức trên $$\mathbb{F}_2$$ có bậc nhỏ hơn $$m$$.

$$\mathbb{F}_{2^m} = \{a_{m-1}x^{m-1} + \cdots + a_2 x^2 + a_1 x + a_0 : a_i \in \{0, 1\}\}$$

Các phần tử $$(a_{m-1}x^{m-1} + \cdots + a_2 x^2 + a_1 x + a_0)$$ thường được biểu diễn dưới dạng chuỗi bit $$(a_{m-1} \ldots a_1 a_0)$$ có độ dài là $$m$$.

Các phép toán trong trường $$\mathbb{F}_{2^m}$$:

- **Phép cộng:**

$$(c_{m-1} \ldots c_1 c_0) = (a_{m-1} \ldots a_1 a_0) + (b_{m-1} \ldots b_1 b_0), \quad c_i = a_i \oplus b_i.$$

- **Phép nhân:**

$$(r_{m-1} \ldots r_1 r_0) = (a_{m-1} \ldots a_1 a_0) \cdot (b_{m-1} \ldots b_1 b_0)$$

Trong đó $$(r_{m-1}x^{m-1} + \cdots + r_1 x + r_0) = (a_{m-1}x^{m-1} + \cdots + a_1 x + a_0) \times (b_{m-1}x^{m-1} + \cdots + b_1 x + b_0) \bmod f(x)$$.

Đa thức rút gọn $$f(x)$$ thường có dạng sau:

- **Trinomial basis (TPB):**

$$f(x) = x^m + x^k + 1, \quad 1 \leqslant k \leqslant m - 1.$$

- **Pentanomial basis (PPB):**

$$f(x) = x^m + x^{k_3} + x^{k_2} + x^{k_1} + 1, \quad 1 \leqslant k_1 < k_2 < k_3 \leqslant m - 1.$$

#### 6.1.2. Cơ sở chuẩn tắc

$$\mathbb{F}_{2^m}$$ sử dụng cơ sở có dạng $$\{\beta, \beta^2, \ldots, \beta^{2^{m-1}}\}$$ với $$\beta \in \mathbb{F}_{2^m}$$, khi đó mỗi phần tử $$a \in \mathbb{F}_{2^m}$$ đều có dạng $$a = \sum_{i=0}^{m-1} a_i \beta^{2^i}, a_i \in \{0, 1\}$$ và cũng được biểu diễn dưới dạng chuỗi bit $$(a_0 a_1 \ldots a_{m-1})$$ có độ dài là $$m$$. Với cơ sở này phép bình phương sẽ thực hiện rất đơn giản chỉ bằng cách quay bit.

Các phép toán trong trường $$\mathbb{F}_{2^m}$$:

- **Phép cộng:**

$$(c_0 c_1 \ldots c_{m-1}) = (a_0 a_1 \ldots a_{m-1}) + (b_0 b_1 \ldots b_{m-1}), \quad c_i = (a_i + b_i) \bmod 2.$$

- **Phép bình phương:**

$$a^2 = \left(\sum_{i=0}^{m-1} a_i \beta^{2^i}\right)^2 = \sum_{i=0}^{m-1} a_i \beta^{2^{i+1}} = \sum_{i=0}^{m-1} a_{i-1} \beta^{2^i} = (a_{m-1} a_0 a_1 \ldots a_{m-2})$$

- **Phép nhân:**

Xét $$p = Tm + 1$$ và $$u \in \mathbb{F}_p$$ là phần tử bậc $$T$$, định nghĩa chuỗi $$F(1), F(2), \ldots, F(p - 1)$$ ta sẽ có:

$$F(2^i u^j \bmod p) = i, \quad 0 \leqslant i \leqslant m - 1, \quad 0 \leqslant j \leqslant T - 1.$$

$$(c_0 c_1 \ldots c_{m-1}) = (a_0 a_1 \ldots a_{m-1}) \cdot (b_0 b_1 \ldots b_{m-1})$$

$$c_l = \begin{cases}
\sum_{k=1}^{p-2} a_{F(k+1)+l} b_{F(p-k)+l}, & \text{nếu } T \text{ chẵn.} \\
\sum_{k=1}^{m/2} (a_{k+l-1} b_{m/2+k+l-1} + a_{m/2+k+l-1} b_{k+l-1}) + \sum_{k=1}^{p-2} a_{F(k+1)+l} a_{F(k+1)+l}, & \text{nếu } T \text{ lẻ.}
\end{cases}$$

### 6.2. Tổng số điểm của đường cong Elliptic trên trường hữu hạn $$\mathbb{F}_q$$

$$E$$ là đường cong Elliptic trên trường $$\mathbb{F}_q$$, bởi vì cặp $$(x, y)$$ với $$x, y \in \mathbb{F}_q$$ là hữu hạn do đó nhóm $$E(\mathbb{F}_q)$$ cũng sẽ là nhóm hữu hạn. Các giá trị $$x, y$$ là các số nguyên, dễ dàng nhận thấy không phải với mọi giá trị $$x$$ đều tìm được giá trị nguyên $$y$$ bởi vì không phải bao giờ $$\sqrt{y}$$ cũng là một số nguyên dương. Câu hỏi đặt ra là số điểm của đường cong Elliptic trên trường $$\mathbb{F}_q$$ là bao nhiêu? Xác định số điểm trên đường cong $$E$$ nhằm xác định không gian khóa của hệ mật.

Sau đây là phần trình bày về việc tính tổng số điểm của đường cong Elliptic trên trường hữu hạn $$\mathbb{F}_q$$.

**Bổ đề 1.** $$M$$ và $$N$$ là hai ma trận $$2 \times 2$$. $$M = \begin{pmatrix} m_{11} & m_{12} \\ m_{21} & m_{22} \end{pmatrix}, N = \begin{pmatrix} n_{11} & n_{12} \\ n_{21} & n_{22} \end{pmatrix}$$, với các số nguyên $$a, b$$ ta có:

$$\det(aM + bN) = a^2 \det(M) + b^2 \det(N) + ab(\det(M + N) - \det(M) - \det(N)) \tag{6.1}$$

**Chứng minh.** Theo định nghĩa về định thức ta có:

$$\det(M) = m_{11}m_{22} - m_{21}m_{12}, \quad \det(N) = n_{11}n_{22} - n_{21}n_{12}$$

$$\begin{aligned}
\det(aM + bN) &= \det\begin{pmatrix} am_{11} + bn_{11} & am_{12} + bn_{12} \\ am_{21} + bn_{21} & am_{22} + bn_{22} \end{pmatrix} \\
&= (am_{11} + bn_{11})(am_{22} + bn_{22}) - (am_{21} + bn_{21})(am_{12} + bn_{12}) \\
&= a^2(m_{11}m_{22} - m_{21}m_{12}) + b^2(n_{11}n_{22} - n_{21}n_{12}) \\
&\quad + ab(m_{11}n_{22} + n_{11}m_{22} - m_{21}n_{12} - n_{21}m_{12}) \\
&= a^2 \det(M) + b^2 \det(N) + ab(m_{11}n_{22} + n_{11}m_{22} - m_{21}n_{12} - n_{21}m_{12})
\end{aligned} \tag{6.2}$$

Khi $$a = b = 1$$ áp dụng công thức ở trên ta có:

$$\det(M + N) = \det(M) + \det(N) + (m_{11}n_{22} + n_{11}m_{22} - m_{21}n_{12} - n_{21}m_{12}) \tag{6.3}$$

Nhân cả $$2$$ vế (6.3) với $$ab$$ sau đó trừ vào (6.2) sẽ được kết quả (6.1) là điều cần phải chứng minh.

**Định nghĩa 6.1. Điểm $$n$$-xoắn (Torsion):** Cho đường cong Elliptic $$E$$ được định nghĩa trên trường $$K$$, cho $$n$$ là số nguyên dương, tập các điểm Torsion $$E[n]$$ là tập các điểm trên đường cong có tính chất như sau:

$$E[n] = \{P \in E(\overline{K}) \mid nP = \infty\} \tag{6.4}$$

$$\overline{K}$$ là đóng đại số của $$K$$.

**Định nghĩa 6.2. Divisor:** Cho đường cong Elliptic $$E$$ được định nghĩa trên trường $$K$$, với mỗi điểm $$P \in E(\overline{K})$$ định nghĩa một ký hiệu hình thức (formal symbol) $$[P]$$, khi đó divisor $$D$$ sẽ là:

$$D = \sum_j a_j [P_j], \quad a_j \in \mathbb{Z}$$

$$f$$ là một hàm trên $$E$$ mà khác $$0$$, khi đó divisor của $$f$$ sẽ là:

$$\operatorname{div}(f) = \sum_{P \in E(\overline{K})} \operatorname{ord}_P(f)[P] \in \operatorname{Div}(E)$$

$$f = u^r g$$, với $$r \in \mathbb{Z}$$ và $$g(P) \neq 0, \infty$$, $$u(P) = 0$$, định nghĩa bậc của $$f$$ tại $$P$$ là:

$$\operatorname{ord}_P(f) = r.$$

**Định nghĩa 6.3. Cặp Weil:** là một ánh xạ từ $$2$$ điểm trong nhóm các điểm Torsion thành giá trị bậc thứ $$n$$ của đơn vị:

$$e_n : E[n] \times E[n] \to \mu_n, \quad \mu_n = \{x \in \overline{K} \mid x^n = 1\}$$

**Bổ đề 2.** Với mọi tự đồng cấu bất khả tách $$\alpha$$ trên $$E$$, và với mọi $$S, S_1, S_2, T, T_1, T_2 \in E[n]$$ ta có:

$$\begin{aligned}
e_n(\alpha(S), \alpha(T)) &= e_n(S, T)^{\deg(\alpha)} \\
e_n(T, T) &= 1 \\
e_n(S_1 + S_2, T) &= e_n(S_1, T)e_n(S_2, T) \\
e_n(S, T_1 + T_2) &= e_n(S, T_1)e_n(S, T_2)
\end{aligned}$$

Chứng minh có thể xem trong [3].

Giả thiết $$\{T_1, T_2\}$$ là cơ sở của $$E[n]$$, mỗi phần tử trong $$E[n]$$ đều có thể biểu diễn dưới dạng tổ hợp tuyến tính $$m_1 T_1 + m_2 T_2$$. $$\alpha$$ là một tự đồng cấu trong $$E[n]$$, $$n$$ là một số nguyên không chia hết bởi $$\operatorname{char}(K)$$. Tồn tại các số $$a, b, c, d \in \mathbb{Z}$$ sao cho:

$$\alpha(T_1) = aT_1 + cT_2, \quad \alpha(T_2) = bT_1 + dT_2$$

Do đó mỗi tự đồng cấu $$\alpha$$ đều có thể được biểu diễn bởi ma trận $$2 \times 2$$:

$$\alpha_n = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$$

**Bổ đề 3.** $$\alpha$$ là một tự đồng cấu trong $$E[n]$$, $$n$$ là một số nguyên không chia hết bởi $$\operatorname{char}(K)$$ khi đó $$\det(\alpha_n) \equiv \deg(\alpha) \pmod n$$.

**Chứng minh.** Đặt $$\zeta = e_n(T_1, T_2)$$, theo bổ đề 2 ta có:

$$\begin{aligned}
\zeta^{\deg(\alpha)} &= e_n(\alpha(T_1), \alpha(T_2)) = e_n(aT_1 + cT_2, bT_1 + dT_2) \\
&= e_n(T_1, T_1)^{ab} e_n(T_1, T_2)^{ad} e_n(T_2, T_1)^{cb} e_n(T_2, T_2)^{cd} \\
&= \zeta^{ad - bc} = \zeta^{\det(\alpha_n)}
\end{aligned}$$

Nếu $$\alpha, \beta$$ là $$2$$ tự đồng cấu trên $$E$$, và $$a, b$$ là các số nguyên thì tự đồng cấu $$a\alpha + b\beta$$ được định nghĩa như sau:

$$(a\alpha + b\beta)(P) = a\alpha(P) + b\beta(P)$$

**Bổ đề 4.** $$\deg(a\alpha + b\beta) = a^2 \deg \alpha + b^2 \deg \beta + ab(\deg(\alpha + \beta) - \deg \alpha - \deg \beta)$$

**Chứng minh.** Biểu diễn các tự đồng cấu $$\alpha, \beta$$ bằng các ma trận $$\alpha_n, \beta_n$$ (với một số cơ sở trong $$E[n]$$), theo đó $$a\alpha + b\beta$$ sẽ được biểu diễn bằng $$a\alpha_n + b\beta_n$$. Áp dụng công thức (6.1) ta có:

$$\det(a\alpha_n + b\beta_n) = a^2 \det(\alpha_n) + b^2 \det(\beta_n) + ab(\det(\alpha_n + \beta_n) - \det(\alpha_n) - \det(\beta_n))$$

Theo bổ đề 3 chúng ta sẽ có:

$$\deg(a\alpha + b\beta) = a^2 \deg(\alpha) + b^2 \deg(\beta) + ab(\deg(\alpha + \beta) - \deg(\alpha) - \deg(\beta))$$

**Định lý 6.4. (Hasse)** Nếu $$E$$ là đường cong Elliptic trên trường $$\mathbb{F}_q$$, và $$\#E(\mathbb{F}_q)$$ là tổng số điểm trên đường cong đó thì:

$$q + 1 - 2\sqrt{q} \leqslant \#E(\mathbb{F}_q) \leqslant q + 1 + 2\sqrt{q}. \tag{6.5}$$

**Chứng minh.** Trước tiên xét ánh xạ Frobenius được định nghĩa như sau:

$$\varphi_q : \mathbb{F}_q \longrightarrow \mathbb{F}_q, \quad x \mapsto x^q$$

Có thể viết một cách khác:

$$\varphi_q(x, y) = (x^q, y^q), \quad \varphi_q(\infty) = \infty$$

Khi thay các giá trị $$x^q, y^q$$ vào phương trình (2.1) dễ thấy $$(x, y)$$ cũng nằm trên đường cong $$E$$. Ánh xạ $$\varphi_q$$ là một tự đồng cấu và có thể biểu diễn bằng hàm đa thức hữu tỷ có bậc là $$q$$. Đạo hàm của $$x^q$$ là $$qx^{q-1}$$ sẽ bằng $$0$$ bởi vì $$q = 0$$ trong trường $$\mathbb{F}_q$$. Do đạo hàm bằng $$0$$ nên $$\varphi_q$$ là bất khả tách (inseparable).

Bởi vì $$\varphi_q$$ là tự đồng cấu trong $$E$$ do đó $$\varphi_q^2 = \varphi_q \circ \varphi_q$$ cũng là tự đồng cấu và $$\varphi_q^n$$ cũng là tự đồng cấu trong $$E$$. Phép nhân với $$-1$$ cũng là tự đồng cấu do đó tổng $$\varphi_q^n - 1$$ là đồng cấu trong $$E$$. $$\varphi_q$$ là bất khả tách nhưng $$\varphi_q - 1$$ sẽ là khả tách (separable) do đó bậc của nó sẽ bằng số phần tử của hạch $$\varphi_q - 1$$ có nghĩa là số điểm trên đường cong $$E$$ sẽ là:

$$\#E(\mathbb{F}_q) = \deg(\varphi_q - 1)$$

Với các số nguyên $$r, s$$, áp dụng bổ đề 4 ta có:

$$\deg(r\varphi_q - s) = r^2 \deg(\varphi_q) + s^2 \deg(-1) + rs(\deg(\varphi_q - 1) - \deg(\varphi_q) - \deg(-1))$$

Bởi vì $$\deg(-1) = 1$$ và $$\deg(\varphi_q) = q$$ nên:

$$\deg(r\varphi_q - s) = r^2 q + s^2 + rs(\deg(\varphi_q - 1) - q - 1)$$

Đặt $$a = -(\deg(\varphi_q - 1) - q - 1) = q + 1 - \#E(\mathbb{F}_q)$$, bởi vì $$\deg(r\varphi_q - s) \geqslant 0$$ suy ra $$r^2 q + s^2 - rsa \geqslant 0$$ hay với mọi $$r, s$$ ta có:

$$q\left(\frac{r}{s}\right)^2 - a\left(\frac{r}{s}\right) + 1 \geqslant 0$$

Do đó $$\Delta = a^2 - 4q \leqslant 0$$ hay là $$\lvert a\rvert \leqslant 2\sqrt{q}$$ cũng có nghĩa là $$\lvert q + 1 - \#E(\mathbb{F}_q)\rvert \leqslant 2\sqrt{q}$$ và đó là điều phải chứng minh.

Tham khảo thêm về cách tính số điểm trên đường cong $$E$$ có thể xem trong [20].

## Tài liệu tham khảo

[1] J. W. Bos, J. A. Halderman, N. Heninger, J. Moore, M. Naehrig, and E. Wustrow, “Elliptic Curve Cryptography in Practice,” *Financial Cryptography and Data Security*, vol. 8437, pp. 157–175, 2014.

[2] J. H. Silverman and J. T. Tate, *Rational Points on Elliptic Curves - Second Edition*. Springer, 2015.

[3] L. C. Washington, *Elliptic Curves Number Theory and Cryptography, Second Edition*. CRC Press, 2008.

[4] J. W. S. Cassels, *Lectures on Elliptic Curves*. University of Cambridge, 1991.

[5] S. Lang, *Elliptic Curves Diophantine Analysis*. Springer, 1978.

[6] C. Kenig, A. Ranicki, and M. Rockner, *Elliptic Curves A Computational Approach*. Walter de Gruyter GmbH & Co., 2003.

[7] H. Cohen and G. Frey, *Handbook of Elliptic and Hyperelliptic Curve Cryptography*. Chapman Hall/CRC, 2006.

[8] J. H. Silverman, *The Arithmetic of Elliptic Curves*. Springer, 2009.

[9] L. Berger, G. Bockle, L. D. M. Dimitrov, T. Dokchitser, and J. Voight, *Elliptic curves, Hilbert modular forms and Galois deformations*. Birkhauser, 2013.

[10] I. F. Blake, G. Seroussi, and N. P. Smart, *Advances in Elliptic Curve Cryptography*. Cambridge University Press, 2005.

[11] I. Connell, *Elliptic Curve Handbook*. McGill University, 1999.

[12] T. H. Otway, *Elliptic Hyperbolic Partial Differential Equations*. Springer, 2015.

[13] Dang Minh Tuan, “Che tao thiet bi VPN IPSec bang phan cung dau tien o Vietnam,” *Tap chi CNTT & TT*, no. 2, pp. 41–45, 2014.

[14] H. Lenstra, “Factoring Integers with Elliptic Curves,” *The Annals of Mathematics*, vol. 126, no. 3, pp. 649–673, 1987.

[15] V. S. Miller, “Use of elliptic curves in cryptography,” *CRYPTO ’85*, pp. 417–428, 1985.

[16] N. Koblitz, “Elliptic curve cryptosystem,” *Math.Comp*, vol. 48, no. 16, pp. 203–209, 1987.

[17] A. Enge, *Elliptic Curves and Their Applications to Cryptography*. Kluwer Academic Publishers, 2001.

[18] D. Hankerson, J. L. Hernandez, and A. Menezes, “Software Implementation of Elliptic Curve Cryptography over Binary Fields,” *CHES2000*, vol. 1965, pp. 243–267, 2000.

[19] D. Hankerson, A. Menezes, and S. Vanstone, *Guide to Elliptic Curve Cryptography*. Springer-Verlag, 2004.

[20] R. Schoof, “Elliptic Curves Over Finite Fields and the Computation of Square Roots,” *Mathematics of Computation*, pp. 483–495, 1985.

[21] I. Blake, G. Seroussi, and N. Smart, *Elliptic Curves in Cryptography*. Cambridge University Press, 1999.

[22] H. Cohen, *A Course in Computational Algebraic Number Theory*. Springer-Verlag, 1993.

[23] J. M. Pollard, “Monte Carlo Methods for Index Computations (mod p),” *Mathematics of Computation*, vol. 32, no. 143, pp. 918–924, 1978.

[24] S. C. Pohlig and M. E. Hellman, “An Improved Algorithm for Computing Logarithms over GF(p) and its Cryptographic Significance,” *IEEE Transactions on Information Theory*, vol. 24, pp. 106–110, 1978.

[25] A. J. Menezes, T. Okamoto, and S. A. Vanstone, “Reducing elliptic curve logarithms to logarithms in a finite field,” *IEEE Trans. Inform. Theory*, vol. 39, no. 5, pp. 1639–1646, 1993.

[26] C. Research, *Standards For Efficient Cryptography, SEC 1: Elliptic Curve Cryptography*. Certicom Corp, 2000.

[27] L. Gao, S. Shrivastava, and G. E. Sobelman, “Elliptic Curve Scalar Multiplier Design Using FPGAs,” *CHES’99*, vol. 1717, pp. 257–268, 1999.

[28] L. Laurie, M. Alfred, Q. Minghua, S. Jerry, and V. Scott, “An Efficient Protocol for Authenticated Key Agreement,” *Designs Codes and Cryptography*, vol. 28, no. 2, 1998.

[29] D. Johnson, A. Menezes, and S. Vanstone, “The Elliptic Curve Digital Signature Algorithm (ECDSA),” 2001.

[30] T. E. Gamal, “A Public Key Cryptosystem and a Signature Scheme Based on Discrete Logarithms,” *CRYPTO ’84*, vol. 196, pp. 10–18, 1985.

[31] NIST, *Digital Signature Standard (DSS) FIPS 186-4*. National Institute of Standards and Technology, 2013.

[32] J. Massey and J. Omura, “Method and apparatus for maintaining the privacy of digital messages conveyed by public transmission,” Jan. 28 1986, US Patent 4,567,600. [Online]. Available: `https://www.google.com/patents/US4567600`

[^1]: B. Cohen. (April 12, 2016) U.S. State Department Recommends Development of Blockchain and Distributed Ledgers to International Partners.
[^2]: (21/09/2015) Bitcoin chính thức được Mỹ công nhận là hàng hoá.
[^3]: (15/4/2016) `https://markets.blockchain.info/`
[^4]: Địa chỉ ví Bitcoin được tính dựa trên khóa công khai của ECC với hàm băm bảo mật có độ dài 256-bit SHA256 và thuật toán Base58Encode dùng để chuyển số thành dạng 56 ký tự, RIPEMD (RACE Integrity Primitives Evaluation Message Digest) là một họ hàm băm bảo mật khác: `Version = 1(byte)`, `KeyHash = Version + RIPEMD(SHA256(PublicKeyEC))`, `CheckSum = SHA256(SHA256(KeyHash))`, `BitcoinAddress = Base58Encode(KeyHash + CheckSum)`.
[^5]: Ghi chú: Các tác giả H. Cohen và G. Frey trong cuốn “Handbook of Elliptic and Hyperelliptic Curve Cryptography” [7] trình bày diễn giải về cách tính $$y_3$$ dựa trên sự đối xứng qua trục $$x$$ là không chính xác và thiếu rõ ràng đối với đường cong Elliptic dạng tổng quát, cách giải thích của người viết bằng cách giải phương trình bậc $$2$$ ở đây có thể coi là đúng đắn và rõ ràng hơn.
[^6]: Khi bắt đầu nghiên cứu về đường cong Elliptic, luôn có $$2$$ câu hỏi mà người viết không thể tìm thấy trong nhiều tài liệu kể cả những cuốn kinh điển về Elliptic: 1. Tại sao phải chọn $$\infty$$ làm điểm trung hòa. 2. Tại sao $$P_1 + P_2 = P_3$$ mà $$P_3$$ không nằm trên đường thẳng đi qua $$P_1, P_2$$ mà phải là điểm đối xứng của giao điểm qua trục $$x$$. Trong chuyên đề này cả $$2$$ câu hỏi đều đã được người viết lý giải một cách rõ ràng và đầy đủ.
