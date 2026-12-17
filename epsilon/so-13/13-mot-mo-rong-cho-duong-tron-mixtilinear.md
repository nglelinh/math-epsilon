---
layout: epsilon_article
issue_slug: "so-13"
slug: "13-mot-mo-rong-cho-duong-tron-mixtilinear"
section: "Hình học"
title: "Một mở rộng cho đường tròn Mixtilinear"
author: "Nguyễn Đình Hoàng, Nguyễn Đức Bảo"
pages: "154–157"
year: 2017
lang: vi
permalink: /epsilon/so-13/mot-mo-rong-cho-duong-tron-mixtilinear/
---

**Tác giả:** Nguyễn Đình Hoàng, Nguyễn Đức Bảo (THPT chuyên Phan Bội Châu, Nghệ An)

**Tóm tắt:** Bài viết ngắn này đưa ra một mở rộng cho đường tròn mixtilinear với cách chứng minh thuần túy hình học.

---

**Bài toán.** Cho tam giác $$ABC$$, đường tròn $$\Omega$$ qua $$B, C$$ khác $$(ABC)$$. Giả sử tồn tại đường tròn $$\omega$$ tiếp xúc $$CA, AB$$ và tiếp xúc trong với $$\Omega$$ tại $$X$$. Tiếp tuyến tại $$X$$ của $$\Omega$$ cắt $$BC$$ tại $$S$$, $$AX$$ cắt $$(ABC)$$ tại $$T$$ khác $$A$$. Chứng minh rằng $$ST$$ đi qua điểm tiếp xúc của đường tròn Mixtilinear ứng với đỉnh $$A$$ của tam giác $$ABC$$.

![Hình minh họa mở rộng đường tròn Mixtilinear](/public/epsilon/so-13/figures/fig13-1.svg)

Ta phát biểu và chứng minh một số bổ đề.

**Bổ đề 1 (Định lí Protassov).** Cho tam giác $$ABC$$ và một đường tròn $$(K)$$ đi qua $$B, C$$. Đường tròn $$(L)$$ tiếp xúc cạnh $$CA, AB$$ và tiếp xúc ngoài (hoặc trong) $$(K)$$ tại $$P$$. Khi đó phân giác $$\angle BPC$$ đi qua tâm nội tiếp tam giác $$ABC$$.

Bổ đề là một kết quả quen thuộc và đã có trong nhiều tài liệu, bạn đọc có thể tham khảo chứng minh trong [4].

**Bổ đề 2.** Với kí hiệu như bài toán mở rộng, gọi $$M, N$$ là điểm tiếp xúc của $$\omega$$ với $$CA, AB$$. $$P$$ là điểm chính giữa cung lớn $$BC$$ của $$\Omega$$. Khi đó $$MN, BC, XP$$ đồng quy.

**Chứng minh bổ đề.** Gọi $$A_1$$ là giao điểm của $$MN$$ với $$BC$$. Áp dụng định lý Menelaus cho tam giác $$ABC$$ với cát tuyến $$A_1, M, N$$ ta thu được:

$$\frac{A_1 B}{A_1 C} \cdot \frac{NA}{NB} \cdot \frac{MC}{MA} = 1 \implies \frac{A_1 B}{A_1 C} \cdot \frac{MC}{NB} = 1 \implies \frac{A_1 B}{A_1 C} = \frac{NB}{MC}.$$

Gọi $$E, F$$ lần lượt là giao điểm của $$CA, AB$$ với $$\Omega$$. $$K, L$$ lần lượt là điểm chính giữa cung $$CE, BF$$ của $$\Omega$$. Dễ thấy $$X, M, K$$ và $$X, N, L$$ thẳng hàng. Từ đó $$\triangle KMC \sim \triangle KCX$$ suy ra:

$$\frac{KM}{KC} = \frac{MC}{XC} \implies \left(\frac{MC}{XC}\right)^2 = \frac{KM}{KX}.$$

Tương tự thì $$\left(\frac{NB}{XB}\right)^2 = \frac{LN}{LX}$$, nên theo định lí Thales thì:

$$\frac{NB}{XB} = \frac{MC}{XC} \iff \frac{XB}{XC} = \frac{NB}{MC} = \frac{A_1 B}{A_1 C}.$$

Do đó $$XA_1$$ là phân giác ngoài của $$\angle BXC$$, tức là $$A_1, X, P$$ thẳng hàng.

