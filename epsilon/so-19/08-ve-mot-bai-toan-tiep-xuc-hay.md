---
layout: epsilon_article
issue_slug: "so-19"
slug: "08-ve-mot-bai-toan-tiep-xuc-hay"
section: "Hình học"
title: "Về một bài toán tiếp xúc hay"
author: "Nguyễn Duy Phước"
pages: "46–55"
year: 2021
lang: vi
permalink: /epsilon/so-19/ve-mot-bai-toan-tiep-xuc-hay/
---

*Nguyễn Duy Phước*  
*(Trường THPT Chuyên Quốc Học - Huế)*

> **Tóm tắt.** Trong bài viết này, tác giả xin giới thiệu một bài toán tiếp xúc đẹp và những mở rộng của nó cùng với chứng minh hình học.

## 1. Bài toán mở đầu

**Bài toán 1.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. $$P$$ là một điểm bất kì trên đường tròn $$(O)$$ và $$d$$ là đường thẳng Steiner ứng với $$P$$ đối với tam giác $$ABC$$. $$PA, PB, PC$$ lần lượt cắt đường thẳng $$d$$ tại $$D, E, F$$. Chứng minh rằng đường tròn ngoại tiếp tam giác tạo bởi các đường thẳng qua $$D$$ vuông góc với $$OA$$, qua $$E$$ vuông góc với $$OB$$, qua $$F$$ vuông góc với $$OC$$ tiếp xúc với đường tròn $$(O)$$.

**Lời giải.** Trước hết, xin phát biểu và chứng minh bổ đề sau:

**Bổ đề 1.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$, $$H$$ là điểm bất kì trong mặt phẳng. $$P$$ là một điểm bất kì trên đường tròn $$(O)$$. Một đường thẳng bất kì qua $$H$$ lần lượt cắt $$PA, PB, PC$$ tại $$D, E, F$$. Chứng minh rằng đường tròn ngoại tiếp các tam giác $$AHD, BHE, CHF$$ và $$(O)$$ đồng quy.

![Hình minh họa Bổ đề 1](/public/epsilon/so-19/figures/fig08-1.svg)

*Chứng minh.* Gọi $$K$$ là giao điểm thứ hai của đường tròn $$(AHD)$$ và $$(O)$$, $$Q$$ là giao điểm thứ hai của $$KH$$ và $$(O)$$. Ta có biến đổi góc có hướng

$$\begin{aligned}
(DH, DA) &\equiv (KH, KA) \pmod{\pi} && \text{(vì } K \text{ thuộc đường tròn ngoại tiếp tam giác } ADH\text{)} \\
&\equiv (KQ, KA) \pmod{\pi} && \text{(vì ba điểm } K, H, Q \text{ thẳng hàng)} \\
&\equiv (PQ, PA) \pmod{\pi} && \text{(vì bốn điểm } A, K, Q, P \text{ đồng viên)}
\end{aligned}$$

Suy ra $$d \equiv DH \parallel PQ$$. Từ đó, tiếp tục biến đổi góc có hướng, ta được

$$\begin{aligned}
(FH, FC) &\equiv (PQ, PC) \pmod{\pi} && \text{(vì } F, H \in d \text{ và } d \parallel PQ\text{)} \\
&\equiv (KQ, KC) \pmod{\pi} && \text{(vì bốn điểm } K, Q, P, C \text{ đồng viên)} \\
&\equiv (KH, KC) \pmod{\pi} && \text{(vì ba điểm } K, H, Q \text{ thẳng hàng)}
\end{aligned}$$

Vì vậy, bốn điểm $$F, H, C, K$$ cùng nằm trên một đường tròn hay $$K \in (CHF)$$. Chứng minh tương tự, ta được $$K \in (BHE)$$.

Vậy đường tròn ngoại tiếp của các tam giác $$AHD, BHE, CHF$$ và $$(O)$$ đồng quy tại $$K$$.

**Quay trở lại bài toán.**

Gọi $$H$$ là trực tâm của tam giác $$ABC$$. Khi đó, dễ thấy $$H$$ thuộc đường thẳng $$d$$.

