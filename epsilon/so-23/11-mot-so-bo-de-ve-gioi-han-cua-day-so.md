---
layout: epsilon_article
issue_slug: "so-23"
slug: "11-mot-so-bo-de-ve-gioi-han-cua-day-so"
section: "Toán học & Olympic"
title: "Một số bổ đề về giới hạn của dãy số"
author: "Nguyễn Song Thiên Long"
pages: "90–113"
year: 2023
lang: vi
permalink: /epsilon/so-23/mot-so-bo-de-ve-gioi-han-cua-day-so/
---

*Nguyễn Song Thiên Long (Trường THPT Chuyên Bến Tre)*

**Giới thiệu.** Các vấn đề về dãy số đã quá quen thuộc trong các đề thi Olympic Toán, xuất hiện trong hầu hết đề thi chọn học sinh giỏi quốc gia (VMO) các năm. Các bài toán này thường có nhiều hướng tiếp cận và xử lý, tùy thuộc vào góc nhìn cá nhân mà học sinh có thể biến đổi để áp dụng định lý, bổ đề,... Trong bài viết này, tôi xin giới thiệu một số bổ đề mạnh mẽ cho giới hạn dãy số, được sử dụng linh hoạt và hiệu quả trong nhiều tình huống.

## 1. Kiến thức cần nắm

Ta xét bài toán tổng quát sau:

**Bài toán 1.** Cho $$k$$ là một số nguyên dương và $$\alpha_1, \alpha_2, \dots, \alpha_k$$ là các số thực dương có tổng bằng $$1$$. Xét dãy số $$(u_n)$$ bị chặn dưới thỏa mãn tính chất:

$$u_{n+k} \le \alpha_1 u_n + \alpha_2 u_{n+1} + \dots + \alpha_k u_{n+k-1},\quad \forall n \ge 1. \qquad (1)$$

Khi đó, dãy $$(u_n)$$ hội tụ.

**Lời giải.** Đặt $$A_n = \max\{u_n, u_{n+1}, \dots, u_{n+k-1}\}$$. Khi đó, dễ thấy $$(A_n)$$ cũng bị chặn dưới và

$$A_n \ge \alpha_1 u_n + \alpha_2 u_{n+1} + \dots + \alpha_k u_{n+k-1} \ge u_{n+k},\quad \forall n = 1, 2, \dots \qquad (2)$$

Do vậy, ta có

$$A_n = \max\{u_n, u_{n+1}, \dots, u_{n+k-1}, u_{n+k}\} \ge \max\{u_{n+1}, u_{n+2}, \dots, u_{n+k-1}, u_{n+k}\} = A_{n+1}.$$

Suy ra $$(A_n)$$ là dãy giảm và bị chặn dưới, nên hội tụ về một hằng số $$A$$ nào đó. Theo tính chất giới hạn của dãy số, với mỗi $$\varepsilon > 0$$, tồn tại một số tự nhiên $$n_0$$ đủ lớn để

$$A - \varepsilon < A_n < A + \varepsilon,\quad \forall n \ge n_0. \qquad (3)$$

Ta sẽ chứng minh dãy $$(u_n)$$ cũng hội tụ về $$A$$. Từ $$(3)$$, ta suy ra

$$u_n \le A_n < A + \varepsilon,\quad \forall n \ge n_0.$$

Đặt $$K = \max\left\{\frac{2 - \alpha_1}{\alpha_1}, \dots, \frac{2 - \alpha_k}{\alpha_k}\right\}$$. Ta chứng minh

$$u_n > A - K\varepsilon,\quad \forall n \ge n_0 + k - 1. \qquad (4)$$

Nếu $$u_n \ge A - \varepsilon$$ thì bất đẳng thức $$(4)$$ hiển nhiên đúng do $$K > 1$$.

Giả sử tồn tại $$n \ge n_0 + k - 1$$ mà $$u_n < A - \varepsilon$$. Như vậy, trong các số $$u_{n+1}, \dots, u_{n+k-1}$$ phải có ít nhất một số lớn hơn $$A - \varepsilon$$ (do $$(3)$$). Gọi số đó là $$u_{n+m}$$. Khi đó, với chú ý rằng $$n + m - k \ge n_0$$, ta có

$$u_{n+m-k}, \dots, u_{n+m-1} < A + \varepsilon.$$

Sử dụng các đánh giá này, ta thu được

$$u_{n+m} \le \sum_{\substack{i=1 \\ i \ne k+1-m}}^k \alpha_i u_{n+m-k+i-1} + \alpha_{k+1-m} u_n < (1 - \alpha_{k+1-m})(A + \varepsilon) + \alpha_{k+1-m} u_n.$$

Từ đó suy ra

$$u_n > \frac{u_{n+m} - (1 - \alpha_{k+1-m})(A + \varepsilon)}{\alpha_{k+1-m}} > \frac{A - \varepsilon - (1 - \alpha_{k+1-m})(A + \varepsilon)}{\alpha_{k+1-m}} = A - \frac{2 - \alpha_{k+1-m}}{\alpha_{k+1-m}}\varepsilon \ge A - K\varepsilon.$$

Như vậy, bất đẳng thức $$(4)$$ luôn đúng với mọi $$n \ge n_1 = n_0 + k - 1$$. Từ đây, ta suy ra

$$A - K\varepsilon < u_n < A + \varepsilon < A + K\varepsilon,\quad \forall n \ge n_1.$$

Đặt $$\varepsilon' = K\varepsilon$$. Khi đó, bất đẳng thức trên được viết lại thành $$A - \varepsilon' < u_n < A + \varepsilon'$$ hay

$$\lvert u_n - A\rvert < \varepsilon',\quad \forall n \ge n_1.$$

Sử dụng định nghĩa giới hạn, ta suy ra dãy $$(u_n)$$ cũng hội tụ về $$A$$.

Nếu dãy $$(u_n)$$ bị chặn dưới bởi $$0$$ thì đánh giá bất đẳng thức $$(2)$$ vẫn đúng khi ta thay đổi giả thiết thành $$\alpha_1 + \alpha_2 + \dots + \alpha_k < 1$$. Lúc này, các lý luận vẫn được đảm bảo nên kết quả bài toán và cách chứng minh trên vẫn giữ được tính đúng đắn. Ngoài ra, dễ thấy khi đó $$\lim_{n \to +\infty} u_n = 0$$.

Bài viết này chủ yếu giới thiệu các ví dụ áp dụng $$(1)$$ trên với trường hợp $$k = 2$$ và $$\alpha_1 + \alpha_2 < 1$$, được phát biểu lại như sau:

**Định lý 1.** Cho dãy số dương $$(a_n)$$ và hai số thực dương $$p, q$$ thỏa mãn $$p + q < 1$$ và

$$a_{n+2} \le p a_{n+1} + q a_n,\quad \forall n \ge 1. \qquad (5)$$

Khi đó $$\lim_{n \to +\infty} a_n = 0$$.

**Lời giải.** Riêng trường hợp này, ta cũng có thể chứng minh đơn giản như sau: Bằng quy nạp, ta chứng minh được

$$0 \le a_n \le (p a_2 + q a_1)\left(\frac{q}{1 - p}\right)^{n-3},\quad \forall n \ge 5.$$

Từ giả thiết suy ra $$0 < \frac{q}{1 - p} < 1$$. Do đó, theo nguyên lý kẹp ta có $$\lim_{n \to +\infty} a_n = 0$$.

Tuy nhiên, trong một số tình huống, ta chỉ có thể đánh giá và biến đổi dãy số ban đầu thành dạng $$a_{n+2} \le p a_{n+1} + q a_n + b_n$$ (trong đó $$b_n$$ thường là $$g(n)$$). Rõ ràng lúc này ta không thể áp dụng $$(5)$$ được! Nhưng nếu ta có $$(b_n)$$ là dãy không âm và $$\lim_{n \to +\infty} b_n = 0$$ thì ta vẫn chứng minh được $$\lim_{n \to +\infty} a_n = 0$$. Ta xét bổ đề sau:

**Định lý 2.** Cho các số thực dương $$p, q$$ thỏa mãn $$p + q < 1$$. Xét hai dãy số không âm $$(a_n), (b_n)$$ thỏa mãn $$\lim_{n \to +\infty} b_n = 0$$ và

$$a_{n+2} \le p a_{n+1} + q a_n + b_n,\quad \forall n \ge 1. \qquad (6)$$

Khi đó, $$\lim_{n \to +\infty} a_n = 0$$.

**Lời giải.** Với $$r \in \mathbb{R}$$ (được chọn sau), ta có

$$a_{n+2} + r a_{n+1} \le (p + r)a_{n+1} + q a_n + b_n = (p + r)\left(a_{n+1} + \frac{q}{p + r}a_n\right) + b_n,\quad \forall n \ge 1.$$

Đặt $$v_n = a_{n+1} + r a_n, \forall n \ge 1$$. Ta chọn $$r$$ sao cho

$$\begin{cases} r > 0 \\ p + r < 1 \\ \dfrac{q}{p + r} = r \end{cases}$$

Cụ thể

$$0 < r = \frac{-p + \sqrt{p^2 + 4q}}{2} < \frac{-p + \sqrt{p^2 + 4(1 - p)}}{2} = 1 - p \Rightarrow p + r < 1.$$

Do đó $$v_{n+1} \le (p + r)v_n + b_n, \forall n \ge 1$$. Mặt khác, do cách đặt $$v_n$$ nên $$0 \le a_n \le v_{n-1}, \forall n \ge 2$$. Vậy để chứng minh $$\lim_{n \to +\infty} a_n = 0$$ thì ta chứng minh $$\lim_{n \to +\infty} v_n = 0$$. Do đó, ta chỉ cần chứng minh bổ đề (quen thuộc) sau:

**Định lý 3.** Cho số thực $$q \in (0, 1)$$. Xét hai dãy số không âm $$(a_n), (b_n)$$ thỏa mãn $$\lim_{n \to +\infty} b_n = 0$$ và

$$a_{n+1} \le q a_n + b_n,\quad \forall n \ge 1. \qquad (7)$$

Khi đó $$\lim_{n \to +\infty} a_n = 0$$.

**Lời giải.** Vì $$(b_n)$$ là dãy số không âm và hội tụ nên dãy này bị chặn. Do đó, tồn tại một số thực dương $$M$$ sao cho $$0 \le b_n \le M, \forall n \ge 1$$.

Bằng phương pháp quy nạp, ta chứng minh được

$$a_n \le q^m a_{n-m} + \sum_{k=0}^{m-1} q^k b_{n-k} \quad \text{với mọi } m, n \in \mathbb{N}^*: m \le n. \qquad (8)$$

