---
layout: epsilon_article
issue_slug: "so-18"
slug: "16-cac-dang-toan-lien-quan-den-truc-tam-cua-tam-giac"
section: "Hình học"
title: "Các dạng toán liên quan đến trực tâm của tam giác"
author: "Lê Viết Ân"
pages: "147–165"
year: 2020
lang: vi
permalink: /epsilon/so-18/cac-dang-toan-lien-quan-den-truc-tam-cua-tam-giac/
---

*Lê Viết Ân (TPHCM)*

**Giới thiệu.** Trong bài viết này, chúng tôi xin đề cập đến một số dạng toán liên quan đến trực tâm của tam giác thường gặp như chứng minh một điểm là trực tâm của một tam giác, trực tâm của một tam giác nằm trên một đường thẳng hay đường tròn,... các dạng toán khác liên quan đến trực tâm tam giác cũng như ứng dụng của nó trong các bài toán chứng minh quan hệ vuông góc, song song, sự đồng viên các điểm,...

## 1. Phương pháp 1: Chứng minh trực tiếp từ định nghĩa

### 1.1. Nội dung phương pháp và các ví dụ

Để chứng minh một điểm là trực tâm của một tam giác, chúng ta có thể sử dụng định nghĩa trực tâm của một tam giác. Trước hết chúng ta có một số nhận xét như sau:

1. Nếu $$H$$ là trực tâm của tam giác không vuông $$ABC$$ thì $$AH \perp BC$$, $$BH \perp CA$$ và $$CH \perp AB$$.
2. Nếu tam giác $$ABC$$ vuông tại $$A$$ thì có thể xem $$A$$ là trực tâm của tam giác $$ABC$$.
3. Nếu $$H$$ là trực tâm của tam giác không vuông $$ABC$$ thì $$A$$ là trực tâm của tam giác $$HBC$$, $$B$$ là trực tâm tam giác $$HCA$$, và $$C$$ là trực tâm của tam giác $$HAB$$.

Chứng minh trực tiếp điểm $$H$$ là trực tâm của tam giác $$ABC$$, chúng ta chỉ cần chứng minh được một trong ba ý đơn giản như sau:

- (a) $$AH \perp BC$$ và $$BH \perp CA$$.
- (b) $$BH \perp CA$$ và $$CH \perp AB$$.
- (c) $$CH \perp AB$$ và $$AH \perp BC$$.

Vì theo định lí về sự đồng quy của ba đường cao trong một tam giác, ta suy ra nếu có (a) hoặc (b) hoặc (c) thì $$H$$ là trực tâm của tam giác $$ABC$$.

Để nắm rõ phương pháp này, chúng ta hãy xét một số ví dụ sau:

**Ví dụ 1.** Cho hình chữ nhật $$XYZT$$ và điểm $$R$$ bất kì khác $$X, Y, Z, T$$ nằm trên đường tròn ngoại tiếp của hình chữ nhật. Gọi $$A, B, C, D$$ theo thứ tự là đối xứng của $$R$$ qua $$XY, YZ, ZT, TX$$. Chứng minh rằng $$D$$ là trực tâm của tam giác $$ABC$$.

**Lời giải.** Không mất tính tổng quát, giả sử $$R$$ thuộc đường tròn $$\omega$$ ngoại tiếp hình chữ nhật sao cho $$R, X, Y, Z, T$$ nằm trên $$\omega$$ theo đúng thứ tự đó.

![Hình minh họa Ví dụ 1](/public/epsilon/so-18/figures/fig16-1.svg)

Chú ý rằng $$\angle YXT = 90^\circ$$ nên qua phép đối xứng trục, ba điểm $$A, X, D$$ thẳng hàng hay $$X \in AD$$. Tương tự, $$Y \in AB$$, $$Z \in BC$$ và $$T \in CD$$.

Hơn nữa, $$RA \perp XY \parallel TZ \perp RC$$ nên $$R \in AC$$. Gọi $$E = AD \cap CB$$. Dễ thấy

$$\angle EXT = \angle DXT = \angle TXR = \angle TZR = \angle TZC = \angle EZT.$$

Suy ra $$E \in \omega$$. Do đó $$AD \equiv XE \perp ZE \equiv BC$$. Tương tự, $$CD \perp AB$$. Do đó $$D$$ là trực tâm của tam giác $$ABC$$.

**Ví dụ 2 (TTT2).** Cho tam giác vuông $$ABC$$ (vuông tại $$A$$). Gọi $$M$$ là trung điểm cạnh $$BC$$ và $$H$$ là chân đường vuông góc hạ từ đỉnh $$A$$ xuống $$BC$$. Trên tia đối của tia $$AM$$ lấy một điểm $$P$$ (không trùng với $$A$$). Các đường thẳng qua $$H$$ vuông góc với $$AB$$ và $$AC$$ lần lượt cắt các đường thẳng $$PB$$ và $$PC$$ tại $$Q$$ và $$R$$ tương ứng. Chứng minh rằng $$A$$ là trực tâm của tam giác $$PQR$$.

**Lời giải.** Gọi $$E = BP \cap AC$$ và $$F = CP \cap AB$$. Dễ thấy $$EF \parallel BC$$ để có $$\frac{EA}{AC} = \frac{FA}{AB}$$.

Gọi $$I = HQ \cap AC$$ và $$K = HR \cap AB$$. Từ $$HQ \parallel CE$$ ($$\perp AB$$) và $$HR \parallel AB$$ ($$\perp AC$$), theo định lí Thales, ta có

$$\frac{QI}{IH} = \frac{EA}{AC} = \frac{FA}{AB} = \frac{RK}{KH} \implies IK \parallel QR.$$

![Hình minh họa Ví dụ 2](/public/epsilon/so-18/figures/fig16-2.svg)

Mặt khác, $$\triangle IHK \sim \triangle BHA$$ (g.g) nên $$\frac{HQ}{HR} = \frac{HI}{HK} = \frac{HB}{HA}$$, từ đó suy ra $$\frac{HB}{HQ} = \frac{HA}{HR}$$. Kết hợp với $$\angle BHQ = \angle AHR$$ (cùng bằng $$90^\circ - \angle AHI$$). Ta nhận được $$\triangle BHQ \sim \triangle AHR$$ (c.g.c). Do đó nếu gọi $$S = RA \cap BP$$ thì $$\angle BQH = \angle ARH = \angle SRH$$. Suy ra tứ giác $$HQSR$$ nội tiếp. Mà $$\angle QHR = 90^\circ$$ nên $$\angle QSR = 90^\circ$$ hay $$RA \perp PQ$$. Tương tự, $$QA \perp PR$$.

