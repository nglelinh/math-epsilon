---
layout: epsilon_article
issue_slug: "so-10"
slug: "11-tiep-noi-cau-chuyen-ve-mot-tong-luy-thua"
section: "Toán sơ cấp"
title: "Tiếp nối câu chuyện về một tổng lũy thừa"
author: "Trịnh Đào Chiến"
pages: "76–90"
year: 2016
lang: vi
permalink: /epsilon/so-10/tiep-noi-cau-chuyen-ve-mot-tong-luy-thua/
---

*Trịnh Đào Chiến (Cao đẳng Sư phạm Gia Lai)*

Giả sử $$n$$ và $$k$$ là các số nguyên dương. Trong [2], tác giả Trần Nam Dũng đã đề cập những điều thú vị về tổng

$$S_k(n) = \sum_{j=1}^n j^k = 1^k + 2^k + \cdots + n^k. \qquad (1)$$

Trong [3], Nguyễn Mạnh Linh tiếp tục đề cập một số tính chất của tổng (1), bằng cách tiếp cận các đa thức $$S_k(x)$$ xác định bởi các hệ thức truy hồi.

Tiếp nối mạch suy nghĩ trên, bài viết này đề cập đến một số trường hợp đặc biệt của tổng

$$S_k(n) = \sum_{j=1}^n x_j^k = x_1^k + x_2^k + \cdots + x_n^k, \qquad (2)$$

một dạng tổng quát hóa trực tiếp của tổng (1).

Trước hết, ta nhắc lại Đồng nhất thức Newton, một đồng nhất thức quan trọng, liên quan đến tổng (2).

## 1. Đồng nhất thức Newton

Đồng nhất thức Newton, lần đầu tiên được nhà toán học Newton thiết lập vào Thế kỷ 17. Từ đó đến nay, đã có nhiều cách chứng minh cho đồng nhất thức này.

Với $$n = 3$$, đồng nhất thức Newton được thiết lập như sau: Giả sử $$x_1, x_2, x_3 \in \mathbb{R}$$. Thế thì $$x_1, x_2, x_3$$ là nghiệm của phương trình

$$(x - x_1)(x - x_2)(x - x_3) = 0,$$

hay

$$x^3 - (x_1 + x_2 + x_3)x^2 + (x_1 x_2 + x_2 x_3 + x_3 x_1)x - x_1 x_2 x_3 = 0.$$

Đặt

$$\begin{cases}
c_1 = -(x_1 + x_2 + x_3) \\
c_2 = x_1 x_2 + x_2 x_3 + x_3 x_1 \\
c_3 = -x_1 x_2 x_3
\end{cases}$$

Thế thì $$x_1, x_2, x_3$$ là nghiệm của phương trình $$x^3 + c_1 x^2 + c_2 x + c_3 = 0$$. Đặt $$S_k = x_1^k + x_2^k + x_3^k$$, $$k = 1, 2, 3, 4, \dots$$ Thế thì ta có đồng nhất thức sau

$$\begin{cases}
S_1 + c_1 = 0, \\
S_2 + S_1 c_1 + 2c_2 = 0, \\
S_3 + S_2 c_1 + S_1 c_2 + 3c_3 = 0, \\
S_4 + S_3 c_1 + S_2 c_2 + S_1 c_3 = 0, \\
S_5 + S_4 c_1 + S_3 c_2 + S_2 c_3 = 0, \\
\dots \\
S_k + S_{k-1} c_1 + S_{k-2} c_2 + S_{k-3} c_3 = 0, \quad k \ge 4.
\end{cases}$$

Đồng nhất thức trên được gọi là đồng nhất thức Newton, trong trường hợp $$n = 3$$.

Từ khi được thiết lập, đã có nhiều cách chứng minh cho đồng nhất thức Newton. Với những giá trị đầu tiên của số nguyên dương $$n$$, đồng nhất thức Newton có thể được kiểm tra một cách dễ dàng. Tuy nhiên, trong trường hợp $$n$$ tổng quát, các cách chứng minh đều phải dùng đến việc khai triển chuỗi Taylor đối với một số hàm số quen thuộc, trong khi khái niệm chuỗi và việc khai triển này chưa có ở phổ thông.

Dưới đây là một trong những phương pháp thiết lập Đồng nhất thức Newton trong trường hợp $$n = 3$$ và trường hợp $$n$$ bất kì.

### 1.1. Thiết lập đồng nhất thức Newton, trường hợp $$n = 3$$

Ta có

$$(x - x_1)(x - x_2)(x - x_3) = x^3 + c_1 x^2 + c_2 x + c_3. \qquad (3)$$

Trong (3), thay $$x$$ bởi $$\frac{1}{x}$$, ta có

$$\left(\frac{1}{x} - x_1\right)\left(\frac{1}{x} - x_2\right)\left(\frac{1}{x} - x_3\right) = \frac{1}{x^3} + \frac{c_1}{x^2} + \frac{c_2}{x} + c_3,$$

hay

