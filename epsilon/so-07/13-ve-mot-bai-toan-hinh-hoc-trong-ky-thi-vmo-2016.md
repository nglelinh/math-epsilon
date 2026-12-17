---
layout: epsilon_article
issue_slug: "so-07"
slug: "13-ve-mot-bai-toan-hinh-hoc-trong-ky-thi-vmo-2016"
section: "Hình học"
title: "Về một bài toán hình học trong kỳ thi VMO 2016"
author: "Nguyễn Tiến Dũng"
pages: "125–136"
year: 2016
lang: vi
permalink: /epsilon/so-07/ve-mot-bai-toan-hinh-hoc-trong-ky-thi-vmo-2016/
---

*Nguyễn Tiến Dũng (Hà Nội)*

*Bài viết đưa ra những khai thác xung quanh bài toán hình học số 3 trong kỳ VMO 2016 và hướng tổng quát bài toán đó.*

Bài toán hình học số 3 trong kỳ VMO 2016 có nội dung được đề cập trong [1] như sau:

**Bài toán 1.** Cho tam giác $$ABC$$ có $$B, C$$ cố định, $$A$$ thay đổi sao cho tam giác $$ABC$$ nhọn. Gọi $$D$$ là trung điểm của $$BC$$ và $$E, F$$ tương ứng là hình chiếu vuông góc của $$D$$ lên $$AB, AC$$.
a) Gọi $$O$$ là tâm của đường tròn ngoại tiếp tam giác $$ABC$$. $$EF$$ cắt $$AO$$ và $$BC$$ lần lượt tại $$N$$ và $$M$$. Chứng minh rằng đường tròn ngoại tiếp tam giác $$AMN$$ đi qua một điểm cố định.
b) Các tiếp tuyến của đường tròn ngoại tiếp tam giác $$AEF$$ tại $$E, F$$ cắt nhau tại $$T$$. Chứng minh $$T$$ thuộc một đường thẳng cố định.

![Hình vẽ Bài toán 1a](/public/epsilon/so-07/figures/fig13-01.svg)

**Lời giải.** a) Vì $$EF$$ cắt $$BC$$ tại $$M$$ nên $$AB \ne AC$$. Xét trường hợp $$AB > AC$$, trường hợp còn lại chứng minh tương tự. Ta có $$\angle BAN = \angle CDF = 90^\circ - \angle ACB$$. Vì tứ giác $$AEDF$$ nội tiếp đường tròn đường kính $$AD$$ nên $$\angle DAE = \angle DFE$$. Từ đó $$\angle NMD = \angle EFD - \angle CDF = \angle EAD - \angle NAE = \angle NAD$$ nên $$A, M, N, D$$ cùng thuộc một đường tròn. Vậy đường tròn ngoại tiếp tam giác $$AMN$$ luôn đi qua điểm $$D$$ cố định.

b) **Lời giải thứ nhất.**

![Hình vẽ Bài toán 1b — lời giải thứ nhất](/public/epsilon/so-07/figures/fig13-02.svg)

Đường tròn đường kính $$AD$$ cắt trung trực $$BC$$ tại $$G$$, thế thì $$AG \parallel BC \perp GD$$. Chú ý rằng $$D$$ là trung điểm $$BC$$. Ta có $$A(G, D; E, F) = A(G, D; B, C) = -1$$ nên tứ giác $$GEDF$$ điều hòa. Do đó $$GD$$ đi qua giao điểm $$T$$ của các tiếp tuyến tại $$E, F$$ của đường tròn đường kính $$AD$$. Vậy $$T$$ thuộc trung trực $$BC$$ cố định.

**Lời giải thứ hai.**

![Hình vẽ Bài toán 1b — lời giải thứ hai](/public/epsilon/so-07/figures/fig13-03.svg)

Gọi các đường cao $$BK, CL$$ của tam giác $$ABC$$ cắt nhau tại $$H$$. Đường tròn đường kính $$AH$$ cắt $$(O)$$ tại $$S$$ khác $$A$$. Theo kết quả quen thuộc, $$D, H, S$$ thẳng hàng và $$DK, DL$$ là tiếp tuyến của đường tròn đường kính $$AH$$ nên $$S$$ thuộc đường tròn đường kính $$AD$$. Dễ thấy $$\triangle SEL \sim \triangle SFK$$ nên $$\triangle SKL \sim \triangle SFE$$. Từ đó với chú ý $$TE, TF$$ là tiếp tuyến của đường tròn đường kính $$AD$$ ta có $$\triangle SEL \sim \triangle STD$$. Do đó $$\angle SDT = \angle SLE = 180^\circ - \angle SLA = 180^\circ - \angle SHA = \angle AHD$$ nên $$TD \parallel AH \perp BC$$. Vậy $$T$$ thuộc trung trực $$BC$$ cố định.

