---
layout: epsilon_article
issue_slug: "so-21"
slug: "02-tu-bai-toan-tong-binh-phuong-toi-ly-thuyet-pho"
section: "Toán học thường thức"
title: "Từ bài toán tổng bình phương tới lý thuyết phổ"
author: "Phan Thành Nam"
pages: "6–21"
year: 2022
lang: vi
permalink: /epsilon/so-21/tu-bai-toan-tong-binh-phuong-toi-ly-thuyet-pho/
---

*Phan Thành Nam (Đại học Munich, Đức)*

## Giới thiệu

Bài viết này sẽ trình bày mối quan hệ từ một bài toán phổ thông quen thuộc (phân tích một số thành tổng hai bình phương) tới một số bài toán mở quan trọng trong lý thuyết phổ (giả thuyết Pólya và giả thuyết Lieb–Thirring).

## 1. Bài toán phân tích tổng bình phương

Chúng ta bắt đầu với một bài toán số học quen thuộc.

**Bài toán 1 (Phân tích tổng bình phương).** Tìm tất cả các số nguyên dương $$n$$ có thể viết thành tổng của hai bình phương, tức là phương trình

$$n = x^2 + y^2$$

có nghiệm nguyên $$x, y \in \mathbb{Z}$$.

**Lời giải tóm tắt.** Trước hết, ta nhận xét rằng nếu $$x$$ là số nguyên, thì $$x^2 \equiv 0, 1 \pmod{4}$$, tức là $$x^2$$ chia $$4$$ dư $$0$$ hoặc $$1$$. Do đó, nếu $$n = x^2 + y^2$$ với $$x, y \in \mathbb{Z}$$, thì $$n \equiv 0, 1, 2 \pmod{4}$$.

Hệ quả là ta có thể loại trừ tất cả các số $$n \equiv 3 \pmod{4}$$. Nói riêng, nếu $$n = p^\alpha$$ với $$p$$ là một số nguyên tố $$\equiv 3 \pmod{4}$$, thì số mũ $$\alpha$$ phải chẵn.

Tổng quát hơn, nếu trong phân tích thừa số nguyên tố của $$n$$ có chứa $$p^\alpha$$ với $$p$$ là một số nguyên tố $$\equiv 3 \pmod{4}$$, thì số mũ $$\alpha$$ phải chẵn. Điều này có thể chứng minh từ:

**Bổ đề.** Nếu $$p$$ là một số nguyên tố $$\equiv 3 \pmod{4}$$ và $$n = x^2 + y^2$$ chia hết cho $$p$$, thì cả $$x$$ và $$y$$ đều chia hết cho $$p$$.

*Chứng minh bổ đề.* Bạn đọc có thể tự chứng minh bằng cách dùng định lý nhỏ của Fermat ($$a^p \equiv a \pmod{p}$$ với mọi $$a \in \mathbb{Z}$$).

Tóm lại điều kiện cần để viết $$n = x^2 + y^2$$ với $$x, y \in \mathbb{Z}$$ là ta có phân tích thừa số nguyên tố

$$n = 2^k \prod_p p^{2\alpha_p} \prod_q q^{\beta_q} \tag{1}$$

với các số nguyên tố $$p \equiv 3 \pmod{4}$$, $$q \equiv 1 \pmod{4}$$ và các số mũ $$k, \alpha_p, \beta_q \in \{0, 1, 2, \dots\}$$ tuỳ ý.

Ngược lại, (1) cũng chính là điều kiện đủ để viết $$n = x^2 + y^2$$ với $$x, y \in \mathbb{Z}$$. Thật vậy, vì $$\prod_p p^{2\alpha_p}$$ là một số chính phương, nên ta chỉ cần xét $$n = 2^k \prod_q q^{\beta_q}$$ với các số nguyên tố $$q \equiv 1 \pmod{4}$$. Từ đẳng thức Diophantus

$$(a^2 + b^2)(c^2 + d^2) = (ac + bd)^2 + (ad - bc)^2$$

ta có thể quy về hai trường hợp cơ bản: $$n = 2$$ và $$n = q$$ là một số nguyên tố $$\equiv 1 \pmod{4}$$. Rõ ràng $$2 = 1^2 + 1^2$$. Trong trường hợp còn lại ta có:

**Định lý (Girard–Fermat).** Nếu $$q$$ là một số nguyên tố $$\equiv 1 \pmod{4}$$, thì $$q = x^2 + y^2$$ với $$x, y \in \mathbb{Z}$$.

Tóm lại, (1) là điều kiện cần và đủ để một số có thể viết thành tổng của hai bình phương.

Chúng ta vẫn cần phải chứng minh định lý Girard–Fermat. Kết quả này được Girard phát biểu đầu tiên vào năm 1625 [1]. Sau đó trong một bức thư gửi Mersenne cuối năm 1640, Fermat nêu ra một phát biểu tổng quát, bao gồm cả số cách biểu diễn $$q^\beta = x^2 + y^2$$, nên kết quả này cũng được gọi là "Định lý Giáng sinh" của Fermat. Theo thường lệ, Fermat không cung cấp bất cứ chứng minh nào. Ngày nay có hơn 50 chứng minh khác nhau cho định lý này. Năm 1749, Euler đưa ra chứng minh đầu tiên bằng kỹ thuật lùi vô hạn trong một lá thư viết cho Goldbach. Năm 1775, Lagrange đưa ra một chứng minh khác dựa trên việc nghiên cứu các dạng toàn phương. Ông sử dụng kết quả cơ bản sau đây:

**Bổ đề (Lagrange).** Nếu $$q$$ là một số nguyên tố $$\equiv 1 \pmod{4}$$, thì tồn tại một số nguyên $$a$$ sao cho $$a^2 + 1$$ chia hết cho $$q$$.

*Chứng minh bổ đề.* Ta có thể chọn $$a = ((q - 1)/2)!$$ và dùng định lý Wilson $$a^2 \equiv (q - 1)! \equiv -1 \pmod{q}$$.

Dưới đây chúng ta sẽ kết hợp Bổ đề Lagrange với các ý tưởng hình học để chứng minh định lý Girard–Fermat. Một kết quả rất hữu ích là định lý Minkowski cho các lưới.

**Định nghĩa.** Xét $$(e_i)_{i=1}^d$$ là một cơ sở tuyến tính của $$\mathbb{R}^d$$, tức là $$\mathbb{R}^d = \left\{\sum_{i=1}^d x_i e_i \mid x_i \in \mathbb{R}\right\}$$. Khi đó lưới sinh bởi $$(e_i)_{i=1}^d$$ là

$$\Lambda = \left\{\sum_{i=1}^d m_i e_i \mid m_1, \dots, m_d \in \mathbb{Z}\right\}.$$

Chú ý rằng hai cơ sở khác nhau có thể sinh cùng một lưới $$\Lambda$$. Tuy nhiên định thức $$\det \Lambda = \det\bigl((e_i \cdot e_j)_{i,j=1}^d\bigr)$$ luôn độc lập với cách chọn cơ sở.

