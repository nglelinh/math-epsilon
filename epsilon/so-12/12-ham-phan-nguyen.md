---
layout: epsilon_article
issue_slug: "so-12"
slug: "12-ham-phan-nguyen"
section: "Chuyên đề"
title: "Hàm Phần Nguyên"
author: "Nguyễn Tất Thu"
pages: "107–124"
year: 2016
lang: vi
permalink: /epsilon/so-12/ham-phan-nguyen/
---

*Nguyễn Tất Thu (Trường THPT Chuyên Lương Thế Vinh - Đồng Nai)*

## Giới thiệu

Phần nguyên là một khái niệm đơn giản trong số học nhưng có rất nhiều ứng dụng cả trong toán học lẫn toán ứng dụng và công nghệ thông tin. Bài viết này trình bày các định lí cơ bản về phần nguyên cùng một số ví dụ và bài toán áp dụng.

## 1. Khái niệm về hàm phần nguyên

### 1.1. Định nghĩa

**Định nghĩa 1.** Với số thực $$x$$, tồn tại duy nhất số nguyên $$n$$ thoả $$n \leqslant x < n + 1$$. Ta nói $$n$$ là số nguyên lớn nhất nhỏ hơn hoặc bằng $$x$$, gọi là phần nguyên của $$x$$.

Kí hiệu $$n = [x]$$ (hoặc $$n = \lfloor x \rfloor$$). Hiệu $$x - [x]$$ được gọi là phần lẻ (phần thập phân) của $$x$$ và kí hiệu $$\{x\}$$.

### 1.2. Tính chất cơ bản

Sử dụng định nghĩa phần nguyên, ta dễ dàng chứng minh được các tính chất sau:

**Định lý 1.** Ta có
1. Nếu $$x > y$$ thì $$[x] \geqslant [y]$$.
2. Với $$x, y$$ là các số thực, ta có $$[x] + [y] \leqslant [x + y] \leqslant [x] + [y] + 1$$.
3. Nếu $$a$$ và $$b$$ là số nguyên, $$b > 0$$, và $$q$$ là thương của phép chia $$a$$ cho $$b$$ thì $$q = \left[\frac{a}{b}\right]$$.
4. Với mọi số thực $$x$$ và mọi số nguyên $$n$$, ta có $$[x + n] = [x] + n$$.
5. Với mọi số thực dương $$x$$ và mọi số nguyên dương $$n$$ thì số bội nguyên dương của $$n$$ không vượt quá $$x$$ là $$\left[\frac{x}{n}\right]$$.
6. Với mọi số thực dương $$x$$ và mọi số nguyên dương $$n$$ thì $$\left[\frac{[x]}{n}\right] = \left[\frac{x}{n}\right]$$.
7. Với $$x$$ là số thực bất kì thì $$[2x] - 2[x]$$ bằng $$1$$ nếu $$\frac{1}{2} \leqslant \{x\} < 1$$ và bằng $$0$$ nếu $$0 \leqslant \{x\} < \frac{1}{2}$$.

*Chứng minh một số tính chất:*
- *(Tính chất 2)* Đặt $$n = [x], m = [y]$$. Suy ra $$x = n + \{x\}$$ và $$y = m + \{y\}$$, ta có

$$[x + y] = [m + n + \{x\} + \{y\}] = m + n + [\{x\} + \{y\}].$$

Mặt khác $$0 \leqslant \{x\} + \{y\} < 2$$ nên ta có điều phải chứng minh.
- *(Tính chất 5)* Chú ý các bội nguyên dương của $$n$$ là $$1 \cdot n, 2 \cdot n, \dots, k \cdot n$$. Ta có $$k \cdot n \leqslant x < (k + 1) \cdot n$$, tức là $$k \leqslant \frac{x}{n} < k + 1$$, kết thúc chứng minh.
- *(Tính chất 6)* Đặt $$\lfloor x \rfloor = m, \{x\} = \alpha$$. Từ thuật toán phép chia và tính chất 1 ta có

$$m = n\left\lfloor \frac{m}{n} \right\rfloor + r, \quad 0 \leqslant r \leqslant n - 1.$$

Khi đó $$0 \leqslant r + \alpha \leqslant n - 1 + \alpha < n$$, do đó $$\left\lfloor \frac{r + \alpha}{n} \right\rfloor = 0$$ và

$$\left\lfloor \frac{x}{n} \right\rfloor = \left\lfloor \frac{m + \alpha}{n} \right\rfloor = \left\lfloor \left\lfloor \frac{m}{n} \right\rfloor + \frac{r + \alpha}{n} \right\rfloor = \left\lfloor \frac{m}{n} \right\rfloor + \left\lfloor \frac{r + \alpha}{n} \right\rfloor = \left\lfloor \frac{m}{n} \right\rfloor = \left\lfloor \frac{\lfloor x \rfloor}{n} \right\rfloor.$$

- *(Tính chất 7)* Ta có $$x = [x] + \{x\}$$. Suy ra

$$[2x] - 2[x] = [2[x] + 2\{x\}] - 2[[x] + \{x\}] = [2\{x\}] - 2[\{x\}] = [2\{x\}].$$

Do đó:
  - Nếu $$\frac{1}{2} \leqslant \{x\} < 1$$ thì $$1 \leqslant 2\{x\} < 2 \Rightarrow [2\{x\}] = 1 \Rightarrow [2x] - 2[x] = 1$$.
  - Nếu $$0 \leqslant \{x\} < \frac{1}{2}$$ thì $$0 \leqslant 2\{x\} < 1 \Rightarrow [2\{x\}] = 0 \Rightarrow [2x] - 2[x] = 0$$.

### 1.3. Công thức Polignac

**Định lý 2.** Cho $$p$$ là một số nguyên tố và $$n$$ là một số nguyên dương, khi đó số mũ của số nguyên tố $$p$$ trong phân tích tiêu chuẩn của $$n!$$ được tính theo công thức

$$v_p(n!) = \sum_{i=1}^{\infty} \left[\frac{n}{p^i}\right].$$

### 1.4. Một số tính chất của hàm phần nguyên và điểm nguyên

**Định lý 3.** Cho $$p$$ là số nguyên tố lẻ và $$q$$ là số nguyên không chia hết cho $$p$$. Nếu $$f : \mathbb{Z}_+^* \to \mathbb{R}$$ là một hàm thoả
- i) $$\frac{f(k)}{p}$$ không là số nguyên với $$k = 1, 2, \dots, p - 1$$;
- ii) $$f(k) + f(p - k)$$ là số nguyên chia hết cho $$p$$ với mọi $$k = 1, 2, \dots, p - 1$$.

Khi đó

$$\sum_{k=1}^{p-1} \left\lfloor f(k)\frac{q}{p} \right\rfloor = \frac{q}{p}\sum_{k=1}^{p-1} f(k) - \frac{p - 1}{2}. \quad (1)$$

*Lời giải.* Từ ii) ta có

$$\frac{qf(k)}{p} + \frac{qf(p - k)}{p} \in \mathbb{Z}. \quad (2)$$

Và từ i), ta có $$\frac{qf(k)}{p} \notin \mathbb{Z}$$ và $$\frac{qf(p - k)}{p} \notin \mathbb{Z}$$ với $$k = 1, 2, \dots, p - 1$$. Do đó

