---
layout: epsilon_article
issue_slug: "so-10"
slug: "12-ve-mot-de-toan-hay-tren-tap-chi-thtt"
section: "Hình học"
title: "Về một đề toán hay trên tạp chí THTT"
author: "Trần Quang Hùng, Nguyễn Đức Bảo"
pages: "91–106"
year: 2016
lang: vi
permalink: /epsilon/so-10/ve-mot-de-toan-hay-tren-tap-chi-thtt/
---

*Trần Quang Hùng (THPT chuyên KHTN, Hà Nội) & Nguyễn Đức Bảo (THPT chuyên Phan Bội Châu, Nghệ An)*
*Biên tập: Ngô Quang Dương*

> **Tóm tắt:** Bài viết đưa ra cách chứng minh và các phát triển cho bài toán T12/465 của tạp chí Toán học và tuổi trẻ, đồng thời cũng ứng dụng các bài toán đó vào các bài toán khác nhau.

## 1. Một số bài toán mở đầu

Trên báo THTT số 465 [1] có bài toán T12 của thầy Nguyễn Xuân Hùng như sau:

**Bài toán 1.** *Cho tam giác $$ABC$$ cân tại $$A$$ có đường cao $$CD$$. Gọi $$E$$ là trung điểm của $$BD$$, $$M$$ là trung điểm $$CE$$, phân giác của $$\angle BDC$$ cắt $$CE$$ tại $$P$$. Đường tròn tâm $$C$$ bán kính $$CD$$ cắt $$AC$$ tại $$Q$$. Gọi $$K$$ là giao điểm của $$PQ$$ và $$AM$$. Chứng minh rằng tam giác $$CKD$$ vuông.*

![Hình 1](/public/epsilon/so-10/figures/fig12-01.svg)

Đây là bài toán thú vị trên một mô hình không đối xứng. Bài toán được giải trên THTT số 469 [1] bởi tác giả Nguyễn Đức Bảo. Chúng tôi sẽ đưa ra thêm các khai thác và lời giải trên mô hình của bài toán này. Ta xét bài toán sau:

**Bài toán 2.** *Cho tam giác $$ABC$$ cân tại $$A$$ có đường cao $$CD$$. Gọi $$E$$ là trung điểm của $$BD$$, $$M$$ là trung điểm $$CE$$, phân giác của $$\angle BDC$$ cắt $$CE$$ tại $$P$$. Đường tròn tâm $$C$$ bán kính $$CD$$ cắt $$AC$$ tại $$Q$$. Gọi $$K$$ là giao điểm của $$PQ$$ và $$AM$$. $$F$$ là hình chiếu vuông góc của $$D$$ lên $$BC$$.*
*a) Chứng minh rằng tam giác $$CKD$$ vuông.*
*b) Lấy $$S$$ thuộc $$PF$$ sao cho $$ES \parallel AM$$. Chứng minh rằng $$CS = CD$$.*
*c) Chứng minh rằng $$BP$$ và $$ES$$ cắt nhau trên $$(C)$$.*

![Hình 2](/public/epsilon/so-10/figures/fig12-02.svg)

*Lời giải.* a) Gọi $$T$$ là giao của $$DP$$ với đường tròn tâm $$C$$ bán kính $$CD$$. Do $$DT$$ là phân giác $$\angle CDE$$ và $$BD$$ là tiếp tuyến của đường tròn tâm $$(C)$$ nên $$\angle DCT = 2\angle DBT = 90^\circ$$ nên $$CT \perp DC$$. Lại có tam giác $$CDQ$$ cân tại $$C$$ nên ta có biến đổi góc

$$\angle CQT = \angle DQC - 45^\circ = 90^\circ - \frac{\angle DCQ}{2} - 45^\circ = 45^\circ - \frac{90^\circ - \angle BAC}{2} = \frac{\angle BAC}{2},$$

do đó $$QT \perp BC$$. Tam giác $$DEF$$ và tam giác $$TCQ$$ có các cạnh tương ứng song song nên $$DT$$, $$FQ$$ và $$CE$$ đồng quy tại $$P$$. Mặt khác do $$EF \parallel AC$$ nên nếu $$N$$ là đối xứng của $$F$$ qua $$M$$ thì $$N$$ thuộc $$AC$$. Áp dụng định lí Menelaus cho tam giác $$QFN$$ với $$M, K, A$$ thẳng hàng, ta có

