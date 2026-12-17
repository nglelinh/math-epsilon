---
layout: epsilon_article
issue_slug: "so-13"
slug: "12-mot-so-ket-qua-ve-dang-cu-trong-tam-giac"
section: "Hình học"
title: "Một số kết quả về đẳng cự trong tam giác"
author: "Nguyễn Trần Hữu Thịnh"
pages: "139–153"
year: 2017
lang: vi
permalink: /epsilon/so-13/mot-so-ket-qua-ve-dang-cu-trong-tam-giac/
---

**Tác giả:** Nguyễn Trần Hữu Thịnh (Trường THPT Chuyên Lý Tự Trọng, Cần Thơ)

**Tóm tắt:** Trong bài viết này, tác giả trình bày các tính chất, bài toán về đường đẳng cự được tổng hợp lại từ nhiều nguồn khác nhau, cùng với những phát hiện của chính tác giả.

---

## 1. Đường đẳng cự

### 1.1. Định nghĩa

**Định nghĩa 1.** Cho đoạn thẳng $$AB$$. Ta nói hai điểm $$D_1$$ và $$D_2$$ là **hai điểm đẳng cự** trên đoạn $$AB$$ nếu chúng nằm trên $$AB$$ và đối xứng với nhau qua trung điểm của $$AB$$.

**Định nghĩa 2.** Cho $$\triangle ABC$$. Gọi $$D, E$$ là hai điểm nằm trên đường thẳng $$BC$$ sao cho chúng đối xứng nhau qua trung điểm của cạnh $$BC$$. Khi đó ta gọi $$AD$$ và $$AE$$ là **hai đường đẳng cự** của góc $$A$$ trong $$\triangle ABC$$.

**Ví dụ 1.**
- (i) Một trường hợp tầm thường là: Đường trung tuyến đẳng cự với chính nó.
- (ii) Nếu $$\triangle ABC$$ ngoại tiếp đường tròn $$(I)$$ và có tâm đường tròn bàng tiếp góc $$A$$ là $$I_a$$ thì hình chiếu vuông góc của $$I$$ và $$I_a$$ lên $$BC$$ là hai điểm đẳng cự trên $$BC$$.

### 1.2. Các tính chất cơ bản

#### 1.2.1. Tiêu chuẩn kiểm tra hai đường thẳng đẳng cự với nhau

**Định lý 1.** Cho $$\triangle ABC$$ và hai điểm $$D, E$$ trên cạnh $$BC$$. Khi đó, $$AD$$ và $$AE$$ là hai đường đẳng cự của góc $$A$$ khi và chỉ khi:

$$\frac{\sin(\overrightarrow{AB}, \overrightarrow{AD})}{\sin(\overrightarrow{AD}, \overrightarrow{AC})} \cdot \frac{\sin(\overrightarrow{AB}, \overrightarrow{AE})}{\sin(\overrightarrow{AE}, \overrightarrow{AC})} = \left(\frac{AC}{AB}\right)^2. \qquad (1)$$

**Chứng minh.** Ta có:

$$\frac{DB}{DC} = -\frac{[ADB]}{[ADC]} = -\frac{AD \cdot AB \sin(\overrightarrow{AD}, \overrightarrow{AB})}{AD \cdot AC \sin(\overrightarrow{AD}, \overrightarrow{AC})} = \frac{AB}{AC} \cdot \frac{\sin(\overrightarrow{AB}, \overrightarrow{AD})}{\sin(\overrightarrow{AD}, \overrightarrow{AC})}. \qquad (2)$$

Tương tự:

$$\frac{EB}{EC} = \frac{AB}{AC} \cdot \frac{\sin(\overrightarrow{AB}, \overrightarrow{AE})}{\sin(\overrightarrow{AE}, \overrightarrow{AC})}. \qquad (3)$$

Nhân vế với vế của $$(2)$$ và $$(3)$$, ta được:

$$\frac{DB}{DC} \cdot \frac{EB}{EC} = \frac{AB^2}{AC^2} \cdot \frac{\sin(\overrightarrow{AB}, \overrightarrow{AD}) \cdot \sin(\overrightarrow{AB}, \overrightarrow{AE})}{\sin(\overrightarrow{AD}, \overrightarrow{AC}) \cdot \sin(\overrightarrow{AE}, \overrightarrow{AC})}.$$

$$AD, AE$$ là hai đường đẳng cự khi và chỉ khi $$\frac{DB}{DC} \cdot \frac{EB}{EC} = 1$$, tương đương với $$(1)$$.

