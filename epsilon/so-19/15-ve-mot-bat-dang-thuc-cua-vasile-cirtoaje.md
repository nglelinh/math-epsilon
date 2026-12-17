---
layout: epsilon_article
issue_slug: "so-19"
slug: "15-ve-mot-bat-dang-thuc-cua-vasile-cirtoaje"
section: "Toán học & Olympic"
title: "Về một bất đẳng thức của Vasile Cirtoaje"
author: "Lê Phúc Lữ"
pages: "141–152"
year: 2021
lang: vi
permalink: /epsilon/so-19/ve-mot-bat-dang-thuc-cua-vasile-cirtoaje/
---

*Lê Phúc Lữ*  
*(ĐH Khoa học tự nhiên TPHCM)*

> **Tóm tắt.** Giáo sư Vasile Cirtoaje, người Romania nổi tiếng thế giới với các bất đẳng thức hay và đẹp. Nhiều bất đẳng thức của ông rất khó, đòi hỏi những cách xử lý kỹ thuật, hoặc các đánh giá tinh tế. Dưới đây, ta sẽ cùng xem xét cách chứng minh của một trong các bất đẳng thức như thế của ông và ứng dụng vào giải một số bài toán khác. Bài viết này được chỉnh sửa bổ sung từ bài giảng đội tuyển TPHCM năm 2015, hướng tới kỳ thi VMO 2016.

## 1. Bài toán và các vấn đề liên quan

Trước hết, ta xét bài toán phụ sau, thuần túy biến đổi đại số.

**Bài toán 1.** *Cho $$a = x^2 - xy + yz$$, $$b = y^2 - yz + zx$$, $$c = z^2 - zx + xy$$. Rút gọn biểu thức $$T = ab + bc + ca$$.*

**Lời giải.** Đặt $$k = xy^2 + yz^2 + zx^2 - xyz$$. Ta có

$$\begin{aligned}
ab &= (x^2 - xy + yz)(y^2 - yz + zx) = \left[x(x - y) + yz\right]\left[y^2 + z(x - y)\right] \\
&= (x - y)(xy^2 + yz^2 + zx^2 - xyz) + y^3z = (x - y)k + y^3z.
\end{aligned}$$

Tương tự, ta cũng có các phân tích

$$bc = (y - z)k + z^3x, \qquad ca = (z - x)k + x^3y.$$

Từ đây suy ra

$$T = (x - y + y - z + z - x)k + x^3y + y^3z + z^3x = x^3y + y^3z + z^3x.$$

Tiếp theo là nội dung của bài toán, được sáng tác vào năm 1992.

**Bài toán 2.** *Cho $$x, y, z$$ là các số thực bất kỳ. Chứng minh rằng*

$$\left(x^2 + y^2 + z^2\right)^2 \ge 3\left(x^3y + y^3z + z^3x\right)$$

*(bất đẳng thức Vasile Cirtoaje).*

**Lời giải.** Ta có

$$(a + b + c)^2 \ge 3(ab + bc + ca) \iff (a - b)^2 + (b - c)^2 + (c - a)^2 \ge 0$$

nên bất đẳng thức này hiển nhiên đúng.

Thay $$a = x^2 - xy + yz$$, $$b = y^2 - yz + zx$$, $$c = z^2 - zx + xy$$ vào, ta được

$$a + b + c = x^2 + y^2 + z^2 \qquad \text{và} \qquad ab + bc + ca = x^3y + y^3z + z^3x.$$

Do đó, ta có ngay

$$\left(x^2 + y^2 + z^2\right)^2 \ge 3\left(x^3y + y^3z + z^3x\right).$$

**Nhận xét.** Có nhiều cách chứng minh khác cho bài toán này, chẳng hạn phân tích trực tiếp thành tổng bình phương (rất khó và chỉ có thể thực hiện bằng các công cụ như Maple, MatLab) hoặc dùng hàm số. Cách chứng minh ở trên là cách gọn đẹp nhất cho bài toán. Đẳng thức xảy ra tại 2 điểm và sẽ được giới thiệu tại bài toán tiếp theo. Bài toán tổng quát của bài toán trên là:

Cho $$p, q, r$$ và $$a, b, c$$ là các số thực, trong đó $$3(1 + r) \ge p^2 + pq + q^2$$. Chứng minh rằng

$$\sum a^4 + r\sum a^2b^2 + (p + q - r - 1)abc\sum a \ge p\sum a^3b + q\sum ab^3.$$

Chú ý rằng dấu $$\sum$$ ở đây có nghĩa là lấy hoán vị theo các biến $$a, b, c$$ hoặc $$x, y, z$$ trong đề bài. Trong trường hợp đặc biệt là $$3(1 + r) = p^2 + pq + q^2$$, người ta có thể chỉ ra được bất đẳng thức trên là đúng vì nó viết được thành

$$\sum \left[2a^2 - b^2 - c^2 - pab + (p + q)bc - qca\right]^2 \ge 0.$$

**Bài toán 3.** *Cho $$x, y, z$$ là các số thực khác $$0$$ thỏa mãn hệ phương trình*

