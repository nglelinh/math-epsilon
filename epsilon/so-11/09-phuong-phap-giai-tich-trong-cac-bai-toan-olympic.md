---
layout: epsilon_article
issue_slug: "so-11"
slug: "09-phuong-phap-giai-tich-trong-cac-bai-toan-olympic"
section: "Giải tích"
title: "Phương pháp giải tích trong các bài toán Olympic"
author: "Kiều Đình Minh"
pages: "79–92"
year: 2016
lang: vi
permalink: /epsilon/so-11/phuong-phap-giai-tich-trong-cac-bai-toan-olympic/
---

*Kiều Đình Minh (Trường THPT chuyên Hùng Vương, Phú Thọ)*

*Giới thiệu: Giải tích là một ngành toán học rộng lớn và có nhiều ứng dụng mạnh mẽ. Trong chương trình trung học phổ thông chúng ta mới chỉ làm quen với phần mở đầu của giải tích thực. Tuy nhiên việc vận dụng một số kiến thức ít ỏi đó vào giải các bài toán thi Olympic cũng thật thú vị và hiệu quả. Trong bài viết này chúng tôi chủ yếu tập trung khai thác định nghĩa của giới hạn dãy, giới hạn hàm trong việc giải quyết các bài toán về dãy số và số học. Các bài toán ứng dụng đạo hàm đã quá quen thuộc, các bài toán về phương trình hàm, đa thức, bất đẳng thức cũng đã được nêu nhiều trong các tài liệu mà vì thế không được nhắc lại ở đây.*

## 1. Các bài toán đại số

**Ví dụ 1.** Cho dãy số $$(a_n), (b_n)$$ xác định bởi

$$a_n = \ln(2n^2 + 1) - \ln(n^2 + n + 1), \quad n = 1, 2, \dots$$

$$b_n = \ln(2n^2 + 1) + \ln(n^2 + n + 1), \quad n = 1, 2, \dots$$

a) Chứng minh rằng chỉ có hữu hạn số $$n$$ sao cho $$\{a_n\} < \frac{1}{2}$$.
b) Chứng minh rằng tồn tại vô hạn số $$n$$ sao cho $$\{b_n\} < \frac{1}{2016}$$.

*Lời giải.* a) Dễ thấy $$1 \leqslant \frac{2n^2 + 1}{n^2 + n + 1} < 2$$, $$\forall n = 1, 2, \dots$$ Từ đó suy ra $$0 \leqslant a_n < \ln 2 < 1$$ và $$[a_n] = 0$$. Với kết quả này, ta có $$\{a_n\} = a_n$$ và

$$\lim \{a_n\} = \lim a_n = \lim \ln \frac{2n^2 + 1}{n^2 + n + 1} = \ln 2.$$

Do đó tồn tại $$n_0 \in \mathbb{N}^*$$ để $$\{a_n\} > \ln 2 - \frac{1}{1992}$$, $$\forall n \geqslant n_0$$. Bây giờ nếu có vô hạn số $$n$$ để $$\{a_n\} < \frac{1}{2}$$, ta chọn $$n_1 > n_0$$ là một trong các số đó. Khi đó, theo các lý luận ở trên, ta có

$$\frac{1}{2} > \{a_{n_1}\} > \ln 2 - \frac{1}{1992} \Rightarrow \frac{1}{1992} > \ln 2 - \frac{1}{2}.$$

Mâu thuẫn này cho ta kết quả cần chứng minh.

b) Dễ thấy $$(b_n)$$ tăng và $$\lim b_n = +\infty$$. Ngoài ra ta cũng có

$$\lim (b_n - b_{n-1}) = \lim \ln \frac{(2n^2 + 1)(n^2 + n + 1)}{(2n^2 - 4n + 3)(n^2 - n + 1)} = 0.$$

Trở lại bài toán, giả sử tồn tại hữu hạn $$n$$ để $$\{b_n\} < \frac{1}{2016}$$. Khi đó, ta thấy tồn tại $$n_0 \in \mathbb{N}^*$$ để $$\{b_n\} \geqslant \frac{1}{2016}$$, với mọi $$n \geqslant n_0$$.

Do $$\lim (b_n - b_{n-1}) = 0$$ nên tồn tại $$n_1 \in \mathbb{N}^*$$ đủ lớn để $$b_n - b_{n-1} < \frac{1}{2016}$$, với mọi $$n \geqslant n_1$$. Vì $$(b_n)$$ tăng và dần về vô hạn nên ta thấy tồn tại vô số các số $$n > \max\{n_0, n_1\}$$ để $$[b_n] - [b_{n-1}] = 1$$.

Xét các số $$n$$ như thế, từ bất đẳng thức ở trên, ta suy ra

$$[b_n] - [b_{n-1}] + \{b_n\} - \{b_{n-1}\} < \frac{1}{2016},$$

hay $$\{b_{n-1}\} > \{b_n\} + \frac{2015}{2016}$$. Do $$\{b_n\} \geqslant \frac{1}{2016}$$, nên $$\{b_{n-1}\} > 1$$. Mâu thuẫn nhận được cho ta điều phải chứng minh.

*Nhận xét.* Bài toán trên thể hiện sự vận dụng sâu sắc định nghĩa của giới hạn dãy. Mấu chốt của ý b) là phát hiện ra giới hạn dạng $$\lim_{n \to +\infty} (\alpha b_n - b_{n-1})$$, giới hạn này còn gặp nhiều trong các bài toán khác.

**Ví dụ 2.** Giả sử $$0 < \alpha \leqslant 2$$ và $$a_1, a_2, \dots$$ là dãy các số thực dương thỏa mãn

$$a_n^\alpha \geqslant a_{n-1} + a_{n-2} + \dots + a_1, \quad \forall n \geqslant 2.$$

Chứng minh rằng có một số thực $$c$$ sao cho $$a_n \geqslant nc$$, $$\forall n \geqslant 1$$.

*Lời giải.* Ta có $$a_n \geqslant a_1^{1/\alpha}$$, $$\forall n \geqslant 2$$. Do đó $$a_n^\alpha \geqslant (n - 2)a_1^{1/\alpha} + a_1$$, $$\forall n \geqslant 2$$. Vậy $$a_n \to +\infty$$. Do đó, tồn tại $$n_0$$ sao cho $$a_n \geqslant 1$$, $$\forall n > n_0$$.

Lấy $$c = \min\left\{\frac{1}{4}, a_1, \frac{a_2}{2}, \dots, \frac{a_{n_0}}{n_0}\right\}$$. Xét bất đẳng thức

$$a_n \geqslant cn, \quad \forall n \geqslant 1. \qquad (1)$$