**Định lý 2.** Cho $$\triangle ABC$$. Gọi $$M, N, P$$ lần lượt là trung điểm của $$BC, CA, AB$$. Gọi $$D, E$$ là hai điểm bất kỳ trên cạnh $$BC$$. Khi đó $$AD$$ là đường đẳng cự với $$AE$$ của góc $$A$$ nếu và chỉ nếu $$AM, NE, PD$$ đồng quy hoặc đôi một song song.

![Minh họa Định lý 2 về đường đẳng cự](/public/epsilon/so-13/figures/fig12-1.svg)

**Chứng minh.** Gọi $$T$$ là giao điểm của $$NE$$ và $$PD$$ (khi chúng song song thì giao điểm tại vô cùng). Ta biết $$A, T, M$$ thẳng hàng khi và chỉ khi:

$$(PN, PA, PM, PT) = (NP, NA, NM, NT).$$

Với $$NP \parallel BC$$ thì:

$$(PN, PA, PM, PT) = (PN, PB, PM, PD) = \frac{BD}{BM}, \qquad (NP, NA, NM, NT) = (NP, NC, NM, NE) = \frac{CE}{CM}.$$

Do đó hai tỉ số kép trên bằng nhau khi và chỉ khi $$BD = EC$$, tức là $$AD, AE$$ đẳng cự.

#### 1.2.2. Các tính chất cơ bản

**Định lý 3 (Định lý con bướm mở rộng với cặp đường thẳng).** Cho $$\triangle ABC$$. Gọi $$D$$ và $$E$$ là hai điểm đẳng cự trên $$BC$$. Một đường thẳng bất kỳ đi qua $$D$$ cắt $$AB, AC$$ lần lượt tại $$D_1, D_2$$. Một đường thẳng bất kỳ đi qua $$E$$ cắt $$AB, AC$$ lần lượt tại $$E_1, E_2$$. Giả sử $$D_1 E_2$$ và $$D_2 E_1$$ cắt $$BC$$ theo thứ tự tại $$X$$ và $$Y$$. Chứng minh rằng $$X$$ và $$Y$$ là hai điểm đẳng cự trên $$BC$$.

**Chứng minh.** Điều cần chứng minh tương đương với $$\frac{XB}{XC} = \frac{YC}{YB}$$. Áp dụng định lý Menelaus cho $$\triangle ABC$$ với các cát tuyến $$X, D_1, E_2$$ và $$Y, D_2, E_1$$:

$$\frac{XB}{XC} = \frac{E_2 A}{E_2 C} \cdot \frac{D_1 B}{D_1 A}, \qquad \frac{YC}{YB} = \frac{E_1 A}{E_1 B} \cdot \frac{D_2 C}{D_2 A}.$$

Áp dụng định lý Menelaus cho $$\triangle ABC$$ với các cát tuyến $$D_1, D, D_2$$ và $$E_1, E, E_2$$:

$$\frac{D_2 C}{D_2 A} = \frac{DC}{DB} \cdot \frac{D_1 B}{D_1 A}, \qquad \frac{E_2 A}{E_2 C} = \frac{EB}{EC} \cdot \frac{E_1 A}{E_1 B}.$$

Từ bốn đẳng thức trên kết hợp với $$\frac{DB}{DC} = \frac{EC}{EB}$$ suy ra $$\frac{XB}{XC} = \frac{YC}{YB}$$.

**Định lý 4.** Cho $$\triangle ABC$$. Cặp đường thẳng $$d_a, d_a'$$ là hai đường đẳng cự ứng với góc $$A$$; định nghĩa tương tự với $$d_b, d_b'$$ và $$d_c, d_c'$$. Khi đó điều kiện cần và đủ để $$d_a, d_b, d_c$$ đồng quy tại $$P$$ là $$d_a', d_b', d_c'$$ đồng quy tại $$P'$$.

**Chứng minh.** Gọi $$X, X'$$ lần lượt là giao điểm của $$d_a, d_a'$$ với $$BC$$; tương tự cho $$Y, Y'$$ và $$Z, Z'$$. Ta có:

$$\frac{XB}{XC} \cdot \frac{YC}{YA} \cdot \frac{ZA}{ZB} = \frac{X'C}{X'B} \cdot \frac{Z'B}{Z'A} \cdot \frac{Y'A}{Y'C}.$$

Áp dụng định lý Ceva đảo suy ra điều phải chứng minh.

**Định nghĩa 3.** Hai điểm được gọi là **hai điểm liên hợp đẳng cự** nếu các cặp đường thẳng nối chúng với mỗi đỉnh là những cặp đường đẳng cự.

