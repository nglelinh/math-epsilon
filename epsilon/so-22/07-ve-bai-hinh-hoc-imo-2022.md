---
layout: epsilon_article
issue_slug: "so-22"
slug: "07-ve-bai-hinh-hoc-imo-2022"
section: "Hình học"
title: "Về bài hình học IMO 2022"
author: "Nguyễn Ngọc Giang, Lê Viết Ân, Nguyễn Duy Phước"
pages: "68–81"
year: 2022
lang: vi
permalink: /epsilon/so-22/ve-bai-hinh-hoc-imo-2022/
---

*Nguyễn Ngọc Giang – Lê Viết Ân – Nguyễn Duy Phước*

**Giới thiệu.** Trong kỳ thi học sinh giỏi toán quốc tế năm 2022 vào ngày thi thứ hai có duy nhất một bài toán hình là bài số 4. Trong bài viết này, chúng ta cùng xem xét và tìm hiểu về bài toán này.

## 1. Bài thi và lời giải

**Bài toán 1 (Bài 4, IMO 2022).** *Cho ngũ giác lồi $$ABCDE$$ với $$BC = DE$$. Giả sử rằng có một điểm $$T$$ nằm trong $$ABCDE$$ sao cho $$TB = TD$$, $$TC = TE$$ và $$\angle ABT = \angle TEA$$. Đường thẳng $$AB$$ cắt các đường thẳng $$CD$$ và $$CT$$ lần lượt tại các điểm $$P$$ và $$Q$$, trong đó các điểm $$P, B, A, Q$$ nằm theo thứ tự trên đường thẳng. Đường thẳng $$AE$$ cắt các đường thẳng $$CD$$ và $$DT$$ lần lượt tại các điểm $$R$$ và $$S$$, trong đó các điểm $$R, E, A, S$$ nằm theo thứ tự trên đường thẳng. Chứng minh rằng các điểm $$P, S, Q, R$$ nằm trên một đường tròn.*

*Chứng minh.* Từ $$TB = TD$$, $$TC = TE$$ và $$BC = DE$$ (hay $$BD = CE$$ tương ứng theo đối xứng trong cấu hình) thì ta thấy ngay $$\triangle TBC = \triangle TDE$$ (c-c-c). Suy ra $$\angle BTC = \angle DTE$$. Do đó $$\angle QTB = \angle STE$$, kết hợp $$\angle TBA = \angle TEA$$ có ngay $$\triangle QTB \backsim \triangle STE$$ (g-g). Suy ra $$\dfrac{TQ}{TS} = \dfrac{TB}{TE} = \dfrac{TD}{TC}$$. Suy ra $$\triangle TQS \backsim \triangle TDC$$ (c-g-c). Do đó $$\angle TQS = \angle TDC$$.

![Hình minh họa Bài toán 1 (IMO 2022, Bài 4)](/public/epsilon/so-22/figures/fig07-1.svg)

Chú ý $$\angle TQB = \angle TSE$$ (vì $$\triangle QTB \backsim \triangle STE$$) nên

$$\angle PQS = \angle TQS - \angle TQB = \angle TDC - \angle TSE = \angle SDP - \angle DSR = \angle DSR \text{ (tính chất góc ngoài tam giác)} = \angle PRS.$$

Do đó tứ giác $$PSQR$$ nội tiếp.

*Nhận xét.* Ta có thể giải bài toán theo hướng dùng bổ đề Reim như sau:

![Hình minh họa lời giải dùng bổ đề Reim cho Bài toán 1](/public/epsilon/so-22/figures/fig07-2.svg)

Gọi $$G = TC \cap AE$$ và $$H = TD \cap AB$$. Khi đó dễ dàng có được $$\triangle HBT \backsim \triangle GET$$ (g-g) để suy ra $$\angle BHT = \angle EGT$$ và $$\dfrac{TH}{TB} = \dfrac{TG}{TE}$$. Từ đó suy ra $$\angle QHS = \angle BHT = \angle EGT = \angle QGS$$ và $$\dfrac{TH}{TD} = \dfrac{TH}{TB} = \dfrac{TG}{TE} = \dfrac{TG}{TC}$$. Dẫn đến các điểm $$S, Q, G, H$$ cùng nằm trên một đường tròn và $$GH \parallel CD$$. Áp dụng bổ đề Reim cho đường tròn $$\odot(SQGH)$$ với hai cát tuyến $$\overline{Q, H, P}$$, $$\overline{S, G, R}$$ với chú ý $$GH \parallel PQ$$ (tức $$GH \parallel PR$$) thì được $$P, S, Q, R$$ cùng nằm trên một đường tròn.

