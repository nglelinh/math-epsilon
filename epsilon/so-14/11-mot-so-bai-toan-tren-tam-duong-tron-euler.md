---
layout: epsilon_article
issue_slug: "so-14"
slug: "11-mot-so-bai-toan-tren-tam-duong-tron-euler"
section: "Hình học"
title: "Một số bài toán trên tâm đường tròn Euler"
author: "Trần Quang Hùng"
pages: "98–108"
year: 2018
lang: vi
permalink: /epsilon/so-14/mot-so-bai-toan-tren-tam-duong-tron-euler/
---

## Giới thiệu

Bài viết tổng hợp một số bài toán hình học liên quan đến tâm đường tròn Euler (đường tròn 9 điểm) do tác giả đề xuất và giảng dạy trong quá trình bồi dưỡng các đội tuyển học sinh giỏi toán trong những năm 2013–2014.

## 1. Một số bài toán ví dụ

Đường tròn Euler (đường tròn 9 điểm) của một tam giác đi qua trung điểm ba cạnh, chân ba đường cao và trung điểm ba đoạn thẳng nối trực tâm với ba đỉnh. Dưới đây là một số bài toán khai thác từ chủ đề này.

**Bài toán 1 (VMO 2013).** Cho tam giác $$ABC$$, đường tròn nội tiếp $$(I)$$ tiếp xúc $$CA, AB$$ lần lượt tại $$E, F$$. Gọi $$G, H$$ lần lượt là đối xứng của $$E, F$$ qua $$I$$. Đường thẳng $$GH$$ giao $$IB, IC$$ lần lượt tại $$P, Q$$. Giả sử $$B, C$$ cố định, $$A$$ thay đổi sao cho tỷ số $$\frac{AB}{AC} = k$$ không đổi. Chứng minh rằng trung trực $$PQ$$ luôn đi qua một điểm cố định.

**Lời giải.** Gọi $$IB, IC$$ lần lượt cắt $$EF$$ tại $$K, L$$. Tam giác $$AEF$$ cân tại $$A$$ nên:

$$\angle KEC = \angle AEF = \frac{180^\circ - \angle A}{2} = 180^\circ - \left(90^\circ - \frac{\angle A}{2}\right) = 180^\circ - \angle BIC = \angle KIC.$$

Suy ra tứ giác $$KEIC$$ nội tiếp, dẫn đến $$\angle IKC = \angle IEC = 90^\circ$$. Tương tự, $$\angle ILB = 90^\circ$$. Nếu gọi $$M$$ là trung điểm $$BC$$ và $$J$$ là trung điểm $$KL$$ thì tam giác $$KLM$$ cân tại $$M$$ nên $$MJ \perp EF$$ (1).

![Hình minh họa Bài toán 1](/public/epsilon/so-14/figures/fig11-1.svg)

Vì $$G, H$$ đối xứng với $$E, F$$ qua $$I$$ nên đường thẳng $$GH$$ đối xứng với $$EF$$ qua $$I$$. Do đó $$I$$ là trung điểm của $$PK$$ và $$QL$$, kéo theo hai đoạn $$KL$$ và $$PQ$$ đối xứng nhau qua $$I$$. Nếu gọi $$R$$ là trung điểm $$PQ$$ thì $$I$$ là trung điểm $$RJ$$.

Gọi trung trực $$PQ$$ cắt $$BC$$ tại $$N$$, ta có $$RN \perp PQ$$ và $$PQ \parallel EF$$ (2). Từ (1) và (2) suy ra $$RN \parallel JM$$. Gọi $$IA$$ cắt $$BC$$ tại $$D$$, dễ thấy $$ID \equiv IA \perp EF$$ nên $$ID \parallel RN \parallel JM$$. Trong hình thang $$RJMN$$ có $$I$$ là trung điểm $$RJ$$ nên $$ID$$ là đường trung bình, suy ra $$D$$ là trung điểm $$MN$$.