Rõ ràng $$(1)$$ đúng với mọi $$n \leqslant n_0$$. Xét $$n > n_0$$: Giả sử $$(1)$$ đúng với mọi $$k \leqslant n$$. Ta chứng minh $$(1)$$ cũng đúng cho $$k = n + 1$$. Thật vậy do $$\frac{n}{2(n + 1)} \geqslant \frac{1}{4} \geqslant c$$, cho nên

$$a_{n+1}^2 \geqslant a_{n+1}^\alpha \geqslant a_n + \dots + a_1 \geqslant \frac{n(n + 1)}{2} c \geqslant (n + 1)^2 c^2.$$

Suy ra $$a_{n+1} \geqslant (n + 1)c$$.

**Ví dụ 3.** Cho $$a_0 < a_1 < a_2 < \dots$$ là một dãy vô hạn số nguyên dương. Chứng minh rằng tồn tại duy nhất $$n \geqslant 1$$ sao cho

$$a_n < \frac{a_0 + a_1 + a_2 + \dots + a_n}{n} \leqslant a_{n+1}.$$

Nếu bỏ giả thiết nguyên dương thì kết quả còn đúng nữa không?

*Lời giải.* Xét dãy $$x_n = n a_n - \sum_{i=0}^n a_i$$. Ta có

$$
\begin{aligned}
x_0 &= x_1 = -a_0, \\
x_{n+1} - x_n &= n(a_{n+1} - a_n) > 0, \\
x_n &= -a_0 + \sum_{i=1}^n (a_n - a_i) \geqslant -a_0 + \sum_{i=1}^n (n - i) = \frac{n(n - 1)}{2} - a_0 \to +\infty.
\end{aligned}
$$

Do đó tồn tại duy nhất $$n$$ thỏa mãn $$x_n < 0 \leqslant x_{n+1}$$, suy ra điều phải chứng minh. Nếu bỏ giả thiết nguyên dương thì kết quả không còn đúng nữa, chẳng hạn $$a_n = 2 - \frac{1}{2^n}$$.

*Nhận xét.* Ta chú ý rằng dãy số là một hàm số đặc biệt. Trong bài toán trên ta đã sử dụng định lý giá trị trung gian để khẳng định điều cần chứng minh.

**Ví dụ 4.** Cho $$a \in \mathbb{R}, \lvert a \rvert < 1$$. Tìm tất cả các dãy số thực $$(x_n), n = 1, 2, \dots$$ thỏa mãn các điều kiện sau:

a) $$\lvert x_n \rvert < 1$$.
b) $$x_n = \frac{x_{n+1}^2 + a^2}{2}$$.

*Lời giải.* Vì $$\lvert x_{n+1} \rvert < 1$$ nên theo b) ta có $$\lvert x_n \rvert \leqslant \frac{a^2 + 1}{2}$$. Đặt $$\beta = \frac{a^2 + 1}{2}$$. Do $$\lvert a \rvert < 1$$ nên $$\beta < 1$$, suy ra $$\lvert x_n \rvert \leqslant \beta$$. Mặt khác với mọi $$n \geqslant 1$$, ta có

$$
\begin{aligned}
\lvert x_{n+1} - x_n \rvert &= \left\lvert \frac{x_{n+2}^2 + a^2}{2} - \frac{x_{n+1}^2 + a^2}{2} \right\rvert = \lvert x_{n+2} - x_{n+1} \rvert \left\lvert \frac{x_{n+2} + x_{n+1}}{2} \right\rvert \\
&\leqslant \lvert x_{n+2} - x_{n+1} \rvert \left(\frac{\lvert x_{n+2} \rvert}{2} + \frac{\lvert x_{n+1} \rvert}{2}\right) \\
&\leqslant \beta \lvert x_{n+2} - x_{n+1} \rvert.
\end{aligned}
$$

Bằng quy nạp theo $$k$$, ta có với mọi $$k \in \mathbb{N}$$ thì

$$\lvert x_{n+1} - x_n \rvert \leqslant \beta^k \lvert x_{n+k+1} - x_{n+k} \rvert \leqslant \beta^k (\lvert x_{n+k+1} \rvert + \lvert x_{n+k} \rvert) \leqslant \beta^k \cdot 2\beta = 2\beta^{k+1}.$$

Vì $$0 < \beta < 1$$ nên cho $$k \to +\infty$$ thì $$2\beta^{k+1} \to 0$$. Vậy ta có $$\lvert x_{n+1} - x_n \rvert = 0$$ suy ra $$x_{n+1} = x_n$$. Thay vào điều kiện b) ta có

$$x_n = \frac{x_n^2 + a^2}{2}, \quad \forall n \geqslant 1 \iff x_n^2 - 2x_n + a^2 = 0.$$

Do $$\lvert x_n \rvert < 1$$, nên $$x_n = 1 - \sqrt{1 - a^2}$$.

*Nhận xét.* Bài toán tinh tế ở chỗ khi cho $$k \to +\infty$$ thì với mỗi $$n$$ cố định ta khẳng định được $$\lvert x_{n+1} - x_n \rvert = 0$$ suy ra $$x_{n+1} = x_n$$, $$\forall n \geqslant 1$$.

**Ví dụ 5.** Xét dãy số thực vô hạn $$x_1, x_2, \dots, x_n, \dots$$ thỏa mãn điều kiện

$$\lvert x_{m+n} - x_m - x_n \rvert < \frac{1}{m + n}, \quad \forall m, n \in \mathbb{N}^*.$$

Chứng minh rằng dãy này là một cấp số cộng.

*Lời giải.* Theo giả thiết ta có

$$
\begin{aligned}
\lvert (x_{n+1} - x_n) - (x_{k+1} - x_k) \rvert &= \lvert (x_{n+k+1} - x_n - x_{k+1}) - (x_{n+k+1} - x_{n+1} - x_k) \rvert \\
&\leqslant \lvert x_{n+k+1} - x_n - x_{k+1} \rvert + \lvert x_{n+k+1} - x_{n+1} - x_k \rvert \\
&< \frac{2}{n + k + 1}, \quad \forall k, n \in \mathbb{N}^*.
\end{aligned}
$$

Suy ra

$$
\begin{aligned}
\lvert (x_{n+1} - x_n) - (x_{k+1} - x_k) \rvert &\leqslant \lvert (x_{n+1} - x_n) - (x_{m+1} - x_m) \rvert + \lvert (x_{m+1} - x_m) - (x_{k+1} - x_k) \rvert \\
&< \frac{2}{m + n + 1} + \frac{2}{m + k + 1} < \frac{4}{m}, \quad \forall m \in \mathbb{N}^*.
\end{aligned}
$$

Do $$\lim_{m \to +\infty} \frac{4}{m} = 0$$ nên

$$\lvert (x_{n+1} - x_n) - (x_{k+1} - x_k) \rvert = 0, \quad \forall k, n \in \mathbb{N}^*,$$

