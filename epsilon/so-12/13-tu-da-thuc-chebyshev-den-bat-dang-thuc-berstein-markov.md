---
layout: epsilon_article
issue_slug: "so-12"
slug: "13-tu-da-thuc-chebyshev-den-bat-dang-thuc-berstein-markov"
section: "Chuyên đề"
title: "Từ đa thức Chebyshev đến bất đẳng thức Berstein - Markov"
author: "Trịnh Đào Chiến"
pages: "125–141"
year: 2016
lang: vi
permalink: /epsilon/so-12/tu-da-thuc-chebyshev-den-bat-dang-thuc-berstein-markov/
---

*Trịnh Đào Chiến (Trường Cao đẳng Sư phạm Gia Lai)*

## Giới thiệu

Đa thức Chebyshev là một cầu nối đẹp giữa Đại số và Lượng giác, còn Định lí Berstein - Markov mô tả mối liên hệ giữa đa thức và đạo hàm của nó. Khi mới tiếp cận định nghĩa $$T_n(x) = \cos n\alpha$$ với $$x = \cos\alpha$$, nhiều người thường thấy có phần áp đặt, nhưng ẩn sau đó là một sự tinh tế tự nhiên: với mỗi $$x \in [-1, 1]$$, tồn tại duy nhất $$\alpha \in [0, \pi]$$ sao cho $$x = \cos\alpha$$ (trong đó $$x = -1 \Leftrightarrow \alpha = \pi$$ và $$x = 1 \Leftrightarrow \alpha = 0$$). Vì $$y = \cos x$$ giảm nghiêm ngặt trên $$[0, \pi]$$ (cho ánh xạ ngược $$\alpha = \arccos x$$ trên $$[-1, 1]$$), nên $$T_n(x) = T_n(\cos\alpha)$$ và $$\cos n\alpha$$ (theo công thức Moivre) đều là các đa thức bậc $$n$$ theo $$\cos\alpha$$; đặt điều kiện đồng nhất hai đa thức này cho ta khái niệm Đa thức Chebyshev, mang tên nhà toán học Nga Pafnuty Lvovich Chebyshev.

---

**Định nghĩa 1.** Đa thức $$T_n(x)$$, $$x \in \mathbb{R}$$, được gọi là *Đa thức Chebyshev loại 1* nếu thỏa mãn điều kiện

$$T_n(x) = \cos n\alpha, \quad \text{khi } x = \cos\alpha.$$

Nhận xét rằng:

$$T_0(x) = T_0(\cos\alpha) = \cos 0\alpha = \cos 0 = 1,$$

$$T_1(x) = T_1(\cos\alpha) = \cos 1\alpha = \cos\alpha = x,$$

$$T_2(x) = T_2(\cos\alpha) = \cos 2\alpha = 2\cos^2\alpha - 1 = 2x^2 - 1,$$

$$T_3(x) = T_3(\cos\alpha) = \cos 3\alpha = 4\cos^3\alpha - 3\cos\alpha = 4x^3 - 3x,$$

$$T_4(x) = T_4(\cos\alpha) = \cos 4\alpha = 8\cos^4\alpha - 8\cos^2\alpha + 1 = 8x^4 - 8x^2 + 1, \dots$$

Hơn nữa, với $$n \geqslant 2$$, vì $$\cos n\alpha + \cos(n - 2)\alpha = 2\cos\alpha\cos(n - 1)\alpha$$ nên ta có

$$T_n(x) = T_n(\cos\alpha) = \cos n\alpha = 2\cos\alpha\cos(n - 1)\alpha - \cos(n - 2)\alpha = 2x T_{n-1}(x) - T_{n-2}(x).$$

Vậy $$T_n(x)$$ được xác định theo hệ thức truy hồi:

$$T_0(x) = 1, \quad T_1(x) = x, \quad T_n(x) = 2x T_{n-1}(x) - T_{n-2}(x).$$

Dưới đây là một số tính chất của Đa thức Chebyshev loại 1.

**Tính chất 1.**
- a) $$T_n(x) = \cos(n\arccos x)$$ với mọi $$x \in [-1, 1]$$.
- b) $$\lvert T_n(x) \rvert \leqslant 1$$ với mọi $$x \in [-1, 1]$$.

*Chứng minh.* Thật vậy, với $$x \in [-1, 1]$$, ta có $$T_n(x) = \cos n\alpha = \cos(n\arccos x)$$. Suy ra $$\lvert T_n(x) \rvert \leqslant 1$$ với mọi $$x \in [-1, 1]$$.

**Tính chất 2.** $$T_n(x)$$ là đa thức với hệ số nguyên, bậc $$n$$, hệ số của $$x^n$$ bằng $$2^{n-1}$$ (với $$n \geqslant 1$$) và là hàm số chẵn khi $$n$$ chẵn, hàm số lẻ khi $$n$$ lẻ.

*Chứng minh.* Từ hệ thức truy hồi xác định $$T_n(x)$$ nêu trên, dễ dàng suy ra rằng $$T_n(x)$$ là đa thức với hệ số nguyên, bậc $$n$$, hệ số của $$x^n$$ bằng $$2^{n-1}$$.

Bây giờ, ta chứng minh tính chất cuối cùng bằng phương pháp quy nạp. Nhận xét rằng $$T_0(x) = 1$$ là hàm số chẵn, $$T_1(x) = x$$ là hàm số lẻ, $$T_2(x) = 2x^2 - 1$$ là hàm số chẵn, $$T_3(x) = 4x^3 - 3x$$ là hàm số lẻ. Khi đó, với mọi $$n \geqslant 2$$, ta có:
- Nếu $$n$$ là số chẵn, giả sử rằng $$T_{n-2}(x)$$ là hàm số chẵn và $$T_{n-1}(x)$$ là hàm số lẻ, thì ta có

$$T_n(-x) = 2(-x)T_{n-1}(-x) - T_{n-2}(-x) = 2(-x)\left(-T_{n-1}(x)\right) - T_{n-2}(x) = 2x T_{n-1}(x) - T_{n-2}(x) = T_n(x).$$

Do đó $$T_n(x)$$ là hàm số chẵn.
- Nếu $$n$$ là số lẻ, giả sử rằng $$T_{n-2}(x)$$ là hàm số lẻ và $$T_{n-1}(x)$$ là hàm số chẵn, thì ta có

