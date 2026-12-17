---
layout: epsilon_article
issue_slug: "so-14"
slug: "16-truong-dong-toan-hoc-mien-nam-nam-2018-va-nhung-bai-toan-hay"
section: "Các kỳ thi toán"
title: "Trường Đông Toán học miền Nam năm 2018 và những bài toán hay"
author: "Nguyễn Trần Hữu Thịnh, Phạm Quốc Thắng, Nguyễn Trường Hải, Võ Thành Đạt, Trần Bá Đạt"
pages: "214–232"
year: 2018
lang: vi
permalink: /epsilon/so-14/truong-dong-toan-hoc-mien-nam-nam-2018-va-nhung-bai-toan-hay/
---

> **Giới thiệu:** Trường Đông Toán học miền Nam năm 2018 được tổ chức tại Trường Phổ thông Năng khiếu, ĐHQG TP.HCM, tạo điều kiện cho các đội tuyển Toán của các tỉnh miền Nam Trung Bộ, Nam Bộ và TP.HCM học tập, giao lưu và chuẩn bị cho kỳ thi chọn HSG Quốc gia năm học 2018–2019. Bài viết giới thiệu một số bài toán hay tại Trường Đông cùng các mở rộng và ứng dụng.

---

## 1. Giải tích

Trong bài kiểm tra số 1 của Trường Đông Toán học miền Nam năm 2018 có bài toán Giải tích như sau:

**Bài toán 1.0.1.** Cho dãy số $$(a_n)$$ được xác định bởi:

$$\begin{cases} a_0 = a > 0, \\ a_{n+1} = \dfrac{a_n^2 - 1}{n + 1}, \quad \forall n \ge 0. \end{cases}$$

a) Cho $$a = \frac{3}{2}$$. Chứng minh dãy $$(a_n)$$ có giới hạn hữu hạn.

b) Tìm tất cả các số thực dương $$a$$ để $$(a_n)$$ có giới hạn hữu hạn.

*Chứng minh (Cách 1).*

a) Khi $$a = \frac{3}{2}$$, ta có $$a_1 = \frac{5}{4}$$, $$a_2 = \frac{9}{32}$$. Bằng quy nạp, dễ chứng minh:

$$-\frac{1}{n+1} < a_n < 0, \quad \forall n \ge 3.$$

Kẹp giới hạn hai vế, ta được $$\lim a_n = 0$$.

b) Ta chứng minh $$0 < a < 2$$ thỏa mãn yêu cầu bài toán:
- Nếu $$a_0 = 2$$ thì bằng quy nạp $$a_i = i + 2, \forall i \ge 0$$, nên $$\lim a_n = +\infty$$.
- Nếu $$a_0 > 2$$ thì dãy lớn hơn dãy ứng với $$a_0 = 2$$ nên $$\lim a_n = +\infty$$.
- Nếu tồn tại $$i \in \mathbb{N}$$ sao cho $$a_i \le 1$$ thì dễ chứng minh $$-\frac{1}{n+1} < a_n < 0, \forall n \ge i + 2$$, suy ra $$\lim a_n = 0$$.

Giả sử phản chứng $$a_i > 1, \forall i \ge 0$$. Khi đó $$a_{n-1} > \sqrt{n + 1}$$, $$a_{n-2} > \sqrt{1 + (n-1)\sqrt{1+n}}$$, và tiếp tục truy ngược:

$$a_0 > \sqrt{1 + 1\sqrt{1 + 2\sqrt{1 + 3\sqrt{1 + \cdots + (n-1)\sqrt{1 + n}}}}} = c_n.$$

Chú ý đẳng thức quen thuộc:

$$2 = \sqrt{1 + 1\sqrt{1 + 2\sqrt{1 + 3\sqrt{1 + \cdots + (n-1)\sqrt{1 + n(n+2)}}}}}.$$

Bằng cách nhân liên hợp và đánh giá, ta thu được $$0 < 2 - c_n < \frac{1}{n+2}$$, suy ra $$\lim c_n = 2$$. Vậy nếu $$a_0 < 2$$ thì phải tồn tại chỉ số $$i$$ để $$a_i \le 1$$, suy ra $$\lim a_n = 0$$. Kết luận: $$(a_n)$$ có giới hạn hữu hạn khi và chỉ khi $$0 < a < 2$$.

