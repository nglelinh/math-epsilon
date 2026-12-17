---
layout: epsilon_article
issue_slug: "so-20"
slug: "09-bat-dang-thuc-va-cuc-tri-trong-de-thi-tuyen-sinh-vao-lop-10-nam-2021"
section: "Toán học phổ thông"
title: "Bất đẳng thức và cực trị trong đề thi tuyển sinh vào lớp 10 năm 2021"
author: "Trần Nam Dũng"
pages: "64–81"
year: 2021
lang: vi
permalink: /epsilon/so-20/bat-dang-thuc-va-cuc-tri-trong-de-thi-tuyen-sinh-vao-lop-10-nam-2021/
---

*Trần Nam Dũng (Thành phố Hồ Chí Minh)*

## Giới thiệu

Qua việc rà soát các đề thi chuyên Toán tuyển sinh lớp 10 năm 2021 trên cả nước (nhờ sự tổng hợp của nhóm *Hướng tới Olympic toán VN*), có thể thấy các bài toán bất đẳng thức và cực trị xuất hiện ở hơn $$80\%$$ số đề thi. Nhiều bài có độ khó tương đương đề thi học sinh giỏi quốc gia (VMO), đòi hỏi kỹ thuật xử lý khéo léo chứ không đơn giản như vẻ bề ngoài khi nhìn lời giải ngắn gọn. Bài viết này tổng hợp, giải chi tiết và bình luận 36 bài toán tiêu biểu từ các trường và địa phương, nhấn mạnh yếu tố thẩm mỹ, sự gọn đẹp và tránh lối ra đề cồng kềnh, đánh đố.

## 1. Đề bài và lời giải

**Bài toán 1 (Gia Lai).** *Cho $$x, y \ge 0$$ thỏa mãn $$x + y = 2$$. Tìm giá trị lớn nhất và giá trị nhỏ nhất của biểu thức*

$$P = (5x^2 + 7y)(5y^2 + 7x) + 151xy.$$

*Lời giải.* Bài này cơ bản, phù hợp với thi tuyển sinh 10. Đặt $$t = xy$$ và sử dụng điều kiện $$x + y = 2$$ ta tính được $$P$$ theo $$t$$ như sau

$$P = 25t^2 - 10t + 280 = (5t - 1)^2 + 279.$$

Đến đây dễ dàng tìm được giá trị nhỏ nhất và lớn nhất trên $$t \in [0, 1]$$. $$\square$$

**Bài toán 2 (Quảng Bình).** *Cho $$x, y, z \in [5, 7]$$. Chứng minh rằng*

$$\sqrt{xy + 1} + \sqrt{yz + 1} + \sqrt{zx + 1} > x + y + z.$$

*Lời giải.* Do $$x, y \in [5, 7]$$ suy ra $$\lvert x - y \rvert \le 2$$. Từ đó

$$1 + xy \ge \frac{(x - y)^2}{4} + xy = \frac{(x + y)^2}{4}.$$

Dấu bằng xảy ra khi $$\lvert x - y \rvert = 2$$ (tuy nhiên ba số không thể đồng thời cách nhau đôi một bằng 2 nên dấu bất đẳng thức là ngặt). $$\square$$

**Bài toán 3 (Đại học Khoa học, Huế).** *Cho $$a, b, c$$ là độ dài ba cạnh của một tam giác. Chứng minh rằng*

$$3(ab + bc + ca) \le (a + b + c)^2 < 4(ab + bc + ca).$$

*Lời giải.* Vế trái tương đương $$(a - b)^2 + (b - c)^2 + (c - a)^2 \ge 0$$. Vế phải dùng $$a^2 < a(b + c)$$ cộng ba bất đẳng thức tương tự là xong. $$\square$$

**Bài toán 4 (Tây Ninh).** *Cho $$x, y, z$$ là các số thực thỏa mãn $$0 \le x, y, z \le 1$$. Tìm giá trị lớn nhất của biểu thức*

$$T = 2(x^3 + y^3 + z^3) - (x^2y + y^2z + z^2x).$$

*Lời giải 1.* Ta dự đoán giá trị lớn nhất là $$3$$ đạt được khi $$x = y = z = 1$$. Từ điều kiện $$0 \le x, y, z \le 1$$, ta có $$(1 - x^2)(1 - y) \ge 0$$, suy ra

$$-x^2y \le 1 - x^2 - y.$$

Cộng bất đẳng thức này và các bất đẳng thức tương tự, ta có

$$-x^2y - y^2z - z^2x \le 3 - (x^2 + y^2 + z^2 + x + y + z).$$

Từ đó

$$\begin{aligned}
T &= 2(x^3 + y^3 + z^3) - x^2y - y^2z - z^2x \\
&\le 2(x^3 + y^3 + z^3) + 3 - (x^2 + y^2 + z^2 + x + y + z) \\
&= 3 - x(1 - x)(1 + 2x) - y(1 - y)(1 + 2y) - z(1 - z)(1 + 2z) \le 3.
\end{aligned}$$

Dấu bằng xảy ra khi $$x = y = z = 1$$. $$\square$$

*Lời giải 2.* Trước hết ta chứng minh $$2x^3 - x^2y \le 2x - xy$$. Thật vậy, điều cần chứng minh tương đương với

$$2x(1 - x^2) - xy(1 - x^2) \ge 0 \Leftrightarrow x(1 - x^2)(2 - y) \ge 0.$$

Tương tự

$$2y^3 - y^2z \le 2y - yz, \quad 2z^3 - z^2x \le 2z - zx.$$

Suy ra

$$T \le 2(x + y + z) - (xy + yz + zx). \tag{1}$$

Ta lại có

$$(1 - x)(1 - y) + (1 - y)(1 - z) + (1 - z)(1 - x) \ge 0.$$

