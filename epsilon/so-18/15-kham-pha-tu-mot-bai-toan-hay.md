---
layout: epsilon_article
issue_slug: "so-18"
slug: "15-kham-pha-tu-mot-bai-toan-hay"
section: "Hình học"
title: "Khám phá từ một bài toán hay"
author: "Nguyễn Duy Phước"
pages: "130–146"
year: 2020
lang: vi
permalink: /epsilon/so-18/kham-pha-tu-mot-bai-toan-hay/
---

*Nguyễn Duy Phước (Trường Trung học phổ thông Chuyên Quốc Học – Huế)*

**Tóm tắt.** Bài viết này là kết quả của những khám phá, mở rộng mà tác giả đã khai thác được từ một bài toán có cấu hình đơn giản. Qua đó, xin chia sẻ với bạn đọc một cách học toán, đặc biệt là với phân môn hình học của bản thân tác giả theo hướng khai thác bài toán ban đầu để hiểu thêm về bài toán đó. Cụ thể ta đi đến nội dung bài toán sau.

## 1. Bài toán mở đầu

**Bài toán 1.** Cho tam giác $$ABC$$. Đường thẳng qua $$B, C$$ lần lượt vuông góc với $$AB, AC$$ theo thứ tự cắt đường thẳng qua $$A$$ vuông góc với $$BC$$ tại $$X, Y$$. Đường tròn đường kính $$XY$$ lần lượt cắt $$BX, CY$$ lần thứ hai tại $$Z, T$$. Chứng minh rằng $$ZT$$ đi qua trực tâm của tam giác $$ABC$$.

**Lời giải.**

*Cách 1.* Gọi $$S$$ là giao điểm của $$BX$$ và $$CY$$, $$K$$ là hình chiếu của $$S$$ lên $$XY$$, $$H$$ là trực tâm của tam giác $$ABC$$.

Ta có $$\angle AKS = \angle ABS = \angle ACS = 90^\circ$$ nên năm điểm $$A, B, C, K, S$$ cùng nằm trên đường tròn đường kính $$AS$$. Từ đó, dễ thấy tứ giác $$BHCS$$ là hình bình hành. Nên $$SH$$ chia đôi $$BC$$. Mặt khác $$SK \perp XY$$, $$XY \perp BC$$, suy ra $$SK \parallel BC$$.

Do đó $$S(KH, BC) = -1$$, suy ra $$S(KH, XY) = -1$$ nên $$(KH, XY) = -1$$.

Dễ thấy $$SK, YZ, XT$$ là các đường cao của tam giác $$SXY$$ nên $$SK, YZ, XT$$ đồng quy. Lại có $$(KH, XY) = -1$$. Vậy ba điểm $$Z, T, H$$ thẳng hàng.

![Hình minh họa Bài toán 1](/public/epsilon/so-18/figures/fig15-1.svg)

*Cách 2.* Ta kí hiệu các điểm tương tự như ở cách 1.

Ta có $$\angle SKY = \angle SZY = 90^\circ$$ nên tứ giác $$SZKY$$ nội tiếp suy ra $$\angle BZK = \angle KYS$$. Vì $$BH \perp CA$$, $$CY \perp CA$$ nên $$BH \parallel CY$$ do đó $$\angle KYS = \angle HYC = \angle BHY = \angle BHK$$.

Dẫn đến $$\angle BZK = \angle BHK$$. Suy ra tứ giác $$BHZK$$ là tứ giác nội tiếp. Nên ta có biến đổi góc

$$\angle KHZ = \angle KBZ = \angle KBS = \angle KAS.$$

Vì vậy $$HZ \parallel AS$$. Chứng minh tương tự, ta được $$HT \parallel AS$$. Vậy ba điểm $$Z, T, H$$ thẳng hàng.

![Hình minh họa Nhận xét 1 của Bài toán 1](/public/epsilon/so-18/figures/fig15-2.svg)

**Nhận xét 1.** Từ hai cách chứng minh trên, ta rút ra được hai hệ quả sau: $$(KH, XY) = -1$$ và ba điểm $$Z, T, H$$ cùng nằm trên đường thẳng song song với $$AS$$. Tuy hai hệ quả này khá đơn giản nhưng nó đóng vai trò khá quan trọng cho những bài toán tiếp theo.

Tiếp theo sẽ là những vấn đề được khai thác từ bài toán 1 này.

## 2. Một số bài toán

**Bài toán 2.** Cho tam giác $$ABC$$, $$H$$ là trực tâm. Đường thẳng qua $$B, C$$ lần lượt vuông góc với $$AB, AC$$ theo thứ tự cắt $$AH$$ tại $$X, Y$$. Chứng minh rằng $$BC$$ là trục đẳng phương của đường tròn đường kính $$XY$$ và đường tròn $$(H; 0)$$.

**Lời giải.** Gọi $$D$$ là giao điểm của $$AH$$ và $$BC$$, $$K$$ là giao điểm thứ hai của $$AH$$ và đường tròn ngoại tiếp tam giác $$ABC$$. Khi đó, ta có kết quả quen thuộc $$H$$ và $$K$$ đối xứng nhau qua $$BC$$ hay $$D$$ là trung điểm của $$HK$$.

Theo cách 1 ở bài toán 1, ta đã chứng minh được $$(HK, XY) = -1$$. Lại có $$D$$ là trung điểm của $$HK$$ nên $$DH^2 = \overline{DX}\cdot\overline{DY}$$ (hệ thức Newton), suy ra phương tích từ $$D$$ đến đường tròn đường kính $$XY$$ bằng phương tích từ $$D$$ đến đường tròn $$(H; 0)$$. Do đó trục đẳng phương của đường tròn đường kính $$XY$$ và đường tròn $$(H; 0)$$ đi qua điểm $$D$$.

