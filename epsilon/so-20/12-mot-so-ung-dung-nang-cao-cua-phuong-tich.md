---
layout: epsilon_article
issue_slug: "so-20"
slug: "mot-so-ung-dung-nang-cao-cua-phuong-tich"
section: "Hình học"
title: "Một số ứng dụng nâng cao của phương tích"
author: "Trần Quang Hùng, Trương Tuấn Nghĩa, Đặng Minh Ngọc"
pages: "102–116"
year: 2021
lang: vi
permalink: /epsilon/so-20/mot-so-ung-dung-nang-cao-cua-phuong-tich/
---

*Trường THPT chuyên KHTN, ĐHKHTN, ĐHQGHN — Ngày 13 tháng 8 năm 2021*

## Tóm tắt

Bài viết này xây dựng một số ứng dụng nâng cao về phương tích, trục đẳng phương dưới dạng một số bổ đề, nhằm mục đích "định dạng" một hệ đường tròn đồng trục. Một số ứng dụng của các bổ đề này cũng được đưa ra dưới dạng một số bài thi Olympic toán, đặc biệt là bài thi P3 IMO 2021.

---

## 1. Mở đầu

Một trong những bài toán quan trọng liên quan đến phương tích và trục đẳng phương là tìm họ các đường tròn có chung trục đẳng phương (họ các đường tròn đồng trục). Vậy xuất phát từ khái niệm hệ đường tròn đồng trục, chúng tôi sẽ đưa ra một số định lý để "định dạng" một hệ đường tròn đồng trục. Một số định lý có ứng dụng vào giải các bài toán Olympic. Phần lý thuyết này được tác giả Trần Quang Hùng đã sử dụng trong [1, 2], xin được trích dẫn lại trong bài viết này.

**Định nghĩa 1.** Họ các đường tròn có chung một trục đẳng phương gọi là một chùm đường tròn. Khi đó

1. Nếu các đường tròn trong chùm có hai điểm chung, ta gọi đó là chùm đường tròn Eliptic.
2. Nếu các đường tròn trong chùm có một điểm chung (đều tiếp xúc nhau), ta gọi đó là chùm đường tròn Parabolic.
3. Nếu các đường tròn trong chùm không có điểm chung, ta gọi đó là chùm đường tròn Hyperbolic.

**Định nghĩa 2.** Cho trước hai đường tròn không đồng tâm $$(\Gamma_1)$$ và $$(\Gamma_2)$$. Khi đó nếu có một đường tròn $$(\alpha)$$ nào đó mà có chung trục đẳng phương với $$(\Gamma_1)$$ và $$(\Gamma_2)$$ ta nói $$(\alpha)$$ nằm trong chùm đường tròn sinh bởi $$(\Gamma_1)$$ và $$(\Gamma_2)$$. Họ tất cả các đường tròn $$(\alpha)$$ cũng được gọi là họ các đường tròn đồng trục sinh bởi $$(\Gamma_1)$$ và $$(\Gamma_2)$$.

**Định nghĩa 3.** Cho trước một họ đường tròn đồng trục $$(\Gamma_i)$$. Luôn tồn tại hai điểm sao cho chúng là ảnh nghịch đảo của nhau qua $$(\Gamma_i)$$ với mọi $$i$$. Khi đó hai điểm này gọi là hai điểm giới hạn của hệ đường tròn đồng trục $$(\Gamma_i)$$.

**Định lý 1.** Cho trước hai đường tròn không đồng tâm $$(\Gamma_1)$$ và $$(\Gamma_2)$$. Khi đó tồn tại hai điểm $$X_1$$ và $$X_2$$ sao cho $$X_1$$ và $$X_2$$ là ảnh nghịch đảo qua cả $$(\Gamma_1)$$ và $$(\Gamma_2)$$. Khi đó $$X_1$$ và $$X_2$$ cũng là điểm giới hạn của họ đường tròn đồng trục sinh bởi $$(\Gamma_1)$$ và $$(\Gamma_2)$$.

**Chú ý.** Trục đẳng phương của $$\Gamma_1$$ và $$\Gamma_2$$ cũng có thể coi là một đường tròn suy biến của chùm sinh bởi $$(\Gamma_1)$$ và $$(\Gamma_2)$$. Mặt khác hai điểm giới hạn cũng có thể coi là hai đường tròn bán kính $$0$$ của chùm. Từ khái niệm chùm đường tròn, ta đi đến định lý cơ bản sau (định lý này do tác giả bài viết phát triển từ các tài liệu tham khảo [7, 8, 9]).

**Định lý 2 (Định lý phân loại đường tròn thuộc chùm).** Cho hai đường tròn không đồng tâm $$\Gamma_1$$ và $$\Gamma_2$$ cùng với hai số thực $$\alpha_1$$ và $$\alpha_2$$ không đồng thời bằng không. Khi đó quỹ tích các điểm $$P$$ thỏa mãn

$$\alpha_1 \cdot \mathcal{P}_{P/\Gamma_1} + \alpha_2 \cdot \mathcal{P}_{P/\Gamma_2} = 0$$

là một đường tròn nằm trong chùm đường tròn sinh bởi $$(\Gamma_1)$$ và $$(\Gamma_2)$$.

Định lý này có thể triển khai được ra nhiều hệ quả có tính ứng dụng cao trong giải bài tập như sau:

**Hệ quả 1.** Cho hai đường tròn không đồng tâm $$\Gamma_1$$ và $$\Gamma_2$$ cùng với $$k \neq 1$$ là một hằng số cho trước. Khi đó quỹ tích các điểm $$P$$ thỏa mãn

$$\frac{\mathcal{P}_{P/\Gamma_1}}{\mathcal{P}_{P/\Gamma_2}} = k$$

là một đường tròn $$\Gamma$$ nằm trong chùm đường tròn sinh bởi $$(\Gamma_1)$$ và $$(\Gamma_2)$$, tâm của $$\Gamma$$ chia đoạn thẳng nối tâm của $$(\Gamma_1)$$ và $$(\Gamma_2)$$ theo tỷ số $$k$$.

