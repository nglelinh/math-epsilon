---
layout: epsilon_article
issue_slug: "so-20"
slug: "08-cac-bai-toan-tap-hop-co-nhieu-dieu-kien"
section: "Chuyên đề Olympic"
title: "Các bài toán tập hợp có nhiều điều kiện"
author: "Võ Thịnh Phát"
pages: "52–63"
year: 2021
lang: vi
permalink: /epsilon/so-20/cac-bai-toan-tap-hop-co-nhieu-dieu-kien/
---

*Võ Thịnh Phát (Trường THPT chuyên Thoại Ngọc Hầu, An Giang, Khóa 2019 – 2022)*

Qua bài viết này, tác giả muốn giới thiệu một lớp các bài toán có chứa một hay nhiều tập hợp có nhiều điều kiện ràng buộc với nhau. Các ràng buộc này có thể là giữa hai tập hợp với nhau hoặc cũng có thể là giữa các phần tử trong cùng một tập hợp. Khi đó, ta cần những nhận xét hay nhìn nhận tinh tế để sử dụng khéo léo các điều kiện đó.

## 1. Kiến thức chuẩn bị

### 1.1. Nguyên lý quy nạp

Ta thường dự đoán các tính chất trong tập hợp, hoặc một nhóm các phần tử có công thức chung thuộc một tập hợp nào đó. Khi đó, công cụ quy nạp hỗ trợ rất đắc lực trong việc chứng minh dự đoán.

Để chứng minh mệnh đề $$P(n)$$ đúng với mọi số tự nhiên $$n$$, ta thực hiện hai bước:

- **Bước cơ sở:** Kiểm tra mệnh đề đúng với $$P(0)$$ (có khi là $$P(1)$$).
- **Bước quy nạp:** Giả sử mệnh đề đúng đến $$n = k$$, tức là $$P(k)$$ đúng. Dựa vào đó, ta sẽ chứng minh $$P(k + 1)$$ cũng đúng.

### 1.2. Phương pháp phản chứng

Cơ sở của phương pháp phản chứng là: $$(A \Rightarrow B) \Leftrightarrow (\overline{B} \Rightarrow \overline{A})$$ với $$A, B$$ là hai khẳng định.

Vậy để chứng minh mệnh đề $$A \Rightarrow B$$, ta sẽ giả sử điều ngược lại với $$B$$, từ đó bằng các lập luận, ta sẽ chỉ ra điều vô lý.

Cụ thể hơn, trong các bài toán tập hợp, để chứng minh $$a \in A$$, ta có thể giả sử $$a \notin A$$, từ đó chỉ ra điều vô lý.

### 1.3. Nguyên lý cực hạn

Trong tập hợp hữu hạn phần tử luôn luôn tồn tại phần tử lớn nhất và phần tử nhỏ nhất.

**Hệ quả:** *Mọi tập con của tập hợp số tự nhiên luôn chứa phần tử nhỏ nhất. Đôi lúc, ta sẽ gọi phần tử nhỏ nhất này ra và làm việc với nó để thu thêm các dữ kiện khác.*

### 1.4. Nguyên lý bao hàm và loại trừ

Cho $$n$$ tập hợp $$A_1, A_2, \dots, A_n$$. Khi đó

$$\lvert A_1 \cup A_2 \cup \dots \cup A_n \rvert = \sum_{i=1}^n \lvert A_i \rvert - \sum_{i < j} \lvert A_i \cap A_j \rvert + \sum_{i < j < t} \lvert A_i \cap A_j \cap A_t \rvert - \dots + (-1)^n \lvert A_1 \cap A_2 \cap \dots \cap A_n \rvert$$

## 2. Bài tập

**Bài 1 (GGTH 2010).** *Tìm tất cả các tập hợp con khác rỗng $$A, B, C$$ của tập hợp các số nguyên dương $$\mathbb{N}^*$$ thỏa mãn điều kiện:*
- *(i) $$A \cap B = B \cap C = C \cap A = \emptyset$$*
- *(ii) $$A \cup B \cup C = \mathbb{N}^*$$*
- *(iii) Nếu $$a \in A, b \in B, c \in C$$ thì $$a + c \in A, b + c \in B, a + b \in C$$.*

*Lời giải.* Do $$A, B, C$$ là các tập con của tập hợp các số nguyên dương nên theo nguyên lý cực hạn thì $$A, B, C$$ sẽ chứa phần tử nhỏ nhất. Gọi $$a, b, c$$ lần lượt là phần tử nhỏ nhất của các tập $$A, B, C$$. Ta sẽ chứng minh $$1 \notin C$$.

Thật vậy, giả sử $$1 \in C$$ thì $$1 + a \in A$$. Từ đó suy ra $$A$$ chứa tất cả các số không nhỏ hơn $$a$$. Tương tự, $$B$$ sẽ chứa tất cả các số không nhỏ hơn $$b$$. Điều này mâu thuẫn vì $$A, B$$ rời nhau. Vậy $$1 \notin C$$.