**Định lý (Minkowski).** Xét $$\Lambda$$ là một lưới trong $$\mathbb{R}^d$$ và $$\Omega$$ là một tập lồi, bị chặn, đối xứng tâm sao cho

$$\operatorname{Vol}(\Omega) > 2^d \det \Lambda.$$

Khi đó $$\Omega \cap \Lambda$$ chứa ít nhất một điểm khác $$0$$.

*Chứng minh.* Ta xét trường hợp $$\Lambda = \mathbb{Z}^d$$ ($$\det \Lambda = 1$$), trường hợp tổng quát có thể chứng minh bằng ý tưởng tương tự. Giả sử phản chứng $$\Omega \cap \Lambda = \{0\}$$. Đặt $$A = \frac{1}{2}\Omega = \{\frac{1}{2}x \mid x \in \Omega\}$$. Khi đó các tập hợp $$A + x$$ luôn rời nhau với $$x \in \mathbb{Z}^d$$ khác nhau. Lấy $$D$$ là đường kính của $$A$$ và $$N \ge D$$, ta có

$$\bigcup_{x \in \mathbb{Z}^d \cap [-N, N]^d} (A + x) \subset [-(N + D), N + D]^d.$$

Lấy thể tích hai vế ta thu được

$$(2N)^d \operatorname{Vol}(A) \le (2(N + D))^d.$$

Chia hai vế cho $$(2N)^d$$ và lấy $$N \to \infty$$ ta thu được $$1 \ge \operatorname{Vol}(A) = 2^{-d} \operatorname{Vol}(\Omega)$$, mâu thuẫn với giả thiết $$\operatorname{Vol}(\Omega) > 2^d \det \Lambda$$.

Bây giờ ta có thể kết luận:

*Chứng minh định lý Girard–Fermat.* Xét một số nguyên tố $$q \equiv 1 \pmod{4}$$. Theo bổ đề Lagrange, tồn tại số nguyên $$a$$ sao cho $$a^2 + 1$$ chia hết cho $$q$$. Xét lưới $$\Lambda \subset \mathbb{R}^2$$ sinh bởi $$z_1 = (1, a)$$ và $$z_2 = (0, q)$$. Ta có $$\det \Lambda = q$$. Tập hợp

$$\Omega = \{(x, y) \in \mathbb{R}^2 \mid x^2 + y^2 < 2q\}$$

lồi, bị chặn, đối xứng tâm, và có

$$\operatorname{Vol}(\Omega) = 2\pi q > 4q = 2^2 \det \Lambda.$$

Do đó, theo định lý Minkowski tồn tại $$(0, 0) \neq (x, y) \in \Omega \cap \Lambda$$, tức là $$(x, y) = m_1 z_1 + m_2 z_2 = (m_1, am_1 + qm_2)$$ với $$m_1, m_2 \in \mathbb{Z}$$ và

$$2q > x^2 + y^2 = m_1^2 + (am_1 + qm_2)^2 \equiv m_1^2(1 + a^2) \equiv 0 \pmod{q}.$$

Vậy ta kết luận $$q = x^2 + y^2 = m_1^2 + (am_1 + qm_2)^2$$, tức là $$q$$ có thể viết thành tổng của hai bình phương.

Một hệ quả quan trọng của định lý Minkowski là:

**Định lý (Bất đẳng thức Minkowski cho vector ngắn nhất).** Với mọi lưới bất kỳ $$\Lambda \subset \mathbb{R}^d$$, tồn tại một vector $$x \in \Lambda \setminus \{0\}$$ thoả mãn $$\lVert x \rVert_\infty \le \lvert \det \Lambda \rvert^{1/d}$$. Ở đây ta dùng chuẩn $$\lVert x \rVert_\infty = \max(\lvert x_1 \rvert, \dots, \lvert x_d \rvert)$$ với $$x = (x_1, \dots, x_d) \in \mathbb{R}^d$$.

*Chứng minh.* Ta có thể áp dụng định lý Minkowski với $$\Omega = \{y : \|y\|_\infty < \ell\}$$ và $$\ell = \min\{\|x\|_\infty \mid x \in \Lambda \setminus \{0\}\}$$.

Trong chứng minh định lý Girard–Fermat bên trên, ta có thể chọn $$(x, y)$$ là vector (khác $$0$$) ngắn nhất trên $$\Lambda = \Lambda(z_1, z_2)$$. Trong thực tế, vector ngắn nhất này có thể tính được rất hiệu quả nhờ thuật toán tìm cơ sở giản lược trên lưới của Lenstra–Lenstra–Lovász (LLL). Bạn đọc hứng thú về thuật toán LLL và các ứng dụng trong lý thuyết mật mã có thể xem thêm ở [2].

## 2. Bài toán hình tròn Gauss

Số nghiệm nguyên của phương trình $$x^2 + y^2 = n$$ thường được ký hiệu là $$r_2(n)$$. Từ bài toán phân tích tổng bình phương, ta biết rằng $$r_2(n) > 0$$ khi và chỉ khi $$n$$ có dạng phân tích thừa số nguyên tố như (1), tức là

$$n = 2^k \prod_p p^{2\alpha_p} \prod_q q^{\beta_q}$$

với các số nguyên tố $$p \equiv 3 \pmod{4}$$ và $$q \equiv 1 \pmod{4}$$. Hơn nữa, ta có công thức Jacobi [3]

$$r_2(n) = 4 \prod_q (1 + \beta_q). \tag{2}$$

**Bài tập.** Chứng minh rằng với mọi $$\varepsilon > 0$$ ta có $$r_2(n) \le O(n^\varepsilon)$$ khi $$n \to \infty$$.

Dưới ngôn ngữ hình học, ta thấy rằng $$r_2(n)$$ là lời giải cho bài toán sau (với $$R = \sqrt{n}$$).

**Bài toán 1'.** Có bao nhiêu điểm nguyên nằm trên đường tròn bán kính $$R$$?

Tương tự, ta có bài toán hình tròn của Gauss.

**Bài toán 2 (Gauss).** Có bao nhiêu điểm nguyên nằm trong hình tròn bán kính $$R$$?

Với mỗi $$R > 0$$, lời giải cho bài toán 2 có thể tính một cách chính xác là

$$S(R) = \sum_{n=0}^{R^2} r_2(n).$$

Dưới đây chúng ta quan tâm về dáng điệu tiệm cận của $$S(R)$$ khi $$R \to \infty$$. Vì $$S(R)$$ xấp xỉ bằng $$\pi R^2$$, diện tích của hình tròn bán kính $$R$$, nên đại lượng cần quan sát là sai số

$$E(R) = S(R) - \pi R^2.$$

Gauss chứng minh rằng $$\lvert E(R) \rvert \le O(R)$$. Điều này không quá ngạc nhiên, vì $$O(R)$$ là độ lớn của chu vi hình tròn bán kính $$R$$. Điều đáng ngạc nhiên là $$E(R)$$ thực sự nhỏ hơn nhiều.

