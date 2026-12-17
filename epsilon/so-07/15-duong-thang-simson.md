---
layout: epsilon_article
issue_slug: "so-07"
slug: "15-duong-thang-simson"
section: "Hình học"
title: "Đường thẳng Simson"
author: "Ngô Quang Dương"
pages: "153–170"
year: 2016
lang: vi
permalink: /epsilon/so-07/duong-thang-simson/
---

**Ngô Quang Dương** *(THPT chuyên KHTN, Hà Nội)*

Bài viết này như một tài liệu tổng kết khá đầy đủ về đường thẳng Simson.

---

## 1. Giới thiệu

### 1.1. Lời nói đầu

Bài viết này như một tài liệu tổng kết khá đầy đủ về đường thẳng Simson, gọi như vậy là bởi bài viết góp nhặt lại những kết quả quen thuộc và từ những bài viết khác, đúc kết thành tài liệu. Bài viết này hướng tới các bạn học sinh, các giáo viên, những người yêu thích hình học. Chỉ với việc biết những khái niệm và công cụ cơ bản, quen thuộc, bạn đọc có thể hiểu hết được nội dung chi tiết của bài viết. Phần lớn các định lý trong đây là sơ cấp, chỉ có riêng phần cuối, nói về tam giác cong thì tác giả cũng đã cố gắng diễn đạt, trình bày để bạn đọc có thể dễ dàng hiểu được, và không thấy ngại khi đọc về một đường cong bậc cao này.

### 1.2. Kí hiệu trong bài viết

Bài viết sử dụng các khái niệm, công cụ được kí hiệu như trong bảng sau:

| Kí hiệu | Nghĩa |
| :--- | :--- |
| $$(a; b)$$ | Góc định hướng giữa hai đường thẳng $$a, b \pmod{\pi}$$ |
| $$\angle(a; b)$$ | Góc không tù giữa $$a, b$$ |
| $$(A_1A_2\dots A_n)$$ | Đường tròn ngoại tiếp $$A_1A_2\dots A_n$$ |
| $$M_{XY}$$ | Trung điểm $$XY$$ |
| $$\mathcal{H}_O^k$$ | Phép vị tự tâm $$O$$, tỉ số $$k$$ |

### 1.3. Đường thẳng Simson

**Định lý 1.** *$$P$$ nằm trên đường tròn ngoại tiếp $$\triangle ABC$$. Khi đó hình chiếu vuông góc của $$P$$ lên $$BC, CA, AB$$ thẳng hàng.*

Đường thẳng đi qua ba hình chiếu đó của $$P$$ được gọi là **đường thẳng Simson** của $$P$$ với $$\triangle ABC$$.

Khái niệm này được đặt theo tên Robert Simson [1], giáo sư toán đại học Glasgow, Scotland. Nhưng thực ra đường thẳng này lần đầu được công bố bởi William Wallace vào năm 1797 nên đôi khi được gọi là đường thẳng Wallace-Simson. Đường thẳng Simson có mối liên hệ với nhiều khái niệm và các kết quả hình học khác và bản thân nó có rất nhiều mở rộng, phát triển.

![Hình 1. Đường thẳng Simson](/public/epsilon/so-07/figures/fig15-01.svg)

*Chứng minh.* Chứng minh chỉ đơn giản bằng biến đổi góc:

$$(DE, DF) = (DE, DP) + (DP, DF) = (CE, CP) + (BP, BF) = (CA, CP) - (BA, BP) = 0.$$

Do đó $$D, E, F$$ thẳng hàng. $$\square$$

Từ chứng minh trên, ta còn thu được rằng $$D, E, F$$ thẳng hàng khi và chỉ khi $$P$$ nằm trên đường tròn ngoại tiếp $$\triangle ABC$$.

**Định lý 2.** *Sau đây là các trường hợp đặc biệt của đường thẳng Simson:*
1. *Đường thẳng Simson của $$A$$ là đường cao từ $$A$$ của $$\triangle ABC$$.*
2. *Đường thẳng Simson của điểm đối xứng với $$A$$ qua tâm ngoại tiếp là cạnh $$BC$$.*

---

## 2. Tính chất

### 2.1. Các tính chất kinh điển

**Định lý 3.** *$$PD, PE, PF$$ cắt $$(ABC)$$ tại $$A_1, B_1, C_1$$. Thì $$AA_1, BB_1, CC_1$$ song song với đường thẳng Simson của $$P$$ với $$\triangle ABC$$.*

![Hình 2](/public/epsilon/so-07/figures/fig15-02.svg)

*Chứng minh.*

$$(AA_1, DE) = (AA_1, AC) + (EC, ED) = (PA_1, PC) + (PC, PD) = 0.$$

Vậy $$AA_1 \parallel \overline{D, E, F}$$. $$\square$$

**Định lý 4.** *$$P, P'$$ là hai điểm trên $$(ABC)$$ thì góc giữa đường thẳng Simson của $$P$$ và $$P'$$ bằng nửa số đo cung $$PP'$$.*

*Chứng minh.* Gọi $$D', E', F'$$ là hình chiếu vuông góc của $$P'$$ lên $$BC, CA, AB$$.

![Hình 3](/public/epsilon/so-07/figures/fig15-03.svg)

$$(DE, D'F') = (DE, DP) + (D'P', D'F') = (CE, CP) + (BP', BF') = (CA, CP) + (CP', CA) = (CP', CP).$$