$$0 < \left\{\frac{qf(k)}{p}\right\} + \left\{\frac{qf(p - k)}{p}\right\} < 2.$$

Nhưng từ $$(2)$$,

$$\left\{\frac{qf(k)}{p}\right\} + \left\{\frac{qf(p - k)}{p}\right\} \in \mathbb{Z}$$

nên

$$\left\{\frac{qf(k)}{p}\right\} + \left\{\frac{qf(p - k)}{p}\right\} = 1, \quad k = 1, 2, \dots, p - 1.$$

Lấy tổng hai lần ta có

$$\sum_{k=1}^{p-1} \left\{\frac{qf(k)}{p}\right\} = \frac{p - 1}{2}.$$

Nên

$$\sum_{k=1}^{p-1} \frac{q}{p} f(k) - \sum_{k=1}^{p-1} \left\lfloor f(k)\frac{q}{p} \right\rfloor = \frac{p - 1}{2}.$$

Từ đó ta có điều phải chứng minh.

---

**Định lý 4.** Cho $$a, c$$ là các số thực không âm và $$f : [a; b] \to [c; d]$$ là một song ánh và là hàm tăng. Khi đó

$$\sum_{a \leqslant k \leqslant b} \lfloor f(k) \rfloor + \sum_{c \leqslant k \leqslant d} \left\lfloor f^{-1}(k) \right\rfloor - n(G_f) = \lfloor b \rfloor \lfloor d \rfloor - \alpha(a) \cdot \alpha(c), \quad (3)$$

với $$k$$ là số nguyên, $$n(G_f)$$ là số điểm có toạ độ là số tự nhiên trên đồ thị của hàm $$f$$ và $$\alpha : \mathbb{R} \to \mathbb{Z}$$ được xác định bởi

$$\alpha(x) = \begin{cases} \lfloor x \rfloor & \text{nếu } x \in \mathbb{R} \setminus \mathbb{Z} \\ 0 & \text{nếu } x = 0 \\ x - 1 & \text{nếu } x \in \mathbb{Z} \setminus \{0\} \end{cases}$$

*Lời giải.* Với mỗi miền bị chặn $$M$$ trong mặt phẳng, ta kí hiệu $$n(M)$$ là số điểm có toạ độ là số tự nhiên nằm trong $$M$$.

Hàm $$f$$ tăng và song ánh nên liên tục. Xét các tập sau:

$$M_1 = \{(x; y) \in \mathbb{R}^2 \mid a \leqslant x \leqslant b, \; 0 \leqslant y \leqslant f(x)\},$$

$$M_2 = \{(x; y) \in \mathbb{R}^2 \mid c \leqslant y \leqslant d, \; 0 \leqslant x \leqslant f^{-1}(y)\},$$

$$M_3 = \{(x; y) \in \mathbb{R}^2 \mid 0 \leqslant x \leqslant b, \; 0 \leqslant y \leqslant d\},$$

$$M_4 = \{(x; y) \in \mathbb{R}^2 \mid 0 \leqslant x \leqslant a, \; 0 \leqslant y \leqslant c\}.$$

Khi đó

$$n(M_1) = \sum_{a \leqslant k \leqslant b} \lfloor f(k) \rfloor, \quad n(M_2) = \sum_{c \leqslant k \leqslant d} \left\lfloor f^{-1}(k) \right\rfloor,$$

$$n(M_3) = \lfloor b \rfloor \cdot \lfloor d \rfloor, \quad n(M_4) = \alpha(a) \cdot \alpha(c).$$

Ta có

$$n(M_1) + n(M_2) - n(M_1 \cap M_2) = n(M_1 \cup M_2).$$

Vì vậy

$$n(M_1) + n(M_2) - n(G_f) = n(M_3) - n(M_4).$$

Từ đó kết thúc sự chứng minh.

![Minh họa các miền M1 và M2 trong chứng minh Định lý 4](/public/epsilon/so-12/figures/fig12-1.svg)

---

**Định lý 5.** Cho $$m, n, s$$ là các số nguyên dương, $$m \leqslant n$$. Khi đó

$$\sum_{k=1}^{s} \left\lfloor \frac{km}{n} \right\rfloor + \sum_{1 \leqslant k \leqslant \frac{ms}{n}} \left\lfloor \frac{kn}{m} \right\rfloor = s \cdot \left\lfloor \frac{ms}{n} \right\rfloor + \left\lfloor \frac{\gcd(m, n) \cdot s}{n} \right\rfloor. \quad (4)$$

*Lời giải.* Trước hết ta chứng minh bổ đề sau:

**Bổ đề 1.** Trong dãy $$\frac{1 \cdot m}{n}, \frac{2 \cdot m}{n}, \dots, \frac{s \cdot m}{n}$$, chứa đúng $$\left\lfloor \frac{\gcd(m, n) \cdot s}{n} \right\rfloor$$ số nguyên.

*Chứng minh.* Gọi $$d = \gcd(m, n)$$, ta có $$m = dm_1, n = dn_1$$ với $$m_1, n_1 \in \mathbb{Z}$$ và $$\gcd(m_1, n_1) = 1$$.

Vì $$\gcd(m_1, n_1) = 1$$ nên trong dãy $$\frac{1 \cdot m_1}{n_1}, \frac{2 \cdot m_1}{n_1}, \dots, \frac{s \cdot m_1}{n_1}$$ có $$\left\lfloor \frac{s}{n_1} \right\rfloor$$ số nguyên.

Vì $$n_1 = \frac{n}{d} = \frac{n}{\gcd(m, n)}$$ nên có $$\left\lfloor \frac{s \cdot \gcd(m, n)}{n} \right\rfloor$$ số nguyên trong dãy. Bổ đề được chứng minh.

Để chứng minh kết quả của định lí, ta xét hàm $$f : [1; s] \to \left[\frac{m}{n}; \frac{ms}{n}\right]$$, $$f(x) = \frac{m}{n}x$$ thoả định lí 4. Theo bổ đề trên ta có $$n(G_f) = \left\lfloor \frac{\gcd(m, n) \cdot s}{n} \right\rfloor$$, từ đó suy ra điều phải chứng minh.

---

**Định lý 6.** Cho $$a, c$$ là các số thực không âm và $$f : [a; b] \to [c; d]$$ là một song ánh và là hàm giảm. Khi đó

$$\sum_{a \leqslant k \leqslant b} \lfloor f(k) \rfloor - \sum_{c \leqslant k \leqslant d} \left\lfloor f^{-1}(k) \right\rfloor = \lfloor b \rfloor \alpha(c) - \lfloor d \rfloor \alpha(a),$$

với $$k$$ là số nguyên và $$\alpha$$ là hàm được nói trong định lí 4.

*Lời giải.* Hàm $$f$$ song ánh và giảm nên nó liên tục. Xét các tập

$$N_1 = \{(x; y) \in \mathbb{R}^2 \mid a \leqslant x \leqslant b, \; c \leqslant y \leqslant f(x)\},$$

$$N_2 = \{(x; y) \in \mathbb{R}^2 \mid c \leqslant y \leqslant d, \; a \leqslant x \leqslant f^{-1}(y)\},$$