**Giả thuyết.** Với mọi $$\varepsilon > 0$$ ta có $$\lvert E(R) \rvert \le O(R^{1/2+\varepsilon})$$ khi $$R \to \infty$$.

Ở đây số mũ $$1/2 + \varepsilon$$ là tối ưu vì Hardy chứng minh năm 1915 rằng $$\lvert E(R) \rvert \notin O(R^{1/2}\log R)$$. Kết quả tốt nhất hiện nay là của Huxley [5]

$$|E(R)| \le O\bigl(R^\theta (\log R)^{2{,}26}\bigr), \quad \theta = \frac{131}{208} = 0{,}6289\dots$$

Dưới đây, chúng ta sẽ chứng minh rằng $$\lvert E(R) \rvert \le O(R^{2/3})$$ bằng công thức tổng Poisson. Đây là một ứng dụng rất thú vị của biến đổi Fourier.

**Định nghĩa (Biến đổi Fourier).** Với mỗi hàm số $$f \in L^1(\mathbb{R}^d)$$ ta định nghĩa

$$\widehat{f}(k) = \int_{\mathbb{R}^d} e^{-2\pi i k \cdot x} f(x)\, \mathrm{d}x$$

trong đó $$i^2 = -1$$ và $$k \cdot x = \sum_{j=1}^d k_j x_j$$ với $$k = (k_j)$$, $$x = (x_j)$$.

**Định lý (Công thức tổng Poisson).** Nếu $$f \in C_c^\infty(\mathbb{R}^d)$$, ta có

$$\sum_{x \in \mathbb{Z}^d} f(x) = \sum_{k \in \mathbb{Z}^d} \widehat{f}(k).$$

*Chứng minh.* Vì hàm số $$F : \mathbb{R}^d \to \mathbb{C}$$,

$$F(x) = \sum_{y \in \mathbb{Z}^d} f(x + y),$$

là một hàm tuần hoàn (chu kỳ $$1$$), ta có thể viết dưới dạng chuỗi Fourier

$$F(x) = \sum_{k \in \mathbb{Z}^d} a_k e^{2\pi i k \cdot x}$$

trong đó

$$a_k = \int_{[0, 1]^d} F(x) e^{-2\pi i k \cdot x}\,\mathrm{d}x = \sum_{y \in \mathbb{Z}^d} \int_{[0, 1]^d} f(x + y) e^{-2\pi i k \cdot x}\,\mathrm{d}x = \sum_{y \in \mathbb{Z}^d} \int_{y + [0, 1]^d} f(x) e^{-2\pi i k \cdot x}\,\mathrm{d}x = \int_{\mathbb{R}^d} f(x) e^{-2\pi i k \cdot x}\,\mathrm{d}x = \widehat{f}(k).$$

Do đó

$$\sum_{y \in \mathbb{Z}^d} f(x + y) = F(x) = \sum_{k \in \mathbb{Z}^d} \widehat{f}(k) e^{2\pi i k \cdot x}.$$

Nói riêng, chọn $$x = 0$$ ta có điều phải chứng minh.

Chú ý là trong chứng minh bên trên, công thức

$$\mathbb{1}_{[0, 1]^d} F(x) = \sum_{k \in \mathbb{Z}^d} \widehat{f}(k) e^{2\pi i k \cdot x}$$

ban đầu được suy ra từ đẳng thức Parseval trong $$L^2([0, 1]^d)$$, do đó về mặt nguyên tắc nó đúng hầu hết từng điểm. Tuy nhiên, thực ra nó đúng với mọi điểm vì các hàm số cả hai vế đều liên tục và được nối rộng bằng tính tuần hoàn. Do đó, điều kiện mấu chốt để công thức tổng Poisson đúng là $$F$$ và $$\sum_{k \in \mathbb{Z}^d} \widehat{f}(k) e^{2\pi i k \cdot x}$$ đều liên tục. Các điều kiện này thoả mãn chẳng hạn khi $$f \in C_c^\infty(\mathbb{R}^d)$$ (khi đó $$\widehat{f}(k)$$ giảm nhanh hơn mọi đa thức khi $$\lvert k \rvert \to \infty$$).

Bây giờ chúng ta có thể chứng minh:

**Định lý.** Xét $$S(R)$$ là số điểm nguyên nằm trong $$B_R(0) \subset \mathbb{R}^2$$. Ta có

$$|E(R)| = |S(R) - \pi R^2| \le O(R^{2/3}), \quad R \to \infty.$$

*Chứng minh của Hugh Montgomery.* **Bước 1.** Chú ý rằng

$$S(R) = \sum_{x \in \mathbb{Z}^2} \mathbb{1}_{B_R(0)}(x).$$

Để sử dụng công thức Poisson, ta sẽ thay hàm đặc trưng $$\mathbb{1}_{B_R(0)}$$ bởi các hàm trơn. Xét một hàm trơn đối xứng

$$0 \le \varphi_1 \in C_c^\infty(B_1(0)), \quad \int_{\mathbb{R}^d} \varphi_1 = 1$$

và định nghĩa với tham số $$1 \gg h > 0$$ và $$r > 0$$,

$$\varphi_h(x) = h^{-2}\varphi_1(x/h), \quad f_r(x) = \varphi_h * \mathbb{1}_{B_r(0)}(x) = \int_{B_r(0)} \varphi_h(x - y)\,\mathrm{d}y.$$

Khi đó $$f_r \in C_c^\infty$$ và ta có thể dùng công thức tổng Poisson

$$\widetilde{S}(r) := \sum_{x \in \mathbb{Z}^2} f_r(x) = \sum_{k \in \mathbb{Z}^2} \widehat{f_r}(k).$$

Hơn nữa

$$f_{R-h} \le \mathbb{1}_{B_R(0)} \le f_{R+h} \implies \widetilde{S}(R - h) \le S(R) \le \widetilde{S}(R + h).$$

**Bước 2.** Bây giờ ta đánh giá $$\lvert \widetilde{S}(r) - \pi r^2 \rvert$$. Chú ý rằng

$$\widehat{f_r}(0) = \int_{\mathbb{R}^2} f_r = \int_{\mathbb{R}^2} \varphi_h \int_{\mathbb{R}^2} \mathbb{1}_{B_r(0)} = \pi r^2.$$

Do đó trong tổng $$\widetilde{S}(r)$$ ta cần chặn $$\sum_{k \neq 0} \widehat{f_r}(k)$$. Với $$k \neq 0$$, ta có

$$\widehat{f_r}(k) = \widehat{\varphi_h}(k)\widehat{\mathbb{1}_{B_r(0)}}(k) = \widehat{\varphi_1}(hk) r^2 \widehat{\mathbb{1}_{B_1(0)}}(rk) = \widehat{\varphi_1}(hk) r^2 \frac{J_1(2\pi r |k|)}{r |k|}$$

với hàm Bessel

