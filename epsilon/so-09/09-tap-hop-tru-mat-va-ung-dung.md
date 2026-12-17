---
layout: epsilon_article
issue_slug: "so-09"
slug: "09-tap-hop-tru-mat-va-ung-dung"
section: "Giải tích"
title: "Tập hợp trù mật và ứng dụng"
author: "Kiều Đình Minh, Nguyễn Quang Khải"
pages: "55–67"
year: 2016
lang: vi
permalink: /epsilon/so-09/tap-hop-tru-mat-va-ung-dung/
---

*Kiều Đình Minh, Nguyễn Quang Khải (THPT chuyên Hùng Vương, Phú Thọ)*

*Trong bài viết này, các tập hợp được hiểu là tập con của $$\mathbb{R}$$.*

## 1. Tập hợp trù mật

**Định nghĩa 1.** Cho hai tập hợp $$A, X$$ với $$A \subset X$$. Ta nói rằng $$A$$ trù mật trong $$X$$ nếu với mọi $$x \in X$$ và mọi $$\varepsilon > 0$$ tồn tại $$\bar{x} \in A$$ sao cho $$\lvert \bar{x} - x\rvert < \varepsilon$$. Một cách tương đương, với mọi $$x, y \in X, x < y$$ tồn tại $$\bar{x} \in A$$ sao cho $$x < \bar{x} < y$$.

Nói một cách nôm na rằng, tập $$A$$ trù mật trong $$X$$ nếu mọi phần tử trong $$X$$ đều bị kiểm soát bởi những phần tử trong $$A$$ với khoảng cách bé tuỳ ý.

**Định lý 1.1.** Tập hợp $$A$$ trù mật trong tập hợp $$X$$ khi và chỉ khi với mọi $$x \in X$$, tồn tại dãy $$(x_n)$$ thoả mãn $$x_n \in A, \forall n \in \mathbb{N}$$ và $$\lim_{n \to +\infty} x_n = x$$ ($$\overline{A} = X$$).

**Chứng minh.** Thật vậy, nếu $$x \in A$$ thì chọn $$x_n = x, \forall n$$. Nếu $$x \notin A$$, theo định nghĩa ta có: Với mọi $$x \in X$$ và mọi $$\varepsilon > 0$$, tồn tại $$\bar{x} \in A$$ sao cho $$\lvert \bar{x} - x\rvert < \varepsilon$$. Mặt khác dễ thấy tồn tại dãy $$(\varepsilon_n)$$ thoả mãn $$0 < \varepsilon_n < \varepsilon, \forall n \in \mathbb{N}$$ sao cho mỗi $$n \in \mathbb{N}$$, tồn tại $$x_n \in A$$ thoả mãn $$\lvert x_n - \bar{x}\rvert < \varepsilon_n$$. Suy ra

$$\lvert x_n - x\rvert = \lvert x_n - \bar{x} + \bar{x} - x\rvert \leqslant \lvert x_n - \bar{x}\rvert + \lvert \bar{x} - x\rvert < \varepsilon_n + \varepsilon < 2\varepsilon,$$

do đó $$\lim_{n \to +\infty} x_n = x$$. Ngược lại là hiển nhiên.

**Nhận xét.** Nếu $$A$$ trù mật trong $$X$$ thì với mọi $$x \in X$$, tồn tại hai dãy $$(x_{n_1}), (x_{n_2}) \in A$$ thoả mãn:
(i) $$x_{n_1} < x < x_{n_2}, \forall n_1, n_2 \in \mathbb{N}$$.
(ii) $$\lim_{n_1 \to +\infty} x_{n_1} = \lim_{n_2 \to +\infty} x_{n_2} = x$$.

**Định lý 1.2.** Tập số hữu tỷ $$\mathbb{Q}$$ là trù mật trong tập số thực $$\mathbb{R}$$.

**Chứng minh 1.** Ta có nguyên lý Archimet “với $$x, y \in \mathbb{R}$$ sao cho $$x > 0, y \geqslant 0$$ thì luôn tồn tại $$n \in \mathbb{N}$$ sao cho $$y \leqslant nx$$”. Xét $$x, y \in \mathbb{R}, x < y$$. Đặt $$d = y - x > 0$$. Theo nguyên lý Archimet tồn tại $$n \in \mathbb{N}^*$$ sao cho $$nd > 1$$, suy ra $$\frac{1}{n} < d$$. Gọi $$m = [nx] + 1$$ thì $$m - 1 \leqslant nx < m$$ suy ra $$nx < m \leqslant nx + 1$$, suy ra tiếp $$x < \frac{m}{n} \leqslant x + \frac{1}{n} < x + d = y$$.

**Chứng minh 2.** Ta cần chỉ ra $$\forall a, b \in \mathbb{R}, \exists \frac{m}{n}$$ ($$m \in \mathbb{Z}, n \in \mathbb{Z}^+$$) sao cho $$a < \frac{m}{n} < b$$. Thật vậy, chọn $$n \in \mathbb{Z}^+$$ sao cho đoạn $$[na, nb]$$ có độ dài lớn hơn $$1$$ hay $$nb - na > 1$$ tức $$n > \frac{1}{b - a}$$. Khi đó tồn tại $$m \in (na, nb)$$, suy ra $$na < m < nb$$ suy ra $$a < \frac{m}{n} < b$$.

**Chứng minh 3.** Không mất tổng quát, ta cố định $$b$$ và đặt $$b - a = \varepsilon$$. Xét tập $$A = \{x \in \mathbb{Q} \mid x < b\}$$. Theo định nghĩa về Supremum: $$\forall \varepsilon > 0, \exists x_0$$ sao cho $$b - \varepsilon < x_0 < b$$. Như vậy ta chỉ cần chứng minh $$\sup A = b$$. Gọi $$\sup A = s$$. Xét $$n \in \mathbb{N}^*$$ ta chứng minh

$$s - \frac{1}{n} \leqslant b \leqslant s + \frac{1}{n}.$$

Bất đẳng thức bên trái là hiển nhiên vì $$\exists x^*$$ sao cho $$s - \frac{1}{n} < x^* < b$$. Giả sử $$s + \frac{1}{n} < b$$. Nếu $$s \in \mathbb{Q}$$ thì $$s + \frac{1}{n} \in A$$ và $$s + \frac{1}{n} > s$$ (vô lý). Nếu $$s \notin \mathbb{Q}$$ thì

$$w = \frac{1}{n + 1} + \frac{[(n + 1)s]}{n + 1} \in \mathbb{Q},$$

và thoả mãn $$s < w < s + \frac{1}{n}$$. Do đó $$w < b$$ hay $$w \in A$$ (vô lý). Suy ra $$\lvert b - s\rvert \leqslant \frac{1}{n}$$ suy ra tiếp $$\lim \lvert b - s\rvert = 0$$ tức $$b = s$$.

**Chứng minh 4.** Kí hiệu $$[a]$$ là phần nguyên của $$a$$. Ta có

$$[a] \leqslant a < [a] + 1 \Rightarrow \frac{[a]}{a} \leqslant 1 < \frac{[a] + 1}{a} \quad (a > 0).$$

Theo định lý giới hạn kẹp ta được $$\lim_{a \to +\infty} \frac{[a]}{a} = 1 = \lim_{a \to -\infty} \frac{[a] + 1}{a}$$. Cho $$x$$ là số thực dương, với mọi $$n \in \mathbb{N}^*$$, đặt $$x_n = \frac{[10^n x]}{10^n}$$ và $$x'_n = \frac{[10^n x] + 1}{10^n}$$. Hai dãy $$(x_n)$$ và $$(x'_n)$$ là các giá trị hữu tỉ gần đúng dưới và gần đúng trên của $$x$$ với độ chính xác $$10^{-n}$$. Dễ thấy $$x_n, x'_n \in \mathbb{Q}$$ và $$(x_n)$$ tăng còn $$(x'_n)$$ giảm. Ngoài ra $$\lim_{n \to +\infty} x_n = x$$ và $$\lim_{n \to +\infty} x'_n = x$$. Nếu $$x < 0$$ thì hai dãy số lập như trên sẽ tiến tới $$-x$$. Bởi vậy hai dãy số $$(-x_n)$$ và $$(-x'_n)$$ sẽ tiến tới $$x$$.