Khi đó, ta có thể giả sử $$1 \in A$$. Ta sẽ chứng minh $$2 \in B$$. Ta xét các trường hợp sau:

- Nếu $$2 \in C$$ thì $$3 \in A$$. Xét $$b \in B, c \in C$$ thì $$b + c \in B$$ nên suy ra $$b + 2k \in B$$ với $$k \in \mathbb{N}^*$$. Lại chú ý rằng nếu $$b \in B$$ thì do $$1 \in A$$ nên $$b + 2k + 1 \in C$$. Từ đây suy ra $$A$$ hữu hạn, mâu thuẫn.
- Nếu $$2 \in A$$ thì $$1 + c, 2 + c \in A$$ và $$c_1 = 1 + c + b, c_2 = 2 + c + b \in C$$. Rõ ràng $$(c_1, c_2) = 1$$ và ta cũng có $$1 + x c_1 \in A, 1 + y c_2 \in B$$. Theo phương trình Diophante bậc nhất thì rõ ràng tồn tại $$x, y$$ nguyên dương sao cho $$1 + x c_1 = 1 + y c_2 + b$$ (mâu thuẫn).

Từ đó suy ra $$1 \in A, 2 \in B$$ và $$3 \in C$$. Dễ dàng kiểm tra được:

$$A = \{3k + 1 \mid k \in \mathbb{N}^*\}, \; B = \{3k + 2 \mid k \in \mathbb{N}^*\}, \; C = \{3k \mid k \in \mathbb{N}^*\}$$

Vậy $$A, B, C$$ lần lượt là các tập hợp chứa các số dạng $$3k + 1, 3k + 2, 3k$$ hoặc $$3k + 2, 3k + 1, 3k$$ với $$k \in \mathbb{Z}^*$$ theo thứ tự đó. $$\square$$

**Bài 2.** *Cho $$A$$ là tập con của tập hợp các số hữu tỉ dương $$\mathbb{Q}^+$$, thỏa mãn đồng thời các điều kiện sau đây:*
- *(i) $$1 \in A$$*
- *(ii) $$x \in A$$ thì $$x + 1 \in A$$*
- *(iii) Nếu $$x \in A$$ thì $$\frac{1}{x} \in A$$.*

*Chứng minh rằng $$A = \mathbb{Q}^+$$.*

*Lời giải.* Từ các điều kiện của giả thiết, ta thấy $$A$$ chứa các số có dạng $$k, \frac{1}{k}$$ và với mọi $$x \in A$$ thì $$x + k \in A$$ với mọi $$k$$ nguyên dương. Mặt khác, vì hễ $$x$$ thuộc $$A$$ thì $$\frac{1}{x} \in A$$ nên để có điều phải chứng minh, ta chỉ cần chỉ ra rằng với $$p$$ bất kỳ thuộc $$\mathbb{N}^*$$, $$A$$ chứa tất cả các số có dạng $$\frac{p}{q}$$, mà $$q \in \mathbb{N}^*$$ và $$1 < q < p$$.

Thật vậy, xét dãy số $$(x_n)$$ xác định bởi $$x_1 = \frac{p}{q}$$ và với mọi $$n \ge 1$$ thì: $$x_{n+1} = \left\{\frac{1}{x_n}\right\}$$ nếu $$x_n \neq 0$$, ngược lại $$x_{n+1} = 0$$ nếu $$x_n = 0$$.

Ta thấy $$(x_n)$$ là dãy hữu tỉ dương, và nếu tồn tại $$t$$ là số nhỏ nhất sao cho $$x_t = 0$$ thì $$x_n = 0$$ với mọi $$n \ge t$$, đồng thời $$\left\{\frac{1}{x_{t-1}}\right\} = x_t = 0$$, nên $$\frac{1}{x_{t-1}} \in \mathbb{N}^* \subseteq A$$, suy ra $$x_{t-1} \in A$$, từ đó $$x_{t-2} = k + x_{t-1} \in A, k \in \mathbb{N}^*$$ nào đó. Tiếp tục thực hiện tương tự, ta thu được $$x_1 = \frac{p}{q} \in A$$.

Ngược lại, nếu không tồn tại số $$t$$ có tính chất vừa xét thì $$x_n \in (0, 1)$$ với mọi $$n$$. Khi đó, $$q_n$$ là mẫu số của $$x_n$$ khi viết ở dạng phân số tối giản thì $$(q_n)$$ là dãy nguyên dương, vô hạn và giảm ngặt, đây là điều vô lý.

Từ các lập luận trên, ta suy ra $$A = \mathbb{Q}^+$$. $$\square$$

