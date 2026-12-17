---
layout: epsilon_article
issue_slug: "so-15"
slug: "12-tam-giac-co-duong-thang-di-qua-hai-tam-noi-tiep-ngoai-tiep-song-song-mot-canh"
section: "Hình học"
title: "Tam giác có đường thẳng đi qua hai tâm nội tiếp ngoại tiếp song song một cạnh"
author: "Lê Viết Ân"
pages: "113–129"
year: 2019
lang: vi
permalink: /epsilon/so-15/tam-giac-co-duong-thang-di-qua-hai-tam-noi-tiep-ngoai-tiep-song-song-mot-canh/
---

*Lê Viết Ân (Giáo viên PTNK TPHCM)*

**Tóm tắt.** Trong bài viết này, chúng tôi xin giới thiệu về một loại tam giác với một điều kiện đặc biệt và khảo sát các tính chất liên quan đến nó, đặc biệt là các tính chất hình học. Đó là lớp tam giác có đường thẳng đi qua tâm đường tròn ngoại tiếp và tâm đường tròn nội tiếp song song với một cạnh của tam giác.

## 1. Giới thiệu và các kết quả cơ bản

Cho tam giác nhọn $$ABC$$ có các cạnh $$BC = a, \, CA = b, \, AB = c$$, nội tiếp đường tròn $$(O; R)$$ và ngoại tiếp đường tròn $$(I; r)$$. Các đường cao $$AD, BE$$ và $$CF$$ của tam giác đồng quy tại trực tâm $$H$$, và $$M$$ là trung điểm cạnh $$BC$$. Trong phần này sẽ nêu ra một số điều kiện cần và đủ để $$OI \parallel BC$$.

Xin nêu ra một cách dựng được một tam giác $$ABC$$ (không đều) thỏa mãn điều kiện $$OI \parallel BC$$ như sau:

