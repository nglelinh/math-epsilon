---
layout: epsilon_article
issue_slug: "so-17"
slug: "11-mot-so-bat-dang-thuc-trong-cac-ky-thi-olympic-toan-hoc-quoc-te"
section: "Toán học & Olympic"
title: "Một số bất đẳng thức trong các kỳ thi Olympic Toán học Quốc tế"
author: "Ngô Văn Thái"
pages: "111–126"
year: 2020
lang: vi
permalink: /epsilon/so-17/mot-so-bat-dang-thuc-trong-cac-ky-thi-olympic-toan-hoc-quoc-te/
---

*Ngô Văn Thái*
*(Thái Bình)*

> **Giới thiệu.** Kỳ thi Olympic Toán học Quốc tế (IMO) được tổ chức mỗi năm một lần bắt đầu từ năm 1959 đến nay. Kỳ thi này chỉ dành cho học sinh THPT, nội dung đề thi gồm có 6 bài toán thuộc các phân môn khác nhau trong chương trình Toán học sơ cấp. Đây là kỳ thi danh giá nhất hành tinh, vì thế qui mô kỳ thi ngày càng được phát triển không ngừng, chất lượng kỳ thi cũng được nâng lên ngang tầm thời đại. Ảnh hưởng tích cực của kỳ thi là rất lớn, đã tạo động lực thúc đẩy phong trào phát hiện và bồi dưỡng nhân tài Toán học trên Thế giới một cách rộng khắp mạnh mẽ. Những thí sinh đạt giải cao trong kỳ thi IMO, phần lớn các em sau đó đều đi theo nghiệp làm toán rồi trở thành hoặc các nhà toán học, hoặc các nhà khoa học, nhà giáo có sử dụng nhiều đến toán. Sau mỗi năm ban tổ chức kỳ thi Quốc tế thường thay đổi dạng toán và nâng dần độ khó đề thi. Bởi vậy từng quốc gia có thí sinh tham dự kỳ thi, phải nắm bắt qui luật này để đổi mới công việc tuyển học sinh năng khiếu, đổi mới nội dung và định thời gian giảng dạy cho phù hợp đạt hiệu quả cao nhất. Trong đề thi IMO của những năm gần đây không thấy xuất hiện câu chứng minh bất đẳng thức, lý do vì sao thì chỉ có ban giám khảo Quốc tế là hiểu rõ hơn ai hết. Song có một điều dễ nhận thấy, câu bất đẳng thức trong các kỳ thi Olympic trước đây thường là câu khó, nó đã cản trở nhiều sỹ tử muốn giành điểm thi tuyệt đối và cũng là câu đem lại sự quan tâm đặc biệt của những người đam mê Toán học sơ cấp.
>
> Tác giả xin trân trọng gửi tới bạn đọc *"Một số bài toán bất đẳng thức trong các kỳ thi Olympic Toán học Quốc tế"* có cách giải chỉ dùng kiến thức THCS và những mở rộng mới đẹp để bạn đọc tham khảo. Sau khi các bạn đọc xong chuyên đề này tác giả tin rằng giải toán bất đẳng thức sẽ không còn là một trở ngại đối với các bạn nữa, đó chính là điều tác giả mong muốn nhất.

### 1. IMO 1961, Hungary

**Bài toán 1.** *Gọi $$a, b, c$$ là độ dài ba cạnh của một tam giác có diện tích là $$S$$. Chứng minh rằng*

$$a^2 + b^2 + c^2 \ge 4\sqrt{3} S.$$

**Lời giải 1.** Vì $$a, b, c$$ là độ dài ba cạnh của một tam giác nên $$a + b - c > 0$$, $$b + c - a > 0$$, $$c + a - b > 0$$. Áp dụng bất đẳng thức AM–GM ta có

$$a + b + c \ge 3\sqrt[3]{(a + b - c)(b + c - a)(c + a - b)},$$

hay là

$$\begin{aligned}
\sqrt[3]{(a + b + c)^4} &\ge 3\sqrt[3]{16 \left(\frac{a + b + c}{2}\right)\left(\frac{a + b - c}{2}\right)\left(\frac{b + c - a}{2}\right)\left(\frac{c + a - b}{2}\right)} \\
&= 3\sqrt[3]{16 S^2}.
\end{aligned}$$

Do đó

$$(a + b + c)^2 \ge 3\sqrt{3} \cdot 4S.$$

Kết hợp với đánh giá quen thuộc $$3(a^2 + b^2 + c^2) \ge (a + b + c)^2$$, ta được

$$a^2 + b^2 + c^2 \ge 4\sqrt{3} S.$$

Bài toán được chứng minh. $$\square$$

**Lời giải 2.** Ta có đẳng thức (bạn đọc tự chứng minh)

$$2(a^2 b^2 + b^2 c^2 + c^2 a^2) - (a^4 + b^4 + c^4) = 16S^2.$$

Kết hợp với đánh giá

$$a^4 + b^4 + c^4 \ge \frac{1}{3}(a^2 + b^2 + c^2)^2 \ge a^2 b^2 + b^2 c^2 + c^2 a^2,$$

ta được

$$a^4 + b^4 + c^4 + \frac{1}{3}(a^2 + b^2 + c^2)^2 \ge 16S^2 + a^4 + b^4 + c^4,$$

suy ra

$$a^2 + b^2 + c^2 \ge 4\sqrt{3} S.$$

