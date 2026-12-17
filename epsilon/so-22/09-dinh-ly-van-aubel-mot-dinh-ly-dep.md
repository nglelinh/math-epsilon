---
layout: epsilon_article
issue_slug: "so-22"
slug: "09-dinh-ly-van-aubel-mot-dinh-ly-dep"
section: "Hình học"
title: "Định lý Van Aubel - Một định lý đẹp"
author: "Nguyễn Song Thiên Long"
pages: "89–123"
year: 2022
lang: vi
permalink: /epsilon/so-22/dinh-ly-van-aubel-mot-dinh-ly-dep/
---

*Nguyễn Song Thiên Long*  
*Lớp 11T, Trường THPT Chuyên Bến Tre*

Các bài toán liên quan đến đa giác không thường xuất hiện trong các đề thi Olympic. Hầu như các bài toán chứng minh liên quan đến đa giác (hoặc tập hợp nhiều điểm) thường khai thác các tính chất đơn giản nhưng rất đẹp, không yêu cầu quá nhiều kiến thức chuyên sâu nhưng lại cần một tư duy tốt. Trong bài viết này, tôi xin giới thiệu lại một bài toán chứng minh định lý Van Aubel vô cùng đẹp và các mở rộng định lý mà thầy Nguyễn Văn Lợi và thầy Trần Việt Hùng đã từng đăng trên nhóm *BÀI TOÁN HAY - LỜI GIẢI ĐẸP - ĐAM MÊ TOÁN HỌC*. Qua đó đưa ra một số bài toán liên quan được chứng minh bằng định lý Van Aubel.

## 1. Phát biểu và chứng minh bài toán

Sau đây là nguyên văn bài toán được đăng bởi thầy *Nguyễn Văn Lợi*.

**Bài toán 1.** *Về phía ngoài tứ giác $$ABCD$$, ta dựng các hình vuông $$ABUI$$, $$BCQP$$, $$CDJW$$, $$DAFE$$ với các tâm tương ứng là $$T, N, V, M$$. Khi đó ta có $$TV$$ và $$MN$$ vuông góc với nhau.*

![Hình minh họa Bài toán 1 (Định lý Van Aubel cho tứ giác)](/public/epsilon/so-22/figures/fig09-1.svg)

*Lời giải 1.* Lời giải này dùng hoàn toàn các kiến thức lớp 8, 9 như tam giác đồng dạng, tứ giác nội tiếp, kĩ thuật biến đổi góc, có thể dễ dàng tiếp cận.

Xét trường hợp tam giác $$ABC$$ nhọn.

Gọi $$X, Y, Z$$ lần lượt là trung điểm của $$AC, AB, BC$$; $$L$$ là giao điểm của $$TV$$ và $$MN$$.

Trong tam giác $$BTA$$ vuông tại $$T$$ có $$TY$$ là trung tuyến nên suy ra $$TY = \dfrac{AB}{2}$$.

Tương tự, ta có $$NZ = \dfrac{BC}{2}$$.

Dễ dàng chứng minh được $$XY, XZ$$ là hai đường trung bình của tam giác $$ABC$$.

Mặt khác, $$\angle TYX = 90^\circ + \angle AYX = 90^\circ + \angle XZC = \angle XZN$$ (do $$XY \parallel BC$$, $$XZ \parallel AB$$, định lý Thales).

Xét $$\triangle TYX$$ và $$\triangle XZN$$ có

$$\begin{cases} TY = XZ \left(= \dfrac{AB}{2}\right) \\ \angle TYX = \angle XZN \\ YX = ZN \left(= \dfrac{BC}{2}\right) \end{cases} \Rightarrow \triangle TYX = \triangle XZN \text{ (c.g.c)}.$$

$$\Rightarrow TX = XN; \quad \angle TXY = \angle XNZ.$$

Ta thấy $$\angle TXN = \angle TXY + \angle ZXN + \angle YXZ = (\angle XNZ + \angle ZXN) + \angle XZC = (180^\circ - \angle XZN) + \angle XZC = 180^\circ - \angle NZC = 90^\circ$$ nên $$TX \perp XN$$.

Tương tự ta có $$XM \perp XV$$; $$XM = XV$$.

Xét $$\triangle MXN$$ và $$\triangle VXT$$ có

$$\begin{cases} MX = VX \\ \angle MXN = \angle VXT \ (= \angle TXM + 90^\circ) \\ XN = XT \end{cases}$$

$$\Rightarrow \triangle MXN = \triangle VXT \text{ (c.g.c)}.$$

![Hình minh họa Lời giải 1](/public/epsilon/so-22/figures/fig09-2.svg)

$$\Rightarrow \angle LMX = \angle LVX.$$

$$\Rightarrow$$ Tứ giác $$LMVX$$ nội tiếp.

$$\Rightarrow \angle MLV = \angle MXV = 90^\circ.$$

Trường hợp tam giác $$ABC$$ tù chứng minh tương tự.

Phép chứng minh được hoàn tất. $$\square$$

*Lời giải 2.* Lời giải này dùng kiến thức liên quan đến số phức và phương pháp tọa độ hóa trên mặt phẳng số phức. Từ đây, ta có thể thấy được một ứng dụng tuyệt vời của số phức trong việc chứng minh hình học phẳng.

Không mất tính tổng quát, ta biểu diễn các điểm trên mặt phẳng tọa độ phức như sau

$$A = 0; \quad B = 2x_b + 2y_b i; \quad C = 2x_c + 2y_c i; \quad D = 2x_d + 2y_d i.$$

![Hình minh họa Lời giải 2](/public/epsilon/so-22/figures/fig09-3.svg)

Do đó ta có

$$\overrightarrow{AB} = 2x_b + 2y_b i = 2a; \quad \overrightarrow{BC} = 2(x_c - x_b) + 2(y_c - y_b)i = 2b;$$

$$\overrightarrow{CD} = 2(x_d - x_c) + 2(y_d - y_c)i = 2c; \quad \overrightarrow{DA} = -2x_d - 2y_d i = 2d.$$

Gọi $$H$$ là trung điểm $$AB$$. Ta có

$$TH \perp AB \text{ và } TH = \dfrac{AB}{2} \text{ nên } \overrightarrow{TH} = \dfrac{1}{2}\overrightarrow{AB}i = ai \Rightarrow \overrightarrow{AT} = \overrightarrow{AH} + \overrightarrow{HT} = (1 + i)a \text{ (hoặc } (1-i)a \text{ tùy hướng quay)}.$$

Chứng minh tương tự, ta có

$$\overrightarrow{AN} = 2a + (1 + i)b; \quad \overrightarrow{AV} = 2a + 2b + (1 + i)c; \quad \overrightarrow{AM} = (-1 + i)d.$$

Do đó ta có

$$\begin{aligned}
\overrightarrow{TV} &= a + 2b + c + (c - a)i \\
&= (-x_b + x_c + x_d + y_b + y_c - y_d) + (-y_b + y_c + y_d - x_b - x_c + x_d)i \\
&= X_1 + Y_1 i.
\end{aligned}$$

$$\begin{aligned}
\overrightarrow{MN} &= 2a + b + d + (b - d)i \\
&= (x_b + x_c - x_d + y_b - y_c - y_d) + (y_b + y_c - y_d - x_b + x_c + x_d)i \\
&= X_2 + Y_2 i.
\end{aligned}$$

Ta có

$$\begin{aligned}
TV \perp MN &\Leftrightarrow X_1 X_2 + Y_1 Y_2 = 0 \\
&\Leftrightarrow (-x_b + x_c + x_d + y_b + y_c - y_d)(x_b + x_c - x_d + y_b - y_c - y_d) \\
&\quad + (-y_b + y_c + y_d - x_b - x_c + x_d)(y_b + y_c - y_d - x_b + x_c + x_d) = 0 \text{ (đúng)}.
\end{aligned}$$

