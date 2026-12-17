---
layout: epsilon_article
issue_slug: "so-16"
slug: "07-dang-thuc-to-hop-qua-cac-bai-toan-olympic"
section: "Toán học & Olympic"
title: "Đẳng thức tổ hợp qua các bài toán Olympic"
author: "Trịnh Đào Chiến"
pages: "48–70"
year: 2019
lang: vi
permalink: /epsilon/so-16/dang-thuc-to-hop-qua-cac-bai-toan-olympic/
---

*Trịnh Đào Chiến*

## Giới thiệu

Trong một số bài toán Olympic, đôi khi việc biểu diễn và tính toán liên quan đến các số tổ hợp đóng một vai trò quan trọng để tiếp tục hoàn thiện lời giải, sau khi đã có một định hướng đúng. Nhân việc trả lời thắc mắc của một số bạn học sinh về vài đoạn biến đổi của các đẳng thức tổ hợp trong tài liệu [1] do tôi giới thiệu, bài viết này cũng rất tự nhiên được hình thành. Nội dung chủ yếu đề cập đến vai trò của những đẳng thức tổ hợp qua một số bài toán Olympic, như là sự tiếp nối để chi tiết hóa nội dung của tài liệu nêu trên mà tôi rất thích bởi hệ thống bài toán khá phong phú về Công thức nội suy Lagrange.

## 1. Các biểu diễn và tính toán liên quan đến số tổ hợp

### 1.1. Biểu diễn một tích qua số tổ hợp

**Bài toán 1.** Giả sử $$n$$ là số nguyên dương, $$n \geqslant 2$$, xác định trước. Với mỗi $$k \in \{1, 2, \dots, n\}$$, hãy biểu diễn tích sau qua số tổ hợp

$$\prod_{i=1, i\neq k}^n \frac{1}{k - i}.$$

*Giải.* Với mỗi $$k \in \{1, 2, \dots, n\}$$, ta có

$$\begin{aligned}
\prod_{i=1, i\neq k}^n \frac{1}{k - i} &= \frac{1}{(k - 1)(k - 2)\cdots 2 \cdot 1 \cdot (-1)(-2)\cdots (-(n - k - 1))(-(n - k))} \\
&= \frac{1}{(k - 1)!(-1)^{n-k}(n - k)!} = (-1)^{n-k} \cdot \frac{1}{(k - 1)!(n - k)!} = (-1)^{n-k} \cdot \frac{k \cdot n!}{k \cdot n!(k - 1)!(n - k)!} \\
&= \frac{1}{n!} \cdot (-1)^{n-k} \cdot k \cdot \frac{n!}{k!(n - k)!} = \frac{1}{n!} \cdot (-1)^{n-k} \cdot k \cdot C_n^k.
\end{aligned}$$

Ta có biểu diễn sau:

**Đẳng thức 1.**

$$\prod_{i=1, i\neq k}^n \frac{1}{k - i} = \frac{1}{n!} \cdot (-1)^{n-k} \cdot k \cdot C_n^k.$$

**Bài toán 2.** Giả sử $$n$$ là số nguyên dương, $$n \geqslant 1$$, xác định trước. Với mỗi $$k \in \{0, 1, 2, \dots, n\}$$, hãy biểu diễn tích sau qua số tổ hợp

$$\prod_{i=0, i\neq k}^n \frac{1}{k - i}.$$

*Giải.* Với mỗi $$k \in \{0, 1, 2, \dots, n\}$$, ta có

$$\begin{aligned}
\prod_{i=0, i\neq k}^n \frac{1}{k - i} &= \frac{1}{k(k - 1)(k - 2)\cdots 2 \cdot 1 \cdot (-1)(-2)\cdots (-(n - k - 1))(-(n - k))} \\
&= \frac{1}{k!(-1)^{n-k}(n - k)!} = (-1)^{n-k} \cdot \frac{1}{k!(n - k)!} \\
&= \frac{1}{n!} \cdot (-1)^{n-k} \cdot \frac{n!}{k!(n - k)!} = \frac{1}{n!} \cdot (-1)^{n-k} \cdot C_n^k.
\end{aligned}$$

Ta có biểu diễn sau:

**Đẳng thức 2.**

$$\prod_{i=0, i\neq k}^n \frac{1}{k - i} = \frac{1}{n!} \cdot (-1)^{n-k} \cdot C_n^k.$$

**Bài toán 3.** Giả sử $$n$$ là số nguyên dương, $$n \geqslant 2$$, xác định trước. Với mỗi $$k \in \{1, 2, \dots, n\}$$, hãy biểu diễn tích sau qua số tổ hợp

$$\prod_{i=1, i\neq k}^n \frac{(n + 1) - i}{k - i}.$$

*Giải.* Với mỗi $$k \in \{1, 2, \dots, n\}$$, ta có

$$\begin{aligned}
\prod_{i=1, i\neq k}^n \frac{(n + 1) - i}{k - i} &= \frac{n(n - 1)\cdots (n - k + 2) \cdot (n - k)\cdots 2 \cdot 1}{(k - 1)(k - 2)\cdots 2 \cdot 1 \cdot (-1)(-2)\cdots (-(n - k - 1))(-(n - k))} \\
&= \frac{\left(\frac{n!}{n - k + 1}\right)}{(k - 1)!(-1)^{n-k}(n - k)!} = (-1)^{n-k}\frac{n!}{(k - 1)!(n - k)!(n - k + 1)} \\
&= (-1)^{n-k}\frac{n!}{(k - 1)!(n - k + 1)!} = (-1)^{n-k} C_n^{k-1}.
\end{aligned}$$

Ta có biểu diễn sau:

**Đẳng thức 3.**

$$\prod_{i=1, i\neq k}^n \frac{(n + 1) - i}{k - i} = (-1)^{n-k} C_n^{k-1}.$$

**Bài toán 4.** Giả sử $$n$$ là số nguyên dương xác định trước. Với mỗi $$k \in \{0, 1, 2, \dots, n\}$$, hãy biểu diễn tích sau qua số tổ hợp

$$\prod_{i=0, i\neq k}^n \frac{(n + 1) - i}{k - i}.$$

*Giải.* Với mỗi $$k \in \{0, 1, 2, \dots, n\}$$, ta có

$$\begin{aligned}
\prod_{i=0, i\neq k}^n \frac{(n + 1) - i}{k - i} &= \frac{(n + 1)n\cdots (n - k + 2) \cdot (n - k)\cdots 2 \cdot 1}{k(k - 1)\cdots 1 \cdot (-1)(-2)\cdots (-(n - k))} \\
&= \frac{\left(\frac{(n + 1)!}{n - k + 1}\right)}{k!(-1)^{n-k}(n - k)!} = (-1)^{n-k}\frac{(n + 1)!}{k!(n - k)!(n - k + 1)} \\
&= (-1)^{n-k}\frac{(n + 1)!}{k!(n - k + 1)!} = (-1)^{n-k} C_{n+1}^k.
\end{aligned}$$

Ta có biểu diễn sau:

**Đẳng thức 4.**

$$\prod_{i=0, i\neq k}^n \frac{(n + 1) - i}{k - i} = (-1)^{n-k} C_{n+1}^k.$$

### 1.2. Khai triển nhị thức Newton và các hệ quả

Ta đã biết đẳng thức khai triển nhị thức Newton sau:

**Đẳng thức 5.**

$$(a + b)^n = \sum_{k=0}^n C_n^k \cdot a^{n-k} \cdot b^k.$$

Với $$a = 1$$, ta có hệ quả sau:

**Đẳng thức 6.**

$$\sum_{k=0}^n C_n^k \cdot b^k = (1 + b)^n.$$

Đẳng thức trên là cơ sở để giải một số bài toán tính tổng sau:

**Bài toán 5.** Tính $$\sum_{k=0}^n C_{n+1}^k \cdot b^k$$.

*Giải.*