$$J_1(t) = \frac{1}{i\pi} \int_0^\pi e^{it\cos\theta}\cos\theta\,\mathrm{d}\theta.$$

Ở đây ta sử dụng $$\widehat{\varphi_h}(k) = \widehat{\varphi_1}(hk)$$, $$r^{-2}\widehat{\mathbb{1}_{B_r(0)}}(k) = \widehat{\mathbb{1}_{B_1(0)}}(rk)$$, và

$$\begin{aligned}
\widehat{\mathbb{1}_{B_1(0)}}(k) &= \widehat{\mathbb{1}_{B_1(0)}}(|k|, 0) = \iint_{|x_1|^2 + |x_2|^2 < 1} e^{-2\pi i |k| x_1}\,\mathrm{d}x_1\mathrm{d}x_2 = \int_{-1}^1 e^{-2\pi i |k| x_1} 2\sqrt{1 - x_1^2}\,\mathrm{d}x_1 \\
&= \int_0^\pi e^{2\pi i |k|\cos\theta} 2\sin^2\theta\,\mathrm{d}\theta = -\frac{1}{\pi i |k|} \int_0^\pi \left(\frac{\mathrm{d}}{\mathrm{d}\theta} e^{2\pi i |k|\cos\theta}\right)\sin\theta\,\mathrm{d}\theta \\
&= \frac{1}{\pi i |k|} \int_0^\pi e^{2\pi i |k|\cos\theta}\cos\theta\,\mathrm{d}\theta = \frac{J_1(2\pi |k|)}{|k|}.
\end{aligned}$$

Bạn đọc có thể tự chứng minh tính chất căn bản sau đây của hàm Bessel:

**Bài tập.** Chứng minh rằng $$J_1(t) \le Ct^{-1/2}$$ với mọi $$t > 0$$.

Từ đó, ta có

$$|\widehat{f_r}(k)| = |\widehat{\varphi_1}(hk)| \frac{r}{|k|} |J_1(2\pi r |k|)| \le \frac{C_\ell r^{1/2}}{(h|k|)^\ell |k|^{3/2}}, \quad \forall \ell \ge 0.$$

Với mọi tham số $$K > 0$$, ta có thể đánh giá

$$\sum_{0 < |k| \le K} |\widehat{f_r}(k)| \le \sum_{0 < |k| \le K} \frac{Cr^{1/2}}{|k|^{3/2}} \le Cr^{1/2}K^{1/2}$$

và

$$\sum_{|k| > K} |\widehat{f_r}(k)| \le \sum_{|k| > K} \frac{Cr^{1/2}}{h|k|^{5/2}} \le C\frac{r^{1/2}}{hK^{1/2}}.$$

Tóm lại

$$\sum_{k \neq 0} |\widehat{f_r}(k)| \le Cr^{1/2}K^{1/2} + C\frac{r^{1/2}}{hK^{1/2}}$$

và bằng cách chọn $$K > 0$$ tối ưu chúng ta thu được

$$|\widetilde{S}(r) - \pi r^2| = \left|\sum_{k \neq 0} \widehat{f_r}(k)\right| \le C\frac{r^{1/2}}{h^{1/2}}.$$

**Bước 3.** Cuối cùng, từ $$\widetilde{S}(R - h) \le S(R) \le \widetilde{S}(R + h)$$ và kết quả ở Bước 2, chúng ta kết luận rằng

$$\pi(R - h)^2 - C\frac{(R - h)^{1/2}}{h^{1/2}} \le S(R) \le \pi(R + h)^2 + C\frac{(R + h)^{1/2}}{h^{1/2}}$$

và do đó

$$|S(R) - \pi R^2| \le CRh + C\frac{R^{1/2}}{h^{1/2}}.$$

Chọn $$h$$ tối ưu (chẳng hạn $$h \sim R^{-1/3}$$) ta thu được $$\lvert S(R) - \pi R^2 \rvert \le CR^{2/3}$$.

Chứng minh của Huxley [5] cho đánh giá tốt nhất hiện nay cũng dựa trên chiến thuật tương tự như trên, tuy nhiên bước trơn hoá hàm đặc trưng $$\mathbb{1}_{B_R(0)}$$ được làm tốt hơn (chú ý là $$131/208 = 0{,}6289\dots$$ vẫn tương đối gần $$2/3 = 0{,}6666\dots$$). Các kỹ thuật này cũng có thể sử dụng để đánh giá độ tăng của hàm zeta Riemann trên đường thẳng $$\Re(z) = 1/2$$.

Nếu bạn đọc hứng thú với các ứng dụng của tổng Poisson vào hàm zeta Riemann, xin đọc lại bài viết [6].

## 3. Lý thuyết phổ cho Laplacian

Xét $$\Omega \subset \mathbb{R}^d$$ là một tập mở, bị chặn. Chúng ta biết rằng toán tử Dirichlet Laplacian $$-\Delta$$ trên $$L^2(\Omega)$$ có các hàm riêng trực chuẩn $$\{u_n\}_{n=1}^\infty$$

$$-\Delta u_n = \lambda_n u_n, \quad u_n|_{\partial\Omega} = 0$$

với các trị riêng

$$0 < \lambda_1 < \lambda_2 \le \dots, \quad \lim_{n \to \infty} \lambda_n = +\infty.$$

Một trong những vấn đề căn bản trong lý thuyết phổ là:

**Bài toán 3.** Xác định dáng điệu tiệm cận của $$\lambda_n$$ khi $$n \to \infty$$.

Vấn đề này được liên hệ tới âm nhạc từ cuốn sách của Rayleigh năm 1877 [7], sau đó nó đã thâm nhập sâu rộng vào nhiều lĩnh vực ứng dụng khác, chẳng hạn vật lý lượng tử. Như phân tích trong [7], độ lớn của $$\lambda_n$$ sẽ phụ thuộc vào thể tích của $$\Omega$$. Năm 1910, Sommerfeld dự đoán rằng

$$\lambda_n = \frac{(2\pi)^2}{\bigl(|B_{\mathbb{R}^d}(0, 1)||\Omega|\bigr)^{2/d}} n^{2/d} + o(n^{2/d})_{n \to \infty}. \tag{3}$$

Sau đó, Lorentz trình bày 6 bài giảng ở Göttingen về *"Old and new problems of physics"*, và cuối bài giảng thứ tư ông đã phát biểu giả thuyết (3) một lần nữa. Có lời đồn rằng Hilbert từng dự đoán là giả thuyết này sẽ không được chứng minh khi ông còn sống [8]. Tuy nhiên, một học trò của Hilbert (cũng có mặt trong bài giảng của Lorentz) là Weyl đã chứng minh giả thuyết này không quá hai năm sau đó [9]. Kết quả của Weyl thường được phát biểu dưới dạng tương đương là số lượng trị riêng nhỏ hơn $$\lambda$$ thoả mãn