Phép chứng minh được hoàn tất. $$\square$$

*Lời giải 3.* Đây chính là lời giải mà thầy *Nguyễn Văn Lợi* đã đề xuất cho bài toán này. Cách làm này yêu cầu kiến thức về phép vị tự quay, cần một tư duy quan sát tốt và đổi lại sẽ giúp lời giải trở nên ngắn gọn nhưng vẫn đảm bảo được yêu cầu của bài toán.

Gọi $$L$$ là trung điểm $$AC$$.

Ta kí hiệu phép vị tự quay tâm $$X$$, co dãn $$k$$, quay góc $$\varphi$$ là $$S_{(X, k, \varphi)}$$.

Ta có

$$\begin{cases} S_{\left(A, \frac{1}{\sqrt{2}}, 45^\circ\right)} : B \to T; \\ S_{(C, \sqrt{2}, 45^\circ)} : N \to B. \end{cases} \Rightarrow S = S_{(C, \sqrt{2}, 45^\circ)} \circ S_{\left(A, \frac{1}{\sqrt{2}}, 45^\circ\right)} : N \to T$$

(tức là $$S_{\left(A, \frac{1}{\sqrt{2}}, 45^\circ\right)} \circ S_{(C, \sqrt{2}, 45^\circ)} : N \to T$$).

Ta thấy $$S$$ là phép quay góc $$90^\circ$$ với tỉ số là $$1$$, mà điểm $$L$$ cố định nên $$S$$ là phép quay tâm $$L$$ góc $$90^\circ$$.

Chứng minh tương tự, ta được $$S : M \to V$$.

Từ đó suy ra $$TV \perp MN$$. $$\square$$

![Hình minh họa Lời giải 3](/public/epsilon/so-22/figures/fig09-4.svg)

### Bình luận

Bài toán trên tuy yêu cầu rất đơn giản nhưng có nhiều cách tiếp cận khác nhau, sử dụng kiến thức từ cơ bản đến nâng cao. Và việc quyết định dùng phương pháp nào để chứng minh còn phụ thuộc vào từng đối tượng cũng như quan điểm nhìn nhận trong cách chứng minh hình học phẳng. Nhưng nhìn chung, dù là cách làm nào thì đây vẫn là một bài toán (định lý) thể hiện được vẻ đẹp của hình học phẳng.

Trong bài toán trên, ta thấy được sự xuất hiện của rất nhiều tam giác vuông cân thông qua việc gọi thêm các trung điểm và việc sử dụng các tam giác này chính là ý tưởng dẫn đến lời giải cho bài toán. Theo thầy *Nguyễn Văn Lợi*, bài toán tam giác vuông cân được phát biểu như sau là linh hồn của bài toán.

**Bài toán 2.** *Cho tam giác $$ABC$$, về phía ngoài của tam giác dựng hình vuông cạnh $$BC$$ tâm $$Y$$ và hình vuông cạnh $$AB$$ tâm $$X$$. Khi đó, $$XZY$$ là tam giác vuông cân với $$Z$$ là trung điểm $$BC$$ (hoặc $$AC$$).*

![Hình minh họa Bài toán 2](/public/epsilon/so-22/figures/fig09-5.svg)

## 2. Định lý Van Aubel

### 2.1. Định lý Van Aubel cho tam giác

**Định lý 1.** *Trong tam giác $$ABC$$, nếu có ba đường thẳng $$AA', BB', CC'$$ cắt nhau tại một điểm $$K$$ nằm trong tam giác thì*

