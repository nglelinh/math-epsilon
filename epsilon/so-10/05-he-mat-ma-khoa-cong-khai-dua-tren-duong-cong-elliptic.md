---
layout: epsilon_article
issue_slug: "so-10"
slug: "05-he-mat-ma-khoa-cong-khai-dua-tren-duong-cong-elliptic"
section: "Toán học ứng dụng"
title: "Hệ mật mã khóa công khai dựa trên đường cong Elliptic - Một số ứng dụng"
author: "Đặng Minh Tuấn"
pages: "33–45"
year: 2016
lang: vi
permalink: /epsilon/so-10/he-mat-ma-khoa-cong-khai-dua-tren-duong-cong-elliptic/
---

*Đặng Minh Tuấn (Vietkey)*

> **Tóm tắt:** Ở Epsilon số 9, chúng tôi đã giới thiệu tổng quan về hệ mật mã khóa công khai dựa trên đường cong Elliptic qua phần đầu của chuyên đề có cùng tên gọi của tác giả Đặng Minh Tuấn. Trong số này, Epsilon trân trọng giới thiệu phần tiếp theo (và cũng là phần kết) của loạt chuyên đề thông qua các ứng dụng của hệ mật mã khóa công khai dựa trên đường cong Elliptic.

## 1. Bài toán Logarithm rời rạc

**Định nghĩa 1.1.** *Bài toán Logarithm rời rạc trên đường cong Elliptic (ECDLP): Cho đường cong $$E$$ trên trường hữu hạn $$\mathbb{F}_q$$, điểm $$P \in E(\mathbb{F}_q)$$ với bậc $$n$$ ($$nP = O = \infty$$) và điểm $$Q \in E(\mathbb{F}_q)$$, tìm số nguyên $$k \in [0, n - 1]$$ sao cho $$Q = kP$$. Số nguyên $$k$$ được gọi là Logarithm rời rạc của $$Q$$ với cơ sở $$P$$, và thường được viết là $$k = \log_P Q$$.*

Bất kỳ một hệ mật khóa công khai nào cũng phải sử dụng một bài toán khó để xây dựng hàm một chiều. Ý nghĩa một chiều ở đây có nghĩa là tính thuận thì dễ (thuật toán giải trong thời gian đa thức) và tính ngược thì khó (thuật toán giải với thời gian không phải là đa thức – thường là hàm mũ hoặc nửa mũ). Các tham số của Hệ mật dựa trên đường cong Elliptic (ECC) cần phải được lựa chọn cẩn thận để tránh được các tấn công đối với bài toán ECDLP. Thuật toán vét cạn để giải bài toán ECDLP là lần lượt tính thử các điểm $$P, 2P, 3P, \dots$$ cho đến khi điểm mới tính được đúng bằng điểm $$Q$$. Trong trường hợp xấu nhất sẽ phải cần đến $$n$$ bước thử, trung bình thường là $$n/2$$ là đạt được điểm $$Q$$, do đó cần phải chọn $$n$$ đủ lớn để bài toán vét cạn là không khả thi ($$n \ge 2^{160}$$).

Thuật toán tốt nhất hiện nay để tấn công bài toán ECDLP là sự kết hợp của thuật toán Pohlig-Hellman và Pollard’s rho, thuật toán này có thời gian tính là $$O(\sqrt{p})$$, với $$p$$ là ước số nguyên tố lớn nhất của $$n$$, do đó phải chọn số $$n$$ sao cho nó chia hết cho số nguyên tố $$p$$ lớn nhất có $$\sqrt{p}$$ đủ lớn để giải bài toán này là không khả thi.

Trong phần tiếp theo, một số phương pháp tấn công bài toán Logarithm rời rạc sẽ được trình bày, đa số các phương pháp này có thể áp dụng được cho một nhóm bất kỳ. Chi tiết có thể tham khảo trong [3, 8, 21].

Cho $$G$$ là nhóm các điểm trên đường cong $$E$$. $$P, Q \in G$$ là các điểm trên đường cong $$E$$, chúng ta cần giải bài toán $$kP = Q$$, $$N$$ là bậc của $$G$$.

### 1.1. Phương pháp bước nhỏ, bước lớn

Phương pháp này do Shanks đề xuất và được H. Cohen mô tả trong [22].

**Thuật toán 1: Phương pháp bước nhỏ, bước lớn**

1. Chọn $$m \ge \sqrt{N}$$ và tính $$mP$$.
2. Tính và lưu trữ danh sách $$iP$$ với $$0 \le i < m$$.
3. Tính $$Q - jmP$$ với $$j = 0, 1, \dots, m - 1$$.
4. Nếu $$iP = Q - jmP$$ thì $$k = i + jm \pmod{N}$$.
5. Quay về bước 3.

