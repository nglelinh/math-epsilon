---
layout: epsilon_article
issue_slug: "so-08"
slug: "10-tu-giac-ngoai-tiep-duong-tron"
section: "Hình học"
title: "Tứ giác ngoại tiếp đường tròn"
author: "Đỗ Xuân Anh"
pages: "75–92"
year: 2016
lang: vi
permalink: /epsilon/so-08/tu-giac-ngoai-tiep-duong-tron/
---

*Đỗ Xuân Anh (Trường THPT Chuyên KHTN, Hà Nội)*

Tứ giác ngoại tiếp là một chủ đề quen thuộc nhưng có không nhiều tài liệu hệ thống đầy đủ các tính chất và công thức liên quan. Bài viết này tổng hợp những tính chất cơ bản nhất cùng các bài tập ứng dụng tiêu biểu về tứ giác ngoại tiếp đường tròn.

## 1. Một số tính chất cơ bản của tứ giác ngoại tiếp đường tròn

Cho tứ giác $$ABCD$$ ngoại tiếp đường tròn $$(I)$$. Đường tròn $$(I)$$ tiếp xúc với các cạnh $$AB, BC, CD, DA$$ lần lượt tại $$M, N, P, Q$$. Đặt:

$$AM = AQ = a, \qquad BM = BN = b, \qquad CN = CP = c, \qquad DQ = DP = d.$$

![Tứ giác ngoại tiếp ABCD và định lý Newton](/public/epsilon/so-08/figures/fig10-1.svg)

**Định lý 1 (Định lý Pithot).** $$AB + CD = BC + DA$$.

**Định lý 2 (Định lý Newton).**
1. Các đường thẳng $$AC, BD, MP, NQ$$ đồng quy tại $$T$$.
2. $$\frac{AT}{CT} = \frac{a}{c}$$ và $$\frac{BT}{DT} = \frac{b}{d}$$ (xét độ dài đoạn thẳng; theo độ dài đại số trên $$AC, BD$$ thì dấu phụ thuộc hướng nhưng tỉ số độ lớn là $$\frac{a}{c}$$ và $$\frac{b}{d}$$).

**Chứng minh.** Gọi $$T_1 = AC \cap MP$$ và $$T_2 = AC \cap NQ$$. Áp dụng định lý sin cho các tam giác $$AT_1M$$ và $$CT_1P$$ (chú ý $$\widehat{AMP} = \widehat{CPM}$$ vì $$\triangle IMP$$ cân tại $$I$$), ta có:

$$\frac{T_1A}{T_1C} = \frac{AM \cdot \sin \widehat{AMP} / \sin \widehat{AT_1M}}{CP \cdot \sin \widehat{CPM} / \sin \widehat{CT_1P}} = \frac{AM}{CP} = \frac{a}{c}.$$

Tương tự, $$\frac{T_2A}{T_2C} = \frac{a}{c}$$, suy ra $$T_1 \equiv T_2 \equiv T$$. Chứng minh tương tự cho $$BD$$, ta có $$AC, BD, MP, NQ$$ đồng quy tại $$T$$. $$\blacksquare$$

**Định lý 3.** *Các đường thẳng $$AC, MN, PQ$$ đồng quy tại $$V$$ với $$\frac{AV}{CV} = \frac{a}{c}$$ (nằm ngoài đoạn $$AC$$ nếu $$a \neq c$$), suy ra hàng điểm điều hòa $$(AC; TV) = -1$$. Tương tự cho $$BD$$.*

**Chứng minh.** Lấy $$V$$ trên đường thẳng $$AC$$ (nằm ngoài đoạn $$AC$$) sao cho $$\frac{AV}{CV} = \frac{a}{c}$$. Áp dụng định lý Menelaus cho $$\triangle ABC$$ với ba điểm $$M, N, V$$ ta có:

$$\frac{VA}{VC} \cdot \frac{NC}{NB} \cdot \frac{MB}{MA} = \frac{a}{c} \cdot \frac{c}{b} \cdot \frac{b}{a} = 1,$$

nên $$M, N, V$$ thẳng hàng. Tương tự $$P, Q, V$$ thẳng hàng. Vậy $$AC, MN, PQ$$ đồng quy tại $$V$$ và $$(AC; TV) = -1$$. $$\blacksquare$$

**Định lý 4.** *Đường thẳng qua $$A$$ vuông góc với $$AB$$ cắt $$BI$$ tại $$X$$, đường thẳng qua $$A$$ vuông góc với $$AD$$ cắt $$DI$$ tại $$Y$$. Khi đó $$XY \perp AC$$.*