Theo tính chất đường phân giác, $$\frac{DB}{DC} = \frac{AB}{AC} = k$$ không đổi nên $$D$$ cố định. Vì $$M$$ là trung điểm $$BC$$ cố định nên $$N$$ đối xứng với $$M$$ qua $$D$$ cũng cố định. Vậy trung trực $$PQ$$ luôn đi qua $$N$$ cố định.

*Nhận xét.* Hai điểm phụ $$K, L$$ cùng với $$N$$ thực chất là chân các đường cao từ $$C, B, I$$ của tam giác $$IBC$$. Đường tròn $$(NKL)$$ là đường tròn Euler của tam giác $$IBC$$ nên đi qua $$M$$; tâm đường tròn Euler của $$IBC$$ nằm trên trung trực $$KL$$ chính là đường thẳng $$JM$$. Do đó đường thẳng qua tâm đường tròn Euler của $$IBC$$ song song với $$IA$$ chính là trung trực $$KL$$ và đi qua trung điểm $$BC$$. Từ đây ta thu được bài toán mở rộng sau:

**Bài toán 2.** Cho tam giác $$ABC$$ tâm nội tiếp $$I$$. Gọi $$N_a, N_b, N_c$$ lần lượt là tâm đường tròn Euler của các tam giác $$IBC, ICA, IAB$$. Chứng minh rằng các đường thẳng qua $$N_a, N_b, N_c$$ lần lượt song song với $$IA, IB, IC$$ đồng quy.

Bài toán trên không chỉ đúng với tâm nội tiếp $$I$$ mà còn đúng với mọi điểm $$P$$ bất kỳ trong mặt phẳng.

**Bài toán 3.** Cho tam giác $$ABC$$ và $$P$$ là một điểm bất kỳ. Gọi $$N_a, N_b, N_c$$ lần lượt là tâm đường tròn Euler của các tam giác $$PBC, PCA, PAB$$. Chứng minh rằng các đường thẳng qua $$N_a, N_b, N_c$$ lần lượt song song với $$PA, PB, PC$$ đồng quy.

![Hình minh họa Bài toán 3](/public/epsilon/so-14/figures/fig11-2.svg)

**Lời giải.** Gọi $$O_a, O_b, O_c$$ lần lượt là tâm đường tròn ngoại tiếp các tam giác $$PBC, PCA, PAB$$. Đường thẳng qua $$O_a$$ song song với $$PA$$ chính là đường cao từ $$O_a$$ của tam giác $$O_a O_b O_c$$, nên các đường thẳng qua $$O_a, O_b, O_c$$ lần lượt song song với $$PA, PB, PC$$ đồng quy tại trực tâm $$K$$ của tam giác $$O_a O_b O_c$$.

Gọi $$G_a, G_b, G_c, G$$ lần lượt là trọng tâm các tam giác $$PBC, PCA, PAB, ABC$$. Dễ thấy $$PG_a$$ và $$AG$$ cùng đi qua trung điểm $$M_a$$ của $$BC$$, từ đó $$G_a G \parallel PA$$, tức các đường thẳng qua $$G_a, G_b, G_c$$ song song với $$PA, PB, PC$$ đồng quy tại trọng tâm $$G$$ của tam giác $$ABC$$.

Vì $$N_a$$ là tâm đường tròn Euler của tam giác $$PBC$$ nên $$2\overrightarrow{G_a N_a} + \overrightarrow{G_a O_a} = \vec{0}$$. Sử dụng phép chiếu song song theo phương $$PA$$ xuống đường thẳng $$KG$$, gọi $$N$$ là hình chiếu song song của $$N_a$$ xuống $$KG$$, ta suy ra $$2\overrightarrow{GN} + \overrightarrow{GK} = \vec{0}$$. Nói cách khác, đường thẳng qua $$N_a$$ song song với $$PA$$ đi qua điểm $$N$$ xác định. Tương tự cho $$N_b, N_c$$, suy ra ba đường thẳng đồng quy tại $$N$$.

