---
layout: epsilon_article
issue_slug: "so-08"
slug: "11-mot-so-ung-dung-cua-cuc-va-doi-cuc"
section: "Hình học"
title: "Một số ứng dụng của cực và đối cực"
author: "Trần Quang Hùng, Nguyễn Tiến Dũng"
pages: "93–118"
year: 2016
lang: vi
permalink: /epsilon/so-08/mot-so-ung-dung-cua-cuc-va-doi-cuc/
---

*Trần Quang Hùng (Trường THPT Chuyên KHTN, Hà Nội) & Nguyễn Tiến Dũng (Đại học Ngoại thương, Hà Nội)*

Bài viết tóm tắt những kiến thức cốt lõi về cực và đối cực đối với một đường tròn, đồng thời đưa ra các định lý và ví dụ nâng cao cho thấy vai trò khó thay thế của công cụ này trong thực hành giải toán.

## 1. Mở đầu

Khái niệm điểm liên hợp xuất phát từ phép chia điều hòa một đoạn thẳng bởi đường tròn. Cực và đối cực được định nghĩa trực tiếp qua điểm liên hợp, gắn chặt với hàng điểm điều hòa và chùm điều hòa. Trong nhiều bài toán Olympic, việc sử dụng cực và đối cực giúp lời giải ngắn gọn, trong sáng và tự nhiên hơn rất nhiều so với việc cố gắng né tránh bằng các lập luận điều hòa thông thường.

## 2. Tóm tắt lý thuyết

Cách tiếp cận dưới đây tham khảo từ [3] (xem thêm [1, 2]).

**Định nghĩa 1 (Điểm liên hợp).** *Cho đường tròn $$(O)$$. Hai điểm $$A, B$$ được gọi là liên hợp với $$(O)$$ nếu đường tròn đường kính $$AB$$ trực giao với $$(O)$$.*

**Định nghĩa 2 (Cực và đối cực).** *Cho đường tròn $$(O)$$ và điểm $$P \neq O$$. Tập hợp tất cả các điểm liên hợp với $$P$$ đối với $$(O)$$ là một đường thẳng vuông góc với $$OP$$. Đường thẳng đó gọi là **đường đối cực** của $$P$$ đối với $$(O)$$, và điểm $$P$$ gọi là **cực** của đường thẳng đó đối với $$(O)$$.*

**Định lý 1 (La Hire).** *Đối với cùng một đường tròn, điểm $$A$$ nằm trên đường đối cực của $$B$$ khi và chỉ khi $$B$$ nằm trên đường đối cực của $$A$$.*

- **Hệ quả 1.1.** *Đối với cùng một đường tròn, các đường đối cực đồng quy khi và chỉ khi các cực của chúng thẳng hàng.*
- **Hệ quả 1.2.** *Đối với cùng một đường tròn, tỉ số kép của chùm đường đối cực bằng tỉ số kép của hàng điểm cực tương ứng.*
- **Hệ quả 1.3.** *Cho đường tròn $$(O)$$ và đường thẳng $$AB$$ cắt $$(O)$$ tại $$M, N$$. Khi đó $$A, B$$ liên hợp với $$(O)$$ khi và chỉ khi hàng điểm $$(AB; MN)$$ điều hòa.*

**Định lý 2.** *Cho đường tròn $$(O)$$ và điểm $$P \neq O$$:*
1. *Ảnh nghịch đảo của $$P$$ qua $$(O)$$ nằm trên đường đối cực của $$P$$ đối với $$(O)$$.*
2. *Nếu từ $$P$$ kẻ được hai tiếp tuyến $$PA, PB$$ tới $$(O)$$ ($$A, B \in (O)$$) thì $$A, B$$ nằm trên đường đối cực của $$P$$ đối với $$(O)$$ (tức $$AB$$ là đối cực của $$P$$).*

## 3. Một số định lý ứng dụng

![Minh họa Định lý Salmon](/public/epsilon/so-08/figures/fig11-1.svg)

**Định lý 3 (Định lý Salmon [4]).** *Cho đường tròn $$(O)$$ và hai điểm $$P, Q$$ bất kỳ (khác $$O$$). Gọi $$K, L$$ lần lượt là hình chiếu của $$P, Q$$ lên đường đối cực của $$Q, P$$ đối với $$(O)$$. Khi đó:*

$$\frac{OP}{OQ} = \frac{PK}{QL}.$$

**Chứng minh.** Gọi $$S, T$$ lần lượt là ảnh nghịch đảo của $$P, Q$$ đối với $$(O)$$, nên $$S, T$$ nằm trên đối cực của $$P, Q$$. Gọi $$OP, OQ$$ lần lượt cắt $$KT, LS$$ tại $$U, V$$ (hình chiếu hoặc giao điểm). Ta thấy tứ giác $$STVU$$ nội tiếp (do $$\widehat{OST} = \dots$$ hoặc $$OS \cdot OU = OV \cdot OT$$), mặt khác $$OS \cdot OP = OT \cdot OQ = R^2$$. Từ đó $$\frac{OU}{OP} = \frac{OV}{OQ}$$, suy ra $$UV \parallel PQ$$. Lại có $$\triangle KPU \sim \triangle LQV$$ (g.g), nên:

$$\frac{PK}{QL} = \frac{PU}{QV} = \frac{OU}{OV} = \frac{OP}{OQ}. \quad \blacksquare$$

**Định lý 4 (Định lý Brokard [5, 6]).** *Cho tứ giác $$ABCD$$ (có thể không lồi) nội tiếp đường tròn $$(O)$$. Gọi $$E = AB \cap CD$$, $$F = AD \cap BC$$, $$G = AC \cap BD$$. Khi đó $$EF, FG, GE$$ lần lượt là đường đối cực của $$G, E, F$$ đối với $$(O)$$.*

**Chứng minh.** Trên $$BC, AD$$ lấy $$P, Q$$ sao cho các hàng điểm $$(BC; PF)$$ và $$(AD; QF)$$ điều hòa. Khi đó $$P, Q$$ đều liên hợp với $$F$$ đối với $$(O)$$ nên $$PQ$$ là đối cực của $$F$$. Mặt khác $$(FP; BC) = -1 = (FQ; AD)$$ nên $$AB, CD, PQ$$ đồng quy tại $$E$$; đồng thời $$(FP; BC) = -1 = (FQ; DA)$$ nên $$AC, BD, PQ$$ đồng quy tại $$G$$. Do đó $$PQ$$ đi qua $$E, G$$, hay $$EG$$ là đối cực của $$F$$. Tương tự $$FG$$ là đối cực của $$E$$, và $$EF$$ là đối cực của $$G$$. $$\blacksquare$$

*Nhận xét:* Cách chứng minh bằng hàng điều hòa không đòi hỏi $$F$$ phải nằm ngoài $$(O)$$ để dựng tiếp tuyến, nên đúng cả khi tứ giác không lồi.

**Định lý 5 (Định lý Conway [7]).** *Cho tam giác $$ABC$$ và một đường tròn $$(K)$$ bất kỳ. Gọi $$X, Y, Z$$ lần lượt là cực của các đường thẳng $$BC, CA, AB$$ đối với $$(K)$$. Chứng minh rằng $$AX, BY, CZ$$ đồng quy.*