$$N_3 = \{(x; y) \in \mathbb{R}^2 \mid a \leqslant x \leqslant b, \; 0 \leqslant y \leqslant c\},$$

$$N_4 = \{(x; y) \in \mathbb{R}^2 \mid 0 \leqslant x \leqslant a, \; c \leqslant y \leqslant d\}.$$

Khi đó

$$\sum_{a \leqslant k \leqslant b} \lfloor f(k) \rfloor = n(N_1) + n(N_3), \quad \sum_{c \leqslant k \leqslant d} \left\lfloor f^{-1}(k) \right\rfloor = n(N_2) + n(N_4), \quad n(N_1) = n(N_2),$$

và

$$n(N_3) = (\lfloor b \rfloor - \alpha(a))\alpha(c), \quad n(N_4) = (\lfloor d \rfloor - \alpha(c))\alpha(a).$$

Vì vậy

$$\sum_{a \leqslant k \leqslant b} \lfloor f(k) \rfloor - \sum_{c \leqslant k \leqslant d} \left\lfloor f^{-1}(k) \right\rfloor = n(N_3) - n(N_4) = \lfloor b \rfloor \alpha(c) - \lfloor d \rfloor \alpha(a).$$

![Minh họa miền N1 trong chứng minh Định lý 6](/public/epsilon/so-12/figures/fig12-2.svg)

---

**Định lý 7 (Đẳng thức Hermite).** Cho $$n$$ là số nguyên dương. Khi đó với mỗi số thực $$x$$ ta có

$$[nx] = [x] + \left[x + \frac{1}{n}\right] + \dots + \left[x + \frac{n - 1}{n}\right].$$

*Lời giải.* Đặt

$$f(x) = [x] + \left[x + \frac{1}{n}\right] + \dots + \left[x + \frac{n - 1}{n}\right] - [nx].$$

Ta có

$$f\left(x + \frac{1}{n}\right) = \left[x + \frac{1}{n}\right] + \left[x + \frac{1}{n} + \frac{1}{n}\right] + \dots + \left[x + \frac{1}{n} + \frac{n - 1}{n}\right] - \left[n\left(x + \frac{1}{n}\right)\right]$$

$$= \left[x + \frac{1}{n}\right] + \left[x + \frac{2}{n}\right] + \dots + [x + 1] - [nx + 1].$$

Áp dụng $$[x + k] = [x] + k$$ với $$k \in \mathbb{Z}$$, ta được

$$f\left(x + \frac{1}{n}\right) = f(x) \quad \forall x \in \mathbb{R}.$$

Do đó $$f$$ là hàm tuần hoàn với chu kì $$\frac{1}{n}$$. Vì vậy ta chỉ cần nghiên cứu $$f(x)$$ trong $$0 \leqslant x < \frac{1}{n}$$. Nhưng $$f(x) = 0$$ với mọi $$x \in \left[0; \frac{1}{n}\right)$$, nên $$f(x) = 0, \; \forall x \in \mathbb{R}$$ và chứng minh hoàn tất.

## 2. Một số ví dụ áp dụng

**Ví dụ 1.** Tìm tất cả các số nguyên dương $$n$$ sao cho $$\left\lfloor \sqrt[n]{111} \right\rfloor$$ chia hết $$111$$.

*Lời giải.* Các ước nguyên dương của $$111$$ là $$1, 3, 37, 111$$. Ta có các trường hợp sau:
1. $$\left\lfloor \sqrt[n]{111} \right\rfloor = 1$$ hay $$1 \leqslant 111 < 2^n$$, ta có $$n \geqslant 7$$.
2. $$\left\lfloor \sqrt[n]{111} \right\rfloor = 3$$ hay $$3^n \leqslant 111 < 4^n$$, ta có $$n = 4$$.
3. $$\left\lfloor \sqrt[n]{111} \right\rfloor = 37$$ hay $$37^n \leqslant 111 < 38^n$$, điều này không thể xảy ra.
4. $$\left\lfloor \sqrt[n]{111} \right\rfloor = 111$$ hay $$n = 1$$.

Bởi vậy $$n = 1, n = 4$$ hoặc $$n \geqslant 7$$.

---

**Ví dụ 2.** Giải phương trình trên tập số thực

$$\lfloor x \lfloor x \rfloor \rfloor = 1.$$

*Lời giải.* Từ định nghĩa của $$\lfloor x \lfloor x \rfloor \rfloor = 1$$, ta có $$1 \leqslant x \lfloor x \rfloor < 2$$. Ta xét các trường hợp sau:
- $$x \in (-\infty; -1)$$. Thì $$\lfloor x \rfloor \leqslant -2$$ và $$x \lfloor x \rfloor > 2$$, dẫn tới mâu thuẫn.
- $$x = -1 \Rightarrow \lfloor x \rfloor = -1$$. Thì $$x \lfloor x \rfloor = 1$$ nên $$x = -1$$ là một lời giải.
- $$x \in (-1; 0)$$. Ta có $$\lfloor x \rfloor = -1$$ nên $$x \lfloor x \rfloor = -x < 1$$ (loại).
- $$x \in [0; 1)$$. Thì $$\lfloor x \rfloor = 0$$ và $$x \lfloor x \rfloor = 0 < 1$$, nên không có lời giải trong trường hợp này.
- $$x \in [1; 2)$$. Ta có $$\lfloor x \rfloor = 1$$ và $$x \lfloor x \rfloor = x$$ thoả bài toán.
- $$x \geqslant 2$$. Thì $$\lfloor x \rfloor \geqslant 2$$ và $$x \lfloor x \rfloor \geqslant 4$$, mâu thuẫn với yêu cầu đề bài.

Vì vậy $$x \in \{-1\} \cup [1; 2)$$.

---

**Ví dụ 3.** Tìm tất cả các số thực $$x > 1$$ sao cho $$\sqrt[n]{\lfloor x^n \rfloor}$$ ($$n \geqslant 2$$) là số nguyên dương với mọi số nguyên $$n$$.

*(Romanian Regional Mathematical Contest 2004)*

*Lời giải.* Đặt $$\sqrt[n]{\lfloor x^n \rfloor} = a_n$$, khi đó $$\lfloor x^n \rfloor = a_n^n$$ và $$a_n^n \leqslant x^n < a_n^n + 1$$.

Do đó $$a_n \leqslant x < \sqrt[n]{a_n^n + 1}$$ nên $$\lfloor x \rfloor = a_n$$. Bài toán thoả mãn với mọi số nguyên $$x \geqslant 2$$.

Giả sử có một giá trị của $$x$$ thoả bài toán và $$x$$ không phải là số nguyên. Đặt $$x = a + \alpha$$, $$a \in \mathbb{Z}, a \geqslant 1, 0 < \alpha < 1$$. Khi đó $$a^n < (a + \alpha)^n < a^n + 1$$, bởi vậy

$$1 < \left(1 + \frac{\alpha}{a}\right)^n < 1 + \frac{1}{a^n} \leqslant 2. \quad (5)$$