**Nhận xét.** Giả thiết trong ý 1a) chưa chặt chẽ. Sự kiện $$EF$$ cắt $$BC$$ chỉ có được nếu tam giác $$ABC$$ không cân tại $$A$$. Vì thế nên bổ sung thêm chi tiết này vào giả thiết bài toán. Ý 1b) có thể được giải quyết nhanh chóng bằng việc sử dụng các kiến thức về chùm điều hòa và tứ giác điều hòa như trong lời giải thứ nhất. Lời giải thứ hai thuần túy hình học dựa trên lời giải bài toán tổng quát đã có trong [2] của thầy Trần Quang Hùng, bài toán được phát biểu như sau:

**Bài toán 2.** Cho tam giác $$ABC$$, trực tâm $$H$$ và $$M$$ là trung điểm $$BC$$. $$P$$ là một điểm thuộc đường thẳng $$HM$$. Đường tròn $$(K)$$ đường kính $$AP$$ cắt $$CA, AB$$ lần lượt tại $$E, F$$ khác $$A$$. Chứng minh rằng tiếp tuyến tại $$E, F$$ của $$(K)$$ cắt nhau trên trung trực $$BC$$.

Tiếp tục khai thác cấu hình bài toán 1, chúng ta có các bài toán sau đây.

**Bài toán 3.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O; R)$$ cho trước, $$A$$ di động trên cung $$BC$$ cố định và $$D$$ là trung điểm $$BC$$. $$E, F$$ theo thứ tự là hình chiếu vuông góc của $$D$$ trên $$AB, AC$$. Chứng minh rằng đường đối trung đỉnh $$A$$ của tam giác $$AEF$$ luôn đi qua một điểm cố định.

**Lời giải.** Gọi $$T$$ là giao điểm các tiếp tuyến tại $$E, F$$ của đường tròn đường kính $$AD$$ thì $$AT$$ là đường đối trung của tam giác $$AEF$$. Theo ý 1b) thì $$T$$ thuộc trung trực $$BC$$. Ta chứng minh $$T$$ cố định. Ta xét bài toán khi $$AB > AC$$.

![Hình vẽ Bài toán 3 — lời giải thứ nhất](/public/epsilon/so-07/figures/fig13-04.svg)

**Lời giải thứ nhất.** Gọi $$EF$$ cắt $$BC$$ tại $$M$$. $$K, G$$ theo thứ tự là trung điểm của $$DA, DO$$. Chứng minh tương tự ý 1a) ta có $$\angle OAD = \angle EMD$$. Chú ý rằng $$DT \perp BC$$, $$KT \perp EF$$, $$KG \parallel OA$$ ta có $$\angle GTK = \angle EMD = \angle OAD = \angle GKD$$. Từ đó $$GK^2 = GD \cdot GT$$, lại có $$G, D$$ cố định và $$GK = \frac{1}{2}OA = \frac{1}{2}R$$ không đổi nên $$T$$ cố định.

![Hình vẽ Bài toán 3 — lời giải thứ hai](/public/epsilon/so-07/figures/fig13-05.svg)

**Lời giải thứ hai.** Gọi $$(K)$$ là đường tròn đường kính $$AD$$. Đường thẳng qua $$A$$ vuông góc với $$EF$$ cắt trung trực $$BC$$ tại $$S$$. Chú ý rằng $$AS \perp EF$$, $$DF \perp AC$$ ta có $$\angle SAC = \angle DFE = \angle DAB$$ nên $$AS$$ là đường đối trung của tam giác $$ABC$$. Vì thế $$SB, SC$$ là tiếp tuyến của $$(O)$$. $$B, C$$ và $$(O)$$ cố định nên $$S$$ cố định. Ta có $$KT \parallel AS \perp EF$$, $$K$$ là trung điểm $$AD$$ nên $$T$$ là trung điểm của $$SD$$. $$S, D$$ cố định nên $$T$$ cố định.

Từ bài toán 3, chúng ta có thể đưa ra các bài toán sau.