**Chứng minh 5.** Xét một số thực $$x$$ nào đó. Ta chứng minh rằng $$\forall \varepsilon > 0, \exists r \in \mathbb{Q} : \lvert r - x\rvert < \varepsilon$$. Thật vậy, nếu $$x \in \mathbb{Q}$$ thì ta chỉ cần chọn $$r = x$$. Ngược lại, $$x \notin \mathbb{Q}$$, xét biểu diễn thập phân vô hạn không tuần hoàn của $$x$$, $$x = a_0, a_1 a_2 \cdots a_n \cdots$$. Ta thấy $$\forall \varepsilon > 0, \exists n \in \mathbb{N} : \varepsilon > 10^{-n}$$. Khi đó, chọn $$r = a_0, a_1 a_2 \cdots a_{n+1} \in \mathbb{Q}$$ ta thấy ngay $$\lvert r - x\rvert < 10^{-n} < \varepsilon$$.

**Chú ý.** Tập số vô tỉ là trù mật trong tập số thực $$\mathbb{R}$$. Thật vậy, với mọi $$a, b \in \mathbb{Q}, a < b$$. Đặt $$e = b - a > 0$$, luôn tìm được số tự nhiên $$n$$ đủ lớn sao cho $$ne > 2$$. Khi đó $$n(b - a) > 2$$, suy ra $$nb > 2 + na$$. Chọn $$q = \sqrt{2} + na$$ là số vô tỉ, do $$\sqrt{2}$$ là số vô tỉ và $$na$$ là số hữu tỉ. Ta có

$$na < \sqrt{2} + na < 2 + na < nb \Rightarrow na < q < nb \Rightarrow a < \frac{q}{n} < b.$$

Vậy tồn tại $$m = \frac{q}{n}$$ là số vô tỉ thoả mãn.

**Định lý 1.3. (Kronecker)** Cho $$\theta$$ là một số vô tỉ. Kí hiệu $$\{x\} = x - [x]$$. Khi đó tập hợp $$\{\{n\theta\} \mid n \in \mathbb{Z}^+\}$$ là trù mật trong khoảng $$(0; 1)$$.

**Chứng minh.** Xét một khoảng $$\Delta = (a; b) \subset (0; 1)$$, ta sẽ chứng minh $$\exists n \in \mathbb{Z}^+ : \{n\theta\} \in (a; b)$$. Thật vậy, ta chia $$(0; 1)$$ thành một số hữu hạn các nửa khoảng $$\Delta_1, \Delta_2, \ldots, \Delta_{n_0}$$ sao cho độ dài của mỗi nửa khoảng đều nhỏ hơn một số thực dương $$\varepsilon$$ mà ta sẽ lựa chọn về sau. Khi đó, vì ta có thể tìm được vô hạn các giá trị $$n, m$$ sao cho $$n\theta + m \in [0; 1]$$ mà lại chỉ có hữu hạn các khoảng nên theo nguyên lý Dirichlet thì tồn tại các số nguyên dương $$n_1, n_2$$ ($$n_1 > n_2$$) và $$m_1, m_2$$ sao cho các số $$n_1\theta + m_1$$ và $$n_2\theta + m_2$$ thuộc cùng một khoảng $$\Delta_k$$ nào đó. Ta có

$$0 < (n_1 - n_2)\theta + (m_1 - m_2) < \varepsilon.$$

Bây giờ ta chọn $$\varepsilon$$ thoả mãn $$\varepsilon < \frac{b - a}{2}$$. Ta có

$$\frac{b - a}{(n_1 - n_2)\theta + (m_1 - m_2)} > \frac{b - a}{\varepsilon} > 2.$$

Do đó sẽ tồn tại một số nguyên $$k$$ nằm giữa $$\frac{a}{(n_1 - n_2)\theta + (m_1 - m_2)}$$ và $$\frac{b}{(n_1 - n_2)\theta + (m_1 - m_2)}$$, tức là

$$a < k((n_1 - n_2)\theta + (m_1 - m_2)) < b.$$

Bây giờ chọn $$N = k(n_1 - n_2)$$ thì số $$\{N\theta\} \in (a; b)$$. Vậy ta kết luận $$\{\{n\theta\} \mid n \in \mathbb{Z}^+\}$$ trù mật trong $$(0; 1)$$. Định lý được chứng minh xong.

**Định lý 1.4. (Thác triển hàm liên tục)** Cho hai hàm số $$f, g : X \to X$$, trong đó $$f$$ liên tục, $$g$$ liên tục hoặc đơn điệu và $$A$$ là tập trù mật trong $$X$$. Khi đó nếu $$f(x) = g(x), \forall x \in A$$ thì $$f(x) = g(x), \forall x \in X$$.

**Chứng minh.** Ta xét hai trường hợp:

a) $$g$$ là hàm liên tục: Theo định lý 1 thì $$\forall x \in X, \exists (x_n)_{n \geqslant 0} \in A : \lim_{n \to +\infty} x_n = x$$. Ta có $$f(x_n) = g(x_n), \forall n \in \mathbb{N}$$ suy ra $$\lim_{n \to +\infty} f(x_n) = \lim_{n \to +\infty} g(x_n) \Rightarrow f(x) = g(x)$$.

b) $$g$$ là hàm đơn điệu: Không mất tổng quát, giả sử $$g$$ là đơn điệu tăng. $$\forall x \in X, \exists x_{n_1}, x_{n_2} \in A$$ sao cho $$x_{n_1} < x < x_{n_2}$$ và $$\lim_{n_1 \to +\infty} x_{n_1} = \lim_{n_2 \to +\infty} x_{n_2} = x$$. Ta có

$$f(x_{n_1}) = g(x_{n_1}) < g(x) < g(x_{n_2}) = f(x_{n_2}).$$

Chuyển qua giới hạn ta được $$f(x) = g(x)$$.

Trong mọi trường hợp định lý đều được chứng minh.

**Nhận xét.** Từ định lý 2 và định lý 4 thì ta có nghiệm của phương trình hàm trên $$\mathbb{R}$$ khi biết hàm đó trên $$\mathbb{Q}$$ và tính liên tục hoặc đơn điệu trên $$\mathbb{R}$$. Tiêu biểu là lớp phương trình hàm Cauchy.

## 2. Một số ví dụ minh họa

**Ví dụ 1.** Cho dãy số thực dương $$(a_n)$$, tăng và không bị chặn. Chứng minh rằng tập hợp $$S_1 = \left\{\frac{m}{a_n} \;\middle\vert\; m, n \in \mathbb{N}^*\right\}$$ trù mật trong $$\mathbb{R}^+$$.

**Chứng minh.** Nhận xét rằng với mọi số $$\alpha > 0$$ và dãy $$(a_n)$$ có tính chất $$\lim_{n \to +\infty} a_n = +\infty$$ thì cũng có $$\lim_{n \to +\infty} \alpha a_n = +\infty$$. Xét $$p, q \in \mathbb{R}^+$$ thoả mãn $$p > q$$. Khi ấy $$\lim_{n \to +\infty} (p - q)a_n = +\infty$$. Do đó, tồn tại $$n_0 \in \mathbb{N}^*$$ sao cho

$$(p - q)a_{n_0} > 2 \Rightarrow pa_{n_0} > [pa_{n_0} - 1] > qa_{n_0}.$$

Chọn $$m_0 = [pa_{n_0}] - 1$$, ta có $$p > \frac{m_0}{a_{n_0}} > q$$. Vậy $$S_1$$ trù mật trong $$\mathbb{R}^+$$.

**Nhận xét.** Từ ví dụ này suy ra các tập $$\left\{\frac{m}{2^n} \;\middle\vert\; m, n \in \mathbb{N}^*\right\}$$, $$\left\{\frac{a_n}{m} \;\middle\vert\; m, n \in \mathbb{N}^*\right\}$$ trù mật trong $$\mathbb{R}^+$$.

