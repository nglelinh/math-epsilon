---
layout: epsilon_article
issue_slug: "so-13"
slug: "11-hai-diem-brocard"
section: "Hình học"
title: "Hai điểm Brocard"
author: "Ngô Quang Dương"
pages: "123–138"
year: 2017
lang: vi
permalink: /epsilon/so-13/hai-diem-brocard/
---

**Tác giả:** Ngô Quang Dương (Đại học Khoa học Tự nhiên — Đại học Quốc gia Hà Nội)

**Tóm tắt:** Bài viết này đề cập và chứng minh các tính chất kinh điển của hai điểm Brocard.

---

## 1. Mở đầu

### 1.1. Trang bị kiến thức

Xuyên suốt bài viết, ta sử dụng các kí hiệu $$a, b, c$$ cho độ dài của $$BC, CA, AB$$ và $$S_{ABC}$$ là diện tích tam giác $$ABC$$.

Bên cạnh việc sử dụng các công cụ hình học thuần túy, bài viết còn kết hợp sử dụng hệ tọa độ tỉ cự trong tam giác.

**Định nghĩa 1.** Trong mặt phẳng của $$\triangle ABC$$, cho một điểm $$P$$, khi đó luôn tồn tại ba số thực $$\alpha, \beta, \gamma$$ không đồng thời bằng $$0$$ sao cho:

$$\alpha\overrightarrow{PA} + \beta\overrightarrow{PB} + \gamma\overrightarrow{PC} = \vec{0}.$$

Bộ ba số $$(\alpha : \beta : \gamma)$$ như vậy được gọi là tọa độ tỉ cự của $$P$$ với $$\triangle ABC$$. Hơn nữa $$(k\alpha : k\beta : k\gamma)$$ với $$k \neq 0$$ cũng là tọa độ tỉ cự của $$P$$. Ta kí hiệu $$P = (\alpha : \beta : \gamma)$$.

Về tọa độ tỉ cự, chúng ta có những công thức cơ bản sau:

**Mệnh đề 1 (Jacobi, Lagrange).** Nếu $$P = (x : y : z)$$ thì với $$M$$ bất kì, ta có:

1. $$(x + y + z)\overrightarrow{MP} = x\overrightarrow{MA} + y\overrightarrow{MB} + z\overrightarrow{MC}$$
2. $$(x + y + z)MP^2 = xMA^2 + yMB^2 + zMC^2 - (xPA^2 + yPB^2 + zPC^2)$$
3. $$xPA^2 + yPB^2 + zPC^2 = \frac{a^2 yz + b^2 zx + c^2 xy}{x + y + z}$$

Việc đưa ra hệ tọa độ tỉ cự không chỉ để kí hiệu cho gọn mà còn để thiết lập phương trình các đường. Cụ thể trong bài viết này, ta sẽ dùng đến phương trình đường tròn trong hệ tọa độ tỉ cự (tham khảo [3]).

**Mệnh đề 2.** Trong mặt phẳng tam giác $$ABC$$, cho điểm $$P = (x : y : z)$$ và đường tròn $$(K, r)$$. Khi đó:

$$P_{P/(K)} = \frac{xP_{A/(K)} + yP_{B/(K)} + zP_{C/(K)}}{x + y + z} - \frac{a^2 yz + b^2 zx + c^2 xy}{(x + y + z)^2},$$

trong đó kí hiệu $$P_{P/(K)}$$ là phương tích của $$P$$ với đường tròn $$(K, r)$$.

**Chứng minh.** Vì $$P = (x : y : z)$$ nên áp dụng công thức Jacobi ta được:

$$xKA^2 + yKB^2 + zKC^2 = xPA^2 + yPB^2 + zPC^2 + (x + y + z)KP^2.$$

Theo công thức Lagrange về tâm tỉ cự thì $$xPA^2 + yPB^2 + zPC^2 = \frac{a^2 yz + b^2 zx + c^2 xy}{x + y + z}$$, sau đó trừ hai vế của đẳng thức trên một lượng bằng $$(x + y + z)r^2$$ dẫn đến:

$$(x + y + z)(KP^2 - r^2) = x(KA^2 - r^2) + y(KB^2 - r^2) + z(KC^2 - r^2) - \frac{a^2 yz + b^2 zx + c^2 xy}{x + y + z}.$$

Đó cũng chính là điều phải chứng minh.

Từ định lý trên, cùng với nhận xét $$P$$ thuộc đường tròn $$(K, r)$$ khi và chỉ khi phương tích của $$P$$ với $$(K, r)$$ bằng không, đưa ta đến phương trình chính tắc của đường tròn $$(K, r)$$ trong hệ tọa độ tỉ cự:

$$(xP_{A/(K)} + yP_{B/(K)} + zP_{C/(K)})(x + y + z) - (a^2 yz + b^2 zx + c^2 xy) = 0.$$

### 1.2. Định nghĩa

**Định nghĩa 2.** Cho $$\triangle ABC$$. Đường tròn qua $$A$$, tiếp xúc $$BC$$ tại $$B$$ cắt đường tròn qua $$B$$, tiếp xúc $$CA$$ tại $$C$$ (và đường tròn qua $$C$$, tiếp xúc $$AB$$ tại $$A$$) tại $$\Omega_1$$. Tương tự, đường tròn qua $$A$$, tiếp xúc $$BC$$ tại $$C$$ cắt đường tròn qua $$C$$, tiếp xúc $$AB$$ tại $$B$$ (và đường tròn qua $$B$$, tiếp xúc $$CA$$ tại $$A$$) tại $$\Omega_2$$.