$$\frac{(1 - x_1 x)(1 - x_2 x)(1 - x_3 x)}{x^3} = \frac{1}{x^3} + \frac{c_1}{x^2} + \frac{c_2}{x} + c_3.$$

Một cách tương đương, ta có

$$(1 - x_1 x)(1 - x_2 x)(1 - x_3 x) = 1 + c_1 x + c_2 x^2 + c_3 x^3. \qquad (4)$$

Bây giờ, xét chuỗi lũy thừa “hình thức”

$$\sum_{k=1}^\infty S_k x^k.$$

Lưu ý rằng, bởi khai triển Taylor, ta có

$$\sum_{k=0}^\infty x^k = \frac{1}{1 - x}.$$

Suy ra rằng

$$1 + \sum_{k=1}^\infty x^k = \frac{1}{1 - x} \quad \text{hay} \quad \sum_{k=1}^\infty x^k = \frac{x}{1 - x}. \qquad (5)$$

Do đó, bởi (4) và (5), ta có

$$\begin{aligned}
\sum_{k=1}^\infty S_k x^k &= \sum_{k=1}^\infty (x_1^k + x_2^k + x_3^k) x^k = \sum_{k=1}^\infty \left((x_1 x)^k + (x_2 x)^k + (x_3 x)^k\right) \\
&= \sum_{k=1}^\infty (x_1 x)^k + \sum_{k=1}^\infty (x_2 x)^k + \sum_{k=1}^\infty (x_3 x)^k = \frac{x_1 x}{1 - x_1 x} + \frac{x_2 x}{1 - x_2 x} + \frac{x_3 x}{1 - x_3 x} \\
&= -x \cdot \frac{\frac{d}{dx}\big((1 - x_1 x)(1 - x_2 x)(1 - x_3 x)\big)}{(1 - x_1 x)(1 - x_2 x)(1 - x_3 x)} = -x \cdot \frac{c_1 + 2c_2 x + 3c_3 x^2}{1 + c_1 x + c_2 x^2 + c_3 x^3} \\
&= -\frac{c_1 x + 2c_2 x^2 + 3c_3 x^3}{1 + c_1 x + c_2 x^2 + c_3 x^3}.
\end{aligned}$$

Suy ra rằng

$$\left(\sum_{k=1}^\infty S_k x^k\right)(1 + c_1 x + c_2 x^2 + c_3 x^3) = -(c_1 x + 2c_2 x^2 + 3c_3 x^3),$$

hay

$$\sum_{k=1}^\infty S_k x^k + \left(\sum_{k=1}^\infty S_k x^k\right)(c_1 x + c_2 x^2 + c_3 x^3) = -(c_1 x + 2c_2 x^2 + 3c_3 x^3).$$

Nói cách khác, ta có

$$\sum_{k=1}^\infty S_k x^k = -\left(\sum_{k=1}^\infty S_k x^k\right)(c_1 x + c_2 x^2 + c_3 x^3) - (c_1 x + 2c_2 x^2 + 3c_3 x^3). \qquad (6)$$

Vế trái của (6) được khai triển như sau

$$S_1 x + S_2 x^2 + S_3 x^3 + S_4 x^4 + S_5 x^5 + \cdots \qquad (7)$$

Vế phải của (6) được viết lại dưới dạng

$$-c_1 x - (S_1 c_1 + 2c_2)x^2 - (S_2 c_1 + S_1 c_2 + 3c_3)x^3 - (S_3 c_1 + S_2 c_2 + S_1 c_3)x^4 - (S_4 c_1 + S_3 c_2 + S_2 c_3)x^5 - \cdots \qquad (8)$$

So sánh các hệ số tương ứng của (7) và (8), ta thu được

$$\begin{cases}
S_1 = -c_1, \\
S_2 = -S_1 c_1 - 2c_2, \\
S_3 = -S_2 c_1 - S_1 c_2 - 3c_3, \\
S_4 = -S_3 c_1 - S_2 c_2 - S_1 c_3, \\
S_5 = -S_4 c_1 - S_3 c_2 - S_2 c_3, \\
\dots \\
S_k = -S_{k-1} c_1 - S_{k-2} c_2 - S_{k-3} c_3, \quad k \ge 4.
\end{cases}$$

hay

$$\begin{cases}
S_1 + c_1 = 0, \\
S_2 + S_1 c_1 + 2c_2 = 0, \\
S_3 + S_2 c_1 + S_1 c_2 + 3c_3 = 0, \\
S_4 + S_3 c_1 + S_2 c_2 + S_1 c_3 = 0, \\
S_5 + S_4 c_1 + S_3 c_2 + S_2 c_3 = 0, \\
\dots \\
S_k + S_{k-1} c_1 + S_{k-2} c_2 + S_{k-3} c_3 = 0, \quad k \ge 4.
\end{cases}$$

### 1.2. Đồng nhất thức Newton, trường hợp tổng quát

Giả sử $$x_1, x_2, \dots, x_n$$ là $$n$$ số thực xác định. Đặt

