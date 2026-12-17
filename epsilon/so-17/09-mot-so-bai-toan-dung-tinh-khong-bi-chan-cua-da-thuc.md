---
layout: epsilon_article
issue_slug: "so-17"
slug: "09-mot-so-bai-toan-dung-tinh-khong-bi-chan-cua-da-thuc"
section: "Toán học & Olympic"
title: "Một số bài toán dùng tính không bị chặn của đa thức"
author: "Đào Xuân Luyện"
pages: "87–98"
year: 2020
lang: vi
permalink: /epsilon/so-17/mot-so-bai-toan-dung-tinh-khong-bi-chan-cua-da-thuc/
---

*Đào Xuân Luyện*
*(Trường THPT chuyên Lê Quý Đôn, Bình Định)*

> **Tóm tắt.** Các bài toán về đa thức nói chung và nói riêng các bài toán về đa thức sử dụng tính không bị chặn của đa thức có vị trí rất quan trọng trong nhiều phân môn của toán học như giải tích, số học, biểu diễn xấp xỉ,... Các bài toán liên quan đến đa thức cũng thường xuất hiện trong các đề thi học sinh giỏi các cấp, thi olympic và trong cuộc thi IMO. Các tài liệu viết về đa thức cũng tương đối nhiều, ở đây tác giả chỉ đề cập về việc sử dụng tính không bị chặn của đa thức (khác hằng) trong một số dạng toán.

### 1. Một số mệnh đề cơ bản

Các đa thức nói về tính không bị chặn ở trong bài viết nếu không nói gì thì ta hiểu là đa thức có bậc dương.

Ngoài phần lý thuyết cơ bản về đa thức như định nghĩa, các khái niệm như bậc, nghiệm, định lý Viet, định lý Bézout, định lý cơ bản của đại số, tính liên tục, tính khả vi..., ở đây bổ sung thêm một số kết quả sau.

**Mệnh đề 1.** *Cho số nguyên dương $$n$$ và đa thức hệ số thực*

$$f(x) = a_n x^n + a_{n-1} x^{n-1} + \dots + a_1 x + a_0, \quad a_n \neq 0.$$

1. *Khi $$n$$ lẻ:*
   - *a) Nếu $$a_n > 0$$ thì $$\lim_{x \to -\infty} f(x) = -\infty$$, $$\lim_{x \to +\infty} f(x) = +\infty$$.*
   - *b) Nếu $$a_n < 0$$ thì $$\lim_{x \to -\infty} f(x) = +\infty$$, $$\lim_{x \to +\infty} f(x) = -\infty$$.*
2. *Khi $$n$$ chẵn:*
   - *a) Nếu $$a_n > 0$$ thì $$\lim_{x \to -\infty} f(x) = \lim_{x \to +\infty} f(x) = +\infty$$.*
   - *b) Nếu $$a_n < 0$$ thì $$\lim_{x \to -\infty} f(x) = \lim_{x \to +\infty} f(x) = -\infty$$.*

**Hệ quả.** *Cho số nguyên dương $$n$$ và đa thức hệ số thực*

$$f(x) = a_n x^n + a_{n-1} x^{n-1} + \dots + a_1 x + a_0, \quad a_n \neq 0.$$

1. *Khi $$n$$ lẻ:*
   - *a) Nếu $$a_n > 0$$ thì tồn tại $$\alpha > 0$$ để $$f(\alpha) > 0$$ và tồn tại $$\beta < 0$$ để $$f(\beta) < 0$$.*
   - *b) Nếu $$a_n < 0$$ thì tồn tại $$\alpha > 0$$ để $$f(\alpha) < 0$$ và tồn tại $$\beta < 0$$ để $$f(\beta) > 0$$.*
2. *Khi $$n$$ chẵn:*
   - *a) Nếu $$a_n > 0$$ thì tồn tại $$\alpha > 0$$ để $$f(\alpha) > 0$$ và tồn tại $$\beta < 0$$ để $$f(\beta) > 0$$.*
   - *b) Nếu $$a_n < 0$$ thì tồn tại $$\alpha > 0$$ để $$f(\alpha) < 0$$ và tồn tại $$\beta < 0$$ để $$f(\beta) < 0$$.*

**Mệnh đề 2.** *Cho các số nguyên dương $$m, n$$ và các đa thức hệ số thực*

$$f(x) = a_n x^n + a_{n-1} x^{n-1} + \dots + a_1 x + a_0, \quad a_n \neq 0,$$

$$g(x) = b_m x^m + b_{m-1} x^{m-1} + \dots + b_1 x + b_0, \quad b_m \neq 0.$$

1. *Khi $$n > m$$:*
   - *a) $$\lim_{x \to +\infty} \frac{f(x)}{g(x)} = +\infty$$ nếu $$a_n \cdot b_m > 0$$.*
   - *b) $$\lim_{x \to +\infty} \frac{f(x)}{g(x)} = -\infty$$ nếu $$a_n \cdot b_m < 0$$.*
2. *Khi $$n = m$$ thì $$\lim_{x \to -\infty} \frac{f(x)}{g(x)} = \lim_{x \to +\infty} \frac{f(x)}{g(x)} = \frac{a_n}{b_n}$$.*
3. *Khi $$n < m$$ thì $$\lim_{x \to -\infty} \frac{f(x)}{g(x)} = \lim_{x \to +\infty} \frac{f(x)}{g(x)} = 0$$.*

**Mệnh đề 3.** *Nếu hàm số đa thức hệ số thực $$y = f(x)$$ là hàm số tuần hoàn thì $$f(x)$$ là hằng số.*

**Chứng minh mệnh đề.** Rõ ràng nếu $$f(x) = C$$ với $$C$$ là hằng số thì $$f(x)$$ là hàm số tuần hoàn.