$$T_n(-x) = 2(-x)T_{n-1}(-x) - T_{n-2}(-x) = 2(-x)\left(T_{n-1}(x)\right) - \left(-T_{n-2}(x)\right) = -2x T_{n-1}(x) + T_{n-2}(x) = -T_n(x).$$

Do đó $$T_n(x)$$ là hàm số lẻ.

**Tính chất 3.** $$T_n(x)$$ có đúng $$n$$ nghiệm phân biệt trên đoạn $$[-1, 1]$$, là

$$x_k = \cos\left(\frac{2k - 1}{2n}\pi\right), \quad k = 1, 2, \dots, n.$$

Hơn nữa, $$T_n(x)$$ đạt cực trị tại các điểm $$x_k^* = \cos\left(\frac{k\pi}{n}\right)$$, được gọi là các *điểm luân phiên* (hoặc là các *luân điểm*) của $$T_n(x)$$, với các giá trị cực trị tương ứng là $$T_n(x_k^*) = (-1)^k$$, $$k = 1, 2, \dots, n - 1$$ (và tại hai đầu mút $$k = 0, n$$).

*Chứng minh.* Với mỗi $$k = 1, 2, \dots, n$$, ta có

$$T_n(x_k) = \cos(n\arccos x_k) = \cos\left(n\arccos\left(\cos\left(\frac{2k - 1}{2n}\pi\right)\right)\right) = \cos\left(\frac{2k - 1}{2}\pi\right) = 0.$$

Hơn nữa, với mỗi $$k = 1, 2, \dots, n - 1$$, ta có

$$T_n'(x) = \frac{d}{dx}\left(\cos(n\arccos x)\right) = \frac{n\sin(n\arccos x)}{\sqrt{1 - x^2}}.$$

Do đó

$$T_n'(x_k^*) = \frac{n\sin(n\arccos x_k^*)}{\sqrt{1 - (x_k^*)^2}} = \frac{n\sin\left(n\arccos\left(\cos\left(\frac{k\pi}{n}\right)\right)\right)}{\sqrt{1 - \cos^2\left(\frac{k\pi}{n}\right)}} = \frac{n\sin(k\pi)}{\sin\left(\frac{k\pi}{n}\right)} = 0$$

và

$$T_n(x_k^*) = \cos\left(n\arccos\left(\cos\left(\frac{k\pi}{n}\right)\right)\right) = \cos(k\pi) = (-1)^k.$$

Ta nhắc lại rằng, hai hàm $$f(x)$$ và $$g(x)$$ bình phương khả tích trên đoạn $$[a, b]$$ được gọi là trực giao, tương ứng với một hàm trọng $$\omega(x)$$ xác định, liên tục, không âm trên đoạn đó nếu $$\int_a^b \omega(x) f(x) g(x)\,dx = 0$$.

**Tính chất 4.** Dãy đa thức $$\{T_n(x)\}$$ là dãy đa thức trực giao, tương ứng với hàm trọng là hàm mật độ $$\omega(x) = \frac{1}{\sqrt{1 - x^2}}$$ xác định trên khoảng mở $$(-1, 1)$$.

*Chứng minh.* Ta cần chứng minh rằng, các đa thức $$T_n(x)$$ xác định trên khoảng mở $$(-1, 1)$$, tương ứng với hàm trọng $$\omega(x) = \frac{1}{\sqrt{1 - x^2}}$$, sẽ thỏa mãn tính chất sau:

$$I = \int_{-1}^{1} \frac{T_n(x) T_m(x)}{\sqrt{1 - x^2}}\,dx = \begin{cases} 0, & \text{nếu } n \neq m, \\ \frac{\pi}{2}, & \text{nếu } n = m \neq 0, \\ \pi, & \text{nếu } n = m = 0. \end{cases}$$

Thật vậy, với $$n \geqslant 0, m \geqslant 0$$, ta có

$$I = \int_{-1}^{1} \frac{T_n(x) T_m(x)}{\sqrt{1 - x^2}}\,dx = \int_{-1}^{1} \cos(n\arccos x)\cos(m\arccos x)\frac{dx}{\sqrt{1 - x^2}}.$$

Với $$\alpha = \arccos x$$, ta có $$d\alpha = -\frac{dx}{\sqrt{1 - x^2}}$$. Vậy

$$I = -\int_{\pi}^{0} \cos(n\alpha)\cos(m\alpha)\,d\alpha = \int_{0}^{\pi} \cos(n\alpha)\cos(m\alpha)\,d\alpha = \int_{0}^{\pi} \frac{\cos(n + m)\alpha + \cos(n - m)\alpha}{2}\,d\alpha.$$

- Nếu $$n \neq m$$, thì

$$I = \left[\frac{1}{2(n + m)}\sin(n + m)\alpha + \frac{1}{2(n - m)}\sin(n - m)\alpha\right]_{0}^{\pi} = 0.$$

- Nếu $$n = m \neq 0$$, thì

$$I = \left[\frac{1}{2(n + m)}\sin(n + m)\alpha + \frac{\alpha}{2}\right]_{0}^{\pi} = \frac{\pi}{2}.$$

- Nếu $$n = m = 0$$, thì

$$I = \int_{0}^{\pi} d\alpha = \pi.$$

Ta có điều phải chứng minh.

---

Một cách tự nhiên, người ta nghĩ đến việc tương tự hóa Định nghĩa 1 đối với hàm sin.

**Định nghĩa 2.** Đa thức $$U_n(x)$$, $$x \in \mathbb{R}$$, bậc $$n$$, được gọi là *Đa thức Chebyshev loại 2* nếu thỏa mãn điều kiện

$$U_n(x) = \frac{\sin(n + 1)\alpha}{\sin\alpha}, \quad \text{khi } x = \cos\alpha.$$

Miền xác định của $$x$$ và $$\alpha$$ tương tự như đối với đa thức $$T_n(x)$$. Nhận xét rằng:

$$U_0(x) = U_0(\cos\alpha) = \frac{\sin\alpha}{\sin\alpha} = 1,$$

$$U_1(x) = U_1(\cos\alpha) = \frac{\sin 2\alpha}{\sin\alpha} = \frac{2\sin\alpha\cos\alpha}{\sin\alpha} = 2\cos\alpha = 2x,$$

$$U_2(x) = U_2(\cos\alpha) = \frac{\sin 3\alpha}{\sin\alpha} = \frac{\sin\alpha(4\cos^2\alpha - 1)}{\sin\alpha} = 4\cos^2\alpha - 1 = 4x^2 - 1,$$