Ta nhận thấy tâm của đường tròn đường kính $$XY$$ chính là trung điểm của $$XY$$, $$BC$$ đi qua $$D$$ và $$BC \perp XY$$.

Vậy $$BC$$ là trục đẳng phương của đường tròn đường kính $$XY$$ và đường tròn $$(H; 0)$$.

![Hình minh họa Bài toán 2](/public/epsilon/so-18/figures/fig15-3.svg)

**Bài toán 3.** Cho tam giác $$ABC$$, trực tâm $$H$$. Đường thẳng qua $$B, C$$ lần lượt vuông góc với $$AB, AC$$ theo thứ tự cắt $$AH$$ tại $$X, Y$$. Đường tròn đường kính $$XY$$ lần lượt cắt đường tròn $$(BHX)$$, $$(CHY)$$ lần thứ hai tại $$Z, T$$. $$ZX, TY$$ lần lượt cắt $$BC$$ tại $$Q, P$$. Gọi $$U$$ là giao điểm của $$HP$$ và $$ZX$$, $$V$$ là giao điểm của $$TY$$ và $$HQ$$.

a) Chứng minh rằng bốn điểm $$Z, T, U, V$$ cùng nằm trên một đường tròn. Gọi đường tròn đó là $$(\omega)$$.

b) Chứng minh rằng đường tròn $$(\omega)$$ tiếp xúc với $$AH$$.

**Lời giải.** a) Theo bài toán 2 thì $$BC$$ là trục đẳng phương của đường tròn đường kính $$XY$$ và đường tròn $$(H; 0)$$. Suy ra $$PH^2 = \overline{PT}\cdot\overline{PY}$$. Do đó $$PH$$ là tiếp tuyến của đường tròn $$(CHY)$$.

Nên $$\angle UHT = \angle PHT = \angle HYT = \angle XYT = \angle UZT$$ suy ra bốn điểm $$H, U, Z, T$$ cùng nằm trên một đường tròn. Chứng minh tương tự, ta được bốn điểm $$H, V, Z, T$$ cùng nằm trên một đường tròn.

Vậy năm điểm $$H, Z, T, U, V$$ cùng nằm trên một đường tròn $$(\omega)$$.

![Hình minh họa Bài toán 3](/public/epsilon/so-18/figures/fig15-4.svg)

b) Gọi $$D$$ là giao điểm của $$AH$$ và $$BC$$. Khi đó theo cách chứng minh ở bài toán 2 thì $$DH^2 = \overline{DX}\cdot\overline{DY}$$. Ta sẽ chứng minh ba điểm $$Z, T, D$$ thẳng hàng.

Ta đã có $$PH, QH$$ lần lượt là tiếp tuyến của đường tròn ngoại tiếp tam giác $$CHY, BHX$$. Suy ra $$\angle QHD = \angle QHX = \angle HBX$$, $$\angle PHD = \angle PHY = \angle HCY$$. Mặt khác do $$BH \parallel CY$$ (do cùng vuông góc với $$AC$$), $$CH \parallel BX$$ (do cùng vuông góc với $$AB$$) và ba điểm $$H, X, Y$$ thẳng hàng nên $$\angle HBX = \angle HCY$$. Do đó $$\angle QHD = \angle PHD$$ nên $$HD$$ là tia phân giác của góc $$PHQ$$. Lại có $$HD \perp PQ \equiv BC$$.

Vì vậy $$HD$$ là đường trung trực của $$PQ$$ hay $$P$$ là điểm đối xứng với $$Q$$ qua $$HD$$ dẫn đến $$\angle DQX = \angle DPX$$.

Ta có $$\angle PTX = 180^\circ - \angle XTY = 180^\circ - 90^\circ = 90^\circ = \angle PDX$$ nên tứ giác $$PDTX$$ nội tiếp, $$\angle YZQ = \angle YZX = 90^\circ = \angle YDQ$$ nên tứ giác $$YZDQ$$ nội tiếp. Suy ra ta có biến đổi góc

$$\angle ZTX = \angle ZYX = \angle ZYD = \angle ZQD = \angle XQD = \angle XPD = \angle DTX.$$

Vì thế, ba điểm $$Z, T, D$$ thẳng hàng. Do đó $$DZ \cdot DT = DX \cdot DY = DH^2$$. Vậy đường tròn $$(\omega) \equiv (HZT)$$ tiếp xúc với $$DH$$ hay $$(\omega)$$ tiếp xúc với $$AH$$.

**Nhận xét 2.** Chúng ta có thể chứng minh $$UV \parallel DH$$ bằng cách sử dụng bổ đề Reim vào đường tròn $$(\omega)$$ và đường tròn đường kính $$XY$$ (khi đó $$UV \parallel XY \equiv DH$$). Sau đó, sử dụng yếu tố $$P$$ và $$Q$$ là hai điểm đối xứng với nhau qua $$DH$$ thì bằng biến đổi góc đơn giản ta cũng chỉ ra được $$(\omega) \equiv (HUV)$$ tiếp xúc với $$DH \equiv AH$$.

**Bài toán 4.** Cho tam giác $$ABC$$. Gọi $$D$$ là hình chiếu của $$A$$ lên $$BC$$. Đường thẳng qua $$B, C$$ lần lượt vuông góc với $$AB, AC$$ theo thứ tự cắt $$AD$$ tại $$X, Y$$. $$BX, CY$$ lần lượt cắt lại đường tròn đường kính $$XY$$ tại $$E, F$$. $$(BEC)$$, $$(BFC)$$ lần lượt cắt đường tròn đường kính $$XY$$ tại các điểm thứ hai là $$U, V$$.