Từ $$(8)$$, với $$m = n$$, ta có

$$a_n \le q^n a_0 + M\sum_{k=0}^{n-1} q^k = q^n a_0 + \frac{M(1 - q^n)}{1 - q} < A,\quad \text{trong đó } A = a_0 + \frac{M}{1 - q}.$$

Với mỗi $$\varepsilon > 0$$, ta chọn các số dương $$\varepsilon_1 = \frac{\varepsilon}{2A}$$ và $$\varepsilon_2 = \frac{(1 - q)\varepsilon}{2}$$. Vì các dãy $$(q^n), (b_n)$$ đều hội tụ về $$0$$ nên luôn tồn tại các số tự nhiên $$N_1, N_2$$ sao cho

$$\begin{cases} q^i \le \varepsilon_1, & \forall i \ge N_1 \\ b_j \le \varepsilon_2, & \forall j \ge N_2 \end{cases}$$

Áp dụng $$(8)$$ với $$m = N_1$$ và chọn $$N_\varepsilon = N_1 + N_2$$, ta được

$$0 \le a_n \le A\varepsilon_1 + \sum_{k=0}^{m-1} q^k \varepsilon_2 < A\varepsilon_1 + \frac{\varepsilon_2}{1 - q} = \varepsilon,\quad \forall n \ge N_\varepsilon.$$

Sử dụng định nghĩa giới hạn, ta suy ra $$\lim_{n \to +\infty} a_n = 0$$. Vậy phép chứng minh được hoàn tất.

Ta thấy nếu các hệ thức $$(1), (5), (6), (7)$$ chỉ đúng với mọi $$n \ge N$$ ($$N$$ là một số tự nhiên nào đó), hay đẳng thức không xảy ra, thì các bổ đề trên vẫn đúng.

1. Các bổ đề trên đều có nét "tương đồng", nên tùy thuộc vào cách xác định và tính chất của từng dãy số mà ta đưa ra sự lựa chọn thích hợp. Trong hầu hết các bài toán, ta phải thông qua một số phép biến đổi trung gian (đôi khi là tương đối phức tạp) như đánh giá bất đẳng thức, sử dụng dãy số phụ,... để đưa dãy số đề bài về "dạng" của bổ đề.
2. Do nhận xét trên nên các đánh giá này không cần quá "chặt".
3. Đối với bài toán tổng quát, cần chú ý rằng dãy số $$(u_n)$$ chỉ hội tụ về $$0$$ khi $$(u_n)$$ là dãy không âm và $$\sum \alpha_i \in (0, 1)$$; còn nếu $$\sum \alpha_i = 1$$ thì ta chỉ suy ra được dãy $$(u_n)$$ hội tụ.
4. Khi muốn chứng minh dãy $$(x_n)$$ hội tụ về $$L$$ ($$L > 0$$), ta không thể áp dụng trực tiếp bổ đề, thay vào đó ta sẽ tìm cách áp dụng bổ đề cho dãy $$(\lvert x_n - L\rvert)$$, để khi $$\lim_{n \to +\infty} \lvert x_n - L\rvert = 0$$ thì $$\lim_{n \to +\infty} x_n = L$$.

## 2. Một số ví dụ áp dụng

**Bài toán 2.** Cho dãy số $$(u_n)$$:

$$\begin{cases} u_1 = 3, \\ u_{n+1}^3 - 3u_{n+1} = \sqrt{2 + u_n}, & \forall n \in \mathbb{N}^* \end{cases}$$

Tính $$\lim_{n \to +\infty} u_n$$.

**Lời giải.** Bằng quy nạp, ta chứng minh được $$u_n \ge 2, \forall n \in \mathbb{N}^*$$. Ta có

$$u_{n+1}^3 - 3u_{n+1} - 2 = (u_{n+1} - 2)(u_{n+1} + 1)^2 = \sqrt{u_n + 2} - 2,$$

do đó

$$9(u_{n+1} - 2) \le \frac{u_n - 2}{\sqrt{u_n + 2} + 2} \le \frac{u_n - 2}{4},\quad \forall n \ge 1.$$

Suy ra

$$\lvert u_n - 2\rvert \le \frac{1}{36}\lvert u_{n-1} - 2\rvert \le \frac{1}{36^2}\lvert u_{n-2} - 2\rvert \le \dots \le \left(\frac{1}{36}\right)^{n-1}\lvert u_1 - 2\rvert,\quad \forall n \ge 1.$$

Theo nguyên lý kẹp suy ra $$\lim_{n \to +\infty} u_n = 2$$.

Đây là một ví dụ của bài toán tổng quát với dãy bị chặn dưới bởi $$0$$, $$k = 1$$ và $$0 < \alpha_1 < 1$$, thực chất là một trường hợp của "ánh xạ co".

**Bài toán 3.** Cho dãy số $$(x_n)_{n=1}^{+\infty}$$ xác định như sau: $$x_1, x_2, x_3$$ là các số dương cho trước;

$$x_{n+3} = \sqrt{x_{n+2}} + \sqrt{x_{n+1}} + \sqrt{x_n},\quad \forall n = 1, 2, \dots$$

Chứng minh rằng dãy $$(x_n)_{n=1}^{+\infty}$$ hội tụ và tìm giới hạn của dãy.

**Lời giải.** Dễ thấy $$x_n \ge \varepsilon > 0, \forall n \ge 1$$ (với $$\varepsilon$$ là số thực dương rất nhỏ). Ta có

$$\begin{aligned}
\lvert x_{n+3} - 9\rvert &= \left\lvert \left(\sqrt{x_{n+2}} - 3\right) + \left(\sqrt{x_{n+1}} - 3\right) + \left(\sqrt{x_n} - 3\right)\right\rvert \\
&\le \left\lvert \sqrt{x_{n+2}} - 3\right\rvert + \left\lvert \sqrt{x_{n+1}} - 3\right\rvert + \left\lvert \sqrt{x_n} - 3\right\rvert \\
&= \frac{1}{\sqrt{x_{n+2}} + 3}\lvert x_{n+2} - 9\rvert + \frac{1}{\sqrt{x_{n+1}} + 3}\lvert x_{n+1} - 9\rvert + \frac{1}{\sqrt{x_n} + 3}\lvert x_n - 9\rvert \\
&\le \frac{1}{3 + \varepsilon}\lvert x_{n+2} - 9\rvert + \frac{1}{3 + \varepsilon}\lvert x_{n+1} - 9\rvert + \frac{1}{3 + \varepsilon}\lvert x_n - 9\rvert,\quad \forall n \ge 1. \qquad (1)
\end{aligned}$$

Theo bài toán tổng quát với dãy bị chặn dưới bởi $$0$$, $$k = 3$$ và $$\alpha_1 + \alpha_2 + \alpha_3 \in (0, 1)$$, ta suy ra được dãy $$(\lvert x_n - 9\rvert)$$ hội tụ về $$0$$ nên $$\lim_{n \to +\infty} x_n = 9$$.

Giả sử ta đánh giá $$x_n \ge 0, \forall n \ge 1$$ thì dẫn đến trong đánh giá $$(1)$$ ta có $$\alpha_1 = \alpha_2 = \alpha_3 = \frac{1}{3}$$, tức là $$\alpha_1 + \alpha_2 + \alpha_3 = 1$$, lúc này nếu áp dụng bổ đề thì chỉ kết luận được dãy $$(x_n)$$ hội tụ!

Ta có một cách giải khác như sau:

- Xây dựng dãy số $$(a_n)_{n=1}^{+\infty}, (b_n)_{n=1}^{+\infty}$$ như sau:
  $$a_1 = a_2 = a_3 = \min\{x_1, x_2, x_3\},\quad a_{n+3} = \sqrt{a_{n+2}} + \sqrt{a_{n+1}} + \sqrt{a_n},\quad \forall n = 1, 2, \dots$$
  $$b_1 = b_2 = b_3 = \max\{x_1, x_2, x_3\},\quad b_{n+3} = \sqrt{b_{n+2}} + \sqrt{b_{n+1}} + \sqrt{b_n},\quad \forall n = 1, 2, \dots$$
- **Trường hợp 1:** $$\min\{x_1, x_2, x_3\} \ge 9$$. Ta có $$a_1, a_2, a_3 \ge 9$$. Giả sử $$a_{n+2}, a_{n+1}, a_n$$ cùng lớn hơn hoặc bằng $$9$$. Khi đó
  $$a_{n+3} = \sqrt{a_{n+2}} + \sqrt{a_{n+1}} + \sqrt{a_n} \ge \sqrt{9} + \sqrt{9} + \sqrt{9} = 9,$$
  $$a_{n+4} = \sqrt{a_{n+3}} + \sqrt{a_{n+2}} + \sqrt{a_{n+1}} \ge \sqrt{9} + \sqrt{9} + \sqrt{9} = 9,$$
  $$a_{n+5} = \sqrt{a_{n+4}} + \sqrt{a_{n+3}} + \sqrt{a_{n+2}} \ge \sqrt{9} + \sqrt{9} + \sqrt{9} = 9.$$
  Vậy theo nguyên lý quy nạp suy ra $$a_n \ge 9, \forall n = 1, 2, \dots$$
- Ta chứng minh $$a_{n+1} \le a_n$$. Hiển nhiên mệnh đề đúng khi $$n = 1, 2$$. Ta có
  $$a_4 = \sqrt{a_3} + \sqrt{a_2} + \sqrt{a_1} = 3\sqrt{a_3} \le a_3 \quad \left(\text{do } 3\sqrt{a_3} - a_3 = \sqrt{a_3}(3 - \sqrt{a_3}) \le 0\right).$$
  Vậy mệnh đề đúng khi $$n = 1, 2, 3$$. Giả sử mệnh đề đúng khi $$n = k, k+1, k+2$$, tức là $$a_{k+1} \le a_k, a_{k+2} \le a_{k+1}, a_{k+3} \le a_{k+2}$$. Khi đó
  $$a_{k+4} = \sqrt{a_{k+3}} + \sqrt{a_{k+2}} + \sqrt{a_{k+1}} \le \sqrt{a_{k+2}} + \sqrt{a_{k+1}} + \sqrt{a_k} = a_{k+3},$$
  $$a_{k+5} = \sqrt{a_{k+4}} + \sqrt{a_{k+3}} + \sqrt{a_{k+2}} \le \sqrt{a_{k+3}} + \sqrt{a_{k+2}} + \sqrt{a_{k+1}} = a_{k+4},$$
  $$a_{k+6} = \sqrt{a_{k+5}} + \sqrt{a_{k+4}} + \sqrt{a_{k+3}} \le \sqrt{a_{k+4}} + \sqrt{a_{k+3}} + \sqrt{a_{k+2}} = a_{k+5}.$$
  Vậy mệnh đề đúng với mọi $$n = 1, 2, \dots$$ hay $$a_{n+1} \le a_n, \forall n = 1, 2, \dots$$
