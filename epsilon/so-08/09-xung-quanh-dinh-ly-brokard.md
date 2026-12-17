---
layout: epsilon_article
issue_slug: "so-08"
slug: "09-xung-quanh-dinh-ly-brokard"
section: "Hình học"
title: "Xung quanh định lý Brokard"
author: "Nguyễn Trần Hữu Thịnh"
pages: "61–74"
year: 2016
lang: vi
permalink: /epsilon/so-08/xung-quanh-dinh-ly-brokard/
---

*Nguyễn Trần Hữu Thịnh (Trường THPT Chuyên Lý Tự Trọng, Cần Thơ)*

Bài viết này trình bày các vấn đề xoay quanh **định lý Brokard** quen thuộc bằng các công cụ hình học phẳng thuần túy.

## 1. Mở đầu

Định lý Brokard [1] xét tam giác có các đỉnh là giao điểm của các cặp đường thẳng tạo bởi một tứ giác nội tiếp, và nhận tâm ngoại tiếp của tứ giác ấy làm trực tâm. Đây là một trong những viên ngọc quý của hình học phẳng với nhiều ứng dụng trong các kỳ thi học sinh giỏi. Dưới đây là một cách chứng minh dựa trên ý tưởng của thầy Đỗ Thanh Sơn về giao điểm của các tiếp tuyến với đường tròn.

![Định lý Brokard cho tứ giác nội tiếp ABCD](/public/epsilon/so-08/figures/fig09-1.svg)

**Định lý Brokard.** *Cho tứ giác lồi $$ABCD$$ không là hình thang nội tiếp đường tròn tâm $$O$$. Gọi $$E, F, G$$ lần lượt là giao điểm của $$AB$$ và $$CD$$, $$AD$$ và $$BC$$, $$AC$$ và $$BD$$. Khi đó $$O$$ là trực tâm của tam giác $$EFG$$.*

Để chứng minh định lý này, ta quy ước ký hiệu $$d_K$$ là tiếp tuyến tại $$K$$ của đường tròn $$(O)$$ đi qua $$K$$.

**Bổ đề 1.** *Gọi $$H, I, J, K, L, M$$ theo thứ tự là giao điểm của các cặp tiếp tuyến $$(d_A, d_B)$$, $$(d_A, d_C)$$, $$(d_A, d_D)$$, $$(d_B, d_C)$$, $$(d_B, d_D)$$, $$(d_C, d_D)$$. Khi đó các bộ điểm $$(I, E, L, F)$$, $$(F, M, G, H)$$, $$(E, K, G, J)$$ thẳng hàng.*

**Chứng minh.** Do vai trò của $$E$$ và $$F$$ trên đường thẳng $$IL$$ là bình đẳng nên ta có thể giả sử $$E$$ nằm trên đoạn thẳng $$IL$$ (hoặc xét tỉ số độ dài đại số). Gọi $$E_1$$ là giao điểm của $$AB$$ và $$IL$$. Áp dụng định lý Menelaus cho tam giác $$IHL$$ với cát tuyến $$ABE_1$$ (hoặc xét các tam giác đồng dạng từ tính chất tiếp tuyến):

$$\frac{\overline{E_1 I}}{\overline{E_1 L}} \cdot \frac{\overline{BL}}{\overline{BH}} \cdot \frac{\overline{AH}}{\overline{AI}} = 1 \implies \frac{E_1 I}{E_1 L} = -\frac{AI}{BL} \quad \text{(xét độ dài đại số)}.$$

Gọi $$E_2$$ là giao điểm của $$CD$$ và $$IL$$. Tương tự ta cũng có:

$$\frac{E_2 I}{E_2 L} = -\frac{CI}{DL} = -\frac{AI}{BL}$$

(do $$IA = IC$$ và $$LB = LD$$). Điều này chứng tỏ $$E_1$$ và $$E_2$$ chia đoạn $$IL$$ theo cùng một tỉ số nên $$E_1 \equiv E_2 \equiv E$$. Vậy $$I, E, L$$ thẳng hàng.

