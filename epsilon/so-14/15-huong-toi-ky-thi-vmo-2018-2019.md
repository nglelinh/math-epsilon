---
layout: epsilon_article
issue_slug: "so-14"
slug: "15-huong-toi-ky-thi-vmo-2018-2019"
section: "Các kỳ thi toán"
title: "Hướng tới kỳ thi VMO 2018-2019"
author: "Lê Phúc Lữ"
pages: "168–213"
year: 2018
lang: vi
permalink: /epsilon/so-14/huong-toi-ky-thi-vmo-2018-2019/
---

> **Lời Ban Biên Tập:** Kỳ thi chọn học sinh giỏi cấp quốc gia (VMO) diễn ra vào các ngày 13 và 14/01/2019. Bài viết giới thiệu một số nội dung ôn luyện chuẩn bị cho kỳ thi này, gồm: phân tích một số bài toán trong đề thi HSG các tỉnh, giới thiệu các bài toán hay, cùng hai đề thi thử và đáp án chi tiết.

---

## 1. Phân tích một số bài toán trong đề thi các tỉnh 2018

### 1.1. Bài Cấp số cộng - Cấp số nhân đề Ninh Bình

Ta xét bài toán sau trong đề thi của Ninh Bình:

**Bài toán 1.** Cho cấp số cộng $$(a_n)$$ và cấp số nhân $$(b_n)$$ đều có các số hạng dương. Biết rằng $$a_1 = b_1$$, $$a_n = b_n$$. Chứng minh rằng $$a_k \ge b_k$$ với mọi $$k = 2, 3, \ldots, n - 1$$.

Bài toán này chính là đề chọn kỹ sư tài năng của ĐH Bách Khoa Hà Nội 2012, cũng từng xuất hiện trong đề thi HSG lớp 11 không chuyên của TP.HCM với trường hợp $$n = 5$$. Bài toán đòi hỏi so sánh các số hạng nằm giữa của hai cấp số cộng, cấp số nhân hữu hạn có cùng số hạng đầu và cuối. Ta tìm mối liên hệ giữa các số hạng ở giữa với hai đầu mút:

$$a_n = a_1 + (n-1)d; \quad a_k = a_1 + (k-1)d \implies a_k = \frac{(n-k)a_1 + (k-1)a_n}{n-1}.$$

Tương tự, ta có $$b_k = \sqrt[n-1]{b_1^{n-k} b_n^{k-1}}$$. Áp dụng trực tiếp bất đẳng thức AM-GM cho $$n - 1$$ số dương, ta có điều phải chứng minh.

Trong đề thi HSG Quốc gia 2012 cũng đã có một bài đa thức tương tự liên quan đến cấp số cộng này:

**Bài toán 2 (VMO 2012).** Cho hai cấp số cộng $$(a_n), (b_n)$$ và xét dãy đa thức $$P_k(x) = x^2 + a_k x + b_k$$ với $$1 \le k \le n$$. Giả sử $$P_1(x), P_n(x)$$ vô nghiệm. Chứng minh rằng các đa thức $$P_k(x)$$ với $$2 \le k \le n - 1$$ đều vô nghiệm.

*Tóm tắt lời giải bài VMO 2012.* Theo giả thiết thì $$a_1^2 - 4b_1 < 0$$, $$a_n^2 - 4b_n < 0$$. Ta cần chứng minh $$a_k^2 - 4b_k < 0$$ với $$1 < k < n$$. Dùng công thức mối liên hệ ở trên, ta đưa về:

$$\left[\frac{(n-k)a_1 + (k-1)a_n}{n-1}\right]^2 - 4 \cdot \frac{(n-k)b_1 + (k-1)b_n}{n-1} < 0$$

$$\iff (n-k)^2 a_1^2 + (k-1)^2 a_n^2 + 2(n-k)(k-1)a_1 a_n - 4(n-1)\big[(n-k)b_1 + (k-1)b_n\big] < 0.$$

Theo bất đẳng thức AM-GM thì $$a_1 a_n \le \frac{a_1^2 + a_n^2}{2}$$ nên:

$$2(n-k)(k-1)a_1 a_n \le (n-k)(k-1)(a_1^2 + a_n^2).$$

Chú ý $$(n-k)^2 + (n-k)(k-1) = (n-k)(n-1)$$ và $$(k-1)^2 + (n-k)(k-1) = (k-1)(n-1)$$ nên ta viết lại thành:

$$(n-k)(n-1)(a_1^2 - 4b_1) + (k-1)(n-1)(a_n^2 - 4b_n) < 0.$$

Bất đẳng thức cuối đúng nên ta có điều phải chứng minh.

Từ ý tưởng công thức mối liên hệ trên, có thể biến đổi đề toán theo hướng: xây dựng hai cấp số cộng ứng với tung độ và hoành độ của dãy điểm trong mặt phẳng $$Oxy$$, ẩn yếu tố cấp số cộng qua công thức $$a_{n+1} = \frac{a_n + a_{n+2}}{2}$$, và chuyển sang dạng căn thức hoặc lũy thừa. Ta có bài toán sau (từng dùng trong đề thi chọn đội tuyển của Ả Rập):

**Bài toán 3.** Trong mặt phẳng tọa độ $$Oxy$$, cho dãy các điểm phân biệt có tọa độ dương $$A_n(x_n; y_n)$$ với $$n \ge 1$$, trong đó các dãy số thực dương $$(x_n), (y_n)$$ xác định bởi công thức:

$$x_{n+1} = \sqrt{\frac{x_n^2 + x_{n+2}^2}{2}}, \quad y_{n+1} = \left(\frac{\sqrt{y_n} + \sqrt{y_{n+2}}}{2}\right)^2.$$

Biết rằng các điểm $$O, A_1, A_{2015}$$ cùng nằm trên một đường thẳng $$d$$. Chứng minh không tồn tại hai chỉ số $$i, j$$ với $$1 < i < j < 2015$$ sao cho đoạn thẳng $$A_i A_j$$ cắt $$d$$.

*Lời giải.* Theo giả thiết, hai dãy $$(x_n), (y_n)$$ thỏa mãn $$\frac{y_1}{x_1} = \frac{y_{2015}}{x_{2015}} = k > 0$$. Ta sẽ chứng minh với mọi $$i = 2, \ldots, 2014$$ thì $$\frac{y_i}{x_i} > k$$. Thật vậy:

$$x_{n+1} = \sqrt{\frac{x_n^2 + x_{n+2}^2}{2}} \iff x_{n+1}^2 = \frac{x_n^2 + x_{n+2}^2}{2}$$

nên dãy $$(x_n^2)$$ lập thành một cấp số cộng. Do đó, với mọi $$i = 2, \ldots, 2014$$, đặt $$\alpha_i = \frac{2015 - i}{2014}$$, $$\beta_i = \frac{i - 1}{2014}$$ thì $$\alpha_i + \beta_i = 1$$ và:

$$x_i^2 = \alpha_i x_1^2 + \beta_i x_{2015}^2 \iff x_i = \sqrt{\alpha_i x_1^2 + \beta_i x_{2015}^2}.$$

Tương tự, ta cũng có $$y_i = \left(\alpha_i \sqrt{y_1} + \beta_i \sqrt{y_{2015}}\right)^2$$ nên $$k y_i = \left(\alpha_i \sqrt{x_1} + \beta_i \sqrt{x_{2015}}\right)^2 \cdot k$$ — chính xác hơn từ $$y_1 = k x_1, y_{2015} = k x_{2015}$$ ta có $$\frac{y_i}{k} = \left(\alpha_i \sqrt{x_1} + \beta_i \sqrt{x_{2015}}\right)^2$$. Ta cần chứng minh:

$$\sqrt{\alpha_i x_1^2 + \beta_i x_{2015}^2} < \text{?} \quad \text{Không, ta cần } \frac{y_i}{k} > x_i \text{ hay } \sqrt{\alpha_i x_1^2 + \beta_i x_{2015}^2} > \left(\alpha_i \sqrt{x_1} + \beta_i \sqrt{x_{2015}}\right)^2 \text{?}$$

Kiểm tra lại theo bài gốc: với $$y_i = k x_i$$ là đường thẳng $$d$$, điểm $$A_i$$ nằm trên $$d$$ nếu $$y_i = k x_i$$, tức cần $$k x_i < y_i$$ hay $$x_i < \left(\alpha_i \sqrt{x_1} + \beta_i \sqrt{x_{2015}}\right)^2$$? Khoan, theo Cauchy-Schwarz:

$$(\alpha_i + \beta_i)(\alpha_i x_1^2 + \beta_i x_{2015}^2) \ge (\alpha_i x_1 + \beta_i x_{2015})^2 \ge \left(\alpha_i \sqrt{x_1} + \beta_i \sqrt{x_{2015}}\right)^4$$

nên $$\sqrt{\alpha_i x_1^2 + \beta_i x_{2015}^2} > \left(\alpha_i \sqrt{x_1} + \beta_i \sqrt{x_{2015}}\right)^2$$ (với $$k y_i$$ thực chất là $$\frac{y_i}{k}$$: nếu viết $$x_i > \frac{y_i}{k}$$ thì $$y_i < k x_i$$, tức là tất cả các điểm $$A_2, A_3, \ldots, A_{2014}$$ đều nằm dưới đường thẳng $$d$$). Do các điểm phân biệt nên $$A_1 \neq A_{2015} \iff x_1 \neq x_{2015}$$ và đẳng thức không xảy ra. Từ đó suy ra mọi điểm $$A_2, \ldots, A_{2014}$$ đều nằm dưới đường thẳng $$d$$, nên không có đoạn $$A_i A_j$$ nào cắt $$d$$. Ta có điều phải chứng minh.

Cuối cùng, ta xét bài toán tương tự sau:

**Bài toán 4.** Chứng minh rằng tồn tại $$4037$$ số nguyên dương, bao gồm các số $$a_1, a_2, \ldots, a_{2019}$$ là số hạng của một cấp số nhân và $$b_1, b_2, \ldots, b_{2018}$$ là các số hạng của một cấp số cộng sao cho:

$$a_1 < b_1 < a_2 < b_2 < \cdots < a_{2018} < b_{2018} < a_{2019}.$$

---

### 1.2. Về bài toán đa thức trong đề KHTN

Ta xét bài toán sau trong đề thi của KHTN Hà Nội:

**Bài toán 1.** Tìm tất cả đa thức $$P(x)$$ hệ số thực sao cho:

$$P^2(x) - P(x^2) = c x^{2018}, \quad \forall x.$$

Bài toán này thuần túy là đồng nhất hệ số, nhưng không thể làm tổng quát ngay từ đầu mà cần nhận xét quan trọng sau:

**Bổ đề.** Nếu đa thức $$P(x)$$ là tổng của ít nhất $$3$$ đơn thức (khác bậc) thì $$P^2(x) - P(x^2)$$ có ít nhất hai số hạng.

*Chứng minh.* Gọi $$a x^m + b x^n$$ là hai đơn thức có bậc thấp nhất của $$P(x)$$ với $$m > n \ge 0$$; khi đó trong $$P^2(x)$$ có chứa số hạng $$2ab x^{m+n}$$. Vì $$2n < m + n < 2m$$ nên số hạng này chắc chắn không thể bị triệt tiêu. Tương tự nếu xét hai đơn thức bậc cao nhất. Bổ đề được chứng minh.

Trở lại bài toán, ta xét các trường hợp:

1. Nếu $$P(x) = a x^n$$ thì $$P^2(x) - P(x^2) = (a^2 - a)x^{2n}$$, đồng nhất hệ số có $$2n = 2018$$, $$a^2 - a = c$$ nên $$c \ge -\frac{1}{4}$$.
2. Nếu $$P(x) = a x^n + b x^m$$ thì:
   $$P^2(x) - P(x^2) = (a^2 - a)x^{2n} + 2ab x^{m+n} + (b^2 - b)x^{2m}$$
   nên phải có $$a = b = 1$$ và $$2x^{m+n} = c x^{2018}$$, suy ra $$c = 2$$, $$m + n = 2018$$.

Vậy nếu $$c < -\frac{1}{4}$$ thì không tồn tại đa thức thỏa đề; nếu $$c \ge -\frac{1}{4}, c \neq 2$$ thì có đúng một đa thức thỏa mãn dạng $$a x^{1009}$$ với $$a^2 - a = c$$; nếu $$c = 2$$ thì có các đa thức là $$-x^{1009}$$, $$2x^{1009}$$, và $$x^m + x^n$$ với $$m + n = 2018, m, n \in \mathbb{N}$$.

Tiếp theo, xét bài toán tương tự trong đề chọn đội tuyển TP.HCM 2014:

**Bài toán 2.** Tìm tất cả đa thức $$P(x), Q(x)$$ hệ số nguyên sao cho:

$$P(Q(x)) = x^{2013} + 2014x + 1, \quad \forall x \in \mathbb{R}.$$

Đạo hàm hai vế, ta có:

$$Q'(x) \cdot P'(Q(x)) = 2013x^{2012} + 2014.$$

Dùng tiêu chuẩn Eisenstein ứng với số nguyên tố $$p = 2$$, ta có vế phải bất khả quy. Do đó, nếu $$\deg P(x) > 1$$ và $$\deg Q(x) > 1$$ thì vô lý. Vì thế chỉ cần xét trường hợp $$\deg P(x) = 1$$ hoặc $$\deg Q(x) = 1$$ rồi đồng nhất hệ số.

Tiếp theo, ta xét bài toán sau về đồng nhất hệ số:

**Bài toán 3.** Tìm tất cả đa thức khác hằng thỏa mãn:

$$P(x)P(x+1) = P(x^2 + x + 1), \quad \forall x \in \mathbb{R}.$$

Trước hết, rõ ràng $$P(x)$$ vô nghiệm thực (thậm chí nghiệm phức khác $$\pm i$$) vì nếu có nghiệm $$x_0$$ thì cũng có nghiệm $$x_0^2 + x_0 + 1$$; nếu dùng mô-đun hoặc dãy nghiệm sẽ dẫn đến vô hạn nghiệm và $$P(x) \equiv 0$$, loại. Suy ra $$\deg P(x)$$ chẵn và trong trường hợp $$\deg P = 2$$ ta tìm được $$P(x) = x^2 + 1$$.

Ta chứng minh mọi đa thức thỏa đề có dạng $$(x^2 + 1)^n$$. Thật vậy, đồng nhất hệ số bậc cao nhất ta có $$P(x)$$ monic. Đặt $$P(x) = (x^2 + 1)^n + Q(x)$$ với $$\deg Q(x) = m < 2n$$. Thay vào đẳng thức đã cho:

$$\big[(x^2 + 1)^n + Q(x)\big]\big[(x^2 + 2x + 2)^n + Q(x+1)\big] = \big[(x^2 + x + 1)^2 + 1\big]^n + Q(x^2 + x + 1)$$

hay:

$$(x^2 + 1)^n Q(x+1) + (x^2 + 2x + 2)^n Q(x) + Q(x)Q(x+1) = Q(x^2 + x + 1).$$

Nếu $$Q(x) \equiv 0$$ thì ta có điều phải chứng minh. Nếu không, so sánh bậc hai vế (chú ý $$\deg Q(x^2 + x + 1) = 2m < 2n + m$$ nếu $$m < 2n$$, dẫn đến $$2n + m = 2m$$ hay $$m = 2n$$, mâu thuẫn). Bài toán được giải quyết.

Bằng cách tương tự, ta có thể giải được các bài toán sau:

**Bài toán 4.** Tìm tất cả các đa thức $$P(x)$$ thỏa mãn $$P(x)P(x+1) = P(2x^2 + 8x + 6), \forall x$$.
*Đáp số:* $$P(x) = (2x + 3)^n$$.

**Bài toán 5.** Tìm tất cả các đa thức $$P(x)$$ thỏa mãn $$P(x^2 - 4x) = P^2(x - 6), \forall x$$.
*Đáp số:* $$P(x) = (x + 4)^n$$.

Cuối cùng, xét bài toán kinh điển sau về ước lượng đa thức:

**Bài toán 6.** Cho đa thức hệ số nguyên, bậc chẵn, monic $$P(x)$$ sao cho $$P(n)$$ là số chính phương với vô số $$n \in \mathbb{Z}$$. Chứng minh rằng $$P(x)$$ là bình phương của một đa thức hệ số nguyên.

*Lời giải.* Ta chứng minh bổ đề: với mọi đa thức monic hệ số nguyên $$P(x)$$ có $$\deg P = 2n$$ chẵn thì tồn tại đa thức hệ số hữu tỷ $$Q(x)$$ sao cho:

$$\lim_{x \to +\infty} \left(\sqrt{P(x)} - Q(x)\right) = 0.$$

Thật vậy, ta có:

$$\sqrt{P(x)} - Q(x) = \frac{P(x) - Q^2(x)}{\sqrt{P(x)} + Q(x)}.$$

Bậc của mẫu là $$n$$ nên cần tìm $$Q$$ monic bậc $$n$$ để $$\deg(P(x) - Q^2(x)) \le n - 1$$. Trong các đa thức monic $$Q(x)$$ có $$\deg Q(x) = n$$, xét $$Q_0(x)$$ sao cho $$d = \deg(P(x) - Q_0^2(x))$$ nhỏ nhất. Giả sử $$d \ge n$$ thì $$P(x) - Q_0^2(x) = a x^d + f(x)$$ với $$\deg f < d$$. Xét $$Q(x) = Q_0(x) + \frac{a}{2} x^{d-n}$$ thì:

$$P(x) - Q^2(x) = P(x) - \left(Q_0(x) + \frac{a}{2}x^{d-n}\right)^2 = a x^d + f(x) - a x^{d-n} Q_0(x) - \frac{a^2 x^{2d-2n}}{4}.$$

Vì $$Q_0(x)$$ monic nên $$a x^d$$ bị triệt tiêu; ngoài ra $$2d - 2n < d$$ (vì $$d < 2n$$) nên đa thức này có bậc nhỏ hơn $$d$$, vô lý. Do đó $$d < n$$, suy ra tồn tại $$Q(x)$$ thỏa mãn bổ đề.

Ngoài ra, tồn tại $$M \in \mathbb{Z}$$ để $$M \cdot Q(x) \in \mathbb{Z}[x]$$. Xét dãy số $$a_1 < a_2 < a_3 < \cdots$$ sao cho $$P(a_i) = b_i^2$$ với $$b_i \in \mathbb{Z}^+$$. Suy ra:

$$M(Q(a_i) - b_i) = M\big[Q(a_i) - \sqrt{P(a_i)}\big] + M\big[\sqrt{P(a_i)} - b_i\big] \to 0$$

khi $$i \to +\infty$$. Vì $$M(Q(a_i) - b_i) \in \mathbb{Z}$$ nên tồn tại $$i_0$$ đủ lớn để $$\lvert Q(a_i) - b_i \rvert < 1$$ với mọi $$i > i_0$$, suy ra $$Q(a_i) = b_i$$ với mọi $$i > i_0$$. Do đó $$P(a_i) = Q^2(a_i)$$ với vô số $$i$$ nên $$P(x) = Q^2(x)$$. Cuối cùng, nếu $$Q(x) \notin \mathbb{Z}[x]$$ thì tồn tại $$m \in \mathbb{Z}$$ để $$m Q(x)$$ là đa thức nguyên bản, suy ra $$m^2 P(x) = (mQ(x))^2$$ cũng là đa thức nguyên bản, vô lý. Vậy $$Q(x) \in \mathbb{Z}[x]$$.

Trên cơ sở lời giải trên, thử giải bài toán mở rộng sau:

**Bài toán 7.** Giả sử $$P(x)$$ là đa thức hệ số nguyên, monic, sao cho tồn tại vô hạn cặp số nguyên dương $$(m, n)$$ mà $$P(n) = m^3 + 3m + 1$$. Chứng minh rằng tồn tại đa thức hệ số nguyên $$Q(x)$$ sao cho $$P(x) = Q^3(x) + 3Q(x) + 1$$.

---

### 1.3. Về bài toán hình học trong đề Đà Nẵng

Dưới đây là một bài toán trong đề ôn của Đà Nẵng (tác giả chính là thầy Trần Quang Hùng):

**Bài toán 1.** Cho tam giác nhọn không cân $$ABC$$ nội tiếp $$(O)$$ và một đường tròn $$(\omega)$$ cố định qua $$A, O$$ cắt $$AB, AC$$ ở $$F, E$$. Giả sử $$OE, OF$$ cắt $$(O)$$ ở $$M, N$$. Gọi $$P$$ là điểm trên cung $$BC$$ của $$(O)$$. $$AP \cap (\omega) = L$$ và $$OL$$ cắt $$(O)$$ ở $$G, H$$ (điểm $$G, N$$ cùng phía so với $$AP$$). $$MP \cap CG = J$$, $$NP \cap BH = I$$. Chứng minh rằng khi $$P$$ thay đổi trên đường tròn thì $$(PIJ)$$ luôn qua điểm cố định.

*Lời giải.* Gọi $$D$$ là giao điểm khác $$A$$ của $$(\omega)$$ và $$(O)$$.

![Hình 15.1](/public/epsilon/so-14/figures/fig15-1.svg)

Ta có $$\angle ECD = \frac{\angle AOD}{2} = \frac{\angle AED}{2}$$ nên tam giác $$ECD$$ cân tại $$E$$ hay $$EC = ED$$, mà $$OC = OD$$ nên $$OE$$ là trung trực của $$CD$$.

Suy ra $$M$$ là trung điểm cung $$CD$$ của $$(O)$$. Do đó $$BM$$ là phân giác góc $$B$$ của tam giác $$BCD$$. Tương tự với $$N$$. Cũng bằng cách trên, ta có $$LD = LP$$ và $$OL$$ là trung trực $$DP$$, kéo theo $$G, H$$ là trung điểm hai cung của $$(O)$$, suy ra $$I, J$$ là tâm nội tiếp tam giác $$DBP, DCP$$. Giả sử $$(PIJ)$$ cắt $$(O)$$ ở $$T$$ thì theo mô hình vị tự quay (chú ý rằng $$JM = DM, IN = DN$$), ta có:

$$\frac{TM}{TN} = \frac{JM}{IN} = \frac{DM}{DN}.$$

Do đó tứ giác $$DNTM$$ điều hòa và $$T$$ là điểm cố định. Ta có điều phải chứng minh.

Bài toán này gợi nhớ đến bài toán hình học thi thử VMO 2018 của năm trước:

**Bài toán 2.** Cho tam giác $$ABC$$ nhọn nội tiếp đường tròn $$(O)$$ có điểm $$D$$ di động trên cung nhỏ $$BC$$ và không trùng với các đỉnh $$B, C$$. Gọi $$I, J$$ lần lượt là tâm đường tròn bàng tiếp ứng với đỉnh $$A$$ của các tam giác $$ABD, ACD$$. Chứng minh rằng khi $$D$$ thay đổi thì:

1. Tâm đường tròn ngoại tiếp tam giác $$DIJ$$ luôn thuộc một đường tròn cố định.
2. Đường tròn ngoại tiếp tam giác $$DIJ$$ luôn đi qua một điểm cố định.

*Lời giải.* 1) Giả sử trung trực $$AD$$ cắt $$(O)$$ tại $$M, N$$ và $$P, Q$$ lần lượt là trung điểm các cung nhỏ $$DB, DC$$. Do $$I$$ là tâm bàng tiếp tam giác $$ABD$$ nên $$PI = PD, MI = MD$$.

![Hình 15.2](/public/epsilon/so-14/figures/fig15-2.svg)

Gọi $$T$$ là tâm của $$(DIJ)$$ thì $$T, M, P$$ thẳng hàng (cùng thuộc trung trực của $$ID$$) hay $$T \in MP$$. Tương tự ta cũng có $$T \in NQ$$. Mặt khác:

$$\angle NMP = \frac{1}{2}\left(\wideparen{ACD} + \wideparen{BD}\right) = \frac{1}{2}\wideparen{ACB},$$

tương tự $$\angle MNP = \frac{1}{2}\wideparen{ABC}$$. Điều này chứng tỏ tam giác $$TMN$$ có kích thước cố định (hai góc và một cạnh kề không đổi) nên $$TO$$ là trung tuyến có độ dài cố định. Vậy $$T$$ thuộc đường tròn tâm $$O$$ với bán kính không đổi.

2) Gọi $$R, S$$ lần lượt là trung điểm các cung lớn $$AC, AB$$. Dễ thấy $$I \in DS, J \in DR$$ và $$SA = SI, RA = RJ$$ (tính chất tâm đường tròn bàng tiếp). Gọi $$K$$ là giao điểm khác $$D$$ của $$(DIJ)$$ và $$(O)$$. Ta có $$\angle KSD = \angle KRD$$, $$\angle KID = \angle KJD$$ nên $$\triangle KRJ \sim \triangle KSI$$ (g.g).

Do đó $$\frac{KR}{KS} = \frac{RJ}{SI} = \frac{RA}{SA}$$, điều này cho thấy tứ giác $$ARKS$$ điều hòa, suy ra $$K$$ cố định (vì $$R, S$$ cố định). Vậy $$(DIJ)$$ luôn đi qua điểm $$K$$ cố định.