$$N(\lambda) = \#\{n : \lambda_n < \lambda\} = L_{0,d}^{\mathrm{cl}} |\Omega| \lambda^{\frac{d}{2}} + o(\lambda^{\frac{d}{2}})_{\lambda \to \infty}, \quad L_{0,d}^{\mathrm{cl}} = \frac{|B_{\mathbb{R}^d}(0, 1)|}{(2\pi)^d}. \tag{4}$$

Chứng minh của Weyl dựa trên sự vận dụng nhuần nhuyễn kết quả sau:

**Định lý (Nguyên lý min-max).** Các trị riêng của toán tử Dirichlet Laplacian thoả mãn

$$\mu_n = \inf_{\dim M = n} \sup_{u \in M \setminus \{0\}} \frac{\int_\Omega |\nabla u|^2}{\int_\Omega |u|^2} \tag{5}$$

trong đó $$\inf$$ được lấy trên tất cả các không gian con $$M \subset C_c^\infty(\Omega)$$ với $$\dim M = n$$ (hoặc ta cũng có thể thay $$C_c^\infty(\Omega)$$ bằng không gian Sobolev $$H_0^1(\Omega)$$).

Nguyên lý min-max cho phép biểu diễn các trị riêng qua phương pháp biến phân. Nguyên lý này có thể mở rộng trong nhiều trường hợp, chẳng hạn toán tử không bị chặn trong không gian Hilbert, và là một công cụ quan trọng trong lý thuyết phổ.

Cùng thời gian này, Weyl cũng đưa ra giả thuyết rằng số hạng tiếp theo trong (4) sẽ liên quan tới độ đo bề mặt $$\lvert \partial\Omega \rvert$$.

**Giả thuyết (Weyl).** Với mọi tập $$\Omega \subset \mathbb{R}^d$$ mở, bị chặn, với biên $$\partial\Omega$$ đủ trơn, ta có

$$N(\lambda) = L_{0,d}^{\mathrm{cl}} |\Omega| \lambda^{\frac{d}{2}} - \frac{1}{4} L_{0,d-1}^{\mathrm{cl}} |\partial\Omega| \lambda^{\frac{d-1}{2}} + o(\lambda^{\frac{d-1}{2}})_{\lambda \to \infty}. \tag{6}$$

*Chứng minh giả thuyết Weyl cho hình vuông.* Công thức (6) dễ dàng kiểm tra khi $$\Omega = [0, \pi]^2 \subset \mathbb{R}^2$$. Trong trường hợp này, các trị riêng của toán tử Dirichlet Laplacian $$-\Delta_D$$ trên $$L^2(\Omega)$$ là

$$\bigl\{|x|^2 = (x_1^2 + x_2^2) \mid x = (x_1, x_2) \in \mathbb{N}^2 = \{1, 2, \dots\}^2\bigr\}.$$

Do đó

$$N(\lambda) = \frac{1}{4}\bigl(S(\sqrt{\lambda}) - 4\lfloor\sqrt{\lambda}\rfloor - 1\bigr)$$

với $$\lfloor t \rfloor$$ là phần nguyên của $$t$$ (tức là $$\lfloor t \rfloor \le t < \lfloor t \rfloor + 1 \in \mathbb{N}$$). Do đó giả thuyết (6), trong trường hợp này là

$$N(\lambda) = \frac{1}{4}\pi\lambda - \lambda^{1/2} + o(\lambda^{\frac{1}{2}})_{\lambda \to \infty},$$

tương đương với đánh giá $$\lvert S(R) - \pi R^2 \rvert = o(R)_{R \to \infty}$$. Đây là điều chúng ta đã biết từ bài toán hình tròn của Gauss.

Kiểm tra giả thuyết của Weyl cho các miền tổng quát là một vấn đề rất khó, mãi tới năm 1980 mới được chứng minh cho một lớp các miền $$\Omega$$ có biên trơn bởi Ivrii [10]. Việc mở rộng kết quả này cho các miền tổng quát hơn vẫn có tính thời sự, chẳng hạn các miền có biên Lipschitz vừa được nghiên cứu trong một bài báo gần đây [11].

## 4. Giả thuyết Pólya

Năm 1961, trong một bài báo tưởng nhớ Weyl [12], Pólya đã đưa ra giả thuyết sau đây.

**Giả thuyết (Pólya).** Với mọi tập $$\Omega \subset \mathbb{R}^d$$ mở và bị chặn, các trị riêng của toán tử Dirichlet Laplacian trên $$L^2(\Omega)$$ thoả mãn

$$\lambda_n \ge \frac{(2\pi)^2}{\bigl(|B_{\mathbb{R}^d}(0, 1)||\Omega|\bigr)^{2/d}} n^{2/d}, \quad \forall n \ge 1. \tag{7}$$

Như vậy giả thuyết này nói rằng không những vế phải của (7) xấp xỉ bằng $$\lambda_n$$ khi $$n \to \infty$$ theo định lý Weyl (3), mà nó thực sự là một chặn dưới cho $$\lambda_n$$ với mọi $$n$$. Giả thuyết (7) tương đương với

$$N(\lambda) \le L_{0,d}^{\mathrm{cl}} |\Omega| \lambda^{\frac{d}{2}}, \quad \forall \lambda > 0,$$

điều này cũng nhất quán với (6) vì số hạng thứ hai trong (6) là một số âm.

*Chứng minh giả thuyết Pólya cho hình vuông.* Giả thuyết (7) có thể kiểm tra đơn giản cho hình vuông $$\Omega = [0, \pi]^2 \subset \mathbb{R}^2$$. Nhắc lại là trong trường hợp này, tất cả các trị riêng là

$$\bigl\{|x|^2 = (x_1^2 + x_2^2) \mid x = (x_1, x_2) \in \mathbb{N}^2\bigr\}.$$

Chúng ta liên kết mỗi điểm nguyên dương $$x = (x_1, x_2) \in \mathbb{N}^2$$ với một hình vuông đơn vị

$$Q_x = (x_1, x_1 - 1) \times (x_2, x_2 - 1).$$

Vì các hình vuông $$Q_x$$ này rời nhau và $$Q_x \subset B_R(0)$$ khi $$x \in \mathbb{N}^2 \cap B_R(0)$$, ta có

$$|\mathbb{N}^2 \cap B_R(0)| = \left|\bigcup_{x \in \mathbb{N}^2 \cap B_R(0)} Q_x\right| \le 2^{-2} |B_R| = 2^{-2} R^2 |B_1|.$$

![Các điểm nguyên dương trong một hình tròn](/public/epsilon/so-21/figures/fig02-1.svg)

Mặt khác, vì dãy $$\{\lambda_n\}$$ tăng nên luôn có ít nhất $$n$$ điểm nguyên dương bên trong hình tròn $$B_R(0)$$ với bán kính $$R = \sqrt{\lambda_n}$$. Do đó ta kết luận

$$n \le 2^{-2}\lambda_n |B_1| \iff \lambda_n \ge \frac{2^2}{|B_1|} n = \frac{(2\pi)^2}{|B_1|^{\frac{2}{d}} |\Omega|^{\frac{2}{d}}} n, \quad \forall n \ge 1.$$

