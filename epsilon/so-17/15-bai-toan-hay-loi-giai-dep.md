---
layout: epsilon_article
issue_slug: "so-17"
slug: "15-bai-toan-hay-loi-giai-dep"
section: "Bài toán hay - Lời giải đẹp"
title: "Bài toán hay - Lời giải đẹp"
author: "Ban Biên tập"
pages: "163–168"
year: 2020
lang: vi
permalink: /epsilon/so-17/bai-toan-hay-loi-giai-dep/
---

*Ban Biên Tập*

> **Giới thiệu.** Chuyên mục này được lấy cảm hứng từ bài viết của thầy Nguyễn Duy Liên ở số báo trước về bài toán số 6 trong kỳ thi IMO 2001 với 5 cách giải khác nhau. Mục này sẽ để dành viết về những bài toán hay, lời giải đẹp và những câu chuyện thú vị xung quanh những bài toán và lời giải đó.
>
> Tên của chuyên mục được mượn từ tên của một nhóm những người yêu toán trên Facebook do anh Nguyễn Văn Lợi sáng lập *"Bài toán hay – Lời giải đẹp – Đam mê toán học"*. Chuyên mục ghi nhận các đề cử của bạn đọc và sẽ chọn đăng mỗi kỳ 1, 2 bài toán.
>
> Số này chúng ta sẽ gặp lại thầy Nguyễn Duy Liên, GV trường THPT chuyên Vĩnh Phúc với câu chuyện về một bài toán bất đẳng thức trong đề thi chọn đội tuyển Iran năm 2016 và thầy Trần Nam Dũng với câu chuyện về một bài toán trong đề thi Olympic toán sinh viên quốc tế năm 2019:

### 1. Câu chuyện của thầy Nguyễn Duy Liên

Giải được bài toán Đại số hay và khó, ta đã cảm thích thú rồi. Nhưng nếu một bài toán đại số hay và khó mà giải được bằng nhiều cách mà từ đó ta có thể giải được, hay tạo ra một số bài toán cùng lớp bài toán đó thì niềm vui còn nhân lên nhiều lần. Bài viết này, tôi xin giới thiệu với các bạn 2 cách giải cho bài toán số 1 về bất đẳng thức khá hay và khó trong kỳ thi chọn đội tuyển dự thi Olympic của Iran năm 2016. Chúng ta cùng bắt đầu với bài toán đó nhé.

**Bài toán 1.** *Gọi $$a, b, c, d$$ là các số thực dương sao cho*

$$\frac{1}{a + 1} + \frac{1}{b + 1} + \frac{1}{c + 1} + \frac{1}{d + 1} = 2.$$

*Chứng minh rằng*

$$\sqrt{\frac{a^2 + 1}{2}} + \sqrt{\frac{b^2 + 1}{2}} + \sqrt{\frac{c^2 + 1}{2}} + \sqrt{\frac{d^2 + 1}{2}} \ge 3\left(\sqrt{a} + \sqrt{b} + \sqrt{c} + \sqrt{d}\right) - 8.$$

*Lời giải 1.* Viết bất đẳng thức lại như sau

$$\sum\left(\sqrt{\frac{a^2 + 1}{2}} - \sqrt{a}\right) \ge 2\left(\sum\sqrt{a} - 4\right).$$

Theo bất đẳng thức Cauchy–Schwarz ta có

$$\begin{aligned}
\sum\left(\sqrt{\frac{a^2 + 1}{2}} - \sqrt{a}\right) &= \sum\frac{\frac{a^2 + 1}{2} - a}{\sqrt{\frac{a^2 + 1}{2}} + \sqrt{a}} \ge \frac{1}{2}\sum\frac{(a - 1)^2}{\sqrt{2\left(\frac{a^2 + 1}{2} + a\right)}} \\
&= \frac{1}{2}\sum\frac{(a - 1)^2}{a + 1} = \frac{1}{2}\sum\left(a - 3 + \frac{4}{a + 1}\right) = \frac{1}{2}\sum a - 2 \\
&= 2\left(\frac{1}{4}\sum a - 1\right) = 2\left(\frac{1}{4}\sum(a + 1) + \sum\frac{a}{a + 1} - 4\right) \\
&= 2\left(\sum\sqrt{a} - 4\right).
\end{aligned}$$