**Bài 3.** *Cho tập hợp $$X = \{1, 2, \dots, 396\}$$. Gọi $$S_1, S_2, \dots, S_k$$ là $$k$$ tập con khác nhau của $$X$$ thỏa mãn đồng thời hai điều kiện sau:*
- *(i) $$\lvert S_1 \rvert = \lvert S_2 \rvert = \dots = \lvert S_k \rvert = 198$$*
- *(ii) $$\lvert S_i \cap S_j \rvert \leqslant 99, \; \forall i, j \in \mathbb{N}^*, 1 \leqslant i < j \leqslant k$$.*

*Chứng minh rằng $$k \leqslant 6^{50}$$.*

*Lời giải.* Từ điều kiện (ii) ta thấy mỗi bộ $$100$$ phần tử chỉ có thể được chứa tối đa trong $$1$$ tập hợp. Ta đếm các bộ $$\{x_1, x_2, \dots, x_{100}, M\}$$, trong đó $$x_i \in X$$ với mọi $$i$$ và $$M$$ là một trong các tập $$S_i$$, $$M$$ chứa $$x_1, x_2, \dots, x_{100}$$.

- Số cách chọn $$M$$ là $$k$$. Số cách chọn $$100$$ phần tử trong $$M$$ là $$C_{198}^{100}$$.
- Số cách chọn $$x_1, x_2, \dots, x_{100}$$ từ $$X$$ là $$C_{396}^{100}$$. Với mỗi bộ $$100$$ phần tử như vậy, có tối đa $$1$$ tập $$S_i$$ thỏa mãn $$S_i$$ chứa $$x_1, x_2, \dots, x_{100}$$.

Do đó, ta có: $$k \cdot C_{198}^{100} \leqslant C_{396}^{100} \Leftrightarrow k \leqslant 6^{50}$$. $$\square$$

**Bài 4.** *Cho tập hợp $$A$$ thỏa mãn $$\mathbb{Z} \subseteq A \subseteq \mathbb{R}$$ và thỏa mãn đồng thời các điều kiện:*
1. *Nếu $$x, y \in A$$ thì $$xy, x + y \in A$$*
2. *$$\sqrt{n} + \sqrt{n + 1} \in A$$ với mọi số tự nhiên $$n$$.*

*Chứng minh $$\frac{1}{(\sqrt{n} + \sqrt{n + 1})^{2021}} \in A$$.*

*Lời giải.* Ta sẽ chứng minh bằng quy nạp $$\sqrt{n} \in A$$ với mọi số tự nhiên $$n$$.

Trước hết $$\sqrt{0} = 0 \in A$$. Giả sử khẳng định đúng đến $$n \geqslant 0$$. Ta có: $$\sqrt{n} + \sqrt{n + 1} \in A$$ và $$-1 \in A, \sqrt{n} \in A$$, nên: $$-\sqrt{n} \in A$$. Suy ra: $$(\sqrt{n} + \sqrt{n + 1}) - \sqrt{n} = \sqrt{n + 1} \in A$$. Theo quy nạp thì khẳng định được chứng minh.

Vì thế với mọi số tự nhiên $$n$$:

$$\sqrt{n + 1} + (-\sqrt{n}) = \frac{1}{\sqrt{n} + \sqrt{n + 1}} \in A$$

Theo (1) thì $$x \in A$$ thì $$x^{2021}$$ cũng thuộc $$A$$. Nên ta có điều phải chứng minh. $$\square$$

**Bài 5 (Hà Nam Ninh 2021).** *Cho tập hợp $$S = \{1, 2, 3, \dots, 2020\}$$. Ta chia $$S$$ thành hai tập con khác rỗng rời nhau $$A$$ và $$B$$ thỏa mãn các điều kiện sau:*
- *(i) $$13 \in A$$*
- *(ii) Nếu $$a \in A, b \in B, a + b \in S$$ thì $$a + b \in B$$.*
- *(iii) Nếu $$a \in A, b \in B, ab \in S$$ thì $$ab \in A$$.*

*a) Chứng minh rằng $$1 \in B$$*

*b) Tìm số phần tử của tập hợp $$A$$.*

*Lời giải.* a) Nhận xét:

- Nếu $$m > n$$ đều thuộc $$A$$ thì $$m - n$$ thuộc $$A$$.
- Nếu $$mn, m \in B$$ thì $$n \in B$$.

Do đó, vì $$B$$ khác rỗng nên $$1 \in B$$.

b) Từ đó, ta suy ra: $$14, 27, \dots, 13k + 1 \in B \; (k = 1, 2, \dots, 155)$$.

Nếu $$2$$ (hoặc $$3, 4, 6$$) thuộc $$A$$ thì $$1$$ thuộc $$A$$. Do đó $$2, 3, 4, 6$$ thuộc $$B$$.

Ta lại có:

$$5 = \frac{40}{2 \cdot 2 \cdot 2}; \; 7 = \frac{14}{2}; \; 8 = \frac{40}{5}; \; 10 = \frac{40}{2 \cdot 2}; \; 11 = \frac{66}{2 \cdot 3}; \; 12 = \frac{144}{2 \cdot 3}$$