**Ví dụ 2.** Trong một tam giác thì điểm Gergonne và điểm Nagel là hai điểm liên hợp đẳng cự.

**Định lý 5.** Cho $$\triangle ABC$$. Một cát tuyến bất kì cắt ba cạnh $$BC, CA, AB$$ lần lượt tại $$A_1, B_1, C_1$$ thì các điểm $$A_2, B_2, C_2$$ lần lượt đẳng cự với chúng cũng thẳng hàng.

**Chứng minh.** Theo giả thiết và định lý Menelaus:

$$\frac{A_2 C}{A_2 B} \cdot \frac{C_2 B}{C_2 A} \cdot \frac{B_2 A}{B_2 C} = \frac{A_1 B}{A_1 C} \cdot \frac{B_1 C}{B_1 A} \cdot \frac{C_1 A}{C_1 B} = 1.$$

Theo định lý Menelaus đảo thì $$A_2, B_2, C_2$$ thẳng hàng.

**Định lý 6.** Cho $$\triangle ABC$$, đường trung tuyến $$AM$$ cắt $$(ABC)$$ tại $$K$$. Từ $$A$$ kẻ đường thẳng song song $$BC$$ cắt $$(ABC)$$ tại $$H$$. Trên tia $$HK$$ lấy $$T$$ bất kì nằm ngoài $$(ABC)$$. Từ $$T$$ kẻ tiếp tuyến $$TD$$ và $$TE$$ của $$(ABC)$$. Khi đó $$AD$$ và $$AE$$ là hai đường đẳng cự với nhau.

![Minh họa Định lý 6](/public/epsilon/so-13/figures/fig12-2.svg)

**Chứng minh.** Do $$TD$$ và $$TE$$ là các tiếp tuyến của $$(ABC)$$ và $$HT$$ cắt $$(ABC)$$ tại $$K$$ nên $$HDKE$$ là tứ giác điều hòa, hay $$(AD, AE, AK, AH)$$ là chùm điều hòa. Do $$AH \parallel BC$$ nên theo tính chất cơ bản về chùm điều hòa thì $$BC$$ định ra trên ba đường $$AD, AK, AE$$ hai đoạn thẳng bằng nhau. Mà $$AK$$ là đường trung tuyến của $$\triangle ABC$$ nên $$AD$$ và $$AE$$ là hai đường đẳng cự.

**Định lý 7.** Cho $$\triangle ABC$$ và điểm $$P$$ di chuyển trên $$(ABC)$$. Gọi $$P'$$ là điểm liên hợp đẳng cự của $$P$$ đối với $$\triangle ABC$$. Khi đó $$P'$$ luôn di chuyển trên một đường thẳng cố định khi $$P$$ thay đổi.

**Chứng minh** *(bởi nickname Colorful trên AoPS)*. Gọi $$P, P_1, P_2$$ là ba điểm bất kì nằm trên $$(ABC)$$; $$P', P_1', P_2'$$ lần lượt là điểm liên hợp đẳng cự của $$P, P_1, P_2$$ đối với $$\triangle ABC$$. Ta có:

$$(AP_1', AP_2', AP', AB) = (AP_1, AP_2, AP, AC) = (BP_1, BP_2, BP, BC) = (BP_1', BP_2', BP', BA).$$

Điều này chứng tỏ $$P', P_1', P_2'$$ thẳng hàng.

**Hệ quả 1.** Đường thẳng qua $$A$$ song song $$BC$$ cắt $$(ABC)$$ tại $$X$$. Tiếp tuyến tại $$X$$ của $$(ABC)$$ cắt $$BC$$ tại $$A'$$. Định nghĩa tương tự cho $$B', C'$$. Khi đó $$P'$$ nằm trên đường thẳng đi qua $$A', B', C'$$.

---

## 2. Liên hệ tới các khái niệm khác

### 2.1. Đường đối phân giác

**Định nghĩa 4.** Trong một tam giác, đường đẳng cự với đường phân giác xuất phát từ một đỉnh được gọi là **đường đối phân giác** của tam giác.

Từ các định lý đã nêu ta có các tính chất sau:

1. Cho $$\triangle ABC$$. Ta có $$AP$$ ($$P \in BC$$) là đường đối phân giác khi và chỉ khi:
   - (a) $$\frac{PB}{PC} = -\frac{AC}{AB}$$;
   - (b) $$\frac{\sin(\overrightarrow{AB}, \overrightarrow{AP})}{\sin(\overrightarrow{AP}, \overrightarrow{AC})} = \left(\frac{AC}{AB}\right)^2$$;
   - (c) $$\frac{d(P, AB)}{d(P, AC)} = \left(\frac{AC}{AB}\right)^2$$.