Giả sử ba điểm $$X, Y, Z$$ là giao điểm của ba đường thẳng qua $$D, E, F$$ theo thứ tự vuông góc với $$OA, OB, OC$$ như hình vẽ.

Áp dụng bổ đề 1, ta có bốn đường tròn $$(ADH), (BEH), (CFH)$$ và $$(O)$$ đồng quy. Gọi $$T$$ là điểm đồng quy. Sử dụng góc định hướng:

$$\begin{aligned}
(TE, TF) &\equiv (TE, TH) + (TH, TF) \pmod{\pi} \\
&\equiv (BE, BH) + (CH, CF) \pmod{\pi} && \text{(vì } T \in (BHE) \text{ và } T \in (CHF)\text{)} \\
&\equiv (BP, BH) + (CH, CP) \pmod{\pi} \\
&\equiv (BP, BC) + (BC, BH) + (CH, CB) + (CB, CP) \pmod{\pi} \\
&\equiv (PB, PC) + (HC, HB) \pmod{\pi} \\
&\equiv (AB, AC) + (AB, AC) \pmod{\pi} && \text{(vì } H \text{ là trực tâm của } \triangle ABC \text{ và } P \in (O)\text{)} \\
&\equiv (OB, OC) \pmod{\pi}
\end{aligned}$$

Mặt khác, vì $$XY \perp OC, XZ \perp OB$$ nên $$(XE, XF) \equiv (OB, OC) \pmod{\pi}$$.

Do đó $$(TE, TF) \equiv (XE, XF) \pmod{\pi}$$ hay bốn điểm $$T, E, X, F$$ đồng viên. Chứng minh tương tự, ta có bốn điểm $$T, D, Z, E$$ đồng viên.

Như vậy, $$T$$ là điểm Miquel của tứ giác toàn phần $$XZDF.EY$$. Suy ra $$T$$ nằm trên đường tròn ngoại tiếp tam giác $$XYZ$$.

Ta có

$$(YZ, YT) + (CT, CB) \equiv (YD, YT) + (CT, CB) \equiv (FD, FT) + (CT, CB) \equiv (FH, FT) + (CT, CB) \equiv (CH, CT) + (CT, CB) \equiv (CH, CB) \pmod{\pi}.$$

Tuy nhiên, ta có biến đổi góc định hướng sau:

$$\begin{aligned}
(TZ, TB) &\equiv (TZ, TD) + (TD, TB) \pmod{\pi} \\
&\equiv (EZ, ED) + (TD, TH) + (TH, TB) \pmod{\pi} && \text{(vì } T \in (ZED)\text{)} \\
&\equiv (EZ, ED) + (TD, TH) + (EH, EB) \pmod{\pi} && \text{(vì } T \in (BHE)\text{)} \\
&\equiv (EZ, EB) + (AD, AH) \pmod{\pi} && \text{(vì } T \in (ADH)\text{)} \\
&\equiv (BO, BP) + \frac{\pi}{2} + (AD, AH) \pmod{\pi} && \text{(vì } EZ \perp OB\text{)} \\
&\equiv (AB, AP) + (AD, AH) \pmod{\pi} \\
&\equiv (AB, AH) \pmod{\pi} \\
&\equiv (CH, CB) \pmod{\pi} && \text{(vì } H \text{ là trực tâm của } \triangle ABC\text{)}
\end{aligned}$$

Suy ra $$(TZ, TB) \equiv (YZ, YT) + (CT, CB) \pmod{\pi}$$.

Từ đây, kẻ tiếp tuyến $$Tx$$ của đường tròn $$(O)$$. Khi đó

$$(TZ, Tx) \equiv (TZ, TB) + (TB, Tx) \equiv (YZ, YT) + (CT, CB) + (CB, CT) \equiv (YZ, YT) \pmod{\pi}$$

nên $$Tx$$ cũng là tiếp tuyến của đường tròn $$(XYZ)$$.

Vậy đường tròn $$(O)$$ tiếp xúc với $$(XYZ)$$ tại $$T$$.

![Hình minh họa Bài toán 1](/public/epsilon/so-19/figures/fig08-2.svg)