$$\dfrac{AK}{KA'} = \dfrac{AB'}{B'C} + \dfrac{AC'}{C'B}.$$

![Hình minh họa Định lý Van Aubel cho tam giác](/public/epsilon/so-22/figures/fig09-6.svg)

*Chứng minh 1.* Gọi $$E, D$$ lần lượt là giao điểm của $$BB', CC'$$ với đường thẳng qua $$A$$ song song với $$BC$$.

Theo định lý Thales, ta có

$$\dfrac{AK}{KA'} = \dfrac{DA}{A'C} = \dfrac{AE}{BA'} = \dfrac{DA + AE}{BC} = \dfrac{DA}{BC} + \dfrac{AE}{BC} = \dfrac{AC'}{C'B} + \dfrac{AB'}{B'C}.$$

Ta có điều phải chứng minh. $$\square$$

*Chứng minh 2.* Áp dụng định lý Menelaus cho tam giác $$ABA'$$ và cát tuyến $$C'KC$$, ta có

$$\dfrac{AC'}{C'B} \cdot \dfrac{BC}{CA'} \cdot \dfrac{A'K}{KA} = 1 \Rightarrow \dfrac{AC'}{C'B} = \dfrac{CA'}{BC} \cdot \dfrac{KA}{A'K}. \tag{1}$$

Áp dụng định lý Menelaus cho tam giác $$ACA'$$ và cát tuyến $$B'KB$$, ta có

$$\dfrac{AB'}{B'C} \cdot \dfrac{BC}{BA'} \cdot \dfrac{A'K}{KA} = 1 \Rightarrow \dfrac{AB'}{B'C} = \dfrac{BA'}{BC} \cdot \dfrac{KA}{A'K}. \tag{2}$$

Từ $$(1)$$ và $$(2)$$ ta có

$$\dfrac{AC'}{C'B} + \dfrac{AB'}{B'C} = \dfrac{AK}{A'K}\left(\dfrac{CA'}{BC} + \dfrac{BA'}{BC}\right) = \dfrac{AK}{A'K}. \quad \square$$

*Chứng minh 3.* Theo bổ đề quen thuộc, ta có

$$\dfrac{AC'}{C'B} = \dfrac{S_{AC'K}}{S_{BC'K}} = \dfrac{S_{AKC}}{S_{BKC}}; \qquad \dfrac{AB'}{B'C} = \dfrac{S_{AB'K}}{S_{CKB'}} = \dfrac{S_{AKB}}{S_{BKC}}.$$

Suy ra

$$\dfrac{AC'}{C'B} + \dfrac{AB'}{B'C} = \dfrac{S_{AKC} + S_{AKB}}{S_{BKC}}. \tag{3}$$

Lại có

$$\dfrac{AK}{KA'} = \dfrac{S_{AKB}}{S_{BKA'}} = \dfrac{S_{AKC}}{S_{CKA'}} = \dfrac{S_{AKB} + S_{AKC}}{S_{BKA'} + S_{CKA'}} = \dfrac{S_{AKB} + S_{AKC}}{S_{BKC}}. \tag{4}$$

Từ $$(3)$$ và $$(4)$$ suy ra

$$\dfrac{AK}{A'K} = \dfrac{AC'}{C'B} + \dfrac{AB'}{B'C}. \quad \square$$

![Hình minh họa trường hợp điểm K nằm ngoài tam giác](/public/epsilon/so-22/figures/fig09-7.svg)

*Nhận xét.* Định lý Van Aubel vẫn còn đúng trong trường hợp điểm $$A'$$ nằm trên cạnh $$BC$$ còn hai điểm $$B', C'$$ lần lượt nằm trên tia đối của hai tia $$CA, BA$$.

Thật vậy, ta có

$$\dfrac{AK}{KA'} = \dfrac{S_{ABK}}{S_{BKA'}} = \dfrac{S_{ACK}}{S_{CKA'}} = \dfrac{S_{ABK} + S_{ACK}}{S_{BKA'} + S_{CKA'}} = \dfrac{S_{ABKC}}{S_{BKC}}.$$

Lại có

$$\dfrac{AC'}{C'B} = \dfrac{S_{AC'C}}{S_{BC'C}} = \dfrac{S_{AC'K}}{S_{BC'K}} = \dfrac{S_{AC'C} + S_{AC'K}}{S_{BC'C} + S_{BC'K}} = \dfrac{S_{AKC}}{S_{BKC}}.$$

Tương tự, ta có

$$\dfrac{AB'}{B'C} = \dfrac{S_{AKB}}{S_{BKC}}.$$

Hay

$$\dfrac{AC'}{C'B} + \dfrac{AB'}{B'C} = \dfrac{S_{AKC}}{S_{BKC}} + \dfrac{S_{AKB}}{S_{BKC}} = \dfrac{S_{ABKC}}{S_{BKC}}.$$

Suy ra

$$\dfrac{AK}{A'K} = \dfrac{AC'}{C'B} + \dfrac{AB'}{B'C}.$$

### 2.2. Định lý Van Aubel cho tứ giác

**Định lý 2.** *Về phía ngoài tứ giác $$ABCD$$, ta dựng các hình vuông. Gọi $$P, Q, R, S$$ là tâm các hình vuông đó. Khi đó, ta có đường thẳng $$PR = QS$$ và $$PR \perp QS$$.*

Đây chính là bài toán đã trình bày ở phần 1.

Theo nhận xét của Giáo sư Yutaka Nishiyama[^1], định lý Van Aubel là một định lý đẹp trong cách phát biểu lẫn trong cách chứng minh nó! (*"The beauty of this theorem lies both in the theorem itself and also in its proofs."*)

[^1]: Yutaka Nishiyama (sinh ngày 21 tháng 10 năm 1948) là một nhà toán học Nhật Bản và giáo sư tại Đại học Kinh tế Osaka. Độc giả có thể tìm hiểu thêm về toán học trong đời sống hằng ngày, được ông chia sẻ tại `http://yutaka-nishiyama.sakura.ne.jp/`.

### 2.3. Một số tính chất, hệ quả của định lý Van Aubel

Với $$S$$ là diện tích, $$p$$ là nửa chu vi và $$a, b, c$$ là độ dài ba cạnh của tam giác $$ABC$$.

**Hệ quả 1.** *Cho $$\triangle ABC$$ có ba đường trung tuyến $$AD, BE, CF$$ đồng quy tại điểm $$G$$. Khi đó*

$$\dfrac{AG}{AD} = \dfrac{2}{3}.$$

![Hình minh họa Hệ quả 1](/public/epsilon/so-22/figures/fig09-8.svg)

*Chứng minh.* Áp dụng định lý Van Aubel, ta có

$$\dfrac{AG}{GD} = \dfrac{AE}{EC} + \dfrac{AF}{FB} = 2.$$

Vậy $$\dfrac{AG}{AD} = \dfrac{AG}{AG + GD} = \dfrac{2}{3}$$. $$\square$$

**Hệ quả 2.** *Cho tam giác $$ABC$$ có ba đường cao $$AD, BE, CF$$ đồng quy tại điểm $$H$$. Khi đó,*

$$\dfrac{AH}{HD} = \sqrt{\dfrac{(bc)^2 - 4S^2}{(ab)^2 - 4S^2}} + \sqrt{\dfrac{(bc)^2 - 4S^2}{(ac)^2 - 4S^2}}.$$

![Hình minh họa Hệ quả 2](/public/epsilon/so-22/figures/fig09-9.svg)

*Chứng minh.* Ta có

$$S = \dfrac{1}{2}AD \cdot a = \dfrac{1}{2}BE \cdot b = \dfrac{1}{2}CF \cdot c.$$

Suy ra $$BE = \dfrac{2S}{b}$$, $$CF = \dfrac{2S}{c}$$.

Mặt khác,

$$\begin{aligned}
AE^2 &= AB^2 - BE^2 = c^2 - \dfrac{4S^2}{b^2} \Rightarrow AE = \dfrac{1}{b}\sqrt{(bc)^2 - 4S^2}; \\
EC^2 &= BC^2 - BE^2 = a^2 - \dfrac{4S^2}{b^2} \Rightarrow EC = \dfrac{1}{b}\sqrt{(ab)^2 - 4S^2}.
\end{aligned}$$

Tương tự, ta cũng có

$$AF = \dfrac{1}{c}\sqrt{(bc)^2 - 4S^2}; \quad FB = \dfrac{1}{c}\sqrt{(ac)^2 - 4S^2}.$$

Áp dụng định lý Van Aubel, ta có

$$\dfrac{AH}{HD} = \dfrac{AE}{EC} + \dfrac{AF}{FB} = \sqrt{\dfrac{(bc)^2 - 4S^2}{(ab)^2 - 4S^2}} + \sqrt{\dfrac{(bc)^2 - 4S^2}{(ac)^2 - 4S^2}}. \quad \square$$

![Hình minh họa Hệ quả 3](/public/epsilon/so-22/figures/fig09-10.svg)

**Hệ quả 3.** *Cho tam giác $$ABC$$ ngoại tiếp đường tròn có các tiếp điểm với các cạnh $$BC, CA, AB$$ lần lượt là $$D, E, F$$. Các cevian $$AD, BE, CF$$ đồng quy tại điểm $$I$$ gọi là điểm Gergonne. Khi đó,*

$$\dfrac{AI}{ID} = \dfrac{a(p - a)}{(p - b)(p - c)}.$$

*Chứng minh.* Theo tính chất của hai tiếp tuyến cắt nhau, ta có $$AE = AF$$, $$BF = BD$$, $$DC = CE$$. Suy ra

$$AE + DC + BF = BD + AF + EC = \dfrac{a + b + c}{2} = p.$$

Vì $$BF = BD$$ nên $$AE + BC = p$$ hay $$AE = p - a$$.

Tương tự, $$EC = p - c$$ và $$BF = p - b$$.

Áp dụng định lý Van Aubel, ta có

$$\dfrac{AI}{ID} = \dfrac{AE}{EC} + \dfrac{AF}{FB} = \dfrac{p - a}{p - c} + \dfrac{p - a}{p - b} = (p - a)\left(\dfrac{p - b + p - c}{(p - b)(p - c)}\right) = \dfrac{a(p - a)}{(p - b)(p - c)}. \quad \square$$

**Hệ quả 4.** *Cho tam giác $$ABC$$. Gọi $$AD, BE$$ lần lượt là trung tuyến và cevian Gergonne của tam giác $$ABC$$. $$S$$ là giao điểm của $$AD$$ và $$BE$$. Khi đó,*

$$\dfrac{AS}{SD} = \dfrac{2(p - a)}{p - c}.$$

*Chứng minh.* Gọi $$F$$ là giao điểm của $$CS$$ và $$AB$$.

Vì $$AD$$ là trung tuyến nên $$BD = DC$$.

![Hình minh họa Hệ quả 4](/public/epsilon/so-22/figures/fig09-11.svg)

Theo chứng minh hệ quả 3, ta được

$$AE = p - a; \quad EC = p - c. \tag{5}$$

Áp dụng định lý Céva, ta có

$$\dfrac{BD}{DC} \cdot \dfrac{CE}{EA} \cdot \dfrac{AF}{FB} = 1. \tag{6}$$

Từ $$(5)$$ và $$(6)$$, ta có

$$\dfrac{AF}{FB} = \dfrac{p - a}{p - c}.$$

Áp dụng định lý Van Aubel, ta có

$$\dfrac{AS}{SD} = \dfrac{AE}{EC} + \dfrac{AF}{FB} = \dfrac{2(p - a)}{p - c}. \quad \square$$

**Hệ quả 5.** *Cho tam giác $$ABC$$, các đoạn thẳng $$AD, BE, CF$$ lần lượt nối các đỉnh $$A, B, C$$ với tiếp điểm của các cạnh $$BC, CA, AB$$ với đường tròn bàng tiếp gọi là các cevian Nagel. Các cevian Nagel đồng quy tại điểm $$S$$ gọi là điểm Nagel. Khi đó*

$$\dfrac{AS}{SD} = \dfrac{a}{p - a}.$$

*Chứng minh.* Gọi các tiếp điểm như hình vẽ.

Theo tính chất của hai tiếp tuyến cắt nhau, ta có

$$2AD' = AD' + AD'' = AB + BD' + AC + CD'' = AB + BD + AC + CD = 2p.$$

![Hình minh họa Hệ quả 5](/public/epsilon/so-22/figures/fig09-12.svg)

Suy ra $$AD' = AD'' = p$$.

Tương tự, ta được

$$AD' = AD'' = BE' = BE'' = CF' = CF'' = p.$$

Lại có

$$AE = AC - EC = AC - CE'' = AC - (BE' - BC) = b - (p - a) = p - c.$$

Tương tự, ta suy ra được

$$CE = BF = p - a; \quad AF = CD = p - b; \quad AE = BD = p - c.$$

Áp dụng định lý Van Aubel, ta có

$$\dfrac{AS}{SD} = \dfrac{AE}{EC} + \dfrac{AF}{FB} = \dfrac{p - c}{p - a} + \dfrac{p - b}{p - a} = \dfrac{p - c + p - b}{p - a} = \dfrac{a}{p - a}. \quad \square$$

### Nhận xét

Định lý Van Aubel cho tam giác cho phép tính tỉ số $$\dfrac{AK}{KA'}$$ theo các tỉ số $$\dfrac{AB'}{B'C}$$ và $$\dfrac{AC'}{C'B}$$ với $$AA', BB', CC'$$ đồng quy tại $$K$$. Ta thấy rằng có rất nhiều bộ ba các đường cevian đồng quy trong tam giác chẳng hạn như các cevian trọng tâm, các cevian trực tâm, các cevian tâm đường tròn nội tiếp, các cevian Gergonne, các cevian Nagel, các cevian Lemoine, các cevian đẳng giác, ... nên ta có rất nhiều bài toán là hệ quả của định lý Van Aubel. Ngoài ra, ta có thể tổ hợp các cevian khác nhau trong cùng một bài toán chẳng hạn cevian trọng tâm với cevian Gergonne, cevian trọng tâm với cevian Nagel, ... để tạo ra các bài toán mới.

Các hệ quả đã trình bày ở trên chính là ví dụ.

### Bài toán luyện tập

**Bài tập 1.** *Cho tam giác $$ABC$$ có ba đường phân giác $$AD, BE, CF$$ đồng quy tại điểm $$I$$. Chứng minh rằng*

$$\dfrac{AI}{ID} = \dfrac{b + c}{a}.$$

**Bài tập 2.** *Chứng minh rằng trong tam giác $$ABC$$, ba đường cao $$AD, BE, CF$$ đồng quy tại trực tâm $$H$$ của tam giác và*

$$\dfrac{HA}{HD} = \dfrac{\cos\angle BAC}{\cos\angle ABC \cos\angle ACB}.$$

**Bài tập 3.** *Cho tam giác $$ABC$$. Gọi $$AD, BE$$ lần lượt là trung tuyến và cevian Nagel của tam giác $$ABC$$. $$S$$ là giao điểm của $$AD$$ và $$BE$$. Tính tỉ số $$\dfrac{AS}{SD}$$.*

## 3. Một vài mở rộng của định lý Van Aubel

Sau đây các mở rộng của định lý Van Aubel mà thầy *Trần Việt Hùng* đã từng giới thiệu ở [1].

Nhìn chung, các bài toán đều rất đẹp và "có hướng", độc giả có thể thử chứng minh.

**Mở rộng 1.** *Bên ngoài tam giác $$ABC$$ vẽ các tam giác $$ABA'$$ vuông tại $$A'$$; $$ACC'$$ vuông tại $$C'$$; $$BCB'$$ có $$\angle CBB' = \angle A'BA$$ và $$\angle BCB' = \angle C'CA$$. Chứng minh rằng*

a) $$\dfrac{A'C'}{B'A} = \sin(\angle A'AB + \angle CAC')$$.

b) $$(A'C'; B'A) = (AA'; AB) + (CC'; CA) \pmod\pi$$.

![Hình minh họa Mở rộng 1](/public/epsilon/so-22/figures/fig09-13.svg)

**Mở rộng 2.** *Cho $$A, B, C, D$$ là bốn điểm bất kỳ, $$ABA'$$ là tam giác vuông tại $$A'$$. Vẽ các tam giác $$CBB'$$, $$CDC'$$ và $$ADD'$$ sao cho $$CBB'$$ và $$ABA'$$ đồng dạng ngược hướng; $$CDC'$$ và $$ABA'$$ đồng dạng cùng hướng; $$ADD'$$ và $$ABA'$$ đồng dạng ngược hướng. Chứng minh rằng*

a) $$A'C' = B'D'$$.

b) $$(A'C'; B'D') = 2(AA'; AB) \pmod\pi$$.

![Hình minh họa Mở rộng 2](/public/epsilon/so-22/figures/fig09-14.svg)

**Mở rộng 3.** *Cho $$A, B, C, D$$ là bốn điểm cố định bất kỳ. Vẽ tam giác $$ABA'$$ vuông tại $$A'$$ và các tam giác $$CBB'$$, $$CDC'$$ và $$ADD'$$ sao cho $$CBB'$$ và $$ABA'$$ đồng dạng ngược hướng; $$CDC'$$ và $$ABA'$$ đồng dạng cùng hướng; $$ADD'$$ và $$ABA'$$ đồng dạng ngược hướng. Chứng minh rằng $$M$$ nằm trên một đường tròn cố định khi $$A'$$ thay đổi, với $$M$$ là giao điểm của đường thẳng $$A'C'$$ và $$B'D'$$.*

![Hình minh họa Mở rộng 3](/public/epsilon/so-22/figures/fig09-15.svg)

**Mở rộng 4.** *Cho $$A, B, C, D$$ là bốn điểm cố định bất kỳ. Một đường tròn $$(O)$$ cố định qua $$A, B$$, $$A'$$ là một điểm trên $$(O)$$ (khác $$A, B$$). Vẽ các tam giác $$CBB'$$, $$CDC'$$ và $$ADD'$$ sao cho $$CBB'$$ và $$ABA'$$ đồng dạng ngược hướng; $$CDC'$$ và $$ABA'$$ đồng dạng cùng hướng; $$ADD'$$ và $$ABA'$$ đồng dạng ngược hướng. Chứng minh rằng $$M$$ nằm trên một đường conic cố định khi $$A'$$ thay đổi trên $$(O)$$, với $$M$$ là giao điểm của đường thẳng $$A'C'$$ và $$B'D'$$.*

![Hình minh họa Mở rộng 4](/public/epsilon/so-22/figures/fig09-16.svg)

**Mở rộng 5.** *Tam giác $$ABA', BCB'$$ và $$CAC'$$ đồng dạng cùng hướng và $$M, N, P$$ lần lượt là giao điểm của $$AB'$$ và $$BC'$$; $$BC'$$ và $$CA'$$; $$CA'$$ và $$AB'$$. Chứng minh rằng nếu $$AB' = BC' = CA'$$ thì $$MNP$$ là tam giác đều (hoặc $$M, N, P$$ trùng nhau).*

![Hình minh họa Mở rộng 5](/public/epsilon/so-22/figures/fig09-17.svg)

**Mở rộng 6.** *Cho tứ giác $$ABCD$$, vẽ cùng bên ngoài (hoặc cùng bên trong) tứ giác này các hình vuông có các cạnh lần lượt là $$AB, BC, CD, DA$$ và gọi tâm các hình vuông tương ứng là $$A', B', C', D'$$. $$M, N, P, Q$$ lần lượt là trung điểm của $$AB, AB', A'C', BD'$$. Chứng minh rằng $$MP$$ và $$NQ$$ bằng nhau và vuông góc với nhau.*

![Hình minh họa Mở rộng 6](/public/epsilon/so-22/figures/fig09-18.svg)

**Mở rộng 7.** *Cho các tam giác $$ABA', CBB'$$ và $$CAC'$$, trong đó $$ABA'$$ và $$CBB'$$ đồng dạng ngược hướng; $$ABA'$$ và $$CAC'$$ đồng dạng cùng hướng. $$M, N, P, Q$$ lần lượt là trung điểm của $$AB', A'C', CA$$ và $$AB$$. Chứng minh rằng $$M, N$$ đối xứng nhau qua $$PQ$$.*

![Hình minh họa Mở rộng 7](/public/epsilon/so-22/figures/fig09-19.svg)

**Mở rộng 8.** *Cho $$A, B, C, D$$ là bốn điểm bất kỳ. Vẽ các tam giác $$ABA', BCB', CDC'$$ và $$DAD'$$ sao cho*

$$(AA'; AB) = (AD; AD') = \alpha \pmod\pi; \qquad (BB'; BC) = (BA; BA') = \beta \pmod\pi;$$

$$(CC'; CD) = (CB; CB') = \gamma \pmod\pi; \qquad (DD'; DA) = (DC; DC') = \delta \pmod\pi;$$

$$\alpha + \beta + \gamma + \delta = \pi \pmod\pi.$$

*Chứng minh rằng*

a) $$(A'C'; B'D') = \alpha + \gamma \pmod\pi$$.

b) $$\dfrac{A'C'}{B'D'} = \dfrac{\sin(\delta + \alpha)}{\sin(\beta + \alpha)} = \dfrac{\sin(\beta + \gamma)}{\sin(\delta + \gamma)}$$.

![Hình minh họa Mở rộng 8](/public/epsilon/so-22/figures/fig09-20.svg)

**Mở rộng 9.** *Cho $$A, B, C, D$$ là bốn điểm bất kỳ, $$ABA'$$ là tam giác vuông tại $$A'$$. Vẽ các tam giác $$CBB', CDC'$$ và $$ADD'$$ sao cho $$CBB'$$ và $$ABA'$$ đồng dạng ngược hướng; $$CDC'$$ và $$ABA'$$ đồng dạng cùng hướng; $$ADD'$$ và $$ABA'$$ đồng dạng ngược hướng. $$M, N, M', N'$$ lần lượt là trung điểm của $$AC, BD, A'C', B'D'$$. Chứng minh rằng*

a) *Tam giác $$MNM'$$ và $$ABA'$$ đồng dạng cùng hướng.*

b) $$MN$$ *là trung trực của đoạn thẳng* $$M'N'$$.

![Hình minh họa Mở rộng 9](/public/epsilon/so-22/figures/fig09-21.svg)

**Mở rộng 10.** *Cho năm điểm $$A, B, C, D, E$$ tùy ý, $$M, N, O, P, Q$$ lần lượt là trung điểm của $$AB, BC, CD, DE, EA$$, $$AMA'$$ là tam giác vuông tại $$A'$$. Vẽ các tam giác $$NCC', OPE', EQG'$$ và $$AMA'$$ đồng dạng cùng hướng. Vẽ các tam giác $$MNB', COD', PEF', QAH'$$ đồng dạng cùng hướng đồng thời tam giác $$MNB'$$ và $$AMA'$$ đồng dạng ngược hướng. $$X, Y, Z, W$$ lần lượt là trung điểm của $$A'E', B'F', C'G', D'H'$$. Chứng minh rằng $$XYZW$$ là hình chữ nhật.*

**Mở rộng 11.** *Cho ngũ giác $$ABCDE$$. Vẽ cùng bên ngoài (hoặc cùng bên trong) ngũ giác này các hình vuông có các cạnh lần lượt là $$AB, BC, CD, DE, EA$$ và gọi tâm của các hình vuông tương ứng là $$A', B', C', D', E'$$. $$M, N, P, Q$$ lần lượt là trung điểm của $$A'D, BD', B'E', AC'$$. Chứng minh rằng $$MP$$ và $$NQ$$ bằng nhau và vuông góc với nhau.*

![Hình minh họa Mở rộng 11](/public/epsilon/so-22/figures/fig09-22.svg)

**Mở rộng 12.** *Cho lục giác $$ABCDEF$$. Vẽ cùng bên ngoài (hoặc cùng bên trong) lục giác này các hình vuông có các cạnh lần lượt là $$AB, BC, CD, DE, EF, FA$$ và gọi tâm của các hình vuông tương ứng là $$A', B', C', D', E', F'$$. $$M, N, P, Q$$ lần lượt là trung điểm của $$A'D, BD', B'E', C'F$$. Chứng minh rằng $$MP$$ và $$NQ$$ bằng nhau và vuông góc với nhau.*

![Hình minh họa Mở rộng 12](/public/epsilon/so-22/figures/fig09-23.svg)

**Mở rộng 13.** *Cho thất giác $$ABCDEFG$$. Vẽ cùng bên ngoài (hoặc cùng bên trong) thất giác này các hình vuông có các cạnh lần lượt là $$AB, BC, CD, DE, EF, FG, GA$$ và gọi tâm của các hình vuông tương ứng là $$A', B', C', D', E', F', G'$$. $$M, N, P, Q$$ lần lượt là trung điểm của $$A'D', BE', B'F', C'G'$$. Chứng minh rằng $$MP$$ và $$NQ$$ bằng nhau và vuông góc với nhau.*

![Hình minh họa Mở rộng 13](/public/epsilon/so-22/figures/fig09-24.svg)

**Mở rộng 14.** *Cho tám điểm $$A, B, C, D, E, F, G, H$$ tùy ý, $$ABA'$$ là tam giác vuông tại $$A'$$. Vẽ các tam giác $$CDC', EFE', GHG'$$ và $$ABA'$$ đồng dạng cùng hướng. Vẽ các tam giác $$CBB', EDD', GFF', AHH'$$ đồng dạng cùng hướng đồng thời tam giác $$CBB'$$ và $$ABA'$$ đồng dạng ngược hướng. $$M, N, P, Q$$ lần lượt là trung điểm của $$A'E', B'F', C'G', D'H'$$. Chứng minh rằng*

a) $$MP = NQ$$.

b) $$(MP; NQ) = 2(AA'; AB) \pmod\pi$$.

![Hình minh họa Mở rộng 14](/public/epsilon/so-22/figures/fig09-25.svg)

**Mở rộng 15.** *Cho tám điểm $$A, B, C, D, E, F, G, H$$ tùy ý. $$A', B', C', D', E', F', G', H'$$ lần lượt là trung điểm của $$AB, BC, CD, DE, EF, FG, GH, HA$$. Tam giác $$A'B'A''$$ vuông tại $$A''$$. Vẽ các tam giác $$C'D'C'', E'F'E'', G'H'G''$$ và $$A'B'A''$$ đồng dạng cùng hướng. Vẽ các tam giác $$C'B'B'', E'D'D'', G'F'F'', A'H'H''$$ đồng dạng cùng hướng đồng thời tam giác $$C'B'B''$$ và $$A'B'A''$$ đồng dạng ngược hướng. $$M, N, P, Q$$ lần lượt là trung điểm của $$A''E'', B''F'', C''G'', D''H''$$. Chứng minh rằng*

a) *Tam giác $$QNM$$ và $$A'B'A''$$ đồng dạng cùng hướng.*

b) $$MNPQ$$ *là hình chữ nhật.*

