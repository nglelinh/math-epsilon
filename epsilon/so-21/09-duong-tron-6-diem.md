---
layout: epsilon_article
issue_slug: "so-21"
slug: "09-duong-tron-6-diem"
section: "TOÁN OLYMPIC"
title: "Đường tròn 6 điểm"
author: "Tống Hữu Nhân (Bác sĩ Bệnh viện Trưng Vương, Tp.HCM)"
pages: "99–108"
year: 2022
lang: vi
permalink: /epsilon/so-21/09-duong-tron-6-diem/
---

**Tóm tắt.** Một đường tròn bất kỳ có thể cắt 3 cạnh của một tam giác tại tối đa 6 điểm. Một trong những "đường tròn 6 điểm" nổi tiếng nhất chính là đường tròn Euler. Bài viết sẽ khai thác một số hướng chứng minh đường tròn Euler và tổng quát lên cho các đường tròn 6 điểm tương tự.

---

Trước tiên, để thuận tiện và gọn gàng lời giải cho các bài toán trong bài viết này, ta sẽ chứng minh tính chất sau.

**Tính chất 1.** *Cho tam giác $$\triangle ABC$$ có hai điểm $$X, X'$$ thuộc cạnh $$BC$$; hai điểm $$Y, Y'$$ thuộc cạnh $$CA$$; hai điểm $$Z, Z'$$ thuộc cạnh $$AB$$. Chứng minh rằng nếu các tứ giác $$YY'ZZ', ZZ'XX', XX'YY'$$ nội tiếp thì 6 điểm $$X, X', Y, Y', Z, Z'$$ đều cùng nằm trên một đường tròn.*

*Lời giải.* Giả sử 3 đường tròn $$(YY'ZZ'), (ZZ'XX'), (XX'YY')$$ đôi một phân biệt thì các trục đẳng phương của chúng là $$XX', YY', ZZ'$$ phải đồng quy hoặc đôi một song song (vô lý, do chúng tạo thành $$\triangle ABC$$). Do đó ít nhất 2 trong 3 đường tròn trên phải trùng nhau, suy ra cả 6 điểm $$X, X', Y, Y', Z, Z'$$ phải cùng nằm trên một đường tròn. $$\square$$

## 1. Đối song

Ta sẽ chứng minh đường tròn Euler bằng tính chất đối song.

**Bài toán 1 (Đường tròn Euler).** *Cho tam giác $$\triangle ABC$$ nội tiếp đường tròn $$(O)$$, có đường cao $$AD, BE, CF$$ đồng quy tại trực tâm $$H$$ và trung tuyến $$AM, BN, CP$$. Chứng minh rằng 6 điểm $$D, E, F, M, N, P$$ cùng nằm trên một đường tròn có tâm là trung điểm $$OH$$, gọi là **đường tròn Euler** của $$\triangle ABC$$.*

*Lời giải.* Theo tính chất đường trung bình thì $$NP \parallel BC$$, nên $$EF$$ đối song với $$NP$$, hay $$EFPN$$ nội tiếp, tương tự thì $$FDMP, DENM$$ nội tiếp. Theo tính chất 1, ta được 6 điểm $$D, E, F, M, N, P$$ cùng thuộc đường tròn $$(\omega)$$.

![Hình minh họa Đường tròn Euler](/public/epsilon/so-21/figures/fig09-1.svg)

Mặt khác, ta có $$EF$$ đối song với $$BC$$ nên $$OA \perp EF$$. Do đó, nếu gọi $$J, K$$ là trung điểm $$HO, HA$$ thì $$K$$ là tâm $$(AEF)$$ và theo tính chất đường trung bình, ta được $$JK \parallel OA$$. Suy ra $$JK \perp EF$$, hay $$J$$ thuộc trung trực $$EF$$. Tương tự thì $$J$$ cũng thuộc trung trực $$FD, DE$$, hay $$J$$ là tâm $$(\omega)$$. $$\square$$

Tiếp theo là một số mô hình đường tròn 6 điểm khác cũng khai thác ý tưởng đối song.

