---
layout: epsilon_article
issue_slug: "so-09"
slug: "11-diem-kosnita-va-mot-so-duong-thang-di-qua-no"
section: "Hình học"
title: "Điểm Kosnita và một số đường thẳng đi qua nó"
author: "Trịnh Huy Vũ"
pages: "75–91"
year: 2016
lang: vi
permalink: /epsilon/so-09/diem-kosnita-va-mot-so-duong-thang-di-qua-no/
---

**Tác giả:** Trịnh Huy Vũ *(Lớp 12 A1 Toán, trường THPT Chuyên KHTN, Hà Nội)*

Bài viết nêu ra định nghĩa và một số kết quả về điểm Kosnita. Đồng thời bài báo cũng sẽ đưa ra chứng minh thuần túy cho một số đường thẳng đi qua điểm Kosnita.

## 1. Định nghĩa

**Định nghĩa 2.** Điểm **Kosnita** $$K$$ của $$\triangle ABC$$ bất kì được xác định là điểm đồng quy của ba đường thẳng nối ba đỉnh $$A, B, C$$ tương ứng với tâm ngoại tiếp của $$\triangle OBC, \triangle OCA, \triangle OAB$$ với $$O$$ là tâm ngoại tiếp của $$\triangle ABC$$. Điểm **Kosnita** là **Kimberling center** $$X(54)$$ trong *Encyclopedia of Triangle Center (ETC)* [1].

![Hình 11.1: Điểm Kosnita](/public/epsilon/so-09/figures/fig11-01.svg)

## 2. Một số kết quả quen thuộc

Sau đây, tác giả sẽ trình bày ra một số kết quả quen thuộc về điểm **Kosnita** mà tác giả sẽ dùng trong bài viết.

**Kết quả 1.** $$\triangle ABC$$ có tâm đường tròn **Euler** $$N$$ và điểm **Kosnita** $$K$$. Khi đó, $$N$$ và $$K$$ đẳng giác trong $$\triangle ABC$$.

**Định nghĩa 3.** Cho tam giác $$ABC$$ với tâm nội tiếp $$I$$. Đường thẳng **Euler** của $$\triangle IBC, \triangle ICA, \triangle IAB, \triangle ABC$$ đồng quy tại một điểm. Điểm đồng quy đó được gọi là điểm **Schiffler** của $$\triangle ABC$$.

**Kết quả 2.** Gọi $$D, E, F$$ lần lượt là trung điểm của các cung nhỏ $$BC, CA, AB$$ của $$\triangle ABC$$. Khi đó, điểm **Kosnita** của $$\triangle DEF$$ cũng là điểm **Schiffler** của $$\triangle ABC$$.

**Chứng minh.** $$X$$ là trung điểm $$BC$$. Vẽ đường kính $$DJ$$. Lấy các điểm $$D', E', F'$$ lần lượt đối xứng $$D, E, F$$ qua $$BC, CA, AB$$. Gọi $$N, U, V, W$$ tương ứng là trung điểm của $$IO, ID', IE', IF'$$. Ta có các kết quả quen thuộc: $$D, E, F$$ tương ứng là tâm ngoại tiếp của các tam giác $$IBC, ICA, IAB$$; $$I, N$$ là trực tâm và tâm đường tròn **Euler** của $$\triangle DEF$$.

Ta có $$DI^2 = DB^2 = DC^2 = DX \cdot DJ$$ (theo hệ thức lượng trong tam giác vuông). Từ đó ta được $$DI^2 = DX \cdot DJ = 2DX \cdot DO = DD' \cdot DO$$. Suy ra $$\frac{DO}{DI} = \frac{DI}{DD'}$$. Do đó, $$\triangle DOI \sim \triangle DID'$$ (c.g.c). Mà hai tam giác này có hai trung tuyến tương ứng là $$DN$$ và $$DU$$, do vậy $$\angle NDI = \angle UDO$$. Nói cách khác, $$DN$$ và $$DU$$ đẳng giác trong $$\angle IDO$$. Mặt khác, do $$I, O$$ tương ứng là trực tâm và tâm ngoại tiếp của $$\triangle DEF$$ nên $$DI, DO$$ đẳng giác trong $$\angle EDF$$. Từ đó ta thu được $$DN$$ và $$DU$$ đẳng giác trong $$\angle EDF$$. Mặt khác ta lại có $$U$$ là tâm đường tròn **Euler** của $$\triangle IBC$$ nên $$DU$$ chính là đường thẳng **Euler** của $$\triangle IBC$$. Vậy $$DN$$ và đường thẳng **Euler** của $$\triangle IBC$$ đẳng giác trong $$\triangle DEF$$. Chứng minh tương tự ta cũng được $$EN$$, đường thẳng **Euler** của $$\triangle ICA$$ và $$FN$$, đường thẳng **Euler** của $$\triangle IAB$$ là hai cặp đường thẳng đẳng giác trong $$\triangle DEF$$. Do vậy điểm **Schiffler** $$S$$ đẳng giác với $$N$$ qua $$\triangle DEF$$. Theo **Kết quả 1**, điểm **Schiffler** $$S$$ của $$\triangle ABC$$ cũng là điểm **Kosnita** của $$\triangle DEF$$. $$\square$$

![Hình 11.2: Điểm Kosnita của DEF và điểm Schiffler của ABC trùng nhau](/public/epsilon/so-09/figures/fig11-02.svg)

**Nhận xét.** Kết quả 2 còn có cách chứng minh khác của **Telv Cohl** trong [4]. Từ kết quả này thu được hệ quả là điểm **Kosnita** của $$\triangle DEF$$ nằm trên đường thẳng **Euler** của $$\triangle ABC$$. Hơn nữa, dựa sự trùng nhau của điểm **Schiffler** và điểm **Kosnita** của $$\triangle ABC$$ và $$\triangle DEF$$, ta cũng thu được chứng minh của kết quả sau:

**Kết quả 3.** Gọi $$D, E, F$$ lần lượt là trung điểm của các cung nhỏ $$BC, CA, AB$$ của đường tròn $$(O)$$ ngoại tiếp $$\triangle ABC$$. $$H$$ là trực tâm của $$\triangle ABC$$ và $$K$$ là điểm **Kosnita** của $$\triangle DEF$$. Khi đó, $$\frac{OK}{OH} = \frac{R}{2r + 3R}$$ với $$R, r$$ tương ứng là bán kính của đường tròn ngoại tiếp và nội tiếp tam giác $$ABC$$.

