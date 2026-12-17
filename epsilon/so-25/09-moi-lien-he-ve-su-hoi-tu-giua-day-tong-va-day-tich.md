---
layout: epsilon_article
issue_slug: "so-25"
slug: "09-moi-lien-he-ve-su-hoi-tu-giua-day-tong-va-day-tich"
section: "Toán học & Olympic"
title: "Mối liên hệ về sự hội tụ giữa dãy tổng và dãy tích"
author: "Nguyễn Tấn Phúc, Trần Nhật Quang"
pages: "104–125"
year: 2025
lang: vi
permalink: /epsilon/so-25/moi-lien-he-ve-su-hoi-tu-giua-day-tong-va-day-tich/
---

*Nguyễn Tấn Phúc, Trần Nhật Quang (Trường Đại học Sư phạm TP Hồ Chí Minh)*

> **Giới thiệu.** Trong toán học, dãy tổng (hay chuỗi) là một chủ đề được nghiên cứu rộng rãi và sâu sắc, với nhiều kết quả quan trọng đã được xây dựng qua hàng thế kỷ. Từ các chuỗi hình học đơn giản đến các chuỗi Fourier phức tạp, người ta đã phát triển nhiều công cụ và tiêu chuẩn để nghiên cứu sự hội tụ, tính chất và ứng dụng của chúng trong nhiều lĩnh vực. Tuy nhiên, các công cụ để nghiên cứu về dãy tích (tích vô hạn) lại chưa được nhắc đến nhiều, khiến cho nhiều người có tâm lý "e ngại" các bài toán về dãy tích, hay xa hơn là chưa thấy được mối liên hệ về sự hội tụ của hai loại dãy nêu trên. Vì vậy, bài viết này hướng tới mục tiêu xây dựng một lý thuyết tương đối bài bản liên quan đến dãy tích, để từ đó, làm rõ mối liên hệ về sự hội tụ của dãy tích với dãy tổng.

## 1. Kiến thức bổ trợ về chuỗi số

### 1.1. Các khái niệm cơ bản

Trước hết, ta nhắc lại một số khái niệm cơ bản về chuỗi số và một số điều kiện cần để chuỗi số hội tụ.

**Định nghĩa 1 (Chuỗi số).** Cho dãy số thực $$(a_n)$$. Ta gọi tổng vô hạn dưới đây

$$a_1 + a_2 + \cdots + a_n + \cdots = \sum_{n=1}^{\infty} a_n$$

là một **chuỗi số** có số hạng tổng quát là $$a_n$$ và gọi **tổng riêng thứ $$n$$** của chuỗi số trên là tổng hữu hạn sau

$$S_n = a_1 + a_2 + \cdots + a_n = \sum_{k=1}^{n} a_k.$$

**Định nghĩa 2 (Sự hội tụ của chuỗi số).** Nếu dãy tổng riêng $$(S_n)$$ có giới hạn là $$S$$ (có thể hữu hạn hoặc vô hạn) thì ta gọi $$S$$ là tổng của chuỗi số $$\sum_{n=1}^{\infty} a_n$$ và viết

$$\sum_{n=1}^{\infty} a_n = S.$$

Nếu $$S \in \mathbb{R}$$ thì ta nói chuỗi $$\sum_{n=1}^{\infty} a_n$$ **hội tụ** về $$S$$. Trong các trường hợp còn lại, ta nói chuỗi $$\sum_{n=1}^{\infty} a_n$$ **phân kỳ**.

*Chú ý.* Sự hội tụ của chuỗi số $$\sum_{n=1}^{\infty} a_n$$ không phụ thuộc vào hữu hạn các số hạng đầu tiên.

**Định lý 1 (Điều kiện cần để chuỗi số hội tụ).** Nếu chuỗi số $$\sum_{n=1}^{\infty} a_n$$ hội tụ thì ta có $$\lim_{n \to \infty} a_n = 0$$. Nói cách khác, nếu $$(a_n)$$ không hội tụ về $$0$$ thì chuỗi số $$\sum_{n=1}^{\infty} a_n$$ phân kỳ.

*Chứng minh.* Giả sử chuỗi số $$\sum_{n=1}^{\infty} a_n$$ hội tụ về $$S$$, khi đó, theo Định nghĩa 2, ta có $$\lim_{n \to \infty} S_n = S$$, suy ra

$$\lim_{n \to \infty} a_n = \lim_{n \to \infty} (S_n - S_{n-1}) = S - S = 0.$$

$$\blacksquare$$

### 1.2. Các tiêu chuẩn hội tụ thường dùng

**Định lý 2.** Điều kiện cần và đủ để một chuỗi số không âm $$\sum_{n=1}^{\infty} a_n$$ hội tụ là dãy tổng riêng $$(S_n)$$ bị chặn trên.

*Chứng minh.* Vì $$(a_n)$$ là dãy không âm nên $$(S_n)$$ là dãy tăng. Do đó, theo Định lý Weierstrass, $$\sum_{n=1}^{\infty} a_n$$ hội tụ hay dãy $$(S_n)$$ hội tụ khi và chỉ khi $$(S_n)$$ bị chặn trên. $$\blacksquare$$

**Định lý 3 (Tiêu chuẩn Cauchy).** Chuỗi $$\sum_{n=1}^{\infty} a_n$$ hội tụ khi và chỉ khi $$(S_n)$$ là dãy Cauchy, nghĩa là với mọi $$\varepsilon > 0$$, tồn tại $$N \in \mathbb{Z}^+$$ sao cho với mọi $$n \ge N$$, $$p \in \mathbb{Z}^+$$ thì

$$\lvert S_{n+p} - S_n \rvert = \left\lvert \sum_{k=n+1}^{n+p} a_k \right\rvert < \varepsilon.$$

**Định lý 4 (Dấu hiệu hội tụ tuyệt đối).** Nếu chuỗi $$\sum_{n=1}^{\infty} \lvert a_n \rvert$$ hội tụ thì ta nói chuỗi $$\sum_{n=1}^{\infty} a_n$$ **hội tụ tuyệt đối** và khi đó chuỗi $$\sum_{n=1}^{\infty} a_n$$ cũng hội tụ.

*Chứng minh.* Giả sử chuỗi $$\sum_{n=1}^{\infty} \lvert a_n \rvert$$ hội tụ, ta chứng minh chuỗi $$\sum_{n=1}^{\infty} a_n$$ cũng hội tụ.

Với mỗi $$n \in \mathbb{Z}^+$$, đặt $$S_n = \sum_{k=1}^{n} a_k$$ và $$S'_n = \sum_{k=1}^{n} \lvert a_k \rvert$$.

Lấy $$\varepsilon > 0$$ tùy ý, áp dụng Định lý 3 cho chuỗi $$\sum_{n=1}^{\infty} \lvert a_n \rvert$$, ta tìm được số $$N \in \mathbb{Z}^+$$ sao cho với mọi $$n \ge N$$ và $$p \in \mathbb{Z}^+$$ thì:

$$S'_{n+p} - S'_n = \lvert S'_{n+p} - S'_n \rvert = \sum_{k=n+1}^{n+p} \lvert a_k \rvert < \varepsilon.$$

Từ đó, với mọi $$n \ge N$$ và $$p \in \mathbb{Z}^+$$, ta luôn có:

$$\lvert S_{n+p} - S_n \rvert = \left\lvert \sum_{k=n+1}^{n+p} a_k \right\rvert \le \sum_{k=n+1}^{n+p} \lvert a_k \rvert < \varepsilon.$$

Vì vậy, theo Tiêu chuẩn Cauchy (Định lý 3), ta kết luận được chuỗi $$\sum_{n=1}^{\infty} a_n$$ hội tụ. $$\blacksquare$$

**Định lý 5 (Tiêu chuẩn so sánh).** Nếu $$\lvert a_n \rvert \le b_n, \forall n \ge N$$, với $$N \in \mathbb{Z}^+$$ nào đó và $$\sum_{n=1}^{\infty} b_n$$ hội tụ thì $$\sum_{n=1}^{\infty} a_n$$ cũng hội tụ.

*Chứng minh.* Giả sử $$\lvert a_n \rvert \le b_n, \forall n \ge N$$, với $$N \in \mathbb{Z}^+$$ nào đó và chuỗi $$\sum_{n=1}^{\infty} b_n$$ hội tụ, ta chứng minh chuỗi $$\sum_{n=1}^{\infty} a_n$$ cũng hội tụ.