$$\begin{cases}
c_1 = -(x_1 + x_2 + \cdots + x_n) \\
c_2 = x_1 x_2 + x_1 x_3 + \cdots + x_{n-1} x_n \\
c_3 = -(x_1 x_2 x_3 + x_1 x_2 x_4 + \cdots + x_{n-2} x_{n-1} x_n) \\
\dots \\
c_n = (-1)^n x_1 x_2 x_3 \cdots x_n
\end{cases}$$

và

$$S_k = x_1^k + x_2^k + \cdots + x_n^k, \qquad k = 1, 2, 3, \dots, n, n + 1, n + 2, \dots$$

Ta có đồng nhất thức sau

$$\begin{cases}
S_1 + c_1 = 0, \\
S_2 + S_1 c_1 + 2c_2 = 0, \\
\dots \\
S_n + S_{n-1} c_1 + \cdots + S_1 c_{n-1} + n c_n = 0, \\
S_k + S_{k-1} c_1 + \cdots + S_{k-n} c_n = 0, \quad \forall k \ge n + 1.
\end{cases}$$

Đồng nhất thức trên được gọi là đồng nhất thức Newton.

Dựa vào cách thiết lập đồng nhất thức Newton trong trường hợp $$n = 3$$, ta có cách chứng minh sau đây cho đồng nhất thức Newton, trong trường hợp $$n$$ bất kì.

Ta có

$$\prod_{i=1}^n (x - x_i) = x^n + \sum_{i=0}^{n-1} c_{n-i} x^i. \qquad (9)$$

Trong (9), thay $$x$$ bởi $$\frac{1}{x}$$, ta có

$$\prod_{i=1}^n \left(\frac{1}{x} - x_i\right) = \frac{1}{x^n} + \sum_{i=0}^{n-1} \frac{c_{n-i}}{x^i}, \quad \text{hay} \quad \frac{\prod_{i=1}^n (1 - x_i x)}{x^n} = \frac{1}{x^n} + \sum_{i=0}^{n-1} \frac{c_{n-i}}{x^i}.$$

Quy đồng và rút gọn, ta được

$$\prod_{i=1}^n (1 - x_i x) = 1 + \sum_{i=1}^n c_i x^i. \qquad (10)$$

Bây giờ, xét chuỗi lũy thừa “hình thức”

$$\sum_{k=1}^\infty S_k x^k.$$

Bởi (10), ta có

$$\begin{aligned}
\sum_{k=1}^\infty S_k x^k &= \sum_{k=1}^\infty \left(\sum_{i=1}^n x_i^k\right) x^k = \sum_{k=1}^\infty \sum_{i=1}^n (x_i x)^k = \sum_{i=1}^n \sum_{k=1}^\infty (x_i x)^k = \sum_{i=1}^n \frac{x_i x}{1 - x_i x} \\
&= -x \cdot \frac{\frac{d}{dx}\left(\prod_{i=1}^n (1 - x_i x)\right)}{\prod_{i=1}^n (1 - x_i x)} = -x \cdot \frac{\frac{d}{dx}\left(1 + \sum_{i=1}^n c_i x^i\right)}{1 + \sum_{i=1}^n c_i x^i} = -x \cdot \frac{\sum_{i=1}^n i c_i x^{i-1}}{1 + \sum_{i=1}^n c_i x^i} \\
&= -\frac{\sum_{i=1}^n i c_i x^i}{1 + \sum_{i=1}^n c_i x^i}.
\end{aligned}$$

Suy ra rằng

$$\left(\sum_{k=1}^\infty S_k x^k\right)\left(1 + \sum_{i=1}^n c_i x^i\right) = -\sum_{i=1}^n i c_i x^i,$$

hay

$$\sum_{k=1}^\infty S_k x^k + \left(\sum_{k=1}^\infty S_k x^k\right)\left(\sum_{i=1}^n c_i x^i\right) = -\sum_{i=1}^n i c_i x^i.$$

Nói cách khác, ta có

$$\sum_{k=1}^\infty S_k x^k = -\left(\sum_{k=1}^\infty S_k x^k\right)\left(\sum_{i=1}^n c_i x^i\right) - \sum_{i=1}^n i c_i x^i. \qquad (11)$$

Tương tự các bước như trong trường hợp $$n = 3$$, so sánh các hệ số tương ứng ở 2 vế của (11), ta thu được đồng nhất thức Newton.

## 2. Bài toán liên quan đến tổng $$S_k(n)$$

Những bài toán liên quan đến tổng (2) thường là những bài toán khó. Dưới đây là một trong nhiều bài toán minh họa cho nhận định này, mà giả thiết đã được “giảm nhẹ” đi rất nhiều.

**Bài toán 1.** *Giả sử $$x_1, x_2, \dots, x_n$$ là $$n$$ số nguyên dương tùy ý, xác định trước. Đặt*

$$S_k = x_1^k + x_2^k + \cdots + x_n^k, \qquad k = 1, 2, 3, \dots, n, n + 1, n + 2, \dots$$

*Biết rằng $$S_k = k$$, với $$k = 1, 2, 3, \dots, n$$. Tính $$S_{n+1}$$.*