a) Chứng minh rằng đường tròn ngoại tiếp tam giác $$UVD$$ đi qua trực tâm của tam giác $$ABC$$.

b) $$(BEC)$$ cắt $$AC$$ tại $$Q$$ khác $$C$$, $$(BFC)$$ cắt $$AB$$ tại $$P$$ khác $$B$$. Chứng minh rằng $$PQ$$ tiếp xúc với đường tròn $$(UVD)$$.

**Lời giải.** a) Gọi $$H$$ là trực tâm của tam giác $$ABC$$, $$S$$ là giao điểm của $$BH$$ và $$CX$$. Trước tiên, ta sẽ chứng minh ba điểm $$U, X, C$$ thẳng hàng; ba điểm $$B, V, Y$$ thẳng hàng. Gọi $$U'$$ là giao điểm thứ hai của $$CX$$ và đường tròn đường kính $$XY$$. Ta có

$$\angle YU'C = \angle YU'X = 90^\circ = \angle YDC, \qquad \angle YEB = \angle YEX = 90^\circ = \angle YDB.$$

Suy ra các tứ giác $$YU'DC$$, $$YEDB$$ nội tiếp. Do đó $$XU' \cdot XC = XD \cdot XY = XE \cdot XB$$. Vì thế tứ giác $$BU'EC$$ nội tiếp suy ra $$U \equiv U'$$ hay ba điểm $$C, X, U$$ thẳng hàng. Chứng minh tương tự, ta được ba điểm $$B, V, Y$$ thẳng hàng.

Ta đã có tứ giác $$YUDC$$ nội tiếp nên $$\angle UDY = \angle UCY$$. Mặt khác $$BH \parallel CY$$ (do cùng vuông góc với $$AC$$) nên $$\angle HSU = \angle UCY$$. Do đó $$\angle UDY = \angle HSU$$. Khi đó tứ giác $$SHDU$$ nội tiếp.

Theo bài toán 2 thì $$BC$$ là trục đẳng phương của đường tròn đường kính $$(XY)$$ và đường tròn $$(H; 0)$$. Suy ra $$BH^2 = BV \cdot BY$$ vì thế ta dễ dàng chứng minh được hai tam giác $$BHV$$ và $$BYH$$ đồng dạng theo trường hợp c - g - c. Do đó $$\angle SHV = \angle BHV = \angle BYH = \angle VYX = \angle SUV$$ nên tứ giác $$HSUV$$ nội tiếp.

Vậy năm điểm $$S, H, V, U, D$$ đồng viên hay $$(UVD)$$ đi qua $$H$$.

![Hình minh họa Bài toán 4](/public/epsilon/so-18/figures/fig15-5.svg)

b) Gọi $$A'$$ là giao điểm của $$BX$$ và $$CY$$. Theo bài toán 1 thì ba điểm $$H, E, F$$ thẳng hàng và ba điểm $$H, E, F$$ cùng nằm trên đường thẳng song song với $$AA'$$. Dễ thấy $$AA'$$ là đường kính của đường tròn ngoại tiếp tam giác $$ABC$$.

Ta có biến đổi góc: $$\angle BPF = \angle BCF = \angle BCA' = \angle BAA'$$ suy ra $$PF \parallel AA'$$. Lại có cát tuyến $$\overline{HEF} \parallel AA'$$. Suy ra bốn điểm $$P, H, E, F$$ thẳng hàng. Chứng minh tương tự, ta được bốn điểm $$Q, H, E, F$$ thẳng hàng.

Gọi $$T$$ là giao điểm của $$UV$$ và $$EF$$. Áp dụng định lý Pascal cho 6 điểm $$U, E, Y, F, V, X$$ với chú ý $$UV \cap EF = T$$, $$EX \cap VY = B$$, $$UX \cap FY = C$$ ta có ba điểm $$B, T, C$$ thẳng hàng.

Theo bài toán 2 thì $$BC$$ là trục đẳng phương của đường tròn $$(XY)$$ và đường tròn $$(H; 0)$$. Khi đó, ta được $$TH^2 = TU \cdot TV$$. Vậy $$TH$$ là tiếp tuyến của đường tròn $$(HUV) \equiv (UVD)$$ hay $$PQ$$ tiếp xúc với $$(UVD)$$ tại $$H$$.

**Bài toán 5.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. Đường thẳng qua $$B, C$$ lần lượt vuông góc với $$AB, AC$$ theo thứ tự cắt đường thẳng qua $$A$$ vuông góc với $$BC$$ tại $$X, Y$$. $$M, N$$ lần lượt là trung điểm của $$BX, CY$$. $$OM, ON$$ lần lượt cắt $$AB, AC$$ tại $$P, Q$$.

a) Chứng minh rằng bốn điểm $$A, P, Q, O$$ cùng nằm trên một đường tròn.

b) Chứng minh rằng các đường tròn $$(O)$$, $$(APQ)$$, $$(PM)$$, $$(QN)$$ và $$(OMN)$$ cùng đi qua một điểm.

**Lời giải.** a) Gọi $$Z$$ là hình chiếu vuông góc của $$A$$ lên $$BC$$, $$K$$ là giao điểm của $$BX$$ và $$CY$$. Dễ thấy $$AK$$ là đường kính của đường tròn $$(O)$$, $$Z$$ thuộc đường tròn đường kính $$BX$$ và đường tròn đường kính $$CY$$. Gọi $$D$$ là giao điểm thứ hai của đường tròn đường kính $$BX$$ và đường tròn đường kính $$CY$$.

Ta có $$\angle BDC = \angle BDZ + \angle ZDC = \angle BXZ + \angle ZYC = \angle KXY + \angle XYK = 180^\circ - \angle XKY = \angle BKC$$. Suy ra $$D$$ nằm trên đường tròn $$(KBC) \equiv (O)$$.

