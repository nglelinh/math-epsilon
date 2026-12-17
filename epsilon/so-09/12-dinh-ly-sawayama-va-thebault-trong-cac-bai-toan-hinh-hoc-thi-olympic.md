---
layout: epsilon_article
issue_slug: "so-09"
slug: "12-dinh-ly-sawayama-va-thebault-trong-cac-bai-toan-hinh-hoc-thi-olympic"
section: "Hình học"
title: "Định lý Sawayama và Thébault trong các bài toán hình học thi Olympic"
author: "Trần Quang Hùng, Dương Ánh Ngọc"
pages: "93–116"
year: 2016
lang: vi
permalink: /epsilon/so-09/dinh-ly-sawayama-va-thebault-trong-cac-bai-toan-hinh-hoc-thi-olympic/
---

**Tác giả:**
- Trần Quang Hùng *(Tổ toán, trường THPT Chuyên KHTN, Hà Nội)*
- Dương Ánh Ngọc *(Lớp 10 A1 Toán, trường THPT Chuyên KHTN, Hà Nội)*

Bài viết tập trung vào việc phát triển các ứng dụng định lý nổi tiếng của Sawayama và Thébault trong các bài toán hình học thi Olympic.

## 1. Mở đầu

Định lý Thébault là một trong những định lý đẹp bậc nhất của hình học phẳng. Nguyên liệu chủ yếu trong chứng minh định lý này là bổ đề của Sawayama. Vì vậy chúng được gộp chung thành tên gọi là định lý Sawayama và Thébault, xem [1, 2, 3]. Bổ đề Sawayama được phát biểu như sau, tham khảo [2, 3].

**Bài toán 1 (Bổ đề Sawayama).** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. $$D$$ là một điểm thuộc đoạn $$BC$$. Đường tròn $$(K)$$ tiếp xúc $$DA, DC$$ lần lượt tại $$M, N$$ và tiếp xúc trong $$(O)$$. Chứng minh rằng $$MN$$ đi qua tâm nội tiếp tam giác $$ABC$$.

![Hình 12.1: Bổ đề Sawayama](/public/epsilon/so-09/figures/fig12-01.svg)

**Chứng minh.** Gọi phân giác góc $$\angle BAC$$ cắt $$(O)$$ tại $$E$$ khác $$A$$. $$AE$$ cắt $$MN$$ tại $$I$$. $$(K)$$ tiếp xúc $$(O)$$ tại $$F$$. Dễ có $$E, N, F$$ thẳng hàng và $$EB^2 = EC^2 = EN \cdot EF$$.

Ta lại có $$\angle FMN = \frac{1}{2}\angle FKN = \frac{1}{2}\angle FOE = \angle FAE$$ suy ra tứ giác $$AFIM$$ nội tiếp. Suy ra

$$\angle IFN = \angle MFN - \angle MFI = \angle DMN - \angle MFI = \angle AFI - \angle MFI = \angle AFM = \angle AIM = \angle EIN$$

Từ đó $$\triangle EIN \sim \triangle EFI$$ suy ra $$EI^2 = EN \cdot EF = EC^2 = EB^2$$. Suy ra $$I$$ là tâm nội tiếp tam giác $$ABC$$. Ta có điều phải chứng minh. $$\square$$

Định lý Thébault là một hệ quả trực tiếp của bổ đề trên.

**Bài toán 2 (Định lý Thébault).** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. $$D$$ là một điểm thuộc đoạn $$BC$$. Đường tròn $$(K)$$ tiếp xúc $$DA, DC$$ và tiếp xúc trong $$(O)$$. Đường tròn $$(L)$$ tiếp xúc $$DA, DB$$ và tiếp xúc trong $$(O)$$. Chứng minh rằng $$KL$$ đi qua tâm nội tiếp tam giác $$ABC$$.

Chứng minh xem chi tiết trong [1, 4]. Sau đây là một phát biểu khác của bổ đề Sawayama trên tứ giác nội tiếp.

**Bài toán 3.** Cho tứ giác $$ABCD$$ nội tiếp đường tròn $$(O)$$. Hai đường chéo $$AC$$ và $$BD$$ cắt nhau tại $$E$$. Đường tròn $$(K)$$ tiếp xúc với đoạn $$EC, ED$$ tại $$M, N$$ và tiếp xúc trong $$(O)$$. Chứng minh rằng $$MN$$ đi qua tâm nội tiếp của tam giác $$ACD$$ và tam giác $$BCD$$.

**Bài toán 4 (Định lý Sawayama và Thébault mở rộng với tâm bàng tiếp).** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. $$D$$ là một điểm thuộc tia đối tia $$CB$$. Đường tròn $$(K)$$ tiếp xúc $$DA, DC$$ lần lượt tại $$M, N$$ và tiếp xúc ngoài $$(O)$$. Chứng minh rằng $$MN$$ đi qua tâm bàng tiếp ứng với đỉnh $$B$$ của tam giác $$ABC$$.

**Chứng minh.** Gọi phân giác ngoài tại đỉnh $$A$$ cắt $$(O)$$ tại $$E$$ khác $$A$$. $$AE$$ cắt $$MN$$ tại $$J$$. $$(K)$$ tiếp xúc $$(O)$$ tại $$F$$. Dễ có $$E, N, F$$ thẳng hàng và $$EB^2 = EC^2 = EN \cdot EF$$. Ta lại có $$\angle FMN = \frac{1}{2}\angle FKN = \frac{1}{2}\angle FOE = \angle FBE = \angle FAJ$$ suy ra tứ giác $$AFMJ$$ nội tiếp. Suy ra

$$\angle EFJ = 180^\circ - \angle NFJ = 180^\circ - \angle NFM - \angle MFJ = 180^\circ - \angle JMA - \angle MAJ = \angle MJA$$

Từ đó $$\triangle EFJ \sim \triangle EJN$$ suy ra $$EJ^2 = EN \cdot EF = EC^2 = EB^2$$. Suy ra $$J$$ là tâm bàng tiếp ứng với đỉnh $$B$$ của tam giác $$ABC$$. Ta có điều phải chứng minh. $$\square$$

Cả hai phát biểu trên đều rất hay dùng trong các bài toán hình học khác nhau. Trên là một vài bài toán điểm qua định lý Sawayama và Thébault cũng như một số các mở rộng.

## 2. Một số bài toán ứng dụng

Định lý Sawayama và Thébault có thể coi là một bổ đề thông dụng trong các bài toán Olympic khó, đôi khi việc dùng nó thông dụng và hiển nhiên tới mức khó nhận ra vai trò của nó. Chúng ta hãy bắt đầu các bài toán chọn đội tuyển Việt Nam 2014, tham khảo [4].

**Bài toán 5 (VNTST 2014).** Cho tam giác $$ABC$$ nội tiếp trong đường tròn $$(O)$$. Trên cung $$\overset{\frown}{BC}$$ không chứa $$A$$ của $$(O)$$ lấy điểm $$D$$. Giả sử $$CD$$ cắt $$AB$$ ở $$E$$ và $$BD$$ cắt $$AC$$ ở $$F$$. Gọi $$(K)$$ là đường tròn nằm trong tam giác $$EBD$$, tiếp xúc với $$EB, ED$$ và tiếp xúc với đường tròn $$(O)$$. Gọi $$(L)$$ là đường tròn nằm trong tam giác $$FCD$$, tiếp xúc với $$FC, FD$$ và tiếp xúc với đường tròn $$(O)$$. Gọi $$M$$ là tiếp điểm của $$(K)$$ với $$BE$$ và $$N$$ là tiếp điểm của $$(L)$$ với $$CF$$. Chứng minh rằng đường tròn đường kính $$MN$$ luôn đi qua một điểm cố định khi $$D$$ di chuyển.

![Hình 12.2: Bài toán VNTST 2014](/public/epsilon/so-09/figures/fig12-02.svg)