**Ví dụ 3 (Grade level 9, All-Russian Olympiad, 2013).** Cho tam giác nhọn $$ABC$$ nội tiếp đường tròn $$\Omega$$. Các tiếp tuyến của $$\Omega$$ tại $$B$$ và $$C$$ cắt nhau tại $$P$$. Gọi $$D$$ và $$E$$ theo thứ tự là hình chiếu vuông góc của $$P$$ lên $$AB$$ và $$AC$$. Chứng minh rằng trực tâm của tam giác $$ADE$$ là trung điểm cạnh $$BC$$.

**Lời giải.** Gọi $$M$$ là trung điểm của $$BC$$. Theo tính chất tiếp tuyến, ta có $$PB = PC$$. Suy ra $$MC \perp BC$$. Từ đó $$\angle PMC = \angle PEC = 90^\circ$$ nên tứ giác $$PECM$$ nội tiếp.

![Hình minh họa Ví dụ 3](/public/epsilon/so-18/figures/fig16-3.svg)

Gọi $$K = EM \cap AD$$. Ta có

$$\angle KMB = \angle EMC = \angle EPC = 90^\circ - \angle PCE = 90^\circ - \angle KBC.$$

Suy ra $$\angle BKM = 90^\circ$$ hay $$EM \perp AD$$. Tương tự, $$DM \perp AE$$ và do đó $$M$$ là trực tâm của tam giác $$ADE$$.

**Ví dụ 4 (Lê Viết Ân).** Cho tam giác không vuông $$ABC$$. Các đường cao $$BB'$$ và $$CC'$$ cắt nhau tại $$H$$. Gọi $$K$$ là một điểm bất kì trên $$B'C'$$ ($$K$$ khác $$B', C'$$). Đường thẳng $$AK$$ cắt $$MB', MC'$$ theo thứ tự tại $$E, F$$. Gọi $$N$$ là giao điểm của $$BE$$ và $$CF$$. Chứng minh rằng $$K$$ là trực tâm của tam giác $$NBC$$.

**Lời giải.** Gọi $$(M)$$ là đường tròn đường kính $$AH$$. Kẻ $$BP \perp CK$$ tại $$P$$. Đường thẳng qua $$A$$ vuông góc với $$AC$$ cắt $$BP$$ tại $$Q$$ và cắt $$(M)$$ tại $$R$$ khác $$A$$.

![Hình minh họa Ví dụ 4](/public/epsilon/so-18/figures/fig16-4.svg)

Dễ thấy $$B'R$$ là đường kính của $$(M)$$ và bốn điểm $$A, C, P, Q$$ cùng thuộc đường tròn $$(I)$$ đường kính $$CQ$$. Dễ thấy năm điểm $$B, C, B', C'$$ và $$P$$ cùng thuộc đường tròn đường kính $$BC$$.

Do đó $$\overline{KC} \cdot \overline{KP} = \overline{KB'} \cdot \overline{KC'}$$. Suy ra

$$\mathcal{P}_{K/(I)} = \overline{KC} \cdot \overline{KP} = \overline{KB'} \cdot \overline{KC'} = \mathcal{P}_{K/(M)}.$$

Điều này chứng tỏ $$AK$$ là trục đẳng phương của $$(M)$$ và $$(I)$$. Ta có

$$(PB', PQ) \equiv (PB', PB) \equiv (C'B', C'B) \equiv (C'B', C'A) \equiv (RB', RA) \equiv (RB', RQ) \pmod{\pi}.$$

Suy ra bốn điểm $$B', P, Q, R$$ cùng thuộc một đường tròn và ta kí hiệu đường tròn này là $$(J)$$.

Từ đó suy ra $$PQ$$ là trục đẳng phương của $$(I)$$ và $$(J)$$, và $$B'R \equiv B'M$$ là trục đẳng phương của $$(J)$$ và $$(M)$$. Chú ý $$E = AK \cap B'M$$ và $$AK$$ là trục đẳng phương của $$(M)$$ và $$(I)$$, thì theo định lý về tâm đẳng phương, suy ra $$E \in PQ$$. Do đó $$CK \perp PQ \equiv BE \equiv BN$$. Chứng minh tương tự, ta cũng có $$BK \perp CN$$. Do đó $$K$$ là trực tâm của tam giác $$NBC$$.

### 1.2. Các bài tập đề nghị

Bạn đọc hãy giải một số bài tập sau để rèn luyện phương pháp 1:

**Bài tập 1 (TTT2).** Cho tam giác $$ABC$$. Điểm $$M$$ nằm trong tam giác. $$AM, BM, CM$$ theo thứ tự cắt $$BC, CA, AB$$ tại $$A', B', C'$$. Biết rằng $$M$$ là tâm đường tròn nội tiếp tam giác $$A'B'C'$$. Chứng minh rằng $$M$$ là trực tâm tam giác $$ABC$$.

**Bài tập 2 (Grade level 9, All-Russian Olympiad, 2011).** Cho tam giác nhọn $$ABC$$. Một đường tròn đi qua $$B$$ và tâm đường tròn ngoại tiếp $$O$$ của tam giác, thứ tự cắt $$BC$$ và $$BA$$ lần nữa tại các điểm $$P$$ và $$Q$$. Chứng minh rằng trực tâm của tam giác $$OPQ$$ nằm trên đường thẳng $$AC$$.

**Bài tập 3 (P2, Geometry Mathley, Round 1-2011).** Cho tam giác $$ABC$$ nhọn, $$BE, CF$$ là các đường cao. $$M$$ là trung điểm của $$BC$$. $$N$$ là giao điểm của $$AB$$ và $$EF$$. $$X$$ là hình chiếu của $$N$$ trên $$BC$$. $$Y, Z$$ theo thứ tự là hình chiếu của $$X$$ trên $$AB, AC$$. Chứng minh rằng $$N$$ là trực tâm của tam giác $$AYZ$$.

**Bài tập 4 (TTT2).** Cho tam giác $$ABC$$, $$(J)$$ là đường tròn bàng tiếp đối diện đỉnh $$A$$. $$(J)$$ tiếp xúc với $$AB, AC$$ lần lượt tại $$E, F$$. Giả sử $$JB, JC$$ cắt $$EF$$ lần lượt tại $$K, L$$. $$BL$$ và $$CK$$ cắt nhau tại $$H$$. Chứng minh rằng $$H$$ là trực tâm của tam giác $$JBC$$.

**Bài tập 5 (TTT2).** Cho tam giác $$ABC$$ cân tại $$A$$. $$M, D$$ tương ứng là trung điểm của $$BC, AM$$. $$H$$ là hình chiếu của $$M$$ trên $$CD$$. $$AH$$ cắt $$BC$$ tại $$N$$, $$BH$$ cắt $$AM$$ tại $$E$$. Chứng minh rằng $$E$$ là trực tâm của tam giác $$ABN$$.