Dễ thấy $$MB = MD$$, $$OB = OD$$ suy ra $$OM$$ là đường trung trực của $$BD$$ hay $$B$$ và $$D$$ đối xứng nhau qua $$OM$$. Suy ra $$\angle MOD = \frac{\angle BOD}{2} = \angle BKD = \angle MKD$$ nên tứ giác $$OMDK$$ nội tiếp hay $$M$$ thuộc đường tròn $$(OKD)$$. Chứng minh tương tự, ta được $$N$$ nằm trên đường tròn $$(OKD)$$.

Từ đó suy ra $$\angle POQ = 180^\circ - \angle MON = 180^\circ - \angle MKN = \angle BKC = 180^\circ - \angle BAC = 180^\circ - \angle PAQ$$. Vậy bốn điểm $$A, P, Q, O$$ cùng nằm trên một đường tròn.

![Hình minh họa Bài toán 5](/public/epsilon/so-18/figures/fig15-6.svg)

b) Ta đã chứng minh được $$B$$ và $$D$$ đối xứng nhau qua $$OM$$. Mặt khác $$\angle MBP = 90^\circ$$ suy ra $$\angle MDP = 90^\circ$$ nên $$D$$ thuộc đường tròn đường kính $$PM$$. Chứng minh tương tự, ta được $$D$$ thuộc đường tròn đường kính $$QN$$. Ta có biến đổi góc

$$\angle APD = \angle BPD = 2\angle MPD = 2\angle MBD = 2\angle KBD = 2\angle KAD = 2(90^\circ - \angle AKD) = 180^\circ - 2\angle AKD = 180^\circ - \angle AOD.$$

Do đó tứ giác $$APDO$$ nội tiếp hay $$D$$ nằm trên đường tròn $$(APO) \equiv (APQ)$$. Vậy các đường tròn $$(O)$$, $$(APQ)$$, $$(PM)$$, $$(QN)$$ và $$(OMN)$$ cùng đi qua điểm $$D$$.

**Nhận xét 3.** Từ bài toán này, chúng ta có thể chứng minh được trực tâm của tam giác $$OMN$$ nằm trên $$BC$$. Lúc này, đường thẳng đi qua $$B$$ và $$C$$ chính là đường thẳng Steiner của tam giác $$OMN$$ ứng với điểm $$D$$.

**Bài toán 6.** Cho tam giác $$ABC$$, $$D$$ là chân đường cao hạ từ $$A$$ xuống $$BC$$, $$D'$$ là điểm đối xứng với $$D$$ qua trung điểm của $$BC$$. Đường thẳng qua $$B, C$$ lần lượt vuông góc với $$AB, AC$$ theo thứ tự cắt $$AD$$ tại $$X, Y$$. Gọi $$M$$ là trung điểm của $$XY$$. Gọi $$N$$ là giao điểm của $$BX$$ và $$CM$$, $$P$$ là giao điểm của $$BM$$ và $$CY$$. Chứng minh rằng ba điểm $$N, P, D'$$ thẳng hàng.

**Lời giải.** Gọi $$A'$$ là giao điểm của $$BX$$ và $$CY$$. Dễ thấy $$AA'$$ là đường kính của đường tròn ngoại tiếp tam giác $$ABC$$.

Vì $$D'$$ là điểm đối xứng với $$D$$ qua trung điểm của $$BC$$, $$AA'$$ là đường kính của $$(ABC)$$ nên $$A'D' \perp BC$$. Mặt khác $$XY \perp BC$$. Suy ra $$XY \parallel A'D'$$. Lại có $$M$$ là trung điểm của $$XY$$. Do đó $$A'(D'M, XY) = -1$$ suy ra $$A'(D'M, BC) = -1$$. Từ đó, dễ dàng chỉ ra được $$BA'$$, $$CM$$ và $$PD'$$ đồng quy. Mà $$N$$ là giao điểm của $$BA'$$, $$CM$$. Vậy ba điểm $$N, P, D'$$ thẳng hàng.

![Hình minh họa Bài toán 6](/public/epsilon/so-18/figures/fig15-7.svg)

**Bài toán 7.** Cho tam giác $$ABC$$. Đường thẳng qua $$B, C$$ lần lượt vuông góc với $$AB, AC$$ theo thứ tự cắt đường thẳng qua $$A$$ vuông góc với $$BC$$ tại $$X, Y$$. Gọi $$P$$ là điểm đối xứng với $$X$$ qua $$AB$$, $$Q$$ là điểm đối xứng với $$Y$$ qua $$AC$$. Chứng minh rằng $$PQ$$ đi qua trực tâm của tam giác $$ABC$$.

**Lời giải.** Gọi $$H$$ là trực tâm của tam giác $$ABC$$, $$F$$ là điểm đối xứng với $$H$$ qua $$AB$$, $$M$$ là trung điểm của $$BC$$, $$AM$$ cắt $$CH$$ tại $$N$$, $$S$$ là giao điểm của $$CH$$ và $$AB$$.

Vì $$F$$ là điểm đối xứng với $$H$$ qua $$AB$$ nên ba điểm $$F, H, C$$ thẳng hàng. Lại có $$P$$ đối xứng với $$X$$ qua $$AB$$ nên theo tính chất đối xứng trục thì ba điểm $$A, F, P$$ thẳng hàng và $$AB, PH, XF$$ đồng quy tại $$T$$. Ta cũng có $$B$$ là trung điểm của $$PX$$.

![Hình minh họa Bài toán 7](/public/epsilon/so-18/figures/fig15-8.svg)

Áp dụng định lý Menelaus vào tam giác $$ABM$$ với ba điểm $$S, N, C$$ thẳng hàng

