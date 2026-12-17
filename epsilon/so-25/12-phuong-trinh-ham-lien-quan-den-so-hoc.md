---
layout: epsilon_article
issue_slug: "so-25"
slug: "12-phuong-trinh-ham-lien-quan-den-so-hoc"
section: "Toán học & Olympic"
title: "Phương trình hàm liên quan đến số học"
author: "Nguyễn Tất Thu, Nguyễn Thái Hưng"
pages: "159–175"
year: 2025
lang: vi
permalink: /epsilon/so-25/phuong-trinh-ham-lien-quan-den-so-hoc/
---

*Nguyễn Tất Thu (Trường THPT Chuyên Lương Thế Vinh, Đồng Nai)*
*Nguyễn Thái Hưng (Trường Đại học Sư phạm TP Hồ Chí Minh)*

> **Giới thiệu.** Trong các kỳ thi Olympic Toán ta thường gặp các bài toán yêu cầu tìm một hàm số thỏa mãn một số tính chất số học nào đó. Với các bài toán này ngoài các kĩ thuật thường dùng trong giải phương trình hàm thỏa mãn đẳng thức đại số, chúng ta còn kết hợp với các tính chất số học để tìm được hàm thỏa bài toán. Trong bài viết này, chúng tôi xin chia sẻ với bạn đọc một số bài toán như vậy.

Các điều kiện số học thường xuất hiện liên quan đến chia hết, số chính phương, ước chung lớn nhất, bội chung nhỏ nhất,...

Chúng ta bắt đầu với bài toán IMO Shortlist 2013.

**Bài toán 1 (IMO Shortlist 2013, N1).** Tìm tất cả các hàm $$f : \mathbb{Z}^+ \to \mathbb{Z}^+$$ thỏa mãn

$$m^2 + f(n) \mid m f(m) + n \qquad (1)$$

với mọi $$m, n \in \mathbb{Z}^+$$.

Với bài toán này, ta thường chọn $$m, n$$ sao cho $$m f(m) + n$$ là các số nguyên tố hoặc tích của một số số nguyên tố, vì khi đó ta sẽ xác định được giá trị của $$m^2 + f(n)$$. Ngoài ra, ta thường hay sử dụng các tính chất sau:

- Nếu $$a \mid b$$ với $$a, b \in \mathbb{Z} \setminus \{0\}$$ thì $$\lvert b \rvert \ge \lvert a \rvert$$.
- Cho $$S$$ là một tập con vô hạn của tập các số nguyên và $$a$$ là một số nguyên cố định. Khi đó, nếu $$n \mid a$$ với mọi $$n \in S$$ thì $$a = 0$$.

Ta có thể tiếp cận bài toán trên theo các cách sau:

*Lời giải.*

**Cách 1:** Cho $$m = n = 2$$ trong $$(1)$$, ta có

$$4 + f(2) \mid 2 f(2) + 2.$$

Mà

$$2 f(2) + 2 < 2(4 + f(2)),$$

nên ta có

$$2 f(2) + 2 = 4 + f(2) \implies f(2) = 2.$$

Cho $$m = 2$$ trong $$(1)$$, ta có

$$4 + f(n) \mid 4 + n,$$

dẫn tới $$f(n) \le n$$ với mọi $$n$$.

Cho $$m = n$$ trong $$(1)$$, ta có

$$n^2 + f(n) \mid n f(n) + n \implies n f(n) + n \ge n^2 + f(n)$$

hay

$$(n - 1)(f(n) - n) \ge 0.$$

Do đó $$f(n) \ge n$$ với mọi $$n \ge 2$$.

Điều này cũng đúng với $$n = 1$$. Vì vậy $$f(n) = n$$ với mọi $$n$$. Thử lại thỏa mãn.

**Cách 2:** Cho $$m = f(n)$$ trong $$(1)$$, ta có

$$f(n)(f(n) + 1) \mid f(n) f(f(n)) + n.$$

Suy ra $$f(n) \mid n$$ với mọi $$n$$.

Xét $$m$$ là số nguyên dương bất kì và số nguyên tố $$p$$ thỏa mãn $$p > 2m^2$$. Khi đó $$p > m f(m)$$. Cho $$n = p - m f(m)$$ trong $$(1)$$, ta thu được $$m^2 + f(n)$$ là ước của $$p$$, mà $$m^2 + f(n) > 1$$ nên $$m^2 + f(n) = p$$. Do đó

$$p - m^2 = f(n) \mid n = p - m f(m),$$

mà

$$p - m f(m) < p < 2(p - m^2),$$

nên

$$p - m f(m) = p - m^2, \text{ hay } f(m) = m.$$

**Cách 3:** Cho $$m = 1$$ trong $$(1)$$, ta được $$1 + f(n) \le f(1) + n$$ nên $$f(n) \le n + c$$ với $$c = f(1) - 1$$. Giả sử tồn tại số nguyên dương $$n$$ sao cho $$f(n) \ne n$$. Với $$m$$ đủ lớn (chẳng hạn $$m \ge \max\{n, c + 1\}$$), ta có

$$m f(m) + n \le m(m + c) + n \le 2m^2 < 2(m^2 + f(n)),$$

suy ra $$m f(m) + n = m^2 + f(n)$$. Dẫn đến

$$0 \ne f(n) - n = m(f(m) - m),$$

điều này vô lý vì $$m > \lvert f(n) - n \rvert$$. Vậy $$f(n) = n$$ với mọi số nguyên dương $$n$$. $$\square$$

**Bài toán 2 (INMO 2018).** Tìm tất cả các hàm $$f : \mathbb{Z}^+ \to \mathbb{Z}^+$$ thỏa mãn hai điều kiện sau:

i) $$f(m \cdot n) = f(m) \cdot f(n) \quad \forall m, n \in \mathbb{Z}^+$$.

ii) $$m + n \mid f(m) + f(n) \quad \forall m, n \in \mathbb{Z}^+$$.

*Lời giải.* Từ i) cho $$m = n = 1$$, ta có $$f(1) = 1$$.