**Chú ý.** Khi $$k = 1$$ thì đường tròn quỹ tích suy biến thành trục đẳng phương của $$\Gamma_1$$ và $$\Gamma_2$$ cũng có thể coi là một đường tròn suy biến của chùm sinh bởi $$\Gamma_1$$ và $$\Gamma_2$$.

**Hệ quả 2.** Cho hai đường tròn $$\Gamma_1$$ và $$\Gamma_2$$ cắt nhau tại $$A$$ và $$B$$. Nếu các điểm $$C, D$$ thỏa mãn

$$\frac{\mathcal{P}_{C/\Gamma_1}}{\mathcal{P}_{C/\Gamma_2}} = \frac{\mathcal{P}_{D/\Gamma_1}}{\mathcal{P}_{D/\Gamma_2}}$$

thì bốn điểm $$A, B, C, D$$ cùng thuộc một đường tròn.

**Hệ quả 3.** Cho hai đường tròn $$\Gamma_1$$ và $$\Gamma_2$$ có một điểm chung là $$A$$. Nếu các điểm $$C, D$$ thỏa mãn

$$\frac{\mathcal{P}_{C/\Gamma_1}}{\mathcal{P}_{C/\Gamma_2}} = \frac{\mathcal{P}_{D/\Gamma_1}}{\mathcal{P}_{D/\Gamma_2}}$$

thì đường tròn ngoại tiếp tam giác $$ACD$$ đồng trục với $$\Gamma_1$$ và $$\Gamma_2$$.

**Hệ quả 4.** Cho hai đường tròn $$\Gamma_1$$ và $$\Gamma_2$$ tiếp xúc nhau tại $$P$$. Nếu các điểm $$Q, R$$ thỏa mãn

$$\frac{\mathcal{P}_{P/\Gamma_1}}{\mathcal{P}_{P/\Gamma_2}} = \frac{\mathcal{P}_{Q/\Gamma_1}}{\mathcal{P}_{Q/\Gamma_2}}$$

thì đường tròn ngoại tiếp tam giác $$PQR$$ cũng tiếp xúc với $$\Gamma_1$$ và $$\Gamma_2$$ tại $$P$$.

**Hệ quả 5.** Cho hai đường tròn $$\Gamma_1$$ và $$\Gamma_2$$ không đồng tâm. Nếu có các điểm $$A, B, C$$ thỏa mãn

$$\frac{\mathcal{P}_{A/\Gamma_1}}{\mathcal{P}_{A/\Gamma_2}} = \frac{\mathcal{P}_{B/\Gamma_1}}{\mathcal{P}_{B/\Gamma_2}} = \frac{\mathcal{P}_{C/\Gamma_1}}{\mathcal{P}_{C/\Gamma_2}}$$

thì đường tròn ngoại tiếp tam giác $$ABC$$ đồng trục với $$\Gamma_1$$ và $$\Gamma_2$$.

**Định lý 3.** Các định lý và hệ quả trên cũng áp dụng được trên các đường tròn với bán kính bằng $$0$$, hay là các đường tròn điểm.

Hai định lý sau là hai định lý quan trọng để nhận biết một hệ đồng trục gắn với tứ giác nội tiếp, các chứng minh chúng được rút ra từ các hệ quả trên.

**Định lý 4 (Poncelet).** Cho tứ giác $$ABCD$$ nội tiếp đường tròn $$\omega$$. Một đường thẳng $$d$$ cắt các đường thẳng $$AB, BC, CD, DA, AC$$, và $$BD$$ theo thứ tự tại $$M, N, P, Q, R$$, và $$S$$. Giả sử có các đường tròn $$\omega_1$$ tiếp xúc $$AB, CD$$ tại $$M, P$$; đường tròn $$\omega_2$$ tiếp xúc $$BC, AD$$ tại $$N, Q$$; và đường tròn $$\omega_3$$ tiếp xúc $$AC, BD$$ tại $$R, S$$. Chứng minh rằng bốn đường tròn $$\omega_1, \omega_2, \omega_3$$, và $$\omega$$ lập thành một hệ đồng trục.

Với ý tưởng thay tiếp tuyến bởi cát tuyến, tác giả Trần Quang Hùng đã mở rộng định lý trên như sau:

**Định lý 5 (Trần Quang Hùng, mở rộng định lý Poncelet).** Cho tứ giác $$ABCD$$ nội tiếp đường tròn $$\omega$$. Một đường thẳng $$d_1$$ cắt các đường thẳng $$AB, BC, CD, DA, AC$$, và $$BD$$ theo thứ tự tại $$M_1, N_1, P_1, Q_1, R_1$$, và $$S_1$$. Một đường thẳng $$d_2$$ cắt các đường thẳng $$AB, BC, CD, DA, AC$$, và $$BD$$ theo thứ tự tại $$M_2, N_2, P_2, Q_2, R_2$$, và $$S_2$$. Giả sử có các đường tròn $$\omega_1$$ đi qua $$M_1, M_2, P_1, P_2$$; $$\omega_2$$ đi qua $$N_1, N_2, Q_1, Q_2$$; và $$\omega_3$$ đi qua $$R_1, R_2, S_1, S_2$$. Chứng minh rằng bốn đường tròn $$\omega_1, \omega_2, \omega_3$$, và $$\omega$$ lập thành một hệ đồng trục.

---

## 2. Một số ví dụ

Bốn bài toán sau được tác giả Trương Tuấn Nghĩa giới thiệu, trong đó lời giải bài toán P3 của IMO 2021 (tổng quát) là lời giải được chính tác giả Trương Tuấn Nghĩa tìm ra trong phòng thi.

**Bài toán 1 (Mở rộng IMO 2021 P3).** Cho tam giác $$ABC$$ có $$AC < AB$$. Hai điểm $$P, Q$$ nằm trong tam giác sao cho $$\angle PAB = \angle QAC$$. Lấy $$E, F$$ lần lượt trên cạnh $$CA, AB$$ sao cho $$\angle AQE = \angle PCB$$ và $$\angle AQF = \angle PBC$$. Lấy $$R$$ nằm trên đường tròn ngoại tiếp tam giác $$PBC$$ sao cho $$(PBC)$$ tiếp xúc với $$(REF)$$. $$X$$ thuộc $$AC$$ thỏa mãn $$XB = XC$$. Gọi $$K, L$$ lần lượt là tâm đường tròn ngoại tiếp tam giác $$REX, RAC$$. Chứng minh rằng $$KL, EF, BC$$ đồng quy.

