---
layout: epsilon_article
issue_slug: "so-22"
slug: "05-cau-co-phap-dinh-ly-pythagoras-trong-y-trai-toan-phap-nhat-dac-luc-phan-2"
section: "Lịch sử toán học"
title: "Câu Cổ Pháp (Định lý Pythagoras) Trong Ý Trai Toán Pháp Nhất Đắc Lục - Phần 2"
author: "Đoàn Thị Lệ, Lê Thị Nhàn, Tạ Duy Phượng, Mai Văn Thu, Cung Thị Kim Thành, Phan Ánh Tuyết"
pages: "32–50"
year: 2022
lang: vi
permalink: /epsilon/so-22/cau-co-phap-dinh-ly-pythagoras-trong-y-trai-toan-phap-nhat-dac-luc-phan-2/
---

*Đoàn Thị Lệ (Nghiên cứu sinh, National Tsing-Hua University, Taiwan)*
*Lê Thị Nhàn (Trường THPT Nguyễn Thị Lợi, Sầm Sơn, Thanh Hóa)*
*Tạ Duy Phượng (Cộng tác viên Viện Toán học, Viện Hàn lâm Khoa học và Công nghệ Việt Nam)*
*Mai Văn Thu (Thạc sĩ Toán học)*
*Cung Thị Kim Thành (Thạc sĩ Hán Nôm)*
*Phan Ánh Tuyết (National Taiwan Normal University)*

**Tóm tắt.** Chúng tôi tiếp tục gửi đến độc giả phần 2 của bài viết giới thiệu các bài toán hình học giải được nhờ sử dụng định lí Pythagoras trong cuốn sách toán chữ Hán *Ý Trai toán pháp nhất đắc lục* của Ý Trai Nguyễn Hữu Thận.

**Nhận xét.** Nguyễn Hữu Thận đã nêu phương pháp "trường phương tích" giải hệ

$$\begin{cases} a+b+c=m \\ a-b=n \\ a^2 = b^2 + c^2 \end{cases}$$

**Bài toán 19 (Bài 2.2.52 - Trang 60).** *Hữu câu cổ hòa, hữu huyền dữ câu cổ hiệu chi hiệu (nhất danh huyền hiệu hiệu) cầu câu cổ huyền.* Có tổng cổ + câu và hiệu huyền - (cổ - câu) (gọi là huyền hiệu hiệu). Tìm câu, cổ, huyền. Biết $$b+c=m$$, $$a-(b-c)=n$$. Tìm $$a, b, c$$.

*Lời giải (Trang 60).* Bình phương tổng cổ câu, là số thứ nhất:

$$(b+c)^2 = m^2.$$

Lại lấy tổng cổ + câu cộng với hiệu huyền - (cổ - câu), được tổng 2 câu + huyền, bình phương, là số thứ hai:

$$m+n = (b+c) + (a-(b-c)) = 2c+a \iff (2c+a)^2 = (m+n)^2.$$

Hai số trừ cho nhau, được kết quả, chia đôi, là trường phương tích:

$$\frac{(2c+a)^2 - (b+c)^2}{2} = \frac{3c^2 + 4ac + a^2 - b^2 - 2bc}{2} = \frac{(m+n)^2 - m^2}{2} = \frac{n^2 + 2mn}{2}.$$

Lại lấy hiệu huyền - (cổ - câu) cộng với tổng 2 câu + huyền, là tổng khoát + trường:

$$(a-(b-c)) + (2c+a) = 2a + 3c - b = n + (m+n) = m + 2n.$$

Trường phương tích nhân 4, và bình phương của tổng khoát + trường trừ cho nhau, khai căn, được hiệu trường - khoát:

$$\begin{aligned}
(2a+3c-b)^2 - 4\frac{(3c^2+4ac+a^2-b^2-2bc)}{2} &= (m+2n)^2 - 2\left(n^2+2mn\right) \\
\iff \left(4a^2+9c^2+b^2+12ac-4ab-6bc\right) - \left(6c^2+8ac+2a^2-2b^2-4bc\right) &= m^2+2n^2 \\
\iff 2a^2+3c^2+3b^2+4ac-4ab-2bc &= m^2+2n^2 \\
\iff 4a^2+c^2+b^2+4ac-4ab-2bc &= m^2+2n^2 \\
\iff (2a-b+c)^2 = m^2+2n^2 \iff 2a-b+c &= \sqrt{m^2+2n^2}.
\end{aligned}$$

Lấy tổng khoát + trường trừ hiệu khoát - trường, chia đôi, được khoát, là câu:

$$c = \frac{(2a+3c-b) - (2a-b+c)}{2} = \frac{(m+2n) - \sqrt{m^2+2n^2}}{2}. \quad (2.2.6)$$

Lấy tổng cổ + câu trừ đi câu, còn lại là cạnh cổ:

$$b = (b+c) - c = m - c = m - \frac{m+2n-\sqrt{m^2+2n^2}}{2} = \frac{m-2n+\sqrt{m^2+2n^2}}{2}. \quad (2.2.7)$$

Lại lấy huyền - (cổ - câu) + (cổ - câu), là cạnh huyền:

$$\begin{aligned}
a &= (a-(b-c)) + (b-c) = n + (b-c) \\
&= n + \frac{m-2n+\sqrt{m^2+2n^2}}{2} - \frac{m+2n-\sqrt{m^2+2n^2}}{2} \quad (2.2.8) \\
&= \sqrt{m^2+2n^2}.
\end{aligned}$$

**Bài toán 20 (Ví dụ 2.2.7 - Trang 61).** Giả sử có tổng của cạnh cổ và câu là 23 xích, hiệu của hiệu cổ - câu và huyền là 10 xích. Hỏi các cạnh câu, cổ, huyền là bao nhiêu? Biết $$m = b+c = 23$$, $$n = a-(b-c) = 10$$. Tìm $$a, b, c$$.

*Lời giải (Trang 61, 63).* Lấy tổng của cạnh cổ và cạnh câu là 23 xích, bình phương, được 529 xích: $$m^2 = (b+c)^2 = 23^2 = 529$$.

Lấy hiệu huyền - (cổ - câu) (10 xích) cộng với tổng cổ + câu (23 xích), được 33 xích, là tổng của 2 câu + huyền, bình phương, được 1089 xích:

$$(m+n)^2 = ((a-(b-c)) + (b+c))^2 = (2c+a)^2 = (23+10)^2 = 33^2 = 1089.$$

Hai tích (hai số có được từ phép bình phương) trừ cho nhau, còn 560 xích, chia đôi, được 280 xích, là trường phương tích:

$$\frac{3c^2+4ac+a^2-b^2-2bc}{2} = \frac{(2c+a)^2-(b+c)^2}{2} = \frac{(m+n)^2-m^2}{2} = \frac{1089-529}{2} = 280.$$

Lấy hiệu huyền - (cổ - câu) (10 xích) cộng với tổng 2 câu + huyền (33 xích), được 43 xích, là tổng khoát + trường:

$$2a+3c-b = (a-(b-c)) + (2c+a) = n + (m+n) = 10 + (23+10) = 43.$$

Dùng "trường phương tích", có tổng khoát + trường, tìm hiệu khoát - trường, dùng các công thức của trường, khoát để tính toán.

Trường phương tích (280 xích) nhân 4, được 1120 xích; tổng khoát + trường (43 xích), bình phương, được 1849 xích; trừ cho nhau, được 729 xích, khai căn bậc hai, được 27 xích, là hiệu trường - khoát:

$$(2a-b+c)^2 = (2a+3c-b)^2 - 4\frac{(3c^2+4ac+a^2-b^2-2bc)}{2} = 43^2 - 4 \times 280 = 729.$$

$$\Rightarrow 2a-b+c = 27.$$

Lấy trường + khoát (43 xích) trừ đi trường - khoát (27 xích), được 16 xích, chia đôi, được khoát 8 xích, là cạnh câu:

$$c = \frac{(2a+3c-b) - (2a-b+c)}{2} = \frac{43-27}{2} = 8.$$

Lấy tổng cổ + câu (23 xích) trừ đi cạnh câu (8 xích), còn 15 xích, là cạnh cổ:

$$b = (b+c) - c = m - c = 23 - 8 = 15.$$

Suy ra $$b-c = 15-8 = 7$$. Vậy $$a = (a-(b-c)) + (b-c) = n + (b-c) = 10 + 7 = 17$$.

*Nhận xét.* Có thể tính trực tiếp theo công thức (2.2.6)–(2.2.8):

$$\begin{aligned}
c &= \frac{m+2n-\sqrt{m^2+2n^2}}{2} = \frac{23+2\times 10-\sqrt{23^2+2\times 10^2}}{2} = 8. \\
b &= \frac{m-2n+\sqrt{m^2+2n^2}}{2} = \frac{23-2\times 10+\sqrt{23^2+2\times 10^2}}{2} = 15. \\
a &= \sqrt{m^2+2n^2} = \sqrt{23^2+2\times 10^2} = \sqrt{729} = 27 \text{ (lỗi in trong bản gốc, thực tế là } \sqrt{289} = 17\text{)}.
\end{aligned}$$

Nguyễn Hữu Thận đã nêu phương pháp "trường phương tích" giải hệ

$$\begin{cases} b+c=m \\ a-(b-c)=n \\ a^2 = b^2 + c^2 \end{cases}$$

**Bài toán 21 (Bài 2.2.53 - Trang 63).** *Hữu câu cổ hòa, hữu huyền dữ câu cổ hiệu chi hòa (nhất danh huyền hiệu hòa), cầu câu cổ huyền.* Có tổng cổ + câu và tổng huyền + (cổ - câu) (gọi là huyền hiệu hòa). Tìm câu, cổ, huyền. Biết $$b+c=m$$, $$a+(b-c)=n$$. Tìm $$a, b, c$$.

*Lời giải (Trang 63).* Tổng cổ + câu, bình phương, được tích thứ nhất:

$$m^2 = (b+c)^2 = b^2+2bc+c^2 = a^2+2bc.$$

Tổng huyền + (cổ - câu), bình phương được tích thứ hai:

$$n^2 = [a+(b-c)]^2 = a^2+b^2+c^2+2ab-2ac-2bc = 2a^2+2ab-2ac-2bc.$$

Lấy hai tích cộng với nhau, là trường phương tích:

$$m^2+n^2 = 3a^2+2ab-2ac.$$

Lấy tổng huyền + (cổ - câu), nhân đôi, là hiệu trường - khoát:

$$2(a+(b-c)) = 2n.$$

Dựa theo phép thay thế dùng trường phương tích, có hiệu trường - khoát, tìm tổng của trường + khoát, dựa vào các công thức của trường, khoát để tính toán.

Trường phương tích nhân 4, cộng với bình phương của hiệu trường - khoát, khai căn, được tổng khoát + trường:

$$\begin{aligned}
4\left(3a^2+2ab-2ac\right) + [2(a+(b-c))]^2 &= 4\left(m^2+n^2\right) + 4n^2 = 4\left(m^2+2n^2\right) \\
\iff 12a^2+8ab-8ac+4a^2+4b^2+4c^2+8ab-8ac-8bc &= 4\left(m^2+2n^2\right) \\
\iff 16a^2+4b^2+4c^2+16ab-16ac-8bc &= 4\left(m^2+2n^2\right) \\
\iff (4a+2b-2c)^2 &= 4\left(m^2+2n^2\right) \\
\iff 4a+2b-2c &= 2\sqrt{m^2+2n^2}.
\end{aligned}$$

Lấy tổng trường + khoát trừ đi hiệu trường - khoát, chia đôi, được khoát, là cạnh huyền:

$$2a = (4a+2b-2c) - (2a+2b-2c) = 2\sqrt{m^2+2n^2} - 2n \Rightarrow a = \sqrt{m^2+2n^2} - n.$$

Lấy tổng huyền + (cổ - câu) trừ đi cạnh huyền, còn hiệu cổ - câu:

$$b-c = (a+(b-c)) - a = n - \left(\sqrt{m^2+2n^2}-n\right) = 2n - \sqrt{m^2+2n^2}.$$

Lấy tổng trừ hiệu, chia đôi, được cạnh câu:

$$c = \frac{(b+c)-(b-c)}{2} = \frac{m - \left(2n - \sqrt{m^2+2n^2}\right)}{2} = \frac{m - 2n + \sqrt{m^2+2n^2}}{2}.$$

Lấy tổng cộng hiệu, chia đôi, được cạnh cổ:

$$b = \frac{(b+c)+(b-c)}{2} = \frac{m + \left(2n - \sqrt{m^2+2n^2}\right)}{2} = \frac{m + 2n - \sqrt{m^2+2n^2}}{2}.$$

*Nhận xét.* Nguyễn Hữu Thận đã nêu phương pháp "trường phương tích" giải hệ

$$\begin{cases} b+c=m \\ a+(b-c)=n \\ a^2 = b^2+c^2 \end{cases}$$

**Bài toán 22 (Bài 2.2.54 - Trang 64).** *Hữu câu huyền hòa, hữu huyền dữ câu cổ hòa chi hiệu (nhất danh huyền hòa hiệu), cầu câu cổ huyền.* Có tổng huyền + câu và hiệu (cổ + câu) - huyền (gọi là huyền hòa hiệu). Tìm câu, cổ, huyền. Biết $$a+c=m$$, $$(b+c)-a=n$$. Tìm $$a, b, c$$.

*Lời giải (Trang 64).* Tổng huyền + câu bình phương:

$$m^2 = (a+c)^2 = a^2+2ac+c^2.$$

Lấy tổng huyền + câu cộng với hiệu (cổ + câu) - huyền, là tổng 2 câu + cổ, nhân với tổng huyền + câu cùng với bình phương của tổng huyền + câu, trừ cho nhau, kết quả là trường phương tích. Vì tổng huyền + câu là tổng trường + khoát, dựa vào phương pháp dùng trường phương tích, có tổng trường + khoát, tìm hiệu trường - khoát, dùng các công thức của trường, khoát để tính toán trường phương tích:

$$\begin{aligned}
m+n &= (a+c) + ((b+c)-a) = 2c+b \\
\Rightarrow (2c+b)(a+c) - (a+c)^2 &= (m+n)m - m^2 \\
\iff 2ac + 2c^2 + ab + bc - \left(a^2+2ac+c^2\right) &= mn \\
\iff ab + bc + c^2 - a^2 &= mn \\
\iff ab + bc - b^2 &= mn.
\end{aligned}$$

Trường phương tích nhân với 4, bình phương tổng trường + khoát, trừ cho nhau, được kết quả, khai phương, là hiệu trường - khoát:

$$\begin{aligned}
(a+c)^2 - 4\left(ab+bc-b^2\right) &= m^2 - 4mn \\
\iff a^2+c^2+4b^2+2ac-4ab-4bc &= m^2 - 4mn \\
\iff (a-2b+c)^2 &= m^2 - 4mn \\
\iff a-2b+c &= \sqrt{m^2-4mn}.
\end{aligned}$$

