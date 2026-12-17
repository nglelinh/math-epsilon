---
layout: epsilon_article
issue_slug: "so-10"
slug: "03-bat-dang-thuc-tam-giac-da-giac-va-da-dien"
section: "Toán học hiện đại"
title: "Bất đẳng thức tam giác, đa giác, và đa diện"
author: "Lê Tự Quốc Thắng"
pages: "15–25"
year: 2016
lang: vi
permalink: /epsilon/so-10/bat-dang-thuc-tam-giac-da-giac-va-da-dien/
---

*Lê Tự Quốc Thắng (School of Mathematics, Georgia Institute of Technology, Atlanta)*

## 1. Bất đẳng thức tam giác, đa giác, và đa diện

### 1.1. Không gian chuẩn $$d$$ chiều

Ký hiệu $$\mathbb{R}$$ là tập hợp số thực, và $$\mathbb{R}_+$$ là tập hợp các số thực dương. Xét không gian chuẩn $$d$$ chiều $$\mathbb{R}^d$$ với tích vô hướng

$$\langle x, y \rangle = \sum_{i=1}^d x_i y_i, \qquad \text{cho } x = (x_1, \dots, x_d), y = (y_1, \dots, y_d).$$

Khi $$d = 2$$ đây là mặt phẳng, và $$d = 3$$ là không gian 3 chiều. Một điểm $$x \in \mathbb{R}^d$$ đôi khi được gọi là một vector.

Định nghĩa chuẩn của một vector

$$\lVert x \rVert = \sqrt{\langle x, x \rangle},$$

và khoảng cách giữa 2 vector $$x, y$$, hoặc còn gọi là chiều dài đoạn $$[x, y]$$, là $$\lVert x - y \rVert$$. Một vector được gọi là vector đơn vị nếu nó có chuẩn bằng 1.

Với khái niệm độ dài này, ta có thể định nghĩa diện tích của một đa giác trong $$\mathbb{R}^3$$ cũng như thể tích của một đa diện trong $$\mathbb{R}^3$$.

Hai vector $$x, y$$ là song song nếu tồn tại một số thực $$k$$ sao cho $$x = ky$$ hoặc $$y = kx$$.

Nếu $$U \subset \mathbb{R}^d$$, $$a \in \mathbb{R}^d$$, và $$k \in \mathbb{R}$$, ta định nghĩa

$$a + U = \{a + x \mid x \in U\}$$

$$kU = \{kx \mid x \in U\}.$$

### 1.2. Bất đẳng thức tam giác

Như thông thường, ta đồng nhất chiều dài một cạnh của đa giác với chính cạnh ấy.

**Mệnh đề 1.1.** *Trong một tam giác, mỗi cạnh nhỏ hơn tổng của hai cạnh còn lại.*

Dùng ký hiệu vector, bất đẳng thức tam giác thường được phát biểu dưới dạng: Nếu $$x, y \in \mathbb{R}^d$$ không song song với nhau, ta có

$$\lVert x + y \rVert < \lVert x \rVert + \lVert y \rVert.$$

Bất đẳng thức tam giác có thể chứng minh khá dễ dàng, trực tiếp từ định nghĩa khoảng cách, bằng cách sử dụng bất đẳng thức Cauchy về giá trị trung bình. Bất đẳng thức tam giác là một bất đẳng thức rất căn bản trong toán học. Nó là nền tảng của nhiều ngành toán học. Nó thể hiện nguyên lý đường thẳng là đường cực tiểu.

Ta cũng có phần đảo của mệnh đề về bất đẳng thức tam giác như sau, mà các học sinh cấp 2 đều biết qua phương pháp dựng hình.

**Mệnh đề 1.2.** *Nếu 3 số dương thỏa mãn tính chất mỗi số nhỏ hơn tổng của 2 số còn lại thì chúng là cạnh của một tam giác duy nhất, tùy theo các đẳng cự (isometry) của không gian.*

### 1.3. Bất đẳng thức đa giác

Bất đẳng thức tam giác có thể dễ dàng tổng quát hoá cho đa giác.

**Mệnh đề 1.3.** *(a) Trong một đa giác, mỗi cạnh nhỏ hơn tổng của các cạnh còn lại.*
*(b) Ngược lại, nếu $$n \ge 3$$ số dương thoả mãn điều kiện mỗi số nhỏ hơn tổng các số còn lại thì chúng là cạnh của một đa giác lồi nào đó.*

**Bài tập 1.1.** (a) Chứng minh mệnh đề trên.
(b) Chứng minh rằng nếu $$n > 3$$ thì ta không có tính duy nhất trong phần (b) của mệnh đề trên.

### 1.4. Bất đẳng thức đa diện