Giả sử $$f(x)$$ có bậc dương và tuần hoàn. Gọi $$T > 0$$ là một chu kỳ của $$f(x)$$. Xét trên đoạn $$[0; T]$$, do đa thức $$f(x)$$ liên tục nên nó nhận giá trị nhỏ nhất $$m$$ và giá trị lớn nhất $$M$$ trên đoạn $$[0; T]$$.

Mặt khác, $$f(x)$$ có bậc dương và tuần hoàn chu kỳ $$T$$ nên nó nhận giá trị trên đoạn $$[m; M]$$ với mọi $$x \in \mathbb{R}$$. Điều này mâu thuẫn với mệnh đề ở trên. Mệnh đề được chứng minh xong. $$\square$$

### 2. Sử dụng tính không bị chặn của đa thức trong các bài toán liên quan đến số học và đa thức nhận giá trị nguyên

Các bài toán đa thức liên quan đến số học thường rất khó. Chúng ta xét sau đây một số bài toán liên quan đến vấn đề này.

**Bài toán 1.** *Cho các số nguyên không âm $$m, n$$ thỏa $$m + n > 0$$ và hai đa thức*

$$f(x) = x^n + a_1 x^{n-1} + \dots + a_n,$$

$$g(x) = x^m + b_1 x^{m-1} + \dots + b_m,$$

*sao cho với mọi số thực $$x$$, ta có $$f(x)$$ là bình phương của một số nguyên khi và chỉ khi $$g(x)$$ là bình phương của một số nguyên. Chứng minh rằng tồn tại đa thức $$\Phi(x)$$ hệ số thực sao cho $$f(x) \cdot g(x) = \Phi^2(x)$$.*

**Lời giải.** Nếu $$n > 0, m = 0$$ thì $$g(x) = a^2$$ và $$f(x)$$ là số chính phương $$\forall x \in \mathbb{R}$$, điều này vô lý vì $$f(x)$$ liên tục trên $$\mathbb{R}$$.

Nếu $$m > 0, n > 0$$, khi đó tồn tại khoảng $$[N, +\infty)$$ để các hàm $$f, g$$ tăng thực sự. Gọi $$a^2, b^2$$ là các số chính phương đầu tiên lớn hơn hay bằng $$f(N), g(N)$$. Vì $$f$$ liên tục nên tồn tại dãy

$$N \le x_0 < x_1 < \dots < x_n,$$

sao cho $$f(x_n) = (a + n)^2, \forall n \ge 0$$. Ta sẽ chứng minh $$g(x_n) = (b + n)^2, \forall n \ge 0$$ bằng quy nạp.

Với $$n = 0$$, khẳng định đúng. Giả sử khẳng định đúng với $$n \ge 0$$, ta sẽ chứng minh $$g(x_{n+1}) = (b + n + 1)^2$$. Giả sử trái lại $$g(x_{n+1}) = (b + m)^2, m \neq n + 1$$, tồn tại $$x_0$$ sao cho $$g(x_0) = (b + n + 1)^2$$. Ta có

$$g(x_n) < g(x_0) < g(x_{n+1}) \implies x_n < x_0 < x_{n+1},$$

suy ra

$$f(x_n) < f(x_0) < f(x_{n+1}) \implies (a + n)^2 < f(x_0) < (a + n + 1)^2,$$

điều này vô lý vì $$f(x_0)$$ là số chính phương. Vậy $$g(x_{n+1}) = (b + n + 1)^2$$, phép quy nạp hoàn tất.

Từ đó, ta có

$$\sqrt{f(x_n)} - \sqrt{g(x_n)} = a - b \implies f(x_n) + g(x_n) - 2\sqrt{f(x_n) \cdot g(x_n)} = (a - b)^2,$$

suy ra

$$f(x_n) \cdot g(x_n) = \left[\frac{f(x_n) + g(x_n) - (a - b)^2}{2}\right]^2.$$

Như vậy, nếu đặt

$$\Phi(x) = \frac{f(x) + g(x) - (a - b)^2}{2}$$

thì $$f(x) \cdot g(x) = \Phi^2(x)$$. Ta được điều phải chứng minh. $$\square$$

**Nhận xét 1.** Để giải quyết bài toán chúng ta cần nhiều kiến thức liên quan như tính liên tục, tính không bị chặn của đa thức, lý thuyết về dãy số,... để xây dựng dãy giá trị hàm. Đây là bài toán rất khó và hay.

**Bài toán 2 (USAMO).** *Chứng minh rằng mọi đa thức monic (đa thức có hệ số cao nhất bằng $$1$$) bậc $$n$$ hệ số thực đều là trung bình cộng của hai đa thức monic bậc $$n$$ có $$n$$ nghiệm thực.*

**Lời giải.** Gọi $$f(x)$$ là đa thức monic bậc $$n$$ hệ số thực.

Nếu $$n = 1$$ thì $$f(x) = x + a$$, với $$a \in \mathbb{R}$$. Đặt $$P(x) = x$$, $$Q(x) = x + 2a$$ thì $$P(x), Q(x)$$ có $$1$$ nghiệm thực và $$f(x) = \frac{P(x) + Q(x)}{2}$$.

Nếu $$n > 1$$, xét

$$g(x) = (x - 2)(x - 4)\dots(x - 2(n - 1))$$

có bậc $$n - 1$$. Đặt $$P(x) = x^n - k g(x)$$ và $$Q(x) = 2f(x) - x^n + k g(x)$$ thì $$P(x), Q(x)$$ là các đa thức monic bậc $$n$$ hệ số thực và $$f(x) = \frac{P(x) + Q(x)}{2}$$. Ta sẽ chứng minh với $$k$$ đủ lớn thì $$P(x), Q(x)$$ có $$n$$ nghiệm thực.