Chứng minh hoàn tất. $$\square$$

### 2. IMO 1961, Hungary

**Bài toán 2.** *Gọi $$P$$ là điểm tùy ý nằm trong tam giác $$ABC$$, $$PA$$ cắt $$BC$$ ở $$D$$, $$PB$$ cắt $$AC$$ ở $$E$$, $$PC$$ cắt $$AB$$ ở $$F$$. Chứng minh rằng có ít nhất một trong các tỷ số sau đây không lớn hơn $$2$$: $$\frac{AP}{PD}, \frac{BP}{PE}, \frac{CP}{PF}$$ và cũng có ít nhất một trong các tỷ số trên không nhỏ hơn $$2$$.*

**Lời giải.** Theo định lý Gergonne thì

$$\frac{PD}{AD} + \frac{PE}{BE} + \frac{PF}{CF} = 1,$$

suy ra trong ba tỷ số $$\frac{PD}{AD}, \frac{PE}{BE}, \frac{PF}{CF}$$ có ít nhất một tỷ số không nhỏ hơn $$\frac{1}{3}$$.

Không mất tính tổng quát ta giả sử tỷ số $$\frac{PD}{AD} \ge \frac{1}{3}$$. Từ

$$\frac{PD}{AD} \ge \frac{1}{3} \implies \frac{AD}{PD} \le 3 \implies \frac{AP + PD}{PD} \le 3 \implies \frac{AP}{PD} \le 2.$$

Chứng minh tương tự trong ba tỷ số $$\frac{AP}{PD}, \frac{BP}{PE}, \frac{CP}{PF}$$ cũng có ít nhất một tỷ số không nhỏ hơn $$2$$. Khi điểm $$P$$ trùng với trọng tâm $$G$$ của tam giác $$ABC$$ thì các tỷ số trên đều bằng $$2$$.

Bài toán được chứng minh. $$\square$$

**Nhận xét.** Năm 1818 nhà toán học Gergonne người Pháp đã chứng minh định lý sau:

*Nếu điểm $$P$$ nằm trong tam giác $$ABC$$, các đường thẳng $$AP, BP, CP$$ cắt các cạnh $$BC, AC, AB$$ theo thứ tự lần lượt tại $$D, E, F$$, thì*

$$\frac{PD}{AD} + \frac{PE}{BE} + \frac{PF}{CF} = 1.$$

Cách chứng minh định lý Gergonne rất đơn giản xin dành lại cho bạn đọc. Như vậy thực chất bài toán này chỉ là một hệ quả của định lý Gergonne mà thôi (lời giải trên khác với lời giải đưa ra trong đáp án của kỳ thi).

### 3. IMO 1964, Liên Xô

**Bài toán 3.** *Cho $$a, b, c$$ là độ dài ba cạnh của một tam giác. Chứng minh rằng*

$$a^2(b + c - a) + b^2(c + a - b) + c^2(a + b - c) \le 3abc.$$

**Lời giải 1.** Vì $$a, b, c$$ là độ dài ba cạnh của một tam giác nên

$$(a - b)^2(a + b - c) \ge 0,$$

$$(b - c)^2(b + c - a) \ge 0,$$

$$(c - a)^2(c + a - b) \ge 0.$$

Cộng vế theo vế của ba bất đẳng thức trên và rút gọn sẽ được

$$3abc \ge a^2(b + c - a) + b^2(c + a - b) + c^2(a + b - c).$$

Dấu bằng xảy ra khi tam giác đã cho đều. Bài toán được chứng minh. $$\square$$

**Lời giải 2.** Không mất tính tổng quát giả sử

$$a \ge b \ge c > 0 \implies a^2 + bc \ge b^2 + ca \ge c^2 + ab.$$

Theo bất đẳng thức hoán vị sẽ được

$$a(a^2 + bc) + b(b^2 + ca) \ge a(b^2 + ca) + b(a^2 + bc),$$

$$a(a^2 + bc) + c(c^2 + ab) \ge a(c^2 + ab) + c(a^2 + bc),$$

$$b(b^2 + ca) + c(c^2 + ab) \ge b(c^2 + ab) + c(b^2 + ca).$$

Cộng vế với vế của ba bất đẳng thức trên ta có điều phải chứng minh. $$\square$$

**Nhận xét.** Với giả thiết tương tự, mời bạn đọc thử sức với các bất đẳng thức sau:

$$a^2(2b - c) + b^2(2c - a) + c^2(2a - b) \ge 3abc,$$

$$a^2(2c - b) + b^2(2a - c) + c^2(2b - a) \ge 3abc.$$

### 4. IMO 1969, Rumania

**Bài toán 4.** *Cho $$x_1, x_2 > 0$$, $$x_1 y_1 > z_1^2$$, $$x_2 y_2 > z_2^2$$. Chứng minh rằng*

$$\frac{1}{x_1 y_1 - z_1^2} + \frac{1}{x_2 y_2 - z_2^2} \ge \frac{8}{(x_1 + x_2)(y_1 + y_2) - (z_1 + z_2)^2}.$$

**Lời giải.** Từ giả thiết ta được $$y_1, y_2 > 0$$. Đặt

$$x_1 y_1 - z_1^2 = k_1, \quad x_2 y_2 - z_2^2 = k_2, \quad k_1, k_2 > 0.$$

Vì

