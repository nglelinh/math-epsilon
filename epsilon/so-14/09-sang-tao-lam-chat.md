---
layout: epsilon_article
issue_slug: "so-14"
slug: "09-sang-tao-lam-chat"
section: "Toán học & Olympic"
title: "Sáng tạo - Làm chặt"
author: "Ngô Văn Thái"
pages: "79–92"
year: 2018
lang: vi
permalink: /epsilon/so-14/sang-tao-lam-chat/
---

*Ngô Văn Thái, Thái Bình*

Một tính chất quan trọng của bất đẳng thức toán học mà học sinh được biết ngay từ khi còn đang học tiểu học, đó là tính chất bắc cầu: *"Nếu $$A \ge B$$, $$B \ge C$$ thì $$A \ge C$$."*

Tính chất này được sử dụng làm phép suy luận logic ở hầu khắp mọi bài toán chứng minh bất đẳng thức. Thế nhưng khi đứng trước một bài toán chứng minh bất đẳng thức $$A \ge C$$, không phải bài toán nào người ra đề cũng để người giải nhìn ra ngay $$A \ge B$$, $$B \ge C$$. Nếu bài toán đề ra mà người giải nhìn thấy ngay $$A \ge B$$, $$B \ge C$$ thì bài toán đó quá tầm thường. Còn với những bài toán bất đẳng thức hay và khó, người giải phải sử dụng các kiến thức cơ bản phù hợp, cách giải phải tường minh, linh hoạt ngắn gọn để được $$A \ge B$$ và $$B \ge C$$, thì người giải đã làm tốt được hai việc. Việc thứ nhất là đã hoàn thành chứng minh bài toán đề ra, việc thứ hai là đã sáng tạo ra được một bài toán bất đẳng thức chặt hơn, khó hơn (có thể hay hơn) bài toán đã cho.

Để thấy được vẻ đẹp muôn màu của sự sáng tạo bất đẳng thức toán học, tôi xin giới thiệu bài viết: *"Sáng tạo bất đẳng thức bằng cách làm chặt một số bất đẳng thức nổi tiếng"* dựa vào ý tưởng từ *"Tính chất bắc cầu của bất đẳng thức"*. Nội dung bài viết gồm năm phần sau đây:

- Làm chặt bất đẳng thức AM–GM.
- Làm chặt bất đẳng thức Cauchy–Schwarz.
- Làm chặt bài toán bất đẳng thức đăng trên báo Toán học và Tuổi trẻ.
- Làm chặt một bài toán bất đẳng thức thi Toán học Quốc tế.
- Giới thiệu những bài toán mới được làm chặt từ những bài toán đã biết.

## 1. Làm chặt bất đẳng thức AM–GM

Bất đẳng thức AM–GM là một bất đẳng thức cơ bản kinh điển quan trọng nhất của toán học sơ cấp, vì nó đã có khá nhiều cách chứng minh được đưa ra, hàng chục mở rộng, hàng chục kết quả chặt hơn đăng trên các diễn đàn toán học. Phần này tôi xin giới thiệu một kết quả chặt hơn bất đẳng thức AM–GM khác được suy ra từ chính cách chứng minh mới bất đẳng thức AM–GM.

**Bất đẳng thức AM–GM.** Với mọi số thực không âm $$a_1, a_2, \dots, a_n$$ ($$n \ge 2$$) ta có
$$a_1 + a_2 + \dots + a_n \ge n \sqrt[n]{a_1 a_2 \dots a_n}. \qquad (1)$$

*Lời giải.* Nếu $$a_1 a_2 \dots a_n = 0$$ thì $$(1)$$ đúng. Xét $$a_1 a_2 \dots a_n > 0$$; dễ thấy với mọi $$X \ge 0$$ thì $$(1 - X)$$ và $$\left[(n - 1) + X + X^2 + \dots + X^{n-1}\right]$$? Không, cụ thể là $$(1 - X)$$ và $$(n - 1) - (X + X^2 + \dots + X^{n-1})$$ cùng dấu? Chú ý rằng $$n(1 - X) - (1 - X^n) = (1 - X)\left[(n - 1) - X - X^2 - \dots - X^{n-1}\right] \ge 0$$. Thật vậy, đặt $$X = \sqrt[n]{\frac{a_n}{\sqrt[n-1]{a_1 a_2 \dots a_{n-1}}}}$$, ta có
$$(n - 1) + X^n \ge nX.$$
Thay $$X = \sqrt[n]{\frac{a_n}{\sqrt[n-1]{a_1 a_2 \dots a_{n-1}}}}$$ thì
$$(n - 1) + \frac{a_n}{\sqrt[n-1]{a_1 a_2 \dots a_{n-1}}} \ge n \sqrt[n]{\frac{a_n}{\sqrt[n-1]{a_1 a_2 \dots a_{n-1}}}},$$
tương đương
$$(n - 1)\sqrt[n-1]{a_1 a_2 \dots a_{n-1}} + a_n \ge n \sqrt[n]{a_1 a_2 \dots a_n}. \qquad (2)$$
Do đó
$$\begin{aligned}
(n - 2)\sqrt[n-2]{a_1 a_2 \dots a_{n-2}} + a_{n-1} &\ge (n - 1)\sqrt[n-1]{a_1 a_2 \dots a_{n-1}}, \\
&\vdots \\
2\sqrt{a_1 a_2} + a_3 &\ge 3\sqrt[3]{a_1 a_2 a_3}, \\
a_1 + a_2 &\ge 2\sqrt{a_1 a_2}.
\end{aligned}$$
Cộng vế với vế của $$n - 1$$ bất đẳng thức ở trên và rút gọn sẽ được
$$a_1 + a_2 + \dots + a_n \ge n \sqrt[n]{a_1 a_2 \dots a_n}.$$
Đẳng thức xảy ra khi và chỉ khi $$a_1 = a_2 = \dots = a_n$$. Ta có điều phải chứng minh.

Như vậy từ bất đẳng thức $$(2)$$ chúng ta đã có thêm một cách chứng minh mới bất đẳng thức AM–GM khá gọn, ngoài ra khi sử dụng bất đẳng thức $$(2)$$ lại dễ dàng rút ra được kết quả chặt hơn bất đẳng thức AM–GM sau đây.