**Bài toán 4.** Cho tam giác $$ABC$$ có các đường cao $$BD, CE$$. $$M$$ là trung điểm $$DE$$. $$K, L$$ theo thứ tự là hình chiếu của $$M$$ trên $$AC, AB$$. $$P, Q$$ theo thứ tự là trung điểm $$BD, CE$$. Chứng minh rằng đường đối trung đỉnh $$A$$ của tam giác $$AKL$$ chia đôi $$PQ$$.

**Bài toán 5.** Cho tam giác $$ABC$$ có đường tròn ngoại tiếp $$(O)$$, $$J$$ là tâm đường tròn bàng tiếp góc $$A$$ và $$M$$ là trung điểm $$BC$$. Gọi $$N$$ là điểm chính giữa cung $$BAC$$ của đường tròn $$(O)$$. $$D, E$$ theo thứ tự là hình chiếu của $$M$$ trên phân giác ngoài các góc $$B, C$$ của tam giác $$ABC$$. Chứng minh rằng đường đối trung đỉnh $$J$$ của tam giác $$JDE$$ chia đôi $$MN$$.

**Bài toán 6.** Cho tam giác $$ABC$$ không cân tại $$A$$, nội tiếp đường tròn $$(O)$$ có $$D$$ là trung điểm $$BC$$. $$E, F$$ theo thứ tự là hình chiếu vuông góc của $$D$$ trên $$AB, AC$$. $$EF$$ cắt $$BC$$ tại $$M$$. Đường tròn ngoại tiếp tam giác $$ADM$$ cắt $$(O)$$ tại $$N$$ khác $$A$$. $$MN$$ cắt $$(O)$$ tại $$P$$ khác $$N$$. $$AN$$ cắt $$BC$$ tại $$Q$$.
a) Chứng minh rằng $$AP$$ là đường đối trung của tam giác $$ABC$$.
b) Chứng minh rằng $$D, N, P, Q$$ cùng thuộc một đường tròn.

![Hình vẽ Bài toán 6](/public/epsilon/so-07/figures/fig13-06.svg)

**Lời giải.** a) Vì $$A, D, M, N$$ cùng thuộc một đường tròn nên $$\angle ADB = \angle ANP = \angle ACP$$. Lại có $$\angle ABC = \angle APC$$ nên $$\angle BAD = \angle CAP$$. $$AD$$ là đường trung tuyến của tam giác $$ABC$$ nên $$AP$$ là đường đối trung của tam giác $$ABC$$.

b) Từ câu a) ta có tứ giác $$ABPC$$ điều hòa nên $$PA$$ là đường đối trung của tam giác $$PBC$$. Do đó ta có $$\angle PDQ = \angle PBC + \angle BPD = \angle PAC + \angle CPA = \angle DAB + \angle CBA = \angle ADM = \angle QNM$$. Từ đó $$D, N, P, Q$$ cùng thuộc một đường tròn.

Bài toán 6 rất đơn giản nhưng từ đó, chúng ta có thể đề xuất nhiều bài toán hay.

**Bài toán 7.** Cho tam giác $$ABC$$ không cân, nội tiếp đường tròn $$(O)$$ có $$M_a$$ là trung điểm $$BC$$. $$A_b, A_c$$ theo thứ tự là hình chiếu của $$M_a$$ trên $$AB, AC$$. $$A_bA_c$$ cắt $$BC$$ tại $$A_1$$. Đường tròn ngoại tiếp tam giác $$AM_aA_1$$ cắt $$(O)$$ tại $$A_2$$ khác $$A$$. $$A_1A_2$$ cắt $$(O)$$ tại $$A_3$$ khác $$A_2$$. $$B_3, C_3$$ xác định tương tự. Chứng minh rằng $$AA_3, BB_3, CC_3$$ đồng quy.

**Bài toán 8.** Cho tam giác $$ABC$$ không cân, nội tiếp đường tròn $$(O)$$ có $$M_a$$ là trung điểm $$BC$$. $$A_b, A_c$$ theo thứ tự là hình chiếu của $$M_a$$ trên $$AB, AC$$. $$A_bA_c$$ cắt $$BC$$ tại $$A_1$$. Đường tròn ngoại tiếp tam giác $$AM_aA_1$$ cắt $$(O)$$ tại $$A_2$$ khác $$A$$. $$AA_2$$ cắt $$BC$$ tại $$A_3$$. Đường tròn $$(M_aA_2A_3)$$ cắt $$(O)$$ tại $$A_4$$ khác $$A_2$$. $$B_4, C_4$$ xác định tương tự. Chứng minh rằng $$AA_4, BB_4, CC_4$$ đồng quy.

