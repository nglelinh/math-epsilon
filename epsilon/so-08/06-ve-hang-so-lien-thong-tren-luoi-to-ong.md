---
layout: epsilon_article
issue_slug: "so-08"
slug: "06-ve-hang-so-lien-thong-tren-luoi-to-ong"
section: "Toán học hiện đại"
title: "Về hằng số liên thông trên lưới tổ ong"
author: "Huỳnh Công Bằng"
pages: "33–46"
year: 2016
lang: vi
permalink: /epsilon/so-08/ve-hang-so-lien-thong-tren-luoi-to-ong/
---

*Huỳnh Công Bằng – Ecole Normale Supérieure de Lyon*

Hằng số liên thông trên một mạng lưới là đại lượng liên quan đến số lượng đường đi không tự cắt trên lưới đó (lưới có thể là ô vuông, hay lục giác (lưới tổ ong), ...). Vào năm 1982, một lập luận dựa trên gas coulomb của Nienhuis dự đoán rằng trên mạng lưới lục giác, hằng số liên thông bằng $$\sqrt{2 + \sqrt{2}}$$. Điều này đã được chứng minh chi tiết bởi Duminil-Copin và Smirnov bằng cách sử dụng phương pháp *“parafermionic”*.

![Mạng lưới lục giác và miền Omega](/public/epsilon/so-08/figures/fig06-1.svg)

## 1. Giới thiệu

Ký hiệu $$c_n$$ là số đường đi không tự cắt (SAW) trên mạng lưới lục giác $$H$$ với độ dài $$n$$ và bắt đầu từ $$O$$. Ta có:

$$c_n \ge (\sqrt{2})^n$$

Điều này có được bằng cách đếm số đường đi lên phía trên và đi xuống phía dưới ở bước thứ $$2k + 1$$ và số đường đi ngang ở bước thứ $$2k + 2$$ với $$k \in \mathbb{N}$$.

Ta có thể cắt một đường đi SAW có độ dài $$m + n$$ thành hai phần SAW có độ dài $$n$$ và $$m$$. Do đó

$$c_{m+n} \le c_m \cdot c_n.$$

Theo bổ đề subadditivity, ta có

$$\lim c_n^{\frac{1}{n}} = \mu \in (\sqrt{2}, 2) \text{ and } c_n \ge \mu^n, \; \forall n$$

vì $$\mu = \lim_n c_n^{\frac{1}{n}} = \inf_n (c_n^{\frac{1}{n}})$$.

**Định lý 1.** *Đối với mạng lưới lục giác, ta có $$\mu = \sqrt{2 + \sqrt{2}}$$.*

Một vài ký hiệu: Ta sẽ làm việc trên những trung điểm của các cạnh của $$H$$. Tập hợp tất cả những điểm đó là $$H^\diamond$$.

Ta viết $$a \in H^\diamond$$, $$\gamma : a \to E$$ nghĩa là $$\gamma$$ bắt đầu tại $$a$$ và kết thúc tại một điểm trong $$E \subset H^\diamond$$.

$$l(\gamma) = \#\{a \in H : a \in \gamma\}$$ là độ dài của $$\gamma$$ (Vì là số các đỉnh thuộc $$\gamma$$).

Ta định nghĩa hàm số sau đây:

$$z(x) = \sum_{\gamma : a \to H^\diamond} x^{l(\gamma)} \text{ for } x > 0.$$

Ta có

$$z(x) = \sum_{\gamma : a \to H^\diamond} x^{l(\gamma)} = \sum_n c_n \cdot x^{l(\gamma)} = \sum_n c_n \cdot x^n \sim \sum_n (\mu x)^n.$$

Do đó,

- Nếu $$x < \frac{1}{\mu}$$ thì $$z(x) < +\infty$$.
- Nếu $$x > \frac{1}{\mu}$$ thì $$z(x) = +\infty$$.

Khi đó, ta chỉ cần chứng minh

$$z(x) < +\infty \text{ nếu } x < \frac{1}{\sqrt{2 + \sqrt{2}}}$$

và

$$z(x) = +\infty \text{ nếu } x = \frac{1}{\sqrt{2 + \sqrt{2}}}.$$

Ta đặt $$x_c = \frac{1}{\sqrt{2 + \sqrt{2}}}$$ với $$j = e^{\frac{2i\pi}{3}}$$.

## 2. Cầu

Trong mục này, ta định nghĩa một lớp của SAW là cầu và ta sẽ chứng minh rằng số cầu sẽ tăng tỉ lệ với số SAW ($$\sim \mu^n$$) và từ đó ta có thể chứng minh rằng

$$\mu_b(H) = \sqrt{2 + \sqrt{2}}.$$

**Định nghĩa 1.** *Một cầu $$n$$-bước là một SAW có $$n$$-bước $$\gamma$$ sao cho*

$$\gamma_1(0) < \gamma_1(i) \le \gamma_1(n) \quad \forall i = 1, 2, 3, \dots, n.$$

*trong đó $$\gamma_1(i)$$ là tọa độ đầu tiên $$\gamma(i)$$.*

Ký hiệu $$b_n$$ là một cầu $$n$$-bước với $$\gamma(0) = 0$$. Ta đặt $$b_0 = 1$$.

Ta có $$b_{m+n} \ge b_m \cdot b_n$$, do đó

$$\mu_b = \lim_{n \to +\infty} b_n^{\frac{1}{n}} = \sup_n b_n^{\frac{1}{n}}.$$

Hơn nữa, $$b_n \le \mu_b^n \le \mu^n$$.

**Định nghĩa 2.** *Một nửa mặt phẳng $$n$$-bước là một SAW có $$n$$ bước $$\gamma$$ với $$\gamma_1(0) < \gamma_1(i)$$, $$\forall i$$.*

Ta đặt $$h_n$$ là số lượng nửa mặt phẳng $$n$$ bước với $$\gamma(0) = 0$$.

**Định nghĩa 3.** *Độ dày của nửa mặt phẳng $$n$$ bước $$\gamma$$ là*

