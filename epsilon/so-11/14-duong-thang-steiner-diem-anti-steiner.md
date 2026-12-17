---
layout: epsilon_article
issue_slug: "so-11"
slug: "14-duong-thang-steiner-diem-anti-steiner"
section: "Hình học"
title: "Đường thẳng Steiner. Điểm Anti-Steiner"
author: "Ngô Quang Dương"
pages: "113–124"
year: 2016
lang: vi
permalink: /epsilon/so-11/duong-thang-steiner-diem-anti-steiner/
---

*Ngô Quang Dương (ĐHKHTN-ĐHQGHN)*

**Tóm tắt.** Trong Epsilon số 7, tác giả đã có một bài viết về đường thẳng Simson. Như một sự tiếp nối, xin đem tới bạn đọc bài viết về đường thẳng Steiner và điểm Anti-Steiner.

## 1. Đường thẳng Steiner

### 1.1. Đường thẳng Steiner trong tam giác

**Định lý 1 (Steiner).** $$P$$ nằm trên đường tròn ngoại tiếp $$\triangle ABC$$ thì đối xứng của $$P$$ qua ba cạnh tam giác và trực tâm $$\triangle ABC$$ thẳng hàng.

![Hình 1 — Đường thẳng Steiner của tam giác](/public/epsilon/so-11/figures/fig14-1.svg)

*Chứng minh.* $$P_a, P_b, P_c$$ là đối xứng của $$P$$ qua $$BC, CA, AB$$, $$H$$ là trực tâm $$\triangle ABC$$. Lưu ý

$$(HB, HC) \equiv (AC, AB) \pmod{\pi},$$

$$(P_a B, P_a C) \equiv (PC, PB) \equiv (AC, AB) \pmod{\pi}.$$

Từ đó, $$P_a$$ nằm trên $$(HBC)$$, tương tự, $$P_b$$ thuộc $$(HCA)$$ và $$P_c$$ thuộc $$(HAB)$$. Ta có

$$
\begin{aligned}
(HP_b, HP_c) &\equiv (HP_b, HA) + (HA, HP_c) \pmod{\pi} \\
&\equiv (BP_b, BA) + (CA, CP_c) \pmod{\pi} \\
&\equiv (BA, BP) + (CP, CA) \pmod{\pi} \\
&\equiv 0 \pmod{\pi}.
\end{aligned}
$$

Vậy $$P_b, P_c, H$$ thẳng hàng. Mà từ đường thẳng Simson, $$P_a, P_b, P_c$$ thẳng hàng nên $$H, P_a, P_b, P_c$$ thẳng hàng. $$\blacksquare$$

**Định lý 2.** Parabol nhận $$P$$ làm tiêu điểm và đường thẳng Steiner của $$P$$ làm đường chuẩn thì tiếp xúc với ba cạnh tam giác.

*Chứng minh.* Thực ra, bản chất của tính chất này lại là tính chất quang hình học của parabol: Cho trước một parabol có tiêu điểm $$F$$, đường chuẩn $$\ell$$ và điểm $$M$$ trên parabol. Tiếp tuyến của parabol tại $$M$$ là phân giác ngoài của góc tạo bởi $$MF$$ và tia $$Mx$$ vuông góc với đường chuẩn, không cắt đường chuẩn.