**Chứng minh.** Gọi $$(K)$$ tiếp xúc $$ED$$ tại $$G$$ và $$(L)$$ tiếp xúc $$FD$$ tại $$H$$. Theo Định lý Sawayama và Thébault mở rộng cho tâm bàng tiếp thì $$MG, NH$$ đi qua tâm bàng tiếp $$J$$ ứng với đỉnh $$A$$. Từ đó theo tính chất góc của phân giác, góc tạo bởi $$(EK, LF) = \frac{1}{2}(\angle A + \angle D) = 90^\circ$$, do đó $$EK \perp LF$$. Lại dễ có $$MG \perp EK \perp LF \perp NH$$, từ đó $$MG$$ vuông góc $$NH$$ tại $$J$$ nên đường tròn đường kính $$MN$$ đi qua $$J$$ cố định. $$\square$$

Bài toán có thể mở rộng thú vị hơn như sau, tham khảo [4].

**Bài toán 6.** Cho tam giác $$ABC$$. Một đường tròn $$(O)$$ bất kỳ cố định đi qua $$B, C$$. $$D$$ là điểm di chuyển trên $$(O)$$ sao cho $$A, D$$ khác phía $$BC$$. Giả sử $$CD$$ cắt $$AB$$ ở $$E$$ và $$BD$$ cắt $$AC$$ ở $$F$$. Gọi $$(K)$$ là đường tròn tiếp xúc $$EB, ED$$ lần lượt tại $$M, N$$ và tiếp xúc trong $$(O)$$. Gọi $$(L)$$ là đường tròn tiếp xúc $$FC, FD$$ lần lượt tại $$P, Q$$ và tiếp xúc trong $$(O)$$. Chứng minh rằng giao điểm của $$MN, PQ$$ luôn nằm trên một đường tròn cố định khi $$D$$ di chuyển.

**Chứng minh.** Gọi $$AB, AC$$ lần lượt cắt $$(O)$$ tại $$G, H$$ khác $$B, C$$. Áp dụng định lý Sawayama và Thébault mở rộng vào tam giác $$GBC, HBC$$ thì $$MN$$ đi qua tâm bàng tiếp $$S$$ ứng với đỉnh $$G$$ của tam giác $$BGC$$ cố định và $$PQ$$ đi qua tâm bàng tiếp $$T$$ ứng với đỉnh $$H$$ của tam giác $$HBC$$ cố định. Gọi $$MN$$ cắt $$PQ$$ tại $$R$$, chú ý $$EK \perp MN, FL \perp PQ$$, theo tính chất góc của phân giác thì $$180^\circ - \angle(MN, PQ) = \angle(EK, FL) = \frac{1}{2}(\angle A + \angle D)$$. Vì $$(O)$$ cố định nên $$\angle D$$ không đổi, từ đó $$\angle R$$ không đổi và $$S, T$$ cố định nên $$R$$ thuộc đường tròn cố định đi qua $$S, T$$. $$\square$$

Các bạn hãy làm hai bài toán sau để luyện tập thêm về dạng này.

**Bài toán 7.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. $$P$$ là điểm di chuyển trên cung $$\overset{\frown}{BC}$$ chứa $$A$$ của $$(O)$$. $$PB, PC$$ cắt $$CA, AB$$ lần lượt tại $$E, F$$. Đường tròn $$(K)$$ tiếp xúc đoạn $$EA, EB$$ và tiếp xúc trong $$(O)$$. Đường tròn $$(L)$$ tiếp xúc đoạn $$FB, FC$$ và tiếp xúc $$\overset{\frown}{BC}$$ không chứa $$A$$ của $$(O)$$. $$(K)$$ tiếp xúc $$AC$$ tại $$M$$ và $$(L)$$ tiếp xúc $$AB$$ tại $$N$$. Chứng minh rằng đường tròn đường kính $$MN$$ luôn đi một điểm cố định khi $$P$$ di chuyển.

**Bài toán 8.** Cho tam giác $$ABC$$ và đường tròn $$(O)$$ cố định đi qua $$B, C$$. $$D$$ là điểm di chuyển trên cung $$\overset{\frown}{BC}$$ của $$(O)$$ sao cho $$D, A$$ cùng phía $$BC$$. $$DB, DC$$ cắt $$CA, AB$$ lần lượt tại $$E, F$$. Đường tròn $$(K)$$ tiếp xúc đoạn $$EA, EB$$ tại $$M, N$$ và tiếp xúc trong $$(O)$$. Đường tròn $$(L)$$ tiếp xúc đoạn $$FB, FC$$ tại $$P, Q$$ và tiếp xúc $$(O)$$ tại một điểm không cùng phía $$A$$ so với $$BC$$. Chứng minh rằng giao điểm của $$MN$$ và $$PQ$$ luôn thuộc một đường tròn cố định khi $$P$$ di chuyển.

Bài toán tiếp sau tham khảo [1, 5].

**Bài toán 9.** Cho tứ giác $$ABCD$$ nội tiếp đường tròn $$(O)$$ có $$AC$$ cắt $$BD$$ tại $$E$$. Đường tròn $$(K)$$ tiếp xúc đoạn $$EA, ED$$ và tiếp xúc trong $$(O)$$. Đường tròn $$(L)$$ tiếp xúc đoạn $$EB, EC$$ và tiếp xúc trong $$(O)$$. Chứng minh rằng trục đẳng phương của $$(K)$$ và $$(L)$$ chia đôi các cung $$\overset{\frown}{AB}$$ và $$\overset{\frown}{CD}$$ của $$(O)$$.

![Hình 12.3: Bài toán 9](/public/epsilon/so-09/figures/fig12-03.svg)

**Chứng minh.** Gọi $$(K)$$ tiếp xúc $$AC, BD$$ tại $$M, N$$. $$(L)$$ tiếp xúc $$AC, BD$$ tại $$P, Q$$. Theo định lý Sawayama và Thébault thì $$MN$$ đi qua tâm nội tiếp $$I$$ của tam giác $$DAB$$ và $$PQ$$ đi qua tâm nội tiếp $$J$$ của tam giác $$CAB$$. Gọi $$S, T$$ là trung điểm các cung $$\overset{\frown}{AB}$$ và $$\overset{\frown}{CD}$$ của $$(O)$$. Ta dễ chứng minh $$ST$$ song song với phân giác $$\angle AEB$$ và vuông góc với phân giác $$\angle BEC$$. Cũng dễ chứng minh tứ giác $$AIJB$$ nội tiếp nên $$IJ$$ cắt $$EA, EB$$ tạo thành một tam giác cân nên $$IJ \perp ST$$. Hơn nữa $$DI, CJ$$ đi qua $$S$$ và $$SI = SA = SB = SJ$$. Từ đó tam giác $$SIJ$$ cân và $$ST \perp IJ$$ nên $$ST$$ chia đôi $$IJ$$. Trong hình thang $$MNPQ$$ có $$ST \parallel MN \parallel PQ$$ và $$ST$$ chia đôi $$IJ$$ nên $$ST$$ là đường trung bình nên $$ST$$ đi qua trung điểm của $$MP, NQ$$, vậy $$ST$$ chính là trục đẳng phương của $$(K)$$ và $$(L)$$. Đó là điều phải chứng minh. $$\square$$

Bài toán tiếp sau là một hệ quả của bài trên.

**Bài toán 10.** Cho tứ giác $$ABCD$$ nội tiếp đường tròn $$(O)$$ có $$AC$$ cắt $$BD$$ tại $$E$$. Đường tròn $$(K)$$ tiếp xúc đoạn $$EA, ED$$ và tiếp xúc trong $$(O)$$. Đường tròn $$(L)$$ tiếp xúc đoạn $$EB, EC$$ và tiếp xúc trong $$(O)$$. Chứng minh rằng có một tiếp tuyến chung ngoài của $$(K)$$ và $$(L)$$ song song $$AB$$.

![Hình 12.4: Bài toán 10](/public/epsilon/so-09/figures/fig12-04.svg)

