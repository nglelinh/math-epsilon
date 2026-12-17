---
layout: epsilon_article
issue_slug: "so-17"
slug: "14-mot-mo-rong-cua-duong-thang-steiner"
section: "Toán học & Olympic"
title: "Một mở rộng của đường thẳng Steiner"
author: "Nguyễn Ngọc Giang, Lê Viết Ân"
pages: "157–162"
year: 2020
lang: vi
permalink: /epsilon/so-17/mot-mo-rong-cua-duong-thang-steiner/
---

*Nguyễn Ngọc Giang (ĐH Ngân hàng TPHCM)*
*Lê Viết Ân (PTNK TPHCM)*

> **Tóm tắt.** Trong số trước của tạp chí Epsilon, đã có một mở rộng cho đường thẳng Simson. Trong số này, chúng tôi xin giới thiệu tiếp một mở rộng cho đường thẳng Steiner. Hơn nữa, bên cạnh đó chúng tôi còn giới thiệu thêm một áp dụng của mở rộng này.

### 1. Giới thiệu

Định lí về đường thẳng Steiner là một định lí nổi tiếng, được nhắc đến ở [1], [2] và [3]. Trong [5], định lí này được phát biểu như sau.

**Định lí 1.1.** *Nếu $$P$$ là một điểm nằm trên đường tròn ngoại tiếp tam giác $$ABC$$, thì các ảnh đối xứng của $$P$$ theo thứ tự qua các trục đối xứng $$BC$$, $$CA$$ và $$AB$$ nằm trên một đường thẳng đi qua trực tâm của tam giác $$ABC$$. Đường thẳng này được gọi là **đường thẳng Steiner** của $$P$$ đối với tam giác $$ABC$$.*

Và tại [4] và [5], chúng ta có một kết quả liên quan sau.

**Định lí 1.2 (N.S. Collings).** *Nếu một đường thẳng $$\mathcal{L}$$ đi qua trực tâm của tam giác $$ABC$$, thì các ảnh đối xứng của $$\mathcal{L}$$ theo thứ tự qua các trục đối xứng $$BC$$, $$CA$$ và $$AB$$ là đồng quy tại một điểm nằm trên đường tròn ngoại tiếp tam giác $$ABC$$. Điểm này được gọi là **cực Steiner** của $$\mathcal{L}$$ đối với tam giác $$ABC$$. Tất nhiên, $$\mathcal{L}$$ là đường thẳng Steiner của $$P$$ đối với tam giác $$ABC$$ khi và chỉ khi $$P$$ là cực Steiner của $$\mathcal{L}$$ đối với tam giác $$ABC$$.*

Định lí 1.1 có thể được mở rộng như sau.

**Định lí 1.3.** *Cho tam giác $$ABC$$ có đường tròn ngoại tiếp $$(O)$$ và trực tâm $$H$$. Một đường thẳng $$\ell$$ đi qua $$H$$. Cho điểm $$P$$ nằm trên $$(O)$$ và điểm $$Q$$ nằm trên $$\ell$$ ($$Q$$ có thể là điểm vô cực). Các đường thẳng $$AQ$$, $$BQ$$, $$CQ$$ theo thứ tự cắt lại $$(O)$$ tại $$A'$$, $$B'$$, $$C'$$. Các đường thẳng $$PA'$$, $$PB'$$, $$PC'$$ theo thứ tự cắt $$\ell$$ tại $$A_P$$, $$B_P$$, $$C_P$$. Gọi $$A_0$$, $$B_0$$, $$C_0$$ theo thứ tự là đối xứng của $$A_P$$ qua $$BC$$, $$B_P$$ qua $$CA$$, $$C_P$$ qua $$AB$$. Khi đó bốn điểm $$A_0$$, $$B_0$$, $$C_0$$ và $$H$$ nằm trên cùng một đường thẳng.*

Rõ ràng khi $$Q$$ thuộc $$PH$$ hoặc $$Q$$ thuộc $$(O)$$ thì chúng ta đều nhận được định lí 1.1.

Trong bài viết này, chúng tôi xin giới thiệu chứng minh của định lí 1.3. Chúng tôi sử dụng $$(O)$$, $$(XYZ)$$ theo thứ tự là kí hiệu đường tròn tâm $$O$$, và đường tròn ngoại tiếp tam giác $$XYZ$$.

### 2. Chứng minh của định lý 1.3

Chúng ta cần có một bổ đề sau.

**Bổ đề 2.1.** *Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. Một đường thẳng $$\ell$$. Cho điểm $$P$$ nằm trên $$(O)$$ và điểm $$Q$$ nằm trên $$\ell$$ ($$Q$$ có thể là điểm vô cực). Các đường thẳng $$AQ$$, $$BQ$$, $$CQ$$ theo thứ tự cắt lại $$(O)$$ tại $$A'$$, $$B'$$, $$C'$$. Các đường thẳng $$PA'$$, $$PB'$$, $$PC'$$ theo thứ tự cắt $$\ell$$ tại $$A_P$$, $$B_P$$, $$C_P$$. Khi đó các đường tròn $$(BCA_P)$$, $$(CAB_P)$$ và $$(ABC_P)$$ có một điểm chung nằm trên $$\ell$$.*

