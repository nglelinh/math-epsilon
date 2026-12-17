---
layout: epsilon_article
issue_slug: "so-10"
slug: "14-cac-duong-tron-co-hai-diem-chung-trong-tu-giac-noi-tiep"
section: "Hình học"
title: "Các đường tròn có hai điểm chung trong tứ giác nội tiếp"
author: "Trần Minh Ngọc"
pages: "120–134"
year: 2016
lang: vi
permalink: /epsilon/so-10/cac-duong-tron-co-hai-diem-chung-trong-tu-giac-noi-tiep/
---

**Tác giả:** Trần Minh Ngọc, TP.HCM  
**Biên tập:** Ngô Quang Dương

## 1. Giới thiệu

Trong quá trình dạy đội tuyển trường THPT chuyên Hạ Long, tôi đã phát hiện bài toán sau:

**Bài toán 1.** Cho tứ giác $$ABCD$$ nội tiếp $$(O)$$. Một đường thẳng $$d$$ lần lượt cắt $$AC, BD, AB, CD, AD, BC$$ tại $$M, N, P, Q, R, S$$. Chứng minh rằng với mọi điểm $$X$$ nằm trên $$(O)$$ thì $$(XMN), (XPQ), (XRS), (O)$$ có một điểm chung khác $$X$$.

Trong bài viết này, tôi sẽ giới thiệu ba lời giải bài toán và một số tính chất khác trong cấu hình của nó. Trong phần cuối cùng, tôi sẽ giới thiệu về ứng dụng của những tính chất vừa tìm được trong việc giải những bài toán khác.

---

## 2. Lời giải

### 2.1. Lời giải 1

Ta phát biểu và chứng minh bổ đề sau:

**Bổ đề 1.** Cho đường tròn $$(O)$$ và đường thẳng $$d$$. Trên $$(O)$$ lấy $$X$$, trên $$d$$ lấy $$A, B, C, D$$ rồi lần lượt cho $$XA, XB, XC, XD$$ cắt $$(O)$$ tại điểm thứ hai là $$A', B', C', D'$$. Khi đó $$A'B', C'D', d$$ đồng quy khi và chỉ khi $$(XAB), (XCD), (O)$$ có một điểm chung khác $$X$$.

![Hình 1. Bổ đề 1](/public/epsilon/so-10/figures/fig14-01.svg)

*Chứng minh.* Chứng minh hai chiều.

- *Chiều thuận.* Giả sử $$A'B', C'D', d$$ đồng quy tại $$Z$$. Áp dụng định lý Miquel cho tứ giác toàn phần tạo bởi bốn đường thẳng $$AA', BB', AB, A'B'$$, ta được $$(XAB), (XA'B') \equiv (O), (ZAA'), (ZBB')$$ đồng quy tại một điểm $$Y$$. Do $$\angle DZY = \angle BZY = \angle BB'Y = \angle DD'Y$$ nên tứ giác $$DD'ZY$$ nội tiếp. Suy ra $$\angle YDZ = \angle YD'Z = \angle CXY$$. Do đó theo định lý Miquel, tứ giác $$CDYX$$ nội tiếp.  
  Vậy $$(XAB), (XCD), (O)$$ có chung điểm $$Y \neq X$$.
- *Chiều nghịch.* Giả sử $$(XAB), (XCD), (O)$$ có chung điểm $$Y \neq X$$. Gọi $$Z$$ là giao điểm của $$A'B', d$$.  
  $$D_1$$ là giao điểm thứ hai của $$ZC', (O)$$.  
  $$D_2$$ là giao điểm của $$XD_1, d$$.  
  Theo chiều thuận, $$(XAB), (XCD), (O)$$ đồng quy. Suy ra $$D_2 \equiv D, D_1 \equiv D'$$.  
  Vậy $$A'B', C'D', d$$ đồng quy tại $$Z$$.