**Bài toán 9.** Cho tam giác $$ABC$$ không cân, nội tiếp đường tròn $$(O)$$ có $$M_a$$ là trung điểm $$BC$$. $$A_b, A_c$$ theo thứ tự là hình chiếu của $$M_a$$ trên $$AB, AC$$. $$A_bA_c$$ cắt $$AO$$ tại $$A_1$$. Đường tròn ngoại tiếp tam giác $$AM_aA_1$$ cắt $$(O)$$ tại $$A_2$$ khác $$A$$. $$AA_2$$ cắt $$BC$$ tại $$A_3$$. Đường tròn $$(M_aA_2A_3)$$ cắt $$(O)$$ tại $$A_4$$ khác $$A_2$$. $$B_4, C_4$$ xác định tương tự. Chứng minh rằng $$AA_4, BB_4, CC_4$$ đồng quy.

**Bài toán 10.** Cho tam giác $$ABC$$ không cân tại $$A$$, nội tiếp đường tròn $$(O)$$ có $$D$$ là trung điểm $$BC$$. $$E, F$$ theo thứ tự là hình chiếu vuông góc của $$D$$ trên $$AB, AC$$. $$AO$$ cắt $$EF$$ tại $$G$$. Đường tròn $$(AGD)$$ cắt $$(O)$$ tại $$H$$ khác $$A$$. Chứng minh rằng $$AH, BF, CE$$ đồng quy.

![Hình vẽ Bài toán 10](/public/epsilon/so-07/figures/fig13-07.svg)

**Lời giải.** Gọi $$EF$$ cắt $$BC$$ tại $$M$$; $$MH$$ cắt $$(O)$$ tại $$N$$ khác $$H$$, $$AH$$ cắt $$BC$$ tại $$P$$. Theo bài toán 6, $$D, P, N, H$$ cùng thuộc một đường tròn nên $$\overline{MD} \cdot \overline{MP} = \overline{MN} \cdot \overline{MH} = \overline{MB} \cdot \overline{MC}$$. Do $$D$$ là trung điểm $$BC$$ nên theo hệ thức Maclaurin ta có $$(M, P; B, C) = -1$$ suy ra $$\frac{\overline{MB}}{\overline{MC}} = -\frac{\overline{PB}}{\overline{PC}}$$. Áp dụng định lý Menelaus cho tam giác $$ABC$$ với $$M, F, E$$ thẳng hàng ta có $$\frac{\overline{MB}}{\overline{MC}} \cdot \frac{\overline{FC}}{\overline{FA}} \cdot \frac{\overline{EA}}{\overline{EB}} = 1$$. Từ đó $$\frac{\overline{PB}}{\overline{PC}} \cdot \frac{\overline{FC}}{\overline{FA}} \cdot \frac{\overline{EA}}{\overline{EB}} = -1$$ nên theo định lý Ceva đảo $$AH, BF, CE$$ đồng quy.

**Bài toán 11.** Cho đường tròn $$(O)$$, điểm $$A$$ cố định trên $$(O)$$ và một đường thẳng $$\Delta$$ không vuông góc với $$OA$$. Kẻ dây $$BC$$ thay đổi của $$(O)$$ luôn song song với $$\Delta$$. $$D$$ là trung điểm $$BC$$. $$E, F$$ theo thứ tự là hình chiếu của $$D$$ trên $$AB, AC$$. $$EF$$ cắt $$BC$$ tại $$M$$. $$BF$$ cắt $$CE$$ tại $$N$$. $$AN$$ cắt $$(O)$$ tại $$P$$ khác $$A$$. $$MP$$ cắt $$(O)$$ tại $$Q$$ khác $$P$$. Chứng minh rằng $$QD$$ luôn đi qua một điểm cố định.