Thay vì xét tam giác, đa giác là các vật thể 2 chiều, ta hãy xét đa diện là các vật thể 3 chiều.

**Định lý 1.4 (Bất đẳng thức đa diện).** *(a) Trong một đa diện, diện tích của một mặt nhỏ hơn tổng diện tích các mặt còn lại.*
*(b) Ngược lại, nếu $$n \ge 4$$ số dương thoả mãn điều kiện mỗi số nhỏ hơn tổng các số còn lại thì chúng là diện tích của các mặt của một đa diện lồi nào đó.*

**Bài tập 1.2.** Chứng minh phần (a) của định lý trên. (Gợi ý: Giả sử $$F$$ là một mặt của đa diện. Hãy chiếu trực giao các mặt khác xuống mặt phẳng chứa $$F$$.)

Phần (b) của định lý trên khó hơn phần (a) nhiều. Ở mục sau chúng ta sẽ đưa ra một chứng minh đơn giản dựa vào định lý Minkowski về đa diện, một định lý rất hay trong hình học không gian nhưng ít được biết đến.

Đến đây độc giả có thể đoán rằng định lý trên có thể tổng quát hoá cho không gian nhiều chiều.

## 2. Định lý Minkowski

### 2.1. Trường hợp 2 chiều

Giả sử $$P$$ là một đa giác. Nếu $$F$$ là một cạnh của $$P$$, ký hiệu $$A(F)$$ là độ dài của $$F$$, và định nghĩa vector pháp tuyến của $$F$$, ký hiệu $$u(F)$$, là vector đơn vị vuông góc với $$F$$ và hướng ra ngoài đa giác $$P$$.

**Định lý 2.1 (Định lý Minkowski 2 chiều).** *(a) Giả sử $$P$$ là một đa giác lồi với các cạnh $$F_1, \dots, F_n$$. Khi đó các vector $$u(F_1), \dots, u(F_n)$$ không cùng nằm trên một đường thẳng, và*

$$\sum_{i=1}^n A(F_i)u(F_i) = \vec{0}.$$

*(b) Ngược lại: Giả sử các vector đơn vị khác nhau $$u_1, \dots, u_n$$ trong $$\mathbb{R}^2$$ và các số dương $$a_1, \dots, a_n$$ thỏa mãn điều kiện*
- *$$u_1, \dots, u_n$$ không cùng nằm trên một đường thẳng,*
- *$$\sum_{i=1}^n a_i u_i = \vec{0}$$.*

*Khi đó tồn tại duy nhất một đa giác lồi $$P$$ với các cạnh $$F_1, \dots, F_n$$ sao cho $$a_i = A(F_i)$$, $$u_i = u(F_i)$$ với mọi $$i = 1, \dots, n$$.*

Định lý này không khó chứng minh lắm, và ta sẽ chứng minh nó trong mục 3.

### 2.2. Trường hợp 3 chiều

Định lý Minkowski trong trường hợp nhiều chiều hoàn toàn tương tự. Giả sử $$P$$ là một đa diện lồi. Nếu $$F$$ là một mặt của $$P$$, ký hiệu $$A(F)$$ là diện tích của mặt $$F$$, và định nghĩa vector pháp tuyến của $$F$$, ký hiệu $$u(F)$$, là vector đơn vị vuông góc với $$F$$ và hướng ra ngoài.

**Định lý 2.2 (Định lý Minkowski 3 chiều).** *(a) Giả sử $$P$$ là một đa diện lồi với các mặt $$F_1, \dots, F_n$$. Khi đó các vector $$u(F_1), \dots, u(F_n)$$ không cùng nằm trên một mặt phẳng, và*

$$\sum_{i=1}^n A(F_i)u(F_i) = \vec{0}. \qquad (1)$$

*(b) Ngược lại: Giả sử các vector đơn vị khác nhau $$u_1, \dots, u_n$$ trong $$\mathbb{R}^3$$ và các số dương $$a_1, \dots, a_n$$ thoả mãn điều kiện*
- *các vector $$u_1, \dots, u_n$$ không cùng nằm trên một mặt phẳng, và*
- *$$\sum_{i=1}^n a_i u_i = \vec{0}$$.*

*Khi đó tồn tại duy nhất một đa diện lồi $$P$$ với các mặt $$F_1, \dots, F_n$$ sao cho $$a_i = A(F_i)$$, $$u_i = u(F_i)$$ với mọi $$i = 1, \dots, n$$.*

**Chú ý 2.3.** Định lý Minkowski đúng trong không gian nhiều chiều.

