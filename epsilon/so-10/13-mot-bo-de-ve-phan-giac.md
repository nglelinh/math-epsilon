---
layout: epsilon_article
issue_slug: "so-10"
slug: "13-mot-bo-de-ve-phan-giac"
section: "Hình học"
title: "Một bổ đề về phân giác"
author: "Nguyễn Trần Hữu Thịnh"
pages: "107–119"
year: 2016
lang: vi
permalink: /epsilon/so-10/mot-bo-de-ve-phan-giac/
---

**Tác giả:** Nguyễn Trần Hữu Thịnh (Trường THPT chuyên Lý Tự Trọng, Cần Thơ)  
**Biên tập:** Ngô Quang Dương

## Tóm tắt

Bài viết xoay quanh một bổ đề hay có nhiều mở rộng với cách giải quyết bằng các công cụ hình học phẳng thuần túy.

---

## 1. Mở đầu

Khi tìm hiểu về vấn đề phân giác trong tam giác, tác giả phát hiện được một cấu hình khá đẹp và có nhiều ứng dụng, cụ thể ta có bài toán sau [1]:

**Bài toán 1.** $$\triangle ABC$$ nội tiếp đường tròn $$(O)$$ có các phân giác trong $$BE, CF$$ cắt nhau tại $$I$$. $$EF$$ cắt $$(O)$$ tại $$M, N$$. Các đường thẳng $$MI, NI$$ cắt $$(O)$$ lần lượt tại $$P, Q$$ khác $$M, N$$. Khi đó $$PQ$$ song song $$BC$$.

Bài toán trên có nhiều lời giải, sau đây tác giả xin nêu ba cách:

**Lời giải 1.** Đường phân giác ngoài của góc $$A$$ trong $$\triangle ABC$$ cắt $$BI, CI$$ theo thứ tự tại $$L, K$$ nên ta có $$L, K$$ lần lượt là tâm đường tròn bàng tiếp góc $$B, C$$ của $$\triangle ABC$$. Với chú ý rằng tứ giác $$AICL$$ nội tiếp, ta có:

$$EN \cdot EM = EA \cdot EC = EI \cdot EL$$

Do đó tứ giác $$NIML$$ nội tiếp. Tương tự $$NIMK$$ nội tiếp nên năm điểm $$K, N, I, M, L$$ cùng thuộc một đường tròn.

Kéo dài $$MP, NQ$$ cắt $$BC$$ lần lượt tại $$G, H$$. Ta có:

$$(CK, CG) = (CA, CI) = (LA, LI) = (LK, LI) = (MK, MI)$$

Suy ra tứ giác $$KMCG$$ nội tiếp, từ đó:

$$(GI, GH) = (KM, KI) = (NM, NI) = (PI, PQ)$$

Như vậy $$PQ$$ song song $$BC$$. Ta có điều phải chứng minh.

**Lời giải 2.** Cũng như Lời giải 1, ta có đa giác $$KLMIN$$ nội tiếp đường tròn $$\omega$$. Gọi $$d$$ là tiếp tuyến tại $$I$$ của $$\omega$$. Ta có $$(IK, Id) = (LK, LI) = (CI, CB)$$ nên $$d$$ song song $$BC$$. Mặt khác $$(QI, QP) = (MN, MI) = (IN, Id)$$ suy ra $$d$$ song song $$PQ$$. Như vậy $$PQ$$ song song $$BC$$. Vậy bài toán đã được giải xong.

Ở Lời giải 3 tác giả xét bổ đề sau:

**Bổ đề (IMO 2010).** $$\triangle ABC$$ nội tiếp đường tròn $$\Gamma$$, $$P$$ là một điểm nằm trong đường tròn. $$AP, BP, CP$$ lần lượt cắt $$\Gamma$$ tại $$K, L, M$$. Tiếp tuyến tại $$C$$ của $$\Gamma$$ cắt $$AB$$ tại $$D$$. Chứng minh rằng nếu $$DC = DP$$ khi và chỉ khi $$MK = ML$$.