**Chứng minh.** Gọi $$YZ, ZX, XY$$ cắt $$BC, CA, AB$$ lần lượt tại $$U, V, W$$. Theo định lý Desargues, $$AX, BY, CZ$$ đồng quy khi và chỉ khi $$U, V, W$$ thẳng hàng; áp dụng định lý Menelaus cho tam giác trung bình của $$\triangle ABC$$, điều này tương đương với trung điểm của $$AU, BV, CW$$ thẳng hàng. Ta dễ thấy trực tâm $$H$$ của $$\triangle ABC$$ có cùng phương tích đối với ba đường tròn đường kính $$AU, BV, CW$$. Mặt khác, vì $$Y, Z$$ là cực của $$CA, AB$$ nên $$A$$ là cực của $$YZ$$; do đó hình chiếu $$D$$ của $$A$$ lên $$YZ$$ chính là nghịch đảo của $$A$$ qua $$(K)$$. Tương tự ta có $$E, F$$ là hình chiếu của $$B, C$$ lên $$ZX, XY$$. Rõ ràng $$D, E, F$$ nằm trên các đường tròn đường kính $$AU, BV, CW$$, và theo tính chất nghịch đảo $$KD \cdot KA = KE \cdot KB = KF \cdot KC = R_K^2$$ nên $$K$$ cũng có cùng phương tích với ba đường tròn này. Vậy $$KH$$ là trục đẳng phương chung của ba đường tròn đường kính $$AU, BV, CW$$, suy ra tâm của chúng (tức trung điểm $$AU, BV, CW$$) thẳng hàng. $$\blacksquare$$

Từ Định lý Conway ta có các hệ quả trực tiếp:

- **Hệ quả 3.1.** *Cho $$\triangle ABC$$ và đường tròn $$(K)$$ bất kỳ. Đường đối cực của $$A, B, C$$ đối với $$(K)$$ cắt $$BC, CA, AB$$ tại ba điểm thẳng hàng.*
- **Hệ quả 3.2.** *Cho $$\triangle ABC$$ và điểm $$P$$ bất kỳ. Gọi $$D, E, F$$ là hình chiếu của $$P$$ lên $$BC, CA, AB$$. Trên $$PD, PE, PF$$ lấy $$X, Y, Z$$ sao cho $$PD \cdot PX = PE \cdot PY = PF \cdot PZ$$. Khi đó $$AX, BY, CZ$$ đồng quy.*
- **Hệ quả 3.3 (Mở rộng cát tuyến trực giao).** *Cho $$\triangle ABC$$ và điểm $$P$$ bất kỳ. Lấy $$D, E, F$$ lần lượt trên $$PA, PB, PC$$ sao cho $$PD \cdot PA = PE \cdot PB = PF \cdot PC$$. Khi đó các đường thẳng qua $$D, E, F$$ lần lượt vuông góc với $$PA, PB, PC$$ cắt $$BC, CA, AB$$ tại ba điểm thẳng hàng.*
- **Hệ quả 3.4 (Đảo định lý Brokard).** *Nếu một tam giác tự liên hợp đối với một đường tròn thì tâm của đường tròn đó là trực tâm của tam giác.*

**Định lý 6 (Định lý Steinbart [13]).** *Cho $$\triangle ABC$$ có đường tròn nội tiếp $$(I)$$ tiếp xúc $$BC, CA, AB$$ tại $$D, E, F$$. Lấy $$X, Y, Z \in (I)$$ sao cho $$DX, EY, FZ$$ đồng quy. Chứng minh rằng $$AX, BY, CZ$$ đồng quy.*

**Chứng minh (theo ý tưởng của Ngô Quang Dương).** Gọi tiếp tuyến tại $$X, Y, Z$$ của $$(I)$$ cắt $$BC, CA, AB$$ lần lượt tại $$U, V, W$$. Vì $$DX, EY, FZ$$ là đối cực của $$U, V, W$$ đối với $$(I)$$ và chúng đồng quy, nên $$U, V, W$$ thẳng hàng. Gọi $$AX, BY, CZ$$ cắt $$BC, CA, AB$$ tại $$M, N, P$$. Gọi $$UX$$ cắt $$CA, AB$$ tại $$G, H$$ thì tứ giác $$BCGH$$ ngoại tiếp $$(I)$$, nên $$CH, BG, DX$$ đồng quy tại $$K$$. Biến đổi tỉ số kép:

$$(BC; UM) \stackrel{A}{=} (HG; UX) \stackrel{K}{=} (CB; UD).$$

Suy ra $$\frac{UB}{UC} : \frac{MB}{MC} = \frac{UC}{UB} : \frac{DC}{DB} \implies \frac{MB}{MC} = \frac{UB^2}{UC^2} \cdot \frac{DC}{DB}$$. Nhân ba biểu thức tương tự cho $$M, N, P$$ và dùng $$AD, BE, CF$$ đồng quy cùng với $$U, V, W$$ thẳng hàng, ta được:

$$\frac{MB}{MC} \cdot \frac{NC}{NA} \cdot \frac{PA}{PB} = -1,$$

vậy $$AX, BY, CZ$$ đồng quy. $$\blacksquare$$

- **Hệ quả 3.5.** *Cho $$\triangle ABC$$ nội tiếp đường tròn ngoại tiếp? Không, có đường tròn nội tiếp $$(I)$$ tiếp xúc $$BC$$ tại $$D$$. Lấy $$P \in (I)$$. Tiếp tuyến tại $$P$$ của $$(I)$$ cắt $$BC$$ tại $$U$$; $$AP$$ cắt $$BC$$ tại $$M$$. Khi đó $$\frac{MB}{MC} = \frac{UB^2}{UC^2} \cdot \frac{DC}{DB}$$.*
- **Hệ quả 3.6.** *Cho đường tròn $$(K)$$ tiếp xúc đoạn $$BC$$ tại $$D$$. Từ $$B, C$$ vẽ hai tiếp tuyến khác $$BC$$ tới $$(K)$$ cắt nhau tại $$X$$. Lấy $$P \in (K)$$; tiếp tuyến tại $$P$$ cắt $$BC$$ tại $$U$$ và $$XP$$ cắt $$BC$$ tại $$M$$. Khi đó $$\frac{MB}{MC} = \frac{UB^2}{UC^2} \cdot \frac{DC}{DB}$$.* (Ở đây $$(K)$$ có thể là đường tròn bàng tiếp góc $$X$$ của $$\triangle XBC$$.)

**Định lý 7 (Định lý Brianchon) & Định lý 8 (Định lý Pascal).** *Các đường chéo chính của một lục giác ngoại tiếp đồng quy (Brianchon), và giao điểm các cặp cạnh đối của một lục giác nội tiếp thẳng hàng (Pascal).*

Hai định lý này đối ngẫu nhau qua cực và đối cực đối với đường tròn $$(O)$$: nếu lục giác $$ABCDEF$$ ngoại tiếp $$(O)$$ tại $$M, N, P, Q, R, S$$ thì giao điểm của $$(MN, RQ)$$, $$(NP, SR)$$, $$(PQ, SM)$$ lần lượt là cực của $$BE, CF, AD$$; theo Pascal chúng thẳng hàng nên $$AD, BE, CF$$ đồng quy (Brianchon). Ngược lại, từ định lý Brianchon suy ra định lý Pascal bằng cách xét lục giác ngoại tiếp tạo bởi các tiếp tuyến tại 6 đỉnh.