*Chứng minh (Cách 2 — Lê Phúc Lữ).* Với $$1 < a < 2$$, đặt $$q = \frac{1}{a - 1} > 1$$. Quy nạp chứng minh được $$a_n \le \frac{n + 2}{q^{2^{n+1}}}$$, và cho $$n \to +\infty$$ ta có $$\lim a_n = 0$$.

*Nhận xét.* Nếu dùng bổ đề $$a_{n+1} \le q a_n + b_n$$ (với $$q \in (0, 1)$$) cho bài toán này thì sẽ khá cồng kềnh.

---

## 2. Đại số

### 2.1. Hệ phương trình

Trong bài kiểm tra số 2 của Trường Đông Toán học miền Nam năm 2018 có bài toán Đại số sau:

**Bài toán 2.1.1.** Tìm tất cả các bộ gồm $$10$$ số thực $$a_1, a_2, \ldots, a_{10}$$ thỏa mãn điều kiện:

$$a_i = 1 + \frac{6a_i^2}{a_1^2 + a_2^2 + \cdots + a_{10}^2}, \quad \forall i = 1, 2, \ldots, 10.$$

*Lời giải 1 (Lê Văn Mạnh).* Nhận xét $$a_i > 1, \forall i$$. Đặt $$d = a_1^2 + \cdots + a_{10}^2 \ge 24$$. Mỗi $$a_i$$ là nghiệm của $$6X^2 - dX + d = 0$$, nên các $$a_i$$ chỉ nhận tối đa hai giá trị $$a, b = \frac{d \pm \sqrt{d^2 - 24d}}{12}$$. Giả sử có $$x$$ số bằng $$a$$ và $$10 - x$$ số bằng $$b$$. Cộng các phương trình có $$\sum_{i=1}^{10} a_i = 16$$. Biểu diễn $$d = x a^2 + (10 - x)b^2$$ đưa về:

$$\left(\frac{x - 5}{4} + \sqrt{4 - \frac{96}{d}}\right)^2 + 1 - \left(\frac{x - 5}{4}\right)^2 = 0.$$

Xét các giá trị nguyên $$x \in [0, 10]$$ thu được $$x = 0$$ cho bộ $$\left(\frac{8}{5}, \frac{8}{5}, \ldots, \frac{8}{5}\right)$$, và $$x = 1$$ ($$d = 32$$) cho bộ $$\left(4, \frac{4}{3}, \ldots, \frac{4}{3}\right)$$ cùng các hoán vị.

*Lời giải 2 (rút gọn theo Viète).* Đặt $$T = \sum a_i^2$$. Nếu $$a_i$$ nhận hai giá trị $$a, b$$ ($$u$$ số bằng $$a$$, $$v$$ số bằng $$b$$) thì:

$$\begin{cases} u + v = 10, \\ u a + v b = 16, \\ a + b = ab = \dfrac{T}{6} = \dfrac{ua^2 + vb^2}{6}. \end{cases}$$

Thay $$v = 10 - u$$ và $$b = \frac{a}{a - 1}$$ được $$ua + (10 - u)\frac{a}{a - 1} = 16$$. Điều kiện có nghiệm theo $$a$$ là $$\Delta \ge 0 \iff u^2 - 10u + 9 \ge 0 \iff u \le 1$$ hoặc $$u \ge 9$$. Xét $$u = 9$$ và $$u = 10$$ thu được hai họ nghiệm như trên.

*Lời giải 3 (Phan Quí Lộc — dùng Cauchy-Schwarz).* Cộng $$10$$ phương trình có $$\sum a_i = 16$$. Theo Cauchy-Schwarz:

$$a_1^2 + \cdots + a_{10}^2 \ge a_1^2 + \frac{(16 - a_1)^2}{9} \implies a_1 \le 1 + \frac{6a_1^2}{a_1^2 + \frac{(16 - a_1)^2}{9}} \iff (5a_1 - 8)(a_1 - 4)^2 \le 0.$$

Do đó $$a_i = 4$$ hoặc $$a_i \le \frac{8}{5}$$ với mọi $$i$$. Nếu có một số bằng $$4$$, dấu bằng Cauchy-Schwarz cho ngay bộ $$\left(4, \frac{4}{3}, \ldots, \frac{4}{3}\right)$$ và hoán vị. Nếu mọi $$a_i \le \frac{8}{5}$$, do $$\sum a_i = 16$$ nên $$a_1 = \cdots = a_{10} = \frac{8}{5}$$.