*Chứng minh.* (xem hình 1). Gọi $$A_1 := BC_P \cap CB_P$$; $$R$$ là giao điểm thứ hai của $$(ABC_P)$$ và $$\ell$$. Áp dụng định lí Pascal đảo cho sáu điểm $$\begin{pmatrix} B & P & C \\ C' & A_1 & B' \end{pmatrix}$$ với chú ý rằng ba điểm $$C_P = BA_1 \cap PC'$$, $$Q = BB' \cap CC'$$, $$B_P = PB' \cap CA_1$$ cùng thuộc đường thẳng $$\ell$$ và năm điểm $$B, P, C, C', B'$$ cùng thuộc đường tròn $$(O)$$. Suy ra $$A_1$$ thuộc $$(O)$$.

![Hình 1](/public/epsilon/so-17/figures/fig14-1.svg)

Sử dụng góc định hướng $$(\bmod\;\pi)$$, góc giữa hai đường thẳng, ta có

$$\begin{aligned}
(RA, RB_P) &\equiv (RA, RC_P) & &\text{(vì } R, B_P, C_P \text{ thẳng hàng)} \\
&\equiv (BA, BC_P) & &\text{(vì } B \in (ARC_P)\text{)} \\
&\equiv (BA, BA_1) & &\text{(vì } B, C_P, A_1 \text{ thẳng hàng)} \\
&\equiv (CA, CA_1) & &\text{(vì } C \in (ABA_1)\text{)} \\
&\equiv (CA, CB_P) & &\text{(vì } C, B_P, A_1 \text{ thẳng hàng)}.
\end{aligned}$$

Điều này chứng tỏ $$R$$ thuộc đường tròn $$(CAB_P)$$.

Chứng minh tương tự, ta cũng có $$R$$ thuộc đường tròn $$(BCA_P)$$.

Bổ đề 2.1 đã được chứng minh. $$\square$$

*Chứng minh định lí 1.3.* (xem hình 2). Theo như bổ đề 2.1, có điểm $$R := \ell \cap (BCA_P) \cap (CAB_P) \cap (ABC_P)$$.

Vì $$H$$ thuộc $$\ell$$ nên theo định lí 1.2, $$\ell$$ có điểm cực Steiner $$S$$ ứng với tam giác $$ABC$$.

Đường thẳng $$AH$$ cắt $$(O)$$ tại $$A$$ và $$A_2$$. Dễ dàng thấy rằng $$A_2$$ đối xứng với $$H$$ qua $$BC$$. Do đó

$$SA_2 \text{ đối xứng với } \ell \text{ qua } BC. \qquad (1)$$

Suy ra ba đường thẳng $$BC$$, $$\ell$$ và $$SA_2$$ hoặc đồng quy hoặc đôi một song song.

Nếu $$BC$$, $$\ell$$ và $$SA_2$$ đôi một song song thì chú ý rằng mỗi bộ bốn điểm $$(B, C, R, A_P)$$ và $$(B, C, S, A_2)$$ cũng thuộc một đường tròn nên $$R, S$$ theo thứ tự đối xứng với $$A_P, A_2$$ qua trung trực của $$BC$$. Suy ra $$R, S, A_P, A_2$$ cùng thuộc một đường tròn. Ngược lại, nếu $$I := BC \cap \ell \cap SA_2$$ thì theo tính chất của phương tích, ta có $$\overline{IR}\cdot\overline{IA_P} = \overline{IB}\cdot\overline{IC} = \overline{IS}\cdot\overline{IA_2}$$. Suy ra bốn điểm $$R, S, A_P, A_2$$ cùng thuộc một đường tròn.

Vậy trong mọi trường hợp, ta luôn có

$$R, S, A_P, A_2 \text{ cùng thuộc một đường tròn.} \qquad (2)$$

Mặt khác, dễ thấy

$$A_2A_P \text{ đối xứng với } HA_0 \text{ qua } BC. \qquad (3)$$

Ta có,

$$\begin{aligned}
(RS, \ell) &\equiv (RS, RA_P) & &\text{(vì } R, A_P \in \ell\text{)} \\
&\equiv (A_2S, A_2A_P) & &\text{(vì (2))} \\
&\equiv (HA_0, \ell) & &\text{(vì (1) và (3))}.
\end{aligned}$$

Suy ra $$RS$$ song song hoặc trùng với $$HA_0$$.

Chứng minh tương tự ta cũng có $$RS$$ song song hoặc trùng với $$HB_0$$ và $$HC_0$$.