**Lời giải.** Gọi $$P'$$ là giao điểm thứ hai của $$AP$$ với $$(BPC)$$ và $$J$$ là giao điểm của $$EF$$ và $$BC$$. Vì $$\angle AP'B = \angle BCP = \angle AQE$$ và $$\angle P'AB = \angle QAE$$ nên $$\triangle AP'B \sim \triangle AQE$$. Tương tự, $$\triangle AP'C \sim \triangle AQF$$.

![Hình 1](/public/epsilon/so-20/figures/fig12-1.svg)

Do đó,

$$\frac{AB}{AE} = \frac{AP'}{AQ} = \frac{AC}{AF}$$

tức là $$BCEF$$ nội tiếp. Rõ ràng $$J$$ là tâm đẳng phương của $$(RBC)$$, $$(REF)$$ và $$(BCEF)$$ nên $$JR$$ là trục đẳng phương của $$(RBC), (REF)$$. Do đó, $$JR$$ tiếp xúc $$2$$ đường tròn này. Bây giờ ta chỉ ra

$$\frac{\mathcal{P}_{E/(RAC)}}{\mathcal{P}_{E/(J, JR)}} = \frac{\mathcal{P}_{X/(RAC)}}{\mathcal{P}_{X/(J, JR)}}.$$

Gọi $$Y$$ là giao điểm thứ hai của $$EF$$ với $$(AFC)$$, ta có

$$\frac{\mathcal{P}_{E/(RAC)}}{\mathcal{P}_{E/(J, JR)}} = \frac{\overline{EA} \cdot \overline{EC}}{EJ^2 - RJ^2} = \frac{\overline{EF} \cdot \overline{EY}}{EJ^2 - \overline{JE} \cdot \overline{JF}} = \frac{\overline{EF} \cdot \overline{EY}}{\overline{EF} \cdot \overline{EJ}} = \frac{\overline{EY}}{\overline{EJ}}.$$

Gọi $$M$$ là trung điểm $$BC$$, ta có

$$\frac{\mathcal{P}_{X/(RAC)}}{\mathcal{P}_{X/(J, JR)}} = \frac{\overline{XA} \cdot \overline{XC}}{XJ^2 - RJ^2} = \frac{\overline{XA} \cdot \overline{XC}}{XJ^2 - \overline{JB} \cdot \overline{JC}} = \frac{\overline{XA} \cdot \overline{XC}}{XJ^2 - JM^2 + MC^2} = \frac{\overline{XA} \cdot \overline{XC}}{XC^2} = \frac{\overline{XA}}{\overline{XC}}.$$

Lấy $$Z$$ trên $$AB$$ sao cho $$CZ \parallel BX$$. Dễ thấy $$\triangle ABC^{\cup Z} \sim \triangle YEC^{\cup J}$$. Do đó

$$\frac{\overline{XA}}{\overline{XC}} = \frac{\overline{BA}}{\overline{BZ}} = \frac{\overline{EY}}{\overline{EJ}}.$$

Tóm lại, ta có

$$\frac{\mathcal{P}_{E/(RAC)}}{\mathcal{P}_{E/(J, JR)}} = \frac{\mathcal{P}_{X/(RAC)}}{\mathcal{P}_{X/(J, JR)}}.$$

Vậy $$(J, JR), (K), (L)$$ đồng trục nên $$K, L, J$$ thẳng hàng. $$\square$$

---

**Bài toán 2.** Cho tam giác $$ABC$$ nhọn không cân nội tiếp $$(O)$$. Trên $$BC$$ lấy $$A_b, A_c$$ sao cho $$\angle BAA_b = \angle CAA_c = 90^\circ$$. Tương tự xác định các điểm $$B_a, B_c, C_a, C_b$$. Gọi $$P$$ là đối xứng của $$A$$ qua $$BC$$ và $$Q$$ là điểm liên hợp đẳng giác của $$P$$ trong tam giác $$ABC$$. Chứng minh rằng đường tròn ngoại tiếp tam giác $$APQ$$, $$C_a C_b A_b$$ và $$B_a B_c A_c$$ đồng trục.

![Hình 2](/public/epsilon/so-20/figures/fig12-2.svg)

**Lời giải.** Đầu tiên ta chỉ ra tồn tại đường tròn qua $$A, Q$$ và đồng trục với $$(C_a C_b A_b), (B_a B_c A_c)$$.

Gọi $$S$$ là trung điểm của $$C_a B_a$$. Vì $$\angle B_a B C_a = \angle C_a C B_a = 90^\circ$$ nên tứ giác $$BCB_a C_a$$ nội tiếp $$(S)$$. Do đó ta có $$\angle SBC_a = \angle SC_a B = \angle ACB$$ hay $$SB$$ là tiếp tuyến của $$(O)$$. Tương tự thì $$SC$$ cũng là tiếp tuyến của $$(O)$$. Mặt khác, vì $$P, Q$$ liên hợp đẳng giác trong tam giác $$ABC$$ nên ta có biến đổi góc

$$\begin{aligned}
\angle BQC &= 180^\circ - \angle BCQ - \angle CBQ = 180^\circ - (180^\circ - \angle ABP) - (180^\circ - \angle ACP) \\
&= \angle ABP + \angle ACP - 180^\circ = 360^\circ - 2\angle BAC - 180^\circ = 180^\circ - \angle BOC
\end{aligned}$$

tức là $$Q$$ nằm trên $$(BOC)$$, đường kính $$OS$$ do $$\angle OSB = \angle OSC = 90^\circ$$. Hơn nữa vì $$AP \perp BC$$ nên $$AQ$$ đi qua $$O$$, tức là $$SQ$$ vuông góc với $$AO$$ tại $$Q$$, kết hợp với $$B_a C_a$$ đối song với $$BC$$ trong $$\angle BAC$$, ta được $$S, Q, B_a, C_a$$ thẳng hàng. Gọi $$B_a C_a$$ cắt lại $$(B_a B_c A_c), (C_a C_b A_b)$$ lần lượt tại $$E$$ và $$F$$ và gọi $$D$$ là giao điểm của $$A_b F$$ và $$A_c E$$. Theo cách chứng minh tương tự, ta cũng có $$A_b C_b$$ và $$AC$$ đối song trong $$\angle ABC$$ nên $$\angle AC_a B_a = \angle ACB = \angle A_b C_b C_a = \angle DFE$$ nên $$DF \parallel AB$$ hay $$\angle AA_b D = 90^\circ$$. Tương tự thì $$DE \parallel AC$$ và $$\angle AA_c D = 90^\circ$$. Do đó, $$AD$$ là đường kính của $$(AA_b A_c)$$, kết hợp với $$(AA_b A_c)$$ tiếp xúc $$(ABC)$$, ta được $$A, Q, D$$ thẳng hàng dẫn tới

$$\triangle ABC^{\cup H} \sim \triangle AB_a C_a^{\cup Q} \sim \triangle DEF^{\cup Q}$$

trong đó $$H$$ là hình chiếu của $$A$$ trên $$BC$$, từ đó ta có tính toán

$$\frac{\mathcal{P}_{Q/(C_a C_b A_b)}}{\mathcal{P}_{Q/(B_a B_c A_c)}} = \frac{\overline{QC_a} \cdot \overline{QF}}{\overline{QB_a} \cdot \overline{QE}} = \frac{\overline{HC}^2}{\overline{HB}^2} = \frac{HC^2}{HB^2}.$$

Mặt khác,

$$\frac{\mathcal{P}_{A/(C_a C_b A_b)}}{\mathcal{P}_{A/(B_a B_c A_c)}} = \frac{\overline{AC_a} \cdot \overline{AC_b}}{\overline{AB_a} \cdot \overline{AB_c}} = \frac{AC}{AB_c} \cdot \frac{AC_b}{AB} = \frac{d_{(A/CC_b)}}{d_{(A/BB_c)}} \cdot \frac{d_{(A/CC_b)}}{d_{(A/BB_c)}} = \frac{HC^2}{HB^2}.$$

Vậy

$$\frac{\mathcal{P}_{Q/(C_a C_b A_b)}}{\mathcal{P}_{Q/(B_a B_c A_c)}} = \frac{\mathcal{P}_{A/(C_a C_b A_b)}}{\mathcal{P}_{A/(B_a B_c A_c)}}$$

nên tồn tại đường tròn tâm $$(L')$$ qua $$A, Q$$ và đồng trục với $$(C_a C_b A_b), (B_a B_c A_c)$$. Do đó với $$J, K$$ lần lượt là tâm $$(C_a C_b A_b)$$ và $$(B_a B_c A_c)$$ thì

$$\frac{\overline{L'J}}{\overline{L'K}} = \frac{\mathcal{P}_{Q/(C_a C_b A_b)}}{\mathcal{P}_{Q/(B_a B_c A_c)}} = \frac{HC^2}{HB^2}.$$

![Hình 3](/public/epsilon/so-20/figures/fig12-3.svg)

Bây giờ, gọi $$L$$ là giao điểm của $$JK$$ và $$BC$$, ta chứng minh

$$\frac{\overline{LK}}{\overline{LJ}} = \frac{HC^2}{HB^2}.$$

Gọi $$X$$ là giao điểm thứ hai của $$CC_a$$ với $$(J)$$ thì

$$\angle XA_b C = \angle XA_b C_b + \angle C_b A_b C = \angle CC_a A + \angle CAB = 90^\circ$$

nên $$XA_b \perp BC$$. Do đó với $$X'$$ là giao điểm thứ hai của $$A_b A_c$$ với $$(J)$$ và $$J'$$ là trung điểm $$A_b X'$$ thì $$\overline{J'J} = \frac{\overline{A_b X}}{2}$$. Tương tự với $$Y, Y'$$ là giao điểm thứ hai của $$(K)$$ với $$BB_a$$ và $$A_b A_c$$, $$K'$$ là trung điểm $$A_c Y'$$ thì $$\overline{K'K} = \frac{\overline{A_c Y}}{2}$$. Gọi $$A'$$ là giao điểm của $$BY$$ và $$CX$$, $$H'$$ là hình chiếu của $$A'$$ trên $$BC$$. Khi đó dễ thấy $$AA'$$ là đường kính của $$(O)$$ nên $$H$$ và $$H'$$ đối xứng nhau qua trung điểm của $$BC$$. Theo hệ thức lượng trong tam giác vuông, $$\overline{HB} \cdot \overline{HA_b} = -HA^2 = \overline{HC} \cdot \overline{HA_c}$$ dẫn tới $$\frac{\overline{HA_c}}{\overline{HB}} = \frac{\overline{HA_b}}{\overline{HC}}$$ hay $$\frac{\overline{BA_c}}{\overline{HB}} = \frac{\overline{CA_b}}{\overline{HC}}$$ nên theo định lý Thales, ta có

