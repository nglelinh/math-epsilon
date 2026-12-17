---
layout: epsilon_article
issue_slug: "so-25"
slug: "16-tu-de-thi-sharygin-2018-den-bai-3a-vmo-2025"
section: "Hình học"
title: "Từ đề thi Sharygin 2018 đến bài 3a, VMO 2025"
author: "Lê Phúc Lữ, Trương Tuấn Nghĩa"
pages: "202–217"
year: 2025
lang: vi
permalink: /epsilon/so-25/tu-de-thi-sharygin-2018-den-bai-3a-vmo-2025/
---

*Lê Phúc Lữ (Trường ĐH Khoa học tự nhiên, ĐHQG-HCM)*  
*Trương Tuấn Nghĩa (ENS Paris, Pháp)*

> **Giới thiệu.** Trong kỳ thi VMO 2025 vừa qua, bài toán 3a đã khiến không ít thí sinh phải vất vả để tiếp cận, thậm chí là các bạn học hình bài bản. Nguyên nhân chính là do mô hình lạ với nhiều điểm xây dựng có vẻ không được tự nhiên. Qua tìm hiểu và khai thác các cách tiếp cận, chúng tôi đã tìm ra một mối liên hệ hết sức thú vị giữa bài toán này và một bài trong đề thi vòng Final của kỳ thi Sharygin nhiều năm trước. Mong rằng qua các phân tích bên dưới, bạn đọc sẽ có thêm góc nhìn mới mẻ, bất ngờ và rút ra được các kinh nghiệm bổ ích.
>
> *Ở đây, chúng tôi tập trung phân tích về bài 3a, còn bài 3b thực sự không có liên hệ nào với bài 3a này và nó lại là một câu chuyện khác.*

## 1. Các bài toán liên quan

Trước hết, ta phát biểu bài toán trong đề thi khối 9, vòng Final kỳ thi Sharygin 2018 của tác giả *A. Mudgal, Ấn Độ*:

> **Bài toán 1.** Cho dây cung $$BC$$ cố định của đường tròn $$\omega$$ và điểm $$A$$ thay đổi trên cung lớn $$BC$$. Gọi $$H$$ là trực tâm của tam giác $$ABC$$ và các điểm $$D, E$$ lần lượt thuộc $$AB, AC$$ (với $$O_A$$ là tâm đường tròn ngoại tiếp tam giác $$ADE$$, trong đề gốc ký hiệu nhầm là $$AXY$$). Chứng minh rằng các điểm $$O_A$$ tương ứng luôn di chuyển trên đường tròn cố định.

Bên dưới là 2 cách giải, cách đầu tiên là của tác giả, rất ấn tượng khi xây dựng được các điểm cố định trên $$BC$$:

**Lời giải (Cách 1).** Đặt $$\angle BAC = 90^\circ - \alpha$$ là cố định, gọi $$O$$ là tâm của $$\omega$$. Gọi $$P, Q$$ lần lượt là trung điểm của $$AD, AE$$. Trung trực $$AD, AE$$ lần lượt cắt $$BC$$ tại $$R, S$$. Ta thấy $$HQ$$ là đường trung bình của tam giác $$ADE$$ nên $$HQ \parallel AB$$.

![Minh họa Bài toán 1, Cách 1](/public/epsilon/so-25/figures/fig16-1.svg)

Từ đó có

$$
\angle CHQ = 90^\circ \quad \text{và} \quad \angle QCH = 90^\circ - \angle CQH = \alpha.
$$

Ta biết rằng $$H$$ di chuyển trên đường tròn cố định, đối xứng với $$\omega$$ qua $$BC$$, đặt là $$\Gamma$$. Mà $$\frac{CQ}{CH} = \frac{1}{\cos\alpha}$$ không đổi nên $$Q$$ sẽ thuộc đường tròn $$\Gamma_1$$ là ảnh của $$\Gamma$$ thông qua phép vị tự quay tâm $$C$$, góc $$\alpha$$ và tỷ số $$\frac{1}{\cos\alpha}$$.

Chú ý rằng $$\angle OCB = \alpha$$ nên tâm của $$\Gamma_1$$ sẽ thuộc $$BC$$, và là điểm cố định. Hơn nữa, ta có $$\angle CQS = 90^\circ$$ nên $$CS$$ chính là đường kính của $$\Gamma_1$$. Do đó, điểm $$S$$ là cố định. Chứng minh tương tự thì $$R$$ cố định. Cuối cùng, chú ý rằng $$O_A = PR \cap QS$$ và ta tính được $$\angle RO_A S = 90^\circ + \alpha$$ nên $$O_A$$ sẽ thuộc cung chứa góc cố định dựng trên $$RS$$. $$\blacksquare$$

Tiếp theo là cách của bạn *Nguyễn Minh Khang, cựu HS chuyên Tin PTNK, thí sinh thi trực tiếp tại Nga*.

**Lời giải (Cách 2).** Theo định lý con bướm, áp dụng cho đường tròn đường kính $$BC$$ thì ta dễ dàng có $$HM \perp DE$$. Vì thế nên $$O_A \in HM$$.

![Minh họa Bài toán 1, Cách 2](/public/epsilon/so-25/figures/fig16-2.svg)