Do đó bốn điểm $$A_0, B_0, C_0$$ và $$H$$ cùng thuộc một đường thẳng song song hoặc trùng với $$RS$$.

Định lí 1.3 đã được chứng minh. $$\square$$

![Hình 2](/public/epsilon/so-17/figures/fig14-2.svg)

### 3. Một áp dụng của định lý 1.3

**Định lí 3.1.** *Cho tam giác $$ABC$$ có đường tròn ngoại tiếp $$(O)$$ và trực tâm $$H$$. Một đường thẳng $$\ell$$ đi qua $$H$$. Cho điểm $$P$$ nằm trên $$(O)$$ và hai điểm $$Q$$ và $$D$$ cùng nằm trên $$\ell$$. Các đường thẳng $$AQ$$, $$BQ$$, $$CQ$$ theo thứ tự cắt lại $$(O)$$ tại $$A'$$, $$B'$$, $$C'$$. Các đường tròn $$(A'DP)$$, $$(B'DP)$$, $$(C'DP)$$ theo thứ tự cắt $$\ell$$ tại $$A_P$$, $$B_P$$, $$C_P$$. Gọi $$A_0$$, $$B_0$$, $$C_0$$ theo thứ tự là đối xứng của $$A_P$$ qua $$BC$$, $$B_P$$ qua $$CA$$, $$C_P$$ qua $$AB$$. Khi đó bốn điểm $$A_0$$, $$B_0$$, $$C_0$$ và $$H$$ nằm trên cùng một đường thẳng.*

- *Khi $$P$$ nằm trên $$\ell$$ thì đường thẳng $$\overline{A_0, B_0, C_0, H_0}$$ này chính là đường thẳng Steiner của $$P$$ ứng với tam giác $$ABC$$.*

*Chứng minh.* (xem hình 3). Đường thẳng $$DP$$ cắt $$(O)$$ tại $$P$$ và $$E$$; dựng dây cung $$EF$$ của $$(O)$$ song song hoặc trùng với $$\ell$$.

Sử dụng góc định hướng, ta có

$$\begin{aligned}
(A'A_P, EF) &\equiv (A'A_P, \ell) & &\text{(vì } EF \text{ cùng phương với } \ell\text{)} \\
&\equiv (A_PA', A_PD) & &\text{(vì } A_P, D \in \ell\text{)} \\
&\equiv (PA', PD) & &\text{(vì } P \in (A'DA_P)\text{)} \\
&\equiv (PA', PE) & &\text{(vì } E \in DP\text{)} \\
&\equiv (FA', FE) & &\text{(vì } F \in (A'EP)\text{)}.
\end{aligned}$$

![Hình 3](/public/epsilon/so-17/figures/fig14-3.svg)

Suy ra hai đường thẳng $$A'A_P$$ và $$A'F$$ trùng nhau. Do đó $$F$$ thuộc $$A'A_P$$.

Chứng minh tương tự ta cũng có $$F$$ cũng thuộc $$B'B_P$$ và $$C'C_P$$.

Áp dụng định lí 1.3 với chú ý rằng $$A_P = FA' \cap \ell$$, $$B_P = FB' \cap \ell$$ và $$C_P = FC' \cap \ell$$ thì ta có bốn điểm $$A_0, B_0, C_0$$ và $$H$$ cùng nằm trên một đường thẳng.

Định lí 3.1 đã được chứng minh. $$\square$$

### Tài liệu

1. *Steiner line*, available at `http://users.math.uoc.gr/~pamfilos/eGallery/problems/SteinerLine.html`.
2. *Steiner line*, available at `http://www.xtec.cat/~qcastell/ttw/ttweng/llistes/l_Steiner_r.html`.
3. *Droite de Steiner*, `https://fr.wikipedia.org/wiki/Droite_de_Steiner`.
4. S. N. Collings: *Reflections on a triangle 1*, Math. Gazette, 57 (1973) 291–293.
5. D. Grinberg, *Anti-Steiner points with respect to a triangle*, preprint 2003, available at `http://www.cip.ifi.lmu.de/~grinberg/geometry2.html`.
6. Jean-Pierre Ehrmann, *Steiner's Theorems on the Complete Quadrilateral*, Forum Geometricorum, Volume 4 (2004) 35–52.
7. C. Pohoata, *On the Euler Reflection Point*, Forum Geometricorum, Volume 10 (2010) 157–163.
8. P. Yiu, *Introduction to the Geometry of the Triangle*, 2001, new version of 2013, `math.fau.edu/Yiu/YIUIntroductionToTriangleGeometry130411.pdf`.
9. R. A. Johnson, *Advanced Euclidean Geometry*, 1929, Dover reprint 2007.
10. Nguyễn Minh Hà, *Hình Học Phẳng Định Hướng*, NXBGD Việt Nam.