**Bổ đề 3.** Cũng trong cấu hình bài toán mở rộng, gọi $$I_a$$ là tâm đường tròn $$\omega$$, $$I$$ là tâm đường tròn nội tiếp tam giác $$ABC$$. Gọi $$P$$ là giao điểm khác $$A$$ của đường tròn đường kính $$AI_a$$ với đường tròn $$(O)$$. Khi đó bốn điểm $$P, I, I_a, X$$ cùng thuộc một đường tròn và đường tròn đó đi qua điểm tiếp xúc của đường tròn mixtilinear ứng với đỉnh $$A$$ của tam giác $$ABC$$.

**Chứng minh bổ đề.** Gọi $$R$$ là giao điểm của $$XI$$ với $$BC$$, $$Q$$ là giao điểm của $$AI$$ với đường tròn $$(ABC)$$. Do $$\angle PNA = \angle PMA$$, $$\angle PBA = \angle PCA$$ nên $$\triangle PNB \sim \triangle PMC$$, kết hợp với Bổ đề 2 ta suy ra:

$$\frac{PB}{PC} = \frac{NB}{MC} = \frac{XB}{XC}.$$

Mặt khác theo Bổ đề 1 thì $$XI$$ là phân giác $$\angle BXC$$ nên $$PQ, XI$$ cắt nhau trên $$BC$$, tức là $$P, R, Q$$ thẳng hàng. Do đó $$QI^2 = QB^2 = QR \cdot QP$$ nên $$\triangle RIQ \sim \triangle IPQ$$, suy ra $$\angle PIQ = \angle IRQ$$. Mặt khác do $$BC$$ là đường đối song của tam giác $$APQ$$ nên $$\angle QRC = \angle PAI$$, suy ra:

$$\angle IRC = \angle IRQ - \angle QRC = \angle PIQ - \angle PAI = \angle IPA,$$

do đó:

$$\angle IPI_a = 90^\circ - \angle IPA = 90^\circ - \angle IRC = 90^\circ - \angle XRB = \angle RXI_a$$

(do $$XI_a$$ đi qua tâm đường tròn ngoại tiếp tam giác $$BXC$$). Từ đó tứ giác $$PII_a X$$ nội tiếp.

Gọi $$X_a$$ là điểm tiếp xúc của đường tròn mixtilinear ứng với đỉnh $$A$$ của tam giác $$ABC$$. Theo Bổ đề 1 thì $$X_a I$$ đi qua điểm chính giữa cung $$BC$$ chứa $$A$$ của $$(O)$$. Mặt khác $$PI_a$$ đi qua điểm đối xứng của $$A$$ qua $$O$$ và đường thẳng nối hai điểm này song song với $$AI$$ nên tứ giác $$PII_a X_a$$ nội tiếp. Bổ đề được chứng minh.

**Trở lại bài toán.** Gọi $$A_2$$ là giao điểm của $$SX$$ với $$AP$$, khi đó $$A_2$$ thuộc đường tròn ngoại tiếp tam giác $$PI_a X$$. Theo Bổ đề 3, lục giác $$PA_2 XX_a I_a I$$ nội tiếp một đường tròn. Ta có biến đổi góc:

$$\angle SXX_a = 90^\circ + \angle I_a XX_a = 90^\circ + \angle X_a II_a.$$

Theo Bổ đề 1, $$X_a I$$ là phân giác $$\angle BX_a C$$ nên:

$$\angle X_a II_a = 180^\circ - \angle AIX_a = 180^\circ - \angle IX_a C - \angle IAC - \angle ACX_a = 90^\circ - \angle ACX_a = 90^\circ - \angle XTX_a,$$

suy ra $$\angle XTX_a = 180^\circ - \angle SXX_a$$. Do đó $$SX$$ là tiếp tuyến tại $$X$$ của đường tròn ngoại tiếp tam giác $$TX_a X$$. Áp dụng định lý về tâm đẳng phương cho bộ ba đường tròn $$(ABC)$$, $$(XTX_a)$$, $$\Omega$$ ta thu được $$S, T, X_a$$ thẳng hàng.

---

## Tài liệu tham khảo

1. Mixtilinear incircles, *Wolfram MathWorld*: `http://mathworld.wolfram.com/MixtilinearIncircles.html`
2. *SK đi qua điểm cố định*, Diễn đàn Toán học: `http://diendantoanhoc.net/topic/156035`
3. Khoa Lu Nguyen and Juan Carlos Salazar, *On mixtilinear incircles and excircles*, Forum Geometricorum, 6 (2006), 1–16: `http://forumgeom.fau.edu/FG2006volume6/FG200601.pdf`
4. Trần Quang Hùng, *Mỗi tuần một bài toán, Tuần 1 tháng 9 năm 2016*: `http://analgeomatica.blogspot.com/2016/09/moi-tuan-mot-bai-toan-tuan-1-thang-9.html`