Dễ dàng nhận thấy $$Q = iP + jmP$$ hay $$Q = (i + jm)P$$ từ đó $$k = i + jm$$. Điểm $$iP$$ được tính bằng cách cộng thêm $$P$$ vào $$(i - 1)P$$ và giá trị này được gọi là *bước nhỏ*. $$Q - jmP$$ được tính bằng cách cộng thêm $$-mP$$ vào $$Q - (j - 1)mP$$ và giá trị này được gọi là *bước lớn*.

### 1.2. Phương pháp Pollard’s $$\rho$$ và $$\lambda$$

Phương pháp này do Pollard đề xuất trong [23].

Định nghĩa hàm $$f : G \to G$$ một cách ngẫu nhiên $$P_{i+1} = f(P_i)$$ với $$P_0$$ cũng được chọn một cách ngẫu nhiên. Bởi vì $$G$$ là tập hữu hạn do đó sẽ có các chỉ số $$i_0 < j_0$$ mà $$P_{i_0} = P_{j_0}$$, từ đó ta có:

$$P_{i_0+1} = f(P_{i_0}) = f(P_{j_0}) = P_{j_0+1}$$

Tương tự sẽ có $$P_{i_0+l} = P_{j_0+l}$$ với $$l \ge 0$$, từ đó chuỗi $$P_i$$ là chuỗi tuần hoàn với chu kỳ là $$j_0 - i_0$$. Hàm biểu diễn chuỗi $$P_i$$ thường giống chữ cái Hi Lạp $$\rho$$ và đó là lý do tại sao phương pháp này có tên là phương pháp $$\rho$$.

Hàm $$f$$ được chọn như sau: Chia tập $$G$$ thành $$s$$ tập con không trùng nhau $$S_1, S_2, \dots, S_s$$ có kích thước tương đương nhau, $$s$$ thường được chọn là $$20$$, chọn $$2s$$ số ngẫu nhiên $$a_i, b_i \pmod{N}$$. Đặt:

$$M_i = a_i P + b_i Q$$

Và định nghĩa:

$$f(g) = g + M_i, \qquad g \in S_i$$

Biểu diễn $$P_j$$ dưới dạng $$P_j = u_j P + v_j Q$$, khi $$P_{i_0} = P_{j_0}$$ ta có:

$$u_{j_0} P + v_{j_0} Q = u_{i_0} P + v_{i_0} Q$$

$$(u_{i_0} - u_{j_0})P = (v_{j_0} - v_{i_0})Q$$

$$k = (v_{j_0} - v_{i_0})^{-1}(u_{i_0} - u_{j_0}) \pmod{N}$$

Phương pháp này cũng tương tự như phương pháp trên cần $$\sqrt{N}$$ bước, tuy nhiên không gian lưu trữ sẽ nhỏ hơn.

### 1.3. Phương pháp Pohlig-Hellman

Pohlig và Hellman đề xuất phương pháp này trong [24].

Nếu có thể phân tích bậc $$N$$ của $$G$$ thành các thừa số nguyên tố thì có thể viết:

$$N = \prod_i q_i^{e_i}$$

Ý tưởng của phương pháp này là tìm $$k \pmod{q_i^{e_i}}$$ với mỗi $$i$$, sau đó áp dụng định lý đồng dư Trung Hoa để tính $$k \pmod{N}$$. Coi $$q$$ là số nguyên tố và $$q^e$$ là lũy thừa $$e$$ của $$q$$ chia hết $$N$$, viết $$k$$ dưới dạng sau:

$$k = k_0 + k_1 q + k_2 q^2 + \cdots, \qquad 0 \le k_i < q$$

Lý giải thuật toán 2 như sau:

$$\begin{aligned}
\frac{N}{q} Q &= \frac{N}{q} (k_0 + k_1 q + \cdots) P \\
&= k_0 \frac{N}{q} P + (k_1 + k_2 q + \cdots) N P = k_0 \frac{N}{q} P
\end{aligned}$$

Bởi vì $$NP = \infty$$ và từ đây có thể tìm được $$k_0$$. Tiếp theo:

$$Q_1 = Q - k_0 P = (k_1 q + k_2 q^2 + \cdots) P$$

$$\begin{aligned}
\frac{N}{q^2} Q_1 &= \frac{N}{q} (k_1 + k_2 q + \cdots) P \\
&= k_1 \frac{N}{q} P + (k_2 + k_3 q + \cdots) N P = k_1 \frac{N}{q} P
\end{aligned}$$