- Dựng một đường tròn $$(O; R)$$;
- Dựng một đường tròn $$(P; r')$$ với tâm $$P$$ thuộc $$(O)$$ và $$R < r' < 2R$$;
- Dựng dây cung chung $$BC$$ của $$(O)$$ và $$(P)$$;
- Dựng đường thẳng đi qua $$O$$ và song song với $$BC$$ cắt $$(P)$$ tại hai điểm. Gọi $$I$$ là một trong hai giao điểm đó;
- Dựng giao điểm $$A$$ khác $$P$$ của $$PI$$ và $$(O)$$. Nối $$AB$$ và $$AC$$ ta được tam giác $$ABC$$ (h.1).

*Lời giải.* Vì $$r' > R$$ nên $$O$$ nằm trong đường tròn $$(P)$$, suy ra điểm $$I$$ luôn tồn tại.

Không mất tính tổng quát, giả sử $$\widehat{B} > \widehat{C}$$. Khi đó $$\widehat{C} < 90^\circ$$. Dễ thấy $$I$$ là tâm đường tròn nội tiếp của tam giác $$ABC$$. Đường thẳng $$OI$$ cắt $$(O)$$ tại $$K$$ và $$L$$ sao cho $$B, K, L$$ và $$C$$ nằm trên $$(O)$$ theo thứ tự đó.

Ta có $$OI \parallel BC \perp OP$$ và $$OK = OP = R$$ nên tam giác $$OKP$$ vuông cân tại $$O$$. Do đó $$PK = \sqrt{2}R > r' = PB$$ nên $$B$$ nằm trong cung $$PK$$ (không chứa $$C$$) của $$(O)$$. Do đó $$A$$ và $$O$$ nằm cùng phía so với $$BC$$ nên $$\widehat{A} < 90^\circ$$. Hơn nữa, $$\widehat{KIB} = \widehat{IBC} = \frac{\widehat{B}}{2} < \frac{\widehat{B} + \widehat{C}}{2} = \widehat{QIB}$$. Suy ra tia $$IK$$ nằm giữa hai tia $$IB$$ và $$IQ$$. Do đó điểm $$K$$ thuộc cung $$BQ$$ (không chứa $$C$$) của $$(O)$$.

![Hình 1: Cách dựng tam giác ABC thỏa mãn OI song song với BC](/public/epsilon/so-15/figures/fig12-1.svg)

Chú ý rằng $$Q$$ là trung điểm cung $$AB$$ của $$(O)$$. Do đó bốn điểm $$B, K, Q$$ và $$A$$ nằm trên $$(O)$$ theo thứ tự đó. Hệ quả là cung $$AK$$ lớn hơn cung $$AQ$$ và cung $$AQ$$ lớn hơn cung $$BK$$. Suy ra $$\widehat{APK} > \widehat{APQ} > \widehat{BPK}$$. Từ đó với chú ý rằng $$KL$$ là đường kính của $$(O)$$ và hai cung $$BK$$ và $$CL$$ bằng nhau, ta có

$$\widehat{B} = \widehat{ABC} = \widehat{APC} = \widehat{APL} + \widehat{CPL} = \widehat{APL} + \widehat{BPK} < \widehat{APL} + \widehat{APK} = \widehat{LPK} = 90^\circ.$$

Do đó $$ABC$$ là tam giác nhọn. $$\square$$

**Nhận xét.** Qua phép chứng minh, ta có thể suy ra rằng: nếu tam giác $$ABC$$ có $$OI \parallel BC$$ thì tam giác $$ABC$$ nhọn và không cân tại $$A$$.

Trước hết là các kết quả biểu diễn dạng lượng giác sau:

**Kết quả 1.** *Các điều kiện sau đây là tương đương nhau:*

(i) $$OI \parallel BC$$;
(ii) $$\cos A = \frac{r}{R}$$;
(iii) $$\cos B + \cos C = 1$$.

*Lời giải.* Gọi $$M$$ là trung điểm của $$BC$$ (xem h.1 hoặc xem h.2). Khi đó $$\widehat{BOM} = \frac{1}{2}\widehat{BOC} = \widehat{A}$$. Do đó

$$OM = BO \cdot \cos\widehat{BOM} = R \cdot \cos A.$$

Chú ý hệ thức cơ bản

$$\cos A + \cos B + \cos C = \frac{r}{R} + 1.$$

Suy ra $$OI \parallel BC \iff OM = r \iff R \cdot \cos A = r \iff \cos A = \frac{r}{R} \iff \cos B + \cos C = 1$$. $$\square$$

![Hình 2: Các yếu tố cơ bản của tam giác có OI song song BC](/public/epsilon/so-15/figures/fig12-2.svg)

Tiếp theo là hệ thức biểu diễn liên quan đến độ dài các cạnh của tam giác:

**Kết quả 2.** *$$OI \parallel BC$$ khi và chỉ khi $$(b + c)(a + b - c)(a - b + c) = 2abc$$.*

*Lời giải.* Sử dụng định lí cosin trong tam giác và (iii) của kết quả 1, ta suy ra

$$OI \parallel BC \iff \cos B + \cos C = 1 \iff \frac{c^2 + a^2 - b^2}{2ca} + \frac{a^2 + b^2 - c^2}{2ab} = 1$$

$$\iff (b + c)(a + b - c)(a - b + c) = 2abc.$$

Các kết quả sau liên quan đến $$R$$ và $$r$$:

**Kết quả 3.** *Các điều kiện sau đây là tương đương nhau:*

(i) $$OI \parallel BC$$;
(ii) $$AH = 2r$$;
(iii) $$IM = R - r$$;
(iv) $$(b - c)^2 = 4R^2 - 8Rr$$;
(v) $$a^2 = 4R^2 - 4r^2$$;
(vi) $$EF = \frac{ar}{R}$$.

*Lời giải.* (xem h.2). Gọi $$(I; r)$$ tiếp xúc $$BC$$ tại $$X$$. Theo công thức Euler, ta có

$$OI^2 = R^2 - 2Rr \quad \text{và} \quad R \ge 2r. \quad (1)$$

Ta có các kết quả quen thuộc cơ bản như sau:

$$AH = 2OM, \quad (2)$$

$$XM = \frac{\lvert b - c \rvert}{2}, \quad (3)$$

$$R^2 = OB^2 = OM^2 + BM^2 = OM^2 + \frac{a^2}{4}, \quad (4)$$

$$IM^2 = OM^2 + OI^2 \stackrel{(1)}{=} OM^2 + R^2 - 2Rr. \quad (5)$$

Ngoài ra chú ý bất đẳng thức cơ bản của hình thang vuông thì ta có

$$OI \ge XM \quad \text{và dấu "=" xảy ra khi và chỉ khi } OI \parallel BC. \quad (6)$$

Và vì hai tam giác $$ABC$$ và $$AEF$$ đồng dạng nhau nên

$$\frac{AE}{BC} = \frac{EF}{AB} = \cos A \implies EF = a\cos A. \quad (7)$$

Do đó

$$OI \parallel BC \stackrel{(2)}{\iff} OM = IM = r \iff AH = 2r,$$

$$OI \parallel BC \iff OM = r \stackrel{(5)}{\iff} IM^2 = r^2 + R^2 - 2Rr \stackrel{(1)}{\iff} IM = R - r,$$

$$OI \parallel BC \stackrel{(6)}{\iff} OI^2 = XM^2 \stackrel{(1),(3)}{\iff} (b - c)^2 = 4R^2 - 8Rr,$$

$$OI \parallel BC \iff OM = r \stackrel{(4)}{\iff} a^2 = 4R^2 - 4r^2.$$

Cuối cùng, áp dụng (ii) của kết quả 1, ta có $$OI \parallel BC \iff \cos A = \frac{r}{R} \stackrel{(7)}{\iff} EF = \frac{ar}{R}$$.

Các kết quả tiếp theo là liên quan đến các tính chất hình học:

**Kết quả 4.** *(Leon Bankoff, [9])* *$$OI \parallel BC$$ khi và chỉ khi $$\widehat{AIH} = 90^\circ$$.*

*Lời giải.* Gọi $$HI$$ cắt $$AO$$ tại $$H'$$ (xem h.2).

*Điều kiện cần.* Nếu $$OI \parallel BC$$. Khi đó $$OIXM$$ là hình chữ nhật nên $$MI$$ đi qua trung điểm của $$OX$$. Ta có một kết quả kinh điển là $$MI$$ đi qua trung điểm của $$AX$$. Do đó $$IM$$ là đường trung bình của tam giác $$AOX$$. Suy ra $$MI \parallel AO \perp EF$$. Chú ý rằng $$ME = MF$$ nên $$MI$$ là trung trực của $$EF$$. Do đó nếu $$N = MI \cap AH$$ thì $$N$$ là trung điểm của $$AH$$. Từ đó vì $$IH \parallel AO$$ nên $$I$$ là trung điểm $$HH'$$. Chú ý rằng $$AI$$ là phân giác góc $$\widehat{HAO}$$ nên tam giác $$AHH'$$ cân tại $$A$$ và $$AI \perp HH'$$. Suy ra $$\widehat{AIH} = 90^\circ$$.

*Điều kiện đủ.* Nếu $$\widehat{AIH} = 90^\circ$$. Gọi $$N$$ là trung điểm của $$AH$$. Khi đó dễ thấy $$ANMO$$ là hình bình hành nên $$MN \parallel AO$$.

Lại vì $$AI \perp HH'$$ và $$\widehat{HAI} = \widehat{IAO} = \widehat{IAH'}$$ nên tam giác $$AHH'$$ cân tại $$A$$ và $$I$$ là trung điểm $$HH'$$. Suy ra $$IN \parallel AH' \equiv AO \parallel MN$$. Do đó ba điểm $$M, N, I$$ thẳng hàng.

Lại theo kết quả quen thuộc, $$MI$$ đi qua trung điểm $$AX$$. Kết hợp $$MI \parallel AO$$, suy ra $$MI$$ là đường trung bình của tam giác $$AOX$$. Do đó $$MI$$ đi qua trung điểm của $$OX$$. Từ đó do $$OM \parallel IX$$ ($$\perp BC$$), suy ra $$OIXM$$ là hình bình hành và $$OI \parallel XM \equiv BC$$.

**Nhận xét.** Từ chứng minh, dễ dàng thấy rằng trung điểm $$N$$ của $$AH$$ là điểm Feuerbach của tam giác $$ABC$$.

**Kết quả 5.** *$$OI \parallel BC$$ khi và chỉ khi $$BF + CE = BC$$.*

*Lời giải.* Vì tam giác $$ABC$$ nhọn (xem h.2), ta có

$$\cos B = \frac{BF}{BC} \quad \text{và} \quad \cos C = \frac{CE}{BC}.$$

Do đó, theo (iii) của kết quả 1, ta có

$$OI \parallel BC \iff \cos B + \cos C = 1 \iff \frac{BF}{BC} + \frac{CE}{BC} = 1 \iff BF + CE = BC.$$

## 2. Một số ví dụ áp dụng

