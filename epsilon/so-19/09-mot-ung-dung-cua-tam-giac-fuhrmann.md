---
layout: epsilon_article
issue_slug: "so-19"
slug: "09-mot-ung-dung-cua-tam-giac-fuhrmann"
section: "Hình học"
title: "Một ứng dụng của tam giác Fuhrmann"
author: "Trần Quang Hùng"
pages: "56–59"
year: 2021
lang: vi
permalink: /epsilon/so-19/mot-ung-dung-cua-tam-giac-fuhrmann/
---

*Trần Quang Hùng, Hà Nội*

> **Tóm tắt.** Bài viết này ứng dụng tam giác Fuhrmann vào giải một kết quả hình học đẹp do chính tác giả tìm ra.

## 1. Mở đầu

Nếu tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. Các phân giác góc $$\angle A, \angle B, \angle C$$ cắt lại $$(O)$$ tại $$A', B', C'$$. Gọi $$F_a, F_b, F_c$$ lần lượt là đối xứng của $$A', B', C'$$ theo thứ tự qua các đường thẳng $$BC, CA, AB$$ thì tam giác $$F_aF_bF_c$$ gọi là *tam giác Fuhrmann* của tam giác $$ABC$$, xem [1]. Trong [1] cũng liệt kê nhiều tính chất quan trọng của tam giác Fuhrmann, đây là các kết quả đẹp có nhiều ứng dụng. Tuy nhiên trong [1] chưa đề cập đến điểm Lemoine của tam giác Fuhrmann. Trong bài viết này, tác giả sẽ sử dụng điểm Lemoine của tam giác Fuhrmann để giải một định lý khá thú vị mà chính tác giả bài viết này đề xuất.

Trong quá trình tìm hiểu về tâm đường tròn Euler của các tam giác tạo bởi tâm nội tiếp và các đỉnh của tam giác gốc, tác giả bài viết đã tìm ra định lý sau:

**Định lý 1.** Cho tam giác $$ABC$$ có tâm đường tròn nội tiếp là $$I$$. Gọi $$N_a, N_b, N_c$$ là tâm đường tròn Euler của các tam giác $$IBC, ICA, IAB$$. Gọi $$L^*$$ là điểm Lemoine của tam giác $$N_aN_bN_c$$. Gọi $$Ge$$ và $$Sch$$ là điểm Gergonne và điểm Schiffler của tam giác $$ABC$$. Khi đó ba điểm $$L^*, Ge, Sch$$ thẳng hàng.

![Hình minh họa Định lý 1](/public/epsilon/so-19/figures/fig09-1.svg)

**Chú ý.** Nếu đường tròn nội tiếp $$(I)$$ tiếp xúc với ba cạnh tam giác $$ABC$$ tại $$D, E, F$$ thì $$AD, BE, CF$$ đồng quy tại điểm Gergonne $$Ge$$ của tam giác $$ABC$$. Các đường thẳng Euler của các tam giác $$IBC, ICA, IAB$$ đồng quy tại điểm Schiffler $$Sch$$ của tam giác $$ABC$$.

Định lý 1 sẽ được chứng minh ở phần tiếp theo. Ở trong chứng minh này, tác giả sẽ sử dụng một số biến đổi trên tâm tỷ cự. Cách ký hiệu tâm tỷ cự được tác giả tham khảo trong [2]. Tuy nhiên việc áp dụng cách ký hiệu này vào thực hành giải toán hình học sơ cấp là phương pháp mà tác giả đã tự viết ra và lần đầu tiên thực hành giảng dạy cũng như giới thiệu với các giáo viên chuyên toán của Việt Nam ở Đà Lạt vào năm 2012, xem [4]. Tác giả cũng đã giảng dạy phương pháp biến đổi này cho các khóa học sinh chuyên toán KHTN từ năm 2011 đến năm 2016.

## 2. Chứng minh Định lý 1

Các dữ liệu trong phần này như tọa độ tỷ cự của các đỉnh tam giác Fuhrmann, tỷ lệ cạnh của tam giác Fuhrmann chúng tôi tham khảo [1]. Còn dữ liệu về tọa độ tỷ cự của điểm Gergonne và điểm Schiffler chúng tôi tham khảo [3].

**Chứng minh Định lý 1.** Theo tính chất quen thuộc của tâm đường tròn Euler thì $$N_aN_bN_c$$ chính là vị tự của tam giác Fuhrmann $$F_aF_bF_c$$ với tâm $$I$$ tỷ số $$\frac{1}{2}$$. Từ đó điểm Lemoine $$L^*$$ của tam giác $$N_aN_bN_c$$ là trung điểm của $$IL$$ trong đó $$L$$ là điểm Lemoine của $$F_aF_bF_c$$. Tọa độ tỷ cự của các đỉnh tam giác Fuhrmann là

$$\begin{aligned}
F_a &= \left(a^2, -a^2 + c^2 + bc, -a^2 + b^2 + bc\right), \\
F_b &= \left(-b^2 + c^2 + ac, b^2, a^2 - b^2 + ac\right), \\
F_c &= \left(b^2 - c^2 + ab, a^2 - c^2 + ab, c^2\right).
\end{aligned}$$

