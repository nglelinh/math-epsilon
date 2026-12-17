---
layout: epsilon_article
issue_slug: "so-21"
slug: "10-mot-so-dang-toan-su-dung-tinh-chat-cua-phan-nguyen-va-phan-le"
section: "TOÁN OLYMPIC"
title: "Một số dạng toán sử dụng tính chất của phần nguyên và phần lẻ"
author: "Đào Xuân Luyện (Trường THPT chuyên Lê Quý Đôn - Bình Định)"
pages: "109–130"
year: 2022
lang: vi
permalink: /epsilon/so-21/10-mot-so-dang-toan-su-dung-tinh-chat-cua-phan-nguyen-va-phan-le/
---

Xấp xỉ một số thực gần với một số nguyên mà số nguyên đó không lớn hơn số thực ban đầu là bài toán thường gặp trong cuộc sống, như tính chẵn số năm trong bài toán lãi suất hay số năm trong sự khảo sát tỉ lệ tăng dân số của một địa phương, một quốc gia hay thế giới. Trong các bài toán để phát triển tính đam mê toán học và kích thích sự sáng tạo cho học sinh thì bài toán liên quan đến phần nguyên và phần lẻ của một số thực cũng góp phần quan trọng cho vấn đề này. Các bài toán thi Olympic các cấp cũng được tạo ra để phát huy năng lực sáng tạo của học sinh.

---

## 1. Nội dung

Trước tiên chúng ta nhắc lại khái niệm phần nguyên và một số tính chất có sử dụng trong bài viết để người đọc tiện theo dõi.

### 1.1. Định nghĩa

Với mọi số thực $$x$$ ta gọi phần nguyên của $$x$$ là số nguyên, ký hiệu $$[x]$$ thỏa mãn

1. $$[x] \leqslant x$$.
2. $$\forall n \in \mathbb{Z}, n \leqslant x \Rightarrow n \leqslant [x]$$.

Hay nói cách khác: Phần nguyên của $$x$$ là số nguyên lớn nhất không vượt quá $$x$$.

Ta gọi $$\{x\} = x - [x]$$ là phần lẻ của $$x$$.

**Nhận xét.**
- Với mọi $$x$$ ta có: $$x = [x] + \{x\}$$. Trong đó $$[x] \in \mathbb{Z}, 0 \leqslant \{x\} < 1$$.
- Phần nguyên và phần lẻ của một số thực $$x$$ được xác định và duy nhất.
- Số $$x$$ nguyên khi và chỉ khi $$[x] = x \Leftrightarrow \{x\} = 0$$.

*Ví dụ:*
- $$x = 2,53 \Rightarrow [x] = 2, \{x\} = 0,53$$
- $$x = -3,65 \Rightarrow [x] = -4, \{x\} = 0,35$$

### 1.2. Tính chất

Sử dụng định nghĩa của phần nguyên, ta dễ dàng chứng minh được các tính chất sau:

- Với mọi $$x$$ không nguyên thì $$[-x] = -[x] - 1$$.
- Với mọi $$x, y$$ ta có:
  - Nếu $$x < y$$ thì $$[x] \leqslant [y]$$.
  - Nếu $$m \in \mathbb{Z}$$ thì $$[m + x] = m + [x]$$.
  - $$[x] + [y] \leqslant [x + y]$$.
  - Nếu $$m$$ là số nguyên dương thì $$\left[\frac{[x]}{m}\right] = \left[\frac{x}{m}\right]$$.

Tiếp theo sử dụng tính chất của phần nguyên và phần lẻ, ta đi xét các dạng toán sau.

### 1.3. Tìm phần nguyên của một số

Chúng ta bắt đầu từ bài toán tìm phần nguyên của một số theo định nghĩa.

**Bài toán 1.** *Tìm phần nguyên của số sau*

$$
A = \frac{1}{1 \cdot 2} + \frac{1}{2 \cdot 3} + \dots + \frac{1}{n(n+1)}, \quad \text{với } n \text{ là số nguyên dương cho trước.}
$$

*Lời giải.* Dễ dàng biến đổi được $$0 \leqslant A = 1 - \frac{1}{n+1} < 1$$. Từ đó có $$[A] = 0$$. $$\square$$

**Nhận xét.** Một bài toán đơn giản học sinh trung học cơ sở có thể dễ dàng giải được chỉ cần hiểu được khái niệm phần nguyên của một số. Tuy nhiên khai thác kết quả ta có thể dễ dàng tìm phần nguyên của các số sau.

**Bài toán 1.1.** Tìm phần nguyên của số sau

$$
B = \frac{1}{1^2} + \frac{1}{2^2} + \dots + \frac{1}{2021^2}
$$

Với học sinh Trung học phổ thông ta có thể mở rộng một lớp các bài toán sau:

**Bài toán 1.2.** Cho dãy số $$(u_n)$$ là một cấp số cộng có các số hạng đều dương và có công sai dương, tìm phần nguyên của các tổng sau:

1. $$S_n = \sum_{k=1}^n \frac{1}{u_k \cdot u_{k+1}}$$
2. $$P_n = \sum_{k=1}^n \frac{1}{u_k \cdot u_{k+1} \cdot u_{k+2}}$$

Tương tự ta có thể tạo ra được nhiều bài toán khác.

**Bài toán 2.** *Tìm phần nguyên của số*

$$
B_n = 1 + \frac{1}{\sqrt{2}} + \frac{1}{\sqrt{3}} + \dots + \frac{1}{\sqrt{n^2}} \quad \text{với } n \text{ là số nguyên dương, } n \geqslant 2.
$$

*Lời giải.* Với $$k$$ là số nguyên dương, ta có

$$
\frac{1}{\sqrt{k}} > \frac{2}{\sqrt{k+1} + \sqrt{k}} = 2\left(\sqrt{k+1} - \sqrt{k}\right).
$$

Và

$$
\frac{1}{\sqrt{k}} < \frac{2}{\sqrt{k} + \sqrt{k-1}} = 2\left(\sqrt{k} - \sqrt{k-1}\right).
$$

Do đó

$$
2(\sqrt{k+1} - \sqrt{k}) < \frac{1}{\sqrt{k}} < 2(\sqrt{k} - \sqrt{k-1}) \quad \text{với mọi } k \text{ nguyên dương.}
$$

Suy ra

$$
1 + 2\left(\sqrt{n^2+1} - \sqrt{2}\right) < B_n = \sum_{k=1}^{n^2} \frac{1}{\sqrt{k}} = 1 + \sum_{k=2}^{n^2} \frac{1}{\sqrt{k}} < 1 + 2\left(\sqrt{n^2} - 1\right)
$$

Mà

$$
\begin{cases}
1 + 2\left(\sqrt{n^2+1} - \sqrt{2}\right) > 1 + 2\sqrt{n^2+1} - \sqrt{8} > 1 + 2n - 3 = 2n - 2 \\
1 + 2\left(\sqrt{n^2} - 1\right) = 2n - 1.
\end{cases}
$$

Do đó

$$
[B_n] = 2n - 2 \quad \text{với mọi } n \text{ nguyên dương } n \geqslant 2. \qquad \square
$$

Sử dụng kết quả trên ta có thể sáng tác bài toán:

**Bài toán 3.** *Tìm phần nguyên của số*

$$
A = \frac{1}{\sqrt[3]{4}} + \frac{1}{\sqrt[3]{5}} + \frac{1}{\sqrt[3]{6}} + \dots + \frac{1}{\sqrt[3]{216}}
$$

*Lời giải.* Mỗi số hạng của $$A$$ đều có dạng $$\frac{1}{\sqrt[3]{n}}$$ với $$n$$ nguyên dương, do đó ta đi tìm các bất đẳng thức kiểu sai phân để ước lượng $$\frac{1}{\sqrt[3]{n}}$$.

Ta chứng minh

$$
\frac{3}{2}\left(\sqrt[3]{(n+1)^2} - \sqrt[3]{n^2}\right) < \frac{1}{\sqrt[3]{n}} < \frac{3}{2}\left(\sqrt[3]{n^2} - \sqrt[3]{(n-1)^2}\right) \tag{1}
$$

Ta có

$$
(1) \Leftrightarrow 3\sqrt[3]{(n+1)^2 n} - 3n < 2 < 3n - 3\sqrt[3]{n(n-1)^2} \Leftrightarrow \begin{cases} 3n + 2 > 3\sqrt[3]{(n+1)^2 n} & (2) \\ 3n - 2 > 3\sqrt[3]{n(n-1)^2}. & (3) \end{cases}
$$

- Bất đẳng thức (2) dễ dàng suy ra từ áp dụng bất đẳng thức Cauchy cho ba số không âm $$n, n+1, n+1$$.
- Bất đẳng thức (3) dễ dàng suy ra từ áp dụng bất đẳng thức Cauchy cho ba số $$n, n-1, n-1$$.