![Hình minh họa Mở rộng 15](/public/epsilon/so-22/figures/fig09-26.svg)

**Mở rộng 16.** *Cho tứ giác lồi $$ABCD$$. Các đường phân giác trong của các góc $$A, B, C, D$$ không trùng nhau và theo thứ tự cắt nhau tại $$B', C', D', A'$$. Tiếp tuyến tại $$A$$ của đường tròn $$(DAA')$$ cắt đường tròn $$(ABB')$$ tại $$E$$ (khác $$A$$). Đường thẳng $$BE$$ cắt đường tròn $$(BCC')$$ tại $$C''$$ (khác $$B$$). Đường thẳng đối xứng của $$AE$$ qua $$AA'$$ cắt $$(ABB')$$ tại $$D''$$ (khác $$A$$). Chứng minh rằng*

a) $$AC''$$ *và* $$CD''$$ *cắt nhau tại một giao điểm của* $$(ABB')$$ *và* $$(BCC')$$.

b) $$\dfrac{A'C'}{B'D'} = \dfrac{AC''}{CD''}$$.

![Hình minh họa Mở rộng 16](/public/epsilon/so-22/figures/fig09-27.svg)

## 4. Áp dụng định lý Van Aubel vào giải một số bài toán liên quan đến tam giác

**Bài toán 3.** *Cho một tam giác $$P_1P_2P_3$$, $$P$$ là một điểm ở trong tam giác đó; $$P_1P, P_2P, P_3P$$ cắt các cạnh đối diện tại $$Q_1, Q_2, Q_3$$. Chứng minh rằng trong các tỉ số $$\dfrac{P_1P}{PQ_1}, \dfrac{P_2P}{PQ_2}, \dfrac{P_3P}{PQ_3}$$ có ít nhất một tỉ số không lớn hơn $$2$$ và ít nhất một tỉ số không nhỏ hơn $$2$$.*

