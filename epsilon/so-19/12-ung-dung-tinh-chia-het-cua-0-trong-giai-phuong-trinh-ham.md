---
layout: epsilon_article
issue_slug: "so-19"
slug: "12-ung-dung-tinh-chia-het-cua-0-trong-giai-phuong-trinh-ham"
section: "Toán học & Olympic"
title: "Ứng dụng tính chia hết của 0 trong giải phương trình hàm"
author: "Nguyễn Tất Thu"
pages: "91–98"
year: 2021
lang: vi
permalink: /epsilon/so-19/ung-dung-tinh-chia-het-cua-0-trong-giai-phuong-trinh-ham/
---

*Nguyễn Tất Thu*  
*(Trường THPT Chuyên Lương Thế Vinh, Đồng Nai)*

Trong bài viết này, chúng tôi giới thiệu ứng dụng chia hết của số $$0$$ trong việc giải một số bài phương trình hàm liên quan đến chia hết.

Ta biết, với hai số nguyên $$a, b$$ mà $$a \neq 0$$ và $$a \vdots b$$ thì $$\lvert a\rvert \geqslant \lvert b\rvert$$. Do đó, nếu $$a \vdots b$$ mà $$\lvert a\rvert < \lvert b\rvert$$ thì ta có $$a = 0$$. Từ đây, ta suy ra được: *Nếu số nguyên $$a$$ chia hết cho vô hạn số nguyên thì $$a = 0$$*. Tính chất này khá đơn giản, nhưng nó là công cụ khá mạnh khi áp dụng vào các bài toán giải phương trình hàm liên quan đến chia hết.

Ý tưởng của phương pháp này như sau: *Khi ta cần tìm một hàm $$f : \mathbb{Z} \to \mathbb{Z}$$ thỏa mãn tính chất chia hết nào đó và ta dự đoán được đáp số của bài toán là hàm $$g(n)$$, ta tìm cách chứng minh với số nguyên $$n$$ cố định thì $$f(n) - g(n)$$ chia hết cho vô hạn số nguyên.*

Để thực hiện ý tưởng này, ta thường đi xác định giá trị của hàm $$f$$ trên một tập vô hạn nào đó, ta thường chọn là tập các số nguyên tố.

Ta xét các ví dụ sau:

**Ví dụ 1.** *Tìm tất cả các hàm $$f : \mathbb{Z}^+ \to \mathbb{Z}^+$$ sao cho với mọi $$m, n \in \mathbb{N}$$, ta có*

$$f(m) + f(n) \mid m + n. \tag{1}$$

**Lời giải.** Kí hiệu $$P(a, b)$$ là phép thế $$m = a, n = b$$ vào $$(1)$$, khi đó

$$P(1, 1)$$, ta có

$$2f(1) \mid 2 \Rightarrow f(1) = 1.$$

$$P(p - 1, 1)$$ với $$p$$ là số nguyên tố, ta có

$$f(p - 1) + 1 \mid p \Rightarrow f(p - 1) + 1 = p \Rightarrow f(p - 1) = p - 1.$$

$$P(p - 1, p)$$, ta có

$$p - 1 + f(p) \mid 2p - 1. \tag{2}$$

$$P(p, p)$$, ta có

$$2f(p) \mid 2p \Rightarrow f(p) \mid p. \tag{3}$$

Từ $$(2)$$ và $$(3)$$, ta có $$f(p) = p$$. Xét $$n$$ là số nguyên dương bất kì và $$p$$ là số nguyên tố, khi đó

$$f(n) + p = f(n) + f(p) \mid n + p.$$

Suy ra

$$f(n) + p \mid (n + p) - (f(n) + p) = n - f(n), \quad \forall p \text{ nguyên tố}.$$

Điều này dẫn tới $$f(n) = n, \forall n \in \mathbb{Z}^+$$.

Thử lại ta thấy nghiệm hàm này thỏa. Do đó, đây là nghiệm hàm cần tìm. $$\square$$