đều thuộc $$B$$.

Vậy $$1, 2, 3, \dots, 12$$ thuộc $$B$$. Suy ra: $$14, 15, \dots, 25$$ thuộc $$B$$, từ đó: $$27, 28, \dots, 38$$ thuộc $$B$$.

Do đó: nếu $$n$$ không chia hết cho $$13$$ thì $$n$$ thuộc $$B$$. Mà $$13 \in A$$ nên $$13 \cdot 2, 13 \cdot 3, \dots, 13 \cdot 14$$ đều thuộc $$A$$.

Suy ra: $$13^2 = 13 \cdot 14 - 13 \in A$$. Vậy nếu $$n$$ chia hết cho $$13$$ thì $$n$$ thuộc $$A$$.

Cho nên $$\lvert A \rvert = 155$$. $$\square$$

**Bài 6.** *Cho $$2021$$ số thực dương $$a_1, a_2, \dots, a_{2021}$$ và $$F$$ là một tập con của $$\mathbb{R}$$ thỏa mãn đồng thời các điều kiện sau đây:*
- *(i) $$a_k^2 \in F$$ với mỗi chỉ số $$k$$, đồng thời $$a_1 + a_2 + \dots + a_{2021} \in F$$*
- *(ii) Nếu $$x, y \in F, y \neq 0$$ thì $$x - y \in F$$ và $$\frac{x}{y} \in F$$*

*Chứng minh rằng $$a_k \in F$$ với mỗi chỉ số $$k$$.*

*Lời giải.* Để ý rằng $$0 = a_1^2 - a_1^2 \in F$$, $$1 = \frac{a_1^2}{a_1^2} \in F$$, từ đó cứ $$x \in F$$ thì sẽ phải có được $$-x = 0 - x \in F$$ và với $$x \neq 0, x \in F$$ thì $$\frac{1}{x} \in F$$. Do đó, cứ với $$x, y \in F$$ thì cũng sẽ có $$x + y \in F$$ và $$xy \in F$$.

Ta sẽ chứng minh quy nạp rằng: Với mỗi số nguyên dương $$n$$, các số thực dương $$a_1, a_2, \dots, a_n$$ và $$F$$ là tập con của $$\mathbb{R}$$ thỏa mãn đồng thời các điều kiện dưới đây:

- *(i) $$a_k^2 \in F$$ với mỗi chỉ số $$k$$, đồng thời $$a_1 + a_2 + \dots + a_n \in F$$*
- *(ii) Nếu $$x, y \in F, y \neq 0$$ thì $$x - y \in F$$ và $$\frac{x}{y} \in F$$*

Khi đó, $$a_k \in F$$ với mỗi chỉ số $$k$$.

Thật vậy trường hợp $$n = 1$$ là hiển nhiên. Giả sử khẳng định đúng tới $$n \in \mathbb{N}^*$$, ta xét $$n + 1$$ số thực dương $$a_1, a_2, \dots, a_{n+1}$$ thỏa mãn: $$a_k^2 \in F$$ với mỗi chỉ số $$k$$, đồng thời $$a_1 + a_2 + \dots + a_{n+1} \in F$$. Xét tập $$K$$ xác định như sau:

$$K = \{x + a_1 y : x, y \in F\}$$

Do tính chất của $$F$$ nên với $$u, v \in K$$ ta sẽ có: $$u + v, u - v, uv \in K$$. Bây giờ giả sử $$u, v \in K, v \neq 0$$, ta viết $$v = x + a_1 y$$ với $$x, y \in F$$, ta xét các trường hợp sau:

1. Nếu $$x - a_1 y = 0$$ và $$y \neq 0$$, khi đó $$a_1 = \frac{x}{y} \in F$$ nên $$v = x + a_1 y \in F$$ từ đó ta thấy là $$\frac{1}{v} \in F \subset K$$ do vậy $$\frac{u}{v} = u \cdot \frac{1}{v} \in K$$.
2. Nếu $$y = 0$$ thì $$v = x \in F$$ và $$x \neq 0$$ nên $$\frac{1}{v} \in F \subset K$$ để cũng có $$\frac{u}{v} \in K$$.
3. Nếu $$x - a_1 y \neq 0$$ thế thì $$m = x^2 - a_1^2 y^2 \in F \setminus \{0\}$$ do giả thiết, từ đó sẽ kéo theo $$\frac{x}{m}, \frac{-y}{m} \in F$$ và có $$\frac{1}{v} = \frac{x}{m} - \frac{a_1 y}{m} \in K$$ kéo theo $$\frac{u}{v} \in K$$.