**Nhận xét.** Qua chứng minh trên, ta nhận thấy giả thiết $$d$$ là đường thẳng Steiner là không cần thiết (thực chất là để giấu yếu tố trực tâm $$H$$). Như vậy, có thể thay $$d$$ thành một đường thẳng bất kì đi qua trực tâm của tam giác $$ABC$$.

## 2. Một số mở rộng

Ở bài toán 1, khi cho $$AH, BH, CH$$ lần lượt cắt lại $$(O)$$ tại $$A', B', C'$$ thì ta có kết quả $$B'C' \parallel YZ$$ (do cùng vuông góc với $$OA$$), tương tự $$C'A' \parallel ZX, A'B' \parallel XY$$. Vì vậy, ta có thể mở rộng bài toán theo hướng sau (bài toán mở rộng là của tác giả Trần Quang Hùng, GV THPT chuyên KHTN):

**Bài toán 2.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$, $$P$$ là điểm bất kì thuộc $$(O)$$, $$Q$$ là điểm bất kì trong mặt phẳng. Giả sử $$d$$ là một đường thẳng qua $$Q$$ và lần lượt cắt $$PA, PB, PC$$ tại $$D, E, F$$. $$QA, QB, QC$$ theo thứ tự cắt lại $$(O)$$ tại các điểm thứ hai là $$A_1, B_1, C_1$$. Chứng minh rằng đường tròn ngoại tiếp tam giác tạo bởi các đường thẳng qua $$D, E, F$$ lần lượt song song với $$B_1C_1, C_1A_1, A_1B_1$$ tiếp xúc với $$(O)$$.

![Hình minh họa Bài toán 2](/public/epsilon/so-19/figures/fig08-3.svg)

**Lời giải.** Giả sử ba điểm $$A_2, B_2, C_2$$ là giao điểm của ba đường thẳng qua $$D, E, F$$ theo thứ tự song song với $$B_1C_1, C_1A_1, A_1B_1$$ như hình vẽ.

Áp dụng bổ đề 1, ta có bốn đường tròn $$(AQD), (BQE), (CQF)$$ và $$(O)$$ đồng quy. Gọi điểm đồng quy là $$S$$. Sử dụng góc định hướng:

$$\begin{aligned}
(SE, SF) &\equiv (SE, SQ) + (SQ, SF) \pmod{\pi} \\
&\equiv (BE, BQ) + (CQ, CF) \pmod{\pi} && \text{(vì } S \in (BQE) \text{ và } S \in (CQF)\text{)} \\
&\equiv (BP, BB_1) + (CC_1, CP) \pmod{\pi} \\
&\equiv (C_1P, C_1B_1) + (B_1C_1, B_1P) \pmod{\pi} && \text{(vì } B, C, B_1, C_1, P \in (O)\text{)} \\
&\equiv (PC_1, PB_1) \pmod{\pi} \\
&\equiv (A_1C_1, A_1B_1) \pmod{\pi} && \text{(vì bốn điểm } A_1, B_1, C_1, P \text{ đồng viên)} \\
&\equiv (A_2E, A_2F) \pmod{\pi} && \text{(vì } A_2C_2 \parallel A_1C_1 \text{ và } A_2B_2 \parallel A_1B_1\text{)}
\end{aligned}$$

Suy ra bốn điểm $$S, E, F, A_2$$ đồng viên. Chứng minh tương tự, ta có bốn điểm $$S, D, F, B_2$$ đồng viên. Do đó $$S$$ là điểm Miquel của tứ giác toàn phần $$A_2C_2DF.B_2E$$. Nên $$S$$ thuộc đường tròn ngoại tiếp tam giác $$A_2B_2C_2$$.

Tiếp theo ta sẽ chứng minh ba điểm $$S, C_1, C_2$$ thẳng hàng. Thật vậy, sử dụng góc định hướng:

$$\begin{aligned}
(SC_2, SB) &\equiv (SC_2, SE) + (SE, SB) \pmod{\pi} \\
&\equiv (DC_2, DE) + (QE, QB) \pmod{\pi} && \text{(vì } S \in (DC_2E) \text{ và } S \in (BQE)\text{)} \\
&\equiv (DC_2, QB) \pmod{\pi} \\
&\equiv (B_1C_1, B_1B) \pmod{\pi} && \text{(vì } B_2C_2 \parallel B_1C_1\text{)} \\
&\equiv (SC_1, SB) \pmod{\pi} && \text{(vì bốn điểm } S, C_1, B, B_1 \text{ đồng viên)}
\end{aligned}$$

