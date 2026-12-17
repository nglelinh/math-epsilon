---
layout: epsilon_article
issue_slug: "so-15"
slug: "11-so-luoc-ve-cac-huong-tiep-can-dai-so-trong-cac-bai-toan-hinh-hoc"
section: "Hình học"
title: "Sơ lược về các hướng tiếp cận đại số trong các bài toán hình học"
author: "Lê Phúc Lữ"
pages: "89–112"
year: 2019
lang: vi
permalink: /epsilon/so-15/so-luoc-ve-cac-huong-tiep-can-dai-so-trong-cac-bai-toan-hinh-hoc/
---

*Lê Phúc Lữ (Lớp Cao học KHTN TPHCM)*

Như chúng ta đã biết, nhắc đến phương pháp đại số, chúng ta nghĩ ngay đến một công cụ khá hữu hiệu và có lẽ đặc biệt dùng cho các bạn không có kĩ năng giải toán hình học thật sự tốt hoặc cần thiết khi giải quyết gấp các bài toán hình quá khó nào đó nếu giải theo cách truyền thống. Các cách giải như thế chỉ đòi hỏi những biến đổi mang tính chất hệ thống cũng như những công thức đã có sẵn và chỉ cần sắp xếp lại, mọi thứ đã hoàn toàn tự nhiên. Tuy nhiên, không phải bài nào cũng có thể áp dụng cách này thành công và không phải bài nào có thể áp dụng thành công thì chúng ta cũng có thể tìm ra ngay cách giải đó. Trong phần này, ta sẽ tập trung xem xét các bài toán giải theo hai hướng tiếp cận bằng đại số chính là: cách dùng tọa độ và cách biến đổi các công thức độ dài, biến đổi góc.

Trước hết, ta phải công nhận rằng về mặt lí thuyết thì các bài toán hình học đều có thể giải bằng phương pháp tọa độ, muốn chứng minh song song thì chứng minh hệ số góc bằng nhau, chứng minh thẳng hàng thì cho vector cùng hướng, chứng minh đường thẳng đi qua điểm cố định thì viết phương trình đường thẳng đó rồi tìm nghiệm cố định của nó,... Tuy nhiên, vấn đề là chúng ta có đủ thời gian và đủ sức để biến đổi các công thức đó không.

Các bài toán về biến đổi công thức cạnh và góc cũng thế. Về lí thuyết là nếu đặt một số lượng biến thích hợp là chúng ta hoàn toàn có thể tính hết được tất cả các yếu tố trong đề bài trong đó và đưa về việc chứng minh một đẳng thức hoặc một bất đẳng thức nào đó. Nhưng quan trọng vẫn là biểu thức chúng ta thu được có dễ tính không.

Do đó, vấn đề ở đây chính là việc tự đánh giá được mức độ của bài toán và hình dung xem nếu đi theo con đường đại số thì có thuận lợi lắm không, các công thức biến đổi ra có quá cồng kềnh không và mình có đủ thời gian để xử lí nó ngay trong kì thi đó không. Công việc đó đòi hỏi phải từng làm qua bài toán dạng này rồi và cũng phải có chút kĩ năng tính toán và kiên trì chấp nhận xử lí các biểu thức phức tạp.

## 1. Biến đổi lượng giác

**Bài toán 1.** *(Việt Nam TST 1983)* Trong mặt phẳng cho ba tia $$Ox, Oy, Oz$$ cố định và tia $$Oy$$ nằm giữa hai tia còn lại. Chứng minh rằng với mỗi số dương $$k$$, tồn tại duy nhất các điểm $$A, B, C$$ theo thứ tự thuộc các tia $$Ox, Oy, Oz$$ sao cho chu vi các tam giác $$OAB, OBC, OCA$$ bằng nhau và đều bằng $$k$$.

*Lời giải.* Đặt $$OA = a, \, OB = b, \, OC = c$$, $$0 < a + b, \, b + c, \, c + a < k$$. Ta cần chứng minh tồn tại các giá trị $$a, b, c$$ thỏa mãn điều kiện đề bài. Ta đặt $$\angle AOB = \alpha, \, \angle BOC = \beta \Rightarrow \angle AOC = \alpha + \beta$$. Theo định lí cosin trong các tam giác, ta tính được:

$$AB = \sqrt{a^2 + b^2 - 2ab\cos\alpha}, \quad BC = \sqrt{b^2 + c^2 - 2bc\cos\beta}, \quad CA = \sqrt{c^2 + a^2 - 2ca\cos(\alpha + \beta)}.$$

Do chu vi của các tam giác $$OAB, OBC, OCA$$ đều bằng $$k$$ nên ta có hệ sau:

$$\begin{cases} a + b + \sqrt{a^2 + b^2 - 2ab\cos\alpha} = k \\ b + c + \sqrt{b^2 + c^2 - 2bc\cos\beta} = k \\ c + a + \sqrt{c^2 + a^2 - 2ca\cos(\alpha + \beta)} = k \end{cases} \iff \begin{cases} \sqrt{a^2 + b^2 - 2ab\cos\alpha} = k - a - b \\ \sqrt{b^2 + c^2 - 2bc\cos\beta} = k - b - c \\ \sqrt{c^2 + a^2 - 2ca\cos(\alpha + \beta)} = k - c - a \end{cases}$$

![Minh họa ba tia Ox, Oy, Oz và các điểm A, B, C](/public/epsilon/so-15/figures/fig11-1.svg)

Ta thấy rằng $$\sqrt{a^2 + b^2 - 2ab\cos\alpha} = k - a - b$$ nên

$$\begin{aligned}
a^2 + b^2 - 2ab\cos\alpha &= a^2 + b^2 + k^2 - 2k(a+b) + 2ab \\
\iff k^2 - 2k(a+b) + 2ab + 2ab\cos\alpha &= 0 \iff \frac{k^2}{ab} - 2k\left(\frac{1}{a} + \frac{1}{b}\right) + 2 + 2\cos\alpha = 0.
\end{aligned}$$

Nếu đặt $$\frac{1}{a} = x, \, \frac{1}{b} = y, \, \frac{1}{c} = z$$ thì $$k^2 xy - 2k(x + y) + 2 + 2\cos\alpha = 0$$. Ta có hệ mới:

$$\begin{cases}
k^2 xy - 2k(x+y) + 2 + 2\cos\alpha = 0 \\
k^2 yz - 2k(y+z) + 2 + 2\cos\beta = 0 \\
k^2 zx - 2k(z+x) + 2 + 2\cos(\alpha+\beta) = 0
\end{cases}$$

Từ đẳng thức thứ nhất và thứ hai, ta tính được $$x = \frac{2(ky - 1 - \cos\alpha)}{k(ky - 2)}$$, $$z = \frac{2(ky - 1 - \cos\beta)}{k(ky - 2)}$$. Thay vào đẳng thức thứ ba, ta có:

$$\begin{aligned}
&\frac{4(ky - 1 - \cos\alpha)(ky - 1 - \cos\beta)}{(ky - 2)^2} - 2k \cdot \frac{2ky - 2 - \cos\alpha - \cos\beta}{k(ky - 2)} + 2 + 2\cos(\alpha + \beta) = 0 \\
&\iff -\frac{2k^2 y^2 - 8ky + 4 + 4\cos\alpha + 4\cos\beta - 4\cos\alpha\cos\beta}{(ky - 2)^2} + 2\cos(\alpha + \beta) = 0 \\
&\iff \frac{4(\cos\alpha - 1)(\cos\beta - 1)}{(ky - 2)^2} = 2 - 2\cos(\alpha + \beta) \\
&\iff (ky - 2)^2 = \frac{2(\cos\alpha - 1)(\cos\beta - 1)}{1 - \cos(\alpha + \beta)} = \frac{2 \cdot 2\sin^2\frac{\alpha}{2} \cdot 2\sin^2\frac{\beta}{2}}{2\sin^2\frac{\alpha+\beta}{2}} = \left(\frac{2\sin\frac{\alpha}{2} \cdot \sin\frac{\beta}{2}}{\sin\frac{\alpha+\beta}{2}}\right)^2 \\
&\iff ky = 2 \pm \frac{2\sin\frac{\alpha}{2} \cdot \sin\frac{\beta}{2}}{\sin\frac{\alpha+\beta}{2}} \iff y = \frac{2 \pm 2\sin\frac{\alpha}{2} \cdot \sin\frac{\beta}{2}}{k\sin\frac{\alpha+\beta}{2}}.
\end{aligned}$$

Ta sẽ chứng minh rằng $$ky = 2 - \frac{2\sin\frac{\alpha}{2} \cdot \sin\frac{\beta}{2}}{\sin\frac{\alpha+\beta}{2}}$$ không thỏa mãn đề bài. Thật vậy,

$$\begin{aligned}
x &= \frac{2(ky - 1 - \cos\alpha)}{k(ky - 2)} = \frac{2\left(-\frac{2\sin\frac{\alpha}{2} \cdot \sin\frac{\beta}{2}}{\sin\frac{\alpha+\beta}{2}} + 2\sin^2\frac{\alpha}{2}\right)}{-k \cdot \frac{2\sin\frac{\alpha}{2} \cdot \sin\frac{\beta}{2}}{\sin\frac{\alpha+\beta}{2}}} = \frac{1}{k}\frac{2\left(\sin\frac{\beta}{2} - \sin\frac{\alpha}{2} \cdot \sin\frac{\alpha+\beta}{2}\right)}{\sin\frac{\beta}{2}} \\
&\iff a = \frac{k}{2}\frac{1}{1 - \sin\frac{\alpha}{2} \cdot \left(\cos\frac{\alpha}{2} + \sin\frac{\alpha}{2}\cot\frac{\beta}{2}\right)} > \frac{k}{2}.
\end{aligned}$$

Tương tự $$c > \frac{k}{2}$$. Khi đó $$a + c > k$$, không thỏa. Dễ dàng chứng minh được giá trị còn lại thỏa mãn nên ta có đpcm. $$\square$$

---

**Bài toán 2.** Cho tam giác $$ABC$$ nhọn. Dựng phía ngoài tam giác này các tam giác cân $$ABD$$ và $$ACE$$ đồng dạng với nhau sao cho $$BA = BD, \, CA = CE$$. Gọi $$M$$ là trung điểm $$BC$$. Chứng minh rằng $$MD = ME \iff AB = AC$$.

*Lời giải.* Xét tam giác $$MDB, MCE$$, theo định lí cosin thì

$$\begin{aligned}
MD^2 &= BM^2 + BD^2 - 2 \cdot BM \cdot BD \cdot \cos(B + \alpha) \\
ME^2 &= CM^2 + CE^2 - 2 \cdot CM \cdot CE \cdot \cos(C + \alpha)
\end{aligned}$$

![Hình minh họa Bài toán 2: tam giác ABC và hai tam giác cân dựng ngoài ABD, ACE](/public/epsilon/so-15/figures/fig11-2.svg)

Do $$BM = CM = \frac{BC}{2}, \, BD = BA, \, CE = CA$$ nên