$$\Omega_1$$ và $$\Omega_2$$ lần lượt được gọi là **điểm Brocard thứ nhất** và **thứ hai** của $$\triangle ABC$$.

![Hai điểm Brocard và đường tròn Brocard](/public/epsilon/so-13/figures/fig11-1.svg)

Từ định nghĩa, cùng với tính chất góc nội tiếp và góc tạo bởi tia tiếp tuyến và dây cung cùng chắn một cung thì bằng nhau, ta suy ra:

$$\angle\Omega_1 BC = \angle\Omega_1 CA = \angle\Omega_1 AB = \omega_1, \qquad \angle\Omega_2 CB = \angle\Omega_2 AC = \angle\Omega_2 BA = \omega_2.$$

Hơn thế nữa, ta còn có $$\omega_1 = \omega_2$$. Nhớ lại công thức tính $$\cot A$$ của $$\triangle ABC$$ là $$\cot A = \frac{AB^2 + AC^2 - BC^2}{4S_{ABC}}$$, áp dụng cho ba tam giác $$\Omega_1 BC, \Omega_1 CA, \Omega_1 AB$$, ta được:

$$\cot\omega_1 = \frac{BC^2 + B\Omega_1^2 - C\Omega_1^2}{4S_{\Omega_1 BC}} = \frac{CA^2 + C\Omega_1^2 - A\Omega_1^2}{4S_{\Omega_1 CA}} = \frac{AB^2 + A\Omega_1^2 - B\Omega_1^2}{4S_{\Omega_1 AB}}.$$

Theo tính chất dãy tỉ số bằng nhau:

$$\cot\omega_1 = \frac{BC^2 + CA^2 + AB^2}{4S_{ABC}}.$$

Do tính tương tự, ta cũng có $$\cot\omega_2 = \frac{BC^2 + CA^2 + AB^2}{4S_{ABC}}$$, kéo theo $$\omega_1 = \omega_2$$, lại suy ra rằng hai điểm Brocard là hai điểm đẳng giác. Từ giờ ta đặt chung hai góc này là $$\omega$$, gọi là **góc Brocard**. Đẳng thức $$\cot\omega = \frac{BC^2 + CA^2 + AB^2}{4S_{ABC}}$$ trực tiếp dẫn đến bất đẳng thức $$\omega \le \frac{\pi}{6}$$, dấu bằng xảy ra khi và chỉ khi tam giác $$ABC$$ đều (từ bất đẳng thức $$BC^2 + CA^2 + AB^2 \ge 4\sqrt{3}S_{ABC}$$).

Điểm Brocard, góc Brocard được đặt tên theo nhà khí tượng học, nhà hình học người Pháp Henri Brocard (1845–1912). Ông được biết đến nhiều nhất qua hai điểm Brocard — hai điểm đặc biệt trong tam giác có nhiều tính chất đẹp đẽ, làm ra đời một nhánh của hình học tam giác là hình học Brocard.

---

## 2. Các tính chất kinh điển

### 2.1. Tọa độ

Trong tam giác, trọng tâm $$G$$ có tọa độ tỉ cự $$(1 : 1 : 1)$$, tức là $$\overrightarrow{GA} + \overrightarrow{GB} + \overrightarrow{GC} = \vec{0}$$. Điểm Lemoine $$K$$ — đẳng giác của trọng tâm — có tọa độ là $$(a^2 : b^2 : c^2)$$; trực tâm có tọa độ $$(\tan A : \tan B : \tan C)$$. Bây giờ chúng ta sẽ tìm tọa độ tỉ cự của hai điểm Brocard.

Chú ý rằng nếu $$P$$ là điểm thuộc miền trong của $$\triangle ABC$$ thì tọa độ tỉ cự của $$P$$ là $$(S_{PBC} : S_{PCA} : S_{PAB})$$. Ta tính:

$$\frac{S_{\Omega_1 CA}}{S_{\Omega_1 AB}} = \frac{A\Omega_1 \cdot AC \sin\angle\Omega_1 AC}{A\Omega_1 \cdot AB \sin\angle\Omega_1 AB} = \frac{AC\sin(A - \omega)}{AB\sin\omega} = \frac{b}{c} \cdot \frac{\sin A\cos\omega - \cos A\sin\omega}{\sin\omega}$$

$$= \frac{b}{c}(\sin A\cot\omega - \cos A) = \frac{b}{c}\left(\frac{a(a^2 + b^2 + c^2)}{2R \cdot 4S_{ABC}} - \frac{b^2 + c^2 - a^2}{2bc}\right) = \frac{b}{c} \cdot \frac{(a^2 + b^2 + c^2) - (b^2 + c^2 - a^2)}{2bc} = \frac{a^2}{c^2}.$$

Tương tự, ta chỉ ra được $$\frac{S_{\Omega_1 BC}}{S_{\Omega_1 CA}} = \frac{c^2}{b^2}$$. Do đó ta kết luận tọa độ của điểm Brocard thứ nhất và thứ hai:

$$\Omega_1 = \left(\frac{1}{b^2} : \frac{1}{c^2} : \frac{1}{a^2}\right), \qquad \Omega_2 = \left(\frac{1}{c^2} : \frac{1}{a^2} : \frac{1}{b^2}\right).$$

Từ tọa độ tỉ cự của hai điểm Brocard, trọng tâm, điểm Lemoine mà ta thu được sáu bộ ba đường đồng quy kì lạ:

$$(A\Omega_1, BK, CG), \quad (A\Omega_2, BG, CK), \quad (AG, B\Omega_1, CK),$$

$$(AK, B\Omega_2, CG), \quad (AK, BG, C\Omega_1), \quad (AG, BK, C\Omega_2).$$

Từng cặp trong ba cặp điểm đồng quy đó liên hợp đẳng giác. Cụ thể hơn, tọa độ của chúng lần lượt là:

$$A_1 = (a^2 : a^2 : c^2), \quad A_2 = (a^2 : b^2 : a^2), \quad B_1 = (a^2 : b^2 : b^2),$$

$$B_2 = (b^2 : b^2 : c^2), \quad C_1 = (c^2 : b^2 : c^2), \quad C_2 = (a^2 : c^2 : c^2).$$

Ngoài ra ta còn có thể chứng minh được $$A_1 A_2, B_1 B_2, C_1 C_2$$ đồng quy tại trung điểm $$\Omega$$ của $$\Omega_1 \Omega_2$$. Từ tọa độ tỉ cự của $$A_1, A_2$$:

$$a^2\overrightarrow{\Omega A} + a^2\overrightarrow{\Omega B} + c^2\overrightarrow{\Omega C} = (2a^2 + c^2)\overrightarrow{\Omega A_1}, \qquad a^2\overrightarrow{\Omega A} + b^2\overrightarrow{\Omega B} + a^2\overrightarrow{\Omega C} = (2a^2 + b^2)\overrightarrow{\Omega A_2}.$$

Sử dụng tọa độ của hai điểm Brocard:

$$c^2 a^2\overrightarrow{\Omega_1 A} + a^2 b^2\overrightarrow{\Omega_1 B} + b^2 c^2\overrightarrow{\Omega_1 C} = \vec{0}, \qquad a^2 b^2\overrightarrow{\Omega_2 A} + b^2 c^2\overrightarrow{\Omega_2 B} + c^2 a^2\overrightarrow{\Omega_2 C} = \vec{0}.$$

Cộng vế theo vế suy ra:

$$a^2(b^2 + c^2)(\overrightarrow{\Omega_1 A} + \overrightarrow{\Omega_2 A}) + b^2(c^2 + a^2)(\overrightarrow{\Omega_1 B} + \overrightarrow{\Omega_2 B}) + c^2(a^2 + b^2)(\overrightarrow{\Omega_1 C} + \overrightarrow{\Omega_2 C}) = \vec{0}$$

$$\Leftrightarrow a^2(b^2 + c^2)\overrightarrow{\Omega A} + b^2(c^2 + a^2)\overrightarrow{\Omega B} + c^2(a^2 + b^2)\overrightarrow{\Omega C} = \vec{0}$$

$$\Leftrightarrow b^2(a^2\overrightarrow{\Omega A} + a^2\overrightarrow{\Omega B} + c^2\overrightarrow{\Omega C}) + c^2(a^2\overrightarrow{\Omega A} + b^2\overrightarrow{\Omega B} + a^2\overrightarrow{\Omega C}) = \vec{0}$$

$$\Leftrightarrow b^2(2a^2 + c^2)\overrightarrow{\Omega A_1} + c^2(2a^2 + b^2)\overrightarrow{\Omega A_2} = \vec{0}.$$

Đẳng thức cuối chứng tỏ rằng $$A_1, A_2, \Omega$$ thẳng hàng.

### 2.2. Đối xứng sánh đôi

Từ định nghĩa của hai điểm Brocard, cùng với biểu thức tọa độ, ta thấy rằng chúng hoán vị vòng quanh; sự hoán vị của hai điểm ngược nhau nhưng khi đi cùng nhau lại làm nên tính đối xứng.

**Định lý 1.** Nếu $$\triangle D_1 E_1 F_1$$ và $$\triangle D_2 E_2 F_2$$ là tam giác pedal của $$\Omega_1$$ và $$\Omega_2$$ với $$\triangle ABC$$ thì $$\triangle F_1 D_1 E_1 = \triangle E_2 F_2 D_2$$ và đồng dạng với $$\triangle ABC$$.

**Chứng minh.** Từ việc $$\angle\Omega_1 AB = \angle\Omega_1 BC = \angle\Omega_1 CA = \angle\Omega_2 BC = \angle\Omega_2 AC = \angle\Omega_2 CB = \omega$$ và tổng ba góc trong tam giác bằng $$180^\circ$$, ta có:

$$\begin{cases} \angle C\Omega_1 A = \angle A\Omega_2 B = 180^\circ - \angle A \\ \angle A\Omega_1 B = \angle B\Omega_2 C = 180^\circ - \angle B \\ \angle B\Omega_1 C = \angle C\Omega_2 A = 180^\circ - \angle C \end{cases}$$

Bởi $$\Omega_1$$ và $$\Omega_2$$ đẳng giác nên $$A\Omega_1, B\Omega_1, C\Omega_1$$ lần lượt vuông góc với $$E_2 F_2, F_2 D_2, D_2 E_2$$ và $$A\Omega_2, B\Omega_2, C\Omega_2$$ lần lượt vuông góc với $$E_1 F_1, F_1 D_1, D_1 E_1$$. Dẫn đến:

$$\begin{cases} \angle F_1 D_1 E_1 = \angle E_2 F_2 D_2 = 180^\circ - (180^\circ - \angle B) = \angle B \\ \angle D_1 E_1 F_1 = \angle F_2 D_2 E_2 = 180^\circ - (180^\circ - \angle C) = \angle C \\ \angle E_1 F_1 D_1 = \angle D_2 E_2 F_2 = 180^\circ - (180^\circ - \angle A) = \angle A \end{cases}$$