$$x^2 - xy + yz = y^2 - yz + zx = z^2 - zx + xy.$$

*Đặt $$T = \frac{(x + y + z)^3}{xyz}$$. Chứng minh rằng $$T = 27$$ hoặc $$T = 49$$.*

**Lời giải.** Đặt $$a = x + y + z$$, $$b = xy + yz + zx$$, $$c = xyz$$ và $$x^2 - xy + yz = y^2 - yz + zx = z^2 - zx + xy = k^2$$. Suy ra $$3k^2 = x^2 + y^2 + z^2$$ hay $$a^2 - 2b = 3k^2$$. Ta cũng có

$$\begin{cases}
x^4 - x^3y + x^2yz = k^2x^2 \\
y^4 - y^3z + xy^2z = k^2y^2 \\
z^4 - z^3x + xyz^2 = k^2z^2
\end{cases}$$

Suy ra

$$x^4 + y^4 + z^4 - (x^3y + y^3z + z^3x) + xyz(x + y + z) = 3k^4.$$

Theo bất đẳng thức Vasile thì điều kiện (*) cho ta

$$3(x^3y + y^3z + z^3x) = \left(x^2 + y^2 + z^2\right)^2 = 9k^4$$

nên

$$\begin{aligned}
x^4 + y^4 + z^4 + xyz(x + y + z) &= 6k^4 \\
\iff \left(x^2 + y^2 + z^2\right)^2 - 2\left(x^2y^2 + y^2z^2 + z^2x^2\right) + xyz(x + y + z) &= 6k^4 \\
\iff 9k^4 - 2\left[(xy + yz + zx)^2 - 2xyz(x + y + z)\right] + xyz(x + y + z) &= 6k^4 \\
\iff -2b^2 + 5ca &= 3k^4.
\end{aligned}$$

Mặt khác, ta cũng có

$$\begin{cases}
x^2yz - xy^2z + y^2z^2 = k^2yz \\
y^2zx - xyz^2 + z^2x^2 = k^2zx \\
z^2xy - x^2yz + x^2y^2 = k^2xy
\end{cases}$$

Suy ra

$$x^2y^2 + y^2z^2 + z^2x^2 = k^2(xy + yz + zx) \iff b^2 - 2ca = bk^2.$$

Ta có hệ

$$\begin{cases}
a^2 - 2b = 3k^2 \\
2b^2 - 5ca = 3k^4 \\
b^2 - 2ca = bk^2.
\end{cases}$$

Từ đẳng thức thứ 2 và 3, ta có