**Bài toán 12.** Cho tam giác $$ABC$$ không cân, nội tiếp đường tròn $$(O)$$ có $$M_a$$ là trung điểm $$BC$$. $$A_b, A_c$$ theo thứ tự là hình chiếu của $$M_a$$ trên $$AB, AC$$. $$A_bA_c$$ cắt $$BC$$ tại $$A_1$$. $$BA_c, CA_b$$ cắt nhau tại $$A_2$$. $$AA_2$$ cắt $$(O)$$ tại $$A_3$$ khác $$A$$. $$A_1A_3$$ cắt $$(O)$$ tại $$A_4$$ khác $$A_3$$. $$B_4, C_4$$ xác định tương tự. Chứng minh rằng $$AA_4, BB_4, CC_4$$ đồng quy.

Bây giờ chúng ta sẽ bắt đầu mở rộng bài toán 1 thông qua các bài toán sau đây.

**Bài toán 13.** Cho tam giác $$ABC$$ không cân nội tiếp đường tròn $$(O)$$ cho trước có $$B, C$$ cố định, $$A$$ thay đổi. Điểm $$D$$ thay đổi trên trung tuyến đỉnh $$A$$ của tam giác $$ABC$$. $$E, F$$ theo thứ tự là hình chiếu của $$D$$ trên $$AB, AC$$. $$EF$$ cắt $$BC, AO$$ theo thứ tự ở $$M, N$$.
a) Chứng minh rằng đường tròn $$(AMN)$$ luôn đi qua một điểm cố định.
b) Đường tròn $$(AMN)$$ cắt $$(O)$$ tại $$P$$ khác $$A$$. $$MP$$ cắt $$(O)$$ tại $$Q$$ khác $$P$$. Chứng minh rằng $$AQ$$ luôn đi qua một điểm cố định.
c) Gọi $$T$$ là giao điểm các tiếp tuyến tại $$E, F$$ của đường tròn $$(AEF)$$. Chứng minh rằng $$DT \perp BC$$ và $$AT$$ luôn đi qua một điểm cố định.

![Hình vẽ Bài toán 13](/public/epsilon/so-07/figures/fig13-08.svg)

**Gợi ý.** a) Bằng biến đổi góc đơn giản tương tự ý 1a) ta có đường tròn $$(AMN)$$ luôn đi qua trung điểm $$R$$ của $$BC$$.

b) Chứng minh tương tự ý 6a) ta có $$AQ$$ là đường đối trung của tam giác $$ABC$$ nên $$AQ$$ đi qua giao điểm $$S$$ của các tiếp tuyến tại $$B, C$$ của $$(O)$$.

c) Sử dụng phép vị tự tâm $$A$$ tỷ số $$\frac{\overline{AD}}{\overline{AR}}$$ và kết quả ý 1b), bài toán 3.

---

**Bài toán 14.** Cho tam giác $$ABC$$ không cân nội tiếp đường tròn $$(O)$$, điểm $$D$$ thay đổi trên trung trực $$BC$$ sao cho $$AD$$ không song song với $$BC$$. $$E, F$$ theo thứ tự là hình chiếu của $$D$$ trên $$AB, AC$$. $$EF$$ cắt $$BC, AO$$ theo thứ tự ở $$M, N$$.
a) Chứng minh rằng đường tròn $$(AMN)$$ đi qua giao điểm của $$AD$$ và $$BC$$.
b) Đường tròn $$(AMN)$$ cắt $$(O)$$ tại $$P$$ khác $$A$$. $$MP$$ cắt $$(O)$$ tại $$Q$$ khác $$P$$. Chứng minh rằng $$\angle BAD = \angle CAQ$$. Từ đó chứng minh rằng nếu $$B, C, D$$ và $$(O)$$ cố định, $$A$$ thay đổi trên $$(O)$$ thì $$AQ$$ luôn đi qua một điểm cố định.
c) Chứng minh rằng nếu tam giác $$ABC$$ cố định, $$D$$ thay đổi trên trung trực $$BC$$ thì giao điểm tiếp tuyến tại $$E, F$$ của đường tròn $$(AEF)$$ thuộc một đường thẳng cố định.

![Hình vẽ Bài toán 14a và 14b](/public/epsilon/so-07/figures/fig13-09.svg)

**Lời giải.** a) Gọi $$AD$$ cắt $$BC$$ tại $$G$$, $$DF$$ cắt $$BC$$ tại $$H$$. Ta có $$\angle BAN = \angle CHF = 90^\circ - \angle ACB$$. Tứ giác $$AEDF$$ nội tiếp nên $$\angle DAE = \angle DFE$$. Do đó $$\angle GAN = \angle DAE - \angle BAN = \angle DFE - \angle CHF = \angle GMN$$ nên $$A, M, N, G$$ cùng thuộc một đường tròn. Vậy đường tròn $$(AMN)$$ đi qua giao điểm $$G$$ của $$AD, BC$$.

