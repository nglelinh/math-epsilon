---
layout: epsilon_article
issue_slug: "so-13"
slug: "10-ve-mot-bai-toan-trong-ky-thi-olympic-hinh-hoc-sharygin-nam-2014"
section: "Hình học"
title: "Về một bài toán trong kỳ thi Olympic hình học Sharygin năm 2014"
author: "Trần Quang Hùng"
pages: "97–122"
year: 2017
lang: vi
permalink: /epsilon/so-13/ve-mot-bai-toan-trong-ky-thi-olympic-hinh-hoc-sharygin-nam-2014/
---

**Tác giả:** Trần Quang Hùng (THPT chuyên KHTN)

**Tóm tắt:** Bài viết mở rộng và phát triển một bài toán hình học trong kỳ thi Olympic hình học Sharygin năm 2014 với các công cụ hình học thuần túy.

---

## 1. Bài toán và các lời giải

Trong kỳ thi Olympic hình học Sharygin năm 2014 cho khối lớp 8 ngày thi thứ 2 [1], tác giả Trần Quang Hùng đã đề nghị bài toán sau:

**Bài toán 1.** Cho $$M$$ là trung điểm dây cung $$AB$$ của đường tròn $$(O)$$. $$K$$ đối xứng với $$M$$ qua $$O$$. $$P$$ là một điểm trên $$(O)$$. Đường thẳng vuông góc với $$AB$$ tại $$A$$ cắt đường thẳng qua $$P$$ vuông góc với $$PK$$ tại $$Q$$. $$H$$ là hình chiếu vuông góc của $$P$$ lên $$AB$$. Chứng minh rằng $$BQ$$ chia đôi đoạn thẳng $$PH$$.

![Hình minh họa Bài toán 1](/public/epsilon/so-13/figures/fig10-1.svg)

Hai lời giải thứ nhất và thứ hai sau được tham khảo trong [2].

**Lời giải thứ nhất.** Gọi $$QA$$ cắt $$(O)$$ tại $$C$$ khác $$A$$. Vì $$BC$$ là đường kính của $$(O)$$, ta thu được $$BC$$ và $$MK$$ cắt nhau tại trung điểm mỗi đường cũng là tâm đường tròn, điều đó nghĩa là tứ giác $$CKBM$$ là một hình bình hành. Hơn nữa, $$M$$ là trung điểm của $$AB$$, vậy thì $$CKMA$$ là hình chữ nhật. Ta sẽ chứng minh $$MQ$$ vuông góc với $$PC$$. Theo định lý Pythagoras và công thức trung tuyến, ta có:

$$(MC^2 - MP^2) - (QC^2 - QP^2) = (CK^2 + MK^2) - (2OP^2 + 2OK^2 - PK^2) - (QK^2 - CK^2) + (QK^2 - PK^2)$$

$$= 2CK^2 + MK^2 - 2OP^2 - 2OK^2 = 2CK^2 + 4OK^2 - 2OC^2 - 2OK^2 = 2(CK^2 + OK^2 - OC^2) = 0.$$

Do đó, $$MQ \perp PC$$. $$BP$$ cắt $$QA$$ tại $$R$$. Chú ý rằng $$CB$$ là đường kính của $$(O)$$ nên $$BR \perp PC$$. Như vậy kéo theo $$MQ \parallel BR$$. $$M$$ là trung điểm $$AB$$ nên $$Q$$ là trung điểm $$BR$$. Từ đó, $$QB$$ chia đôi $$PH$$.

**Lời giải thứ hai.** Chú ý rằng $$\angle PBA \neq 90^\circ$$, vì trong trường hợp $$PK \parallel AB$$ thì $$Q$$ không tồn tại. Vậy thì $$BP$$ cắt $$AQ$$ tại $$R$$. Do tam giác $$BPH$$ và $$BRA$$ có các cạnh tương ứng song song, ta hướng tới chứng minh rằng $$Q$$ là trung điểm của $$AR$$. Gọi $$P'$$ là đối xứng của $$P$$ qua $$O$$. Thì $$PA \perp P'A$$, $$PR \perp P'B$$, $$AR \perp AB$$, do đó các cạnh tương ứng của hai tam giác $$P'AB$$ và $$PAR$$ vuông góc. Vậy hai tam giác này đồng dạng, hơn nữa các trung tuyến từ $$P$$ và $$P'$$ là vuông góc. Sử dụng đối xứng tâm $$O$$ ta thu được $$P'M \parallel PK \perp PQ$$. Vì vậy $$PQ$$ là trung tuyến của $$\triangle PAR$$, tức $$Q$$ là trung điểm $$AR$$. Suy ra $$BQ$$ chia đôi $$PH$$.

**Lời giải thứ ba.** Đường cao $$AE, BF$$ của tam giác $$PAB$$ cắt nhau tại $$L$$. $$EF$$ cắt $$AB$$ tại $$R$$. Khi đó $$(A, B; H, R) = -1$$ nên theo công thức Maclaurin, $$HA \cdot HB = HM \cdot HR$$. Mà $$HA \cdot HB = -HP \cdot HL$$ suy ra $$HM \cdot HR = -HP \cdot HL$$, đồng nghĩa với $$L$$ là trực tâm của tam giác $$PRM$$. Vì $$PL \parallel = 2OM$$ nên $$PL \parallel = KM$$, kéo theo $$PKML$$ là hình bình hành. Do đó $$PR \perp LM \parallel PK \perp PQ$$, suy ra $$P, Q, R$$ thẳng hàng. Từ đó chùm $$Q(A, B; H, R) = -1$$ mà $$PH \parallel QA$$ nên $$QB$$ chia đôi $$PH$$.

**Hệ quả.** Điểm $$Q$$ nằm trên đường trung bình ứng với $$A$$ của tam giác $$APB$$.

**Chứng minh.** Đây có thể coi là hệ quả trực tiếp từ lời giải thứ nhất. Nếu xuất phát từ lời giải thứ ba ta thấy $$(A, B; H, R) = -1$$ mà $$M$$ là trung điểm $$AB$$ nên theo hệ thức Maclaurin thì $$RA \cdot RB = RH \cdot RM$$ hay $$\frac{RA}{RB} = \frac{RM}{RP} = \frac{RQ}{RP}$$, do đó $$QM \parallel PB$$, nói cách khác $$Q$$ nằm trên đường trung bình ứng với $$A$$ của tam giác $$PAB$$.