Lấy hiệu trường - khoát cộng với tổng trường + khoát, chia đôi, được trường, là cạnh cổ:

$$\begin{cases} a+c=m \\ a-2b+c=\sqrt{m^2-4mn} \end{cases} \Rightarrow b = \frac{m-\sqrt{m^2-4mn}}{2}.$$

Lấy cạnh cổ trừ đi hiệu (cổ + câu) - huyền, còn lại hiệu huyền - câu:

$$a-c = b - ((b+c)-a) = \frac{m-\sqrt{m^2-4mn}}{2} - n = \frac{m-2n-\sqrt{m^2-4mn}}{2}.$$

Lấy tổng cộng hiệu, chia đôi, là cạnh huyền. Lấy tổng trừ hiệu, chia đôi, là cạnh câu:

Do $$a+c=m$$ nên

$$\begin{cases}
a = \frac{(a+c)+(a-c)}{2} = \frac{m + \frac{m-2n-\sqrt{m^2-4mn}}{2}}{2} = \frac{3m-2n-\sqrt{m^2-4mn}}{4} \\
c = \frac{(a+c)-(a-c)}{2} = \frac{m - \frac{m-2n-\sqrt{m^2-4mn}}{2}}{2} = \frac{m+2n+\sqrt{m^2-4mn}}{4}.
\end{cases}$$

*Nhận xét.* Nguyễn Hữu Thận đã nêu phương pháp trường phương tích giải hệ

$$\begin{cases} a+c=m \\ (b+c)-a=n \\ a^2 = b^2+c^2 \end{cases}$$

**Bài toán 23 (Bài 2.2.55 - Trang 65).** *Hữu câu huyền hòa, hữu huyền dữ câu cổ hiệu chi hòa (nhất danh huyền hiệu hòa), cầu câu cổ huyền.* Biết tổng huyền + câu và huyền + (cổ - câu) (gọi là huyền hiệu hòa). Tìm câu, cổ, huyền. Biết $$a+c=m$$, $$a+(b-c)=n$$. Tìm $$a, b, c$$.

*Lời giải (Trang 65).* Lấy tổng huyền + câu, bình phương:

$$m^2 = (a+c)^2 = a^2+2ac+c^2.$$

Lấy tổng huyền + câu, cộng với tổng huyền + (cổ - câu), là tổng hai lần huyền + cổ, bình phương:

$$2a+b = (a+c) + (a+(b-c)) = m+n \Rightarrow (m+n)^2 = (2a+b)^2 = 4a^2+4ab+b^2.$$

Cộng hai số có được từ phép bình phương với nhau, là trường phương tích:

$$m^2+(m+n)^2 = \left(a^2+2ac+c^2\right) + \left(4a^2+4ab+b^2\right) = 6a^2+4ab+2ac.$$

Lấy tổng 2 huyền + cổ nhân đôi, là 4 huyền + 2 cổ, cộng với tổng huyền + câu, là tổng trường + khoát.

$$\begin{aligned}
2(2a+b) + (a+c) &= 5a+2b+c \iff 2(m+n) + m = 5a+2b+c \\
&\iff 3m+2n = 5a+2b+c.
\end{aligned}$$

Dựa theo phép "đại dụng trường phương tích", có tổng trường + khoát, tìm hiệu trường - khoát, dùng các công thức của trường, khoát để tính toán.

Lấy 4 nhân với trường phương tích, cùng bình phương của tổng trường + khoát, trừ cho nhau, khai căn, được hiệu trường - khoát:

$$\begin{aligned}
(5a+2b+c)^2 - 4\left(6a^2+4ab+2ac\right) &= (3m+2n)^2 - 4\left[m^2+(m+n)^2\right] \\
\iff a^2+4b^2+c^2+4ab+2ac+4bc &= m^2+4mn \\
\iff (a+2b+c)^2 = m^2+4mn &\iff a+2b+c = \sqrt{m^2+4mn}
\end{aligned}$$

Lấy tổng trường + khoát trừ đi hiệu trường - khoát, chia đôi, được khoát, lấy khoát chia đôi, là cạnh huyền.

$$\begin{cases} 5a+2b+c = 3m+2n \\ a+2b+c = \sqrt{m^2+4mn} \end{cases} \Rightarrow a = \frac{3m+2n-\sqrt{m^2+4mn}}{4}$$

Lấy tổng huyền + câu, trừ đi cạnh huyền, còn lại là cạnh câu:

$$c = (a+c) - a = m - \frac{3m+2n-\sqrt{m^2+4mn}}{4} = \frac{m-2n+\sqrt{m^2+4mn}}{4}.$$

Ở tổng huyền + (cổ - câu) trừ đi huyền, còn lại là hiệu cổ - câu:

$$\begin{aligned}
b-c &= (a+(b-c)) - a \\
&= n - \frac{3m+2n-\sqrt{m^2+4mn}}{4} = \frac{2n-3m+\sqrt{m^2+4mn}}{4}.
\end{aligned}$$

Lấy cạnh câu cộng với hiệu cổ - câu, được cạnh cổ.

$$\begin{aligned}
b &= (b-c) + c = \\
&= \frac{2n-3m+\sqrt{m^2+4mn}}{4} + \frac{m-2n+\sqrt{m^2+4mn}}{4} = \frac{\sqrt{m^2+4mn}-m}{2}.
\end{aligned}$$

*Nhận xét.* Nguyễn Hữu Thận đã nêu phương pháp trường phương tích giải hệ

$$\begin{cases} a+c=m \\ a+(b-c)=n \\ a^2=b^2+c^2 \end{cases}$$

**Bài toán 24 (Bài 2.2.56 - Trang 66).** *Hữu cổ huyền hòa, hữu huyền dữ câu cổ hòa chi hiệu, cầu câu cổ huyền.* Có tổng huyền + cổ và hiệu (cổ + câu) - huyền. Tìm câu, cổ, huyền. Biết $$a+b=m$$, $$(b+c)-a=n$$. Tìm $$a, b, c$$.

*Lời giải (Trang 66).* Bình phương tổng huyền + cổ, được thừa số thứ nhất:

$$m^2 = (a+b)^2 = a^2+2ab+b^2.$$

Lấy tổng huyền + cổ cộng với hiệu (cổ + câu) - huyền, được kết quả là tổng hai lần cổ + câu, nhân với tổng huyền + cổ, là thừa số thứ hai:

$$\begin{aligned}
m+n &= (a+b) + (b+c-a) = 2b+c \\
&\Rightarrow (2b+c)(a+b) = (m+n)m.
\end{aligned}$$

Hai thừa số trừ cho nhau, được kết quả là trường phương tích:

$$\begin{aligned}
&\Rightarrow (2b+c)(a+b) - (a+b)^2 = (m+n)m - m^2 \\
&\iff 2ab+2b^2+ac+bc - \left(a^2+2ab+b^2\right) = mn \\
&\iff ac+bc+b^2-a^2 = mn \\
&\iff ac+bc-c^2 = mn
\end{aligned}$$

Coi tổng huyền + cổ là tổng trường + khoát, dựa theo phép "đại dụng trường phương tích", có tổng trường + khoát, tìm hiệu trường - khoát, dùng các công thức của trường, khoát để tính toán. Trường phương tích nhân với 4, cùng với bình phương của tổng khoát + trường, trừ cho nhau, khai căn, được hiệu trường - khoát:

$$\begin{aligned}
(a+b)^2 - 4\left(ac+bc-c^2\right) &= m^2-4mn \\
\iff a^2+b^2+4c^2+2ab-4ac-4bc &= m^2-4mn \\
\iff (a+b-2c)^2 &= m^2-4mn \\
\iff a+b-2c &= \sqrt{m^2-4mn}.
\end{aligned}$$