## 2. Mở rộng bài toán 1

*Nhận xét.* Bài toán 1 là bài toán dễ. Tuy nhiên, nếu chỉ để giải xong bài toán này thì chúng ta chưa cảm nhận được cái hay của bài toán. Do đó, việc mở rộng cho bài toán một cũng là cách để chúng ta nắm được bản chất bài toán và là một cách để ta rèn luyện tư duy quan sát. Bằng việc quan sát lại lời giải thứ nhất bài toán này lần nữa thì chúng ta thấy rằng mấu chốt của lời giải thứ nhất là thu được $$\angle BTC = \angle DTE$$ để từ đó có được quan hệ đồng dạng của hai tam giác $$QBC$$ và $$SED$$ (hay $$\triangle QTB \backsim \triangle STE$$) và nhận được tỉ số $$\dfrac{TS}{TQ} = \dfrac{TB}{TE}$$. Từ đó dẫn đến quan hệ đồng dạng hai tam giác $$TQS$$ và $$TDC$$. Nhưng mấu chốt nhận được điều này lại chính là tỉ số $$\dfrac{TS}{TQ} = \dfrac{TD}{TC}$$. Điều này dẫn đến là ta phải đảm bảo có được $$\dfrac{TB}{TE} = \dfrac{TD}{TC}$$. Như bài toán 1, đề cho $$TB = TD, TC = TE$$ là nhận được hai tỉ số này bằng nhau. Do đó ta tổng quát lên là $$TB \cdot TC = TD \cdot TE$$. Lại đến đây chú ý $$\angle BTC = \angle DTE$$ tương đương với $$\angle BTD = \angle CTE$$. Suy ra $$S_{TBD} = S_{TCE}$$. Do đó giả thiết $$TB = TD, TC = TE$$ có thể thay bằng giả thiết $$S_{TBD} = S_{TCE}$$ và giả thiết $$BC = DE$$ có thể thay bằng giả thiết $$\angle BTC = \angle DTE$$. Ta đi đến mở rộng đầu tiên cho bài toán này:

**Bài toán 2 (Mở rộng bài 4, IMO, 2022).** *Cho ngũ giác lồi $$ABCDE$$ với $$BC = DE$$. Giả sử rằng có một điểm $$T$$ nằm trong $$ABCDE$$ sao cho $$\angle BTC = \angle DTE$$, $$\angle ABT = \angle TEA$$ và diện tích hai tam giác $$TBD$$ và $$TCE$$ bằng nhau. Đường thẳng $$AB$$ cắt các đường thẳng $$CD$$ và $$CT$$ lần lượt tại các điểm $$P$$ và $$Q$$, trong đó các điểm $$P, B, A, Q$$ nằm theo thứ tự trên đường thẳng. Đường thẳng $$AE$$ cắt các đường thẳng $$CD$$ và $$DT$$ lần lượt tại các điểm $$R$$ và $$S$$, trong đó các điểm $$R, E, A, S$$ nằm theo thứ tự trên đường thẳng. Chứng minh rằng các điểm $$P, S, Q, R$$ nằm trên một đường tròn.*

*Chứng minh.* Việc giải bài toán 2 chỉ là việc thực hiện hoàn toàn tương tự bài toán 1 với chú ý từ $$\angle BTC = \angle DTE$$, suy ra $$\angle BTD = \angle CTE$$ nên:

$$TB \cdot TD = \dfrac{2S_{TBD}}{\sin\angle BTD} = \dfrac{2S_{CTE}}{\sin\angle CTE} = TC \cdot TE \text{ và ta thu được } \dfrac{TB}{TE} = \dfrac{TD}{TC}.$$

*Nhận xét.* Bài toán 2 chỉ là một mở rộng đơn giản mà bất cứ bạn đọc có kỹ năng hình học tốt là có thể nghĩ đến. Với kinh nghiệm dạy và học hình nhiều năm, chúng ta còn có thể táo bạo mở rộng hơn bằng cách "tách 1 điểm" thành "nhiều điểm". Cụ thể ở đây, bằng cách kiểm chứng và vẫn đảm bảo được một số yếu tố then chốt của giả thiết, chúng ta có thể tách điểm $$T$$ thành nhiều điểm hơn như sau:

**Bài toán 3 (Mở rộng bài 4, IMO, 2022).** *Cho ngũ giác lồi $$ABCDE$$. Giả sử có $$T$$ nằm bên trong $$ABCDE$$ sao cho diện tích các tam giác $$TBC$$ và $$TDE$$ bằng nhau. Lấy các điểm $$U$$ và $$V$$ lần lượt nằm trên các đoạn $$TC$$ và $$TD$$ thỏa mãn $$\angle ABU = \angle VEA$$ và $$\angle BUC = \angle DVE$$. Đường thẳng $$AB$$ cắt các đường thẳng $$CD$$ và $$CT$$ lần lượt tại các điểm $$P$$ và $$Q$$, trong đó $$P, B, A, Q$$ nằm theo thứ tự trên đường thẳng. Đường thẳng $$AE$$ cắt các đường thẳng $$CD$$ và $$DT$$ lần lượt tại các điểm $$R$$ và $$S$$, trong đó các điểm $$R, E, A, S$$ nằm theo thứ tự trên các đường thẳng. Chứng minh rằng các điểm $$P, Q, R, S$$ nằm trên một đường tròn khi và chỉ các điểm $$C, D, U, V$$ nằm trên một đường tròn.*

*Chứng minh.* Ta xây dựng một số tính chất sau đây:

(i) Dễ thấy $$\angle BUQ = \angle EVS$$ nên $$\triangle QBU \backsim \triangle SEV$$ (g-g) nên $$\dfrac{QU}{BU} = \dfrac{SV}{EV}$$.

(ii) Vì $$S_{TBC} = S_{TED}$$ nên $$\dfrac{1}{2} \cdot BU \cdot TC \cdot \sin\angle BUC = \dfrac{1}{2} \cdot EV \cdot TD \cdot \sin\angle DVE$$.

Suy ra $$BU \cdot TC = EV \cdot TD$$.

Kết hợp với (i), suy ra $$QU \cdot TC = \dfrac{QU}{BU} \cdot BU \cdot TC = \dfrac{SV}{EV} \cdot EV \cdot TD = SV \cdot TD$$.

Do đó: $$\dfrac{TC}{TD} = \dfrac{SV}{QU}$$.

(iii) Chú ý rằng $$\angle CQP = \angle DSR := \alpha$$ thì $$\angle PQS = \angle CQS - \angle CQP = \angle CQS - \alpha$$ và $$\angle PRS = \angle DRS = \angle CDS - \angle DSR = \angle CDS - \alpha$$.

Từ các tính chất trên ta suy ra:

![Hình minh họa Bài toán 3](/public/epsilon/so-22/figures/fig07-3.svg)

($$\Rightarrow$$) Nếu $$P, Q, R, S$$ nằm trên một đường tròn. Khi đó: $$\angle PQS = \angle PRS$$. Từ (iii) suy ra $$\angle CQS = \angle CDS$$, suy ra tứ giác $$CDQS$$ nội tiếp. Từ đó $$TQ \cdot TC = TS \cdot TD$$, dẫn đến $$\dfrac{TC}{TD} = \dfrac{TS}{TQ}$$. Kéo theo $$\dfrac{TS}{TQ} = \dfrac{SV}{QU}$$. Do đó theo định lí Thales đảo, có $$UV \parallel QS$$. Suy ra $$\angle TUV = \angle CQS = \angle CDS = \angle CDV$$ nên bốn điểm $$C, D, U, V$$ nằm trên một đường tròn.

($$\Leftarrow$$) Nếu $$C, D, U, V$$ cùng nằm trên một đường tròn. Khi đó $$TC \cdot TU = TD \cdot TV$$ hay $$\dfrac{TC}{TD} = \dfrac{TV}{TU}$$, kết hợp với (ii), suy ra $$\dfrac{SV}{QU} = \dfrac{TV}{TU}$$. Theo định lí Thales đảo có $$UV \parallel QS$$. Dẫn đến $$\angle CQS = \angle TUV = \angle CDV = \angle CDS$$. Do đó từ (iii), có ngay $$\angle PQS = \angle PRS$$, tức là $$P, Q, R, S$$ cùng nằm trên một đường tròn.

Kết thúc chứng minh!