**Nhận xét.** Trong lời giải trên, ta đi tính giá trị của hàm $$f$$ tại các điểm số nguyên tố. Do $$f(m) + f(n) \mid m + n$$, nên ta chọn $$m, n$$ sao cho $$m + n$$ là số nguyên tố để sử dụng tính chất số nguyên tố chỉ có hai ước nguyên dương là $$1$$ và chính nó. Khi xác định được $$f(p) = p$$ với mọi $$p$$ là số nguyên tố, kết hợp với việc dự đoán được $$f(n) = n$$ là nghiệm hàm của bài toán, ta thay $$m$$ hoặc $$n$$ là số nguyên tố và sử dụng tính chia hết để tạo ra đại lượng $$f(n) - n$$ chia hết cho vô hạn số nguyên. Từ đó, dẫn tới $$f(n) = n$$. Quy trình này được áp dụng tương tự cho các ví dụ tiếp theo.

**Ví dụ 2 (Indonesian MO 2020).** *Tìm tất cả các hàm $$f : \mathbb{Z}^+ \to \mathbb{Z}^+$$ thỏa mãn*

$$n^2 + f(m)f(n) \;\vdots\; f(n) + m, \tag{4}$$

*với mọi số nguyên dương $$m, n$$.*

**Lời giải.** Kí hiệu tương tự như trên, khi đó

$$P(1, 1)$$, ta có

$$f(1) + 1 \mid f(1)^2 + 1 = (f(1) + 1)(f(1) - 1) + 2,$$

suy ra

$$f(1) + 1 \mid 2 \Rightarrow f(1) = 1.$$

$$P(p, p)$$, $$p$$ là số nguyên tố, ta có

$$f(p) + p \mid p^2 + f(p)^2 = (f(p) + p)(f(p) - p) + 2p^2.$$

Suy ra

$$f(p) + p \mid 2p^2 \Rightarrow f(p) \in \{p, p^2 - p, 2p^2 - p\}.$$

$$P(p, 1)$$ ta có

$$1 + f(p) \mid p^2 + f(p) = 1 + f(p) + p^2 - 1 \Rightarrow 1 + f(p) \mid p^2 - 1.$$

Nếu $$f(p) = 2p^2 - p$$ thì $$1 + f(p) = 1 + 2p^2 - p > p^2 - 1$$, suy ra vô lí.

Nếu $$f(p) = p^2 - p$$ thì $$1 + f(p) = p^2 - p + 1 > p^2 - 1, \forall p > 2$$.

Suy ra $$f(p) = p, \forall p > 2$$. Hơn nữa $$f(2) = 2^2 - 2 = 2$$, nên ta có $$f(p) = p, \forall p$$ nguyên tố.

Xét $$m$$ là số nguyên dương bất kì. $$P(p, m)$$, ta có

$$p + m \mid p^2 + pf(m) = p(p + m) + p(f(m) - m) \Rightarrow p + m \mid f(m) - m, \quad \forall p \text{ nguyên tố}.$$

Suy ra $$f(m) - m = 0$$, hay $$f(m) = m, \forall m \in \mathbb{Z}^+$$. Thử lại ta thấy hàm $$f(m) = m$$ thỏa phương trình hàm đã cho.

Vậy $$f(m) = m, \forall m \in \mathbb{Z}^+$$ là nghiệm hàm cần tìm. $$\square$$

**Ví dụ 3 (MO SL 2019, N4).** *Tìm tất cả các hàm $$f : \mathbb{Z}_{>0} \to \mathbb{Z}_{>0}$$ sao cho*

$$a + f(b) \mid a^2 + bf(a), \tag{5}$$

*với mọi số nguyên dương $$a$$ và $$b$$ thỏa $$a + b > C$$ với $$C$$ là một hằng số.*

**Lời giải.** $$P(1, n)$$ ta có

$$1 + f(n) \mid 1 + nf(1).$$

Kí hiệu $$S$$ là tập các số nguyên dương $$n$$ sao cho $$1 + nf(1)$$ là số nguyên tố. Do $$(1, f(1)) = 1$$, nên $$S$$ là tập vô hạn. Khi đó, ta có

$$1 + f(n) = 1 + nf(1) \Rightarrow f(n) = nf(1), \quad \forall n \in S.$$

Với $$a$$ là số nguyên dương cố định, $$P(a, n)$$ với $$n \in S$$ ta có

$$a + f(n) = a + nf(1) \mid a^2 + nf(a),$$

suy ra

$$a + nf(1) \mid f(1)\left(a^2 + nf(a)\right) - f(a)(a + nf(1)) = f(1)a^2 - af(a), \quad \forall n \in S.$$

Suy ra $$f(1)a^2 - af(a) = 0$$, hay $$f(a) = f(1)a$$ với mọi $$a \in \mathbb{Z}^+$$.