Xét các giá trị của $$g(x)$$ tại $$n$$ điểm $$1, 3, \dots, 2n - 1$$, những giá trị này đan dấu và có giá trị nhỏ nhất bằng $$1$$ (vì nhiều nhất hai trong các thừa số có giá trị tuyệt đối bằng $$1$$ và các thừa số còn lại có giá trị tuyệt đối lớn hơn $$2$$).

Mặt khác, tồn tại hằng số $$c > 0$$ sao cho với $$0 \le x \le 2n$$, ta có

$$\lvert x \rvert^n < c, \quad \lvert 2f(x) - x^n \rvert < c.$$

Lấy $$k > c$$ thì $$P(x), Q(x)$$ có giá trị đan dấu tại $$n$$ điểm $$x = 1, 3, 5, \dots, 2n - 1$$, nên $$P(x), Q(x)$$ đều có ít nhất $$n - 1$$ nghiệm thực. Mà chúng là các đa thức bậc $$n$$ nên mỗi đa thức đều có đủ $$n$$ nghiệm thực. Bài toán được giải quyết. $$\square$$

**Nhận xét 2.** Đây là bài toán biểu diễn một đa thức monic bậc $$n$$ bất kỳ qua hai đa thức cùng bậc có đủ $$n$$ nghiệm thực. Việc xây dựng hai đa thức $$P(x), Q(x)$$ rất hay và kỹ thuật này có thể nghĩ đến khi gặp các bài toán về biểu diễn đa thức.

**Bài toán 3.** *Cho $$f(x)$$ là đa thức bậc không bé hơn $$2$$ với hệ số hữu tỷ và dãy số hữu tỷ $$a_1, a_2, \dots$$ thỏa mãn $$f(a_{n+1}) = a_n$$, với mọi số nguyên dương $$n$$. Chứng minh rằng tồn tại số nguyên dương $$N$$ để với mọi số nguyên dương $$n$$ thì $$N a_n$$ là số nguyên.*

**Lời giải.** Trước tiên, ta chứng minh dãy $$(a_n)$$ bị chặn.

Do $$\deg f > 1$$ nên $$\lim_{x \to \infty} \frac{\lvert f(x) \rvert}{\lvert x \rvert} = +\infty$$, do đó

$$\exists M \ge \lvert a_1 \rvert : \lvert f(x) \rvert \ge \lvert x \rvert, \quad \forall \lvert x \rvert \ge M.$$

Ta sẽ chứng minh $$\lvert a_n \rvert \le M, \forall n \ge 1$$. Thật vậy, giả sử $$\exists a_n : \lvert a_n \rvert > M$$, khi đó

$$\lvert a_{n-1} \rvert = \lvert f(a_n) \rvert \ge \lvert a_n \rvert > M, \quad \lvert a_{n-2} \rvert = \lvert f(a_{n-1}) \rvert \ge \lvert a_{n-1} \rvert > M, \quad \dots, \quad \lvert a_1 \rvert > M,$$

trái với cách chọn $$M$$. Như vậy $$(a_n)$$ bị chặn.

Do $$f(x)$$ có hệ số hữu tỉ nên ta có thể viết $$f(x)$$ dưới dạng

$$f(x) = \frac{b_m x^m + \dots + b_0}{c},$$

trong đó $$b_0, b_1, \dots, b_m, c$$ là số nguyên. Giả sử $$a_1 = \frac{p}{q}$$, với $$p, q$$ nguyên.

Ta đặt $$N = q b_m$$, khi đó $$N a_1 = p b_m$$ nguyên. Giả sử $$N a_n$$ nguyên, ta sẽ chứng minh $$N a_{n+1}$$ nguyên. Xét đa thức

$$P(x) = \frac{c N^m}{b_m} \cdot \left(f\left(\frac{x}{N}\right) - a_n\right),$$

thì $$P(x)$$ là đa thức monic hệ số nguyên. Mà $$f(a_{n+1}) = a_n$$ nên $$P(N a_{n+1}) = 0$$. Như vậy $$N a_{n+1}$$ là nghiệm hữu tỉ của $$P(x)$$, và do đó nó cũng là nghiệm nguyên. Bài toán được giải quyết. $$\square$$

**Bài toán 4.** *Cho đa thức*

$$P(x) = x^{2017} - 18x^{2016} + 11x^{2015} + 6x + 1.$$

*Với $$a_0$$ là số nguyên bất kỳ khác $$0$$ cho trước, xác định dãy $$(a_n)$$ như sau $$a_{n+1} = P(a_n)$$. Chứng minh rằng với mọi cặp số nguyên dương $$m, n$$ phân biệt thì $$a_m, a_n$$ nguyên tố cùng nhau.*

**Lời giải.** Dễ thấy $$(a_n)$$ là dãy số nguyên khác $$0$$ vì $$P(x)$$ không có nghiệm nguyên.

Do $$P(0) = P(1) = 1$$ nên $$P(x) = x(x - 1)Q(x) + 1$$. Ta sẽ chứng minh bằng quy nạp

$$a_n \equiv 1 \pmod{a_0 a_1 \dots a_{n-1}}.$$

- Với $$n = 1$$, ta có

$$a_1 = P(a_0) = a_0(a_0 - 1)Q(a_0) + 1 \equiv 1 \pmod{a_0}.$$

- Giả sử đúng với $$n$$, tức là $$a_n \equiv 1 \pmod{a_0 a_1 \dots a_{n-1}}$$, hay $$a_n = k a_0 a_1 \dots a_{n-1} + 1, k \in \mathbb{Z}$$. Khi đó