*Nhận xét.* Ở bài toán 3, chúng ta tách điểm $$T$$ thành ba điểm $$T, U, V$$ và đảm bảo $$C, D, U, V$$ cùng nằm trên một đường tròn (hiển nhiên qua ba điểm không thẳng hàng xác định cho ta duy nhất đường tròn ngoại tiếp tam giác xác định bởi ba điểm đó). Đây là một sự mở rộng khá lạ với các bạn chưa quen việc tổng quát hóa bài toán từ tam giác sang tứ giác nội tiếp.

Tuy nhiên, liệu rằng chỉ có thể tách điểm để mở rộng bài toán từ tam giác sang tứ giác nội tiếp thôi sao! Câu trả lời là vẫn còn hướng mở rộng tách điểm theo hướng khác. Nhớ lại rằng chúng ta đã biết rằng trong tam giác và hình thang đều có đường trung bình. Thì ta cũng có thể xem là việc mở rộng khái niệm đường trung bình tam giác sang đường trung bình hình thang hay nói cách khác đường trung bình tam giác là một trường hợp đặc biệt của tam giác trong đó có một đáy bằng $$0$$ đơn vị. Do đó đối với bài toán 1, chúng ta thử mạnh dạn mở rộng tách điểm $$T$$ thành hai điểm $$U, V$$ sao cho $$UV \parallel CD$$ xem sao. Để việc mở rộng này có thể thực hiện được, chúng ta quan sát lại một chút xíu như sau ở bài toán 1:

(i) Rõ ràng hai tam giác $$TBC$$ và $$TDE$$ đồng dạng cùng hướng, kéo theo hai tam giác $$TBD$$ và $$TCE$$ đồng dạng cùng hướng.

(ii) Ta lại cần tỉ số $$\dfrac{TB}{TE} = \dfrac{TD}{TC}$$.

Làm thế nào để từ (i) để suy ra hai (ii). Liệu tổng quát lên thì cần gì để thu được điều này! Chú ý là hai tam giác $$TBD$$ và $$TCE$$ đều cân tại $$T$$. Do đó ta có ngay hai tam giác $$TBD$$ và $$TEC$$ đồng dạng ngược hướng, điều này thu được ngay (ii). Ta đi đến mở rộng tiếp theo:

**Bài toán 4 (Mở rộng bài 4, IMO, 2022).** *Cho ngũ giác lồi $$ABCDE$$. Giả sử có các điểm $$U$$ và $$V$$ nằm bên trong $$ABCDE$$ sao cho các tam giác $$UBD$$ và $$VEC$$ đồng dạng ngược hướng và $$\angle ABU = \angle AEV$$. Đường thẳng $$AB$$ cắt các đường thẳng $$CD$$ và $$CV$$ lần lượt tại các điểm $$P$$ và $$Q$$, trong đó $$P, B, A, Q$$ nằm theo thứ tự trên đường thẳng. Đường thẳng $$AE$$ cắt các đường thẳng $$CD$$ và $$DU$$ lần lượt tại các điểm $$R$$ và $$S$$, trong đó các điểm $$R, E, A, S$$ nằm theo thứ tự trên các đường thẳng. Chứng minh rằng các điểm $$P, Q, R, S$$ nằm trên một đường tròn khi và chỉ các điểm $$C, D, U, V$$ nằm trên một đường tròn (hoặc $$UV \parallel CD$$).*

*Chứng minh.* Gọi $$M = DU \cap AB$$ và $$N = CV \cap AE$$. Từ hai tam giác $$UBD$$ và $$VEC$$ đồng dạng ngược hướng và hai góc $$\angle UBA$$ và $$\angle VAE$$ bằng nhau ngược hướng, ta nhận được hai tam giác $$MBD$$ và $$NEC$$ đồng dạng ngược hướng. Hệ quả là $$\dfrac{\overline{UM}}{\overline{UD}} = \dfrac{\overline{VN}}{\overline{VC}}$$. Mà $$UV \parallel CD$$ nên theo định lí Thales, có ngay $$MN \parallel UV \parallel CD$$.

![Hình minh họa Bài toán 4](/public/epsilon/so-22/figures/fig07-4.svg)

Lại từ hai tam giác $$MBD$$ và $$NEC$$ đồng dạng, có ngay $$\angle BMD = \angle CNE$$. Do đó tứ giác $$SQNM$$ nội tiếp. Và do đó $$\angle SQP = \angle SQM = \angle SNM = \angle SRP$$ nên tứ giác $$PSQR$$ nội tiếp.