**Bổ đề 2.** Cho tứ giác $$ABCD$$ nội tiếp đường tròn $$(O)$$. Một đường thẳng $$d$$ lần lượt cắt $$AC, BD, AB, CD, AD, BC$$ tại $$M, N, P, Q, R, S$$. Trên $$(O)$$ lấy $$X$$ rồi lần lượt cho $$XM, XN, XP, XQ, XR, XS$$ cắt $$(O)$$ tại $$M', N', P', Q', R', S'$$. Khi đó $$M'N', P'Q', R'S', d$$ đồng quy.

![Hình 2. Bổ đề 2](/public/epsilon/so-10/figures/fig14-02.svg)

*Chứng minh.* Áp dụng định lý Pascal cho lục giác $$CABM'XP'$$, ta được $$CA \cap M'X = M$$, $$AB \cap XP' = P$$, $$BM' \cap CP' = T$$ thẳng hàng, hay $$T \in d$$. Chứng minh tương tự $$BQ' \cap CN' = U \in d$$.

Áp dụng định lý Pascal cho lục giác $$M'N'CP'Q'B$$, ta được $$M'N' \cap P'Q' = V$$, $$N'C \cap Q'B = U$$, $$CP' \cap BM' = T$$ thẳng hàng, hay $$V \in d$$, hay $$M'N', P'Q', d$$ đồng quy. Chứng minh tương tự $$M'N', R'S', d$$ đồng quy.

Vậy $$M'N', P'Q', R'S', d$$ đồng quy.

Trở lại bài toán.

![Hình 3](/public/epsilon/so-10/figures/fig14-03.svg)

Với $$M', N', P', Q', R', S'$$ định nghĩa như trong bổ đề 2.

Theo bổ đề 2: $$M'N', P'Q', R'S', d$$ đồng quy.

Theo bổ đề 1: $$(XMN), (XPQ), (XRS), (O)$$ có một điểm chung khác $$X$$.

---

### 2.2. Lời giải 2

Ta phát biểu và chứng minh bổ đề sau:

**Bổ đề 3.** Cho tứ giác $$ABCD$$. Trên $$AB, CD$$ lần lượt lấy $$M, N$$ sao cho $$\frac{AM}{AB} = \frac{DN}{DC}$$. Gọi $$E$$ là giao điểm của $$AB, CD$$. Khi đó $$(EAD), (EBC), (EMN)$$ có một điểm chung khác $$E$$.

![Hình 4. Bổ đề 3](/public/epsilon/so-10/figures/fig14-04.svg)

*Chứng minh.* Gọi $$F$$ là giao điểm thứ hai của $$(EAD)$$ và $$(EBC)$$.

Do $$\angle FAB = 180^\circ - \angle FAE = 180^\circ - \angle FDE = \angle FDC$$, $$\angle FBA = \angle FCD$$ nên $$\triangle FAB \sim \triangle FDC$$. Suy ra $$\frac{FA}{FD} = \frac{AB}{DC} = \frac{AM}{DN}$$. Do đó $$\triangle FAM \sim \triangle FDN$$. Suy ra $$\angle EMF = \angle ENF$$ nên $$ENMF$$ nội tiếp. Vậy $$(EAD), (EBC), (EMN)$$ có điểm chung khác $$E$$.

Trở lại bài toán.

![Hình 5](/public/epsilon/so-10/figures/fig14-05.svg)

$$XM, XN$$ lần lượt cắt $$(XPQ), (O)$$ tại điểm thứ hai là $$M_1, M_2, N_1, N_2$$.

Áp dụng định lý Menelaus cho $$\triangle IMN$$ với $$A, P, B$$ thẳng hàng, ta được $$\frac{AI}{AM} \cdot \frac{PM}{PX} \cdot \frac{BN}{BI} = 1$$. Tương tự $$\frac{DI}{DN} \cdot \frac{QN}{QM} \cdot \frac{CM}{CI} = 1$$. Do đó:

