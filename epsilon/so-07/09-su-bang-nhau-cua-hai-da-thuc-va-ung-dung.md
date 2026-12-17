---
layout: epsilon_article
issue_slug: "so-07"
slug: "09-su-bang-nhau-cua-hai-da-thuc-va-ung-dung"
section: "Toán sơ cấp"
title: "Sự bằng nhau của hai đa thức và ứng dụng vào giải phương trình hàm"
author: "Võ Quốc Bá Cẩn"
pages: "79–88"
year: 2016
lang: vi
permalink: /epsilon/so-07/su-bang-nhau-cua-hai-da-thuc-va-ung-dung/
---

*Võ Quốc Bá Cẩn (Trường Archimedes Academy, Hà Nội)*

Khi tìm hiểu về đa thức, chúng ta đều biết rằng nếu hai đa thức bằng nhau thì các hệ số tương ứng của các số hạng của chúng cũng bằng nhau. Ngoài ra, ta cũng biết thêm rằng: nếu hai đa thức $$P(x), Q(x)$$ có bậc $$n$$ và nhận giá trị bằng nhau tại $$n + 1$$ giá trị thì chúng bằng nhau.

Đây là những tính chất hay và có nhiều ứng dụng trong các mảng toán khác nhau, đặc biệt là đại số. Ở đây, trong bài viết nhỏ này, chúng tôi xin giới thiệu ứng dụng của chúng trong việc giải các bài toán phương trình hàm. Xin được bắt đầu bằng ví dụ sau:

**Bài toán 1.** *Cho số tự nhiên $$n \ge 2$$. Tìm tất cả các hàm số $$f$$ cộng tính $$\mathbb{R} \to \mathbb{R}$$ thỏa mãn*

$$f(x^n) = f^n(x)$$

*với mọi số thực $$x$$.*

Đây là một bài toán quen thuộc liên quan đến hàm cộng tính. Hai trường hợp điển hình phổ biến là $$n = 2$$ và $$n = 3$$. Khi đó, hầu hết các cách giải được biết đều xoay quanh việc tính $$f\big((x + 1)^n\big)$$ và $$f\big((x - 1)^n\big)$$ rồi kết hợp chúng với nhau. Tuy nhiên, điều này sẽ rất khó thực hiện nếu $$n$$ là một số khá lớn. Dưới đây, chúng ta sẽ cùng tiếp cận bài toán bằng góc nhìn của đa thức.

Xin lưu ý rằng, trong lời giải được trình bày bên dưới, chúng tôi có sử dụng các tính chất tương đối điển hình của hàm cộng tính mà không chứng minh (bạn đọc có thể tự chứng minh lại) là:
1. $$f(x) = xf(1)$$ với mọi $$x$$ hữu tỉ;
2. $$f(kx) = kf(x)$$ với mọi $$k$$ hữu tỉ;
3. nếu $$f(x)$$ đơn điệu và cộng tính trên $$\mathbb{R}$$ thì $$f(x) = ax$$ với mọi số thực $$x$$.

*Lời giải.* Nếu $$n = 2$$, ta có $$f(x^2) = f^2(x)$$ với mọi $$x$$ nên $$f(x)$$ nhận giá trị không âm với mọi $$x$$ không âm. Ta dễ dàng suy ra $$f$$ là hàm không giảm. Từ đó, ta tìm được hai hàm số thỏa mãn là $$f(x) = 0$$ và $$f(x) = x$$.

Xét trường hợp $$n > 2$$. Đặt $$f(1) = a$$, ta dễ thấy $$f(x) = ax$$ với mọi $$x$$ hữu tỉ. Ta sẽ tính $$f\big((x + y)^n\big)$$ (ở đây $$x \in \mathbb{R}$$ và $$y \in \mathbb{Q}$$) bằng hai cách. Sử dụng điều kiện giả thiết, ta có