**Ví dụ 2.** Giả sử $$\mathbb{N}^*$$ được chia thành hai tập con $$A$$ và $$B$$, mỗi tập chứa vô hạn phần tử. Đặt $$S_3 = \left\{\frac{a}{b} \;\middle\vert\; a \in A, b \in B\right\}$$. Chứng minh rằng tập $$S_3$$ trù mật trong $$[0; +\infty)$$.

**Chứng minh.** Do $$B$$ có vô hạn phần tử nên $$\forall k \in \mathbb{N}, \forall \varepsilon > 0, \exists b \in B$$ sao cho $$b > \frac{k}{2\varepsilon}$$. Do $$A$$ có vô hạn phần tử nên

$$b(x + \varepsilon) > b(x - \varepsilon) + k, \forall x \in [0; +\infty) \Rightarrow \exists a \in A : b(x + \varepsilon) > a > b(x - \varepsilon),$$

suy ra

$$x + \varepsilon > \frac{a}{b} > x - \varepsilon \Rightarrow \left\lvert x - \frac{a}{b}\right\rvert < \varepsilon.$$

Vậy $$S_3$$ trù mật trong $$[0; +\infty)$$.

**Nhận xét.** Nếu $$A$$ trù mật trong $$\mathbb{R}^+$$ thì $$B = \left\{\frac{1}{r} \;\middle\vert\; r \in A\right\}$$ cũng trù mật trong $$\mathbb{R}^+$$.

**Ví dụ 3.** Cho $$(a_n)_{n \geqslant 1}$$ là dãy số nguyên dương thoả mãn $$0 < a_{n+1} - a_n < \sqrt{a_n}, \forall n \in \mathbb{N}^*$$. Đặt $$S_4 = \left\{\frac{a_k}{a_l} \;\middle\vert\; k, l \in \mathbb{N}^*, k > l\right\}$$. Chứng minh rằng tập $$S_4$$ là trù mật trong $$(0; 1)$$.

**Chứng minh.** Ta chứng minh nhận định sau:

$$\forall 0 < x < y < 1, \exists k, l \in \mathbb{N}^*, k > l : x < \frac{a_k}{a_l} < y.$$

Thật vậy, từ giả thiết suy ra $$(a_n)$$ là dãy số nguyên dương tăng nên $$\lim_{n \to +\infty} a_n = +\infty$$. Suy ra rằng $$\forall x, y > 0, \exists l \in \mathbb{N}^*$$ sao cho $$\frac{a_1}{a_l} < x$$ và $$\frac{1}{\sqrt{a_l}} < y - x$$. Xét các phần tử của dãy số hữu hạn

$$\frac{a_1}{a_l} < \frac{a_2}{a_l} < \cdots < \frac{a_{l-1}}{a_l} < \frac{a_l}{a_l} = 1.$$

Khi đó với $$\forall k = 1, 2, \ldots, l - 1$$, ta đều có

$$\frac{a_{k+1}}{a_l} - \frac{a_k}{a_l} < \frac{\sqrt{a_k}}{a_l} < \frac{\sqrt{a_l}}{a_l} = \frac{1}{\sqrt{a_l}} < y - x.$$

Hơn nữa $$\frac{a_1}{a_l} < x$$ nên phải tồn tại $$k$$ sao cho $$x < \frac{a_k}{a_l} < y$$.

**Ví dụ 4.** Cho dãy số dương $$(a_n)$$ tăng thoả mãn $$\lim_{n \to +\infty} \frac{a_n}{n} = k, k \in \mathbb{R}^+$$ và dãy số dương $$(b_n)$$ tăng, không bị chặn. Chứng minh rằng tập $$S_5 = \left\{\frac{a_m}{b_n} \;\middle\vert\; m, n \in \mathbb{N}^*\right\}$$ trù mật trong $$\mathbb{R}^+$$.

**Chứng minh.** Xét $$p, q \in \mathbb{R}^+, p > q$$. Do $$\lim_{n \to +\infty} \frac{a_n}{n} = k$$ nên chọn $$\varepsilon > 0$$ sao cho $$\frac{p - q}{p + q} \cdot k > \varepsilon$$. Ta có, tồn tại $$N$$ sao cho

$$\left\lvert \frac{a_n}{n} - k\right\rvert < \frac{p - q}{p + q} \cdot k - \varepsilon, \forall n \geqslant N \Rightarrow \frac{2q}{p + q} \cdot k + \varepsilon < \frac{a_n}{n} < \frac{2p}{p + q} \cdot k - \varepsilon, \forall n \geqslant N.$$

Đặt $$\alpha = \frac{q}{\frac{2q}{p + q} k + \varepsilon} < \frac{p}{\frac{2p}{p + q} k - \varepsilon} = \beta$$. Theo ví dụ 1, tồn tại vô số bộ $$(m, n)$$ sao cho $$\alpha < \frac{n}{b_m} < \beta$$. Chú ý theo ví dụ 1 chỉ có sự tồn tại hữu hạn, nhưng sự tồn tại dẫn đến sự tồn tại vô hạn vì nếu ta chọn $$\alpha < \alpha_1 < \cdots < \alpha_n < \beta$$ thì giữa $$(\alpha_i, \alpha_j)$$ tồn tại một số, cho $$n \to +\infty$$ thì tồn tại vô số số. Do đó, có thể chọn $$n_0 > N$$ và $$m_0$$ sao cho

$$\alpha < \frac{n_0}{b_{m_0}} < \beta, \tag{2.1}$$

mà

$$\frac{2q}{p + q} k + \varepsilon < \frac{a_{n_0}}{n_0} < \frac{2p}{p + q} k - \varepsilon. \tag{2.2}$$

Nhân vế theo vế (2.1) và (2.2) ta có $$q < \frac{a_{n_0}}{b_{m_0}} < p$$. Vậy $$S_5$$ trù mật trong $$\mathbb{R}^+$$.

**Nhận xét.** Ta thấy rằng:

1) Tập $$\left\{m! \sin\frac{1}{n} \;\middle\vert\; m, n \in \mathbb{N}^*\right\}$$ trù mật trong $$\mathbb{R}^+$$.

2) Nếu $$\lim_{n \to +\infty} \frac{a_n}{n} = +\infty$$ thì bài toán không còn đúng nữa. Thật vậy, chọn $$a_n = 2^n, b_m = 2^m$$ thì $$S_5$$ không trù mật trong $$\mathbb{R}^+$$.

3) Nếu $$\lim_{n \to +\infty} \frac{a_n}{n} = 0$$ thì bài toán không còn đúng nữa. Thật vậy, chọn $$a_n = 2^k$$ nếu $$2^{2^k} \leqslant n \leqslant 2^{2^{k+1}} - 1$$ và $$b_m = 2^m$$ thì $$S_5$$ không trù mật trong $$\mathbb{R}^+$$.

**Ví dụ 5.** Chứng minh rằng tập $$S_6 = \{\sin n \mid n \in \mathbb{N}\}$$ trù mật trong $$[-1; 1]$$.

**Chứng minh.** Trước hết ta chứng minh rằng nếu $$\alpha$$ là một số vô tỉ dương, thì tập $$\{n - m\alpha \mid m, n \in \mathbb{N}\}$$ là trù mật trong $$\mathbb{R}^+$$ (có thể xem ví dụ 6). Để làm điều đó, lấy một khoảng $$(a; b), 0 < a < b$$ ta sẽ chỉ ra rằng khoảng này chứa ít nhất một phần tử của tập đã cho. Đặt $$\varepsilon = b - a > 0$$, tồn tại phần tử $$R_n = \frac{p_n}{q_n}$$ sao cho

$$0 < R_n - \alpha < \frac{1}{q_n^2}. \tag{2.3}$$