Chú ý rằng $$K$$ cũng chính là tiếp điểm của đường tròn $$A$$-Mixtilinear ngoại của tam giác $$ABC$$ đối với $$(O)$$. Ngoài ra, ta còn chứng minh được:
- Đường tròn đường kính $$IJ$$ luôn đi qua tâm bàng tiếp góc $$A$$ của tam giác $$ABC$$.
- Trung điểm $$IJ$$ luôn thuộc một cung chứa góc cố định dựng trên $$RS$$.

Bài toán cũng đúng khi thay tâm bàng tiếp bởi tâm nội tiếp của tam giác $$ABD, ACD$$. Qua bài toán trên, ta thu được bổ đề thú vị: cho tam giác nhọn không cân $$ABC$$ nội tiếp $$(O)$$ và đường tròn $$(\omega)$$ đi qua $$A, O$$ cắt $$(O), AB, AC$$ ở $$D, E, F$$; khi đó $$ED = EC, FD = FB$$ (hoặc theo ký hiệu ở trên là $$EC = ED, FB = FD$$). Từ đó có thể phát biểu các bài toán sau:

**Bài toán 3.** Cho tam giác nhọn không cân $$ABC$$ nội tiếp $$(O)$$ và đường tròn $$(\omega)$$ thay đổi đi qua $$A, O$$ cắt $$(O), AB, AC$$ ở $$D, E, F$$. Tiếp tuyến ở $$D$$ của $$(O)$$ cắt $$BC$$ ở $$L$$ và trung trực $$DL$$ cắt $$EF$$ ở $$K$$. Chứng minh rằng $$KD$$ tiếp xúc $$(\omega)$$.

**Bài toán 4.** Cho tam giác nhọn không cân $$ABC$$ nội tiếp $$(O)$$ có trực tâm $$H$$ và $$M$$ là trung điểm $$AH$$. Gọi $$(\omega)$$ là đường tròn đi qua $$A, M$$, tiếp xúc với $$AO$$ ở $$A$$. Đường tròn $$(\omega)$$ cắt đường tròn đường kính $$AH$$ tại $$T$$, cắt $$AB, AC$$ ở $$R, S$$. Lấy $$D \in AB, E \in AC$$ sao cho $$RT = RD, ST = SE$$. Chứng minh rằng $$DE \parallel AO$$.

---

### 1.4. Về bài toán bất đẳng thức trong đề Cần Thơ

**Bài toán 1.** Cho $$a, b, c \ge 0$$ thỏa mãn $$ab + bc + ca = 1$$. Tìm giá trị lớn nhất của:

$$P = \frac{1}{a^2 + 1} + \frac{1}{b^2 + 1} + \frac{1}{c^2 + 1}.$$

Câu này có hai hướng tiếp cận:
- Thay $$1 \to ab + bc + ca$$, quy đồng mẫu đưa về $$P = \frac{2(a+b+c)}{(a+b)(b+c)(c+a)}$$ rồi dùng đánh giá $$8(a+b+c)(ab+bc+ca) \le 9(a+b)(b+c)(c+a)$$.
- Lượng giác hóa, đặt $$(a, b, c) \to \left(\tan\frac{A}{2}, \tan\frac{B}{2}, \tan\frac{C}{2}\right)$$ rồi có $$P = \frac{1}{2}(\cos A + \cos B + \cos C + 3)$$.

Nếu đổi yêu cầu thành tìm giá trị nhỏ nhất của $$P$$ thì đẳng thức xảy ra tại biên (một số bằng $$0$$, hai số bằng $$1$$):

$$P \ge 2 \iff (a+b+c)(ab+bc+ca) \ge (a+b)(b+c)(c+a) \iff abc \ge 0.$$

Như vậy $$2 \le P \le \frac{9}{4}$$. Nếu thay giả thiết thành $$ab + bc + ca = 3$$, ta xét bài toán sau:

**Bài toán 2.** Cho $$a, b, c \ge 0$$ thỏa mãn $$ab + bc + ca = 3$$. Tìm giá trị nhỏ nhất của:

$$P = \frac{1}{1+a^2} + \frac{1}{1+b^2} + \frac{1}{1+c^2}.$$

*Lời giải.* Không mất tính tổng quát, giả sử $$c$$ là số nhỏ nhất, suy ra $$3ab \ge ab + bc + ca = 3 \implies ab \ge 1$$. Ta có $$\frac{1}{1+a^2} + \frac{1}{1+b^2} \ge \frac{2}{1+ab}$$ (tương đương $$(ab-1)(a-b)^2 \ge 0$$). Ta chứng minh:

$$\frac{2}{1+ab} + \frac{1}{1+c^2} \ge \frac{3}{2} \iff c^2 + 3 \ge ab + 3abc^2 \iff c(a + b + c - 3abc) \ge 0.$$

Mặt khác, $$(a+b+c)(ab+bc+ca) \ge 3\sqrt[3]{abc} \cdot 3\sqrt[3]{a^2 b^2 c^2} = 9abc$$ nên $$a+b+c \ge 3abc$$. Do đó $$P \ge \frac{3}{2}$$. Đẳng thức xảy ra khi $$a = b = c = 1$$ hoặc $$a = b = \sqrt{3}, c = 0$$ và các hoán vị.

Những bài toán có hai dấu bằng như vậy thường rất đẹp. Dưới đây là đề chọn đội tuyển Quốc gia của Vĩnh Long 2018:

**Bài toán 3.** Cho $$a, b, c$$ có tổng bằng $$0$$, tìm giá trị nhỏ nhất của:

$$P = \frac{a-1}{a^2+8} + \frac{b-1}{b^2+8} + \frac{c-1}{c^2+8}.$$

*Lời giải.* Dự đoán $$P \ge -\frac{3}{8}$$, ta đưa về chứng minh:

$$\frac{(a+2)^2}{a^2+8} + \frac{(b+2)^2}{b^2+8} + \frac{(c+2)^2}{c^2+8} \ge \frac{3}{2}.$$

Giả sử $$ab \ge 0$$ thì:

$$\frac{(a+2)^2}{a^2+8} + \frac{(b+2)^2}{b^2+8} \ge \frac{(a+b+4)^2}{a^2+b^2+16} \ge \frac{(a+b+4)^2}{(a+b)^2+16} = \frac{(c-4)^2}{c^2+16}.$$

Cuối cùng chỉ cần chứng minh:

$$\frac{(c-4)^2}{c^2+16} + \frac{(c+2)^2}{c^2+8} \ge \frac{3}{2} \iff \frac{c^2(c-4)^2}{(c^2+8)(c^2+16)} \ge 0.$$

Đẳng thức xảy ra khi $$a = b = c = 0$$ hoặc $$a = b = -2, c = 4$$ (và các hoán vị).

Sau đây là một số bài toán tương tự:

**Bài toán 4.** Cho $$a, b, c > 0$$ thỏa mãn $$ab + bc + ca = 1$$. Tìm GTLN của $$P = \frac{1}{a^2+1} + \frac{1}{b^2+1} + \frac{1,5}{c^2+1}$$.
*Gợi ý.* Dùng lượng giác $$(a, b, c) \to \left(\tan\frac{A}{2}, \tan\frac{B}{2}, \tan\frac{C}{2}\right)$$ đưa về $$2P = \cos A + \cos B - 3\sin^2\frac{C}{2} + 5 = -3\left(\sin\frac{C}{2} - \frac{1}{3}\right)^2 + \frac{16}{3} \implies P \le \frac{8}{3}$$.

**Bài toán 5.** Cho $$a, b, c > 0$$ thỏa mãn $$ab + bc + ca = 3$$. Tìm GTLN của $$P = \frac{1}{a^2+2} + \frac{1}{b^2+2} + \frac{1}{c^2+2}$$.
*Gợi ý.* Cần chứng minh $$P \le 1$$ hay $$\frac{a^2}{a^2+2} + \frac{b^2}{b^2+2} + \frac{c^2}{c^2+2} \ge 1$$. Theo Cauchy-Schwarz thì $$VT \ge \frac{(a+b+c)^2}{a^2+b^2+c^2+6} = \frac{a^2+b^2+c^2+2(ab+bc+ca)}{a^2+b^2+c^2+6} = 1$$.

Cuối cùng, xét bài toán mở rộng bốn biến trong đề Brazil Revenge 2013 (lời giải của thầy Võ Quốc Bá Cẩn):

**Bài toán 6.** Cho $$a, b, c, d \ge 0$$ thỏa mãn $$ab + bc + cd + da + ac + bd = 6$$. Chứng minh rằng:

$$3 > \frac{1}{a^2+1} + \frac{1}{b^2+1} + \frac{1}{c^2+1} + \frac{1}{d^2+1} \ge 2.$$

Cho $$a = b = c = \frac{1}{n}, d = 2n$$ với $$n \to +\infty$$ thì $$P \to 3$$ (và luôn $$< 3$$). Để chứng minh $$P \ge 2$$, xét hai trường hợp:
1. Nếu $$ac < 1$$ thì $$bd < 1$$ (hoặc đổi vai trò), ta có $$1+c^2 < 1+\frac{1}{a^2} = \frac{1+a^2}{a^2}$$ và tương tự cho $$b, d$$ nên:
   $$P > \left(\frac{1}{1+a^2} + \frac{a^2}{1+a^2}\right) + \left(\frac{1}{1+b^2} + \frac{b^2}{1+b^2}\right) = 2.$$
2. Nếu $$ac \ge 1$$, ta có $$\frac{1}{1+a^2} + \frac{1}{1+c^2} \ge \frac{2}{1+ac}$$ (vì $$(a-c)^2(ac-1) \ge 0$$) và $$a+b+c+d \ge 4$$ (vì $$(a+b+c+d)^2 \ge \frac{8}{3}(ab+bc+cd+da+ac+bd) = 16$$). Theo Cauchy-Schwarz:
   $$P \ge \frac{1}{1+ac} + \frac{1}{1+ac} + \frac{1}{1+b^2} + \frac{1}{1+d^2} \ge \frac{9}{3 + 2ac + b^2} + \frac{1}{1+d^2}.$$
   Chú ý $$2ac + b^2 = -(b-a)(b-c) + ab + bc + ca \dots$$ (cụ thể khi $$b$$ nằm giữa $$a, c$$ thì $$(b-a)(b-c) \le 0$$ nên $$2ac + b^2 \le ab + bc + ca$$ — hoặc chọn cặp $$ac \ge 1$$ thích hợp): $$2ac + b^2 \le 6 - d(a+b+c) \le 6 - d(4-d)$$. Do đó:
   $$P - 2 \ge \frac{9}{9 - 4d + d^2} + \frac{1}{1+d^2} - 2 = \frac{2d(2-d)(d-1)^2}{(9-4d+d^2)(1+d^2)} \ge 0 \quad (0 \le d \le 2).$$

Đẳng thức xảy ra khi $$a = b = c = d = 1$$ hoặc $$a = b = c = \sqrt{2}, d = 0$$ (và các hoán vị).

---

### 1.5. Về bài toán tổ hợp trong đề trường Đông miền Nam

**Bài toán 1.** Tìm số hoán vị $$(a_1, a_2, \ldots, a_{2018})$$ của $$2018$$ số nguyên dương đầu tiên sao cho:
- i) $$a_{i+1} - a_i \le 1$$ với mọi $$i = 1, 2, \ldots, 2017$$.
- ii) Tồn tại đúng hai chỉ số $$i$$ mà $$a_i = i$$.

Gọi $$s_n$$ là số hoán vị của $$n$$ số nguyên dương đầu tiên chỉ thỏa mãn i).
- *Cách 1 (truy hồi):* Gọi $$k$$ là vị trí mà $$a_k = n$$. Ta có $$a_{k-1} = n-1, \ldots, a_1 = n-k+1$$. Các số phía sau $$a_k$$ là $$1, 2, \ldots, n-k$$ tạo thành hoán vị đẹp nên có $$s_{n-k}$$ cách (với $$k = n$$ có $$1$$ cách). Suy ra $$s_n = 1 + \sum_{k=1}^{n-1} s_{n-k}$$. Với $$s_1 = 1, s_2 = 2$$ ta có $$s_n = 2^{n-1}$$.
- *Cách 2 (quy tắc nhân):* Viết số $$1$$; số $$2$$ đặt ở đầu dãy hoặc ngay sau số $$1$$ ($$2$$ cách); tổng quát, số $$k$$ đặt ở đầu dãy hoặc ngay sau số $$k-1$$ ($$2$$ cách). Vậy có $$2^{n-1}$$ cách.

Trở lại bài toán, giả sử $$a_i = i$$ và $$a_j = j$$ với $$1 \le i < j \le 2018$$. Ta có:

$$a_j \le a_{j-1} + 1 \le \cdots \le a_i + (j-i) = j.$$