**Cách 2:** Với $$b \in \mathbb{Z}^+$$ và $$n$$ là số nguyên dương sao cho $$nb - f(b) > C$$. Khi đó, $$P(nb - f(b), b)$$ ta có

$$nb \mid (nb - f(b))^2 + bf(nb - f(b)) \Rightarrow b \mid f(b)^2.$$

Do đó, $$p \mid f(p)^2$$ hay $$p \mid f(p) \Rightarrow f(p) = k(p) \cdot p$$. Hơn nữa $$P(1, b)$$ với $$b > C$$ ta có

$$1 + f(b) \mid a + bf(1) \Rightarrow f(b) \leqslant bf(1).$$

Suy ra $$k(p) \leqslant f(1)$$ với $$p$$ là số nguyên tố lớn tùy ý. Do đó, tồn tại vô hạn số nguyên tố $$p$$ lớn tùy ý sao cho $$k(p) = k \in \mathbb{Z}^+$$. Đặt $$S = \{p \mid k(p) = k\}$$, ta có $$S$$ là tập vô hạn.

$$P(a, p)$$, $$p \in S$$, $$a \notin S$$ ta có

$$a + kp \mid a^2 + pf(a) - a(a + kp) = p(f(a) - ka).$$

Mà $$(a + kp, p) = 1$$, nên ta có

$$a + kp \mid f(a) - ka, \quad \forall p \in S.$$

Suy ra $$f(a) = ka, \forall a \notin S$$. Từ đó, ta có $$f(a) = ka, \forall a \in \mathbb{Z}^+$$ với $$k$$ là số nguyên dương. $$\square$$

**Ví dụ 4.** *Tìm tất cả các hàm $$f : \mathbb{Z}^+ \to \mathbb{Z}^+$$ thỏa mãn*

$$n! + f(m)! \mid f(n)! + f(m!),$$

*với mọi $$m, n \in \mathbb{Z}^+$$.*

**Lời giải.** Cho $$m = n = 1$$, ta có

$$1 + f(1)! \mid f(1)! + f(1) \Rightarrow 1 + f(1)! \mid f(1) - 1.$$

Mà $$1 + f(1)! > \lvert f(1) - 1\rvert$$, nên $$f(1) = 1$$. Cho $$m = 1$$, ta có

$$n! + 1 \mid f(n)! + 1 \Rightarrow f(n)! \geqslant n! \Rightarrow f(n) \geqslant n.$$

Cho $$(m, n) = (1, p - 1)$$ với $$p$$ là số nguyên tố, ta có

$$p \mid (p - 1)! + 1 \mid f(p - 1)! + 1 \Rightarrow f(p - 1) < p \Rightarrow f(p - 1) = p - 1.$$

Cho $$n = p - 1$$, ta có

$$(p - 1)! + f(m)! \mid (p - 1)! + f(m!),$$

hay

$$(p - 1)! + f(m)! \mid f(m!) - f(m)!$$

với mọi số nguyên tố $$p$$, dẫn tới $$f(m!) = f(m)!$$. Do đó ta có thể viết lại đề bài như sau

$$n! + f(m)! \mid f(m)! + f(n)! \Rightarrow n! + f(m)! \mid f(n)! - n!$$

với mọi số nguyên dương $$m$$. Suy ra $$f(n)! = n! \Rightarrow f(n) = n$$. $$\square$$

**Ví dụ 5 (IMO Shortlist 2016).** *Tìm tất cả các hàm $$f : \mathbb{N}^* \to \mathbb{N}^*$$ thỏa mãn với mọi $$m, n \in \mathbb{N}^*$$ ta có*

$$0 \neq f(m) + f(n) - mn \mid mf(m) + nf(n).$$

**Lời giải.** $$P(1, 1)$$ ta có

$$2f(1) - 1 \mid 2f(1) \Rightarrow 2f(1) - 1 \mid 2f(1) - (2f(1) - 1) = 1 \Rightarrow f(1) = 1.$$

$$P(p, 1)$$ với $$p \geqslant 7$$ là số nguyên tố, ta có $$f(p) + 1 - p \mid pf(p) + 1$$. Suy ra

$$f(p) + 1 - p \mid pf(p) + 1 - p(f(p) + 1 - p) = p^2 - p + 1.$$

Suy ra $$p^2 - p + 1 = k(f(p) + 1 - p)$$. Hơn nữa $$p^2 - p + 1$$ là số lẻ, nên ta có $$k$$ lẻ