$$\frac{AI}{AM} \cdot \frac{PM}{PX} \cdot \frac{BN}{BI} = \frac{DI}{DN} \cdot \frac{QN}{QM} \cdot \frac{CM}{CI}$$

Đẳng thức này tương đương:

$$\frac{PM \cdot QM}{AM \cdot CM} \cdot \frac{CI}{BI} = \frac{PN \cdot QN}{DN \cdot BN} \cdot \frac{DI}{AI}$$

Mà $$\frac{CI}{BI} = \frac{DI}{AI}$$ (do $$\triangle CBI \sim \triangle DAI$$). Nên $$\frac{PM \cdot QM}{AM \cdot CM} = \frac{PN \cdot QN}{DN \cdot BN}$$. Suy ra $$\frac{MM_1 \cdot MX}{MM_2 \cdot MX} = \frac{NN_1 \cdot NX}{NN_2 \cdot NX}$$. Theo hình vẽ, ta được $$\frac{MM_1}{MM_2} = \frac{NN_1}{NN_2}$$. Theo bổ đề 3, ta được $$(XMN), (XM_1N_1) \equiv (XPQ), (XM_2N_2) \equiv (O)$$ có điểm chung khác $$X$$. Chứng minh tương tự $$(XMN), (XRS), (O)$$ có điểm chung khác $$X$$.

Vậy $$(XMN), (XPQ), (XRS), (O)$$ có điểm chung khác $$X$$.

---

### 2.3. Lời giải 3

Ta phát biểu và chứng minh bổ đề sau:

**Bổ đề 4.** Cho tứ giác $$ABCD$$ nội tiếp đường tròn $$(O)$$. Một đường thẳng lần lượt cắt $$AC, BD, AB, CD$$ tại $$M, N, P, Q$$. Khi đó tồn tại duy nhất điểm $$T$$ sao cho $$TM \cdot TN = TP \cdot TQ = P_{T/(O)}$$.

![Hình 6. Bổ đề 4](/public/epsilon/so-10/figures/fig14-06.svg)

*Chứng minh.* Gọi $$T$$ là điểm mà $$TM \cdot TN = P_{T/(O)}$$, $$U$$ là điểm mà $$TP \cdot TU = P_{T/(O)}$$. Khi đó $$T, U$$ là duy nhất.

$$V$$ là giao điểm của $$BN, CU$$. $$E, F$$ lần lượt là giao điểm thứ hai của $$TB, TC$$ với $$(O)$$.

Do $$TM \cdot TN = TP \cdot TU = P_{T/(O)} = TB \cdot TE = TC \cdot TF$$ nên các tứ giác $$BEMN, CFPU$$ nội tiếp. Hơn nữa, nếu gọi $$G$$ là giao điểm của $$EM, FP$$ và áp dụng định lý Pascal đảo cho lục giác $$BACFGE$$ với $$BA \cap FG = P$$, $$AC \cap GE = M$$, $$CF \cap EB = T$$ thẳng hàng và $$A, B, C, E, F \in (O)$$, ta được $$G \in (O)$$. Từ đó, ta có biến đổi góc sau:

$$\angle BVC = 180^\circ - (\angle VNU + \angle VUN) = 180^\circ - (\angle GEB + \angle GFC) = \frac{360^\circ - \widehat{GB} - \widehat{GC}}{2} = \frac{\widehat{BC}}{2}$$

Suy ra $$V \in (O)$$. Do đó $$V \equiv D, U \equiv Q$$. Vậy tồn tại duy nhất điểm $$T$$ sao cho $$TM \cdot TN = TP \cdot TQ = P_{T/(O)}$$.

Trở lại bài toán.

![Hình 7](/public/epsilon/so-10/figures/fig14-07.svg)