$$\begin{aligned}
\sum_{k=0}^{n+1} C_{n+1}^k \cdot b^k &= \sum_{k=0}^n C_{n+1}^k \cdot b^k + C_{n+1}^{n+1} \cdot b^{n+1} \\
\implies (1 + b)^{n+1} &= \sum_{k=0}^n C_{n+1}^k \cdot b^k + 1 \cdot b^{n+1} \\
\implies \sum_{k=0}^n C_{n+1}^k \cdot b^k &= (1 + b)^{n+1} - b^{n+1}.
\end{aligned}$$

Ta có kết quả sau:

**Đẳng thức 7.**

$$\sum_{k=0}^n C_{n+1}^k \cdot b^k = (1 + b)^{n+1} - b^{n+1}.$$

**Bài toán 6.** Tính $$\sum_{k=0}^n C_{n+2}^k \cdot b^k$$.

*Giải.*

$$\begin{aligned}
\sum_{k=0}^{n+2} C_{n+2}^k \cdot b^k &= \sum_{k=0}^n C_{n+2}^k \cdot b^k + C_{n+2}^{n+1} \cdot b^{n+1} + C_{n+2}^{n+2} \cdot b^{n+2} \\
\implies (1 + b)^{n+2} &= \sum_{k=0}^n C_{n+2}^k \cdot b^k + (n + 2) \cdot b^{n+1} + 1 \cdot b^{n+2} \\
\implies \sum_{k=0}^n C_{n+2}^k \cdot b^k &= (1 + b)^{n+2} - b^{n+2} - (n + 2)b^{n+1}.
\end{aligned}$$

Ta có kết quả sau:

**Đẳng thức 8.**

$$\sum_{k=0}^n C_{n+2}^k \cdot b^k = (1 + b)^{n+2} - b^{n+2} - (n + 2)b^{n+1}.$$

**Bài toán 7.** Tính $$\sum_{k=0}^n C_{n+1}^{k+1} \cdot b^k$$.

*Giải.* Với $$b \neq 0$$, ta có

$$\begin{aligned}
\sum_{k=0}^n C_{n+1}^{k+1} \cdot b^k &= \frac{1}{b} \cdot \sum_{k=0}^n C_{n+1}^{k+1} \cdot b^{k+1} \\
&= \frac{1}{b}\left(C_{n+1}^1 \cdot b^1 + C_{n+1}^2 \cdot b^2 + \dots + C_{n+1}^n \cdot b^n + C_{n+1}^{n+1} \cdot b^{n+1}\right) \\
&= \frac{1}{b}\left(C_{n+1}^0 \cdot b^0 + C_{n+1}^1 \cdot b^1 + C_{n+1}^2 \cdot b^2 + \dots + C_{n+1}^n \cdot b^n + C_{n+1}^{n+1} \cdot b^{n+1} - C_{n+1}^0 \cdot b^0\right) \\
&= \frac{1}{b}\left(\left(C_{n+1}^0 \cdot b^0 + C_{n+1}^1 \cdot b^1 + \dots + C_{n+1}^n \cdot b^n + C_{n+1}^{n+1} \cdot b^{n+1}\right) - \left(C_{n+1}^0 \cdot b^0\right)\right) \\
&= \frac{1}{b}\left(\sum_{k=0}^n C_{n+1}^k \cdot b^k + 1 \cdot b^{n+1} - 1 \cdot 1\right) = \frac{1}{b}\left((1 + b)^{n+1} - b^{n+1} + b^{n+1} - 1\right) \\
&= \frac{1}{b}\left((1 + b)^{n+1} - 1\right).
\end{aligned}$$

Ta có kết quả sau:

**Đẳng thức 9.**

$$\sum_{k=0}^n C_{n+1}^{k+1} \cdot b^k = \frac{1}{b}\left((1 + b)^{n+1} - 1\right).$$

**Bài toán 8.** Tính $$\sum_{k=1}^{n+1} C_{n+1}^{k-1} \cdot b^k$$.

*Giải.*

$$\begin{aligned}
\sum_{k=1}^{n+1} C_{n+1}^{k-1} \cdot b^k &= C_{n+1}^0 \cdot b + C_{n+1}^1 \cdot b^2 + \dots + C_{n+1}^{n-1} \cdot b^n + C_{n+1}^n \cdot b^{n+1} \\
&= b\left(C_{n+1}^0 \cdot b^0 + C_{n+1}^1 \cdot b^1 + \dots + C_{n+1}^{n-1} \cdot b^{n-1} + C_{n+1}^n \cdot b^n\right) \\
&= b\left(\left(C_{n+1}^0 \cdot b^0 + C_{n+1}^1 \cdot b^1 + \dots + C_{n+1}^{n-1} \cdot b^{n-1} + C_{n+1}^n \cdot b^n + C_{n+1}^{n+1} \cdot b^{n+1}\right) - C_{n+1}^{n+1} \cdot b^{n+1}\right) \\
&= b\left(\sum_{k=0}^{n+1} C_{n+1}^k \cdot b^k - 1 \cdot b^{n+1}\right) = b\left((1 + b)^{n+1} - b^{n+1}\right).
\end{aligned}$$

Ta có kết quả sau:

**Đẳng thức 10.**

$$\sum_{k=1}^{n+1} C_{n+1}^{k-1} \cdot b^k = b\left((1 + b)^{n+1} - b^{n+1}\right).$$

**Bài toán 9.** Tính $$\sum_{k=1}^{n+1} C_{n+2}^k \cdot b^k$$.

*Giải.*

$$\begin{aligned}
\sum_{k=1}^{n+1} C_{n+2}^k \cdot b^k &= C_{n+2}^1 \cdot b^1 + C_{n+2}^2 \cdot b^2 + \dots + C_{n+2}^n \cdot b^n + C_{n+2}^{n+1} \cdot b^{n+1} \\
&= \left(C_{n+2}^0 \cdot b^0 + C_{n+2}^1 \cdot b^1 + \dots + C_{n+2}^{n+1} \cdot b^{n+1} + C_{n+2}^{n+2} \cdot b^{n+2}\right) - C_{n+2}^{n+2} \cdot b^{n+2} - C_{n+2}^0 \cdot b^0 \\
&= (1 + b)^{n+2} - b^{n+2} - 1.
\end{aligned}$$

Ta có kết quả sau:

**Đẳng thức 11.**

$$\sum_{k=1}^{n+1} C_{n+2}^k \cdot b^k = (1 + b)^{n+2} - b^{n+2} - 1.$$

**Bài toán 10.** Tính $$\sum_{k=1}^n C_{n+2}^k \cdot b^k$$.

*Giải.* Bởi Đẳng thức 11, ta có

$$\begin{aligned}
(1 + b)^{n+2} - b^{n+2} - 1 &= \sum_{k=1}^{n+1} C_{n+2}^k \cdot b^k \\
&= \sum_{k=1}^n C_{n+2}^k \cdot b^k + C_{n+2}^{n+1} \cdot b^{n+1} = \sum_{k=1}^n C_{n+2}^k \cdot b^k + (n + 2) \cdot b^{n+1} \\
\implies \sum_{k=1}^n C_{n+2}^k \cdot b^k &= (1 + b)^{n+2} - b^{n+2} - (n + 2) \cdot b^{n+1} - 1.
\end{aligned}$$

Ta có kết quả sau:

**Đẳng thức 12.**

$$\sum_{k=1}^n C_{n+2}^k \cdot b^k = (1 + b)^{n+2} - b^{n+2} - (n + 2) \cdot b^{n+1} - 1.$$

**Bài toán 11.** Tính $$\sum_{k=0}^n \left((-1)^{n-k} \cdot C_n^k \cdot k^{n+1}\right)$$.

*Giải.* Sử dụng Công thức nội suy Lagrange cho đa thức

$$P(x) = x^{n+1} - x(x - 1)(x - 2)\cdots (x - n)$$