Do đó, ba điểm $$S, C_1, C_2$$ thẳng hàng. Chứng minh tương tự, ba điểm $$S, B_1, B_2$$ thẳng hàng. Kết hợp với $$B_2C_2 \parallel B_1C_1$$.

Vậy đường tròn $$(A_2B_2C_2) \equiv (SB_2C_2)$$ tiếp xúc với $$(SB_1C_1) \equiv (O)$$.

Tiếp theo, quan sát bài toán 1, ta nhận thấy $$H, O$$ là hai điểm liên hợp đẳng giác trong tam giác $$ABC$$. Như vậy, ta cũng có thể mở rộng bài toán bằng cách thay đổi $$H, O$$ thành hai điểm liên hợp đẳng giác theo hướng như sau:

**Bài toán 3.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$; $$P, Q$$ là hai điểm liên hợp đẳng giác trong tam giác $$ABC$$ sao cho ba điểm $$P, Q, O$$ thẳng hàng. $$R$$ là điểm bất kì trên $$(O)$$. Giả sử một đường thẳng qua $$P$$ lần lượt cắt $$RA, RB, RC$$ tại $$D, E, F$$. Chứng minh rằng đường tròn ngoại tiếp tam giác tạo bởi các đường thẳng qua $$D, E, F$$ lần lượt vuông góc với $$QA, QB, QC$$ tiếp xúc với $$(O)$$.

**Lời giải.** Trước hết, xin phát biểu và chứng minh bổ đề sau:

**Bổ đề 2.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ và $$P, Q$$ là hai điểm liên hợp đẳng giác trong tam giác $$ABC$$ sao cho ba điểm $$P, Q, O$$ thẳng hàng. $$BP, CP$$ lần lượt cắt $$(O)$$ tại điểm thứ hai là $$M, N$$. $$D, E$$ lần lượt là hình chiếu của $$P$$ lên $$AB, AC$$. Chứng minh rằng $$MN \parallel DE$$.

*Chứng minh.* (Lời giải tham khảo từ [1] của bạn *oneplusone* trên diễn đàn AoPS)

Gọi $$L, L'$$ lần lượt là giao điểm thứ hai của $$AP, AQ$$ với $$(O)$$. Kẻ đường kính $$L'L''$$ của đường tròn $$(O)$$. Khi đó, dễ thấy $$LL'' \perp BC$$. Định nghĩa tương tự cho các điểm $$M', M'', N', N''$$.

![Hình minh họa Bổ đề 2](/public/epsilon/so-19/figures/fig08-4.svg)

Gọi $$X_c$$ là giao điểm của $$ML'$$ và $$M'L$$. Định nghĩa tương tự cho các điểm $$X_a, X_b$$.

Áp dụng định lý Pascal cho sáu điểm $$M'LAL'MB$$ thì ba điểm $$P, Q, X_c$$ cùng nằm trên đường thẳng $$l$$. Tương tự, ta có $$X_a, X_b$$ cũng nằm trên $$l$$.

Chú ý $$O$$ cũng nằm trên $$l$$ nên áp dụng định lý Pascal cho sáu điểm $$M'LL''L'MM''$$, ta có $$LL'', MM'', l$$ đồng quy. Chứng minh tương tự cho $$NN''$$. Suy ra $$LL'', MM'', NN''$$ đồng quy tại $$R$$.

Gọi $$F$$ là chân đường vuông góc hạ từ $$P$$ xuống $$BC$$. Ta có

$$\angle FDE = \angle FDP + \angle EDP = \angle FBP + \angle EAP = \angle CNM + \angle CNL = \angle MNL.$$

Tương tự $$\angle DEF = \angle NML$$. Do đó $$\triangle DEF \sim \triangle NML$$. Mặt khác, $$\angle DPE = \angle NRM$$ và $$\angle EPF = \angle MRL$$.