- Nếu $$k = 1$$, ta có $$f(p) = p^2$$.
- Nếu $$k > 1$$, ta có $$k \geqslant 3$$, hay

$$f(p) \leqslant \frac{1}{3}(p^2 + 2p - 2).$$

$$P(p, p)$$ với $$p \geqslant 7$$ là số nguyên tố, ta có

$$2f(p) - p^2 \mid 2pf(p).$$

Suy ra

$$2f(p) - p^2 \mid 2pf(p) - p\left(2f(p) - p^2\right) = p^3.$$

Mặt khác, với $$p \geqslant 7$$ ta có

$$-p^2 < 2f(p) - p^2 \leqslant \frac{2}{3}(p^2 + 2p - 2) - p^2 < -p.$$

Mà $$2f(p) - p^2$$ là một ước của $$p^3$$, suy ra vô lí. Do đó, ta có $$f(p) = p^2, \forall p \geqslant 7$$, $$p$$ nguyên tố.

Xét $$n$$ là số nguyên dương bất kì, cho $$m = p$$ ta có

$$f(p) + f(n) - pn \mid pf(p) + nf(n) - n(f(p) + f(n) - pn) = pf(p) - nf(p) + pn^2.$$

Mà $$f(p) = p^2$$, nên

$$p^2 - pn + f(n) \mid p\left(p^2 - pn + n^2\right).$$

Xét $$p$$ là số nguyên tố lớn tùy ý, khi đó $$(f(n), p) = 1$$, nên $$\left(p, p^2 - pn + f(n)\right) = 1$$. Suy ra

$$p^2 - pn + f(n) \mid \left(p^2 - pn + n^2\right) - \left(p^2 - pn + f(n)\right) = n^2 - f(n).$$

Vì $$n^2 - f(n)$$ chia hết cho $$p^2 - pn + f(n)$$ với mọi số nguyên tố $$p$$ lớn tùy ý, nên

$$n^2 - f(n) = 0 \Rightarrow f(n) = n^2.$$

Thử lại ta thấy hàm $$f(n) = n^2$$ thỏa bài toán. $$\square$$

**Ví dụ 6 (Balkan MO 2017).** *Tìm tất cả các hàm $$f : \mathbb{Z}^+ \to \mathbb{Z}^+$$ thỏa mãn*

$$n + f(m) \mid f(n) + nf(m),$$

*với mọi $$m, n \in \mathbb{Z}^+$$.*

**Lời giải.** Từ giả thiết ta có

$$n + f(m) \mid f(n) + nf(m) - n(n + f(m)) = f(n) - n^2, \quad \forall m, n \in \mathbb{Z}^+.$$

$$P(1, 1)$$, ta có

$$1 + f(1) \mid 2f(1) \Rightarrow 1 + f(1) \mid 2f(1) - 2(f(1) + 1) = -2.$$

Suy ra $$f(1) = 1$$. Xét $$p$$ là số nguyên tố, khi đó $$P(p, p)$$ ta có

$$p + f(p) \mid (p + 1)f(p).$$

Nếu $$p \nmid f(p)$$ thì ta có $$(p + f(p), f(p)) = 1$$. Do đó $$p + f(p) \mid p + 1$$, hay $$f(p) = 1$$. Suy ra với mọi số nguyên tố $$p$$ thì hoặc $$f(p) = 1$$, hoặc $$p \mid f(p)$$.

Đặt $$A = \{p \in \mathcal{P} : f(p) = 1\}$$ và $$B = \{p \in \mathcal{P} : p \mid f(p)\}$$. Vì tập các số nguyên tố là vô hạn, nên trong hai tập $$A$$ và $$B$$ có ít nhất một tập có vô hạn phần tử.

- Nếu $$A$$ là tập vô hạn, khi đó với số nguyên dương $$m$$, $$P(p, m)$$ với $$p \in A$$ ta có

$$p + f(m) \mid p^2 - 1 \Rightarrow p + f(m) \mid p^2 - 1 - \left(p^2 - f(m)^2\right) = f(m)^2 - 1, \quad \forall p \in A.$$

Vì $$A$$ là tập vô hạn, nên ta có $$f(m) = 1, \forall m \in \mathbb{Z}^+$$.

- Nếu $$B$$ là tập vô hạn, khi đó với $$n$$ là số nguyên dương, $$P(n, p)$$ với $$p \in B$$ ta có

