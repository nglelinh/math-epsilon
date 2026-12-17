---
layout: epsilon_article
issue_slug: "so-15"
slug: "13-ve-duong-tron-soddy"
section: "Hình học"
title: "Về đường tròn Soddy"
author: "Nguyễn Minh Khang"
pages: "130–148"
year: 2019
lang: vi
permalink: /epsilon/so-15/ve-duong-tron-soddy/
---

*Nguyễn Minh Khang (Lớp Chuyên Tin PTNK TPHCM 2017–2020)*

**Tóm tắt.** Với ba đường tròn đôi một tiếp xúc ngoài nhau thì luôn tồn tại một đường tròn tiếp xúc ngoài và một đường tròn tiếp xúc trong với cả ba đường tròn đã cho. Các đường tròn đó được gọi là đường tròn Soddy. Bài viết sau sẽ giới thiệu các tính chất và các bài toán hình học liên quan đến đường tròn này.

## 1. Định nghĩa và tính chất cơ bản

Frederick Soddy, một nhà hóa học phóng xạ người Anh, nhận giải Nobel Hóa học vào năm 1921 nhờ công trình nghiên cứu về sự biến đổi của các nguyên tố hóa học và chứng minh sự xuất hiện đồng vị của các nguyên tố phóng xạ. Ngoài ra, ông đã nghiên cứu định lí Descartes về 4 đường tròn đôi một tiếp xúc nhau và đưa ra kết quả sau vào năm 1936:

**Định nghĩa 1 (Đường tròn Soddy, 1936).** Cho tam giác $$ABC$$ có $$I$$ là tâm nội tiếp. Gọi $$D, E, F$$ lần lượt là hình chiếu của $$I$$ lên các cạnh $$BC, CA, AB$$. Khi đó tồn tại duy nhất 1 đường tròn tiếp xúc ngoài với 3 đường tròn $$(A; AF)$$, $$(B; BD)$$, $$(C; CE)$$ và tồn tại duy nhất 1 đường tròn tiếp xúc trong với 3 đường tròn $$(A; AF)$$, $$(B; BD)$$, $$(C; CE)$$. Các đường tròn này lần lượt gọi là đường tròn Soddy ngoại tiếp và nội tiếp.

![Đường tròn Soddy nội tiếp và ngoại tiếp](/public/epsilon/so-15/figures/fig13-1.svg)

![Đường thẳng Soddy qua hai tâm Soddy](/public/epsilon/so-15/figures/fig13-2.svg)

**Tính chất 1.** Tâm đường tròn Soddy ngoại tiếp là điểm đẳng cự (isoperimetric) của $$\triangle ABC$$, nghĩa là chu vi các tam giác $$MAB, MBC, MCA$$ bằng nhau.

**Ví dụ 1.** Cho tam giác $$ABC$$. Hãy tìm một điểm $$M$$ trên mặt phẳng sao cho các tam giác $$MAB, MBC, MCA$$ có chu vi bằng nhau.

*Lời giải.* Dựng các đường tròn tâm $$A, B, C$$ đôi một tiếp xúc ngoài nhau. Gọi $$M$$ là tâm đường tròn Soddy ngoại tiếp các đường tròn tâm $$A, B, C$$ với $$X, Y, Z$$ là các tiếp điểm tương ứng. Ta có được:

$$P_{MAB} = MA + AB + BM = MA + AF + FB + MB = MA + AX + BY + BM = MX + MY = 2R_M.$$

![Ví dụ 1: Tâm đường tròn Soddy ngoại tiếp](/public/epsilon/so-15/figures/fig13-3.svg)

Tương tự, ta cũng có chu vi các tam giác $$MBC$$ và $$MCA$$ cũng bằng 2 lần bán kính đường tròn Soddy ngoại tiếp. Vậy điểm $$M$$ là tâm đường tròn Soddy ngoại tiếp để chu vi các tam giác $$MAB, MBC, MCA$$ bằng nhau. $$\square$$

**Tính chất 2.** Đường tròn Soddy ngoại tiếp tồn tại khi và chỉ khi $$\frac{1}{\sqrt{r_b}} + \frac{1}{\sqrt{r_c}} > \frac{1}{\sqrt{r_a}}$$ hay $$a + b + c > 4R + r$$.

**Tính chất 3.** Tâm đường tròn Soddy nội tiếp là điểm "equal tour" của tam giác $$ABC$$. Tâm đường tròn Soddy ngoại tiếp cũng là điểm "equal tour" của tam giác $$ABC$$ khi $$\frac{1}{\sqrt{r_b}} + \frac{1}{\sqrt{r_c}} < \frac{1}{\sqrt{r_a}}$$ hay $$a + b + c < 4R + r$$.

**Ví dụ 2.** Cho $$\triangle ABC$$ và điểm $$M$$, kí hiệu $$\ell_{AB} = AM + MB - AB$$. Tìm vị trí điểm $$M$$ sao cho $$\ell_{AB} = \ell_{BC} = \ell_{CA}$$.

*Lời giải.* Ta xét hai trường hợp:

*Trường hợp 1:* $$a + b + c > 4R + r$$. Dựng các đường tròn tâm $$A, B, C$$ đôi một tiếp xúc ngoài nhau. Gọi $$M$$ là tâm đường tròn Soddy nội tiếp các đường tròn tâm $$A, B, C$$ với $$X, Y, Z$$ là các tiếp điểm tương ứng. Ta có được:

$$\ell_{AB} = AM + MB - AB = AX + XM + MX + XB - AF - FB = 2R_M.$$

Tương tự, ta cũng có $$\ell_{BC} = \ell_{CA} = 2R_M$$. Vậy $$M$$ là tâm đường tròn Soddy nội tiếp để $$\ell_{AB} = \ell_{BC} = \ell_{CA}$$.

![Ví dụ 2: Tâm đường tròn Soddy nội tiếp](/public/epsilon/so-15/figures/fig13-4.svg)

*Trường hợp 2:* $$a + b + c < 4R + r$$. Giải tương tự với trường hợp trên. $$\square$$

**Tính chất 4.** Đường tròn Soddy ngoại tiếp có thể suy biến thành tiếp tuyến chung ngoài của 3 đường tròn. Khi đó $$\frac{1}{\sqrt{r_b}} + \frac{1}{\sqrt{r_c}} = \frac{1}{\sqrt{r_a}}$$ hay $$a + b + c = 4R + r$$.