Phần (a) của định lý trên không khó lắm, và sẽ được chứng minh trong mục 3. Phần (b) khó hơn nhiều và là phần thú vị nhất của định lý. Tính duy nhất của phần (b) làm định lý là một kết quả rất hay. Nếu các vector $$u_1, \dots, u_n$$ và các số dương $$a_1, \dots, a_n$$ thoả mãn điều kiện của phần (b) trong định lý, ta không dễ xác định số cạnh của các mặt của đa diện $$P$$! Định lý Minkowski có nhiều ứng dụng trong toán hiện đại.

Chúng ta sẽ thảo luận các chứng minh của định lý Minkowski trong các mục sau. Trước hết chúng ta sẽ chứng minh phần (b) của Định lý 1.4 (định lý bất đẳng thức đa diện) bằng cách sử dụng định lý Minkowski.

### 2.3. Chứng minh định lý 1.4 (bất đẳng thức đa diện)

*Chứng minh.* (a) Chứng minh phần (a) được đưa ra trong bài tập 1.2. Phần (a) cũng dễ dàng suy ra từ định lý Minkowski như sau. Từ (1), ta có

$$A(F_1)u(F_1) = -\left( \sum_{i=2}^n A(F_i)u(F_i) \right).$$

Các vector $$u(F_2), \dots, u(F_n)$$ không cùng nằm trên một đường thẳng (vì nếu không thì tất cả $$u(F_1), \dots, u(F_n)$$ sẽ nằm trên một mặt phẳng). Từ bất đẳng thức tam giác ta có

$$A(F_1) < \sum_{i=2}^n A(F_i).$$

Lý luận tương tự, ta thấy mỗi một $$A(F_i)$$ nhỏ hơn tổng của các số còn lại.

(b) Giả sử $$a_1, \dots, a_n$$ là các số dương sao cho mỗi số nhỏ hơn tổng các số còn lại. Theo định lý 1.3, tồn tại một đa giác lồi $$Q$$ với các cạnh có độ dài $$a_1, \dots, a_n$$. Giả sử các đỉnh của $$Q$$ là $$q_1, \dots, q_n$$ theo chiều kim đồng hồ. Đặt $$x_i = \overrightarrow{q_i q_{i+1}}$$ (với $$n + 1 = 1$$). Giả sử $$\tau : \mathbb{R}^3 \to \mathbb{R}^3$$ là phép quay quanh đường thẳng đi qua $$q_1 q_3$$ với góc quay $$90^\circ$$. Đặt $$x'_1 = \tau(x_1)$$ và $$x'_2 = \tau(x_2)$$. Ta có $$x'_1 + x'_2 = x_1 + x_2$$, vì vậy nếu đặt $$x'_i = x_i$$ với $$i > 2$$, ta có

$$\sum_{i=1}^n x'_i = \vec{0}.$$

Các vector $$x'_1, \dots, x'_n$$ không cùng nằm trên một mặt phẳng. Theo định lý Minkowski, tồn tại một đa diện lồi $$P$$ sao cho $$\lvert x'_i \rvert = a_i$$ là diện tích của các mặt của đa diện lồi này.

**Bài tập 2.1.** (a) Hãy tìm hiểu điều kiện $$n \ge 4$$ được sử dụng như thế nào trong chứng minh trên.
(b) Hãy chứng minh rằng nếu $$n \ge 4$$ số thực dương thoả mãn mỗi một số nhỏ hơn tổng các số còn lại thì tồn tại vô hạn đa diện lồi mà diện tích các mặt là các số đã cho.

## 3. Chứng minh định lý Minkowski, phần I

Mặc dù là một định lý với phát biểu sơ cấp, các chứng minh được biết đến của phần (b) định lý Minkowski 3 chiều đều dùng đến công cụ toán cao cấp. Định lý Minkowski 2 chiều và phần (a) của định lý Minkowski 3 chiều có thể dễ dàng chứng minh bằng phương pháp sơ cấp, và chúng ta sẽ thảo luận các chứng minh trong mục này.

### 3.1. Định lý Minkowski 2 chiều, phần (a)

*Chứng minh 1.* Giả sử các đỉnh của $$P$$ theo chiều kim đồng hồ là $$p_1, \dots, p_n$$. Ta có thể giả sử $$F_i$$ là cạnh $$p_i p_{i+1}$$. Đặt $$v_i = \overrightarrow{p_i p_{i+1}}$$. Ta có

$$\sum_{i=1}^n v_i = \vec{0}.$$

Đặt $$\tau$$ là phép quay $$90^\circ$$ ngược chiều kim đồng hồ. Ta có $$\tau(v_i) = A(F_i)u_i$$. Vì vậy nếu các vector $$u(F_i)$$ nằm trên một đường thẳng thì đa giác $$P$$ sẽ nằm trên một đường thẳng là điều không thể xảy ra. Ta có