có bậc không vượt quá $$n$$, với các mốc nội suy $$x_0 = 0, x_1 = 1, x_2 = 2, \dots, x_n = n$$, ta được

$$P(x) = \sum_{k=0}^n \left(P(x_k) \cdot \prod_{i=0, i\neq k}^n \frac{x - i}{k - i}\right) = \sum_{k=0}^n \left(P(k) \cdot \prod_{i=0, i\neq k}^n \frac{x - i}{k - i}\right) = \sum_{k=0}^n \left(k^{n+1} \cdot \prod_{i=0, i\neq k}^n \frac{x - i}{k - i}\right).$$

Hệ số của $$x^n$$ ở vế trái là $$\frac{n(n + 1)}{2}$$. Hệ số của $$x^n$$ ở vế phải là

$$\begin{aligned}
\sum_{k=0}^n \frac{k^{n+1}}{\prod_{i=0, i\neq k}^n (k - i)} &= \sum_{k=0}^n \frac{k^{n+1}}{k(k - 1)\cdots 2 \cdot 1 \cdot (-1)(-2)\cdots (-(n - k))} \\
&= \sum_{k=0}^n \frac{k^{n+1}}{k! \cdot (-1)^{n-k} \cdot (n - k)!} = \frac{1}{n!} \cdot \sum_{k=0}^n (-1)^{n-k} \cdot \frac{n!}{k!(n - k)!} \cdot k^{n+1} \\
&= \frac{1}{n!} \cdot \sum_{k=0}^n \left((-1)^{n-k} \cdot C_n^k \cdot k^{n+1}\right).
\end{aligned}$$

Đồng nhất hệ số của $$x^n$$ ở hai vế, ta có kết quả sau:

**Đẳng thức 13.**

$$\sum_{k=0}^n \left((-1)^{n-k} \cdot C_n^k \cdot k^{n+1}\right) = \frac{n \cdot (n + 1)!}{2}.$$

**Bài toán 12.** Cho số nguyên dương $$n$$ và số thực $$a$$. Tính $$\sum_{k=0}^n \left((-1)^k \cdot C_n^k \cdot (a - k)^n\right)$$.

*Giải.* Áp dụng Công thức nội suy Lagrange cho đa thức $$P(x) = x^n$$ với $$n + 1$$ mốc nội suy $$x_k = a - k, \; k = 0, 1, 2, \dots, n$$, ta có

$$x^n = \sum_{k=0}^n \left(P(x_k) \cdot \prod_{i=0, i\neq k}^n \frac{x - x_i}{x_k - x_i}\right) = \sum_{k=0}^n \left((x_k)^n \cdot \prod_{i=0, i\neq k}^n \frac{x - x_i}{x_k - x_i}\right) = \sum_{k=0}^n \left((a - k)^n \cdot \prod_{i=0, i\neq k}^n \frac{x - a + i}{-(k - i)}\right).$$

Đồng nhất hệ số của $$x^n$$ ở hai vế, ta được

$$\begin{aligned}
1 &= \sum_{k=0}^n \left((a - k)^n \cdot \prod_{i=0, i\neq k}^n \frac{1}{-(k - i)}\right) \\
&= \sum_{k=0}^n (a - k)^n \cdot \frac{1}{(-k)(-(k - 1))\cdots (-2)(-1) \cdot 1 \cdot 2 \cdots (n - k - 1)(n - k)} \\
&= \sum_{k=0}^n (a - k)^n \cdot \frac{1}{(-1)^k k!(n - k)!} = \sum_{k=0}^n (-1)^k \cdot \frac{1}{k!(n - k)!} \cdot (a - k)^n \\
&= \sum_{k=0}^n (-1)^k \cdot \frac{1}{n!} \cdot \frac{n!}{k!(n - k)!} \cdot (a - k)^n = \frac{1}{n!} \cdot \sum_{k=0}^n \left((-1)^k \cdot C_n^k \cdot (a - k)^n\right).
\end{aligned}$$

Suy ra $$\sum_{k=0}^n \left((-1)^k \cdot C_n^k \cdot (a - k)^n\right) = n!$$. Vậy, ta có kết quả sau:

**Đẳng thức 14.**

$$\sum_{k=0}^n \left((-1)^k \cdot C_n^k \cdot (a - k)^n\right) = n!.$$

Chẳng hạn:

- Với $$n = 2$$, ta có đồng nhất thức $$\sum_{k=0}^2 \left((-1)^k \cdot C_2^k \cdot (a - k)^2\right) = 2!$$, hay $$a^2 - 2(a - 1)^2 + (a - 2)^2 = 2$$.
- Với $$n = 3$$, ta có đồng nhất thức $$\sum_{k=0}^3 \left((-1)^k \cdot C_3^k \cdot (a - k)^3\right) = 3!$$, hay $$a^3 - 3(a - 1)^3 + 3(a - 2)^3 - (a - 3)^3 = 6$$.

**Bài toán 13.** Giả sử $$n$$ là số nguyên dương xác định trước và $$m$$ là số nguyên tùy ý thỏa mãn $$1 \leqslant m \leqslant n$$. Đặt

$$R_n^m := \sum_{k=0}^m (m - k)^n \cdot (-1)^k \cdot C_{n+1}^k.$$

Chứng minh rằng $$R_n^{n-m+1} = R_n^m$$.

*Giải.* Vì các biểu diễn $$R_n^m$$ và $$R_n^{n-m+1}$$ khá phức tạp, nên để dễ hiểu nội dung bài toán, ta thử minh họa nó. Chẳng hạn với $$m = 3, n = 4$$, ta có

$$R_n^m = R_4^3 = \sum_{k=0}^3 (3 - k)^4 \cdot (-1)^k \cdot C_5^k = 3^4 \cdot C_5^0 - 2^4 \cdot C_5^1 + 1^4 \cdot C_5^2 = 81 \cdot 1 - 16 \cdot 5 + 1 \cdot 10 = 11.$$

$$R_n^{n-m+1} = R_4^2 = \sum_{k=0}^2 (2 - k)^4 \cdot (-1)^k \cdot C_5^k = 2^4 \cdot C_5^0 - 1^4 \cdot C_5^1 = 16 \cdot 1 - 1 \cdot 5 = 11.$$

Vậy $$R_n^{n-m+1} = R_n^m$$.

Bây giờ, ta trở lại bài toán.

$$R_n^{n-m+1} = \sum_{k=0}^{n-m+1} ((n + 1 - k) - m)^n \cdot (-1)^k \cdot C_{n+1}^k = \sum_{k=0}^{n-m+1} ((n + 1 - k) - m)^n \cdot (-1)^k \cdot C_{n+1}^{n+1-k}.$$

Đặt $$i = n + 1 - k$$. Với $$k = 0$$, thì $$i = n + 1$$. Với $$k = n - m + 1$$ thì $$i = m < n + 1$$. Khi đó

$$\begin{aligned}
R_n^{n-m+1} &= -\sum_{i=m}^{n+1} (i - m)^n \cdot (-1)^{n+1-i} \cdot C_{n+1}^i \\
&= -\sum_{i=m}^{n+1} (-(m - i))^n \cdot (-1)^{n+1-i} \cdot C_{n+1}^i = -\sum_{i=m}^{n+1} (-1)^n \cdot (m - i)^n \cdot (-1)^{n+1-i} \cdot C_{n+1}^i \\
&= -\sum_{i=m}^{n+1} (m - i)^n \cdot (-1)^{2n+1-i} \cdot C_{n+1}^i = -\sum_{i=m}^{n+1} (m - i)^n \cdot (-1)^{2n+1} \cdot (-1)^{-i} \cdot C_{n+1}^i \\
&= \sum_{i=m}^{n+1} (m - i)^n \cdot (-1)^{-i} \cdot C_{n+1}^i = \sum_{i=m}^{n+1} (m - i)^n \cdot (-1)^i \cdot C_{n+1}^i.
\end{aligned}$$

