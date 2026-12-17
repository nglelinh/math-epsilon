---
layout: epsilon_article
issue_slug: "so-14"
slug: "13-mot-so-bo-de-huu-dung-tiep-can-loi-giai-trong-cac-bai-toan-hinh-hoc"
section: "Hình học"
title: "Một số bổ đề hữu dụng tiếp cận lời giải trong các bài toán hình học"
author: "Lê Viết Ân"
pages: "134–163"
year: 2018
lang: vi
permalink: /epsilon/so-14/mot-so-bo-de-huu-dung-tiep-can-loi-giai-trong-cac-bai-toan-hinh-hoc/
---

## Giới thiệu

Bài viết giới thiệu một số bổ đề hình học hữu ích giúp tiếp cận và đơn giản hóa lời giải các bài toán hình học trong các kỳ thi học sinh giỏi, cùng với các hệ quả, ví dụ minh họa và bài tập tự luyện.

## 1. Bổ đề 1. Định lý Reim

**Bổ đề 1.** Cho hai đường tròn $$(O_1)$$ và $$(O_2)$$ cắt nhau tại $$A$$ và $$B$$. Một đường thẳng đi qua $$A$$ cắt $$(O_1)$$ và $$(O_2)$$ thứ tự tại $$A_1$$ và $$A_2$$; một đường thẳng đi qua $$B$$ cắt $$(O_1)$$ và $$(O_2)$$ thứ tự tại $$B_1$$ và $$B_2$$. Khi đó $$A_1 B_1 \parallel A_2 B_2$$.

![Định lý Reim](/public/epsilon/so-14/figures/fig13-1.svg)

*Chứng minh.* Xét trường hợp như hình vẽ trên:

$$\widehat{A_1 B_1 B} = 180^\circ - \widehat{A_1 A B} = \widehat{A_2 A B} = 180^\circ - \widehat{A_2 B_2 B}$$

(do $$ABB_1 A_1$$ và $$ABB_2 A_2$$ nội tiếp). Suy ra $$\widehat{A_1 B_1 B} + \widehat{A_2 B_2 B} = 180^\circ$$, do đó $$A_1 B_1 \parallel A_2 B_2$$. Các trường hợp cấu hình khác chứng minh tương tự.

*Nhận xét.* Bổ đề 1 vẫn đúng trong các trường hợp suy biến khi các điểm trùng nhau (khi đó cạnh nối hai điểm trùng nhau được hiểu là tiếp tuyến tại điểm đó, hoặc hai đường tròn $$(O_1), (O_2)$$ tiếp xúc nhau).

Điều ngược lại cũng đúng (**định lý Reim đảo**): *Cho bốn điểm $$A, B, A_1, B_1$$ cùng nằm trên đường tròn $$(O_1)$$. Trên các đường thẳng $$AA_1, BB_1$$ lấy các điểm $$A_2, B_2$$ tương ứng sao cho $$A_1 B_1 \parallel A_2 B_2$$ thì tồn tại đường tròn $$(O_2)$$ đi qua bốn điểm $$A, B, A_2, B_2$$.*

Từ định lý Reim thuận và đảo ta có hai hệ quả quan trọng:

**Hệ quả 1.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. Một đường tròn $$(O')$$ đi qua các đỉnh $$B$$ và $$C$$ lần lượt cắt các đường thẳng $$AB$$ và $$AC$$ tại $$B'$$ và $$C'$$ khác $$A$$. Đường thẳng $$t$$ đi qua đỉnh $$A$$. Khi đó $$t$$ tiếp xúc với $$(O)$$ khi và chỉ khi $$t \parallel B'C'$$.

**Hệ quả 2.** Cho tam giác $$ABC$$. Các điểm $$B'$$ và $$C'$$ lần lượt nằm trên các đường thẳng $$AB$$ và $$AC$$ và khác các đỉnh của tam giác. Khi đó hai đường tròn ngoại tiếp các tam giác $$ABC$$ và $$AB'C'$$ tiếp xúc nhau (tại $$A$$) khi và chỉ khi $$BC \parallel B'C'$$.

**Ví dụ 1 (P1, IMO 2018).** Cho $$\Gamma$$ là đường tròn ngoại tiếp của tam giác nhọn $$ABC$$. Các điểm $$D$$ và $$E$$ lần lượt được chọn trên các đoạn thẳng $$AB$$ và $$AC$$ sao cho $$AD = AE$$. Các đường trung trực của $$BD$$ và $$CE$$ lần lượt cắt các cung nhỏ $$AB$$ và $$AC$$ của $$\Gamma$$ tại các điểm $$F$$ và $$G$$. Chứng minh rằng $$DE$$ và $$FG$$ song song với nhau.

![Ví dụ 1 - IMO 2018](/public/epsilon/so-14/figures/fig13-2.svg)

*Lời giải.* Gọi $$H, K$$ lần lượt là giao điểm thứ hai của các đường thẳng $$FD$$ và $$GE$$ với đường tròn $$\Gamma$$. Dễ thấy $$\Delta FBD \sim \Delta AHD$$ (g.g). Kết hợp với $$FB = FD$$ suy ra $$AH = AD$$. Tương tự, $$AK = AE$$. Do đó $$AH = AD = AE = AK$$, suy ra bốn điểm $$D, E, H, K$$ cùng thuộc đường tròn $$\odot(A; AD)$$. Áp dụng Bổ đề 1 cho hai đường tròn $$\odot(A; AD)$$ và $$\Gamma$$ cắt nhau tại $$H, K$$ với hai cát tuyến $$\overline{HDF}$$ và $$\overline{KEG}$$, ta được $$DE \parallel FG$$.

**Ví dụ 2 (P4, IMO 2015).** Cho tam giác $$ABC$$ nội tiếp đường tròn $$\Omega$$ tâm $$O$$. Đường tròn $$\Gamma$$ tâm $$A$$ cắt đoạn thẳng $$BC$$ tại các điểm $$D$$ và $$E$$ sao cho $$B, D, E, C$$ đôi một phân biệt và nằm trên đường thẳng $$BC$$ theo đúng thứ tự đó. Gọi $$F$$ và $$G$$ là các giao điểm của $$\Gamma$$ và $$\Omega$$, sao cho $$A, F, B, C, G$$ nằm trên $$\Omega$$ theo thứ tự đó. Gọi $$K$$ là giao điểm thứ hai của đường tròn ngoại tiếp tam giác $$BDF$$ và đoạn thẳng $$AB$$; $$L$$ là giao điểm thứ hai của đường tròn ngoại tiếp tam giác $$CGE$$ và đoạn $$CA$$. Giả sử các đường thẳng $$FK$$ và $$GL$$ phân biệt và cắt nhau tại điểm $$X$$. Chứng minh rằng $$X$$ nằm trên đường thẳng $$AO$$.

*Lời giải.* Giả sử các đường thẳng $$FD, GE, FK, GL$$ cắt lại $$\Omega$$ tại các điểm $$P, Q, Y, Z$$.
Áp dụng Bổ đề 1 cho $$\Gamma$$ và $$\Omega$$ cắt nhau tại $$F, G$$ với hai cát tuyến $$\overline{FDP}$$ và $$\overline{GEQ}$$, ta có $$PQ \parallel DE \equiv BC$$, do đó:

$$BQ = CP. \qquad (1)$$

Áp dụng Bổ đề 1 cho $$\odot(BDF)$$ và $$\Omega$$ cắt nhau tại $$B, F$$ với hai cát tuyến $$\overline{BDC}$$ và $$\overline{FKY}$$, ta có:

$$DK \parallel CY. \qquad (2)$$

Áp dụng Bổ đề 1 cho $$\odot(BDF)$$ và $$\Omega$$ với hai cát tuyến $$\overline{BKA}$$ và $$\overline{FDP}$$, ta có:

$$KD \parallel AP. \qquad (3)$$

Từ (2) và (3) suy ra $$YC \parallel AP$$, do đó $$AY = CP$$ (4). Tương tự, $$AZ = BQ$$ (5). Từ (1), (4) và (5) suy ra $$AY = AZ$$, nên $$AO \perp YZ$$. Mặt khác $$YZ \parallel FG$$ nên $$FGYZ$$ là hình thang cân. Suy ra giao điểm $$X$$ của hai đường chéo $$FK$$ và $$GL$$ nằm trên trục đối xứng của hình thang cân (chính là đường thẳng $$AO$$).

**Ví dụ 3 (P3, IMO 2013).** Đường tròn bàng tiếp góc $$A$$ của tam giác $$ABC$$ tiếp xúc với cạnh $$BC$$ tại $$A_1$$. Điểm $$B_1$$ trên $$CA$$ và điểm $$C_1$$ trên $$AB$$ được định nghĩa tương tự bởi đường tròn bàng tiếp góc $$B$$ và góc $$C$$. Giả sử tâm đường tròn ngoại tiếp tam giác $$A_1 B_2 C_1$$ (tức $$\Delta A_1 B_1 C_1$$) nằm trên đường tròn ngoại tiếp tam giác $$ABC$$. Chứng minh rằng $$ABC$$ là tam giác vuông.

*Lời giải.* Gọi $$I_a, I_b, I_c$$ là tâm các đường tròn bàng tiếp góc $$A, B, C$$; $$M_a, M_b, M_c$$ thứ tự là trung điểm của $$I_b I_c, I_c I_a, I_a I_b$$. Khi đó $$A, B, C$$ là chân các đường cao của $$\Delta I_a I_b I_c$$, và sáu điểm $$A, B, C, M_a, M_b, M_c$$ cùng nằm trên đường tròn Euler của $$\Delta I_a I_b I_c$$.

Ta có $$\widehat{BAC} = \widehat{BM_a C}$$ nên $$\widehat{BM_a C_1} = \widehat{CM_a B_1}$$. Lại có $$\widehat{M_a B C_1} = \widehat{M_a B A} = \widehat{M_a C A} = \widehat{M_a C B_1}$$ và $$M_a B = M_a C$$ nên $$\Delta M_a B C_1 = \Delta M_a C B_1$$, suy ra $$M_a B_1 = M_a C_1$$. Tương tự $$M_b C_1 = M_b A_1$$ và $$M_c A_1 = M_c B_1$$. Do đó giao điểm của các trung trực của $$B_1 C_1, C_1 A_1, A_1 B_1$$ với $$(ABC)$$ chính là một trong các điểm $$M_a, M_b, M_c$$. Không mất tính tổng quát, giả sử $$M_a$$ là tâm ngoại tiếp $$\Delta A_1 B_1 C_1$$. Khi đó $$M_a M_c \perp A_1 B_1$$; mà $$M_a M_c \parallel AC$$ và $$I_b B \perp CA$$ nên

$$A_1 B_1 \parallel I_b B. \qquad (6)$$

Gọi $$O$$ là tâm ngoại tiếp $$\Delta I_a I_b I_c$$. Vì bốn điểm $$I_b, I_c, B, C$$ nằm trên đường tròn đường kính $$I_b I_c$$ nên $$OI_a \perp BC$$, suy ra $$I_a, A, O$$ thẳng hàng. Do đó bốn điểm $$C, B_1, A_1, O$$ cùng nằm trên đường tròn đường kính $$OC$$. Kết hợp (6) và định lý Reim đảo, bốn điểm $$I_b, B, C, O$$ cùng nằm trên một đường tròn, suy ra $$O$$ nằm trên đường tròn đường kính $$I_b I_c$$, hay $$\widehat{I_b O I_c} = 90^\circ$$. Vì $$OI_b \perp CA, OI_c \perp AB$$ nên $$\widehat{BAC} = \widehat{I_b O I_c} = 90^\circ$$.

**Ví dụ 4 (P3, IMO 2015).** Cho tam giác nhọn $$ABC$$ với $$AB > AC$$. Ký hiệu $$\Gamma$$ là đường tròn ngoại tiếp, $$H$$ là trực tâm, $$F$$ là chân đường cao hạ từ $$A$$, và $$M$$ là trung điểm $$BC$$. Gọi $$Q$$ là điểm trên $$\Gamma$$ sao cho $$\widehat{HQA} = 90^\circ$$, và $$K$$ là điểm trên $$\Gamma$$ sao cho $$\widehat{HKQ} = 90^\circ$$. Giả sử $$A, B, C, K, Q$$ đôi một phân biệt và nằm trên $$\Gamma$$ theo đúng thứ tự đó. Chứng minh rằng đường tròn ngoại tiếp các tam giác $$KHQ$$ và $$FKM$$ tiếp xúc nhau.

![Ví dụ 4 - IMO 2015](/public/epsilon/so-14/figures/fig13-3.svg)

*Lời giải.* Kẻ đường kính $$AA'$$ của $$\Gamma$$ thì $$BHCA'$$ là hình bình hành, suy ra $$M$$ là trung điểm $$HA'$$. Do $$\widehat{AQA'} = 90^\circ = \widehat{AQH}$$ nên $$Q, H, M, A'$$ thẳng hàng. Đường thẳng $$AH$$ cắt lại $$\Gamma$$ tại $$H'$$ thì $$\widehat{AHA'} = 90^\circ$$. Gọi $$D = QK \cap A'H'$$, từ $$\widehat{HKD} = \widehat{DH'H} = 90^\circ$$ suy ra tứ giác $$DKHH'$$ nội tiếp đường tròn $$(N)$$ đường kính $$DH$$ ($$N$$ là trung điểm $$DH$$). Vì $$BC \parallel A'D$$ và $$BC$$ đi qua trung điểm $$M$$ của $$HA'$$ nên $$BC$$ đi qua trung điểm $$N$$ của $$HD$$, hay $$N \in BC$$.