Mà theo bất đẳng thức Bernoulli, ta có $$\left(1 + \frac{\alpha}{a}\right)^n \geqslant 1 + n\frac{\alpha}{a} > 2$$ với $$n$$ đủ lớn. Dẫn đến sự mâu thuẫn với $$(5)$$. Vậy các số cần tìm là mọi số nguyên $$x \geqslant 2$$.

---

**Ví dụ 4.** *(THTT T10/466)* Chứng minh rằng

$$\frac{(3n)!}{n!(n + 1)!(n + 2)!}$$

là một số nguyên với mọi số nguyên $$n \geqslant 3$$.

*Lời giải.* Để chứng minh bài toán, ta chỉ cần chứng minh với mọi số nguyên tố $$p$$ ta luôn có

$$\sum_{k=1}^{\infty} \left[\frac{3n}{p^k}\right] \geqslant \sum_{k=1}^{\infty} \left(\left[\frac{n}{p^k}\right] + \left[\frac{n + 1}{p^k}\right] + \left[\frac{n + 2}{p^k}\right]\right). \quad (6)$$

Áp dụng đẳng thức Hermite ta có

$$\left[\frac{3n}{a}\right] = \left[\frac{n}{a}\right] + \left[\frac{n}{a} + \frac{1}{3}\right] + \left[\frac{n}{a} + \frac{2}{3}\right].$$

Hơn nữa, với $$a \geqslant 3$$, nên

$$\frac{n}{a} + \frac{1}{3} \geqslant \frac{n}{a} + \frac{1}{a} = \frac{n + 1}{a},$$

do đó

$$\left[\frac{n}{a} + \frac{1}{3}\right] \geqslant \left[\frac{n + 1}{a}\right].$$

Tương tự

$$\left[\frac{n}{a} + \frac{2}{3}\right] \geqslant \left[\frac{n + 2}{a}\right].$$

Từ đó suy ra

$$\left[\frac{3n}{a}\right] \geqslant \left[\frac{n}{a}\right] + \left[\frac{n + 1}{a}\right] + \left[\frac{n + 2}{a}\right]. \quad (7)$$

Do đó, nếu $$p \geqslant 3$$ thì sử dụng $$(7)$$ ta có được $$(6)$$.

Xét $$p = 2$$, khi đó $$(6)$$ trở thành

$$\sum_{k=1}^{\infty} \left[\frac{3n}{2^k}\right] \geqslant \sum_{k=1}^{\infty} \left(\left[\frac{n}{2^k}\right] + \left[\frac{n + 1}{2^k}\right] + \left[\frac{n + 2}{2^k}\right]\right). \quad (8)$$

Với $$n \geqslant 4$$ ta có

$$\log_2(3n) - \log_2(n + 2) = \log_2 \frac{3n}{n + 2} \geqslant 1,$$

nên tồn tại số nguyên dương $$q$$ sao cho

$$\log_2(n + 2) \leqslant q \leqslant \log_2(3n) \Rightarrow n + 2 \leqslant 2^q \leqslant 3n. \quad (9)$$

(Thực tế với $$n \geqslant 4$$ luôn có $$q \geqslant 3$$ sao cho $$n + 2 < 2^q < 3n$$, và với $$n = 3$$ chọn $$q = 3$$.) Do đó với $$n \geqslant 3$$ tồn tại số nguyên $$q \geqslant 3$$ thoả mãn $$(9)$$. Với $$k \geqslant 2, k \neq q$$, áp dụng $$(7)$$ ta có

$$\left[\frac{3n}{2^k}\right] \geqslant \left[\frac{n}{2^k}\right] + \left[\frac{n + 1}{2^k}\right] + \left[\frac{n + 2}{2^k}\right],$$

do đó để chứng minh $$(8)$$ ta chỉ cần chứng minh

$$\left[\frac{3n}{2}\right] + \left[\frac{3n}{2^q}\right] \geqslant \left[\frac{n}{2}\right] + \left[\frac{n + 1}{2}\right] + \left[\frac{n + 2}{2}\right] + \left[\frac{n}{2^q}\right] + \left[\frac{n + 1}{2^q}\right] + \left[\frac{n + 2}{2^q}\right]. \quad (10)$$

Bằng quy nạp ta chứng minh được

$$\left[\frac{3n}{2}\right] = \left[\frac{n}{2}\right] + \left[\frac{n + 1}{2}\right] + \left[\frac{n + 2}{2}\right] - 1,$$

và

$$\left[\frac{n}{2^q}\right] = \left[\frac{n + 1}{2^q}\right] = \left[\frac{n + 2}{2^q}\right] = 0, \quad \left[\frac{3n}{2^q}\right] \geqslant 1.$$

Nên $$(10)$$ đúng, hay bài toán được chứng minh.

---

**Ví dụ 5.** *(THTT 364)* Cho $$n$$ là số nguyên dương. Tính $$[S]$$ với

$$S = \sqrt{\frac{2 + 1}{2}} + \sqrt[3]{\frac{3 + 1}{3}} + \dots + \sqrt[n]{\frac{n + 1}{n}}.$$

*Lời giải.* Ta có $$S > n - 1$$. Mặt khác với mọi $$x > 0$$ và $$k \geqslant 2$$ là số nguyên dương, ta có bất đẳng thức

$$(1 + x)^k > 1 + kx \Rightarrow 1 + x > \sqrt[k]{1 + kx}.$$

Cho $$x = \frac{1}{k^2}$$ ta được

$$\sqrt[k]{1 + \frac{1}{k}} \leqslant 1 + \frac{1}{k^2},$$

do đó

$$S = \sum_{k=2}^{n} \sqrt[k]{1 + \frac{1}{k}} \leqslant \sum_{k=2}^{n} \left(1 + \frac{1}{k^2}\right) < \sum_{k=2}^{n} \left(1 + \frac{1}{k(k - 1)}\right) = \sum_{k=2}^{n} \left(1 + \frac{1}{k - 1} - \frac{1}{k}\right) = n - \frac{1}{n} < n.$$

Suy ra $$[S] = n - 1$$.

---

**Ví dụ 6.** Cho $$p$$ là số nguyên tố lẻ. Chứng minh rằng

$$\sum_{k=1}^{p-1} \left\lfloor \frac{k^3}{p} \right\rfloor = \frac{(p - 1)(p - 2)(p + 1)}{4}.$$

*(German Mathematical Olympiad 2002)*

*Lời giải.* Hàm $$f(x) = x^3$$ thoả mãn các điều kiện i) và ii) của định lí 3 nên ta có

$$\sum_{k=1}^{p-1} \left\lfloor k^3 \frac{q}{p} \right\rfloor = \frac{q}{p} \frac{(p - 1)^2 p^2}{4} - \frac{p - 1}{2} = \frac{(p - 1)(p^2 q - pq - 2)}{4}.$$

Cho $$q = 1$$ ta có điều phải chứng minh.

---

**Ví dụ 7.** Tính

$$S_n = \sum_{k=1}^{\frac{n(n+1)}{2}} \left\lfloor \frac{-1 + \sqrt{1 + 8k}}{2} \right\rfloor.$$

*Lời giải.* Xét hàm số

$$f : [1; n] \to \left[1; \frac{n(n + 1)}{2}\right], \quad f(x) = \frac{x(x + 1)}{2}.$$

Hàm $$f$$ tăng và song ánh. Ta thấy