$$n + f(p) \mid f(n) - n^2.$$

Vì $$p \in B$$, nên $$p \mid f(p)$$ do đó $$f(p)$$ lớn tùy ý. Từ đó ta có $$f(n) - n^2 = 0$$ hay $$f(n) = n^2$$.

Thử lại ta thấy hai hàm $$f(n) = 1$$ và $$f(n) = n^2$$ thỏa bài toán. $$\square$$

**Ví dụ 7 (Canada MO 2008).** *Tìm tất cả các hàm $$f : \mathbb{Z}^+ \to \mathbb{Z}^+$$ thỏa*

$$f(n)^p \equiv n \pmod{f(p)},$$

*với mọi số nguyên dương $$n$$ và mọi số nguyên tố $$p$$.*

**Lời giải.** Cho $$n = p$$, ta có

$$p \equiv 0 \pmod{f(p)},$$

suy ra $$f(p) = p$$ hoặc $$f(p) = 1$$. Đặt $$A = \{p \in \mathcal{P} : f(p) = p\}$$.

- Nếu $$A$$ là tập vô hạn, khi đó ta có

$$n \equiv f(n)^p \equiv f(n) \pmod{p}, \quad \forall p \in A.$$

Suy ra $$f(n) = n$$.

- Nếu $$A = \emptyset$$, khi đó $$f(p) = 1, \forall p \in \mathcal{P}$$. Ta thấy các hàm này thỏa bài toán.

- Nếu $$A \neq \emptyset$$ và $$A$$ hữu hạn. Gọi $$q$$ là phần tử lớn nhất của tập $$A$$. Nếu $$q \geqslant 3$$, thì với mọi số nguyên tố $$p > q$$, ta có

$$p \equiv (f(p))^q \equiv 1 \pmod{q}.$$

Giữa hai số $$q$$ và $$2q$$ luôn tồn tại một số nguyên tố $$p$$ và $$p \equiv 1 \pmod{q}$$. Điều này vô lí. Do đó $$q = 2$$, hay $$A = \{2\}$$. Tức là $$f(2) = 2$$ và $$f(p) = 1$$ với mọi số nguyên tố $$p \geqslant 3$$. Khi đó, ta có

$$n \equiv f(n)^2 \pmod{2},$$

suy ra $$f(n)$$ và $$n$$ cùng tính chẵn lẻ.

Vậy

- $$f(n) = n, \forall n \in \mathbb{Z}^+$$.
- $$f(p) = p, \forall p \in \mathcal{P}$$.
- $$f(2) = 2$$, $$f(p) = 1, \forall p \in \mathcal{P}, p \geqslant 3$$ và $$f(n)$$ với $$n$$ cùng tính chẵn lẻ với $$n$$ là hợp số.

Thử lại ta thấy các nghiệm này đều thỏa mãn yêu cầu bài toán. $$\square$$

**Ví dụ 8 (IMO Shortlist 2012, N3).** *Cho $$n$$ là số nguyên dương lẻ. Tìm tất cả các hàm $$f : \mathbb{Z} \to \mathbb{Z}$$ thỏa mãn*

$$f(x) - f(y) \mid x^n - y^n,$$

*với mọi $$x, y \in \mathbb{Z}$$.*

**Lời giải.** Ta thấy, nếu $$f$$ là hàm thỏa yêu cầu bài toán thì $$f + c$$ cũng thỏa yêu cầu bài toán. Do đó, ta có thể giả sử $$f(0) = 0$$. Xét $$p$$ là một số nguyên tố, $$P(p, 0)$$ ta có

$$f(p) \mid p^n \Rightarrow f(p) = \pm p^d, \quad 0 \leqslant d \leqslant p.$$

Do $$f$$ thỏa bài toán thì $$-f$$ cũng thỏa bài toán, nên ta chỉ xét $$f(p) = p^d$$. Nếu $$d = 0$$ thì $$f$$ là hàm hằng, do đó $$f(x) - f(y) = 0, \forall x, y \in \mathbb{Z}$$. Do đó $$d > 0$$ và $$d$$ lẻ.

Ta viết $$n = md + r, 0 \leqslant r < d$$. Khi đó $$P(p, y)$$ ta có

$$p^d - f(y) \mid p^n - y^n = p^r \cdot p^{md} - y^n = p^r \cdot f(p)^m - y^n.$$