$$\sum_{i=1}^n A(F_i)u_i = \tau\left( \sum_{i=1}^n v_i \right) = \vec{0}.$$

*Chứng minh 2.* Mặc dù chứng minh này dài hơn, nhưng nó sẽ dễ dàng tổng quát hoá cho trường hợp nhiều chiều. Ý tưởng chính là nếu chiếu $$P$$ lên một đường thẳng, thì ảnh của nó được phủ 2 lần bởi các điểm trên chu vi của $$P$$, một lần từ hướng trên xuống và một lần từ hướng dưới lên.

Giả sử $$v$$ là một vector đơn vị bất kỳ. Ký hiệu $$v_\perp$$ đường thẳng vuông góc với $$v$$ đi qua gốc toạ độ, và $$\operatorname{pr}_v$$ là phép chiếu trực giao lên $$v_\perp$$. Khi đó $$X = \operatorname{pr}_v(P)$$ là một đoạn thẳng. Đặt $$\mathring{X} = X \setminus \operatorname{pr}(V)$$, với $$V$$ là tập hợp các đỉnh của $$P$$. Dễ dàng thấy chiều dài của $$\operatorname{pr}_v(F_i)$$ được tính bởi

$$\lVert \operatorname{pr}_v(F_i) \rVert = A(F_i) \lvert \langle u(F_i), v \rangle \rvert. \qquad (2)$$

Đặt

$$F_+ = \bigcup_{\langle u(F_i), v \rangle > 0} F_i, \qquad F_- = \bigcup_{\langle u(F_i), v \rangle < 0} F_i.$$

**Mệnh đề.** *Với mỗi $$x \in \mathring{X}$$, tồn tại duy nhất $$x_+ \in F_+$$ và duy nhất $$x_- \in F_-$$ sao cho $$\operatorname{pr}_v(x_+) = x = \operatorname{pr}_v(x_-)$$.*

Theo mệnh đề trên, ta có

$$\sum_{\langle u(F_i), v \rangle > 0} \lVert \operatorname{pr}_v(F_i) \rVert = \lVert \operatorname{pr}_v(P) \rVert = \sum_{\langle u(F_i), v \rangle < 0} \lVert \operatorname{pr}_v(F_i) \rVert. \qquad (3)$$

Từ (2) và (3), ta có

$$\begin{aligned}
\left\langle \sum_i A(F_i)u(F_i), v \right\rangle &= \sum_{\langle u(F_i), v \rangle > 0} A(F_i)\langle u(F_i), v \rangle + \sum_{\langle u(F_i), v \rangle < 0} A(F_i)\langle u(F_i), v \rangle \\
&= \lVert \operatorname{pr}_v(P) \rVert - \lVert \operatorname{pr}_v(P) \rVert = 0.
\end{aligned}$$

Vì $$v$$ là vector đơn vị bất kỳ, ta có thể kết luận $$\sum_i A(F_i)u(F_i) = \vec{0}$$.

**Bài tập 3.1.** Chứng minh mệnh đề được sử dụng trong chứng minh trên. (Gợi ý: Giả sử đường thẳng $$(\operatorname{pr}_v)^{-1}(x)$$ cắt $$P$$ theo đoạn thẳng $$x_- x_+$$, với vector $$\overrightarrow{x_- x_+}$$ cùng phương với $$v$$. Giả sử $$x_- \in F_i$$. Vector từ $$x_-$$ hướng đến $$x_+$$ là một vector hướng vào trong đa giác $$P$$. Vì vậy $$\langle \overrightarrow{x_- x_+}, u_i \rangle < 0$$.)

**Bài tập 3.2.** Giả sử $$P$$ là đa giác lồi, với các đỉnh $$p_1, \dots, p_n$$ theo chiều kim đồng hồ và cạnh $$F_i = p_i p_{i+1}$$. Chứng minh rằng trên đường tròn đơn vị, theo chiều kim đồng hồ bắt đầu từ $$u_1$$, ta sẽ lần lượt gặp $$u_2, \dots, u_n$$.

### 3.2. Định lý Minkowski 2 chiều phần (b)

*Chứng minh.* Đánh số lại các vector $$u_1, \dots, u_n$$ sao cho nếu đi trên đường tròn đơn vị theo chiều kim đồng hồ bắt đầu từ $$u_1$$, ta sẽ lần lượt gặp $$u_2, \dots, u_n$$. Giả sử $$v_i$$ là ảnh của $$u_i$$ dưới phép quay $$90^\circ$$ cùng chiều kim đồng hồ.

