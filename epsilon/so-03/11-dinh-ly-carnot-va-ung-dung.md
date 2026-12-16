---
layout: epsilon_article
issue_slug: "so-03"
slug: "11-dinh-ly-carnot-va-ung-dung"
section: "Hình học"
title: "Định lý Carnot và ứng dụng"
author: "Vũ Thanh Tùng, Nguyễn Chương Chí"
pages: "181–192"
year: 2015
lang: vi
permalink: /epsilon/so-03/dinh-ly-carnot-va-ung-dung/
---

*Vũ Thanh Tùng, Nguyễn Chương Chí*

## 1. Lời giới thiệu

Vừa qua trên Forum *"Bài toán hay–Lời giải đẹp–Đam mê toán học"* đã diễn ra một cuộc thảo luận rất sôi nổi giữa các thành viên về một đề tài mà chúng tôi sẽ đề cập trong bài báo này.

Đầu tiên là một bài toán hay một giả thiết được đưa ra bởi Đào Thanh Oai. Khi đó, giả thiết này vẫn chưa có lời giải.

**Bài toán 1** *(Đề bài của Đào Thanh Oai [1])*. Cho tam giác $$ABC$$ có $$M_a, M_b, M_c$$ là trung điểm của các cạnh $$BC, CA, AB$$ và $$H_a, H_b, H_c$$ là chân các đường cao tương ứng với các đỉnh $$A, B, C$$. Gọi $$A_1, B_1, C_1$$ là tâm của ba đường tròn $$(AM_bH_c)$$, $$(BM_cH_a)$$ và $$(CM_aH_b)$$. Chứng minh rằng ba đường thẳng qua $$A_1, B_1, C_1$$ và vuông góc với ba cạnh $$BC, CA, AB$$ đồng quy.

Bài toán là một thử thách không nhỏ khi có rất nhiều điểm, nhiều đường. Trong khi đó, phương pháp chứng minh đồng quy lại rất đa dạng là sử dụng tứ giác nội tiếp, Ceva, Desargues, v.v. Tuy vậy, bài toán trên không quá phức tạp. Sử dụng định lý Carnot, chúng tôi đã chứng minh được bài toán trên một cách khá gọn gàng.

Ngay sau khi bài toán được chứng minh, đã có rất nhiều nghiên cứu sâu hơn và những hướng mở rộng khác nhau.

**Bài toán 2** *(Nguyễn Ngọc Giang [1])*. Cho tam giác $$ABC$$ có $$M_a, M_b, M_c$$ là ba trung điểm của các cạnh $$BC, CA, AB$$. Gọi $$P$$ là một điểm bất kỳ trên mặt phẳng chứa tam giác $$ABC$$ và có các hình chiếu vuông góc xuống $$BC, CA, AB$$ lần lượt là $$P_a, P_b, P_c$$. Gọi $$A_1, B_1, C_1$$ là tâm của ba đường tròn $$(AM_bP_c)$$, $$(BM_cP_a)$$, $$(CM_aP_b)$$. Chứng minh rằng ba đường thẳng qua $$A_1, B_1, C_1$$ và vuông góc với ba cạnh $$BC, CA, AB$$ đồng quy.

![Hình 11.1: Giả thiết của Đào Thanh Oai](/public/epsilon/so-03/figures/fig11-1.svg)

*Hình 11.1: Giả thiết của Đào Thanh Oai*

**Bài toán 3** *(Nguyễn Văn Lợi [1])*. Cho tam giác $$ABC$$ và hai điểm bất kỳ $$P, N$$ trên mặt phẳng. Gọi hình chiếu vuông góc của $$P$$ xuống $$BC, CA, AB$$ là $$P_a, P_b$$ và $$P_c$$ và của $$N$$ là $$N_a, N_b$$ và $$N_c$$. Gọi $$A_1, B_1, C_1$$ là tâm của ba đường tròn $$(AN_bP_c)$$, $$(BN_cP_a)$$ và $$(CN_aP_b)$$. Chứng minh rằng ba đường thẳng qua $$A_1, B_1, C_1$$ và lần lượt vuông góc với 3 cạnh $$BC, CA, AB$$ đồng quy.