*Nhận xét.* Tương tự cách chứng minh trên, bài toán cũng đúng khi thay tâm đường tròn Euler bằng trực tâm hoặc một điểm chia đoạn nối trực tâm và trọng tâm theo tỷ số cố định.

**Bài toán 4.** Cho tam giác $$ABC$$ và $$P$$ là một điểm bất kỳ. Gọi $$H_a, H_b, H_c$$ lần lượt là trực tâm của các tam giác $$PBC, PCA, PAB$$. Chứng minh rằng các đường thẳng qua $$H_a, H_b, H_c$$ lần lượt song song với $$PA, PB, PC$$ đồng quy.

**Bài toán 5.** Cho tam giác $$ABC$$ và $$P$$ là một điểm bất kỳ. Gọi $$H_a, H_b, H_c$$ và $$G_a, G_b, G_c$$ lần lượt là trực tâm và trọng tâm của các tam giác $$PBC, PCA, PAB$$. Gọi $$L_a, L_b, L_c$$ lần lượt chia các đoạn $$H_a G_a, H_b G_b, H_c G_c$$ theo cùng một tỷ số. Chứng minh rằng các đường thẳng qua $$L_a, L_b, L_c$$ lần lượt song song với $$PA, PB, PC$$ đồng quy.

**Bài toán 6.** Cho tam giác $$ABC$$ và $$DEF$$ nội tiếp đường tròn $$(O)$$. Gọi $$N_a, N_b, N_c$$ là tâm đường tròn Euler của các tam giác $$DBC, ECA, FAB$$. Chứng minh rằng các đường thẳng qua $$N_a, N_b, N_c$$ lần lượt song song với $$AD, BE, CF$$ đồng quy.

Nếu thay điều kiện song song bằng vuông góc, kết quả vẫn đúng:

**Bài toán 7 (Kiểm tra đội tuyển THPT chuyên KHTN, 2014).** Cho tam giác $$ABC$$ và $$P$$ là một điểm bất kỳ. Gọi $$N_a, N_b, N_c$$ lần lượt là tâm đường tròn Euler của các tam giác $$PBC, PCA, PAB$$. Chứng minh rằng các đường thẳng qua $$N_a, N_b, N_c$$ lần lượt vuông góc với $$PA, PB, PC$$ đồng quy.

![Hình minh họa Bài toán 7](/public/epsilon/so-14/figures/fig11-3.svg)

**Lời giải (theo ý tưởng của Tạ Hà Nguyên).** Ký hiệu $$(XYZ)$$ là đường tròn ngoại tiếp tam giác $$XYZ$$ và sử dụng góc định hướng giữa hai đường thẳng. Gọi $$D, E, F, X, Y, Z$$ lần lượt là trung điểm của $$BC, CA, AB, PA, PB, PC$$. Khi đó các đường tròn $$(DYZ), (EZX), (FXY), (DEF)$$ lần lượt là đường tròn Euler của các tam giác $$PBC, PCA, PAB, ABC$$. Gọi giao điểm thứ hai của $$(DYZ)$$ và $$(DEF)$$ là $$S$$ (khác $$D$$). Biến đổi góc định hướng:

$$(SF, SY) = (SF, SD) + (SD, SY) = (EF, ED) + (ZD, ZY) = (BD, BF) + (BY, BD) = (BY, BF) = (XF, XY)$$

(do $$EF \parallel BD, ED \parallel AC, YZ \parallel BD, ZD \parallel BY, XY \parallel BF, XF \parallel BY$$). Suy ra $$S \in (FXY)$$. Tương tự $$S \in (EZX)$$.

Theo Bài toán 3, các đường thẳng qua $$N_a, N_b, N_c$$ lần lượt song song với $$PA, PB, PC$$ đồng quy tại $$Q$$. Ta chỉ cần chứng minh $$Q \in (N_a N_b N_c)$$, khi đó các đường thẳng qua $$N_a, N_b, N_c$$ lần lượt vuông góc với $$PA, PB, PC$$ sẽ đồng quy tại điểm đối tâm của $$Q$$ trên $$(N_a N_b N_c)$$. Thật vậy:

$$(QN_b, QN_c) = (PB, PC) = (DZ, DY) = (SZ, SY) = (N_a N_b, N_a N_c)$$

(do $$(N_a)$$ và $$(N_b)$$ có dây chung là $$SZ$$ nên $$N_a N_b \perp SZ$$, tương tự $$N_a N_c \perp SY$$). Suy ra $$Q \in (N_a N_b N_c)$$, ta có điều phải chứng minh.

**Bài toán 8.** Cho lục giác $$ABCDEF$$ nội tiếp đường tròn $$(O)$$. Gọi $$K, L, N$$ lần lượt là tâm đường tròn Euler của các tam giác $$DEC, BCA, FAE$$. Gọi $$X, Y, Z$$ lần lượt là hình chiếu của $$K, L, N$$ theo thứ tự lên $$AD, BE, CF$$. Chứng minh rằng trung trực của $$AX, EY, CZ$$ đồng quy.

Trước hết ta chứng minh bổ đề sau:

**Bổ đề.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$, $$P$$ là một điểm trên $$(O)$$, và $$K$$ là tâm đường tròn Euler của tam giác $$PBC$$.
a) Chứng minh rằng đường thẳng qua $$K$$ vuông góc với $$PA$$ luôn đi qua điểm cố định khi $$P$$ di chuyển.
b) Gọi $$H$$ là hình chiếu của $$K$$ lên $$PA$$. Chứng minh rằng trung trực của $$AH$$ luôn đi qua điểm cố định khi $$P$$ di chuyển.

![Hình minh họa Bổ đề Bài toán 8](/public/epsilon/so-14/figures/fig11-4.svg)

**Chứng minh.**
a) Gọi $$N$$ là tâm đường tròn Euler của tam giác $$ABC$$, $$L$$ là trung điểm $$ON$$, $$I$$ là điểm đối xứng của $$A$$ qua $$L$$, và $$M$$ là trung điểm $$PA$$. Ta có hệ thức quen thuộc $$\overrightarrow{KN} = \frac{1}{2}\overrightarrow{PA} = \overrightarrow{MA}$$, suy ra $$\overrightarrow{AN} = \overrightarrow{MK}$$. Vì $$I$$ đối xứng $$A$$ qua $$L$$ nên $$\overrightarrow{AN} = \overrightarrow{OI}$$, kéo theo $$\overrightarrow{OM} = \overrightarrow{KI}$$. Do đó $$KI \parallel OM \perp PA$$. Vậy đường thẳng qua $$K$$ vuông góc $$PA$$ luôn đi qua $$I$$ cố định.
b) Trung trực của $$AH$$ đi qua trung điểm $$L$$ của $$AI$$, cũng chính là trung điểm $$ON$$ cố định.

![Hình minh họa Bài toán 8](/public/epsilon/so-14/figures/fig11-5.svg)

**Lời giải Bài toán 8.** Áp dụng trực tiếp bổ đề trên cho các bộ điểm tương ứng, trung trực của các đoạn $$AX, EY, CZ$$ cùng đi qua trung điểm $$OT$$, với $$T$$ là tâm đường tròn Euler của tam giác $$AEC$$.

**Bài toán 9.** Cho tam giác $$ABC$$ có các đường cao $$BE, CF$$ và đường tròn Euler là $$(O_9)$$. Hai điểm $$D, G$$ thuộc $$BC$$ sao cho $$(BC, DG) = -1$$. Các đường thẳng $$ED, FD$$ lần lượt cắt $$(O_9)$$ tại $$M, N$$ khác $$E, F$$; các đường thẳng $$GE, GF$$ lần lượt cắt $$(O_9)$$ tại $$P, Q$$ khác $$E, F$$. Gọi $$R$$ là giao điểm của $$PM$$ và $$NQ$$; $$S$$ là đối xứng của $$G$$ qua trung điểm $$PQ$$; $$T$$ là đối xứng của $$D$$ qua trung điểm $$MN$$. Chứng minh rằng $$R, S, T$$ thẳng hàng.