$$a_{n+1} = P(a_n) = a_n(a_n - 1)Q(a_n) + 1 = k a_0 a_1 \dots a_{n-1} a_n Q(a_n) + 1,$$

suy ra $$a_{n+1} \equiv 1 \pmod{a_0 a_1 \dots a_{n-1} a_n}$$.

Không mất tính tổng quát, giả sử $$m < n$$ và đặt $$d = (a_m, a_n)$$. Khi đó, tích $$a_0 a_1 \dots a_{n-1}$$ chứa thừa số $$a_m$$ nên chia hết cho $$d$$, suy ra $$a_n - 1$$ chia hết cho $$d$$. Nói cách khác, $$a_n, a_n - 1$$ đều chia hết cho $$d$$ nên $$d = 1$$. Vậy $$(a_m, a_n) = 1, \forall m \neq n$$. $$\square$$

**Bài toán 5.** *Cho đa thức*

$$P(x) = x^{2018} + a_{20} x^{20} + a_{11} x^{11} + a_{10} x^{10} + \dots + a_1 x + 2017,$$

*trong đó các hệ số $$a_k$$ là các số nguyên có giá trị tuyệt đối không lớn hơn $$100$$. Chứng minh rằng không thể phân tích đa thức $$P(x)$$ thành tích của hai đa thức hệ số nguyên có bậc dương.*

**Lời giải.** Theo định lý cơ bản của đại số, $$P(x)$$ có đủ $$2018$$ nghiệm (thực hay phức). Gọi $$z$$ là một nghiệm của $$P(x)$$, ta sẽ chứng minh $$\lvert z \rvert > 1$$.

Thật vậy, giả sử $$\lvert z \rvert \le 1$$. Ta có

$$P(z) = z^{2018} + a_{20} z^{20} + a_{11} z^{11} + a_{10} z^{10} + \dots + a_1 z + 2017 = 0,$$

suy ra

$$\begin{aligned}
2017 &= \lvert z^{2018} + a_{20} z^{20} + a_{11} z^{11} + a_{10} z^{10} + \dots + a_1 z \rvert \\
&\le \lvert z^{2018} \rvert + \lvert a_{20} z^{20} \rvert + \lvert a_{11} z^{11} \rvert + \dots + \lvert a_1 z \rvert \\
&\le 1 + \lvert a_{20} \rvert + \lvert a_{11} \rvert + \dots + \lvert a_1 \rvert \le 1 + 12 \cdot 100 = 1201,
\end{aligned}$$

vô lý, do đó $$\lvert z \rvert > 1$$.

Giả sử $$P(x) = g(x) \cdot h(x)$$, trong đó $$g(x), h(x)$$ là các đa thức hệ số nguyên có bậc dương thì

$$\lvert P(0) \rvert = \lvert g(0) \rvert \cdot \lvert h(0) \rvert = 2017.$$

Mà $$2017$$ là số nguyên tố nên $$\lvert g(0) \rvert = 1$$ hoặc $$\lvert h(0) \rvert = 1$$.

Không mất tính tổng quát, giả sử $$\lvert g(0) \rvert = 1$$, với $$1 \le \deg g = m \le 2017$$ và hệ số cao nhất của $$g(x), h(x)$$ đều bằng $$1$$. Gọi $$z_1, z_2, \dots, z_m$$ là các nghiệm phức của $$g(x)$$ thì chúng cũng là các nghiệm phức của $$P(x)$$, do đó $$\lvert z_k \rvert > 1, \forall k = 1, 2, \dots, m$$. Nhưng theo định lý Viet, ta lại có

$$\lvert z_1 z_2 \dots z_m \rvert = \lvert g(0) \rvert = 1,$$

vô lý. Vậy $$P(x)$$ không thể phân tích thành tích của hai đa thức hệ số nguyên có bậc dương. $$\square$$

**Bài toán 6.** *Ký hiệu $$p_k$$ là số nguyên tố thứ $$k$$. Chứng minh rằng với mọi số nguyên dương $$n$$ thì phương trình*

$$2018 x^4 + 108 n^3 = 15 n x^3 + 4n(p_{n+1} + p_{n+2})x^2 + 18n^2(p_{n+2} + p_{n+3} - 3n)x + 1925 n^4$$

*có nghiệm không bé hơn $$n$$.*

**Lời giải.** Trước tiên, bằng quy nạp, ta sẽ chứng minh $$p_{n+1} + p_{n+2} \ge 6n$$.

Với $$n = 1, 2$$, kiểm tra thấy đúng. Giả sử đúng với $$n = k$$, tức là $$p_{k+1} + p_{k+2} \ge 6k$$. Ta chứng minh đúng với $$n = k + 1$$, hay $$p_{k+2} + p_{k+3} \ge 6k + 6$$.

Theo giả thiết quy nạp, ta cần chứng minh $$p_{k+2} + p_{k+3} \ge p_{k+1} + p_{k+2} + 6$$, hay $$p_{k+3} - p_{k+1} \ge 6$$. Thật vậy, giả sử $$p_{k+3} - p_{k+1} < 6$$. Vì $$p_{k+3}, p_{k+1}$$ là số lẻ nên $$p_{k+3} = p_{k+1} + 4$$, hay $$p_{k+1}, p_{k+2}, p_{k+3}$$ là ba số lẻ liên tiếp. Do đó, một trong ba số phải có một số chia hết cho $$3$$, vô lý vì $$p_{k+1} > 3$$.

Ta đặt

$$f(x) = 2018x^4 - 15nx^3 - 4n(p_{n+1} + p_{n+2})x^2 - 18n^2(p_{n+2} + p_{n+3} - 3n)x - 1925n^4 + 108n^3.$$