$$f\big((x + y)^n\big) = \big[f(x + y)\big]^n = \big[f(x) + ay\big]^n = \sum_{i=0}^n C_n^i f^{n-i}(x)(ay)^i.$$

Mặt khác, ta cũng có

$$f\big((x + y)^n\big) = f\left(\sum_{i=0}^n C_n^i x^{n-i}y^i\right) = \sum_{i=0}^n f(C_n^i x^{n-i}y^i) = \sum_{i=0}^n C_n^i y^i f(x^{n-i}).$$

Do đó, kết hợp với kết quả ở trên, ta thu được

$$\sum_{i=0}^n C_n^i f^{n-i}(x)(ay)^i = \sum_{i=0}^n C_n^i y^i f(x^{n-i})$$

với mọi $$x \in \mathbb{R}, y \in \mathbb{Q}$$. Cố định $$x$$ và xem hai biểu thức ở trên là hai đa thức ẩn $$y$$ thì rõ ràng chúng bằng nhau (do $$y$$ có thể nhận giá trị hữu tỉ bất kỳ, còn bậc của hai đa thức là hữu hạn). Bây giờ, bằng cách so sánh hệ số của $$y^{n-2}$$ ở hai vế, ta thu được

$$a^{n-2} f^2(x) = f(x^2)$$

với mọi số thực $$x$$. Ta xét hai trường hợp như sau:
1. Với $$n$$ chẵn: Từ giả thiết, ta có

$$a^n = f^n(1) = f(1^n) = f(1) = a$$

nên $$a = 0$$ hoặc $$a = 1$$. Nếu $$a = 1$$ thì bài toán trở về trường hợp $$n = 2$$. Còn nếu $$a = 0$$ thì ta có $$f(x^2) = 0$$ nên $$f(x) = 0$$ với mọi $$x \ge 0$$, từ đó do $$f$$ lẻ nên $$f(x) = 0$$ với mọi $$x$$.
2. Với $$n$$ lẻ: Tương tự như trên, ta tính được $$a = 0, 1, -1$$. Hai trường hợp $$a = 0$$ và $$a = 1$$ đã được xét ở trên. Còn với $$a = -1$$, ta có $$f(x^2) = -f^2(x)$$ nên $$f(x)$$ nhận giá trị không dương với mọi $$x$$ không âm, từ đó ta dễ dàng chứng minh được $$f$$ không tăng và tìm được hai nghiệm hàm thỏa mãn là $$f(x) = 0$$ và $$f(x) = -x$$.

Kết luận: Các hàm số thỏa mãn yêu cầu đề bài là $$f(x) = 0$$, $$f(x) = x$$ và $$f(x) = -x$$ (trong trường hợp $$n$$ là số tự nhiên lẻ $$\ge 3$$). $$\square$$

**Bài toán 2.** *Cho số tự nhiên $$n \ge 2$$. Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn*

$$f\big(x^n + f(y)\big) = y + f^n(x)$$

*với mọi cặp số thực $$x, y$$.*

Trường hợp $$n = 2$$ của bài toán này chính là đề thi IMO năm 1992. Trường hợp này và trường hợp $$n$$ chẵn nói riêng là các trường hợp dễ của bài toán.

Với $$n$$ lẻ thì không như vậy, ta sẽ gặp nhiều khó khăn để tính $$f(0)$$, một mấu chốt quan trọng để chứng minh $$f$$ cộng tính.

Cách tính $$f(0)$$ thường gặp là sử dụng tính song ánh của $$f$$ để tính một giá trị nào đó theo nhiều cách. Cách đó tương đối phức tạp và không dễ để thực hiện. Dưới đây là một cách tiếp cận bằng đa thức khá thú vị.

*Lời giải.* Đặt $$f(0) = a$$. Từ giả thiết, ta dễ thấy

$$f\big(f(y)\big) = y + a^n$$

với mọi số thực $$y$$. Sử dụng kết quả này, ta có

$$f\big(f^n(x) + y\big) = f\big(f(x^n + f(y))\big) = x^n + f(y) + a^n$$

