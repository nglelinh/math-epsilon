---
layout: epsilon_article
issue_slug: "so-12"
slug: "03-xap-xi-diophantine-dan-cau-noi-den-voi-dong-hoc-thuan-nhat"
section: "Số học"
title: "Xấp xỉ Diophantine - Dàn, cầu nối đến với động học thuần nhất"
author: "Lý Ngọc Tuệ"
pages: "15–22"
year: 2016
lang: vi
permalink: /epsilon/so-12/xap-xi-diophantine-dan-cau-noi-den-voi-dong-hoc-thuan-nhat/
---

*Lý Ngọc Tuệ (Mathworks, Massachusetts, Mỹ)*

## 1. Giới thiệu

Trong các phần trước của loạt bài về xấp xỉ Diophantine [8, 9, 10, 11], chúng ta đã khảo sát các kết quả kinh điển (Định lý Dirichlet, Định lý Khintchine, và tính dày đặc của tập các số/véc tơ/ma trận xấp xỉ kém) bằng liên phân số, quy tắc Dirichlet, hình học của số và trò chơi Schmidt / trò chơi siêu phẳng tuyệt đối. Bài viết này giới thiệu hướng tiếp cận hiện đại qua mối liên hệ với **động học thuần nhất** (homogeneous dynamics) và **lý thuyết ergodic**.

Mối liên hệ này được Raghunathan lưu ý vào thập niên 1970 khi nhận thấy giả thuyết Oppenheim [15] trong số học:

**Giả thuyết 1 (Giả thuyết Oppenheim).** *Cho $$n \ge 3$$. Gọi $$Q$$ là một dạng toàn phương không xác định với hệ số thực và không phải là bội của một dạng với hệ số hữu tỉ. Với mọi $$\varepsilon > 0$$ (trong bản in ghi $$\varepsilon > 3$$), tồn tại một véc tơ $$\vec{x} \in \mathbb{Z}^n \setminus \{0\}$$ sao cho $$0 < Q(\vec{x}, \vec{x}) < \varepsilon$$.*

tương đương với tính chất sau trên không gian các dàn:

> *Mọi quỹ đạo tương đối compact của $$\mathrm{SO}(2, 1)$$ trong $$\mathrm{SL}(3, \mathbb{R})/\mathrm{SL}(3, \mathbb{Z})$$ là compact.*

Quan sát này dẫn tới lời giải giả thuyết Oppenheim của Margulis (1987) [12], và sau đó được Einsiedler, Katok, Lindenstrauss (2006) [4] dùng để chứng minh tập ngoại lệ của giả thuyết Littlewood có chiều Hausdorff bằng $$0$$. Năm 1985, Dani [3] thiết lập cầu nối trực tiếp như sau:

**Định lý 1 (Tương ứng của Dani [3]).** *Số thực (véc tơ, ma trận) $$x \in \mathbb{R}$$ ($$\mathbb{R}^n$$, $$M_{n,m}(\mathbb{R})$$) là một số (véc tơ, ma trận) xấp xỉ kém khi và chỉ khi dàn đơn modula (unimodular lattice) $$\Lambda_x$$ tương ứng trên $$\mathbb{R}^2$$ ($$\mathbb{R}^{n+1}$$, $$\mathbb{R}^{m+n}$$) có quỹ đạo bị chặn dưới tác động của một nhóm con đường chéo một tham số của nhóm tuyến tính đặc biệt $$\mathrm{SL}_2(\mathbb{R})$$ ($$\mathrm{SL}_{n+1}(\mathbb{R})$$, $$\mathrm{SL}_{m+n}(\mathbb{R})$$).*

Tương ứng này cho phép chuyển các kết quả về trò chơi Schmidt sang động học thuần nhất, và ngược lại được Kleinbock–Margulis [5, 6] dùng để chứng minh giả thuyết Baker–Sprindžuk cũng như định lý Khintchine–Groshev trên các đa tạp giải tích thực và $$S$$-arithmetic [1, 2, 7, 13, 14].

## 2. Không gian các dàn trong $$\mathbb{R}^n$$