Dấu đẳng thức xẩy ra khi và chỉ khi $$a = b = c = d = 1$$. $$\square$$

*Lời giải 2.* Ta cần chứng minh

$$\sqrt{\frac{x^2 + 1}{2}} - 3\sqrt{x} \ge \frac{4}{x + 1} - 4, \quad \forall x > 0. \qquad (1)$$

Nếu $$x = 1$$ thì bất đẳng thức $$(1)$$ đúng.

Nếu $$x \ne 1$$, ta biến đổi $$(1)$$ như sau

$$\sqrt{\frac{x^2 + 1}{2}} - \sqrt{x} \ge 2\sqrt{x} - \frac{4x}{x + 1},$$

tương đương với

$$\begin{aligned}
\frac{\frac{(x - 1)^2}{2}}{\sqrt{\frac{x^2 + 1}{2}} + \sqrt{x}} &\ge \frac{2\sqrt{x}(\sqrt{x} - 1)^2}{x + 1}, \\
(x + 1)(\sqrt{x} + 1)^2 &\ge 4\sqrt{x}\left(\sqrt{\frac{x^2 + 1}{2}} + \sqrt{x}\right), \\
(x + 1)^2 - 4x &\ge 2\sqrt{x}\left(2\sqrt{\frac{x^2 + 1}{2}} - (x + 1)\right), \\
(x - 1)^2 &\ge \frac{2\sqrt{x}(x - 1)^2}{2\sqrt{\frac{x^2 + 1}{2}} + (x + 1)}, \\
x + 1 + 2\sqrt{\frac{x^2 + 1}{2}} &\ge 2\sqrt{x},
\end{aligned}$$

Bất đẳng thức cuối luôn đúng theo bất đẳng thức AM–GM.

Áp dụng $$(1)$$ ta có

$$\sum\left(\sqrt{\frac{a^2 + 1}{2}} - \sqrt{a}\right) \ge \sum\left(2\sqrt{a} - \frac{4a}{a + 1}\right),$$

hay là

$$\sum\sqrt{\frac{a^2 + 1}{2}} \ge 3\sum a - 8$$

Bài toán được chứng minh. $$\square$$

*Nhận xét.* Qua hai lời giải trên cho ta vẻ đẹp của mỗi lời giải. Lời giải 1 là một sự kết hợp nhuần nhuyễn giữa các bất đẳng thức cổ điển. Lời giải 2 về giải tích thông qua phương pháp tiếp tuyến đánh giá hàm căn thức một biến với hàm phân thức bậc nhất liên quan đến giả thiết sau đó dùng biến đổi tương đương giải quyết bài toán. Ngoài cách giải trên các bạn cùng tôi tiếp tục đi tìm những lời giải mới, có thể cho những bài hay và khó trong vốn bài của bạn. Cứ như tôi thiết nghĩ đã mới khi trong đời ta đạt được các lời giải thật ngắn, đẹp và đắt. Nên ta vẫn trân trọng những lời giải của cá nhân tuy có dài dòng chút đỉnh với phương châm *"Cách giải này dài với bài này nhưng sẽ ngắn với bài khác"*.

### 2. Câu chuyện của thầy Trần Nam Dũng

Bài toán dưới đây nằm trong đề Olympic sinh viên quốc tế năm 2019. Để giải nó, cần đến một số kiến thức cao cấp như hàm sinh, phương trình vi phân. Tuy nhiên, học sinh phổ thông có quen biết một chút với hàm sinh và tích phân hoàn toàn có thể hiểu tốt. Bài toán này cho thấy bên cạnh những ý tưởng chói sáng, một kỹ thuật cơ bản và điêu luyện cũng cần thiết để chúng ta giải toán thành công.

**Bài toán 2 (IMC 2019).** *Cho dãy số $$a_0, a_1, \dots$$ được xác định bởi*

$$a_0 = 1, \; a_1 = 2 \quad (n + 3)a_{n+2} = (6n + 9)a_{n+1} - na_n, \quad \forall n \ge 0.$$

*Chứng minh rằng tất cả các số hạng của dãy số đều nguyên.*