Suy ra

$$3 + xy + yz + zx - 2(x + y + z) \ge 0. \tag{2}$$

Từ (1) và (2) suy ra $$T \le 3$$. Dấu bằng xảy ra chẳng hạn khi $$x = y = z = 1$$. $$\square$$

*Lời giải 3 (dành cho THPT).* Vì $$T$$ là biểu thức thuần nhất bậc $$3$$ nên giá trị lớn nhất đạt được khi có một biến bằng $$1$$, chẳng hạn $$z = 1$$. Khi đó

$$T = 2(x^3 + y^3 + 1) - x^2y - y^2 - x \le x^2 + x + y^2 + y + 3 - 1 - x^2y - y^2 - x = 3 - (1 - x^2)(1 - y) \le 3.$$

Vậy giá trị lớn nhất cần tìm là $$3$$. $$\square$$

**Bài toán 5 (Bình Dương).** *Cho $$x, y, z > 0$$ thỏa mãn $$xy + yz + zx = 1$$. Chứng minh rằng:*

$$10x^2 + 10y^2 + z^2 \ge 4.$$

*Dấu bằng xảy ra khi nào?*

*Lời giải.* Dùng AM-GM có trọng số. Do vai trò $$x, y$$ như nhau, ta tách

$$\left(10 - \frac{a^2}{2}\right)x^2 + \left(10 - \frac{a^2}{2}\right)y^2 + \frac{a^2x^2 + z^2}{2} + \frac{a^2y^2 + z^2}{2} \ge (20 - a^2)xy + axz + ayz.$$

Ta chọn $$a$$ sao cho $$20 - a^2 = a$$, giải ra được $$a = 4$$. Dấu bằng xảy ra khi và chỉ khi $$x = y$$ và $$4x = 4y = z$$, tức là khi $$x = y = \frac{1}{3}, z = \frac{4}{3}$$. $$\square$$

**Bài toán 6 (Cần Thơ).** *Cho $$x, y, z$$ là các số thực dương. Chứng minh rằng*

$$\frac{(x + 2)^2}{y + z} + \frac{(y + 2)^2}{z + x} + \frac{(z + 2)^2}{x + y} \ge 12.$$

*Lời giải.* Sử dụng bất đẳng thức Cauchy-Schwarz ở dạng phân thức, ta có

$$VT \ge \frac{(x + y + z + 6)^2}{2(x + y + z)}.$$

Tiếp tục áp dụng AM-GM cho hai số $$x + y + z$$ và $$6$$ thì

$$(x + y + z + 6)^2 \ge 4(x + y + z) \cdot 6 = 24(x + y + z).$$

Suy ra điều phải chứng minh. $$\square$$

**Bài toán 7 (Tiền Giang).** *Cho $$a, b, c$$ là các số thực dương thay đổi thỏa mãn $$abc = 1$$. Tìm giá trị lớn nhất của biểu thức*

$$M = \frac{1}{a^2 + 2b^2 + 3} + \frac{1}{b^2 + 2c^2 + 3} + \frac{1}{c^2 + 2a^2 + 3}.$$

*Lời giải.* Liên hệ với đẳng thức quen thuộc: với $$abc = 1$$ thì

$$\frac{1}{ab + b + 1} + \frac{1}{bc + c + 1} + \frac{1}{ca + a + 1} = 1.$$

Ta có

$$a^2 + 2b^2 + 3 = (a^2 + b^2) + (b^2 + 1) + 2 \ge 2(ab + b + 1).$$

Từ đó

$$\frac{1}{a^2 + 2b^2 + 3} \le \frac{1}{2(ab + b + 1)}.$$

Suy ra GTNN? Không, GTLN cần tìm bằng $$\frac{1}{2}$$, đạt được khi $$a = b = c = 1$$. $$\square$$

**Bài toán 8 (Quảng Nam).** *Cho ba số thực dương $$x, y, z$$ thỏa mãn $$xy + yz + zx = xyz$$. Tìm giá trị nhỏ nhất của biểu thức*

$$H = \frac{x^2}{9z + zx^2} + \frac{y^2}{9x + xy^2} + \frac{z^2}{9y + yz^2}.$$

*Lời giải.* Chia điều kiện cho $$xyz$$ được $$\frac{1}{x} + \frac{1}{y} + \frac{1}{z} = 1$$ rồi đặt $$a = \frac{1}{x}, b = \frac{1}{y}, c = \frac{1}{z}$$. Khi đó $$a + b + c = 1$$ và

$$H = \frac{a}{9b^2 + 1} + \frac{b}{9c^2 + 1} + \frac{c}{9a^2 + 1}.$$

Dùng AM-GM ngược dấu:

$$\frac{a}{9b^2 + 1} = \frac{a + 9ab^2 - 9ab^2}{9b^2 + 1} = a - \frac{9ab^2}{9b^2 + 1} \ge a - \frac{9ab^2}{6b} = a - \frac{3ab}{2}.$$

Cộng ba bất đẳng thức tương tự và dùng $$3(ab + bc + ca) \le (a + b + c)^2$$:

$$H \ge a + b + c - \frac{3}{2}(ab + bc + ca) \ge 1 - \frac{3}{2} \cdot \frac{1}{3} = \frac{1}{2}.$$

Dấu bằng xảy ra khi $$a = b = c = \frac{1}{3}$$, tức là khi $$x = y = z = 3$$. $$\square$$

**Bài toán 9 (Ninh Thuận).** *Cho các số thực dương $$x, y, z$$ thỏa mãn $$xyz = \frac{1}{8}$$. Chứng minh rằng*

$$\frac{1}{xy + yz + zx} - \frac{1}{x + y + z} \le \frac{2}{3}.$$