$$\begin{aligned}
MD^2 - ME^2 &= AB^2 - AC^2 - BC\left[AB\cos(B + \alpha) - AC\cos(C + \alpha)\right] \\
&= 4R^2\left(\sin^2 C - \sin^2 B - \sin A\left[\sin C\cos(B + \alpha) - \sin B\cos(C + \alpha)\right]\right).
\end{aligned}$$

Ta cũng có

$$\begin{aligned}
&\sin C \cdot \cos(B + \alpha) - \sin B \cdot \cos(C + \alpha) \\
&= \sin C(\cos B\cos\alpha - \sin B\sin\alpha) - \sin B(\cos C\cos\alpha - \sin C\sin\alpha) \\
&= \cos\alpha(\sin C\cos B - \sin B\cos C) = \cos\alpha \cdot \sin(C - B).
\end{aligned}$$

Do đó $$MD^2 - ME^2 = 4R^2\left(\sin^2 C - \sin^2 B + \sin A\sin(B - C)\cos\alpha\right)$$. Hơn nữa

$$\sin^2 C - \sin^2 B = \frac{1 - \cos 2C}{2} - \frac{1 - \cos 2B}{2} = \frac{\cos 2B - \cos 2C}{2} = \sin A\sin(C - B)$$

nên suy ra

$$\begin{aligned}
MD^2 - ME^2 &= 4R^2\left(\sin A\sin(C - B) + \sin A\sin(B - C)\cos\alpha\right) \\
&= 4R^2\sin A\sin(C - B)(1 - \cos\alpha).
\end{aligned}$$

Từ đó dễ dàng suy ra đpcm. $$\square$$

---

**Bài toán 3.** Cho tam giác $$ABC$$ nhọn không cân. Gọi $$\ell_1$$ là đường thẳng đi qua hai tiếp điểm của đường tròn bàng tiếp góc $$A$$ với các đường thẳng $$AB, AC$$. Định nghĩa tương tự với các đường thẳng $$\ell_2, \ell_3$$. Các đường thẳng này cắt nhau đôi một tạo thành tam giác $$MNP$$. Chứng minh rằng:

1. Trực tâm của tam giác $$ABC$$ là tâm đường tròn ngoại tiếp của tam giác $$MNP$$.
2. Gọi $$I_1, I_2, I_3$$ lần lượt là tiếp điểm của đường tròn bàng tiếp góc $$A$$, góc $$B$$, góc $$C$$ lên các cạnh tương ứng. Chứng minh rằng đường thẳng qua $$I_i$$ và vuông góc với $$\ell_i$$ với $$i = 1, 2, 3$$ đồng quy tại trực tâm của tam giác $$MNP$$.

*Lời giải.* Trước hết, ta chứng minh nhận xét sau: Cho tam giác $$ABC$$ có $$M, N, P$$ lần lượt là tiếp điểm của đường tròn bàng tiếp góc $$C$$ với các đường thẳng $$AB, BC, CA$$ và $$Q, R, S$$ lần lượt là tiếp điểm của đường tròn bàng tiếp góc $$B$$ với các đường thẳng $$AB, BC, CA$$. Gọi $$X$$ là giao điểm của $$MN$$ và $$RS$$, còn $$Y$$ là giao điểm của $$NP$$ và $$RQ$$. Khi đó, ta có $$X, A, Y$$ thẳng hàng.

*Chứng minh.* Trước hết, ta sẽ chứng minh rằng $$XY$$ vuông góc với $$BC$$.

![Chứng minh bổ đề: X, A, Y thẳng hàng và XY vuông góc BC](/public/epsilon/so-15/figures/fig11-3.svg)

Thật vậy, ta có

$$\angle XNB = \frac{\angle B}{2}, \quad \angle BRY = 90^\circ - \frac{\angle B}{2}$$

hay $$NX$$ vuông góc với $$YR$$. Tương tự $$RX$$ vuông góc với $$YN$$. Suy ra $$X$$ là trực tâm của tam giác $$NYR$$ hay $$XY$$ vuông góc với $$BC$$. Tiếp theo, ta sẽ chứng minh rằng $$X$$ nằm trên đường cao góc $$A$$ của tam giác $$ABC$$. Giả sử $$X'$$ là giao điểm của đường cao góc $$A$$ với $$MN$$. Theo định lí sin trong tam giác $$AMX'$$ thì

$$\frac{AX'}{\sin\frac{B}{2}} = \frac{AM}{\sin AX'M} \iff \frac{AX'}{\sin\frac{B}{2}} = \frac{AM}{\sin\left(90^\circ + \frac{B}{2}\right)} \iff AX' = (p - b)\tan\frac{B}{2} = r.$$

Tương tự, nếu gọi $$X''$$ là giao điểm của đường cao góc $$A$$ với $$RS$$ thì $$AX'' = r$$ hay $$X, X', X''$$ trùng nhau. Bổ đề được chứng minh. $$\square$$

Bằng cách biến đổi góc, ta chứng minh tâm đường tròn ngoại tiếp tam giác $$MNP$$ chính là trực tâm của tam giác $$ABC$$. Kí hiệu như hình vẽ bên dưới với $$H$$ là trực tâm tam giác $$ABC$$. Ta có

$$\angle AME = \angle AEN - \angle EAM = \frac{180^\circ - \angle C}{2} - \left(90^\circ - \angle C\right) = \frac{\angle C}{2}.$$

Tương tự, ta cũng có $$\angle BNF = \frac{\angle C}{2}$$ nên $$\angle HMN = \angle HNM \Rightarrow HM = HN$$. Tương tự, ta cũng có $$HN = HP$$ nên $$H$$ chính là tâm đường tròn ngoại tiếp của tam giác $$MNP$$.

![Tam giác MNP tạo bởi các đường thẳng qua tiếp điểm đường tròn bàng tiếp](/public/epsilon/so-15/figures/fig11-4.svg)

Tiếp theo, giả sử $$A'$$ là giao điểm của $$AH$$ với $$BC$$, còn $$D$$ trùng với $$I_1$$ thì ta tính được

$$A'B = \frac{c^2 + a^2 - b^2}{2a} \Rightarrow FA' = FB + A'B = \frac{(c + a - b)(b + c)}{2a}.$$

Tương tự, ta cũng có $$GA' = \frac{(a + b - c)(b + c)}{2a}$$. Suy ra $$\frac{FA'}{GA'} = \frac{c + a - b}{a + b - c}$$. Ta có $$DF = DB + BF = b$$ và $$DG = DC + CG = c$$ nên $$\frac{DF}{DG} = \frac{b}{c}$$. Xét tam giác $$MFG$$ có

$$\angle MFG = 90^\circ - \frac{\angle C}{2}, \quad \angle MGF = 90^\circ - \frac{\angle B}{2} \Rightarrow \frac{MF}{MG} = \frac{\sin\angle MGF}{\sin\angle MFG} = \frac{\cos\frac{B}{2}}{\cos\frac{C}{2}}.$$

Suy ra

$$\frac{MF^2}{MG^2} = \frac{\cos B + 1}{\cos C + 1} = \frac{(c + a - b)b}{(a + b - c)c} = \frac{FA'}{GA'}\frac{DF}{DG}$$

nên hai điểm $$A'$$ và $$D$$ đối xứng với nhau qua phân giác góc $$\angle FMG$$ hay $$MD$$ là đường cao của tam giác $$MNP$$. Ta có đpcm. $$\square$$

---

**Bài toán 4.** Cho tam giác $$ABC$$ nhọn, không cân có diện tích $$S$$ và có $$M, N$$ lần lượt là trung điểm $$AB, AC$$. Với $$x \in (0; 1)$$, xét điểm $$M, N$$ lần lượt thuộc các cạnh $$AB, AC$$ sao cho $$\frac{AM}{AB} = \frac{AN}{AC} = x$$ và gọi $$X$$ tâm của hình chữ nhật $$R_1$$ nội tiếp tam giác $$ABC$$ với $$M, N$$ là hai đỉnh của hình chữ nhật $$R_1$$ và hai đỉnh còn lại thuộc cạnh $$BC$$. Ứng với hai số thực $$y, z \in (0; 1)$$, ta lần lượt xét các hình chữ nhật $$R_2, R_3$$ với tâm của chúng theo thứ tự là $$Y$$ và $$Z$$ với cách xác định tương tự.

1. Chứng minh rằng $$S_{R_1} S_{R_2} S_{R_3} \le \frac{1}{8}S^3$$ *(ghi chú: đề gốc viết $$\frac{1}{8}S$$)*.
2. Trong trường hợp dấu đẳng thức xảy ra trong bất đẳng thức trên, chứng minh rằng các đường thẳng $$AX, BY, CZ$$ không đồng quy.

*Lời giải.* 1) Giả sử hình chữ nhật tương ứng có tâm $$X$$ là $$MNPQ$$ với $$P, Q$$ thuộc cạnh $$BC$$. Theo định lí Thales thì: $$\frac{MN}{BC} = \frac{AM}{AB} = x$$ và $$\frac{MQ}{AH} = \frac{BM}{AB} = 1 - \frac{AM}{AB} = 1 - x$$ trong đó $$H$$ là hình chiếu của $$A$$ lên cạnh $$BC$$. Suy ra

$$S_{MNPQ} = MN \cdot MQ = x(1 - x) \cdot AH \cdot BC = 2x(1 - x)S.$$

![Hình chữ nhật MNPQ nội tiếp tam giác ABC với tâm X](/public/epsilon/so-15/figures/fig11-5.svg)

Theo bất đẳng thức Cauchy cho hai số không âm $$x, 1-x$$ thì $$x(1-x) \le \frac{(x+1-x)^2}{4} = \frac{1}{4}$$ nên ta có $$S_{R_1} = 2x(1-x)S \le \frac{1}{2}S$$. Tương tự, ta cũng có $$S_{R_2} \le \frac{1}{2}S$$, $$S_{R_3} \le \frac{1}{2}S$$. Nhân các bất đẳng thức này lại, ta được đpcm.

2) Dễ thấy rằng dấu bằng xảy ra trong các bất đẳng thức trên khi và chỉ khi $$x = y = z = \frac{1}{2}$$ hay cứ mỗi hình chữ nhật thì có một cạnh là đường trung bình của tam giác $$ABC$$.

Ta sẽ tính tỉ lệ $$\frac{\sin\angle XAB}{\sin\angle XAC}$$ theo độ dài các cạnh của tam giác $$ABC$$. Đặt $$BC = a, \, CA = b, \, AB = c$$. Ta có

$$\frac{S_{AMX}}{S_{ANX}} = \frac{AM \cdot AX \cdot \sin\angle XAB}{AN \cdot AX \cdot \sin\angle XAC} \Rightarrow \frac{\sin\angle XAB}{\sin\angle XAC} = \frac{S_{AMX}}{S_{ANX}}\frac{b}{c}.$$

Hơn nữa, theo tỉ lệ diện tích các tam giác, ta có

$$S_{AMX} = \frac{1}{2}S_{AMP} = \frac{1}{4}S_{ABP} = \frac{BP}{BC}S = \frac{a - 2b\cos C}{4a}S = \frac{a - 2b\frac{a^2+b^2-c^2}{2ab}}{4a}S = \frac{3a^2 - b^2 + c^2}{16a^2}S.$$

