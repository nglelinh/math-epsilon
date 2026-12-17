---
layout: epsilon_article
issue_slug: "so-25"
slug: "15-doi-net-ve-duong-thang-euler-trong-lich-su-hinh-hoc-so-cap-va-trong-mot-so-bai-toan-olympic"
section: "Hình học"
title: "Đôi nét về đường thẳng Euler trong lịch sử hình học sơ cấp và trong một số bài toán Olympic"
author: "Trần Quang Hùng"
pages: "195–201"
year: 2025
lang: vi
permalink: /epsilon/so-25/doi-net-ve-duong-thang-euler-trong-lich-su-hinh-hoc-so-cap-va-trong-mot-so-bai-toan-olympic/
---

*Trần Quang Hùng*

> **Giới thiệu.** Đường thẳng Euler, được đặt theo tên của nhà toán học Leonhard Euler, là một đường thẳng đặc biệt trong hình học của tam giác. Đường thẳng này được xác định từ tam giác bất kỳ không đều và đi qua các điểm quan trọng trong tam giác như trực tâm, tâm đường tròn ngoại tiếp, trọng tâm, và tâm của đường tròn chín điểm.

![Hình 1. Đường thẳng Euler qua trực tâm H, trọng tâm G, tâm ngoại tiếp O](/public/epsilon/so-25/figures/fig15-1.svg)

*Hình 1. Hình minh họa đường thẳng Euler nối trực tâm $$H$$, trọng tâm $$G$$, tâm đường tròn ngoại tiếp $$O$$ của tam giác $$ABC$$.*

## 1. Mở đầu

Năm 1765, Euler (xem [1]) đã chứng minh rằng trong một tam giác, các điểm đặc biệt như trực tâm, tâm đường tròn ngoại tiếp, trọng tâm và tâm đường tròn chín điểm luôn thẳng hàng trên một đường gọi là đường thẳng Euler. Trong tam giác đều, bốn điểm này trùng nhau, nhưng ở các tam giác khác, chúng tách biệt và chỉ cần biết vị trí của hai trong số bốn điểm này cũng có thể xác định được đường thẳng Euler. Ngoài bốn điểm kể trên, một số điểm đặc biệt khác như điểm de Longchamps, điểm Schiffler và điểm Exeter cũng thuộc đường thẳng này. Tuy nhiên, tâm đường tròn nội tiếp và các tâm đường tròn bàng tiếp chỉ nằm trên đường thẳng Euler trong trường hợp tam giác cân.

Đường thẳng Euler là một trong những khám phá quan trọng nhất trong hình học sơ cấp, mở ra nhiều hướng nghiên cứu sâu rộng về sau. Không chỉ giới hạn trong hình học phẳng, đường thẳng Euler còn xuất hiện trong hình học không gian, nơi nó liên kết các điểm đặc biệt của một tứ diện. Hơn thế nữa, khái niệm này đã được mở rộng sang cả đa giác và không gian nhiều chiều, thể hiện sự phổ quát và tính chất đối xứng đáng kinh ngạc của nó.

Sự tồn tại của đường thẳng Euler là minh chứng rõ ràng cho vẻ đẹp và sự hài hòa trong hình học. Ngay cả trong một hình đơn giản như tam giác, vẫn có những định lý và mối quan hệ bất ngờ đang chờ đợi được khám phá. Với những tính chất và ứng dụng phong phú, đường thẳng Euler chắc chắn sẽ tiếp tục là một chủ đề nghiên cứu quan trọng trong hình học trong nhiều năm tới.

Từ khi được phát hiện, đường thẳng Euler đã thu hút sự quan tâm của nhiều nhà toán học qua các thời kỳ. Giai đoạn hoàng kim của nghiên cứu hình học sơ cấp diễn ra vào cuối thế kỷ 19 và đầu thế kỷ 20, khi nhiều công trình quan trọng trong lĩnh vực này được công bố. Tuy nhiên, sang thế kỷ 20, nghiên cứu hình học sơ cấp dần suy giảm, nhường chỗ cho sự phát triển mạnh mẽ của toán học hiện đại. Trong thời gian gần đây, với sự ra đời của *Forum Geometricorum*, các nghiên cứu về đường thẳng Euler lại có cơ hội phát triển mạnh mẽ trở lại.

Bản thân tác giả bài viết này cũng đã thực hiện hai nghiên cứu quan trọng liên quan đến đường thẳng Euler, trong đó có các kết quả về sự kết hợp của đường thẳng Euler với tỷ số vàng trong tam giác đều và trong hình chữ nhật vàng (xem [2, 3]).