$$\frac{KQ}{KF} \cdot \frac{AN}{AQ} \cdot \frac{MF}{MN} = 1 \quad \text{từ đó} \quad \frac{KQ}{KF} = \frac{AQ}{AN}.$$

Gọi $$BQ$$ cắt $$CK$$ tại $$L$$. Áp dụng định lí Menelaus cho tam giác $$QBF$$ với $$L, K, C$$ thẳng hàng thì

$$\frac{LB}{LQ} \cdot \frac{KQ}{KF} \cdot \frac{CF}{CB} = 1,$$

với chú ý $$EF \parallel AC$$ nên $$\frac{CF}{CB} = \frac{AE}{AB}$$ và $$AN = AE$$ ta thu được

$$\frac{LB}{LQ} = \frac{KF}{KQ} \cdot \frac{CB}{CF} = \frac{AN}{AQ} \cdot \frac{AB}{AE} = \frac{AB}{AQ}.$$

Do vậy $$AL$$ là phân giác $$\angle QAB$$ nên $$LB = LC$$. Theo hệ thức lượng trong tam giác vuông thì $$CQ^2 = CD^2 = CF \cdot CB$$ suy ra $$\triangle CQF \sim \triangle CBQ$$ (cạnh - góc - cạnh) nên $$\angle FQC = \angle QBC = \angle LCB$$. Từ đó $$\triangle CFQ \sim \triangle KFC$$ (góc - góc) suy ra $$\angle FKC = \angle FCQ = \angle DBC = \angle FDC$$, vậy $$KCFD$$ là tứ giác nội tiếp hay $$\angle CKD = 90^\circ$$.

b) Lấy $$R$$ đối xứng $$A$$ qua $$M$$, do $$EF \parallel AC$$ và $$AE \parallel CT$$ nên dễ thấy $$R$$ nằm trên $$EF$$ và $$CT$$.

$$\frac{FE}{FK} = \frac{FB}{FR} = \frac{FS}{FC} \implies SB \parallel CK.$$

Từ chứng minh trên ta có $$\triangle KFC \sim \triangle CFQ \sim \triangle CQB$$. Do đó $$\frac{CQ}{KC} = \frac{CB}{CD}$$

$$\frac{KF^2}{KC^2} = \frac{CD^2}{CB^2} = \frac{CF}{CB} = \frac{KF}{KS}.$$

Suy ra $$KC^2 = KF \cdot KS$$ nên $$\angle KSC = \angle KCF = \angle CBS$$. Vậy $$CS^2 = CF \cdot CB = CD^2$$ nên ta kết luận $$CS = CD$$.

c) $$AM$$ cắt $$BC$$ tại $$X$$. Áp dụng định lý Menelaus cho tam giác $$BCE$$ với $$A, M, X$$ thẳng hàng, ta suy ra $$\frac{XB}{XC} = \frac{AB}{AE} = \frac{BC}{CF}$$. Gọi $$TG$$ là đường kính của $$(C, CD)$$. Dễ thấy $$B, P, G$$ thẳng hàng và tam giác $$CGQ$$ cân tại $$C$$ lại có $$CG \parallel AB$$ nên $$QG \parallel BC$$. $$BG$$ cắt $$CA$$ tại $$Y$$.

$$\frac{YQ}{YC} = \frac{QG}{BC} = \frac{CQ}{CA} = \frac{CD}{AC} \implies \frac{QC}{YC} = \frac{CD + AC}{AC} \implies \frac{YC}{AC} = \frac{AC}{CD + AC}.$$

Do vậy $$\frac{YC}{YA} = \frac{CD}{AC}$$. Gọi $$I$$ là trung điểm của $$FQ$$. $$CI$$ cắt $$BQ$$ tại $$Z$$. Áp dụng định lý Menelaus cho tam giác $$QBF$$ với $$Z, I, C$$ thẳng hàng thì $$\frac{ZQ}{ZB} = \frac{CF}{CB}$$. $$CZ$$ cắt $$AB$$ tại $$O$$, áp dụng Menelaus cho tam giác $$AQB$$ với $$O, I, C$$ thẳng hàng thì

$$\frac{OB}{OA} = \frac{CQ}{CA} \cdot \frac{ZB}{ZQ} = \frac{CD}{AC} \cdot \frac{CF}{CB},$$