![Hình minh họa Bài toán 9](/public/epsilon/so-14/figures/fig11-6.svg)

**Lời giải.** Gọi $$I$$ là trung điểm $$BC$$. Theo hệ thức Newton, $$IE^2 = IF^2 = IB^2 = IC^2 = \overline{ID} \cdot \overline{IG}$$. Từ đó suy ra $$\angle IFD = \angle IGF$$ và $$\angle IED = \angle IGE$$. Gọi $$PS$$ cắt $$(O_9)$$ tại $$X$$. Ta có:

$$\angle EPX = \angle EGF = \angle IGE - \angle IGF = \angle IED - \angle IFD = \angle IED - \angle IEN = \angle MEN.$$

Suy ra $$EM \parallel NX$$, kéo theo $$NT$$ đi qua $$X$$. Tương tự, gọi $$SQ$$ cắt $$(O_9)$$ tại $$Y$$ thì $$MT$$ đi qua $$Y$$. Áp dụng định lý Pascal cho bộ lục giác $$\begin{pmatrix} P & N & Y \\ Q & M & X \end{pmatrix}$$ nội tiếp $$(O_9)$$, ta thu được $$R, S, T$$ thẳng hàng.

Tiếp theo là ba bài toán liên quan đến tâm đường tròn Euler và tâm đường tròn nội tiếp (lời giải do Nguyễn Ngọc Chi Lan hoàn thiện).

**Bài toán 10.** Cho tam giác $$ABC$$ có tâm đường tròn nội tiếp $$I$$. Gọi $$D, E, F$$ là hình chiếu của $$A$$ lên $$BC, IC, IB$$, và $$K$$ là tâm ngoại tiếp tam giác $$DEF$$. Chứng minh rằng $$KI$$ đi qua tâm đường tròn Euler của tam giác $$IBC$$.

![Hình minh họa Bài toán 10](/public/epsilon/so-14/figures/fig11-7.svg)

**Lời giải.** Gọi $$M, N$$ lần lượt là giao điểm của $$AE, AF$$ với $$BC$$. Dễ dàng chứng minh $$E, F$$ lần lượt là trung điểm $$AM, AN$$. Suy ra $$K$$ là tâm ngoại tiếp tam giác $$DEF$$ cũng là tâm đường tròn Euler của tam giác $$AMN$$. Đồng thời $$I$$ là tâm ngoại tiếp tam giác $$AMN$$.

Gọi $$IX, BY, CZ$$ là các đường cao của tam giác $$IBC$$ và $$H$$ là trực tâm của tam giác $$IBC$$. Dễ thấy $$AM \parallel HB$$ và $$AN \parallel HC$$. Gọi $$P$$ là giao điểm của $$AH$$ và $$BC$$. Phép vị tự tâm $$P$$ biến tam giác $$AMN$$ thành tam giác $$HBC$$. Vì $$IK$$ là đường thẳng Euler của tam giác $$AMN$$ và nếu gọi $$J$$ là tâm đường tròn Euler của tam giác $$HBC$$ thì $$IJ$$ là đường thẳng Euler của tam giác $$HBC$$ (phép vị tự tâm $$P$$ biến $$K$$ thành $$J$$? Thực chất $$IJ$$ và $$IK$$... Cụ thể, phép vị tự biến đường thẳng Euler $$IK$$ thành đường thẳng Euler tương ứng, nên $$I, J, K$$ thẳng hàng). Lại có $$J$$ là tâm ngoại tiếp $$(XYZ)$$, nên $$J$$ cũng là tâm đường tròn Euler của tam giác $$IBC$$. Vậy $$KI$$ đi qua $$J$$.

**Bài toán 11.** Cho tam giác $$ABC$$ có tâm đường tròn nội tiếp $$I$$. Gọi $$D, E, F$$ là hình chiếu của $$A$$ lên $$BC, IC, IB$$. Đường thẳng $$AI$$ cắt đường tròn ngoại tiếp $$(O)$$ của tam giác $$ABC$$ tại $$G$$ khác $$A$$. Chứng minh rằng đường thẳng Euler của tam giác $$DEF$$ đi qua trung điểm $$AG$$.