$$U_3(x) = U_3(\cos\alpha) = \frac{\sin 4\alpha}{\sin\alpha} = \frac{\sin\alpha(8\cos^3\alpha - 4\cos\alpha)}{\sin\alpha} = 8\cos^3\alpha - 4\cos\alpha = 8x^3 - 4x, \dots$$

Hơn nữa, với $$n \geqslant 2$$, vì $$\sin(n + 1)\alpha + \sin(n - 1)\alpha = 2\cos\alpha\sin n\alpha$$ nên ta có

$$U_n(x) = U_n(\cos\alpha) = \frac{\sin(n + 1)\alpha}{\sin\alpha} = \frac{2\cos\alpha\sin n\alpha - \sin(n - 1)\alpha}{\sin\alpha} = 2\cos\alpha\frac{\sin n\alpha}{\sin\alpha} - \frac{\sin(n - 1)\alpha}{\sin\alpha} = 2x U_{n-1}(x) - U_{n-2}(x).$$

Vậy $$U_n(x)$$ được xác định theo hệ thức truy hồi:

$$\begin{cases} U_0(x) = 1, \; U_1(x) = 2x, \\ U_n(x) = 2x U_{n-1}(x) - U_{n-2}(x), \; n \geqslant 2. \end{cases}$$

Tương tự, ta có thể chứng minh các tính chất sau của Đa thức Chebyshev loại 2:

**Tính chất 5.**
- a) $$U_{n-1}(x) = \frac{\sin(n\arccos x)}{\sqrt{1 - x^2}}$$, với mọi $$x \in (-1, 1)$$.
- b) $$U_{n-1}(x) = \frac{1}{n} T_n'(x)$$.

**Tính chất 6.** $$U_n(x)$$ là đa thức với hệ số nguyên, bậc $$n$$ (hệ số của $$x^n$$ bằng $$2^n$$; hay với $$U_{n-1}$$ là bậc $$n - 1$$, hệ số cao nhất $$2^{n-1}$$), và là hàm số chẵn khi $$n$$ chẵn, hàm số lẻ khi $$n$$ lẻ.

**Tính chất 7.** $$\lvert U_{n-1}(x) \rvert \leqslant n$$ với mọi $$x \in (-1, 1)$$.

**Tính chất 8.** $$U_n(x)$$ có đúng $$n$$ nghiệm phân biệt trên đoạn $$[-1, 1]$$, là

$$x_k = \cos\left(\frac{k}{n + 1}\pi\right), \quad k = 1, 2, \dots, n.$$

**Tính chất 9.** Dãy đa thức $$\{U_n(x)\}$$ là dãy đa thức trực giao, tương ứng với hàm trọng là hàm mật độ $$\omega(x) = \sqrt{1 - x^2}$$ xác định trên khoảng đóng $$[-1, 1]$$.

---

Các nội dung trên cho thấy mối liên kết đẹp đẽ giữa Đại số và Lượng giác qua Đa thức Chebyshev, dẫn đến Định lí Berstein - Markov cùng nhiều ứng dụng trong toán phổ thông.

**Định lí 1 (Berstein).** Nếu $$t(x) = \frac{1}{2}a_0 + \sum_{k=1}^{n} (a_k\cos kx + b_k\sin kx)$$, thì

$$\lvert t'(x) \rvert \leqslant n \cdot \sup \lvert t(x) \rvert.$$

*Chứng minh.* Giả sử ngược lại rằng $$\sup \lvert t'(x) \rvert = nl$$, trong đó $$l > \sup \lvert t(x) \rvert$$. Vì $$t'(x)$$ là hàm liên tục nên tồn tại giá trị $$c$$ sao cho $$t'(c) = \pm nl$$. Giả sử rằng $$t'(c) = nl$$. Vì $$nl$$ là giá trị lớn nhất của $$t'$$, nên $$t''(c) = 0$$. Xét hàm số $$S(x) = l\sin n(x - c) - t(x)$$. Ta có $$r(x) = S'(x) = nl\cos n(x - c) - t'(x)$$. $$S(x)$$ và $$r(x)$$ đều có bậc $$n$$. Xét các điểm

$$u_0 = c + \frac{\pi}{2n}, \quad u_k = u_0 + \frac{k\pi}{n}, \; k = 1, 2, \dots, 2n.$$

Thế thì $$S(u_0) = l - t(u_0) > 0$$, $$S(u_1) = -l - t(u_1) < 0$$, ..., $$S(u_{2n}) = l - t(u_{2n}) > 0$$.

Mỗi khoảng $$(u_0, u_1), (u_1, u_2), \dots, (u_{2n-1}, u_{2n})$$ chứa một không-điểm của $$S(x)$$, nghĩa là $$S(y_i) = 0$$, trong đó $$u_i < y_i < u_{i+1}$$, $$i = 0, 1, \dots, 2n - 1$$. Dễ thấy $$y_{2n-1} < y_0 + 2\pi$$. Ta viết $$y_{2n} = y_0 + 2\pi$$. Thế thì $$S(y_{2n}) = S(y_0) = 0$$.

Bởi Định lí Rolle, tồn tại một không-điểm $$x_i$$ của $$r(x)$$ thuộc mỗi khoảng $$(y_i, y_{i+1})$$, $$i = 0, 1, \dots, 2n - 1$$. Dễ thấy rằng $$x_{2n-1} < x_0 + 2\pi$$. Ta có $$r(c) = nl - t'(c) = 0$$. Vì đa thức lượng giác $$r(x)$$ bậc $$n$$ chỉ có tối đa $$2n$$ không-điểm trên một chu kỳ (trừ khi đồng nhất $$0$$), nên suy ra rằng với một $$k$$ nào đó ta có $$c \equiv x_k \pmod{2\pi}$$. Nhưng $$r'(c) = -t''(c) = 0$$. Do đó $$c$$ (và như thế là $$x_k$$) là không-điểm bội ít nhất $$2$$ của $$r(x)$$, khiến $$r(x)$$ có ít nhất $$2n + 1$$ không-điểm (tính cả bội) trên một chu kỳ. Do đó $$r(x) \equiv 0$$ và $$S(x)$$ là hằng số. Tuy nhiên $$S(u_0) > 0$$ và $$S(u_1) < 0$$, mâu thuẫn. Ta có điều phải chứng minh.

**Hệ quả 1.** Nếu đa thức $$P(x)$$ có bậc $$n$$ và $$\lvert P(x) \rvert \leqslant M$$, với mọi $$x \in (-1, 1)$$, thì

