---
layout: epsilon_article
issue_slug: "so-19"
slug: "14-sang-tao-qua-cac-dang-thuc-vector"
section: "Hình học"
title: "Sáng tạo qua các đẳng thức Vector"
author: "Đậu Thanh Kỳ"
pages: "115–140"
year: 2021
lang: vi
permalink: /epsilon/so-19/sang-tao-qua-cac-dang-thuc-vector/
---

*Đậu Thanh Kỳ*  
*(GV THPT Huỳnh Thúc Kháng, Nghệ An)*

> **Tóm tắt.** Trong quá trình dạy học, nếu giáo viên thường xuyên quan tâm đến việc hướng dẫn học sinh cách học, cách khai thác sách giáo khoa và khuyến khích các em đề xuất bài toán mới, dạy học như vậy chắc chắn sẽ góp phần bồi dưỡng năng lực tự học, hứng thú, khả năng tự tìm tòi kiến thức cho học sinh và đặc biệt là phát triển được tư duy học sinh. Nội dung sáng kiến kinh nghiệm đề cập đến việc khai thác và sáng tạo các bài toán mới từ khái niệm và bài tập toán trong sách giáo khoa, sách bài tập thông qua ví dụ cụ thể. Tổng quan về đề tài gồm: Thứ nhất là khai thác khái niệm tích vô hướng. Khái niệm tích vô hướng có nhiều ứng dụng, đã có một số bài viết liên quan trên báo Toán học và Tuổi trẻ như: *"Ứng dụng tích vô hướng vào việc giải một số bài toán đại số"* của tác giả Phạm Bảo hay *"Ứng dụng tích vô hướng để giải một số dạng toán"* của tác giả Trần Tuấn Điệp, Đỗ Mạnh Môn. Về vấn đề khai thác và sáng tạo bài toán bất đẳng thức, cực trị từ khái niệm tích vô hướng chưa được tác giả nào nghiên cứu. Thứ hai, là hướng khai thác bài 73 trang 64, SBT Hình học 11 nâng cao.

## 1. Khai thác khái niệm

Xét tình huống khái niệm tích vô hướng (Sách giáo khoa Hình học 10).

### 1.1. Khái niệm và một số tính chất

Trước tiên xin nhắc lại khái niệm tích vô hướng của hai vector.

Tích vô hướng của hai vector $$\vec{a}$$ và $$\vec{b}$$ là một số, kí hiệu là $$\vec{a} \cdot \vec{b}$$, được xác định bởi

$$\vec{a} \cdot \vec{b} = \lvert\vec{a}\rvert \cdot \lvert\vec{b}\rvert \cos\left(\vec{a}, \vec{b}\right).$$

Từ $$\cos\left(\vec{a}, \vec{b}\right) \le 1$$ ta rút ra được các kết quả sau:

**Bài toán 1.**

1. Cho $$n$$ điểm $$A_1, A_2, \ldots, A_n$$ và $$n$$ số dương $$\alpha_1, \alpha_2, \ldots, \alpha_n$$. $$O$$ là điểm thỏa mãn $$\sum_{i=1}^n \alpha_i \overrightarrow{OA_i} = \vec{0}$$. Khi đó với mọi điểm $$M$$ ta có bất đẳng thức

$$\sum_{i=1}^n \alpha_i MA_i^2 \ge \sum_{i=1}^n \alpha_i OA_i \cdot MA_i \ge \sum_{i=1}^n \alpha_i OA_i^2.$$

Dấu bằng xảy ra khi và chỉ khi $$M$$ trùng với $$O$$.

2. Cho $$n$$ điểm $$A_1, A_2, \ldots, A_n$$ và $$n$$ số dương $$\alpha_1, \alpha_2, \ldots, \alpha_n$$. $$O$$ là điểm thỏa mãn $$\sum_{i=1}^n \alpha_i \vec{e}_i = \vec{0}$$. Khi đó với mọi điểm $$M$$ ta có bất đẳng thức

$$\sum_{i=1}^n \alpha_i MA_i \ge \sum_{i=1}^n \alpha_i OA_i$$

(trong đó $$\vec{e}_i$$ cùng hướng với $$\overrightarrow{OA_i}$$ và $$\lvert\vec{e}_i\rvert = 1$$, $$i = 1, 2, \ldots$$). Dấu bằng xảy ra khi và chỉ khi $$M \equiv O$$.

**Chứng minh.** 1) Ta có

$$\alpha_i \overrightarrow{OA_i} \cdot \overrightarrow{MA_i} \ge \alpha_i OA_i \cdot MA_i \quad \text{?}$$

Chính xác là: với mọi $$i = 1, \ldots, n$$,

$$\alpha_i OA_i \cdot MA_i \ge \alpha_i \overrightarrow{OA_i} \cdot \overrightarrow{MA_i} \implies \sum_{i=1}^n \alpha_i OA_i \cdot MA_i \ge \sum_{i=1}^n \alpha_i \overrightarrow{OA_i} \cdot \overrightarrow{MA_i},$$

hay

$$\sum_{i=1}^n \alpha_i OA_i \cdot MA_i \ge \sum_{i=1}^n \alpha_i \overrightarrow{OA_i} \left(\overrightarrow{MO} + \overrightarrow{OA_i}\right) = \overrightarrow{MO} \cdot \sum_{i=1}^n \alpha_i \overrightarrow{OA_i} + \sum_{i=1}^n \alpha_i OA_i^2 = \sum_{i=1}^n \alpha_i OA_i^2.$$

Áp dụng bất đẳng thức Cauchy ta có

$$\alpha_i MA_i^2 + \alpha_i OA_i^2 \ge 2\alpha_i MA_i \cdot OA_i, \quad \forall i = 1, \ldots, n, \, \alpha_i > 0$$

$$\implies \sum_{i=1}^n \alpha_i MA_i^2 + \sum_{i=1}^n \alpha_i OA_i^2 \ge 2 \sum_{i=1}^n \alpha_i OA_i \cdot MA_i$$

$$\implies \sum_{i=1}^n \alpha_i MA_i^2 + \sum_{i=1}^n \alpha_i OA_i \cdot MA_i \ge 2 \sum_{i=1}^n \alpha_i OA_i \cdot MA_i$$

$$\implies \sum_{i=1}^n \alpha_i MA_i^2 \ge \sum_{i=1}^n \alpha_i OA_i \cdot MA_i.$$

Từ hai điều trên, ta suy ra điều phải chứng minh.

2) Ta có

$$\sum_{i=1}^n \alpha_i MA_i = \sum_{i=1}^n \frac{\alpha_i}{OA_i} MA_i \cdot OA_i \ge \sum_{i=1}^n \frac{\alpha_i}{OA_i} \overrightarrow{MA_i} \cdot \overrightarrow{OA_i} = \overrightarrow{MO} \cdot \sum_{i=1}^n \frac{\alpha_i}{OA_i} \overrightarrow{OA_i} + \sum_{i=1}^n \alpha_i OA_i$$

$$\implies \sum_{i=1}^n \alpha_i MA_i \ge \overrightarrow{MO} \cdot \sum_{i=1}^n \alpha_i \vec{e}_i + \sum_{i=1}^n \alpha_i OA_i = \sum_{i=1}^n \alpha_i OA_i.$$

Bài toán được giải quyết.

### 1.2. Khai thác và sáng tạo các bài toán mới

Trong hệ quả 1, xuất hiện giả thiết $$\sum_{i=1}^n \alpha_i \overrightarrow{OA_i} = \vec{0}$$, do đó để sáng tạo bài toán mới ta kết hợp với các đẳng thức vector.

#### 1.2.1. Kết hợp với khái niệm trọng tâm tam giác

**Bài toán 2.** $$G$$ là trọng tâm tam giác $$ABC$$ ta có $$\overrightarrow{GA} + \overrightarrow{GB} + \overrightarrow{GC} = \vec{0}$$ nên ta có

$$MA^2 + MB^2 + MC^2 \ge MA \cdot GA + MB \cdot GB + MC \cdot GC \ge GA^2 + GB^2 + GC^2.$$

Vì $$GA = \frac{2}{3}m_a$$, $$GB = \frac{2}{3}m_b$$, $$GC = \frac{2}{3}m_c$$ nên

$$GA^2 + GB^2 + GC^2 = \frac{4}{9}(m_a^2 + m_b^2 + m_c^2) = \frac{1}{3}(a^2 + b^2 + c^2).$$

Suy ra với mọi điểm $$M$$ ta có

$$\begin{aligned}
m_a \cdot MA + m_b \cdot MB + m_c \cdot MC &\ge \frac{1}{2}(a^2 + b^2 + c^2), \\
3(MA^2 + MB^2 + MC^2) &\ge a^2 + b^2 + c^2, \\
3(MA^2 + MB^2 + MC^2) &\ge 2(m_a \cdot MA + m_b \cdot MB + m_c \cdot MC).
\end{aligned}$$

Đặc biệt hóa:

- Với $$M \equiv O$$ ta có

$$OA^2 + OB^2 + OC^2 \ge OA \cdot GA + OB \cdot GB + OC \cdot GC \ge GA^2 + GB^2 + GC^2.$$

Mặt khác ta có $$OA = OB = OC = R$$, ta có $$R(GA + GB + GC) \le 3R^2$$ hay $$m_a + m_b + m_c \le \frac{9}{2}R$$, suy ra

$$\frac{1}{m_a} + \frac{1}{m_b} + \frac{1}{m_c} \ge \frac{2}{R},$$

$$R(GA + GB + GC) \ge GA^2 + GB^2 + GC^2 \quad \text{hay} \quad \frac{m_a^2 + m_b^2 + m_c^2}{m_a + m_b + m_c} \le \frac{3R}{2},$$

$$3R^2 \ge GA^2 + GB^2 + GC^2 \quad \text{hay} \quad m_a^2 + m_b^2 + m_c^2 \le \frac{27}{4}R^2, \quad 9R^2 \ge a^2 + b^2 + c^2.$$

- Với $$M \equiv I$$ ta có

$$IA \cdot GA + IB \cdot GB + IC \cdot GC \ge GA^2 + GB^2 + GC^2.$$

Mặt khác $$IA = \frac{r}{\sin \frac{A}{2}}$$, $$IB = \frac{r}{\sin \frac{B}{2}}$$, $$IC = \frac{r}{\sin \frac{C}{2}}$$, do đó ta có

$$\frac{m_a}{\sin \frac{A}{2}} + \frac{m_b}{\sin \frac{B}{2}} + \frac{m_c}{\sin \frac{C}{2}} \ge \frac{a^2 + b^2 + c^2}{2r}.$$

#### 1.2.2. Kết hợp với tâm đường tròn nội tiếp

**Bài toán 3.** Cho tam giác $$ABC$$ ngoại tiếp đường tròn tâm $$I$$, gọi $$\vec{e}_i$$, $$i = 1, 2, 3$$ là vector đơn vị tương ứng cùng hướng với vector $$\overrightarrow{IA}, \overrightarrow{IB}, \overrightarrow{IC}$$. Chứng minh rằng