$$\max_{0 \le i \le n} \gamma_1(i) - \min_{0 \le i \le n} \gamma_1(i)$$

*với $$b_{n, A}$$ là số $$n$$-bước cầu với độ dài $$A$$.*

Ta có $$b_n = \sum_{A=1}^n b_{n, A}$$.

**Định lý 2 (Hardy–Ramanujan).** *Cho $$n \in \mathbb{N}^*$$, gọi $$P_D(n)$$ là số cách để viết $$n = n_1 + n_2 + \cdots + n_k$$ trong đó $$n_1 > n_2 > \cdots > n_k \ge 1$$ cho bất kỳ $$k$$, khi đó, ta có*

$$\ln P_D(n) \sim \pi \left(\frac{n}{3}\right)^{\frac{1}{2}} \text{ as } n \to +\infty.$$

**Mệnh đề 1.** *$$h_n \le P_D(n) \cdot b_n$$ với mọi $$n \ge 1$$.*

Đặt $$n_0 = 0$$, ta định nghĩa

$$A_{i+1} = \max_{j > n_i} (-1)^i (\gamma_1(j) - \gamma_1(n_i))$$

và

$$n_{i+1} = \max\left\{ j > n_i : (-1)^i (\gamma_1(j) - \gamma_1(n_i)) = A_{i+1} \right\}.$$

Nghĩa là: $$n_1$$ là giá trị cực đại của $$\gamma_1(j) : j > n_0$$ và $$n_2$$ là giá trị cực tiểu của $$\gamma_1(j), j > n_1$$.

Ta đặt $$h_n(a_1, a_2, \dots, a_k)$$ là số nửa mặt phẳng $$n$$ bước với

$$K = k, \quad A_i = a_i.$$

Ta có

$$\begin{aligned}
h_n(a_1, a_2, \dots, a_k) &\le h_n(a_1 + a_2, a_3, \dots, a_k) \\
&\le \cdots \le \\
&\le h_n(a_1 + a_2 + \cdots + a_k) = b_{n, a_1 + a_2 + \cdots + a_k}.
\end{aligned}$$

Do đó,

$$\begin{aligned}
h_n &= \sum_{k \ge 1} \sum_{1 \le a_1 < a_2 < \cdots < a_k} h_n(a_1, a_2, \dots, a_k) \\
&\le \sum_{k \ge 1} \sum_{1 \le a_1 < a_2 < \cdots < a_k} b_{n, a_1 + a_2 + \cdots + a_k} \\
&\le \sum_{A=1}^n P_D(A) \cdot b_{n, A} \le P_D(n) \cdot \underbrace{\sum_{A=1}^n b_{n, A}}_{b_n}.
\end{aligned}$$

Chúng ta có được $$h_n \le P_D(n) \cdot b_n$$.

Chứng minh này cung cấp một phương pháp để phân tích $$\gamma$$ thành những cầu có độ dài giảm dần. Chúng ta sẽ chứng minh định lý sau đây của Hammersley–Welsh cho mạng lục giác.

**Định lý 3.** *Cố định $$B > \pi\left(\frac{2}{3}\right)^{\frac{1}{2}}$$, khi đó, tồn tại một hằng số $$n_0(B)$$ sao cho*

$$\forall n > n_0(B) : c_n \le b_{n+3} \cdot e^{B\sqrt{n+3}}.$$

*Chứng minh.* Ta sẽ chứng minh rằng

$$c_n \le \sum_{m=0}^n h_{n-m} \cdot h_{m+4}.$$

Đặt $$x_1 = \max_{0 \le i \le n} \gamma_1(i)$$, $$m = \max\{i : \gamma_1(i) = x_1\}$$. Ta xóa đi $$\gamma(m)$$ và thêm vào 5 điểm giữa $$a_1, a_2, a_3, a_4, a_5$$ của lục giác chứa $$\gamma(m)$$.

Đường đi này $$(\gamma(0), \gamma(1), \dots, \gamma(m-1), a_1, a_2, a_3, a_4)$$ là một nửa mặt phẳng có $$(m+3)$$ bước và $$(a_5, \gamma(m+1), \dots, \gamma(n))$$ là một nửa mặt phẳng có $$(n-m)$$ bước. Do đó,

$$c_n \le \sum_{m=0}^n h_{n-m} \cdot h_{m+3}$$

Sử dụng mệnh đề:

$$\begin{aligned}
c_n &\le \sum_{m=0}^n h_{n-m} \cdot h_{m+3} \le \sum_{m=0}^n P_D(n-m) \cdot P_D(m+3) \cdot b_{n-m} \cdot b_{m+3} \\
&\le \sum_{m=0}^n P_D(n-m) \cdot P_D(m+3) \cdot b_{n+3}
\end{aligned}$$