suy ra

$$x_{n+1} - x_n = x_{k+1} - x_k, \quad \forall k, n \in \mathbb{N}^*.$$

Vậy $$x_1, x_2, \dots, x_n, \dots$$ là một cấp số cộng.

*Nhận xét.* Từ bất đẳng thức

$$\lvert (x_{n+1} - x_n) - (x_{k+1} - x_k) \rvert \leqslant \lvert (x_{n+1} - x_n) - (x_{m+1} - x_m) \rvert + \lvert (x_{m+1} - x_m) - (x_{k+1} - x_k) \rvert < \frac{2}{m + n + 1} + \frac{2}{m + k + 1} < \frac{4}{m}, \quad \forall m \in \mathbb{N}^*.$$

Cố định $$k$$ rồi cho $$n \to +\infty$$ ta được dãy số $$(x_{n+1} - x_n)$$ có giới hạn là $$x_{k+1} - x_k$$. Nhưng $$k$$ là số bất kỳ, mà giới hạn của dãy số nếu tồn tại thì duy nhất nên hiệu $$x_{k+1} - x_k$$ không phụ thuộc vào $$k$$. Nói cách khác dãy đã cho là một cấp số cộng.

**Ví dụ 6.** Chứng minh rằng không tồn tại dãy vô hạn các số thực $$(x_n), n = 1, 2, \dots$$ thỏa mãn đồng thời các điều kiện sau:

a) $$\lvert x_n \rvert \leqslant 0{,}666$$.
b) $$\lvert x_n - x_m \rvert \geqslant \frac{1}{n(n + 1)} + \frac{1}{m(m + 1)}$$, $$\forall m, n \in \mathbb{N}^*, m \neq n$$.

*Lời giải.* Giả sử tồn tại dãy $$(x_n)$$ thỏa mãn đề bài. Với mọi $$n \in \mathbb{N}^*$$ ta sắp xếp $$x_1, x_2, \dots, x_n$$ thành dãy không giảm $$x_{i_1} \leqslant x_{i_2} \leqslant \dots \leqslant x_{i_n}$$ ở đó $$(i_1, i_2, \dots, i_n)$$ là một hoán vị của $$(1, 2, \dots, n)$$. Đặt $$A = 0{,}666$$, ta có

$$
\begin{aligned}
2A \geqslant x_{i_n} - x_{i_1} &= (x_{i_n} - x_{i_{n-1}}) + (x_{i_{n-1}} - x_{i_{n-2}}) + \dots + (x_{i_2} - x_{i_1}) \\
&\geqslant \left[\frac{1}{i_n(i_n + 1)} + \frac{1}{i_{n-1}(i_{n-1} + 1)}\right] + \dots + \left[\frac{1}{i_2(i_2 + 1)} + \frac{1}{i_1(i_1 + 1)}\right] \\
&= 2 \sum_{i=1}^n \frac{1}{i(i + 1)} - \frac{1}{i_n(i_n + 1)} - \frac{1}{i_1(i_1 + 1)} \\
&\geqslant 2 \sum_{i=1}^n \frac{1}{i(i + 1)} - \frac{1}{2} - \frac{1}{6} \\
&= 2\left(1 - \frac{1}{n + 1}\right) - \frac{2}{3} = \frac{4}{3} - \frac{2}{n + 1}.
\end{aligned}
$$

Cho $$n \to +\infty$$ thì $$\frac{4}{3} - \frac{2}{n + 1} \to \frac{4}{3}$$ mà $$\frac{4}{3} > 1{,}332 = 2A$$. Điều mâu thuẫn này chứng tỏ không tồn tại dãy vô hạn số thực $$(x_n)$$ thỏa mãn các điều kiện của đề bài.

**Ví dụ 7.** Cho dãy số $$(x_n)$$ thỏa mãn $$\lvert x_n - x_m \rvert > \frac{1}{n}$$, $$\forall m, n \in \mathbb{N}^*, n < m$$. Chứng minh rằng dãy $$(x_n)$$ không bị chặn.

*Lời giải.* Ta chứng minh bằng phản chứng. Giả sử tồn tại số dương $$M$$ sao cho $$\lvert x_n \rvert < M$$ với mọi $$n \in \mathbb{N}^*$$. Xét khoảng

$$(*) = \left(-M - \frac{1}{2}; M + \frac{1}{2}\right)$$

chứa tất cả các số hạng của $$x_n$$.

Với mỗi $$x_n$$, ta xét $$\sigma_n = \left(x_n - \frac{1}{2n}; x_n + \frac{1}{2n}\right)$$ là $$\frac{1}{2n}$$-lân cận của $$x_n$$. Các $$\sigma_n$$ đôi một không giao nhau và cùng là tập con của $$(*)$$ nên tổng các độ dài của chúng không lớn hơn $$2M + 1$$ là độ dài của $$(*)$$. Mặt khác tổng các độ dài của chúng là $$1 + \frac{1}{2} + \frac{1}{3} + \dots + \frac{1}{n} + \dots \to +\infty$$. Điều vô lý này chứng tỏ rằng dãy $$(x_n)$$ là không bị chặn.

## 2. Các bài toán số học

Trước hết, ta nhắc lại tính chất quen thuộc và quan trọng sau: *Nếu dãy số nguyên $$(a_n)$$ hội tụ về $$a$$ thì tồn tại $$n_0$$ sao cho với mọi $$n \geqslant n_0$$ thì $$a_n = a$$.*

Thật vậy, hiển nhiên $$a \in \mathbb{Z}$$. Theo giả thiết $$\lim_{n \to +\infty} a_n = a$$, ta suy ra

$$\exists n_0 \colon \lvert a_n - a \rvert < \frac{1}{2}, \quad \forall n > n_0 \Rightarrow \lvert a_n - a \rvert = 0, \quad \forall n > n_0 \Rightarrow a_n = a, \quad \forall n > n_0.$$

**Ví dụ 8.** Cho dãy số nguyên $$(a_n), n = 0, 1, 2, \dots$$ thỏa mãn

$$0 \leqslant a_n + 7a_{n+1} + 10a_{n+2} \leqslant 9.$$

Chứng minh rằng tồn tại số tự nhiên $$n_0$$ sao cho với mọi $$n \geqslant n_0$$ thì $$a_n = 0$$.

*Lời giải.* Đặt $$x_k = \min\{a_k, a_{k+1}, \dots\}$$, $$y_k = \max\{a_k, a_{k+1}, \dots\}$$ thì $$(x_k)$$ là dãy tăng, $$(y_k)$$ là dãy giảm và $$x_k \leqslant y_k$$, $$\forall k$$. Dãy $$(a_n)$$ bị chặn nên hai dãy $$(x_k), (y_k)$$ cũng bị chặn. Do đó cả hai dãy này đều hội tụ.