2. Các đường đối phân giác giao nhau tại một điểm gọi là **điểm đối phân giác** (kí hiệu $$X(75)$$ trong ETC).

**Ví dụ 3.** Cho $$\triangle ABC$$, đường phân giác trong góc $$A$$ cắt $$BC$$ tại $$D$$. Dựng bên ngoài tam giác các hình chữ nhật $$ABPY$$ và $$ACQX$$ sao cho $$\frac{AX}{AY} = \frac{AB^2}{AC^2}$$. Gọi $$O$$ là tâm của $$(AXY)$$. Khi đó $$AO$$ chính là đường đối phân giác góc $$A$$ của $$\triangle ABC$$.

**Định lý 8.** Cho $$\triangle ABC$$, đường phân giác trong góc $$A$$ cắt $$BC$$ tại $$D$$. Gọi $$E$$ là điểm đẳng cự của $$D$$ trên $$BC$$. Tia $$AD, AE$$ lần lượt cắt $$(ABC)$$ tại $$P, Q$$ khác $$A$$. Chứng minh rằng $$(EPQ)$$ tiếp xúc $$BC$$.

**Chứng minh.** Đường thẳng qua $$A$$ song song $$BC$$ cắt $$(ABC)$$ tại $$S$$. Vì $$S, E$$ lần lượt đối xứng với $$A, D$$ qua trung trực của $$BC$$ nên $$S, E, P$$ thẳng hàng. Do $$D, E$$ đẳng cự trên $$BC$$ và $$PA = PS$$ nên $$(DA, DB) = (EC, ES)$$. Thông qua biến đổi góc:

$$(EB, EP) = (EC, ES) = (DA, DB) = (CA, CP) = (QA, QP).$$

Như vậy $$BC$$ là tiếp tuyến tại $$E$$ của $$(EPQ)$$.

### 2.2. Tứ giác ngoại tiếp

**Định lý 9.** Cho tứ giác $$ABCD$$ ngoại tiếp $$(I)$$. Gọi $$T_1, T_2, T_3, T_4$$ lần lượt là tiếp điểm của $$(I)$$ đối với $$AB, BC, CD, DA$$. Gọi $$N_1, N_2, N_3, N_4$$ lần lượt là điểm đẳng cự của $$T_1, T_2, T_3, T_4$$ trên các cạnh tương ứng. Điểm Nagel $$N$$ của tứ giác $$ABCD$$ được xác định là giao điểm của $$N_1 N_3$$ và $$N_2 N_4$$. Gọi $$G_a, G_b, G_c, G_d$$ lần lượt là trọng tâm của $$\triangle BCD, \triangle ACD, \triangle ABD, \triangle ABC$$. Gọi $$G$$ là giao điểm của $$G_a G_c$$ và $$G_b G_d$$. Khi đó $$\overrightarrow{NG} = 2\overrightarrow{GI}$$.

**Chứng minh.** Đặt $$AT_1 = AT_4 = a$$, $$BT_1 = BT_2 = b$$, $$CT_2 = CT_3 = c$$, $$DT_3 = DT_4 = d$$. Theo định lý con nhím:

$$(a + b)\overrightarrow{IT_1} + (b + c)\overrightarrow{IT_2} + (c + d)\overrightarrow{IT_3} + (d + a)\overrightarrow{IT_4} = \vec{0}$$

$$\Leftrightarrow (b + d)\overrightarrow{IA} + (a + c)\overrightarrow{IB} + (b + d)\overrightarrow{IC} + (a + c)\overrightarrow{ID} = \vec{0}.$$

Các điểm $$T_i, N_i$$ thỏa mãn:

$$\begin{cases} b\overrightarrow{T_1 A} + a\overrightarrow{T_1 B} = \vec{0}, & a\overrightarrow{N_1 A} + b\overrightarrow{N_1 B} = \vec{0}, \\ c\overrightarrow{T_2 B} + b\overrightarrow{T_2 C} = \vec{0}, & b\overrightarrow{N_2 B} + c\overrightarrow{N_2 C} = \vec{0}, \\ d\overrightarrow{T_3 C} + c\overrightarrow{T_3 D} = \vec{0}, & c\overrightarrow{N_3 C} + d\overrightarrow{N_3 D} = \vec{0}, \\ a\overrightarrow{T_4 D} + d\overrightarrow{T_4 A} = \vec{0}, & d\overrightarrow{N_4 D} + a\overrightarrow{N_4 A} = \vec{0}. \end{cases}$$