Lấy tổng trường + khoát, trừ đi hiệu trường - khoát, chia đôi, được khoát, là câu:

$$\begin{cases} a+b=m \\ a+b-2c = \sqrt{m^2-4mn} \end{cases} \Rightarrow c = \frac{m-\sqrt{m^2-4mn}}{2}.$$

Ta có

$$a-b = c - ((b+c)-a) = \frac{m-\sqrt{m^2-4mn}}{2} - n = \frac{m-2n-\sqrt{m^2-4mn}}{2}.$$

Do $$a+b=m$$ nên lại lấy hiệu đó cộng với tổng huyền + cổ, chia đôi, là cạnh huyền và cạnh cổ:

$$\begin{cases}
a = \frac{(a+b)+(a-b)}{2} = \frac{m + \frac{m-2n-\sqrt{m^2-4mn}}{2}}{2} = \frac{3m-2n-\sqrt{m^2-4mn}}{4} \\
b = \frac{(a+b)-(a-b)}{2} = \frac{m - \frac{m-2n-\sqrt{m^2-4mn}}{2}}{2} = \frac{m+2n+\sqrt{m^2-4mn}}{4}.
\end{cases}$$

*Nhận xét.* Nguyễn Hữu Thận đã nêu phương pháp "trường phương tích" giải hệ phương trình bậc hai

$$\begin{cases} a+b=m \\ (b+c)-a=n \\ a^2=b^2+c^2 \end{cases}$$

**Bài toán 25 (Bài 2.2.57 - Trang 67).** *Hữu cổ huyền hòa, hữu huyền dữ câu cổ hiệu chi hiệu (nhất danh huyền hiệu hiệu), cầu câu cổ huyền.* Có tổng huyền + cổ, hiệu huyền - (cổ - câu) (gọi là huyền hiệu hiệu). Tìm câu, cổ, huyền. Biết $$a+b=m$$, $$a-(b-c)=n$$. Tìm $$a, b, c$$.

*Lời giải (Trang 67).* Bình phương tổng huyền + cổ, là số thứ nhất:

$$m^2 = (a+b)^2 = a^2+2ab+b^2.$$

Lấy tổng huyền + cổ cộng với hiệu huyền - (cổ - câu), được tổng 2 huyền + câu, bình phương, là số thứ hai:

$$(a+b) + (a-(b-c)) = m+n \iff (2a+c)^2 = 4a^2+4ac+c^2 = (m+n)^2.$$

Lấy hai số cộng cho nhau là trường phương tích:

$$m^2+(m+n)^2 = \left(a^2+2ab+b^2\right) + \left(4a^2+4ac+c^2\right) = 6a^2+2ab+4ac.$$

Nhân đôi tổng 2 huyền + câu, được 4 huyền + 2 câu, cộng với tổng huyền + cổ, là tổng trường + khoát:

$$\begin{aligned}
2(2a+c) + (a+b) &= 5a+b+2c \\
&\iff 2(m+n) + m = 5a+b+2c \\
&\iff 3m+2n = 5a+b+2c.
\end{aligned}$$

Dựa theo phép "đại dụng trường phương tích", có tổng trường + khoát, tìm hiệu trường - khoát, dùng các công thức của trường, khoát để tính toán.

Trường phương tích nhân với 4, cùng với bình phương của tổng trường + khoát, trừ cho nhau, khai căn, được hiệu trường - khoát:

$$\begin{aligned}
(5a+b+2c)^2 - 4\left(6a^2+2ab+4ac\right) &= (3m+2n)^2 - 4\left[m^2+(m+n)^2\right] \\
&\iff a^2+b^2+4c^2+2ab+4ac+4bc = m^2+4mn \\
&\iff (a+b+2c)^2 = m^2+4mn \\
&\iff a+b+2c = \sqrt{m^2+4mn}.
\end{aligned}$$

Lấy tổng trường + khoát, trừ đi hiệu trường - khoát, chia đôi, được "khoát pháp", lấy khoát chia đôi là cạnh huyền:

$$\begin{cases} 5a+b+2c = 3m+2n \\ a+b+2c = \sqrt{m^2+4mn} \end{cases} \Rightarrow a = \frac{3m+2n-\sqrt{m^2+4mn}}{4}$$

Trong tổng huyền + cổ trừ đi cạnh huyền, còn lại là cạnh cổ:

$$b = (a+b) - a = m - \frac{3m+2n-\sqrt{m^2+4mn}}{4} = \frac{m-2n+\sqrt{m^2+4mn}}{4}.$$

Lại lấy cạnh huyền trừ đi hiệu huyền - (cổ - câu), phần còn lại là hiệu cổ - câu:

$$b-c = a - (a-(b-c)) = \frac{3m+2n-\sqrt{m^2+4mn}}{4} - n = \frac{3m-2n-\sqrt{m^2+4mn}}{4}.$$

Lấy cạnh cổ trừ đi hiệu cổ - câu, phần còn lại là cạnh câu.

$$c = b - (b-c) = \frac{m-2n+\sqrt{m^2+4mn}}{4} - \frac{3m-2n-\sqrt{m^2+4mn}}{4} = \frac{\sqrt{m^2+4mn}-m}{2}.$$

*Nhận xét.* Nguyễn Hữu Thận đã nêu phương pháp "trường phương tích" giải hệ

$$\begin{cases} a+b=m \\ a-(b-c)=n \\ a^2=b^2+c^2. \end{cases}$$

**Bài toán 26 (Bài 2.2.58 - Trang 71).** *Hữu câu cổ hiệu, hữu huyền dữ câu cổ hòa chi hiệu (nhất danh huyền hòa hiệu) cầu câu cổ huyền.* Có hiệu cổ - câu, hiệu (câu + cổ) - huyền (gọi là huyền hòa hiệu). Tìm câu, cổ, huyền. Biết $$b-c=m$$, $$(b+c)-a=n$$. Tìm $$a, b, c$$.

*Lời giải (Trang 71).* Lấy hiệu (cổ + câu) - huyền, bình phương, chia đôi, là trường phương tích:

$$\frac{n^2}{2} = \frac{((b+c)-a)^2}{2} = \frac{b^2+c^2+a^2+2bc-2ab-2ac}{2} = a^2+bc-ab-ac.$$

Vì hiệu cổ - câu là hiệu trường - khoát, dựa theo phép "đại dụng trường phương tích", có tổng trường + khoát, tìm hiệu trường - khoát, dùng các công thức của trường, khoát để tính toán.

Trường phương tích nhân với 4, cộng với bình phương của hiệu trường - khoát, khai căn, được tổng trường + khoát:

$$\begin{aligned}
4\left(a^2+bc-ab-ac\right) + (b-c)^2 &= 2n^2+m^2 \\
&\iff 4a^2+b^2+c^2+2bc-4ac-4ab = m^2+2n^2 \\
&\iff (2a-b-c)^2 = m^2+2n^2 \\
&\iff 2a-b-c = \sqrt{m^2+2n^2}.
\end{aligned}$$

Lấy tổng trường + khoát, trừ đi hiệu trường - khoát, chia đôi, được "khoát pháp":

$$\begin{cases} 2a-b-c = \sqrt{m^2+2n^2} \\ b-c = m \end{cases} \Rightarrow a-b = \frac{\sqrt{m^2+2n^2}-m}{2}.$$

Vì khoát là hiệu của huyền - cổ, nên lấy khoát, cộng với hiệu (cổ + câu) - huyền, được cạnh câu:

$$c = (a-b) + ((b+c)-a) = \frac{\sqrt{m^2+2n^2}-m}{2} + n = \frac{\sqrt{m^2+2n^2}-m+2n}{2}.$$

Câu cộng với hiệu cổ - câu là cạnh cổ:

$$b = c + (b-c) = \frac{\sqrt{m^2+2n^2}-m+2n}{2} + m = \frac{\sqrt{m^2+2n^2}+m+2n}{2}.$$

Cạnh cổ cộng với hiệu huyền - cổ là cạnh huyền:

$$a = b + (a-b) = \frac{\sqrt{m^2+2n^2}+m+2n}{2} + \frac{\sqrt{m^2+2n^2}-m}{2} = \sqrt{m^2+2n^2} + n.$$

*Nhận xét.* Nguyễn Hữu Thận đã nêu phương pháp "trường phương tích" giải hệ

$$\begin{cases} b-c=m \\ (b+c)-a=n \\ a^2=b^2+c^2. \end{cases}$$

**Bài toán 27 (Bài 2.2.59 - Trang 72).** *Hữu câu huyền hiệu, hữu huyền dữ câu cổ hiệu chi hiệu (nhất danh huyền hiệu hiệu), cầu câu cổ huyền.* Có hiệu huyền - câu, hiệu huyền - (cổ - câu). Tìm câu, cổ, huyền. Biết $$a-c=m$$, $$a-(b-c)=n$$. Tìm $$a, b, c$$.

*Lời giải (Trang 72).* Lấy hiệu huyền - (cổ - câu) bình phương, làm số thứ nhất:

$$n^2 = (a-(b-c))^2.$$

Lấy hiệu huyền - câu cộng với hiệu huyền - (cổ - câu) bình phương, làm số thứ hai:

$$2a-b = (a-c) + (a-(b-c)) = m+n \Rightarrow (2a-b)^2 = (m+n)^2.$$

Lấy hai số trừ cho nhau, lại lấy nó trừ đi bình phương của huyền - câu, được kết quả, chia đôi, là trường phương tích:

$$\frac{(2a-b)^2 - (a-(b-c))^2 - (a-c)^2}{2} = \frac{(m+n)^2-n^2-m^2}{2} = mn.$$

Vì hiệu huyền - câu là hiệu trường - khoát, dựa theo phép "đại dụng trường phương tích", có hiệu trường - khoát, tìm tổng trường + khoát, dùng các công thức của trường, khoát để tính toán. Trường phương tích nhân với 4, cùng với bình phương của hiệu trường - khoát, cộng với nhau, khai căn, được tổng trường + khoát:

$$\begin{aligned}
4mn + m^2 &= 4\left\{ \left[ (2a-b)^2 - (a-(b-c))^2 - (a-c)^2 \right] : 2 \right\} + (a-c)^2 \\
&= 2\left(2a^2-2c^2-2ab+2bc\right) + \left(a^2-2ac+c^2\right) \\
&= 5a^2-3c^2-4ab+4bc-2ac = a^2+c^2+4\left(a^2-c^2\right)-4ab+4bc-2ac \\
&= a^2+c^2+4b^2-4ab+4bc-2ac = (2b+c-a)^2 \\
&\Rightarrow 2b+c-a = \sqrt{m^2+4mn}
\end{aligned}$$

Lấy hiệu trường - khoát cộng với tổng trường + khoát, chia đôi, được trường, là cạnh cổ:

$$b = \frac{(2b+c-a)+(a-c)}{2} = \frac{\sqrt{m^2+4mn}+m}{2}. \quad (2.2.9)$$

Lấy cổ cộng với huyền + (huyền - cổ), chia đôi, là cạnh huyền:

$$a = \frac{(2a-b)+b}{2} = \frac{(m+n)+\frac{\sqrt{m^2+4mn}+m}{2}}{2} = \frac{3m+2n+\sqrt{m^2+4mn}}{4}. \quad (2.2.10)$$

Lấy huyền trừ đi hiệu huyền - câu, là cạnh câu:

$$c = a - (a-c) = \frac{3m+2n+\sqrt{m^2+4mn}}{4} - m = \frac{2n-m+\sqrt{m^2+4mn}}{4}. \quad (2.2.11)$$

**Bài toán 28 (Ví dụ 2.2.8 - Trang 73).** Giả sử có hiệu huyền - câu là 9 xích, hiệu huyền - (cổ - câu) là 10 xích, hỏi các cạnh câu, cổ, huyền là bao nhiêu?

*Lời giải (Trang 73).* Lấy hiệu huyền - (cổ - câu) là 10 xích, bình phương, được 100 xích, là số thứ nhất:

$$a-(b-c) = 10 \Rightarrow (a-(b-c))^2 = 100.$$

Lại lấy hiệu huyền - câu là 9 xích, cộng với hiệu huyền - (cổ - câu) là 10 xích, được 19 xích, tức là tổng của huyền + (huyền - cổ), bình phương, được 361, là số thứ hai:

$$2a-b = (a-c) + (a-(b-c)) = 9+10 = 19 \Rightarrow (2a-b)^2 = 19^2 = 361.$$

Lấy hai số trừ cho nhau, còn 261:

$$\begin{aligned}
2a^2+b^2-2ac-2ab+2bc &= 4a^2-4ab+b^2 - \left(a^2+b^2+c^2-2ab+2ac-2bc\right) \\
&= (2a-b)^2 - (a-(b-c))^2 = 361 - 100 = 261.
\end{aligned}$$

Lại lấy 261 trừ đi bình phương của hiệu huyền - câu, 9 xích, là 81 xích, còn 180 xích, chia đôi, được 90 xích, là trường phương tích:

$$\begin{aligned}
&2a^2-2c^2-2ab+2bc = (2a-b)^2 - (a-(b-c))^2 - (a-c)^2 = 361 - 100 - 81 = 180. \\
&\Rightarrow \left[ (2a-b)^2 - (a-(b-c))^2 - (a-c)^2 \right] : 2 = (361-100-81) : 2 = 90.
\end{aligned}$$

Vì hiệu cổ - câu, 9 xích, là hiệu trường - khoát, thay hai hiệu này cho nhau để lập phép tính.

Lấy 4 nhân trường phương tích, được 360 xích, cộng với bình phương của hiệu cổ - câu, 9 xích, là 81 xích, được 441 xích, khai căn, được 21 xích, là tổng trường + khoát:

$$\begin{aligned}
&4\left\{ \left[ (2a-b)^2 - (a-(b-c))^2 - (a-c)^2 \right] : 2 \right\} + (a-c)^2 \\
&= 2\left(2a^2-2c^2-2ab+2bc\right) + \left(a^2-2ac+c^2\right) \\
&= 5a^2-3c^2-4ab+4bc-2ac = a^2+c^2+4\left(a^2-c^2\right)-4ab+4bc-2ac \\
&= a^2+c^2+4b^2-4ab+4bc-2ac = (2b+c-a)^2.
\end{aligned}$$

Suy ra $$(2b+c-a)^2 = 4 \times 90 + 9^2 = 441$$ hay $$2b+c-a = 21$$. Tổng trường + khoát cộng với hiệu trường - khoát, 9 xích, được 30 xích, chia đôi, được trường là 15 xích, là cạnh cổ:

$$b = \frac{(2b+c-a)+(a-c)}{2} = \frac{21+9}{2} = 15.$$

Cổ cộng với tổng huyền + (huyền - cổ), 19 xích, được 34 xích, chia đôi, được 17 xích, là cạnh huyền: $$a = \frac{b+(2a-b)}{2} = \frac{15+19}{2} = 17$$. Lấy cạnh huyền trừ đi hiệu huyền - câu, 9 xích, còn lại 8 xích là cạnh câu:

$$c = a - (a-c) = 17 - 9 = 8.$$

*Nhận xét.* Có thể thay $$a-c = m = 9$$, $$a-(b-c) = n = 10$$ vào các công thức (2.2.9)–(2.2.11) để tính:

$$\begin{aligned}
b &= \frac{\sqrt{m^2+4mn}+m}{2} = \frac{\sqrt{9^2+4\times 9\times 10}+9}{2} = \frac{21+9}{2} = 15. \\
a &= \frac{3m+2n+\sqrt{m^2+4mn}}{4} = \frac{3\times 9+2\times 10+21}{4} = 17. \\
c &= \frac{2n-m+\sqrt{m^2+4mn}}{4} = \frac{2\times 10-9+21}{4} = 8.
\end{aligned}$$

*Nhận xét.* Nguyễn Hữu Thận đã trình bày phương pháp trường phương tích giải hệ phương trình

$$\begin{cases} a-c=m \\ a-(b-c)=n \\ a^2=b^2+c^2. \end{cases}$$

**Bài toán 29 (Bài toán 2.2.60 - Trang 75).** *Hữu cổ huyền hiệu, hữu huyền dữ câu cổ hiệu chi hòa (nhất danh huyền hiệu hòa), cầu câu cổ huyền.* Có hiệu huyền - cổ, tổng huyền + (cổ - câu). Tìm câu cổ huyền. Biết $$a-b=m$$, $$a+(b-c)=n$$. Tìm $$a, b, c$$.

*Lời giải (Trang 75).* Lấy tổng (cổ - câu) + huyền trừ đi hiệu huyền - cổ, bình phương, được số thứ nhất:

$$(2b-c)^2 = (a+(b-c)) - (a-b) = (n-m)^2 \quad \text{(tức } 2b-c = n-m \text{)}.$$

Lại lấy tổng (cổ - câu) + huyền, bình phương, được số thứ hai:

$$(a+(b-c))^2 = n^2.$$

Lấy hai số có được từ phép bình phương, trừ cho nhau:

$$(a+(b-c))^2 - (2b-c)^2 = n^2 - (n-m)^2.$$

Lấy bình phương của tổng (cổ - câu) + cổ trừ đi hiệu vừa tìm được, được kết quả là trường phương tích:

$$(2b-c)^2 - \left[(a+(b-c))^2 - (2b-c)^2\right] = 2(n-m)^2 - n^2 = n^2 - 4mn + 2m^2.$$

Lấy tổng (cổ - câu) + cổ, nhân đôi, trừ đi hiệu huyền - cổ, được kết quả là tổng trường + khoát:

$$5b-a-2c = 2(2b-c) - (a-b) = 2(n-m) - m = 2n - 3m.$$

Dựa theo phép đại dụng trường phương tích, có tổng trường + khoát, tìm hiệu trường - khoát, dùng các công thức của trường, khoát để tính toán. Trường phương tích nhân với 4, cùng với bình phương của tổng, trừ cho nhau, được kết quả khai căn, được hiệu trường - khoát:

$$(2b-c)^2 - \left[(a+(b-c))^2 - (2b-c)^2\right] = 7b^2 - a^2 + c^2 - 6bc - 2ab + 2ac.$$

Vì

$$(5b-a-2c)^2 - 4\left(7b^2-a^2+c^2-6bc-2ab+2ac\right) = (b+2c-a)^2$$

nên

$$(2c+b-a)^2 = (2n-3m)^2 - 4\left(n^2-4mn+2m^2\right) = m^2+4mn.$$

Suy ra

$$2c+b-a = \sqrt{m^2+4mn}.$$

Lấy tổng trường + khoát, trừ đi hiệu trường - khoát, chia đôi, được khoát pháp:

$$2(b-c) = \frac{(5b-a-2c) - (2c+b-a)}{2} = \frac{2n-3m-\sqrt{m^2+4mn}}{2}.$$

Lấy khoát chia đôi là hiệu cổ - câu:

$$b-c = \frac{2n-3m-\sqrt{m^2+4mn}}{4}.$$

Lấy tổng huyền + (cổ - câu), trừ đi hiệu cổ - câu, được cạnh huyền:

$$a = (a+(b-c)) - (b-c) = n - \frac{2n-3m-\sqrt{m^2+4mn}}{4} = \frac{2n+3m+\sqrt{m^2+4mn}}{4}. \quad (2.2.12)$$

Lấy cạnh huyền trừ đi hiệu huyền - cổ, được cạnh cổ:

$$b = a - (a-b) = \frac{2n+3m+\sqrt{m^2+4mn}}{4} - m = \frac{2n-m+\sqrt{m^2+4mn}}{4}. \quad (2.2.13)$$

Lấy cạnh cổ trừ đi hiệu cổ - câu, là cạnh câu:

$$c = b - (b-c) = \frac{2n-m+\sqrt{m^2+4mn}}{4} - \frac{2n-3m-\sqrt{m^2+4mn}}{4} = \frac{m+\sqrt{m^2+4mn}}{2}. \quad (2.2.14)$$

**Bài toán 30 (Ví dụ 2.2.9 - Trang 76).** Giả sử có hiệu huyền - cổ là 2 xích, có tổng (cổ - câu) + huyền, là 24 xích. Hỏi các cạnh câu, cổ, huyền là bao nhiêu?

*Lời giải (Trang 76–78).* Lấy tổng (cổ - câu) + huyền là 24 xích trừ đi hiệu huyền - cổ là 2 xích, được 22 xích, tức là tổng (cổ - câu) + cổ, bình phương, được 484 xích:

$$a-b=2, \quad a+(b-c)=24 \Rightarrow 2b-c = (a+(b-c)) - (a-b) = 22 \Rightarrow (2b-c)^2 = 484.$$

Lại lấy tổng (cổ - câu) + huyền, 24 xích, bình phương, được 576 xích:

$$(a+(b-c))^2 = 24^2 = 576.$$

Lấy hai kết quả trên trừ cho nhau, được 92 xích:

$$(a+(b-c))^2 - (2b-c)^2 = 576 - 484 = 92.$$

Lấy bình phương của tổng (cổ - câu) + cổ trừ đi 92, được 392 xích, là trường phương tích:

$$(2b-c)^2 - \left[(a+(b-c))^2 - (2b-c)^2\right] = 484 - 92 = 392.$$

Lấy tổng (cổ - câu) + cổ, 22 xích, nhân đôi, được 44 xích, trừ đi hiệu (huyền - cổ), 2 xích, còn 42 xích, là tổng trường + khoát:

$$5b-a-2c = 2(2b-c) - (a-b) = 2 \times 22 - 2 = 42.$$

Dựa theo quy tắc, lấy 4 nhân trường phương tích, được 1568 xích, cùng với bình phương của (trường + khoát), là 1764 xích, trừ cho nhau, còn 196 xích, khai căn, được 14 xích, là hiệu trường - khoát:

$$(2b-c)^2 - \left[(a+(b-c))^2 - (2b-c)^2\right] = 7b^2-a^2+c^2-6bc-2ab+2ac.$$

Vì

$$(5b-a-2c)^2 - 4\left(7b^2-a^2+c^2-6bc-2ab+2ac\right) = (b+2c-a)^2$$

nên $$(2c+b-a)^2 = 42^2 - 4 \times 392 = 196$$. Suy ra $$2c+b-a = 14$$.