Từ ii) cho $$m = 1$$, ta có

$$n + 1 \mid f(n) + 1.$$

Giả sử $$f(2)$$ có ước nguyên tố lẻ $$p$$. Khi đó ta có

$$p \mid f(p - 1) + 1 = f\left(2 \cdot \frac{p - 1}{2}\right) + 1 = f\left(\frac{p - 1}{2}\right) f(2) + 1.$$

Suy ra $$p \mid 1$$ (vô lí). Do đó, $$f(2)$$ không có ước nguyên tố lẻ, hay $$f(2) = 2^k$$.

Cho $$m = 1, n = 2$$ trong ii), ta có

$$3 \mid f(2) + 1 = 2^k + 1 \implies k \text{ lẻ}.$$

Sử dụng i) ta có

$$f(2^m) = 2^{k m} \quad \forall m \in \mathbb{Z}^+.$$

Thay $$m$$ bởi $$2^m$$ trong ii), ta có

$$2^m + n \mid 2^{m k} + f(n) = 2^{m k} + n^k + f(n) - n^k.$$

Do $$k$$ lẻ, nên $$2^m + n \mid 2^{m k} + n^k$$, do đó

$$2^m + n \mid f(n) - n^k, \quad \forall m \in \mathbb{Z}^+.$$

Suy ra $$f(n) = n^k$$. Thử lại ta thấy hàm này thỏa mãn. $$\square$$

**Bài toán 3 (Thanh Hóa 2018-2019).** Tìm tất cả các hàm số $$f : \mathbb{N}^* \to \mathbb{N}^*$$ thỏa mãn điều kiện

$$(f(a) + f(b) - a b) \mid (a f(a) + b f(b)), \text{ với mọi } a, b \in \mathbb{N}^*. \qquad (2)$$

*Lời giải.* Giả sử $$f$$ là hàm số thỏa mãn điều kiện bài toán. Cho $$a = b = 1$$ trong $$(2)$$, ta được

$$2 f(1) - 1 \mid 2 f(1) \implies 2 f(1) - 1 \mid 1.$$

Hơn nữa

$$f(1) \in \mathbb{N}^* \implies 2 f(1) - 1 = 1 \implies f(1) = 1.$$

Xét số nguyên tố $$p$$ bất kì, $$p \ge 7$$. Cho $$a = p, b = 1$$ trong $$(2)$$, ta được

$$\begin{aligned}
f(p) - p + 1 \mid p f(p) + 1 &\implies f(p) - p + 1 \mid p f(p) - p^2 + p + (p^2 - p + 1) \\
&\implies f(p) - p + 1 \mid (p^2 - p + 1).
\end{aligned}$$

- Nếu $$f(p) - p + 1 = p^2 - p + 1$$ thì $$f(p) = p^2$$.
- Nếu $$f(p) - p + 1 \ne p^2 - p + 1$$, do $$p^2 - p + 1$$ lẻ nên

$$p^2 - p + 1 \ge 3(f(p) - p + 1).$$

Từ đó ta có

$$f(p) \le \frac{1}{3}(p^2 + 2p - 2).$$

Cho $$a = b = p$$ trong $$(2)$$, ta được

$$\begin{aligned}
2 f(p) - p^2 \mid 2p f(p) &\implies 2 f(p) - p^2 \mid 2p f(p) - p^3 + p^3 \\
&\implies 2 f(p) - p^2 \mid p^3.
\end{aligned}$$

Mặt khác $$f(p) \ge 1$$ nên

$$-p^3 < 2 f(p) - p^2 \le \frac{2}{3}(p^2 + 2p - 2) - p^2 < -p.$$

Do $$p$$ nguyên tố và $$p \ge 7$$ nên điều này mâu thuẫn với điều kiện $$2 f(p) - p^2$$ là ước của $$p^3$$.

Với mỗi số nguyên $$a$$ cố định, chọn số nguyên tố $$p$$ đủ lớn. Cho $$b = p$$, từ $$(2)$$ ta được

$$\begin{aligned}
f(a) + p^2 - p a \mid a f(a) + p^3 &\implies f(a) + p^2 - p a \mid a f(a) + a p^2 - a^2 p + p^3 - a p^2 + a^2 p \\
&\implies f(a) + p^2 - p a \mid p(p^2 - a p + a^2).
\end{aligned}$$

Do $$p$$ đủ lớn nên $$p$$ không là ước của $$f(a)$$, vì vậy $$f(a) + p^2 - p a$$ và $$p$$ nguyên tố cùng nhau nên

$$\begin{aligned}
& f(a) + p^2 - p a \mid p^2 - a p + a^2 = (f(a) + p^2 - p a) + a^2 - f(a) \\
\implies & f(a) + p^2 - p a \mid a^2 - f(a).
\end{aligned}$$

Vì $$a^2 - f(a)$$ cố định nên ta có thể chọn $$p$$ đủ lớn để

$$f(a) + p^2 - p a > a^2 - f(a).$$

Do đó để

$$f(a) + p^2 - p a \mid a^2 - f(a) \iff a^2 - f(a) = 0.$$

Vậy $$f(a) = a^2$$ với $$\forall a \in \mathbb{N}^*$$. Thử lại thấy thỏa mãn. $$\square$$

**Bài toán 4.** Tìm tất cả các hàm $$f : \mathbb{Z}^+ \to \mathbb{Z}^+$$ thỏa mãn

$$n! + f(m)! \mid f(n)! + f(m!) \qquad (3)$$

với mọi $$m, n \in \mathbb{Z}^+$$.

*Lời giải.* Cho $$m = n = 1$$ trong $$(3)$$, ta có

$$1 + f(1)! \mid f(1)! + f(1) \implies 1 + f(1)! \mid f(1) - 1.$$

Mà $$1 + f(1)! > \lvert f(1) - 1 \rvert$$, nên $$f(1) = 1$$. Cho $$m = 1$$ trong $$(3)$$, ta có

