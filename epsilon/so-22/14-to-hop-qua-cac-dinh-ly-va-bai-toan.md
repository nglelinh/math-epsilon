---
layout: epsilon_article
issue_slug: "so-22"
slug: "14-to-hop-qua-cac-dinh-ly-va-bai-toan"
section: "Toán học & Olympic"
title: "Tổ hợp qua các định lý và bài toán"
author: "Trần Nam Dũng"
pages: "172–185"
year: 2022
lang: vi
permalink: /epsilon/so-22/to-hop-qua-cac-dinh-ly-va-bai-toan/
---

*Trần Nam Dũng*  
*Trường ĐH KHTN ĐHQG Thành phố Hồ Chí Minh*

## 1. Một số định lý cơ bản trong tổ hợp

Cho $$F$$ là họ các tập con của $$X$$. Với $$x$$ thuộc $$X$$, ta gọi $$d(x)$$ là số phần tử của $$F$$ chứa $$x$$.

**Định lý 1.** *Cho $$F$$ là họ các tập con của tập hợp $$X$$. Khi đó*

$$\sum_{x \in X} d(x) = \sum_{A \in F} \lvertA\rvert.$$

**Chứng minh.** Xét ma trận kề $$M = (m_{x, A})$$ của $$F$$. Nghĩa là $$M$$ là ma trận $$0 - 1$$ với $$\lvertX\rvert$$ dòng đánh số bởi các điểm $$x \in X$$ và $$\lvertF\rvert$$ cột đánh số bởi tập $$A \in F$$ sao cho $$m_{x, A} = 1$$ khi và chỉ khi $$x \in A$$. Để ý rằng $$d(x)$$ bằng số số $$1$$ trên dòng thứ $$x$$ còn $$\lvertA\rvert$$ là số số $$1$$ trên cột thứ $$A$$. Như vậy cả vế trái và vế phải đều biểu diễn số số $$1$$ của $$M$$. $$\square$$

Nếu ta xét đồ thị $$G = (V, E)$$ trên tập đỉnh $$V$$ như một họ các tập con $$2$$ phần tử của $$V$$ thì ta có định lý Euler.

**Định lý 2 (Euler, 1736).** *Trong mọi đồ thị, tổng bậc các đỉnh của nó bằng hai lần số cạnh của nó và như thế, luôn là một số chẵn.*

Định lý sau có thể được chứng minh bằng cách tương tự:

**Định lý 3.** $$\sum_{x \in Y} d(x) = \sum_{A \in F} \lvertY \cap A\rvert$$ *với mọi* $$Y \subseteq X$$.

$$\sum_{x \in X} d(x)^2 = \sum_{A \in F} \sum_{x \in A} d(x) = \sum_{A \in F} \sum_{B \in F} \lvertA \cap B\rvert.$$

*(Hai tổng ở đẳng thức đầu ứng với số số $$1$$ trên các hàng $$Y$$. Các tổng ở đẳng thức thứ hai đếm số lần xuất hiện của $$x$$ trong các tập có dạng $$A \cap B$$).*

Trường hợp đặc biệt khi $$F = E$$ là tập con $$2$$ phần tử, ta có:

**Định lý 4.** *Với đồ thị $$G = (V, E)$$, ta có*

$$\sum_{x \in V} d(x)^2 = \sum_{(x, y) \in E} (d(x) + d(y)).$$

**Định lý 5 (Hall, 1935).** *Cho đồ thị hai phe $$X, Y$$. Với mỗi tập con $$A$$ thuộc $$X$$, gọi $$G(A)$$ là tập các đỉnh thuộc $$Y$$ kề với một đỉnh nào đó thuộc $$A$$. Khi đó điều kiện cần và đủ để tồn tại một đơn ánh $$f : X \to Y$$ sao cho $$x$$ kề $$f(x)$$ là $$\lvertG(A)\rvert \ge \lvertA\rvert$$ với mọi $$A$$ khác rỗng thuộc $$X$$.*

**Chứng minh.** Điều kiện cần là hiển nhiên: Nếu tồn tại đơn ánh $$f$$ thì với mỗi $$A = \{x_1, x_2, \ldots, x_r\}$$ thuộc $$X$$, ta có $$G(A)$$ chứa các phần tử phân biệt $$f(x_1), \ldots, f(x_r)$$, do đó $$\lvertG(A)\rvert \ge r = \lvertA\rvert$$.

Ta chứng minh điều kiện đủ bằng quy nạp theo $$\lvertX\rvert$$. Khi $$\lvertX\rvert = 1$$, khẳng định là hiển nhiên. Giả sử định lý đã đúng với các tập $$X$$ với $$\lvertX\rvert < n$$. Giả sử bây giờ $$\lvertX\rvert = n$$. Ta xét hai trường hợp:

(1) Giả sử với mọi $$A \subset X$$ ($$A \neq X$$), ta có $$\lvertG(A)\rvert > \lvertA\rvert$$. Chọn một phần tử $$x_0$$ bất kỳ thuộc $$X$$, theo điều kiện $$\lvertG(\{x_0\})\rvert \ge 1$$, do đó tồn tại $$y_0$$ thuộc $$Y$$ kề với $$x_0$$. Ta đặt $$f(x_0) = y_0$$. Bây giờ xét $$X' = X \setminus \{x_0\}$$ và $$Y' = Y \setminus \{y_0\}$$, $$A \subset X'$$ và $$G'(A)$$ là tập các đỉnh thuộc $$Y'$$ kề với $$A$$. Khi đó $$\lvertG'(A)\rvert \ge \lvertG(A)\rvert - 1 \ge \lvertA\rvert$$. Vì $$\lvertX'\rvert < \lvertX\rvert$$ nên theo giả thiết quy nạp, tồn tại đơn ánh $$f : X' \to Y'$$ sao cho $$f(x)$$ kề $$x$$ với mọi $$x$$ thuộc $$X'$$. Bổ sung thêm $$f(x_0) = y_0$$ ta được đơn ánh $$f : X \to Y$$ thỏa mãn yêu cầu định lý.

(2) Trong trường hợp ngược lại, tồn tại $$A \subset X$$ ($$A \neq X$$) sao cho $$\lvertG(A)\rvert = \lvertA\rvert$$. Khi đó, do $$\lvertA\rvert < \lvert X\rvert$$ nên tồn tại đơn ánh $$f : A \to G(A)$$. Xét $$X' = X \setminus A$$, $$Y' = Y \setminus G(A)$$. Xét $$B$$ thuộc $$X'$$ và $$G'(B)$$ là tập các đỉnh thuộc $$Y'$$ kề với $$B$$. Nếu $$\lvertG'(B)\rvert < \lvertB\rvert$$ thì ta có