**Bài tập 6 (THTT).** Cho tam giác $$ABC$$ vuông tại $$A$$ ngoại tiếp đường tròn $$(I; r)$$. Đường tròn $$(I; r)$$ tiếp xúc với $$AB, BC, CA$$ lần lượt tại $$P, Q, R$$. Gọi $$K$$ là trung điểm $$AC$$; đường thẳng $$IK$$ cắt $$AB$$ tại $$M$$. Đoạn thẳng $$PQ$$ cắt đường cao $$AH$$ của tam giác $$ABC$$ tại $$N$$. Chứng minh rằng $$N$$ là trực tâm của tam giác $$MQR$$.

## 2. Phương pháp 2: Chứng minh gián tiếp từ điều kiện đủ

### 2.1. Nội dung phương pháp và các ví dụ

Phương pháp gián tiếp là chúng ta chứng minh thông qua một số kết quả khác mà phương pháp trực tiếp không khả thi hoặc khó mà thực hiện được. Cụ thể chúng ta sử dụng một số điều kiện đủ để một điểm là trực tâm của tam giác như sau:

- **Điều kiện đủ 1.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ và đường cao hạ từ đỉnh $$A$$ cắt $$BC$$ tại $$D$$ và cắt lại $$(O)$$ tại $$K$$. Nếu $$H$$ là đối xứng của $$K$$ qua $$BC$$ thì $$H$$ là trực tâm của $$\triangle ABC$$.
- **Điều kiện đủ 2.** Cho tam giác $$ABC$$ và $$AA'$$ là đường kính của đường tròn ngoại tiếp tam giác $$ABC$$. Nếu $$H$$ là điểm đối xứng với $$A'$$ qua trung điểm của $$BC$$ thì $$H$$ là trực tâm của $$\triangle ABC$$.
- **Điều kiện đủ 3.** Cho tam giác $$ABC$$ và $$D$$ là chân đường cao hạ từ đỉnh $$A$$ xuống $$BC$$. Nếu $$H$$ là một điểm nằm trên $$AD$$ thỏa mãn $$\overline{DA} \cdot \overline{DH} = -\overline{DB} \cdot \overline{DC}$$ thì $$H$$ là trực tâm của $$\triangle ABC$$.
- **Điều kiện đủ 4.** Cho tam giác $$ABC$$ và đường cao $$AD$$ ($$D$$ thuộc đoạn $$BC$$). Nếu điểm $$H$$ thuộc đoạn $$AD$$ thỏa mãn $$\angle HBA = \angle HCA$$ thì $$H$$ là trực tâm của $$\triangle ABC$$.
- **Điều kiện đủ 5.** Cho tam giác nhọn $$ABC$$ và đường cao $$AD$$. Nếu điểm $$H$$ thuộc đoạn $$AD$$ sao cho $$\angle BHC = 180^\circ - \angle BAC$$ thì $$H$$ là trực tâm của $$\triangle ABC$$.
- **Điều kiện đủ 6.** Cho tam giác $$ABC$$ nội tiếp đường tròn tâm $$O$$ và $$M$$ là trung điểm cạnh $$BC$$. Nếu điểm $$H$$ thỏa mãn $$\overrightarrow{AH} = 2\overrightarrow{OM}$$ thì $$H$$ là trực tâm của $$\triangle ABC$$.

Việc chứng minh các điều kiện đủ 1, 2, 3, 4, 5 và 6 đơn giản, xin phép bỏ qua và dành lại cho bạn đọc như một phần bài tập nhỏ. Chúng ta đi đến một số ví dụ minh họa như sau:

**Ví dụ 5 (TTT2).** Cho tam giác $$ABC$$. Đường tròn $$(I)$$ nội tiếp tam giác $$ABC$$, tiếp xúc với $$BC, CA, AB$$ thứ tự tại $$D, E, F$$. Đường thẳng đi qua $$B$$ song song với $$DF$$ cắt các đường thẳng $$EF, DE$$ thứ tự tại $$M, N$$. Gọi $$H$$ là giao điểm của $$IB$$ và $$DF$$. Chứng minh rằng $$H$$ là trực tâm của tam giác $$IMN$$.

**Lời giải.** Vì $$MN \parallel FD$$ và $$DC$$ tiếp xúc với $$(I)$$ nên

$$\angle IMN < \angle FMB = \angle EFD = \angle EDC = \angle NDB = 180^\circ - \angle EDB \quad (\text{vì } \angle EDB > 90^\circ).$$

![Hình minh họa Ví dụ 5](/public/epsilon/so-18/figures/fig16-5.svg)

Tương tự, $$\angle INM < \angle DNB = \angle MFB < 90^\circ$$. Do đó $$\triangle BFM \sim \triangle BND$$, suy ra $$\frac{BF}{BM} = \frac{BN}{BD}$$.

Vì $$\angle BDI = 90^\circ$$, $$DH \perp BI$$, $$BC$$ và $$BF$$ tiếp xúc với $$(I)$$ nên

$$BH \cdot BI = BD^2 = BD \cdot BF = \frac{BD}{BN} \cdot \frac{BF}{BM} \cdot BN \cdot BM = \frac{BD}{BN} \cdot \frac{BN}{BD} \cdot BN \cdot BM = BM \cdot BN.$$

Kết hợp với các góc $$\angle IMN$$ và $$\angle INM$$ nhọn nên điểm $$H$$ nằm trên đoạn $$BI$$. Theo điều kiện 3, ta có $$H$$ là trực tâm của tam giác $$IMN$$.

**Ví dụ 6 (Turkey EGMO TST 2013).** Cho tam giác $$ABC$$ với $$AB = AC$$. Một đường tròn đi qua $$A$$ và $$C$$ cắt cạnh $$AB$$ tại $$D$$. Phân giác kẻ từ $$A$$ của tam giác cắt đường tròn tại $$E$$ (khác $$A$$). Chứng minh rằng trực tâm của tam giác $$AEB$$ nằm trên đường tròn.

**Lời giải.** Gọi $$K$$ là giao điểm của đường tròn với $$BC$$. Ta sẽ chứng minh $$K$$ là trực tâm của tam giác $$ABE$$. Thật vậy, gọi $$F = AE \cap BC$$ và $$L = KE \cap AB$$. Ta có

![Hình minh họa Ví dụ 6](/public/epsilon/so-18/figures/fig16-6.svg)

$$\angle LAF = \angle BAF = \angle CAF = \angle FKE = \angle LKF.$$

Suy ra tứ giác $$ALFK$$ nội tiếp. Chú ý rằng $$AB = AC$$ nên $$AF \perp BC$$. Suy ra $$\angle KLA = \angle KFA = 90^\circ$$ nên $$KE \perp AB$$. Lại kết hợp với $$AE \perp BK$$ tại $$F$$. Vậy $$K$$ là trực tâm của tam giác $$ABE$$.