**Nhận xét.** Lời giải thứ nhất là lời giải tác giả đề xuất khi gửi bài toán này cho kỳ thi Sharygin, sử dụng kỹ thuật định lý Carnot. Lời giải thứ hai là do ban tổ chức đề nghị, dùng tam giác trực giao — rất đẹp và đơn giản, chỉ dùng kiến thức hình học lớp 8. Lời giải thứ ba sử dụng phương pháp hàng điều hòa cũng rất ngắn gọn và giúp thu được một hệ quả thú vị. Nếu dây $$AB$$ là đường kính của $$(O)$$ thì ta thu được bài toán chia đôi đoạn thẳng rất kinh điển cũng xuất phát từ nước Nga, sẽ được tìm hiểu kỹ hơn ở cuối bài viết.

---

## 2. Một số ứng dụng

Bài toán trên là một bài toán có nhiều giá trị áp dụng, bắt đầu từ bài toán sau:

**Bài toán 2.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. $$M$$ là trung điểm của $$BC$$. $$K$$ đối xứng $$M$$ qua $$O$$. Đường thẳng qua $$A$$ vuông góc với $$AK$$ cắt đường thẳng qua $$B, C$$ vuông góc với $$BC$$ tại $$P, Q$$. $$CP$$ cắt $$BQ$$ tại $$R$$. Chứng minh rằng $$AR \perp BC$$.

![Hình minh họa Bài toán 2](/public/epsilon/so-13/figures/fig10-2.svg)

**Lời giải.** Gọi $$AH$$ là đường cao của tam giác $$ABC$$. Theo Bài toán 1 thì $$CP, BQ$$ đều đi qua trung điểm $$AH$$, nói cách khác giao điểm $$R$$ của hai đường thẳng đó phải là trung điểm $$AH$$, do đó $$AR \perp BC$$.

**Bài toán 3.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ cố định với $$B, C$$ cố định và $$A$$ di chuyển trên $$(O)$$. $$CA, AB$$ lần lượt cắt các đường thẳng qua $$B, C$$ vuông góc với $$BC$$ tại $$M, N$$. Gọi $$P, Q$$ là trung điểm $$BM, CN$$. Chứng minh rằng đường thẳng qua $$A$$ vuông góc $$PQ$$ luôn đi qua điểm cố định khi $$A$$ thay đổi.

**Lời giải.** Theo tính chất hình thang dễ thấy $$PQ$$ đi qua $$A$$. Gọi $$AH$$ là đường cao của tam giác $$ABC$$. Khi đó $$BQ, CP$$ đều đi qua trung điểm $$AH$$. Theo Bài toán 1 thì đường thẳng qua $$A$$ vuông góc $$PQ$$ đi qua điểm đối xứng trung điểm $$M$$ của $$BC$$ qua $$O$$, là một điểm cố định.

**Bài toán 4.** Cho tam giác $$ABC$$ có tâm ngoại tiếp $$O$$. $$D, E, F$$ lần lượt là trung điểm $$BC, CA, AB$$. $$M, N$$ lần lượt đối xứng với $$E, F$$ qua $$O$$. Lấy các điểm $$U, V$$ sao cho $$CU \perp CN$$, $$BU \perp BA$$ và $$BV \perp BM$$, $$CV \perp CA$$. $$AU, AV$$ lần lượt cắt $$DE, DF$$ tại $$Q, P$$. Chứng minh rằng bốn điểm $$P, Q, U, V$$ cùng thuộc một đường tròn.

![Hình minh họa Bài toán 4](/public/epsilon/so-13/figures/fig10-3.svg)

**Lời giải thứ nhất.** Gọi $$BK, CL$$ là đường cao của tam giác $$ABC$$. Theo Bài toán 1 thì $$AU, AV$$ lần lượt đi qua trung điểm của $$BK, CL$$, mà trung điểm $$BK, CL$$ theo thứ tự nằm trên $$DF, DE$$, do đó $$P, Q$$ chính là trung điểm của $$BK, CL$$. Ta thấy các tam giác $$ABK$$ và $$ACL$$ đồng dạng có trung tuyến là $$AP, AQ$$ nên hai tam giác $$AQL$$ và $$APK$$ đồng dạng. Lại có $$CV \parallel BK$$ và $$BU \parallel QL$$ nên ta có các cặp tam giác đồng dạng $$\triangle AQL \sim \triangle AVC$$ và $$\triangle APK \sim \triangle AUB$$. Từ đó:

$$\frac{AQ}{AV} = \frac{AL}{AC} = \frac{AK}{AB} = \frac{AP}{AU}$$

hay $$AQ \cdot AU = AP \cdot AV$$. Từ đó tứ giác $$PQUV$$ nội tiếp.

*Cách giải sau do bạn Phạm Ngọc Khánh (lớp 12 Toán, THPT chuyên Sư phạm) đề xuất.*

**Lời giải thứ hai.** Theo hệ quả của Bài toán 1 thì $$U, V$$ lần lượt nằm trên $$DF, DE$$. Ta có $$\angle VEC = \angle UFB = \angle BAC$$ nên các tam giác vuông $$VCE$$ và $$UBF$$ đồng dạng (g.g). Mà $$E, F$$ lần lượt là trung điểm của $$CA, BA$$, do đó hai tam giác $$VEA$$ và $$UFA$$ đồng dạng (c.g.c). Suy ra $$\angle FUA = \angle EVA$$ nên tứ giác $$PQVU$$ nội tiếp.

**Nhận xét.** Trong lời giải thứ nhất, việc sử dụng bài toán gốc để chỉ ra $$P, Q$$ nằm trên các đường cao của tam giác đóng vai trò quyết định. Mặt khác trong lời giải thứ hai thì việc sử dụng hệ quả của Bài toán 1 để chỉ ra $$U, V$$ lần lượt nằm trên $$DF, DE$$ đóng vai trò quan trọng. Từ tính chất này ta đưa ra một bài toán hệ quả thú vị sau:

**Bài toán 5.** Cho tam giác $$ABC$$ có đường cao $$BE, CF$$ cắt nhau tại $$H$$. $$K, L$$ là trung điểm của $$CA, AB$$. $$M, N$$ lần lượt đối xứng $$E, F$$ qua $$K, L$$. Trên $$CA, AB$$ lần lượt lấy $$P, Q$$ sao cho $$LP \perp LH$$, $$KQ \perp KH$$. $$S, T$$ đối xứng $$C, B$$ qua $$P, Q$$.
a) Chứng minh rằng bốn điểm $$M, N, S, T$$ cùng nằm trên một đường tròn $$(J)$$.
b) Chứng minh rằng trung trực $$BC$$ chia đôi $$AJ$$.
c) Gọi $$ST$$ cắt $$MN$$ tại $$R$$. Chứng minh rằng $$AR \parallel BC$$.