Tương tự, $$I, L, F$$ thẳng hàng. Suy ra bốn điểm $$I, E, L, F$$ thẳng hàng.

Hoàn toàn tương tự, ta cũng thu được các bộ bốn điểm $$(F, M, G, H)$$ và $$(E, K, G, J)$$ thẳng hàng. (Một cách khác là áp dụng định lý Pascal cho lục giác suy biến từ tứ giác $$ABCD$$.)

**Chứng minh Định lý Brokard.** Ta có $$BOCK$$ và $$AODJ$$ là các tứ giác nội tiếp (do góc vuông tại các tiếp điểm). Mặt khác, vì tứ giác $$ABCD$$ nội tiếp nên:

$$FC \cdot FB = FD \cdot FA.$$

Suy ra $$F$$ nằm trên trục đẳng phương của hai đường tròn $$(BOCK)$$ và $$(AODJ)$$, do đó $$OF \perp KJ$$. Theo Bổ đề 1, $$E, K, G, J$$ thẳng hàng nên $$EG \perp OF$$.

Tương tự, $$FG \perp OE$$. Vậy $$O$$ là trực tâm của tam giác $$EFG$$. $$\blacksquare$$

*Nhận xét:* Việc chứng minh các bộ điểm thẳng hàng giúp đưa bài toán trở về tính chất quen thuộc về sự vuông góc giữa đường nối tâm và trục đẳng phương của hai đường tròn.

## 2. Khai thác định lý

Từ Bổ đề 1, ta có ngay ứng dụng trong kỳ thi China MO 1997.

**Bài toán 1 (China MO 1997).** *Cho tứ giác $$ABCD$$ nội tiếp với các cặp cạnh đối không song song. Gọi $$P, Q$$ lần lượt là giao điểm của $$AB$$ và $$CD$$, $$AD$$ và $$BC$$. Kẻ các tiếp tuyến $$QE, QF$$ tới đường tròn ngoại tiếp tứ giác $$ABCD$$ (với $$E, F$$ là các tiếp điểm). Chứng minh rằng $$P, E, F$$ thẳng hàng.*

Ta thấy nếu $$O$$ là tâm đường tròn ngoại tiếp tứ giác $$ABCD$$ thì $$OQ \perp EF$$. Mặt khác, theo định lý Brokard thì $$PG \perp OQ$$ với $$G = AC \cap BD$$. Do đó ta chỉ cần chứng minh $$E, G, F$$ thẳng hàng thông qua bổ đề sau:

**Bổ đề 2.** *Cho tứ giác $$ABCD$$ không là hình thang nội tiếp $$(O)$$. Gọi $$M, T$$ lần lượt là giao điểm của $$AB$$ và $$CD$$, $$AC$$ và $$BD$$. Vẽ hai tiếp tuyến $$ME, MF$$ tới $$(O)$$ ($$E, F$$ là tiếp điểm). Chứng minh rằng $$E, F, T$$ thẳng hàng.*

**Chứng minh.** Gọi $$H$$ là giao điểm của $$OM$$ và $$EF$$. Ta có:

$$MA \cdot MB = ME^2 = MH \cdot MO,$$

nên tứ giác $$ABHO$$ nội tiếp. Tương tự, tứ giác $$CDOH$$ nội tiếp. Suy ra:

$$\widehat{BHC} = \widehat{BHM} + \widehat{MHC} = \widehat{BAO} + \widehat{ODC} = \widehat{BTC},$$

do đó tứ giác $$BHTC$$ nội tiếp. Tương tự, tứ giác $$AHTD$$ nội tiếp. Ta có:

$$\widehat{MHC} = \widehat{ODC} = \widehat{ODH}, \qquad \widehat{THC} = \widehat{TBC} = \widehat{TAD} = \widehat{THD}.$$

Từ đó:

$$\widehat{MHT} = \frac{1}{2}\left(\widehat{MHC} + \widehat{THC} + \widehat{THD} + \widehat{OHD}\right) = 90^\circ,$$