Đẳng thức xảy ra nên mọi số ở giữa đều bất động; do chỉ có $$2$$ điểm bất động nên $$i, j$$ liên tiếp ($$j = i+1$$). Lập luận tương tự, các số từ $$a_{j+1}$$ đến $$a_{2018}$$ không vượt quá $$i-1$$ và các số từ $$a_1$$ đến $$a_{i-1}$$ không nhỏ hơn $$j+1$$. Do đó hai đoạn trước $$a_i$$ và sau $$a_j$$ có độ dài bằng nhau, suy ra $$i = 1009, j = 1010$$. Số hoán vị cần tìm là:

$$s_{1008} \cdot s_{1008} = \left(2^{1007}\right)^2 = 2^{2014}.$$

Bài toán khó hơn (đề thi KHTN 2010):

**Bài toán 2.** Tìm số hoán vị $$(a_1, a_2, \ldots, a_n)$$ của $$\{1, 2, \ldots, n\}$$ với $$n \ge 2$$ thỏa mãn đồng thời:
- i) $$a_i \neq i$$ với mọi $$i = 1, 2, \ldots, n$$.
- ii) $$a_{i+1} - a_i \le 1$$ với mọi $$i = 1, 2, \ldots, n - 1$$.

*Hướng dẫn.* Đếm số hoán vị thỏa mãn ii) nhưng vi phạm i). Nếu có phần tử bất động thì các phần tử bất động nằm liên tiếp từ $$x$$ đến $$y$$ với $$x + y = n + 1$$. Với mỗi $$1 \le x \le \lfloor \frac{n+1}{2} \rfloor$$, số hoán vị là $$2^{2(x-2)}$$ nếu $$x \ge 2$$ và $$1$$ nếu $$x = 1$$. Tổng số hoán vị vi phạm i) là:

$$1 + \sum_{x=2}^{\lfloor \frac{n+1}{2} \rfloor} 2^{2(x-2)} = 1 + \frac{4^{\lfloor \frac{n+1}{2} \rfloor - 1} - 1}{3} = \frac{4^{\lfloor \frac{n+1}{2} \rfloor - 1} + 2}{3}.$$

Vậy số hoán vị cần tìm là $$2^{n-1} - \frac{4^{\lfloor \frac{n+1}{2} \rfloor - 1} + 2}{3}$$.

Một số bài toán tương tự:

**Bài toán 3 (Ả Rập 2015).** Hỏi có bao nhiêu dãy số $$1 \le a_1 < a_2 < \cdots < a_{12} \le 2018$$ sao cho $$a_i \equiv i^2 \pmod{12}$$?
*Hướng dẫn.* Các số dư của $$i^2 \pmod{12}$$ là $$1, 4, 9, 4, 1, 0, 1, 4, 9, 4, 1, 0$$. Trừ mỗi số cho số dư rồi chia cho $$12$$, đưa về đếm số dãy $$0 \le b_1 \le b_2 \le b_3 < b_4 < b_5 < b_6 \le b_7 \le b_8 \le b_9 < b_{10} < b_{11} < b_{12} \le 168$$ rồi dùng chia kẹo Euler.

**Bài toán 4 (TP.HCM 2018).** Có bao nhiêu hoán vị $$(a_1, \ldots, a_{164})$$ của $$164$$ số nguyên dương đầu tiên sao cho $$a_i \neq i$$ và $$a_i \equiv i \pmod{41}$$ với mọi $$i$$?
*Hướng dẫn.* Chia thành $$41$$ nhóm theo số dư mod $$41$$, mỗi nhóm $$4$$ số có $$4!\left(\frac{1}{2!} - \frac{1}{3!} + \frac{1}{4!}\right) = 9$$ hoán vị không có điểm cố định. Vậy có $$9^{41}$$ hoán vị.

**Bài toán 5 (dựa theo đề trường Đông miền Nam 2014).** Có bao nhiêu hoán vị $$(a_1, a_2, \ldots, a_{2018})$$ của $$(3, 4, 5, \ldots, 2020)$$ sao cho $$a_i \ge i$$?
*Hướng dẫn.* Chọn lần lượt từ $$a_{2018}$$ xuống $$a_1$$: từ $$a_{2018}$$ đến $$a_3$$ mỗi vị trí có $$3$$ cách chọn, $$a_2$$ có $$2$$ cách, $$a_1$$ có $$1$$ cách. Tổng số hoán vị là $$2 \cdot 3^{2016}$$.

**Bài toán 6 (bài toán phát kẹo).** Có $$10$$ loại kẹo và $$30$$ học sinh có học lực đôi một khác nhau (mỗi em nhận không quá $$1$$ viên/loại). Hỏi có bao nhiêu cách phát kẹo sao cho nếu $$A$$ giỏi hơn $$B$$ thì $$B$$ có kẹo gì $$A$$ có kẹo đó?
*Hướng dẫn.* Xếp $$30$$ học sinh tăng dần theo học lực. Với mỗi loại kẹo, chọn học sinh đầu tiên được nhận (hoặc không ai nhận) có $$31$$ cách. Tổng cộng $$31^{10}$$ cách.

**Bài toán 7 (Bài toán con nhện).** Một con nhện có $$8$$ cái chân, $$8$$ cặp vớ - giày khác nhau. Hỏi có bao nhiêu thứ tự mang vớ và giày sao cho trên cùng một chân, giày mang sau vớ?
*Hướng dẫn.* Có $$16!$$ hoán vị của $$16$$ món, trong mỗi cặp vớ - giày chỉ có $$1$$ thứ tự hợp lệ trong $$2!$$ thứ tự nên đáp số là $$\frac{16!}{2^8}$$.

---

### 1.6. Về bài toán hình học trong đề trường Đông ở Phú Yên

**Bài toán 1.** Cho tam giác nhọn $$ABC$$ có trực tâm $$H$$ và đường cao $$BE, CF$$. Gọi $$M, N, P, Q$$ là trung điểm $$BE, CF, AC, AB$$. Giả sử $$MN$$ cắt $$AB, AC$$ ở $$L, K$$. Gọi $$J$$ là tâm của $$(ALK)$$.
1. Chứng minh rằng $$J, P, Q$$ thẳng hàng.
2. Chứng minh rằng $$(HMN)$$ tiếp xúc với $$(ALK)$$.

*Lời giải.* 1) Giả sử $$EF$$ cắt $$BC$$ ở $$T$$ thì có tứ giác toàn phần $$BCEF.AT$$ với đường thẳng Gauss $$MN$$ nên $$MN$$ đi qua trung điểm $$X$$ của $$AT$$. Đường cao $$BE, CF$$ cắt $$AT$$ ở $$S, R$$. Ta có hàng điểm điều hòa $$(CF, HR) = -1$$ nên theo hệ thức Maclaurin thì $$HF \cdot HC = HN \cdot HR$$.

![Hình 15.3](/public/epsilon/so-14/figures/fig15-3.svg)

Tương tự $$HE \cdot HB = HM \cdot HS$$ nên $$HN \cdot HR = HM \cdot HS$$, do đó $$MNSR$$ nội tiếp. Vì $$MQ \parallel PK$$, $$QL \parallel PN$$ nên:

$$\frac{XQ}{XP} = \frac{XM}{XK} = \frac{XL}{XN} \implies XM \cdot XN = XL \cdot XK = XR \cdot XS = XA^2,$$

nên $$XA$$ tiếp xúc với $$(ALK)$$. Kẻ $$XD$$ tiếp xúc với $$(J)$$ thì $$XA = XD = XT$$ nên $$\angle ADT = 90^\circ$$. Ngoài ra tứ giác $$ALDK$$ điều hòa nên $$A(AD, LK) = -1 \implies A(TD, BC) = -1$$, dẫn đến $$D$$ là chân đường cao đỉnh $$A$$. Do đó $$JA = JD$$, suy ra $$J$$ thuộc trung trực $$AD$$ chính là $$PQ$$.

2) Dễ thấy $$5$$ điểm $$H, M, N, D, I$$ cùng thuộc đường tròn đường kính $$HI$$ (với $$I$$ là trung điểm $$BC$$). Do đó $$(HMN)$$ và $$(ALK)$$ cùng đi qua $$D$$. Theo câu 1 thì $$XD^2 = XL \cdot XK = XM \cdot XN$$ nên $$XD$$ là tiếp tuyến chung của hai đường tròn.

*Lời giải khác (dùng đẳng giác):* Vì $$\triangle ABE \sim \triangle ACF$$ (đồng dạng nghịch) nên $$AM, AN$$ đẳng giác trong góc $$A$$, kéo theo $$(AMN)$$ và $$(AKL)$$ tiếp xúc nhau ở $$A$$. Mà $$XK \cdot XL = XM \cdot XN$$ nên $$X$$ thuộc trục đẳng phương và $$XA$$ tiếp xúc cả hai đường tròn.

Một số bài toán tương tự và liên quan:

**Bài toán 2 (Trường Đông 2015).** Cho tam giác nhọn $$ABC$$ không cân nội tiếp đường tròn $$\omega$$. Đường tròn $$\omega'$$ thay đổi đi qua $$B, C$$ cắt $$AB, AC$$ tại $$E, F$$. Đường tròn $$(AEF)$$ cắt lại $$\omega$$ tại $$K$$; $$KE, KF$$ cắt lại $$\omega$$ tại $$Q, P$$. Gọi $$T = BQ \cap CP$$ và $$M, N$$ lần lượt là trung điểm $$BF, CE$$.
1. Chứng minh rằng $$T$$ thuộc một đường thẳng cố định khi $$\omega'$$ thay đổi.
2. Chứng minh rằng $$KA$$ là tiếp tuyến của $$(AMN)$$.

**Bài toán 3 (IMO Shortlist 2009).** Cho tứ giác $$ABCD$$ không phải hình thang, nội tiếp $$(O)$$ có $$AC \cap BD = E$$ (hoặc theo cấu hình tứ giác toàn phần: $$AB \cap CD = E, AD \cap BC = F$$). Gọi $$M, N$$ là trung điểm $$AB, CD$$ (hoặc $$AC, BD$$). Chứng minh $$EF$$ tiếp xúc với $$(EMN)$$.

**Bài toán 4.** Cho tam giác $$ABC$$ và đường tròn $$(I)$$ thay đổi qua $$B, C$$ cắt $$AB, AC$$ tại $$D, E$$. Giả sử $$CD \cap BE = K$$ và $$M, N$$ là trung điểm $$BD, CE$$. Đường thẳng $$KM$$ cắt $$(KCE)$$ ở $$R$$ và $$KN$$ cắt $$(KBD)$$ ở $$S$$. Chứng minh rằng $$AI \perp RS$$.

**Bài toán 5 (Ả Rập 2017).** Cho tứ giác $$ABCD$$ không phải hình thang, nội tiếp $$(O)$$ có $$AB \cap CD = E$$, $$AD \cap BC = F$$ và $$AC \cap BD = K$$. Gọi $$G, H$$ là trung điểm $$AB, CD$$ và $$I$$ là tâm $$(GHK)$$. Giả sử $$(I)$$ cắt $$(O)$$ ở $$M, N$$ sao cho $$MGHN$$ lồi. Đặt $$P = MG \cap HN, Q = MN \cap GH$$.
1. Chứng minh rằng $$IK \parallel OE$$.
2. Chứng minh rằng $$PK \perp IQ$$.

---

### 1.7. Về bài toán max min trong đề trường Đông Phú Yên

**Bài toán 1.** Với mỗi cặp số thực $$\alpha, \beta$$, đặt $$M(\alpha, \beta) = \max_{x \in [-1; 1]} \frac{\lvert x^2 + \alpha x + \beta \rvert}{\lvert x \rvert + 1}$$. Tìm giá trị nhỏ nhất của $$M(\alpha, \beta)$$.

*Lời giải.* Đặt $$g(x) = x^2 + \alpha x + \beta$$ thì $$\lvert g(x) \rvert \le M(\alpha, \beta)(\lvert x \rvert + 1)$$. Thay $$x = -1, 0, 1$$, ta có:

$$\max\left\{\lvert g(-1) - g(0) \rvert, \lvert g(1) - g(0) \rvert\right\} \le 3M(\alpha, \beta).$$

Vì $$g(-1) = 1 - \alpha + \beta, g(0) = \beta, g(1) = 1 + \alpha + \beta$$ nên $$3M(\alpha, \beta) \ge \max\{1 - \alpha, 1 + \alpha\} \ge 1 \implies M(\alpha, \beta) \ge \frac{1}{3}$$. Đẳng thức xảy ra khi $$\alpha = 0, \beta = -\frac{1}{3}$$, kiểm tra lại $$\left\lvert x^2 - \frac{1}{3} \right\rvert \le \frac{1}{3}(\lvert x \rvert + 1)$$ đúng với mọi $$x \in [-1; 1]$$.