$$\frac{SA}{SB} \cdot \frac{NM}{NA} \cdot \frac{CB}{CM} = 1.$$

Tương đương $$\frac{NM}{NA} = \frac{CM}{CB} \cdot \frac{SB}{SA} = \frac{1}{2} \cdot \frac{HX}{HA}$$.

Áp dụng định lý Menelaus vào tam giác $$ABX$$ với ba điểm $$P, T, H$$ thẳng hàng

$$\frac{TB}{TA} \cdot \frac{HA}{HX} \cdot \frac{PX}{PB} = 1.$$

Tương đương $$\frac{TB}{TA} = \frac{HX}{HA} \cdot \frac{PB}{PX} = \frac{1}{2} \cdot \frac{HX}{HA}$$.

Suy ra $$\frac{NM}{NA} = \frac{TB}{TA} \left(= \frac{1}{2} \cdot \frac{HX}{HA}\right)$$. Do đó $$TN \parallel BM$$. Mặt khác $$AH \perp BM$$. Nên $$AH \perp TN$$, ta cũng có $$NH \perp AT$$. Vì thế $$H$$ là trực tâm của tam giác $$ATN$$. Như vậy $$TH \perp AN$$ hay $$PH \perp AM$$. Chứng minh tương tự, ta được $$QH \perp AM$$.

Vậy ba điểm $$P, H, Q$$ cùng nằm trên một đường thẳng vuông góc $$AM$$.

**Bài toán 8.** Cho tam giác $$ABC$$, $$H$$ là trực tâm. Đường thẳng qua $$B, C$$ lần lượt vuông góc với $$AB, AC$$ theo thứ tự cắt $$AH$$ tại $$P, Q$$. Gọi $$(\omega)$$ là một đường tròn qua $$H$$ và tiếp xúc với $$AH$$. $$(\omega)$$ lần lượt cắt đường tròn $$(BPH)$$, $$(CQH)$$ tại các điểm thứ hai là $$X, Y$$. Gọi $$Z$$ là giao điểm của $$BX$$ và $$CY$$. Chứng minh rằng đường tròn $$(XYZ)$$ tiếp xúc với $$(BPH)$$, $$(CQH)$$.

**Lời giải.** *(Lê Viết Ân, GV trường PTNK, thành phố Hồ Chí Minh)* Gọi $$E$$ là giao điểm thứ hai của đường tròn $$(CHQ)$$ và $$AC$$, $$F$$ là giao điểm thứ hai của đường tròn $$(BHP)$$ và $$AB$$.

![Hình minh họa Bài toán 8](/public/epsilon/so-18/figures/fig15-9.svg)

Do $$\angle FBP = 90^\circ$$ nên $$\angle FHP = 90^\circ$$ suy ra $$HF \perp HP \equiv AH$$. Chứng minh tương tự, ta được $$HE \perp AH$$. Do đó ba điểm $$H, E, F$$ thẳng hàng và ta cũng chỉ ra được cát tuyến $$\overline{EHF} \parallel BC$$.

Gọi $$K$$ là giao điểm thứ hai của đường tròn $$(\omega)$$ và $$EF$$. Vì $$(\omega)$$ tiếp xúc với $$AH$$ nên tâm của $$(\omega)$$ nằm trên $$EF$$ nên $$HK$$ là đường kính của $$(\omega)$$. Đến đây, kẻ $$KM \perp CH$$ tại $$M$$, $$KN \perp BH$$ tại $$N$$ do đó $$M, N$$ thuộc đường tròn $$(\omega)$$.

Ta có $$KM \parallel BF$$ (do cùng vuông góc với $$HC$$) nên theo bổ đề Reim thì ba điểm $$B, X, M$$ thẳng hàng. Chứng minh tương tự, ta được ba điểm $$C, Y, N$$ thẳng hàng.

Gọi $$T$$ là giao điểm thứ hai của đường tròn ngoại tiếp tam giác $$XYZ$$ và $$HY$$. Khi đó, ta có biến đổi góc

$$\angle YTZ = \angle YXZ = \angle YXM = \angle YHM = \angle YHC.$$

Nên $$ZT \parallel CH$$. Do đó đường tròn $$(XYZ) \equiv (YTZ)$$ tiếp xúc với $$(YHC) \equiv (CHQ)$$. Chứng minh tương tự, ta được đường tròn $$(XYZ)$$ tiếp xúc với $$(BHP)$$. Vậy đường tròn $$(XYZ)$$ tiếp xúc với $$(BHP)$$, $$(CHQ)$$.

**Nhận xét 4.** Tác giả Lê Viết Ân đã phát hiện được hai kết quả sau từ bài toán:

1) Tâm của đường tròn ngoại tiếp tam giác $$XYZ$$ thuộc một elip cố định khi đường tròn $$(\omega)$$ thay đổi.

2) Nếu cho đường tròn $$(\omega)$$ tiếp xúc với $$BC$$ thì đường tròn ngoại tiếp tam giác $$XYZ$$ tiếp xúc với đường tròn ngoại tiếp tam giác $$ABC$$. Sau một hồi biến đổi cấu hình, ta có bài toán tổng quát hơn sau:

Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$; $$E, F$$ lần lượt nằm trên $$CA, AB$$. $$P$$ là điểm bất kì trên $$EF$$. Một đường tròn đi qua $$P$$ và tiếp xúc với $$BC$$ lần lượt cắt $$(BPF)$$, $$(CPE)$$ tại các điểm thứ hai là $$X, Y$$. Gọi $$Z$$ là giao điểm của $$BX$$ và $$CY$$. Chứng minh rằng đường tròn ngoại tiếp tam giác $$XYZ$$ tiếp xúc với đường tròn $$(O)$$.

Lời giải cho bài toán này xin dành cho bạn đọc.