Thay chỉ số $$i$$ bởi chỉ số $$k$$, ta có $$R_n^{n-m+1} = \sum_{k=m}^{n+1} (m - k)^n \cdot (-1)^k \cdot C_{n+1}^k$$. Do đó

$$\begin{aligned}
R_n^{n-m+1} = R_n^m &\iff \sum_{k=m}^{n+1} (m - k)^n \cdot (-1)^k \cdot C_{n+1}^k = \sum_{k=0}^m (m - k)^n \cdot (-1)^k \cdot C_{n+1}^k \\
&\iff \sum_{k=0}^m (m - k)^n \cdot (-1)^k \cdot C_{n+1}^k - \sum_{k=m}^{n+1} (m - k)^n \cdot (-1)^k \cdot C_{n+1}^k = 0 \\
&\iff \sum_{k=0}^m (m - k)^n \cdot (-1)^k \cdot C_{n+1}^k + \sum_{k=m}^{n+1} (m - k)^n \cdot (-1)^{k+1} \cdot C_{n+1}^k = 0 \\
&\iff \sum_{k=0}^{n+1} \left((m - k)^n \cdot (-1)^{k+1} \cdot C_{n+1}^k\right) = 0.
\end{aligned}$$

Ta cần chứng minh đẳng thức trên. Thật vậy, với $$m$$ tùy ý, $$1 \leqslant m \leqslant n$$, áp dụng Công thức nội suy Lagrange cho đa thức $$P(x) = (m - x)^n$$, với các mốc nội suy $$x_j = j, \; 1 \leqslant j \leqslant n + 1$$, ta có

$$(m - x)^n = \sum_{k=1}^{n+1} \left((m - k)^n \cdot \prod_{j=1, j\neq k}^{n+1} \frac{x - j}{k - j}\right).$$

Bởi đồng nhất thức trên, cho $$x = 0$$, ta có

$$m^n = \sum_{k=1}^{n+1} \left((m - k)^n \cdot \prod_{j=1, j\neq k}^{n+1} \frac{-j}{k - j}\right).$$

Với mỗi $$1 \leqslant j \leqslant n + 1, \; j \neq k$$, ta có

$$\prod_{j=1, j\neq k}^{n+1} (-j) = (-1)(-2)\cdots (-(k - 1)) \cdot (-(k + 1))\cdots (-n)(-(n + 1)) = \frac{(-1)^{n+1} \cdot (n + 1)!}{-k} = (-1)^n \cdot \frac{(n + 1)!}{k}$$

và, bởi Đẳng thức 1, ta có

$$\prod_{j=1, j\neq k}^{n+1} \frac{1}{k - j} = \frac{1}{(n + 1)!} \cdot (-1)^{n+1-k} \cdot k \cdot C_{n+1}^k.$$

Vậy

$$m^n = \sum_{k=1}^{n+1} \left((m - k)^n \cdot (-1)^n \cdot \frac{(n + 1)!}{k} \cdot \frac{1}{(n + 1)!} \cdot (-1)^{n+1-k} \cdot k \cdot C_{n+1}^k\right)$$

hay

$$m^n = \sum_{k=1}^{n+1} \left((m - k)^n (-1)^n \cdot (-1)^{n+1-k} \cdot C_{n+1}^k\right) = \sum_{k=1}^{n+1} \left((m - k)^n \cdot (-1)^{2n+1-k} \cdot C_{n+1}^k\right) = \sum_{k=1}^{n+1} \left((m - k)^n \cdot (-1)^{k+1} \cdot C_{n+1}^k\right).$$

Suy ra $$-m^n + \sum_{k=1}^{n+1} \left((m - k)^n \cdot (-1)^{k+1} \cdot C_{n+1}^k\right) = 0$$, hay $$\sum_{k=0}^{n+1} \left((m - k)^n \cdot (-1)^{k+1} \cdot C_{n+1}^k\right) = 0$$. Ta có điều phải chứng minh.

Vậy, với cách xác định $$R_n^m$$ trong bài toán trên, ta có kết quả sau:

**Đẳng thức 15.** $$R_n^{n-m+1} = R_n^m$$.

## 2. Đẳng thức tổ hợp "ẩn" trong các bài toán Olympic

**Bài toán 14 (USA - 1975).** Cho đa thức $$P(x)$$ bậc $$n \geqslant 1$$, thỏa mãn

$$P(k) = \frac{1}{C_{n+1}^k}, \quad \forall k = 1, 2, \dots, n.$$

Tính $$P(n + 1)$$.

*Giải.* Áp dụng Công thức nội suy Lagrange cho đa thức $$P(x)$$, với bậc $$n$$, tại $$n + 1$$ điểm khác nhau từng đôi một $$x_0 = 0, x_1 = 1, \dots, x_k = k, \dots, x_n = n$$, ta có

$$P(x) = \sum_{k=0}^n \left(P(x_k) \prod_{i=0, i\neq k}^n \frac{x - x_i}{x_k - x_i}\right) = \sum_{k=0}^n \left(P(k) \prod_{i=0, i\neq k}^n \frac{x - i}{k - i}\right) = \sum_{k=0}^n \left(\frac{1}{C_{n+1}^k} \prod_{i=0, i\neq k}^n \frac{x - i}{k - i}\right).$$

Do đó, bởi Đẳng thức 4, ta có

$$P(n + 1) = \sum_{k=0}^n \left(\frac{1}{C_{n+1}^k} \prod_{i=0, i\neq k}^n \frac{(n + 1) - i}{k - i}\right) = \sum_{k=0}^n \left(\frac{1}{C_{n+1}^k} \cdot (-1)^{n-k} \cdot C_{n+1}^k\right) = \sum_{k=0}^n (-1)^{n-k}.$$

Vậy $$P(n + 1) = 1$$ khi $$n$$ chẵn và $$P(n + 1) = 0$$ khi $$n$$ lẻ.

**Bài toán 15.** Cho đa thức $$P(x)$$ có bậc $$n$$, thỏa mãn $$P(k) = \frac{1}{k}$$, với mỗi $$k \in \{1, 2, \dots, n, n + 1\}$$. Tính giá trị của $$P(n + 2)$$.

*Giải.* Sử dụng Công thức nội suy Lagrange với các mốc nội suy $$x_1 = 1, x_2 = 2, \dots, x_n = n, x_{n+1} = n + 1$$, ta được

$$P(x) = \sum_{k=1}^{n+1} \left(P(x_k) \cdot \prod_{i=1, i\neq k}^{n+1} \frac{x - i}{k - i}\right) = \sum_{k=1}^{n+1} \left(P(k) \cdot \prod_{i=1, i\neq k}^{n+1} \frac{x - i}{k - i}\right) = \sum_{k=1}^{n+1} \left(\frac{1}{k} \cdot \prod_{i=1, i\neq k}^{n+1} \frac{x - i}{k - i}\right).$$

Do đó

$$P(n + 2) = \sum_{k=1}^{n+1} \left(\frac{1}{k} \cdot \prod_{i=1, i\neq k}^{n+1} \frac{n - i + 2}{k - i}\right) = \sum_{k=1}^{n+1} \left(\frac{1}{k} \cdot \prod_{i=1, i\neq k}^{n+1} \frac{(n + 1) + 1 - i}{k - i}\right).$$

Đặt $$N = n + 1$$, bởi Đẳng thức 3 và Đẳng thức 11, ta có