$$n! + 1 \mid f(n)! + 1 \implies f(n)! \ge n! \implies f(n) \ge n.$$

Cho $$(m, n) = (1, p - 1)$$ trong $$(3)$$ với $$p$$ là số nguyên tố, ta có

$$p \mid (p - 1)! + 1 \mid f(p - 1)! + 1 \implies f(p - 1) < p \implies f(p - 1) = p - 1.$$

Cho $$n = p - 1$$ trong $$(3)$$, ta có

$$(p - 1)! + f(m)! \mid (p - 1)! + f(m!),$$

hay

$$(p - 1)! + f(m)! \mid f(m!) - f(m)!$$

với mọi số nguyên tố $$p$$, điều này dẫn tới $$f(m!) = f(m)!$$. Do đó ta có thể viết lại đề bài như sau

$$n! + f(m)! \mid f(m)! + f(n)! \implies n! + f(m)! \mid f(n)! - n!$$

với mọi số nguyên dương $$m$$. Suy ra

$$f(n)! = n! \implies f(n) = n.$$

$$\square$$

**Bài toán 5 (2024 Taiwan TST Round 2 Mock P3).** Tìm tất cả các hàm $$f : \mathbb{N}^* \to \mathbb{N}^*$$ sao cho

$$m f(m) + (f(f(m)) + n)^2 \mid 4m^4 + n^2 (f(f(n)))^2 \qquad (4)$$

với mọi $$m, n \in \mathbb{N}^*$$.

*Lời giải.* Gọi $$P(u, v)$$ là phép thế $$n$$ bởi $$u$$, $$m$$ bởi $$v$$ trong $$(4)$$.

Từ $$P(1, 1)$$ ta được $$f(1) = 1$$. Từ $$P(n, 1)$$ ta được

$$n^2 + 2n + 2 \mid 4 + n^2 f(f(n))^2. \qquad (5)$$

Từ $$P(1, m)$$ ta được

$$m f(m) + f(f(m))^2 + 2 f(f(m)) + 1 \mid 4m^4 + 1. \qquad (6)$$

Từ $$(6)$$ suy ra

$$f(f(m)) \le 2m^2 - 1, \quad \forall m \in \mathbb{N}, \; m > 1. \qquad (7)$$

Trong $$(5)$$, thay $$n$$ bởi $$2$$, ta được $$5 \mid f(f(2))^2 + 1$$, mà theo $$(7)$$, $$f(f(2)) \le 7$$. Do đó $$f(f(2))$$ chỉ có thể bằng $$2, 3$$ hoặc $$7$$. Mặt khác $$f(f(2))$$ chẵn, vì nếu $$f(f(2))$$ lẻ, ta thay $$m = 2$$ vào $$(6)$$ thì thu được điều vô lý. Vậy $$f(f(2)) = 2$$.

Thay $$m = 2$$ vào $$(6)$$ ta được

$$2 f(2) + 9 \mid 65 = 13 \cdot 5,$$

suy ra $$f(2) = 2$$ hoặc $$f(2) = 28$$. Nếu $$f(2) = 28$$, từ $$P(2, 2)$$ ta có được điều vô lý, do đó $$f(2) = 2$$.

Với $$n$$ lẻ, ta có

$$\gcd(n^2, n^2 + 2n + 2) = 1 \text{ và } n^4 + 4 = (n^2 - 2n + 2)(n^2 + 2n + 2),$$

nên từ $$(5)$$ ta có

$$n^2 + 2n + 2 \mid f(f(n))^2 - n^2, \quad \forall n \text{ lẻ}. \qquad (8)$$