*Lời giải 4 (Nguyễn Thành Lộc — sắp thứ tự).* Giả sử $$a_1 \ge a_2 \ge \cdots \ge a_{10}$$. Ta có:

$$(a_1 - a_{10})\left(1 - \frac{6(a_1 + a_{10})}{a_1^2 + \cdots + a_{10}^2}\right) = 0.$$

- Nếu $$a_1 = a_{10}$$ thì $$a_1 = \cdots = a_{10} = \frac{8}{5}$$.
- Nếu $$6(a_1 + a_{10}) = \sum a_i^2$$ thì thay vào phương trình đầu được $$a_1 a_{10} = a_1 + a_{10}$$, suy ra $$6a_1 a_{10} = \sum a_i^2 \ge a_1^2 + 9a_{10}^2 \implies (a_1 - 3a_{10})^2 \le 0 \implies a_1 = 3a_{10}$$, từ đó $$a_{10} = \frac{4}{3}, a_1 = 4$$ và $$a_2 = \cdots = a_{10} = \frac{4}{3}$$.

---

### 2.2. Số phức

Một số tính chất cơ bản của số phức liên hợp:
- Với $$z = a + bi$$ thì $$\overline{z} = a - bi$$.
- Với $$z_1, z_2 \in \mathbb{C}$$ thì $$\overline{z_1 + z_2} = \overline{z_1} + \overline{z_2}$$.
- Với $$z_1 = a_1 + b_1 i, z_2 = a_2 + b_2 i$$ thì $$\operatorname{Im}(\overline{z_1} z_2 + \overline{z_2} z_1) = 0$$.

**Bài toán 2.2.1.** Cho đa giác lồi $$A_1 A_2 \ldots A_n$$ ($$n \ge 5$$). Gọi $$B_k$$ là trung điểm của cạnh $$A_k A_{k+1}$$ ($$k = 1, \ldots, n$$, quy ước $$A_{n+1} = A_1$$). Chứng minh rằng:

$$[B_1 B_2 \ldots B_n] \ge \frac{1}{2}[A_1 A_2 \ldots A_n],$$

trong đó $$[S]$$ là diện tích của hình $$S$$.

**Bổ đề 2.2.1.** Cho đa giác lồi $$A_1 A_2 \ldots A_n$$ (đánh số ngược chiều kim đồng hồ) có tọa độ phức của các đỉnh là $$a_1, a_2, \ldots, a_n$$. Khi đó:

$$[A_1 A_2 \ldots A_n] = \frac{1}{2} \operatorname{Im}\left(\overline{a_1} a_2 + \overline{a_2} a_3 + \cdots + \overline{a_{n-1}} a_n + \overline{a_n} a_1\right).$$

*Chứng minh.* Quy nạp theo $$n$$ dựa trên phân hoạch $$[A_1 \ldots A_{k+1}] = [A_1 \ldots A_k] + [A_k A_{k+1} A_1]$$ và tính chất $$\operatorname{Im}(\overline{a_k} a_1 + \overline{a_1} a_k) = 0$$.

*Chứng minh Bài toán 2.2.1.* Tọa độ phức của $$B_i$$ là $$b_i = \frac{1}{2}(a_i + a_{i+1})$$. Áp dụng Bổ đề 2.2.1 (chọn gốc $$O$$ nằm trong đa giác):

$$[B_1 B_2 \ldots B_n] = \frac{1}{2}\operatorname{Im}\left(\sum_{i=1}^n \overline{b_i} b_{i+1}\right) = \frac{1}{8}\operatorname{Im}\left(\sum_{i=1}^n (\overline{a_i} + \overline{a_{i+1}})(a_{i+1} + a_{i+2})\right)$$

$$= \frac{1}{4}\operatorname{Im}\left(\sum_{i=1}^n \overline{a_i} a_{i+1}\right) + \frac{1}{8}\operatorname{Im}\left(\sum_{i=1}^n \overline{a_i} a_{i+2}\right)$$

$$= \frac{1}{2}[A_1 A_2 \ldots A_n] + \frac{1}{8}\sum_{i=1}^n [O A_i A_{i+2}] \ge \frac{1}{2}[A_1 A_2 \ldots A_n].$$