Hơn nữa, lấy $$AA'$$ là đường kính của $$(O)$$ thì cũng có $$H, M, A'$$ thẳng hàng. Vì $$AH, AO$$ đẳng giác trong góc $$\angle BAC$$, mà $$AH$$ là trung tuyến của $$ADE$$ nên $$AA'$$ là đối trung của $$ADE$$. Mà $$A'$$ thuộc trung trực của $$DE$$ nên $$A'$$ chính là giao điểm hai tiếp tuyến của $$(O_A)$$ ở $$D, E$$. Do đó

$$
\angle O_A D A' = \angle O_A E A' = 90^\circ.
$$

Mặt khác, theo tính chất góc ở tâm thì $$\angle D O_A E = 180^\circ - \angle BAC$$ nên tam giác $$O_A D A'$$ luôn có "hình dạng" cố định khi $$A$$ thay đổi.

Vì $$DH \perp O_A A'$$ và $$M$$ là trung điểm của $$HA'$$ nên suy ra $$\frac{MO_A}{MA'} = k$$ cố định. Mà $$A'$$ di chuyển trên $$(O)$$ nên từ đó, ta thấy rằng $$O_A$$ sẽ thuộc đường tròn cố định, là ảnh của $$(O)$$ qua phép vị tự tâm $$M$$, tỷ số $$k$$. $$\blacksquare$$

Tiếp theo là một bài toán được đổi mô hình từ Bài toán 1 ở trên, có trong đề chọn đội tuyển QG của PTNK năm 2018. Bạn đọc có thể tự kiểm chứng được tính chất tương đương này.

> **Bài toán 2.** Cho tam giác $$ABC$$ nhọn nội tiếp đường tròn $$(O)$$ với $$B, C$$ cố định và $$A$$ di động trên $$(O)$$. $$D$$ là trung điểm $$BC$$. Trên $$AB$$ lấy các điểm $$M, P$$ và trên $$AC$$ lấy các điểm $$N, Q$$ sao cho $$DA = DP = DQ$$, đồng thời $$DM \perp AC, DN \perp AB$$.
>
> a) Chứng minh rằng các điểm $$M, N, P, Q$$ cùng thuộc một đường tròn $$(\mathcal{C})$$ và $$(\mathcal{C})$$ luôn đi qua một điểm cố định.
>
> b) Chứng minh rằng tâm của $$(\mathcal{C})$$ luôn thuộc một đường tròn cố định.

**Lời giải.** Dễ thấy tam giác $$AMQ$$ cân tại $$M$$ nên

$$
\angle DMQ = \angle DMA = 90^\circ - \angle A = \frac{180^\circ - 2\angle A}{2} = \frac{180^\circ - \angle PDQ}{2} = \angle DPQ,
$$

Do đó tứ giác $$MPDQ$$ nội tiếp. Chứng minh tương tự, ta có tứ giác $$QNDP$$ nội tiếp nên $$M, N, P, Q$$ cùng thuộc một đường tròn $$(\mathcal{C})$$, và $$(\mathcal{C})$$ luôn đi qua điểm $$D$$ cố định.

Gọi $$KB, KC$$ là hai tiếp tuyến của $$(O)$$. Ta có $$D, K, O$$ thẳng hàng, lại có:

$$
\angle BKO = 90^\circ - \angle BOK = 90^\circ - \angle BAC = \angle BMD
$$

![Minh họa Bài toán 2](/public/epsilon/so-25/figures/fig16-3.svg)

Từ đó tứ giác $$BDKM$$ nội tiếp. Để ý rằng $$KD \perp BC$$ nên $$KM \perp AB$$, hơn nữa $$DN \perp AB$$ nên $$KM \parallel DN$$. Tương tự thì $$KN \parallel DM$$. Do đó $$DMKN$$ là hình bình hành hay $$DK, MN$$ có $$J$$ là trung điểm chung.

Gọi $$I$$ là tâm của $$(\mathcal{C})$$ thì $$IJ \perp MN$$ và $$JL \parallel AD$$. Chú ý rằng $$D$$ là tâm $$(APQ)$$ và cũng là trực tâm tam giác $$AMN$$ nên $$PQ, MN$$ là hai đường đối song. Đồng thời nếu $$L$$ là trung điểm $$AD$$ thì $$JL$$ vuông góc với đường nối hai chân đường cao từ $$M, N$$ của tam giác $$AMN$$ nên $$JL \perp PQ$$. Lại có $$DP = DQ$$ và $$IP = IQ$$ nên $$ID \perp PQ$$, do đó $$JL \parallel DI$$.

Từ đây $$IDLJ$$ là hình bình hành và $$IL, DJ$$ có $$T$$ là trung điểm chung cố định. Xét phép vị tự tâm $$D$$ tỉ số $$\frac{1}{2}$$ hợp với phép đối xứng tâm $$T$$ thì $$A \mapsto I$$.

Do $$A$$ thuộc đường tròn $$(O)$$ cố định nên $$I$$ cũng thuộc đường tròn cố định là ảnh của $$(O)$$ qua hợp các phép biến hình trên. $$\blacksquare$$

Khai thác đường tròn cố định đã nêu ở trên, ta có tính chất thú vị như sau:

> **Bài toán 3.** Ký hiệu các điểm như Bài toán 1, chứng minh rằng đường tròn cố định cắt $$(O)$$ tại $$X, Y$$ mà $$X, O, Y$$ thẳng hàng.

Bài toán này có thể giải bằng cách khai thác tính chất của phép vị tự đã nêu ở cách 2 như sau:

![Minh họa Bài toán 3](/public/epsilon/so-25/figures/fig16-4.svg)

**Lời giải.** Gọi $$R$$ là bán kính của $$(O)$$ và $$(I)$$ là đường tròn cố định qua $$O_A$$. Ta thấy $$XY$$ chính là trục đẳng phương của $$(O), (I)$$. Do đó, cần chứng minh rằng

$$
\mathcal{P}_{O/(I)} = \mathcal{P}_{O/(O)} = -R^2 \quad \text{hay} \quad IO^2 - IO_A^2 = -R^2.
$$

Theo cách 2 ở bài 1, qua phép vị tự thì $$A' \to O_A$$ và $$O \to I$$. Do đó $$O_A I \parallel OA'$$. Đến đây, đặt $$\angle BAC = \beta$$ thì ta tính được

$$
\frac{IO_A}{OA'} = \frac{MO_A}{MA'} = 1 + \frac{2HO_A}{HA'} = 1 + 2\cot^2\beta
$$

nên $$IO_A = R(1 + 2\cot^2\beta)$$. Tương tự ta tính được $$OI^2 = 4R^2\cot^2\beta(1 + \cot^2\beta)$$ nên

$$
IO_A^2 - OI^2 = R^2(1 + 2\cot^2\beta)^2 - 4R^2\cot^2\beta(1 + \cot^2\beta) = R^2.
$$

Từ đó ta có điều phải chứng minh. $$\blacksquare$$

**Nhận xét.** Ngoài cách trên, ta còn một cách tiếp cận thú vị khác như: Kẻ $$BB', CC'$$ là đường kính của $$(O)$$. Tiếp tuyến tại $$B', C'$$ của $$(O)$$ cắt nhau ở $$J$$ và cắt $$BC$$ tại $$P, Q$$. Xét phép vị tự tâm $$J$$ biến $$B'C'$$ thành $$PQ$$. Gọi $$T$$ là ảnh của $$C$$ và $$JT$$ cắt $$(I)$$ tại $$K$$. Khi đó, $$QT$$ là đường kính của $$(I)$$. Khi đó thì $$J'C' \parallel JC$$ nên $$JC \perp OQ$$ nên $$QO$$ đi qua $$K$$, từ đó dễ dàng tính được

$$
\mathcal{P}_{O/(I)} = -OQ \cdot OK = -OC \cdot OC' = -R^2.
$$

Bây giờ ta thử mở rộng bài toán trên khi thay trực tâm, tương ứng với đường tròn đường kính $$BC$$, bởi một đường tròn cố định nào đó đi qua $$B, C$$. Cách mở rộng này cũng hay được áp dụng trong việc sáng tạo các bài toán mới. Nội dung cụ thể như sau:

> **Bài toán 4.** Trong mặt phẳng, cho hai đường tròn $$(O), (O')$$ cố định và cắt nhau tại các điểm $$B, C$$ sao cho $$O, O'$$ nằm cùng phía so với $$BC$$. Xét điểm $$A$$ di động trên $$(O)$$ sao cho tam giác $$ABC$$ nhọn, không cân và $$AB, AC$$ theo thứ tự cắt $$(O')$$ tại $$D, E$$. Gọi $$I$$ là giao điểm của $$BE, CD$$ và tia $$O'I$$ cắt $$(O)$$ tại $$K$$. Đường thẳng qua $$I$$, song song với $$AK$$ cắt $$AB, AC$$ lần lượt tại $$R, S$$. Gọi $$G$$ là giao điểm hai tiếp tuyến của đường tròn ngoại tiếp tam giác $$ARS$$.
>
> 1. Chứng minh rằng phân giác của $$\angle IAG$$ luôn đi qua điểm cố định khi $$A$$ di động trên $$(O)$$.
> 2. Chứng minh rằng tâm đường tròn ngoại tiếp của tam giác $$ARS$$ luôn di chuyển trên một đường tròn cố định khi $$A$$ di động trên $$(O)$$.

**Lời giải.** 1) Kẻ $$DE$$ cắt $$BC$$ tại $$T$$ thì áp dụng định lý Brocard cho tứ giác toàn phần $$BCDE.AT$$, ta có $$AK \perp IO'$$. Vì thế nên $$IO' \perp RS$$. Chú ý rằng

$$
A(TI, BC) = -1 \implies A(KI, RS) = -1,
$$

mà $$AK \parallel RS$$ nên $$I$$ là trung điểm của đoạn $$RS$$. Do đó, $$IO'$$ là trung trực của $$RS$$ và nếu gọi $$J$$ là tâm ngoại tiếp tam giác $$ARS$$ thì $$J, P \in IO'$$.

Vì $$AG$$ là đối trung trong tam giác $$ARS$$ nên $$AI, AG$$ đẳng giác trong góc $$RAS$$, cũng là $$\angle BAC$$. Vì thế nên phân giác của $$\angle IAG$$ cũng chính là phân giác $$\angle BAC$$ nên sẽ đi qua trung điểm cung $$BC$$ của $$(O)$$, là điểm cố định.

2) Gọi $$L$$ là điểm đối xứng với $$I$$ qua trung điểm $$M$$ của $$BC$$ thì $$BICL$$ là hình bình hành. Biến đổi góc, ta được

$$
\angle ABL = \angle ACL = \angle AEI = \angle ADI
$$

nên hai tứ giác $$I, L$$ là hai điểm tương ứng trong cặp tam giác đồng dạng $$ADE, ABC$$. Từ đó có $$AI, AL$$ đẳng giác và $$A, G, L$$ thẳng hàng.

Gọi $$P$$ là giao điểm hai tiếp tuyến của $$(O')$$ tại $$B, C$$ thì $$P$$ cố định. Vì $$BC$$ là đối cực của $$P$$ và nó đi qua $$T$$ nên đối cực của $$T$$, chính là $$AI$$ sẽ đi qua $$P$$. Giả sử $$AL$$ cắt $$OO'$$ tại $$Q$$ và các phân giác trong, ngoài của góc $$IAG$$ cắt $$(O)$$ lần lượt tại $$U, V$$ thì sẽ có $$U, V, P, Q$$ thẳng hàng và $$(PQ, UV) = -1$$. Chú ý rằng $$P, U, V$$ cố định nên $$Q$$ cũng cố định.

![Minh họa Bài toán 4](/public/epsilon/so-25/figures/fig16-5.svg)

Tiếp theo, xét tam giác $$IMO'$$ có các điểm $$G, Q, L$$ thẳng hàng nên theo định lý Menelaus thì

$$
\frac{GO'}{GI} \cdot \frac{QM}{QO'} \cdot \frac{LI}{LM} = 1.
$$

Do đó, dễ thấy rằng $$\frac{GO'}{GI}$$ cố định. Xét tam giác $$JSG$$ vuông tại $$S$$ có

$$
\angle SJG = \frac{1}{2}\angle SJR = \angle BAC
$$

cố định nên tỷ số $$\frac{IJ}{JG}$$ không đổi. Từ đó kéo theo tỷ số $$\frac{O'J}{O'I} = k$$ không đổi. Hơn nữa,

$$
\angle BIC = \angle BDC + \angle ACE = \angle BDC + \angle BEC - \angle BAC
$$

là không đổi. Vì thế, $$I$$ di chuyển trên đường tròn $$(\omega)$$ cố định và $$J$$ sẽ di chuyển trên $$(\omega')$$ là ảnh của $$(\omega)$$ qua phép vị tự tâm $$O'$$, tỷ số $$k$$. $$\blacksquare$$

Tiếp theo là cách giải khác cho bài toán trên, có mở rộng ra một tính chất đặc biệt của mô hình, đã có phát biểu trong Bài toán 3. Lời giải này của bạn *Đặng Đình Trung, SV trường ĐH KHTN TPHCM*:

> **Bài toán 5.** Trong mặt phẳng, cho hai đường tròn $$(O), (O')$$ cố định và cắt nhau tại các điểm $$B, C$$ sao cho $$O, O'$$ nằm cùng phía so với $$BC$$ ($$O'$$ nằm gần hơn so với $$O$$). Xét điểm $$A$$ di động trên $$(O)$$ sao cho tam giác $$ABC$$ nhọn, không cân và $$AB, AC$$ theo thứ tự cắt $$(O')$$ tại $$D, E$$. Gọi $$I$$ là giao điểm của $$BE, CD$$ và tia $$O'I$$ cắt $$(O)$$ tại $$K$$. Đường thẳng qua $$I$$, song song với $$AK$$ cắt $$AB, AC$$ lần lượt tại $$R, S$$. Chứng minh rằng tâm đường tròn ngoại tiếp của tam giác $$ARS$$ luôn di chuyển trên một đường tròn $$(\omega)$$ cố định khi $$A$$ di động trên $$(O)$$, đồng thời $$O$$ thuộc trục đẳng phương của $$(O)$$ và $$(\omega)$$.

**Lời giải.** Cho $$JA$$ cắt $$OO'$$ ở $$L$$, kẻ $$AH \perp BC$$ và đặt $$Ax$$ là tia song song với $$IO'$$. Vì $$IO' \perp RS$$ nên $$Ax \perp RS$$, khi đó $$Ax, AJ$$ là đẳng giác trong $$\angle BAC$$. Ta có $$AH, AO$$ đẳng giác trong $$\angle BAC$$ nên

$$
\angle JAO = \angle xAH = \angle OO'I
$$

(do $$OO' \parallel AH$$ và $$Ax \parallel IO'$$), kéo theo $$\angle LAO = \angle OO'A'$$. Từ đó ta có $$L, A, A', O'$$ cùng thuộc một đường tròn nên

$$
\overline{OL} \cdot \overline{OO'} = \overline{OA} \cdot \overline{OA'} = -R^2
$$

với $$R$$ là bán kính của $$(O)$$, là cố định. Vì thế điểm $$L$$ cố định khi $$A$$ thay đổi.

![Minh họa Bài toán 5](/public/epsilon/so-25/figures/fig16-6.svg)

Tiếp theo, ta xét phép nghịch đảo $$\Omega$$ tâm $$L$$, phương tích $$\overline{LO} \cdot \overline{LO'}$$. Giả sử $$\Omega : J \to J'$$. Kẻ đường thẳng qua $$O$$, vuông góc với $$OO'$$ và cắt $$(O)$$ tại $$X, Y$$ thì

$$
OX^2 = OY^2 = OL \cdot OO'
$$

nên tam giác $$LXO', LYO'$$ lần lượt vuông ở $$X, Y$$. Do đó

$$
LX^2 = LY^2 = \overline{LO} \cdot \overline{LO'}
$$

nên $$\Omega : X \to X, Y \to Y$$. Vì $$\Omega : O \to O'$$ nên tứ giác $$OO'J'J$$ nội tiếp, kéo theo $$\angle OJ'A = \angle OO'J = \angle JAO$$ nên $$OA = OJ'$$, do đó $$J' \in (O)$$. Từ đó, ta thấy rằng $$J \in (\omega)$$ là ảnh của $$(O)$$ qua $$\Omega$$.

Do các điểm $$L, O, O'$$ cố định nên $$(\omega)$$ cố định, hơn nữa $$X, Y$$ bất biến qua $$\Omega$$ nên $$X, Y \in (\omega)$$. Vậy nên $$XY$$ chính là trục đẳng phương của $$(O), (\omega)$$ và ta cũng có $$X, O, Y$$ thẳng hàng. $$\blacksquare$$

**Nhận xét.** Qua bài toán trên, ta còn thấy rằng $$B, C$$ không nhất thiết là giao điểm của $$(O), (O')$$ mà có thể là một dây cung thay đổi nào đó nhưng luôn vuông góc với $$OO'$$.

Ta có một bài toán được xây dựng theo cách tổng quát như trên, có trong đề thi chọn đội tuyển TPHCM 2019. Bạn đọc có thể tham khảo:

> **Bài toán 6.** Cho hai đường tròn $$(O), (O')$$ cố định, cắt nhau ở hai điểm $$B, C$$ sao cho $$O, O'$$ nằm cùng một phía đối với đường thẳng $$BC$$ (điểm $$O'$$ gần $$BC$$ hơn). Điểm $$A$$ thay đổi trên $$(O)$$ sao cho tam giác $$ABC$$ nhọn và giả sử các đoạn thẳng $$AB, AC$$ cắt $$(O')$$ lần lượt tại $$D, E$$. $$BE$$ cắt $$CD$$ ở $$I$$ và $$AI$$ cắt $$BC$$ ở $$K$$. Gọi $$M, N$$ lần lượt là giao điểm của $$IB$$ với $$KD$$, của $$IC$$ với $$KE$$.
>
> 1. Tia $$O'I$$ cắt đường tròn $$(O)$$ ở $$R$$. Chứng minh rằng $$AR, MN$$ cắt nhau tại một điểm $$T$$ nằm trên đường thẳng $$BC$$.
> 2. Chứng minh rằng khi $$A$$ thay đổi trên $$(O)$$ thì đường phân giác trong và đường cao đỉnh $$I$$ của tam giác $$IMN$$ luôn lần lượt đi qua các điểm cố định.

**Lời giải.** 1) Giả sử $$EF$$ cắt $$BC$$ ở $$T'$$ thì theo định lý Brocard cho tứ giác toàn phần $$BCEF.AT$$ với đường tròn $$(O')$$ ngoại tiếp $$BCEF$$, ta có $$O'I \perp AT$$ tại điểm Miquel $$R'$$. Mặt khác, $$R' \in (ABC)$$ nên $$R' \equiv R$$. Do đó $$AR, EF, BC$$ đồng quy ở $$T'$$ và $$(T'D, BC) = -1$$. Mặt khác, theo định lý Desargues cho hai tam giác $$BMF$$ và $$CNE$$ thì có $$BF \cap CE = A, BM \cap CN = I, EM \cap NE = D$$ và $$A, I, D$$ là thẳng hàng nên $$EF, BC, MN$$ đồng quy. Vì thế giao điểm của $$AR, MN$$ nằm trên đường thẳng $$BC$$.

2) Để ý rằng $$\angle BAC, \angle BEC, \angle BFC$$ cùng chắn cung $$BC$$ của hai đường tròn $$(O), (O')$$ nên số đo của chúng không đổi. Suy ra

$$
\angle BIC = 360^\circ - (\angle BAC + \angle AEI + \angle AFI)
$$

cũng không đổi.

![Minh họa Bài toán 6](/public/epsilon/so-25/figures/fig16-7.svg)

Do đó, $$I$$ di chuyển trên đường tròn tâm $$J$$ cố định. Suy ra phân giác trong góc $$I$$ của tam giác $$IMN$$ sẽ đi qua trung điểm cung $$BC$$ không chứa $$I$$ của đường tròn $$(J)$$, là điểm cố định.

Tiếp theo, do $$BCEF$$ nội tiếp nên $$EF$$ đối song trong tam giác $$IBC$$, kéo theo $$IJ$$ là đường nối tâm trong tam giác này sẽ là đường cao trong tam giác kia, hay $$IJ \perp EF$$. Giả sử đường thẳng qua $$I$$, vuông góc với $$IT$$ cắt $$OO'$$ ở $$L$$ và $$Ix$$ là tia vuông góc với $$BC$$.

Xét chùm điều hòa $$T(AI, FD)$$ với $$IO' \perp TA$$ (theo câu 1), ta có

$$
IJ \perp TF, \quad IL \perp IT, \quad Ix \perp TD
$$

nên theo tính chất chùm trực giao thì ta cũng có $$(Ix, IJ, IL, IO') = -1$$. Mặt khác, $$Ix \parallel OO'$$ nên theo tính chất chùm điều hòa thì $$J$$ là trung điểm $$O'L$$, hay nói cách khác $$L$$ cố định. Cuối cùng, giả sử đường cao đỉnh $$I$$ trong tam giác $$IMN$$ cắt $$OO'$$ ở $$K$$. Từ chùm điều hòa $$T(EM, IB) = -1$$, trực giao qua đỉnh $$I$$, ta có $$(IJ, IK, IL, Ix) = -1$$ nên tương tự trên, ta cũng có $$L$$ là trung điểm $$JK$$, dẫn đến $$K$$ cố định. Vì thế đường cao đỉnh $$I$$ trong tam giác $$IMN$$ luôn đi qua điểm $$K$$ cố định. $$\blacksquare$$

## 2. Về bài toán 3a, VMO 2025 và mối liên hệ

Trong phần này, ta sẽ phân tích mối liên hệ giữa các bài toán đã nêu và bài 3a trong đề VMO 2025. Nội dung bài toán như sau (tất nhiên không dễ để nghĩ đến mối liên hệ này):

> **Bài toán 7.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ có trực tâm $$H$$. Đường thẳng $$AH$$ cắt lại $$(O)$$ tại $$D$$ khác $$A$$. Gọi $$E, F$$ lần lượt là trung điểm của $$AB, AC$$. Đường thẳng qua $$H$$, vuông góc với $$HF$$ cắt đường thẳng $$BC$$ tại $$K$$. Đường thẳng $$DK$$ cắt lại $$(O)$$ tại $$Y$$ khác $$D$$. Chứng minh rằng giao điểm của $$BY$$ và trung trực của đoạn $$BK$$ thì nằm trên đường tròn ngoại tiếp tam giác $$OFY$$.

Trong bài toán 5, nếu ta đặc biệt hóa ngược lại, cho $$O'$$ trùng với trung điểm $$BC$$ thì các tính chất của mô hình trong phép nghịch đảo vẫn đúng, và ta cũng khai thác được thêm vài tính chất mới. Ta sẽ dựa vào ý này để giải bài toán 3a như sau:

**Lời giải (Cách 1).** Cho $$HK$$ cắt $$AB$$ tại $$L$$ thì cũng theo mô hình định lý con bướm, ta có $$H$$ là trung điểm của $$KL$$. Gọi $$O_B$$ là tâm của đường tròn ngoại tiếp tam giác $$BKL$$ thì ta có ngay $$O_B \in HF$$ và cũng có $$O_B$$ thuộc trung trực của $$BK$$.

![Minh họa Bài toán 7, Cách 1](/public/epsilon/so-25/figures/fig16-8.svg)

Dựng $$G$$ sao cho $$FO \cdot FG = R^2$$ thì theo mô hình ở Bài toán 5, ta có $$G, B, O_A$$ thẳng hàng. Ta định nghĩa lại điểm $$Y$$ là giao điểm khác $$B$$ của $$BG$$ và $$(O)$$ thì có ngay $$O, F, Y, O_B$$ cùng thuộc một đường tròn (cũng theo tính chất của phép nghịch đảo ở Bài toán 5), vì thế nên $$O_B \in (OFY)$$.

Do đó, để kết thúc bài toán, ta chỉ cần chứng minh $$Y, K, D$$ thẳng hàng là được. Ta có

$$
\angle OFH = \angle OYB = 90^\circ - \frac{1}{2}\angle BOY = 90^\circ - \angle BDY
$$

nên do tính đối xứng của $$H, D$$ qua $$AC$$ thì

$$
\angle BDY = 90^\circ - \angle OFH = \angle AFH = \angle BHK = \angle BDK.
$$

Vì thế nên $$Y, K, D$$ thẳng hàng và bài toán được giải quyết. $$\blacksquare$$

Bài toán này cũng có nhiều cách giải khác, từ rất kỹ thuật, dùng số phức chẳng hạn, cho đến những cách rất nhẹ nhàng dùng tam giác đồng dạng. Bên dưới là một cách tiếp cận khác:

**Lời giải (Cách 2).** Gọi $$CH$$ cắt $$(O)$$ tại $$D'$$ và $$HK$$ cắt $$AB$$ tại $$L$$. Khi đó, theo định lý Pascal, ta được $$Y$$ nằm trên $$D'L$$. Gọi $$O'$$ là tâm ngoại tiếp tam giác $$BLK$$. Ta sẽ chứng minh $$O'$$ nằm trên $$BY$$ và $$(OFY)$$.

![Minh họa Bài toán 7, Cách 2](/public/epsilon/so-25/figures/fig16-9.svg)

Trước hết, theo định lý con bướm thì $$H$$ là trung điểm $$KL$$ và theo phép vị tự quay, ta có

$$
\triangle VLK^{\cup \{O'\} \cup \{H\}} \sim \triangle VAC^{\cup \{O\} \cup \{F\}} \quad (*)
$$

dẫn tới $$(VO', VO) \equiv (LK, AC) \equiv (FO', FO) \pmod{\pi}$$ nên $$V, O', O, F$$ đồng viên. Tiếp theo ta chỉ ra $$VAYC$$ là tứ giác điều hòa. Thật vậy, gọi $$BY$$ cắt $$(BKL)$$ tại $$Z$$, ta có

$$
\triangle ZLK^{\cup \{H\}} \sim \triangle YAC^{\cup \{F\}}.
$$

Gọi $$V'$$ là đối xứng của $$V$$ qua $$BA$$ và $$R$$ là trực tâm tam giác $$BKL$$, khi đó $$V'H$$ là đường thẳng Steiner đối với tam giác $$ABC$$ và $$V'R$$ là đường thẳng Steiner tam giác $$BKL$$ ứng với $$V$$, và do đó $$V'H$$ và $$V'R$$ đều đi qua đối xứng của $$V$$ qua $$BC$$, dẫn tới $$V', H, R$$ thẳng hàng. Hơn nữa vì $$LZKR$$ là hình bình hành, $$ZR$$ đi qua $$H$$, hay $$ZH$$ đi qua $$V'$$. Do đó, ta có đẳng thức góc

$$
\angle VCY = \angle VD'L = \angle V'HL = \angle LHZ = \angle YFA
$$

dẫn tới $$\angle VYC = \angle AYF$$ hay tứ giác $$VAYC$$ điều hòa. Do đó, theo kết quả quen thuộc, $$Y$$ nằm trên $$(VOF)$$. Như vậy các điểm $$V, O', O, F, Y$$ đồng viên. Cuối cùng, ta có

$$
\angle VYO' = \angle VOO' = \angle VYB
$$

vì $$OO'$$ là trung trực $$BV$$. Và do đó, $$B, O', Y$$ thẳng hàng. $$\blacksquare$$

Ta đưa ra một số bài toán dựa trên mô hình này, cũng như các mở rộng. Các bạn có thể thử giải những bài toán này một cách độc lập với bài 3a VMO 2025 xem như để luyện tập.

**Nhận xét.** Nếu gọi $$BH$$ cắt $$(O)$$ tại $$B'$$ khác $$B$$, thì $$KL, YB'$$ và $$BC$$ đồng quy, theo định lý Pascal. Do đó, đối xứng của $$Y$$ qua $$AC$$ nằm trên $$KL$$ và nằm trên $$VF$$ do tứ giác $$VAYC$$ điều hòa. Như vậy, ta có thể đưa ra một bài toán ngắn gọn hơn như sau:

> **Bài toán 8.** Cho tam giác $$ABC$$ nội tiếp $$(O)$$ có trực tâm $$H$$ và $$M$$ là trung điểm của $$BC$$. Đường thẳng qua $$H$$ vuông góc với $$HM$$ cắt $$CA, AB$$ tại $$E, F$$. Gọi $$(AEF)$$ cắt $$(O)$$ tại $$P$$ khác $$A$$ và $$MP$$ cắt $$EF$$ tại $$K$$. Chứng minh rằng $$H, K, B, C$$ đồng viên.

![Minh họa Bài toán 8](/public/epsilon/so-25/figures/fig16-10.svg)

Như một ứng dụng của lời giải bài toán 3a VMO và bài toán trên, ta có thể tiếp tục giải bài toán sau.

> **Bài toán 9.** Cho tam giác $$ABC$$ nội tiếp $$(O)$$ có trực tâm $$H$$. Gọi $$M$$ là trung điểm $$BC$$. Đường thẳng qua $$H$$ vuông góc với $$HM$$ cắt $$CA, AB$$ tại $$E, F$$. Gọi đường tròn đường kính $$AH$$ cắt $$(O)$$ tại $$N$$ và $$L$$ là hình chiếu của $$N$$ trên $$BC$$. Chứng minh rằng $$AL, BE, CF$$ đồng quy.

**Lời giải.** Gọi $$(AEF)$$ cắt $$(O)$$ tại $$P$$ khác $$A$$ và $$EF$$ cắt $$BC$$ tại $$S$$. Gọi $$MP$$ cắt $$EF$$ tại $$K$$. Theo Bài toán 8, ta có $$KHCB$$ nội tiếp, và theo kết quả quen thuộc, $$M, H, N$$ thẳng hàng. Do đó,

$$
\overline{MK} \cdot \overline{MP} = MB^2 = \overline{MN} \cdot \overline{MH}
$$

nên $$NPKH$$ là tứ giác nội tiếp. Như vậy, $$NP, HK, BC$$ đồng quy tại $$J$$ là tâm đẳng phương của $$(O), (HBC)$$ và $$(HNPK)$$.

![Minh họa Bài toán 9](/public/epsilon/so-25/figures/fig16-11.svg)

Bây giờ, gọi $$O'$$ là tâm $$(AEF)$$ và $$AO'$$ cắt $$(O)$$ tại $$Y$$. Mặt khác, gọi $$AA'$$ là đường kính của $$(O)$$ và $$AH$$ cắt $$(O)$$ tại $$Z$$, bởi $$AO'$$, đường thẳng qua $$A$$ vuông góc $$EF$$ và $$(AH, AO)$$ là hai cặp đường đẳng giác $$\angle BAC$$ nên

$$
\angle YAZ = \angle O'AH = \angle (AO, HM) = \angle A'AN
$$

nên $$AN = YZ$$ dẫn tới $$NYZA$$ là hình thang. Do đó, $$NY \parallel AZ$$ hay $$NY$$ đi qua $$K$$. Kết hợp với việc $$PBYC$$ là tứ giác điều hòa (theo tính chất ở Bài toán 7), ta được

$$
(LJ, BC) = N(LJ, BC) = (YP, BC) = -1
$$

nên $$AL, BE, CF$$ đồng quy. $$\blacksquare$$

Tiếp theo, như một thao tác quen thuộc, ta tổng quát tình huống trực tâm $$H$$ thành đường tròn bất kỳ đi qua $$B, C$$. Nhưng ở đây ta cố gắng đưa ra một liên kết hết sức đặc biệt giữa mô hình đường tròn đường kính $$BC$$ và đường tròn bất kỳ. Chúng ta hãy xem xét bài toán sau, là một mở rộng trực tiếp của Bài toán 7.

> **Bài toán 10.** Cho tam giác $$ABC$$ không cân nội tiếp $$(O)$$. Đường tròn $$(M)$$ bất kỳ đi qua $$B, C$$ cắt $$CA, AB$$ tại $$S, T$$. Gọi $$BS$$ cắt $$CT$$ tại $$J$$. Đường thẳng qua $$J$$ vuông góc với $$MJ$$ cắt $$CA, AB$$ tại $$E, F$$. Gọi $$O'$$ là tâm $$(AEF)$$, và $$AO'$$ cắt $$(O)$$ tại $$Y$$ khác $$A$$. Chứng minh rằng $$O', Y, M, O$$ là đồng viên.

**Lời giải.** Ở đây, ta sẽ không cố gắng giải bài toán triệt để này mà nhường lại việc đó cho bạn đọc. Chúng tôi chỉ muốn đưa ra một góc nhìn đáng ngạc nhiên, bằng cách đưa bài toán này về tình huống ban đầu. Cần phải nhấn mạnh rằng rất hiếm khi ta có thể làm được điều này. Ta giả sử rằng $$M$$ nằm trong $$(O)$$, và qua đó, có thể dựng dây cung $$B'C'$$ đi qua $$M$$ và vuông góc $$OM$$. Tương tự như bài toán gốc, gọi $$H$$ là trực tâm tam giác $$AB'C'$$ và đường thẳng qua $$H$$ vuông góc với $$MH$$ cắt $$C'A, AB'$$ tại $$E'$$ và $$F'$$ tương ứng. Lúc này, $$E', F'$$ nằm trên $$(AEF)$$ như hình vẽ.

![Minh họa Bài toán 10](/public/epsilon/so-25/figures/fig16-12.svg)

Để ý nếu ta chứng minh được điều này, bài toán có thể đưa về bài toán gốc. Như vậy, ta chỉ chứng minh $$(AEF)$$ đi qua $$E', F'$$. Gọi $$O_1$$ là tâm của $$(AE'F')$$ và $$Z$$ là hình chiếu của $$A$$ trên $$E'F'$$. Khi đó, $$AO_1$$ và $$AZ$$ đẳng giác $$\angle E'AF'$$. Lưu ý $$B'C' \parallel BC$$ nên $$AO_1$$ và $$AZ$$ cũng đẳng giác $$\angle EAF$$. Hơn nữa, $$AZ \perp E'F'$$ nên $$AZ \parallel O'M$$ hay $$AZ \perp EF$$. Do đó, $$AZ, AO'$$ đẳng giác $$\angle BAC$$ hay $$A, O, O_1$$ thẳng hàng. Mặt khác, $$O'$$ và $$O_1$$ cùng nằm trên $$JM$$, dẫn tới $$O'$$ trùng $$O_1$$ vì cùng là giao điểm của 2 đường thẳng. Do đó, tâm $$(AEF)$$ và $$(AE'F')$$ trùng nhau, và chúng cùng đi qua $$A$$ nên hai đường tròn trùng nhau. $$\blacksquare$$

Cuối cùng, như các mở rộng của Bài toán 8 và Bài toán 9, ta có bài toán sau.

> **Bài toán 11.** Cho tam giác $$ABC$$ không cân nội tiếp $$(O)$$. Đường tròn $$(M)$$ bất kỳ đi qua $$B, C$$ cắt $$CA, AB$$ tại $$S, T$$. Gọi $$BS$$ cắt $$CT$$ tại $$J$$. Đường thẳng qua $$J$$ vuông góc với $$MJ$$ cắt $$CA, AB$$ tại $$E, F$$.
>
> 1. Gọi $$MP$$ cắt $$EF$$ tại $$K$$. Chứng minh rằng $$B, J, K, C$$ đồng viên.
> 2. Đường tròn ngoại tiếp tam giác $$AST$$ cắt $$(O)$$ tại $$N$$ khác $$A$$. Gọi $$NK$$ cắt $$BC$$ tại $$L$$. Chứng minh rằng $$AL, BE, CF$$ đồng quy.

![Minh họa Bài toán 11](/public/epsilon/so-25/figures/fig16-13.svg)

Bài toán này xin dành cho bạn đọc.