Chọn điểm $$p_1$$ bất kỳ. Lần lượt dựng các điểm $$p_2, p_3, \dots, p_n$$ sao cho $$\overrightarrow{p_i p_{i+1}} = a_i v_i$$ với $$i = 1, \dots, n - 1$$. Vì $$\sum_{i=1}^n a_i v_i = \vec{0}$$, ta cũng có $$a_n v_n = \overrightarrow{p_n p_1}$$. Đa giác $$P$$ với các đỉnh $$p_1, \dots, p_n$$ là đa giác thoả mãn các kết luận của phần (b).

**Bài tập 3.3.** Chứng minh tính duy nhất của phần (b) định lý Minkowski 2 chiều.

**Chú ý 3.1.** Ta có thể thấy là chứng minh này không thể mở rộng lên cho trường hợp 3 chiều. Khác với trường hợp 2 chiều, trong trường hợp 3 chiều, bản chất của một mặt và bản chất của vector pháp tuyến của nó hoàn toàn khác nhau.

### 3.3. Định lý Minkowski 3 chiều, phần (a)

Phần (a) khá đơn giản.

*Chứng minh.* Giả sử $$v$$ là một vector đơn vị bất kỳ. Ký hiệu $$v_\perp$$ mặt phẳng vuông góc với $$v$$ đi qua gốc toạ độ, và $$\operatorname{pr}_v$$ là phép chiếu trực giao lên $$v_\perp$$. Khi đó $$X = \operatorname{pr}_v(P)$$ là một đa giác lồi. Đặt $$\mathring{X} = X \setminus \operatorname{pr}(E)$$, với $$E$$ là hợp của các cạnh của $$P$$. Dễ dàng thấy rằng diện tích của $$\operatorname{pr}_v(F_i)$$ được tính bởi

$$A(\operatorname{pr}_v(F_i)) = A(F_i) \lvert \langle u(F_i), v \rangle \rvert.$$

Lý luận tương tự như trường hợp 2 chiều, ta có

$$\sum_{\langle u(F_i), v \rangle > 0} A(\operatorname{pr}_v(F_i)) = A(\operatorname{pr}_v(P)) = \sum_{\langle u(F_i), v \rangle < 0} A(\operatorname{pr}_v(F_i)).$$

Và từ đó,

$$\begin{aligned}
\left\langle \sum_i A(F_i)u(F_i), v \right\rangle &= \sum_{\langle u(F_i), v \rangle > 0} A(F_i)\langle u(F_i), v \rangle + \sum_{\langle u(F_i), v \rangle < 0} A(F_i)\langle u(F_i), v \rangle \\
&= A(\operatorname{pr}_v(P)) - A(\operatorname{pr}_v(P)) = 0.
\end{aligned}$$

Vì $$v$$ là vector đơn vị bất kỳ, ta có thể kết luận $$\sum_i A(F_i)u(F_i) = \vec{0}$$.

Phần (a) cũng có một chứng minh “vật lý” như sau (từ blog của Đàm Thanh Sơn). Mặc dù không được chặt chẽ về mặt toán học, nhưng chứng minh này cũng chỉ ra một số ý tưởng thú vị. Ta hãy nhúng đa diện $$P$$ vào một chất lỏng đồng nhất. Áp lực của chất lỏng lên mỗi mặt $$F_i$$ bằng $$k A(F_i)u(F_i)$$, với $$k$$ là một hằng số khác 0 không phụ thuộc $$i$$. Vì $$P$$ sẽ đứng bất động trong chất lỏng (điều này không giải thích toán học được), tổng tất cả các lực áp lên nó phải bằng $$\vec{0}$$. Vì vậy $$\sum_i A(F_i)u(F_i) = \vec{0}$$.

## 4. Chứng minh định lý Minkowski, phần II

Phần (b) là phần hay nhất trong định lý Minkowski. Các chứng minh phần (b) của định lý Minkowski với số chiều $$\ge 3$$ đều sử dụng toán cao cấp. Có lẽ chính vì vậy mà mặc dù được phát biểu dưới dạng sơ cấp, định lý Minkowski ít được biết đến trong toán sơ cấp. Ở đây ta chỉ chứng minh định lý Minkowski cho trường hợp $$n = 4$$, trường hợp này chỉ cần sử dụng kiến thức của toán phổ thông. Với một ít kiến thức về giải tích nhiều biến, bạn có thể hiểu được chứng minh định lý Minkowski tổng quát, xem mục 4.4.

### 4.1. Tập hợp các đa diện có vector pháp tuyến cho trước

Giả sử $$u_1, u_2, u_3, u_4 \in \mathbb{R}^3$$ và các số dương $$a_1, a_2, a_3, a_4$$ thoả mãn các điều kiện của phần (b) định lý Minkowski 3 chiều. Từ giả thiết, ta có thể thấy rằng