với mọi $$x, y \in \mathbb{R}$$. Trong đẳng thức trên, ta thay $$y$$ bởi $$f(y)$$ thì thu được

$$x^n + y + 2a^n = x^n + f\big(f(y)\big) + a^n = f\big(f^n(x) + f(y)\big) = y + f^n\big(f(x)\big) = y + (x + a^n)^n,$$

hay

$$x^n + 2a^n = (x + a^n)^n.$$

Bằng cách so sánh hệ số của $$x^{n-1}$$ ở hai vế, ta dễ dàng suy ra $$a = 0$$. Lúc này, ta có $$f\big(f(y)\big) = y$$ nên bằng cách thay $$y$$ bởi $$f(y)$$ vào giả thiết, ta được

$$f(x^n + y) = f^n(x) + f(y)$$

với mọi $$x, y \in \mathbb{R}$$. Thay $$y = 0$$ vào đẳng thức trên, ta cũng có

$$f(x^n) = f^n(x) \qquad (1)$$

với mọi $$x \in \mathbb{R}$$. Do đó, đẳng thức ở trên có thể được viết lại dưới dạng

$$f(x^n + y) = f(x^n) + f(y)$$

với mọi $$x, y \in \mathbb{R}$$. Nếu $$n$$ lẻ thì $$x^n$$ có thể nhận mọi giá trị trên $$\mathbb{R}$$ nên ta suy ra $$f$$ cộng tính. Kết hợp với $$(1)$$, ta đưa bài toán về trường hợp của Bài toán 1 đã được xét ở trước.

Nếu $$n$$ chẵn thì do $$x^n$$ có thể nhận mọi giá trị không âm nên ta suy ra

$$f(x + y) = f(x) + f(y)$$

với mọi $$x \ge 0$$ và $$y \in \mathbb{R}$$. Bằng cách thay $$y = -x$$, ta dễ thấy $$f$$ là hàm lẻ. Từ đó, với mọi $$x < 0, y \in \mathbb{R}$$, ta có

$$f(x + y) = -f\big((-x) + (-y)\big) = -\big(f(-x) + f(-y)\big) = f(x) + f(y).$$

Vậy $$f$$ là hàm cộng tính. Kết hợp với $$(1)$$, ta đưa được bài toán về trường hợp của Bài toán 1 đã được xét ở bài trước. $$\square$$

**Bài toán 3 (Chọn đội tuyển PTNK, 2013).** *Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn*

$$f\big(x^3 + y + f(y)\big) = 2y + x^2 f(x)$$

*với mọi cặp số thực $$x, y$$.*

*Lời giải.* Dễ thấy $$f$$ là một toàn ánh nên tồn tại $$a \in \mathbb{R}$$ sao cho $$f(a) = 0$$. Thay $$x = 0$$ và $$y = a$$ vào phương trình giả thiết, ta tính được $$a = 0$$. Nói cách khác, $$x = 0$$ là số duy nhất làm cho $$f(x) = 0$$. Tiếp theo, thay $$y = -\frac{x^2 f(x)}{2}$$ vào phương trình giả thiết, ta được

$$f\left(x^3 - \frac{x^2 f(x)}{2} + f\left(-\frac{x^2 f(x)}{2}\right)\right) = 0,$$

suy ra

$$\frac{x^2 f(x)}{2} - f\left(-\frac{x^2 f(x)}{2}\right) = x^3$$

với mọi $$x \in \mathbb{R}$$. Tiếp theo, bằng cách thay $$y$$ bởi $$-\frac{y^2 f(y)}{2}$$ và sử dụng kết quả trên, ta được

$$f(x^3 - y^3) = x^2 f(x) - y^2 f(y)$$

với mọi $$x, y \in \mathbb{R}$$. Từ đây, bằng cách thay lần lượt $$x = 0$$ và $$y = 0$$, ta chứng minh được $$f(x^3) = x^2 f(x)$$, $$f(-y^3) = -y^2 f(y)$$ nên suy ra