Như vậy ban đầu Đào Thanh Oai dùng trực tâm và tâm ngoại tiếp, tiếp theo đó Nguyễn Ngọc Giang dùng điểm $$P$$ bất kỳ và tâm ngoại tiếp, còn Nguyễn Văn Lợi dùng hai điểm bất kỳ $$P$$ và $$N$$ làm dữ liệu cho giả thuyết của mình. Điều đáng lưu ý là ở đây cả ba giả thuyết đều đúng và được chứng minh một cách gọn gàng khi dùng định lý Carnot như là một công cụ chính.

Đến đây một câu hỏi đặt ra: Nếu chúng ta bỏ qua điều kiện bộ sáu điểm $$N_a, N_b, N_c, P_a, P_b, P_c$$ là hình chiếu vuông góc của hai điểm $$N, P$$ và chỉ để lại điều kiện là các điểm đó nằm trên ba cạnh của tam giác thì điều kiện cần và đủ để kết luận bài toán vẫn đúng là gì? Chúng tôi đã nghiên cứu lời giải của các bài toán đưa ra ở trên và đã tìm ra một điều kiện cần và đủ cho bộ sáu điểm $$N_a, N_b, N_c, P_a, P_b, P_c$$ sao cho kết luận của bài toán vẫn đúng.

![Hình 11.2: Hai tam giác trực giao](/public/epsilon/so-03/figures/fig11-2.svg)

*Hình 11.2: Hai tam giác trực giao*

**Bài toán 4** *(Bài toán tổng quát [1])*. Cho tam giác $$ABC$$ và sáu điểm $$N_a, P_a \in BC$$, $$N_b, P_b \in CA$$, $$N_c, P_c \in AB$$. Gọi $$A_1, B_1, C_1$$ lần lượt là tâm đường tròn ngoại tiếp các tam giác $$AN_bP_c$$, $$BN_cP_a$$ và $$CN_aP_b$$. Chứng minh rằng các đường thẳng qua $$A_1, B_1, C_1$$ và lần lượt vuông góc với $$BC, CA, AB$$ đồng quy khi và chỉ khi các đường trung trực của $$N_aP_a, N_bP_b, N_cP_c$$ đồng quy.

Rõ ràng các bài toán ở trên đều là những trường hợp đặc biệt của bài toán tổng quát vừa được giới thiệu. Cùng với việc nhắc lại nội dung định lý Carnot chúng tôi sẽ đưa ra một khái niệm mới – đại lượng Carnot, kèm theo đó là một số tính chất nhằm trợ giúp cho việc áp dụng định lý này. Lời giải của bài toán tổng quát cũng sẽ được đưa ra đầy đủ. Cuối cùng là một số bài toán dùng để minh họa cho định lý Carnot và để các bạn tự luyện tập.

![Hình 11.3: Bài toán tổng quát](/public/epsilon/so-03/figures/fig11-3.svg)

*Hình 11.3: Bài toán tổng quát*

---

## 2. Định lý Carnot

Xét hai tam giác $$ABC$$ và $$A'B'C'$$ trên mặt phẳng. Các đường thẳng $$d'_A, d'_B, d'_C$$ lần lượt đi qua $$A', B', C'$$ và vuông góc với $$BC, CA, AB$$. Ta định nghĩa **đại lượng Carnot** của tam giác $$A'B'C'$$ đối với tam giác $$ABC$$ như sau:

$$c_{ABC}(A'B'C') = (A'B^2 - A'C^2) + (B'C^2 - B'A^2) + (C'A^2 - C'B^2).$$

Đại lượng mới này được đưa ra vì nó rất tiện lợi cho việc phát biểu định lý Carnot theo cách mới. Chú ý rằng đại lượng Carnot phụ thuộc vào thứ tự các đỉnh khi ta xét hai tam giác. Nói cách khác $$c_{ABC}(A'B'C')$$ là khác với $$c_{ABC}(B'A'C')$$ hay $$c_{ABC}(A'C'B')$$.

**Định lý 1 (Định lý Carnot – 1803) [2].** Ba đường thẳng $$d'_A, d'_B, d'_C$$ lần lượt đi qua $$A', B', C'$$ và vuông góc với $$BC, CA, AB$$ đồng quy khi và chỉ khi

$$(A'B^2 - A'C^2) + (B'C^2 - B'A^2) + (C'A^2 - C'B^2) = 0$$

hay

$$c_{ABC}(A'B'C') = 0.$$

Từ định nghĩa của đại lượng Carnot ta thấy:

$$c_{ABC}(A'B'C') + c_{A'B'C'}(ABC) = 0.$$

Nhờ định lý Carnot, ta thấy rằng nếu $$d'_A, d'_B, d'_C$$ đồng quy tại một điểm $$X'$$ thì ba đường thẳng $$d_A, d_B, d_C$$ đi qua $$A, B, C$$ và vuông góc với $$B'C', C'A', A'B'$$ cũng sẽ đồng quy tại một điểm $$X$$ nào đó. Trong hình học, hai tam giác $$ABC$$ và $$A'B'C'$$ thỏa mãn điều kiện của định lý Carnot được gọi là **trực giao với nhau** (*orthologic*), hai điểm đồng quy được gọi là hai **tâm trực giao** (*orthologic centers*). $$X$$ được gọi là tâm trực giao của tam giác $$ABC$$ với tam giác $$A'B'C'$$ và $$X'$$ được gọi là tâm trực giao của tam giác $$A'B'C'$$ với tam giác $$ABC$$ [3].

Sau đây là một số tính chất của đại lượng Carnot.

**Bổ đề 1.** Gọi $$T_a, T_b, T_c$$ lần lượt là trung điểm của $$BC, CA, AB$$ và số thực $$k \in \mathbb{R}$$. Ta có:

1. $$c_{ABC}(A'B'C') = -2\left(\overrightarrow{BC}\cdot\overrightarrow{A'T_a} + \overrightarrow{CA}\cdot\overrightarrow{B'T_b} + \overrightarrow{AB}\cdot\overrightarrow{C'T_c}\right)$$.
2. Nếu $$A'_1A'_2 \perp BC$$, $$B'_1B'_2 \perp CA$$, $$C'_1C'_2 \perp AB$$ thì:

$$c_{ABC}(A'_1B'_1C'_1) = c_{ABC}(A'_2B'_2C'_2).$$

3. Những mệnh đề sau là tương đương:
   - (a) $$d'_A, d'_B, d'_C$$ đồng quy.
   - (b) $$(A'B^2 - A'C^2) + (B'C^2 - B'A^2) + (C'A^2 - C'B^2) = 0$$.
   - (c) $$c_{ABC}(A'B'C') = 0$$.
   - (d) $$c_{A'B'C'}(ABC) = 0$$.
   - (e) $$d_A, d_B, d_C$$ đồng quy.
4. Nếu $$\overrightarrow{A'_1A'_0} = k\overrightarrow{A'_1A'_2}$$, $$\overrightarrow{B'_1B'_0} = k\overrightarrow{B'_1B'_2}$$, $$\overrightarrow{C'_1C'_0} = k\overrightarrow{C'_1C'_2}$$ thì:
   - (a) $$c_{ABC}(A'_0B'_0C'_0) = k\cdot c_{ABC}(A'_1B'_1C'_1) + (1 - k)\cdot c_{ABC}(A'_2B'_2C'_2)$$.
   - (b) Nếu $$A'_1B'_1C'_1$$, $$A'_2B'_2C'_2$$ là trực giao với $$ABC$$ thì $$A'_0B'_0C'_0$$ cũng trực giao với $$ABC$$. Hơn nữa, $$\overrightarrow{X'_1X'_0} = k\overrightarrow{X'_1X'_2}$$ với $$X'_0, X'_1, X'_2$$ là các tâm trực giao của các tam giác $$A'_0B'_0C'_0$$, $$A'_1B'_1C'_1$$, $$A'_2B'_2C'_2$$ đối với tam giác $$ABC$$.

![Hình 11.4: Bổ đề 1.4](/public/epsilon/so-03/figures/fig11-4.svg)

*Hình 11.4: Bổ đề 1.4*

**Chứng minh.**

1. Ta có:

$$\begin{aligned}
A'B^2 - A'C^2 &= \overrightarrow{A'B}\cdot(\overrightarrow{A'C} - \overrightarrow{BC}) - \overrightarrow{A'C}\cdot(\overrightarrow{A'B} + \overrightarrow{BC}) \\
&= -\overrightarrow{BC}\cdot(\overrightarrow{A'B} + \overrightarrow{A'C}) \\
&= -2\overrightarrow{BC}\cdot\overrightarrow{A'T_a}.
\end{aligned}$$

Tương tự như vậy, ta có:

$$B'C^2 - B'A^2 = -2\overrightarrow{CA}\cdot\overrightarrow{B'T_b}; \qquad C'A^2 - C'B^2 = -2\overrightarrow{AB}\cdot\overrightarrow{C'T_c}.$$

Cộng ba đẳng thức trên, ta được:

$$c_{ABC}(A'B'C') = -2\left(\overrightarrow{BC}\cdot\overrightarrow{A'T_a} + \overrightarrow{CA}\cdot\overrightarrow{B'T_b} + \overrightarrow{AB}\cdot\overrightarrow{C'T_c}\right).$$

2. Từ phần 1 ta có:

$$c_{ABC}(A'_1B'_1C'_1) - c_{ABC}(A'_2B'_2C'_2) = -2\left(\overrightarrow{BC}\cdot\overrightarrow{A'_1A'_2} + \overrightarrow{CA}\cdot\overrightarrow{B'_1B'_2} + \overrightarrow{AB}\cdot\overrightarrow{C'_1C'_2}\right) = 0.$$

3. Trước hết ta thấy rằng: $$(b) \iff (c) \iff (d)$$. Ta sẽ chứng minh $$(a) \iff (c)$$. Gọi $$H$$ là giao điểm của $$d'_B$$ và $$d'_C$$. Khi đó, từ phần 2 ta có:

$$c_{ABC}(A'B'C') = c_{ABC}(A'HH) = c_{ABC}(HHH) - 2\overrightarrow{BC}\cdot\overrightarrow{A'H} = -2\overrightarrow{BC}\cdot\overrightarrow{A'H}.$$

Suy ra $$c_{ABC}(A'B'C') = 0 \iff \overrightarrow{BC}\cdot\overrightarrow{A'H} = 0 \iff BC \perp A'H$$. Như vậy $$(a) \iff (c)$$. Tương tự ta có: $$(e) \iff (d)$$.

4. (a) Từ giả thiết ta có:

$$\overrightarrow{T_aA'_0} = k\overrightarrow{T_aA'_1} + (1 - k)\overrightarrow{T_aA'_2}; \quad \overrightarrow{T_bB'_0} = k\overrightarrow{T_bB'_1} + (1 - k)\overrightarrow{T_bB'_2}; \quad \overrightarrow{T_cC'_0} = k\overrightarrow{T_cC'_1} + (1 - k)\overrightarrow{T_cC'_2}.$$

Từ ba đẳng thức trên và từ phần 1 ta suy ra hệ thức cần chứng minh.

(b) Gọi $$X'_0$$ là một điểm sao cho: $$\overrightarrow{X'_1X'_0} = k\overrightarrow{X'_1X'_2}$$. Từ định lý Thales ta có: $$A'_1X'_1 \parallel A'_0X'_0 \parallel A'_2X'_2$$. Mặt khác vì $$A'_1X'_1 \perp BC$$ nên $$A'_0X'_0 \perp BC$$. Tương tự ta có: $$B'_0X'_0 \perp CA$$, $$C'_0X'_0 \perp AB$$. Do đó $$X'_0$$ là tâm trực giao của tam giác $$A'_0B'_0C'_0$$ đối với tam giác $$ABC$$. $$\square$$

---

## 3. Lời giải bài toán tổng quát và bình luận

### 3.1. Lời giải của bài toán tổng quát

Gọi $$X_a, X_b, X_c$$ lần lượt là trung điểm của $$N_aP_a, N_bP_b, N_cP_c$$. Ta sẽ chứng minh rằng:

$$c_{ABC}(X_aX_bX_c) = c_{ABC}(A_1B_1C_1).$$

Thật vậy, gọi $$T_a, T_b, T_c$$ là các điểm sao cho $$AT_a, BT_b, CT_c$$ là đường kính của các đường tròn $$(A_1)$$, $$(B_1)$$ và $$(C_1)$$. Khi đó $$A_1, B_1, C_1$$ là trung điểm của $$AT_a, BT_b$$ và $$CT_c$$. Nhờ bổ đề 1 ta có:

$$c_{ABC}(T_aT_bT_c) + c_{ABC}(ABC) = 2\cdot c_{ABC}(A_1B_1C_1).$$

Tuy nhiên ta thấy rằng $$c_{ABC}(ABC) = 0$$, do đó:

$$c_{ABC}(T_aT_bT_c) = 2\cdot c_{ABC}(A_1B_1C_1).$$

Mặt khác cũng theo bổ đề 1 ta lại có:

![Hình 11.5: Lời giải bài toán tổng quát](/public/epsilon/so-03/figures/fig11-5.svg)

*Hình 11.5: Lời giải bài toán tổng quát*

$$\begin{aligned}
c_{ABC}(T_aT_bT_c) &= (T_aB^2 - T_aC^2) + (T_bC^2 - T_bA^2) + (T_cA^2 - T_cB^2) \\
&= (T_aB^2 - T_aA^2) - (T_aC^2 - T_aA^2) + (T_bC^2 - T_bB^2) \\
&\quad - (T_bA^2 - T_bB^2) + (T_cA^2 - T_cC^2) - (T_cB^2 - T_cC^2) \\
&= (BP_c^2 - AP_c^2) - (CN_b^2 - AN_b^2) + (CP_a^2 - BP_a^2) \\
&\quad - (AN_c^2 - BN_c^2) + (AP_b^2 - CP_b^2) - (BN_a^2 - CN_a^2) \\
&= c_{ABC}(N_aN_bN_c) + c_{ABC}(P_aP_bP_c) \\
&= 2\cdot c_{ABC}(X_aX_bX_c).
\end{aligned}$$

Từ đó, ta suy ra $$c_{ABC}(X_aX_bX_c) = c_{ABC}(A_1B_1C_1)$$. Áp dụng định lý Carnot ta có: các đường thẳng qua $$A_1, B_1, C_1$$ lần lượt vuông góc với $$BC, CA$$ và $$AB$$ đồng quy $$\iff c_{ABC}(A_1B_1C_1) = 0 \iff c_{ABC}(X_aX_bX_c) = 0 \iff$$ các đường thẳng qua $$X_a, X_b, X_c$$ lần lượt vuông góc với $$BC, CA$$ và $$AB$$ đồng quy $$\iff$$ các đường trung trực của $$N_aP_a, N_bP_b, N_cP_c$$ đồng quy.

### 3.2. Một số trường hợp đặc biệt

Trong bài toán trên, tập sáu điểm $$N_a, P_a, N_b, P_b, N_c, P_c$$ thỏa mãn điều kiện bài toán tổng quát có một số trường hợp đặc biệt sau:

- $$N_a, P_a, N_b, P_b, N_c, P_c$$ là giao điểm của một đường tròn $$(O)$$ với các cạnh của tam giác $$ABC$$. Khi đó, các đường trung trực của $$N_aP_a, N_bP_b, N_cP_c$$ đồng quy tại $$O$$.
- *(Giả thuyết của Nguyễn Văn Lợi đã nêu ở trên [1])* Gọi $$N_a, N_b, N_c$$ là hình chiếu của một điểm $$N$$ xuống $$BC, CA, AB$$; $$P_a, P_b, P_c$$ là hình chiếu của một điểm $$P$$ xuống $$BC, CA, AB$$. Khi đó ta dễ dàng nhận thấy các đường trung trực của $$N_aP_a, N_bP_b, N_cP_c$$ đồng quy tại trung điểm của $$NP$$.

Một trường hợp đặc biệt của $$(N_a, P_a, N_b, P_b, N_c, P_c)$$ sẽ được xây dựng trong một bài tập dưới đây.

Ngoài ra chúng ta thấy rằng vai trò của hai điểm $$N_a$$ và $$P_a$$ trên $$BC$$ là ngang nhau nên chúng ta có thể hoán đổi hai điểm này. Tương tự, chúng ta cũng có thể hoán đổi hai điểm $$N_b$$ và $$P_b$$, hai điểm $$N_c$$ và $$P_c$$. Như vậy, chúng ta có tám bộ ba đường thẳng đồng quy. Các bạn hãy thử vẽ hình và tìm ra những tính chất mới của tám điểm đồng quy này nhé!

---

## 4. Một số bài toán luyện tập

Tiếp theo là một số bài toán minh họa cho định lý Carnot và lời giải của chúng.

**Bài toán 5** *(ví dụ về bộ sáu điểm thỏa mãn điều kiện bài toán tổng quát)*. Cho tam giác $$ABC$$, một đường tròn đi qua $$B, C$$ cắt $$CA, AB$$ tại $$A_b, A_c$$; đường tròn đi qua $$C, A$$ cắt $$BC, BA$$ tại $$B_c, B_a$$; đường tròn đi qua $$A, B$$ cắt $$CA, CB$$ tại $$C_a, C_b$$. Chứng minh rằng các đường trung trực của các đoạn $$C_aB_a, A_bC_b, B_cA_c$$ đồng quy.

**Lời giải.** Gọi $$A_a, B_b, C_c$$ là trung điểm của $$C_aB_a, A_bC_b, B_cA_c$$. Theo định lý Carnot, chúng ta cần phải chứng minh rằng:

$$(AC_c^2 - BC_c^2) + (BA_a^2 - CA_a^2) + (CB_b^2 - AB_b^2) = 0.$$

![Hình 11.6: 6 điểm thỏa mãn điều kiện của bài toán tổng quát](/public/epsilon/so-03/figures/fig11-6.svg)

*Hình 11.6: 6 điểm thỏa mãn điều kiện của bài toán tổng quát*

Ta xét từng phần của biểu thức trên:

$$AC_c^2 - BC_c^2 = (\overline{AC_c} + \overline{BC_c})\cdot(\overline{AC_c} - \overline{BC_c}) = \overline{AB}\cdot(\overline{AC_c} - \overline{BC_c}).$$

Vì

$$\overline{AC_c} = \frac{1}{2}(\overline{AA_c} + \overline{AB_c}) = \frac{1}{2}(\overline{AA_c} + \overline{AB} - \overline{BB_c}),$$

$$\overline{BC_c} = \frac{1}{2}(\overline{BB_c} + \overline{AB} - \overline{AA_c}).$$

Do vậy

$$AC_c^2 - BC_c^2 = \overline{AB}(\overline{AA_c} - \overline{BB_c}).$$

Tương tự như trên:

$$BA_a^2 - CA_a^2 = \overline{BC}(\overline{BB_a} - \overline{CC_a}); \qquad CB_b^2 - AB_b^2 = \overline{CA}(\overline{CC_b} - \overline{AA_b}).$$

Do đó ta cần phải chứng minh:

$$\overline{AB}\cdot\overline{AA_c} + \overline{BC}\cdot\overline{BB_a} + \overline{CA}\cdot\overline{CC_b} = \overline{BA}\cdot\overline{BB_c} + \overline{CB}\cdot\overline{CC_a} + \overline{AC}\cdot\overline{AA_b}.$$

Vì bốn điểm $$B, C, A_c, A_b$$ đồng viên nên $$\overline{AB}\cdot\overline{AA_c} = \overline{AC}\cdot\overline{AA_b}$$. Tương tự, $$\overline{BC}\cdot\overline{BB_a} = \overline{BA}\cdot\overline{BB_c}$$ và $$\overline{CA}\cdot\overline{CC_b} = \overline{CB}\cdot\overline{CC_a}$$. Như vậy biểu thức trên đúng. Từ định lý Carnot, ta suy ra điều phải chứng minh. $$\square$$

**Bài toán 6** *(Định nghĩa orthopole (Soons – 1886) [4])*. Cho tam giác $$ABC$$ và một đường thẳng $$d$$ trên mặt phẳng. Gọi $$A', B', C'$$ lần lượt là hình chiếu của $$A, B, C$$ trên $$d$$. Chứng minh rằng các đường thẳng đi qua $$A', B', C'$$ và lần lượt vuông góc với $$BC, CA, AB$$ đồng quy tại $$P$$ (điểm đồng quy $$P$$ được gọi là *orthopole* của đường thẳng $$d$$ đối với tam giác $$ABC$$).

![Hình 11.7: Orthopole](/public/epsilon/so-03/figures/fig11-7.svg)

*Hình 11.7: Orthopole*

**Lời giải.** Ta có:

$$\begin{aligned}
c_{ABC}(A'B'C') &= (A'B^2 - A'C^2) + (B'C^2 - B'A^2) + (C'A^2 - C'B^2) \\
&= (B'B^2 + A'B'^2 - C'C^2 - A'C'^2) + (C'C^2 + B'C'^2 - A'A^2 - A'B'^2) \\
&\quad + (A'A^2 + A'C'^2 - B'B^2 - B'C'^2) \\
&= 0.
\end{aligned}$$

Từ định lý Carnot, ta có điều phải chứng minh. $$\square$$

**Bài toán 7** *(Hai tam giác trực giao hoàn toàn (định lý Pantazi) [3])*. Giả sử tam giác $$ABC$$ trực giao với tam giác $$A'B'C'$$ và $$B'C'A'$$. Chứng minh rằng tam giác $$ABC$$ cũng trực giao với tam giác $$C'A'B'$$.

**Lời giải.** Từ định nghĩa của đại lượng Carnot ta dễ dàng chứng minh được:

$$c_{ABC}(A'B'C') + c_{ABC}(B'C'A') + c_{ABC}(C'A'B') = 0.$$

Từ đó theo định lý Carnot: $$c_{ABC}(A'B'C') = 0$$; $$c_{ABC}(B'C'A') = 0$$. Do đó ta suy ra $$c_{ABC}(C'A'B') = 0$$. Theo định lý Carnot, ta có điều phải chứng minh. $$\square$$

---

## 5. Kết luận

Chúng tôi đã giới thiệu định lý Carnot, một công cụ rất hiệu quả khi cần chứng minh các đường thẳng vuông góc với ba cạnh của một tam giác đồng quy. Đại lượng Carnot là một khái niệm mới đã được đưa vào rất tiện lợi trong việc trình bày lời giải các bài toán một cách có hệ thống. Sử dụng định lý Carnot một bài toán tổng quát gần đây mới xuất hiện đã được giải quyết gọn gàng.

---

## Tài liệu tham khảo

1. Nhóm *"Bài toán hay – Lời giải đẹp – Đam mê toán học"*: `www.facebook.com/groups/Loicenter/`
2. Định lý Carnot: `www.cut-the-knot.org/pythagoras/Carnot.shtml`
3. Hai tam giác trực giao: `www.mathworld.wolfram.com/OrthologicTriangles.html`
4. Cực trực giao: `www.mathworld.wolfram.com/Orthopole.html`