$$\frac{\overline{A_c Y}}{\overline{A_b X}} = \frac{\overline{A_c Y}}{\overline{H'A'}} \cdot \frac{\overline{H'A'}}{\overline{A_b X}} = \frac{\overline{BA_c}}{\overline{BH'}} \cdot \frac{\overline{CH'}}{\overline{CA_b}} = \frac{\overline{HB}}{\overline{HC}} \cdot \frac{\overline{BA_c}}{\overline{CA_b}} = \frac{HB^2}{HC^2}.$$

Tóm lại,

$$\frac{\overline{LK}}{\overline{LJ}} = \frac{\overline{K'K}}{\overline{J'J}} = \frac{\overline{A_c Y}}{\overline{A_b X}} = \frac{HB^2}{HC^2}$$

nên $$L$$ trùng $$L'$$, tức là đường tròn $$(L, LA)$$ đi qua $$P, Q$$. Vậy $$(APQ), (C_a C_b A_b), (B_a B_c A_c)$$ đồng trục. $$\square$$

---

**Bài toán 3.** Cho đường tròn $$(O)$$ và đường tròn $$(J)$$ nằm trong đường tròn $$(O)$$ ($$(J)$$ không trùng với $$(O)$$). Điểm $$A$$ chuyển động trên $$(O)$$, lấy $$B, C$$ thuộc $$(O)$$ sao cho $$AB, AC$$ tiếp xúc với $$(J)$$. Chứng minh rằng $$BC$$ luôn tiếp xúc với một đường tròn cố định khi $$A$$ thay đổi.