Trong $$(8)$$ cho $$n = 3$$, ta được $$\left[\begin{array}{l} f(f(3)) - 3 \;\vdots\; 17 \\ f(f(3)) + 3 \;\vdots\; 17 \end{array}\right.$$. Nếu $$f(f(3)) + 3$$ chia hết cho $$17$$ thì $$f(f(3)) = 14$$ (vì $$f(f(3)) \le 17$$ theo $$(7)$$), tuy nhiên từ $$P(3, 2)$$, ta thu được điều vô lý. Do đó $$f(f(3)) - 3$$ chia hết cho $$17$$, dẫn đến $$f(f(3)) = 3$$.

Trong $$(6)$$, cho $$m = 3$$ ta được

$$3 f(3) + 16 \mid 325 = 25 \cdot 13.$$

Từ đó $$f(3) = 3$$ hoặc $$f(3) = 103$$. Nếu $$f(3) = 103$$, từ $$P(2, 3)$$ ta thấy vô lý. Do đó $$f(3) = 3$$.

Lấy $$p$$ lẻ bất kỳ, thực hiện $$P(2, p), P(3, p)$$ và kết hợp với $$(8)$$, ta được

$$\begin{cases} f(f(p))^2 - p^2 \;\vdots\; p^2 + 2p + 2 \\ f(f(p))^2 - p^2 \;\vdots\; p^2 + 4p + 8 \\ f(f(p))^2 - p^2 \;\vdots\; p^2 + 6p + 18. \end{cases}$$

Hơn nữa

$$\begin{cases} \gcd(p^2 + 2p + 2, p^2 + 4p + 8) \le 5 \\ \gcd(p^2 + 4p + 8, p^2 + 6p + 18) \le 13 \\ \gcd(p^2 + 6p + 18, p^2 + 2p + 2) \le 5 \end{cases} \quad (\text{với } p \text{ lẻ}).$$

Giả sử $$f(f(p)) \ne p$$, khi đó

$$f(f(p))^2 - p^2 \ge \frac{(p^2 + 2p + 2)(p^2 + 4p + 8)(p^2 + 6p + 18)}{25 \cdot 13}.$$

Mặt khác $$f(f(p)) \le 2p^2 - 1$$ nên

$$\frac{(p^2 + 2p + 2)(p^2 + 4p + 8)(p^2 + 6p + 18)}{25 \cdot 13} \le (2p^2 - 1)^2 - p^2$$

với mọi $$p$$ lẻ, điều này là vô lý.

Do đó $$f(f(p)) = p$$ với $$p$$ lẻ đủ lớn. Với $$p$$ sao cho $$f(f(p)) = p$$, thực hiện $$P(q, p)$$ với $$q$$ lẻ đủ lớn, ta được

$$p f(p) + p^2 + 2p q + q^2 \mid 4p^2 + q^4,$$

mà

$$4p^2 + q^4 = (p f(p) + p^2 + 2p q + q^2)(2p^2 - 2p q + q^2) + p(p - f(p))(2p^2 - 2p q + q^2).$$

Do đó

$$p(f(p) - p)(2p^2 - 2p q + q^2) \;\vdots\; p f(p) + p^2 + 2p q + q^2$$

với mọi $$q$$ lẻ đủ lớn.

Giả sử $$f(p) \ne p$$. Ta có

$$\frac{p(f(p) - p)(2p^2 - 2p q + q^2)}{p f(p) + p^2 + 2p q + q^2} \to p(f(p) - p) \text{ khi } q \to +\infty.$$

Do đó với $$q$$ đủ lớn thì

$$2p^2 - 2p q + q^2 = p f(p) + p^2 + 2p q + q^2$$

điều này vô lý. Do đó

$$f(f(p)) = p \implies f(p) = p. \qquad (9)$$

Từ $$P(n, p)$$ với $$p$$ lẻ đủ lớn, ta được

$$2p^2 + 2p n + n^2 \mid n^2(f(f(n))^2 - n^2),$$

với mọi $$p$$ lẻ đủ lớn. Điều này chỉ xảy ra khi $$f(f(n)) = n$$ với mọi $$n \in \mathbb{N}^*$$. Từ đây áp dụng $$(4)$$, ta suy ra

$$m f(m) + (m + n)^2 \mid (2m^2 + 2m n + n^2)(2m^2 - 2m n + n^2), \quad \forall m, n \in \mathbb{N}^*.$$

Với $$n$$ lẻ thì $$\gcd(2m^2 + 2m n + n^2, 2m^2 - 2m n + n^2) = 1$$ nên $$m f(m) + (m + n)^2$$ là ước của $$2m^2 + 2m n + n^2$$ hoặc $$2m^2 - 2m n + n^2$$.

- Nếu $$m f(m) + (m + n)^2 \mid 2m^2 - 2m n + n^2$$ thì $$m f(m) + (m + n)^2 \mid m f(m) - m^2 + 4m n$$. Với $$n$$ lẻ đủ lớn, ta suy ra

$$m f(m) + (m + n)^2 \le m f(m) - m^2 + 4m n. \qquad (10)$$

Tuy nhiên, bất đẳng thức trong $$(10)$$ không xảy ra khi $$n$$ đủ lớn.

- Nếu $$m f(m) + (m + n)^2 \mid 2m^2 + 2m n + n^2$$, tương tự ta suy ra được $$m f(m) + (m + n)^2 \mid m^2 - m f(m)$$. Cho $$n \to +\infty$$, ta suy ra $$f(m) = m$$.

Vậy hàm số $$f(n) = n, \forall n \in \mathbb{N}^*$$ là hàm số duy nhất thỏa mãn điều kiện. $$\square$$

**Bài toán 6 (2021 Francophone MO Seniors).** Tìm tất cả các hàm $$f : \mathbb{Z}^+ \to \mathbb{Z}^+$$ thỏa mãn các điều kiện sau:

a) $$n = (f(2n) - f(n))(2 f(n) - f(2n))$$,

b) $$f(m) f(n) - f(m n) = (f(2m) - f(m))(2 f(n) - f(2n)) + (f(2n) - f(n))(2 f(m) - f(2m))$$,

c) $$m - n$$ chia hết $$f(2m) - f(2n)$$ nếu $$m$$ và $$n$$ là hai số nguyên tố lẻ phân biệt.

*Lời giải.* Kí hiệu $$\mathcal{P}$$ là tập các số nguyên tố.

Thay $$n = 1$$ vào điều kiện a), ta có

$$(f(2) - f(1))(2 f(1) - f(2)) = 1 \implies f(1) = 2; \; f(2) = 3.$$

Thay $$n = p$$ là số nguyên tố vào điều kiện a), ta có

$$(f(2p) - f(p))(2 f(p) - f(2p)) = p.$$

Suy ra

$$\begin{cases} f(2p) - f(p) = a \\ 2 f(p) - f(2p) = b \end{cases}$$

với $$a, b \in \mathbb{Z}, \; a b = p$$. Suy ra

$$\begin{cases} f(p) = a + b \\ f(2p) = 2a + b. \end{cases}$$

Mặt khác, ta cần có $$a, b, a + b \in \mathbb{Z}^+$$ và $$a b = p$$, nên $$a, b$$ là hoán vị của $$1$$ và $$p$$. Vậy ta có $$f(p) = p + 1$$ với mọi $$p$$ là số nguyên tố, và

$$\left[\begin{array}{l} f(2p) = p + 2 \\ f(2p) = 2p + 1 \end{array}\right.$$

Ta phân hoạch tập số nguyên tố thành hai phần như sau:

$$\begin{cases} A = \{p \in \mathcal{P} \mid f(2p) = 2p + 1\} \\ B = \{p \in \mathcal{P} \mid f(2p) = p + 2\}. \end{cases}$$

Ta giả sử hai tập $$A$$ và $$B$$ đều có ít nhất 1 phần tử. Do tập $$\mathcal{P}$$ là tập hợp vô hạn, nên khi phân hoạch, ít nhất 1 trong 2 tập $$A$$ và $$B$$ có số phần tử vô hạn. Không mất tính tổng quát, giả sử tập đó là $$A$$.

Xét $$m$$ thuộc tập $$A$$, $$n$$ thuộc $$B$$. Theo điều kiện c), ta có

$$2m + 1 - n - 2 \;\vdots\; m - n,$$

suy ra