*Lời giải.* Đặt $$x + y + z = \frac{6}{t^2}$$. Sử dụng đánh giá $$(xy + yz + zx)^2 \ge 3xyz(x + y + z)$$, ta suy ra

$$(xy + yz + zx)^2 \ge \frac{9}{4t^2} \Rightarrow xy + yz + zx \ge \frac{3}{2t}.$$

Từ đó

$$\frac{1}{xy + yz + zx} - \frac{1}{x + y + z} \le \frac{2t}{3} - \frac{t^2}{6} = \frac{2}{3} - \frac{1}{6}(t - 2)^2 \le \frac{2}{3}.$$

$$\square$$

**Bài toán 10 (Nghệ An).** *Cho các số dương $$a, b, c$$ thỏa mãn $$ab + bc + ca \le 3abc$$. Tìm giá trị nhỏ nhất của biểu thức*

$$P = \sqrt{a + b} + \sqrt{b + c} + \sqrt{c + a} - \sqrt{\frac{a^2 + b^2}{2(a + b)}} - \sqrt{\frac{b^2 + c^2}{2(b + c)}} - \sqrt{\frac{c^2 + a^2}{2(c + a)}}.$$

*Lời giải.* Trước hết ta có bất đẳng thức phụ $$\sqrt{\frac{a^2 + b^2}{2}} \le a + b - \sqrt{ab}$$, thu được bằng cách viết lại thành $$\sqrt{\frac{a^2 + b^2}{2}} - \frac{a + b}{2} \le \frac{a + b}{2} - \sqrt{ab}$$ rồi nhân lượng liên hợp. Từ đây suy ra

$$\sqrt{\frac{a^2 + b^2}{2(a + b)}} \le \frac{a + b - \sqrt{ab}}{\sqrt{a + b}} = \sqrt{a + b} - \sqrt{\frac{ab}{a + b}}.$$

Do đó

$$P \ge \sqrt{\frac{ab}{a + b}} + \sqrt{\frac{bc}{b + c}} + \sqrt{\frac{ca}{c + a}}.$$

Đặt $$x = \frac{1}{a}, y = \frac{1}{b}, z = \frac{1}{c}$$ thì $$x + y + z \le 3$$ và ta cần tìm giá trị nhỏ nhất của

$$Q = \sqrt{\frac{1}{x + y}} + \sqrt{\frac{1}{y + z}} + \sqrt{\frac{1}{z + x}}.$$

Áp dụng bất đẳng thức Cauchy-Schwarz ta có

$$Q \ge \frac{9}{\sqrt{x + y} + \sqrt{y + z} + \sqrt{z + x}} \ge \frac{9}{\sqrt{3(x + y + y + z + z + x)}} \ge \frac{9}{\sqrt{3 \cdot 6}} = \frac{3}{\sqrt{2}}.$$

Dấu bằng xảy ra khi $$x = y = z = 1$$ tức là khi $$a = b = c = 1$$. Vậy giá trị nhỏ nhất của $$P$$ là $$\frac{3}{\sqrt{2}}$$. $$\square$$

**Bài toán 11 (Bà Rịa – Vũng Tàu).** *Xét các số thực không âm $$a, b, c$$ thỏa mãn điều kiện $$a^2 + b^2 + c^2 = 1$$. Tìm giá trị lớn nhất và giá trị nhỏ nhất của biểu thức*

$$S = \frac{a}{1 + bc} + \frac{b}{1 + ca} + \frac{c}{1 + ab}.$$

*Lời giải.* Ở chiều giá trị lớn nhất, ta chứng minh rằng

$$\frac{a}{1 + bc} \le \frac{a\sqrt{2}}{a + b + c}. \tag{3}$$

Điều này đúng khi $$a = 0$$; với $$a > 0$$ thì tương đương với $$(a + b + c)^2 \le 2(1 + bc)^2$$. Khai triển và dùng giả thiết, điều này tương đương với

$$2ab + 2ac \le a^2 + b^2 + c^2 + 2b^2c^2 + 2bc \Leftrightarrow (a - b - c)^2 + 2b^2c^2 \ge 0.$$

Dấu bằng xảy ra khi $$a = b + c$$ và $$bc = 0$$. Từ đây tìm được giá trị lớn nhất của $$S$$ là $$\sqrt{2}$$, chẳng hạn khi $$a = b = \frac{1}{\sqrt{2}}, c = 0$$.

Ở chiều giá trị nhỏ nhất, chú ý rằng $$a \le 1$$ nên

$$a + abc \le a + \frac{a(b^2 + c^2)}{2} = a + \frac{a(1 - a^2)}{2} = a + \frac{a(1 + a)(1 - a)}{2} \le a + \frac{1 \cdot 2(1 - a)}{2} = 1.$$

Cho nên $$\frac{a}{1 + bc} = \frac{a^2}{a + abc} \ge a^2$$. Cộng các bất đẳng thức tương tự lại ta có $$S \ge a^2 + b^2 + c^2 = 1$$. Dấu bằng xảy ra chẳng hạn khi $$a = 1, b = c = 0$$. $$\square$$

**Bài toán 12 (Quảng Trị).** *Cho $$a, b, c$$ là các số thực tùy ý.*
*(a) Chứng minh rằng $$4(a^2 - ab + b^2) \ge (a + b)^2$$.*
*(b) Chứng minh rằng*

$$4(a^2 + b^2)(b^2 - bc + c^2)(3c^2 + 2ca + 3a^2) \ge (a + b)^2(b + c)^2(c + a)^2.$$

*Lời giải.* Câu (a) cơ bản. Câu (b) tách ra từng nhóm tương tự để đánh giá. $$\square$$

**Bài toán 13 (Thái Bình).** *Cho $$a, b, c$$ là các số thực dương thỏa mãn $$a^2 + b^2 + c^2 = 3abc$$. Tìm giá trị lớn nhất của biểu thức*