**Tính chất 5.** Cho tam giác $$ABC$$ thỏa $$a + b + c = 4R + r$$ hay ba đường tròn $$(A), (B), (C)$$ thỏa $$\frac{1}{\sqrt{r_b}} + \frac{1}{\sqrt{r_c}} = \frac{1}{\sqrt{r_a}}$$ thì $$XY = 2\sqrt{r_a r_b}$$, $$YZ = 2\sqrt{r_b r_c}$$, $$ZX = 2\sqrt{r_c r_a}$$.

![Tính chất 5: Trường hợp suy biến thành tiếp tuyến chung ngoài](/public/epsilon/so-15/figures/fig13-5.svg)

## 2. Sự tồn tại của đường tròn Soddy

**Ví dụ 3.** Cho tam giác $$ABC$$.

a) Chứng minh tồn tại duy nhất bộ 3 đường tròn có tâm lần lượt tại $$A, B, C$$ đôi một tiếp xúc ngoài nhau.

b) Chứng minh tồn tại duy nhất 1 đường tròn tiếp xúc ngoài với 3 đường tròn trên và tồn tại duy nhất 1 đường tròn tiếp xúc trong với 3 đường tròn trên.

*Lời giải.*

a) Gọi $$(I)$$ là đường tròn nội tiếp tam giác $$ABC$$ tiếp xúc với $$BC, CA, AB$$ lần lượt tại $$D, E, F$$ thì ta có $$(A; AF)$$, $$(B; BD)$$, $$(C; CE)$$ đôi một tiếp xúc ngoài nhau.

Xét bộ ba đường tròn $$(A; R_1)$$, $$(B; R_2)$$, $$(C; R_3)$$ cũng đôi một tiếp xúc ngoài nhau. Với $$D', E', F'$$ lần lượt là tiếp điểm của các cặp đường tròn $$(B; R_2)$$ và $$(C; R_3)$$, $$(C; R_3)$$ và $$(A; R_1)$$, $$(A; R_1)$$ và $$(B; R_2)$$, ta có được:

$$AE' = \frac{AB + AC - BC}{2}.$$

Suy ra $$E'$$ là tiếp điểm của đường tròn nội tiếp tam giác $$ABC$$ với $$AC$$. Suy ra điểm $$E'$$ trùng với $$E$$.

![Ví dụ 3a: Bộ ba đường tròn tâm A, B, C](/public/epsilon/so-15/figures/fig13-6.svg)

Tương tự, ta cũng có $$D' \equiv D$$ và $$F' \equiv F$$. Vậy $$(A; AF), (B; BD), (C; CE)$$ trùng với $$(A; R_1), (B; R_2), (C; R_3)$$. Vậy chỉ tồn tại duy nhất bộ 3 đường tròn có tâm lần lượt tại $$A, B, C$$ đôi một tiếp xúc ngoài nhau.

b) Xét phép nghịch đảo cực $$D$$ phương tích $$k > 0$$, ta có:

$$\begin{cases} (A; AF) \leftrightarrow \Omega \\ (B; BD) \leftrightarrow d_B \\ (C; CE) \leftrightarrow d_C \end{cases}$$

Mà do $$(B; BD)$$ và $$(C; CE)$$ tiếp xúc nhau nên $$d_B$$ song song với $$d_C$$, $$(A; AF)$$ tiếp xúc với $$(B; BD)$$ và $$(C; CE)$$ nên $$\Omega$$ vừa tiếp xúc với $$d_B$$ và $$d_C$$.

![Ví dụ 3b: Phép nghịch đảo cực D](/public/epsilon/so-15/figures/fig13-7.svg)

Sau khi đổi mô hình bài toán, dễ thấy chỉ tồn tại duy nhất 2 đường tròn $$\omega$$ và $$\omega'$$ vừa tiếp xúc với $$\Omega$$, $$d_B$$ và $$d_C$$, nghĩa là chỉ tồn tại duy nhất 1 đường tròn tiếp xúc ngoài và tồn tại duy nhất 1 đường tròn tiếp xúc trong với 3 đường tròn $$(A; AF)$$, $$(B; BD)$$, $$(C; CE)$$. $$\square$$

## 3. Cách dựng đường tròn Soddy

### 3.1. Dựng đường tròn Soddy ngoại tiếp

Cho tam giác $$ABC$$, không mất tính tổng quát giả sử rằng $$AB$$ là cạnh nhỏ nhất trong 3 cạnh của tam giác $$ABC$$.

1. Lấy điểm $$X$$ trên cạnh $$AC$$ sao cho $$AX = AB$$.
2. Lấy điểm $$Y$$ trên cạnh $$BC$$ sao cho $$CY = CX$$.
3. Gọi $$D$$ là trung điểm $$BY$$, lấy điểm $$E$$ trên cạnh $$AB$$ sao cho $$BE = BD$$.
4. Gọi $$Z$$ là giao điểm của đường cao hạ từ $$A$$ của tam giác $$ABC$$ với đường tròn tâm $$A$$ bán kính $$AE$$ sao cho $$Z$$ gần với $$BC$$ nhất có thể.
5. Gọi $$A'$$ là điểm đối xứng với $$A$$ qua $$Z$$, và $$W$$ là giao điểm khác $$Z$$ của $$DZ$$ với $$(A; AE)$$.
6. Gọi $$T$$ là giao điểm của $$AW$$ với $$A'D$$. Đường tròn tâm $$T$$ bán kính $$TW$$ chính là đường tròn Soddy ngoại tiếp của các đường tròn $$(A; AE)$$, $$(B; BE)$$ và $$(C; CD)$$.

![Cách dựng đường tròn Soddy ngoại tiếp](/public/epsilon/so-15/figures/fig13-8.svg)

### 3.2. Dựng đường tròn Soddy nội tiếp

Cho tam giác $$ABC$$, không mất tính tổng quát giả sử rằng $$AB$$ là cạnh nhỏ nhất trong 3 cạnh của tam giác $$ABC$$.