Gọi $$Y$$ là giao điểm thứ hai của $$TX$$ và $$(O)$$. Theo bổ đề 4, tồn tại duy nhất điểm $$T$$ sao cho $$TM \cdot TN = TP \cdot TQ = P_{T/(O)} = TX \cdot TY$$. Suy ra các tứ giác $$MNYX, PQXY$$ nội tiếp. Do đó $$(XMN), (XPQ), (O)$$ đồng trục. Chứng minh tương tự $$(XMN), (XRS), (O)$$ có điểm chung khác $$X$$.

Vậy $$(XMN), (XPQ), (XRS), (O)$$ có điểm chung khác $$X$$.

---

## 3. Các tính chất khác

Gọi $$Y$$ là điểm chung khác $$X$$ của $$(XMN), (XPQ), (XRS), (O)$$.

**Tính chất 1.** Gọi $$I$$ là giao điểm của $$AC, BD$$. $$(IMN)$$ lần lượt cắt $$(IAB), (ICD), (IAD), (IBC)$$ tại $$E, F, G, H$$. Khi đó $$(XEF), (XGH)$$ qua $$Y$$.

![Hình 8. Tính chất 1](/public/epsilon/so-10/figures/fig14-08.svg)

*Chứng minh.* Phép nghịch đảo cực $$I$$, phương tích $$k \neq 0$$ biến $$A, B, C, D, M, N, E, F, X$$ thành $$A', B', C', D', M', N', E', F', X'$$. Khi đó $$AC, BD, (IAB), (ICD), (IMN)$$ biến thành $$A'C', B'D', A'B', C'D', M'N'$$. Suy ra $$M'N'$$ lần lượt cắt $$A'C', B'D', A'B', C'D'$$ tại $$M', N', E', F'$$. Mà $$A', B', C', D', X'$$ đồng viên. Nên theo bài toán 1, $$(A'B'C'D'), (X'M'N'), (X'E'F')$$ có điểm chung khác $$X'$$. Do đó $$(O), (XMN), (XEF)$$ có điểm chung khác $$X$$, hay $$(XEF)$$ qua $$Y$$. Chứng minh tương tự $$(XGH)$$ qua $$Y$$.

*Chú ý 1.* Ta có kết quả tương tự với $$J, K$$ lần lượt là giao điểm của $$AB$$ và $$CD$$, $$AD$$ và $$BC$$. Khi $$d$$ qua một trong ba điểm $$I, J, K$$, kết quả chỉ còn đúng với hai điểm còn lại.

**Tính chất 2.** Giả sử $$d$$ qua $$I$$ và lần lượt cắt tiếp tuyến tại $$A, C, B, D$$ của $$(O)$$ tại $$T, U, V, W$$. Khi đó đường tròn qua $$X$$ và tiếp xúc $$d$$ tại $$I$$, $$(XTU), (XVW)$$ qua $$Y$$.

![Hình 9. Tính chất 2](/public/epsilon/so-10/figures/fig14-09.svg)

*Chứng minh.* Đường tròn qua $$X$$ và tiếp xúc $$d$$ tại $$I$$ qua $$Y$$ chỉ là trường hợp đặc biệt của $$(XMN)$$ qua $$Y$$. Thật vậy, khi $$d$$ qua $$I$$ thì $$M \equiv N \equiv I$$, $$(XMN)$$ suy biến thành đường tròn qua $$X$$ và tiếp xúc $$d$$ tại $$I$$. Ta chỉ chứng minh $$(XTU), (XVW)$$ qua $$Y$$.

Kí hiệu $$ZZ$$ là tiếp tuyến tại $$Z$$ của $$(O)$$.

Gọi $$I_1, T_1, U_1$$ lần lượt là giao điểm thứ hai của $$XI, XT, XU$$ với $$(O)$$.

Áp dụng định lý Pascal cho lục giác $$U_1XI_1CCA$$ nội tiếp $$(O)$$, ta được $$U_1X \cap CC = U$$, $$XI_1 \cap CA = I$$, $$I_1C \cap U_1A = U'$$ thẳng hàng, hay $$U' \in d$$. Chứng minh tương tự $$I_1A \cap T_1C = T' \in d$$.