**Lời giải thứ nhất.**
a) Lấy $$X, Y, Z$$ lần lượt đối xứng với $$A, B, C$$ qua trung điểm của $$BC, CA, AB$$. Dễ thấy $$M, N$$ chính là hình chiếu vuông góc của $$Y, Z$$ lên $$CA, AB$$. Mặt khác $$H$$ là tâm ngoại tiếp tam giác $$XYZ$$. Vị tự tâm $$B$$ tỷ số $$2$$ thì $$H, K$$ lần lượt biến thành $$U, Y$$ và $$Q$$ biến thành $$T$$. Mặt khác $$Q$$ được định nghĩa là giao điểm của đường thẳng qua $$K$$ vuông góc $$KH$$ và $$AB$$, nên $$T$$ chính là giao điểm của đường thẳng qua $$Y$$ vuông góc $$YU$$ với đường trung bình $$AB$$ của tam giác $$XYZ$$. Tương tự với $$S$$. Áp dụng Bài toán 4 vào tam giác $$XYZ$$ dễ suy ra bốn điểm $$M, N, S, T$$ cùng thuộc một đường tròn.

b) Vị tự tâm $$A$$ tỷ số $$2$$ ta cần chứng minh $$XJ \perp BC$$. Chú ý rằng cũng theo Bài toán 4 ta có $$ZT \perp ZX$$, $$YS \perp YX$$, từ đó áp dụng hệ thức lượng trong tam giác vuông thì $$BZ^2 = BN \cdot BT$$, $$CY^2 = CM \cdot CS$$. Từ đó ta có biến đổi (với $$R_J$$ là bán kính đường tròn đi qua $$M, N, S, T$$):

$$BJ^2 - CJ^2 = (BJ^2 - R_J^2) - (CJ^2 - R_J^2) = BN \cdot BT - CM \cdot CS = BZ^2 - CY^2 = XB^2 - XC^2$$

nên $$XJ \perp BC$$.

c) Theo lời giải thứ nhất Bài toán 4 thì $$TM, SN$$ đi qua $$X$$. Lại do tứ giác $$STMN$$ nội tiếp có hai đường chéo cắt nhau tại $$A$$ nên theo định lý Brocard, $$J$$ là trực tâm tam giác $$ARX$$, suy ra $$JX \perp AR$$. Theo câu b), $$JX \perp BC$$ nên $$AR \parallel BC$$.

*Cách giải sau do các bạn Đinh Công Duy (lớp 11 Toán) và Trần Minh Tiến (lớp 12 Toán, THPT chuyên KHTN) đề xuất.*

**Lời giải thứ hai.**
a) Gọi $$BY$$ là đường kính của $$(O)$$ thì ta thấy các tam giác $$QKL$$ và $$HYC$$ có các cạnh tương ứng vuông góc nên đồng dạng. Do đó $$\frac{QL}{HC} = \frac{KL}{YC} = \frac{KL}{HA}$$. Chứng minh tương tự $$\frac{PK}{HB} = \frac{KL}{HA}$$ nên $$\frac{QL}{HC} = \frac{PK}{HB}$$, do đó:

$$\frac{AT}{AS} = \frac{2QL}{2PK} = \frac{HC}{HB} = \frac{CE}{BF} = \frac{AM}{AN}.$$

Suy ra $$AN \cdot AT = AM \cdot AS$$ nên tứ giác $$STMN$$ nội tiếp.

b) $$X$$ đối xứng với $$A$$ qua trung điểm $$BC$$, ta cần chứng minh $$JX \perp BC$$. Ta thấy:

$$\frac{AT}{CX} = \frac{2QL}{AB} = \frac{HC}{HA} \cdot \frac{2KL}{AB} = \frac{HC}{HA} \cdot \frac{BC}{AB} = \frac{HC}{BE} \cdot \frac{EC}{EA} = \frac{EC}{EA} = \frac{MA}{MC}.$$

Theo định lý Thales đảo thì $$T, M, X$$ thẳng hàng. Tương tự $$S, N, X$$ thẳng hàng. Từ đó $$\angle BXN = \angle NSC = \angle NTX$$, do đó $$BX^2 = BN \cdot BT = BJ^2 - R_J^2$$. Tương tự $$CX^2 = CM \cdot CS = CJ^2 - R_J^2$$. Vậy $$JB^2 - JC^2 = (JB^2 - R_J^2) - (JC^2 - R_J^2) = BX^2 - CX^2$$ nên $$JX \perp BC$$.

c) Trong tam giác $$XST$$ thì $$A(M, N; X, R) = -1$$ mà $$AX$$ đi qua trung điểm $$BC$$ nên $$AR \parallel BC$$.

**Bài toán 6.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ đường kính $$AD, CF$$. $$AL$$ là đường cao và $$H$$ là trực tâm tam giác $$ABC$$. Lấy $$P$$ sao cho $$DP \perp DH$$ và $$CP \perp CB$$. $$I$$ là trung điểm $$AL$$. Chứng minh rằng $$CI \parallel FP$$.

**Lời giải.** $$BHCD$$ là hình bình hành nên $$H, D$$ đối xứng qua trung điểm $$M$$ của $$BC$$. Gọi $$K$$ là điểm đối xứng $$M$$ qua $$O$$. Phép đối xứng tâm $$O$$ biến $$D$$ thành $$A$$ và biến đường thẳng qua $$C$$ vuông góc $$CB$$ thành đường thẳng qua $$B$$ vuông góc $$CB$$. Do đó giao điểm $$P$$ của đường thẳng qua $$D$$ vuông góc $$DM$$ và đường thẳng qua $$C$$ vuông góc $$CB$$ biến thành giao điểm $$Q$$ của đường thẳng qua $$A$$ vuông góc $$AK$$ và đường thẳng qua $$B$$ vuông góc $$CB$$. Theo Bài toán 1 thì $$CQ$$ đi qua $$I$$, mà $$PFQC$$ là hình bình hành nên $$CI \parallel FP$$.

Dùng bài toán trên có thể giải bài toán dưới đây:

**Bài toán 7.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ với $$BP, CQ$$ là đường kính của $$(O)$$. $$H$$ là trực tâm tam giác $$ABC$$. Lấy các điểm $$M, N$$ sao cho $$CM \perp CA$$, $$PM \perp PH$$, $$BN \perp BA$$, $$QN \perp QH$$. Chứng minh rằng $$QM, NP$$ và $$AO$$ đồng quy.