$$\begin{aligned}
P(n + 2) &= \sum_{k=1}^N \left(\frac{1}{k} \cdot \prod_{i=1, i\neq k}^N \frac{(N + 1) - i}{k - i}\right) = \sum_{k=1}^N \left(\frac{1}{k} \cdot (-1)^{N-k} \cdot C_N^{k-1}\right) \\
&= \sum_{k=1}^{n+1} \left(\frac{1}{k} \cdot (-1)^{n+1-k} \cdot C_{n+1}^{k-1}\right) = \sum_{k=1}^{n+1} \left(\frac{1}{k} \cdot (-1)^{n-k+1} \cdot \frac{(n + 1)!}{(k - 1)!(n - k + 2)!}\right) \\
&= \sum_{k=1}^{n+1} \left((-1)^{n-k+1} \cdot \frac{(n + 1)!}{k!(n - k + 2)!}\right) = \sum_{k=1}^{n+1} \left((-1)^{n-k+1} \cdot \frac{1}{n + 2} \cdot \frac{(n + 2)!}{k!(n - k + 2)!}\right) \\
&= \frac{1}{n + 2} \sum_{k=1}^{n+1} \left((-1)^{n-k+1} \cdot C_{n+2}^k\right) = \frac{1}{n + 2} \cdot (-1)^{n+1} \cdot \sum_{k=1}^{n+1} \left(C_{n+2}^k \cdot (-1)^{-k}\right) \\
&= \frac{1}{n + 2} \cdot (-1)^{n+1} \cdot \sum_{k=1}^{n+1} \left(C_{n+2}^k \cdot (-1)^k\right) = \frac{1}{n + 2} \cdot (-1)^{n+1} \cdot \left((1 - 1)^{n+2} - (-1)^{n+2} - 1\right) \\
&= \frac{1}{n + 2} \cdot (-1)^{n+1} \cdot \left(-(-1)^{n+2} - 1\right) = \frac{1}{n + 2} \cdot \left(-(-1)^{2n+3} - (-1)^{n+1}\right) = \frac{1 - (-1)^{n+1}}{n + 2}.
\end{aligned}$$

Vậy $$P(n + 2) = \frac{2}{n + 2}$$ khi $$n$$ chẵn và $$P(n + 2) = 0$$ khi $$n$$ lẻ.

**Bài toán 16 (USAMO 1975).** Cho đa thức $$P(x)$$ có bậc $$n$$, thỏa mãn $$P(k) = \frac{k}{k + 1}$$, với mỗi $$k \in \{0, 1, 2, \dots, n\}$$. Tính giá trị của $$P(n + 1)$$.

*Giải.* Sử dụng Công thức nội suy Lagrange với các mốc nội suy $$x_0 = 0, x_1 = 1, \dots, x_n = n$$, ta được

$$P(x) = \sum_{k=0}^n \left(P(x_k) \cdot \prod_{i=0, i\neq k}^n \frac{x - i}{k - i}\right) = \sum_{k=0}^n \left(\frac{k}{k + 1} \cdot \prod_{i=0, i\neq k}^n \frac{x - i}{k - i}\right).$$

Do đó, bởi Đẳng thức 4, ta có

$$\begin{aligned}
P(n + 1) &= \sum_{k=0}^n \left(\frac{k}{k + 1} \cdot \prod_{i=0, i\neq k}^n \frac{(n + 1) - i}{k - i}\right) = \sum_{k=0}^n \left(\frac{k}{k + 1} \cdot (-1)^{n-k} \cdot C_{n+1}^k\right) \\
&= \sum_{k=0}^n \left(\frac{k}{k + 1} \cdot (-1)^{n-k} \cdot \frac{(n + 1)!}{k!(n - k + 1)!}\right) = \frac{1}{n + 2} \cdot \sum_{k=0}^n \left(k \cdot (-1)^{n-k} \cdot \frac{(n + 2)!}{(k + 1)!(n - k + 1)!}\right) \\
&= \frac{1}{n + 2} \cdot \sum_{k=0}^n \left(k \cdot (-1)^{n-k} \cdot C_{n+2}^{k+1}\right) = \frac{1}{n + 2} \cdot \sum_{k=0}^n \left((k + 1 - 1) \cdot (-1)^{n-k} \cdot C_{n+2}^{k+1}\right) \\
&= \frac{1}{n + 2}\left(\sum_{k=0}^n \left((k + 1)(-1)^{n-k} \cdot C_{n+2}^{k+1}\right) + \sum_{k=0}^n \left((-1)^{n-k+1} \cdot C_{n+2}^{k+1}\right)\right).
\end{aligned}$$

Hơn nữa, bởi Đẳng thức 7, ta có

$$\begin{aligned}
\sum_{k=0}^n \left((k + 1) \cdot (-1)^{n-k} \cdot C_{n+2}^{k+1}\right) &= \sum_{k=0}^n \left((k + 1) \cdot (-1)^{n-k} \cdot \frac{(n + 2)!}{(k + 1)!(n - k + 1)!}\right) \\
&= (n + 2) \cdot \sum_{k=0}^n \left((-1)^{n-k} \cdot \frac{(n + 1)!}{k!(n - k + 1)!}\right) = (n + 2) \cdot \sum_{k=0}^n \left((-1)^{n-k} \cdot C_{n+1}^k\right) \\
&= (-1)^n \cdot (n + 2) \cdot \sum_{k=0}^n \left((-1)^k \cdot C_{n+1}^k\right) = (-1)^n \cdot (n + 2) \cdot \left((1 - 1)^{n+1} - (-1)^{n+1}\right) \\
&= (-1)^n \cdot (n + 2) \cdot (-1)^{n+2} = n + 2.
\end{aligned}$$

Ngoài ra, đặt $$K = k + 1$$, bởi Đẳng thức 11, ta có

$$\begin{aligned}
\sum_{k=0}^n \left((-1)^{n-k+1} \cdot C_{n+2}^{k+1}\right) &= \sum_{K=1}^{n+1} \left((-1)^{n-K+2} \cdot C_{n+2}^K\right) = (-1)^{n+2} \cdot \sum_{K=1}^{n+1} \left((-1)^K \cdot C_{n+2}^K\right) \\
&= (-1)^{n+2} \cdot \left((1 - 1)^{n+2} - (-1)^{n+2} - 1\right) = (-1)^{n+2} \cdot \left(-(-1)^{n+2} - 1\right) = -1 + (-1)^{n+1}.
\end{aligned}$$

Do đó

$$P(n + 1) = \frac{1}{n + 2}\left(n + 2 - 1 + (-1)^{n+1}\right) = \frac{n + 1 + (-1)^{n+1}}{n + 2}.$$

Vậy $$P(n + 1) = \frac{n}{n + 2}$$ khi $$n$$ chẵn và $$P(n + 1) = 1$$ khi $$n$$ lẻ.

**Bài toán 17.** Cho đa thức $$P(x)$$ có bậc $$n$$, thỏa mãn $$P(k) = 2^k$$, với mỗi $$k \in \{1, 2, \dots, n, n + 1\}$$. Tính giá trị của $$P(n + 2)$$.

*Giải.* Sử dụng Công thức nội suy Lagrange với các mốc nội suy $$x_1 = 1, x_2 = 2, \dots, x_n = n, x_{n+1} = n + 1$$, ta được

$$P(x) = \sum_{k=1}^{n+1} \left(P(x_k) \cdot \prod_{i=1, i\neq k}^{n+1} \frac{x - i}{k - i}\right) = \sum_{k=1}^{n+1} \left(2^k \cdot \prod_{i=1, i\neq k}^{n+1} \frac{x - i}{k - i}\right).$$

Do đó, bởi Đẳng thức 10, ta có

