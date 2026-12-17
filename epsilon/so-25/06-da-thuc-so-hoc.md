---
layout: epsilon_article
issue_slug: "so-25"
slug: "06-da-thuc-so-hoc"
section: "Toán học & Olympic"
title: "Đa thức số học"
author: "Hồ Tuấn Phát"
pages: "75–88"
year: 2025
lang: vi
permalink: /epsilon/so-25/da-thuc-so-hoc/
---

*Hồ Tuấn Phát*

Trước hết, chúng ta nhắc lại các tính chất số học của đa thức hệ số nguyên.

## 1. Các định lý cơ sở

**Định lý 1.** Cho $$f(x) \in \mathbb{Z}[x]$$ và $$a, b$$ là các số nguyên dương phân biệt. Khi đó:

$$a - b \mid f(a) - f(b).$$

*Chứng minh.* Đặt $$f(x) = a_n x^n + a_{n-1} x^{n-1} + \dots + a_1 x + a_0$$, $$a_i \in \mathbb{Z}$$, $$\forall i = \overline{0, n}$$. Ta có $$a^k - b^k \vdots (a - b)$$, $$\forall k \in \mathbb{N}^*$$. Khi đó:

$$f(a) - f(b) = a_n(a^n - b^n) + a_{n-1}(a^{n-1} - b^{n-1}) + \dots + a_1(a - b) \vdots (a - b).$$

Từ đó, ta có điều phải chứng minh. $$\square$$

**Nhận xét 1.** Từ kết quả của định lý 1, ta có kết quả sau:

$$a \equiv b \pmod c \Rightarrow f(a) \equiv f(b) \pmod c.$$

Kết quả này là hiển nhiên, vì $$c \mid a - b \mid f(a) - f(b)$$.

---

**Định lý 2 (Bổ đề tiếp tuyến).** Cho đa thức $$P(x) \in \mathbb{Z}[x]$$, $$p$$ là một số nguyên tố, các số $$x, x_0 \in \mathbb{Z}$$ thỏa $$p \mid x - x_0$$. Khi đó, ta có:

$$P(x) \equiv P'(x_0)(x - x_0) + P(x_0) \pmod{p^2}.$$

*Chứng minh.* Với chú ý rằng $$\frac{P^{(k)}(x)}{k!} \in \mathbb{Z}$$, vì đạo hàm cấp $$k$$ của $$P$$ có các số hạng chia hết cho $$k!$$, khi đó xét khai triển Taylor của $$P(x)$$ tại $$x_0$$ ta có:

$$P(x) = P(x_0) + \frac{x - x_0}{1!}P'(x_0) + \frac{(x - x_0)^2}{2!}P''(x_0) + \dots \equiv P'(x_0)(x - x_0) + P(x_0) \pmod{p^2}.$$

Ta có điều phải chứng minh. $$\square$$

---

**Định lý 3 (Hensel Lifting).** Cho đa thức $$f(x) \in \mathbb{Z}[x]$$, $$p$$ là một số nguyên tố thỏa mãn tồn tại $$n$$ nguyên dương để $$p \mid f(n)$$ và $$p \nmid f'(n)$$. Khi đó tồn tại dãy số nguyên $$(n_k)$$ xác định bởi:

$$n_1 = n, \quad p^k \mid n_{k+1} - n_k, \quad p^k \mid f(n_k), \quad \forall k \in \mathbb{N}^*.$$

*Chứng minh.* Trước tiên ta có **Nhận xét 2:** Với $$a, b \in \mathbb{Z}^+$$ và $$p$$ là số nguyên tố thỏa $$a \equiv b \pmod{p^2}$$ (thực tế chỉ cần $$a \equiv b \pmod p$$) ta luôn có:

$$f'(a) \equiv f'(b) \pmod p.$$

Thật vậy:
- Nếu $$\deg(f) = 0$$ thì nhận xét hiển nhiên đúng.
- Xét $$\deg(f) \ge 1$$. Đặt $$f(x) = a_n x^n + a_{n-1} x^{n-1} + \dots + a_1 x + a_0$$, $$a_i \in \mathbb{Z}$$, $$\forall i = \overline{0, n}$$, $$a_n \neq 0$$, $$n \ge 1$$. Ta có:
  $$f'(a) = n a_n a^{n-1} + \dots + a_1 \equiv n a_n b^{n-1} + \dots + a_1 = f'(b) \pmod p.$$

Do đó, nhận xét 2 được chứng minh.

Ta chứng minh định lý bằng phương pháp quy nạp. Với $$k = 1$$, khẳng định hiển nhiên đúng theo giả thiết. Giả sử đã có $$n_1, n_2, \dots, n_i$$ thỏa mãn yêu cầu bài toán, ta sẽ chỉ ra $$n_{i+1}$$. Chọn $$n_{i+1} = n_i + b \cdot p^i$$, $$b \in \mathbb{Z}^+$$. Xét khai triển Taylor của $$f(x)$$ tại $$n_i$$:

$$f(n_{i+1}) = f(n_i) + \frac{n_{i+1} - n_i}{1!}f'(n_i) + \frac{(n_{i+1} - n_i)^2}{2!}f''(n_i) + \dots = f(n_i) + b \cdot p^i f'(n_i) + \frac{b^2 p^{2i}}{2!}f''(n_i) + \dots$$