*Nhận xét.* Bài toán 1 tuy dễ nhưng có nhiều hướng mở rộng thú vị, và vẫn còn nhiều hướng mở rộng nữa, tuy nhiên phần việc này chúng tôi xin dành lại cho bạn đọc.

## 3. Khai thác thêm tính chất

Ngoài những mở rộng ở trên, xung quanh bài 4, IMO 2022 còn có một số tính chất thú vị khác. Chúng ta nhận thấy cấu trúc này được xây dựng từ những giả thiết về góc, vì vậy một hướng tự nhiên đó là chúng ta sẽ khai thác các yếu tố liên quan đến góc, cụ thể đó là đường tròn.

**Bài toán 5.** *Cho ngũ giác lồi $$ABCDE$$. Giả sử rằng có một điểm $$T$$ nằm trong $$ABCDE$$ sao cho $$\angle BTC = \angle DTE$$ và $$\angle ABT = \angle TEA$$. Đường thẳng $$AB$$ cắt đường thẳng $$CT$$ tại $$Y$$ (trong đó $$A$$ nằm giữa $$Y$$ và $$B$$), đường thẳng $$AE$$ cắt đường thẳng $$DT$$ tại $$X$$ (trong đó $$A$$ nằm giữa $$X$$ và $$E$$). Chứng minh rằng trục đẳng phương của hai đường tròn ngoại tiếp các tam giác $$AEY$$ và $$ABX$$ đi qua điểm $$T$$.*

*Chứng minh.* Gọi $$M$$ là giao điểm thứ hai của đường tròn $$\odot(ABX)$$ và đường thẳng $$TX$$, $$N$$ là giao điểm thứ hai của đường tròn $$\odot(AEY)$$ và đường thẳng $$TY$$. Ta có

$$\begin{aligned}
\angle TNE &= 180^\circ - \angle ENY = 180^\circ - \angle EAY = 180^\circ - \angle BAX \\
&= 180^\circ - \angle BMX = \angle BMT.
\end{aligned}$$

Và $$\angle ETN = \angle NTD - \angle DTE = \angle MTC - \angle BTC = \angle MTB$$. Suy ra hai tam giác $$BMT$$ và $$ENT$$ đồng dạng với nhau.

![Hình minh họa Bài toán 5](/public/epsilon/so-22/figures/fig07-5.svg)

Ngoài ra, dễ thấy $$\angle YTB = \angle XTE$$ và $$\angle YBT = \angle XET$$. Do đó hai tam giác $$BYT$$ và $$EXT$$ đồng dạng với nhau.

Vì vậy, $$\dfrac{TM}{TN} = \dfrac{TB}{TE} = \dfrac{TY}{TX}$$ hay $$TM \cdot TX = TN \cdot TY$$. Suy ra tứ giác $$MNYX$$ nội tiếp. Từ đó ta thu được điều phải chứng minh.

*Nhận xét.* Đây là một bài toán khá dễ. Chúng ta hoàn toàn bỏ đi được giả thiết các cạnh bằng nhau ở bài toán gốc.

Sau đây là một kết quả với hình thức tương tự nhưng khó hơn so với bài toán 5.

**Bài toán 6.** *Cho ngũ giác lồi $$ABCDE$$ sao cho $$BC = DE$$. Giả sử có điểm $$T$$ nằm trong $$ABCDE$$ sao cho $$TE = TC$$, $$TB = TD$$ và $$\angle ABT = \angle TEA$$. Đường thẳng $$AB$$ cắt đường thẳng $$TC$$ tại $$X$$ (trong đó $$A$$ nằm giữa $$X$$ và $$B$$), đường thẳng $$AE$$ cắt đường thẳng $$TD$$ tại $$Y$$ (trong đó $$A$$ nằm giữa $$Y$$ và $$E$$). Đường thẳng $$AB$$ cắt đường thẳng $$CY$$ tại $$Q$$, đường thẳng $$AE$$ cắt đường thẳng $$DX$$ tại $$P$$. Chứng minh rằng trục đẳng phương của hai đường tròn ngoại tiếp các tam giác $$PEX$$ và $$QBY$$ đi qua điểm $$T$$.*