Vậy, cứ với $$u, v \in K$$ thì $$u \pm v \in K, uv \in K$$ và khi $$v \neq 0$$ thì $$\frac{u}{v} \in K$$. Do giả thiết quy nạp và việc $$a_k^2 \in F \subset K$$, $$\sum_{2 \leqslant k \leqslant n+1} a_k = \left(\sum_{1 \leqslant k \leqslant n+1} a_k\right) - a_1 \in K$$ cho nên sẽ có được $$a_k \in K$$ với mỗi $$k > 1$$. Ta viết $$a_2 = s + a_1 t$$, với $$s, t \in F$$ và xét:

- Nếu $$t = 0$$, khi đó $$a_2 = s \in F$$ nên $$\sum_{2 \neq k} a_k \in F$$ và $$a_k^2 \in F$$ với mỗi chỉ số $$k$$, vì thế theo giả thiết quy nạp sẽ có $$a_i \in F$$ với mọi chỉ số $$i$$ từ $$1$$ đến $$n + 1$$.
- Nếu $$s = 0$$, thì $$a_2 = t a_1$$ với $$t \in F$$ và $$t > 0$$ nên

$$\sum_{1 \leqslant k \leqslant n+1} a_k = (1 + t)a_1 + \sum_{2 < k \leqslant n+1} a_k \in F$$

Xét bộ $$((1 + t)a_1, a_3, \dots, a_{n+1})$$ thỏa giả thiết quy nạp (để ý $$(1 + t) \in F$$), vì thế $$a_k \in F$$ với mỗi $$k > 2$$ còn $$a_1 \in F$$ do $$(1 + t)a_1 \in F$$ và $$a_1 = \frac{(t + 1)a_1}{t + 1}$$, từ $$a_1 \in F$$ và $$t \in F$$ ta cũng có $$a_2 = t a_1 \in F$$.

- Nếu $$st \neq 0$$, ta có $$2st \in F \setminus \{0\}, a_2^2, s, t, a_1^2 \in F$$ nên $$a_1 = \frac{a_2^2 - s^2 - t^2 a_1^2}{2st} \in F$$.

Vì $$\sum_{2 \leqslant k \leqslant n+1} a_k = \left(\sum_{1 \leqslant k \leqslant n+1} a_k\right) - a_1 \in F$$, nên bộ $$(a_2, a_3, \dots, a_{n+1})$$ thỏa giả thiết quy nạp, nên có $$a_k \in F$$ với mỗi chỉ số $$k > 1$$.

Các luận xét vừa rồi, cho ta điều cần chứng minh. $$\square$$

**Bài 7 (KHTN 2020).** *Tìm tất cả các tập hợp $$A, B$$ thỏa mãn đồng thời các điều kiện sau:*
- *i. $$A \cup B = \mathbb{Z}$$*
- *ii. Nếu $$x \in A$$ thì $$x - 1 \in B$$*
- *iii. Nếu $$x \in B$$ và $$y \in B$$ thì $$x + y \in A$$*

*Lời giải.* **Trường hợp 1.** Nếu $$0 \in B$$, từ (iii), với $$y = 0$$, ta suy ra với mọi $$x \in B$$ thì $$x \in A$$. Cho nên: $$B \subseteq A$$. Mà $$A \cup B = \mathbb{Z}$$, suy ra: $$A = \mathbb{Z}$$. Kết hợp (ii), suy ra: $$B = \mathbb{Z}$$.

**Trường hợp 2.** Nếu $$0 \notin B \Rightarrow 0 \in A$$. Từ (ii), suy ra: $$-1 \in B$$.

Ta sẽ chứng minh, với $$\forall k \in \mathbb{N}$$ thì: $$2k$$ thuộc $$A$$ nhưng không thuộc $$B$$; $$2k + 1$$ thuộc $$B$$ nhưng không thuộc $$A$$.

Thật vậy, nếu $$1 \in A \Rightarrow 0 \in B$$ (vô lý). Suy ra: $$1 \in B, 1 \notin A$$.

Giả sử khẳng định đúng $$n$$. Khi đó:

Nếu $$2k + 2 \in B$$, vì $$-1 \in B$$, suy ra: $$2k + 1 \in A$$ (vô lý).

Do đó: $$2k + 2 \notin B \Rightarrow 2k + 2 \in A$$. Từ đó: $$2k + 3 \notin A \Rightarrow 2k + 3 \in B$$.

Vậy khẳng định đúng.

Bây giờ, giả sử $$\exists k' < 0$$ mà $$2k' \in B$$. Chọn $$k$$ sao cho $$\lvert k \rvert > \lvert k' \rvert \Rightarrow 2k + 1 + 2k' \in A$$ (vô lý).

Suy ra: $$2k'$$ thuộc $$A$$ nhưng không thuộc $$B$$ với mọi $$k'$$ nguyên âm.

Chứng minh tương tự, $$2k' + 1$$ thuộc $$B$$ nhưng không thuộc $$A$$, với mọi $$k'$$ thuộc $$\mathbb{Z}^-$$.