hay $$TH \perp OM$$. Vì $$EF \perp OM$$ tại $$H$$ nên $$TH$$ và $$EF$$ trùng nhau, tức $$E, F, T$$ thẳng hàng. $$\blacksquare$$

**Chứng minh Bài toán 1.** Theo Bổ đề 2, $$EF \perp OQ$$ (cụ thể hơn, đường thẳng $$EF$$ đi qua $$T = AC \cap BD$$ và vuông góc $$OQ$$). Theo định lý Brokard, $$PT \perp OQ$$. Vậy $$P, E, F$$ thẳng hàng. $$\blacksquare$$

---

Tiếp theo, ta xét mối liên hệ giữa định lý Brokard, **tứ giác toàn phần** và **điểm Miquel**.

**Bài toán 2 (IMO 1985).** *Cho tam giác $$ABC$$. Một đường tròn tâm $$O$$ đi qua $$A, C$$ cắt các đoạn $$AB, BC$$ lần lượt tại hai điểm $$K, N$$ phân biệt. Giả sử $$M$$ là giao điểm thứ hai của $$(ABC)$$ và $$(KBN)$$. Chứng minh rằng $$\widehat{OMB} = 90^\circ$$.*

Ta nhận thấy $$M$$ chính là điểm Miquel của tứ giác toàn phần tạo bởi bốn đường thẳng $$AC, KN, AB, BC$$ (với giao điểm $$P = AC \cap KN$$). Chứng minh $$\widehat{OMB} = 90^\circ$$ tương đương với việc chứng minh $$M$$ là chân đường cao kẻ từ $$O$$ xuống $$BP$$. Theo định lý Brokard, $$OG$$ là đường cao của tam giác $$GBP$$ (với $$G = AN \cap KC$$). Vậy ta chỉ cần chứng minh $$O, G, M$$ thẳng hàng.

**Chứng minh.** Gọi $$M'$$ là chân đường cao kẻ từ $$O$$ xuống $$BP$$. Gọi $$D, E$$ lần lượt là giao điểm của $$(d_C, d_K)$$ và $$(d_A, d_N)$$. Theo Bổ đề 1, $$E, B, M', D, P$$ thẳng hàng. Từ các góc vuông tại tiếp điểm và $$M'$$, các ngũ giác $$AEM'NO$$ và $$KM'DCO$$ nội tiếp. Suy ra:

$$\widehat{AM'C} = \widehat{AM'O} + \widehat{OM'C} = \widehat{ANO} + \widehat{OKC} = 180^\circ - \widehat{KAC} - \widehat{NCA} = \widehat{ABC}.$$

Do đó tứ giác $$ABM'C$$ nội tiếp. Tương tự $$KBM'N$$ nội tiếp. Vậy $$M'$$ là giao điểm thứ hai của $$(ABC)$$ và $$(KBN)$$, suy ra $$M' \equiv M$$ và $$\widehat{OMB} = 90^\circ$$. $$\blacksquare$$

*Nhận xét:* Từ đây ta có thể chứng minh lại định lý Brokard bằng tâm đẳng phương: các đường tròn $$(AKNC), (AONM), (KOCM)$$ nhận $$G$$ làm giao điểm hai đường chéo (tức tâm đẳng phương). Tương tự, xét chân đường cao $$N, P$$ kẻ từ $$O, E$$ xuống $$EF, FO$$, ta thu được các tính chất đẹp sau:

- **Tính chất 1.** *Chân ba đường cao của tam giác $$EFG$$ chính là ba điểm Miquel của tứ giác toàn phần $$ABECDF$$.*
- **Tính chất 2.** *Tâm $$O$$ của đường tròn ngoại tiếp tứ giác $$ABCD$$ nằm trên đường tròn Miquel của tứ giác toàn phần $$ABECDF$$.*

Liên hệ với **đường thẳng Steiner** (đường thẳng đi qua trực tâm của bốn tam giác trong tứ giác toàn phần):

**Bài toán 3.** *Cho tam giác nhọn $$ABC$$. Đường tròn tâm $$O$$ đi qua $$B, C$$ cắt $$AB, AC$$ lần lượt tại $$M, N$$. Gọi $$P$$ là giao điểm của $$BN$$ và $$CM$$; $$H, K$$ lần lượt là trực tâm của tam giác $$ABC$$ và tam giác $$AMN$$. Chứng minh rằng $$P, K, H$$ thẳng hàng.*

**Bổ đề 3.** *Cho tứ giác toàn phần $$ABFCDE$$. Đường thẳng Steiner của tứ giác toàn phần là trục đẳng phương chung của các đường tròn đường kính $$(AC)$$, $$(BD)$$ và $$(EF)$$.*

**Chứng minh.** Gọi $$H_1, H_2$$ lần lượt là trực tâm của $$\triangle CDE$$ và $$\triangle ABE$$. Gọi $$H, I$$ lần lượt là hình chiếu của $$H_1$$ lên $$ED, CD$$. Ta thấy $$H \in (AC)$$ và $$I \in (EF)$$. Do các tứ giác $$HH_1ID$$ và $$CHIE$$ nội tiếp nên:

$$H_1H \cdot H_1C = ID \cdot IC = HD \cdot HE = H_1I \cdot H_1E.$$

Như vậy $$H_1$$ nằm trên trục đẳng phương của $$(AC)$$ và $$(EF)$$. Tương tự $$H_2$$ cũng nằm trên trục đẳng phương đó, và $$H_1H_2$$ cũng là trục đẳng phương của $$(BD)$$ và $$(EF)$$. Suy ra điều phải chứng minh. $$\blacksquare$$

**Chứng minh Bài toán 3.** Vì $$P = BN \cap CM$$ nên $$PM \cdot PC = PN \cdot PB$$, suy ra $$P$$ nằm trên trục đẳng phương của đường tròn đường kính $$(BN)$$ và $$(CM)$$. Áp dụng Bổ đề 3 cho tứ giác toàn phần $$AMBPNC$$, ta được $$P$$ nằm trên đường thẳng Steiner của tứ giác toàn phần này, tức $$P, K, H$$ thẳng hàng. $$\blacksquare$$

- **Tính chất 3.** *Trực tâm $$G$$ của tam giác $$OEF$$ nằm trên đường thẳng Steiner của tứ giác toàn phần $$ABECDF$$.*

---

Tiếp theo là một bài toán khó trong kỳ thi Romanian Master of Mathematics 2013:

![Minh họa bài toán RMM 2013](/public/epsilon/so-08/figures/fig09-2.svg)

**Bài toán 4 (Romanian Master of Mathematics 2013).** *Cho tứ giác $$ABCD$$ không là hình thang nội tiếp đường tròn $$\omega$$. Gọi $$P, Q, R$$ lần lượt là giao điểm của $$AB$$ và $$CD$$, $$AD$$ và $$BC$$, $$AC$$ và $$BD$$. Gọi $$M$$ là trung điểm của $$PQ$$. Đường thẳng $$MR$$ cắt $$\omega$$ tại $$K$$. Chứng minh rằng đường tròn ngoại tiếp tam giác $$KPQ$$ và $$\omega$$ tiếp xúc nhau.*

Kẻ đường thẳng qua $$R$$ vuông góc với $$OR$$ (với $$O$$ là tâm của $$\omega$$) cắt $$\omega$$ tại $$P_1, Q_1$$. Ta sử dụng hai bổ đề sau:

**Bổ đề 4.** *$$AP_1$$ cắt $$CQ_1$$ tại một điểm thuộc $$PQ$$.*

**Chứng minh.** Gọi $$X, Y$$ lần lượt là giao điểm của $$AP_1$$ với $$CQ_1$$, $$AQ_1$$ với $$CP_1$$. Áp dụng định lý Pascal cho lục giác suy biến từ tứ giác nội tiếp $$AP_1CQ_1$$ (hoặc hệ thức đối hợp trên đường thẳng $$PQ$$), ta suy ra đường thẳng $$XY$$ chứa $$P$$ và $$Q$$, nên $$AP_1$$ và $$CQ_1$$ cắt nhau tại một điểm thuộc $$PQ$$. $$\blacksquare$$

**Bổ đề 5.** *$$PP_1$$ và $$QQ_1$$ cắt nhau tại $$K$$.*

**Chứng minh.** Gọi $$P_2$$ là giao điểm thứ hai của $$PP_1$$ và $$\omega$$. Ta chứng minh $$P_2Q_1$$ đi qua $$Q$$. Áp dụng định lý Pascal cho lục giác $$P_2Q_1CDAP_1$$ kết hợp với Bổ đề 1: giao điểm của $$P_2Q_1$$ và $$AD$$, giao điểm của $$Q_1C$$ và $$AP_1$$, cùng với giao điểm của $$CD$$ và $$P_1P_2$$ (tức điểm $$P$$) thẳng hàng. Theo Bổ đề 4, $$Q_1C \cap AP_1 \in PQ$$, do đó giao điểm của $$P_2Q_1$$ và $$AD$$ cũng nằm trên $$PQ$$, tức chính là điểm $$Q$$. Vậy $$P_2Q_1$$ đi qua $$Q$$ (và theo tính chất đối xứng/tâm đẳng phương, $$P_2$$ trùng với $$K$$). $$\blacksquare$$

**Chứng minh Bài toán 4.** Từ Bổ đề 4 và Bổ đề 5, tứ giác $$PQP_1Q_1$$ là hình thang nội tiếp hoặc có $$M, R$$ lần lượt là trung điểm của $$PQ, P_1Q_1$$ và $$K = PP_1 \cap QQ_1$$. Khi đó phép vị tự tâm $$K$$ biến $$P_1 \mapsto P$$ và $$Q_1 \mapsto Q$$, do đó biến đường tròn $$\omega = (KP_1Q_1)$$ thành đường tròn $$(KPQ)$$. Vậy $$(KPQ)$$ và $$\omega$$ tiếp xúc nhau tại $$K$$. $$\blacksquare$$

*Nhận xét:* Từ ý tưởng nghịch đảo/phương tích về "tạo ảnh" của tam giác trực tâm $$OEF$$ (dựng đường tròn tâm $$O$$ bán kính $$\sqrt{OE^2 - GE \cdot KE}$$ với $$EK$$ là đường cao của $$\triangle OEF$$), ta có thể phát biểu mở rộng Bài toán 4 thành các bài toán sau:

**Bài toán 5.** *Cho tam giác $$ABC$$ trực tâm $$H$$. Đường tròn đường kính $$AB, AC$$ cắt nhau tại $$X$$ (và $$A$$). Gọi $$\omega$$ là đường tròn tâm $$A$$ bán kính $$AX$$. Gọi $$M$$ là trung điểm $$BC$$. Đường thẳng $$MH$$ cắt $$\omega$$ tại $$E, F$$. Chứng minh rằng đường tròn ngoại tiếp các tam giác $$BCE$$ và $$BCF$$ tiếp xúc với $$\omega$$.*

**Bài toán 6.** *Cho tam giác $$ABC$$ trực tâm $$H$$. Đường tròn đường kính $$AB, AC$$ cắt nhau tại $$X$$. Gọi $$\omega_A$$ là đường tròn tâm $$A$$ bán kính $$AX$$. Gọi $$M$$ là trung điểm $$BC$$; đường thẳng $$MH$$ cắt $$\omega_A$$ tại $$A_1$$ sao cho $$A_1$$ nằm giữa $$M$$ và $$H$$. Định nghĩa tương tự cho $$B_1, C_1$$. Chứng minh rằng $$AA_1, BB_1, CC_1$$ đồng quy.*

---

### Mở rộng định lý Brokard sang đường conic

Các kết quả trên hoàn toàn có thể mở rộng từ đường tròn sang một đường conic $$\mathcal{C}$$ bất kỳ bằng định lý Pascal và phép chiếu xạ ảnh:

**Bổ đề 6.** *Cho bốn điểm $$A, B, C, D$$ nằm trên một conic $$\mathcal{C}$$ tạo thành tứ giác lồi không là hình thang. Gọi $$M, N$$ lần lượt là giao điểm của $$AD$$ và $$BC$$, $$AB$$ và $$CD$$; $$P, Q$$ là giao điểm tiếp tuyến của $$\mathcal{C}$$ tại $$A$$ và $$C$$, $$B$$ và $$D$$. Khi đó bốn điểm $$M, N, P, Q$$ thẳng hàng.*

**Chứng minh.** Áp dụng định lý Pascal cho hai lục giác suy biến $$AABCCD$$ và $$ABBCDD$$, ta lần lượt có $$M, N, P$$ thẳng hàng và $$M, N, Q$$ thẳng hàng. Vậy $$M, N, P, Q$$ thẳng hàng. $$\blacksquare$$

**Hệ quả.** *Cho conic $$\mathcal{C}$$ tiếp xúc với các cạnh $$AB, BC, CD, DA$$ của tứ giác $$ABCD$$ lần lượt tại $$M, N, P, Q$$. Khi đó $$AC, BD, MP, NQ$$ đồng quy.*

Mở rộng Bổ đề 2 sang conic: Cho tứ giác $$A_1A_2A_3A_4$$ không là hình thang nội tiếp conic $$\mathcal{C}$$. Gọi $$M_1, M_2, M_3$$ lần lượt là giao điểm của $$A_1A_2$$ và $$A_3A_4$$, $$A_2A_3$$ và $$A_4A_1$$, $$A_3A_1$$ và $$A_2A_4$$. Gọi $$N_1, N_2, N_3, P_1, P_2, P_3$$ là giao điểm các cặp tiếp tuyến tại $$(A_1, A_2), (A_1, A_4), (A_1, A_3), (A_3, A_4), (A_2, A_3), (A_2, A_4)$$. Gọi $$U_1, U_2$$ là tiếp điểm hai tiếp tuyến kẻ từ $$M_1$$ tới $$\mathcal{C}$$; tương tự $$V_1, V_2$$ đối với $$M_2$$ và $$W_1, W_2$$ đối với $$M_3$$. Gọi $$m_1, m_2, m_3$$ là các đường thẳng chứa các bộ điểm $$(M_2, M_3, N_1, P_1)$$, $$(M_3, M_1, N_2, P_2)$$, $$(M_1, M_2, N_3, P_3)$$.

**Bổ đề 7.** *$$U_1, U_2$$ nằm trên $$m_1$$; $$V_1, V_2$$ nằm trên $$m_2$$ và $$W_1, W_2$$ nằm trên $$m_3$$.*

**Chứng minh.** Trong mặt phẳng xạ ảnh tồn tại phép chiếu $$\varphi$$ biến conic $$\mathcal{C}$$ thành một đường tròn $$\mathcal{C}'$$. Do $$\varphi$$ bảo toàn tính thẳng hàng và tiếp xúc, áp dụng Bổ đề 2 cho $$\mathcal{C}'$$ ta thu được ngay các bộ điểm $$(M_2, M_3, U_1, U_2)$$, $$(M_1, M_3, V_1, V_2)$$, $$(M_1, M_2, W_1, W_2)$$ thẳng hàng. $$\blacksquare$$

## 3. Bài tập áp dụng

**Bài toán 7 (Trường hè Bắc Trung Bộ 2015 - Ngày 2).** Cho tam giác nhọn $$ABC$$ có đường cao $$AH$$, trực tâm $$K$$. Đường thẳng $$BK$$ cắt đường tròn đường kính $$AC$$ tại $$D, E$$ ($$BD < BE$$). Đường thẳng $$CK$$ cắt đường tròn đường kính $$AB$$ tại $$F, G$$ ($$CF < CG$$). Đường tròn ngoại tiếp tam giác $$DHF$$ cắt $$BC$$ tại điểm thứ hai là $$P$$.
a) Chứng minh rằng các điểm $$G, H, P, E$$ cùng thuộc một đường tròn.
b) Chứng minh rằng các đường thẳng $$BF, CD, PK$$ đồng quy.