*Lời giải.* Kí hiệu

$$\begin{cases}
\sigma_1 = x_1 + x_2 + \cdots + x_n, \\
\sigma_2 = x_1 x_2 + x_1 x_3 + \cdots + x_{n-1} x_n, \\
\sigma_3 = x_1 x_2 x_3 + x_1 x_2 x_4 + \cdots + x_{n-2} x_{n-1} x_n, \\
\dots \\
\sigma_n = x_1 x_2 x_3 \cdots x_n.
\end{cases}$$

Xét đa thức

$$f(x) = \prod_{i=1}^n (x - x_i) = x^n + \sum_{j=1}^n c_j x^{n-j},$$

trong đó

$$c_j = (-1)^j \sigma_j, \qquad j = 1, 2, \dots, n.$$

Theo Đồng nhất thức Newton, ta có

$$S_1 + c_1 = 0 \iff 1 - \sigma_1 = 0 \iff \sigma_1 = 1$$

và, với mọi $$k = 2, 3, \dots, n$$

$$\begin{aligned}
S_k + S_{k-1} c_1 + S_{k-2} c_2 + \cdots + S_2 c_{k-2} + S_1 c_{k-1} + k c_k &= 0 \\
\iff S_k + \sum_{j=1}^{k-1} S_{k-j} c_j + k c_k = 0 \iff k + \sum_{j=1}^{k-1} (k - j) c_j + k c_k &= 0 \\
\iff k c_k = -k - \sum_{j=1}^{k-1} (k - j) c_j \iff c_k = -1 - \frac{1}{k} \sum_{j=1}^{k-1} (k - j) c_j & \\
\iff (-1)^k \sigma_k = -1 - \frac{1}{k} \sum_{j=1}^{k-1} (k - j)(-1)^j \sigma_j. &
\end{aligned}$$

Vậy

$$\begin{cases}
\sigma_1 = 1 \\
\sigma_k = (-1)^{k+1} + \frac{(-1)^k}{k} \sum_{j=1}^{k-1} (-1)^{j+1} (k - j) \sigma_j, \quad k = 2, 3, \dots, n.
\end{cases}$$

Cũng theo Đồng nhất thức Newton, ta có

$$\begin{aligned}
S_{n+1} + S_n c_1 + S_{n-1} c_2 + \cdots + S_2 c_{n-1} + S_1 c_n = 0 &\iff S_{n+1} + \sum_{j=1}^n S_{n-j+1} c_j = 0 \\
&\iff S_{n+1} + \sum_{j=1}^n (n - j + 1)(-1)^j \sigma_j = 0 \\
&\iff S_{n+1} = -\sum_{j=1}^n (n - j + 1)(-1)^j \sigma_j. \qquad (12)
\end{aligned}$$

Suy ra

$$S_{n+1} = \sum_{j=1}^n (-1)^{j+1} (n - j + 1)\sigma_j. \qquad (13)$$

Lưu ý rằng, giá trị của các $$\sigma_k$$ không phụ thuộc vào biến $$x$$. Do đó

$$\sigma_n = (-1)^{n+1} + \frac{(-1)^n}{n} \cdot S_n. \qquad (14)$$

Bởi (13) và (14), ta có

$$S_{n+1} = \sum_{j=1}^n (n - j + 1) \cdot (-1)^{j+1} \cdot \left((-1)^{j+1} + \frac{(-1)^j}{j} \cdot S_j\right).$$

Suy ra

$$S_{n+1} = \sum_{j=1}^n (n - j + 1) \cdot \left(1 - \frac{S_j}{j}\right), \qquad n \ge 1, \qquad (15)$$

với $$S_1 = 0$$.

Ngoài ra, (15) còn được viết lại dưới dạng

$$S_{n+1} = \sum_{j=1}^{n-1} (n - j + 1) \cdot \left(1 - \frac{S_j}{j}\right) + \left(1 - \frac{S_n}{n}\right), \qquad n \ge 2, \qquad (16)$$

với $$S_1 = 0, S_2 = 1$$.

Với $$n \ge 2$$, từ (16), lần lượt thay chỉ số $$n + 1$$ bởi $$n, n - 1$$, ta có

$$S_n = \sum_{j=1}^{n-1} (n - j) \cdot \left(1 - \frac{S_j}{j}\right), \qquad (17)$$

$$\begin{aligned}
S_{n-1} &= \sum_{j=1}^{n-2} (n - j - 1) \cdot \left(1 - \frac{S_j}{j}\right) = \sum_{j=1}^{n-2} (n - j - 1) \cdot \left(1 - \frac{S_j}{j}\right) + 0 \\
&= \sum_{j=1}^{n-2} (n - j - 1) \cdot \left(1 - \frac{S_j}{j}\right) + (n - (n - 1) - 1)\left(1 - \frac{S_{n-1}}{n - 1}\right).
\end{aligned}$$

Suy ra

$$S_{n-1} = \sum_{j=1}^{n-1} (n - j - 1) \cdot \left(1 - \frac{S_j}{j}\right). \qquad (18)$$