$$\implies \frac{XB}{XC} \cdot \frac{YC}{YA} \cdot \frac{OA}{OB} = \frac{BC}{CF} \cdot \frac{CD}{AC} \cdot \frac{CD \cdot CF}{AC \cdot CB} = 1.$$

Nên $$AX, BY, CZ$$ đồng quy tại $$J$$. $$CL$$ cắt $$AB$$ tại $$U$$. Dễ thấy $$QU \parallel BC$$ nên $$BUGC$$ là hình bình hành nên $$BG$$ đi qua trung điểm $$W$$ của $$UC$$. Ta chú ý các tam giác đồng dạng và bằng nhau $$\triangle CFQ \sim \triangle CQB = \triangle BUC$$. Mà $$CI, BW$$ là trung tuyến tương ứng của hai tam giác $$CFQ$$ và $$BUC$$ nên $$\angle ICQ = \angle WBC = \angle WGQ \implies$$ tứ giác $$CGQJ$$ nội tiếp. Cùng với

$$\angle KQU = \angle QFC = \angle BQC = \angle QBA + \angle QAB = \angle KCA + \angle QCG = \angle KCG$$

nên tứ giác $$QKCG$$ nội tiếp. Vậy $$C, J, K, Q, G$$ đồng viên. $$BG$$ cắt $$(C, CD)$$ tại $$H$$ khác $$G$$. Ta có $$\angle HSQ = \angle HGQ = \angle SKJ$$. Từ đó $$HS \parallel AM \parallel ES$$ nên $$H$$ thuộc $$ES$$.

Bạn Đỗ Xuân Long lớp 10 Toán, THPT chuyên KHTN đề xuất một lời giải khác cho ý c) như sau:

Qua $$C$$ vẽ $$CL \parallel AB$$, không khó để thấy rằng $$L$$ thuộc $$BP$$ và $$QL \parallel BC$$. Gọi $$QL$$ cắt $$KC$$ ở $$T$$ thì vì tam giác $$DKC$$ vuông tại $$K$$ và ta có $$\angle TKQ = \angle QCB = \angle CQL = \angle CLQ$$ nên $$K$$ thuộc $$AB$$ (tứ giác nội tiếp) suy ra trung điểm $$R$$ của $$BL$$ nằm trên $$(KMF)$$. Gọi $$H$$ là giao điểm của $$BP$$ với $$(C)$$, ta sẽ chứng minh $$E, H, S$$ thẳng hàng. Vì $$HFCL$$ là tứ giác nội tiếp và chú ý rằng $$BS \parallel CK$$ (ở đây ta coi $$S$$ là điểm sao cho $$ES \parallel AM$$ thì theo phần b) ta có $$S$$ thuộc $$(C)$$) nên $$BHFS$$ là tứ giác nội tiếp, do vậy ta quy về chứng minh $$\angle CBH = \angle DKP$$. Sử dụng định lí Pascal đảo cho $$P, M, C$$ thẳng hàng ta có $$AK$$ và $$CH$$ cắt nhau tại $$J$$ thuộc đường tròn $$(KRUFH)$$, suy ra $$\angle JKF = \angle JHF = \angle FLC = \angle CBL$$ và ta có điều phải chứng minh.

![Hình 3](/public/epsilon/so-10/figures/fig12-03.svg)

**Nhận xét.** Cả ba ý của bài toán này thực chất là các bài toán chứng minh cắt nhau trên đường tròn mà hai đường thẳng không xuất phát từ hai điểm nằm trên đường tròn này. Đây là một dạng toán khó đòi hỏi phải dựng thêm các điểm nằm trên đường tròn mà hai đường thẳng đó đi qua.

Như vậy ngoài bài toán 1 là phần a), chúng ta có thể tách riêng các phần b), c) thành các bài toán dưới đây:

**Bài toán 3.** *Cho tam giác $$ABC$$ cân tại $$A$$ có đường cao $$CD$$. Gọi $$E$$ là trung điểm của $$BD$$, $$M$$ là trung điểm $$CE$$, phân giác của $$\angle BDC$$ cắt $$CE$$ tại $$P$$. $$F$$ là hình chiếu của $$D$$ trên $$BC$$. Lấy $$S$$ thuộc $$PF$$ sao cho $$ES \parallel AM$$. Chứng minh rằng $$CS = CD$$.*