![Hình 4](/public/epsilon/so-20/figures/fig12-4.svg)

**Lời giải.** Gọi $$L$$ là điểm liên hợp đẳng giác của $$J$$ trong tam giác $$ABC$$, lấy $$K$$ thuộc $$OJ$$ sao cho $$KL$$ vuông góc $$BC$$ tại $$D$$. $$(J)$$ tiếp xúc với $$CA, AB$$ tại $$E, F$$.

Ta chứng minh $$(K, KD)$$ đồng trục với $$(O), (J)$$ và tỷ số $$\frac{\overline{OJ}}{\overline{OK}}$$ không đổi. Thật vậy, vì $$J, L$$ là hai điểm đẳng giác trong tam giác $$ABC$$ nên $$\angle JBF = \angle LBD$$, $$\angle JCE = \angle LCD$$ dẫn tới $$\triangle BLD \sim \triangle BJF$$, $$\triangle CEJ \sim \triangle CDL$$. Do đó

$$\frac{\mathcal{P}_{B/(K)}}{\mathcal{P}_{B/(J)}} = \frac{BD^2}{BF^2} = \frac{LD^2}{JE^2} = \frac{LD^2}{JF^2} = \frac{CD^2}{CE^2} = \frac{\mathcal{P}_{C/(K)}}{\mathcal{P}_{C/(J)}}.$$

Do đó, $$(K, KD)$$ đồng trục với $$(O), (J)$$ nên

$$\frac{\overline{OK}}{\overline{OJ}} = \frac{\mathcal{P}_{B/(K)}}{\mathcal{P}_{B/(J)}} = \frac{BD^2}{BF^2} = \frac{LB^2}{JB^2}.$$

Gọi $$M$$ là giao điểm còn lại của $$AJ$$ với $$(O)$$. Ta có

$$\angle LBM = \angle LBD + \angle DBM = \angle JBA + \angle JAB = \angle BJM,$$

tức là $$\triangle MBL \sim \triangle MJB$$. Mặt khác, với $$N$$ là trung điểm cung $$BC$$ chứa $$A$$ của $$(O)$$ thì $$\triangle MBN \sim \triangle JFA$$. Do đó

$$\frac{LB}{JB} = \frac{MB}{MJ} = \frac{JA \cdot MB}{JA \cdot JM} = \frac{JA \cdot MB}{-\mathcal{P}_{J/(O)}} = \frac{MN \cdot JF}{-\mathcal{P}_{J/(O)}}$$

là hằng số nên $$\frac{\overline{OK}}{\overline{OJ}}$$ không đổi, tức là $$K$$ cố định hay $$(K, KD)$$ là đường tròn cố định nên $$BC$$ tiếp xúc với một đường tròn cố định khi $$A$$ thay đổi. $$\square$$

---

**Bài toán 4.** Cho tam giác $$ABC$$ nhọn không cân nội tiếp $$(O)$$, điểm $$P$$ nằm trong tam giác thỏa mãn $$AP \perp BC$$. $$BP, CP$$ lần lượt cắt $$CA, AB$$ tại $$E, F$$. Tiếp tuyến qua $$A$$ của $$(O)$$ cắt $$BC$$ tại $$L$$. Chứng minh rằng $$(ABE), (ACF)$$ và tròn đường kính $$AL$$ đồng trục.

**Lời giải.** Gọi $$X, Y$$ là hình chiếu của $$L$$ trên $$CA, AB$$. Ta sẽ chỉ ra

$$\frac{\mathcal{P}_{X/(AEB)}}{\mathcal{P}_{X/(AFC)}} = \frac{\mathcal{P}_{Y/(AEB)}}{\mathcal{P}_{Y/(AFC)}}.$$

Điều này tương đương

$$\frac{\overline{XA} \cdot \overline{XE}}{\overline{XA} \cdot \overline{XC}} = \frac{\overline{YA} \cdot \overline{YB}}{\overline{YA} \cdot \overline{YF}} \Leftrightarrow \frac{\overline{XE}}{\overline{XC}} = \frac{\overline{YB}}{\overline{YF}}.$$

Trên $$BC$$ lấy các điểm $$N, M$$ thỏa mãn $$EN \perp AC$$ và $$FM \perp AB$$. Theo định lý Thales, ta có

$$\frac{\overline{XE}}{\overline{XC}} = \frac{\overline{LN}}{\overline{LC}}, \quad \frac{\overline{LB}}{\overline{LM}} = \frac{\overline{YB}}{\overline{YF}}.$$

![Hình 5](/public/epsilon/so-20/figures/fig12-5.svg)

Do đó, ta quy bài toán về chứng minh $$\overline{LN} \cdot \overline{LM} = \overline{LC} \cdot \overline{LB}$$. Gọi $$D$$ là hình chiếu của $$A$$ trên $$BC$$, khi đó $$DA$$ là phân giác của $$\angle EDF$$ nên $$\angle ANE = \angle ADE = \angle ADF = \angle AMF$$ dẫn tới

$$\angle NAE = 90^\circ - \angle ANE = 90^\circ - \angle AMF = \angle MAF$$

nên $$AM, AN$$ đẳng giác trong $$\angle BAC$$, tức là $$(ABC)$$ tiếp xúc $$(AMN)$$. Do đó,

$$\overline{LB} \cdot \overline{LC} = LA^2 = \overline{LM} \cdot \overline{LN}$$