- Ta đã chứng minh được dãy $$(a_n)$$ giảm và bị chặn dưới bởi $$9$$. Do đó dãy $$(a_n)$$ hội tụ. Đặt $$\lim_{n \to +\infty} a_n = a$$ ($$a \ge 9$$), khi đó ta được $$a = 3\sqrt{a} \Leftrightarrow a = 9$$. Vậy $$\lim_{n \to +\infty} a_n = 9$$.
- **Trường hợp 2:** $$\min\{x_1, x_2, x_3\} < 9$$. Tương tự ta chứng minh được dãy $$(a_n)$$ tăng và bị chặn trên bởi $$9$$ và $$\lim_{n \to +\infty} a_n = 9$$.
- Vậy trong tất cả trường hợp, dãy $$(a_n)$$ đều hội tụ và $$\lim_{n \to +\infty} a_n = 9$$.
- Tiếp theo ta chứng minh $$x_n \ge a_n$$. Ta có $$a_1 \le x_1, a_2 \le x_2, a_3 \le x_3$$. Giả sử mệnh đề đúng khi $$n = k, k+1, k+2$$ ($$k \ge 1$$), tức là $$x_k \ge a_k, x_{k+1} \ge a_{k+1}, x_{k+2} \ge a_{k+2}$$. Khi đó
  $$a_{k+3} = \sqrt{a_{k+2}} + \sqrt{a_{k+1}} + \sqrt{a_k} \le \sqrt{x_{k+2}} + \sqrt{x_{k+1}} + \sqrt{x_k} = x_{k+3}.$$
  Vậy mệnh đề đúng với mọi $$n = 1, 2, \dots$$ hay $$x_n \ge a_n, \forall n = 1, 2, \dots$$
- Tương tự ta chứng minh được $$x_n \le b_n, \forall n = 1, 2, \dots$$ và $$\lim_{n \to +\infty} b_n = 9$$.
- Vậy $$a_n \le x_n \le b_n, \forall n = 1, 2, \dots$$, $$\lim_{n \to +\infty} a_n = \lim_{n \to +\infty} b_n = 9$$. Theo nguyên lý kẹp suy ra $$\lim_{n \to +\infty} x_n = 9$$.

**Bài toán 4.** Cho dãy số dương $$(u_n)$$ thỏa mãn

$$u_{n+3} = \sqrt{u_n + u_{n+2}},\quad \forall n = 1, 2, \dots$$

Chứng minh rằng dãy $$(u_n)$$ có giới hạn hữu hạn và tìm giới hạn đó.

**Lời giải.** Trước hết, ta chứng minh rằng tồn tại số tự nhiên $$n_0$$ để $$u_{n_0} \ge 1$$. Thật vậy, giả sử $$u_n < 1$$ với mọi $$n \in \mathbb{N}^*$$. Khi đó, từ công thức của dãy, ta có

$$\sqrt{u_n + u_{n+2}} = u_{n+3} < 1,\quad \forall n \in \mathbb{N}^*.$$

Từ đó suy ra

$$u_{n+3} = \sqrt{u_n + u_{n+2}} > u_n + u_{n+2} > u_{n+2},\quad \forall n \in \mathbb{N}^*.$$

Điều này chứng tỏ dãy $$(u_n)$$ tăng và bị chặn trên bởi $$1$$ nên tồn tại $$\lim_{n \to +\infty} u_n = L$$ với $$0 < L \le 1$$. Tuy nhiên, khi chuyển phương trình ở đề bài sang giới hạn, ta lại thu được $$L = 0$$ hoặc $$L = 2$$ đều không thỏa mãn.

Như vậy, phải tồn tại $$n_0 \in \mathbb{N}^*$$ sao cho $$u_{n_0} \ge 1$$. Khi đó, dễ thấy $$u_{n_0+3}, u_{n_0+4}, u_{n_0+5} > 1$$. Do ta cần tìm giới hạn của dãy $$(u_n)$$ nên không mất tính tổng quát, ta có thể xem như dãy được bắt đầu từ ba số hạng này trở đi. Nghĩa là, ta có thể giả sử $$u_1, u_2, u_3 > 1$$.

Đến đây, lại sử dụng công thức truy hồi của dãy, ta suy ra $$u_n > 1, \forall n \in \mathbb{N}^*$$. Từ đó, ta có

$$\lvert u_{n+3} - 2\rvert = \left\lvert \sqrt{u_n + u_{n+2}} - 2\right\rvert = \frac{\lvert u_n + u_{n+2} - 4\rvert}{\sqrt{u_n + u_{n+2}} + 2} \le \frac{\lvert u_n - 2\rvert + \lvert u_{n+2} - 2\rvert}{3},\quad \forall n \in \mathbb{N}^*.$$

Đặt $$v_n = \lvert u_n - 2\rvert$$. Khi đó, ta có $$v_n \ge 0, \forall n \in \mathbb{N}^*$$ và

$$v_{n+3} \le \frac{v_n + v_{n+2}}{3} \le \frac{1}{3}v_n + \frac{1}{6}v_{n+1} + \frac{1}{3}v_{n+2}. \qquad (2)$$

Sử dụng kết quả bài toán tổng quát với trường hợp dãy bị chặn dưới bởi $$0$$, $$k = 3$$ và $$\alpha_1 + \alpha_2 + \alpha_3 \in (0, 1)$$, ta thu được ngay $$\lim_{n \to +\infty} v_n = 0$$ hay $$\lim_{n \to +\infty} u_n = 2$$.

Trong đánh giá $$(2)$$, ta đã "chen" hạng tử $$\frac{1}{6}v_{n+1}$$ vào với mục đích đưa về đúng "dạng" của bổ đề, và có thể đổi thành $$k v_{n+1}$$ miễn là $$0 < \frac{1}{3} + k + \frac{1}{3} < 1$$.

Ngoài ra, ta có một hướng làm như sau (lời giải chi tiết xin dành cho bạn đọc):
- Ta xây dựng hai dãy số $$(a_n)_{n=1}^{+\infty}, (b_n)_{n=1}^{+\infty}$$ như sau:
  $$\begin{cases} a_1 = \max\{u_1, u_2, u_3\}; \\ a_{n+1} = \sqrt{2a_n}, & \forall n \in \mathbb{N}^* \end{cases} \qquad \begin{cases} b_1 = \min\{u_1, u_2, u_3\}; \\ b_{n+1} = \sqrt{2b_n}, & \forall n \in \mathbb{N}^*. \end{cases}$$
- Ta chứng minh dãy $$(a_n)$$ giảm và $$\lim_{n \to +\infty} a_n = 2$$, dãy $$(b_n)$$ tăng và $$\lim_{n \to +\infty} b_n = 2$$.
- Bằng quy nạp, ta cũng chứng minh được
  $$b_n \le \min\{u_{3n}, u_{3n+1}, u_{3n+2}\} \le \max\{u_{3n}, u_{3n+1}, u_{3n+2}\} \le a_n,\quad \forall n \in \mathbb{N}^*.$$
- Từ đó suy ra $$\lim_{n \to +\infty} u_{3n} = \lim_{n \to +\infty} u_{3n+1} = \lim_{n \to +\infty} u_{3n+2} = 2$$, suy ra $$\lim_{n \to +\infty} u_n = 2$$.

**Bài toán 5 (Việt Nam TST 1991).** Cho dãy số $$(x_n)$$ được xác định bởi $$x_1 = x_4 = 1, x_2 = x_3 = 9$$ và

$$x_{n+4} = \sqrt[4]{x_n x_{n+1} x_{n+2} x_{n+3}},\quad \forall n \ge 1.$$

Chứng minh rằng dãy $$(x_n)$$ có giới hạn hữu hạn và tìm giới hạn đó.

**Lời giải.** Từ giả thiết, ta có $$x_n \ge 1, \forall n \ge 1$$.

Xét dãy $$(a_n)$$ xác định bởi $$a_n = \log_3 x_n, \forall n \ge 1$$. Ta có $$a_1 = a_4 = 0, a_2 = a_3 = 2$$ và

$$a_{n+4} = \frac{a_n + a_{n+1} + a_{n+2} + a_{n+3}}{4},\quad \forall n \ge 1.$$

Khi đó, ta có

$$4a_{n+4} + 3a_{n+3} + 2a_{n+2} + a_{n+1} = 4a_{n+3} + 3a_{n+2} + 2a_{n+1} + a_n,\quad \forall n \ge 1,$$
$$4a_{n+3} + 3a_{n+2} + 2a_{n+1} + a_n = 4a_4 + 3a_3 + 2a_2 + a_1 = 10,\quad \forall n \ge 1.$$

Đặt $$b_n = a_n - 1, \forall n \ge 1$$. Ta có

$$4b_{n+3} + 3b_{n+2} + 2b_{n+1} + b_n = 0,\quad \forall n \ge 1.$$

Điều này cho ta $$4b_{n+2} + 3b_{n+1} + 2b_n + b_{n-1} = 0$$, nên

$$b_{n+2} = -\frac{3b_{n+1} + 2b_n + b_{n-1}}{4},\quad \forall n \ge 2,$$

từ đó suy ra

$$4b_{n+3} - \frac{3}{4}(3b_{n+1} + 2b_n + b_{n-1}) + 2b_{n+1} + b_n = 0,$$

hay tương đương với

$$b_{n+3} = -\frac{1}{16}b_{n+1} - \frac{1}{8}b_n + \frac{3}{16}b_{n-1},\quad \forall n \ge 2.$$

(Lưu ý: dù dấu của $$b_{n+1}$$ hay $$b_n$$ là âm hay dương thì khi lấy giá trị tuyệt đối vẫn có:)

$$\lvert b_{n+3}\rvert \le \frac{5}{8}\lvert b_{n+2}\rvert + \frac{1}{16}\lvert b_{n+1}\rvert + \frac{1}{8}\lvert b_n\rvert + \frac{3}{16}\lvert b_{n-1}\rvert,\quad \forall n \ge 2.$$

(Trong đó ta có thể bỏ hẳn $$\frac{5}{8}\lvert b_{n+2}\rvert$$ hoặc giữ lại để tổng hệ số nhỏ hơn $$1$$; chẳng hạn chỉ cần $$\frac{1}{16} + \frac{1}{8} + \frac{3}{16} = \frac{3}{8} < 1$$, hoặc thêm $$\frac{1}{8}\lvert b_{n+2}\rvert$$ thì tổng hệ số là $$\frac{1}{2} < 1$$.)