$$n(G_f) = n \quad \text{và} \quad f^{-1}(x) = \frac{-1 + \sqrt{1 + 8x}}{2}.$$

Áp dụng định lí 4 ta có

$$\sum_{k=1}^{n} \left\lfloor \frac{k(k + 1)}{2} \right\rfloor + \sum_{k=1}^{\frac{n(n+1)}{2}} \left\lfloor \frac{-1 + \sqrt{1 + 8k}}{2} \right\rfloor - n = \frac{n^2(n + 1)}{2},$$

hay là

$$\sum_{k=1}^{\frac{n(n+1)}{2}} \left\lfloor \frac{-1 + \sqrt{1 + 8k}}{2} \right\rfloor = \frac{n^2(n + 1)}{2} + n - \frac{1}{2}\sum_{k=1}^{n} k(k + 1)$$

$$= \frac{n^2(n + 1)}{2} + n - \frac{n(n + 1)}{4} - \frac{n(n + 1)(2n + 1)}{12} = \frac{n(n^2 + 2)}{3}.$$

Từ đó dẫn đến kết luận của bài toán.

---

**Ví dụ 8.** *(VN TST 2005)* Cho số nguyên tố $$p (p > 3)$$. Tính
- a) $$S = \sum_{k=1}^{\frac{p-1}{2}} \left(\left[\frac{2k^2}{p}\right] - 2\left[\frac{k^2}{p}\right]\right)$$ nếu $$p \equiv 1 \pmod{4}$$.
- b) $$P = \sum_{k=1}^{\frac{p-1}{2}} \left[\frac{k^2}{p}\right]$$ nếu $$p \equiv 1 \pmod{8}$$.

*Lời giải.* Trước hết ta có bổ đề sau:

**Bổ đề 2.** Với $$p$$ là số nguyên tố thoả $$p \equiv 1 \pmod{4}$$ thì mỗi số tự nhiên $$a$$ với $$1 \leqslant a \leqslant \frac{p - 1}{2}$$ sẽ tồn tại duy nhất số tự nhiên $$b$$ thoả $$\frac{p + 1}{2} \leqslant b \leqslant p - 1$$ và $$a^2 + b^2 \equiv 0 \pmod{p}$$.

Thật vậy, theo định lí Wilson $$(p - 1)! \equiv -1 \pmod{p}$$. Với mỗi $$k = 1, 2, 3, \dots, \frac{p - 1}{2}$$, ta thấy

$$p - k \equiv -k \pmod{p} \Rightarrow k(p - k) \equiv -k^2 \pmod{p}.$$

Kết hợp với giả thiết $$p \equiv 1 \pmod{4} \Rightarrow 2 \mid \frac{p - 1}{2}$$, ta được

$$-1 \equiv (p - 1)! \equiv (-1)^{\frac{p - 1}{2}} \cdot \left(\left(\frac{p - 1}{2}\right)!\right)^2 \equiv \left(\left(\frac{p - 1}{2}\right)!\right)^2 \pmod{p}.$$

Đặt $$\varphi = \left(\frac{p - 1}{2}\right)! \Rightarrow \varphi^2 \equiv -1 \pmod{p}$$. Với mỗi $$1 \leqslant a \leqslant \frac{p - 1}{2}$$, ta chọn $$\frac{p + 1}{2} \leqslant b \leqslant p - 1$$ thoả $$b^2 \equiv a^2 \cdot \varphi^2 \pmod{p}$$, dễ thấy $$b$$ tồn tại và duy nhất. Khi đó

$$a^2 + b^2 \equiv a^2(1 + \varphi^2) \equiv 0 \pmod{p}.$$

Bổ đề được chứng minh.

a) Ta thấy tổng đã cho là

$$S = \sum_{k=1}^{\frac{p-1}{2}} \left(\left[\frac{2k^2}{p}\right] - 2\left[\frac{k^2}{p}\right]\right)$$

có đúng $$\frac{p - 1}{2}$$ số hạng.

Ta có $$[2x] - 2[x] = 0$$ hoặc $$1$$ (tính chất 7). Theo bổ đề thì với mỗi số tự nhiên $$a$$ thoả $$1 \leqslant a \leqslant \frac{p - 1}{2}$$ tồn tại duy nhất số tự nhiên $$b$$ thoả $$\frac{p + 1}{2} \leqslant b \leqslant p - 1$$ sao cho

$$a^2 + b^2 \equiv 0 \pmod{p} \Rightarrow a^2 + (p - b)^2 \equiv 0 \pmod{p},$$

do đó, tồn tại duy nhất số tự nhiên $$a'$$ thoả $$1 \leqslant a' \leqslant \frac{p - 1}{2}$$ sao cho

$$a^2 + (a')^2 \equiv 0 \pmod{p}.$$

Gọi $$x, y$$ lần lượt là số các số dư của phép chia $$k^2$$ cho $$p$$ ($$1 \leqslant k \leqslant \frac{p - 1}{2}$$) có giá trị lớn hơn $$\frac{p - 1}{2}$$ và nhỏ hơn $$\frac{p - 1}{2}$$. Theo nhận xét trên thì $$x = y$$, hơn nữa

$$x + y = \frac{p - 1}{2} \Rightarrow x = y = \frac{p - 1}{4}.$$

Từ đó ta có $$S = x \cdot 1 + y \cdot 0 = \frac{p - 1}{4}$$. Do đó, tổng cần tìm là $$\frac{p - 1}{4}$$.

b) Do $$p \equiv 1 \pmod{8}$$ nên tồn tại $$a$$ sao cho $$a^2 \equiv 2 \pmod{p}$$. Ta thấy rằng $$p \equiv 1 \pmod{8} \Rightarrow p \equiv 1 \pmod{4}$$. Ta có

$$P = \sum_{k=1}^{\frac{p-1}{2}} \left[\frac{k^2}{p}\right] = \sum_{k=1}^{\frac{p-1}{2}} \left(\left[\frac{2k^2}{p}\right] - \left[\frac{k^2}{p}\right]\right) - \sum_{k=1}^{\frac{p-1}{2}} \left(\left[\frac{2k^2}{p}\right] - 2\left[\frac{k^2}{p}\right]\right) = \sum_{k=1}^{\frac{p-1}{2}} \left(\left[\frac{2k^2}{p}\right] - \left[\frac{k^2}{p}\right]\right) - S.$$

Ta cần tính

$$\sum_{k=1}^{\frac{p-1}{2}} \left(\left[\frac{2k^2}{p}\right] - \left[\frac{k^2}{p}\right]\right) = \sum_{k=1}^{\frac{p-1}{2}} \left(\frac{2k^2}{p} - \frac{k^2}{p}\right) - \sum_{k=1}^{\frac{p-1}{2}} \left(\left\{\frac{2k^2}{p}\right\} - \left\{\frac{k^2}{p}\right\}\right) = \sum_{k=1}^{\frac{p-1}{2}} \left(\frac{k^2}{p}\right) - \sum_{k=1}^{\frac{p-1}{2}} \left(\left\{\frac{2k^2}{p}\right\} - \left\{\frac{k^2}{p}\right\}\right),$$

trong đó $$p \equiv 1 \pmod{8}$$.