Với các số tự nhiên $$n \ge k \ge p \ge 2$$ và $$n$$ số thực không âm, khi đó
$$a_1 + a_2 + \dots + a_n \ge p\sqrt[p]{a_1 a_2 \dots a_p} + a_{p+1} + \dots + a_n \ge k\sqrt[k]{a_1 a_2 \dots a_k} + a_{k+1} + \dots + a_n \ge n\sqrt[n]{a_1 a_2 \dots a_n}.$$

## 2. Làm chặt bất đẳng thức Cauchy–Schwarz

Trong toán học bất đẳng thức AM–GM và Cauchy–Schwarz được dùng làm định lý cơ bản của lý thuyết bất đẳng thức. Với tư cách là hai hòn đá tảng để nhiều kết luận quan trọng khác của toán học dựa vào, cặp bất đẳng thức AM–GM, Cauchy–Schwarz được sử dụng khá phổ biến ở phần lớn các bài toán chứng minh bất đẳng thức. Ngoài ra một số hệ quả của cặp bất đẳng thức này có thể vận dụng để giải hàng loạt các bài toán thú vị về cực đại và cực tiểu.

**Bất đẳng thức Cauchy–Schwarz.** Cho các số thực $$a_1, a_2, \dots, a_n$$ và $$b_1, b_2, \dots, b_n$$ ($$n \ge 2$$) khi đó
$$(a_1^2 + a_2^2 + \dots + a_n^2)(b_1^2 + b_2^2 + \dots + b_n^2) \ge (a_1 b_1 + a_2 b_2 + \dots + a_n b_n)^2. \qquad (3)$$

*Lời giải.* Hiện nay bất đẳng thức Cauchy–Schwarz cũng có khá nhiều cách chứng minh khác nhau, tất cả các cách chứng minh đó đều ngắn gọn đặc sắc, xin giới thiệu một cách chứng minh trong số những cách chứng minh đã có như sau.

Nếu $$a_1^2 + a_2^2 + \dots + a_n^2 = 0$$ tức $$a_1 = a_2 = \dots = a_n = 0$$ thì $$(3)$$ đúng.

Nếu $$a_1^2 + a_2^2 + \dots + a_n^2 > 0$$; xét
$$f(x) = \left(\sum_{i=1}^n a_i^2\right) x^2 + 2\left(\sum_{i=1}^n a_i b_i\right) x + \sum_{i=1}^n b_i^2 = \sum_{i=1}^n (a_i x + b_i)^2 \ge 0,\qquad \forall x \in \mathbb{R}.$$
Do đó biệt thức
$$\Delta' = \left(\sum_{i=1}^n a_i b_i\right)^2 - \left(\sum_{i=1}^n a_i^2\right)\left(\sum_{i=1}^n b_i^2\right) \le 0.$$
Cho nên
$$(a_1^2 + a_2^2 + \dots + a_n^2)(b_1^2 + b_2^2 + \dots + b_n^2) \ge (a_1 b_1 + a_2 b_2 + \dots + a_n b_n)^2.$$
Đẳng thức xảy ra khi và chỉ khi $$\frac{a_1}{b_1} = \frac{a_2}{b_2} = \dots = \frac{a_n}{b_n}$$[^1]. Bất đẳng thức Cauchy–Schwarz được chứng minh.

Từ bất đẳng thức Cauchy–Schwarz suy ra hai hệ quả để sử dụng trong bài viết này:

**Hệ quả 1.** Với các số thực $$a_i, b_i$$, $$i = \overline{1, n}$$ thì
$$(a_i^2 + a_{i+1}^2)(b_i^2 + b_{i+1}^2) \ge (a_i b_i + a_{i+1} b_{i+1})^2. \qquad (4)$$

**Hệ quả 2.** Với hai dãy hữu hạn số thực $$a_1, a_2, \dots, a_n$$ và $$b_1, b_2, \dots, b_n$$ ($$n \ge 2$$) khi đó
$$\left(\sum_{i=1}^n \sqrt{a_i^2 + b_i^2}\right)^2 \ge \left(\sum_{i=1}^n a_i\right)^2 + \left(\sum_{i=1}^n b_i\right)^2. \qquad (5)$$

*Lời giải.* Xét biểu thức
$$\left(\sum_{i=1}^n \sqrt{a_i^2 + b_i^2}\right)^2 - \left(\sum_{i=1}^n a_i\right)^2 = \left(\sum_{i=1}^n \sqrt{a_i^2 + b_i^2} + \sum_{i=1}^n a_i\right)\left(\sum_{i=1}^n \sqrt{a_i^2 + b_i^2} - \sum_{i=1}^n a_i\right) = \left[\sum_{i=1}^n \left(\sqrt{a_i^2 + b_i^2} + a_i\right)\right]\left[\sum_{i=1}^n \left(\sqrt{a_i^2 + b_i^2} - a_i\right)\right].$$
Theo bất đẳng thức Cauchy–Schwarz thì
$$\left[\sum_{i=1}^n \left(\sqrt{a_i^2 + b_i^2} + a_i\right)\right]\left[\sum_{i=1}^n \left(\sqrt{a_i^2 + b_i^2} - a_i\right)\right] \ge \left[\sum_{i=1}^n \sqrt{\left(\sqrt{a_i^2 + b_i^2} + a_i\right)\left(\sqrt{a_i^2 + b_i^2} - a_i\right)}\right]^2 = \left(\sum_{i=1}^n \sqrt{b_i^2}\right)^2 = \left(\sum_{i=1}^n \lvert b_i\rvert\right)^2 \ge \left\lvert \sum_{i=1}^n b_i\right\rvert^2 = \left(\sum_{i=1}^n b_i\right)^2.$$
Suy ra
$$\left(\sum_{i=1}^n \sqrt{a_i^2 + b_i^2}\right)^2 \ge \left(\sum_{i=1}^n a_i\right)^2 + \left(\sum_{i=1}^n b_i\right)^2.$$
Vậy ta có điều phải chứng minh. Đẳng thức xảy ra khi và chỉ khi $$\frac{a_1}{b_1} = \frac{a_2}{b_2} = \dots = \frac{a_n}{b_n}$$.

Bây giờ ta sử dụng 2 hệ quả trên để làm chặt bất đẳng thức Cauchy–Schwarz.