Một **dàn** (lattice) trong $$\mathbb{R}^n$$ là khái niệm tổng quát hóa tập $$\mathbb{Z} \subseteq \mathbb{R}$$:
1. $$\mathbb{Z}$$ là một nhóm con của $$\mathbb{R}$$;
2. $$\mathbb{Z}$$ là tập rời rạc trong $$\mathbb{R}$$;
3. Tồn tại miền cơ bản (fundamental domain): có song ánh $$\mathbb{R}/\mathbb{Z} \to [0, 1) : x \mapsto x \bmod 1$$;
4. Miền cơ bản $$[0, 1)$$ có độ dài hữu hạn (bằng $$1$$).

Tổng quát lên một nhóm Lie $$G$$ bất kỳ:

**Định nghĩa 2.** *Một tập con $$\Gamma \subset G$$ được gọi là một **dàn** nếu:*
1. *$$\Gamma$$ là một nhóm con rời rạc trong $$G$$;*
2. *Tồn tại một tập Borel $$F \subseteq G$$ (gọi là miền cơ bản của $$\Gamma$$ trong $$G$$) sao cho ánh xạ tự nhiên $$F \to G/\Gamma : g \mapsto g\Gamma$$ là một song ánh;*
3. *$$\mu(G/\Gamma) := \mu(F) < \infty$$ với $$\mu$$ là độ đo Haar của $$G$$.*

Khi $$\Gamma$$ là dàn trong $$G$$, không gian thương $$G/\Gamma$$ được gọi là một **không gian đồng đều** (homogeneous space).

**Ví dụ 3.**
- (i) $$\mathbb{Z}^2$$ là một dàn trong $$\mathbb{R}^2$$ với miền cơ bản $$[0, 1) \times [0, 1)$$.
- (ii) $$\{0\} \times \mathbb{Z}$$ không phải là một dàn trong $$\mathbb{R}^2$$ (vì miền cơ bản không có diện tích hữu hạn).
- (iii) $$\left\{ \begin{pmatrix} 1 & 2 \\ 1 & -1 \end{pmatrix} \begin{pmatrix} x \\ y \end{pmatrix} : x, y \in \mathbb{Z} \right\}$$ là một dàn trong $$\mathbb{R}^2$$.

**Bài tập 4.** *Chứng minh rằng $$\Gamma$$ là một dàn trong $$\mathbb{R}$$ khi và chỉ khi $$\Gamma = a\mathbb{Z}$$ với $$a \ne 0$$.*

**Định lý 5.**
1. *Với mọi dàn $$\Gamma \subseteq \mathbb{R}^n$$, tồn tại ma trận $$g \in \mathrm{GL}_n(\mathbb{R})$$ sao cho $$\Gamma = g\mathbb{Z}^n$$.*
2. *Với $$g \in \mathrm{GL}_n(\mathbb{R})$$, ta có $$g\mathbb{Z}^n = \mathbb{Z}^n$$ khi và chỉ khi $$g \in \mathrm{SL}_n(\mathbb{Z})$$ (thực chất là $$\mathrm{GL}_n(\mathbb{Z})$$ nếu xét cả định thức $$-1$$).*

**Bài tập 6.** *Chứng minh rằng nếu $$\Gamma$$ là một dàn trong $$\mathbb{R}^n$$, thì $$\Gamma$$ chứa $$n$$ véc tơ độc lập tuyến tính.*

**Bài tập 7.** *Chứng minh Định lý 5.*

**Lưu ý 8.** Dàn $$\Gamma$$ trong $$\mathbb{R}^n$$ được gọi là một **dàn đơn modula** (unimodular) nếu $$\lambda_n(\mathbb{R}^n/\Gamma) = 1$$ ($$\lambda_n$$ là độ đo Lebesgue trên $$\mathbb{R}^n$$), tương ứng với $$g \in \mathrm{SL}_n(\mathbb{R})$$. Ký hiệu $$\Omega_n$$ là tập các dàn đơn modula trong $$\mathbb{R}^n$$. Định lý 5 cho phép đồng nhất $$\Omega_n$$ với $$\mathrm{SL}_n(\mathbb{R})/\mathrm{SL}_n(\mathbb{Z})$$ qua phép gán