Để chứng minh tất cả các số hạng của một dãy số là số nguyên, cách tiếp cận căn bản nhất là tìm một hệ thức truy hồi mà theo đó $$a_{n+1}$$ tính theo các số hạng trước đó với một biểu thức dạng đa thức có hệ số nguyên. Sự xuất hiện của các biểu thức chứa $$n$$ trong hệ số gợi ý cho chúng ta đến đạo hàm của hàm sinh.

Ta có ý tưởng là dùng hàm sinh, rồi từ hệ thức truy hồi tìm ra phương trình hàm của hàm sinh. Giải phương trình hàm để tìm hàm sinh. Nếu thuận lợi thì khai triển hàm sinh để tìm công thức tổng quát cho $$a_n$$ (trong trường hợp này sẽ còn một bước là chứng minh biểu thức tường minh này luôn nguyên). Một hướng đi khả dĩ khác là từ hàm sinh lại đi tìm một công thức truy hồi khác như phần phân tích ở trên.

*Lời giải.* Xét hàm sinh của dãy $$(a_n)$$:

$$f(x) = \sum_{n=0}^{\infty} a_n x^n.$$

Ta có

$$\begin{aligned}
f(x) &= 1 + 2x + \sum_{n=2}^{\infty} a_n x^n = 1 + 2x + \sum_{n=0}^{\infty} a_{n+2} x^{n+2} \\
&= 1 + 2x + \sum_{n=0}^{\infty} \frac{6n + 9}{n + 3} a_{n+1} x^{n+2} - \sum_{n=0}^{\infty} \frac{n}{n + 3} a_n x^{n+2}.
\end{aligned}$$

Đặt

$$f_1(x) = \sum_{n=0}^{\infty} \frac{6n + 9}{n + 3} a_{n+1} x^{n+2}, \qquad f_2(x) = \sum_{n=0}^{\infty} \frac{n}{n + 3} a_n x^{n+2}.$$

Khi đó

$$\begin{aligned}
(xf_1(x))' &= \sum_{n=0}^{\infty} (6n + 9) x^{n+2} = 6x^2 \sum_{n=0}^{\infty} (n + 1)a_{n+1} x^n + 3x \sum_{n=0}^{\infty} a_{n+1} x^{n+1} \\
&= 6x^2 f'(x) + 3x(f(x) - 1),
\end{aligned}$$

và

$$(xf_2(x))' = \sum_{n=0}^{\infty} n a_n x^{n+2} = x^3 \sum_{n=0}^{\infty} n a_n x^{n-1} = x^3 f'(x).$$

Từ các hệ thức này, ta đi đến phương trình vi phân sau đây của $$f$$

$$(xf(x))' = 1 + 4x + (xf_1(x))' - (xf_2(x))' = 1 + 4x + 6x^2 f'(x) + 3x(f(x) - 1) - x^3 f'(x),$$

hay là

$$(x^3 - 6x^2 + x)f'(x) + (1 - 3x)f(x) - 1 - x = 0.$$

Viết dưới dạng chính tắc như sau

$$f'(x) + \frac{1 - 3x}{x^3 - 6x^2 + x}f(x) = \frac{1 + x}{x^3 - 6x^2 + x}.$$

Phương trình trên thuộc dạng vi phân tuyến tính bậc nhất

$$f'(x) + a(x)f(x) = b(x).$$

Phương trình này giải bằng phương pháp thừa số tích phân như sau

Ta nhân hai vế của phương trình với $$c(x)$$ là một hàm số ta sẽ chọn thích hợp, để trở thành

$$c(x)f'(x) + c(x)a(x)f(x) = c(x)b(x).$$

Ta muốn rằng vế trái sẽ có dạng $$(c(x)f(x))'$$. Muốn vậy thì ta phải có $$c'(x) = c(x)a(x)$$ hay $$(\ln(c(x)))' = a(x)$$. Như vậy $$c(x) = \exp\left(\int a(x)dx\right)$$, chính là thừa số tích phân cần tìm. Từ đây ta tiếp tục tìm được

$$f(x) = \frac{\int c(x)b(x)dx}{c(x)}.$$

Như vậy, để tìm thừa số tích phân, ta cần tính tích phân hàm hữu tỷ $$\dfrac{1 - 3x}{x^3 - 6x^2 + x}$$. Để tính tích phân này, ta tìm khai triển của biểu thức dưới dạng tổng của các phân số đơn giản, cụ thể