Từ đó tìm được $$k_1$$, tương tự như vậy chúng ta sẽ tìm được $$k_2, k_3, \dots$$ Thuật toán sẽ dừng khi $$e = r + 1$$, khi đó $$N/q^{e+1}$$ không còn là số nguyên nữa và chúng ta không thể nhân $$Q_e$$ với một số hữu tỷ.

**Thuật toán 2: Phương pháp Pohlig-Hellman**

1. Tính $$T = \left\{ j \left(\frac{N}{q} P\right) \mid 0 \le j \le q - 1 \right\}$$.
2. Tính $$\frac{N}{q} Q$$. Đó là phần tử $$k_0 \left(\frac{N}{q} P\right)$$ của $$T$$.
3. Nếu $$e = 1$$ thì nhảy đến bước 15.
4. $$Q_1 \leftarrow Q - k_0 P$$.
5. Tính $$\frac{N}{q^2} Q_1$$. Đó là phần tử $$k_1 \left(\frac{N}{q} P\right)$$ của $$T$$.
6. Nếu $$e = 2$$ thì nhảy đến bước 15.
7. Lần lượt tính được các giá trị $$k_0, k_1, \dots, k_{r-1}$$ và $$Q_0, Q_1, \dots, Q_{r-1}$$.
8. $$Q_r \leftarrow Q_{r-1} - k_{r-1} q^{r-1} P$$.
9. Xác định $$k_r$$ sao cho $$\frac{N}{q^{r+1}} Q_r = k_r \left(\frac{N}{q} P\right)$$.
10. Nếu $$e = r + 1$$ thì $$k = k_0 + k_1 q + k_2 q^2 + \cdots + k_{e-1} q^{e-1} \pmod{q^e}$$ và dừng.
11. Ngược lại, quay về bước 7.

### 1.4. Phương pháp tấn công MOV

Tấn công MOV là tên viết tắt của các tác giả Menezes, Okamoto, và Vanstone [25], sử dụng cặp Weil để chuyển đổi bài toán Logarithm rời rạc trong $$E(\mathbb{F}_q)$$ thành bài toán Logarithm rời rạc trong $$\mathbb{F}_{q^m}^\times$$. Bởi vì giải bài toán Logarithm rời rạc trong trường hữu hạn sẽ dễ dàng và nhanh hơn giải Logarithm rời rạc trong nhóm các điểm trên đường cong Elliptic. Chọn $$m$$ sao cho:

$$E[N] \subseteq \mathbb{F}_{q^m}^\times$$

Bởi vì tất cả các điểm trong $$E[N]$$ đều có tọa độ trong $$\overline{\mathbb{F}}_q = \bigcup_{j \ge 1} \mathbb{F}_{q^j}$$, nên $$m$$ tồn tại. Theo định nghĩa về cặp Weil và các thuộc tính của cặp song tuyến tính:

$$\zeta_2 = e_N(Q, T_1) = e_N(kP, T_1) = e_N(P, T_1)^k = \zeta_1^k$$

**Thuật toán 3: Tấn công MOV**

1. Chọn điểm ngẫu nhiên $$T \in E(\mathbb{F}_{q^m})$$.
2. Tính bậc $$M$$ của $$T$$.
3. Cho $$d = \gcd(M, N)$$ và cho $$T_1 = (M/d)T$$ có nghĩa là $$T_1$$ có bậc là $$d$$, chia hết $$N$$, do đó $$T_1 \in E[N]$$.
4. Tính các cặp Weil $$\zeta_1 = e_N(P, T_1)$$ và $$\zeta_2 = e_N(Q, T_1)$$. Cả hai $$\zeta_1, \zeta_2 \in \mu_d \subseteq \mathbb{F}_{q^m}^\times$$.
5. Giải bài toán Logarithm rời rạc $$\zeta_2 = \zeta_1^k$$ trong $$\mathbb{F}_{q^m}^\times$$, sẽ tính được $$k \pmod{N}$$.
6. Lặp lại với điểm ngẫu nhiên $$T$$ cho đến khi bội số chung nhỏ nhất của các số $$d$$ là $$N$$, từ đó xác định được $$k \pmod{N}$$.

## 2. Tham số của hệ mật ECC

Các tham số của hệ mật ECC cần được lựa chọn kỹ càng để tránh các tấn công như MOV, trong quá trình lựa chọn hệ ECC cần phải đạt được một số tiêu chí được mô tả trong chuẩn [26].