**Bài toán 2 (Đường tròn Lemoine thứ nhất).** *Cho tam giác $$\triangle ABC$$ có điểm Lemoine $$L$$. Đường thẳng qua $$L$$, đối song với $$BC$$ cắt cạnh $$AC, AB$$ tại $$X, X'$$; các điểm $$Y, Y'$$ và $$Z, Z'$$ định nghĩa tương tự. Chứng minh rằng 6 điểm $$X, X', Y, Y', Z, Z'$$ cùng nằm trên một đường tròn tâm $$L$$, gọi là **đường tròn Lemoine thứ nhất** của $$\triangle ABC$$.*

![Hình minh họa Đường tròn Lemoine thứ nhất](/public/epsilon/so-21/figures/fig09-2.svg)

*Lời giải.* Ta có $$XX'$$ đối song với $$BC$$, mà $$AL$$ là đối trung của $$\triangle ABC$$ nên là trung tuyến của $$\triangle AXX'$$, hay $$L$$ là trung điểm $$XX'$$. Tương tự thì $$L$$ là trung điểm $$YY', ZZ'$$.

Từ đó $$YZY'Z'$$ là hình bình hành, nên $$YZ' \parallel BC$$. Suy ra $$YZ'$$ đối song với $$XX'$$, hay $$XX'YZ'$$ nội tiếp. Tương tự thì $$YY'ZX', ZZ'XY'$$ nội tiếp. Theo tính chất 1, ta được 6 điểm $$X, X', Y, Y', Z, Z'$$ cùng thuộc đường tròn $$(\omega)$$.

Do đó, $$YZY'Z'$$ là hình chữ nhật, suy ra $$L$$ là tâm $$(\omega)$$. $$\square$$

**Bài toán 3 (Đường tròn Lemoine thứ hai).** *Cho tam giác $$\triangle ABC$$ nội tiếp đường tròn $$(O)$$, có điểm Lemoine $$L$$. Đường thẳng qua $$L$$, song song với $$BC$$ cắt cạnh $$AC, AB$$ tại $$X, X'$$; các điểm $$Y, Y'$$ và $$Z, Z'$$ định nghĩa tương tự. Chứng minh rằng 6 điểm $$X, X', Y, Y', Z, Z'$$ cùng nằm trên một đường tròn có tâm là trung điểm $$OL$$, gọi là **đường tròn Lemoine thứ hai** của $$\triangle ABC$$.*

![Hình minh họa Đường tròn Lemoine thứ hai](/public/epsilon/so-21/figures/fig09-3.svg)

*Lời giải.* Ta có $$LY \parallel AC, LZ' \parallel AB$$ nên $$AYLZ'$$ là hình bình hành. Do đó $$AL$$ đi qua trung điểm $$M$$ của $$YZ'$$.

Mà $$AL$$ là đối trung của $$\triangle ABC$$ nên $$YZ'$$ đối song với $$BC$$. Suy ra $$YZ'$$ đối song với $$XX'$$, hay $$XX'YZ'$$ nội tiếp. Tương tự thì $$YY'ZX', ZZ'XY'$$ nội tiếp. Theo tính chất 1, ta được 6 điểm $$X, X', Y, Y', Z, Z'$$ cùng thuộc đường tròn $$(\omega)$$.

Mặt khác, do $$YZ'$$ đối song với $$BC$$ nên $$AO \perp YZ'$$. Do đó, nếu gọi $$J$$ là trung điểm $$OL$$ thì $$JM$$ là đường trung bình của $$\triangle LAO$$ nên $$JM \parallel AO$$. Suy ra $$JM \perp YZ'$$, hay $$J$$ thuộc trung trực $$YZ'$$. Tương tự thì $$J$$ cũng thuộc trung trực $$ZX', XY'$$, do đó $$J$$ là tâm $$(\omega)$$. $$\square$$

**Bài toán 4 (Đường tròn Taylor).** *Cho tam giác $$\triangle ABC$$ có đường cao $$AD, BE, CF$$. Gọi $$X, X'$$ là hình chiếu của $$D$$ lên các cạnh $$AC, AB$$, các điểm $$Y, Y'$$ và $$Z, Z'$$ định nghĩa tương tự. Chứng minh rằng 6 điểm $$X, X', Y, Y', Z, Z'$$ cùng nằm trên một đường tròn, gọi là **đường tròn Taylor** của $$\triangle ABC$$.*

![Hình minh họa Đường tròn Taylor](/public/epsilon/so-21/figures/fig09-4.svg)

*Lời giải.* Sử dụng hệ thức lượng trong tam giác vuông, ta có