Vì vậy $$\triangle DEF \cup \{P\} \sim \triangle NML \cup \{R\}$$.

Do $$NR \parallel DP, MR \parallel PE, LR \parallel PF$$ nên $$DEF \cup \{P\}$$ là ảnh vị tự của $$NML \cup \{R\}$$.

Vậy $$MN \parallel DE$$.

**Quay trở lại bài toán.**

Giả sử ba điểm $$X, Y, Z$$ là giao điểm của ba đường thẳng qua $$D, E, F$$ theo thứ tự vuông góc với $$QA, QB, QC$$ như hình vẽ.

Gọi $$A_1, B_1, C_1$$ lần lượt là giao điểm thứ hai của $$AP, BP, CP$$ với đường tròn $$(O)$$; $$M, N$$ lần lượt là hình chiếu vuông góc hạ từ $$P$$ xuống $$CA, AB$$.

Áp dụng bổ đề 2, ta có $$MN \parallel B_1C_1$$. Mặt khác, ta có kết quả quen thuộc $$MN \perp QA$$. Suy ra $$B_1C_1 \perp QA$$. Do đó $$B_1C_1 \parallel YZ$$. Chứng minh tương tự, ta có $$C_1A_1 \parallel ZX, A_1B_1 \parallel XY$$.

Đến đây, áp dụng bài toán 2 cho tam giác $$ABC$$ với hai điểm $$P, R$$ suy ra $$(XYZ)$$ tiếp xúc $$(O)$$.

![Hình minh họa Bài toán 3](/public/epsilon/so-19/figures/fig08-5.svg)

**Nhận xét.** Ý tưởng chứng minh bài toán 3 là đưa về mô hình bài toán 2 thông qua bổ đề 2. Như vậy, việc chứng minh bài toán 2 đã mang tính tổng quát. Cuối cùng là bài toán tổng quát của anh Phan Quang Trí:

**Bài toán 4.** Cho tam giác $$ABC$$ và điểm $$K$$ bất kì nằm trên đường tròn $$(O)$$ ngoại tiếp tam giác $$ABC$$. $$P, Q$$ là hai điểm liên hợp đẳng giác đối với tam giác $$ABC$$. Một đường thẳng bất kì đi qua $$P$$ lần lượt cắt $$KA, KB, KC$$ tại $$A', B', C'$$. Chứng minh rằng góc giữa đường tròn ngoại tiếp của tam giác tạo bởi các đường thẳng qua $$A', B', C'$$ lần lượt vuông góc với $$QA, QB, QC$$ và đường tròn $$(O)$$ bằng với góc giữa đường tròn Pedal của $$P$$ đối với tam giác $$ABC$$ và đường tròn Euler của tam giác $$ABC$$.

Lời giải bài toán này xin dành cho bạn đọc. Chúng ta tiếp tục đi đến một số bài toán có cấu hình khá tương tự với các bài toán trên.

## 3. Một số kết quả liên quan

**Bài toán 5 (InMC tháng 8/2020).** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. $$P$$ là điểm bất kì nằm trong mặt phẳng và không thuộc $$(O)$$, $$Q$$ nằm trên $$(O)$$. Gọi $$D, E, F$$ lần lượt là hình chiếu của $$P$$ lên $$BC, CA, AB$$. Tiếp tuyến tại $$P$$ của đường tròn ngoại tiếp tam giác $$PBC$$ lần lượt cắt $$QB, QC$$ tại $$Y, Z$$. Đường thẳng qua $$Y, Z$$ lần lượt song song với $$DF, DE$$ cắt nhau tại $$X$$. Chứng minh rằng $$(O)$$ tiếp xúc với $$(XYZ)$$.

![Hình minh họa Bài toán 5](/public/epsilon/so-19/figures/fig08-6.svg)

**Lời giải.** Gọi $$T$$ là giao điểm thứ hai của đường tròn ngoại tiếp tam giác $$PBY$$ và đường tròn ngoại tiếp tam giác $$PCZ$$.

Ta có