1. Lấy điểm $$X$$ trên cạnh $$AC$$ sao cho $$AX = AB$$.
2. Lấy điểm $$Y$$ trên cạnh $$BC$$ sao cho $$CY = CX$$.
3. Gọi $$D$$ là trung điểm $$BY$$, lấy điểm $$E$$ trên cạnh $$AB$$ sao cho $$BE = BD$$.
4. Gọi $$Z$$ và $$Z'$$ là giao điểm của đường cao hạ từ $$A$$ của tam giác $$ABC$$ với đường tròn tâm $$A$$ bán kính $$AE$$ sao cho $$Z$$ xa $$BC$$ nhất có thể.
5. Gọi $$A'$$ là điểm đối xứng với $$A$$ qua $$Z'$$.
6. Gọi $$W$$ là điểm đối xứng của $$A'$$ qua $$A$$.
7. Đường cao hạ từ $$B$$ của tam giác $$ABC$$ cắt đường tròn tâm $$B$$ bán kính $$BE$$ tại $$T$$.
8. Gọi $$L$$ là điểm đối xứng với $$B$$ qua $$T$$, $$F$$ là giao điểm của $$(A; AE)$$ với $$AC$$.
9. $$LF$$ cắt $$(B; BE)$$ tại $$K$$, cắt $$WD$$ tại $$J$$. Đường tròn tâm $$J$$ bán kính $$JK$$ chính là đường tròn Soddy nội tiếp của các đường tròn $$(A; AE)$$, $$(B; BE)$$ và $$(C; CD)$$.

![Cách dựng đường tròn Soddy nội tiếp](/public/epsilon/so-15/figures/fig13-9.svg)

## 4. Bán kính của đường tròn Soddy

**Định lý 1.** Bán kính của đường tròn Soddy ngoại tiếp là

$$\frac{r_1 r_2 r_3}{r_1 r_2 + r_2 r_3 + r_3 r_1 + 2\sqrt{r_1 r_2 r_3 (r_1 + r_2 + r_3)}}.$$

Bán kính của đường tròn Soddy nội tiếp là

$$\frac{r_1 r_2 r_3}{r_1 r_2 + r_2 r_3 + r_3 r_1 - 2\sqrt{r_1 r_2 r_3 (r_1 + r_2 + r_3)}}.$$

Sử dụng công thức Descartes liên hệ giữa bán kính 4 đường tròn.

**Bổ đề (Công thức Descartes, 1643).** Công thức Descartes đưa ra sự liên hệ giữa các bán kính của 4 đường tròn đôi một tiếp xúc nhau:

$$(k_1 + k_2 + k_3 + k_4)^2 = 2(k_1^2 + k_2^2 + k_3^2 + k_4^2) \quad \text{với } k_i = \pm \frac{1}{r_i}.$$

Ta xét các ví dụ sau:

- Đường tròn $$A$$ và $$B$$ tiếp xúc ngoài nhau nên $$k_A = \frac{1}{r_A} = 2$$ và $$k_B = \frac{1}{r_B} = 1$$.

![Định lý Descartes: Tiếp xúc ngoài](/public/epsilon/so-15/figures/fig13-10.svg)

- Đường tròn $$A$$ tiếp xúc trong với đường tròn $$B$$ nên $$k_A = \frac{1}{r_A} = 2$$ và $$k_B = -\frac{1}{r_B} = -1$$.

![Định lý Descartes: Tiếp xúc trong](/public/epsilon/so-15/figures/fig13-11.svg)

**Ví dụ 4 (AMC 2004).** Cho đường tròn $$A, B, C$$ đôi một tiếp xúc ngoài nhau và cùng tiếp xúc trong với đường tròn $$D$$. Biết rằng đường tròn $$B$$ và $$C$$ bằng nhau, đường tròn $$A$$ có bán kính là 1 và đi qua tâm của đường tròn $$D$$. Tính bán kính của đường tròn $$B$$.

![Ví dụ 4 (AMC 2004)](/public/epsilon/so-15/figures/fig13-12.svg)

*Lời giải.* Áp dụng công thức Descartes liên hệ giữa 4 bán kính đường tròn có bán kính lần lượt là $$2, 1, r$$ và $$r$$:

$$\left(-\frac{1}{2} + 1 + \frac{1}{r} + \frac{1}{r}\right)^2 = 2\left[\left(-\frac{1}{2}\right)^2 + 1^2 + \left(\frac{1}{r}\right)^2 + \left(\frac{1}{r}\right)^2\right].$$

Suy ra

$$\frac{1}{4} + \frac{2}{r} + \frac{4}{r^2} = \frac{5}{2} + \frac{4}{r^2},$$

rút gọn 2 vế ta có $$\frac{9}{4} = \frac{2}{r}$$, suy ra $$r = \frac{8}{9}$$. $$\square$$

## 5. Các đường tròn có mô hình tương tự đường tròn Soddy

### 5.1. Đường tròn Lucas, 1879

Cho tam giác $$ABC$$. Dựng bên ngoài tam giác $$ABC$$ hình vuông $$BCDE$$. $$BC$$ cắt $$AE$$ và $$AD$$ lần lượt tại $$G$$ và $$F$$. Đường vuông góc với $$BC$$ tại $$G$$ cắt cạnh $$AB$$ tại $$M$$, đường vuông góc với $$BC$$ tại $$F$$ cắt cạnh $$AC$$ tại $$N$$. Khi đó đường tròn ngoại tiếp tam giác $$AMN$$ được gọi là đường tròn Lucas đỉnh $$A$$ của tam giác $$ABC$$.

![Đường tròn Lucas đỉnh A](/public/epsilon/so-15/figures/fig13-13.svg)

Tương tự, đường tròn Lucas đỉnh $$B$$ và đường tròn Lucas đỉnh $$C$$ của tam giác $$ABC$$ được xác định tương tự.

### 5.2. Bán kính đường tròn Lucas

**Ví dụ 5.** Bán kính của đường tròn Lucas đỉnh $$A$$ là $$\frac{R \cdot bc}{bc + 2aR}$$. Tương tự bán kính của đường tròn Lucas đỉnh $$B$$, đỉnh $$C$$ lần lượt là $$\frac{R \cdot ca}{ca + 2bR}$$ và $$\frac{R \cdot ab}{ab + 2cR}$$.

*Lời giải.* Xét phép vị tự tâm $$A$$ tỉ số $$\frac{h_a}{h_a + a}$$ và $$h_a = \frac{2S}{a}$$ nên ta có $$\frac{h_a}{h_a + a} = \frac{2S}{2S + a^2}$$. Suy ra:

$$R_A = R \cdot \frac{2S}{2S + a^2} = \frac{abc}{4S} \cdot \frac{2S}{2S + a^2} = \frac{abc}{4S + 2a^2} = \frac{abc}{\frac{abc}{R} + 2a^2} = \frac{R \cdot bc}{bc + 2aR}. \qquad \square$$