$$
AB \cdot AX' = AD^2 = AC \cdot AX,
$$

nên $$BCXX'$$ nội tiếp, hay $$XX'$$ đối song với $$BC$$. Chú ý rằng $$YZ' \parallel BC$$ (cùng đối song với $$EF$$) nên $$XX'$$ đối song với $$YZ'$$, hay $$XX'YZ'$$ nội tiếp. Tương tự thì $$YY'ZX', ZZ'XY'$$ nội tiếp. Theo tính chất 1 thì 6 điểm $$X, X', Y, Y', Z, Z'$$ cùng thuộc một đường tròn. $$\square$$

## 2. Vuông góc

**Tính chất 2 (Tống Hữu Nhân).** *Cho tam giác $$\triangle ABC$$ và điểm $$P$$ bất kỳ. Các đường thẳng vuông góc $$PA, PB, PC$$ tạo thành $$\triangle DEF$$. Giả sử đường tròn $$(D, DP)$$ cắt đường thẳng $$BC$$ tại 2 điểm phân biệt $$X, X'$$; các điểm $$Y, Y'$$ và $$Z, Z'$$ định nghĩa tương tự. Chứng minh rằng 6 điểm $$X, X', Y, Y', Z, Z'$$ cùng nằm trên một đường tròn.*

![Hình minh họa Tính chất 2](/public/epsilon/so-21/figures/fig09-5.svg)

*Lời giải.* Do $$PA \perp EF$$ nên $$PA$$ là trục đẳng phương của $$(E, EP), (F, FP)$$, do đó

$$
\overline{AY} \cdot \overline{AY'} = \mathcal{P}_{A/(E, EP)} = \mathcal{P}_{A/(F, FP)} = \overline{AZ} \cdot \overline{AZ'},
$$

nên $$YY'ZZ'$$ nội tiếp. Tương tự thì $$ZZ'XX', XX'YY'$$ nội tiếp. Theo tính chất 1, ta được $$X, X', Y, Y', Z, Z'$$ cùng nằm trên một đường tròn. $$\square$$

Từ tính chất 2, cho điểm $$P$$ trùng với trực tâm $$H$$, ta có một hướng thú vị để chứng minh đường tròn Euler.

**Bài toán 5 (Đường tròn Euler).** *Cho tam giác $$\triangle ABC$$ nội tiếp đường tròn $$(O)$$, có đường cao $$AD, BE, CF$$ đồng quy tại trực tâm $$H$$ và trung tuyến $$AM, BN, CP$$. Chứng minh rằng 6 điểm $$D, E, F, M, N, P$$ cùng nằm trên một đường tròn có tâm là trung điểm $$OH$$, gọi là **đường tròn Euler** của $$\triangle ABC$$.*

![Hình minh họa Bài toán 5](/public/epsilon/so-21/figures/fig09-6.svg)

*Lời giải.* Gọi $$X, Y, Z$$ là trung điểm $$HM, HN, HP$$ thì rõ ràng $$(X, XH)$$ cắt $$BC$$ tại $$D, M$$; tương tự cho $$E, N$$ và $$F, P$$. Theo tính chất đường trung bình thì $$YZ \parallel NP \parallel BC$$ nên $$YZ \perp HA$$, tương tự thì $$ZX \perp HB, XY \perp HC$$. Theo tính chất 2, ta được 6 điểm $$D, E, F, M, N, P$$ cùng thuộc đường tròn $$(\omega)$$.

Gọi $$J$$ là trung điểm $$OH$$ thì theo tính chất đường trung bình, ta có $$JX \parallel OM$$, nên $$JX \perp DM$$, hay $$J$$ thuộc trung trực $$DM$$. Tương tự $$J$$ cũng thuộc trung trực $$EN, FP$$, hay $$J$$ là tâm $$(\omega)$$. $$\square$$

Từ tính chất 2, tiếp tục cho điểm $$P$$ trùng với trực tâm $$H$$, nhưng ta sẽ thay đổi $$\triangle DEF$$, từ đó thu được 2 bài toán sau đây.

