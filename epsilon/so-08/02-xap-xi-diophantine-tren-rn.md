---
layout: epsilon_article
issue_slug: "so-08"
slug: "02-xap-xi-diophantine-tren-rn"
section: "Toán học hiện đại"
title: "Xấp xỉ Diophantine trên R^n - Véc tơ xấp xỉ kém và Trò chơi siêu phẳng tuyệt đối"
author: "Lý Ngọc Tuệ"
pages: "7–20"
year: 2016
lang: vi
permalink: /epsilon/so-08/xap-xi-diophantine-tren-rn/
---

*Lý Ngọc Tuệ (Đại học Brandeis, Massachusetts, Mỹ)*

## 1. Giới thiệu

Trong phần 1 và phần 2 của loạt bài về xấp xỉ Diophantine [16, 17] chúng ta đã chứng minh Định lý Dirichlet trên $$\mathbb{R}^n$$ như sau:

**Định lý 1 (Dirichlet).** *Với mọi véc tơ vô tỉ $$\vec{x} \in \mathbb{R}^n \setminus \mathbb{Q}^n$$, tồn tại vô số véc tơ hữu tỉ $$\frac{\vec{p}}{q} = \left(\frac{p_1}{q}, \dots, \frac{p_n}{q}\right) \in \mathbb{Q}^n$$ với $$\vec{p} \in \mathbb{Z}^n$$ và $$q \in \mathbb{Z}$$, $$q \neq 0$$ sao cho:*

$$\left\| \vec{x} - \frac{\vec{p}}{q} \right\| < \frac{1}{|q|^{1 + \frac{1}{n}}}.$$

Tổng quát hơn một tí, chúng ta gọi một hàm số liên tục không tăng $$\psi : \mathbb{R}_{>0} \to \mathbb{R}_{>0}$$ là một hàm xấp xỉ, và gọi một véc tơ $$\vec{x} \in \mathbb{R}^n$$ là $$\psi$$-xấp xỉ được[^1] nếu như tồn tại vô số $$\vec{p} \in \mathbb{Z}^n$$, $$q \in \mathbb{Z}$$, $$q \neq 0$$ sao cho:

$$\left\| \vec{x} - \frac{\vec{p}}{q} \right\| \le \frac{\psi(|q|)}{|q|}.$$

Tập các véc tơ $$\psi$$-xấp xỉ được trên $$\mathbb{R}^n$$ sẽ được ký hiệu là $$\mathbf{WA}_n(\psi)$$. Nếu như ta sử dụng ký hiệu: $$\psi_\alpha : k \mapsto k^{-\alpha}$$, thì Định lý Dirichlet có thể được phát biểu lại thành:

$$\mathbf{WA}_n\left(\psi_{\frac{1}{n}}\right) = \mathbb{R}^n.$$

Hàm số $$\psi$$ sẽ được gọi là một hàm Dirichlet (trên $$\mathbb{R}^n$$) nếu như $$\mathbf{WA}_n(\psi) = \mathbb{R}^n$$.

Câu hỏi về hàm số Dirichlet tối ưu cho $$\mathbb{R}^n$$ được trả lời một phần bởi Định luật 0-1 sau của Khintchine:

**Định lý 2 (Khintchine 1926).** *Ký hiệu $$\lambda$$ là độ đo Lebesgue trên $$\mathbb{R}^n$$:*
*(i) Nếu như chuỗi $$\sum_{k=1}^{\infty} \psi(k)^n$$ hội tụ thì $$\lambda(\mathbf{WA}_n(\psi)) = 0$$.*
*(ii) Nếu như chuỗi $$\sum_{k=1}^{\infty} \psi(k)^n$$ phân kỳ thì $$\lambda(\mathbb{R}^n \setminus \mathbf{WA}_n(\psi)) = 0$$.*

Với $$\epsilon > 0$$ bất kỳ, theo Định lý 2, $$\lambda\left(\mathbf{WA}\left(\psi_{\frac{1}{n} + \epsilon}\right)\right) = 0$$. Vì vậy, $$\psi_{\frac{1}{n} + \epsilon}$$ không phải là hàm Dirichlet, và số mũ $$\left(1 + \frac{1}{n}\right)$$ trong Định lý 1 là tối ưu. Tuy nhiên, với những hàm số tiến về $$0$$ nhanh hơn một tí như $$\left(k \mapsto k^{-\frac{1}{n}}(\log k)^{-\frac{1}{n}}\right)$$ hay $$\left(k \mapsto k^{-\frac{1}{n}}(\log \log k)^{-1}\right)$$, Định lý 2 không thể cho ta biết được rằng đấy có phải là hàm Dirichlet hay không. Thật ra những hàm này không thể là hàm Dirichlet được, hay tổng quát hơn nữa, nếu như hàm số $$\psi$$ thỏa mãn:

$$\lim_{k \to \infty} k^{\frac{1}{n}} \psi(k) = 0,$$

thì $$\psi$$ không phải là một hàm Dirichlet trên $$\mathbb{R}^n$$: $$\mathbf{WA}_n(\psi) \neq \mathbb{R}^n$$.

Điều này có thể được chứng minh bằng cách chỉ ra sự tồn tại của các véc tơ *xấp xỉ kém* được định nghĩa như sau: $$\vec{x} \in \mathbb{R}^n$$ được gọi là xấp xỉ kém nếu như tồn tại một hằng số $$c > 0$$ (tùy thuộc vào $$\vec{x}$$) sao cho với mọi $$\vec{p} \in \mathbb{Z}^n$$, $$q \in \mathbb{Z}$$, $$q \neq 0$$:

$$\left\| \vec{x} - \frac{\vec{p}}{q} \right\| > \frac{c}{|q|^{1 + \frac{1}{n}}}. \qquad (1.1)$$

Tập các véc tơ xấp xỉ kém trên $$\mathbb{R}^n$$ sẽ được ký hiệu bởi $$\mathbf{BA}_n$$.