Áp dụng bất đẳng thức (1) lần lượt với $$n = 4, 5, \dots, 6^3$$ rồi cộng vế theo vế ta được

$$
\frac{3}{2}\left(\sqrt[3]{(6^3+1)^2} - \sqrt[3]{4^2}\right) < A < \frac{3}{2}\left(\sqrt[3]{(6^3)^2} - \sqrt[3]{3^2}\right)
$$

Suy ra

$$
\frac{3}{2}\left(\sqrt[3]{6^3} - \sqrt[3]{2^4}\right) < A < \frac{3}{2}\left(6^2 - \sqrt[3]{8}\right)
$$

Hay $$50 < A < 51$$. Dẫn đến $$[A] = 50$$. $$\square$$

**Bài toán 4.** *Với mỗi số nguyên dương $$a$$ xét dãy số $$(u_n)$$*

$$
\begin{cases}
u_1 = \sqrt{a} \\
u_{n+1} = \sqrt{u_n + a}, \quad n \geqslant 1
\end{cases}
$$

*Chứng minh rằng $$u_n < \frac{1 + \sqrt{4a+1}}{2}$$ (1) với mọi $$n$$ nguyên dương.*

*Lời giải.* Ta chứng minh bất đẳng thức (1) bằng phương pháp quy nạp.

- Với $$n = 1$$, rõ ràng $$u_1 = \sqrt{a} = \frac{\sqrt{4a}}{2} < \frac{1 + \sqrt{4a+1}}{2}$$, do đó (1) đúng với $$n = 1$$.
- Giả sử (1) đúng với $$n = k, k \geqslant 1$$ nghĩa là $$u_k < \frac{1 + \sqrt{4a+1}}{2}$$. Khi đó

$$
u_{k+1} = \sqrt{u_k + a} < \sqrt{a + \frac{1 + \sqrt{4a+1}}{2}} = \sqrt{\frac{4a + 2 + 2\sqrt{4a+1}}{4}} = \frac{1 + \sqrt{4a+1}}{2}.
$$

Do đó, (1) đúng với $$n = k+1$$.

Theo nguyên lý quy nạp toán học (1) đúng với mọi số nguyên dương $$n$$. $$\square$$

Từ kết quả trên, chúng ta có thể tìm được phần nguyên của một số số có dạng $$\sqrt{a + \sqrt{a + \dots + \sqrt{a}}}$$ có $$n$$ dấu căn.

### 1.4. Một số dạng toán phương trình liên quan đến hàm nguyên - hàm lẻ

Trên các tài liệu đã xuất bản có nhiều dạng phương trình, hệ phương trình liên quan đến phần nguyên và phần lẻ, trong mục này tác giả chỉ đưa vào một số dạng toán mà tác giả sáng tác mà tác giả ít thấy trên các tài liệu.

**Bài toán 5 (Bài T7/517 Tạp chí Toán học và Tuổi trẻ - Bài của tác giả đề nghị).** *Tìm tất cả các số thực $$x$$ sao cho $$\left\{\frac{2x^2 - 5x + 2}{x^2 - x + 1}\right\} = \frac{1}{2}$$, trong đó $$\{a\}$$ là ký hiệu phần lẻ của số thực $$a$$.*

*Lời giải.* Đặt $$y = \frac{2x^2 - 5x + 2}{x^2 - x + 1}$$ (1).

Vì $$x^2 - x + 1 = \left(x - \frac{1}{2}\right)^2 + \frac{3}{4} > 0$$ với mọi số thực $$x$$ nên biểu thức $$y$$ xác định với mọi số thực $$x$$.

Xem (1) là phương trình ẩn $$x$$ và $$y$$ là tham số, ta tìm $$y$$ để phương trình có nghiệm.

Ta có phương trình (1) tương đương với phương trình $$(y-2)x^2 - (y-5)x + y - 2 = 0$$ (2).

- Nếu $$y = 2$$ thì phương trình (2) có nghiệm $$x = 0$$.
- Nếu $$y \neq 2$$ thì phương trình (2) là phương trình bậc hai. Phương trình (2) có nghiệm khi và chỉ khi biệt thức $$\Delta = (-y-1)(3y-9) \geqslant 0 \Leftrightarrow -1 \leqslant y \leqslant 3$$.

Kết hợp cả hai trường hợp thì phương trình (2) hay phương trình (1) có nghiệm khi và chỉ khi $$-1 \leqslant y \leqslant 3$$.

Do $$-1 \leqslant y \leqslant 3$$ nên $$[y]$$ (số nguyên lớn nhất không vượt quá $$y$$) thuộc tập $$\{-1; 0; 1; 2; 3\}$$.

Vì $$\{y\} = y - [y]$$ nên lần lượt thay $$[y] = -1, 0, 1, 2, 3$$ vào và giải các phương trình tương ứng, ta được tập các giá trị $$x$$ cần tìm là

$$
S = \left\{\frac{11 \pm \sqrt{21}}{10}; \frac{3 \pm \sqrt{5}}{2}; \frac{7 \pm 3\sqrt{5}}{2}; \frac{-5 \pm \sqrt{21}}{2}\right\}. \qquad \square
$$

**Nhận xét.** Phương pháp giải ở đây kết hợp giữa tính chất của phần nguyên và miền giá trị của hàm số. Các bạn có thể theo dõi cách giải khác trên tạp chí nói trên với số Tháng 11 năm 2020.

**Bài toán 6.** *Giải phương trình $$\left\{\frac{1 - \sin x}{\sin x + \cos x + 2}\right\} = \frac{1}{2}$$ (1).*

*Lời giải.* Đặt $$A = \left[\frac{1 - \sin x}{\sin x + \cos x + 2}\right]$$.

Từ định nghĩa phần nguyên ta có

$$
\begin{aligned}
A &= \frac{1 - \sin x}{\sin x + \cos x + 2} - \left\{\frac{1 - \sin x}{\sin x + \cos x + 2}\right\} \\
&= \frac{1 - \sin x}{\sin x + \cos x + 2} - \frac{1}{2} = \frac{-3\sin x - \cos x}{2(\sin x + \cos x + 2)}
\end{aligned}
$$

Khi đó, ta có $$(2A + 3)\sin x + (2A + 1)\cos x = -4A$$ (2).

Phương trình (2) có nghiệm khi và chỉ khi

$$
\begin{aligned}
&(2A + 3)^2 + (2A + 1)^2 \geqslant (-4A)^2 \\
\Leftrightarrow\ &4A^2 - 8A - 5 \leqslant 0 \\
\Leftrightarrow\ &-\frac{1}{2} \leqslant A \leqslant \frac{5}{2}.
\end{aligned}
$$

Vì $$A$$ nguyên nên $$A \in \{0; 1; 2\}$$.

- Với $$A = 0$$, thay vào (2) có $$3\sin x + \cos x = 0 \Leftrightarrow x = \arctan\left(\frac{-1}{3}\right) + k\pi$$.
- Với $$A = 1$$, thay vào (2) có $$5\sin x + 3\cos x = -4$$. Phương trình có nghiệm