Do đó $$\triangle F_1 D_1 E_1$$, $$\triangle E_2 F_2 D_2$$ và $$\triangle ABC$$ đồng dạng. Mà $$\triangle F_1 D_1 E_1$$ và $$\triangle E_2 D_2 F_2$$ cùng nội tiếp một đường tròn (tính chất của hai điểm đẳng giác), kết hợp hai điều trên ta suy ra $$\triangle F_1 D_1 E_1 = \triangle E_2 F_2 D_2$$.

Với nhận xét tam giác pedal và tam giác circumcevian đồng dạng, ta thu được các hệ quả sau:

**Hệ quả 2.** $$A\Omega_1, B\Omega_1, C\Omega_1$$ cắt $$(ABC)$$ tại $$X_1, Y_1, Z_1$$; $$A\Omega_2, B\Omega_2, C\Omega_2$$ cắt $$(ABC)$$ tại $$X_2, Y_2, Z_2$$ thì $$\triangle Z_1 X_1 Y_1 = \triangle Y_2 Z_2 X_2 = \triangle ABC$$.

**Hệ quả 3.** $$O\Omega_1 = O\Omega_2$$.

**Chứng minh.** $$\triangle F_1 D_1 E_1 = \triangle E_2 F_2 D_2$$ nên chúng có diện tích bằng nhau. Theo công thức Euler về tam giác pedal thì:

$$S_{D_1 E_1 F_1} = \frac{R^2 - O\Omega_1^2}{4R^2} \cdot S_{ABC}, \qquad S_{D_2 E_2 F_2} = \frac{R^2 - O\Omega_2^2}{4R^2} \cdot S_{ABC},$$

suy ra $$O\Omega_1 = O\Omega_2$$.

**Định lý 4 (Các cặp bằng nhau khác).**
1. Tam giác cevian của hai điểm Brocard có diện tích bằng nhau.
2. Tam giác antipedal của hai điểm Brocard bằng nhau.
3. Tam giác anticevian của hai điểm Brocard có bán kính đường tròn ngoại tiếp bằng nhau.

Trong 3 ý trên, ý thứ 3 là một bài toán mở (chưa có chứng minh thuần túy hình học). Ở đây chỉ nêu ra chứng minh cho hai ý đầu tiên.

**Chứng minh.**
*Bổ đề 5.* $$P$$ nằm trong $$\triangle ABC$$ và có tọa độ $$(x : y : z)$$, $$\triangle DEF$$ là tam giác cevian của $$P$$ với $$\triangle ABC$$, khi đó:

$$S_{DEF} = \frac{2xyz}{(y + z)(z + x)(x + y)} \cdot S_{ABC}.$$

*Chứng minh bổ đề.* Ta có $$\frac{AF}{AB} = \frac{y}{x + y}$$ và $$\frac{AE}{AC} = \frac{z}{x + z}$$ nên $$\frac{S_{AEF}}{S_{ABC}} = \frac{yz(y + z)}{(y + z)(z + x)(x + y)}$$. Tương tự tính được $$\frac{S_{BFD}}{S_{ABC}}$$ và $$\frac{S_{CDE}}{S_{ABC}}$$, suy ra:

$$\frac{S_{DEF}}{S_{ABC}} = 1 - \frac{yz(y + z) + zx(z + x) + xy(x + y)}{(y + z)(z + x)(x + y)} = \frac{2xyz}{(y + z)(z + x)(x + y)}.$$

Áp dụng Bổ đề 5 cho tọa độ của hai điểm Brocard, ta tính được diện tích của hai tam giác cevian của chúng đều bằng:

$$\frac{2a^2 b^2 c^2}{(b^2 + c^2)(c^2 + a^2)(a^2 + b^2)} \cdot S_{ABC}.$$

*Bổ đề 6 (Định lý Peletier).* $$A_1, B_1, C_1$$ thuộc các đường thẳng $$BC, CA, AB$$. $$A_2, B_2, C_2$$ thỏa mãn $$B_2 C_2, C_2 A_2, A_2 B_2$$ lần lượt song song với $$B_1 C_1, C_1 A_1, A_1 B_1$$ thì $$S_{ABC}^2 = S_{A_1 B_1 C_1} \cdot S_{A_2 B_2 C_2}$$.

Quay trở lại bài toán, kí hiệu $$\triangle D_1 E_1 F_1, \triangle D_2 E_2 F_2$$ là tam giác pedal của $$\Omega_1, \Omega_2$$; $$\triangle D_1' E_1' F_1', \triangle D_2' E_2' F_2'$$ là tam giác antipedal của $$\Omega_1, \Omega_2$$. Chú ý rằng $$E_1' F_1', F_1' D_1', D_1' E_1', E_2' F_2', F_2' D_2', D_2' E_2'$$ lần lượt song song với $$E_2 F_2, F_2 D_2, D_2 E_2, E_1 F_1, F_1 D_1, D_1 E_1$$. Theo định lý Peletier:

$$S_{D_1' E_1' F_1'} = S_{D_2' E_2' F_2'} = \frac{S_{ABC}^2}{S_{D_1 E_1 F_1}} = \frac{S_{ABC}^2}{S_{D_2 E_2 F_2}}.$$

Hơn nữa $$\triangle E_1' F_1' D_1' \sim \triangle F_2' D_2' E_2' \sim \triangle ABC$$ nên $$\triangle E_1' F_1' D_1' = \triangle F_2' D_2' E_2'$$.