Tương tự, ta cũng tính được $$S_{ANX} = \frac{3a^2 + b^2 - c^2}{16a^2}S$$ nên

$$\frac{\sin\angle XAB}{\sin\angle XAC} = \frac{3a^2 - b^2 + c^2}{3a^2 + b^2 - c^2} \cdot \frac{b}{c}.$$

Xây dựng các đẳng thức tương ứng về góc đối với $$Y$$ và $$Z$$ rồi áp dụng định lí Ceva, ta thấy điều kiện để các đoạn $$AX, BY, CZ$$ đồng quy khi và chỉ khi

$$\prod_{\text{sym}} \left(\frac{3a^2 - b^2 + c^2}{3a^2 + b^2 - c^2} \cdot \frac{b}{c}\right) = 1 \Rightarrow \prod_{\text{sym}} \left(\frac{3a^2 - b^2 + c^2}{3a^2 + b^2 - c^2}\right) = 1 \Rightarrow \prod_{\text{sym}} \left(3a^2 - b^2 + c^2\right) = \prod_{\text{sym}} \left(3a^2 + b^2 - c^2\right).$$

Giả sử

$$P(a, b, c) = \prod_{\text{sym}} \left(3a^2 - b^2 + c^2\right) - \prod_{\text{sym}} \left(3a^2 + b^2 - c^2\right),$$

ta thấy rằng đây là đa thức bậc không quá $$6$$ và hơn nữa $$P(a, t, t) = P(a, t, -t) = P(t, b, t) = P(t, b, -t) = P(t, t, c) = P(t, -t, c) = 0$$ nên nó có thể phân tích thành nhân tử dạng

$$P(a, b, c) = \gamma(a - b)(b - c)(c - a)(a + b)(b + c)(c + a)$$

với $$\gamma$$ là một số thực nào đó. Vì tam giác $$ABC$$ không cân nên $$(a - b)(b - c)(c - a) \neq 0$$ và do đó, đẳng thức trên không thể xảy ra được. Vậy các đoạn thẳng $$AX, BY, CZ$$ không đồng quy. Ta có đpcm.

## 2. Tính toán độ dài đoạn thẳng

**Bài toán 5.** Cho hai điểm $$A, B$$ phân biệt và cố định trên đường thẳng $$\Delta$$ cho trước trong mặt phẳng. Với mỗi điểm $$M$$ trên đường thẳng $$\Delta$$, xác định mỗi điểm $$N$$ nằm trên $$\Delta$$ sao cho

$$\overrightarrow{BN} = k \cdot \overrightarrow{BA}, \quad k = \frac{\overline{MA}}{\overline{MB}}.$$

Trên đường thẳng bờ $$\Delta$$, dựng nửa đường tròn $$(\alpha)$$ đường kính $$MN$$. Chứng minh rằng khi $$M$$ di động trên đường thẳng thì nửa đường tròn $$(\alpha)$$ luôn tiếp xúc với một đường tròn cố định.

*Lời giải.* Gọi $$O$$ là trung điểm của $$AB$$. Trong hệ trục $$Oxy$$ với $$Ox \equiv \Delta$$, ta xét các điểm $$A(-1; 0), \, B(1; 0), \, I(0; 2)$$. Điểm $$M$$ di động trên $$Ox$$: $$M(x; 0), \, x \in \mathbb{R}$$.

![Nửa đường tròn (α) đường kính MN luôn tiếp xúc với đường tròn cố định (I; 1)](/public/epsilon/so-15/figures/fig11-6.svg)

Ta có $$\overline{MA} = -(x + 1)$$, $$\overline{MB} = 1 - x$$ và $$k = \frac{-(x+1)}{1-x} = \frac{x+1}{x-1}$$. Suy ra

$$\overrightarrow{BN} = \frac{x+1}{x-1} \cdot \overrightarrow{BA} \Rightarrow x_N - 1 = \frac{-2(x+1)}{x-1} \Rightarrow x_N = \frac{-(x+3)}{x-1} \Rightarrow N\left(\frac{-(x+3)}{x-1}; 0\right).$$

Tọa độ trung điểm $$K$$ của $$MN$$ là $$K\left(\frac{x^2 - 2x - 3}{2(x-1)}; 0\right)$$. Xét nửa đường tròn $$(\alpha)$$ tâm $$K$$, đường kính $$MN$$ nằm phía trên $$Ox$$. Ta sẽ chứng minh $$(\alpha)$$ luôn tiếp xúc với đường tròn $$(I; 1)$$ với mọi $$x$$. Thật vậy, ta có

$$IK^2 = \left\lvert \frac{x^2 - 2x - 3}{2(x-1)} \right\rvert^2 + 4 = \frac{\left[(x-1)^2 - 4\right]^2 + 16(x-1)^2}{4(x-1)^2} = \frac{\left[(x-1)^2 + 4\right]^2}{4(x-1)^2}$$

$$\Rightarrow IK = \frac{(x-1)^2 + 4}{2\lvert x-1 \rvert}.$$

Độ dài $$MN$$ là $$MN = \frac{x^2 + 3}{\lvert x-1 \rvert}$$ còn bán kính của $$(\alpha)$$ là $$R = \frac{x^2 + 3}{2\lvert x-1 \rvert}$$. Xét các trường hợp:

1. Nếu $$x > 1$$ thì $$IK = \frac{(x-1)^2 + 4}{2(x-1)}, \, R = \frac{x^2 + 3}{2(x-1)}$$, suy ra

$$R - 1 = \frac{x^2 + 3}{2(x-1)} - 1 = \frac{x^2 - 2x + 5}{2(x-1)} = \frac{(x-1)^2 + 4}{2(x-1)} = IK.$$

Suy ra $$(\alpha)$$ và $$(I; 1)$$ tiếp xúc trong với nhau.

2. Nếu $$x < 1$$ thì $$IK = \frac{(x-1)^2 + 4}{2(1-x)}, \, R = \frac{x^2 + 3}{2(1-x)}$$, suy ra

$$R + 1 = \frac{x^2 + 3}{2(1-x)} + 1 = \frac{x^2 - 2x + 5}{2(1-x)} = \frac{(x-1)^2 + 4}{2(1-x)} = IK.$$

Suy ra $$(\alpha)$$ và $$(I; 1)$$ tiếp xúc ngoài với nhau.

3. Nếu $$x = 1$$ thì $$(\alpha)$$ suy biến thành một tia gốc $$B$$, vuông góc $$Ox$$, hướng theo chiều dương của $$Oy$$; đó cũng chính là tiếp tuyến của $$(I; 1)$$.

Vậy nửa đường tròn $$(\alpha)$$ luôn tiếp xúc với đường tròn $$(I; 1)$$ cố định. Ta có đpcm.

---

**Bài toán 6.** Giả sử $$M$$ là một điểm nằm trên đoạn thẳng $$AB$$ cho trước. Về một phía của đường thẳng $$AB$$, dựng ba nửa đường tròn có đường kính lần lượt là $$AM, BM, AB$$. Gọi $$I, r$$ lần lượt là tâm và bán kính của đường tròn nội tiếp tam giác cong $$ABM$$ (có cạnh cong là các nửa đường tròn vừa dựng). Chứng minh rằng khi $$M$$ chuyển động trên $$AB$$ thì quỹ tích của $$I$$ là một cung của elip mà dây của nó đi qua một trong hai tiêu điểm của elip đó.

*Lời giải.* Gọi $$O, D, E$$ lần lượt là tâm của các nửa đường tròn đường kính $$AB, AM, BM$$. Không mất tính tổng quát, giả sử $$AM \le BM$$. Đặt $$AB = 2a, \, AM = 2x, \, 0 \le 2x \le a$$. Ta tính được

$$BM = 2a - 2x, \quad ME = a - x, \quad DE = \frac{1}{2}AB = a, \quad OM = a - 2x, \quad OD = a - x, \quad OE = x.$$

Ta sẽ tính $$r$$ theo $$a$$ và $$x$$.

![Quỹ tích tâm I của đường tròn nội tiếp hình vành khăn (arbelos) ABM là cung elip](/public/epsilon/so-15/figures/fig11-7.svg)

Gọi $$H$$ là hình chiếu của $$I$$ trên $$AB$$. Gọi $$O'$$ là điểm nằm trên đường trung trực của $$AB$$, khác phía với các nửa đường tròn và $$OO' = \frac{4a}{3}$$; $$K$$ là hình chiếu của $$I$$ lên đường trung trực của $$AB$$. Rõ ràng, $$O'$$ là điểm cố định. Theo định lí Pythagores, ta có

$$\begin{aligned}
HE^2 - HD^2 &= IE^2 - ID^2 \iff (HE + HD)(HE - HD) = (r + a - x)^2 - (r + x)^2 \\
&\iff DE(HE - HD) = (a - 2x)(a + 2r) \iff HE - HD = \frac{(a - 2x)(a + 2r)}{a}
\end{aligned}$$

và

$$\begin{aligned}
HD^2 - HO^2 &= ID^2 - IO^2 \iff (HD + HO)(HD - HO) = (x + r)^2 - (a - r)^2 \\
&\iff OD(HD - HO) = (x + a)(x + 2r - a) \iff HD - HO = \frac{(x + a)(x + 2r - a)}{a - x}.
\end{aligned}$$

Suy ra

$$OE = HE - HO = \frac{(a - 2x)(a + 2r)}{a} + \frac{(x + a)(x + 2r - a)}{a - x},$$

mà $$OE = x$$ nên ta có đẳng thức

$$\begin{aligned}
\frac{(a - 2x)(a + 2r)}{a} + \frac{(x + a)(x + 2r - a)}{a - x} &= x \\
\iff (a - 2x) + \frac{2r(a - 2x)}{a} - (x + a) + \frac{2r(x + a)}{a - x} &= x \\
\iff 2r\left[\frac{a - 2x}{a} + \frac{x + a}{a - x}\right] &= 4x \\
\iff r \cdot \left[\frac{2a^2 - 2ax + 2x^2}{a(a - x)}\right] &= 2x \\
\iff r &= \frac{ax(a - x)}{a^2 - ax + x^2}.
\end{aligned}$$

Do đó

$$IO = a - r = a - \frac{ax(a - x)}{a^2 - ax + x^2} = \frac{a(a^2 - 2ax + 2x^2)}{a^2 - ax + x^2}.$$

Ta có

$$\begin{aligned}
IK = HO &= \frac{1}{2}\left[(HO + HD) - (HD - HO)\right] = \frac{1}{2}\left[(a - x) - \frac{(x + a)(x + 2r - a)}{a - x}\right] \\
&= \frac{1}{2}\left[(a - x) - \frac{(x + a)\left(x - a + \frac{2ax(a - x)}{a^2 - ax + x^2}\right)}{a - x}\right] \\
&= \frac{1}{2}\left[(a - x) - (x + a)\left(\frac{2ax}{a^2 - ax + x^2} - 1\right)\right] = \frac{a^2(a - 2x)}{a^2 - ax + x^2} \\
\Rightarrow OK^2 = IO^2 - IK^2 &= \left[\frac{a(a^2 - 2ax + 2x^2)}{a^2 - ax + x^2}\right]^2 - \left[\frac{a^2(a - 2x)}{a^2 - ax + x^2}\right]^2 = \frac{4a^2 x^2(a - x)^2}{(a^2 - ax + x^2)^2} \\
\Rightarrow OK &= \frac{2ax(a - x)}{a^2 - ax + x^2}.
\end{aligned}$$