*Lời giải.* Gọi $$G$$ là giao điểm của ba đường trung tuyến. Ba trung tuyến $$P_1L, P_2M, P_3N$$ chia tam giác $$P_1P_2P_3$$ thành sáu tam giác nhỏ $$GP_1M, GP_1N, GP_2N, GP_2L, GP_3L, GP_3M$$.

Không mất tính tổng quát, giả sử $$P$$ nằm trong tam giác nhỏ $$GP_1M$$.

Áp dụng định lý Van Aubel, ta có

$$\dfrac{P_1P}{PQ_1} = \dfrac{P_1Q_2}{Q_2P_3} + \dfrac{P_1Q_3}{Q_3P_2} \leqslant 2 \quad \left(\text{vì } \dfrac{P_1Q_2}{Q_2P_3} \leqslant 1; \ \dfrac{P_1Q_3}{Q_3P_2} \leqslant 1\right).$$

Mặt khác, ta lại có

$$\dfrac{P_2P}{PQ_2} = \dfrac{P_2Q_3}{Q_3P_1} + \dfrac{P_2Q_1}{Q_1P_3} \geqslant 2.$$

Dấu bằng ở các biểu thức trên xảy ra khi $$P \equiv G$$ (khi $$P$$ là trọng tâm của tam giác $$P_1P_2P_3$$).

