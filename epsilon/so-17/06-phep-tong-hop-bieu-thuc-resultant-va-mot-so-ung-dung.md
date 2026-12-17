---
layout: epsilon_article
issue_slug: "so-17"
slug: "06-phep-tong-hop-bieu-thuc-resultant-va-mot-so-ung-dung"
section: "Toán học & Olympic"
title: "Phép tổng hợp biểu thức (resultant) và một số ứng dụng"
author: "Benny Lê Văn"
pages: "50–61"
year: 2020
lang: vi
permalink: /epsilon/so-17/phep-tong-hop-bieu-thuc-resultant-va-mot-so-ung-dung/
---

*Benny Lê Văn*

### Giới thiệu

Bài viết này trình bày cơ sở lý thuyết về phép tổng hợp biểu thức (resultant), ứng dụng trong việc giải toán và một số thảo luận liên quan theo ánh nhìn của tác giả.

### 1. Dẫn nhập

Phép tổng hợp biểu thức (resultant) là một khái niệm thuộc chuyên ngành đại số trừu tượng (abstract algebra) và có nhiều ứng dụng thực tiễn. Phép toán này được đề cập trong những môn học như đại số đại cương, đại số trừu tượng hay đại số hiện đại. Với những ứng dụng trong giải toán mà phép tổng hợp biểu thức mang lại, bài viết này được thực hiện nhằm trình bày định nghĩa của phép toán cũng như một số ví dụ minh họa liên quan. Bên cạnh những bộ giáo trình về đại số trừu tượng, cơ sở lý thuyết về phép tổng hợp biểu thức được trình bày tương đối đầy đủ bởi Woody [4], cũng như những ứng dụng liên quan được diễn giải khá chi tiết trong bài giảng của Lemmermeyer [1]. Như một bước tiếp nối, bài viết này làm rõ hơn một số áp dụng của phép tổng hợp biểu thức trong việc giải toán, đặc biệt là những bài toán sơ cấp. Theo đó, những phạm trù lý thuyết về phép tổng hợp biểu thức sẽ được giới thiệu trong phần 2; những ứng dụng thực tiễn được trình bày trong Phần 3 và Phần 4; và Phần 5 cung cấp một số thảo luận dựa trên quan điểm của tác giả.

### 2. Phép tổng hợp biểu thức

Như diễn giải của Woody [4], với hai đa thức $$P_n(x)$$ và $$Q_m(x)$$:

$$\begin{cases}
P_n(x) = \prod_{j=1}^n (x - \alpha_j) = \sum_{j=0}^n a_j x^j \\
Q_m(x) = \prod_{k=1}^m (x - \beta_k) = \sum_{k=0}^m b_k x^k
\end{cases}$$

Phép tổng hợp biểu thức (resultant) của hai đa thức trên được ký hiệu là $$\operatorname{Res}(P_n, Q_m, x)$$ và được xác định như sau:

$$\operatorname{Res}(P_n, Q_m, x) = a_n^m b_m^n \prod_{1 \le j \le n,\; 1 \le k \le m} (\alpha_j - \beta_k).$$

Từ định nghĩa này, ta có nhận xét rằng:

- (i) Phép tổng hợp biểu thức có tính giao hoán, tức là $$\operatorname{Res}(P_n, Q_m, x) = \operatorname{Res}(Q_m, P_n, x)$$.
- (ii) Nếu $$P_n(x)$$ và $$Q_m(x)$$ có nhân tử chung thì phép tổng hợp biểu thức của chúng sẽ mang giá trị $$0$$, tức là $$\operatorname{Res}(P_n, Q_m, x) = 0$$.

Đây là hai tính chất quan trọng dẫn đến nhiều áp dụng của phép toán này.

Bên cạnh đó, người ta [5] chứng minh được rằng phép tổng hợp biểu thức của hai đa thức có thể được biểu diễn thông qua định thức của ma trận Sylvester. Đây là một ma trận vuông cấp $$n + m$$ được ký hiệu là $$\operatorname{Syl}(P_n, Q_m, x)$$ và được xây dựng như sau:

$$\operatorname{Syl}(P_n, Q_m, x) = \{s_{c,r}\}_{(n+m)\times(n+m)}.$$

Trong đó, những hạng tử $$s_{c,r}$$ của ma trận Sylvester được xác định qua sơ đồ:

![Sơ đồ xác định các hạng tử của ma trận Sylvester](/public/epsilon/so-17/figures/fig06-1.svg)

Như vậy

$$\operatorname{Res}(P_n, Q_m, x) = \lvert\operatorname{Syl}(P_n, Q_m, x)\rvert = \lvert\operatorname{Syl}(P_n, Q_m, x)^T\rvert.$$

Từ định nghĩa về phép tổng hợp biểu thức thông qua ma trận Sylvester, chúng ta xây dựng khái niệm biệt thức (discriminant) của một đa thức. Theo đó, biệt thức của một đa thức mang giá trị $$0$$ thì đa thức đó sẽ có nghiệm trùng. Khi một đa thức có nghiệm trùng, giá trị của đa thức cũng như đạo hàm của đa thức đó tại nghiệm trùng đều là $$0$$. Như vậy, biệt thức của đa thức $$P_n(x)$$ với ký hiệu $$\operatorname{Disc}(P_n)$$ được định nghĩa như sau:

$$\operatorname{Disc}(P_n) = \frac{(-1)^{\frac{n(n-1)}{2}}}{a_n} \cdot \operatorname{Res}(P_n, P_n', x).$$

Trong đó, ma trận vuông Sylvester có kích thước là $$n + (n - 1) = 2n - 1$$.

Chẳng hạn, với tam thức bậc hai $$P_2(x) = ax^2 + bx + c$$, ta có $$P_2'(x) = 2ax + b$$ và biệt thức

$$\operatorname{Disc}(P_2) = \frac{(-1)^{\frac{2(2-1)}{2}}}{a} \cdot \operatorname{Res}(P_2, P_2', x) = \frac{-1}{a} \begin{vmatrix} a & 2a & 0 \\ b & b & 2a \\ c & 0 & b \end{vmatrix} = \frac{ab^2 + 4a^2c - 2ab^2}{-a} = b^2 - 4ac.$$

Một ví dụ khác, với đa thức bậc ba dạng rút gọn $$P_3(y) = y^3 + py + q$$, ta có $$P_3'(y) = 3y^2 + p$$ và biệt thức

$$\begin{aligned}
\operatorname{Disc}(P_3) = \frac{(-1)^{\frac{3(3-1)}{2}}}{1} \cdot \operatorname{Res}(P_3, P_3', y) &= -\begin{vmatrix} 1 & 0 & p & q & 0 \\ 0 & 1 & 0 & p & q \\ 3 & 0 & p & 0 & 0 \\ 0 & 3 & 0 & p & 0 \\ 0 & 0 & 3 & 0 & p \end{vmatrix} = -\begin{vmatrix} 1 & 0 & p & q & 0 \\ 0 & 1 & 0 & p & q \\ 0 & 0 & -2p & -3q & 0 \\ 0 & 3 & 0 & p & 0 \\ 0 & 0 & 3 & 0 & p \end{vmatrix} \\
&= -\begin{vmatrix} 1 & 0 & p & q \\ 0 & -2p & -3q & 0 \\ 3 & 0 & p & 0 \\ 0 & 3 & 0 & p \end{vmatrix} = -\begin{vmatrix} 1 & 0 & p & q \\ 0 & -2p & -3q & 0 \\ 0 & 0 & -2p & -3q \\ 0 & 3 & 0 & p \end{vmatrix} \\
&= -\begin{vmatrix} 2p & 3q & 0 \\ 0 & -2p & -3q \\ 3 & 0 & p \end{vmatrix} = -(4p^3 + 27q^2).
\end{aligned}$$

Ngoài việc xác định biệt thức, phép tổng hợp biểu thức còn có thể được áp dụng để giải các bài toán liên quan đến phương trình – hệ phương trình, biến đổi đa thức, khử biến (elimination) như minh họa trong phần tiếp theo sau đây.

### 3. Ứng dụng trong phép khử biến và tìm đa thức hữu tỷ

#### 3.1. Phép khử biến trong việc giải hệ phương trình

Như tổng hợp của Woody [4], phép khử biến (elimination) là một ứng dụng của phép tổng hợp biểu thức trong việc giải hệ phương trình đại số. Ví dụ minh họa sau sẽ làm rõ điều này.

**Ví dụ 1.** Giải hệ phương trình trong tập số thực

$$\begin{cases} x^2 y^2 - 25x^2 + 9 = 0 \\ 4x + y = 0 \end{cases}$$

*Lời giải.* Để giải hệ trên, ta xác định các đa thức $$f(x)$$ và $$g(x)$$ như sau:

$$\begin{cases} f(x) = x^2 y^2 - 25x^2 + 9 = x^2(y^2 - 25) + 9 \\ g(x) = 4x + y \end{cases}$$

Theo định nghĩa của phép tổng hợp biểu thức thì $$f(x) = g(x) = 0$$ nếu như $$\operatorname{Res}(f, g, x) = 0$$. Khử biến $$x$$ trong hệ phương trình trên, ta có

$$\operatorname{Res}(f, g, x) = \begin{vmatrix} y^2 - 25 & 4 & 0 \\ 0 & y & 4 \\ 9 & 0 & y \end{vmatrix} = y^4 - 25y^2 + 144.$$

Như vậy, để giải hệ phương trình trên ta cần tìm $$y$$ sao cho:

$$y^4 - 25y^2 + 144 = 0.$$

Phương trình trùng phương này có 4 nghiệm là $$y \in \{4, -4, 3, -3\}$$. Từ đó hệ phương trình có những nghiệm là $$(x, y) = (-1, 4), (1, -4), \left(-\frac{3}{4}, 3\right), \left(\frac{3}{4}, -3\right)$$. $$\square$$

Khi giải hệ phương trình dựa vào phép khử, ta cần lưu ý một số điểm:

- (i) Có thể khử biến nào giúp cho việc giải được thuận tiện nhất có thể.
- (ii) Cần thử lại mọi nghiệm tìm được để đi đến đáp án cuối cùng.

#### 3.2. Phép khử biến trong hình học giải tích

Trong hình học giải tích, đôi khi quan hệ giữa các biến được biểu thị qua những hàm tham số có dạng:

$$x = \frac{p(t)}{q(t)}, \qquad y = \frac{s(t)}{r(t)}.$$

Theo như bài giảng của Lemmermeyer [1], phép khử biến $$t$$ sẽ giúp ta tìm ra mối liên hệ trực tiếp giữa $$x$$ và $$y$$. Thật vậy, xét những hàm số sau

$$\begin{cases} F(t) = x q(t) - p(t) \\ G(t) = y r(t) - s(t) \end{cases}$$

Theo đó, biến $$t$$ sẽ được khử khi ta tìm được mối liên hệ giữa $$x$$ và $$y$$ sao cho $$F(t) = G(t) = 0$$. Tức là ta cần tìm $$x$$ và $$y$$ sao cho $$\operatorname{Res}(F, G, t) = 0$$. Ví dụ sau đây sẽ minh họa rõ hơn cho ứng dụng này của phép tổng hợp biểu thức.

**Ví dụ 2.** Tìm mối liên hệ trực tiếp giữa $$x$$ và $$y$$, biết rằng

$$x = \frac{t^2 - 1}{t^2 + 1}, \quad y = \frac{2t}{t^2 + 1}, \quad t \in \mathbb{R}.$$

*Lời giải.* Xét hàm số $$F(t)$$ và $$G(t)$$ được xác định như sau

$$\begin{cases} F(t) = x(t^2 + 1) - (t^2 - 1) = (x - 1)t^2 + x + 1 \\ G(t) = y(t^2 + 1) - 2t = yt^2 - 2t + y \end{cases}$$

Tiếp đến, ta cần tìm $$x$$ và $$y$$ sao cho $$\operatorname{Res}(F, G, t) = 0$$, trong đó

$$\begin{aligned}
\operatorname{Res}(F, G, t) &= \begin{vmatrix} x - 1 & 0 & y & 0 \\ 0 & x - 1 & -2 & y \\ x + 1 & 0 & y & -2 \\ 0 & x + 1 & 0 & y \end{vmatrix} = \frac{1}{x - 1} \begin{vmatrix} x - 1 & 0 & y & 0 \\ 0 & x - 1 & -2 & y \\ 0 & 0 & -2y & 2(x - 1) \\ 0 & x + 1 & 0 & y \end{vmatrix} \\
&= \begin{vmatrix} x - 1 & -2 & y \\ 0 & -2y & 2(x - 1) \\ x + 1 & 0 & y \end{vmatrix} = \frac{1}{x - 1} \begin{vmatrix} x - 1 & -2 & y \\ 0 & -2y & 2(x - 1) \\ 0 & 2(x + 1) & -2y \end{vmatrix} \\
&= 4 \begin{vmatrix} -y & x - 1 \\ x + 1 & -y \end{vmatrix} = 4(x^2 + y^2 - 1).
\end{aligned}$$

Như vậy, $$x^2 + y^2 = 1$$ chính là mối liên hệ giữa $$x$$ và $$y$$ mà ta cần tìm. $$\square$$

Ngoài ra, trong ví dụ trên nếu như thay thế $$t = \tan \theta$$ với $$\theta \in [0, 2\pi]$$ thì ta có $$x = -\cos(2\theta)$$ và $$y = \sin(2\theta)$$, điều này cũng dẫn đến $$x^2 + y^2 = 1$$.

#### 3.3. Đa thức hữu tỷ có nghiệm vô tỷ

Phép tổng hợp biểu thức cũng được áp dụng để tìm đa thức hữu tỷ mà ta đã biết trước một nghiệm vô tỷ. Chúng ta xem xét ví dụ sau.

**Ví dụ 3.** Tìm đa thức hữu tỷ $$h(x)$$ có một nghiệm là $$x_0 = \sqrt{2} + \sqrt[3]{3}$$.

*Lời giải.* Theo diễn giải của Lemmermeyer [1], với các đa thức hữu tỷ $$f(x)$$ và $$g(x)$$ lần lượt có các nghiệm là $$\alpha$$ và $$\beta$$ thì đa thức hữu tỷ $$h(x)$$ có một nghiệm là $$\alpha + \beta$$ được xác định như sau

$$h(x) = \operatorname{Res}[f(x - y), g(y), y]. \tag{1}$$

Trong ví dụ này, ta có

$$\begin{cases} f(x) = x^2 - 2, & \alpha = \sqrt{2} \\ g(x) = x^3 - 3, & \beta = \sqrt[3]{3} \end{cases}$$

Theo (1), đa thức hữu tỷ $$h(x)$$ được xác định như sau

$$\begin{aligned}
h(x) &= \operatorname{Res}[f(x - y), g(y), y] = \operatorname{Res}[(x - y)^2 - 2, y^3 - 3, y] = \operatorname{Res}[y^2 - 2xy + x^2 - 2, y^3 - 3, y] \\
&= \begin{vmatrix}
1 & 0 & 1 & 0 & 0 \\
0 & 1 & -2x & 1 & 0 \\
0 & 0 & x^2 - 2 & -2x & 1 \\
-3 & 0 & 0 & x^2 - 2 & -2x \\
0 & -3 & 0 & 0 & x^2 - 2
\end{vmatrix}
= \begin{vmatrix}
1 & 0 & 1 & 0 & 0 \\
0 & 1 & -2x & 1 & 0 \\
0 & 0 & x^2 - 2 & -2x & 1 \\
0 & 0 & 3 & x^2 - 2 & -2x \\
0 & -3 & 0 & 0 & x^2 - 2
\end{vmatrix} \\
&= \begin{vmatrix}
1 & -2x & 1 & 0 \\
0 & x^2 - 2 & -2x & 1 \\
0 & 3 & x^2 - 2 & -2x \\
-3 & 0 & 0 & x^2 - 2
\end{vmatrix}
= \begin{vmatrix}
1 & -2x & 1 & 0 \\
0 & x^2 - 2 & -2x & 1 \\
0 & 3 & x^2 - 2 & -2x \\
0 & -6x & 3 & x^2 - 2
\end{vmatrix} \\
&= \begin{vmatrix}
x^2 - 2 & -2x & 1 \\
3 & x^2 - 2 & -2x \\
-6x & 3 & x^2 - 2
\end{vmatrix}
= x^6 - 6x^4 - 6x^3 + 12x^2 - 36x + 1.
\end{aligned}$$

Vậy $$h(x) = x^6 - 6x^4 - 6x^3 + 12x^2 - 36x + 1$$ là đa thức cần tìm. $$\square$$

Một cách tương tự, đa thức hữu tỷ $$q(x)$$ có một nghiệm là $$\frac{\alpha}{\beta}$$ được xác định theo công thức

$$q(x) = \operatorname{Res}[f(xy), g(y), y]. \tag{2}$$

Như ví dụ tiếp theo:

**Ví dụ 4.** Tìm đa thức hữu tỷ $$q(x)$$ có một nghiệm là $$x_1 = \frac{\sqrt{2}}{\sqrt[3]{3}}$$.

*Lời giải.* Áp dụng công thức (2), ta có

$$q(x) = \operatorname{Res}[f(xy), g(y), y] = \operatorname{Res}[x^2 y^2 - 2, y^3 - 3, y] = 9x^6 - 8.$$

Thật vậy, do $$x_1^6 = \frac{8}{9}$$ nên $$q(x_1) = 0$$. $$\square$$

### 4. Ứng dụng trong phương trình đại số

#### 4.1. Hệ thức liên quan đến nghiệm phương trình đại số

Phần này trình bày ứng dụng của phép tổng hợp biểu thức trong việc chứng minh hệ thức liên quan đến nghiệm của một phương trình đại số. Ta xem xét ví dụ sau.

**Ví dụ 5.** Cho số thực $$a$$ thỏa điều kiện $$(a - 1)^3 = 9a$$, đặt $$b = a^2 + a$$. Chứng minh rằng

$$(b + 1)^3 = 27b^2.$$

*Lời giải.* Ví dụ trên có thể được giải bằng nhiều cách như biến đổi hệ thức hoặc giải trực tiếp phương trình bậc ba. Với phép tổng hợp biểu thức, đặt $$x = a - 1$$, ta có

$$\begin{cases} x^3 - 9x - 9 = 0 \\ b = a(a + 1) = (x + 1)(x + 2) = x^2 + 3x + 2 \end{cases}$$

Xây dựng những hàm số sau

$$\begin{cases} f(x) = x^3 - 9x - 9 \\ g(x) = b - (x^2 + 3x + 2) = -x^2 - 3x + b - 2 \end{cases}$$

Khử biến $$x$$ trong hệ $$f(x) = g(x) = 0$$, hệ thức độc lập của $$b$$ được xác định là

$$\begin{aligned}
\operatorname{Res}(f, g, x) &= \begin{vmatrix}
1 & 0 & -9 & -9 & 0 \\
0 & 1 & 0 & -9 & -9 \\
-1 & -3 & b - 2 & 0 & 0 \\
0 & -1 & -3 & b - 2 & 0 \\
0 & 0 & -1 & -3 & b - 2
\end{vmatrix}
= \begin{vmatrix}
1 & 0 & -9 & -9 & 0 \\
0 & 1 & 0 & -9 & -9 \\
0 & -3 & b - 11 & -9 & 0 \\
0 & -1 & -3 & b - 2 & 0 \\
0 & 0 & -1 & -3 & b - 2
\end{vmatrix} \\
&= \begin{vmatrix}
1 & 0 & -9 & -9 \\
-3 & b - 11 & -9 & 0 \\
-1 & -3 & b - 2 & 0 \\
0 & -1 & -3 & b - 2
\end{vmatrix}
= \begin{vmatrix}
1 & 0 & -9 & -9 \\
0 & b - 11 & -36 & -27 \\
0 & -3 & b - 11 & -9 \\
0 & -1 & -3 & b - 2
\end{vmatrix} \\
&= \begin{vmatrix}
b - 11 & -36 & -27 \\
-3 & b - 11 & -9 \\
-1 & -3 & b - 2
\end{vmatrix}
= b^3 - 24b^2 + 3b + 1.
\end{aligned}$$

Như vậy, hệ $$f(x) = g(x) = 0$$ có nghiệm khi $$b^3 - 24b^2 + 3b + 1 = 0$$, tức là $$(b + 1)^3 = 27b^2$$, đây chính là điều phải chứng minh. $$\square$$

Ví dụ trên thực chất là một phép biến đổi Tschirnhaus bậc hai đối với phương trình bậc ba. Phần tiếp theo sẽ khảo luận rõ hơn về vấn đề này.

#### 4.2. Giải phương trình bậc ba theo phương pháp Tschirnhaus

Bên cạnh những phương pháp giải phương trình bậc ba phổ biến [6], Tschirnhaus [3] đề xuất một cách tiếp cận dựa vào phép biến đổi đa thức (Tschirnhaus transform). Theo đó, ứng dụng khử biến (elimination) của phép tổng hợp đa thức là một công cụ đắc lực cho cách tiếp cận này.

Xét phương trình bậc ba tổng quát có dạng

$$f(x) = x^3 + 3ax^2 + bx + c = 0.$$

Tschirnhaus đã đề xuất các phép đổi biến $$x = p_n(y)$$ vào phương trình trên, trong đó $$p_n(y)$$ là một đa thức bậc $$n < 3$$, với mục tiêu loại bỏ các số hạng bậc hai và bậc nhất của đa thức bậc ba tổng quát. Với $$x = y - a$$, phương trình bậc ba tổng quát trở thành hệ phương trình sau

$$\begin{cases} f(x) = x^3 + 3ax^2 + bx + c = 0 \\ g(x) = x + a - y = 0 \end{cases}$$

Vận dụng phép tổng hợp biểu thức của $$f(x)$$ và $$g(x)$$ liên quan đến việc khử biến $$x$$ trong hệ trên, ta cần có $$\operatorname{Res}(f, g, x) = 0$$, với

$$\operatorname{Res}(f, g, x) = \begin{vmatrix}
1 & 3a & b & c \\
1 & a - y & 0 & 0 \\
0 & 1 & a - y & 0 \\
0 & 0 & 1 & a - y
\end{vmatrix} = y^3 + py + q.$$

Trong đó $$p$$ và $$q$$ được xác định như sau

$$\begin{cases} p = b - 3a^2 \\ q = 2a^3 - ab + c \end{cases}$$

Với phép biến đổi Tschirnhaus bậc nhất như trên, ta đã loại được hệ số bậc hai của phương trình và chỉ cần tìm nghiệm cho phương trình bậc ba dạng rút gọn $$y^3 + py + q = 0$$.

Ý tưởng tiếp theo là loại bỏ hệ số bậc nhất. Đổi biến $$z = y^2 + uy + v$$, đây là một phép biến đổi Tschirnhaus bậc hai. Ta xét hệ phương trình sau

$$\begin{cases} h(y) = y^3 + py + q = 0 \\ k(y) = z - (y^2 + uy + v) = 0 \end{cases}$$

Hệ phương trình này dẫn đến $$\operatorname{Res}(h, k, y) = 0$$, trong đó

$$\operatorname{Res}(h, k, y) = \begin{vmatrix}
1 & 0 & -1 & 0 & 0 \\
0 & 1 & -u & -1 & 0 \\
p & 0 & z - v & -u & -1 \\
q & p & 0 & z - v & -u \\
0 & q & 0 & 0 & z - v
\end{vmatrix} = z^3 + rz^2 + sz + t.$$

Vậy $$z^3 + rz^2 + sz + t = 0$$, và để loại bỏ các hệ số bậc hai và bậc nhất trong phương trình này, ta cần tìm $$u$$ và $$v$$ sao cho $$r = s = 0$$. Tất nhiên với $$p = 0$$, phép biến đổi Tschirnhaus bậc hai này là không cần thiết. Do đó, ta giả sử rằng $$p \ne 0$$.

Trong $$\operatorname{Res}(h, k, y)$$, ta có $$r = 2p - 3v$$, để $$r = 0$$ thì ta cần $$v = \frac{2p}{3}$$, khi đó

$$s = pu^2 + 3qu - \frac{p^2}{3}.$$

Như vậy, để thỏa điều kiện $$s = 0$$ thì ta cần $$u$$ sao cho

$$3pu^2 + 9qu - p^2 = 0,$$

tức

$$u = \frac{1}{6p}\left[-9q \pm \sqrt{3(4p^3 + 27q^2)}\right].$$

Trong công thức trên, việc $$u$$ là một số thực hay một số thuần phức phụ thuộc vào biểu thức $$-(4p^3 + 27q^2)$$, đây cũng chính là biệt thức của phương trình bậc ba dạng rút gọn như đã trình bày trong phần 2, như vậy

$$t = qu^3 - \frac{2p^2}{3} \cdot u^2 - pqu - \left(\frac{2p^3}{27} + q^2\right).$$

Theo đó, trong tập số phức $$\mathbb{C}$$, ta tìm được $$z = -\sqrt[3]{t}$$, từ đó ta giải được $$y$$ thông qua phương trình bậc hai

$$y^2 + uy + v - z = 0,$$

hay

$$y = \frac{1}{2}\left[-u \pm \sqrt{u^2 - 4(v - z)}\right].$$

Và cuối cùng, $$x = y - a$$.

Với cách tiếp cận bằng phép đổi biến Tschirnhaus bậc hai đối với phương trình bậc ba, ta có thể biến đổi trực tiếp dạng tổng quát về dạng $$z^3 + t = 0$$. Tuy nhiên, phép đổi biến Tschirnhaus bậc nhất như một bước trung gian giúp làm giảm một khối lượng tính toán đáng kể.

Ngoài ra, với cách tiếp cận này, từ ba giá trị của $$z$$, ta tìm được sáu giá trị của $$y$$ và tương ứng là sáu giá trị của $$x$$. Vì thế, việc thử lại đối với phương trình dạng rút gọn cũng như dạng tổng quát là cần thiết để có được tập nghiệm chính xác.

### 5. Một số thảo luận

Xuyên suốt bài viết này, chúng ta đã khảo luận về cơ sở lý thuyết và một số ứng dụng của phép tổng hợp biểu thức (resultant). Thay lời kết, tác giả sẽ thảo luận thêm hai vấn đề, đó là

- (i) Thuật ngữ "resultant" trong tiếng Việt.
- (ii) Quan điểm của tác giả về việc sử dụng phép tổng hợp biểu thức trong giải toán sơ cấp.

Thứ nhất, về phương diện thuật ngữ. Tác giả mạo muội sử dụng thuật ngữ "phép tổng hợp biểu thức" để diễn tả khái niệm "resultant" trong tiếng Việt. Trong hình học và vật lý, chúng ta đã quen với tính từ "resultant" qua các thuật ngữ như "hợp lực" (resultant force) và "vector tổng" (resultant vector). Do đó, tác giả tin rằng thuật ngữ "phép tổng hợp biểu thức" là phù hợp để biểu đạt danh từ "resultant" trong đại số trừu tượng. Trong quá trình tìm cách tốt nhất để biên dịch thuật ngữ "resultant" sang tiếng Việt, tác giả có tham khảo một số tài liệu được viết trong ngôn ngữ có văn hóa gần với Việt Nam. Theo đó, chữ "resultant" được người Trung Quốc gọi là "kết thức" (結式) và được người Nhật Bản gọi là "chung kết thức" (終結式). Thiết nghĩ, sẽ thật sự không phù hợp nếu như ta mượn phiên âm chữ Trung Quốc hay Nhật Bản để dịch chữ "resultant" sang tiếng Việt. Như vậy, "phép tổng hợp biểu thức" được kỳ vọng là một đóng góp nhỏ nhoi xây dựng cho sự trong sáng và mới mẻ của tiếng Việt, theo tinh thần của ông Ngô Quang Châu [2].

Thứ nhì, về việc áp dụng phép tổng hợp biểu thức vào giải toán sơ cấp. Có thể nói rằng một khái niệm thuộc đại số trừu tượng như phép tổng hợp biểu thức là một công cụ mạnh mẽ để giải toán sơ cấp. Do đó, việc vận dụng này có thể gặp phải một số phản biện rằng cách giải bài toán không tương thích với phạm vi, khuôn khổ của một chương trình học hay một kỳ thi. Về vấn đề này, tác giả quan niệm rằng việc áp dụng những công cụ được cho là "ngoài giới hạn" sẽ nâng cao tinh thần sáng tạo và chia sẻ kiến thức trong toán học. Bởi lẽ, chúng ta không nên suy nghĩ bên trong "chiếc hộp", cũng không nên suy nghĩ ngoài "chiếc hộp", mà hãy nghĩ rằng chẳng có "chiếc hộp" nào cả.

### 6. Lời cám ơn

Tác giả xin gửi lời cám ơn chân thành đến Tiến sĩ Trần Nam Dũng về những lời khuyến khích, động viên và ý kiến quý báu của Thầy để cho bài viết này được hoàn thành.

### Tài liệu

1. Lemmermeyer F., *Resultants*, Department of Mathematics – Faculty of Science – University of Bilkent (2005), 41–46.
2. Ngô Quang Châu, *Luận về tiếng Nam*, Nhà xuất bản Đời mới (1943).
3. Tschirnhaus E. W. v., *A method for removing all intermediate terms from a given equation*, This Bulletin, Vol. 37 (1), No. 143 (2003), 1–3. [Nguyên bản: *Methodus auferendi omnes terminus intermedios ex data equation*, Acta Eruditorum, 2 (1683), 204–207]
4. Woody H., *Polynomial Resultants*, Department of Mathematics and Computer Science, University of Puget Sound (2016), 1–10.
5. `https://math.stackexchange.com/q/2268111`
6. `https://mathworld.wolfram.com/CubicFormula.html`