**Ví dụ 6 (Paul Yiu – Hatzipolakis, 2001).** Chứng minh các đường tròn Lucas đỉnh $$A, B, C$$ của tam giác $$ABC$$ tiếp xúc nhau từng đôi một và tiếp xúc trong với đường tròn ngoại tiếp tam giác $$ABC$$.

![Ví dụ 6: Ba đường tròn Lucas](/public/epsilon/so-15/figures/fig13-14.svg)

*Lời giải.* Vì tam giác $$AXY$$ đồng dạng với tam giác $$ABC$$ nên xét phép vị tự biến tam giác $$AXY$$ thành tam giác $$ABC$$ thì:

$$(AXY) \leftrightarrow (ABC) \quad \text{và} \quad L_a \leftrightarrow O.$$

Suy ra các điểm $$A, L_a, O$$ thẳng hàng nên ta có

$$OL_a = R - R_a = \frac{abc}{4S} - \frac{R \cdot bc}{bc + 2aR} = \frac{2aR^2}{bc + 2aR} = \frac{2aR}{bc} \cdot R_a.$$

Tương tự, ta cũng có $$OL_b = \frac{2bR}{ca} \cdot R_b$$. Hơn nữa $$\widehat{L_a O L_b} = 2\widehat{C}$$, nên áp dụng định lí cosine cho $$\triangle L_a O L_b$$:

$$\begin{aligned}
L_a L_b^2 &= OL_a^2 + OL_b^2 - 2 \cdot OL_a \cdot OL_b \cdot \cos \widehat{L_a O L_b} \\
&= (R - R_a)^2 + (R - R_b)^2 - 2(R - R_a)(R - R_b)\cos 2\widehat{C} \\
&= (R - R_a)^2 + (R - R_b)^2 - 2(R - R_a)(R - R_b)(1 - 2\sin^2 \widehat{C}) \\
&= (R_a - R_b)^2 + 4(R - R_a)(R - R_b)\sin^2 \widehat{C} \\
&= (R_a - R_b)^2 + 4 R_a R_b \frac{4R^2 \sin^2 \widehat{C}}{c^2} \\
&= (R_a + R_b)^2.
\end{aligned}$$

Suy ra đường tròn Lucas đỉnh $$A$$ và đường tròn Lucas đỉnh $$B$$ tiếp xúc ngoài với nhau. Tương tự, ta có được các đường tròn Lucas đều đôi một tiếp xúc ngoài nhau. Hơn nữa, các điểm $$A, L_a, O$$ thẳng hàng nên tương tự các điểm $$B, L_b, O$$ thẳng hàng và $$C, L_c, O$$ thẳng hàng. Dẫn đến các đường tròn Lucas đều tiếp xúc trong đường tròn ngoại tiếp tam giác $$ABC$$. Vậy các đường tròn Lucas đỉnh $$A, B, C$$ của tam giác $$ABC$$ tiếp xúc nhau từng đôi một và tiếp xúc trong với đường tròn ngoại tiếp tam giác $$ABC$$. $$\square$$

### 5.3. Đường tròn Malfatti, 1803

Cho tam giác $$ABC$$, đường tròn $$\alpha$$ tiếp xúc với $$AB, AC$$, đường tròn $$\beta$$ tiếp xúc với $$BA, BC$$, đường tròn $$\gamma$$ tiếp xúc với $$CA, CB$$ và ba đường tròn $$\alpha, \beta, \gamma$$ đôi một tiếp xúc với nhau. Các đường tròn $$\alpha, \beta, \gamma$$ được gọi là các đường tròn Malfatti.

![Các đường tròn Malfatti](/public/epsilon/so-15/figures/fig13-15.svg)

**Ví dụ 7.** Cho tam giác $$ABC$$, đường tròn $$\alpha$$ tiếp xúc với $$AB, AC$$, đường tròn $$\beta$$ tiếp xúc với $$BA, BC$$, đường tròn $$\gamma$$ tiếp xúc với $$CA, CB$$; $$\beta, \gamma$$ tiếp xúc nhau tại $$X$$; $$\gamma, \alpha$$ tiếp xúc nhau tại $$Y$$; $$\alpha, \beta$$ tiếp xúc nhau tại $$Z$$. Chứng minh $$AX, BY, CZ$$ đồng qui. Điểm đồng qui được gọi là điểm Ajima – Malfatti của tam giác $$ABC$$.

![Ví dụ 7: Điểm Ajima–Malfatti](/public/epsilon/so-15/figures/fig13-16.svg)

*Lời giải.* Gọi $$K, L, M$$ lần lượt là tâm vị tự ngoài của các cặp đường tròn $$(\beta, \gamma)$$, $$(\gamma, \alpha)$$ và $$(\alpha, \beta)$$.

Áp dụng định lí Monge – D'Alembert, ta có được các điểm $$K, L, M$$ thẳng hàng; $$K, Z, Y$$ thẳng hàng; $$L, X, Z$$ thẳng hàng và $$M, X, Y$$ thẳng hàng. Mà $$BC, CA, AB$$ lần lượt là các tiếp tuyến chung ngoài của các cặp đường tròn $$(\beta, \gamma)$$, $$(\gamma, \alpha)$$ và $$(\alpha, \beta)$$ nên $$K, L, M$$ lần lượt thuộc các đường thẳng $$BC, CA, AB$$.

Áp dụng định lí Desargues cho tam giác $$ABC$$ và tam giác $$XYZ$$, suy ra $$AX, BY, CZ$$ đồng qui. $$\square$$

## 6. Đường thẳng Soddy

**Định nghĩa 2 (Đường thẳng Soddy).** Tâm 2 đường tròn Soddy này là 2 điểm Soddy, đường thẳng nối 2 điểm Soddy được gọi là đường thẳng Soddy.

![Đường thẳng Soddy đi qua hai điểm Soddy](/public/epsilon/so-15/figures/fig13-17.svg)

**Định lý 2 (Điểm Gergonne).** Cho tam giác $$ABC$$, $$D, E, F$$ lần lượt là các tiếp điểm của đường tròn nội tiếp tam giác $$ABC$$ với $$BC, CA, AB$$. Khi đó các đường thẳng $$AD, BE, CF$$ đồng qui tại điểm Gergonne của tam giác $$ABC$$.

*Chứng minh.* Sử dụng định lí Ceva đảo. $$\square$$