**Lời giải thứ nhất.** Gọi $$AD, BE, CF$$ là các đường cao của tam giác $$ABC$$. $$R, K, L$$ lần lượt là trung điểm $$AD, BE, CF$$. Từ các tính chất tam giác đồng dạng của trực tâm dễ thấy $$R$$ là đẳng giác của giao điểm $$J$$ của $$BL$$ và $$CK$$, do đó $$J$$ nằm trên $$AO$$. Theo Bài toán 6 thì hai đường thẳng $$QM$$ và $$CK$$ đối xứng qua $$O$$, hai đường thẳng $$NP$$ và $$BL$$ cũng đối xứng qua $$O$$, do đó giao điểm $$I$$ của $$QM$$ và $$PN$$ đối xứng với giao điểm $$J$$ của $$BL$$ và $$CK$$ qua $$O$$. Mà $$J$$ thuộc $$AO$$ nên $$I$$ thuộc $$AO$$. Ta thu được điều phải chứng minh.

*Cách giải sau do bạn Trần Thị Hà (lớp 12 Toán, THPT chuyên Lê Hồng Phong, Nam Định) đề xuất.*

**Lời giải thứ hai.** Gọi $$AK$$ là đường cao của tam giác $$ABC$$. $$R, E, F$$ là trung điểm $$HA, CA, AB$$. $$AD$$ là đường kính của $$(O)$$. Tứ giác $$CEPM$$ nội tiếp suy ra $$\angle CEM = \angle CPM = \angle RPH$$. Từ đó ta có hai tam giác vuông đồng dạng $$\triangle CEM \sim \triangle RPH$$. Suy ra:

$$\frac{CM}{RH} = \frac{CE}{RP} = \frac{AC}{2KC} = \frac{AD}{2CD}.$$

Chứng minh tương tự $$\frac{BN}{RH} = \frac{AD}{2BD}$$. Từ đó dễ suy ra $$\frac{CM}{BN} = \frac{DC}{DB}$$ hay $$MN \parallel BC$$. Do đó hai tam giác $$AQP$$ và $$DMN$$ có các cạnh tương ứng song song nên $$QM, NP, AO$$ đồng quy.

*Cách giải sau do bạn Trần Minh Khoa (lớp 12 Toán, THPT chuyên KHTN) đề xuất.*

**Lời giải thứ ba.** Gọi $$AD$$ là đường kính của $$(O)$$ thì $$MC, NB$$ đi qua $$D$$. Gọi $$Z, T$$ là trung điểm $$QB, PC$$. $$X, Y$$ đối xứng $$F, E$$ lần lượt qua $$Z, T$$. Do $$NF, ME$$ là đường kính của $$(NQB), (MPC)$$ nên $$X, Y$$ là trực tâm các tam giác $$NQB, MCP$$. Ta suy ra $$NX, MY \parallel BC$$. Mặt khác do $$EF \parallel BC \parallel ZT$$ nên $$XY \parallel BC$$. Vậy $$M, N, X, Y$$ thẳng hàng trên đường thẳng song song $$BC$$. Từ đó hai tam giác $$AQP$$ và $$DMN$$ có các cạnh tương ứng song song nên $$QM, NP$$ và $$AO$$ đồng quy.

**Bài toán 8.** Cho tam giác $$ABC$$ nhọn nội tiếp đường tròn $$(O)$$ cố định với $$B, C$$ cố định và $$A$$ di chuyển trên cung lớn $$BC$$. $$P$$ là trung điểm cung lớn $$BC$$ của $$(O)$$. $$I$$ là tâm nội tiếp tam giác $$ABC$$. $$M$$ là trung điểm $$IB$$. $$BI$$ cắt $$(O)$$ tại $$N$$ khác $$B$$. $$Q$$ là trung điểm $$MN$$. $$S$$ đối xứng $$B$$ qua $$Q$$. $$R$$ đối xứng $$M$$ qua $$O$$. Đường thẳng qua $$N$$ vuông góc $$RS$$ cắt đường thẳng qua $$P$$ song song $$IB$$ tại $$T$$. Chứng minh rằng đường thẳng $$TQ$$ luôn đi qua điểm cố định khi $$A$$ thay đổi.

**Lời giải.** $$AI, CI$$ cắt $$(O)$$ tại $$H, G$$ khác $$A, C$$ thì $$I$$ là trực tâm tam giác $$GHN$$. $$HP$$ là đường kính của $$(O)$$ nên $$PT$$ đi qua $$G$$. Gọi $$L$$ là trung điểm $$GH$$, $$J$$ đối xứng với $$L$$ qua $$O$$. Khi đó $$X$$ đối xứng $$R$$ qua $$J$$ thuộc $$MN$$, mặt khác $$X$$ cũng là đối xứng của $$M$$ qua trung điểm $$BN$$ (vì $$M$$ là hình chiếu vuông góc của $$O$$... hay $$J$$ là trung điểm $$MO$$ đối chiếu với trung điểm $$BN$$). Từ đó $$XN = BM = NS$$, nên $$RS \parallel JN$$. Vậy đường thẳng qua $$N$$ vuông góc $$RS$$ là đường thẳng qua $$N$$ vuông góc $$JN$$. Áp dụng Bài toán 1 vào tam giác $$NGH$$ thì $$TH$$ chia đôi $$NM$$ hay $$TH$$ đi qua $$Q$$, nói cách khác $$TQ$$ đi qua $$H$$ cố định (trung điểm cung $$BC$$ không chứa $$A$$).

---

## 3. Mở rộng và kết hợp

Bài toán này có thể được mở rộng theo nhiều cách khác nhau đồng thời kết hợp với các mô hình khác. Chúng ta xét mở rộng đầu tiên như sau:

**Bài toán 9.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. Một đường tròn $$(K)$$ đi qua $$B, C$$ cắt $$CA, AB$$ lần lượt tại $$E, F$$. $$BE$$ giao $$CF$$ tại $$H$$. $$AH$$ cắt $$BC$$ tại $$D$$. $$P$$ đối xứng với $$K$$ qua $$O$$. Đường thẳng qua $$A$$ vuông góc $$AP$$ cắt đường thẳng qua $$B$$ song song $$AD$$ tại $$Q$$. Chứng minh rằng $$CQ$$ chia đôi $$AD$$.

![Hình minh họa Bài toán 9](/public/epsilon/so-13/figures/fig10-4.svg)