![Hình 11.3: Tỉ số OK/OH](/public/epsilon/so-09/figures/fig11-03.svg)

Trước hết ta nêu ra một bổ đề quen thuộc, tác giả xin phép không nêu chứng minh của bổ đề này.

**Bổ đề 5.** Cho $$\triangle ABC$$ với trực tâm $$H$$, tâm ngoại tiếp $$O$$ và $$M$$ là trung điểm $$BC$$. Khi đó, $$AH = 2OM$$.

**Chứng minh.** $$L$$ là hình chiếu của $$I$$ lên $$AC$$. $$X$$ là trung điểm $$BC$$. Gọi $$H_a$$ là trực tâm của $$\triangle IBC$$. Do $$K$$ nằm trên đường thẳng **Euler** của $$\triangle IBC$$ nên $$K \in DH_a$$. Đặt $$DH_a$$ cắt $$AH$$ tại $$G$$. Do $$\triangle ALI \sim \triangle BXD$$ (g.g) nên $$\frac{DI}{AI} = \frac{DB}{AI} = \frac{XD}{IL} = \frac{XD}{r}$$. Từ đó áp dụng định lý Thales, ta suy ra $$\frac{IH_a}{AG} = \frac{DI}{DA} = \frac{XD}{XD + r}$$. Theo bổ đề thì $$\frac{2DX}{AG} = \frac{XD}{XD + r}$$. Do vậy, $$AG = 2(XD + r)$$, suy ra $$HG = AH + AG = 2OX + 2(XD + r) = 2(r + R)$$. Theo định lý Thales suy ra $$\frac{OK}{KH} = \frac{OD}{HG} = \frac{R}{2(r + R)}$$ hay $$\frac{OK}{OH} = \frac{R}{2r + 3R}$$. $$\square$$

## 3. Một số đường thẳng đi qua điểm Kosnita

Trong mục này tác giả sẽ phát biểu một số đường thẳng đi qua điểm Kosnita. Hầu hết các đường thẳng này đều đã được liệt kê trong ETC [1] nên tác giả chỉ phát biểu lại và đồng thời đưa ra những chứng minh thuần túy hình học cho chúng.

### 3.1. Đường thẳng đi qua ảnh nghịch đảo của trực tâm $$H$$ qua đường tròn ngoại tiếp $$(O)$$ và tâm của đường tròn Taylor ($$X(186)X(389)$$)

**Định nghĩa 4.** $$\triangle ABC$$ với $$A', B', C'$$ tương ứng là chân ba đường cao. $$A_B, A_C$$ lần lượt là hình chiếu của $$A'$$ trên $$AB, AC$$. Xác định các điểm $$B_C, B_A, C_A, C_B$$ tương tự. Khi đó, 6 điểm $$A_B, A_C, B_C, B_A, C_A, C_B$$ cùng nằm trên một đường tròn. Đường tròn này được gọi là đường tròn **Taylor** [5]. Tâm đường tròn **Taylor** trong ETC là **Kimberling center** $$X(389)$$ [1].

![Hình 11.4: Đường tròn Taylor](/public/epsilon/so-09/figures/fig11-04.svg)

**Chứng minh đường tròn Taylor.** Ta thực hiện phép biến đổi góc sau:

$$
\begin{aligned}
\angle AA_B A_C &= \angle AA' A_C \quad (A, A_B, A', A_C \text{ nằm trên đường tròn } (AA')) \\
&= \angle ACB \quad (\text{cùng phụ } \angle A'AC) \\
&= \angle AC'B' \quad (B, C, B', C' \text{ nằm trên đường tròn } (BC)) \\
&= \angle AC_A B_A \quad (B', C', B_A, C_A \text{ nằm trên đường tròn } (B'C'))
\end{aligned}
$$

Do vậy 4 điểm $$A_B, A_C, B_A, C_A$$ cùng thuộc một đường tròn. Chứng minh tương tự thì $$B_A B_C C_B A_B$$ và $$C_A C_B B_C A_C$$ đều là các tứ giác nội tiếp đường tròn. Giả sử ba đường tròn này không trùng nhau thì ta thấy $$B_C C_B, C_A A_C, A_B B_A$$ lần lượt là các trục đẳng phương của 2 trong bộ 3 đường tròn $$\{(A_B A_C B_A C_A); (B_A B_C C_B A_B); (C_A C_B B_C A_C)\}$$, tức là $$B_C C_B, C_A A_C, A_B B_A$$ phải đồng quy (mâu thuẫn). Do vậy, 3 đường tròn này trùng nhau và 6 điểm $$A_B, A_C, B_C, B_A, C_A, C_B$$ cùng thuộc 1 đường tròn. $$\square$$

Các chứng minh khác cho đường tròn Taylor tham khảo thêm trong [6], [7].

**Định nghĩa 5.** Cho $$\triangle ABC$$ với $$D, E, F$$ lần lượt là trung điểm của $$BC, CA, AB$$. Khi đó, tâm nội tiếp của $$\triangle DEF$$ được gọi là điểm **Spieker** của $$\triangle ABC$$.

Sau đây tác giả sẽ trình bày thêm một tính chất liên quan đến tâm đường tròn Taylor $$X(389)$$ và điểm Spieker.

**Bổ đề 6.** $$\triangle ABC$$ nhọn với $$A', B', C'$$ lần lượt là ba chân đường cao. Khi đó, tâm của đường tròn **Taylor** của $$\triangle ABC$$ là điểm **Spieker** của $$\triangle A'B'C'$$.

![Hình 11.5](/public/epsilon/so-09/figures/fig11-05.svg)

**Chứng minh.** $$S$$ là tâm đường tròn **Taylor** của $$\triangle ABC$$. Gọi $$D, E, F$$ lần lượt là trung điểm của $$B'C', C'A', A'B'$$. Trước hết ta chứng minh $$A_B A_C$$ đi qua $$E, F$$. Thật vậy, do $$E$$ là trung điểm của $$C'A'$$ nên $$\angle E A_B A' = \angle C' A' A_B = 90^\circ - \angle B C' A' = 90^\circ - \angle ACB = \angle A' A A_C = \angle A_C A_B A'$$. Do đó, $$E \in A_B A_C$$. Tương tự với $$F$$ suy ra $$A_B A_C$$ đi qua $$E, F$$. Chứng minh tương tự như trên ta được $$B_A B_C$$ đi qua $$F, D$$ và $$C_A C_B$$ đi qua $$D, E$$. Mặt khác dễ thấy $$B_A C_A \parallel C_B B_C$$ nên $$B_A C_A B_C C_B$$ là một hình thang cân, mà $$D = B_A B_C \cap C_A C_B$$ suy ra $$\triangle D B_C C_B$$ là tam giác cân và $$DS$$ là phân giác của $$\angle B_C D C_B \equiv \angle EDF$$. Tương tự, $$ES$$ là phân giác của $$\angle DEF$$. Vậy $$S$$ là tâm nội tiếp của $$\triangle DEF$$ và cũng là điểm **Spieker** của $$\triangle A'B'C'$$. $$\square$$

**Nhận xét.** Kết quả trên chỉ đúng khi $$\triangle ABC$$ là tam giác nhọn. Khi $$\triangle ABC$$ tù lần lượt tại $$A, B, C$$ thì tâm đường tròn **Taylor** của $$\triangle ABC$$ sẽ là tâm bàng tiếp tương ứng với các đỉnh $$D, E, F$$ của tam giác trung bình $$DEF$$ của $$\triangle A'B'C'$$.

Tác giả xin tiếp tục nêu thêm ra một kết quả nổi tiếng liên quan đến điểm Spieker:

**Bổ đề 7.** $$\triangle ABC$$ với tâm nội tiếp $$I$$, trọng tâm $$G$$ và điểm **Spieker** $$S_p$$ và điểm **Nagel** $$N_a$$. Khi đó, $$I, G, S_p, N_a$$ cùng nằm trên một đường thẳng và $$IN_a = 2IS_p = 3IG$$.

Đây là một định lý nổi tiếng, bạn đọc có thể tham khảo chứng minh của nó từ trang 7–12 trong [6].

**Định lý 1.** Cho $$\triangle ABC$$ với trực tâm $$H$$, đường tròn ngoại tiếp $$(O)$$ và $$\triangle DEF$$ là tam giác tạo bởi ba chân đường cao của $$\triangle ABC$$. $$S$$ là tâm đường tròn **Taylor** của $$\triangle ABC$$. $$H^*$$ là ảnh nghịch đảo của $$H$$ qua $$(O)$$. Khi đó, đường thẳng $$SH^*$$ đi qua điểm **Kosnita** $$K$$ của $$\triangle ABC$$.

![Hình 11.6: Định lý 3.1](/public/epsilon/so-09/figures/fig11-06.svg)

Trong đó, ảnh nghịch đảo $$H^*$$ của $$H$$ qua $$(O)$$ là **Kimberling center** $$X(186)$$ trong ETC [1]. Trong bài viết này tác giả sẽ nêu chứng minh của **định lý 1** trong trường hợp $$\triangle ABC$$ nhọn (các trường hợp còn lại chứng minh tương tự). Khi đó, tâm đường tròn **Taylor** chính là điểm **Spieker** của tam giác $$DEF$$. Do vậy, ta quy bài toán về việc chứng minh đường thẳng đi qua điểm **Spieker** của $$\triangle DEF$$ và ảnh nghịch đảo của $$H$$ qua $$(O)$$ đi qua điểm **Kosnita** $$K$$.

**Chứng minh định lý.** $$N$$ là tâm đường tròn **Euler** của $$\triangle ABC$$ và $$P$$ là trung điểm của $$NO$$. $$X, Y, Z, J, L, M$$ tương ứng là trung điểm của $$EF, FD, DE, HA, HB, HC$$. Dễ thấy $$H$$ là tâm nội tiếp của $$\triangle DEF$$ (kết quả nổi tiếng). Gọi $$H_o, G$$ lần lượt là trực tâm và trọng tâm của $$\triangle DEF$$. Ta được $$H_o, G, N$$ thẳng hàng trên đường thẳng **Euler** của $$\triangle DEF$$ và $$H, G, S$$ thẳng hàng, $$HG = 2GS$$. Gọi $$Q$$ là trung điểm của $$HK$$. $$r, R$$ lần lượt là bán kính đường tròn nội tiếp và ngoại tiếp của $$\triangle DEF$$.

Ta có $$OA^2 = OH \cdot OH^*$$ suy ra $$\frac{OH}{OH^*} = \left(\frac{AH}{AH^*}\right)^2 = \left(\frac{OH}{OA}\right)^2 = \frac{NH^2}{R^2}$$. Mặt khác, áp dụng công thức Euler và chú ý là $$H, N$$ lần lượt là tâm nội tiếp và tâm ngoại tiếp của $$\triangle DEF$$, thì $$NH^2 = R^2 - 2Rr = R(R - 2r)$$. Do đó, $$\frac{OH}{OH^*} = \frac{R - 2r}{R}$$. Vậy $$\frac{OP}{OH^*} = \frac{R - 2r}{4R}$$ hay $$\frac{PH^*}{OH^*} = \frac{3R + 2r}{4R}$$.

Xét phép vị tự tâm $$H$$ tỉ số $$\frac{1}{2}$$, $$A \mapsto J; B \mapsto L; C \mapsto M; K \mapsto Q$$, do đó $$Q$$ là điểm **Kosnita** của $$\triangle JLM$$. Mặt khác, ta có kết quả nổi tiếng $$J, L, M$$ lần lượt là trung điểm các cung $$EF, FD, DE$$ của đường tròn $$(DEF)$$. Theo kết quả 2.2, 2.3 thì $$Q$$ là điểm **Schiffler** của $$\triangle DEF$$, $$Q \in H_o N$$ và $$\frac{NQ}{NH_o} = \frac{R}{2r + 3R}$$. Suy ra $$\frac{NQ}{NG} = \frac{3R}{2r + 3R}$$. Mặt khác, theo định lý Thales ta có, $$OK = 2NQ$$ và $$SP = \frac{3NG}{2}$$. Do vậy,

$$
\frac{PS}{OK} = \frac{\frac{3NG}{2}}{2NQ} = \frac{3NG}{4NQ} = \frac{3}{4} \cdot \frac{2r + 3R}{3R} = \frac{2r + 3R}{4R}
$$

Vậy $$\frac{PH^*}{OH^*} = \frac{PS}{OK}$$. Suy ra $$\triangle PH^*S \sim \triangle OH^*K$$ (c.g.c) nên $$\angle PH^*S = \angle OH^*K$$. Vậy $$H^*, S, K$$ thẳng hàng. $$\square$$

### 3.2. Đường thẳng đi qua Trung điểm $$HG$$ và tâm đường tròn Euler của tam giác tạo bởi ba đường tiếp tuyến qua $$A, B, C$$ ($$X(156)X(381)$$)

**Định lý 2.** Cho $$\triangle ABC$$ với trực tâm $$H$$, trọng tâm $$G$$ và đường tròn ngoại tiếp $$(O)$$. Các tiếp tuyến tại $$A, B, C$$ của đường tròn $$(O)$$ cắt nhau tạo thành $$\triangle DEF$$. $$I$$ là trung điểm của $$HG$$. $$L$$ là tâm đường tròn **Euler** của $$\triangle DEF$$. Khi đó, $$IL$$ đi qua điểm **Kosnita** $$K$$ của $$\triangle ABC$$.

Trong đó, trung điểm $$I$$ của $$HG$$ là **Kimberling center** $$X(381)$$ của $$\triangle ABC$$, tâm đường tròn **Euler** $$L$$ của tam giác $$DEF$$ là **Kimberling center** $$X(156)$$ của $$\triangle ABC$$ trong ETC [1].

Để chứng minh **định lý 2**, tác giả xin phát biểu không chứng minh bổ đề quen thuộc sau:

**Bổ đề 8.** Cho $$\triangle ABC$$ với tâm ngoại tiếp $$O$$, đường tròn nội tiếp $$(I)$$. Tiếp điểm của $$(I)$$ với $$BC, CA, AB$$ tương ứng là $$D, E, F$$. $$H$$ là trực tâm $$\triangle DEF$$. $$R, r$$ lần lượt là bán kính của đường tròn ngoại tiếp và nội tiếp của $$\triangle ABC$$. Khi đó, $$OI$$ trùng với đường thẳng **Euler** $$IH$$ của $$\triangle DEF$$ và $$\frac{IH}{OI} = \frac{r}{R}$$.

**Chứng minh định lý.** Gọi $$H^*, O^*, S^*$$ lần lượt là trực tâm, tâm ngoại tiếp và điểm **Schiffler** của $$\triangle DEF$$. $$X, Y, Z$$ tương ứng là trung điểm các cung $$EF, FD, DE$$ của đường tròn $$(O^*)$$ ngoại tiếp $$\triangle DEF$$. Theo **kết quả 2** thì $$S^*$$ chính là điểm **Kosnita** của $$\triangle XYZ$$. Đặt $$R, R_*$$ lần lượt là bán kính đường tròn ngoại tiếp các tam giác $$ABC$$ và $$DEF$$.

Do cùng vuông góc với $$OD$$ nên $$BC \parallel YZ$$. Tương tự ta cũng có $$CA \parallel ZX; AB \parallel XY$$. Do đó $$\triangle ABC$$ và $$\triangle XYZ$$ vị tự nhau, mà $$O, O^*$$ tương ứng là tâm ngoại tiếp của $$\triangle ABC$$ và $$\triangle XYZ$$; $$K, S^*$$ tương ứng là điểm **Kosnita** của $$\triangle ABC$$ và $$\triangle XYZ$$. Từ đó suy ra $$OK \parallel O^*S^* \equiv O^*H^*$$ và $$\frac{OK}{O^*S^*} = \frac{OA}{O^*X} = \frac{R}{R_*}$$. Mặt khác, áp dụng **kết quả 3** suy ra $$\frac{O^*S^*}{O^*H^*} = \frac{R_*}{2R + 3R_*}$$ hay $$\frac{O^*S^*}{O^*L} = \frac{2R_*}{2R + 3R_*}$$. Vì vậy, ta được:

$$
\frac{OK}{O^*L} = \frac{OK}{O^*S^*} \cdot \frac{O^*S^*}{O^*L} = \frac{R}{R_*} \cdot \frac{2R_*}{2R + 3R_*} = \frac{2R}{2R + 3R_*}
$$

Mặt khác dễ thấy $$(O)$$ cũng chính là đường tròn nội tiếp của $$\triangle DEF$$. Theo bổ đề 8 thì $$OO^*$$ trùng với đường thẳng **Euler** của $$\triangle ABC$$, nói cách khác là $$O^* \in OH$$ và $$\frac{OH}{OO^*} = \frac{R}{R_*}$$. Mà $$I$$ là trung điểm của $$HG$$ nên $$HI = IG = GO$$ hay $$\frac{OI}{OH} = \frac{2}{3}$$. Do đó,

$$
\frac{OI}{OO^*} = \frac{OI}{OH} \cdot \frac{OH}{OO^*} = \frac{2}{3} \cdot \frac{R}{R_*} = \frac{2R}{3R_*} \implies \frac{IO}{IO^*} = \frac{2R}{2R + 3R_*}
$$

![Hình 11.7: Định lý 2](/public/epsilon/so-09/figures/fig11-07.svg)

Do vậy ta được $$\frac{IO}{IO^*} = \frac{OK}{O^*L}$$. Kết hợp với $$OK \parallel O^*L$$ suy ra $$\triangle IOK \sim \triangle IO^*L$$ (c.g.c), nên $$\widehat{OIK} = \widehat{O^*IL}$$. Từ đó ta được $$I, K, L$$ thẳng hàng. $$\square$$

### 3.3. Đường thẳng đi qua trực tâm $$H$$ và điểm Spieker của tam giác tạo bởi ba tiếp tuyến ($$X(4)X(6759)$$)

Để cho thuận tiện, tác giả sẽ sử dụng những ký hiệu đã dùng trong việc phát biểu và chứng minh **định lý 2** để phát biểu **định lý 3**.

**Định lý 3.** Gọi $$S_p$$ là điểm **Spieker** của $$\triangle DEF$$. Khi đó, đường thẳng $$HS_p$$ đi qua điểm **Kosnita** $$K$$ của $$\triangle ABC$$.

Điểm **Spieker** của tam giác tạo bởi ba tiếp tuyến là **Kimberling center** $$X(6759)$$ của $$\triangle ABC$$.

**Chứng minh định lý.** Gọi $$G^*$$ là trọng tâm của $$\triangle DEF$$. Ta có $$G^*$$ nằm trên $$H^*O^*$$ (đường thẳng **Euler** của tam giác $$DEF$$). Theo **bổ đề 7**, chú ý $$O$$ là tâm nội tiếp của $$\triangle DEF$$ và $$S_p$$ là điểm **Spieker** của $$\triangle DEF$$, suy ra $$O, G^*, S_p$$ thẳng hàng và $$OG^* = 2G^*S_p$$. Đặt $$IG^*$$ cắt $$OK$$ tại $$T$$. Từ phép chứng minh **định lý 2** ở trên thì ta được $$OK \parallel O^*L$$. Áp dụng định lý Thales, ta có $$\frac{OT}{O^*G^*} = \frac{IT}{IG^*} = \frac{TK}{G^*L}$$. Từ đó suy ra $$\frac{OT}{TK} = \frac{O^*G^*}{G^*L}$$. Mặt khác, do $$O^*G^* = G^*L$$ nên $$OT = 2TK$$. Từ đó $$\frac{OI}{IH} = \frac{OT}{TK} = \frac{OG^*}{G^*S_p} (= 2)$$. Theo định lý Thales đảo suy ra $$HK \parallel IT$$ và $$KS_p \parallel TG^*$$. Theo tiên đề Euclid thì $$H, K, S_p$$ thẳng hàng. $$\square$$

![Hình 11.8: Định lý 3](/public/epsilon/so-09/figures/fig11-08.svg)

**Nhận xét.** Kết quả về đường thẳng đi qua 3 điểm $$H, K, S_p$$ thực tế chỉ là một hệ quả của **định lý 2**. Hơn nữa, ta cũng thu được hệ quả:

**Hệ quả 4.** $$\frac{HK}{HS_p} = \frac{2R}{2R + 3R_*}$$

**Chứng minh.** Thật vậy, áp dụng định lý Thales cho $$IG^* \parallel HS_p$$ thì $$\frac{HK}{IT} = \frac{OH}{OI} = \frac{HS_p}{IG^*}$$. Từ đó suy ra $$\frac{HK}{HS_p} = \frac{IT}{IG^*} = \frac{IO}{IO^*} = \frac{2R}{2R + 3R_*}$$ (do $$OK \parallel O^*H^*$$). $$\square$$

### 3.4. Đường thẳng đi qua đẳng giác của điểm De Longchamps và đối xứng của điểm Exeter qua tâm ngoại tiếp $$O$$ ($$X(64)X(378)$$)

**Định nghĩa 6.** Cho $$\triangle ABC$$ với trực tâm $$H$$ và tâm ngoại tiếp $$O$$. Điểm **De Longchamps** của $$\triangle ABC$$ được xác định là điểm đối xứng của trực tâm $$H$$ qua tâm ngoại tiếp $$O$$ [8]. Điểm **de Longchamps** là **Kimberling center** $$X(20)$$ trong ETC [1].

**Bổ đề 9.** Cho $$\triangle ABC$$ nội tiếp đường tròn $$(O)$$. $$D$$ là trung điểm của $$BC$$ và $$H$$ là trực tâm của $$\triangle ABC$$. Tia $$DH$$ cắt $$(O)$$ tại $$J$$. $$J'$$ là một điểm trên đường tròn $$(O)$$ sao cho $$JJ' \parallel BC$$. Tiếp tuyến của $$(O)$$ tại $$B, C$$ cắt nhau tại $$T$$. Khi đó, $$\angle AJ'T = 90^\circ$$.

**Chứng minh bổ đề.** Dựng đường kính $$AE$$ của $$(O)$$. Đặt $$U = AH \cap (O)$$. Dễ thấy $$UE \parallel BC \parallel JJ'$$. Gọi $$BB', CC'$$ là các đường cao của $$\triangle ABC$$. Ta có kết quả nổi tiếng là $$AJ, BC, B'C'$$ đồng quy tại một điểm, gọi điểm đó là $$X$$. Ta cũng có $$A(BC, UX) = -1$$ (chùm cơ bản). Từ đó suy ra $$A(BC, UJ) = -1$$. Do vậy, tứ giác $$BJCU$$ là tứ giác điều hòa. Vì vậy $$J, U, T$$ là 3 điểm thẳng hàng. Mặt khác, do $$UE \parallel BC \parallel JJ'$$ nên bằng phép đối xứng qua trung trực $$BC$$, ta suy ra $$J', E, T$$ thẳng hàng. Do vậy $$\angle AJ'T = \angle AJ'E = 90^\circ$$. $$\square$$

![Hình 11.9: Bổ đề 9](/public/epsilon/so-09/figures/fig11-09.svg)

Từ bổ đề trên ta chứng minh được một tính chất liên quan đến đẳng giác của điểm **de Longchamps** dưới đây.

**Bổ đề 10.** Cho $$\triangle ABC$$ nội tiếp đường tròn $$(O)$$. Điểm **de Longchamps** $$L$$ và $$L'$$ là đẳng giác của $$L$$ trong $$\triangle ABC$$. Các tiếp tuyến tại $$A, B, C$$ của $$(O)$$ cắt nhau tạo thành $$\triangle DEF$$. Vẽ đường kính $$AA', BB', CC'$$ của $$(O)$$. Khi đó, $$DA' \parallel AL', EB' \parallel BL', FC' \parallel CL'$$. Hơn nữa, ta đã biết $$DA', EB', FC'$$ đồng quy tại điểm **Nagel** $$N_a$$ của $$\triangle DEF$$ (kết quả nổi tiếng), thì $$N_a$$ và $$L'$$ đối xứng nhau qua $$O$$.

**Chứng minh bổ đề.** Đặt $$A'H$$ cắt đường tròn ngoại tiếp $$(O)$$ lần thứ hai tại $$G$$. Lấy $$G' \in (O)$$ sao cho $$GG' \parallel BC$$. Theo **bổ đề 9** thì $$D, A', G'$$ thẳng hàng. Mặt khác, $$L$$ đối xứng $$H$$ qua $$O$$ nên $$AHA'L$$ là một hình bình hành. Suy ra $$A'L \parallel AH$$ và $$A'L \perp BC$$. Đặt $$A'L \cap (O) = J$$ ($$J \neq A'$$) thì $$\angle AJA' = 90^\circ$$, do đó $$AJ \parallel BC \parallel GG'$$. Suy ra $$\angle G'A'A = \angle HA'L = \angle HAL$$ (do $$AHA'L$$ là một hình bình hành). Mà $$L, L'$$ và $$H, O$$ là hai cặp đẳng giác trong $$\triangle ABC$$ nên $$\angle L'AO = \angle HAL$$. Do vậy $$\angle L'AO = \angle G'A'A$$. Suy ra $$AL' \parallel \overline{D, A', G'} \equiv DA'$$. Tương tự $$EB' \parallel BL', FC' \parallel CL'$$.