$$(TB, TC) \equiv (TB, TP) + (TP, TC) \equiv (YB, YP) + (ZP, ZC) \equiv (YQ, YZ) + (ZY, ZQ) \equiv (QY, QZ) \equiv (AB, AC) \pmod{\pi}.$$

Suy ra bốn điểm $$A, B, C, T$$ đồng viên. Sử dụng góc định hướng:

$$\begin{aligned}
(TY, TZ) &\equiv (TY, TP) + (TP, TZ) \equiv (BY, BP) + (CP, CZ) \\
&\equiv (BQ, BP) + (CP, CQ) \\
&\equiv (BQ, BC) + (BC, BP) + (CP, CB) + (CB, CQ) \\
&\equiv (QB, QC) + (PC, PB) \equiv (AB, AC) + (PC, PB) \pmod{\pi}
\end{aligned}$$

Vì $$PE \perp CA, PF \perp AB$$ nên $$(AB, AC) \equiv (AF, AE) \equiv (PF, PE) \pmod{\pi}$$.

Do đó

$$(TY, TZ) \equiv (AB, AC) + (PC, PB) \equiv (PF, PE) + (PC, PB) \equiv (PF, PB) + (PB, PE) + (PC, PB) \equiv (DF, DB) + (PC, PE) \equiv (DF, DB) + (DC, DE) \equiv (DF, DE) \pmod{\pi}.$$

Vì $$XY \parallel DF, XZ \parallel DE$$ nên $$(DF, DE) \equiv (XY, XZ) \pmod{\pi}$$. Suy ra $$(TY, TZ) \equiv (DF, DE) \equiv (XY, XZ) \pmod{\pi}$$. Vì vậy bốn điểm $$X, Y, Z, T$$ đồng viên.

Do $$YZ$$ tiếp xúc với $$(PBC)$$ tại $$P$$ nên ta có

$$(TY, TB) \equiv (PY, PB) \equiv (CP, CB) \equiv (CP, CT) + (CT, CB) \equiv (ZP, ZT) + (CT, CB) \equiv (ZY, ZT) + (CT, CB) \pmod{\pi}$$

Từ đó nếu kẻ tiếp tuyến $$Tx$$ của đường tròn $$(O)$$ thì

$$(Tx, TY) \equiv (Tx, TB) + (TB, TY) \equiv (CT, CB) + (ZT, ZY) + (CB, CT) \equiv (ZT, ZY) \pmod{\pi}.$$

Nên $$Tx$$ cũng là tiếp tuyến của đường tròn $$(XYZ)$$.

Vậy đường tròn $$(O)$$ tiếp xúc với $$(XYZ)$$.

**Nhận xét.** Bài toán được tác giả thu được sau khi nghịch đảo và biến đổi từ bài toán sau:

> Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$; $$E, F$$ lần lượt nằm trên $$CA, AB$$. $$P$$ là điểm bất kì trên $$EF$$. Một đường tròn đi qua $$P$$ và tiếp xúc với $$BC$$ lần lượt cắt $$(BPF), (CPE)$$ tại các điểm thứ hai là $$X, Y$$. Gọi $$Z$$ là giao điểm của $$BX$$ và $$CY$$. Chứng minh rằng $$(O)$$ tiếp xúc với $$(XYZ)$$.

Kết quả thu được khá thú vị khi nó là một hệ quả từ bài toán 3, khi ta đặc biệt hóa đường thẳng đi qua $$P$$ thành tiếp tuyến tại $$P$$ của $$(PBC)$$.

Bạn đọc hãy thử sức với bài toán trước khi nghịch đảo xem như bài tập.

Cuối cùng là bài toán được tham khảo từ tác giả Lê Viết Ân (GV Thực hành sư phạm TPHCM).

**Bài toán 6.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ và $$P$$ là một điểm trên $$(O)$$. Gọi $$s_P$$ là đường thẳng Steiner của $$P$$ đối với tam giác $$ABC$$. Kẻ $$OM$$ vuông góc với $$s_P$$ tại $$M$$. $$Q$$ là điểm đối xứng với $$P$$ qua $$M$$. Đường thẳng qua $$Q$$ và vuông góc với $$BC, CA, AB$$ lần lượt cắt $$s_P$$ tại $$D, E, F$$. Chứng minh rằng đường tròn ngoại tiếp tam giác tạo bởi các đường thẳng qua $$D, E, F$$ và vuông góc với $$AD, BE, CF$$ tiếp xúc với $$(O)$$.