$$\begin{aligned}
P(n + 2) &= \sum_{k=1}^{n+1} \left(2^k \cdot \prod_{i=1, i\neq k}^{n+1} \frac{n - i + 2}{k - i}\right) \\
&= \sum_{k=1}^{n+1} 2^k \cdot \frac{(n + 1)n\cdots (n - k + 3) \cdot (n - k + 1)\cdots 2 \cdot 1}{(k - 1)(k - 2)\cdots 1 \cdot (-1)\cdots (-(n - k)) \cdot (-(n - k + 1))} \\
&= \sum_{k=1}^{n+1} (-1)^{n-k+1} \cdot 2^k \cdot \frac{(n + 1)!}{(k - 1)!(n - k + 2)!} = \sum_{k=1}^{n+1} (-1)^{n-k+1} \cdot C_{n+1}^{k-1} \cdot 2^k \\
&= (-1)^{n+1} \sum_{k=1}^{n+1} C_{n+1}^{k-1} \cdot (-2)^k = (-1)^{n+1} \cdot (-2) \cdot \left((1 - 2)^{n+1} - (-2)^{n+1}\right) \\
&= (-1)^{n+1} \cdot (-2) \cdot (-1)^{n+1} - (-1)^{n+1} \cdot (-2)^{n+1} \cdot (-2) = -2 - 2^{n+1} \cdot (-2) = 2\left(2^{n+1} - 1\right).
\end{aligned}$$

Vậy $$P(n + 2) = 2\left(2^{n+1} - 1\right)$$.

**Nhận xét.** Các bài toán nêu trên, từ Bài toán 14 đến Bài toán 17, có cùng một dạng và vì thế có cùng chung một thuật toán để giải, chỉ khác nhau về từng giả thiết. Rõ ràng là, các bước biến đổi tiếp theo về các số tổ hợp đóng một vai trò quan trọng trong việc tiếp tục hoàn thiện lời giải.

**Bài toán 18 (United Kingdom).** Cho số nguyên dương $$k$$ và các số nguyên đôi một phân biệt bất kì $$a_1, a_2, \dots, a_n$$. Chứng minh rằng tổng

$$\sum_{i=1}^n \frac{a_i^k}{\prod_{j=1, j\neq i}^n (a_i - a_j)}$$

luôn nhận giá trị là số nguyên.

*Giải.* Xét các đa thức $$P(x) = x^k$$ và $$Q(x) = (x - a_1)(x - a_2)\cdots (x - a_n)$$. Chia đa thức $$P(x)$$ cho đa thức $$Q(x)$$, ta thấy tồn tại các đa thức $$S(x)$$ và $$R(x)$$ với hệ số nguyên (trong đó $$0 \leqslant \deg R(x) < \deg Q(x) = n$$) sao cho

$$P(x) = Q(x)S(x) + R(x).$$

Từ đây, ta có $$R(a_i) = a_i^k$$, với $$i = 1, 2, \dots, n$$.

Sử dụng Công thức nội suy Lagrange cho đa thức $$R(x)$$ với các mốc nội suy $$a_1, a_2, \dots, a_n$$, ta được

$$R(x) = \sum_{i=1}^n \left(R(a_i) \cdot \prod_{j=1, j\neq i}^n \frac{x - a_j}{a_i - a_j}\right) = \sum_{i=1}^n \left(a_i^k \cdot \prod_{j=1, j\neq i}^n \frac{x - a_j}{a_i - a_j}\right).$$

Hệ số của $$x^{n-1}$$ của đa thức $$R(x)$$ ở vế trái là một số nguyên. Hệ số của $$x^{n-1}$$ của đa thức $$R(x)$$ ở vế phải là số

$$\sum_{i=1}^n \frac{a_i^k}{\prod_{j=1, j\neq i}^n (a_i - a_j)}.$$

Đồng nhất hệ số của $$x^{n-1}$$ ở các vế, ta thu được kết quả cần chứng minh.

Chẳng hạn, với $$3$$ số nguyên đôi một phân biệt bất kì $$a_1, a_2, a_3$$, thì số sau đây cũng là số nguyên

$$\frac{a_1^5}{(a_1 - a_2)(a_1 - a_3)} + \frac{a_2^5}{(a_2 - a_1)(a_2 - a_3)} + \frac{a_3^5}{(a_3 - a_1)(a_3 - a_2)}.$$

**Bài toán 19 (Việt Nam - 1977).** Cho $$n + 1$$ số nguyên $$x_0 < x_1 < \dots < x_n$$. Chứng minh rằng trong các giá trị của đa thức

$$P(x) = x^n + a_1 x^{n-1} + a_2 x^{n-2} + \dots + a_n$$

tại các điểm $$x_0, x_1, \dots, x_n$$, luôn tìm được một số mà giá trị tuyệt đối của nó không bé hơn $$\frac{n!}{2^n}$$.

*Giải.* Áp dụng Công thức nội suy Lagrange cho đa thức $$P(x)$$, bậc $$n$$, tại $$n + 1$$ điểm khác nhau từng đôi một $$x_0 < x_1 < \dots < x_n$$, ta có

$$P(x) = \sum_{j=0}^n \left(P(x_j) \cdot \prod_{i=0, i\neq j}^n \frac{x - x_i}{x_j - x_i}\right).$$

Hệ số của $$x^n$$ ở vế trái bằng $$1$$. Hệ số của $$x^n$$ ở vế phải bằng $$\sum_{j=0}^n \left(P(x_j) \cdot \prod_{i=0, i\neq j}^n \frac{1}{x_j - x_i}\right)$$. Do đó

$$\sum_{j=0}^n \left(P(x_j) \cdot \prod_{i=0, i\neq j}^n \frac{1}{x_j - x_i}\right) = 1.$$

Giả sử rằng $$\lvert P(x_j)\rvert < \frac{n!}{2^n}$$, $$\forall j = 0, 1, \dots, n$$. Khi đó, ta có

$$1 = \left\lvert \sum_{j=0}^n \left(P(x_j) \cdot \prod_{i=0, i\neq j}^n \frac{1}{x_j - x_i}\right)\right\rvert \leqslant \sum_{j=0}^n \left(\lvert P(x_j)\rvert \cdot \prod_{i=0, i\neq j}^n \frac{1}{\lvert x_j - x_i\rvert}\right).$$

Lưu ý rằng, với các số nguyên $$x_0 < x_1 < \dots < x_n$$, ta luôn có

$$\lvert x_j - x_i\rvert \geqslant \lvert j - i\rvert, \quad \forall i, j = 0, 1, \dots, n.$$

Khi đó, bởi Đẳng thức 2, ta có

$$1 < \sum_{j=0}^n \left(\frac{n!}{2^n} \cdot \prod_{i=0, i\neq j}^n \frac{1}{\lvert j - i\rvert}\right) = \sum_{j=0}^n \frac{n!}{2^n} \cdot \frac{1}{n!} \cdot C_n^j = \frac{1}{2^n} \cdot \sum_{j=0}^n C_n^j = \frac{1}{2^n} \cdot 2^n = 1,$$

mâu thuẫn. Ta có điều phải chứng minh.

**Bài toán 20 (Iran - 2011).** Cho số nguyên $$n \geqslant 2$$ và đa thức

$$f(x) = x^n + a_{n-2} x^{n-2} + a_{n-3} x^{n-3} + \dots + a_1 x + a_0$$

có các hệ số đều là số thực. Chứng minh rằng tồn tại $$k \in \{1, 2, \dots, n\}$$ sao cho

$$\lvert f(k)\rvert \geqslant \frac{n!}{C_n^k}.$$

*Giải.* Giả sử rằng với mọi $$k \in \{1, 2, \dots, n\}$$, ta có $$\lvert f(k)\rvert < \frac{n!}{C_n^k}$$.

Xét đa thức

$$g(x) = f(x) - x^n = a_{n-2} x^{n-2} + a_{n-3} x^{n-3} + \dots + a_1 x + a_0.$$

Ta có $$\deg g \leqslant n - 2$$. Sử dụng Công thức nội suy Lagrange với các mốc nội suy là $$x_1 = 1, x_2 = 2, \dots, x_n = n$$, ta có

$$g(x) = \sum_{k=1}^n \left(g(x_k) \cdot \prod_{i=1, i\neq k}^n \frac{x - x_i}{x_k - x_i}\right) = \sum_{k=1}^n \left(g(k) \cdot \prod_{i=1, i\neq k}^n \frac{x - i}{k - i}\right).$$