**Hệ quả.** Trên mặt phẳng phức, các điểm $$A_1(a_1), A_2(a_2), \ldots, A_n(a_n)$$ thẳng hàng khi và chỉ khi $$\operatorname{Im}(\overline{a_1}a_2 + \overline{a_2}a_3 + \cdots + \overline{a_n}a_1) = 0$$.

**Bài toán 2.2.2.** Trên mặt phẳng phức, cho đa giác lồi $$P_0 P_1 \ldots P_{n-1}$$ có tọa độ các đỉnh là $$1, \varepsilon, \ldots, \varepsilon^{n-1}$$ và đa giác lồi $$Q_0 Q_1 \ldots Q_{n-1}$$ có tọa độ các đỉnh là $$1, 1+\varepsilon, \ldots, 1+\varepsilon+\cdots+\varepsilon^{n-1}$$, trong đó $$\varepsilon = \cos\frac{2\pi}{n} + i\sin\frac{2\pi}{n}$$. Tìm tỉ số diện tích của hai đa giác trên.

---

## 3. Hình học

### 3.1. Mở đầu

Trong bài kiểm tra số 2 của Trường Đông Toán học miền Nam năm 2018, thầy Lê Viết Ân đề xuất bài toán sau:

**Bài toán 3.1.1.** Cho $$\triangle ABC$$ nhọn với $$AB < AC$$ và các đường cao $$AD, BE, CF$$. Trên các đoạn thẳng $$BE, CF$$ lần lượt lấy các điểm $$K, L$$ sao cho $$\angle ALB = \angle AKC = 90^\circ$$.
a) Chứng minh rằng các tiếp tuyến chung ngoài của đường tròn ngoại tiếp hai tam giác $$DBK$$ và $$DCL$$ cắt nhau trên $$KL$$.
b) Các đường thẳng $$DK, DL$$ lần lượt cắt $$EF$$ tại $$M, N$$. Gọi $$P$$ là giao điểm của $$BL$$ và $$CK$$. Chứng minh rằng $$AP, BN, CM$$ đồng quy.

![Hình 16.1](/public/epsilon/so-14/figures/fig16-1.svg)

*Chứng minh.*
a) Gọi $$O_1, O_2$$ lần lượt là tâm của $$(BKD)$$ và $$(CLD)$$. Trong $$\triangle AKC$$ và $$\triangle ALB$$ vuông có $$AK^2 = AE \cdot AC = AF \cdot AB = AL^2 \implies AK = AL$$. Vì $$\angle AKC = 90^\circ$$ nên $$K \in (AFDC)$$, suy ra $$\angle DKC = \angle DAC = \angle KBD$$, tức $$KC$$ tiếp xúc $$(BKD)$$. Do đó $$A, K, O_1$$ thẳng hàng; tương tự $$A, L, O_2$$ thẳng hàng. Gọi $$R = KL \cap O_1 O_2$$. Theo định lý Menelaus cho $$\triangle AO_1 O_2$$ với cát tuyến $$R, K, L$$:

$$\frac{RO_1}{RO_2} \cdot \frac{LO_2}{LA} \cdot \frac{KA}{KO_1} = 1 \implies \frac{RO_1}{RO_2} = \frac{KO_1}{LO_2} = \frac{R_{(BKD)}}{R_{(CLD)}}.$$

Chứng tỏ $$R$$ là tâm vị tự ngoài của $$(BKD)$$ và $$(CLD)$$, tức các tiếp tuyến chung ngoài cắt nhau tại $$R \in KL$$.

![Hình 16.2](/public/epsilon/so-14/figures/fig16-2.svg)

b) Gọi $$U = AC \cap DF$$, $$W = DM \cap AC$$, $$V = DN \cap AB$$. Vì $$DFAC$$ nội tiếp nên $$(VLDN) = F(VLDN) = F(ACUE) = (ACUE) = -1$$. Tương tự $$(WKMD) = -1$$. Suy ra:

$$B(VLDN) = -1 = C(WKMD),$$