**Định lý 3 (Đường thẳng Gergonne).** Cho tam giác $$ABC$$, $$D, E, F$$ lần lượt là các tiếp điểm của đường tròn nội tiếp tam giác $$ABC$$ với $$BC, CA, AB$$. $$DE$$ cắt $$AB$$ tại $$X$$, $$DF$$ cắt $$AC$$ tại $$Y$$, $$EF$$ cắt $$BC$$ tại $$Z$$. Khi đó $$X, Y, Z$$ thẳng hàng và đường thẳng đó được gọi là đường thẳng Gergonne.

*Chứng minh.* Sử dụng định lí Desargues cho tam giác $$ABC$$ và $$DEF$$. $$\square$$

**Tính chất 6.** Đường thẳng Soddy đi qua tâm nội tiếp, điểm Gergonne, điểm de Longchamps và hai điểm Eppstein của tam giác $$ABC$$.

**Tính chất 7.** Điểm Gergonne và tâm đường tròn nội tiếp của $$\triangle ABC$$ chia điều hòa đoạn nối hai điểm Soddy.

**Tính chất 8.** Đường thẳng Soddy vuông góc với đường thẳng Gergonne của tam giác $$ABC$$ tại điểm Fletcher.

## 7. Các định lý hình học và bài toán liên quan

### 7.1. Đường tròn Soddy kết hợp với định lí Monge – D'Alembert