*Chứng minh.* Giả sử đường thẳng $$TC$$ lần lượt cắt $$AE$$, $$\odot(PEX)$$ tại $$K$$ và $$M$$ ($$M \neq X$$); đường thẳng $$TD$$ lần lượt cắt $$AB$$, $$\odot(QBY)$$ tại $$L$$ và $$N$$ ($$N \neq Y$$). Dễ thấy $$\angle XTB = \angle YTE$$ và $$\angle XBT = \angle YET$$. Nên hai tam giác $$XBT$$ và $$YET$$ đồng dạng với nhau. Suy ra $$\angle TXB = \angle TYE$$ và $$\dfrac{TX}{TY} = \dfrac{TB}{TE} = \dfrac{TD}{TE}$$. Điều này chứng tỏ hai tứ giác $$DCYX$$, $$KLYX$$ nội tiếp. Nên dễ dàng chứng minh được $$KL \parallel CD$$.

![Hình minh họa Bài toán 6](/public/epsilon/so-22/figures/fig07-6.svg)

Ta có $$\angle XKP = 180^\circ - \angle XKY = 180^\circ - \angle KLY = \angle YLQ$$, $$\angle KXP = \angle CXD = \angle CYD = \angle QYL$$. Nên hai tam giác $$XKP$$ và $$YLQ$$ đồng dạng. Ngoài ra, $$\angle KET = \angle LBT$$, $$\angle EKT = \angle XKY = \angle XLY = \angle TLB$$. Nên hai tam giác $$TKE$$ và $$TLB$$ cũng đồng dạng.

Mặt khác, dễ thấy $$KM = \dfrac{KP \cdot KE}{KX}$$, $$LN = \dfrac{LB \cdot LQ}{LY}$$. Suy ra

$$\dfrac{KM}{NL} = \dfrac{KP}{LQ} \cdot \dfrac{KE}{LB} \cdot \dfrac{LY}{KX} = \dfrac{KX}{LY} \cdot \dfrac{TK}{TL} \cdot \dfrac{LY}{KX} = \dfrac{TK}{TL}.$$

Nên áp dụng định lý Thales đảo, ta có $$MN \parallel KL \parallel CD$$. Mà tứ giác $$DCYX$$ nội tiếp. Vì vậy tứ giác $$MNYX$$ cũng nội tiếp hay $$TM \cdot TX = TN \cdot TY$$. Từ đây ta thu được điều phải chứng minh.

*Nhận xét.* Ý tưởng chứng minh hoàn toàn tương tự như bài toán 5. Cái khó ở đây là chúng ta cần phải thông qua nhiều kết quả trung gian để đi đến đẳng thức chính. Trong lời giải này, chúng ta đã sử dụng lại một số kết quả đặc trưng cho bài toán gốc, mà chủ yếu đó là các cặp tam giác đồng dạng.

Tiếp theo, nếu thay đổi cách nhìn vào bài toán, cụ thể là thay đổi việc thiết lập các đường tròn ngoại tiếp cho các tam giác thì sẽ thu được bài toán sau.

**Bài toán 7.** *Cho ngũ giác lồi $$ABCDE$$ sao cho $$BC = DE$$. Giả sử có điểm $$T$$ nằm trong $$ABCDE$$ sao cho $$TE = TC$$, $$TB = TD$$ và $$\angle ABT = \angle TEA$$. Đường thẳng $$AB$$ cắt đường thẳng $$TC$$ tại $$X$$ (trong đó $$A$$ nằm giữa $$X$$ và $$B$$), đường thẳng $$AE$$ cắt đường thẳng $$TD$$ tại $$Y$$ (trong đó $$A$$ nằm giữa $$Y$$ và $$E$$). Đường thẳng $$CE$$ cắt $$\odot(CBX)$$ tại điểm thứ hai là $$M$$. Đường thẳng $$BD$$ cắt $$\odot(DEY)$$ tại điểm thứ hai là $$N$$. Đường thẳng $$MN$$ lần lượt cắt các đường thẳng $$AB, AE$$ tại $$K, L$$. Chứng minh rằng bốn điểm $$B, E, K, L$$ cùng nằm trên một đường tròn.*

*Chứng minh.* Dễ thấy $$\angle BTX = \angle ETY$$ và $$\angle XBT = \angle YET$$. Nên $$\angle BXT = \angle EYT$$. Suy ra $$\angle ENB = \angle END = \angle EYD = \angle CXB = \angle CMB = \angle EMB$$. Do đó tứ giác $$BEMN$$ nội tiếp.

![Hình minh họa Bài toán 7](/public/epsilon/so-22/figures/fig07-7.svg)