Có hai hướng xử lý dạng toán $$\min$$ của $$\max$$:
1. *Hướng đại số:* Thay các giá trị thích hợp để đánh giá $$M \ge \max\{f(a), f(b), f(x_0)\}$$ và phối hợp triệt tiêu tham số.
2. *Hướng giải tích (dùng đồ thị):* Tìm vị trí tiếp tuyến song song với đoạn nối hai đầu mút $$A, B$$, đường thẳng cần tìm nằm giữa và cách đều $$AB$$ và tiếp tuyến đó.

**Bài toán 2.** Với $$a \in \mathbb{R}$$, đặt $$M(a) = \max_{[-1; 2]} \lvert -9x^2 + 4x + a \rvert$$, tìm $$a$$ để $$M(a)$$ đạt GTNN.
*Lời giải.* Đặt $$y = -9x^2 + 4x$$ với $$x \in [-1; 2] \implies y \in \left[-28; \frac{4}{9}\right]$$. Xét $$f(y) = y + a$$, ta có:

$$2M \ge \lvert f(-28) \rvert + \left\lvert f\left(\frac{4}{9}\right) \right\rvert \ge \left\lvert -28 + a - a - \frac{4}{9} \right\rvert = \frac{256}{9} \implies M \ge \frac{128}{9}.$$

Dấu bằng đạt được khi $$a = \frac{124}{9}$$.

**Bài toán 3.** Tìm $$\min$$ của $$\max_{x \in [0; 2]} \lvert 3x + m \rvert$$. *Đáp số:* $$\min = 4$$ khi $$m = -5$$.

**Bài toán 4.** Tìm $$\min$$ của $$\max_{x \in [0; 2]} \left\lvert \frac{x^2 + 2x - 1}{x + 1} + m \right\rvert$$. *Đáp số:* $$\min = \frac{5}{3}$$ khi $$m = \frac{2}{3}$$.

Xét minh họa hình học cho hướng giải tích:

![Hình 15.4](/public/epsilon/so-14/figures/fig15-4.svg)

**Bài toán 5.** Với $$a, b \in \mathbb{R}$$, đặt $$M(a, b) = \max_{[1; 2]} \left\lvert \frac{1}{x} - (ax + b) \right\rvert$$, tìm GTNN của $$M(a, b)$$.

*Lời giải.* Đặt $$f(x) = \frac{1}{x}$$, $$A(1; 1)$$ và $$B\left(2; \frac{1}{2}\right)$$. Phương trình $$AB: y = -\frac{1}{2}x + \frac{3}{2}$$. Tiếp tuyến song song với $$AB$$ tại $$x_0 \in [1; 2]$$ thỏa mãn $$-\frac{1}{x_0^2} = -\frac{1}{2} \implies x_0 = \sqrt{2}$$, có phương trình $$(d): y = -\frac{1}{2}x + \sqrt{2}$$. Đường thẳng cách đều $$AB$$ và $$(d)$$ cho giá trị nhỏ nhất $$\min M(a, b) = \frac{1}{2}\left\lvert \sqrt{2} - \frac{3}{2} \right\rvert = \frac{3}{4} - \frac{\sqrt{2}}{2}$$ khi $$a = -\frac{1}{2}, b = \frac{3}{4} + \frac{\sqrt{2}}{2}$$.

**Bài toán 6.** Với $$a, b \in \mathbb{R}$$, đặt $$M(a, b) = \max_{[-1; 4]} \lvert x^2 - (ax + b) \rvert$$. *Đáp số:* $$a = 3, b = \frac{7}{8}$$, $$\min = \frac{25}{8}$$.

**Bài toán 7.** Với $$a, b \in \mathbb{R}$$, đặt $$M(a, b) = \max_{[0; 1]} \left\lvert \frac{x^2 + 2x - 1}{x + 1} - (ax + b) \right\rvert$$. *Đáp số:* $$a = 2, b = \frac{1}{2} - \sqrt{2}$$, $$\min = \sqrt{2} - \frac{3}{2}$$.

**Bài toán 8 (Hướng tới VN TST 2011).** Tìm số $$m$$ nhỏ nhất sao cho từ ba số thực bất kỳ thuộc đoạn $$[0; 1]$$ luôn tìm được hai số $$x, y$$ sao cho $$0 \le xy(x - y) \le m$$ (tức $$\lvert xy(x-y) \rvert \le m$$).
*Lời giải.* Với $$a \le b \le c$$ trong $$E = [0, 1]$$, ta có $$\min_{\{x,y\} \subset \{a,b,c\}} \lvert xy(x-y) \rvert = \min\{ab(b-a), bc(c-b)\} \le \min\left\{\frac{b^3}{4}, b(1-b)\right\}$$. Giải $$\frac{b^3}{4} = b(1-b)$$ được $$b_1 = -2 + \sqrt{8}$$, từ đó tìm được $$m = 10\sqrt{2} - 14$$.

---

### 1.8. Về bài tổ hợp trong đề Ninh Bình

**Bài toán 1.** Viện toán cao cấp VIASM tổ chức $$6$$ buổi chuyên đề cho $$n$$ sinh viên mà mỗi buổi có đúng $$100$$ sinh viên tham gia. Biết rằng không có $$2$$ sinh viên nào mà hợp lại tham gia đủ $$6$$ buổi. Tìm giá trị nhỏ nhất của $$n$$.

*Lời giải (Nguyễn Thái Vũ).*
1. Nếu có một sinh viên học $$5$$ buổi, vì buổi còn lại có $$100$$ người học nên tồn tại hai người hợp lại đủ $$6$$ buổi, mâu thuẫn.
2. Nếu có một sinh viên học $$4$$ buổi, $$2$$ tập hợp sinh viên học $$2$$ buổi còn lại phải rời nhau, suy ra số sinh viên tối thiểu là $$1 + 100 + 100 = 201$$.
3. Với $$n = 200$$, chia thành $$10$$ nhóm $$20$$ người, mỗi nhóm học một trong $$10$$ tổ hợp $$3$$ buổi không bù nhau (trong $$C_6^3 = 20$$ tổ hợp). Khi đó mỗi buổi có $$5 \times 20 = 100$$ sinh viên và không có $$2$$ người nào học đủ $$6$$ buổi. Vậy $$\min n = 200$$.

Các bài toán liên quan về đếm bằng hai cách và nguyên lý Dirichlet:

**Bài toán 2 (IMC 2002).** Lớp học có $$200$$ học sinh giải $$6$$ bài toán, mỗi bài có ít nhất $$120$$ học sinh giải được. Chứng minh có $$2$$ học sinh hợp tác giải hết $$6$$ bài.
*Lời giải.* Đếm số bộ $$(\{A, B\}, C)$$ mà $$A, B$$ cùng không giải được bài $$C$$: $$C_{200}^2 \le S \le 6 \cdot C_{80}^2$$, vô lý. (Hoặc dùng Dirichlet chọn học sinh giỏi nhất giải ít nhất $$4$$ bài, loại đi cùng $$4$$ bài đó, học sinh tiếp theo giải cả $$2$$ bài còn lại).

**Bài toán 3 (VN TST 2015).** Có $$100$$ thí sinh và $$25$$ giám khảo, mỗi thí sinh được hỏi bởi ít nhất $$10$$ giám khảo. Chứng minh có $$7$$ giám khảo hợp tác hỏi hết $$100$$ thí sinh.

**Bài toán 4 (IMC 2013).** Trường có $$2n$$ học sinh ($$n \ge 2$$). Mỗi tuần có $$n$$ học sinh đi dã ngoại. Hai học sinh tùy ý đều có ít nhất $$1$$ chuyến đi chung. Hỏi có ít nhất bao nhiêu chuyến đi? *Đáp số:* $$6$$.

**Bài toán 5.** Câu lạc bộ có $$n$$ thành viên tham gia $$12$$ buổi chuyên đề, mỗi buổi có $$24$$ thành viên, hai thành viên bất kỳ tham gia chung không quá $$1$$ buổi. Tìm GTNN của $$n$$ (và câu hỏi tương tự với $$(10, 7)$$).
*Gợi ý.* Với $$\sum a_i = 288$$ và $$\sum a_i(a_i - 1) \le 2 C_{12}^2 = 132 \implies \sum a_i^2 \le 420$$, dùng $$a_i^2 \ge 3a_i - 2$$ thu được $$n \ge 222$$. Với $$(10, 7)$$, dùng $$a_i^2 \ge 5a_i - 6$$ thu được $$n \ge 32$$.

---

### 1.9. Về bài số học trong đề TP.HCM

**Bài toán 1.** Tồn tại hay không một hoán vị $$(a_1, a_2, \ldots, a_{164})$$ của $$\{1, 2, \ldots, 164\}$$ thỏa mãn với mỗi $$i \in \{1, 2, \ldots, 164\}$$ luôn tồn tại $$b_i \in \{0, 1, \ldots, 40\}$$ sao cho:

$$a_1 + a_2 + \cdots + a_i \equiv b_i^2 \pmod{41}?$$

*Các cách giải tiêu biểu:*
- *Cách 1 & 2 (xây dựng tường minh / dùng căn nguyên thủy $$6 \pmod{41}$$):* Chia $$40$$ số dư khác $$0$$ thành $$10$$ bộ $$4$$ số dạng $$(r_{2k}, r_{2k-1}, r_{20+2k-1}, r_{20+2k})$$ với $$r_k \equiv 6^k \pmod{41}$$.
- *Cách 3 (dùng lũy thừa bậc 3):* Vì $$p = 41 = 3k + 2$$ nên $$\{1^3, 2^3, \ldots, 41^3\}$$ là hệ thặng dư đầy đủ mod $$41$$. Chọn $$a_i \equiv i^3 \pmod{41}$$ thì tổng đầu là $$\sum_{j=1}^k j^3 = \left(\frac{k(k+1)}{2}\right)^2$$ luôn là số chính phương.
- *Cách 4 (đơn giản nhất):* Vì $$1 + 3 + 5 + \cdots + (2k - 1) = k^2$$, xếp các số lẻ từ $$1$$ đến $$41$$, rồi các số chẵn từ $$2$$ đến $$40$$, tiếp tục các số lẻ từ $$43$$ đến $$81$$, ... cứ thế.

Từ cách 4, tập các số nguyên dương $$n$$ tồn tại hoán vị tương ứng mod $$n$$ gồm $$n = 2$$ và mọi số có ước nguyên tố lẻ (tức không phải lũy thừa của $$2$$ lớn hơn $$2$$).

**Bài toán 2.** Cho dãy số $$(a_n)$$ thỏa mãn $$a_1 = 1, a_2 = 2, a_3 = 15$$ và $$a_{n+3} = 2a_{n+2}^3 - a_{n+1} - a_n^3$$. Chứng minh tồn tại hai số hạng liên tiếp của dãy chia hết cho $$1019$$.
*Lời giải.* Vì $$1019$$ là số nguyên tố dạng $$3k+2$$ nên phép lập phương là song ánh mod $$1019$$, suy ra dãy tuần hoàn từ đầu và tính ngược được $$a_0 \equiv a_{-1} \equiv 0 \pmod{1019}$$.

**Bài toán 3 (APMO).** Tìm tất cả số nguyên dương $$n$$ sao cho tồn tại hoán vị $$\{a_1, \ldots, a_n\}$$ của $$\{1, \ldots, n\}$$ để $$\{a_1 + 1, \ldots, a_n + n\}$$ và $$\{a_1 - 1, \ldots, a_n - n\}$$ cũng là hệ thặng dư đầy đủ mod $$n$$.
*Lời giải.* Xét tổng bậc nhất và tổng bình phương mod $$n$$ suy ra $$\gcd(n, 6) = 1$$. Với $$\gcd(n, 6) = 1$$, chọn $$a_i \equiv 2i \pmod{n}$$ thỏa mãn.

---

## 2. Đề thi thử VMO và đáp án chi tiết

### 2.1. Đề số 1

#### 2.1.1. Đề thi

**Bài toán 1.** Cho dãy số $$(a_n), (b_n)$$ xác định bởi $$a_0, b_0 \in \mathbb{R}$$ và với mỗi $$n \ge 0$$, các số hạng $$a_{n+1}, b_{n+1}$$ được xác định theo $$a_n, b_n$$ bởi một trong hai cách:
- i) $$a_{n+1} = \frac{2018 a_n}{2019}$$, $$b_{n+1} = 1 - \frac{a_n}{2019}$$ hoặc
- ii) $$a_{n+1} = a_n^2$$, $$b_{n+1} = a_n$$.

1. Chứng minh rằng nếu $$a_0 \in (-1; 1)$$ thì dãy số $$(a_n)$$ có giới hạn hữu hạn, tìm giới hạn đó.
2. Giả sử $$a_{2018} \le a_0$$, tìm giá trị lớn nhất của tổng $$S = b_1 + b_2 + \cdots + b_{2018}$$.