Trong bài báo [12], Pólya chứng minh giả thuyết (7) cho một lớp các tập hợp $$\Omega$$ thoả mãn điều kiện "miền lát kín" (*tiling domain*).

**Định nghĩa (Tiling domain).** Một tập $$\Omega \subset \mathbb{R}^d$$ gọi là *tiling domain* nếu chúng ta có thể lát kín $$\mathbb{R}^d$$ (trừ một tập có độ đo $$0$$) bằng các phiên bản copy rời nhau của $$\Omega$$ (mỗi bản copy nhận được từ $$\Omega$$ sau các phép tịnh tiến, xoay hoặc phản chiếu).

Chú ý rằng hình vuông là *tiling domain*, nhưng hình tròn thì không.

![Lát kín R^2 bởi hình lục giác](/public/epsilon/so-21/figures/fig02-2.svg)

**Định lý (Pólya).** Bất đẳng thức (7) đúng khi $$\Omega \subset \mathbb{R}^d$$ là *tiling domain*.

*Chứng minh.* Ta sẽ sử dụng nguyên lý min-max để đưa về trường hợp hình vuông. Giả sử ta có thể đặt $$N$$ bản copy rời nhau của $$\Omega$$, kí hiệu là $$\{\Omega_n\}_{n=1}^N$$, vào trong một hình vuông lớn $$Q \subset \mathbb{R}^d$$. Khi đó

$$\lambda_k(\Omega) \ge \lambda_{kN}(Q), \quad \forall k = 1, 2, \dots \tag{8}$$

Để chứng minh điều này, theo nguyên lý min-max cho $$\lambda_k(\Omega) = \lambda_k(\Omega_n)$$, với mọi $$\varepsilon > 0$$ và $$n$$, ta có thể tìm được một không gian con $$M_{k,n} \subset C_c^\infty(\Omega_n)$$ sao cho $$\dim M_{k,n} = k$$ và

$$\lambda_k(\Omega) = \lambda_k(\Omega_n) \ge \sup_{u \in M_{k,n} \setminus \{0\}} \frac{\int_{\Omega_n} |\nabla u|^2}{\int_{\Omega_n} |u|^2} - \varepsilon. \tag{9}$$

Vì các tập $$\{\Omega_n\}_{n=1}^N$$ rời nhau nên không gian $$M = \bigoplus_{n=1}^N M_{k,n} \subset C_c^\infty(Q)$$ có số chiều $$\dim M = kN$$. Do đó, theo nguyên lý min-max

$$\lambda_{kN}(Q) \le \sup_{u \in M \setminus \{0\}} \frac{\int_Q |\nabla u|^2}{\int_Q |u|^2}. \tag{10}$$

Với mọi hàm $$u \in M$$ ta có thể viết $$u = \sum_{n=1}^N u_n$$ với $$u_n \in M_{k,n}$$. Vì $$\operatorname{supp} u_n \subset \Omega_n$$ rời nhau nên từ (9) ta có

$$\int_Q |\nabla u|^2 = \sum_{n=1}^N \int_{\Omega_n} |\nabla u_n|^2 \le \sum_{n=1}^N \bigl(\lambda_k(\Omega) + \varepsilon\bigr) \int_{\Omega_n} |u_n|^2 = \bigl(\lambda_k(\Omega) + \varepsilon\bigr) \int_Q |u|^2.$$

Vậy từ (10) suy ra $$\lambda_{kN}(Q) \le \lambda_k(\Omega) + \varepsilon$$. Lấy $$\varepsilon \to 0$$ ta thu được (8).

Mặt khác, sử dụng kết quả (7) với hình vuông, ta có

$$\lambda_{kN}(Q) \ge \frac{(2\pi)^2}{|B_1|^{\frac{2}{d}} |Q|^{2/d}} (kN)^{\frac{2}{d}}, \quad \forall k \ge 1.$$

Vì $$\Omega$$ là *tiling domain*, ta có thể chọn $$Q = Q_N$$ sao cho $$\lvert Q_N \rvert / (N \lvert \Omega \rvert) \to 1$$ khi $$N \to \infty$$. Từ (8) suy ra

$$\lambda_k(\Omega) \ge \frac{(2\pi)^2}{|B_1|^{\frac{2}{d}} |Q_N|^{2/d}} (kN)^{\frac{2}{d}} \xrightarrow{N \to \infty} \frac{(2\pi)^2}{|B_1|^{\frac{2}{d}} |\Omega|^{2/d}} k^{\frac{2}{d}}, \quad \forall k \ge 1.$$

Hiện tại giả thuyết Pólya vẫn chưa được chứng minh cho hầu hết các tập $$\Omega$$ (không phải *tiling domain*), chẳng hạn khi $$\Omega$$ là hình tròn. Trong trường hợp tổng quát, từ chứng minh bên trên ta có đánh giá

$$\lambda_k(\Omega) \ge R(\Omega)^{2/d} \frac{(2\pi)^2}{|B_1|^{\frac{2}{d}} |\Omega|^{2/d}} k^{\frac{2}{d}}, \quad \forall k \ge 1,$$

trong đó $$R(\Omega)$$ là "mật độ đóng gói" của $$\Omega$$, tức là tỉ lệ không gian lớn nhất của $$\mathbb{R}^d$$ có thể lát bằng các bản copy rời nhau của $$\Omega$$. Xác định $$R(\Omega)$$ gọi là bài toán đóng gói (*packing problem*) hoặc bài toán xếp cam. Khi $$\Omega$$ là hình tròn, thì ta biết rằng $$R(\Omega) = \pi / \sqrt{12} \approx 0{,}9069$$ trong 2 chiều và $$R(\Omega) = \pi / \sqrt{18} \approx 0{,}74048\dots$$ trong 3 chiều (đây là giả thuyết Kepler nổi tiếng). Bạn đọc quan tâm tới bài toán xếp cam xin xem thêm [13, 14].

## 5. Giả thuyết Lieb–Thirring

Nếu giả thuyết Pólya là đúng, thì ta có hệ quả sau:

$$\sum_{n=1}^N \lambda_n \ge \frac{(2\pi)^2}{|B_1|^{\frac{2}{d}} |\Omega|^{2/d}} \sum_{n=1}^N n^{\frac{2}{d}} \ge \frac{(2\pi)^2}{|B_1|^{\frac{2}{d}} |\Omega|^{2/d}} \int_0^N t^{\frac{2}{d}}\,\mathrm{d}t = \frac{K_d^{\mathrm{cl}}}{|\Omega|^{\frac{2}{d}}} N^{1 + \frac{2}{d}}$$

với hằng số bán cổ điển (*semiclassical constant*)

$$K_d^{\mathrm{cl}} = \frac{(2\pi)^2}{|B_1|^{\frac{2}{d}} \left(1 + \frac{2}{d}\right)}.$$

Phiên bản yếu hơn này đã được chứng minh độc lập bởi Berezin (1972) [15] và Li–Yau (1983) [16].