$$
\left[\begin{array}{l} x = \alpha - \beta + k2\pi \\ x = \pi + \alpha - \beta + k2\pi \end{array}\right. \quad \text{với } \alpha = -\arcsin\frac{4}{\sqrt{34}}; \ \beta = \arccos\frac{5}{\sqrt{34}}.
$$

- Với $$A = 2$$ ta có phương trình $$7\sin x + 5\cos x = -8$$. Phương trình có nghiệm

$$
\left[\begin{array}{l} x = \varphi - \psi + k2\pi \\ x = \pi - \varphi - \psi + k2\pi \end{array}\right. \quad \text{với } \varphi = \arcsin\frac{8}{\sqrt{74}}; \ \psi = \arccos\frac{7}{\sqrt{74}}. \qquad \square
$$

Tương tự ta có thể sáng tác bài toán sau:

**Bài toán 2.1.** Tìm tất cả các số thực $$x$$ sao cho $$\left\{\frac{\lvert 2x - 1\rvert}{\sqrt{x^2 - x + 1}}\right\} = \frac{1}{2}$$, trong đó $$\{a\}$$ là ký hiệu phần lẻ của số thực $$a$$.

**Bài toán 2.2.** Tìm tất cả các số thực $$x$$ sao cho $$\left\{\frac{5x^2 - 4x + 2}{x^2 + 1}\right\} = \frac{1}{3}$$, trong đó $$\{a\}$$ là ký hiệu phần lẻ của số thực $$a$$.

**Bài toán 7 (Tạp chí Pi).** *Cho hai đa thức $$P(x) = x^3 - 4x^2 + 39x - 46$$ và $$Q(x) = x^3 + 3x^2 + 4x - 3$$.*

1. *Chứng minh rằng cả hai đa thức đều có duy nhất nghiệm thực.*
2. *Ký hiệu $$\alpha, \beta$$ tương ứng là nghiệm thực của $$P(x)$$ và $$Q(x)$$. Chứng minh rằng $$\{\alpha\} > \{\beta\}^2$$.*

*Lời giải.* Sử dụng tính liên tục và tính đơn điệu của hai đa thức suy ra $$P(x)$$ có nghiệm thực duy nhất $$\alpha$$ thuộc khoảng $$(1; 2)$$ và $$Q(x)$$ có nghiệm thực duy nhất $$\beta$$ thuộc khoảng $$(0; 1)$$. Do đó $$\{\alpha\} = \alpha - 1; \{\beta\} = \beta$$.

Vì thế, ta cần chứng minh $$\alpha - 1 > \beta^2 \Leftrightarrow \alpha > \beta^2 + 1$$.

Vì $$\beta$$ là nghiệm của $$Q(x)$$ nên $$0 = Q(\beta) = \beta^3 + 3\beta^2 + 4\beta - 3$$ (1).

Ta có:

$$
(1) \Leftrightarrow \beta^3 + 4\beta = 3(1 - \beta^2) \Leftrightarrow (\beta^3 + 4\beta)^2 = 9(1 - \beta^2)^2 \ (0 < \beta < 1) \Leftrightarrow \beta^6 - \beta^4 + 34\beta^2 - 9 = 0. \tag{2}
$$

Ta lại có

$$
\begin{aligned}
P(\beta^2 + 1) &= (\beta^2 + 1)^3 - 4(\beta^2 + 1)^2 + 39(\beta^2 + 1) - 46 \\
&= \beta^6 - \beta^4 + 34\beta^2 - 10 \\
&= -1.
\end{aligned}
$$

Do đó $$P(\beta^2 + 1) \cdot P(2) = (-1) \cdot 24 < 0$$.

Từ đó do $$P(x)$$ là hàm liên tục trên $$\mathbb{R}$$ và $$\alpha$$ là nghiệm duy nhất của $$P(x)$$ nên $$\alpha \in (\beta^2 + 1; 2)$$.

Vì vậy $$\alpha > \beta^2 + 1$$ (đpcm). $$\square$$

*Bình luận:* Trong cách xử lý ở trên ta thấy có các ý rất hay:
- Chuyển bất đẳng thức từ phần lẻ $$\{\alpha\}, \{\beta\}$$ về bất đẳng thức với các số thực bình thường bằng cách ước lượng nghiệm $$\alpha, \beta$$ nhờ sử dụng tính liên tục và đạo hàm.
- Để chứng tỏ $$\alpha > \beta^2 + 1$$ lại sử dụng tính liên tục và duy nhất nghiệm của $$P(x)$$ để suy ra $$\alpha$$ thuộc khoảng $$(\beta^2 + 1; 2)$$.

### 1.5. Phần nguyên, phần lẻ trong các bài toán dãy số

**Bài toán 8 (Chọn đội tuyển KHTN 2011).** *Chọn $$k$$ là số thực dương thỏa mãn $$[k \cdot n^2]$$ là số chính phương với mọi số nguyên dương $$n$$. Chứng minh rằng $$k$$ là số chính phương.*

*Lời giải.* Ta có nhận xét sau:

**Nhận xét.** Dãy số nguyên có giới hạn là $$a$$ thì từ một chỉ số nào đó mọi số hạng của dãy số đều bằng $$a$$.

Đặt $$x_n = \sqrt{[kn^2]}$$ và $$u_{n+1} = x_{n+1} - x_n$$.

Khi đó

$$
\lim u_{n+1} = \lim\left(\sqrt{[k(n+1)^2]} - \sqrt{[kn^2]}\right) = \lim\frac{[k(n+1)^2] - [kn^2]}{\sqrt{[k(n+1)^2]} + \sqrt{[kn^2]}}.
$$

Vì $$\lim_{x \to +\infty} \frac{[x]}{x} = 1$$ nên $$\lim_{n \to +\infty} u_{n+1} = \lim_{n \to +\infty} \frac{k(n+1)^2 - kn^2}{\sqrt{k(n+1)^2} + \sqrt{kn^2}} = \sqrt{k}$$.

Do $$x_n, u_n$$ là dãy các số nguyên và $$(u_n)$$ có giới hạn là $$\sqrt{k}$$ nên kể từ một lúc nào đó trở đi tất cả các số hạng của dãy đó là $$\sqrt{k}$$, vì thế $$\sqrt{k}$$ là số nguyên hay $$k$$ là số chính phương. $$\square$$

**Bài toán 9.** *Cho ba cạnh của tam giác theo thứ tự là các số nguyên $$l, m, n$$ thỏa $$l > m > n$$ và $$\left\{\frac{3^l}{10^4}\right\} = \left\{\frac{3^m}{10^4}\right\} = \left\{\frac{3^n}{10^4}\right\}$$, trong đó $$\{x\}$$ là phần lẻ của $$x$$. Tìm giá trị nhỏ nhất của chu vi tam giác đó.*

*Lời giải.* Từ $$\frac{3^l}{10^4} - \left[\frac{3^l}{10^4}\right] = \frac{3^m}{10^4} - \left[\frac{3^m}{10^4}\right] = \frac{3^n}{10^4} - \left[\frac{3^n}{10^4}\right]$$

Ta có $$3^l \equiv 3^m \equiv 3^n \pmod{10^4} \Leftrightarrow \begin{cases} 3^l \equiv 3^m \equiv 3^n \pmod{2^4} & (1) \\ 3^l \equiv 3^m \equiv 3^n \pmod{5^4} & (2) \end{cases}$$. Từ $$(2, 3) = 1$$ nên từ (1) có $$3^{l-n} \equiv 3^{m-n} \equiv 1 \pmod{2^4}$$.

Gọi $$u$$ là số nguyên dương nhỏ nhất thỏa mãn $$3^u \equiv 1 \pmod{2^4}$$ thì mọi số nguyên dương $$v$$ mà $$3^v \equiv 1 \pmod{2^4}$$ thì $$u \mid v$$.

Chú ý rằng $$3 \equiv 3 \pmod{2^4}; 3^2 \equiv 9 \pmod{2^4}; 3^3 \equiv 27 \pmod{2^4}; 3^4 \equiv 1 \pmod{2^4}$$.

Nên ta có $$u = 4$$. Giả sử rằng $$m - n = 4k$$ với $$k$$ là một số nguyên dương.

Tương tự từ (2) ta có $$3^{m-n} \equiv 1 \pmod{5^4} \Rightarrow 3^{4k} \equiv 1 \pmod{5^4}$$.

Bây giờ ta sẽ tìm $$k$$ sao cho $$3^{4k} - 1 = (1 + 5 \cdot 2^4)^k - 1 \equiv 0 \pmod{5^4}$$.

Có nghĩa là

$$
\begin{aligned}
5k \cdot 2^4 + \frac{k(k-1)}{2} \cdot 5^2 \cdot 2^8 + \frac{k(k-1)(k-2)}{6} \cdot 5^3 \cdot 2^{12} &\equiv 5k + 5^2 k\left[3 + (k-1) \cdot 2^7\right] + \frac{k(k-1)(k-2)}{3} \cdot 5^3 \cdot 2^{12} \\
&\equiv 0 \pmod{5^4}
\end{aligned}
$$

Vậy $$k = 5t$$ thế vào biểu thức trên ta có $$t + 5t\left[3 + (5t-1) \cdot 2^7\right] \equiv 0 \pmod{5^2}$$.

Khi đó $$\begin{cases} k = 5t = 5^3 s \\ m - n = 500s \end{cases}$$ với $$s \in \mathbb{N}^*$$. Tương tự ta cũng có $$l - n = 500r, r \in \mathbb{N}^*, r > s$$.

Vậy ba cạnh yêu cầu là ba cạnh của một tam giác là $$l = 500r + n, m = 500s + n, n$$ tương ứng thỏa mãn là $$n > l - m = 500(r - s)$$.

Khi $$s = 1, r = 2$$ thì chu vi đạt giá trị nhỏ nhất bằng $$(1000 + 501) + (500 + 501) + 501 = 3003$$. $$\square$$

**Bài toán 10.** *Kí hiệu $$\{a\}$$ là phần lẻ của số thực $$a$$ cho trước. Chứng minh rằng tồn tại vô số cặp số tự nhiên $$n$$ và $$m$$ sao cho*

$$
0 < \left\lvert\{n\sqrt{2}\} - \{m\sqrt{2}\}\right\rvert < \frac{1}{2021}
$$

*Lời giải.* Do $$\sqrt{2}$$ là số vô tỉ nên với hai số tự nhiên $$n \neq m$$ thì $$\{n\sqrt{2}\} \neq \{m\sqrt{2}\}$$.

Ngược lại ta có $$n\sqrt{2} - [n\sqrt{2}] = m\sqrt{2} - [m\sqrt{2}] \Leftrightarrow \sqrt{2} = \frac{[n\sqrt{2}] - [m\sqrt{2}]}{n - m}$$ là số hữu tỉ (vô lý).

Với $$n$$ là số tự nhiên, tập hợp các giá trị $$\{n\sqrt{2}\}$$ là một tập hợp vô hạn trong khoảng $$(0; 1)$$ cho nên nếu chia khoảng này thành 2021 khoảng con, mỗi khoảng có độ dài $$\frac{1}{2021}$$ thì có 1 khoảng con chứa vô hạn giá trị có dạng $$\{n\sqrt{2}\}$$ ứng với cặp $$m, n$$ nguyên dương mà $$\{m\sqrt{2}\}$$ và $$\{n\sqrt{2}\}$$ thuộc khoảng này thì $$\left\lvert\{n\sqrt{2}\} - \{m\sqrt{2}\}\right\rvert < \frac{1}{2021}$$.

Vậy có vô số cặp số nguyên dương $$m, n$$ thỏa $$0 < \left\lvert\{n\sqrt{2}\} - \{m\sqrt{2}\}\right\rvert < \frac{1}{2021}$$. $$\square$$

**Nhận xét.** Trong kết quả trên ta có thể thay số 2 bởi một số nguyên dương không chính phương bất kỳ.

**Bài toán 11 (Toán học và tuổi trẻ T10/504).** *Cho dãy số thực được xác định bởi:*

$$
\begin{cases}
x_1 = 1 \\
x_{n+1} = x_n + \frac{1}{2x_n}, \quad n \geqslant 1
\end{cases}
$$

*Chứng minh rằng $$[9x_{81}] = 81$$ (ký hiệu $$[x]$$ là phần nguyên của số thực $$x$$).*

*Lời giải.* Vì $$x_{n+1} = x_n + \frac{1}{2x_n}$$ nên $$x_{n+1}^2 = x_n^2 + \frac{1}{4x_n^2} + 1$$.

Đặt $$H_n = 1 + \frac{1}{2} + \dots + \frac{1}{n}, \ \forall n \in \mathbb{Z}^+$$.

Ta chứng minh $$n \leqslant \sqrt{n} x_n < n + \frac{H_n}{6}, \ n \in \mathbb{Z}^+$$. (1)

Trước hết ta chứng minh $$\sqrt{n} x_n \geqslant n \Leftrightarrow x_n^2 \geqslant n$$. (2)

Chứng minh (2) bằng quy nạp.

- Với $$n = 1$$ thì (2) đúng.
- Giả sử (2) đúng với $$n$$: $$x_n^2 \geqslant n$$. Khi đó $$x_{n+1}^2 \geqslant n + 1 + \frac{1}{4x_n^2} > n + 1$$. Vậy (2) đúng với $$n + 1$$.

Tiếp theo áp dụng (2) ta có

$$
\begin{aligned}
x_n^2 &= x_{n-1}^2 + \frac{1}{4x_{n-1}^2} + 1 = \dots = \\
x_1^2 + (n-1) + \sum_{k=1}^{n-1} \frac{1}{4x_k^2} &\leqslant n + \frac{1}{4} \sum_{k=1}^{n-1} \frac{1}{k} < n + \frac{1}{4} H_n < \left(\sqrt{n} + \frac{1}{6\sqrt{n}} H_n\right)^2
\end{aligned}
$$

Suy ra $$\sqrt{n} x_n \leqslant n + \frac{H_n}{6}$$.

Vậy (1) được chứng minh.

Tiếp theo, dễ dàng chứng minh được $$\frac{1}{x+1} < \ln(x+1) - \ln x, \ \forall x > 0$$.

Do đó $$H_{81} = 1 + \frac{1}{2} + \dots + \frac{1}{81} < 1 + \ln 2 - \ln 1 + \ln 3 - \ln 2 + \dots + \ln 81 - \ln 80 = 1 + \ln 81 < 6$$. (3)

Từ (1) và (3) ta có $$81 \leqslant \sqrt{81} x_{81} < 81 + \frac{H_{81}}{6} < 82$$.

Vậy $$[9x_{81}] = 81$$. $$\square$$

**Bài toán 12.** *Cho dãy số $$u_n$$ xác định bởi $$u_0 = 2$$ và $$u_{n+1} = \frac{2u_n + 1}{u_n + 2}, \ \forall n \in \mathbb{N}$$.*

*Tìm phần nguyên của $$A = \sum_{n=1}^{2021} u_n$$.*

*Lời giải.* Với mọi $$n \in \mathbb{N}$$, ta có $$u_{n+1} - 1 = \frac{u_n - 1}{u_n + 2}$$. Suy ra $$\frac{1}{u_{n+1} - 1} = 1 + \frac{3}{u_n - 1}$$.

Ta có $$u_0 \neq 1 \Rightarrow u_n \neq 1, \ \forall n \in \mathbb{N}$$.

Đặt $$a_n = \frac{1}{u_n - 1}, \ \forall n \in \mathbb{N}$$. Suy ra $$a_0 = 1$$ và $$a_{n+1} = 3a_n + 1, \ \forall n \in \mathbb{N}$$.

Suy ra $$a_n = \frac{3^{n+1} - 1}{2}, \ \forall n \in \mathbb{N}$$.

Suy ra $$u_n = 1 + \frac{2}{3^{n+1} - 1}, \ \forall n \in \mathbb{N}$$.

Ta có $$A = 2021 + \sum_{n=1}^{2021} \frac{2}{3^{n+1} - 1}$$.

Suy ra $$2021 < A < 2021 + \frac{2}{3} \sum_{n=1}^{2021} \frac{1}{3^n}$$.

Vì $$\sum_{n=1}^{2021} \frac{1}{3^n} < \frac{1}{2}$$ nên dẫn đến $$2021 < A < 2022$$.

Vậy phần nguyên của $$A$$ là $$2021$$. $$\square$$

**Bài toán 13.** *Cho dãy số $$\{u_n\}$$ xác định bởi $$\begin{cases} u_0 = 2020 \\ u_{n+1} = \frac{u_n^2}{1 + u_n}, \ \forall n \geqslant 0 \end{cases}$$.*

*Chứng minh rằng $$[u_n] = 2020 - n$$ với $$0 \leqslant n \leqslant 1011$$.*

*Lời giải.* Từ công thức xác định dãy số, ta suy ra $$u_n > 0, \ \forall n$$.

Ta có $$u_{n+1} - u_n = \frac{u_n^2}{1 + u_n} - u_n = -\frac{u_n}{1 + u_n} < 0, \ \forall n \Rightarrow (u_n)$$ là dãy số giảm.

Ta cũng có

$$
u_n = u_0 + \sum_{k=0}^{n-1} (u_{k+1} - u_k) = 2020 - \sum_{k=0}^{n-1} \frac{u_k}{1 + u_k} = 2020 - \sum_{k=0}^{n-1} \left(1 - \frac{1}{1 + u_k}\right) = 2020 - n + \sum_{k=0}^{n-1} \frac{1}{1 + u_k}.
$$

Mặt khác vì $$(u_n)$$ là dãy số giảm nên $$\sum_{k=0}^{n-1} \frac{1}{1 + u_k} < \sum_{k=0}^{n-1} \frac{1}{1 + u_{n-1}} = \frac{n}{1 + u_{n-1}}$$.

Mà $$u_{n+1} = u_n - \frac{u_n}{1 + u_n} > u_n - 1 > \dots > u_0 - (n+1)$$.

Suy ra $$1 + u_{n-1} > 1 + 2020 - (n-1) = 2022 - n$$.

Dẫn đến $$\sum_{k=0}^{n-1} \frac{1}{1 + u_k} < \frac{n}{2022 - n} < 1$$ với mọi $$0 \leqslant n \leqslant 1011$$. Suy ra $$u_n < 2021 - n$$ với mọi $$0 \leqslant n \leqslant 1011$$.

Do đó $$0 \leqslant n \leqslant 1011$$ thì $$[u_n] = 2020 - n$$. $$\square$$

**Bài toán 14 (Olympic 30-4 Năm 2005).** *Tính tổng $$S = \left[\frac{1}{3}\right] + \left[\frac{2}{3}\right] + \left[\frac{2^2}{3}\right] + \dots + \left[\frac{2^{2005}}{3}\right]$$ trong đó $$[x]$$ là số nguyên lớn nhất không vượt quá $$x$$.*

*Lời giải.* Trước hết, ta chứng minh bổ đề sau: Nếu $$a > 0, b > 0$$ với $$a, b$$ không là số nguyên và $$a + b$$ là số nguyên thì $$[a] + [b] = a + b - 1$$.

Thật vậy, theo giả thiết ta có $$\begin{cases} a = m - x \\ b = n - y \end{cases}$$ với $$\begin{cases} m, n \in \mathbb{Z} \\ x, y \in (0; 1) \\ x + y = 1 \end{cases}$$.

Khi đó

$$
\begin{aligned}
[a] + [b] &= [m - x] + [n - y] \\
&= m - 1 + n - 1 \\
&= m - (x + y) + n - 1 = a + b - 1.
\end{aligned}
$$

Ta luôn có $$\frac{2^n}{3} + \frac{2^{n+1}}{3} \in \mathbb{N}, \ \forall n \in \mathbb{N}$$. Áp dụng bổ đề trên ta được

$$
\begin{aligned}
S &= \left[\frac{2^0}{3}\right] + \left[\frac{2}{3}\right] + \left[\frac{2^2}{3}\right] + \dots + \left[\frac{2^{2004}}{3}\right] + \left[\frac{2^{2005}}{3}\right] \\
&= \left(\frac{2^0}{3} + \frac{2^1}{3} - 1\right) + \left(\frac{2^2}{3} + \frac{2^3}{3} - 1\right) + \dots + \left(\frac{2^{2004}}{3} + \frac{2^{2005}}{3} - 1\right) \\
&= \frac{1 + 2 + \dots + 2^{2005}}{3} - 1003 = \frac{2^{2006} - 1}{3} - 1003. \qquad \square
\end{aligned}
$$

Áp dụng bổ đề trên và sử dụng kỹ thuật tương tự ta có thể sáng tác và giải được các bài toán sau:

**Bài toán 7.1.** Tính tổng $$S = \left[\frac{1}{4}\right] + \left[\frac{3}{4}\right] + \left[\frac{3^2}{4}\right] + \dots + \left[\frac{3^{2021}}{4}\right]$$ trong đó $$[x]$$ là số nguyên lớn nhất không vượt quá $$x$$.

**Bài toán 7.2.** Với mỗi số nguyên dương $$n$$, đặt $$S_n = \sum_{k=0}^{2n+1} \left[\frac{4^k}{5}\right]$$. Tìm $$\lim \frac{S_n}{4^n}$$ trong đó $$[x]$$ là số nguyên lớn nhất không vượt quá $$x$$.

**Bài toán 7.3.** Tìm số nguyên dương $$n$$ sao cho $$\left[\frac{1}{3}\right] + \left[\frac{2}{3}\right] + \left[\frac{2^2}{3}\right] + \dots + \left[\frac{2^{2n+1}}{3}\right] = 1370 - n$$ trong đó $$[x]$$ là số nguyên lớn nhất không vượt quá $$x$$.

**Bài toán 15.** *Cho dãy số nguyên dương $$(a_n)_{n=0}^\infty$$ được xác định $$\begin{cases} a_0 = 1 \\ a_{n+1} = a_n + 5 \end{cases}; n \geqslant 0$$. Tính tổng sau:*

$$
S_{2021} = \left[\frac{2^{a_0}}{11}\right] + \left[\frac{2^{a_1}}{11}\right] + \left[\frac{2^{a_2}}{11}\right] + \dots + \left[\frac{2^{a_{2021}}}{11}\right].
$$

*Lời giải.* Ta sử dụng bổ đề sau: Nếu $$a, b$$ là các số không nguyên và $$a + b$$ là một số nguyên thì $$[a] + [b] = a + b - 1$$.

Vì $$\frac{2^{a_k}}{11} + \frac{2^{a_{k+1}}}{11} = \frac{2^{a_k}(1 + 2^5)}{11} = 3 \cdot 2^{a_k}$$ là số nguyên nên áp dụng bổ đề ta có:

$$
\begin{aligned}
&\left[\frac{2^{a_0}}{11}\right] + \left[\frac{2^{a_1}}{11}\right] + \left[\frac{2^{a_2}}{11}\right] + \left[\frac{2^{a_3}}{11}\right] + \dots + \left[\frac{2^{a_{2020}}}{11}\right] + \left[\frac{2^{a_{2021}}}{11}\right] \\
=\ &\left(\frac{2^{a_0}}{11} + \frac{2^{a_1}}{11} - 1\right) + \left(\frac{2^{a_2}}{11} + \frac{2^{a_3}}{11} - 1\right) + \dots + \left(\frac{2^{a_{2020}}}{11} + \frac{2^{a_{2021}}}{11} - 1\right) \\
=\ &\frac{1}{11}\left(2^{a_0} + 2^{a_1} + 2^{a_2} + \dots + 2^{a_{2020}} + 2^{a_{2021}}\right) - 1011
\end{aligned}
$$

Do dãy $$(a_n)$$ là 1 cấp số cộng có công sai $$d = 5$$ nên dãy $$(2^{a_n})$$ là một cấp số nhân có số hạng đầu $$(2^{a_0}) = 2$$ và công bội $$q = 2^5$$ do đó

$$
D_{2021} = \sum_{i=0}^{2021} 2^{a_i} = 2^{a_0} \cdot \frac{(2^5)^{2022} - 1}{2^5 - 1} = \frac{2}{31}\left(2^{10110} - 1\right).
$$

Do đó $$S_{2021} = \frac{2}{341}\left(2^{10110} - 1\right) - 1011$$. $$\square$$

**Nhận xét.** Xuất phát từ một bài toán thi Olympic 30-4 nghiên cứu khi tham khảo bài giải, tác giả đã có thể tổng quát hóa một lớp các bài toán trên và mở rộng. Các bài toán trên là một phần của các mở rộng đó.

**Bài toán 16 (IMO 1968).** *Tính tổng $$\left[\frac{n+1}{2}\right] + \left[\frac{n+2}{2^2}\right] + \left[\frac{n+2^2}{2^3}\right] + \dots + \left[\frac{n+2^k}{2^{k+1}}\right] + \dots$$*

*Lời giải.* Trước hết, ta chứng minh bổ đề sau: Với $$a$$ là số thực, chứng minh rằng

$$
\left[a + \frac{1}{2}\right] = [2a] - [a].
$$

Đặt $$a = n + r$$ với $$n$$ nguyên và $$0 \leqslant r < 1$$ thì $$[a] = n$$.

Nếu $$r < \frac{1}{2}$$ thì $$a + \frac{1}{2} = n + r + \frac{1}{2}$$, $$2a = 2n + 2r$$.

Do $$0 \leqslant 2r < 1, 0 < r + \frac{1}{2} < 1$$ nên $$[2a] = 2n, \left[a + \frac{1}{2}\right] = n$$ nên ta có $$\left[a + \frac{1}{2}\right] = [2a] - [a]$$.

Nếu $$\frac{1}{2} \leqslant r < 1$$ thì $$a + \frac{1}{2} = n + r + \frac{1}{2} = n + 1 + r - \frac{1}{2}$$, $$2a = 2n + 2r = 2n + 1 + 2r - 1$$.

Do $$0 \leqslant r - \frac{1}{2} < 1, 0 \leqslant 2r - 1 < 1$$ nên $$\left[a + \frac{1}{2}\right] = n + 1, [2a] = 2n + 1$$ nên ta cũng có $$\left[a + \frac{1}{2}\right] = [2a] - [a]$$.

Quay trở lại bài toán, ta nhận xét rằng tổng trên thực ra là tổng hữu hạn vì với $$k$$ nguyên dương đủ lớn, chẳng hạn $$k > \log_2 n$$ thì có $$0 < \frac{n + 2^k}{2^{k+1}} < 1$$ nên các số hạng kể từ $$k_0$$ ($$k_0 > [\log_2 n] + 1$$) nào đó đều bằng không.

Áp dụng bổ đề ta có

$$
\left[\frac{n + 2^k}{2^{k+1}}\right] = \left[\frac{n}{2^{k+1}} + \frac{1}{2}\right] = \left[\frac{n}{2^k}\right] - \left[\frac{n}{2^{k+1}}\right]
$$

Lần lượt cho $$k = 0, 1, 2, \dots, k_0, \dots$$ và cộng vế theo vế ta có

$$
\left[\frac{n+1}{2}\right] + \left[\frac{n+2}{2^2}\right] + \left[\frac{n+2^2}{2^3}\right] + \dots + \left[\frac{n+2^k}{2^{k+1}}\right] + \dots = [n] - \left[\frac{n + 2^{k_0+1}}{2^{k_0+2}}\right] = n. \qquad \square
$$

### 1.6. Các bài toán liên quan đến phần nguyên và phần lẻ

**Bài toán 17.** *Cho dãy số $$(x_n)$$ xác định bởi $$x_0 = 1, x_1 = 5, x_{n+1} = 6x_n - x_{n-1}, \ \forall n \geqslant 1$$. Tìm $$\lim x_n \left\{\sqrt{2} x_n\right\}$$, trong đó kí hiệu $$\{a\} = a - [a]$$ là phần lẻ của $$a$$.*

*Lời giải.* Phương trình đặc trưng của dãy $$(x_n)$$ là $$x^2 - 6x + 1 = 0 \Leftrightarrow x = 3 \pm 2\sqrt{2}$$.

Ta có $$x_n = A\left(3 + 2\sqrt{2}\right)^n + B\left(3 - 2\sqrt{2}\right)^n$$.

Với $$x_0 = 1, x_1 = 5$$ ta tìm được $$A = \frac{\sqrt{2}+1}{2\sqrt{2}}, B = \frac{\sqrt{2}-1}{2\sqrt{2}}$$.

Từ đó ta có $$x_n = \frac{\left(\sqrt{2}+1\right)^{2n+1} + \left(\sqrt{2}-1\right)^{2n+1}}{2\sqrt{2}}$$. Suy ra

$$
\begin{aligned}
\sqrt{2}x_n - \left(\sqrt{2}-1\right)^{2n+1} &= \frac{1}{2}\left[\left(\sqrt{2}+1\right)^{2n+1} - \left(\sqrt{2}-1\right)^{2n+1}\right] \\
&= \frac{1}{2}\left[\sum_{k=0}^{2n+1} \left(\sqrt{2}\right)^{2n+1-k} C_{2n+1}^k - \sum_{k=0}^{2n+1} \left(\sqrt{2}\right)^{2n+1-k} (-1)^k C_{2n+1}^k\right] \\
&= \sum_{i=0}^n 2^{n-i} C_{2n+1}^{2i+1} \in \mathbb{Z}.
\end{aligned}
$$

Lại có $$0 < \left(\sqrt{2}-1\right)^{2n+1} < 1$$. Suy ra $$\left\{\sqrt{2} x_n\right\} = \left(\sqrt{2}-1\right)^{2n+1}, n \in \mathbb{N}$$.

Suy ra $$x_n \left\{\sqrt{2} x_n\right\} = \frac{1 + \left(\sqrt{2}-1\right)^{4n+2}}{2\sqrt{2}}$$.

Từ đó ta có $$\lim x_n \left\{\sqrt{2} x_n\right\} = \lim \frac{1 + \left(\sqrt{2}-1\right)^{4n+2}}{2\sqrt{2}} = \frac{1}{2\sqrt{2}}$$. $$\square$$

**Bài toán 18.** *Cho $$k$$ là số nguyên dương, đặt $$a_n = \left[\left(k + \sqrt{k^2+1}\right)^n + \left(\frac{1}{2}\right)^n\right], \ \forall n \in \mathbb{N}$$.*

*Xét dãy $$(s_n)$$ thỏa mãn $$s_n = \sum_{i=1}^n \frac{1}{a_{i-1} a_{i+1}}, \ \forall n \geqslant 1$$. Chứng minh rằng dãy $$(s_n)$$ có giới hạn hữu hạn và tìm giới hạn đó.*

*Lời giải.* Xét dãy $$(b_n)$$ xác định bởi $$b_0 = 2; b_1 = 2k$$ và $$b_{n+1} = 2k b_n + b_{n-1}, \ \forall n \geqslant 1$$.

Khi đó $$b_n = \left(k + \sqrt{k^2+1}\right)^n + \left(k - \sqrt{k^2+1}\right)^n, \ \forall n \in \mathbb{N}$$.

Vì $$b_n < \left(k + \sqrt{k^2+1}\right)^n + \left(\frac{1}{2}\right)^n < b_n + 1$$ và $$b_n \in \mathbb{Z}, \ \forall n \in \mathbb{N}$$ nên ta có

$$
a_n = \left[\left(k + \sqrt{k^2+1}\right)^n + \left(\frac{1}{2}\right)^n\right] = b_n, \ n \in \mathbb{N}.
$$

Khi đó, với mọi $$n \geqslant 1$$ ta có

$$
s_n = \sum_{i=1}^n \frac{1}{a_{i-1} a_{i+1}} = \sum_{i=1}^n \frac{1}{b_{i-1} b_{i+1}} = \frac{1}{2k} \sum_{i=1}^n \frac{b_{i+1} - b_{i-1}}{b_{i-1} b_{i+1}} = \frac{1}{2k} \sum_{i=1}^n \left(\frac{1}{b_{i-1} b_i} - \frac{1}{b_i b_{i+1}}\right) = \frac{1}{2k}\left(\frac{1}{b_0 b_1} - \frac{1}{b_n b_{n+1}}\right)
$$

Từ đó suy ra $$\lim s_n = \frac{1}{8k^2}$$. $$\square$$

**Bài toán 19 (Đề thi HSG tỉnh Bình Định).** *Cho $$a \geqslant 1$$ và dãy số $$(x_n)$$ xác định bởi hệ thức truy hồi $$x_1 = a; x_{n+1} = \frac{x_n^2 - 2\{x_n\}^2}{[x_n]^2}, \ \forall n \geqslant 1$$, trong đó $$[x]$$ là phần nguyên của $$x$$ và $$\{x\}$$ là phần thập phân của $$x$$. Chứng minh rằng dãy số $$(x_n)$$ có giới hạn hữu hạn và tìm giới hạn đó.*

*Lời giải.* **Trường hợp 1:** $$a$$ là số nguyên.

Khi đó $$[a] = a$$ và $$\{a\} = 0$$. Do đó ta có

$$
x_1 = a; \ x_2 = \frac{x_1^2 - 2\{x_1\}^2}{[x_1]^2} = \frac{a^2}{a^2} = 1.
$$

Vậy $$x_n = 1, \ \forall n \geqslant 2$$. Do đó $$\lim x_n = 1$$.

**Trường hợp 2:** $$a$$ là số không nguyên. Khi đó ta có

$$
x_2 = \frac{a^2 - 2\{a\}^2}{[a]^2} = \frac{([a] + \{a\})^2 - 2\{a\}^2}{[a]^2} = \frac{2[a]^2 - \left([a]^2 - 2[a] \cdot \{a\} + \{a\}^2\right)}{[a]^2} = 2 - \left(1 - \frac{\{a\}}{[a]}\right)^2.
$$

Vì $$a > 1$$ nên $$0 < \frac{\{a\}}{[a]} < 1$$. Do đó $$x_2 \in (1; 2)$$.

Chứng minh quy nạp ta được $$x_n \in (1; 2), \ \forall n = 1, 2, 3, \dots$$ (với $$n \geqslant 2$$).

Do đó $$\{x_n\} = x_n - [x_n] = x_n - 1, \ \forall n = 2, 3, \dots$$. Suy ra $$x_{n+1} = \frac{x_n^2 - 2(x_n - 1)^2}{1} = -x_n^2 + 4x_n - 2, \ \forall n = 2, 3, \dots$$.

Khi đó ta có $$2 - x_{n+1} = (2 - x_n)^2 = \dots = (2 - x_2)^{2^{n-1}}$$.

Suy ra $$\lim(2 - x_{n+1}) = \lim(2 - x_2)^{2^{n-1}} = 0$$.

Vậy $$\lim x_n = 2$$. $$\square$$

**Bài toán 4.** *Cho $$f(x) = x^4 + ax^3 + bx^2 + cx + d$$ là đa thức bậc 4 với hệ số nguyên và hệ số cao nhất bằng 1. Biết rằng $$a$$ không chia hết cho 4. Tìm $$\lim \left\{\sqrt[4]{\lvert f(n)\rvert}\right\}$$ khi $$n \to +\infty$$.*

*Lời giải.* Ta có $$f(x) = x^4 + ax^3 + bx^2 + cx + d$$ với $$a, b, c, d \in \mathbb{Z}$$ với $$a$$ không chia hết cho 4.

Đặt $$a = 4k + r$$ với $$r \in \{1; 2; 3\}$$.

Ta có

$$
\begin{aligned}
f(n) &= n^4 + an^3 + bn^2 + cn + d = (n+k)^4 + (a - 4k)n^3 + (b - 6k^2)n^2 + (c - 4k^3)n + d - k^4 \\
&= (n+k)^4 + rn^3 + (b - 6k^2)n^2 + (c - 4k^3)n + d - k^4.
\end{aligned}
$$

Với $$n$$ đủ lớn thì $$rn^3 + (b - 6k^2)n^2 + (c - 4k^3)n + d - k^4 > 0$$.

Suy ra $$f(n) > (n+k)^4$$.

Với $$n$$ đủ lớn thì $$\lvert f(n)\rvert = f(n)$$.

Lại có $$f(n) = n^4 + an^3 + bn^2 + cn + d = (n + k + 1)^4 + [a - 4(k+1)]n^3 + \dots = (n + k + 1)^4 + (r - 4)n^3 + \dots$$

Với $$n$$ đủ lớn thì $$(r - 4)n^3 + \dots < 0 \Rightarrow f(n) < (n + k + 1)^4$$.

Do đó với $$n$$ đủ lớn thì

$$
\begin{aligned}
(n+k)^4 < f(n) < (n + k + 1)^4 &\Rightarrow \left[\sqrt[4]{f(n)}\right] = n + k \\
&\Rightarrow \lim\left\{\sqrt[4]{\lvert f(n)\rvert}\right\} = \lim\left\{\sqrt[4]{f(n)}\right\}.
\end{aligned}
$$

Lại có

$$
\begin{aligned}
\lim\left\{\sqrt[4]{\lvert f(n)\rvert}\right\} &= \lim\left\{\sqrt[4]{f(n)}\right\} \\
&= \lim_{n \to +\infty}\left[\sqrt[4]{f(n)} - (n+k)\right] \\
&= \lim\frac{f(n) - (n+k)^4}{\left[\sqrt[4]{f(n)} + (n+k)\right]\left[\sqrt{f(n)} + (n+k)^2\right]} = \lim\frac{n^3(r + \dots)}{n^3(1+1)(1+1)} \\
&= \frac{r}{4} = \left\{\frac{a}{4}\right\}. \qquad \square
\end{aligned}
$$

**Bài toán 20.** *$$a, b$$ là hai số nguyên dương cho trước. Với một số nguyên dương $$n$$ đặt $$x_n = a^2 n^2 + bn$$. Hãy xác định $$\lim_{n \to \infty} \{\sqrt{x_n}\}$$, ký hiệu $$\{x\}$$ phần lẻ của số thực $$x$$.*

*Lời giải.* Lấy $$b$$ chia cho $$2a$$ ta được $$b = 2am + r$$.

Với $$m, r$$ là hai số nguyên, $$m \geqslant 0, 0 \leqslant r \leqslant 2a - 1$$.

Ta xét hai trường hợp:

**Trường hợp 1:** $$r = 0$$ tức là $$b = 2am$$. Khi đó $$x_n = a^2 n^2 + 2amn = (an + m)^2 - m^2 < (an + m)^2$$.

Ta sẽ chứng tỏ rằng với $$n$$ đủ lớn thì $$(an + m - 1)^2 < x_n = (an + m)^2 - m^2$$.

Quả thật vậy, bất đẳng thức trên tương đương với $$-2(an + m) + 1 < -m^2$$. Điều này đúng với $$n$$ đủ lớn.

Từ các kết quả trên ta suy ra: Với $$n$$ đủ lớn $$[\sqrt{x_n}] = an + m - 1$$.

Do đó

$$
\{\sqrt{x_n}\} = \sqrt{x_n} - [\sqrt{x_n}] = \sqrt{(an+m)^2 - m^2} - (an + m - 1) = \frac{2an - (m-1)^2}{\sqrt{(an+m)^2 - m^2} + (an + m - 1)}
$$

Suy ra $$\lim_{n \to \infty} \{\sqrt{x_n}\} = 1$$.

**Trường hợp 2:** $$r \neq 0$$. Tức là $$1 \leqslant r \leqslant 2a - 1$$.

Khi đó

$$
x_n = a^2 n^2 + (2am + r)n = (an + m)^2 + rn - m^2 > (an + m)^2 \quad \text{(Với } n \text{ đủ lớn).}
$$

Đồng thời, ta cũng có $$x_n = a^2 n^2 + (2am + r)n < (an + m + 1)^2$$ bởi vì bất đẳng thức này tương đương với

$$
rn - m^2 < 2(an + m) + 1.
$$

Hay $$0 < (2a - r)n + (m+1)^2$$. Từ các kết quả trên ta suy ra: Với $$n$$ đủ lớn $$[\sqrt{x_n}] = an + m$$.

Vậy

$$
\begin{aligned}
\{\sqrt{x_n}\} &= \sqrt{(an+m)^2 + rn - m^2} - (an + m) \\
&= \frac{rn - m^2}{\sqrt{(an+m)^2 + rn - m^2} + (an + m)}.
\end{aligned}
$$

Suy ra $$\lim_{n \to \infty} \{\sqrt{x_n}\} = \frac{r}{2a}$$. $$\square$$

**Bài toán 21.** *Cho $$a_1 = 6, \ a_{n+1} = \left[\frac{5}{4}a_n + \frac{3}{4}\sqrt{a_n^2 - 2}\right]$$. Đặt $$S_n = \sum_{i=1}^n a_i$$. Tìm chữ số tận cùng của $$S_{2021}$$.*

*Lời giải.* Dễ thấy $$a_{n+1} \geqslant a_n \geqslant 6, \ \forall n \in \mathbb{N}^*$$. Từ đó ta có $$\frac{5}{4}a_n + \frac{3}{4}\sqrt{a_n^2 - 2} < \frac{5}{4}a_n + \frac{3}{4}a_n = 2a_n$$.

Và do $$a_n^2 - 2 \geqslant \left(a_n - \frac{4}{3}\right)^2 \Leftrightarrow \frac{8}{3}a_n \geqslant \frac{34}{9}$$ (đúng) nên ta có

$$
\frac{5}{4}a_n + \frac{3}{4}\sqrt{a_n^2 - 2} > \frac{5}{4}a_n + \frac{3}{4}\left(a_n - \frac{4}{3}\right) = 2a_n - 1.
$$

Suy ra $$a_{n+1} = \left[\frac{5}{4}a_n + \frac{3}{4}\sqrt{a_n^2 - 2}\right] = 2a_n - 1$$ với mọi $$n \in \mathbb{N}^*$$.

Suy ra $$a_n = 5 \cdot 2^{n-1} + 1, \ \forall n \in \mathbb{N}^*$$. Do đó $$a_n \equiv 1 \pmod{10}$$ với mọi $$n \geqslant 2$$. Suy ra

$$
S_{2021} = \sum_{i=1}^{2021} a_i \equiv a_1 + \sum_{i=2}^{2021} a_i \equiv 6 + 2020 \equiv 6 \pmod{10}.
$$

Vậy chữ số tận cùng của $$S_{2021}$$ là 6. $$\square$$

**Nhận xét.** Quan trọng nhất trong bài là sử dụng ước lượng để có hệ thức truy hồi $$a_{n+1} = 2a_n - 1$$.

**Bài toán 22.** *Dãy số $$(u_n)$$ xác định như sau: $$u_n = \left[n\sqrt{2}\right], \ \forall n \in \mathbb{N}$$. Chứng minh rằng có vô số số hạng của dãy là số chính phương.*

*Lời giải.* Sử dụng công thức khai triển nhị thức Newton:

$$
(a+b)^n = \sum_{k=0}^n C_n^k a^k b^{n-k}.
$$

Ta thấy, khi $$n$$ lẻ thì $$\begin{cases} (\sqrt{2}+1)^n = x_n\sqrt{2} + y_n \\ (\sqrt{2}-1)^n = x_n\sqrt{2} - y_n \end{cases}$$ với $$x_n, y_n \in \mathbb{Z}^+$$.

Suy ra $$(x_n\sqrt{2} + y_n)(x_n\sqrt{2} - y_n) = 1$$.

Dẫn đến $$2x_n^2 - y_n^2 = 1$$ hay $$2x_n^2 = 1 + y_n^2$$.

Vì thế $$y_n^2 + y_n^4 = y_n^2(1 + y_n^2) = 2x_n^2 y_n^2$$.

Do $$y_n > 0$$ nên $$y_n^4 < y_n^4 + y_n^2 < (y_n^2 + 1)^2 \Rightarrow y_n^2 < \sqrt{y_n^4 + y_n^2} < y_n^2 + 1 \Rightarrow \left[\sqrt{y_n^4 + y_n^2}\right] = y_n^2$$. (1)

Mặt khác, lại có: $$\sqrt{y_n^4 + y_n^2} = x_n y_n \sqrt{2}$$. (2)

Từ (1) và (2) suy ra: $$\left[x_n y_n \sqrt{2}\right] = y_n^2$$. (3)

Rõ ràng dãy $$(x_n y_n)$$ khi $$n = 1, 3, 5, 7, \dots$$ là dãy tăng vô hạn. Do đó từ (3) ta suy ra có vô số số hạng của dãy $$(u_n)$$, với $$u_n = \left[n\sqrt{2}\right], \ \forall n \in \mathbb{N}$$ là số chính phương. $$\square$$

### 1.7. Phần nguyên, phần lẻ trong các bài toán đa thức

**Bài toán 23 (Tạp chí Pi).** *Cho số nguyên dương $$k$$. Cho đa thức $$P(x)$$ với hệ số nguyên, khác hằng và không có nghiệm nguyên. Chứng minh rằng tồn tại đa thức $$Q(x)$$ hệ số nguyên sao cho*

$$
Q\left(\left[\frac{n}{k}\right]\right) \equiv 0 \pmod{P(n)} \quad \text{với mọi số nguyên dương } n.
$$

*Lời giải.* Ta sẽ chứng minh đa thức $$Q(x)$$ sau thỏa mãn các điều kiện của đề bài:

$$
Q(x) = P(kx) \cdot P(kx+1) \cdots P(kx+k-1).
$$

Thật vậy, trước hết, do $$P(x)$$ là đa thức khác hằng với hệ số nguyên nên $$Q(x)$$ là đa thức khác đa thức 0 và có hệ số nguyên. Tiếp theo, với mỗi số nguyên $$n$$, ta có

$$
\left[\frac{n}{k}\right] \leqslant \frac{n}{k} < \left[\frac{n}{k}\right] + 1
$$

Do đó

$$
k \cdot \left[\frac{n}{k}\right] \leqslant n < k \cdot \left[\frac{n}{k}\right] + k
$$

Hay

$$
n \in \left\{k \cdot \left[\frac{n}{k}\right]; \ k \cdot \left[\frac{n}{k}\right] + 1; \ \dots; \ k\left[\frac{n}{k}\right] + k - 1\right\}
$$

Vì thế, với mọi $$n$$ nguyên, trong các số nguyên $$P\left(k \cdot \left[\frac{n}{k}\right]\right), P\left(k \cdot \left[\frac{n}{k}\right] + 1\right), \dots, P\left(k \cdot \left[\frac{n}{k}\right] + k - 1\right)$$ luôn có một số là $$P(n)$$. (1)

Hơn nữa, do đa thức không có nghiệm nguyên nên $$P(n)$$ khác 0 với mọi $$n$$ nguyên. (2)

Từ (1) và (2) hiển nhiên suy ra với mọi $$n$$ nguyên $$Q\left(\left[\frac{n}{k}\right]\right) \vdots P(n)$$.

Nói cách khác, bài toán đã được chứng minh. $$\square$$

**Bài toán 24.** *Cho $$P(x), Q(x)$$ là hai đa thức với hệ số thực, khác đa thức hằng và thỏa mãn điều kiện: $$\forall x \in \mathbb{R}, \ [P(x)] = [Q(x)]$$. Chứng minh rằng*

$$
P(x) = Q(x), \ \forall x \in \mathbb{R}.
$$

*Lời giải.* Ta có bổ đề sau: Cho đa thức $$P(x)$$ khác đa thức hằng. Khi đó tồn tại số thực $$a$$ để đa thức $$P(x)$$ đơn điệu trên khoảng $$(a; +\infty)$$.

Trở lại bài toán. Xét đa thức $$R(x) = P(x) - Q(x)$$. Theo giả thiết ta có

$$
R(x) = P(x) - Q(x) = [P(x)] + \{P(x)\} - [Q(x)] - \{Q(x)\} = \{P(x)\} - \{Q(x)\} \ \forall x \in \mathbb{R}.
$$

Do đó $$-1 < R(x) < 1, \ \forall x \in \mathbb{R}$$. (1)

Nếu đa thức $$R(x)$$ có bậc dương thì đa thức đó không bị chặn, mâu thuẫn với (1).

Vì vậy $$R(x) \equiv c$$, với $$c$$ là một hằng số thuộc khoảng $$(-1; 1)$$ hay $$R(x) = P(x) - Q(x) = c$$. (2)

Giả sử $$c \neq 0$$. Ta xét hai trường hợp sau:

- Nếu $$c > 0$$. Theo bổ đề trên tồn tại số thực $$a$$ sao cho $$P(x)$$ đơn điệu trên khoảng $$(a; +\infty)$$. Từ đó do $$P(x)$$ liên tục trên khoảng $$(a; +\infty)$$ nên tồn tại $$x_0 > a$$ sao cho $$P(x_0) = k, \ k \in \mathbb{Z}$$. Từ (2) ta có $$Q(x_0) = P(x_0) - c = k - c < k$$. Do đó $$[Q(x_0)] < k = [P(x_0)]$$, mâu thuẫn với giả thiết của đề bài.
- Nếu $$c < 0$$. Tương tự như trên, tồn tại số thực $$b$$ sao cho đa thức $$Q(x)$$ đơn điệu trên $$(b; +\infty)$$ nên tồn tại $$x_1 > b$$ sao cho $$Q(x_1) = m, \ m \in \mathbb{Z}$$. Từ (2) ta có $$P(x_1) = Q(x_1) + c = m + c < m$$. Do đó $$[P(x_1)] < m = [Q(x_1)]$$ (vô lý).

Vậy $$c = 0$$. Dẫn đến $$P(x) = Q(x)$$ với mọi $$x$$. $$\square$$

**Bài toán 25.** *Cho số nguyên dương $$n$$. Ký hiệu $$r(n)$$ là tổng các số dư của $$n$$ khi chia cho $$1, 2, 3, 4, \dots, n$$. Chứng minh rằng có vô hạn số nguyên dương $$n$$ thỏa $$r(n) = r(n-1)$$.*

*Lời giải.* Ta có số dư khi chia $$n$$ cho $$k$$ là $$\left\{\frac{n}{k}\right\} \cdot k$$ hay $$n - \left[\frac{n}{k}\right] \cdot k$$.

Vậy $$r(n) = \sum_{k=1}^n \left(n - \left[\frac{n}{k}\right] \cdot k\right)$$.

Ta có $$r(n) = r(n-1)$$ khi và chỉ khi $$\sum_{k=1}^n \left(n - \left[\frac{n}{k}\right] \cdot k\right) = \sum_{k=1}^{n-1} \left(n - 1 - \left[\frac{n-1}{k}\right] \cdot k\right)$$.

Ta có

$$
\begin{aligned}
&\sum_{k=1}^n \left(n - \left[\frac{n}{k}\right] \cdot k\right) = \sum_{k=1}^{n-1} \left(n - 1 - \left[\frac{n-1}{k}\right] \cdot k\right) \\
\Leftrightarrow\ &n^2 - \sum_{k=1}^n \left[\frac{n}{k}\right] \cdot k = (n-1)^2 - \sum_{k=1}^{n-1} \left[\frac{n-1}{k}\right] \cdot k \\
\Leftrightarrow\ &2n - 1 = \sum_{k=1}^n \left[\frac{n}{k}\right] \cdot k - \sum_{k=1}^{n-1} \left[\frac{n-1}{k}\right] \cdot k \qquad (*)
\end{aligned}
$$

Nếu $$k$$ là ước của $$n$$ thì $$\left[\frac{n}{k}\right] = \left[\frac{n-1}{k}\right] + 1$$. Vì thế $$\left[\frac{n}{k}\right] \cdot k = \left[\frac{n-1}{k}\right] \cdot k + k$$. (Còn nếu $$k \nmid n$$ thì $$\left[\frac{n}{k}\right] = \left[\frac{n-1}{k}\right]$$.)

Vậy $$(*) \Leftrightarrow 2n - 1 = \sum_{k \mid n} k$$.

Chọn $$n = 2^m$$, $$m$$ là số nguyên không âm. Khi đó, hàm tổng các ước của $$n$$ là $$\sigma(n) = 2^{m+1} - 1$$.

Rõ ràng khi đó $$2n - 1 = 2^{m+1} - 1 = \sum_{k \mid n} k$$.

Vậy nếu $$n$$ là lũy thừa của 2 thì $$r(n) = r(n-1)$$. $$\square$$

---

## 2. Lời cảm ơn

Bài viết cũng nhận được quan tâm của Ban giám hiệu trường THPT chuyên Lê Quý Đôn, sự cộng tác và góp ý chân thành của các đồng nghiệp trong tổ Toán của trường, của các em học sinh trong đội tuyển của tỉnh dự thi học sinh giỏi quốc gia và đặc biệt các em lớp chuyên Toán khóa 21, 22 của trường, sự động viên, giúp đỡ và tạo điều kiện của người thân. Tác giả xin chân thành cám ơn.

## Tài liệu tham khảo

[1] Nguyễn Vũ Thanh - *Số học (Chuyên đề bồi dưỡng chuyên Toán cấp 2-3)*, NXB Cà Mau 1993.

[2] Vũ Dương Thụy (chủ biên) - *Lý thuyết số các định lí cơ bản và bài tập chọn lọc*, NXB Giáo dục 2004.

[3] Tạp chí Pi.

[4] Tạp chí Toán học và Tuổi trẻ.

[5] Tài liệu trên Internet.