$$\sqrt{1 - x^2}\,\lvert P'(x) \rvert \leqslant nM \quad \text{(tức } \lvert P'(x) \rvert \leqslant \frac{nM}{\sqrt{1 - x^2}}\text{)}.$$

*Chứng minh.* Đặt $$t(\alpha) = P(\cos\alpha)$$. Ta có $$t'(\alpha) = -\sin\alpha \cdot P'(\cos\alpha)$$. Áp dụng Định lí 1, ta có điều phải chứng minh.

**Hệ quả 2.** Giả sử đa thức lượng giác $$P(x) = \sum_{j=0}^{n} (a_j\cos jx + b_j\sin jx)$$ thỏa mãn điều kiện $$\lvert P(x) \rvert \leqslant 1$$ với mọi $$x \in \mathbb{R}$$. Thế thì ta có $$\lvert P'(x) \rvert \leqslant n$$ với mọi $$x \in \mathbb{R}$$.

Ta có kết quả sau:

**Bổ đề 1.** Giả sử

$$x_k = \cos\left(\frac{2k - 1}{2n}\pi\right), \quad k = 1, 2, \dots, n$$

là các không-điểm của Đa thức Chebyshev $$T_n(x)$$. Nếu đa thức $$P(x)$$ có bậc không vượt quá $$n - 1$$, thì

$$P(x) = \frac{1}{n} \sum_{k=1}^{n} (-1)^{k-1}\sqrt{1 - x_k^2}\, P(x_k) \frac{T_n(x)}{x - x_k}.$$

*Chứng minh.* Vì $$x_k = \cos\frac{(2k - 1)\pi}{2n}$$, nên $$n\arccos x_k = \frac{(2k - 1)\pi}{2}$$. Vậy

$$\sin(n\arccos x_k) = \sin\frac{(2k - 1)\pi}{2} = (-1)^{k-1}.$$

Suy ra

$$T_n'(x) = \left(\cos(n\arccos x)\right)' = \frac{n\sin(n\arccos x)}{\sqrt{1 - x^2}}.$$

Do đó

$$T_n'(x_k) = \frac{n\sin(n\arccos x_k)}{\sqrt{1 - x_k^2}} = \frac{n(-1)^{k-1}}{\sqrt{1 - x_k^2}}$$

hay $$n = (-1)^{k-1}\sqrt{1 - x_k^2}\, T_n'(x_k)$$.

Bây giờ, áp dụng Công thức nội suy Lagrange cho đa thức $$P(x)$$, với các mốc nội suy là $$x_k = \cos\frac{(2k - 1)\pi}{2n}$$, ta có

$$P(x) = \sum_{k=1}^{n} \left(P(x_k) \cdot \prod_{i=1, i\neq k}^{n} \frac{x - x_i}{x_k - x_i}\right).$$

Suy ra

$$nP(x) = n \cdot \sum_{k=1}^{n} \left(P(x_k) \cdot \prod_{i=1, i\neq k}^{n} \frac{x - x_i}{x_k - x_i}\right)$$