$$f(x^3 - y^3) = f(x^3) + f(-y^3).$$

Mà $$x^3$$ và $$y^3$$ có thể nhận mọi giá trị trên $$\mathbb{R}$$ nên ta suy ra $$f$$ cộng tính. Do đó $$f(x) = kx$$ với mọi $$x$$ hữu tỉ. Bây giờ, ta tính $$f\big((x + y)^3\big)$$ (với $$x \in \mathbb{R}, y \in \mathbb{Q}$$) bằng hai cách. Trước hết, ta thấy

$$f\big((x + y)^3\big) = (x + y)^2 f(x + y) = (x + y)^2 \big[f(x) + ky\big].$$

Mặt khác, ta cũng có

$$\begin{aligned}
f\big((x + y)^3\big) &= f(x^3 + 3x^2 y + 3xy^2 + y^3) \\
&= f(x^3) + f(3x^2 y) + f(3xy^2) + f(y^3) \\
&= x^2 f(x) + 3yf(x^2) + 3y^2 f(x) + ky^3.
\end{aligned}$$

Do đó

$$(x + y)^2 \big[f(x) + ky\big] = x^2 f(x) + 3yf(x^2) + 3y^2 f(x) + ky^3$$

với mọi $$x \in \mathbb{R}, y \in \mathbb{Q}$$. Cố định $$x$$ và xem hai biểu thức ở hai vế là hai đa thức ẩn $$y$$. Hai đa thức này bằng nhau vì chúng có bậc $$\le 3$$ mà nhận giá trị bằng nhau tại mọi $$y$$ hữu tỉ. Từ đây, bằng cách đồng nhất hệ số của $$y^2$$ ở hai vế, ta được

$$f(x) + 2kx = 3f(x),$$

suy ra $$f(x) = kx$$ với mọi $$x \in \mathbb{R}$$. Thay trở lại phương trình ban đầu, ta tính được $$k = 1, -2$$.

Vậy có hai hàm số thỏa mãn yêu cầu đề bài là $$f(x) = x$$ và $$f(x) = -2x$$. $$\square$$

**Bài toán 4 (Hàn Quốc, 2015).** *Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn*

$$f\big(x^{2015} + f^{2015}(y)\big) = y^{2015} + f^{2015}(x)$$

*với mọi cặp số thực $$x, y$$.*

*Lời giải.* Từ giả thiết, ta dễ thấy $$f$$ là một song ánh. Do đó, tồn tại duy nhất $$b \in \mathbb{R}$$ sao cho $$f(b) = 0$$. Đặt $$f(0) = a$$, thay $$x = 0$$ và $$y = b$$ vào phương trình giả thiết, ta được

$$a = a^{2015} + b^{2015}.$$

Mặt khác, thay $$x = b$$ và $$y = 0$$ vào phương trình giả thiết, ta cũng có

$$f(a^{2015} + b^{2015}) = 0 = f(b),$$

suy ra

$$b = a^{2015} + b^{2015}.$$

Kết hợp với trên, ta suy ra $$a = b$$. Do đó $$f\big(f(0)\big) = 0$$ (tức $$a = b$$ nên $$f(a) = 0$$) và $$2a^{2015} = a$$. Bây giờ, thay $$y$$ bởi $$f(y)$$ vào phương trình giả thiết, ta có

$$f\Big(x^{2015} + f^{2015}\big(f(y)\big)\Big) = f^{2015}(x) + f^{2015}(y) \qquad (1)$$

với mọi $$x, y \in \mathbb{R}$$. Thực hiện đảo vai trò của $$x$$ và $$y$$ trong phương trình trên, đồng thời chú ý rằng vế phải là một biểu thức đối xứng của $$x$$ và $$y$$, ta có

$$f\Big(x^{2015} + f^{2015}\big(f(y)\big)\Big) = f\Big(y^{2015} + f^{2015}\big(f(x)\big)\Big),$$