Lấy tổng trường + khoát 42 xích, trừ đi hiệu 14 xích, còn 28 xích, chia đôi, được 14 xích, là khoát. Lấy khoát 14 xích, chia đôi, được 7 xích, là hiệu cổ - câu:

$$b-c = \frac{\frac{(5b-a-2c)-(2c+b-a)}{2}}{2} = \frac{\frac{42-14}{2}}{2} = 7.$$

Lấy tổng (cổ - câu) + huyền, 24 xích, trừ đi hiệu (cổ - câu), 7 xích, còn 17 xích, là cạnh huyền:

$$a = (a+(b-c)) - (b-c) = 24 - 7 = 17.$$

Lấy cạnh huyền trừ đi hiệu huyền - cổ, 2 xích, còn 15 xích, là cạnh cổ:

$$b = a - (a-b) = 17 - 2 = 15.$$

Lấy cạnh cổ trừ đi hiệu cổ - câu, 7 xích, còn 8 xích, là cạnh câu:

$$c = b - (b-c) = 15 - 7 = 8.$$

*Nhận xét.* Có thể tính trực tiếp theo công thức (2.2.12)–(2.2.14) với $$a-b=m=2$$, $$a+(b-c)=n=24$$ như sau:

$$\begin{aligned}
a &= \frac{2n+3m+\sqrt{m^2+4mn}}{4} = \frac{2\times 24+3\times 2+\sqrt{2^2+4\times 2\times 24}}{4} = \frac{48+6+14}{4} = 17 \\
b &= \frac{2n-m+\sqrt{m^2+4mn}}{4} = \frac{2\times 24-2+\sqrt{2^2+4\times 2\times 24}}{4} = \frac{48-2+14}{4} = 15 \\
c &= \frac{m+\sqrt{m^2+4mn}}{2} = \frac{2+14}{2} = 8.
\end{aligned}$$

*Nhận xét.* Nguyễn Hữu Thận đã nêu phương pháp trường phương tích giải hệ

$$\begin{cases} a-b=m \\ a+(b-c)=n \\ a^2=b^2+c^2. \end{cases}$$

**Tiểu kết.** Nguyễn Hữu Thận đã giải 60 bài toán nhờ sử dụng Định lí Pythagoras. Một số bài toán đã có trong các sách toán Trung Hoa. Thí dụ, các bài toán cơ bản 2.1.1, 2.1.3, 2.1.5, 2.1.6 và các bài 2.2.2, 2.2.3, 2.2.4, 2.2.5, 2.2.6 đã có trong Chương 9 của [1]. Rất có thể trong số 60 bài toán nêu trên đã có trong các sách Trung Hoa (xem [11, trang 294]). Tuy nhiên, công sức của Nguyễn Hữu Thận là đáng kể: Ông đã sắp xếp các bài toán theo thứ tự khó dần, cuối cùng là các bài toán khó (ngay cả với giáo viên và học sinh ngày nay). Dưới đây là bảng sắp xếp 60 bài toán đã trình bày ở trên.

| Bài số | Biết | Tìm | Bài số | Biết | Tìm |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **2.2.1** | $$c, a+b=m$$ | $$a, b$$ | **2.2.31** | $$a+b+c=m, a+b=n$$ | $$a, b, c$$ |
| **2.2.2** | $$b, a+c=m$$ | $$a, c$$ | **2.2.32** | $$a+c=m, a+b+c=n$$ | $$a, b, c$$ |
| **2.2.3** | $$c, a-b=m$$ | $$a, b$$ | **2.2.33** | $$a+b=m, a+(b-c)=n$$ | $$a, b, c$$ |
| **2.2.4** | $$b, a-c=m$$ | $$a, c$$ | **2.2.34** | $$a+c=m, a-(b-c)=n$$ | $$a, b, c$$ |
| **2.2.5** | $$a, b+c=m$$ | $$b, c$$ | **2.2.35** | $$a-b=m, (b+c)-a=n$$ | $$a, b, c$$ |
| **2.2.6** | $$a, b-c=m$$ | $$b, c$$ | **2.2.36** | $$a-c=m, (b+c)-a=n$$ | $$a, b, c$$ |
| **2.2.7** | $$a+c=m, a+b=n$$ | $$a, b, c$$ | **2.2.37** | $$a-c=m, a+(b-c)=n$$ | $$a, b, c$$ |
| **2.2.8** | $$c+b=m, c+a=n$$ | $$a, b, c$$ | **2.2.38** | $$a-b=m, a-(b-c)=n$$ | $$a, b, c$$ |
| **2.2.9** | $$c+b=m, b+a=n$$ | $$a, b, c$$ | **2.2.39** | $$b+c=m, (b+c)-a=n$$ | $$a, b, c$$ |
| **2.2.10** | $$a+b=m, a-c=n$$ | $$a, b, c$$ | **2.2.40** | $$b-c=m, a-(b-c)=n$$ | $$a, b, c$$ |
| **2.2.11** | $$a+b=m, b-c=n$$ | $$a, b, c$$ | **2.2.41** | $$b+c=m, a+b+c=n$$ | $$a, b, c$$ |
| **2.2.12** | $$a+c=m, a-b=n$$ | $$a, b, c$$ | **2.2.42** | $$b-c=m, a+(b-c)=n$$ | $$a, b, c$$ |
| **2.2.13** | $$a+c=m, b-c=n$$ | $$a, b, c$$ | **2.2.43** | $$(b+c)-a=m, a-(b-c)=n$$ | $$a, b, c$$ |
| **2.2.14** | $$b+c=m, a-b=n$$ | $$a, b, c$$ | **2.2.44** | $$b+c-a=m, a+(b-c)=n$$ | $$a, b, c$$ |
| **2.2.15** | $$b+c=m, a-c=n$$ | $$a, b, c$$ | **2.2.45** | $$a+b+c=m, a+(b-c)=n$$ | $$a, b, c$$ |
| **2.2.16** | $$a-c=m, a-b=n$$ | $$a, b, c$$ | **2.2.46** | $$a+b+c=m, a-(b-c)=n$$ | $$a, b, c$$ |
| **2.2.17** | $$b-c=m, a-b=n$$ | $$a, b, c$$ | **2.2.47** | $$a+(b-c)=m, a-(b-c)=n$$ | $$a, b, c$$ |
| **2.2.18** | $$b-c=m, a-c=n$$ | $$a, b, c$$ | **2.2.48** | $$a+b+c=m, (b+c)-a=n$$ | $$a, b, c$$ |
| **2.2.19** | $$a=m, a+b+c=n$$ | $$b, c$$ | **2.2.49** | $$b-c=m, a+b+c=n$$ | $$a, b, c$$ |
| **2.2.20** | $$a=m, a+(b-c)=n$$ | $$b, c$$ | **2.2.50** | $$a-c=n, a+b+c=m$$ | $$a, b, c$$ |
| **2.2.21** | $$a=m, (c+b)-a=n$$ | $$b, c$$ | **2.2.51** | $$a-b=n, a+b+c=m$$ | $$a, b, c$$ |
| **2.2.22** | $$a=m, a-(b-c)=n$$ | $$b, c$$ | **2.2.52** | $$b+c=m, a-(b-c)=n$$ | $$a, b, c$$ |
| **2.2.23** | $$b=m, a+b+c=n$$ | $$a, b$$ | **2.2.53** | $$b+c=m, a+(b-c)=n$$ | $$a, b, c$$ |
| **2.2.24** | $$b=m, a+(b-c)=n$$ | $$a, c$$ | **2.2.54** | $$a+c=m, (b+c)-a=n$$ | $$a, b, c$$ |
| **2.2.25** | $$b=m, (b+c)-a=n$$ | $$a, c$$ | **2.2.55** | $$a+c=m, a+(b-c)=n$$ | $$a, b, c$$ |
| **2.2.26** | $$b=m, a-(b-c)=n$$ | $$a, c$$ | **2.2.56** | $$a+b=m, (b+c)-a=n$$ | $$a, b, c$$ |
| **2.2.27** | $$c=m, a+b+c=n$$ | $$a, b$$ | **2.2.57** | $$a+b=m, a-(b-c)=n$$ | $$a, b, c$$ |
| **2.2.28** | $$c=m, a+(b-c)=n$$ | $$a, b$$ | **2.2.58** | $$b-c=m, (b+c)-a=n$$ | $$a, b, c$$ |
| **2.2.29** | $$c=m, (b+c)-a=n$$ | $$a, b$$ | **2.2.59** | $$a-c=m, a-(b-c)=n$$ | $$a, b, c$$ |
| **2.2.30** | $$c=m, a-(b-c)=n$$ | $$a, b$$ | **2.2.60** | $$a-b=m, a+(b-c)=n$$ | $$a, b, c$$ |