Vậy: $$(A, B) = (\mathbb{Z}, \mathbb{Z})$$, hoặc $$(A, B) = (2\mathbb{Z}, 2\mathbb{Z} + 1)$$. $$\square$$

**Bài 8.** *Xét tập hợp $$A$$ gồm các số nguyên dương, thỏa mãn đồng thời các điều kiện sau:*
- *(i) Số lớn nhất thuộc $$A$$ là $$100$$;*
- *(ii) Với mỗi số $$x$$ thuộc $$A$$, mà $$x$$ không phải là số nhỏ nhất thuộc $$A$$, luôn tồn tại ba số $$a, b, c$$ (không nhất thiết đôi một khác nhau) thuộc $$A$$ sao cho $$x = a + b + c$$.*

*Hỏi tập $$A$$ có tối đa bao nhiêu phần tử?*

*Lời giải.* Xét tập $$A$$ thỏa mãn các điều kiện của đề bài. Giả sử tập $$A$$ có $$n$$ phần tử, và các phần tử của $$A$$ là $$a_1, a_2, \dots, a_n$$.

Vì $$100 \in A$$ (theo giả thiết), và $$100$$ không chia hết cho $$3$$ nên từ giả thiết (ii) suy ra phải có $$n \geqslant 3$$.

Không mất tính tổng quát giả sử

$$a_1 < a_2 < \dots < a_n \tag{1}$$

Khi đó, theo giả thiết (i), ta được

$$a_n = 100 \tag{2}$$

Với mỗi phần tử $$a_k, 2 \leqslant k \leqslant n$$, theo giả thiết (ii), tồn tại các số $$a, b, c$$ (không nhất thiết đôi một khác nhau) thuộc $$A$$, sao cho:

$$a_k = a + b + c \tag{3}$$

và do (1) nên hiển nhiên phải có

$$a, b, c \in \{a_1, \dots, a_{k-1}\} \tag{4}$$

Từ đó, suy ra: $$a_2 = a_1 + a_1 + a_1 = 3a_1$$.

Giả sử với mọi $$k = 1, 2, \dots, m$$, $$m$$ là một số nguyên dương thỏa mãn $$2 \leqslant m < n$$, đã có: $$a_k = l_k \cdot a_1$$, trong đó $$l_k$$ là các số nguyên dương lẻ. Xét $$a_{m+1}$$. Theo (3) và (4), ta có:

$$a_{m+1} = x + y + z \tag{5}$$

trong đó $$x, y, z$$ là các số (không nhất thiết đôi một khác nhau) thuộc tập hợp $$\{a_1, a_2, \dots, a_m\}$$.

Theo giả sử nêu trên, mỗi số $$x, y, z$$ đều bằng một số lẻ lần $$a_1$$, do đó, từ (5) suy ra: $$a_{m+1}$$ cũng bằng một lẻ lần $$a_1$$.

Vì vậy, theo nguyên lý quy nạp, với mọi $$k = 1, 2, \dots, n$$, $$a_k$$ bằng một lẻ lần $$a_1$$. Nghĩa là, với mọi $$k = 1, 2, \dots, n$$, ta có:

$$a_k = l_k \cdot a_1$$

trong đó $$l_k$$ là các số nguyên dương lẻ.

Do (1) và (2), ta có: $$1 = l_1 < l_2 < \dots < l_n$$ và $$100 = l_n \cdot a_1$$.

Từ đó, suy ra: $$n$$ không vượt quá số các số lẻ trong phạm vi từ $$1$$ đến $$l$$, với $$l$$ là ước dương lẻ lớn nhất của $$100$$; suy ra: $$n \leqslant 13$$.

Xét tập hợp $$A$$ gồm các số: $$a_k = (2k - 1) \cdot 4, k = 1, 2, \dots, 13$$.

Rõ ràng số lớn nhất $$a_{13} = 100$$ và với $$k$$ là số nguyên dương tùy ý thì:

$$a_k = (2k - 1) \cdot 4 = (2(k - 1) - 1) \cdot 4 + 4 + 4 = a_{k-1} + a_1 + a_1.$$

Cho nên tập $$A$$ vừa xét thỏa các điều kiện đề bài. Vậy tập $$A$$ có tối đa $$13$$ phần tử. $$\square$$

**Bài 9.** *Cho $$S = \{1, 2, \dots, 10\}$$. Giả sử tồn tại $$k \geqslant 2$$ tập hợp con $$A_1, A_2, \dots, A_k$$ của $$S$$ sao cho:*
- *(i) $$\lvert A_i \rvert \geqslant 5, \; \forall i = 1, 2, \dots, k$$;*
- *(ii) $$\lvert A_i \cap A_j \rvert \leqslant 2, \; \forall i \neq j$$.*

*Tìm giá trị lớn nhất của $$k$$.*