Với mỗi $$n \in \mathbb{Z}^+, n \ge N$$, đặt $$S_n = \sum_{k=N}^{n} \lvert a_k \rvert$$ và $$S'_n = \sum_{k=N}^{n} b_k$$, từ $$\lvert a_n \rvert \le b_n, \forall n \ge N$$, ta có $$S_n \le S'_n, \forall n \ge N$$.

Vì chuỗi $$\sum_{n=1}^{\infty} b_n$$ hội tụ nên dãy $$(S'_n)_{n \ge N}$$ hội tụ, suy ra $$(S'_n)_{n \ge N}$$ bị chặn trên, mà $$S_n \le S'_n, \forall n \ge N$$ nên dãy $$(S_n)_{n \ge N}$$ cũng bị chặn trên.

Suy ra dãy tổng riêng $$\left(\sum_{k=1}^{n} \lvert a_k \rvert\right)_{n \ge 1}$$ cũng bị chặn trên, mà $$\lvert a_n \rvert \ge 0, \forall n \ge 1$$ nên theo Định lý 2, ta có $$\sum_{n=1}^{\infty} \lvert a_n \rvert$$ hội tụ, dẫn đến $$\sum_{n=1}^{\infty} a_n$$ hội tụ (tuyệt đối). $$\blacksquare$$

**Định lý 6 (Tiêu chuẩn so sánh dạng giới hạn).** Giả sử với $$N \in \mathbb{Z}^+$$ và với mọi $$n \ge N$$, ta có $$a_n \ge 0$$, $$b_n \ge 0$$ và $$\lim_{n \to \infty} \frac{a_n}{b_n} = k$$ (có thể hữu hạn hoặc vô hạn). Khi đó:

(i) Nếu $$0 < k < +\infty$$ thì $$\sum_{n=1}^{\infty} a_n$$ hội tụ khi và chỉ khi $$\sum_{n=1}^{\infty} b_n$$ hội tụ.

(ii) Nếu $$k = 0$$ thì $$\sum_{n=1}^{\infty} b_n$$ hội tụ kéo theo $$\sum_{n=1}^{\infty} a_n$$ hội tụ.

(iii) Nếu $$k = +\infty$$ thì $$\sum_{n=1}^{\infty} b_n$$ phân kỳ kéo theo $$\sum_{n=1}^{\infty} a_n$$ phân kỳ.

*Chứng minh.*

(i) Giả sử $$\lim_{n \to \infty} \frac{a_n}{b_n} = k \in (0, +\infty)$$, ta chứng minh $$\sum_{n=1}^{\infty} a_n$$ hội tụ khi và chỉ khi $$\sum_{n=1}^{\infty} b_n$$ hội tụ.

Vì $$\lim_{n \to \infty} \frac{a_n}{b_n} = k$$ nên tồn tại số tự nhiên $$N$$ sao cho $$\left\lvert \frac{a_n}{b_n} - k \right\rvert < \frac{k}{2}, \forall n \ge N$$, suy ra $$\frac{2}{3k} a_n < b_n < \frac{2}{k} a_n, \forall n \ge N$$.

- Nếu $$\sum_{n=1}^{\infty} b_n$$ hội tụ thì $$\sum_{n=1}^{\infty} \left(\frac{3k}{2} b_n\right)$$ hội tụ nên theo Tiêu chuẩn so sánh (Định lý 5), ta suy ra $$\sum_{n=1}^{\infty} a_n$$ hội tụ.
- Nếu $$\sum_{n=1}^{\infty} a_n$$ hội tụ thì $$\sum_{n=1}^{\infty} \left(\frac{2}{k} a_n\right)$$ hội tụ nên theo Tiêu chuẩn so sánh (Định lý 5), ta suy ra $$\sum_{n=1}^{\infty} b_n$$ hội tụ.

Tóm lại, ta có $$\sum_{n=1}^{\infty} a_n$$ hội tụ khi và chỉ khi $$\sum_{n=1}^{\infty} b_n$$ hội tụ.

(ii) Giả sử $$\lim_{n \to \infty} \frac{a_n}{b_n} = 0$$, ta chứng minh nếu $$\sum_{n=1}^{\infty} b_n$$ hội tụ thì $$\sum_{n=1}^{\infty} a_n$$ cũng hội tụ.

Vì $$\lim_{n \to \infty} \frac{a_n}{b_n} = 0 < 1$$ nên tồn tại $$N \in \mathbb{N}$$ sao cho $$\frac{a_n}{b_n} < 1, \forall n \ge N$$.

Khi đó $$0 \le a_n < b_n, \forall n \ge N$$ nên theo Tiêu chuẩn so sánh (Định lý 5), $$\sum_{n=1}^{\infty} b_n$$ hội tụ kéo theo $$\sum_{n=1}^{\infty} a_n$$ hội tụ.

(iii) Giả sử $$\lim_{n \to \infty} \frac{a_n}{b_n} = +\infty$$, ta chứng minh $$\sum_{n=1}^{\infty} b_n$$ phân kỳ kéo theo $$\sum_{n=1}^{\infty} a_n$$ phân kỳ.

Vì $$\lim_{n \to \infty} \frac{a_n}{b_n} = +\infty$$ nên tồn tại $$N \in \mathbb{N}$$ sao cho $$\frac{a_n}{b_n} > 1, \forall n \ge N$$.

Khi đó $$0 \le b_n < a_n, \forall n \ge N$$ nên theo Tiêu chuẩn so sánh (Định lý 5), $$\sum_{n=1}^{\infty} a_n$$ hội tụ kéo theo $$\sum_{n=1}^{\infty} b_n$$ hội tụ, tương đương với việc $$\sum_{n=1}^{\infty} b_n$$ phân kỳ kéo theo $$\sum_{n=1}^{\infty} a_n$$ phân kỳ. $$\blacksquare$$

**Định lý 7 (Chuỗi hình học).** Điều kiện cần và đủ để chuỗi (hình học) $$\sum_{n=1}^{\infty} q^n$$ hội tụ là $$\lvert q \rvert < 1$$.

*Chứng minh.* Trước hết, xét trường hợp $$\lvert q \rvert < 1$$, ta chứng minh $$\sum_{n=1}^{\infty} q^n$$ hội tụ.

Thật vậy, với mỗi $$n \in \mathbb{Z}^+$$, ta có

$$\sum_{k=1}^{n} q^k = \frac{q(1 - q^n)}{1 - q}.$$

Hơn nữa, do $$\lvert q \rvert < 1$$ nên $$\lim_{n \to \infty} q^n = 0$$, suy ra

$$\lim_{n \to \infty} \sum_{k=1}^{n} q^k = \lim_{n \to \infty} \frac{q(1 - q^n)}{1 - q} = \frac{q}{1 - q},$$

tức là $$\sum_{n=1}^{\infty} q^n$$ hội tụ về $$\frac{q}{1 - q}$$.

Tiếp theo, xét trường hợp $$\lvert q \rvert \ge 1$$, ta có $$\lvert q^n \rvert = \lvert q \rvert^n \ge 1, \forall n \in \mathbb{Z}^+$$.

Điều đó cho thấy $$q^n$$ không thể hội tụ về $$0$$ khi $$n \to \infty$$.

Từ đó, theo Định lý 1, ta kết luận được chuỗi $$\sum_{n=1}^{\infty} q^n$$ phân kỳ.

Nói tóm lại, chuỗi số $$\sum_{n=1}^{\infty} q^n$$ hội tụ khi và chỉ khi $$\lvert q \rvert < 1$$. $$\blacksquare$$