Do đó

$$O'K = OK + OO' = \frac{2ax(a - x)}{a^2 - ax + x^2} + \frac{4a}{3} = \frac{6ax(a - x) + 4a(a^2 - ax + x^2)}{3(a^2 - ax + x^2)} = \frac{2a(2a^2 + ax - x^2)}{3(a^2 - ax + x^2)}.$$

Suy ra:

$$\begin{aligned}
IO'^2 = O'K^2 + IK^2 &= \left[\frac{2a(2a^2 + ax - x^2)}{3(a^2 - ax + x^2)}\right]^2 + \left[\frac{a^2(a - 2x)}{a^2 - ax + x^2}\right]^2 \\
&= \frac{4a^2(2a^2 + ax - x^2)^2 + 9a^4(a - 2x)^2}{9(a^2 - ax + x^2)^2} \\
&= \frac{4a^2(4a^4 + x^4 + 4a^3 x - 3a^2 x^2 - 2ax^3) + 9a^4(a^2 - 4ax + 4x^2)}{9(a^2 - ax + x^2)^2} \\
&= \frac{a^2(25a^4 + 4x^4 + 24a^2 x^2 - 20a^3 x - 8ax^3)}{9(a^2 - ax + x^2)^2} \\
&= \frac{a^2(5a^2 - 2ax + 2x^2)^2}{9(a^2 - ax + x^2)^2} \Rightarrow IO' = \frac{a(5a^2 - 2ax + 2x^2)}{3(a^2 - ax + x^2)}.
\end{aligned}$$

Từ đó, ta được

$$IO + IO' = \frac{a(a^2 - 2ax + 2x^2)}{a^2 - ax + x^2} + \frac{a(5a^2 - 2ax + 2x^2)}{3(a^2 - ax + x^2)} = \frac{3a(a^2 - 2ax + 2x^2) + a(5a^2 - 2ax + 2x^2)}{3(a^2 - ax + x^2)} = \frac{8a(a^2 - ax + x^2)}{3(a^2 - ax + x^2)} = \frac{8a}{3}$$

là không đổi. Do $$O, O'$$ cố định và tổng khoảng cách từ $$I$$ đến hai điểm này không đổi nên $$I$$ thuộc elip có hai tiêu điểm là $$O$$ và $$O'$$. Hơn nữa, ta thấy $$I$$ luôn nằm trong nửa đường tròn $$(O)$$; khi $$M$$ trùng với $$A$$ hay $$B$$ thì $$r = 0$$ nên $$I$$ chỉ di động trên cung $$AB$$ nằm trong nửa đường tròn của elip, dây của cung elip này chính là $$AB$$ nên rõ ràng nó đi qua $$O$$.

Vậy quỹ tích của $$I$$ là cung elip có dây cung đi qua một trong hai tiêu điểm của nó (đpcm).

---