nên $$(ABE), (ACF)$$ và $$(AXY)$$ đồng trục. $$\square$$

---

Một số bài toán sau được tác giả Đặng Minh Ngọc giới thiệu.

**Bài toán 5 (Định lý Droz Farny).** Cho tam giác $$ABC$$ có trực tâm $$H$$. Hai đường thẳng $$d_1$$ và $$d_2$$ đi qua và vuông góc với nhau tại $$H$$. $$d_1$$ cắt $$BC, CA, AB$$ tại $$A_1, B_1, C_1$$. $$d_2$$ cắt $$BC, AC, AB$$ tại $$A_2, B_2, C_2$$. Chứng minh rằng trung điểm của $$A_1 A_2, B_1 B_2, C_1 C_2$$ thẳng hàng.

![Hình 6](/public/epsilon/so-20/figures/fig12-6.svg)

**Lời giải.** Ta sẽ chỉ ra các đường tròn đường kính $$A_1 A_2, B_1 B_2, C_1 C_2$$ đồng trục, điều này tương đương với

$$\frac{\mathcal{P}_{A_1/(B_1 B_2)}}{\mathcal{P}_{A_2/(B_1 B_2)}} = \frac{\mathcal{P}_{A_1/(C_1 C_2)}}{\mathcal{P}_{A_2/(C_1 C_2)}}$$

$$\Leftrightarrow \frac{\overline{A_1 H} \cdot \overline{A_1 B_1}}{\overline{A_2 H} \cdot \overline{A_2 B_2}} = \frac{\overline{A_1 H} \cdot \overline{A_1 C_1}}{\overline{A_2 H} \cdot \overline{A_2 C_2}} \Leftrightarrow \frac{\overline{A_1 B_1}}{\overline{A_2 B_2}} = \frac{\overline{A_1 C_1}}{\overline{A_2 C_2}}.$$

Theo định lý Menelaus trong tam giác $$AB_1 C_1$$ có $$A_1, B, C$$ thẳng hàng ta có

$$\frac{\overline{A_1 B_1}}{\overline{A_1 C_1}} = \frac{\overline{BA}}{\overline{BC_1}} \cdot \frac{\overline{CB_1}}{\overline{CA}}.$$

Theo định lý Menelaus trong tam giác $$AB_2 C_2$$ có $$A_2, B, C$$ thẳng hàng ta có

$$\frac{\overline{A_2 B_2}}{\overline{A_2 C_2}} = \frac{\overline{BA}}{\overline{BC_2}} \cdot \frac{\overline{CB_2}}{\overline{CA}}.$$

Do đó, ta chỉ cần chứng minh

$$\frac{\overline{CB_1}}{\overline{CB_2}} = \frac{\overline{BC_1}}{\overline{BC_2}}.$$

Mặt khác, vì $$HC \perp AB$$, $$HB_1 \perp HC_2$$ nên $$\angle HC_2 C_1 = \angle CHB_1$$, tương tự $$\angle CHB_2 = \angle HC_1 B$$ nên ta có

$$\frac{CB_1}{CB_2} = \frac{S_{HCB_1}}{S_{HCB_2}} = \frac{HB_1 \cdot \sin CHB_1}{HB_2 \cdot \sin CHB_2} = \frac{HB_1 \cdot \sin HC_2 C_1}{HB_2 \cdot \sin HC_1 C_2} = \frac{HB_1 \cdot HC_1}{HB_2 \cdot HC_2}.$$

Tương tự:

$$\frac{BC_1}{BC_2} = \frac{HB_1 \cdot HC_1}{HB_2 \cdot HC_2}.$$

Vậy các đường tròn đường kính $$A_1 A_2, B_1 B_2, C_1 C_2$$ đồng trục do chúng cùng đi qua $$H$$. Do đó trung điểm của $$A_1 A_2, B_1 B_2, C_1 C_2$$ thẳng hàng. $$\square$$

---

**Bài toán 6 (Iran second round mathematical Olympiad P3 2021 [4]).** Đường tròn $$\odot(\omega)$$ nội tiếp tứ giác $$ABCD$$ và tiếp xúc đoạn $$BC, AD$$ tại $$E, F$$. $$DE$$ cắt lại $$\odot(\omega)$$ tại $$X$$. Giả sử đường tròn ngoại tiếp tam giác $$DFX$$ tiếp xúc với $$AB, CD$$, chứng minh rằng tứ giác $$AFXC$$ nội tiếp.

![Hình 7](/public/epsilon/so-20/figures/fig12-7.svg)

**Lời giải.** Gọi $$I$$ là tâm đường tròn $$\odot(\omega)$$. $$\odot(\omega)$$ tiếp xúc $$CD, AB$$ tại $$S, M$$ và đường tròn $$(J)$$ ngoại tiếp tam giác $$DFX$$ tiếp xúc với $$AB$$ tại $$N$$.

Ta chứng minh $$\frac{\mathcal{P}_{A/\odot(\omega)}}{\mathcal{P}_{A/(J)}} = \frac{\mathcal{P}_{C/\odot(\omega)}}{\mathcal{P}_{C/(J)}}$$, khi đó $$A, F, X, C$$ cùng nằm trên đường tròn đồng trục với $$(J)$$ và $$\odot(\omega)$$. Thật vậy, tiếp tuyến tại $$X$$ của $$\odot(\omega)$$ cắt $$CD$$ tại $$Z$$. Vì $$NM, DS$$ là tiếp tuyến chung ngoài của $$\odot(\omega)$$ và $$(J)$$ nên $$MN, DS$$ đối xứng nhau qua $$IJ$$. Lại vì $$F, X$$ đối xứng nhau qua $$IJ$$ nên $$A, Z$$ đối xứng nhau qua $$IJ$$, ta được $$IJ$$ là trung trực của $$DN, AZ, MS$$, dẫn tới $$\frac{AM}{AN} = \frac{ZS}{ZD}$$.