## 4. Một số ví dụ

**Bài toán 1 ([19]).** *Cho $$\triangle ABC$$ nội tiếp? Có đường tròn nội tiếp $$(I)$$ tiếp xúc $$BC, CA, AB$$ tại $$D, E, F$$. Điểm $$P$$ bất kỳ; $$PA, PB, PC$$ cắt $$BC, CA, AB$$ tại $$K, L, N$$. Gọi $$X, Y, Z$$ lần lượt là cực của $$LN, NK, KL$$ đối với $$(I)$$. Chứng minh rằng $$AX, BY, CZ$$ cắt $$BC, CA, AB$$ tại ba điểm thẳng hàng trên một đường thẳng tiếp xúc với $$(I)$$.*

**Chứng minh.** Gọi $$AX, BY, CZ$$ cắt $$BC, CA, AB$$ tại $$U, V, W$$. Ta chứng minh $$BY, CZ, EF$$ đồng quy (từ đó cực của $$VW$$ nằm trên $$EF$$? Không, nếu $$BY, CZ, EF$$ đồng quy thì đối cực của giao điểm — tức đường thẳng nối cực của $$BY, CZ, EF$$ — hay nói cách khác $$VW$$ tiếp xúc $$(I)$$ vì cực của $$BY, CZ$$ nằm trên $$AC, AB$$? Ta kiểm tra: $$V = BY \cap CA$$, $$W = CZ \cap AB$$. Gọi $$DE, DF$$ cắt $$KL, KN$$ tại $$S, T$$. Do $$AD, BE, CF$$ đồng quy và $$AK, BL, CN$$ đồng quy nên $$D(KA; EF) = -1 = K(DA; LN)$$, suy ra $$A, S, T$$ thẳng hàng. Vì $$B, Y$$ là cực của $$DF, NK$$ nên $$T$$ là cực của $$BY$$; tương tự $$S$$ là cực của $$CZ$$, và $$A$$ là cực của $$EF$$. Vì $$A, S, T$$ thẳng hàng nên $$BY, CZ, EF$$ đồng quy tại một điểm $$Q$$. Tương tự chứng minh các đường thẳng qua $$V, W$$ tiếp xúc $$(I)$$ và $$U, V, W$$ thẳng hàng trên đường thẳng tiếp xúc $$(I)$$. $$\blacksquare$$

**Bài toán 2 ([18]).** *Cho $$\triangle ABC$$ nội tiếp $$(O)$$. Đường tròn $$(K_a)$$ tiếp xúc $$CA, AB$$ và tiếp xúc trong với $$(O)$$. Gọi $$D$$ là cực của $$BC$$ đối với $$(K_a)$$. Tương tự có $$E, F$$. Chứng minh rằng $$AD, BE, CF$$ đồng quy.*

**Chứng minh.** Gọi $$(K_a)$$ tiếp xúc $$CA, AB$$ tại $$M, N$$ thì $$MN$$ là đối cực của $$A$$ đối với $$(K_a)$$. Gọi $$X = MN \cap BC$$ thì $$X$$ là cực của $$AD$$ đối với $$(K_a)$$. Gọi $$AD$$ cắt $$MN, BC$$ tại $$Q, U$$ thì $$(MN; QX) = -1 \implies (BC; UX) \stackrel{A}{=} (MN; QX) = -1$$. Tương tự có $$Y, Z$$ và $$V, W$$. Gọi $$I$$ là tâm nội tiếp $$\triangle ABC$$; theo tính chất hỗn tiếp, $$IX, IY, IZ$$ lần lượt vuông góc với $$IA, IB, IC$$. Theo bài toán cát tuyến trực giao (Hệ quả 3.3), $$X, Y, Z$$ thẳng hàng. Từ các hàng điều hòa $$(BC; UX) = (CA; VY) = (AB; WZ) = -1$$ suy ra $$AU, BV, CW$$ (tức $$AD, BE, CF$$) đồng quy. $$\blacksquare$$

*(Lưu ý sai lầm thường gặp: không thể suy trực tiếp $$AD, BE, CF$$ đồng quy chỉ từ $$X, Y, Z$$ thẳng hàng qua La Hire vì $$X, Y, Z$$ là cực đối với ba đường tròn khác nhau $$(K_a), (K_b), (K_c)$$.)*

**Bài toán 3.** *Cho $$\triangle ABC$$ nội tiếp $$(O)$$. Đường tròn $$(K_a)$$ tiếp xúc $$CA, AB$$ và tiếp xúc trong $$(O)$$; tương tự có $$(K_b), (K_c)$$. Gọi $$D$$ là cực của $$K_bK_c$$ đối với $$(K_a)$$, tương tự có $$E, F$$. Chứng minh rằng $$AD, BE, CF$$ đồng quy.*

**Chứng minh.** Gọi $$(K_b), (K_c)$$ tiếp xúc $$(O)$$ tại $$P, Q$$. Theo tính chất quen thuộc, $$PI$$ đi qua điểm chính giữa $$N$$ của cung $$AC$$ chứa $$B$$, và $$QI$$ đi qua điểm chính giữa $$M$$ của cung $$AB$$ chứa $$C$$. Đường thẳng qua $$I$$ vuông góc $$AI$$ cắt $$PQ$$ tại $$X$$. Vì $$AI \perp MN$$ nên $$XI \parallel MN$$, dẫn đến $$\widehat{XIQ} = \widehat{NMI} = \widehat{IPQ}$$, suy ra $$XI^2 = XP \cdot XQ$$. Vì tâm ngoại tiếp $$\triangle BIC$$ là giao điểm của $$AI$$ với $$(O)$$ nên $$XI$$ là tiếp tuyến của $$(BIC)$$, suy ra $$X$$ thuộc trục đẳng phương $$BC$$ của $$(O)$$ và $$(BIC)$$. Theo định lý Monge–d'Alembert cho $$(K_b), (K_c), (O)$$, giao điểm $$X$$ của $$PQ$$ và $$BC$$ là tâm vị tự ngoài của $$(K_b)$$ và $$(K_c)$$, nên $$K_bK_c$$ đi qua $$X$$. Vì $$D$$ là cực của $$K_bK_c$$ đối với $$(K_a)$$ nên $$D, X$$ liên hợp với $$(K_a)$$; lại có $$A, X$$ liên hợp với $$(K_a)$$ nên $$AD$$ là đối cực của $$X$$ đối với $$(K_a)$$. Tương tự cho $$BE, CF$$. Theo chứng minh Bài toán 2, các đường đối cực này đồng quy. $$\blacksquare$$

**Bài toán 4 (Chọn đội tuyển KHTN vòng 2, 2011–2012).** *Cho $$\triangle ABC$$ không cân có đường tròn nội tiếp $$(I)$$ tiếp xúc $$BC, CA, AB$$ tại $$D, E, F$$. $$AD$$ giao $$EF$$ tại $$J$$. Các điểm $$M, N$$ di chuyển trên $$(I)$$ sao cho $$M, J, N$$ thẳng hàng ($$M$$ nằm về phía nửa mặt phẳng chứa $$C$$ bờ $$AD$$, $$N$$ về phía chứa $$B$$). Giả sử $$DM, DN$$ cắt $$AC, AB$$ tại $$P, Q$$.*
a) *Gọi $$T = MN \cap PQ$$. Chứng minh $$T$$ luôn thuộc một đường thẳng $$d$$ cố định.*
b) *Tiếp tuyến tại $$M, N$$ của $$(I)$$ cắt nhau tại $$S$$. Chứng minh $$S \in d$$.*
c) *Gọi $$K = SJ \cap BC$$. Chứng minh $$IK \perp TD$$.*