**Ví dụ 1.** Cho tam giác nhọn $$ABC$$ có các đường cao $$BE$$ và $$CF$$. Chứng minh rằng tâm đường tròn nội tiếp của tam giác $$ABC$$ nằm trên đường tròn ngoại tiếp của tam giác $$AEF$$ khi và chỉ khi tâm đường tròn bàng tiếp góc $$A$$ của tam giác $$AEF$$ nằm trên cạnh $$BC$$.

*Lời giải.* Bỏ qua trường hợp tam giác $$AB = AC$$.

Xét trường hợp $$AB < AC$$ (xem h.3): gọi $$H, I$$ thứ tự là trực tâm và tâm đường tròn nội tiếp của tam giác $$ABC$$. Khi đó theo kết quả 4 và kết quả 5, ta có

$$I \in \odot(AEF) \iff \widehat{AIH} = 90^\circ \iff BF + CE = BC. \quad (8)$$

![Hình 3: Ví dụ 1 - Tâm đường tròn bàng tiếp góc A của tam giác AEF nằm trên BC](/public/epsilon/so-15/figures/fig12-3.svg)

*Điều kiện cần.* Nếu $$I \in \odot(AEF)$$. Từ $$(8)$$, suy ra có điểm $$L$$ nằm trên cạnh $$BC$$ sao cho $$BL = BF$$ và $$CL = CE$$. Gọi $$K$$ là giao điểm khác $$L$$ của $$BC$$ và $$\odot(EFL)$$.

Vì $$\widehat{BEC} = \widehat{BFC} = 90^\circ$$ nên tứ giác $$BCEF$$ nội tiếp. Chú ý tam giác $$BFL$$ cân tại $$B$$. Do đó

$$\widehat{KEF} = \widehat{BLF} = 90^\circ - \frac{\widehat{CBF}}{2} = 90^\circ - \frac{180^\circ - \widehat{CEF}}{2} = \frac{\widehat{CEF}}{2}.$$

Suy ra $$EK$$ là phân giác của $$\widehat{CEF}$$. Chứng minh tương tự, $$FK$$ là phân giác của $$\widehat{BFE}$$. Do đó $$K$$ là tâm đường tròn bàng tiếp góc $$A$$ của tam giác $$AEF$$.

*Điều kiện đủ.* Xin dành cho bạn đọc. $$\square$$

---

**Ví dụ 2.** Cho tam giác nhọn $$ABC$$ không cân tại $$A$$ ngoại tiếp đường tròn $$(I)$$, có các đường cao $$BE$$ và $$CF$$. $$M$$ là trung điểm $$BC$$. $$(I_1)$$ và $$(I_2)$$ thứ tự là đường tròn nội tiếp các tam giác $$MBF$$ và $$MCE$$. Gọi $$t$$ là tiếp tuyến chung ngoài của $$(I_1)$$ và $$(I_2)$$ khác $$BC$$. Biết rằng đường tròn $$(N)$$ ngoại tiếp của tam giác $$AEF$$ đi qua tâm đường tròn nội tiếp tam giác $$ABC$$.

(a) Chứng minh rằng hai tam giác $$ABC$$ và $$NI_1I_2$$ đồng dạng nhau.
(b) Chứng minh rằng $$t$$ tiếp xúc với $$(N)$$.
(c) Chứng minh rằng trực tâm tam giác $$NI_1I_2$$ nằm trên $$t$$.
(d) Chứng minh rằng tiếp điểm của $$t$$ và $$(N)$$ là liên hợp đẳng giác của $$I$$ trong tam giác $$NI_1I_2$$.

![Hình 4: Ví dụ 2 - Đường tròn nội tiếp các tam giác MBF và MCE và tiếp tuyến chung t](/public/epsilon/so-15/figures/fig12-4.svg)

*Lời giải.* (xem h.4).

(a) Gọi $$H$$ là trực tâm tam giác $$ABC$$. Vì $$I$$ nằm trên $$\odot(AEF)$$, suy ra $$\widehat{AIH} = 90^\circ$$. Do đó, theo kết quả 4 và kết quả 5, ta có $$BF + CE = BC$$. Suy ra tồn tại điểm $$L$$ trên cạnh $$BC$$ sao cho $$BL = BF$$ và $$CL = CE$$. Dễ thấy $$\triangle HBF \sim \triangle HCE$$ (g.g), suy ra

$$\frac{BL}{CL} = \frac{BF}{CE} = \frac{HB}{HC}.$$

Suy ra $$HL$$ là phân giác trong của $$\widehat{BHC}$$. Do đó nếu gọi $$K$$ là giao của $$AI$$ và $$BC$$ thì:

$$\widehat{BLH} = \frac{1}{2}\widehat{BHC} + \widehat{BCH} = 90^\circ - \frac{1}{2}\widehat{A} + 90^\circ - \widehat{B} = \widehat{C} + \frac{1}{2}\widehat{A} = \widehat{BKA}.$$

Suy ra $$HL \parallel AK$$. Áp dụng định lí Miquel cho tam giác $$ABC$$ với ba điểm $$L \in BC, \, E \in CA$$ và $$F \in AB$$ ta có $$T := \odot(AEF) \cap \odot(BFL) \cap \odot(CEL)$$.

Lại có $$MB = MF$$ và $$BF = BL$$. Suy ra $$I_1 L = I_1 B = I_1 F$$ nên $$I_1$$ là tâm của $$\odot(BFL) \equiv \odot(BFTL)$$. Tương tự $$I_2$$ là tâm của $$\odot(CEL) \equiv \odot(CETL)$$.

Do đó $$NI_1, NI_2$$ theo thứ tự là trung trực của các đoạn thẳng $$TF$$ và $$TE$$. Vì vậy

$$\widehat{I_1 N I_2} = 180^\circ - \widehat{EHF} = \widehat{A}. \quad (9)$$

Mặt khác, vì $$MI_1 \perp AB \parallel HC$$ và $$MI_2 \perp AC \parallel HB$$ nên $$\widehat{I_1 M I_2} = \widehat{BHC} = 180^\circ - \widehat{A}$$. Do đó kết hợp với $$(9)$$, suy ra tứ giác $$MI_1 N I_2$$ nội tiếp. Từ đó, chú ý rằng $$MN \perp EF$$ và $$MI_2 \perp AC$$, ta có

$$\widehat{N I_1 I_2} = \widehat{N M I_2} = \widehat{AEF} = \widehat{B}.$$

Lại kết hợp với $$(9)$$, suy ra $$\triangle ABC \sim \triangle NI_1I_2$$ (g.g).

(b) Vì $$I_1 L = I_1 T$$ và $$I_2 L = I_2 T$$ nên $$I_1 I_2$$ là trung trực của $$TL$$. Suy ra $$T$$ nằm trên $$t$$.