$$= \sum_{k=1}^{n} \left((-1)^{k-1}\sqrt{1 - x_k^2}\, T_n'(x_k)\right) \cdot \left(P(x_k) \cdot \prod_{i=1, i\neq k}^{n} \frac{x - x_i}{x_k - x_i}\right) = \sum_{k=1}^{n} \left((-1)^{k-1}\sqrt{1 - x_k^2}\, P(x_k) \cdot \frac{T_n(x)}{x - x_k}\right)$$

hay

$$P(x) = \frac{1}{n}\sum_{k=1}^{n} \left((-1)^{k-1}\sqrt{1 - x_k^2}\, P(x_k) \cdot \frac{T_n(x)}{x - x_k}\right).$$

Ta có điều phải chứng minh.

**Hệ quả 3.** Giả sử đa thức $$P_{n-1}(x)$$ có bậc không vượt quá $$n - 1$$, có hệ số cao nhất là $$a_0$$, thỏa mãn điều kiện

$$\sqrt{1 - x^2}\,\lvert P_{n-1}(x) \rvert \leqslant 1, \quad \forall x \in [-1, 1].$$

Thế thì, ta có $$\lvert a_0 \rvert \leqslant 2^{n-1}$$.

*Giải.* Ta viết đa thức đã cho dưới dạng Đa thức nội suy Lagrange theo các nút nội suy

$$x_k = \cos\left(\frac{2k - 1}{2n}\pi\right), \quad k = 1, 2, \dots, n,$$

là các nghiệm của Đa thức Chebyshev $$T_n(x)$$. Áp dụng Bổ đề 1, ta có

$$P_{n-1}(x) = \frac{1}{n}\sum_{k=1}^{n} (-1)^{k-1}\sqrt{1 - x_k^2}\, P_{n-1}(x_k) \frac{T_n(x)}{x - x_k}.$$

Suy ra

$$a_0 = \frac{2^{n-1}}{n} \sum_{k=1}^{n} (-1)^{k-1}\sqrt{1 - x_k^2}\, P_{n-1}(x_k).$$

Do đó

$$\lvert a_0 \rvert \leqslant \frac{2^{n-1}}{n} \sum_{k=1}^{n} \left\lvert \sqrt{1 - x_k^2}\, P_{n-1}(x_k) \right\rvert \leqslant \frac{2^{n-1}}{n} n = 2^{n-1}.$$

---

**Bổ đề 2.** Giả sử đa thức $$Q(x)$$ có bậc $$n - 1$$ và

$$\lvert Q(x) \rvert \leqslant \frac{1}{\sqrt{1 - x^2}}, \quad \forall x \in (-1, 1).$$

Thế thì $$\lvert Q(x) \rvert \leqslant n$$, $$\forall x \in [-1, 1]$$.

*Chứng minh.* Giả sử rằng $$-x_1 = x_n \leqslant x \leqslant x_1$$. Thế thì ta có

$$\sqrt{1 - x^2} \geqslant \sqrt{1 - x_1^2} = \sin\frac{\pi}{2n} \geqslant \frac{1}{n}.$$

Do đó Bổ đề đúng với $$x_n \leqslant x \leqslant x_1$$.

Nếu $$x_1 < x \leqslant 1$$ (hoặc $$-1 \leqslant x < x_n$$), thì bởi Bổ đề 1, ta có

$$\lvert Q(x) \rvert \leqslant \frac{1}{n}\left\lvert \sum_{k=1}^{n} \frac{T_n(x)}{x - x_k} \right\rvert.$$

Vì $$T_n(x) = 2^{n-1}\prod_{k=1}^{n} (x - x_k)$$, suy ra

$$\frac{T_n'(x)}{T_n(x)} = \sum_{k=1}^{n} \frac{1}{x - x_k}.$$

Do đó

$$\lvert Q(x) \rvert \leqslant \frac{1}{n}\lvert T_n'(x) \rvert.$$

Với $$x = \cos\alpha$$, ta có

$$T_n'(x) = \frac{n\sin n\alpha}{\sin\alpha}.$$

Khi đó, ta có $$\lvert T_n'(x) \rvert \leqslant n^2$$. Suy ra điều phải chứng minh.

---

**Bổ đề 3.** Cho đa thức lượng giác $$P(t) = a_1\sin t + a_2\sin 2t + \dots + a_n\sin nt$$, thỏa mãn điều kiện $$\lvert P(t) \rvert \leqslant 1$$, $$\forall t \in \mathbb{R}$$. Chứng minh rằng

$$\left\lvert \frac{P(t)}{\sin t} \right\rvert \leqslant n, \quad \forall t \in \mathbb{R} \setminus \{\dots, -2\pi, -\pi, 0, \pi, 2\pi, \dots\}.$$

*Giải.* Nhận xét rằng $$\frac{P(t)}{\sin t} = P_{n-1}(\cos t)$$. Đặt $$\cos t = x$$. Khi đó $$\lvert x \rvert \leqslant 1$$ và $$P(t) = \sin t \, P_{n-1}(\cos t) = \sqrt{1 - x^2}\, P_{n-1}(x)$$ (với $$t \in (0, \pi)$$). Nhận xét rằng $$P_{n-1}(x)$$ thỏa mãn các điều kiện của Bổ đề 2, nên $$\lvert P_{n-1}(x) \rvert \leqslant n, \forall x \in [-1, 1]$$. Do đó

$$\left\lvert \frac{P(t)}{\sin t} \right\rvert \leqslant n, \quad \forall t \in \mathbb{R} \setminus \{\dots, -2\pi, -\pi, 0, \pi, 2\pi, \dots\}.$$

---

Từ các kết quả trên, ta có định lí kinh điển sau:

**Định lí 2 (Berstein - Markov).** Giả sử đa thức $$P(x)$$ có bậc $$n$$, thỏa mãn điều kiện $$\lvert P_n(x) \rvert \leqslant 1, \forall x \in [-1, 1]$$. Khi đó

$$\lvert P_n'(x) \rvert \leqslant n^2, \quad \forall x \in [-1, 1].$$

Bất đẳng thức cuối cùng trong định lí trên được gọi là *Bất đẳng thức Berstein - Markov*.

*Chứng minh.* Đặt $$x = \cos\alpha$$. Khi đó, bởi giả thiết, ta có $$\lvert P(\cos\alpha) \rvert \leqslant 1$$.

Hơn nữa $$P(\cos\alpha)$$ có dạng $$P(\cos\alpha) = \sum_{k=0}^{n} (a_k\cos kx + b_k\sin kx)$$ (theo $$\alpha$$), nên áp dụng Định lí 1, ta có $$\lvert \sin\alpha \cdot P'(\cos\alpha) \rvert \leqslant n$$. Suy ra

$$\sqrt{1 - x^2}\left\lvert \frac{P'(x)}{n} \right\rvert \leqslant 1.$$

Do đó, áp dụng Bổ đề 2 cho $$Q(x) = \frac{P'(x)}{n}$$, ta có

$$\left\lvert \frac{P'(x)}{n} \right\rvert \leqslant n.$$

Suy ra điều phải chứng minh.

---

Khá nhiều bài toán bất đẳng thức ở phổ thông được thiết lập từ Bất đẳng thức Berstein - Markov nhưng có thể giải hoàn toàn bằng kiến thức sơ cấp.

**Bài toán 1 (Olympic sinh viên VN 2016 - Khối học sinh phổ thông).** Giả sử $$a$$ và $$b$$ là hai số thực sao cho $$\lvert ax + b \rvert \leqslant 1$$ khi $$\lvert x \rvert \leqslant 1$$. Chứng minh rằng:
- i) $$\lvert a \rvert \leqslant 1$$.
- ii) $$\lvert bx + a \rvert \leqslant 1$$ khi $$\lvert x \rvert \leqslant 1$$.

*Giải.* Bởi giả thiết $$\lvert ax + b \rvert \leqslant 1$$ khi $$\lvert x \rvert \leqslant 1$$, ta có $$\lvert a + b \rvert \leqslant 1$$ (khi $$x = 1$$) và $$\lvert -a + b \rvert \leqslant 1$$ (khi $$x = -1$$).
- i) Từ Bất đẳng thức tam giác, ta có $$\lvert 2a \rvert = \lvert (a + b) - (-a + b) \rvert \leqslant \lvert a + b \rvert + \lvert -a + b \rvert \leqslant 2$$. Suy ra $$\lvert a \rvert \leqslant 1$$. Ta có điều phải chứng minh.
- ii) Để chứng minh $$\lvert bx + a \rvert \leqslant 1$$ khi $$\lvert x \rvert \leqslant 1$$, ta chỉ cần kiểm tra tại $$x = \pm 1$$. Nói cách khác, ta cần kiểm tra rằng $$\lvert a + b \rvert \leqslant 1$$ và $$\lvert a - b \rvert \leqslant 1$$. Điều này đã được chứng minh ở câu i) ở trên.

---

Tương tự, xét đa thức $$P(x) = ax^2 + bx + c$$, thỏa mãn $$\lvert P(x) \rvert \leqslant 1, \forall x \in [-1, 1]$$. Áp dụng Bất đẳng thức Berstein - Markov, ta có $$\lvert P'(x) \rvert \leqslant n^2$$, hay $$\lvert 2ax + b \rvert \leqslant 4, \forall x \in [-1, 1]$$. Ta thiết lập được bài toán sau:

**Bài toán 2 (Olympic sinh viên VN 2016 - Khối học sinh phổ thông).** Giả sử $$a, b, c$$ là 3 số thực sao cho các giá trị của đa thức $$ax^2 + bx + c$$ tại $$1, 0, -1$$ đều thuộc đoạn $$[-1, 1]$$. Chứng minh rằng:
- i) $$\lvert 2ax + b \rvert \leqslant 4$$ khi $$\lvert x \rvert \leqslant 1$$.
- ii) $$\lvert cx^2 + bx + a \rvert \leqslant 2$$ khi $$\lvert x \rvert \leqslant 1$$.

*Giải.*
- i) Đặt $$d = a + b + c$$ và $$e = a - b + c$$. Khi đó, theo giả thiết, ta có

$$a = \frac{1}{2}(d + e) - c, \quad b = \frac{1}{2}(d - e).$$

Vậy

$$2a + b = (d + e) - 2c + \frac{1}{2}(d - e) = \frac{3}{2}d - 2c + \frac{1}{2}e.$$

Từ đó, theo bất đẳng thức tam giác, ta có

$$\lvert 2a + b \rvert \leqslant \frac{3}{2}\lvert d \rvert + 2\lvert c \rvert + \frac{1}{2}\lvert e \rvert \leqslant \frac{3}{2} + 2 + \frac{1}{2} = 4.$$

Hoàn toàn tương tự, ta cũng có $$\lvert 2a - b \rvert \leqslant 4$$, suy ra $$\lvert 2ax + b \rvert \leqslant 4$$ với mọi $$\lvert x \rvert \leqslant 1$$.
- ii) Ta có

$$cx^2 + bx + a = c(x^2 - 1) + \frac{d}{2}(1 + x) + \frac{e}{2}(1 - x).$$

Vậy, theo bất đẳng thức tam giác, khi $$\lvert x \rvert \leqslant 1$$, ta có

$$\lvert cx^2 + bx + a \rvert = \left\lvert c(x^2 - 1) + \frac{d}{2}(1 + x) + \frac{e}{2}(1 - x) \right\rvert \leqslant \lvert x^2 - 1 \rvert + \frac{1}{2}\lvert 1 + x \rvert + \frac{1}{2}\lvert 1 - x \rvert$$

$$= 1 - x^2 + \frac{1}{2}(1 + x + 1 - x) = 2 - x^2 \leqslant 2.$$

---

Tương tự, xét đa thức $$P(x) = ax^3 + bx^2 + cx + d$$, thỏa mãn $$\lvert P(x) \rvert \leqslant 1, \forall x \in [-1, 1]$$. Áp dụng Bất đẳng thức Berstein - Markov, ta có $$\lvert 3ax^2 + 2bx + c \rvert \leqslant 9, \forall x \in [-1, 1]$$. Ta thiết lập được bài toán sau:

**Bài toán 3 (Olympic sinh viên VN 2016 - Khối học sinh phổ thông).** Giả sử $$a, b, c, d$$ là bốn số thực sao cho các giá trị $$\alpha, \beta, \gamma, \delta$$ của đa thức $$ax^3 + bx^2 + cx + d$$ tương ứng tại $$-1, -\frac{1}{2}, \frac{1}{2}, 1$$ đều thuộc đoạn $$[-1, 1]$$. Chứng minh rằng:
- i) Với mọi số thực $$A, B$$, ta có đẳng thức $$\lvert A + B \rvert + \lvert A - B \rvert = 2\max\{\lvert A \rvert, \lvert B \rvert\}$$.
- ii) Bằng cách biểu diễn $$3ax^2 + 2bx + c$$ theo $$\alpha, \beta, \gamma, \delta$$ và $$x$$, hãy chứng minh rằng $$\lvert 3ax^2 + 2bx + c \rvert \leqslant 9$$ khi $$\lvert x \rvert \leqslant 1$$.
- iii) $$\lvert dx^3 + cx^2 + bx + a \rvert \leqslant 4$$ khi $$\lvert x \rvert \leqslant 1$$.

---

**Bài toán 4.** Cho $$a, b, c$$ là ba số thực và $$n$$ là một số nguyên dương. Giả sử đa thức $$f(x) = ax^{2n} + bx + c$$ có các giá trị tại $$1, 0, -1$$ đều thuộc đoạn $$[-1, 1]$$. Chứng minh rằng:
- i) $$\lvert f(x) \rvert \leqslant \frac{2n - 1}{\sqrt[2n-1]{4^n n^{2n}}} + 1$$ khi $$\lvert x \rvert \leqslant 1$$.
- ii) Với mỗi $$1 \leqslant M < \infty$$, ta có $$\lvert f(x) \rvert \leqslant 2M^{2n} - 1$$ khi $$1 \leqslant \lvert x \rvert \leqslant M$$.

*Giải.*
- i) Đặt $$d = f(1), e = f(-1), c = f(0)$$. Ta có $$a = \frac{1}{2}(d + e) - c$$, $$b = \frac{1}{2}(d - e)$$. Như vậy

$$f(x) = \frac{d}{2}(x^{2n} + x) + \frac{e}{2}(x^{2n} - x) + c(1 - x^{2n}).$$

Theo giả thiết, $$\max\{\lvert c \rvert, \lvert d \rvert, \lvert e \rvert\} \leqslant 1$$, nên dựa vào kết luận của Bài 3i) ở trên, khi $$\lvert x \rvert \leqslant 1$$, ta có

$$\lvert f(x) \rvert \leqslant \frac{1}{2}\left(\lvert x^{2n} + x \rvert + \lvert x^{2n} - x \rvert\right) + \lvert 1 - x^{2n} \rvert = \max\{x^{2n}, \lvert x \rvert\} + 1 - x^{2n} = 1 + \lvert x \rvert - x^{2n}.$$

  - *Cách 1.* Áp dụng Bất đẳng thức AM - GM cho $$2n$$ số không âm

$$x^{2n}, \; \underbrace{\frac{1}{\sqrt[2n-1]{4^n n^{2n}}}, \frac{1}{\sqrt[2n-1]{4^n n^{2n}}}, \dots, \frac{1}{\sqrt[2n-1]{4^n n^{2n}}}}_{2n - 1 \text{ số}},$$

ta có

$$x^{2n} + \frac{2n - 1}{\sqrt[2n-1]{4^n n^{2n}}} \geqslant 2n \sqrt[2n]{\frac{x^{2n}}{4^n n^{2n}}} = \lvert x \rvert.$$

Do đó

$$\lvert f(x) \rvert \leqslant \frac{2n - 1}{\sqrt[2n-1]{4^n n^{2n}}} + 1.$$

  - *Cách 2.* Ta có thể khảo sát hàm số $$y = g(t) = 1 + t - t^{2n}$$ với $$0 \leqslant t \leqslant 1$$. Dễ thấy