Áp dụng Bổ đề 1 dạng suy biến cho $$\odot(HKQ)$$ và $$\odot(HKD)$$ với hai cát tuyến $$\overline{HHD}$$ và $$\overline{KQD}$$, ta có $$QH \parallel DD$$ (tiếp tuyến của $$(N)$$ tại $$D$$), suy ra $$ND \perp QH \equiv QA'$$ tại $$H$$. Từ đó $$NK^2 = ND^2 = \overline{NF} \cdot \overline{NM}$$, chứng tỏ $$NK$$ tiếp xúc với $$(FKM)$$. Lại vì $$NH \perp QH$$ nên $$NH$$ tiếp xúc với đường tròn đường kính $$QH$$ (chính là $$(HKQ)$$), suy ra $$\widehat{NKH} = \widehat{NHK} = \widehat{HQK}$$, nên $$NK$$ cũng tiếp xúc với $$(HKQ)$$. Vậy $$(KHQ)$$ và $$(FKM)$$ tiếp xúc nhau tại $$K$$.

## 2. Bổ đề 2. Bổ đề góc thứ nhất

**Bổ đề 2.** Cho tam giác $$ABC$$ và điểm $$P$$ nằm trong tam giác sao cho $$\widehat{ABP} = \widehat{ACP}$$. Dựng hình bình hành $$PBQC$$. Khi đó $$\widehat{QAB} = \widehat{CAP}$$.

![Bổ đề 2](/public/epsilon/so-14/figures/fig13-4.svg)