*Chứng minh bổ đề.* Do $$\triangle LPM \sim \triangle CPB$$ và $$\triangle KPM \sim \triangle CPA$$ nên:

$$\frac{MK}{MP} = \frac{BC}{BP} \quad \text{và} \quad \frac{ML}{MP} = \frac{AC}{AP}$$

Suy ra:

$$MK = ML \iff \frac{BC}{BP} = \frac{AC}{AP} \iff \frac{BC}{AC} = \frac{BP}{AP}$$

Do đó $$P$$ thuộc đường tròn Apollonius tỉ số $$\frac{CA}{CB}$$ dựng trên đoạn $$AB$$. Hơn nữa $$D$$ chính là tâm của đường tròn này nên $$MK = ML$$ khi và chỉ khi $$DC = DP$$.

Quay trở lại bài toán:

**Lời giải 3.** Gọi $$O_1, O_2$$ lần lượt là tâm đường tròn ngoại tiếp $$\triangle ABI$$ và $$\triangle ACI$$. Ta đã biết $$O_1, O_2$$ nằm trên $$(O)$$. Gọi $$K, L$$ lần lượt là tâm đường tròn bàng tiếp góc $$B, C$$ của $$\triangle ABC$$. Do $$O_1, O_2$$ theo thứ tự là trung điểm của $$LI, KI$$ nên $$(IO_1O_2)$$ tiếp xúc $$(IKL) \equiv (IMN)$$. Gọi $$G$$ là giao điểm của $$O_1O_2$$ và $$MN$$. Do $$O_1NMO_2$$ nội tiếp nên:

$$P_{G/(IO_1O_2)} = GO_1 \cdot GO_2 = GM \cdot GN = P_{G/(IMN)}$$

Tức là $$G$$ nằm trên trục đẳng phương của $$(IO_1O_2)$$ và $$(IMN)$$, suy ra $$GI$$ là tiếp tuyến chung của hai đường tròn này. Mặt khác $$G$$ thuộc $$O_1O_2$$ là đường trung trực của $$AI$$ nên $$GA^2 = GI^2 = GM \cdot GN = P_{G/(O)}$$, suy ra $$GA$$ là tiếp tuyến của $$(O)$$. Áp dụng bổ đề cho $$\triangle AMN$$ với $$AI, MI, NI$$ cắt $$(O)$$ theo thứ tự tại $$D, P, Q$$ được $$PD = QD$$, suy ra $$PB = QC$$, như vậy $$PQ$$ song song $$BC$$.

Vậy bài toán đã được giải xong.

Từ Lời giải 1 của Bài toán 1, ta có thể phát biểu bài toán lại như sau:

**Bài toán 2.** Cho $$\triangle ABC$$ và tâm đường tròn nội tiếp $$I$$. Gọi $$I_b, I_c$$ lần lượt là tâm đường tròn bàng tiếp góc $$B, C$$ của $$\triangle ABC$$. $$(II_bI_c)$$ cắt $$(ABC)$$ tại $$M, N$$. $$MI, NI$$ cắt $$(ABC)$$ lần thứ hai theo thứ tự tại $$P, Q$$. Chứng minh rằng $$PQ$$ song song $$BC$$.

**Bài toán 3.** Cho $$\triangle ABC$$, đường cao $$AD, BE, CF$$ đồng quy tại $$H$$. $$(BHC)$$ cắt $$(DEF)$$ tại $$M, N$$. $$MH, NH$$ cắt $$(DEF)$$ lần thứ hai theo thứ tự tại $$P, Q$$. Chứng minh rằng $$PQ$$ song song $$EF$$.

Ta có thể phát triển Bài toán 3 thành bài toán sau:

**Bài toán 4.** Cho $$\triangle ABC$$, trực tâm $$H$$. Lấy $$D$$ là một điểm nằm trên cạnh $$BC$$. $$(BHD)$$ cắt $$AB$$ tại $$E$$. $$(CHD)$$ cắt $$AC$$ tại $$F$$. Đường thẳng $$HE$$ cắt $$(CHD)$$ tại $$G$$, đường thẳng $$HF$$ cắt $$(BHD)$$ tại $$I$$. $$(HGI)$$ cắt $$(DEF)$$ tại $$M, N$$. Kéo dài $$MH, NH$$ cắt $$(DEF)$$ lần thứ hai lần lượt tại $$P, Q$$. Chứng minh rằng $$PQ$$ song song $$EF$$.

*Chứng minh.* Áp dụng định lý Miquel trong $$\triangle ABC$$ ta được $$AEHF$$ nội tiếp. Từ đây dễ dàng suy ra $$H$$ là tâm đường tròn nội tiếp $$\triangle DEF$$. Áp dụng bài toán đầu cho $$\triangle DEF$$ ta kết luận $$PQ$$ song song $$EF$$. Vậy bài toán đã được giải xong.

Hoặc từ Lời giải 3 của Bài toán 1, bài toán có thể trở thành:

**Bài toán 5.** Cho $$\triangle ABC$$ nội tiếp đường tròn $$(O)$$, đường phân giác trong $$AD$$. $$I$$ là một điểm di chuyển trên đường thẳng $$AD$$. Tiếp tuyến tại $$A$$ của $$(O)$$ cắt đường trung trực của $$AI$$ tại $$X$$. Một đường thẳng qua $$X$$ cắt $$(O)$$ tại $$M, N$$. Các tia $$MI, NI$$ theo thứ tự cắt $$(O)$$ tại $$P, Q$$. Chứng minh $$PQ$$ song song $$BC$$.

Sau đây ta xét một số mở rộng và ứng dụng của bài toán này.

---

## 2. Khai thác bài toán

Bài toán gốc là một cấu hình đẹp và có nhiều tính chất thú vị. Bài toán sau là một kết quả về việc chia đôi đoạn thẳng.

**Bài toán 6.** Cho $$\triangle ABC$$ nội tiếp đường tròn $$(O)$$ có các phân giác $$BE, CF$$ cắt nhau tại $$I$$. $$EF$$ cắt $$(O)$$ tại $$M, N$$. Các đường thẳng $$MI, NI$$ cắt $$(O)$$ lần lượt tại $$P, Q$$. Khi đó $$PQ$$ chia đôi $$BI$$ và $$CI$$.

Tính chất này được phát hiện khi tác giả tìm thêm những lời giải khác cho Bài toán 1. Chia đôi đoạn thẳng cũng là một kiểu bài toán đang phổ biến hiện nay, lời giải sau được đề xuất bởi anh Nguyễn Lê Phước.

*Chứng minh.* Gọi $$X, Y, Z$$ lần lượt là tâm đường tròn bàng tiếp góc $$A, B, C$$ của $$\triangle ABC$$. Kéo dài $$IP, IQ$$ cắt $$BC$$ theo thứ tự tại $$L, K$$. Gọi $$D$$ là giao điểm của $$AI$$ với $$(O)$$.

Như đã chứng minh ở tính chất 1, ta có tứ giác $$ZMCL$$ nội tiếp, kết hợp với việc bốn điểm $$A, C, X, Z$$ cùng nằm trên một đường tròn, ta có $$IL \cdot IM = IZ \cdot IC = IA \cdot IX$$. Do đó tứ giác $$AMXL$$ nội tiếp, suy ra $$(LI, LX) = (AM, AI) = (PI, PD)$$. Như vậy $$PD$$ song song $$LX$$. Mà $$D$$ là trung điểm của $$IX$$ nên $$P$$ là trung điểm của $$IL$$. Tương tự $$Q$$ là trung điểm của $$IK$$ hay $$PQ$$ là đường trung bình của $$\triangle ILK$$. Từ đó ta suy ra $$PQ$$ chia đôi $$IB$$ và $$IC$$.