Chúng ta tiếp tục với bài toán tiếp theo.

**Bài toán 9.** Cho tam giác $$ABC$$. Đường thẳng qua $$B, C$$ lần lượt vuông góc với $$AB, AC$$ theo thứ tự cắt đường thẳng qua $$A$$ vuông góc với $$BC$$ tại $$X, Y$$. Đường tròn đường kính $$XY$$ lần lượt cắt $$BX, CY$$ lần thứ hai tại $$Z, T$$. $$ZT$$ lần lượt cắt $$AX$$, $$(BHX)$$, $$(CHY)$$ tại $$H, P, Q$$ ($$P, Q$$ khác $$H$$). $$BP$$ cắt $$CQ$$ tại $$R$$. Chứng minh rằng đường tròn $$(PQR)$$ tiếp xúc với $$XY$$.

**Lời giải.** Gọi $$E$$ là giao điểm thứ hai của $$(CHY)$$ và $$AC$$, $$F$$ là giao điểm thứ hai của $$(BHX)$$ và $$AB$$, $$K$$ là giao điểm của $$BX$$ và $$CY$$. Khi đó theo bài toán 1 thì $$H$$ là trực tâm của tam giác $$ABC$$ và cát tuyến $$HZT \parallel AK$$.

Dễ thấy ba điểm $$H, E, F$$ thẳng hàng và cát tuyến $$EHF \parallel BC$$. Ta có

$$\angle BFX = \angle BHX = \angle ACB = \angle AKB = \angle AKX.$$

Suy ra tứ giác $$AFXK$$ nội tiếp. Chứng minh tương tự, ta được tứ giác $$AEKY$$ nội tiếp.

Gọi $$P'$$ là giao điểm thứ hai của $$FK$$ và đường tròn $$(BHX)$$. Thì ta có $$\angle XHP' = \angle XFP' = \angle XFK = \angle XAK$$ nên $$HP' \parallel AK$$. Lại có cát tuyến $$HZT \parallel AK$$. Suy ra bốn điểm $$H, Z, T, P'$$ thẳng hàng. Do đó $$P \equiv P'$$ hay nói cách khác ba điểm $$K, P, F$$ thẳng hàng. Chứng minh tương tự, ta được ba điểm $$Q, K, E$$ thẳng hàng.

![Hình minh họa Bài toán 9](/public/epsilon/so-18/figures/fig15-10.svg)

Gọi $$S$$ là hình chiếu vuông góc của $$K$$ lên $$XY$$. Theo bài toán 2, $$BC$$ là trục đẳng phương của đường tròn đường kính $$XY$$ và đường tròn $$(H; 0)$$ nên $$CH^2 = CT \cdot CY$$ dẫn đến $$\triangle CHT \sim \triangle CYH$$ (c - g - c) suy ra $$\angle CHT = \angle CYH$$.

Vì $$\angle KQY = \angle EQY = \angle ECY = 90^\circ = \angle KSY$$ nên tứ giác $$KSYQ$$ nội tiếp. Lại có $$\angle KYQ = \angle CYQ = \angle CHQ = \angle CHT = \angle CYH = \angle KYS$$ suy ra $$KS = KQ$$. Chứng minh tương tự, ta được $$KS = KP$$. Vì vậy $$KS = KP = KQ$$ suy ra $$K$$ là tâm đường tròn ngoại tiếp tam giác $$SPQ$$.

Tiếp tục biến đổi góc

$$\begin{aligned}
\angle PRQ &= 180^\circ - \angle RPQ - \angle RQP = 180^\circ - \angle HPB - \angle HQC \\
&= 180^\circ - \angle AFH - \angle AEH = \angle EAF = \angle BAC.
\end{aligned}$$

Do tam giác $$KPQ$$ cân tại $$K$$ nên $$\angle PKQ = 180^\circ - 2\angle KPQ = 180^\circ - 2\angle FPH = 180^\circ - \angle FBH = 2\angle BAC = 2\angle PRQ$$.

Suy ra $$K$$ là tâm của đường tròn ngoại tiếp tam giác $$PQR$$. Khi đó $$K$$ là tâm của đường tròn ngoại tiếp tứ giác $$PRQS$$. Mặt khác $$KS \perp XY$$. Vậy $$XY$$ tiếp xúc với đường tròn $$(PQR)$$ tại $$S$$.

**Bài toán 10.** Cho tam giác $$ABC$$. Đường thẳng qua $$B, C$$ lần lượt vuông góc với $$AB, AC$$ theo thứ tự cắt đường thẳng qua $$A$$ vuông góc với $$BC$$ tại $$X, Y$$. Đường tròn đường kính $$XY$$ lần lượt cắt $$BX, CY$$ tại $$E, F$$ ($$E$$ khác $$X$$, $$F$$ khác $$Y$$). Đường tròn đường kính $$XY$$ lần lượt cắt $$(BEC)$$, $$(BFC)$$ tại $$U, V$$ ($$U$$ khác $$E$$, $$V$$ khác $$F$$). $$K$$ là giao điểm của $$BC$$ và $$UV$$, $$KZ$$ tiếp xúc với đường tròn $$(XY)$$ tại $$Z$$. $$(BEC)$$ cắt $$AC$$ tại $$Q$$ khác $$C$$, $$(BFC)$$ cắt $$AB$$ tại $$P$$ khác $$B$$, đường thẳng qua $$A$$ song song với $$BC$$ cắt $$PQ$$ tại $$S$$. $$M$$ là điểm Miquel của tứ giác toàn phần $$(AB, BC, CA, PQ)$$. Chứng minh đường tròn $$(K, KZ)$$ tiếp xúc với đường tròn $$(ABC)$$ và $$(ASM)$$.