Theo định lý Hardy thì: $$P_D(n) \sim \pi\left(\frac{n}{3}\right)^{\frac{1}{2}}$$ khi $$n \to +\infty$$, do đó $$\exists \alpha : P_D(n) \le \alpha e^{B' \cdot \left(\frac{n}{2}\right)^{\frac{1}{2}}}$$ với $$B > B' > \pi\left(\frac{2}{3}\right)^{\frac{1}{2}}$$.

Chúng ta có được:

$$P_D(n-m) \cdot P_D(m+3) \le \alpha^2 e^{B'\left[\sqrt{\frac{n-m}{2}} + \sqrt{\frac{m+3}{2}}\right]} \le \alpha^2 e^{B'\sqrt{n+3}},$$

Do đó:

$$c_n \le (n+1) \alpha^2 e^{B'\sqrt{n+3}} \cdot b_{n+3}$$

và

$$\exists n_0(B), \forall n \ge n_0(B) : c_n \le e^{B\sqrt{n+3}} b_{n+3}. \qquad \square$$

**Hệ quả 1.** *$$\mu(H) = \mu_b(H)$$.*

Ta có:

$$c_n \le e^{B\sqrt{n+3}} b_{n+3} \implies c_n^{\frac{1}{n}} \le e^{B\frac{\sqrt{n+3}}{n}} b_{n+3}^{\frac{1}{n+3} \cdot \frac{n+3}{n}} \implies \mu \le \mu_b$$

nên $$\mu = \mu_b$$.

**Ghi chú.** Chúng ta có cùng kết quả cho mạng hình vuông $$\mathbb{Z}^2$$ bằng cách thay thế $$n+3$$ bởi $$n+1$$.

Cố định $$B > \pi\left(\frac{2}{3}\right)^{\frac{1}{2}}$$ khi đó có một giá trị $$n_0 = n_0(B)$$ sao cho $$c_n \le b_{n+1} e^{B\sqrt{n}}$$ với mọi $$n \ge n_0$$.

Chúng ta định nghĩa $$B(x) = \sum b_n x^n$$, như vậy

- Nếu $$x > \frac{1}{\mu}$$: $$B(x) = +\infty$$
- Nếu $$x < \frac{1}{\mu}$$: $$B(x) < +\infty$$.

## 3. Parafermionic

Một miền $$\Omega$$ là hợp của tất cả các trung điểm từ việc đưa ra một tập hợp của các đỉnh $$V(\Omega)$$. Một trung điểm $$z$$ sẽ thuộc về miền $$\Omega$$ nếu ít nhất một đầu mút của cạnh liên kết của trung điểm này thuộc về $$V(\Omega)$$. Trung điểm này thuộc về $$\partial\Omega$$ nếu chỉ có duy nhất một đầu mút là nằm trong $$V(\Omega)$$.

**Định nghĩa 4.** *Số góc quay $$W_\gamma(a, b)$$ của một SAW $$\gamma$$ giữa $$a$$ và $$b$$ là số lần rẽ sang trái của $$\gamma$$ trừ đi số lần rẽ sang phải của $$\gamma$$, lấy kết quả nhân với $$\frac{\pi}{3}$$, khi $$\gamma$$ đi từ $$a$$ đến $$b$$.*

**Định nghĩa 5.** *Cho $$a \in \partial\Omega$$, $$z \in \Omega$$, chúng ta đặt*

$$F(z) = F(a, z, x, \sigma) = \sum_{\gamma \subset \Omega : a \to z} e^{-i \sigma W_\gamma(a, z)} x^{l(\gamma)}.$$

**Bổ đề 1.** *Nếu $$x = x_c$$, $$\sigma = \frac{5}{8}$$, khi đó $$F$$ thỏa mãn:*

$$\forall v \in V(\Omega) : (p - v) F(p) + (q - v) F(q) + (r - v) F(r) = 0$$

*trong đó $$p, q, r$$ là 3 cạnh liên kết đến $$v$$.*

*Chứng minh.* Ta viết

$$\begin{aligned}
&(p - v) F(p) + (q - v) F(q) + (r - v) F(r) \\
=& (p - v) \sum_{\gamma : a \to p} e^{-i \sigma W_\gamma(a, p)} x^{l(\gamma)} + (q - v) \sum_{\gamma : a \to q} e^{-i \sigma W_\gamma(a, q)} x^{l(\gamma)} + \\
& (r - v) \sum_{\gamma : a \to r} e^{-i \sigma W_\gamma(a, r)} x^{l(\gamma)}
\end{aligned}$$

trong đó $$p, q, r$$ là 3 trung điểm theo thứ tự ngược chiều kim đồng hồ xung quanh $$v$$.

Ta kí hiệu:

$$\begin{aligned}
C_p &= \{\gamma \subset \Omega : \gamma : a \to p\} \\
C_q &= \{\gamma \subset \Omega : \gamma : a \to q\} \\
C_r &= \{\gamma \subset \Omega : \gamma : a \to r\}
\end{aligned}$$

và

$$\begin{aligned}
C_p^3 &= \{\gamma \in C_p : \gamma \text{ đi qua } q \text{ và } r\} \\
C_p^2 &= \{\gamma \in C_p : \gamma \text{ chỉ đi qua } q \text{ hoặc } r\} \\
C_p^1 &= \{\gamma \in C_p : \gamma \text{ không đi qua } q \text{ cũng không đi qua } r\}
\end{aligned}$$

Ta có 3 trường hợp:

1. Nếu $$\gamma \in C_p^3$$, ta liên kết $$\gamma$$ đến $$\tilde{\gamma}$$, được định nghĩa bởi: $$\tilde{\gamma}$$ đi qua cùng những trung điểm mà $$\gamma$$ đi qua và thêm vào đường $$p \to r$$ vào $$\tilde{\gamma}$$. Đặc biệt, $$\tilde{\gamma} \in C_p^3$$.
2. Nếu $$\gamma \in C_p^1$$, ta liên kết $$\gamma$$ đến $$\tilde{\gamma}$$ và $$\tilde{\tilde{\gamma}}$$ đi qua 2 trung điểm ($$p, q$$ hoặc $$p, r$$) bằng cách mở rộng đường đi thêm một bước.
3. Nếu $$\gamma \in C_p^2$$, nó là trong trường hợp $$\gamma \in C_p^1$$ hoặc $$C_r^1$$.

Ta định nghĩa: Nếu một đường kết thúc tại trung điểm $$z$$, $$C(\gamma) = (z - v) e^{-i \sigma w_\gamma(a, z)} x^{l(\gamma)}$$.

Trong những lập luận tiếp theo, chúng ta sẽ xem xét một vài trường hợp:

1. Trường hợp đầu tiên, chúng ta sẽ chứng minh rằng

$$x_c^{l(\gamma)} \cdot (p - v) e^{-i \sigma w_\gamma(a, p)} + (q - v) e^{-i \sigma w_{\tilde{\gamma}}(a, q)} x_c^{l(\tilde{\gamma})} = 0$$

Ta có $$l(\gamma) = l(\tilde{\gamma})$$, $$(q - v) = e^{\frac{2i\pi}{3}}(p - v)$$ và

$$\begin{aligned}
w_\gamma(a, p) &= w_\gamma(a, r) + w_\gamma(r, p) = w_\gamma(a, r) + \left(-\frac{4\pi}{3}\right) \\
w_{\tilde{\gamma}}(a, p) &= w_{\tilde{\gamma}}(a, r) + w_{\tilde{\gamma}}(r, p) = w_{\tilde{\gamma}}(a, r) + \frac{4\pi}{3} = w_\gamma(a, r) + \frac{4\pi}{3}
\end{aligned}$$

Do đó

$$\begin{aligned}
& x_c^{l(\gamma)} \cdot (p - v) e^{-i \sigma w_\gamma(a, p)} + (q - v) e^{-i \sigma w_{\tilde{\gamma}}(a, q)} x_c^{l(\tilde{\gamma})} \\
&= (p - v) e^{-i \sigma \left[w_\gamma(a, r) - \frac{4\pi}{3}\right]} + e^{\frac{2i\pi}{3}} (p - v) e^{-i \sigma \left[w_\gamma(a, r) + \frac{4\pi}{3}\right]} \\
&= \left[ (p - v) e^{\frac{5i\pi}{6}} + e^{\frac{2i\pi}{3}} (p - v) e^{-\frac{5i\pi}{6}} \right] e^{-\frac{5i}{8} w_\gamma(q, r)} \\
&= (p - v) e^{-\frac{5i}{8} w_\gamma(a, r)} \cdot \left( \underbrace{e^{\frac{5i\pi}{6}} + e^{-\frac{i\pi}{6}}}_{0} \right) = 0
\end{aligned}$$

2. Trường hợp thứ 2, chúng ta sẽ chứng minh rằng

$$c(\gamma) + c(\tilde{\gamma}) + c(\tilde{\tilde{\gamma}}) = 0$$

Nói cách khác,

$$x_c^{l(\gamma)} (p - v) e^{-i \sigma w_\gamma(a, p)} + (q - v) e^{-i \sigma w_{\tilde{\gamma}}(a, q)} x_c^{l(\tilde{\gamma})} + (r - v) e^{-i \sigma w_{\tilde{\tilde{\gamma}}}(a, r)} x_c^{l(\tilde{\tilde{\gamma}})} = 0$$

Ta có

$$l(\tilde{\gamma}) = l(\tilde{\tilde{\gamma}}) = l(\gamma) + 1$$

và

$$\begin{aligned}
w_{\tilde{\gamma}}(a, q) &= w_{\tilde{\gamma}}(a, p) + w_{\tilde{\gamma}}(p, q) = w_\gamma(a, p) + \left(-\frac{\pi}{3}\right), \\
w_{\tilde{\tilde{\gamma}}}(a, r) &= w_{\tilde{\tilde{\gamma}}}(a, p) + w_{\tilde{\tilde{\gamma}}}(p, r) = w_\gamma(a, p) + \frac{\pi}{3} \\
q - v &= (p - v) e^{\frac{2i\pi}{3}}, \quad r - v = (p - v) e^{-\frac{2i\pi}{3}}
\end{aligned}$$

Ta viết lại như sau:

$$\begin{aligned}
& x_c^{l(\gamma)} (p - v) e^{-i \sigma w_\gamma(a, p)} + (q - v) e^{-i \sigma w_{\tilde{\gamma}}(a, q)} x_c^{l(\tilde{\gamma})} + (r - v) e^{-i \sigma w_{\tilde{\tilde{\gamma}}}(a, r)} x_c^{l(\tilde{\tilde{\gamma}})} = 0 \\
&\iff 1 + x_c e^{\frac{2i\pi}{3}} e^{\frac{i\pi}{3} \cdot \frac{5}{8}} + x_c e^{-\frac{2i\pi}{3}} e^{-\frac{i 5\pi}{24}} = 0 \\
&\iff x_c \left( e^{\frac{7i\pi}{8}} + e^{-\frac{7i\pi}{8}} \right) + 1 = 0 \\
&\iff -2 \cos\frac{\pi}{8} x_c + 1 = 0 \\
&\iff \cos\frac{\pi}{8} = \frac{1}{2x_c} = \frac{\sqrt{2 + \sqrt{2}}}{2}
\end{aligned}$$

Điều này là đúng bởi vì $$\sqrt{2 + \sqrt{2}} = 2\cos\frac{\pi}{8}$$. Bổ đề đã được chứng minh. $$\square$$

**Ghi chú:**
1) Chúng ta có thể thấy (1) giống như là tích phân rời rạc theo đường tam giác trên một mạng lưới theo nghĩa sau đây. Gọi $$H^*$$ là mạng lưới “dual” của $$H$$. Một đường:

$$\gamma : \{0, 1, 2, \dots, n\} \to H^*$$

($$v \in H^*$$ nếu và chỉ nếu $$v$$ là tâm của các mặt của $$H$$).

$$F : H^\diamond \to \mathbb{C}$$ là một hàm trên $$H$$. Chúng ta định nghĩa: $$\oint_\gamma F(z) dz := \sum_{i=0}^{n-1} F\left(\frac{\gamma_i + \gamma_{i+1}}{2}\right)(\gamma_{i+1} - \gamma_i)$$.

Nếu $$\gamma(0) = a, \gamma(1) = b, \gamma(2) = c, \gamma(3) = a$$ và $$F$$ giống như trong định nghĩa 5, khi đó ta có

$$\begin{aligned}
\oint_\gamma F(z) dz &= (b - a) F\left(\frac{a+b}{2}\right) + (c - b) F\left(\frac{b+c}{2}\right) + (a - c) F\left(\frac{a+c}{2}\right) \\
&= 2 e^{\frac{i\pi}{2}} (p - v) F(p) + 2 e^{\frac{i\pi}{2}} (q - v) F(q) + 2 e^{\frac{i\pi}{2}} (r - v) F(r) \\
&= 0
\end{aligned}$$

Tổng quát hơn, nếu $$\gamma : \{0, 1, 2, \dots, n\} \to H^*$$ sao cho $$\gamma(0) = \gamma(n)$$. Chúng ta phân tích $$\gamma$$ thành những đường tam giác. Ta có:

$$\oint_\gamma F(z) dz = 0.$$

2) Những mối quan hệ này thì không thể xác định được duy nhất hàm $$F$$ như trong định nghĩa, bởi vì số biến là lớn hơn số phương trình. Chúng ta có thể đưa ra hai hàm mà thỏa mãn mối quan hệ này:

$$F(z) = 0, \; \forall z \in H$$
$$F(z) = 1, \; \forall z \in H$$

## 4. Chứng minh định lý

Chúng ta cố định $$a \in H^\diamond$$ giống như là gốc tọa độ của mặt phẳng phức. Chúng ta xem xét một miền dọc $$\Omega = S_T$$ được tạo thành từ $$T$$ dãy lục giác, và phiên bản hữu hạn $$S_{T, L}$$ cắt tại độ cao $$\pm L$$ và góc $$\pm \frac{\pi}{3}$$. Chúng ta sẽ xác định $$V(S_T)$$ và $$V(S_{T, L})$$.

Định nghĩa $$\alpha, \beta$$ tương ứng là những biên bên trái, bên phải $$S_T$$ và $$\epsilon, \bar{\epsilon}$$ là những biên phía trên và phía dưới của $$S_{T, L}$$.

Chúng ta có

$$\forall z \in \beta, \; \operatorname{Re} z = \frac{3T + 1}{2}.$$

Biên phía trên $$\epsilon$$ thuộc về đường thẳng có phương trình $$\sqrt{3} y - x = 3L + \frac{1}{2}$$.

Biên phía dưới $$\bar{\epsilon}$$ thuộc về đường thẳng có phương trình $$\sqrt{3} y - x = -3L - \frac{1}{2}$$.