**Chứng minh.** Gọi tiếp tuyến chung ngoài của $$(K)$$ và $$(L)$$ gần $$AB$$ hơn cắt $$(O)$$ tại $$M, N$$. $$(K), (L)$$ tiếp xúc $$(O)$$ tại $$P, Q$$ và tiếp xúc $$MN$$ tại $$G, H$$. Theo chứng minh của định lý Sawayama và Thébault thì $$PG, QH$$ đi qua trung điểm $$S$$ của cung $$\overset{\frown}{MN}$$. Lại có $$SG \cdot SP = SM^2 = SN^2 = SH \cdot SQ$$. Từ đó $$S$$ thuộc trục đẳng phương của $$(K)$$ và $$(L)$$. Theo bài trước $$S$$ là trung điểm cung $$\overset{\frown}{AB}$$. Vậy cung $$\overset{\frown}{MN}, \overset{\frown}{AB}$$ có chung trung điểm $$S$$ nên $$MN \parallel AB$$. Ta có điều phải chứng minh. $$\square$$

Bài toán trên lại có một hệ quả thú vị khác như sau.

**Bài toán 11.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. $$D$$ là một điểm thuộc đoạn $$BC$$. Đường tròn $$(K)$$ tiếp xúc $$DA, DC$$ và tiếp xúc trong $$(O)$$. Đường tròn $$(L)$$ tiếp xúc $$DA, DB$$ và tiếp xúc trong $$(O)$$. Tiếp tuyến chung trong khác $$AD$$ của $$(K)$$ và $$(L)$$ cắt cung $$\overset{\frown}{BC}$$ không chứa $$A$$ của $$(O)$$ tại $$E$$. Chứng minh rằng $$\angle DAB = \angle EAC$$.

![Hình 12.5: Bài toán 11](/public/epsilon/so-09/figures/fig12-05.svg)

**Chứng minh.** Gọi $$AD$$ cắt $$(O)$$ tại $$F$$ khác $$A$$. Tiếp tuyến chung trong khác $$AD$$ của $$(K)$$ và $$(L)$$ cắt $$(O)$$ tại $$G$$ khác $$E$$. Áp dụng bài trước vào tứ giác $$AEFG$$, ta thấy $$BC$$ là tiếp tuyến chung ngoài của $$(K)$$ và $$(L)$$ gần $$EF$$ hơn nên $$BC \parallel EF$$. Từ đó dễ thấy $$\angle DAB = \angle EAC$$. Ta có điều phải chứng minh. $$\square$$

Chúng ta thu được một hệ quả đơn giản của bài toán trên như sau.

**Bài toán 12.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ với đường cao $$AH$$. Đường tròn $$(K)$$ tiếp xúc $$HA, HC$$ và tiếp xúc trong $$(O)$$. Đường tròn $$(L)$$ tiếp xúc $$HA, HB$$ và tiếp xúc trong $$(O)$$. Chứng minh rằng tiếp tuyến chung trong khác $$AH$$ của $$(K)$$ và $$(L)$$ đi qua điểm đối tâm của $$A$$ trên $$(O)$$.

Bài toán sau có một phần là đề chọn đội Romani năm 2006 và bổ sung thêm một điều kiện tham khảo [6, 7, 8], lời giải sau dựa vào ý tưởng của Telv Cohl trong [6].

**Bài toán 13.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ với đường cao $$AH$$. Đường tròn $$(K)$$ tiếp xúc $$HA, HC$$ và tiếp xúc trong $$(O)$$. Đường tròn $$(L)$$ tiếp xúc $$HA, HB$$ và tiếp xúc trong $$(O)$$. Chứng minh rằng các điều kiện sau là tương đương:
1. $$AB + AC = 2BC$$.
2. Tiếp tuyến chung trong khác $$AH$$ của $$(K)$$ và $$(L)$$ chia đôi $$BC$$.
3. $$KL$$ đi qua trực tâm tam giác $$ABC$$.

![Hình 12.6: Bài toán 13](/public/epsilon/so-09/figures/fig12-06.svg)

**Chứng minh.** Nhờ bài toán trên ta thấy các điều kiện 2) và 3) là tương đương. Ta sẽ chứng minh 1) và 3) tương đương là xong, thật vậy. Gọi $$(K)$$ tiếp xúc $$HC, HA$$ tại $$P, Q$$. Gọi $$(L)$$ tiếp xúc $$HB, HA$$ tại $$M, N$$. Theo định lý Sawayama và Thébault thì $$MN, PQ, KL$$ đồng quy tại tâm nội tiếp $$I$$ của tam giác $$ABC$$. Dễ thấy các tam giác $$HMN$$ và $$HPQ$$ vuông cân nên $$MI$$ là phân giác $$\angle LMH$$ và $$PI$$ là phân giác $$\angle KPH$$. Từ đó dễ có các đoạn thẳng bằng nhau $$IL = IH = IK$$ suy ra $$I$$ là trung điểm $$KL$$. Gọi $$D$$ là hình chiếu của $$I$$ lên $$BC$$ thì $$D$$ là trung điểm $$MP$$. Gọi tiếp tuyến chung trong khác $$AH$$ của $$(K)$$ và $$(L)$$ cắt $$BC$$ tại $$R$$. Theo tính chất tiếp tuyến cắt nhau của hai đường tròn ngoài nhau dễ có $$HM = RP$$ nên $$D$$ là trung điểm $$HR$$. Gọi $$AI$$ cắt $$(O)$$ tại $$E$$ khác $$A$$. Ta thấy $$R$$ là trung điểm $$BC$$ khi và chỉ khi $$ER \perp BC$$ khi và chỉ khi $$I$$ là trung điểm $$AE$$. Theo hệ quả định lý Ptolemy điều này tương đương $$AB + AC = 2BC$$. Ta có điều phải chứng minh. $$\square$$

**Nhận xét 2.1.** Với ý tưởng tương tự lời giải trên bạn đọc có thể đề xuất một số vấn đề tổng quát hơn.

Bài toán tiếp tục sau xuất hiện trong kỳ thi Olympic chuyên KHTN năm 2015, tham khảo [9].

**Bài toán 14.** Cho tứ giác $$ABCD$$ nội tiếp đường tròn $$(O)$$. Gọi $$I, J$$ là tâm nội tiếp tam giác $$BAD, CAD$$. Gọi $$DI, AJ$$ lần lượt cắt $$(O)$$ tại $$S, T$$ khác $$D, A$$. Đường thẳng $$IJ$$ lần lượt cắt $$AB, CD$$ tại $$M, N$$.

a) Chứng minh rằng $$SM$$ và $$TN$$ cắt nhau trên đường tròn $$(O)$$.

b) Gọi đường tròn ngoại tiếp tam giác $$ABN$$ cắt $$CD$$ tại $$P$$ khác $$N$$. Đường tròn ngoại tiếp tam giác $$CDM$$ cắt $$AB$$ tại $$Q$$ khác $$M$$. Chứng minh rằng $$PQ$$ đi qua tâm nội tiếp hai tam giác $$ABC$$ và $$DBC$$.

**Chứng minh.** a) Dễ thấy tam giác $$SAI$$ và $$TDJ$$ cân và có $$\angle ASI = \angle DTJ$$ nên hai tam giác đó đồng dạng. Lại dễ chứng minh tứ giác $$AIJD$$ nội tiếp nên $$\angle MAI = \angle IAD = \angle DJN$$ và $$\angle NDJ = \angle JDA = \angle AIM$$. Từ đó hai tam giác $$MAI$$ và $$NJD$$ đồng dạng. Từ đó suy ra $$SMA$$ và $$TNJ$$ đồng dạng. Vậy $$\angle ASM = \angle NTJ$$ do đó $$SM$$ và $$TN$$ cắt nhau tại $$E$$ trên đường tròn $$(O)$$.