$$\cos\frac{A}{2}\vec{e}_1 + \cos\frac{B}{2}\vec{e}_2 + \cos\frac{C}{2}\vec{e}_3 = \vec{0}.$$

Suy ra

$$\frac{\cos\frac{A}{2}}{IA}\overrightarrow{IA} + \frac{\cos\frac{B}{2}}{IB}\overrightarrow{IB} + \frac{\cos\frac{C}{2}}{IC}\overrightarrow{IC} = \vec{0}.$$

Ta thu được bất đẳng thức

$$\cos\frac{A}{2} \cdot (MA - IA) + \cos\frac{B}{2} \cdot (MB - IB) + \cos\frac{C}{2} \cdot (MC - IC) \ge 0.$$

Mặt khác

$$\cos\frac{A}{2} \cdot IA + \cos\frac{B}{2} \cdot IB + \cos\frac{C}{2} \cdot IC = AE + BF + CD = \frac{a + b + c}{2}$$

(với $$D, E, F$$ là các tiếp điểm của đường tròn nội tiếp tam giác $$ABC$$ với các cạnh $$BC, CA, AB$$). Do đó

$$\cos\frac{A}{2} \cdot MA + \cos\frac{B}{2} \cdot MB + \cos\frac{C}{2} \cdot MC \ge \frac{a + b + c}{2}$$

với mọi điểm $$M$$.

Tổng quát:

**Bài toán 4.** Cho đa giác lồi $$A_1A_2\ldots A_n$$ ($$n \ge 3$$) ngoại tiếp đường tròn tâm $$J$$. Chứng minh rằng với điểm $$M$$ bất kỳ thì

$$\sum_{i=1}^n \cos\frac{A_i}{2} \cdot (MA_i - JA_i) \ge 0.$$

*(Đề của tác giả đã được đăng trên báo TH & TT, bài T8/389 tháng 11/2009.)*

#### 1.2.3. Kết hợp với trực tâm tam giác

**Bài toán 5.** Cho tam giác $$ABC$$ vuông tại $$A$$ có $$I$$ là trung điểm của đường cao $$AH$$. Chứng minh rằng

$$a^2\overrightarrow{IA} + b^2\overrightarrow{IB} + c^2\overrightarrow{IC} = \vec{0}.$$

Ta thu được bất đẳng thức

$$a^2 \cdot IA(MA - IA) + b^2 \cdot IB(MB - IB) + c^2 \cdot IC(MC - IC) \ge 0,$$

hay

$$(MA - IA) \cdot IA\sin^2 A + (MB - IB) \cdot IB\sin^2 B + (MC - IC) \cdot IC\sin^2 C \ge 0$$

với mọi điểm $$M$$.

Giả thiết thêm tam giác cân cạnh $$x$$ thì $$IA = \frac{\sqrt{2}x}{4}$$, $$IB = \frac{\sqrt{10}x}{4}$$, ta được bài toán:

**Bài toán 6.** Cho tam giác $$ABC$$ vuông cân tại $$A$$. Xác định điểm $$M$$ sao cho

$$\sqrt{2} \cdot 2MA + \sqrt{10}(MB + MC)$$

đạt giá trị nhỏ nhất.

#### 1.2.4. Kết hợp với điểm $$T$$ bất kỳ

**Bài toán 7.** Cho tam giác $$ABC$$ với các cạnh $$AB = c, BC = a, CA = b$$. Xét $$T$$ là điểm bất kỳ nằm trong tam giác, đặt $$S_{TBC} = S_a$$, $$S_{TAC} = S_b$$, $$S_{TAB} = S_c$$. Chứng minh rằng

$$S_a\overrightarrow{TA} + S_b\overrightarrow{TB} + S_c\overrightarrow{TC} = \vec{0}.$$

Khi $$T$$ trùng với:

- $$I$$ là tâm đường tròn nội tiếp tam giác $$ABC$$ ta có $$a\overrightarrow{IA} + b\overrightarrow{IB} + c\overrightarrow{IC} = \vec{0}$$ nên ta có

$$aMA^2 + bMB^2 + cMC^2 \ge aMA \cdot IA + bMB \cdot IB + cMC \cdot IC \ge aIA^2 + bIB^2 + cIC^2.$$

Mặt khác $$aIA^2 + bIB^2 + cIC^2 = abc$$ nên cho $$M \equiv O$$ ta có

$$aOA^2 + bOB^2 + cOC^2 \ge aOA \cdot IA + bOB \cdot IB + cOC \cdot IC \ge abc.$$

Kết hợp với công thức

$$IA = \frac{r}{\sin\frac{A}{2}}, \quad IB = \frac{r}{\sin\frac{B}{2}}, \quad IC = \frac{r}{\sin\frac{C}{2}}, \quad S = \frac{abc}{4R} = pr.$$

Ta có

$$\begin{aligned}
(a + b + c)R &\ge aIA + bIB + cIC \\
\iff (\sin A + \sin B + \sin C)R &\ge \sin A \cdot IA + \sin B \cdot IB + \sin C \cdot IC \\
\iff \frac{\sin A + \sin B + \sin C}{\cos\frac{A}{2} + \cos\frac{B}{2} + \cos\frac{C}{2}} &\ge \frac{2r}{R}.
\end{aligned}$$

Ta cũng có

$$a \cdot IA + b \cdot IB + c \cdot IC \ge \frac{abc}{R} \iff a \cdot IA + b \cdot IB + c \cdot IC \ge 4S \iff \frac{a}{\sin\frac{A}{2}} + \frac{b}{\sin\frac{B}{2}} + \frac{c}{\sin\frac{C}{2}} \ge 4p.$$

- $$O$$ là tâm đường tròn ngoại tiếp tam giác $$ABC$$ ta có

$$\sin 2A \cdot \overrightarrow{OA} + \sin 2B \cdot \overrightarrow{OB} + \sin 2C \cdot \overrightarrow{OC} = \vec{0}.$$

Với $$ABC$$ là tam giác nhọn thì $$\sin 2A > 0, \sin 2B > 0, \sin 2C > 0$$. Ta có

$$\sin 2A \cdot MA \cdot OA + \sin 2B \cdot MB \cdot OB + \sin 2C \cdot MC \cdot OC \ge \sin 2A \cdot OA^2 + \sin 2B \cdot OB^2 + \sin 2C \cdot OC^2$$

$$\iff \sin 2A \cdot MA + \sin 2B \cdot MB + \sin 2C \cdot MC \ge R(\sin 2A + \sin 2B + \sin 2C).$$

Áp dụng định lý hàm số sin, cosin và đẳng thức

$$\sin 2A + \sin 2B + \sin 2C = 4\sin A \sin B \sin C$$

ta được bài toán:

**Bài toán 8.** Cho tam giác $$ABC$$ nhọn, nội tiếp đường tròn bán kính bằng $$1$$ và $$BC = a, AC = b, AB = c$$, với mọi $$M$$ nằm trong mặt phẳng tam giác thì

$$a^2(b^2 + c^2 - a^2)MA + b^2(c^2 + a^2 - b^2)MB + c^2(a^2 + b^2 - c^2)MC \ge a^2b^2c^2.$$

*(Bài 185, trang 49, Tuyển tập 200 bài thi vô địch toán.)*

- $$H$$ là trực tâm tam giác ta có

$$\tan A \cdot \overrightarrow{HA} + \tan B \cdot \overrightarrow{HB} + \tan C \cdot \overrightarrow{HC} = \vec{0}$$

nên

$$\tan A \cdot MA^2 + \tan B \cdot MB^2 + \tan C \cdot MC^2 \ge \tan A \cdot MA \cdot HA + \tan B \cdot MB \cdot HB + \tan C \cdot MC \cdot HC \ge HA^2 + HB^2 + HC^2.$$

Mặt khác, nếu tam giác $$ABC$$ nhọn, gọi $$A', B', C'$$ lần lượt là chân đường cao hạ từ $$A, B, C$$. Xét tam giác $$HA'C$$ vuông tại $$A'$$ ta có