Áp dụng định lý Pascal cho lục giác $$U_1AI_1I_1CT_1$$ nội tiếp $$(O)$$, ta được $$U_1A \cap I_1C = U'$$, $$AI_1 \cap CT_1 = T'$$, $$I_1I_1 \cap U_1T_1 = L$$ thẳng hàng, hay $$L \in U'T' = d$$. Do đó $$I_1I_1, U_1T_1, d$$ đồng quy tại $$L$$. Từ đó, áp dụng bổ đề 1 cho $$X \in (O)$$ và $$T, U, I, I \in d$$, ta được đường tròn qua $$X$$ và tiếp xúc $$d$$ tại $$I$$, $$(XTU), (O)$$ có điểm chung khác $$X$$, hay $$(XTU)$$ qua $$Y$$. Chứng minh tương tự $$(XVW)$$ qua $$Y$$.

*Chú ý 2.* Ta có kết quả tương tự với $$J, K$$.

Tính chất 2 được mở rộng cho lục giác như sau.

**Tính chất 3.** Cho lục giác $$ABCDEF$$ nội tiếp $$(O)$$ có $$AD, BE, CF$$ đồng quy tại $$I$$. Một đường thẳng $$d$$ qua $$I$$, lần lượt cắt $$AB, DE, BC, EF, CD, FA$$ tại $$M, N, P, Q, R, S$$. Khi đó với mọi điểm $$X$$ nằm trên $$(O)$$, đường tròn qua $$X$$ tiếp xúc với $$d$$ tại $$I$$, $$(XMN), (XPQ), (XRS), (O)$$ có một điểm chung khác $$X$$.

![Hình 10. Tính chất 3](/public/epsilon/so-10/figures/fig14-10.svg)

*Chứng minh.* Áp dụng định lý Pascal cho lục giác $$M_1XI_1BAD$$, ta được $$M_1X \cap AB = M$$, $$XI_1 \cap AD = I$$, $$I_1B \cap DM_1 = M'$$ thẳng hàng, hay $$M' \in d$$. Chứng minh tương tự, ta được $$I_1D \cap BN_1 = N' \in d$$.

Áp dụng định lý Pascal cho lục giác $$BI_1I_1DM_1N_1$$, ta được $$BI_1 \cap DM_1 = M'$$, $$I_1I_1 \cap M_1N_1 = L$$, $$I_1D \cap N_1B = N'$$, hay $$L \in M'N' = d$$. Do đó $$M_1N_1, I_1I_1, d$$ đồng quy tại $$L$$. Từ đó, áp dụng bổ đề 1 cho $$X \in (O)$$ và $$M, N, I, I \in d$$, ta được đường tròn qua $$X$$ và tiếp xúc $$d$$ tại $$I$$, $$(XMN), (O)$$ có điểm chung khác $$X$$. Chứng minh tương tự đường tròn qua $$X$$ và tiếp xúc $$d$$ tại $$I$$, $$(XPQ), (XRS)$$ có điểm chung khác $$X$$. Ta đi đến kết luận bài toán!

*Chú ý 3.* Tính chất 2 có thể được mở rộng cho $$2n$$-giác nội tiếp đường tròn có các đường chéo đồng quy theo cách tương tự.

---

## 4. Ứng dụng

**Bài toán 2.** Cho ngũ giác $$ABCDE$$ nội tiếp $$(O)$$. Một đường thẳng $$d$$ cắt $$AC, BD, AB, CD$$ tại $$M, N, P, Q$$. $$(EMN)$$ lần lượt cắt $$AC, BD$$ tại điểm thứ hai là $$M', N'$$. $$(EPQ)$$ lần lượt cắt $$AB, CD$$ tại điểm thứ hai là $$P', Q'$$. Chứng minh rằng $$M', N', P', Q'$$ thẳng hàng.

![Hình 11. Bài toán 2](/public/epsilon/so-10/figures/fig14-11.svg)