**Bài toán 7.** Cho tam giác $$ABC$$ nhọn không cân có cạnh $$BC = a, \, CA = b, \, AB = c$$ nội tiếp đường tròn $$(O)$$. Gọi $$M, N, P$$ lần lượt là trung điểm các cạnh $$BC, CA, AB$$. Các điểm $$A', B', C'$$ lần lượt trên các đường $$OM, ON, OP$$ sao cho cặp vector sau đồng thời cùng hướng hoặc ngược hướng $$\left(\overrightarrow{MO}, \overrightarrow{MA'}\right), \left(\overrightarrow{NO}, \overrightarrow{NB'}\right), \left(\overrightarrow{PO}, \overrightarrow{PC'}\right)$$ và độ dài của các vector $$\overrightarrow{MA'}, \overrightarrow{NB'}, \overrightarrow{PC'}$$ bằng nhau và bằng $$k \ge 0$$. Xác định tất cả các giá trị của $$k$$ để các đường thẳng $$AA', BB', CC'$$ đồng quy tại một điểm.

*Lời giải.* Không mất tính tổng quát, ta giả sử $$a > b > c$$. Ta sẽ giải bài toán trong hai trường hợp:

1. Nếu các vector $$\left(\overrightarrow{MO}, \overrightarrow{MA'}\right), \left(\overrightarrow{NO}, \overrightarrow{NB'}\right), \left(\overrightarrow{PO}, \overrightarrow{PC'}\right)$$ đồng thời ngược hướng.

![Trường hợp 1: Các vector ngược hướng](/public/epsilon/so-15/figures/fig11-8.svg)

Gọi $$H$$ là hình chiếu của $$A$$ lên $$BC$$, khi đó, $$H$$ nằm giữa $$B$$ và $$M$$. Ta tính được

$$HB = AB \cdot \cos B = \frac{c(c^2 + a^2 - b^2)}{2ca} = \frac{c^2 + a^2 - b^2}{2a}.$$

Tương tự, ta cũng có $$HC = \frac{c^2 + b^2 - a^2}{2a}$$ *(ghi chú: đúng ra là $$\frac{a^2 + b^2 - c^2}{2a}$$)*, suy ra $$HM = HC - MC = \frac{b^2 - c^2}{2a}$$. Gọi $$I$$ là giao điểm của $$AA'$$ với $$BC$$ thì $$I$$ nằm giữa $$H$$ và $$M$$. Theo định lí Thales, ta có

$$\frac{IH}{IM} = \frac{AH}{MA'} \Rightarrow \frac{IH}{IM} = \frac{h_a}{k} \Rightarrow IH = \frac{MH \cdot h_a}{k + h_a}.$$

Ta cũng có $$IM = \frac{MH \cdot k}{k + h_a}$$. Ta tính được

$$IB = MB - IM = \frac{a}{2} - \frac{MH \cdot k}{k + h_a} = \frac{ka + a h_a - 2k \cdot HM}{2(k + h_a)}.$$

Tương tự

$$IC = a - \frac{ka + a h_a - 2k \cdot HM}{2(k + h_a)} = \frac{ka + a h_a + 2k \cdot HM}{2(k + h_a)}.$$

Suy ra:

$$\frac{IB}{IC} = \frac{ka + a h_a - 2k \cdot HM}{ka + a h_a + 2k \cdot HM} = \frac{2S + k\left(a - \frac{b^2 - c^2}{a}\right)}{2S + k\left(a + \frac{b^2 - c^2}{a}\right)} = \frac{2aS + k(a^2 + c^2 - b^2)}{2aS + k(a^2 + b^2 - c^2)}.$$

Nếu đặt $$t_a = b^2 + c^2 - a^2, \, t_b = c^2 + a^2 - b^2, \, t_c = a^2 + b^2 - c^2$$ thì đẳng thức trên viết lại ở dạng rút gọn là

$$\frac{IB}{IC} = \frac{2aS + k t_b}{2aS + k t_c}.$$

Hoàn toàn tương tự, nếu gọi $$J$$ và $$K$$ lần lượt là giao điểm của $$BB', CC'$$ với $$AC, AB$$ thì ta có

$$\frac{JC}{JA} = \frac{2bS + k t_c}{2bS + k t_a}, \quad \frac{KA}{KB} = \frac{2cS + k t_a}{2cS + k t_b}.$$

Theo định lí Ceva, các đường thẳng $$AA', BB', CC'$$ đồng quy khi và chỉ khi

$$\frac{IB}{IC}\frac{JC}{JA}\frac{KA}{KB} = 1 \iff \frac{2aS + k t_b}{2aS + k t_c} \cdot \frac{2bS + k t_c}{2bS + k t_a} \cdot \frac{2cS + k t_a}{2cS + k t_b} = 1.$$

Đẳng thức trên tương đương

$$(2aS + k t_b)(2bS + k t_c)(2cS + k t_a) = (2aS + k t_c)(2bS + k t_a)(2cS + k t_b).$$

Đặt $$P(a, b, c) = (2aS + k t_b)(2bS + k t_c)(2cS + k t_a) - (2aS + k t_c)(2bS + k t_a)(2cS + k t_b)$$ thì ta thấy $$P(t, t, c) = P(t, c, t) = P(c, t, t) = P(a, b, -a-b) = 0$$ nên đa thức trên có thể phân tích thành nhân tử có dạng

$$P(a, b, c) = (a - b)(b - c)(c - a)(a + b + c)Q(a, b, c).$$

Thực hiện phép tách và rút gọn, ta tìm được $$Q(a, b, c) = kS(ka + kb + kc + S)$$ nên đẳng thức ở trên tương đương với

$$kS(a - b)(b - c)(c - a)(a + b + c)(ka + kb + kc + S) = 0.$$

Do tam giác này nhọn không cân nên $$(a - b)(b - c)(c - a) \neq 0$$ và do đó, chỉ có $$k = 0$$ là thỏa mãn. Dễ thấy khi đó, các đoạn $$AA', BB', CC'$$ chính là các đường trung tuyến của tam giác nên chúng phải đồng quy.

2. Nếu các vector $$\left(\overrightarrow{MO}, \overrightarrow{MA'}\right), \left(\overrightarrow{NO}, \overrightarrow{NB'}\right), \left(\overrightarrow{PO}, \overrightarrow{PC'}\right)$$ đồng thời cùng hướng.

Ta xét trường hợp các điểm $$A', B', C'$$ đều nằm trong tam giác. Giả sử $$D$$ là giao điểm của $$AA'$$ với cạnh $$BC$$. Ta sẽ tính tỉ lệ $$\frac{DB}{DC}$$. Tương tự trên, ta cũng có

$$\frac{MD}{HD} = \frac{k}{h_a} \Rightarrow \frac{MD}{HM} = \frac{k}{h_a - k} \Rightarrow MD = \frac{k}{h_a - k}\frac{b^2 - c^2}{2a} = \frac{k(b^2 - c^2)}{2a(h_a - k)}.$$

![Trường hợp 2: Các vector cùng hướng và điểm A' nằm trong tam giác](/public/epsilon/so-15/figures/fig11-9.svg)

Suy ra

$$DB = \frac{k(b^2 - c^2)}{2a(h_a - k)} + \frac{a}{2} = \frac{2aS - k(c^2 + a^2 - b^2)}{2a(h_a - k)}.$$

Tương tự, ta cũng tính được

$$DC = \frac{a}{2} - \frac{k(b^2 - c^2)}{2a(h_a - k)} = \frac{2aS - k(b^2 + a^2 - c^2)}{2a(h_a - k)}.$$

Do đó $$\frac{DB}{DC} = \frac{2aS - k t_b}{2aS - k t_c}$$. Giả sử $$E, F$$ lần lượt là giao điểm của $$BB', CC'$$ với các cạnh đối diện. Tương tự trên, ta cũng tính được

$$\frac{EC}{EA} = \frac{2bS - k t_c}{2bS - k t_a}, \quad \frac{FA}{FB} = \frac{2cS - k t_a}{2cS - k t_b}.$$

Nhân tương ứng các đẳng thức này lại để tìm điều kiện của các đoạn thẳng $$AD, BE, CF$$ đồng quy, ta có

$$\begin{aligned}
\frac{2aS - k t_b}{2aS - k t_c} \cdot \frac{2bS - k t_c}{2bS - k t_a} \cdot \frac{2cS - k t_a}{2cS - k t_b} &= 1 \\
\iff (2aS - k t_b)(2bS - k t_c)(2cS - k t_a) &= (2aS - k t_c)(2bS - k t_a)(2cS - k t_b).
\end{aligned}$$

Phân tích biểu thức này thành nhân tử tương tự như trên, ta có

$$4kS(a - b)(b - c)(c - a)(a + b + c)(ka + kb + kc - 2S) = 0.$$

Dễ thấy rằng $$S(a - b)(b - c)(c - a) \neq 0$$ và $$k = 0$$ đã xét ở trên nên $$ka + kb + kc - 2S = 0$$ hay $$k = \frac{2S}{a + b + c} = r$$ là bán kính đường tròn nội tiếp tam giác $$ABC$$. Ta thấy rằng trường hợp các đoạn thẳng nằm ngoài tam giác cũng được xử lí tương tự bằng cách dùng độ dài đại số hoặc xét các trường hợp.

Khi đã kiểm tra hết các trường hợp, ta có kết luận sau:

- Nếu $$\left(\overrightarrow{MO}, \overrightarrow{MA'}\right), \left(\overrightarrow{NO}, \overrightarrow{NB'}\right), \left(\overrightarrow{PO}, \overrightarrow{PC'}\right)$$ đồng thời cùng hướng thì $$k = r$$.
- Nếu $$\left(\overrightarrow{MO}, \overrightarrow{MA'}\right), \left(\overrightarrow{NO}, \overrightarrow{NB'}\right), \left(\overrightarrow{PO}, \overrightarrow{PC'}\right)$$ đồng thời ngược hướng thì $$k = 0$$.

## 3. Vận dụng việc dựng hệ trục tọa độ

**Bài toán 8.** *(Việt Nam TST 1995)* Cho tam giác $$ABC$$ có $$AB = c, \, BC = a, \, CA = b$$. Lấy sáu điểm $$A_1, A_2, B_1, B_2, C_1, C_2$$ phân biệt không trùng với $$A, B, C$$ và các điểm $$A_1, A_2$$ thuộc đường thẳng $$BC$$, $$B_1, B_2$$ thuộc đường thẳng $$CA$$, các điểm $$C_1, C_2$$ thuộc đường thẳng $$AB$$. Gọi $$\alpha, \beta, \gamma$$ là các số thực xác định bởi

$$\overrightarrow{A_1 A_2} = \frac{\alpha}{a}\overrightarrow{BC}, \quad \overrightarrow{B_1 B_2} = \frac{\beta}{b}\overrightarrow{CA}, \quad \overrightarrow{C_1 C_2} = \frac{\gamma}{c}\overrightarrow{AB}.$$

Xét các đường tròn ngoại tiếp các tam giác $$AB_1C_1, AB_2C_2, BC_1A_1, BC_2A_2, CA_1B_1, CA_2B_2$$ và gọi $$d_A, d_B, d_C$$ lần lượt là các trục đẳng phương của cặp đường tròn đi qua $$A, B, C$$. Chứng minh rằng: $$d_A, d_B, d_C$$ đồng quy khi và chỉ khi $$a\alpha + b\beta + c\gamma \neq 0$$.

*Lời giải.* Trước hết, ta nêu định nghĩa sau: Cho tam giác $$ABC$$ và điểm $$M$$ bất kì, *khoảng cách đại số* từ $$M$$ đến $$BC$$ là khoảng cách từ $$M$$ đến $$BC$$ nhận thêm dấu $$+$$ nếu $$M$$ cùng phía với $$A$$ so với $$BC$$ và nhận thêm dấu $$-$$ trong trường hợp ngược lại. Tương tự với khoảng cách từ $$M$$ đến $$CA$$ và $$AB$$. Dễ thấy các số $$\alpha, \beta, \gamma$$ đã cho khác $$0$$ do các điểm $$A_1, A_2, B_1, B_2, C_1, C_2$$ là phân biệt.

Xét cặp đường tròn ngoại tiếp tam giác $$AB_1C_1, AB_2C_2$$; ta sẽ chứng minh rằng trục đẳng phương của chúng chính là tập hợp các điểm có khoảng cách đại số đến $$AB$$ và $$AC$$ tỉ lệ với $$\gamma, \beta$$.

Thật vậy, trong hệ trục tọa độ vuông góc $$Oxy$$ lấy điểm $$A(0; 0)$$, $$B$$ thuộc chiều dương của $$Ox$$ và $$\left(\overrightarrow{AB}, \overrightarrow{AC}\right) = \varphi$$, $$0^\circ < \varphi < 180^\circ$$. Khi đó: $$\frac{\overrightarrow{AB}}{c} = (1, 0)$$, $$\frac{\overrightarrow{AC}}{b} = (\cos\varphi, \sin\varphi)$$ *(hoặc đặt tọa độ $$B_1(b_1\cot\varphi, b_1), \dots$$ trong hệ trục quay)*. Đặt

$$B_1(b_1\cot\varphi, b_1), \quad B_2(b_2\cot\varphi, b_2), \quad C_1(c_1, 0), \quad C_2(c_2, 0), \quad b_1, b_2 \neq 0, \, b_1 \neq b_2, \, c_1, c_2 \neq 0, \, c_1 \neq c_2.$$

Mà $$\overrightarrow{B_1 B_2} = \frac{\beta}{b}\overrightarrow{CA} \Rightarrow ((b_2 - b_1)\cot\varphi; b_2 - b_1) = \beta(-\cos\varphi; \sin\varphi)$$ *(với $$\frac{\overrightarrow{CA}}{b} = (-\cos\varphi; \sin\varphi)$$, suy ra $$b_2 - b_1 = \beta\sin\varphi$$)*; $$\overrightarrow{C_1 C_2} = \frac{\gamma}{c}\overrightarrow{AB} \Rightarrow (c_2 - c_1; 0) = \gamma(1; 0) \Rightarrow c_2 - c_1 = \gamma$$. Đường tròn $$(AB_1C_1)$$ đi qua hai điểm $$A$$ và $$C_1$$ nên phương trình có dạng là

$$x^2 + y^2 - c_1 x - \lambda_1 y = 0, \quad \lambda_1 \in \mathbb{R},$$

nó cũng đi qua $$B_1$$ nên

$$\lambda_1 = \frac{b_1 - c_1\sin\varphi\cos\varphi}{\sin^2\varphi}.$$

Hoàn toàn tương tự, $$(AB_2C_2)$$ có phương trình là

$$x^2 + y^2 - c_2 x - \lambda_2 y = 0 \quad \text{với} \quad \lambda_2 = \frac{b_2 - c_2\sin\varphi\cos\varphi}{\sin^2\varphi}.$$

Trục đẳng phương của hai đường tròn này là:

$$(c_2 - c_1)x + (\lambda_2 - \lambda_1)y = 0 \iff \gamma x - \frac{\beta + \gamma\cos\varphi}{\sin\varphi}y = 0 \Rightarrow \frac{y}{x\sin\varphi - y\cos\varphi} = \frac{\gamma}{\beta}.$$

![Các cặp đường tròn ngoại tiếp và trục đẳng phương đồng quy](/public/epsilon/so-15/figures/fig11-10.svg)

Hơn nữa, $$y$$ chính là khoảng cách đại số từ $$M(x, y)$$ đến $$AB$$; còn $$x\sin\varphi - y\cos\varphi$$ chính là khoảng cách đại số từ $$M(x, y)$$ đến $$AC$$. Tức là quỹ tích các điểm có khoảng cách đại số đến $$AB$$ và $$AC$$ tỉ lệ với $$\frac{\gamma}{\beta}$$ là trục đẳng phương của $$AB_1C_1, AB_2C_2$$. Nhận xét trên được chứng minh.

Với mỗi điểm $$M$$ trong mặt phẳng, kí hiệu $$X, Y, Z$$ là khoảng cách đại số từ $$M$$ đến các cạnh $$BC, CA, AB$$ thì dễ thấy rằng, ta luôn có $$aX + bY + cZ = 2S$$ (với $$S$$ là diện tích tam giác $$ABC$$) và ngược lại, mỗi bộ $$(X, Y, Z)$$ thỏa mãn $$aX + bY + cZ = 2S$$ xác định duy nhất $$1$$ điểm $$M$$.

Do đó, trục đẳng phương của các cặp đường tròn là:

$$(d_A) : \frac{Y}{\beta} = \frac{Z}{\gamma}, \quad (d_B) : \frac{Z}{\gamma} = \frac{X}{\alpha}, \quad (d_C) : \frac{X}{\alpha} = \frac{Y}{\beta}.$$

Suy ra, điểm chung của ba đường thẳng $$d_A, d_B, d_C$$ (nếu có) là nghiệm của hệ

$$\begin{cases} aX + bY + cZ = 2S \\ \frac{X}{\alpha} = \frac{Y}{\beta} = \frac{Z}{\gamma} \end{cases} \Rightarrow \frac{X}{\alpha} = \frac{Y}{\beta} = \frac{Z}{\gamma} = \frac{2S}{a\alpha + b\beta + c\gamma}.$$

Hệ này có nghiệm khi và chỉ khi $$a\alpha + b\beta + c\gamma \neq 0$$ hay ba đường thẳng $$d_A, d_B, d_C$$ đồng quy khi và chỉ khi $$a\alpha + b\beta + c\gamma \neq 0$$. Ta có đpcm. $$\square$$

---

**Bài toán 9.** *(Tổng quát của bài Việt Nam TST 2009)* Trên mặt phẳng cho đoạn thẳng $$AB$$ cố định và $$M$$ là một điểm không nằm trên đường thẳng đi qua $$A$$ và $$B$$. Gọi $$N$$ là một điểm bất kì trên phân giác của góc $$AMB$$. Đường phân giác ngoài góc $$AMB$$ cắt các đường thẳng $$NA, NB$$ lần lượt tại $$P, Q$$. Đường thẳng $$MA$$ cắt đường tròn đường kính $$NQ$$ tại $$R$$, đường thẳng $$MB$$ cắt đường tròn đường kính $$NP$$ tại $$S$$ và $$R, S$$ khác $$M$$. Chứng minh rằng đường trung tuyến ứng với đỉnh $$N$$ của tam giác $$NRS$$ luôn đi qua một điểm cố định với mọi vị trí của $$M$$ và $$N$$.

*Lời giải.* Chọn hệ trục tọa độ với gốc tọa độ trùng với $$M$$ và đường thẳng $$PQ$$ chính là trục hoành.

![Minh họa Bài toán 9: N, O, K thẳng hàng](/public/epsilon/so-15/figures/fig11-11.svg)

Đặt $$P(-b; 0), \, Q(c; 0), \, N(0; a)$$ với $$a, b, c > 0$$. Do $$MN$$ là phân giác của góc $$\angle AMB$$ nên $$MA$$ đối xứng với $$MB$$ qua trục tung $$MN$$. Suy ra ta có thể gọi $$\overrightarrow{u_1} = (d; 1)$$ là vector chỉ phương của đường thẳng đi qua $$M$$ và cắt $$NQ$$ ở $$B$$, $$\overrightarrow{u_2} = (-d; 1)$$ là vector chỉ phương của đường thẳng đi qua $$M$$ và cắt $$NP$$ ở $$A$$. Phương trình đường thẳng $$NQ$$ là $$\frac{x}{c} + \frac{y}{a} = 1 \iff ax + cy = ca$$, phương trình đường thẳng qua $$M$$ và có vector chỉ phương là $$\overrightarrow{u_1} = (d; 1)$$ là $$x = dy$$. Tọa độ của $$B$$ chính là nghiệm của hệ

$$\begin{cases} ax + cy = ca \\ x = dy \end{cases} \iff \begin{cases} (ad + c)y = ca \\ x = dy \end{cases} \iff \begin{cases} y = \frac{ca}{ad + c} \\ x = \frac{cda}{ad + c} \end{cases}$$

Do đó, tọa độ của $$B$$ là $$B\left(\frac{cda}{ad+c}; \frac{ca}{ad+c}\right)$$. Tương tự, ta tính được $$A\left(\frac{-bda}{ad+b}; \frac{ba}{ad+b}\right)$$. Phương trình đường tròn đường kính $$NP$$ là

$$\left(x + \frac{b}{2}\right)^2 + \left(y - \frac{a}{2}\right)^2 = \frac{a^2 + b^2}{4} \iff x^2 + y^2 + bx - ay = 0.$$

Giao điểm $$S$$ của đường thẳng $$MB$$ với đường tròn này có tọa độ thỏa mãn hệ phương trình

$$\begin{cases} x^2 + y^2 + bx - ay = 0 \\ x = dy \end{cases} \iff \begin{cases} d^2 y^2 + y^2 + bdy - ay = 0 \\ x = dy \end{cases} \iff \begin{cases} y = \frac{a - bd}{d^2 + 1} \\ x = \frac{d(a - bd)}{d^2 + 1} \end{cases}$$

Do đó, tọa độ của $$S$$ là $$S\left(\frac{d(a-bd)}{d^2+1}; \frac{a-bd}{d^2+1}\right)$$. Tương tự, tọa độ giao điểm $$R$$ là $$R\left(\frac{d(-a+cd)}{d^2+1}; \frac{a-cd}{d^2+1}\right)$$. Tọa độ trung điểm $$O$$ (hay $$I$$) của $$AB$$ chính là

$$I\left(\frac{1}{2}\left[\frac{cda}{ad+c} - \frac{bda}{ad+b}\right]; \frac{1}{2}\left[\frac{ca}{ad+c} + \frac{ba}{ad+b}\right]\right)$$

hay

$$I\left(\frac{a^2 d^2(c - b)}{2(ad + b)(ad + c)}; \frac{a(abd + acd + 2bc)}{2(ad + b)(ad + c)}\right).$$

Ta có

$$\overrightarrow{NI} = \left(\frac{a^2 d^2(c - b)}{2(ad + b)(ad + c)}; \frac{-a^2 d(b + c + 2ad)}{2(ad + b)(ad + c)}\right) \parallel (d(c - b); -(b + c + 2ad)).$$

Gọi $$K$$ là trung điểm $$RS$$ thì tọa độ của $$K$$ là $$K\left(\frac{d^2(c - b)}{2(d^2 + 1)}; \frac{2a - bd - dc}{2(d^2 + 1)}\right)$$. Ta cũng có

$$\overrightarrow{NK} = \left(\frac{d^2(c - b)}{2(d^2 + 1)}; \frac{-d(2ad + b + c)}{2(d^2 + 1)}\right) \parallel (d(c - b); -(2ad + b + c)).$$

Dễ thấy rằng $$\overrightarrow{NI}$$ cùng phương với $$\overrightarrow{NK}$$ nên ba điểm $$N, I, K$$ thẳng hàng. Ta có đpcm. $$\square$$

---

**Bài toán 10.** *(Việt Nam TST 1990)* Cho tứ diện mà mỗi cặp cạnh đối đều có tích độ dài là $$\ell$$. Gọi góc giữa các cặp cạnh đó là $$\alpha, \beta, \gamma$$ và các bán kính của các đường tròn ngoại tiếp các mặt của tứ diện là $$R_1, R_2, R_3, R_4$$. Chứng minh rằng:

$$\sin^2\alpha + \sin^2\beta + \sin^2\gamma \ge \frac{\ell}{\sqrt{R_1 R_2 R_3 R_4}}.$$

*Lời giải.* Xét tứ diện $$A_1 A_2 A_3 A_4$$ và kí hiệu $$a_{ij} = \lvert A_i A_j \rvert, \, 1 \le i, j \le 4, \, i \neq j$$. Gọi $$\alpha, \beta, \gamma$$ lần lượt là các góc tạo bởi các cặp cạnh chéo nhau là $$A_1 A_2, A_3 A_4$$; $$A_1 A_3, A_2 A_4$$; $$A_1 A_4, A_2 A_3$$; $$S_1, S_2, S_3, S_4$$ và $$R_1, R_2, R_3, R_4$$ lần lượt là diện tích và bán kính đường tròn ngoại tiếp của các tam giác $$A_2 A_3 A_4, A_3 A_4 A_1, A_4 A_1 A_2, A_1 A_2 A_3$$. Trước hết, ta sẽ chứng minh đẳng thức sau:

$$4\left(S_1^2 + S_2^2 + S_3^2 + S_4^2\right) = (a_{12} \cdot a_{34} \cdot \sin\alpha)^2 + (a_{13} \cdot a_{24} \cdot \sin\beta)^2 + (a_{14} \cdot a_{23} \cdot \sin\gamma)^2.$$

![Tứ diện ABCD trong không gian Oxyz](/public/epsilon/so-15/figures/fig11-12.svg)

Thật vậy, trong không gian $$Oxyz$$, xét tứ diện $$A_1 A_2 A_3 A_4$$ có tọa độ các đỉnh là

$$A_1(a_1, 0, 0), \quad A_2(0, a_2, 0), \quad A_3(0, 0, a_3), \quad A_4(x, y, z).$$

Khi đó $$\overrightarrow{A_1 A_2} = (-a_1, a_2, 0), \, \overrightarrow{A_1 A_3} = (-a_1, 0, a_3)$$, suy ra

$$4S_4^2 = S_{A_1 A_2 A_3}^2 = \left\lvert \overrightarrow{A_1 A_2} \times \overrightarrow{A_1 A_3} \right\rvert^2 = a_1^2 a_2^2 + a_2^2 a_3^2 + a_3^2 a_1^2.$$

Ta cũng có $$\overrightarrow{A_1 A_4} = (x - a_1, y, z), \, \overrightarrow{A_2 A_4} = (x, y - a_2, z)$$, suy ra

$$\overrightarrow{A_1 A_4} \times \overrightarrow{A_2 A_4} = (yz - z(y - a_2), (x - a_1)z - zx, (x - a_1)(y - a_2) - xy) = (za_2, -za_1, -a_1 y - a_2 x + a_1 a_2).$$

Do đó

$$\Rightarrow 4S_3^2 = \left\lvert \overrightarrow{A_1 A_4} \times \overrightarrow{A_2 A_4} \right\rvert^2 = z^2(a_1^2 + a_2^2) + (xa_2 + ya_1 - a_1 a_2)^2.$$

Tương tự, ta có

$$4S_2^2 = \left\lvert \overrightarrow{A_2 A_4} \times \overrightarrow{A_3 A_4} \right\rvert^2 = y^2(a_3^2 + a_1^2) + (xa_3 + za_1 - a_1 a_3)^2$$

và

$$4S_1^2 = \left\lvert \overrightarrow{A_3 A_4} \times \overrightarrow{A_1 A_4} \right\rvert^2 = x^2(a_2^2 + a_3^2) + (ya_3 + za_2 - a_2 a_3)^2.$$

Từ $$a_{12} a_{34} = a_{13} a_{24} = a_{14} a_{23} = \ell$$, ta có:

$$\begin{aligned}
\ell^2(\sin^2\alpha + \sin^2\beta + \sin^2\gamma) &= 4(S_1^2 + S_2^2 + S_3^2 + S_4^2) \\
&= 4\left[\left(\frac{a_{12} a_{23} a_{31}}{4R_4}\right)^2 + \left(\frac{a_{23} a_{34} a_{42}}{4R_1}\right)^2 + \left(\frac{a_{34} a_{41} a_{13}}{4R_2}\right)^2 + \left(\frac{a_{41} a_{12} a_{24}}{4R_3}\right)^2\right] \\
&\ge 4 \sqrt[4]{\left(\frac{a_{12} a_{23} a_{31}}{4R_4}\right)^2 \cdot \left(\frac{a_{23} a_{34} a_{42}}{4R_1}\right)^2 \cdot \left(\frac{a_{34} a_{41} a_{13}}{4R_2}\right)^2 \cdot \left(\frac{a_{41} a_{12} a_{24}}{4R_3}\right)^2} \\
&= \frac{\sqrt[4]{(a_{12} \cdot a_{23} \cdot a_{34} \cdot a_{41} \cdot a_{13} \cdot a_{24})^4}}{\sqrt{R_1 R_2 R_3 R_4}} = \frac{\ell^3}{\sqrt{R_1 R_2 R_3 R_4}}.
\end{aligned}$$

Do đó: $$\sin^2\alpha + \sin^2\beta + \sin^2\gamma \ge \frac{\ell}{\sqrt{R_1 R_2 R_3 R_4}}$$. Đây chính là điều phải chứng minh.

## 4. Biến đổi vector

**Bài toán 11.** *(Việt Nam TST 1990)* Trong mặt phẳng cho đa giác lồi $$M_0 M_1 M_2 \dots M_{2n}$$ ($$n \ge 1$$) mà $$2n + 1$$ đỉnh cùng nằm trên một đường tròn $$(C)$$ có bán kính $$R$$. Giả sử điểm $$A$$ nằm trong đa giác lồi đó sao cho các góc $$\widehat{M_0 A M_1}, \widehat{M_1 A M_2}, \widehat{M_2 A M_3}, \dots, \widehat{M_{2n} A M_0}$$ đều bằng nhau và bằng $$\frac{2\pi}{2n+1}$$. Cho $$A$$ không trùng với tâm của $$(C)$$ và $$B$$ là điểm nằm trên $$(C)$$ sao cho $$AB$$ vuông góc với đường kính của $$(C)$$ đi qua $$A$$. Chứng minh rằng:

$$\frac{2n+1}{\frac{1}{AM_0} + \frac{1}{AM_1} + \frac{1}{AM_2} + \dots + \frac{1}{AM_{2n}}} < AB < \frac{AM_0 + AM_1 + AM_2 + \dots + AM_{2n}}{2n+1} < R.$$

*Lời giải.* Do các góc $$\widehat{M_0 A M_1}, \widehat{M_1 A M_2}, \dots, \widehat{M_{2n} A M_0}$$ đều bằng nhau và bằng $$\frac{2\pi}{2n+1}$$ nên nếu xét các vector đơn vị $$\overrightarrow{AM'_0}, \overrightarrow{AM'_1}, \overrightarrow{AM'_2}, \dots, \overrightarrow{AM'_{2n}}$$ lần lượt đặt trên các đoạn tương ứng là $$AM_0, AM_1, AM_2, \dots, AM_{2n}$$ thì đa giác $$M'_0 M'_1 M'_2 \dots M'_{2n}$$ là đều và có $$A$$ là trọng tâm. Do đó

$$\overrightarrow{AM'_0} + \overrightarrow{AM'_1} + \overrightarrow{AM'_2} + \dots + \overrightarrow{AM'_{2n}} = \vec{0}$$

hay

$$\frac{\overrightarrow{AM_0}}{AM_0} + \frac{\overrightarrow{AM_1}}{AM_1} + \frac{\overrightarrow{AM_2}}{AM_2} + \dots + \frac{\overrightarrow{AM_{2n}}}{AM_{2n}} = \vec{0}.$$

![Đa giác nội tiếp đường tròn (C) tâm O và điểm A bên trong](/public/epsilon/so-15/figures/fig11-13.svg)

Ta có:

$$\begin{aligned}
&OM_0 + OM_1 + \dots + OM_{2n} = OM_0 \cdot \frac{AM_0}{AM_0} + OM_1 \cdot \frac{AM_1}{AM_1} + \dots + OM_{2n} \cdot \frac{AM_{2n}}{AM_{2n}} \\
&\ge \frac{\overrightarrow{OM_0} \cdot \overrightarrow{AM_0}}{AM_0} + \frac{\overrightarrow{OM_1} \cdot \overrightarrow{AM_1}}{AM_1} + \frac{\overrightarrow{OM_2} \cdot \overrightarrow{AM_2}}{AM_2} + \dots + \frac{\overrightarrow{OM_{2n}} \cdot \overrightarrow{AM_{2n}}}{AM_{2n}} \\
&= \frac{\left(\overrightarrow{OA} + \overrightarrow{AM_0}\right)\overrightarrow{AM_0}}{AM_0} + \frac{\left(\overrightarrow{OA} + \overrightarrow{AM_1}\right)\overrightarrow{AM_1}}{AM_1} + \frac{\left(\overrightarrow{OA} + \overrightarrow{AM_2}\right)\overrightarrow{AM_2}}{AM_2} + \dots + \frac{\left(\overrightarrow{OA} + \overrightarrow{AM_{2n}}\right)\overrightarrow{AM_{2n}}}{AM_{2n}} \\
&= \overrightarrow{OA} \cdot \left(\frac{\overrightarrow{AM_0}}{AM_0} + \frac{\overrightarrow{AM_1}}{AM_1} + \frac{\overrightarrow{AM_2}}{AM_2} + \dots + \frac{\overrightarrow{AM_{2n}}}{AM_{2n}}\right) + \left(\frac{AM_0^2}{AM_0} + \frac{AM_1^2}{AM_1} + \frac{AM_2^2}{AM_2} + \dots + \frac{AM_{2n}^2}{AM_{2n}}\right) \\
&= AM_0 + AM_1 + AM_2 + \dots + AM_{2n}.
\end{aligned}$$

Suy ra

$$(2n + 1)R > AM_0 + AM_1 + AM_2 + \dots + AM_{2n} \iff R > \frac{AM_0 + AM_1 + AM_2 + \dots + AM_{2n}}{2n + 1}.$$

Tiếp theo, từ đẳng thức

$$\frac{\overrightarrow{AM_0}}{AM_0} + \frac{\overrightarrow{AM_1}}{AM_1} + \frac{\overrightarrow{AM_2}}{AM_2} + \dots + \frac{\overrightarrow{AM_{2n}}}{AM_{2n}} = \vec{0},$$

ta thấy rằng

$$\overrightarrow{OA}\left(\frac{1}{AM_0} + \frac{1}{AM_1} + \dots + \frac{1}{AM_{2n}}\right) = \frac{\overrightarrow{OM_0}}{AM_0} + \frac{\overrightarrow{OM_1}}{AM_1} + \dots + \frac{\overrightarrow{OM_{2n}}}{AM_{2n}} \iff \overrightarrow{OA}\sum_{i=0}^{2n}\frac{1}{AM_i} = \sum_{i=0}^{2n}\frac{\overrightarrow{OM_i}}{AM_i}.$$

Bình phương hai vế của đẳng thức này, ta được:

$$\begin{aligned}
OA^2\left(\sum_{i=0}^{2n}\frac{1}{AM_i}\right)^2 &= \left(\sum_{i=0}^{2n}\frac{\overrightarrow{OM_i}}{AM_i}\right)^2 \\
\iff OA^2\left(\sum_{i=0}^{2n}\frac{1}{AM_i^2} + 2\sum_{0 \le i < j \le 2n}\frac{1}{AM_i \cdot AM_j}\right) &= R^2\sum_{i=0}^{2n}\frac{1}{AM_i^2} + 2\sum_{0 \le i < j \le 2n}\frac{\overrightarrow{OM_i} \cdot \overrightarrow{OM_j}}{AM_i \cdot AM_j} \\
\iff (R^2 - OA^2)\sum_{i=0}^{2n}\frac{1}{AM_i^2} &= 2\sum_{0 \le i < j \le 2n}\frac{OA^2}{AM_i \cdot AM_j} - 2\sum_{0 \le i < j \le 2n}\frac{\overrightarrow{OM_i} \cdot \overrightarrow{OM_j}}{AM_i \cdot AM_j} \\
\iff AB^2\sum_{i=0}^{2n}\frac{1}{AM_i^2} &= 2\left(\sum_{0 \le i < j \le 2n}\frac{OA^2}{AM_i \cdot AM_j} - \sum_{0 \le i < j \le 2n}\frac{\overrightarrow{OM_i} \cdot \overrightarrow{OM_j}}{AM_i \cdot AM_j}\right) \quad (*)
\end{aligned}$$

Ta sẽ rút gọn tổng $$\sum_{0 \le i < j \le 2n}\frac{\overrightarrow{OM_i} \cdot \overrightarrow{OM_j}}{AM_i \cdot AM_j}$$. Ta vẫn sử dụng các tính chất của tích vô hướng:

$$\begin{aligned}
\sum_{0 \le i < j \le 2n}\frac{\overrightarrow{OM_i} \cdot \overrightarrow{OM_j}}{AM_i \cdot AM_j} &= \sum_{0 \le i < j \le 2n}\frac{\frac{OM_i^2 + OM_j^2 - M_i M_j^2}{2}}{AM_i \cdot AM_j} \\
&= \sum_{0 \le i < j \le 2n}\frac{R^2}{AM_i \cdot AM_j} - \frac{1}{2}\sum_{0 \le i < j \le 2n}\frac{M_i M_j^2}{AM_i \cdot AM_j} \\
&= \sum_{0 \le i < j \le 2n}\frac{R^2}{AM_i \cdot AM_j} - \frac{1}{2}\sum_{0 \le i < j \le 2n}\frac{AM_i^2 + AM_j^2 - 2AM_i \cdot AM_j \cdot \cos M_i A M_j}{AM_i \cdot AM_j} \\
&= \sum_{0 \le i < j \le 2n}\frac{R^2}{AM_i \cdot AM_j} - \frac{1}{2}\sum_{0 \le i, j \le 2n, \, i \neq j}\frac{AM_i}{AM_j} + \sum_{0 \le i < j \le 2n}\cos M_i A M_j.
\end{aligned}$$

Ta sẽ chứng minh rằng $$\sum_{0 \le i < j \le 2n}\cos M_i A M_j = -\frac{2n+1}{2}$$ $$(**)$$. Thật vậy, ta thấy rằng $$C_{2n+1}^2 = n(2n+1)$$ góc $$M_i A M_j$$, $$0 \le i < j \le 2n$$ có thể chia thành $$2n+1$$ bộ, trong đó, mỗi bộ gồm các góc $$\frac{k2\pi}{2n+1}$$, $$1 \le k \le n$$. Hơn nữa

$$\begin{aligned}
\sum_{k=1}^{n}\cos\left(\frac{k2\pi}{2n+1}\right)\sin\left(\frac{\pi}{2n+1}\right) &= \sum_{k=1}^{n}\frac{1}{2}\left(\sin\left(\frac{\pi(2k+1)}{2n+1}\right) - \sin\left(\frac{\pi(2k-1)}{2n+1}\right)\right) \\
&= \frac{1}{2}\left(\sin\left(\frac{\pi(2n+1)}{2n+1}\right) - \sin\left(\frac{\pi}{2n+1}\right)\right) \\
\Rightarrow \sum_{k=1}^{n}\cos\left(\frac{k2\pi}{2n+1}\right)\sin\left(\frac{\pi}{2n+1}\right) &= -\frac{1}{2}\sin\left(\frac{\pi}{2n+1}\right) \Rightarrow \sum_{k=1}^{n}\cos\left(\frac{k2\pi}{2n+1}\right) = -\frac{1}{2}.
\end{aligned}$$

Do đó, $$(**)$$ được chứng minh. Do đó, tổng $$\sum_{0 \le i < j \le 2n}\frac{\overrightarrow{OM_i} \cdot \overrightarrow{OM_j}}{AM_i \cdot AM_j}$$ chính là

$$\begin{aligned}
\sum_{0 \le i < j \le 2n}\frac{\overrightarrow{OM_i} \cdot \overrightarrow{OM_j}}{AM_i \cdot AM_j} &= \sum_{0 \le i < j \le 2n}\frac{R^2}{AM_i \cdot AM_j} - \frac{1}{2}\sum_{0 \le i, j \le 2n, \, i \neq j}\frac{AM_i}{AM_j} - \frac{2n+1}{2} \\
&= \sum_{0 \le i < j \le 2n}\frac{R^2}{AM_i \cdot AM_j} - \frac{1}{2}\left(\sum_{i=0}^{2n}AM_i\right)\left(\sum_{i=0}^{2n}\frac{1}{AM_i}\right).
\end{aligned}$$

Thay vào đẳng thức $$(*)$$, ta được

$$\begin{aligned}
AB^2\sum_{i=0}^{2n}\frac{1}{AM_i^2} &= 2\sum_{0 \le i < j \le 2n}\frac{OA^2 - R^2}{AM_i \cdot AM_j} + \left(\sum_{i=0}^{2n}AM_i\right)\left(\sum_{i=0}^{2n}\frac{1}{AM_i}\right) \\
\iff AB^2\left(\sum_{i=0}^{2n}\frac{1}{AM_i^2} + 2\sum_{0 \le i < j \le 2n}\frac{1}{AM_i \cdot AM_j}\right) &= \left(\sum_{i=0}^{2n}AM_i\right)\left(\sum_{i=0}^{2n}\frac{1}{AM_i}\right) \\
\iff AB^2\left(\sum_{i=0}^{2n}\frac{1}{AM_i}\right)^2 &= \left(\sum_{i=0}^{2n}AM_i\right)\left(\sum_{i=0}^{2n}\frac{1}{AM_i}\right) \\
\iff AB^2 &= \frac{\sum_{i=0}^{2n}AM_i}{\sum_{i=0}^{2n}\frac{1}{AM_i}}.
\end{aligned}$$

Đến đây, ta thấy hai bất đẳng thức cần chứng minh khá hiển nhiên vì

$$\left(\frac{2n+1}{\sum_{i=0}^{2n}\frac{1}{AM_i}}\right)^2 < AB^2 < \left(\frac{\sum_{i=0}^{2n}AM_i}{2n+1}\right)^2 \iff \left(\frac{2n+1}{\sum_{i=0}^{2n}\frac{1}{AM_i}}\right)^2 < \frac{\sum_{i=0}^{2n}AM_i}{\sum_{i=0}^{2n}\frac{1}{AM_i}} < \left(\frac{\sum_{i=0}^{2n}AM_i}{2n+1}\right)^2$$

$$\iff \left(\sum_{i=0}^{2n}AM_i\right)\left(\sum_{i=0}^{2n}\frac{1}{AM_i}\right) > (2n+1)^2.$$

Bất đẳng thức này đúng theo bất đẳng thức Cauchy. Vậy ta có đpcm. $$\square$$

---

**Bài toán 12.** *(Sharygin 2017)* Các cevians của tam giác $$ABC$$ là $$AA', BB', CC'$$ đồng quy tại $$P$$. Đường tròn $$(PA'B')$$ cắt $$CA, CB$$ theo thứ tự tại $$M, N$$. Đường tròn $$(PC'B')$$ cắt $$CA$$ ở $$K$$ và đường tròn $$(PC'A')$$ cắt $$CB$$ ở $$L$$. Đường thẳng $$c$$ đi qua trung điểm của $$MN$$ và $$KL$$. Các đường thẳng $$a, b$$ được định nghĩa tương tự. Chứng minh rằng $$a, b, c$$ đồng quy.

*Lời giải.* Do $$4$$ điểm $$C', P, A', L$$ cùng thuộc đường tròn, $$C$$ là giao điểm của $$C'P$$ và $$A'L$$ nên:

$$CC' \cdot CP = CA' \cdot CL.$$

Ta cũng có tứ giác $$KC'B'P$$ nội tiếp có $$C$$ là giao điểm của $$B'K$$ và $$C'P$$ nên:

$$CC' \cdot CP = CK \cdot CB'.$$

Từ đó suy ra:

$$CA' \cdot CL = CK \cdot CB'$$

nên tứ giác $$KB'A'L$$ nội tiếp $$\Rightarrow \angle KLA' = \angle A'B'C$$. Do tứ giác $$MNA'B'$$ nội tiếp nên: $$\angle A'B'C = \angle MNC$$. Từ đó suy ra

$$\angle KLA' = \angle MNC \Rightarrow MN \parallel KL.$$

Vậy nên $$c$$ đi qua $$C$$ và trung điểm $$MN$$. Mặt khác do $$A'B'$$ và $$MN$$ là hai đường đối song nên $$c$$ chính là đường đối trung của tam giác $$CA'B'$$ tại đỉnh $$C$$.

Gọi $$T, U$$ lần lượt là giao điểm của $$c$$ và $$B'A', AB$$. Do $$CT$$ là đường đối trung của tam giác $$CA'B'$$ nên $$\frac{TA'}{TB'} = \left(\frac{CA'}{CB'}\right)^2$$. Ta có

$$\begin{aligned}
\overrightarrow{CT} &= \overrightarrow{CB'} + \overrightarrow{B'T} = \overrightarrow{CB'} + \frac{B'T}{B'A'}\overrightarrow{B'A'} = \overrightarrow{CB'} + \frac{B'T}{B'A'}\left(\overrightarrow{CA'} - \overrightarrow{CB'}\right) = \frac{A'T}{A'B'}\overrightarrow{CB'} + \frac{B'T}{B'A'}\overrightarrow{CA'} \\
\Rightarrow \overrightarrow{CT} &= \frac{A'T}{A'B'}\overrightarrow{CB'} + \frac{B'T}{B'A'}\overrightarrow{CA'} = \frac{A'T}{A'B'} \cdot \frac{CB'}{CB}\overrightarrow{CB} + \frac{B'T}{B'A'} \cdot \frac{CA'}{CA}\overrightarrow{CA} \quad (*)
\end{aligned}$$

![Các đường tròn (PA'B'), (PC'B'), (PC'A') và các đường đối trung a, b, c đồng quy](/public/epsilon/so-15/figures/fig11-14.svg)

Xét phép chiếu vectơ theo phương $$CU$$ xuống đường thẳng $$AB$$ cho $$(*)$$ ta có: $$\vec{0} = \frac{A'T}{A'B'} \cdot \frac{CB'}{CB}\overrightarrow{UB} + \frac{B'T}{B'A'} \cdot \frac{CA'}{CA}\overrightarrow{UA}$$. Do $$U, A, B$$ thẳng hàng nên

$$\frac{\overline{UA}}{\overline{UB}} = \frac{\overrightarrow{UA}}{\overrightarrow{UB}} = -\left(\frac{\frac{A'T}{A'B'} \cdot \frac{CB'}{CB}}{\frac{B'T}{B'A'} \cdot \frac{CA'}{CA}}\right) = -\left(\frac{CA'}{CB'}\right)^2 \cdot \frac{CB'}{CA'} \cdot \frac{CA}{CB} = -\frac{CA'}{CB'} \cdot \frac{CA}{CB}.$$

Gọi $$V$$ là giao điểm của $$a$$ với $$BC$$, $$W$$ là giao điểm của $$b$$ và $$AC$$. Hoàn toàn tương tự ta chứng minh được

$$\frac{\overline{WC}}{\overline{WA}} = -\frac{BC'}{BA'} \cdot \frac{BC}{BA} \quad \text{và} \quad \frac{\overline{VB}}{\overline{VC}} = -\frac{AB'}{AC'} \cdot \frac{AB}{AC}.$$

Mặt khác do ba đường $$AA', BB', CC'$$ đồng quy nên theo định lý Ceva cho tam giác $$ABC$$:

$$\frac{\overline{A'B}}{\overline{A'C}} \cdot \frac{\overline{B'C}}{\overline{B'A}} \cdot \frac{\overline{C'A}}{\overline{C'B}} = -1 \Rightarrow \frac{A'B}{A'C} \cdot \frac{B'C}{B'A} \cdot \frac{C'A}{C'B} = 1.$$

Như vậy:

$$\frac{\overline{UA}}{\overline{UB}} \cdot \frac{\overline{WC}}{\overline{WA}} \cdot \frac{\overline{VB}}{\overline{VC}} = \left(-\frac{\overline{CA'}}{\overline{CB'}} \cdot \frac{\overline{CA}}{\overline{CB}}\right) \cdot \left(-\frac{\overline{BC'}}{\overline{BA'}} \cdot \frac{\overline{BC}}{\overline{BA}}\right) \cdot \left(-\frac{\overline{AB'}}{\overline{AC'}} \cdot \frac{\overline{AB}}{\overline{AC}}\right) = -1.$$

Vậy theo định lý Ceva cho tam giác $$ABC$$ với ba đường $$AV, BW, CU$$ ta được $$AV, BW, CU$$ đồng quy hay $$a, b, c$$ đồng quy. $$\square$$

## 5. Các bài tập áp dụng

1. Cho tam giác $$ABC$$ có $$AM, AN$$ lần lượt là trung tuyến và phân giác. Đường thẳng vuông góc với $$AN$$ ở $$N$$ cắt đường thẳng $$AM, AB$$ lần lượt tại $$P$$ và $$Q$$. Đường thẳng qua $$P$$ vuông góc với $$AB$$ cắt đường thẳng $$AN$$ ở $$O$$. Chứng minh $$OQ$$ vuông góc với $$BC$$.
2. Cho tam giác $$ABC$$ có $$\angle B = 2\angle C$$, đường thẳng vuông góc với $$AC$$ tại $$C$$ cắt $$AB$$ ở $$D$$. Chứng minh rằng

$$\frac{1}{AB} - \frac{1}{BD} = \frac{2}{BC}.$$

*(Ghi chú: kiểm tra lại hệ số từ đề gốc: $$\frac{1}{AB} - \frac{2}{BD} = \frac{1}{BC}$$.)*

3. Cho tam giác $$ABC$$ có $$AD$$ là đường cao. Một đường thẳng qua $$D$$ cắt các đường thẳng vuông góc với $$AB, AC$$ ở $$A$$ lần lượt tại $$E$$ và $$F$$. Gọi $$M, N$$ lần lượt là trung điểm của $$BC$$ và $$EF$$. Chứng minh rằng tam giác $$AMN$$ vuông tại $$N$$.
4. Chứng minh đường tròn Euler tiếp xúc trong với đường tròn nội tiếp và tiếp xúc ngoài với cả ba đường tròn bàng tiếp.
5. Cho tam giác $$ABC$$ nhọn có $$M, N$$ lần lượt là trung điểm $$AB, AC$$. Gọi $$P$$ là hình chiếu của $$N$$ lên $$BC$$ và $$X$$ là trung điểm của $$MP$$. Các điểm $$Y$$ và $$Z$$ xác định tương tự. Chứng minh rằng nếu các đường thẳng $$AX, BY, CZ$$ đồng quy thì tam giác $$ABC$$ cân.
6. Cho tam giác $$ABC$$ có $$AH$$ là đường cao cố định và các điểm $$B, C$$ di động trên đường thẳng qua $$H$$, vuông góc với $$AH$$ sao cho góc $$\angle BAC = 90^\circ$$. Gọi $$E, F$$ lần lượt là hình chiếu của $$H$$ lên các cạnh $$AB, AC$$. Chứng minh đường tròn ngoại tiếp tứ giác $$BEFC$$ luôn đi qua hai điểm cố định.
7. Cho hai đường thẳng $$a$$ và $$b$$ cắt nhau ở $$O$$. Hai điểm $$A, B$$ lần lượt thay đổi trên $$a$$ và $$b$$ sao cho $$OA \cdot OB = k^2$$ không đổi. Tìm quỹ tích trung điểm đoạn thẳng $$AB$$.
8. Cho ba tam giác $$A_i B_i C_i, \, i = 1, 2, 3$$, thỏa mãn

$$A_1 B_1 = A_2 B_2 = A_3 B_3, \quad B_1 C_1 + C_1 A_1 = B_2 C_2 + C_2 A_2 = B_3 C_3 + C_3 A_3, \quad \angle C_1 = \angle C_2 = \angle C_3.$$

Chứng minh ba tam giác này bằng nhau.
9. Cho tam giác $$ABC$$ nhọn không cân nội tiếp $$(O)$$ và có $$AD, BE, CF$$ là các phân giác trong và $$AM, BN, CP$$ là các đường cao. Chứng minh rằng:
   i) Chứng minh rằng trung trực của các đoạn thẳng $$DM, EN, FP$$ thì KHÔNG đồng quy.
   ii) Chứng minh rằng đường thẳng nối hai trực tâm của hai tam giác $$DEF$$ và $$MNP$$ thì đi qua $$O$$.