**Lời giải.** Xét cực đối cực với $$(I)$$:
a) Gọi $$G = EF \cap BC$$, $$T' = MN \cap AG$$. Vì $$G$$ là cực của $$AD$$ nên $$G, J$$ liên hợp; $$A, J$$ cũng liên hợp nên $$J$$ là cực của $$AG$$. Đường thẳng $$MN$$ qua $$J$$ cắt $$AG$$ tại $$T'$$ nên $$(MN; JT') = -1$$. Chiếu lên $$D$$ được $$D(MN; JT') = -1 = (CB; DG)$$, suy ra $$T', P, Q$$ thẳng hàng, tức $$T \equiv T' \in AG$$ cố định ($$d \equiv AG$$).
b) $$S$$ là cực của $$MN$$ qua $$J$$, nên $$S, J$$ liên hợp, tức $$S \in d$$ (đối cực của $$J$$).
c) $$T \in MN \implies S, T$$ liên hợp; $$T \in d \implies J, T$$ liên hợp, nên $$T$$ là cực của $$SJ$$. Vì $$K \in SJ$$ nên $$T, K$$ liên hợp; mặt khác $$D, K \in BC$$ cũng liên hợp (tiếp tuyến tại $$D$$ là $$BC$$). Vậy $$K$$ là cực của $$TD$$, suy ra $$IK \perp TD$$. $$\blacksquare$$

**Bài toán 5 (Mở rộng [8], ý tưởng Telv Cohl).** *Cho $$\triangle ABC$$ nội tiếp $$(O)$$, $$E \in CA, F \in AB$$. Đường đối trung qua $$A$$ cắt $$(AEF)$$ tại $$P$$. $$OP$$ cắt $$EF$$ tại $$D$$ và cắt $$(AEF)$$ tại $$Q \neq P$$. $$DA$$ cắt $$(O)$$ tại $$T \neq A$$; tiếp tuyến tại $$T$$ của $$(O)$$ cắt $$BC$$ tại $$S$$. Lấy $$R \in AD$$ sao cho $$OR \perp AQ$$. Chứng minh rằng $$RS \perp OR$$.*

**Chứng minh.** Gọi $$AQ$$ cắt $$OR, EF$$ tại $$U, V$$ và cắt $$(O)$$ tại $$W \neq A$$. Ta có $$(AP; EF) = -1$$ trên $$(AEF)$$ nên chùm $$Q(AP; EF) = -1$$. Chiếu lên $$EF$$ được $$(VD; EF) = -1$$, suy ra $$A(VD; EF) = -1$$, chiếu lên $$(O)$$ được $$(WT; BC) = -1$$. Nếu $$TW$$ cắt $$BC$$ tại $$K$$ thì $$(SK; BC) = -1$$ nên $$T, K$$ liên hợp với $$S$$ đối với $$(O)$$, tức $$TK$$ là đối cực của $$S$$, kéo theo $$SW$$ tiếp xúc $$(O)$$. Do đó $$T, W$$ thuộc đường tròn đường kính $$OS$$. Lại có $$\widehat{TWO} = 90^\circ - \widehat{TAW} = \widehat{TRO}$$ nên tứ giác $$RTOW$$ nội tiếp đường tròn đường kính $$OS$$, suy ra $$RS \perp OR$$. $$\blacksquare$$

**Bài toán 6 (Mở rộng IMO 1998 [9]).** *Cho đường tròn $$(I)$$ nội tiếp $$\triangle ABC$$ tiếp xúc $$AB, BC, CA$$ tại $$K, L, M$$. Đường thẳng $$MK, ML$$ cắt đường thẳng qua $$B$$ song song $$KL$$ tại $$Q, R$$. Đường tròn đường kính $$QR$$ cắt $$(I)$$ tại $$S, T$$. Chứng minh rằng $$ST$$ chia đôi đoạn $$KL$$.*

**Lời giải.** Gọi $$(D)$$ là đường tròn đường kính $$QR$$ (tâm $$D$$ là trung điểm $$QR$$). Ta có $$\triangle BLR \sim \triangle BQK \implies BQ \cdot BR = BK \cdot BL = BK^2$$. Tính $$2$$ lần phương tích của $$I$$ đối với $$(D)$$:

$$IR^2 + IQ^2 - RQ^2 = (BI^2 + BR^2) + (BI^2 + BQ^2) - (BR + BQ)^2 = 2(BI^2 - BR \cdot BQ) = 2(BI^2 - BK^2) = 2IK^2.$$

Điều đó chứng tỏ $$(D)$$ và $$(I)$$ trực giao, nên $$DS, DT$$ là tiếp tuyến của $$(I)$$, tức $$ST$$ là đối cực của $$D$$ đối với $$(I)$$. Mặt khác trung điểm $$J$$ của $$KL$$ là cực của đường thẳng qua $$B$$ vuông góc $$IB$$ (hoặc đường thẳng $$QR$$? Chú ý $$QR \parallel KL \perp IB$$, nên cực của $$QR$$ nằm trên $$IB$$; thực ra $$J$$ là cực của đường thẳng qua $$B$$ song song $$KL$$? Không: $$KL$$ là đối cực của $$B$$, nên mọi điểm trên $$QR$$ liên hợp... Kiểm tra: nếu $$J$$ là trung điểm $$KL$$ thì $$J \in IB$$ và $$B, J$$ nghịch đảo qua $$(I)$$, nên đường thẳng qua $$B$$ vuông góc $$IB$$ là đối cực của $$J$$; ở đây $$QR$$ đi qua $$B$$ và $$QR \parallel KL \perp IB$$ nên $$QR$$ chính là đường thẳng qua $$B$$ vuông góc $$IB$$!). Vậy $$QR$$ là đối cực của $$J$$; vì $$D \in QR$$ nên $$J, D$$ liên hợp, tức $$J \in ST$$. $$\blacksquare$$

**Bài toán 7 (Mở rộng Nga 2015 [10]).** *Cho $$\triangle ABC$$ có đường tròn nội tiếp $$(I)$$. $$P, Q \in BC$$ sao cho $$(BC; PQ) = -1$$. Kẻ các tiếp tuyến $$PM, QN$$ khác $$BC$$ tới $$(I)$$ ($$M, N \in (I)$$). Chứng minh rằng $$A, M, N$$ thẳng hàng.*

**Chứng minh.** Gọi $$(I)$$ tiếp xúc $$BC, CA, AB$$ tại $$D, E, F$$; gọi $$AP, AQ$$ cắt $$EF$$ tại $$S, T$$. Vì $$A(BC; PQ) = -1$$ nên $$(EF; ST) = -1$$, tức $$S, T$$ liên hợp với $$(I)$$. Lại có $$S, A$$ liên hợp nên $$S$$ là cực của $$AT$$; vì $$T, Q$$ liên hợp nên $$S, Q$$ liên hợp, suy ra $$S \in DN$$. Tương tự $$T \in DM$$. Chiếu chùm $$D(EF; ST) = -1$$ lên $$(I)$$ thu được tứ giác điều hòa $$EMFN$$ trên $$(I)$$, suy ra $$MN$$ đi qua cực $$A$$ của $$EF$$. $$\blacksquare$$