Không chỉ xuất hiện trong các công trình nghiên cứu, đường thẳng Euler còn là một chủ đề quen thuộc trong các kỳ thi Olympic Toán học (xem [4]). Trong phần tiếp theo, chúng ta sẽ cùng phân tích một bài toán Olympic tiêu biểu có liên quan đến đường thẳng Euler.

## 2. Bài thi chọn đội tuyển Đài Loan năm 2017

Năm 2017, trong kỳ thi chọn đội tuyển Đài Loan (Taiwan TST) có một bài toán thú vị liên quan tới đường thẳng Euler được đề nghị bởi Telv Cohl như sau (xem [9]):

> **Bài toán 1** (Taiwan TST 2017). Cho $$\triangle ABC$$ và ba điểm $$D, E, F$$ sao cho $$DB = DC$$, $$EC = EA$$, $$FA = FB$$, $$\angle BDC = \angle CEA = \angle AFB$$. Cho $$\Omega_D$$ là đường tròn có tâm $$D$$ đi qua $$B, C$$ và tương tự với $$\Omega_E, \Omega_F$$. Chứng minh rằng tâm đẳng phương của $$\Omega_D, \Omega_E, \Omega_F$$ nằm trên đường thẳng Euler của $$\triangle DEF$$.

Lời giải dưới đây là của tác giả tìm ra và có sử dụng nó trong các kỳ tập huấn HSG trên cả nước, tác giả cũng đã đăng ở [9].

![Hình 2. Minh họa bài toán Taiwan TST 2017 và lời giải](/public/epsilon/so-25/figures/fig15-2.svg)

*Hình 2. Minh họa bài toán Taiwan TST 2017 và lời giải.*

**Lời giải.** (Xem Hình 2). Các đường tròn $$\Omega_E, \Omega_F$$ có chung điểm $$A$$ nên đường thẳng qua $$A$$ vuông góc đường nối tâm $$EF$$ chính là trục đẳng phương của $$\Omega_E, \Omega_F$$. Tương tự thì đường thẳng qua $$B$$ vuông góc đường nối tâm $$FD$$ chính là trục đẳng phương của $$\Omega_F, \Omega_D$$, và đường thẳng qua $$C$$ vuông góc đường nối tâm $$DE$$ chính là trục đẳng phương của $$\Omega_D, \Omega_E$$. Do đó các đường vuông góc qua $$A, B, C$$ tương ứng đến $$EF, FD, DE$$ đồng quy tại $$K$$ chính là tâm đẳng phương của cặp đường tròn $$\Omega_D, \Omega_E, \Omega_F$$. Chúng ta sẽ chứng minh rằng $$K$$ nằm trên đường thẳng Euler của $$DEF$$ bằng cách sử dụng tọa độ tripolar (xem [10]) của đường Euler, điều này tương đương với

$$
\begin{aligned}
\left(DE^2 - DF^2\right) KD^2 + \left(EF^2 - ED^2\right) KE^2 + \left(FD^2 - FE^2\right) KF^2 &= 0 \\
\iff DE^2 \left(KD^2 - KE^2\right) + EF^2 \left(KE^2 - KF^2\right) + FD^2 \left(KF^2 - KD^2\right) &= 0 \\
\iff DE^2 \left(CD^2 - CE^2\right) + EF^2 \left(AE^2 - AF^2\right) + FD^2 \left(BF^2 - BD^2\right) &= 0 \\
\iff DE^2 \left(x^2 - y^2\right) + EF^2 \left(y^2 - z^2\right) + FD^2 \left(z^2 - x^2\right) &= 0.
\end{aligned}
$$

Đặt

$$
\angle DBC = \angle DCB = \angle ECA = \angle EAC = \angle FAB = \angle FBA = \theta,
$$

$$
BC = a, \quad CA = b, \quad AB = c,
$$

và

$$
DB = DC = \frac{a}{2\cos\theta} = x, \quad EC = EA = \frac{b}{2\cos\theta} = y, \quad FA = FB = \frac{c}{2\cos\theta} = z.
$$

Áp dụng định luật cosine thì

$$
EF^2 = y^2 + z^2 + 2yz \cos(A + 2\theta),
$$

và tương tự với $$FD, DE$$. Chúng ta cần chứng minh rằng