Vậy bài toán đã được giải xong.

Chia đôi đoạn thẳng là một tính chất hay, thậm chí ta có thể mở rộng bài toán thành chia đoạn thẳng theo tỉ số $$k$$, sau đây ta có một khai thác nhiều bài toán khá đẹp như sau:

**Bài toán 7.** Cho $$\triangle ABC$$ nội tiếp đường tròn $$(O)$$ có các phân giác $$BE, CF$$ cắt nhau tại $$I$$. $$EF$$ cắt $$(O)$$ tại $$M, N$$. Các đường thẳng $$MI, NI$$ cắt $$(O)$$ lần lượt tại $$P, Q$$. Gọi $$X, Y, Z$$ lần lượt là tâm đường tròn bàng tiếp góc $$A, B, C$$ của $$\triangle ABC$$. $$IP, IQ$$ theo thứ tự cắt đường thẳng $$BC$$ tại $$L, K$$. Chứng minh rằng năm điểm $$X, Y, Z, L, K$$ cùng nằm trên một đường tròn.

Bài toán 7 được suy ra trực tiếp từ Bài toán 6 cùng với tính chất: Phép vị tự tâm $$I$$ tỉ số $$\frac{1}{2}$$ biến $$(XYZ)$$ thành $$(ABC)$$.

**Bài toán 8.** Cho $$\triangle ABC$$ nội tiếp đường tròn $$(O)$$ có các phân giác $$BE, CF$$ cắt nhau tại $$I$$. $$EF$$ cắt $$(O)$$ tại $$M, N$$. Các đường thẳng $$MI, NI$$ cắt $$(O)$$ lần lượt tại $$P, Q$$. Gọi $$X, Y, Z$$ lần lượt là tâm đường tròn bàng tiếp góc $$A, B, C$$ của $$\triangle ABC$$. $$IP, IQ$$ theo thứ tự cắt đường thẳng $$BC$$ tại $$L, K$$. Chứng minh rằng tứ giác $$MNLK$$ nội tiếp đường tròn tâm $$X$$.

*Chứng minh.* Như ta thấy, để chứng minh một điểm là tâm của tứ giác thì hai hướng thường gặp nhất là biến đổi góc hoặc biến đổi cạnh, ở đây tác giả sử dụng phương pháp biến đổi cạnh thông qua việc chứng minh $$AN$$ và $$AK$$ là hai đường đẳng giác, vì để chứng minh $$LX = NX = MX = KX$$ thì đầu tiên ta có thể chứng minh $$KX = NX$$ và $$LX = MX$$ sau đó kết hợp việc $$LX = KX$$ đã chứng minh ở hệ quả trên ta suy ra bốn cạnh bằng nhau. Từ đó ta nghĩ đến việc chứng minh các tam giác cân thông qua việc biến đổi góc, chú ý do tứ giác $$NAKX$$ nội tiếp nên $$(AN, AX) = (KN, KX)$$ và $$(NX, NK) = (AX, AK)$$. Nếu tam giác $$NKX$$ cân tại $$X$$ thì $$(KN, KX) = (NX, NK)$$, do đó ta phải chứng minh $$(AN, AX) = (AX, AK)$$ hay $$AN$$ và $$AK$$ là hai đường đẳng giác của $$\triangle ABC$$.

Chú ý tứ giác $$ANXK$$ nội tiếp, mà $$(AN, AX) = (AX, AK)$$ nên $$XN = XK$$. Hoàn toàn tương tự, $$XM = XL$$. Vị tự tâm $$I$$ tỉ số $$2$$ biến $$D, P, Q$$ thành $$X, L, K$$ nên $$XL = XK$$. Vậy $$K, L, M, N$$ thuộc đường tròn tâm $$X$$.