Thực vậy, lấy một số $$n$$ lẻ và chú ý rằng $$(q_n x_{n+1} + q_{n-1})q_n > q_n^2$$. Vì $$\lim_{n \to +\infty} q_n = +\infty$$, với $$n$$ đủ lớn ta có $$\frac{1}{q_n} < \varepsilon$$. Từ điều này và (2.3) suy ra $$0 < p_n - \alpha q_n < \frac{1}{q_n} < \varepsilon$$ với $$n$$ đủ lớn, do đó tồn tại $$n_0 \in \mathbb{N}$$ sao cho $$n_0(p_n - \alpha q_n) \in (a; b)$$.

Cho $$t \in [-1; 1]$$, tồn tại số thực $$x$$ sao cho $$t = \sin x$$. Từ nhận xét ở trên suy ra tồn tại các dãy các số nguyên dương $$\{m_n\}$$ và $$\{k_n\}$$ với $$x = \lim_{n \to +\infty} (m_n - 2\pi k_n)$$. Sử dụng tính liên tục của hàm $$\sin x$$ ta được

$$t = \sin x = \sin\left[\lim_{n \to +\infty} (m_n - 2\pi k_n)\right] = \lim_{n \to +\infty} \sin m_n.$$

Vậy mọi số thuộc khoảng $$[-1; 1]$$ đều là điểm giới hạn của tập $$S_6 = \{\sin n \mid n \in \mathbb{N}\}$$.

**Ví dụ 6.** Cho $$u, v \in \mathbb{R}^+$$. Chứng minh rằng tập hợp $$\{au + bv \mid a, b \in \mathbb{Z}\}$$ trù mật trong $$\mathbb{R}$$ khi và chỉ khi $$\frac{u}{v}$$ là một số vô tỷ.

**Chứng minh.** Ta có $$\{au + bv \mid a, b \in \mathbb{Z}\}$$ trù mật trong $$\mathbb{R}$$ nên $$\left\{a\frac{u}{v} + b \;\middle\vert\; a, b \in \mathbb{Z}\right\}$$ trù mật trong $$\mathbb{R}$$ do đó $$\left\{\left\{a\frac{u}{v}\right\} \;\middle\vert\; a \in \mathbb{Z}\right\}$$ trù mật trong $$(0; 1)$$, vì thế $$\frac{u}{v}$$ là số vô tỷ.

**Nhận xét.** Với $$u \neq 0, v \neq 0$$ thì bài toán vẫn đúng.

**Ví dụ 7.** Cho các số thực dương $$a, b$$ thoả mãn $$b[an] = a[bn], \forall n \in \mathbb{Z}^+$$. Chứng minh rằng $$a = b$$ hoặc cả $$a$$ và $$b$$ đều nguyên.

**Chứng minh.** Giả sử $$a \neq b$$ và cả $$a, b$$ đều vô tỷ, ta có

$$b[an] = a[bn] \Leftrightarrow ban - b\{an\} = abn - a\{bn\} \Leftrightarrow b\{an\} = a\{bn\}. \tag{2.4}$$

Không mất tổng quát, giả sử $$a > b$$, ta có

$$\frac{b}{a} = \frac{\{bn\}}{\{an\}}, \forall n \in \mathbb{Z}^+ \Rightarrow \frac{b}{a} > \{bn\}, \forall n \in \mathbb{Z}^+,$$

điều này vô lý do $$b$$ là số vô tỷ nên $$\{\{bn\} \mid n \in \mathbb{Z}^+\}$$ là trù mật trong $$(0; 1)$$. Do đó một trong hai số $$a, b$$ là hữu tỷ. Giả sử $$a \in \mathbb{Q}$$, khi đó tồn tại $$n_0 \in \mathbb{Z}^+$$ sao cho $$an_0 \in \mathbb{Z}^+ \Rightarrow \{an_0\} = 0$$. Do đó $$\{bn_0\} = 0 \Rightarrow b \in \mathbb{Q}$$. Đặt $$a = \frac{p}{q}, (p, q) = 1$$ và $$b = \frac{s}{t}, (s, t) = 1$$. Trong (2.4) cho $$n = q$$ có

$$0 = a\{bq\} \Rightarrow \{bq\} = 0 \Rightarrow bq \in \mathbb{Z}^+ \Rightarrow q \;\vdots\; t.$$

Tương tự, ta có $$t \;\vdots\; q$$. Vậy $$q = t$$, do đó (2.4) tương đương với

$$s\left\{\frac{pn}{q}\right\} = p\left\{\frac{sn}{q}\right\}, \forall n \in \mathbb{Z}^+.$$

Với $$q > 1$$, ta chọn $$n \equiv \frac{1}{s} \pmod q$$, suy ra

$$\left\{\frac{sn}{q}\right\} = \left\{\frac{1}{q}\right\} = \frac{1}{q} \Rightarrow s\left\{\frac{pn}{q}\right\} = p \cdot \frac{1}{q} = \frac{p}{q}.$$

Đặt $$pn = qk + r \Rightarrow s\left\{\frac{pn}{q}\right\} = s \cdot \frac{r}{q} \Rightarrow \frac{p}{q} = s \cdot \frac{r}{q} \Rightarrow p = s \cdot r \Rightarrow p \;\vdots\; s.$$

Tương tự có $$s \;\vdots\; p$$. Do đó $$p = s$$, vô lý do $$a \neq b$$, do vậy $$q = 1$$ và $$a, b \in \mathbb{Z}$$. Tóm lại hoặc $$a = b$$ hoặc $$a, b \in \mathbb{Z}$$.

**Ví dụ 8.** Cho $$a, b$$ là các số thực dương thoả mãn $$[2an + b]$$ chia hết cho $$2$$ với mọi số nguyên dương $$n$$. Chứng minh rằng $$a$$ là số nguyên dương.

**Chứng minh.** Nếu $$a$$ là số vô tỷ thì ta có

$$[2an + b] = [2\{an\} + b] + 2[an] \;\vdots\; 2, \forall n \in \mathbb{Z}^+ \Rightarrow [2\{an\} + b] \;\vdots\; 2, \forall n \in \mathbb{Z}^+. \tag{2.5}$$

Lại do $$\{\{an\} \mid n \in \mathbb{Z}^+\}$$ là trù mật trong $$(0; 1)$$. Suy ra tồn tại số nguyên dương $$n$$ mà $$[b + 2\{an\}]$$ không chia hết cho $$2$$. Thật vậy:
Nếu $$2k + 1 > b \geqslant 2k$$ thì chọn $$n$$ sao cho $$2k + 2 > 2\{an\} + b \geqslant 2k + 1$$.
Nếu $$2k + 2 > b \geqslant 2k + 1$$ thì chọn $$n$$ sao cho $$2k + 2 > 2\{an\} + b \geqslant 2k + 1$$. Điều này mâu thuẫn với (2.5) nên suy ra $$a$$ phải là số hữu tỷ. Nếu $$a$$ không nguyên thì đặt $$a = \frac{p}{q}, (p, q) = 1, q \in \mathbb{Z}^+, q > 1$$. Khi đó viết $$n = qt + r, 0 \leqslant r \leqslant q - 1$$ thì

$$[2an + b] = \left[2\left(pt + \frac{pr}{q}\right) + b\right] \;\vdots\; 2, \forall n \in \mathbb{Z}^+.$$

Chọn $$r = 0$$ thì $$[2pt + b] \;\vdots\; 2 \Rightarrow [b] \;\vdots\; 2$$. Do đó

$$[2an + b] = 2pt + [b] + \left[\frac{2pr}{q} + \{b\}\right] \;\vdots\; 2, \forall t \in \mathbb{Z}^+,$$

tương đương với

$$\left[\frac{2pr}{q} + \{b\}\right] \;\vdots\; 2, \forall t \in \mathbb{Z}^+,$$

hay là

$$\left[2\left\{\frac{pr}{q}\right\} + \{b\}\right] \;\vdots\; 2, \forall t \in \mathbb{Z}^+.$$

Mà $$3 > 2\left\{\frac{pr}{q}\right\} + \{b\} > 0$$ suy ra $$\left[2\left\{\frac{pr}{q}\right\} + \{b\}\right] \in \{0; 2\}$$. Ta xét hai trường hợp sau:

- Nếu tồn tại $$r_0 \neq 0$$ sao cho $$\left[2\left\{\frac{pr_0}{q}\right\} + \{b\}\right] = 0$$, thì

$$1 > 2\left\{\frac{pr_0}{q}\right\} + \{b\} > 0 \Rightarrow \frac{1}{2} > \left\{\frac{pr_0}{q}\right\} \Rightarrow \left\{\frac{p \cdot 2r_0}{q}\right\} = 2\left\{\frac{pr_0}{q}\right\},$$

và

$$2\left\{\frac{p \cdot 2r_0}{q}\right\} + \{b\} = 4\left\{\frac{pr_0}{q}\right\} + \{b\} > 2\left\{\frac{pr_0}{q}\right\} + \{b\}.$$

Cứ làm như vậy suy ra tồn tại số nguyên dương $$i$$ mà (vì mỗi lần thực hiện thì giá trị biểu thức tăng lên)

$$\begin{cases}
2\left\{\dfrac{p \cdot 2^i \cdot r_0}{q}\right\} + \{b\} < 1 \\
2\left\{\dfrac{p \cdot 2^{i+1} \cdot r_0}{q}\right\} + \{b\} > 1
\end{cases}$$

Khi đó

$$2\left\{\frac{p \cdot 2^{i+1} \cdot r_0}{q}\right\} + \{b\} = 4\left\{\frac{p \cdot 2^i \cdot r_0}{q}\right\} + \{b\} < 2\left(2\left\{\frac{p \cdot 2^i \cdot r_0}{q}\right\} + \{b\}\right) < 2.$$

Do đó

$$\left[2\left\{\frac{p \cdot 2^{i+1} \cdot r_0}{q}\right\} + \{b\}\right] = 1.$$

Gọi $$r_1$$ là số dư $$2^{i+1} \cdot r_0$$ khi chia cho $$q$$, suy ra vô lý.

- Nếu không tồn tại $$r_0 \neq 0$$ sao cho $$\left[2\left\{\frac{pr_0}{q}\right\} + \{b\}\right] = 0$$, thì với mọi $$r_0 \neq 0$$ ta có

$$\left[2\left\{\frac{pr_0}{q}\right\} + \{b\}\right] = 2 \Rightarrow 3 > 2\left\{\frac{pr_0}{q}\right\} + \{b\} > 2,$$

mà

$$1 > \{b\} > 0 \Rightarrow 2\left\{\frac{pr_0}{q}\right\} > 1 \Rightarrow \left\{\frac{pr_0}{q}\right\} > \frac{1}{2} \Rightarrow \left\{\frac{p \cdot 2r_0}{q}\right\} = 2 \cdot \left\{\frac{pr_0}{q}\right\} - 1 < \left\{\frac{pr_0}{q}\right\}.$$

Cứ làm như vậy, suy ra tồn tại số nguyên dương $$i$$ sao cho (vì mỗi lần thực hiện thì giá trị biểu thức giảm xuống)

$$\begin{cases}
2\left\{\dfrac{pr_0 \cdot 2^i}{q}\right\} + \{b\} > 2 \\
2\left\{\dfrac{pr_0 \cdot 2^{i+1}}{q}\right\} + \{b\} < 2
\end{cases}$$

Do $$2\left\{\frac{pr_0 \cdot 2^i}{q}\right\} + \{b\} > 2$$, nên

$$2\left\{\frac{pr_0 \cdot 2^{i+1}}{q}\right\} + \{b\} = 2\left(2\left\{\frac{pr_0 \cdot 2^i}{q}\right\} - 1\right) + \{b\} = 4\left\{\frac{pr_0 \cdot 2^i}{q}\right\} + \{b\} - 2 > 2\left\{\frac{pr_0 \cdot 2^i}{q}\right\} > 1.$$

Suy ra $$\left[2\left\{\frac{pr_0 \cdot 2^{i+1}}{q}\right\} + \{b\}\right] = 1$$. Chọn $$r_1$$ là số dư khi chia $$r_0 2^{i+1}$$ cho $$q$$ suy ra điều vô lý.

Tóm lại $$a \in \mathbb{Z}^+$$.

**Ví dụ 9.** Đặt $$A = \left\{\frac{2^m}{3^n} \;\middle\vert\; m, n \in \mathbb{Z}^+, 2^m > 3^n\right\}$$. Chứng minh rằng $$\inf(A) = 1$$.

**Chứng minh.** Ta đặt $$B = \{\log_3 a \mid a \in A\}$$. Khi đó ta phải chứng minh $$\inf(B) = \log_3 1 = 0$$. Ta thấy $$b > 0, \forall b \in B$$ suy ra $$\inf(B) \geqslant 0$$. Lại thấy với mỗi $$b \in B$$, $$b$$ có dạng $$n\log_3 2 - m$$. Với mỗi số nguyên dương $$n$$ mà $$n \cdot \log_3 2 > 1$$, xét $$m = [n\log_3 2] \in \mathbb{Z}^+$$. Khi đó, $$b = \{n\log_3 2\}$$. Lại thấy $$\log_3 2$$ là số vô tỷ dương nên theo định lý Kronecker thì $$\{\{n\log_3 2\} \mid n \in \mathbb{Z}^+\}$$ trù mật trong $$(0; 1)$$. Do đó tồn tại dãy số nguyên dương $$n_i$$ để $$b_i = \{n_i \log_3 2\} \to 0$$, khi $$i \to +\infty$$. Do vậy $$\inf(B) = 0$$, suy ra $$\inf(A) = 1$$.

**Ví dụ 10. (Putnam 1995)** Cho $$A(x) = \{[nx] \mid n \in \mathbb{Z}^+\}$$. Chứng minh rằng nếu $$a, b, c \in \mathbb{R}^+$$ thì $$A(a), A(b), A(c)$$ không thể là một phân hoạch của $$\mathbb{Z}^+$$.

**Chứng minh.** Giả sử phản chứng nếu $$a, b, c \in \mathbb{R}^+$$ thì $$A(a), A(b), A(c)$$ là một phân hoạch của $$\mathbb{Z}^+$$. Ta xét các trường hợp sau:

- Trong các số $$a, b, c$$ có ít nhất một số hữu tỷ, giả sử là $$a$$. Đặt $$a = \frac{p}{q}, (p, q) = 1, q \in \mathbb{Z}^+$$. Ta chứng minh tồn tại các số nguyên dương $$m, n$$ sao cho

$$[ma] = [nb]. \tag{2.6}$$

Nếu $$b \in \mathbb{Q}$$ thì tồn tại $$m, n \in \mathbb{Z}^+$$ mà $$\begin{cases} ma, nb \in \mathbb{Z}^+ \\ ma = nb \end{cases}$$. Khi đó ta có điều phải chứng minh. Nếu $$b \notin \mathbb{Q}$$ thì chọn $$m = qt, t \in \mathbb{Z}^+$$. Khi đó $$[ma] = \left[qt \cdot \frac{p}{q}\right] = pt$$. Do $$b \notin \mathbb{Q}$$ nên theo định lý Kronecker, tồn tại $$n_0 \in \mathbb{Z}^+$$ sao cho $$\{n_0 b\} < \frac{1}{p}$$. Khi đó

$$[(pn_0)b] = [p[n_0 b] + p\{n_0 b\}] = p[n_0 b] + [p\{n_0 b\}] = p[n_0 b].$$

Chọn $$t = [n_0 b]$$ thì ta có điều phải chứng minh. Vậy (2.6) đúng và do đó $$A(a) \cap A(b) \neq \varnothing$$, trái với giả thiết phản chứng.

- Cả ba số $$a, b, c$$ đều là vô tỷ. Xét $$n \in \mathbb{Z}^+$$ bất kỳ, khi đó số các số thuộc $$A(a)$$ mà nhỏ hơn hay bằng $$n$$ là số các số $$m \in \mathbb{Z}^+$$ thoả mãn

$$[am] \leqslant n \Leftrightarrow am - 1 < n \Leftrightarrow m < \frac{n + 1}{a} \Leftrightarrow m \leqslant \left[\frac{n + 1}{a}\right].$$