**Định lý 8 (Tiêu chuẩn D'Alembert).** Xét chuỗi số $$\sum_{n=1}^{\infty} u_n$$, giả sử tồn tại $$L = \lim_{n \to \infty} \left\lvert \frac{u_{n+1}}{u_n} \right\rvert$$. Khi đó:

(i) Nếu $$L > 1$$ thì chuỗi đã cho phân kỳ.

(ii) Nếu $$L < 1$$ thì chuỗi đã cho hội tụ.

*Chứng minh.*

(i) Giả sử $$L > 1$$, ta chứng minh chuỗi $$\sum_{n=1}^{\infty} u_n$$ phân kỳ.

Do $$\lim_{n \to \infty} \left\lvert \frac{u_{n+1}}{u_n} \right\rvert = L > \frac{L+1}{2}$$ (vì $$L > 1$$) nên tồn tại số tự nhiên $$N$$ sao cho:

$$\left\lvert \frac{u_{n+1}}{u_n} \right\rvert > \frac{L+1}{2}, \quad \forall n \ge N.$$

Từ đó, với mọi $$n \ge N + 1$$ ta đều có:

$$\lvert u_n \rvert = \left\lvert \frac{u_n}{u_{n-1}} \right\rvert \cdot \left\lvert \frac{u_{n-1}}{u_{n-2}} \right\rvert \cdots \left\lvert \frac{u_{N+1}}{u_N} \right\rvert \cdot \lvert u_N \rvert > \left(\frac{L+1}{2}\right)^{n-N} \lvert u_N \rvert.$$

Đến đây cho $$n \to +\infty$$ với chú ý $$\frac{L+1}{2} > 1$$, ta được $$\lim_{n \to \infty} \lvert u_n \rvert = +\infty$$.

Vì thế, chuỗi $$\sum_{n=1}^{\infty} u_n$$ phân kỳ theo Định lý 1.

(ii) Giả sử $$L < 1$$, ta chứng minh chuỗi $$\sum_{n=1}^{\infty} u_n$$ hội tụ.

Do $$\lim_{n \to \infty} \left\lvert \frac{u_{n+1}}{u_n} \right\rvert = L < \frac{L+1}{2}$$ nên tồn tại số tự nhiên $$N$$ sao cho:

$$\left\lvert \frac{u_{n+1}}{u_n} \right\rvert < \frac{L+1}{2}, \quad \forall n \ge N.$$

Từ đó, với mọi $$n \ge N + 1$$ ta đều có:

$$\lvert u_n \rvert = \left\lvert \frac{u_n}{u_{n-1}} \right\rvert \cdot \left\lvert \frac{u_{n-1}}{u_{n-2}} \right\rvert \cdots \left\lvert \frac{u_{N+1}}{u_N} \right\rvert \cdot \lvert u_N \rvert < \left(\frac{L+1}{2}\right)^{n-N} \lvert u_N \rvert.$$

Chú ý rằng $$0 < \frac{L+1}{2} < 1$$ nên theo Định lý 7, ta có $$\sum_{n=1}^{\infty} \left(\frac{L+1}{2}\right)^{n-N}$$ hội tụ.

Từ đó, theo Tiêu chuẩn so sánh (Định lý 5), ta kết luận được chuỗi $$\sum_{n=1}^{\infty} u_n$$ hội tụ. $$\blacksquare$$

*Chú ý.* Ta có thể thay số $$\frac{L+1}{2}$$ trong chứng minh trên bởi một số tùy ý nằm giữa $$L$$ và $$1$$.

**Định lý 9 (Chuỗi Dirichlet).** Chuỗi số $$\sum_{n=1}^{\infty} \frac{1}{n^s}$$ hội tụ khi và chỉ khi $$s > 1$$.

*Chứng minh.* Trước hết, xét $$s > 1$$, ta chứng minh $$\sum_{n=1}^{\infty} \frac{1}{n^s}$$ hội tụ.

Xét hàm số $$f(x) = \frac{x^{1-s}}{1-s}$$, $$x > 0$$. Ta có

$$f'(x) = \frac{1}{x^s}, \quad \forall x > 0.$$

Với mỗi $$n \ge 2$$, theo định lý Lagrange, tồn tại $$c_n \in (n - 1; n)$$ sao cho

$$f(n) - f(n - 1) = f'(c_n) = \frac{1}{c_n^s} > \frac{1}{n^s}.$$

Do đó, với mọi $$n \in \mathbb{Z}^+$$, ta có

$$\begin{aligned}
\sum_{k=1}^{n} \frac{1}{k^s} = 1 + \sum_{k=2}^{n} \frac{1}{k^s} &< 1 + \sum_{k=2}^{n} [f(k) - f(k - 1)] \\
&= 1 + f(n) - f(2) \\
&= 1 + \frac{2^{1-s} - n^{1-s}}{s - 1} \\
&< 1 + \frac{2^{1-s}}{s - 1}.
\end{aligned}$$

Mà $$\frac{1}{n^s} > 0, \forall n \in \mathbb{Z}^+$$ nên theo Định lý 2, ta suy ra chuỗi $$\sum_{n=1}^{\infty} \frac{1}{n^s}$$ hội tụ.

Tiếp theo ta chứng minh với $$s \le 1$$ thì chuỗi $$\sum_{n=1}^{\infty} \frac{1}{n^s}$$ phân kỳ.

Chú ý rằng với $$s \le 1$$, ta có $$\frac{1}{n^s} \ge \frac{1}{n} > 0$$ nên ta chỉ cần chứng minh $$\sum_{n=1}^{\infty} \frac{1}{n}$$ phân kỳ.

Với mỗi $$n \in \mathbb{Z}^+$$, đặt $$S_n = \sum_{k=1}^{n} \frac{1}{k}$$, ta có

$$\lvert S_{2n} - S_n \rvert = \sum_{k=n+1}^{2n} \frac{1}{k} \ge \sum_{k=n+1}^{2n} \frac{1}{2n} = \frac{n}{2n} = \frac{1}{2}.$$

Như vậy, $$(S_n)$$ không là dãy Cauchy nên theo Tiêu chuẩn Cauchy (Định lý 3), ta kết luận được $$\sum_{n=1}^{\infty} \frac{1}{n}$$ phân kỳ, suy ra chuỗi $$\sum_{n=1}^{\infty} \frac{1}{n^s}$$ phân kỳ khi $$s \le 1$$.

Vậy chuỗi số $$\sum_{n=1}^{\infty} \frac{1}{n^s}$$ hội tụ khi và chỉ khi $$s > 1$$. $$\blacksquare$$

## 2. Tích vô hạn

**Định nghĩa 3 (Tích vô hạn).** Cho dãy số thực $$(a_n)$$. Ta gọi

$$a_1 \cdot a_2 \cdots a_n \cdots = \prod_{n=1}^{\infty} a_n$$

là một **tích vô hạn** có số hạng tổng quát là $$a_n$$ và gọi **tích riêng thứ $$n$$** của tích vô hạn trên là tích hữu hạn sau:

$$P_n = a_1 \cdot a_2 \cdots a_n = \prod_{k=1}^{n} a_k.$$

Sự hội tụ của tích vô hạn được định nghĩa hoàn toàn tương tự với sự hội tụ của chuỗi, theo nghĩa là: thay dãy tổng riêng $$(S_n)$$ bằng dãy tích riêng $$(P_n)$$. Cũng cần nói thêm rằng, nếu dãy $$(a_n)$$ có phần tử $$a_N = 0$$ thì $$P_n = 0, \forall n \ge N$$, là một tình huống rất "tầm thường". Vì vậy trong phần còn lại của bài viết này, chúng ta quy ước với nhau rằng: nếu dãy $$(a_n)$$ chỉ có hữu hạn các phần tử bằng $$0$$ thì tích vô hạn $$\prod_{n=1}^{\infty} a_n$$ được hiểu là bỏ đi những phần tử bằng $$0$$ của dãy $$(a_n)$$.

**Định nghĩa 4 (Sự hội tụ của tích vô hạn [1]).** Nếu dãy tích riêng $$(P_n)$$ có giới hạn là $$P$$ (có thể hữu hạn hoặc vô hạn) thì ta viết

$$\prod_{n=1}^{\infty} a_n = P.$$

Nếu $$P \in \mathbb{R} \setminus \{0\}$$ thì ta nói tích vô hạn $$\prod_{n=1}^{\infty} a_n$$ **hội tụ** về $$P$$. Trong các trường hợp còn lại, ta nói tích vô hạn $$\prod_{n=1}^{\infty} a_n$$ **phân kỳ**.

*Chú ý.* Trong định nghĩa trên, tình huống $$\lim_{n \to \infty} P_n = 0$$ không được liệt kê vào trường hợp tích vô hạn $$\prod_{n=1}^{\infty} a_n$$ hội tụ (về $$0$$), mục đích là để phù hợp với định nghĩa về sự hội tụ của chuỗi (Định nghĩa 2). Thật vậy, với mỗi $$n \ge 1$$ ta đặt $$P'_n = \prod_{k=1}^{n} \lvert a_k \rvert$$ và $$S'_n = \sum_{k=1}^{n} \ln \lvert a_k \rvert$$ (lưu ý $$a_k \ne 0, \forall k \in \mathbb{Z}^+$$). Khi đó

$$S'_n = \ln P'_n, \quad \forall n \ge 1.$$

Nói cách khác, tính hội tụ hay phân kỳ của dãy $$(S'_n)$$ phụ thuộc vào dãy $$(P'_n)$$.

Như vậy nếu $$\lim_{n \to \infty} P_n = P \ne 0$$ (tương ứng với $$\prod_{n=1}^{\infty} a_n$$ hội tụ) thì $$\lim_{n \to \infty} P'_n = \lvert P \rvert > 0$$, dẫn đến $$\lim_{n \to \infty} S'_n = \ln \lvert P \rvert \in \mathbb{R}$$, đồng nghĩa với việc chuỗi $$\sum_{n=1}^{\infty} \ln \lvert a_n \rvert$$ hội tụ theo Định nghĩa 2.

Còn đối với trường hợp $$\lim_{n \to \infty} P_n = 0$$, sẽ tương ứng với $$\lim_{n \to \infty} S'_n = -\infty$$, tức là chuỗi $$\sum_{n=1}^{\infty} \ln \lvert a_n \rvert$$ phân kỳ theo Định nghĩa 2. Vậy nên, sẽ là không "công bằng" nếu ta công nhận $$\prod_{n=1}^{\infty} a_n$$ hội tụ, trong khi "người bạn thân" $$\sum_{n=1}^{\infty} \ln \lvert a_n \rvert$$ lại phân kỳ!

Tương tự với Định lý 1, ta cũng có điều kiện cần để tích vô hạn $$\prod_{n=1}^{\infty} a_n$$ hội tụ.

**Định lý 10 (Điều kiện cần để tích vô hạn hội tụ).** Nếu tích vô hạn $$\prod_{n=1}^{\infty} a_n$$ hội tụ thì ta có $$\lim_{n \to \infty} a_n = 1$$. Nói cách khác, nếu $$(a_n)$$ không hội tụ về $$1$$ thì tích vô hạn $$\prod_{n=1}^{\infty} a_n$$ phân kỳ.

*Chứng minh.* Giả sử tích vô hạn $$\prod_{n=1}^{\infty} a_n$$ hội tụ về $$P$$, khi đó, theo Định nghĩa 4, ta có $$\lim_{n \to \infty} P_n = P \in \mathbb{R} \setminus \{0\}$$ nên tồn tại chỉ số $$N \in \mathbb{N}$$ sao cho $$P_n \ne 0, \forall n \ge N$$, suy ra $$a_n = \frac{P_{n+1}}{P_n}, \forall n \ge N$$ nên $$\lim_{n \to \infty} a_n = \lim_{n \to \infty} \frac{P_{n+1}}{P_n} = \frac{P}{P} = 1$$. $$\blacksquare$$

*Chú ý.* Kết quả trong định lý trên gợi ý cho ta một cách biểu diễn mới của tích vô hạn (sẽ được dùng xuyên suốt trong phần còn lại của bài viết này), đó là $$\prod_{n=1}^{\infty} (1 + b_n)$$.

Khi đó, theo Định lý 10, nếu tích vô hạn $$\prod_{n=1}^{\infty} (1 + b_n)$$ hội tụ thì ta có $$\lim_{n \to \infty} b_n = 0$$.

## 3. Mối liên hệ về sự hội tụ giữa chuỗi và tích vô hạn

**Định lý 11.** Cho $$(a_n)$$ là một dãy số thực thỏa mãn đồng thời hai điều kiện sau:

(i) $$a_n > -1, \forall n \in \mathbb{Z}^+$$;

(ii) Các phần tử $$a_n$$ cùng dấu với mọi $$n \in \mathbb{Z}^+$$.

Khi đó, chuỗi $$\sum_{n=1}^{\infty} a_n$$ và tích vô hạn $$\prod_{n=1}^{\infty} (1 + a_n)$$ cùng hội tụ hoặc cùng phân kỳ.

*Chứng minh.* Với mỗi $$n \in \mathbb{Z}^+$$, xét các dãy tổng riêng, tích riêng lần lượt là $$S_n = \sum_{k=1}^{n} a_k$$ và $$P_n = \prod_{k=1}^{n} (1 + a_k)$$ và xét hai trường hợp sau:

**Trường hợp 1.** $$a_n \ge 0, \forall n \in \mathbb{Z}^+$$.

Với mọi $$n \in \mathbb{Z}^+$$, vì $$a_n \ge 0$$ nên ta có đánh giá

$$P_n = \prod_{k=1}^{n} (1 + a_k) \ge 1 + \sum_{k=1}^{n} a_k > \sum_{k=1}^{n} a_k = S_n.$$

Mặt khác, với mọi $$n \in \mathbb{Z}^+$$, sử dụng điều kiện $$a_n \ge 0$$ và áp dụng bất đẳng thức quen thuộc $$1 + x \le e^x, \forall x \ge 0$$, ta thu được

$$P_n = \prod_{k=1}^{n} (1 + a_k) \le e^{a_1} \cdot e^{a_2} \cdots e^{a_n} = e^{a_1 + a_2 + \cdots + a_n} = e^{S_n}.$$

Suy ra

$$S_n < P_n \le e^{S_n}, \quad \forall n \in \mathbb{Z}^+.$$

Điều đó chứng tỏ $$(S_n)$$ bị chặn trên khi và chỉ khi $$(P_n)$$ bị chặn trên. Hơn nữa, từ $$a_n \ge 0, \forall n \in \mathbb{Z}^+$$, ta suy ra $$(S_n), (P_n)$$ là các dãy tăng và $$P_n \ge 1, \forall n \in \mathbb{Z}^+$$ nên ta thu được điều cần chứng minh.

**Trường hợp 2.** $$-1 < a_n < 0, \forall n \in \mathbb{Z}^+$$. Trong trường hợp này, $$(S_n)$$ và $$(P_n)$$ đều là các dãy giảm ngặt.

Tương tự Trường hợp 1, áp dụng bất đẳng thức $$1 + x < e^x$$, với $$-1 < x < 0$$, ta thu được đánh giá

$$0 < P_n < e^{S_n}, \quad \forall n \in \mathbb{Z}^+.$$

Nếu $$\sum_{n=1}^{\infty} a_n$$ phân kỳ thì $$(S_n)$$ phân kỳ, mà $$(S_n)$$ là dãy giảm nên $$\lim_{n \to \infty} S_n = -\infty$$, suy ra $$\lim_{n \to \infty} e^{S_n} = 0$$ nên $$(P_n)$$ có giới hạn là $$0$$, dẫn đến $$\prod_{n=1}^{\infty} (1 + a_n)$$ phân kỳ.

Bây giờ ta quan tâm trường hợp $$\sum_{n=1}^{\infty} a_n$$ hội tụ, và cần chứng minh dãy tích riêng $$(P_n)$$ hội tụ về một số thực khác $$0$$. Lưu ý rằng $$(P_n)$$ đã là dãy giảm ngặt nên chỉ cần chứng minh $$(P_n)$$ bị chặn dưới bởi một số dương nữa là được. Ta có thể xử lý theo 2 hướng sau:

*Cách 1:* Đầu tiên ta nhắc lại một bất đẳng thức quan trọng, có thể chứng minh dễ dàng bằng cách khảo sát hàm số:

$$x - \frac{x^2}{2} < \ln(1 + x), \quad \forall x \in (-1, 0).$$

Áp dụng bất đẳng thức trên, với mỗi $$n \ge 1$$ ta có:

$$\ln P_n = \sum_{k=1}^{n} \ln(1 + a_k) > \sum_{k=1}^{n} a_k - \sum_{k=1}^{n} \frac{a_k^2}{2} = S_n - \sum_{k=1}^{n} \frac{a_k^2}{2}. \qquad (1)$$

Chú ý rằng $$a_k < 0, \forall k \in \mathbb{Z}^+$$ nên $$a_i a_j > 0, \forall i, j \in \mathbb{Z}^+$$, dẫn đến là:

$$\sum_{k=1}^{n} \frac{a_k^2}{2} < \frac{\left(\sum_{k=1}^{n} a_k\right)^2}{2} = \frac{S_n^2}{2}.$$

Áp dụng đánh giá trên vào $$(1)$$ ta được:

$$\ln P_n > S_n - \frac{S_n^2}{2}, \quad \forall n \in \mathbb{Z}^+. \qquad (2)$$

Lại có chuỗi $$\sum_{n=1}^{\infty} a_n$$ hội tụ nên dãy $$(S_n)$$ có giới hạn hữu hạn, giả sử là $$S$$. Khi đó $$\lim_{n \to \infty} \left(S_n - \frac{S_n^2}{2}\right) = S - \frac{S^2}{2}$$, vì thế tồn tại số thực $$M$$ để mà:

$$S_n - \frac{S_n^2}{2} > M, \quad \forall n \in \mathbb{Z}^+.$$

Kết hợp với $$(2)$$ ta được:

$$P_n > e^M, \quad \forall n \in \mathbb{Z}^+.$$

Lại có dãy $$(P_n)$$ giảm ngặt nên nó có giới hạn hữu hạn $$P \ge e^M > 0$$. Vậy tích vô hạn $$\prod_{n=1}^{\infty} (1 + a_n)$$ hội tụ.

*Cách 2:* Do $$\sum_{n=1}^{\infty} a_n$$ hội tụ nên theo Tiêu chuẩn Cauchy (Định lý 3), tồn tại $$n_0 \in \mathbb{Z}^+$$ sao cho

$$\lvert S_n - S_{n_0} \rvert < \frac{1}{2}, \quad \forall n \ge n_0 + 1$$

$$\implies -\frac{1}{2} < \sum_{i=n_0+1}^{n} a_i < 0, \quad \forall n \ge n_0 + 1 \text{ (do } (S_n) \text{ giảm ngặt)}.$$

Do $$-1 < a_n < 0, \forall n \in \mathbb{Z}^+$$ nên $$P_n > 0, \forall n \in \mathbb{Z}^+$$. Ta sẽ chứng minh quy nạp rằng

$$\frac{P_n}{P_{n_0}} \ge 1 + \sum_{i=n_0+1}^{n} a_i, \quad \forall n \ge n_0 + 1.$$

Với $$n = n_0 + 1$$, ta có $$\frac{P_{n_0+1}}{P_{n_0}} = 1 + a_{n_0+1} = 1 + \sum_{i=n_0+1}^{n_0+1} a_i$$.

Giả sử $$\frac{P_{n_0+k}}{P_{n_0}} \ge 1 + \sum_{i=n_0+1}^{n_0+k} a_i$$, với $$k \in \mathbb{Z}^+$$. Khi đó

$$\begin{aligned}
\frac{P_{n_0+k+1}}{P_{n_0}} &= \frac{P_{n_0+k}}{P_{n_0}}(1 + a_{n_0+k+1}) \\
&\ge \left(1 + \sum_{i=n_0+1}^{n_0+k} a_i\right)(1 + a_{n_0+k+1}) \\
&= 1 + \sum_{i=n_0+1}^{n_0+k+1} a_i + a_{n_0+k+1} \sum_{i=n_0+1}^{n_0+k} a_i \\
&\ge 1 + \sum_{i=n_0+1}^{n_0+k+1} a_i.
\end{aligned}$$

Theo Nguyên lý quy nạp, ta suy ra

$$\frac{P_n}{P_{n_0}} \ge 1 + \sum_{i=n_0+1}^{n} a_i, \quad \forall n \ge n_0 + 1.$$

Do đó $$\frac{P_n}{P_{n_0}} > 1 - \frac{1}{2} = \frac{1}{2}, \forall n \ge n_0 + 1$$, dẫn đến $$P_n > \frac{P_{n_0}}{2}$$. $$\blacksquare$$

Trong thực hành, chúng ta thường sử dụng các hệ quả sau của định lý trên.

**Hệ quả 1.** Cho $$(a_n)$$ là một dãy số thực không âm. Khi đó, chuỗi $$\sum_{n=1}^{\infty} a_n$$ và tích vô hạn $$\prod_{n=1}^{\infty} (1 + a_n)$$ cùng hội tụ hoặc cùng phân kỳ.

**Hệ quả 2.** Cho $$(a_n)$$ là một dãy số thực không âm. Khi đó, chuỗi $$\sum_{n=1}^{\infty} a_n$$ và tích vô hạn $$\prod_{n=1}^{\infty} (1 - a_n)$$ cùng hội tụ hoặc cùng phân kỳ.

## 4. Các ví dụ minh họa

**Ví dụ 1 (Olympic Sinh viên 2023).** Cho dãy số $$(u_n)$$ xác định bởi

$$u_n = \prod_{k=1}^{n} \left(1 + \frac{1}{4^k}\right) = \left(1 + \frac{1}{4}\right)\left(1 + \frac{1}{4^2}\right)\cdots\left(1 + \frac{1}{4^n}\right), \quad \forall n \in \mathbb{Z}^+.$$

Chứng minh rằng dãy số $$(u_n)$$ hội tụ và xác định giới hạn của dãy số chính xác đến 1 chữ số sau dấu phẩy thập phân.

*Lời giải.* Vì $$0 < \frac{1}{4} < 1$$ nên theo Định lý 7, ta có $$\sum_{n=1}^{\infty} \frac{1}{4^n}$$ hội tụ.

Theo Hệ quả 1, ta có $$\prod_{n=1}^{\infty} \left(1 + \frac{1}{4^n}\right)$$ hội tụ, tức là $$(u_n)$$ hội tụ.

Áp dụng bất đẳng thức $$x - \frac{x^2}{2} \le \ln(1 + x) \le x, \forall x \ge 0$$, ta được

$$\sum_{k=1}^{n} \left(\frac{1}{4^k} - \frac{1}{2} \cdot \frac{1}{16^k}\right) \le \ln(u_n) = \sum_{k=1}^{n} \ln\left(1 + \frac{1}{4^k}\right) \le \sum_{k=1}^{n} \frac{1}{4^k}.$$

Cho $$n \to \infty$$ và chú ý rằng $$\sum_{n=1}^{\infty} \frac{1}{4^n} = \frac{\frac{1}{4}}{1 - \frac{1}{4}} = \frac{1}{3}$$ (theo Định lý 7), ta được

$$\frac{3}{10} \le \lim_{n \to \infty} u_n \le \frac{1}{3}.$$

Vậy giá trị xấp xỉ chính xác đến 1 chữ số sau dấu phẩy thập phân của giới hạn của dãy số $$(u_n)$$ là $$0,3$$. $$\square$$

**Ví dụ 2.** Cho dãy số $$(a_n)$$ xác định bởi công thức:

$$a_n = n - n \cos\left(\frac{\sqrt{2}}{n}\right), \quad \forall n \ge 1.$$

Với mỗi $$n \ge 1$$, đặt $$b_n = n! \prod_{k=1}^{n} a_k$$. Chứng minh dãy $$(b_n)$$ có giới hạn hữu hạn khác $$0$$.

*Lời giải.* Không khó để nhận ra rằng: $$b_n = \prod_{k=1}^{n} (k a_k), \forall n \ge 1$$. Yêu cầu bài toán tương đương với việc chứng minh tích vô hạn $$\prod_{n=1}^{\infty} (n a_n)$$ hội tụ. Viết lại:

$$\prod_{n=1}^{\infty} (n a_n) = \prod_{n=1}^{\infty} \left[n^2 \left(1 - \cos\left(\frac{\sqrt{2}}{n}\right)\right)\right] = \prod_{n=1}^{\infty} (1 - c_n),$$

ở đây $$c_n = 1 - n^2\left(1 - \cos\left(\frac{\sqrt{2}}{n}\right)\right), \forall n \ge 1$$. Áp dụng bất đẳng thức quen thuộc $$1 - \cos x < \frac{x^2}{2}, \forall x > 0$$, ta kiểm tra được $$c_n > 0, \forall n \ge 1$$. Thật vậy, ta có

$$c_n = 1 - n^2\left(1 - \cos\left(\frac{\sqrt{2}}{n}\right)\right) > 1 - n^2 \cdot \frac{\left(\frac{\sqrt{2}}{n}\right)^2}{2} = 0.$$

Như vậy, để áp dụng được Hệ quả 2, ta cần chứng minh chuỗi $$\sum_{n=1}^{\infty} c_n$$ hội tụ. Ta có:

$$\lim_{n \to \infty} \frac{c_n}{\frac{1}{n^2}} = \lim_{n \to \infty} \frac{n^2\left(\cos\left(\frac{\sqrt{2}}{n}\right) - 1\right) + 1}{\frac{1}{n^2}} = \lim_{n \to \infty} \frac{\cos\left(\frac{\sqrt{2}}{n}\right) - 1 + \frac{1}{n^2}}{\frac{1}{n^4}}. \qquad (1)$$

Sử dụng quy tắc L'Hospital, ta tính được:

$$\lim_{x \to 0} \frac{\cos x - 1 + \frac{x^2}{2}}{\frac{x^4}{4}} \stackrel{L}{=} \lim_{x \to 0} \frac{-\sin x + x}{x^3} \stackrel{L}{=} \lim_{x \to 0} \frac{-\cos x + 1}{3x^2} \stackrel{L}{=} \lim_{x \to 0} \frac{\sin x}{6x} = \frac{1}{6}.$$

Mặt khác $$\lim_{n \to \infty} \frac{\sqrt{2}}{n} = 0$$ nên ta có ngay: $$\lim_{n \to \infty} \frac{\cos\left(\frac{\sqrt{2}}{n}\right) - 1 + \frac{1}{n^2}}{\frac{1}{n^4}} = \frac{1}{6}$$. Vì lẽ đó, từ $$(1)$$ ta suy ra: $$\lim_{n \to \infty} \frac{c_n}{\frac{1}{n^2}} = \frac{1}{6} < 1$$.

Lại có chuỗi $$\sum_{n=1}^{\infty} \frac{1}{n^2}$$ hội tụ nên theo Tiêu chuẩn so sánh dạng giới hạn (Định lý 6), chuỗi $$\sum_{n=1}^{\infty} c_n$$ cũng hội tụ.

Do đó, bằng cách sử dụng Hệ quả 2, ta kết luận được tích $$\prod_{n=1}^{\infty} (n a_n)$$ hội tụ. Vậy dãy $$(b_n)$$ có giới hạn hữu hạn khác $$0$$. $$\square$$

**Ví dụ 3.** Cho dãy số $$(a_n)$$ xác định bởi

$$a_1 = \frac{2024}{2023}, \quad a_{n+1} = a_n + 2\sqrt{a_n} + \frac{n^2}{a_n}, \quad \forall n \ge 1.$$

Với mỗi $$n \in \mathbb{Z}^+$$, đặt $$b_n = \frac{(a_1 + 1)(a_2 + 1)\cdots(a_n + 1)}{a_1 a_2 \cdots a_n}, \forall n \in \mathbb{Z}^+$$. Chứng minh rằng $$(b_n)$$ có giới hạn hữu hạn.

*Lời giải.* Để ý rằng $$a_n > 0, \forall n \in \mathbb{Z}^+$$ và $$b_n = \prod_{k=1}^{n} \left(1 + \frac{1}{a_k}\right), \forall n \in \mathbb{Z}^+$$, từ đó, theo ý tưởng của Hệ quả 1, ta chỉ cần chứng minh $$\sum_{n=1}^{\infty} \frac{1}{a_n}$$ hội tụ.

Đầu tiên, ta chứng minh $$a_n > n^2, \forall n \in \mathbb{Z}^+$$ bằng quy nạp. Rõ ràng khẳng định này đúng với $$n = 1$$. Giả sử ta đã có $$a_n > n^2$$, với $$n \ge 1$$ nào đó. Khi đó

$$\begin{aligned}
a_{n+1} - (n+1)^2 &= (a_n - n^2) + 2(\sqrt{a_n} - n) + \left(\frac{n^2}{a_n} - 1\right) \\
&= (a_n - n^2)\left(1 + \frac{2}{\sqrt{a_n} + n} - \frac{1}{a_n}\right) \\
&= (a_n - n^2)\left(\frac{a_n - 1}{a_n} + \frac{2}{\sqrt{a_n} + n}\right) > 0
\end{aligned}$$

nên $$a_{n+1} > (n + 1)^2$$. Theo nguyên lý quy nạp, ta suy ra $$a_n > n^2, \forall n \in \mathbb{Z}^+$$. Từ đó ta có $$\sum_{k=1}^{n} \frac{1}{a_k} < \sum_{k=1}^{n} \frac{1}{k^2}, \forall n \in \mathbb{Z}^+$$, mà chuỗi $$\sum_{k=1}^{\infty} \frac{1}{k^2}$$ hội tụ theo Định lý 9 nên theo Tiêu chuẩn so sánh (Định lý 5), ta kết luận được chuỗi $$\sum_{n=1}^{\infty} \frac{1}{a_k}$$ hội tụ. Cuối cùng, áp dụng Hệ quả 1, ta suy ra $$(b_n)$$ hội tụ. $$\square$$

**Ví dụ 4 (VMO 2023).** Xét dãy số $$(a_n)$$ thỏa mãn: $$a_1 = \frac{1}{2}$$, $$0 \le a_n \le 1$$ với mọi $$n \ge 1$$ và

$$a_{n+1} = \sqrt[3]{3 a_{n+1} - a_n}, \quad \forall n \ge 1.$$

a) Chứng minh rằng dãy số $$(a_n)$$ xác định duy nhất và có giới hạn hữu hạn.