$$\begin{aligned}
(x_1 + x_2)(y_1 + y_2) - (z_1 + z_2)^2 &= (x_1 y_1 - z_1^2) + (x_2 y_2 - z_2^2) + x_1 y_2 + x_2 y_1 - 2z_1 z_2 \\
&= k_1 + k_2 + \left(\frac{k_1 + z_1^2}{y_1}\right)y_2 + \left(\frac{k_2 + z_2^2}{y_2}\right)y_1 - 2z_1 z_2 \\
&= k_1 + k_2 + \left(\frac{k_1 y_2}{y_1} + \frac{k_2 y_1}{y_2}\right) + \left(\frac{z_1^2 y_2}{y_1} + \frac{z_2^2 y_1}{y_2}\right) - 2z_1 z_2.
\end{aligned}$$

Theo bất đẳng thức Cauchy–Schwarz hai số ta được

$$\left(\frac{k_1 y_2}{y_1} + \frac{k_2 y_1}{y_2}\right) \ge 2\sqrt{k_1 k_2}, \quad \left(\frac{z_1^2 y_2}{y_1} + \frac{z_2^2 y_1}{y_2}\right) \ge 2\lvert z_1 z_2 \rvert.$$

Do đó

$$(x_1 + x_2)(y_1 + y_2) - (z_1 + z_2)^2 \ge k_1 + k_2 + 2\sqrt{k_1 k_2} + 2\lvert z_1 z_2 \rvert - 2z_1 z_2 \ge \left(\sqrt{k_1} + \sqrt{k_2}\right)^2.$$

Suy ra

$$\frac{8}{\left(\sqrt{k_1} + \sqrt{k_2}\right)^2} \ge \frac{8}{(x_1 + x_2)(y_1 + y_2) - (z_1 + z_2)^2}.$$

Lại sử dụng bất đẳng thức Cauchy–Schwarz ta dễ dàng chứng minh được

$$\frac{1}{k_1} + \frac{1}{k_2} \ge \frac{8}{\left(\sqrt{k_1} + \sqrt{k_2}\right)^2}.$$

Vậy

$$\frac{1}{x_1 y_1 - z_1^2} + \frac{1}{x_2 y_2 - z_2^2} \ge \frac{8}{(x_1 + x_2)(y_1 + y_2) - (z_1 + z_2)^2}.$$

Đẳng thức xảy ra khi và chỉ khi $$x_1 = x_2, y_1 = y_2, z_1 = z_2$$. Bài toán được chứng minh. $$\square$$

**Nhận xét.** Khái quát bài toán ta dễ dàng có được một mở rộng sau:

*Cho $$x_1, x_2, \dots, x_n \in \mathbb{R}^+$$, $$y_1, y_2, \dots, y_n, z_1, z_2, \dots, z_n \in \mathbb{R}$$, thỏa mãn*

$$x_k y_k - z_k^2 > 0, \quad \forall k = \overline{1, n}.$$

*Chứng minh rằng*

$$\sum_{k=1}^n \frac{1}{x_k y_k - z_k^2} \ge \frac{n^3}{\left(\sum_{k=1}^n x_k\right)\left(\sum_{k=1}^n y_k\right) - \left(\sum_{k=1}^n z_k\right)^2}.$$

Nếu sử dụng hai bất đẳng thức Minkowski ta còn chứng minh được bài toán tổng quát dưới đây:

*Cho*

$$x_{ik}, z_k > 0, \quad \prod_{i=1}^m x_{ik} - z_k^m > 0, \quad \forall i = \overline{1, m}, \forall k = \overline{1, n}, \quad m, n \in \mathbb{N}^*.$$

*Chứng minh rằng*

$$\sum_{k=1}^n \frac{1}{\left(\prod_{i=1}^m x_{ik} - z_k^m\right)} \ge \frac{n^{m+1}}{\prod_{i=1}^m \left(\sum_{k=1}^n x_{ik}\right) - \left(\sum_{k=1}^n z_k\right)^m}.$$

### 5. IMO 1975, Bungaria

**Bài toán 5.** *Cho*

$$\begin{cases}
a_1 \ge a_2 \ge \dots \ge a_n \\
b_1 \ge b_2 \ge \dots \ge b_n
\end{cases}$$

*gọi $$(c_1, c_2, \dots, c_n)$$ là một hoán vị tùy ý của $$(b_1, b_2, \dots, b_n)$$. Chứng minh rằng*

$$(a_1 - b_1)^2 + (a_2 - b_2)^2 + \dots + (a_n - b_n)^2 \le (a_1 - c_1)^2 + (a_2 - c_2)^2 + \dots + (a_n - c_n)^2.$$

**Lời giải.** Vì $$(c_1, c_2, \dots, c_n)$$ là một hoán vị tùy ý của $$(b_1, b_2, \dots, b_n)$$ nên

$$b_1^2 + b_2^2 + \dots + b_n^2 = c_1^2 + c_2^2 + \dots + c_n^2.$$

Theo bất đẳng thức hoán vị thì

$$a_1 c_1 + a_2 c_2 + \dots + a_n c_n \le a_1 b_1 + a_2 b_2 + \dots + a_n b_n,$$

tương đương với

$$-2a_1 b_1 - 2a_2 b_2 - \dots - 2a_n b_n \le -2a_1 c_1 - 2a_2 c_2 - \dots - 2a_n c_n,$$

