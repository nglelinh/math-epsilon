---
layout: epsilon_article
issue_slug: "so-16"
slug: "12-mot-so-van-de-ve-cac-duong-tron-mixtillinear-va-thebault"
section: "Hình học"
title: "Một số vấn đề về các đường tròn Mixtillinear và Thébault"
author: "Lê Xuân Hoàng"
pages: "148–152"
year: 2019
lang: vi
permalink: /epsilon/so-16/mot-so-van-de-ve-cac-duong-tron-mixtillinear-va-thebault/
---

*Lê Xuân Hoàng*

## Tóm tắt

Sau đây là một số vấn đề phát triển trên cấu hình các đường tròn Mixtillinear và Thébault. Đây là một cấu hình thú vị và có nhiều ứng dụng trong giải toán.

**Bài toán 1 (Lê Xuân Hoàng).** Cho $$\triangle ABC$$ nội tiếp $$(O)$$, ngoại tiếp $$(I)$$. $$X$$ là một điểm bất kỳ trên đường thẳng $$BC$$. Đường thẳng qua $$I$$ vuông góc $$IX$$ cắt tiếp tuyến song song $$BC$$ của $$(I)$$ tại $$Y$$. $$AY$$ cắt $$(O)$$ tại $$Z$$ khác $$A$$. Chứng minh rằng $$XZ$$ đi qua tiếp điểm của đường tròn $$A$$-Mixtilinear nội tiếp của $$\triangle ABC$$ với $$(O)$$.

![Cấu hình đường tròn A-Mixtilinear nội tiếp tam giác ABC với các điểm X, Y, Z](/public/epsilon/so-16/figures/fig12-1.svg)

*Chứng minh.* Gọi $$R$$ là giao điểm của $$AY, BC$$. $$D, E, F$$ lần lượt là tiếp điểm của $$(I)$$ với $$BC, CA, AB$$. $$D'$$ đối xứng $$D$$ qua $$I$$. $$T$$ là tiếp điểm của đường tròn $$A$$-Mixtilinear nội tiếp của $$\triangle ABC$$ với $$(O)$$. Tiếp tuyến tại $$D'$$ của $$(I)$$ giao $$CA, AB$$ lần lượt tại $$K, L$$.