Ở đây xin đưa ra một chứng minh không sử dụng tọa độ. Gọi $$H$$ là hình chiếu vuông góc của $$M$$ lên đường chuẩn thì $$F$$ và $$H$$ đối xứng qua phân giác ngoài của $$\widehat{FMx}$$. Giả sử đường phân giác ngoài $$\widehat{FMx}$$ còn một điểm chung $$M'$$ nữa với parabol thì $$M'F = d(M', \ell)$$. Mà $$M'F = M'H$$ nên $$M'H = d(M', \ell)$$ — điều này chứng tỏ $$M'$$ trùng $$M$$. Vậy phân giác ngoài của $$\widehat{FMx}$$ tiếp xúc parabol. Ngoài ra ta có thể phát biểu tính chất quang hình học theo cách khác: $$H$$ nằm trên đường chuẩn thì trung trực $$FH$$ tiếp xúc parabol.

Quay lại với đường thẳng Steiner, theo như cách phát biểu trên thì trung trực $$PP_a, PP_b, PP_c$$ tiếp xúc parabol. Nói cách khác là parabol tiếp xúc với ba cạnh của $$\triangle ABC$$. $$\blacksquare$$

### 1.2. Đường thẳng Steiner, đường thẳng Newton của tứ giác toàn phần

Ta định nghĩa *tứ giác toàn phần* là một hình phẳng, bao gồm 4 đường thẳng đôi một cắt nhau và các giao điểm của chúng, 3 đường bất kì trong số đó không đồng quy. Tứ giác toàn phần được kí hiệu chuẩn bởi 4 đường thẳng cấu thành nên nó. Trong rất nhiều tài liệu khác lại kí hiệu tứ giác toàn phần bằng 6 đỉnh của chúng — cách kí hiệu như vậy ngắn gọn, song dễ gây nhầm lẫn về thứ tự đỉnh. Trong mục này, ta xét tứ giác toàn phần tạo bởi 4 đường thẳng $$a, b, c, d$$ và ta kí hiệu tứ giác toàn phần đó là $$(a, b, c, d)$$.

**Định lý 3.** Trực tâm $$\triangle bcd, \triangle cda, \triangle dab, \triangle abc$$ thẳng hàng. Trong đó $$\triangle bcd$$ là tam giác tạo bởi 3 đường thẳng $$b, c, d$$.

*Chứng minh.* Theo định lý Miquel về các đường tròn đồng quy thì ta có được đường tròn ngoại tiếp của 4 tam giác thành phần $$\triangle bcd, \triangle cda, \triangle dab, \triangle abc$$ đồng quy tại một điểm $$M$$ (điểm Miquel của tứ giác toàn phần). Từ đây lấy đối xứng $$M$$ qua 4 cạnh của tứ giác toàn phần, theo Định lý 1 ta có điều phải chứng minh. $$\blacksquare$$

**Định lý 4 (Đường tròn Miquel).** Điểm Miquel của $$(a, b, c, d)$$, tâm ngoại tiếp của 4 tam giác thành phần cùng thuộc một đường tròn.

![Hình 2 — Tứ giác toàn phần và đường tròn Miquel](/public/epsilon/so-11/figures/fig14-2.svg)

*Chứng minh (dựa theo J. W. Clawson).* Ở đây tác giả đưa ra cách chứng minh khá mới mẻ bằng nghịch đảo — để cho thấy mối liên hệ giữa đường tròn này với đường thẳng Steiner. Chỉ đơn giản bằng cộng góc, ta thu được các cặp tam giác sau đồng dạng thuận: $$\triangle M P_{db} P_{dc} \sim \triangle M P_{ab} P_{ca}$$, $$\triangle M P_{dc} P_{bc} \sim \triangle M P_{da} P_{bc}$$. Điều này dẫn tới hai hệ quả quan trọng:

$$M P_{bc} \cdot M P_{da} = M P_{ca} \cdot M P_{db} = M P_{ab} \cdot M P_{dc} = k$$

và các góc $$\angle(M P_{bc}, M P_{da}), \angle(M P_{ca}, M P_{db}), \angle(M P_{ab}, M P_{dc})$$ có chung một phân giác $$\ell$$. Xét phép biến hình $$\Psi$$ là hợp của phép nghịch đảo cực $$M$$, phương tích $$k$$ và phép đối xứng qua $$\ell$$. Gọi $$M A', M B', M C', M D'$$ là đường kính của đường tròn ngoại tiếp $$\triangle bcd, \triangle cda, \triangle dab, \triangle abc$$.

$$\Psi \colon P_{bc}, P_{da}, P_{ca}, P_{db}, P_{ab}, P_{dc} \mapsto P_{da}, P_{bc}, P_{db}, P_{ca}, P_{dc}, P_{ab},$$

$$\Psi \colon (P_{db} P_{dc} P_{bc}) \to P_{ca} P_{ab} P_{ad}.$$

Do đó, $$\Psi(A')$$ là hình chiếu vuông góc của $$M$$ lên đường thẳng $$P_{ca} P_{ab}$$ (tức $$a$$), hay tương đương là qua phép biến hình $$\Psi$$, tâm của đường tròn ngoại tiếp $$\triangle bcd$$ thành đối xứng của $$M$$ qua $$a$$. Tương tự, $$\Psi$$ biến tâm ngoại tiếp của 4 tam giác thành phần thành đối xứng của điểm Miquel qua 4 cạnh của tứ giác toàn phần. Do đó 4 tâm đường tròn ngoại tiếp và điểm Miquel cùng thuộc một đường tròn. $$\blacksquare$$

**Chú ý.**
1. Theo Định lý 2, có duy nhất một parabol tiếp xúc với 4 cạnh của tứ giác toàn phần và parabol đó có tiêu điểm là điểm Miquel, đường chuẩn là đường thẳng Steiner.
2. Phép biến hình $$\Psi$$ được giới thiệu lần đầu bởi J. W. Clawson trong một bài báo trên *AMM* vào năm 1919 [3] và có nhiều ý nghĩa quan trọng trong việc tìm hiểu các đối tượng của tứ giác toàn phần và trong việc giải quyết nhiều bài toán. $$\Psi$$ biến $$a, b, c, d$$ lần lượt thành đường tròn ngoại tiếp $$\triangle bcd, \triangle cda, \triangle dab, \triangle abc$$. Từ đó ta thu được hệ quả đẹp là tứ giác toàn phần ngoại tiếp một đường tròn khi và chỉ khi tồn tại một đường tròn tiếp xúc với đường tròn ngoại tiếp của 4 tam giác $$bcd, cda, dab, abc$$.

**Định lý 5 (Đường thẳng Newton và đường thẳng Steiner).** Đường thẳng Steiner vuông góc với đường thẳng đi qua trung điểm của $$P_{da} P_{bc}, P_{db} P_{ca}, P_{dc} P_{ab}$$.

*Chứng minh.* $$H_a, H_b, H_c, H_d$$ là trực tâm $$\triangle bcd, \triangle cda, \triangle dab, \triangle abc$$. Gọi $$A_d, B_d, C_d$$ là hình chiếu vuông góc của $$H_a$$ lên các đường thẳng $$b, c, d$$. Với trực tâm thì ta luôn có được

$$H_a P_{bc} \cdot H_a A_d = H_a P_{dc} \cdot H_a B_d = H_a P_{db} \cdot H_a C_d.$$

Điều này tương đương với việc $$H_a$$ có cùng phương tích với các đường tròn đường kính $$P_{bc} P_{da}, P_{ca} P_{db}, P_{ab} P_{dc}$$. Tương tự với $$H_b, H_c, H_d$$ là có được điều phải chứng minh. $$\blacksquare$$

**Chú ý.** Nói thêm về lịch sử. Đường thẳng Steiner là trục đẳng phương của ba đường tròn đường kính $$P_{bc} P_{da}, P_{ca} P_{db}, P_{ab} P_{dc}$$ chính là nội dung của định lý Gauss-Bodenmiller. Trước Gauss, Newton đã khám phá ra rằng mọi conic tiếp xúc với 4 cạnh của tứ giác toàn phần đều có tâm thuộc một đường thẳng (các bạn học sinh được biết tới và sử dụng trường hợp đặc biệt khi conic là đường tròn tiếp xúc 4 cạnh tứ giác toàn phần). Đường thẳng Newton vì thế còn được gọi là đường thẳng Newton-Gauss hay đường thẳng Gauss.

Đường thẳng Steiner còn đi qua một số điểm đặc biệt khác.

**Định lý 6.** Một số điểm khác trên đường thẳng Steiner của tứ giác toàn phần:

1. *(A. Dixit, D. Grinberg)* Cực trực giao của $$a, b, c, d$$ lần lượt với $$\triangle bcd, \triangle cda, \triangle dab, \triangle abc$$.
2. *(Điểm Morley)* $$N_a, N_b, N_c, N_d$$ là tâm đường tròn chín điểm của $$\triangle bcd, \triangle cda, \triangle dab, \triangle abc$$. Đường thẳng đi qua $$N_a, N_b, N_c, N_d$$ và vuông góc với $$a, b, c, d$$ đồng quy tại một điểm trên đường thẳng Steiner của $$(a, b, c, d)$$.

*Chứng minh.* Tương tự như trong chứng minh Định lý 5, ta định nghĩa các điểm $$B_c, B_d, B_a, C_d, C_a, C_b, D_a, D_b, D_c$$.

1. $$D_d$$ là cực trực giao của $$d$$ với $$\triangle abc$$. Khi đó, $$B_d D_d, C_d D_d$$ vuông góc với $$b, c$$. Dễ thấy $$\triangle B_d C_d D_d$$ và $$\triangle P_{dc} P_{db} H_a$$ có các cạnh tương ứng song song nên có duy nhất một phép vị tự biến $$\triangle B_d C_d D_d$$ thành $$\triangle P_{dc} P_{db} H_a$$, tâm của phép vị tự là $$T$$ — giao điểm của $$D_d H_a$$ với $$d$$. Theo định lý Thales:

$$\frac{T H_a}{T D_d} = \frac{T P_{dc}}{T B_d} = \frac{T P_{db}}{T C_d},$$

do đó $$T P_{dc} \cdot T C_d = T P_{db} \cdot T B_d$$ nên $$T$$ thuộc trục đẳng phương của hai đường tròn đường kính $$P_{ab} P_{dc}$$ và $$P_{ca} P_{db}$$. Điều này có nghĩa là $$D_d$$ cũng thuộc trục đẳng phương của hai đường tròn này, tức là $$D_d$$ thuộc đường thẳng Steiner của $$(a, b, c, d)$$.

2. Các chứng minh khác của định lý này đều phụ thuộc vào hình vẽ, hoặc dùng lượng giác. Đây là một ứng dụng đơn giản của phép chiếu vector. Ở đây ta chỉ ra điểm đồng quy là trọng tâm của 4 điểm $$H_a, H_b, H_c, H_d$$. Gọi $$G_a$$ là trọng tâm $$\triangle bcd$$.

$$\overrightarrow{N_a P_{bc}} + \overrightarrow{N_a P_{db}} + \overrightarrow{N_a P_{dc}} = 3\overrightarrow{N_a G_a} = -\overrightarrow{N_a H_a}.$$

Vì vậy $$N_a$$ là trọng tâm của 4 điểm $$P_{bc}, P_{db}, P_{dc}, H_a$$. Kí hiệu $$\operatorname{Pj}_a$$ là phép chiếu theo phương vuông góc với $$a$$ xuống đường thẳng Steiner thì:

$$\operatorname{Pj}_a \colon P_{bc}, P_{db}, P_{dc}, H_a, N_a \mapsto H_d, H_c, H_b, H_a, N.$$

Do phép chiếu vector bảo toàn bộ số tâm tỉ cự nên $$\overrightarrow{N H_a} + \overrightarrow{N H_b} + \overrightarrow{N H_c} + \overrightarrow{N H_d} = \vec{0}$$. Do vậy $$N$$ là trọng tâm của $$H_a, H_b, H_c, H_d$$. Chứng minh tương tự, đường thẳng qua $$N_b, N_c, N_d$$ vuông góc với $$b, c, d$$ đều đi qua $$N$$. $$\blacksquare$$

**Chú ý.** Đối với tất cả các bạn học sinh, Định lý 6.2 được biết tới là bài IMO Shortlist 2009 nhưng thực tế đã được phát hiện và đề cập bởi Frank Morley (đây cũng chính là tác giả của định lý tam giác đều từ việc chia ba các góc cực kì nổi tiếng) trong một bài báo [2] vào năm 1903 sớm hơn tới hơn một thế kỉ.

## 2. Điểm Anti-Steiner

Từ một điểm trên đường tròn ngoại tiếp tam giác, ta xác định được một đường thẳng Steiner qua trực tâm. Điều ngược lại là một đường thẳng qua trực tâm thì có một điểm trên đường tròn ngoại tiếp nhận đường thẳng ấy làm đường thẳng Steiner.

**Định lý 7 (Định lý Collings).** $$\ell$$ là một đường thẳng qua trực tâm $$\triangle ABC$$, đối xứng của $$\ell$$ qua ba cạnh của $$\triangle ABC$$ đồng quy tại một điểm trên $$(ABC)$$.

![Hình 3 — Định lý Collings và điểm Anti-Steiner](/public/epsilon/so-11/figures/fig14-3.svg)

*Chứng minh.* $$\ell$$ cắt $$BC, CA, AB$$ lần lượt tại $$D, E, F$$. $$H_a, H_b, H_c$$ đối xứng với $$H$$ qua $$BC, CA, AB$$. Do $$(HB, HC) \equiv (AC, AB)$$, $$(HC, HA) \equiv (BA, BC)$$, $$(HA, HB) \equiv (CB, CA) \pmod{\pi}$$ nên $$H_a, H_b, H_c$$ thuộc $$(ABC)$$.

$$
\begin{aligned}
(E H_b, F H_c) &\equiv (E H_b, CA) + (AC, AB) + (AB, F H_c) \pmod{\pi} \\
&\equiv (CA, \ell) + (AC, AB) + (\ell, AB) \pmod{\pi} \\
&\equiv 2(AC, AB) \pmod{\pi} \\
&\equiv (H_a H_b, H_a H_c) \pmod{\pi}.
\end{aligned}
$$

Từ điều này dẫn đến giao điểm của $$E H_b, F H_c$$ thuộc $$(ABC)$$. Tương tự, giao điểm của $$F H_c$$ và $$D H_a$$ thuộc $$(ABC)$$ nên $$D H_a, E H_b, F H_c$$ đồng quy trên $$(ABC)$$. $$\blacksquare$$

**Chú ý.** Điểm đồng quy được gọi là điểm Collings hoặc điểm Anti-Steiner của đường thẳng $$\ell$$. Có thể dễ dàng nhận thấy rằng đối xứng của điểm này qua ba cạnh của $$\triangle ABC$$ đều thuộc $$\ell$$. Ngoài ra, người ta còn gọi điểm Anti-Steiner của đường thẳng $$HP$$ là điểm Anti-Steiner của $$P$$, hay điểm Collings của $$P$$.

**Định lý 8.** Cho 4 điểm $$A, B, C, P$$. $$P_a, P_b, P_c$$ đối xứng với $$P$$ qua $$BC, CA, AB$$. $$PA, PB, PC$$ cắt $$(ABC)$$ tại $$D, E, F$$. Khi đó $$(A P_b P_c), (B P_c P_a), (C P_a P_b), (P P_a D), (P P_b E), (P P_c F)$$ đi qua điểm Anti-Steiner của $$P$$.

*Chứng minh.* Lấy $$H$$ là trực tâm $$\triangle ABC$$ và $$H_a, H_b, H_c$$ đối xứng với $$H$$ qua $$BC, CA, AB$$. Theo định lý Collings, $$P_a H_a, P_b H_b, P_c H_c$$ đồng quy tại một điểm $$S$$. Chỉ cần chứng minh $$(A P_b P_c)$$ và $$(P P_a D)$$ đi qua $$S$$ là đủ. Chỉ đơn giản bằng cộng góc:

$$
\begin{aligned}
(S P_b, S P_c) &\equiv (H_b P_b, H_c P_c) \pmod{\pi} \\
&\equiv (H_b P_b, AC) + (AC, AB) + (AB, H_c P_c) \pmod{\pi} \\
&\equiv (AC, HP) + (AC, AB) + (HP, AB) \pmod{\pi} \\
&\equiv 2(AC, AB) \pmod{\pi} \\
&\equiv (A P_b, A P_c) \pmod{\pi}.
\end{aligned}
$$

$$(SD, S P_a) \equiv (SD, S H_a) \equiv (AD, A H_a) \equiv (PD, P P_a) \pmod{\pi} \quad (A H_a \parallel P P_a).$$

Từ đó kết luận $$(A P_b P_c), (P P_a D)$$ và tương tự, các đường tròn còn lại đi qua $$S$$. $$\blacksquare$$

Điểm Anti-Steiner còn xuất hiện trong chứng minh của các định lý Fontené.

**Định lý 9 (Định lý Fontené).** $$\triangle ABC$$ có tâm ngoại tiếp $$O$$. $$P$$ là điểm bất kì. $$D, E, F$$ là hình chiếu vuông góc của $$P$$ lên $$BC, CA, AB$$. $$EF, FD, DE$$ lần lượt cắt đường trung bình ứng với $$A, B, C$$ của $$\triangle ABC$$ tại $$X, Y, Z$$.

1. $$DX, EY, FZ$$ đồng quy tại giao điểm của $$(DEF)$$ và đường tròn chín điểm của $$\triangle ABC$$.
2. Khi $$P$$ chạy trên đường thẳng đi qua $$O$$ thì $$(DEF)$$ luôn đi qua một điểm cố định.

Trong Định lý 9, điểm đồng quy chính là điểm Anti-Steiner của $$P$$ với tam giác có các đỉnh là trung điểm $$BC, CA, AB$$. Định lý 9, cùng với một số cấu hình khác có xuất hiện điểm Anti-Steiner, bạn đọc có thể tham khảo bài viết của tác giả tại [4].

Một điều đáng nói là điểm Anti-Steiner còn có mặt trong một số bài toán tiếp xúc. Ở đây giới thiệu một phát hiện đẹp của kĩ sư Đào Thanh Oai.

**Định lý 10.** [5] Cho $$\triangle ABC$$ và điểm $$P$$ bất kì.
Đường thẳng qua $$P$$ và vuông góc $$BC$$ cắt $$AB, AC$$ tại $$A_c, A_b$$.
Đường thẳng qua $$P$$ và vuông góc $$CA$$ cắt $$BC, BA$$ tại $$B_a, B_c$$.
Đường thẳng qua $$P$$ và vuông góc $$AB$$ cắt $$CA, CB$$ tại $$C_b, C_a$$.
$$(P C_b A_b)$$ cắt $$(P A_c B_c)$$ tại $$D$$ khác $$P$$.
$$(P A_c B_c)$$ cắt $$(P B_a C_a)$$ tại $$E$$ khác $$P$$.
$$(P C_b A_b)$$ cắt $$(P B_a C_a)$$ tại $$F$$ khác $$P$$.
Khi đó $$(DEF)$$ tiếp xúc $$(ABC)$$ tại điểm Collings của $$P$$.

*Chứng minh.* Trước khi có thể chỉ ra hai đường tròn tiếp xúc, ta phải chỉ ra được $$(DEF)$$ đi qua điểm Collings $$S$$. Ở đây, để tạo ra các liên kết hình học có liên quan tới điểm $$S$$, ta lấy $$P_a, P_b, P_c$$ là các điểm đối xứng với $$P$$ lần lượt qua $$BC, CA, AB$$. Các bộ điểm sau đồng viên:

$$(S, A, P_b, P_c, C_b, B_c, D), \qquad (S, B, P_c, P_a, C_a, A_c, E), \qquad (S, C, P_a, P_b, A_b, B_a, F).$$

Có thể giải thích điều này một cách đơn giản. Đầu tiên là theo Định lý 8, cùng với việc $$P$$ là trực tâm của $$\triangle A B_c C_b$$ mà $$P_b, P_c$$ đối xứng với $$P$$ qua $$A C_b, A B_c$$ nên $$P_b, P_c$$ thuộc $$(A B_c C_b)$$.

$$
\begin{aligned}
(D B_c, D C_b) &\equiv (D B_c, DP) + (DP, D C_b) \pmod{\pi} \\
&\equiv (A_c B_c, A_c P) + (A_b P, A_b C_b) \pmod{\pi} \\
&\equiv (AB, AC) \pmod{\pi} \\
&\equiv (A B_c, A C_b) \pmod{\pi}.
\end{aligned}
$$

Do vậy $$D$$ thuộc $$(A B_c C_b)$$.

Sử dụng các bộ điểm đồng viên trên, cùng với Định lý 8 là đủ để sử dụng góc định hướng. Ta sẽ chỉ ra $$(DE, DF) \equiv (SE, SF) \pmod{\pi}$$.

$$
\begin{aligned}
(DE, DF) &\equiv (DE, DP) + (DP, DF) \pmod{\pi} \\
&\equiv (A_c E, A_c P) + (A_b P, A_b F) \pmod{\pi} \\
&\equiv (A_c E, A_b F) \pmod{\pi} \\
&\equiv (A_c E, A_c B) + (A_c B, A_b C) + (A_b C, A_b F) \pmod{\pi} \\
&\equiv (SE, SB) + (AB, AC) + (SC, SF) \pmod{\pi} \\
&\equiv (SE, SB) + (SB, SC) + (SC, SF) \pmod{\pi} \\
&\equiv (SE, SF) \pmod{\pi}.
\end{aligned}
$$

Như vậy $$S, D, E, F$$ đồng viên. $$St$$ là tiếp tuyến tại $$S$$ của $$(DEF)$$, chỉ cần chứng minh $$St$$ cũng là tiếp tuyến của $$(ABC)$$ là đủ.

$$
\begin{aligned}
(St, SA) &\equiv (St, SD) + (SD, SA) \pmod{\pi} \\
&\equiv (ES, DE) + (C_b D, C_b A) \pmod{\pi} \\
&\equiv (ES, E A_c) + (E A_c, ED) + (C_b D, C_b A_b) \pmod{\pi} \\
&\equiv (BS, B A_c) + (P A_c, PD) + (PD, P A_b) \pmod{\pi} \\
&\equiv (BS, BA) \pmod{\pi}.
\end{aligned}
$$

Do đó ta kết luận $$St$$ là tiếp tuyến của $$(ABC)$$, vì thế $$(ABC)$$ và $$(DEF)$$ tiếp xúc nhau tại $$S$$. $$\blacksquare$$

Kết thúc bài viết, tác giả đưa ra một số bài toán đề nghị:

**Bài 1.** Cho $$\triangle ABC$$ và một điểm $$P$$ không nằm trên $$(ABC)$$. $$PA, PB, PC$$ cắt $$(ABC)$$ tại $$D, E, F$$ khác $$A, B, C$$. Chứng minh rằng tam giác tạo bởi trung trực $$PD, PE, PF$$ thấu xạ với $$\triangle ABC$$ tại một điểm $$T$$ trên $$(ABC)$$ và $$PT$$ đi qua điểm Anti-Steiner của $$P$$ với $$\triangle ABC$$.

**Bài 2.** Cũng với kí hiệu như Bài 1, chứng minh rằng trục thấu xạ của $$\triangle ABC$$ và tam giác tạo bởi trung trực của $$PD, PE, PF$$ là trung trực của $$SP$$.

## Tài liệu tham khảo

[1] Ngô Quang Dương, Đường thẳng Simson, *Epsilon* 7, tháng 2 năm 2016.
[2] F. Morley, Orthocentric properties of the plane $$n$$-Line, *Trans. Amer. Math. Soc.*, 4 (1903), 1–12.
[3] J. W. Clawson, The complete quadrilateral, *American Mathematical Monthly*, volume 26 (1919), pages 232–262.
[4] Quang Duong’s blog, *Nine-point circle, pedal circle and cevian circle* (`https://blogcuaquangduong.blogspot.com/2015/08/nine-point-circle-pedal-circle-cevian.html`).
[5] Dao Thanh Oai, *Advanced Plane Geometry*.