$$(a_1 - b_1)^2 + (a_2 - b_2)^2 + \dots + (a_n - b_n)^2 \le (a_1 - c_1)^2 + (a_2 - c_2)^2 + \dots + (a_n - c_n)^2.$$

Dấu bằng xảy ra khi và chỉ khi hoặc

$$a_1 = a_2 = \dots = a_n \quad \text{hoặc} \quad b_1 = b_2 = \dots = b_n.$$

Bài toán được chứng minh. $$\square$$

**Nhận xét.** Dùng phép biến đổi tương đương bài toán trên ta sẽ được bài toán sau:

*Cho $$a_1 \ge a_2 \ge \dots \ge a_n$$; $$b_1 \ge b_2 \ge \dots \ge b_n$$. Gọi $$(c_1, c_2, \dots, c_n)$$ là một hoán vị tùy ý của $$(b_1, b_2, \dots, b_n)$$. Chứng minh rằng*

$$(a_1 + b_1)^2 + (a_2 + b_2)^2 + \dots + (a_n + b_n)^2 \ge (a_1 + c_1)^2 + (a_2 + c_2)^2 + \dots + (a_n + c_n)^2.$$

Khái quát cách giải, áp dụng nhị thức Newton lại cho ta bài toán mở rộng đẹp sau:

*Cho hai dãy số thực không âm $$a_1, a_2, \dots, a_n$$; $$b_1, b_2, \dots, b_n$$ và $$(x_1, x_2, \dots, x_n)$$ là một hoán vị tùy ý của $$(b_1, b_2, \dots, b_n)$$, $$m \in \mathbb{N}^*$$:*

- *a) Nếu $$a_1, a_2, \dots, a_n$$ và $$b_1, b_2, \dots, b_n$$ sắp thứ tự cùng chiều, thì*

  $$(a_1 + b_1)^m + (a_2 + b_2)^m + \dots + (a_n + b_n)^m \ge (a_1 + x_1)^m + (a_2 + x_2)^m + \dots + (a_n + x_n)^m.$$

- *b) Nếu $$a_1, a_2, \dots, a_n$$ và $$b_1, b_2, \dots, b_n$$ sắp thứ tự ngược chiều, thì*

  $$(a_1 + b_1)^m + (a_2 + b_2)^m + \dots + (a_n + b_n)^m \le (a_1 + x_1)^m + (a_2 + x_2)^m + \dots + (a_n + x_n)^m.$$

### 6. IMO 1983, Pháp

**Bài toán 6.** *Cho $$a, b, c$$ là độ dài ba cạnh của tam giác. Chứng minh rằng*

$$a^2 b(a - b) + b^2 c(b - c) + c^2 a(c - a) \ge 0.$$

**Lời giải 1.** Thay

$$a = y + z, \quad b = z + x, \quad c = x + y \quad (\text{phép thế Ravi}).$$

Bất đẳng thức đã cho có thể viết lại thành

$$(y + z)^2 (z + x)(y - x) + (z + x)^2 (x + y)(z - y) + (x + y)^2 (y + z)(x - z) \ge 0,$$

hay là

$$x^3 z + y^3 x + z^3 y \ge x^2 yz + y^2 zx + z^2 xy.$$

Bất đẳng thức này đúng theo bất đẳng thức Cauchy–Schwarz dưới đây:

$$(x^3 z + y^3 x + z^3 y)(y^2 zx + z^2 xy + x^2 yz) \ge (x^2 yz + y^2 zx + z^2 xy)^2.$$

Vậy bất đẳng thức ban đầu được chứng minh. $$\square$$

**Lời giải 2 (Leeb Bernhard).** Không mất tính tổng quát, giả sử $$a = \max(a, b, c)$$, thì

$$a^2 b(a - b) + b^2 c(b - c) + c^2 a(c - a) = a(b + c - a)(b - c)^2 + b(a - b)(a - c)(a + b - c) \ge 0.$$

Chứng minh hoàn tất. $$\square$$

**Nhận xét.** Bạn đọc có thể thử sức bằng cách thay điều kiện của bài toán thành $$a \ge b \ge c > 0$$.

**Bài toán mở rộng:** *Gọi $$a, b, c$$ là độ dài ba cạnh của một tam giác và $$n \in \mathbb{N}, n \ge 2$$. Chứng minh rằng*

$$a^n b(a - b) + b^n c(b - c) + c^n a(c - a) \ge 0.$$

### 7. IMO 1984, Tiệp Khắc

**Bài toán 7.** *Cho ba số thực không âm $$a, b, c$$ thỏa mãn $$a + b + c = 1$$. Chứng minh rằng*

$$0 \le ab + bc + ca - 2abc \le \frac{7}{27}.$$

**Lời giải.** Vì $$a + b + c = 1$$, nên

$$ab + bc + ca - 2abc = ab(1 - c) + bc(1 - a) + ca \ge 0.$$

Đẳng thức xảy ra khi và chỉ khi $$(a, b, c)$$ là một trong các bộ $$(1, 0, 0)$$, $$(0, 1, 0)$$, $$(0, 0, 1)$$.

Từ giả thiết ta có

$$(1 - 2a) + (1 - 2b) + (1 - 2c) = 1.$$

Cho nên tổng của hai số bất kỳ trong 3 số $$1 - 2a, 1 - 2b, 1 - 2c$$ đều không âm nên chỉ có thể xảy ra hai trường hợp:

- **(i)** Tất cả ba số đều không âm. Khi đó theo bất đẳng thức AM–GM ta có

  $$(1 - 2a)(1 - 2b)(1 - 2c) \le \left(\frac{(1 - 2a) + (1 - 2b) + (1 - 2c)}{3}\right)^3,$$

  tương đương với

  $$1 - 2(a + b + c) + 4(ab + bc + ca) - 8abc \le \frac{1}{27},$$

  $$4(ab + bc + ca) - 8abc \le \frac{1}{27} + 1,$$

  $$ab + bc + ca - 2abc \le \frac{7}{27}.$$

- **(ii)** Có đúng một số âm. Khi đó hiển nhiên

  $$(1 - 2a)(1 - 2b)(1 - 2c) < \frac{1}{27},$$

  hay là

  $$ab + bc + ca - 2abc < \frac{7}{27}.$$

Đẳng thức xảy ra khi và chỉ khi $$a = b = c = \frac{1}{3}$$.

Bài toán được chứng minh. $$\square$$

### 8. IMO 1995, Canada

**Bài toán 8.** *Cho $$a, b, c$$ là ba số thực dương thỏa mãn $$abc = 1$$. Chứng minh rằng*

$$\frac{1}{a^3(b + c)} + \frac{1}{b^3(c + a)} + \frac{1}{c^3(a + b)} \ge \frac{3}{2}.$$

**Lời giải.** Đặt $$x = \frac{1}{a}, y = \frac{1}{b}, z = \frac{1}{c}$$ thì $$xyz = 1$$ và bất đẳng thức trở thành

$$S = \frac{x^2}{y + z} + \frac{y^2}{z + x} + \frac{z^2}{x + y} \ge \frac{3}{2}.$$

Theo bất đẳng thức Schwarz và bất đẳng thức Cauchy thì

$$S \ge \frac{(x + y + z)^2}{(y + z) + (z + x) + (x + y)} = \frac{x + y + z}{2} \ge \frac{3\sqrt[3]{xyz}}{2} = \frac{3}{2}.$$

Đẳng thức xảy ra khi và chỉ khi $$x = y = z = 1$$, tức là $$a = b = c = 1$$. $$\square$$

**Nhận xét.** Ta có bất đẳng thức tổng quát sau, với điều kiện tương tự:

$$\frac{1}{a^k(b + c)} + \frac{1}{b^k(c + a)} + \frac{1}{c^k(a + b)} \ge \frac{3}{2}, \quad k \ge 2.$$

### 9. IMO 1996, Ấn Độ

**Bài toán 9.** *Cho lục giác lồi $$ABCDEF$$ có $$AB$$ song song với $$DE$$, $$BC$$ song song với $$EF$$ và $$CD$$ song song với $$FA$$. Gọi $$R_A, R_C, R_E$$ là bán kính đường tròn ngoại tiếp các tam giác $$FAB, BCD, DEF$$ tương ứng và gọi $$P$$ là chu vi của lục giác. Chứng minh rằng*

$$R_A + R_C + R_E \ge \frac{P}{2}.$$

**Lời giải (John Scholes).** Áp dụng định lý hàm số sin cho các tam giác tương ứng, ta có

$$2R_A = \frac{BF}{\sin A}, \quad 2R_C = \frac{BD}{\sin C}, \quad 2R_E = \frac{FD}{\sin E}.$$

Kéo dài các cạnh $$BC$$ và $$FE$$ và kẻ các đường thẳng $$(a)$$ và $$(d)$$ qua $$A$$ và $$D$$ vuông góc với chúng. Khi đó $$BF$$ lớn hơn hay bằng các đoạn vuông góc đi qua $$A$$ và đi qua $$D$$.

![Lục giác lồi ABCDEF với các đường vuông góc (a) và (d)](/public/epsilon/so-17/figures/fig11-1.svg)

Ta có thể tìm được độ dài các đoạn này bằng cách chiếu $$BA$$ và $$AF$$ lên $$(a)$$ để được $$AB \sin B + AF \sin F$$. Tương tự, độ dài đoạn qua $$D$$ bằng $$CD \sin C + DE \sin E$$. Do đó

$$2BF \ge AB \sin B + AF \sin F + CD \sin C + DE \sin E.$$

Tương tự

$$2BD \ge BC \sin B + CD \sin D + AF \sin A + EF \sin E,$$

và

$$2FD \ge AB \sin A + BC \sin C + DE \sin D + EF \sin F.$$

Từ đó

$$\begin{aligned}
\frac{2BF}{\sin A} + \frac{2BD}{\sin C} + \frac{2FD}{\sin E} &\ge AB\left(\frac{\sin A}{\sin E} + \frac{\sin B}{\sin A}\right) + BC\left(\frac{\sin B}{\sin C} + \frac{\sin C}{\sin E}\right) + CD\left(\frac{\sin C}{\sin A} + \frac{\sin D}{\sin C}\right) \\
&\quad + DE\left(\frac{\sin E}{\sin A} + \frac{\sin D}{\sin E}\right) + EF\left(\frac{\sin E}{\sin C} + \frac{\sin F}{\sin E}\right) + FA\left(\frac{\sin F}{\sin A} + \frac{\sin A}{\sin C}\right).
\end{aligned}$$