$$\Gamma = g\mathbb{Z}^n \mapsto g\,\mathrm{SL}_n(\mathbb{Z}).$$

Nhờ đồng nhất này, $$\Omega_n$$ thừa hưởng cấu trúc không gian đồng nhất cùng khoảng cách Riemann tương đương với khoảng cách "tự nhiên" trên không gian các dàn: hai dàn $$\Gamma, \Gamma'$$ gần nhau nếu tồn tại các hệ sinh $$(\vec{x}_1, \dots, \vec{x}_n)$$ và $$(\vec{y}_1, \dots, \vec{y}_n)$$ sao cho $$\max\{\lVert \vec{x}_i - \vec{y}_i \rVert : 1 \le i \le n\}$$ đủ nhỏ.

**Lưu ý 9.** Khi $$n = 1$$, $$\Omega_1 = \{\mathbb{Z}\}$$. Khi $$n \ge 2$$, $$\Omega_n$$ không phải là tập compact: nếu một dãy dàn $$\{\Gamma_i\}_{i=1}^\infty \subset \Omega_n$$ có véc tơ khác $$0$$ ngắn nhất $$\vec{x}_i \in \Gamma_i$$ thỏa $$\lim_{i \to \infty} \lVert \vec{x}_i \rVert = 0$$, thì giới hạn mất đi ít nhất một bậc tự do nên không còn thuộc $$\Omega_n$$.

Xét hàm $$\delta : \Omega_n \to \mathbb{R}_{>0}$$ định nghĩa bởi

$$\delta(\Gamma) := \min\{\lVert \vec{x} \rVert : \vec{x} \in \Gamma \setminus \{0\}\}.$$

Ta nói $$\Gamma_i \in \Omega_n$$ tiến đến vô cùng nếu $$\lim_i \delta(\Gamma_i) = 0$$. Một tập $$S \subseteq \Omega_n$$ được gọi là **bị chặn** nếu bao đóng của nó nằm trong một tập compact $$K \subseteq \Omega_n$$.

**Định lý 10 (Tiêu chuẩn compact của Mahler).** *Tập $$S \subseteq \Omega_n$$ là bị chặn khi và chỉ khi*

$$\inf_{\Gamma \in S} \delta(\Gamma) > 0.$$

## 3. Tương ứng của Dani

Nhắc lại [11], số thực $$x \in \mathbb{R}$$ là **xấp xỉ kém** (badly approximable, ký hiệu $$x \in \mathbf{BA}$$) nếu tồn tại hằng số $$c = c_x > 0$$ sao cho với mọi $$p, q \in \mathbb{Z}, q \ne 0$$:

$$\left\lvert x - \frac{p}{q} \right\rvert > \frac{c}{q^2}.$$

Tương tự, $$\vec{x} \in \mathbb{R}^n$$ thuộc $$\mathbf{BA}_n$$ nếu tồn tại $$c > 0$$ sao cho với mọi $$\vec{p} \in \mathbb{Z}^n, q \in \mathbb{Z}, q \ne 0$$:

$$\left\lVert \vec{x} - \frac{\vec{p}}{q} \right\rVert > \frac{c}{\lvert q \rvert^{1 + \frac{1}{n}}}.$$

Với mỗi $$x \in \mathbb{R}$$ và $$t \in \mathbb{R}$$, đặt

$$u_x := \begin{pmatrix} 1 & x \\ 0 & 1 \end{pmatrix} \in \mathrm{SL}_2(\mathbb{R}), \qquad \Lambda_x := u_x \mathbb{Z}^2 \in \Omega_2, \qquad g_t := \begin{pmatrix} e^t & 0 \\ 0 & e^{-t} \end{pmatrix} \in \mathrm{SL}_2(\mathbb{R}).$$

Khi đó $$g_t \Lambda_x = g_t u_x \mathbb{Z}^2 \in \Omega_2$$.

**Định lý 11.** *Số thực $$x \in \mathbb{R}$$ là một số xấp xỉ kém khi và chỉ khi luồng một chiều $$\{g_t \Lambda_x : t \ge 0\}$$ trong $$\Omega_2$$ bị chặn.*