**Bài toán 8.** Cho tứ giác lồi $$ABCD$$ không là hình thang nội tiếp đường tròn tâm $$O$$. Gọi $$E, F, G$$ lần lượt là giao điểm của $$AB$$ và $$CD$$, $$AD$$ và $$BC$$, $$AC$$ và $$BD$$. Gọi $$X, Y$$ theo thứ tự là trung điểm của $$AC, BD$$. Kéo dài $$XY$$ cắt $$EF$$ tại $$Z$$. Kéo dài $$GZ$$ cắt đường tròn ngoại tiếp tam giác $$OFE$$ tại $$Q$$. Đường tròn đường kính $$GQ$$ cắt đường tròn ngoại tiếp tam giác $$OFE$$ tại $$K \neq Q$$. Gọi $$H$$ là điểm Miquel của tứ giác toàn phần $$ABCDEF$$. Chứng minh rằng đường tròn ngoại tiếp các tam giác $$KQG$$ và $$KZH$$ tiếp xúc nhau.

**Bài toán 9 (Lê Bá Khánh Trình).** Cho tam giác $$ABC$$ nội tiếp $$(O)$$ có $$B, C$$ cố định, $$A$$ chạy trên cung nhỏ $$BC$$. $$M, N$$ là trung điểm $$AB, AC$$. Lấy $$P$$ trên đường thẳng $$MN$$ thỏa mãn $$\widehat{BPC} + \widehat{ABC} + \widehat{ACB} = \widehat{BAC}$$. Đường tròn $$(ABP)$$ cắt $$AC$$ tại $$E$$, $$(ACP)$$ cắt $$AB$$ tại $$F$$. Chứng minh rằng $$(AFE)$$ đi qua một điểm cố định.