b) Cho dãy số $$(b_n)$$ xác định bởi:

$$b_n = (1 + 2a_1)(1 + 2^2 a_2)\dots(1 + 2^n a_n), \quad \forall n \ge 1.$$

Chứng minh rằng dãy số $$(b_n)$$ có giới hạn hữu hạn.

*Lời giải.*

a) Đặt $$c_n = \frac{a_n}{2}$$ với mọi $$n \ge 1$$ thì $$c_1 = \frac{1}{4}$$, $$0 \le c_n \le \frac{1}{2}$$ và

$$c_n = 3c_{n+1} - 4c_{n+1}^3, \quad \forall n \ge 1.$$

Đặt $$\alpha = \arcsin \frac{1}{4} \in \left[0, \frac{\pi}{6}\right]$$. Bằng quy nạp ta sẽ chứng minh rằng:

$$c_n = \sin \frac{\alpha}{3^{n-1}}, \quad \forall n \ge 1.$$

Hiển nhiên khẳng định trên đúng với $$n = 1$$. Giả sử ta đã có $$c_k = \sin \frac{\alpha}{3^{k-1}}$$ với $$k \ge 1$$ nào đó. Ta cần chứng minh: $$c_{k+1} = \sin \frac{\alpha}{3^k}$$.

Thật vậy, xét hàm số $$f(x) = 3x - 4x^3$$ với $$x \in \left[0, \frac{1}{2}\right]$$. Ta có $$f'(x) = 3(1 - 2x)(1 + 2x) > 0$$ với mọi $$x \in \left(0, \frac{1}{2}\right)$$ nên hàm $$f$$ đồng biến trên $$\left[0, \frac{1}{2}\right]$$. Lại có