b) Gọi $$AB$$ cắt $$CD$$ tại $$G$$. $$GE$$ cắt $$(O)$$ tại $$F$$ khác $$E$$. Ta thấy $$GC \cdot GD = GE \cdot GF = GM \cdot GQ$$. Từ đó tứ giác $$MQFE$$ nội tiếp nên $$\angle QFE = \angle AME = \angle MAS + \angle MSA = \angle MBS + \angle AFE = \angle SFA + \angle ASE = \angle EFS$$. Từ đó $$S, Q, F$$ thẳng hàng. Tương tự $$T, P, F$$ thẳng hàng. Từ chứng minh trên $$SMA$$ và $$TNJ$$ đồng dạng nên tam giác $$GMN$$ cân suy ra $$GM = GN$$. Lại có $$GM \cdot GQ = GN \cdot GP$$ nên $$GP = GQ$$ suy ra $$PQ \parallel MN \parallel ST$$. Từ đó đường tròn ngoại tiếp tam giác $$FPQ$$ tiếp xúc $$(O)$$. Vậy theo định lý Poncelet nếu $$PQ$$ cắt $$DB, AC$$ tại $$U, V$$ thì đường tròn ngoại tiếp tam giác $$FUV$$ cũng tiếp xúc $$(O)$$ và tiếp xúc $$DB, AC$$. Từ đó theo định lý Sawayama và Thébault thì $$PQ$$ đi qua tâm nội tiếp hai tam giác $$ABC$$ và $$DBC$$. $$\square$$

**Nhận xét.** Đây là bài toán sử dụng hai bổ đề quan trọng là định lý Sawayama và Thébault và định lý Poncelet. Chú ý rằng với định lý Sawayama và Thébault thì hiểu một cách chặt chẽ phải phát biểu trên đường chéo của tứ giác nội tiếp, do đó việc sử dụng định lý Poncelet để đưa về đường tròn $$FUV$$ tiếp xúc với $$CA, BD$$ là cần thiết. Chúng tôi xin nhắc lại định lý Poncelet.

**Bài toán 15 (Định lý Poncelet).** Cho tứ giác $$ABCD$$ nội tiếp đường tròn $$(O)$$. Đường tròn $$(K)$$ tiếp xúc $$AB, CD$$ tại $$M, N$$. Đường tròn $$(L)$$ tiếp xúc với $$AC, BD$$ tại $$P, Q$$. Chứng minh rằng nếu $$M, N, P, Q$$ thẳng hàng thì $$(K), (L)$$ và $$(O)$$ đồng trục.

Chứng minh chi tiết và mở rộng định lý này xem trong [10]. Bài toán gốc có thể phát biểu gọn lại chỉ còn một ý như sau.

**Bài toán 16.** Cho tứ giác $$ABCD$$ nội tiếp đường tròn $$(O)$$. Gọi $$I, J$$ là tâm nội tiếp tam giác $$BAD, CAD$$. Đường thẳng $$IJ$$ lần lượt cắt $$AB, CD$$ tại $$M, N$$. Gọi đường tròn ngoại tiếp tam giác $$ABN$$ cắt $$CD$$ tại $$P$$ khác $$N$$. Đường tròn ngoại tiếp tam giác $$CDM$$ cắt $$AB$$ tại $$Q$$ khác $$M$$. Chứng minh rằng $$PQ$$ đi qua tâm nội tiếp hai tam giác $$ABC$$ và $$DBC$$.

Đây là một trong những khai thác thú vị của định lý Sawayama và Thébault. Khai thác này hoàn toàn có thể viết lại trên các đường chéo như sau.

**Bài toán 17.** Cho tứ giác $$ABCD$$ nội tiếp đường tròn $$(O)$$. Gọi $$I, J$$ là tâm nội tiếp tam giác $$BAD, CAD$$. Đường thẳng $$IJ$$ lần lượt cắt $$AC, BD$$ tại $$M, N$$. Gọi đường tròn ngoại tiếp tam giác $$ACN$$ cắt $$BD$$ tại $$P$$ khác $$N$$. Đường tròn ngoại tiếp tam giác $$BDM$$ cắt $$AC$$ tại $$Q$$ khác $$M$$. Chứng minh rằng $$PQ$$ đi qua tâm bàng tiếp góc $$\angle A$$ và $$\angle D$$ của hai tam giác $$ABC$$ và $$DBC$$.

Bài toán có một mở rộng khác đơn giản nhưng thú vị như sau.

**Bài toán 18.** Cho tứ giác $$ABCD$$ nội tiếp đường tròn $$(O)$$. Gọi $$S, T$$ là trung điểm các cung nhỏ $$\overset{\frown}{AB}, \overset{\frown}{CD}$$. $$M, N$$ lần lượt thuộc $$AB, CD$$. Gọi đường tròn ngoại tiếp tam giác $$ABN$$ cắt $$CD$$ tại $$P$$ khác $$N$$. Đường tròn ngoại tiếp tam giác $$CDM$$ cắt $$AB$$ tại $$Q$$ khác $$M$$. Chứng minh rằng $$SM$$ và $$TN$$ cắt nhau trên $$(O)$$ khi và chỉ khi $$SQ$$ và $$TP$$ cắt nhau trên $$(O)$$.

Chúng ta sẽ chuyển sang một vấn đề tiếp theo, đây là một bài toán quan trọng liên quan tới nhiều bài toán khác, tham khảo [21, 22, 23].

**Bài toán 19.** Cho tứ giác $$ABCD$$ nội tiếp đường tròn $$(O)$$. Hai đường chéo $$AC$$ và $$BD$$ cắt nhau tại $$E$$. Đường tròn $$(K)$$ tiếp xúc với đoạn $$EC, ED$$ và tiếp xúc trong $$(O)$$ tại $$P$$. Chứng minh rằng phân giác $$\angle CPD$$ đi qua tâm nội tiếp tam giác $$ECD$$ và phân giác $$\angle APB$$ đi qua tâm nội tiếp tam giác $$EAB$$.

**Chứng minh.** Gọi $$(K)$$ tiếp xúc đoạn $$EC, ED$$ tại $$M, N$$. Gọi $$J, L$$ là tâm nội tiếp tam giác $$ACD$$ và $$BCD$$. Theo định lý Sawayama và Thébault thì $$MN$$ đi qua $$J, L$$. Hơn nữa các tứ giác $$PCML$$ và $$PDNJ$$ nội tiếp. Gọi đường tròn ngoại tiếp hai tứ giác này cắt nhau tại $$I$$ khác $$P$$. Ta có $$\angle DIP = \angle DNP = \angle NMP = \angle LCP$$. Từ đó $$D, I, L$$ thẳng hàng. Tương tự $$C, I, J$$ thẳng hàng nên $$I$$ là tâm nội tiếp tam giác $$ECD$$. Từ đó dễ có $$\angle DPI = \angle INE = \angle IME = \angle CPI$$ nên $$PI$$ là phân giác $$\angle CPD$$. Xét tam giác $$EAB$$ có đường tròn $$(O)$$ qua $$A, B$$ và $$(K)$$ tiếp xúc $$EA, EB$$ và tiếp xúc trong $$(O)$$ tại $$P$$. Theo phần vừa chứng minh thì phân giác $$\angle APB$$ đi qua tâm nội tiếp tam giác $$EAB$$. $$\square$$

**Nhận xét 2.2.** Bài toán có nhiều biến thể khác nhau ví dụ như sau.

**Bài toán 20.** Cho tam giác $$ABC$$, một đường tròn $$(K)$$ qua $$B, C$$ và cắt cạnh $$CA, AB$$. Đường tròn $$(L)$$ tiếp xúc đoạn $$AB, AC$$ và tiếp xúc ngoài $$(K)$$ tại $$P$$. Chứng minh rằng phân giác $$\angle BPC$$ đi qua tâm nội tiếp tam giác $$ABC$$.