**Bài toán 6 (IMO 2008, Andrey Gavrilyuk).** *Cho tam giác $$\triangle ABC$$ nội tiếp đường tròn $$(O)$$, có trực tâm $$H$$ và trung tuyến $$AM, BN, CP$$. Đường tròn $$(M, MH)$$ cắt cạnh $$BC$$ tại $$X, X'$$; các điểm $$Y, Y'$$ và $$Z, Z'$$ định nghĩa tương tự. Chứng minh rằng 6 điểm $$X, X', Y, Y', Z, Z'$$ cùng nằm trên một đường tròn tâm $$O$$.*

![Hình minh họa Bài toán 6 (IMO 2008)](/public/epsilon/so-21/figures/fig09-7.svg)

*Lời giải.* Theo tính chất đường trung bình thì $$NP \parallel BC$$ nên $$NP \perp AH$$. Tương tự thì $$PM \perp HB, MN \perp HC$$. Từ đó, theo tính chất 2, ta được 6 điểm $$X, X', Y, Y', Z, Z'$$ cùng thuộc đường tròn $$(\omega)$$.

Mặt khác, gọi $$O$$ là tâm $$(ABC)$$ thì $$OM \perp XX', ON \perp YY', OP \perp ZZ'$$ nên $$O$$ thuộc trung trực $$XX', YY', ZZ'$$, hay $$O$$ là tâm $$(\omega)$$. $$\square$$

**Bài toán 7.** *Cho tam giác $$\triangle ABC$$ nội tiếp đường tròn $$(O)$$, có đường kính $$AA', BB', CC'$$ và trực tâm $$H$$. Đường tròn $$(A', A'H)$$ cắt cạnh $$BC$$ tại $$X, X'$$; các điểm $$Y, Y'$$ và $$Z, Z'$$ định nghĩa tương tự. Chứng minh rằng 6 điểm $$X, X', Y, Y', Z, Z'$$ cùng nằm trên một đường tròn có tâm là điểm de Longchamps của $$\triangle ABC$$[^1].*

[^1]: **Điểm de Longchamps** của một tam giác là điểm đối xứng với trực tâm qua tâm ngoại tiếp.

*Lời giải.* Do $$BCB'C'$$ là hình chữ nhật nên $$B'C' \parallel BC$$, suy ra $$B'C' \perp AH$$. Tương tự thì $$C'A' \perp HB, A'B' \perp HC$$. Từ đó, theo tính chất 2, ta được 6 điểm $$X, X', Y, Y', Z, Z'$$ cùng thuộc đường tròn $$(\omega)$$.

![Hình minh họa Bài toán 7](/public/epsilon/so-21/figures/fig09-8.svg)

Mặt khác, lấy $$K$$ đối xứng với $$H$$ qua $$O$$ và gọi $$M$$ là trung điểm $$BC$$ thì $$M$$ cũng là trung điểm $$HA'$$. Theo tính chất đường trung bình thì $$OM \parallel KA'$$, suy ra $$KA' \perp XX'$$. Tương tự $$KB' \perp YY', KC' \perp ZZ'$$ nên $$K$$ thuộc trung trực $$XX', YY', ZZ'$$, hay $$K$$ là tâm $$(\omega)$$. $$\square$$

Từ tính chất 2, cho điểm $$P$$ trùng với tâm ngoại tiếp $$O$$, ta thu được bài toán sau đây.

**Bài toán 8.** *Cho tam giác $$\triangle ABC$$ nội tiếp đường tròn $$(O)$$ có đường cao $$AD, BE, CF$$ đồng quy tại trực tâm $$H$$. Đường tròn $$(D, DO)$$ cắt cạnh $$BC$$ tại $$X, X'$$; các điểm $$Y, Y'$$ và $$Z, Z'$$ định nghĩa tương tự. Chứng minh rằng 6 điểm $$X, X', Y, Y', Z, Z'$$ cùng nằm trên một đường tròn tâm $$H$$.*

![Hình minh họa Bài toán 8](/public/epsilon/so-21/figures/fig09-9.svg)

*Lời giải.* Do $$EF$$ đối song với $$BC$$ nên $$EF \perp OA$$, tương tự thì $$FD \perp OB, DE \perp OC$$. Theo tính chất 2, ta được 6 điểm $$X, X', Y, Y', Z, Z'$$ cùng thuộc đường tròn $$(\omega)$$.

Mặt khác, do $$H$$ là trực tâm $$\triangle ABC$$ nên $$HD \perp XX', HE \perp YY', HF \perp ZZ'$$ nên $$H$$ thuộc trung trực $$XX', YY', ZZ'$$, hay $$H$$ là tâm $$(\omega)$$. $$\square$$