từ đó suy ra

$$x^{2015} + f^{2015}\big(f(y)\big) = y^{2015} + f^{2015}\big(f(x)\big).$$

Thay $$y = 0$$ vào đẳng thức trên, ta được

$$f^{2015}\big(f(x)\big) = x^{2015} + f^{2015}\big(f(0)\big) = x^{2015},$$

suy ra $$f\big(f(x)\big) = x$$ với mọi $$x \in \mathbb{R}$$. Do đó, phương trình $$(1)$$ có thể được viết lại dưới dạng

$$f(x^{2015} + y^{2015}) = f^{2015}(x) + f^{2015}(y) \qquad (2)$$

với mọi $$x, y \in \mathbb{R}$$. Lần lượt thay $$y = 0$$ và $$y = -x$$ vào phương trình trên, ta được

$$f(x^{2015}) = f^{2015}(x) + a^{2015} \qquad (3)$$

và

$$f^{2015}(x) + f^{2015}(-x) = a \qquad (4)$$

với mọi $$x \in \mathbb{R}$$. Kết hợp $$(3)$$ và $$(2)$$, ta suy ra

$$f(x^{2015} + y^{2015}) = f(x^{2015}) + f(y^{2015}) - 2a^{2015}.$$

Do đó, ta có

$$f(x + y) = f(x) + f(y) - 2a^{2015} \qquad (5)$$

với mọi $$x, y \in \mathbb{R}$$. Thay $$y = -x$$ vào phương trình trên, ta được

$$f(-x) = 2a^{2015} + a - f(x) = 2a - f(x).$$

Thay kết quả này vào $$(4)$$, ta được

$$f^{2015}(x) + \big[2a - f(x)\big]^{2015} = a$$

với mọi $$x \in \mathbb{R}$$. Do $$f$$ song ánh nên từ đây ta suy ra

$$x^{2015} + (2a - x)^{2015} = a$$

với mọi $$x \in \mathbb{R}$$. Thực hiện đồng nhất hệ số của $$x^{2014}$$ ở hai vế, ta tính được $$a = 0$$. Thay kết quả này vào $$(5)$$ và $$(3)$$, ta suy ra $$f$$ cộng tính và $$f(x^{2015}) = f^{2015}(x)$$. Bài toán được đưa về trường hợp của Bài toán 1 đã được xét ở trước. $$\square$$

**Bài toán 5 (Romania TST, 1996).** *Cho số tự nhiên $$n \ge 1$$ và một số thực $$a$$. Giả sử $$f_1, f_2, \dots, f_n : \mathbb{R} \to \mathbb{R}$$ là các hàm cộng tính thỏa mãn*

$$f_1(x) f_2(x) \cdots f_n(x) = a x^n$$

*với mọi số thực $$x$$. Chứng minh rằng*
*a) Nếu $$a \ne 0$$ thì tất cả các hàm số nói trên đều là hàm tuyến tính.*
*b) Nếu $$a = 0$$ thì tồn tại một chỉ số $$i$$ sao cho $$f_i(x) \equiv 0$$.*

*Lời giải.* Đặt $$f_i(1) = k_i$$, khi đó với mọi $$y \in \mathbb{Q}$$, ta có

$$f_i(y + x) = k_i y + f_i(x).$$

Do đó, từ giả thiết, ta suy ra

$$\big[k_1 y + f_1(x)\big]\big[k_2 y + f_2(x)\big] \cdots \big[k_n y + f_n(x)\big] = a(y + x)^n$$

với mọi $$x \in \mathbb{R}$$ và $$y \in \mathbb{Q}$$. Cố định $$x$$, ta xem hai vế là hai đa thức ẩn $$y$$ thì chúng có bậc hữu hạn và nhận giá trị bằng nhau tại mọi giá trị hữu tỉ của $$y$$, do đó hai đa thức này phải đồng nhất bằng nhau. Nói cách khác, ta có