## 3. Một số vấn đề khác

Ngoài các bài toán cơ bản và 60 bài toán giải tam giác vuông đã nêu trong mục 2, trong [2], Nguyễn Hữu Thận còn trình bày một số bài toán khác liên quan đến tam giác vuông.

1. **Tam giác vuông đồng dạng:** Nguyễn Hữu Thận coi tam giác vuông Pythagoras $$(3, 4, 5)$$ là chính, gọi là *chính câu cổ*. Dựa vào chính câu cổ và sử dụng hệ số đồng dạng, Nguyễn Hữu Thận đã giải 13 bài toán về tam giác vuông đồng dạng. Chi tiết hơn xem [2], [5].
2. **Sử dụng định lí Pythagoras trong tính diện tích:** Định lí Pythagoras được Nguyễn Hữu Thận sử dụng để giải quyết các bài toán tính diện tích hình chữ nhật hoặc tam giác vuông nhờ giải hệ phương trình bậc hai bằng phương pháp Trường phương tích. Chi tiết đã được trình bày trong bài này và [8].
3. **Định lí Heron:** Trong *Ý Trai toán pháp nhất đắc lục*, Nguyễn Hữu Thận đã phát biểu và áp dụng Định lí Heron như hệ quả của Định lí Pythagoras (xem [6]).
4. **Tính gần đúng số $$\pi$$:** Nguyễn Hữu Thận là một ngôi sao sáng trên bầu trời toán học Việt Nam. Ông là người Việt Nam đầu tiên biết tính gần đúng số $$\pi$$ và $$\sqrt{2}$$ đến 8 chữ số. Thậm chí sau Ông cũng không ai đạt được trình độ này. Chi tiết hơn xem [7].

**Kết luận.** Trong *Ý Trai toán pháp nhất đắc lục*, Nguyễn Hữu Thận đã hướng dẫn sử dụng định lí Pythagoras khá chi tiết và tỉ mỉ, mang tính sư phạm cao. So với [1] thì nội dung phần này trong [2] chi tiết hơn, thậm chí vượt trội hơn cả so với các sách toán Hán Nôm viết sau [2] (xem, thí dụ [3]).

Ngoài ra, Ông còn sử dụng định lí Pythagoras trong phát biểu và áp dụng Định lí Heron, trong các bài toán tính diện tích, tính các yếu tố trong tam giác nhờ chính câu cổ và tỉ số đồng dạng, và tính gần đúng số $$\pi$$ đến 8 chữ số. Những dạng toán này được trình bày trong các bài báo [5], [7], [8].

Nhà toán học Ý Trai Nguyễn Hữu Thận và cuốn sách *Ý Trai toán pháp nhất đắc lục* đã được sơ lược giới thiệu trong [9]. Văn bản và nội dung *Ý Trai toán pháp nhất đắc lục* đã được phân tích trong [10].

## Tài liệu

1. Liu Hui, *Cửu chương toán thuật* (九章算术, viết năm 263). Bản dịch và bình chú tiếng Anh: *The Nine Chapters On the Mathematical Art: Companion And Commentary* (Shen Kangshen, John N. Crossley, Anthony W.-C. Lun), Oxford University Press, USA, 2000; Bản dịch và bình chú tiếng Nga của E. I. Berezina, trong: *Nghiên cứu lịch sử toán học*, Tập X, Moscow, 1957, trang 423–584.
2. Nguyễn Hữu Thận (阮有慎), *Ý Trai toán pháp nhất đắc lục* (意算法一得, hoàn thành năm 1829), Thư viện Viện nghiên cứu Hán Nôm: A.1336; VHv.1184; A.982; A.1336/a. Đoàn Thị Lệ và Cung Thị Kim Thành dịch A.1336 và A.982 năm 2017.
3. Nguyễn Cẩn (阮瑾), *Bút toán chỉ nam* (算指南), Hà Nội, 1909, Thư viện Viện nghiên cứu Hán Nôm: A.1031.
4. Euclid, *Cơ sở của Hình học*, Nhà xuất bản Trí thức, 2016.
5. Đoàn Thị Lệ, Lê Thị Nhàn, Tạ Duy Phượng, Cung Thị Kim Thành, Phan Ánh Tuyết, *Chính câu cổ trong cuốn sách Ý Trai toán pháp nhất đắc lục*, Tạp chí Toán Tuổi thơ 2, số 224+225 (tháng 11-2021), trang 54–57.
6. Đoàn Thị Lệ, Tạ Duy Phượng, Cung Thị Kim Thành, Phan Ánh Tuyết, Mai Văn Thu, *Định lí Heron trong Ý Trai toán pháp nhất đắc lục*, Tạp chí Pi, Tập 5, số 11 (tháng 11-2021), trang 48–53.
7. Đoàn Thị Lệ, Tạ Duy Phượng, Cung Thị Kim Thành, Phan Ánh Tuyết, Mai Văn Thu, *Số Pi trong các sách toán Hán Nôm*, 6 trang (Bản thảo).
8. Đoàn Thị Lệ, Tạ Duy Phượng, Cung Thị Kim Thành, Phan Ánh Tuyết, Mai Văn Thu, *Phương pháp Trường phương tích giải các bài toán diện tích trong Ý Trai toán pháp nhất đắc lục*, 6 trang (Bản thảo đã hoàn thành).
9. Tạ Duy Phượng, Đoàn Thị Lệ, Cung Thị Kim Thành, Phan Ánh Tuyết, *Đôi nét về nhà toán học Việt Nam đầu thế kỉ XIX Ý Trai Nguyễn Hữu Thận và cuốn sách Ý Trai toán pháp nhất đắc lục của Ông*, Tạp chí Toán học và Tuổi trẻ, Số 481 (7/2017), trang 39–42.
10. Tạ Duy Phượng, Lê Thị Nhàn, Đoàn Thị Lệ, Cung Thị Kim Thành, Phan Ánh Tuyết, *Về văn bản và nội dung cuốn sách toán Ý Trai toán pháp nhất đắc lục (意算法一得) của Nguyễn Hữu Thận*, in trong *Thông báo Hán Nôm học 2016*, Nhà xuất bản Thế giới, Hà Nội, 2017, trang 456–466.
11. Jean-Claude Martzloff, *History of Chinese Mathematics*, Springer-Verlag, Berlin, 1997, 2006.
12. Uta C. Merzbach and Carl B. Boyer, *A History of Mathematics*, Third edition, John Wiley & Sons, Inc., Hoboken, New Jersey, 2011.