Theo nhận xét trên thì tập hợp các số dư khi chia $$k^2$$, $$1 \leqslant k \leqslant \frac{p - 1}{2}$$ cho $$p$$ trùng với tập hợp các số dư khi chia $$2k^2$$, $$1 \leqslant k \leqslant \frac{p - 1}{2}$$ cho $$p$$, tức là

$$\sum_{k=1}^{\frac{p-1}{2}} \left(\left\{\frac{2k^2}{p}\right\} - \left\{\frac{k^2}{p}\right\}\right) = 0,$$

suy ra

$$\sum_{k=1}^{\frac{p-1}{2}} \left(\left[\frac{2k^2}{p}\right] - \left[\frac{k^2}{p}\right]\right) = \sum_{k=1}^{\frac{p-1}{2}} \left(\frac{k^2}{p}\right) = \frac{p^2 - 1}{24}.$$

Vậy $$P = \frac{p^2 - 1}{24} - \frac{p - 1}{4} = \frac{(p - 1)(p - 5)}{24}$$.

---

**Ví dụ 9.** Có bao nhiêu số khác nhau trong dãy số phần nguyên dưới đây:

$$\left[\frac{1^2}{2014}\right], \left[\frac{2^2}{2014}\right], \dots, \left[\frac{2014^2}{2014}\right].$$

*Lời giải.* Đầu tiên ta có $$\left[\frac{1007^2}{2014}\right] = 503$$. Gọi $$x < 503$$ là số tự nhiên sao cho tồn tại số $$i < 1007$$ lớn nhất để $$\left[\frac{i^2}{2014}\right] = x$$. Do

$$\frac{(i + 1)^2}{2014} - \frac{i^2}{2014} = \frac{2i + 1}{2014} < 1$$

nên $$\left[\frac{(i + 1)^2}{2014}\right] = x + 1$$. Từ đây suy ra dãy

$$\left[\frac{1^2}{2014}\right], \left[\frac{2^2}{2014}\right], \dots, \left[\frac{1007^2}{2014}\right]$$

gồm $$504$$ số tự nhiên khác nhau từ $$0$$ đến $$503$$. Khi $$i > 1007$$, các số hạng $$\left[\frac{i^2}{2014}\right]$$ tăng thực sự nên dãy

$$\left[\frac{1008^2}{2014}\right], \left[\frac{1009^2}{2014}\right], \dots, \left[\frac{2014^2}{2014}\right]$$

có đúng $$1007$$ số tự nhiên khác nhau. Vậy có tất cả là $$504 + 1007 = 1511$$ số tự nhiên khác nhau trong dãy số ban đầu.

---

**Ví dụ 10.** Tìm các số nguyên dương $$x, y$$ thỏa mãn

$$x = y[\sqrt{x}].$$

*Lời giải.* Ta có $$[\sqrt{x}] \geqslant 1$$ và $$[\sqrt{x}] \leqslant \sqrt{x} < [\sqrt{x}] + 1$$, nên

$$([\sqrt{x}])^2 \leqslant x < ([\sqrt{x}] + 1)^2.$$

Do đó

$$([\sqrt{x}])^2 \leqslant y[\sqrt{x}] < ([\sqrt{x}] + 1)^2,$$

hay

$$[\sqrt{x}] \leqslant y < [\sqrt{x}] + 2 + \frac{1}{[\sqrt{x}]} < [\sqrt{x}] + 3.$$

Nên ta có các trường hợp sau:
- $$y = [\sqrt{x}]$$, khi đó $$x = [\sqrt{x}]^2$$. Từ đây suy ra $$\begin{cases} x = k^2 \\ y = k \end{cases}, \; k \in \mathbb{N}^*$$.
- $$y = [\sqrt{x}] + 1$$, khi đó $$x = [\sqrt{x}]^2 + [\sqrt{x}]$$. Từ đây ta có $$\begin{cases} x = k^2 + k \\ y = k + 1 \end{cases}, \; k \in \mathbb{N}^*$$.
- $$y = [\sqrt{x}] + 2$$, ta có $$x = [\sqrt{x}]^2 + 2[\sqrt{x}]$$. Từ đây ta có $$\begin{cases} x = k^2 + 2k \\ y = k + 2 \end{cases}, \; k \in \mathbb{N}^*$$.

Từ đó dẫn đến kết luận của bài toán.

---

**Ví dụ 11.** *(APMO 2001)* Tìm số nguyên dương $$N$$ lớn nhất, sao cho trong tập hợp $$\{1, 2, \dots, N\}$$ số các số chia hết cho $$3$$ bằng số các số chia hết cho $$5$$ hoặc chia hết cho $$7$$.

*Lời giải.* Theo đề bài ta có

$$\left[\frac{N}{3}\right] = \left[\frac{N}{5}\right] + \left[\frac{N}{7}\right] - \left[\frac{N}{35}\right].$$

Đặt $$N = 35k + r$$ với $$0 \leqslant r < 35$$ và ta chỉ xét $$k \geqslant 1$$. Ta có

$$\left[\frac{35k + r}{3}\right] = \left[\frac{35k + r}{5}\right] + \left[\frac{35k + r}{7}\right] - \left[\frac{35k + r}{35}\right]$$

$$= 7k + \left[\frac{r}{5}\right] + 5k + \left[\frac{r}{7}\right] - k - \left[\frac{r}{35}\right] = 11k + \left[\frac{r}{5}\right] + \left[\frac{r}{7}\right].$$

Mặt khác, ta có $$\left[\frac{N}{3}\right] \geqslant \frac{N - 2}{3}$$, nên suy ra

$$\frac{35k + r - 2}{3} \leqslant 11k + \left[\frac{r}{5}\right] + \left[\frac{r}{7}\right] \leqslant 11k + \frac{r}{5} + \frac{r}{7},$$

hay $$2k \leqslant \frac{r}{35} + 1 < 3$$ nên $$k \leqslant 1 \Rightarrow N \leqslant 69$$. Bằng cách xét với $$N = 69, 68, 67, 66, 65$$ ta thấy chỉ có $$N = 65$$ thỏa. Vậy $$N = 65$$ là số cần tìm.

---

**Ví dụ 12.** Tìm số nguyên tố $$p$$ nhỏ nhất sao cho

$$\left[(3 + \sqrt{p})^{2n}\right] + 1$$

chia hết cho $$2^{n+1}$$ với mọi số tự nhiên $$n$$.

*Lời giải.*
- Với $$p = 2$$ ta có $$\left[(3 + \sqrt{2})^4\right] + 1 = 378 \not\vdots 2^3$$.
- Với $$p = 3$$ ta có $$\left[(3 + \sqrt{3})^2\right] + 1 = 23 \not\vdots 2^2$$.
- Với $$p = 5$$. Đặt $$x_1 = (3 + \sqrt{5})^2, x_2 = (3 - \sqrt{5})^2$$ và $$a_n = x_1^n + x_2^n$$ với $$n \in \mathbb{N}^*$$.

Ta có $$x_1 + x_2 = 28$$ và $$x_1 x_2 = 16$$ nên ta có hệ thức truy hồi

$$a_{n+2} = 28a_{n+1} - 16a_n, \quad n = 1, 2, \dots$$

