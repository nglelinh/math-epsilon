---
layout: epsilon_article
issue_slug: "so-22"
slug: "15-bai-toan-hay-loi-giai-dep"
section: "Toán học & Olympic"
title: "Bài toán hay - Lời giải đẹp"
author: "Nguyễn Duy Liên"
pages: "186–191"
year: 2022
lang: vi
permalink: /epsilon/so-22/bai-toan-hay-loi-giai-dep/
---

*Nguyễn Duy Liên*

## Giới thiệu

Chuyên mục này được lấy cảm hứng từ bài viết của thầy Nguyễn Duy Liên ở số 6 về bài toán số 6 trong kỳ thi IMO 2001 với 5 cách giải khác nhau. Mục này sẽ để dành viết về những bài toán hay, lời giải đẹp và những câu chuyện thú vị xung quanh những bài toán và lời giải đó.

Tên của chuyên mục được mượn từ tên của một nhóm những người yêu toán trên Facebook do anh Nguyễn Văn Lợi sáng lập "Bài toán hay – Lời giải đẹp – Đam mê toán học". Chuyên mục ghi nhận các đề cử của bạn đọc và sẽ chọn đăng mỗi kỳ 1, 2 bài toán.

Số này chúng tôi sẽ giới thiệu với bạn đọc bài viết của thầy Nguyễn Duy Liên với 5 cách giải cho bài toán số 5 trong đề thi IMO 2022, một bài toán vừa có thể giải bằng lập luận rất sơ cấp, vừa có thể tiếp cận một cách bài bản hơn bằng các công cụ và định lý mạnh của Lý thuyết số.

## 1. Một số bài toán hay, lời giải đẹp

**Bài toán 1.** *Tìm tất cả các bộ số nguyên dương $$(a, b, p)$$ với $$p$$ nguyên tố và $$a^p = b! + p$$.*

**Lời giải 1.** Ta chia hai trường hợp sau:

- Xét $$p = 2$$, phương trình ban đầu trở thành: $$a^2 = b! + 2 \quad (1)$$
  - Nếu $$b \ge 3$$ thì vế phải của $$(1)$$ chia $$3$$ dư $$2$$ suy ra $$a^2 \equiv 2 \pmod 3$$ vô lý.
  - Nếu $$b = 2$$ suy ra $$a^2 = 4$$ hay $$a = 2$$ vậy ta được bộ $$(a, b, p) = (2, 2, 2)$$.
  - Nếu $$b = 1$$ suy ra $$a^2 = 3$$ vô lý.

- Xét $$p > 2$$
  - Nếu $$b < p$$ thì do $$(p, b!) = 1$$ nên $$(a^p, b!) = 1$$ suy ra $$a > b$$.
    Khi đó $$a^p - p \ge (b + 1)^p - p > b^p > b!$$, mâu thuẫn.
  - Nếu $$b \ge p$$. Khi đó $$b! + p$$ chia hết cho $$p \Rightarrow a \vdots p \Rightarrow a \ge p$$.
    Mặt khác $$v_2(b!) = 1$$ (ngược lại $$v_2(b!) > 1$$ từ đó suy ra $$p \vdots p^2$$ vô lý) suy ra $$b < 2p$$, kéo theo $$a \ge p$$. Do $$p > 2$$ nên ta có

    $$a^p = b! + p < (2p)! < p^{2p} \Rightarrow a < p^2.$$

    Đặt $$a = kp$$ ($$k \in \mathbb{N}^*, 1 \le k < p$$) thì $$a^p \vdots k, b! \vdots k$$ suy ra $$p \vdots k$$. Do đó $$k = 1 \Rightarrow a = p$$, khi đó phương trình trở thành $$p(p^{p-1} - 1) = b! \quad (2)$$
    Theo định lý bổ đề LTE ta có

    $$v_2(p^{p-1} - 1) = 2v_2(p - 1) + v_2(p + 1) - 1.$$

    Mà từ phương trình ta có $$b \ge p + 1$$ nên $$b!$$ chứa các ước là $$2, \dfrac{p-1}{2}, p - 1, p + 1$$.
    Hơn nữa tổng số mũ đúng của các ước trên là $$2v_2(p - 1) + v_2(p + 1)$$.
    Từ đó để 2 biểu thức bằng nhau thì 4 số trên bắt buộc phải có các số giống nhau, thử các trường hợp ta được $$p - 1 = 2 \Rightarrow p = 3$$, thay vào ta được $$b = 4$$.
    Khi đó ta được bộ $$(a, b, p) = (3, 4, 3)$$.

    Vậy có hai bộ số nguyên dương $$(a, b, p)$$ thỏa mãn bài toán là $$(2, 2, 2)$$ và $$(3, 4, 3)$$.