**Lời giải.** *(Phan Như Hải, học sinh trường THPT chuyên Lê Quý Đôn, Đà Nẵng)*

Gọi $$O$$ là tâm của đường tròn ngoại tiếp tam giác $$ABC$$. Rõ ràng $$BX, CY$$ và $$AO$$ đồng quy tại $$I$$ nằm trên đường tròn ngoại tiếp tam giác $$ABC$$.

Gọi $$D$$ là trung điểm của $$XY$$, $$H$$ là trực tâm của tam giác $$ABC$$, $$G$$ là giao điểm thứ hai của $$AH$$ và đường tròn ngoại tiếp tam giác $$ABC$$.

Ta có $$(HG, XY) = -1$$ nên theo hệ thức Newton thì $$DZ^2 = DX^2 = \overline{DG}\cdot\overline{DH}$$ dẫn đến $$DZ$$ tiếp xúc với đường tròn $$(HGZ)$$ hay nếu gọi $$K'$$ là tâm của đường tròn $$(HGZ)$$ thì $$K'$$ nằm trên $$BC$$ chính là trung trực của $$GH$$ và $$K'Z$$ vuông góc với $$DZ$$. Mà $$KZ$$ tiếp xúc với đường tròn $$(XY)$$ tại $$Z$$ nên $$KZ$$ cũng vuông góc với $$DZ$$ chứng tỏ $$K \equiv K'$$.

![Hình minh họa Bài toán 10](/public/epsilon/so-18/figures/fig15-11.svg)

Theo như cách chứng minh ở bài toán 4, ta có ba điểm $$U, X, C$$ thẳng hàng; ba điểm $$B, V, Y$$ thẳng hàng. Khi đó, áp dụng định lý Pascal cho 6 điểm $$U, E, Y, F, V, X$$ với chú ý $$EX \cap VY = B$$, $$UX \cap FY = C$$ ta có giao điểm của $$UV$$ và $$EF$$ nằm trên $$BC$$. Do $$K$$ là giao điểm của $$BC$$ và $$UV$$ nên $$K$$ cũng thuộc $$EF$$.

Theo bài toán 1 thì ba điểm $$H, E, F$$ thẳng hàng và cát tuyến $$HEF \parallel AI$$.

Ngoài ra, $$\angle QEB = \angle QCB = \angle AIB$$ nên $$QE \parallel AI$$, tương tự thì $$PF \parallel AI$$. Như vậy, ta có năm điểm $$H, E, F, P, Q$$ thẳng hàng và cùng nằm trên đường thẳng song song với $$AI$$. Thành thử $$HK \parallel AO$$ hay ba điểm $$O, K, G$$ thẳng hàng. Vậy đường tròn $$(K, KG)$$ tiếp xúc với $$(O)$$ tại $$G$$.

Bằng biến đổi góc đơn giản, ta chỉ ra được

$$\triangle ASP \sim \triangle HKB \sim \triangle GKB, \qquad \triangle AQP \sim \triangle HCB \sim \triangle GCB.$$

Suy ra $$\frac{SQ}{SP} = \frac{KC}{KB}$$. Xét phép vị tự quay tâm $$M$$ biến tam giác $$MQP$$ thành tam giác $$MBC$$ nên cũng biến $$S$$ thành $$K$$ dẫn đến $$\triangle MSQ \sim \triangle MKC$$ có được $$\angle SMQ = \angle KMC = \angle KQC$$ do đó $$\angle MSH = \angle SMQ + \angle SQM = \angle KQC + \angle SQM = \angle MQA = \angle MAH$$ nên tứ giác $$ASMH$$ nội tiếp. Lại có $$\angle SAH = 90^\circ$$ do đó tứ giác $$ASMH$$ nội tiếp đường tròn đường kính $$SH$$. Vì vậy đường tròn $$(K, KZ)$$ tiếp xúc với đường tròn $$(ASM)$$ tại $$H$$. Vậy đường tròn $$(K, KZ)$$ tiếp xúc với đường tròn $$(O)$$, $$(ASM)$$.

Chúng ta đã đi một hành trình khám phá bài toán ban đầu để đạt được nhiều bài toán mới. Thông qua bài viết này, tác giả muốn nhắn nhủ tới bạn đọc muốn học hình đạt được kết quả tốt thì một trong những cách là khai thác một bài toán nào đó theo nhiều khía cạnh khác nhau, khi đó ta sẽ thấy được vẻ đẹp trong mỗi bài toán cũng như tăng thêm kinh nghiệm cho bản thân trong mỗi chúng ta.

Sau đây, xin đề nghị đến bạn đọc những bài tập sau.

## 3. Bài tập đề nghị

**Bài tập 1.** Cho tam giác $$ABC$$, trực tâm $$H$$. Đường thẳng qua $$B, C$$ lần lượt vuông góc với $$AB, AC$$ theo thứ tự cắt $$AH$$ tại $$X, Y$$. Lấy $$E, F$$ trên đường tròn đường kính $$XY$$ sao cho $$BX = BE$$, $$CY = CF$$. $$XF, YE$$ lần lượt cắt $$BC$$ tại $$M, N$$.

a) Chứng minh rằng $$HM \parallel YE$$, $$HN \parallel XF$$.

b) Gọi $$P, Q, R, S$$ lần lượt là trung điểm của $$HM, HN, CA, AB$$. Chứng minh rằng $$PS, QR$$ và $$AH$$ đồng quy.

**Bài tập 2.** Cho tam giác $$ABC$$, $$D$$ là chân đường cao kẻ từ $$A$$ của tam giác $$ABC$$. Đường thẳng qua $$B, C$$ lần lượt vuông góc với $$AB, AC$$ theo thứ tự cắt $$AD$$ tại $$X, Y$$. Gọi $$M$$ là trung điểm của $$XY$$. $$N$$ là giao điểm của $$BX$$ và $$CM$$, $$P$$ là giao điểm của $$BM$$ và $$CY$$.