$$(CP', CP)$$ chính bằng nửa số đo cung $$PP'$$. $$\square$$

**Định lý 5.** *$$H$$ là trực tâm $$\triangle ABC$$. Khi đó đường thẳng Simson của $$P$$ với $$\triangle ABC$$ chia đôi đoạn $$HP$$.*

*Chứng minh.* Gọi $$D', E', F'$$ là đối xứng của $$P$$ qua $$BC, CA, AB$$ rồi chỉ ra $$H, D', E', F'$$ thẳng hàng. Vậy, chỉ cần chứng minh $$H, E', F'$$ thẳng hàng là đủ.

Ta có $$(HA, HC) = (BC, BA) = (PC, PA) = (E'A, E'C)$$ nên $$H, E', C, A$$ đồng viên. Tương tự ta cũng có $$H, F', A, B$$ đồng viên.

![Hình 4](/public/epsilon/so-07/figures/fig15-04.svg)

$$(HE', HF') = (HE', HA) + (HA, HF') = (CE', CA) + (BA, BF') = (CA, CP) + (BP, BA) = 0.$$

Vị tự tâm $$P$$, tỉ số $$1/2$$ thì ta thu được đường thẳng Simson chia đôi đoạn $$HP$$. $$\square$$

**Định lý 6.** *$$P'P$$ là đường kính của $$(ABC)$$. Khi đó đường thẳng Simson của $$P$$ và $$P'$$ vuông góc với nhau tại một điểm trên đường tròn chín điểm của $$\triangle ABC$$.*

*Chứng minh.* Gọi $$H$$ là trực tâm và $$N$$ là tâm đường tròn chín điểm của $$\triangle ABC$$, khi đó $$N$$ là trung điểm $$OH$$. $$T$$ là giao của đường thẳng Simson của $$P$$ và $$P'$$ với $$\triangle ABC$$. $$Q, Q'$$ là trung điểm $$HP$$ và $$HP'$$. Theo định lý 5, đường thẳng Simson của $$P, P'$$ lần lượt đi qua $$Q, Q'$$.

$$\mathcal{H}_H^{1/2}: P, P', (ABC) \mapsto Q, Q', \text{đường tròn chín điểm}.$$

Vì vậy $$QQ'$$ là đường kính đường tròn chín điểm. Hơn nữa $$TQ' \perp TQ$$ theo định lý 4, nên $$T$$ nằm trên đường tròn chín điểm. $$\square$$

![Hình 5](/public/epsilon/so-07/figures/fig15-05.svg)

**Định lý 7.** *$$\triangle ABC$$ và $$\triangle A'B'C'$$ cùng nội tiếp một đường tròn thì góc giữa đường thẳng Simson của $$P$$ với $$\triangle ABC$$ và $$\triangle A'B'C'$$ không phụ thuộc vào vị trí của điểm $$P$$ trên đường tròn ngoại tiếp.*

*Chứng minh.* Để cho đơn giản, từ giờ ta kí hiệu đường thẳng Simson của $$P$$ với $$\triangle ABC$$ là $$s(P, ABC)$$.

$$\begin{aligned}
(s(P, ABC), s(P, A'B'C')) &= (s(P, ABC), s(A, ABC)) \\
&\quad + (s(A, ABC), s(A', A'B'C')) \\
&\quad + (s(A', A'B'C'), s(P, A'B'C')) \\
&= (BA, BP) + (BC, B'C') + (BP, BA') \quad (\text{Định lý 4}) \\
&= (BA, BA') + (BC, BC') + (C'B, C'B') \\
&= (PA, PA') + (PB, PB') + (PC, PC').
\end{aligned}$$

Góc này không phụ thuộc vào vị trí của $$P$$. $$\square$$

---

### 2.2. Liên hệ với các khái niệm khác

#### 2.2.1. Tứ giác nội tiếp

Ta thu được đường thẳng Simson khi và chỉ khi ta có bốn điểm đồng viên. Với suy nghĩ đó thì đường thẳng Simson hẳn là có liên quan tới tứ giác nội tiếp. Cho một tứ giác nội tiếp, thì ta dễ dàng thu được bốn đường thẳng Simson. Hãy đến với bài toán quen thuộc sau.

**Định lý 8.** *$$A, B, C, D$$ đồng viên. Khi đó đường thẳng Simson của $$A, B, C, D$$ với $$\triangle BCD, \triangle CDA, \triangle DAB, \triangle ABC$$ đồng quy tại một điểm $$P$$.*

*Chứng minh.* Gọi $$H_a, H_b, H_c, H_d$$ là trực tâm $$\triangle BCD, \triangle CDA, \triangle DAB, \triangle ABC$$, $$O$$ là tâm ngoại tiếp $$(ABCD)$$.

![Hình 6. Bốn đường thẳng Simson đồng quy](/public/epsilon/so-07/figures/fig15-06.svg)

Ta đã biết rằng $$\overrightarrow{AH_d} = \overrightarrow{DH_a} = \frac{1}{2}\overrightarrow{OM_{BC}}$$. Do đó, $$ADH_dH_a$$ là hình bình hành nên $$AH_a, DH_d$$ cắt nhau tại trung điểm mỗi đường. Hoàn toàn tương tự, $$AH_a, BH_b, CH_c, DH_d$$ có chung trung điểm $$P$$. Theo định lý 5, đường thẳng Simson của $$A, B, C, D$$ với $$\triangle BCD, \triangle CDA, \triangle DAB, \triangle ABC$$ đồng quy tại $$P$$. $$\square$$

**Định lý 9.** *$$A_1, B_1, C_1$$ là giao điểm các cặp đường thẳng $$DA$$ và $$BC$$, $$DB$$ và $$CA$$, $$DC$$ và $$AB$$.*
1. *$$P$$ nằm trên đường tròn chín điểm của $$\triangle BCD, \triangle CDA, \triangle DAB, \triangle ABC$$.*
2. *$$P$$ là trực tâm các tam giác $$\triangle A_1M_{DA}M_{BC}, \triangle B_1M_{DB}M_{CA}, \triangle C_1M_{DC}M_{AB}$$.*

![Hình 7](/public/epsilon/so-07/figures/fig15-07.svg)

*Chứng minh.* $$N_a, N_b, N_c, N_d$$ là tâm đường tròn chín điểm của $$\triangle BCD, \triangle CDA, \triangle DAB, \triangle ABC$$.

(1) $$\mathcal{H}_{H_a}^{1/2}$$ biến $$(BCD)$$ thành đường tròn chín điểm của $$\triangle BCD$$ và biến $$A$$ thành $$P$$ nên $$P$$ thuộc đường tròn chín điểm của $$\triangle BCD$$.

(2) Do sự đối xứng nên chỉ cần chứng minh $$P$$ là trực tâm $$\triangle A_1M_{BC}M_{DA}$$ là đủ.

Bởi $$P, M_{DA}$$ là điểm chung của đường tròn chín điểm các tam giác $$\triangle CDA, \triangle DAB$$ nên $$PM_{DA} \perp N_bN_c$$.

$$N_bN_c \parallel H_bH_c \parallel BC$$, vì $$N_b, N_c$$ là trung điểm $$OH_b, OH_c$$ và $$P$$ là trung điểm $$BH_b, CH_c$$.

Do vậy, $$PM_{DA} \perp BC$$, hay tương đương với $$PM_{DA} \perp A_1M_{BC}$$. Tương tự, $$PM_{BC} \perp A_1M_{DA}$$ nên $$P$$ là trực tâm $$\triangle A_1M_{BC}M_{DA}$$. $$\square$$

Lưu ý rằng $$P$$ là **điểm Euler-Poncelet** của $$A, B, C, D$$. Cứ bốn điểm trong mặt phẳng (không nhất thiết là bốn điểm đồng viên) thì đều có một điểm Euler-Poncelet [2]. Điểm này nằm trên đường tròn chín điểm của các $$\triangle BCD, \triangle CDA, \triangle DAB, \triangle ABC$$ và còn rất nhiều tính chất thú vị [3], bạn đọc có thể xem trong mục bài tập và tham khảo. Đây là điểm rất quan trọng trong hình học tứ điểm.

**Định lý 10.** *Cho bốn điểm đồng viên $$A, B, C, D$$ và một điểm $$P$$ bất kì. $$H_{BC}, H_{DA}, H_{CA}, H_{DB}, H_{AB}, H_{DC}$$ là hình chiếu vuông góc của $$P$$ lên $$BC, DA, CA, DB, AB, DC$$. Trung điểm $$X, Y, Z$$ của $$H_{DA}H_{BC}, H_{DB}H_{CA}, H_{DC}H_{AB}$$ thẳng hàng.*

![Hình 8](/public/epsilon/so-07/figures/fig15-08.svg)

Định lý 10 đã được đề cập trong nhiều tài liệu.

*Chứng minh.* Ta thấy điều này là hiển nhiên khi $$P$$ trùng với tâm ngoại tiếp $$O$$, bởi khi đó $$X, Y, Z$$ trùng với trọng tâm của $$A, B, C, D$$. Bây giờ ta xét trường hợp $$P \neq O$$. Gọi $$Q$$ là một điểm chung của $$OP$$ và $$(ABCD)$$. $$K_{BC}, K_{DA}, K_{CA}, K_{DB}, K_{AB}, K_{DC}$$ là hình chiếu vuông góc của $$Q$$ lên $$BC, DA, CA, DB, AB, DC$$.

Theo đường thẳng Simson mà ta có ngay các bộ ba điểm sau $$(K_{BC}, K_{DB}, K_{DC})$$, $$(K_{CA}, K_{DC}, K_{DA})$$, $$(K_{AB}, K_{DA}, K_{DB})$$, $$(K_{BC}, K_{CA}, K_{AB})$$ thẳng hàng. Do đó mà trung điểm $$X_1, Y_1, Z_1$$ của $$K_{BC}K_{DA}, K_{CA}K_{DB}, K_{AB}K_{DC}$$ thẳng hàng — đây là đường thẳng Newton-Gauss [4] của tứ giác toàn phần $$(K_{BC}K_{DB}K_{DC}, K_{CA}K_{DC}K_{DA}, K_{AB}K_{DA}K_{DB}, K_{BC}K_{CA}K_{AB})$$.

$$G$$ là trọng tâm $$A, B, C, D$$ thì $$G$$ là trung điểm $$M_{DA}M_{BC}, M_{DB}M_{CA}, M_{DC}M_{AB}$$.

Theo định lý Thales:

$$\frac{M_{DA}H_{DA}}{M_{DA}K_{DA}} = \frac{M_{BC}H_{BC}}{M_{BC}K_{BC}} = \frac{OP}{OQ}.$$

Theo định lý E.R.I.Q, $$G, X, X_1$$ thẳng hàng và $$GX/GX_1 = OP/OQ$$. Đồng thời ta thu được:

$$\frac{GX}{GX_1} = \frac{GY}{GY_1} = \frac{GZ}{GZ_1} = \frac{OP}{OQ}.$$

Vì $$X_1, Y_1, Z_1$$ thẳng hàng, kéo theo $$X, Y, Z$$ cũng thẳng hàng. $$\square$$

Chứng minh nêu trên khéo léo ở chỗ, nó quy việc chứng minh định lý về việc chứng minh một trường hợp đặc biệt, và rồi chỉ ra rằng trường hợp tổng quát chỉ là hệ quả của trường hợp đặc biệt qua một phép vị tự.

---

#### 2.2.2. Cực trực giao và đồng quy

Phần này tác giả viết lại theo một bài viết của thầy Trần Quang Hùng: *Đường thẳng Simson và các bài toán trực giao*.

**Định nghĩa cực trực giao:** Cho $$\triangle ABC$$ và đường thẳng $$d$$. $$D, E, F$$ là hình chiếu vuông góc của $$A, B, C$$ lên $$d$$, các đường thẳng qua $$D, E, F$$ và vuông góc với $$BC, CA, AB$$ sẽ đồng quy tại một điểm $$I$$. $$I$$ được gọi là **cực trực giao** của $$d$$ với $$\triangle ABC$$.

**Định lý 11.** *Đường thẳng $$d$$ luôn đi qua điểm $$P$$ nằm trên $$(ABC)$$ thì cực trực giao của $$d$$ với $$\triangle ABC$$ nằm trên đường thẳng Simson của $$P$$ với $$\triangle ABC$$.*

*Chứng minh.* $$D, E, F$$ là hình chiếu vuông góc của $$P$$ lên $$BC, CA, AB$$ và $$B', C'$$ là hình chiếu vuông góc của $$B, C$$ lên $$d$$. $$I$$ là cực trực giao của $$d$$ với $$\triangle ABC$$.

$$(B'F, C'E) = (B'F, B'P) + (C'P, C'E) = (DF, DP) + (DP, DE) = 0$$

$$\Rightarrow FB' \parallel EC'.$$ Chú ý rằng $$IC' \parallel PF \ (\perp AB)$$ và $$IB' \parallel PE \ (\perp AC)$$. $$IB', IC'$$ cắt $$EC', FB'$$ tại $$M, N$$. Bằng định lý Thales:

$$\frac{FB'}{EC'} = \frac{PB'}{PC'} = \frac{EM}{FN}.$$

Theo định lý chùm đường thẳng đồng quy, $$EF, NC', MB'$$ đồng quy, tức là $$I, E, F$$ thẳng hàng. $$\square$$

![Hình 9](/public/epsilon/so-07/figures/fig15-09.svg)

Ta đến với một kết quả hết sức đẹp đẽ về cực trực giao.

**Định lý 12 (Trần Quang Hùng [5]).** *$$A, B, C, D, E, F$$ đồng viên. $$A_1, B_1, C_1$$ là cực trực giao của $$BC, CA, AB$$ với $$\triangle DEF$$. $$D_1, E_1, F_1$$ là cực trực giao của $$EF, FD, DE$$ với $$\triangle ABC$$. Thì $$A_1, B_1, C_1, D_1, E_1, F_1$$ đồng viên.*

*Chứng minh (dựa theo chứng minh của Luiz Gonzalez).*

$$H, H'$$ là trực tâm $$\triangle ABC$$ và $$\triangle DEF$$. $$A', B', C', D', E', F', K$$ là trung điểm $$H'A, H'B, H'C, HD, HE, HF, HH'$$.

Để có được chứng minh, ta cần các bổ đề sau.

**Bổ đề 13.** *$$D, E, F$$ thuộc $$BC, CA, AB$$. $$(AEF), (BFD), (CDE)$$ đồng quy tại $$O$$ theo định lý Miquel. $$O$$ là tâm ngoại tiếp $$\triangle ABC$$ khi và chỉ khi $$O$$ là trực tâm $$\triangle DEF$$.*

*Chứng minh bổ đề.* $$O$$ là trực tâm $$\triangle DEF$$ khi và chỉ khi $$(AEF), (BFD), (CDE)$$ bằng nhau. Sử dụng định lý sin:

$$\frac{OA}{\sin\angle(AB, OF)} = \frac{OB}{\sin\angle(BC, OD)} = \frac{OC}{\sin\angle(CA, OE)}$$

$$\Rightarrow \sin\angle(AB, OF) = \sin\angle(BC, OD) = \sin\angle(CA, OE),$$ vậy $$OA = OB = OC$$. Nên $$O$$ là tâm ngoại tiếp $$\triangle ABC$$. $$\square$$

**Bổ đề 14.**

$$(BC, s(A, DEF)) = (s(D, ABC), EF).$$

*Chứng minh bổ đề.* Theo định lý 4:

$$\begin{aligned}
(BC, s(A, DEF)) &= (BC, AH) + (s(A, ABC), s(A, DEF)) \\
&= \frac{\pi}{2} + (s(A, ABC), s(A, DEF)) \\
(s(D, ABC), EF) &= (EF, H'D) + (s(D, ABC), s(D, DEF)) \\
&= \frac{\pi}{2} + (s(D, ABC), s(D, DEF))
\end{aligned}$$

$$(s(A, ABC), s(A, DEF)) = (s(D, ABC), s(D, DEF))$$, theo định lý 7. $$\square$$

*Quay lại với việc chứng minh định lý ban đầu.*

Từ định lý 5, $$E_1F_1, F_1D_1, D_1E_1$$ đi qua $$D', E', F'$$; $$B_1C_1, C_1A_1, A_1B_1$$ đi qua $$A', B', C'$$.

![Hình 10](/public/epsilon/so-07/figures/fig15-10.svg)

$$KD' \parallel H'D \perp EF \Rightarrow KD' \perp EF$$. Tương tự, ta có $$KE' \perp F'D'$$ nên $$K$$ là trực tâm $$\triangle D'E'F'$$.

$$\begin{aligned}
(KE', KF') &= (H'E, H'F) \\
&= (DF, DE) \\
&= (s(E, ABC), s(F, ABC)) \\
&= (D_1F_1, D_1E_1) \\
&= (D_1E', D_1F').
\end{aligned}$$

Do đó $$K$$ thuộc $$(D_1E'F')$$. $$K$$ đồng thời cũng thuộc $$(E_1F'D'), (F_1D'E')$$. Theo bổ đề 13, $$K$$ là tâm ngoại tiếp $$\triangle D_1E_1F_1$$ và $$\triangle A_1B_1C_1$$. Bây giờ, ta chỉ cần chỉ ra $$(D_1E_1F_1)$$ và $$(A_1B_1C_1)$$ có cùng bán kính. Theo định lý sin:

$$\begin{aligned}
KD_1 &= \frac{E'F'}{\sin\angle(D_1E_1, D_1F_1)} \sin\angle(KE', F'D') \\
&= \frac{EF}{2\sin\angle(DE, DF)} \sin\angle(KE', F_1D_1) \\
&= R\cos\angle(FD, F_1D_1) = R\cos\angle(FD, s(E, ABC)) \\
KA_1 &= R\sin\angle(CA, C_1A_1) = R\cos\angle(CA, s(B, DEF)).
\end{aligned}$$

Tương tự, ta cũng tính được $$KD_1 = KA_1$$. Kí hiệu $$R$$ là bán kính của $$(ABCDEF)$$.

$$KA_1 = KD_1$$, mà $$K$$ là tâm ngoại tiếp $$\triangle A_1B_1C_1, \triangle D_1E_1F_1$$ nên $$A_1, B_1, C_1, D_1, E_1, F_1$$ đồng viên. $$\square$$

**Hệ quả 15.** *$$s(D, ABC), s(E, ABC), s(F, ABC)$$ đồng quy khi và chỉ khi $$s(D, ABC), s(E, ABC), s(F, ABC)$$ lần lượt vuông góc với $$EF, FD, DE$$.*

*Chứng minh.* Từ chứng minh của định lý 12:

$$\begin{aligned}
KD_1 &= R\cos\angle(FD, s(E, ABC)) \\
KE_1 &= R\cos\angle(DE, s(F, ABC)) \\
KF_1 &= R\cos\angle(EF, s(D, ABC))
\end{aligned}$$

$$s(D, ABC), s(E, ABC), s(F, ABC)$$ đồng quy khi và chỉ khi $$KD_1 = KE_1 = KF_1 = 0$$, tương đương $$s(D, ABC), s(E, ABC), s(F, ABC)$$ vuông góc với $$EF, FD, DE$$. $$\square$$

Còn bây giờ, tác giả xin giới thiệu tới bạn đọc một kết quả rất đẹp khác về đường thẳng Simson.

---

#### 2.2.3. Tam giác cong Steiner — Hình bao của đường thẳng Simson

Đầu tiên ta định nghĩa **hình bao**. Nếu như quỹ tích là tập hợp điểm, thì hình bao là một hình cố định mà luôn tiếp xúc với một đường thay đổi. Để cho rõ hơn, xin đưa ra một ví dụ đơn giản về hình bao: $$\triangle ABC$$ nội tiếp $$(O)$$ và ngoại tiếp $$(I)$$. $$M$$ thay đổi trên $$(O)$$. Hai dây $$MD, ME$$ của $$(O)$$ tiếp xúc với $$(I)$$ thì $$EF$$ luôn tiếp xúc $$(I)$$. Khi đó $$(I)$$ chính là hình bao của đường thẳng $$EF$$ di động.

Thứ hai, ta định nghĩa thế nào là một **tam giác cong** (deltoid) [6].

**Định lý 16.** *Hai đường tròn $$(O; 3R)$$ và $$(I; R)$$ tiếp xúc trong tại $$M$$.*
1. *$$(O; 3R)$$ cố định, còn $$(I; R)$$ lăn, nhưng không trượt trên $$(O; 3R)$$ thì $$M$$ (gắn chặt với $$(I; R)$$) cũng di động theo và vạch ra một đường gọi là tam giác cong.*
2. *Trong tọa độ Descartes, $$(O; 3R)$$ có phương trình $$x^2 + y^2 = 9R^2$$ và $$M(3R; 0)$$ thì tam giác cong có phương trình tham số:*

$$x = 2R\cos t + R\cos 2t, \qquad y = 2R\sin t - R\sin 2t.$$

**Định lý 17 (Jakob Steiner).** *Khi $$P$$ di động trên $$(ABC)$$ thì $$s(P, ABC)$$ luôn tiếp xúc với một tam giác cong [7].*

Jakob Steiner [8] là một nhà hình học người Thụy Sĩ, ông có nhiều đóng góp quan trọng cho hình học Euclide, lý thuyết đồ thị, được xem là một trong những nhà hình học tài năng nhất. Steiner luôn tìm cách chứng minh thuần túy hình học, tức là không sử dụng hệ tọa độ. Định lý trên được phát hiện và cũng chứng minh bởi Steiner, cũng là một chứng minh thuần túy hình học. Tuy nhiên ở đây chúng ta kết hợp chứng minh thuần túy của M. de Guzman [9] với việc sử dụng tọa độ Descartes. Ý tưởng chính là quy việc chứng minh với tam giác bất kì về trường hợp tam giác đều.

![Hình 11. Tam giác cong](/public/epsilon/so-07/figures/fig15-11.svg)

*Chứng minh.* Trước hết, ta cần một số bổ đề.

![Hình 12. Bổ đề 18](/public/epsilon/so-07/figures/fig15-12.svg)

**Bổ đề 18.** *$$P, B', C'$$ thuộc $$(ABC)$$ sao cho $$BC \parallel B'C'$$. $$\vec{u} \perp BC, B'C'$$ và có điểm cuối thuộc $$BC$$, điểm ngọn thuộc $$B'C'$$. Phép tịnh tiến theo vector $$\vec{u}$$ ký hiệu là $$T(\vec{u})$$ biến đường thẳng $$BC$$ thành đường thẳng $$B'C'$$ thì:*
1. *$$T(\vec{u}): s(P, ABC) \to s(P, AB'C')$$.*
2. *$$T(\vec{u}): \text{đường tròn chín điểm } \triangle ABC \to \text{đường tròn chín điểm } \triangle AB'C'$$.*

*Chứng minh bổ đề 18.* $$H, H'$$ là trực tâm, $$N, N'$$ là tâm đường tròn chín điểm $$\triangle ABC$$ và $$\triangle AB'C'$$. Ta dễ dàng thu được:

$$\overrightarrow{QQ'} = \overrightarrow{DD'} = \overrightarrow{M_{BC}M_{B'C'}} = \overrightarrow{NN'} = \vec{u}.$$

Lưu ý rằng $$T(\vec{u})$$ không nên bị nhầm lẫn với phép biến hình tịnh tiến. Ở đây, hãy xem biến đổi $$T$$ giống như việc nắn tam giác vậy. $$\square$$

**Bổ đề 19.** *Tồn tại 2 phép nắn mà hợp của chúng biến $$\triangle ABC$$ thành một tam giác đều $$\triangle A_1B_1C_1$$.*

Với bổ đề này, ta chỉ cần sử dụng hình vẽ và vài lời giải thích, bởi bổ đề nhìn chung là trực quan.

![Hình 13. Minh họa bổ đề 19](/public/epsilon/so-07/figures/fig15-13.svg)

Dễ thấy tồn tại $$T_{BC}(\vec{u})$$ nắn $$BC$$ thành $$B_1C'$$ sao cho $$\triangle AB_1C'$$ cân tại $$B_1$$, và cũng hiển nhiên là tồn tại một phép nắn $$T_{C'A}(\vec{v})$$ biến $$AC'$$ thành $$A_1C_1$$ sao cho $$\triangle A_1B_1C_1$$ là một tam giác đều.

*Ta quay lại chứng minh định lý.*

Theo bổ đề 18, 19, khi ta nắn $$\triangle ABC$$ thành một tam giác đều, thì đường thẳng Simson chỉ bị tịnh tiến đi, nên nếu nó có hình bao thì hình bao đó cũng bị tịnh tiến. Như vậy ta chỉ cần chứng minh cho trường hợp $$\triangle ABC$$ là tam giác đều mà thôi. Tới đây ta sẽ sử dụng hệ tọa độ Descartes trong mặt phẳng.

Đầu tiên ta chọn tọa độ của $$A, B, C, P$$:

$$A(2R, 0), \quad B(-R, R\sqrt{3}), \quad C(-R, -R\sqrt{3}), \quad P(2R\cos\theta, 2R\sin\theta).$$

Vì $$O(0, 0)$$ là trực tâm $$\triangle ABC$$, nên đường thẳng đi qua hình chiếu vuông góc $$D$$ của $$P$$ lên $$BC$$ và trung điểm $$OP$$ chính là $$s(P, ABC)$$:

$$D(-R, 2R\sin\theta), \qquad M_{OP}(R\cos\theta, R\sin\theta).$$

$$s(P, ABC)$$ có phương trình:

$$\begin{aligned}
\frac{x - R\cos\theta}{-R - R\cos\theta} &= \frac{y - R\sin\theta}{R\sin\theta} \\
\Leftrightarrow \frac{x}{R(1 + \cos\theta)(1 + 2\cos\theta)} + \frac{y}{R\sin\theta(1 + 2\cos\theta)} &= \frac{1}{1 + \cos\theta} \\
\Leftrightarrow \frac{x}{R\cos\frac{\theta}{2}(1 + 2\cos\theta)} + \frac{y}{R\sin\frac{\theta}{2}(1 + 2\cos\theta)} &= \frac{1}{\cos\frac{\theta}{2}}.
\end{aligned}$$

![Hình 14. Trong tọa độ Descartes](/public/epsilon/so-07/figures/fig15-14.svg)

**Bổ đề 20.** *Trong tọa độ Descartes, đường cong $$\mathcal{C}$$ có phương trình tham số $$x = f(t), y = g(t)$$. Tiếp tuyến tại $$A(f(a), g(a))$$ của $$\mathcal{C}$$ có phương trình:*

$$\frac{x}{f'(a)} - \frac{y}{g'(a)} = \frac{f(a)}{f'(a)} - \frac{g(a)}{g'(a)}.$$

![Hình 15](/public/epsilon/so-07/figures/fig15-15.svg)

*Chứng minh bổ đề 20.* $$B(f(b), g(b))$$ là một điểm trên $$\mathcal{C}$$. Ta lập được phương trình đường thẳng đi qua $$A(f(a), g(a))$$ và $$B(f(b), g(b))$$ là:

$$\frac{x - f(a)}{f(b) - f(a)} = \frac{y - g(a)}{g(b) - g(a)}.$$

Khi $$b \to a$$ thì $$\frac{f(b) - f(a)}{b - a} \to f'(a)$$ và $$\frac{g(b) - g(a)}{b - a} \to g'(a)$$, và $$AB \to$$ tiếp tuyến tại $$A$$, từ đó mà bổ đề được chứng minh. $$\square$$

Bây giờ ta chỉ ra $$s(P, ABC)$$ tiếp xúc với một tam giác cong có phương trình tham số là:

$$x = f(t) = 2R\cos t + R\cos 2t, \qquad y = g(t) = 2R\sin t - R\sin 2t.$$

Nhờ bổ đề 20, sau vài phép biến đổi đại số và lượng giác, ta được tiếp tuyến tại $$(f(t), g(t))$$ của tam giác cong có phương trình:

$$\begin{aligned}
\frac{x}{R\sin t(1 + 2\cos t)} + \frac{y}{R(1 - \cos t)(1 + 2\cos t)} &= \frac{1}{\sin t} \\
\Leftrightarrow \frac{x}{R\cos\frac{t}{2}(1 + 2\cos t)} + \frac{y}{R\sin\frac{t}{2}(1 + 2\cos t)} &= \frac{1}{\cos\frac{t}{2}}. \quad (*)
\end{aligned}$$

Rõ ràng phương trình của $$s(P, ABC)$$ có dạng $$(*)$$ nên $$s(P, ABC)$$ tiếp xúc với một tam giác cong. $$\square$$

**Định lý 21 (Một số tính chất của tam giác cong Steiner).**
1. *Đường tròn chín điểm của $$\triangle ABC$$ là đường tròn nội tiếp tam giác cong Steiner.*
2. *Các đỉnh của tam giác cong Steiner tạo thành một tam giác đều, và tam giác này vị tự với tam giác Morley của $$\triangle ABC$$.*

*Chứng minh.* Tính chất 1 hiển nhiên theo phép nắn tam giác ta đã đề cập ở trên. Ở đây ta sẽ đưa ra chứng minh cho tính chất 2, ở đây cũng cần tới bổ đề trong bài viết của M. de Guzman.

![Hình 16. Tam giác Morley](/public/epsilon/so-07/figures/fig15-16.svg)

Từ chứng minh định lý Morley của M. T. Naraniengar [10]:

$$\angle(BC, M_bM_c) = \frac{\lvert B - C\rvert}{3}, \quad \angle(CA, M_cM_a) = \frac{\lvert C - A\rvert}{3}, \quad \angle(AB, M_aM_b) = \frac{\lvert A - B\rvert}{3}.$$

Ta cũng thu được các đẳng thức tương tự với tam giác Morley của $$\triangle AB_1C'$$. Từ đó dễ dàng kiểm tra được hai tam giác Morley của $$\triangle ABC$$ và $$\triangle AB_1C'$$ có các cạnh tương ứng song song. Tương tự, thì tam giác Morley của $$\triangle ABC$$ và $$\triangle A_1B_1C_1$$ cũng có các cạnh tương ứng song song. Theo chứng minh của định lý 17, hai tam giác Steiner (tam giác thẳng, phân biệt với tam giác cong) của $$\triangle ABC$$ và $$\triangle A_1B_1C_1$$ là ảnh của nhau qua 2 phép tịnh tiến. Hơn nữa, $$\triangle A_1B_1C_1$$ đều nên các đỉnh của nó sẽ vị tự với tam giác Steiner của $$\triangle A_1B_1C_1$$ (với tam giác đều thì điều này xem là hiển nhiên).

Kết hợp những điều trên, tam giác Morley của $$\triangle ABC$$ vị tự với tam giác Steiner của $$\triangle ABC$$. $$\square$$

![Hình 17. Tam giác cong Steiner - Hình bao của đường thẳng Simson](/public/epsilon/so-07/figures/fig15-17.svg)

Định lý sau là cách dựng tiếp điểm của đường thẳng Simson với tam giác cong Steiner.

**Định lý 22 (Phép dựng tam giác cong Steiner).** *Một đường thẳng $$\ell$$ tiếp xúc $$(ABC)$$ thì cực trực giao của $$\ell$$ với $$\triangle ABC$$ nằm trên tam giác cong Steiner của $$\triangle ABC$$.*

*Chứng minh.* Tác giả đưa ra một chứng minh sử dụng giới hạn trong hình học. Gọi $$P$$ là tiếp điểm của $$\ell$$ với $$(ABC)$$, như vậy cực trực giao của $$\ell$$ với $$\triangle ABC$$ phải nằm trên $$s(P, ABC)$$, theo định lý 11. $$Q$$ thuộc $$(ABC)$$, ta đặt $$\angle(OP, OQ) = \delta$$, $$O$$ là tâm ngoại tiếp $$\triangle ABC$$. Cực trực giao $$T$$ của $$PQ$$ với $$\triangle ABC$$ là giao của $$s(P, ABC)$$ và $$s(Q, ABC)$$. $$s(P, ABC)$$ và $$s(Q, ABC)$$ đều tiếp xúc với tam giác cong Steiner. Khi $$\delta \to 0$$ thì $$T$$ sẽ tiến tới một giới hạn, chính là tiếp điểm của $$s(P, ABC)$$ với tam giác cong Steiner. Vì vậy, cực trực giao của $$\ell$$ với $$\triangle ABC$$ thuộc tam giác cong Steiner. $$\square$$

Ta còn thu được một hình bao khác, cũng là một tam giác cong.

**Định lý 23.** *$$P$$ chạy trên $$(ABC)$$. Đường thẳng qua $$P$$ và vuông góc với $$s(P, ABC)$$ luôn tiếp xúc với một tam giác cong.*

*Chứng minh.* $$PP'$$ là đường kính của $$(ABC)$$. $$Q'$$ là trung điểm $$P'H$$. Do $$Q', O$$ là trung điểm $$P'H, PP'$$ nên ta dễ dàng thu được rằng $$PQ'$$ đi qua trọng tâm $$G$$ của $$\triangle ABC$$ và $$\overline{GQ'}/\overline{GP} = -1/2$$. Mà đường thẳng qua $$P$$, vuông góc $$s(P, ABC)$$ và đường thẳng $$s(P', ABC)$$ song song nên đường thẳng qua $$P$$ vuông góc $$s(P, ABC)$$ là ảnh của $$s(P', ABC)$$ qua phép vị tự tâm $$G$$, tỉ số $$-2$$. Điều này dẫn tới đường thẳng qua $$P$$ và vuông góc $$s(P, ABC)$$ sẽ tiếp xúc với ảnh của tam giác cong Steiner qua phép vị tự tâm $$G$$ tỉ số $$-2$$. $$\square$$

Tam giác cong Steiner, cũng như hình bao nói trên, là một trong những đường cong bậc cao (cụ thể ở đây, hai đường này đều bậc bốn) rất nổi tiếng trong hình học tam giác. Hiện không có nhiều người nghiên cứu về những đường cong thế này trong hình học tam giác, bạn đọc có thể tham khảo qua [7], và các bài viết của tác giả Bernard Gibert.

---

## 3. Bài tập đề nghị

Các bài 1, 2, 3 sử dụng cùng kí hiệu, trong cùng một cấu hình.

![Hình 18](/public/epsilon/so-07/figures/fig15-18.svg)

**Bài tập 1.** $$\triangle ABC$$, $$P$$ thuộc $$(ABC)$$. $$D, E, F$$ là hình chiếu vuông góc của $$P$$ lên $$BC, CA, AB$$. $$PD, PE, PF$$ cắt $$(ABC)$$ tại $$A', B', C'$$. Chứng minh rằng trực tâm của tam giác tạo bởi $$s(P, ABC), s(B', ABC), s(C', ABC)$$ chạy trên một đường tròn cố định khi $$P$$ thay đổi.

**Bài tập 2.** Trực tâm và tâm ngoại tiếp của tam giác tạo bởi $$s(A', ABC), s(B', ABC), s(C', ABC)$$ cùng chạy trên một đường tròn cố định khi $$P$$ thay đổi.

**Bài tập 3.** Tâm đường tròn Miquel của tứ giác toàn phần $$(AB, AC, s(B', ABC), s(C', ABC))$$ chạy trên một đường tròn cố định khi $$P$$ thay đổi.

**Bài tập 4 (Trần Quang Hùng).** $$P$$ thỏa mãn hệ thức:

$$(BC, PA) + (CA, PB) + (AB, PC) = \frac{\pi}{2}.$$

$$D, E, F$$ thuộc $$(ABC)$$ sao cho $$AD \perp PA, BE \perp PB, CF \perp PC$$. Chứng minh rằng $$s(D, ABC), s(E, ABC), s(F, ABC)$$ đồng quy.

**Bài tập 5 (Đường thẳng Steiner của tứ giác toàn phần).** Cho 4 đường thẳng $$a, b, c, d$$ đôi một cắt nhau, 3 đường bất kì không đồng quy. Chứng minh trực tâm của $$\triangle bcd, \triangle cda, \triangle dab, \triangle abc$$, cực trực giao của $$a, b, c, d$$ lần lượt với $$\triangle bcd, \triangle cda, \triangle dab, \triangle abc$$ thẳng hàng.

Điểm **Anti-Steiner** của $$P$$ với $$\triangle ABC$$ là điểm đồng quy của đối xứng của $$HP$$ qua $$BC, CA, AB$$. Trong đó $$H$$ là trực tâm $$\triangle ABC$$.

**Bài tập 6.** $$P_a, P_b, P_c$$ đối xứng với $$P$$ qua $$BC, CA, AB$$ thì $$(AP_bP_c), (BP_cP_a), (CP_aP_b)$$ đồng quy tại điểm Anti-Steiner của $$P$$.

**Bài tập 7 (Đào Thanh Oai).** Đường thẳng $$\ell$$ qua trực tâm $$\triangle ABC$$, cắt $$BC, CA, AB$$ tại $$D, E, F$$.
1. Đường thẳng qua $$E, F$$, vuông góc $$CA, AB$$ cắt $$BC$$ tại $$A_b, A_c$$ và cắt nhau tại $$X$$ thì $$(XA_bA_c)$$ tiếp xúc $$(ABC)$$.
2. Tương tự câu 1, ta định nghĩa $$B_c, B_a, C_a, C_b, Y, Z$$. Chứng minh rằng $$(AB_aC_a), (BC_bA_b), (CA_cB_c)$$ đôi một tiếp xúc tại một điểm trên $$(ABC)$$.

**Bài tập 8.** Cho 4 điểm $$A, B, C, D$$. Chứng minh đường tròn chín điểm của $$\triangle BCD, \triangle CDA, \triangle DAB, \triangle ABC$$, đường tròn pedal của $$A, B, C, D$$ với $$\triangle BCD, \triangle CDA, \triangle DAB, \triangle ABC$$ đồng quy. Trong đó, đường tròn pedal của $$A$$ với $$\triangle BCD$$ là đường tròn đi qua hình chiếu vuông góc của $$A$$ lên $$CD, DB, BC$$.

---

Trên đây là tổng kết của tác giả về đường thẳng Simson. Hi vọng bạn đọc thấy bài viết là một tài liệu có ích. Có thể bài viết chưa thực sự đầy đủ, mọi góp ý, câu hỏi xin gửi về địa chỉ `tenminhladuong@gmail.com`.

## Tài liệu tham khảo

1. Robert Simson, Wikipedia.
2. Poncelet point, Wikipedia.
3. QA-P2: Euler-Poncelet point, `chrisvantienhoven.nl/quadrangle-objects/10-mathematics/quadrangle-objects/12-qap2.html`.
4. Newton Line, `chrisvantienhoven.nl/other-quadrilateral-objects/17-mathematics/quadrilateralobjects/artikelen-ql/137-ql-l1.html`.
5. Trần Quang Hùng, *Six orthopoles lie on a circle*, `artofproblemsolving.com/community/q1h496827p2790078`.
6. Deltoid, Wikipedia.
7. Steiner Deltoid, `bernard.gibert.pagesperso-orange.fr/curves/q000.html`.
8. Jakob Steiner, Wikipedia.
9. M. de Guzman, *The envelope of the Wallace-Simson lines of a triangle. A simple proof of the Steiner theorem on the deltoid*.
10. Morley theorem, M. T. Naraniengar's proof, `cut-the-knot.org/triangle/Morley/Naraniengar.shtml`.
