---
layout: epsilon_article
issue_slug: "so-08"
slug: "12-tinh-chat-hinh-hoc-cua-duong-cong-bac-ba"
section: "Hình học"
title: "Tính chất hình học của đường cong bậc ba"
author: "Nguyễn Tiến Lâm, Ngô Quang Dương"
pages: "119–124"
year: 2016
lang: vi
permalink: /epsilon/so-08/tinh-chat-hinh-hoc-cua-duong-cong-bac-ba/
---

*Nguyễn Tiến Lâm & Ngô Quang Dương (Trường THPT Chuyên KHTN, Hà Nội)*

Bài viết trình bày một số tính chất hình học đẹp và đơn giản của đường cong bậc ba thông qua phương pháp tọa độ, định lý Carnot và định lý Cayley–Bacharach.

## 1. Mở đầu

Trong hình học sơ cấp, định lý Menelaus là công cụ quen thuộc để chứng minh các điểm thẳng hàng. Trước hết, ta nhắc lại định lý Menelaus và mở rộng của nó là định lý Carnot dưới ngôn ngữ tọa độ Descartes (ký hiệu tọa độ điểm $$M$$ là $$(x_M, y_M)$$).

**Định lý 1 (Định lý Menelaus).** *Các điểm $$A_1, B_1, C_1$$ lần lượt chia các đoạn thẳng $$BC, CA, AB$$ theo các tỉ số đại số $$\alpha, \beta, \gamma \in \mathbb{R}$$ (tức $$\overrightarrow{A_1B} = \alpha\overrightarrow{A_1C}$$, tương tự cho $$\beta, \gamma$$). Ba điểm $$A_1, B_1, C_1$$ thẳng hàng khi và chỉ khi $$\alpha\beta\gamma = 1$$.*

**Chứng minh.**
- *Chiều thuận:* Giả sử $$A_1, B_1, C_1$$ cùng nằm trên đường thẳng $$\Delta : ax + by + c = 0$$. Đặt $$f(M) = ax_M + by_M + c$$. Vì $$\overrightarrow{A_1B} = \alpha\overrightarrow{A_1C}$$ nên $$A_1 = \left(\frac{x_B - \alpha x_C}{1 - \alpha}, \frac{y_B - \alpha y_C}{1 - \alpha}\right)$$. Do $$A_1 \in \Delta$$, suy ra:

$$\frac{ax_B - \alpha ax_C}{1 - \alpha} + \frac{by_B - \alpha by_C}{1 - \alpha} + c = 0 \implies \alpha = \frac{f(B)}{f(C)}.$$

Tương tự, $$\beta = \frac{f(C)}{f(A)}$$ và $$\gamma = \frac{f(A)}{f(B)}$$. Nhân lại ta thu được $$\alpha\beta\gamma = 1$$.
- *Chiều đảo:* Giả sử $$A_1B_1$$ cắt $$AB$$ tại $$C_1'$$ chia $$AB$$ theo tỉ số $$\gamma'$$. Theo chiều thuận $$\alpha\beta\gamma' = 1 = \alpha\beta\gamma \implies \gamma' = \gamma$$, nên $$C_1' \equiv C_1$$, tức $$A_1, B_1, C_1$$ thẳng hàng. $$\blacksquare$$

**Định lý 2 (Định lý Carnot).** *Giả sử các điểm $$A_i, B_i, C_i$$ ($$i = 1, 2$$) lần lượt chia các cạnh $$BC, CA, AB$$ theo tỉ số $$\alpha_i, \beta_i, \gamma_i$$. Khi đó, 6 điểm $$A_1, A_2, B_1, B_2, C_1, C_2$$ cùng thuộc một conic khi và chỉ khi:*

$$\alpha_1\alpha_2\beta_1\beta_2\gamma_1\gamma_2 = 1.$$

Định lý trên được chứng minh tương tự Định lý Menelaus bằng cách thay phương trình đường thẳng bởi phương trình bậc hai của conic và dùng định lý Viète.

## 2. Một số tính chất của đường cong bậc ba

### 2.1. Đường cong bậc ba dạng $$y = ax^3 + bx^2 + cx + d$$

**Bổ đề 1.** *Khi $$b = 0$$, giả sử $$A, B, C$$ là ba điểm phân biệt thuộc đường cong bậc ba $$K : y = ax^3 + cx + d$$ ($$a \neq 0$$). Khi đó, $$A, B, C$$ thẳng hàng khi và chỉ khi $$x_A + x_B + x_C = 0$$.*

**Chứng minh.** Giả sử đường thẳng qua $$A, B$$ có phương trình $$\Delta : \alpha x + \beta y + \gamma = 0$$ (với $$\beta \neq 0$$ vì đồ thị hàm số cắt đường thẳng đứng tại tối đa 1 điểm).
- *Chiều thuận:* Nếu $$C \in AB$$ thì $$x_A, x_B, x_C$$ là ba nghiệm của phương trình hoành độ giao điểm:

$$\alpha x + \beta(ax^3 + cx + d) + \gamma = 0 \iff a\beta x^3 + (\alpha + c\beta)x + (d\beta + \gamma) = 0.$$

Vì hệ số của $$x^2$$ bằng $$0$$, theo định lý Viète ta có $$x_A + x_B + x_C = 0$$.
- *Chiều đảo:* Giả sử $$x_A + x_B + x_C = 0$$. Gọi $$C'$$ là giao điểm thứ ba của $$AB$$ và $$K$$; theo chiều thuận $$x_A + x_B + x_{C'} = 0 \implies x_C = x_{C'} \implies C \equiv C'$$. Vậy $$A, B, C$$ thẳng hàng. $$\blacksquare$$

**Mệnh đề 1.** *Khi $$b = 0$$, giả sử $$A, B, C$$ là ba điểm phân biệt thuộc đường cong $$K$$. Tiếp tuyến của $$K$$ tại $$A, B, C$$ cắt $$K$$ tại các điểm thứ hai $$A', B', C'$$. Khi đó $$A', B', C'$$ thẳng hàng khi và chỉ khi $$A, B, C$$ thẳng hàng.*

**Chứng minh.** Phương trình tiếp tuyến của $$K$$ tại $$A$$ là $$y = (3ax_A^2 + c)(x - x_A) + ax_A^3 + cx_A + d$$. Phương trình hoành độ giao điểm của tiếp tuyến này với $$K$$ là:

$$ax^3 + cx + d = (3ax_A^2 + c)(x - x_A) + ax_A^3 + cx_A + d \iff a(x - x_A)^2(x + 2x_A) = 0.$$

Do đó hoành độ điểm cắt thứ hai là $$x_{A'} = -2x_A$$. Tương tự $$x_{B'} = -2x_B$$ và $$x_{C'} = -2x_C$$. Suy ra:

$$x_{A'} + x_{B'} + x_{C'} = -2(x_A + x_B + x_C).$$

Áp dụng Bổ đề 1 ta có $$A', B', C'$$ thẳng hàng khi và chỉ khi $$A, B, C$$ thẳng hàng. $$\blacksquare$$

**Mệnh đề 2 (Mở rộng Mệnh đề 1).** *Khi $$b = 0$$, xét hai đường thẳng $$d_1, d_2$$ sao cho mỗi đường thẳng $$d_i$$ cắt $$K$$ tại ba điểm $$A_i, B_i, C_i$$ ($$i = 1, 2$$). Khi đó, giao điểm thứ ba của các đường thẳng $$A_1A_2, B_1B_2, C_1C_2$$ với đường cong $$K$$ thẳng hàng.*

**Chứng minh.** Gọi $$A_3, B_3, C_3$$ lần lượt là giao điểm thứ ba của $$A_1A_2, B_1B_2, C_1C_2$$ với $$K$$, với hoành độ tương ứng $$a_i, b_i, c_i$$ ($$i = 1, 2, 3$$). Theo Bổ đề 1:

$$a_1 + a_2 + a_3 = b_1 + b_2 + b_3 = c_1 + c_2 + c_3 = 0.$$

Cộng lại được $$\sum_{i=1}^3 (a_i + b_i + c_i) = 0$$. Vì $$A_i, B_i, C_i \in d_i$$ ($$i = 1, 2$$) nên $$a_1 + b_1 + c_1 = 0$$ và $$a_2 + b_2 + c_2 = 0$$. Suy ra $$a_3 + b_3 + c_3 = 0$$, tức $$A_3, B_3, C_3$$ thẳng hàng. $$\blacksquare$$

Khi cho $$d_1 \to d_2$$, Mệnh đề 2 quy về Mệnh đề 1. Kết quả này vẫn đúng với $$b \neq 0$$:

![Ba điểm A3, B3, C3 thẳng hàng trên đường cong bậc ba](/public/epsilon/so-08/figures/fig12-1.svg)

**Mệnh đề 3 (Mở rộng Mệnh đề 2).** *Xét đường cong $$K : y = ax^3 + bx^2 + cx + d$$ ($$a \neq 0$$) và hai đường thẳng $$d_1, d_2$$ cắt $$K$$ tại các bộ ba điểm phân biệt $$(A_1, B_1, C_1)$$ và $$(A_2, B_2, C_2)$$. Gọi $$A_3, B_3, C_3$$ là giao điểm thứ ba của $$A_1A_2, B_1B_2, C_1C_2$$ với $$K$$. Khi đó $$A_3, B_3, C_3$$ thẳng hàng.*

**Chứng minh.**
1. *Trường hợp $$A_1A_2, B_1B_2, C_1C_2$$ đôi một cắt nhau:* Gọi $$A = B_1B_2 \cap C_1C_2$$, $$B = C_1C_2 \cap A_1A_2$$, $$C = A_1A_2 \cap B_1B_2$$. Gọi $$A_i, B_i, C_i$$ ($$i = 1, 2, 3$$) chia $$BC, CA, AB$$ theo tỉ số $$\alpha_i, \beta_i, \gamma_i$$. Áp dụng định lý Carnot mở rộng cho đường cong bậc 3 $$K$$ với $$\triangle ABC$$ (tương tự cách chứng minh định lý Carnot bằng định lý Viète bậc 3), ta có:

$$\alpha_1\alpha_2\alpha_3\beta_1\beta_2\beta_3\gamma_1\gamma_2\gamma_3 = 1.$$

Vì $$A_i, B_i, C_i \in d_i$$ nên theo định lý Menelaus, $$\alpha_i\beta_i\gamma_i = 1$$ với $$i = 1, 2$$. Suy ra $$\alpha_3\beta_3\gamma_3 = 1$$, nghĩa là $$A_3, B_3, C_3$$ thẳng hàng.
2. *Trường hợp có ít nhất một cặp đường thẳng song song:* Thực hiện một phép chiếu xuyên tâm thích hợp biến các điểm thành $$A_i', B_i', C_i'$$ và đường cong $$K$$ thành đường cong bậc ba $$K'$$ sao cho $$A_1'A_2', B_1'B_2', C_1'C_2'$$ đôi một cắt nhau, đưa về trường hợp 1. $$\blacksquare$$

### 2.2. Đường cong bậc ba bất kỳ

Tổng quát trong tọa độ Descartes, một đường cong bậc ba có phương trình ẩn:

$$a_{x^3}x^3 + a_{y^3}y^3 + a_{x^2y}x^2y + a_{xy^2}xy^2 + b_{x^2}x^2 + b_{y^2}y^2 + b_{xy}xy + c_x x + c_y y + d = 0,$$

trong đó các hệ số bậc 3 không đồng thời bằng $$0$$.

**Định lý 3 (Định lý Cayley–Bacharach [1]).** *Hai đường cong bậc 3 cắt nhau tại 9 điểm (theo định lý Bézout). Một đường cong bậc 3 khác đi qua 8 trong số 9 điểm đó thì cũng đi qua điểm thứ 9.*

Định lý Cayley–Bacharach rất mạnh khi dùng các đường cong bậc 3 suy biến (như hợp của 3 đường thẳng, hoặc hợp của 1 conic và 1 đường thẳng) để chứng minh 3 điểm thẳng hàng hay 6 điểm thuộc một conic. Chẳng hạn, Mệnh đề 2 chứng minh ngay lập tức bằng cách xét hai đường cong bậc 3 là $$K$$ và $$(A_1A_2A_3 \cup B_1B_2B_3 \cup C_1C_2C_3)$$ cắt nhau tại 9 điểm $$A_i, B_i, C_i$$ ($$i = 1, 2, 3$$); đường bậc 3 suy biến $$(A_1B_1C_1 \cup A_2B_2C_2 \cup A_3B_3)$$ đi qua 8 điểm nên phải đi qua điểm thứ 9 là $$C_3$$, suy ra $$A_3, B_3, C_3$$ thẳng hàng.

**Hệ quả.** *Cho các điểm $$A, B, C, D, P, P_1, P_2$$ cùng thuộc đường cong bậc ba $$K$$. Sáu điểm $$A, B, C, D, P_1, P_2$$ thuộc một conic khi và chỉ khi giao điểm thứ ba $$M, N$$ của $$AB, CD$$ với $$K$$ thẳng hàng với $$P$$.*

**Chứng minh.**
- *Chiều đảo:* Nếu $$M, N, P$$ thẳng hàng, xét hai đường bậc 3 là $$K$$ và $$(ABM \cup CDN \cup PP_1P_2)$$ có 9 giao điểm $$A, B, C, D, M, N, P, P_1, P_2$$. Đường bậc 3 suy biến gồm conic $$(ABCDP_1)$$ hợp với đường thẳng $$MNP$$ đi qua 8 điểm đầu nên đi qua $$P_2$$, tức $$A, B, C, D, P_1, P_2$$ cùng thuộc một conic.
- *Chiều thuận:* Nếu $$A, B, C, D, P_1, P_2$$ thuộc một conic, xét hai đường bậc 3 là $$K$$ và $$(ABM \cup CDN \cup PP_1P_2)$$, cùng với đường bậc 3 thứ ba là conic $$(ABCDP_1P_2)$$ hợp với đường thẳng $$MN$$; theo định lý Cayley–Bacharach, đường này đi qua $$P$$, nên $$P \in MN$$ (tức $$M, N, P$$ thẳng hàng). $$\blacksquare$$

Bạn đọc có thể xem thêm các ứng dụng của định lý Cayley–Bacharach trong hình học tam giác tại [2].

## Tài liệu tham khảo

1. *Cayley–Bacharach theorem*, Wikipedia.
2. Ngô Quang Dương, *Generalization of some triangle geometry results associated with cubics*, [http://blogcuaquangduong.blogspot.com/2016/03/generalizations-of-some-triangle.html](http://blogcuaquangduong.blogspot.com/2016/03/generalizations-of-some-triangle.html).