*Chứng minh.*

$$(\Rightarrow)$$: Giả sử $$x \in \mathbf{BA}$$, tồn tại $$c > 0$$ sao cho $$\lvert x - p/q \rvert > c/q^2$$ với mọi $$p, q \in \mathbb{Z}, q \ne 0$$, tức là $$\lvert q \rvert \cdot \lvert qx - p \rvert > c$$. Với mọi $$p, q$$ ($$q \ne 0$$) và $$t \ge 0$$ (dùng chuẩn cực đại trên $$\mathbb{R}^2$$):

$$\begin{aligned}
\left\lVert g_t u_x \begin{pmatrix} -p \\ q \end{pmatrix} \right\rVert
&= \left\lVert \begin{pmatrix} e^t & 0 \\ 0 & e^{-t} \end{pmatrix} \begin{pmatrix} 1 & x \\ 0 & 1 \end{pmatrix} \begin{pmatrix} -p \\ q \end{pmatrix} \right\rVert \\
&= \left\lVert \begin{pmatrix} e^t(qx - p) \\ e^{-t}q \end{pmatrix} \right\rVert \\
&= \max\left\{ e^t \lvert qx - p \rvert,\, e^{-t} \lvert q \rvert \right\} \\
&\ge \sqrt{e^t \lvert qx - p \rvert \cdot e^{-t} \lvert q \rvert} = \sqrt{\lvert qx - p \rvert \cdot \lvert q \rvert} > \sqrt{c}.
\end{aligned}$$

(Còn nếu $$q = 0, p \ne 0$$ thì chuẩn bằng $$e^t \lvert p \rvert \ge 1$$.) Do đó $$\delta(\{g_t u_x \mathbb{Z}^2 : t \ge 0\}) \ge \min\{1, \sqrt{c}\} > 0$$, theo tiêu chuẩn Mahler thì quỹ đạo bị chặn trong $$\Omega_2$$.

$$(\Leftarrow)$$: Ngược lại, giả sử $$\delta(\{g_t u_x \mathbb{Z}^2 : t \ge 0\}) = c > 0$$. Xét $$p, q \in \mathbb{Z}, q \ne 0$$ sao cho $$\lvert q \rvert \cdot \lvert qx - p \rvert < 1$$ (nếu $$\ge 1$$ thì bất đẳng thức hiển nhiên đúng với hằng số nhỏ hơn $$1$$). Đặt

$$t = -\frac{1}{2} \log \left\lvert x - \frac{p}{q} \right\rvert > 0$$

(trong trường hợp $$qx - p \ne 0$$; nếu $$x = p/q$$ thì chọn $$t$$ lớn tùy ý sẽ làm $$\lVert g_t u_x (-p, q)^T \rVert = e^{-t}\lvert q \rvert \to 0$$, vô lý). Với $$t$$ này, $$e^t \lvert qx - p \rvert = e^{-t} \lvert q \rvert$$, suy ra

$$e^t \lvert qx - p \rvert = e^{-t} \lvert q \rvert = \left\lVert \begin{pmatrix} e^t(qx - p) \\ e^{-t}q \end{pmatrix} \right\rVert = \left\lVert g_t u_x \begin{pmatrix} -p \\ q \end{pmatrix} \right\rVert \ge \delta(\{g_t u_x \mathbb{Z}^2 : t \ge 0\}) = c.$$

Nhân hai biểu thức bằng nhau này lại cho ta

$$\lvert q \rvert \cdot \lvert qx - p \rvert = e^t \lvert qx - p \rvert \cdot e^{-t} \lvert q \rvert \ge c^2 > \frac{c^2}{2} > 0.$$

Vậy $$x \in \mathbf{BA}$$. $$\square$$

Mở rộng cho véc tơ nhiều chiều:

**Định lý 12.** *Véc tơ $$\vec{x} \in \mathbb{R}^n$$ thuộc $$\mathbf{BA}_n$$ khi và chỉ khi luồng một chiều $$\{g_t \Lambda_{\vec{x}} : t \ge 0\}$$ trong $$\Omega_{n+1}$$ bị chặn, với*