$$n - 1 \;\vdots\; m - n, \quad \forall m \in A, \; n \in B. \qquad (11)$$

Do tập $$A$$ là tập vô hạn, nên ta có thể chọn $$m$$ đủ lớn để $$m > 2n - 1$$, như vậy thì $$(11)$$ không thỏa, vô lí. Vậy ta suy ra

$$\left[\begin{array}{l} f(2p) = 2p + 1, \quad \forall p \in \mathcal{P} \\ f(2p) = p + 2, \quad \forall p \in \mathcal{P} \end{array}\right.$$

Mặt khác, ta thay $$n = 4$$ vào điều kiện a), ta tính được $$f(4) = 5$$ hoặc $$f(4) = 4$$.

Nếu $$f(4) = 4$$, thì ta thay $$m = n = 2$$ vào điều kiện b), rõ ràng không đúng. Vậy $$f(4) = 5$$. Hơn nữa, $$4 = 2 \cdot 2$$ và $$2$$ là số nguyên tố, nên ta suy ra được $$f(2p) = 2p + 1$$ với $$p$$ là số nguyên tố.

Ta thay $$m = p, n = q$$ (với $$p, q$$ là 2 số nguyên tố) vào điều kiện b), ta tính được $$f(p q) = p q + 1$$ với mọi $$p, q$$ là số nguyên tố.

Ta sẽ tính tiếp giá trị của $$f(p q r)$$ với $$p, q, r$$ là các số nguyên tố (không nhất thiết phân biệt). Thay $$m = p$$ là số nguyên tố vào điều kiện b), ta có:

$$(p + 1) f(n) - f(n p) = p(2 f(n) - f(2n)) + f(2n) - f(n).$$

Suy ra

$$f(n p) = (p - 1) f(2n) - (p + 2) f(n) \quad \forall n \in \mathbb{N}^*, \; p \in \mathcal{P}. \qquad (12)$$

Thay $$n = p q$$ vào điều kiện a), ta tính được

$$\left[\begin{array}{l} f(2 p q) = p q + 2 \\ f(2 p q) = 2 p q + 1, \end{array}\right.$$

với $$p, q$$ là 2 số nguyên tố. Thay $$m = 2p, n = q$$ vào điều kiện b), ta có

$$(2p + 1)(q + 1) - f(2 p q) = (f(4p) - f(2p)) + (2 f(2p) - f(4p)) q. \qquad (13)$$

Thay $$n = 2p$$ vào điều kiện a), ta có

$$\left[\begin{array}{l} f(4p) = 4p + 1 \\ f(4p) = 2p + 2 \end{array}\right.$$

Nếu $$f(2 p q) = p q + 2$$, thì ta thay $$f(2 p q)$$ và 2 trường hợp của $$f(4p)$$ vào $$(13)$$, ta có:

$$(2p + 1)(q + 1) - p q - 2 = \left[\begin{array}{l} 2p + q \\ 2p q + 1. \end{array}\right.$$

Suy ra

$$\left[\begin{array}{l} p q = 1 \\ (q - 2)(p - 1) = 0 \end{array}\right. \implies q = 2.$$

Tương tự vậy, khi thay $$m = 2q, n = p$$ vào điều kiện b), ta cũng thu được $$p = 2$$. Vậy nếu tồn tại số có dạng $$2 p q$$ ($$p, q$$ là số nguyên tố) thỏa $$f(2 p q) = p q + 2$$, thì $$p = q = 2$$. Tức là $$f(8) = 6$$.

Thay $$n = 8$$ vào điều kiện a), ta có $$f(16)$$ nhận một trong hai giá trị là $$8$$ hoặc $$10$$.

Thay $$m = n = 4$$ vào điều kiện b), ta có $$f(16) = 17$$ (vô lí). Vậy $$f(2 p q) = 2 p q + 1$$ với mọi $$p, q$$ là hai số nguyên tố.

Thay $$n = q r$$ vào $$(12)$$, với $$q, r$$ là hai số nguyên tố, ta tính được $$f(p q r) = p q r + 1$$.

Giả sử ta có

$$f(p_1 p_2 \cdots p_n) = p_1 p_2 \cdots p_n + 1, \quad \forall p_1, p_2, \dots, p_n \in \mathcal{P}, \; n \in \mathbb{N}^*, \; n \le k, \; k \ge 3. \qquad (14)$$

Ta sẽ chứng minh

$$f(p_1 p_2 \cdots p_{k+1}) = p_1 p_2 \cdots p_{k+1} + 1, \quad \forall p_1, p_2, \dots, p_k, p_{k+1} \in \mathcal{P}. \qquad (15)$$

Thật vậy, ta thay $$m = p_1 p_2 \cdots p_{k-1}$$, $$n = p_k p_{k+1}$$ vào điều kiện b), ta áp dụng giả thiết $$(14)$$ vào $$f(p_1 p_2 \cdots p_{k-1})$$, $$f(p_k p_{k+1})$$, $$f(2 p_1 p_2 \cdots p_{k-1})$$, và $$f(2 p_k p_{k+1})$$, ta chứng minh được $$(15)$$ đúng.

Vậy ta có thể kết luận (các số $$p_1, p_2, \dots, p_n$$ không nhất thiết phân biệt):

$$f(p_1 p_2 \cdots p_n) = p_1 p_2 \cdots p_n + 1, \quad \forall p_1, p_2, \dots, p_n \in \mathcal{P}, \; n \in \mathbb{N}^*.$$

Từ đó, ta có $$f(n) = n + 1, \forall n \in \mathbb{N}^*$$. Thử lại ta thấy thỏa mãn. $$\square$$

**Bài toán 7 (Iberoamerican 2022, Day 2, P3).** Tìm tất cả các hàm $$f : \mathbb{Z}^+ \to \mathbb{Z}^+$$ thỏa mãn $$f(a) f(a + b) - a b$$ là số chính phương với mọi số nguyên dương $$a, b$$.

*Lời giải.* Kí hiệu $$P(x, y)$$ là phép thế $$a = x$$ và $$b = y$$ trong $$f(a) f(a + b) - a b$$.