![Hình 4](/public/epsilon/so-10/figures/fig12-04.svg)

Cách phát biểu sau của phần c) cũng có trong [3]:

**Bài toán 4.** *Cho tam giác $$ABC$$ cân tại $$A$$ và đường cao $$CD$$. $$E, M$$ là trung điểm của $$BD, CE$$. $$DP$$ là phân giác của tam giác $$CDE$$. $$H$$ thuộc $$BP$$ sao cho $$EH \parallel AM$$. Chứng minh rằng $$CH = CD$$.*

![Hình 5](/public/epsilon/so-10/figures/fig12-05.svg)

Trong [3] có đưa ra một cách tiếp cận khá đơn giản cho bài toán 4 này là dùng phương pháp tọa độ. Tuy nhiên chúng tôi không đưa lời giải này vào vì lời giải tọa độ không đẹp. Cũng như vậy với các bài toán 1 và bài toán 3, chúng tôi cũng có nhận xét rằng phương pháp tọa độ là khá hữu dụng trong việc chứng minh trực tiếp các bài toán này. Nếu so sánh chúng với các lời giải thuần túy hình học mà chúng tôi đã trình bày trong bài toán 2 thì độ phức tạp của lời giải với phương pháp tọa độ giảm đi đáng kể. Những ví dụ này làm cho chúng ta phần nào thấy được những lợi thế rất lớn từ phương pháp tọa độ, tuy nhiên vì tính đẹp mắt của lời giải thì chúng tôi vẫn ưu tiên trình bày các cách tiếp cận thuần túy hình học.

## 2. Một số ứng dụng

Phần này sẽ ứng dụng chủ yếu là các bài toán 1, 3, 4 và cách chứng minh tường minh của ba bài toán này đã có trong bài toán 2.

Khi thay đổi cách phát biểu của bài toán 1, ta thu được bài toán sau:

**Bài toán 5.** *Cho tam giác $$ABC$$ vuông tại $$A$$ và phân giác $$AD$$. $$M, N$$ là trung điểm của $$BC, AC$$. Dựng điểm $$P$$ sao cho $$NM = NP$$ và $$MP \parallel BN$$. $$F$$ thuộc $$AB$$ sao cho $$CF \parallel NP$$. $$E$$ thuộc $$CF$$ sao cho $$CE = AC$$. $$DE$$ cắt $$FM$$ tại $$G$$. Chứng minh rằng $$\angle AGC = 90^\circ$$.*

Lời giải sau mô phỏng cách làm của tác giả Nguyễn Đức Bảo.

![Hình 6](/public/epsilon/so-10/figures/fig12-06.svg)

*Lời giải 1.* Lấy $$Q$$ đối xứng $$A$$ qua $$B$$. Ta thấy tam giác $$QFC$$ và $$MNP$$ có cạnh tương ứng song song nên tam giác $$QFC$$ cân tại $$F$$. Gọi $$T$$ là giao của $$AD$$ với đường tròn tâm $$C$$ bán kính $$CA$$. Do $$AT$$ là phân giác $$\angle CAB$$ và $$QA$$ là tiếp tuyến của đường tròn tâm $$(C)$$ nên $$\angle ACT = 2\angle AQT = 90^\circ$$ nên $$CT \perp AC$$. Lại có tam giác $$CAE$$ cân tại $$C$$ nên ta có biến đổi góc

$$\angle CET = 135^\circ - \angle AEC = 135^\circ - \frac{90^\circ - \angle ACE}{2} = 45^\circ + \frac{\angle QFC - 90^\circ}{2} = 90^\circ - \angle FCQ,$$

do đó $$ET \perp QC$$. Gọi $$H$$ là hình chiếu của $$A$$ lên $$QC$$ dễ thấy tam giác $$BQH$$ cân nên $$BH \parallel FC$$, khi đó tam giác $$ABH$$ và tam giác $$TCE$$ có các cạnh tương ứng song song nên $$AT, HE$$ và $$CB$$ đồng quy tại $$D$$. Mặt khác do $$BH \parallel FC$$ nên nếu $$R$$ là đối xứng của $$H$$ qua $$M$$ thì $$R$$ thuộc $$FC$$. Áp dụng định lí Menelaus cho tam giác $$EHR$$ với $$M, G, F$$ thẳng hàng, ta thu được