Khi $$n = 1$$, các số xấp xỉ kém tương ứng với các liên phân số đơn bị chặn, vì thế $$\mathbf{BA}_1$$ không rỗng. Theo như Định lý của Lagrange, rằng một số thực $$\alpha$$ là một số đại số bậc $$2$$ khi và chỉ khi mở rộng liên phân số của $$\alpha$$ là tuần hoàn, mọi số thực đại số bậc $$2$$ vô tỉ đều xấp xỉ kém. Tuy không có công cụ liên phân số khi $$n \ge 2$$, chúng ta có thể chứng minh được trực tiếp mở rộng của quan sát trên cho $$\mathbb{R}^n$$ như sau:

**Định lý 3.** *Nếu như $$\{1, \alpha_1, \dots, \alpha_n\}$$ là một cơ sở của một trường số đại số thực[^2] bậc $$(n+1)$$, thì $$\vec{\alpha} = (\alpha_1, \dots, \alpha_n) \in \mathbf{BA}_n$$.*

**Bài tập 4.** Chứng minh Định lý 3.

Ví dụ trên chỉ ra rằng có ít nhất vô hạn đếm được các véc tơ xấp xỉ kém trên $$\mathbb{R}^n$$. Mãi đến năm 1954, Davenport [5] chứng minh rằng $$\mathbf{BA}_2$$ là một tập không đếm được, và một năm sau đấy, Cassels [4] chứng minh rằng $$\mathbf{BA}_n$$ là không đếm được với $$n$$ bất kỳ.

Vậy các tập $$\mathbf{BA}_n$$ lớn như thế nào? Phân tích $$\mathbf{BA}_n$$ ra thành như sau:

$$\mathbf{BA}_n = \bigcup_{c > 0} \left(\mathbb{R}^n \setminus \mathbf{WA}\left(c \psi_{\frac{1}{n}}\right)\right) = \bigcup_{k=1}^{\infty} \left(\mathbb{R}^n \setminus \mathbf{WA}\left(k^{-1} \psi_{\frac{1}{n}}\right)\right),$$

và áp dụng Định lý 2, ta có được:

$$\lambda(\mathbf{BA}_n) = 0.$$

Nói một cách khác, theo độ đo Lebesgue thì $$\mathbf{BA}_n$$ là một tập nhỏ không đáng kể. Hơn thế nữa, cách phân tích như trên còn chỉ ra rằng $$\mathbf{BA}_n$$ thuộc phạm trù thứ nhất theo Baire, một hội đếm được của các tập không đâu trù mật.

Một trong những công cụ phổ biến để đo kích cỡ các tập nhỏ như vậy là *chiều Hausdorff*, ký hiệu là $$\dim$$ (xem thêm chi tiết ở §2). Sử dụng cách biểu diễn các số xấp xỉ kém dưới dạng liên phân số bị chặn, Jarník [11] chứng minh rằng tập các số xấp xỉ kém $$\mathbf{BA}_1$$ có chiều Hausdorff bằng $$1$$. Đến 1966, Schmidt [21] mở rộng kết quả này ra cho các véc tơ xấp xỉ kém:

**Định lý 5 (Schmidt 1966).** $$\dim \mathbf{BA}_n = n$$.

Schmidt chứng minh kết quả này dựa vào một phương pháp hoàn toàn mới mà ông nghĩ ra: sử dụng một trò chơi vô hạn với thông tin hoàn hảo mà sau này gọi là trò chơi Schmidt (xem [19, Phần 4]). Áp dụng trò chơi này, Schmidt chứng minh rằng nếu như $$\vec{y}_1, \vec{y}_2, \dots$$ là một dãy các véc tơ trên $$\mathbb{R}^n$$, thì giao của các tịnh tiến của $$\mathbf{BA}_n$$ bởi $$\vec{y}_1, \vec{y}_2, \dots$$ vẫn có chiều Hausdorff bằng $$n$$:

$$\dim_H \left(\bigcap_{k=1}^{\infty} (\mathbf{BA}_n + \vec{y}_k)\right) = n.$$

Tổng quát hơn, Schmidt đã chứng minh rằng:

**Định lý 6 (Schmidt 1966).** *Gọi $$U$$ là một tập mở bất kỳ trên $$\mathbb{R}^n$$, $$\{f_i : U \to V_i\}_{i=1}^{\infty}$$ là một họ đếm được các hàm[^3] từ $$U$$ vào các tập mở $$V_i \subseteq \mathbb{R}^n$$.*

$$\dim \left(\bigcap_{i=1}^{\infty} (f_i)^{-1}(\mathbf{BA}_n)\right) = n.$$

Dựa trên ý tưởng của Schmidt, McMullen [20] giới thiệu một biến thể của trò chơi Schmidt, gọi là trò chơi *tuyệt đối*[^4], và chứng minh rằng tập $$\mathbf{BA}_1$$ là một tập thắng cuộc đối với trò chơi này (*thắng cuộc tuyệt đối*[^5]). Tuy nhiên, khi $$n \ge 2$$, $$\mathbf{BA}_n$$ không phải là một tập thắng cuộc tuyệt đối. Vì thế Broderick, Fishman, Kleinbock, Reich, và Weiss [1] đã mở rộng ý tưởng của McMullen ra và giới thiệu trò chơi siêu phẳng tuyệt đối, trong đấy tập thắng cuộc được gọi là *thắng cuộc siêu phẳng tuyệt đối*[^6], viết tắt là HAW. Áp dụng trò chơi này, BFKRW đã làm mạnh hơn Định lý 6 của Schmidt như sau:

**Định lý 7 (BFKRW 2012).** *Gọi $$U$$ là một tập mở bất kỳ trên $$\mathbb{R}^n$$, $$\{f_i : U \to V_i\}_{i=1}^{\infty}$$ là một họ đếm được các vi phôi[^7] $$C^1$$ từ $$U$$ vào các tập mở $$V_i \subseteq \mathbb{R}^n$$.*

$$\dim \left(\bigcap_{i=1}^{\infty} (f_i)^{-1}(\mathbf{BA}_n)\right) = n.$$

Định lý 5 và Định lý 6 đều là hệ quả của Định lý sau:

**Định lý 8 (BFKRW 2012).** *$$\mathbf{BA}_n$$ là một tập thắng cuộc siêu phẳng tuyệt đối.*

Trong phần còn lại của bài này, chúng tôi sẽ giới thiệu chi tiết hơn về chiều Hausdorff, về trò chơi siêu phẳng tuyệt đối, và chứng minh Định lý 8.