Bởi (16), (17), (18), ta có

$$\begin{aligned}
S_{n+1} + S_{n-1} &= \sum_{j=1}^{n-1} 2(n - j) \cdot \left(1 - \frac{S_j}{j}\right) + \left(1 - \frac{S_n}{n}\right) \\
&= 2 \sum_{j=1}^{n-1} (n - j) \cdot \left(1 - \frac{S_j}{j}\right) + \left(1 - \frac{S_n}{n}\right) = 2S_n + 1 - \frac{S_n}{n} = 1 + \frac{2n - 1}{n} \cdot S_n.
\end{aligned}$$

Do đó, ta thu được phương trình sai phân tuyến tính cấp hai, với hệ số biến thiên

$$\begin{cases}
S_{n+1} - \frac{2n - 1}{n} \cdot S_n + S_{n-1} = 1, \quad n \ge 2 \\
S_1 = 0, \ S_2 = 1.
\end{cases} \qquad (19)$$

Để giải phương trình sai phân này, ta xét hàm sinh sau

$$g(x) = \sum_{n=1}^\infty S_{n+1} x^n.$$

Khi đó, bởi (19), ta có

$$(1 - x)^2 \cdot g(x) = \frac{x}{1 - x} - \int_0^x g(t)\,dt. \qquad (20)$$

Lấy đạo hàm, theo từng vế của (20), ta có

$$-2(1 - x) \cdot g(x) + (1 - x)^2 \cdot g'(x) = \frac{1}{(1 - x)^2} - (g(x) - g(0)), \qquad (21)$$

với $$g(0) = 0$$.

Rút gọn (21), ta được phương trình vi phân tuyến tính cấp một

$$\begin{cases}
(1 - x)^2 \cdot g'(x) + (2x - 1) \cdot g(x) = \frac{1}{(1 - x)^2} \\
g(0) = 0.
\end{cases} \qquad (22)$$

Giải phương trình vi phân (22), ta được nghiệm

$$g(x) = \frac{1 - e^{-\frac{x}{x - 1}}}{(1 - x)^2}.$$

Khai triển hàm này theo Công thức Taylor đối với chuỗi lũy thừa, ta thu được

$$S_{n+1} = \sum_{k=1}^n \frac{(-1)^{k-1}}{k!} C_{n+1}^{k+1}.$$

Bài toán đã được giải quyết.

## 3. Một số đồng nhất thức lượng giác liên quan đến tổng $$S_k(n)$$

Trong phần này, ta xét một trường hợp đặc biệt của tổng (2), với $$n$$ là số nguyên dương tùy ý và $$x_j$$ là hàm cosin theo biến $$j$$. Có thể tương tự đối với những hàm lượng giác khác. Những kết quả tìm được là những đồng nhất thức lượng giác thường gặp trong chương trình toán phổ thông.

Các kết quả dưới đây sẽ giúp ta tính được tổng hữu hạn của một số hàm cosin. Chẳng hạn, tổng sau đây

$$\sum_{j=1}^{\left\lfloor \frac{n-1}{2} \right\rfloor} \cos^k\left(\frac{j\pi}{n}\right), \qquad (23)$$

trong đó $$\lfloor x \rfloor$$ là kí hiệu của số nguyên lớn nhất không vượt quá $$x$$.

Trước hết, cần lưu ý một kết quả quan trọng sau mà chứng minh nó có thể xem, chẳng hạn, trong [5].

**Bổ đề 1.** *Nếu $$f(x) = a_0 + a_1 x + a_2 x^2 + \cdots + a_n x^n + \cdots$$ là hữu hạn hoặc chuỗi vô hạn hội tụ, thì với $$0 \le r < n$$, tổng $$a_r x^r + a_{r+n} x^{r+n} + a_{r+2n} x^{r+2n} + \cdots$$ được xác định bởi công thức*

$$\sum_{j \ge 0} a_{r+jn} x^{r+jn} = \frac{1}{n} \sum_{j=0}^{n-1} z^{-jr} f(z^j x), \qquad (24)$$

*trong đó $$z = e^{\frac{2\pi i}{n}}$$ là nghiệm thứ $$n$$ của $$1$$.*

Ta chứng minh các kết quả sau:

**Định lý 1.** *Giả sử $$n$$ và $$k$$ là hai số nguyên dương. Thế thì*

$$\sum_{j=1}^{\left\lfloor \frac{n-1}{2} \right\rfloor} \cos^{2k}\left(\frac{j\pi}{n}\right) = -\frac{1}{2} + \frac{n}{2^{2k+1}} \sum_{j=-\left\lfloor \frac{k}{n} \right\rfloor}^{\left\lfloor \frac{k}{n} \right\rfloor} C_{2k}^{k+jn}.$$

*Chứng minh.* Áp dụng công thức (24), với $$r = k - n\left\lfloor \frac{k}{n} \right\rfloor$$ và $$f(x) = (1 + x)^{2k}$$. Khi đó, với $$x = 1$$, ta có