$$\lvertG(A \cup B)\rvert = \lvertG(A)\rvert + \lvertG'(B)\rvert < \lvertA\rvert + \lvert B\rvert = \lvertA \cup B\rvert.$$

Điều này mâu thuẫn với điều kiện định lý. Như vậy ta có $$\lvertG'(B)\rvert \ge \lvertB\rvert$$ với mọi $$B$$ thuộc $$X'$$. Theo giả thiết quy nạp, tồn tại đơn ánh $$g : X' \to Y'$$ sao cho $$g(x)$$ kề với $$x$$. Như vậy, ta có thể xây dựng được đơn ánh $$h : X \to Y$$ sao cho $$h(x)$$ kề với $$x$$: Cụ thể $$h(x) = f(x)$$ nếu $$x$$ thuộc $$A$$ và $$h(x) = g(x)$$ nếu $$x$$ thuộc $$X \setminus A$$. $$\square$$

Quan hệ $$\le$$ trên tập hợp $$X$$ được gọi là một quan hệ thứ tự nếu thỏa mãn đồng thời các điều kiện sau:

(i) $$x \le x$$ với mọi $$x$$ thuộc $$X$$ (tính phản xạ).

(ii) Nếu $$x \le y$$, $$y \le x$$ thì $$x = y$$ (tính phản xứng).

(iii) Nếu $$x \le y$$, $$y \le z$$ thì $$x \le z$$ (tính bắc cầu).

Một tập hợp mà trên đó xác định một quan hệ thứ tự được gọi là một tập sắp thứ tự.

Cho $$X$$ là một tập sắp thứ tự, hai phần tử $$x$$ và $$y$$ thuộc $$X$$ được gọi là so sánh được nếu $$x \le y$$ hoặc $$y \le x$$. Trong trường hợp ngược lại, ta nói $$x$$ và $$y$$ không so sánh được.

Một tập con $$C$$ của $$X$$ được gọi là một xích nếu hai phần tử bất kỳ thuộc $$C$$ đều so sánh được. Một tập con $$A$$ của $$X$$ được gọi là một đối xích nếu hai phần tử bất kỳ thuộc $$A$$ đều không so sánh được.

Phần tử $$x$$ thuộc $$X$$ được gọi là phần tử cực đại nếu từ $$x \le y$$ suy ra $$y = x$$. Phần tử $$x$$ được gọi là cực tiểu nếu từ $$y \le x$$ suy ra $$y = x$$. Phần tử $$x$$ thuộc $$X$$ được gọi là lớn nhất nếu $$x \ge y$$ với mọi $$y$$ thuộc $$X$$ và được gọi là nhỏ nhất nếu $$x \le y$$ với mọi $$y$$ thuộc $$X$$.

Xích $$C$$ được gọi là cực đại nếu như không tồn tại một xích $$C'$$ chứa $$C$$ với $$\lvertC'\rvert > \lvertC\rvert$$. Tương tự ta định nghĩa đối xích cực đại.

**Định lý 6 (Dilworth 1950).** *Cho một tập sắp thứ tự $$X$$. Số phần tử lớn nhất của một đối xích của $$X$$ bằng số nhỏ nhất các xích rời nhau hợp thành $$X$$.*

**Lời giải.** Gọi $$M = \max\{\lvertA\rvert \mid A \text{ là đối xích}\}$$ và $$m$$ là số nhỏ nhất các xích rời nhau hợp thành $$X$$. Như vậy tồn tại đối xích $$A$$ của $$X$$ chứa $$M$$ phần tử. Vì một xích chỉ chứa được nhiều nhất $$1$$ phần tử của $$1$$ đối xích nên rõ ràng ta có $$m \ge M$$.

Ta chứng minh $$m \le M$$ bằng quy nạp theo $$\lvertX\rvert$$. Gọi $$a$$ là một phần tử cực đại của $$X$$ và $$M$$ là kích thước của đối xích lớn nhất trong $$X' = X \setminus \{a\}$$. Khi đó, theo giả thiết quy nạp $$X'$$ là hợp của $$M$$ xích rời nhau $$C_1, C_2, \ldots, C_M$$. Ta cần chứng minh rằng hoặc $$X$$ chứa đối xích với $$M + 1$$ phần tử, hoặc $$X$$ là hợp của $$M$$ xích. Bây giờ, mọi đối xích kích thước $$M$$ ($$M$$-đối xích) trong $$X'$$ chứa một phần tử từ mỗi $$C_i$$. Gọi $$a_i$$ là phần tử lớn nhất trong $$C_i$$ thuộc vào một $$M$$–đối xích nào đó trong $$X'$$. Dễ dàng thấy rằng $$A = \{a_1, a_2, \ldots, a_M\}$$ là một đối xích (nếu chẳng hạn $$a_i < a_j$$ thì vì $$a_j$$ thuộc vào một $$M$$-đối xích nào đó và đối xích này lại chứa một phần tử $$b_i$$ của $$C_i$$ nên theo tính lớn nhất của $$a_i$$, ta có $$b_i \le a_i < a_j$$ điều này mâu thuẫn vì $$b_i$$ và $$a_j$$ cùng thuộc một đối xích).

Nếu $$A \cup \{a\}$$ là một đối xích trong $$X$$ thì ta có điều phải chứng minh. Trong trường hợp ngược lại, ta có $$a > a_i$$ với $$i$$ nào đó. Khi đó $$K = \{a\} \cup \{x \in C_i : x \le a_i\}$$ là một xích trong $$X$$ và không có $$M$$–đối xích trong $$X \setminus K$$ (vì $$a_i$$ là phần tử lớn nhất của $$C_i$$ tham gia trong các đối xích như vậy), vì thế $$X \setminus K$$ là hợp của $$M - 1$$ xích. $$\square$$

**Chứng minh 2.** *(Theo H. Tverberg 1967)*

(1) Hiển nhiên ta có $$m \ge M$$.

(2) Ta chứng minh $$M \ge m$$ bằng quy nạp theo $$\lvertX\rvert$$.

(3) Điều này là hiển nhiên nếu $$\lvertX\rvert = 0$$.

(4) Giả sử $$C$$ là xích cực đại trong $$X$$.

(5) Nếu mọi đối xích trong $$X \setminus C$$ có nhiều nhất $$M - 1$$ phần tử thì xong.

(6) Giả sử $$\{a_1, \ldots, a_M\}$$ là một đối xích trong $$X \setminus C$$.