$$\frac{GE}{GH} \cdot \frac{FR}{FE} \cdot \frac{MH}{MR} = 1 \implies \frac{GE}{GH} = \frac{FE}{FR}.$$

Gọi $$QE$$ cắt $$CG$$ tại $$L$$. Áp dụng định lí Menelaus cho tam giác $$EQH$$ với $$L, G, C$$ thẳng hàng thì

$$\frac{LQ}{LE} \cdot \frac{GE}{GH} \cdot \frac{CH}{CQ} = 1,$$

với chú ý $$BH \parallel FC$$ nên $$\frac{CH}{CQ} = \frac{FB}{FQ}$$ và $$FR = FB$$ ta thu được

$$\frac{LQ}{LE} = \frac{GH}{GE} \cdot \frac{CQ}{CH} = \frac{FR}{FE} \cdot \frac{FQ}{FB} = \frac{FQ}{FE}.$$

Do đó $$FL$$ là phân giác $$\angle EFQ$$ nên $$LQ = LC$$. Theo hệ thức lượng trong tam giác vuông thì $$CE^2 = CA^2 = CH \cdot CQ$$ suy ra $$\angle HEC = \angle EQC = \angle LCQ$$. Từ đó $$\triangle CHE \sim \triangle GHC$$ (góc - góc) suy ra $$\angle HGC = \angle HCE = \angle AQC = \angle HAC$$, vậy $$GCHA$$ là tứ giác nội tiếp hay $$\angle CGA = 90^\circ$$.

Lời giải trực tiếp sau của nickname PSJL sử dụng phép nghịch đảo, tham khảo [2]:

*Lời giải 2.* Đường thẳng qua $$C$$ song song với $$BN$$ cắt $$AB$$ tại $$X$$. Dễ thấy $$\triangle FCX \sim \triangle NPM$$ do đó $$FC = FX$$. Gọi $$H$$ là hình chiếu của $$A$$ lên $$CX$$, do $$BA = BX = BH$$ nên $$BH \parallel FC$$ suy ra,

$$\frac{BH}{CE} = \frac{BA}{CA} = \frac{BD}{CD}.$$

Do đó $$H, D, E$$ thẳng hàng. Gọi $$Y$$ là giao điểm của $$BN$$ và $$CF$$, $$Z$$ là giao điểm của đường thẳng qua $$E$$ song song $$CX$$ với $$FX$$. Do $$BH = BX = CY$$, $$BH \parallel CY$$ nên $$BHCY$$ là hình bình hành suy ra $$H, M, Y$$ thẳng hàng. Từ đó áp dụng định lí Desargues cho hai tam giác thấu xạ $$HMC$$ và $$EFZ$$ ta suy ra $$C, G, Z$$ thẳng hàng. Xét phép nghịch đảo cực $$C$$, bán kính $$CA$$ nên $$(CA) \to FX$$, $$HE \to (CXE)$$ qua $$Z$$ do đó $$G \mapsto Z$$ suy ra $$G$$ thuộc $$(CA)$$ hay $$\angle AGC = 90^\circ$$.

Cũng tương tự cách làm trên, nếu phát biểu bài toán 1 theo cách khác ta có bài toán sau:

**Bài toán 6.** *Cho tam giác $$ABC$$ vuông tại $$A$$ với đường cao $$AH$$. $$AD$$ là phân giác của tam giác $$AHB$$. Trung trực $$CA$$ cắt phân giác $$\angle ABC$$ tại $$M$$. $$N, P$$ là trung điểm $$AC, MN$$. $$CP$$ cắt phân giác ngoài góc $$A$$ tại $$Q$$. $$DQ$$ cắt $$BP$$ tại $$R$$. Chứng minh rằng $$\angle ARC = 90^\circ$$.*

![Hình 8](/public/epsilon/so-10/figures/fig12-08.svg)

*Lời giải.* Dễ thấy $$M$$ nằm trên đường tròn ngoại tiếp tam giác $$ABC$$ nên $$\angle AMC = 90^\circ$$. Gọi $$CM$$ cắt $$AB$$ tại $$E$$ khi đó tam giác $$BEC$$ cân tại $$B$$ có đường cao $$CA$$ và $$CP$$ đi qua trung điểm $$F$$ của $$AE$$. $$P$$ cũng là trung điểm $$CF$$. Áp dụng trực tiếp bài toán 1 vào tam giác $$BEC$$ cân tại $$B$$ thì ta thu được $$\angle ARC = 90^\circ$$.