$$u_2, u_3, u_4 \text{ không cùng trên một mặt phẳng.} \qquad (4)$$

**Bài tập 4.1.** Hãy chứng minh rằng $$u_2, u_3, u_4$$ là độc lập tuyến tính, tức là nếu các số thực $$k_2, k_3, k_4$$ thỏa $$k_2 u_2 + k_3 u_3 + k_4 u_4 = \vec{0}$$ thì $$k_2 = k_3 = k_4 = 0$$.

Giả sử $$P$$ là một đa diện thỏa điều kiện

$$\text{các vector pháp tuyến mặt của } P \text{ là } u_1, \dots, u_4. \qquad (5)$$

Khi đó tồn tại các số thực $$z_1, z_2, z_3, z_4$$ sao cho

$$P = \{x \in \mathbb{R}^3 \mid \langle x, u_i \rangle \le z_i \ \forall i = 1, 2, 3, 4\}. \qquad (6)$$

Các số $$z_1, \dots, z_4$$ xác định hoàn toàn đa diện $$P$$. Tuy nhiên không phải bất cứ 4 số thực $$z_1, \dots, z_4$$ cũng xác định một đa diện theo (6), vì tập hợp định nghĩa bởi vế phải của (6) có thể không phải là đa diện, thậm chí có thể rỗng.

**Bài tập 4.2.** (a) Giả sử $$P$$ được xác định bởi $$(z_1, \dots, z_4)$$ theo (6), và $$v \in \mathbb{R}^3$$. Chứng minh rằng $$v + P$$ được xác định bởi $$z'_1, \dots, z'_4$$, định nghĩa bởi $$z'_i = z_i + \langle v, u_i \rangle$$.
(b) Chứng minh rằng $$(z_1, \dots, z_4)$$ xác định một đa diện $$P$$ nếu và chỉ nếu tồn tại $$x \in \mathbb{R}^3$$ sao cho

$$\langle x, u_i \rangle < z_i \qquad \forall i = 1, 2, 3, 4.$$

(c) Chứng minh rằng $$z_1 = z_2 = z_3 = z_4 = 1$$ xác định một đa diện nào đó thoả mãn (5).

Vì ta sẽ đồng nhất $$P$$ với $$P + v$$, ta sẽ chọn $$v$$ sao cho $$(z_1, \dots, z_4)$$ là đơn giản, như sau. Từ tính chất (4) dễ dàng suy ra rằng các mặt phẳng qua $$F_2, F_3, F_4$$ cắt nhau tại một điểm duy nhất. Ở đây $$F_i$$ là mặt của $$P$$ có vector pháp tuyến $$u_i$$. Sau một phép tịnh tiến, ta có thể giả sử

$$\text{các mặt phẳng qua } F_2, F_3, F_4 \text{ cắt nhau tại gốc tọa độ } \vec{0}. \qquad (7)$$

Giả sử $$\mathcal{P}'$$ là tập hợp tất cả các đa diện thoả mãn (5) và (7). Với $$P \in \mathcal{P}'$$, và các số $$z_1, z_2, z_3, z_4$$ của (6), ta có $$z_2 = z_3 = z_4 = 0$$. Vì vậy $$P$$ được xác định duy nhất bởi $$z_1 = z_1(P)$$. Ta có ánh xạ $$z_1 : \mathcal{P}' \to \mathbb{R}$$. Gọi $$\mathcal{P} = z_1(\mathcal{P}')$$ là ảnh của $$\mathcal{P}'$$.

**Bài tập 4.3.** Chứng minh $$\mathcal{P} = \mathbb{R}_+ = \{x \in \mathbb{R} \mid x > 0\}$$, và $$z_1 : \mathcal{P}' \to \mathcal{P}$$ là song ánh.

Như vậy tập hợp tất cả các đa diện thoả mãn (5) và (7) có thể đồng nhất với tập hợp $$\mathcal{P} = \mathbb{R}_+$$. Với $$z \in \mathcal{P} = \mathbb{R}_+$$, ta ký hiệu $$P(z) \in \mathcal{P}'$$ là đa diện thoả mãn $$z_1 = z, z_2 = z_3 = z_4 = 0$$. Khi đó $$P : \mathcal{P} \to \mathcal{P}'$$ là song ánh.

### 4.2. Tập hợp các diện tích có thể có

Giả sử $$\mathcal{Q}'$$ là tập hợp tất cả $$(y_1, y_2, y_3, y_4) \in (\mathbb{R}_+)^4$$ sao cho

$$y_1 u_1 + y_2 u_2 + y_3 u_3 + y_4 u_4 = \vec{0}.$$