*Chứng minh.* Áp dụng bài toán 1 cho tứ giác $$ABCD$$ nội tiếp $$(O)$$ và đường thẳng $$d$$ lần lượt cắt $$AC, BD, AB, CD$$ tại $$M, N, P, Q$$, ta được $$(EMN), (EPQ), (O)$$ có điểm chung khác $$F \neq E$$.

Áp dụng bài toán 1 cho tứ giác $$MNN'M'$$ nội tiếp và đường thẳng $$AB$$ lần lượt cắt $$MM', NN', MN, M'N'$$ tại $$A, B, P, P_1$$, ta được $$(EAB) \equiv (O), (EPP_1), (MNN'M')$$ có điểm chung khác $$E$$. Suy ra $$F \in (EPP_1)$$. Do đó $$P_1 \equiv P'$$ là giao điểm thứ hai của $$AB, (PEF)$$, hay $$M', N', P'$$ thẳng hàng. Chứng minh tương tự $$M', N', Q'$$ thẳng hàng. Vậy $$M', N', P', Q'$$ thẳng hàng.

**Bài toán 3.** Cho $$\triangle ABC$$ nội tiếp $$(O)$$. Một đường tròn $$(O_A)$$ lần lượt tiếp xúc với $$AB, AC$$ tại $$D, E$$ và tiếp xúc trong với $$(O)$$ tại $$F$$. $$DE$$ lần lượt cắt $$BC$$ và tiếp tuyến tại $$A$$ của $$(O)$$ tại $$G, H$$. Chứng minh rằng $$(FGH)$$ tiếp xúc với $$(O)$$, $$BC$$ và tiếp tuyến tại $$A$$ của $$(O)$$.

![Hình 12. Bài toán 3](/public/epsilon/so-10/figures/fig14-12.svg)

*Chứng minh.* Áp dụng bài toán 1 cho tứ giác $$AABC$$ nội tiếp $$(O)$$ và đường thẳng $$DE$$ lần lượt cắt $$AB, AC, BC, AA$$ tại $$D, E, G, H$$, ta được với mọi điểm $$X$$ nằm trên $$(O)$$, $$(XDE), (XGH), (O)$$ có điểm chung $$Y \neq X$$.

Khi $$(XDE)$$ tiếp xúc với $$(O)$$ tại $$F$$ thì $$X \equiv Y \equiv F$$. Suy ra $$(FGH)$$ tiếp xúc với $$(O)$$ tại $$F$$.

Áp dụng bài toán 2 cho tứ giác $$AABC$$ nội tiếp $$(O)$$ và đường thẳng $$d$$ lần lượt cắt $$AB, AC, BC, AA$$ tại $$D_1, E_1, G_1, H_1$$, ta được $$D_2, E_2, G_2, H_2$$ thẳng hàng, trong đó $$D_2, E_2, G_2, H_2$$ lần lượt là giao điểm thứ hai của $$(FD_1E_1)$$ với $$AB, AC$$; $$(FG_1H_1)$$ với $$BC, AA$$.

Khi $$(FD_1E_1)$$ lần lượt tiếp xúc với $$AB, AC$$ tại $$D, E$$ thì $$D_1 \equiv D_2 \equiv D, E_1 \equiv E_2 \equiv E$$. Suy ra $$G_1 \equiv G_2 \equiv G, H_1 \equiv H_2 \equiv H$$. Do đó $$(FGH)$$ lần lượt tiếp xúc với $$BC, AA$$ tại $$G, H$$.

**Bài toán 4.** Cho tứ giác $$ABCD$$ nội tiếp $$(O)$$. Một đường tròn $$(O_A)$$ lần lượt tiếp xúc với $$AC, BD$$ tại $$E, F$$ và tiếp xúc trong với $$(O)$$ tại $$G$$. Gọi $$I$$ là giao điểm của $$AC, BD$$. $$(IEF)$$ lần lượt cắt $$(IAB), (ICD)$$ tại điểm thứ hai là $$H, K$$. Chứng minh rằng $$(GHK)$$ tiếp xúc với $$(O), (IAB), (ICD)$$.