**Bài toán 2.** Cho tam giác $$ABC$$ nhọn, không cân, nội tiếp trong đường tròn $$(O)$$. Một đường tròn $$(O')$$ thay đổi, luôn đi qua $$B, C$$ và cắt các cạnh $$AB, AC$$ theo thứ tự ở $$D, E$$. Gọi $$D', E'$$ lần lượt là các điểm đối xứng với $$D, E$$ qua trung điểm các cạnh $$AB, AC$$.
1. Chứng minh rằng trung điểm $$D'E'$$ luôn thuộc một đường thẳng cố định.
2. Trên cung nhỏ và cung lớn $$BC$$ của $$(O)$$, lần lượt lấy các điểm $$R, S$$ sao cho $$(DER), (DES)$$ tiếp xúc trong với $$(O)$$. Phân giác trong của các góc $$BRC, BSC$$ cắt nhau ở $$K$$. Chứng minh rằng đường tròn $$(DEK)$$ luôn tiếp xúc với đường thẳng $$BC$$.

**Bài toán 3.** Đa thức $$f(x)$$ hệ số thực được gọi là "đẹp" nếu có thể biểu diễn thành $$f(x) = (P(x))^3 - (Q(x))^2$$, trong đó $$P(x), Q(x)$$ là các đa thức hệ số thực.
1. Chứng minh rằng $$f(x) = 2018x^2 - 2019$$ là đa thức đẹp.
2. Hỏi có tồn tại hay không đa thức $$f(x)$$ bậc nhất là đa thức đẹp?

**Bài toán 4.** Một bảng ô vuông kích thước $$2019 \times 2019$$ được phủ kín bởi các hình: chữ L, vuông và chữ Z như bên dưới (có thể xoay hình tùy ý nhưng không được đè lên nhau).

![Hình 15.6](/public/epsilon/so-14/figures/fig15-6.svg)

1. Hỏi có thể phủ được bảng hay không nếu không sử dụng hình vuông $$2 \times 2$$ nào?
2. Chứng minh rằng trong mọi cách phủ, ta đều cần dùng ít nhất $$4039$$ hình chữ L.

**Bài toán 5.** Cho các số thực $$x, y, z$$ thỏa mãn đồng thời các điều kiện $$0 < z \le y \le x \le 8$$ và $$3x + 4y \ge \max\left\{xy;\, \frac{1}{2}xyz - 8z\right\}$$.
1. Chứng minh rằng $$\frac{8}{x} + \frac{6}{y} + \frac{3}{z} \ge 3$$.
2. Tìm giá trị lớn nhất của biểu thức $$P = x^5 + y^5 + z^5$$.

**Bài toán 6.** Cho tam giác $$ABC$$ nhọn không cân nội tiếp đường tròn $$(O)$$ có $$M, N$$ lần lượt là trung điểm $$AB, AC$$ và $$D$$ là trung điểm cung lớn $$BC$$ của $$(O)$$. Giả sử $$K$$ là một điểm nằm trong tam giác và thỏa mãn $$\angle KAB = 2\angle KBA$$, $$\angle KAC = 2\angle KCA$$.
1. Chứng minh rằng $$KA = KD$$.
2. Giả sử $$AD$$ cắt $$BC$$ ở $$T$$ và $$TM$$ cắt $$(BMC)$$ ở $$R$$, $$TN$$ cắt $$(BNC)$$ ở $$S$$. Gọi $$P$$ là giao điểm của $$KB$$ và $$OM$$, $$Q$$ là giao điểm của $$KC$$ và $$ON$$. Chứng minh rằng trục đẳng phương của hai đường tròn $$(TQR), (TPS)$$ đi qua $$O$$.

**Bài toán 7.** Với các số nguyên $$a, b$$ nguyên tố cùng nhau và $$a > b > 1$$, xét dãy số $$u_n = \varphi\left(a^{2n-1} + b^{2n-1}\right)$$ với $$n = 1, 2, 3, \ldots$$ trong đó $$\varphi(x)$$ là hàm phi Euler.
1. Chứng minh rằng nếu $$p > 3$$ là số nguyên tố lẻ và có số hạng nào đó của dãy trên bằng $$2p$$ thì $$a + b = 2p + 1$$ hoặc $$a + b = 2(2p + 1)$$.
2. Chứng minh rằng $$u_1 u_2 \cdots u_{1009}$$ chia hết cho $$\frac{2018!}{1009!}$$.

#### 2.1.2. Lời giải chi tiết và bình luận

**Bài toán 1.**
1) Nếu $$a_0 = 0$$ thì $$a_n = 0, \forall n$$, giới hạn là $$0$$. Nếu $$a_0 \neq 0$$ thì $$a_n \neq 0, \forall n$$, đặt $$c_n = \lvert a_n \rvert \in (0; 1)$$ có $$c_{n+1} = \frac{2018}{2019}c_n$$ hoặc $$c_{n+1} = c_n^2$$. Suy ra $$c_{n+1} < c_n$$ và bị chặn dưới bởi $$0$$ nên có giới hạn $$L \in [0; 1)$$. Cho $$n \to +\infty$$ được $$L = \frac{2018}{2019}L$$ hoặc $$L = L^2$$, suy ra $$L = 0$$, kéo theo $$\lim a_n = 0$$.

2) Ở trường hợp i), $$b_{n+1} - a_{n+1} = 1 - a_n$$. Ở trường hợp ii), $$b_{n+1} - a_{n+1} = a_n - a_n^2 \le 1 - a_n$$ (vì $$(a_n - 1)^2 \ge 0$$). Trong mọi trường hợp luôn có $$b_{n+1} \le 1 + (a_{n+1} - a_n)$$. Cộng lại từ $$0$$ đến $$2017$$:

$$S = \sum_{n=1}^{2018} b_n \le 2018 + a_{2018} - a_0 \le 2018.$$

Giá trị lớn nhất của $$S$$ là $$2018$$, đạt được khi $$a_0 = 0$$ và luôn chọn quy tắc i).

**Bài toán 2.**
1) Gọi $$M, N, P, Q$$ lần lượt là trung điểm $$BC, D'E', BE', CD'$$ thì $$MPNQ$$ là hình bình hành. Vì $$MP = \frac{1}{2}CE'$$, $$MQ = \frac{1}{2}BD'$$ nên:

$$\frac{MP}{MQ} = \frac{E'C}{BD'} = \frac{AE}{AD} = \frac{AB}{AC}$$

không đổi (do $$DE$$ là đối song của $$BC$$, $$\triangle ADE \sim \triangle ACB$$).

![Hình 15.5](/public/epsilon/so-14/figures/fig15-5.svg)

Tam giác $$MPQ$$ có $$M$$ cố định, hai cạnh song song với $$AC, AB$$ và tỷ lệ không đổi nên đường trung tuyến $$MN$$ có phương không đổi. Đó chính là đường thẳng cố định cần tìm.

2) Xét ba đường tròn $$(DER), (O), (O')$$ có các trục đẳng phương là $$DE, BC$$ và tiếp tuyến của $$(O)$$ tại $$R$$ nên đồng quy tại $$T$$. Tương tự tiếp tuyến của $$(O)$$ tại $$S$$ cũng qua $$T$$. Suy ra $$BRCS$$ điều hòa nên $$\frac{SB}{SC} = \frac{RB}{RC}$$, kéo theo giao điểm $$K$$ của hai phân giác trong góc $$BRC, BSC$$ nằm trên $$BC$$. Ta có $$\angle TSK = \angle TSB + \angle BSK = \angle BCS + \angle CSK = \angle TKS$$ nên $$TS = TK$$. Do đó $$TK^2 = TS^2 = TB \cdot TC = TD \cdot TE$$, suy ra $$(DEK)$$ tiếp xúc với $$BC$$ tại $$K$$.

**Bài toán 3.**
1) Chọn $$P(x) = a^2 x^2 + b, Q(x) = a^3 x^3 + cx$$. Khai triển và đồng nhất hệ số được:

$$\begin{cases} 3a^4 b - 2a^3 c = 0 \\ 3a^2 b^2 - c^2 = 2018 \\ b^3 = -2019 \end{cases}$$

Từ phương trình đầu có $$ab = \frac{2}{3}c \implies \frac{1}{3}c^2 = 2018 \implies c^2 = 6054$$. Tính được $$b, c$$ và $$a \neq 0$$, vậy $$f(x)$$ đẹp.

2) Giả sử $$P^3(x) - Q^2(x) = mx + n$$ ($$m \neq 0$$). Đặt $$u = \deg P, v = \deg Q$$ thì $$3u = 2v$$ nên $$u < v$$. Đạo hàm hai vế được $$3P^2(x)P'(x) - 2Q(x)Q'(x) = m$$, suy ra $$P^2(x) \mid (2Q(x)Q'(x) + m)$$. Kết hợp $$P^2(x) \mid (Q^2(x) + mx + n)$$, ta có:

$$R(x) = Q(x)\big[2Q(x)Q'(x) + m\big] - 2Q'(x)\big[Q^2(x) + mx + n\big] = m Q(x) - 2Q'(x)(mx + n)$$

chia hết cho $$P^2(x)$$. Nếu $$R(x) \equiv 0$$ thì hệ số cao nhất cho $$m\alpha - 2vm\alpha = 0 \implies 2v = 1$$, vô lý. Nếu $$\deg R > 0$$ thì $$v \ge \deg R \ge 2\deg P = 2u = \frac{4}{3}v$$, cũng vô lý. Vậy không tồn tại đa thức bậc nhất đẹp.

**Bài toán 4.**
1) Có thể phủ được. Ta lát được bảng $$9 \times 9$$ bằng các hình chữ L và Z, sau đó dùng bảng $$9 \times 9$$ ở góc trên trái mở rộng ra bảng $$2007 \times 2007$$ (vì $$2007 = 9 \times 223$$, hoặc lát các hình chữ nhật $$2 \times 3$$ từ $$2$$ khối L trên phần viền bề rộng $$12$$).

2) Đánh số bảng $$2019 \times 2019$$ theo chu kỳ $$2 \times 2$$ lặp lại (tại ô hàng $$i$$ cột $$j$$ lẻ-lẻ điền $$3$$, các ô còn lại điền $$-1$$):

| 3 | -1 | 3 | -1 | 3 |
| :---: | :---: | :---: | :---: | :---: |
| -1 | -1 | -1 | -1 | -1 |
| 3 | -1 | 3 | -1 | 3 |
| -1 | -1 | -1 | -1 | -1 |
| 3 | -1 | 3 | -1 | 3 |

Mỗi hình vuông $$2 \times 2$$ hoặc chữ Z phủ lên ba số $$-1$$ và một số $$3$$ nên tổng bằng $$0$$. Mỗi hình chữ L phủ tổng bằng $$1$$ hoặc $$-3$$. Gọi $$x, y$$ là số hình chữ L có tổng lần lượt là $$1, -3$$. Tổng tất cả các số trong bảng là:

$$1010 \times (3 \times 1010 - 1 \times 1009) + 1009 \times (-1 \times 2019) = 4039.$$

Suy ra $$x - 3y = 4039$$, nên tổng số hình chữ L là $$x + y \ge x - 3y = 4039$$.

**Bài toán 5.**
1) Theo giả thiết $$3x + 4y + 8z \ge \frac{1}{2}xyz \implies \frac{3}{yz} + \frac{4}{zx} + \frac{8}{xy} \ge \frac{1}{2}$$. Áp dụng $$(a + b + c)^2 \ge 3(ab + bc + ca)$$:

$$\left(\frac{8}{x} + \frac{6}{y} + \frac{3}{z}\right)^2 \ge 3\left(\frac{48}{xy} + \frac{18}{yz} + \frac{24}{zx}\right) = 18\left(\frac{3}{yz} + \frac{4}{zx} + \frac{8}{xy}\right) \ge 9 \implies \frac{8}{x} + \frac{6}{y} + \frac{3}{z} \ge 3.$$

2) Có $$\frac{8}{x} \ge 1$$, $$\frac{8}{x} + \frac{6}{y} \ge 2$$ (vì $$x \le 8$$ và $$y \le x$$ nên nếu $$y < 6$$ hoặc $$xy \le 48$$ thì kiểm tra từ $$3x + 4y \ge xy \implies \frac{4}{x} + \frac{3}{y} \ge 1 \implies \frac{8}{x} + \frac{6}{y} \ge 2$$). Dùng khai triển Abel:

$$8^5 + 6^5 + 3^5 = (x^5 - y^5)\left(\frac{8}{x}\right)^5 + (y^5 - z^5)\left[\left(\frac{8}{x}\right)^5 + \left(\frac{6}{y}\right)^5\right] + z^5\left[\left(\frac{8}{x}\right)^5 + \left(\frac{6}{y}\right)^5 + \left(\frac{3}{z}\right)^5\right]$$