Tiếp theo ta chứng minh $$(DS, ZC) = -1$$. Vì $$CE, CS$$ là tiếp tuyến của $$\odot(\omega)$$ nên $$XC$$ là đường đối trung tam giác $$XES$$, mà $$XZ$$ là tiếp tuyến của $$(XEF)$$ nên $$X(ES, ZC) = -1$$. Do đó

$$(DS, ZC) = X(DS, ZC) = X(ES, EZ) = -1.$$

Tóm lại,

$$\frac{AM}{AN} = \frac{ZS}{ZD} = \frac{CS}{CD}$$

nên

$$\frac{\mathcal{P}_{A/\odot(\omega)}}{\mathcal{P}_{A/(J)}} = \frac{AM^2}{AN^2} = \frac{CS^2}{CD^2} = \frac{\mathcal{P}_{C/\odot(\omega)}}{\mathcal{P}_{C/(J)}}$$

hay tứ giác $$AFXC$$ nội tiếp. $$\square$$

---

**Bài toán 7 (ARMO 2013 Grade 11 Day 2 P4, [5]).** Cho tam giác $$ABC$$ không cân nội tiếp $$(O)$$, ngoại tiếp đường tròn $$(I)$$. Các tiếp tuyến chung của $$(I)$$ và đường tròn $$(M)$$ ngoại tiếp tam giác $$BIC$$ cắt nhau tại $$S$$. Gọi $$U, V$$ là các giao điểm của $$(I)$$ và $$(M)$$. Chứng minh rằng đường tròn ngoại tiếp tam giác $$SUV$$ tiếp xúc $$(O)$$.

**Lời giải.** Gọi $$P$$ là giao điểm còn lại của $$(AI)$$ và $$(O)$$, và đặt $$R, r$$ lần lượt là bán kính của $$(O)$$ và $$(I)$$. Đầu tiên, ta chứng minh: $$P, S, U, V$$ đồng viên. Điều này tương đương với

$$\frac{\mathcal{P}_{P/(I)}}{\mathcal{P}_{P/(BIC)}} = \frac{\mathcal{P}_{S/(I)}}{\mathcal{P}_{S/(BIC)}} \Leftrightarrow \frac{PI^2 - r^2}{PM^2 - R_{BIC}^2} = \frac{r^2}{R_{BIC}^2} \Leftrightarrow \frac{PI}{PM} = \frac{r}{MI}. \qquad (*)$$

Dễ thấy $$M$$ nằm trên $$(O)$$ nên ta có

$$\frac{PI}{PM} = \frac{AI \cdot \sin PAI}{2R \cdot \sin PAM} = \frac{AI}{2 \cdot R}.$$

Theo hệ thức Euler thì $$R^2 - OI^2 = 2R \cdot r$$ nên $$AI \cdot MI = 2R \cdot r$$, do đó

$$\frac{PI}{PM} = \frac{AI}{2 \cdot R} = \frac{r}{MI}$$

nên $$(*)$$ là đúng.

![Hình 8](/public/epsilon/so-20/figures/fig12-8.svg)

Gọi $$D, E, F$$ là tiếp điểm của $$(I)$$ với $$BC, CA, AB$$. $$UV$$ cắt $$BC$$ tại $$X$$ và $$EF$$ cắt $$BC$$ tại $$T$$. Khi đó,

$$\overline{XB} \cdot \overline{XC} = \overline{XU} \cdot \overline{XV} = XD^2$$

kết hợp với $$(TD, BC) = -1$$ ta được $$X$$ là trung điểm của $$TD$$. Mặt khác theo phép vị tự quay thì $$\triangle PFB \sim \triangle PEC$$ nên

$$\frac{PB}{PC} = \frac{BF}{CE} = \frac{BD}{CD} = \frac{TB}{TC}$$

dẫn tới $$PD, PT$$ là phân giác trong và ngoài của $$\angle TPD$$. Do đó $$(PDT)$$ là đường tròn $$P$$-Apollonius của tam giác $$PBC$$, đồng thời $$X$$ là trung điểm $$DT$$ nên $$XP = XD = XM$$ và $$XP$$ tiếp xúc với $$(O)$$. Thế thì

$$\overline{XU} \cdot \overline{XV} = XD^2 = XP^2$$

tức là $$(PUV)$$ tiếp xúc với $$XP$$. Vậy $$(SUV)$$ tiếp xúc với $$(O)$$ tại $$P$$. $$\square$$

---

Bài toán sau được tác giả Trần Quang Hùng đưa ra với lời giải được hoàn thành dưới sự cộng tác của tác giả Ngô Quang Dương; xem [2].

**Bài toán 8.** Cho hai đa giác $$A_1 A_2 \dots A_n$$ và $$A'_1 A'_2 \dots A'_n$$ cùng nội tiếp đường tròn $$(O)$$ và ngoại tiếp đường tròn $$(I)$$. Chứng minh rằng các đường thẳng $$A_i A'_i$$ cùng tiếp xúc với một đường tròn $$(J)$$ và $$(J)$$ đồng trục với $$(O), (I)$$.

**Lời giải.** Ở tình huống đặc biệt $$A_i \equiv A'_i$$, $$n$$ đường thẳng ngoại tiếp $$(O)$$. Ta xét các tình huống còn lại.

**Bổ đề 1 (định lý Newton về tứ giác ngoại tiếp).** *Cho 4 đường thẳng $$a, b, c, d$$ tiếp xúc với đường tròn $$(O)$$ lần lượt tại $$A, B, C, D$$. Khi đó:*

$$AC, BD, \overline{(a \cap b)(c \cap d)}, \overline{(a \cap d)(b \cap c)} \text{ đồng quy}.$$

**Bổ đề 2.** *Cho hai đường tròn $$(O), (I)$$ phân biệt và thuộc một chùm hyperbolic. $$P$$ là một điểm bất kỳ, khi đó tồn tại duy nhất một đường tròn (có thể suy biến thành điểm hoặc trục đẳng phương) thuộc chùm trên và đi qua $$P$$.*

Gọi tiếp điểm của $$(I)$$ với $$A_i A_{i+1}$$ là $$T_i$$, với $$A'_i A'_{i+1}$$ là $$T'_i$$.