**Định lý (Berezin–Li–Yau).** Với mọi tập $$\Omega \subset \mathbb{R}^d$$ mở và bị chặn, các trị riêng của toán tử Dirichlet Laplacian trên $$L^2(\Omega)$$ thoả mãn

$$\sum_{n=1}^N \lambda_n \ge \frac{K_d^{\mathrm{cl}}}{|\Omega|^{\frac{2}{d}}} N^{1 + \frac{2}{d}}.$$

*Chứng minh.* Lấy $$\{u_n\}_{n=1}^N \subset H_0^1(\Omega)$$ là các vector riêng trực chuẩn. Ta xem $$\{u_n\}$$ như là các hàm trên toàn $$\mathbb{R}^d$$ (nới rộng bởi $$0$$ bên ngoài $$\Omega$$) và dùng biến đổi Fourier

$$\sum_{n=1}^N \lambda_n = \sum_{n=1}^N \int_{\mathbb{R}^d} |\nabla u_n|^2 = \sum_{n=1}^N \int_{\mathbb{R}^d} |2\pi k|^2 |\widehat{u}_n|^2 = \int_{\mathbb{R}^d} |2\pi k|^2 F(k)\,\mathrm{d}k$$

với

$$0 \le F(k) := \sum_{n=1}^N |\widehat{u}_n(k)|^2 = \sum_{n=1}^N \left|\int_\Omega u_n(x) e^{-2\pi i k \cdot x}\,\mathrm{d}x\right|^2 \le \int_\Omega |e^{-2\pi i k \cdot x}|^2\,\mathrm{d}x = |\Omega|.$$

Ở đây ta đã sử dụng bất đẳng thức Bessel. Chú ý là bài toán cực tiểu

$$\inf\left\{\int_{\mathbb{R}^d} |2\pi k|^2 F(k)\,\mathrm{d}k \;\middle|\; 0 \le F \le |\Omega|, \; \int_{\mathbb{R}^d} F = N\right\}$$

đạt được với $$F_0(k) = \lvert \Omega \rvert\mathbb{1}_{B_R(0)}(k)$$, trong đó bán kính $$R > 0$$ được xác định bởi

$$N = \int_{\mathbb{R}^d} F_0 = |\Omega||B_R| = |\Omega||B_1|R^d \iff R = \left(\frac{N}{|\Omega||B_1|}\right)^{\frac{1}{d}}.$$

Hàm số $$F_0(k)$$ thu được từ *nguyên lý bồn tắm*, tức là khi đổ một lượng nước cho trước ($$\int_{\mathbb{R}^d} F = N$$) vào một bồn tắm (tương ứng với ràng buộc $$0 \le F \le \lvert \Omega \rvert$$) thì nước sẽ choáng chỗ tối đa ($$F = \lvert \Omega \rvert$$) từ dưới lên. Tóm lại

$$\sum_{n=1}^N \lambda_n = \int_{\mathbb{R}^d} |2\pi k|^2 F(k)\,\mathrm{d}k \ge \int_{B_R} |2\pi k|^2 |\Omega|\,\mathrm{d}k = \frac{K_d^{\mathrm{cl}}}{|\Omega|^{2/d}} N^{1 + 2/d}.$$

Bất đẳng thức Berezin–Li–Yau có thể phát biểu một cách tương đương là với mọi hệ trực chuẩn $$\{u_n\}_{n=1}^N$$ trong $$L^2(\Omega)$$ với $$u_n \in H_0^1(\Omega)$$ ta có

$$\sum_{n=1}^N \int_\Omega |\nabla u_n|^2 \ge \frac{K_d^{\mathrm{cl}}}{|\Omega|^{2/d}} \left(\int_\Omega \rho\right)^{1 + \frac{2}{d}} = \frac{K_d^{\mathrm{cl}}}{|\Omega|^{2/d}} N^{1 + \frac{2}{d}} \tag{11}$$

trong đó

$$\rho(x) = \sum_{n=1}^N |u_n(x)|^2$$

gọi là hàm mật độ của hệ $$\{u_n\}_{n=1}^N$$. Kết quả này liên quan tới:

**Giả thuyết (Lieb–Thirring [17]).** Nếu $$d \ge 3$$, thì mọi hệ trực chuẩn $$\{u_n\}_{n=1}^N$$ trong $$L^2(\mathbb{R}^d)$$ với $$u_n \in H^1(\mathbb{R}^d)$$ thoả mãn

$$\sum_{n=1}^N \int_{\mathbb{R}^d} |\nabla u_n|^2 \ge K_d^{\mathrm{cl}} \int_{\mathbb{R}^d} \rho^{1 + 2/d}. \tag{12}$$

Rõ ràng (12) mạnh hơn (11) vì theo bất đẳng thức Hölder ta có

$$\int_{\mathbb{R}^d} \rho^{1 + 2/d} \ge \int_\Omega \rho^{1 + 2/d} \ge \frac{1}{|\Omega|^{2/d}} \left(\int_\Omega \rho\right)^{1 + \frac{2}{d}}.$$

Mặt khác, (12) không đúng với $$d = 1$$ hoặc $$d = 2$$. Trong các trường hợp này, Lieb và Thirring dự đoán là hằng số bán cổ điển $$K_d^{\mathrm{cl}}$$ sẽ được thay thế bởi hằng số trong bất đẳng thức Sobolev

$$\int_{\mathbb{R}^d} |\nabla u|^2 \ge K_d^{\mathrm{So}} \int_{\mathbb{R}^d} |u|^{2(1 + 2/d)}, \quad \forall u \in H^1(\mathbb{R}^d), \; \int_{\mathbb{R}^d} |u|^2 = 1.$$

Bằng phương pháp đối ngẫu, Lieb và Thirring chứng minh rằng (12) tương đương với chặn dưới cho các trị riêng âm $$\lambda_1 < \lambda_2 \le \dots$$ của toán tử Schrödinger $$-\Delta + V$$ trong $$L^2(\mathbb{R}^d)$$

$$\sum_{\lambda_i < 0} \lambda_i(-\Delta + V) = \operatorname{Tr}[-\Delta + V(x)]_- \ge -L_d^{\mathrm{cl}} \int_{\mathbb{R}^d} |V_-|^{1 + d/2} \tag{13}$$

trong đó $$V_- = \min(V, 0) \le 0$$ là phần âm của $$V$$ và

$$L_d^{\mathrm{cl}} = \frac{2}{d + 2} \cdot \frac{|B_1|}{(2\pi)^d}.$$

Tất nhiên, (13) được dự đoán là đúng khi $$d \ge 3$$, và ở số chiều $$d = 1$$ và $$d = 2$$ thì hằng số $$L_d^{\mathrm{cl}}$$ cũng cần thay đổi tương tự như $$K_d^{\mathrm{cl}}$$. Mối quan hệ giữa hai đại lượng này trong mọi chiều luôn là