**Bài toán 8.** *Cho $$\triangle ABC$$ có đường tròn nội tiếp $$(I)$$. Lấy $$M, N, P$$ trên $$BC, CA, AB$$ sao cho $$AM, BN, CP$$ đồng quy. Kẻ các tiếp tuyến $$MX, NY, PZ$$ tới $$(I)$$ ($$X, Y, Z \in (I)$$). Chứng minh $$AX, BY, CZ$$ đồng quy.*

**Chứng minh.** Lấy $$M', N', P'$$ trên $$BC, CA, AB$$ sao cho $$(BC; MM') = (CA; NN') = (AB; PP') = -1$$. Do $$AM, BN, CP$$ đồng quy nên $$M', N', P'$$ thẳng hàng. Kẻ các tiếp tuyến $$M'X', N'Y', P'Z'$$ của $$(I)$$; theo Bài toán 7, $$AX', BY', CZ'$$ trùng với $$AX, BY, CZ$$. Mặt khác $$DX', EY', FZ'$$ có cực là $$M', N', P'$$ thẳng hàng nên chúng đồng quy. Áp dụng Định lý Steinbart (Định lý 6) suy ra $$AX', BY', CZ'$$ (tức $$AX, BY, CZ$$) đồng quy. $$\blacksquare$$

**Bài toán 9 ([11]).** *Cho $$\triangle ABC$$ và đường tròn nội tiếp $$(I)$$. $$K$$ là trực tâm $$\triangle IBC$$. Chứng minh rằng đường đối cực của $$K$$ đối với $$(I)$$ là đường trung bình ứng với đỉnh $$A$$ của $$\triangle ABC$$.*

**Lời giải 1.** Gọi $$Q, R$$ là hình chiếu của $$A$$ lên $$IB, IC$$ thì $$QR$$ là đường trung bình ứng với $$A$$ của $$\triangle ABC$$. Gọi $$(I)$$ tiếp xúc $$CA$$ tại $$S$$; $$BI$$ cắt $$CK$$ tại $$L$$. Các tứ giác $$ISLC$$ và $$IQSA$$ nội tiếp, nên $$\widehat{ISQ} = \widehat{IAQ} = \widehat{AIB} - 90^\circ = \widehat{ICA} = \widehat{ILS}$$. Vậy $$IQ \cdot IL = IS^2$$; mặt khác $$CK \perp IQ$$ tại $$L$$ nên $$CK$$ là đối cực của $$Q$$ đối với $$(I)$$, suy ra $$K, Q$$ liên hợp. Tương tự $$K, R$$ liên hợp, nên $$QR$$ là đối cực của $$K$$.

**Lời giải 2.** Gọi $$D, E, F$$ là tiếp điểm của $$(I)$$ trên $$BC, CA, AB$$; $$M = BI \cap DE$$, $$N = CI \cap DF$$. Dễ thấy $$MN$$ là đường trung bình ứng với $$A$$. Vì $$DF$$ là đối cực của $$B$$ nên $$B, N$$ liên hợp; lại có $$BK \perp IN$$ (tức $$BK$$ là đối cực của $$N$$) nên $$K, N$$ liên hợp. Tương tự $$K, M$$ liên hợp, nên $$MN$$ là đối cực của $$K$$. $$\blacksquare$$

**Bài toán 10 ([12]).** *Cho $$\triangle ABC$$ với phân giác $$BE, CF$$ cắt nhau tại $$I$$. Lấy $$M$$ sao cho $$IM \perp AB, AM \perp IC$$; lấy $$N$$ sao cho $$IN \perp AC, AN \perp IB$$. $$ME$$ cắt $$NF$$ tại $$P$$. Gọi $$K$$ là trực tâm $$\triangle IBC$$. Chứng minh rằng $$AK \perp IP$$.*

**Chứng minh.** Gọi $$(I)$$ tiếp xúc $$CA, AB$$ tại $$S, T$$; gọi $$AM, AN$$ lần lượt vuông góc $$IC, IB$$ tại $$R, Q$$. Năm điểm $$A, S, Q, T, R$$ nằm trên đường tròn đường kính $$AI$$. Áp dụng định lý Pascal cho lục giác nội tiếp $$(R, S, I, T, Q, A)$$ (hay bộ 6 điểm) suy ra $$ME, QR, ST$$ đồng quy. Tương tự $$NF, QR, ST$$ đồng quy, suy ra $$ME, NF, QR, ST$$ đồng quy tại $$P$$. Vì $$A$$ là cực của $$ST$$ và $$K$$ là cực của $$QR$$ (Bài toán 9) đối với $$(I)$$, nên $$P$$ là cực của $$AK$$, suy ra $$IP \perp AK$$. $$\blacksquare$$

**Bài toán 11.** *Cho $$\triangle ABC$$ nội tiếp? Có đường tròn nội tiếp $$(I)$$. $$D, E, F$$ là trung điểm $$BC, CA, AB$$. Đối cực của $$D$$ đối với $$(I)$$ cắt $$EF$$ tại $$X$$; tương tự có $$Y, Z$$. Chứng minh rằng $$X, Y, Z$$ thẳng hàng.*

**Chứng minh.** Các đối cực của $$D, E, F$$ đối với $$(I)$$ cắt nhau tạo thành $$\triangle HKL$$. Theo Bài toán 9, $$H, K, L$$ là trực tâm $$\triangle IBC, \triangle ICA, \triangle IAB$$. Gọi $$I_a, I_b, I_c$$ là các tâm bàng tiếp của $$\triangle ABC$$; khi đó $$H, K, L$$ đối xứng với $$I_a, I_b, I_c$$ qua $$D, E, F$$. Do $$\triangle I_aBC \sim \triangle I_aI_bI_c$$ nên $$I_aD$$ là đường đối trung của $$\triangle I_aI_bI_c$$, kéo theo $$DH, EK, FL$$ đồng quy tại điểm Lemoine $$M$$ của $$\triangle I_aI_bI_c$$ (điểm Mittenpunkt của $$\triangle ABC$$). Vì $$X$$ thuộc đối cực của $$D$$ và $$H$$ nên $$DH$$ là đối cực của $$X$$, do đó $$X, M$$ liên hợp. Tương tự $$Y, Z$$ cũng liên hợp với $$M$$. Vậy $$X, Y, Z$$ cùng nằm trên đối cực của $$M$$ đối với $$(I)$$. $$\blacksquare$$

*(Cũng có thể suy trực tiếp $$DH, EK, FL$$ đồng quy bằng Định lý Conway cho $$\triangle HKL$$ và $$(I)$$.)*

**Bài toán 12 ([14]).** *Cho $$\triangle ABC$$ có $$D, E, F$$ là trung điểm $$BC, CA, AB$$. Lấy $$L, M, N$$ trên $$EF, FD, DE$$ sao cho $$DL, EM, FN$$ là tiếp tuyến của đường tròn nội tiếp $$(I)$$. Chứng minh rằng $$L, M, N$$ thẳng hàng.*