Áp dụng bài toán tổng quát với trường hợp dãy bị chặn dưới bởi $$0$$, $$k = 4$$ và $$\alpha_1 + \alpha_2 + \alpha_3 + \alpha_4 \in (0, 1)$$, ta được $$\lim_{n \to +\infty} b_n = 0$$. Vậy ta có $$\lim_{n \to +\infty} a_n = 1$$, suy ra $$\lim_{n \to +\infty} x_n = 3$$.

**Bài toán 6.** Cho số thực $$a$$ và xét dãy số $$\{x_n\}$$ thỏa mãn

$$x_1 = 1,\quad x_2 = 0,\quad x_{n+2} = \frac{x_n^2 + x_{n+1}^2}{4} + a,\quad \forall n \ge 1.$$

- **a)** Chứng minh rằng với $$a = 0$$ thì dãy $$\{x_n\}$$ hội tụ.
- **b)** Tìm số thực $$a$$ lớn nhất sao cho dãy $$\{x_n\}$$ hội tụ.

**Lời giải.**

**a)** Ý này xin dành cho bạn đọc.

**b)** Giả sử dãy $$(x_n)$$ hội tụ. Gọi $$L$$ là giới hạn của dãy số thì $$L$$ là nghiệm của phương trình

$$x = \frac{x^2}{2} + a \Leftrightarrow x^2 - 2x + 2a = 0.$$

Phương trình trên có nghiệm khi và chỉ khi $$\Delta' = 1 - 2a \ge 0$$, tức là $$a \le \frac{1}{2}$$.

Khi $$a = \frac{1}{2}$$, ta có dãy $$(x_n)$$: $$x_1 = 1, x_2 = 0, x_{n+2} = \frac{x_n^2 + x_{n+1}^2}{4} + \frac{1}{2}, \forall n \ge 1$$.

Bằng quy nạp, ta chứng minh được rằng $$x_n \in [0, 1], \forall n \ge 1$$. Suy ra

$$\lvert x_{n+2} - 1\rvert = \left\lvert \frac{x_n^2 - 1}{4} + \frac{x_{n+1}^2 - 1}{4}\right\rvert \le \frac{1}{4}\lvert x_n - 1\rvert + \frac{1}{4}\lvert x_{n+1} - 1\rvert,\quad \forall n \ge 1.$$

Áp dụng $$(5)$$, ta có ngay $$\lim_{n \to +\infty} \lvert x_n - 1\rvert = 0$$, hay $$\lim_{n \to +\infty} x_n = 1$$.

Vậy $$\frac{1}{2}$$ là giá trị lớn nhất của $$a$$ để dãy $$(x_n)$$ hội tụ.

Ngoài cách dùng bổ đề như trên, ta còn cách xét dãy số phụ như sau:

**Lời giải khác.**
- Xét dãy số $$(u_n)$$ xác định bởi $$u_1 = 0, u_{n+1} = \frac{u_n^2 + 1}{2}, \forall n \ge 1$$. Khi đó, $$(u_n)$$ là dãy tăng và $$u_n \le 1, \forall n \ge 1$$ nên hội tụ. Giới hạn của dãy $$(u_n)$$ là $$L = 1$$.
- Ta chứng minh rằng $$u_n \le \min\{x_{2n}, x_{2n-1}\}, \forall n \ge 1$$. Thật vậy, với $$n = 1$$ thì mệnh đề đúng. Giả sử bất đẳng thức đúng với $$n = k$$. Khi đó,
  $$x_{2k+1} = \frac{x_{2k}^2 + x_{2k-1}^2}{4} + \frac{1}{2} \ge \frac{u_k^2 + u_k^2}{4} + \frac{1}{2} = u_{k+1},$$
  $$x_{2k+2} = \frac{x_{2k+1}^2 + x_{2k}^2}{4} + \frac{1}{2} \ge \frac{u_{k+1}^2 + u_k^2}{4} + \frac{1}{2} \ge \frac{u_k^2}{2} + \frac{1}{2} = u_{k+1},$$
  do đó $$u_{k+1} \le \min\{x_{2k+1}, x_{2k+2}\}$$, nghĩa là mệnh đề đúng với $$n = k + 1$$. Vậy ta có mệnh đề đúng với mọi $$n \ge 1$$.
- Điều này cho ta $$u_n \le x_{2n}, x_{2n-1} \le 1, \forall n \ge 1$$. Với chú ý rằng $$\lim_{n \to +\infty} u_n = 1$$ nên theo nguyên lý kẹp, ta có $$\lim_{n \to +\infty} x_{2n} = \lim_{n \to +\infty} x_{2n-1} = 1$$, suy ra $$\lim_{n \to +\infty} x_n = 1$$.

**Bài toán 7.** Cho dãy số $$(u_n)$$ thỏa mãn $$u_1, u_2 \in (0, 1)$$ và

$$u_{n+2} = \frac{1}{5}u_{n+1}^3 + \frac{4}{5}\sqrt[3]{u_n},\quad \forall n = 1, 2, \dots$$

Chứng minh rằng dãy số $$(u_n)$$ có giới hạn hữu hạn và tìm giới hạn đó.

**Lời giải.** Từ công thức truy hồi của dãy $$(u_n)$$, ta dễ dàng suy ra $$0 < u_n < 1, \forall n \in \mathbb{N}^*$$.

Áp dụng bất đẳng thức AM-GM, ta được

$$\frac{1}{5}u_{n+1}^3 + \frac{4}{5}\sqrt[3]{u_n} \ge \sqrt[5]{u_{n+1}^3 \cdot (\sqrt[3]{u_n})^4} = u_{n+1}^{3/5} u_n^{4/15}.$$

Từ đó suy ra

$$u_{n+2} \ge u_{n+1}^{3/5} u_n^{4/15},\quad \forall n \in \mathbb{N}^*.$$

Lấy logarit nepe hai vế rồi đặt $$v_n = -\ln u_n$$, khi đó do $$0 < u_n < 1$$ nên $$v_n > 0, \forall n \in \mathbb{N}^*$$ và

$$v_{n+2} \le \frac{3}{5}v_{n+1} + \frac{4}{15}v_n,\quad \forall n \in \mathbb{N}^*.$$

Áp dụng $$(5)$$, ta có ngay $$\lim_{n \to +\infty} v_n = 0$$, suy ra $$\lim_{n \to +\infty} u_n = 1$$.

Nếu đánh giá trực tiếp như sau thì ta sẽ không thể áp dụng được bổ đề!

$$\begin{aligned}
1 - u_{n+2} &= \frac{1}{5}(1 - u_{n+1}^3) + \frac{4}{5}(1 - \sqrt[3]{u_n}) \\
&= \frac{1}{5}(1 - u_{n+1})(u_{n+1}^2 + u_{n+1} + 1) + \frac{4}{5} \cdot \frac{1 - u_n}{\sqrt[3]{u_n^2} + \sqrt[3]{u_n} + 1} \\
&\le \frac{3}{5}(1 - u_{n+1}) + \frac{4}{5}(1 - u_n),\quad \forall n \ge 1.
\end{aligned}$$

**Bài toán 8.** Cho dãy số $$\{x_n\}$$ xác định bởi $$x_1, x_2 > 0$$ và

$$x_{n+2} = \sqrt[2022]{x_{n+1}} + \sqrt[2021]{x_n}$$

với mọi $$n \ge 1$$. Chứng minh rằng dãy $$\{x_n\}$$ có giới hạn hữu hạn.

**Lời giải.** Dễ thấy $$x_n > 0, \forall n \ge 1$$. Xét hai trường hợp sau:

- Nếu $$x_n \in (0, 1), \forall n \ge 1$$, ta chứng minh $$(x_n)$$ là dãy tăng ngặt. Thật vậy, do khi đó ta có $$x_n < \sqrt[2022]{x_n}$$ nên
  $$x_{n+2} - x_{n+1} = \left(\sqrt[2022]{x_{n+1}} - x_{n+1}\right) + \sqrt[2021]{x_n} > \sqrt[2021]{x_n} > 0,\quad \forall n \ge 1.$$
  Vậy theo định lý Weierstrass, ta suy ra dãy $$(x_n)$$ hội tụ nên có giới hạn hữu hạn.
- Nếu tồn tại chỉ số mà từ đó trở đi $$x_n \ge 1$$ (giả sử $$x_n \ge 1, \forall n \ge 1$$), với $$L$$ là số thỏa mãn $$L = \sqrt[2022]{L} + \sqrt[2021]{L}$$, ta có
  $$\begin{aligned}
  \lvert x_{n+2} - L\rvert &= \left\lvert \left(\sqrt[2022]{x_{n+1}} - \sqrt[2022]{L}\right) + \left(\sqrt[2021]{x_n} - \sqrt[2021]{L}\right)\right\rvert \\
  &\le \left\lvert \sqrt[2022]{x_{n+1}} - \sqrt[2022]{L}\right\rvert + \left\lvert \sqrt[2021]{x_n} - \sqrt[2021]{L}\right\rvert,\quad \forall n \ge 1.
  \end{aligned}$$
  Xét hàm số $$f(x) = \sqrt[2022]{x}$$ liên tục và khả vi trên $$[1, +\infty)$$. Theo định lý Lagrange, tồn tại $$\xi$$ nằm giữa $$x_{n+1}$$ và $$L$$ sao cho $$\lvert f(x_{n+1}) - f(L)\rvert = f'(\xi)\lvert x_{n+1} - L\rvert$$, suy ra
  $$\left\lvert \sqrt[2022]{x_{n+1}} - \sqrt[2022]{L}\right\rvert = \frac{1}{2022\sqrt[2022]{\xi^{2021}}}\lvert x_{n+1} - L\rvert \le \frac{1}{2022}\lvert x_{n+1} - L\rvert.$$
  Tương tự, ta cũng có
  $$\left\lvert \sqrt[2021]{x_n} - \sqrt[2021]{L}\right\rvert \le \frac{1}{2021}\lvert x_n - L\rvert.$$
  Tóm lại,
  $$\lvert x_{n+2} - L\rvert \le \frac{1}{2022}\lvert x_{n+1} - L\rvert + \frac{1}{2021}\lvert x_n - L\rvert,\quad \forall n \ge 1.$$
  Áp dụng $$(5)$$, ta có ngay $$\lim_{n \to +\infty} x_n = L$$.