Giả sử tồn tại số nguyên tố $$p$$ sao cho $$p \mid f(x)$$ nhưng $$p \nmid x$$. Khi đó $$\nu_p(f(x)) = 1$$, vì ngược lại từ $$P(x, p)$$, ta lại có

$$\nu_p(f(x) f(x + p) - x p) = 1 \text{ hay } f(x) f(x + p) - x p$$

không là số chính phương. Khi đó, ta chứng minh được

$$\nu_p(f(x + p^2)) = 1 \text{ và } \nu_p(f(x + p)) = 0.$$

Đặt $$m = x + p^2$$ và $$n = x + p$$. Từ $$P(p, m - p)$$, ta được $$f(p) f(m) - p(m - p)$$ là số chính phương, suy ra $$\nu_p(f(p)) = 0$$. Tuy nhiên, từ $$P(p, n - p)$$, ta được $$f(p) f(n) - n(n - p)$$ là số chính phương, suy ra $$\nu_p(f(p)) = 1$$ (Mâu thuẫn).

Như vậy $$p \mid f(x) \implies p \mid x$$. Từ $$P(q, x - q)$$ với $$q$$ là số nguyên tố và $$q \nmid x$$, ta có $$f(q) = q$$.

Từ $$P(a, q - a)$$, ta có

$$q(f(a) - a) + a^2$$

là số chính phương với mọi số nguyên tố $$q$$ đủ lớn.

Chọn $$q \equiv 1 \pmod{a}$$ thì $$f(a)$$ là thặng dư chính phương modulo $$a$$.

Chọn $$q \equiv z \pmod{a}$$ với $$z$$ không là thặng dư chính phương modulo $$a$$ và nguyên tố cùng nhau với $$a$$, khi đó $$a \mid f(a)$$.

Vậy $$f(a) = (k + 1) a$$, từ đó suy ra $$a(a + q k)$$ là số chính phương với mọi số nguyên tố $$q$$.

Từ đây thu được $$k = 0$$. Vậy $$f(a) = a$$ với mọi số nguyên dương $$a$$.

Thử lại thỏa mãn. $$\square$$

**Bài toán 8 (2021 APMO).** Tìm tất cả các hàm $$f : \mathbb{Z} \to \mathbb{Z}$$ thỏa mãn $$f(f(a) - b) + b f(2a)$$ là số chính phương với mọi số nguyên $$a, b$$.

*Lời giải.* Gọi $$P(x, y)$$ là phép thế $$a$$ bởi $$x$$, $$b$$ bởi $$y$$ trong $$f(f(a) - b) + b f(2a)$$.

Từ $$P(0, f(0))$$, ta có $$f(0) + f(0)^2$$ là số chính phương, mà $$f(0)$$ là số nguyên nên $$f(0) = 0$$ hoặc $$f(0) = -1$$.

Giả sử $$f(0) = -1$$. Từ $$P(0; -1 - b)$$, ta có $$f(b) + b + 1$$ là số chính phương.

Do đó $$f(f(a)) + f(a) + 1$$ là số chính phương. Từ $$P(0, a)$$, ta có $$f(f(a))$$ là số chính phương.

Nếu $$f(a)$$ chia 4 dư 1 thì $$f(f(a)) + f(a) + 1$$ chia 4 dư 2 hoặc 3 (không thể là số chính phương). Do đó không tồn tại $$a$$ nguyên để $$f(a)$$ chia 4 dư 1.

Từ $$P(0, 0)$$, ta có $$f(-1)$$ là số chính phương nên $$f(-1)$$ chia hết cho 4. Từ $$P(-1, f(-1))$$, ta có $$f(-1) f(-2) - 1$$ là số chính phương, chia 4 dư 3 (Vô lí).

Như vậy $$f(0) = 0$$.

Từ $$P(0, -a)$$, ta có $$f(a)$$ là số chính phương với mọi số nguyên $$a$$.

- **Trường hợp 1:** Tồn tại số nguyên dương $$c$$ để $$f(c) = 0$$.

Từ $$P(c, -c)$$, ta được $$-c f(2c) \le 0$$ là số chính phương. Suy ra $$f(2c) = 0$$.

Tương tự ta có $$f(2^k c) = 0$$ với $$k$$ là số tự nhiên.

Với mỗi số nguyên $$a_0$$, chọn $$k$$ đủ lớn để $$f(a_0) < 2^k c$$. Từ $$P(a_0, f(a_0) - 2^k c)$$, ta có

$$(f(a_0) - 2^k c) f(2a_0)$$

là số chính phương, suy ra $$f(2a_0) = 0$$.

Vậy $$f(2x) = 0$$ và $$f(2x + 1)$$ là số chính phương bất kì với mọi $$x$$ nguyên.

- **Trường hợp 2:** $$f(x) > 0$$ nếu $$x > 0$$.

Từ $$P(a, f(a) - 2a)$$, ta có

$$(f(a) - 2a + 1) f(2a)$$

là số chính phương. Như vậy với mọi $$a$$ nguyên dương, $$f(a) - 2a + 1$$ là số chính phương.

Với số nguyên tố $$p$$ bất kì, lấy $$k = \frac{p + 1}{2}$$ thì $$f(k)$$ và $$f(k) - p$$ là 2 số chính phương. Dễ dàng tính được $$f(k) = k^2$$. Vì vậy $$f(x) = x^2$$ với vô số số nguyên $$x$$.

Gọi $$A \subset \mathbb{Z}$$ là tập các số nguyên $$x$$ thỏa mãn $$f(x) = x^2$$. Với $$x, y \in A$$, từ $$P(x, x^2 - y)$$, ta có

$$y^2 + (x^2 - y) f(2x) = \left(y - \frac{f(2x)}{2}\right)^2 + x^2 f(2x) - \frac{f(2x)^2}{4}$$

là số chính phương. Cố định $$x$$, cho $$y$$ tiến dần đến $$+\infty$$, suy ra

