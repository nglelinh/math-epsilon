---
layout: epsilon_article
issue_slug: "so-16"
slug: "13-mot-mo-rong-cua-duong-thang-simson"
section: "Hình học"
title: "Một mở rộng của đường thẳng Simson"
author: "Nguyễn Minh Hà và Lê Viết Ân"
pages: "153–158"
year: 2019
lang: vi
permalink: /epsilon/so-16/mot-mo-rong-cua-duong-thang-simson/
---

*Nguyễn Minh Hà và Lê Viết Ân*

## Giới thiệu

Trong bài viết này, chúng tôi sẽ giới thiệu đến bạn đọc một mở rộng mới về đường thẳng Simson và một tính chất liên quan đến đường thẳng Simson mở rộng này.

## 1. Giới thiệu

Trong hình học, định lý về đường thẳng Simson được phát biểu như sau.

**Định lý 1.** Cho tam giác $$ABC$$ và một điểm $$P$$ nằm trên đường tròn ngoại tiếp của tam giác. Khi đó, các hình chiếu của điểm $$P$$ trên các cạnh của tam giác thẳng hàng.

Đường thẳng đi qua các hình chiếu đó được gọi là *Đường thẳng Simson* của điểm $$P$$ đối với tam giác $$ABC$$. Đường thẳng này được đặt theo tên của nhà toán học Robert Simson, [1]. Tuy nhiên, khái niệm này được xuất bản lần đầu bởi William Wallace, [2].

Điều ngược lại của định lý 1 cũng đúng, cụ thể là:

**Định lý 2.** Nếu hình chiếu của một điểm $$P$$ trên các cạnh của một tam giác thẳng hàng thì điểm $$P$$ nằm trên đường tròn ngoại tiếp của tam giác đó.

Đã có rất nhiều mở rộng cho định lý 1. Tuy nhiên, ở đây chúng tôi sẽ đưa ra một mở rộng mới cho định lý 1 như sau:

**Định lý 3.** Cho tam giác $$ABC$$ có trực tâm $$H$$. Xét điểm $$P$$ thuộc mặt phẳng tam giác. Một đường tròn $$(I)$$ đi qua $$H$$ và $$P$$ cắt $$AH, BH, CH$$ theo thứ tự tại $$A', B', C'$$. Điểm $$Q$$ bất kì thuộc $$(I)$$. Các đường thẳng đi qua $$P$$ song song với $$QA', QB', QC'$$ và cắt $$BC, CA, AB$$ theo thứ tự tại $$A_0, B_0, C_0$$. Khi đó:

a) Các điểm $$A_0, B_0, C_0$$ thẳng hàng khi và chỉ khi $$P$$ thuộc đường tròn ngoại tiếp tam giác $$ABC$$.

b) Trong trường hợp $$A_0, B_0, C_0$$ thẳng hàng thì giao điểm của hai đường thẳng $$A_0 B_0 C_0$$ và $$PQ$$ (nếu có) thì thuộc trung trực của $$PH$$.

Rõ ràng khi $$Q$$ trùng với $$H$$ thì ta được đường thẳng Simson–Wallace.

## 2. Phép chứng minh Định lý 3

a) (Xem Hình 1). Ta có

$$(PA_0, PB_0) \equiv (QA', QB') \equiv (HA', HB') \equiv (CB, CA) \equiv (CA_0, CB_0) \pmod{\pi}.$$

Suy ra $$P, C, A_0, B_0$$ đồng viên.

![Hình 1: Chứng minh các điểm A0, B0, C0 thẳng hàng](/public/epsilon/so-16/figures/fig13-1.svg)

Tương tự các điểm $$P, B, C_0, A_0$$ đồng viên và các điểm $$P, A, B_0, C_0$$ cũng đồng viên. Vậy

$$\begin{aligned}
(A_0 C_0, A_0 B_0) &\equiv (A_0 C_0, A_0 P) - (A_0 B_0, A_0 P) && \pmod{\pi} \\
&\equiv (BC_0, BP) - (CB_0, CP) && \pmod{\pi} \\
&\equiv (BA, BP) - (CA, CP) && \pmod{\pi} \\
&\equiv 0 && \pmod{\pi}.
\end{aligned}$$

Do đó $$A_0, B_0, C_0$$ thẳng hàng. $$\square$$

b) Theo câu a, rõ ràng thì ta có đường thẳng $$A_0B_0C_0$$. Ta xét hai trường hợp sau đây:

- *Trường hợp 1:* $$P$$ là giao điểm của $$(ABC)$$ với hoặc $$AH$$, hoặc $$BH$$ hoặc $$CH$$. Trường hợp này thì kết quả hiển nhiên.
- *Trường hợp 2:* $$P$$ không là giao điểm của $$(ABC)$$ và các đường cao của tam giác $$ABC$$. Khi đó, trung trực của $$HP$$ sẽ cắt các đường thẳng $$BC, CA, AB$$ (Hình 2).

![Hình 2: Giao điểm M của A0B0C0 và PQ thuộc trung trực của PH](/public/epsilon/so-16/figures/fig13-2.svg)

Gọi $$AH, BH, CH$$ cắt $$BC, CA, AB$$ thứ tự tại $$H_a, H_b, H_c$$ và $$D_a, D_b, D_c$$ là đối xứng của $$H$$ thứ tự qua $$BC, CA, AB$$ thì $$D_a, D_b, D_c \in (ABC)$$. Đường trung trực của $$HP$$ thứ tự cắt $$PQ, PH, BC, CA, AB$$ tại $$M, N, A_1, B_1, C_1$$.

Ta có