$$\sum_{j=-\left\lfloor \frac{k}{n} \right\rfloor}^{\left\lfloor \frac{k}{n} \right\rfloor} C_{2k}^{k+jn} = \frac{1}{n} \sum_{j=0}^{n-1} z^{-j\left(k - n\left\lfloor \frac{k}{n} \right\rfloor\right)} (1 + z^j)^{2k}, \qquad (25)$$

trong đó $$z = e^{\frac{2\pi i}{n}}$$.

Ta có

$$e^{-ir\varphi}(1 + e^{i\varphi})^k = e^{-ir\varphi} e^{\frac{ik\varphi}{2}} \left(e^{-\frac{i\varphi}{2}} + e^{\frac{i\varphi}{2}}\right)^k = 2^k \cos^k\frac{\varphi}{2} \, e^{i\left(\frac{k}{2} - r\right)\varphi}. \qquad (26)$$

Hơn nữa, ta có thể viết

$$z^{-j\left(k - n\left\lfloor \frac{k}{n} \right\rfloor\right)} (1 + z^j)^{2k} = 2^{2k} \cos^{2k}\left(\frac{j\pi}{n}\right) e^{i \cdot 2 \cdot j \cdot \left\lfloor \frac{k}{n} \right\rfloor \cdot \pi}.$$

Khi đó, (25) trở thành

$$\sum_{j=-\left\lfloor \frac{k}{n} \right\rfloor}^{\left\lfloor \frac{k}{n} \right\rfloor} C_{2k}^{k+jn} = \frac{2^{2k}}{n} \sum_{j=0}^{n-1} \cos^{2k}\left(\frac{j\pi}{n}\right). \qquad (27)$$

Bởi tính chất

$$\cos\left(\frac{(n - j)\pi}{n}\right) = -\cos\left(\frac{j\pi}{n}\right), \quad j = 0, 1, 2, \dots, n,$$

nên định lí 1 được chứng minh.

**Định lý 2.** *Giả sử $$n$$ và $$k$$ là hai số nguyên dương sao cho $$n \equiv k \pmod{2}$$. Thế thì*

$$\sum_{j=1}^{\left\lfloor \frac{n-1}{2} \right\rfloor} (-1)^j \cos^k\left(\frac{j\pi}{n}\right) = -\frac{1}{2} + \frac{n}{2^{k+1}} \sum_{j=-\left\lceil \frac{k}{2n} \right\rceil}^{\left\lceil \frac{k}{2n} \right\rceil} C_k^{\frac{k+n}{2} + jn},$$

*trong đó $$[x]$$ là kí hiệu của số nguyên gần nhất của $$x$$, nghĩa là $$[x] = \left\lfloor x + \frac{1}{2} \right\rfloor$$.*

*Chứng minh.* Áp dụng công thức (24) với $$r = \frac{k + n}{2} - n\left\lfloor \frac{k + n}{2n} \right\rfloor$$ và $$f(x) = (1 + x)^k$$. Khi đó, với $$x = 1$$, ta có

$$\sum_{j=-\left\lfloor \frac{k+n}{2n} \right\rfloor}^{\left\lfloor \frac{k+n}{2n} \right\rfloor} C_k^{\frac{k+n}{2} + jn} = \frac{1}{n} \sum_{j=0}^{n-1} z^{-j\left(\frac{k+n}{2} - n\left\lfloor \frac{k+n}{2n} \right\rfloor\right)} (1 + z^j)^k,$$

trong đó $$z = e^{\frac{2\pi i}{n}}$$.

Bởi (26), ta suy ra rằng

$$z^{-j\left(\frac{k+n}{2} - n\left\lfloor \frac{k+n}{2n} \right\rfloor\right)} (1 + z^j)^k = 2^k \cos^k\left(\frac{j\pi}{n}\right) e^{i \cdot j \cdot \pi \left(2\left\lfloor \frac{k+n}{2n} \right\rfloor - 1\right)}.$$

Khi đó, ta có

$$\sum_{j=-\left\lfloor \frac{k+n}{2n} \right\rfloor}^{\left\lfloor \frac{k+n}{2n} \right\rfloor} C_k^{\frac{k+n}{2} + jn} = \frac{2^k}{n} \sum_{j=0}^{n-1} (-1)^j \cos^k\left(\frac{j\pi}{n}\right). \qquad (28)$$

Mặt khác, ta có

$$\begin{aligned}
\sum_{j=0}^{n-1} (-1)^j \cos^k\left(\frac{j\pi}{n}\right) &= 1 + \sum_{j=1}^{\left\lfloor \frac{n-1}{2} \right\rfloor} (-1)^j \cos^k\left(\frac{j\pi}{n}\right) + \sum_{j=1}^{\left\lfloor \frac{n-1}{2} \right\rfloor} (-1)^{n-j} \cos^k\left(\frac{(n - j)\pi}{n}\right) \\
&= 1 + \sum_{j=1}^{\left\lfloor \frac{n-1}{2} \right\rfloor} (-1)^j \cos^k\left(\frac{j\pi}{n}\right) + \sum_{j=1}^{\left\lfloor \frac{n-1}{2} \right\rfloor} (-1)^{n+k-j} \cos^k\left(\frac{j\pi}{n}\right) \\
&= 1 + 2 \sum_{j=1}^{\left\lfloor \frac{n-1}{2} \right\rfloor} (-1)^j \cos^k\left(\frac{j\pi}{n}\right). \qquad (29)
\end{aligned}$$