Đến đây ta lại thấy rằng ta hoàn toàn có thể phát biểu bài toán cho phân giác trong góc $$A$$ với cách chứng minh hoàn toàn tương tự:

**Bài toán 7.** *Cho tam giác $$ABC$$ vuông tại $$A$$ với đường cao $$AH$$. $$AD$$ là phân giác của tam giác $$AHB$$. Trung trực $$CA$$ cắt phân giác ngoài góc $$\angle ABC$$ tại $$M$$. $$N, P$$ là trung điểm $$AC, MN$$. $$CP$$ cắt phân giác góc $$\angle BAC$$ tại $$Q$$. $$DQ$$ cắt $$BP$$ tại $$R$$. Chứng minh rằng $$\angle ARC = 90^\circ$$.*

![Hình 9](/public/epsilon/so-10/figures/fig12-09.svg)

Đến đây việc kết hợp cả hai bài toán 6, 7 này sẽ cho ta một bài toán đồng quy thú vị sau:

**Bài toán 8.** *Cho hình chữ nhật $$ABCD$$. $$P$$ đối xứng với $$C$$ qua $$BD$$. $$(K)$$ là đường tròn đường kính $$PC$$. $$E, F$$ là trung điểm của $$KB, KD$$. $$CE, CF$$ lần lượt cắt phân giác ngoài và phân giác trong $$\angle BPC$$ tại $$M, N$$. Đoạn thẳng $$AE, AF$$ lần lượt cắt đường tròn $$(K)$$ tại $$S, T$$. Chứng minh rằng $$MS, NT$$ và $$AC$$ đồng quy.*

![Hình 10](/public/epsilon/so-10/figures/fig12-10.svg)

Bài toán sau có thể coi là một ứng dụng được rút ra từ bài toán 1, tuy nhiên nếu chưa được biết bài toán 1 thì bài toán này cũng là một thách thức lớn:

**Bài toán 9.** *Cho tam giác $$ABC$$ nhọn với đường cao $$AH$$ sao cho trung điểm của $$AH$$ nhìn $$BC$$ dưới một góc vuông. Lấy $$D$$ đối xứng $$H$$ qua trung điểm $$BC$$. $$E, F$$ là trung điểm của $$CA, AB$$. Các điểm $$P, Q$$ lần lượt thuộc đoạn $$DE, DF$$ sao cho $$\angle APH = \angle AQH = 90^\circ$$. $$HK, HL$$ là phân giác của các tam giác $$HCA, HAB$$. Chứng minh rằng $$KP, LQ$$ và $$AD$$ đồng quy.*

![Hình 11](/public/epsilon/so-10/figures/fig12-11.svg)

*Lời giải.* Gọi $$I$$ là trung điểm $$AH$$ thì $$\angle BIC = 90^\circ$$. Từ đó gọi $$M, N$$ là các điểm nằm trên đường thẳng $$BC$$ sao cho $$AM \parallel IB$$, $$AN \parallel IC$$. Từ đó tam giác $$AMN$$ vuông tại $$A$$ và $$B, C$$ lần lượt là trung điểm $$HB, HC$$ nên $$DN = DC + CN = BH + HC = MB + BD = DM$$. Từ đó $$D$$ là trung điểm $$MN$$ nên các tam giác $$DAM$$ và $$DAN$$ cân tại $$D$$. Áp dụng trực tiếp bài toán 2 phần a) vào các tam giác cân $$DAM, DAN$$ ta thấy $$LQ, KP$$ cùng đi qua điểm $$R$$ thuộc $$AD$$ thỏa mãn $$AR = AH$$.

Bài toán sau có thể được coi là một hệ quả bài toán 1 nhưng được giải độc lập như sau:

**Bài toán 10.** *Cho tam giác $$ABC$$ cân tại $$A$$ có đường cao $$CD$$. Gọi $$E, M$$ là trung điểm của $$BD, CE$$. $$R$$ thuộc $$AB$$ sao cho $$BR = CD$$. $$CR$$ cắt $$AM$$ tại $$K$$. Chứng minh rằng $$\angle CKD = 90^\circ$$.*

![Hình 12](/public/epsilon/so-10/figures/fig12-12.svg)