$$
\begin{aligned}
&\left(x^2 + y^2 + 2xy\cos(C + 2\theta)\right)\left(x^2 - y^2\right) + \left(y^2 + z^2 + 2yz\cos(A + 2\theta)\right)\left(y^2 - z^2\right) \\
&\quad + \left(z^2 + x^2 + 2zx\cos(B + 2\theta)\right)\left(z^2 - x^2\right) = 0 \\
&\iff xy\left(x^2 - y^2\right)\cos(C + 2\theta) + yz\left(y^2 - z^2\right)\cos(A + 2\theta) + zx\left(z^2 - x^2\right)\cos(B + 2\theta) = 0 \\
&\iff ab\left(a^2 - b^2\right)\frac{\cos(C + 2\theta)}{\cos^4\theta} + bc\left(b^2 - c^2\right)\frac{\cos(A + 2\theta)}{\cos^4\theta} + ca\left(c^2 - a^2\right)\frac{\cos(B + 2\theta)}{\cos^4\theta} = 0 \\
&\iff ab\left(a^2 - b^2\right)\left(\cos C \cos 2\theta - \sin C \sin 2\theta\right) + bc\left(b^2 - c^2\right)\left(\cos A \cos 2\theta - \sin A \sin 2\theta\right) \\
&\quad + ca\left(c^2 - a^2\right)\left(\cos B \cos 2\theta - \sin B \sin 2\theta\right) = 0 \\
&\iff \cos 2\theta \left((a^2 - b^2)(a^2 + b^2 - c^2) + (b^2 - c^2)(b^2 + c^2 - a^2) + (c^2 - a^2)(c^2 + a^2 - b^2)\right) \\
&\quad - \sin 2\theta \left(\frac{abc}{R}(a^2 - b^2 + b^2 - c^2 + c^2 - a^2)\right) = 0.
\end{aligned}
$$

Dễ thấy cuối cùng đúng, chúng ta đã hoàn thành chứng minh. $$\blacksquare$$

## 3. Một số bài toán khác về đường thẳng Euler trong nghiên cứu và thi Olympic

Các bài toán này chủ yếu được tác giả sưu tập trong [2, 4–7].

> **Bài toán 2** (G5 IMOSL 2016). Cho $$D$$ là hình chiếu của đỉnh $$A$$ trên đường thẳng Euler của tam giác nhọn không cân $$ABC$$. Đường tròn $$(S)$$ đi qua $$A$$ và $$D$$ cắt lại $$AB, AC$$ lần lượt tại $$X, Y$$. Gọi $$P$$ là chân đường cao hạ từ $$A$$. $$M$$ là trung điểm $$BC$$. Chứng minh rằng tâm đường tròn ngoại tiếp tam giác $$SXY$$ cách đều $$P$$ và $$M$$.

> **Bài toán 3** (Antreas Hatzipolakis). Cho tam giác $$ABC$$ và điểm $$P$$ bất kỳ. Chứng minh rằng đường thẳng Euler của các tam giác $$PBC, PCA, PAB$$ đồng quy khi và chỉ khi đường nối $$A, B, C$$ và các tâm ngoại tiếp tam giác $$PBC, PCA, PAB$$ đồng quy.

> **Bài toán 4** (Antreas Hatzipolakis). Cho lục giác $$ABCDEF$$ đều và điểm $$P$$ bất kỳ. Chứng minh rằng đường thẳng Euler của các tam giác $$PAC, PBE, PCF$$ đồng quy.

> **Bài toán 5** (Buratino). Cho $$ABC$$ là tam giác có tâm nội tiếp $$I$$. $$N$$ là tâm đường tròn chín điểm của tam giác $$IBC$$. $$K$$ là tâm đường tròn ngoại tiếp tam giác $$NBC$$. $$L$$ là hình chiếu của $$K$$ trong đường thẳng $$BC$$. Chứng minh đường thẳng $$NL$$ song song với Euler của tam giác $$ABC$$.

> **Bài toán 6** (Buratino). Cho tam giác $$ABC$$ có trọng tâm $$G$$. $$D, E, F$$ là tâm đường tròn ngoại tiếp các tam giác $$GBC, GCA, GAB$$. $$X, Y, Z$$ là trọng tâm của các tam giác $$DBC, ECA, FAB$$. Chứng minh rằng trọng tâm của tam giác $$XYZ$$ nằm trên đường thẳng Euler của tam giác $$ABC$$.

> **Bài toán 7** (Buratino). Dựng ra ngoài một tam giác ba hình vuông. Chứng minh rằng tâm đẳng phương của các đường tròn có đường kính là cạnh các hình vuông bên ngoài tam giác (không kể cạnh tam giác) nằm trên đường thẳng Euler của tam giác tạo bởi trung điểm các cạnh đó.

![Hình 3. Minh họa Bài toán 7 (Buratino)](/public/epsilon/so-25/figures/fig15-3.svg)