Do đó

$$\begin{aligned}
V(S_T) &= \left\{ z \in V(H) : 0 \le \operatorname{Re} z \le \frac{3T + 1}{2} \right\} \\
V(S_{T, L}) &= \left\{ z \in V(H) : \left\lvert \sqrt{3} \operatorname{Im}(z) - \operatorname{Re}(z) \right\rvert \le 3L \right\}
\end{aligned}$$

Chúng ta định nghĩa

$$\begin{aligned}
A_{T, L}(x) &= \sum_{\gamma \subset S_{T, L} : a \to \alpha \setminus \{a\}} x^{l(\gamma)} \\
B_{T, L}(x) &= \sum_{\gamma \subset S_{T, L} : a \to \beta} x^{l(\gamma)} \\
E_{T, L}(x) &= \sum_{\gamma \subset S_{T, L} : a \to \epsilon \cup \bar{\epsilon}} x^{l(\gamma)}
\end{aligned}$$

**Bổ đề 2.** *Với $$x = x_c$$, $$\sigma = \frac{5}{8}$$, ta có*

$$c_\alpha A_{T, L}(x_c) + B_{T, L}(x_c) + c_\epsilon E_{T, L}(x_c) = 1$$

*trong đó $$c_\alpha = \cos\frac{3\pi}{8}$$, $$c_\epsilon = \cos\frac{\pi}{4}$$.*

*Chứng minh.* Chúng ta đã chứng minh rằng: Nếu $$x = x_c, \sigma = \frac{5}{8}$$ khi đó

$$\forall v \in V(\Omega) : (p_v - v) F(p_v) + (q_v - v) F(q_v) + (r_v - v) F(r_v) = 0$$

trong đó $$p_v, q_v, r_v$$ là những trung điểm của 3 cạnh liên kết đến $$v$$. Chúng ta cộng những mối quan hệ này trên tất cả các đỉnh $$v \in V(S_{T, L})$$ khi đó

$$\begin{aligned}
&\sum_{z \in \beta} F(z) + \sum_{z \in \epsilon} e^{\frac{2i\pi}{3}} F(z) + \sum_{z \in \alpha} e^{i\pi} F(z) + \sum_{z \in \bar{\epsilon}} e^{-\frac{2i\pi}{3}} F(z) = 0 \\
&\implies \sum_{z \in \beta} F(z) + \sum_{z \in \epsilon} e^{\frac{2i\pi}{3}} F(z) + (-1)\sum_{z \in \alpha} F(z) + \sum_{z \in \bar{\epsilon}} e^{-\frac{2i\pi}{3}} F(z) = 0
\end{aligned}$$

đặc biệt,

- $$(-1) \sum_{z \in \alpha} F(z) = -1 - \frac{e^{i\sigma\pi} + e^{-i\sigma\pi}}{2} A_{T, L}(x_c) = -1 - \cos\frac{5\pi}{8} A_{T, L}(x_c) = -1 + \cos\frac{3\pi}{8} A_{T, L}(x_c)$$
- $$\sum_{z \in \beta} F(z) = e^{i\sigma \cdot 0} B_{T, L} = B_{T, L}$$.
-

$$\begin{aligned}
& e^{\frac{2i\pi}{3}} \sum_{z \in \epsilon} F(z) + e^{-\frac{2i\pi}{3}} \sum_{z \in \bar{\epsilon}} F(z) = e^{\frac{2i\pi}{3}} e^{-\frac{2i\pi}{3} \sigma} \sum_{\gamma : a \to \epsilon} x_c^{l(\gamma)} + e^{-\frac{2i\pi}{3}} e^{\frac{2i\pi}{3} \sigma} \sum_{\gamma : a \to \bar{\epsilon}} x_c^{l(\gamma)} \\
&= e^{\frac{\pi i}{4}} \sum_{\gamma : a \to \epsilon} x_c^{l(\gamma)} + e^{-\frac{\pi i}{4}} \sum_{\gamma : a \to \bar{\epsilon}} x_c^{l(\gamma)} = \frac{1}{2}\left(e^{\frac{\pi i}{4}} + e^{-\frac{\pi i}{4}}\right) E_{T, L}(x_c) = \cos\frac{\pi}{4} E_{T, L}(x_c)
\end{aligned}$$