**Ví dụ 7 (Lê Viết Ân).** Cho tam giác nhọn $$ABC$$ với $$O, H$$ thứ tự là tâm đường tròn ngoại tiếp và trực tâm của tam giác. $$AO$$ cắt $$BC$$ tại $$D$$. Đường thẳng đi qua $$D$$ vuông góc với $$BC$$ cắt $$HB, HC$$ thứ tự tại $$E, F$$. Chứng minh rằng trực tâm của tam giác $$HEF$$ nằm trên $$AO$$.

**Lời giải.** Gọi $$AA'$$ là đường kính của $$(O)$$. Ta có một kết quả quen thuộc là $$BHCA'$$ là hình bình hành. Do đó nếu gọi $$K$$ là đối xứng của $$A'$$ qua $$BC$$ thì $$HK \parallel BC \perp EF$$ và

$$\angle CKD = \angle CA'D = \angle CA'A = \angle CBA = \angle CFD.$$

Suy ra $$K \in \odot(CDF)$$. Tương tự, $$K \in \odot(BDE)$$. Do đó theo định lí Miquel cho tam giác $$HBC$$ với $$D \in BC, F \in CH$$ và $$E \in HB$$ thì ta có $$K \equiv \odot(HEF) \cap \odot(CDF) \cap \odot(EBD)$$. Tức là ta có $$K \in \odot(HEF)$$. Do đó nếu gọi $$K'$$ đối xứng của $$K$$ qua $$EF$$ thì chú ý rằng $$HK \perp EF$$ nên theo điều kiện đủ 1, ta có $$K'$$ là trực tâm của tam giác $$HEF$$.

![Hình minh họa Ví dụ 7](/public/epsilon/so-18/figures/fig16-7.svg)

Mặt khác, chú ý rằng $$BC \perp EF$$ nên theo phép đối xứng trục, dễ thấy $$K' \in A'D \equiv AD$$. Bài toán đã được chứng minh.

**Nhận xét.** Bài toán được tác giả khai thác từ bài G3 IMOSL 2017. Ta còn có một tính chất thú vị nữa là: *Nếu $$J$$ là tâm đường tròn ngoại tiếp tam giác $$HEF$$ thì $$JB = JC$$.* Bạn đọc hãy chứng minh như bài tập.

### 2.2. Các bài tập đề nghị

Bạn đọc hãy giải một số bài tập sau để rèn luyện phương pháp 2:

**Bài tập 7 (Sharygin 2012 final).** Cho $$\omega$$ là đường tròn ngoại tiếp tam giác $$ABC$$. Một điểm $$B_1$$ trên tia đối tia $$BA$$ sao cho $$AB_1 = AC$$. Phân giác của $$\angle BAC$$ cắt $$\omega$$ lần nữa tại $$W$$. Chứng minh rằng trực tâm của tam giác $$AWB_1$$ nằm trên $$\omega$$.

**Bài tập 8 (ELMO 2017).** Cho tam giác $$ABC$$ với trực tâm $$H$$, và $$M$$ là trung điểm cạnh $$BC$$. Giả sử $$P$$ và $$Q$$ là hai điểm phân biệt nằm trên đường tròn đường kính $$AH$$, khác $$A$$, sao cho $$M$$ nằm trên đường thẳng $$PQ$$. Chứng minh rằng trực tâm của tam giác $$APQ$$ nằm trên đường tròn ngoại tiếp của tam giác $$ABC$$.

**Bài tập 9 (TTT2).** Cho $$M$$ là một điểm nằm trong hình bình hành $$ABCD$$ thỏa mãn $$\angle MAB = 40^\circ$$, $$\angle MBC = 25^\circ$$, $$\angle MCD = 65^\circ$$, $$\angle MDA = 50^\circ$$. Tính các góc của hình bình hành.

## 3. Phương pháp 3: Sử dụng định lí về đường thẳng Steiner

### 3.1. Nội dung phương pháp và các ví dụ

**Định lý 1 (Đường thẳng Steiner).** Cho tam giác $$ABC$$ có trực tâm $$H$$. Với mỗi điểm $$P$$ nằm trong mặt phẳng của tam giác, gọi $$A_0, B_0, C_0$$ theo thứ tự là đối xứng của $$P$$ qua các đường thẳng $$BC, CA, AB$$. Khi đó $$A_0, B_0, C_0$$ thẳng hàng khi và chỉ khi $$P$$ nằm trên đường tròn ngoại tiếp tam giác $$ABC$$. Hơn nữa, trong trường hợp $$A_0, B_0, C_0$$ thẳng hàng thì đường thẳng $$\overline{A_0 B_0 C_0}$$ đi qua $$H$$. Đường thẳng $$\overline{A_0 B_0 C_0}$$ được gọi là *đường thẳng Steiner* của $$P$$ ứng với tam giác $$ABC$$.

Việc chứng minh định lí về đường thẳng Steiner có rất nhiều trong các tài liệu, chẳng hạn xem tại [1]. Tuy nhiên, chúng ta sẽ xem xét một biến thể sau rất có lợi trong việc chứng minh các bài toán yêu cầu chứng minh trực tâm của một tam giác nằm trên một đường thẳng:

**Phát biểu tương đương của đường thẳng Steiner:** Cho tam giác $$ABC$$ và trực tâm $$H$$. $$P$$ là điểm bất kì thuộc mặt phẳng tam giác. Gọi $$A_0, B_0$$ thứ tự là hình đối xứng của $$P$$ qua $$BC, CA$$. Khi đó $$P$$ nằm trên đường tròn ngoại tiếp tam giác $$ABC$$ khi và chỉ khi $$A_0 B_0$$ đi qua $$H$$.

Ta đi đến các ví dụ minh họa sau:

**Ví dụ 8 (Sharygin 2013 final).** Cho $$\ell$$ là đường thẳng đi qua đỉnh $$B$$ của một tam giác đều $$ABC$$. Một đường tròn $$\omega_a$$ với tâm $$I_a$$ tiếp xúc với $$BC$$ tại $$A_1$$, đồng thời tiếp xúc với $$\ell$$ và $$AC$$. Một đường tròn $$\omega_c$$ với tâm $$I_c$$ tiếp xúc với $$BA$$ tại $$C_1$$, đồng thời tiếp xúc với $$\ell$$ và $$AC$$. Chứng minh rằng trực tâm của tam giác $$A_1 B C_1$$ nằm trên $$I_a I_c$$.