![Hình minh họa Bài toán 6](/public/epsilon/so-19/figures/fig08-7.svg)

**Lời giải.** (Dựa theo ý tưởng của Telv Cohl) Giả sử tam giác $$XYZ$$ là tam giác được tạo bởi các đường thẳng qua $$D, E, F$$ và lần lượt vuông góc với $$AD, BE, CF$$ như hình vẽ.

Gọi $$R$$ là điểm đối xứng với $$Q$$ qua $$s_P$$. Khi đó, vì $$Q$$ là điểm đối xứng với $$P$$ qua $$M$$ và $$OM \perp s_P$$ nên $$R$$ nằm trên $$(O)$$ và $$PR \parallel s_P$$.

Gọi $$H$$ là trực tâm của tam giác $$ABC$$, $$H_a$$ là giao điểm thứ hai của $$AH$$ và $$(O)$$. Dễ thấy $$H \in s_P$$ và $$H_a$$ là điểm đối xứng với $$H$$ qua $$BC$$. Sử dụng góc định hướng:

$$\begin{aligned}
(RP, RD) &\equiv (DF, DR) \pmod{\pi} && \text{(vì } PR \parallel s_P\text{)} \\
&\equiv (DQ, DF) \pmod{\pi} && \text{(vì } R \text{ đối xứng với } Q \text{ qua } s_P\text{)} \\
&\equiv (HA, HF) \pmod{\pi} && \text{(vì } AH \parallel QD \perp BC\text{)} \\
&\equiv (H_aP, H_aA) \pmod{\pi} \\
&\equiv (RP, RA) \pmod{\pi} && \text{(vì bốn điểm } A, H_a, P, R \text{ đồng viên)}
\end{aligned}$$

Suy ra ba điểm $$A, D, R$$ thẳng hàng. Chứng minh tương tự, ta có ba điểm $$B, E, R$$ thẳng hàng; ba điểm $$C, F, R$$ thẳng hàng.

Vì $$R$$ nằm trên các đường tròn $$(XEF), (YFD), (ZDE)$$ nên $$R$$ là điểm Miquel của tứ giác toàn phần $$XEDY.FZ$$. Do đó $$R \in (XYZ)$$.

Kẻ tiếp tuyến $$Rx$$ của đường tròn $$(XYZ)$$. Ta có

$$(RA, Rx) \equiv (RD, RZ) + (RZ, Rx) \equiv (ED, EZ) + (YZ, YR) \equiv (CA, s_P) + (s_P, CR) \equiv (CA, CR) \pmod{\pi}.$$

Vì vậy $$Rx$$ là tiếp tuyến tại $$R$$ của $$(O)$$. Vậy $$(XYZ)$$ tiếp xúc với $$(O)$$ tại $$R$$.

**Nhận xét.** Đây là bài toán hay và đẹp. Bạn đọc có thể tham khảo một số mở rộng của nó ở [2].

Các bài toán về đường tròn tiếp xúc luôn đẹp và gây ấn tượng cho người đọc. Thông qua bài viết này, ngoài việc giới thiệu đến bạn đọc một số bài toán về chủ đề tiếp xúc, tác giả hi vọng bạn đọc có thể lấy đó làm cảm hứng để sáng tạo ra những bài toán cho riêng mình thông qua những phương pháp thông dụng như dùng phép nghịch đảo, tổng quát hóa, đặc biệt hóa,... Đây còn là một trong những phương pháp để học tốt phân môn hình học và những phân môn khác trong toán học.

## Tài liệu

- [1] AoPS, topic: *Intermadiately property of McCay Cubic*, [https://artofproblemsolving.com/community/c6h533078p3050627](https://artofproblemsolving.com/community/c6h533078p3050627)
- [2] AoPS, topic: *Tangent 4*, [https://artofproblemsolving.com/community/c6h1140203p5350419](https://artofproblemsolving.com/community/c6h1140203p5350419)