Bây giờ ta sử dụng điều kiện các cạnh song song để suy ra $$A = D, B = E, C = F$$. Mỗi một thừa số được nhân với các cạnh đều có dạng $$x + \frac{1}{x}$$ có giá trị nhỏ nhất bằng $$2$$ khi $$x = 1$$. Do đó

$$\frac{2BF}{\sin A} + \frac{2BD}{\sin C} + \frac{2FD}{\sin E} \ge 2P.$$

Bài toán được chứng minh. $$\square$$

### 10. IMO 2000, Hàn Quốc

**Bài toán 10.** *Cho $$a, b, c$$ là ba số thực dương thỏa mãn $$abc = 1$$. Chứng minh rằng*

$$\left(a - 1 + \frac{1}{b}\right)\left(b - 1 + \frac{1}{c}\right)\left(c - 1 + \frac{1}{a}\right) \le 1.$$

**Lời giải.** Từ điều kiện, ta đặt $$x = a, y = 1, z = \frac{1}{b} = ca$$, bất đẳng thức trở thành

$$(x - y + z)\left(\frac{y}{z} - 1 + \frac{x}{z}\right)\left(\frac{z}{x} - 1 + \frac{1}{x}\right) \le 1,$$

tương đương với

$$\left(\frac{z + x - y}{y}\right)\left(\frac{x + y - z}{z}\right)\left(\frac{y + z - x}{x}\right) \le 1,$$

$$(x + y - z)(y + z - x)(z + x - y) \le xyz.$$

Đây chính là bất đẳng thức Schur quen thuộc. Bài toán được chứng minh. $$\square$$

### 11. IMO 2001, Hoa Kỳ

**Bài toán 11.** *Cho $$x, y, z$$ là ba số thực dương. Chứng minh rằng*

$$\frac{x}{\sqrt{x^2 + 8yz}} + \frac{y}{\sqrt{y^2 + 8zx}} + \frac{z}{\sqrt{z^2 + 8xy}} \ge 1.$$

**Lời giải 1 (Nguyễn Khắc Minh).** Áp dụng bất đẳng thức Cauchy–Schwarz ta có

$$\frac{x}{\sqrt{x^2 + 8yz}} + \frac{y}{\sqrt{y^2 + 8zx}} + \frac{z}{\sqrt{z^2 + 8xy}} \ge \frac{(x + y + z)^2}{x\sqrt{x^2 + 8yz} + y\sqrt{y^2 + 8zx} + z\sqrt{z^2 + 8xy}}.$$

Lại áp dụng bất đẳng thức Cauchy–Schwarz, ta có

$$x\sqrt{x^2 + 8yz} + y\sqrt{y^2 + 8zx} + z\sqrt{z^2 + 8xy} \le \sqrt{(x + y + z)(x^3 + y^3 + z^3 + 24xyz)}.$$

Như vậy, ta chỉ cần chứng minh

$$(x + y + z)^3 \ge x^3 + y^3 + z^3 + 24xyz,$$

$$x^2 y + x^2 z + y^2 x + y^2 z + z^2 x + z^2 y \ge 6xyz.$$

Hiển nhiên theo bất đẳng thức AM–GM. $$\square$$

**Lời giải 2.** Ta sẽ chứng minh

$$\frac{x}{\sqrt{x^2 + 8yz}} \ge \frac{\sqrt[3]{x^4}}{\sqrt[3]{x^4} + \sqrt[3]{y^4} + \sqrt[3]{z^4}}.$$

Thật vậy, bằng cách bình phương hai vế ta có thể viết bất đẳng thức trên lại như sau

$$\left(\sqrt[3]{x^4} + \sqrt[3]{y^4} + \sqrt[3]{z^4}\right)^2 \sqrt[3]{x^4} \ge \sqrt[3]{x^4} \cdot x^2 (x^2 + 8yz)\text{?}$$

(Chính xác là: $$\left(\sqrt[3]{x^4} + \sqrt[3]{y^4} + \sqrt[3]{z^4}\right)^2 x^2 \ge \sqrt[3]{x^8}(x^2 + 8yz)$$, tức chia hai vế cho $$\sqrt[3]{x^8}$$ hoặc nhân tương đương với $$\left(\sqrt[3]{x^4} + \sqrt[3]{y^4} + \sqrt[3]{z^4}\right)^2 \ge \sqrt[3]{x^4}(x^2 + 8yz) / x^{2/3}$$ — theo đúng biến đổi của tác giả:)

$$\left(\sqrt[3]{x^4} + \sqrt[3]{y^4} + \sqrt[3]{z^4}\right)^2 \left(\sqrt[3]{x^4}\right)^2 \text{?}$$

Sử dụng bất đẳng thức AM–GM, ta có

$$\begin{aligned}
\left[\left(\sqrt[3]{x^4} + \sqrt[3]{y^4} + \sqrt[3]{z^4}\right)^2 - \left(\sqrt[3]{x^4}\right)^2\right] &= \left(2\sqrt[3]{x^4} + \sqrt[3]{y^4} + \sqrt[3]{z^4}\right)\left(\sqrt[3]{y^4} + \sqrt[3]{z^4}\right) \\
&\ge 4\sqrt[3]{x^2 yz} \cdot 2\sqrt[3]{y^2 z^2} \\
&= 8\sqrt[3]{x^2} \cdot yz,
\end{aligned}$$

hay là