![Hình minh họa Bài toán 11](/public/epsilon/so-14/figures/fig11-8.svg)

**Lời giải.** Gọi $$M, N$$ lần lượt là giao điểm của $$AE, AF$$ với $$BC$$. Gọi $$H, K$$ lần lượt là trực tâm và tâm ngoại tiếp tam giác $$DEF$$. Đường thẳng $$AH$$ cắt $$(AMN)$$ tại $$L$$; $$J$$ là đối xứng của $$A$$ qua $$K$$ và $$P$$ là hình chiếu của $$I$$ lên $$BC$$. Theo các kết quả quen thuộc, $$L$$ đối xứng với $$A$$ qua $$H$$, $$I$$ là tâm ngoại tiếp $$(AMN)$$ và $$J$$ đối xứng với $$I$$ qua $$BC$$. Do đó $$HK \parallel JL$$, tức $$JL$$ song song với đường thẳng Euler của tam giác $$DEF$$.

Vì $$\angle FAH = \angle FCD = \frac{1}{2}\angle ABC = \angle ACF = \angle ADF = \angle FEH$$ nên $$A, E, F, H$$ cùng thuộc một đường tròn. Lại có $$AE \perp IE, AF \perp IF$$ nên $$A, E, F, I$$ cùng thuộc đường tròn đường kính $$AI$$, suy ra $$H$$ thuộc đường tròn đường kính $$AI$$, tức $$IH \perp AD$$, kéo theo $$IHDP$$ là hình chữ nhật.

Gọi $$Q$$ là giao điểm của $$AG$$ và $$BC$$. Vì $$G$$ là tâm ngoại tiếp tam giác $$IBC$$ nên $$QG \cdot QA = QI(QG + GI)$$, suy ra $$QG \cdot IA = QI \cdot GI$$ hay $$\frac{QG}{IG} = \frac{IQ}{IA}$$. Từ đó $$\frac{PQ}{PD} = \frac{PQ}{HI} = \frac{QG}{IG}$$, suy ra $$H, P, G$$ thẳng hàng. Kéo theo $$L, J, G$$ thẳng hàng và $$HK \parallel LG$$, nên $$HK$$ đi qua trung điểm $$AG$$.

**Bài toán 12.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$, $$P$$ di chuyển trên $$(O)$$. Đường thẳng qua $$P$$ song song $$BC$$ cắt $$CA$$ tại $$E$$. Gọi $$K$$ là tâm đường tròn ngoại tiếp tam giác $$PCE$$ và $$L$$ là tâm đường tròn Euler của tam giác $$PBC$$. Chứng minh rằng đường thẳng qua $$L$$ song song $$PK$$ luôn đi qua một điểm cố định khi $$P$$ di chuyển.

![Hình minh họa Bài toán 12](/public/epsilon/so-14/figures/fig11-9.svg)

**Lời giải.** Gọi $$H, N$$ lần lượt là trực tâm và tâm đường tròn Euler của tam giác $$ABC$$, $$M$$ là trung điểm $$BC$$, và $$G$$ là đối xứng của $$P$$ qua $$L$$. Theo kết quả quen thuộc, $$G$$ là đối xứng của $$O$$ qua $$BC$$. Gọi $$Q$$ là giao điểm của $$AH$$ với $$(O)$$. Do $$PE \parallel BC$$ nên $$\angle CEP = \angle ACB$$, suy ra:

$$\angle CPK = 90^\circ - \angle CEP = 90^\circ - \angle ACB = \angle CAQ = \angle CPQ,$$