**Lời giải.** Từ giả thiết, dễ thấy $$\angle BAI_c = \angle BAC = 60^\circ$$ và $$\angle BCI_a = \angle BCA = 60^\circ$$ nên các đối xứng của $$I_c$$ qua $$AB$$, của $$I_a$$ qua $$BC$$ cùng nằm trên $$AC$$.

![Hình minh họa Ví dụ 8](/public/epsilon/so-18/figures/fig16-8.svg)

Nhưng lại vì $$\angle ABI_c + \angle CBI_a = 60^\circ = \angle ABC$$, suy ra các ảnh đối xứng ở trên phải trùng nhau. Gọi ảnh đối xứng đó là $$J$$. Suy ra $$J = I_c C \cap I_a A$$. Chú ý rằng tứ giác $$BA_1 J C_1$$ nội tiếp và $$I_a, I_c$$ là các đối xứng của $$J$$ qua $$CB, BA$$ nên theo định lí về đường thẳng Steiner, ta có $$I_a I_c$$ là đường thẳng Steiner của $$J$$ ứng với tam giác $$A_1 B C_1$$ nên trực tâm của tam giác $$A_1 B C_1$$ nằm trên $$I_a I_c$$.

**Ví dụ 9 (All-Russian 2011).** Trên cạnh $$BC$$ của hình bình hành $$ABCD$$ ($$A$$ là góc nhọn), lấy điểm $$T$$ sao cho tam giác $$ATD$$ nhọn. Gọi $$O_1, O_2$$ và $$O_3$$ theo thứ tự là tâm đường tròn ngoại tiếp các tam giác $$ABT, DAT$$ và $$CDT$$. Chứng minh rằng trực tâm của tam giác $$O_1 O_2 O_3$$ nằm trên đường thẳng $$AD$$.

**Lời giải.** Dễ thấy $$O_1 O_2, O_2 O_3$$ thứ tự là trung trực của $$AT, TD$$ và chú ý rằng $$\angle ADT = \angle CTD$$, ta có

![Hình minh họa Ví dụ 9](/public/epsilon/so-18/figures/fig16-9.svg)

$$\angle O_1 O_2 O_3 = \angle ATD = \angle O_1 T O_3.$$

Suy ra $$T \in \odot(O_1 O_2 O_3)$$.

Chú ý, theo tính chất trung trực, ta cũng có $$A, D$$ là các đối xứng của $$T$$ qua $$O_1 O_2, O_2 O_3$$ nên theo định lí về đường thẳng Steiner, trực tâm của tam giác $$O_1 O_2 O_3$$ nằm trên $$AD$$.

**Ví dụ 10 (Lê Viết Ân).** Cho tứ giác $$ABCD$$ nội tiếp đường tròn $$(O)$$ với $$AB = BC = CD$$. Giả sử đường thẳng qua $$A$$ song song với $$CO$$ cắt đoạn $$BC$$ tại $$E$$. Gọi $$I$$ và $$J$$ theo thứ tự là tâm đường tròn nội tiếp của các tam giác $$ABE$$ và $$CDO$$. Chứng minh rằng trực tâm của tam giác $$OIJ$$ nằm trên $$AD$$.

**Lời giải.** Vì $$BC = CD$$ nên

$$\angle IAB = \frac{\angle BAE}{2} = \frac{1}{2}(\angle BAC - \angle CAE) = \frac{1}{2}(\angle CAD - \angle ACO) = \frac{1}{2}(\angle BDC - \angle CAO) = \frac{\angle OAD}{2}.$$

Chú ý $$BC \parallel AD$$ và $$BC = CD$$ nên $$\angle BDC = \frac{\angle ADC}{2}$$

![Hình minh họa Ví dụ 10](/public/epsilon/so-18/figures/fig16-10.svg)

$$\angle JDB = \angle BDC - \angle CDJ = \frac{1}{2}(\angle ADC - \angle ODC) = \frac{\angle ODA}{2}.$$

Từ $$OA = OD$$ suy ra $$\angle OAD = \angle ODA$$ nên từ hai đẳng thức vừa thu được, ta có $$\angle IBA = \angle JDA$$, tức là $$P = AI \cap JD$$ nằm trên $$(O)$$. Từ đó, dễ thấy $$\triangle IAC \sim \triangle JDC$$ suy ra $$C \in \odot(PIJ)$$. Lại vì $$OI \perp CD$$ và $$OB \perp CA$$ nên $$\angle IOJ = 180^\circ - \angle ACD = 180^\circ - \angle IPJ$$ nên $$O \in (PIJ)$$. Do đó $$C \in \odot(OIJ)$$. Đến đây, ta sẽ có được $$AD$$ là đường thẳng Steiner của $$C$$ ứng với tam giác $$OIJ$$ nên trực tâm của tam giác $$OIJ$$ nằm trên $$AD$$.

**Nhận xét.** Dễ dàng biến đổi góc để có $$AI \perp IJ$$.

**Ví dụ 11 (Lê Viết Ân).** Cho tam giác nhọn $$ABC$$ nội tiếp đường tròn $$(O)$$. Các tiếp tuyến của $$(O)$$ tại $$B$$ và $$C$$ cắt nhau tại $$T$$. $$AT$$ cắt $$(O)$$ tại $$D$$ khác $$A$$, và $$AO$$ cắt $$BC$$ tại $$P$$. Gọi $$K$$ và $$L$$ theo thứ tự là tâm đường tròn ngoại tiếp các tam giác $$BDT$$ và $$CDT$$. Chứng minh rằng trực tâm của tam giác $$OKL$$ nằm trên $$PT$$.

**Lời giải.** Gọi $$H$$ là trực tâm của tam giác $$OKL$$. Dễ thấy $$OK \perp DB$$ và $$OL \perp DC$$. Suy ra $$\angle KOL = 180^\circ - \angle BDC = \angle BAC$$.

![Hình minh họa Ví dụ 11](/public/epsilon/so-18/figures/fig16-11.svg)

Dễ thấy $$\angle BTC = 180^\circ - 2\angle BAC$$, $$\angle KTB = \angle BDT - 90^\circ$$ và $$\angle LTC = \angle TDC - 90^\circ$$. Suy ra

$$\begin{aligned}
\angle KTL &= \angle KTB + \angle BTC + \angle LTC \\
&= \angle BDT - 90^\circ + 180^\circ - 2\angle BAC + \angle TDC - 90^\circ \\
&= (\angle BDT + \angle TDC) - 2\angle BAC \\
&= 360^\circ - \angle BDC - 2\angle BAC \\
&= 180^\circ + \angle BAC - 2\angle BAC \\
&= 180^\circ - \angle BAC = 180^\circ - \angle KOL.
\end{aligned}$$

Suy ra tứ giác $$OKTL$$ nội tiếp.