Vì vậy, nếu $$N = N_1 N_3 \cap N_2 N_4$$ và $$T = T_1 T_3 \cap T_2 T_4$$ thì:

$$a\overrightarrow{NA} + b\overrightarrow{NB} + c\overrightarrow{NC} + d\overrightarrow{ND} = \vec{0}, \qquad \frac{1}{a}\overrightarrow{TA} + \frac{1}{c}\overrightarrow{TC} = \frac{1}{b}\overrightarrow{TB} + \frac{1}{d}\overrightarrow{TD} = \vec{0}.$$

Lấy $$P$$ là trọng tâm của 4 điểm $$A, B, C, D$$ thì $$\overrightarrow{PA} + 3\overrightarrow{PG_a} = \overrightarrow{PB} + 3\overrightarrow{PG_b} = \overrightarrow{PC} + 3\overrightarrow{PG_c} = \overrightarrow{PD} + 3\overrightarrow{PG_d} = \vec{0}$$, do đó $$\overrightarrow{PT} + 3\overrightarrow{PG} = \vec{0}$$ nên $$c\overrightarrow{GG_a} + a\overrightarrow{GG_c} = \vec{0}$$. Suy ra:

$$a\overrightarrow{GA} + (a + c)\overrightarrow{GB} + c\overrightarrow{GC} + (a + c)\overrightarrow{GD} = \vec{0}.$$

Tương tự, $$(b + d)\overrightarrow{GA} + b\overrightarrow{GB} + (b + d)\overrightarrow{GC} + d\overrightarrow{GD} = \vec{0}$$. Cộng lại ta được:

$$\big((b + d)\overrightarrow{GA} + (a + c)\overrightarrow{GB} + (b + d)\overrightarrow{GC} + (a + c)\overrightarrow{GD}\big) + \big(a\overrightarrow{GA} + b\overrightarrow{GB} + c\overrightarrow{GC} + d\overrightarrow{GD}\big) = \vec{0}$$

$$\Leftrightarrow 2(a + b + c + d)\overrightarrow{GI} + (a + b + c + d)\overrightarrow{GN} = \vec{0} \implies 2\overrightarrow{GI} + \overrightarrow{GN} = \vec{0}.$$

### 2.3. Isotomcomplement

**Định nghĩa 5.** Cho $$\triangle ABC$$, trọng tâm $$G$$ và điểm $$P$$ bất kì. Điểm $$P'$$ thỏa mãn $$\overrightarrow{PG} = 2\overrightarrow{GP'}$$ được gọi là **điểm Complement** của điểm $$P$$ đối với $$\triangle ABC$$.

**Định nghĩa 6.** Cho $$\triangle ABC$$, trọng tâm $$G$$ và điểm $$P$$ bất kì. Điểm $$P'$$ thỏa mãn $$\overrightarrow{P'G} = 2\overrightarrow{GP}$$ được gọi là **điểm Anticomplement** của điểm $$P$$ đối với $$\triangle ABC$$.

**Định nghĩa 7.** **Điểm Isotomcomplement** của điểm $$P$$ đối với $$\triangle ABC$$ là điểm Complement của điểm liên hợp đẳng cự của điểm $$P$$.

**Định lý 10.** Cho $$\triangle ABC$$ và điểm $$P$$ bất kì trong mặt phẳng. Gọi $$\triangle A'B'C'$$ là tam giác Cevian của $$P$$ đối với $$\triangle ABC$$. Gọi $$A_1, B_1, C_1$$ theo thứ tự là trung điểm của $$B'C', C'A', A'B'$$. Khi đó $$AA_1, BB_1, CC_1$$ đồng quy tại điểm Isotomcomplement của điểm $$P$$ đối với $$\triangle ABC$$.