$$\begin{aligned}
(PA_1, PC_1) &\equiv (HC_1, HA_1) && \pmod{\pi} \\
&\equiv (HC_1, HN) + (HN, HA_1) && \pmod{\pi} \\
&\equiv (H_c C_1, H_c N) + (H_a N, H_a A_1) && \pmod{\pi} \\
&\equiv (AB, D_c P) + (D_a P, BC) && \pmod{\pi} \\
&\equiv (AB, BC) + (D_a P, D_c P) && \pmod{\pi} \\
&\equiv (BA, BC) + (D_a B, D_c B) && \pmod{\pi} \\
&\equiv (BA, BD_c) + (BD_a, BC) && \pmod{\pi} \\
&\equiv (BH, BA) + (BC, BH) && \pmod{\pi} \\
&\equiv (BC, BA) && \pmod{\pi} \\
&\equiv (BC_1, BA_1) && \pmod{\pi}.
\end{aligned}$$

Suy ra bốn điểm $$P, B, C_1, A_1$$ đồng viên.

Tương tự, các điểm $$P, C, A_1, B_1$$ đồng viên và $$P, A, B_1, C_1$$ đồng viên.

Lại có

$$\begin{aligned}
(C_0 C_1, M C_1) &\equiv (H_c C_1, N C_1) && \pmod{\pi} \\
&\equiv (H_c H, NH) && \pmod{\pi} \\
&\equiv (C'H, PH) && \pmod{\pi} \\
&\equiv (C'Q, PQ) && \pmod{\pi} \\
&\equiv (C_0 P, MP) && \pmod{\pi}.
\end{aligned}$$

Suy ra các điểm $$P, M, C_0, C_1$$ đồng viên.

Tương tự, ta cũng có các điểm $$P, M, B_0, B_1$$ đồng viên và $$P, M, A_0, A_1$$ đồng viên.

Từ các bộ bốn điểm đồng viên vừa chứng minh trên, ta có

$$\begin{aligned}
(MA_0, MC_0) &\equiv (MP, MC_0) - (MP, MA_0) && \pmod{\pi} \\
&\equiv (C_1 P, C_1 C_0) - (A_1 P, A_1 A_0) && \pmod{\pi} \\
&\equiv (C_1 P, C_1 B) - (A_1 P, A_1 B) && \pmod{\pi} \\
&\equiv 0 && \pmod{\pi}.
\end{aligned}$$

Suy ra ba điểm $$M, C_0, A_0$$ thẳng hàng.

Do đó $$M \in A_0 B_0 C_0$$. Ta có điều phải chứng minh. $$\square$$

## 3. Một số tính chất áp dụng của Định lý 3

**Định lý 4.** Cho tam giác $$ABC$$, $$(O)$$ là đường tròn ngoại tiếp, $$H$$ là trực tâm. $$(I)$$ là đường tròn bất kì đi qua $$H$$ và cắt $$(O)$$ tại $$P_1, P_2$$ và theo thứ tự cắt $$HA, HB, HC$$ tại $$A_0, B_0, C_0$$. Điểm $$Q$$ thuộc $$(I)$$. Các bộ hai điểm $$\{A_1, A_2\}$$, $$\{B_1, B_2\}$$, $$\{C_1, C_2\}$$ theo thứ tự thuộc $$BC, CA, AB$$ sao cho $$P_1 A_1 \parallel P_2 A_2 \parallel Q A_0$$, $$P_1 B_1 \parallel P_2 B_2 \parallel Q B_0$$, $$P_1 C_1 \parallel P_2 C_2 \parallel Q C_0$$. Chứng minh rằng

1. Các bộ ba điểm $$\{A_1, B_1, C_1\}$$ và $$\{A_2, B_2, C_2\}$$ thẳng hàng, kí hiệu $$\Delta_1, \Delta_2$$ theo thứ tự là các đường thẳng chứa các bộ ba điểm này.
2. $$2(\Delta_1, \Delta_2) \equiv (\overrightarrow{OP_1}, \overrightarrow{OP_2}) \pmod{2\pi}$$.

*Lời giải.* (Xem Hình 3).

1. Các bộ ba điểm $$\{A_1, B_1, C_1\}$$ và $$\{A_2, B_2, C_2\}$$ thẳng hàng theo định lý 3.

![Hình 3: Hai đường thẳng Simson mở rộng Δ1 và Δ2](/public/epsilon/so-16/figures/fig13-3.svg)

2. Ta có

$$\begin{aligned}
(\Delta_1, \Delta_2) &\equiv (A_1 C_1, A_2 B_2) && \pmod{\pi} \\
&\equiv (A_1 C_1, A_1 B) + (A_2 C, A_2 B_2) && \pmod{\pi} \\
&\equiv (P_1 C_1, P_1 B) + (P_2 C, P_2 B_2) && \pmod{\pi} \\
&\equiv (HC, P_1 B) + (P_2 C, P_1 B) && \pmod{\pi} \\
&\equiv (AB, AC) + (P_2 C, P_1 B) && \pmod{\pi} \\
&\equiv (AB, P_1 B) + (P_2 C, AC) && \pmod{\pi} \\
&\equiv (AB, P_1 B) + (P_2 B, AB) && \pmod{\pi} \\
&\equiv (P_2 B, P_1 B) && \pmod{\pi} \\
&\equiv \frac{1}{2}(\overrightarrow{OP_1}, \overrightarrow{OP_2}) && \pmod{\pi}. \qquad \square
\end{aligned}$$

## Tài liệu

[1] Gibson History 7 - Robert Simson. `http://www-groups.dcs.st-and.ac.uk/~history/Extras/Gibson_history_7.html`

[2] Simson line. `http://www.cut-the-knot.org/Curriculum/Geometry/Simpson.shtml`

[3] Đường thẳng Simson, `https://vi.wikipedia.org/wiki/Đường_thẳng_Simson`.