**Lời giải thứ nhất.** Gọi $$(L)$$ là đường tròn ngoại tiếp tam giác $$AEF$$. $$(L)$$ cắt $$(O)$$ tại $$G$$ khác $$A$$. Ta dễ thấy $$AL \perp BC$$ nên $$AL \parallel OK$$ và $$LK \parallel AO$$ do cùng vuông góc $$EF$$. Từ đó $$ALKO$$ là hình bình hành kéo theo $$APOL$$ là hình bình hành. Do $$AG$$ là dây cung chung của $$(O)$$ và $$(L)$$ nên $$AG \perp OL \parallel AP$$. Từ đó $$AG$$ đi qua $$Q$$. Theo tính chất trục đẳng phương, $$AG, EF, BC$$ đồng quy tại $$S$$. Mặt khác hàng $$(B, C; D, S) = -1$$ nên chiếu song song theo phương $$AD$$ lên $$AS$$ có $$(A, S; Q, T) = -1$$ trong đó đường thẳng qua $$C$$ song song $$AD$$ cắt $$AS$$ tại $$T$$. Suy ra chùm $$C(A, S; Q, T) = -1$$ nên $$CQ$$ chia đôi $$AD$$.

*Cách giải sau do bạn Trần Minh Khoa (lớp 12 Toán, THPT chuyên KHTN) đề xuất.*

**Lời giải thứ hai.** Gọi $$EF$$ cắt $$BC$$ tại $$S$$. Gọi $$AL$$ là đường cao của tam giác $$ABC$$. Do $$O$$ là trung điểm $$PK$$ nên $$A(P, K; O, L) = -1 = S(A, H; F, D)$$. Mà $$AO \perp SF$$, $$AL \perp SD$$ và $$AK \perp SH$$ theo định lý Brocard, từ đó suy ra $$SA \perp AP$$ hay $$A, S, Q$$ thẳng hàng. Vậy $$Q(B, C; D, S) = -1$$ mà $$AD \parallel QB$$ nên $$CQ$$ chia đôi $$AD$$.

**Bài toán 10.** Cho tam giác $$ABC$$ và $$P$$ là điểm bất kỳ. Các điểm $$Q, R$$ lần lượt thuộc $$CA, AB$$ sao cho $$PQ \parallel AB$$, $$PR \parallel AC$$. Lấy $$I$$ sao cho $$IQ \perp CA$$, $$IR \perp AB$$. $$J$$ đối xứng $$P$$ qua $$I$$. Đường thẳng qua $$A$$ vuông góc $$QR$$ cắt $$BC$$ tại $$H$$. Đường thẳng qua $$B$$ song song $$AH$$ cắt đường thẳng qua $$A$$ vuông góc $$AJ$$ tại $$G$$. Chứng minh rằng $$CG$$ chia đôi $$AH$$.

**Lời giải thứ nhất.** Gọi $$BG$$ cắt $$AC$$ tại $$K$$. Ta cần chứng minh $$G$$ là trung điểm $$BK$$. Gọi $$L$$ là đối xứng của $$A$$ qua $$I$$ và $$E, F$$ là hình chiếu của $$L$$ lên $$CA, AB$$. Do đó $$E, F$$ cũng là đối xứng của $$A$$ qua $$Q, R$$, suy ra $$RQEP$$ và $$RQPF$$ là hình bình hành nên $$P$$ là trung điểm của $$EF$$. Mặt khác các tam giác $$ABK$$ và $$LFE$$ có các cạnh tương ứng vuông góc nên đồng dạng. Cũng do đối xứng $$L$$ qua trung điểm $$I$$ của $$PJ$$ nên $$PL \parallel AJ \perp AG$$. Vậy các tam giác $$ABK$$ và $$LFE$$ có các cạnh tương ứng vuông góc và trung tuyến tương ứng cũng vuông góc, nói cách khác $$AG$$ là trung tuyến của tam giác $$ABK$$. Ta hoàn tất chứng minh.

*Cách giải sau do bạn Trần Minh Khoa (lớp 12 Toán, THPT chuyên KHTN) đề xuất.*

**Lời giải thứ hai.** $$E, F$$ đối xứng với $$A$$ qua $$Q, R$$; dễ thấy $$RQEP$$ và $$RQPF$$ là hình bình hành nên $$P$$ là trung điểm của $$EF$$ và $$I$$ là tâm ngoại tiếp tam giác $$AEF$$. $$AH$$ cắt $$EF$$ tại $$K$$, $$AG$$ cắt $$EF, BC$$ tại $$S, T$$. Áp dụng lời giải thứ ba của Bài toán 1 vào tam giác $$AEF$$ thì $$(E, F; K, S) = -1$$, do đó chiếu từ tâm $$A$$ xuống đường thẳng $$BC$$ thì $$(B, C; H, T) = -1$$ nên $$G(B, C; H, T) = -1$$. Mà $$AH \parallel BG$$ nên $$CG$$ chia đôi $$AH$$.

*Cách giải sau do bạn Trương Mạnh Tuấn (lớp 11 Toán, THPT chuyên KHTN) đề xuất.*

**Lời giải thứ ba.** $$AC$$ cắt $$BG$$ tại $$K$$. $$AQPR$$ là hình bình hành nên $$AP$$ và $$QR$$ cắt nhau tại trung điểm $$M$$ của mỗi đoạn. Dựng $$IL \parallel QR$$ thì $$I(Q, R; M, L) = -1$$. Lại có $$AC \perp IQ$$, $$AB \perp IR$$, $$AG \perp AJ \parallel IM$$, $$AH \perp QR \parallel IL$$, do đó $$A(B, C; G, H) = -1$$ mà $$BK \parallel AH$$ nên $$G$$ là trung điểm $$BK$$, tức $$CG$$ chia đôi $$AH$$.

Tiếp theo là một ứng dụng đẹp [7]:

**Bài toán 11.** Cho tứ giác $$ABCD$$ nội tiếp đường tròn $$(O)$$. $$AC$$ cắt $$BD$$ tại $$P$$. Gọi $$J, K, L$$ lần lượt là tâm ngoại tiếp các tam giác $$PCD, PAD, PBC$$. $$Q$$ là trung điểm $$OP$$. Trên đường thẳng qua $$P$$ vuông góc $$JQ$$ lấy các điểm $$S, T$$ sao cho $$DS, CT$$ cùng vuông góc với $$KL$$. $$DT, CS$$ cắt các đường tròn $$(PAD), (PBC)$$ tại $$M, N$$. Chứng minh rằng bốn điểm $$C, D, M, N$$ cùng thuộc một đường tròn.