Gọi $$t_1$$ là đối xứng của $$MF$$ qua $$NI_1$$. Qua phép đối xứng trục $$NI_1$$, ta có $$t_1$$ tiếp xúc với $$(I_1)$$. Và chú ý $$MF$$ tiếp xúc với $$(N)$$ nên $$t_1$$ tiếp xúc với $$(N)$$ tại $$T$$.

Tương tự, nếu $$t_2$$ là đối xứng của $$ME$$ qua $$NI_2$$, ta cũng có $$t_2$$ tiếp xúc với $$(N)$$ tại $$T$$. Do đó $$t_1 \equiv t_2 \equiv t$$. Tức là $$t$$ tiếp xúc với $$(N)$$ tại $$T$$.

(c) Vì $$t$$ đối xứng với $$MF$$ qua $$NI_1$$ nên đối xứng của $$M$$ qua $$NI_1$$ thuộc $$t$$. Tương tự đối xứng của $$M$$ qua $$NI_2$$ cũng thuộc $$t$$. Chú ý rằng $$M \in (NI_1I_2)$$ nên $$t$$ là đường thẳng Steiner của $$M$$ đối với tam giác $$NI_1I_2$$. Theo kết quả về đường thẳng Steiner, trực tâm của tam giác $$NI_1I_2$$ phải nằm trên $$t$$.

(d) Trước hết xin phát biểu một bổ đề sau:

> **Bổ đề.** ([5], [6]) Cho điểm $$P$$ nằm bên trong tam giác $$ABC$$. Gọi $$Q$$ là điểm liên hợp đẳng giác của $$P$$ đối với tam giác $$ABC$$. Khi đó $$AP = AQ$$ khi và chỉ khi bốn điểm $$B, C, P, Q$$ đồng viên.

Việc chứng minh bổ đề xin dành lại cho bạn đọc như một bài tập nhỏ.

Quay trở lại ví dụ 2. Ta có

$$\widehat{TBC} = \widehat{TBL} = \frac{1}{2}\widehat{T I_1 L} = \widehat{T I_1 I_2}.$$

Tương tự, $$\widehat{TCB} = \widehat{T I_2 I_1}$$. Suy ra $$\triangle TBC \sim \triangle T I_1 I_2$$ (g.g). Do đó

$$\widehat{I_1 T I_2} = \widehat{BTC} = \widehat{BTL} + \widehat{CTL} = \widehat{BFL} + \widehat{CEL} = 90^\circ - \frac{\widehat{B}}{2} + 90^\circ - \frac{\widehat{C}}{2} = 90^\circ + \frac{\widehat{A}}{2} = \widehat{BCI} = \widehat{I_1 I I_2}.$$

Suy ra bốn điểm $$I_1, I_2, T, I$$ đồng viên. Kết hợp với $$NI = NT$$ nên theo bổ đề, ta có $$I$$ và $$T$$ đẳng giác đối với tam giác $$NI_1I_2$$.

**Nhận xét.** Các tính chất khác từ cấu hình của ví dụ 2, bạn đọc có thể xem thêm ở phần bài tập đề nghị.

---

**Ví dụ 3.** *(Nguyễn Văn Linh)* Cho tam giác nhọn $$ABC$$ nội tiếp đường tròn $$(O)$$, với $$I$$ là tâm đường tròn nội tiếp. Gọi $$R$$ và $$S$$ theo thứ tự là đối xứng của $$O$$ qua $$BI$$ và $$CI$$. Chứng minh rằng $$RS$$ chia đôi $$BC$$ khi và chỉ khi $$OI \parallel BC$$.

*Lời giải.* (xem h.5).

![Hình 5: Ví dụ 3 - RS chia đôi BC khi và chỉ khi OI song song BC](/public/epsilon/so-15/figures/fig12-5.svg)

*Chiều thuận.* Giả sử $$RS$$ chia đôi $$BC$$. Gọi $$H$$ là trực tâm của tam giác $$ABC$$, $$M$$ là trung điểm của $$BC$$.

Áp dụng định lí Menelaus cho tam giác $$BCH$$ với cát tuyến $$\overline{RSM}$$ ta có

$$\frac{\overline{RH}}{\overline{RB}} \cdot \frac{\overline{MB}}{\overline{MC}} \cdot \frac{\overline{SC}}{\overline{SH}} = 1,$$

từ đó chú ý rằng $$BR = CS = R_{(O)}$$, ta thu được $$SH = RH$$.

Lại có $$IR = IO = IS$$ nên $$\triangle RHI = \triangle SHI$$ (c.c.c). Suy ra $$HI$$ là phân giác ngoài góc của $$\widehat{BHC}$$. Suy ra $$\widehat{AIH} = 90^\circ$$.

Gọi $$T$$ là trung điểm $$AH$$, $$D$$ là hình chiếu của $$I$$ trên $$BC$$, $$ID$$ cắt $$AO$$ tại $$D'$$.

Ta có $$TA = TI = TH$$, suy ra $$\widehat{TIA} = \widehat{TAI} = \widehat{OAI}$$, suy ra $$IT \parallel AD'$$. Suy ra $$ATID'$$ là hình bình hành.

Ta thu được $$ID' = AT = \frac{1}{2}AH = OM$$. Suy ra $$D'O \mathrel{=\parallel} IM$$, từ đó $$T, I, M$$ thẳng hàng hay $$IM \parallel AO$$, hay $$AO$$ đi qua tiếp điểm $$K$$ của đường tròn bàng tiếp góc $$A$$ với $$BC$$.

Lại có $$MK = MD$$ nên $$OM = ID' = ID$$. Vậy $$OI \parallel BC$$.

*Chiều đảo.* Giả sử $$OI \parallel BC$$. Xin đưa ra hai cách giải như sau:

- **Cách 1.** Gọi $$D'$$ là đối xứng của $$D$$ qua $$I$$. Ta có $$OM = ID = \frac{1}{2}DD'$$ nên $$D'O \parallel IM$$. Lại có $$AD'$$ đi qua tiếp điểm $$K$$ của đường tròn bàng tiếp góc $$A$$ với $$BC$$ và $$MI \parallel D'K$$, suy ra $$O$$ thuộc $$AK$$.

  Gọi $$T$$ là giao điểm của $$MI$$ và $$AH$$. Ta có $$ATID'$$ là hình bình hành có $$AI$$ là phân giác $$\widehat{TAD'}$$ nên nó là hình thoi. Suy ra $$TA = TI = ID' = OM = \frac{1}{2}AH$$. Suy ra $$\widehat{AIH} = 90^\circ$$. Từ đó $$HI$$ là phân giác ngoài của $$\widehat{BHC}$$.

  Ta có $$\widehat{IRH} = \widehat{IOB} = \widehat{OBC} = \widehat{ABH}$$. Tương tự, $$\widehat{ISH} = \widehat{ACH}$$, suy ra $$\widehat{IRH} = \widehat{ISH}$$. Từ đó, dễ thấy $$\triangle HIR = \triangle HIS$$ (g.c.g). Suy ra $$HR = HS$$. Qua $$C$$ kẻ đường song song với $$RS$$ cắt $$BH$$ tại $$G$$. Từ đó tam giác $$HRS$$ cân tại $$H$$ nên tam giác $$HGC$$ cân tại $$H$$, suy ra $$BR = CS = RG$$. Vậy $$RS$$ là đường trung bình tam giác $$BGC$$, suy ra $$RS$$ chia đôi $$BC$$.

- **Cách 2.** Gọi $$J$$ là điểm đối xứng của $$I$$ qua $$O$$; và $$Y, Z, M$$ theo thứ tự là trung điểm của $$IB, IC, BC$$.

  Do $$OI \parallel BC$$ và $$OB = OC$$ nên $$BIJC$$ là hình thang cân.

  Xét phép vị tự $$\mathcal{H}_I^{\frac{1}{2}}$$, tâm $$I$$ với tỉ số $$\frac{1}{2}$$. Ta có

  $$\mathcal{H}_I^{\frac{1}{2}} : B \mapsto Y, \, C \mapsto Z, \, J \mapsto O.$$

  Ta thu được $$IOZY$$ là hình thang cân, suy ra $$O$$ nằm trên đường tròn ngoại tiếp tam giác $$IYZ$$. Ta có $$R, S, M$$ lần lượt là điểm đối xứng của $$O$$ qua $$IY, IZ, YZ$$ nên $$R, S, M$$ thẳng hàng trên đường thẳng Steiner của $$O$$ ứng với tam giác $$IYZ$$. Vậy $$R, S, M$$ thẳng hàng (đpcm). $$\square$$

**Nhận xét.** $$I$$ là trực tâm của tam giác $$HRS$$ (chứng minh xem như bài tập). Hơn nữa, ví dụ 3 còn có liên quan đến bài tập 11.

---

**Ví dụ 4.** Cho tam giác nhọn $$ABC$$ với $$H, O$$ và $$I$$ thứ tự là trực tâm, tâm đường tròn ngoại tiếp và tâm đường tròn nội tiếp. Gọi $$K = BH \cap CO$$ và $$L = CH \cap BO$$ *(ghi chú: đề gốc ghi $$CH \cap CO$$ là lỗi in, đúng là $$CH \cap BO$$)*. Chứng minh rằng $$OI \parallel BC$$ khi và chỉ khi tứ giác $$OKHL$$ ngoại tiếp.

*Lời giải.* (xem h.6).

![Hình 6: Ví dụ 4 - Tứ giác OKHL ngoại tiếp đường tròn tâm I](/public/epsilon/so-15/figures/fig12-6.svg)

*Chiều thuận.* Giả sử $$OI \parallel BC$$. Chú ý rằng tam giác $$OBC$$ cân tại $$O$$ nên $$OI$$ là phân giác ngoài của $$\widehat{BOC}$$. Ta lại có $$BI$$ là phân giác $$\widehat{OBH} \equiv \widehat{OBL}$$, và $$CI$$ là phân giác $$\widehat{OCH} \equiv \widehat{OCK}$$. Suy ra $$I$$ là tâm đường tròn nội tiếp của tam giác $$OBL$$ và là tâm đường bàng tiếp góc $$C$$ của tam giác $$OCK$$ *(hoặc tương tự với $$OBK, OCL$$)*. Từ đó suy ra $$I$$ là tâm đường tròn nội tiếp tứ giác $$OKHL$$ hay tứ giác $$OKHL$$ ngoại tiếp.

*Chiều đảo.* Giả sử tứ giác $$OKHL$$ ngoại tiếp. Khi đó tâm đường tròn nội tiếp của tứ giác $$OKHL$$ phải thuộc các phân giác của các góc $$\widehat{OBH}$$ và $$\widehat{OCH}$$. Suy ra $$I$$ là tâm đường tròn nội tiếp của tứ giác $$OKHL$$. Từ đó $$IO$$ là phân giác ngoài của $$\widehat{BOC}$$. Kết hợp với $$OB = OC$$ suy ra $$OI \parallel BC$$. $$\square$$

**Nhận xét.** Từ ví dụ 4, chúng ta suy ra kết quả sau đây: $$OI \parallel BC$$ khi và chỉ khi $$HB + HC = 2R_{(O)}$$. Hơn nữa, dựa vào ví dụ 4, chúng ta sẽ có chứng minh khác cho kết quả 4: $$OI \parallel BC$$ khi và chỉ khi $$\widehat{AIH} = 90^\circ$$.

---

**Ví dụ 5.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ và ngoại tiếp đường tròn $$(I)$$ thỏa mãn $$OI \parallel BC$$. Gọi $$Q$$ là trung điểm cung lớn $$BC$$ của $$(O)$$. Kí hiệu $$(Q)$$ là đường tròn tâm $$Q$$ và đi qua $$O$$. Chứng minh rằng các tiếp tuyến chung ngoài của hai đường tròn $$(I)$$ và $$(Q)$$ cắt nhau trên $$(O)$$.

*Lời giải.* Gọi $$P$$ là giao của $$AI$$ và $$(O)$$ khác $$A$$; $$(I)$$ tiếp xúc với $$BC$$ tại $$D$$; và $$D'$$ đối xứng của $$D$$ qua $$I$$; đường cao kẻ từ đỉnh $$A$$ của tam giác cắt lại $$(O)$$ tại $$R$$ (xem h.7).

![Hình 7: Ví dụ 5 - Tiếp tuyến chung ngoài của (I) và (Q) cắt nhau tại R trên (O)](/public/epsilon/so-15/figures/fig12-7.svg)

Ta có $$D'$$ thuộc $$(I)$$ và hơn nữa, theo như ví dụ 3, ta có $$D'$$ thuộc $$AO$$. Chú ý rằng $$OI \parallel BC \perp AR$$ nên $$OI$$ là trung trực của $$AR$$. Từ đó $$D'$$ đối xứng với $$D$$ qua $$OI$$. Qua phép đối xứng $$OI$$, từ $$D' \in AO$$, suy ra $$D \in RO$$.