Trong đẳng thức trên, hệ số của $$x^{n-1}$$ ở vế trái bằng $$0$$, còn hệ số của $$x^{n-1}$$ ở vế phải bằng $$\sum_{k=1}^n \left(g(k) \cdot \prod_{i=1, i\neq k}^n \frac{1}{k - i}\right)$$. Vậy

$$0 = \sum_{k=1}^n \left(g(k) \cdot \prod_{i=1, i\neq k}^n \frac{1}{k - i}\right) = \sum_{k=1}^n \left((f(k) - k^n) \cdot \prod_{i=1, i\neq k}^n \frac{1}{k - i}\right).$$

Do đó, bởi Đẳng thức 1, ta có

$$0 = \sum_{k=1}^n \left((f(k) - k^n) \cdot \frac{1}{n!} \cdot (-1)^{n-k} \cdot k \cdot C_n^k\right) = \frac{1}{n!} \cdot \sum_{k=1}^n \left(f(k) \cdot (-1)^{n-k} \cdot k \cdot C_n^k\right) - \frac{1}{n!} \sum_{k=1}^n \left(k^n \cdot (-1)^{n-k} \cdot k \cdot C_n^k\right)$$

hay

$$\sum_{k=1}^n \left(f(k) \cdot (-1)^{n-k} \cdot k \cdot C_n^k\right) = \sum_{k=1}^n \left((-1)^{n-k} \cdot C_n^k \cdot k^{n+1}\right).$$

Bởi Đẳng thức 13, suy ra

$$\sum_{k=1}^n \left(f(k) \cdot (-1)^{n-k} \cdot k \cdot C_n^k\right) = \frac{n \cdot (n + 1)!}{2}.$$

Do đó

$$\frac{n \cdot (n + 1)!}{2} = \left\lvert \frac{n \cdot (n + 1)!}{2}\right\rvert \leqslant \sum_{k=1}^n \left(\lvert f(k)\rvert \cdot k \cdot C_n^k\right) < \sum_{k=1}^n \left(\frac{n!}{C_n^k} \cdot k \cdot C_n^k\right) = n! \sum_{k=1}^n k = n! \frac{n(n + 1)}{2} = \frac{n \cdot (n + 1)!}{2},$$

mâu thuẫn. Ta có điều phải chứng minh.

**Bài toán 21.** Giả sử $$n$$ là số nguyên dương cho trước và $$P(x)$$ là đa thức với bậc không lớn hơn $$2n$$, thỏa mãn điều kiện

$$\lvert P(k)\rvert \leqslant 1, \quad \forall k \in \{-n, -(n - 1), \dots, 0, \dots, n - 1, n\}.$$

Chứng minh rằng $$\lvert P(x)\rvert \leqslant 4^n$$ với mọi $$x \in [-n, n]$$.

*Giải.* Áp dụng Công thức nội suy Lagrange cho đa thức $$P(x)$$, với bậc không lớn hơn $$2n$$, tại $$2n + 1$$ điểm nguyên khác nhau từng đôi một $$x_{-n} = -n, x_{-(n-1)} = -(n - 1), \dots, x_k = k, \dots, x_n = n$$, ta có

$$P(x) = \sum_{k=-n}^n \left(P(x_k) \cdot \prod_{i=-n, i\neq k}^n \frac{x - x_i}{x_k - x_i}\right) = \sum_{k=-n}^n \left(P(k) \cdot \prod_{i=-n, i\neq k}^n \frac{x - i}{k - i}\right).$$

Do đó

$$\lvert P(x)\rvert \leqslant \sum_{k=-n}^n \left(\lvert P(k)\rvert \cdot \prod_{i=-n, i\neq k}^n \frac{\lvert x - i\rvert}{\lvert k - i\rvert}\right).$$

Với mỗi $$k \in \{-n, -(n - 1), \dots, 0, \dots, n - 1, n\}$$, ta có

$$\prod_{i=-n, i\neq k}^n \lvert x - i\rvert \leqslant \lvert n - (-n)\rvert \cdot \lvert n - (-(n - 1))\rvert \cdots \lvert n - (n - 1)\rvert = 2n \cdot (2n - 1) \cdots 1 = (2n)!, \quad \forall x \in [-n; n].$$

Ngoài ra, với mỗi $$k \in \{-n, -(n - 1), \dots, 0, \dots, n - 1, n\}$$, ta có

$$\prod_{i=-n, i\neq k}^n (k - i) = (k + n)(k + n - 1)\cdots 1 \cdot (-1)(-2)\cdots (-(n - k)) = (-1)^{n-k} \cdot (n + k)!(n - k)!.$$

Vậy, với mọi $$x \in [-n, n]$$, ta có

$$\lvert P(x)\rvert \leqslant \sum_{k=-n}^n \frac{(2n)!}{(n + k)!(n - k)!} = \sum_{l=0}^{2n} \frac{(2n)!}{l!(2n - l)!} = \sum_{l=0}^{2n} C_{2n}^l = 2^{2n} = 4^n.$$

**Bài toán 22.** Giả sử $$n$$ là số nguyên dương cho trước. Xác định tất cả các đa thức $$P(x)$$ có bậc nhỏ hơn $$n$$ và thỏa mãn điều kiện

$$\sum_{k=0}^n (-1)^{n-k+1} \cdot P(k) \cdot C_n^k = 0.$$

*Giải.* Áp dụng Công thức nội suy Lagrange cho đa thức $$P(x)$$, với bậc nhỏ hơn $$n$$, tại $$n$$ điểm nguyên khác nhau từng đôi một $$x_0 = 0, x_1 = 1, \dots, x_k = k, \dots, x_{n-1} = n - 1$$, ta có

$$P(x) = \sum_{k=0}^{n-1} \left(P(x_k) \cdot \prod_{i=0, i\neq k}^{n-1} \frac{x - x_i}{x_k - x_i}\right) = \sum_{k=0}^{n-1} \left(P(k) \cdot \prod_{i=0, i\neq k}^{n-1} \frac{x - i}{k - i}\right).$$

Suy ra $$P(n) = \sum_{k=0}^{n-1} \left(P(k) \cdot \prod_{i=0, i\neq k}^{n-1} \frac{n - i}{k - i}\right)$$. Hơn nữa, với mỗi $$k \in \{0, 1, \dots, n - 1\}$$, bởi Đẳng thức 4, ta có

$$\prod_{i=0, i\neq k}^{n-1} \frac{n - i}{k - i} = (-1)^{n-k-1} C_n^k = (-1)^{n-k+1} C_n^k.$$

Do đó

$$P(n) = \sum_{k=0}^{n-1} \left(P(k) \cdot (-1)^{n-k+1} C_n^k\right)$$

hay

$$\sum_{k=0}^{n-1} \left(P(k) \cdot (-1)^{n-k+1} C_n^k\right) - P(n) = 0.$$

Đẳng thức trên có thể được viết lại như sau:

$$\sum_{k=0}^{n-1} \left((-1)^{n-k+1} P(k) C_n^k\right) + (-1)^{n-n+1} P(n) C_n^n = 0 \iff \sum_{k=0}^n \left((-1)^{n-k+1} P(k) C_n^k\right) = 0.$$

Do đó, điều kiện của bài toán luôn được thỏa mãn. Tóm lại, các đa thức cần tìm có dạng

$$P(x) = \sum_{k=0}^{n-1} \left(P(k) \cdot \prod_{i=0, i\neq k}^{n-1} \frac{x - i}{k - i}\right),$$

trong đó $$P(0), P(1), \dots, P(n - 1)$$ là các giá trị tùy ý.

**Bài toán 23 (IMO Shortlist - 1983).** Giả sử $$(F_n)_{n\geqslant 1}$$ là dãy Fibonacci

$$F_1 = F_2 = 1, \quad F_{n+2} = F_{n+1} + F_n \; (n \geqslant 1)$$