**Bổ đề 1.** *Cho $$\triangle ABC$$ và đường tròn $$(O)$$ cắt các cạnh $$BC, CA, AB$$ tại các cặp điểm $$(A_1, A_2)$$, $$(B_1, B_2)$$, $$(C_1, C_2)$$. Khi đó $$AA_1, BB_1, CC_1$$ đồng quy khi và chỉ khi $$AA_2, BB_2, CC_2$$ đồng quy.*

**Chứng minh Bài toán 12.** Gọi $$(I)$$ tiếp xúc $$BC, CA, AB$$ tại $$X, Y, Z$$; $$DL, EM, FN$$ tiếp xúc $$(I)$$ tại $$U, V, W$$. Các đường thẳng $$XU, YV, ZW$$ cắt nhau tạo thành $$\triangle PQR$$? (Chính xác: đối cực của $$D, E, F$$ là $$EF$$? Không: theo Bài toán 9, $$P, Q, R$$ là cực của $$EF, FD, DE$$ đối với $$(I)$$, tức trực tâm $$\triangle IBC, \triangle ICA, \triangle IAB$$). Khi đó $$PX, QY, RZ$$ đồng quy tại $$I$$; áp dụng Bổ đề 1 cho $$\triangle PQR$$ và $$(I)$$ suy ra $$PU, QV, RW$$ đồng quy. Vì $$L$$ thuộc đối cực $$EF$$ của $$P$$ và đối cực $$DU$$ của $$U$$ nên $$PU$$ là đối cực của $$L$$. Tương tự $$QV, RW$$ là đối cực của $$M, N$$. Vì $$PU, QV, RW$$ đồng quy nên $$L, M, N$$ thẳng hàng. $$\blacksquare$$

**Bài toán 13 (Nguyễn Phạm Đạt [14], lời giải theo Luis González).** *Cho $$\triangle ABC$$ có đường tròn nội tiếp $$(I)$$. Lấy $$A_1, B_1, C_1$$ bất kỳ trên $$BC, CA, AB$$. $$A_2$$ là giao điểm của $$B_1C_1$$ với tiếp tuyến qua $$A_1$$ khác $$BC$$ của $$(I)$$; xác định tương tự $$B_2, C_2$$. Chứng minh rằng $$A_2, B_2, C_2$$ thẳng hàng khi và chỉ khi $$AA_1, BB_1, CC_1$$ đồng quy.*

**Chứng minh.** Gọi $$(I)$$ tiếp xúc $$BC, CA, AB$$ tại $$D, E, F$$; $$A_1A_2, B_1B_2, C_1C_2$$ tiếp xúc $$(I)$$ tại $$D', E', F'$$. Gọi $$A_0 = BC \cap B_1C_1$$, $$B_0 = CA \cap C_1A_1$$, $$C_0 = AB \cap A_1B_1$$. Xét cực đối cực với $$(I)$$: $$A_0, B_0, C_0$$ lần lượt là cực của $$B_1C_1, C_1A_1, A_1B_1$$; $$A_2, B_2, C_2$$ lần lượt là cực của $$A_0D', B_0E', C_0F'$$; và $$A_1, B_1, C_1$$? (cực của $$A_0D, B_0E, C_0F$$ chính là các giao điểm tương ứng). Chuỗi tương đương:
1. $$A_2, B_2, C_2$$ thẳng hàng
2. $$\iff A_0D', B_0E', C_0F'$$ đồng quy (Hệ quả 1.1)
3. $$\iff A_0D, B_0E, C_0F$$ đồng quy (Bổ đề 1 cho $$\triangle A_0B_0C_0$$ và $$(I)$$)
4. $$\iff A_0, B_0, C_0$$ thẳng hàng (Hệ quả 1.1)
5. $$\iff AA_1, BB_1, CC_1$$ đồng quy (Định lý Desargues cho $$\triangle ABC$$ và $$\triangle A_1B_1C_1$$). $$\blacksquare$$

**Bài toán 14 ([17]).** *Cho $$\triangle ABC$$ có tâm nội tiếp $$I$$, các trung tuyến $$AD, BE, CF$$ đồng quy tại $$G$$. Trên $$EF, FD, DE$$ lấy $$X, Y, Z$$ sao cho $$IX \perp IA, IY \perp IB, IZ \perp IC$$. Chứng minh rằng $$X, Y, Z$$ thẳng hàng trên một đường thẳng vuông góc với $$IG$$.*

**Chứng minh.** Xét đối với đường tròn nội tiếp $$(I)$$. Gọi $$H$$ là trực tâm $$\triangle IBC$$; theo Bài toán 9, $$H$$ là cực của $$EF$$, nên $$H, X$$ liên hợp và đối cực của $$X$$ đi qua $$H$$ và vuông góc $$IX$$. Gọi $$M$$ là tâm nội tiếp $$\triangle DEF$$ và $$K$$ là tâm bàng tiếp góc $$A$$ của $$\triangle ABC$$. Vì $$IK$$ là đường kính của $$(IBC)$$ nên $$K, H$$ đối xứng nhau qua $$D$$. Gọi $$J$$ đối xứng $$I$$ qua $$M$$. Do $$DM \parallel IA$$ nên theo tính chất đường trung bình hình thang, $$HJ \parallel IA \perp IX$$. Vậy đối cực của $$X$$ luôn đi qua $$J$$. Tương tự đối cực của $$Y, Z$$ cũng đi qua $$J$$, nên $$X, Y, Z$$ thẳng hàng trên đối cực của $$J$$ (vuông góc $$IJ$$). Dễ thấy $$I, G, M, J$$ thẳng hàng, nên đường thẳng qua $$X, Y, Z$$ vuông góc với $$IG$$. $$\blacksquare$$

**Bài toán 15 (Romanian Masters in Mathematics 2012 [15]).** *Cho $$\triangle ABC$$ có đường tròn nội tiếp $$(I)$$ và tâm ngoại tiếp $$O$$. Đường tròn $$(O_a)$$ qua $$B, C$$ tiếp xúc với $$(I)$$; tương tự định nghĩa $$(O_b), (O_c)$$. Chứng minh rằng tâm đẳng phương của $$(O_a), (O_b), (O_c)$$ thuộc đường thẳng $$OI$$.*

**Chứng minh (theo I. Bogdanov, F. Ivlev, P. Kozhevnikov).** Gọi $$(O_a), (O_b), (O_c)$$ tiếp xúc $$(I)$$ tại $$X, Y, Z$$. Tiếp tuyến tại $$X$$ của $$(I)$$ cắt $$BC$$ tại $$M$$; khi đó $$MX^2 = MB \cdot MC$$ nên $$M$$ thuộc trục đẳng phương $$\ell$$ của $$(O)$$ và $$(I)$$. Gọi $$K$$ là cực của $$\ell$$ đối với $$(I)$$ thì $$IK \perp \ell$$, suy ra $$K \in OI$$. Vì $$M \in \ell$$ nên $$K$$ thuộc đối cực $$DX$$ của $$M$$; tương tự $$K \in EY, FZ$$. Các tiếp tuyến tại $$Y, Z$$ của $$(I)$$ cắt nhau tại $$U$$ thì $$AU$$ là trục đẳng phương của $$(O_b), (O_c)$$. Gọi $$H = EF \cap YZ$$ thì $$H$$ thuộc đối cực của $$A$$ và $$U$$, nên $$AU$$ là đối cực của $$H$$. Lại có $$H \in \ell$$ (do tâm đẳng phương / hàng điều hòa) nên $$K \in AU$$. Tương tự $$K$$ nằm trên các trục đẳng phương còn lại, vậy $$K$$ là tâm đẳng phương của $$(O_a), (O_b), (O_c)$$ và $$K \in OI$$. $$\blacksquare$$