**Chứng minh.** Gọi $$G$$ là trọng tâm $$\triangle ABC$$, $$Q$$ là điểm liên hợp đẳng cự của $$P$$, $$Q'$$ là điểm Complement của $$Q$$. Gọi $$\triangle XYZ$$ là tam giác Cevian của $$Q$$ đối với $$\triangle ABC$$. Gọi $$D, E, F$$ lần lượt là điểm đối xứng của $$A, Y, Z$$ qua trung điểm của $$BC$$. $$B'E, C'F$$ lần lượt song song với $$AB, AC$$ nên áp dụng hệ quả định lý Pappus cho cặp đường thẳng $$BE$$ và $$CF$$ ta có $$A$$, giao điểm của $$BF$$ và $$CE$$, và giao điểm của $$B'E$$ và $$C'F$$ thẳng hàng. Mà giao điểm của $$B'E$$ và $$C'F$$ là đối xứng của $$A$$ qua $$A_1$$ nên $$AA_1, BF, CE$$ đồng quy. Do tính đối xứng qua trung điểm $$BC$$ nên $$AA_1 \parallel DQ$$. Mặt khác $$\frac{GD}{GA} = \frac{GQ}{GQ'} = -2$$ nên theo định lý Thales đảo ta có $$AQ' \parallel DQ$$. Như vậy $$AA_1$$ đi qua $$Q'$$. Tương tự $$BB_1, CC_1$$ cũng đi qua $$Q'$$.