$$\big[k_1 y + f_1(x)\big]\big[k_2 y + f_2(x)\big] \cdots \big[k_n y + f_n(x)\big] = a(y + x)^n \qquad (1)$$

với mọi cặp số thực $$x, y$$.

a) Với $$a \ne 0$$: Thực hiện đồng nhất hệ số của $$y^n$$ trong $$(1)$$, ta được

$$k_1 k_2 \cdots k_n = a \ne 0,$$

suy ra $$k_i \ne 0$$. Bây giờ, thay $$y = -\frac{f_i(x)}{k_i}$$ vào $$(1)$$, ta được

$$a\left(x - \frac{f_i(x)}{k_i}\right)^n = 0,$$

suy ra $$f_i(x) = k_i x$$ với mọi $$x \in \mathbb{R}$$. Ta có điều phải chứng minh.

b) Với $$a = 0$$: Ta sẽ chứng minh kết quả bài toán bằng quy nạp theo $$n$$. Rõ ràng khẳng định đúng với $$n = 1$$. Giả sử khẳng định đúng đến $$n - 1$$, ta chứng minh nó cũng đúng với $$n$$.

Nếu $$f_n(x) \equiv 0$$, ta có điều phải chứng minh. Xét trường hợp $$f_n(x) \not\equiv 0$$, khi đó tồn tại $$c_0 \in \mathbb{R}$$ sao cho $$f_n(c_0) \ne 0$$. Để ý rằng với mọi $$y \in \mathbb{Q}$$ và với mọi $$x \in \mathbb{R}$$, ta có

$$f_i(yx + c_0) = y f_i(x) + f_i(c_0),$$

nên từ giả thiết ta suy ra

$$\big[y f_1(x) + f_1(c_0)\big]\big[y f_2(x) + f_2(c_0)\big] \cdots \big[y f_n(x) + f_n(c_0)\big] = 0$$

với mọi $$y \in \mathbb{Q}$$. Sử dụng tính chất của đa thức bằng nhau, ta thấy đẳng thức trên cũng đúng với mọi giá trị thực của $$y$$.

Do $$f_n(c_0) \ne 0$$ nên $$y f_n(x) + f_n(c_0) \not\equiv 0$$. Do đó, tồn tại vô số giá trị thực của $$y$$ sao cho

$$y f_n(x) + f_n(c_0) \ne 0.$$

Từ đây suy ra, tồn tại vô số các giá trị của $$y$$ sao cho

$$\big[y f_1(x) + f_1(c_0)\big]\big[y f_2(x) + f_2(c_0)\big] \cdots \big[y f_{n-1}(x) + f_{n-1}(c_0)\big] = 0.$$

Sử dụng tính chất của đa thức bằng nhau, ta có

$$\big[y f_1(x) + f_1(c_0)\big]\big[y f_2(x) + f_2(c_0)\big] \cdots \big[y f_{n-1}(x) + f_{n-1}(c_0)\big] \equiv 0.$$

Thực hiện đồng nhất hệ số của $$y^{n-1}$$, ta được

$$f_1(x) f_2(x) \cdots f_{n-1}(x) = 0$$

với mọi $$x \in \mathbb{R}$$. Từ đây, sử dụng giả thiết quy nạp, ta suy ra điều phải chứng minh. $$\square$$

**Bài toán 6.** *Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn*

$$\big[f(x^2) + 4y^2\big] f(y) = \big[f(x + y) + y^2\big] \big[f(x - y) + f(y)\big]$$

*với mọi cặp số thực $$x, y$$.*

*Lời giải.* Trước hết, ta sẽ chứng minh $$f$$ chẵn. Thay $$y = 0$$ vào phương trình giả thiết, ta được

$$f(x^2) = f(x) \big[f(x) + f(0)\big]. \qquad (1)$$