![Hình minh họa Bài toán 3](/public/epsilon/so-22/figures/fig09-28.svg)

Vậy ta suy ra được điều phải chứng minh. $$\square$$

**Bài toán 4.** *Chứng minh rằng hiệu giữa tích ba tỉ số Céva và tổng của chúng là một hằng số, bằng $$2$$.*

![Hình minh họa Bài toán 4](/public/epsilon/so-22/figures/fig09-29.svg)

*Lời giải.* Đặt

$$\dfrac{AB'}{B'C} = m; \quad \dfrac{CA'}{A'B} = n; \quad \dfrac{BC'}{C'A} = t.$$

Áp dụng định lý Van Aubel, ta có

$$\dfrac{AK}{KA'} = \dfrac{AB'}{B'C} + \dfrac{AC'}{C'B} = m + \dfrac{1}{t};$$

$$\dfrac{BK}{KB'} = \dfrac{BC'}{C'A} + \dfrac{BA'}{A'C} = t + \dfrac{1}{n};$$

$$\dfrac{CK}{KC'} = \dfrac{CA'}{A'B} + \dfrac{CB'}{B'A} = n + \dfrac{1}{m}.$$

Tổng ba tỉ số

$$S = m + n + t + \dfrac{1}{m} + \dfrac{1}{n} + \dfrac{1}{t}.$$

Tích ba tỉ số

$$P = \left(m + \dfrac{1}{t}\right)\left(t + \dfrac{1}{n}\right)\left(n + \dfrac{1}{m}\right) = mnt + \dfrac{1}{mnt} + m + n + t + \dfrac{1}{m} + \dfrac{1}{n} + \dfrac{1}{t}.$$

Áp dụng định lý Céva, ta có

$$mnt = \dfrac{1}{mnt} = 1.$$

Vậy $$P - S = 2$$. $$\square$$

**Bài toán 5.** *Xác định diện tích tam giác $$A'B'C'$$ có các đỉnh là chân của một bộ ba cevian cắt nhau trong một tam giác, theo diện tích $$S$$ của tam giác $$ABC$$ và các tỉ số*

$$\dfrac{AB'}{B'C} = m; \quad \dfrac{CA'}{A'B} = n; \quad \dfrac{BC'}{C'A} = t.$$

![Hình minh họa Bài toán 5](/public/epsilon/so-22/figures/fig09-30.svg)

*Lời giải.* Ta có

$$S_{A'B'C'} = S\left(1 - \dfrac{S_{AB'C'}}{S} - \dfrac{S_{BA'C'}}{S} - \dfrac{S_{CA'B'}}{S}\right).$$

Theo bổ đề quen thuộc, ta có

$$\dfrac{S_{AB'C'}}{S} = \dfrac{AB' \cdot AC'}{AC \cdot AB} = \dfrac{AB'}{AB' + B'C} \cdot \dfrac{AC'}{AC' + C'B} = \dfrac{m}{1 + m} \cdot \dfrac{1}{1 + t}.$$

Tương tự,

$$\dfrac{S_{BA'C'}}{S} = \dfrac{t}{1 + t} \cdot \dfrac{1}{1 + n}; \qquad \dfrac{S_{CA'B'}}{S} = \dfrac{n}{1 + n} \cdot \dfrac{1}{1 + m}.$$

Suy ra

$$\begin{aligned}
S_{A'B'C'} &= S\left[1 - \dfrac{m}{(1 + m)(1 + t)} - \dfrac{t}{(1 + t)(1 + n)} - \dfrac{n}{(1 + n)(1 + m)}\right] \\
&= S \cdot \dfrac{1 + mnt}{(1 + m)(1 + n)(1 + t)} \\
&= \dfrac{2S}{(1 + m)(1 + n)(1 + t)} \quad (\text{vì } mnt = 1). \quad \square
\end{aligned}$$

*Các trường hợp đặc biệt:*

1. Các cevian là các cevian trọng tâm:

$$m = n = t = 1; \qquad S_{A'B'C'} = \dfrac{S}{4}.$$

2. Các cevian là các cevian tâm đường tròn nội tiếp:

$$m = \dfrac{c}{a}, \quad n = \dfrac{b}{c}, \quad t = \dfrac{a}{b}; \qquad S_{A'B'C'} = \dfrac{2Sabc}{(a + b)(b + c)(c + a)}.$$

3. Các cevian là các cevian trực tâm:

$$m = \dfrac{c\cos A}{a\cos C}, \quad n = \dfrac{b\cos C}{c\cos B}, \quad t = \dfrac{a\cos B}{b\cos A};$$

$$S_{A'B'C'} = \dfrac{2Sabc\cos A\cos B\cos C}{(b\cos A + a\cos B)(c\cos B + b\cos C)(a\cos C + c\cos A)};$$

$$S_{A'B'C'} = 2S\cos A\cos B\cos C$$

(vì $$c\cos B + b\cos C = a$$, $$a\cos C + c\cos A = b$$, $$b\cos A + a\cos B = c$$).

4. Khi các cevian là các cevian Gergonne, các cevian Nagel, tính $$S_{A'B'C'}$$?

**Bài toán 6.** *Cho tam giác $$ABC$$, trên ba cạnh $$BC, CA, AB$$ lần lượt lấy ba điểm $$A', B', C'$$ sao cho $$AA', BB', CC'$$ đồng quy tại $$K$$. Gọi $$N, M$$ lần lượt là giao điểm của $$A'B'$$ và $$CC'$$, $$A'C'$$ và $$BB'$$. Tia $$AM$$, tia $$AN$$ lần lượt cắt $$BC$$ tại $$E, F$$. Chứng minh rằng*

a) $$EN, FM, AA'$$ *đồng quy tại* $$I$$.

b) $$IA \cdot KA' = 3IA' \cdot KA$$.

![Hình minh họa Bài toán 6](/public/epsilon/so-22/figures/fig09-31.svg)

*Lời giải.*

a) Áp dụng định lý Menelaus cho tam giác $$ABE$$ với cát tuyến $$A'MC'$$, ta có

$$\dfrac{AM}{ME} \cdot \dfrac{EA'}{A'B} \cdot \dfrac{BC'}{C'A} = 1 \Rightarrow \dfrac{AM}{ME} = \dfrac{C'A}{BC'} \cdot \dfrac{A'B}{EA'}.$$

Áp dụng định lý Menelaus cho tam giác $$AFC$$ với cát tuyến $$A'NB'$$, ta có

$$\dfrac{FN}{NA} \cdot \dfrac{AB'}{B'C} \cdot \dfrac{CA'}{A'F} = 1 \Rightarrow \dfrac{FN}{NA} = \dfrac{A'F}{CA'} \cdot \dfrac{B'C}{AB'}.$$

Theo định lý Céva, ta suy ra được

$$\dfrac{AM}{ME} \cdot \dfrac{EA'}{A'F} \cdot \dfrac{FN}{NA} = \left(\dfrac{C'A}{BC'} \cdot \dfrac{A'B}{EA'}\right) \cdot \dfrac{EA'}{A'F} \cdot \left(\dfrac{A'F}{CA'} \cdot \dfrac{B'C}{AB'}\right) = \dfrac{C'A}{BC'} \cdot \dfrac{A'B}{CA'} \cdot \dfrac{B'C}{AB'} = 1.$$

Áp dụng định lý Céva đảo, ta có $$AA', EN, FM$$ đồng quy tại $$I$$.

b) Áp dụng định lý Van Aubel cho tam giác $$ABA'$$, $$ACA'$$, $$AEF$$, ta có

$$\dfrac{AM}{ME} = \dfrac{AK}{KA'} + \dfrac{AC'}{C'B}; \tag{1}$$

$$\dfrac{AN}{NF} = \dfrac{AK}{KA'} + \dfrac{AB'}{B'C}; \tag{2}$$

$$\dfrac{AI}{IA'} = \dfrac{AM}{ME} + \dfrac{AN}{NF}. \tag{3}$$

Thay $$(1)$$ và $$(2)$$ vào $$(3)$$ ta được

$$2\dfrac{AK}{KA'} + \dfrac{AC'}{C'B} + \dfrac{AB'}{B'C} = \dfrac{AI}{IA'}. \tag{4}$$

Áp dụng định lý Van Aubel cho tam giác $$ABC$$, ta có

$$\dfrac{AC'}{C'B} + \dfrac{AB'}{B'C} = \dfrac{AK}{KA'}.$$

Thay vào $$(4)$$ ta được

$$3\dfrac{AK}{KA'} = \dfrac{AI}{IA'} \Rightarrow 3IA' \cdot AK = KA' \cdot AI. \quad \square$$

**Bài toán 7.** *Cho $$K$$ là điểm nằm trong tam giác $$ABC$$. Gọi $$D, E, F$$ lần lượt là giao điểm của $$AK$$ và $$BC$$; $$BK$$ và $$AC$$; $$CK$$ và $$AB$$. Chứng minh rằng*

$$\dfrac{AK}{KD} + \dfrac{BK}{KE} + \dfrac{CK}{KF} \geqslant 6.$$

![Hình minh họa Bài toán 7](/public/epsilon/so-22/figures/fig09-32.svg)

*Lời giải.* Áp dụng định lý Van Aubel cho tam giác $$ABC$$, ta có

$$\dfrac{AK}{KD} = \dfrac{AE}{EC} + \dfrac{AF}{FB}; \quad \dfrac{BK}{KE} = \dfrac{FB}{AF} + \dfrac{BD}{DC}; \quad \dfrac{KC}{FK} = \dfrac{EC}{AE} + \dfrac{DC}{BD}.$$

Cộng vế theo vế của các đẳng thức trên, ta được

$$\dfrac{AK}{KD} + \dfrac{BK}{KE} + \dfrac{KC}{FK} = \left(\dfrac{AE}{EC} + \dfrac{EC}{AE}\right) + \left(\dfrac{AF}{FB} + \dfrac{FB}{AF}\right) + \left(\dfrac{BD}{DC} + \dfrac{DC}{BD}\right) \underset{AM-GM}{\geqslant} 6.$$

Dấu bằng xảy ra khi $$E, F, D$$ lần lượt là trung điểm của các cạnh $$CA, AB, BC$$ (khi $$K$$ là trọng tâm của tam giác $$ABC$$). $$\square$$

![Hình minh họa Bài toán 8 (trường hợp XY song song BC)](/public/epsilon/so-22/figures/fig09-33.svg)

**Bài toán 8.** *Cho tam giác $$ABC$$, $$A_1$$ là điểm trên cạnh $$BC$$ sao cho $$\dfrac{A_1B}{A_1C} = \dfrac{\gamma}{\beta}$$ (hoặc $$\dfrac{\alpha}{\beta}$$). Gọi $$X$$ và $$Y$$ lần lượt là các điểm trên cạnh $$AB$$ và $$AC$$, $$M$$ là giao điểm của đoạn thẳng $$XY$$ với $$AA_1$$. Chứng minh rằng*

$$\gamma\dfrac{YC}{YA} + \beta\dfrac{XB}{XA} = (\gamma + \beta)\dfrac{A_1M}{MA}.$$

*Lời giải.* Đầu tiên giả sử rằng $$XY$$ song song với $$BC$$. Khi đó

$$\dfrac{XB}{XA} = \dfrac{YC}{YA} = \dfrac{MA_1}{MA}$$

nên kết quả đúng với mọi $$\beta, \gamma$$.

![Hình minh họa Bài toán 8 (trường hợp XY cắt BC tại Z)](/public/epsilon/so-22/figures/fig09-34.svg)

Giả sử $$XY$$ và $$BC$$ cắt nhau tại $$Z$$.

Áp dụng định lý Menelaus cho tam giác $$AA_1C$$ và $$AA_1B$$ với cát tuyến $$MXZ$$, ta có

$$\dfrac{YC}{YA} \cdot \dfrac{MA}{MA_1} \cdot \dfrac{ZA_1}{ZC} = 1, \qquad \dfrac{XB}{XA} \cdot \dfrac{MA}{MA_1} \cdot \dfrac{ZA_1}{ZB} = 1.$$

Suy ra

$$\begin{aligned}
\beta\dfrac{XB}{XA} + \gamma\dfrac{YC}{YA} &= \beta\dfrac{MA_1 \cdot ZB}{MA \cdot ZA_1} + \gamma\dfrac{MA_1 \cdot ZC}{MA \cdot ZA_1} \\
&= \dfrac{MA_1}{MA \cdot ZA_1}(\beta ZB + \gamma ZC) \\
&= \dfrac{MA_1}{MA \cdot ZA_1}(\beta ZA_1 - \beta BA_1 + \gamma ZA_1 + \gamma A_1C) \\
&= (\beta + \gamma)\dfrac{MA_1}{MA \cdot ZA_1}ZA_1 \quad \left(\text{vì } \dfrac{A_1B}{A_1C} = \dfrac{\gamma}{\beta}\right) \\
&= (\beta + \gamma)\dfrac{MA_1}{MA}. \quad \square
\end{aligned}$$

**Bài toán 9.** *Cho tam giác $$ABC$$ có ba cevian $$AA_1, BB_1, CC_1$$ giao nhau tại $$M$$. Giả sử*

$$\dfrac{A_1B}{A_1C} = \dfrac{\gamma}{\beta}; \quad \dfrac{B_1C}{B_1A} = \dfrac{\alpha}{\gamma}; \quad \dfrac{C_1A}{C_1B} = \dfrac{\beta}{\alpha}.$$

*Nếu $$X$$ và $$Y$$ lần lượt là hai điểm trên cạnh $$AB$$ và $$AC$$ thì $$M$$ nằm trên đoạn $$XY$$ khi và chỉ khi*

$$\beta\dfrac{XB}{XA} + \gamma\dfrac{YC}{YA} = \alpha.$$

![Hình minh họa Bài toán 9](/public/epsilon/so-22/figures/fig09-35.svg)

*Lời giải.* Áp dụng định lý Van Aubel, ta có

$$\dfrac{AM}{A_1M} = \dfrac{AC_1}{C_1B} + \dfrac{AB_1}{B_1C} = \dfrac{\beta}{\alpha} + \dfrac{\gamma}{\alpha} = \dfrac{\beta + \gamma}{\alpha}.$$

Bây giờ giả sử $$M$$ nằm trên đoạn $$XY$$. Theo bài toán 8, ta được

$$\beta\dfrac{XB}{XA} + \gamma\dfrac{YC}{YA} = (\beta + \gamma)\dfrac{A_1M}{MA} = (\beta + \gamma)\dfrac{\alpha}{\beta + \gamma} = \alpha.$$

Ngược lại, giả sử $$XY$$ và $$AA_1$$ giao nhau tại $$M'$$. Ta sẽ chỉ ra $$M'$$ trùng với $$M$$.

Theo bài toán 8, ta có

$$\beta\dfrac{XB}{XA} + \gamma\dfrac{YC}{YA} = (\beta + \gamma)\dfrac{A_1M'}{M'A}.$$

Theo giả thiết, ta có

$$\beta\dfrac{XB}{XA} + \gamma\dfrac{YC}{YA} = \alpha.$$

Do đó

$$\dfrac{A_1M}{AM} = \dfrac{\alpha}{\beta + \gamma} = \dfrac{A_1M'}{AM'},$$

nên $$M$$ và $$M'$$ trùng nhau. Do đó $$M$$ phải nằm trên đoạn $$XY$$. $$\square$$

**Hệ quả 6.** *Nếu $$G$$ là trọng tâm của tam giác $$ABC$$ thì $$\alpha = \beta = \gamma = 1$$, và $$G$$ nằm trên đường thẳng $$XY$$ khi và chỉ khi*

$$\dfrac{XB}{XA} + \dfrac{YC}{YA} = 1.$$

**Hệ quả 7.** *Nếu $$I$$ là tâm đường tròn nội tiếp tam giác $$ABC$$ thì các giá trị của $$\alpha, \beta$$ và $$\gamma$$ được xác định bằng độ dài các cạnh của tam giác*

$$\alpha = a; \quad \beta = b; \quad \gamma = c.$$

*Do đó $$I$$ nằm trên đường thẳng $$XY$$ khi và chỉ khi*

$$b\dfrac{XB}{XA} + c\dfrac{YC}{YA} = a.$$

**Hệ quả 8.** *Nếu $$H$$ là trực tâm của tam giác $$ABC$$ thì tỉ số các cạnh được xác định bởi*

$$\alpha = \tan\angle BAC; \quad \beta = \tan\angle ABC; \quad \gamma = \tan\angle ACB.$$

*Khi đó $$H$$ nằm trên đường thẳng $$XY$$ khi và chỉ khi*

$$\dfrac{XB}{XA}\tan\angle ABC + \dfrac{YC}{YA}\tan\angle ACB = \tan\angle BAC.$$

### Bài tập rèn luyện

**Bài tập 4.** *Nếu ba đường thẳng $$AA', BB', CC'$$ cắt nhau tại một điểm $$K$$ nằm trong tam giác $$ABC$$ thì*

$$\dfrac{KA'}{AA'} + \dfrac{KB'}{BB'} + \dfrac{KC'}{CC'} = 1 \quad \text{và} \quad \dfrac{AK}{AA'} + \dfrac{BK}{BB'} + \dfrac{CK}{CC'} = 2.$$

**Bài tập 5.** *Từ các đỉnh $$A, B, C$$ của một tam giác $$ABC$$, kẻ các đường thẳng lần lượt song song với các cạnh $$B'C', C'A', A'B'$$ của tam giác $$A'B'C'$$. Chứng minh rằng nếu các đường thẳng này đồng quy thì các đường thẳng kẻ từ $$A', B', C'$$ và theo thứ tự song song với $$BC, CA, AB$$ cũng đồng quy.*

**Bài tập 6.** *Trên ba cạnh $$BC, CA, AB$$ của tam giác $$ABC$$ lần lượt lấy ba điểm $$H, M, N$$ sao cho ba đoạn thẳng $$AH, BM, CN$$ đồng quy tại $$G$$. Gọi $$P, Q$$ lần lượt là giao điểm của $$HN$$ và $$BM$$, $$HM$$ và $$CN$$. Tia $$AP$$ và tia $$AQ$$ cắt cạnh $$BC$$ lần lượt tại $$E$$ và $$F$$. Chứng minh rằng*

$$\dfrac{AP}{PE} + \dfrac{AQ}{QF} = 3\left(\dfrac{AN}{NB} + \dfrac{AM}{MC}\right).$$

*Khi $$G$$ là trung điểm $$AH$$, tính $$\dfrac{AP}{PE} + \dfrac{AQ}{QF}$$.*

**Bài tập 7 (Intervarsity Ireland 2006).** *Cho tam giác $$ABC$$, $$X$$ và $$Y$$ lần lượt là các điểm trên cạnh $$AB$$ và $$AC$$ sao cho đường thẳng $$XY$$ chia đôi diện tích tam giác, các điểm $$X$$ và $$Y$$ chia đôi chu vi tam giác $$ABC$$. Chứng minh rằng tâm đường tròn nội tiếp $$I$$ nằm trên đoạn $$XY$$.*

## Tài liệu tham khảo

[1] BÀI TOÁN HAY - LỜI GIẢI ĐẸP - ĐAM MÊ TOÁN HỌC, `https://www.facebook.com/groups/652284361511408`.

[2] MATH WARS PROJECT, `https://www.facebook.com/Math-Wars-Project-108594537589543`.

[3] NGUYỄN ĐÌNH HUY (2018), *Định lý Van Aubel và ứng dụng trong việc giải một số bài toán hình học dành cho học sinh giỏi*, Luận văn Thạc sĩ toán học, Trường Đại học Thái Nguyên.

[4] NGUYỄN NGỌC GIANG (2015), *Sáng tạo với định lí van Aubel*, TP. Hồ Chí Minh.

[5] TRẦN XUÂN BANG, *Đường tròn bàng tiếp trong tam giác*, Trường THPT Chuyên Quảng Bình.

[6] YUTAKA NISHIYAMA (2011), *The beautiful geometric theorem of Van Aubel*, International Journal of Pure and Applied Mathematics, 66(1), 71-80.