## 2. Chiều Hausdorff

Một số tài liệu tham khảo cho chiều và độ đo Hausdorff: *Fractal Geometry: Mathematical Foundations and Applications* [6] và *The Geometry of Fractal Sets* [7] của K. J. Falconer.

Với mỗi tập con không rỗng $$U \subseteq \mathbb{R}^n$$, đường kính của $$U$$ được định nghĩa là khoảng cách lớn nhất giữa 2 điểm bất kỳ trong $$U$$:

$$\operatorname{diam} U := \sup\left\{ \|\vec{x} - \vec{y}\| : \vec{x}, \vec{y} \in U \right\}.$$

Nếu như $$\{U_i\}$$ là một họ đếm được các tập có đường kính không quá $$\delta$$ và $$E \subseteq \bigcup_{i=1}^{\infty} U_i$$, ta sẽ gọi $$\{U_i\}$$ là một $$\delta$$-phủ[^8] của $$E$$.

Với mỗi tập $$E \subseteq \mathbb{R}^n$$, và với mỗi $$s, \delta > 0$$, độ đo ngoài $$(\delta, s)$$ Hausdorff của $$E$$ được định nghĩa là:

$$\mathscr{H}_\delta^s(E) := \inf\left\{ \sum_{i=1}^{\infty} (\operatorname{diam} U_i)^s : \{U_i\} \text{ là một } \delta\text{-phủ của } E \right\}.$$

**Bài tập 9.** Chứng minh rằng $$\mathscr{H}_\delta^s$$ là một độ đo ngoài, nghĩa là thỏa mãn 3 tính chất sau:
(i) $$\mathscr{H}_\delta^s(\emptyset) = 0$$.
(ii) $$A \subseteq B \implies \mathscr{H}_\delta^s(A) \le \mathscr{H}_\delta^s(B)$$.
(iii) $$\mathscr{H}_\delta^s\left(\bigcup_{i=1}^{\infty} A_i\right) \le \sum_{i=1}^{\infty} \mathscr{H}_\delta^s(A_i)$$.

Khi $$\delta$$ giảm dần về $$0$$, lớp các $$\delta$$-phủ của $$E$$ nhỏ đi, vậy nên $$\mathscr{H}_\delta^s(E)$$ tăng dần và giới hạn của $$\mathscr{H}_\delta^s(E)$$ khi $$\delta \to 0$$ tồn tại (có thể là $$+\infty$$). Ta gọi giới hạn này là độ đo ngoài Hausdorff với chiều $$s$$[^9] của $$E$$:

$$\mathscr{H}^s(E) := \lim_{\delta \searrow 0} \mathscr{H}_\delta^s(E).$$

Theo lý thuyết độ đo tổng quát, khi ta giới hạn vào các tập $$\mathscr{H}^s$$-đo được, $$\mathscr{H}^s$$ trở thành độ đo. Hơn thế nữa, các tập Borel trên $$\mathbb{R}^n$$ đều là $$\mathscr{H}^s$$-đo được với mọi $$s > 0$$.

Độ đo Hausdorff có một số tính chất như sau:

**Bổ đề 10.** *Cho $$E \subseteq \mathbb{R}^n$$.*
*(i) Khi $$s = n$$, độ đo Hausdorff với chiều $$n$$ tương đương với độ đo Lebesgue trên $$\mathbb{R}^n$$: Tồn tại một hằng số $$c > 0$$ sao cho với mọi tập Borel $$E$$,*

$$\mathscr{H}^n(E) = c \lambda(E).$$

*(ii) Với $$\alpha > 0$$, ký hiệu $$\alpha E = \{\alpha \vec{x} : \vec{x} \in E\}$$. Độ đo Hausdorff với chiều $$s$$ của $$\alpha E$$ thỏa mãn:*

$$\mathscr{H}^s(\alpha E) = \alpha^s \mathscr{H}^s(E).$$

*(iii) Tổng quát hơn, nếu như $$f : E \to \mathbb{R}^m$$ là một hàm sao cho tồn tại hằng số $$c, \alpha > 0$$ để với mọi $$\vec{x}, \vec{y} \in E$$:*

$$\|f(\vec{x}) - f(\vec{y})\| \le c \|\vec{x} - \vec{y}\|^\alpha,$$

*thì với mọi $$s > 0$$:*

$$\mathscr{H}^{s/\alpha}(f(E)) \le c^{s/\alpha} \mathscr{H}^s(E).$$

*(iv) Nếu như $$\mathscr{H}^s(E) < \infty$$, thì với mọi $$t > s$$, $$\mathscr{H}^t(E) = 0$$.*
*(v) Nếu như $$\mathscr{H}^s(E) > 0$$, thì với mọi $$0 < t < s$$, $$\mathscr{H}^t(E) = \infty$$.*

**Bài tập 11.** Chứng minh Bổ đề 10.

Tính chất (iv) và (v) trong Bổ đề 10 cho thấy có 1 thời điểm $$s = s_0$$ mà $$\mathscr{H}^s(E)$$ nhảy từ $$\infty$$ xuống $$0$$, gọi là *chiều Hausdorff* của $$E$$:

$$\dim_H(E) := \sup\{s > 0 : \mathscr{H}^s(E) = \infty\} = \inf\{s > 0 : \mathscr{H}^s(E) = 0\}.$$

Một số tính chất cơ bản của chiều Hausdorff như sau:

**Bổ đề 12.** *Cho $$E \subseteq \mathbb{R}^n$$.*
*(i) Nếu $$0 < \mathscr{H}^s(E) < \infty$$, thì $$\dim_H(E) = s$$.*
*(ii) Nếu $$E$$ là một tập mở của $$\mathbb{R}^n$$ thì $$\dim_H(E) = n$$.*
*(iii) Nếu $$E \subseteq F$$ thì $$\dim_H(E) \le \dim_H(F)$$.*
*(iv) Nếu $$E$$ là một đa tạp $$m$$-chiều trong $$\mathbb{R}^n$$ thì $$\dim_H(E) = m$$.*
*(v) Với mọi dãy $$\{E_i\}$$:*