Các cạnh tam giác Fuhrmann có tỷ lệ như sau:

$$(f_a, f_b, f_c) \sim \left(\sqrt{a(p-a)}, \sqrt{b(p-b)}, \sqrt{c(p-c)}\right).$$

Từ đó điểm Lemoine $$L$$ của tam giác Fuhrmann có tọa độ tỷ cự thuần nhất là

$$L = \frac{f_a^2 \cdot F_a + f_b^2 \cdot F_b + f_c^2 \cdot F_c}{f_a^2 + f_b^2 + f_c^2} = \left(\frac{-a^3 + b^3 + c^3 - b^2c - c^2b - 2abc}{(a + b + c)(a^2 + b^2 + c^2 - 2ab - 2bc - 2ca)}, \dots, \dots\right).$$

Tâm nội tiếp $$I$$ của tam giác $$ABC$$ có tọa độ tỷ cự thuần nhất là

$$I = \left(\frac{a}{a+b+c}, \frac{b}{a+b+c}, \frac{c}{a+b+c}\right).$$

Vậy trung điểm $$L^*$$ của $$IL$$ có tọa độ tỷ cự là

$$L^* = \frac{I + L}{2} \sim \left(b^3 + c^3 + a(b^2 + c^2) - (2a^2 + bc)(b + c) - 4abc, \dots, \dots\right).$$

Điểm Gergonne có tọa độ tỷ cự

$$Ge\left(\frac{1}{b+c-a}, \frac{1}{c+a-b}, \frac{1}{a+b-c}\right)$$

và điểm Schiffler có tọa độ tỷ cự là

$$Sch\left(\frac{a}{-b^3 - c^3 + (a^2 + bc)(b + c)}, \frac{b}{-c^3 - a^3 + (b^2 + ca)(c + a)}, \frac{c}{-a^3 - b^3 + (c^2 + ab)(a + b)}\right).$$

Từ đó dễ thấy,

$$\det \begin{pmatrix} Ge \\ Sch \\ L^* \end{pmatrix} = 0$$

hay $$L^*, Ge, Sch$$ thẳng hàng. Chúng tôi kết thúc chứng minh.

## 3. Lời kết

Bài toán này là một bài toán có phát biểu khá thách thức với các học sinh giỏi toán hình học sơ cấp, tuy nhiên việc sử dụng hệ tọa độ tỷ cự đã giúp cho việc giải bài toán trên trở nên nhanh chóng. Đây là một kết quả đẹp, có ý nghĩa, khi mà các bài toán liên quan đến điểm Lemoine của tam giác Fuhrmann còn khá hạn chế, như chúng tôi đã đề cập, điểm Lemoine của tam giác Fuhrmann không được liệt kê trong [1].

Trong thời gian gần đây có một trào lưu xoáy quanh khai thác một bài toán hình học cụ thể. Do vậy bài viết mới này tôi thử xin giới thiệu một kết quả đẹp và mới (với những cái đã biết trong hình học sơ cấp) chứ không bắt nguồn từ bài toán cụ thể nào.

Ở bài viết đầu tiên trong năm mới, tác giả cũng có nhiều suy nghĩ, trăn trở về những bài toán hình học sơ cấp, đặc biệt xuất hiện ở Việt Nam gần đây. Tuy nhiên những suy nghĩ bộn bề đó nhanh chóng được thế chỗ bởi những bài toán hình học đẹp mà một người học trò cũ của tác giả khóa K48 chuyên KHTN đã giúp tác giả biên tập. Người đã luôn đồng hành, giúp đỡ tác giả một cách âm thầm và miệt mài nhất trong những năm tác giả dạy khóa K48 ở chuyên KHTN. Đặc biệt trong năm đó, chuyên đề biến đổi tâm tỷ cự đã được tác giả sử dụng một cách sâu sắc nhất và ở một tầm mới. Sau đó trở đi, tác giả hầu như đã không dạy chuyên đề này cho các học sinh chuyên toán vì những gì đẹp nhất, tác giả đã gửi gắm vào năm cuối cùng đó. Tác giả xin cảm ơn em Nguyễn Ngọc Chi Lan, người học trò cũ cần mẫn và âm thầm, người đã giúp tác giả nhiệt tình trong những năm tác giả miệt mài tìm những bài toán mới ở thời điểm đó.

## Tài liệu

- [1] Weisstein, Eric W. "Fuhrmann Triangle." *From MathWorld–A Wolfram Web Resource*. [https://mathworld.wolfram.com/FuhrmannTriangle.html](https://mathworld.wolfram.com/FuhrmannTriangle.html)
- [2] P. Yiu, *Introduction to the Geometry of the Triangle*, Florida Atlantic University Lecture Notes, 2001; with corrections, 2013, available at [http://math.fau.edu/Yiu/Geometry.html](http://math.fau.edu/Yiu/Geometry.html).
- [3] C. Kimberling, *Encyclopedia of Triangle Centers*, [http://faculty.evansville.edu/ck6/encyclopedia/ETC.html](http://faculty.evansville.edu/ck6/encyclopedia/ETC.html).
- [4] Bộ giáo dục, *Tài liệu bồi dưỡng giáo viên chuyên Toán THPT*, trường hè, Đà Lạt năm 2012.