**Bài toán 16 (Romanian Masters in Mathematics 2013).** *Cho tứ giác $$ABCD$$ nội tiếp đường tròn $$\omega$$, có $$P = AB \cap CD$$, $$Q = AD \cap BC$$, $$R = AC \cap BD$$. $$M$$ là trung điểm $$PQ$$; $$MR$$ cắt $$\omega$$ tại $$K$$. Chứng minh rằng $$(KPQ)$$ tiếp xúc với $$\omega$$.*

**Chứng minh.** Gọi $$O$$ là tâm của $$\omega$$. Đường thẳng qua $$O$$ vuông góc $$MR$$ cắt $$PQ, MR$$ tại $$S, T$$. Theo định lý Brokard, $$R$$ là trực tâm $$\triangle OPQ$$. Vì $$M$$ là trung điểm $$PQ$$ và $$T$$ là hình chiếu của $$O$$ lên $$MR$$, nên $$T \in (OPQ)$$. Mặt khác $$PQ$$ là đối cực của $$R$$ đối với $$\omega$$ nên $$S, R$$ liên hợp; suy ra $$MR \perp OS$$ là đối cực của $$S$$, kéo theo $$SK$$ là tiếp tuyến của $$\omega$$. Ta có $$SK^2 = ST \cdot SO = SP \cdot SQ$$, nên $$SK$$ cũng là tiếp tuyến của $$(KPQ)$$. Vậy $$(KPQ)$$ tiếp xúc $$\omega$$ tại $$K$$. $$\blacksquare$$

**Bài toán 17.** *Cho $$\triangle ABC$$ nội tiếp $$(O)$$, đường tròn nội tiếp $$(I)$$ tiếp xúc $$BC, CA, AB$$ tại $$A_0, B_0, C_0$$. $$A_1$$ là điểm chính giữa cung $$BAC$$ của $$(O)$$. Lấy $$A_2 \in IA_1$$ sao cho $$A_0A_2 \parallel IA$$; lấy $$A_3 \in B_0C_0$$ sao cho $$A_2A_3 \perp IA_1$$. Định nghĩa tương tự $$B_3, C_3$$. Chứng minh rằng $$A_3, B_3, C_3$$ cùng nằm trên một đường thẳng vuông góc với $$OI$$.*

**Chứng minh.** $$IA_1$$ đi qua tiếp điểm $$X$$ của đường tròn $$A$$-mixtilinear với $$(O)$$. Đường thẳng qua $$I$$ vuông góc $$IA$$ cắt $$BC$$ tại $$A_4$$; khi đó $$XA_4$$ là phân giác ngoài $$\widehat{BXC}$$ nên $$XA_4 \perp XI$$. Xét cực đối cực với $$(I)$$: $$A_0A_2 \perp IA_4$$ là đối cực của $$A_4$$ nên $$A_2, A_4$$ liên hợp; do đó $$XA_4 \perp IA_2$$ là đối cực của $$A_2$$ nên $$X, A_2$$ liên hợp; tiếp theo $$A_2A_3 \perp IX$$ là đối cực của $$X$$ nên $$X, A_3$$ liên hợp. Vì $$A_3 \in B_0C_0$$ (đối cực của $$A$$) nên $$A, A_3$$ liên hợp. Suy ra $$AX$$ là đối cực của $$A_3$$ đối với $$(I)$$. Do $$AX$$ đi qua tâm vị tự ngoài $$S$$ của $$(O)$$ và $$(I)$$ nên $$A_3$$ liên hợp với $$S$$. Tương tự $$B_3, C_3$$ liên hợp với $$S$$. Vậy $$A_3, B_3, C_3$$ cùng nằm trên đối cực của $$S$$, đường thẳng này vuông góc với $$OI$$. $$\blacksquare$$

## 5. Một số bài toán luyện tập

**Bài toán 18.** Cho $$\triangle ABC$$ có đường tròn nội tiếp $$(I)$$. Gọi $$H, K, L$$ lần lượt là trực tâm $$\triangle IBC, \triangle ICA, \triangle IAB$$. Chứng minh rằng $$AH, BK, CL$$ lần lượt cắt $$BC, CA, AB$$ tại ba điểm thẳng hàng trên một đường thẳng tiếp xúc $$(I)$$.

**Bài toán 19.** Cho $$\triangle ABC$$ nhọn nội tiếp $$(O)$$ có các đường cao $$AD, BE, CF$$ cắt nhau tại $$H$$. $$M$$ là trung điểm $$BC$$; $$MH$$ cắt $$EF$$ tại $$N$$; tia $$ND$$ cắt $$(O)$$ tại $$P$$. Chứng minh rằng $$PA$$ là phân giác $$\widehat{EPF}$$.

**Bài toán 20.** Cho $$\triangle ABC$$ nhọn nội tiếp $$(O)$$, điểm $$P$$ nằm trong tam giác sao cho $$AP \perp BC$$. $$D, E, F$$ là hình chiếu của $$P$$ lên $$BC, CA, AB$$. $$(DEF)$$ cắt $$BC$$ tại $$M \neq D$$; $$MP$$ cắt $$EF$$ tại $$N$$; tia $$ND$$ cắt $$(O)$$ tại $$Q$$. Chứng minh rằng $$QA$$ là phân giác $$\widehat{EQF}$$.

**Bài toán 21.** Cho $$A, B, M$$ lần lượt là cực của các đường thẳng $$a, b, m$$ đối với đường tròn $$(O)$$. Chứng minh rằng:

$$\frac{d(M, a)}{d(M, b)} : \frac{d(A, m)}{d(B, m)} = \frac{d(O, a)}{d(O, b)} = \frac{d(B, a)}{d(A, b)},$$

trong đó $$d(X, \ell)$$ ký hiệu khoảng cách từ điểm $$X$$ tới đường thẳng $$\ell$$.

**Bài toán 22.** Cho $$\triangle ABC$$ nội tiếp $$(O)$$ và $$P$$ nằm trên phân giác $$\widehat{BAC}$$. $$E, F$$ là hình chiếu của $$P$$ lên $$CA, AB$$. $$OP$$ cắt $$EF$$ tại $$Q$$; $$S \in BC$$ sao cho $$SQ \perp OQ$$. Gọi $$AQ$$ cắt $$(O)$$ tại $$T \neq A$$. Chứng minh rằng $$ST$$ tiếp xúc $$(O)$$.

**Bài toán 23.** Cho $$\triangle ABC$$ có đường tròn nội tiếp $$(I)$$, điểm $$P$$ bất kỳ. $$PA, PB, PC$$ cắt $$BC, CA, AB$$ tại $$D, E, F$$. Trên $$EF, FD, DE$$ lấy $$X, Y, Z$$ sao cho $$DX, EY, FZ$$ tiếp xúc $$(I)$$. Chứng minh rằng $$X, Y, Z$$ thẳng hàng.