**Dạng 1.** Với hai dãy hữu hạn số thực $$a_1, a_2, \dots, a_n$$ và $$b_1, b_2, \dots, b_n$$ ($$n \ge 2$$) khi đó
$$\left(\sum_{i=1}^n a_i^2\right)\left(\sum_{i=1}^n b_i^2\right) \ge \left(\sum_{i=1}^n a_i b_i\right)^2 + \frac{1}{4}\left(\sum_{i=1}^n \lvert a_i b_{i+1} - a_{i+1} b_i\rvert\right)^2, \qquad (6)$$
ở đây quy ước $$a_{n+1} = a_1$$, $$b_{n+1} = b_1$$.

*Lời giải.* Theo $$(4)$$ và với $$\alpha_i \ge 0$$, $$i = \overline{1, n}$$, thì
$$(a_i^2 + a_{i+1}^2)(b_i^2 + b_{i+1}^2) \ge (a_i b_i + a_{i+1} b_{i+1})^2,$$
suy ra
$$(a_i^2 + a_{i+1}^2)(b_i^2 + b_{i+1}^2) = (a_i b_i + a_{i+1} b_{i+1})^2 + \alpha_i^2,$$
tương đương với
$$\alpha_i = \lvert a_i b_{i+1} - a_{i+1} b_i\rvert.$$
Theo bất đẳng thức Cauchy–Schwarz thì
$$4\left(\sum_{i=1}^n a_i^2\right)\left(\sum_{i=1}^n b_i^2\right) = \left[\sum_{i=1}^n (a_i^2 + a_{i+1}^2)\right]\left[\sum_{i=1}^n (b_i^2 + b_{i+1}^2)\right] \ge \left[\sum_{i=1}^n \sqrt{(a_i^2 + a_{i+1}^2)(b_i^2 + b_{i+1}^2)}\right]^2.$$
Do đó
$$4\left(\sum_{i=1}^n a_i^2\right)\left(\sum_{i=1}^n b_i^2\right) \ge \left[\sum_{i=1}^n \sqrt{(a_i^2 + a_{i+1}^2)(b_i^2 + b_{i+1}^2)}\right]^2 = \left[\sum_{i=1}^n \sqrt{(a_i b_i + a_{i+1} b_{i+1})^2 + \alpha_i^2}\right]^2.$$
Mặt khác theo $$(5)$$ ta có
$$\left[\sum_{i=1}^n \sqrt{(a_i b_i + a_{i+1} b_{i+1})^2 + \alpha_i^2}\right]^2 \ge \left[\sum_{i=1}^n (a_i b_i + a_{i+1} b_{i+1})\right]^2 + \left(\sum_{i=1}^n \alpha_i\right)^2.$$
Cho nên
$$4\left(\sum_{i=1}^n a_i^2\right)\left(\sum_{i=1}^n b_i^2\right) \ge \left[\sum_{i=1}^n (a_i b_i + a_{i+1} b_{i+1})\right]^2 + \left(\sum_{i=1}^n \alpha_i\right)^2,$$
hay
$$4\left(\sum_{i=1}^n a_i^2\right)\left(\sum_{i=1}^n b_i^2\right) \ge 4\left(\sum_{i=1}^n a_i b_i\right)^2 + \left(\sum_{i=1}^n \lvert a_i b_{i+1} - a_{i+1} b_i\rvert\right)^2,$$
suy ra
$$\left(\sum_{i=1}^n a_i^2\right)\left(\sum_{i=1}^n b_i^2\right) \ge \left(\sum_{i=1}^n a_i b_i\right)^2 + \frac{1}{4}\left(\sum_{i=1}^n \lvert a_i b_{i+1} - a_{i+1} b_i\rvert\right)^2.$$
Đẳng thức xảy ra khi và chỉ khi $$\frac{a_1}{b_1} = \frac{a_2}{b_2} = \dots = \frac{a_n}{b_n}$$.

Từ $$(6)$$ lại có hệ quả đẹp sau:

Với các số thực dương $$a_1, a_2, \dots, a_n$$ ($$n \ge 2$$) thì
$$\left(\sum_{i=1}^n a_i\right)\left(\sum_{i=1}^n \frac{1}{a_i}\right) \ge n^2 + \frac{1}{4}\left(\sum_{i=1}^n \left\lvert \sqrt{\frac{a_i}{a_{i+1}}} - \sqrt{\frac{a_{i+1}}{a_i}}\right\rvert\right)^2,$$
với quy ước $$a_{n+1} = a_1$$.

**Dạng 2.** Với hai dãy hữu hạn số thực $$a_1, a_2, \dots, a_n$$ và $$b_1, b_2, \dots, b_n$$ ($$n \ge 2$$) khi đó
$$\left(\sum_{i=1}^n a_i^2\right)\left(\sum_{i=1}^n b_i^2\right) \ge \left[\sum_{i=1}^n (a_i^2 + b_i^2)\right]\left(\sum_{i=1}^n \frac{a_i^2 b_i^2}{a_i^2 + b_i^2}\right) \ge \left(\sum_{i=1}^n a_i b_i\right)^2.$$

*Lời giải.* Ta chứng minh vế trái
$$\left(\sum_{i=1}^n a_i^2\right)\left(\sum_{i=1}^n b_i^2\right) \ge \left[\sum_{i=1}^n (a_i^2 + b_i^2)\right]\left(\sum_{i=1}^n \frac{a_i^2 b_i^2}{a_i^2 + b_i^2}\right).$$
Bất đẳng thức này tương đương với mỗi bất đẳng thức bên dưới:
$$\sum_{i=1}^n \frac{a_i^2 b_i^2}{a_i^2 + b_i^2} \le \frac{\left(\sum_{i=1}^n a_i^2\right)\left(\sum_{i=1}^n b_i^2\right)}{\sum_{i=1}^n (a_i^2 + b_i^2)},$$
$$\sum_{i=1}^n a_i^2 - \sum_{i=1}^n \frac{a_i^2 b_i^2}{a_i^2 + b_i^2} \ge \sum_{i=1}^n a_i^2 - \frac{\left(\sum_{i=1}^n a_i^2\right)\left(\sum_{i=1}^n b_i^2\right)}{\sum_{i=1}^n (a_i^2 + b_i^2)},$$
$$\sum_{i=1}^n \left(a_i^2 - \frac{a_i^2 b_i^2}{a_i^2 + b_i^2}\right) \ge \sum_{i=1}^n a_i^2 - \frac{\left(\sum_{i=1}^n a_i^2\right)\left(\sum_{i=1}^n b_i^2\right)}{\sum_{i=1}^n a_i^2 + \sum_{i=1}^n b_i^2},$$
$$\sum_{i=1}^n \frac{a_i^4}{a_i^2 + b_i^2} \ge \frac{\left(\sum_{i=1}^n a_i^2\right)^2}{\sum_{i=1}^n a_i^2 + \sum_{i=1}^n b_i^2},$$
$$\left(\sum_{i=1}^n \frac{a_i^4}{a_i^2 + b_i^2}\right)\left[\sum_{i=1}^n (a_i^2 + b_i^2)\right] \ge \left(\sum_{i=1}^n a_i^2\right)^2.$$
Hiển nhiên đúng theo bất đẳng thức Cauchy–Schwarz. Mặt khác cũng theo bất đẳng thức Cauchy–Schwarz thì
$$\left[\sum_{i=1}^n (a_i^2 + b_i^2)\right]\left(\sum_{i=1}^n \frac{a_i^2 b_i^2}{a_i^2 + b_i^2}\right) \ge \left(\sum_{i=1}^n \sqrt{a_i^2 b_i^2}\right)^2 = \left(\sum_{i=1}^n \lvert a_i b_i\rvert\right)^2 \ge \left(\sum_{i=1}^n a_i b_i\right)^2.$$
Vế phải cũng được chứng minh. Đẳng thức xảy ra khi và chỉ khi $$\frac{a_1}{b_1} = \frac{a_2}{b_2} = \dots = \frac{a_n}{b_n}$$.