(7) Định nghĩa $$S^- = \{x \in X : \exists i\; [x \le a_i]\}$$, $$S^+ = \{x \in X : \exists i\; [a_i \le x]\}$$.

(8) Vì $$C$$ là cực đại, phần tử lớn nhất của $$C$$ không nằm trong $$S^-$$.

(9) Theo giả thiết quy nạp, định lý đúng với $$S^-$$.

(10) Vì thế, $$S^-$$ là hợp của $$M$$ xích rời nhau $$S_1^-, \ldots, S_M^-$$, trong đó $$a_i \in S_i^-$$.

(11) Giả sử rằng $$x \in S_i^-$$ và $$x > a_i$$. Nếu như tồn tại $$a_j$$ với $$x \le a_j$$, ta sẽ có $$a_i < x \le a_j$$ (mâu thuẫn). Vì vậy $$a_i$$ là phần tử lớn nhất trong $$S_i^-$$, $$i = 1, \ldots, M$$.

(12) Làm tương tự đối với $$S_i^+$$, ta có $$a_i$$ là phần tử nhỏ nhất trong $$S_i^+$$.

(13) Kết hợp các xích lại ta có điều phải chứng minh. $$\square$$

**Định lý 7 (Erdös-Ko-Rado).** *Một họ giao nhau các $$k$$-tập con của $$N$$, trong đó $$n \ge 2k$$ chứa tối đa $$\binom{n - 1}{k - 1}$$ tập hợp.*

**Chứng minh.** Ý tưởng là tính số cặp $$(\pi, S)$$ trong đó $$S$$ là một tập hợp trong họ, $$\pi$$ là hoán vị vòng quanh $$(\pi(1), \pi(2), \ldots, \pi(n))$$ và $$S$$ là một "khoảng" liên tục đối với $$\pi$$.

Một mặt ta có $$(n - 1)!$$ hoán vị vòng quanh và dễ dàng thấy rằng với mỗi một hoán vị như vậy, ta có thể chọn được nhiều nhất $$k$$ "khoảng" đôi một giao nhau. Mặt khác, với mỗi tập hợp $$S$$ có $$k!(n - k)!$$ hoán vị vòng quanh mà trong đó $$S$$ là một khoảng liên tục.

Như vậy $$\lvertF\rvert k!(n - k)! \le (n - 1)! k$$ và điều này cho chúng ta định lý Erdös-Ko-Rado.

Quay trở lại một chút về câu "dễ dàng nhận thấy". Phần này sử dụng điều kiện $$n \ge 2k$$. Một cách lý luận cho phần này như sau: Xét khoảng $$J$$ mà phần tử tận cùng bên trái là nằm ở bên trái nhất và chú ý rằng có $$k$$ khoảng giao với $$J$$ mà phần tử tận cùng bên trái nằm bên phải $$z$$. Một cách khác là xét một khoảng $$J$$ nào đó có độ dài $$k$$ và chú ý rằng $$2k - 2$$ khoảng có giao với khoảng này được chia thành $$k - 1$$ cặp mà mỗi cặp chứa hai khoảng không giao nhau. $$\square$$

**Định lý 8 (Sperner, 1927).** *Kích thước lớn nhất của họ $$F$$ các tập con của $$N$$ là một đối xích đối với quan hệ bao hàm là hệ số nhị thức $$\binom{n}{\lfloor n/2 \rfloor}$$.*

**Lời giải.** (Lubell) Gọi $$F$$ là một đối xích như vậy và giả sử rằng nó có $$s_k$$ tập hợp $$k$$ phần tử. Ta tính các cặp $$(\pi, S)$$ trong đó $$\pi = ((\pi(1), \pi(2), \ldots, \pi(n)))$$ là một hoán vị của $$\{1, 2, \ldots, n\}$$ và $$S$$ là tập hợp thuộc họ có khởi đầu là $$\pi$$, cụ thể là $$S = \{\pi(1), \pi(2), \ldots, \pi(k)\}$$ với $$k$$ nào đó. Với mỗi hoán vị $$\pi$$ ta tìm được nhiều nhất một khởi đầu $$S$$ trong họ $$F$$ (do điều kiện đối xích). Nếu $$S$$ là một tập hợp $$k$$ phần tử, ta có thể tìm được đúng $$k!(n - k)!$$ hoán vị $$\pi$$ với $$S$$ là khởi đầu. Kết hợp hai sự kiện này, ta có $$\sum_{k=0}^n s_k k!(n - k)! \le n!$$ hay nói cách khác $$\sum_{k=0}^n s_k / \binom{n}{k} \le 1$$. Bất đẳng thức này (được gọi là bất đẳng thức *LYM*) suy ra kết quả cần chứng minh. $$\square$$

**Định lý 9 (Bài toán chia kẹo của Euler).** *Số nghiệm nguyên không âm của phương trình*

$$x_1 + x_2 + \cdots + x_k = n \quad \text{bằng} \quad C_{n+k-1}^{k-1}.$$

Ý tưởng chứng minh là cho tương ứng bộ nghiệm $$(x_1, x_2, \ldots, x_k)$$ với xâu nhị phân gồm $$n$$ bit $$1$$ và $$k - 1$$ bit $$0$$: $$x_1$$ số $$1$$, $$0$$, $$x_2$$ số $$1$$, $$0, \ldots, 0$$, $$x_k$$ số $$1$$.

**Định lý 10 (Đường đi ngắn nhất trên lưới nguyên).** *Số đường đi ngắn nhất trên lưới nguyên từ điểm $$A(0, 0)$$ đến điểm $$B(m, n)$$ bằng $$C_{m+n}^m$$.*

Ý tưởng chứng minh là cho tương ứng một đường đi với bộ mã gồm $$m$$ bước đi ngang và $$n$$ bước đi lên.

**Định lý 11 (Nguyên lý bao hàm và loại trừ).** *Với $$A_1, A_2, \ldots, A_n$$ là các tập hợp bất kỳ, ta có*

$$\left\lvert\bigcup_{i=1}^n A_i \right\rvert = \sum_{i=1}^n \lvertA_i\rvert - \sum_{1 \le i < j \le n} \lvertA_i \cap A_j\rvert + \sum_{1 \le i < j < k \le n} \lvertA_i \cap A_j \cap A_k\rvert + \cdots + (-1)^{n-1} \left\lvert\bigcap_{i=1}^n A_i \right\rvert.$$

*Các trường hợp đặc biệt:*

(i) $$\lvertA \cup B\rvert = \lvertA\rvert + \lvert B\rvert - \lvertA \cap B\rvert$$.