Lại có $$PQ$$ là trung trực của $$BC$$ nên $$QO \parallel ID$$ ($$\perp BC$$).

Cuối cùng, dễ thấy tứ giác $$AQOI$$ nội tiếp đường tròn đường kính $$QI$$ nên $$\widehat{OQI} = \widehat{OAI} = \widehat{IAR} = \widehat{PAR} = \widehat{PQR}$$. Do đó hai đường thẳng $$QI$$ và $$QR$$ trùng nhau hay $$QI$$ đi qua $$R$$. Vì vậy theo định lí Thales, ta có

$$\frac{R_{(I)}}{QO} = \frac{ID}{QO} = \frac{RI}{RQ}.$$

Do đó $$R$$ là tâm vị tự ngoài của hai đường tròn $$(I)$$ và $$(Q)$$. Từ đó ta có kết luận cho ví dụ 5.

**Nhận xét.** Từ cách chứng minh, ta cũng có được $$R$$ là tiếp điểm của đường tròn $$A$$-mixtilinear nội và đường tròn $$(O)$$ của tam giác $$ABC$$. Bạn đọc hãy tự kiểm chứng điều này. Hơn nữa, dễ dàng nhận thấy mô hình ví dụ này có tính chất nhận đường thẳng $$OI$$ làm trục đối xứng, điều này suy ra đường tròn tâm $$P$$ bán kính $$PO$$ tiếp xúc với hai đường thẳng $$AB$$ và $$AC$$.

---

**Ví dụ 6.** Cho tam giác $$ABC$$ không cân tại $$A$$, nội tiếp đường tròn $$(O)$$ và ngoại tiếp đường tròn $$(I)$$ thỏa mãn $$OI \parallel BC$$. Các điểm $$P, Q$$ khác $$A$$, theo thứ tự thuộc $$CA, AB$$ sao cho $$BP = BA$$ và $$CQ = CA$$. Gọi $$M, N$$ theo thứ tự là trung điểm của $$CP$$ và $$BQ$$. Chứng minh rằng đường thẳng Euler của tam giác $$AMN$$ đi qua $$I$$.

*Lời giải.* Giả sử các đường cao $$BE, CF$$ của tam giác $$ABC$$ cắt nhau tại $$H$$; gọi $$D$$ là trung điểm $$BC$$; $$O'$$ đối xứng với $$O$$ qua $$BC$$; $$J$$ là trung điểm của $$OH$$ cũng là tâm đường tròn Euler của tam giác $$ABC$$; và gọi $$K$$ là trực tâm của tam giác $$DEF$$ (xem h.8).