**Định nghĩa 2.1.** Tham số hệ mật $$D = (q, FR, S, a, b, P, n, h)$$ là một tập hợp gồm:
1. Bậc của trường $$\mathbb{F}_q$$ là $$q$$.
2. Phương pháp biểu diễn trường $$FR$$ (*field representation*) được sử dụng cho các phần tử của $$\mathbb{F}_q$$.
3. $$S$$ là mầm được sử dụng trong trường đường cong Elliptic được tạo ra một cách ngẫu nhiên.
4. Hai hệ số $$a, b \in \mathbb{F}_q$$ được dùng để định nghĩa đường cong $$E$$ trên $$\mathbb{F}_q$$ (nghĩa là $$y^2 = x^3 + ax + b$$).
5. $$P$$ là một điểm có bậc nguyên tố $$n$$ và gọi là điểm cơ sở $$P = (x_P, y_P) \in E(\mathbb{F}_q)$$.
6. Đồng hệ số $$h = \#E(\mathbb{F}_q)/n$$.

## 3. Trao đổi khóa

Trong các mục còn lại, chuyên đề sẽ đề cập đến một số thuật toán ứng dụng trong trao đổi khóa, mã hóa và ký số cơ bản. Chuẩn do công ty Certicom xây dựng [26] mô tả chi tiết việc triển khai ứng dụng ECC. Tác giả D. Hankerson [18] phân tích việc triển khai ECC bằng phần mềm, trong khi đó tác giả L. Cao [27] phân tích thực hiện các giao thức cơ bản của ECC bằng phần cứng.

### 3.1. Trao đổi khóa Diffie–Hellman ECDH

Năm 1998, Laurie và cộng sự đề xuất giao thức trao đổi khóa dựa trên ECC [28]. Sau đó giao thức này đã được đưa vào các tiêu chuẩn ANSI X9.42, ANSI X9.63 và IEEE P1363.

Hai bên $$A$$ và $$B$$ cần tạo khóa phiên bí mật trao đổi trong một kênh truyền công khai, hai bên cùng thỏa thuận điểm cơ sở $$P$$ trên $$E$$. Bên $$A$$ tạo khóa bí mật $$d_A$$ và gửi giá trị $$d_A P$$ cho bên $$B$$, ngược lại bên $$B$$ tạo khóa bí mật $$d_B$$ nhân với $$P$$ sau đó gửi lại cho $$A$$. Khi đó khóa phiên của bên $$A$$ sẽ là $$K_A = d_A d_B P$$, và của bên $$B$$ sẽ là $$K_B = d_B d_A P$$. Dễ dàng nhận thấy $$K_A = K_B$$, khóa này chỉ riêng hai bên $$A$$ và $$B$$ có thể tính được. Xem sơ đồ dưới đây:

| Bên A | Trao đổi | Bên B |
| :--- | :---: | :--- |
| $$d_A$$ | $$\xrightarrow{\quad d_A P \quad}$$ | $$d_A P$$ |
| $$d_B P$$ | $$\xleftarrow{\quad d_B P \quad}$$ | $$d_B$$ |
| $$K_A = d_A d_B P$$ | | $$K_B = d_B d_A P$$ |

**Đánh giá bảo mật:** Để tìm được khóa chia sẻ $$K_A$$ hoặc $$K_B$$, Hacker buộc phải tìm được cả 2 khóa bí mật $$d_A, d_B$$, trong khi chỉ có thể bắt được thông tin trên đường truyền là $$d_A P$$ và $$d_B P$$, khi biết $$P$$, Hacker buộc phải giải bài toán Logarithm rời rạc $$d_A = \log_P(d_A P)$$ và $$d_B = \log_P(d_B P)$$ và đây là bài toán khó không giải được trong thời gian đa thức.

### 3.2. Tạo khóa bí mật chia sẻ ECMQV

Tên đầy đủ của giao thức là *Elliptic Curve Menezes-Qu-Vanstone*. Thuật toán đã được đưa vào trong các chuẩn ANSI X9.63, IEEE 1363-2000, và ISO/IEC 15946-3. Theo các tiêu chuẩn này điểm cơ sở được ký hiệu là $$G$$ thay vì là $$P$$ như thường gặp. Lược đồ này thường được sử dụng khi các bên $$A$$ và $$B$$ có cặp khóa công khai và bí mật cố định, tương ứng là $$(a, aG)$$ và $$(c, cG)$$. Bên $$A$$ sinh cặp số ngẫu nhiên $$(b, bG)$$ và bên $$B$$ tương ứng sinh cặp số ngẫu nhiên $$(d, dG)$$, và trao đổi 2 cặp này cho nhau giá trị $$bG$$ và $$dG$$. Kí hiệu hàm $$x : E \to \mathbb{N}$$, lấy giá trị $$x$$ của một điểm trên đường cong $$E$$.