$$\left[\left(1 + \frac{2}{d}\right) K_d\right]^{1 + \frac{d}{2}} \left[\left(1 + \frac{d}{2}\right) L_{1,d}\right]^{1 + \frac{d}{2}} = 1.$$

Trong [17], Lieb và Thirring đã chứng minh được (12)–(13) với các hằng số không tối ưu. Phiên bản này tuy chưa hoàn hảo nhưng đã có những ứng dụng quan trọng trong việc nghiên cứu tính ổn định của các hệ lượng tử nhiều hạt từ nguyên tử, phân tử, cho tới khí Fermi và các sao neutron.

Chú ý là bất đẳng thức (13) có thể liên hệ với định lý Weyl thông qua phép xấp xỉ bán cổ điển (*semiclassical approximation*). Chúng ta biết rằng trong cơ học cổ điển, mỗi hạt chất điểm trong $$\mathbb{R}^d$$ có thể mô tả hoàn toàn bởi một cặp trạng thái vị trí–động lượng $$(x, p) \in \mathbb{R}^d \times \mathbb{R}^d$$. Mặt khác, trong cơ học lượng tử chúng ta không thể xác định đồng thời cả vị trí và động lượng, theo nguyên lý bất định của Heisenberg. Do đó, mỗi hạt lượng tử sẽ được mô tả bởi một hàm số $$\psi \in L^2(\mathbb{R}^d)$$ trong đó

$$|\psi(x)|^2 = \text{mật độ xác suất của vị trí}, \quad |\widehat{\psi}(k)|^2 = \text{mật độ xác suất của động lượng},$$

tức là lưỡng tính sóng–hạt được dung hoà một cách tự nhiên thông qua phép biến đổi Fourier. Phép xấp xỉ bán cổ điển đề xuất việc kết nối cơ học lượng tử và cổ điển bằng ý tưởng chủ đạo là thay thế mỗi trạng thái lượng tử bởi một miền thể tích đơn vị trong không gian pha $$\mathbb{R}^d \times \mathbb{R}^d$$. Chẳng hạn, tổng các trị riêng âm của toán tử Schrödinger có thể xấp xỉ như sau:

$$\operatorname{Tr}[-\Delta + V(x)]_- \approx \int_{\mathbb{R}^d}\int_{\mathbb{R}^d} \bigl[|2\pi k|^2 + V(x)\bigr]_-\,\mathrm{d}k\mathrm{d}x = -L_d^{\mathrm{cl}} \int_{\mathbb{R}^d} |V_-|^{1 + d/2}. \tag{14}$$

Các kết quả của Weyl ở dạng tổng quát nói rằng nếu $$V_- \in L^{1 + d/2}(\mathbb{R}^d)$$ thì

$$\operatorname{Tr}[-\Delta + \lambda V(x)]_- = -L_d^{\mathrm{cl}} \int_{\mathbb{R}^d} |\lambda V_-|^{1 + d/2} + o(\lambda^{1 + d/2})_{\lambda \to \infty}. \tag{15}$$

Ở đây hằng số $$\lambda$$ đóng vai trò của $$1/\hbar^2$$ với $$\hbar$$ là hằng số Planck. Do đó (15) nhất quán với nguyên tắc tương ứng của Born, tức là cơ học lượng tử suy ra cơ học cổ điển khi $$\hbar \to 0$$.

Như vậy giả thuyết Lieb–Thirring (13) nói rằng xấp xỉ bán cổ điển (14) không chỉ đúng trong giới hạn $$\hbar \to 0$$ như (15), mà nó còn đúng một cách phổ quát, ít nhất là như một chặn dưới khi $$d \ge 3$$. Nói riêng, khi áp dụng (13) cho

$$V(x) = \begin{cases} -\lambda & \text{nếu } x \in \Omega, \\ +\infty & \text{nếu } x \notin \Omega \end{cases}$$

ta thu được bất đẳng thức Berezin–Li–Yau. Mặt khác, ngoài trường hợp đơn giản này, bài toán (12)–(13) vẫn là một câu hỏi mở quan trọng trong lý thuyết phổ cho toán tử Schrödinger. Bạn đọc quan tâm có thể xem thêm bài báo tổng quan [18].

## Tài liệu tham khảo

[1] L. E. Dickson. *Chapter VI: Sum of two squares*. History of the Theory of Numbers (1920), Vol. II, pp. 227–228.

[2] Phan Thị Hà Dương. *Về giải Abel năm 2021*, Viện Toán học. https://www.youtube.com/watch?v=hfy2rkqeFdE

[3] G. H. Hardy, E. M. Wright. *An introduction to the theory of numbers* (Sixth ed.), Oxford University Press, 2008 (Theorem 278).

[4] G. H. Hardy. *On the expression of a number as the sum of two squares*. Quarterly Journal of Mathematics 46 (1915), pp. 263–283.

[5] M. Huxley. *Exponential sums and lattice points. III.* Proc. London Math. Soc. 87 (2003), pp. 591–609.

[6] Ngô Bảo Châu. *Dẫn nhập về hàm zeta Riemann và phép biến đổi Mellin*. Tạp chí Epsilon số 9 (2016).

[7] L. Rayleigh. *The Theory of Sound*, 1877.

[8] M. Kac. *Can One Hear the Shape of a Drum?* American Mathematical Monthly 73 (1966).

[9] H. Weyl. *Über die asymptotische Verteilung der Eigenwerte*, Nachrichten der Königlichen Gesellschaft der Wissenschaften zu Göttingen (1911), pp. 110–117; *Das asymptotische Verteilungsgesetz linearen partiellen Differentialgleichungen*, Mathematische Annalen 71 (1912), pp. 441–479.

[10] V. Ivrii. *100 years of Weyl's law*. arXiv:1608.03963.

[11] R. L. Frank, S. Larson. *Two-term spectral asymptotics for the Dirichlet Laplacian in a Lipschitz domain*. J. reine angew. Math. (2020).

[12] G. Pólya. *On the Eigenvalues of Vibrating Membranes*. Proc. London Math. Soc. 11 (1961), pp. 419–433.

[13] Vũ Hà Văn. *Xếp cam* (2015). https://vuhavan.wordpress.com/2015/05/30/xep-cam/

[14] Dương Đức Lâm. *Giả thuyết Kepler và bài toán xếp cam*. Tạp chí Epsilon số 12 (2016).

[15] F. A. Berezin. *Covariant and contravariant symbols of operators*. Izv. Akad. Nauk SSSR Ser. Mat. 36 (1972), pp. 1134–1167.

[16] Peter Li, Shing Tung Yau. *On the Schrödinger equation and the eigenvalue problem*. Comm. Math. Phys. 88 (1983), pp. 309–318.

[17] E. H. Lieb, W. E. Thirring. *Bound on kinetic energy of fermions which proves stability of matter*, Phys. Rev. Lett. 35 (1975), pp. 687–689.

[18] Phan Thành Nam. *Direct methods to Lieb–Thirring kinetic inequalities*. arXiv:2012.12045.