$$T = \frac{a}{3a^2 + 2b^2 + c^2} + \frac{b}{3b^2 + 2c^2 + a^2} + \frac{c}{3c^2 + 2a^2 + b^2}.$$

*Lời giải.* Ta dùng AM-GM để đánh giá mẫu số

$$3a^2 + 2b^2 + c^2 \ge 6\sqrt[6]{a^6b^4c^2} = 6a\sqrt[3]{b^2c}.$$

Từ đó

$$\frac{a}{3a^2 + 2b^2 + c^2} \le \frac{1}{6\sqrt[3]{b^2c}}.$$

Cộng bất đẳng thức này và các bất đẳng thức tương tự cho hai số hạng còn lại, ta có

$$T \le \frac{1}{6}\left(\frac{1}{\sqrt[3]{b^2c}} + \frac{1}{\sqrt[3]{c^2a}} + \frac{1}{\sqrt[3]{a^2b}}\right). \tag{4}$$

Tiếp tục dùng AM-GM ta có

$$\frac{2}{b} + \frac{1}{c} \ge \frac{3}{\sqrt[3]{b^2c}}, \quad \frac{2}{c} + \frac{1}{a} \ge \frac{3}{\sqrt[3]{c^2a}}, \quad \frac{2}{a} + \frac{1}{b} \ge \frac{3}{\sqrt[3]{a^2b}}.$$

Suy ra

$$\frac{1}{a} + \frac{1}{b} + \frac{1}{c} \ge \frac{1}{\sqrt[3]{b^2c}} + \frac{1}{\sqrt[3]{c^2a}} + \frac{1}{\sqrt[3]{a^2b}}. \tag{5}$$

Kết hợp (4) và (5), ta được

$$T \le \frac{1}{6}\left(\frac{1}{a} + \frac{1}{b} + \frac{1}{c}\right) = \frac{1}{6} \cdot \frac{ab + bc + ca}{abc} \le \frac{1}{6} \cdot \frac{a^2 + b^2 + c^2}{abc} = \frac{1}{2}.$$

Dấu bằng xảy ra khi $$a = b = c = 1$$. $$\square$$

**Bài toán 14 (Quảng Ninh).** *Cho hai số thực $$x, y$$ thỏa mãn $$0 < x < y \le 8$$ và $$xy \le 4x + 3y$$. Chứng minh*

$$x^2 + y^2 \le 100.$$

*Lời giải.* Nếu $$x < 6$$ thì hiển nhiên $$x^2 + y^2 < 6^2 + 8^2 = 100$$. Xét $$x \ge 6$$.

Từ $$x < y \le 8$$ và $$xy \le 4x + 3y$$, ta có $$(8 - x)(8 - y) \ge 0$$. Suy ra $$xy + 64 \ge 8x + 8y$$, suy ra $$4x + 3y + 64 \ge 8x + 8y$$, từ đó $$4x + 5y \le 64$$.

Vì $$6 \le x < y \le 8$$ nên $$y - x \le 2$$. Suy ra $$(y - x)^2 \le 2(y - x)$$. Từ đây suy ra

$$x^2 + y^2 \le 2xy + 2(y - x) = 8x + 6y + 2(y - x) = 6x + 8y = \frac{3}{2}(4x + 5y) + \frac{y}{2} \le \frac{3}{2} \cdot 64 + \frac{8}{2} = 100.$$

Chứng minh hoàn tất. $$\square$$

**Bài toán 15 (Lào Cai).** *(a) Cho hai số thực dương $$x, y$$ thỏa mãn $$x + y \le \frac{2}{3}$$. Tìm giá trị nhỏ nhất của*

$$A = 53x + 53y + \frac{1}{x^2} + \frac{1}{y^2}.$$

*(b) Cho ba số thực dương $$x, y, z$$ thỏa mãn $$x^2 + y^2 + z^2 \ge 3$$. Chứng minh rằng*

$$x^4 + y^4 + z^4 + x^3 + y^3 + z^3 \ge 3 + x + y + z.$$

*Lời giải.* (a) Dự đoán điểm rơi là $$\left(\frac{1}{3}, \frac{1}{3}\right)$$, dùng AM-GM:

$$27x + 27x + \frac{1}{x^2} \ge 3\sqrt[3]{27^2} = 27.$$

Hay là $$54x + \frac{1}{x^2} \ge 27$$. Tương tự $$54y + \frac{1}{y^2} \ge 27$$. Từ đó

$$A = 54x + \frac{1}{x^2} + 54y + \frac{1}{y^2} - (x + y) \ge 27 + 27 - \frac{2}{3} = \frac{160}{3}.$$

(b) Áp dụng bất đẳng thức AM-GM ta có

$$x^4 + y^4 + z^4 + 3 = (x^4 + 1) + (y^4 + 1) + (z^4 + 1) \ge 2(x^2 + y^2 + z^2) \ge 6.$$

Suy ra $$x^4 + y^4 + z^4 \ge 3$$. Lại áp dụng AM-GM ta có

$$x^3 + y^3 + z^3 + x + y + z \ge 2(x^2 + y^2 + z^2) \ge x^2 + y^2 + z^2 + 3 \ge 2(x + y + z).$$

Suy ra $$x^3 + y^3 + z^3 \ge x + y + z$$. $$\square$$

**Bài toán 16 (Khánh Hòa).** *Cho các số thực $$x_1, x_2, \dots, x_{21}$$ thỏa mãn $$x_1, x_2, \dots, x_{21} \ge -2$$ và $$x_1^3 + x_2^3 + \dots + x_{21}^3 = 12$$. Chứng minh rằng*

$$x_1 + x_2 + \dots + x_{21} \le 18.$$