Cách chứng minh các biến thể này các bạn có thể áp dụng một cách hoàn toàn tương tự cách chứng minh bài toán trên nhưng với các mở rộng của định lý Sawayama và Thébault cho các tâm bàng tiếp và tiếp xúc ngoài. Bài toán trên dẫn tới một bài toán ứng dụng rất đẹp của định lý Sawayama và Thébault đề nghị bởi Vladimir Zajic, tham khảo [11].

**Bài toán 21.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. $$P$$ là một điểm trên cạnh $$BC$$, $$AP$$ cắt $$(O)$$ tại $$Q$$ khác $$A$$. Gọi $$(O_1)$$ là đường tròn tiếp xúc trong với $$(O)$$ và tiếp xúc với hai cạnh $$PA, PB$$. $$(O_2)$$ là đường tròn tiếp xúc trong với $$(O)$$ và tiếp xúc $$PC, PA$$. Gọi $$I_1, I_2$$ là tâm đường tròn nội tiếp các tam giác $$PBQ, PCQ$$. Chứng minh rằng $$O_1O_2, I_1I_2, BC$$ đồng quy.

![Hình 12.7: Bài toán 21](/public/epsilon/so-09/figures/fig12-07.svg)

**Chứng minh.** Gọi $$(O_1), (O_2)$$ tiếp xúc $$(O)$$ tại $$T_1, T_2$$. Theo chứng minh bài trước thì phân giác $$\angle CT_1Q$$ đi qua tâm $$I_2$$ là tâm nội tiếp tam giác $$PQC$$ và đi qua $$X_2$$ là điểm chính giữa cung $$\overset{\frown}{QC}$$. Tương tự phân giác $$\angle BT_2Q$$ đi qua tâm $$I_1$$ là tâm nội tiếp tam giác $$PQB$$ và đi qua $$X_1$$ là điểm chính giữa cung $$\overset{\frown}{QB}$$. Từ đó áp dụng Pascal cho sáu điểm $$\begin{pmatrix} T_1 & B & X_1 \\ C & T_2 & X_2 \end{pmatrix}$$ thu được $$BC$$ cắt $$T_1T_2$$ tại $$S$$ thuộc $$I_1I_2$$. Mặt khác dễ thấy $$S$$ thuộc $$O_1O_2$$, nên ta có điều phải chứng minh. $$\square$$

**Nhận xét.** Sử dụng hàng điều hòa, ta cũng dễ chứng minh được $$O_1I_1, O_2I_2$$ và $$AP$$ đồng quy. Bài toán được tác giả mở rộng hơn nữa, tham khảo [12].

**Bài toán 22.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ với $$P, Q$$ là hai điểm trên đoạn $$BC$$. $$AP, AQ$$ cắt $$(O)$$ tại $$M, N$$ khác $$A$$. Gọi $$(I_1), (I_2), (I_3), (I_4)$$ là đường tròn nội tiếp các tam giác $$PAB, QAC, QAB, PAC$$. Gọi $$(J_1), (J_2), (J_3), (J_4)$$ là các đường tròn lần lượt tiếp xúc với các đoạn $$PB, PM; QC, QN; QB, QN; PC, PM$$ và tiếp xúc trong $$(O)$$. Chứng minh rằng $$I_1I_2, I_3I_4, J_1J_2, J_3J_4$$ và $$BC$$ đồng quy.

Lời giải chi tiết bài trên các bạn có thể tham khảo [12]. Bài toán sau tham khảo trong [28].

**Bài toán 23.** Cho tam giác $$ABC$$ nhọn nội tiếp đường tròn $$(O)$$. Đường tròn $$(I)$$ tiếp xúc với cung nhỏ $$AB$$ và tiếp xúc với đoạn $$AB$$ tại $$Q$$. Đường tròn $$(J)$$ tiếp xúc với cung nhỏ $$AC$$ và tiếp xúc với đoạn $$AC$$ tại $$N$$. Tiếp tuyến chung ngoài không cắt đoạn $$AQ, AN$$ của $$(I)$$ và $$(J)$$ tiếp xúc $$(I), (J)$$ lần lượt tại $$M, P$$. Chứng minh rằng $$MN, PQ$$ cắt nhau trên phân giác $$\angle BAC$$ khi và chỉ khi $$MP \parallel BC$$.

**Chứng minh.** Gọi $$MP$$ cắt $$(O)$$ tại $$G, H$$ và $$AK$$ là đường cao của tam giác $$AGH$$. Gọi $$MN$$ cắt $$PQ$$ tại $$R$$. Theo định lý Sawayama và Thébault thì $$MN, PQ$$ cùng đi qua tâm nội tiếp của tam giác $$AGH$$ nên $$R$$ là tâm nội tiếp của tam giác $$AGH$$. Từ đó $$AR$$ là phân giác $$\angle GAH$$ hay cũng là phân giác $$\angle OAK$$ do $$AO, AK$$ đẳng giác trong $$\angle GAH$$. Từ đó $$AR$$ là phân giác $$\angle BAC$$ khi và chỉ khi $$AO, AK$$ đẳng giác trong $$\angle BAC$$ hay $$AK$$ là đường cao của tam giác $$ABC$$. Từ đó $$R$$ nằm trên phân giác $$\angle BAC$$ khi và chỉ khi $$MP \parallel BC$$. $$\square$$

Qua một số ví dụ trên các bạn phần nào thấy được các ứng dụng quan trọng của định lý Sawayama và Thébault trong các bài toán thi Olympic.

## 3. Một số bài toán liên quan

Phần này tôi xin đề nghị và sưu tập lại một số bài toán hay liên quan đến nội dung này có dẫn link tham khảo, các bạn hãy tự vẽ hình minh họa.

Bài toán sau tham khảo [13].

**Bài toán 24.** Cho tam giác $$ABC$$ nội tiếp $$(O)$$ có $$P$$ di chuyển trên cạnh $$BC$$. Đường tròn $$(K)$$ tiếp xúc $$PC$$ tại $$M$$, tiếp xúc $$PA$$ và tiếp xúc trong $$(O)$$. Đường tròn $$(L)$$ tiếp xúc $$PB$$ tại $$N$$, tiếp xúc $$PA$$ và tiếp xúc trong $$(O)$$. $$AP$$ cắt $$(O)$$ tại $$Q$$ khác $$A$$. Chứng minh rằng đường tròn ngoại tiếp tam giác $$QMN$$ luôn đi qua một điểm cố định.

Lời giải sau sử dụng ý tưởng của Lym trong [13].

![Hình 12.8: Bài toán 24 và Bài toán 25](/public/epsilon/so-09/figures/fig12-08.svg)

**Lời giải thứ nhất.** Gọi $$X, Y$$ là tiếp điểm của $$(K)$$ và $$(L)$$ với $$(O)$$. $$E, F$$ là tiếp điểm của $$(K)$$ và $$(L)$$ với $$AP$$. $$(I)$$ nội tiếp tam giác $$ABC$$ và tiếp xúc $$BC$$ tại $$D$$. Gọi đường tròn $$A$$-Mixtilinear của tam giác $$ABC$$ tiếp xúc $$(O)$$ tại $$J$$, $$D'$$ là tiếp điểm của đường tròn bàng tiếp $$\angle A$$ với $$BC$$, $$J'$$ là giao điểm của $$AD'$$ với $$(O)$$. Theo tính chất quen thuộc của đường tròn Mixtilinear thì $$JJ' \parallel BC$$, vì vậy theo tính chất đối xứng thì $$JD$$ đi qua $$A'$$ đối xứng $$A$$ qua trung trực $$BC$$, nên $$PDJQ$$ nội tiếp. Mặt khác vì $$YN, XM$$ cùng đi qua điểm chính giữa cung $$\overset{\frown}{BC}$$ không chứa $$A$$ nên $$YNMX$$ nội tiếp. Hạ $$PS \perp LK$$ tại $$S$$, áp dụng định lí Sawayama và Thébault ta có $$K, L, I$$ thẳng hàng và $$\angle NIM = \angle NSM = 90^\circ$$. Theo tính chất của hai đường tròn cùng tiếp xúc đường tròn thứ ba, ta có $$BC, XY, KL$$ đồng quy tại $$T$$, do đó $$TP \cdot TD = TS \cdot TI = TN \cdot TM = TY \cdot TX = TB \cdot TC$$ suy ra $$PYXD$$ nội tiếp. Kết hợp với $$XYQJ, PDJQ$$ nội tiếp, ta chứng minh được $$QJ$$ đi qua $$T$$, thu được $$TQ \cdot TJ = TY \cdot TX = TN \cdot TM$$ suy ra $$(QMN)$$ đi qua $$J$$ cố định. $$\square$$