Áp dụng định lý Newton cho 4 đường thẳng $$A_{i-1} A_i, A_i A_{i+1}, A'_{i-1} A'_i, A'_i A'_{i+1}$$, ta được $$T_{i-1} T'_{i-1}, T_i T'_i, A_i A'_i$$ đồng quy. Gọi điểm đồng quy là $$C_i$$.

Như vậy, $$T_i T'_i$$ đi qua $$C_i$$ và $$C_{i+1}$$.

Áp dụng định lý Poncelet cho 4 điểm $$A_i, A_{i+1}, A'_i, A'_{i+1}$$:

$$T_i T'_i$$ cắt $$A_i A'_i, A_{i+1} A'_{i+1}$$ tại $$C_i, C_{i+1}$$ theo nhận xét trên, dẫn đến đường tròn $$(\omega_i)$$ tiếp xúc với $$A_i A'_i$$ tại $$C_i$$, tiếp xúc với $$A_{i+1} A'_{i+1}$$ tại $$C_{i+1}$$ thuộc chùm của $$(O)$$ và $$(I)$$.

Mà $$(\omega_i)$$ và $$(\omega_{i+1})$$ cùng đi qua $$C_{i+1}$$ nên theo bổ đề 2, chúng phải trùng nhau.

Như vậy $$n$$ đường tròn $$(\omega_1), (\omega_2), \dots, (\omega_n)$$ trùng nhau. Do đó tồn tại một đường tròn $$(J)$$ tiếp xúc với $$A_i A'_i$$. Mà $$(\omega_i)$$ thuộc chùm của $$(O), (I)$$ nên $$(J)$$ cũng vậy.

Chứng minh hoàn tất. $$\square$$

---

Kết thúc bài viết, tác giả Trần Quang Hùng giới thiệu một bài toán hệ đồng trục mà tác giả tìm ra có liên quan tới một kết quả hệ đồng trục khác rất thú vị của tác giả Ngô Quang Dương, xin trích dẫn lại bài toán của Ngô Quang Dương:

**Bài toán 9 (Ngô Quang Dương, 2015 [6]).** Trong một tam giác, đường tròn 9 điểm, đường tròn pedal và đường tròn Cevian của điểm Fermat đồng trục.

**Bài toán 10 (Trần Quang Hùng, 2021).** Trong một tam giác bất kỳ thì

1. đường tròn pedal của điểm Napoleon cùng với đường tròn pedal và đường tròn Cevian của điểm Fermat đồng trục.
2. đường tròn pedal và đường tròn ceva của điểm Napoleon cùng với đường tròn pedal và đường tròn Cevian của điểm Fermat đồng quy.

**Chú ý.** Ta hiểu các điểm Napoleon và điểm Fermat theo nghĩa thông thường (tức là các điểm thứ nhất). Nếu dựng ra ngoài tam giác $$ABC$$ ba tam giác đều $$BCD, CAE, ABF$$ với tâm lần lượt là $$X, Y, Z$$ thì $$AD, BE, CF$$ đồng quy tại điểm Fermat (thứ nhất) của tam giác $$ABC$$; $$AX, BY, CZ$$ đồng quy tại điểm Napoleon (thứ nhất) của tam giác $$ABC$$. Bài toán tương tự cũng sẽ đúng cho các điểm Fermat và điểm Napoleon thứ hai.

---

## 3. Kết luận

Nội dung chính của lý thuyết phần này được tác giả thứ nhất trích dẫn trong [1, 2], đây cũng là phần lý thuyết mà tác giả đã xây dựng từ hơn 10 năm trước đây khi mới tham gia vào công tác bồi dưỡng học sinh giỏi toán. Mặc dù một số nội dung của lý thuyết này (một số hệ quả) đã có một số tài liệu không chính thức trên mạng khai thác, nhưng nội dung quan trọng nhất trong phần lý thuyết của bài viết này chính là **Định lý 2**, đây là một định lý hoàn toàn mới và chưa xuất hiện trong bất kỳ tài liệu nào khác, chúng tôi có một chứng minh rất thú vị cho định lý này, xin hẹn bạn đọc ở một số bài viết khác. Mặt khác các ví dụ trong bài viết này đều là các ví dụ mới, đặc biệt sự ứng dụng lý thuyết vào giải bài IMO 2021 P3 là một ứng dụng rất đặc sắc.

---

## Tài liệu

1. Trần Quang Hùng, *Bài giảng trường Đông VTCC*, Hải Phòng, 2020.
2. Lê Anh Vinh (chủ biên), *Định hướng bồi dưỡng học sinh năng khiếu toán hình học (tập 2)*, Chương 11 tr. 245–262, NXBĐHQG Hà Nội, năm 2021.
3. Đề thi IMO 2021, [https://www.imo-official.org/problems.aspx](https://www.imo-official.org/problems.aspx).
4. Iran second round mathematical Olympiad P3 2021, [https://artofproblemsolving.com/community/c6h2561880p21955260](https://artofproblemsolving.com/community/c6h2561880p21955260).
5. ARMO 2013 Grade 11 Day 2 P4, [https://artofproblemsolving.com/community/c6h535325p3070851](https://artofproblemsolving.com/community/c6h535325p3070851).
6. Ngô Quang Dương (nickname A-B-C), [https://artofproblemsolving.com/community/q2h1137526p5321004](https://artofproblemsolving.com/community/q2h1137526p5321004).
7. Weisstein, Eric W., *Coaxal Circles*, MathWorld–A Wolfram Web Resource, [https://mathworld.wolfram.com/CoaxalCircles.html](https://mathworld.wolfram.com/CoaxalCircles.html).
8. Weisstein, Eric W., *Limiting Point*, MathWorld–A Wolfram Web Resource, [https://mathworld.wolfram.com/LimitingPoint.html](https://mathworld.wolfram.com/LimitingPoint.html).
9. Casey, J., *Coaxal Circles, A Sequel to the First Six Books of the Elements of Euclid, Containing an Easy Introduction to Modern Geometry with Numerous Examples*, 5th ed., rev. enl. Dublin: Hodges, Figgis, & Co., pp. 113–126, 1888.