Một vector trong $$\mathbb{R}^3$$ có 3 thành phần, vì vậy đẳng thức trên cho ra 3 phương trình tuyến tính với 4 ẩn số $$y_1, y_2, y_3, y_4$$. Nói chung tập hợp lời giải sẽ là không gian 1 chiều. Ngoài ra ta còn phải giới hạn $$y_i > 0$$.

Đặt $$\pi : \mathbb{R}^4 \to \mathbb{R}$$ là phép chiếu lên toạ độ thứ nhất, tức là

$$\pi(y_1, \dots, y_4) = y_1.$$

Đặt $$\mathcal{Q} = \pi(\mathcal{Q}')$$, và ký hiệu $$\alpha : \mathcal{Q}' \to \mathcal{Q}$$ là giới hạn của $$\pi$$ trên tập $$\mathcal{Q}'$$.

**Bài tập 4.4.** (a) Chứng minh rằng $$\mathcal{Q}'$$ thoả mãn: nếu $$x, y \in \mathcal{Q}'$$ và $$k \in \mathbb{R}_+$$ thì $$x + y \in \mathcal{Q}'$$ và $$kx \in \mathcal{Q}'$$.
(b) Sử dụng điều kiện (4), chứng minh rằng $$\alpha$$ là song ánh.
(c) Chứng minh rằng $$\mathcal{Q} = \mathbb{R}_+$$.

### 4.3. Ánh xạ diện tích mặt

Giả sử $$z \in \mathcal{P}$$. Đặt $$A_i(z)$$ là diện tích mặt $$F_i$$ của đa diện $$P(z)$$, và $$A : \mathcal{P} \to \mathbb{R}^4$$ là ánh xạ

$$A(z) = (A_1(z), \dots, A_4(z)).$$

Phần (a) của định lý Minkowski chứng minh rằng $$A(\mathcal{P}) \subset \mathcal{Q}'$$. Phần (b) của định lý Minkowski 3 chiều tương đương với mệnh đề sau đây mà ta sẽ chứng minh.

**Bổ đề 4.1.** *Ánh xạ $$A : \mathcal{P} \to \mathcal{Q}'$$ là song ánh.*

*Chứng minh.* Dễ dàng thấy rằng $$P(kz) = kP(z)$$ với mọi $$k \in \mathbb{R}_+$$. Từ đó suy ra rằng

$$A(kz) = k^2 A(z). \qquad (8)$$

Đặt $$B : \mathcal{P} \to \mathcal{Q}$$ là hợp thành $$\mathbb{R}_+ = \mathcal{P} \xrightarrow{A} \mathcal{Q}' \xrightarrow{\alpha} \mathcal{Q} = \mathbb{R}_+$$. Đẳng thức (8) chứng tỏ rằng

$$B(kz) = k^2 B(z) \qquad \forall z \in \mathbb{R}_+ \text{ và } \forall k \in \mathbb{R}_+.$$

Dễ dàng thấy rằng bất kỳ ánh xạ $$B : \mathbb{R}_+ \to \mathbb{R}_+$$ nào thoả mãn điều kiện trên là một song ánh. Vì $$\alpha$$ là song ánh, ta suy ra $$A$$ cũng là song ánh.

Ta đã kết thúc chứng minh định lý Minkowski 3 chiều cho trường hợp $$n = 4$$. Trường hợp $$n > 4$$ được chứng minh tương tự, mặc dù phức tạp hơn, và sử dụng bất đẳng thức Brunn-Minkowski. Độc giả có thể tham khảo [1, 2].

### 4.4. Sơ lược về trường hợp $$n > 4$$

Bằng cách đánh số lại, ta có thể giả sử

$$u_{n-2}, u_{n-1}, u_n \text{ không cùng trên một mặt phẳng.} \qquad (9)$$

Một đa diện $$P$$ thỏa điều kiện

$$\text{các vector pháp tuyến mặt của } P \text{ là } u_1, \dots, u_n \qquad (10)$$

sẽ được hoàn toàn xác định bởi các số thực $$z_1, \dots, z_n$$ sao cho

$$P = \{x \in \mathbb{R}^3 \mid \langle x, u_i \rangle \le z_i \ \forall i = 1, \dots, n\}. \qquad (11)$$

Tuy nhiên không phải bất cứ $$n$$ số thực $$z_1, \dots, z_n$$ cũng xác định một đa diện theo (11).

**Bài tập 4.5.** (b) Chứng minh rằng $$(z_1, \dots, z_n)$$ xác định một đa diện $$P$$ nếu và chỉ nếu tồn tại $$x \in \mathbb{R}^3$$ sao cho

$$\langle x, u_i \rangle < z_i \qquad \forall i = 1, \dots, n.$$

(c) Chứng minh rằng $$z_1 = \cdots = z_n = 1$$ xác định một đa diện nào đó thỏa mãn (10).

Tính chất (9) suy ra rằng các mặt phẳng qua $$F_{n-2}, F_{n-1}, F_n$$ cắt tại một điểm duy nhất. Sau một phép tịnh tiến, ta có thể giả sử

$$\text{các mặt phẳng qua } F_{n-2}, F_{n-1}, F_n \text{ cắt nhau tại gốc tọa độ } \vec{0}. \qquad (12)$$

Giả sử $$\mathcal{P}'$$ là tập hợp tất cả các đa diện thỏa mãn (10) và (12). Với $$P \in \mathcal{P}'$$, ta có $$z_{n-2} = z_{n-1} = z_n = 0$$, vì vậy $$P$$ được xác định duy nhất bởi $$z_1, \dots, z_m$$. Ở đây $$m = n - 3$$. Đặt $$\mathcal{P} \subset \mathbb{R}^m$$ là tập hợp tất cả $$z = (z_1, \dots, z_m)$$ sao cho $$(z, 0, 0, 0)$$ xác định một đa diện $$P \in \mathcal{P}'$$. Ánh xạ $$\mathcal{P} \to \mathcal{P}'$$, $$z \mapsto P(z)$$ là song ánh.

**Bài tập 4.6.** (a) Chứng minh $$\mathcal{P}$$ là một cone lồi, tức là nếu $$z, z' \in \mathcal{P}$$ và $$k \in \mathbb{R}_+$$ thì $$kz \in \mathcal{P}$$ và $$z + z' \in \mathcal{P}$$.
(b) Chứng minh $$\mathcal{P}$$ là một tập hợp mở, tức là nếu $$z \in \mathcal{P}$$ thì tồn tại $$\varepsilon > 0$$ sao cho nếu $$\lVert z' - z \rVert < \varepsilon$$ thì $$z' \in \mathcal{P}$$.

Giả sử $$\mathcal{Q}'$$ là tập hợp tất cả $$(y_1, \dots, y_n) \in (\mathbb{R}_+)^n$$ sao cho $$\sum_{i=1}^n y_i u_i = \vec{0}$$. Đặt $$\pi : \mathbb{R}^n \to \mathbb{R}^m$$ là phép chiếu lên $$m$$ tọa độ đầu tiên. Đặt $$\mathcal{Q} = \pi(\mathcal{Q}')$$, và ký hiệu $$\alpha : \mathcal{Q}' \to \mathcal{Q}$$ là giới hạn của $$\pi$$ trên tập $$\mathcal{Q}'$$.