Ý tưởng lời giải thứ nhất khá trực tiếp và tự nhiên, tuy nhiên với lời giải thứ hai ta nhận thấy bài toán thực chất chỉ là một trường hợp đặc biệt của một kết quả rất đẹp được đề xuất bởi Vladimir Zajic, tham khảo [26].

**Bổ đề 14.** Gọi $$K$$ là một điểm bất kì trên đường tròn ngoại tiếp tam giác $$ABC$$, $$X$$ bất kì thuộc đường thẳng $$AK$$. Từ $$X$$ kẻ hai tiếp tuyến tới đường tròn nội tiếp $$(I)$$ của tam giác $$ABC$$, cắt $$BC$$ lần lượt tại $$Y, Z$$. Khi đó $$(KYZ)$$ đi qua tiếp điểm $$J$$ của đường tròn $$A$$-Mixtilinear của tam giác $$ABC$$ với $$(O)$$.

Lời giải sau dựa trên ý tưởng của Jean-Louis, tham khảo [27].

**Chứng minh.** Giả sử $$K$$ nằm trên cung $$\overset{\frown}{BC}$$ không chứa $$A$$ của $$(O)$$. Gọi $$I_a$$ là tâm bàng tiếp $$\angle A$$ của tam giác $$ABC$$, $$E$$ là điểm chính giữa $$\overset{\frown}{BC}$$ không chứa $$A$$ của $$(O)$$, $$T$$ là giao điểm của $$AX$$ và $$BC$$. $$I_a T$$ giao $$(BIC)$$ tại $$F$$, $$IX$$ giao $$I_a F$$ tại $$D$$. Từ $$TK \cdot TA = TB \cdot TC = TF \cdot I_a T$$ suy ra $$A, F, K, I_a$$ cùng thuộc một đường tròn. Kết hợp với tính chất quen thuộc của đường tròn Mixtilinear $$\angle IJE = 90^\circ$$, ta có

$$\angle IJK + \angle IFK = \angle IJE - \angle EJK + \angle IFI_a + \angle KFI_a = 90^\circ - \angle EAK + 90^\circ + \angle KAI_a = 180^\circ$$

nên $$JKFI$$ nội tiếp. Mà $$IFCB, BCKJ$$ nội tiếp, ta thu được $$KJ, BC, IF$$ đồng quy tại $$S$$. Mặt khác, gọi $$XY$$ cắt $$AB$$ tại $$L$$, áp dụng định lí Desargues cho tam giác $$LYB$$ và tam giác $$IDI_a$$ với $$LB$$ giao $$II_a$$ tại $$A$$, $$LY$$ giao $$ID$$ tại $$X$$, $$BY$$ giao $$I_a D$$ tại $$T$$, vì $$A, X, T$$ thẳng hàng nên $$LI, BI_a, YD$$ đồng quy tại tâm bàng tiếp $$\angle L$$ của tam giác $$LBY$$. Do đó $$\angle IYD = 90^\circ$$. Chứng minh tương tự ta có $$\angle IZD = 90^\circ$$, dễ thấy $$I, F, Y, Z, D$$ thuộc cùng một đường tròn. Theo tính chất phương tích thì $$SY \cdot SZ = SI \cdot SF = SK \cdot SJ$$, vậy $$Z, Y, K, J$$ thuộc cùng một đường tròn. $$\square$$

**Lời giải thứ hai.** Gọi $$D$$ là tiếp điểm của đường tròn nội tiếp $$(I)$$ với $$BC$$. Kẻ tiếp tuyến $$NZ, MY$$ tới $$(I)$$. Vì tam giác $$PNF$$ cân nên dễ thấy $$\angle ZIN + \angle NFP = \angle NID + \angle PNF = 90^\circ$$, suy ra $$NZ$$ song song với $$AP$$. Tương tự ta có $$MY \parallel AP \parallel NZ$$ do đó có thể coi giao điểm của $$MY$$ và $$NZ$$ nằm trên $$AP$$. Áp dụng bổ đề trên thì $$(QMN)$$ đi qua điểm cố định là tiếp điểm đường tròn $$A$$-Mixtilinear của tam giác $$ABC$$ với $$(O)$$. $$\square$$

Bài toán sau tham khảo [14].

**Bài toán 25.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. $$P$$ là một điểm thuộc đoạn $$BC$$. Đường tròn $$(K)$$ tiếp xúc $$PA, PC$$ và tiếp xúc trong $$(O)$$ tại $$M$$. Đường tròn $$(L)$$ tiếp xúc $$PA, PB$$ và tiếp xúc trong $$(O)$$ tại $$N$$.

a) Chứng minh rằng $$MN$$ luôn đi qua một điểm cố định khi $$P$$ thay đổi.

b) Chứng minh rằng đường tròn ngoại tiếp tam giác $$PMN$$ luôn đi qua một điểm cố định khi $$P$$ thay đổi.

**Chứng minh.** a) Áp dụng định lí Sawayama và Thébault ta có $$KL$$ đi qua tâm nội tiếp $$I$$ của tam giác $$ABC$$. Theo tính chất của hai đường tròn cùng tiếp xúc với đường tròn thứ ba, dễ thấy $$KL, BC, MN$$ đồng quy tại $$S$$. Gọi $$OI$$ cắt $$MN$$ tại $$J$$. Áp dụng định lí Menelaus cho tam giác $$IOL$$ cát tuyến $$NJS$$ ta có

$$\frac{JI}{JO} = \frac{SI}{SL} \cdot \frac{NL}{NO} = \frac{R_{(I)}}{R_{(L)}} \cdot \frac{R_{(L)}}{R_{(O)}} = \frac{R_{(I)}}{R_{(O)}}$$

Vậy $$MN$$ luôn đi qua $$J$$ cố định với $$J$$ là đẳng giác của điểm Nagel và cũng là tâm vị tự ngoài của $$(O)$$ và $$(I)$$.

b) Gọi $$D$$ là hình chiếu của $$I$$ lên $$BC$$, từ kết quả cách chứng minh thứ nhất của Bài toán 24 ta có $$PDNM$$ nội tiếp, suy ra $$(PNM)$$ đi qua $$D$$ cố định. $$\square$$

Bài toán sau tham khảo [15, 16].

**Bài toán 26 (Bulgaria 2010).** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. $$P$$ là một điểm thuộc đoạn $$BC$$. Đường tròn $$(K)$$ tiếp xúc $$PA, PC$$ và tiếp xúc trong $$(O)$$. Đường tròn $$(L)$$ tiếp xúc $$PA, PB$$ và tiếp xúc trong $$(O)$$. Chứng minh rằng bán kính của $$(K)$$ và $$(L)$$ bằng nhau khi và chỉ khi $$P$$ là tiếp điểm của đường tròn bàng tiếp góc $$A$$ với $$BC$$.