*Chứng minh.* Ta phát biểu và chứng minh bổ đề sau.

**Bổ đề 5.** Cho ngũ giác $$ABCDE$$ nội tiếp $$(O)$$. Gọi $$I$$ là giao điểm của $$AC, BD$$. Trên $$AC, BD$$ lần lượt lấy $$M, N$$ rồi vẽ đường tròn $$(IMN)$$ lần lượt cắt $$(IAB), (ICD)$$ tại $$P, Q$$. $$(EMN)$$ lần lượt cắt $$AC, BD$$ tại điểm thứ hai là $$M', N'$$. $$(EPQ)$$ lần lượt cắt $$(IAB), (ICD)$$ tại điểm thứ hai là $$P', Q'$$. Khi đó $$M', N', P', Q'$$ đồng viên.

*Chứng minh bổ đề:* Qua phép nghịch đảo cực $$I$$, phương tích $$k \neq 0$$, ta nhận được cấu hình bài toán 2.

![Hình 13. Bài toán 4](/public/epsilon/so-10/figures/fig14-13.svg)

Trở lại bài toán.

Áp dụng tính chất 1 cho tứ giác $$ABCD$$ nội tiếp $$(O)$$ và đường thẳng $$EF$$ lần lượt cắt $$AC, BD$$ tại $$E, F$$ và $$(IEF)$$ lần lượt cắt $$(IAB), (ICD)$$ tại điểm thứ hai là $$H, K$$, ta được với mọi điểm $$X$$ nằm trên $$(O)$$, $$(XEF), (XHK), (O)$$ có điểm chung $$Y \neq X$$.

Khi $$(XMN)$$ tiếp xúc với $$(O)$$ tại $$G$$ thì $$X \equiv Y \equiv G$$. Suy ra $$(GHK)$$ tiếp xúc với $$(O)$$ tại $$G$$.

Áp dụng bổ đề cho tứ giác $$ABCD$$ nội tiếp $$(O)$$ và đường thẳng $$E_1F_1$$ lần lượt cắt $$AC, BD$$ tại $$E_1, F_1$$ và $$(IE_1F_1)$$ lần lượt cắt $$(IAB), (ICD)$$ tại điểm thứ hai là $$H_1, K_1$$, ta được $$E_2, F_2, H_2, K_2$$ đồng viên, trong đó $$E_2, F_2, H_2, K_2$$ lần lượt là giao điểm thứ hai của $$(GE_1F_1)$$ với $$AC, BD$$; $$(GH_1K_1)$$ với $$AB, CD$$.

Khi $$(GE_1F_1)$$ lần lượt tiếp xúc với $$AC, BD$$ tại $$E, F$$ thì $$E_1 \equiv E_2 \equiv E, F_1 \equiv F_2 \equiv F$$. Suy ra $$H_1 \equiv H_2 \equiv H, K_1 \equiv K_2 \equiv K$$. Do đó $$(GHK)$$ lần lượt tiếp xúc với $$(IAB), (ICD)$$ tại $$H, K$$.

**Bài toán 5.** Cho tứ giác $$ABCD$$ nội tiếp $$(O)$$. Gọi $$I$$ là giao điểm của $$AC, BD$$. Một đường thẳng $$d$$ qua $$I$$ lần lượt cắt $$(IAB), (ICD)$$ tại $$E, F$$. Chứng minh rằng dây cung $$XY$$ của $$(O)$$ song song với $$d$$ khi và chỉ khi tứ giác $$XYFE$$ nội tiếp.

![Hình 14. Bài toán 5](/public/epsilon/so-10/figures/fig14-14.svg)