Ta có $$TB = TD$$, $$TC = TE$$ và $$\angle DTB = \angle DTC + \angle BTC = \angle DTC + \angle DTE = \angle ETC$$. Nên hai tam giác cân $$TDB$$ và $$TEC$$ đồng dạng. Do đó $$\angle TBD = \angle TEC$$. Suy ra $$\angle ABD = \angle AEC$$. Vì vậy $$\angle KBN = \angle LEM$$. Đến đây, ta có biến đổi góc

$$\angle ALK = 180^\circ - \angle LEM - \angle LME = \angle EBN - \angle KBN = \angle KBE.$$

Vậy tứ giác $$BELK$$ nội tiếp.

Cuối cùng, chúng ta sẽ sử dụng phương pháp đặc biệt hóa để khai thác cấu hình này. Nhìn chung, cấu hình này khá tổng quát, nên chúng ta có thể đặc biệt hóa được. Đầu tiên, ta cần quan sát bài toán gốc và cần chú ý đến các giả thiết mang tính tổng quát. Chẳng hạn, ta thấy trong bài toán 1 có giả thiết hai góc đối bằng nhau ($$\angle ABT = \angle TEA$$). Điều này làm ta liên tưởng đến hình bình hành, từ đó thu được bài toán sau.

**Bài toán 8.** *Cho tứ giác lồi $$ABCD$$. Giả sử rằng có điểm $$T$$ nằm trong $$ABCD$$ sao cho $$\angle BTC = \angle ATD$$. Đường thẳng qua $$A$$ và song song với $$TB$$ cắt đường thẳng $$TD$$ tại $$X$$ (trong đó $$T$$ nằm giữa $$X$$ và $$D$$), đường thẳng qua $$B$$ và song song với $$TA$$ cắt đường thẳng $$TC$$ tại $$Y$$ (trong đó $$T$$ nằm giữa $$Y$$ và $$C$$). Đường thẳng nối trung điểm của hai đoạn thẳng $$BX$$ và $$AY$$ lần lượt cắt các đường thẳng $$AX, BY$$ tại $$K, L$$. Chứng minh rằng bốn điểm $$A, B, K, L$$ cùng nằm trên một đường tròn.*

*Chứng minh (Cách 1 — Đỗ Đại Phong, học sinh 11T1, trường THPT Chuyên Quốc Học - Huế).* Gọi $$M, N$$ lần lượt là trung điểm của $$BX, AY$$; $$G, H$$ lần lượt là điểm đối xứng của $$T$$ qua $$M, N$$. Khi đó $$BGXT$$ và $$AHYT$$ là các hình bình hành. Lại có $$AX \parallel TB$$ và $$BY \parallel TA$$ nên $$G \in AX$$ và $$H \in BY$$.

![Hình minh họa Bài toán 8 (Cách 1)](/public/epsilon/so-22/figures/fig07-8.svg)

Vì $$AX \parallel TB$$ và $$BY \parallel TA$$ nên $$\angle TAX = \angle TBY$$. Mặt khác, dễ dàng chứng minh được $$\angle ATX = \angle BTY$$. Do đó $$\triangle AXT \backsim \triangle BYT$$. Suy ra $$\angle AXT = \angle BYT$$. Vì vậy

$$\angle AGB = \angle AXT = \angle BYT = \angle BHA.$$

Nên tứ giác $$AGHB$$ nội tiếp. Mặt khác, do $$MN \parallel GH$$ nên $$KL \parallel GH$$. Từ đó, áp dụng bổ đề Reim, ta thu được bốn điểm $$A, B, K, L$$ cùng nằm trên một đường tròn.

*Chứng minh (Cách 2).* Gọi $$I$$ là giao điểm của $$AX$$ và $$BY$$; $$P, Q, S$$ lần lượt là trung điểm của $$AY, BX, AB$$; $$J$$ là giao điểm thứ hai của hai đường tròn $$\odot(AYI)$$ và $$\odot(BXI)$$.

![Hình minh họa Bài toán 8 (Cách 2)](/public/epsilon/so-22/figures/fig07-9.svg)

Dễ thấy $$ATBI$$ là hình bình hành nên $$S$$ là trung điểm của $$AB$$ và $$\angle TAI = \angle IBT$$. Từ đó, áp dụng bài toán 5, ta có ba điểm $$T, I, J$$ thẳng hàng. Hay bốn điểm $$I, J, S, T$$ thẳng hàng.