**Chứng minh.** Gọi $$I$$ là tâm nội tiếp tam giác $$ABC$$, $$AP$$ giao $$(O)$$ tại $$D$$, $$S$$ là điểm chính giữa cung $$\overset{\frown}{BC}$$ không chứa $$A$$ của $$(O)$$. Hạ $$IQ \perp BC$$ tại $$Q$$. $$(K), (L)$$ tiếp xúc $$BC$$ tại $$R, T$$ và tiếp xúc $$(O)$$ tại $$M, N$$, dễ thấy $$S, T, N$$ thẳng hàng, $$S, R, M$$ thẳng hàng. Tiếp tuyến chung trong khác $$AP$$ của $$(K)$$ và $$(L)$$ cắt $$(O)$$ tại $$E, F$$ sao cho $$E, D$$ cùng phía với $$BC$$. Theo kết quả Bài toán 11 dễ thấy $$AE, AP$$ là hai đường đẳng giác. Ta có $$P$$ là tiếp điểm của đường tròn bàng tiếp góc $$A$$ với $$BC$$ khi và chỉ khi $$E$$ là tiếp điểm đường tròn $$A$$-Mixtilinear của tam giác $$ABC$$ với $$(O)$$ hay tương đương với $$TRDE$$ nội tiếp. Vì $$DE \parallel BC$$ nên điều này tương đương với $$T$$ đối xứng $$R$$ qua trung điểm $$BC$$. Chú ý đẳng thức $$ST \cdot SN = SR \cdot SM$$ nên giả thiết trên tương đương với $$\frac{ST}{SN} = \frac{SR}{SM}$$ hay $$\frac{OL}{ON} = \frac{OK}{OM}$$. Điều này xảy ra khi và chỉ khi $$(K)$$ và $$(L)$$ có cùng bán kính. $$\square$$

Bài toán sau tham khảo [17].

**Bài toán 27.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. Hai đường tròn luôn trực giao đi qua $$A$$ và $$I$$ cắt $$(O)$$ tại $$M, N$$ khác $$A$$. Chứng minh rằng đường thẳng $$MN$$ luôn đi qua điểm cố định khi hai đường tròn đó thay đổi.

**Bổ đề 15.** Cho tam giác $$ABC$$ với đường tròn ngoại tiếp $$(O)$$, tâm nội tiếp $$I$$. $$P$$ là một điểm thuộc đoạn $$BC$$. Đường tròn $$(K)$$ tiếp xúc $$PA, PC$$ và tiếp xúc trong $$(O)$$ tại $$M$$. Đường tròn $$(L)$$ tiếp xúc $$PA, PB$$ và tiếp xúc trong $$(O)$$ tại $$N$$. Khi đó $$(AIN)$$ trực giao với $$(AIM)$$.

**Chứng minh bổ đề.** Gọi $$(K), (L)$$ tiếp xúc $$BC$$ tại $$X, Y$$. Kẻ tiếp tuyến chung trong khác $$AP$$ của $$(K)$$ và $$(L)$$ cắt $$(O)$$ và $$BC$$ lần lượt tại $$A', Q$$ sao cho $$A, A'$$ cùng phía đối với $$BC$$. Kẻ $$PS \perp KL$$, theo cách chứng minh thứ nhất của Bài toán 24 ta có $$LK, NM$$ và $$BC$$ đồng quy tại $$T$$ thì $$TS \cdot TI = TN \cdot TM = TB \cdot TC$$ nên đường tròn ngoại tiếp tam giác $$BIC$$ đi qua $$S$$. Mặt khác gọi $$S'$$ là tâm nội tiếp tam giác $$A'BC$$ thì $$S'$$ thuộc $$(BIC)$$ và theo định lí Thébault, $$S'$$ cũng thuộc $$KL$$, suy ra $$S'$$ trùng $$S$$. Vì $$PS \perp KL$$ nên $$IQ \perp KL$$. Gọi $$J$$ là giao điểm hai tiếp tuyến của $$(O)$$ tại $$M, N$$. Dễ thấy $$J$$ thuộc trục đẳng phương của $$(K)$$ và $$(L)$$, kết hợp với dữ kiện $$IQ \parallel SP$$ và $$YP = QX$$ suy ra đường thẳng qua $$J$$ vuông góc $$KL$$ chia đôi các đoạn thẳng $$XY, QP$$ và $$IS$$. Mà $$TS \cdot TI = TB \cdot TC = TN \cdot TM$$ suy ra $$I, S, M, N$$ thuộc một đường tròn, nên $$J$$ là tâm $$(NSIM)$$. Từ đó $$\angle AMI + \angle ANI = \angle MIN - \angle MAN = 180^\circ - \frac{1}{2}\angle MJN - \angle JMN = 90^\circ$$, suy ra $$(ANI)$$ trực giao với $$(AMI)$$. $$\square$$

**Chứng minh.** Áp dụng bổ đề trên dễ thấy luôn tồn tại $$(K)$$ và $$(L)$$ cùng đồng thời tiếp xúc $$BC$$ và $$(O)$$ sao cho một tiếp tuyến chung trong của chúng đi qua $$A$$. Áp dụng kết quả Bài toán 25 ta có $$MN$$ luôn đi qua tâm vị tự ngoài của $$(I)$$ và $$(O)$$ cố định. $$\square$$

Bài toán sau tham khảo [18].

**Bài toán 28.** Cho lục giác lưỡng tiếp $$ABCDEF$$ với tâm nội tiếp $$I$$ và tâm ngoại tiếp $$O$$. Khi đó các đường chéo $$AD, BE, CF$$ đồng quy tại $$G$$. Gọi $$J, K, L, M, N, P$$ là tâm nội tiếp các tam giác $$GAB, GBC, GCD, GDE, GEF, GFA$$. Đường tròn tiếp xúc đoạn $$GA, GB$$ và tiếp xúc trong $$(O)$$ tại $$X$$. Tương tự có các điểm $$Y, Z, T, U, V$$. Chứng minh rằng bảy đường thẳng $$XM, YN, ZP, TJ, UK, VL$$ và $$OI$$ đồng quy.

Bài toán sau tham khảo [19].

**Bài toán 29.** Cho tam giác $$ABC$$ có tâm ngoại tiếp $$O$$ và tâm nội tiếp $$I$$. Đường tròn $$(K)$$ tiếp xúc $$AB, AC$$ tại $$E, F$$ và tiếp xúc ngoài đường tròn ngoại tiếp tam giác $$OBC$$. Chứng minh rằng $$EF$$ chia đôi $$AI$$.

**Chứng minh.** Dễ thấy $$(K)$$ được xác định duy nhất nên, giả sử $$EF$$ chia đôi $$AI$$. Ta sẽ chứng minh $$(K)$$ tiếp xúc $$(BOC)$$. Gọi $$D$$ là giao điểm thứ hai của $$(BOC)$$ với $$AB$$, $$S$$ là điểm chính giữa cung $$\overset{\frown}{AC}$$ không chứa $$B$$ của $$(O)$$. $$SB$$ cắt $$(BOC)$$ tại $$Q$$ thì $$\angle BQC = \angle BOC = 2\angle BSC$$ nên $$QS = QC = QD$$, suy ra $$S$$ là tâm bàng tiếp $$\angle B$$ của tam giác $$BDC$$. Dễ thấy $$EF$$ đi qua $$S$$. Do đó theo dạng đảo của bổ đề Sawayama mở rộng cho tâm bàng tiếp thì $$(K)$$ tiếp xúc $$(BOC)$$. $$\square$$

Bài toán sau tham khảo [20].

**Bài toán 30.** Cho đường tròn $$(O_1)$$ tiếp xúc ngoài $$(O_2)$$ tại $$T$$. $$PQ$$ là một dây cung của $$(O_1)$$. $$PT, QT$$ cắt $$(O_2)$$ tại $$R, S$$. Tiếp tuyến qua $$P$$ của $$(O_1)$$ cắt $$(O_2)$$ tại $$A, B$$ sao cho $$A$$ nằm giữa $$P, B$$. Tiếp tuyến qua $$Q$$ của $$(O_1)$$ cắt $$(O_2)$$ tại $$D, C$$ sao cho $$D$$ nằm giữa $$Q, C$$. $$SA$$ giao $$PQ$$ tại $$F$$, $$RD$$ giao $$PQ$$ tại $$E$$. Chứng minh rằng $$\angle EAF = \frac{1}{2}\angle BAC$$.