*Chứng minh.* Phép nghịch đảo cực $$I$$, phương tích $$k \neq 0$$, biến $$A, B, C, D, E, F, X, Y$$ thành $$A', B', C', D', E', F', X', Y'$$. Khi đó $$AC, BD, (IAB), (ICD), d, XY$$ lần lượt biến thành $$A'C', B'D', A'B', C'D', d, (IX'Y')$$ và $$A', B', C', D', X', Y'$$ đồng viên.

- *Chiều thuận.* Giả sử dây cung $$XY$$ của $$(O)$$ song song với $$d$$. Suy ra $$(IX'Y')$$ tiếp xúc với $$d$$ tại $$I$$.  
  Áp dụng tính chất 2 cho tứ giác $$A'B'C'D'$$ nội tiếp và đường thẳng $$d$$ qua $$I$$, lần lượt cắt $$A'B', C'D'$$ tại $$E', F'$$, ta được đường tròn qua $$X'$$ và tiếp xúc với $$d$$ tại $$I$$, $$(X'E'F'), (A'B'C'D')$$ có điểm chung khác $$X'$$. Suy ra $$Y' \in (X'E'F')$$. Do đó $$XYFE$$ nội tiếp.
- *Chiều nghịch.* Giả sử $$XYFE$$ nội tiếp.  
  Vẽ dây cung $$XZ \parallel d$$. Theo chiều thuận, $$XZFE$$ nội tiếp. Suy ra $$Z \equiv Y$$, hay $$XY \parallel d$$.

**Bài toán 6.** Cho lục giác $$ABCDEF$$ nội tiếp $$(O)$$ có $$AD, BE, CF$$ đồng quy tại $$I$$. Một đường thẳng $$d$$ qua $$I$$, lần lượt cắt tiếp tuyến tại $$A, D, B, E, C, F$$ của $$(O)$$ tại $$M, N, P, Q, R, S$$. Khi đó với mọi điểm $$X$$ nằm trên $$(O)$$ thì $$(XMN), (XPQ), (XRS), (O)$$ có một điểm chung khác $$X$$.

![Hình 15. Bài toán 6](/public/epsilon/so-10/figures/fig14-15.svg)

*Chứng minh.* Áp dụng tính chất 2 cho tứ giác $$ACDF$$ và đường thẳng $$d$$ qua $$I$$ cắt $$AA, DD$$ tại $$M, N$$, ta được đường tròn qua $$X$$ và tiếp xúc $$d$$ tại $$I$$, $$(XMN), (O)$$ có điểm chung khác $$X$$. Chứng minh tương tự đường tròn qua $$X$$ và tiếp xúc $$d$$ tại $$I$$, $$(XPQ), (XRS)$$ có điểm chung khác $$X$$. Ta đi đến kết luận bài toán!

Tổng quát của bài toán 1 đó là bổ đề Poncelet mở rộng (tham khảo [1]). Sử dụng bổ đề 4, ta có một lời giải cho nó. Ta cũng có thể tổng quát tính chất 1, 2, 3 và bài toán 1, 5 theo cách tương tự. Một khía cạnh khác, các bài toán 2, 3, 4 đều có lời giải ngắn gọn hơn, tác giả xin dành cho bạn đọc. Nhưng với cách tiếp cận thông qua bài toán 1 và một số tính chất khác trong cấu hình của nó, ta thấy được mối liên quan giữa các bài toán trên.

---

## Tài liệu

1. Trần Minh Ngọc, *Bổ đề Poncelet mở rộng và ứng dụng*, Geometry Blog — https://tranminhngocctlhp.wordpress.com/
2. Nguyễn Văn Linh, *Ứng dụng của tỉ số phương tích*, Euclidean Geometry Blog — https://nguyenvanlinh.wordpress.com/
3. Lachlan, *"Coaxal Circles"*, Ch. 13 in *An Elementary Treatise on Modern Pure Geometry*. London: Macmillan, pp. 199–217, 1893.

Email: `tranminhngoc.ctlhp@gmail.com`