*Lời giải.* Áp dụng định lí Menelaus cho tam giác $$REC$$ với ba điểm $$M, K, A$$ thẳng hàng, ta suy ra

$$\frac{MC}{ME} \cdot \frac{KR}{KC} \cdot \frac{AE}{AR} = 1 \quad \text{từ đó} \quad \frac{KR}{KC} = \frac{AR}{AE}.$$

Ta cần chứng minh

$$\frac{KR}{KC} = \frac{DR^2}{DC^2} \quad \text{tức là chứng minh} \quad \frac{AR}{AE} = \frac{DR^2}{DC^2}.$$

Gọi $$H$$ là chân đường vuông góc kẻ từ $$A$$ xuống $$BC$$, chú ý $$\triangle BDC \sim \triangle BHA$$ (góc - góc) ta suy ra

$$AR = AB - CD = AB - \frac{BC \cdot AH}{AB} = \frac{AB^2 - BC \cdot AH}{AB},$$

$$AE = AB - \frac{BD}{2} = AB - \frac{BH^2}{AB} = \frac{AB^2 - BH^2}{AB}.$$

Chú ý đẳng thức trên thu được do $$2BH = BC$$. Nên ta suy ra

$$\frac{AR}{AE} = \frac{AB^2 - BC \cdot AH}{AB^2 - BH^2}.$$

Mặt khác

$$\frac{DR^2}{DC^2} = \frac{(CD - DB)^2}{DC^2} = \frac{(AH - BH)^2}{AH^2}.$$

Do vậy chỉ cần chứng minh

$$\frac{AB^2 - BC \cdot AH}{AB^2 - BH^2} = \frac{(AH - BH)^2}{AH^2} = \frac{AH^2 + BH^2 - 2AH \cdot BH}{AH^2}.$$

Điều này tương đương với chứng minh $$(AB^2 - BC \cdot AH) \cdot AH^2 = (AH^2 + BH^2 - 2AH \cdot BH)(AB^2 - BH^2)$$. Đẳng thức trên hiển nhiên đúng do $$AB^2 - BH^2 = AH^2$$. Vậy $$\angle CKD = 90^\circ$$.

Bài toán sau được xây dựng dựa trên phần b) của bài toán 2:

**Bài toán 11.** *Cho tam giác $$ABC$$ có đường cao $$AD$$. Trên tia $$BC, CB$$ lấy các điểm $$G, H$$ sao cho $$BG = BA$$, $$CH = CA$$. $$E, F$$ là trung điểm của $$DG, DH$$. Đường tròn $$(A, AD)$$ cắt $$CA, AB$$ tại $$P, Q$$. $$M, N, Y, Z$$ lần lượt đối xứng $$A$$ qua $$C, B, P, Q$$. $$NE$$ cắt đường tròn $$(A, AD)$$ tại $$K$$ sao cho $$K, N$$ khác phía đường thẳng qua $$A$$ vuông góc $$KN$$. $$MF$$ cắt đường tròn $$(A, AD)$$ tại $$L$$ sao cho $$L, M$$ khác phía đường thẳng qua $$A$$ vuông góc $$LM$$. Lấy $$S, T$$ thuộc $$MF, NE$$ sao cho $$YS \parallel PL$$ và $$ZT \parallel QK$$. Chứng minh rằng $$DS = DT$$.*

![Hình 13](/public/epsilon/so-10/figures/fig12-13.svg)

*Lời giải.* Gọi $$U, V$$ là trung điểm của $$AS, AT$$. Như vậy $$U$$ thuộc $$LP$$ để $$MF \parallel CU$$, áp dụng bài toán 2 phần b) trên vào tam giác cân $$CAH$$ thì $$\angle AUD = 90^\circ$$. Tương tự $$\angle AVD = 90^\circ$$. Vậy $$DA = DS = DT$$.

**Bài toán 12.** *Cho tam giác $$ABC$$ vuông tại $$A$$. Trung trực $$CA$$ cắt phân giác ngoài góc $$\angle ABC$$ tại $$M$$. $$N, P$$ là trung điểm $$AC, MN$$. $$CP$$ cắt phân giác góc $$\angle BAC$$ tại $$Q$$. $$CQ$$ cắt $$AB$$ tại $$R$$. $$K$$ là hình chiếu của $$A$$ trên $$CM$$. $$D$$ thuộc $$QK$$ sao cho $$RD \parallel BM$$. Chứng minh rằng $$CD = CA$$.*