a) Chứng minh rằng đường thẳng nối trọng tâm của tam giác $$ABC$$ và tam giác $$MNP$$ vuông góc với $$BC$$.

b) Gọi $$U, V$$ lần lượt là trực tâm của tam giác $$XMN$$, tam giác $$YMP$$. Chứng minh rằng ba điểm $$D, U, V$$ thẳng hàng.

**Bài tập 3.** Cho tam giác $$ABC$$, $$H$$ là trực tâm. Đường thẳng qua $$B, C$$ lần lượt vuông góc với $$AB, AC$$ theo thứ tự cắt $$AH$$ tại $$X, Y$$. Đường tròn đường kính $$XY$$ lần lượt cắt $$CX, BY$$ tại $$E, F$$ ($$E$$ khác $$X$$, $$F$$ khác $$Y$$). Đường tròn $$(BEC)$$ cắt $$AC$$ tại $$Q$$ khác $$C$$, đường tròn $$(BFC)$$ cắt $$AB$$ tại $$P$$ khác $$B$$. Đường tròn $$(HEF)$$ lần lượt cắt $$(BEC)$$, $$(BFC)$$ tại $$U, V$$ ($$U$$ khác $$E$$, $$V$$ khác $$F$$). Gọi $$K$$ là giao điểm của $$PU$$ và $$QV$$. Chứng minh rằng $$HK$$ chia đôi $$BC$$.

**Bài tập 4.** Cho tam giác $$ABC$$. Đường thẳng qua $$B, C$$ lần lượt vuông góc với $$AB, AC$$ theo thứ tự cắt đường thẳng qua $$A$$ vuông góc với $$BC$$ tại $$X, Y$$. Một đường tròn $$(K)$$ thay đổi đi qua $$B, C$$ cắt $$CA, AB$$ tại $$E, F$$ ($$E$$ khác $$C$$, $$F$$ khác $$B$$). Gọi $$S$$ là giao điểm của $$FX$$ và $$EY$$. Chứng minh rằng $$S$$ di động trên một đường thẳng cố định khi $$(K)$$ thay đổi.

**Bài tập 5.** Cho tam giác $$ABC$$. Đường thẳng qua $$B, C$$ lần lượt vuông góc với $$AB, AC$$ theo thứ tự cắt đường thẳng qua $$A$$ vuông góc với $$BC$$ tại $$X, Y$$. Đường tròn đường kính $$XY$$ lần lượt cắt $$BX, CY$$ tại $$Z, T$$ ($$Z$$ khác $$X$$, $$T$$ khác $$Y$$). $$ZT$$ lần lượt cắt $$AX, CA, AB$$ tại $$H, M, N$$. Gọi $$K$$ là điểm sao cho $$KB = KC$$ và $$KH \perp ZT$$. Đường tròn $$(K, KH)$$ lần lượt cắt $$(BHN)$$, $$(CHM)$$ tại $$P, Q$$ khác $$H$$. Chứng minh rằng $$BP, CQ$$ và $$HK$$ đồng quy.

**Bài tập 6.** Cho tam giác $$ABC$$ có trực tâm $$H$$. Đường thẳng qua $$B, C$$ lần lượt vuông góc với $$AB, AC$$ theo thứ tự cắt $$AH$$ tại $$X, Y$$. Gọi $$P$$ là điểm đối xứng với $$X$$ qua $$BH$$, $$Q$$ là điểm đối xứng với $$Y$$ qua $$CH$$. Chứng minh rằng đường tròn ngoại tiếp tam giác $$HBC$$ và đường tròn ngoại tiếp tam giác $$HPQ$$ cắt nhau tại điểm thứ hai nằm trên đường trung tuyến kẻ từ $$A$$ của tam giác $$ABC$$.

**Bài tập 7.** Cho tam giác $$ABC$$. Đường thẳng qua $$B, C$$ lần lượt vuông góc với $$AB, AC$$ theo thứ tự cắt đường thẳng qua $$A$$ vuông góc với $$BC$$ tại $$X, Y$$. Đường tròn đường kính $$XY$$ lần lượt cắt $$BX, CY$$ tại $$Z, T$$ ($$Z$$ khác $$X$$, $$T$$ khác $$Y$$). $$ZT$$ cắt $$AX$$ tại $$H$$. Gọi $$\omega_1$$ là đường tròn qua $$B, H$$ và tiếp xúc với $$BC$$; $$\omega_2$$ là đường tròn qua $$C, H$$ và tiếp xúc với $$BC$$. Đường tròn đi qua $$H$$, có tâm nằm trên $$ZT$$ lần lượt cắt $$\omega_1$$ và $$\omega_2$$ tại $$P, Q$$ khác $$H$$. $$BP$$ cắt $$CQ$$ tại $$R$$. Chứng minh rằng đường tròn $$(PQR)$$ tiếp xúc với $$\omega_1$$ và $$\omega_2$$.

**Bài tập 8.** Cho hình bình hành $$ABCD$$. Đường thẳng qua $$A$$ vuông góc với $$BD$$ lần lượt cắt $$CD, CB$$ tại $$E, F$$. Gọi $$P$$ là điểm đối xứng với $$E$$ qua $$D$$, $$Q$$ là điểm đối xứng với $$F$$ qua $$B$$. Các đường thẳng qua $$A, P, Q$$ lần lượt vuông góc với $$AE, CD, CB$$ cắt nhau tạo thành tam giác $$XYZ$$. Chứng minh rằng đường tròn ngoại tiếp tam giác $$XYZ$$ tiếp xúc với đường tròn ngoại tiếp tam giác $$CDB$$.