## 3. Làm chặt bài toán bất đẳng thức đăng trên báo Toán học và Tuổi trẻ

Trong cuốn *"Tuyển tập 5 năm tạp chí Toán học và Tuổi trẻ"* có đăng bài *"Mở rộng một bất đẳng thức"* của tác giả Tạ Hồng Quảng, mở đầu bài báo tác giả có viết: Trên báo *Gazeta Matematica* của Romania số 9, 1989 trang 335 tác giả Gheorghe Marghescu đưa ra bất đẳng thức sau:

**Bài toán 1.** Cho các số thực dương $$a_1, a_2, \dots, a_n$$ và $$b_1, b_2, \dots, b_n$$ ($$n \ge 2$$), chứng minh rằng
$$\left(\sum_{i=1}^n \sqrt{a_i^2 + b_i^2}\right)\left(\sum_{i=1}^n \frac{1}{a_i + b_i}\right) \ge n\sqrt{n}. \qquad (7)$$

Sau đó tác giả Tạ Hồng Quảng đã đưa ra một bài toán bất đẳng thức chặt hơn $$(7)$$ như sau:

**Bài toán 2.** Cho các số thực dương $$a_1, a_2, \dots, a_n$$ và $$b_1, b_2, \dots, b_n$$ ($$n \ge 2$$), chứng minh rằng
$$\left(\sum_{i=1}^n \sqrt{a_i^2 + b_i^2}\right)\left(\sum_{i=1}^n \frac{1}{a_i + b_i}\right) \ge \frac{n^2}{\sqrt{2}}. \qquad (8)$$

Phần nội dung tiếp theo của bài báo là lời giải $$(8)$$ rất hay và ngắn gọn, đồng thời từ lời giải $$(8)$$, tác giả cũng đã sáng tạo ra một số bài toán bất đẳng thức mở rộng đẹp, hấp dẫn. Để tiếp nối bài viết của tác giả tôi xin đưa ra một số bài toán bất đẳng thức mới chặt hơn $$(8)$$ như sau.

**Bài toán 3.** Cho các số thực dương $$a_1, a_2, \dots, a_n$$ và $$b_1, b_2, \dots, b_n$$ ($$n \ge 2$$), chứng minh rằng
$$\left(\sum_{i=1}^n \sqrt{\frac{\sqrt{a_i^2 + b_i^2}}{a_i + b_i}}\right)^2 \ge \frac{n^2}{\sqrt{2}}. \qquad (9)$$

*Lời giải.* Dễ thấy với $$a_i, b_i > 0$$, $$\forall i = \overline{1, n}$$ thì
$$\frac{\sqrt{a_i^2 + b_i^2}}{a_i + b_i} \ge \frac{1}{\sqrt{2}},$$
suy ra
$$\sqrt{\frac{\sqrt{a_i^2 + b_i^2}}{a_i + b_i}} \ge \frac{1}{\sqrt[4]{2}}.$$
Cho nên
$$\sum_{i=1}^n \sqrt{\frac{\sqrt{a_i^2 + b_i^2}}{a_i + b_i}} \ge \frac{n}{\sqrt[4]{2}},$$
tương đương
$$\left(\sum_{i=1}^n \sqrt{\frac{\sqrt{a_i^2 + b_i^2}}{a_i + b_i}}\right)^2 \ge \frac{n^2}{\sqrt{2}}.$$
Đẳng thức xảy ra khi và chỉ khi $$a_i = b_i,\; \forall i = \overline{1, n}$$.

Quả thật theo đánh giá chủ quan của tôi $$(9)$$ không phải là một bài toán hay, vì bài toán này được tạo thành thuần túy chỉ gồm phép cộng vế với vế của $$n$$ bất đẳng thức đơn giản cùng chiều, sau đó đem bình phương cả hai vế của bất đẳng thức đó lại mà thôi. Thế nhưng $$(9)$$ lại chặt hơn $$(8)$$ và đương nhiên chặt hơn $$(7)$$, bởi vì theo bất đẳng thức Cauchy–Schwarz ta có
$$\left(\sum_{i=1}^n \sqrt{a_i^2 + b_i^2}\right)\left(\sum_{i=1}^n \frac{1}{a_i + b_i}\right) \ge \left(\sum_{i=1}^n \sqrt{\frac{\sqrt{a_i^2 + b_i^2}}{a_i + b_i}}\right)^2 \ge \frac{n^2}{\sqrt{2}}.$$

**Bài toán 4.** Cho các số thực dương $$a_1, a_2, \dots, a_n$$ và $$b_1, b_2, \dots, b_n$$ ($$n \ge 2$$). Chứng minh rằng
$$\left(\sum_{i=1}^n \sqrt{a_i^2 + b_i^2}\right)\left(\sum_{i=1}^n \frac{1}{a_i + b_i}\right) \ge \frac{n^2}{\sqrt{2}} + \left(\sum_{i=1}^n \sqrt{\frac{\sqrt{a_i^2 + b_i^2}}{a_i + b_i} - \frac{1}{\sqrt{2}}}\right)^2.$$