**Bài toán 24 (Telv Cohl).** Cho $$\triangle ABC$$ với $$P, Q$$ là hai điểm đẳng giác. $$H, K$$ là trực tâm của $$\triangle PBC, \triangle QBC$$. Chứng minh rằng trung điểm $$HK$$ là cực của đường trung bình ứng với $$A$$ của $$\triangle ABC$$ đối với đường tròn Pedal của $$P, Q$$.

**Bài toán 25.** Cho $$\triangle ABC$$ đường tròn nội tiếp $$(I)$$. Gọi $$H_a, H_b, H_c$$ là trực tâm các tam giác $$IBC, ICA, IAB$$. Đoạn $$IA$$ cắt $$(I)$$ tại $$A_1$$, tiếp tuyến tại $$A_1$$ của $$(I)$$ cắt $$H_bH_c$$ tại $$A_2$$. Tương tự có $$B_2, C_2$$. Chứng minh rằng $$A_2, B_2, C_2$$ thẳng hàng.

**Bài toán 26.** Cho $$\triangle ABC$$ nội tiếp $$(O)$$. Đường cao tại $$A, B, C$$ cắt $$(O)$$ tại $$A_0, B_0, C_0$$. Tiếp tuyến tại $$B_0, C_0$$ cắt nhau tại $$A_1$$; $$A_2$$ đối xứng $$A_0$$ qua $$O$$; $$A_1A_2$$ cắt $$(O)$$ tại $$A_3$$; $$A_0A_3$$ cắt tiếp tuyến tại $$A$$ của $$(O)$$ tại $$A_4$$. Tương tự có $$B_4, C_4$$. Chứng minh rằng $$A_4, B_4, C_4$$ thẳng hàng.

**Bài toán 27.** Cho $$I, K$$ là tâm nội tiếp và điểm Nagel của $$\triangle ABC$$. $$D, E, F$$ là tiếp điểm của $$(I)$$ với $$BC, CA, AB$$; $$M, N, P$$ là trung điểm $$BC, CA, AB$$. Các đường thẳng qua $$D, E, F$$ vuông góc với $$AK, BK, CK$$ cắt $$NP, PM, MN$$ tại $$X, Y, Z$$. Chứng minh rằng $$X, Y, Z$$ thẳng hàng trên đường thẳng vuông góc với $$IL$$, trong đó $$L$$ là điểm Lemoine của tam giác tạo bởi ba tâm bàng tiếp.

**Bài toán 28.** Cho tứ giác $$ABCD$$ ngoại tiếp $$(I)$$, tiếp điểm trên $$AB, BC, CD, DA$$ là $$M, N, P, Q$$. $$MP \cap NQ = K$$, $$AB \cap CD = E$$, $$BC \cap AD = F$$. Chứng minh rằng $$IK \perp EF$$.

**Bài toán 29 (Turkey TST 2009).** Cho tứ giác $$ABCD$$ ngoại tiếp $$(I; r)$$. Gọi $$E = AB \cap CD$$, $$F = AD \cap BC$$, $$G = AC \cap DB$$. $$K$$ là hình chiếu của $$I$$ lên $$EF$$. Chứng minh rằng $$IK \cdot IG = r^2$$.

**Bài toán 30 (Bài T12/445 - Toán học & Tuổi trẻ, 7/2014).** Cho tứ giác $$ABCD$$ ngoại tiếp $$(I)$$. Các cạnh $$AB, BC$$ tiếp xúc $$(I)$$ tại $$M, N$$. Gọi $$E = AC \cap MN$$, $$F = BC \cap DE$$. $$DM$$ cắt $$(I)$$ tại $$T \neq M$$. Chứng minh rằng $$FT$$ là tiếp tuyến của $$(I)$$.

**Bài toán 31 (VN TST 2003).** Cho $$\triangle ABC$$ nội tiếp $$(O)$$. $$A_0, B_0, C_0$$ là trung điểm các đường cao $$AH, BK, CL$$ của $$\triangle ABC$$. Đường tròn nội tiếp $$(I)$$ tiếp xúc $$BC, CA, AB$$ tại $$D, E, F$$. Chứng minh rằng $$A_0D, B_0E, C_0F$$ và $$OI$$ đồng quy.

## Tài liệu tham khảo

1. [http://www.cut-the-knot.org/Curriculum/Geometry/PolePolar.shtml](http://www.cut-the-knot.org/Curriculum/Geometry/PolePolar.shtml)
2. [http://mathworld.wolfram.com/Polar.html](http://mathworld.wolfram.com/Polar.html)
3. Nathan Altshiller-Court, *College Geometry: An Introduction to the Modern Geometry of the Triangle and the Circle*, Dover Publications, 2007.
4. [http://mathworld.wolfram.com/SalmonsTheorem.html](http://mathworld.wolfram.com/SalmonsTheorem.html)
5. [http://www.mit.edu/~alexrem/ProjectiveGeometry.pdf](http://www.mit.edu/~alexrem/ProjectiveGeometry.pdf)
6. [http://www.imomath.com/index.php?options=334&lmm=0](http://www.imomath.com/index.php?options=334&lmm=0)
7. [http://www.maths.gla.ac.uk/wws/cabripages/triangle/conics.htm](http://www.maths.gla.ac.uk/wws/cabripages/triangle/conics.htm)
8. [http://artofproblemsolving.com/community/c6t48f6h1213584](http://artofproblemsolving.com/community/c6t48f6h1213584)
9. [http://analgeomatica.blogspot.com/2015/07/nhat-ky-mot-chuyen-i.html](http://analgeomatica.blogspot.com/2015/07/nhat-ky-mot-chuyen-i.html)
10. [http://artofproblemsolving.com/community/c6t48f6h1211140](http://artofproblemsolving.com/community/c6t48f6h1211140)
11. [http://www.xtec.cat/~qcastell/ttw/ttweng/resultats/r276.html](http://www.xtec.cat/~qcastell/ttw/ttweng/resultats/r276.html)
12. [http://analgeomatica.blogspot.com/2016/02/moi-tuan-mot-bai-toan-tuan-2-thang-2.html](http://analgeomatica.blogspot.com/2016/02/moi-tuan-mot-bai-toan-tuan-2-thang-2.html)
13. [http://web.mit.edu/~darij/www/geometry2.html](http://web.mit.edu/~darij/www/geometry2.html)
14. [http://www.artofproblemsolving.com/community/c80019h307278/](http://www.artofproblemsolving.com/community/c80019h307278/)
15. I. Bogdanov, F. Ivlev, P. Kozhevnikov, *On circles touching the incircle*, Journal of Classical Geometry, Vol. 2 (2013), 43–52.
16. [http://www.artofproblemsolving.com/community/q1h612004p3639577](http://www.artofproblemsolving.com/community/q1h612004p3639577)
17. [http://www.artofproblemsolving.com/community/c6h260772](http://www.artofproblemsolving.com/community/c6h260772)
18. [http://www.artofproblemsolving.com/community/c6h328754](http://www.artofproblemsolving.com/community/c6h328754)
19. [http://artofproblemsolving.com/community/c6t48f6h1221797](http://artofproblemsolving.com/community/c6t48f6h1221797)