$$HC = \frac{CA'}{\sin\widehat{CHA'}} = \frac{CA'}{\sin B} = \frac{AC \cdot \cos C}{\sin B} = 2R\cos C \implies \tan C \cdot HC = c,$$

tương tự ta có $$\tan A \cdot HA = a$$, $$\tan B \cdot HB = b$$. Suy ra

$$\tan A \cdot MA^2 + \tan B \cdot MB^2 + \tan C \cdot MC^2 \ge a \cdot MA + b \cdot MB + c \cdot MC \ge HA^2 + HB^2 + HC^2.$$

#### 1.2.5. Kết hợp với bài toán hình chiếu

**Bài toán 9.** Cho tam giác $$ABC$$ với các cạnh $$AB = c, BC = a, CA = b$$. $$T$$ là điểm bất kỳ nằm trong tam giác. Gọi $$D, E, F$$ lần lượt là hình chiếu $$T$$ lên cạnh $$BC, CA, AB$$. Đặt $$S_{TBC} = S_a$$, $$S_{TAC} = S_b$$, $$S_{TAB} = S_c$$. Chứng minh rằng

$$h_1^2 + h_2^2 + h_3^2 \ge \frac{4S^2}{a^2 + b^2 + c^2}.$$

Gọi $$x, y, z$$ lần lượt là khoảng cách từ $$T$$ lên $$BC, CA, AB$$. Ta đặc biệt hóa bài toán như sau:

- Tam giác $$ABC$$ đều ta được $$yz\overrightarrow{TD} + zx\overrightarrow{TE} + xy\overrightarrow{TF} = \vec{0}$$ nên

$$yzMD^2 + zxME^2 + xyMF^2 \ge yzMD \cdot TD + zxME \cdot TE + xyMF \cdot TF \ge yzTD^2 + zxTE^2 + xyTF^2$$

hay

$$\frac{MD^2}{x} + \frac{ME^2}{y} + \frac{MF^2}{z} \ge MD + ME + MF \ge x + y + z.$$

- $$T$$ trùng với trọng tâm $$G$$ của $$\triangle ABC$$, ta được kết quả $$a^2\overrightarrow{GD} + b^2\overrightarrow{GE} + c^2\overrightarrow{GF} = \vec{0}$$,

$$a^2MD^2 + b^2ME^2 + c^2MF^2 \ge a^2MD \cdot GD + b^2ME \cdot GE + c^2MF \cdot GF \ge a^2GD^2 + b^2GE^2 + c^2GF^2.$$

Mặt khác $$3GD = h_a, 3GE = h_b, 3GF = h_c$$ do đó

$$(aMD)^2 + (bME)^2 + (cMF)^2 \ge \frac{1}{3}(a^2h_aMD + b^2h_bME + c^2h_cMF) \ge \left(\frac{1}{3}ah_a\right)^2 + \left(\frac{1}{3}bh_b\right)^2 + \left(\frac{1}{3}ch_c\right)^2$$

hay $$(aMD)^2 + (bME)^2 + (cMF)^2 \ge \frac{4}{3}S^2$$ và $$a \cdot MD + b \cdot ME + c \cdot MF \ge 2S$$.

- $$T$$ trùng với $$O$$ tâm đường tròn ngoại tiếp $$\triangle ABC$$ thì

$$\tan A \cdot \overrightarrow{OD} + \tan B \cdot \overrightarrow{OE} + \tan C \cdot \overrightarrow{OF} = \vec{0}$$

nên ta có

$$\tan A \cdot MD^2 + \tan B \cdot ME^2 + \tan C \cdot MF^2 \ge \tan A \cdot MD \cdot OD + \tan B \cdot ME \cdot OE + \tan C \cdot MF \cdot OF \ge \tan A \cdot OD^2 + \tan B \cdot OE^2 + \tan C \cdot OF^2.$$

Suy ra

$$\tan A \cdot MD^2 + \tan B \cdot ME^2 + \tan C \cdot MF^2 \ge R^2(\tan A + \tan B + \tan C)$$

và

$$\tan A \cdot MD + \tan B \cdot ME + \tan C \cdot MF \ge R(\tan A + \tan B + \tan C).$$

Mặt khác $$\tan A + \tan B + \tan C = \tan A \cdot \tan B \cdot \tan C$$ nên nếu tam giác $$ABC$$ nhọn thì

$$\frac{MD^2}{\tan B \cdot \tan C} + \frac{ME^2}{\tan C \cdot \tan A} + \frac{MF^2}{\tan A \cdot \tan B} \ge R^2$$

và

$$\frac{MD}{\tan B \cdot \tan C} + \frac{ME}{\tan C \cdot \tan A} + \frac{MF}{\tan A \cdot \tan B} \ge R$$

với mọi điểm $$M$$.

- $$T$$ trùng với $$I$$ tâm đường tròn nội tiếp tam giác $$ABC$$ ta có $$a\overrightarrow{ID} + b\overrightarrow{IE} + c\overrightarrow{IF} = \vec{0}$$ nên

$$aMD^2 + bME^2 + cMF^2 \ge aMD \cdot ID + bME \cdot IE + cMF \cdot IF \ge aID^2 + bIE^2 + cIF^2.$$

Mặt khác $$ID = IE = IF = r$$ nên

$$aMD^2 + bME^2 + cMF^2 \ge r(aMD + bME + cMF),$$

$$aMD^2 + bME^2 + cMF^2 \ge 3r^2, \qquad aMD + bME + cMF \ge 3r.$$

Từ các kết quả trên ta có thể đề xuất bài toán cực trị sau:

**Bài toán 10.** Cho tam giác $$ABC$$ với các cạnh $$AB = c, BC = a, CA = b$$, xét $$M$$ là điểm bất kì trong tam giác. Tìm giá trị nhỏ nhất của

- $$MA^2 + MB^2 + MC^2$$
- $$m_aMA + m_bMB + m_cMC$$
- $$aMA^2 + bMB^2 + cMC^2$$
- $$aMA \cdot IA + bMB \cdot IB + cMC \cdot IC$$
- $$\sin 2A \cdot MA^2 + \sin 2B \cdot MB^2 + \sin 2C \cdot MC^2$$
- $$\sin 2A \cdot MA + \sin 2B \cdot MB + \sin 2C \cdot MC.$$

Thêm giả thiết tam giác $$ABC$$ nhọn thì ta được bài toán sau:

**Bài toán 11.**

$$G = \tan A \cdot MA^2 + \tan B \cdot MB^2 + \tan C \cdot MC^2, \qquad H = a \cdot MA + b \cdot MB + c \cdot MC.$$

Ta cũng có bài toán sau:

**Bài toán 12.** Với $$D, E, F$$ lần lượt là hình chiếu $$M$$ lên cạnh $$BC, CA, AB$$ và $$x, y, z$$ lần lượt là khoảng cách từ $$T$$ lên $$BC, CA, AB$$:

$$K = \frac{MD^2}{x} + \frac{ME^2}{y} + \frac{MF^2}{z}, \qquad L = MD + ME + MF,$$

$$M = a^2MD^2 + b^2ME^2 + c^2MF^2, \qquad N = \tan A \cdot MD^2 + \tan B \cdot ME^2 + \tan C \cdot MF^2,$$

$$P = \tan A \cdot MD + \tan B \cdot ME + \tan C \cdot MF, \qquad Q = aMD^2 + bME^2 + cMF^2, \qquad I = aMD + bME + cMF.$$

Thêm giả thiết tam giác $$ABC$$ nhọn thì ta được:

**Bài toán 13.**

$$R = \frac{MD^2}{\tan B \cdot \tan C} + \frac{ME^2}{\tan C \cdot \tan A} + \frac{MF^2}{\tan A \cdot \tan B}, \qquad Z = \frac{MD}{\tan B \cdot \tan C} + \frac{ME}{\tan C \cdot \tan A} + \frac{MF}{\tan A \cdot \tan B}.$$

#### 1.2.6. Kết hợp với $$G$$ là trọng tâm tứ diện $$ABCD$$

**Bài toán 14.** Với $$G$$ là trọng tâm tứ diện $$ABCD$$ ta có $$\overrightarrow{GA} + \overrightarrow{GB} + \overrightarrow{GC} + \overrightarrow{GD} = \vec{0}$$. Ta thu được bất đẳng thức

$$MA^2 + MB^2 + MC^2 + MD^2 \ge MA \cdot GA + MB \cdot GB + MC \cdot GC + MD \cdot GD \ge GA^2 + GB^2 + GC^2 + GD^2.$$

Với tứ diện $$ABCD$$ gần đều với $$a, b, c$$ là độ dài các cặp cạnh đối diện thì trọng tâm $$G$$ trùng với tâm mặt cầu ngoại tiếp tứ diện. Khi đó ta có

$$GA = GB = GC = GD = R = \frac{\sqrt{2(a^2 + b^2 + c^2)}}{4}.$$

Do đó

$$MA^2 + MB^2 + MC^2 + MD^2 \ge \frac{\sqrt{2(a^2 + b^2 + c^2)}}{4}(MA + MB + MC + MD)$$

và

$$MA + MB + MC + MD \ge \sqrt{2(a^2 + b^2 + c^2)}.$$

Ta được bài toán:

**Bài toán 15.** Cho tứ diện gần đều $$ABCD$$ có tổng bình phương các cạnh bằng $$16$$. Chứng minh rằng với mọi điểm $$M$$ ta có

$$MA^2 + MB^2 + MC^2 + MD^2 \ge MA + MB + MC + MD \ge 4.$$

#### 1.2.7. Kết hợp với bài toán điểm bất kỳ trong tứ diện

**Bài toán 16.** Cho tứ diện $$ABCD$$, $$O$$ là một điểm bất kỳ trong tứ diện. Đặt $$V_A = V_{OBCD}, V_B = V_{OACD}, V_C = V_{OABD}, V_D = V_{OABC}$$. Chứng minh rằng

$$V_A \cdot \overrightarrow{OA} + V_B \cdot \overrightarrow{OB} + V_C \cdot \overrightarrow{OC} + V_D \cdot \overrightarrow{OD} = \vec{0}.$$

Ta thu được các bất đẳng thức

$$V_A \cdot OA(MA - OA) + V_B \cdot OB(MB - OB) + V_C \cdot OC(MC - OC) + V_D \cdot OD(MD - OD) \ge 0,$$

$$V_A \cdot MA(MA - OA) + V_B \cdot MB(MB - OB) + V_C \cdot MC(MC - OC) + V_D \cdot MD(MD - OD) \ge 0.$$

#### 1.2.8. Kết hợp với bài toán hình chiếu trong tứ diện

**Bài toán 17.** Cho tứ diện $$ABCD$$ có $$O$$ là một điểm bất kỳ trong tứ diện. Gọi $$A_1, B_1, C_1, D_1$$ lần lượt là hình chiếu của $$O$$ lên mặt phẳng $$(BCD), (ACD), (ABD), (ABC)$$. Đặt $$S_A = S_{BCD}, S_B = S_{ACD}, S_C = S_{ABD}, S_D = S_{ABC}$$, $$V_A = V_{OBCD}, V_B = V_{OACD}, V_C = V_{OABD}, V_D = V_{OABC}$$. Chứng minh rằng

$$\frac{S_A^2}{V_A}\overrightarrow{OA_1} + \frac{S_B^2}{V_B}\overrightarrow{OB_1} + \frac{S_C^2}{V_C}\overrightarrow{OC_1} + \frac{S_D^2}{V_D}\overrightarrow{OD_1} = \vec{0}.$$

Ta thu được các bất đẳng thức

$$\frac{S_A^2}{V_A} \cdot OA(MA - OA) + \frac{S_B^2}{V_B} \cdot OB(MB - OB) + \frac{S_C^2}{V_C} \cdot OC(MC - OC) + \frac{S_D^2}{V_D} \cdot OD(MD - OD) \ge 0,$$

$$\frac{S_A^2}{V_A} \cdot MA(MA - OA) + \frac{S_B^2}{V_B} \cdot MB(MB - OB) + \frac{S_C^2}{V_C} \cdot MC(MC - OC) + \frac{S_D^2}{V_D} \cdot MD(MD - OD) \ge 0.$$

### 1.3. Khai thác từ kết quả 2

Trong hệ quả xuất hiện giả thiết $$\sum_{i=1}^n \alpha_i \vec{e}_i = \vec{0}$$ nên để sáng tạo bài toán ta xuất phát từ đẳng thức trên.

#### 1.3.1. Từ đẳng thức cơ bản

Từ đẳng thức

$$\overrightarrow{AB} + \overrightarrow{BC} + \overrightarrow{CA} = \vec{0} \iff c\vec{e}_1 + a\vec{e}_2 + b\vec{e}_3 = \vec{0}$$

với $$\vec{e}_1, \vec{e}_2, \vec{e}_3$$ là các vector đơn vị cùng hướng với $$\overrightarrow{AB}, \overrightarrow{BC}, \overrightarrow{CA}$$. Khi đó ta đề xuất được bài toán:

**Bài toán 18.** Cho tam giác $$ABC$$ có $$O$$ là điểm bất kỳ trong tam giác. Qua $$O$$ kẻ đường thẳng song song với $$AB, BC, CA$$ cắt $$BC, CA, AB$$ tại $$A_1, B_1, C_1$$. Chứng minh rằng với mọi điểm $$M$$ ta có

$$cMA_1 + aMB_1 + bMC_1 \ge cOA_1 + aOB_1 + bOC_1.$$

Tổng quát:

**Bài toán 19.** Cho $$O$$ là điểm bất kỳ nằm trong đa giác lồi $$A_1A_2\ldots A_n$$ ($$n \ge 3$$). Qua $$O$$ kẻ các đường thẳng song song với $$A_iA_{i+1}$$, $$i = 1, \ldots, n$$ (xem $$A_{n+1} = A_1$$) tương ứng cắt các cạnh $$A_{i+1}A_{i+2}$$ tại $$B_i$$. Chứng minh rằng

$$\sum_{i=1}^n A_iA_{i+1}(MB_i - OB_i) \ge 0.$$

#### 1.3.2. Từ khái niệm trọng tâm tam giác

$$G$$ là trọng tâm tam giác $$ABC$$ khi và chỉ khi

$$\overrightarrow{GA} + \overrightarrow{GB} + \overrightarrow{GC} = \vec{0} \iff m_a\vec{e}_1 + m_b\vec{e}_2 + m_c\vec{e}_3 = \vec{0}$$

với $$\vec{e}_1, \vec{e}_2, \vec{e}_3$$ là các vector đơn vị cùng hướng với $$\overrightarrow{GA}, \overrightarrow{GB}, \overrightarrow{GC}$$. Ta được bài toán:

**Bài toán 20.** Cho tam giác $$ABC$$ với $$G$$ là trọng tâm. Qua điểm $$O$$ bất kỳ nằm trong tam giác kẻ đường thẳng song song với $$GA, GB, GC$$ tương ứng cắt $$CA, AB, BC$$ tại các điểm $$A_1, B_1, C_1$$. Chứng minh rằng:

$$m_a(MA_1 - OA_1) + m_b(MB_1 - OB_1) + m_c(MC_1 - OC_1) \ge 0.$$

#### 1.3.3. Từ định lý "con nhím"

Cho đa giác lồi $$A_1A_2\ldots A_n$$ ($$n \ge 3$$), $$\vec{e}_i$$, $$i = 1, \ldots, n$$ là các vector đơn vị hướng ra ngoài đa giác và tương ứng vuông góc với $$A_iA_{i+1}$$ (xem $$A_{n+1} = A_1$$). Chứng minh rằng

$$A_1A_2\vec{e}_1 + A_2A_3\vec{e}_2 + \cdots + A_nA_1\vec{e}_n = \vec{0}.$$

Ta được bài toán:

**Bài toán 21.** Cho đa giác lồi $$A_1A_2\ldots A_n$$ ($$n \ge 3$$), $$\vec{e}_i$$, $$i = 1, \ldots, n$$, $$O$$ là điểm bất kỳ nằm trong đa giác. Gọi $$B_i$$ là hình chiếu điểm $$O$$ lên $$A_iA_{i+1}$$. Chứng minh rằng với mọi điểm $$M$$ ta có

$$\sum_{i=1}^n A_iA_{i+1}(MB_i - OB_i) \ge 0.$$

#### 1.3.4. Kết hợp với bài toán điểm chia cạnh theo tỉ số

Cho tam giác $$ABC$$ và các điểm $$A', B', C'$$ lần lượt thuộc các cạnh $$BC, CA, AB$$ và thỏa mãn

$$A'B : A'C = B'C : B'A = C'A : C'B = k$$

thì $$\overrightarrow{AA'} + \overrightarrow{BB'} + \overrightarrow{CC'} = \vec{0}$$. Ta thu được bài toán:

**Bài toán 22.** Cho tam giác $$ABC$$, các điểm $$A', B', C'$$ lần lượt thuộc các cạnh $$BC, CA, AB$$ và thỏa mãn

$$A'B : A'C = B'C : B'A = C'A : C'B = k$$

với $$k$$ là số thực dương cho trước. Qua điểm $$O$$ bất kỳ nằm trong tam giác kẻ các đường thẳng song song với $$AA', BB', CC'$$ tương ứng cắt $$BC, CA, AB$$ tại $$A_1, B_1, C_1$$. Chứng minh rằng với mọi điểm $$M$$ ta có

$$AA'(MA_1 - OA_1) + BB'(MB_1 - OB_1) + CC'(MC_1 - OC_1) \ge 0.$$

#### 1.3.5. Kết hợp với bài toán tâm nội tiếp

**Bài toán 23.** Với $$D, E, F$$ lần lượt là tiếp điểm của cạnh $$BC, CA, AB$$ với đường tròn nội tiếp tam giác $$ABC$$ thì $$a\overrightarrow{AD} + b\overrightarrow{BE} + c\overrightarrow{CF} = \vec{0}$$.

Ta được bài toán:

**Bài toán 24.** Cho $$D, E, F$$ lần lượt là tiếp điểm của cạnh $$BC, CA, AB$$ với đường tròn nội tiếp tam giác $$ABC$$. Qua điểm $$O$$ bất kỳ nằm trong tam giác kẻ các đường thẳng song song với $$AD, BE, CF$$ tương ứng cắt $$BC, CA, AB$$ tại $$A', B', C'$$. Chứng minh rằng với mọi điểm $$M$$ ta có

$$a \cdot AD(MA' - OA') + b \cdot BE(MB' - OB') + c \cdot CF(MC' - OC') \ge 0.$$

#### 1.3.6. Kết hợp với bài toán góc chắn cạnh

Cho $$N$$ là điểm bất kì nằm trong tam giác $$ABC$$. Đặt $$\widehat{BNC} = \alpha$$, $$\widehat{CNA} = \beta$$, $$\widehat{ANB} = \gamma$$, $$\vec{e}_1, \vec{e}_2, \vec{e}_3$$ là các vector đơn vị cùng hướng với $$\overrightarrow{NA}, \overrightarrow{NB}, \overrightarrow{NC}$$. Chứng minh rằng

$$\sin\alpha \cdot \vec{e}_1 + \sin\beta \cdot \vec{e}_2 + \sin\gamma \cdot \vec{e}_3 = \vec{0}.$$

Ta đề xuất được bài toán:

**Bài toán 25.** Cho tam giác $$ABC$$ và $$N$$ là điểm trong tam giác, đặt $$\widehat{BNC} = \alpha$$, $$\widehat{CNA} = \beta$$, $$\widehat{ANB} = \gamma$$. Chứng minh rằng với mọi điểm $$M$$ ta có

$$MA\sin\alpha + MB\sin\beta + MC\sin\gamma \ge NA\sin\alpha + NB\sin\beta + NC\sin\gamma.$$

Đặc biệt hóa:

- Khi $$\widehat{BNC} = 120^\circ$$, $$\widehat{CNA} = 90^\circ$$, $$\widehat{ANB} = 150^\circ$$ ta được bài toán: Cho tam giác $$ABC$$ nhọn. Tìm điểm $$M$$ sao cho $$\sqrt{3}MA + 2MB + MC$$ đạt giá trị nhỏ nhất.
- Cho $$M \equiv G, N \equiv I$$ ta có

$$GA\sin\widehat{BIC} + GB\sin\widehat{CIA} + GC\sin\widehat{AIB} \ge IA\sin\widehat{BIC} + IB\sin\widehat{CIA} + IC\sin\widehat{AIB}.$$

Mặt khác

$$\sin\widehat{BIC} = \sin\left(\pi - \frac{B}{2} - \frac{C}{2}\right) = \sin\left(\frac{\pi}{2} + \frac{A}{2}\right) = \cos\frac{A}{2}.$$

Tương tự $$\sin\widehat{CIA} = \cos\frac{B}{2}$$, $$\sin\widehat{AIB} = \cos\frac{C}{2}$$ và

$$\cos\frac{A}{2} \cdot IA + \cos\frac{B}{2} \cdot IB + \cos\frac{C}{2} \cdot IC = AE + BF + CD = \frac{a + b + c}{2};$$

$$GA = \frac{2}{3}m_a, \quad GB = \frac{2}{3}m_b, \quad GC = \frac{2}{3}m_c.$$

Ta được bài toán:

**Bài toán 26.** Cho tam giác $$ABC$$. Chứng minh rằng

$$m_a\cos\frac{A}{2} + m_b\cos\frac{B}{2} + m_c\cos\frac{C}{2} \ge \frac{3}{4}(a + b + c).$$

- Cho $$M \equiv O, N \equiv I$$ ta được $$OA\cos\frac{A}{2} + OB\cos\frac{B}{2} + OC\cos\frac{C}{2} \ge \frac{a + b + c}{2}$$, kết hợp định lý sin ta có

$$\cos\frac{A}{2} + \cos\frac{B}{2} + \cos\frac{C}{2} \ge \sin A + \sin B + \sin C.$$

- Cho $$M \equiv H, N \equiv I$$ và kết hợp với $$\tan A \cdot HA = a$$, $$\tan B \cdot HB = b$$, $$\tan C \cdot HC = c$$ khi tam giác $$ABC$$ nhọn. Ta được

$$\frac{a\cos\frac{A}{2}}{\tan A} + \frac{b\cos\frac{B}{2}}{\tan B} + \frac{c\cos\frac{C}{2}}{\tan C} \ge \frac{a + b + c}{2}$$

hay

$$\cos A\cos\frac{A}{2} + \cos B\cos\frac{B}{2} + \cos C\cos\frac{C}{2} \ge \frac{\sin A + \sin B + \sin C}{2}.$$

### 1.4. Kết hợp với bài toán điểm Toricelli

**Bài toán 27.** Xét tam giác $$ABC$$ có các góc nhỏ hơn $$120^\circ$$, khi đó tồn tại điểm $$T$$ sao cho $$\widehat{ATB} = \widehat{BTC} = \widehat{CTA} = 120^\circ$$ ($$T$$ được gọi là điểm Toricelli), lúc đó

$$\vec{e}_1 + \vec{e}_2 + \vec{e}_3 = \vec{0}$$

với $$\vec{e}_1, \vec{e}_2, \vec{e}_3$$ là các vector đơn vị cùng hướng với $$\overrightarrow{TA}, \overrightarrow{TB}, \overrightarrow{TC}$$. Suy ra

$$MA + MB + MC \ge TA + TB + TC.$$

Ta được bài toán tổng quát:

**Bài toán 28.** Cho tam giác $$ABC$$. Tìm điểm $$M$$ sao cho $$MA + MB + MC$$ đạt giá trị nhỏ nhất.

**Hướng dẫn.**

- Nếu $$A < 120^\circ, B < 120^\circ, C < 120^\circ$$. Khi đó điểm $$M \equiv T$$.
- Nếu $$A \ge 120^\circ$$ thì $$\left\lvert\frac{\overrightarrow{AB}}{AB} + \frac{\overrightarrow{AC}}{AC}\right\rvert \le 1$$. Với điểm $$M$$ bất kỳ ta có

$$MA + MB + MC = MA + \frac{MB \cdot AB}{AB} + \frac{MC \cdot AC}{AC} = MA + \overrightarrow{MA}\left(\frac{\overrightarrow{AB}}{AB} + \frac{\overrightarrow{AC}}{AC}\right) + \frac{\overrightarrow{AB}^2}{AB} + \frac{\overrightarrow{AC}^2}{AC}.$$

Khi đó $$M \equiv A$$. Tương tự đối với các góc $$B, C$$.

### 1.5. Kết hợp với đa giác đều

**Bài toán 29.** Xét đa giác đều $$A_1A_2\ldots A_n$$ có tâm là $$O$$ khi đó $$\vec{e}_1 + \vec{e}_2 + \cdots + \vec{e}_n = \vec{0}$$ với $$\vec{e}_i$$, $$i = 1, 2, \ldots$$ là các vector đơn vị cùng hướng với $$\overrightarrow{OA_i}$$, $$i = 1, 2, \ldots$$ Suy ra với mọi điểm $$M$$ thì

$$MA_1 + MA_2 + \cdots + MA_n \ge OA_1 + OA_2 + \cdots + OA_n.$$

Ta được bài toán: Cho đa giác đều $$A_1A_2\ldots A_n$$. Tìm điểm $$M$$ sao cho tổng $$MA_1 + MA_2 + \cdots + MA_n$$ nhỏ nhất.

### 1.6. Khai thác trong không gian

Từ đẳng thức

$$\overrightarrow{AB} + \overrightarrow{BC} + \overrightarrow{CD} + \overrightarrow{DA} = \vec{0} \iff a\vec{e}_1 + b\vec{e}_2 + c\vec{e}_3 + d\vec{e}_4 = \vec{0}.$$

Ta thu được bài toán sau:

**Bài toán 30.** Cho $$O$$ là điểm bất kỳ nằm trong tứ diện $$ABCD$$ với $$AB = a, BC = b, CD = c, DA = d$$. Qua $$O$$ kẻ đường thẳng song song với các đường thẳng $$AB, BC, CD, DA$$ tương ứng cắt mặt phẳng $$(BCD), (ACD), (ABD), (ABC)$$ tại $$A', B', C', D'$$. Chứng minh rằng với mọi điểm $$M$$ thì

$$aMA' + bMB' + cMC' + dMD' \ge aOA' + bOB' + cOC' + dOD'.$$

Xét tứ diện $$ABCD$$ với $$G$$ là trọng tâm khi và chỉ khi

$$\overrightarrow{GA} + \overrightarrow{GB} + \overrightarrow{GC} + \overrightarrow{GD} = \vec{0} \iff m_a\vec{e}_1 + m_b\vec{e}_2 + m_c\vec{e}_3 + m_d\vec{e}_4 = \vec{0}.$$

Tương tự ta có bài toán:

**Bài toán 31.** Cho $$G$$ là trọng tâm tứ diện $$ABCD$$. Qua $$O$$ là điểm bất kỳ trong tứ diện kẻ đường thẳng song song với các đường thẳng $$GA, GB, GC, GD$$ tương ứng cắt mặt phẳng $$(BCD), (ACD), (ABD), (ABC)$$ tại $$A', B', C', D'$$. Chứng minh rằng với mọi điểm $$M$$ thì

$$m_aMA' + m_bMB' + m_cMC' + m_dMD' \ge m_aOA' + m_bOB' + m_cOC' + m_dOD'$$

(trong đó $$m_a, m_b, m_c, m_d$$ tương ứng là độ dài các đường trọng tuyến xuất phát từ đỉnh $$A, B, C, D$$).

**Kết hợp định lý "con nhím" trong không gian.** Cho tứ diện $$A_1A_2A_3A_4$$, $$\vec{e}_i$$, $$i = 1, 2, 3, 4$$ là các vector đơn vị hướng ra ngoài và vuông góc với mặt phẳng đối diện với đỉnh $$A_i$$ và $$S_i$$ là diện tích các mặt đối diện với đỉnh $$A_i$$ khi đó

$$S_1\vec{e}_1 + S_2\vec{e}_2 + S_3\vec{e}_3 + S_4\vec{e}_4 = \vec{0}.$$

Với $$O$$ là điểm bất kỳ nằm trong tứ diện, theo định lý "con nhím", ta có

$$S_1\vec{e}_1 + S_2\vec{e}_2 + S_3\vec{e}_3 + S_4\vec{e}_4 = \vec{0}$$

với $$\vec{e}_i$$, $$i = 1, \ldots, 4$$ là các vector đơn vị cùng hướng với $$\overrightarrow{OB_i}$$, $$i = 1, \ldots, 4$$ với $$B_i$$ là hình chiếu của điểm $$O$$ lên mặt phẳng đối diện với đỉnh $$A_i$$. Suy ra với mọi điểm $$M$$ thì

$$S_1MB_1 + S_2MB_2 + S_3MB_3 + S_4MB_4 \ge S_1 \cdot OB_1 + S_2 \cdot OB_2 + S_3 \cdot OB_3 + S_4 \cdot OB_4.$$

Mặt khác $$S_1 \cdot OB_1 + S_2 \cdot OB_2 + S_3 \cdot OB_3 + S_4 \cdot OB_4 = 3V$$, với $$V$$ là thể tích tứ diện. Ta được bài toán sau:

**Bài toán 32.** Cho $$O$$ là điểm nằm trong tứ diện $$A_1A_2A_3A_4$$ có thể tích là $$V$$ và $$B_i$$ là hình chiếu của điểm $$O$$ lên mặt phẳng đối diện với đỉnh $$A_i$$. Gọi $$S_i$$ là diện tích các mặt đối diện với đỉnh $$A_i$$. Chứng minh rằng

$$S_1MB_1 + S_2MB_2 + S_3MB_3 + S_4MB_4 \ge 3V.$$

Xét $$H$$ là trực tâm và nằm trong tứ diện $$A_1A_2A_3A_4$$, theo định lý "con nhím", ta có

$$S_1\vec{e}_1 + S_2\vec{e}_2 + S_3\vec{e}_3 + S_4\vec{e}_4 = \vec{0}$$

với $$\vec{e}_i$$, $$i = 1, \ldots, 4$$ là các vector đơn vị cùng hướng với $$\overrightarrow{HA_i}$$, $$i = 1, \ldots, 4$$. Suy ra

$$S_1MA_1 + S_2MA_2 + S_3MA_3 + S_4MA_4 \ge S_1 \cdot HA_1 + S_2 \cdot HA_2 + S_3 \cdot HA_3 + S_4 \cdot HA_4.$$

Mặt khác

$$S_1 \cdot HA_1 + S_2 \cdot HA_2 + S_3 \cdot HA_3 + S_4 \cdot HA_4 = \sum_{i=1}^4 S_i \cdot (h_i - d_i) = 4 \cdot 3V - 3V = 9V$$

(trong đó $$h_i$$ là chiều cao của tứ diện ứng với đỉnh $$A_i$$, $$d_i$$ là khoảng cách từ $$H$$ tới mặt phẳng đối diện với đỉnh $$A_i$$, $$V$$ là thể tích tứ diện). Ta được bài toán:

**Bài toán 33.** Gọi $$H$$ là trực tâm và nằm trong tứ diện $$A_1A_2A_3A_4$$. Xét $$S_i$$ là diện tích các mặt đối diện với đỉnh $$A_i$$. Xác định vị trí điểm $$M$$ sao cho

$$S_1MA_1 + S_2MA_2 + S_3MA_3 + S_4MA_4$$

đạt giá trị nhỏ nhất. *(Tạp chí TH & TT.)*

Kết hợp hai bài toán trên ta được:

**Bài toán 34.** Gọi $$H$$ là trực tâm và nằm trong tứ diện $$A_1A_2A_3A_4$$. Xét $$H_i$$ là chân các đường cao hạ từ đỉnh $$A_i$$. Gọi $$S_i$$ là diện tích các mặt đối diện với đỉnh $$A_i$$. Xác định vị trí điểm $$M$$ sao cho

$$\left(\sum_{i=1}^4 S_iMA_i\right)\left(\sum_{i=1}^4 S_iMH_i\right)$$

đạt giá trị nhỏ nhất.

Xét tứ diện $$ABCD$$ có điểm $$O$$ thỏa mãn $$\widehat{AOB} = \widehat{COD}$$, $$\widehat{AOC} = \widehat{BOD}$$, $$\widehat{AOD} = \widehat{BOC}$$. Trên các tia $$OA, OB, OC, OD$$ lần lượt đặt các vector đơn vị $$\vec{e}_1 = \overrightarrow{OA'}$$, $$\vec{e}_2 = \overrightarrow{OB'}$$, $$\vec{e}_3 = \overrightarrow{OC'}$$, $$\vec{e}_4 = \overrightarrow{OD'}$$, khi đó tứ diện $$A'B'C'D'$$ là tứ diện gần đều nhận $$O$$ làm tâm mặt cầu ngoại tiếp và $$O$$ cũng là trọng tâm của nó. Do đó

$$\vec{e}_1 + \vec{e}_2 + \vec{e}_3 + \vec{e}_4 = \vec{0}.$$

Ta có bài toán sau:

**Bài toán 35.** Cho tứ diện $$ABCD$$ có điểm $$O$$ thỏa mãn $$\widehat{AOB} = \widehat{COD}$$, $$\widehat{AOC} = \widehat{BOD}$$, $$\widehat{AOD} = \widehat{BOC}$$. Chứng minh rằng với mọi $$M$$ trong không gian, ta có

$$MA + MB + MC + MD \ge OA + OB + OC + OD.$$

## 2. Khai thác bài toán

Trước hết, ta xét bài toán sau:

**Bài toán 36.** Cho hình chóp $$S.ABCD$$ có đáy là hình bình hành. Một mặt phẳng $$(P)$$ lần lượt cắt các cạnh $$SA, SB, SC, SD$$ tại $$A', B', C', D'$$. Chứng minh rằng

$$\frac{SA}{SA'} + \frac{SC}{SC'} = \frac{SB}{SB'} + \frac{SD}{SD'}.$$

*(Bài 73 trang 64 SBT Hình học 11 nâng cao.)*

### 2.1. Một số cách giải bài toán

**Sử dụng định lí Thales.** Gọi $$O$$ là tâm hình bình hành, $$O'$$ là giao điểm của $$SO$$ với mặt phẳng $$(P)$$. Qua $$B, D$$ lần lượt dựng đường thẳng song song với $$B'D'$$ cắt $$SO'$$ tại $$E, F$$. Theo định lý Thales ta có

$$\frac{SB}{SB'} = \frac{SE}{SO'} = \frac{SO - OE}{SO'}; \qquad \frac{SD}{SD'} = \frac{SF}{SO'} = \frac{SO + OF}{SO'}.$$

Mặt khác $$OE = OF$$ (do $$\triangle OBE = \triangle ODF$$ (g.c.g)) nên

$$\frac{SB}{SB'} + \frac{SD}{SD'} = 2\frac{SO}{SO'}.$$

Tương tự $$\frac{SA}{SA'} + \frac{SC}{SC'} = 2\frac{SO}{SO'}$$. Do đó

$$\frac{SA}{SA'} + \frac{SC}{SC'} = \frac{SB}{SB'} + \frac{SD}{SD'}.$$

**Sử dụng phương pháp vector.** Đặt $$\overrightarrow{SA} = x\overrightarrow{SA'}$$, $$\overrightarrow{SB} = y\overrightarrow{SB'}$$, $$\overrightarrow{SC} = z\overrightarrow{SC'}$$, $$\overrightarrow{SD} = t\overrightarrow{SD'}$$ ($$x, y, z, t$$ là các số lớn hơn $$1$$). Ta có

$$\overrightarrow{SA} + \overrightarrow{SC} = \overrightarrow{SB} + \overrightarrow{SD} \implies x\overrightarrow{SA'} + z\overrightarrow{SC'} = y\overrightarrow{SB'} + t\overrightarrow{SD'}$$

$$\overrightarrow{SA'} = \frac{y}{x}\overrightarrow{SB'} + \frac{t}{x}\overrightarrow{SD'} - \frac{z}{x}\overrightarrow{SC'}.$$

Vì $$A', B', C', D'$$ đồng phẳng nên

$$\frac{y}{x} + \frac{t}{x} - \frac{z}{x} = 1 \iff x + z = y + t$$

hay $$\frac{SA}{SA'} + \frac{SC}{SC'} = \frac{SB}{SB'} + \frac{SD}{SD'}$$.

**Sử dụng phương pháp thể tích.** Nhận xét rằng

$$\frac{V_{SA'B'C'}}{V_{SABC}} = \frac{SA' \cdot SB' \cdot SC'}{SA \cdot SB \cdot SC},$$

trong đó $$A', B', C'$$ lần lượt là giao điểm của mặt phẳng $$(P)$$ bất kỳ cắt các cạnh $$SA, SB, SC$$ của tứ diện $$SABC$$. Vận dụng kết quả đó thì

$$V_{SA'B'C'} + V_{SA'C'D'} = V_{SA'B'D'} + V_{SB'C'D'}$$

$$\iff \frac{V_{SA'B'C'}}{V_{SABCD}} + \frac{V_{SA'C'D'}}{V_{SABCD}} = \frac{V_{SA'B'D'}}{V_{SABCD}} + \frac{V_{SB'C'D'}}{V_{SABCD}}$$

$$\iff \frac{V_{SA'B'C'}}{V_{SABC}} + \frac{V_{SA'C'D'}}{V_{SACD}} = \frac{V_{SA'B'D'}}{V_{SABD}} + \frac{V_{SB'C'D'}}{V_{SBCD}}$$

do $$V_{SABC} = V_{SACD} = V_{SABD} = V_{SBCD} = \frac{1}{2}V_{SABCD}$$. Đến đây ta biến đổi tiếp theo công thức ở trên

$$\frac{SA' \cdot SB' \cdot SC'}{SA \cdot SB \cdot SC} + \frac{SA' \cdot SC' \cdot SD'}{SA \cdot SC \cdot SD} = \frac{SA' \cdot SB' \cdot SD'}{SA \cdot SB \cdot SD} + \frac{SB' \cdot SC' \cdot SD'}{SB \cdot SC \cdot SD}$$

$$\iff \frac{SA}{SA'} + \frac{SC}{SC'} = \frac{SB}{SB'} + \frac{SD}{SD'}.$$

**Sử dụng phương pháp diện tích.** Ta có biến đổi sau

$$S_{SB'O'} + S_{SO'D'} = S_{SB'D'}$$

$$\iff \frac{S_{SB'O'}}{S_{SBD}} + \frac{S_{SO'D'}}{S_{SBD}} = \frac{S_{SB'D'}}{S_{SBD}}$$

$$\iff \frac{S_{SB'O'}}{2S_{SBO}} + \frac{S_{SO'D'}}{2S_{SOD}} = \frac{S_{SB'D'}}{S_{SBD}}$$

$$\iff \frac{SB' \cdot SO'}{2SB \cdot SO} + \frac{SO' \cdot SD'}{2SO \cdot SD} = \frac{SB' \cdot SD'}{SB \cdot SD}$$

$$\iff \frac{SB}{SB'} + \frac{SD}{SD'} = 2\frac{SO}{SO'}.$$

Tương tự $$\frac{SA}{SA'} + \frac{SC}{SC'} = 2\frac{SO}{SO'}$$. Do đó

$$\frac{SA}{SA'} + \frac{SC}{SC'} = \frac{SB}{SB'} + \frac{SD}{SD'}.$$

**Sử dụng phép chiếu song song.** Gọi $$A_1, B_1, C_1, D_1$$ tương ứng là hình chiếu của các điểm $$A, B, C, D$$ theo phương $$(A'B'C'D')$$ lên đường thẳng $$SO$$. Áp dụng tính chất phép chiếu ta có

$$\frac{SA}{SA'} = \frac{SA_1}{SO'}, \quad \frac{SC}{SC'} = \frac{SC_1}{SO'}, \quad \frac{SB}{SB'} = \frac{SB_1}{SO'}, \quad \frac{SD}{SD'} = \frac{SD_1}{SO'}.$$

Mặt khác $$\frac{OA_1}{OC_1} = \frac{OA}{OC} = 1$$ (do $$ABCD$$ là hình bình hành). Từ đó ta có

$$\frac{SA}{SA'} + \frac{SC}{SC'} = \frac{SA_1}{SO'} + \frac{SC_1}{SO'} = \frac{SA_1 + SC_1}{SO'} = \frac{2SO}{SO'}.$$

Tương tự

$$\frac{SB}{SB'} + \frac{SD}{SD'} = \frac{SB_1}{SO'} + \frac{SD_1}{SO'} = \frac{2SO}{SO'}.$$

Do đó

$$\frac{SA}{SA'} + \frac{SC}{SC'} = \frac{SB}{SB'} + \frac{SD}{SD'}.$$

*(Xem thêm Bài viết "Hãy trở về với không gian một chiều", tác giả Nguyễn Văn Lộc, Tuyển chọn theo chuyên đề Toán học và Tuổi trẻ quyển 1.)*

**Nhận xét.** Từ lời giải 1 ta suy ra $$\frac{SA}{SA'} + \frac{SC}{SC'} + \frac{SB}{SB'} + \frac{SD}{SD'} = 4\frac{SO}{SO'}$$ (**).

### 2.2. Khai thác bài toán và sáng tạo bài toán mới

#### 2.2.1. Hướng 1. Thay đáy hình bình hành bởi một tứ giác lồi bất kỳ

Kẻ tương tự cách 1 (ở đây $$O$$ không còn là trung điểm của $$BD$$). Theo định lý Thales ta có

$$\frac{SB}{SB'} = \frac{SE}{SO'} = \frac{SO - OE}{SO'}; \qquad \frac{SD}{SD'} = \frac{SF}{SO'} = \frac{SO + OF}{SO'}$$

và $$\frac{OE}{OF} = \frac{BO}{DO}$$. Mặt khác

$$\frac{BO}{DO} = \frac{BB''}{DD''} = \frac{S_{ABC}}{S_{ADC}}$$

(trong đó $$B'', D''$$ là hình chiếu của $$B, D$$ lên $$AC$$). Suy ra $$\frac{OE}{OF} = \frac{S_{ABC}}{S_{ADC}}$$ hay $$OE \cdot S_{ADC} = OF \cdot S_{ABC}$$. Từ đó, ta có

$$S_{ADC}\frac{SB}{SB'} + S_{ABC}\frac{SD}{SD'} = S_{ADC} \cdot \frac{SO - OE}{SO'} + S_{ABC} \cdot \frac{SO + OF}{SO'} = S_{ABCD} \cdot \frac{SO}{SO'}.$$

Tương tự ta có

$$S_{BCD}\frac{SA}{SA'} + S_{ABD}\frac{SC}{SC'} = S_{ABCD} \cdot \frac{SO}{SO'}.$$

Do đó ta có bài toán mở rộng sau:

**Bài toán 37.** Cho hình chóp $$S.ABCD$$ có đáy là tứ giác lồi. Một mặt phẳng $$(P)$$ lần lượt cắt các cạnh $$SA, SB, SC, SD$$ tại $$A', B', C', D'$$. Chứng minh rằng

$$S_{BCD}\frac{SA}{SA'} + S_{ABD}\frac{SC}{SC'} = S_{ADC}\frac{SB}{SB'} + S_{ABC}\frac{SD}{SD'}.$$

Một câu hỏi được đặt ra là "liệu có thể thay các diện tích của công thức trên bởi các đại lượng khác không?". Tương tự quá trình suy luận để tìm ra hệ thức mở rộng hơn, ta có

$$\frac{OE}{OF} = \frac{V_{SABC}}{V_{SADC}}$$

ta được

$$V_{SBCD}\frac{SA}{SA'} + V_{SABD}\frac{SC}{SC'} = V_{SADC}\frac{SB}{SB'} + V_{SABC}\frac{SD}{SD'},$$

$$\frac{OE}{OF} = \frac{h_2}{h_4} = \frac{h_2'}{h_4'}$$

trong đó

- $$h_1, h_3$$ tương ứng là khoảng cách từ $$A, C$$ đến $$BD$$ và $$h_2, h_4$$ tương ứng là khoảng cách từ $$B, D$$ đến $$AC$$;
- $$h_1', h_3'$$ tương ứng là khoảng cách từ $$A, C$$ đến $$(SBD)$$;
- $$h_2', h_4'$$ tương ứng là khoảng cách từ $$B, D$$ đến $$(SAC)$$.

Ta được

$$\frac{h_3}{h_1 + h_3}\frac{SA}{SA'} + \frac{h_1}{h_1 + h_3}\frac{SC}{SC'} = \frac{h_4}{h_2 + h_4}\frac{SB}{SB'} + \frac{h_2}{h_2 + h_4}\frac{SD}{SD'},$$

$$\frac{h_3'}{h_1' + h_3'}\frac{SA}{SA'} + \frac{h_1'}{h_1' + h_3'}\frac{SC}{SC'} = \frac{h_4'}{h_2' + h_4'}\frac{SB}{SB'} + \frac{h_2'}{h_2' + h_4'}\frac{SD}{SD'}.$$

Từ đẳng thức $$\frac{OE}{OF} = \frac{S_{ABO}}{S_{AOD}} = \frac{V_{SABO}}{V_{SAOD}}$$ ta được

$$\frac{S_{BOC}}{S_{ABC}}\frac{SA}{SA'} + \frac{S_{ABO}}{S_{ABC}}\frac{SC}{SC'} = \frac{S_{AOD}}{S_{ABD}}\frac{SB}{SB'} + \frac{S_{ABO}}{S_{ABD}}\frac{SD}{SD'}$$

và

$$\frac{V_{SBOC}}{V_{SABC}}\frac{SA}{SA'} + \frac{V_{SABO}}{V_{SABC}}\frac{SC}{SC'} = \frac{V_{SAOD}}{V_{SABD}}\frac{SB}{SB'} + \frac{V_{SABO}}{V_{SABD}}\frac{SD}{SD'}.$$

#### 2.2.2. Hướng 2: Thay đáy bởi đa giác bất kỳ

Từ lời giải 1 dễ dàng đề xuất bài toán mở rộng sau:

**Bài toán 38.** Cho đa giác đều $$A_1A_2\ldots A_{2n}$$ ($$n \ge 2$$) nằm trong mặt phẳng $$(P)$$. $$S$$ là một điểm nằm ngoài mặt $$(P)$$. Mặt phẳng $$(\alpha)$$ cắt các cạnh $$SA_1, SA_2, \ldots, SA_{2n}$$ lần lượt tại $$B_1, B_2, B_3, \ldots, B_{2n}$$. Chứng minh rằng

$$\frac{SA_1}{SB_1} + \frac{SA_{n+1}}{SB_{n+1}} = \frac{SA_2}{SB_2} + \frac{SA_{n+2}}{SB_{n+2}} = \cdots = \frac{SA_n}{SB_n} + \frac{SA_{2n}}{SB_{2n}}.$$

Ta trở lại bài toán xuất phát, điểm $$O$$ là tâm của hình bình hành $$ABCD$$. Theo tư duy biện chứng nếu ta nhìn dưới góc độ khác xem $$O$$ là trọng tâm của hệ bốn điểm $$A, B, C, D$$. Khi đó ta có thể đề xuất bài toán mở rộng của (**) như sau:

**Bài toán 39.** Cho đa giác lồi $$A_1A_2A_3\ldots A_n$$ ($$n \ge 2$$) (trường hợp $$n = 2$$ suy biến thành đoạn thẳng) nằm trong mặt phẳng $$(P)$$. $$S$$ là một điểm nằm ngoài mặt $$(P)$$. Mặt phẳng $$(\alpha)$$ cắt các cạnh $$SA_1, SA_2, \ldots, SA_n, SG_n$$ lần lượt tại các điểm $$B_1, B_2, B_3, \ldots, B_n, G_n'$$. Trong đó $$G_n$$ là trọng tâm của đa giác $$A_1A_2A_3\ldots A_n$$ ($$n \ge 2$$) (tức là thỏa mãn $$\overrightarrow{G_nA_1} + \overrightarrow{G_nA_2} + \cdots + \overrightarrow{G_nA_n} = \vec{0}$$). Chứng minh rằng:

$$\frac{SA_1}{SB_1} + \frac{SA_2}{SB_2} + \cdots + \frac{SA_n}{SB_n} = n\frac{SG_n}{SG_n'}.$$

**Chứng minh.** Gọi $$G_n$$ là trọng tâm đa giác $$A_1A_2A_3\ldots A_n$$ ($$n \ge 2$$), khi đó $$G_n, G_{n-1}, A_n$$ thẳng hàng và thỏa mãn

$$\overrightarrow{A_nG_n} = (n - 1)\overrightarrow{G_nG_{n-1}}.$$

Thật vậy, $$G_n$$ là trọng tâm đa giác $$A_1A_2A_3\ldots A_n$$ ($$n \ge 2$$) khi và chỉ khi

$$\overrightarrow{G_nA_1} + \overrightarrow{G_nA_2} + \cdots + \overrightarrow{G_nA_n} = \vec{0}$$

$$\iff \overrightarrow{A_nG_n} = (n - 1)\overrightarrow{G_nG_{n-1}} + \left(\overrightarrow{G_{n-1}A_1} + \overrightarrow{G_{n-1}A_2} + \cdots + \overrightarrow{G_{n-1}A_{n-1}}\right)$$

$$\iff \overrightarrow{A_nG_n} = (n - 1)\overrightarrow{G_nG_{n-1}}.$$

Trở lại bài toán, ta sẽ chứng minh bằng quy nạp.

Với $$n = 2$$ thì

$$\frac{SA_1}{SB_1} + \frac{SA_2}{SB_2} = 2\frac{SG_2}{SG_2'}$$

(đúng theo cách 1 của bài toán xuất phát).

Giả sử đẳng thức đúng với $$n = k$$ ta chứng minh nó đúng với $$n = k + 1$$. Theo giả thiết quy nạp ta có

$$\frac{SA_1}{SB_1} + \frac{SA_2}{SB_2} + \cdots + \frac{SA_k}{SB_k} = k\frac{SG_k}{SG_k'}$$

suy ra

$$\frac{SA_1}{SB_1} + \frac{SA_2}{SB_2} + \cdots + \frac{SA_{k+1}}{SB_{k+1}} = k\frac{SG_k}{SG_k'} + \frac{SA_{k+1}}{SB_{k+1}}.$$

Qua $$A_{k+1}, G_k$$ kẻ đường thẳng song song với $$B_{k+1}G_k'$$ cắt $$SG_{k+1}'$$ lần lượt tại $$E, F$$. Theo định lý Thales ta có

$$\frac{SA_{k+1}}{SB_{k+1}} = \frac{SE}{SG_{k+1}'}; \qquad \frac{SG_k}{SG_k'} = \frac{SF}{SG_{k+1}'}$$

$$\implies \frac{SA_1}{SB_1} + \frac{SA_2}{SB_2} + \cdots + \frac{SA_{k+1}}{SB_{k+1}} = \frac{SE}{SG_{k+1}'} + k\frac{SF}{SG_{k+1}'}.$$

Mặt khác theo nhận xét trên thì

$$\frac{EG_{k+1}}{G_{k+1}F} = \frac{A_{k+1}G_{k+1}}{G_{k+1}G_k} = k.$$

Do đó

$$\begin{aligned}
\frac{SA_1}{SB_1} + \frac{SA_2}{SB_2} + \cdots + \frac{SA_{k+1}}{SB_{k+1}} &= \frac{SG_{k+1} - EG_{k+1}}{SG_{k+1}'} + k\frac{SG_{k+1} + FG_{k+1}}{SG_{k+1}'} \\
&= \frac{SG_{k+1} - kFG_{k+1}}{SG_{k+1}'} + k\frac{SG_{k+1} + FG_{k+1}}{SG_{k+1}'} = (k + 1)\frac{SG_{k+1}}{SG_{k+1}'}.
\end{aligned}$$

Theo nguyên lý quy nạp suy ra điều cần chứng minh.

Đặc biệt hóa với $$n = 3$$ ta có:

**Bài toán 40.** Cho hình chóp $$S.ABC$$. Mặt phẳng $$(P)$$ lần lượt cắt các cạnh $$SA, SB, SC, SG$$ tại $$A', B', C', G'$$ trong đó $$G$$ là trọng tâm tam giác $$ABC$$. Chứng minh rằng

$$\frac{SA}{SA'} + \frac{SB}{SB'} + \frac{SC}{SC'} = 3\frac{SG}{SG'}.$$

### 2.3. Khai thác và sáng tạo các bài toán về cực trị

Với $$S.ABCD$$ là hình chóp đều cạnh bên bằng $$a$$ ta có

$$\frac{1}{SA'} + \frac{1}{SC'} = \frac{1}{SB'} + \frac{1}{SD'}.$$

Áp dụng bất đẳng thức AM-GM, Cauchy-Schwarz ta có

$$\sqrt{2\left(\frac{1}{SA'^2} + \frac{1}{SC'^2}\right)} \ge \frac{1}{SA'} + \frac{1}{SC'} = \frac{1}{SB'} + \frac{1}{SD'} \ge \frac{2}{\sqrt{SB' \cdot SD'}}.$$

Suy ra

$$\frac{1}{SA'^2} + \frac{1}{SC'^2} \ge \frac{2}{SB' \cdot SD'}, \qquad \frac{1}{SA'^2} + \frac{1}{SC'^2} \ge \frac{1}{2}\left(\frac{1}{SB'} + \frac{1}{SD'}\right)^2, \qquad \frac{1}{SA'} + \frac{1}{SC'} \ge \frac{2}{\sqrt{SB' \cdot SD'}}.$$

Với $$B', D'$$ là trung điểm của $$SB, SD$$ thì

$$\frac{SA}{SA'} + \frac{SC}{SC'} = 4 \iff \frac{1}{SA'} + \frac{1}{SC'} = \frac{4}{a}.$$

Kết hợp với các bất đẳng thức đại số:

- $$\frac{1}{x} + \frac{1}{y} \ge \frac{4}{x + y}$$ với $$x, y$$ là các số dương.
- $$\frac{a + b}{2a - b} + \frac{c + b}{2c - b} \ge 4$$ với $$a, b, c > 0$$ và $$\frac{1}{a} + \frac{1}{c} = \frac{2}{b}$$.

Ta được các bài toán:

**Bài toán 41.** Cho hình chóp đều $$S.ABCD$$ cạnh bên bằng $$a$$. Gọi $$B', D'$$ lần lượt là trung điểm của $$SB, SD$$. Mặt phẳng $$(P)$$ đi qua $$B', D'$$ và lần lượt cắt các cạnh $$SA, SC$$ tại $$A', C'$$. Tìm giá trị nhỏ nhất của các biểu thức sau:

1. $$P = SA' + SC'$$.
2. $$Q = \frac{2SA' + a}{4SA' - a} + \frac{2SC' + a}{4SC' - a}$$.

Với $$G'$$ là trọng tâm tứ diện $$SABC$$ khi đó $$\frac{SG}{SG'} = \frac{4}{3}$$ nên

$$\frac{SA}{SA'} + \frac{SB}{SB'} + \frac{SC}{SC'} = 4.$$

Áp dụng bất đẳng thức AM-GM, ta có

$$4 = \frac{SA}{SA'} + \frac{SB}{SB'} + \frac{SC}{SC'} \ge 3\sqrt[3]{\frac{SA}{SA'}\frac{SB}{SB'}\frac{SC}{SC'}} = 3\sqrt[3]{\frac{V}{V'}} \implies V' \ge \frac{27}{64}V.$$

Mặt khác đặt $$V = V_{SABC}$$, $$V' = V_{SA'B'C'}$$ ta có

$$V_{AA'B'C'} + V_{BA'B'C'} + V_{CA'B'C'} = V_{SA'B'C'}\left(\frac{AA'}{SA'} + \frac{BB'}{SB'} + \frac{CC'}{SC'}\right) = V_{SA'B'C'}\left(\frac{SA}{SA'} + \frac{SB}{SB'} + \frac{SC}{SC'} - 3\right) = V_{SA'B'C'}.$$

Ta đặt ra bài toán:

**Bài toán 42.** Cho hình chóp $$S.ABC$$ có thể tích là $$V$$. Mặt phẳng $$(P)$$ di động luôn đi qua trọng tâm $$G$$ của hình chóp lần lượt cắt các cạnh $$SA, SB, SC, SG$$ tại $$A', B', C', G'$$. Tìm giá trị nhỏ nhất của:

1. Thể tích hình chóp $$V_{SA'B'C'}$$.
2. Biểu thức $$P = V_{AA'B'C'} + V_{BA'B'C'} + V_{CA'B'C'}$$.

*(Bài T10/301 tạp chí TH & TT năm 2002.)*

Với $$SA = a, SB = b, SC = c$$ thì ta có

$$\frac{a}{SA'} + \frac{b}{SB'} + \frac{c}{SC'} = 4.$$

Áp dụng bất đẳng thức Cauchy-Schwarz, ta có

$$16 = \left(a\sqrt{\alpha} \cdot \frac{1}{\sqrt{\alpha}SA'} + b\sqrt{\beta} \cdot \frac{1}{\sqrt{\beta}SB'} + c\sqrt{\gamma} \cdot \frac{1}{\sqrt{\gamma}SC'}\right)^2 \le \left(\alpha a^2 + \beta b^2 + \gamma c^2\right)\left(\frac{1}{\alpha SA'^2} + \frac{1}{\beta SB'^2} + \frac{1}{\gamma SC'^2}\right).$$

Và áp dụng bất đẳng thức $$(a + b + c)^2 \ge 3(ab + bc + ca)$$ ta có

$$16 = \left(\frac{a}{SA'} + \frac{b}{SB'} + \frac{c}{SC'}\right)^2 \ge 3\left(\frac{ab}{SA' \cdot SB'} + \frac{bc}{SB' \cdot SC'} + \frac{ca}{SC' \cdot SA'}\right).$$

Từ đó ta đặt ra bài toán:

**Bài toán 43.** Cho hình chóp $$S.ABC$$ với $$SA = a, SB = b, SC = c$$. Mặt phẳng $$(P)$$ di động luôn đi qua trọng tâm $$G$$ của hình chóp lần lượt cắt các cạnh $$SA, SB, SC, SG$$ tại $$A', B', C', G'$$.

1. Tìm giá trị nhỏ nhất của biểu thức $$\frac{1}{\alpha SA'^2} + \frac{1}{\beta SB'^2} + \frac{1}{\gamma SC'^2}$$ với $$\alpha, \beta, \gamma$$ là số thực dương.
2. Tìm giá trị lớn nhất của $$\frac{ab}{SA' \cdot SB'} + \frac{bc}{SB' \cdot SC'} + \frac{ca}{SC' \cdot SA'}$$.

**Nhận xét.** Trường hợp khi $$\alpha = \beta = \gamma = 1$$ ở câu 1 ta được bài toán T10 số 278 tạp chí Toán học Tuổi trẻ, khi $$a = b = c$$ ở câu 2 ta được bài toán T10 số 288 tạp chí Toán học Tuổi trẻ.

#### 2.3.1. Kết hợp với các bài toán bất đẳng thức đại số

Ta có

$$\frac{1}{2x + y + z} + \frac{1}{x + 2y + z} + \frac{1}{x + y + 2z} \le 1$$

với $$x, y, z$$ là số dương thỏa mãn đẳng thức $$\frac{1}{x} + \frac{1}{y} + \frac{1}{z} = 4$$. Và đặc biệt hóa cho $$a = b = c = 1$$ ta có bài toán:

**Bài toán 44.** Cho hình chóp $$S.ABC$$ với $$SA = SB = SC = 1$$. Mặt phẳng $$(P)$$ di động luôn đi qua trọng tâm $$G$$ của hình chóp lần lượt cắt các cạnh $$SA, SB, SC, SG$$ tại $$A', B', C', G'$$. Tìm giá trị lớn nhất của

$$\frac{1}{2SA' + SB' + SC'} + \frac{1}{SA' + 2SB' + SC'} + \frac{1}{SA' + SB' + 2SC'}.$$

Với các bất đẳng thức

$$\frac{\sqrt{y^2 + 2x^2}}{xy} + \frac{\sqrt{z^2 + 2y^2}}{yz} + \frac{\sqrt{x^2 + 2z^2}}{zx} \ge 3\sqrt{3}$$

với $$x, y, z$$ là số dương thỏa mãn đẳng thức $$\frac{1}{x} + \frac{1}{y} + \frac{1}{z} = 1$$, và

$$(x + 1)(y + 1)(z + 1) \ge 64$$

với $$x, y, z$$ là số dương thỏa mãn đẳng thức $$\frac{1}{x} + \frac{1}{y} + \frac{1}{z} = 1$$. Ta được bài toán:

**Bài toán 45.** Cho hình chóp $$S.ABC$$ với $$SA = SB = SC = 4$$. Mặt phẳng $$(P)$$ di động luôn đi qua trọng tâm $$G$$ của hình chóp lần lượt cắt các cạnh $$SA, SB, SC, SG$$ tại $$A', B', C'$$. Tìm giá trị nhỏ nhất của biểu thức:

1. $$(SA' + 1)(SB' + 1)(SC' + 1)$$.
2. $$\frac{\sqrt{SB'^2 + 2SA'^2}}{SA' \cdot SB'} + \frac{\sqrt{SC'^2 + 2SB'^2}}{SC' \cdot SB'} + \frac{\sqrt{SA'^2 + 2SC'^2}}{SA' \cdot SC'}$$.

### 2.4. Khai thác và sáng tạo bài toán tỉ số

Cho $$A' \equiv A$$ và $$C'$$ là trung điểm của $$SC$$ ta được:

**Bài toán 46.** Cho hình chóp $$S.ABCD$$ có đáy là hình bình hành. Gọi $$C'$$ là trung điểm của $$SC$$. Mặt phẳng $$(P)$$ qua $$AC'$$ và cắt cạnh $$SB, SD$$ lần lượt tại $$B', D'$$. Chứng minh rằng

$$\frac{SB}{SB'} + \frac{SD}{SD'} = 3.$$

*(Bộ đề thi đại học 1996.)*

Cho $$A' \equiv A$$ và $$B', C'$$ lần lượt là trung điểm của $$SB, SC$$. Ta có bài toán:

**Bài toán 47.** Cho hình chóp $$S.ABCD$$ có đáy là hình bình hành. Một mặt phẳng $$(P)$$ qua $$A, M, N$$ cắt cạnh $$SD$$ tại $$K$$, trong đó $$M, N$$ tương ứng là trung điểm của $$SB, SC$$. Tính $$\frac{SD}{SK}$$, $$\frac{SO}{SO'}$$ (với $$O$$ là tâm hình bình hành, $$O' = SO \cap (P)$$).

Cho $$A' \equiv A$$ và $$B'$$ là điểm nằm trên cạnh $$SB$$ thỏa mãn $$SB = 3SB'$$. Ta có bài toán:

**Bài toán 48.** Cho hình chóp $$S.ABCD$$ có đáy là hình bình hành. Xét một mặt phẳng $$(P)$$ qua $$A, M$$ cắt cạnh $$SC, SD$$ tương ứng tại $$N, K$$, trong đó $$M$$ là điểm nằm trên cạnh $$SB$$ thỏa mãn $$SB = 3SM$$. Tính $$\frac{SC}{SN} - \frac{SD}{SK}$$.

Cho mặt phẳng đi qua trọng tâm $$G$$ và trung điểm $$C'$$ của $$SC$$ ta được bài toán:

**Bài toán 49.** Cho hình chóp $$S.ABC$$. Mặt phẳng $$(P)$$ đi qua trung điểm $$C'$$ của $$SC$$ và trọng tâm $$G$$ của tứ diện cắt $$SA, SB$$ lần lượt tại $$A', B'$$. Chứng minh rằng $$\frac{SA}{SA'} + \frac{SB}{SB'} = 2$$.

### 2.5. Khai thác và sáng tạo các bài toán chứng minh

Từ $$G'$$ là trọng tâm tứ diện $$SABC$$ với $$SA = a, SB = b, SC = c$$ thì ta có

$$\frac{a}{SA'} + \frac{b}{SB'} + \frac{c}{SC'} = 4.$$

Ngược lại nếu mặt phẳng $$(P)$$ tạo ra hệ thức trên thì có đặc điểm gì? Trả lời câu hỏi này ta có bài toán sau đây:

**Bài toán 50.** Cho tứ diện $$SABC$$ với $$SA = a, SB = b, SC = c$$. Các điểm $$A', B', C'$$ thay đổi lần lượt nằm trên các cạnh $$SA, SB, SC$$ thỏa mãn

$$\frac{a}{SA'} + \frac{b}{SB'} + \frac{c}{SC'} = 4.$$

Chứng minh rằng mặt phẳng $$(P)$$ xác định bởi ba điểm $$A', B', C'$$ đi qua điểm cố định. Xác định điểm đó.

**Hướng dẫn giải.** Gọi $$G$$ là trọng tâm tam giác $$ABC$$, đặt $$G' = SG \cap (P)$$. Khi đó, ta có

$$\frac{SA}{SA'} + \frac{SB}{SB'} + \frac{SC}{SC'} = 3\frac{SG}{SG'},$$

kết hợp với giả thiết suy ra

$$3\frac{SG}{SG'} = 4 \iff \frac{SG}{SG'} = \frac{4}{3}.$$

Vì $$S, G$$ cố định nên $$G'$$ cố định, do đó mặt phẳng $$(P)$$ đi qua điểm $$G'$$ và nó chính là trọng tâm tứ diện.

Một cách tương tự, ta có các bài toán sau:

1. Cho tứ diện $$SABC$$. Các điểm $$A', B', G'$$ thay đổi lần lượt nằm trên các cạnh $$SA, SB, SG$$ thỏa mãn $$\frac{SA}{SA'} + \frac{SB}{SB'} - 3\frac{SG}{SG'} = k$$ ($$k \ge 1$$). Chứng minh rằng mặt phẳng $$(P)$$ xác định bởi ba điểm $$A', B', G'$$ đi qua điểm cố định, trong đó $$G$$ là trọng tâm tam giác $$ABC$$.
2. Cho hình chóp $$S.ABCD$$ có đáy là hình bình hành. Gọi $$A', B', C'$$ là các điểm thay đổi nằm trên các cạnh $$SA, SB, SC$$ thỏa mãn $$\frac{SA}{SA'} + \frac{SC}{SC'} - \frac{SB}{SB'} = k$$ ($$k \ge 1$$). Chứng minh rằng mặt phẳng $$(P)$$ xác định bởi ba điểm $$A', B', C'$$ đi qua điểm cố định.

## 3. Kết luận

Như vậy nếu giáo viên quan tâm việc khai thác khái niệm, bài tập trong sách giáo khoa và sách bài tập và cài đặt hợp lý trong quá trình giảng dạy của mình thì sẽ góp phần đổi mới phương pháp dạy, giúp học sinh "độc lập, chủ động và sáng tạo" trong học tập.

Hướng mở rộng đề tài là việc khai thác và sáng tạo bài toán mới từ định lý, quy tắc, phương pháp và còn nhiều khái niệm, bài tập toán có tiềm năng phát triển nữa. Đề tài này đã được bản thân tác giả và các đồng nghiệp cùng đơn vị thí điểm trên các em có học lực từ khá trở lên. Kết quả thu được rất khả quan, các em học tập một cách say mê hứng thú. Một số em đã đạt được những thành tích tốt qua những đợt thi học sinh giỏi vừa qua. Dù đã cẩn thận và chuyên tâm nghiên cứu, nhưng vì thời gian hoàn thiện sáng kiến có hạn nên không tránh khỏi sai sót. Rất mong đồng nghiệp quan tâm và đóng góp ý kiến để đề tài được tốt hơn và ứng dụng trong thực tiễn dạy học đạt hiệu quả cao nhất.

## Tài liệu

1. Văn Như Cương, Nguyễn Mộng Hy, *Sách giáo khoa, sách bài tập (cơ bản và nâng cao)*.
2. Nguyễn Minh Hà (chủ biên), Nguyễn Xuân Bình, *Bài tập nâng cao và một số chuyên đề hình học 10*.
3. *Tạp chí Toán học và Tuổi trẻ*.
4. *Tuyển tập 200 bài thi vô địch toán (Hình học không gian)*.
5. Đào Tam, *Hình học sơ cấp*.