*Lời giải.* Với $$a_i, b_i > 0$$, $$\forall i = \overline{1, n}$$ thì
$$\frac{\sqrt{a_i^2 + b_i^2}}{a_i + b_i} \ge \frac{1}{\sqrt{2}},$$
do đó tồn tại $$\alpha_i \ge 0$$ để
$$\frac{\sqrt{a_i^2 + b_i^2}}{a_i + b_i} = \left(\frac{1}{\sqrt[4]{2}}\right)^2 + \alpha_i^2. \qquad (10)$$
Theo bất đẳng thức Cauchy–Schwarz thì
$$\left(\sum_{i=1}^n \sqrt{a_i^2 + b_i^2}\right)\left(\sum_{i=1}^n \frac{1}{a_i + b_i}\right) \ge \left(\sum_{i=1}^n \sqrt{\frac{\sqrt{a_i^2 + b_i^2}}{a_i + b_i}}\right)^2 = \left[\sum_{i=1}^n \sqrt{\left(\frac{1}{\sqrt[4]{2}}\right)^2 + \alpha_i^2}\right]^2. \qquad (11)$$
Mặt khác theo $$(5)$$, vế phải của $$(11)$$ ta được
$$\left[\sum_{i=1}^n \sqrt{\left(\frac{1}{\sqrt[4]{2}}\right)^2 + \alpha_i^2}\right]^2 \ge \left(\sum_{i=1}^n \frac{1}{\sqrt[4]{2}}\right)^2 + \left(\sum_{i=1}^n \alpha_i\right)^2 = \frac{n^2}{\sqrt{2}} + \left(\sum_{i=1}^n \alpha_i\right)^2,$$
suy ra tiếp
$$\left(\sum_{i=1}^n \sqrt{a_i^2 + b_i^2}\right)\left(\sum_{i=1}^n \frac{1}{a_i + b_i}\right) \ge \frac{n^2}{\sqrt{2}} + \left(\sum_{i=1}^n \alpha_i\right)^2.$$
Từ $$(10)$$ ta được
$$\alpha_i = \sqrt{\frac{\sqrt{a_i^2 + b_i^2}}{a_i + b_i} - \frac{1}{\sqrt{2}}},\qquad \forall i = \overline{1, n},$$
vì vậy
$$\left(\sum_{i=1}^n \sqrt{a_i^2 + b_i^2}\right)\left(\sum_{i=1}^n \frac{1}{a_i + b_i}\right) \ge \frac{n^2}{\sqrt{2}} + \left(\sum_{i=1}^n \sqrt{\frac{\sqrt{a_i^2 + b_i^2}}{a_i + b_i} - \frac{1}{\sqrt{2}}}\right)^2.$$
Đẳng thức xảy ra khi và chỉ khi $$a_1 = a_2 = \dots = a_n = b_1 = b_2 = \dots = b_n$$. Bài toán được chứng minh.

## 4. Làm chặt một bài toán bất đẳng thức thi Toán học Quốc tế

Trở lại với bài bất đẳng thức trong kỳ thi IMO 2001 tại Mỹ:

**Bài toán.** Cho các số thực dương $$x, y, z$$. Chứng minh rằng
$$\frac{x}{\sqrt{x^2 + 8yz}} + \frac{y}{\sqrt{y^2 + 8zx}} + \frac{z}{\sqrt{z^2 + 8xy}} \ge 1.$$

*Lời giải.* Với ba số thực dương $$a, b, c$$ áp dụng bất đẳng thức AM–GM ta được
$$(a^4 + b^4 + c^4)^2 \ge (a^4 + 2b^2 c^2)^2 = a^8 + 4a^4 b^2 c^2 + 4b^4 c^4 \ge a^8 + 8a^2 b^3 c^3, \qquad (12)$$
suy ra
$$\frac{1}{a^6 + 8b^3 c^3} \ge \frac{a^2}{(a^4 + b^4 + c^4)^2},$$
hay là
$$\sqrt{\frac{a^6}{a^6 + 8b^3 c^3}} \ge \frac{a^4}{a^4 + b^4 + c^4}.$$
Tương tự
$$\sqrt{\frac{b^6}{b^6 + 8c^3 a^3}} \ge \frac{b^4}{a^4 + b^4 + c^4}, \qquad \sqrt{\frac{c^6}{c^6 + 8a^3 b^3}} \ge \frac{c^4}{a^4 + b^4 + c^4}.$$
Do đó
$$\frac{a^3}{\sqrt{a^6 + 8b^3 c^3}} + \frac{b^3}{\sqrt{b^6 + 8c^3 a^3}} + \frac{c^3}{\sqrt{c^6 + 8a^3 b^3}} \ge \frac{a^4 + b^4 + c^4}{a^4 + b^4 + c^4} = 1.$$
Cuối cùng thay $$x = a^3$$, $$y = b^3$$, $$z = c^3$$ ta sẽ có điều phải chứng minh. Dấu đẳng thức xảy ra khi và chỉ khi $$x = y = z$$.

Đến đây độc giả đã thấy bài toán bất đẳng thức thi IMO 2001 được chứng minh thông qua $$(12)$$. Bây giờ ta làm chặt $$(12)$$ và lặp lại cách làm tương tự, sẽ được một chuỗi bất đẳng thức chặt hơn bất đẳng thức IMO 2001 sau đây.

**Bài toán.** Cho các số thực dương $$x, y, z$$. Chứng minh rằng
$$\sum_{\text{cyc}} \frac{x}{\sqrt{x^2 + 8yz}} \ge \sum_{\text{cyc}} \frac{x}{\sqrt{x^2 + \left(y^{\frac{2}{3}} + z^{\frac{2}{3}}\right)^3}} \ge \sum_{\text{cyc}} \frac{x}{\sqrt{x^2 + 2(y + z)^2}} \ge \sum_{\text{cyc}} \frac{x}{\sqrt{x^2 + 2y^2 + 2z^2 + 2y^{\frac{4}{3}} z^{\frac{2}{3}} + 2y^{\frac{2}{3}} z^{\frac{4}{3}}}} \ge 1.$$