### 2.3. Hai tam giác Brocard, đường tròn Brocard

**Định nghĩa 3.** $$B\Omega_1$$ cắt $$C\Omega_2$$ tại $$\Omega_{1a}$$, $$C\Omega_1$$ cắt $$A\Omega_2$$ tại $$\Omega_{1b}$$, $$A\Omega_1$$ cắt $$B\Omega_2$$ tại $$\Omega_{1c}$$. $$(\Omega_1 CA)$$ cắt $$(\Omega_2 AB)$$ tại $$\Omega_{2a}$$ khác $$A$$, $$(\Omega_1 AB)$$ cắt $$(\Omega_2 BC)$$ tại $$\Omega_{2b}$$ khác $$B$$, $$(\Omega_1 BC)$$ cắt $$(\Omega_2 CA)$$ tại $$\Omega_{2c}$$ khác $$C$$.

$$\triangle \Omega_{1a}\Omega_{1b}\Omega_{1c}$$ được gọi là **tam giác Brocard thứ nhất**, $$\triangle \Omega_{2a}\Omega_{2b}\Omega_{2c}$$ được gọi là **tam giác Brocard thứ hai**.

![Tam giác Brocard thứ nhất](/public/epsilon/so-13/figures/fig11-2.svg)

(Chú ý rằng tên gọi tam giác Brocard thứ nhất không có nghĩa là tương ứng với điểm Brocard thứ nhất; cả hai tam giác Brocard đều phụ thuộc bình đẳng với cả hai điểm Brocard.)

**Định lý 7 (Tọa độ các đỉnh của hai tam giác Brocard).**

$$\Omega_{1a} = (a^2 : c^2 : b^2), \qquad \Omega_{2a} = (b^2 + c^2 - a^2 : b^2 : c^2).$$

**Chứng minh.** Từ tọa độ của hai điểm Brocard:

$$\frac{S_{\Omega_{1a} AB}}{S_{\Omega_{1a} BC}} = \frac{S_{\Omega_1 AB}}{S_{\Omega_1 BC}} = \frac{b^2}{a^2}, \qquad \frac{S_{\Omega_{1a} CA}}{S_{\Omega_{1a} BC}} = \frac{S_{\Omega_2 CA}}{S_{\Omega_2 BC}} = \frac{c^2}{a^2}.$$

Do đó $$\Omega_{1a} = (a^2 : c^2 : b^2)$$.

Để tính tọa độ của $$\Omega_{2a}$$, ta có:

$$\angle B\Omega_{2a} C = 360^\circ - \angle A\Omega_{2a} B - \angle A\Omega_{2a} C = 360^\circ - \angle A\Omega_2 B - \angle A\Omega_1 C = 360^\circ - (180^\circ - \angle A) - (180^\circ - \angle A) = 2\angle A = \angle BOC.$$

Đẳng thức trên cho thấy $$\Omega_{2a}, O, B, C$$ đồng viên. Gọi $$\Omega_{ab}$$ và $$\Omega_{ac}$$ lần lượt là tâm của $$(A\Omega_{2a} B)$$ và $$(A\Omega_{2a} C)$$. $$AC$$ tiếp xúc $$(A\Omega_{2a} B)$$ tại $$A$$ và $$AB$$ tiếp xúc $$(A\Omega_{2a} C)$$ tại $$A$$ nên $$A\Omega_{ab} O\Omega_{ac}$$ là hình bình hành, dẫn đến $$O$$ đối xứng với $$A$$ qua trung điểm $$\Omega_{ab}\Omega_{ac}$$. Hơn nữa $$A$$ và $$\Omega_{2a}$$ đối xứng qua $$\Omega_{ab}\Omega_{ac}$$ nên $$O\Omega_{2a} \perp A\Omega_{2a}$$. Do đó nếu gọi $$OT$$ là đường kính của $$(OBC)$$ thì $$A, \Omega_{2a}, T$$ thẳng hàng. Ta đã biết $$AT$$ chính là đường đối trung của tam giác $$ABC$$ nên $$\Omega_{2a}$$ chính là hình chiếu vuông góc của $$O$$ lên $$KA$$.

Vì $$A, K, \Omega_{2a}$$ thẳng hàng nên tọa độ của $$\Omega_{2a}$$ có dạng $$(p : b^2 : c^2)$$. Lấy $$K_a$$ là giao điểm khác $$A$$ của $$KA$$ với $$(ABC)$$. Đường tròn $$(ABC)$$ có phương trình $$a^2 yz + b^2 zx + c^2 xy = 0$$ nên tọa độ của $$K_a$$ là $$\left(-\frac{a^2}{2} : b^2 : c^2\right)$$. Vậy tọa độ của $$\Omega_{2a}$$ — trung điểm của $$AK_a$$ — là:

$$\left(1 + \frac{-\frac{a^2}{2}}{b^2 + c^2 - \frac{a^2}{2}} : \frac{b^2}{b^2 + c^2 - \frac{a^2}{2}} : \frac{c^2}{b^2 + c^2 - \frac{a^2}{2}}\right) = (b^2 + c^2 - a^2 : b^2 : c^2).$$

**Định lý 8 (Đường tròn Brocard).** 6 đỉnh của hai tam giác Brocard, 2 điểm Brocard, điểm Lemoine $$K$$, tâm đường tròn ngoại tiếp $$O$$ cùng thuộc đường tròn đường kính $$KO$$.