$$f\left(\sin \frac{\alpha}{3^k}\right) = 3\sin \frac{\alpha}{3^k} - 4\sin^3 \frac{\alpha}{3^k} = \sin \frac{\alpha}{3^{k-1}} = c_k$$

nên $$\sin \frac{\alpha}{3^k}$$ chính là nghiệm duy nhất của phương trình $$f(x) = c_k$$. Mặt khác $$f(c_{k+1}) = c_k$$ nên:

$$c_{k+1} = \sin \frac{\alpha}{3^k}.$$

Vậy $$c_n = \sin \frac{\alpha}{3^{n-1}}, \forall n \ge 1$$, dẫn đến $$a_n = 2\sin \frac{\alpha}{3^{n-1}}, \forall n \ge 1$$.

Từ kết quả trên ta suy ra dãy $$(a_n)$$ được xác định duy nhất. Dễ dàng tính được $$\lim_{n \to \infty} a_n = 0$$.

b) Ta có $$b_n = \prod_{k=1}^{n} (1 + 2^k a_k), \forall n \ge 1$$. Theo Hệ quả 1, dãy $$(b_n)$$ có giới hạn hữu hạn khác $$0$$ khi và chỉ khi chuỗi $$\sum_{n=1}^{\infty} (2^n a_n)$$ hội tụ. Chú ý rằng:

$$\lim_{n \to \infty} \frac{2^{n+1} a_{n+1}}{2^n a_n} = \lim_{n \to \infty} \frac{2a_{n+1}}{3a_{n+1} - a_{n+1}^3} = \lim_{n \to \infty} \frac{2}{3 - a_{n+1}^2} = \frac{2}{3} < 1.$$

Vì thế theo Tiêu chuẩn D'Alembert (Định lý 8), chuỗi $$\sum_{n=1}^{\infty} 2^n a_n$$ hội tụ. Vậy dãy $$(b_n)$$ có giới hạn hữu hạn (khác $$0$$). $$\square$$

**Ví dụ 5 (Trải nghiệm VMO 2023).** Cho dãy số $$(x_n)$$ xác định bởi: $$x_1 = a < 0$$ và

$$x_{n+1} = 3 - \sqrt{9 - 6x_n}, \quad \forall n \ge 1.$$

a) Tính giới hạn $$\lim_{n \to \infty} (n x_n)$$.

b) Với mỗi số nguyên dương $$n$$, đặt $$y_n = \prod_{k=1}^{n} (1 + x_k^2)$$. Chứng minh rằng: dãy số $$(y_n)$$ hội tụ.

*Lời giải.*

a) Bằng quy nạp ta chứng minh được $$x_n < 0, \forall n \ge 1$$.