$$\frac{1 - 3x}{x^3 - 6x^2 + x} = \frac{A}{x} + \frac{B}{x - x_1} + \frac{C}{x - x_2}.$$

ở đây $$x_1, x_2$$ là hai nghiệm của phương trình $$x^2 - 6x + 1 = 0$$.

Đồng nhất hệ số, ta được hệ điều kiện sau

$$\begin{cases}
A = 1 \\
A + B + C = 0 \\
-6A - B - 2C = -3
\end{cases}$$

Hay là $$A = 1$$, $$B = C = -\dfrac{1}{2}$$. Từ đây ta tính được

$$\int \frac{1 - 3x}{x^3 - 6x^2 + x} = \int \left(\frac{1}{x} - \frac{1}{2(x - x_1)} - \frac{1}{2(x - x_2)}\right)dx = \ln\frac{x}{\sqrt{x^2 - 6x + 1}},$$

và

$$c(x) = \frac{x}{\sqrt{x^2 - 6x + 1}}.$$

Tiếp sẽ là tích phân $$c(x)b(x)$$, trong tình huống của chúng ta là tích phân

$$\int \frac{1 + x}{(x^2 - 6x + 1)^{\frac{3}{2}}}dx.$$

Để tính tích phân dạng này, ta dự đoán là nó sẽ có dạng

$$g(x) = \frac{ax + b}{(x^2 - 6x + 1)^{\frac{1}{2}}}.$$

Lấy đạo hàm của $$g(x)$$, ta được

$$g'(x) = \frac{a(x^2 - 6x + 1)^{\frac{1}{2}} - \frac{1}{2}\frac{2x - 6}{(x^2 - 6x + 1)^{\frac{1}{2}}}(ax + b)}{x^2 - 6x + 1} = \frac{a(x^2 - 6x + 1) - (x - 3)(ax + b)}{(x^2 - 6x + 1)^{\frac{3}{2}}}.$$

Để kết quả là

$$\frac{1 + x}{(x^2 - 6x + 1)^{\frac{3}{2}}},$$

ta sẽ cần có

$$\begin{cases}
a + 3b = 1 \\
-6a + 3a - b = 1
\end{cases}$$

Từ đây $$a = -\dfrac{1}{2}$$, $$b = \dfrac{1}{2}$$. Vì vậy

$$\int \frac{1 + x}{(x^2 - 6x + 1)^{\frac{3}{2}}}dx = \frac{-\frac{1}{2}x + \frac{1}{2}}{\sqrt{x^2 - 6x + 1}} + C.$$

Và từ đó

$$f(x) = \frac{-\frac{1}{2}x + \frac{1}{2} + C\sqrt{x^2 - 6x + 1}}{x}.$$

Cho $$x$$ dần về $$0$$ với chú ý $$f(0) = 1$$, ta tìm được $$C = -\dfrac{1}{2}$$. Từ đây

$$f(x) = \frac{-x + 1 - \sqrt{x^2 - 6x + 1}}{2x}.$$

Tìm khai triển Taylor của hàm $$\sqrt{x^2 - 6x + 1}$$ là không khả thi, do đó hướng tiếp cận tìm công thức tường minh cho $$a_n$$ có thể loại bỏ. Ta thấy $$f(x)$$ có dạng nghiệm của một phương trình bậc hai. Bằng cách tính ngược từ công thức nghiệm

$$x_{1,2} = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a},$$

ta dễ dàng tìm được phương trình đó là

$$xf^2(x) + (x - 1)f(x) + 1 = 0.$$

Bây giờ thay công thức hàm sinh vào, ta được

$$x\left(\sum_{n=0}^{\infty} a_n x^n\right)^2 + (x - 1)\left(\sum_{n=0}^{\infty} a_n x^n\right) + 1 = 0.$$

Tính hệ số của $$x^{n+1}$$ ở vế trái, ta được

$$\sum_{i=0}^{n} a_i a_{n-i} + a_n - a_{n+1} = 0.$$

Từ đấy ta có

$$a_{n+1} = a_n + \sum_{i=0}^{n} a_i a_{n-i}.$$

Hiển nhiên là từ công thức này, ta suy ra $$a_n$$ nguyên với mọi $$n$$. $$\square$$