$$\left(\sqrt[3]{x^4} + \sqrt[3]{y^4} + \sqrt[3]{z^4}\right)^2 \ge \left(\sqrt[3]{x^4}\right)^2 + 8\sqrt[3]{x^2} \cdot yz = \sqrt[3]{x^2}(x^2 + 8yz),$$

tương đương với

$$\frac{x}{\sqrt{x^2 + 8yz}} \ge \frac{\sqrt[3]{x^4}}{\sqrt[3]{x^4} + \sqrt[3]{y^4} + \sqrt[3]{z^4}}.$$

Do đó

$$\sum \frac{x}{\sqrt{x^2 + 8yz}} \ge \sum \frac{\sqrt[3]{x^4}}{\sqrt[3]{x^4} + \sqrt[3]{y^4} + \sqrt[3]{z^4}} = 1.$$

Bài toán được chứng minh. $$\square$$

**Nhận xét.** Từ bài toán xin đề xuất hai bài toán mở rộng mới sau đây:

1. *Cho $$x, y, z$$ là ba số thực dương. Chứng minh rằng với $$0 \le \alpha \le 1$$ ta có*

   $$\frac{x}{\sqrt{x^2 + 8yz} - \alpha x} + \frac{y}{\sqrt{y^2 + 8zx} - \alpha y} + \frac{z}{\sqrt{z^2 + 8xy} - \alpha z} \ge \frac{3}{3 - \alpha}.$$

2. *Cho ba số thực dương $$a, b, c$$ và $$p, q \in \mathbb{Z}^+, p \ge 2q$$. Chứng minh rằng*

   $$\frac{a}{\sqrt[p]{(a^2 + 8bc)^q}} + \frac{b}{\sqrt[p]{(b^2 + 8ca)^q}} + \frac{c}{\sqrt[p]{(c^2 + 8ab)^q}} \ge (a + b + c)^{\frac{p - 2q}{p}}.$$

### 12. IMO 2005, Mexico

**Bài toán 12.** *Cho ba số thực dương $$x, y, z$$ thỏa mãn $$xyz \ge 1$$. Chứng minh rằng*

$$\frac{x^5 - x^2}{x^5 + y^2 + z^2} + \frac{y^5 - y^2}{y^5 + z^2 + x^2} + \frac{z^5 - z^2}{z^5 + x^2 + y^2} \ge 0.$$

**Lời giải (Iurie Boreico).** Gọi $$S$$ là vế trái của bài toán, với $$x, y, z > 0$$ thì

$$(x^3 - 1)\bigl[x^3(x^2 + y^2 + z^2) - (x^5 + y^2 + z^2)\bigr] = (x^3 - 1)^2(y^2 + z^2) \ge 0.$$

Do đó

$$\frac{x^5 - x^2}{x^5 + y^2 + z^2} \ge \frac{x^3 - 1}{x(x^2 + y^2 + z^2)} = \frac{x^2 - \frac{1}{x}}{x^2 + y^2 + z^2} \ge \frac{x^2 - yz}{x^2 + y^2 + z^2}.$$

Cộng vế với vế bất đẳng thức này với hai bất đẳng thức tương tự, ta được

$$S \ge \frac{x^2 + y^2 + z^2 - (xy + yz + zx)}{x^2 + y^2 + z^2} \ge 0.$$

Đẳng thức xảy ra khi và chỉ khi $$x = y = z = 1$$. $$\square$$

**Nhận xét.** Một số bài toán tổng quát:

- *Cho $$x, y, z$$ là các số thực dương thỏa mãn $$xyz \ge 1$$. Chứng minh rằng với $$0 \le 2r \le k \le \frac{5r}{2}$$ ta có*

  $$\frac{x^k - x^r}{x^k + y^r + z^r} + \frac{y^k - y^r}{y^k + z^r + x^r} + \frac{z^k - z^r}{z^k + x^r + y^r} \ge 0.$$

- *Cho ba số thực dương $$x, y, z$$ thỏa mãn điều kiện $$xyz \ge 1$$ và $$\alpha \ge \beta + 3$$, $$\beta > -1$$, $$\lambda \in \mathbb{R}$$. Chứng minh rằng*

  $$\frac{x^\alpha - x^\beta}{x^{\beta + \lambda + 1} + y^\lambda + z^\lambda} + \frac{y^\alpha - y^\beta}{y^{\beta + \lambda + 1} + z^\lambda + x^\lambda} + \frac{z^\alpha - z^\beta}{z^{\beta + \lambda + 1} + x^\lambda + y^\lambda} \ge 0.$$

### 13. IMO 2008, Tây Ban Nha

**Bài toán 13.** *Cho ba số thực $$x, y, z \neq 1$$ thỏa mãn $$xyz = 1$$. Chứng minh rằng*

$$\frac{x^2}{(x - 1)^2} + \frac{y^2}{(y - 1)^2} + \frac{z^2}{(z - 1)^2} \ge 1.$$

*Chứng minh rằng đẳng thức xảy ra tại vô số bộ $$(x, y, z)$$ hữu tỉ.*

**Lời giải.** Vì $$x, y, z \neq 1$$ và $$xyz = 1$$ nên tồn tại ba số thực dương $$a, b, c$$ sao cho $$x = \frac{a}{b}, y = \frac{b}{c}, z = \frac{c}{a}$$ và $$a, b, c$$ là ba số phân biệt. Ta cần chứng minh