**Chứng minh.** Gọi $$F$$ là hình chiếu của $$X$$ lên $$BC$$, $$E$$ là hình chiếu của $$Y$$ lên $$CD$$. Do $$BX, DY$$ là phân giác nên $$XF = XA$$ và $$YE = YA$$. Ta có:

$$AX^2 - XC^2 = XF^2 - XC^2 = -FC^2 = -(BC - AB)^2,$$

$$AY^2 - YC^2 = YE^2 - YC^2 = -EC^2 = -(DC - AD)^2.$$

Vì $$ABCD$$ ngoại tiếp nên $$BC - AB = DC - AD$$, suy ra $$AX^2 - XC^2 = AY^2 - YC^2$$. Theo tiêu chuẩn vuông góc:

$$XA^2 + CY^2 - AY^2 - CX^2 = 2\overrightarrow{AX}\cdot\overrightarrow{AC} - 2\overrightarrow{AY}\cdot\overrightarrow{AC} = 2\overrightarrow{AC}\cdot\overrightarrow{YX} = 0,$$

do đó $$AC \perp XY$$. $$\blacksquare$$

---

Dưới đây là một số công thức tính các yếu tố trong tứ giác ngoại tiếp đường tròn bán kính $$r$$, với ký hiệu $$\widehat{DAB} = \alpha$$, $$\widehat{ABC} = \beta$$, $$\widehat{BCD} = \gamma$$, $$\widehat{CDA} = \delta$$:

**Định lý 5.** $$AB = \frac{NQ}{2} \cdot \frac{IA \cdot IB}{r^2}$$.