*Lời giải.* Sử dụng đánh giá $$(x_i + 2)(x_i - 1)^2 \ge 0$$. Suy ra $$x_i^3 - 3x_i + 2 \ge 0$$, hay $$x_i^3 + 2 \ge 3x_i$$. Cho $$i = 1, 2, \dots, 21$$ rồi cộng lại, ta được

$$12 + 42 \ge 3(x_1 + x_2 + \dots + x_{21}) \Rightarrow x_1 + x_2 + \dots + x_{21} \le 18. \quad \square$$

**Bài toán 17 (PTNK, ĐHQG TP HCM).** *Cho dãy $$n$$ số thực $$x_1, x_2, \dots, x_n \; (n \ge 5)$$ thỏa mãn điều kiện $$x_1 \le x_2 \le \dots \le x_n$$ và $$x_1 + x_2 + \dots + x_n = 1$$. Chứng minh rằng*
*(a) Nếu $$x_n \ge \frac{1}{3}$$ thì $$x_1 + x_2 \le x_n$$.*
*(b) Nếu $$x_n \le \frac{2}{3}$$ thì tồn tại số nguyên dương $$k < n$$, sao cho*

$$\frac{1}{3} \le x_1 + x_2 + \dots + x_k \le \frac{2}{3}.$$

*Lời giải.* (a) Giả sử ngược lại $$x_1 + x_2 > x_n \ge \frac{1}{3}$$. Khi đó $$x_2 > 0$$ và vì thế $$x_n > 0$$ với mọi $$n > 2$$. Lúc này

$$x_1 + x_2 + \dots + x_n = (x_1 + x_2) + (x_3 + x_4) + \dots + x_n > \frac{1}{3} + \frac{1}{3} + \frac{1}{3} = 1.$$

Mâu thuẫn. Vậy điều giả sử là sai và ta có $$x_1 + x_2 \le x_n$$.

(b) Xét hai trường hợp. Trường hợp thứ nhất $$x_n \ge \frac{1}{3}$$. Khi đó $$x_1 + x_2 + \dots + x_{n-1} = 1 - x_n$$ nằm trong $$\left[\frac{1}{3}, \frac{2}{3}\right]$$ và ta chọn $$k = n - 1$$.

Trường hợp thứ hai, $$x_n < \frac{1}{3}$$. Khi đó $$x_k < \frac{1}{3}$$ với mọi $$k$$. Vì $$x_1 + x_2 + \dots + x_n = 1$$ nên sẽ tồn tại số nguyên dương $$k$$ nhỏ nhất sao cho

$$x_1 + x_2 + \dots + x_k \ge \frac{1}{3}.$$

Ta chứng minh với số $$k$$ này thì $$x_1 + x_2 + \dots + x_k \le \frac{2}{3}$$. Thật vậy, nếu ngược lại $$x_1 + x_2 + \dots + x_k > \frac{2}{3}$$, thì

$$x_1 + x_2 + \dots + x_{k-1} = (x_1 + x_2 + \dots + x_k) - x_k > \frac{2}{3} - \frac{1}{3} = \frac{1}{3},$$

mâu thuẫn với cách chọn $$k$$. $$\square$$

*Lưu ý:* Ở câu (a) nếu đánh giá $$x_1 + x_2 + x_3 + x_4 \ge 2(x_1 + x_2)$$ là sai lầm vì $$x_i$$ có thể âm.

**Bài toán 18 (Lâm Đồng).** *Cho $$a, b, c$$ là các số dương và $$a + b + c = 6$$. Tìm giá trị nhỏ nhất của biểu thức*

$$P = \frac{a^3}{a^2 + 4ab + b^2} + \frac{b^3}{b^2 + 4bc + c^2} + \frac{c^3}{c^2 + 4ca + a^2}.$$

*Lời giải.* Sử dụng đánh giá trung gian tương tự Bài 21. $$\square$$

**Bài toán 19 (Hà Nam).** *Cho ba số thực dương $$x, y, z$$ thỏa mãn $$x + y + z \le 1$$. Chứng minh*

$$\left(\frac{1}{x^2} - 1\right)\left(\frac{1}{y^2} - 1\right)\left(\frac{1}{z^2} - 1\right) \ge 512.$$

*Lời giải.* Sử dụng điều kiện $$x + y + z \le 1$$ ta có

$$\frac{1}{x^2} - 1 \ge \frac{(x + y + z)^2}{x^2} - 1 = \frac{(2x + y + z)(y + z)}{x^2}.$$

Từ đó chỉ cần chứng minh

$$(2x + y + z)(y + z)(2y + z + x)(z + x)(2z + x + y)(x + y) \ge 512x^2y^2z^2,$$

đúng theo AM-GM. (Bất đẳng thức này cũng liên hệ với bài toán IMO 2001: $$\sum \frac{a}{\sqrt{a^2 + 8bc}} \ge 1$$). $$\square$$

**Bài toán 20 (Đắk Lắk).** *Cho các số thực dương $$a, b, c$$ thỏa mãn $$a + b + c \le 2$$. Tìm giá trị nhỏ nhất của biểu thức*

$$P = \frac{b(a^2 + 1)^2}{a^2(b^2 + 1)} + \frac{c(b^2 + 1)^2}{b^2(c^2 + 1)} + \frac{a(c^2 + 1)^2}{c^2(a^2 + 1)}.$$

*Lời giải.* Đặt $$x = \frac{a^2 + 1}{a}, y = \frac{b^2 + 1}{b}, z = \frac{c^2 + 1}{c}$$, thì

$$P = \frac{x^2}{y} + \frac{y^2}{z} + \frac{z^2}{x}.$$

Áp dụng bất đẳng thức Cauchy-Schwarz ta có

$$P = \frac{x^2}{y} + \frac{y^2}{z} + \frac{z^2}{x} \ge x + y + z = a + b + c + \frac{1}{a} + \frac{1}{b} + \frac{1}{c} \ge a + b + c + \frac{9}{a + b + c}$$