*Lời giải.* Với ba số dương $$a, b, c$$ áp dụng bất đẳng thức AM–GM và đánh giá
$$2(b^3 + c^3)^2 \ge (b^2 + c^2)^3 \ge 8b^3 c^3,$$
ta được
$$\begin{aligned}
(a^4 + b^4 + c^4)^2 &= a^8 + (a^4 b^4 + b^8) + (a^4 c^4 + c^8) + (a^4 b^4 + b^4 c^4) + (a^4 c^4 + b^4 c^4) \\
&\ge a^8 + 2a^2 b^6 + 2a^2 c^6 + 2a^2 b^4 c^2 + 2a^2 b^2 c^4 \\
&\ge a^8 + 2a^2 b^6 + 2a^2 c^6 + 4a^2 b^3 c^3 \\
&= a^2\left[a^6 + 2(b^3 + c^3)^2\right] \ge a^2\left[a^6 + (b^2 + c^2)^3\right] \ge a^2(a^6 + 8b^3 c^3).
\end{aligned}$$
Suy ra
$$\frac{1}{a^6 + 8b^3 c^3} \ge \frac{1}{a^6 + (b^2 + c^2)^3} \ge \frac{1}{a^6 + 2(b^3 + c^3)^2} \ge \frac{1}{a^6 + 2b^6 + 2c^6 + 2b^4 c^2 + 2b^2 c^4} \ge \frac{a^2}{(a^4 + b^4 + c^4)^2},$$
tương đương với
$$\sqrt{\frac{a^6}{a^6 + 8b^3 c^3}} \ge \sqrt{\frac{a^6}{a^6 + (b^2 + c^2)^3}} \ge \sqrt{\frac{a^6}{a^6 + 2(b^3 + c^3)^2}} \ge \sqrt{\frac{a^6}{a^6 + 2b^6 + 2c^6 + 2b^4 c^2 + 2b^2 c^4}} \ge \frac{a^4}{a^4 + b^4 + c^4}. \qquad (13)$$
Tương tự thì
$$\sqrt{\frac{b^6}{b^6 + 8c^3 a^3}} \ge \sqrt{\frac{b^6}{b^6 + (c^2 + a^2)^3}} \ge \sqrt{\frac{b^6}{b^6 + 2(c^3 + a^3)^2}} \ge \sqrt{\frac{b^6}{b^6 + 2c^6 + 2a^6 + 2c^4 a^2 + 2c^2 a^4}} \ge \frac{b^4}{a^4 + b^4 + c^4}, \qquad (14)$$
$$\sqrt{\frac{c^6}{c^6 + 8a^3 b^3}} \ge \sqrt{\frac{c^6}{c^6 + (a^2 + b^2)^3}} \ge \sqrt{\frac{c^6}{c^6 + 2(a^3 + b^3)^2}} \ge \sqrt{\frac{c^6}{c^6 + 2a^6 + 2b^6 + 2a^4 b^2 + 2a^2 b^4}} \ge \frac{c^4}{a^4 + b^4 + c^4}. \qquad (15)$$
Cộng tương ứng vế của $$(13)$$, $$(14)$$, $$(15)$$ rồi rút gọn và đặt $$x = a^3$$, $$y = b^3$$, $$z = c^3$$ ta được
$$\sum_{\text{cyc}} \frac{x}{\sqrt{x^2 + 8yz}} \ge \sum_{\text{cyc}} \frac{x}{\sqrt{x^2 + \left(y^{\frac{2}{3}} + z^{\frac{2}{3}}\right)^3}} \ge \sum_{\text{cyc}} \frac{x}{\sqrt{x^2 + 2(y + z)^2}} \ge \sum_{\text{cyc}} \frac{x}{\sqrt{x^2 + 2y^2 + 2z^2 + 2y^{\frac{4}{3}} z^{\frac{2}{3}} + 2y^{\frac{2}{3}} z^{\frac{4}{3}}}} \ge 1.$$
Bài toán được chứng minh.

## 5. Giới thiệu những bài toán mới được làm chặt từ những bài toán đã biết

**Bài toán 5.** Cho $$a_1, a_2, \dots, a_n$$ là các số thực dương. Chứng minh rằng
$$a_1 + a_2 + \dots + a_n \ge \sqrt[n]{a_1 a_2 \dots a_n}\left(\sqrt[n]{\frac{a_1}{a_2}} + \sqrt[n]{\frac{a_2}{a_3}} + \dots + \sqrt[n]{\frac{a_n}{a_1}}\right).$$

**Bài toán 6.** Cho $$a_1, a_2, \dots, a_n$$ là các số thực không âm. Chứng minh rằng
$$\left(\frac{a_1 + a_2 + \dots + a_n}{n}\right)^n \ge a_n \left(\frac{a_1 + a_2 + \dots + a_{n-1}}{n - 1}\right)^{n-1}.$$

**Bài toán 7.** Cho các số thực $$a_1, a_2, \dots, a_n$$ và $$b_1, b_2, \dots, b_n$$ ($$n \ge 2$$) khi đó
$$\left(\sum_{i=1}^n a_i^2\right)\left(\sum_{i=1}^n b_i^2\right) \ge \left[\sum_{i=1}^n (a_i^2 + b_i^2)\right]\left[\sum_{i=1}^n \frac{a_i^2 b_i^2}{a_i^2 + b_i^2}\right] \ge \left(\sum_{i=1}^n a_i b_i\right)^2 + \frac{1}{4}\left[\sum_{i=1}^n \left\lvert \sqrt{\frac{(a_i^2 + b_i^2)(a_{i+1}^2 b_{i+1}^2)}{a_{i+1}^2 + b_{i+1}^2}} - \sqrt{\frac{(a_{i+1}^2 + b_{i+1}^2)(a_i^2 b_i^2)}{a_i^2 + b_i^2}}\right\rvert\right]^2 \ge \left(\sum_{i=1}^n a_i b_i\right)^2,$$
quy ước $$a_{n+1} = a_1$$, $$b_{n+1} = b_1$$.

**Bài toán 8.** Cho ba số thực dương $$a, b, c$$ thỏa mãn $$abc = 1$$. Chứng minh rằng với mọi số nguyên dương $$k \ge 3$$ ta luôn có
$$\frac{1}{a^k(b + c)} + \frac{1}{b^k(c + a)} + \frac{1}{c^k(a + b)} \ge \frac{3}{2}.$$