$$x^2 f(2x) - \frac{f(2x)^2}{4} = 0 \implies f(2x) = 4x^2.$$

Với số nguyên $$a$$ bất kì, từ $$P(x, x^2 - a)$$, ta có

$$f(a) + (x^2 - a) 4x^2 = (2x^2 - a)^2 + f(a) - a^2$$

là số chính phương. Với $$x$$ đủ lớn thì $$f(a) = a^2$$. Vậy $$f(x) = x^2$$ với mọi $$x$$ nguyên. $$\square$$

**Bài toán 9 (China TST 2021, Test 2, Day 2 P4).** Tìm tất cả các hàm $$f : \mathbb{Z}^+ \to \mathbb{Z}^+$$ sao cho với mọi số nguyên dương $$m \ge n$$ ta có

$$f(m \varphi(n^3)) = f(m) \cdot \varphi(n^3). \qquad (16)$$

Trong đó $$\varphi(n)$$ là số các số nguyên dương không vượt quá $$n$$ và nguyên tố cùng nhau với $$n$$.

*Lời giải.* Kí hiệu $$P(a; b)$$ là phép thế $$m = a, n = b$$ trong $$(16)$$.

Ta chứng minh

$$f(m n) = n f(m), \quad \forall m \ge n \qquad (17)$$

bằng quy nạp theo $$n$$.

Hiển nhiên $$(17)$$ đúng với $$n = 1$$. Giả sử $$(17)$$ đúng với $$k = 1, 2, \dots, n - 1$$.

Ta chứng minh $$(17)$$ đúng với $$n$$. Nếu $$n$$ là hợp số, khi đó ta xét số nguyên tố $$p \mid n$$. Ta có

$$f(m n) = f\left(m \frac{n}{p} \cdot p\right) = p f\left(m \frac{n}{p}\right) = p \cdot \frac{n}{p} f(m) = n f(m).$$

Xét $$n = p$$ là số nguyên tố. Từ $$P(m; p)$$ với $$m \ge p$$, ta có

$$f(m \varphi(p^3)) = f(m) \cdot \varphi(p^3).$$

Mà $$\varphi(p^3) = p^2(p - 1)$$, nên ta có

$$f(m p^2 (p - 1)) = f(m) \cdot p^2 (p - 1).$$

Mặt khác

$$f(m p^2 (p - 1)) = (p - 1) f(m p^2).$$

Suy ra

$$f(m p^2) = \frac{f(m p^2 (p - 1))}{p - 1} = \frac{f(m) \cdot p^2 (p - 1)}{p - 1} = f(m) \cdot p^2.$$

Từ $$P(m; p^2)$$ với $$m \ge p^2$$, ta có

$$f(m p) = \frac{f(m p^5)}{p^4} = \frac{f(m p^5 (p - 1))}{p^4 (p - 1)} = \frac{f(m) \cdot p^5 (p - 1)}{p^4 (p - 1)} = f(m) \cdot p.$$

Do đó, với mọi $$m \ge p$$ ta có

$$f(m p) = \frac{f(m p^2)}{p} = \frac{f(m) \cdot p^2}{p} = f(m) \cdot p.$$

Từ đó ta có $$(17)$$ được chứng minh. Xét số nguyên tố $$p \ge 2$$, ta có

$$2 f(p) = f(2p) = p f(2) \implies f(2) \;\vdots\; 2,$$

hay $$f(2) = 2a$$ với $$a \in \mathbb{Z}^+$$.

Trong $$(17)$$ ta cho $$m = 2, n = 2$$, ta có

$$f(2^2) = 2 f(2) = 2^2 a.$$

Bằng quy nạp ta chứng minh được

$$f(2^k) = 2^k a, \quad \forall k \ge 1.$$

Khi đó với $$n \ge 2$$, luôn tồn tại $$k$$ sao cho $$2^{k-1} \le n < 2^k$$. Khi đó

$$f(n) = \frac{f(2^{k-1} n)}{2^{k-1}} = \frac{f(2^k n)}{2^k} = \frac{f(2^k) \cdot n}{2^k} = \frac{2^k a \cdot n}{2^k} = a n.$$

Hơn nữa, ta thấy $$f(1)$$ có thể nhận giá trị bất kì.

Vậy $$f(n) = \begin{cases} b & \text{nếu } n = 1 \\ a n & \text{nếu } n \ge 2 \end{cases}$$, trong đó $$a, b$$ là hai số nguyên dương. $$\square$$

**Bài toán 10 (Canada MO 2021).** Một hàm $$f : \mathbb{N}^* \to \mathbb{N}^*$$ gọi là hàm "đẹp", nếu

$$\gcd(f(f(x)), f(x + y)) = \gcd(x, y) \qquad (18)$$

với mọi $$x, y \in \mathbb{N}^*$$. Tìm tất cả các số nguyên dương $$m$$ sao cho $$f(m) = m$$ với mọi hàm đẹp.

*Lời giải.* Kí hiệu $$P(a, b)$$ là phép thế $$x = a$$ và $$y = b$$ trong $$(18)$$.

Xét $$x$$ là số nguyên dương có ít nhất hai ước nguyên tố phân biệt. Đặt $$x = p^k \cdot q$$ với $$p$$ là số nguyên tố và $$q > 1$$ là số nguyên dương nguyên tố cùng nhau với $$p$$.

Từ $$P(q, x - q)$$, ta có

$$\gcd(f(f(q)), f(x - q + q)) = \gcd(f(f(q)), f(x)) = \gcd(q, x - q) = q.$$

Suy ra $$q \mid f(x)$$. Từ $$P(p^k, x - p^k)$$ ta có

$$\begin{aligned}
\gcd(f(f(p^k)), f(x - p^k + p^k)) &= \gcd(f(f(p^k)), f(x)) \\
&= \gcd(p^k, x - p^k) = p^k.
\end{aligned}$$

