---
layout: epsilon_article
issue_slug: "so-14"
slug: "12-diem-humpty-dumpty-trong-tam-giac-va-ung-dung"
section: "Hình học"
title: "Điểm Humpty-Dumpty trong tam giác và ứng dụng"
author: "Nguyễn Trường Sơn"
pages: "109–133"
year: 2018
lang: vi
permalink: /epsilon/so-14/diem-humpty-dumpty-trong-tam-giac-va-ung-dung/
---

*Bài viết giới thiệu hai điểm đặc biệt trong tam giác là điểm Humpty và điểm Dumpty cùng các tính chất và ứng dụng của chúng trong giải toán hình học.*

## 1. Điểm Humpty - Dumpty và một số tính chất liên quan

### 1.1. Định nghĩa

1. **Điểm Humpty.** Cho tam giác $$ABC$$. Điểm $$P_A$$ nằm trong tam giác $$ABC$$ thỏa mãn

   $$\widehat{P_A C B} = \widehat{P_A A C}, \quad \widehat{P_A B C} = \widehat{P_A A B}$$

   được gọi là điểm $$A$$-Humpty. Định nghĩa tương tự với các điểm $$B$$-Humpty và $$C$$-Humpty.

   ![Điểm A-Humpty](/public/epsilon/so-14/figures/fig12-1.svg)

2. **Điểm Dumpty.** Cho tam giác $$ABC$$. Điểm $$Q_A$$ nằm trong tam giác $$ABC$$ thỏa mãn

   $$\widehat{Q_A C A} = \widehat{Q_A A B}, \quad \widehat{Q_A B A} = \widehat{Q_A A C}$$

   được gọi là điểm $$A$$-Dumpty. Định nghĩa tương tự với các điểm $$B$$-Dumpty và $$C$$-Dumpty.

   ![Điểm A-Dumpty](/public/epsilon/so-14/figures/fig12-2.svg)

### 1.2. Tính chất

**Tính chất 1.** Cho tam giác $$ABC$$ có trực tâm $$H$$. Giao điểm thứ hai của đường tròn đường kính $$AH$$ và đường tròn ngoại tiếp tam giác $$BHC$$ nằm trên đường trung tuyến $$AM$$. Giao điểm đó chính là điểm $$A$$-Humpty.