$$\ge (x^5 - y^5) + 2(y^5 - z^5) + 3z^5 \ge x^5 + y^5 + z^5.$$

(vì theo BĐT lũy thừa trung bình $$\frac{a^5 + b^5}{2} \ge \left(\frac{a+b}{2}\right)^5 \ge 1$$ với $$a+b \ge 2$$, tức $$a^5 + b^5 \ge 2$$ và tương tự $$a^5+b^5+c^5 \ge 3$$). Vậy $$\max P = 8^5 + 6^5 + 3^5 = 40787$$ khi $$x = 8, y = 6, z = 3$$.

**Bài toán 6.**
1) Trên $$AB, AC$$ lấy $$E, F$$ sao cho $$KA = KE = KF$$. Khi đó $$\angle KAE = 2\angle KBA = \angle KEA$$ nên $$EK = EB$$, tương tự $$FK = FC$$. Vì $$DB = DC$$ và $$\angle DBE = \angle DCF$$ nên $$\triangle DBE = \triangle DCF$$, suy ra $$\angle DEA = \angle DFA$$ hay $$D \in (AEF)$$. Mà $$K$$ là tâm $$(AEF)$$ nên $$KA = KD$$.

![Hình 15.7](/public/epsilon/so-14/figures/fig15-7.svg)

2) Vì $$P \in OM$$ nên $$PA = PB$$, kéo theo $$AP$$ là phân giác $$\angle KAB$$; tương tự $$AQ$$ là phân giác $$\angle KAC$$. Theo tính chất phân giác:

$$\frac{PK}{PB} = \frac{AK}{AB}, \quad \frac{QK}{QC} = \frac{AK}{AC}, \quad \frac{TB}{TC} = \frac{AB}{AC}.$$

Theo định lý Menelaus trong tam giác $$KBC$$, ta có $$P, Q, T$$ thẳng hàng. Ngoài ra $$KA$$ là tiếp tuyến chung của $$(ABP)$$ và $$(ACQ)$$ nên $$KA^2 = KP \cdot KB = KQ \cdot KC$$, suy ra $$BPQC$$ nội tiếp. Gọi $$L$$ là giao điểm thứ hai của $$TO$$ và $$(BOC)$$ thì $$TL \cdot TO = TB \cdot TC$$. Qua phép nghịch đảo $$\Omega$$ tâm $$T$$ phương tích $$\mathcal{P}_{T/(O)}$$: $$O \leftrightarrow L, N \leftrightarrow S, Q \leftrightarrow P$$ (cụ thể hơn xét $$M, N$$ với $$R, S$$ và $$P, Q$$). Vì $$O, N, Q$$ thẳng hàng nên $$(SPL)$$ qua $$T$$ hay $$(SPT)$$ qua $$L$$. Tương tự $$(RQT)$$ cũng qua $$L$$, nên trục đẳng phương là $$TL$$ đi qua $$O$$.

**Bài toán 7.**
1) Chứng minh nhận xét: nếu $$\varphi(x) = 2p$$ ($$p > 3$$ nguyên tố) thì $$x = 2p + 1$$ hoặc $$x = 2(2p + 1)$$. Thay vào $$\varphi(a^{2n-1} + b^{2n-1}) = 2p$$, nếu $$n > 1$$ thì $$a^{2n-1} + b^{2n-1}$$ chia hết cho $$a + b$$ với $$2 < a + b < \frac{a^{2n-1} + b^{2n-1}}{2}$$, mâu thuẫn với việc $$x$$ chỉ có dạng $$q$$ hoặc $$2q$$ ($$q = 2p+1$$ nguyên tố). Do đó $$n = 1$$ và $$a + b = 2p + 1$$ hoặc $$a + b = 2(2p + 1)$$.

2) Chứng minh bổ đề: với $$\gcd(a, b) = 1$$ và $$n \in \mathbb{Z}^+$$ thì $$2n \mid \varphi(a^n + b^n)$$. Thật vậy, $$c = 2n$$ là số nguyên dương nhỏ nhất để $$a^c - b^c \equiv 0 \pmod{a^n + b^n}$$, và mọi $$c$$ thỏa mãn đều chia hết cho $$2n$$. Theo định lý Euler, $$a^{\varphi(a^n+b^n)} - b^{\varphi(a^n+b^n)}$$ chia hết cho $$a^n + b^n$$ nên $$2n \mid \varphi(a^n + b^n)$$. Áp dụng cho $$n = 1, 3, \ldots, 2017$$, ta có:

$$u_1 u_2 \cdots u_{1009} \vdots \left(2 \cdot 1\right)\left(2 \cdot 3\right) \cdots \left(2 \cdot 2017\right) = 2^{1009} \cdot 1 \cdot 3 \cdots 2017 = \frac{2018!}{1009!}.$$

---

### 2.2. Đề số 2

#### 2.2.1. Đề thi

**Bài toán 1.** Cho dãy số $$(u_n)$$ xác định bởi:

$$\begin{cases} u_0 = 2, \quad u_1 = 4\sqrt{2}, \\ u_{n+2} = 4\sqrt{2}\,u_{n+1} - 7u_n, \quad n \ge 0. \end{cases}$$

1. Chứng minh rằng phương trình $$u_{2018} \cdot x^4 + 2019 = u_{2018} \cdot x^2 + 4u_{2019} \cdot x$$ (ẩn $$x$$) có hai nghiệm thực phân biệt thuộc miền $$(0; 2\sqrt{2})$$.
2. Tìm tất cả các số thực $$\alpha$$ sao cho dãy số $$(v_n)$$ xác định bởi:
   $$v_n = C_n^0 u_n + \alpha C_n^1 u_{n-1} + \alpha^2 C_n^2 u_{n-2} + \cdots + \alpha^n C_n^n u_0, \quad \forall n \ge 0$$
   có giới hạn hữu hạn.

**Bài toán 2.** Cho một mảnh giấy hình đa giác đều $$(H)$$ có $$12$$ cạnh. Người ta cắt $$(H)$$ thành các mảnh giấy nhỏ hơn sao cho tất cả các mảnh thu được đều là hình bình hành.
1. Chứng minh rằng trong các mảnh giấy đó, luôn tìm được $$3$$ mảnh giấy có hình chữ nhật.
2. Hỏi số lượng mảnh giấy cắt ra được ít nhất là bao nhiêu?

**Bài toán 3.** Với các số thực $$m, n$$, giả sử tồn tại hàm số $$f: \mathbb{R} \to \mathbb{R}$$ thỏa mãn $$f(x + m \cdot f(xy)) = f(x) + n \cdot x f(y)$$ với mọi $$x, y \in \mathbb{R}$$.
1. Chứng minh rằng nếu $$f$$ là hàm toàn ánh và $$f(1) = 1$$ thì phải có $$m = n$$.
2. Ứng với $$m = n = 2018$$, tìm tất cả các hàm số thỏa mãn đề bài.

**Bài toán 4.** Trên đường tròn $$(O)$$, cho hai điểm $$B, C$$ cố định và $$A$$ thay đổi sao cho tam giác $$ABC$$ không cân. Gọi $$I$$ là tâm đường tròn nội tiếp tam giác $$ABC$$ và $$AI$$ cắt $$BC$$ ở $$D$$. Đường tròn $$(BID)$$ cắt $$AB$$ ở $$E \neq B$$ và đường tròn $$(CID)$$ cắt $$AC$$ ở $$F \neq C$$. Gọi $$M, N$$ là giao điểm của $$BI, DE$$ và $$CI, DF$$. Gọi $$J$$ là giao điểm của $$BF, CE$$ và $$T$$ là trung điểm $$AJ$$.
1. Chứng minh rằng đường trung tuyến và đường cao đỉnh $$I$$ của tam giác $$IMN$$ luôn đi qua các điểm cố định khi $$A$$ thay đổi.
2. Đường tròn qua $$E, J$$ và tiếp xúc với $$AJ$$ cắt $$ET$$ ở $$P$$, đường tròn qua $$F, J$$ và tiếp xúc với $$AJ$$ cắt $$FT$$ ở $$Q$$. Phân giác góc $$APJ, AQJ$$ cắt $$AJ$$ ở $$R, S$$ và $$RB$$ cắt $$SC$$ ở $$X$$, $$RC$$ cắt $$SB$$ ở $$Y$$. Chứng minh rằng tâm các đường tròn $$(AXY), (AMN), (APQ)$$ thẳng hàng.

**Bài toán 5.** Cho $$n$$ là số nguyên dương. Một con ếch nhảy theo chiều dương trên trục số, qua các điểm có tọa độ $$\{0, 1, 2, \ldots, n\}$$, bắt đầu ở $$0$$, kết thúc ở $$n$$ sao cho mỗi bước nhảy có độ dài là $$1$$ hoặc $$2$$. Hai đường đi của ếch được gọi là khác nhau nếu chúng có một vị trí nào đó khác nhau.
1. Chứng minh rằng ếch có đúng $$F_n$$ đường đi khác nhau nếu ở bước đầu tiên, nó nhảy đến $$1$$ (trong đó $$(F_n)$$ là dãy Fibonacci).
2. Một đàn ếch gồm $$m$$ con có đặc điểm là $$2$$ con bất kỳ có các đường đi khác nhau nhưng trên các đường đi đó luôn có $$2$$ vị trí liên tiếp giống nhau. Tìm giá trị lớn nhất của $$m$$.

**Bài toán 6.** Cho tam giác nhọn không cân $$ABC$$ nội tiếp đường tròn $$(O)$$, ngoại tiếp đường tròn $$(I)$$. Gọi $$A_1$$ là trung điểm cung $$BAC$$ của $$(O)$$ và $$IA_1$$ cắt $$BC$$ ở $$A_2$$, cắt $$(O)$$ ở $$A'$$.
1. Chứng minh rằng $$AA'$$ đi qua một giao điểm của $$(I)$$ với đường tròn đường kính $$IA_2$$.
2. Định nghĩa tương tự với các điểm $$B_2, C_2$$. Chứng minh rằng $$AA_2, BB_2, CC_2$$ đồng quy tại một điểm nằm trên $$OI$$.

**Bài toán 7.** Cho các số nguyên dương $$a, b$$ nguyên tố cùng nhau. Số nguyên dương $$n$$ được gọi là "liên kết" với cặp số $$(a, b)$$ nếu phương trình $$ax + by = n$$ có nghiệm nguyên không âm $$(x, y)$$. Số nghiệm của phương trình đó được gọi là "hệ số liên kết".
1. Chứng minh rằng nếu số nguyên dương $$n$$ thỏa mãn $$6n < ab$$ và $$n$$ không liên kết với $$(a, b)$$ thì $$2n$$ hoặc $$3n$$ liên kết với $$(a, b)$$.
2. Giả sử $$2018ab < n < 2019ab$$ và $$n$$ liên kết với $$(a, b)$$. Chứng minh rằng hệ số liên kết của $$n$$ với $$(a, b)$$ chỉ có thể nhận các giá trị là $$2018$$ hoặc $$2019$$.

#### 2.2.2. Lời giải chi tiết và nhận xét

**Bài toán 1.**
1) Đặt $$c_1 = 2\sqrt{2} + 1, c_2 = 2\sqrt{2} - 1$$ thì $$u_n = c_1^n + c_2^n$$. Suy ra dãy $$\frac{u_{n+1}}{u_n}$$ đồng biến và $$2\sqrt{2} = \frac{u_1}{u_0} < \frac{u_{n+1}}{u_n} < c_1 = 2\sqrt{2} + 1$$. Xét $$f(x) = u_{2018}x^4 + 2019 - u_{2018}x^2 - 4u_{2019}x$$ thì $$f(0) > 0$$, $$f(\sqrt{2}) < 0$$, $$f(2\sqrt{2}) > 0$$ nên $$f(x) = 0$$ có ít nhất hai nghiệm phân biệt trong $$(0; 2\sqrt{2})$$ (và thực tế có đúng hai nghiệm do $$f''(x) = 12u_{2018}x^2 - 2u_{2018}$$ đổi dấu đúng một lần trên khoảng này).

2) Dùng nhị thức Newton: $$v_n = (c_1 + \alpha)^n + (c_2 + \alpha)^n$$. Để $$(v_n)$$ hội tụ cần $$\lvert c_1 + \alpha \rvert \le 1$$ và $$\lvert c_2 + \alpha \rvert \le 1$$, giải ra được duy nhất $$\alpha = -2\sqrt{2}$$. Thử lại khi $$\alpha = -2\sqrt{2}$$ thì $$v_n = 1 + (-1)^n$$ không hội tụ. Vậy không tồn tại $$\alpha$$ thỏa mãn.