$$g'(t) = 1 - 2n t^{2n-1} > 0 \quad \text{khi } 0 \leqslant t < t_0 := \frac{1}{\sqrt[2n-1]{2n}},$$

$$g'(t) < 0 \quad \text{khi } t_0 < t \leqslant 1.$$

Vậy

$$\max_{0 \leqslant t \leqslant 1} g(t) = g(t_0) = 1 + t_0(1 - t_0^{2n-1}) = 1 + t_0 \frac{2n - 1}{2n} = 1 + \frac{2n - 1}{\sqrt[2n-1]{4^n n^{2n}}}.$$

Suy ra điều phải chứng minh.
- ii) Khi $$1 \leqslant \lvert x \rvert \leqslant M < \infty$$, bởi Bài toán 3i), ta có

$$\lvert f(x) \rvert \leqslant \frac{1}{2}\left(\lvert x^{2n} + x \rvert + \lvert x^{2n} - x \rvert\right) + \lvert 1 - x^{2n} \rvert = \max\{x^{2n}, \lvert x \rvert\} + x^{2n} - 1 = 2x^{2n} - 1 \leqslant 2M^{2n} - 1.$$

---

**Bài toán 5.** Cho đa thức với hệ số thực $$f(x) = ax^3 + bx^2 + cx + d$$ thỏa mãn $$\lvert f(x) \rvert \leqslant M, \forall x \in [-1, 1]$$ (với $$M > 0$$). Tìm giá trị lớn nhất của $$\lvert a \rvert$$, giá trị lớn nhất của $$\lvert b \rvert$$, giá trị lớn nhất của $$\lvert c \rvert$$, giá trị lớn nhất của $$\lvert d \rvert$$.

*Giải.* Đặt

$$\begin{cases} A = f(-1) = -a + b - c + d \\ B = f\left(-\frac{1}{2}\right) = -\frac{a}{8} + \frac{b}{4} - \frac{c}{2} + d \\ C = f\left(\frac{1}{2}\right) = \frac{a}{8} + \frac{b}{4} + \frac{c}{2} + d \\ D = f(1) = a + b + c + d \\ E = f(0) = d \end{cases}$$

Giải hệ trên theo ẩn $$a, b, c, d$$, ta được

$$\begin{cases} a = -\frac{2}{3}A + \frac{4}{3}B - \frac{4}{3}C + \frac{2}{3}D \\ b = \frac{1}{2}A + \frac{1}{2}D - E \\ c = \frac{1}{6}A - \frac{8}{6}B + \frac{8}{6}C - \frac{1}{6}D \\ d = E \end{cases}$$

Từ giả thiết $$\lvert A \rvert, \lvert B \rvert, \lvert C \rvert, \lvert D \rvert, \lvert E \rvert \leqslant M$$ ta suy ra $$\lvert a \rvert \leqslant 4M, \lvert b \rvert \leqslant 2M, \lvert c \rvert \leqslant 3M, \lvert d \rvert \leqslant M$$; xét $$f(x) = M(4x^3 - 3x)$$ và $$g(x) = M(2x^2 - 1)$$, ta thấy dấu đẳng thức xảy ra.

Vậy $$\max \lvert a \rvert = 4M$$, $$\max \lvert b \rvert = 2M$$, $$\max \lvert c \rvert = 3M$$, $$\max \lvert d \rvert = M$$.

---

**Bài toán 6.**
- i) Cho $$f(x) = 2x^2 + bx + c$$. Tìm $$b, c \in \mathbb{R}$$ sao cho $$\lvert f(x) \rvert \leqslant 1, \forall x \in [-1, 1]$$.
- ii) Cho $$f(x) = 4x^3 + ax^2 + bx + c$$. Tìm $$a, b, c \in \mathbb{R}$$ sao cho $$\lvert f(x) \rvert \leqslant 1, \forall x \in [-1, 1]$$.

*Giải.*
- i) Xét $$\lvert f(-1) \rvert, \lvert f(0) \rvert, \lvert f(1) \rvert \leqslant 1$$. Ta có $$\lvert 2 - b + c \rvert \leqslant 1$$, $$\lvert 2 + b + c \rvert \leqslant 1$$, $$\lvert c \rvert \leqslant 1$$. Tuy nhiên

$$4 = \lvert 2 - b + c + 2 + b + c - 2c \rvert \leqslant \lvert 2 - b + c \rvert + \lvert 2 + b + c \rvert + \lvert -2c \rvert \leqslant 4.$$

Vậy các bất đẳng thức trên đồng thời xảy ra dấu đẳng thức. Do đó $$b = 0, c = -1$$.

Ngược lại, với $$b = 0, c = -1$$, ta dễ dàng chứng minh được $$f(x) = 2x^2 - 1$$ thỏa mãn $$\lvert f(x) \rvert \leqslant 1, \forall x \in [-1, 1]$$.

- ii) Theo câu trên, kết quả thu được $$f(x)$$ là một Đa thức Chebyshev bậc hai và các điểm được chọn chính là các luân điểm của $$f(x)$$. Một cách tự nhiên, ta nghĩ đến kết quả ở câu này sẽ là một Đa thức Chebyshev bậc ba và các luân điểm sẽ là $$\cos\frac{k\pi}{3}$$, $$k = 0, 1, 2, 3$$.

Thật vậy, từ giả thiết, ta có $$\lvert f(-1) \rvert, \left\lvert f\left(-\frac{1}{2}\right) \right\rvert, \left\lvert f\left(\frac{1}{2}\right) \right\rvert, \lvert f(1) \rvert \leqslant 1$$. Do đó

$$\lvert 4 + a + b + c \rvert \leqslant 1, \quad \lvert -4 + a - b + c \rvert \leqslant 1,$$

$$\left\lvert \frac{1}{2} + \frac{1}{4}a + \frac{1}{2}b + c \right\rvert \leqslant 1, \quad \left\lvert -\frac{1}{2} + \frac{1}{4}a - \frac{1}{2}b + c \right\rvert \leqslant 1.$$

Nhận xét rằng, bất đẳng thức $$\lvert a_1 + a_2 + \dots + a_n \rvert \leqslant \lvert a_1 \rvert + \lvert a_2 \rvert + \dots + \lvert a_n \rvert$$ xảy ra dấu đẳng thức khi các $$a_i$$ cùng dấu. Với dự đoán $$a = 0, b = -3, c = 0$$, ta có