Cuối cùng, ta chứng minh $$L$$ tồn tại duy nhất, tức là chứng minh $$g(x) = \sqrt[2022]{x} + \sqrt[2021]{x} - x$$ có nghiệm duy nhất trên $$[1, +\infty)$$. Ta có

$$g'(x) = \frac{1}{2022\sqrt[2022]{x^{2021}}} + \frac{1}{2021\sqrt[2021]{x^{2020}}} - 1,$$
$$g''(x) = -\frac{2021}{2022^2\sqrt[2022]{x^{4043}}} - \frac{2020}{2021^2\sqrt[2021]{x^{4041}}} < 0,\quad \forall x \ge 1.$$

Suy ra $$g'(x)$$ nghịch biến trên $$[1, +\infty)$$ mà $$g'(1) < 0$$ nên $$g(x)$$ nghịch biến trên $$[1, +\infty)$$. Lại có $$g(1) = 1$$ nên $$g(x)$$ sẽ có một nghiệm duy nhất $$x = L$$ ($$L > 1$$) trên $$[1, +\infty)$$.

**Bài toán 9 (Việt Nam TST 1990).** Cho bốn số thực dương $$a, b, A, B$$. Xét dãy số thực $$(x_n)$$ được xác định bởi $$x_1 = a, x_2 = b$$ và

$$x_{n+2} = A\sqrt[3]{x_{n+1}^2} + B\sqrt[3]{x_n^2},\quad \forall n = 1, 2, \dots$$

Chứng minh rằng dãy $$(x_n)$$ có giới hạn hữu hạn và tìm giới hạn đó.

**Lời giải.** Để cho các lý luận và biến đổi được thuận tiện, ta đặt $$x_n = (A + B)^3 u_n$$ và $$\alpha = \frac{A}{A + B}, \beta = \frac{B}{A + B}$$. Khi đó, ta có $$\alpha + \beta = 1$$ và

$$u_{n+2} = \alpha\sqrt[3]{u_{n+1}^2} + \beta\sqrt[3]{u_n^2},\quad \forall n \in \mathbb{N}^*.$$

Đặt $$M = \min\{u_1, u_2, 1\}$$. Ta sẽ chứng minh $$u_n \ge M, \forall n \in \mathbb{N}^*$$. Ta chứng minh bằng quy nạp theo $$n$$. Dễ thấy khẳng định đúng với $$n = 1, 2$$. Giả sử khẳng định đúng với $$n = k$$ ($$k \ge 2$$). Khi đó, theo giả thiết quy nạp, ta có

$$u_{k+1} = \alpha\sqrt[3]{u_k^2} + \beta\sqrt[3]{u_{k-1}^2} \ge \alpha\sqrt[3]{M^2} + \beta\sqrt[3]{M^2} = \sqrt[3]{M^2} \ge M.$$

Do đó, khẳng định cũng đúng với $$n = k + 1$$. Theo nguyên lý quy nạp, ta có khẳng định đúng với mọi $$n$$. Bây giờ, đặt $$v_n = \lvert u_n - 1\rvert$$, ta có

$$\begin{aligned}
\lvert u_{n+2} - 1\rvert &= \left\lvert \alpha\left(\sqrt[3]{u_{n+1}^2} - 1\right) + \beta\left(\sqrt[3]{u_n^2} - 1\right)\right\rvert \\
&= \left\lvert \frac{\alpha(u_{n+1} + 1)}{u_{n+1}^{4/3} + u_{n+1}^{2/3} + 1}(u_{n+1} - 1) + \frac{\beta(u_n + 1)}{u_n^{4/3} + u_n^{2/3} + 1}(u_n - 1)\right\rvert \\
&\le \frac{\alpha(u_{n+1} + 1)}{2u_{n+1} + 1}\lvert u_{n+1} - 1\rvert + \frac{\beta(u_n + 1)}{2u_n + 1}\lvert u_n - 1\rvert.
\end{aligned}$$

Do $$f(t) = \frac{t + 1}{2t + 1}$$ nghịch biến trên $$\mathbb{R}^+$$ nên dễ thấy

$$\frac{u_{n+1} + 1}{2u_{n+1} + 1},\; \frac{u_n + 1}{2u_n + 1} \le \frac{M + 1}{2M + 1} < 1,\quad \forall n \in \mathbb{N}^*.$$

Do đó, từ bất đẳng thức trên, ta suy ra

$$v_{n+2} \le \alpha_1 v_n + \alpha_2 v_{n+1},\quad \forall n = 1, 2, \dots,\quad \text{trong đó } \alpha_1 = \frac{\beta(M + 1)}{2M + 1},\; \alpha_2 = \frac{\alpha(M + 1)}{2M + 1}.$$

Áp dụng $$(5)$$, ta thu được $$\lim_{n \to +\infty} v_n = 0$$. Từ đó suy ra $$\lim_{n \to +\infty} x_n = (A + B)^3$$.

**Bài toán 10.** Cho dãy số $$(u_n)_{n=1}^{+\infty}$$ xác định bởi

$$\begin{cases} u_1, u_2 > 0, \\ u_{n+1} = \dfrac{n + 1}{2n}\sqrt{u_n + 2} + \dfrac{n - 1}{3n} u_{n-1} + \dfrac{1}{3}, & \forall n \ge 2. \end{cases}$$

Chứng minh $$(u_n)$$ có giới hạn và tìm giới hạn đó.

**Lời giải.** Ta có

$$\begin{aligned}
\lvert u_{n+1} - 2\rvert &= \left\lvert \frac{n + 1}{2n}\left(\sqrt{u_n + 2} - 2\right) + \frac{n - 1}{3n}(u_{n-1} - 2) + \frac{1}{3} + \frac{n + 1}{n} + \frac{2(n - 1)}{3n} - 2\right\rvert \\
&\le \frac{n + 1}{2n}\left\lvert \sqrt{u_n + 2} - 2\right\rvert + \frac{n - 1}{3n}\lvert u_{n-1} - 2\rvert + \frac{1}{3n} \\
&\le \frac{n + 1}{2n} \cdot \frac{\lvert u_n - 2\rvert}{\sqrt{u_n + 2} + 2} + \frac{n - 1}{3n}\lvert u_{n-1} - 2\rvert + \frac{1}{3n} \\
&\le \frac{3}{8}\lvert u_n - 2\rvert + \frac{1}{3}\lvert u_{n-1} - 2\rvert + \frac{1}{3n},\quad \forall n \ge 2
\end{aligned}$$

(do $$\frac{n + 1}{2n} = \frac{1}{2} + \frac{1}{2n} \le \frac{3}{4}$$, $$\sqrt{u_n + 2} \ge 2$$, $$\frac{n - 1}{3n} \le \frac{1}{3}, \forall n \ge 2$$).

Áp dụng $$(6)$$, ta có ngay $$\lim_{n \to +\infty} \lvert u_n - 2\rvert = 0$$ hay $$\lim_{n \to +\infty} u_n = 2$$.

**Bài toán 11.** Cho $$\{a_n\}$$ thỏa $$\lim_{n \to +\infty}(2a_{n+1} - a_n) = l$$. Chứng minh rằng $$\lim_{n \to +\infty} a_n = l$$.

**Lời giải.** Xét $$y_n = 2a_{n+1} - a_n, \forall n \in \mathbb{N}$$. Ta có

$$\lvert a_{n+1} - l\rvert = \left\lvert \frac{1}{2}(a_n - l) + \frac{1}{2}(y_n - l)\right\rvert \le \frac{1}{2}\lvert a_n - l\rvert + \frac{1}{2}\lvert y_n - l\rvert,\quad \forall n \in \mathbb{N}.$$

Vì $$\lim_{n \to +\infty} \frac{1}{2}\lvert y_n - l\rvert = 0$$ nên áp dụng $$(7)$$, ta suy ra được $$\lim_{n \to +\infty} a_n = l$$.

Riêng trường hợp $$l = 0$$: Cho dãy số $$\{a_n\}_{n=0}^{+\infty}$$ thỏa $$\lim_{n \to +\infty}\left(a_{n+1} - \frac{a_n}{2}\right) = 0$$. Chứng minh rằng $$\lim_{n \to +\infty} a_n = 0$$ (Đề thi vô địch toàn Liên Xô). Khi đó ta có hướng giải quyết khác như sau:
- Với mỗi $$\varepsilon > 0$$, vì $$\lim_{n \to +\infty}\left(a_n - \frac{a_{n-1}}{2}\right) = 0$$ nên tồn tại $$n_0 \in \mathbb{N}^*$$ sao cho
  $$\left\lvert a_n - \frac{a_{n-1}}{2}\right\rvert < \varepsilon,\quad \forall n \ge n_0.$$
- Với $$\varepsilon > 0$$ ở trên, tồn tại $$k \in \mathbb{N}^*$$ sao cho $$\frac{\lvert a_{n_0}\rvert}{2^k} < \varepsilon$$. Khi đó với mọi số tự nhiên $$m > n_0 + k$$, ta có
  $$\begin{aligned}
  \lvert a_m\rvert &= \left\lvert a_m - \frac{a_{m-1}}{2} + \frac{a_{m-1}}{2}\right\rvert \le \left\lvert a_m - \frac{a_{m-1}}{2}\right\rvert + \frac{1}{2}\lvert a_{m-1}\rvert < \varepsilon + \frac{1}{2}\lvert a_{m-1}\rvert \\
  &< \varepsilon + \frac{1}{2}\left(\varepsilon + \frac{1}{2}\lvert a_{m-2}\rvert\right) = \varepsilon + \frac{\varepsilon}{2} + \frac{1}{2^2}\lvert a_{m-2}\rvert < \dots \\
  &< \varepsilon + \frac{\varepsilon}{2} + \frac{\varepsilon}{2^2} + \dots + \frac{\varepsilon}{2^{m - n_0 - 1}} + \frac{1}{2^{m - n_0}}\lvert a_{n_0}\rvert \\
  &< \varepsilon\left(2 - \frac{1}{2^{m - n_0 - 1}}\right) + \frac{\lvert a_{n_0}\rvert}{2^k} < 2\varepsilon + \varepsilon = 3\varepsilon.
  \end{aligned}$$
- Như vậy, ta đã chứng minh được $$\forall \varepsilon > 0, \exists n_1 = n_0 + k \in \mathbb{N}^*$$ sao cho với mọi $$n > n_1$$ ta có $$\lvert a_n\rvert < 3\varepsilon$$. Sử dụng định nghĩa giới hạn, ta suy ra $$\lim_{n \to +\infty} a_n = 0$$.

**Bài toán 12 (VMO 2022).** Cho $$a$$ là một số thực không âm và dãy số $$(u_n)$$ xác định bởi