**Nhận xét.** Từ Bài toán 6 và Bài toán 8, ta có thể tổng quát lên thành bài toán sau:

*Cho tam giác $$\triangle ABC$$ có hai điểm $$P, Q$$ liên hợp đẳng giác và $$\triangle DEF$$ là tam giác pedal của $$Q$$. Đường tròn $$(D, DP)$$ cắt cạnh $$BC$$ tại $$X, X'$$; các điểm $$Y, Y'$$ và $$Z, Z'$$ định nghĩa tương tự. Chứng minh rằng 6 điểm $$X, X', Y, Y', Z, Z'$$ cùng nằm trên một đường tròn tâm $$Q$$.*

**Bài toán 9 (Tống Hữu Nhân).** *Cho tam giác $$\triangle ABC$$ nội tiếp đường tròn $$(O)$$ và điểm $$P$$ bất kỳ. Gọi $$D, E, F$$ lần lượt là tâm $$(PBC), (PCA), (PAB)$$. Đường tròn $$(PD)$$ cắt cạnh $$BC$$ tại $$X, X'$$; các điểm $$Y, Y'$$ và $$Z, Z'$$ định nghĩa tương tự. Chứng minh rằng 6 điểm $$X, X', Y, Y', Z, Z'$$ cùng nằm trên một đường tròn có tâm là trung điểm $$OP$$.*

![Hình minh họa Bài toán 9](/public/epsilon/so-21/figures/fig09-10.svg)

*Lời giải.* Gọi $$M, N, Q$$ là trung điểm $$PD, PE, PF$$ thì $$M, N, P$$ (tức $$M, N, Q$$) là tâm $$(PD), (PE), (PF)$$.

Do đường nối tâm vuông góc dây chung nên $$EF \perp PA$$, mà theo tính chất đường trung bình thì $$NQ \parallel EF$$, suy ra $$NQ \perp PA$$. Tương tự thì $$QM \perp PB, MN \perp PC$$. Theo tính chất 2, ta được 6 điểm $$X, X', Y, Y', Z, Z'$$ cùng thuộc đường tròn $$(\omega)$$.

Mặt khác, do đường nối tâm vuông góc dây chung nên $$OD \perp BC$$. Gọi $$J$$ là trung điểm $$OP$$ thì theo tính chất đường trung bình, ta có $$JM \parallel OD$$, nên $$JM \perp XX'$$, suy ra $$J$$ thuộc trung trực $$XX'$$. Tương tự thì $$J$$ cũng thuộc trung trực $$YY', ZZ'$$, hay $$J$$ là tâm $$(\omega)$$. $$\square$$

**Hệ quả.** Cho điểm $$P$$ trùng với các điểm đặc biệt trong $$\triangle ABC$$, ta sẽ thu được các bài toán thú vị sau đây:

(1) **(Oral Moscow City Team MO 2010)** *Cho tam giác $$\triangle ABC$$ nội tiếp đường tròn $$(O)$$, ngoại tiếp đường tròn $$(I)$$, có $$D, E, F$$ là trung điểm các cung $$BC, CA, AB$$. Đường tròn $$(ID)$$ cắt cạnh $$BC$$ tại $$X, X'$$; các điểm $$Y, Y'$$ và $$Z, Z'$$ định nghĩa tương tự. Chứng minh rằng 6 điểm $$X, X', Y, Y', Z, Z'$$ cùng nằm trên một đường tròn có tâm là trung điểm $$OI$$.*

(2) *Cho tam giác $$\triangle ABC$$ nội tiếp đường tròn $$(O)$$, có trực tâm $$H$$. Lấy $$D, E, F$$ đối xứng với $$O$$ qua các cạnh $$BC, CA, AB$$. Đường tròn $$(HD)$$ cắt cạnh $$BC$$ tại $$X, X'$$; các điểm $$Y, Y'$$ và $$Z, Z'$$ định nghĩa tương tự. Chứng minh rằng 6 điểm $$X, X', Y, Y', Z, Z'$$ cùng nằm trên một đường tròn đồng tâm với đường tròn Euler của $$\triangle ABC$$.*

## Tài liệu tham khảo

[1] AoPS: http://artofproblemsolving.com/