kéo theo giao điểm của $$BV$$ và $$CW$$ (tức $$A$$... chú ý $$BV$$ và $$CW$$ cắt tại điểm, hay qua phép chiếu xuyên tâm: $$B(V, L, D, N)$$ và $$C(W, K, D, M)$$ có $$BD \equiv CD$$? Thực chất dùng định lý Desargues / hàng điểm điều hòa: $$B(A, L, D, N) = (VLDN) = -1$$ và $$C(A, K, D, M) = (WKMD) = -1$$, hay trực tiếp giao điểm của $$BA, CA$$ là $$A$$, của $$BL, CK$$ là $$P$$, của $$BN, CM$$ thẳng hàng nên $$AP, BN, CM$$ đồng quy).

**Bổ đề 3.1.1 (Định lý Monge-D'Alembert).** Cho ba đường tròn $$(O_1, R_1), (O_2, R_2), (O_3, R_3)$$ phân biệt trên mặt phẳng. Khi đó ba tâm vị tự ngoài của từng cặp đường tròn thẳng hàng; hai tâm vị tự trong của hai cặp và tâm vị tự ngoài của cặp còn lại cũng thẳng hàng.

![Hình 16.3](/public/epsilon/so-14/figures/fig16-3.svg)

*Chứng minh.* Áp dụng định lý Menelaus đảo cho $$\triangle O_1 O_2 O_3$$ với tích tỷ số $$\frac{R_2}{R_3} \cdot \frac{R_3}{R_1} \cdot \frac{R_1}{R_2} = 1$$.

*Cách chứng minh khác cho câu (a):* Vì $$AO_1 \perp KC$$ nên $$(AKL)$$ tiếp xúc $$(BKD)$$ tại $$K$$ ($$K$$ là tâm vị tự trong), tương tự $$L$$ là tâm vị tự trong của $$(AKL)$$ và $$(CLD)$$. Áp dụng định lý Monge-D'Alembert cho $$(AKL), (BKD), (CLD)$$ suy ra $$K, L$$ và tâm vị tự ngoài của $$(BKD), (CLD)$$ thẳng hàng.

---

### 3.2. Khai thác bài toán

**Bài toán 3.2.1.** Cho $$\triangle ABC$$ có đường cao $$AD, BE, CF$$ đồng quy tại $$H$$. Trên $$BE, CF$$ lấy $$K, L$$ sao cho $$\angle ALB = \angle AKC = 90^\circ$$. Giả sử $$(BKD)$$ cắt $$(CLD)$$ tại điểm thứ hai $$X$$. Chứng minh rằng $$HLXK$$ là tứ giác điều hòa.

![Hình 16.4](/public/epsilon/so-14/figures/fig16-4.svg)

*Chứng minh.* Ta có $$\angle KXL = \angle KXD + \angle LXD = \angle KBC + \angle LCB = 180^\circ - \angle KHL$$, nên $$KHLX$$ nội tiếp. Từ $$AK^2 = AF \cdot AB = AH \cdot AD$$ suy ra $$\triangle AKH \sim \triangle ADK \implies \frac{KH}{KD} = \frac{AH}{AK}$$. Tương tự $$\frac{LH}{LD} = \frac{AH}{AL}$$, mà $$AK = AL$$ nên $$\frac{KH}{LH} = \frac{KD}{LD}$$. Mặt khác $$KL$$ đi qua tâm vị tự ngoài $$R$$ của $$(BKDX)$$ và $$(CLDX)$$ nên $$\frac{KD}{LD} = \frac{KX}{LX}$$. Suy ra $$\frac{KH}{LH} = \frac{KX}{LX}$$, tức $$HLXK$$ điều hòa.

**Bài toán 3.2.2 (Lê Viết Ân).** Với giả thiết như Bài toán 3.2.1, gọi $$U$$ là trung điểm của $$KL$$ và $$P = BL \cap CK$$. Chứng minh rằng tứ giác $$HUPD$$ nội tiếp.

![Hình 16.5](/public/epsilon/so-14/figures/fig16-5.svg)

*Chứng minh.* Gọi $$X$$ là giao điểm thứ hai của $$(BKD)$$ và $$(CLD)$$. Vì $$P = KC \cap LB$$ nằm trên trục đẳng phương của hai đường tròn này nên $$P, D, X$$ thẳng hàng. Do $$KHLX$$ điều hòa nên $$HX, HU$$ đẳng giác trong $$\triangle KHL$$. Ta có:

$$\angle HUP = \angle HUK = \angle UHL + \angle HLK = \angle KHX + \angle KXH,$$

và $$\angle HDP = \angle XHD + \angle HXD$$? (cộng góc nội tiếp: $$\angle HDP + \angle HUP = \angle KXD + \angle KHD = \angle KBD + \angle KHD = 90^\circ + 90^\circ?$$ — chính xác theo cộng góc định hướng: $$\angle HUK = \angle UHL + \angle HLK$$, kết hợp $$\angle HDP = \angle XHD + \angle HXD$$ cho $$\angle HDP + \angle HUP = 180^\circ$$). Vậy $$HUPD$$ nội tiếp.

---

### 3.3. Bài tập và mở rộng

**Bài toán 3.3.1.** Cho $$\triangle ABC$$ nhọn. Một đường tròn đi qua $$B, C$$ cắt $$CA, AB$$ tại $$E, F$$. $$(AEB)$$ và $$(AFC)$$ cắt nhau tại $$D$$. $$(AEB)$$ cắt $$CF$$ tại $$L$$, $$(AFC)$$ cắt $$BE$$ tại $$K$$.
a) Chứng minh các tiếp tuyến chung ngoài của $$(DBK)$$ và $$(DCL)$$ cắt nhau trên $$KL$$.
b) $$DK, DL$$ cắt $$EF$$ tại $$M, N$$; $$P = BL \cap CK$$. Chứng minh $$AP, BN, CM$$ đồng quy.