**Lời giải 2.** Giả sử ta có bộ ba $$(a, b, p)$$ thỏa mãn yêu cầu bài toán. Xét hai trường hợp sau:

- **Trường hợp 1:** $$b < p$$.
  Khi đó $$a^p = b! + p < b^p \Rightarrow a < b \Rightarrow b! \vdots a \Rightarrow p \vdots a \Rightarrow a = 1$$.
  Từ đó ta có $$b! + p = 1$$ (vô lý).

- **Trường hợp 2:** $$b \ge p$$. Khi đó $$b! \vdots p \Rightarrow a^p \vdots p \Rightarrow a \vdots p \Rightarrow v_p(b! + p) \ge p \Rightarrow v_p(b!) = 1 \Rightarrow p \le b < 2p$$.
  Từ đó ta có: $$a^p = b! + p < p^{2p} \Rightarrow a < p^2$$.
  Giả sử $$a$$ có ước nguyên tố $$q \neq p$$, khi đó $$b! \equiv -p \pmod q \Rightarrow b < q$$. Suy ra

  $$p^2 > a \ge pq > pb \ge p^2 \text{ (vô lý).}$$

  Vậy $$a$$ không có ước nguyên tố khác $$p$$, mà $$a < p^2$$ nên $$a = p$$.
  Vậy phương trình đã cho trở thành $$b! = p^p - p \quad (3)$$

  - Nếu $$p = 2$$ thì $$(3)$$ trở thành: $$b! = 2$$ suy ra $$b = 2$$ ta được bộ $$(a, b, p) = (2, 2, 2)$$.
  - Nếu $$p = 3$$ thì $$(3)$$ trở thành: $$b! = 24$$ suy ra $$b = 4$$ ta được bộ $$(a, b, p) = (3, 4, 3)$$.
  - Nếu $$p \ge 5$$ thì ta có

    $$\begin{aligned} v_2(p^p - p) = v_2(p^{p-1} - 1) &= v_2(p - 1) + v_2(p + 1) + v_2(p - 1) - 1 \\ &= \begin{cases} v_2((p - 1)^2), & p \equiv 1 \pmod 4 \\ v_2(p^2 - 1), & p \equiv 3 \pmod 4 \end{cases} \end{aligned}$$

    Mặt khác $$v_2(b!) = b - s_2(b) > b - \log_2 b - 1$$ (Legendre's).
    Từ đó suy ra

    $$b - \log_2 b - 1 < \max\left\{v_2((p - 1)^2),\, v_2(p^2 - 1)\right\} \text{ và } b^2 - 1 \ge p^2 - 1 > 2^{b - \log_2 b - 1} = \frac{2^b}{2b}.$$

    Suy ra

    $$2b^3 - 2b > 2^b \quad (4)$$

    Kiểm tra được với bất đẳng $$(4)$$ sai với $$b \ge 12$$. Do đó $$b \le 11 \Rightarrow p \le 11$$.

    - Với $$p = 5$$ ta có $$v_2(b!) = v_2(5^5 - 5) = 4$$, từ đó có $$6 \le b \le 7$$ ta thử lại thấy không thỏa mãn.
    - Với $$p = 7$$ ta có $$v_2(b!) = v_2(7^7 - 7) = 4$$, từ đó có $$6 \le b \le 7$$ ta thử lại thấy không thỏa mãn.
    - Với $$p = 11$$ ta có $$v_2(b!) = v_2(11^{11} - 11) = 3$$, từ đó có $$4 \le b \le 5$$ ta thử lại thấy không thỏa mãn.

Vậy có hai bộ số nguyên dương $$(a, b, p)$$ thỏa mãn bài toán là $$(2, 2, 2)$$ và $$(3, 4, 3)$$.

**Lời giải 3.** Trước tiên, ta có nhận xét như sau:

**Nhận xét 1.** *Với mọi số nguyên tố $$p$$ ta có bất đẳng thức $$1 < 1 + p < 2^p \Leftrightarrow 1 < (1 + p)^{\frac{1}{p}} < 2$$.*
Từ đây ta có $$b = 1$$ không thỏa mãn phương trình $$a^p = b! + p$$. Ta xét hai trường hợp sau đây.

- **Trường hợp 1:** Nếu $$2 \le b < p$$.
  Gọi $$q$$ là số nguyên tố bất kỳ thỏa mãn $$q \mid b! + p = a^p$$ thì $$q > b$$.
  Từ đó dẫn đến: $$b! + p \le b^p < q^p \le a^p$$ khi $$2 \le b < p$$, mâu thuẫn.

- **Trường hợp 2:** Nếu $$b \ge p$$.
  Thì từ đề bài: $$a^p = b! + p$$ ta có $$a \vdots p$$ đặt $$a = kp$$ (với $$k \in \mathbb{Z}^+$$). Lưu ý $$v_p(a^p - p) = 1$$ vì vậy $$b < 2p$$ từ đây ta có $$1 \le k < p$$.
  Nếu $$k > 1$$ từ đề bài ta có $$(kp)^p \le (2p - 1)! + p$$. Lấy một số nguyên tố $$r < p, r \mid k$$ thì $$b > r$$, nhưng $$(kp)^p > (r - 1)! + p$$, mâu thuẫn.
  Vậy $$k = 1$$ hay $$a = p$$.

Khi đó phương trình ban đầu trở thành $$p^p = b! + p \Leftrightarrow p^p - p = b!$$.
Ta có $$v_2(p^p - p) \le 2\log_2(p - 1)$$ (bổ đề LTE) và

$$v_2(b!) \ge v_2(p!) = p - s_2(p) \ge p - \log_2(p + 1)$$

(Legendre's). Suy ra $$p - \log_2(p + 1) \le 2\log_2(p - 1) \Rightarrow p < 10$$, kiểm tra các trường hợp hữu hạn trên $$p = 2, 3, 5, 7$$ ta thu được $$p = 2 = a; b = 2$$ và $$p = 3 = a; b = 4$$.

Vậy có hai bộ số nguyên dương $$(a, b, p)$$ thỏa mãn bài toán là $$(2, 2, 2)$$ và $$(3, 4, 3)$$.

**Lời giải 4.** Trước tiên, ta có nhận xét sau:

**Nhận xét 1.** *$$a$$ không chia hết cho bất kì số nguyên tố nào $$q < p$$.*

**Chứng minh.** Giả sử ngược lại $$q \mid a$$, suy ra $$q \nmid a^p - p = b! \Rightarrow b < q$$. Do đó $$b! \le (q - 1)! < q^{p-1} < q^p - p$$, vì vậy $$a < q$$, mâu thuẫn.

Bây giờ, chúng ta xét hai trường hợp sau:

- **Trường hợp 1:** Nếu $$p \nmid a$$.
  $$p \nmid a \Rightarrow p \nmid b! \Rightarrow b < p$$, như vậy $$b! \le (p - 1)! < p^{p-1} \le p^p - p$$ hoặc $$a < p$$ mâu thuẫn.

- **Trường hợp 2:** Nếu $$p \mid a$$. Do $$v_p(a^p - p) = 1 \Rightarrow p^2 \nmid a^p - p \Rightarrow b < 2p$$, áp dụng bất đẳng thức AM–GM ta được

  $$\begin{aligned} b! &\le (2p - 1)! \\ &= (1 \cdot (2p - 1))(2 \cdot (2p - 2)) \cdots ((p - 1) \cdot (p + 1)) \cdot p \\ &< (p^2) \cdot (p^2) \cdots (p^2) \cdot p \\ &= p^{2p-1} \le (p^2)^p - p. \end{aligned}$$

  Suy ra $$a < p^2$$. Vậy từ đây ta được $$a = p$$.
  Khi đó phương trình đã cho trở thành $$a^p = b! + p \Leftrightarrow p^p - p = b!$$.

  - Nếu $$p = 2$$ dễ dàng ta tính được $$a = 2, b = 2$$ ta được bộ $$(a, b, p) = (2, 2, 2)$$.
  - Nếu $$p$$ lẻ, khi đó ta có $$v_2(b!) \ge \dfrac{b - 1}{2} + \dfrac{b - 3}{4} \ge \dfrac{3p - 5}{4}$$ và

    $$v_2(p^p - p) = 2v_2(p - 1) + v_2(p + 1) - 1 \le \log_2(p + 1) + \log_2(p - 1) < 2\log_2 p.$$

    Do đó chúng ta phải có $$\dfrac{3p - 5}{4} \le 2\log_2 p \Leftrightarrow p \ge 2^{\frac{3p-5}{8}}$$, bất đẳng thức này chỉ đúng với $$p \le 7$$.

    Tuy nhiên nếu $$p = 7 \Rightarrow 5 \mid 7^7 - 7$$ (vô lý) và $$p = 5 \Rightarrow b! = 5^5 - 5 = 3120$$ (vô lý).

    $$p = 3 \Rightarrow b! = 3^3 - 3 = 24 \Rightarrow b = 4$$ ta được bộ $$(a, b, p) = (3, 4, 3)$$.

Vậy có hai bộ số nguyên dương $$(a, b, p)$$ thỏa mãn bài toán là $$(2, 2, 2)$$ và $$(3, 4, 3)$$.

**Lời giải 5.** Trước tiên, ta có hai nhận xét sau:

**Nhận xét 1.** *Ta phải có $$b \ge p$$.*

**Chứng minh.** Giả sử ngược lại $$b < p$$. Với mọi số nguyên tố $$q \le b$$, chúng ta có $$q \mid b!$$ và $$q \nmid p$$ vì vậy $$q \nmid a$$ kể từ $$a > 1$$.
Điều này có nghĩa là $$a \ge b + 1$$ và $$(b + 1)^p \le b! + p$$.
Với mỗi $$p \ge 2$$ chúng ta có $$(b + 1)^p > b^p + p b^{p-1} \ge b^p + p \ge b! + p$$ vô lý.

**Nhận xét 2.** *Ta phải có $$a = p$$.*

**Chứng minh.** Do $$b \ge p \Rightarrow p \mid b! + p$$, điều này có nghĩa là $$p^p \mid b! + p$$ vì vậy $$p \mid a$$ và $$b \le 2p - 1$$.
Bây giờ ta lưu ý rằng không có số nguyên tố nào $$q < p$$ có thể $$q \mid a$$ vì số nguyên tố $$q$$ đó đều chia hết $$b!$$, nhưng không chia hết $$p$$ nên $$a^p = b! + p$$ không xảy ra.
Nếu $$a \neq p \Rightarrow a \ge p^2$$, và $$p^{2p} \le (2p - 1)! + p$$. Mặt khác

$$(2p - 1)! = \prod_{t=1, t \neq p}^{2p-1} [t(2p - t)] \cdot p < (p^2)^{p-1} \cdot p = p^{2p-1} \text{ (bđt AM-GM).}$$

Điều này có nghĩa là $$p^{2p} - p^{2p-1} = p^{2p-1}(p - 1) < p$$ (mâu thuẫn).
Vậy $$a = p$$.
Khi đó phương trình ban đầu trở thành $$p^p = b! + p \Leftrightarrow p^{p-1}(p - 1) = b!$$, cho một số $$p \le b \le 2p - 1$$.

- Nếu $$p \ge 5$$ thì theo định lý Zsigmondy tồn tại một số nguyên tố $$q$$ mà $$\operatorname{ord}_q(p) = p - 1$$, khi đó $$q \mid b!$$ và $$q \ge 2p - 1$$ (do $$p - 1 \mid q - 1$$).
  Vì vậy chúng ta phải có $$b = 2p - 1$$, nhưng khi đó $$(2p - 1)! \ge (2p - 1)(2p - 2) \cdots p > p^p$$ (mâu thuẫn).
  Vậy $$p \le 3$$.
- Nếu $$p = 2$$ dễ dàng ta tính được $$a = 2, b = 2$$ ta được bộ $$(a, b, p) = (2, 2, 2)$$.
- Nếu $$p = 3 \Rightarrow b! = 3^3 - 3 = 24 \Rightarrow b = 4$$ ta được bộ $$(a, b, p) = (3, 4, 3)$$.
  Vậy có hai bộ số nguyên dương $$(a, b, p)$$ thỏa mãn bài toán là $$(2, 2, 2)$$ và $$(3, 4, 3)$$.

## 2. Các bài tập đề nghị

Từ những cách giải trên các bạn vận dụng vào giải các bài toán tương tự sau đây nhé.

**Bài toán 1 (BulgariaMO 96).** *Tìm tất cả các số nguyên không âm $$x, y, z$$ sao cho:*

$$5^x \cdot 7^y + 4 = 3^z.$$

**Bài toán 2 (USAMO 1998).** *Tìm tất cả các số nguyên không âm $$x, y, z$$ sao cho: $$3^x - 2^y = 19^z$$.*

**Bài toán 3 (VN TST 2019).** *Tìm tất cả các số nguyên dương $$x, y, z$$ sao cho: $$2^x + 1 = 7^y + 2^z$$.*

**Bài toán 4 (EuroOM 2014).** *Tìm tất cả các số nguyên dương $$x, y, z, t$$ thỏa mãn:*

$$20^x + 14^{2y} = (x + 2y + z)^{zt}.$$

**Bài toán 5 (Bilkent University Turkey - 3/2022).** *Tìm tất cả các số nguyên tố $$p, q$$ thỏa mãn*

$$2^p = 2^{q-2} + q!$$

Và các bài toán trên liệu có bao nhiêu cách giải các bạn hãy tìm tòi và suy nghĩ cùng tôi.