Gọi $$X, Y$$ theo thứ tự đối xứng của $$T$$ qua $$TB, TC$$ (tức qua $$OK, OL$$). Xét phép đối xứng trục $$OK$$ thì $$D, T, (O)$$ biến thành $$B, X, (O)$$. Qua phép đối xứng này với chú ý $$BT$$ tiếp xúc với $$(O)$$ suy ra $$DX$$ tiếp xúc với $$(O)$$. Tương tự, $$DY$$ cũng tiếp xúc với $$(O)$$. Do đó ba điểm $$X, D, Y$$ thẳng hàng trên tiếp tuyến của $$(O)$$ tại $$D$$. Áp dụng định lí về đường thẳng Steiner, ta có $$H$$ nằm trên $$XY$$. Mặt khác, gọi $$A'$$ là đối xứng của $$A$$ qua $$O$$, ta có $$OH \perp KL \perp DT$$ nên $$OH \parallel AD \perp A'D$$ nên $$OH$$ là trung trực của $$A'H$$ nên từ $$HD$$ tiếp xúc với $$(O)$$, suy ra $$HA'$$ tiếp xúc với $$(O)$$. Gọi $$E$$ là giao điểm thứ hai của $$TA$$ và $$(O)$$. Theo một kết quả quen thuộc (có thể chứng minh bằng cực và đối cực), $$DE$$ đi qua $$P$$. Áp dụng định lí Pascal cho sáu điểm $$\begin{pmatrix} A' & E & D \\ D & A & A' \end{pmatrix}$$, suy ra ba điểm $$P = A'A \cap DE$$, $$H = A'A' \cap DD$$ và $$T = EA' \cap DA$$ thẳng hàng hay $$H \in PT$$.

### 3.2. Các bài tập đề nghị

Bạn đọc hãy giải một số bài tập sau để rèn luyện phương pháp 3:

**Bài tập 10 (Lê Viết Ân).** Cho tứ giác nội tiếp $$ABCD$$. Giả sử có điểm $$E$$ nằm trên cạnh $$AD$$ sao cho các tứ giác $$AECD$$ và $$BEDC$$ ngoại tiếp. Gọi $$I, J$$ và $$K$$ theo thứ tự là tâm đường tròn nội tiếp của các tứ giác $$AECD, BEDC$$ và của tam giác $$CDE$$. Chứng minh rằng trực tâm của tam giác $$IJK$$ nằm trên đoạn thẳng $$CD$$.

**Bài tập 11 (Lê Viết Ân).** Cho hình chữ nhật $$ABCD$$. Lấy điểm $$P$$ thuộc cạnh $$AD$$. Đường tròn ngoại tiếp của tam giác $$PBC$$ cắt $$DA, AB, CD$$ theo thứ tự tại $$E, F, G$$. Gọi $$K, L$$ theo thứ tự là giao điểm của các cặp đường thẳng $$(EF, BP)$$ và $$(EG, CP)$$. Gọi $$H$$ là hình chiếu vuông góc của $$P$$ lên $$BC$$. Chứng minh rằng đường thẳng $$KL$$ đi qua trực tâm của tam giác $$DAH$$.

**Bài tập 12 (Lê Viết Ân).** Cho tam giác nhọn $$ABC$$ và điểm $$D$$ thuộc cạnh $$BC$$. Các đường cao của tam giác hạ từ các đỉnh $$B$$ và $$C$$ cắt $$AD$$ theo thứ tự tại $$E$$ và $$F$$. Đường tròn ngoại tiếp các tam giác $$BDE$$ và $$CDF$$ theo thứ tự cắt các cạnh $$AB, AC$$ tại $$G$$ và $$H$$ khác $$A$$. Gọi $$DK$$ và $$DL$$ theo thứ tự là các đường phân giác trong của các tam giác $$BDG$$ và $$CDH$$. Chứng minh rằng trực tâm của tam giác $$AKL$$ nằm trên $$GH$$.

**Bài tập 13 (THTT).** Cho tam giác không vuông $$ABC$$, $$O, H$$ thứ tự là tâm đường tròn ngoại tiếp và trực tâm của tam giác $$ABC$$. $$M$$ là điểm bất kì trên $$(O)$$ ($$M$$ khác $$A, B, C$$). Gọi $$N$$ là điểm đối xứng của $$M$$ qua $$BC$$. $$P$$ là giao điểm thứ hai của $$AM$$ và đường tròn ngoại tiếp tam giác $$OMN$$. Chứng minh rằng $$HN$$ đi qua trực tâm của tam giác $$AOP$$.

**Bài tập 14 (G8, IMOSL 2009).** Cho $$ABCD$$ là tứ giác ngoại tiếp. Gọi $$g$$ là một đường thẳng đi qua $$A$$ cắt đoạn thẳng $$BC$$ tại $$M$$ và đường thẳng $$CD$$ tại $$N$$. Gọi $$I_1, I_2$$ và $$I_3$$ theo thứ tự là tâm đường tròn nội tiếp của các tam giác $$ABM, MNC$$ và $$NDA$$. Chứng minh rằng trực tâm của tam giác $$I_1 I_2 I_3$$ nằm trên $$g$$.

**Bài tập 15 (Lê Viết Ân).** Cho tam giác $$ABC$$ không vuông tại $$A$$ và nội tiếp đường tròn $$(O)$$. $$AP$$ là dây cung của $$(O)$$ sao cho $$AP$$ không là đường kính và khác $$AB, AC$$. Giả sử $$AP$$ cắt trung trực $$CA$$ và $$AB$$ theo thứ tự tại $$E$$ và $$F$$. $$OP$$ cắt $$BC$$ tại $$D$$. Chứng minh rằng trực tâm của tam giác $$OEF$$ thuộc $$AD$$.

## 4. Phương pháp 4: Sử dụng định lí Brocard

### 4.1. Nội dung phương pháp và các ví dụ

Nội dung định lí Brocard như sau:

**Định lý 2 (Định lí Brocard).** Cho tứ giác $$ABCD$$ nội tiếp đường tròn tâm $$O$$. Nếu $$E = AC \cap BD$$, $$F = AB \cap CD$$ và $$G = AD \cap BC$$ thì $$O$$ là trực tâm của tam giác $$EFG$$.

**Ví dụ 12 (Mathley 10/2015).** Cho tam giác $$ABC$$ và điểm $$P$$ nằm trong tam giác $$ABC$$ sao cho $$AP \perp BC$$. $$E, F$$ thứ tự là hình chiếu của $$P$$ lên $$AC, AB$$. Giả sử tiếp tuyến tại $$E, F$$ của đường tròn ngoại tiếp tam giác $$AEF$$ cắt nhau trên $$BC$$. Chứng minh rằng $$P$$ là trực tâm của tam giác $$ABC$$.