Ta viết lại giả thiết như sau:

$$x_{n+1} = \frac{6x_n}{3 + \sqrt{9 - 6x_n}}, \quad \forall n \ge 1.$$

Để ý $$\frac{6}{3 + \sqrt{9 - 6x_n}} < \frac{6}{3 + \sqrt{9}} = 1$$ nên $$\frac{x_{n+1}}{x_n} < 1, \forall n \ge 1$$. Mà $$x_n < 0$$ nên $$x_{n+1} > x_n, \forall n \ge 1$$. Hơn nữa dãy $$(x_n)$$ bị chặn trên bởi $$0$$ nên tồn tại $$L = \lim_{n \to \infty} x_n$$. Từ $$x_{n+1} = 3 - \sqrt{9 - 6x_n}, \forall n \ge 1$$, cho $$n \to \infty$$, ta được

$$L = \frac{6L}{3 + \sqrt{9 - 6L}} \iff L = 0.$$

Như vậy $$\lim_{n \to \infty} x_n = 0$$. Tiếp theo ta tính giới hạn $$\lim_{n \to \infty} \frac{1}{n x_n}$$, ta có:

$$\begin{aligned}
\lim_{n \to \infty} \left(\frac{1}{x_{n+1}} - \frac{1}{x_n}\right) &= \lim_{n \to \infty} \left(\frac{3 + \sqrt{9 - 6x_n}}{6x_n} - \frac{1}{x_n}\right) \\
&= \lim_{n \to \infty} \frac{\sqrt{9 - 6x_n} - 3}{6x_n} = \lim_{n \to \infty} \frac{-1}{\sqrt{9 - 6x_n} + 3} = -\frac{1}{6}.
\end{aligned}$$

Áp dụng bổ đề Cesaro - Stolz ta được:

$$\lim_{n \to \infty} \frac{1}{n x_n} = \lim_{n \to \infty} \frac{\frac{1}{x_n}}{n} = \lim_{n \to \infty} \left(\frac{1}{x_{n+1}} - \frac{1}{x_n}\right) = -\frac{1}{6}.$$

Suy ra: $$\lim_{n \to \infty} (n x_n) = -6$$.

b) Dựa vào Hệ quả 1, ta biết rằng dãy $$(y_n)$$ hội tụ khi và chỉ khi chuỗi $$\sum_{n=1}^{\infty} x_n^2$$ hội tụ. Hơn nữa đây là chuỗi số dương nên ta chỉ cần chứng minh dãy tổng riêng $$(S_n)$$ của chuỗi bị chặn trên là đủ (theo Định lý 2).

Do $$\lim_{n \to \infty} (n x_n) = -6$$ nên tồn tại số tự nhiên $$N$$ để $$\lvert n x_n + 6 \rvert < 1, \forall n \ge N$$. Như vậy, với mọi $$n \ge N$$ thì:

$$\lvert x_n \rvert = \frac{\lvert n x_n \rvert}{n} \le \frac{\lvert n x_n + 6 \rvert + \lvert -6 \rvert}{n} < \frac{7}{n}.$$

Từ đó, với mọi $$n > N$$ ta đều có:

$$S_n = \sum_{k=1}^{n} x_k^2 < \sum_{k=1}^{N-1} x_k^2 + \sum_{k=N}^{n} \left(\frac{7}{k}\right)^2 = \sum_{k=1}^{N-1} x_k^2 + 49 \sum_{k=N}^{n} \frac{1}{k^2}.$$

Chú ý rằng chuỗi $$\sum_{k=N}^{\infty} \frac{1}{k^2}$$ hội tụ theo định lý 9 nên tồn tại $$M > 0$$ sao cho $$\sum_{k=N}^{n} \frac{1}{k^2} < M$$ với mọi $$n > N$$. Từ đó $$S_n < \sum_{k=1}^{N-1} x_k^2 + 49M$$ với mọi $$n > N$$, tức là dãy $$(S_n)$$ bị chặn trên. Hơn nữa, $$\sum_{n=1}^{\infty} x_n^2$$ là chuỗi số không âm nên bài toán được giải quyết xong! $$\square$$

**Ví dụ 6.** Cho dãy số $$(u_n)$$ xác định bởi:

$$u_1 = 4 - \sqrt{6}, \quad u_2 = 4 - \sqrt{6 + \sqrt{6}}, \quad u_n = 4 - \underbrace{\sqrt{6 + \sqrt{6 + \cdots + \sqrt{6}}}}_{n \text{ dấu } \sqrt{\phantom{6}}}, \quad \forall n \in \mathbb{Z}^+.$$

Chứng minh rằng tích vô hạn $$\prod_{n=1}^{\infty} u_n$$ hội tụ.

*Lời giải.* Với mỗi $$n \in \mathbb{Z}^+$$, đặt $$v_n = u_n - 1 = 3 - \underbrace{\sqrt{6 + \sqrt{6 + \cdots + \sqrt{6}}}}_{n \text{ dấu } \sqrt{\phantom{6}}}$$. Theo Hệ quả 2, yêu cầu của bài toán tương đương với việc chứng minh chuỗi $$\sum_{n=1}^{\infty} v_n$$ hội tụ. Với mỗi $$n \in \mathbb{Z}^+$$, ta có:

$$\begin{aligned}
3 - v_{n+1} &= \underbrace{\sqrt{6 + \sqrt{6 + \cdots + \sqrt{6}}}}_{n+1 \text{ dấu } \sqrt{\phantom{6}}} \\
\implies (3 - v_{n+1})^2 - 6 &= \underbrace{\sqrt{6 + \sqrt{6 + \cdots + \sqrt{6}}}}_{n \text{ dấu } \sqrt{\phantom{6}}} = 3 - v_n.
\end{aligned}$$

Suy ra:

$$v_n = -v_{n+1}^2 + 6v_{n+1}, \quad \forall n \in \mathbb{Z}^+. \qquad (2)$$

Do $$\sqrt{6} < 3$$ nên bằng quy nạp, ta chứng minh được

$$\underbrace{\sqrt{6 + \sqrt{6 + \cdots + \sqrt{6}}}}_{n \text{ dấu } \sqrt{\phantom{6}}} < 3, \quad \forall n \in \mathbb{Z}^+.$$

Dẫn đến $$0 < v_n < 3, \forall n \in \mathbb{Z}^+$$. Và thế là ta có:

$$v_{n+1} - v_n = v_{n+1}^2 - 5v_{n+1} = v_{n+1}(v_{n+1} - 5) < 0.$$

Nói cách khác, $$(v_n)$$ là dãy giảm ngặt. Kết hợp với $$v_n > 0, \forall n \in \mathbb{Z}^+$$ ta suy ra dãy $$(v_n)$$ có giới hạn hữu hạn $$L \ge 0$$. Từ $$(2)$$ ta cho $$n \to \infty$$ thì được:

$$L = -L^2 + 6L \implies L = 0 \quad (\text{do } L \ge 0).$$

Như vậy $$\lim_{n \to \infty} v_n = 0$$, dẫn đến:

$$\lim_{n \to \infty} \frac{v_{n+1}}{v_n} = \lim_{n \to \infty} \frac{v_{n+1}}{-v_{n+1}^2 + 6v_{n+1}} = \lim_{n \to \infty} \frac{1}{6 - v_{n+1}} = \frac{1}{6} < 1.$$

Vì vậy, chuỗi $$\sum_{n=1}^{\infty} v_n$$ hội tụ theo Tiêu chuẩn D'Alembert (Định lý 8). Nói tóm lại, tích vô hạn $$\prod_{n=1}^{\infty} u_n$$ hội tụ. $$\square$$