$$u_1 = 6,\quad u_{n+1} = \frac{2n + a}{n} + \sqrt{\frac{n + a}{n}u_n + 4},\quad \forall n \ge 1.$$

- **(a)** Với $$a = 0$$, chứng minh rằng $$(u_n)$$ có giới hạn hữu hạn và tìm giới hạn đó.
- **(b)** Với mọi $$a \ge 0$$, chứng minh rằng $$(u_n)$$ có giới hạn hữu hạn.

**Lời giải.** Ta sẽ chứng minh dãy $$(u_n)$$ sẽ hội tụ về $$5$$ với mọi $$a \ge 0$$. Dễ thấy $$u_n > 0, \forall n \ge 1$$. Ta biến đổi như sau:

$$\begin{aligned}
\lvert u_{n+1} - 5\rvert &= \left\lvert \left(\frac{2n + a}{n} - 2\right) + \left(\sqrt{\frac{n + a}{n}u_n + 4} - 3\right)\right\rvert \\
&\le \left\lvert \frac{2n + a}{n} - 2\right\rvert + \left\lvert \sqrt{\frac{n + a}{n}u_n + 4} - 3\right\rvert \\
&= \frac{a}{n} + \frac{\left\lvert \frac{n + a}{n}(u_n - 5) + \frac{5a}{n}\right\rvert}{\sqrt{\frac{n + a}{n}u_n + 4} + 3} \\
&\le \frac{a}{n} + \frac{n + a}{5n}\lvert u_n - 5\rvert + \frac{a}{n} \\
&\le \frac{2}{5}\lvert u_n - 5\rvert + \frac{2a}{n},\quad \forall n \ge \max\{a, 1\}.
\end{aligned}$$

Áp dụng $$(7)$$, ta có ngay $$\lim_{n \to +\infty} \lvert u_n - 5\rvert = 0$$, hay $$\lim_{n \to +\infty} u_n = 5$$ với mọi $$a \ge 0$$.

Bằng quy nạp dễ dàng chứng minh được $$u_n > 5, \forall n \ge 1$$, nhưng ta chỉ chọn $$u_n > 0$$ để thuận tiện trong việc đánh giá.

**Bài toán 13 (VMO 2017).** Cho $$a$$ là một số thực và xét dãy số $$(u_n)$$ xác định bởi

$$u_1 = a,\quad u_{n+1} = \frac{1}{2} + \sqrt{\frac{2n + 3}{n + 1}u_n + \frac{1}{4}},\quad \forall n \in \mathbb{N}^*.$$

- **(a)** Khi $$a = 5$$, chứng minh rằng dãy số $$(u_n)$$ có giới hạn hữu hạn và tìm giới hạn đó.
- **(b)** Tìm tất cả các giá trị của số $$a$$ để dãy số $$(u_n)$$ xác định và có giới hạn hữu hạn.

**Lời giải.** Ta thấy dãy $$(u_n)$$ xác định khi và chỉ khi $$u_2$$ xác định, mà $$u_2 = \frac{1}{2} + \sqrt{\frac{5}{2}a + \frac{1}{4}}$$ nên $$u_2$$ xác định khi và chỉ khi $$a \ge -\frac{1}{10}$$. Ta sẽ chứng minh dãy $$(u_n)$$ hội tụ về $$3$$ với mọi $$a \ge -\frac{1}{10}$$.

Ta có đánh giá sau:

$$\begin{aligned}
\lvert u_{n+1} - 3\rvert &= \left\lvert \sqrt{\frac{2n + 3}{n + 1}u_n + \frac{1}{4}} - \frac{5}{2}\right\rvert = \frac{\left\lvert \frac{2n + 3}{n + 1}(u_n - 3) + \frac{3}{n + 1}\right\rvert}{\sqrt{\frac{2n + 3}{n + 1}u_n + \frac{1}{4}} + \frac{5}{2}} \\
&\le \frac{\frac{2n + 3}{n + 1}}{\sqrt{\frac{2n + 3}{n + 1}u_n + \frac{1}{4}} + \frac{5}{2}}\lvert u_n - 3\rvert + \frac{\frac{3}{n + 1}}{\sqrt{\frac{2n + 3}{n + 1}u_n + \frac{1}{4}} + \frac{5}{2}}.
\end{aligned}$$

Chú ý rằng với mọi $$n \ge 2$$ thì $$u_n > 0$$ và $$\frac{2n + 3}{n + 1} < \frac{5}{2}$$, ta có

$$\frac{\frac{2n + 3}{n + 1}}{\sqrt{\frac{2n + 3}{n + 1}u_n + \frac{1}{4}} + \frac{5}{2}} < \frac{\frac{5}{2}}{\frac{1}{2} + \frac{5}{2}} = \frac{5}{6} \quad \text{và} \quad \frac{\frac{3}{n + 1}}{\sqrt{\frac{2n + 3}{n + 1}u_n + \frac{1}{4}} + \frac{5}{2}} < \frac{\frac{3}{n + 1}}{\frac{1}{2} + \frac{5}{2}} = \frac{1}{n + 1}.$$

Do đó, kết hợp với đánh giá ở trên, ta thu được

$$\lvert u_{n+1} - 3\rvert \le \frac{5}{6}\lvert u_n - 3\rvert + \frac{1}{n + 1},\quad \forall n \ge 2.$$

Áp dụng $$(7)$$, ta có ngay $$\lim_{n \to +\infty} \lvert u_n - 3\rvert = 0$$, hay $$\lim_{n \to +\infty} u_n = 3$$ với mọi $$a \ge -\frac{1}{10}$$.

**Bài toán 14 (VMO 2015).** Cho $$a$$ là số thực không âm và $$(u_n)$$ là dãy số xác định bởi

$$u_1 = 3,\quad u_{n+1} = \frac{1}{2}u_n + \frac{n^2}{4n^2 + a}\sqrt{u_n^2 + 3} \quad \text{với mọi } n \ge 1.$$

- **(a)** Với $$a = 0$$, chứng minh rằng dãy số có giới hạn hữu hạn và tìm giới hạn đó.
- **(b)** Với mọi $$a \in [0; 1]$$, chứng minh rằng dãy số có giới hạn hữu hạn.

**Lời giải.** Bằng quy nạp, dễ dàng chứng minh được $$0 \le u_n \le 3, \forall n \ge 1$$.

Ta sẽ chứng minh dãy $$(u_n)$$ hội tụ về $$1$$ với mọi $$a \ge 0$$. Thật vậy, ta có

$$\begin{aligned}
u_{n+1} - 1 &= \frac{1}{2}(u_n - 1) + \frac{n^2}{4n^2 + a}\sqrt{u_n^2 + 3} - \frac{1}{2} \\
&= \frac{1}{2}(u_n - 1) + \frac{1}{4}\left(\sqrt{u_n^2 + 3} - 2\right) - \frac{a}{4(4n^2 + a)}\sqrt{u_n^2 + 3} \\
&= (u_n - 1)\left(\frac{1}{2} + \frac{u_n + 1}{4\left(\sqrt{u_n^2 + 3} + 2\right)}\right) - \frac{a}{4(4n^2 + a)}\sqrt{u_n^2 + 3}.
\end{aligned}$$

Khi đó,

$$\begin{aligned}
\lvert u_{n+1} - 1\rvert &\le \lvert u_n - 1\rvert\left(\frac{1}{2} + \frac{u_n + 1}{4\left(\sqrt{u_n^2 + 3} + 2\right)}\right) + \frac{a}{4(4n^2 + a)}\sqrt{u_n^2 + 3} \\
&\le \lvert u_n - 1\rvert\left(\frac{1}{2} + \frac{1}{\sqrt{3} + 2}\right) + \frac{a\sqrt{3}}{2(4n^2 + a)},\quad \forall n \ge 1.
\end{aligned}$$

Áp dụng $$(7)$$, ta có ngay $$\lim_{n \to +\infty} \lvert u_n - 1\rvert = 0$$, hay $$\lim_{n \to +\infty} u_n = 1$$ với mọi $$a \ge 0$$.

Ta thấy bổ đề 3 đã giải quyết tương đối nhẹ nhàng các bài toán trên. Ngoài cách dùng bổ đề, tác giả xin giới thiệu bạn đọc một hướng tiếp cận khác cũng vô cùng hiệu quả và tự nhiên cho dãy số dạng $$x_{n+1} = f(x_n, n)$$, đó là dùng định lý Weierstrass. Tuy nhiên, trong một số tình huống, nếu như không chắc chắn về sự tăng giảm của dãy số (có thể do không tính được chính xác các giá trị đầu tiên), hay không nhận ra được "chặn trên" của dãy, ta có thể sử dụng một kỹ thuật như sau, tôi sẽ lấy Bài toán 12 làm ví dụ:

- Bằng quy nạp, dễ dàng chứng minh được $$u_n > 5, \forall n \ge 1$$.
- Chú ý rằng $$f(n) = \frac{n + a}{n} = 1 + \frac{a}{n}$$ là hàm giảm trên $$\mathbb{R}^+$$ với mọi $$a \ge 0$$ và $$n \in \mathbb{N}^*$$.
- Nếu tồn tại một số $$n_0 \in \mathbb{N}^*$$ sao cho $$u_{n_0} \ge u_{n_0+1}$$ thì ta có
  $$u_{n_0+2} = \left(2 + \frac{a}{n_0 + 1}\right) + \sqrt{\left(1 + \frac{a}{n_0 + 1}\right)u_{n_0+1} + 4} \le \left(2 + \frac{a}{n_0}\right) + \sqrt{\left(1 + \frac{a}{n_0}\right)u_{n_0} + 4} = u_{n_0+1}.$$
  Chứng minh tương tự, ta có $$u_{n_0} \ge u_{n_0+1} \ge u_{n_0+2} \ge u_{n_0+3} \ge \dots$$ Điều này có nghĩa là dãy $$(u_n)$$ không tăng kể từ $$n_0$$ trở đi. Đồng thời, dãy này cũng bị chặn dưới (bởi $$5$$) nên theo định lý Weierstrass, tồn tại giới hạn $$\lim_{n \to +\infty} u_n = L$$ ($$L \ge 5$$). Khi đó, $$L = 2 + \sqrt{L + 4}$$. Giải phương trình này, ta được $$L = 5$$. Tóm lại, nếu tồn tại $$n_0$$ như trên thì $$\lim_{n \to +\infty} u_n = 5$$.