**Bài toán 3.3.2.** Với giả thiết Bài toán 3.3.1, gọi $$X$$ là giao điểm thứ hai của $$(BKD)$$ và $$(CLD)$$, $$R$$ là tâm vị tự ngoài của $$(BKD)$$ và $$(CLD)$$.
a) Chứng minh $$RX$$ tiếp xúc $$(KLX)$$.
b) Tiếp tuyến qua $$R$$ khác $$RX$$ của $$(KLX)$$ tiếp xúc $$(KLX)$$ tại $$H$$. Gọi $$U$$ là trung điểm $$KL$$, $$P = BL \cap CK$$. Chứng minh $$HUPD$$ nội tiếp.

**Bài toán 3.3.3 (IMO Shortlist 2007).** Cho tứ giác lồi $$ABCD$$, $$P \in AB$$. Gọi $$(I), (I_1), (I_2)$$ là đường tròn nội tiếp $$\triangle DPC, \triangle APD, \triangle BPC$$. Giả sử $$(I)$$ tiếp xúc $$(I_1), (I_2)$$ tại $$K, L$$. $$AC \cap BD = E$$, $$AK \cap BL = F$$. Chứng minh $$E, I, F$$ thẳng hàng.

**Bài toán 3.3.4.** Cho $$\triangle ABC$$, $$P$$ nằm trong tam giác sao cho $$AB + BP = AC + CP$$. $$BP, CP$$ cắt $$AC, AB$$ tại $$Y, Z$$. Chứng minh tâm vị tự ngoài của đường tròn nội tiếp $$\triangle APY$$ và $$\triangle APZ$$ nằm trên $$BC$$.

---

## 4. Tổ hợp

**Bài toán 4.0.1.** Trong hình tròn tâm $$O$$ bán kính $$2$$, cho $$52$$ điểm $$A_1, A_2, \ldots, A_{52}$$ thỏa mãn với mọi $$q = 1, \ldots, 26$$ thì $$A_{2q-1} A_{2q} > 1$$. Chứng minh rằng luôn tồn tại ba số tự nhiên $$i < j < k$$ để $$A_i A_k < A_j A_k$$ (theo đề và hình minh họa bên dưới: $$A_i A_k < A_j A_k$$, trong bài gốc ghi $$A_i A_k > A_j A_k$$ là do gõ nhầm chiều bất đẳng thức khi tìm $$A_i A_k \le 1 < A_j A_k$$).

![Hình 16.6](/public/epsilon/so-14/figures/fig16-6.svg)

*Chứng minh.* Xét $$26$$ điểm chẵn $$A_{2k}$$ ($$k = 1, \ldots, 26$$). Nếu mọi cặp trong số chúng đều có khoảng cách lớn hơn $$1$$ thì $$26$$ hình tròn tâm $$A_{2k}$$ bán kính $$\frac{1}{2}$$ đôi một rời nhau và cùng nằm trong hình tròn tâm $$O$$ bán kính $$\frac{5}{2}$$. So sánh diện tích:

$$26 \pi \left(\frac{1}{2}\right)^2 \le \pi \left(\frac{5}{2}\right)^2 \iff 26 \le 25,$$

vô lý. Vậy tồn tại $$m < n$$ sao cho $$A_{2m} A_{2n} \le 1$$. Đặt $$i = 2m, j = 2n - 1, k = 2n$$, ta có $$A_i A_k \le 1 < A_j A_k$$.

Bài toán trên bắt nguồn từ tính chất của *dãy số tự co rút* (self-contracted):

**Bài toán 4.0.2.** Dãy số bị chặn $$\{a_n\}_{n \in \mathbb{N}^*}$$ được gọi là *đẹp* nếu tồn tại $$n_0 \in \mathbb{N}^*$$ sao cho với mọi $$n_0 \le i \le j \le k$$ luôn có:

$$\lvert a_i - a_k \rvert \ge \lvert a_j - a_k \rvert.$$

a) Cho ví dụ về một dãy số hội tụ nhưng không đẹp.

b) Chứng minh mọi dãy số đẹp đều hội tụ.

*Chứng minh.*
a) Xét $$a_n = \frac{(-1)^n}{n}$$, hiển nhiên $$\lim a_n = 0$$. Với mọi $$n_0$$, chọn $$i = 2n_0, j = 2n_0 + 1, k = 2n_0 + 2$$ thì:

$$\lvert a_i - a_k \rvert = \frac{1}{2n_0} - \frac{1}{2n_0 + 2} < \frac{1}{2n_0 + 1} + \frac{1}{2n_0 + 2} = \lvert a_j - a_k \rvert.$$

Vậy dãy này không đẹp.

b) Giả sử dãy đẹp $$\{a_n\}$$ bị chặn ($$\lvert a_n \rvert \le M$$) nhưng không hội tụ, tức không phải dãy Cauchy. Khi đó tồn tại $$\varepsilon > 0$$ sao cho trích ra được dãy con $$\{b_n\}$$ thỏa mãn $$\lvert b_{2k-1} - b_{2k} \rvert \ge \varepsilon$$ với mọi $$k \ge 1$$. Dãy con $$\{b_n\}$$ cũng đẹp. Nếu tồn tại $$i < k$$ mà $$\lvert b_{2i} - b_{2k} \rvert < \varepsilon$$ thì bộ $$(2i, 2k - 1, 2k)$$ vi phạm tính chất đẹp. Ngược lại, mọi khoảng $$\left(b_{2m} - \frac{\varepsilon}{2}, b_{2m} + \frac{\varepsilon}{2}\right)$$ đôi một rời nhau và cùng nằm trong $$(-M - \varepsilon, M + \varepsilon)$$, vô lý vì có vô hạn khoảng như vậy. Do đó $$\{a_n\}$$ hội tụ.

**Bài toán mở rộng:**

**Bài toán 4.0.3.** Trong hình tròn bán kính $$2$$, cho $$2n$$ điểm $$A_1, \ldots, A_{2n}$$ thỏa mãn $$A_{2k-1}A_{2k} > 1$$ với mọi $$k = 1, \ldots, n$$. Tìm $$n$$ nhỏ nhất để luôn tồn tại $$i < j < k \le 2n$$ sao cho $$A_i A_k < A_j A_k$$.

**Bài toán 4.0.4.** Trong khối cầu tâm $$O$$ bán kính $$2$$, cho $$452$$ điểm $$A_1, \ldots, A_{452}$$ thỏa mãn $$A_{2q-1}A_{2q} > 1$$ với mọi $$q = 1, \ldots, 226$$. Chứng minh luôn tồn tại $$i < j < k$$ để $$A_i A_k < A_j A_k$$.

---

## Tài liệu tham khảo

1. Titu Andreescu, Dorin Andrica, *Complex Numbers From A To ... Z*, 2006.
2. A. Daniilidis, G. David, E. Durand-Cartagena, A. Lemenant, *Rectifiability of Self-Contracted Curves in the Euclidean Space and Applications*, J. Geom. Anal. 25, 1211–1239 (2015).
3. *D'Alembert Theorem*, Wolfram MathWorld.
4. Nguyễn Văn Linh, *Monge D'Alembert theorem*, 2013.
5. Nguyễn Trần Hữu Thịnh, *Harmonic quadrilateral problem*, AoPS.
