---
layout: epsilon_article
issue_slug: "so-18"
slug: "02-tinh-can-bac-hai-cua-mot-so-nhu-the-nao"
section: "Toán học thường thức"
title: "Tính căn bậc hai của một số như thế nào?"
author: "Lý Ngọc Tuệ"
pages: "6–10"
year: 2020
lang: vi
permalink: /epsilon/so-18/tinh-can-bac-hai-cua-mot-so-nhu-the-nao/
---

*Lý Ngọc Tuệ*

**Tóm tắt.** Ai trong chúng ta cũng đã từng học và luyện tập một cách thành thục cách chia 2 số theo từng chữ số ở trong trường học phổ thông. Tuy nhiên với những phép tính khác, chẳng hạn như căn bậc 2 $$\sqrt{X}$$, chúng ta ít khi phải tính toán bằng tay một giá trị cụ thể nào đó, chẳng hạn như $$\sqrt{2,357}$$. Và mỗi khi cần phải tính toán những giá trị cụ thể như vậy, máy tính cầm tay, hay phần mềm tính toán trong máy vi tính hoặc điện thoại có thể cho chúng ta đáp số một cách nhanh chóng. Làm sao những chiếc hộp đen này có thể tính toán được những phép tính này có lẽ là một điều bí ẩn với nhiều người, và đôi khi kết quả nhận được từ chúng lại không chính xác lắm. Một trong những ví dụ khá nổi tiếng là phần mềm Calculator của Microsoft Windows tính ra $$\sqrt{4} = 1,9999999\dots$$ trong một thời gian dài. Lỗi này mãi mới được Microsoft sửa trong khoảng hơn 1 năm trở lại đây.

Trong bài này, chúng ta sẽ tìm hiểu làm sao có thể mở rộng phương pháp tính chia theo từng chữ số để tính chính xác những phép toán khác như tìm căn bậc hai $$\sqrt{X}$$, hay là nghịch đảo của căn bậc hai $$\frac{1}{\sqrt{X}}$$.

## 1. Thuật toán tính chia theo từng chữ số

Cho hai số dương $$X, Y > 0$$ và $$b \ge 2$$ là một cơ số cố định. Gọi $$Z = \frac{X}{Y}$$ là thương số của phép chia $$X$$ cho $$Y$$, được biểu diễn dưới dạng chuẩn hóa với cơ số $$b \ge 2$$:

$$Z = b^e \cdot \overline{z_0, z_1 z_2 \dots}, \quad z_i \in \{0, 1, \dots, b-1\}, \; z_0 \neq 0. \tag{1.1}$$

Đặt $$Z_n$$ là $$(n+1)$$ chữ số đầu tiên của $$Z$$:

$$Z_n = \overline{z_0, z_1 z_2 \dots z_n},$$

chúng ta có được mối liên hệ hiển nhiên giữa $$Z_n$$ và $$Z_{n-1}$$ như sau:

$$Z_n = Z_{n-1} + z_n b^{-n}. \tag{1.2}$$

Bên cạnh đó, $$Z$$ và $$Z_n$$ bị chặn hiển nhiên bởi bất đẳng thức:

$$Z_n \le b^{-e} Z < Z_n + b^{-n}. \tag{1.3}$$

Phần dư thứ $$n$$ của phép chia $$\frac{X}{Y}$$ được định nghĩa như sau:

$$R_n := b^n(X' - Y Z_n) \quad \text{với} \quad X' = b^{-e} X. \tag{1.4}$$

Khi đấy, bất đẳng thức (1.3) tương đương với:

$$0 \le R_n < Y. \tag{1.5}$$

Từ mối quan hệ giữa $$Z_n$$ và $$Z_{n-1}$$ trong (1.2), chúng ta có được công thức truy hồi cho $$R_n$$ như sau:

$$\begin{aligned}
R_n &= b^n(X' - Y Z_n) \\
&= b^n\bigl(X' - Y(Z_{n-1} + z_n b^{-n})\bigr) \\
&= b^n(X' - Y Z_{n-1} - z_n Y b^{-n}) \\
&= b \cdot b^{n-1}(X' - Y Z_{n-1}) - z_n Y \\
&= b R_{n-1} - z_n Y.
\end{aligned} \tag{1.6}$$

Thay thế (1.6) vào điều kiện (1.5):

$$0 \le b R_{n-1} - z_n Y < Y \iff 0 \le \frac{b R_{n-1}}{Y} - z_n < 1.$$

Hay nói một cách khác, $$z_n$$ chính là phần nguyên của $$\frac{b R_{n-1}}{Y}$$, chính là công thức quen thuộc để tìm chữ số thứ $$n$$ của thương số $$Z = \frac{X}{Y}$$:

$$z_n = \left\lfloor \frac{b R_{n-1}}{Y} \right\rfloor. \tag{1.7}$$

Lưu ý rằng khi cơ số $$b = 2$$, công thức (1.7) được đơn giản hóa thành:

$$z_n = \begin{cases} 1, & 2 R_{n-1} \ge Y \\ 0, & 2 R_{n-1} < Y \end{cases}. \tag{1.8}$$

Chúng ta có thể tổng kết lại thuật toán tìm thương của 2 số dương như sau:

**Thuật toán 1.** $$\frac{X}{Y} = b^e \cdot \overline{z_0, z_1 z_2 \dots}$$ là thương số của phép chia $$X$$ cho $$Y$$ được biểu diễn với cơ số $$b \ge 2$$ có thể được tìm thấy như sau:

1. $$e$$ là số nguyên lớn nhất sao cho $$b^e Y \le X$$,
2. $$\begin{cases} z_n = \left\lfloor \dfrac{b R_{n-1}}{Y} \right\rfloor \\ R_n = b R_{n-1} - z_n Y \end{cases}$$, với điều kiện ban đầu $$R_{-1} = b^{-e} X$$.

## 2. Thuật toán tính căn bậc hai theo từng chữ số

Áp dụng phân tích như ở phần trước, với một số dương cho trước $$X > 0$$, đặt $$Z = \sqrt{X}$$ là căn bậc hai của $$X$$, được biểu diễn dưới dạng chuẩn hóa với cơ số $$b \ge 2$$ như (1.1).

Chúng ta định nghĩa phần dư thứ $$n$$ của phép tính căn bậc 2 $$\sqrt{X}$$ bởi:

$$R_n := b^n(X' - Z_n^2) \quad \text{với} \quad X' = b^{-2e} X. \tag{2.1}$$

Từ (1.3), ta suy ra được các chặn trên và dưới của phần dư $$R_n$$ như sau:

$$\begin{aligned}
0 \le R_n &= b^n(X' - Z_n^2) \\
&= b^n\bigl(\sqrt{X'} - Z_n\bigr)\bigl(\sqrt{X'} + Z_n\bigr) \\
&= b^n(b^{-e} Z - Z_n)(b^{-e} Z + Z_n) \\
&< b^n b^{-n}(2 Z_n + b^{-n}) \\
&= 2 Z_n + b^{-n}.
\end{aligned} \tag{2.2}$$

Tương tự như ở phần trước, công thức truy hồi cho $$R_n$$ cũng được tính dựa vào (1.2) như sau:

$$\begin{aligned}
R_n &= b^n(X' - Z_n^2) \\
&= b^n\bigl(X' - (Z_{n-1} + z_n b^{-n})^2\bigr) \\
&= b^n\bigl(X' - (Z_{n-1}^2 + 2 z_n Z_{n-1} b^{-n} + z_n^2 b^{-2n})\bigr) \\
&= b^n(X' - Z_{n-1}^2) - (2 z_n Z_{n-1} + z_n^2 b^{-n}) \\
&= b R_{n-1} - (2 z_n Z_{n-1} + z_n^2 b^{-n}).
\end{aligned} \tag{2.3}$$

Dựa vào công thức truy hồi này, chúng ta có được công thức tìm chữ số thứ $$n$$ như sau:

$$z_n = \max\bigl\{ d \in \{0, 1, \dots, b-1\} : 2 d Z_{n-1} + d^2 b^{-n} \le b R_{n-1} \bigr\}. \tag{2.4}$$

Để thấy được tính đúng đắn của công thức (2.4), giả sử như chúng ta chọn chữ số $$z_n$$ sao cho:

$$2(z_n + 1) Z_{n-1} + (z_n + 1)^2 b^{-n} \le b R_{n-1}. \tag{2.5}$$

Lưu ý rằng điều kiện (2.5) là đủ tổng quát vì $$2 d Z_{n-1} + d^2 b^{-n}$$ là hàm đơn điệu tăng với $$d \in [0, b]$$. Áp dụng (2.5) vào (2.3), ta có được:

$$\begin{aligned}
R_n &= b R_{n-1} - (2 z_n Z_{n-1} + z_n^2 b^{-n}) \\
&\ge \bigl(2(z_n + 1) Z_{n-1} + (z_n + 1)^2 b^{-n}\bigr) - (2 z_n Z_{n-1} + z_n^2 b^{-n}) \\
&= 2 Z_{n-1} + 2 z_n b^{-n} + b^{-n} \\
&= 2(Z_{n-1} + z_n b^{-n}) + b^{-n} \\
&= 2 Z_n + b^{-n},
\end{aligned}$$

trái với (2.2). $$\square$$

Khi cơ số $$b = 2$$, công thức (2.4) có thể được đơn giản hóa thành:

$$z_n = \begin{cases} 1, & 2 R_{n-1} \ge 2 Z_{n-1} + b^{-n} \\ 0, & 2 R_{n-1} < 2 Z_{n-1} + b^{-n} \end{cases}. \tag{2.6}$$

Để ý rằng với công thức (1.7) cho phép chia không phụ thuộc vào các chữ số trước của thương số, mà chỉ phụ thuộc vào phần dư $$R_{n-1}$$ và số bị chia $$Y$$. Tuy nhiên, công thức (2.4) tìm chữ số thứ $$n$$ cho $$\sqrt{X}$$ phụ thuộc vào cả phần dư $$R_{n-1}$$ và kết quả $$Z_{n-1}$$ của các bước trước đấy.

Chúng ta có thể tổng kết lại thuật toán tìm căn bậc 2 của số dương $$X$$:

**Thuật toán 2.** $$\sqrt{X} = b^e \cdot \overline{z_0, z_1 z_2 \dots}$$ là căn bậc hai của $$X$$ được biểu diễn với cơ số $$b \ge 2$$ có thể được tìm thấy như sau:

1. $$e$$ là số nguyên lớn nhất sao cho $$b^{2e} \le X$$,
2. $$\begin{cases} z_n &= \max\{ d \in \{0, 1, \dots, b-1\} : 2 d Z_{n-1} + d^2 b^{-n} \le b R_{n-1} \} \\ R_n &= b R_{n-1} - (2 z_n Z_{n-1} + z_n^2 b^{-n}) \end{cases}$$

với điều kiện ban đầu $$\begin{cases} Z_{-1} &= 0 \\ R_{-1} &= b^{-2e} X \end{cases}$$.

## 3. Thuật toán tính nghịch đảo của căn bậc hai theo từng chữ số

Với một số dương cho trước $$X > 0$$, đặt $$Z = \frac{1}{\sqrt{X}}$$ là nghịch đảo của căn bậc hai của $$X$$, được biểu diễn dưới dạng chuẩn hóa với cơ số $$b \ge 2$$ như (1.1).

Chúng ta định nghĩa phần dư thứ $$n$$ của phép tính nghịch đảo của căn bậc 2 $$\frac{1}{\sqrt{X}}$$ bởi:

$$R_n := b^n(1 - X' Z_n^2) \quad \text{với} \quad X' = b^{-2e} X. \tag{3.1}$$

Từ (1.3), ta suy ra được các chặn trên và dưới của phần dư $$R_n$$ như sau:

$$\begin{aligned}
0 \le R_n &= b^n(1 - X' Z_n^2) \\
&= b^n\bigl(1 - \sqrt{X'} Z_n\bigr)\bigl(1 + \sqrt{X'} Z_n\bigr) \\
&\le b^n \sqrt{X'} (b^{-e} Z - Z_n) \cdot 2 \\
&< 2 b^n b^{-n} \sqrt{X'} \\
&= 2 \sqrt{X'}.
\end{aligned} \tag{3.2}$$

Công thức truy hồi cho $$R_n$$ được tính dựa vào (1.2) như sau:

$$\begin{aligned}
R_n &= b^n(1 - X' Z_n^2) \\
&= b^n\bigl(1 - X'(Z_{n-1} + z_n b^{-n})^2\bigr) \\
&= b^n\bigl(1 - X'(Z_{n-1}^2 + 2 z_n Z_{n-1} b^{-n} + z_n^2 b^{-2n})\bigr) \\
&= b^n(1 - X' Z_{n-1}^2) - X'(2 z_n Z_{n-1} + z_n^2 b^{-n}) \\
&= b R_{n-1} - X'(2 z_n Z_{n-1} + z_n^2 b^{-n}).
\end{aligned} \tag{3.3}$$

**Bài tập 3.** Chứng minh tính đúng đắn của công thức tìm chữ số thứ $$n$$ cho nghịch đảo của căn bậc 2 của $$X$$:

$$z_n = \max\bigl\{ d \in \{0, 1, \dots, b-1\} : X'(2 d Z_{n-1} + d^2 b^{-n}) \le b R_{n-1} \bigr\}. \tag{3.4}$$

**Thuật toán 4.** $$\frac{1}{\sqrt{X}} = b^e \cdot \overline{z_0, z_1 z_2 \dots}$$ là nghịch đảo của căn bậc hai của $$X$$ được biểu diễn với cơ số $$b \ge 2$$ có thể được tìm thấy như sau:

1. $$e$$ là số nguyên lớn nhất sao cho $$b^{2e} X \le 1$$,
2. $$\begin{cases} z_n &= \max\{ d \in \{0, 1, \dots, b-1\} : b^{-2e} X \cdot (2 d Z_{n-1} + d^2 b^{-n}) \le b R_{n-1} \} \\ R_n &= b R_{n-1} - b^{-2e} X \cdot (2 z_n Z_{n-1} + z_n^2 b^{-n}) \end{cases}$$

với điều kiện ban đầu $$\begin{cases} Z_{-1} &= 0 \\ R_{-1} &= 1 - b^{-2e} X \end{cases}$$.

**Bài tập 5.** Tìm thuật toán để tính căn bậc 3 $$\sqrt[3]{X}$$ theo từng chữ số.

**Bài tập 6.** Tìm thuật toán tổng quát để tính căn bậc $$n$$ $$\sqrt[n]{X}$$ theo từng chữ số.

## Tài liệu

1. M. D. Ercegovac, T. Lang, *Digital Arithmetic*, Morgan Kaufmann (2004).
2. J. M. Muller, *Elementary Functions - Algorithms and Implementation*, ed. 3, Birkhäuser (2016).
3. J. M. Muller et. al., *Handbook of Floating-Point Arithmetic*, Birkhäuser Basel (2018).