Gọi $$L^*$$ đối xứng $$L'$$ qua $$O$$. Ta được $$AL'A'L^*$$ là hình bình hành và $$A'L^* \parallel AL'$$. Từ đó suy ra $$L^* \in DA'$$. Tương tự $$L^* \in EB'$$ và $$L^* \in FC'$$. Vậy $$L^* = DA' \cap EB' \cap FC'$$ nên $$L^* \equiv N_a$$. Do đó, $$N_a$$ và $$L'$$ đối xứng nhau qua $$O$$. $$\square$$

**Định nghĩa 7.** Cho $$\triangle ABC$$ với đường tròn ngoại tiếp $$(O)$$. Các trung tuyến của tam giác $$ABC$$ cắt $$(O)$$ lần lượt tại $$X, Y, Z$$. Các tiếp tuyến của $$(O)$$ tại $$A, B, C$$ cắt nhau tạo thành tam giác $$DEF$$. Khi đó, $$DX, EY, FZ$$ đồng quy tại một điểm. Điểm đồng quy này được gọi là điểm **Exeter** của $$\triangle ABC$$ [9]. Điểm **Exeter** là **Kimberling center** $$X(22)$$ trong ETC [1].

**Bổ đề 11.** Cho $$\triangle ABC$$ nội tiếp đường tròn $$(O)$$. Đường tròn nội tiếp $$(I)$$ tiếp xúc $$BC, CA, AB$$ tại $$D, E, F$$ tương ứng. Các đường tròn **Mixtilinear** ứng với các đỉnh $$A, B, C$$ lần lượt tiếp xúc $$(O)$$ tại $$X, Y, Z$$. Ta có kết quả nổi tiếng $$AD, BE, CF$$ đồng quy tại điểm **Gergonne** $$G_e$$ của $$\triangle ABC$$ và $$AX, BY, CZ$$ đồng quy tại một điểm $$J$$ là đẳng giác của $$G_e$$ trong $$\triangle ABC$$. Hơn nữa, $$J$$ còn nằm trên $$OI$$ và $$\frac{JI}{JO} = \frac{r}{R}$$ với $$R, r$$ tương ứng là bán kính đường tròn $$(O)$$ và $$(I)$$.