**Chứng minh.** Gọi $$IA, IB$$ lần lượt cắt $$QM, MN$$ tại $$A', B'$$. Do $$IA \perp QM$$ và $$IB \perp MN$$ nên $$IA \cdot IA' = IB \cdot IB' = r^2$$, suy ra $$\triangle IA'B' \sim \triangle IBA$$. Từ đó $$\frac{A'B'}{AB} = \frac{IA'}{IB}$$. Vì $$A', B'$$ là trung điểm $$QM, MN$$ nên $$A'B' = \frac{NQ}{2}$$, suy ra:

$$AB = \frac{IB \cdot A'B'}{IA'} = \frac{IA \cdot IB}{r^2} \cdot \frac{NQ}{2}. \quad \blacksquare$$

**Định lý 6.** $$\frac{IB^2}{AB \cdot BC} = \frac{ID^2}{CD \cdot DA}$$.

**Chứng minh.** Áp dụng Định lý 5 cho từng cạnh ta có $$\frac{AB}{CD} = \frac{IA \cdot IB}{IC \cdot ID}$$ và $$\frac{BC}{AD} = \frac{IB \cdot IC}{IA \cdot ID}$$. Nhân vế theo vế thu được $$\frac{AB \cdot BC}{CD \cdot AD} = \frac{IB^2}{ID^2}$$, tức điều phải chứng minh. $$\blacksquare$$

**Định lý 7.** $$IA \cdot IC + IB \cdot ID = \sqrt{AB \cdot BC \cdot CD \cdot DA}$$.

**Chứng minh.** Gọi $$M', P'$$ lần lượt đối xứng với $$M, P$$ qua $$I$$. Ta có $$\triangle MIB \sim \triangle NM'M$$ nên $$M'N = \frac{2r^2}{IB}$$; tương tự $$M'Q = \frac{2r^2}{IA}$$, $$P'Q = \frac{2r^2}{ID}$$, $$P'N = \frac{2r^2}{IC}$$. Áp dụng định lý Ptoleme cho tứ giác nội tiếp $$P'NM'Q$$ (có đường kính $$M'M = P'P = 2r$$ và đường chéo $$NQ, MP$$) kết hợp với Định lý 5, ta suy ra:

$$IA \cdot IC + IB \cdot ID = \sqrt{AB \cdot BC \cdot CD \cdot DA}. \quad \blacksquare$$

**Định lý 8.** $$IA \cdot IC = \frac{(a + c)r}{\sin \frac{\alpha + \gamma}{2}}$$.

**Chứng minh.** Lấy $$U$$ trên tia $$MB$$ sao cho $$MU = NC = c$$. Khi đó $$\triangle IMU = \triangle INC$$ (c.g.c), suy ra $$IU = IC$$ và $$\widehat{AIU} = \frac{\alpha + \gamma}{2}$$ (hoặc bù). Tính diện tích $$\triangle AIU$$ theo hai cách:

$$S_{AIU} = \frac{1}{2}(a + c)r = \frac{1}{2} IA \cdot IU \sin \widehat{AIU} = \frac{1}{2} IA \cdot IC \sin \frac{\alpha + \gamma}{2},$$

suy ra điều phải chứng minh. $$\blacksquare$$

**Định lý 9.** $$S_{ABCD} = \sqrt{AB \cdot BC \cdot CD \cdot DA} \sin \frac{\alpha + \gamma}{2}$$.

**Chứng minh.** Từ Định lý 7 và Định lý 8, cộng hai đẳng thức cho $$(A, C)$$ và $$(B, D)$$ (chú ý $$\sin \frac{\alpha + \gamma}{2} = \sin \frac{\beta + \delta}{2}$$):

$$IA \cdot IC + IB \cdot ID = \frac{(a + b + c + d)r}{\sin \frac{\alpha + \gamma}{2}} = \sqrt{AB \cdot BC \cdot CD \cdot DA}.$$

Vì $$S_{ABCD} = (a + b + c + d)r$$, ta suy ra $$S_{ABCD} = \sqrt{AB \cdot BC \cdot CD \cdot DA} \sin \frac{\alpha + \gamma}{2}$$. $$\blacksquare$$

## 2. Một số bài tập áp dụng

**Bài toán 1.** *Cho $$\triangle ABC$$ cân ngoại tiếp đường tròn $$(I)$$. Lấy $$E \in AB, F \in AC$$ sao cho $$EF$$ là tiếp tuyến của $$(I)$$ và $$EF \parallel BC$$. Kẻ $$ED \perp BC$$ tại $$D$$. Gọi $$H$$ là giao điểm của $$BI$$ với đường thẳng qua $$F$$ vuông góc với $$BC$$. Chứng minh rằng $$DH \perp EC$$.*

**Chứng minh.** Gọi $$FH$$ cắt $$BC$$ tại $$G$$. Dễ thấy $$E, I, G$$ thẳng hàng và $$F, I, D$$ thẳng hàng (theo tính chất đối xứng). Ta có $$\widehat{BEG} = \widehat{BEI} = \widehat{IEF} = \widehat{GEF} = \widehat{EGB}$$, nên $$\triangle BEG$$ cân tại $$B$$, suy ra $$BE = BG$$. Do đó $$\triangle BEH = \triangle BGH$$ (c.g.c), suy ra $$\widehat{BEH} = \widehat{BGH} = 90^\circ$$, hay $$EH \perp EB$$ tại $$E$$. Áp dụng Định lý 4 cho tứ giác ngoại tiếp $$EBCF$$, ta có $$DH \perp EC$$. $$\blacksquare$$

*Bài tập tương tự (Trần Quang Hùng, Mathley [5]):* Cho $$\triangle ABC$$ có đường tròn nội tiếp $$(I)$$ tiếp xúc $$CA, AB$$ tại $$E, F$$. Lấy $$P$$ di chuyển trên $$EF$$; $$BP$$ cắt $$CA$$ tại $$M$$; $$MI$$ cắt đường thẳng qua $$C$$ vuông góc $$AC$$ tại $$N$$. Chứng minh rằng đường thẳng qua $$N$$ vuông góc với $$PC$$ luôn đi qua một điểm cố định khi $$P$$ di chuyển.

**Bài toán 2.** *Cho tứ giác $$ABCD$$ ngoại tiếp đường tròn $$(I)$$. $$AB$$ giao $$CD$$ tại $$E$$, $$AD$$ giao $$BC$$ tại $$F$$. Chứng minh rằng đường tròn nội tiếp $$\triangle AEF$$ và $$\triangle CEF$$ tiếp xúc nhau tại một điểm trên $$EF$$.*

**Chứng minh.** Gọi $$(I)$$ tiếp xúc $$AB, BC, CD, DA$$ tại $$P, Q, R, S$$; $$(I_1), (I_2)$$ lần lượt là đường tròn nội tiếp $$\triangle AEF, \triangle CEF$$, tiếp xúc $$EF$$ tại $$X, Y$$. Ta có:

$$FC - CE = (FQ + QC) - (CR - RE) = (FS - EP) = (FA - AS) - (AP - EA) = FA - EA.$$

Mặt khác, $$FX = \frac{1}{2}(FE + FA - EA)$$ và $$FY = \frac{1}{2}(FE + FC - CE)$$, suy ra $$FX = FY$$ hay $$X \equiv Y$$. Vậy hai đường tròn tiếp xúc nhau tại $$X$$. $$\blacksquare$$

*Nhận xét:* Tương tự, hai cặp tam giác $$(\triangle ABC, \triangle ADC)$$ và $$(\triangle ABD, \triangle CBD)$$ cũng có các đường tròn nội tiếp tiếp xúc nhau. Đẳng thức $$FC - CE = FA - EA$$ là định lý Pithot mở rộng cho tứ giác lõm ngoại tiếp.

*Bài tập thêm:* Cho tứ giác $$ABCD$$ ngoại tiếp $$(I)$$. $$AB, AD$$ lần lượt cắt $$CD, BC$$ tại $$E, F$$. Gọi $$EP, FM$$ cắt $$BC, CD$$ tại $$Q, R$$; $$EP$$ cắt $$FM$$ tại $$N$$. Chứng minh rằng nếu tứ giác $$AMNP$$ ngoại tiếp thì $$QNRC$$ cũng ngoại tiếp.

**Bài toán 3 (A. Golovanov [1]).** *Cho tứ giác $$ABCD$$ vừa ngoại tiếp vừa nội tiếp. Đường tròn nội tiếp tiếp xúc với $$AB, CD$$ tại $$X, Y$$. Các đường thẳng vuông góc với $$AB, CD$$ lần lượt tại $$A, D$$ cắt nhau tại $$U$$; tại $$X, Y$$ cắt nhau tại $$V$$; tại $$B, C$$ cắt nhau tại $$W$$. Chứng minh rằng $$U, V, W$$ thẳng hàng.*

**Chứng minh.** Gọi $$AD$$ cắt $$BC$$ tại $$P$$, $$(E)$$ là đường tròn nội tiếp $$\triangle PAB$$ tiếp xúc $$AB$$ tại $$F$$. Đường thẳng $$UV$$ cắt đường thẳng qua $$C$$ vuông góc $$CD$$ tại $$W'$$. Ta có $$\triangle PAB \sim \triangle PCD$$ (g.g), và $$X, F$$ đối xứng nhau qua trung điểm của $$AB$$. Do đó:

$$\frac{UV}{W'V} = \frac{DY}{YC} = \frac{BF}{FA} = \frac{AX}{XB},$$

suy ra $$AU \parallel XV \parallel BW'$$, tức $$W' \equiv W$$. Vậy $$U, V, W$$ thẳng hàng. $$\blacksquare$$

**Bài toán 4 (Đường thẳng Newton của tứ giác ngoại tiếp).** *Cho tứ giác $$ABCD$$ ngoại tiếp đường tròn $$(I)$$. Chứng minh rằng trung điểm $$M, N$$ của hai đường chéo $$AC, BD$$ và tâm $$I$$ thẳng hàng.*

**Chứng minh.** Vì $$AB + CD = AD + BC$$ nên $$S_{IAB} + S_{ICD} = S_{IAD} + S_{IBC} = \frac{1}{2} S_{ABCD}$$.
- Nếu $$AB \parallel CD$$, trung điểm $$M, N$$ và tâm $$I$$ đều cách đều $$AB, CD$$ nên thẳng hàng.
- Nếu $$AB$$ cắt $$CD$$ tại $$E$$, lấy $$G$$ trên tia $$EA$$ và $$H$$ trên tia $$ED$$ sao cho $$EG = AB$$, $$EH = CD$$. Khi đó $$S_{IEG} + S_{IEH} = S_{IAB} + S_{ICD} = \frac{1}{2} S_{ABCD}$$, suy ra $$S_{IHG} = \frac{1}{2} S_{ABCD} - S_{EHG}$$. Tương tự với $$M, N$$ ta cũng có $$S_{MAB} + S_{MCD} = S_{NAB} + S_{NCD} = \frac{1}{2} S_{ABCD}$$, nên:

$$S_{IHG} = S_{MHG} = S_{NHG}.$$

Vì $$I, M, N$$ nằm cùng phía so với $$GH$$ (hoặc xét diện tích đại số), suy ra $$I, M, N$$ thẳng hàng. $$\blacksquare$$

*Bài tập thêm:* Cho tứ giác $$ABCD$$ ngoại tiếp $$(I)$$, tiếp xúc $$AB, BC, CD, DA$$ tại $$E, F, G, H$$. Chứng minh rằng nếu $$I \in FH$$ thì $$I \in EG$$.

**Bài toán 5 ([2], lời giải theo Luis González).** *Cho tứ giác $$ABCD$$ ngoại tiếp $$(I)$$, tiếp xúc $$AD, BC$$ tại $$P, Q$$. $$AB$$ cắt $$CD$$ tại $$S$$ ($$A \in SB$$). Gọi $$(I_1)$$ là đường tròn nội tiếp $$\triangle SAD$$ tiếp xúc $$AD$$ tại $$K$$; $$(I_2)$$ là đường tròn bàng tiếp góc $$S$$ của $$\triangle SBC$$ tiếp xúc $$BC$$ tại $$L$$. Lấy $$M, N$$ lần lượt là trung điểm $$AD, BC$$. Biết rằng $$S \in LK$$. Chứng minh rằng $$I \in MN$$ và $$IA \cdot IC = IB \cdot ID$$.*

**Chứng minh.** Nhắc lại hai bổ đề quen thuộc (đường thẳng Nagel và Gergonne): trong $$\triangle ABC$$, nếu $$D$$ là tiếp điểm của đường tròn bàng tiếp góc $$A$$ (hoặc nội tiếp) trên $$BC$$ và $$M$$ là trung điểm $$BC$$ thì $$IM \parallel AD$$ (và $$I_aM \parallel AD$$ tương ứng). Áp dụng vào bài toán, ta có $$IN \parallel SL$$ và $$IM \parallel SK$$. Vì $$S, K, L$$ thẳng hàng nên $$I, M, N$$ thẳng hàng.

Lại có $$P, K$$ đối xứng nhau qua $$M$$ và $$Q, L$$ đối xứng nhau qua $$N$$, nên $$PQ \parallel MN \parallel KL$$. Gọi $$AD$$ cắt $$BC$$ tại $$T$$, suy ra $$\triangle TMN \sim \triangle TPQ$$ (g.g), và $$\triangle TMN$$ cân tại $$T$$. Từ đó $$\widehat{TNI} = 90^\circ - \frac{\widehat{ATB}}{2} = \widehat{AIB}$$ (vì $$I$$ là tâm bàng tiếp góc $$T$$ của $$\triangle TAB$$). Suy ra $$\triangle IAB \sim \triangle NIB$$ (g.g) nên $$\frac{IB}{IA} = \frac{NB}{NI} = \frac{NC}{NI}$$. Tương tự $$\triangle INC \sim \triangle DIC$$ cho $$\frac{IC}{ID} = \frac{NC}{NI}$$. Vậy $$\frac{IC}{ID} = \frac{IB}{IA}$$, hay $$IA \cdot IC = IB \cdot ID$$. $$\blacksquare$$

**Bài toán 6.** *Cho tứ giác $$ABCD$$ ngoại tiếp $$(I)$$, tiếp xúc $$AB, BC, CD, DA$$ lần lượt tại $$M, N, P, Q$$. $$BQ, BP$$ lần lượt cắt $$(I)$$ tại $$E, F$$. Chứng minh rằng $$ME, NF, BD$$ đồng quy.*

**Chứng minh.** Gọi $$K = ME \cap NF$$. Theo Định lý 2, $$AC, BD, MP, NQ$$ đồng quy tại $$X$$. Áp dụng định lý Pascal cho lục giác nội tiếp $$MEQNFP$$: giao điểm các cặp cạnh đối $$(ME, NF) = K$$, $$(EQ, FP) = B$$ và $$(QN, PM) = X$$ thẳng hàng. Vậy $$ME, NF, BD$$ đồng quy. $$\blacksquare$$

**Bài toán 7 (Romania TST 2012).** *Cho tứ giác $$ABCD$$ ngoại tiếp đường tròn sao cho $$\widehat{ABC} + \widehat{ADC} < 180^\circ$$ và $$\widehat{ABD} + \widehat{ACB} = \widehat{ACD} + \widehat{ADB}$$. Chứng minh rằng một trong hai đường chéo của tứ giác đi qua trung điểm đường chéo còn lại.*

**Chứng minh.** Đường tròn ngoại tiếp $$\triangle ABC$$ cắt $$BD$$ tại $$E$$ (theo giả thiết góc, $$E$$ nằm trên tia đối của tia $$DB$$ hoặc đoạn $$BD$$ thỏa $$\widehat{DAE} = \widehat{DCE}$$). Áp dụng định lý sin cho các tam giác $$ADE$$ và $$CDE$$:

$$\frac{DA}{\sin \widehat{AED}} = \frac{DE}{\sin \widehat{DAE}} = \frac{DE}{\sin \widehat{DCE}} = \frac{DC}{\sin \widehat{DEC}}.$$

Suy ra $$\frac{DA}{DC} = \frac{\sin \widehat{AED}}{\sin \widehat{DEC}} = \frac{\sin \widehat{ACB}}{\sin \widehat{BAC}} = \frac{AB}{BC}$$. Kết hợp với $$AB + CD = BC + DA$$, ta có:

$$\frac{DA}{DC} = \frac{BC + DA - CD}{BC} \implies (BC - CD)(DA - CD) = 0,$$

suy ra $$BC = CD$$ hoặc $$CD = DA$$. Nếu $$BC = CD$$ thì $$AB = DA$$ nên $$AC$$ là trung trực của $$BD$$; tương tự nếu $$CD = DA$$ thì $$BD$$ đi qua trung điểm $$AC$$. $$\blacksquare$$

**Bài toán 8 (IMO Shortlist 2009).** *Cho tứ giác $$ABCD$$ ngoại tiếp đường tròn. Một đường thẳng $$(d)$$ bất kỳ qua $$A$$ cắt $$BC$$ tại $$M$$, cắt $$CD$$ tại $$N$$. Gọi $$(I_1), (I_2), (I_3)$$ lần lượt là đường tròn nội tiếp $$\triangle ABM, \triangle MNC, \triangle NDA$$. Chứng minh rằng trực tâm $$\triangle I_1I_2I_3$$ nằm trên $$(d)$$.*

**Chứng minh.** Gọi $$X$$ là giao điểm của $$(d)$$ với tiếp tuyến kẻ từ $$C$$ tới $$(I_1)$$ sao cho $$ABCX$$ là tứ giác ngoại tiếp, tức $$CX = BC + AX - AB$$. Kết hợp $$AD = AB + CD - BC$$, suy ra $$CX + AD = AX + CD$$, hay tứ giác $$AXCD$$ ngoại tiếp đường tròn $$(I_3)$$. Gọi $$E, F$$ lần lượt đối xứng với $$C$$ qua $$I_2I_3$$ và $$I_2I_1$$; gọi $$H$$ là trực tâm $$\triangle I_1I_2I_3$$. Vì $$I_2I_3, I_2I_1$$ là phân giác nên $$E, F \in (d)$$. Hơn nữa các tứ giác $$FI_2HI_1$$ và $$I_3HEI_2$$ nội tiếp, dẫn đến:

$$\widehat{FHI_2} = \widehat{FI_1I_2} = \widehat{CI_1I_2} = \widehat{CI_3I_2} = \widehat{EI_3I_2} = \widehat{EHI_2},$$

suy ra $$H \in EF \equiv (d)$$. $$\blacksquare$$

*Nhận xét:* Bài toán số 5 trong đề thi VN TST 2015 có thể xem là một mở rộng của bài toán này.

**Bài toán 9 (IMO Shortlist 2007).** *Cho điểm $$P$$ nằm trên cạnh $$AB$$ của tứ giác $$ABCD$$. Gọi $$(I), (I_1), (I_2)$$ lần lượt là đường tròn nội tiếp $$\triangle CPD, \triangle APD, \triangle CPB$$. Biết rằng $$(I)$$ tiếp xúc với $$(I_1), (I_2)$$ lần lượt tại $$K, L$$. Gọi $$E, F$$ lần lượt là giao điểm của $$AC, BD$$ và $$AK, BL$$. Chứng minh rằng $$E, I, F$$ thẳng hàng.*

**Chứng minh.** Gọi $$M, N$$ lần lượt là giao điểm của hai tiếp tuyến chung ngoài của $$(I), (I_1)$$ và của $$(I), (I_2)$$. Từ điều kiện tiếp xúc $$K, L$$ suy ra $$AD + CP - AP = DP + DC - PC$$ và $$CP + BC - BP = DC + CP - DP$$, hay các tứ giác $$APCD, BPDC$$ ngoại tiếp. Áp dụng định lý Monge–d'Alembert cho bộ ba đường tròn $$(I), (I_1), (APCD)$$ và $$(I), (I_2), (BPDC)$$ ta được $$M, A, C$$ thẳng hàng và $$N, B, D$$ thẳng hàng. Áp dụng định lý Monge–d'Alembert cho $$(I), (I_1), (I_2)$$ suy ra $$KL, AB, MN$$ đồng quy. Cuối cùng áp dụng định lý Desargues cho $$\triangle KAM$$ và $$\triangle LBN$$, ta có $$E, I, F$$ thẳng hàng. $$\blacksquare$$

**Bài toán 10 (Sharygin Geometry Olympiad 2014).** *Cho tứ giác $$ABCD$$ ngoại tiếp $$(I)$$. Đường tròn $$(I)$$ tiếp xúc $$BC, DA$$ tại $$E, F$$ sao cho $$AB, EF, CD$$ đồng quy. Đường tròn ngoại tiếp $$\triangle AED$$ và $$\triangle BFC$$ cắt $$(I)$$ tại điểm thứ hai lần lượt là $$E_1, F_1$$. Chứng minh rằng $$EF \parallel E_1F_1$$.*

**Chứng minh.** Gọi $$(I)$$ tiếp xúc $$AB, CD$$ tại $$G, H$$; $$P = AB \cap EF \cap CD$$ và $$R = BC \cap AD \cap GH$$. Gọi $$M = EE_1 \cap AD$$. Vì $$M$$ là tâm đẳng phương của $$(I), (AED), (AID)$$ nên $$MF^2 = ME \cdot ME_1 = MA \cdot MD$$. Áp dụng định lý Ceva cho $$\triangle PAD$$ (với $$AC, BD, PF$$ đồng quy) và định lý Menelaus cho $$\triangle PAD$$ (với $$R, B, C$$ thẳng hàng) thu được $$(AD; RF) = -1$$. Kết hợp hệ thức Newton suy ra $$M$$ là trung điểm $$RF$$. Tương tự $$N = FF_1 \cap BC$$ là trung điểm $$RE$$. Do $$RE^2 = RF^2 = RG \cdot RH$$ nên $$\triangle REF$$ cân tại $$R$$, kéo theo $$\widehat{NFE} = \widehat{NEF}$$. Suy ra hình thang/tứ giác nội tiếp $$EFE_1F_1$$ là hình thang cân, vậy $$EF \parallel E_1F_1$$. $$\blacksquare$$

**Bài toán 11.** *Cho tứ giác $$ABCD$$ ngoại tiếp $$(I)$$. Lấy $$M$$ đối xứng $$A$$ qua $$BD$$. Gọi $$DM$$ cắt $$BC$$ tại $$E$$, $$BM$$ cắt $$DC$$ tại $$F$$. Chứng minh rằng tứ giác $$CEMF$$ ngoại tiếp đường tròn.*

**Chứng minh.** Gọi $$K = CI \cap BD$$, ta có $$\frac{BK}{BC} = \frac{DK}{DC}$$. Gọi phân giác $$\widehat{MBC}$$ cắt $$CI$$ tại $$J_1$$; khi đó $$\widehat{IBJ_1} = \frac{1}{2}\widehat{ABM} = \widehat{ABD} = \widehat{MBD}$$, suy ra $$\widehat{IBK} = \widehat{CBJ_1} = \widehat{MBJ_1}$$. Từ tính chất đồng dạng/tỉ số phân giác:

$$\frac{IK}{IC} \cdot \frac{J_1K}{J_1C} = \left(\frac{BK}{BC}\right)^2.$$

Tương tự với giao điểm $$J_2$$ của phân giác $$\widehat{CDM}$$ và $$CI$$, ta có $$\frac{IK}{IC} \cdot \frac{J_2K}{J_2C} = \left(\frac{DK}{DC}\right)^2$$. Suy ra $$J_1 \equiv J_2 \equiv J$$, và $$J$$ cách đều bốn cạnh của tứ giác $$CEMF$$, tức $$CEMF$$ ngoại tiếp đường tròn tâm $$J$$. $$\blacksquare$$

**Bài toán 12 ([4]).** *Cho tứ giác $$ABCD$$ ngoại tiếp $$(I)$$ không có cặp cạnh đối nào song song. Chứng minh rằng $$I$$ là trọng tâm của tứ giác $$ABCD$$ (trung điểm đoạn nối trung điểm hai đường chéo, hay giao điểm hai đường trung bình) khi và chỉ khi $$IA \cdot IC = IB \cdot ID$$.*

**Chứng minh.** Gọi $$E, F, G, H$$ lần lượt là trung điểm $$AB, BC, CD, DA$$. Khi đó $$QH = \frac{\lvert a - d \rvert}{2}$$ và $$NF = \frac{\lvert b - c \rvert}{2}$$.
- *Chiều thuận:* Nếu $$I$$ là trọng tâm tứ giác thì $$I$$ là trung điểm $$HF$$, suy ra $$HQ = NF \iff \lvert a - d \rvert = \lvert b - c \rvert$$. Nếu $$a - d = b - c$$ thì $$a + c = b + d$$, theo Định lý 8 suy ra $$IA \cdot IC = IB \cdot ID$$. Nếu $$a - d = c - b$$ thì $$a + b = c + d$$ (vô lý nếu không có cặp cạnh song song vì dẫn tới $$a = c, b = d$$, tức hình bình hành).
- *Chiều đảo:* Nếu $$IA \cdot IC = IB \cdot ID$$ thì theo Định lý 8, $$a + c = b + d \implies \lvert a - d \rvert = \lvert b - c \rvert \implies HQ = NF$$, nên $$IF = IH$$, tức $$I$$ nằm trên trung trực của $$FH$$. Tương tự $$I$$ nằm trên trung trực của $$EG$$. Vì $$EG$$ và $$FH$$ cắt nhau (không song song) nên $$I$$ là tâm đối xứng của hình bình hành $$EFGH$$, tức trọng tâm tứ giác $$ABCD$$. $$\blacksquare$$

## 3. Bài tập tự luyện

**Bài toán 13 (Sharygin Geometry Olympiad 2014).** Cho $$I$$ là tâm đường tròn nội tiếp tứ giác $$ABCD$$. Tiếp tuyến tại $$A$$ và $$C$$ của đường tròn ngoại tiếp $$\triangle AIC$$ cắt nhau tại $$X$$. Hai tiếp tuyến tại $$B$$ và $$D$$ của đường tròn ngoại tiếp $$\triangle BID$$ cắt nhau tại $$Y$$. Chứng minh rằng $$X, Y, I$$ thẳng hàng.

**Bài toán 14.** Cho tứ giác $$ABCD$$ ngoại tiếp $$(I)$$. Gọi $$H_1, H_2, H_3, H_4$$ lần lượt là trực tâm $$\triangle IAB, \triangle IBC, \triangle ICD, \triangle IDA$$. Chứng minh rằng $$H_1, H_2, H_3, H_4$$ thẳng hàng.

**Bài toán 15.** Cho tứ giác $$ABCD$$ nội tiếp. Một đường tròn bất kỳ đi qua $$C, D$$ giao $$AC, AD, BC, BD$$ tại $$A_1, A_2, B_1, B_2$$. Một đường tròn khác đi qua $$A, B$$ giao $$CA, CB, DA, DB$$ tại $$C_1, C_2, D_1, D_2$$. Chứng minh rằng tồn tại một đường tròn tiếp xúc với $$A_1A_2, B_1B_2, C_1C_2, D_1D_2$$.

**Bài toán 16.** Cho hai đường tròn $$(O_1)$$ và $$(O_2)$$ tiếp xúc trong với $$(O)$$ tại $$A, B$$. Từ $$A$$ kẻ tiếp tuyến $$At_1, At_2$$ tới $$(O_2)$$; từ $$B$$ kẻ tiếp tuyến $$Bz_1, Bz_2$$ tới $$(O_1)$$. Gọi $$At_1 \cap Bz_1 = X$$, $$At_2 \cap Bz_2 = Y$$. Chứng minh rằng $$AXBY$$ ngoại tiếp đường tròn.

**Bài toán 17.** Cho tứ giác $$ABCD$$ ngoại tiếp đường tròn. Đường trung trực của $$DA, AB, BC, CD$$ lần lượt cắt trung trực của $$AB, BC, CD, DA$$ tại $$X, Y, Z, T$$. Chứng minh rằng tứ giác $$XYZT$$ ngoại tiếp đường tròn.

**Bài toán 18.** Cho $$\triangle ABC$$, lấy $$D, E \in BC$$. Gọi $$(I_1), (I_2), (I_3), (I_4)$$ lần lượt là đường tròn nội tiếp $$\triangle ABD, \triangle ACE, \triangle ABE, \triangle ADC$$. Chứng minh rằng tiếp tuyến chung ngoài khác $$BC$$ của $$(I_1), (I_2)$$ và của $$(I_3), (I_4)$$ cắt nhau trên $$BC$$.

## Tài liệu tham khảo

1. [http://www.artofproblemsolving.com/community/q1h490078p2747906](http://www.artofproblemsolving.com/community/q1h490078p2747906)
2. [http://www.artofproblemsolving.com/community/q1h569004p3338258](http://www.artofproblemsolving.com/community/q1h569004p3338258)
3. Blog hình học sơ cấp: [http://analgeomatica.blogspot.com/](http://analgeomatica.blogspot.com/)
4. [http://www.artofproblemsolving.com/community/c6h35309p220212](http://www.artofproblemsolving.com/community/c6h35309p220212)
5. *Mathley*, No. 1 (January 2014).
6. Darij Grinberg, *Circumscribed quadrilaterals revisited*, 2012.
7. *The IMO Compendium*.
8. Đề thi *Vietnam Team Selection Tests 2015*.