Bởi (28) và (29), định lí 2 được chứng minh.

**Định lý 3.** *Giả sử $$n$$ và $$k$$ là hai số nguyên dương. Thế thì*

$$\sum_{j=1}^{\left\lfloor \frac{n}{2} \right\rfloor} \cos^{2k}\left(\frac{2j - 1}{n} \cdot \frac{\pi}{2}\right) = -\frac{1}{2} + \frac{n}{2^{2k+1}} \sum_{j=-\left\lfloor \frac{k}{n} \right\rfloor}^{\left\lfloor \frac{k}{n} \right\rfloor} (-1)^j C_{2k}^{k+jn}.$$

*Chứng minh.* Để chứng minh định lí, ta sử dụng công thức sau

$$\sum_{j=1}^{\left\lfloor \frac{n}{2} \right\rfloor} f(2j - 1) = \frac{1}{2} \left(\sum_{j=1}^{n-1} f(j) - \sum_{j=1}^{n-1} (-1)^j f(j)\right), \qquad (30)$$

với $$f(j) = \cos^{2k}\left(\frac{j\pi}{2n}\right)$$.

Bởi định lí 1 (nếu thay $$n$$ bởi $$2n$$) và định lí 2 (nếu thay $$n$$ và $$k$$ bởi $$2n$$ và $$2k$$, theo thứ tự), ta có

$$\begin{aligned}
\sum_{j=1}^{\left\lfloor \frac{n}{2} \right\rfloor} f(2j - 1) &= \frac{1}{2} \left(-\frac{1}{2} + \frac{2n}{2^{2k+1}} \sum_{j=-\left\lfloor \frac{k}{2n} \right\rfloor}^{\left\lfloor \frac{k}{2n} \right\rfloor} C_{2k}^{k+2jn} + \frac{1}{2} - \frac{2n}{2^{2k+1}} \sum_{j=-\left\lfloor \frac{k}{2n} \right\rfloor}^{\left\lfloor \frac{k}{2n} \right\rfloor} C_{2k}^{k+(2j+1)n}\right) \\
&= \frac{n}{2^{2k+1}} \sum_{j=-\left\lfloor \frac{k}{2n} \right\rfloor}^{\left\lfloor \frac{k}{2n} \right\rfloor} \left(C_{2k}^{k+2jn} - C_{2k}^{k+(2j+1)n}\right) = \frac{n}{2^{2k+1}} \sum_{j=-\left\lfloor \frac{k}{n} \right\rfloor}^{\left\lfloor \frac{k}{n} \right\rfloor} (-1)^j C_{2k}^{k+jn}.
\end{aligned}$$

Định lí 3 được chứng minh.

**Hệ quả 4.** *Giả sử $$n$$ là số nguyên dương. Thế thì*

1. $$\sum_{j=1}^{\left\lfloor \frac{n-1}{2} \right\rfloor} \cos^{2n}\left(\frac{j\pi}{n}\right) = -\frac{1}{2} + \frac{n}{2^{2n}} + \frac{n}{2^{2n+1}} C_{2n}^n$$;
2. $$\sum_{j=1}^{\left\lfloor \frac{n-1}{2} \right\rfloor} (-1)^j \cos^n\left(\frac{j\pi}{n}\right) = -\frac{1}{2} + \frac{n}{2^n}$$;
3. $$\sum_{j=1}^{\left\lfloor \frac{n}{2} \right\rfloor} \cos^{2n}\left(\frac{2j - 1}{n} \cdot \frac{\pi}{2}\right) = -\frac{n}{2^{2n}} + \frac{n}{2^{2n+1}} C_{2n}^n$$.

**Hệ quả 5.** *Giả sử $$n$$ và $$k$$ là hai số nguyên dương sao cho $$k < n$$. Thế thì*

1. $$\sum_{j=1}^{\left\lfloor \frac{n-1}{2} \right\rfloor} \cos^{2k}\left(\frac{j\pi}{n}\right) = -\frac{1}{2} + \frac{n}{2^{2k+1}} C_{2k}^k$$;
2. $$\sum_{j=1}^{\left\lfloor \frac{n-1}{2} \right\rfloor} (-1)^j \cos^k\left(\frac{j\pi}{n}\right) = -\frac{1}{2}$$, với $$n \equiv k \pmod{2}$$;
3. $$\sum_{j=1}^{\left\lfloor \frac{n}{2} \right\rfloor} \cos^{2k}\left(\frac{2j - 1}{n} \cdot \frac{\pi}{2}\right) = \frac{n}{2^{2k+1}} C_{2k}^k$$.