![Hình 11.10: Bổ đề 10](/public/epsilon/so-09/figures/fig11-10.svg)

**Bình luận.** Bổ đề trên là một kết quả nổi tiếng nên tác giả xin phép không trình bày lại chứng minh. Dựa vào bổ đề này ta có thể chứng minh được tính chất quan trọng sau của điểm **Exeter**.

**Bổ đề 12.** Điểm **Exeter** $$E_x$$ nằm trên đường thẳng **Euler** của $$\triangle ABC$$. Hơn nữa, ta cũng có tỉ số $$\frac{E_x O}{E_x O^*} = \frac{R}{R_*}$$ với $$O, O^*$$ là tâm ngoại tiếp của $$\triangle ABC, \triangle DEF$$ và $$R, R_*$$ là bán kính của đường tròn ngoại tiếp $$\triangle ABC$$ và $$\triangle DEF$$.

**Chứng minh bổ đề.** Gọi $$H$$ là trực tâm của $$\triangle ABC$$. $$M$$ là trung điểm $$BC$$ và $$X = AM \cap (O)$$. Ta có các tứ giác $$BOCD$$ và $$ABXC$$ nội tiếp nên $$MO \cdot MD = MB \cdot MC = MA \cdot MX$$. Do đó, tứ giác $$AOXD$$ là tứ giác nội tiếp. Vậy $$\angle XDO = \angle XAO = \angle AXO = \angle ADO$$ hay $$DO$$ là phân giác của $$\angle ADX$$. Suy ra $$DA$$ và $$DX \equiv DE_x$$ là 2 đường đẳng giác trong $$\angle EDF$$. Tương tự $$EB$$ và $$EE_x$$; $$FC$$ và $$FE_x$$ là các cặp 2 đường đẳng giác trong $$\triangle DEF$$. Vậy $$E_x$$ là đẳng giác của điểm **Gergonne** $$G_e$$ (của $$\triangle DEF$$) trong $$\triangle DEF$$. Theo **bổ đề 11** thì $$E_x$$ nằm trên đường thẳng $$OO^*$$, đường thẳng này đồng thời cũng là đường thẳng **Euler** của $$\triangle ABC$$, và $$\frac{E_x O}{E_x O^*} = \frac{R}{R_*}$$. $$\square$$