**Bài toán 9.** Cho $$\triangle ABC$$ nội tiếp đường tròn $$(O)$$ có các phân giác $$BE, CF$$ cắt nhau tại $$I$$. $$EF$$ cắt $$(O)$$ tại $$M, N$$. Các đường thẳng $$MI, NI$$ cắt $$(O)$$ lần lượt tại $$P, Q$$. Gọi $$X, Y, Z$$ lần lượt là tâm đường tròn bàng tiếp góc $$A, B, C$$ của $$\triangle ABC$$. Tia $$IP, IQ$$ theo thứ tự cắt đường thẳng $$BC$$ tại $$L, K$$. Gọi $$S$$ là điểm đối xứng của $$K$$ qua $$XY$$, $$T$$ là điểm đối xứng của $$L$$ qua $$XZ$$. Chứng minh rằng các bộ ba điểm $$(Z, T, K), (A, T, B), (A, S, C), (Y, L, S)$$ thẳng hàng.

*Chứng minh.* Ta có $$(ZB, ZT) = (ZL, ZB) = (ZB, ZK)$$ nên $$Z, T, K$$ thẳng hàng.  
Ta có $$(BZ, BT) = (BL, BZ) = (BC, BX) = (BZ, BA)$$ nên $$A, T, B$$ thẳng hàng.  
Tương tự $$A, S, C$$ và $$Y, S, L$$ thẳng hàng.

Bài toán sau là một tính chất thú vị về hai đường thẳng cắt nhau trên đường tròn:

**Bài toán 10.** Cho $$\triangle ABC$$ nội tiếp đường tròn $$(O)$$ có các phân giác $$BE, CF$$ cắt nhau tại $$I$$. $$EF$$ cắt $$(O)$$ tại $$M, N$$. Các đường thẳng $$MI, NI$$ cắt đường thẳng $$BC$$ theo thứ tự tại $$L, K$$. $$LN, KM$$ cắt $$(O)$$ lần thứ hai tại $$T$$. Chứng minh rằng $$T$$ là điểm chính giữa cung $$BAC$$.

Lời giải sau được phát hiện khi tác giả cố suy nghĩ tìm một ứng dụng cho định lý Brokard:

*Chứng minh.* Gọi $$X, Y, Z$$ lần lượt là tâm đường tròn bàng tiếp góc $$A, B, C$$ của $$\triangle ABC$$. Gọi $$J$$ là giao điểm của đường thẳng $$YZ$$ và $$BC$$. Theo bài toán gốc có $$YMINZ$$ nội tiếp đường tròn $$\omega$$ và $$YZBC$$ nội tiếp. Theo bài toán 8 còn có $$KLNM$$ nội tiếp nên trục đẳng phương của các cặp trong ba đường tròn $$(O), (KLMN), (YZMN)$$ đồng quy nên $$MN$$ đi qua $$J$$.

Ta dễ dàng chứng minh $$JLNA$$ và $$JKMA$$ nội tiếp nên $$A$$ là điểm Miquel của bộ bốn đường thẳng $$(MN, LK, MK, LN)$$. Mặt khác $$T$$ là giao điểm của $$MK$$ và $$LN$$ nên $$A$$ cũng thuộc $$(TMN)$$ hay $$T$$ thuộc $$(AMN) \equiv (O)$$. Áp dụng định lý Brokard cho tứ giác $$MNLK$$ nội tiếp $$(X)$$ ta được $$IA \equiv IX \perp JT$$. Mà $$IA \perp YZ \equiv JZY$$ nên $$T$$ nằm trên đường thẳng $$YZ$$. Vậy bài toán đã được giải quyết.

Từ bài toán gốc ban đầu ta đã thu được nhiều kết quả đẹp, phần tiếp theo tác giả sẽ mở rộng bài toán gốc ra tổng quát hơn.

---

## 3. Mở rộng bài toán

Bài toán gốc là một kết quả rất đẹp của hình học phẳng về vấn đề phân giác. Lời giải 2 ta chỉ sử dụng tính chất của đường phân giác ở góc $$A$$ của $$\triangle ABC$$. Lời giải 3 lại liên quan đến vấn đề tiếp tuyến tại điểm $$A$$ của $$(ABC)$$ nên ở các bài toán tiếp theo ta sẽ có những mở rộng cho Bài toán 1.