Vì $$f(x)$$ là đa thức bậc bốn có hệ số cao nhất dương nên $$\lim_{x \to +\infty} f(x) = +\infty$$. Do đó, tồn tại $$\alpha > n$$ để $$f(\alpha) > 0$$. Mặt khác, ta có

$$f(n) = 78n^3 - 4n^3(p_{n+1} + p_{n+2}) - 18n^3(p_{n+2} + p_{n+3} - 3n) + 108n^3 \le 0,$$

do $$p_{n+1} + p_{n+2} \ge 6n$$ và $$p_{n+2} + p_{n+3} \ge 6n + 6$$. Như vậy $$f(n)f(\alpha) \le 0$$, do đó tồn tại $$x_0 \ge n$$ để $$f(x_0) = 0$$, hay phương trình đã cho có nghiệm không bé hơn $$n$$. $$\square$$

### 3. Sử dụng tính không bị chặn trong một số dạng toán về xác định đa thức

Ở Mệnh đề 3, chúng ta đã xét lớp các hàm đa thức là tuần hoàn; trong Bài toán 7 sau chúng ta xét xem hợp của một hàm tuần hoàn với một hàm đa thức là hàm tuần hoàn thì các hàm đa thức đó là những hàm như thế nào.

**Bài toán 7.** *Tìm tất cả các đa thức $$f(x)$$ hệ số thực sao cho hàm số $$y = \sin f(x)$$ là một hàm số tuần hoàn.*

**Lời giải.** Trước tiên, ta chứng minh nếu hàm $$f$$ tuần hoàn, xác định trên $$\mathbb{R}$$ và có đạo hàm trên $$\mathbb{R}$$ thì hàm $$f'$$ cũng tuần hoàn. Thật vậy, giả sử $$T > 0$$ là một chu kỳ của hàm $$f$$, khi đó

$$f(x + T) = f(x), \forall x \in \mathbb{R} \implies f'(x + T) = f'(x), \forall x \in \mathbb{R},$$

hay $$f'$$ cũng là hàm tuần hoàn.

- Nếu $$f(x) \equiv c$$ hoặc $$f(x) = ax + b$$, với $$a, b, c \in \mathbb{R}, a \neq 0$$ thì dễ thấy $$y = \sin f(x)$$ tuần hoàn.
- Nếu $$\deg f \ge 2$$, khi đó $$y' = f'(x)\cos f(x)$$ tuần hoàn nên nó bị chặn.

Mặt khác, do $$f(x)$$ liên tục và không bị chặn nên tồn tại dãy $$x_n$$ sao cho $$\lvert f(x_n) \rvert = \lvert n\pi \rvert, \forall n \ge 1$$. Khi đó $$\lim_{n \to +\infty} \lvert x_n \rvert = +\infty$$ và $$\lim_{n \to +\infty} \lvert f'(x_n)\cos f(x_n) \rvert = +\infty$$. Điều này trái với tính bị chặn của $$y'$$. Do đó nếu $$\deg f \ge 2$$ thì $$y = \sin f(x)$$ không tuần hoàn.

Vậy $$f(x) \equiv c$$ hoặc $$f(x) = ax + b$$, với $$a, b, c \in \mathbb{R}, a \neq 0$$ là tất cả đa thức cần tìm. $$\square$$

**Bài toán 8 (Greece 2014).** *Tìm tất cả các đa thức hệ số thực $$P(x)$$ thỏa mãn*

$$(x^2 - 6x + 8)P(x) = (x^2 + 2x)P(x - 2), \quad \forall x \in \mathbb{R}. \tag{*}$$

**Lời giải.** Ta có $$(*)$$ tương đương với

$$(x - 2)(x - 4)P(x) = x(x + 2)P(x - 2), \quad \forall x \in \mathbb{R}. \tag{1}$$

Lần lượt thay $$x = 0, -2, 4$$ vào $$(1)$$, ta thu được $$P(0) = P(-2) = P(2) = 0$$, do đó đặt $$P(x) = x(x - 2)(x + 2)Q(x)$$. Thay vào $$(1)$$, ta được

$$(x - 2)Q(x) = x Q(x - 2), \quad \forall x \in \mathbb{R} \setminus \{0; \pm 2; 4\}.$$

Mà $$Q(x)$$ là đa thức nên

$$(x - 2)Q(x) = x Q(x - 2), \quad \forall x \in \mathbb{R}. \tag{2}$$

Thay $$x = 0$$ vào $$(2)$$, ta có $$Q(0) = 0$$, do đó $$Q(x) = x R(x)$$. Tương tự như trên, thay vào $$(2)$$, ta được

$$R(x) = R(x - 2), \quad \forall x \in \mathbb{R},$$

hay $$R(x)$$ tuần hoàn. Do đó theo Mệnh đề 3 thì $$R(x) \equiv c$$.

Như vậy $$P(x) = c(x^4 - 4x^2), \forall x \in \mathbb{R}$$. Thử lại thỏa mãn. $$\square$$

**Bài toán 9 (Việt Nam 2003).** *Tìm tất cả các đa thức hệ số thực $$P(x)$$ thỏa*

$$(x^3 + 3x^2 + 3x + 2)P(x - 1) = (x^3 - 3x^2 + 3x - 2)P(x), \quad \forall x \in \mathbb{R}. \tag{*}$$

**Lời giải.** Ta có $$(*)$$ tương đương với

$$(x + 2)(x^2 + x + 1)P(x - 1) = (x - 2)(x^2 - x + 1)P(x), \quad \forall x \in \mathbb{R}. \tag{1}$$

Lần lượt thay $$x = -2; 2; -1; 1$$ vào $$(1)$$, ta thu được $$P(-2) = P(-1) = P(0) = P(1) = 0$$, do đó đặt $$P(x) = (x - 1)x(x + 1)(x + 2)Q(x)$$. Thay vào $$(1)$$, ta được