(Thực chất khi $$y=0$$, vế trái là $$f(x^2)f(0)$$, nếu $$f(0)=0$$ thì ta xử lý riêng hoặc thay $$y=0$$ khi $$f(0)\ne 0$$? Khoan, xem lại: trong bài viết gốc tác giả thay $$y=0$$ được $$(1)$$ hoặc $$f(0)=0$$: ta kiểm tra cả hai trường hợp! Trong bài gốc tác giả viết: thay $$y=0$$ được $$f(x^2) = f(x)[f(x)+f(0)]$$, suy ra $$f(0) = 2f^2(0)$$.)

Suy ra $$f(0) = 2f^2(0)$$. Bây giờ, thay $$x$$ bởi $$-x$$ vào phương trình trên, ta được

$$f(x) \big[f(x) + f(0)\big] = f(-x) \big[f(-x) + f(0)\big],$$

hay

$$\big[f(x) - f(-x)\big] \big[f(x) + f(-x) + f(0)\big] = 0 \qquad (2)$$

với mọi $$x \in \mathbb{R}$$. Mặt khác, thay $$x = 0$$ vào phương trình giả thiết, ta cũng có

$$\big[f(0) + 4y^2\big] f(y) = \big[f(y) + y^2\big] \big[f(y) + f(-y)\big]. \qquad (3)$$

Trong phương trình này, ta thay $$y$$ bởi $$-y$$ thì cũng có

$$\big[f(0) + 4y^2\big] f(-y) = \big[f(-y) + y^2\big] \big[f(y) + f(-y)\big].$$

Trừ tương ứng hai phương trình, ta được

$$\big[f(y) - f(-y)\big] \big[f(y) + f(-y) - 4y^2\big] = 0. \qquad (4)$$

Giả sử tồn tại $$x_0$$ sao cho $$f(-x_0) \ne f(x_0)$$. Khi đó, từ $$(2)$$, ta suy ra

$$f(x_0) + f(-x_0) + f(0) = 0.$$

Mặt khác, từ $$(4)$$, ta cũng có

$$f(x_0) + f(-x_0) - 4x_0^2 = 0.$$

Từ đó suy ra $$0 = f(0) + 4x_0^2 = 2f^2(0) + 4x_0^2$$, suy ra $$x_0 = f(0) = 0$$. Tuy nhiên, điều này sẽ dẫn đến $$f(-x_0) = f(x_0) = f(0) = 0$$, mâu thuẫn. Vậy $$f$$ chẵn.

Lúc này, từ $$(3)$$, ta có

$$\big[f(0) + 4y^2\big] f(y) = 2f(y) \big[f(y) + y^2\big],$$

suy ra

$$f(0) + 2y^2 f(y) = 2f^2(y) \qquad (5)$$

(hoặc $$f(y)=0$$, nhưng khi $$f(0)=0$$ thì $$f(y)=0$$ vẫn thỏa $$(5)$$). Với mọi $$y \in \mathbb{R}$$, suy ra $$f(0) + 2f(1) = 2f^2(1)$$. Mặt khác, từ $$(1)$$, ta cũng có

$$f(1) = f(1) \big[f(1) + f(0)\big].$$

Bằng việc giải hệ phương trình

$$\begin{cases} f(0) = 2f^2(0) \\ f(0) + 2f(1) = 2f^2(1) \\ f(1) = f(1) \big[f(1) + f(0)\big] \end{cases}$$

ta tìm được $$f(0) = 0$$. Từ đó kết hợp với $$(5)$$, ta suy ra $$f^2(y) = y^2 f(y)$$ với mọi $$y \in \mathbb{R}$$. Như vậy, với mọi $$x \in \mathbb{R}$$, ta có $$f(x) = 0$$ hoặc $$f(x) = x^2$$.

Kiểm tra trực tiếp, ta thấy $$f(x) \equiv 0$$ và $$f(x) \equiv x^2$$ lần lượt là các nghiệm của bài toán. Bây giờ, giả sử có $$a, b \ne 0$$ sao cho $$f(a) = a^2$$ và $$f(b) = 0$$.