**Lời giải.** Gọi $$P' = CF \cap BE$$. Áp dụng định lí Pascal cho sáu điểm $$\begin{pmatrix} A & F & E \\ P' & E & F \end{pmatrix}$$ với chú ý rằng ba điểm $$C = AE \cap P'F$$, $$B = AF \cap P'E$$ và $$M = FF \cap EE$$ thẳng hàng, suy ra $$P' \in (N) = \odot(AEF)$$.

![Hình minh họa Ví dụ 12](/public/epsilon/so-18/figures/fig16-12.svg)

Gọi $$K = EF \cap AP'$$ thì áp dụng định lí Brocard, ta có $$K$$ là trực tâm của tam giác $$BCN$$, suy ra $$NK \perp BC$$. Chú ý rằng $$N$$ là trung điểm $$AP$$ và $$AP \perp BC$$. Do đó $$K \in AP$$. Suy ra $$AP' \equiv NK \equiv AP$$. Điều này chứng tỏ $$P' \equiv P$$. Từ đó $$CP \equiv CP' \equiv CF$$, tức là $$CP \perp AB$$. Kết hợp với $$AP \perp BC$$ ta suy ra $$P$$ là trực tâm của tam giác $$ABC$$.

**Ví dụ 13.** Cho tam giác $$ABC$$. Đường tròn $$(I)$$ nội tiếp tam giác $$ABC$$, tiếp xúc với $$BC, CA, AB$$ thứ tự tại $$D, E, F$$. $$H$$ là một điểm thuộc $$DF$$. Đường thẳng đi qua $$B$$ vuông góc với $$IH$$ cắt các đường thẳng $$EF, DE$$ thứ tự tại $$M, N$$. Chứng minh rằng $$H$$ là trực tâm của tam giác $$MIN$$.

**Lời giải.** Gọi $$G = MD \cap NF$$. Áp dụng định lí Pascal dễ thấy $$G \in (I)$$.

![Hình minh họa Ví dụ 13](/public/epsilon/so-18/figures/fig16-13.svg)

Áp dụng định lí Brocard cho tứ giác $$DEFG$$ thì trực tâm của tam giác $$IMN$$ phải nằm trên $$EF$$ và đường thẳng qua $$I$$ vuông góc với $$MN$$. Do đó $$H = EF \cap IH$$ chính là trực tâm của tam giác $$IMN$$.

**Nhận xét.** Bài toán này được tác giả mở rộng từ ví dụ 5.

### 4.2. Các bài tập đề nghị

Bạn đọc hãy giải một số bài tập sau để rèn luyện phương pháp 4:

**Bài tập 16 (TTT2).** Cho tam giác $$ABC$$ không vuông. Các đường cao $$BB', CC'$$ cắt nhau tại $$H$$, gọi $$K$$ là trung điểm $$AH$$. Giả sử $$I = AH \cap B'C'$$. Chứng minh rằng $$I$$ là trực tâm tam giác $$KBC$$.

**Bài tập 17.** Cho tam giác nhọn $$ABC$$, $$H$$ là trực tâm của tam giác. $$BH, CH$$ theo thứ tự cắt $$AC, AB$$ tại $$E, F$$. $$EF$$ cắt $$BC$$ tại $$K$$ và $$M$$ là trung điểm $$BC$$. Chứng minh rằng $$H$$ là trực tâm của tam giác $$AKM$$.

## 5. Phương pháp 5: Phối hợp nhiều phương pháp khác nhau

### 5.1. Nội dung phương pháp và các ví dụ

Ta phối hợp nhiều phương pháp khác nhau và các định lí lại với nhau để chứng minh bài toán. Chúng ta sẽ điểm qua một số ví dụ, hy vọng sẽ cung cấp cho bạn đọc một số ý tưởng mới để có thể xử lí được một bài toán liên quan đến trực tâm.

![Hình minh họa Ví dụ 14](/public/epsilon/so-18/figures/fig16-14.svg)

**Ví dụ 14.** Cho tam giác $$ABC$$ với trực tâm $$H$$. Điểm $$D$$ nằm trên $$BC$$. Đường thẳng vuông góc với $$BC$$ tại $$D$$ cắt $$AB, AC$$ thứ tự tại $$F$$ và $$E$$. Chứng minh rằng trực tâm tam giác $$AEF$$ nằm trên đường thẳng $$HD$$.

**Lời giải.** Gọi $$K = AH \cap BC$$, $$M$$ là trực tâm của tam giác $$AEF$$ và $$L = MA \cap EF$$. Ta có $$AKDL$$ là hình chữ nhật nên $$\overline{AK} = \overline{LD}$$.

Dễ thấy $$\triangle MEF \sim \triangle ABC$$ (g.g), kết hợp với $$A, H$$ theo thứ tự là trực tâm của hai tam giác này, suy ra $$\frac{\overline{MA}}{\overline{ML}} = \frac{\overline{AH}}{\overline{AK}} = \frac{\overline{AH}}{\overline{LD}}$$. Theo định lí Thales, suy ra ba điểm $$M, H, D$$ thẳng hàng. Ta có điều phải chứng minh.

## 6. Ứng dụng trong chứng minh các tính chất hình học

### 6.1. Ứng dụng

Trong mục này, chúng ta sẽ đi tìm hiểu một vài ứng dụng của trực tâm tam giác qua một số ví dụ cụ thể sau:

**Ví dụ 15 (AMPO 2010).** Cho tam giác $$ABC$$ với $$\angle BAC \neq 90^\circ$$. Gọi $$O$$ là tâm đường tròn ngoại tiếp tam giác và $$\Gamma$$ là đường tròn ngoại tiếp tam giác $$BOC$$. Giả sử $$\Gamma$$ cắt đoạn thẳng $$AB$$ tại $$P$$ khác $$B$$, và đoạn thẳng $$AC$$ tại $$Q$$ khác $$C$$. Gọi $$ON$$ là đường kính của $$\Gamma$$. Chứng minh rằng tứ giác $$APNQ$$ là hình bình hành.

**Lời giải.** Gọi $$K = OQ \cap AB$$. Dễ thấy $$\angle AQO = \angle OBC = 90^\circ - \angle BAC = 90^\circ - \angle KAQ$$.

![Hình minh họa Ví dụ 15](/public/epsilon/so-18/figures/fig16-15.svg)

Suy ra tam giác $$AKQ$$ vuông tại $$K$$. Do đó $$\angle QKA = 90^\circ = \angle OQN$$ nên $$AP \parallel QN$$. Tương tự $$AQ \parallel PN$$. Vậy $$APNQ$$ là hình bình hành.