*Hình 3.*

> **Bài toán 8** (Zhao Yong). Cho tam giác $$ABC$$ có tam giác Morley là $$XYZ$$. Chứng minh rằng đường thẳng Euler của các tam giác $$AYZ, BZX, CXY$$ đồng quy ($$X(5390)$$).

## 4. Kết luận

Hiện nay, ranh giới giữa một nghiên cứu hình học sơ cấp và một bài toán Olympic ngày càng trở nên mờ nhạt do sự xuất hiện dày đặc và đôi khi có phần "hỗn loạn" của các bài toán hình học phẳng. Tuy nhiên, theo tôi, vẫn có những tiêu chí để phân biệt hai khái niệm này.

Một nghiên cứu hình học sơ cấp thường mang tính định hướng, thúc đẩy sự phát triển của lĩnh vực, đào sâu vào các vấn đề kinh điển, có nền tảng lý thuyết vững chắc và thu hút sự quan tâm của nhiều chuyên gia. Ngược lại, toán Olympic thường tập trung vào các kỹ thuật giải bài nhanh, đòi hỏi sự nhạy bén, tư duy sáng tạo nhưng đôi khi nặng về mẹo mực. Đặc biệt, các bài toán này thường có hình vẽ phức tạp, cần dựng thêm hình phụ để tìm ra lời giải, và ít khi trở thành đối tượng nghiên cứu của giới chuyên môn.

Theo tôi, hình học sơ cấp Euclid nên tập trung vào hai định hướng chính: phục vụ giáo dục và thúc đẩy nghiên cứu, thay vì trở thành một công cụ để thỏa mãn cá nhân. Trên mạng xã hội, tôi bắt gặp không ít dạng toán "chế biến" một cách vô tội vạ, biến hình học thành một mớ hỗn độn chỉ để thỏa mãn sở thích cá nhân, mà không mang lại giá trị thực tiễn cho toán thi, giáo dục hay nghiên cứu. Những dạng bài này không những không giúp người học phát triển tư duy toán học mà còn có thể tạo ra sự lệch lạc trong cách tiếp cận hình học. Vì vậy, việc chọn lọc kỹ lưỡng những tài liệu, bài toán có giá trị là điều cần thiết trong bối cảnh hiện nay, để tránh bị cuốn vào những xu hướng vô nghĩa và tập trung vào những gì thực sự có ích.

## Lời cảm ơn

Bài viết này được tôi hoàn thiện và bổ sung thêm từ bài giảng cho trường Đông ở Khoa Toán–Cơ–Tin học cuối năm 2023. Tôi xin được nói lời cảm ơn chân thành tới Khoa Toán–Cơ–Tin học của ĐHKHTN–ĐHQGHN nơi đã ươm mầm đào tạo tôi, nơi đưa đường chỉ lối cho những bước đi đầu tiên của tôi trong Toán học.

## Tài liệu

1. Leonhard Euler, [https://mathshistory.st-andrews.ac.uk/Biographies/Euler/](https://mathshistory.st-andrews.ac.uk/Biographies/Euler/).
2. Q. H. Tran, Euler Line in the Golden Rectangle, *Forum Geom.*, **16** (2016), 371–372.
3. Q. H. Tran and F. V. Lamoen, Odom's Triangle, *Int. J. Comput. Math.*, **6** (2021), 68–77.
4. IMO Problems and IMO Shortlist, [https://www.imo-official.org/problems.aspx](https://www.imo-official.org/problems.aspx).
5. AoPS forum, [https://artofproblemsolving.com/community](https://artofproblemsolving.com/community).
6. Encyclopedia of Triangle Centers, [https://faculty.evansville.edu/ck6/encyclopedia/ETC.html](https://faculty.evansville.edu/ck6/encyclopedia/ETC.html).
7. Khoa Toán–Cơ–Tin học, Kỷ yếu trường Đông cho học sinh THPT chuyên, Hà Nội 24/12/2022.
8. Khoa Toán–Cơ–Tin học, Kỷ yếu trường Đông cho học sinh THPT chuyên, Hà Nội 24/12/2023.
9. TelvCohl, Radical center lies on Euler line, from AoPS forum, [https://artofproblemsolving.com/community/c6h1437579](https://artofproblemsolving.com/community/c6h1437579).
10. F. V. Lamoen and W. E. Weisstein, Tripolar Coordinates from *MathWorld–A Wolfram Web Resource*, [https://mathworld.wolfram.com/TripolarCoordinates.html](https://mathworld.wolfram.com/TripolarCoordinates.html).
