---
layout: epsilon_article
issue_slug: "so-15"
slug: "14-mot-mo-rong-cua-dinh-ly-feuerbach-trong-truong-hop-tam-giac-vuong"
section: "Hình học"
title: "Một mở rộng của định lý Feuerbach trong trường hợp tam giác vuông"
author: "Trần Quang Hùng"
pages: "149–153"
year: 2019
lang: vi
permalink: /epsilon/so-15/mot-mo-rong-cua-dinh-ly-feuerbach-trong-truong-hop-tam-giac-vuong/
---

*Trần Quang Hùng, Hà Nội*

**Tóm tắt.** Định lý Feuerbach trong trường hợp đặc biệt khi tam giác vuông cũng là một bài toán tiếp xúc khá thú vị. Hiển nhiên định lý Feuerbach trên một tam giác bất kỳ là một mở rộng cho định lý Feuerbach trên tam giác vuông. Bài viết này sẽ nêu ra một hướng mở rộng khác cho định lý Feuerbach trên tam giác vuông. Chúng tôi cũng sẽ chứng minh mở rộng này một cách thuần túy hình học. Toàn bộ bài viết này tham khảo trong [3].

## 1. Mở đầu

Định lý Feuerbach [1, 2] là một kết quả nổi tiếng của hình học phẳng và có thể coi là định lý kinh điển nhất về hai đường tròn tiếp xúc nhau trong tam giác.

**Định lý 1 (Feuerbach 1882 [1]).** Trong một tam giác không đều thì đường tròn chín điểm tiếp xúc trong với đường tròn nội tiếp.

![Định lý Feuerbach: Đường tròn chín điểm tiếp xúc trong với đường tròn nội tiếp](/public/epsilon/so-15/figures/fig14-1.svg)

Khi áp dụng định lý 1 vào tam giác vuông, ta có một cách nhìn thú vị như sau:

**Định lý 2 (Định lý Feuerbach trên tam giác vuông).** Cho tam giác $$ABC$$ vuông tại $$A$$. $$E, F$$ lần lượt là trung điểm của các cạnh $$CA, AB$$ thì đường tròn ngoại tiếp tam giác $$AEF$$ tiếp xúc đường tròn nội tiếp tam giác $$ABC$$.

![Định lý Feuerbach trên tam giác vuông](/public/epsilon/so-15/figures/fig14-2.svg)

Sau đây, chúng ta đưa ra một cách dựng khác cho đường trung bình của một tam giác vuông như sau:

**Định lý 3 (Một cách dựng đường trung bình trong tam giác).** Cho tam giác vuông $$ABC$$ nội tiếp đường tròn $$(O)$$. Đường tròn nội tiếp $$(I)$$ của tam giác $$ABC$$ tiếp xúc với $$CA, AB$$ tại $$P, Q$$. $$AI$$ cắt $$(O)$$ tại $$K$$ khác $$A$$. Đường tròn $$(K)$$ đi qua $$P$$ và $$Q$$ cắt $$(O)$$ tại hai điểm $$M$$ và $$N$$. Thì đường thẳng $$MN$$ chứa đường trung bình ứng với $$A$$ của tam giác $$ABC$$.

![Cách dựng đường trung bình trong tam giác vuông](/public/epsilon/so-15/figures/fig14-3.svg)

Vậy nếu chúng ta có thể tổng quát hơn cách dựng đường trung bình ở trên và đồng thời kết hợp định lý 2, chúng ta sẽ thu được một bài toán tiếp xúc tổng quát hơn và đó chính là một mở rộng cho định lý 2 ra một tam giác bất kỳ:

**Định lý 4 (Trần Quang Hùng, mở rộng định lý 2).** Cho tam giác $$ABC$$ nội tiếp trong đường tròn $$(O)$$. Đường tròn nội tiếp $$(I)$$ tiếp xúc với các cạnh $$CA, AB$$ lần lượt tại $$P, Q$$. $$AI$$ cắt $$(O)$$ tại $$K$$ khác $$A$$. Đường tròn $$(K)$$ đi qua $$P$$ và $$Q$$ cắt $$(O)$$ tại hai điểm $$M$$ và $$N$$. $$MN$$ cắt $$CA, AB$$ lần lượt tại các điểm $$E, F$$. Khi đó đường tròn ngoại tiếp tam giác $$AEF$$ tiếp xúc với đường tròn $$(I)$$.