**Ví dụ 16 (TTT2).** Cho tam giác $$ABC$$ vuông tại $$A$$, đường cao $$AH$$, điểm $$D$$ nằm giữa $$H$$ và $$C$$. Kẻ $$DE, DK$$ lần lượt vuông góc với $$BC, AB$$ ($$E \in AC, K \in AB$$). Chứng minh rằng $$BE$$ vuông góc với $$HK$$.

**Lời giải.** Kẻ $$HL \perp AB$$ tại $$L$$ thì $$HL \parallel AC$$.

![Hình minh họa Ví dụ 16](/public/epsilon/so-18/figures/fig16-16.svg)

Đặt $$F = HL \cap BE$$. Áp dụng định lí Thales, ta có

$$\frac{FH}{FL} = \frac{EC}{AC} = \frac{DC}{DH} = \frac{KA}{KL}.$$

Từ đó suy ra $$KF \parallel AH \perp BC \equiv BH$$. Điều này chứng tỏ $$F$$ là trực tâm của tam giác $$BHK$$. Do đó $$BF \perp HK$$.

**Ví dụ 17 (TTT2).** Cho tam giác $$ABC$$ nhọn, đường cao $$AH$$. Điểm $$M$$ thuộc đoạn $$BC$$. Đường thẳng qua $$A$$ vuông góc với $$AM$$ theo thứ tự cắt các đường thẳng qua $$M$$ vuông góc với $$AB$$ và $$AC$$ tại $$E$$ và $$F$$. Chứng minh rằng: $$AH, BF, CE$$ đồng quy.

**Lời giải.** Gọi $$K = AB \cap ME$$ và $$L = AC \cap MF$$, đường thẳng qua $$B$$ vuông góc với $$CE$$, cắt $$AH$$ tại $$I$$. Ta có $$\angle AIB = \angle MCE$$ và $$\angle ABI = \angle MEC$$ nên $$\triangle AIB \sim \triangle MCE$$. Do đó $$\frac{AI}{AB} = \frac{MC}{ME}$$.

![Hình minh họa Ví dụ 17](/public/epsilon/so-18/figures/fig16-17.svg)

Mặt khác

$$\frac{BM}{BC} = \frac{[ABM]}{[ACM]} = \frac{MK \cdot AB}{ML \cdot AC}, \qquad \frac{EM}{FM} = \frac{\frac{AM^2}{KM}}{\frac{AM^2}{LM}} = \frac{LM}{KM}.$$

Do đó

$$\frac{BM}{FM} = \frac{BM}{CM} \cdot \frac{CM}{EM} \cdot \frac{EM}{FM} = \frac{KM \cdot AB}{LM \cdot AC} \cdot \frac{AI}{AB} \cdot \frac{LM}{KM} = \frac{AI}{AC}.$$

Kết hợp với $$\angle IAC = \angle BMF$$ suy ra $$\triangle AIC \sim \triangle MBF$$. Từ đó dễ dàng có được $$CI \perp BF$$. Vậy $$AH, BF, CE$$ đồng quy tại trực tâm tam giác $$IBC$$.

### 6.2. Các bài tập đề nghị

Bạn đọc hãy giải một số bài tập sau để rèn luyện thêm:

**Bài tập 18 (TTT2).** Về phía ngoài tam giác $$ABC$$ ta dựng các tam giác vuông đồng dạng $$ABE$$ và $$ACF$$ ($$\angle ABE = \angle ACF = 90^\circ$$). Chứng minh rằng $$BF, CE$$ và đường cao $$AH$$ của tam giác đồng quy.

**Bài tập 19 (Lê Viết Ân).** Cho tam giác $$ABC$$ nhọn, nội tiếp đường tròn $$(O)$$ và $$H$$ là trực tâm của tam giác. $$AH$$ cắt $$BC$$ tại $$D$$. Đường tròn ngoại tiếp tam giác $$AOH$$ cắt $$(O)$$ tại $$G$$ khác $$A$$. Qua $$H$$ kẻ đường thẳng vuông góc với $$OH$$, cắt $$BC$$ tại $$E$$. Gọi $$M$$ là trung điểm của $$GH$$; $$DM$$ cắt $$EG$$ tại $$N$$ và $$K$$ là trực tâm của tam giác $$GDH$$. Chứng minh rằng $$KN \parallel OH$$.

**Bài tập 20 (TTT2).** Cho tam giác $$ABC$$ vuông ở $$A$$, ngoại tiếp đường tròn $$(I; r)$$. Kẻ đường cao $$AH$$, gọi $$M$$ là trung điểm của $$BC$$, $$Q$$ là giao điểm của $$AH$$ và $$MI$$, $$E$$ và $$F$$ lần lượt là hình chiếu của $$A$$ trên $$IB$$ và $$IC$$. Chứng minh rằng $$AQ = EF$$.

**Bài tập 21.** Cho tam giác $$ABC$$ với trung tuyến $$AM$$. Đường tròn đường kính $$AM$$ cắt $$BC, CA, AB$$ theo thứ tự lần thứ hai tại $$D, E, F$$. Chứng minh rằng $$AD, BE, CF$$ đồng quy.

**Bài tập 22 (IMO 2012).** Cho $$ABC$$ là tam giác nhọn với trực tâm $$H$$, và $$W$$ là một điểm nằm trên cạnh $$BC$$. Gọi $$M$$ và $$N$$ theo thứ tự là chân đường cao hạ từ các đỉnh $$B$$ và $$C$$. Gọi $$\omega_1$$ là đường tròn ngoại tiếp tam giác $$BWN$$, và $$X$$ là điểm trên $$\omega_1$$ sao cho $$WX$$ là đường kính. Tương tự, gọi $$\omega_2$$ là đường tròn ngoại tiếp tam giác $$CWM$$, và $$Y$$ là điểm trên $$\omega_2$$ sao cho $$WY$$ là đường kính. Chứng minh rằng $$X, Y$$ và $$H$$ thẳng hàng.

## Tài liệu tham khảo

1. *Tài liệu chuyên toán hình học 10*, Đoàn Quỳnh, Văn Như Cương, Trần Nam Dũng, Nguyễn Minh Hà, Đỗ Thanh Sơn, Lê Bá Khánh Trình.
2. <https://artofproblemsolving.com/community/c6h1497688p8819767>
3. <https://artofproblemsolving.com/community/c6h1391916p7767007>
4. <https://artofproblemsolving.com/community/c6h1708869p11011491>
5. <https://artofproblemsolving.com/community/c6h1694248p10849645>
6. <https://artofproblemsolving.com/community/c6h1685247p10754378>
7. <https://artofproblemsolving.com/community/c6h406967p2272760>
8. <https://artofproblemsolving.com/community/c6h1468151p8509518>
9. <https://artofproblemsolving.com/community/c6h1449744p8307127>
10. Các tạp chí *Toán Học Tuổi Trẻ* và *Toán Tuổi Thơ 2*.