$$\lvert 8 + 2b \rvert \leqslant \lvert 4 + a + b + c \rvert + \lvert 4 - a + b - c \rvert \leqslant 2.$$

Suy ra $$\lvert 4 + b \rvert \leqslant 1$$ và

$$\lvert -1 - b \rvert \leqslant \left\lvert -\frac{1}{2} - \frac{1}{4}a - \frac{1}{2}b - c \right\rvert + \left\lvert -\frac{1}{2} + \frac{1}{4}a - \frac{1}{2}b + c \right\rvert \leqslant 2.$$

Cuối cùng, ta cần khử $$b$$. Ta có $$3 \leqslant \lvert 4 + b \rvert + \lvert -1 - b \rvert \leqslant 1 + 2 = 3$$.

Vậy dấu bằng ở tất cả các bất đẳng thức được xảy ra, hay $$a = 0, b = -3, c = 0$$.

Khi đó $$f(x) = 4x^3 - 3x$$, với mọi $$x \in [-1, 1]$$ bất kì. Tồn tại $$\alpha \in [0, \pi]$$ để $$x = \cos\alpha$$, suy ra $$f(x) = \cos 3\alpha \in [-1, 1]$$, chính là điều kiện đủ của bài toán.

---

**Bài toán 7 (Đề đề nghị Olympic 30/4 - 2013).** Tìm $$a, b, c \in \mathbb{R}$$ để $$\max_{\lvert x \rvert \leqslant 1} \lvert x^3 + ax^2 + bx + c \rvert$$ đạt giá trị nhỏ nhất.

*Giải.* Vì giả thiết chứa điều kiện $$\lvert x \rvert \leqslant 1$$ và đa thức đã cho là đa thức bậc 3, nên ta nghĩ đến việc xét các điểm là luân điểm của Đa thức Chebyshev bậc 3. Kí hiệu $$f(x) = \lvert x^3 + ax^2 + bx + c \rvert$$ và $$M = \max_{\lvert x \rvert \leqslant 1} f(x)$$. Ta có

$$f(1) = \lvert 1 + a + b + c \rvert, \quad f(-1) = \lvert 1 - a + b - c \rvert,$$

$$f\left(\frac{1}{2}\right) = \left\lvert \frac{1}{8} + \frac{a}{4} + \frac{b}{2} + c \right\rvert, \quad f\left(-\frac{1}{2}\right) = \left\lvert \frac{1}{8} - \frac{a}{4} + \frac{b}{2} - c \right\rvert.$$

Suy ra

$$f(1) + f(-1) \geqslant \lvert 2 + 2b \rvert, \quad f\left(\frac{1}{2}\right) + f\left(-\frac{1}{2}\right) \geqslant \left\lvert \frac{1}{4} + b \right\rvert.$$

Do đó

$$f(1) + f(-1) + 2\left(f\left(\frac{1}{2}\right) + f\left(-\frac{1}{2}\right)\right) \geqslant \frac{3}{2}.$$

Vậy $$6M \geqslant \frac{3}{2}$$ hay $$M \geqslant \frac{1}{4}$$.

Suy ra $$\max_{\lvert x \rvert \leqslant 1} \lvert x^3 + ax^2 + bx + c \rvert$$ đạt giá trị nhỏ nhất bằng $$\frac{1}{4}$$, khi $$a = c = 0, b = -\frac{3}{4}$$.

---

**Bài toán 8.** Cho $$x_1, x_2, \dots, x_n$$, $$n \geqslant 2$$, là các số thực phân biệt trong đoạn $$[-1, 1]$$. Chứng minh rằng

$$\frac{1}{t_1} + \frac{1}{t_2} + \dots + \frac{1}{t_n} \geqslant 2^{n-2},$$

với

$$t_k = \left\lvert \prod_{i=1, i\neq k}^{n} (x_i - x_k) \right\rvert, \quad k = 1, 2, \dots, n.$$

*Giải.* Áp dụng Công thức nội suy Lagrange cho Đa thức Chebyshev $$T_{n-1}(x)$$ bậc $$n - 1$$ tại $$n$$ điểm $$x_1, x_2, \dots, x_n$$, ta có

$$T_{n-1}(x) = \sum_{k=1}^{n} T_{n-1}(x_k) \frac{(x - x_1)\dots(x - x_{k-1})(x - x_{k+1})\dots(x - x_n)}{(x_k - x_1)\dots(x_k - x_{k-1})(x_k - x_{k+1})\dots(x_k - x_n)}.$$

Đồng nhất hệ số bậc $$n - 1$$ của 2 đa thức, ta có

$$2^{n-2} = \sum_{k=1}^{n} T_{n-1}(x_k) \frac{1}{(x_k - x_1)\dots(x_k - x_{k-1})(x_k - x_{k+1})\dots(x_k - x_n)}.$$

Ngoài ra, vì $$\lvert T_{n-1}(x) \rvert \leqslant 1, \forall \lvert x \rvert \leqslant 1$$ và $$x_k \in [-1, 1], \forall k = 1, 2, \dots, n$$, nên

$$2^{n-2} \leqslant \sum_{k=1}^{n} \frac{\lvert T_{n-1}(x_k) \rvert}{\lvert (x_k - x_1)\dots(x_k - x_{k-1})(x_k - x_{k+1})\dots(x_k - x_n) \rvert} \leqslant \sum_{k=1}^{n} \frac{1}{t_k}.$$

Ta có điều phải chứng minh.

## Tài liệu tham khảo

[1] Trịnh Đào Chiến, Huỳnh Minh Thuận, *Một số ứng dụng của Đa thức nội suy Lagrange*, Tạp chí Khoa học Trường Đại học Quy Nhơn, tập II, số 3, năm 2008.

[2] Trần Nam Dũng, *Đa thức*, file pdf, nguồn Internet.

[3] Nguyễn Văn Mậu, *Đa thức đại số và phân thức hữu tỉ*, Nhà xuất bản Giáo dục 2002.

[4] Đề thi và đáp án Olympic sinh viên Việt Nam 2016 (Khối học sinh phổ thông).

[5] J.C. Mason, D.C. Handscomb, *Chebyshev polynomials*, CHAPMAN and HALL/CRC - A CRC Press Company Boca Raton London New York Washington, D.C - 2003 by CRC Press LLC, chapter 1 - 2 (file pdf, Internet).