Giả sử $$\lim x_n = x, \lim y_n = y$$. Do $$x_k, y_k \in \mathbb{Z}$$ nên tồn tại $$n_0$$ sao cho với mọi $$n \geqslant n_0$$ thì $$x_n = x, y_n = y$$. Tồn tại $$n \geqslant n_0$$ sao cho

$$a_{n+2} = y, \; a_n, a_{n+1} \geqslant x \Rightarrow 8x + 10y \leqslant 9. \qquad (2)$$

Tương tự, tồn tại $$m \geqslant n_0$$ sao cho

$$a_{m+2} = x, \; a_m, a_{m+1} \leqslant y \Rightarrow 10x + 8y \geqslant 0. \qquad (3)$$

Từ $$(2), (3)$$ và $$x, y \in \mathbb{Z}$$ suy ra $$x = y = 0$$. Do đó $$\lim_{n \to +\infty} a_n = 0$$.

**Ví dụ 9.** Cho $$a$$ và $$b$$ là các số nguyên sao cho $$a \cdot 2^n + b$$ là một số chính phương với mọi số nguyên dương $$n$$. Chứng minh rằng $$a = 0$$.

*Lời giải.* Giả sử rằng $$a \neq 0$$. Thế thì $$a > 0$$, vì ngược lại $$a < 0$$ thì với $$n$$ lấy các giá trị lớn số $$a \cdot 2^n + b$$ là âm.

Từ giả thiết, tồn tại một dãy số nguyên dương $$(x_n)_{n \geqslant 1}$$ sao cho $$x_n = \sqrt{a \cdot 2^n + b}$$, $$\forall n$$. Tính toán trực tiếp chỉ ra rằng

$$\lim_{n \to +\infty} (2x_n - x_{n+2}) = 0.$$

Suy ra tồn tại số nguyên dương $$n_0$$ sao cho $$2x_n = x_{n+2}$$, $$\forall n \geqslant n_0$$. Nhưng $$2x_n = x_{n+2}$$ là tương đương với $$b = 0$$. Khi đó $$a$$ và $$2a$$ đều là các số chính phương, điều này là không thể với $$a \neq 0$$. Vậy giả sử của ta là sai, do đó $$a = 0$$.

*Nhận xét.* Đây là bài toán hay và rất khó. Một lần nữa ta thấy mấu chốt là phát hiện ra giới hạn dạng $$\lim_{n \to +\infty} (\alpha b_n - b_{n-1})$$.

**Ví dụ 10.** Cho $$A, B, C$$ là 3 số nguyên sao cho với mọi số nguyên $$n$$, thì $$f(n) = An^2 + Bn + C$$ là bình phương của một số nguyên. Chứng tỏ rằng tồn tại hai số nguyên $$a, b$$ sao cho

$$f(n) = (an + b)^2, \quad \forall n \in \mathbb{Z}.$$

*Lời giải.* Nếu $$A = 0$$, thì $$f(n) = Bn + C$$ chỉ là bình phương của một số nguyên, với mọi $$n \in \mathbb{Z}$$, khi $$B = 0$$ và $$C = c^2$$, $$c \in \mathbb{Z}$$.

Xét $$A \neq 0$$. Khi đó ta phải có $$A > 0$$, vì nếu $$n$$ đủ lớn thì $$f(n)$$ cùng dấu với $$A$$. Với mỗi $$n \in \mathbb{Z}$$, đặt $$An^2 + Bn + C = M_n^2$$, với $$M_n$$ là một số nguyên dương khi $$n$$ đủ lớn. Hiển nhiên

$$\lim_{n \to +\infty} \frac{M_n}{n} = \sqrt{A}.$$

Ta có

$$(M_{n+1} - M_n)(M_{n+1} + M_n) = M_{n+1}^2 - M_n^2 = \left[A(n + 1)^2 + B(n + 1) + C\right] - (An^2 + Bn + C) = 2An + A + B.$$

Suy ra

$$M_{n+1} - M_n = \frac{2An + A + B}{M_{n+1} + M_n} = \frac{2A + \frac{A + B}{n}}{\frac{M_{n+1}}{n} + \frac{M_n}{n}}.$$

Thành thử ta được $$\lim_{n \to +\infty} (M_{n+1} - M_n) = \sqrt{A}$$. Nhưng $$M_{n+1} - M_n$$ chỉ nhận những giá trị nguyên. Suy ra $$\sqrt{A} = a$$ là một số nguyên dương và với $$n$$ đủ lớn ta có

$$M_{n+1} - M_n = a \Rightarrow M_{n+1} = M_n + a \Rightarrow M_{n+1}^2 = M_n^2 + 2aM_n + a^2$$

$$\Rightarrow 2aM_n + a^2 = M_{n+1}^2 - M_n^2 = 2a^2 n + a^2 + B \Rightarrow 2aM_n = 2a^2 n + B.$$

Như vậy $$B$$ chia hết cho $$2a$$, tức $$B = 2ab$$, suy ra $$M_n = an + b$$, hay

$$An^2 + Bn + C = M_n^2 = (an + b)^2.$$

Tuy rằng ta có hệ thức này với $$n$$ đủ lớn, nhưng theo tính chất của các đa thức, ta thấy nó đúng với mọi số nguyên $$n$$.

Tiếp theo, ta đến với thí dụ sau tổng quát hơn thí dụ trên.

**Ví dụ 11.** Cho $$u, v, a, b, c \in \mathbb{N}^*$$ thỏa mãn $$u^2 < v$$ và dãy số $$(x_n)$$ xác định bởi

$$x_n = a u^n + b v^n + c.$$

Chứng minh rằng dãy $$(x_n)$$ có vô số số hạng không là số chính phương.

*Lời giải.* Giả sử phản chứng. Tồn tại $$n_0 \in \mathbb{N}$$ sao cho với mọi $$n \geqslant n_0$$, tồn tại $$a_n \in \mathbb{N}^*$$ thỏa mãn $$a_n^2 = a u^n + b v^n + c$$. Suy ra

$$\frac{a_n^2}{v^n} = a\left(\frac{u}{v}\right)^n + b + \frac{c}{v^n}.$$

Cho $$n \to +\infty$$ thì $$\frac{a_n^2}{v^n} \to b$$ (vì $$u^2 < v \Rightarrow \frac{u}{v} < 1$$), suy ra $$\frac{a_n}{v^{n/2}} \to \sqrt{b}$$. Ta có

$$a_n^2 - b v^n = a u^n + c \iff \left(a_n - \sqrt{b}\, v^{n/2}\right)\left(a_n + \sqrt{b}\, v^{n/2}\right) = a u^n + c$$