- Tiếp theo, ta sẽ xét trường hợp số $$n_0$$ như trên không tồn tại, nói cách khác $$(u_n)$$ là dãy tăng ngặt. Ta sẽ chứng minh $$(u_n)$$ bị chặn trên. Thật vậy, ta có đánh giá
  $$\begin{aligned}
  2 + \frac{a}{n} + \sqrt{\left(1 + \frac{a}{n}\right)u_n + 4} = u_{n+1} > u_n &\Leftrightarrow \sqrt{\left(1 + \frac{a}{n}\right)u_n + 4} > u_n - \frac{a}{n} - 2 > 3 - \frac{a}{n} \\
  &\Leftrightarrow \left(1 + \frac{a}{n}\right)u_n + 4 > \left(u_n - \frac{a}{n} - 2\right)^2,\quad \forall n > \frac{a}{3} \ge 0 \\
  &\Leftrightarrow u_n^2 - \left(\frac{3a}{n} + 5\right)u_n + \frac{a^2}{n^2} + \frac{4a}{n} < 0 \\
  &\Leftrightarrow 5 < u_n < \frac{5 + \frac{3a}{n} + \sqrt{\frac{5a^2}{n^2} + \frac{14a}{n} + 25}}{2},\quad \forall n \ge 1.
  \end{aligned}$$
  Theo nguyên lý kẹp, ta suy ra $$\lim_{n \to +\infty} u_n = 5$$.
- Vậy với mọi $$a \ge 0$$ thì dãy $$(u_n)$$ hội tụ về $$5$$.

Cách làm này có thể áp dụng gần như tương tự cho Bài toán 13, Bài toán 14, bạn đọc có thể làm thử để luyện tập.

**Bài toán 15.** Cho dãy số $$(S_n)$$ với $$S_n = \frac{n + 1}{a^{n+1}}\sum_{k=1}^n \frac{a^k}{k}$$, $$a > 1$$. Chứng minh rằng $$(S_n)$$ có giới hạn hữu hạn và tính giới hạn đó.

**Lời giải.** Ta có

$$\begin{aligned}
S_{n+1} &= \frac{n + 2}{a^{n+2}}\sum_{k=1}^{n+1} \frac{a^k}{k} = \frac{n + 2}{a^{n+2}}\left(a + \frac{a^2}{2} + \dots + \frac{a^{n+1}}{n + 1}\right) \\
&= \frac{n + 2}{a(n + 1)} \cdot \frac{n + 1}{a^{n+1}}\left(a + \frac{a^2}{2} + \dots + \frac{a^n}{n}\right) + \frac{n + 2}{a(n + 1)} \\
&= \frac{n + 2}{a(n + 1)}S_n + \frac{n + 2}{a(n + 1)}.
\end{aligned}$$

Với mỗi $$a > 1$$, ta lại có

$$\begin{aligned}
\left\lvert S_{n+1} - \frac{1}{a - 1}\right\rvert &= \left\lvert \frac{n + 2}{a(n + 1)}\left(S_n - \frac{1}{a - 1}\right) + \frac{1}{(a - 1)(n + 1)}\right\rvert \\
&\le \frac{2}{a + 1}\left\lvert S_n - \frac{1}{a - 1}\right\rvert + \frac{1}{(a - 1)(n + 1)},\quad \forall n \ge \max\left\{2, \left\lfloor\frac{2}{a - 1}\right\rfloor\right\}.
\end{aligned}$$

Lưu ý rằng với $$a > 1$$ thì $$\frac{2}{a + 1} \in (0, 1)$$ và $$\lim_{n \to +\infty} \frac{1}{(a - 1)(n + 1)} = 0$$ nên áp dụng bổ đề 3, ta thu được $$\lim_{n \to +\infty} S_n = \frac{1}{a - 1}$$, với mỗi $$a > 1$$.

Ngoài cách giải trên, ta còn một cách phổ biến cho dãy tổng:
- Đặt
  $$\begin{cases} x_n = a + \frac{a^2}{2} + \dots + \frac{a^n}{n} \\ y_n = \frac{a^{n+1}}{n + 1} \end{cases}\quad (n \ge 1).$$
- Ta chứng minh $$(y_n)$$ là dãy tăng thật sự tới $$+\infty$$. Thật vậy,
  $$\frac{y_{n+1}}{y_n} = \frac{n a}{n + 1} > 1,\quad \forall n \ge \left\lfloor\frac{1}{a - 1}\right\rfloor + 1.$$
  Lại có
  $$y_n > \frac{[1 + (a - 1)]^n}{n} > \frac{\binom{n}{2}(a - 1)^2}{n} = \frac{(n - 1)(a - 1)^2}{2} \to +\infty \quad (\text{khi } n \to +\infty).$$
- Mặt khác,
  $$\lim_{n \to +\infty} \frac{x_n - x_{n-1}}{y_n - y_{n-1}} = \lim_{n \to +\infty} \frac{\frac{a^n}{n}}{\frac{a^{n+1}}{n + 1} - \frac{a^n}{n}} = \frac{1}{a - 1}.$$
- Do đó, theo định lý Stolz, ta có $$\lim_{n \to +\infty} S_n = \lim_{n \to +\infty} \frac{x_n}{y_n} = \frac{1}{a - 1}$$.

**Bài toán 16.** Cho dãy số $$(x_n)$$ xác định bởi

$$\begin{cases} x_1 = \dfrac{7}{3}, \\ x_{n+1} = \sqrt{x_n^3 - 12x_n + \dfrac{20n + 21}{n + 1}}, & \forall n \in \mathbb{N}^*. \end{cases}$$

Chứng minh rằng dãy $$(x_n)$$ có giới hạn hữu hạn và tìm giới hạn đó.

**Lời giải.** Dễ thấy $$x_n \ge 0, \forall n \in \mathbb{N}^*$$. Nếu đặt $$g(x) = x^3 - 12x + 20$$, $$h(x) = x^3 - 12x + \frac{41}{2}$$ thì

$$g(x) < x^3 - 12x + \frac{20n + 21}{n + 1} < h(x),\quad \forall x \in \mathbb{R}, n \in \mathbb{N}^*.$$

Ta có

$$g(x) = (x + 4)(x - 2)^2 + 4 \ge 4,\quad \forall x \ge 0.$$

Do đó $$x_{n+1} > \sqrt{g(x_n)} \ge \sqrt{4} = 2, \forall n \in \mathbb{N}^*$$, mà $$x_1 \ge 2$$ nên $$x_n \ge 2, \forall n \in \mathbb{N}^*$$.

Mặt khác, $$h'(x) = 3x^2 - 12$$, $$h'(x) \ge 0, \forall x \ge 2$$, dẫn đến

$$h(x) < h(x_1) = \frac{281}{54} < \frac{49}{9} = x_1^2,\quad \forall x \in [2, x_1].$$

Bằng quy nạp, ta sẽ chứng minh $$2 \le x_n \le x_1, \forall n \in \mathbb{N}^*$$. Dễ thấy mệnh đề đúng với $$n = 1$$. Giả sử mệnh đề đúng với $$n = k$$ ($$k \ge 1$$), tức là $$2 \le x_k \le x_1$$. Khi đó $$x_{k+1} < \sqrt{h(x_k)} < \sqrt{x_1^2} = x_1$$. Vậy $$2 \le x_n \le \frac{7}{3}, \forall n \in \mathbb{N}^*$$.

Ta có đánh giá sau:

$$\begin{aligned}
4(x_{n+1} - 2) &\le (x_{n+1} + 2)(x_{n+1} - 2) = x_{n+1}^2 - 4 \\
&= x_n^3 - 12x_n + 16 + \frac{1}{n + 1} \\
&\le (x_n + 4)(x_n - 2)^2 + \frac{1}{n + 1} \\
&\le \left(\frac{7}{3} + 4\right)\left(\frac{7}{3} - 2\right)(x_n - 2) + \frac{1}{n + 1} \\
&\le \frac{19}{9}(x_n - 2) + \frac{1}{n + 1},\quad \forall n \in \mathbb{N}^*.
\end{aligned}$$

Suy ra

$$x_{n+1} - 2 \le \frac{19}{36}(x_n - 2) + \frac{1}{4(n + 1)},\quad \forall n \in \mathbb{N}^*.$$

Áp dụng bổ đề 3, ta có $$\lim_{n \to +\infty} (x_n - 2) = 0$$, hay $$\lim_{n \to +\infty} x_n = 2$$.

## 3. Bài tập rèn luyện

1. Xét dãy $$(u_n)$$ được xác định bởi $$u_1 = u_2 = 1$$ và
   $$u_{n+2} = \frac{2u_{n+1} + u_n}{5},\quad \forall n \in \mathbb{N}^*.$$
   Chứng minh rằng dãy $$(u_n)$$ có giới hạn hữu hạn và tìm giới hạn đó.

2. Cho $$k \ge 2$$ là số nguyên dương cho trước và dãy $$(u_n)$$ thỏa mãn $$u_1, u_2, u_3 \in (0, 1)$$,
   $$u_{n+3} = \frac{u_{n+2}^k + u_n^k}{3},\quad \forall n \in \mathbb{N}^*.$$
   Tìm $$\lim_{n \to +\infty} u_n$$.

3. Cho dãy số thực dương $$(u_n)$$ thỏa
   $$\begin{cases} u_1 = \frac{4}{3},\; u_2 = 4, \\ u_{n+2} = 1 + \dfrac{u_{n+1}}{u_n}, & \forall n \ge 1. \end{cases}$$
   Chứng minh rằng dãy $$(u_n)$$ có giới hạn hữu hạn và tìm giới hạn đó.

4. Cho dãy số thực $$(a_n)$$ được xác định bởi
   $$\begin{cases} a_1 = \frac{1}{3},\; a_2 = \frac{2}{7}, \\ a_{n+1} = \dfrac{1}{2} + \dfrac{a_n^3}{3} + \dfrac{a_{n-1}^2}{6}, & \forall n = 2, 3, \dots \end{cases}$$
   Chứng minh rằng dãy $$(a_n)$$ có giới hạn hữu hạn và tìm giới hạn đó.

5. Xét dãy $$(u_n)$$ cho bởi công thức
   $$\begin{cases} u_1 = \dfrac{2016}{2017},\; u_2 = \dfrac{2017}{2016}, \\ u_{n+2} = \dfrac{u_{n+1} + 2}{u_n + 2}, & \forall n \ge 1. \end{cases}$$
   - (1) Chứng minh dãy số $$(u_n)$$ có giới hạn hữu hạn và tìm giới hạn đó.
   - (2) Chứng minh $$\sqrt{n + 2} - 2 < \frac{1}{2}\sum_{i=3}^n \frac{1}{\sqrt{i u_i}} < \sqrt{n - 1} - 1$$, với mọi giá trị $$n \ge 4$$.