**Thuật toán 4: Tạo khóa bí mật chia sẻ ECMQV**

- **INPUT:** Các tham số của hệ mật $$(K, E, q, h, G)$$, các số $$a, b, aG, bG, cG$$ và $$dG$$.
- **OUTPUT:** Khóa bí mật chia sẻ $$Q$$ (chia sẻ với đối tượng có khóa công khai $$cG$$).
1. $$n \leftarrow \lceil \log_2(\#K) \rceil / 2$$.
2. $$u \leftarrow (x(bG) \bmod 2^n) + 2^n$$.
3. $$s \leftarrow b + ua \pmod{q}$$.
4. $$v \leftarrow (x(dG) \bmod 2^n) + 2^n$$.
5. $$Q \leftarrow s(dG + v(cG))$$.
6. Nếu $$Q = \infty$$ thì quay lại bước 1.
7. Trả về khóa $$Q$$.

Bên $$B$$ có thể tính ra cùng số $$Q$$ bằng cách thay $$(a, b, c, d)$$ trong thuật toán trên bằng $$(c, d, a, b)$$. Bên $$A$$ sẽ có các giá trị $$u_A, v_A, s_A$$ và bên $$B$$ sẽ có $$u_B, v_B, s_B$$. Dễ dàng nhận thấy [10]:

$$u_A = v_B, \qquad u_B = v_A$$

$$Q_A = s_A(dG + v_A(cG)) = s_A(d + v_A c)G = s_A(d + u_B c)G = s_A s_B G$$

$$Q_B = s_B(bG + v_B(aG)) = s_B(b + v_B a)G = s_B(b + u_A a)G = s_B s_A G$$

$$Q_A = Q_B = Q$$

**Đánh giá bảo mật:** Để hack được khóa chia sẻ, Hacker cần phải tính được các giá trị $$a, b, c, d$$, muốn vậy Hacker phải giải các bài toán Logarithm rời rạc $$a = \log_G(aG)$$, $$b = \log_G(bG)$$, $$c = \log_G(cG)$$, $$d = \log_G(dG)$$. Đây là các bài toán khó không thể giải được trong thời gian đa thức.

## 4. Xác thực - chữ ký số

### 4.1. ECDSA (The Elliptic Curve Digital Signature Algorithm)

Năm 1999, ECDSA (*The Elliptic Curve Digital Signature Algorithm*) đã được phê duyệt thành tiêu chuẩn của ANSI (ANSI X9.62-1998 ECDSA, phiên bản mới nhất là X9.62-2005), năm 2000 ECDSA cũng được IEEE và NIST phê duyệt thành tiêu chuẩn FIPS PUB 186-4 (DSS - *Digital Signature Standard*), phiên bản mới nhất ban hành 7-2013. ISO năm 2002 cũng ban hành tiêu chuẩn ISO/IEC 15946-2:2002 trong đó có phần dành riêng về ECDSA. Mô tả chi tiết về ECDSA có thể tìm thấy trong [29].

Người ký sẽ chọn số $$d$$ làm khóa bí mật và tạo ra khóa công khai là $$Q = dP$$, sử dụng hàm băm $$H$$ để tạo ra giá trị tóm lược văn bản $$e$$ của văn bản $$m$$. Chữ ký số sẽ là cặp $$(r, s)$$ được tính theo thuật toán 5.

**Thuật toán 5: Sinh chữ ký số ECDSA**

- **INPUT:** Tham số $$D = (q, FR, S, a, b, P, n, h)$$, khóa bí mật $$d$$, thông điệp $$m$$.
- **OUTPUT:** Chữ ký số $$(r, s)$$.
1. Chọn ngẫu nhiên $$k \in [1, n - 1]$$.
2. $$R \leftarrow kP = (x_1, y_1)$$ và chuyển đổi $$\bar{x}_1 \leftarrow x_1$$.
3. $$r \leftarrow \bar{x}_1 \pmod{n}$$.
4. Nếu $$r = 0$$ thì nhảy đến bước 1.
5. $$e \leftarrow H(m)$$.
6. $$s \leftarrow k^{-1}(e + dr) \pmod{n}$$.
7. Nếu $$s = 0$$ thì nhảy đến bước 1.
8. Trả về $$(r, s)$$.

Người xác thực chữ ký nhận được văn bản $$m'$$ và chữ ký số $$(r, s)$$ của người ký, sẽ tính giá trị tóm lược $$e'$$ của văn bản nhận được là $$m'$$ và áp dụng thuật toán 6 để xác định sự phù hợp của chữ ký số với văn bản nhận được, từ đó có thể khẳng định văn bản có do đúng người ký ký hay có sự giả mạo từ người khác hoặc văn bản có bị sửa đổi hay bị lỗi do đường truyền hay không.

**Thuật toán 6: Xác thực chữ ký số ECDSA**

- **INPUT:** Tham số $$D = (q, FR, S, a, b, P, n, h)$$, khóa công khai $$Q = dP$$, thông điệp nhận được $$m'$$, chữ ký $$(r, s)$$.
- **OUTPUT:** Chữ ký hợp lệ hoặc không hợp lệ.
1. Kiểm tra $$r$$ và $$s$$ có phải là những số nguyên nằm trong khoảng $$[1, n - 1]$$. Nếu không trả về `"Chữ ký không hợp lệ"`.
2. $$e' \leftarrow H(m')$$.
3. $$w \leftarrow s^{-1} \pmod{n}$$.
4. $$u_1 \leftarrow e'w \pmod{n}$$ và $$u_2 \leftarrow rw \pmod{n}$$.
5. $$R' \leftarrow u_1 P + u_2 Q$$.
6. Nếu $$R' = \infty$$ thì trả về `"Chữ ký không hợp lệ"`.
7. Chuyển đổi $$x_1$$ của $$R' \to$$ số nguyên $$\bar{x}_1$$.
8. $$r' \leftarrow \bar{x}_1 \pmod{n}$$.
9. Nếu $$r' = r$$ thì trả về `"Chữ ký hợp lệ"`, ngược lại trả về `"Chữ ký không hợp lệ"`.