**Chứng minh.** Dễ thấy $$S$$ là điểm chính giữa cung $$\overset{\frown}{CD}$$ không chứa $$B$$ của $$(O_2)$$. Mà theo bổ đề Sawayama mở rộng cho tâm bàng tiếp thì $$PQ$$ đi qua tâm bàng tiếp $$\angle C$$ của tam giác $$CAD$$, suy ra $$F$$ là tâm bàng tiếp tam giác $$CAD$$. Tương tự ta có $$E$$ là tâm bàng tiếp $$\angle B$$ của tam giác $$BAD$$. Từ đó $$\angle EAF = \angle DAE - \angle DAF = 90^\circ - \frac{1}{2}\angle DAB - 90^\circ + \frac{1}{2}\angle DAC = \frac{1}{2}\angle BAC$$. $$\square$$

Bài toán sau tham khảo [24].

**Bài toán 31.** Cho tam giác $$ABC$$ với trực tâm $$H$$, và đường cao $$AD, BE$$. $$K$$ thuộc $$DE$$ sao cho $$DK = DH$$. Đường thẳng qua $$K$$ vuông góc $$DE$$ cắt $$AD$$ tại $$I$$. $$M$$ là trung điểm $$BC$$. Chứng minh rằng $$BM = MI + IK$$.

**Lời giải của Luis González.** Kẻ đường cao $$CF$$ của tam giác $$ABC$$, ta có $$H$$ là tâm nội tiếp tam giác $$DEF$$. Đường tròn tâm $$I$$ bán kính $$IK$$ tiếp xúc $$DF$$ tại $$L$$, dễ thấy $$LK \parallel BC$$. Gọi $$J$$ là giao điểm của $$KL$$ và $$FC$$, ta có $$\angle FJL = \angle FCB = \angle FEB = \angle HEK$$ suy ra $$JHEK$$ nội tiếp. Mặt khác gọi $$P$$ là giao điểm của $$FD$$ với đường tròn đường kính $$BC$$, chú ý rằng $$FEMD$$ nội tiếp và tam giác $$DHK$$ cân, ta có $$\angle FJE = \angle HKE = 90^\circ + \frac{1}{2}\angle HDK = 90^\circ + \frac{1}{4}\angle FME = 90^\circ + \frac{1}{2}\angle FPE$$, vì vậy $$J$$ là tâm nội tiếp tam giác $$PFE$$. Áp dụng dạng đảo của bổ đề Sawayama cho tam giác $$PFE$$, vì $$LK$$ đi qua $$J$$ nên $$(I)$$ tiếp xúc $$(M)$$ tại $$T$$. Do đó $$MB = MT = MI + IT = MI + IK$$. $$\square$$

Bài toán sau tham khảo [25].

**Bài toán 32.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. $$D$$ là điểm trên đoạn $$BC$$. Đường tròn $$(K)$$ tiếp xúc $$DA, DC$$ và tiếp xúc trong $$(O)$$. Đường tròn $$(L)$$ tiếp xúc $$DA, DB$$ và tiếp xúc trong $$(O)$$. Tiếp tuyến chung trong của $$(K)$$ và $$(L)$$ khác $$AD$$ cắt $$BC$$ tại $$S$$. Tiếp tuyến chung ngoài của $$(K)$$ và $$(L)$$ khác $$BC$$ cắt $$AD$$ tại $$T$$. Chứng minh rằng $$ST$$ đi qua tâm nội tiếp tam giác $$ABC$$.

**Gợi ý giải.** Gọi $$I$$ là tâm nội tiếp tam giác $$ABC$$, áp dụng định lí Thébault ta có $$L, K, I$$ thẳng hàng. Theo cách chứng minh Bổ đề 15 thì $$SI \perp KL$$, mà $$ST \perp KL$$ do đó $$S, I, T$$ thẳng hàng.

## Lời kết và cảm ơn

Bài viết này mang một tính chất là hệ thống lại, tập hợp và giới thiệu các bài toán liên quan tới định lý Sawayama và Thébault trong các kỳ thi Olympic nên các tài liệu tham khảo được chúng tôi ghi rất kỹ. Chúng tôi muốn nói lời cảm ơn tới bạn Nguyễn Tiến Dũng sinh viên K50 Đại học Ngoại thương đã giúp chúng tôi đọc lại bản thảo và đưa ra các nhận xét, góp ý giá trị.

## Tài liệu tham khảo

1. Nguyễn Thị Hường, Lương Ánh Nguyệt, Lương Thị Thanh Mai, Đào Thị Quỳnh Nga. *Định lý Sawayama và Thébault*, <http://analgeomatica.blogspot.com/2014/02/inh-ly-sawayama-va-thebault.html>
2. *Forum Geometricorum*, Sawayama and Thebault's theorem, Jean-Louis Ayme, <http://forumgeom.fau.edu/FG2003volume3/FG200325.pdf>
3. *Sawayama Thebault's Theorem*, <http://www.cut-the-knot.org/triangle/SawayamaTheBault.pdf>
4. *Xung quanh một bài toán hình học trong kỳ thi chọn đội tuyển Việt Nam năm 2014*, <http://analgeomatica.blogspot.com/2014/03/xung-quanh-mot-bai-toan-hinh-hoctrong.html>
5. *Parallel tangent*, <http://artofproblemsolving.com/community/c6h15945>
6. *Metric relation describing the position of the incenter*, <http://artofproblemsolving.com/community/c6h88823>
7. *circles and circles*, <http://artofproblemsolving.com/community/c6h118385>
8. *b+c=2a*, <http://artofproblemsolving.com/community/c6h210518>
9. *Hai bài hình học thi Olympic chuyên KHTN 2015*, <http://analgeomatica.blogspot.com/2015/05/hai-bai-hinh-hoc-thi-olympic-chuyen.html>
10. *Topic 3 circles with common tangency point*, <http://www.artofproblemsolving.com/community/q1h474157p4809875>
11. *Ordinary and Thebault incircles*, <http://www.artofproblemsolving.com/community/c6h244007p1341565>
12. *Five concurrent lines*, <http://www.artofproblemsolving.com/community/c6h485516p2720041>
13. *From mixtilinear incircles to the Thebault circles*, <http://www.artofproblemsolving.com/community/c6h213098p1176147>
14. *Maybe Thebault have ovelooked*, <http://www.artofproblemsolving.com/community/c6h570686p3635527>
15. *Prove that M = D - [Bulgaria NMO 2010]*, <http://www.artofproblemsolving.com/community/c6h349730>
16. *On a particular case of Thebault's theorem*, <http://www.artofproblemsolving.com/community/c6h201858>
17. *Exsimilar center*, <http://www.artofproblemsolving.com/community/c6h617532p3683327>
18. *Seven concurrent lines*, <http://www.artofproblemsolving.com/community/c6h623162p3729318>
19. *middle*, <http://www.artofproblemsolving.com/community/c6h517026p2914609>
20. *A little hard for me*, <http://www.artofproblemsolving.com/community/c6h221652>
21. *Concyclic points with triangle incenter*, <http://www.artofproblemsolving.com/community/c6h41667>
22. *incenter of triangle*, <http://www.artofproblemsolving.com/community/c6h407366>
23. *Fairly difficult*, <http://www.artofproblemsolving.com/community/c6h6086>
24. *Prove that*, <http://www.artofproblemsolving.com/community/c6h503957p2840426>
25. *Again with Thebault's circles*, <http://artofproblemsolving.com/community/q2h1086479p4806266>
26. *Cevian and mixtilinear incircle*, <http://www.artofproblemsolving.com/community/c6h209898p1156398>
27. *A new mixtilinear incircle adventure III*, <http://jl.ayme.pagesperso-orange.fr/vol4.html>
28. *Mỗi tuần một bài toán: Tuần 2 tháng 6 năm 2016*, <http://analgeomatica.blogspot.com/2016/06/moi-tuan-mot-bai-toan-tuan-2-thang-6.html>