6. Cho dãy số $$(x_n)$$ thỏa mãn $$x_1 = 1, x_2 = 2014$$ và
   $$x_{n+2} = \sqrt[3]{x_{n+1}^3 x_n},\quad \forall n = 1, 2, \dots$$
   Chứng minh rằng dãy $$(x_n)$$ có giới hạn hữu hạn và tìm giới hạn đó.

7. *(Romanian TST 2004)* Tìm tất cả các đơn ánh $$f: \mathbb{N}^* \to \mathbb{N}^*$$ thỏa mãn
   $$f(f(n)) \le \frac{f(n) + n}{2},\quad \forall n \in \mathbb{N}^*.$$

8. Dãy $$(x_n)$$ được xác định bởi $$x_1 = \frac{5}{4}, x_2 = \frac{9}{10}$$ và
   $$x_{n+2} = \sqrt{x_{n+1}} + \sqrt[3]{x_n},\quad \forall n \in \mathbb{N}^*.$$
   Tìm $$\lim_{n \to +\infty} x_n$$.

9. Cho $$a, b \in (0, 1)$$. Dãy số $$(u_n)$$ xác định như sau:
   $$\begin{cases} u_0 = a,\; u_1 = b, \\ u_{n+2} = \dfrac{1}{2010} u_{n+1}^4 + \dfrac{2009}{2010}\sqrt[4]{u_n}, & \forall n = 1, 2, \dots \end{cases}$$
   Chứng minh rằng dãy $$(u_n)$$ có giới hạn hữu hạn và tìm giới hạn đó.

10. Cho $$a, b \in (0, 4)$$ và dãy số $$\{x_n\}$$:
    $$\begin{cases} x_0 = a,\; x_1 = b, \\ x_{n+2} = \dfrac{2(x_{n+1} + x_n)}{\sqrt{x_{n+1}} + \sqrt{x_n}}, & \forall n \ge 0. \end{cases}$$
    Tìm giới hạn của dãy số này nếu có.

11. Cho dãy $$(x_n)$$ thỏa mãn $$x_1 = x_2 = x_3 = \frac{1}{2}$$ và
    $$x_{n+3} = \frac{1}{18}x_{n+2} + \frac{1}{18}x_{n+1}^3 + \frac{8}{9}\sqrt[3]{x_n},\quad \forall n \in \mathbb{N}^*.$$
    Tìm $$\lim_{n \to +\infty} x_n$$.

12. Cho dãy số $$(u_n)_{n=0}^{+\infty}$$ thỏa mãn:
    $$\begin{cases} u_0 = 1,\; u_1 = 3, \\ u_{n+1}^2 + 4u_{n+1} = u_n + u_{n-1} + 2\sqrt{u_n} + 2\sqrt{u_{n-1}} + 2, & \forall n = 1, 2, \dots \end{cases}$$
    Chứng minh rằng $$(u_n)_{n=0}^{+\infty}$$ có giới hạn hữu hạn. Tìm giới hạn đó.

13. Cho dãy số $$(u_n)$$ xác định như sau:
    $$\begin{cases} u_0 = \frac{1}{3},\; u_1 = \frac{1}{2}, \\ u_{n+2} = \frac{1}{4}u_{n+1}^2 + \frac{3}{4}\sqrt{u_n}, & \forall n \in \mathbb{N}^*. \end{cases}$$
    Tìm $$\lim_{n \to +\infty} u_n$$.

14. Cho dãy số $$(x_n)$$ thỏa mãn $$x_1, x_2 > 0$$ và
    $$x_{n+2} = \frac{2}{x_{n+1} + x_n + 2},\quad \forall n \in \mathbb{N}^*.$$
    Tìm $$\lim_{n \to +\infty} x_n$$.

15. Cho dãy $$\{x_n\}_{n=1}^\infty$$ xác định bởi
    $$x_1 = 2,\quad x_2 = 3,\quad x_{n+1} = \frac{n + 1}{2n}x_n + \frac{n - 2}{3n}x_{n-1} + \frac{1}{6},\quad \forall n \ge 2.$$
    Chứng minh rằng $$\{x_n\}$$ có giới hạn hữu hạn và tìm giới hạn đó.

16. Cho dãy số $$(u_n)$$ thỏa mãn
    $$\begin{cases} u_1 = u_2 = \dfrac{1}{2}, \\ u_{n+2} = \dfrac{1}{1 + u_n} + \dfrac{1}{2}\sqrt{2 - u_{n+1}}, & n \in \mathbb{N}^*. \end{cases}$$
    Chứng minh rằng dãy số đã cho có giới hạn hữu hạn. Tìm giới hạn đó.

17. Dãy số $$(u_n)$$ thỏa
    $$\begin{cases} u_1 = \frac{15}{8},\; u_2 = 2, \\ u_{n+2} + \dfrac{1}{2} = \sqrt{u_{n+1}^2 + u_n + \dfrac{4n^2 - 1}{4n^2}}, & \forall n \in \mathbb{N}^*. \end{cases}$$
    Tính giới hạn dãy đã cho.

18. *(VMO 2012)* Cho dãy số thực $$(x_n)$$ xác định bởi $$x_1 = 3$$ và
    $$x_n = \frac{n + 2}{3n}(x_{n-1} + 2) \quad \text{với mọi } n \ge 2.$$
    Chứng minh rằng dãy số đã cho có giới hạn hữu hạn khi $$n \to +\infty$$. Tìm giới hạn đó.

19. Cho dãy $$\{x_n\}$$ được xác định
    $$\begin{cases} x_1 = \dfrac{2011}{2010}, \\ x_{n+1} = x_n^2 - 2x_n + \dfrac{2n + 4999}{n + 2499} & (n \in \mathbb{N}^*). \end{cases}$$
    Chứng minh dãy $$\{x_n\}$$ hội tụ và tìm giới hạn đó.

20. Cho dãy $$x_{n+1} = \frac{n + 3}{n + 1}\left(\sqrt{x_n + 3} + \sqrt[3]{x_n}\right)$$, $$x_1 > 1$$. Tính giới hạn dãy đã cho.

21. Cho $$a > 2$$ và dãy số $$(x_n)$$ với
    $$\begin{cases} x_1 = a, \\ 2x_{n+1} = \sqrt{3x_n^2 + \dfrac{n + 3}{n}} & (n \in \mathbb{N}^*). \end{cases}$$
    - (1) Chứng minh $$x_n > 1, \forall n \in \mathbb{N}^*$$.
    - (2) Chứng minh dãy số $$(x_n)$$ có giới hạn hữu hạn và tìm giới hạn đó.

22. Cho $$a \in [0, 1]$$ và dãy số $$(u_n)_{n=1}^\infty$$ được xác định bởi
    $$u_1 = 1,\quad u_{n+1} = \frac{n - a}{6n}u_n + \sqrt{\frac{n + a}{6n}(u_n^2 + u_n) + 18},\quad \forall n \ge 1.$$
    Chứng minh rằng $$(u_n)_{n=1}^\infty$$ có giới hạn hữu hạn và tìm giới hạn đó.

23. Cho dãy số $$(x_n)$$ xác định bởi
    $$\begin{cases} x_1 = 4, \\ x_{n+1} = \dfrac{n + 1}{3n}x_n + \dfrac{\sqrt{2n^2 + 3n + 1}}{n^2}\sqrt{x_n^2 + n x_n + 2n^2 + x_n + 5n}. \end{cases}$$
    Chứng minh rằng dãy $$(y_n)$$ xác định bởi $$y_n = \frac{x_n}{n + 1}, \forall n \ge 1$$ có giới hạn hữu hạn và tìm giới hạn đó.

24. Cho dãy số $$(x_n)$$ xác định bởi $$x_1 = 1$$, $$x_{n+1} = \sqrt{\frac{n + 2022}{n} + \ln x_n}$$, $$\forall n \in \mathbb{N}^*$$. Tính $$\lim_{n \to +\infty} x_n$$.

25. Cho dãy số thực $$\{a_n\}$$ thỏa $$\{2a_{n+1} + \sin a_n\}$$ hội tụ. Chứng minh rằng $$\{a_n\}$$ hội tụ.

26. Cho dãy số $$(u_n)$$ xác định bởi
    $$\begin{cases} u_1 = \frac{3}{4};\; u_2 = \frac{3}{4}, \\ u_{n+2} = \dfrac{u_{n+1}^3 + u_n + a}{4}, & \forall n \ge 1. \end{cases}$$
    Tìm giá trị lớn nhất của $$a$$ để dãy số $$(u_n)$$ hội tụ.

27. Cho $$a$$ là số thực dương. Xét hai dãy số $$(x_n), (y_n)$$ được xác định như sau:
    $$x_1 = \sqrt{3},\quad y_1 = a,\quad x_{n+1} = \sqrt{2 + x_n},\quad y_{n+1} = \frac{x_n y_n}{y_n + 1} \quad \text{với mọi số nguyên dương } n.$$
    Chứng minh rằng dãy số $$(y_n)$$ có giới hạn hữu hạn và tìm giới hạn đó.

## Tài liệu

1. Huỳnh Phước Trường, *Một số phương pháp tìm giới hạn của dãy số*, Trường Đại học Sư phạm TP. HCM.
2. Lê Văn Chánh, *Chuỗi bài giảng về Bổ đề giới hạn*, Trường Đại học Khoa học Tự nhiên TP. HCM, 2022.
3. Nguyễn Tài Chung, *Bồi dưỡng học sinh giỏi – Chuyên khảo Dãy số*, Nhà xuất bản Đại học Quốc gia Hà Nội, 2019.
4. Nguyễn Hoàng Vinh, *Chuyên đề Trường hè Toán học: Một số phương pháp tính giới hạn dãy số*, Trường THPT Chuyên Lương Thế Vinh – Đồng Nai, 2019.
5. Trần Nam Dũng (Chủ biên), *Các kỳ thi Toán VMO – Lời giải và bình luận*, Tủ sách Sputnik, số 022, 2017.
6. Trần Quốc Luật, *Sử dụng đánh giá trung gian để tìm giới hạn dãy số*, Tạp chí Toán học & Tuổi trẻ, số 460, 2015.
7. Võ Quốc Bá Cẩn, *Giới hạn của một dãy số dạng trung bình và ứng dụng*, Tạp chí Toán học & Tuổi trẻ, số 452, 2015.
8. Võ Giang Giai và Nguyễn Ngọc Thu, *Một số bài toán về dãy số trong các đề thi Olympic 30-4*, Nhà xuất bản Đại học Quốc gia Hà Nội, 2006.