**Chứng minh tính đúng đắn của thuật toán:** cần phải chứng minh rằng nếu $$m' = m$$ hay $$e = e'$$ thì $$r' = r$$. Thực vậy:

$$w = s^{-1} = k(e + dr)^{-1}$$

$$R' = u_1 P + u_2 Q = (u_1 + u_2 d)P = (e' + rd)wP = (e' + rd)s^{-1} P = k(e' + rd)(e + rd)^{-1} P$$

Nếu $$e = e'$$ ta sẽ có $$R' = k(e + rd)(e + rd)^{-1} P = kP = R$$ là điều cần phải chứng minh.

**Đánh giá bảo mật:** Để giả mạo được chữ ký, Hacker cần phải tìm được giá trị $$k$$ và khóa bí mật $$d$$, để tìm được 2 giá trị này Hacker buộc phải giải 2 bài toán Logarithm rời rạc $$k = \log_P R$$ và $$d = \log_P Q$$ và đây đều là 2 bài toán khó, chưa giải được trong thời gian đa thức.

### 4.2. Chữ ký số ElGamal

Dựa trên lược đồ ký số do ElGamal đề xuất năm 1984 [30], phiên bản sửa đổi đã được đưa vào thành chuẩn về chữ ký số DSS (*Digital Signature Standard*) trong FIPS 186 [31].

Định nghĩa hàm $$f$$ như sau:

$$f : E(\mathbb{F}_q) \to \mathbb{Z}$$

Có thể chọn hàm $$f(x, y) = x$$, trong đó $$x$$ là số nguyên $$0 \le x < q$$. Cặp khóa bí mật và công khai của người ký là $$(x, Y) \mid Y = xP$$. $$N$$ là bậc của điểm $$P$$ thường là số nguyên tố lớn.

**Thuật toán 7: Sinh chữ ký số ElGamal**

- **INPUT:** Khóa bí mật $$x$$, thông điệp $$m$$.
- **OUTPUT:** Chữ ký số $$(R, s)$$.
1. Chọn ngẫu nhiên $$k \in [1, n - 1]$$.
2. $$R \leftarrow kP$$.
3. $$s = k^{-1}(m - xf(R))$$.
4. Trả về $$(R, s)$$.

**Thuật toán 8: Xác thực chữ ký số ElGamal**

- **INPUT:** Khóa công khai $$Y = xP$$, thông điệp nhận được $$m'$$, chữ ký $$(R, s)$$.
- **OUTPUT:** Chữ ký hợp lệ hoặc không hợp lệ.
1. Tính $$V_1 = f(R)Y + sR$$.
2. Tính $$V_2 = m'P$$.
3. Nếu $$V_1 = V_2$$ thì trả về `"Chữ ký hợp lệ"`, ngược lại trả về `"Chữ ký không hợp lệ"`.

**Chứng minh tính đúng đắn của thuật toán:** khi $$m' = m$$:

$$V_1 = f(R)Y + sR = f(R)xP + k^{-1}(m - xf(R))R = mP = m'P = V_2$$

**Đánh giá bảo mật:** Muốn giả mạo chữ ký số, Hacker buộc phải tính được $$s$$, để tính được $$s$$ buộc phải tính được $$k$$ và khóa bí mật $$x$$, để tính được 2 giá trị này Hacker buộc phải giải bài toán Logarithm rời rạc $$k = \log_P R$$ và $$x = \log_P Y$$, là 2 bài toán không giải được trong thời gian đa thức.

## 5. Mã hóa - Giải mã

### 5.1. Mã hóa Massey-Omura

Massey-Omura là hai tác giả đề xuất lược đồ mã hóa được mô tả trong Patent [32] vào năm 1986. Lược đồ mã hóa này ít được sử dụng trong thực tế nhưng nó có ý nghĩa về mặt lịch sử.

| Bên A | Trao đổi | Bên B |
| :--- | :---: | :--- |
| Biểu diễn thông điệp như $$M \in E(\mathbb{F}_q)$$<br>Chọn $$m_A \mid \gcd(m_A, N) = 1$$<br>$$M_1 = m_A M$$ | $$\xrightarrow{\quad M_1 \quad}$$ | $$M_1$$ |
| $$M_2$$ | $$\xleftarrow{\quad M_2 \quad}$$ | Chọn $$m_B \mid \gcd(m_B, N) = 1$$<br>$$M_2 = m_B M_1$$ |
| Tính $$m_A^{-1} \in \mathbb{Z}_N$$<br>$$M_3 = m_A^{-1} M_2$$ | $$\xrightarrow{\quad M_3 \quad}$$ | $$M_3$$<br>$$M = m_B^{-1} M_3$$ |

Dễ dàng nhận thấy:

$$m_B^{-1} m_A^{-1} m_B m_A M = M$$

**Đánh giá bảo mật:** Muốn phá khóa trong lược đồ này, Hacker phải tìm được giá trị $$m_A, m_B$$, để tìm được các giá trị này Hacker phải lần lượt giải 2 bài toán Logarithm rời rạc $$m_A = \log_M M_1$$ và $$m_B = \log_{M_1} M_2$$, và đây là 2 bài toán chưa giải được trong thời gian đa thức.

### 5.2. Mã hóa ElGamal

Trên cơ sở hệ mật ElGamal [30], lược đồ mã hóa được phát biểu như sau:

| Bên A | Trao đổi | Bên B |
| :--- | :---: | :--- |
| Thông điệp $$M \in E(\mathbb{F}_q)$$<br>Chọn $$k$$, tính $$M_1 = kP$$<br>Tính $$M_2 = M + kY_B$$ | $$\xrightarrow{\quad M_1, M_2 \quad}$$ | Chọn cặp khóa $$(x_B, Y_B) \mid Y_B = x_B P$$<br>$$M_1, M_2$$<br>$$M = M_2 - x_B M_1$$ |

**Chứng minh tính đúng đắn của lược đồ mã hóa:**

$$M = M_2 - x_B M_1 = M + kY_B - x_B M_1 = M + k(x_B P) - x_B(kP) = M$$

**Đánh giá bảo mật:** Để giải mã được văn bản $$M$$, Hacker buộc phải tìm được $$k$$ và $$x_B$$, do đó Hacker cần phải giải 2 bài toán Logarithm rời rạc $$k = \log_P M_1$$ và $$x_B = \log_P Y_B$$, và đây là 2 bài toán khó.

### 5.3. Mã hóa ECIES (The Elliptic Curve Integrated Encryption System)

ECIES do Bellare và Rogaway đề xuất và là một biến thể của mã hóa dùng hệ mật ElGamal, sau đó thuật toán này đã được đưa vào các chuẩn ANSI X9.63 và ISO/IEC 15946-3, IEEE P1363a và [26].

Tham số $$D = (q, FR, S, a, b, P, n, h)$$ được chọn tương tự như với ECDSA. Ở đây cần lựa chọn thêm các hàm mã hóa/giải mã đối xứng ký hiệu là $$E_k(m)$$ và $$D_k(c)$$. Trong đó $$m$$ là bản rõ cần mã hóa, $$c$$ là bản đã được mã. Thuật toán mã hóa đối xứng được chọn ở đây để phục vụ quá trình mã hóa/giải mã được dễ dàng hơn và nhanh hơn so với các thuật toán bất đối xứng. Ngoài ra thay vì sử dụng hàm băm đơn giản, ECIES sẽ sử dụng hai hàm băm sau:
- Message authentication code $$MAC_k(c)$$:

$$MAC : \{0, 1\}^n \times \{0, 1\}^* \longrightarrow \{0, 1\}^n$$

- Key derivation function $$KD(T, l)$$:

$$KD : E \times \mathbb{N} \longrightarrow \{0, 1\}^*$$

$$l$$ là độ dài khóa $$(k_1 \Vert k_2)$$. $$\{0, 1\}$$ là chuỗi bit có giá trị 0, 1 có độ dài $$n$$ hoặc không xác định (*).

Người nhận có cặp khóa công khai/bí mật là $$(Y, x)$$ trong đó $$Y = xP$$.

**Thuật toán 9: Mã hóa ECIES**

- **INPUT:** Văn bản cần mã hóa $$m$$, khóa công khai $$Y$$.
- **OUTPUT:** Văn bản đã được mã hóa $$(U, c, r)$$.
1. Chọn $$k \in [1, q - 1]$$.
2. $$U \leftarrow kP$$.
3. $$T \leftarrow kY$$.
4. $$(k_1 \Vert k_2) \leftarrow KD(T, l)$$.
5. Mã hóa văn bản, $$c \leftarrow E_{k_1}(m)$$.
6. Tính giá trị $$MAC$$ cho văn bản mã hóa $$r = MAC_{k_2}(c)$$.
7. Trả về $$(U, c, r)$$.

Bên giải mã sẽ nhận được tập hợp $$(U, c, r)$$ gồm các thành phần sau:
- $$U$$ cần thiết để tính khóa phiên Diffie–Hellman $$T$$.
- $$c$$ là bản đã được mã hóa.
- $$r$$ được dùng để xác thực mã văn bản.

**Thuật toán 10: Giải mã ECIES**

- **INPUT:** Văn bản mã hóa $$U, c, r$$, khóa bí mật $$x$$.
- **OUTPUT:** Văn bản đã giải mã $$m$$ hoặc thông báo “văn bản mã không hợp lệ”.
1. $$T \leftarrow xU$$.
2. $$(k_1 \Vert k_2) \leftarrow KD(T, l)$$.
3. Giải mã văn bản, $$m \leftarrow D_{k_1}(c)$$.
4. Nếu $$r \neq MAC_{k_2}(c)$$ thì xuất thông báo “văn bản mã không hợp lệ”.
5. Trả về văn bản đã được giải mã $$m$$.

Khóa phiên $$T$$ sau khi được tính trong phần giải mã sẽ có giá trị giống như trong phần mã hóa. Thực vậy:

$$T_{\text{Decryption}} = xU = x(kP) = k(xP) = kY = T_{\text{Encryption}}$$

**Đánh giá bảo mật:** Để phá khóa được lược đồ này Hacker cần phải tìm được khóa bí mật $$x$$ hoặc giá trị $$k$$ bằng cách giải bài toán $$x = \log_P Y$$ hoặc $$k = \log_P U$$, và đây là 2 bài toán khó chưa giải được trong thời gian đa thức.

Một số thuật toán và giao thức khác sử dụng đường cong Elliptic ứng dụng trong mật mã có thể xem thêm trong [10, 21]. Tài liệu *“Guide to Elliptic Curve Cryptography”* [19] với rất nhiều thuật toán chi tiết có thể coi là cẩm nang để triển khai cho những bài toán ứng dụng cụ thể của ECC.

## Tài liệu

[1] J. W. Bos, J. A. Halderman, N. Heninger, J. Moore, M. Naehrig, and E. Wustrow, “Elliptic Curve Cryptography in Practice,” *Financial Cryptography and Data Security*, vol. 8437, pp. 157–175, 2014.

[2] J. H. Silverman and J. T. Tate, *Rational Points on Elliptic Curves - Second Edition*. Springer, 2015.

[3] L. C. Washington, *Elliptic Curves Number Theory and Cryptography*, Second Edition. CRC Press, 2008.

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

[14] H. Lenstra., “Factoring Integers with Elliptic Curves,” *The Annals of Mathematics*, vol. 126, no. 3, pp. 649–673, 1987.

[15] V. S. Miller, “Use of elliptic curves in cryptography,” *CRYPTO ’85*, pp. 417–428, 1985.

[16] N. Koblitz, “Elliptic curve cryptosystem,” *Math. Comp*, vol. 48, no. 16, pp. 203–209, 1987.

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

[32] J. Massey and J. Omura, “Method and apparatus for maintaining the privacy of digital messages conveyed by public transmission,” Jan. 28, 1986, US Patent 4,567,600. [Online]. Available: `https://www.google.com/patents/US4567600`