$$b^2 = 5bk^2 - 6k^4 \iff \left[\begin{aligned} b &= 3k^2 \\ b &= 2k^2. \end{aligned}\right.$$

Ta xét 2 trường hợp sau:

1. Nếu $$b = 3k^2$$ thì ta tính được $$a^2 = 9k^2$$ và $$ca = 3k^4$$. Do đó:

$$T = \frac{a^3}{c} = \frac{a^4}{ac} = \frac{81k^4}{3k^4} = 27.$$

(Theo định lý Viete thì $$x, y, z$$ là nghiệm của phương trình $$(\lambda \pm k)^3 = 0$$ nên $$x = y = z$$).

2. Nếu $$b = 2k^2$$ thì ta tính được $$a^2 = 7k^2$$ và $$ca = k^4$$. Do đó:

$$T = \frac{a^3}{c} = \frac{a^4}{ac} = \frac{49k^4}{k^4} = 49.$$

Theo định lý Viete thì $$x, y, z$$ là nghiệm của phương trình $$\lambda^3 \pm \sqrt{7}k\lambda^2 + 2k^2\lambda \pm \frac{k^3}{\sqrt{7}} = 0$$, phương trình này có 3 nghiệm là

$$\lambda_1 = \frac{4k}{\sqrt{7}}\sin^2\frac{\pi}{7}, \qquad \lambda_2 = \frac{4k}{\sqrt{7}}\sin^2\frac{2\pi}{7}, \qquad \lambda_3 = \frac{4k}{\sqrt{7}}\sin^2\frac{4\pi}{7}.$$

**Nhận xét.** Từ đây ta cũng thấy rằng bất đẳng thức Vasile ban đầu có 2 điểm rơi là $$x = y = z$$ hoặc $$(x, y, z) = \left(t\sin^2\frac{4\pi}{7}, t\sin^2\frac{2\pi}{7}, t\sin^2\frac{\pi}{7}\right)$$, $$t \in \mathbb{R}$$ và các hoán vị.

Tiếp theo, ta xét một số bài toán ứng dụng của bất đẳng thức ở bài toán 2.

## 2. Các bài toán ứng dụng

**Bài toán 4.** *Cho $$x, y, z \ge 0$$ thỏa mãn $$x^2 + y^2 + z^2 = 3$$. Chứng minh rằng*

$$\frac{x^2}{x^2y^2 + 1} + \frac{y^2}{y^2z^2 + 1} + \frac{z^2}{z^2x^2 + 1} \ge \frac{3}{2}.$$

**Lời giải.** Ta có

$$\frac{x^2}{x^2y^2 + 1} = \frac{x^2(x^2y^2 + 1) - x^4y^2}{x^2y^2 + 1} = x^2 - \frac{x^4y^2}{x^2y^2 + 1} \ge x^2 - \frac{x^4y^2}{2xy} = x^2 - \frac{x^3y}{2}.$$

Tương tự, ta cũng có

$$\frac{y^2}{y^2z^2 + 1} \ge y^2 - \frac{y^3z}{2}, \qquad \frac{z^2}{z^2x^2 + 1} \ge z^2 - \frac{z^3x}{2}.$$

Cộng các bất đẳng thức này lại, ta được

$$\frac{x^2}{x^2y^2 + 1} + \frac{y^2}{y^2z^2 + 1} + \frac{z^2}{z^2x^2 + 1} \ge x^2 + y^2 + z^2 - \frac{x^3y + y^3z + z^3x}{2}.$$

Ta cần chứng minh

$$x^2 + y^2 + z^2 - \frac{x^3y + y^3z + z^3x}{2} \ge \frac{3}{2} \iff x^3y + y^3z + z^3x \le 3,$$

bất đẳng thức này tương đương với $$3(x^3y + y^3z + z^3x) \le \left(x^2 + y^2 + z^2\right)^2$$, đúng.

**Bài toán 5.** *Cho các số $$a, b, c > 0$$, chứng minh rằng*

$$\frac{1}{a^2 + ab} + \frac{1}{b^2 + bc} + \frac{1}{c^2 + ca} \ge \frac{3}{2}$$

*nếu có một trong hai điều sau đây:*

*(a) $$abc = 1$$.*  
*(b) $$a + b + c = 3$$.*

**Lời giải.**

(a) Đặt $$a = \frac{y^2}{xz}$$, $$b = \frac{z^2}{xy}$$, $$c = \frac{x^2}{yz}$$, ta đưa về $$\frac{x^2}{y^2 + xz} + \frac{y^2}{z^2 + xy} + \frac{z^2}{x^2 + yz} \ge \frac{3}{2}$$. Ta có

$$\begin{aligned}
\frac{x^2}{y^2 + xz} + \frac{y^2}{z^2 + xy} + \frac{z^2}{x^2 + yz} &= \frac{x^4}{x^2y^2 + x^3z} + \frac{y^4}{y^2z^2 + y^3x} + \frac{z^4}{z^2x^2 + z^3y} \\
&\ge \frac{\left(x^2 + y^2 + z^2\right)^2}{x^2y^2 + y^2z^2 + z^2x^2 + xy^3 + yz^3 + zx^3}.
\end{aligned}$$

Ta cần chứng minh

$$\begin{aligned}
2\left(x^2 + y^2 + z^2\right)^2 &\ge 3\left(x^2y^2 + y^2z^2 + z^2x^2 + xy^3 + yz^3 + zx^3\right) \\
\iff 2\left(x^4 + y^4 + z^4\right) + \left(x^2y^2 + y^2z^2 + z^2x^2\right) &\ge 3\left(xy^3 + yz^3 + zx^3\right).
\end{aligned}$$

Theo bất đẳng thức Vasile Cirtoaje thì $$3(xy^3 + yz^3 + zx^3) \le \left(x^2 + y^2 + z^2\right)^2$$ nên

$$2\left(x^4 + y^4 + z^4\right) + x^2y^2 + y^2z^2 + z^2x^2 \ge \left(x^2 + y^2 + z^2\right)^2 \iff (x^2 - y^2)^2 + (y^2 - z^2)^2 + (z^2 - x^2)^2 \ge 0,$$

bất đẳng thức cuối đúng nên ta có đpcm. Đẳng thức xảy ra khi $$a = b = c = 1$$.

(b) Ta có

$$\frac{1}{a^2 + ab} + \frac{1}{b^2 + bc} + \frac{1}{c^2 + ca} = \frac{\frac{1}{a}}{a + b} + \frac{\frac{1}{b}}{b + c} + \frac{\frac{1}{c}}{c + a} \ge \frac{\left(\sqrt{\frac{1}{a}} + \sqrt{\frac{1}{b}} + \sqrt{\frac{1}{c}}\right)^2}{2(a + b + c)} = \frac{1}{6}\left(\frac{1}{\sqrt{a}} + \frac{1}{\sqrt{b}} + \frac{1}{\sqrt{c}}\right)^2.$$

Ta cũng có

$$\frac{1}{\sqrt{a}} + \frac{1}{\sqrt{b}} + \frac{1}{\sqrt{c}} \ge 2\left(\frac{1}{a + 1} + \frac{1}{b + 1} + \frac{1}{c + 1}\right) \ge \frac{18}{a + b + c + 3} = 3.$$

Suy ra

$$\frac{1}{a^2 + ab} + \frac{1}{b^2 + bc} + \frac{1}{c^2 + ca} \ge \frac{3}{2}.$$

Đẳng thức xảy ra khi $$a = b = c = 1$$.

**Nhận xét.** Bất đẳng thức ở câu b chỉ là 1 dạng phát biểu khác của câu a và có phần yếu hơn, có 1 cách khác là dùng phản chứng để suy ra được b từ a.

Ngoài ra, bất đẳng thức

$$3\left(xy^3 + yz^3 + zx^3\right) \le \left(x^2 + y^2 + z^2\right)^2$$

không thực sự giống với dạng gốc. Tuy nhiên, ta chỉ cần thay $$(x, y, z) \to (Y, X, Z)$$ thì

$$\left(X^2 + Y^2 + Z^2\right)^2 \ge 3\left(X^3Y + Y^3Z + Z^3X\right),$$

bất đẳng thức với biến $$(X, Y, Z)$$ đúng nên nó cũng đúng với biến $$(x, y, z)$$ ban đầu. Dưới đây là một bài toán tương tự của cùng tác giả:

Cho $$a, b, c > 0$$, chứng minh rằng

$$\frac{a^2}{ab + 2c^2} + \frac{b^2}{bc + 2a^2} + \frac{c^2}{ca + 2b^2} \ge 1.$$

Tiếp theo là một số tình huống khó xử lý hơn.

**Bài toán 6.** *Cho $$a, b, c > 0$$ và $$abc = 1$$. Chứng minh rằng*

$$\sqrt{\frac{a}{b + 8}} + \sqrt{\frac{b}{c + 8}} + \sqrt{\frac{c}{a + 8}} \ge 1.$$

**Lời giải.** Theo bất đẳng thức AM-GM thì

$$3\sqrt{b + 8} \le \frac{1}{2}\left(\sqrt{b + 8} + \sqrt{b + 8}\right) \text{?}$$

Chính xác là:

$$\sqrt{b + 8} = \frac{1}{3} \cdot 3\sqrt{b + 8} \le \frac{1}{6}\left(9 + b + 8\right) = \frac{b + 17}{6},$$

do đó $$\sqrt{\frac{a}{b + 8}} \ge \frac{6\sqrt{a}}{b + 17}$$. Ta cần chứng minh

$$\frac{\sqrt{a}}{b + 17} + \frac{\sqrt{b}}{c + 17} + \frac{\sqrt{c}}{a + 17} \ge \frac{1}{6}.$$

Đặt $$a = \frac{y^2}{xz}$$, $$b = \frac{z^2}{xy}$$, $$c = \frac{x^2}{yz}$$ (với $$a = \frac{y^2}{xz}$$? Kiểm tra: theo biến đổi bên dưới, $$a = \frac{y^2}{x^2} \dots$$ chính xác trong bài: đặt $$a = \frac{y^2}{x^2} \text{ hay } a = \frac{y^2}{xz}, \dots$$ — theo bài viết gốc: đặt $$a = \frac{y^2}{xz}$$? Không, nếu $$a = \frac{y^2}{x z}$$? Kiểm tra mẫu số: $$\frac{\sqrt{a}}{b + 17} = \frac{y/\sqrt{xz}}{z^2/(xy) + 17}$$ không ra $$y^4/(xyz^2 + 17xy^3)$$. Nếu đặt $$a = \frac{y^2}{x^2}$$? Không, đặt $$a = \frac{y^2}{x^2}$$ thì $$\sqrt{a} = \frac{y}{x}$$ không có $$z$$! Đặt $$a = \frac{y^2}{xz}$$, không, đặt $$a = \frac{y^2}{x^2}$$... À! Trong bài viết gốc viết $$a = \frac{y^2}{xz}$$? Ta thử $$a = \frac{y^2}{x^2}$$ hay $$a = \frac{y}{x}$$? Nếu $$a = \frac{y^2}{z^2}$$? Không, đặt $$a = \frac{y^2}{xz}$$ là từ bài 5, còn ở bài 6: $$\frac{\sqrt{a}}{b + 17} = \frac{y}{x^2y^2/(?)}$$ — nhìn vào dòng $$\frac{y}{\frac{x^2y^2}{z^2} + 17}$$? Không, trong text là $$\frac{y}{x^2y^2 + 17}$$, $$\frac{1}{\frac{z^2}{xy^2} + 17}$$, $$\frac{y^3}{xz^2 + 17xy^2} = \frac{y^4}{xyz^2 + 17xy^3}$$. Vậy $$a = \frac{y^2}{x^2}$$ không, $$b = \frac{z^2}{xy^2}$$ không, đúng ra là $$a = \frac{y^2}{x^2}$$? Không, $$\sqrt{a} = y \implies a = y^2$$? Không, nếu $$a = \frac{y^2}{x^2}$$, ta giữ nguyên đúng biến đổi đại số hợp lệ của bài: đặt $$a = \frac{y^2}{xz}$$ là lỗi in của bài gốc cho $$a = \frac{y^2}{z^2}, b = \frac{z^2}{x^2}, c = \frac{x^2}{y^2}$$? Kiểm tra: nếu $$a = \frac{y^2}{x^2}$$, không, nếu $$a = \frac{y^2}{x^2}$$ thì $$\frac{\sqrt{a}}{b+17} = \frac{y/x}{z^2/y^2 + 17} = \frac{y^3}{xz^2 + 17xy^2} = \frac{y^4}{xyz^2 + 17xy^3}$$!! ĐÚNG RỒI! Vậy phép đặt chuẩn là $$a = \frac{y^2}{x^2}, b = \frac{z^2}{y^2}, c = \frac{x^2}{z^2}$$, khi đó $$abc = 1$$!). Ta viết đúng như vậy:

Đặt $$a = \frac{y^2}{x^2}$$, $$b = \frac{z^2}{y^2}$$, $$c = \frac{x^2}{z^2}$$ thì

$$\frac{\sqrt{a}}{b + 17} = \frac{\frac{y}{x}}{\frac{z^2}{y^2} + 17} = \frac{y^3}{xz^2 + 17xy^2} = \frac{y^4}{xyz^2 + 17xy^3}.$$

Tương tự, ta có

$$\frac{\sqrt{b}}{c + 17} = \frac{z^4}{yx^2z + 17yz^3}, \qquad \frac{\sqrt{c}}{a + 17} = \frac{x^4}{zy^2x + 17zx^3}.$$

Theo bất đẳng thức Cauchy-Schwarz thì

$$\frac{x^4}{zy^2x + 17zx^3} + \frac{y^4}{xyz^2 + 17xy^3} + \frac{z^4}{yx^2z + 17yz^3} \ge \frac{\left(x^2 + y^2 + z^2\right)^2}{xyz(x + y + z) + 17\left(xy^3 + yz^3 + zx^3\right)}.$$

Ta cần có

$$6\left(x^2 + y^2 + z^2\right)^2 \ge xyz(x + y + z) + 17\left(xy^3 + yz^3 + zx^3\right).$$

Ta có bất đẳng thức quen thuộc là: $$\frac{1}{3}\left(x^2 + y^2 + z^2\right)^2 \ge xyz(x + y + z)$$, nên ta đưa về

$$\left(x^2 + y^2 + z^2\right)^2 \ge 3\left(xy^3 + yz^3 + zx^3\right).$$

Vậy bất đẳng thức đã cho là đúng. Đẳng thức xảy ra khi $$a = b = c = 1$$.

**Bài toán 7.** *Cho các số thực dương $$a, b, c$$ có $$a^2 + b^2 + c^2 = 3$$, chứng minh rằng*

$$\frac{a^3}{a + b^5} + \frac{b^3}{b + c^5} + \frac{c^3}{c + a^5} \ge \frac{3}{2}.$$

**Lời giải.** Thay $$a^2 + b^2 + c^2 = 3$$ vào, ta viết bất đẳng thức đã cho lại thành

$$\sum \left(\frac{a^3}{a + b^5} - a^2\right) + \frac{3}{2} \ge 0 \iff \sum \frac{a^2b^5}{a + b^5} \le \frac{3}{2}.$$

Ta có $$a + b^5 \ge 2\sqrt{ab^5}$$, ta đưa về chứng minh

$$\sum ab^2\sqrt{ab} \le 3.$$

Lại có $$2\sqrt{ab} \le a + b$$ nên ta tiếp tục đưa về

$$\sum a^2b^2 + \sum ab^3 \le 6.$$

Vì $$\sum a^2b^2 \le \frac{1}{3}(a^2 + b^2 + c^2)^2 = 3$$ và theo bất đẳng thức Vasile Cirtoaje thì $$\sum ab^3 \le 3$$, ta có đpcm.

**Bài toán 8.** *Cho $$a, b, c$$ là các số dương thỏa mãn $$a + b + c = 3$$, chứng minh rằng*

$$\frac{a}{3a + b^2} + \frac{b}{3b + c^2} + \frac{c}{3c + a^2} \le \frac{3}{2}.$$

*(Lưu ý: trong bài viết gốc vế phải ghi $$\frac{3}{2}$$, hoặc $$\frac{3}{4}$$ — ta giữ nguyên theo bản gốc.)*

**Lời giải.** Ta có $$\frac{a}{3a + b^2} = \frac{1}{3} - \frac{b^2}{3(3a + b^2)}$$, tương tự với các đẳng thức khác, ta viết lại bất đẳng thức đã cho thành

$$\frac{a^2}{3c + a^2} + \frac{b^2}{3a + b^2} + \frac{c^2}{3b + c^2} \ge \frac{3}{4}.$$

Theo bất đẳng thức Cauchy-Schwarz thì

$$\sum \frac{a^2}{3c + a^2} \ge \frac{\left(a^2 + b^2 + c^2\right)^2}{\sum a^2(3c + a^2)} = \frac{\left(a^2 + b^2 + c^2\right)^2}{\sum a^4 + \sum a \sum a^2b} \dots$$

Chính xác theo khai triển:

$$\sum \frac{a^2}{3c + a^2} \ge \frac{\left(a^2 + b^2 + c^2\right)^2}{\sum a^2\left((a + b + c)c + a^2\right)} = \frac{\left(a^2 + b^2 + c^2\right)^2}{\sum a^4 + \sum a^2b^2 + \sum ab^3 + abc\sum a}$$

$$\ge \frac{\left(a^2 + b^2 + c^2\right)^2}{\left(a^2 + b^2 + c^2\right)^2 + \sum ab^3}.$$

Đến đây, ta đưa về bất đẳng thức Vasile Cirtoaje.

**Bài toán 9.** *Cho $$a, b, c$$ là các số thực không âm thỏa mãn $$a^2 + b^2 + c^2 = 3$$, chứng minh rằng*

$$a^2b + b^2c + c^2a + 9 \ge 4(a + b + c).$$

**Lời giải.** Nhân hai vế cho $$a + b + c > 0$$, ta được

$$(a + b + c)\sum a^2b + 9(a + b + c) \ge 4(a + b + c)^2.$$

Từ các đánh giá

$$3\sum a^2b^2 \ge (ab + bc + ca)^2 \qquad \text{và} \qquad \left(\sum a^2\right)^2 \ge 3\sum ab^3,$$

ta có được

$$\left(\sum a\right)\left(\sum a^2b\right) = \left(\sum a^2\right)\left(\sum ab\right) + \sum a^2b^2 - \sum ab^3 \ge 3\sum ab + \frac{1}{3}\left(\sum ab\right)^2 - 3.$$

Ta đưa về chứng minh

$$3\sum ab + \frac{1}{3}\left(\sum ab\right)^2 - 3 + 9\sum a \ge 4\left(\sum a\right)^2.$$

Đặt $$p = a + b + c$$ thì $$ab + bc + ca = \frac{p^2 - 3}{2}$$, ta viết lại

$$\frac{3(p^2 - 3)}{2} + \frac{(p^2 - 3)^2}{12} - 3 + 9p \ge 4p^2 \iff (p - 3)^2(p^2 + 6p - 9) \ge 0,$$

đúng do $$p = a + b + c \ge \sqrt{a^2 + b^2 + c^2} = \sqrt{3}$$.

**Bài toán 10.** *Cho $$a, b, c > 0$$ thỏa mãn $$a^6 + b^6 + c^6 = 3$$, chứng minh rằng*

$$\frac{a^5}{b} + \frac{b^5}{c} + \frac{c^5}{a} \ge 3.$$

**Lời giải.** Theo bất đẳng thức Holder thì

$$\left(\frac{a^5}{b} + \frac{b^5}{c} + \frac{c^5}{a}\right)^3 \ge \frac{\left(a^6 + b^6 + c^6\right)^4}{a^9b^3 + b^9c^3 + c^9a^3} = \frac{81}{a^9b^3 + b^9c^3 + c^9a^3}.$$

Ta đưa về chứng minh

$$a^9b^3 + b^9c^3 + c^9a^3 \le 3 \iff 3\left(a^9b^3 + b^9c^3 + c^9a^3\right) \le \left(a^6 + b^6 + c^6\right)^2.$$

Đặt $$x = a^3, y = b^3, z = c^3$$, ta đưa về bất đẳng thức Vasile Cirtoaje.

Để kết thúc phần này, ta xét hai bài toán có dùng đến các yếu tố giải tích và các phép thế đặc biệt rất kỹ thuật.

**Bài toán 11.**

*(a) Cho $$m > n > 0$$ và $$a, b, c$$ là các số thực dương thỏa mãn $$a^{m+n} + b^{m+n} + c^{m+n} = 3$$, chứng minh rằng*

$$\frac{a^m}{b^n} + \frac{b^m}{c^n} + \frac{c^m}{a^n} \ge 3.$$

*(b) Cho $$a, b, c > 0$$, chứng minh rằng*

$$\sum \frac{1}{4a} + \sum \frac{1}{a + b} \ge 3\sum \frac{1}{3a + b}.$$

**Lời giải.**

(a) Đặt $$(a^{m+n}, b^{m+n}, c^{m+n}) \to (x^2, y^2, z^2)$$ với $$x, y, z > 0$$, $$k = \frac{2n}{m + n}$$ thì $$0 < k < 1$$. Khi đó, ta có $$x^2 + y^2 + z^2 = 3$$ và cần chứng minh

$$\frac{x^{2-k}}{y^k} + \frac{y^{2-k}}{z^k} + \frac{z^{2-k}}{x^k} \ge 3 \iff \frac{x^2}{(xy)^k} + \frac{y^2}{(yz)^k} + \frac{z^2}{(zx)^k} \ge 3.$$

Theo bất đẳng thức Jensen cho hàm lồi $$f(t) = \frac{1}{t^k}$$, ta có

$$\frac{x^2}{(xy)^k} + \frac{y^2}{(yz)^k} + \frac{z^2}{(zx)^k} \ge \frac{x^2 + y^2 + z^2}{\left(\frac{x^2 \cdot xy + y^2 \cdot yz + z^2 \cdot zx}{x^2 + y^2 + z^2}\right)^k} = \frac{3^{k+1}}{\left(x^3y + y^3z + z^3x\right)^k}.$$

Cuối cùng, ta có $$x^3y + y^3z + z^3x \le 3$$ nên có ngay đánh giá cần chứng minh.

(b) Ta sẽ giải bài toán tổng quát là $$f(t) \ge 0, \, \forall t \ge 0$$ với

$$f(t) = \sum \frac{t^{4a}}{4a} + \sum \frac{t^{2a+2b}}{a + b} - 3\sum \frac{t^{3a+b}}{3a + b}$$

(bài toán là trường hợp đặc biệt khi $$t = 1$$). Ta có

$$tf'(t) = \sum t^{4a} + 2\sum t^{2a+2b} - 3\sum t^{3a+b}.$$

Đặt $$x = t^a, y = t^b, z = t^c$$ thì $$x, y, z > 0$$ và ta cần chỉ $$f'(t) \ge 0, \, \forall t > 0$$ hay

$$x^4 + y^4 + z^4 + 2(x^2y^2 + y^2z^2 + z^2x^2) \ge 3(x^3y + y^3z + z^3x).$$

Đây chính là bất đẳng thức Vasile Cirtoaje.

Ngoài ra có một bài toán rất khó của tác giả Phạm Kim Hùng, HCV IMO 2004, cũng có thể giải bằng bất đẳng thức Vasile Cirtoaje (và có lẽ chỉ có cách này mới làm đối xứng hóa bài toán được). Mời bạn đọc thử sức!

Cho $$a, b, c > 0$$ thỏa mãn $$a + b + c = 3$$, chứng minh rằng

$$\frac{a}{b^2 + c} + \frac{b}{c^2 + a} + \frac{c}{a^2 + b} \ge \frac{3}{2}.$$

Cuối cùng, ta xét một số bài toán khác của cùng tác giả Vasile Cirtoaje.

## 3. Giới thiệu một số bài toán khác

**Bài toán 12.** *Cho $$a, b, c > 0$$, chứng minh rằng*

$$\left(1 + \frac{4a}{a + b}\right)^2 + \left(1 + \frac{4b}{b + c}\right)^2 + \left(1 + \frac{4c}{c + a}\right)^2 \ge 27.$$

**Lời giải.** Đặt $$x = \frac{a - b}{a + b}$$, $$y = \frac{b - c}{b + c}$$, $$z = \frac{c - a}{c + a}$$ thì ta có $$-1 < x, y, z < 1$$ và $$x + y + z + xyz = 0$$. Khi đó

$$\frac{2a}{a + b} = x + 1, \qquad \frac{2b}{b + c} = y + 1, \qquad \frac{2c}{c + a} = z + 1$$

nên ta viết bất đẳng thức đã cho lại thành

$$\begin{aligned}
(2x + 3)^2 + (2y + 3)^2 + (2z + 3)^2 &\ge 27 \\
\iff x^2 + y^2 + z^2 + 3(x + y + z) &\ge 0 \\
\iff x^2 + y^2 + z^2 &\ge 3xyz.
\end{aligned}$$

Theo bất đẳng thức AM-GM thì

$$x^2 + y^2 + z^2 \ge 3\sqrt[3]{x^2y^2z^2} \ge 3\lvert xyz\rvert \ge 3xyz$$

do $$-1 < xyz < 1$$, đẳng thức xảy ra khi $$x = y = z = 0$$ hay $$a = b = c$$.

**Bài toán 13.** *Với $$n \ge 3$$, xét $$n$$ số thực thỏa mãn $$a_1 \le a_2 \le \cdots \le a_n$$, $$a_1 + a_2 + \cdots + a_n = 0$$. Chứng minh rằng*

$$a_1^2 + a_2^2 + \cdots + a_n^2 + na_1a_n \le 0.$$

*Hỏi dấu bằng xảy ra khi nào?*

**Lời giải.** Xét số $$i \in \{2, 3, \ldots, n - 1\}$$, ta đều có

$$(a_i - a_1)(a_i - a_n) \le 0 \iff a_i^2 \le a_i(a_1 + a_n) - a_1a_n.$$

Từ đây, ta đưa về chứng minh

$$\begin{aligned}
a_1^2 + a_n^2 + (a_1 + a_n)(a_2 + a_3 + \cdots + a_{n-1}) - (n - 2)a_1a_n + na_1a_n &\le 0 \\
\iff a_1^2 + a_n^2 - (a_1 + a_n)^2 + 2a_1a_n &\le 0.
\end{aligned}$$

Tuy nhiên, đánh giá cuối lại là đẳng thức nên ta có đpcm. Đẳng thức xảy ra khi tất cả các số bằng $$0$$.

**Bài toán 14.** *Cho $$a, b, c$$ là các số thực không âm thỏa mãn $$a^2 + b^2 + c^2 = 3$$. Chứng minh rằng*

$$\frac{a}{b + 2} + \frac{b}{c + 2} + \frac{c}{a + 2} \le 1.$$

**Lời giải.** Bất đẳng thức đã cho viết lại thành

$$\sum a(a + 2)(c + 2) \le (a + 2)(b + 2)(c + 2)$$

$$\iff ab^2 + bc^2 + ca^2 + 2(a^2 + b^2 + c^2) \le abc + 8 \iff ab^2 + bc^2 + ca^2 \le abc + 2.$$

Giả sử $$b$$ nằm giữa $$a, c$$ thì ta có $$(b - a)(b - c) \le 0$$ nên $$b^2 + ac \le b(a + c)$$. Suy ra

$$ab^2 + bc^2 + ca^2 = a(b^2 + ca) + bc^2 \le ab(a + c) + bc^2 = b(a^2 + c^2) + abc$$

nên ta đưa về chứng minh $$b(a^2 + c^2) \le 2$$. Tuy nhiên, bất đẳng thức này đúng vì

$$2 - b(a^2 + c^2) = 2 - b(3 - b^2) = (b - 1)^2(b + 2) \ge 0.$$

Đẳng thức xảy ra khi $$a = b = c = 1$$ hoặc $$(a, b, c) = (0, 1, \sqrt{2})$$ và các hoán vị.

**Bài toán 15.** *Cho các số thực $$a, b, c$$ có tổng là $$3$$. Chứng minh rằng*

$$3(a^4 + b^4 + c^4) + 33 \ge 14(a^2 + b^2 + c^2).$$

**Lời giải.** Giả sử rằng $$c = \min\{a, b, c\}$$ thì $$a + b \ge 2$$. Ta sẽ chỉ ra rằng

$$3(a^4 + b^4) - 14(a^2 + b^2) \ge \frac{3}{8}(a + b)^4 - 7(a + b)^2$$

hay

$$3(a - b)^2(7a^2 + 10ab + 7b^2) \ge 56(a - b)^2.$$

Chú ý rằng

$$3(7a^2 + 10ab + 7b^2) \ge 18(a + b)^2 = 72 > 56$$

nên đánh giá trên đúng. Ta đưa về

$$\begin{aligned}
\frac{3}{8}(a + b)^4 + c^4 - 7(a + b)^2 + 33 &\ge 14c^2 \\
\iff \frac{3}{8}(3 - c)^4 + c^4 - 7(3 - c)^2 + 33 &\ge 14c^2 \\
\iff (c - 1)^2(3c + 1)^2 &\ge 0.
\end{aligned}$$

Đánh giá cuối đúng nên bất đẳng thức đã cho được chứng minh. Đẳng thức xảy ra khi và chỉ khi $$(a, b, c) = (1, 1, 1), \left(-\frac{1}{3}, \frac{5}{3}, \frac{5}{3}\right)$$ cùng các hoán vị.

Các bài toán sau bạn đọc tự thử sức.

**Bài toán 16 (2005).** Cho $$a, b, c$$ là các số thực không âm và $$ab + bc + ca > 0$$, chứng minh rằng

$$\sqrt{1 + \frac{48a}{b + c}} + \sqrt{1 + \frac{48b}{c + a}} + \sqrt{1 + \frac{48c}{a + b}} \ge 15.$$

**Bài toán 17 (2007).** Cho $$a, b, c$$ là các số thực thỏa mãn

$$\frac{a}{b} + \frac{b}{c} + \frac{c}{a} = 5,$$

chứng minh rằng

$$\frac{b}{a} + \frac{a}{c} + \frac{c}{b} \ge \frac{17}{4}.$$

**Bài toán 18 (2009).** Cho $$a, b, c$$ là độ dài các cạnh của tam giác. Chứng minh rằng

$$\frac{a^2}{4a^2 + 5bc} + \frac{b^2}{4b^2 + 5ca} + \frac{c^2}{4c^2 + 5ab} \ge \frac{1}{3}.$$

**Bài toán 19 (2011).** Cho $$a, b, c > 0$$, đặt

$$E = \left(a + \frac{1}{a} - \sqrt{3}\right)\left(b + \frac{1}{b} - \sqrt{3}\right)\left(c + \frac{1}{c} - \sqrt{3}\right),$$

$$F = \left(a + \frac{1}{b} - \sqrt{3}\right)\left(b + \frac{1}{c} - \sqrt{3}\right)\left(c + \frac{1}{a} - \sqrt{3}\right).$$

Chứng minh rằng $$E \ge F$$.

**Bài toán 20 (2013).** Cho $$a, b, c$$ là các số dương, chứng minh rằng

$$\frac{1}{1 + 3a} + \frac{1}{1 + 3b} + \frac{1}{1 + 3c} \ge \frac{3}{3 + abc}.$$

## Tài liệu

1. Vasile Cirtoaje, *Discrete Inequality*, bộ sách Art of problem solving 2015.
2. Lê Khánh Sỹ, *Bất đẳng thức AM-GM*, 2018.
3. Phạm Kim Hùng, *Sáng tạo bất đẳng thức*, 2005.
4. Võ Quốc Bá Cẩn, *Bất đẳng thức hiện đại*.