Ở các ví dụ trên, ta đã sử dụng Định lý 11 cùng các hệ quả để chuyển việc khảo sát sự hội tụ của tích vô hạn phức tạp về khảo sát sự hội tụ của chuỗi số. Ngược lại, đối với các bài toán mà việc khảo sát sự hội tụ của chuỗi số quá phức tạp, một ý tưởng mà ta có thể nghĩ đến là đưa về tích vô hạn. Bài toán sau là một ví dụ minh họa cho ý tưởng đó.

**Ví dụ 7 (Trải nghiệm VMO 2023).** Cho dãy số thực dương $$(a_n)$$ thỏa mãn điều kiện $$\lim_{n \to \infty} a_n = 0$$.

a) Chứng minh rằng $$(a_n)$$ chứa vô số các số hạng cực đại bên phải, tức là số hạng mà không nhỏ hơn tất cả số hạng bên phải nó.

b) Với mọi $$n \in \mathbb{Z}^+$$, đặt

$$S_n = \left\lvert 1 - \frac{a_2}{a_1} \right\rvert + \left\lvert 1 - \frac{a_3}{a_2} \right\rvert + \cdots + \left\lvert 1 - \frac{a_{n+1}}{a_n} \right\rvert.$$

Chứng minh rằng dãy số $$(S_n)$$ không bị chặn trên.

*Lời giải.*

a) Giả sử $$(a_n)$$ chỉ chứa hữu hạn số hạng cực đại bên phải, khi đó, tồn tại $$n_1 \in \mathbb{Z}^+$$ sao cho $$a_n$$ không là số hạng cực đại bên phải với mọi $$n \ge n_1$$.

Vì $$a_{n_1}$$ không là số hạng cực đại bên phải nên tồn tại $$n_2 > n_1$$ sao cho $$a_{n_2} > a_{n_1}$$.

Vì $$n_2 > n_1$$ nên $$a_{n_2}$$ không là số hạng cực đại bên phải, suy ra tồn tại $$n_3 > n_2$$ sao cho $$a_{n_3} > a_{n_2}$$.

Tiếp tục như vậy, ta xây dựng được dãy con tăng ngặt $$(a_{n_k})_{k \in \mathbb{Z}^+}$$ của $$(a_n)_{n \in \mathbb{Z}^+}$$.

Từ đó, ta có $$a_{n_k} > a_{n_1} > 0, \forall k \in \mathbb{Z}^+$$ nên $$(a_{n_k})_{k \in \mathbb{Z}^+}$$ không thể hội tụ về $$0$$, điều này mâu thuẫn với $$\lim_{n \to \infty} a_n = 0$$.

Vậy điều giả sử là sai nên $$(a_n)$$ chứa vô số các số hạng cực đại bên phải.

b) Giả sử dãy $$(S_n)$$ bị chặn trên. Chú ý rằng $$(S_n)$$ là dãy tổng riêng của chuỗi số không âm $$\sum_{n=1}^{\infty} \left\lvert 1 - \frac{a_{n+1}}{a_n} \right\rvert$$ nên theo Định lý 1 (và Định lý 2), ta có chuỗi $$\sum_{n=1}^{\infty} \left\lvert 1 - \frac{a_{n+1}}{a_n} \right\rvert$$ hội tụ và theo Hệ quả 2, ta suy ra tích vô hạn $$\prod_{n=1}^{\infty} \left(1 - \left\lvert 1 - \frac{a_{n+1}}{a_n} \right\rvert\right)$$ hội tụ.

Do chuỗi $$\sum_{n=1}^{\infty} \left\lvert 1 - \frac{a_{n+1}}{a_n} \right\rvert$$ hội tụ nên theo Định lý 1, ta có $$\lim_{n \to \infty} \left\lvert 1 - \frac{a_{n+1}}{a_n} \right\rvert = 0$$.

Suy ra tồn tại $$N \in \mathbb{Z}^+$$ sao cho

$$\left\lvert 1 - \frac{a_{n+1}}{a_n} \right\rvert < 1, \quad \forall n \ge N.$$

Xét dãy tích riêng $$P_n = \prod_{k=1}^{n} \left(1 - \left\lvert 1 - \frac{a_{k+1}}{a_k} \right\rvert\right), n \in \mathbb{Z}^+$$, ta có

$$\begin{aligned}
0 \le \frac{P_n}{P_{N-1}} &= \prod_{k=N}^{n} \left(1 - \left\lvert 1 - \frac{a_{k+1}}{a_k} \right\rvert\right) \\
&\le \prod_{k=N}^{n} \left\lvert 1 - \left(1 - \frac{a_{k+1}}{a_k}\right) \right\rvert \quad (\text{áp dụng BĐT } \lvert x \rvert - \lvert y \rvert \le \lvert x - y \rvert) \\
&= \prod_{k=N}^{n} \frac{a_{k+1}}{a_k} \\
&= \frac{a_{n+1}}{a_N}, \quad \forall n \ge N.
\end{aligned}$$

Lại có $$\lim_{n \to \infty} \frac{a_{n+1}}{a_N} = 0$$ nên theo nguyên lý kẹp, ta kết luận được $$\lim_{n \to \infty} \frac{P_n}{P_{N-1}} = 0$$ hay $$\lim_{n \to \infty} P_n = 0$$, dẫn đến tích vô hạn $$\prod_{n=1}^{\infty} \left(1 - \left\lvert 1 - \frac{a_{n+1}}{a_n} \right\rvert\right)$$ không hội tụ, mâu thuẫn.

Vậy điều giả sử là sai, suy ra $$(S_n)$$ không bị chặn trên. $$\square$$

## 5. Bài tập rèn luyện

**Bài 1.** Tích vô hạn $$\prod_{n=1}^{\infty} n \sin\left(\frac{1}{n}\right)$$ hội tụ hay phân kỳ?

**Bài 2.** Cho dãy số thực $$(x_n)$$ xác định bởi $$x_1 \in \left(0; \frac{1}{2}\right)$$ và

$$x_{n+1} = 3x_n^2 - 2n x_n^3, \quad \forall n \in \mathbb{Z}^+.$$

Với mỗi $$n \in \mathbb{Z}^+$$, đặt $$y_n = \prod_{k=1}^{n} (1 + k x_k)$$. Chứng minh rằng dãy $$(y_n)$$ hội tụ.

**Bài 3 (Đà Nẵng TST 2024-2025).** Cho dãy số $$(x_n)$$ được xác định như sau: $$x_1 = 2024$$ và

$$x_{n+1} = \frac{2x_n}{2 + x_n^2}, \quad \forall n \in \mathbb{Z}^+.$$

(a) Tìm $$\lim_{n \to +\infty} (n x_n^2)$$.

(b) Chứng minh rằng dãy $$(y_n)$$ xác định bởi: $$y_n = (1 + x_1^4)(1 + x_2^4)\cdots(1 + x_n^4), \forall n \in \mathbb{Z}^+$$ hội tụ.

**Bài 4 (Hà Nam TST 2023-2024).** Cho dãy số $$(x_n)$$ được xác định như sau: $$x_0 = -2$$ và

$$x_{n+1} = \frac{1 - \sqrt{1 - 4x_n}}{2}, \quad \forall n \in \mathbb{N}.$$

Với mỗi $$n \in \mathbb{N}$$, đặt $$y_n = (1 + x_0^2)(1 + x_1^2)\cdots(1 + x_n^2)$$. Chứng minh rằng dãy $$(y_n)$$ có giới hạn hữu hạn.

**Bài 5.** Cho dãy số thực dương $$(x_n)$$ được xác định như sau:

$$(x_n) : \begin{cases} x_0 = 1 \\ x_n = 2 + \sqrt{x_{n-1}} - 2\sqrt{1 + \sqrt{x_{n-1}}}, & \forall n \in \mathbb{N}^*. \end{cases}$$

Với mỗi $$n \ge 1$$, đặt $$y_n = \prod_{k=1}^{n} (1 + x_k 2^k)$$. Chứng minh rằng dãy $$(y_n)$$ có giới hạn hữu hạn và $$\lim_{n \to \infty} y_n < 2$$.

## Tài liệu

[1] Charles H. C. Little, Kee L. Teo, Bruce van Brunt (2022), *An Introduction to Infinite Products*, Springer.

[2] Trần Trí Dũng (2020), *Giáo trình Giải tích hàm một biến*, Trường Đại học Sư phạm Thành phố Hồ Chí Minh, Lưu hành nội bộ.

[3] Nhóm Facebook *Hướng tới Olympic Toán VN*. `https://www.facebook.com/groups/vmo.tst/`.