![Hình 14](/public/epsilon/so-10/figures/fig12-14.svg)

*Lời giải.* Gọi $$CK$$ cắt $$AB$$ tại $$E$$ dễ thấy tam giác $$BCE$$ cân tại $$B$$ và có đường cao $$CA$$ đồng thời $$R, P$$ là trung điểm của $$AE$$ và $$CR$$. Từ đó áp dụng bài toán 3 vào tam giác cân $$BCE$$ ta thu được $$CD = CA$$.

**Bài toán 13.** *Cho tam giác $$ABC$$ vuông tại $$A$$ với đường cao $$AH$$. $$M, N$$ là trung điểm của $$HB, HC$$. $$HP, HQ$$ là phân giác của tam giác $$HAC, HAB$$. Trên đoạn $$BQ, CP$$ lấy các điểm $$K, L$$ sao cho $$AK = AH = AL$$. $$LN$$ cắt $$KM$$ tại $$R$$. Chứng minh rằng $$ABRC$$ là hình chữ nhật.*

![Hình 15](/public/epsilon/so-10/figures/fig12-15.svg)

*Lời giải.* Gọi $$O$$ là trung điểm $$BC$$ thì các tam giác $$OCA, OAB$$ cân tại $$O$$ và đều có đường cao $$AH$$. Khi đó nếu $$U, V$$ là trung điểm của $$AM, AN$$ thì theo bài toán 3 ta có $$LN \parallel OV$$ và $$KM \parallel OU$$. Từ đó theo tính chất phép vị tự tâm $$A$$ tỷ số 2 thì $$LN, KM$$ đi qua đối xứng của $$A$$ qua $$O$$ nên $$R$$ là đối xứng của $$A$$ qua $$O$$. Từ đó $$ABRC$$ là hình chữ nhật.

## 3. Một số bài toán luyện tập

**Bài toán 14.** *Cho tam giác $$ABC$$ cân tại $$A$$, đường cao $$CD$$. $$E, M$$ lần lượt là trung điểm $$BD, CE$$. $$DP$$ là phân giác trong của tam giác $$CDE$$. $$H$$ thuộc $$BP$$ sao cho $$EH \parallel AM$$. Gọi $$F$$ là hình chiếu của $$D$$ lên $$BC$$. $$R, Q$$ lần lượt là giao điểm của $$FP$$ với $$DH$$ và $$AC$$. Chứng minh rằng $$BR, DP$$ và đường thẳng qua $$Q$$ song song với $$BC$$ đồng quy.*

**Bài toán 15.** *Cho tam giác $$ABC$$ cân tại $$A$$, đường cao $$CD$$. $$E, M$$ lần lượt là trung điểm $$BD, CE$$. $$DP$$ là phân giác trong của tam giác $$CDE$$. Gọi $$F$$ là đối xứng của $$D$$ qua $$BC$$. $$S$$ thuộc $$PF$$ sao cho $$ES \parallel AM$$. $$SP$$ cắt $$AC$$ tại $$Q$$. $$R$$ là giao của $$DS$$ và đường thẳng qua $$Q$$ song song với $$BC$$. Chứng minh rằng $$RP, ES$$ và đường thẳng qua $$Q$$ vuông góc với $$BC$$ đồng quy.*

**Bài toán 16.** *Cho tam giác $$ABC$$ nhọn có đường cao $$AH$$ sao cho trung điểm $$AH$$ nhìn $$BC$$ dưới góc vuông. $$E, F$$ là trung điểm $$CA, AB$$. Trên đoạn $$BC$$ lấy các điểm $$K, L$$ sao cho $$BK = AH - BH$$ và $$CL = AH - CH$$. $$P, Q$$ là hình chiếu của $$H$$ lên $$AL, AK$$. Chứng minh rằng $$EP, QF$$ và $$BC$$ đồng quy.*

![Hình 16](/public/epsilon/so-10/figures/fig12-16.svg)

## Tài liệu

[1] Tạp chí Toán học và tuổi trẻ số 465 và số 469.

[2] Topic *Right angle*, `http://artofproblemsolving.com/community/q1h1276419p6696477`

[3] Topic *Equal segments in isosceles triangle*, `http://artofproblemsolving.com/community/q1h1280275p6732257`