**Chứng minh.** $$\angle\Omega_1 BC = \angle\Omega_2 CB = \omega$$ nên $$\Omega_{1a}$$ thuộc trung trực của $$BC$$. Tương tự, $$\Omega_{1b}$$ thuộc trung trực của $$CA$$, $$\Omega_{1c}$$ thuộc trung trực của $$AB$$. Xét bốn điểm $$B, C, K$$ và $$\Omega_{1a}$$, ta có $$C\Omega_{1a}$$ cắt $$BK$$ tại $$C_2$$ và $$B\Omega_{1a}$$ cắt $$CK$$ tại $$B_1$$. Mà $$B_1 C_2$$ đi qua trung điểm $$BC$$ nên $$K\Omega_{1a} \parallel BC$$, dẫn đến $$K\Omega_{1a}$$ vuông góc với trung trực của $$BC$$. Như vậy $$\Omega_{1a}, \Omega_{1b}, \Omega_{1c}$$ lần lượt là hình chiếu vuông góc của $$K$$ lên trung trực của $$BC, CA, AB$$ nên chúng thuộc đường tròn đường kính $$KO$$.

$$\Omega_{2a}, \Omega_{2b}, \Omega_{2c}$$ là hình chiếu vuông góc của $$O$$ lên $$KA, KB, KC$$ nên các đỉnh của tam giác Brocard thứ hai thuộc đường tròn đường kính $$KO$$.

Còn hai điểm Brocard:

$$\angle\Omega_{1b}\Omega_1\Omega_{1c} = \angle A\Omega_1 C = 180^\circ - \angle A = \angle\Omega_{1b} O\Omega_{1c}$$

(vì $$O\Omega_{1b}, O\Omega_{1c}$$ vuông góc với $$AC, AB$$). Như vậy $$\Omega_1$$ thuộc $$(O\Omega_{1b}\Omega_{1c})$$ — đường tròn đường kính $$KO$$. Hoàn toàn tương tự, $$\Omega_2$$ cũng thuộc đường tròn đường kính $$KO$$.

**Định lý 9.** $$\triangle ABC$$ và $$\triangle \Omega_{1a}\Omega_{1b}\Omega_{1c}$$ đồng dạng nghịch và có cùng trọng tâm.

**Chứng minh.** Với $$O$$ thuộc đường tròn ngoại tiếp tam giác Brocard thứ nhất và các đỉnh của nó lần lượt nằm trên trung trực của $$BC, CA, AB$$, ta có theo góc định hướng:

$$(\Omega_{1a}\Omega_{1b}, \Omega_{1a}\Omega_{1c}) = (O\Omega_{1b}, O\Omega_{1c}) = (AC, AB) \pmod{\pi}.$$

Tương tự, $$(\Omega_{1b}\Omega_{1c}, \Omega_{1b}\Omega_{1a}) = (BA, BC) \pmod{\pi}$$ nên $$\triangle ABC$$ và $$\triangle \Omega_{1a}\Omega_{1b}\Omega_{1c}$$ đồng dạng nghịch.

Chứng minh hai tam giác có cùng trọng tâm tương đương chỉ ra $$\overrightarrow{A\Omega_{1a}} + \overrightarrow{B\Omega_{1b}} + \overrightarrow{C\Omega_{1c}} = \vec{0}$$, hay $$\overrightarrow{A\Omega_{1b}} + \overrightarrow{B\Omega_{1c}} + \overrightarrow{C\Omega_{1a}} = \vec{0}$$ (bằng phép quay vector [5]). Giả sử $$\triangle ABC$$ có hướng dương. Khi đó:

$$(\overrightarrow{\Omega_{1a} B}, \overrightarrow{\Omega_{1a} C}) = (\overrightarrow{\Omega_{1b} C}, \overrightarrow{\Omega_{1b} A}) = (\overrightarrow{\Omega_{1c} A}, \overrightarrow{\Omega_{1c} B}) = 2\omega.$$

Phép quay vector góc $$2\omega - \pi$$ lần lượt biến $$\overrightarrow{A\Omega_{1b}}, \overrightarrow{B\Omega_{1c}}, \overrightarrow{C\Omega_{1a}}$$ thành $$\overrightarrow{C\Omega_{1b}}, \overrightarrow{A\Omega_{1c}}, \overrightarrow{B\Omega_{1a}}$$. Mà $$\overrightarrow{A\Omega_{1b}} + \overrightarrow{B\Omega_{1c}} + \overrightarrow{C\Omega_{1a}} = \overrightarrow{C\Omega_{1b}} + \overrightarrow{A\Omega_{1c}} + \overrightarrow{B\Omega_{1a}}$$ (tương đương $$\overrightarrow{BC} + \overrightarrow{CA} + \overrightarrow{AB} = \vec{0}$$). Phép quay góc $$2\omega - \pi$$ không làm thay đổi vector thì vector đó phải là vector không.

**Định lý 10.** $$\Omega_{1a}\Omega_{2a}, \Omega_{1b}\Omega_{2b}, \Omega_{1c}\Omega_{2c}$$ đồng quy tại trọng tâm của $$\triangle ABC$$.

**Chứng minh.** Từ $$\Omega_{1a} = (a^2 : c^2 : b^2)$$ và $$\Omega_{2a} = (b^2 + c^2 - a^2 : b^2 : c^2)$$:

$$\begin{cases} (a^2 + b^2 + c^2)\overrightarrow{G\Omega_{1a}} = a^2\overrightarrow{GA} + c^2\overrightarrow{GB} + b^2\overrightarrow{GC} \\ (2b^2 + 2c^2 - a^2)\overrightarrow{G\Omega_{2a}} = (b^2 + c^2 - a^2)\overrightarrow{GA} + b^2\overrightarrow{GB} + c^2\overrightarrow{GC} \end{cases}$$

Suy ra:

$$(a^2 + b^2 + c^2)\overrightarrow{G\Omega_{1a}} + (2b^2 + 2c^2 - a^2)\overrightarrow{G\Omega_{2a}} = (b^2 + c^2)(\overrightarrow{GA} + \overrightarrow{GB} + \overrightarrow{GC}) = \vec{0}.$$

Vậy $$\Omega_{1a}\Omega_{2a}$$ đi qua $$G$$.

### 2.4. Đường tròn Neuberg

**Định lý 11 (Đường tròn Neuberg).** Cho $$\triangle ABC$$. Tập hợp các điểm $$P$$ thỏa mãn góc Brocard của $$\triangle PBC$$ và $$\triangle ABC$$ bằng nhau là hợp của hai đường tròn đối xứng nhau qua $$BC$$.

Quỹ tích đặc biệt này được đặt tên theo nhà hình học người Luxembourg Joseph Jean Baptiste Neuberg. Sau đây là chứng minh bằng tọa độ tỉ cự.

**Chứng minh.** Điểm $$P$$ thỏa mãn góc Brocard của tam giác $$ABC$$ và $$PBC$$ bằng nhau, tức là:

$$\frac{a^2 + PB^2 + PC^2}{4S_{PBC}} = \frac{a^2 + b^2 + c^2}{4S_{ABC}}. \qquad (1)$$

Đặt tọa độ của $$P$$ là $$(x : y : z)$$ thì $$S_{PBC} = S_{ABC} \cdot \frac{\lvert x\rvert}{\lvert x + y + z\rvert}$$, và từ công thức Jacobi:

$$PB^2 = \frac{c^2 x^2 + a^2 z^2 + (a^2 + c^2 - b^2)zx}{(x + y + z)^2}, \qquad PC^2 = \frac{b^2 x^2 + a^2 y^2 + (a^2 + b^2 - c^2)xy}{(x + y + z)^2}.$$

Quy đồng và bình phương $$(1)$$, ta thu được:

$$(a^2 + b^2 + c^2)^2 x^2 (x + y + z)^2 - (a^2 + PB^2 + PC^2)^2 (x + y + z)^4 = 0.$$

Phân tích hiệu hai bình phương ở vế trái thành nhân tử, ta thu được phương trình tương đương:

$$\big((a^2 y + a^2 z)(x + y + z) - (a^2 yz + b^2 zx + c^2 xy)\big)\big(((a^2 + b^2 + c^2)x + a^2 y + a^2 z)(x + y + z) - (a^2 yz + b^2 zx + c^2 xy)\big) = 0.$$

Như vậy quỹ tích điểm $$P$$ là hợp của hai đường tròn với phương trình lần lượt là:

$$(a^2 y + a^2 z)(x + y + z) - (a^2 yz + b^2 zx + c^2 xy) = 0,$$

$$((a^2 + b^2 + c^2)x + a^2 y + a^2 z)(x + y + z) - (a^2 yz + b^2 zx + c^2 xy) = 0.$$

Mọi điểm trên $$BC$$ (có tọa độ tỉ cự tại $$A$$ bằng $$0$$) đều nằm ngoài cả hai đường tròn trên. Nếu $$P$$ thuộc quỹ tích thì đối xứng của $$P$$ qua trung trực của $$BC$$ hay qua $$BC$$ cũng thuộc quỹ tích, nên hai đường tròn bằng nhau và đối xứng nhau qua $$BC$$.

Ta gọi đường tròn $$A$$-Neuberg đi qua $$A$$ là đường tròn $$A$$-Neuberg thứ nhất, đường còn lại là đường tròn $$A$$-Neuberg thứ hai. Có một phép dựng đơn giản: đường tròn đi qua $$A, B$$ và tiếp xúc $$BC$$ tại $$B$$ cắt $$AC$$ tại $$D$$, đường tròn qua $$A, C$$ và tiếp xúc $$BC$$ tại $$C$$ cắt $$AB$$ tại $$E$$ thì $$(ADE)$$ và đối xứng của nó qua $$BC$$ chính là hai đường tròn $$A$$-Neuberg. Ngoài ra còn có phép dựng khác [4]:

**Định lý 12 ([4]).** Tâm của đường tròn $$A$$-Neuberg thứ nhất là điểm $$N_a$$ thỏa mãn $$N_a$$ thuộc trung trực của $$BC$$, $$\angle BN_a C = 2\omega$$, $$A$$ và $$N_a$$ cùng phía với $$BC$$.

**Chứng minh.** Theo chứng minh trên thì đường tròn $$A$$-Neuberg thứ nhất nằm hoàn toàn về một phía của $$BC$$ nên $$A$$ và $$N_a$$ cùng phía với $$BC$$. Lấy $$D$$ là giao điểm khác $$B$$ của $$AB$$ với đường tròn $$(N_a, N_a B)$$ và $$E$$ là giao điểm khác $$A$$ của $$AB$$ với đường tròn $$A$$-Neuberg thứ nhất. Theo phương trình của đường tròn Neuberg thì phương tích của $$B$$ với đường tròn $$A$$-Neuberg thứ nhất là $$a^2$$, suy ra:

$$a^2 = BA \cdot BE = BA \cdot AD \implies \frac{AD}{BA} = \frac{a^2}{c^2}.$$

$$A\Omega_1$$ cắt $$BC$$ tại $$D_1$$. Vì $$\Omega_1 = \left(\frac{1}{b^2} : \frac{1}{c^2} : \frac{1}{a^2}\right)$$ nên $$\frac{D_1 C}{D_1 B} = \frac{a^2}{c^2} = \frac{AD}{AB}$$. Theo định lý Thales đảo, $$CD_1$$... tức $$BD_1/D_1C$$ dẫn đến $$CD \parallel A\Omega_1$$ nên $$\angle BDC = \omega$$, tức là $$\angle BN_a C = 2\omega$$.

**Định lý 13.** Bán kính đường tròn $$A$$-Neuberg là $$\frac{a\sqrt{\cot^2\omega - 3}}{2}$$.

Với cả ba đường tròn Neuberg thứ nhất, ta có kết quả sau:

**Định lý 14 (Điểm Tarry — $$X_{98}$$ [6]).** $$AN_a, BN_b, CN_c$$ đồng quy trên $$(ABC)$$.

**Chứng minh.** Ta chứng minh điều này qua bước trung gian — chỉ ra $$AN_a, BN_b, CN_c$$ lần lượt vuông góc với các cạnh của tam giác Brocard thứ nhất, là trường hợp đặc biệt của bổ đề sau khi tam giác cân được dựng vào phía trong tam giác và có góc ở đáy bằng $$\omega$$.

*Bổ đề 15.* Cho $$\triangle ABC$$, dựng $$\triangle DBC, \triangle ECA, \triangle FAB$$ lần lượt cân tại $$D, E, F$$ và đồng dạng thuận. $$D'$$ là trực tâm $$\triangle DBC$$ thì $$AD' \perp EF$$.

*Chứng minh bổ đề.* Đặt $$\angle DBC = \angle DCB = \angle ECA = \angle EAC = \angle FAB = \angle FBA = \phi$$. Không giảm tổng quát, giả sử $$\triangle DBC$$ và $$\triangle ABC$$ cùng hướng. $$A', B', C'$$ là trung điểm $$BC, CA, AB$$.

$$\overrightarrow{AD'} = \overrightarrow{AA'} + \overrightarrow{A'D'} = \overrightarrow{AB'} + \overrightarrow{AC'} + \cot^2\phi\,\overrightarrow{A'D}.$$

Xét phép quay góc vuông $$R_{\frac{\pi}{2}}$$:

$$R_{\frac{\pi}{2}}(\overrightarrow{AD'}) = R_{\frac{\pi}{2}}(\overrightarrow{AB'}) + R_{\frac{\pi}{2}}(\overrightarrow{AC'}) + \cot^2\phi\, R_{\frac{\pi}{2}}(\overrightarrow{A'D}) = \cot\phi\cdot\overrightarrow{C'F} + \cot\phi\cdot\overrightarrow{EB'} + \cot\phi\cdot\frac{\overrightarrow{CB}}{2} = \cot\phi(\overrightarrow{C'F} + \overrightarrow{EB'} + \overrightarrow{B'C'}) = \cot\phi\cdot\overrightarrow{EF}.$$

Điều này chứng tỏ $$AD' \perp EF$$.

Quay trở lại chứng minh chính, ta suy ra $$AN_a, BN_b, CN_c$$ lần lượt vuông góc với $$\Omega_{1b}\Omega_{1c}, \Omega_{1c}\Omega_{1a}, \Omega_{1a}\Omega_{1b}$$. Ta có:

$$(A\Omega_{1b}^2 - A\Omega_{1c}^2) + (B\Omega_{1c}^2 - B\Omega_{1a}^2) + (C\Omega_{1a}^2 - C\Omega_{1b}^2) = (\Omega_{1a} C^2 - \Omega_{1a} B^2) + (\Omega_{1b} A^2 - \Omega_{1b} C^2) + (\Omega_{1c} B^2 - \Omega_{1c} A^2) = 0.$$

Theo định lý Carnot, $$AN_a, BN_b, CN_c$$ đồng quy tại một điểm $$T$$. Hơn nữa $$(TB, TC) = (\Omega_{1a}\Omega_{1c}, \Omega_{1a}\Omega_{1b}) = (AB, AC) \pmod{\pi}$$ nên $$T$$ thuộc đường tròn ngoại tiếp tam giác $$ABC$$.

---

Trên đây tác giả đã tổng kết những kết quả đẹp đẽ, kinh điển về hai điểm Brocard. Mọi góp ý, câu hỏi xin gửi về địa chỉ gmail: `tenminhladuong@gmail.com`.

## Tài liệu tham khảo

1. Brocard points, First Brocard triangle, Second Brocard Triangle, Brocard circle, *Wolfram MathWorld*.
2. R. Honsberger, *Episodes in Nineteenth and Twentieth Century Euclidean Geometry*.
3. Trần Quang Hùng, Blog hình học sơ cấp, *Tâm tỉ cự và các bài toán phương tích*: `http://analgeomatica.blogspot.com/2014/01/tam-ty-cu-va-cac-bai-toan-phuong-tich.html`
4. Neuberg cirkel: `http://www.pandd.demon.nl/lemoine/neuberg.htm`
5. Trần Văn Tấn, *Bài tập nâng cao và một số chuyên đề hình học 11*.
6. C. Kimberling, *Encyclopedia of Triangle Centers*: `http://faculty.evansville.edu/ck6/encyclopedia/`