Do đó, ta có

$$\cos\frac{3\pi}{8} A_{T, L}(x_c) + B_{T, L}(x_c) + \cos\frac{\pi}{4} E_{T, L}(x_c) = 1. \qquad \square$$

**Chú ý.** Chúng ta nhận thấy rằng $$(A_{T, L}(x_c))_L$$ và $$(B_{T, L}(x_c))_L$$ là những dãy tăng, khi đó

$$\lim_{L \to +\infty} A_{T, L}(x_c) = A_T(x_c) \text{ và } \lim_{L \to +\infty} B_{T, L}(x_c) = B_T(x_c).$$

Ta có

$$\cos\frac{3\pi}{8} A_{T, L}(x_c) + B_{T, L}(x_c) + \cos\frac{\pi}{4} E_{T, L}(x_c) = 1$$

và $$(A_{T, L}(x_c))_L$$, $$(B_{T, L}(x_c))_L$$ là những dãy tăng, do đó $$E_{T, L}(x_c)$$ là một dãy giảm, điều này suy ra rằng

$$\lim_{L \to +\infty} E_{T, L}(x_c) = E_T(x_c).$$

Ta có $$\cos\frac{3\pi}{8} A_T(x_c) + B_T(x_c) + \cos\frac{\pi}{4} E_T(x_c) = 1$$.

Bây giờ, chúng ta sẽ trình bày phần chứng minh định lý.

Trong phần 2, chúng ta đã chỉ ra rằng $$\mu_b(H) = \mu(H)$$. Do đó, chỉ cần chứng minh rằng $$z(x_c) = +\infty$$ và $$B(x) < +\infty, \forall x < x_c$$.

1. Chứng minh rằng $$z(x_c) = +\infty$$:

Chúng ta xem xét 2 trường hợp:

- Nếu $$\exists T_0 : E_{T_0}(x_c) > 0$$ do đó $$z(x_c) \ge \sum_{L=1}^{+\infty} E_{T, L}(x_c) \ge \sum_{L=1}^{+\infty} E_{T_0}(x_c) = +\infty$$. Bởi vì $$(E_{T_0, L}(x_c))_L$$ là một dãy giảm.
- Nếu $$\forall T : E_T(x_c) = 0$$, thì ta có $$\cos\frac{3\pi}{8} A_T(x_c) + B_T(x_c) = 1$$ với mọi $$T$$. Dễ dàng chứng minh rằng

$$A_{T+1}(x_c) - A_T(x_c) \le x_c B_{T+1}(x_c)^2$$

do đó

$$\begin{aligned}
&\cos\frac{3\pi}{8} A_{T+1}(x_c) + B_{T+1}(x_c) - \cos\frac{3\pi}{8} A_T(x_c) - B_T(x_c) = 0 \\
&\iff 0 = \cos\frac{3\pi}{8}\left[A_{T+1}(x_c) - A_T(x_c)\right] + B_{T+1}(x_c) - B_T(x_c) \\
&\le \cos\frac{3\pi}{8} x_c B_{T+1}(x_c)^2 + B_{T+1}(x_c) - B_T(x_c)
\end{aligned}$$

Kí hiệu $$\cos\frac{3\pi}{8} = c_\alpha$$, ta có

$$c_\alpha x_c B_{T+1}(x_c)^2 + B_{T+1}(x_c) \ge B_T(x_c).$$

Chúng ta sẽ chứng minh rằng

$$B_T(x_c) \ge \min\left\{B_1(x_c), \frac{1}{c_\alpha x_c}\right\} \frac{1}{T}.$$

Giả sử rằng tồn tại $$T_0$$ sao cho $$B_{T_0}(x_c) < \min\left\{B_1(x_c), \frac{1}{c_\alpha x_c}\right\} \frac{1}{T_0}$$, khi đó chúng ta có

$$\begin{aligned}
&c_\alpha x_c B_{T_0}(x_c)^2 + B_{T_0}(x_c) \ge B_{T_0 - 1}(x_c) \\
&\implies B_{T_0 - 1}(x_c) \le c_\alpha x_c B_{T_0}(x_c)^2 + B_{T_0}(x_c) \\
&< \min\left\{B_1(x_c), \frac{1}{c_\alpha x_c}\right\} \frac{1}{T_0} + c_\alpha x_c \min\left\{B_1(x_c), \frac{1}{c_\alpha x_c}\right\}^2 \frac{1}{T_0^2} \\
&\le \min\left\{B_1(x_c), \frac{1}{c_\alpha x_c}\right\} \frac{1}{T_0} + \min\left\{B_1(x_c), \frac{1}{c_\alpha x_c}\right\} \frac{1}{T_0^2} \\
&\le \min\left\{B_1(x_c), \frac{1}{c_\alpha x_c}\right\} \left(\underbrace{\frac{1}{T_0} + \frac{1}{T_0^2}}_{< \frac{1}{T_0 - 1}}\right)
\end{aligned}$$

Bằng cách tương tự, ta có

$$\begin{aligned}
B_{T_0 - 2}(x_c) &< \min\left\{B_1(x_c), \frac{1}{c_\alpha x_c}\right\} \frac{1}{T_0 - 2} \\
&\dots \\
B_1(x_c) &< \min\left\{B_1(x_c), \frac{1}{c_\alpha x_c}\right\} \le B_1(x_c)
\end{aligned}$$

bất đẳng thức cuối cùng là một sự mâu thuẫn, do đó

$$B_T(x_c) \ge \min\left\{B_1(x_c), \frac{1}{c_\alpha x_c}\right\} \frac{1}{T} \text{ for all } T,$$

khi đó

$$z(x_c) \ge \sum_{T=1}^{+\infty} B_T(x_c) \ge \min\left\{B_1(x_c), \frac{1}{c_\alpha x_c}\right\} \sum_{T=1}^{+\infty} \frac{1}{T} = +\infty$$