$$\Lambda_{\vec{x}} := \begin{pmatrix} I_n & \vec{x} \\ 0 & 1 \end{pmatrix} \mathbb{Z}^{n+1}, \qquad g_t := \begin{pmatrix} e^{\frac{t}{n}} I_n & 0 \\ 0 & e^{-t} \end{pmatrix}.$$

**Bài tập 13.** *Chứng minh Định lý 12.*

**Bài tập 14.** *Phát biểu Tương ứng Dani cho tập các ma trận xấp xỉ kém $$A \in \mathbf{BA}_{n,m}$$: tồn tại $$c > 0$$ sao cho với mọi $$\vec{p} \in \mathbb{Z}^n, \vec{q} \in \mathbb{Z}^m, \vec{q} \ne 0$$:*

$$\lVert \vec{q} \rVert^n \cdot \lVert A\vec{q} - \vec{p} \rVert^m > c.$$

## Tài liệu tham khảo

1. V. Beresnevich, V. Bernik, D. Kleinbock, G. Margulis, *Metric Diophantine approximation: The Khintchine-Groshev theorem for non-degenerate manifolds*, Moscow Math. J. 2 (2002), pp. 203–225.
2. V. Bernik, D. Kleinbock, G. Margulis, *Khintchine-type theorems on manifolds: the convergence case for standard and multiplicative versions*, Int. Math. Res. Not. (2001), pp. 453–486.
3. S. G. Dani, *Divergent trajectories of flows on homogeneous spaces and Diophantine approximation*, J. Reine Angew. Math. 359 (1985), pp. 55–89.
4. M. Einsiedler, A. Katok, E. Lindenstrauss, *Invariant measures and the set of exceptions to Littlewood's conjecture*, Ann. Math. 164 (2006), pp. 513–560.
5. D. Kleinbock, G. Margulis, *Flows on homogeneous spaces and Diophantine approximation on manifolds*, Ann. Math. 148 (1998), pp. 339–360.
6. D. Kleinbock, G. Margulis, *Logarithm laws for flows on homogeneous spaces*, Invent. Math. 138 (1999), pp. 451–494.
7. D. Kleinbock, G. Tomanov, *Flows on $$S$$-arithmetic homogeneous spaces and application to metric Diophantine approximation*, Max Planck Institute Preprints (2003), no. 65, pp. 1–45.
8. Lý Ngọc Tuệ, *Xấp xỉ Diophantine trên $$\mathbb{R}$$ và Liên phân số*, Epsilon 4 (2015).
9. Lý Ngọc Tuệ, *Xấp xỉ Diophantine trên $$\mathbb{R}^n$$ - Quy tắc Dirichlet và Hình học của số*, Epsilon 5 (2015).
10. Lý Ngọc Tuệ, *Xấp xỉ Diophantine với độ đo - Định lý Khintchine*, Epsilon 6 (2015).
11. Lý Ngọc Tuệ, *Xấp xỉ Diophantine trên $$\mathbb{R}^n$$ - Véc tơ xấp xỉ kém và Trò chơi siêu phẳng tuyệt đối*, Epsilon 8 (2016).
12. G. Margulis, *Formes quadratiques indéfinies et flots unipotents sur les espaces homogènes*, C. R. Acad. Sci. Paris, Série I 304 (1987), pp. 249–253.
13. A. Mohammadi, A. Salehi Golsefidy, *$$S$$-arithmetic Khintchine-type theorem*, Geom. Func. Anal. 19 (2009), pp. 1147–1170.
14. A. Mohammadi, A. Salehi Golsefidy, *Simultaneous Diophantine approximation on non-degenerate $$p$$-adic analytic manifolds*, Israel J. Math. 188 (2012), pp. 231–258.
15. A. Oppenheim, *The minima of indefinite quaternary quadratic forms*, Proc. Natl. Acad. Sci. U.S.A. 15 (1929), pp. 724–727.
16. W. M. Schmidt, *Badly approximable systems of linear forms*, J. Number Theory 1 (1969), pp. 139–154.