*Chứng minh.* Gọi $$A'$$ là điểm thỏa mãn $$ABA'C$$ là hình bình hành. Vì $$\widehat{BAC} = \widehat{BA'C} = \pi - \widehat{BHC}$$ nên $$A'$$ thuộc đường tròn $$(BHC)$$. Vì $$\widehat{HBA'} = \widehat{HBC} + \widehat{A'BC} = \frac{\pi}{2} - \widehat{ACB} + \widehat{ACB} = \frac{\pi}{2}$$, nên $$HA'$$ là đường kính của $$(BHC)$$. Khi đó:

$$\widehat{AP_A H} = \frac{\pi}{2} = \pi - \widehat{HP_A A'},$$

suy ra $$P_A$$ nằm trên đường trung tuyến $$AM$$.

![Hình minh họa Tính chất 1](/public/epsilon/so-14/figures/fig12-3.svg)

*Nhận xét 1.* Đường trung tuyến $$AM$$ cắt đường tròn $$(BHC)$$ tại điểm $$A'$$ khác điểm $$P_A$$ thì $$ABA'C$$ là hình bình hành.

**Tính chất 2.** Gọi $$(I)$$ là đường tròn qua $$A, B$$ tiếp xúc với $$BC$$, $$(J)$$ là đường tròn qua $$A, C$$ và tiếp xúc với $$BC$$. Khi đó giao điểm khác $$A$$ của hai đường tròn $$(I), (J)$$ chính là điểm $$A$$-Humpty.

*Chứng minh.* Gọi $$P$$ là giao điểm thứ hai của hai đường tròn $$(I), (J)$$. Vì $$\widehat{APB} = \pi - \widehat{CBA}$$ và $$\widehat{APC} = \pi - \widehat{ACB}$$ nên

$$\widehat{BPC} = 2\pi - \widehat{APB} - \widehat{APC} = \widehat{ACB} + \widehat{CBA} = \pi - \widehat{BAC}.$$

Suy ra $$P$$ nằm trên đường tròn $$(BHC)$$. Theo Tính chất 1, $$P$$ nằm trên đường trung tuyến của tam giác $$ABC$$. Vậy $$P \equiv P_A$$.

**Tính chất 3.** Cho tam giác $$ABC$$ nội tiếp $$(O)$$. $$AD$$ là đường đối trung của tam giác $$ABC$$, $$D$$ thuộc $$(O)$$. Gọi $$P$$ là trung điểm $$AD$$. Khi đó $$P, P_A$$ liên hợp đẳng giác.

*Chứng minh.* Do $$AD$$ là đường đối trung của tam giác $$ABC$$ và $$D \in (O)$$ nên tứ giác $$ABDC$$ là tứ giác điều hòa. Do đó $$BC$$ là đường đối trung của tam giác $$BAD$$. Mặt khác, $$BP$$ là đường trung tuyến của tam giác $$BDA$$, nên $$BC, BP$$ đẳng giác. Suy ra

$$\widehat{PBA} = \widehat{CBD} = \widehat{DAC} = \widehat{P_A AB} = \widehat{P_A BC}.$$

Vậy $$BP, BP_A$$ là hai đường đẳng giác, suy ra $$P, P_A$$ là hai điểm đẳng giác liên hợp.

![Hình minh họa Tính chất 3](/public/epsilon/so-14/figures/fig12-4.svg)

**Tính chất 4.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. $$AD$$ là đường đối trung của tam giác $$ABC$$, $$D$$ thuộc đường tròn $$(O)$$. Khi đó $$D, P_A$$ đối xứng với nhau qua $$BC$$.

*Chứng minh.* Bằng biến đổi góc, suy ra hai tam giác $$BP_A C$$ và $$BDC$$ bằng nhau nên dễ dàng suy ra $$D, P_A$$ đối xứng nhau qua $$BC$$. Từ đây cũng suy ra $$P_A$$ nằm trên đường tròn $$A$$-Apollonius của tam giác $$ABC$$.

**Tính chất 5.** Gọi $$(I, R_1)$$ là đường tròn qua $$A, B$$ tiếp xúc với $$BC$$, $$(J, R_2)$$ là đường tròn qua $$A, C$$ và tiếp xúc với $$BC$$. Gọi $$R, R_3$$ lần lượt là bán kính đường tròn ngoại tiếp các tam giác $$\Delta ABC, \Delta P_A BC$$. Khi đó $$R \cdot R_3 = R_1 \cdot R_2$$.

*Chứng minh.* Theo Tính chất 4, suy ra $$R = R_3$$. Gọi $$K$$ là tâm đường tròn ngoại tiếp tam giác $$BP_A C$$. Dễ thấy $$IK, JK$$ tương ứng là trung trực của $$BP_A, CP_A$$, ta có:

$$\widehat{BJK} = \frac{1}{2}\widehat{BJP_A} = \widehat{P_A BC} = \frac{1}{2}\widehat{P_A KC} = \widehat{CKI}.$$

Tương tự, $$\widehat{BKJ} = \widehat{CIK}$$, do đó $$\Delta BJK \sim \Delta CKI$$. Suy ra

$$\frac{JB}{KC} = \frac{KB}{IC} \Leftrightarrow R_3^2 = R_1 \cdot R_2 \Rightarrow R \cdot R_3 = R_1 \cdot R_2.$$

![Hình minh họa Tính chất 5](/public/epsilon/so-14/figures/fig12-5.svg)

*Nhận xét 2.* Từ chứng minh trên dẫn đến $$\Delta P_A BC \sim \Delta BJK \Rightarrow \frac{P_A B}{P_A C} = \frac{R_1}{R_3}$$. Tương tự, $$\frac{AB}{AC} = \frac{R_1}{R_3}$$. Do đó phân giác trong của hai góc $$\widehat{BAC}, \widehat{BP_A C}$$ cắt nhau tại một điểm thuộc $$BC$$.

**Tính chất 6.** Giả sử $$AD$$ là đường đối trung của tam giác $$ABC$$, $$D \in BC$$. Đường thẳng qua $$D$$ và vuông góc với $$BC$$ cắt đường trung tuyến $$AM$$ tại $$S$$. Đường thẳng qua $$S$$ và song song với $$BC$$ cắt $$AB, AC$$ theo thứ tự tại $$F, E$$. Khi đó $$P_A \equiv BE \cap CF$$.

*Chứng minh.* Ta chứng minh bài toán đảo: Cho tam giác $$ABC$$, $$P_A$$ là điểm $$A$$-Humpty và $$M$$ là trung điểm $$BC$$. Gọi $$E = BP_A \cap AC$$, $$F = CP_A \cap AB$$, $$S = EF \cap AM$$, và $$D$$ là hình chiếu của $$S$$ lên $$BC$$. Khi đó $$AD$$ là đường đối trung của tam giác $$ABC$$.

Thật vậy, ta có:

$$MB^2 = MA \cdot MP_A = MC^2 \Rightarrow \frac{MB}{MP_A} = \frac{MA}{MB}, \quad \frac{MC}{MP_A} = \frac{MA}{MC}.$$

Suy ra $$\Delta MBP_A \sim \Delta MAB$$ và $$\Delta MCP_A \sim \Delta MAC$$. Do đó $$\frac{BP_A}{AB} = \frac{MB}{MA}, \frac{CP_A}{AC} = \frac{MC}{MA}$$, suy ra

$$\frac{BP_A}{AB} = \frac{MC}{MA}. \qquad (1)$$

Lấy điểm $$L$$ trên $$AD$$ sao cho $$DS \parallel P_A L$$. Chú ý rằng $$DA, DP_A, DS, DM$$ là chùm điều hòa nên $$DM$$ đi qua trung điểm của $$LP_A$$. Từ đó $$LP_A \perp DM$$, suy ra $$L, P_A$$ đối xứng nhau qua $$BC$$ (2). Từ (1) và (2) suy ra $$\frac{LB}{AB} = \frac{LC}{CA}$$. Hơn nữa $$\widehat{BAC} + \widehat{BLC} = \widehat{BAC} + \widehat{BP_A C} = \pi$$, nên tứ giác $$ABLC$$ nội tiếp và điều hòa. Do đó $$AD$$ là đường đối trung của tam giác $$ABC$$.

![Hình minh họa Tính chất 6](/public/epsilon/so-14/figures/fig12-6.svg)

**Tính chất 7.** Trực tâm $$K$$ của tam giác $$DEF$$, điểm $$P_A$$ và tâm đường tròn ngoại tiếp $$O$$ của tam giác $$ABC$$ thẳng hàng.

*Chứng minh.* Từ chứng minh ở Tính chất 6, ta có

$$\widehat{DP_A C} = \widehat{DLC} = \widehat{FBC}, \quad \widehat{FAE} + \widehat{FP_A E} = \pi.$$

Do đó các tứ giác $$FP_A EA, BFP_A D$$ nội tiếp. Vì $$FP_A EA$$ nội tiếp và $$BC$$ tiếp xúc với đường tròn $$(AP_A B)$$ nên $$\widehat{P_A EF} = \widehat{P_A AF} = \widehat{P_A BC}$$, suy ra $$BC \parallel EF$$.

Vì các tứ giác $$FP_A EA, BFP_A D$$ nội tiếp và $$O$$ là tâm ngoại tiếp tam giác $$ABC$$ nên:

$$\widehat{FDB} = \widehat{BP_A F} = \widehat{BAC} = \frac{1}{2}\widehat{BOC} = \frac{\pi}{2} - \widehat{OBC}.$$

Suy ra $$BO \perp FD$$. Chú ý rằng $$EK \perp FD$$ nên $$BO \parallel EK$$. Tương tự, $$CO \parallel FK$$. Từ đó suy ra $$OK, BE, CF$$ đồng quy tại $$P_A$$, nghĩa là $$K, P_A, O$$ thẳng hàng.

**Tính chất 8.** Cho tam giác $$ABC$$ có $$Q_A$$ là điểm $$A$$-Dumpty. Khi đó:
1. $$Q_A$$ nằm trên đường $$A$$-đối trung của tam giác $$ABC$$.
2. $$Q_A$$ là tâm vị tự quay biến $$\Delta AQ_A C$$ thành $$\Delta CQ_A B$$ và biến $$AC$$ thành $$BA$$.
3. Bốn điểm $$B, Q_A, O, C$$ đồng viên, trong đó $$O$$ là tâm đường tròn ngoại tiếp tam giác $$ABC$$.
4. $$OQ_A \perp AQ_A$$.
5. Giao điểm thứ hai của đường tròn đi qua $$A, B$$ tiếp xúc với $$AC$$ và đường tròn đi qua $$A, C$$ tiếp xúc với $$AB$$ chính là điểm $$A$$-Dumpty.

*(Bạn đọc tự chứng minh Tính chất 8 như bài tập.)*

## 2. Bài tập áp dụng

**Bài toán 1 (ELMO Shortlist 2013).** Cho tam giác $$ABC$$. Gọi $$D$$ là điểm di động trên đường thẳng $$BC$$. Đường tròn ngoại tiếp tam giác $$ABD$$ cắt $$AC$$ tại điểm thứ hai $$E$$, đường tròn ngoại tiếp tam giác $$ADC$$ cắt $$AB$$ tại điểm thứ hai $$F$$. Chứng minh rằng đường tròn ngoại tiếp tam giác $$AEF$$ luôn đi qua một điểm cố định khác $$A$$ khi $$D$$ di động.

**Lời giải.**
*Cách 1.* Gọi $$K$$ là giao điểm của $$BE$$ và $$CF$$. Áp dụng định lý Miquel cho tứ giác toàn phần $$AEKFBC$$, ta có $$D$$ thuộc đường tròn ngoại tiếp tam giác $$BFK$$. Do đó:

$$(KF, KB) \equiv (DF, DB) \equiv (AF, AC) \pmod{\pi}.$$

Vậy tứ giác $$AEKF$$ nội tiếp đường tròn, suy ra

$$(KF, KE) \equiv (AF, AE) \equiv (AB, AC) \equiv (P_A B, P_A C) \pmod{\pi}.$$

Do đó tứ giác $$BKP_A C$$ nội tiếp đường tròn, suy ra

$$(KP_A, KE) \equiv (CP_A, CB) \equiv (AP_A, AC) \equiv (AP_A, AE) \pmod{\pi}.$$

Vậy tứ giác $$AKP_A E$$ nội tiếp, hay đường tròn ngoại tiếp tam giác $$AEF$$ luôn đi qua điểm $$A$$-Humpty cố định.

![Hình minh họa Bài toán 1](/public/epsilon/so-14/figures/fig12-7.svg)

*Cách 2.* Sử dụng bổ đề: *Cho tam giác $$ABC$$ có $$M$$ là trung điểm $$BC$$; $$CQ, BP$$ là các đường cao của tam giác $$ABC$$. Khi đó $$MP, MQ$$ và đường thẳng qua $$A$$ song song với $$BC$$ là các tiếp tuyến của đường tròn ngoại tiếp tam giác $$APQ$$.*

Gọi $$H$$ là trực tâm tam giác $$ABC$$, và $$P, Q$$ lần lượt là hình chiếu của $$H$$ lên $$AC, AB$$. Phép nghịch đảo $$I_A^{AP \cdot AC}$$ biến $$B \mapsto Q, C \mapsto P$$, đường thẳng $$BC$$ thành $$(APQ)$$, biến $$P_A$$ thành trung điểm $$M$$ của $$BC$$, biến $$D$$ thành $$D' \in (APQ)$$. Đường tròn $$(ABD)$$ biến thành đường thẳng $$D'Q$$, đường tròn $$(ACD)$$ biến thành đường thẳng $$D'P$$. Vì vậy $$E' = QD' \cap AC$$, $$F' = PD' \cap AB$$, và đường tròn $$(AEF)$$ biến thành đường thẳng $$E'F'$$. Dễ thấy $$E'F'$$ là đường đối cực của điểm $$AD' \cap PQ$$. Theo bổ đề trên, $$PQ$$ là đường đối cực của $$M$$. Theo định lý La Hire, đường đối cực của $$AD' \cap PQ$$ đi qua $$M$$, tức $$M \in E'F'$$, suy ra $$(AEF)$$ luôn đi qua $$P_A$$ cố định.

**Bài toán 2 (Tạp chí Toán học và Tuổi trẻ, số 490, năm 2018).** Cho tam giác $$ABC$$ có đường tròn $$(K)$$ đi qua $$A, C$$ tiếp xúc với $$AB$$; đường tròn $$(L)$$ đi qua $$A, B$$ tiếp xúc với $$AC$$. $$(K)$$ cắt $$(L)$$ tại $$D$$ khác $$A$$. Các đường thẳng $$AK, AL$$ lần lượt cắt $$BD, DC$$ tại $$E, F$$. Gọi $$M, N$$ theo thứ tự là trung điểm của $$BE, CF$$. $$P$$ là điểm $$A$$-Humpty của tam giác $$ABC$$. Chứng minh rằng bốn điểm $$A, P, M, N$$ thẳng hàng.

**Lời giải.**
*Cách 1.* Từ giả thiết, $$AB$$ tiếp xúc $$(K)$$ tại $$A$$ và $$AC$$ tiếp xúc $$(L)$$ tại $$A$$. Trong tam giác vuông $$FAC$$ có:

$$NA = NC = \frac{CF}{2} \Rightarrow \widehat{NAC} = \widehat{NCA}. \qquad (1)$$

Mặt khác, do $$AB$$ tiếp xúc $$(K)$$ tại $$A$$ nên

$$\widehat{NCA} = \widehat{DCA} = \widehat{BAD}. \qquad (2)$$

Từ (1) và (2) suy ra $$\widehat{BAD} = \widehat{NAC}$$, hay $$AD$$ và $$AN$$ đẳng giác đối với $$\widehat{BAC}$$. Tương tự, $$AD$$ và $$AM$$ đẳng giác đối với $$\widehat{BAC}$$, nên $$A, M, N$$ thẳng hàng. Do $$\Delta ABD \sim \Delta CAD$$ nên $$\frac{d(D, AB)}{d(D, AC)} = \frac{AB}{AC}$$, suy ra $$AD$$ là đường đối trung của tam giác $$ABC$$. Do đó $$AM$$ là đường trung tuyến của tam giác $$ABC$$, nên $$A, P, M, N$$ thẳng hàng.

![Hình minh họa Bài toán 2](/public/epsilon/so-14/figures/fig12-9.svg)

*Cách 2.* Giả sử đường tròn $$(L)$$ cắt $$BC$$ tại điểm thứ hai $$U$$, $$UD$$ cắt $$AC$$ tại $$Q$$ thì $$\widehat{QUC} = \widehat{DAB} = \widehat{DCA}$$. Do đó $$\Delta QCD \sim \Delta QUC$$, nên $$QC^2 = QD \cdot QU = QA^2$$. Gọi $$J$$ là đối xứng của $$B$$ qua $$A$$ và $$R$$ là đối xứng của $$A$$ qua $$U$$. Hai tam giác $$CUA$$ và $$CAB$$ đồng dạng nên $$\Delta CRA \sim \Delta CJB$$. Chú ý tam giác $$JBE$$ cân tại $$E$$ nên:

$$\widehat{BJC} = \widehat{ARC} = \widehat{AUQ} = \widehat{ABD} = \widehat{BJE}.$$

Suy ra $$C, E, J$$ thẳng hàng, mà $$A$$ là trung điểm $$BJ$$ nên $$AM \parallel CE$$. Tương tự $$AN \parallel BF$$. Lại có $$\widehat{CFA} = 90^\circ - \widehat{ACF} = 90^\circ - \widehat{BAD} = \widehat{DAE}$$ và $$\widehat{AED} = \widehat{DAF}$$, nên $$\Delta AFD \sim \Delta EAD$$. Kết hợp $$\Delta BAD \sim \Delta ACD$$ suy ra $$DF \cdot DE = DA^2 = DB \cdot DC$$, hay $$\frac{DB}{DE} = \frac{DF}{DC}$$, suy ra $$BF \parallel CE$$. Vậy $$A, M, N$$ thẳng hàng và $$AM$$ là trung tuyến, nên $$A, P, M, N$$ thẳng hàng.

**Bài toán 3 (IMO Shortlist 2008, G4).** Cho tam giác nhọn $$ABC$$ và $$BE, CF$$ là hai đường cao của tam giác. Hai đường tròn cùng đi qua hai điểm $$A, E$$ và tiếp xúc với đường thẳng $$BC$$ tại $$P$$ và $$Q$$ sao cho $$B$$ nằm giữa $$C$$ và $$Q$$. Chứng minh rằng hai đường thẳng $$PE$$ và $$QF$$ cắt nhau tại một điểm nằm trên đường tròn ngoại tiếp tam giác $$AEF$$.

**Lời giải.** Theo tính chất điểm Humpty, $$B$$ là trung điểm $$PQ$$. Vẽ đường cao $$AD$$ và gọi $$H$$ là trực tâm tam giác $$ABC$$. Các tứ giác $$CDFA, CDHE$$ nội tiếp nên $$BA \cdot BF = BC \cdot BD = BE \cdot BH$$. Từ đây suy ra $$BP^2 = BE \cdot BH$$, tức $$\Delta BPH \sim \Delta BEP$$, suy ra

$$\widehat{BPE} = \widehat{BHP}. \qquad (1)$$

Điểm $$P$$ nằm giữa $$D$$ và $$C$$, lại có $$BP^2 = BC \cdot BD$$ nên:

$$DP \cdot DQ = (BP - BD)(BD + BQ) = BP^2 - BD^2 = BC \cdot BD - BD^2 = BD \cdot DC.$$

Vì $$\Delta BDH \sim \Delta ADC$$ nên $$BD \cdot DC = AD \cdot DH$$, suy ra $$DP \cdot DQ = AD \cdot DH$$, dẫn đến $$\Delta DAQ \sim \Delta DPH$$. Do đó $$\widehat{HPD} = \widehat{QAD}$$, hay $$\widehat{BPH} = \widehat{BAD} + \widehat{BAQ}$$. Vì $$BQ$$ là tiếp tuyến của $$(AFQ)$$ nên:

$$\widehat{BQF} = \widehat{BAQ} = \widehat{BPH} - \widehat{BAD}. \qquad (2)$$

Từ (1) và (2) suy ra:

$$\widehat{BPE} + \widehat{BQF} = \widehat{BHP} + \widehat{BPH} - \widehat{BAD} = (180^\circ - \widehat{PBH}) - \widehat{BAD} = (90^\circ + \widehat{BCA}) - (90^\circ - \widehat{ABC}) = 180^\circ - \widehat{CAB}.$$

Vì $$\widehat{BPE} + \widehat{BQF} < 180^\circ$$ nên hai tia $$PE, QF$$ cắt nhau tại $$S$$. Khi đó $$\widehat{PSQ} = \widehat{CAB} = \widehat{EAF}$$, suy ra $$S$$ nằm trên đường tròn ngoại tiếp tam giác $$AEF$$.

![Hình minh họa Bài toán 3](/public/epsilon/so-14/figures/fig12-11.svg)

*Nhận xét 3.* Có thể chứng minh theo cách khác bằng định lý Pascal cho sáu điểm $$AESFHV$$ trên đường tròn đường kính $$AH$$ (với $$U, V, S$$ là giao điểm thứ hai của $$PA, PH, PE$$ với đường tròn đường kính $$AH$$). Đồng thời, $$F$$ chính là điểm $$A$$-Humpty của tam giác $$APQ$$ và $$H$$ là trực tâm chung của $$\Delta ABC$$ và $$\Delta APQ$$.

**Bài toán 4.** Cho tam giác $$ABC$$ không cân và không vuông tại $$A$$, có các đường cao $$BE, CF$$. Các đường tròn $$(O_1), (O_2)$$ cùng đi qua $$A$$ và theo thứ tự tiếp xúc với $$BC$$. $$D$$ là giao điểm thứ hai của $$(O_1)$$ và $$(O_2)$$. $$M, N$$ theo thứ tự là giao điểm thứ hai của $$BA, BD$$ với $$(O_2)$$; $$P, Q$$ theo thứ tự là giao điểm thứ hai của $$CA, CD$$ với $$(O_1)$$. $$R$$ là giao điểm của $$AD$$ với $$EF$$, $$S$$ là giao điểm của $$MP$$ và $$NQ$$. Chứng minh rằng $$RS \perp BC$$.

**Lời giải.** Ta sử dụng bổ đề: *Cho tam giác $$ABC$$ có đường cao $$BE, CF$$. Các đường tròn $$(O_1), (O_2)$$ cùng đi qua $$A$$ và theo thứ tự tiếp xúc với $$BC$$, cắt nhau tại $$D$$ khác $$A$$. Gọi $$R = AD \cap EF$$, $$X = BD \cap AC$$, $$Y = CD \cap AB$$. Khi đó $$R \in XY$$, $$XY \parallel BC$$ và $$RX = RY$$.* (Do $$D$$ là điểm $$A$$-Humpty của tam giác $$ABC$$ nên bổ đề này suy ra trực tiếp.)

Trở lại bài toán, dễ thấy:

$$(PB, PQ) \equiv (DB, DC) \equiv (DB, BC) + (BC, DC) \equiv (AD, AB) + (AC, AD) \equiv (AC, AB) \equiv (AP, AB) \equiv -(QB, QP) \pmod{\pi}.$$

Do đó tam giác $$BPQ$$ cân tại $$B$$ và $$PQ \parallel BC$$. Tương tự, tam giác $$CNM$$ cân tại $$C$$ và $$NM \parallel BC$$. Lại có:

$$(PB, CN) \equiv (PB, AP) + (AC, NC) \equiv (BD, AD) + (AD, ND) \equiv (BD, ND) \equiv 0 \pmod{\pi},$$

nên $$BP \parallel CN$$, tương tự $$BQ \parallel CM$$. Vậy các tam giác $$CMN$$ và $$BPQ$$ là ảnh của nhau qua phép vị tự hoặc tịnh tiến, suy ra

$$\frac{\overline{XP}}{\overline{XC}} = \frac{\overline{BP}}{\overline{NC}} = -\frac{\overline{PB}}{\overline{NC}} = -\frac{\overline{PQ}}{\overline{NM}} = \frac{\overline{QP}}{\overline{NM}} = \frac{\overline{SP}}{\overline{SM}}.$$

Do đó $$SX \parallel CM$$ và tương tự $$SY \parallel BP \parallel CN$$, kết hợp $$XY \parallel BC \parallel MN$$ suy ra $$\Delta SXY \sim \Delta CMN$$, nên $$\Delta SXY$$ cân tại $$S$$. Vì $$RX = RY$$ nên $$RS \perp XY$$, suy ra $$RS \perp BC$$.

**Bài toán 5 (ELMO 2014).** Cho tam giác $$ABC$$ với $$O, H$$ lần lượt là tâm ngoại tiếp và trực tâm. Gọi $$\omega_1, \omega_2$$ là đường tròn ngoại tiếp tam giác $$BOC, BHC$$. Đường tròn đường kính $$AO$$ cắt $$\omega_1$$ tại điểm thứ hai $$M$$, đường thẳng $$AM$$ cắt lại $$\omega_1$$ tại điểm $$X$$. Tương tự, đường tròn đường kính $$AH$$ cắt $$\omega_2$$ tại điểm thứ hai $$N$$ và đường thẳng $$AN$$ cắt lại $$\omega_2$$ tại điểm $$Y$$. Chứng minh rằng $$MN \parallel XY$$.

**Lời giải.** Do $$OM \perp AX$$ nên $$OX$$ là đường kính của $$\omega_1$$. Suy ra $$XC \perp OC$$ và $$XB \perp OB$$, hay $$XB, XC$$ là các tiếp tuyến của $$(O)$$, do đó $$AX$$ là đường đối trung của tam giác $$ABC$$. Ta có:

$$\widehat{BMX} = \widehat{BCX} = \widehat{BAC} \Rightarrow \widehat{MBA} = \widehat{MAC}.$$

Tương tự, $$\widehat{MCA} = \widehat{MAB}$$. Theo Tính chất 1, $$N$$ là điểm $$A$$-Humpty nên $$N$$ nằm trên đường trung tuyến từ $$A$$ của tam giác $$ABC$$. Do $$ABYC$$ là hình bình hành và $$AX, AY$$ đẳng giác nên $$\widehat{MAC} = \widehat{NAB} = \widehat{AYC} \Rightarrow \widehat{MBA} = \widehat{AYC}$$. Suy ra $$\Delta AMB \sim \Delta ACY$$, dẫn đến:

$$AM \cdot AY = AC \cdot AB. \qquad (1)$$

Lại có $$\widehat{MBA} = \widehat{MAC} = \widehat{NAB} = \widehat{NBC}$$, suy ra $$\Delta ANB \sim \Delta ACX$$, dẫn đến:

$$AN \cdot AX = AC \cdot AB. \qquad (2)$$

Từ (1) và (2) suy ra $$\frac{AM}{AX} = \frac{AN}{AY}$$, nên $$MN \parallel XY$$.

![Hình minh họa Bài toán 5](/public/epsilon/so-14/figures/fig12-15.svg)

**Bài toán 6 (USA TST 2005).** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. Điểm $$P$$ nằm trong tam giác $$ABC$$ thỏa mãn $$\widehat{PCB} = \widehat{PAC}, \widehat{PBC} = \widehat{PAB}$$. Trung trực của đoạn $$AP$$ cắt $$BC$$ tại $$Q$$. Chứng minh rằng $$\widehat{AQP} = 2\widehat{OQB}$$.

**Lời giải.** Giả sử $$AB < AC$$. Gọi $$M$$ là trung điểm $$BC$$; $$D, K$$ lần lượt là chân đường phân giác trong, phân giác ngoài góc $$A$$; $$X$$ là giao điểm hai tiếp tuyến tại $$B, C$$ của $$(O)$$; $$Y$$ là giao điểm thứ hai của $$AK$$ với $$(O)$$. Dễ thấy $$Y, O, M, X$$ thẳng hàng.

Theo giả thiết, $$P$$ là điểm $$A$$-Humpty nên $$P$$ nằm trên đường tròn $$A$$-Apollonius (đường tròn đường kính $$KD$$), suy ra $$Q$$ là trung điểm $$KD$$ và $$\widehat{AQP} = 2\widehat{AKP}$$. Gọi $$F = OQ \cap AX$$ và $$T$$ là giao điểm thứ hai của $$AX$$ với $$(O)$$. Theo Tính chất 4, $$T$$ cũng thuộc đường tròn $$A$$-Apollonius, nên $$OQ \perp AX$$ và tứ giác $$QFMX$$ nội tiếp, suy ra $$\widehat{FQM} = \widehat{FXM}$$.

Do $$BX$$ là tiếp tuyến của $$(O)$$ nên $$\widehat{ACB} = \widehat{ABX} + \widehat{BXA} \Rightarrow \widehat{ACP} = \widehat{BXA}$$. Suy ra $$\Delta APC \sim \Delta ABX \Rightarrow AP \cdot AX = AB \cdot AC$$. Tương tự $$\Delta ABK \sim \Delta AYC \Rightarrow AK \cdot AY = AB \cdot AC$$. Từ đó $$AP \cdot AX = AK \cdot AY$$, kết hợp $$\widehat{PAK} = \widehat{YAX}$$ suy ra $$\Delta APK \sim \Delta AYX \Rightarrow \widehat{AKP} = \widehat{AXY}$$. Vậy

$$\widehat{OQB} = \widehat{OQM} = \widehat{FQM} = \widehat{FXM} = \widehat{AKP},$$

kết hợp với $$\widehat{AQP} = 2\widehat{AKP}$$ ta có $$\widehat{AQP} = 2\widehat{OQB}$$.

**Bài toán 7 (Brazil National Olympiad 2015).** Cho tam giác $$ABC$$ không đều có $$H, G$$ lần lượt là trực tâm và trọng tâm. Gọi $$X, Y, Z$$ là các điểm theo thứ tự nằm trên các đường thẳng $$BC, CA, AB$$ thỏa mãn $$\widehat{AXB} = \widehat{BYC} = \widehat{CZA}$$. Hai đường tròn $$(BXZ), (CXY)$$ cắt nhau tại điểm thứ hai $$P$$. Chứng minh rằng $$P$$ nằm trên đường tròn đường kính $$HG$$.

**Lời giải.** Gọi $$M$$ là điểm $$B$$-Humpty và $$N$$ là điểm $$C$$-Humpty của tam giác $$ABC$$. Dễ thấy $$M \in BG, N \in CG$$ và $$M, N$$ cùng thuộc đường tròn đường kính $$HG$$. Do $$\widehat{BXA} + \widehat{BZC} = \pi$$ nên giao điểm $$T$$ của $$AX$$ và $$CZ$$ nằm trên đường tròn $$(BXZ)$$. Lại có:

$$(TA, TC) \equiv (BA, BC) \equiv (MA, MC) \pmod{\pi},$$

nên bốn điểm $$A, T, M, C$$ đồng viên. Suy ra:

$$(TX, TM) \equiv (CA, CM) \equiv (BC, BM) \equiv (BX, BM) \pmod{\pi},$$

do đó $$M \in (BXZ)$$. Tương tự $$N \in (CXY)$$. Áp dụng định lý Miquel vào tam giác $$BGC$$, ta có $$P \in (GMN)$$, suy ra $$P$$ nằm trên đường tròn đường kính $$HG$$.

![Hình minh họa Bài toán 7](/public/epsilon/so-14/figures/fig12-17.svg)

**Bài toán 8 (Sharygin Geometry Olympiad 2015).** Cho tam giác $$ABC$$ nhọn, không cân. Gọi $$A_1, B_1, C_1$$ lần lượt là trung điểm của $$BC, CA, AB$$; $$B_2, C_2$$ lần lượt là trung điểm của $$BA_1, CA_1$$; $$B_3, C_3$$ lần lượt là điểm đối xứng của $$C_1$$ qua $$B$$ và của $$B_1$$ qua $$C$$. Chứng minh rằng giao điểm của các đường tròn ngoại tiếp các tam giác $$BB_2 B_3, CC_2 C_3$$ nằm trên đường tròn ngoại tiếp tam giác $$ABC$$.

**Lời giải.** Gọi $$P$$ là điểm trên $$(ABC)$$ sao cho $$AP$$ là đường đối trung của tam giác $$ABC$$, và $$P'$$ là điểm đối xứng của $$P$$ qua $$BC$$. Khi đó $$P'$$ là điểm $$A$$-Humpty và $$P' \in AA_1$$. Ta có:

$$\widehat{PA_1 B} = \widehat{AA_1 B} = \widehat{ACP} = \widehat{PBB_3}.$$

Suy ra $$AB$$ là tiếp tuyến của $$(BA_1 P)$$, dẫn đến $$\widehat{PBA} = \widehat{CA_1 P} = \widehat{CA_1 P'}$$. Lại có $$\widehat{P'CA_1} = \widehat{B_1 AP}$$ nên $$\Delta PBA \sim \Delta P' A_1 C \sim \Delta PA_1 C$$. Do đó $$P$$ là tâm vị tự quay biến $$CA_1$$ thành $$AB$$. Vì $$\frac{\overline{B_2 A_1}}{\overline{B_2 C}} = \frac{\overline{B_3 B}}{\overline{B_3 A}} = \frac{1}{2}$$, nên phép vị tự quay tâm $$P$$ biến $$B_2$$ thành $$B_3$$, suy ra $$\widehat{B_2 PB_3} = \widehat{A_1 PB} = \widehat{ABB_2}$$, tức $$P \in (BB_2 B_3)$$. Tương tự $$P \in (CC_2 C_3)$$.

**Bài toán 9 (IMO Shortlist 2014, G6).** Cho tam giác nhọn $$ABC$$. Xét các điểm $$E, F$$ lần lượt nằm trên các cạnh $$CA, AB$$. Gọi $$M$$ là trung điểm của $$EF$$. Trung trực của $$EF$$ cắt $$BC$$ tại $$K$$; trung trực của $$MK$$ cắt $$AC, AB$$ theo thứ tự tại $$S, T$$. Cặp điểm $$(E, F)$$ được gọi là *thú vị* nếu tứ giác $$KSAT$$ nội tiếp. Giả sử $$(E_1, F_1)$$ và $$(E_2, F_2)$$ là hai cặp điểm thú vị. Chứng minh rằng $$\frac{E_1 E_2}{AB} = \frac{F_1 F_2}{AC}$$.

**Lời giải.** Xét tam giác thú vị $$KEF$$ và đường tròn $$(\omega)$$ đi qua $$A, K, S, T$$. Đường thẳng $$AM$$ cắt $$ST$$ và $$(\omega)$$ tại $$N$$ và $$L$$. Vì $$EF \parallel TS$$ và $$M, N$$ là trung điểm $$EF, ST$$, trong khi $$K, M$$ đối xứng qua $$ST$$, nên $$\widehat{KNS} = \widehat{MNS} = \widehat{LNT}$$, dẫn đến $$K, L$$ đối xứng qua trung trực $$ST$$ và $$LK \parallel ST$$. Gọi $$G$$ đối xứng với $$K$$ qua $$N$$ (trên $$EF$$), ta có:

$$\widehat{KGE} = \widehat{KNS} = \widehat{SNM} = \widehat{KLA} = 180^\circ - \widehat{KSA}.$$

Suy ra $$K, G, E, S$$ đồng viên, và vì $$KSGT$$ là hình bình hành nên $$\widehat{KEF} = \widehat{KSG} = 180^\circ - \widehat{TKS} = \widehat{A}$$. Do $$KE = KF$$ nên $$\widehat{KEF} = \widehat{KFE} = \widehat{A}$$, tức $$AK$$ là đối trung của $$\Delta AST$$.

Gọi $$Y = BE \cap CF$$. Xét lục giác suy biến $$(EEYFFA)$$ có $$K = EE \cap FF$$, $$B = EY \cap FA$$, $$C = FY \cap EA$$ thẳng hàng, nên theo định lý Pascal đảo, $$Y \in (AEF)$$. Trực tâm $$Z$$ của $$\Delta ABC$$ thỏa mãn $$\widehat{BYC} = \widehat{EYF} = 180^\circ - \widehat{BAC} = \widehat{BZC}$$, suy ra $$Y \in (BZC)$$.

Gọi $$R$$ là trung điểm $$BC$$, $$AR$$ cắt $$(BZC)$$ tại điểm thứ hai $$H$$ (chính là điểm $$A$$-Humpty của $$\Delta ABC$$). Ta có $$\widehat{FYH} = \widehat{HBC} = \widehat{HAF} \Rightarrow H \in (AEF)$$. Vì $$H \in (APQ)$$ (với $$P, Q$$ là hình chiếu của $$Z$$ lên $$AC, AB$$), phép vị tự quay tâm $$H$$, tỷ số $$\frac{HQ}{HP}$$, góc quay $$\widehat{QHP}$$ biến $$Q \mapsto P$$, $$F \mapsto E$$, $$F_1 \mapsto E_1$$, $$F_2 \mapsto E_2$$. Do đó

$$\frac{E_1 E_2}{F_1 F_2} = \frac{HP}{HQ} = \frac{AP}{AQ} = \frac{AB}{AC} \Rightarrow \frac{E_1 E_2}{AB} = \frac{F_1 F_2}{AC}.$$

**Bài toán 10 (Đề xuất 30/4/2016, THPT Chuyên Lê Hồng Phong, TP.HCM).** Cho tam giác nhọn $$ABC$$ và điểm $$D$$ di động trên tia đối của tia $$CB$$. Đường tròn $$(I)$$ nội tiếp tam giác $$ABD$$ và đường tròn $$(J)$$ nội tiếp tam giác $$ACD$$ cắt nhau tại $$H, K$$. Chứng minh $$HK$$ luôn đi qua một điểm cố định khi $$D$$ di động.

**Lời giải.** Gọi $$N, M$$ là tiếp điểm của $$(I)$$ với $$AD, BD$$; $$Q, P$$ là tiếp điểm của $$(J)$$ với $$AD, CD$$; $$S$$ là giao điểm của $$HK$$ với $$AD$$. Theo tính chất trục đẳng phương và điểm Humpty, gọi $$E, F$$ là trung điểm $$MP, NQ$$? Cụ thể, xét phép tính độ dài tiếp tuyến: gọi $$T$$ là hình chiếu của tâm bàng tiếp góc $$B$$ của tam giác $$ABC$$ lên $$BC$$ ($$T$$ cố định) và $$F$$ là giao điểm của $$AT$$ với $$HK$$. Ta có:

$$CP = \frac{CA + CD - AD}{2}, \quad CT = \frac{CA + AB - BC}{2} \Rightarrow PT = CT - CP = \frac{AB + AD - BD}{2} = AN.$$

Từ đây suy ra $$ET = AS, ED = SD$$ (với $$E = HK \cap BC$$). Áp dụng định lý Menelaus cho tam giác $$ATD$$ với ba điểm $$S, F, E$$ thẳng hàng:

$$\frac{\overline{FA}}{\overline{FT}} \cdot \frac{\overline{ET}}{\overline{ED}} \cdot \frac{\overline{SD}}{\overline{SA}} = 1 \Rightarrow \overline{FA} = \overline{FT}.$$

Suy ra $$F$$ là trung điểm đoạn $$AT$$ cố định.

**Bài toán 11 (Toán học và Tuổi trẻ, số 477, năm 2017).** Cho tam giác $$ABC$$ cân tại $$A$$ và $$M$$ là điểm trong tam giác sao cho $$\widehat{ABM} = \widehat{BCM}$$. Gọi $$H, I, K$$ lần lượt là hình chiếu vuông góc của $$M$$ lên $$AB, BC, CA$$; $$E = MB \cap IH$$, $$F = MC \cap IK$$. Hai đường tròn $$(MEH)$$ và $$(MFK)$$ cắt nhau tại điểm thứ hai $$N$$. Chứng minh rằng đường thẳng $$MN$$ đi qua trung điểm của $$BC$$.

**Lời giải.** Các tứ giác $$HBIM, KCIM$$ nội tiếp nên $$\widehat{HIM} = \widehat{ABM} = \widehat{BCM}$$ và $$\widehat{KIM} = \widehat{ACM} = \widehat{CBM}$$. Suy ra $$\widehat{EMF} = \widehat{EIF} = \widehat{BMC} + \widehat{BCM} + \widehat{CBM} = 180^\circ$$? Thực chất $$\widehat{EIF} = \widehat{HIM} + \widehat{KIM} + \widehat{HIK}$$... Cụ thể tứ giác $$EMFI$$ nội tiếp, và $$\widehat{MFE} = \widehat{MIE} = \widehat{MBH} = \widehat{BCM}$$, suy ra $$EF \parallel BC$$. Gọi $$P, Q$$ là giao điểm của $$MN$$ với $$EF$$ và $$BC$$. Ta có $$\widehat{PNE} = \widehat{MHE} = \widehat{MBC} = \widehat{MEP}$$ và $$\widehat{PNF} = \widehat{MFP}$$. Suy ra $$M$$ là điểm $$N$$-Humpty của tam giác $$NEF$$, nên $$P$$ là trung điểm $$EF$$. Vì $$EF \parallel BC$$ nên $$Q$$ là trung điểm $$BC$$.

**Bài toán 12 (Chọn đội tuyển HSG Quốc gia TP. Hà Nội, 2016–2017).** Cho tam giác nhọn $$ABC$$ ($$AB < AC$$) với trung tuyến $$AM$$. Đường thẳng $$AM$$ cắt $$(ABC)$$ tại điểm thứ hai $$D$$. Gọi $$E = AB \cap CD$$, $$F = AC \cap BD$$. Đường tròn $$(ABF)$$ cắt $$(ACE)$$ tại $$A$$ và $$P$$. Gọi $$(S_1)$$ là đường tròn qua $$C$$ tiếp xúc với $$AB$$ tại $$A$$, $$(S_2)$$ là đường tròn qua $$B$$ tiếp xúc với $$AC$$ tại $$A$$. Gọi $$O$$ là tâm $$(ABC)$$ và $$Q$$ là giao điểm thứ hai của $$(S_1)$$ và $$(S_2)$$. Chứng minh tam giác $$OPQ$$ là tam giác vuông.

**Lời giải.** Nhận thấy $$Q$$ chính là điểm $$A$$-Dumpty của tam giác $$ABC$$. Ta có:

$$(PE, PF) \equiv (PE, PA) + (PA, PF) \equiv (CE, CA) + (BA, BF) \equiv (CD, CA) + (BA, BD) \equiv (CD, CA) + (CA, CD) \equiv 0 \pmod{\pi},$$

suy ra $$E, P, F$$ thẳng hàng. Áp dụng định lý Menelaus cho $$\Delta ABM$$ (cát tuyến $$EDC$$) và $$\Delta ACM$$ (cát tuyến $$FBD$$) được $$\frac{EA}{EB} = \frac{FA}{FC}$$, hay $$BC \parallel EF$$. Khi đó $$\widehat{PBD} = \widehat{DEP} = \widehat{BCD}$$, nên $$PB$$ và tương tự $$PC$$ là các tiếp tuyến của $$(O)$$.

Gọi $$Q'$$ là hình chiếu của $$O$$ lên $$AP$$ thì $$O, Q', B, C, P$$ cùng thuộc đường tròn đường kính $$OP$$. Suy ra:

$$\widehat{ABQ'} = \widehat{ABC} - \widehat{Q'BC} = \widehat{ABC} - \widehat{Q'PC} = \widehat{ABC} - \widehat{APC} = \widehat{ABC} - \widehat{AEC} = \widehat{BCD} = \widehat{BAD}.$$

Vì $$BC \parallel EF$$ nên $$\widehat{BAD} = \widehat{BCD} = \widehat{CEP} = \widehat{CAP} = \widehat{CAQ'}$$. Do đó $$\widehat{ABQ'} = \widehat{CAQ'}$$, suy ra $$(ABQ') \equiv (S_2)$$ và tương tự $$(ACQ') \equiv (S_1)$$, nên $$Q \equiv Q'$$. Vậy tam giác $$OPQ$$ vuông tại $$Q$$.

![Hình minh họa Bài toán 12](/public/epsilon/so-14/figures/fig12-23.svg)

**Bài toán 13 (Iranian Mathematical Olympiad).** Giả sử $$P$$ là điểm nằm trong tứ giác $$ABCD$$ sao cho

$$\widehat{BPC} = 2\widehat{BAC}, \quad \widehat{PCA} = \widehat{PAD}, \quad \widehat{PDA} = \widehat{PAC}.$$

Chứng minh rằng $$\widehat{PBD} = \lvert\widehat{PCA} - \widehat{BCA}\rvert$$.

**Lời giải.** Dễ thấy $$P$$ là điểm $$A$$-Dumpty của tam giác $$ADC$$. Ký hiệu $$(\omega_1) = (APC)$$, $$(\omega_2) = (APD)$$; $$Q$$ là giao điểm thứ hai của $$PB$$ với $$(\omega_1)$$, $$X = DB \cap (\omega_2)$$, $$Y = DB \cap AQ$$, $$Z = AB \cap (\omega_1)$$. Đặt $$\widehat{PAD} = \widehat{PCA} = \beta$$ và $$\widehat{PDA} = \widehat{PAC} = \theta$$.

Ta có $$\widehat{PQA} = \widehat{PCA} = \widehat{PAD} = \widehat{PXD}$$, nên $$PXQY$$ nội tiếp, suy ra $$BX \cdot BY = BP \cdot BQ$$. Lại có $$\mathcal{P}_{B/(\omega_1)} = BP \cdot BQ = BZ \cdot BA$$, nên $$AXZY$$ nội tiếp. Do đó $$\widehat{AZY} = \widehat{AXY} = 180^\circ - \widehat{AXD}$$.

Mặt khác, $$\widehat{AXD} = \widehat{APD} = 180^\circ - (\beta + \theta)$$ nên $$\widehat{AZY} = \beta + \theta$$. Hơn nữa $$\widehat{AZC} = \widehat{PAC} + \widehat{PCA} = \beta + \theta$$, nên $$\widehat{AZC} = \widehat{AZY}$$. Lại có $$\widehat{ZAC} + \widehat{ZAY} = \widehat{QAC} = \widehat{BPC} = 2\widehat{BAC}$$, suy ra $$\widehat{ZAC} = \widehat{ZAY}$$, dẫn đến $$\Delta AZC = \Delta AZY \Rightarrow AC = AY$$. Từ đó $$\Delta BAC = \Delta BAY \Rightarrow \widehat{BCA} = \widehat{BYA}$$. Vậy

$$\widehat{PBD} = \widehat{QBY} = \lvert\widehat{BQA} - \widehat{BYA}\rvert = \lvert\widehat{PCA} - \widehat{BCA}\rvert.$$

## 3. Bài tập tự luyện

**Bài tập 1 (USA TSTST 2015).** Cho tam giác $$ABC$$ không đều. Gọi $$K_a, L_a, M_a$$ theo thứ tự là giao điểm của $$BC$$ với phân giác trong, phân giác ngoài và đường trung tuyến ứng với góc $$A$$. Đường tròn ngoại tiếp tam giác $$AK_a L_a$$ cắt $$AM_a$$ tại điểm thứ hai $$X_a$$. Định nghĩa tương tự với $$X_b, X_c$$. Chứng minh rằng tâm đường tròn ngoại tiếp tam giác $$X_a X_b X_c$$ nằm trên đường thẳng Euler của tam giác $$ABC$$.

**Bài tập 2 (IMO 2010/4, Modified).** Cho tam giác $$ABC$$ với trực tâm $$H$$. Giả sử $$P$$ là hình chiếu của $$H$$ lên trung tuyến $$CM$$ của tam giác $$ABC$$. Giao điểm thứ hai của $$AP, BP, CP$$ với đường tròn $$(ABC)$$ theo thứ tự là $$K, L, M$$. Chứng minh rằng $$MK = ML$$.

**Bài tập 3 (USA TST 2008).** Cho tam giác $$ABC$$ với trọng tâm $$G$$. $$P$$ là điểm di động trên đoạn thẳng $$BC$$. Gọi $$Q, R$$ lần lượt là các điểm trên $$AC, AB$$ sao cho $$PQ \parallel AB, PR \parallel AC$$. Chứng minh rằng khi $$P$$ di động trên $$BC$$, đường tròn ngoại tiếp tam giác $$AQR$$ luôn đi qua điểm cố định $$X$$ thỏa mãn $$\widehat{BAG} = \widehat{CAX}$$.

**Bài tập 4 (EGMO 2016/4).** Hai đường tròn $$\omega_1, \omega_2$$ có bán kính bằng nhau, cắt nhau tại hai điểm $$X_1, X_2$$. Xét đường tròn $$\omega$$ tiếp xúc ngoài với $$\omega_1$$ tại $$T_1$$ và tiếp xúc trong với $$\omega_2$$ tại $$T_2$$. Chứng minh rằng $$X_1 T_1, X_2 T_2$$ cắt nhau tại một điểm nằm trên đường tròn $$\omega$$.

**Bài tập 5 (Mathematical Reflections O371).** Cho tam giác $$ABC$$ với $$AB < AC$$. Gọi $$D, E$$ lần lượt là chân đường vuông góc của $$B, C$$ xuống $$AC, AB$$. Gọi $$M, N, P$$ lần lượt là trung điểm của $$BC, MD, ME$$. Gọi $$S$$ là giao điểm của $$NP$$ và $$BC$$. Đường thẳng qua $$A$$ song song với $$BC$$ cắt $$DE$$ tại $$T$$. Chứng minh rằng $$ST$$ tiếp xúc với đường tròn ngoại tiếp tam giác $$ADE$$.

**Bài tập 6 (EGMO Shortlist 2012/G7).** Cho tam giác nhọn $$ABC$$ ($$AB < AC$$) với $$O$$ là tâm ngoại tiếp. $$Q$$ là giao điểm của phân giác ngoài góc $$A$$ với $$BC$$. $$P$$ là điểm bên trong tam giác $$ABC$$ sao cho $$\Delta BPA \sim \Delta APC$$. Chứng minh rằng $$\widehat{QPA} + \widehat{OQB} = 90^\circ$$.

**Bài tập 7 (Iranian Geometry Olympiad 2014).** Tiếp tuyến tại $$A$$ của đường tròn ngoại tiếp tam giác nhọn $$ABC$$ ($$AB < AC$$) cắt $$BC$$ tại $$P$$. Gọi $$X$$ là điểm trên $$OP$$ sao cho $$\widehat{AXP} = 90^\circ$$. Điểm $$E, F$$ lần lượt nằm trên cạnh $$AB, AC$$ và ở cùng phía so với $$OP$$ sao cho $$\widehat{EXP} = \widehat{ACX}, \widehat{FXO} = \widehat{ABX}$$. $$K, L$$ là giao điểm của $$EF$$ với đường tròn ngoại tiếp tam giác $$ABC$$. Chứng minh rằng $$OP$$ là tiếp tuyến của đường tròn ngoại tiếp tam giác $$KLX$$.

**Bài tập 8.** Cho $$P$$ là một điểm trên đường đối trung của tam giác $$ABC$$. Gọi $$O_1, O_2, O$$ lần lượt là tâm đường tròn ngoại tiếp các tam giác $$APB, CAP, ABC$$. Chứng minh rằng $$AO$$ chia đôi $$O_1 O_2$$.

**Bài tập 9.** Gọi $$M, N$$ lần lượt là các điểm trên nửa đường tròn đường kính $$AB$$, tâm $$O$$. $$X$$ là giao điểm của $$MN$$ với $$AB$$. Gọi $$K$$ là giao điểm thứ hai của hai đường tròn $$(MBO)$$ và $$(NAO)$$. Chứng minh rằng $$XK \perp KO$$.

**Bài tập 10.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ có đường cao $$AD$$. Đường tròn với tâm trên $$AD$$ và tiếp xúc ngoài với đường tròn $$(BOC)$$ tại $$X$$. Chứng minh rằng $$AX$$ là đường đối trung của tam giác $$ABC$$.

**Bài tập 11 (Dựa theo đề xuất của Luxembourg, IMO Shortlisted 2017, G2).** Cho hai điểm $$R$$ và $$S$$ phân biệt trên đường tròn $$\Omega$$ và $$\Delta$$ là tiếp tuyến của $$\Omega$$ tại $$R$$. Gọi $$R'$$ là điểm đối xứng của $$R$$ qua $$S$$. Lấy điểm $$I$$ trên cung nhỏ $$RS$$ của đường tròn $$\Omega$$. Giả sử đường tròn ngoại tiếp tam giác $$ISR'$$ cắt đường thẳng $$\Delta$$ tại hai điểm phân biệt và $$A$$ là một điểm cắt gần điểm $$R$$. Đường thẳng $$AI$$ cắt $$\Omega$$ tại điểm thứ hai $$J$$ và $$K$$ là giao điểm thứ hai của $$R'I$$ với $$\Omega$$. Chứng minh rằng $$S$$ là điểm $$R'$$-Dumpty của tam giác $$TAK$$ (với $$T$$ xác định tương ứng).

**Bài tập 12 (IMO Shortlisted 2017, G3).** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$, $$H$$ là trực tâm tam giác $$ABC$$. Đường thẳng $$OA$$ cắt đường cao hạ từ $$B, C$$ theo thứ tự tại $$P, Q$$. Gọi $$L$$ là điểm $$A$$-Humpty của tam giác $$ABC$$. Chứng minh rằng $$L$$ nằm trên đường tròn đường kính $$HT$$ với $$T$$ là tâm đường tròn ngoại tiếp tam giác $$HPQ$$.

**Bài tập 13.** Cho tam giác $$ABC$$ có trực tâm $$H$$. Gọi $$M$$ là trung điểm của đoạn $$BC$$, $$N$$ là giao điểm của đoạn $$AM$$ với đường tròn ngoại tiếp tam giác $$BHC$$. $$D$$ là điểm nằm trong tam giác $$HBC$$. Gọi $$X \in BD, Y \in CD$$ sao cho $$N$$ là trung điểm của đoạn $$XY$$. Giả sử $$AD, BY, CX$$ đồng quy tại $$L$$. Chứng minh rằng $$A$$ là trung điểm của $$LD$$ và bốn điểm $$L, Y, X, D$$ đồng viên.

**Bài tập 14 (Toán học và Tuổi trẻ, T12/492).** Cho tam giác $$ABC$$ nhọn với các đường cao $$BE, CF$$. $$ST$$ là một dây cung của đường tròn ngoại tiếp tam giác $$AEF$$. Hai đường tròn qua $$S, T$$ tiếp xúc với đường thẳng $$BC$$ lần lượt tại $$P, Q$$. Chứng minh rằng $$PE, QF$$ cắt nhau trên đường tròn ngoại tiếp tam giác $$AEF$$.

**Bài tập 15.** Trong mặt phẳng cho hai đường tròn $$(\omega_1)$$ và $$(\omega_2)$$ cắt nhau tại $$A$$ và $$B$$. Một tiếp tuyến chung của hai đường tròn tiếp xúc với $$(\omega_1)$$ ở $$P$$ và $$(\omega_2)$$ ở $$T$$. Các tiếp tuyến tại $$P$$ và $$T$$ của đường tròn ngoại tiếp tam giác $$APT$$ cắt nhau tại $$S$$. Gọi $$H$$ là điểm đối xứng của $$B$$ qua $$PT$$. Chứng minh $$A, H, S$$ thẳng hàng.

**Bài tập 16 (USAMO 2008).** Cho tam giác $$ABC$$. Gọi $$M, N, P$$ lần lượt là trung điểm của $$AB, AC, BC$$. Trung trực của $$AB, AC$$ cắt trung tuyến $$AP$$ theo thứ tự tại $$D, E$$. Gọi $$F$$ là giao điểm của $$BD$$ và $$CE$$. Chứng minh rằng bốn điểm $$A, M, F, N$$ đồng viên.

**Bài tập 17 (VN TST 2012).** Trên mặt phẳng, cho đường tròn $$(O)$$ và hai điểm cố định $$B, C$$ trên đường tròn này sao cho $$BC$$ không là đường kính của $$(O)$$. Gọi $$A$$ là điểm di động trên đường tròn $$(O)$$ và $$A$$ không trùng $$B, C$$. Gọi $$D, K, J$$ lần lượt là trung điểm của $$BC, CA, AB$$ và $$E, M, N$$ lần lượt là hình chiếu vuông góc của $$A, B, C$$ trên $$BC, DJ, DK$$. Chứng minh rằng các tiếp tuyến tại $$M, N$$ của đường tròn ngoại tiếp tam giác $$EMN$$ luôn cắt nhau tại $$T$$ cố định khi $$A$$ thay đổi trên $$(O)$$.

## Tài liệu

1. Anant Mudgal, Gunmay Handa, *A Special Point On The Median*.
2. Tạp chí Toán học và Tuổi trẻ, NXB Giáo dục Việt Nam.
3. Các bài toán trên các diễn đàn `https://artofproblemsolving.com`, `https://diendantoanhoc.net`.
4. Trần Quang Hùng, *Mỗi tuần một bài toán hình học*, NXB ĐHQG Hà Nội.
5. Nguyễn Văn Linh, *108 bài toán hình học sơ cấp*, NXB ĐHQG Hà Nội.
6. Trần Nam Dũng (Chủ biên), *Các phương pháp giải toán qua các kỳ thi Olympic*.