(ii) $$\lvertA \cup B \cup C\rvert = \lvertA\rvert + \lvert B\rvert + \lvertC\rvert - (\lvert A \cap B\rvert + \lvertB \cap C\rvert + \lvertC \cap A\rvert) + \lvertA \cap B \cap C\rvert$$.

**Định lý 12 (Ore).** *Cho $$G$$ là đồ thị đơn vô hướng bậc $$n$$. Nếu với hai đỉnh không kề nhau $$u, v$$ bất kỳ ta có $$d(u) + d(v) \ge n$$ thì $$G$$ là đồ thị Hamilton.*

**Định lý 13 (Euler).** *Với một đa diện lồi bất kỳ ta luôn có*

$$M - C + D = 2.$$

*Trong đó $$M$$ là số mặt, $$C$$ là số cạnh và $$D$$ là số đỉnh.*

**Định lý 14 (Redei).** *Một tournament bất kỳ đều có một đường đi Hamilton (đồ thị có hướng đầy đủ).*

**Chứng minh.** Xét đường đi dài nhất trong tournament. Giả sử đó là $$P = A_1 A_2 \cdots A_k$$. Nếu tất cả các đỉnh của đồ thị đã thuộc $$P$$ thì $$P$$ là đường đi Hamilton. Nếu có đỉnh $$A$$ không thuộc $$P$$ thì: $$A A_1$$ không là cạnh, vì ngược lại ta có $$P' = A A_1 A_2 \cdots A_k$$ dài hơn $$P$$, mâu thuẫn. Suy ra $$A_1 A$$ là cạnh. Lúc đó $$A A_2$$ không là cạnh vì nếu ngược lại ta có $$P' = A_1 A A_2 A_3 \ldots A_k$$ dài hơn $$P$$. Suy ra $$A_2 A$$ là cạnh. Cứ tiếp tục như thế, ta đi đến $$A_k A$$ là cạnh. Nhưng khi đó $$P' = A_1 A_2 \ldots A_k A$$ dài hơn $$P$$, mâu thuẫn. $$\square$$

Nhiều bài toán trò chơi hay biến đổi trạng thái được giải quyết một cách khá hiệu quả nhờ khái niệm bất biến, đơn biến.

**Định nghĩa.** Cho tập hợp $$\Omega$$ (tập hợp các trạng thái) và tập hợp $$T$$ (tập hợp các phép biến đổi) các ánh xạ từ $$\Omega \to \Omega$$. Hàm số $$f : \Omega \to \mathbb{R}$$ được gọi là bất biến đối với cặp $$(\Omega, T)$$ nếu ta có $$f(t(\omega)) = f(\omega)$$ với mọi $$\omega$$ thuộc $$\Omega$$ và với mọi $$t$$ thuộc $$T$$.