$$(x^2 + x + 1)Q(x - 1) = (x^2 - x + 1)Q(x), \quad \forall x \in \mathbb{R} \setminus \{0; \pm 1; \pm 2\}.$$

Mà $$Q(x)$$ là đa thức nên

$$(x^2 + x + 1)Q(x - 1) = (x^2 - x + 1)Q(x), \quad \forall x \in \mathbb{R}. \tag{2}$$

Do $$(x^2 + x + 1, x^2 - x + 1) = 1$$ nên

$$Q(x) = (x^2 + x + 1)R(x), \quad \forall x \in \mathbb{R} \implies Q(x - 1) = (x^2 - x + 1)R(x - 1).$$

Từ đó, $$(2)$$ trở thành

$$R(x - 1) = R(x), \quad \forall x \in \mathbb{R},$$

hay $$R(x)$$ tuần hoàn. Do đó theo Mệnh đề 3 thì $$R(x) \equiv c$$.

Như vậy $$P(x) = c(x - 1)x(x + 1)(x + 2)(x^2 + x + 1), \forall x \in \mathbb{R}$$. Thử lại thỏa mãn. $$\square$$

### 4. Sử dụng tính không bị chặn của đa thức trong một số dạng toán khác

**Bài toán 10.** *Cho số nguyên dương $$n \ge 2$$ và đa thức hệ số thực $$P(x)$$ bậc $$n$$ và có $$n$$ nghiệm thực đôi một phân biệt.*

*(a) Chứng minh rằng đa thức $$Q(x) = P(x) + P'(x)$$ cũng có $$n$$ nghiệm thực đôi một phân biệt.*

*(b) Gọi $$a_1 < a_2 < \dots < a_n$$ là các nghiệm của $$P(x)$$ và $$b_1 < b_2 < \dots < b_n$$ là các nghiệm của $$Q(x)$$. Chứng minh rằng $$\min_{1 \le i \le n-1} \{a_{i+1} - a_i\} \le \min_{1 \le i \le n-1} \{b_{i+1} - b_i\}$$.*

**Lời giải.** (a) Không mất tính tổng quát, giả sử hệ số cao nhất của $$P(x)$$ bằng $$1$$. Vì $$a_1, a_2, \dots, a_n$$ là các nghiệm của $$P(x)$$ nên

$$P(x) = (x - a_1)(x - a_2)\dots(x - a_n).$$

Do đó

$$Q(a_i) = P'(a_i) = (a_i - a_1)\dots(a_i - a_{i-1})(a_i - a_{i+1})\dots(a_i - a_n).$$

Mà $$a_1 < a_2 < \dots < a_n$$ nên từ đây suy ra dãy $$Q(a_1), Q(a_2), \dots, Q(a_n)$$ là dãy đan dấu. Vì vậy giữa $$a_i, a_{i+1}$$, $$i = \overline{1, n-1}$$ có ít nhất một nghiệm của $$Q(x)$$.

Hơn nữa, ta có:

- Nếu $$n$$ chẵn thì $$Q(a_1) < 0$$, $$\lim_{x \to -\infty} Q(x) = +\infty$$, do đó $$Q(x)$$ có ít nhất $$1$$ nghiệm thuộc khoảng $$(-\infty; a_1)$$.
- Nếu $$n$$ lẻ thì $$Q(a_1) > 0$$, $$\lim_{x \to -\infty} Q(x) = -\infty$$, do đó $$Q(x)$$ có ít nhất $$1$$ nghiệm thuộc khoảng $$(-\infty; a_1)$$.

Như vậy, $$Q(x)$$ có $$n$$ nghiệm thực phân biệt.

(b) Phản chứng. Giả sử tồn tại $$j$$ sao cho $$b_{j+1} - b_j < \min_{1 \le i \le n-1} \{a_{i+1} - a_i\}$$.

Xét hàm số