Suy ra

$$p^d - f(y) \mid p^r f(p)^m - y^n - p^r\left(f(p)^m - f(y)^m\right) = p^r f(y)^m - y^n.$$

mà $$d > r$$, nên với số nguyên tố $$p$$ đủ lớn, ta có

$$p^d - f(y) > \left\lvert p^r f(y)^m - y^n\right\rvert \Rightarrow p^r f(y)^m - y^n = 0, \quad \forall y \in \mathbb{Z}.$$

Suy ra $$r = 0$$ và

$$f(y)^m = y^n = \left(y^d\right)^m \Rightarrow f(x) = y^d.$$

Vậy $$f(x) = \pm x^d + c$$ là hàm cần tìm với $$d$$ là ước nguyên dương của $$n$$. $$\square$$

**Ví dụ 9 (BMO 2020).** *Tìm tất cả các hàm $$f : \mathbb{Z}^+ \to \mathbb{Z}^+$$ sao cho với mọi số nguyên dương $$n$$, ta luôn có*

*i) $$\sum_{k=1}^n f(k)$$ là số chính phương.*

*ii) $$f(n)$$ chia hết $$n^3$$.*

**Lời giải.** Ta chứng minh $$f(n) = n^3$$ bằng phương pháp quy nạp. Với $$n = 1$$, ta có

$$f(1) \mid 1^3 = 1 \Rightarrow f(1) = 1.$$

Giả sử $$f(i) = i^3$$ với mọi $$i \in [1, k - 1]$$, $$k \geqslant 2$$. Ta chứng minh $$f(k) = k^3$$. Ta có

$$f(1) + f(2) + \cdots + f(k) = \left(1^3 + \cdots + (k - 1)^3\right) + f(k) = \left(\mathrm{C}_k^2\right)^2 + f(k) = m^2,$$

với $$m > \mathrm{C}_k^2$$ là số nguyên dương. Ta viết $$m = \mathrm{C}_k^2 + \ell$$ với $$\ell \leqslant k$$ là số nguyên dương nào đó. Ta có

$$f(k) = m^2 - \left(\mathrm{C}_k^2\right)^2 = \ell(k(k - 1) + \ell) = \ell(k^2 - k + \ell).$$

Do $$f(k) \mid k^3$$, nên ta có

$$\ell(k^2 - k + \ell) \mid k^3 \ell - k\ell(k^2 - k + \ell) = k^2 \ell - k\ell^2,$$

hay

$$k^2 - k + \ell \mid k^2 - k\ell.$$

Tuy nhiên, ta luôn có

$$k^2 - k + \ell > k^2 - k\ell,$$

nên suy ra $$k^2 - k\ell = 0$$, hay $$l = k$$. Suy ra $$f(k) = k^3$$. Vậy $$f(n) = n^3$$ là hàm cần tìm. $$\square$$

Qua các ví dụ trên, ta thấy việc sử dụng tính chia hết của số $$0$$ giúp chúng ta giải quyết bài toán một cách tự nhiên và đơn giản. Sau đây là một số bài tập cũng được giải quyết theo cách trên.

**Bài 1 (IMO Shortlist 2013, N1).** Tìm tất cả các hàm $$f : \mathbb{Z}^+ \to \mathbb{Z}^+$$ thỏa mãn

$$m^2 + f(n) \mid mf(m) + n, \qquad m, n \in \mathbb{Z}^+.$$

**Bài 2 (APMO 2019).** Tìm tất cả các hàm $$f : \mathbb{Z}^+ \to \mathbb{Z}^+$$ thỏa mãn

$$f(a) + b \mid a^2 + f(a)f(b), \qquad \forall a, b \in \mathbb{Z}^+.$$

**Bài 3 (INMO 2018).** Tìm tất cả các hàm $$f : \mathbb{Z}^+ \to \mathbb{Z}^+$$ thỏa mãn đồng thời

(i) $$f(m \cdot n) = f(m) \cdot f(n)$$.

(ii) $$m + n \mid f(m) + f(n)$$.

Với mọi $$m, n \in \mathbb{Z}^+$$.

**Bài 4.** Cho $$k \in \mathbb{N}^*$$, tìm tất cả các hàm $$f : \mathbb{N}^* \to \mathbb{N}^*$$ sao cho với $$\forall m, n$$ ta có

$$f(m) + f(n) \mid (m + n)^k.$$