**Bài toán 10 (Lê Bá Khánh Trình).** Cho tam giác $$ABC$$ nội tiếp $$(O)$$, trung tuyến $$AI$$ cắt $$(O)$$ tại $$D$$. $$AB$$ cắt $$CD$$ tại $$E$$, $$AC$$ cắt $$BD$$ tại $$F$$. $$(ABF)$$ cắt $$(ACE)$$ tại $$K$$. $$(O_1), (O_2)$$ là các đường tròn đi qua $$B$$ tiếp xúc với $$AC$$ tại $$A$$ và đi qua $$C$$ tiếp xúc với $$AB$$ tại $$A$$. Chứng minh ba đường tròn $$(O_1), (O_2)$$ và $$(OK)$$ có một điểm chung.

**Bài toán 11.** Cho tam giác $$ABC$$ nội tiếp $$(O)$$, điểm $$P$$ nằm trong tam giác sao cho $$AP \perp BC$$. Đường tròn đường kính $$AP$$ cắt các đường thẳng $$AC, AB$$ lần lượt tại $$E, F$$ và cắt $$(O)$$ tại điểm $$G \neq A$$. Chứng minh rằng $$BE, CF, GP$$ đồng quy.

**Bài toán 12 (USA TST 2012).** Cho tam giác $$ABC$$ nhọn, đường cao $$AA_1, BB_1, CC_1$$. Gọi $$A_2$$ là giao điểm của $$BC$$ và $$B_1C_1$$. Định nghĩa $$B_2, C_2$$ tương tự. Gọi $$D, E, F$$ theo thứ tự là trung điểm của $$BC, CA, AB$$. Chứng minh rằng các đường thẳng vuông góc kẻ từ $$D$$ tới $$AA_2$$, từ $$E$$ tới $$BB_2$$ và từ $$F$$ tới $$CC_2$$ đồng quy.