$$\Rightarrow \left(a_n - \sqrt{b}\, v^{n/2}\right) \cdot \frac{a_n + \sqrt{b}\, v^{n/2}}{u^n} = a + \frac{c}{u^n}.$$

Vì $$\frac{v}{u^2} > 1$$ cho nên

$$\lim_{n \to +\infty} \frac{a_n + \sqrt{b}\, v^{n/2}}{u^n} = \lim_{n \to +\infty} \frac{\left(\frac{a_n}{v^{n/2}} + \sqrt{b}\right) v^{n/2}}{u^n} = \lim_{n \to +\infty} \left(\frac{v}{u^2}\right)^{n/2} \cdot 2\sqrt{b} = +\infty.$$

Mà $$a + \frac{c}{u^n} \to a$$ khi $$n \to +\infty$$ nên suy ra $$\lim_{n \to +\infty} \left(a_n - \sqrt{b}\, v^{n/2}\right) = 0$$. Suy ra

$$\lim_{n \to +\infty} \left(a_{n+2} - \sqrt{b}\, v^{(n+2)/2}\right) = 0.$$

Lại do $$\lim_{n \to +\infty} \left(v a_n - \sqrt{b}\, v^{(n+2)/2}\right) = 0$$. Từ đó $$\lim_{n \to +\infty} (a_{n+2} - v a_n) = 0$$. Mặt khác $$a_n, v \in \mathbb{N}^*$$ nên suy ra tồn tại số nguyên dương $$n_1$$ sao cho $$a_{n+2} - v a_n = 0$$ với mọi $$n \geqslant n_1$$. Ta có

$$a_{n+2}^2 = a u^{n+2} + b v^{n+2} + c,$$

mà $$a_{n+2}^2 = v^2 a_n^2 = a u^n v^2 + b v^{n+2} + c v^2$$. Suy ra

$$a u^{n+2} + c - a u^n v^2 - c v^2 = 0 \iff a u^n (u^2 - v^2) = c v^2 - c \Rightarrow u^2 - v^2 = \frac{c v^2 - c}{a u^n}, \quad \forall n \geqslant n_1.$$

Cho $$n \to +\infty$$ ta có $$u^2 - v^2 = 0 \Rightarrow u = v$$, mâu thuẫn với $$u^2 < v$$.

**Ví dụ 12.** Giả sử $$b$$ là một số nguyên lớn hơn 5. Với mỗi số nguyên dương $$n$$, xét số

$$x_n = \underbrace{11\dots 1}_{n-1} \underbrace{22\dots 2}_{n} 5,$$

được viết dưới dạng cơ số $$b$$. Chứng minh rằng “tồn tại số nguyên dương $$M$$ sao cho với mọi số nguyên $$n$$ lớn hơn $$M$$, số $$x_n$$ là số chính phương khi và chỉ khi $$b = 10$$”.

*Lời giải.* Giả sử rằng $$b \geqslant 6$$ có tính chất thỏa mãn bài toán. Ta có

$$
\begin{aligned}
x_n &= 5 + 2(b + b^2 + \dots + b^n) + (b^{n+1} + \dots + b^{2n-1}) \\
&= 5 + 2b(1 + b + \dots + b^{n-1}) + b^{n+1}(1 + b + \dots + b^{n-2}) \\
&= \frac{b^{2n} + b^{n+1} + 3b - 5}{b - 1}.
\end{aligned}
$$

Xét dãy số $$y_n = (b - 1)x_n$$. Từ định nghĩa của $$x_n$$ ta có $$y_n = b^{2n} + b^{n+1} + 3b - 5$$. Khi đó $$y_n y_{n+1} = (b - 1)^2 x_n x_{n+1}$$ là số chính phương với mọi $$n > M$$. Đặt $$z_n = \sqrt{x_n}$$. Từ $$\lim_{n \to +\infty} \frac{(b - 1)x_n}{b^{2n}} = 1$$, ta suy ra $$\lim_{n \to +\infty} \frac{b z_n}{b^n} = \frac{b}{\sqrt{b - 1}}$$. Hơn nữa từ

$$(b z_n + z_{n+1})(b z_n - z_{n+1}) = b^2 x_n - x_{n+1} = b^{n+2} + 3b^2 - 2b - 5,$$

ta có

$$\lim_{n \to +\infty} (b z_n - z_{n+1}) = \frac{b\sqrt{b - 1}}{2}.$$

Từ $$z_n$$ là số nguyên với mọi $$n \geqslant M$$, ta có $$b z_n - z_{n+1} = \frac{b\sqrt{b - 1}}{2}$$ với $$n$$ đủ lớn. Do đó $$b - 1$$ là số chính phương và hơn nữa $$b$$ chia hết $$2 z_{n+1}$$ với mọi $$n$$ đủ lớn. Điều này dẫn đến $$b \mid 10$$. Do đó chỉ có thể $$b = 10$$.

**Ví dụ 13.** Ta nói số nguyên $$t$$ là số tam giác nếu $$t = \frac{n(n + 1)}{2}$$ với số nguyên dương $$n$$. Tìm tất cả cặp số nguyên $$(a, b)$$ có tính chất với mọi số nguyên $$t$$ thì $$t$$ là số tam giác khi và chỉ khi $$at + b$$ là số tam giác.

*Lời giải.* Đầu tiên ta có nhận xét “số nguyên $$t$$ là số tam giác khi và chỉ khi $$8t + 1$$ là số chính phương lẻ, $$8t + 1 \geqslant 9$$.”

Giả sử cặp số nguyên $$(a, b)$$ thỏa mãn $$t$$ là số tam giác khi và chỉ khi $$at + b$$ là số tam giác. Ta sẽ chứng minh $$a = 1, b = 0$$ nghĩa là cặp số nguyên duy nhất thỏa mãn tính chất trên là $$(1, 0)$$.

Ta có $$8(at + b) + 1 = a(8t + 1) + c$$, trong đó kí hiệu $$c = 8b + 1 - a$$. Do đó tính chất trên tương đương với: Với mọi $$u \in \mathbb{Z}, u \equiv 1 \pmod{8}$$, $$u$$ là số chính phương lẻ, $$u \geqslant 9$$ khi và chỉ khi $$au + c$$ là số chính phương lẻ, $$au + c \geqslant 9$$. $$(4)$$

Ta thấy ngay $$a > 0$$, vì nếu $$a < 0$$ thì tồn tại số chính phương lẻ $$u \geqslant 9$$ mà $$au + c < 0$$, và nếu $$a = 0$$, lấy $$u = 9$$ suy ra $$c$$ là số chính phương lẻ, $$c \geqslant 9$$, khi đó $$au + c = c$$ là chính phương lẻ với mọi $$u$$ dẫn đến tính chất $$(4)$$ sai.