$$\dim_H\left(\bigcup_{i=1}^{\infty} E_i\right) = \sup_i \dim_H(E_i).$$

**Bài tập 13.** Chứng minh Bổ đề 12.

Chúng ta sẽ thấy chiều Hausdorff là một công cụ quan trọng để mô tả các tập có độ đo Lebesgue không đáng kể thông qua một ví dụ nổi tiếng về tập Cantor.

**Ví dụ 14.** Tập Cantor[^10] $$\mathcal{C}$$ có thể được định nghĩa theo các bước như sau. Đặt $$C_0 = [0, 1]$$. Ở bước thứ $$k \ge 1$$, nếu như tập $$C_k = \bigcup_i I_{k,i}$$ là hợp của các đoạn không giao nhau từng cặp, thì $$C_{k+1}$$ sẽ được bằng cách bỏ đi các đoạn mở ở giữa các $$I_{k,i}$$ có độ dài đúng bằng $$1/3$$ độ dài của $$I_{k,i}$$. Cụ thể hơn, ta sẽ có được:

$$C_0 = [0, 1]$$
$$C_1 = \left[0, \frac{1}{3}\right] \cup \left[\frac{2}{3}, 1\right]$$
$$C_2 = \left[0, \frac{1}{9}\right] \cup \left[\frac{2}{9}, \frac{1}{3}\right] \cup \left[\frac{2}{3}, \frac{7}{9}\right] \cup \left[\frac{8}{9}, 1\right]$$
$$\vdots$$

Tập Cantor $$\mathcal{C}$$ là giao của tất cả các tập $$C_k$$:

$$\mathcal{C} = \bigcap_{k=0}^{\infty} C_k.$$

![Xây dựng tập Cantor C0, C1, C2](/public/epsilon/so-08/figures/fig02-1.svg)

Có thể thấy được rằng $$C_k$$ bao gồm $$2^k$$ các đoạn thẳng có độ dài $$3^{-k}$$, và

$$C_0 \supseteq C_1 \supseteq C_2 \supseteq \cdots \supseteq \mathcal{C}.$$

Với mọi $$k \ge 0$$:

$$\lambda(\mathcal{C}) \le \lambda(C_k) = \left(\frac{2}{3}\right)^k.$$

Từ đó ta suy ra được rằng $$\mathcal{C}$$ có độ dài (độ đo Lebesgue trên $$\mathbb{R}$$) bằng $$0$$.

Vì $$C_k$$ là các tập compact, $$\mathcal{C}$$ cũng là một tập compact và không rỗng. Ta có thể mô tả các phần tử của $$\mathcal{C}$$ như sau. Với mỗi số thực $$0 \le x \le 1$$, viết $$x$$ bằng hệ cơ số $$3$$:

$$x = (0.a_1 a_2 \dots)_3 = \sum_{i=1}^{\infty} a_i 3^{-i}, \qquad a_1, a_2, \dots \in \{0, 1, 2\}.$$

Khi đấy:

$$x \in \mathcal{C} \iff a_1, a_2, \dots \in \{0, 2\}.$$

Chúng ta sẽ chứng minh rằng với $$s = \frac{\log 2}{\log 3}$$, $$\mathscr{H}^s(\mathcal{C}) = 1$$. Vì vậy tập $$\mathcal{C}$$ có chiều Hausdorff bằng $$\frac{\log 2}{\log 3}$$.

Đặt $$C_k = \bigcup_{i=1}^{2^k} I_{k,i}$$, trong đấy $$I_{k,i}$$ là các đoạn đóng có độ dài $$3^{-k}$$, với mỗi $$\delta > 0$$, chọn $$k$$ đủ lớn sao cho $$3^{-k} \le \delta$$. Khi đấy $$\{I_{k,i}\}$$ là một $$\delta$$-phủ của $$\mathcal{C}$$, và ta có được:

$$\mathscr{H}_\delta^s(\mathcal{C}) \le \sum_{i=1}^{2^k} (\operatorname{diam}(I_{k,i}))^s = \sum_{i=1}^{2^k} \left(3^{-k}\right)^{\frac{\log 2}{\log 3}} = 1.$$

Lấy giới hạn khi $$\delta \searrow 0$$:

$$\mathscr{H}^s(\mathcal{C}) = \lim_{\delta \searrow 0} \mathscr{H}_\delta^s(\mathcal{C}) \le 1.$$

Để chứng minh chiều ngược lại, gọi $$\{U_\alpha\}$$ là một phủ bất kỳ của $$\mathcal{C}$$. Không mất tính tổng quát, chúng ta có thể giả sử rằng $$U_\alpha$$ là các đoạn thẳng đóng. Vì $$\mathcal{C}$$ là một tập compact, ta có thể tìm được một số hữu hạn các đoạn $$\{U_j\}_{1 \le j \le m}$$ phủ $$\mathcal{C}$$.

Gọi $$k$$ là số nguyên dương nhỏ nhất sao cho với mọi $$1 \le i \le 2^k$$ và với mọi $$1 \le j \le m$$, nếu như phần trong của $$I_{k,i}$$ giao với $$U_j$$ thì $$I_{k,i} \subseteq U_j$$. Gọi $$\mathcal{I}_j$$ là tập các đoạn $$I_{k,i}$$ nằm trong $$U_j$$:

$$\mathcal{I}_j := \{I_{k,i} : I_{k,i} \subseteq U_j\},$$

và $$U'_j$$ là đoạn đóng nhỏ nhất chứa mọi đoạn $$I_{k,i}$$ trong $$\mathcal{I}_j$$. Ta có thể dễ dàng kiểm tra được rằng $$\{U'_j\}_{1 \le j \le m}$$ cũng là một phủ của $$\mathcal{C}$$, và:

$$\sum_{j=1}^{m} (\operatorname{diam} U_j)^s \ge \sum_{j=1}^{m} (\operatorname{diam} U'_j)^s.$$

Nếu như $$U'_j$$ chỉ chứa $$1$$ đoạn $$I_{k,i}$$ thì hiển nhiên: $$U'_j = I_{k,i}$$. Còn khi:

$$2^l < \#\mathcal{I}_j \le 2^{l+1},$$

ta có thể tìm được một đoạn đóng $$K \subseteq U'_j$$ sao cho:
(i) $$K^o \cap C_k = \emptyset$$,
(ii) $$\operatorname{diam} K \ge \frac{1}{3} \operatorname{diam} U'_j$$,
(iii) $$U'_j \setminus K^o$$ bao gồm 2 đoạn đóng $$J$$ và $$J'$$, mỗi đoạn chứa nhiều nhất $$2^l$$ đoạn con $$I_{k,i}$$ trong $$\mathcal{I}_j$$.

Từ đó ta có được:

$$\begin{aligned}
(\operatorname{diam} U'_j)^s &= (\operatorname{diam} J + \operatorname{diam} K + \operatorname{diam} J')^s \\
&\ge \left(\frac{3}{2}(\operatorname{diam} J + \operatorname{diam} J')\right)^s \\
&= 2\left(\frac{1}{2}\operatorname{diam} J + \frac{1}{2}\operatorname{diam} J'\right)^s && \left(s = \frac{\log 2}{\log 3}\right) \\
&\ge 2\left(\frac{1}{2}(\operatorname{diam} J)^s + \frac{1}{2}(\operatorname{diam} J')^s\right) && (0 < s < 1) \\
&= (\operatorname{diam} J)^s + (\operatorname{diam} J')^s.
\end{aligned}$$

Quy nạp theo $$l$$, ta có được:

$$(\operatorname{diam} U'_j)^s \ge \sum_{I_{k,i} \in \mathcal{I}_j} (\operatorname{diam} I_{k,i})^s.$$

Vì $$\{U'_j\}$$ là một phủ của $$\mathcal{C}$$:

$$\sum_{i=1}^{\infty} (\operatorname{diam}(U_i))^s \ge \sum_{j=1}^{m} (\operatorname{diam} U_{i_j})^s \ge \sum_{i=1}^{2^k} (\operatorname{diam} I_{k,i})^s = 1.$$

Vậy $$\mathscr{H}^s(\mathcal{C}) = 1$$ và $$\dim_H(\mathcal{C}) = \frac{\log 2}{\log 3}$$.

## 3. Trò chơi siêu phẳng tuyệt đối

Trong phần này, chúng ta sẽ ký hiệu $$\mathbf{B}(\vec{x}, r)$$ là ‘quả bóng’[^11] đóng trong $$\mathbb{R}^n$$ với tâm $$\vec{x}$$ và bán kính $$r$$:

$$\mathbf{B}(\vec{x}, r) := \{\vec{y} \in \mathbb{R}^n : \|\vec{x} - \vec{y}\| \le r\}.$$

Một siêu phẳng[^12] $$\mathcal{L}$$ trong $$\mathbb{R}^n$$ là một tập hợp các nghiệm của một hàm tuyến tính $$n$$ ẩn khác $$0$$. Khoảng cách từ một điểm $$\vec{x}$$ đến $$\mathcal{L}$$ được định nghĩa là:

$$\operatorname{dist}(\vec{x}, \mathcal{L}) := \inf\{\|\vec{x} - \vec{y}\| : \vec{y} \in \mathcal{L}\}.$$

Tập hợp các điểm có khoảng cách đến $$\mathcal{L}$$ không quá $$r$$ được gọi là một $$r$$-lân cận của $$\mathcal{L}$$, và ký hiệu là:

$$\mathcal{L}^{(r)} := \{\vec{x} : \operatorname{dist}(\vec{x}, \mathcal{L}) \le r\}.$$

Cho trước một hằng số $$0 < \beta < \frac{1}{3}$$ và một tập đối được $$S \subseteq \mathbb{R}^n$$, trò chơi $$\beta$$-siêu phẳng tuyệt đối giữa An và Bình diễn ra như sau:

1. An và Bình lần lượt thay phiên nhau đi, và Bình là người đi trước.
2. Đầu tiên Bình chọn một quả bóng bất kỳ $$B_1 = \mathbf{B}(\vec{x}_1, r_1)$$ với bán kính $$r_1 > 0$$.
3. Ở bước thứ $$i \ge 1$$, An chọn $$s_i$$-lân cận của một siêu phẳng $$\mathcal{L}_i$$ sao cho $$0 < s_i \le \beta r_i$$.
4. Ở bước thứ $$i + 1$$, Bình chọn một quả bóng $$B_{i+1} = \mathbf{B}(\vec{x}_{i+1}, r_{i+1})$$ sao cho $$r_{i+1} \ge \beta r_i$$ và:

$$\mathbf{B}(\vec{x}_{i+1}, r_{i+1}) \subseteq \mathbf{B}(\vec{x}_i, r_i) \setminus \mathcal{L}_i^{(s_i)}.$$

![Trò chơi siêu phẳng tuyệt đối](/public/epsilon/so-08/figures/fig02-2.svg)

An sẽ thắng nếu như:

$$S \cap \bigcap_{i=1}^{\infty} \mathbf{B}(\vec{x}_i, r_i) \neq \emptyset,$$

còn nếu không thì Bình thắng. Tập $$S$$ được gọi là một tập $$\beta$$-thắng cuộc siêu phẳng tuyệt đối nếu như An có chiến lược để luôn luôn thắng trong trò chơi $$\beta$$-siêu phẳng tuyệt đối (viết tắt là $$\beta$$-HAW) bất kể Bình có đi như thế nào đi nữa. $$S$$ được gọi là *thắng cuộc siêu phẳng tuyệt đối* (viết tắt là HAW) nếu như $$S$$ $$\beta$$-thắng cuộc siêu phẳng tuyệt đối với mọi $$0 < \beta < \frac{1}{3}$$.

**Lưu ý 15.** Khi $$n = 1$$, các ‘siêu phẳng’ $$\mathcal{L}$$ trên $$\mathbb{R}$$ đơn giản là các điểm. Khi đấy, trò chơi siêu phẳng tuyệt đối còn được gọi là trò chơi tuyệt đối được giới thiệu bởi McMullen trong [20].

**Lưu ý 16.** Trò chơi siêu phẳng tuyệt đối có thể được chơi ở trên một không gian metric tổng quát $$(X, \operatorname{dist})$$ mà trong đấy các siêu phẳng $$\mathcal{L}$$ có thể được thay thế bởi các tập đóng cho trước trong $$X$$. Trò chơi tổng quát này gọi là trò chơi $$\mathcal{H}$$-tuyệt đối[^13] đã được giới thiệu bởi Fishman, Simmons, và Urbanski [9], phát triển và áp dụng trong [14].

**Lưu ý 17.** Điều kiện $$\beta < 1/3$$ là để dù cho An có chọn như thế nào đi nữa, Bình cũng luôn có lựa chọn hợp lệ cho bước đi tiếp theo. Ta có thể chơi trò chơi siêu phẳng tuyệt đối trên một tập con $$X \subseteq \mathbb{R}^n$$ với mọi lựa chọn của Bình đều có tâm nằm trong $$X$$ nếu như điều kiện sau được thỏa mãn: Tồn tại $$\gamma, r_0 > 0$$ đủ nhỏ sao cho với mọi quả bóng $$\mathbf{B}(\vec{x}, r)$$ có tâm $$\vec{x} \in X$$ và bán kính $$0 < r < r_0$$ và với mọi siêu phẳng $$\mathcal{L}$$,

$$X \cap \left(\mathbf{B}(\vec{x}, r) \setminus \mathcal{L}^{(\gamma r)}\right) \neq \emptyset.$$

Điều kiện trên đảm bảo khi $$\beta$$ đủ nhỏ, trò chơi $$\beta$$-siêu phẳng tuyệt đối trên $$X$$ sẽ kéo dài vô hạn. Những tập $$X$$ thỏa mãn điều kiện này sẽ được gọi là $$\gamma$$-*siêu phẳng phân tán*[^14]. $$X$$ sẽ được gọi là *siêu phẳng phân tán* nếu như tồn tại $$\gamma > 0$$ sao cho $$X$$ là $$\gamma$$-siêu phẳng phân tán. Ví dụ: tập $$\mathbb{R}^n$$ là $$\frac{1}{3}$$-siêu phẳng phân tán, nhưng một đường thẳng trong không gian 3 chiều $$\mathbb{R}^3$$ không phải là một tập siêu phẳng phân tán.

**Lưu ý 18.** Nếu như $$X \subseteq \mathbb{R}$$ là một tập siêu phẳng phân tán, ta sẽ chơi trò chơi siêu phẳng tuyệt đối trên $$X$$ bằng cách bắt Bình phải chọn các quả bóng có tâm nằm trong $$X$$. Khi đấy các tập thắng cuộc sẽ được gọi là *HAW trên $$X$$*.

Một số tính chất quan trọng của các tập thắng cuộc trong trò chơi siêu phẳng tuyệt đối như sau:

**Định lý 19 ([1]).** *Giả sử như $$X \subseteq \mathbb{R}$$ là một tập siêu phẳng phân tán.*
*(i) Nếu $$S \subseteq \mathbb{R}$$ là một tập HAW thì $$\dim_H(S) = n$$.*
*(ii) Nếu $$S$$ là một tập HAW trên $$X$$, và $$Y \subseteq X$$ là một tập siêu phẳng phân tán, thì $$S$$ HAW trên $$Y$$.*
*(iii) Nếu $$S_1, S_2, \dots$$ là các tập HAW trên $$X$$ thì $$\bigcap_{i=1}^{\infty} S_i$$ cũng là một tập HAW trên $$X$$.*
*(iv) Giả sử như $$f : \mathbb{R}^n \to \mathbb{R}^n$$ là một vi phôi $$C^1$$, và $$S$$ là một tập HAW, thì $$f(S)$$ cũng là một tập HAW.*

Ý tưởng chính của chứng minh phần (i) của Định lý 19 là xây dựng trong $$S$$ một tập con giống như tập Cantor[^15] như sau: ở mỗi bước, ta chia nhỏ ‘quả bóng’ $$\mathbf{B}(\vec{x}_i, r_i)$$ thành các quả bóng con có phần trong đôi một không giao nhau với bán kính $$\beta r_i$$ và bỏ đi các quả bóng giao với $$(\beta r_i)$$-lân cận của siêu phẳng $$\mathcal{L}_i$$ trong chiến lược thắng cuộc của An. Tập giống Cantor nằm trong tập HAW $$S$$ này cho chúng ta một chặn dưới của chiều Hausdorff của $$S$$, và chặn dưới này sẽ tiến về $$n$$ khi $$\beta$$ tiến về $$0$$. Bạn đọc có thể xem thêm chứng minh đầy đủ ở [3, Định lý 2.2].

**Bài tập 20.** (a) Chứng minh rằng tập Cantor trên $$\mathbb{R}$$ là $$\frac{1}{9}$$-siêu phẳng phân tán.
(b) Có thể thay số $$\frac{1}{9}$$ bằng một số khác lớn hơn hay không?

## 4. Véc tơ xấp xỉ kém

Áp dụng Định lý 19, ta dễ dàng có được Định lý 8 suy ra các Định lý 5 và 7. Để chứng minh Định lý 8, chúng ta sẽ dùng *Bổ đề Đơn hình*[^16].

Bổ đề Đơn hình là mở rộng của quan sát sau trên $$\mathbb{R}$$: Cho $$k > 1$$, nếu như $$\frac{p}{q}$$ và $$\frac{p'}{q'}$$ là 2 số hữu tỉ khác nhau với mẫu số $$k^i \le q, q' < k^{i+1}$$, thì:

$$\left| \frac{p}{q} - \frac{p'}{q'} \right| = \left| \frac{pq' - p'q}{qq'} \right| \ge \frac{1}{qq'} > k^{-2i-2}.$$

Như vậy mọi đoạn thẳng trên $$\mathbb{R}$$ có bán kính $$0 < r < \frac{1}{2} k^{-2i-2}$$ có chứa nhiều nhất một số hữu tỉ $$\frac{p}{q}$$ với $$k^i \le q, q' < k^{i+1}$$.

Cho $$(n+1)$$ điểm $$\vec{x}_0, \vec{x}_1, \vec{x}_2, \dots, \vec{x}_n$$, sao cho $$n$$ véc tơ $$(\vec{x}_1 - \vec{x}_0), (\vec{x}_2 - \vec{x}_0), \dots, (\vec{x}_n - \vec{x}_0)$$ độc lập tuyến tính. *Đơn hình* với các đỉnh $$\{\vec{x}_0, \vec{x}_1, \dots, \vec{x}_n\}$$ được định nghĩa là:

$$\Delta(\vec{x}_0, \dots, \vec{x}_n) := \{\vec{x}_0 + a_1(\vec{x}_1 - \vec{x}_0) + \dots + a_n(\vec{x}_n - \vec{x}_0) : a_1, \dots, a_n \ge 0, a_1 + \dots + a_n \le 1\}.$$

Khi $$n = 1$$, $$\Delta(x_0, x_1)$$ là đoạn thẳng nối $$x_0$$ và $$x_1$$. Khi $$n = 2$$, $$\Delta(\vec{x}_0, \vec{x}_1, \vec{x}_2)$$ là hình tam giác với các đỉnh $$\vec{x}_0, \vec{x}_1, \vec{x}_2$$. Khi $$n = 3$$, $$\Delta(\vec{x}_0, \dots, \vec{x}_3)$$ là tứ diện với các đỉnh $$\vec{x}_0, \dots, \vec{x}_3$$.

Thể tích của đơn hình có thể được tính đơn giản như sau:

$$\lambda(\Delta(\vec{x}_0, \dots, \vec{x}_n)) = \frac{1}{n!} \lvert\det(\vec{x}_1 - \vec{x}_0, \vec{x}_2 - \vec{x}_0, \dots, \vec{x}_n - \vec{x}_0)\rvert.$$

**Bổ đề 21 (Bổ đề Đơn hình [15, Bổ đề 4]).** *Cho $$0 < \beta < \frac{1}{3}$$. Với mỗi $$k \in \mathbb{N}$$, gọi $$U_k$$ là tập các véc tơ hữu tỉ có mẫu nằm giữa $$\beta^{\frac{-n}{n+1}(k-1)}$$ và $$\beta^{\frac{-n}{n+1}k}$$:*

$$U_k := \left\{ \frac{\vec{p}}{q} : \vec{p} \in \mathbb{Z}^n, \beta^{\frac{-n}{n+1}(k-1)} \le q < \beta^{\frac{-n}{n+1}k} \right\}.$$

*Đặt $$V_n$$ là thể tích của quả bóng đơn vị trong $$\mathbb{R}^n$$. Với mọi:*

$$0 < r < \beta (n! V_n)^{-\frac{1}{n}}$$

*và với mọi $$\vec{x} \in \mathbb{R}^n$$, tồn tại một siêu phẳng $$\mathcal{L}_k$$ sao cho:*

$$U_k \cap \mathbf{B}\left(\vec{x}, \beta^{k-1} r\right) \subseteq \mathcal{L}_k.$$

**Bài tập 22.** Gọi $$\frac{\vec{p}_0}{q_0}, \frac{\vec{p}_1}{q_1}, \dots, \frac{\vec{p}_n}{q_n}$$ là $$(n+1)$$ điểm hữu tỉ trong $$U_k$$ sao cho $$n$$ véc tơ $$\left(\frac{\vec{p}_1}{q_1} - \frac{\vec{p}_0}{q_0}\right)$$, $$\left(\frac{\vec{p}_2}{q_2} - \frac{\vec{p}_0}{q_0}\right)$$, ..., $$\left(\frac{\vec{p}_n}{q_n} - \frac{\vec{p}_0}{q_0}\right)$$ độc lập tuyến tính. Tìm một cận dưới của $$\lambda\left(\Delta\left(\frac{\vec{p}_0}{q_0}, \frac{\vec{p}_1}{q_1}, \dots, \frac{\vec{p}_n}{q_n}\right)\right)$$.

**Bài tập 23.** Chứng minh Bổ đề Đơn hình 21.

*Chứng minh Định lý 8.* Cho $$0 < \beta < \frac{1}{3}$$ cố định bất kỳ. Xét trò chơi $$\beta$$-siêu phẳng tuyệt đối trên $$\mathbb{R}$$ với $$\mathbf{BA}_n$$ là tập đối tượng của An. Lưu ý rằng $$\mathbf{BA}_n$$ trù mật, nên nếu như bán kính của các lựa chọn của Bình không hội tụ về $$0$$, An sẽ thắng. An có thể đi bất kỳ cho đến khi bán kính của quả bóng Bình chọn nhỏ hơn $$\beta(n! V_n)^{-\frac{1}{n}}$$. Vì thế ta có thể giả sử rằng $$B_1 = \mathbf{B}(\vec{x}_1, r_1)$$ với $$r_1 < \beta(n! V_n)^{-\frac{1}{n}}$$, và $$\lim_{i \to \infty} r_i = 0$$.

Đặt $$c = \beta^2 r_1$$. Với mỗi $$k \in \mathbb{N}$$, gọi $$i_k$$ là lượt đi mà:

$$\beta^{k-1} r_1 \ge r_{i_k} > \beta^k r_1.$$

Với mỗi lượt không nằm trong dãy $$\{i_k\}_{k=1}^{\infty}$$, An có thể đi bất kỳ. Ở bước đi thứ $$i_k$$, theo Bổ đề Đơn hình 21, tồn tại siêu phẳng $$\mathcal{L}_k$$ sao cho:

$$U_k \cap \mathbf{B}(\vec{x}_k, r_{i_k}) \subseteq \mathcal{L}_k.$$

Bước đi ở lượt thứ $$i_k$$ của An sẽ là $$\left(\beta^{k+1} r_1\right)$$-lân cận của $$\mathcal{L}_k$$. Vì

$$B_{i_k + 1} \subseteq B_{i_j} \setminus \mathcal{L}_k^{\left(\beta^{k+1} r_1\right)},$$

với mọi $$\vec{y} \in B_{i_k + 1}$$ và với mọi $$\frac{\vec{p}}{q} \in U_k$$:

$$\left\| \vec{y} - \frac{\vec{p}}{q} \right\| \ge \beta^{k+1} r_1 = c \beta^{k-1} \ge \frac{c}{q^{1 + \frac{1}{n}}}.$$

Vì:

$$\bigcup_{k=1}^{\infty} U_k = \mathbb{Q}^n,$$

theo định nghĩa của $$\mathbf{BA}_n$$ (1.1),

$$\bigcap_{i=1}^{\infty} \mathbf{B}(\vec{x}_i, r_i) = \bigcap_{k=1}^{\infty} \mathbf{B}(\vec{x}_{i_k}, r_{i_k}) \in \mathbf{BA}_n.$$

Vì vậy, An có chiến lược để cho kết quả $$\bigcap_{i=1}^{\infty} \mathbf{B}(\vec{x}_i, r_i)$$ luôn giao với $$\mathbf{BA}_n$$. $$\square$$

**Lưu ý 24.** Một hệ quả thú vị của các kết quả trên là 2 tập rất nhỏ là tập Cantor $$\mathcal{C}$$ và tập các số xấp xỉ kém $$\mathbf{BA}_1$$ vẫn giao nhau, và phần giao cũng không nhỏ:

$$\dim_H(\mathbf{BA}_1 \cap \mathcal{C}) = \dim_H(\mathcal{C}) = \frac{\log 2}{\log 3}.$$

Không những thế, với mọi dãy số $$a_1, a_2, \dots$$, các dịch chuyển của $$\mathbf{BA}_1$$ bởi $$a_i$$ vẫn giao với tập Cantor:

$$\dim_H\left(\mathcal{C} \cap \bigcap_{i=1}^{\infty} (\mathbf{BA}_1 + a_i)\right) = \frac{\log 2}{\log 3}.$$

Kết quả này đã được chứng minh bởi Fishman [8] sử dụng trò chơi của Schmidt.

## Tài liệu tham khảo

[1] R. Broderick, L. Fishman, D. Kleinbock, A. Reich, và B. Weiss, *The set of badly approximable vectors is strongly $$C^1$$-incompressible*, Math. Proc. Cambridge Philos. Soc. **153**, no. 2 (2012), pp. 211–253.

[2] R. Broderick, L. Fishman, và D. Simmons, *Badly approximable systems of affine forms and incompressibility on fractals*, J. Number Theory **133** (2013), pp. 2186–2205.

[3] R. Broderick và D. Kleinbock, *Dimension estimates for sets of uniformly badly approximable systems of linear forms*, preprint (2013), arXiv:1311.5474.

[4] J. W. S. Cassels, *Simultaneous Diophantine approximation II*, Proc. Lon. Math. Soc. **3** (1955), pp. 435–448.

[5] H. Davenport, *Simultaneous Diophantine approximation*, Mathematika **1** (1954), pp. 51–72.

[6] K. J. Falconer, *Fractal Geometry: Mathematical Foundations and Applications* (1990), John Wiley & Sons.

[7] K. J. Falconer, *The geometry of fractal sets*, Cambridge Tracts in Math. **85** (1986), Cambridge Univ. Press.

[8] L. Fishman, *Schmidt’s game on fractals*, Israel J. Math. **171** (2009), pp. 77–92.

[9] L. Fishman, D. Simmons, và M. Urbanski, *Diophantine approximation and the geometry of limit sets in Gromov hyperbolic metric spaces*, sắp được đăng tại Mem. Amer. Math. Soc., arXiv:1301.5630.

[10] D. Gale và F. M. Stewart, *Infinite games with perfect information*, in: Contribution to the theory of games, Vol. II, Annals of Math. Studies **28** (1953), pp. 245–266.

[11] V. Jarník, *Diophantische approximationen und hausdorffsches mass*, Recueil Math. Moscow **36** (1929), pp. 371–382.

[12] A. Y. Khintchine, *Einige Sätze über Kettenbrüche, mit Anwendungen auf die Theorie der Diophantischen Approximationen*, Math. Ann. **92** (1924), pp. 115–125.

[13] A. Y. Khintchine, *Zur metrischen Theorie der Diophantischen Approximationen*, Math. Zeitschrift **24** (1926), pp. 706–713.

[14] D. Kleinbock và T. Ly, *Badly approximable S-numbers and absolute Schmidt games*, J. Number Theory **164** (2016), pp. 13–42.

[15] S. Kristensen, R. Thorn, và S. Velani, *Diophantine approximation and badly approximable sets*, Advances in Math. **203** (2006), pp. 132–169.

[16] Lý Ngọc Tuệ, *Xấp xỉ Diophantine trên $$\mathbb{R}$$ và Liên phân số*, Epsilon **4** (2015).

[17] Lý Ngọc Tuệ, *Xấp xỉ Diophantine trên $$\mathbb{R}^n$$ - Quy tắc Dirichlet và Hình học của số*, Epsilon **5** (2015).

[18] Lý Ngọc Tuệ, *Xấp xỉ Diophantine với độ đo - Định lý Khintchine*, Epsilon **6** (2015).

[19] Lý Ngọc Tuệ, *Trò chơi vô hạn với thông tin hoàn hảo*, Epsilon **7** (2016).

[20] C. McMullen, *Winning sets, quasiconformal maps and Diophantine approximation*, Geom. Funct. Anal. **20**, no. 3, (2010), pp. 726–740.

[21] W. M. Schmidt, *On badly approximable numbers and certain games*, Trans. Amer. Math. Soc. **123** (1966), pp. 178–199.

[22] W. M. Schmidt, *Badly approximable systems of linear forms*, J. Number Theory **1** (1969), pp. 139–154.

[^1]: $$\psi$$-approximable
[^2]: real algebraic number field of degree $$(n+1)$$
[^3]: uniformly bi-Lipschitz
[^4]: absolute game
[^5]: absolute winning
[^6]: hyperplane absolute winning
[^7]: $$C^1$$ diffeomorphism
[^8]: $$\delta$$-cover
[^9]: $$s$$-dimensional Hausdorff outer measure
[^10]: Cantor middle third set
[^11]: vì chúng ta dùng sup-norm, nên thật ra $$\mathbf{B}(\vec{x}, r)$$ là hình hộp vuông trong $$\mathbb{R}^n$$
[^12]: hyperplane
[^13]: $$\mathcal{H}$$-absolute game
[^14]: $$\gamma$$-hyperplane diffuse
[^15]: Cantor-like set
[^16]: Simplex Lemma