**Bài toán 13.** Cho tứ giác $$ABCD$$ nội tiếp $$(O)$$. Gọi $$E, F$$ lần lượt là giao điểm của $$AB$$ và $$CD$$, $$AD$$ và $$BC$$. Gọi $$M, N$$ theo thứ tự là trung điểm của $$AC, BD$$. Gọi $$H, K$$ lần lượt là trực tâm của tam giác $$MEF$$ và tam giác $$NEF$$. Chứng minh rằng $$HNKM$$ là hình bình hành.

**Bài toán 14 (Trần Quang Hùng).** Cho tam giác $$ABC$$. Đường tròn tâm $$K$$ đi qua $$B, C$$ cắt $$CA, AB$$ lần lượt tại $$E, F$$. $$BE, CF$$ cắt nhau tại $$H$$. $$D$$ là hình chiếu của $$K$$ xuống $$AH$$. $$M, N$$ theo thứ tự di chuyển trên $$DE, DF$$ sao cho $$BM \perp BE$$ và $$CN \perp CF$$. Chứng minh rằng đường đối trung xuất phát từ đỉnh $$A$$ của tam giác $$ABC$$ chia đôi đoạn $$MN$$.

**Bài toán 15 (Trần Quang Hùng).** Cho tam giác $$ABC$$ và điểm $$P$$. $$AP, BP, CP$$ lần lượt cắt $$BC, CA, AB$$ tại $$D, E, F$$. Trên $$DE, DF$$ lần lượt lấy $$M, N$$ sao cho $$BM \parallel AC$$ và $$CN \parallel AB$$. Gọi $$S, T$$ theo thứ tự là trung điểm của $$EF, MN$$. Chứng minh rằng $$A, S, T$$ thẳng hàng.