![Định lý 4: Mở rộng định lý Feuerbach trên tam giác bất kỳ](/public/epsilon/so-15/figures/fig14-4.svg)

Trong định lý 4 nếu tam giác $$ABC$$ vuông tại $$A$$, áp dụng cách dựng đường trung bình trong định lý 3 thì ta thu được định lý 2.

## 2. Chứng minh cho định lý mở rộng

*Chứng minh.* Gọi $$J$$ là tâm bàng tiếp ứng với đỉnh $$A$$ của tam giác $$ABC$$. $$H$$ là hình chiếu vuông góc của $$A$$ trên $$BC$$. $$KL$$ là đường kính của $$(O)$$. $$KL$$ cắt $$BC, MN$$ lần lượt tại các điểm $$S, T$$. $$AI$$ cắt $$PQ$$ tại $$R$$. Ta có các biến đổi độ dài như sau:

$$\begin{aligned}
ST \cdot KL &= KT \cdot KL - KS \cdot KL \\
&= KM^2 - KC^2 \\
&= KP^2 - KI^2 \\
&= KR^2 + RP^2 - KI^2 \\
&= (KR - KI) \cdot (KR + KI) + RI \cdot RA \\
&= RI \cdot (KR + KJ) + RI \cdot RA \\
&= RI \cdot (RJ + RA) = RI \cdot AJ.
\end{aligned}$$

![Chứng minh định lý mở rộng](/public/epsilon/so-15/figures/fig14-5.svg)

Từ biến đổi trên, ta suy ra

$$\frac{KL}{AJ} = \frac{RI}{ST}. \qquad (1)$$

Gọi $$R$$ là bán kính của đường tròn $$(O)$$ thì $$KL = 2R$$. Ta lại có

$$AH \cdot KL = AH \cdot 2R = AB \cdot AC = AI \cdot AJ,$$

ta suy ra

$$\frac{KL}{AJ} = \frac{AI}{AH}. \qquad (2)$$

Từ $$(1)$$ và $$(2)$$, ta suy ra

$$\frac{RI}{ST} = \frac{AI}{AH},$$

hay

$$\frac{RI}{AI} = \frac{ST}{AH} = \frac{BF}{BA} = \frac{CE}{CA}.$$

Từ đó, ta thu được

$$\frac{AR}{AI} = \frac{AE}{AC} = \frac{AF}{AB} = k. \qquad (3)$$

Ta xét phép vị tự $$\mathcal{D}_A^k$$ (phép vị tự tâm $$A$$ tỷ số $$k$$) đồng thời kết hợp với $$(3)$$, ta thấy phép vị tự này biến đường tròn ngoại tiếp tam giác $$AEF$$ thành đường tròn $$(O)$$, đường tròn nội tiếp $$(I)$$ của tam giác $$ABC$$ thành đường tròn mixtilinear ứng với đỉnh $$A$$ của tam giác $$ABC$$ [2]. Do sự tiếp xúc của đường tròn $$(O)$$ và đường tròn mixtilinear nên qua phép vị tự $$\mathcal{D}_A^k$$ đường tròn ngoại tiếp tam giác $$AEF$$ và đường tròn $$(I)$$ tiếp xúc nhau. Ta hoàn thành chứng minh. $$\square$$

**Lời cảm ơn.** Tác giả bài viết chân thành cảm ơn TS. Trần Nam Dũng vì thầy đã luôn tâm huyết, duy trì đều đặn tạp chí Epsilon. Nhờ đó mà tác giả có cơ hội được giới thiệu bài viết này tới đông đảo bạn đọc của tạp chí.

## Tài liệu

[1] H.S.M. Coxeter and S. L. Greitzer, *Geometry Revisited*, The Math. Assoc. of America, 1967.

[2] P. Yiu, *Euclidean Geometry*, Florida Atlantic University Lecture Notes, 1998; available at `http://math.fau.edu/Yiu/Geometry.html`.

[3] T. Q. Hung, *Feuerbach's Theorem on right triangle with an extension*, International Journal of Geometry, Vol. 6 (2017), No. 2, October.