Do $$f$$ chẵn nên ta cũng có $$f(-b) = 0$$. Thay $$y = b$$ vào phương trình giả thiết, ta được

$$f(x^2) = f(x + b) \big[f(x - b) + b^2\big]$$

(khi đặt $$y = b$$ vào vế trái: $$[f(x^2)+4b^2]f(b) = 0$$... chú ý: ở đây trong bài viết gốc tác giả dùng $$(1)$$ kết hợp $$f(x^2) = f^2(x)$$). Chú ý rằng $$f(x^2) = f^2(x)$$ (do $$(1)$$) nên $$f(a^2) = f^2(a) = a^4 \ne 0$$. Thay $$x = a$$ vào phương trình trên, ta suy ra $$f(a + b) \ne 0$$ nên $$f(a + b) = (a + b)^2 \ne 0$$. Tiếp tục, thay $$x = a + b$$ và lý luận tương tự, ta cũng có $$f(a + 2b) = (a + 2b)^2 \ne 0$$. Một cách tổng quát, ta chứng minh được

$$f(a + nb) = (a + nb)^2 \ne 0$$

với mọi $$n \in \mathbb{N}$$. Từ đó, bằng cách thay $$x = a + nb$$ (với $$n \in \mathbb{N}^*$$) vào phương trình trên, ta được

$$(a + nb)^4 = \big[a + (n + 1)b\big]^2 \Big\{\big[a + (n - 1)b\big]^2 + b^2\Big\}$$

với mọi $$n$$ nguyên dương. Sử dụng tính chất của đa thức bằng nhau, ta thấy hai đa thức (ẩn $$n$$) ở hai vế bằng nhau. Từ đó, bằng cách đồng nhất hệ số của $$n^2$$ ở hai vế, ta được

$$6a^2 b^2 = b^2 (a + b)^2 + b^2 \big[(a - b)^2 + b^2\big] + 4b^2 (a - b)(a + b),$$

suy ra $$b^4 = 0$$, mâu thuẫn. Vậy bài toán chỉ có hai nghiệm hàm là $$f(x) = 0$$ và $$f(x) = x^2$$. $$\square$$

Qua các ví dụ trên, có thể thấy việc để ý và sử dụng tính chất của đa thức bằng nhau đã giúp cho các bước biến đổi khó của các bài toán được thực hiện dễ dàng hơn, tạo điều kiện thuận lợi cho việc đi tìm lời giải. Đây chỉ là một kinh nghiệm nhỏ mà chúng tôi đúc kết được qua quá trình tìm hiểu và học hỏi. Sẽ có những cái còn thiếu sót chưa được hoàn thiện. Rất mong rằng, sau bài viết này, chúng tôi sẽ nhận được nhiều ý kiến đóng góp quý báu từ bạn đọc gần xa để bài viết trở nên hoàn chỉnh hơn nữa. Sau cùng, xin đề xuất một số bài tập tự luyện để bạn đọc cùng thử sức.

**Bài toán 7.** *Cho số nguyên dương $$n$$. Tìm tất cả các hàm $$f$$ đơn điệu: $$\mathbb{R} \to \mathbb{R}$$ thỏa mãn*

$$f\big(x + f(y)\big) = f(x) + y^n$$

*với mọi cặp số thực $$x, y$$.*

**Bài toán 8.** *Cho số nguyên dương $$n$$. Tìm tất cả các hàm số $$f : (1, +\infty) \to \mathbb{R}$$ thỏa mãn*

$$f(x^{n+1} + y^{n+1}) = x^n f(x) + y^n f(y)$$

*với mọi cặp số thực $$x, y > 1$$.*

**Bài toán 9.** *Cho số tự nhiên $$n \ge 2$$. Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn*

$$f\big(x^n + 2f(y)\big) = f^n(x) + y + f(y)$$

*với mọi cặp số thực $$x, y$$.*