*Lời giải.* Ta đếm số bộ $$(a, \{A_i, A_j\})$$ thỏa mãn phần tử $$a$$ thuộc hai tập con $$A_i, A_j$$ theo hai cách.

**Cách thứ nhất:** Với mỗi $$a \leqslant 10$$ đặt $$f_a$$ là số tập chứa $$a$$.

Khi đó, số bộ trên là $$\sum_{a=1}^{10} C_{f_a}^2 = \sum_{a=1}^{10} \frac{f_a^2 - f_a}{2}$$.

**Cách thứ hai:** Với mỗi cặp $$\{A_i, A_j\}$$ có không quá $$2$$ phần tử $$a$$ cùng thuộc hai tập này.

Do đó, số bộ không vượt quá $$2C_k^2 = k^2 - k$$.

Từ đó, ta có bất đẳng thức: $$2k^2 - 2k \geqslant \sum_{a=1}^{10} (f_a^2 - f_a)$$.

Đặt $$S = \sum_{a=1}^{10} f_a$$ thì theo bất đẳng thức Cauchy-Schwarz, ta có:

$$2k^2 - 2k \geqslant \frac{S^2}{10} - S = \frac{S(S - 10)}{10}$$

Lại có $$S \geqslant 5k \geqslant 10$$ do mỗi tập hợp có ít nhất $$5$$ phần tử. Vì thế nên

$$2k^2 - 2k \geqslant \frac{5k(5k - 10)}{10}$$

(do $$S - 10 \geqslant 5k - 10, S \geqslant 5k > 0$$) dẫn tới $$k \leqslant 6$$.

Xét $$k = 6$$, ta xây dựng các tập như sau:

$$A_1 = \{1, 2, 3, 4, 5\}, \; A_2 = \{1, 2, 6, 7, 8\}, \; A_3 = \{3, 4, 6, 8, 9\}$$

$$A_4 = \{1, 5, 6, 9, 10\}, \; A_5 = \{2, 4, 7, 9, 10\}, \; A_6 = \{3, 5, 7, 8, 10\}$$

Vậy giá trị lớn nhất cần tìm là $$k = 6$$. $$\square$$

**Bài 10 (USA MO 2001).** *Cho tập $$S \subseteq \mathbb{Z}$$ thỏa mãn:*
- *(i) Tồn tại $$a, b \in S$$ sao cho $$(a, b) = (a - 2, b - 2) = 1$$*
- *(ii) Nếu $$x, y \in S$$ thì $$x^2 - y \in S$$*

*Chứng minh rằng $$S = \mathbb{Z}$$.*

*Lời giải.* Ta sẽ chứng minh $$1 \in S$$. Khi đó ta có $$0 \in S, -1 \in S, -2 \in S$$. Giả sử ta có $$m \in S, \; \forall \lvert m \rvert \leqslant n$$.

Xét $$n + 1$$. Nếu $$n + 1 = t^2$$ thì $$\lvert t \rvert \leqslant n$$, suy ra $$t \in S$$ do đó $$n + 1 = t^2 - 0 \in S$$.

Nếu $$t^2 < n + 1 < (t + 1)^2$$ thì $$n + 1 = t^2 + m \; (0 < m \leqslant 2t)$$, vì thế $$0 < m \leqslant 2t \leqslant t^2 \leqslant n$$ nên $$m \in S, -m \in S$$, hay $$n + 1 = t^2 - (-m) \in S$$. Do vậy ta chỉ cần chứng minh $$1 \in S$$.

Giả sử $$a, b, c \in S$$ khi đó:

$$(a^2 - b^2) + c = a^2 - (b^2 - c) \Rightarrow (a^2 - b^2) + c \in S$$

Từ đó theo quy nạp ta suy ra $$n(a^2 - b^2) + c \in S, \; \forall n \in \mathbb{N}$$. Tương tự:

$$n(a^2 - b^2) + c \in S, \; \forall n \in \mathbb{Z}^-$$

Vậy $$n(a^2 - b^2) + c \in S, \; \forall n \in \mathbb{Z}$$.

Theo điều kiện (i) tồn tại $$a, b \in S$$ sao cho $$(a, b) = (a - 2, b - 2) = 1$$. Đặt $$A = a^2 - b^2, B = a^3(a - 2), C = b^3(b - 2)$$, suy ra $$B = (a^2 - a)^2 - a^2, C = (b^2 - b)^2 - b^2$$. Ta suy ra:

$$c + mA + nB + pC \in S, \; \forall m, n, p \in \mathbb{Z}, c \in S$$

Đặt $$(A, B, C) = d$$. Nếu $$d > 1$$ suy ra tồn tại $$p$$ nguyên tố và $$p \mid d \Rightarrow a^2 - b^2 \vdots p$$ mà $$(a, b) = 1$$ suy ra hoặc $$(a + b) \vdots p$$ hoặc $$(a - b) \vdots p$$. Lại có $$a^3(a - 2) \vdots p \Rightarrow a - 2 \vdots p$$ (ngược lại $$a \vdots p \Rightarrow b \vdots p$$ mâu thuẫn với $$(a, b) = 1$$).