**Bài toán 2.**
1) Hai hình bình hành kề nhau khi và chỉ khi có một cặp cạnh song song. Từ một cạnh bất kỳ của đa giác $$12$$ cạnh có thể đi tới cạnh đối diện qua một dãy các hình bình hành liên tiếp có cạnh song song với cặp cạnh đó. Vì các cặp cạnh đối diện $$(1, 7)$$ và $$(4, 10)$$ vuông góc nhau nên hai dãy hình bình hành ứng với hai hướng này phải giao nhau tại một hình chữ nhật. Tương tự với $$(2, 8) \perp (5, 11)$$ và $$(3, 9) \perp (6, 12)$$, suy ra có ít nhất $$3$$ hình chữ nhật.

2) Mỗi cặp hướng không song song $$(i, j)$$ với $$1 \le i < j \le 6$$ ứng với ít nhất một hình bình hành, nên số mảnh ít nhất là $$C_6^2 = 15$$. Cách cắt đạt $$15$$ mảnh như hình minh họa:

![Hình 15.8](/public/epsilon/so-14/figures/fig15-8.svg)

**Bài toán 3.**
1) Nếu $$m = 0$$ thì $$n \cdot x f(y) = 0 \implies n = 0$$. Nếu $$n = 0$$ và $$m \neq 0$$ thì $$f$$ hằng, mâu thuẫn tính toàn ánh. Nếu $$mn \neq 0$$, chọn $$x_0$$ sao cho $$f(x_0) = 0$$, thay $$x = x_0, y = 1$$ được $$x_0 = 0 \implies f(0) = 0$$. Thay $$x = 1$$ được $$f(1 + mf(y)) = 1 + nf(y)$$; vì $$f$$ toàn ánh nên $$f$$ tuyến tính dạng $$f(t) = \frac{n}{m}(t - 1) + 1$$, kết hợp $$f(0) = 0$$ suy ra $$m = n$$.

2) Viết $$f(x + m f(xy)) = f(x) + m x f(y)$$. Cho $$x = y = -\frac{1}{m}$$ suy ra tồn tại $$u$$ sao cho $$f(u) = 0$$. Thay $$x = u, y = 1$$ được $$u f(1) = 0$$.
- Nếu $$f(1) = 0$$: thay $$x = \frac{1}{y}$$ ($$y \neq 0$$) suy ra $$f(y) = 0, \forall y \neq 0$$, và tiếp tục suy ra $$f(x) \equiv 0$$.
- Nếu $$f(1) \neq 0$$ thì $$u = 0 \implies f(0) = 0$$ và $$f\left(\frac{1}{m^2}\right) = \frac{1}{m^2}$$. Bằng các phép thế $$z = x + my f\left(\frac{x}{m^2 y}\right)$$, thu được $$f(y + mf(z)) = f(y + mf(x)) + x$$, kéo theo $$f$$ toàn ánh. Thay $$x = 1$$ suy ra $$f(t) = t + f(1) - 1$$, và thế vào phương trình đầu được $$f(1) = 1$$, tức $$f(x) = x$$.

Vậy có hai nghiệm hàm là $$f(x) = 0$$ và $$f(x) = x$$.

**Bài toán 4.**
1) Dễ thấy $$ID = IE = IF$$ nên $$I$$ là tâm $$(DEF)$$. Do $$ID^2 = IM \cdot IB = IN \cdot IC$$ nên $$BMNC$$ nội tiếp. Khi đó $$MN$$ là đối song của $$BC$$ trong $$\triangle IBC$$, suy ra trung tuyến đỉnh $$I$$ của $$\triangle IMN$$ là đối trung của $$\triangle IBC$$, đi qua giao điểm hai tiếp tuyến của $$(IBC)$$ tại $$B, C$$ (chính là trung điểm cung lớn $$BAC$$ của $$(O)$$). Đường cao đỉnh $$I$$ của $$\triangle IMN$$ đi qua tâm ngoại tiếp $$\triangle IMN$$, chính là trung điểm cung nhỏ $$BC$$ của $$(O)$$.

2) Do $$TA^2 = TJ^2 = TE \cdot TP$$ nên $$E$$ là điểm Humpty trong $$\triangle APJ$$, kéo theo $$ER$$ là phân giác $$\angle AEJ$$; tương tự $$FS$$ là phân giác $$\angle AFJ$$. Lại có $$BEFC$$ nội tiếp $$(O')$$. Bằng tính toán tỷ số sin và bổ đề góc có tổng bằng nhau, ta chứng minh được $$X, Y \in (O')$$. Từ tỷ số kép và tính chất trục đẳng phương của $$(APJF), (AQJE), (O')$$, suy ra $$BC, EF, PQ, XY, MN$$ đồng quy. Gọi $$G$$ là giao điểm khác $$A$$ của $$(AEF)$$ và $$(O')$$ (hoặc $$(O)$$), khi đó ba đường tròn $$(APQ), (AMN), (AXY)$$ cùng đi qua $$A$$ và $$G$$ nên tâm của chúng thẳng hàng.

**Bài toán 5.**
1) Gọi $$a_n$$ là số đường đi của ếch khi bước đầu nhảy đến $$1$$. Ta có $$a_1 = a_2 = 1$$ và $$a_n = a_{n-1} + a_{n-2}$$ với $$n \ge 3$$, suy ra $$a_n = F_n$$.

2) Gọi $$\Omega$$ là tập đường đi của đàn ếch, $$\Omega_0$$ là tập đường đi bắt đầu bằng $$0 \to 1$$. Đặt $$S_1 = \Omega \cap \Omega_0$$ và $$S_2 = \Omega \setminus S_1$$. Với mỗi đường đi $$s \in S_2$$ (bắt đầu bằng $$0 \to 2$$), ta phân hoạch thành các đoạn kiểu $$(m, m+2, m+3, \ldots, m+2k)$$ hoặc $$(m, m+2, m+3, \ldots, m+2k+1)$$ và biến đổi tương ứng thành $$(m, m+1, m+2, m+4, \ldots, m+2k)$$ hoặc $$(m, m+1, m+3, m+5, \ldots, m+2k+1)$$ để được $$f(s) \in \Omega_0$$. Khi đó $$s$$ và $$f(s)$$ không có hai vị trí liên tiếp nào trùng nhau nên $$f(S_2) \cap S_1 = \emptyset$$ và $$f$$ đơn ánh. Do đó $$m = \lvert \Omega \rvert = \lvert S_1 \rvert + \lvert S_2 \rvert \le \lvert \Omega_0 \rvert = F_n$$. Giá trị lớn nhất của $$m$$ là $$F_n$$.

**Bài toán 6.**
1) Gọi $$A_0$$ là trung điểm cung nhỏ $$BC$$ của $$(O)$$ và $$T = A_0 A' \cap BC$$. Ta có $$A_0 A' \cdot A_0 T = A_0 I^2 \implies \angle T I A_0 = 90^\circ$$. Gọi $$M$$ là trung điểm $$BC$$ thì $$T I M A_0$$ nội tiếp; tương tự $$T I D A'$$ nội tiếp.

![Hình 15.9](/public/epsilon/so-14/figures/fig15-9.svg)

Gọi $$D, E, F$$ là tiếp điểm của $$(I)$$ với $$BC, CA, AB$$ và $$S$$ là giao điểm thứ hai của đường tròn đường kính $$IA_2$$ với $$(I)$$. Khi đó $$IS = ID, A_2 S = A_2 D$$ và:

$$\angle SA'A_2 = \angle DA'A_2 = \angle DA'I = \angle DTI = \angle MTI = \angle MA_0 I = \angle AA_0 A_1 = \angle AA'A_2.$$

Do đó $$A, S, A'$$ thẳng hàng.

2) Gọi $$D'$$ là hình chiếu của $$D$$ lên $$EF$$. Theo tính chất hàng điểm điều hòa và biến đổi góc có $$\triangle BFD' \sim \triangle CED'$$, suy ra:

$$\frac{S_{ABD'}}{S_{ACD'}} = \frac{AB \sin \angle BAD'}{AC \sin \angle CAD'} = \frac{AB}{AC} \cdot \frac{D'F}{D'E} = \frac{AB \cdot BD}{AC \cdot CD} = \frac{\sin^2 \frac{C}{2}}{\sin^2 \frac{B}{2}} = \frac{IB^2}{IC^2} = \frac{A_2 B}{A_2 C},$$

nên $$AD'$$ đi qua $$A_2$$. Tương tự gọi $$E', F'$$ là chân đường cao từ $$E, F$$ lên $$FD, DE$$ thì $$E' \in BB_2, F' \in CC_2$$. Vì hai tam giác $$ABC$$ và $$D'E'F'$$ có các cạnh tương ứng song song nên tồn tại phép vị tự tâm $$J$$ biến $$\triangle ABC \to \triangle D'E'F'$$, suy ra $$AA_2, BB_2, CC_2$$ đồng quy tại $$J$$. Tâm vị tự $$J$$ nằm trên đường nối hai tâm ngoại tiếp $$OO'$$, trong đó $$O'$$ là tâm Euler của $$\triangle DEF$$ nên $$O' \in OI$$. Vậy $$J \in OI$$.

**Bài toán 7.**
1) Với nghiệm cơ sở $$(x_0, y_0)$$ thỏa mãn $$-b < x_0 \le b, -a \le y_0 < a$$, nếu $$n$$ không liên kết với $$(a, b)$$ thì giả sử $$x_0 \ge 0, y_0 < 0$$, khi đó $$ab - n = a(b - x_0) + b(-y_0)$$ với $$b - x_0 > 0, -y_0 > 0$$ nên $$ab - n$$ liên kết với $$(a, b)$$. Đặt $$n = ab - pa - qb$$ với $$p, q \in \mathbb{Z}^+$$. Vì $$6n < ab$$ nên $$\frac{p}{b} + \frac{q}{a} > \frac{5}{6}$$. Giả sử $$\frac{p}{b} \ge \frac{q}{a}$$ thì $$\frac{p}{b} \ge \frac{5}{12} > \frac{1}{3}$$. Nếu $$\frac{p}{b} > \frac{1}{2}$$ thì $$2p - b > 0 \implies ab - 2n = a(2p - b) + 2qb$$ liên kết (hay $$2n = \dots$$ kiểm tra lại: từ $$2n = 2ab - 2pa - 2qb = a(2b - 2p) - 2qb$$, chính xác là viết $$n = pa + qb - ab$$ hoặc trong đề: $$2n = 2ab - 2pa - 2qb$$ khi $$p < b/2$$ hay $$ab - 2(ab - pa - qb) = a(2p-b)+2qb$$ tức $$2n = a(2b-2p) - 2qb$$ không trực tiếp cho $$2n$$ dương bằng cách đó; thực ra bổ đề viết $$ab - n = pa + qb \implies n = ab - pa - qb$$, nếu $$2p > b$$ thì $$2n = 2ab - 2pa - 2qb = a(b - (2p-b)) + b(a - 2q)$$, còn trực tiếp hơn dùng bổ đề $$m$$ liên kết khi $$m = \dots$$: ở đây $$2n > 0$$ nên nếu $$2p > b$$ mà $$2q \le a$$ thì chưa chắc, thực tế theo đáp án gốc: xét $$2p - b > 0$$ với $$ab - 2n$$ để xét lại xem $$2n$$ hay $$3n$$ liên kết với $$(a,b)$$ dựa trên modulo $$ab$$).

2) Chứng minh bằng quy nạp theo $$m \in \mathbb{N}$$ rằng nếu $$mab < n < (m+1)ab$$ thì số nghiệm không âm của $$ax + by = n$$ bằng $$m$$ hoặc $$m + 1$$. Với $$m = 0$$ số nghiệm là $$0$$ hoặc $$1$$. Giả sử đúng đến $$m = k$$, xét $$(k+1)ab < n < (k+2)ab$$. Theo kết quả mọi số $$n > ab - a - b$$ đều liên kết và tồn tại duy nhất biểu diễn $$n = ax + by$$ với $$0 \le x < b$$:
- Nếu có nghiệm $$x < b$$ (chú ý khi trừ $$ab$$ xuống $$n - ab$$ thì giảm đi $$b$$ ở $$x$$): mỗi nghiệm với $$x \ge b$$ tương ứng 1-1 với một nghiệm của $$ax' + by = n - ab \in (kab, (k+1)ab)$$ có $$k$$ hoặc $$k+1$$ nghiệm, cộng thêm duy nhất $$1$$ nghiệm có $$0 \le x < b$$, suy ra tổng số nghiệm là $$k + 1$$ hoặc $$k + 2$$.
Áp dụng cho $$m = 2018$$, hệ số liên kết là $$2018$$ hoặc $$2019$$.