2. Chứng minh của $$B(x) < +\infty, \forall x < x_c$$.

Giả sử rằng $$x < x_c$$. Vì $$B_T(x)$$ là một cầu có độ dài ít nhất $$T$$ nên

$$B_T(x) = \sum x^{l(\gamma)} \le \sum \left(\frac{x}{x_c}\right)^{l(\gamma)} x_c^{l(\gamma)} \le \sum \left(\frac{x}{x_c}\right)^T x_c^{l(\gamma)} \le \left(\frac{x}{x_c}\right)^T B_T(x_c) \le \left(\frac{x}{x_c}\right)^T$$

bởi vì $$B_T(x_c) \le 1$$. Như vậy,

$$B(x) = \sum_{T=1}^{+\infty} B_T(x) \le \sum_{T=1}^{+\infty} \left(\frac{x}{x_c}\right)^T < +\infty$$

bởi vì $$x < x_c$$.

## 5. Mô hình vòng $$O(n)$$ trên mạng lưới lục giác

Cho $$\Omega$$ là một đồ thị con của mạng lưới lục giác, chúng ta xem xét cấu hình của những vòng đơn giản không tự cắt $$\Omega$$. Cho $$n \ge 0, x > 0$$: Chúng ta định nghĩa độ đo trên tập hợp $$X$$ của cấu hình những vòng đơn không tự cắt:

$$\mathbb{P}(\omega) \sim n^{\#\mathrm{loop}(\omega)} x^{\#\mathrm{edges}(\omega)}.$$

Kể từ đó, một phần giao giữa 2 vùng sẽ được thêm vào. Trong trường hợp này, cấu hình sẽ được hợp giữa các vòng không tự cắt và giao diện tránh các vòng từ $$a$$ vào $$b$$. Chúng ta sẽ mở rộng định nghĩa của “parafermionic observable” trong phần 3.

**Định nghĩa 6.** *Cho $$u, v \in \partial\Omega$$, $$z \in \Omega$$, $$n \in [0; 2]$$, $$x > 0$$, ta định nghĩa*

$$F(z) = F(z, u, v, x, n, \sigma) = \frac{\sum_{\omega \in \epsilon_\Omega(u, z)} e^{-i \sigma w_\gamma(u, z)} x^{\lvert \omega \rvert} n^{\#\mathrm{loop}(\omega)}}{\sum_{\omega \in \epsilon_\Omega(u, v)} e^{-i \sigma w_\gamma(u, v)} x^{\lvert \omega \rvert} n^{\#\mathrm{loop}(\omega)}}$$

*trong đó $$\epsilon_\Omega(u, v)$$ là một tập hợp của những cấu hình với giao diện $$\gamma$$ (SAW $$\gamma$$) từ $$u$$ đến $$v$$.*

**Ghi chú.** Cho $$u, v$$ cố định, chúng ta đặt

$$c = \sum_{\omega \in \epsilon_\Omega(u, v)} e^{-i \sigma w_\gamma(u, v)} x^{\lvert \omega \rvert} n^{\#\mathrm{loop}(\omega)},$$

khi đó chúng ta có

$$F(z) = F(z, u, v, x, n, \sigma) = \frac{1}{c} \sum_{\omega \in \epsilon_\Omega(u, z)} e^{-i \sigma \omega_\gamma(u, z)} x^{\lvert \omega \rvert} n^{\#\mathrm{loop}(\omega)}$$

với quy ước $$0^0 = 1$$ và cho $$n = 0$$, ta có:

- Nếu $$\#\mathrm{loops}(\omega) > 0$$ thì $$\mathbb{P}(\omega) = 0$$.
- Nếu $$\#\mathrm{loops}(\omega) = 0$$ thì $$\mathbb{P}(\omega) \sim x^{\#\mathrm{edges}(\omega)}$$.

Nghĩa là $$X = \{\text{SAW}\}$$.

**Mệnh đề 2.** *Gọi $$\Omega$$ là một miền hữu hạn của $$H$$ và $$a, b \in \partial\Omega$$. Đặt $$x(n) = \frac{1}{\sqrt{2 + \sqrt{2 - n}}}$$ và $$\sigma(n) = 1 - \frac{3}{4\pi} \arccos\left(-n \frac{1}{2}\right)$$ và $$F$$ là “parafermionic observable” khi đó*

$$(p - v) F(p) + (q - v) F(q) + (r - v) F(r) = 0$$

*trong đó $$p, q, r$$ là 3 trung điểm của những cạnh liên kết đến $$v$$.*

**Ghi chú:** Nếu $$n = 0$$ thì $$x = \frac{1}{\sqrt{2 + \sqrt{2}}}$$, $$\sigma = \frac{5}{8}$$. Điều này đã được chứng minh trong bổ đề 1.

*Chứng minh.* Chúng ta có thể liên kết cấu hình $$\gamma_1, \gamma_2$$ và $$\gamma_3$$ ($$\gamma_4, \gamma_5, \gamma_6$$).

![Liên kết các cấu hình vòng O(n)](/public/epsilon/so-08/figures/fig06-2.svg)

Cố định một trường hợp (trường hợp $$\gamma_1, \gamma_2, \gamma_3$$). Chúng ta sẽ chứng minh rằng:

$$C(\gamma_1) + C(\gamma_2) + C(\gamma_3) = 0.$$

Nói cách khác,

$$x_n^{\lvert \omega_1 \rvert}(p - v) e^{-\sigma w_\gamma(u, p)} n^{\#\mathrm{loops}(\omega_1)} + x_n^{\lvert \omega_2 \rvert}(q - v) e^{-\sigma w_{\gamma_2}(u, q)} n^{\#\mathrm{loops}(\omega_2)} + x_n^{\lvert \omega_3 \rvert}(r - v) e^{-\sigma w_{\gamma_3}(u, r)} n^{\#\mathrm{loops}(\omega_3)} = 0$$

trong đó $$\lvert \omega_2 \rvert = \lvert \omega_3 \rvert = \lvert \omega_1 \rvert + 1$$ và

$$\begin{aligned}
\#\mathrm{loops}(\omega_1) &= \#\mathrm{loops}(\omega_2) = \#\mathrm{loops}(\omega_3), \\
w_{\gamma_2}(a, q) &= w_{\gamma_2}(a, p) + w_{\gamma_2}(p, q) = w_{\gamma_1}(a, p) + \left(-\frac{\pi}{3}\right), \\
w_{\gamma_3}(a, r) &= w_\gamma(a, p) + \frac{\pi}{3} \\
q - v &= (p - v) e^{\frac{2i\pi}{3}}, \quad r - v = (p - v) e^{-\frac{2i\pi}{3}}
\end{aligned}$$

Chúng ta viết lại

$$\begin{aligned}
&x_n^{\lvert \omega_1 \rvert}(p - v) e^{-i \sigma w_{\gamma_1}(u, p)} n^{\#\mathrm{loops}(\omega_1)} \\
&+ x_n^{\lvert \omega_2 \rvert}(q - v) e^{-i \sigma w_{\gamma_2}(u, q)} n^{\#\mathrm{loops}(\omega_2)} \\
&+ x_n^{\lvert \omega_3 \rvert}(r - v) e^{-i \sigma w_{\gamma_3}(u, r)} n^{\#\mathrm{loops}(\omega_3)} \\
&= x_n^{\lvert \omega_1 \rvert}(p - v) e^{-i \sigma w_{\gamma_1}(u, p)} n^{\#\mathrm{loops}(\omega_1)} \\
&+ x_n^{\lvert \omega_1 \rvert + 1} (p - v) e^{\frac{2i\pi}{3}} e^{-i\sigma \left[w_{\gamma_1}(u, q) - \frac{\pi}{3}\right]} n^{\#\mathrm{loops}(\omega_2)} \\
&+ x_n^{\lvert \omega_1 \rvert + 1} (p - v) e^{-\frac{2i\pi}{3}} e^{-i\sigma \left[w_{\gamma_1}(u, p) + \frac{\pi}{3}\right]} n^{\#\mathrm{loops}(\omega_3)}
\end{aligned}$$

Nó thì dễ để chứng minh rằng $$1 + e^{\frac{2i\pi}{3}} x_n e^{\frac{i\sigma\pi}{3}} + x_n e^{\frac{-2i\pi}{3}} e^{-\frac{i\sigma\pi}{3}} = 0$$. Chúng ta thay thế $$\sigma$$ bởi $$1 - \frac{3}{4\pi} \arccos\left(-\frac{n}{2}\right)$$ và $$x_n$$ bởi $$\frac{1}{\sqrt{2 + \sqrt{2 - n}}}$$, khi đó ta có

$$\begin{aligned}
&1 + e^{\frac{2i\pi}{3}} x_n e^{\frac{i\sigma\pi}{3}} + x_n e^{\frac{-2i\pi}{3}} e^{-\frac{i\sigma\pi}{3}} \\
&= 1 + e^{\frac{2i\pi}{3}} e^{\frac{i\pi}{3} - \frac{i}{4}\arccos\left(-\frac{n}{2}\right)} \frac{1}{\sqrt{2 + \sqrt{2 - n}}} + e^{\frac{-2i\pi}{3}} e^{-\frac{i\pi}{3}} e^{\frac{i}{4}\arccos\left(-\frac{n}{2}\right)} \frac{1}{\sqrt{2 + \sqrt{2 - n}}} \\
&= 1 - e^{-\frac{i}{4}\arccos\left(-\frac{n}{2}\right)} \frac{1}{\sqrt{2 + \sqrt{2 - n}}} - e^{\frac{i}{4}\arccos\left(-\frac{n}{2}\right)} \frac{1}{\sqrt{2 + \sqrt{2 - n}}} \\
&= 1 - \cos\left(\frac{1}{4}\arccos\left(-\frac{n}{2}\right)\right) \frac{1}{\sqrt{2 + \sqrt{2 - n}}} - \cos\left(\frac{1}{4}\arccos\left(-\frac{n}{2}\right)\right) \frac{1}{\sqrt{2 + \sqrt{2 - n}}} \\
&= 1 - \frac{2\cos\left(\frac{1}{4}\arccos\left(-\frac{n}{2}\right)\right)}{\sqrt{2 + \sqrt{2 - n}}} = 0
\end{aligned}$$

điều này là đúng. $$\square$$

## 6. Giả thuyết cho mô hình $$O(n)$$

Định nghĩa của sự biến đổi pha thì tương ứng đến sự tồn tại của $$x_c \in (0; +\infty)$$ sao cho

1. Cho $$x < x_c$$: Xác suất để mà đỉnh $$a$$ và $$b$$ là trên cùng một vòng giảm nhanh như lũy thừa theo khoảng cách giữa $$a$$ và $$b$$.
2. Cho $$x > x_c$$: Xác suất để mà những đỉnh $$a$$ và $$b$$ là nghịch đảo của lũy thừa theo khoảng cách giữa $$a$$ và $$b$$.

**Giả thuyết:** Cho $$n \in [-2; 2]$$, khi đó $$x_c(n) = \frac{1}{\sqrt{2 + \sqrt{2 - n}}}$$.

## Tài liệu tham khảo

[1] Hugo Duminil-Copin, *Parafermionic observables and their applications to planar statistical physics models*.

[2] Hugo Duminil-Copin, Smirnov: *The connective constance of the honeycomb lattice equals $$\sqrt{2 + \sqrt{2}}$$*.

[3] Hugo Duminil-Copin, R. Bauerschmidt, J. Goodman, G. Slade, *Leture on the self-avoiding-walks*.

[4] Hugo Duminil-Copin, N. R. Beaton, Mireille Bousquet-Mélou, Jan de Gier, Anthony J. Guttmann, *The critical fugacity for surface adsorption of self avoiding walks on the money-comb lattice is $$1 + \sqrt{2}$$*.