dẫn đến $$P, K, Q$$ thẳng hàng. Đường thẳng qua $$L$$ song song $$PK$$ cắt $$GQ$$ tại $$J$$ thì $$J$$ là trung điểm $$LQ$$. Tứ giác $$OHQG$$ là hình thang cân có $$NJ$$ là đường trung bình, suy ra $$J$$ đối xứng với $$N$$ qua $$BC$$. Vậy đường thẳng qua $$L$$ song song $$PK$$ luôn đi qua điểm cố định là điểm đối xứng với tâm Euler của tam giác $$ABC$$ qua $$BC$$.

## 2. Một số bài toán luyện tập

**Bài toán 13.** Cho tam giác $$ABC$$ nội tiếp $$(O)$$ và có điểm Lemoine $$L$$. Các đường thẳng $$LA, LB, LC$$ cắt lại $$(O)$$ tại $$A', B', C'$$.
1) Chứng minh rằng $$ABC$$ và $$A'B'C'$$ có chung hai điểm Brocard $$\Omega_1$$ và $$\Omega_2$$.
2) Gọi $$P$$ là trung điểm của đoạn thẳng $$\Omega_1 \Omega_2$$, $$N$$ và $$N'$$ là tâm đường tròn Euler của các tam giác $$ABC$$ và $$A'B'C'$$. Chứng minh rằng $$PN = PN'$$.

**Bài toán 14.** Cho tam giác $$ABC$$ có trực tâm $$H$$, điểm Lemoine $$L$$ và tâm đường tròn Euler $$N$$. Gọi $$A'B'C'$$ là tam giác anti-Ceva của $$N$$ đối với tam giác $$ABC$$. Chứng minh rằng tâm ngoại tiếp tam giác $$A'B'C'$$ nằm trên $$HL$$.

![Hình minh họa Bài toán 14](/public/epsilon/so-14/figures/fig11-10.svg)

**Bài toán 15.** Cho tam giác $$ABC$$ có tâm ngoại tiếp $$O$$ và tâm đường tròn Euler là $$N$$. Tam giác Napoleon là $$DEF$$.
1) Chứng minh rằng đường thẳng Euler của các tam giác $$OEF, OFD, ODE$$ đồng quy tại $$P$$.
2) Chứng minh rằng $$AD, BE, CF$$ đồng quy tại $$Q$$.
3) Chứng minh rằng đường thẳng $$PQ$$ chia đôi đoạn thẳng $$ON$$.

**Bài toán 16 (Tham khảo [9]).** Cho tam giác $$ABC$$ có $$N, N_a, N_b, N_c$$ lần lượt là tâm đường tròn Euler của các tam giác $$ABC, NBC, NCA, NAB$$. Chứng minh rằng $$AN_a, BN_b, CN_c$$ đồng quy.

## Tài liệu

1. T. Q. Hùng, *Mở rộng bài toán hình học trong kỳ thi học sinh giỏi quốc gia năm 2013*, Tạp chí Toán học và Tuổi trẻ số 429, tháng 3/2013.
2. T. Q. Hùng, P. V. Thuận, *Cuộc thi giải toán mathley*, `http://www.hexagon.edu.vn/mathley.html`.
3. T. Q. Hùng, *Tuyển tập các bài toán hình học chọn đội tuyển KHTN*, năm 2013.
4. T. Q. Hùng, *Tỷ số kép, phép chiếu xuyên tâm, hàng điểm điều hòa, chùm điều hòa*, `https://analgeomatica.blogspot.com/2014/01/bai-giang-ty-so-kep-phep-chieu-xuyen.html`.
5. DonaldLove, *nice concurrent*, `https://artofproblemsolving.com/community/c6h577336`.
6. lambosama, *Very hard concurrent problem*, `https://artofproblemsolving.com/community/c6h560895`.
7. E. W. Weisstein, *Nine-Point Circle*, MathWorld–A Wolfram Web Resource, `http://mathworld.wolfram.com/Nine-PointCircle.html`.
8. T. Q. Hùng, *Diễn đàn các bài toán hình học nằm trong AoPS*, `https://artofproblemsolving.com/community/c374081`.
9. C. Kimberling, *Encyclopedia of Triangle Centers*, `http://faculty.evansville.edu/ck6/encyclopedia/ETC.html`.