$$= \left(a + b + c + \frac{4}{a + b + c}\right) + \frac{5}{a + b + c} \ge 4 + \frac{5}{2} = \frac{13}{2}.$$

Dấu bằng xảy ra khi $$a = b = c = \frac{2}{3}$$. Vậy giá trị nhỏ nhất của $$P$$ là $$\frac{13}{2}$$. $$\square$$

**Bài toán 21 (Bình Phước).** *Cho $$a, b, c$$ là các số dương.*
*(a) Chứng minh rằng $$\frac{a^3}{a^2 + b^2} \ge a - \frac{b}{2}$$.*
*(b) Chứng minh rằng*

$$\frac{a^3}{a^2 + ab + b^2} + \frac{b^3}{b^2 + bc + c^2} + \frac{c^3}{c^2 + ca + a^2} \ge \frac{a + b + c}{3}.$$

*Lời giải.* (a) Biến đổi tương đương:

$$\frac{a^3}{a^2 + b^2} \ge a - \frac{b}{2} \Leftrightarrow 2a^3 \ge 2a^3 + 2ab^2 - ba^2 - b^3 \Leftrightarrow b(a - b)^2 \ge 0.$$

(b) Do $$a^2 + ab + b^2 \le \frac{3}{2}(a^2 + b^2)$$, nên

$$\frac{a^3}{a^2 + ab + b^2} \ge \frac{2}{3}\left(a - \frac{b}{2}\right) = \frac{2a}{3} - \frac{b}{3}.$$

Cộng bất đẳng thức này và các bất đẳng thức tương tự cho hai số hạng còn lại, ta suy ra bất đẳng thức cần chứng minh. $$\square$$

**Bài toán 22 (Quảng Ngãi).** *Cho các số thực $$a, b, c$$ đôi một khác nhau và thỏa mãn điều kiện $$(c + a)(c + b) = 4$$. Chứng minh rằng*

$$\frac{1}{(a - b)^2} + \frac{1}{(c + a)^2} + \frac{1}{(c + b)^2} \ge 1.$$

*Lời giải.* Đặt $$x = c + a, y = c + b$$ thì $$xy = 4$$ và $$(a - b)^2 = (x - y)^2$$, với $$x \neq y$$. Ta quy về chứng minh

$$\frac{1}{(x - y)^2} + \frac{1}{x^2} + \frac{1}{y^2} \ge 1. \tag{6}$$

Không mất tính tổng quát có thể giả sử $$x, y > 0$$. Thuần nhất hóa theo $$xy = 4$$, ta cần chứng minh

$$\frac{xy}{(x - y)^2} + \frac{xy}{x^2} + \frac{xy}{y^2} \ge 4. \tag{7}$$

Đặt $$t = \frac{x}{y} \neq 1$$, bất đẳng thức tương đương với

$$\frac{t}{(t - 1)^2} + t + \frac{1}{t} \ge 4 \Leftrightarrow t^4 - 6t^3 + 11t^2 - 6t + 1 \ge 0 \Leftrightarrow t^2 - 6t + 11 - \frac{6}{t} + \frac{1}{t^2} \ge 0. \tag{8}$$

Đặt $$u = t + \frac{1}{t}$$, thì (8) tương đương với $$u^2 - 2 - 6u + 11 \ge 0 \Leftrightarrow (u - 3)^2 \ge 0$$. Vậy ta có điều phải chứng minh. $$\square$$

**Bài toán 23 (Đắk Nông).** *Cho hai số thực $$a, b$$ thỏa mãn $$a, b \in [2021, 2022]$$. Tìm giá trị lớn nhất của biểu thức*

$$A = (a + b)\left(\frac{2021}{a} + \frac{2021}{b}\right).$$

*Lời giải.* Ta có

$$(a + b)\left(\frac{1}{a} + \frac{1}{b}\right) = 2 + \frac{a^2 + b^2}{ab}.$$

Ta có $$(2022a - 2021b)(2022b - 2021a) \ge 0$$ nên suy ra

$$2021 \cdot 2022(a^2 + b^2) \le (2021^2 + 2022^2)ab \Rightarrow \frac{a^2 + b^2}{ab} \le \frac{2021^2 + 2022^2}{2021 \cdot 2022}.$$

Từ đó tìm được giá trị lớn nhất cần tìm là

$$4042 + \frac{2021(2021^2 + 2022^2)}{2021 \cdot 2022} = 6064 + \frac{2021^2}{2022}. \quad \square$$

**Bài toán 24 (Hòa Bình).** *Cho các số thực dương $$x, y, z$$ thỏa mãn $$x + y + z = 4$$. Chứng minh*

$$\frac{1}{xy} + \frac{1}{xz} \ge 1.$$

*Lời giải.* Áp dụng AM-GM hai lần:

$$\frac{1}{xy} + \frac{1}{xz} \ge \frac{4}{xy + xz} = \frac{4}{x(y + z)} \ge \frac{4}{\left(\frac{x + y + z}{2}\right)^2} = 1. \quad \square$$

**Bài toán 25 (Vĩnh Long).** *Cho số thực $$x$$ thỏa mãn $$1 \le x \le 2$$. Tìm giá trị lớn nhất và giá trị nhỏ nhất của biểu thức*

$$T = \frac{3 + x}{x} + \frac{6 - x}{3 - x}.$$

*Lời giải.* Ta có

$$T = 1 + \frac{3}{x} + 1 + \frac{3}{3 - x} = 2 + \frac{9}{x(3 - x)}.$$