Xét $$v \in \mathbb{N}^*$$, $$v$$ lẻ, $$v \geqslant 3$$. Giả sử $$t_v, t_{v+2} \in \mathbb{N}^*$$ đều là số nguyên lẻ, đều lớn hơn 2 và thỏa mãn

$$
\begin{cases}
a v^2 + c = t_v^2, \\
a(v + 2)^2 + c = t_{v+2}^2.
\end{cases} \qquad (5)
$$

Từ $$a > 0$$, ta có $$\lim_{v \to +\infty} t_v = \lim_{v \to +\infty} t_{v+2} = +\infty$$. Do đó $$\lim_{v \to +\infty} (t_v + \sqrt{a} v) = +\infty$$. Nhưng $$c = (t_v + \sqrt{a} v)(t_v - \sqrt{a} v)$$. Suy ra

$$\lim_{v \to +\infty} (t_v - \sqrt{a} v) = 0. \qquad (6)$$

Bởi vậy

$$\lim_{v \to +\infty} (t_{v+2} - t_v) = \lim_{v \to +\infty} \left[(t_{v+2} - \sqrt{a}(v + 2)) - (t_v - \sqrt{a} v) + 2\sqrt{a}\right] = 2\sqrt{a}. \qquad (7)$$

Chú ý $$t_{v+2} - t_v$$, $$v = 3, 5, 7, \dots$$ là dãy các số nguyên nên từ $$(7)$$ suy ra trừ một số hữu hạn số $$v$$ thì $$t_{v+2} - t_v = 2\sqrt{a}$$. Hệ quả là $$a \in \mathbb{N}^*$$. Kết hợp với $$(6)$$ và nhận xét rằng nếu $$t_v - \sqrt{a} v \neq 0$$ thì $$\lvert t_v - \sqrt{a} v \rvert \geqslant 1$$ ta nhận được $$c = 0$$. Tức là $$b = \frac{a - 1}{8}$$, mà theo giả thiết thì $$b$$ nguyên nên $$a$$ là số chính phương lẻ. Nhưng nếu $$a \geqslant 3^2$$ thì $$(4)$$ sai khi $$u = 1$$. Vậy $$a = 1, b = 0$$.

**Ví dụ 14.** Cho $$a_1, a_2, \dots, a_k \in \mathbb{R}^+$$ thỏa mãn có ít nhất một số trong chúng không nguyên. Chứng minh rằng tồn tại vô hạn số nguyên dương $$n$$ mà

$$\gcd(n, [a_1 n] + [a_2 n] + \dots + [a_k n]) = 1.$$

*Lời giải.* Giả sử phản chứng. Không tồn tại vô hạn số nguyên dương $$n$$ thỏa mãn đề bài. Suy ra tồn tại số nguyên dương $$n_0$$ mà với mọi $$n \geqslant n_0$$ thì

$$\gcd(n, [a_1 n] + [a_2 n] + \dots + [a_k n]) > 1.$$

Cho $$n = p_i$$ là số nguyên tố tùy ý, ta có

$$[a_1 p_i] + [a_2 p_i] + \dots + [a_k p_i] \;\vdots\; p_i,$$

suy ra tồn tại số nguyên $$x_i$$ để

$$[a_1 p_i] + [a_2 p_i] + \dots + [a_k p_i] = x_i p_i,$$

hay

$$p_i(a_1 + a_2 + \dots + a_k) = x_i p_i + \{a_1 p_i\} + \dots + \{a_k p_i\} \Rightarrow a_1 + a_2 + \dots + a_k - x_i = \frac{\{a_1 p_i\} + \{a_2 p_i\} + \dots + \{a_k p_i\}}{p_i}.$$

Vì $$0 \leqslant \{a_j p_i\} < 1$$, $$\forall j = \overline{1, k}$$, suy ra

$$0 \leqslant a_1 + a_2 + \dots + a_k - x_i < \frac{k}{p_i}.$$

Cho $$i \to +\infty$$, ta có $$\lim_{i \to +\infty} x_i = a_1 + a_2 + \dots + a_k$$. Mà $$x_i \in \mathbb{N}^*$$, $$\forall i$$ nên suy ra

$$a_1 + a_2 + \dots + a_k \in \mathbb{N}^*,$$

và tồn tại $$n_1 \in \mathbb{N}^*$$ sao cho

$$a_1 + a_2 + \dots + a_k = x_i, \quad \forall i \geqslant n_1.$$

Do đó

$$\{a_1 p_i\} + \{a_2 p_i\} + \dots + \{a_k p_i\} = 0, \quad \forall i \geqslant n_1 \Rightarrow \{a_1 p_i\} = \{a_2 p_i\} = \dots = \{a_k p_i\} = 0.$$

Suy ra $$a_j$$ có dạng $$\frac{b_j}{p_i}$$, $$\forall i \geqslant n_0, b_j \in \mathbb{N}^*$$. Mà $$p_i$$ là số nguyên tố nên $$a_1, a_2, \dots, a_k \in \mathbb{N}^*$$. Điều này mâu thuẫn với giả thiết.

**Ví dụ 15.** Tìm tất cả các đơn ánh $$f \colon \mathbb{N}^* \to \mathbb{N}^*$$ thỏa mãn

$$f(f(n)) \leqslant \frac{f(n) + n}{2}, \quad \forall n \in \mathbb{N}^*.$$

*Lời giải.* Cố định $$a \in \mathbb{N}^*$$. Đặt $$u_k = \underbrace{f(f(\dots f(a)))}_{k}$$. Ở giả thiết, cho $$n = u_k$$, ta có $$u_{k+2} \leqslant \frac{u_{k+1} + u_k}{2}$$. Đặt $$A_k = \max\{u_{k+1}, u_k\}$$, $$B_k = \min\{u_{k+1}, u_k\}$$ thì $$u_{k+2} \leqslant \frac{u_{k+1} + u_k}{2} \leqslant A_k$$, suy ra $$\max\{u_{k+1}, u_{k+2}\} \leqslant A_k \Rightarrow A_{k+1} \leqslant A_k$$. Mà $$A_k \geqslant 0, \forall k$$ nên tồn tại $$\lim_{k \to +\infty} A_k = A$$.

Nếu tồn tại vô số $$i$$ sao cho $$u_{i+1} = B_{i+1}$$ thì

$$u_{i+2} \leqslant \frac{B_{i+1} + u_i}{2} \leqslant \frac{B_{i+1} + A_i}{2},$$

hay $$A_{i+1} \leqslant \frac{B_{i+1} + A_i}{2}$$.

Do $$\lim_{k \to +\infty} A_k = A$$ nên với mọi $$\varepsilon > 0$$, tồn tại $$N \in \mathbb{N}$$ sao cho $$\lvert A_k - A \rvert < \varepsilon, \forall k > N$$. Cho $$i > N$$, ta có