Do đó có $$\left[\frac{n + 1}{a}\right]$$ số thuộc $$A(a)$$ và nhỏ hơn hay bằng $$n$$. Tương tự với $$b, c$$. Khi đó (do giả sử)

$$\sum_{a, b, c} \left[\frac{n + 1}{a}\right] = n, \forall n \in \mathbb{Z}^+,$$

suy ra

$$\sum_{a, b, c} \frac{\left[\frac{n + 1}{a}\right]}{n + 1} = \frac{n}{n + 1}.$$

Cho $$n \to +\infty$$ có $$\sum_{a, b, c} \frac{1}{a} = 1$$, suy ra một trong ba số $$a, b, c$$ nhỏ hơn $$3$$, giả sử là $$a$$.

Ta nhắc lại định lý Beatty sau:
“Cho $$\alpha, \beta \in I^+ : \frac{1}{\alpha} + \frac{1}{\beta} = 1$$. Khi đó $$A(\alpha), A(\beta)$$ là một phân hoạch của $$\mathbb{Z}^+$$.”

Trở lại bài toán, do $$a \in I^+, a > 1$$ nên $$\frac{a}{a - 1} \in I^+$$ và $$\frac{a}{a - 1} > \frac{3}{2}$$. Khi đó $$A(a), A\left(\frac{a}{a - 1}\right)$$ là một phân hoạch của $$\mathbb{Z}^+$$. Khi đó $$A(b) \cup A(c) = A\left(\frac{a}{a - 1}\right)$$.

**Nhận xét.** Cho $$\alpha \in I, \alpha > \frac{3}{2}$$ và $$\beta \in \mathbb{R}^+$$ sao cho $$A(\beta) \subseteq A(\alpha)$$, khi đó $$\frac{\beta}{\alpha} \in \mathbb{Z}^+$$.

**Chứng minh.** Do $$A(\beta) \subseteq A(\alpha)$$ nên với mỗi $$m \in \mathbb{Z}^+$$ thì tồn tại $$n \in \mathbb{Z}^+$$ thoả mãn

$$[m\beta] = [n\alpha] \Rightarrow n\alpha - 1 < [m\beta] < n\alpha \Rightarrow \frac{[m\beta]}{\alpha} < n < \frac{[m\beta]}{\alpha} + \frac{1}{\alpha}. \tag{2.7}$$

Ta thấy nếu tồn tại $$m \in \mathbb{Z}^+$$ mà $$0 < \left\{\frac{[m\beta]}{\alpha}\right\} < 1 - \frac{1}{\alpha}$$ thì không tồn tại $$n \in \mathbb{Z}^+$$ thoả mãn (2.7), do đó

$$\left\{\frac{[m\beta]}{\alpha}\right\} \geqslant 1 - \frac{1}{\alpha}, \forall m \in \mathbb{Z}^+ \Leftrightarrow \left\{\frac{m\beta - \{m\beta\}}{\alpha}\right\} \geqslant 1 - \frac{1}{\alpha} \Leftrightarrow \left\{mx - \frac{\{m\beta\}}{\alpha}\right\} \geqslant 1 - \frac{1}{\alpha},$$

$$x = \frac{\beta}{\alpha} \Leftrightarrow \left\{\{mx\} - \frac{\{m\beta\}}{\alpha}\right\} \geqslant 1 - \frac{1}{\alpha}, \forall m \in \mathbb{Z}^+. \tag{2.8}$$

Nếu $$x \in I$$, khi đó với mỗi $$m \in \mathbb{Z}^+$$ có