**Định lý 4 (Monge – D'Alembert).** Cho 3 đường tròn $$C_1, C_2, C_3$$ phân biệt trên mặt phẳng. Khi đó tâm vị tự ngoài của các đường tròn này thẳng hàng. Hai tâm vị tự trong của hai trong ba cặp đường tròn trên và tâm vị tự ngoài của cặp đường tròn còn lại thẳng hàng.

**Bài toán 1.** Cho ba đường tròn $$(A), (B), (C)$$ đôi một tiếp xúc ngoài với nhau và tiếp xúc trong với đường tròn $$\omega$$. Tiếp điểm của $$(B)$$ và $$(C)$$ là $$D$$, tiếp điểm của $$(C)$$ và $$(A)$$ là $$E$$, tiếp điểm của $$(A)$$ và $$(B)$$ là $$F$$, $$(A)$$ và $$\omega$$ tiếp xúc nhau ở $$X$$, $$(B)$$ và $$\omega$$ tiếp xúc nhau ở $$Y$$, $$(C)$$ và $$\omega$$ tiếp xúc nhau ở $$Z$$. Chứng minh các đường thẳng $$XD, YE, ZF$$ đồng qui.

![Bài toán 1: XD, YE, ZF đồng qui](/public/epsilon/so-15/figures/fig13-18.svg)

*Lời giải.* Gọi $$K$$ là tâm vị tự ngoài của $$(B)$$ và $$(C)$$. $$KZ$$ cắt $$(C)$$ ở $$L$$, suy ra $$BY$$ song song với $$CL$$. Dẫn đến:

$$\widehat{KDY} = \frac{1}{2}\widehat{KBY} = \frac{1}{2}\widehat{KCL} = \widehat{KZD}.$$

Áp dụng định lí Monge – D'Alembert, ta có $$K, E, F$$ thẳng hàng và $$K, Y, Z$$ thẳng hàng.

Do đó, $$KD^2 = KY \cdot KZ$$, tương tự, ta cũng có $$KD^2 = KE \cdot KF$$, nên suy ra $$KY \cdot KZ = KE \cdot KF$$ hay $$EFYZ$$ nội tiếp.

Tương tự như trên, ta cũng có $$DFXZ, DEXY$$ đều là các tứ giác nội tiếp. Chú ý rằng $$XD, YE, ZF$$ lần lượt là các trục đẳng phương của các cặp đường tròn $$(DFXZ), (DEXY)$$; $$(EFYZ), (DEXY)$$; $$(EFYZ), (DFXZ)$$. Suy ra chúng đồng qui tại tâm đẳng phương của 3 đường tròn đó. $$\square$$

**Bài toán 2.** Cho ba đường tròn $$(A), (B), (C)$$ đôi một tiếp xúc ngoài với nhau và tiếp xúc trong với đường tròn $$\omega$$. Tiếp điểm của $$(B)$$ và $$(C)$$ là $$D$$, tiếp điểm của $$(C)$$ và $$(A)$$ là $$E$$, tiếp điểm của $$(A)$$ và $$(B)$$ là $$F$$, $$(A)$$ và $$\omega$$ tiếp xúc nhau ở $$X$$, $$(B)$$ và $$\omega$$ tiếp xúc nhau ở $$Y$$, $$(C)$$ và $$\omega$$ tiếp xúc nhau ở $$Z$$. $$EF$$ cắt $$YZ$$ tại $$K$$, $$ED$$ cắt $$XY$$ tại $$L$$, $$DF$$ cắt $$XZ$$ tại $$M$$. Chứng minh $$K, L, M$$ thẳng hàng.

![Bài toán 2: K, L, M thẳng hàng](/public/epsilon/so-15/figures/fig13-19.svg)

*Lời giải.* Gọi $$K'$$ là tâm vị tự ngoài của $$(B)$$ và $$(C)$$. Áp dụng định lí Monge – D'Alembert, ta có $$K', E, F$$ thẳng hàng và $$K', Y, Z$$ thẳng hàng nên $$K$$ trùng với $$K'$$.

Khi đó, $$K$$ là tâm vị tự ngoài của $$(B)$$ và $$(C)$$, $$L$$ là tâm vị tự ngoài của $$(A)$$ và $$(B)$$, $$M$$ là tâm vị tự ngoài của $$(A)$$ và $$(C)$$ nên áp dụng định lí Monge – D'Alembert một lần nữa ta sẽ có được $$K, L, M$$ thẳng hàng. $$\square$$

**Bài toán 3.** Cho ba đường tròn $$(A), (B), (C)$$ đôi một tiếp xúc ngoài với nhau và tiếp xúc trong với đường tròn $$\omega$$. Tiếp điểm của $$(B)$$ và $$(C)$$ là $$D$$, tiếp điểm của $$(C)$$ và $$(A)$$ là $$E$$, tiếp điểm của $$(A)$$ và $$(B)$$ là $$F$$, $$(A)$$ và $$\omega$$ tiếp xúc nhau ở $$X$$, $$(B)$$ và $$\omega$$ tiếp xúc nhau ở $$Y$$, $$(C)$$ và $$\omega$$ tiếp xúc nhau ở $$Z$$.

(a) Chứng minh các đường tròn ngoại tiếp tam giác $$XEZ, XFY, YDZ$$ và $$DEF$$ đôi một tiếp xúc với nhau.

(b) Gọi $$K, L$$ lần lượt là tâm của đường tròn ngoại tiếp tam giác $$XFY, YDZ$$. Chứng minh $$AC, DF, XZ, KL$$ đồng qui.

*Lời giải.*

(a) Xét tam giác $$DEF$$, lấy nghịch đảo đối xứng tâm $$D$$ phương tích $$DE \cdot DF$$ thì các đường tròn $$(B)$$ và $$(C)$$ biến thành các đường thẳng qua $$E, F$$ vuông góc với $$EF$$, đường tròn $$(A)$$ biến thành đường tròn đường kính $$EF$$, đường tròn ngoại tiếp tam giác $$DEF$$ biến thành $$EF$$, đường tròn ngoại tiếp $$DZY$$ biến thành $$YZ$$.

Sau khi đổi mô hình bài toán, suy ra các đường tròn ngoại tiếp tam giác $$XEZ, XFY, YDZ$$ và $$DEF$$ đôi một tiếp xúc với nhau.

(b) Tương tự Bài 2 với $$S$$ là tâm vị tự ngoài của đường tròn $$(A)$$ và $$(C)$$ thì $$S, A, C$$ thẳng hàng, $$S, X, Z$$ thẳng hàng và $$S, F, D$$ thẳng hàng.

Dễ thấy tâm đường tròn ngoại tiếp tam giác $$DFY$$ cũng là tâm đường tròn nội tiếp của tam giác $$IKL$$ với $$I$$ là tâm đường tròn nội tiếp tam giác $$ABC$$. Gọi $$S'$$ là tâm vị tự ngoài của đường tròn $$(K)$$ và $$(L)$$ thì $$S', K, L$$ thẳng hàng, $$S', X, Z$$ thẳng hàng và $$S', F, D$$ thẳng hàng nên suy ra $$S$$ và $$S'$$ trùng nhau.

Vậy các đường thẳng $$AC, KL, DF, XZ$$ đồng qui. $$\square$$

### 7.2. Đường tròn Soddy kết hợp với định lí Casey

**Định lý 5 (Casey).** Cho 4 đường tròn $$(O_1), (O_2), (O_3), (O_4)$$. Gọi $$t_{ik}$$ là độ dài tiếp tuyến chung của $$(O_i)$$ và $$(O_k)$$. Khi đó 4 đường tròn $$(O_1), (O_2), (O_3), (O_4)$$ cùng tiếp xúc với đường tròn $$(O)$$ khi và chỉ khi:

$$t_{12} \cdot t_{34} \pm t_{14} \cdot t_{23} \pm t_{13} \cdot t_{24} = 0.$$

$$t_{ik}$$ là độ dài tiếp tuyến chung ngoài của $$(O_i)$$ và $$(O_k)$$ khi và chỉ khi $$(O_i)$$ và $$(O_k)$$ cùng tiếp xúc trong hay cùng tiếp xúc ngoài với $$(O)$$.

$$t_{ik}$$ là độ dài tiếp tuyến chung trong của $$(O_i)$$ và $$(O_k)$$ khi và chỉ khi $$(O_i)$$ và $$(O_k)$$ có một đường tròn tiếp xúc trong và một đường tròn tiếp xúc ngoài với $$(O)$$. Dấu của $$t_{ik} \cdot t_{mn}$$ là dấu "$$+$$" khi và chỉ khi đoạn thẳng $$t_{ik}$$ không cắt đoạn thẳng $$t_{mn}$$ và là dấu "$$-$$" khi ngược lại.

**Bài toán 4.** Cho ba đường tròn $$(A), (B), (C)$$ có bán kính bằng nhau, đôi một tiếp xúc ngoài và tiếp xúc trong với đường tròn $$\omega$$. Cho điểm $$U$$ di động trên đường tròn $$\omega$$, kí hiệu $$P(I)$$ là độ dài của tiếp tuyến từ $$U$$ tới đường tròn $$(I)$$. Chứng minh tồn tại 1 trong 3 giá trị $$P(A), P(B), P(C)$$ có giá trị bằng tổng 2 giá trị còn lại.

*Chứng minh.* Gọi $$X$$ là tiếp điểm của $$(A)$$ với $$\omega$$, các điểm $$Y, Z$$ được xác định tương tự. Không mất tính tổng quát, giả sử $$U$$ thuộc cung $$YZ$$ không chứa $$X$$. Gọi bán kính của 3 đường tròn là $$r$$. Áp dụng định lí Casey cho đường tròn điểm $$U$$ và ba đường tròn $$(A), (B), (C)$$ và Tính chất 5, ta có:

$$P(A) \cdot 2\sqrt{r \cdot r} = P(B) \cdot 2\sqrt{r \cdot r} + P(C) \cdot 2\sqrt{r \cdot r}.$$

Suy ra $$P(A) = P(B) + P(C)$$. $$\square$$

**Bài toán 5.** Cho tam giác $$ABC$$ cân tại $$C$$, hình vuông $$MNPQ$$ nội tiếp tam giác $$ABC$$ sao cho cạnh $$MN$$ nằm trên cạnh $$BC$$. Gọi $$\omega_A$$ là đường tròn ngoại tiếp tam giác $$APQ$$, $$\omega_B$$ là đường tròn đối xứng với $$\omega_A$$ qua trung trực $$AB$$, $$\omega_C$$ là đường tròn đi qua $$C$$ tiếp xúc ngoài với $$\omega_A$$ và $$\omega_B$$. $$X$$ là điểm chính giữa cung $$AB$$ không chứa $$C$$, kí hiệu $$P(I)$$ là độ dài của tiếp tuyến từ $$X$$ tới đường tròn $$\omega_I$$ và $$r_i$$ là bán kính của đường tròn $$\omega_i$$. Chứng minh $$P(C)\sqrt{r_A} = 2 P(A)\sqrt{r_C}$$.

*Lời giải.* Dễ thấy $$\omega_A$$ và $$\omega_B$$ và đường tròn qua $$C$$ tiếp xúc ngoài với $$\omega_A$$ và $$\omega_B$$ là các đường tròn Lucas của tam giác $$ABC$$ nên các đường tròn này tiếp xúc với đường tròn ngoại tiếp tam giác $$ABC$$. Áp dụng định lí Casey cho đường tròn điểm $$X$$ với $$\omega_A$$ và $$\omega_B$$ và đường tròn qua $$C$$ tiếp xúc ngoài với $$\omega_A$$ và $$\omega_B$$:

$$P(C) \cdot 2\sqrt{r_A \cdot r_B} = P(A) \cdot 2\sqrt{r_B \cdot r_C} + P(B) \cdot 2\sqrt{r_C \cdot r_A}.$$

Mà $$r_B = r_A$$ và $$P(A) = P(B)$$ nên ta suy ra $$P(C)\sqrt{r_A} = 2 P(A)\sqrt{r_C}$$. $$\square$$

### 7.3. Đường tròn Soddy kết hợp với định lí Ceva sin

**Định lý 6 (Ceva dạng sin).** Cho tam giác $$ABC$$ và các điểm $$D, E, F$$ lần lượt trên $$BC, CA, AB$$. Khi đó $$AD, BE, CF$$ đồng qui khi và chỉ khi

$$\frac{\sin \widehat{BAD}}{\sin \widehat{CAD}} \cdot \frac{\sin \widehat{ACF}}{\sin \widehat{BCF}} \cdot \frac{\sin \widehat{CBE}}{\sin \widehat{ABE}} = 1.$$

**Bài toán 6 (Stanislav Takhaev – Sharygin Correspondence Round 2018).** Cho ba đường tròn $$\alpha, \beta, \gamma$$ đôi một tiếp xúc ngoài nhau và cùng tiếp xúc ngoài với đường tròn $$\Omega$$ lần lượt tại $$A_1, B_1, C_1$$. Tiếp tuyến chung của $$\alpha, \beta$$ cắt cung $$A_1 B_1$$ không chứa $$C_1$$ tại $$C_2$$, các điểm $$A_2, B_2$$ được xác định tương tự. Chứng minh $$A_1 A_2, B_1 B_2, C_1 C_2$$ đồng qui.

![Bài toán 6 (Sharygin 2018): A1A2, B1B2, C1C2 đồng qui](/public/epsilon/so-15/figures/fig13-20.svg)

*Lời giải.* Tiếp tuyến tại $$C_1$$ của $$\Omega$$ cắt tiếp tuyến tại $$B_1$$ của $$\Omega$$, tiếp tuyến tại $$A_1$$ của $$\Omega$$ lần lượt tại $$A$$ và $$B$$, tiếp tuyến tại $$B_1$$ của $$\Omega$$ cắt tiếp tuyến tại $$A_1$$ của $$\Omega$$ tại $$C$$. Có $$AA_2, BB_2, CC_2$$ lần lượt là các trục đẳng phương của $$\beta$$ và $$\gamma$$, $$\gamma$$ và $$\alpha$$, $$\alpha$$ và $$\beta$$ nên $$AA_2, BB_2, CC_2$$ đồng qui tại tâm đẳng phương của các đường tròn $$\alpha, \beta, \gamma$$.

Áp dụng định lí Ceva dạng sin cho tam giác $$CA_1 B_1$$ có $$CC_2, A_1 C_2, B_1 C_2$$ đồng qui:

$$\frac{\sin \widehat{C_2 CA_1}}{\sin \widehat{C_2 CB_1}} \cdot \frac{\sin \widehat{C_2 A_1 B_1}}{\sin \widehat{C_2 A_1 C}} \cdot \frac{\sin \widehat{C_2 B_1 C}}{\sin \widehat{C_2 B_1 A_1}} = 1.$$

Mà ta cũng có

$$\begin{cases} \sin \widehat{C_2 A_1 B_1} = \sin \widehat{C_2 C_1 B_1} = \sin \widehat{C_2 B_1 C} \\ \sin \widehat{C_2 A_1 C} = \sin \widehat{C_2 C_1 A_1} = \sin \widehat{C_2 B_1 A_1} \end{cases}.$$

Suy ra

$$\frac{\sin \widehat{C_2 CA_1}}{\sin \widehat{C_2 CB_1}} \cdot \left(\frac{\sin \widehat{C_2 C_1 B_1}}{\sin \widehat{C_2 C_1 A_1}}\right)^2 = 1 \quad \text{hay} \quad \left(\frac{\sin \widehat{C_2 C_1 B_1}}{\sin \widehat{C_2 C_1 A_1}}\right)^2 = \frac{\sin \widehat{C_2 CB_1}}{\sin \widehat{C_2 CA_1}}.$$

Tương tự, ta cũng có

$$\left(\frac{\sin \widehat{B_2 B_1 A_1}}{\sin \widehat{B_2 B_1 C_1}}\right)^2 = \frac{\sin \widehat{B_2 BA_1}}{\sin \widehat{B_2 BC_1}} \quad \text{và} \quad \left(\frac{\sin \widehat{A_2 A_1 C_1}}{\sin \widehat{A_2 A_1 B_1}}\right)^2 = \frac{\sin \widehat{A_2 AC_1}}{\sin \widehat{A_2 AB_1}}.$$

Áp dụng định lí Ceva dạng sin cho tam giác $$ABC$$ có $$AA_2, BB_2, CC_2$$ đồng qui:

$$\frac{\sin \widehat{C_2 CB_1}}{\sin \widehat{C_2 CA_1}} \cdot \frac{\sin \widehat{B_2 BA_1}}{\sin \widehat{B_2 BC_1}} \cdot \frac{\sin \widehat{A_2 AC_1}}{\sin \widehat{A_2 AB_1}} = 1.$$

Suy ra

$$\frac{\sin \widehat{C_2 C_1 B_1}}{\sin \widehat{C_2 C_1 A_1}} \cdot \frac{\sin \widehat{B_2 B_1 A_1}}{\sin \widehat{B_2 B_1 C_1}} \cdot \frac{\sin \widehat{A_2 A_1 C_1}}{\sin \widehat{A_2 A_1 B_1}} = 1,$$

áp dụng định lí Ceva dạng sin lần nữa, ta có $$A_1 A_2, B_1 B_2, C_1 C_2$$ đồng qui. $$\square$$

## 8. Bài tập tự luyện

**Bài toán 7.** Cho tam giác $$ABC$$, đường tròn $$\alpha$$ tiếp xúc với $$AB, AC$$, đường tròn $$\beta$$ tiếp xúc với $$BA, BC$$, đường tròn $$\gamma$$ tiếp xúc với $$CA, CB$$ và ba đường tròn $$\alpha, \beta, \gamma$$ đôi một tiếp xúc với nhau. Dựng đường tròn $$\Omega$$ tiếp xúc ngoài với ba đường tròn $$\alpha, \beta, \gamma$$ lần lượt tại các điểm $$X, Y, Z$$. Chứng minh các đường thẳng $$AX, BY, CZ$$ đồng qui.

**Bài toán 8.** Cho đường tròn $$\alpha$$ và $$\beta$$ ngoài nhau, một đường tròn $$\omega$$ tiếp xúc ngoài với $$\alpha$$ tại $$A$$, với $$\beta$$ tại $$B$$, một đường tròn $$\omega'$$ tiếp xúc ngoài với $$\alpha$$ tại $$C$$, với $$\beta$$ tại $$D$$. Các tiếp tuyến chung trong tại $$A, B, C, D$$ của các cặp đường tròn cắt nhau tạo thành một tứ giác. Chứng minh tứ giác đó ngoại tiếp đường tròn.

**Bài toán 9.** Cho ba đường tròn $$\alpha, \beta, \gamma$$ đôi một tiếp xúc ngoài nhau và cùng tiếp xúc ngoài với đường tròn $$\Omega$$, đường tròn $$\omega_1$$ tiếp xúc ngoài với $$\alpha, \beta$$ tại $$A, B$$ và tiếp xúc trong với $$\Omega$$, đường tròn $$\omega_2$$ tiếp xúc ngoài với $$\beta, \gamma$$ tại $$C, D$$ và tiếp xúc trong với $$\Omega$$, đường tròn $$\omega_3$$ tiếp xúc ngoài với $$\alpha, \gamma$$ tại $$E, F$$ và tiếp xúc trong với $$\Omega$$. Các tiếp tuyến chung trong tại $$A, B, C, D, E, F$$ cắt nhau tạo thành một lục giác. Chứng minh lục giác đó ngoại tiếp đường tròn.

**Bài toán 10.** Cho ba đường tròn $$\alpha, \beta, \gamma$$ đôi một tiếp xúc ngoài nhau và cùng tiếp xúc ngoài với đường tròn $$\Omega$$, đường tròn $$\omega_1$$ tiếp xúc ngoài với $$\alpha, \beta$$ và tiếp xúc trong với $$\Omega$$ tại $$X$$, đường tròn $$\omega_2$$ tiếp xúc ngoài với $$\beta, \gamma$$ và tiếp xúc trong với $$\Omega$$ tại $$Y$$, đường tròn $$\omega_3$$ tiếp xúc ngoài với $$\alpha, \gamma$$ và tiếp xúc trong với $$\Omega$$ tại $$Z$$. Gọi $$A, B, C$$ lần lượt là tâm của các đường tròn $$\alpha, \beta, \gamma$$. Chứng minh các đường thẳng $$AX, BY, CZ$$ đồng qui.

**Bài toán 11.** Cho ba đường tròn $$\alpha, \beta, \gamma$$ đôi một tiếp xúc ngoài nhau và cùng tiếp xúc ngoài với đường tròn $$\Omega$$ tại các điểm $$A, B, C$$ tương ứng, đường tròn $$\omega_1$$ tiếp xúc ngoài với $$\alpha, \beta$$ và tiếp xúc trong với $$\Omega$$, đường tròn $$\omega_2$$ tiếp xúc ngoài với $$\beta, \gamma$$ và tiếp xúc trong với $$\Omega$$, đường tròn $$\omega_3$$ tiếp xúc ngoài với $$\alpha, \gamma$$ và tiếp xúc trong với $$\Omega$$. Gọi $$X, Y, Z$$ lần lượt là tâm của các đường tròn $$\omega_1, \omega_2$$ và $$\omega_3$$. Chứng minh các đường thẳng $$AX, BY, CZ$$ đồng qui.

**Bài toán 12.** Cho ba đường tròn $$\alpha, \beta, \gamma$$ đôi một tiếp xúc ngoài nhau và cùng tiếp xúc ngoài với đường tròn $$\Omega$$, đường tròn $$\omega_1$$ tiếp xúc ngoài với $$\alpha, \beta$$ và tiếp xúc trong với $$\Omega$$, đường tròn $$\omega_2$$ tiếp xúc ngoài với $$\beta, \gamma$$ và tiếp xúc trong với $$\Omega$$, đường tròn $$\omega_3$$ tiếp xúc ngoài với $$\alpha, \gamma$$ và tiếp xúc trong với $$\Omega$$. Gọi $$A, B, C, X, Y, Z$$ lần lượt là tâm của các đường tròn $$\alpha, \beta, \gamma, \omega_1, \omega_2, \omega_3$$. Chứng minh các đường thẳng $$AX, BY, CZ$$ đồng qui.

**Bài toán 13 (Định lí 7 đường tròn, Evelyn – Money-Coutts – Tyrrell, 1974).** Cho sáu đường tròn $$C_1, C_2, C_3, C_4, C_5, C_6$$ cùng tiếp xúc trong với đường tròn $$\Omega$$ tại các điểm $$A, B, C, D, E, F$$ và thỏa các đường tròn $$C_j$$ tiếp xúc ngoài với hai đường tròn cạnh nó ($$C_1$$ cạnh $$C_6$$). Chứng minh các đường thẳng $$AD, BE, CF$$ đồng qui.

## Tài liệu

[1] Định lý Monge – D'Alembert và ứng dụng, Nguyễn Văn Linh. `https://nguyenvanlinh.files.wordpress.com/2013/04/monge-dalemberts-theorem.pdf`.

[2] The Soddy Circles, Nikolaos Dergiades. `http://forumgeom.fau.edu/FG2007volume7/FG200726.pdf`.

[3] Soddy point, Math en folie. `http://mathafou.free.fr/themes_en/ksoddyp.html`.

[4] Heron's Formula, Descartes Circles, and Pythagorean Triangles, Frank Bernhart and H. Lee Price. `https://arxiv.org/pdf/math/0701624.pdf`.

[5] Geometry in figures, Arseniy Akopyan. `https://www.mccme.ru/~akopyan/papers/EnGeoFigures.pdf`.

[6] Apollonius Problem, Deko Dekov. `http://www.ddekov.eu/j/2006/JCGEG200602.pdf`.

[7] AoPS Forum. `https://artofproblemsolving.com/`.