$$\frac{a^2}{(a - b)^2} + \frac{b^2}{(b - c)^2} + \frac{c^2}{(c - a)^2} \ge 1.$$

Theo bất đẳng thức Cauchy–Schwarz sẽ được

$$\sum \frac{a^2}{(a - b)^2} \ge \frac{[a(a - c) + b(b - a) + c(c - b)]^2}{(a - b)^2(a - c)^2 + (b - c)^2(b - a)^2 + (c - a)^2(c - b)^2}. \tag{1}$$

Chú ý rằng

$$[a(a - c) + b(b - a) + c(c - b)]^2 = (a^2 + b^2 + c^2 - ab - bc - ca)^2,$$

và

$$(a - b)^2(a - c)^2 + (b - c)^2(b - a)^2 + (c - a)^2(c - b)^2 = (a^2 + b^2 + c^2 - ab - bc - ca)^2,$$

nên

$$\frac{a^2}{(a - b)^2} + \frac{b^2}{(b - c)^2} + \frac{c^2}{(c - a)^2} \ge 1.$$

Đánh giá $$(1)$$ xảy ra đẳng thức khi

$$\frac{\frac{a}{a - b}}{(a - b)(a - c)} = \frac{\frac{b}{b - c}}{(b - c)(b - a)} = \frac{\frac{c}{c - a}}{(c - a)(c - b)},$$

tương đương với

$$\frac{a}{(a - b)^2(a - c)} = \frac{b}{(b - c)^2(b - a)} = \frac{c}{(c - a)^2(c - b)},$$

$$\frac{b}{a} + \frac{c}{b} + \frac{a}{c} = 3,$$

hay

$$\frac{1}{x} + \frac{1}{y} + \frac{1}{z} = 3.$$

Từ phương trình này ta chọn

$$(x, y, z) = \left(\frac{n}{(n + 1)^2}, -n(n + 1), -\frac{n + 1}{n^2}\right), \quad n \in \mathbb{Q}.$$

Chứng minh hoàn tất. $$\square$$

### 14. IMO 2012, Argentina

**Bài toán 14.** *Cho $$n - 1$$ số thực dương $$a_2, a_3, \dots, a_n$$ thỏa mãn $$a_2 a_3 \cdots a_n = 1$$. Chứng minh*

$$(1 + a_2)^2 (1 + a_3)^3 \cdots (1 + a_n)^n > n^n.$$

**Lời giải.** Với $$k \in \mathbb{N}, 2 \le k \le n$$, áp dụng bất đẳng thức AM–GM ta có

$$1 + a_k = \underbrace{\frac{1}{k - 1} + \frac{1}{k - 1} + \dots + \frac{1}{k - 1}}_{k - 1} + a_k \ge k \sqrt[k]{a_k \cdot \underbrace{\frac{1}{(k - 1)} \cdot \frac{1}{(k - 1)} \cdots \frac{1}{(k - 1)}}_{k - 1}},$$

do đó

$$(1 + a_k)^k \ge \frac{k^k}{(k - 1)^{k - 1}} a_k,$$

suy ra

$$\prod_{k=2}^n (1 + a_k)^k \ge \prod_{k=2}^n \left[\frac{k^k}{(k - 1)^{k - 1}} a_k\right] = n^n \cdot a_2 a_3 \cdots a_n = n^n.$$

Vậy

$$(1 + a_2)^2 (1 + a_3)^3 \cdots (1 + a_n)^n \ge n^n. \tag{2}$$

Dấu bằng của $$(2)$$ xảy ra khi

$$a_2 a_3 \cdots a_n = 1, \quad a_2 = 1, a_3 = \frac{1}{2}, a_4 = \frac{1}{3}, \dots, a_n = \frac{1}{n - 1},$$

hay là

$$a_2 a_3 \cdots a_n = 1, \quad a_2 a_3 \cdots a_n = 1 \cdot \frac{1}{2} \cdot \frac{1}{3} \cdots \frac{1}{n - 1},$$

hoặc

$$\frac{1}{2 \cdot 3 \cdots (n - 1)} = 1, \quad (\text{vô lý}).$$

Do đó dấu đẳng thức không xảy ra. Bài toán được chứng minh. $$\square$$

### Tài liệu

1. Vũ Dương Thụy, Nguyễn Văn Nho, 2003; *40 năm Olympic Toán học Quốc tế*, Nhà xuất bản Giáo dục.
2. Trần Nam Dũng, 2017; *Phương pháp giải toán qua các bài toán Olympic*, Nhà xuất bản Thế giới.
3. Trần Phương, Võ Quốc Bá Cẩn, Trần Quốc Anh, 2010; *Vẻ đẹp bất đẳng thức trong các kỳ thi Olympic toán học*, Nhà xuất bản Đại học Quốc gia Hà Nội.
4. Ngô Văn Thái, 2018; *Sáng tạo - Làm chặt*, Tạp chí Epsilon.
5. Ngô Văn Thái, 2019; *Phương pháp mới chứng minh bất đẳng thức*, Gặp gỡ Toán học–Vật lý, Bà Rịa Vũng Tàu.
6. Phạm Kim Hùng, 2006; *Sáng tạo bất đẳng thức*, Nhà xuất bản Tri thức.
7. Tạp chí *Toán học và Tuổi trẻ*.
8. `www.kalva.demon.co.uk`