b) Chú ý rằng $$A, G, Q, M$$ cùng thuộc một đường tròn nên ta có $$\angle BAD = \angle AGM - \angle ABC = \angle APM - \angle APC = \angle CPQ = \angle CAQ$$. $$AQ$$ cắt trung trực $$BC$$ tại $$K$$. Chú ý rằng ta có $$\angle CAQ = \angle BAD = \angle DFE$$ và $$DF \perp AC$$ nên $$AQ \perp EF$$. Lại có $$OK \perp BC$$ nên $$\angle OKA = \angle GMN = \angle OAD$$, từ đó $$OA^2 = OD \cdot OK$$. Vì $$B, C, D$$ và $$(O)$$ cố định, $$A$$ thuộc $$(O)$$ nên $$OA, OD$$ không đổi, do đó $$K$$ cố định. Vậy $$AQ$$ luôn đi qua điểm $$K$$ cố định.

c) Để giải quyết ý 14c) chúng ta cần có bổ đề sau đây.

**Bổ đề.** Cho hai bộ ba điểm thẳng hàng $$A_1, A_2, A_3$$ và $$B_1, B_2, B_3$$ sao cho $$\frac{\overline{A_1A_2}}{\overline{A_1A_3}} = \frac{\overline{B_1B_2}}{\overline{B_1B_3}} = k$$. Dựng các tam giác $$C_1A_1B_1, C_2A_2B_2, C_3A_3B_3$$ đôi một đồng dạng cùng hướng. Khi đó $$C_1, C_2, C_3$$ thẳng hàng và $$\frac{\overline{C_1C_2}}{\overline{C_1C_3}} = k$$.

![Hình vẽ Bổ đề cho Bài toán 14c](/public/epsilon/so-07/figures/fig13-10.svg)

**Chứng minh.** Ta có $$\overrightarrow{A_1B_1} = \overrightarrow{A_1A_2} + \overrightarrow{A_2B_2} + \overrightarrow{B_2B_1}$$, $$k\overrightarrow{A_1B_1} = k\overrightarrow{A_1A_3} + k\overrightarrow{A_3B_3} + k\overrightarrow{B_3B_1}$$. Trừ từng vế hai đẳng thức với chú ý rằng $$\overrightarrow{A_1A_2} = k\overrightarrow{A_1A_3}$$, $$\overrightarrow{B_1B_2} = k\overrightarrow{B_1B_3}$$ ta có $$(1 - k)\overrightarrow{A_1B_1} = \overrightarrow{A_2B_2} - k\overrightarrow{A_3B_3}$$. Do các tam giác $$C_1A_1B_1, C_2A_2B_2, C_3A_3B_3$$ đôi một đồng dạng cùng hướng nên $$\frac{A_1C_1}{A_1B_1} = \frac{A_2C_2}{A_2B_2} = \frac{A_3C_3}{A_3B_3} = m$$ và $$(\overrightarrow{A_1B_1}, \overrightarrow{A_1C_1}) = (\overrightarrow{A_2B_2}, \overrightarrow{A_2C_2}) = (\overrightarrow{A_3B_3}, \overrightarrow{A_3C_3}) = \alpha \pmod{2\pi}$$. Như vậy các vector $$\overrightarrow{A_1C_1}, \overrightarrow{A_2C_2}, \overrightarrow{A_3C_3}$$ theo thứ tự là ảnh của các vector $$m\overrightarrow{A_1B_1}, m\overrightarrow{A_2B_2}, m\overrightarrow{A_3B_3}$$ trong phép quay vector góc quay $$\alpha$$, do đó ta thu được $$(1 - k)\overrightarrow{A_1C_1} = \overrightarrow{A_2C_2} - k\overrightarrow{A_3C_3}$$. Ta có các đẳng thức vector $$\overrightarrow{C_1C_2} = \overrightarrow{C_1A_1} + \overrightarrow{A_1A_2} + \overrightarrow{A_2C_2}$$, $$k\overrightarrow{C_1C_3} = k\overrightarrow{C_1A_1} + k\overrightarrow{A_1A_3} + k\overrightarrow{A_3C_3}$$. Trừ từng vế hai đẳng thức ta được