**Bài toán 9.** Cho ba số thực dương $$a, b, c$$ và hai số nguyên dương $$p \ge 2q$$. Chứng minh rằng
$$\frac{a}{\sqrt[p]{(a^2 + 8bc)^q}} + \frac{b}{\sqrt[p]{(b^2 + 8ca)^q}} + \frac{c}{\sqrt[p]{(c^2 + 8ab)^q}} \ge (a + b + c)^{\frac{p - 2q}{p}}.$$

**Bài toán 10.** Với các số thực dương $$a_1, a_2, \dots, a_n$$ và $$b_1, b_2, \dots, b_n$$ ($$n \ge 2$$) ta có
$$\begin{aligned}
\left(\sum_{i=1}^n \sqrt{a_i^2 + b_i^2}\right)\left(\sum_{i=1}^n \frac{1}{a_i + b_i}\right) &\ge \left[\sum_{i=1}^n \left(\sqrt{a_i^2 + b_i^2} + \frac{1}{a_i + b_i}\right)\right]\left[\sum_{i=1}^n \frac{\left(\sqrt{a_i^2 + b_i^2}\right)\left(\frac{1}{a_i + b_i}\right)}{\sqrt{a_i^2 + b_i^2} + \frac{1}{a_i + b_i}}\right] \\
&\ge \left(\sum_{i=1}^n \sqrt{\frac{\sqrt{a_i^2 + b_i^2}}{a_i + b_i}}\right)^2 \ge \frac{n^2}{\sqrt{2}} + \left[\sum_{i=1}^n \sqrt{\frac{\sqrt{a_i^2 + b_i^2}}{a_i + b_i} - \frac{1}{\sqrt{2}}}\right]^2 \ge \frac{n^2}{\sqrt{2}} \ge n\sqrt{n}.
\end{aligned}$$

**Bài toán 11.** Cho các số thực dương $$a_1, a_2, \dots, a_n$$ và $$b_1, b_2, \dots, b_n$$ ($$n \ge 1$$) khi đó giả sử $$c_1, c_2, \dots, c_n$$ là một hoán vị nào đó của các số $$a_1, a_2, \dots, a_n$$. Chứng minh rằng
$$\left(\sum_{i=1}^n \sqrt{a_i^2 + b_i^2}\right)\left(\sum_{i=1}^n \frac{1}{c_i + b_i}\right) \ge \frac{n^2}{\sqrt{2}}.$$

**Bài toán 12.** Ta chia $$2n$$ số thực dương $$a_1, a_2, \dots, a_n$$ và $$b_1, b_2, \dots, b_n$$ ($$n \ge 1$$) làm $$n$$ nhóm sao cho trong mỗi nhóm có ít nhất một số. Gọi $$M_1, M_2, \dots, M_n$$ lần lượt là tổng các số trong mỗi nhóm. Chứng minh rằng
$$\left(\sum_{i=1}^n \sqrt{a_i^2 + b_i^2}\right)\left(\sum_{i=1}^n \frac{1}{M_i}\right) \ge \frac{n^2}{\sqrt{2}}.$$

**Bài toán 13.** Cho $$a_i, b_i > 0$$, $$\forall i = \overline{1, n}$$. Chứng minh rằng
$$\left(\sum_{i=1}^n \sqrt{a_i^2 + b_i^2}\right)\left(\sum_{i=1}^n \frac{1}{a_i + b_i}\right) \ge \frac{1}{\sqrt{2}}\left[\left(\sum_{i=1}^n \sqrt{\frac{a_i}{a_i + b_i}}\right)^2 + \left(\sum_{i=1}^n \sqrt{\frac{b_i}{a_i + b_i}}\right)^2\right].$$

**Bài toán 14.** Cho $$a_i, b_i, c_i > 0$$, $$\forall i = \overline{1, n}$$. Chứng minh rằng
$$\left(\sum_{i=1}^n \sqrt{a_i^2 + b_i^2 + c_i^2}\right)\left(\sum_{i=1}^n \frac{1}{a_i + b_i + c_i}\right) \ge \frac{n^2}{\sqrt{3}}.$$

**Bài toán 15.** Cho $$a_i, b_i, c_i > 0$$, $$\forall i = \overline{1, n}$$. Chứng minh rằng
$$\left(\sum_{i=1}^n \sqrt{a_i^2 + b_i^2 + c_i^2}\right)\left(\sum_{i=1}^n \frac{1}{a_i + b_i + c_i}\right) \ge \frac{n^2}{\sqrt{3}} + \left(\sum_{i=1}^n \sqrt{\frac{\sqrt{a_i^2 + b_i^2 + c_i^2}}{a_i + b_i + c_i} - \frac{1}{\sqrt{3}}}\right)^2.$$

**Bài toán 16.** Cho $$a_i, b_i, c_i > 0$$, $$\forall i = \overline{1, n}$$ và $$(x_1, x_2, \dots, x_n)$$, $$(y_1, y_2, \dots, y_n)$$, $$(z_1, z_2, \dots, z_n)$$ lần lượt tương ứng là một hoán vị tùy ý của $$(a_1, a_2, \dots, a_n)$$, $$(b_1, b_2, \dots, b_n)$$, $$(c_1, c_2, \dots, c_n)$$. Chứng minh rằng
$$\left(\sum_{i=1}^n \sqrt{a_i^2 + b_i^2 + c_i^2}\right)\left(\sum_{i=1}^n \frac{1}{x_i + y_i + z_i}\right) \ge \frac{n^2}{\sqrt{3}}.$$

**Bài toán 17.** Cho $$a_i, b_i > 0$$, $$\forall i = \overline{1, n}$$. Chứng minh rằng
$$\left[\sum_{i=1}^n (a_i^m + b_i^m)\right]\left[\sum_{i=1}^n \frac{1}{(a_i + b_i)^m}\right] \ge \frac{n^2}{2^{m-1}}.$$

**Bài toán 18.** Cho $$a_i, b_i > 0$$, $$\forall i = \overline{1, n}$$. Chứng minh rằng
$$\sum_{i=1}^n \frac{\sqrt[m]{a_i^m + b_i^m}}{a_i + b_i} \ge \frac{n}{\sqrt[m]{2^{m-1}}}.$$

**Bài toán 19.** Cho $$a_i, b_i > 0$$, $$\forall i = \overline{1, n}$$. Chứng minh rằng
$$\left[\sum_{i=1}^n (a_i + b_i)\right]\left[\sum_{i=1}^n \frac{1}{\sqrt[m]{a_i} + \sqrt[m]{b_i}}\right]^m \ge \frac{n^{m+1}}{2^{m-1}}.$$