Theo tính chất của đường tròn mixtilinear, $$TA, TD$$ đẳng giác trong góc $$\angle BTC$$. Sử dụng các cặp tam giác đồng dạng ($$\triangle ILD' \sim \triangle BID$$, $$\triangle IKD' \sim \triangle CID$$, $$\triangle IYD' \sim \triangle XID$$) và hệ thức $$\frac{TB}{TC} = \frac{AB}{CD} \cdot \frac{BD}{AC}$$, ta có thể chứng minh $$X, T, Z$$ thẳng hàng bằng cách chỉ ra

$$\frac{XB}{XC} = \frac{TB}{TC} \cdot \frac{ZB}{ZC}$$

với việc thực hiện biến đổi tương đương:

$$\begin{aligned}
\frac{ZB}{ZC} &= \frac{RB}{RC} \cdot \frac{AC}{AB} \\
&= \frac{YL}{YK} \cdot \frac{AC}{AB} = \frac{LD' - YD'}{YD' + KD'} \cdot \frac{AC}{AB} \\
&= \frac{\frac{r^2}{BD} - \frac{r^2}{XD}}{\frac{r^2}{XD} + \frac{r^2}{CD}} \cdot \frac{AC}{AB} = \frac{XB}{XD \cdot BD} \cdot \frac{XD \cdot CD}{XC} \cdot \frac{AC}{AB} \\
&= \frac{XB}{XC} \cdot \frac{CD}{BD} \cdot \frac{AC}{AB} = \frac{XB}{XC} \cdot \frac{TC}{TB}.
\end{aligned}$$

Như vậy ta có được điều phải chứng minh. $$\square$$

*Nhận xét.* Bài toán 1 ở trên là một bài toán đặc trưng cho phương pháp biến đổi tỉ số trong giải toán hình học phẳng. Bài toán tuy phát biểu khá đơn giản nhưng có một số hệ quả thú vị.

Ta sẽ cùng đến với một kết quả khá hay trên mô hình của đường tròn Thébault - dạng tổng quát của đường tròn Mixtillinear.

**Bài toán 2 (Trần Quân).** Cho $$\triangle ABC$$ có tâm ngoại tiếp $$O$$. $$(K)$$ là một đường tròn đi qua $$B, C$$. $$(J)$$ là đường tròn tiếp xúc $$AB, AC$$ và tiếp xúc trong với $$(K)$$. $$D$$ là điểm chính giữa cung $$BC$$ của $$(K)$$ sao cho $$A, D$$ khác phía so với $$BC$$. Lấy điểm $$E$$ trên $$AO$$ sao cho $$DE$$ vuông góc với $$AJ$$. Chứng minh rằng đường tròn đường kính $$AE$$ tiếp xúc $$(J)$$.

![Cấu hình đường tròn Thébault (J) tiếp xúc AB, AC và tiếp xúc trong với (K)](/public/epsilon/so-16/figures/fig12-2.svg)

*Chứng minh.* Gọi tiếp điểm của $$(J)$$ và $$(K)$$ là $$R$$. $$I$$ là tâm nội tiếp $$\triangle ABC$$. $$(J)$$ tiếp xúc với $$CA, AB$$ lần lượt tại $$G, F$$. $$GF$$ cắt $$AJ$$ tại $$N$$, $$DE$$ cắt $$AJ$$ tại $$H$$, $$DE$$ cắt $$AB$$ tại $$L$$. $$M$$ là điểm chính giữa cung $$BC$$ không chứa $$A$$ của $$(O)$$. $$U$$ đối xứng với $$D$$ qua $$K$$.

Ta có:

$$\begin{aligned}
\angle BLD &= 90^\circ - \angle BAH \\
&= 90^\circ - \frac{1}{2}\angle BAC \\
&= \angle BMO = 180^\circ - \angle BMD.
\end{aligned}$$

Điều này dẫn đến các điểm $$B, L, D, M$$ đồng viên và $$\angle BLM = \angle BDM$$. Mà theo định lý Protasov và chứng minh, ta có $$R, I, U$$ thẳng hàng và $$B, R, I, F$$ đồng viên. Do đó $$\angle BLM = \angle BDM = \angle BRI = \angle AFI$$ nên $$LM$$ song song với $$FI$$. Theo định lý Thales:

$$\frac{AN}{AH} = \frac{AF}{AL} = \frac{AI}{AM} \iff \frac{AI}{AN} = \frac{AM}{AH}.$$

Như vậy phép vị tự tâm $$A$$ biến $$(O)$$ thành $$(AE)$$ sẽ biến $$M$$ thành $$H$$, biến $$I$$ thành $$N$$ – tức là đường tròn $$(J)$$ là ảnh của đường tròn $$A$$-Mixtillinear nội tiếp qua phép vị tự này, do vậy $$(AE)$$ tiếp xúc $$(J)$$. $$\square$$

Từ bài toán 2 ta sẽ chứng minh một định lý nổi tiếng của hình học phẳng.

**Bài toán 3 (Feuerbach).** Trong một tam giác, đường tròn chín điểm tiếp xúc trong với đường tròn nội tiếp.

![Chứng minh định lý Feuerbach thông qua đường tròn Thébault](/public/epsilon/so-16/figures/fig12-3.svg)

*Chứng minh.* Chứng minh dưới đây phụ thuộc vào hình vẽ.

Gọi $$H$$ là trực tâm $$\triangle ABC$$. $$(J)$$ tiếp xúc $$CA, AB$$ và tiếp xúc $$(BHC)$$. $$M, N$$ lần lượt là điểm chính giữa các cung $$BC$$ không chứa $$A$$ và cung $$BC$$ chứa $$A$$ của $$(O)$$. $$E, F$$ lần lượt là đối xứng của $$M, N$$ qua $$BC$$. $$I$$ là tâm nội tiếp của $$\triangle ABC$$. $$NI$$ cắt lại $$(O)$$ tại $$T$$ khác $$N$$. Đường thẳng qua $$F$$ vuông góc $$AI$$ cắt $$AI, AO$$ lần lượt tại $$K, G$$. $$L$$ là hình chiếu của $$G$$ lên $$AT$$, đường tròn nội tiếp $$(I)$$ tiếp xúc $$BC$$ tại $$D$$ và gọi $$D'$$ đối xứng $$D$$ qua $$NI$$. Khi đó ta sẽ chỉ ra những điều sau:

- $$\frac{TL}{TA} = \cos(\angle A)$$.
- $$D'$$ thuộc $$AT$$ và $$\frac{TD}{TA} = \left(\cos\left(\angle \frac{A}{2}\right)\right)^2 \Rightarrow D'L = D'A$$.
- Theo bài toán 2, ta có $$(ALG)$$ tiếp xúc $$(J)$$ suy ra $$(J)$$ là ảnh của $$(I)$$ qua phép vị tự tâm $$A$$ tỉ số $$2$$.

Từ đó ta thu được điều phải chứng minh. $$\square$$

Sau đây sẽ là một số kết quả hay trên cấu hình về các đường tròn Thébault và mixtillinear mà tác giả sáng tác và sưu tầm. Hy vọng các bạn sẽ tìm ra thêm những kết quả đẹp hơn nữa trên cấu hình mới mẻ và thú vị này.

**Bài toán 4.** Cho $$\triangle ABC$$ cố định nội tiếp $$(O)$$, ngoại tiếp $$(I)$$. $$P$$ bất kì trên $$(O)$$. Hai tiếp tuyến từ $$P$$ tới $$(I)$$ cắt tiếp tuyến song song $$BC$$ của $$(I)$$ lần lượt tại $$X, Y$$. Chứng minh rằng $$(PXY)$$ tiếp xúc với một đường tròn cố định khi $$P$$ di chuyển trên $$(O)$$.

*(Bạn hãy tìm mở rộng cho bài toán này!)*

**Bài toán 5 (Yetti).** Cho $$\triangle ABC$$ cố định nội tiếp $$(O)$$, ngoại tiếp $$(I)$$ và $$P$$ bất kì trên mặt phẳng sao cho $$P$$ không nằm trong $$(I)$$. $$AP$$ cắt $$(O)$$ tại $$K$$ khác $$A$$. Tiếp tuyến từ $$P$$ của $$(I)$$ cắt $$BC$$ lần lượt tại $$X, Y$$. Chứng minh rằng $$(KXY)$$ đi qua một điểm cố định khi $$P$$ di chuyển.

**Bài toán 6 (Lê Xuân Hoàng).** Cho $$\triangle ABC$$. $$E$$ bất kì trên $$CA$$. Gọi $$(J)$$ là đường tròn tiếp xúc với hai cạnh $$CA, AB$$ và tiếp xúc trong với $$(BEC)$$ tại $$T$$. Một đường tròn $$(K)$$ bất kì đi qua $$B, C$$ và $$(L)$$ là đường tròn tiếp xúc với hai cạnh $$CA, AB$$ và tiếp xúc trong với $$(K)$$ tại $$R$$. Tiếp tuyến tại $$R$$ của $$(K)$$ cắt $$BC$$ tại $$S$$. $$ST$$ cắt $$(BEC)$$ tại $$X$$ khác $$T$$. Chứng minh rằng $$BT, AR, XE$$ đồng quy.

**Bài toán 7 (Tổng quát hoá bổ đề Sawayama).** Cho $$\triangle ABC$$, $$(K)$$ bất kỳ đi qua $$B, C$$ và $$A$$ nằm ngoài $$(K)$$. $$(K)$$ cắt $$AB$$ ở $$F$$ khác $$B$$. $$(O_a)$$ tiếp xúc ngoài $$(K)$$ và tiếp xúc các cạnh $$CA, AB$$ lần lượt ở $$X, Y$$. $$d$$ là một đường thẳng bất kỳ qua $$B$$. $$(O)$$ tiếp xúc $$CA$$ và $$d$$ và tiếp xúc trong $$(K)$$ ở $$T$$. Phân giác ngoài của $$\angle BTF$$ cắt $$XY$$ ở $$J$$. Chứng minh rằng $$J$$ nằm trên phân giác của góc giữa $$AB$$ và $$d$$. *(Khi $$(d)$$ trùng $$BC$$ ta sẽ có một trong các trường hợp của bổ đề Sawayama).*