$$A - \varepsilon < A_{i+1} \leqslant \frac{B_{i+1} + A_i}{2} < \frac{B_{i+1} + A + \varepsilon}{2},$$

suy ra

$$2A - 2\varepsilon < B_{i+1} + A + \varepsilon \Rightarrow A - 3\varepsilon < B_{i+1} \leqslant A_{i+1} < A + \varepsilon < A + 3\varepsilon \Rightarrow \lvert B_{i+1} - A \rvert < 3\varepsilon, \quad \forall i > N.$$

Do đó $$\lim_{i \to +\infty} B_{i+1} = A$$. Mà $$(A_k)$$ là dãy số nguyên nên tồn tại $$T \in \mathbb{N}$$ thỏa mãn điều kiện $$A_k = B_k, \forall k > T$$. Hay

$$u_{k+1} = u_k \Rightarrow f(u_k) = f(u_{k-1}) \Rightarrow u_k = u_{k-1} = \dots = u_1 \Rightarrow f(a) = a.$$

Thử lại thỏa mãn.

Nếu tồn tại hữu hạn $$i$$ sao cho $$u_{i+1} = B_{i+1}$$ thì suy ra tồn tại vô số $$i$$ sao cho $$u_{i+2} = B_{i+1}$$. Tức là tồn tại $$T \in \mathbb{N}$$ sao cho $$u_{i+2} = B_{i+1}, \forall i > T \Rightarrow u_{i+2} < u_{i+1}, \forall i > T$$, điều này vô lý vì $$(u_n)$$ là dãy số nguyên dương. Tóm lại: $$f(a) = a, \forall a \in \mathbb{N}^*$$.

**Ví dụ 16.** Giả sử $$a, b$$ là các số nguyên dương sao cho $$a \mid b^2, b^3 \mid a^4, a^5 \mid b^6, b^7 \mid a^8, \dots$$ Chứng minh rằng $$a = b$$.

*Lời giải.* Từ giả thiết $$a \mid b^2, b^3 \mid a^4, a^5 \mid b^6, b^7 \mid a^8, \dots$$ ta có

$$a^{4n+1} \mid b^{4n+2}, \quad \forall n \in \mathbb{N},$$

và $$b^{4n+3} \mid a^{4n+4}, \forall n \in \mathbb{N}$$. Gọi $$v_p(a)$$ và $$v_p(b)$$ lần lượt là số mũ cao nhất của số nguyên tố $$p$$ trong phân tích $$a, b$$ thành thừa số nguyên tố tương ứng.

Khi đó để chứng minh $$a = b$$ ta sẽ chỉ cần chứng minh $$v_p(a) = v_p(b)$$. Từ giả thiết $$a^{4n+1} \mid b^{4n+2}, \forall n \in \mathbb{N}$$, ta có

$$v_p(a) \leqslant \frac{4n + 2}{4n + 1} v_p(b), \quad \forall n \in \mathbb{N} \Rightarrow v_p(a) \leqslant \lim_{n \to +\infty} \frac{4n + 2}{4n + 1} v_p(b) = v_p(b). \qquad (8)$$

Tương tự thì từ

$$b^{4n+3} \mid a^{4n+4}, \quad \forall n \in \mathbb{N} \Rightarrow v_p(b) \leqslant \lim_{n \to +\infty} \frac{4n + 4}{4n + 3} v_p(a) = v_p(a). \qquad (9)$$

Từ $$(8)$$ và $$(9)$$ ta có $$v_p(a) = v_p(b)$$.

**Ví dụ 17.** Cho $$a, b, c, d \in \mathbb{N}^*$$ đôi một khác nhau và số nguyên tố $$p$$ thỏa mãn

$$a^p + b^p = c^p + d^p.$$

Chứng minh rằng $$\lvert a - c \rvert + \lvert b - d \rvert \geqslant p$$.

*Lời giải.* Ta có

$$a^p - a \equiv 0 \pmod{p}, \quad b^p - b \equiv 0 \pmod{p}, \quad c^p - c \equiv 0 \pmod{p}, \quad d^p - d \equiv 0 \pmod{p}.$$

Suy ra

$$0 = (a^p - c^p) + (b^p - d^p) \equiv a - c + b - d \pmod{p},$$

suy ra $$a + b \equiv c + d \pmod{p}$$.

Ta xét các trường hợp sau:
- $$a + b \neq c + d$$ suy ra điều phải chứng minh.
- $$a + b = c + d$$: Giả sử $$a > c > d$$ suy ra $$b < d$$ do đó $$a > c > d > b$$.

Xét hàm số $$f(t) = t^p$$. Vì $$f(t)$$ có đạo hàm trên các khoảng $$(c, a), (b, d)$$ nên theo định lý Lagrange tồn tại $$t_1 \in (c, a), t_2 \in (b, d)$$ sao cho

$$f'(t_1) = \frac{f(a) - f(c)}{a - c}, \qquad f'(t_2) = \frac{f(d) - f(b)}{d - b}.$$

Do đó $$f'(t_1) = f'(t_2)$$, vô lý vì $$p$$ nguyên tố và $$t_1, t_2$$ thuộc hai khoảng khác nhau.

Vậy ta có điều phải chứng minh.

## 3. Bài tập rèn luyện

**Bài tập 1.** Cho $$a_1, a_2, \dots$$ là dãy vô hạn các số thực nhỏ hơn $$1$$ thỏa mãn $$a_{n+1}(a_n + 2) = 3$$, $$\forall n \geqslant 1$$. Chứng minh rằng:
a) $$\frac{7}{2} < a_n < 2$$ (tức $$-\frac{7}{2} < a_n < 2$$).
b) $$a_n = -3, \forall n$$.

**Bài tập 2.** Cho dãy vô hạn $$(u_n), n = 0, 1, 2, \dots$$ thỏa mãn hai điều kiện sau:
a) $$0 \leqslant u_n \leqslant 2, \forall n = 0, 1, 2, \dots$$
b) $$u_n - 2u_{n+1} + u_{n+2} \geqslant 0, n = 1, 2, \dots$$
Chứng minh rằng $$0 \leqslant n(u_n - u_{n+1}) \leqslant 2, \forall n = 0, 1, 2, \dots$$

**Bài tập 3.** Cho dãy số dương $$x_0 = 1, x_1 = a > 0, x_{n+2} = \frac{x_n}{x_{n+1} + 1}, \forall n \geqslant 0$$. Chứng minh rằng tồn tại nhiều nhất một giá trị $$a$$ để $$x_{n+1} \leqslant x_n, \forall n$$.

**Bài tập 4.** Cho một dãy bất kỳ gồm vô hạn các số thực dương $$a_0, a_1, a_2, \dots$$ Chứng minh tồn tại vô hạn giá trị $$n$$ để bất đẳng thức sau đúng: $$1 + a_n > a_{n-1} \sqrt[n]{2}$$.