**Bài toán 20.** Cho $$a_i, b_i > 0$$, $$\forall i = \overline{1, n}$$. Chứng minh rằng
$$\sum_{i=1}^n \sqrt[m]{a_i^m + b_i^m} \ge \frac{1}{n\sqrt[m]{2^{m-1}}}\left[\left(\sum_{i=1}^n \sqrt{a_i}\right)^2 + \left(\sum_{i=1}^n \sqrt{b_i}\right)^2\right].$$

**Bài toán 21.** Cho $$a_i, b_i > 0$$, $$\forall i = \overline{1, n}$$. Chứng minh rằng
$$\sum_{i=1}^n \sqrt[m]{a_i^m + b_i^m} \ge \frac{1}{(n\sqrt[m]{2})^{m-1}}\left[\left(\sum_{i=1}^n \sqrt[m]{a_i}\right)^m + \left(\sum_{i=1}^n \sqrt[m]{b_i}\right)^m\right].$$

**Bài toán 22.** Cho các số thực dương $$a_1, a_2, \dots, a_n$$ ($$n \ge 1$$). Chứng minh rằng
$$\prod_{i=1}^n \left(a_i^{n+2} - a_i^2 + n\right) \ge \left(\sum_{i=1}^n a_i\right)^n.$$

**Bài toán 23.** Cho các số thực dương $$a_1, a_2, \dots, a_n$$ ($$n \ge 1, k \ge 2$$). Chứng minh rằng
$$\frac{a_1^{k+1}}{a_2^k} + \frac{a_2^{k+1}}{a_3^k} + \dots + \frac{a_n^{k+1}}{a_1^k} \ge \frac{a_1^2}{a_2} + \frac{a_2^2}{a_3} + \dots + \frac{a_n^2}{a_1}.$$

**Bài toán 24.** Cho các số thực dương $$x_1, x_2, \dots, x_n$$ ($$n \ge 1, k \ge 2$$) có tổng bằng $$1$$. Với $$\alpha, \beta, \lambda \ge 0$$ thỏa mãn $$\alpha^2 + \beta^2 + \lambda^2 > 0$$. Chứng minh rằng
$$\frac{x_1^k}{\alpha x_1 + \beta x_2 + \lambda x_3} + \frac{x_2^k}{\alpha x_2 + \beta x_3 + \lambda x_4} + \dots + \frac{x_n^k}{\alpha x_n + \beta x_1 + \lambda x_2} \ge \frac{1}{n^{k-2}(\alpha + \beta + \lambda)}.$$

**Bài toán 25.** Cho ba số thực dương $$a, b, c$$ và số nguyên $$k \ge 3$$. Chứng minh rằng
$$\frac{a^4 + 2b^2 c^2}{(a^2 + 2bc)^k} + \frac{b^4 + 2c^2 a^2}{(b^2 + 2ca)^k} + \frac{c^4 + 2a^2 b^2}{(c^2 + 2ab)^k} \ge \frac{3^{k-2}}{(a + b + c)^{2k-4}}.$$

**Bài toán 26.** Với sáu số thực dương $$a, b, c, x, y, z$$ và số nguyên dương $$k \ge 2$$ thì
$$\frac{a^k}{x} + \frac{b^k}{y} + \frac{c^k}{z} \ge \frac{(a + b + c)^k}{3^{k-2}(x + y + z)}.$$

**Bài toán 27.** Cho ba số thực dương $$a, b, c$$ và số nguyên $$n \ge 2$$. Chứng minh rằng
$$\frac{a^{n+1}}{b + c} + \frac{b^{n+1}}{c + a} + \frac{c^{n+1}}{a + b} \ge \frac{(a + b + c)^{n-1}}{2 \cdot 3^{n-2}} \cdot \sqrt[n]{\frac{a^n + b^n + c^n}{3}}.$$

**Bài toán 28.** Cho ba số thực dương $$a, b, c$$ và $$p$$ là số nguyên dương. Chứng minh rằng
$$\frac{a}{\sqrt[p]{b + 2c}} + \frac{b}{\sqrt[p]{c + 2a}} + \frac{c}{\sqrt[p]{a + 2b}} \ge (a + b + c)^{\frac{p-1}{p}}.$$

**Bài toán 29.** Cho ba số thực dương $$a, b, c$$. Chứng minh rằng
$$\sqrt{\frac{a^4}{b^2 c^2} + 2} + \sqrt{\frac{b^4}{c^2 a^2} + 2} + \sqrt{\frac{c^4}{a^2 b^2} + 2} \ge 3\sqrt{3}.$$

**Bài toán 30.** Với $$k$$ là số tự nhiên và các số thực dương $$x_k, y_k, z_k, \alpha, \beta$$ thỏa mãn
$$\sum_{k=1}^n x_k = \sum_{k=1}^n y_k = \sum_{k=1}^n z_k = 1.$$
Chứng minh rằng với mọi số nguyên $$p \ge 2$$ ta có
$$\sum_{k=1}^n \frac{(1 + x_k)^p}{\alpha y_k + \beta z_k} \ge \frac{2^p}{n^{p-2}(\alpha + \beta)}.$$

**Bài toán 31.** Cho $$a_k, b_k > 0$$, $$k = \overline{1, n}$$ và số nguyên dương $$m$$. Chứng minh rằng
$$\left(\sum_{k=1}^n \sqrt[m]{a_k^m + b_k^m}\right)\left(\sum_{k=1}^n \frac{1}{a_k + b_k}\right) \ge \frac{n^2}{\sqrt[m]{2^{m-1}}}.$$

## Tài liệu

[1] Nguyễn Văn Mậu, *Bất đẳng thức định lí và áp dụng*, NXB Giáo dục, 2006.

[2] Phạm Kim Hùng, *Sáng tạo bất đẳng thức*, NXB Tri thức, 2006.

[3] Phạm Văn Thuận, Lê Vĩ, *Bất đẳng thức suy luận và khám phá*, NXB ĐHQG Hà Nội, 2007.

[4] Tạp chí *Toán học và Tuổi trẻ*.

[5] Tạp chí *Epsilon*.

---

[^1]: Ở đây chúng ta quy ước nếu mẫu số nào bằng $$0$$ thì tử số của phân số ấy cũng bằng $$0$$.