Ta có $$\overrightarrow{OO'} = 2\overrightarrow{OD} = \overrightarrow{AH}$$. Do đó $$J$$ cũng là trung điểm của $$AO'$$.

Ta có kết quả quen thuộc sau đây: $$DE, DF$$ là các tiếp tuyến của đường tròn ngoại tiếp của tam giác $$AEF$$. Suy ra $$\widehat{DFE} = \widehat{FAE}$$. Chú ý rằng $$DM \parallel BP$$, $$BP = AB$$ và $$K$$ là trực tâm của tam giác $$DEF$$. Ta có

$$\widehat{DME} = \widehat{BPA} = \widehat{BAP} = \widehat{FAE} = \widehat{DFE} = 180^\circ - \widehat{DKE}.$$

Suy ra tứ giác $$DMEK$$ nội tiếp. Chú ý rằng $$DK \perp EF$$. Từ đó

$$\widehat{AMK} = \widehat{EMK} = \widehat{EDK} = 90^\circ - \widehat{DFE} = 90^\circ - \widehat{FAM}.$$

Suy ra $$MK \perp AF \equiv AN$$. Tương tự, $$NK \perp AM$$. Từ đó $$K$$ cũng là trực tâm của tam giác $$AMN$$.

![Hình 8: Ví dụ 6 - Đường thẳng Euler KJ của tam giác AMN đi qua I](/public/epsilon/so-15/figures/fig12-8.svg)

Mặt khác, $$\widehat{BPA} = \widehat{CQB} = \widehat{BAC} = 180^\circ - \widehat{BHC}$$ nên các điểm $$P, Q$$ cùng nằm trên đường tròn ngoại tiếp tam giác $$BCH$$. Hơn nữa theo kết quả quen thuộc thì $$O'$$ là tâm đường tròn ngoại tiếp của tam giác $$BCH$$. Từ đó vì $$M, N$$ là trung điểm của các đoạn thẳng $$CP$$ và $$BQ$$ nên $$OM \perp AM$$ và $$O'N \perp AN$$. Từ đó chú ý $$J$$ là trung điểm $$AO'$$. Ta nhận được $$J$$ là tâm đường tròn ngoại tiếp tam giác $$AMN$$.

Từ đó $$KJ$$ là đường thẳng Euler của tam giác $$AMN$$. Chú ý tam giác $$DEF$$ cân tại $$D$$ nên $$D \in KJ$$ hay nói cách khác đường thẳng Euler của tam giác $$AMN$$ chính là trung trực của $$EF$$. Mà chú ý rằng $$AI \perp HI$$ nên $$I$$ thuộc đường tròn ngoại tiếp tam giác $$AEF$$ và do $$AI$$ là phân giác của $$\widehat{EAF}$$ nên $$IE = IF$$.

Vậy nên $$I$$ nằm trên trung trực của $$EF$$ hay đường thẳng Euler của tam giác $$AMN$$ đi qua điểm $$I$$ (đpcm). $$\square$$

**Nhận xét.** Thực chất ta có bài toán tổng quát trong tam giác $$ABC$$ bất kì là đường thẳng Euler của tam giác $$AMN$$ chia đôi đoạn $$BC$$. Từ đó, đường thẳng Euler của tam giác $$AMN$$ đi qua $$I$$ khi và chỉ khi $$OI \parallel BC$$. Ngoài ra, đổi mô hình, chúng ta sẽ nhận được bài tập 14.

---

**Ví dụ 7.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ và ngoại tiếp đường tròn $$(I)$$ thỏa mãn $$OI \parallel BC$$. Gọi $$X, Y, Z$$ thứ tự là tiếp điểm của $$BC, CA, AB$$ và $$(I)$$. Chứng minh rằng đường tròn Euler của tam giác $$XYZ$$ tiếp xúc với trung trực của $$IX$$.

*Lời giải.* Gọi $$(N), K$$ theo thứ tự là đường tròn Euler và trực tâm của tam giác $$XYZ$$; và gọi $$L, M$$ thứ tự là trung điểm của $$KX$$ và $$IX$$ (xem h.9).

Ta có các kết quả quen thuộc sau: $$L$$ nằm trên $$(N)$$; và $$OI$$ là đường thẳng Euler của tam giác $$XYZ$$.

Do đó $$K \in OI$$. Suy ra $$ML \parallel IK \equiv OI \parallel BC \perp IX$$ và $$NL \parallel XM \perp OI \equiv KI$$. Do đó $$LM$$ là trung trực của $$IX$$ và $$NL \perp ML$$. Điều này chứng tỏ trung trực của $$IX$$ tiếp xúc với $$(N)$$ tại $$L$$, ta có đpcm. $$\square$$

**Nhận xét.** Bạn đọc hãy chứng minh chiều ngược lại của ví dụ 7 vẫn đúng.

![Hình 9: Ví dụ 7 - Đường tròn Euler (N) của tam giác XYZ tiếp xúc với trung trực LM của IX](/public/epsilon/so-15/figures/fig12-9.svg)

---

Bài viết được tác giả lấy cảm hứng từ một bài G3 IMOSL 2012 [8], sau đó qua tìm hiểu được biết về lớp tam giác này đã được Leon Bankoff đề xuất lần đầu tiên. Các bạn có thể tìm hiểu thêm một số hệ thức liên quan đến lớp tam giác này tại bài viết tại [7] của tác giả Chris Fisher. Qua đây, tác giả bài viết cũng xin cảm ơn người em Nguyễn Văn Linh đã trao đổi nhiều với tác giả về lớp tam giác này để tác giả có thể phát hiện được nhiều hơn các tính chất hình học của nó. Và đặc biệt tác giả xin cảm ơn thầy Trần Nam Dũng đã dìu dắt, tạo điều kiện để tác giả giới thiệu bài viết đến với mọi người.

Cuối cùng tác giả đề xuất thêm các kết quả hình học khác ở phần bài tập đề nghị để các bạn tìm hiểu thêm.

## 3. Bài tập đề nghị

**Bài tập 1.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ và ngoại tiếp đường tròn $$(I)$$. Gọi $$R, r$$ và $$r_a$$ theo thứ tự là các bán kính đường tròn ngoại tiếp, đường tròn nội tiếp và đường tròn bàng tiếp đối diện đỉnh $$A$$ của tam giác $$ABC$$. Chứng minh rằng $$OI \parallel BC$$ khi và chỉ khi $$r + r_a = 2R$$.

**Bài tập 2.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ và ngoại tiếp đường tròn $$(I)$$ thỏa mãn $$OI \parallel BC$$. Đường kính $$AA'$$ của $$(O)$$ cắt $$BC$$ tại $$W$$. Chứng minh rằng $$A'W$$ bằng bán kính của $$(I)$$.

**Bài tập 3.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ và ngoại tiếp đường tròn $$(I)$$ thỏa mãn $$OI \parallel BC$$. Gọi $$H$$ là trực tâm và $$I_a$$ là tâm đường tròn bàng tiếp góc $$A$$ của tam giác $$ABC$$. Chứng minh rằng đường thẳng Euler tam giác $$BCI_a$$ song song với $$HI$$.

**Bài tập 4.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ ngoại tiếp đường tròn $$(I)$$, có các đường cao $$BE$$ và $$CF$$ cắt nhau tại $$H$$. $$M$$ là trung điểm cạnh $$BC$$ của tam giác. $$I_1$$ và $$I_2$$ thứ tự là tâm đường tròn nội tiếp các tam giác $$MBF$$ và $$MCE$$. Biết rằng $$\widehat{AHI} = 90^\circ$$ *(hoặc $$\widehat{AIH} = 90^\circ$$)*. Chứng minh rằng đường thẳng nối trung điểm của $$HI$$ và $$I_1 I_2$$ đi qua $$M$$.

**Bài tập 5.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ có các đường cao $$BE$$ và $$CF$$. $$M$$ là trung điểm cạnh $$BC$$ của tam giác. $$I_1$$ và $$I_2$$ thứ tự là tâm đường tròn nội tiếp các tam giác $$MBF$$ và $$MCE$$. $$N$$ là tâm đường tròn ngoại tiếp tam giác $$AEF$$; và $$P$$ là tâm đường tròn bàng tiếp góc $$N$$ của tam giác $$NI_1I_2$$. Biết rằng tâm đường tròn bàng tiếp đối diện đỉnh $$A$$ của tam giác $$AEF$$ nằm trên cạnh $$BC$$. Chứng minh rằng $$P$$ nằm trên $$(O)$$ và trực tâm tam giác $$PI_1I_2$$ nằm trên $$BC$$.

**Bài tập 6.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ và ngoại tiếp đường tròn $$(I)$$ thỏa mãn $$OI \parallel BC$$. $$BE$$ và $$CF$$ là các đường cao, và $$M$$ là trung điểm cạnh $$BC$$ của tam giác. $$I_1$$ và $$I_2$$ thứ tự là tâm đường tròn nội tiếp các tam giác $$MBF$$ và $$MCE$$. $$P$$ là trung điểm cung nhỏ $$BC$$ của $$(O)$$. Đường tròn ngoại tiếp các tam giác $$PBI_1$$ và $$PCI_2$$ theo thứ tự cắt $$AB$$ và $$AC$$ tại $$R$$ và $$S$$ khác $$A$$. Chứng minh rằng $$RS$$ là đường thẳng Euler của tam giác $$PI_1I_2$$.

**Bài tập 7.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ và ngoại tiếp đường tròn $$(I)$$ thỏa mãn $$OI \parallel BC$$. $$BE$$ và $$CF$$ là các đường cao, và $$M$$ là trung điểm cạnh $$BC$$ của tam giác. $$I_1$$ và $$I_2$$ thứ tự là tâm đường tròn nội tiếp các tam giác $$MBF$$ và $$MCE$$. Chứng minh rằng giao điểm của $$EF$$ và $$BC$$ nằm trên dây cung chung của $$(O)$$ và đường tròn ngoại tiếp tam giác $$II_1I_2$$.

**Bài tập 8.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ và ngoại tiếp đường tròn $$(I)$$ thỏa mãn $$OI \parallel BC$$. $$(I)$$ tiếp xúc $$CA$$ và $$AB$$ thứ tự tại $$Y$$ và $$Z$$. Gọi $$P$$ là trung điểm cung nhỏ $$BC$$ của $$(O)$$. Các tiếp tuyến kẻ từ $$P$$ tới $$(I)$$ cắt $$(O)$$ thứ tự tại $$U$$ và $$V$$ khác $$P$$. Chứng minh rằng đường thẳng $$UV$$ đi qua trực tâm của tam giác $$AYZ$$.

**Bài tập 9.** Cho tam giác $$ABC$$ ngoại tiếp đường tròn $$(I)$$. Các đường cao $$AD, BE$$ và $$CF$$ cắt nhau tại $$H$$. Gọi $$(J_1)$$ và $$(J_2)$$ thứ tự là đường tròn nội tiếp các tam giác $$BDF$$ và $$CDE$$. Biết rằng $$\widehat{AIH} = 90^\circ$$. Chứng minh rằng $$H$$ nằm trên tiếp tuyến chung ngoài của hai đường tròn $$(J_1)$$ và $$(J_2)$$.

**Bài tập 10.** Cho tam giác nhọn $$ABC$$ không cân tại $$A$$ ngoại tiếp đường tròn $$(I)$$, có các đường cao $$AD, BE$$ và $$CF$$ cắt nhau tại $$H$$. Gọi $$(K_1), (K_2), (K_3)$$ theo thứ tự là đường tròn nội tiếp các tam giác $$AEF, BFD, CDE$$. Biết rằng tâm đường tròn bàng tiếp đối diện đỉnh $$A$$ của tam giác $$AEF$$ nằm trên cạnh $$BC$$.

(a) Chứng minh rằng đường tròn ngoại tiếp tam giác $$HI_1I_2$$ tiếp xúc với $$(O)$$.
(b) Chứng minh rằng $$H$$ nằm trên một tiếp tuyến chung của $$(K_2)$$ và $$(K_3)$$.
(c) Chứng minh rằng đường tròn ngoại tiếp tam giác $$K_1K_2K_3$$ tiếp xúc với $$BC$$.

**Bài tập 11.** Cho tam giác nhọn $$ABC$$ ngoại tiếp đường tròn $$(I)$$ và trực tâm $$H$$ của tam giác thỏa mãn $$\widehat{AIH} = 90^\circ$$. Gọi $$M$$ là trung điểm cạnh $$BC$$. Đường thẳng $$IM$$ cắt $$BH, CH$$ thứ tự tại $$P$$ và $$Q$$. Gọi $$J$$ là tâm đường tròn bàng tiếp góc $$H$$ của tam giác $$HPQ$$. Chứng minh rằng $$JB = JC$$ và trực tâm tam giác $$JPQ$$ nằm trên $$OI$$.

**Bài tập 12.** Cho tam giác nhọn $$ABC$$ nội tiếp đường tròn $$(O)$$ và ngoại tiếp đường tròn $$(I)$$ thỏa mãn $$OI \parallel BC$$. Gọi $$H$$ là trực tâm của tam giác và $$D$$ là tiếp điểm của $$(I)$$ với $$BC$$. Chứng minh rằng tứ giác $$AHDO$$ là hình thang ngoại tiếp.

**Bài tập 13.** Cho tam giác nhọn $$ABC$$ ngoại tiếp đường tròn $$(I)$$. Các đường cao $$BE$$ và $$CF$$ cắt nhau tại $$H$$. Gọi $$M$$ là trung điểm của $$BC$$. Đường thẳng qua $$A$$ song song với $$BC$$ cắt $$ME$$ và $$MF$$ thứ tự tại $$K$$ và $$L$$. Biết $$AI \perp HI$$, chứng minh rằng tiếp tuyến chung khác $$KL$$ của đường tròn nội tiếp các tam giác $$AEK$$ và $$AFL$$ tiếp xúc với $$(I)$$.

**Bài tập 14.** Cho tam giác nhọn $$ABC$$ với $$H$$ và $$I$$ là trực tâm và tâm đường tròn nội tiếp của tam giác. Gọi $$K, L$$ thứ tự là đối xứng của $$H$$ qua $$CA, AB$$; và gọi $$M, N$$ thứ tự là trung điểm của $$HK$$ và $$HL$$. Biết rằng $$\widehat{AIH} = 90^\circ$$, chứng minh rằng đường thẳng Euler của tam giác $$HMN$$ đi qua $$I$$.

**Bài tập 15.** Cho tam giác nhọn $$ABC$$ nội tiếp đường tròn $$(O)$$ với $$I, J$$ theo thứ tự là tâm đường tròn nội tiếp và bàng tiếp đối diện đỉnh $$A$$ của tam giác thỏa mãn $$OI \parallel BC$$. Giả sử $$AO$$ cắt $$BC$$ tại $$R$$ và cắt lại $$(O)$$ tại $$A'$$. Gọi $$K$$ là giao điểm của $$AI$$ và $$BC$$. Gọi $$(S)$$ là đường tròn qua $$J$$ đồng thời tiếp xúc với $$BC$$ tại $$K$$; và gọi $$(R)$$ là đường tròn tâm $$R$$ và đi qua $$A'$$. Chứng minh rằng các tiếp tuyến chung ngoài của hai đường tròn $$(R)$$ và $$(S)$$ cắt nhau trên $$(O)$$.

## Tài liệu

1. AoPS, topic: *Line IO parallel to a side*, `https://artofproblemsolving.com/community/c6h593759p3521145`.
2. AoPS, topic: *Two parallel lines*, `https://artofproblemsolving.com/community/c6h1140457p5352993`.
3. AoPS, topic: *Geometry where incenter and circumcenter is parallel*, `https://artofproblemsolving.com/community/c6h1652476p10457516`.
4. AoPS, topic: *AD+BC=AB in a cyclic quadrilateral*, `https://artofproblemsolving.com/community/c6h60782p366584`.
5. AoPS, topic: *Problem 5 (Second Day)*, `https://artofproblemsolving.com/community/c6h14092p99759`.
6. AoPS, topic: *Geolympiad Summer 2015, p5: Isogonal Conjugates Property*, `https://artofproblemsolving.com/community/c7419h1138166_geolympiad_summer_2015_5_isogonal_conjugates_property`.
7. J. Chris Fisher, *Triangles for Which OI Is Parallel to a Side*, Crux Mathematicorum, Vol. 38(4), April 2012.
8. AoPS, topic: *IMO Shortlist 2012, Geometry 3*, `https://artofproblemsolving.com/community/c6h546177p3160579`.
9. R. Sivaramakrishnan, *Problem 758*, Mathematics Magazine, 43:5 (Nov. 1970) 285–286. Solution by Leon Bankoff (Appeared in Mar. 1970).