Vì $$0 < x_2 < 1$$ nên $$0 < x_2^n < 1$$, do đó $$a_n - 1 < x_1^n < a_n$$, hay

$$\left[x_1^n\right] = a_n - 1 \Leftrightarrow \left[x_1^n\right] + 1 = a_n.$$

Bằng quy nạp ta chứng minh được $$2^{n+1} \mid a_n$$ với mọi số nguyên dương $$n$$ (và kiểm tra trực tiếp với $$n = 0$$ cho giá trị $$2 \mid 2$$). Vậy số nguyên tố nhỏ nhất cần tìm là $$p = 5$$.

---

**Ví dụ 13.** Cho dãy số $$(u_n) : u_n = \left[n\sqrt{2}\right]$$. Chứng minh rằng, dãy số đã cho chứa vô hạn số là số chính phương.

*Lời giải.* Ta có

$$\left(\sqrt{2} + 1\right)^{2m+1} = \sum_{i=0}^{2m+1} C_{2m+1}^i (\sqrt{2})^i = \sum_{i=0}^{m} C_{2m+1}^{2i} 2^i + \sum_{i=0}^{m} C_{2m+1}^{2i+1} 2^i \sqrt{2} = x_{2m+1} + y_{2m+1}\sqrt{2},$$

$$\left(\sqrt{2} - 1\right)^{2m+1} = \sum_{i=0}^{m} C_{2m+1}^{2i+1} 2^i \sqrt{2} - \sum_{i=0}^{m} C_{2m+1}^{2i} 2^i = y_{2m+1}\sqrt{2} - x_{2m+1}.$$

Trong đó

$$x_{2m+1} = \sum_{i=0}^{m} C_{2m+1}^{2i} 2^i, \quad y_{2m+1} = \sum_{i=0}^{m} C_{2m+1}^{2i+1} 2^i$$

với $$m = 0, 1, 2, \dots$$ Ta có $$x_{2m+1}, y_{2m+1}$$ là những số nguyên dương.

Từ cách xác định $$x_{2m+1}, y_{2m+1}$$, ta có

$$1 = \left(\sqrt{2} + 1\right)^{2m+1}\left(\sqrt{2} - 1\right)^{2m+1} = \left(\sqrt{2}y_{2m+1} + x_{2m+1}\right)\left(\sqrt{2}y_{2m+1} - x_{2m+1}\right) = 2y_{2m+1}^2 - x_{2m+1}^2.$$

Suy ra $$1 + x_{2m+1}^2 = 2y_{2m+1}^2$$. Do đó

$$x_{2m+1}^4 + x_{2m+1}^2 = 2\left(x_{2m+1} y_{2m+1}\right)^2.$$

Mà

$$x_{2m+1}^4 < x_{2m+1}^4 + x_{2m+1}^2 < \left(x_{2m+1}^2 + 1\right)^2 \Rightarrow x_{2m+1}^2 < \sqrt{x_{2m+1}^4 + x_{2m+1}^2} < x_{2m+1}^2 + 1.$$

Suy ra

$$\left[\sqrt{x_{2m+1}^4 + x_{2m+1}^2}\right] = x_{2m+1}^2 \Rightarrow \left[x_{2m+1} y_{2m+1} \sqrt{2}\right] = x_{2m+1}^2.$$

Đặt $$b_m = x_{2m+1} y_{2m+1}$$, ta có $$(b_m)$$ là dãy các số dương và là dãy tăng thực sự nên $$\{b_m\}$$ nhận vô số giá trị nguyên dương và $$u_{b_m} = x_{2m+1}^2 \Rightarrow u_{b_m}$$ là số chính phương, điều phải chứng minh.

---

**Ví dụ 14 (Định lí Beatty về phân hoạch tập số nguyên dương).** Cho $$\alpha, \beta$$ là các số vô tỷ dương sao cho $$\frac{1}{\alpha} + \frac{1}{\beta} = 1$$. Khi đó hai tập (hai dãy) vô hạn

$$A = \{\lfloor \alpha \rfloor, \lfloor 2\alpha \rfloor, \lfloor 3\alpha \rfloor, \dots\} \quad \text{và} \quad B = \{\lfloor \beta \rfloor, \lfloor 2\beta \rfloor, \lfloor 3\beta \rfloor, \dots\}$$

lập thành một phân hoạch của tập các số nguyên dương $$\mathbb{N}^*$$. Tức là

$$A \cap B = \emptyset \quad \text{và} \quad A \cup B = \mathbb{N}^*.$$

*Lời giải.* Trước tiên ta chứng minh sự tách rời $$A \cap B = \emptyset$$. Thật vậy, giả sử $$\exists i, j$$ sao cho $$\lfloor i\alpha \rfloor = \lfloor j\beta \rfloor = k$$. Khi đó, bởi vì $$i\alpha$$ và $$j\beta$$ đều là các số vô tỷ nên $$k < i\alpha < k + 1$$ và $$k < j\beta < k + 1$$, hay

$$\frac{i}{k + 1} < \frac{1}{\alpha} < \frac{i}{k} \quad \text{và} \quad \frac{j}{k + 1} < \frac{1}{\beta} < \frac{j}{k}.$$

Cộng các bất đẳng thức này lại theo vế, ta được

$$\frac{i + j}{k + 1} < \frac{1}{\alpha} + \frac{1}{\beta} = 1 < \frac{i + j}{k} \Rightarrow k < i + j < k + 1 \Rightarrow \text{vô lý!}$$

Vậy ta có $$A \cap B = \emptyset$$.

Tiếp theo, ta sẽ chứng minh số tự nhiên dương $$n$$ bất kỳ sẽ phải có mặt hoặc trong $$A$$ hoặc trong $$B$$. Thật vậy, cũng bằng phương pháp phản chứng, ta giả sử $$n$$ không xuất hiện trong cả hai dãy trên, khi đó $$\exists i, j$$ sao cho

$$\begin{cases} i\alpha < n \\ (i + 1)\alpha > n + 1 \end{cases} \quad \text{và} \quad \begin{cases} j\beta < n \\ (j + 1)\beta > n + 1 \end{cases}$$

hay là

$$\frac{i}{n} < \frac{1}{\alpha} < \frac{i + 1}{n + 1} \quad \text{và} \quad \frac{j}{n} < \frac{1}{\beta} < \frac{j + 1}{n + 1}.$$

Cộng các bất đẳng thức này lại theo vế, ta được

$$\frac{i + j}{n} < \frac{1}{\alpha} + \frac{1}{\beta} = 1 < \frac{i + j + 2}{n + 1} \Rightarrow i + j < n < i + j + 1 \Rightarrow \text{vô lý!}$$

Như vậy ta có $$A \cup B = \mathbb{N}^*$$.

## 3. Bài tập

**Bài tập 1.** Tìm số hạng phân biệt của dãy số hữu hạn $$\left\lfloor \frac{k^2}{1998} \right\rfloor$$, với $$k = 1, 2, \dots, 1997$$.

*(1998 Balkan Mathematical Olympiad)*

**Bài tập 2.** Xác định số các số thực $$a$$ thoả phương trình