*Chứng minh.*
- *Cách 1:* Dựng hình bình hành $$APBR$$. Dễ thấy $$ACQR$$ là hình bình hành và $$\Delta PAC = \Delta BRQ$$ (c.c.c). Do đó $$\widehat{PCA} = \widehat{BQR}$$. Chú ý $$\widehat{PBA} = \widehat{BAR}$$ (so le trong), suy ra $$\widehat{BQR} = \widehat{PCA} = \widehat{PBA} = \widehat{BAR}$$. Vậy tứ giác $$AQBR$$ nội tiếp, suy ra $$\widehat{PAB} = \widehat{ABR} = \widehat{AQR} = \widehat{QAC}$$.
- *Cách 2 (đối xứng tâm):* Gọi $$M$$ là trung điểm $$BC$$, dựng hình bình hành $$ABA'C$$, kẻ qua $$P$$ các đường song song với $$AB, AC$$ cắt $$AB, AC, A'B$$ tại $$E, F, G$$. Ta có $$\Delta PBE \sim \Delta PCF$$ nên $$\frac{EP}{EA} = \frac{EP}{FP} = \frac{EB}{FC} = \frac{GP}{GA'}$$, suy ra $$\Delta PEA \sim \Delta PGA'$$ (c.g.c) và $$\widehat{PAE} = \widehat{PA'G}$$. Phép đối xứng tâm $$M$$ biến $$A, B, C, P \mapsto A', C, B, Q$$ nên $$\widehat{QAC} = \widehat{PA'B}$$, từ đó $$\widehat{PAB} = \widehat{QAC}$$.
- *Cách 3 (vị tự/đồng dạng):* Gọi $$B' = BP \cap AC, C' = CP \cap AB$$ thì $$\Delta ABC \sim \Delta AB'C'$$. Dựng $$P'$$ sao cho $$\Delta ABC \cup \{P\} \sim \Delta AB'C' \cup \{P'\}$$. Khi đó $$B'P'CP$$ là hình bình hành nên $$\Delta ABC \cup \{P; Q\} \sim \Delta AB'C' \cup \{P'; P\}$$, suy ra $$\widehat{QAC} = \widehat{P'AC'} = \widehat{PAB}$$.
- *Cách 4 (định lý sin):* Áp dụng định lý sin cho $$\Delta ABP, \Delta ACP$$ và $$\Delta ABQ, \Delta ACQ$$ với $$PB = QC, PC = QB$$ thu được $$\frac{\sin \widehat{PAB}}{\sin \widehat{PAC}} = \frac{\sin \widehat{QAC}}{\sin \widehat{QAB}}$$. Kết hợp $$\widehat{PAB} + \widehat{PAC} = \widehat{QAC} + \widehat{QAB}$$ suy ra $$\widehat{PAB} = \widehat{QAC}$$.

*Nhận xét.* Bổ đề 2 vẫn đúng khi $$P$$ nằm phía trong góc $$BAC$$ chứ không nhất thiết nằm trong tam giác $$ABC$$.

**Ví dụ 5 (P5, ELMO 2012).** Cho $$ABC$$ là tam giác nhọn với $$AB < AC$$, $$D$$ và $$E$$ là các điểm trên cạnh $$BC$$ sao cho $$BD = CE$$ và $$D$$ nằm giữa $$B$$ và $$E$$. Giả sử điểm $$P$$ nằm bên trong tam giác $$ABC$$ sao cho $$PD \parallel AE$$ và $$\widehat{PAB} = \widehat{EAC}$$. Chứng minh rằng $$\widehat{PBA} = \widehat{PCA}$$.

*Lời giải.* Dựng hình bình hành $$BPCQ$$. Từ $$BD = CE$$ suy ra $$QE \parallel PD \parallel AE$$, nên $$A, E, Q$$ thẳng hàng. Áp dụng Bổ đề 2, từ $$\widehat{PAB} = \widehat{EAC} = \widehat{QAC}$$ suy ra $$\widehat{PBA} = \widehat{PCA}$$.

**Ví dụ 6 (IMOSL G2, 2012).** Cho $$ABCD$$ là tứ giác nội tiếp có hai đường chéo $$AC$$ và $$BD$$ cắt nhau tại $$E$$. Các đường thẳng $$AD$$ và $$BC$$ kéo dài về phía $$A$$ và $$B$$ cắt nhau tại $$F$$. Cho $$G$$ là điểm sao cho $$ECGD$$ là hình bình hành, và $$H$$ là đối xứng của $$E$$ qua $$AD$$. Chứng minh rằng $$D, H, F, G$$ đồng viên.

*Hướng dẫn.* Từ $$\widehat{FCE} = \widehat{FDE}$$, áp dụng Bổ đề 2 ta có $$\widehat{CFG} = \widehat{DFE} = \widehat{DFH}$$. Tứ giác $$DGFH$$ nội tiếp khi và chỉ khi $$\widehat{DGH} + \widehat{DHF} = 180^\circ$$. Do $$\widehat{FHG} = \widehat{FED}$$ và $$\widehat{FEB} + \widehat{FED} = 180^\circ$$, bài toán quy về $$\widehat{FEB} = \widehat{FGD}$$, hay $$\Delta FEB \sim \Delta FGD$$, tức cần chứng minh $$\widehat{FBE} = \widehat{FDG}$$. Điều này đúng vì $$ABCD$$ nội tiếp và $$DG \parallel AC$$ nên $$\widehat{FBE} = \widehat{FBD} = \widehat{FAC} = \widehat{FDG}$$.

**Ví dụ 7 (IMOSL G4, 2009).** Cho tứ giác nội tiếp $$ABCD$$ có các đường chéo $$AC$$ và $$BD$$ cắt nhau tại $$E$$, các đường thẳng $$AD$$ và $$BC$$ cắt nhau tại $$F$$. Gọi $$G$$ và $$H$$ theo thứ tự là trung điểm của $$AB$$ và $$CD$$. Chứng minh rằng $$EF$$ là tiếp tuyến tại $$E$$ của đường tròn đi qua $$E, G, H$$.

*Lời giải.* Dựng các hình bình hành $$AEBM$$ và $$CEDN$$. Khi đó $$G, H$$ lần lượt là trung điểm $$EM, FN$$ (tức $$EM$$ và $$EN$$), suy ra $$GH \parallel MN$$ và $$\widehat{EHG} = \widehat{ENM}$$ (8). Áp dụng Bổ đề 2 cho $$\Delta FAB$$ (với $$\widehat{FAE} = \widehat{FBE}$$) và $$\Delta FCD$$ (với $$\widehat{FCE} = \widehat{FDE}$$), suy ra $$\widehat{MFA} = \widehat{EFB} = \widehat{EFC} = \widehat{NFD}$$, nên $$A, M, N$$ thẳng hàng. Dễ thấy $$\Delta EAB \cup \{M; E; G\} \sim \Delta FCD \cup \{E; H; N\}$$, suy ra $$\widehat{FEG} = \widehat{FNH}$$ (9). Từ (8) và (9) suy ra $$\widehat{FEG} = \widehat{EFG}$$, tức $$EF$$ tiếp xúc với $$(EFG)$$ (hay $$(EGH)$$).

**Ví dụ 8 (Đài Loan TST 2014).** Cho tam giác $$ABC$$ và điểm $$P$$ nằm trong tam giác. Các đường thẳng $$AP, BP, CP$$ cắt lại đường tròn ngoại tiếp tam giác $$ABC$$ tại $$T, S, R$$. Cho $$U$$ là điểm trên đoạn $$PT$$. Đường thẳng qua $$U$$ song song với $$AB$$ cắt $$CR$$ tại $$W$$, đường thẳng qua $$U$$ song song với $$AC$$ cắt $$BS$$ tại $$V$$. Các đường thẳng qua $$B$$ song song với $$CP$$ và qua $$C$$ song song với $$BP$$ cắt nhau tại $$Q$$. Giả sử $$RS \parallel VW$$, chứng minh rằng $$\widehat{CAP} = \widehat{BAQ}$$.

*Hướng dẫn.* Gọi $$E = BP \cap AC, F = CP \cap AB$$. Theo Bổ đề 2, bài toán quy về chứng minh $$B, C, E, F$$ đồng viên. Theo định lý Thales, $$\frac{\overline{PV}}{\overline{PE}} = \frac{\overline{PU}}{\overline{PA}} = \frac{\overline{PW}}{\overline{PF}}$$ nên $$VW \parallel EF$$, suy ra $$RS \parallel VW \parallel EF$$. Tứ giác $$BCSR$$ nội tiếp và $$EF \parallel RS$$ nên theo định lý Reim đảo, tứ giác $$BCEF$$ nội tiếp.

## 3. Bổ đề 3. Định lý Koutras

**Bổ đề 3 (Định lý Koutras).** Cho tam giác $$ABC$$ và đoạn thẳng $$MN$$. Gọi $$M_1, N_1$$ lần lượt là hình chiếu của $$M, N$$ lên $$AB$$; $$M_2, N_2$$ lần lượt là hình chiếu của $$M, N$$ lên $$AC$$. Khi đó $$MN \perp BC$$ khi và chỉ khi

$$\frac{\overline{AB}}{\overline{M_2 N_2}} = \frac{\overline{AC}}{\overline{M_1 N_1}}.$$

![Định lý Koutras](/public/epsilon/so-14/figures/fig13-5.svg)

*Chứng minh.* Đường thẳng qua $$M$$ song song với $$AB, AC$$ cắt $$NN_1, NN_2$$ tương ứng tại $$H, K$$ và cắt $$BC$$ tại $$P, Q$$. Gọi $$(I), (J)$$ là đường tròn ngoại tiếp các tam giác $$HPN, KQN$$. Vì $$\Delta ABC$$ và $$\Delta MPQ$$ có các cặp cạnh tương ứng song song hoặc trùng nhau nên tồn tại phép vị tự hoặc tịnh tiến biến tam giác này thành tam giác kia, suy ra

$$\frac{\overline{AB}}{\overline{MP}} = \frac{\overline{AC}}{\overline{MQ}}. \qquad (10)$$

Mặt khác, $$\overline{MH} = \overline{M_1 N_1}$$ và $$\overline{MK} = \overline{M_2 N_2}$$ (11), đồng thời $$I, J$$ là trung điểm $$NP, NQ$$ nên $$IJ \parallel PQ \equiv BC$$ (12). Vậy:

$$\frac{\overline{AB}}{\overline{M_2 N_2}} = \frac{\overline{AC}}{\overline{M_1 N_1}} \iff \overline{MH}\cdot\overline{MP} = \overline{MK}\cdot\overline{MQ} \iff \mathcal{P}_{M/(I)} = \mathcal{P}_{M/(J)} \iff MN \text{ là trục đẳng phương của } (I), (J) \iff MN \perp IJ \iff MN \perp BC.$$

**Ví dụ 9 (Định lý Brahmagupta).** Đường thẳng nối giao điểm của hai đường chéo vuông góc trong tứ giác nội tiếp đường tròn với trung điểm một cạnh bên thì vuông góc với cạnh bên đối diện.

![Định lý Brahmagupta](/public/epsilon/so-14/figures/fig13-6.svg)

*Lời giải.* Xét tứ giác nội tiếp $$ABCD$$ có $$AC \perp BD$$ tại $$E$$, $$M$$ là trung điểm $$AB$$. Ta cần chứng minh $$ME \perp BC$$. Gọi $$H, K$$ lần lượt là hình chiếu vuông góc của $$M$$ lên $$AE, BE$$; khi đó $$H, K$$ là trung điểm $$AE, BE$$. Vì $$ABCD$$ nội tiếp nên

$$\overline{EA}\cdot\overline{EC} = \overline{EB}\cdot\overline{ED} \implies \frac{\overline{EH}}{\overline{EK}} = \frac{\overline{EA}}{\overline{EB}} = \frac{\overline{ED}}{\overline{EC}}.$$

Theo Bổ đề 3 cho tam giác $$EBC$$ và đoạn $$ME$$, suy ra $$ME \perp BC$$.

**Ví dụ 10.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. Chứng minh rằng đường đối song ứng với đỉnh $$A$$ của tam giác vuông góc với $$AO$$.

*Hướng dẫn.* Cho $$\ell$$ là đường đối song ứng với đỉnh $$A$$, cắt $$CA, AB$$ tại $$E, F$$. Khi đó $$B, C, E, F$$ đồng viên; phần tiếp theo chứng minh tương tự Ví dụ 9 bằng Bổ đề 3.

**Ví dụ 11.** Cho hai đường thẳng $$x$$ và $$x'$$ không song song. Các điểm phân biệt $$A, B, C$$ thuộc $$x$$ và $$A', B', C'$$ thuộc $$x'$$. Gọi $$a, b, c$$ là các đường thẳng lần lượt qua $$A, B, C$$ và vuông góc với $$x$$; $$a', b', c'$$ lần lượt qua $$A', B', C'$$ và vuông góc với $$x'$$. Gọi $$M = a \cap a', N = b \cap b', P = c \cap c'$$. Chứng minh rằng $$M, N, P$$ thẳng hàng khi và chỉ khi $$\frac{\overline{AB}}{\overline{AC}} = \frac{\overline{A'B'}}{\overline{A'C'}}$$.

*Lời giải.* Gọi $$Q = x \cap x'$$. Tồn tại cặp điểm $$D \in x, D' \in x'$$ sao cho $$D \neq D'$$ và $$DD' \perp MN$$. Áp dụng Bổ đề 3 từ $$MN \perp DD'$$ suy ra $$\frac{\overline{AB}}{\overline{QD'}} = \frac{\overline{A'B'}}{\overline{QD}}$$ (13). Do đó:

$$M, N, P \text{ thẳng hàng} \iff PM \perp DD' \iff \frac{\overline{AC}}{\overline{QD'}} = \frac{\overline{A'C'}}{\overline{QD}} \iff \frac{\overline{AB}}{\overline{AC}} = \frac{\overline{A'B'}}{\overline{A'C'}}.$$

**Ví dụ 12 (P5, IMO 1985).** Một đường tròn tâm $$O$$ đi qua các đỉnh $$A$$ và $$C$$ của tam giác $$ABC$$ và cắt $$AB, BC$$ lần lượt tại các điểm thứ hai $$K$$ và $$N$$. Gọi $$M$$ là giao điểm khác $$B$$ của $$(ABC)$$ và $$(KBN)$$. Chứng minh rằng $$\widehat{OMB} = 90^\circ$$.

*Lời giải.* Ta có $$BM, KN, AC$$ đồng quy tại tâm đẳng phương $$P$$ của ba đường tròn $$(O), \odot(ABC), \odot(BKN)$$. Gọi $$BB'$$ là đường kính của $$\odot(ABC)$$ và $$L = BB' \cap KN$$. Theo tính chất điểm Miquel của tứ giác toàn phần $$ACNKBF$$ (tức $$ACNKBP$$), $$M \in \odot(CNP)$$. Theo Ví dụ 10 (tính chất đường đối song), $$BB' \perp KN$$ tại $$L$$ nên $$\widehat{B'LN} = 90^\circ = \widehat{B'CN}$$, suy ra $$B', C, N, L$$ đồng viên. Do đó:

$$\overline{BL}\cdot\overline{BB'} = \overline{BC}\cdot\overline{BN} = \overline{BP}\cdot\overline{BM},$$

suy ra $$B', L, M, P$$ đồng viên, hay $$B'M \perp BP$$. Ta chỉ cần chứng minh $$B'O \perp BP$$. Gọi $$O'$$ là tâm $$\odot(ABC)$$; $$G, H$$ là trung điểm $$AC, CN$$; $$R, S$$ là hình chiếu của $$B, B'$$ lên $$AC$$. Khi đó $$\overline{RS} = 2\overline{HS}$$ (14) và $$\overline{NC} = 2\overline{GC}$$ (15). Áp dụng Bổ đề 3 với $$BB' \perp PN$$ có $$\frac{\overline{RS}}{\overline{NC}} = \frac{\overline{BC}}{\overline{PC}}$$. Kết hợp (14) và (15) suy ra $$\frac{\overline{HS}}{\overline{GC}} = \frac{\overline{BC}}{\overline{PC}}$$. Theo Bổ đề 3, suy ra $$B'O \perp BP$$.

**Ví dụ 13 (IMOSL G5, 2005).** Cho tam giác nhọn $$ABC$$ với $$AB \neq AC$$, $$H$$ là trực tâm và $$M$$ là trung điểm $$BC$$. Các điểm $$D \in AB, E \in AC$$ sao cho $$AE = AD$$ và $$D, H, E$$ thẳng hàng. Chứng minh rằng $$HM$$ vuông góc với dây cung chung của $$(ABC)$$ và $$(ADE)$$.

*Lời giải.* Gọi $$(O), (K)$$ là đường tròn ngoại tiếp $$\Delta ABC, \Delta ADE$$; $$G$$ là giao điểm thứ hai của $$(O)$$ và $$(K)$$. Vì $$OK \perp AG$$, ta cần chứng minh $$HM \parallel OK$$. Gọi $$O_1, K_1, M_1, H_1$$ là hình chiếu của $$O, K, M, H$$ lên $$AB$$; $$O_2, K_2, M_2, H_2$$ là hình chiếu lên $$AC$$. Ta có $$\overline{O_1 K_1} = \frac{\overline{CE}}{2}$$ và $$\overline{O_2 K_2} = \frac{\overline{BD}}{2}$$, suy ra $$\frac{\overline{O_1 K_1}}{\overline{O_2 K_2}} = \frac{\overline{CE}}{\overline{BD}}$$ (16).

Mặt khác, $$\Delta ECH \sim \Delta DBH$$ nên $$\widehat{EHC} = \widehat{DHB}$$; kết hợp $$D, H, E$$ thẳng hàng, $$HE$$ và $$HD$$ là phân giác trong của $$\Delta H_1 CH$$ và $$\Delta H_2 BH$$ (17), và hai tam giác $$H_1 CH, H_2 BH$$ đồng dạng ngược hướng (18). Từ (17) và (18) suy ra

$$\frac{\overline{CE}}{\overline{BD}} = \frac{\overline{CH_1}}{\overline{BH_2}} = \frac{2\overline{M_1 H_1}}{2\overline{M_2 H_2}} = \frac{\overline{M_1 H_1}}{\overline{M_2 H_2}}. \qquad (19)$$

Từ (16) và (19) theo Bổ đề 3 (nhận xét mở rộng) suy ra $$MH \parallel OK$$, tức $$MH \perp AG$$.

**Ví dụ 14 (Định lý "Bướm đơn").** Cho tứ giác $$ABCD$$ nội tiếp đường tròn $$(O)$$ có hai đường chéo $$AC$$ và $$BD$$ cắt nhau tại $$E$$. Đường thẳng qua $$E$$ vuông góc với $$OE$$ cắt $$AD, BC$$ thứ tự tại $$P$$ và $$Q$$. Chứng minh rằng $$EP = EQ$$.

![Định lý Bướm đơn](/public/epsilon/so-14/figures/fig13-7.svg)

*Lời giải.* Gọi $$M, N$$ thứ tự là trung điểm $$AD, BC$$; $$H, K$$ là hình chiếu của $$E$$ lên $$AD, BD$$ (tức $$AD, BC$$); $$F = AD \cap BC$$. Vì $$OE \perp PQ$$ nên áp dụng Bổ đề 3 cho $$\Delta FAB$$ (hay $$\Delta FCD$$), ta có

$$\frac{\overline{MH}}{\overline{KN}} = \frac{\overline{FQ}}{\overline{FP}}. \qquad (20)$$

Vì $$\Delta EAD \sim \Delta EBC$$ nên $$\Delta EAD \cup \{H; M\} \sim \Delta EBC \cup \{K; N\}$$, suy ra

$$\frac{\overline{EH}}{\overline{EK}} = \frac{\overline{MH}}{\overline{KN}}. \qquad (21)$$

Từ (20) và (21) suy ra $$EH \cdot FP = EK \cdot FQ$$, tức diện tích hai tam giác $$EFP$$ và $$EFQ$$ bằng nhau, do đó $$E$$ là trung điểm $$PQ$$.

## 4. Bổ đề 4. Bổ đề góc thứ hai

**Bổ đề 4.** Cho tam giác $$ABC$$ và các điểm $$P \in AB, Q \in AC$$. Đường tròn ngoại tiếp các tam giác $$ABQ$$ và $$ACP$$ cắt nhau tại $$D$$ khác $$A$$. Gọi $$M, N$$ lần lượt là trung điểm của $$BC$$ và $$PQ$$. Khi đó:

$$(AB, NM) \equiv (AC, AD) \pmod{\pi}.$$

![Bổ đề 4](/public/epsilon/so-14/figures/fig13-8.svg)

*Chứng minh.* Gọi $$G$$ là trung điểm $$BD$$. Dễ thấy $$(PB, PD) \equiv (CQ, CD) \pmod{\pi}$$ và $$(BP, BD) \equiv (QC, QD) \pmod{\pi}$$, suy ra $$\Delta DBP$$ và $$\Delta DQC$$ đồng dạng cùng hướng (22). Từ đó:

$$\frac{DB}{DQ} = \frac{BP}{QC} = \frac{2GN}{2GM} = \frac{GN}{GM}, \quad (\overrightarrow{GM}, \overrightarrow{GN}) \equiv (\overrightarrow{QC}, \overrightarrow{BP}) \equiv (\overrightarrow{DQ}, \overrightarrow{DB}) \pmod{2\pi}.$$

Suy ra $$\Delta GMN$$ và $$\Delta DQB$$ đồng dạng cùng hướng, dẫn đến

$$(MN, AB) \equiv (NM, NG) \equiv (BQ, BD) \equiv (AC, AD) \pmod{\pi}.$$

**Ví dụ 15 (P2, Balkan MO 2009).** Cho tam giác $$ABC$$, các điểm $$M$$ và $$N$$ lần lượt nằm trên các cạnh $$AB$$ và $$AC$$ sao cho $$MN \parallel BC$$. Gọi $$P$$ là giao điểm của $$BN$$ và $$CM$$. Đường tròn ngoại tiếp các tam giác $$BMP$$ và $$CNP$$ cắt nhau tại hai điểm phân biệt $$P$$ và $$Q$$. Chứng minh rằng $$\widehat{BAQ} = \widehat{CAP}$$.

*Lời giải.* Dễ thấy $$Q$$ là điểm Miquel của tứ giác toàn phần $$AMPNBC$$, do đó $$Q$$ là giao điểm của bốn đường tròn $$(ABN), (ACM), (BPM), (CPN)$$. Gọi $$D = AP \cap BC$$ và $$E = AP \cap MN$$ ($$D, E$$ là trung điểm $$BC, MN$$). Áp dụng Bổ đề 4, ta có $$\widehat{BAQ} = \widehat{EAC} = \widehat{PAC}$$.

**Ví dụ 16.** Cho tam giác $$ABC$$. Các điểm $$E$$ và $$F$$ theo thứ tự nằm trên các tia $$CA$$ và $$BA$$ sao cho $$BF = CE$$. Gọi $$M$$ và $$N$$ theo thứ tự là trung điểm của $$BC$$ và $$EF$$. Chứng minh rằng $$MN$$ song song với phân giác trong góc $$A$$ của tam giác $$ABC$$.

*Lời giải.* Gọi $$G = CF \cap BE$$, $$K = MN \cap AC$$ và $$D$$ là điểm Miquel của tứ giác $$AFGEBC$$. Theo Bổ đề 4, $$\widehat{BAD} = \widehat{MKC}$$ (23). Dễ thấy $$\Delta DBF \sim \Delta DEC$$, mà $$BF = CE$$ nên $$DB = DE$$, suy ra $$AD$$ là phân giác góc $$\widehat{BAE}$$, tức $$\widehat{BAD} = \widehat{BAC}$$? (tức $$\widehat{BAD} = \widehat{DAC}$$). Từ (23) suy ra $$\widehat{MKC} = \widehat{DAC}$$, do đó $$MN \parallel AD$$.

**Ví dụ 17.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. Điểm $$D$$ nằm trên $$AO$$ khác $$A$$. Đường tròn ngoại tiếp các tam giác $$ABD, ACD$$ theo thứ tự cắt $$AB, AC$$ tại $$E, F$$ (cắt $$AC, AB$$). Chứng minh rằng trung điểm của $$EF$$ cách đều hai đỉnh $$B$$ và $$C$$.

![Ví dụ 17](/public/epsilon/so-14/figures/fig13-9.svg)

*Lời giải.* Gọi $$M, N$$ lần lượt là trung điểm $$BC, EF$$; $$H$$ là hình chiếu của $$A$$ lên $$BC$$. Áp dụng Bổ đề 4 với chú ý $$AH$$ và $$AO$$ đẳng giác qua $$\widehat{BAC}$$:

$$(MN, AB) \equiv (AC, AD) \equiv (AC, AO) \equiv (AH, AB) \pmod{\pi}.$$

Suy ra $$MN \parallel AH \perp BC$$, do đó $$MN$$ là trung trực của $$BC$$ nên $$NB = NC$$.

**Ví dụ 18.** Cho tam giác không cân $$ABC$$ nội tiếp đường tròn $$\Gamma$$, và đường tròn nội tiếp tâm $$I$$ tiếp xúc với các cạnh $$BC, CA, AB$$ theo thứ tự tại $$D, E, F$$. Tia $$AI$$ cắt $$\Gamma$$ tại $$L$$, và đường thẳng $$EF$$ cắt $$BC$$ tại $$G$$. Các đường tròn ngoại tiếp của các tam giác $$GBE$$ và $$GCF$$ cắt nhau tại $$K$$ khác $$G$$. Giả sử đường tròn ngoại tiếp tam giác $$DKL$$ cắt lại các đường thẳng $$BC$$ và $$AL$$ thứ tự tại $$P$$ và $$Q$$. Chứng minh rằng đường thẳng $$PQ$$ chia đôi các đoạn thẳng $$AG, BE$$ và $$CF$$.

*Lời giải.* Gọi $$H, M, N$$ lần lượt là trung điểm của $$AG, BE, CF$$ thì $$H, M, N$$ cùng nằm trên đường thẳng Gauss của tứ giác $$BCEF$$. Gọi $$P, Q$$ là giao điểm của đường thẳng $$\overline{HMN}$$ với $$BC$$ và $$AL$$; ta chứng minh năm điểm $$D, K, L, P, Q$$ đồng viên.

Gọi $$S$$ là giao điểm khác $$A$$ của $$(AEF)$$ và $$\Gamma$$ (điểm Miquel của tứ giác toàn phần $$BCEFAG$$), suy ra $$S \in (CEG)$$. Áp dụng Bổ đề 4:

$$(PQ, PD) \equiv (HM, GC) \equiv (CA, CS) \pmod{\pi}. \qquad (25)$$

Phép vị tự quay $$\mathbb{S}_1$$ biến $$\Delta SBF$$ thành $$\Delta SCE$$; với $$BF = BD, CE = CD$$ suy ra $$\frac{SB}{SC} = \frac{BD}{CD}$$, nên $$SD$$ đi qua điểm chính giữa $$L$$ của cung $$BC$$ không chứa $$A$$. Do đó:

$$(CA, CS) \equiv (LA, LS) \equiv (LQ, LD) \pmod{\pi}. \qquad (26)$$

Từ (25) và (26) suy ra $$D, L, P, Q$$ đồng viên (27).

Gọi $$R = AL \cap EF$$ thì $$R$$ (tức trung điểm) giúp ta có $$RM \parallel AB, RN \parallel AC$$ với $$RM = \frac{BF}{2}, RN = \frac{CE}{2}$$, suy ra $$RQ$$ là phân giác $$\Delta RMN$$ và $$\frac{QM}{QN} = \frac{DB}{DC}$$ (28). Gọi $$J = BE \cap CF$$, $$K$$ là điểm Miquel của tứ giác toàn phần $$BCEFGJ$$ nên $$K \in (IMN)$$ và tồn tại phép vị tự quay $$\mathbb{S}_3$$ biến $$\Delta KBC$$ thành $$\Delta KMN$$ (29). Từ (28) và (29), $$\mathbb{S}_3$$ biến $$D \mapsto Q$$, suy ra $$(DP, DK) \equiv (QP, QK) \pmod{\pi}$$, tức $$D, K, P, Q$$ đồng viên (30). Từ (27) và (30) suy ra năm điểm $$D, K, L, P, Q$$ đồng viên.

## 5. Bài tập

**Bài toán 1 (IMOSL G1, 2015).** Cho tam giác nhọn $$ABC$$ với trực tâm $$H$$. Lấy điểm $$G$$ sao cho tứ giác $$ABGH$$ là hình bình hành. Gọi $$I$$ là điểm trên đường thẳng $$GH$$ sao cho $$AC$$ chia đôi $$HI$$. Giả sử đường thẳng $$AC$$ cắt đường tròn ngoại tiếp tam giác $$GCI$$ tại $$C$$ và $$J$$. Chứng minh rằng $$IJ = AH$$.

**Bài toán 2 (P2, AMPO 2017).** Cho tam giác $$ABC$$ với $$AB < AC$$. Gọi $$D$$ là giao điểm thứ hai của phân giác trong góc $$BAC$$ và đường tròn ngoại tiếp tam giác $$ABC$$. Gọi $$Z$$ là giao điểm của trung trực của $$AC$$ với phân giác ngoài góc $$BAC$$. Chứng minh rằng trung điểm đoạn thẳng $$AB$$ nằm trên đường tròn ngoại tiếp tam giác $$ADZ$$.

**Bài toán 3 (P1, Advanced, IGO 2018).** Hai đường tròn $$\omega_1, \omega_2$$ cắt nhau tại $$A$$ và $$B$$. Gọi $$PQ$$ là một tiếp tuyến chung của hai đường tròn với $$P \in \omega_1, Q \in \omega_2$$. Một điểm $$X$$ bất kỳ nằm trên $$\omega_1$$. Đường thẳng $$AX$$ cắt $$\omega_2$$ tại điểm thứ hai $$Y$$. Điểm $$Y' \neq Y$$ nằm trên $$\omega_2$$ sao cho $$QY = QY'$$. Đường thẳng $$Y'B$$ cắt $$\omega_1$$ tại điểm thứ hai $$X'$$. Chứng minh rằng $$PX = PX'$$.

**Bài toán 4 (P4, Iranian TST 2018).** Cho tam giác $$ABC$$ ($$\widehat{A} \neq 90^\circ$$), $$BE, CF$$ là các đường cao. Phân giác góc $$A$$ cắt $$EF, BC$$ lần lượt tại $$M, N$$. Cho $$P$$ là một điểm sao cho $$MP \perp EF$$ và $$NP \perp BC$$. Chứng minh rằng $$AP$$ đi qua trung điểm của $$BC$$.

**Bài toán 5 (P3, USAMO 2005).** Cho $$ABC$$ là tam giác nhọn, $$P$$ và $$Q$$ là hai điểm nằm trên cạnh $$BC$$. Lấy điểm $$C_1$$ sao cho tứ giác lồi $$APBC_1$$ nội tiếp, $$QC_1 \parallel CA$$ và $$C_1, Q_1$$ nằm cùng phía so với $$AB$$. Lấy điểm $$B_1$$ sao cho tứ giác lồi $$APCB_1$$ nội tiếp, $$QB_1 \parallel BA$$ và $$B_1, Q_1$$ nằm cùng phía so với $$AC$$. Chứng minh rằng các điểm $$B_1, C_1, P, Q$$ cùng nằm trên một đường tròn.

**Bổ đề 5 (P3, China TST 2018).** Cho đường tròn $$\omega$$ tiếp xúc với các cạnh $$AB, AC$$ của tam giác $$ABC$$ lần lượt tại $$D, E$$, sao cho $$D \neq B, E \neq C$$ và $$BD + CE < BC$$. Các điểm $$F, G$$ nằm trên cạnh $$BC$$ sao cho $$BF = BD$$ và $$CG = CE$$. Các đường thẳng $$DG$$ và $$EF$$ cắt nhau tại $$K$$. Điểm $$L$$ nằm trên cung nhỏ $$DE$$ của $$\omega$$ sao cho tiếp tuyến của $$\omega$$ tại $$L$$ song song với $$BC$$. Chứng minh rằng tâm đường tròn nội tiếp của tam giác $$ABC$$ nằm trên đường thẳng $$KL$$.

**Bài toán 6 (P5, China TST 2018).** Cho tam giác $$ABC$$ với $$\widehat{BAC} > 90^\circ$$, $$O$$ là tâm đường tròn ngoại tiếp và $$\omega$$ là đường tròn ngoại tiếp tam giác. Tiếp tuyến của $$\omega$$ tại $$A$$ cắt tiếp tuyến của $$\omega$$ tại $$B$$ và $$C$$ lần lượt tại $$P$$ và $$Q$$. Gọi $$E, F$$ lần lượt là chân đường cao kẻ từ $$P, Q$$ đến $$BC$$. $$F, G$$ là hai điểm nằm trên đoạn $$PQ$$ khác $$A$$ sao cho $$A, F, B, E$$ và $$A, G, C, D$$ là các bộ điểm đồng viên. Gọi $$M$$ là trung điểm của $$DE$$. Chứng minh rằng $$DF, OM, EG$$ đồng quy.

**Bài toán 7 (P3, Intermediate, IGO 2015).** Trong tam giác $$ABC$$, $$M, N, P$$ theo thứ tự là trung điểm của các cạnh $$BC, CA, AB$$. Dựng các nửa đường tròn đường kính $$AB, AC$$ ra bên ngoài tam giác $$ABC$$. $$MK, MN$$ (tức $$MP, MN$$) cắt các nửa đường tròn thứ tự tại $$X, Y$$. Tiếp tuyến của các nửa đường tròn tại $$X, Y$$ cắt nhau tại $$Z$$. Chứng minh rằng $$AZ \perp BC$$.

**Bài toán 8 (Bài O286, Mathematical Reflections).** Cho tam giác $$ABC$$ với trực tâm $$H$$. Gọi $$HM$$ là đường trung tuyến và $$HS$$ là đường đối trung của tam giác $$BHC$$. Gọi $$P$$ là hình chiếu vuông góc của $$A$$ trên $$HS$$. Chứng minh rằng đường tròn ngoại tiếp các tam giác $$MPS$$ và $$ABC$$ tiếp xúc với nhau.

**Bài toán 9 (P4, IMO 2013).** Cho tam giác nhọn $$ABC$$ với trực tâm $$H$$, $$W$$ là một điểm tùy ý nằm trên cạnh $$BC$$ ($$W$$ nằm giữa $$B$$ và $$C$$). Các điểm $$M$$ và $$N$$ lần lượt là chân đường vuông góc hạ từ các đỉnh $$B$$ và $$C$$. Ký hiệu $$\omega_1$$ là đường tròn ngoại tiếp tam giác $$BWN$$, và gọi $$X$$ là điểm trên $$\omega_1$$ sao cho $$WX$$ là đường kính của $$\omega_1$$. Tương tự ký hiệu $$\omega_2$$ là đường tròn ngoại tiếp tam giác $$CWM$$, và gọi $$Y$$ là điểm trên $$\omega_2$$ sao cho $$WY$$ là đường kính của $$\omega_2$$. Chứng minh rằng ba điểm $$X, Y, H$$ thẳng hàng.

**Bài toán 10 (P2, EGMO 2016).** Cho tứ giác nội tiếp $$ABCD$$ có các đường chéo $$AC$$ và $$BD$$ cắt nhau tại $$X$$. Gọi $$C_1, D_1$$ và $$M$$ theo thứ tự là trung điểm của các đoạn thẳng $$CX, DX$$ và $$CD$$. Các đường thẳng $$AD_1$$ và $$BC_1$$ cắt nhau tại $$Y$$, và đường thẳng $$MY$$ cắt các đường chéo $$AC$$ và $$BD$$ thứ tự tại các điểm phân biệt $$E$$ và $$F$$. Chứng minh rằng đường thẳng $$XY$$ tiếp xúc với đường tròn đi qua $$E, F, X$$.

**Bài toán 11 (Việt Nam TST 2006).** Cho tam giác nhọn $$ABC$$ và trực tâm $$H$$. Phân giác ngoài của tam giác $$ABC$$ cắt các cạnh $$AB, AC$$ thứ tự tại $$D$$ và $$E$$. Đường phân giác trong của góc $$BAC$$ cắt đường tròn ngoại tiếp tam giác $$ADE$$ tại $$K$$. Chứng minh rằng $$HK$$ đi qua trung điểm của $$BC$$.

**Bài toán 12.** Cho tam giác cân $$ABC$$ với $$AB = AC$$. $$T$$ là một điểm trong đoạn $$CA$$. Trên tia $$BT$$ lấy điểm $$S$$ sao cho $$BS = BA$$. Gọi $$O, I$$ theo thứ tự là tâm đường tròn ngoại tiếp và tâm đường tròn nội tiếp tam giác $$ABT$$. Chứng minh rằng $$OI \perp CS$$.

**Bài toán 13.** Cho tam giác không cân $$ABC$$ có $$O, I$$ theo thứ tự là tâm đường tròn ngoại tiếp và tâm đường tròn nội tiếp của tam giác. Gọi $$M, N$$ theo thứ tự là đối xứng của các đỉnh $$B, C$$ tương ứng qua $$CI, BI$$. Chứng minh rằng $$OI \perp MN$$.

**Bài toán 14.** Cho tam giác $$ABC$$ không cân tại $$A$$ và nội tiếp đường tròn $$(O)$$. Đường trung tuyến kẻ từ đỉnh $$A$$ của tam giác cắt $$BC$$ tại $$M$$ và $$(O)$$ tại $$G$$ khác $$A$$. Gọi $$H, K$$ thứ tự là hình chiếu của $$G$$ lên $$AB, AC$$. Gọi $$N$$ và $$P$$ theo thứ tự là trung điểm của $$BK$$ và $$CH$$. Chứng minh rằng $$AG$$ tiếp xúc với đường tròn đi qua $$M, N, P$$.

**Bài toán 15 (P7, USA TSTST 2012).** Cho tam giác $$ABC$$ nội tiếp đường tròn $$\Omega$$. Phân giác trong góc $$A$$ cắt $$BC$$ và $$\Omega$$ thứ tự tại $$D$$ và $$L$$ (khác $$A$$). Gọi $$M$$ là trung điểm cạnh $$BC$$. Đường tròn ngoại tiếp tam giác $$ADM$$ cắt các cạnh $$AB$$ và $$AC$$ thứ tự tại $$Q$$ và $$P$$ khác $$A$$. Gọi $$N$$ là trung điểm của $$PQ$$, và $$H$$ là chân đường vuông góc hạ từ $$N$$ xuống đường thẳng $$ND$$. Chứng minh rằng đường thẳng $$ML$$ tiếp xúc với đường tròn ngoại tiếp tam giác $$HMN$$.

## Tài liệu

1. Jean-Louis Ayme, *Anton Reim*, `http://jl.ayme.pagesperso-orange.fr/Docs/Anton%20Reim.pdf`.
2. Cut-the-Knot, *Reim's Theorem*, `http://www.cut-the-knot.org/m/Geometry/Reim1.shtml`.
3. International Mathematical Olympiad, `https://www.imo-official.org/`.
4. Diễn đàn AoPS, `https://artofproblemsolving.com/community/c6_high_school_olympiads`.
5. Cut-the-Knot, *Stathis Koutras' Theorem*, `http://www.cut-the-knot.org/m/Geometry/StathisKoutras.shtml`.
6. Nhóm Facebook *PERU GEOMETRICO*, `https://www.facebook.com/groups/perugeometrico1`.