**Hệ quả 2.** Gọi $$M_A, M_B, M_C, M_{A'}, M_{B'}, M_{C'}$$ lần lượt là trung điểm của $$BC, CA, AB, AA', BB', CC'$$. Khi đó $$M_A M_{A'}, M_B M_{B'}, M_C M_{C'}$$ đồng quy tại điểm Isotomcomplement của $$P$$ đối với $$\triangle ABC$$.

**Định nghĩa 8.** Cho $$\triangle ABC$$ và điểm $$P$$ bất kì. Gọi $$\triangle A_P B_P C_P$$ là tam giác Cevian của $$P$$ đối với $$\triangle ABC$$. $$(A_P B_P C_P)$$ lần lượt cắt $$BC, CA, AB$$ tại $$A_Q, B_Q, C_Q$$. Khi đó $$AA_Q, BB_Q, CC_Q$$ đồng quy tại $$Q$$. $$Q$$ được gọi là **điểm liên hợp Cyclocevian** của $$P$$ đối với $$\triangle ABC$$.

**Định lý 11.** Cho $$\triangle ABC$$ và điểm $$P$$ bất kì. Gọi $$Q$$ là điểm liên hợp Cyclocevian của $$P$$ đối với $$\triangle ABC$$. Gọi $$P', Q'$$ lần lượt là điểm Isotomcomplement của $$P, Q$$ đối với $$\triangle ABC$$. Chứng minh rằng $$P', Q'$$ là hai điểm liên hợp đẳng giác trong $$\triangle ABC$$.

**Chứng minh.** Gọi $$\triangle A_P B_P C_P, \triangle A_Q B_Q C_Q$$ lần lượt là tam giác Cevian của $$P, Q$$ đối với $$\triangle ABC$$. Gọi $$A_1, A_2$$ lần lượt là trung điểm của $$B_P C_P, B_Q C_Q$$. Do $$B_P C_P$$ đối song $$B_Q C_Q$$ nên $$AA_1$$ và $$AA_2$$ là hai đường đẳng giác góc $$A$$ trong $$\triangle ABC$$. Mặt khác theo Định lý 10 thì $$AA_1$$ đi qua $$P'$$, $$AA_2$$ đi qua $$Q'$$. Suy ra $$AP'$$ và $$AQ'$$ đẳng giác góc $$A$$. Tương tự cho các đỉnh $$B, C$$. Vậy $$P', Q'$$ là hai điểm liên hợp đẳng giác trong $$\triangle ABC$$.

**Hệ quả 3.** Cho $$\triangle ABC$$, trực tâm $$H$$, điểm Lemoine $$L$$. Khi đó điểm liên hợp đẳng cự của $$H'$$ (đẳng giác của liên hợp đẳng cự của $$H$$) chính là điểm Anticomplement của $$L$$.

### 2.4. Một số điểm đặc biệt

**Định lý 12.** Cho $$\triangle ABC$$ nội tiếp $$(O)$$, trực tâm $$H$$. Gọi $$H'$$ là điểm liên hợp đẳng giác của điểm liên hợp đẳng cự của $$H$$ đối với $$\triangle ABC$$. Khi đó $$H', O, H$$ thẳng hàng.

**Chứng minh.** Gọi $$D, E, F$$ lần lượt là giao điểm của $$AH, BH, CH$$ với $$BC, CA, AB$$. Gọi $$A', B', C'$$ lần lượt là giao điểm của tiếp tuyến tại $$B$$ và $$C$$, $$C$$ và $$A$$, $$A$$ và $$B$$ của $$(O)$$. Gọi $$X, Y, Z$$ lần lượt là hình chiếu của $$H$$ lên $$EF, FD, DE$$. Gọi $$V$$ là hình chiếu của $$A$$ lên $$EF$$. Do $$H, A$$ lần lượt là tâm nội tiếp và tâm bàng tiếp góc $$D$$ của $$\triangle DEF$$ nên $$X, V$$ đẳng cự trên $$EF$$. Suy ra $$H'$$ nằm trên $$AX$$. Tương tự $$H'$$ nằm trên $$BY$$ và $$CZ$$. Mặt khác vì $$\triangle A'B'C' \cup \triangle ABC$$ đồng dạng với $$\triangle DEF \cup \triangle XYZ$$ nên $$H'$$ là tâm vị tự của $$\triangle A'B'C'$$ và $$\triangle DEF$$. Hơn nữa $$H, O$$ lần lượt là tâm nội tiếp của $$\triangle DEF$$ và $$\triangle A'B'C'$$ nên $$H', O, H$$ thẳng hàng.

**Hệ quả 4.** Gọi $$O_1, H_1$$ lần lượt là điểm liên hợp đẳng cự của $$O, H$$ đối với $$\triangle ABC$$. Khi đó $$O_1', H', H$$ thẳng hàng (với $$O_1'$$ là đẳng giác của $$O_1$$).

**Định lý 13.** Cho $$\triangle ABC$$ nội tiếp $$(O)$$, tâm đường tròn Euler $$N$$. Gọi $$N'$$ là điểm liên hợp đẳng giác của điểm liên hợp đẳng cự của $$N$$ đối với $$\triangle ABC$$. Chứng minh rằng $$N'$$ là trọng tâm tam giác pedal của trực tâm $$H$$.

**Bổ đề 1.** Cho $$\triangle ABC$$, tâm nội tiếp $$I$$. Gọi $$M, N$$ lần lượt là tâm ngoại tiếp, tâm đường tròn Euler của $$\triangle BIC$$. Đường thẳng qua $$M$$ song song $$IN$$ cắt $$BC$$ tại $$X$$. Khi đó $$X$$ nằm trên đường thẳng Nagel của $$\triangle ABC$$.

**Chứng minh.** Gọi $$D$$ là trung điểm của $$BC$$. Gọi $$A_1, I_1, M_1$$ lần lượt là điểm đối xứng của $$A, I, M$$ qua $$D$$. Theo tính chất của đường tròn Euler thì $$N$$ là trung điểm của $$IM_1$$ và $$I_1, M, X$$ thẳng hàng. Gọi $$G, T$$ lần lượt là trọng tâm, điểm Nagel của $$\triangle ABC$$. Do $$\overrightarrow{GT} = 2\overrightarrow{IG}$$ nên $$T$$ nằm trên $$A_1 I_1$$ (hoặc tương ứng tỉ lệ). Gọi $$V$$ là hình chiếu của $$I_1$$ lên $$BC$$. Theo định nghĩa điểm Nagel thì $$V$$ nằm trên $$AT$$. Do $$I$$ là điểm Complement của $$T$$ đối với $$\triangle ABC$$ nên $$DI \parallel VT$$ nên $$\triangle DIM \sim \triangle VTI_1$$. Do đó $$BC, IT, I_1 M$$ đồng quy hay $$X$$ nằm trên đường thẳng Nagel của $$\triangle ABC$$.

**Chứng minh Định lý 13.** Gọi $$AH_a, BH_b, CH_c$$ là các đường cao của $$\triangle ABC$$ và $$O_a, N_a$$ lần lượt là tâm đường tròn ngoại tiếp, tâm đường tròn Euler của $$\triangle AH_b H_c$$. Gọi $$D$$ là giao điểm của $$AN'$$ và $$H_b H_c$$. Do $$AD$$ đi qua điểm liên hợp đẳng cự của $$N_a$$ đối với $$\triangle AH_b H_c$$, chú ý điểm đối xứng của $$O_a$$ qua $$H_b H_c$$ nằm trên $$AN_a$$ nên $$AN_a \parallel DO_a$$. Do $$A$$ là tâm đường tròn bàng tiếp góc $$H_a$$ của $$\triangle H_a H_b H_c$$ nên áp dụng Bổ đề 1 ta có $$AN'$$ đi qua trọng tâm của $$\triangle H_a H_b H_c$$. Tương tự $$BN'$$ và $$CN'$$ cũng đi qua trọng tâm của $$\triangle H_a H_b H_c$$ nên $$N'$$ là trọng tâm của $$\triangle H_a H_b H_c$$.

---

## 3. Bài tập đề nghị

1. **Bài toán 1.** Cho tam giác $$ABC$$ với hai điểm $$D, E$$ lần lượt nằm trên $$AC, AB$$ sao cho $$DE$$ đối song $$BC$$. Gọi $$H, K$$ lần lượt là hai điểm đẳng cự của $$D, E$$ trên $$AC, AB$$. Gọi $$X, Y$$ theo thứ tự là giao điểm của $$BC$$ với $$(AHB)$$ và $$(AKC)$$. Chứng minh rằng $$AX$$ và $$AY$$ là hai đường đẳng cự trong tam giác $$ABC$$.
2. **Bài toán 2.** Cho tam giác $$ABC$$ ngoại tiếp đường tròn $$(I)$$. Đường trung tuyến $$AM$$ của tam giác $$ABC$$ cắt $$(I)$$ tại $$L$$ và $$K$$. Từ $$L, K$$ kẻ đường thẳng song song $$BC$$ cắt $$(I)$$ lần lượt tại $$X, Y$$. Chứng minh rằng $$AX$$ và $$AY$$ là hai đường đẳng cự trong tam giác $$ABC$$.
3. **Bài toán 3.** Cho tam giác $$ABC$$. Gọi $$D$$ là một điểm di chuyển trên cạnh $$BC$$. Gọi $$E$$ là điểm đẳng cự của $$D$$ trên $$BC$$. $$AD$$ và $$AE$$ lần lượt cắt $$(ABC)$$ tại $$P, Q$$. Chứng minh $$PQ$$ luôn đi qua một điểm cố định khi $$D$$ thay đổi.
4. **Bài toán 4.** Chứng minh rằng đường thẳng đi qua $$A', B', C'$$ được đề cập ở Hệ quả 1 vuông góc với đường thẳng Euler của $$\triangle ABC$$.
5. **Bài toán 5.** Cho $$\triangle ABC$$ và điểm $$P$$ bất kì nằm trên $$(ABC)$$. Kẻ đường kính $$PQ$$ của $$(ABC)$$. Gọi $$P', Q'$$ lần lượt là hai điểm liên hợp đẳng cự của $$P, Q$$ đối với $$\triangle ABC$$. Chứng minh rằng $$P'Q$$ cắt $$PQ'$$ tại một điểm thuộc $$(ABC)$$.
6. **Bài toán 6.** Chứng minh rằng đường thẳng nối điểm liên hợp đẳng cự của hai điểm Brocard trong một tam giác vuông góc với đường thẳng Euler của tam giác ấy.
7. **Bài toán 7.** Cho $$\triangle ABC$$ nội tiếp $$(O)$$, tâm đường tròn Euler $$N$$ và điểm Kosnita $$K$$. Gọi $$N', K'$$ lần lượt là điểm liên hợp đẳng cự của $$N, K$$ đối với $$\triangle ABC$$. Chứng minh rằng $$KN$$ cắt $$K'N'$$ tại một điểm thuộc $$(O)$$.
8. **Bài toán 8.** Chứng minh rằng điểm liên hợp Cyclocevian của một điểm là điểm liên hợp đẳng cự của điểm Anticomplement của điểm liên hợp đẳng giác của điểm Complement của điểm liên hợp đẳng cự của điểm ấy.
9. **Bài toán 9.** Cho tứ giác $$ABCD$$. Gọi $$A', B', C', D'$$ lần lượt là điểm liên hợp đẳng cự của $$A, B, C, D$$ đối với $$\triangle BCD, \triangle CDA, \triangle DAB, \triangle ABC$$. Chứng minh rằng trung điểm của các đoạn thẳng $$AC, BD, A'C', B'D'$$ thẳng hàng.

---

Trên đây là tổng kết của tác giả về một số kết quả đối với đường đẳng cự. Mọi góp ý xin gửi về email: `chuyentoanltt1417@gmail.com`.

## Tài liệu tham khảo

1. Isotomic conjugate, Complement, Anticomplement, Cyclocevian conjugate, *Wolfram MathWorld*.
2. D. Grinberg, *Cyclocevian conjugate*: `http://mathforum.org/kb/message.jspa?messageID=1071639`
3. Nguyễn Trần Hữu Thịnh, *Isotomic Problem*: `http://artofproblemsolving.com/community/c6h1366001p7504596`
4. A. Myakishev, *On two remarkable lines related to a quadrilateral*, Forum Geometricorum, 6 (2006), 289–295: `http://forumgeom.fau.edu/FG2006volume6/FG200634.pdf`