Bởi định lí 1, định lí 2, định lí 3, ta thu được một số đồng nhất thức tổ hợp sau:

**Hệ quả 6.** *Giả sử $$k$$ là số nguyên dương. Thế thì*

1. $$\sum_{j=0}^k C_{2k}^{k-j} = \frac{1}{2} C_{2k}^k + 2^{2k-1}$$;
2. $$\sum_{j=0}^{\left\lfloor \frac{k}{2} \right\rfloor} C_{2k}^{k-2j} = \frac{1}{2} C_{2k}^k + 2^{2k-2}$$;
3. $$\sum_{j=0}^{\left\lfloor \frac{k}{3} \right\rfloor} C_{2k}^{k-3j} = \frac{1}{2} C_{2k}^k + \frac{1 + 2^{2k-1}}{3}$$;
4. $$\sum_{j=0}^{\left\lfloor \frac{k}{4} \right\rfloor} C_{2k}^{k-4j} = \frac{1}{2} C_{2k}^k + 2^{2k-3} + 2^{k-2}$$;
5. $$\sum_{j=0}^{\left\lfloor \frac{k}{5} \right\rfloor} C_{2k}^{k-5j} = \frac{1}{2} C_{2k}^k + \frac{\left(3 + \sqrt{5}\right)^k + \left(3 - \sqrt{5}\right)^k + 2^{3k-1}}{5 \cdot 2^k}$$;
6. $$\sum_{j=0}^{\left\lfloor \frac{k}{6} \right\rfloor} C_{2k}^{k-6j} = \frac{1}{2} C_{2k}^k + \frac{3^k + 2^{2k-1} + 1}{6}$$.

**Hệ quả 7.** *Giả sử $$k$$ là số nguyên dương. Thế thì*

1. $$\sum_{j=1}^k C_{2k-1}^{k-j} = 4^{k-1}$$;
2. $$\sum_{j=1}^{\left\lfloor \frac{k}{3} \right\rfloor} C_{2k-3}^{k-3j} = \frac{4^{k-2} - 1}{3}, \quad k > 1$$;
3. $$\sum_{j=1}^{\left\lfloor \frac{k}{5} \right\rfloor} C_{2k-5}^{k-5j} = \frac{4^{k-3} - \frac{\left(\sqrt{5} + 1\right)^{2k-5} - \left(\sqrt{5} - 1\right)^{2k-5}}{5 \cdot 2^{2k-5}}}{5}, \quad k > 2$$.

**Hệ quả 8.** *Giả sử $$k$$ là số nguyên dương. Thế thì*

1. $$\sum_{j=0}^k (-1)^j C_{2k}^{k-j} = \frac{1}{2} C_{2k}^k$$;
2. $$\sum_{j=0}^{\left\lfloor \frac{k}{2} \right\rfloor} (-1)^j C_{2k}^{k-2j} = \frac{1}{2} C_{2k}^k + 2^{k-1}$$;
3. $$\sum_{j=0}^{\left\lfloor \frac{k}{3} \right\rfloor} (-1)^j C_{2k}^{k-3j} = \frac{1}{2} C_{2k}^k + 3^{k-1}$$;
4. $$\sum_{j=0}^{\left\lfloor \frac{k}{4} \right\rfloor} (-1)^j C_{2k}^{k-4j} = \frac{1}{2} C_{2k}^k + \frac{\left(2 + \sqrt{2}\right)^k + \left(2 - \sqrt{2}\right)^k}{4}$$;
5. $$\sum_{j=0}^{\left\lfloor \frac{k}{5} \right\rfloor} (-1)^j C_{2k}^{k-5j} = \frac{1}{2} C_{2k}^k + \frac{\left(5 + \sqrt{5}\right)^k + \left(5 - \sqrt{5}\right)^k}{5 \cdot 2^k}$$.

## Tài liệu

[1] Trịnh Đào Chiến, *Đa thức nội suy Lagrange và Đồng nhất thức Newton dưới góc nhìn của toán phổ thông*, Kỷ yếu hội thảo khoa học “Nghiên cứu và Giảng dạy Toán học phổ thông”, Trường Đại học Khoa học Tự nhiên Thành phố Hồ Chí Minh, 8–9/8/2014.

[2] Trần Nam Dũng, *Những điều thú vị về tổng $$P_k(n) = \sum_{j=1}^n j^k = 1^k + 2^k + \cdots + n^k$$*, Các phương pháp giải toán qua các kỳ thi Olympic, Nhà xuất bản Đại học Quốc gia Thành phố Hồ Chí Minh, 2013.

[3] Nguyễn Mạnh Linh, *Một số vấn đề xung quanh tổng lũy thừa*, Kỷ yếu “Gặp gỡ toán học”, Vũng Tàu, 7/2015.

[4] Mircea Merca, *A note on cosine power sums*, Article 12.5.3 Journal of Integer Sequences, Vol. 15 (2012).

[5] J. Riordan, *Combinatorial Identities*, John Wiley and Sons, 1968.