**Lời giải thứ nhất.** Gọi $$I$$ là đối xứng của $$O$$ qua $$J$$, như vậy $$ST$$ đi qua $$P$$ và vuông góc với $$PI$$. $$AD$$ cắt $$BC$$ tại $$F$$, $$PF$$ cắt $$CD$$ tại $$R$$. Theo Bài toán 9 thì $$DT, CS$$ đi qua trung điểm $$X$$ của $$PR$$. Dễ thấy $$PR$$ là trục đẳng phương của $$(K)$$ và $$(L)$$. Do đó $$XM \cdot XD = XN \cdot XC$$, thu được tứ giác $$CDMN$$ nội tiếp.

*Cách giải sau do bạn Đỗ Xuân Long (lớp 11 Toán, THPT chuyên KHTN) đề xuất.*

**Lời giải thứ hai.** Gọi $$R$$ là tâm của $$(APB)$$. $$DU, CV$$ là đường kính của $$(O)$$ và $$PT$$ là đường kính của $$(R)$$. Ta có $$U, B, T$$ thẳng hàng và $$V, A, T$$ thẳng hàng. Vì $$ABUV$$ nội tiếp nên $$PR \perp UV$$, kết hợp $$PR \perp CD$$ suy ra $$PR \parallel OJ$$. Tương tự thì $$JPRO$$ là hình bình hành nên $$R, Q, J$$ thẳng hàng và $$L, K, Q$$ thẳng hàng. $$AB$$ cắt $$CD$$ tại $$E$$, $$AD$$ cắt $$BC$$ tại $$F$$. Áp dụng định lý Brocard ta có $$FP \perp OE \parallel KL$$. Gọi $$FP$$ cắt $$SC, CD$$ tại $$I, X$$ thì $$\frac{IS}{IC} = \frac{SD}{XD}$$. Vì $$(E, X; D, C) = -1$$ nên $$\frac{IS}{IC} = \frac{SD}{CT}$$ (do $$XC/XD$$ đối ứng), suy ra $$FP, SC, DT$$ đồng quy tại $$I$$. $$(K)$$ cắt $$(L)$$ tại $$Y$$ khác $$P$$, ta có $$F, P, Y$$ thẳng hàng, suy ra $$IY \cdot IP = IN \cdot IC = IM \cdot ID$$ hay $$DNMC$$ nội tiếp.

---

## 4. Nguồn gốc và một phát triển khác

Các bạn lớp 9 ở Việt Nam hẳn đã quen thuộc với bài toán sau (bài toán số 75 trang 104 trong [3]):

**Bài toán 12.** Cho đường tròn $$(O)$$ đường kính $$AB$$ và điểm $$P$$ nằm trên $$(O)$$. Tiếp tuyến tại $$A$$ và $$P$$ của $$(O)$$ cắt nhau tại $$Q$$. $$H$$ là hình chiếu của $$P$$ lên $$AB$$. Chứng minh rằng $$BQ$$ chia đôi $$PH$$.

![Hình minh họa Bài toán 12](/public/epsilon/so-13/figures/fig10-5.svg)

**Lời giải.** Gọi $$PB$$ cắt $$AQ$$ tại $$R$$ thì theo tính chất tiếp tuyến cắt nhau $$QA = QP$$, mà tam giác $$PAR$$ vuông tại $$P$$ nên $$Q$$ là trung điểm $$AR$$. Do đó theo định lý Thales thì $$BQ$$ chia đôi $$PH$$.

Mặc dù phát biểu và chứng minh hết sức đơn giản nhưng đây là bài toán kinh điển, và Bài toán 1 là một mở rộng đẹp cho bài toán này. Nếu coi $$P$$ là trực tâm tam giác $$PAB$$ thì bài toán còn có thể mở rộng theo cách khác:

**Bài toán 13.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$, đường cao $$AD, CF$$. Đường thẳng qua $$B$$ vuông góc $$OC$$ cắt đường thẳng qua $$F$$ vuông góc $$OF$$ tại $$P$$. Chứng minh rằng $$CP$$ chia đôi $$DF$$.

![Hình minh họa Bài toán 13](/public/epsilon/so-13/figures/fig10-6.svg)

Để giải bài toán này ta cần hai bổ đề sau (bổ đề thứ nhất tham khảo [4]):

**Bổ đề 13.1.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ với các đường cao $$AD, CF$$. $$AD$$ cắt $$(O)$$ tại $$K$$ khác $$A$$. Gọi $$KF$$ cắt $$(O)$$ tại $$L$$ khác $$K$$. Đường thẳng qua $$A$$ vuông góc $$OC$$ cắt $$CL$$ tại $$N$$. Chứng minh rằng $$FN$$ vuông góc với $$FO$$.

**Chứng minh.** Ta sẽ chứng minh $$\triangle FNA \sim \triangle FOC$$ để suy ra $$\triangle FNO \sim \triangle FAC$$, khi đó $$\angle NFO = 90^\circ$$. Thật vậy, $$\angle NAC = \angle ABC = \angle ALC$$, từ đó $$\angle NAF = \angle NAC - \angle BAC = \angle ABC - \angle BAC = \angle FCO$$. $$AD$$ cắt $$CF$$ tại $$H$$ và $$P$$ là hình chiếu của $$F$$ lên $$AD$$, $$M$$ đối xứng với $$H$$ qua $$P$$. Ta có $$\angle FMH = \angle FHM = \angle ABC = \angle NAC$$ và $$\angle FKM = \angle ACN$$, do đó $$\triangle KFM \sim \triangle CNA$$. Ta cũng có $$\triangle FAL \sim \triangle FKB$$ và $$\triangle FDP \sim \triangle ACF$$. Gọi $$Q$$ là trung điểm $$AC$$. Từ đó ta có biến đổi tỷ số:

$$\frac{NA}{FA} = \frac{NA}{LA} \cdot \frac{LA}{FA} = \frac{NC}{AC} \cdot \frac{KB}{FK} = \frac{HB}{AC} \cdot \frac{NC}{FK} = \frac{2OQ}{AC} \cdot \frac{AC}{MK} = \frac{2OQ}{2DP} = \frac{OQ}{OC} \cdot \frac{OC}{CF} \cdot \frac{CF}{DP} = \frac{BF}{BC} \cdot \frac{OC}{CF} \cdot \frac{AC}{FD} = \frac{OC}{CF}.$$

Từ đó suy ra $$\triangle FNA \sim \triangle FOC$$, suy ra điều phải chứng minh.

Bổ đề thứ hai tham khảo trong [5, 6]:

**Bổ đề 13.2.** Cho tam giác $$ABC$$ nhọn nội tiếp đường tròn $$(O)$$. Đường cao $$BE, CF$$ cắt nhau tại $$H$$. $$AH$$ cắt $$(O)$$ tại $$D$$ khác $$A$$. $$DE$$ cắt $$(O)$$ tại $$G$$ khác $$D$$. Chứng minh rằng $$BG$$ chia đôi $$EF$$.

**Chứng minh.** Gọi $$AH$$ cắt $$BC$$ tại $$K$$ thì $$K$$ là trung điểm $$HD$$. Hai tam giác $$EFB$$ và $$EHK$$ đồng dạng (g.g). Gọi $$M$$ là trung điểm $$EF$$, ta có $$\frac{EF}{HE} = \frac{BF}{HK}$$, suy ra $$\frac{EF/2}{HE} = \frac{BF}{2HK}$$, hay $$\frac{FM}{HE} = \frac{BF}{HD}$$. Kết hợp $$\angle BFM = \angle DHE$$ suy ra $$\triangle BFM \sim \triangle DHE$$. Từ đó $$\angle FBM = \angle HDE = \angle FBG$$, suy ra $$B, M, G$$ thẳng hàng.

**Lời giải thứ nhất (Bài toán 13).** Gọi $$BE$$ là đường cao và $$H$$ là trực tâm của tam giác $$ABC$$. $$BE$$ cắt $$(O)$$ tại $$K$$ khác $$B$$. $$KF$$ cắt $$(O)$$ tại $$L$$ khác $$K$$. Theo Bổ đề 13.1 thì $$P$$ nằm trên $$LC$$. Vậy theo Bổ đề 13.2 thì $$CL$$ chia đôi $$DF$$, hoàn tất chứng minh.

*Lời giải trực tiếp sau do bạn Nguyễn Lê Phước đề xuất.*

**Lời giải thứ hai (Bài toán 13).** Gọi $$BE$$ là đường cao, $$CF$$ cắt $$(O)$$ tại $$G$$ khác $$C$$. Gọi $$K, L$$ là giao điểm của $$PF$$ và $$BC, AG$$. Theo bài toán con bướm thì $$FL = FK$$, mà $$FG = FH$$ nên $$KH \parallel GA$$, suy ra $$\angle FHK = \angle FGA = \angle FBC$$. Gọi $$Q$$ là giao điểm của $$KH$$ và $$AB$$ thì $$\angle QHC = \angle QBC$$ nên tứ giác $$QBHC$$ nội tiếp, suy ra $$\frac{KB}{KC} = \frac{HB}{HC} \cdot \frac{QB}{QC}$$. Lấy $$M$$ thuộc $$BC$$ sao cho $$FM \parallel BP$$, suy ra $$FM \perp OC \perp DE$$ nên $$FM \parallel DE$$. Từ đó $$\angle FMD = \angle EDC = \angle BAC = \angle FDM$$ nên $$FM = FD$$. Vậy $$\angle FQC = \angle FHB = \angle FDB = \angle FMC$$, suy ra $$MFCP$$ nội tiếp. Từ đó $$\frac{QB}{QC} = \frac{BM}{MF} = \frac{BM}{DF}$$. Lại do $$\triangle CBH \sim \triangle CFD$$ nên $$\frac{HB}{HC} = \frac{DF}{DC}$$. Vậy $$\frac{KB}{KC} = \frac{DF}{DC} \cdot \frac{BM}{FD} = \frac{BM}{CD}$$. Do $$MF \parallel BP$$ nên $$\frac{BM}{BK} = \frac{PF}{PK}$$, suy ra $$\frac{CD}{CK} \cdot \frac{PK}{PF} = 1$$. Gọi $$CP$$ cắt $$FD$$ tại $$I$$, áp dụng định lý Menelaus cho tam giác $$FKD$$ với $$P, I, C$$ thẳng hàng thì $$\frac{ID}{IF} = \frac{CD}{CK} \cdot \frac{PK}{PF} = 1$$, hoàn tất chứng minh.

Dựa vào định lý con bướm thì Bài toán 13 có một cách nhìn tổng quát hơn:

**Bài toán 14.** Cho tam giác $$ABC$$ với $$P$$ bất kỳ. $$PA, PB, PC$$ cắt $$BC, CA, AB$$ tại $$D, E, F$$. $$G$$ đối xứng với $$P$$ qua $$F$$. Đường thẳng qua $$P$$ song song $$AG$$ cắt $$BC$$ tại $$K$$. Lấy $$Q$$ trên $$FK$$ sao cho $$BQ \parallel DE$$. Chứng minh rằng $$CQ$$ chia đôi $$DF$$.

![Hình minh họa Bài toán 14](/public/epsilon/so-13/figures/fig10-7.svg)

Ta sử dụng các bổ đề sau:

**Bổ đề 14.1.** Cho tam giác $$ABC$$ với $$P$$ bất kỳ. $$PA, PB, PC$$ cắt $$BC, CA, AB$$ tại $$D, E, F$$. Đường thẳng qua $$B$$ song song $$DE$$ cắt đường thẳng qua $$C$$ song song $$DF$$ tại $$Q$$. Chứng minh rằng $$PQ$$ chia đôi $$EF$$.

**Chứng minh.** Ta có biến đổi diện tích:

$$\frac{[PQE]}{[PQF]} = \frac{[PQE]}{[BQE]} \cdot \frac{[BQE]}{[CQF]} \cdot \frac{[CQF]}{[PQF]} = \frac{EP}{EB} \cdot \frac{[BQD]}{[CQD]} \cdot \frac{CF}{PF} = \frac{EP}{EB} \cdot \frac{DB}{DC} \cdot \frac{CF}{PF} = 1.$$

Đẳng thức cuối có do định lý Ceva cho tam giác $$PBC$$ và điểm $$A$$.

**Bổ đề 14.2.** Cho tam giác $$ABC$$ với $$P$$ bất kỳ. $$PA, PB, PC$$ cắt $$BC, CA, AB$$ tại $$D, E, F$$. Đường thẳng qua $$B$$ song song $$DE$$ cắt đường thẳng qua $$P$$ song song $$EF$$ tại $$Q$$. Chứng minh rằng $$CQ$$ chia đôi $$DF$$.