**Bài toán 16 (Trần Quang Hùng).** Cho tam giác $$ABC$$ và điểm $$D$$ nằm trên cạnh $$BC$$. $$(DAB), (DAC)$$ cắt $$CA, AB$$ lần lượt tại $$E, F$$. $$M, N$$ nằm trên $$DE, DF$$ sao cho $$BM \parallel AC$$ và $$CN \parallel AB$$. Gọi $$S, T$$ theo thứ tự là trung điểm của $$EF, MN$$. Chứng minh rằng $$ST$$ song song với đường đối trung xuất phát từ đỉnh $$A$$ của tam giác $$ABC$$.

**Bài toán 17 (Chọn đội tuyển quốc gia KHTN 2014).** Cho tứ giác $$ABCD$$ nội tiếp. $$M, N$$ lần lượt là trung điểm của $$CD, AB$$. $$P$$ nằm trên $$CD$$ sao cho $$PD \cdot PC = BD^2 - AC^2$$ (hoặc hệ thức phương tích tương ứng). $$AC$$ cắt $$BD$$ tại $$E$$. Gọi $$H$$ là hình chiếu của $$E$$ lên $$PN$$. Chứng minh rằng đường tròn ngoại tiếp các tam giác $$HMP$$ và $$EDC$$ tiếp xúc nhau.

## Tài liệu tham khảo

1. Định lý Brokard, [http://www.imomath.com/index.php?options=334&lmm=0](http://www.imomath.com/index.php?options=334&lmm=0).
2. Đỗ Thanh Sơn, *Một số chuyên đề Hình học phẳng bồi dưỡng học sinh giỏi Trung học phổ thông*, NXB Giáo dục, 2013.
3. Nguyễn Văn Nho, *Những định lí chọn lọc trong hình học phẳng qua các kì thi Olympic*, NXB Giáo dục, 2007.
4. Romanian Master of Mathematics 2013 - Problem 3, [http://www.artofproblemsolving.com/community/c6h523072p3558896](http://www.artofproblemsolving.com/community/c6h523072p3558896).
5. IMO 2015 - Problem 3, [http://www.artofproblemsolving.com/community/c6h1112748p5079655](http://www.artofproblemsolving.com/community/c6h1112748p5079655).
6. Concurrent problem, [http://www.artofproblemsolving.com/community/c6h1161051p5527875](http://www.artofproblemsolving.com/community/c6h1161051p5527875).
7. Symmedian bisects segment, [http://www.artofproblemsolving.com/community/c6h1192618p5839116](http://www.artofproblemsolving.com/community/c6h1192618p5839116).