$$\left[ \begin{array}{l} \{mx\} - \dfrac{\{m\beta\}}{\alpha} \geqslant 1 - \dfrac{1}{\alpha} \\ -\{mx\} + \dfrac{\{m\beta\}}{\alpha} \geqslant 1 - \dfrac{1}{\alpha} \end{array} \right. \Rightarrow \left[ \begin{array}{l} \{mx\} \geqslant 1 - \dfrac{1}{\alpha} + \dfrac{\{m\beta\}}{\alpha} \geqslant 1 - \dfrac{1}{\alpha} \\ \dfrac{\{m\beta\}}{\alpha} + \dfrac{1}{\alpha} - 1 \geqslant \{mx\} \end{array} \right. \Rightarrow \left[ \begin{array}{l} \{mx\} \geqslant 1 - \dfrac{1}{\alpha} \\ \dfrac{2}{\alpha} - 1 \geqslant \{mx\} \end{array} \right.$$

1) Nếu $$\frac{2}{\alpha} - 1 \leqslant 0$$ thì ta phải có $$\{mx\} \geqslant 1 - \frac{1}{\alpha}, \forall m \in \mathbb{Z}^+$$, trái với định lý Kronecker.
2) Nếu $$\frac{2}{\alpha} - 1 > 0$$ thì ta có $$1 - \frac{1}{\alpha} > \frac{2}{\alpha} - 1$$ do $$\alpha > \frac{3}{2}$$, suy ra với mọi $$m \in \mathbb{Z}^+$$ thì $$\{mx\} \notin \left(\frac{2}{\alpha} - 1; 1 - \frac{1}{\alpha}\right)$$ trái với định lý Kronecker.

Do đó $$x \notin I$$ suy ra $$x \in \mathbb{Q}$$.

Nếu $$x \notin \mathbb{Z}^+$$, đặt $$x = \frac{p}{q}, (p, q) = 1, q > 1$$. Xét $$m = qk + 1, k \in \mathbb{Z}^+$$, khi đó

$$\begin{aligned}
\left\{\{mx\} - \frac{\{m\beta\}}{\alpha}\right\} &= \left\{\left\{(qk + 1)\frac{p}{q}\right\} - \frac{\{(qk + 1)\beta\}}{\alpha}\right\} \\
&= \left\{\left\{\frac{p}{q}\right\} - \frac{\{k \cdot q\beta + \beta\}}{\alpha}\right\} \\
&= \left\{\{x\} - \frac{\{kp \cdot \alpha + \beta\}}{\alpha}\right\}.
\end{aligned} \tag{2.9}$$

Vì $$\alpha \in I$$ nên $$p\alpha \in I$$, do đó $$\{\{k(p\alpha)\} \mid k \in \mathbb{Z}^+\}$$ trù mật trên $$(0; 1)$$, từ đó suy ra $$\{\{k(p\alpha) + \beta\} \mid k \in \mathbb{Z}^+\}$$ trù mật trên $$(0; 1)$$, dẫn đến $$\left\{\frac{\{k(p\alpha) + \beta\}}{\alpha} \;\middle\vert\; k \in \mathbb{Z}^+\right\}$$ trù mật trên $$\left(0; \frac{1}{\alpha}\right)$$. Suy ra tồn tại $$k_0 \in \mathbb{Z}^+$$ sao cho

$$1 > \{x\} > \frac{\{k_0 p\alpha + \beta\}}{\alpha} > \{x\} + \frac{1}{\alpha} - 1 \quad \left(\text{do } 1 > \{x\} > \{x\} + \frac{1}{\alpha} - 1; \frac{1}{\alpha} > \{x\} + \frac{1}{\alpha} - 1\right).$$

Khi đó, từ (2.7) xét $$m = qk_0 + 1$$, ta có

$$\begin{aligned}
\left\{\{mx\} - \frac{\{m\beta\}}{\alpha}\right\} &= \left\{\{x\} - \frac{\{k_0 p\alpha + \beta\}}{\alpha}\right\} \\
&= \{x\} - \frac{\{k_0 p\alpha + \beta\}}{\alpha} \\
&< \{x\} - \left(\{x\} + \frac{1}{\alpha} - 1\right) = 1 - \frac{1}{\alpha},
\end{aligned}$$

trái với (2.8). Do đó $$x$$ phải thuộc $$\mathbb{Z}^+$$, hay $$\frac{\beta}{\alpha} \in \mathbb{Z}^+$$ và nhận xét được chứng minh.

Trở lại với bài toán, do

$$A(b) \cup A(c) = A\left(\frac{a}{a - 1}\right) \Rightarrow A(b), A(c) \subset A\left(\frac{a}{a - 1}\right),$$

mà $$\frac{a}{a - 1} > \frac{3}{2}$$ nên tồn tại $$b_0 \in \mathbb{Z}^+$$ sao cho $$b = \frac{a}{a - 1} \cdot b_0$$ và $$c_0 \in \mathbb{Z}^+$$ sao cho $$c = \frac{a}{a - 1} \cdot c_0$$. Đặt $$d = \frac{a}{a - 1} \cdot b_0 c_0$$ thì

$$A(d) \subset A(b), \quad A(d) \subset A(c),$$

điều này vô lý do $$A(b) \cap A(c) = \varnothing$$.

Vậy điều giả sử ban đầu là sai, do đó ta có điều phải chứng minh.

**Nhận xét.** Cho $$a_i \in \mathbb{R}^+ (i = 1, 2, \ldots, n)$$ đôi một phân biệt, khi đó nếu $$A(a_1), A(a_2), \ldots, A(a_n)$$ là một phân hoạch của $$\mathbb{Z}^+$$ thì $$n \in \{1; 2\}$$.

Tiếp theo chúng ta cùng nghiên cứu một số bài toán mà cách giải được dùng phương pháp của tập trù mật.

**Ví dụ 11. (France TST 2005)** Cho $$A \subset \mathbb{N}^*, A \neq \varnothing$$ sao cho $$\forall x \in A$$ thì $$4x, [\sqrt{x}] \in A$$. Chứng minh rằng $$A = \mathbb{N}^*$$.

**Chứng minh.** Ta gọi $$a_0$$ là số nguyên dương bé nhất thuộc $$A$$. Nếu $$a_0 > 1$$ thì $$[\sqrt{a_0}] \in A$$ và $$[\sqrt{a_0}] \leqslant \sqrt{a_0} < a_0$$, mâu thuẫn với cách chọn $$a_0$$ vì vậy $$a_0 = 1$$. Từ giả thiết suy ra

$$4^n \in A, \forall n \Rightarrow \left[\sqrt{4^n}\right] = 2^n \in A, \forall n \Rightarrow \left[(2^n)^{\frac{1}{2^m}}\right] \in A, \forall m, n. \tag{2.10}$$

Ta có nhận xét sau

$$\forall k \in \mathbb{N}^*, \exists m, n \in \mathbb{N}^* : k^{2^m} \leqslant 2^n < (k + 1)^{2^m}.$$

Thật vậy, chọn $$m \in \mathbb{N}^*$$ để $$2^m[\log_2(k + 1) - \log_2 k] \geqslant 2$$, khi đó

$$\log_2(k + 1)^{2^m} - \log_2 k^{2^m} \geqslant 2 \Rightarrow \exists n \in \mathbb{N}^* : \log_2 k^{2^m} \leqslant n < \log_2(k + 1)^{2^m},$$

suy ra

$$k^{2^m} \leqslant 2^n < (k + 1)^{2^m} \Rightarrow k = \left[(2^n)^{\frac{1}{2^m}}\right].$$

Từ (2.10) suy ra $$k \in A$$ nên $$\mathbb{N}^* \subset A$$. Do đó $$A = \mathbb{N}^*$$.

**Ví dụ 12. (VMO 1997, bảng A)** Cho số tự nhiên $$n > 1$$ không chia hết cho $$1997$$. Xét hai dãy số $$(a_i)$$ và $$(b_j)$$ được xác định như sau:

$$a_i = i + \frac{ni}{1997}, \quad i = 1, 2, \ldots, 1996, \qquad b_j = j + \frac{1997j}{n}, \quad j = 1, 2, \ldots, n - 1.$$

Xét tất cả các số của hai dãy trên và sắp thứ tự không giảm ta được $$c_1 \leqslant c_2 \leqslant \cdots \leqslant c_{1995+n}$$. Chứng minh rằng $$c_{k+1} - c_k < 2, \forall k = 1, 2, \ldots, 1994 + n$$.

**Chứng minh.** Thay $$1997$$ bởi số $$m$$ không là ước của $$n$$. Xét hai dãy số

$$a_i = i\left(1 + \frac{n}{m}\right), \quad i = 0, 1, \ldots, m, \qquad b_j = j\left(1 + \frac{m}{n}\right), \quad j = 0, 1, \ldots, n.$$

Ta có

$$a_0 = 0 < a_1 < \cdots < a_m = m + n, \qquad b_0 = 0 < b_1 < \cdots < b_n = m + n.$$

Nếu $$n < m$$ thì $$a_{i+1} - a_i = 1 + \frac{n}{m} < 2$$. Với mỗi $$k$$ mà $$1 \leqslant k \leqslant m + n - 2$$ thì tồn tại duy nhất $$j$$ để $$a_j \leqslant c_k < a_{j+1}$$ với $$0 \leqslant j \leqslant m - 1$$. Khi đó $$c_{k+1} \leqslant a_{j+1}$$ và

$$c_{k+1} - c_k \leqslant a_{j+1} - a_j < 2.$$

Nếu $$m < n$$ thì $$b_{j+1} - b_j = 1 + \frac{m}{n} < 2$$. Với mỗi $$k$$ mà $$1 \leqslant k \leqslant m + n - 2$$ thì tồn tại duy nhất $$j$$ để $$b_j \leqslant c_k < b_{j+1}$$ với $$0 \leqslant j \leqslant n - 1$$. Khi đó $$c_{k+1} \leqslant b_{j+1}$$ và

$$c_{k+1} - c_k \leqslant b_{j+1} - b_j < 2.$$

Ta có điều phải chứng minh.

**Ví dụ 13.** Với $$\alpha \geqslant 1$$ là một số thực sao cho $$\forall m, n \in \mathbb{N}^*, m \;\vdots\; n \Rightarrow [m\alpha] \;\vdots\; [n\alpha]$$. Chứng minh $$\alpha \in \mathbb{N}^*$$.

**Chứng minh.** Giả sử $$\alpha = t + r, t \in \mathbb{N}^*, 0 \leqslant r < 1$$. Từ giả thiết $$\forall k, n \in \mathbb{N}^*$$ sao cho $$[kn\alpha] \;\vdots\; [n\alpha]$$, ta có

$$[kn\alpha] = [knt + knr] = k[nt] + [knr] \equiv [knr] \pmod{nt},$$

suy ra $$\forall k, n \in \mathbb{N}^*$$. Lại có $$[knr] \;\vdots\; [n\alpha]$$. Cố định $$k$$, cho $$n \to +\infty$$ có $$nt \to +\infty$$ mà $$[knr]$$ bị chặn nên suy ra $$\{nr\} = 0 \Rightarrow r = 0 \Rightarrow \alpha = t \in \mathbb{N}^*$$. Ta có điều phải chứng minh.

**Ví dụ 14. (IMO 1997)** Cho $$x_1, x_2, \ldots, x_n \in \mathbb{R}$$ thoả mãn

$$\sum_{i=1}^n x_i = 1, \quad \lvert x_i\rvert \leqslant \frac{n + 1}{2}, \quad \forall 1 \leqslant i \leqslant n.$$

Chứng minh rằng tồn tại một hoán vị $$(y_1, y_2, \ldots, y_n)$$ của $$(x_1, x_2, \ldots, x_n)$$ sao cho

$$\left\lvert \sum_{i=1}^n i y_i \right\rvert \leqslant \frac{n + 1}{2}.$$

**Chứng minh.** Với mọi hoán vị $$\Pi = (y_1, y_2, \ldots, y_n)$$ của $$(x_1, x_2, \ldots, x_n)$$, ta kí hiệu $$S(\Pi)$$ là giá trị của tổng $$y_1 + 2y_2 + \cdots + ny_n$$. Đặt $$r = \frac{n + 1}{2}$$. Ta cần phải chứng minh rằng tồn tại $$\Pi$$ nào đó để $$\lvert S(\Pi)\rvert \leqslant r$$. Gọi $$\Pi_0$$ là hoán vị đồng nhất $$\Pi_0 = (x_1, x_2, \ldots, x_n)$$ và gọi $$\overline{\Pi}$$ là hoán vị đảo ngược $$\overline{\Pi} = (x_n, x_{n-1}, \ldots, x_1)$$. Nếu $$\lvert S(\Pi_0)\rvert \leqslant r$$ hoặc $$\lvert S(\overline{\Pi})\rvert \leqslant r$$, bài toán coi như được giải xong, do vậy, ta giả sử $$\lvert S(\Pi_0)\rvert > r$$ và $$\lvert S(\overline{\Pi})\rvert > r$$. Để ý

$$S(\Pi_0) + S(\overline{\Pi}) = (x_1 + 2x_2 + \cdots + nx_n) + (x_n + 2x_{n-1} + \cdots + nx_1) = (n + 1)(x_1 + x_2 + \cdots + x_n).$$

Ta suy ra $$S(\Pi_0) + S(\overline{\Pi}) = n + 1 = 2r$$. Nhưng vì $$\lvert S(\Pi_0)\rvert > r$$ và $$\lvert S(\overline{\Pi})\rvert > r$$ nên ta phải có $$S(\Pi_0)$$ và $$S(\overline{\Pi})$$ trái dấu nhau, nghĩa là một số thì lớn hơn $$r$$, còn một số thì nhỏ hơn $$-r$$. Từ $$\Pi_0$$, ta có thể thu được $$\Pi_m = \overline{\Pi}$$ bằng cách chuyển hai phần tử kề nhau. Nói cách khác, tồn tại một dãy các hoán vị $$\Pi_0, \Pi_1, \ldots, \Pi_m$$ sao cho $$\Pi_m = \overline{\Pi}$$ và với mỗi $$i$$ ($$i = 0, 1, \ldots, m - 1$$), hoán vị $$\Pi_{i+1}$$ có được từ $$\Pi_i$$ bằng cách hoán chuyển hai số hạng liên tiếp. Điều này có nghĩa rằng nếu $$\Pi_i = (y_1, y_2, \ldots, y_n)$$, $$\Pi_{i+1} = (z_1, z_2, \ldots, z_n)$$ thì tồn tại một chỉ số $$k \in \{1, 2, \ldots, n - 1\}$$ sao cho

$$z_k = y_{k+1}, \quad z_{k+1} = y_k, \quad z_j = y_j, \quad j \neq k, k + 1.$$

Do giả thiết $$\lvert x_i\rvert \leqslant r, \forall i = 1, 2, \ldots, n$$ nên ta có

$$\lvert S(\Pi_{i+1}) - S(\Pi_i)\rvert = \lvert kz_k + (k + 1)z_{k+1} - ky_k - (k + 1)y_{k+1}\rvert = \lvert y_k - y_{k+1}\rvert \leqslant 2r.$$

Điều này chứng tỏ rằng khoảng cách giữa hai số liên tiếp bất kỳ trong dãy số $$S(\Pi_0), \ldots, S(\Pi_m)$$ không lớn hơn $$2r$$. Mặt khác, có thể xem $$S(\Pi_0), S(\Pi_m)$$ là những điểm nằm trên đường thẳng thực, nằm ngoài đoạn $$[-r; r]$$, từ đó, suy ra rằng ít nhất một trong các số $$S(\Pi_i)$$ phải rơi vào đoạn đó; nói cách khác, tồn tại $$\Pi_i$$ để $$\lvert S(\Pi_i)\rvert \leqslant r$$.

Trên đây chúng tôi đã nói về khái niệm tập hợp trù mật cũng như một số ứng dụng của nó trong giải toán sơ cấp nhằm phục vụ cho các kỳ thi Olympic toán phổ thông. Việc tiếp tục nghiên cứu vấn đề này sẽ được nói trong chương trình toán ở bậc đại học và các bậc học tiếp theo.

## 3. Bài tập tự luyện

**Bài tập 1.** Cho $$X, Y$$ là hai tập con của $$\mathbb{R}$$ sao cho $$X$$ trù mật trong $$\mathbb{R}$$ và $$X \subset Y$$. Chứng minh rằng $$Y$$ trù mật trong $$\mathbb{R}$$.

**Bài tập 2.** Cho $$X \subset \mathbb{R}$$ và $$X$$ trù mật trong $$\mathbb{R}$$, và $$A$$ là tập con hữu hạn của $$X$$. Chứng minh rằng $$X \setminus A$$ trù mật trong $$\mathbb{R}$$.

**Bài tập 3.** Chứng minh rằng tồn tại vô số $$(m, n) \in \mathbb{Z}^2$$ sao cho $$\left[n\sqrt{2}\right] = 2^m$$.

**Bài tập 4. (Israel – Hungarian 1998)** Tìm tất cả $$\alpha \in \mathbb{R}$$ thoả mãn

$$\forall n \in \mathbb{N}^*, \exists m \in \mathbb{Z} : \left\lvert \alpha - \frac{m}{n}\right\rvert < \frac{1}{3n}.$$

**Bài tập 5.** Cho $$a > b$$ là hai số nguyên dương thoả mãn $$ab > 4$$. Chứng minh rằng tồn tại số nguyên dương $$l$$ sao cho $$b < \varphi(2^l) = 2^{l-1} < 2^l < a$$.

**Bài tập 6.** Cho tập hợp $$S = \left\{\sqrt{a} - \sqrt{b} \;\middle\vert\; a, b \in \mathbb{N}\right\}$$. Chứng minh rằng tập $$S$$ trù mật trong $$\mathbb{R}$$.

**Bài tập 7.** Cho các dãy số $$(a_n)_{n \geqslant 0}$$ và $$(b_m)_{m \geqslant 0}$$ thoả mãn đồng thời các điều kiện sau:

$$\lim_{n \to +\infty} a_n = \lim_{m \to +\infty} b_m = +\infty$$

và

$$\lim_{m \to +\infty} (b_{m+1} - b_m) = 0.$$

Chứng minh rằng tập $$S = \{a_n - b_m \mid m, n \in \mathbb{N}^*\}$$ là trù mật trong $$\mathbb{R}$$.

**Bài tập 8.** Cho $$(a_n)$$ và $$(b_n)$$ là hai dãy số dương, tăng ngặt và không bị chặn. Đặc biệt, tập hợp $$\{\lvert a_{n+1} - a_n\rvert \mid n \in \mathbb{N}^*\}$$ bị chặn. Chứng minh rằng tập hợp $$S = \left\{\frac{a_m}{b_n} \;\middle\vert\; m, n \in \mathbb{N}^*\right\}$$ trù mật trong $$\mathbb{R}^+$$.

**Bài tập 9.** Cho hàm $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thoả mãn các điều kiện sau:
(i) $$f$$ khả vi trên $$\mathbb{R}^+$$.
(ii) $$\lim_{x \to +\infty} f(x) = +\infty$$.
(iii) $$\lvert f'(x)\rvert < M, \forall x \in \mathbb{R}^+ \setminus (0; 1)$$.

Cho $$(b_n)$$ là dãy số dương, tăng và không bị chặn. Chứng minh khi đó tập $$S = \left\{\frac{f(m)}{b_n} \;\middle\vert\; m, n \in \mathbb{N}^*\right\}$$ trù mật trong $$\mathbb{R}^+$$. Do vậy tập $$\left\{\frac{\sqrt{m}}{2^n} \;\middle\vert\; m, n \in \mathbb{N}^*\right\}$$ trù mật trong $$\mathbb{R}^+$$.

**Bài tập 10.** Cho $$a, b \in \mathbb{Z}^+$$ sao cho $$s(an) = s(bn), \forall n \in \mathbb{Z}^+$$. Chứng minh rằng $$\log_2 \frac{a}{b} \in \mathbb{Z}$$. Trong đó, $$s(x)$$ là tổng các chữ số của $$x$$ viết trong hệ nhị phân.

## Tài liệu tham khảo

[1] Titu Andreescu, Gabriel Dospinescu, *Problems from the book*.
[2] Art of Problem Solving: `http://artofproblemsolving.com`