Suy ra $$p^k \mid f(x)$$, dẫn đến $$x \mid f(x)$$. Do đó $$f(x) \ge x$$. Nếu $$f(x) > x$$ thì từ $$P(x, f(x) - x)$$ ta có

$$f(f(x)) = \gcd(f(f(x)), f(x + f(x) - x)) = \gcd(x, f(x) - x) = \gcd(x, f(x)).$$

Suy ra

$$f(f(x)) \mid x \implies f(f(x)) \mid f(x).$$

Từ $$P(x, x)$$, ta có

$$\gcd(f(f(x)), f(2x)) = \gcd(x, x) = x.$$

Suy ra $$x \mid f(f(x))$$, do đó $$f(f(x)) = x$$. Vì $$x$$ có ít nhất hai ước nguyên tố phân biệt và $$x \mid f(x)$$, nên $$f(x)$$ cũng có ít nhất hai ước nguyên tố phân biệt. Suy ra

$$f(x) \mid f(f(x)) = x.$$

Do đó, $$f(x) = x$$. Xét $$x$$ có không quá một ước nguyên tố. Khi đó $$x = p^k$$ với $$k \in \mathbb{N}$$ và $$p$$ là số nguyên tố. Xét hàm $$f$$ thỏa mãn

$$f(p^{k+1}) = p^k, \quad f(p^k) = p^{k+1}, \quad f(f(x)) = x \; \forall x \notin \{p^k; p^{k+1}\}.$$

Ta thấy $$f(f(x)) = x \; \forall x \in \mathbb{N}^*$$. Ta chứng minh hàm $$f$$ thỏa bài toán.

- Nếu $$x + y \notin \{p^k; p^{k+1}\}$$, ta có

$$\gcd(f(f(x)), f(x + y)) = \gcd(x; x + y) = \gcd(x, y).$$

- Nếu $$x + y = p^{k+1}$$, ta có

$$\gcd(f(f(x)), f(x + y)) = \gcd(x, p^k) = \gcd(x, p^{k+1} - x) = \gcd(x, y) \text{ (do } x < p^{k+1}\text{)}.$$

- Nếu $$x + y = p^k$$, kết hợp với $$x < p^k$$, ta có

$$\gcd(f(f(x)), f(x + y)) = \gcd(x; p^{k+1}) = \gcd(x; p^k - x) = \gcd(x; y).$$

Vậy $$m$$ có ít nhất hai ước nguyên tố là các giá trị cần tìm. $$\square$$

Để kết thúc bài viết, chúng tôi giới thiệu một số bài toán để bạn đọc tham khảo.

**Bài tập 1 (2020 Caucasus MO).** Tìm tất cả các hàm $$f : \mathbb{N}^* \to \mathbb{N}^*$$ sao cho

$$f(m) + n - m \;\vdots\; f(n)$$

với mọi số nguyên dương $$m, n$$.

**Bài tập 2 (IMO Shortlist 2012, N3).** Cho $$n$$ là số nguyên dương lẻ. Tìm tất cả các hàm $$f : \mathbb{Z} \to \mathbb{Z}$$ thỏa mãn

$$f(x) - f(y) \mid x^n - y^n$$

với mọi $$x, y \in \mathbb{Z}$$.

**Bài tập 3 (Swiss 2020).** Tìm tất cả các hàm $$f : \mathbb{N}^* \to \mathbb{N}^*$$ sao cho với mọi $$m, n \in \mathbb{N}$$, ta có

$$f(m) + f(n) \mid m + n.$$

**Bài tập 4 (Nam Định 2021-2022).** Xét hàm số $$f : \mathbb{N}^* \to \mathbb{N}^*$$ thỏa mãn điều kiện

$$(2a + f(b)) \mid (b^2 + 2 f(a) \cdot f(b)) \text{ với mọi } a, b \in \mathbb{N}^*.$$

1. Chứng minh rằng nếu $$p$$ là số nguyên tố thì $$f(p)$$ có không quá 3 ước nguyên dương.
2. Tìm tất cả các hàm số $$f$$ thỏa mãn điều kiện đã nêu.

**Bài tập 5 (Indonesian MO 2020).** Tìm tất cả các hàm $$f : \mathbb{Z}^+ \to \mathbb{Z}^+$$ thỏa mãn

$$n^2 + f(m) f(n) \;\vdots\; f(n) + m,$$

với mọi số nguyên dương $$m, n$$.

**Bài tập 6 (IMO Shortlist 2016).** Tìm tất cả các hàm $$f : \mathbb{N}^* \to \mathbb{N}^*$$ thỏa mãn với mọi $$m, n \in \mathbb{N}^*$$ ta có

$$0 \ne f(m) + f(n) - m n \mid m f(m) + n f(n).$$

**Bài tập 7 (Japan MO Finals 2021).** Tìm tất cả các hàm $$f : \mathbb{Z}^+ \to \mathbb{Z}^+$$ thỏa mãn

$$n \mid m \iff f(n) \mid f(m) - n$$

với mọi $$m, n \in \mathbb{Z}^+$$.

**Bài tập 8 (CMO 2021).** Tìm tất cả các hàm $$f : \mathbb{Z}^+ \to \mathbb{Z}^+$$ thỏa mãn

$$f(f(x) + y) \mid x + f(y)$$

với mọi $$x, y \in \mathbb{Z}^+$$.

**Bài tập 9 (BMO 2020).** Tìm tất cả các hàm $$f : \mathbb{Z}^+ \to \mathbb{Z}^+$$ sao cho với mọi số nguyên dương $$n$$, ta luôn có

i) $$\sum_{k=1}^{n} f(k)$$ là số chính phương.

ii) $$f(n)$$ chia hết $$n^3$$.

**Bài tập 10 (2024 Japan MO P2).** Tìm tất cả các hàm $$f : \mathbb{Z}_{>0} \to \mathbb{Z}_{>0}$$ sao cho

$$\mathrm{lcm}(m, f(m + f(n))) = \mathrm{lcm}(f(m), f(m) + n)$$

với mọi số nguyên dương $$m$$ và $$n$$.