$$\overrightarrow{C_1C_2} - k\overrightarrow{C_1C_3} = \left(\overrightarrow{A_1A_2} - k\overrightarrow{A_1A_3}\right) + \left[(1 - k)\overrightarrow{A_1C_1} - (\overrightarrow{A_2C_2} - k\overrightarrow{A_3C_3})\right] = \overrightarrow{0}.$$

Từ đó suy ra $$C_1, C_2, C_3$$ thẳng hàng và $$\frac{\overline{C_1C_2}}{\overline{C_1C_3}} = k$$. Bổ đề được chứng minh xong.

Trở lại ý c) bài toán 14:

![Hình vẽ Bài toán 14c](/public/epsilon/so-07/figures/fig13-11.svg)

$$X$$ là trung điểm $$BC$$. $$I, J$$ theo thứ tự là hình chiếu vuông góc của $$O$$ trên $$AB, AC$$; $$Y, Z$$ theo thứ tự là hình chiếu vuông góc của $$X$$ trên $$AB, AC$$. $$L$$ là giao điểm các tiếp tuyến tại $$I, J$$ của $$(AIJ)$$, $$S$$ là giao điểm các tiếp tuyến tại $$Y, Z$$ của đường tròn $$(AYZ)$$, $$T$$ là giao điểm các tiếp tuyến tại $$E, F$$ của $$(AEF)$$. Dễ thấy $$\frac{\overline{IE}}{\overline{IY}} = \frac{\overline{OD}}{\overline{OX}} = \frac{\overline{JF}}{\overline{JZ}}$$ và các tam giác $$LIJ, TEF, SYZ$$ đôi một đồng dạng, theo bổ đề trên ta có $$L, T, S$$ thẳng hàng. Vậy $$T$$ thuộc đường thẳng $$SL$$ cố định.

**Nhận xét.** Ta có thể thấy rằng ý 14c) và bài toán 2 đều là hệ quả của bổ đề trên. Chúng ta cũng có thể chứng minh bổ đề bằng cách sử dụng phép đồng dạng. Nói riêng, ý 14c) cũng có thể giải bằng phép đồng dạng rất đẹp mắt. Công việc này dành cho bạn đọc xem như bài tập.

Kết luận của ý 14c) vẫn đúng nếu $$D$$ di động trên một đường thẳng $$\Delta$$ cố định, các đường thẳng $$DE, DF$$ có phương không đổi và tương ứng không song song với $$AB, AC$$. Ta có thể phát biểu bài toán đó như sau.

**Bài toán 15.** Cho tam giác $$ABC$$ và các đường thẳng $$\Delta, \Delta_B, \Delta_C$$ cố định sao cho $$\Delta_B$$ không song song với $$AB$$, $$\Delta_C$$ không song song với $$AC$$. $$D$$ thay đổi trên $$\Delta$$. $$E, F$$ theo thứ tự thuộc $$AB, AC$$ sao cho $$DE \parallel \Delta_B$$, $$DF \parallel \Delta_C$$. Chứng minh rằng giao điểm tiếp tuyến tại $$E, F$$ của đường tròn $$(AEF)$$ luôn thuộc một đường cố định.

Ta có thể tổng quát bài toán 1 cho điểm $$D$$ bất kỳ trong mặt phẳng như sau.

**Bài toán 16.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ và điểm $$D$$ bất kỳ trong mặt phẳng. $$E, F$$ theo thứ tự là hình chiếu của $$D$$ trên $$AB, AC$$. Giả sử $$EF$$ cắt $$BC, AO$$ theo thứ tự ở $$M, N$$; $$AD$$ cắt $$BC$$ tại $$P$$.
a) Chứng minh rằng $$A, M, N, P$$ cùng thuộc một đường tròn.
b) Đường tròn $$(AMN)$$ cắt $$(O)$$ tại $$Q$$ khác $$A$$. $$MQ$$ cắt $$(O)$$ tại $$R$$ khác $$Q$$. Chứng minh rằng $$\angle BAP = \angle CAR$$.
c) Chứng minh rằng khi $$B, C, D$$ và $$(O)$$ cố định thì giao điểm các tiếp tuyến tại $$E, F$$ của đường tròn $$(AEF)$$ luôn thuộc một đường tròn cố định.

![Hình vẽ Bài toán 16](/public/epsilon/so-07/figures/fig13-12.svg)

Từ bài toán 16, chúng ta có thể đề xuất các bài toán sau.