**Bài tập 5.** Cho dãy số dương $$(c_n)$$ thỏa mãn $$\sum_{k=1}^n c_k < M, \forall n$$. Chứng minh rằng có vô số số $$n$$ sao cho $$c_n \geqslant c_{n+1} \sqrt[n]{2}$$.

**Bài tập 6.** Chứng minh rằng không tồn tại cấp số cộng tăng thực sự độ dài vô hạn thỏa mãn: Mỗi số hạng của cấp số cộng đó đều có dạng $$a^b$$ ($$a, b \in \mathbb{Z}^+, a, b \geqslant 2$$).

**Bài tập 7.** Cho dãy số thực $$a_0, a_1, a_2, \dots, a_n, \dots$$ thỏa mãn

$$1 = a_0 \leqslant a_1 \leqslant \dots \leqslant a_n \leqslant \dots \qquad (10)$$

Dãy số $$b_1, b_2, \dots, b_n, \dots$$ được xác định như sau:

$$b_n = \sum_{k=1}^n \left(1 - \frac{a_{k-1}}{a_k}\right) \frac{1}{\sqrt{a_k}}.$$

Chứng minh rằng:
a) $$0 \leqslant b_n < 2, \forall n$$.
b) Với mọi số $$C$$ cho trước, $$0 \leqslant C < 2$$, đều tồn tại một dãy số $$a_0, a_1, a_2, \dots, a_n, \dots$$ thỏa mãn điều kiện $$(10)$$ sao cho $$b_n > C$$ với vô số chỉ số $$n$$.

**Bài tập 8.** Cho $$f, g \colon \mathbb{Z}^+ \to \mathbb{Z}^+$$ là các hàm số thỏa mãn đồng thời các điều kiện:
a) $$g$$ là hàm toàn ánh.
b) $$2f^2(n) = n^2 + g^2(n), \forall n \in \mathbb{Z}^+$$.
c) $$\lvert f(n) - n \rvert \leqslant 2016\sqrt{n}, \forall n \in \mathbb{Z}^+$$.
Chứng minh rằng phương trình $$f(x) = x$$ có vô số nghiệm.

**Bài tập 9.** Cho $$a, b$$ là các số tự nhiên lớn hơn $$1$$ thỏa mãn điều kiện $$b^n - 1 \;\vdots\; a^n - 1, \forall n \in \mathbb{N}^*$$. Chứng minh rằng $$b$$ là lũy thừa của $$a$$.

**Bài tập 10.** Dãy số nguyên dương $$(a_n), n = 1, 2, \dots$$ thỏa mãn điều kiện

$$0 < a_{n+1} - a_n < \sqrt{a_n}, \quad \forall n \geqslant 1.$$

Lấy $$a, b$$ là hai số thực dương tùy ý, với $$0 < a < b < 1$$. Chứng tỏ rằng tồn tại vô số cặp số nguyên dương $$(p, q)$$ sao cho $$a < \frac{a_p}{a_q} < b$$.

**Bài tập 11.** Cho dãy $$(a_n)$$ tăng ngặt gồm các số nguyên dương thỏa mãn dãy $$(a_{n+1} - a_n)$$ bị chặn. Chứng minh rằng tập các ước nguyên tố của dãy $$(a_n)$$ là vô hạn.

**Bài tập 12.** Với mỗi số tự nhiên $$n$$, gọi $$I(n)$$ là tập hợp các số tự nhiên $$k$$ sao cho

$$50^n < 7^k < 50^{n+1}.$$

a) Chứng tỏ rằng với mỗi số tự nhiên $$n$$, ta có $$\lvert I(n) \rvert = 2$$ hoặc $$\lvert I(n) \rvert = 3$$.
b) Chứng tỏ rằng tồn tại vô số số tự nhiên $$n$$ sao cho $$\lvert I(n) \rvert = 3$$.

**Bài tập 13.** Tìm tất cả các bộ 3 số dương $$(a, b, c)$$ sao cho $$[na][nb] = [n^2 c], \forall n \in \mathbb{N}$$.

**Bài tập 14.** Cho $$n$$ là số nguyên dương. Tính phần nguyên $$\left[\frac{10 \cdot C_{2n}^n \cdot \sqrt{n}}{4^n}\right]$$.

**Bài tập 15.** Cho số nguyên $$n$$ với $$2000 \leqslant n \leqslant 2095$$. Đặt $$a = \sum_{k=1995}^n \frac{1}{k}$$ và $$b = \frac{n + 1}{1995}$$. Hãy tìm phần nguyên của số $$b^{\frac{1}{a}}$$.

**Bài tập 16.** Cho $$n$$ và $$k$$ là các số nguyên dương thỏa mãn điều kiện $$n \geqslant 7$$ và $$2 \leqslant k < n$$. Chứng minh rằng $$k^n > 2n^k$$.

**Bài tập 17.** Cho $$a, b$$ là các số nguyên lớn hơn $$1$$. Chứng minh rằng có một bội của $$a$$ chứa tất cả các chữ số $$0, 1, \dots, b - 1$$ khi được viết trong hệ cơ số $$b$$.

**Bài tập 18.** Cho các số thực dương $$a, b$$ thoả mãn $$b[an] = a[bn], \forall n \in \mathbb{Z}^+$$. Chứng minh rằng $$a = b$$ hoặc cả $$a$$ và $$b$$ đều nguyên.

**Bài tập 19.** Cho $$k \in \mathbb{N}^*$$. Chứng minh rằng nếu tồn tại dãy $$a_0, a_1, \dots, a_n, \dots$$ các số nguyên thỏa mãn điều kiện $$a_n = \frac{a_{n-1} + n^k}{n}, \forall n \geqslant 1$$ thì $$k - 2$$ chia hết cho $$3$$.

**Bài tập 20.** Một số nguyên dương được gọi là “số Kim cương 2005” nếu trong biểu diễn thập phân của nó có 2005 số 9 đứng cạnh nhau liên tiếp. Dãy $$(a_n), n = 1, 2, 3, \dots$$ là dãy tăng ngặt các số nguyên dương thoả mãn $$a_n < nC$$ ($$C$$ là hằng số thực dương nào đó). Chứng minh rằng dãy số $$(a_n), n = 1, 2, 3, \dots$$ chứa vô hạn “số Kim cương 2005”.

## Tài liệu tham khảo

[1] Trần Nam Dũng (chủ biên), *Các phương pháp giải toán qua các kỳ thi Olympic*.
[2] Titu Andreescu, Gabriel Dospinescu, *Problems from the Book*.
[3] *Tạp chí Toán học và tuổi trẻ*.