Ta có $$x(3 - x) = \frac{9}{4} - \left(x - \frac{3}{2}\right)^2 \le \frac{9}{4}$$ (dấu bằng khi $$x = \frac{3}{2}$$). Mặt khác, do $$1 \le x \le 2$$ nên $$-\frac{1}{2} \le x - \frac{3}{2} \le \frac{1}{2}$$, suy ra $$\left(x - \frac{3}{2}\right)^2 \le \frac{1}{4}$$, do đó $$x(3 - x) \ge \frac{9}{4} - \frac{1}{4} = 2$$ (dấu bằng khi $$x = 1$$ hoặc $$x = 2$$).

Từ đó giá trị lớn nhất của $$T$$ bằng $$2 + \frac{9}{2} = \frac{13}{2}$$ đạt được khi $$x = 1$$ hoặc $$x = 2$$. Giá trị nhỏ nhất của $$T$$ bằng $$2 + 4 = 6$$, đạt được khi $$x = \frac{3}{2}$$. $$\square$$

**Bài toán 26 (Kiên Giang).** *Cho $$x, y, z$$ là các số thực lớn hơn $$2021$$ và thỏa mãn*

$$\frac{1}{x} + \frac{1}{y} + \frac{1}{z} = \frac{2}{2021}.$$

*Chứng minh rằng*

$$\sqrt{x + y + z} \ge \sqrt{x - 2021} + \sqrt{y - 2021} + \sqrt{z - 2021}.$$

*Lời giải.* Đặt $$a = \frac{x}{2021}, b = \frac{y}{2021}, c = \frac{z}{2021}$$ thì $$a, b, c > 1$$ và $$\frac{1}{a} + \frac{1}{b} + \frac{1}{c} = 2$$. Ta chứng minh

$$\sqrt{a + b + c} \ge \sqrt{a - 1} + \sqrt{b - 1} + \sqrt{c - 1}.$$

Dùng Cauchy-Schwarz cho các số $$\frac{a - 1}{a}, \frac{b - 1}{b}, \frac{c - 1}{c}$$ và $$a, b, c$$ với chú ý $$\frac{a - 1}{a} + \frac{b - 1}{b} + \frac{c - 1}{c} = 1$$. $$\square$$

**Bài toán 27 (Bình Định).** *Cho các số thực $$x, y$$. Tìm giá trị lớn nhất và giá trị nhỏ nhất của biểu thức*

$$T = \frac{x - y}{x^4 + y^4 + 6}.$$

*Lời giải.* Gợi ý: $$(x - y)^2 \le 2(x^2 + y^2)$$ và $$x^4 + y^4 \ge \frac{(x^2 + y^2)^2}{2}$$. $$\square$$

**Bài toán 28 (Bình Định).** *Cho $$x, y, z$$ là ba số dương thỏa $$x + y + z = 1$$. Chứng minh rằng*

$$P = \frac{1 - x^2}{x + yz} + \frac{1 - y^2}{y + zx} + \frac{1 - z^2}{z + xy} \ge 6.$$

*Lời giải.* Sử dụng thuần nhất hóa:

$$1 - x^2 = (x + y + z)^2 - x^2 = (2x + y + z)(y + z), \quad x + yz = x(x + y + z) + yz = (x + y)(x + z).$$

Đặt $$a = y + z, b = z + x, c = x + y$$, thì

$$VT = \frac{(b + c)a}{bc} + \frac{(c + a)b}{ca} + \frac{(a + b)c}{ab} = \frac{b}{a} + \frac{a}{b} + \frac{c}{a} + \frac{a}{c} + \frac{b}{c} + \frac{c}{b} \ge 6. \quad \square$$

**Bài toán 29 (Cà Mau).** *Cho $$a, b$$ là hai số thực dương sao cho $$\sqrt{a} + \sqrt{b} = 1$$. Chứng minh*

$$\sqrt{3a + b} + \sqrt{3b + a} \le 2\sqrt{3a + b} \cdot \sqrt{3b + a}.$$

*Lời giải.* Áp dụng bất đẳng thức Cauchy-Schwarz cho hai căn thức vế trái, ta có

$$\sqrt{3a + b} + \sqrt{3b + a} \le \sqrt{2(3a + b + 3b + a)} = \sqrt{8a + 8b}.$$

Ta chứng minh $$\sqrt{8a + 8b} \le 2\sqrt{(3a + b)(3b + a)}$$, tương đương với $$2(a + b) \le (3a + b)(3b + a)$$, hoặc

$$3(a + b)^2 + 4ab - 2(a + b) \ge 0. \tag{9}$$

Đặt $$ab = t^2$$. Theo giả thiết $$\sqrt{a} + \sqrt{b} = 1$$, suy ra $$a + b + 2t = 1$$, tức là $$a + b = 1 - 2t$$. Thay vào (9), ta cần chứng minh

$$3(1 - 2t)^2 + 4t^2 - 2(1 - 2t) \ge 0 \Leftrightarrow 16t^2 - 8t + 1 \ge 0 \Leftrightarrow (4t - 1)^2 \ge 0.$$

Dấu bằng xảy ra khi và chỉ khi $$t = \frac{1}{4}$$, từ đây tính được $$a = b = \frac{1}{4}$$. $$\square$$

**Bài toán 30 (Bình Định).** *Cho $$a, b$$ là các số dương thỏa mãn $$a + 2b \ge 3$$. Tìm giá trị nhỏ nhất của biểu thức*

$$P = \frac{3a^2 + a^2b + \frac{9ab^2}{2} + (8 + a)b^3}{ab}.$$

*Lời giải.* Gợi ý điểm rơi là $$a = \frac{3}{2}, b = \frac{3}{4}$$. $$\square$$

**Bài toán 31 (Thanh Hóa).** *Cho ba số thực dương $$x, y, z$$ thỏa mãn $$x + y + z = 1$$. Tìm giá trị nhỏ nhất của biểu thức*