**Bài toán 11.** $$\triangle ABC$$ nội tiếp đường tròn $$(O)$$, đường phân giác trong $$AD$$. $$I$$ là một điểm di chuyển trên $$AD$$ sao cho $$I, A$$ cùng nằm trên một mặt phẳng bờ $$BC$$. Gọi $$E, F$$ là giao điểm của $$BI$$ với $$AC$$, $$CI$$ với $$AB$$. $$EF$$ cắt $$(O)$$ tại $$M, N$$. $$MI, NI$$ theo thứ tự cắt $$(O)$$ tại $$P, Q$$. Chứng minh rằng $$PQ$$ song song $$BC$$.

Trường hợp này ta thấy khi vẽ đường phân giác ngoài của góc $$A$$ cắt $$BI, CI$$ thì cho hai điểm không còn đặc biệt nữa. Nhưng để ý thấy $$BI, CI$$ cắt lần lượt các đường tròn $$(ACI)$$ và $$(ABI)$$ thì quan hệ giữa các góc sẽ rõ ràng hơn.

*Chứng minh.* Gọi $$S, T$$ lần lượt là giao điểm của $$BI$$ và $$(ACI)$$, $$CI$$ và $$(ABI)$$, từ đây:

$$FI \cdot FT = FA \cdot FB = FN \cdot FM$$

Nên tứ giác $$NIMT$$ nội tiếp. Tương tự tứ giác $$NIMS$$ nội tiếp.

Ta có:

$$(TB, TC) = (TB, TI) = (AB, AI) = (AI, AC) = (SI, SC) = (SB, SC)$$

Do đó tứ giác $$TBCS$$ nội tiếp.

Gọi $$d$$ là tiếp tuyến tại $$I$$ của đường tròn đi qua các điểm $$N, I, M, S, T$$, ta có:

$$(BC, BI) = (TI, TS) = (Id, IS)$$

Suy ra $$d$$ song song $$BC$$. Mặt khác:

$$(PI, PQ) = (NM, NI) = (IM, Id)$$

Suy ra $$d$$ song song $$PQ$$. Do đó ta kết luận $$PQ$$ song song $$BC$$.

Vậy bài toán đã được giải xong.

*Nhận xét.* Lời giải trên vẫn sử dụng kỹ thuật biến đổi góc cùng với phương tích. Tuy nhiên rõ ràng trong bài toán mở rộng nó đã được dùng khéo léo để vận dụng hết các dữ kiện mở của bài toán.

Bài toán tiếp theo là một mở rộng của bài toán trên khi khai thác dữ kiện hai đường tròn ngoại tiếp $$\triangle ABI$$ và $$\triangle ACI$$:

**Bài toán 12.** Cho $$\triangle ABC$$, điểm $$D$$ nằm trên phân giác trong $$d$$ của góc $$A$$. Trong $$\triangle ABC$$, gọi $$d_1, d_2$$ là hai đường thẳng đi qua $$A$$ đối xứng nhau qua $$d$$ sao cho $$d_1$$ nằm trên mặt phẳng chứa $$B$$ bờ $$d$$. Qua $$D$$ kẻ đường thẳng song song với $$BC$$ cắt $$d_1, d_2$$ lần lượt tại $$X, Y$$. $$BX$$ cắt $$AC$$ tại $$E$$, $$CY$$ cắt $$AB$$ tại $$F$$. Đường thẳng $$EF$$ cắt $$(ABC)$$ tại $$M, N$$. Tia $$MY, NX$$ cắt $$(ABC)$$ lần thứ hai tại $$P, Q$$. Chứng minh $$PQ$$ song song $$BC$$.

*Chứng minh.* Kéo dài $$BE$$ cắt $$(AXC)$$ tại $$H$$, $$CF$$ cắt $$(ABY)$$ tại $$G$$. Khi đó do:

$$(GB, GC) = (AB, AY) = (AX, AC) = (HB, HC)$$

Nên tứ giác $$GHCB$$ nội tiếp. Từ đây suy ra $$GHYX$$ nội tiếp. Mặt khác do:

$$FG \cdot FY = FA \cdot FB = FN \cdot FM$$

Nên $$GNYM$$ nội tiếp, tương tự $$HMXN$$ nội tiếp. Do đó sáu điểm $$G, N, X, Y, M, H$$ cùng thuộc một đường tròn. Từ điều này ta có:

$$(XY, XQ) = (MP, MN) = (QP, QX)$$

Như thế $$XY$$ song song $$PQ$$. Mà $$XY$$ song song $$BC$$ nên $$PQ$$ song song $$BC$$.

Vậy bài toán đã được giải xong.

Ngoài ra, Bài toán 12 còn một khai thác về đường thẳng song song với $$BC$$ nữa ở bài toán sau:

**Bài toán 13.** Cho $$\triangle ABC$$, điểm $$D$$ nằm trên phân giác trong $$d$$ của góc $$A$$. Trong $$\triangle ABC$$, gọi $$d_1, d_2$$ là hai đường thẳng đi qua $$A$$ đối xứng nhau qua $$d$$ sao cho $$d_1$$ nằm trên mặt phẳng chứa $$B$$ bờ $$d$$. Qua $$D$$ kẻ đường thẳng song song với $$BC$$ cắt $$d_1, d_2$$ lần lượt tại $$X, Y$$. $$BX$$ cắt $$AC$$ tại $$E$$, $$CY$$ cắt $$AB$$ tại $$F$$. Đường thẳng $$EF$$ cắt $$(ABC)$$ tại $$M, N$$. Tia $$MD, ND$$ cắt $$(ABC)$$ lần thứ hai tại $$P, Q$$. Chứng minh $$PQ$$ song song $$BC$$.

Trong Bài toán 11, ta lần lượt có $$B, I, E$$ và $$C, I, F$$ thẳng hàng và ta để ý thấy đường nối tâm của $$(ABI)$$ và $$(ACI)$$, đường thẳng $$EF$$, tiếp tuyến tại $$A$$ của $$(ABC)$$ đồng quy. Vậy trong trường hợp $$B, I, E$$ và $$C, I, F$$ không còn thẳng hàng nhưng vẫn giữ nguyên tính chất ba đường thẳng ấy đồng quy thì như thế nào? Ta có bài toán thú vị như sau:

**Bài toán 14.** Cho $$\triangle ABC$$ nội tiếp đường tròn $$(O)$$, đường phân giác trong $$AD$$. $$I$$ là một điểm di chuyển trên đường thẳng $$AD$$. Gọi $$O_1, O_2$$ lần lượt là tâm của $$(ABI)$$ và $$(ACI)$$. Tiếp tuyến tại $$A$$ của $$(O)$$ cắt đường thẳng $$O_1O_2$$ tại $$X$$. Một đường thẳng qua $$X$$ cắt $$(O)$$ tại $$M, N$$. Các tia $$MI, NI$$ theo thứ tự cắt $$(O)$$ tại $$P, Q$$. Chứng minh $$PQ$$ song song $$BC$$.

Ở bài toán này ta thấy rõ ràng không thể sử dụng việc kéo dài $$BI, CI$$ được nữa vì $$M, N$$ di chuyển tùy ý nên khó định hướng được việc xài phương tích, nhưng với bổ đề đã được nêu ở Lời giải 3 của bài toán gốc thì bài toán trở nên rõ ràng hơn.