Tương tự $$b - 2 \vdots p \Rightarrow (a - 2, b - 2) > 1$$ mâu thuẫn với điều kiện (i) của bài toán. Vậy $$(A, B, C) = 1$$ suy ra tồn tại $$m, n, p$$ sao cho $$mA + nB + pC = 1 - c$$, hay $$1 \in S$$. Từ đó, ta có điều phải chứng minh. $$\square$$

## 3. Bài tập tự luyện

**Bài tập 1.** Cho tập $$A$$ khác rỗng là một tập con của $$\mathbb{Z}^+$$ thỏa mãn đồng thời các điều kiện sau:
- (i) Với mọi $$a, b, c \in A$$, ta có: $$(a, b, c) = 1$$.
- (ii) Với mọi $$b, c \in A$$, tồn tại $$a \in A, a \neq b, c$$ sao cho: $$a \mid bc$$.

Chứng minh rằng tập hợp $$A$$ có không quá $$3$$ phần tử.

**Bài tập 2.** Cho tập hợp $$X$$ có $$n$$ phần tử và $$m$$ là tập con khác rỗng $$T_1, T_2, \dots, T_m$$ thỏa mãn:
- (i) $$\lvert T_i \rvert = 4, \; i = \overline{1, m}$$
- (ii) Với mọi $$i, j \in X$$, tồn tại duy nhất $$k$$ sao cho $$(i, j) \subseteq T_k$$
- (iii) Với mọi $$1 \leqslant i < j \leqslant m$$ thì $$\lvert T_i \cap T_j \rvert = 1$$

Tìm tất cả giá trị có thể của $$m, n$$.

**Bài tập 3.** Xét các tập hợp $$A \subseteq \mathbb{N}$$ thỏa mãn đồng thời các điều kiện sau:
- (i) $$\lvert A \rvert \geqslant 2$$
- (ii) Với mọi $$a, b \in A; \; a > b$$ thì $$\frac{ab}{a^2 - b^2} \in A$$

Tìm tất cả các tập hợp $$A$$ như thế.

**Bài tập 4 (GGTH 2012).** Trong chương trình Gặp gỡ toán học lần IV có tổng cộng $$673$$ tựa sách và quyết định tổ chức đăng ký mua sách cho các thành viên tham gia. Sau khi thu phiếu đăng ký, ban tổ chức phát hiện ba điều thú vị sau:
- (i) Tất cả các bạn đều đăng ký mua đúng ba tựa sách và không có hai bạn nào mua cả ba tựa sách giống nhau.
- (ii) Hai bạn bất kỳ đăng ký mua giống nhau ít nhất một tựa sách.
- (iii) Không có tựa sách nào được tất cả các thành viên đăng ký mua.

Chứng minh rằng ở kỳ Gặp gỡ toán học lần này có nhiều nhất $$2011$$ bạn tham gia giao lưu và học tập.

**Gợi ý:** Phát biểu lại bài toán dưới dạng ngôn ngữ tập hợp như sau:

Cho tập $$A = \{1, 2, \dots, 673\}$$ và $$M = \{A_1, A_2, \dots, A_n\}$$ là một họ các tập hợp con phân biệt của tập $$A$$ thỏa mãn đồng thời:
- (i) $$\lvert A_i \rvert = 3, \; \forall i = 1, 2, \dots, n$$
- (ii) $$A_i \cap A_j \neq \emptyset, \; \forall 1 \leqslant i < j \leqslant n$$
- (iii) $$A_1 \cap A_2 \cap \dots \cap A_n = \emptyset$$

Chứng minh rằng $$\lvert M \rvert \leqslant 2011$$.

**Bài tập 5 (Putnam 2016).** Xét $$2016$$ tập hợp $$A_1, A_2, \dots, A_{2016}$$ thỏa mãn đồng thời hai điều kiện:
- (i) $$\lvert A_i \rvert = 20, \; \forall i = 1, 2, \dots, 2016$$
- (ii) $$\lvert A_i \cap A_j \rvert = 1, \; \forall 1 \leqslant i < j \leqslant 2016$$

Chứng minh rằng $$A_1 \cap A_2 \cap \dots \cap A_n \neq \emptyset$$.

## Tài liệu tham khảo

[1] Nguyễn Duy Liên, *23 bài toán số học tổ hợp hay và khó*.
[2] Group hướng tới Olympic toán Việt Nam.
[3] Đề thi chọn đội tuyển học sinh giỏi cấp Tỉnh các năm.
[4] Tạp chí Pi - Số 3, tập 2 năm 2019.
[5] Tạp chí toán học và tuổi trẻ.
[6] `https://artofproblemsolving.com`