$$P = 15\sqrt{3(x^4 + y^4 + z^4)} + \frac{xy + yz + zx}{x^2y + y^2z + z^2x}.$$

*Lời giải.* Gợi ý: $$\sqrt{3(x^4 + y^4 + z^4)} \ge x^2 + y^2 + z^2$$ và $$3(x^2y + y^2z + z^2x) \le (x^2 + y^2 + z^2)(x + y + z)$$. $$\square$$

**Bài toán 32 (Hải Phòng).** *Cho các số thực dương $$x, y, z$$. Chứng minh rằng*

$$\frac{x\sqrt{xy}}{\sqrt{2x + y}} + \frac{y\sqrt{yz}}{\sqrt{2y + z}} + \frac{z\sqrt{zx}}{\sqrt{2z + x}} \ge \sqrt{3xyz}.$$

*Lời giải.* Chia hai vế cho $$\sqrt{3xyz}$$ ta đưa về chứng minh

$$\frac{x}{\sqrt{3z(2x + y)}} + \frac{y}{\sqrt{3x(2y + z)}} + \frac{z}{\sqrt{3y(2z + x)}} \ge 1.$$

Áp dụng AM-GM cho mẫu thức: $$\sqrt{3z(2x + y)} \le \frac{3z + 2x + y}{2}$$, tương tự cho hai số hạng còn lại, suy ra

$$VT \ge \frac{2x}{3z + 2x + y} + \frac{2y}{3x + 2y + z} + \frac{2z}{3y + 2z + x}.$$

Áp dụng bất đẳng thức Cauchy-Schwarz:

$$\sum \frac{2x}{3z + 2x + y} \ge \frac{(2x + 2y + 2z)^2}{2x(3z + 2x + y) + 2y(3x + 2y + z) + 2z(3y + 2z + x)} = 1. \quad \square$$

**Bài toán 33 (Yên Bái).** *Cho $$a, b, c$$ là các số thực dương thỏa mãn $$18abc = a + 2b + 3c$$. Chứng minh*

$$(1 + a^2)(1 + 4b^2)(1 + 9c^2) \ge 8.$$

*Lời giải.* Đặt $$x = a, y = 2b, z = 3c$$ thì $$3xyz = x + y + z$$ và ta cần chứng minh $$(1 + x^2)(1 + y^2)(1 + z^2) \ge 8$$. Áp dụng AM-GM ta có $$3xyz = x + y + z \ge 3\sqrt[3]{xyz}$$, suy ra $$xyz \ge 1$$. Lại áp dụng AM-GM thì

$$(1 + x^2)(1 + y^2)(1 + z^2) \ge 2x \cdot 2y \cdot 2z = 8xyz \ge 8. \quad \square$$

**Bài toán 34 (Ninh Bình).** *Cho $$x, y, z$$ là các số thực dương thỏa mãn $$\frac{1}{x + y} + \frac{1}{y + z} + \frac{1}{z + x} = 12$$. Tìm giá trị lớn nhất của biểu thức*

$$P = \frac{1}{2x + 3y + 3z} + \frac{1}{3x + 2y + 3z} + \frac{1}{3x + 3y + 2z}.$$

*Lời giải.* Sử dụng bất đẳng thức

$$\frac{1}{a} + \frac{1}{b} + \frac{1}{c} + \frac{1}{d} \ge \frac{16}{a + b + c + d}$$

cho các biểu thức ở vế trái. $$\square$$

**Bài toán 35 (Phú Thọ).** *Cho ba số dương $$x, y, z$$. Tìm giá trị nhỏ nhất của biểu thức*

$$P = \frac{xz}{y^2 + yz} + \frac{y^2}{xz + yz} + \frac{\sqrt{x} + \sqrt{z}}{2\sqrt{x}}.$$

*Lời giải.* Đặt $$a = \frac{x}{y}, b = \frac{y}{z}$$ thì $$\frac{x}{z} = ab$$ và

$$\begin{aligned}
P &= \frac{a}{b + 1} + \frac{b}{a + 1} + \frac{1}{2\sqrt{ab}} + \frac{1}{2} \\
&= 1 + \frac{a}{b + 1} + 1 + \frac{b}{a + 1} + \frac{1}{2\sqrt{ab}} - \frac{3}{2} \\
&= (a + b + 1)\left(\frac{1}{b + 1} + \frac{1}{a + 1}\right) + \frac{1}{2\sqrt{ab}} - \frac{3}{2} \ge \frac{4(a + b + 1)}{a + b + 2} + \frac{1}{a + b} - \frac{3}{2}.
\end{aligned}$$

Đặt $$t = a + b$$ thì

$$P - 2 \ge \frac{4(t + 1)}{t + 2} + \frac{1}{t} - \frac{7}{2} = \frac{8t(t + 1) + 2(t + 2) - 7t(t + 2)}{2t(t + 2)} = \frac{t^2 - 4t + 4}{2t(t + 2)} = \frac{(t - 2)^2}{2t(t + 2)} \ge 0.$$

Suy ra $$P \ge 2$$. Dấu bằng xảy ra khi $$t = 2$$, tức $$a = b = 1$$, hay $$x = y = z$$. $$\square$$

**Bài toán 36 (Bình Thuận).** *Cho $$x, y, z$$ là các số thực dương thỏa mãn điều kiện $$x + y + z = 3$$. Chứng minh rằng*

$$\frac{2xz}{x^2 + 2yz + 3} + \frac{2yx}{y^2 + 2zx + 3} + \frac{2zy}{z^2 + 2xy + 3} \le 1.$$

*Lời giải.* Thay $$3$$ bằng $$\frac{(x + y + z)^2}{3}$$ để chứng minh $$x^2 + 2yz + 3 \ge 2(xy + yz + zx)$$... (từ đó quy về mẫu chung). $$\square$$