**Bài toán 17.** Cho tam giác $$ABC$$ không cân nội tiếp đường tròn $$(O)$$, điểm $$M$$ trên phân giác góc $$\angle BAC$$. $$A_1, B_1, C_1$$ theo thứ tự là hình chiếu vuông góc của $$M$$ trên $$BC, CA, AB$$. $$A_1C_1$$ cắt $$AC$$ tại $$B_2$$. $$BO$$ cắt $$A_1C_1$$ tại $$B_3$$. Đường tròn $$(BB_2B_3)$$ cắt $$(O)$$ tại $$B_4$$ khác $$B$$. $$B_2B_4$$ cắt $$(O)$$ tại $$B_5$$ khác $$B_4$$. $$C_5$$ xác định tương tự. Chứng minh rằng $$AM, BB_5, CC_5$$ đồng quy.

**Bài toán 18.** Cho tam giác $$ABC$$ không cân nội tiếp đường tròn $$(O)$$, điểm $$M$$ nằm trong tam giác $$ABC$$. $$AM, BM, CM$$ cắt $$BC, CA, AB$$ theo thứ tự ở $$A_1, B_1, C_1$$. Gọi $$A_b, A_c$$ theo thứ tự là hình chiếu vuông góc của $$M$$ trên $$AB, AC$$. $$AO$$ cắt $$A_bA_c$$ tại $$A_2$$. Đường tròn $$(AA_1A_2)$$ cắt $$A_bA_c, (O)$$ theo thứ tự ở $$A_a, A_3$$ trong đó $$A_3$$ khác $$A$$. $$A_aA_3$$ cắt $$(O)$$ tại $$A_4$$ khác $$A_3$$. $$B_4, C_4$$ xác định tương tự. Chứng minh rằng $$AA_4, BB_4, CC_4$$ đồng quy.

Với tư tưởng tạo ra các yếu tố cố định và thay đổi, tác giả xin đề xuất các bài toán tổng quát sau để bạn đọc cùng suy nghĩ.

**Bài toán 19.** Cho đường tròn $$(O)$$ có dây $$BC$$ cố định và $$A$$ thay đổi trên $$(O)$$. $$P$$ là điểm cố định trong mặt phẳng. $$E, F$$ theo thứ tự là hình chiếu vuông góc của $$P$$ trên $$AB, AC$$. Chứng minh giao điểm các tiếp tuyến tại $$E, F$$ của đường tròn $$(AEF)$$ luôn thuộc một đường tròn cố định.

**Bài toán 20.** Cho đường tròn $$(O)$$ và dây $$BC$$ cố định, $$AD$$ là một đường kính thay đổi của $$(O)$$. $$P$$ là một điểm cố định trong mặt phẳng. $$E, F, G, H$$ theo thứ tự là hình chiếu vuông góc của $$P$$ trên $$AB, AC, DB, DC$$. $$S$$ là giao điểm các tiếp tuyến tại $$E, F$$ của đường tròn $$(AEF)$$. $$T$$ là giao điểm các tiếp tuyến tại $$G, H$$ của đường tròn $$(DGH)$$. Chứng minh rằng $$ST$$ luôn đi qua một điểm cố định.

Như vậy, tác giả đã trình bày xong một số khai thác và phát triển xung quanh bài hình học số 3 trong kỳ VMO 2016. Mong rằng độc giả tiếp tục khai thác được nhiều điều thú vị xung quanh cấu hình này.

Tác giả xin chân thành cảm ơn thầy Trần Quang Hùng giáo viên trường THPT chuyên KHTN đã đọc và đưa ra những ý kiến quý báu để bài viết được hoàn thiện hơn.

## Tài liệu tham khảo

[1] Trần Nam Dũng, Võ Quốc Bá Cẩn, Trần Quang Hùng, Lê Phúc Lữ, *Lời giải và bình luận đề thi VMO 2016*, [https://www.dropbox.com/s/kuqimymkcz3dcy8/loi_giai_quoc_gia.pdf](https://www.dropbox.com/s/kuqimymkcz3dcy8/loi_giai_quoc_gia.pdf)
[2] Trần Quang Hùng, *Về một bài toán hay trên THTT*, Blog Hình học sơ cấp, [http://analgeomatica.blogspot.com/2014/06/ve-mot-bai-toan-hay-tren-thtt.html](http://analgeomatica.blogspot.com/2014/06/ve-mot-bai-toan-hay-tren-thtt.html)