$$f(x) = \frac{P'(x)}{P(x)} = \sum_{i=1}^n \frac{1}{x - a_i}, \quad x \in \mathbb{R} \setminus \{a_1, a_2, \dots, a_n\}.$$

Ta có

$$f'(x) = -\sum_{i=1}^n \frac{1}{(x - a_i)^2} < 0,$$

nên $$f$$ nghịch biến trên mỗi khoảng xác định. Mà $$b_j, b_{j+1}$$ là nghiệm của $$Q(x)$$ nên

$$\frac{P'(b_j)}{P(b_j)} = \frac{P'(b_{j+1})}{P(b_{j+1})} = -1,$$

do đó tồn tại $$k \in \{1; 2; \dots; n\}$$ sao cho $$b_j < a_k < b_{j+1}$$.

Ta có

$$a_{i+1} - a_i > b_{j+1} - b_j \implies b_j - a_i > b_{j+1} - a_{i+1}, \quad \forall i = 1, 2, \dots, n - 1.$$

Nhận thấy với mọi $$1 \le i \le k - 1$$, cả hai vế bất đẳng thức trên cùng dương; với mọi $$k \le i \le n - 1$$, cả hai vế của bất đẳng thức trên cùng âm, do đó

$$\frac{1}{b_j - a_i} < \frac{1}{b_{j+1} - a_{i+1}}, \quad \forall i = 1, 2, \dots, n - 1.$$

Chú ý rằng $$\frac{1}{b_j - a_n} < 0 < \frac{1}{b_{j+1} - a_1}$$, ta có

$$\frac{P'(b_j)}{P(b_j)} = \sum_{i=1}^{n-1} \frac{1}{b_j - a_i} + \frac{1}{b_j - a_n} < \sum_{i=1}^{n-1} \frac{1}{b_{j+1} - a_{i+1}} + \frac{1}{b_{j+1} - a_1} = \frac{P'(b_{j+1})}{P(b_{j+1})},$$

mâu thuẫn. Vì vậy điều phản chứng sai, ta thu được điều phải chứng minh. $$\square$$

**Bài toán 11.** *Cho đa thức hệ số thực $$P(x)$$ bậc $$n$$ và số thực $$a \ge 3$$. Chứng minh rằng*

$$\max_{0 \le i \le n+1} \lvert a^i - P(i) \rvert \ge \left(\frac{a - 1}{2}\right)^n.$$

**Lời giải.** Ta chứng minh bằng phương pháp quy nạp.

Với $$n = 0$$ thì $$P(x) \equiv c$$, khi đó do $$a \ge 3$$ nên

$$\max_{0 \le i \le 1} \lvert a^i - P(i) \rvert = \max\{\lvert 1 - c \rvert, \lvert a - c \rvert\} \ge \frac{\lvert 1 - c \rvert + \lvert a - c \rvert}{2} \ge \frac{\lvert a - 1 \rvert}{2} \ge 1.$$

Khẳng định bài toán đúng với $$n = 0$$.

Giả sử khẳng định bài toán đúng cho các đa thức hệ số thực bậc $$n - 1$$. Xét đa thức hệ số thực $$P(x)$$ bậc $$n$$, khi đó

$$\frac{P(x + 1) - P(x)}{a - 1}$$

là đa thức hệ số thực bậc $$n - 1$$. Do đó theo giả thiết quy nạp thì

$$\exists\, 0 \le k \le n : \left\lvert a^k - \frac{P(k + 1) - P(k)}{a - 1} \right\rvert \ge \left(\frac{a - 1}{2}\right)^{n-1},$$

tương đương với

$$\lvert (a^{k+1} - P(k + 1)) - (a^k - P(k)) \rvert \ge \frac{(a - 1)^n}{2^{n-1}}.$$

Suy ra

$$\begin{aligned}
\max\{\lvert a^{k+1} - P(k + 1) \rvert, \lvert a^k - P(k) \rvert\} &\ge \frac{\lvert a^{k+1} - P(k + 1) \rvert + \lvert a^k - P(k) \rvert}{2} \\
&\ge \frac{\lvert (a^{k+1} - P(k + 1)) - (a^k - P(k)) \rvert}{2} = \left(\frac{a - 1}{2}\right)^n.
\end{aligned}$$

Do đó hiển nhiên

$$\max_{0 \le i \le n+1} \lvert a^i - P(i) \rvert \ge \left(\frac{a - 1}{2}\right)^n.$$

Phép quy nạp hoàn tất, bài toán được giải quyết. $$\square$$

**Bài toán 12.** *Cho tam thức bậc $$2$$ hệ số thực $$f(x) = ax^2 + bx + c$$ sao cho $$f(x)$$ không âm với mọi số thực $$x$$ không âm. Chứng minh rằng tồn tại đa thức $$P(x)$$ sao cho đa thức $$f(x)P(x)$$ có tất cả các hệ số đều không âm.*

**Lời giải.** Do $$f(x) \ge 0, \forall x \ge 0$$ nên $$c = f(0) \ge 0$$ và $$a > 0$$, suy ra $$\Delta_f = b^2 - 4ac \le 0$$.

Nếu $$b \ge 0$$ thì chọn $$P(x) = 1$$, ta thu được điều phải chứng minh.

Nếu $$b < 0$$ thì ta sẽ tìm số nguyên $$n \ge 2$$ để $$P(x) = (x + 1)^n$$ thỏa yêu cầu bài toán. Ta có

$$\begin{aligned}
f(x)P(x) &= (ax^2 + bx + c) \sum_{k=0}^n C_n^k x^k \\
&= ax^{n+2} + (b + na)x^{n+1} + \sum_{k=2}^n (a C_n^{k-2} + b C_n^{k-1} + c C_n^k) x^k + (b + nc)x + c.
\end{aligned}$$

Ta cần chọn $$n$$ sao cho $$b + na > 0$$, $$b + nc > 0$$ và $$a C_n^{k-2} + b C_n^{k-1} + c C_n^k > 0, \forall k \ge 2$$. $$\tag{*}$$

Ta xét

$$\begin{aligned}
h(k) &= a C_n^{k-2} + b C_n^{k-1} + c C_n^k \\
&= \frac{C_n^k \cdot k(k - 1)}{(n - k + 1)(n - k + 2)} \text{... (rút gọn hệ số theo } k\text{):}
\end{aligned}$$

Cụ thể, đưa về cùng mẫu để xét dấu tam thức theo $$k$$:

$$a C_n^{k-2} + b C_n^{k-1} + c C_n^k > 0 \iff (a - b + c)k^2 - [a - (n + 2)b + (2n + 3)c]k + (n + 1)(n + 2)c > 0.$$

(Trong bài viết gốc ký hiệu $$h(k) = (a - b + c)k^2 - [a - (n + 2)b + (2n + 3)c]k + (n + 1)(n + 2)c$$.)

Vì $$a, c > 0, b < 0$$ nên $$h(k)$$ là một tam thức bậc $$2$$ có hệ số cao nhất $$a - b + c > 0$$. Do đó để $$h(k) > 0$$ với mọi $$k$$, ta cần chọn $$n$$ sao cho $$\Delta_h < 0$$.

Chú ý rằng $$\Delta_h$$ là một tam thức bậc $$2$$ theo $$n$$, có hệ số cao nhất là

$$(b - 2c)^2 - 4c(a - b + c) = b^2 - 4ac \le 0.$$

Do đó $$\lim_{n \to +\infty} \Delta_h = -\infty$$. Như vậy, với $$n$$ đủ lớn thì $$n > \max\left\{\frac{-b}{a}; \frac{-b}{c}\right\}$$ và $$\Delta_h < 0$$, thỏa các điều kiện của $$(*)$$. Khi đó $$P(x)$$ thỏa yêu cầu bài toán. $$\square$$

**Bài toán 13.** *Cho số nguyên dương $$n \ge 3$$ và đa thức*

$$P(x) = a_n x^n + a_{n-1} x^{n-1} + \dots + a_1 x + a_0$$

*thỏa mãn $$P(x)$$ dương với mọi số thực $$x$$ dương. Chứng minh rằng khi đó tồn tại số tự nhiên $$s$$ để đa thức $$Q(x) = P(x)(x + 1)^s$$ có các hệ số đều không âm.*

**Lời giải.** Ta xét hai trường hợp:

- **Trường hợp 1:** Khi $$n = 2m$$ thì

$$P(x) = \prod_{k=1}^m (a_k x^2 + b_k x + c_k),$$

trong đó $$a_k x^2 + b_k x + c_k > 0, \forall x > 0$$. Theo Bài toán 12, với mỗi tam thức $$a_k x^2 + b_k x + c_k$$ đều tồn tại số tự nhiên $$s_k$$ sao cho đa thức

$$Q_k(x) = (a_k x^2 + b_k x + c_k)(x + 1)^{s_k}$$

có các hệ số đều không âm. Từ đó

$$Q(x) = \prod_{k=1}^m Q_k(x) = \prod_{k=1}^m (a_k x^2 + b_k x + c_k)(x + 1)^{s_k} = P(x)(x + 1)^{s_1 + \dots + s_m},$$

cũng có các hệ số đều không âm.

- **Trường hợp 2:** Khi $$n = 2m + 1$$ thì $$P(x)$$ có ít nhất một nghiệm không dương là $$-a$$. Do đó $$P(x) = (x + a)R(x)$$, với $$R(x) > 0, \forall x > 0$$.

Do $$\deg R = 2m$$ nên theo Trường hợp 1 tồn tại số tự nhiên $$s$$ sao cho $$R(x)(x + 1)^s$$ có các hệ số đều không âm. Do đó

$$Q(x) = P(x)(x + 1)^s = (x + a)R(x)(x + 1)^s,$$

cũng có các hệ số đều không âm.

Như vậy, trong mọi trường hợp ta đều tìm được $$s$$ thỏa yêu cầu bài toán. $$\square$$

**Bài toán 14.** *Cho đa thức hệ số nguyên $$f(x) = x^4 + ax^3 + bx^2 + cx + d$$. Biết rằng hệ số nguyên $$a$$ không chia hết cho $$4$$. Xác định $$\lim_{n \to \infty} \left\{ \sqrt[4]{\lvert f(n) \rvert} \right\}$$.*

**Lời giải.** Đặt $$a = 4k + r$$, với $$r \in \{1; 2; 3\}$$. Ta có

$$\begin{aligned}
f(n) &= n^4 + an^3 + bn^2 + cn + d = (n + k)^4 + (a - 4k)n^3 + (b - 6k^2)n^2 + (c - 4k^3)n + (d - k^4) \\
&= (n + k)^4 + rn^3 + (b - 6k^2)n^2 + (c - 4k^3)n + (d - k^4).
\end{aligned}$$

Với $$n$$ đủ lớn thì

$$rn^3 + (b - 6k^2)n^2 + (c - 4k^3)n + d - k^4 > 0,$$

nên $$f(n) > (n + k)^4$$, do đó $$\lvert f(n) \rvert = f(n)$$.

Tương tự như trên, ta có

$$\begin{aligned}
f(n) &= n^4 + an^3 + bn^2 + cn + d = (n + k + 1)^4 + [a - 4(k + 1)]n^3 + \dots \\
&= (n + k + 1)^4 + (r - 4)n^3 + \dots
\end{aligned}$$

Với $$n$$ đủ lớn thì

$$(r - 4)n^3 + \dots < 0,$$

nên $$f(n) < (n + k + 1)^4$$.

Do đó với $$n$$ đủ lớn thì

$$(n + k)^4 < f(n) < (n + k + 1)^4,$$

suy ra $$\left\lfloor \sqrt[4]{f(n)} \right\rfloor = n + k$$ và $$\left\{ \sqrt[4]{\lvert f(n) \rvert} \right\} = \left\{ \sqrt[4]{f(n)} \right\} = \sqrt[4]{f(n)} - (n + k)$$. Từ đó

$$\begin{aligned}
\lim_{n \to \infty} \left\{ \sqrt[4]{f(n)} \right\} &= \lim_{n \to \infty} \left[\sqrt[4]{f(n)} - (n + k)\right] \\
&= \lim_{n \to \infty} \frac{f(n) - (n + k)^4}{\left[\sqrt[4]{f(n)} + (n + k)\right]\left[\sqrt{f(n)} + (n + k)^2\right]} \quad \left(= \lim_{n \to \infty} \frac{(a - 4k)n^3 + \dots}{n^3(1 + 1)(1 + 1)}\right) \\
&= \frac{r}{4} = \left\{\frac{a}{4}\right\}.
\end{aligned}$$

$$\square$$

### Tài liệu

1. Hà Huy Khoái, *Số học*, NXB Giáo dục.
2. Nguyễn Văn Mậu, *Đa thức đại số và phân thức hữu tỉ*, NXB Giáo dục.
3. Trần Nam Dũng (chủ biên), *Các phương pháp giải toán qua các kỳ thi Olympic - 2014*.
4. Tạp chí *Toán học và tuổi trẻ*.
5. Tạp chí *Pi*.
6. Tài liệu trên Internet.