**Nguyên lý bất biến.** Nếu $$f$$ là một bất biến của $$(\Omega, T)$$ và $$f(\omega') \neq f(\omega)$$ thì $$\omega'$$ không thể thu được từ $$\omega$$ thông quan các phép biến đổi $$T$$.

Nguyên lý Dirichlet, nguyên lý cực hạn, phép quy nạp toán học cũng là những công cụ thường được sử dụng trong phép giải các bài toán tổ hợp.

**Nguyên lý Dirichlet.** Nhốt $$nq + r$$ ($$r > 0$$) con thỏ vào $$n$$ cái chuồng thì có một chuồng chứa ít nhất $$q + 1$$ con thỏ.

Nguyên lý Dirichlet dưới dạng tập hợp: Cho $$\lvertE\rvert = n$$. Nếu $$A$$ và $$B$$ là hai tập con của $$E$$ sao cho $$\lvertA\rvert + \lvert B\rvert > n$$ thì $$A \cap B \neq \varnothing$$.

**Mệnh đề.** *(Cơ sở của nguyên lý cực hạn)*

(a) Nếu $$A$$ là một tập con hữu hạn bất kỳ của $$\mathbb{R}$$ thì $$A$$ có phần tử lớn nhất và phần tử nhỏ nhất.

(b) Nếu $$A$$ là một tập con bất kỳ của $$\mathbb{N}$$ thì $$A$$ có phần tử nhỏ nhất.

**Định lý 15 (Định lý Pick về diện tích đa giác trên lưới nguyên).** *Cho $$P$$ là một đa giác có đỉnh là các điểm nguyên trên mặt phẳng, khi đó diện tích của $$P$$ có thể tính bởi công thức*

$$S(P) = I + \frac{B}{2} - 1.$$

*Trong đó $$B$$ là số điểm nguyên nằm trên chu vi của đa giác, $$I$$ là số điểm nguyên nằm bên trong đa giác.*

**Định lý 16 (Turan).** *Số lớn nhất các cạnh (ký hiệu là $$t_r(n)$$) của đồ thị $$n$$ đỉnh không chứa đồ thị con đầy đủ $$(r + 1)$$ đỉnh đạt được tại đồ thị $$r$$ phe đầy đủ với $$n$$ đỉnh, trong đó kích thước của các phần càng gần nhau càng tốt.*

**Chứng minh.** Thực sự định lý Turan không khó, gần như cách tiếp cận nào cũng có thể thành công. Sau đây là một cách tiếp cận như vậy: Để đơn giản, ta xét trường hợp tam giác. Xét đỉnh $$v$$ với bậc lớn nhất và chia các đỉnh còn lại của đồ thị thành hai phần: $$A$$ - các đỉnh kề với $$v$$, $$B$$ - là các đỉnh còn lại. Bây giờ chú ý là các đỉnh thuộc $$A$$ lập thành một tập hợp độc lập (tức là không có cạnh nối giữa các đỉnh của $$A$$). Với mỗi đỉnh thuộc $$B$$ ta xoá đi tất cả các cạnh chứa đỉnh này và thay vào đó, nối đỉnh này với tất cả các đỉnh thuộc $$A$$. Để ý rằng trong đồ thị mới, bậc của mỗi đỉnh đều không nhỏ hơn bậc ở đồ thị ban đầu. Và, hơn nữa, đồ thị mới là đồ thị hai phe (trong đó $$A$$ là một phe). Cuối cùng ta chỉ cần chứng minh là với đồ thị hai phe thì số cạnh là lớn nhất khi hai phần có số đỉnh càng gần nhau càng tốt.

Sau đây là một chứng minh khác. Xoá đi một đỉnh của đồ thị $$G$$ với $$n + 1$$ đỉnh không chứa $$K_r$$. Số cạnh của đồ thị còn lại không vượt quá $$t_r(n)$$. Thực hiện điều này đối với tất cả các đỉnh và chú ý rằng mỗi cạnh được tính $$n - 1$$ lần. Ta thu được rằng số cạnh trong $$G$$ (và nghĩa là $$t_r(n + 1)$$) không vượt quá phần nguyên trên của $$\dfrac{t_r(n) \cdot (n + 1)}{n - 1}$$. Đánh giá này cho chúng ta kết quả chính xác của bài toán. $$\square$$

## 2. Một số bài toán áp dụng

**Bài toán 1.** *Trong một giải bóng đá có $$20$$ đội tham gia, thi đấu vòng tròn một lượt (kết thúc giải mỗi đội đá với mỗi đội còn lại đúng một trận). Tìm số $$k$$ lớn nhất sao cho sau mỗi $$k$$ vòng đấu (mỗi đội đấu $$k$$ trận) luôn tìm được $$3$$ đội đôi một chưa đá với nhau.*

**Lời giải.** Ta chứng minh $$k = 8$$ thỏa mãn yêu cầu đề bài. Trước hết ta chỉ ra rằng tồn tại một cách sắp xếp lịch thi đấu để sau $$9$$ vòng, trong ba đội bất kỳ đều có $$2$$ đội đã thi đấu với nhau.

Thật vậy, chia $$20$$ đội thành $$2$$ bảng, mỗi bảng $$10$$ đội. Ta có thể sắp lịch thi đấu gồm $$9$$ vòng cho từng bảng, và sau $$9$$ vòng tất cả các đội trong một bảng đều đã thi đấu với nhau. Khi đó với $$3$$ đội bóng bất kỳ, theo nguyên lý Dirichlet, tồn tại hai đội cùng chung một bảng và như vậy đã thi đấu với nhau.

Bây giờ ta sẽ chứng minh sau $$8$$ vòng đấu thì luôn tìm được $$3$$ đội đôi một chưa thi đấu với nhau. Vì $$8$$ vòng đấu thì có $$80$$ trận nên ta chỉ cần chứng minh một kết quả mạnh hơn: Nếu giải đấu mới chỉ đấu $$80$$ trận (bất kỳ) thì chắc chắn sẽ có $$3$$ đội đôi một chưa đấu với nhau.

Ta chứng minh bổ đề quen thuộc sau:

*Đồ thị $$2n$$ đỉnh ($$n > 1$$) có nhiều hơn hoặc bằng $$n^2 + 1$$ cạnh chứa ít nhất một tam giác.*

Thật vậy, với $$n = 2$$ khẳng định đúng vì đồ thị $$4$$ đỉnh và $$5$$ cạnh rõ ràng là chứa tam giác. Giả sử mệnh đề đã đúng đến $$n = k$$. Xét đồ thị $$G$$, $$2k + 2$$ đỉnh có nhiều hơn hoặc bằng $$(k + 1)^2 + 1$$ cạnh. Xét hai đỉnh $$A, B$$ kề nhau và xét $$G' = G \setminus \{A, B\}$$ (đồ thị thu được từ $$G$$ bằng cách xóa đi hai đỉnh $$A, B$$, cạnh $$AB$$ và tất cả các cạnh có một trong $$2$$ đầu mút là $$A$$ hoặc $$B$$). $$G'$$ có $$2k$$ đỉnh. Nếu số cạnh của $$G' \ge k^2 + 1$$ thì theo giả thiết quy nạp, $$G'$$ chứa tam giác và do đó $$G$$ chứa tam giác, ta có điều phải chứng minh.

Nếu số cạnh của $$G' < k^2 + 1$$ thì số cạnh bị bỏ đi phải lớn hơn $$(k + 1)^2 + 1 - (k^2 + 1) = 2k + 1$$. Suy ra số cạnh có đúng một trong hai đầu mút là $$A$$ hoặc $$B > 2k$$. Áp dụng nguyên lý Dirichlet ta có tồn tại $$C$$ mà $$CA, CB$$ đều là cạnh của $$G$$ và như thế $$A, B, C$$ tạo thành một tam giác trong $$G$$. Vậy trong mọi trường hợp ta đều tìm được tam giác trong $$G$$. Theo nguyên lý quy nạp toán học, bổ đề được chứng minh.

Áp dụng bổ đề vào bài toán. Xét đồ thị $$G$$ có đỉnh là các đội bóng. Hai đỉnh được nối với nhau bởi một cạnh nếu chúng chưa đấu với nhau. Sau $$8$$ vòng đấu có $$80$$ trận, suy ra có $$190 - 80 = 110$$ trận chưa đấu, tức là $$G$$ có $$110$$ cạnh. Vì $$110 > 10^2 + 1$$ nên theo bổ đề, $$G$$ chứa tam giác. Và đó chính là $$3$$ đội bóng đôi một chưa đấu với nhau.

Bài toán được giải quyết hoàn toàn. $$\square$$

**Bài toán 2.** *Có $$20$$ người xếp thành một vòng tròn. Hỏi có bao nhiêu cách chọn ra $$5$$ người sao cho không có hai người kề nhau được chọn.*

**Lời giải.** Ta giải các bài toán tổng quát sau:

**Bài toán 2.1.** *Có $$n$$ người xếp thành một hàng dọc. Có bao nhiêu cách chọn ra $$k$$ người, sao cho không có hai người kề nhau được chọn?*

**Cách 1 (Phương pháp song ánh).** Đặt $$E_n = \{1, 2, \ldots, n\}$$. Gọi $$u_1 < u_2 < \ldots < u_k$$ là số thứ tự của những người được chọn thì ta có $$u_{i+1} - u_i \ge 2$$ với mọi $$i = 1, \ldots, k - 1$$.

Đặt $$A = \{(u_1, u_2, \ldots, u_k) \in E_n^k \mid u_{i+1} - u_i \ge 2 \text{ với mọi } i = 1, \ldots, k - 1\}$$.

Xét ánh xạ $$f : A \to B$$, trong đó $$B = \{(v_1, v_2, \ldots, v_k) \in E_{n-k+1}^k \mid v_1 < v_2 < \cdots < v_k\}$$ xác định như sau:

$$f(u_1, u_2, \ldots, u_k) = (v_1, v_2, \ldots, v_k),\quad v_i = u_i - (i - 1).$$

Ta kiểm tra $$(v_1, v_2, \ldots, v_k) \in B$$:

(i) Rõ ràng

$$v_{i+1} - v_i = (u_{i+1} - i) - (u_i - (i - 1)) = u_{i+1} - u_i - 1 \ge 1.$$

(ii) $$v_1 = u_1 \ge 1$$, $$v_k = u_k - (k - 1) \le n - k + 1$$. Ta kiểm tra $$f$$ là một song ánh. Nếu $$(u_1, u_2, \ldots, u_k) \neq (u'_1, u'_2, \ldots, u'_k)$$ thì rõ ràng ảnh của chúng khác nhau. Suy ra $$f$$ là một đơn ánh. Ngược lại, với $$(v_1, v_2, \ldots, v_k)$$ thuộc $$B$$, ta chọn $$u_i = v_i + i - 1$$ thì $$(u_1, u_2, \ldots, u_k)$$ thuộc $$A$$ và $$f(u_1, \ldots, u_k) = (v_1, v_2, \ldots, v_k)$$. Suy ra $$f$$ là toàn ánh.

Vậy $$\lvertA\rvert = \lvert B\rvert$$, mà $$\lvertB\rvert$$ rõ ràng bằng số các tập con $$k$$ phần tử của $$E_{n-k+1}$$, do đó bằng $$C_{n-k+1}^k$$.

**Cách 2 (Sử dụng bài toán chia kẹo của Euler).** Giả sử ta chọn được $$k$$ người. Gọi $$x_1$$ là số người tính từ người đầu tiên đến trước người thứ nhất được chọn, $$x_2$$ là số người nằm giữa người thứ nhất và người thứ hai, ..., $$x_k$$ là số người nằm giữa người thứ $$k - 1$$ và người thứ $$k$$ và $$x_{k+1}$$ là số người nằm sau người thứ $$k$$ đến cuối. Khi đó ta có

$$x_1 + x_2 + \cdots + x_{k+1} = n - k, \tag{1}$$

và $$x_1, x_{k+1}$$ là các số nguyên không âm, còn $$x_2, \ldots, x_k$$ là các số nguyên $$\ge 1$$.

Ngược lại, nếu $$(x_1, \ldots, x_{k+1})$$ là một nghiệm của $$(1)$$ với $$x_1, x_{k+1} \ge 0$$, $$x_2, \ldots, x_k \ge 1$$ thì ta cho tương ứng với cách chọn người thứ $$1 + x_1, 2 + x_1 + x_2, \ldots, k + x_1 + \cdots + x_k$$ thì rõ ràng do $$(i + x_1 + \cdots + x_i) - (i - 1 + x_1 + \cdots + x_{i-1}) = 1 + x_i \ge 2$$ nên không có $$2$$ người liên tiếp được chọn.

Cuối cùng, để hoàn tất lời giải bài toán, ta đặt $$y_1 = x_1, y_{k+1} = x_{k+1}$$ và $$y_i = x_i - 1$$ với $$i = 2, \ldots, k$$ thì được

$$y_1 + y_2 + \cdots + y_{k+1} = n - 2k + 1, \tag{2}$$

với $$y_i$$ là các số nguyên không âm.

Theo kết quả của định lý chia kẹo của Euler, ta có số nghiệm của $$(2)$$ bằng $$C_{n-k+1}^k$$. Đó cũng chính là kết quả của bài toán ban đầu của chúng ta. $$\square$$

**Bài toán 3.** *Có $$n$$ người xếp thành một vòng tròn. Có bao nhiêu cách chọn ra $$k$$ người, sao cho không có hai người kề nhau được chọn?*

**Lời giải.** Bài toán này có thể giải bằng kết quả của bài toán trên và phương pháp "cắt đường tròn".

Giả sử $$n$$ người đó được đánh số $$1, 2, \ldots, n$$. Ta xét các trường hợp sau:

(1) Người số $$1$$ được chọn. Khi đó người số $$2$$ và số $$n$$ không được chọn. Như vậy ta phải chọn thêm $$k - 1$$ người từ $$3$$ đến $$n - 1$$ sao cho không có hai người kề nhau được chọn. Vì $$3$$ và $$n - 1$$ không kề nhau nên có thể coi đây là $$n - 3$$ người xếp theo một hàng dọc. Theo kết quả của bài toán trên, số cách chọn bằng $$C_{n-k-1}^{k-1}$$.

(2) Người số $$1$$ không được chọn. Khi đó ta cần chọn $$k$$ người từ số $$2$$ đến $$n$$ sao cho không có $$2$$ người kề nhau được chọn. Vì $$2$$ và $$n$$ không kề nhau nên có thể coi đây là $$n - 1$$ người xếp theo một hàng dọc. Theo kết quả của bài toán trên, số cách chọn bằng $$C_{n-k}^k$$.

Vậy đáp số của bài toán là

$$C_{n-k-1}^{k-1} + C_{n-k}^k = \frac{(n - k - 1)!}{(k - 1)!(n - 2k)!} + \frac{(n - k)!}{k!(n - 2k)!} = \frac{(n - k - 1)!}{k!(n - 2k)!}(k + n - k) = \frac{n}{k} C_{n-k-1}^{k-1}.$$

$$\square$$

**Bài toán 4.** *Chứng minh rằng trong một nhóm có $$17$$ người, trong đó mỗi người có đúng $$4$$ người quen, tìm được $$2$$ người không quen nhau và không có người quen chung.*

**Lời giải.** Ta chuyển sang ngôn ngữ đồ thị, mỗi người tương ứng với $$1$$ đỉnh và hai người quen nhau được nối bằng $$1$$ cạnh.

Giả sử ngược lại với khẳng định bài toán, mọi đỉnh $$X$$ đều được nối với $$1$$ trong $$16$$ đỉnh còn lại, hoặc là trực tiếp, hoặc là qua một đỉnh thứ $$3$$. Vì $$X$$ được nối với đúng $$4$$ đỉnh và mỗi một đỉnh này được nối với đúng $$3$$ đỉnh khác, trong đồ thị sẽ không còn đỉnh nào khác và tất cả các đỉnh đã nhắc đến đều khác nhau. Ngoài ra các cạnh còn lại của đồ thị có số lượng là $$17 \cdot 4 / 2 - 16 = 18$$ chỉ có thể nối các đỉnh ngoài.

Mỗi một trong $$18$$ cạnh này cho chúng ta một chu trình độ dài $$5$$ đi qua $$X$$. Vì $$X$$ là một đỉnh bất kỳ, qua mỗi một trong $$16$$ đỉnh còn lại cũng có đúng $$18$$ chu trình như vậy. Mỗi một chu trình đi qua đúng $$5$$ đỉnh, suy ra số chu trình bằng $$18 \cdot 17 / 5$$ (mâu thuẫn). Như vậy khẳng định bài toán được chứng minh. $$\square$$

**Bài toán 5.** *Trên bàn cờ quốc tế có $$8$$ quân xe, đôi một không ăn nhau. Chứng minh rằng trong các khoảng cách đôi một giữa các quân xe, có hai khoảng cách bằng nhau. Khoảng cách giữa hai quân xe bằng khoảng cách giữa tâm các ô vuông mà các quân xe đứng.*

**Lời giải.** Trước hết ta mô hình hoá bài toán. Để ý rằng khoảng cách giữa ô $$(p, q)$$ và ô $$(m, n)$$ bằng $$\sqrt{(p - m)^2 + (q - n)^2}$$. Ta cần chứng minh rằng nếu $$p_1, p_2, \ldots, p_8$$ là một hoán vị của $$(1, 2, 3, \ldots, 8)$$ thì tồn tại các tập chỉ số $$\{m, n\} \neq \{p, q\}$$ sao cho

$$(m - n)^2 + (p_m - p_n)^2 = (p - q)^2 + (p_p - p_q)^2.$$

Ta thấy $$8$$ quân xe tạo ra $$28$$ khoảng cách. Nhưng nếu ta tìm $$2$$ khoảng cách bằng nhau giữa cả $$28$$ quân xe này thì ta sẽ gặp khó khăn. Ta giới hạn trong việc tìm các cặp chỉ số dạng $$\{n, n + 1\}$$. Có $$7$$ cặp như vậy. Khi đó, ta chỉ cần tìm $$n \neq m$$ sao cho $$(p_{n+1} - p_n)^2 = (p_{m+1} - p_m)^2$$. Vì $$1 \le p_i \le 8$$ nên $$(p_{n+1} - p_n)^2$$ chỉ có thể là $$1$$ trong $$7$$ giá trị $$1^2, 2^2, \ldots, 7^2$$. Vì thế chỉ có thể xảy ra hai trường hợp:

- Tồn tại $$n \neq m$$ sao cho $$(p_{n+1} - p_n)^2 = (p_{m+1} - p_m)^2$$. Khi đó các cặp quân xe tại ô $$(n, p_n), (n + 1, p_{n+1})$$ và $$(m, p_m), (m + 1, p_{m+1})$$ là các cặp xe cần tìm.
- Các số $$(p_{n+1} - p_n)^2$$ đôi một phân biệt. Khi đó tồn tại $$n$$ sao cho $$(p_{n+1} - p_n)^2 = 4$$.

Lúc này, xoay hàng thành cột, ta lại đi đến việc hoặc tồn tại $$n \neq m$$ sao cho $$(q_{n+1} - q_n)^2 = (q_{m+1} - q_m)^2$$ hoặc tồn tại $$k$$ sao cho $$(q_{k+1} - q_k)^2 = 2^2$$. Trong trường hợp thứ nhất, bài toán được giải quyết tương tự như trường hợp 1 ở trên. Trong trường hợp thứ hai, các quân xe tại ô $$(n, p_n), (n + 1, p_{n+1})$$ và $$(q_{k+1}, k + 1), (q_k, k)$$ là các cặp xe cần tìm. $$\square$$

**Bài toán 6 (Trận đấu toán học Nga 2010).** *Một quốc gia có $$210$$ thành phố. Ban đầu giữa các thành phố chưa có đường. Người ta muốn xây dựng một số con đường một chiều nối giữa các thành phố sao cho: Nếu có đường đi từ $$A$$ đến $$B$$ và từ $$B$$ đến $$C$$ thì không có đường đi từ $$A$$ đến $$C$$. Hỏi có thể xây dựng được nhiều nhất bao nhiêu đường?*

**Lời giải.** Gọi $$A$$ là thành phố có nhiều đường đi nhất (gồm cả đường đi xuất phát từ $$A$$ và đường đi đến $$A$$). Ta chia các thành phố còn lại thành $$3$$ loại. Loại I - Có đường đi xuất phát từ $$A$$. Loại II - Có đường đi đến $$A$$. Loại III: Không có đường đi đến $$A$$ hoặc xuất phát từ $$A$$. Đặt $$m = \lvert\text{I}\rvert$$, $$n = \lvert\text{II}\rvert$$, $$p = \lvert\text{III}\rvert$$. Ta có $$m + n + p = 209$$.

Dễ thấy giữa các thành phố loại I không có đường đi. Tương tự, giữa các thành phố loại II không có đường đi.

Số các đường đi liên quan đến các thành phố loại III không vượt quá $$p(m + n)$$ (do bậc của $$A = m + n$$ là lớn nhất).

Tổng số đường đi bao gồm:

- Các đường đi liên quan đến $$A$$: $$m + n$$.
- Các đường đi liên quan đến III: $$\le p(m + n)$$.
- Các đường đi giữa I và II: $$\le mn$$.

Suy ra tổng số đường đi nhỏ hơn hoặc bằng

$$mn + (p + 1)m + (p + 1)n \le \frac{(m + n + p + 1)^2}{3} = \frac{210^2}{3}.$$

Dấu bằng xảy ra với đồ thị $$3$$ phe, mỗi phe có $$70$$ thành phố, thành phố phe 1 có đường đi đến thành phố phe 2, thành phố phe 2 có đường đi đến thành phố phe 3, thành phố phe 3 có đường đi đến thành phố phe 1. $$\square$$

**Nhận xét.** Bài toán này còn có thể giải bằng cách áp dụng định lý Turan (chứng minh giữa $$4$$ thành phố bất kỳ có tối đa $$5$$ con đường).

## 3. Bài tập rèn luyện

**Bài tập 1 (Vietnam TST 2001).** Cho số nguyên dương $$n > 1$$. Trong không gian vuông góc $$Oxyz$$, gọi $$T$$ là tập hợp tất cả các điểm có tọa độ là $$(x, y, z)$$ với $$x, y, z$$ là các số nguyên dương thỏa mãn $$1 \le x, y, z \le n$$.

Tô màu tất cả các điểm thuộc tập hợp $$T$$ sao cho: Nếu điểm $$A(x_0, y_0, z_0)$$ được tô màu thì những điểm có dạng $$B(x_1, y_1, z_1)$$ với $$x_1 \le x_0, y_1 \le y_0, z_1 \le z_0$$ sẽ không được tô màu. Tìm giá trị lớn nhất các điểm được tô màu thỏa mãn điều kiện trên.

**Bài tập 2 (Vietnam TST 2010).** Trong một hội nghị có $$n$$ nước tham gia, mỗi nước có $$k$$ đại diện ($$n > k > 1$$). Người ta chia $$n \cdot k$$ người này thành $$n$$ nhóm, mỗi nhóm có $$k$$ người sao cho không có hai người nào cùng nhóm đến từ cùng một nước.

Chứng minh rằng có thể chọn ra một nhóm gồm $$n$$ người sao cho họ thuộc các nhóm khác nhau và đến từ các nước khác nhau.

**Bài tập 3.** Trong một đa giác lồi có chứa không ít hơn $$m^2 + 1$$ điểm nguyên. Chứng minh rằng trong đa giác lồi này tìm được $$m + 1$$ điểm nguyên cùng nằm trên một đường thẳng.

**Bài tập 4.** Chứng minh rằng trong $$9$$ người bất kỳ, hoặc có $$3$$ người đôi một quen nhau, hoặc có $$4$$ người đôi một không quen nhau.

**Bài tập 5.** Chọn ra $$69$$ số nguyên dương từ tập hợp $$E = \{1, 2, \ldots, 100\}$$. Chứng minh rằng tồn tại $$4$$ số $$a < b < c < d$$ trong $$4$$ số được chọn sao cho $$a + b + c = d$$. Kết luận bài toán còn đúng không nếu ta thay $$69$$ bằng $$68$$?

**Bài tập 6.** Một quốc gia có $$16$$ thành phố và có $$36$$ tuyến bay nối giữa chúng. Chứng minh rằng ta có thể tổ chức một chuyến bay vòng quanh giữa $$4$$ thành phố.

**Bài tập 7.** Trong một nhóm $$n$$ người có $$3$$ người đôi một quen nhau và mỗi một người này quen nhiều hơn $$1$$ nửa số người trong nhóm. Tìm số ít nhất có thể số bộ ba người đôi một quen nhau.

**Bài tập 8 (Vietnam TST 2009).** Một hội nghị toán học có tất cả $$6n + 4$$ nhà toán học phải họp với nhau đúng $$2n + 1$$ lần ($$n \ge 1$$). Mỗi lần họp, họ ngồi quanh một cái bàn $$4$$ chỗ và $$n$$ cái bàn $$6$$ chỗ, các vị trí ngồi chia đều khắp mỗi cái bàn. Biết rằng hai nhà toán học đã ngồi cạnh hoặc đối diện nhau ở một cuộc họp này thì sẽ không được ngồi cạnh hoặc đối diện nhau ở một cuộc họp khác.

(a) Chứng minh rằng Ban tổ chức có thể xếp được chỗ ngồi nếu $$n = 1$$.

(b) Hỏi rằng Ban tổ chức có thể sắp xếp được chỗ ngồi được hay không với mọi $$n > 1$$?

**Bài tập 9.** Trong một nhóm $$12$$ người giữa $$9$$ người bất kỳ có $$5$$ người đôi một quen nhau. Chứng minh rằng trong nhóm này có $$6$$ người đôi một quen nhau.

**Bài tập 10 (ARO 2004).** Trong một quốc gia có $$1001$$ thành phố. Hai thành phố bất kỳ được nối với nhau bởi một con đường một chiều. Tại mỗi thành phố có đúng $$500$$ con đường đi ra và đúng $$500$$ con đường đi vào. Có $$668$$ thành phố của nước này tách ra thành lập một nước cộng hòa độc lập. Chứng minh rằng từ một thành phố bất kỳ của nước cộng hòa này có thể đến một thành phố bất kỳ khác của nước cộng hòa mà không ra khỏi phạm vi của nước cộng hòa.

**Bài tập 11.** Trong không gian có $$2n$$ điểm, trong đó $$4$$ điểm bất kỳ không nằm trên một mặt phẳng. Ta nối $$n^2 + 1$$ đoạn thẳng với đầu mút tại các điểm này. Chứng minh rằng các đoạn thẳng tạo thành:

(a) Ít nhất một tam giác.

(b) Không ít hơn $$n$$ tam giác.

**Bài tập 12.** Trong hình chữ nhật diện tích $$1$$ có $$5$$ hình diện tích $$\dfrac{1}{2}$$ mỗi hình. Chứng minh rằng tồn tại:

(a) Hai hình có diện tích phần giao không nhỏ hơn $$\dfrac{3}{20}$$.

(b) Hai hình có diện tích phần chung không nhỏ hơn $$\dfrac{1}{5}$$.

(c) Ba hình có diện tích phần chung không nhỏ hơn $$\dfrac{1}{20}$$.

**Bài tập 13 (ARO 1999).** Các số từ $$1$$ đến $$1000000$$ được tô bằng hai màu trắng và đen. Mỗi bước đi, cho phép chọn ra một số bất kỳ từ $$1$$ đến $$1000000$$ và đổi màu tất cả các số không nguyên tố cùng nhau với số đó thành màu ngược lại (đen thành trắng, trắng thành đen). Hỏi có thể sau một số hững hạn bước đi biến tất cả các số thành màu trắng được không?

**Bài tập 14 (Vietnam TST 2003).** Cho $$4$$ số nguyên dương $$m, n, p, q$$ với $$p < m$$ và $$q < n$$. Xét $$4$$ điểm $$A(0, 0)$$, $$B(p, 0)$$, $$C(m, q)$$ và $$D(m, n)$$ trên mặt phẳng tọa độ. Xét các đường đi $$f$$ từ $$A$$ đến $$D$$ và các đường đi $$g$$ từ $$B$$ đến $$C$$ sao cho khi đi trên $$f$$ hoặc $$g$$, ta chỉ đi theo chiều dương của các trục tọa độ và chỉ đổi hướng tại các điểm có tọa độ nguyên. Gọi $$S$$ là số các cặp đường đi $$(f, g)$$ sao cho $$f$$ và $$g$$ không có điểm chung. Chứng minh rằng

$$S = C_{m+n}^n C_{m+q-p}^q - C_{m+q}^q C_{m+n-p}^n.$$

**Bài tập 15.** Tìm số các tập con $$5$$ phần tử của $$\{1, 2, 3, \ldots, 2000\}$$ có tổng các phần tử chia hết cho $$5$$.

**Bài tập 16.** Tập con $$M$$ của $$\{1, 2, \ldots, 15\}$$ không chứa ba phần tử có tích là số chính phương. Tìm số phần tử lớn nhất của $$M$$.

**Bài tập 17 (Iran 1999).** Giả sử $$S = \{1, 2, \ldots, n\}$$ và $$A_1, A_2, \ldots, A_k$$ là các tập con của $$S$$ sao cho với mọi $$1 \le i_1, i_2, i_3, i_4 \le k$$ ta có

$$\lvertA_{i_1} \cup A_{i_2} \cup A_{i_3} \cup A_{i_4}\rvert \le n - 2.$$

Chứng minh rằng $$k \le 2^{n-2}$$.