$$\left\lfloor \frac{a}{2} \right\rfloor + \left\lfloor \frac{a}{3} \right\rfloor + \left\lfloor \frac{a}{5} \right\rfloor = a.$$

*(1998 Canadian Mathematical Olympiad)*

**Bài tập 3.** Cho $$\lambda$$ là nghiệm dương của phương trình $$t^2 - 1998t - 1 = 0$$. Dãy số $$x_0, x_1, \dots$$ được xác định bởi

$$x_0 = 1, \quad x_{n+1} = \lfloor \lambda x_n \rfloor, \; n \geqslant 0.$$

Tìm số dư của phép chia $$x_{1998}$$ cho $$1998$$.

**Bài tập 4.** Cho dãy số nguyên dương $$(u_n)$$ thỏa

$$\begin{cases} u_0 = 1, u_1 = 3 \\ u_{n+2} = 1 + \left[\frac{u_{n+1}^2}{u_n}\right], \; n \geqslant 0 \end{cases}$$

Chứng minh rằng $$u_{n+2}u_n - u_{n+1}^2 = 2^n$$ với mọi số tự nhiên $$n$$.

**Bài tập 5.** Cho $$n$$ là số nguyên dương. Tìm công thức của tổng

$$\left\lfloor \frac{n + 1}{2} \right\rfloor + \left\lfloor \frac{n + 2}{2^2} \right\rfloor + \dots + \left\lfloor \frac{n + 2^k}{2^{k+1}} \right\rfloor + \dots$$

**Bài tập 6.** Tính tổng

$$\sum_{0 \leqslant i < j \leqslant n} \left\lfloor \frac{x + i}{j} \right\rfloor,$$

với $$x$$ là số thực.

**Bài tập 7.** So sánh giá trị của các tổng sau

$$\sum_{k=0}^{2000} \left\lfloor \frac{3^k + 2000}{3^{k+1}} \right\rfloor \quad \text{và} \quad \sum_{k=0}^{2000} \left\lfloor \frac{3^k - 2000}{3^{k+1}} \right\rfloor.$$

**Bài tập 8.**
- a) Chứng minh rằng có vô số các số hữu tỉ dương $$x$$ thoả $$\{x^2\} + \{x\} = 0{,}99$$.
- b) Chứng minh rằng không tồn tại số hữu tỉ dương $$x$$ thoả $$\{x^2\} + \{x\} = 1$$.

*(2004 Romanian Mathematical Olympiad)*

**Bài tập 9.** Cho các số hữu tỉ $$\alpha_1, \alpha_2, \dots, \alpha_n$$ thoả

$$\sum_{i=1}^{n} \{k\alpha_i\} < \frac{n}{2}$$

với bất kì số nguyên dương $$k$$.
- a) Chứng minh rằng có ít nhất một số trong các số $$\alpha_1, \alpha_2, \dots, \alpha_n$$ là số nguyên.
- b) Có tồn tại hay không $$\alpha_1, \alpha_2, \dots, \alpha_n$$ thoả $$\sum_{i=1}^{n} \{k\alpha_i\} \leqslant \frac{n}{2}$$ sao cho các $$\alpha_i$$ không là số nguyên.

**Bài tập 10.** Chứng minh rằng

$$\sum_{k=1}^{n} \left\lfloor \frac{n^2}{k^2} \right\rfloor = \sum_{k=1}^{n^2} \left\lfloor \frac{n}{\sqrt{k}} \right\rfloor,$$

với mọi số nguyên $$n \geqslant 1$$.

**Bài tập 11.** Cho $$\theta$$ là số vô tỉ dương. Khi đó với mỗi số nguyên dương $$m$$ ta có

$$\sum_{k=1}^{m} \lfloor k\theta \rfloor + \sum_{k=1}^{\lfloor m\theta \rfloor} \left\lfloor \frac{k}{\theta} \right\rfloor = m \lfloor m\theta \rfloor.$$

**Bài tập 12.** Cho $$p$$ và $$q$$ là các số nguyên dương nguyên tố cùng nhau và $$m$$ là số thực thoả $$1 \leqslant m < p$$.
1. Nếu $$s = \left\lfloor \frac{mq}{p} \right\rfloor$$ thì $$\sum_{k=1}^{\lfloor m \rfloor} \left\lfloor \frac{kq}{p} \right\rfloor + \sum_{k=1}^{s} \left\lfloor \frac{kp}{q} \right\rfloor = \lfloor m \rfloor s$$.
2. Nếu $$p$$ và $$q$$ là các số lẻ thì $$\sum_{k=1}^{\frac{p-1}{2}} \left\lfloor \frac{kq}{p} \right\rfloor + \sum_{k=1}^{\frac{q-1}{2}} \left\lfloor \frac{kp}{q} \right\rfloor = \frac{(p - 1)(q - 1)}{4}$$.

**Bài tập 13.** Cho $$p$$ là số nguyên tố lẻ, $$q$$ là số nguyên không chia hết cho $$p$$. Chứng minh rằng

$$\sum_{k=1}^{p-1} \left\lfloor (-1)^k \cdot k^2 \frac{q}{p} \right\rfloor = \frac{(p - 1)(q - 1)}{2}.$$

**Bài tập 14.** Cho $$p$$ là số nguyên tố lẻ. Chứng minh rằng

$$\sum_{k=1}^{p-1} \frac{k^p - k}{p} \equiv \frac{p + 1}{2} \pmod{p}.$$

**Bài tập 15.** Chứng minh rằng với mọi số nguyên dương $$n$$ thì $$\left[\left(\sqrt{2} + \sqrt{3}\right)^{2n}\right]$$ không chia hết cho $$5$$.

**Bài tập 16.** Chứng minh rằng phương trình

$$\lfloor n\sqrt{2} \rfloor + 2n = \lfloor m\sqrt{2} \rfloor$$

không có nghiệm nguyên dương $$m, n$$.

**Bài tập 17.** Chứng minh rằng dãy số $$(a_n) : a_n = [n\sqrt{2}]$$ chứa vô hạn số hạng là lũy thừa nguyên của $$3$$.

**Bài tập 18.** Tập $$S \subseteq \mathbb{Z}^+$$ thỏa mãn $$\forall a \in S$$ thì $$4a \in S$$ và $$\left[\sqrt{a}\right] \in S$$. Chứng minh $$S = \mathbb{Z}^+$$ (biết $$S \neq \emptyset$$).

**Bài tập 19.** *(APMO 2009)* Cho $$2k$$ số thực $$a_1, a_2, \dots, a_k, b_1, b_2, \dots, b_k$$. Xác định dãy số $$(X_n)$$ như sau

$$X_n = \sum_{i=1}^{k} [a_i n + b_i], \quad n = 1, 2, \dots$$

Chứng minh rằng nếu $$(X_n)$$ là một cấp số cộng thì $$\sum_{i=1}^{k} a_i$$ là số nguyên.

## Tài liệu

[1] Hà Huy Khoái, *Các chuyên đề bồi dưỡng số học*, NXB Giáo dục, năm 2006.

[2] Titu Andreescu and Dorin Andrica, 2009. *Number Theory: Structures, Examples, and Problems* (179–188).

[3] Các website: `ArtofProblemSolving.com`, `diendantoanhoc.net`