*Chứng minh.* Không mất tính tổng quát, giả sử $$N$$ nằm giữa $$X$$ và $$M$$. Ta có $$X$$ nằm trên đường trung trực của $$AI$$ nên $$XA = XI$$. Áp dụng Bổ đề của Bài toán 1 cho tam giác $$AMN$$ với $$AI, MI, NI$$ cắt $$(ABC)$$ lần lượt tại $$Y, P, Q$$ và chú ý $$BY = CY$$ được $$PY = QY$$ suy ra $$PB = QC$$. Từ đây dễ dàng suy ra $$PQ$$ song song $$BC$$.

Vậy bài toán đã được giải xong.

Cuối cùng, tác giả xin đưa ra một số bài tập để bạn đọc rèn luyện thêm về các tính chất thú vị này:

**Bài toán 15.** Cho $$\triangle ABC$$ nội tiếp đường tròn $$(O)$$. $$I$$ là một điểm di chuyển trên phân giác trong $$\ell$$ của góc $$A$$ sao cho $$I, A$$ cùng nằm trên một mặt phẳng bờ $$BC$$. Gọi $$E, F$$ là giao điểm của $$BI$$ với $$AC$$, $$CI$$ với $$AB$$. $$EF$$ cắt $$(O)$$ tại $$M, N$$. $$MI, NI$$ theo thứ tự cắt $$(O)$$ tại $$P, Q$$, cắt đường thẳng $$BC$$ tại $$L, K$$.

a) Gọi $$Y, Z$$ lần lượt là giao điểm của $$BI$$ và $$(ACI)$$, $$CI$$ và $$(ABI)$$. Chứng minh rằng bốn điểm $$L, K, Y, Z$$ cùng nằm trên đường tròn tâm $$X$$.

b) Gọi $$D$$ là giao điểm của $$\ell$$ và $$(O)$$. Chứng minh rằng khi $$P, Q$$ lần lượt chia $$IL, IK$$ theo cùng tỉ số $$k$$ thì $$D$$ cũng chia $$IX$$ theo tỉ số $$k$$.

Từ Bài toán 15 ta có một khai thác như sau:

**Bài toán 16.** Cho $$\triangle ABC$$, đường phân giác trong $$AD$$ của góc $$A$$ ($$D$$ thuộc $$BC$$). $$I$$ là một điểm di chuyển trên cạnh $$AD$$ với $$I$$ khác $$A$$ và $$D$$. $$BI$$ cắt $$AC$$ tại $$E$$, $$CI$$ cắt $$AB$$ tại $$F$$. Đường thẳng $$EF$$ cắt $$(ABC)$$ tại $$M, N$$. $$MI, NI$$ cắt đường thẳng $$BC$$ lần lượt tại $$L, K$$. Chứng minh rằng các đường thẳng $$MK, NL$$ giao nhau tại một điểm cố định khi $$I$$ thay đổi.

**Bài toán 17.** Cho $$\triangle ABC$$, đường phân giác trong $$BE, CF$$. $$EF$$ cắt $$(O)$$ tại $$M, N$$. Chứng minh rằng $$M, N$$ là tiếp điểm của hai tiếp tuyến chung của $$(ABC)$$ và đường tròn bàng tiếp góc $$A$$ của $$\triangle ABC$$.

**Bài toán 18.** Cho $$\triangle ABC$$, hai tiếp tuyến chung ngoài $$\ell_1, \ell_2$$ của $$(ABC)$$ và đường tròn bàng tiếp góc $$A$$. Đường thẳng $$BC$$ cắt $$\ell_1, \ell_2$$ lần lượt tại $$D, E$$. Chứng minh rằng $$AD, AE$$ là hai đường đẳng giác của $$\triangle ABC$$.

Bài toán 17 và Bài toán 18 có thể tham khảo ở [3].

---

## Tài liệu

1. Two parallels — http://www.artofproblemsolving.com/community/c6h550786
2. Two parallels generalization problem — http://www.artofproblemsolving.com/community/c6h1147664p5418246
3. Common tangents problem — http://www.artofproblemsolving.com/community/c6h385175p3753324
4. Bisects segment problem — https://www.facebook.com/groups/Loicenter/permalink/982284725178035