**Định lý 5.** Cho $$\triangle ABC$$ với điểm **De Longchamps** $$L$$ và điểm **Exeter** $$E_x$$. $$L^*$$ là điểm đẳng giác của $$L$$ trong $$\triangle ABC$$. $$E_x'$$ đối xứng với $$E_x$$ qua $$O$$. Khi đó, $$L^*E_x'$$ đi qua điểm **Kosnita** của $$\triangle ABC$$.

**Chứng minh định lý.** Gọi $$H$$ là trực tâm của $$\triangle ABC$$. $$O'$$ đối xứng $$O$$ qua $$L$$. Các tiếp tuyến tại $$A, B, C$$ của $$(O)$$ cắt nhau tạo thành tam giác $$DEF$$. $$S_p, N_a$$ lần lượt là điểm **Spieker** và điểm **Nagel** của $$\triangle DEF$$. $$O^*$$ là tâm ngoại tiếp của $$\triangle DEF$$. $$R, R_*$$ lần lượt là bán kính đường tròn ngoại tiếp của $$\triangle ABC$$ và $$\triangle DEF$$.

Theo **bổ đề 12** thì $$\frac{E_x O}{E_x O^*} = \frac{R}{R_*}$$ hay $$\frac{OE_x}{OO^*} = \frac{R}{R + R_*}$$. Mặt khác, lại theo **bổ đề 8**, thì $$O^* \in OH$$ và $$\frac{HO}{OO^*} = \frac{R}{R_*}$$. Từ đó suy ra $$\frac{OE_x'}{HO} = \frac{OE_x}{HO} = \frac{OE_x}{OO^*} \cdot \frac{OO^*}{HO} = \frac{R}{R + R_*} \cdot \frac{R_*}{R} = \frac{R_*}{R + R_*}$$. Do vậy,

![Hình 11.11: Bổ đề 12](/public/epsilon/so-09/figures/fig11-11.svg)

![Hình 11.12: Định lý 5](/public/epsilon/so-09/figures/fig11-12.svg)

$$\frac{HE_x'}{HO} = \frac{R}{R + R_*}$$, mà $$HO' = 3HO$$ nên ta được

$$
\frac{HE_x'}{HO'} = \frac{R}{3(R + R_*)} \implies \frac{HE_x'}{E_x'O'} = \frac{R}{2R + 3R_*} \quad (1)
$$

Chú ý rằng $$O, S_p, N_a$$ lần lượt là tâm nội tiếp, điểm **Spieker** và điểm **Nagel** của $$\triangle DEF$$ nên ta được $$S_p$$ là trung điểm $$ON_a$$ (xem **bổ đề 7**). Kết hợp với $$L^*$$ đối xứng $$N_a$$ qua $$O$$, nên ta có $$OL^* = ON_a = 2OS_p$$. Từ đó theo định lý Thales, do $$\frac{HO}{OO'} = \frac{OS_p}{OL^*} \left(= \frac{1}{2}\right)$$ nên ta được $$HK \parallel L^*O'$$ và $$L^*O' = 2HS_p$$. Mặt khác, ta lại có $$\frac{HK}{HS_p} = \frac{2R}{2R + 3R_*}$$ (**hệ quả 4**). Suy ra, $$\frac{HK}{L^*O'} = \frac{HK}{2HS_p} = \frac{R}{2R + 3R_*}$$ (2).

Từ (1) và (2) suy ra $$\frac{HE_x'}{E_x'O'} = \frac{HK}{L^*O'}$$. Mà $$\angle KHE_x' = \angle L^*O'E_x'$$ (do $$HK \parallel L^*O'$$). Do đó, $$\triangle HKE_x' \sim \triangle OL^*E_x'$$. Suy ra $$\angle HE_x'K = \angle O'E_x'L^* = 180^\circ - \angle HE_x'L^*$$ hay $$\angle KE_x'L^* = \angle HE_x'K + \angle HE_x'L^* = 180^\circ$$. Do vậy, $$L^*, E_x', K$$ thẳng hàng. $$\square$$

### 3.5. Đường thẳng đi qua trực tâm tam giác Pedal của $$K$$ và tâm ngoại tiếp $$O$$

![Hình 11.13: Định lý 6](/public/epsilon/so-09/figures/fig11-13.svg)

**Định lý 6.** Cho tam giác $$ABC$$ với điểm **Kosnita** $$K$$ và tâm ngoại tiếp $$O$$. $$H$$ là trực tâm tam giác pedal của $$K$$ ứng với tam giác $$ABC$$. Khi đó, đường thẳng $$OH$$ đi qua điểm **Kosnita** $$K$$.

Định lý trên đã được tác giả đề xuất trên diễn đàn AoPS trong [2]. Để chứng minh **định lý 6**, ta cần có một bổ đề:

**Bổ đề 13.** Cho $$\triangle ABC$$ với $$P$$ là một điểm bất kỳ. Các đường thẳng qua $$P$$ lần lượt vuông góc với $$AP, BP, CP$$ cắt $$BC, CA, AB$$ tương ứng tại $$X, Y, Z$$. Khi đó, $$X, Y, Z$$ thẳng hàng.

Đây là một kết quả nổi tiếng nên tác giả sẽ không trình bày phép chứng minh.

Trở lại chứng minh định lý. Ta gọi $$N$$ là tâm đường tròn **Euler** của $$\triangle ABC$$. Các đường thẳng qua $$N$$ lần lượt vuông góc với $$AN, BN, CN$$ cắt $$BC, CA, AB$$ tương ứng tại $$X, Y, Z$$. Theo bổ đề 13 thì $$X, Y, Z$$ cùng nằm trên một đường thẳng. Sau đây, để chứng minh định lý, tác giả sẽ chia ra chứng minh hai bài toán nhỏ sau đây:

**Bài toán 1.** $$OK \perp \overline{X, Y, Z}$$.

![Hình 11.14: Bài toán 1](/public/epsilon/so-09/figures/fig11-14.svg)

**Chứng minh.** Gọi $$P, Q, R, L$$ lần lượt là trung điểm $$BC, CA, AB, OA$$. $$I, O_a$$ tương ứng là tâm ngoại tiếp của $$\triangle ANL$$ và $$\triangle OBC$$. Khi đó, ta có $$N, L$$ là tâm ngoại tiếp của $$\triangle PQR$$ và $$\triangle ARQ$$. Mà $$A, P$$ đối xứng nhau qua trung điểm $$QR$$ nên $$L, N$$ cũng đối xứng qua trung điểm $$QR$$. Mặt khác, $$LN$$ lại trung trực của $$QR$$. Suy ra $$L, N$$ đối xứng qua $$QR$$, nói cách khác, $$QR$$ là trung trực của $$LN$$. Từ đó suy ra $$I \in QR$$.

Lấy $$X'$$ đối xứng $$A$$ qua $$I$$ thì $$X' \in BC$$ và $$AX'$$ là đường kính của $$(ANL)$$. Suy ra $$\angle ANX' = \angle ALX' = 90^\circ$$. Từ đó ta được $$NX' \perp AN, X'L \perp AO$$ và $$X' \equiv X$$. Do đó, $$XL \perp AO$$ nên $$X$$ thuộc trung trực của $$AO$$.

Xét phép nghịch đảo $$\mathbf{I}$$ qua đường tròn $$(O)$$. Gọi $$X^*, Y^*, Z^*$$ lần lượt là ảnh của $$X, Y, Z$$ qua phép nghịch đảo $$\mathbf{I}$$. Do $$X$$ là giao điểm của trung trực $$AO$$ với $$BC$$ nên $$X^*$$ sẽ là giao điểm của đường tròn $$(A, AO)$$ với đường tròn $$(OBC)$$. Từ đó suy ra $$AO_a$$ là trung trực của $$OX^*$$. Mà $$K \in AO_a$$ nên $$KO = KX^*$$. Chứng minh tương tự suy ra $$KO = KX^* = KY^* = KZ^*$$ hay $$K$$ chính là tâm ngoại tiếp của $$\triangle X^*Y^*Z^*$$. Theo tính chất của phép nghịch đảo ta suy ra $$OK \perp \overline{X, Y, Z}$$. $$\square$$

**Bài toán 2.** $$HK \perp \overline{X, Y, Z}$$

![Hình 11.15: Bài toán 2](/public/epsilon/so-09/figures/fig11-15.svg)

**Chứng minh.** Theo **kết quả 1** thì $$N, K$$ là hai điểm đẳng giác trong $$\triangle ABC$$. Do đó, ta có $$AN \perp EF, BN \perp FD, CN \perp DE$$. Suy ra $$NY \parallel FD \perp HE, NZ \parallel DE \perp HF$$. Xét $$\triangle KEF$$ và $$\triangle NYZ$$ có $$NA \perp EF, YE \perp KE, ZF \perp KF$$ và $$NA, YE, ZF$$ đồng quy tại $$A$$. Từ đó suy ra $$\triangle KEF$$ và $$\triangle NYZ$$ trực giao. Vậy các đường thẳng qua $$K, E, F$$ lần lượt vuông góc với $$YZ, NY, NZ$$ đồng quy. Mà $$EH \perp NY$$ và $$FH \perp NZ$$. Từ đó ta được $$KH \perp YZ$$. $$\square$$

Ta đã giải quyết xong hai bài toán nhỏ, áp dụng chúng ta suy ra $$H, K, O$$ thẳng hàng trên một đường thẳng vuông góc với $$\overline{X, Y, Z}$$. **Định lý 6** đã được chứng minh xong. $$\square$$

**Nhận xét.** Cả hai bài toán nhỏ ở trên ngoài các chứng minh trên vẫn còn có các cách tiếp cận và chứng minh khác trong [2] và [3]. Cũng trong [2], **Telv Cohl** đã phát biểu và chứng minh thêm một tính chất liên quan đến **định lý 6** như sau:

**Định lý 7.** $$\overline{HO} = 3\overline{HK}$$

Tác giả xin dẫn lại chứng minh của **Telv Cohl** cho **định lý 7** trong [2] dưới đây:

**Chứng minh định lý 7.** Gọi $$T$$ là trực tâm của $$\triangle ABC$$. $$K_a, H_a$$ lần lượt là tâm ngoại tiếp và trực tâm của $$\triangle AEF$$ (Xác định các điểm $$K_b, K_c, H_b, H_c$$ tương tự). Đặt $$J \equiv AN \cap \odot(ABC)$$ và $$K_a^*, O_A$$ đối xứng của $$K_a, O$$ qua $$EF, BC$$. Từ $$\angle JBC = \angle NAC = \angle BAK = \angle FEK$$

![Hình 11.16: Định lý 7](/public/epsilon/so-09/figures/fig11-16.svg)

và $$\angle JCB = \angle NAB = \angle CAK = \angle EFK$$, ta được $$\triangle JBC \overset{\sim}{-} \triangle KEF$$, do đó kết hợp với $$\angle CO_A B = \angle BOC = 2\angle BAC = \angle FK_a E = \angle EK_a^* F$$ (chú ý rằng $$O_A B = O_A C$$ và $$K_a^* E = K_a^* F$$) $$\implies \triangle JBC \cup O_A \overset{\sim}{-} \triangle KEF \cup K_a^*$$, do vậy $$\angle EKK_a^* = \angle O_A JB = \angle ACB = \angle EKD \implies K_a^* \in DK$$. Vì $$H_a$$ đối xứng $$K$$ qua trung điểm $$EF$$, nên $$KK_a^* H_a K_a$$ là một hình bình hành, do đó từ $$KK_a^* \perp BC$$ ta suy ra $$K_a H_a \perp BC \implies K_a H_a$$ đi qua trung điểm $$M$$ của $$KT$$ (vì $$K_a$$ là trung điểm của $$KA$$). Tương tự, ta chứng minh được $$K_b H_b \perp CA, K_c H_c \perp AB$$ và $$M \in K_b H_b, M \in K_c H_c$$.

Vì $$H_a, H_b, H_c$$ tương ứng là đối xứng của $$K$$ qua trung điểm $$EF, FD, DE$$, nên $$\triangle DEF$$ và $$\triangle H_a H_b H_c$$ bằng nhau (và vị tự), do vậy kết hợp với $$H_a M \parallel DK, H_b M \parallel EK, H_c M \parallel FK \implies \triangle DEF \cup K$$, và $$\triangle H_a H_b H_c \cup M$$ bằng nhau (và vị tự).

Gọi $$P, Q$$ là tâm đường tròn **Euler** và tâm ngoại tiếp của $$\triangle DEF$$. Gọi $$Q_a$$ là đối xứng của $$Q$$ qua $$EF$$ và $$D^*$$ là đối xứng của $$D$$ qua $$K$$. Từ $$KD^* \overset{\parallel}{=} DK \overset{\parallel}{=} MH_a \implies H_a MKD^*$$ là một hình bình hành, nên $$D^*$$ đối xứng $$M$$ qua trung điểm của $$EF$$, do đó $$P$$ là trung điểm của $$DQ_a \implies 2PK \overset{\parallel}{=} Q_a D^* \overset{\parallel}{=} QM$$. Mà $$M, Q$$ là trung điểm của $$KT, KN$$, ta suy ra $$2MQ \overset{\parallel}{=} TN \implies 4PK \overset{\parallel}{=} 2MQ \overset{\parallel}{=} TN$$, do vậy nếu $$L \equiv HP \cap OT$$ ta được $$PK \overset{\parallel}{=} NL \implies 3PK \overset{\parallel}{=} LO$$ (vì $$NO = NT$$) $$\implies \overline{HO} : \overline{HK} = \overline{LO} : \overline{PK} = 3 : 1$$. $$\square$$

## Tài liệu tham khảo

1. C. Kimberling, *Encyclopedia of Triangle Center, Part 1*, <http://faculty.evansville.edu/ck6/encyclopedia/ETC.html>
2. *HK passes through the circumcenter*, <http://www.artofproblemsolving.com/community/c6h1125044>
3. *Geometry Problem (23)*, <http://www.artofproblemsolving.com/community/c6h373509>
4. *Euler Lines Reflected*, <http://www.artofproblemsolving.com/community/c6h610293>
5. *Taylor Circle*, <http://mathworld.wolfram.com/TaylorCircle.html>
6. Honsberger, R., *Episodes in Nineteenth and Twentieth Century Euclidean Geometry*; Washington, DC: Math. Assoc. Amer., 1995
7. *The Taylor Circle*, <http://www.cut-the-knot.org/triangle/Taylor.shtml>
8. *De Longchamps point*, <http://mathworld.wolfram.com/deLongchampsPoint.html>
9. *Exeter point*, <http://mathworld.wolfram.com/ExeterPoint.html>