và $$P(x)$$ là đa thức có bậc $$990$$, thỏa mãn $$P(k) = F_k, \; k \in \{992, 993, \dots, 1982\}$$. Chứng minh rằng $$P(1983) = F_{1983} - 1$$.

*Giải.* Chú ý rằng $$F_n$$ có công thức tổng quát là

$$F_n = \frac{1}{\sqrt{5}}\left(\alpha^n - \beta^n\right)$$

với mọi $$n$$ nguyên dương, trong đó $$\alpha = \frac{1 + \sqrt{5}}{2}, \; \beta = \frac{1 - \sqrt{5}}{2}$$. Dễ thấy rằng $$\alpha + \beta = 1, \; \alpha - \beta = \sqrt{5}, \; \alpha\beta = -1$$.

Áp dụng Công thức nội suy Lagrange với $$991$$ mốc nội suy $$x_k = k, \; k \in \{992, 993, \dots, 1982\}$$, ta có

$$P(x) = \sum_{k=992}^{1982} \left(F_k \cdot \prod_{i=992, i\neq k}^{1982} \frac{x - i}{k - i}\right) = \frac{1}{\sqrt{5}} \cdot \sum_{k=992}^{1982} \left(\left(\alpha^k - \beta^k\right) \cdot \prod_{i=992, i\neq k}^{1982} \frac{x - i}{k - i}\right).$$

Do đó, bởi Đẳng thức 4 và Đẳng thức 7, ta có

$$\begin{aligned}
P(1983) &= \frac{1}{\sqrt{5}} \cdot \sum_{k=992}^{1982} \left(\left(\alpha^k - \beta^k\right) \cdot \prod_{i=992, i\neq k}^{1982} \frac{1983 - i}{k - i}\right) \\
&= \frac{1}{\sqrt{5}} \cdot \sum_{k=0}^{990} \left(\left(\alpha^{k+992} - \beta^{k+992}\right) \cdot \prod_{i=0, i\neq k}^{990} \frac{991 - i}{k - i}\right) \\
&= \frac{1}{\sqrt{5}} \cdot \sum_{k=0}^{990} \left(\left(\alpha^{k+992} - \beta^{k+992}\right) \cdot (-1)^{990-k} \cdot C_{991}^k\right) \\
&= \frac{1}{\sqrt{5}} \left(\alpha^{992} \cdot \sum_{k=0}^{990} (-\alpha)^k \cdot C_{991}^k - \beta^{992} \cdot \sum_{k=0}^{990} (-\beta)^k \cdot C_{991}^k\right) \\
&= \frac{1}{\sqrt{5}}\left(\alpha^{992} \cdot \left((1 - \alpha)^{991} - (-\alpha)^{991}\right) - \beta^{992} \cdot \left((1 - \beta)^{991} - (-\beta)^{991}\right)\right) \\
&= \frac{1}{\sqrt{5}}\left(\alpha^{992} \cdot \left(\beta^{991} + \alpha^{991}\right) - \beta^{992} \cdot \left(\alpha^{991} + \beta^{991}\right)\right) \\
&= \frac{1}{\sqrt{5}}\left(\alpha^{991} - \beta^{991}\right)\left(\alpha^{992} - \beta^{992}\right) = \frac{1}{\sqrt{5}}\left(\alpha^{1983} - \beta^{1983} - (\alpha\beta)^{991} \cdot (\beta - \alpha)\right) \\
&= \frac{1}{\sqrt{5}}\left(\alpha^{1983} - \beta^{1983} - (-1)^{991} \cdot (-\sqrt{5})\right) = \frac{1}{\sqrt{5}}\left(\alpha^{1983} - \beta^{1983} - \sqrt{5}\right) = F_{1983} - 1.
\end{aligned}$$

**Nhận xét.** Bài toán trên có thể tổng quát hóa như sau:

**Bài toán tổng quát.** Giả sử $$(F_n)_{n\geqslant 1}$$ là dãy Fibonacci $$F_1 = F_2 = 1, \; F_{n+2} = F_{n+1} + F_n \; (n \geqslant 1)$$ và $$P(x)$$ là đa thức có bậc $$n_0$$ ($$n_0 \geqslant 1$$) thỏa mãn $$P(n_0 + k) = F_{n_0+k}, \; k \in \{2, 3, \dots, n_0 + 2\}$$. Chứng minh rằng $$P(2n_0 + 3) = F_{2n_0+3} - 1$$.

*Giải.* Áp dụng Công thức nội suy Lagrange với $$n_0 + 1$$ mốc nội suy $$x_{n_0+k} = n_0 + k, \; k \in \{2, 3, \dots, n_0 + 2\}$$, ta có

$$P(x) = \frac{1}{\sqrt{5}} \cdot \sum_{k=n_0+2}^{2n_0+2} \left(\left(\alpha^k - \beta^k\right) \cdot \prod_{i=n_0+2, i\neq k}^{2n_0+2} \frac{x - i}{k - i}\right).$$

Do đó, bởi Đẳng thức 4 và Đẳng thức 7, ta có

$$\begin{aligned}
P(2n_0 + 3) &= \frac{1}{\sqrt{5}} \cdot \sum_{k=0}^{n_0} \left(\left(\alpha^{k+n_0+2} - \beta^{k+n_0+2}\right) \cdot (-1)^{n_0-k} \cdot C_{n_0+1}^k\right) \\
&= \frac{(-1)^{n_0}}{\sqrt{5}} \cdot \left(\alpha^{n_0+2} \sum_{k=0}^{n_0} (-\alpha)^k \cdot C_{n_0+1}^k - \beta^{n_0+2} \sum_{k=0}^{n_0} (-\beta)^k \cdot C_{n_0+1}^k\right) \\
&= \frac{(-1)^{n_0}}{\sqrt{5}}\left(\alpha^{n_0+2} \cdot \left(\beta^{n_0+1} - (-\alpha)^{n_0+1}\right) - \beta^{n_0+2} \cdot \left(\alpha^{n_0+1} - (-\beta)^{n_0+1}\right)\right).
\end{aligned}$$

- Nếu $$n_0$$ là số chẵn, thì

$$\begin{aligned}
P(2n_0 + 3) &= \frac{1}{\sqrt{5}}\left(\alpha^{n_0+1} + \beta^{n_0+1}\right)\left(\alpha^{n_0+2} - \beta^{n_0+2}\right) \\
&= \frac{1}{\sqrt{5}}\left(\alpha^{2n_0+3} - \beta^{2n_0+3} - (\alpha\beta)^{n_0+1} \cdot (\beta - \alpha)\right) = \frac{1}{\sqrt{5}}\left(\alpha^{2n_0+3} - \beta^{2n_0+3} - \sqrt{5}\right) = F_{2n_0+3} - 1.
\end{aligned}$$

- Nếu $$n_0$$ là số lẻ, thì

$$\begin{aligned}
P(2n_0 + 3) &= \frac{1}{\sqrt{5}}\left(\alpha^{n_0+1} - \beta^{n_0+1}\right)\left(\alpha^{n_0+2} + \beta^{n_0+2}\right) \\
&= \frac{1}{\sqrt{5}}\left(\alpha^{2n_0+3} - \beta^{2n_0+3} + (\alpha\beta)^{n_0+1} \cdot (\beta - \alpha)\right) = \frac{1}{\sqrt{5}}\left(\alpha^{2n_0+3} - \beta^{2n_0+3} - \sqrt{5}\right) = F_{2n_0+3} - 1.
\end{aligned}$$

Vậy, trong cả hai trường hợp, ta luôn có $$P(2n_0 + 3) = F_{2n_0+3} - 1$$.

## Tài liệu tham khảo

[1] Võ Quốc Bá Cẩn, *Một số bài toán ứng dụng công thức nội suy Lagrange*, Kỷ yếu "Gặp gỡ Toán học" lần thứ 10, TP. Hồ Chí Minh, 2018.

[2] Một số bài toán Olympic của các nước.