**Chứng minh.** Gọi đường thẳng qua $$C$$ song song $$DF$$ cắt $$BQ$$ tại $$R$$. Theo Bổ đề 14.1 thì $$PR$$ chia đôi $$EF$$, mà $$PQ \parallel EF$$ do đó chùm $$P(B, C; Q, R) = P(E, F; Q, R) = -1$$. Do $$B, Q, R$$ thẳng hàng nên $$C(B, Q; F, R) = P(E, F; Q, R) = -1$$, mà $$CR \parallel DF$$ do đó $$CQ$$ chia đôi $$DF$$.

**Bổ đề 14.3.** Cho tam giác $$ABC$$ với $$P$$ bất kỳ. $$PA, PB, PC$$ cắt $$BC, CA, AB$$ tại $$D, E, F$$. $$L$$ đối xứng $$A$$ qua $$F$$. $$PL$$ cắt $$BC$$ tại $$K$$. Đường thẳng qua $$B$$ song song $$DE$$ cắt đường thẳng qua $$P$$ song song $$EF$$ tại $$Q$$. Chứng minh rằng $$F, Q, K$$ thẳng hàng.

**Chứng minh.** Lấy $$R$$ thuộc $$EF$$ sao cho $$DR \parallel AB$$. Do $$F(B, C; D, E) = -1$$ nên $$FC$$ chia đôi $$DR$$, do đó $$R, P, L$$ thẳng hàng. Gọi $$DE$$ cắt $$AB$$ tại $$Z$$. Từ liên hệ giữa tỷ số đơn và tỷ số kép ta thấy $$B(F, P; K, Q) = (Z, E; D) = (F, E; R) = P(F, B; K, Q)$$, nên $$F, Q, K$$ thẳng hàng.

**Lời giải thứ nhất (Bài toán 14).** Dễ thấy $$PK$$ đi qua $$L$$ là đối xứng của $$A$$ qua $$F$$. Do $$F, Q, K$$ thẳng hàng nên theo Bổ đề 14.3 thì $$PQ \parallel EF$$. Từ đó theo Bổ đề 14.2 thì $$CQ$$ chia đôi $$DF$$.

*Lời giải trực tiếp sau do bạn Nguyễn Lê Phước đề xuất.*

**Lời giải thứ hai (Bài toán 14).** $$PK$$ cắt $$AB$$ tại $$L$$; $$M$$ thuộc $$BC$$ sao cho $$FM \parallel DE$$; $$DE$$ cắt $$AB$$ tại $$T$$; $$N$$ là trung điểm $$FT$$. $$CQ$$ cắt $$FD$$ tại $$I$$. Theo định lý Menelaus:

$$\frac{IF}{ID} = \frac{QF}{QK} \cdot \frac{CK}{CD}.$$

Để chứng minh $$I$$ là trung điểm $$FD$$, ta chứng minh $$\frac{QF}{QK} = \frac{CD}{CK}$$. Theo định lý Thales, $$\frac{QF}{QK} = \frac{BM}{BK}$$, nên ta chứng minh $$\frac{KB}{KC} = \frac{BM}{CD}$$. Áp dụng định lý Menelaus:

$$\frac{KC}{KB} = \frac{PC}{PF} \cdot \frac{LF}{LB} = \frac{EC}{EA} \cdot \frac{BA}{BF} \cdot \frac{LF}{LB}.$$

Vì $$F$$ là trung điểm $$PG$$ và $$AG \parallel PL$$ nên $$F$$ cũng là trung điểm $$AL$$. Từ $$\frac{FL}{FB} = \frac{FA}{FB} = \frac{TA}{TB}$$ suy ra $$\frac{LF}{LB} = \frac{AT}{AB}$$, nên:

$$\frac{KC}{KB} = \frac{EC}{EA} \cdot \frac{BA}{BF} \cdot \frac{AT}{AB} = \frac{EC}{EA} \cdot \frac{AT}{BF}.$$

Mặt khác:

$$\frac{CD}{BM} = \frac{DC}{DB} \cdot \frac{BD}{BM} = \frac{EC}{EA} \cdot \frac{FA}{FB} \cdot \frac{BT}{BF} = \frac{EC}{EA} \cdot \frac{TA}{TB} \cdot \frac{BT}{BF} = \frac{EC}{EA} \cdot \frac{TA}{BF}.$$

Suy ra $$\frac{KC}{KB} = \frac{CD}{BM}$$, hoàn tất chứng minh.

Dựa vào bài toán trên ta thu được mở rộng cuối cùng cho Bài toán 13:

**Bài toán 15.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. $$P$$ là điểm bất kỳ trên đường tròn đường kính $$OC$$. $$Q$$ đẳng giác $$P$$ trong tam giác $$ABC$$. $$QA, QB, QC$$ cắt $$BC, CA, AB$$ tại $$D, E, F$$. Đường thẳng qua $$F$$ vuông góc $$FO$$ cắt đường thẳng qua $$B$$ song song $$DE$$ tại $$R$$. Chứng minh rằng $$CR$$ chia đôi $$DF$$.

---

## Lời kết

Bài toán này được tổng quát từ một đề toán quen thuộc trong sách *Nâng cao và phát triển toán 9* (tập 1, bài số 75 trang 104) của thầy Vũ Hữu Bình [3], và đã được chọn vào đề thi Olympic hình học Sharygin [1]. Tác giả xin gửi lời cảm ơn chân thành tới tất cả bạn đọc Epsilon đã ủng hộ trong suốt 13 số báo vừa qua, đồng thời cảm ơn bạn Ngô Quang Dương đã đọc lại toàn bộ bài viết và đưa ra các góp ý giá trị.

---

## Tài liệu tham khảo

1. Đề thi Olympic Sharygin 2014 vòng cuối: `http://jcgeometry.org/Articles/Volume3/JCG2014V3pp60-62.pdf`
2. Lời giải đề thi Olympic Sharygin 2014 vòng cuối: `http://geometry.ru/olimp/2014/final_sol_e.pdf`
3. Vũ Hữu Bình, *Nâng cao và phát triển toán 9*, tập 1.
4. Trần Quang Hùng, *Mỗi tuần một bài toán: Tuần 1 tháng 8 năm 2015*, `http://analgeomatica.blogspot.com/2015/08/moi-tuan-mot-bai-toan-tuan-1-thang-8.html`
5. Trần Quang Hùng, Nguyễn Bảo Ngọc, *Về một bài toán hình học từ diễn đàn AoPS*, Tạp chí Epsilon số 3.
6. Topic *Divide in two equal segments*, Art of Problem Solving: `http://www.artofproblemsolving.com/community/h386417`
7. Topic *Concyclic points*, Art of Problem Solving: `http://artofproblemsolving.com/community/c6h1362268`