Ta nhận thấy hai tam giác $$JAY$$ và $$JXB$$ đồng dạng cùng hướng. Nên hai tam giác $$JYP$$ và $$JBQ$$ đồng dạng cùng hướng. Vì thế hai tam giác $$JPQ$$ và $$JYB$$ cũng đồng dạng cùng hướng. Suy ra $$\angle LQJ = \angle LBJ$$. Nên bốn điểm $$J, B, Q, L$$ cùng nằm trên một đường tròn. Từ đó, ta được $$J$$ là điểm Miquel của tứ giác toàn phần tạo bởi bốn đường thẳng $$(AX, BY, BX, PQ)$$. Nên $$J \in \odot(IKL)$$.

Chú ý $$IX \parallel TB$$ nên $$SQ \parallel IX$$. Do đó, ta dễ dàng chứng minh được bốn điểm $$J, S, Q, B$$ cùng nằm trên một đường tròn. Khi đó, năm điểm $$J, S, L, Q, B$$ cùng nằm trên một đường tròn.

Suy ra, $$\angle IKL = \angle IJL = \angle SJL = \angle SBL = \angle ABL$$. Vậy bốn điểm $$A, B, K, L$$ cùng nằm trên một đường tròn.

*Nhận xét.* Lời giải ở cách 1 là một lời giải đẹp. Các yếu tố như song song và trung điểm đã gợi cho việc dựng các điểm phụ ở cách 1. Trong khi đó, lời giải ở cách 2 xuất phát từ một kết quả liên quan tới mô hình vị tự quay và điểm Miquel.

## 4. Lời kết

Chúng ta vừa có một số khám phá xoay quanh bài toán IMO 2022. Các bài toán IMO luôn là các bài toán được nhiều người quan tâm và nghiên cứu. Bằng các thao tác tư duy như khái quát hóa, khai thác các tính chất, đặc điểm của bài toán, chúng ta đã thu được nhiều kết quả hay và bổ ích. Ngoài ra, chúng tôi còn sử dụng thao tác tư duy tìm nhiều cách giải. Đây là cách thức quen thuộc và quan trọng trong sáng tạo các bài toán IMO nói riêng và toán học nói chung. Hi vọng với các tìm tòi mà chúng tôi đã đưa ra ở trên đã mang đến cho các bạn nhiều điều bổ ích. Bài viết này cần trao đổi gì thêm? Mong được sự chia sẻ của các bạn.

## 5. Bài tập tự luyện

**Bài toán 9.** *Cho ngũ giác lồi $$ABCDE$$ sao cho $$BC = DE$$. Giả sử rằng có điểm $$T$$ nằm trong $$ABCDE$$ sao cho $$TE = TC$$, $$TB = TD$$ và $$\angle ABT = \angle TEA$$. Đường thẳng $$AB$$ cắt đường thẳng $$TC$$ tại $$X$$ (trong đó $$A$$ nằm giữa $$X$$ và $$B$$), đường thẳng $$AE$$ cắt đường thẳng $$TD$$ tại $$Y$$ (trong đó $$A$$ nằm giữa $$Y$$ và $$E$$). Đường thẳng $$BD$$ lần lượt cắt $$\odot(CBX)$$, $$\odot(DEY)$$ tại các điểm thứ hai là $$P, Q$$. Đường thẳng $$CE$$ lần lượt cắt $$\odot(CBX)$$, $$\odot(DEY)$$ tại các điểm thứ hai là $$R, S$$.*

a) *Chứng minh rằng tứ giác $$XYSP$$ là hình bình hành.*

b) *Chứng minh rằng trung điểm của các đoạn thẳng $$XY, PS, QR$$ thẳng hàng.*

**Bài toán 10.** *Cho tam giác $$ABC$$ nhọn, không cân. Gọi $$X, Y$$ lần lượt là các điểm đối xứng của $$B, C$$ theo thứ tự qua $$CA, AB$$. Đường thẳng qua $$X$$ và song song với $$AY$$ cắt $$AC$$ tại $$M$$, đường thẳng qua $$Y$$ và song song với $$AX$$ cắt $$AB$$ tại $$N$$. Chứng minh rằng trung điểm của đoạn thẳng nối hai trực tâm của tam giác $$AMX$$ và $$ANY$$ là tâm đường tròn Euler của tam giác $$ABC$$.*