Vì $$\frac{f^{(k)}(x)}{k!} \in \mathbb{Z}$$ và $$2i \ge i + 1$$ (do $$i \ge 1$$) ta có:

$$f(n_{i+1}) \equiv b p^i f'(n_i) + f(n_i) \pmod{p^{i+1}}. \quad (1)$$

Do $$p^i \mid f(n_i)$$, theo giả thiết quy nạp tồn tại $$c \in \mathbb{Z}$$ để $$f(n_i) = c p^i$$. Với cách lập dãy thì suy ra $$p \mid n_i - n_1$$. Theo nhận xét 2 suy ra:

$$f'(n_i) \equiv f'(n_1) \not\equiv 0 \pmod p.$$

Hay $$(f'(n_i), p) = 1$$, do đó có thể chọn $$b$$ để $$b f'(n_i) \equiv -c \pmod p$$. Lúc này, từ $$(1)$$ suy ra:

$$f(n_{i+1}) \equiv p^i (b f'(n_i) + c) \equiv 0 \pmod{p^{i+1}}.$$

Theo nguyên lý quy nạp ta có điều phải chứng minh. $$\square$$

**Nhận xét 3.** Với cách chứng minh trên, ta thấy rằng điều kiện $$p \mid f(n)$$ có thể thay bởi $$f(n) \equiv a \pmod p$$. Khi đó nếu $$p \nmid f'(n)$$ thì phương trình đồng dư $$f(x) \equiv a \pmod{p^k}$$ luôn có nghiệm.

---

**Định lý 4 (Schur).** Cho đa thức $$f(x) \in \mathbb{Z}[x]$$ khác hằng số. Khi đó tập ước nguyên tố $$p$$ thỏa mãn tồn tại $$n$$ nguyên dương để $$p \mid f(n)$$ là vô hạn.

*Chứng minh.* Ta chứng minh quy nạp theo $$\deg(f) = n$$, $$n \ge 1$$. Với $$n = 1$$, hiển nhiên phương trình $$f(x) = p$$ luôn có nghiệm hay ta có đpcm.

Giả sử đpcm đúng với $$n = k \ge 1$$, ta chứng minh nó cũng đúng với $$n = k + 1$$. Đặt $$f(x) = a_{k+1} x^{k+1} + a_k x^k + \dots + a_1 x + a_0$$, $$a_i \in \mathbb{Z}$$, $$a_{k+1} \neq 0$$.

Giả sử phản chứng rằng các số $$f(1), f(2), \dots, f(k), \dots$$ chỉ có hữu hạn ước nguyên tố thuộc tập $$A = \{p_1, p_2, \dots, p_m\}$$. Khi đó, đặt $$D = (p_1 p_2 \cdots p_m)^N$$ với $$N > \lvert a_0\rvert$$. Với mỗi $$i \in \{1, 2, \dots, m\}$$, nếu $$a_0 \neq 0$$ thì với $$N$$ đủ lớn ta có $$v_{p_i}(a_j D^j) > v_{p_i}(a_0)$$ (với mọi $$j \ge 1$$). Suy ra:

$$v_{p_i}(f(D)) = \min\{v_{p_i}(a_{k+1} D^{k+1}), \dots, v_{p_i}(a_1 D), v_{p_i}(a_0)\} = v_{p_i}(a_0).$$

Cho $$N \to +\infty$$, ta suy ra $$f(D)$$ bị chặn ước nguyên tố không đổi khi $$D$$ tăng, dẫn đến mâu thuẫn trừ khi $$a_0 = 0$$. Khi $$a_0 = 0$$, tồn tại $$Q(x) \in \mathbb{Z}[x]$$ để $$f(x) = x Q(x)$$ với $$\deg(Q) = k$$, nên theo giả thiết quy nạp tập các ước nguyên tố của $$Q(n)$$ là vô hạn, hay tập các ước nguyên tố của $$f(n)$$ cũng là vô hạn. $$\square$$

---

**Định lý 5 (Định lý về dãy tuần hoàn).** Cho hai đa thức $$f(x), g(x) \in \mathbb{Z}[x]$$ thỏa $$\gcd(f(x), g(x)) = 1$$. Đặt $$a_n = \gcd(f(n), g(n))$$, $$\forall n \in \mathbb{N}^*$$. Khi đó dãy $$(a_n)$$ tuần hoàn.

*Chứng minh.* Do $$\gcd(f(x), g(x)) = 1$$ nên theo Định lý Bézout tồn tại $$F(x), G(x) \in \mathbb{Z}[x]$$ và $$a \in \mathbb{Z}$$ ($$a \neq 0$$) để:

$$F(x)f(x) + G(x)g(x) = a.$$

Khi đó do $$a_n$$ chia hết cả $$f(n)$$ và $$g(n)$$ nên $$a_n \mid a$$, $$\forall n \in \mathbb{N}^*$$. Ta chứng minh $$(a_n)$$ tuần hoàn theo chu kỳ $$a$$. Thật vậy, theo định lý 1 thì $$f(n) \equiv f(n + a) \pmod a$$. Mà $$a_n \mid a$$ và $$a_n \mid f(n)$$, nên $$a_n \mid f(n + a)$$. Tương tự ta cũng có $$a_n \mid g(n + a)$$. Từ 2 điều trên suy ra:

$$a_n \mid \gcd(f(n + a), g(n + a)) = a_{n+a}.$$

Lập luận tương tự $$a_{n+a} \mid f(n + a)$$ và $$a_{n+a} \mid a$$, nên $$a_{n+a} \mid f(n)$$ và $$a_{n+a} \mid g(n)$$, do đó $$a_{n+a} \mid a_n$$. Từ đó ta có $$a_{n+a} = a_n$$ với mọi $$n \in \mathbb{N}^*$$, hay ta có điều phải chứng minh. $$\square$$

---

**Định lý 6 (Định lý Hensel).** Cho đa thức $$f(x) \in \mathbb{Z}[x]$$ và số nguyên tố $$p$$. Nếu phương trình đồng dư $$f(x) \equiv 0 \pmod p$$ có đúng $$r$$ nghiệm nguyên phân biệt là $$x_1^{(1)}, x_2^{(1)}, \dots, x_r^{(1)}$$ thuộc đoạn $$[1; p]$$ sao cho $$f'(x_i^{(1)}) \not\equiv 0 \pmod p$$, $$\forall i = \overline{1, r}$$ thì phương trình đồng dư $$f(x) \equiv 0 \pmod{p^k}$$ có đúng $$r$$ nghiệm phân biệt thuộc đoạn $$[1; p^k]$$.

*Chứng minh.* Ta chứng minh khẳng định bằng quy nạp. Với $$k = 1$$ khẳng định hiển nhiên đúng theo giả thiết.

Giả sử khẳng định đúng với $$k \ge 1$$, nghĩa là phương trình đồng dư $$f(x) \equiv 0 \pmod{p^k}$$ có đúng $$r$$ nghiệm nguyên phân biệt là $$x_1^{(k)}, x_2^{(k)}, \dots, x_r^{(k)}$$ thuộc đoạn $$[1; p^k]$$ và $$f'(x_i^{(k)}) \not\equiv 0 \pmod p$$, $$\forall i = \overline{1, r}$$. Ta chứng minh khẳng định cũng đúng với $$k + 1$$.

Gọi $$x_0$$ là 1 nghiệm của phương trình $$f(x) \equiv 0 \pmod{p^k}$$. Xét số $$x_1 = x_0 + p^k t$$, $$t \in [0; p - 1]$$ với $$t$$ là nghiệm nguyên duy nhất của phương trình:

$$\frac{f(x_0)}{p^k} + f'(x_0) \cdot t \equiv 0 \pmod p,$$

hiển nhiên tồn tại duy nhất do $$\gcd(f'(x_0), p) = 1$$. Tương tự chứng minh định lý 3 ta có:

$$f(x_1) \equiv f(x_0) + f'(x_0) \cdot p^k t \equiv 0 \pmod{p^{k+1}}.$$

Vậy phương trình $$f(x) \equiv 0 \pmod{p^{k+1}}$$ có ít nhất $$r$$ nghiệm. Mặt khác, giả sử $$x$$ là nghiệm bất kỳ của $$f(x) \equiv 0 \pmod{p^{k+1}}$$. Khi đó $$f(x) \equiv 0 \pmod{p^k}$$, nên $$x$$ phải cùng số dư modulo $$p^k$$ với một trong các nghiệm $$x_0$$ ở bước $$k$$, tức $$x = x_0 + p^k t$$ với $$t \in [0; p - 1]$$. Khi đó $$t$$ phải thỏa mãn $$\frac{f(x_0)}{p^k} + f'(x_0) t \equiv 0 \pmod p$$ và $$t$$ là duy nhất do $$\gcd(f'(x_0), p) = 1$$. Do đó phương trình $$f(x) \equiv 0 \pmod{p^{k+1}}$$ có đúng $$r$$ nghiệm. Theo nguyên lý quy nạp ta có điều phải chứng minh. $$\square$$

---

**Định lý 7 (Lagrange).** Cho đa thức $$f(x) = a_n x^n + a_{n-1} x^{n-1} + \dots + a_1 x + a_0$$, $$n \ge 1$$, $$a_n \neq 0$$ với hệ số nguyên. Xét phương trình đồng dư $$f(x) \equiv 0 \pmod p$$, với $$p$$ là số nguyên tố. Nếu phương trình trên có $$n + 1$$ nghiệm phân biệt $$\pmod p$$ thì mọi hệ số $$a_i$$ ($$i = 0, 1, 2, \dots, n$$) đều chia hết cho $$p$$. Nói riêng khi đó $$f(a) \equiv 0 \pmod p$$, $$\forall a \in \mathbb{Z}$$.

*(Việc chứng minh định lý này dành cho bạn đọc.)*

## 2. Một số ví dụ minh họa

**Ví dụ 1 (USA 2010).** Cho $$P(x)$$ là đa thức hệ số nguyên thỏa mãn $$P(0) = 0$$ và $$\gcd(P(0), P(1), \dots) = 1$$. Chứng minh rằng có vô hạn số nguyên dương $$n$$ sao cho

$$\gcd(P(n) - P(0), P(n + 1) - P(1), \dots) = n.$$

*Lời giải.* Từ giả thiết $$P(0) = 0$$ và $$\gcd(P(0), P(1), \dots) = 1$$ nên $$P$$ khác đa thức hằng, do đó không mất tính tổng quát giả sử $$P'(1) \neq 0$$. Ta chứng minh nếu $$p$$ là 1 số nguyên tố bất kỳ sao cho $$p \nmid P'(1)$$ thì $$n = p^k$$, $$k \in \mathbb{Z}^+$$ thỏa mãn yêu cầu đề bài.

Thật vậy, vì $$p^k \mid P(p^k + i) - P(i)$$, $$\forall i \in \mathbb{Z}$$ nên $$p^k \mid \gcd(P(p^k) - P(0), P(p^k + 1) - P(1), \dots)$$. Mặt khác theo mở rộng của bổ đề tiếp tuyến ta có:

$$P(p^k + 1) - P(1) \equiv P'(1) p^k \pmod{p^{k+1}}.$$

Mà $$p \nmid P'(1)$$ nên $$v_p(P(p^k + 1) - P(1)) = k$$. Cuối cùng ta chỉ ra rằng không tồn tại số nguyên tố $$q \neq p$$ là ước chung của các số $$P(p^k) - P(0), P(p^k + 1) - P(1), \dots$$. Giả sử trái lại với mọi $$i$$, ta có $$q \mid P(p^k + i) - P(i)$$. Mặt khác ta cũng có $$q \mid P(bq + i) - P(i)$$, $$\forall b \in \mathbb{Z}$$. Từ đây suy ra:

$$P(i + a p^k + bq) \equiv P(i) \pmod q, \quad \forall a, b \in \mathbb{Z}.$$

Mà $$(p^k, q) = 1$$ nên tồn tại $$a, b \in \mathbb{Z}$$ để $$a p^k + bq = 1$$, kéo theo $$q \mid P(i + 1) - P(i)$$, $$\forall i \in \mathbb{Z}$$. Cộng dồn lại:

$$q \mid (P(1) - P(0)) + (P(2) - P(1)) + \dots + (P(i + 1) - P(i)) = P(i + 1) - P(0) = P(i + 1), \quad \forall i \in \mathbb{Z}.$$

Mà $$\gcd(P(0), P(1), \dots) = 1$$ nên mâu thuẫn. Vậy $$n = p^k$$ thỏa mãn, và có vô số số $$p$$ như thế, nên ta có đpcm. $$\square$$

---

**Ví dụ 2 (KHTN 2011).** Chứng minh rằng với mỗi số tự nhiên $$n$$, tồn tại duy nhất số nguyên dương $$x \in [1; 5^n]$$ sao cho $$5^n \mid x^3 - x + 1$$.

*Lời giải.* Xét đa thức $$f(x) = x^3 - x + 1$$. Bằng cách thử trực tiếp ta thấy phương trình đồng dư $$f(x) \equiv 0 \pmod 5$$ có duy nhất nghiệm là $$3$$ trong $$\overline{1, 5}$$, mà $$5 \nmid f'(3) = 26$$, nên theo định lý 6 ta có ngay đpcm. $$\square$$

---

**Ví dụ 3 (Putnam 2008).** Cho $$p$$ là 1 số nguyên tố và đa thức $$f(x) \in \mathbb{Z}[x]$$ thỏa mãn $$\{f(0), f(1), \dots, f(p^2 - 1)\}$$ là hệ thặng dư đầy đủ modulo $$p^2$$. Chứng minh rằng $$\{f(0), f(1), \dots, f(p^3 - 1)\}$$ là hệ thặng dư đầy đủ modulo $$p^3$$.

*Lời giải.* Trước tiên ta chứng minh rằng $$f'(x)$$ không chia hết cho $$p$$ với mọi $$x$$ nguyên. Thật vậy, giả sử tồn tại $$x$$ nguyên sao cho $$p \mid f'(x)$$, khi đó tồn tại $$y \in \mathbb{Z}$$, $$0 \le y < p$$ sao cho $$x \equiv y \pmod p$$, suy ra $$f'(y) \equiv f'(x) \equiv 0 \pmod p$$. Áp dụng bổ đề tiếp tuyến ta được:

$$f(y + p) \equiv f'(y)p + f(y) \equiv f(y) \pmod{p^2}.$$

Mà $$0 \le y < y + p \le p^2 - 1$$, mâu thuẫn giả thiết hệ thặng dư đầy đủ modulo $$p^2$$. Vậy không tồn tại $$x \in \mathbb{Z}$$ để $$p \mid f'(x)$$. $$(1)$$

Tiếp theo, giả sử tồn tại $$a, b \in \mathbb{Z}$$, $$0 \le a < b < p^3$$ sao cho $$f(a) \equiv f(b) \pmod{p^3}$$. Đặt $$a = a_0 + p^2 a_1$$, $$b = b_0 + p^2 b_1$$ ($$0 \le a_0, b_0 < p^2$$; $$0 \le a_1, b_1 < p$$). Ta có $$f(a) \equiv f(a_0) \pmod{p^2}$$ và $$f(b) \equiv f(b_0) \pmod{p^2}$$. Do $$f(a) \equiv f(b) \pmod{p^2}$$ nên $$f(a_0) \equiv f(b_0) \pmod{p^2}$$, suy ra $$a_0 = b_0$$. Lại áp dụng bổ đề tiếp tuyến ta được:

$$0 \equiv f(a) - f(b) \equiv f(a_0) + p^2 a_1 f'(a_0) - f(b_0) - p^2 b_1 f'(b_0) \equiv p^2 f'(a_0)(a_1 - b_1) \pmod{p^3}.$$

Kết hợp với $$(1)$$ suy ra $$a_1 \equiv b_1 \pmod p$$, do đó $$a_1 = b_1$$, mâu thuẫn với $$a < b$$. Ta có đpcm. $$\square$$

---

**Ví dụ 4.** Tìm tất cả các đa thức $$f(x) \in \mathbb{Z}[x]$$ thỏa mãn nếu $$f(n) \mid f(m)$$ thì $$n \mid m$$.

*Lời giải.* Trước tiên ta chứng minh **Nhận xét 4:** Với đa thức $$f(x) \in \mathbb{Z}[x]$$ khác hằng thì tồn tại vô số $$p$$ nguyên tố thỏa mãn với mọi $$k$$ nguyên dương thì tồn tại $$n$$ nguyên dương sao cho $$p^k \mid f(n)$$.

Thật vậy: Không mất tính tổng quát ta có thể coi $$f$$ là đa thức bất khả quy. Khi đó $$f(x)$$ và $$f'(x)$$ nguyên tố cùng nhau, theo Định lý Bézout tồn tại $$k(x), l(x) \in \mathbb{Z}[x]$$ và $$A \in \mathbb{Z} \setminus \{0\}$$ để $$f(x)k(x) + f'(x)l(x) = A$$. Theo Định lý Schur, $$f(x)$$ có vô hạn ước nguyên tố $$p$$. Chọn $$p > \lvert A\rvert$$ thì $$p \nmid f'(x)$$ khi $$p \mid f(x)$$. Áp dụng Hensel Lifting ta chứng minh được nhận xét.

Quay trở lại bài toán, với $$n \in \mathbb{Z}$$ bất kỳ: $$f(f(n) + n) \equiv f(n) \equiv 0 \pmod{f(n)}$$, nên $$f(n) \mid f(n + f(n)) \Rightarrow n \mid n + f(n) \Rightarrow n \mid f(n)$$. Suy ra tồn tại $$k \ge 1$$ và $$g(x) \in \mathbb{Z}[x]$$ để $$f(x) = x^k g(x)$$ với $$g(0) \neq 0$$.

Giả sử $$g(x)$$ khác hằng thì theo nhận xét 4 ta chọn được $$p$$ nguyên tố thỏa $$p > \lvert g(0)\rvert$$ và $$p^k \mid g(m)$$ với $$m \in \mathbb{Z}^+$$ nào đó. Vì $$g(p) \equiv g(0) \pmod p$$, nên $$\gcd(g(p), p^k) = 1$$. Xét hệ đồng dư:

$$\begin{cases} n \equiv m \pmod{p^k} \\ n \equiv p \pmod{g(p)} \end{cases}$$

Hệ có nghiệm theo Định lý CRT. Khi đó $$g(p) \mid n - p \mid g(n) - g(p) \Rightarrow g(p) \mid g(n)$$ và $$p^k \mid m - n \mid g(m) - g(n) \Rightarrow p^k \mid g(n)$$. Do $$\gcd(p^k, g(p)) = 1$$ nên $$f(p) = p^k g(p) \mid g(n) \mid f(n)$$, kéo theo $$p \mid n$$. Mặt khác $$p \mid p^k \mid g(n)$$ và $$g(n) \equiv g(0) \pmod n$$, suy ra $$p \mid g(0)$$, mâu thuẫn với cách chọn $$p > \lvert g(0)\rvert$$.

Vậy $$g(x)$$ là đa thức hằng. Do đó tất cả đa thức cần tìm có dạng $$f(x) = a \cdot x^k$$ với $$a \in \mathbb{Z} \setminus \{0\}$$ và $$k \in \mathbb{Z}^+$$. Thử lại thấy thỏa mãn. $$\square$$

---

**Ví dụ 5.** Tìm tất cả đa thức $$P(x) \in \mathbb{Z}[x]$$ thỏa mãn tồn tại vô hạn số $$n \in \mathbb{Z}^+$$ sao cho $$P(P(n) + n)$$ là số nguyên tố.

*Lời giải.* Gọi $$A$$ là tập các số $$n \in \mathbb{Z}^+$$ thỏa mãn $$P(P(n) + n)$$ là số nguyên tố. Khi đó:

$$P(P(n) + n) \equiv P(n) \equiv 0 \pmod{P(n)} \Rightarrow P(n) \mid P(P(n) + n), \quad \forall n \in A.$$

Do đó $$\lvert P(n)\rvert = 1$$ hoặc $$\lvert P(n)\rvert = P(P(n) + n)$$, $$\forall n \in A$$. Vì $$A$$ vô hạn nên $$P(x) = P(P(x) + x)$$, $$\forall x \in \mathbb{R}$$, hoặc $$P(x) = -P(P(x) + x)$$, hoặc $$P(x) \equiv \pm 1$$ (loại vì không tạo ra số nguyên tố). Đặt $$\deg P(x) = k$$. Nếu $$k \ge 2$$ thì từ bậc hai vế có $$k^2 = k \Rightarrow$$ vô lý. Nếu $$k = 1$$, đặt $$P(x) = ax + b$$ ($$a \neq 0$$): phương trình $$ax + b = \pm (a(ax+b+x)+b)$$ cho $$a(a+1) = \pm a \Rightarrow a = -2$$ (khi dấu trừ, tức $$P(P(n)+n) = -P(n)$$ không thể dương vô hạn lần nếu $$P(n) > 0$$) hoặc $$a = 0$$ (loại). Với $$k = 0$$, $$P(x) = p$$ với $$p$$ là số nguyên tố. Vậy đa thức duy nhất thỏa mãn là $$P(x) = p$$ với $$p$$ là số nguyên tố. $$\square$$

---

**Ví dụ 6 (VMO 2000).** Xét đa thức $$P(x) = x^3 + 153x^2 - 111x + 38$$. Chứng minh rằng có đúng $$9$$ số nguyên $$a \in [1; 3^{2000}]$$ sao cho $$P(a)$$ chia hết cho $$3^{2000}$$.

*Lời giải.* Ta thấy $$3 \mid 153x^2 - 111x \Rightarrow 3 \mid x^3 + 38 \Rightarrow x \equiv 1 \pmod 3$$. Đặt $$x = 3k + 1$$, $$k \in \mathbb{Z}$$ thì:

$$x^3 + 153x^2 - 111x + 38 = 27(k^3 + 52k^2 + 22k + 3).$$

Do đó với $$1 \le a \le 3^{2000}$$ thì $$3^{2000} \mid P(a) \Leftrightarrow 3^{1997} \mid Q(k)$$ với $$0 \le k < 3^{1999}$$, trong đó $$Q(k) = k^3 + 52k^2 + 22k + 3$$. Mà $$3 \mid 51k^2 + 21k + 3$$, nên $$3 \mid k^3 + k^2 + k = k(k^2 + k + 1) \Rightarrow k \equiv 0 \pmod 3$$.

Đặt $$k = 3t$$, $$t \in \mathbb{Z}$$ thì $$k^3 + 52k^2 + 22k + 3 = 3(9t^3 + 156t^2 + 22t + 1)$$. Do đó $$3^{1997} \mid Q(k) \Leftrightarrow 3^{1996} \mid R(t)$$ với $$0 \le t < 3^{1998}$$, trong đó $$R(t) = 9t^3 + 156t^2 + 22t + 1$$.

Vì $$3 \nmid R'(t) = 27t^2 + 312t + 22$$ và trong khoảng $$[1; 3]$$ chỉ có $$t = 2$$ thỏa $$3 \mid R(2)$$, áp dụng Định lý Hensel suy ra phương trình $$R(t) \equiv 0 \pmod{3^{1996}}$$ có duy nhất 1 nghiệm $$a$$ trong khoảng $$[1; 3^{1996}]$$. Khi đó trong $$[0; 3^{1998} - 1]$$ có đúng $$9$$ nghiệm là $$a + j \cdot 3^{1996}$$ ($$j = 0, 1, \dots, 8$$). Vậy có tổng cộng $$9$$ nghiệm. $$\square$$

---

**Ví dụ 7.** Cho $$A$$ là một tập vô hạn các số nguyên dương. Tìm tất cả các số nguyên dương $$n$$ thỏa mãn với mọi $$a \in A$$ thì:

$$1 + a + a^2 + \dots + a^n \mid 1 + a^{1!} + a^{2!} + \dots + a^{n!}.$$

*Lời giải.* Xét $$P(x) = 1 + x + x^2 + \dots + x^n$$ và $$Q(x) = 1 + x^{1!} + x^{2!} + \dots + x^{n!}$$. Từ giả thiết ta có $$P(a) \mid Q(a)$$ với vô số $$a \in \mathbb{Z}^+$$, kéo theo $$P(x) \mid Q(x)$$ trên $$\mathbb{Z}[x]$$.

Ta thấy $$x^{n+1} \equiv 1 \pmod{P(x)}$$. Gọi $$t_i$$ là số dư trong phép chia $$i!$$ cho $$n + 1$$, $$\forall i = \overline{1, n}$$. Khi đó:

$$Q(x) \equiv x^0 + x^{t_1} + x^{t_2} + \dots + x^{t_n} := S(x) \pmod{P(x)}.$$

Vì $$0 \le t_i \le n$$ và $$P(x) \mid S(x)$$ nên $$S(x)$$ phải là bội của $$P(x)$$, tức $$S(x) = P(x)$$ và $$\{0, 1!, 2!, \dots, n!\}$$ phải là 1 hệ thặng dư đầy đủ modulo $$n + 1$$. Nếu $$n \ge 4$$ thì $$n! \equiv 0 \pmod{n+1}$$ khi $$n+1$$ là hợp số (với $$n \ge 4$$, $$n+1 \neq 4$$), suy ra $$n+1$$ phải là số nguyên tố. Nhưng theo Định lý Wilson thì $$n! \equiv -1 \equiv n \pmod{n+1}$$ và $$(n-1)! \equiv 1 \pmod{n+1}$$ trùng với $$0! \equiv 1$$, mâu thuẫn. Vậy $$n \le 3$$. Thử trực tiếp thấy chỉ có $$n = 1, 2$$ thỏa mãn. $$\square$$

---

**Ví dụ 8.** Tìm tất cả các đa thức $$f(x) \in \mathbb{Z}[x]$$ thỏa mãn điều kiện:

$$\gcd(f(n), f(2^n)) = 1, \quad \forall n \in \mathbb{Z}^+.$$

*Lời giải.* Giả sử tồn tại $$k \in \mathbb{Z}^+$$ để $$f(2^k)$$ có ước nguyên tố là $$p$$.
- **TH1: $$p = 2$$.** Chọn $$s$$ chẵn và $$s > k$$ khi đó $$2 \mid 2^s - 2^k \mid f(2^s) - f(2^k) \Rightarrow 2 \mid f(2^s)$$, và $$2 \mid 2^s - s \mid f(2^s) - f(s) \Rightarrow 2 \mid f(s)$$, dẫn đến mâu thuẫn do $$\gcd(f(2^s), f(s)) \ge 2$$.
- **TH2: $$p \ge 3$$.** Xét hệ phương trình đồng dư ẩn $$s$$:
  $$\begin{cases} s \equiv 2^k \pmod p \\ s \equiv k \pmod{p - 1} \end{cases}$$
  Hệ có nghiệm theo Định lý CRT và theo Định lý Euler thì $$2^s \equiv s \equiv 2^k \pmod p \Rightarrow p \mid \gcd(f(2^s), f(s))$$, mâu thuẫn.

Vậy $$f(2^k)$$ chỉ có thể nhận giá trị $$1$$ hoặc $$-1$$ tại vô số điểm, hay $$f$$ đồng nhất $$1$$ hoặc $$-1$$. Thử lại thấy thỏa mãn. $$\square$$

---

**Ví dụ 9.** Tìm tất cả đa thức $$P(x) \in \mathbb{Z}[x]$$ thỏa mãn $$\sigma(n) \mid P(n)$$, $$\forall n \in \mathbb{Z}^+$$.

*Lời giải.* Giả sử tồn tại đa thức $$P(x) \in \mathbb{Z}[x]$$ khác $$0$$ thỏa mãn yêu cầu bài toán. Đặt $$P(x) = a_n x^n + \dots + a_1 x + a_0$$, $$a_n \neq 0$$. Chọn $$n = p^\alpha q^\beta$$ với $$p, q$$ nguyên tố phân biệt và $$\beta + 1 = (p - 1) p^k x$$ (tức $$\beta + 1 \equiv 0 \pmod{(p-1)p^\alpha}$$). Theo Định lý Euler, $$q^{\beta+1} \equiv 1 \pmod{p^{\alpha+1}}$$, suy ra $$v_p\left(\frac{q^{\beta+1}-1}{q-1}\right) \ge \alpha$$ (chọn $$q \not\equiv 1 \pmod p$$). Do $$\sigma(n) = \frac{p^{\alpha+1}-1}{p-1} \cdot \frac{q^{\beta+1}-1}{q-1}$$, ta có:

$$p^\alpha \mid \sigma(n) \mid P(n) = P(p^\alpha q^\beta) \Rightarrow p^\alpha \mid a_0.$$

Cho $$\alpha \to +\infty$$ ta được $$a_0 = 0$$. Do đó $$P(x) = x^m Q(x)$$ với $$m \in \mathbb{Z}^+$$ và $$Q(0) \neq 0$$. Lặp lại lập luận tương tự cho $$n = p^a q^b$$ với $$b + 1 \equiv 0 \pmod{(p-1)p^{(m+1)a}}$$, ta suy ra $$p^a \mid Q(0)$$, cho $$a \to +\infty \Rightarrow Q(0) = 0$$, mâu thuẫn. Vậy $$P(x) \equiv 0$$ là đa thức duy nhất thỏa mãn. $$\square$$

---

**Ví dụ 10 (Iran TST).** Tìm tất cả đa thức $$P(x) \in \mathbb{Z}[x]$$ thỏa mãn nếu $$\gcd(m, n) = 1$$ thì $$\gcd(P(m), P(n)) = 1$$.

*Lời giải.* Nếu $$P(x) = c$$ là hằng số thì $$P(x) \equiv 1$$ hoặc $$P(x) \equiv -1$$. Xét $$P(x)$$ khác hằng. Với $$p$$ nguyên tố bất kỳ, ta có $$P(p + P(p)) \equiv P(p) \equiv 0 \pmod{P(p)}$$. Nếu tồn tại vô số $$p$$ nguyên tố để $$p \nmid P(p)$$ thì $$\gcd(p, P(p)) = 1 \Rightarrow \gcd(P(p), P(p + P(p))) = 1$$, suy ra $$\lvert P(p)\rvert = 1$$ với vô số $$p$$, mâu thuẫn. Vậy với mọi $$p$$ nguyên tố đủ lớn thì $$p \mid P(p) \Rightarrow x \mid P(x)$$.

Khi đó tồn tại $$G(x) \in \mathbb{Z}[x]$$ để $$P(x) = x^k G(x)$$ với $$k \in \mathbb{Z}^+$$ và $$x \nmid G(x)$$. Nếu $$G(x)$$ hằng thì $$P(x) = \pm x^k$$. Nếu $$G(x)$$ khác hằng thì với $$\gcd(m, n) = 1$$ ta có $$1 = \gcd(P(m), P(n)) = \gcd(m^k G(m), n^k G(n)) \Rightarrow \gcd(G(m), G(n)) = 1$$, nên $$x \mid G(x)$$, mâu thuẫn. Vậy tất cả đa thức thỏa mãn là $$P(x) \equiv 1$$, $$P(x) \equiv -1$$, $$P(x) \equiv x^n$$, $$P(x) \equiv -x^n$$ ($$n \in \mathbb{Z}^+$$). $$\square$$

## 3. Bài tập rèn luyện

**Bài toán 1.** Tìm tất cả đa thức $$f(x) \in \mathbb{Z}[x]$$, thỏa mãn với mọi $$n \in \mathbb{Z}^+$$ thì $$f(n)$$ cũng nguyên dương, và $$f(n!) = (f(n))!$$.

**Bài toán 2.** Cho đa thức $$P(x) \in \mathbb{Z}[x]$$ thỏa mãn tồn tại số nguyên $$m$$ sao cho $$P(1), P(2), \dots, P(m)$$ không chia hết cho $$m$$. Chứng minh rằng $$P(a) \neq 0$$, $$\forall a \in \mathbb{Z}$$.

**Bài toán 3.** Cho đa thức $$f(x) \in \mathbb{Z}[x]$$ khác đa thức hằng và gọi $$n, k$$ là hai số nguyên dương. Chứng minh rằng tồn tại số nguyên dương $$a$$ sao cho mỗi số $$f(a), f(a+1), \dots, f(a+n-1)$$ có ít nhất $$k$$ ước nguyên tố phân biệt.

**Bài toán 4.** Cho 2 đa thức $$P(x), Q(x) \in \mathbb{Z}[x]$$. Ta ký hiệu $$P(x) \equiv Q(x) \pmod 2$$ nếu tất cả các hệ số của đa thức $$P(x) - Q(x)$$ đều là số chẵn. Xét dãy đa thức $$P_n(x)$$ được xác định bởi:

$$P_1(x) = P_2(x) = 1, \quad P_{n+2}(x) = P_{n+1}(x) + x P_n(x).$$

Chứng minh rằng $$P_{2^n}(x) \equiv 1 \pmod 2$$, với mọi $$n$$ nguyên dương.

**Bài toán 5.** Cho $$\overline{abc}$$ là 1 số nguyên tố. Chứng minh rằng phương trình $$ax^2 + bx + c = 0$$ không có nghiệm hữu tỷ.

**Bài toán 6.** Gọi $$d(n)$$ là ước nguyên tố nhỏ nhất của $$n$$ nguyên, với $$n \notin \{-1, 0, 1\}$$, và ký hiệu $$d(-1) = d(0) = d(1) = 0$$. Tìm tất cả đa thức $$P(x) \in \mathbb{Z}[x]$$ thỏa mãn:

$$P(n + d(n)) = n + d(P(n)), \quad \forall n \in \mathbb{Z}.$$

**Bài toán 7 (Romania 2001).** Tìm tất cả các cặp số nguyên dương $$(m, n)$$ với $$m, n \ge 2$$ sao cho:

$$m \mid a^n - 1, \quad \forall a = \overline{1, n}.$$

**Bài toán 8.** Tìm tất cả số nguyên dương $$k$$ thỏa mãn tồn tại đa thức $$f(x) \in \mathbb{Z}[x]$$ và có bậc lớn hơn 1, sao cho với mọi $$p$$ nguyên tố, và mọi $$a, b$$ tự nhiên mà $$p \mid ab - k$$, thì $$p \mid f(a)f(b) - k$$.

**Bài toán 9.** Cho $$P(x) \in \mathbb{Z}[x]$$ và tập $$A = \{a_1, a_2, \dots, a_n\}$$ gồm $$n$$ số nguyên dương phân biệt. Biết rằng với mọi $$m$$ nguyên dương, tồn tại $$1 \le j \le n$$ sao cho $$a_j \mid P(m)$$. Chứng minh rằng tồn tại $$1 \le j_0 \le n$$ thỏa mãn:

$$a_{j_0} \mid P(m), \quad \forall m \in \mathbb{Z}^+.$$

**Bài toán 10 (Ukraine MO 2016).** Cho 2 đa thức $$P(x), Q(x) \in \mathbb{Z}^+[x]$$, xét dãy số $$(x_n)$$ xác định bởi:

$$x_n = 2016^{P(n)} + Q(n), \quad \forall n \ge 1.$$

Chứng minh rằng tồn tại vô hạn số nguyên tố $$p$$ thỏa mãn: ứng với mỗi $$p$$, tồn tại $$m$$ sao cho $$p \mid x_m$$.