**Bài tập 4.7.** (a) Chứng minh rằng $$\mathcal{Q}'$$ là một cone lồi.
(b) Sử dụng điều kiện (9), chứng minh rằng $$\alpha$$ là song ánh.
(c) Chứng minh rằng $$\mathcal{Q}$$ là một cone lồi mở trong $$\mathbb{R}^m$$.

Với $$z \in \mathcal{P}$$ đặt $$A_i(z)$$ là diện tích mặt $$F_i$$ của đa diện $$P(z)$$, và $$A : \mathcal{P} \to \mathbb{R}^n$$ là ánh xạ

$$A(z) = (A_1(z), \dots, A_n(z)).$$

Đặt $$B = \alpha \circ A$$. Phần (a) của định lý Minkowski chứng minh rằng $$A(\mathcal{P}) \subset \mathcal{Q}'$$. Phần (b) của định lý Minkowski 3 chiều tương đương với mệnh đề sau:

**Bổ đề 4.2.** *Ánh xạ $$B : \mathcal{P} \to \mathcal{Q}$$ là song ánh.*

Như vậy ta phải chứng minh với mọi $$a \in \mathcal{Q}$$ tồn tại duy nhất $$z \in \mathcal{P}$$ sao cho $$B(z) = a$$. Bài toán tìm $$z$$ sẽ được đưa về bài toán tìm cực trị của một hàm số lồi và trơn, và lời giải duy nhất của nó được khẳng định bởi tính lồi và trơn của hàm số. Xem chi tiết tại [2]. Alexandrov có một chứng minh thú vị khác, bằng cách trước hết chứng minh tính duy nhất, rồi dùng tính chất tôpô của miền xác định và miền giá trị của $$B$$ để chứng minh tính tồn tại. Xem chi tiết tại [1].

## Tài liệu

[1] A. D. Alexandrov, *Convex polyhedra* (translation of the 1950 Russian original), Springer, Berlin, 2005.

[2] I. Pak, *Lectures on Discrete and Polyhedral Geometry*, online at `http://www.math.ucla.edu/~pak/geompol8.pdf`
