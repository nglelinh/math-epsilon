---
layout: epsilon_article
issue_slug: "so-15"
slug: "10-mot-so-bai-toan-chon-loc-ve-so-hoc-to-hop"
section: "Toán học & Olympic"
title: "Một số bài toán chọn lọc về số học tổ hợp"
author: "Huỳnh Kim Linh"
pages: "76–88"
year: 2019
lang: vi
permalink: /epsilon/so-15/mot-so-bai-toan-chon-loc-ve-so-hoc-to-hop/
---

*Huỳnh Kim Linh (Giáo viên THPT Chuyên Lê Quý Đôn, Khánh Hòa)*

Có thể nói các bài toán số học tổ hợp là những bài toán hay và khó nhất trong Tổ hợp, bởi vì nó là sự kết hợp tinh tế giữa cả hai phân môn. Nó đòi hỏi chúng ta không chỉ khéo léo trong việc sử dụng những suy luận logic mà còn phải hiểu về số học. Những ý tưởng hay được sử dụng thông thường hay bắt nguồn từ: tính chia hết, số chính phương, ước chung lớn nhất ($$\gcd$$) và bội chung nhỏ nhất ($$\operatorname{lcm}$$), các phương trình Diophante và đặc biệt là hệ thặng dư và số nguyên tố.

**Bài toán 1.** *(IMO Shortlist 2001)* Có tồn tại hay không $$100$$ số nguyên dương không lớn hơn $$25000$$ thỏa mãn: tất cả các tổng hai số trong chúng là các số phân biệt, tức là không có bốn số nào trong chúng mà tổng hai số này bằng tổng hai số kia.

*Lời giải.* Câu trả lời là tồn tại. Để chứng minh bài toán, ta xét bổ đề sau:

> **Bổ đề.** Với số nguyên tố $$p$$ lẻ tùy ý, thì tồn tại $$p$$ số nguyên dương phân biệt không lớn hơn $$2p^2$$ thỏa mãn: không có bốn số nào trong chúng mà tổng hai số này bằng tổng hai số kia.

*Chứng minh.* Xét tập các số $$S = \left\{ f(n) = 2pn + (n^2) : n = \overline{0; p-1} \right\}$$, trong đó ký hiệu $$(n^2)$$ là số dư của $$n^2$$ khi chia cho $$p$$.

Suy ra $$\lvert S \rvert = p$$; $$(n^2) \in \{0; 1; 2; \dots; p-1\}$$. Ta chứng minh tập $$S$$ này thỏa mãn bổ đề.

1. Với mọi $$f(n) \in S$$ thì

$$f(n) = 2pn + (n^2) \le 2p(p-1) + (p-1) = 2(p^2 - 1) < 2p^2.$$

2. Xét bốn số $$m; n; a; b$$ thỏa mãn $$f(m) + f(n) = f(a) + f(b)$$, ta có

$$\left[2pm + (m^2)\right] + \left[2pn + (n^2)\right] = \left[2pa + (a^2)\right] + \left[2pb + (b^2)\right]$$

$$\to \left[\frac{2pm + (m^2)}{2p}\right] + \left[\frac{2pn + (n^2)}{2p}\right] = \left[\frac{2pa + (a^2)}{2p}\right] + \left[\frac{2pb + (b^2)}{2p}\right].$$

Mà ta có $$\left[\frac{2px + (x^2)}{2p}\right] = x$$ vì $$0 \le (x^2) \le p-1$$, suy ra

$$m + n = a + b \to m + n \equiv a + b \pmod{p} \quad (1)$$

Từ đó ta được

$$(m^2) + (n^2) = (a^2) + (b^2) \to m^2 + n^2 \equiv a^2 + b^2 \pmod{p} \quad (2)$$

Do $$m; n; a; b \in \{0; 1; \dots; p-1\}$$ nên từ $$(1)$$ và $$(2)$$ ta suy ra $$\{m; n\} = \{a; b\}$$. Điều đó chứng tỏ rằng

$$\forall (m; n) \neq (a; b) \to f(m) + f(n) \neq f(a) + f(b).$$

Vậy tập $$S$$ thỏa mãn bổ đề. $$\square$$

Áp dụng bổ đề với $$p = 101$$, ta sẽ chọn được $$101$$ số nguyên dương nhỏ hơn

$$2 \cdot 101^2 < 25000$$

thỏa mãn giả thiết đã cho của đề bài. Vậy bài toán được chứng minh xong. $$\square$$

---

**Bài toán 2.** *(Vietnam TST 2002)* Cho số nguyên dương $$m$$ có một ước nguyên tố lớn hơn $$\sqrt{2m+1}$$. Hãy tìm số nguyên dương $$M$$ nhỏ nhất sao cho tồn tại một tập hợp gồm hữu hạn số nguyên dương đôi một khác nhau thỏa mãn đồng thời các điều kiện sau:

i) $$m$$ và $$M$$ tương ứng là số nhỏ nhất và số lớn nhất trong $$T$$.

ii) Tích tất cả các số thuộc $$T$$ là một số chính phương.

*Lời giải.* Dễ thấy, nếu gọi $$p$$ là ước nguyên tố lớn hơn $$\sqrt{2m+1}$$ thì $$p$$ là duy nhất và $$p > 3$$. Xét số nguyên dương $$M$$ mà đối với nó tồn tại tập $$T = \{x_1 = m, x_2, \dots, x_k = M\}$$ thỏa mãn các điều kiện của đề bài. Ta sẽ chứng minh rằng $$M \ge m + p$$. Thật vậy,

Vì $$p > \sqrt{2m+1}$$ nên $$p$$ có số mũ là $$1$$ trong phân tích chuẩn của $$m$$. Do đó từ giả thiết tích $$x_1 x_2 \dots x_k$$ là số chính phương suy ra trong các số $$x_2, \dots, x_k$$ phải có ít nhất một số là bội của $$p$$. Vì vậy $$M = x_k \ge m + p$$.

Với $$M = m + p$$, xét tập hợp

$$A = \left\{ m; \frac{m(p+1)}{p}; \frac{(2m+p)(p-1)}{2p}; \frac{(2m+p)(p+1)}{2p}; \frac{(m+p)(p-1)}{p}; m+p \right\}.$$

Dễ thấy rằng tất cả phần tử trong tập hợp này đều nguyên dương và phần tử nhỏ nhất là $$m$$, phần tử lớn nhất là $$m + p$$. Tích tất cả các phần tử thuộc $$A$$ là

$$\frac{m^2(p-1)^2(p+1)^2(m+p)^2(2m+p)^2}{4p^4}$$

là số chính phương. Hơn nữa, nếu trong 4 số

$$\frac{m(p+1)}{p}; \quad \frac{(2m+p)(p-1)}{2p}; \quad \frac{(2m+p)(p+1)}{2p}; \quad \frac{(m+p)(p-1)}{p}$$

có hai số trùng nhau thì khi bỏ chúng đi, tập hợp còn lại vẫn thỏa mãn. Từ đó ta thấy rằng $$M = m + p$$ thỏa mãn đề bài là tồn tại tập hợp $$T$$ tương ứng. Vậy giá trị nhỏ nhất cần tìm của $$M$$ là $$m + p$$.

---

**Bài toán 3.** *(China TST 2012)* Cho số nguyên dương $$n \ge 4$$ và tập hợp $$A; B \subseteq \{1; 2; 3; \dots; n\}$$ thỏa mãn điều kiện: Với mọi $$a \in A; b \in B$$ thì $$ab + 1$$ là số chính phương. Chứng minh rằng $$\min\{\lvert A \rvert; \lvert B \rvert\} \le \log_2 n$$.

*Lời giải.* Trước hết, để chứng minh bài toán, ta sẽ chứng minh bổ đề sau:

> **Bổ đề.** Với hai tập $$A; B$$ thỏa mãn đề bài, nếu $$a, x$$ là hai số nguyên dương thuộc tập $$A$$ và $$a < x$$; còn $$b, y$$ là hai số nguyên dương thuộc tập $$B$$ và $$b < y$$ thì ta luôn có $$xy > 4ab$$.

*Chứng minh.* Ta thấy rằng

$$(x - a)(y - b) > 0$$

$$\to (xy + 1)(ab + 1) > (xb + 1)(ya + 1)$$

$$\to \sqrt{(xy + 1)(ab + 1)} > \sqrt{(xb + 1)(ya + 1)}.$$

Do giả thiết bài toán ta suy ra

$$\sqrt{(xy + 1)(ab + 1)} \ge \sqrt{(xb + 1)(ya + 1)} + 1$$

$$\to (xy + 1)(ab + 1) \ge \left[\sqrt{(xb + 1)(ya + 1)} + 1\right]^2$$

$$\to xy + ab \ge xb + ya + 2\sqrt{(xb + 1)(ya + 1)} + 1$$

$$\to xy + ab > xb + ya + 2\sqrt{xbya} > ab + 0 + 2\sqrt{xyab}$$

$$\to xy > 2\sqrt{xyab} \to xy > 4ab.$$

Bổ đề được chứng minh.

Trở lại bài toán, ta có $$A = \{a_1; a_2; \dots; a_u\}$$; $$B = \{b_1; b_2; \dots; b_v\}$$ với $$a_1 < a_2 < \dots < a_u$$; $$b_1 < b_2 < \dots < b_v$$ và không mất tổng quát ta giả sử $$u \le v$$. Theo giả thiết suy ra $$a_1 b_1 + 1$$ là số chính phương. Nếu $$a_1 b_1 \ge 4$$ thì theo bổ đề ta có $$a_2 b_2 > 4a_1 b_1 \ge 4^2$$. Ngược lại, nếu $$a_1 b_1 < 4 \to a_1 b_1 + 1 = 4$$, khi đó từ ba số $$a_1 b_2 + 1; a_2 b_1 + 1; a_2 b_2 + 1$$ đều là số chính phương lớn hơn $$4$$, đồng thời $$a_2 b_2 + 1$$ là số lớn hơn hẳn hai số $$a_1 b_2 + 1; a_2 b_1 + 1$$ nên $$a_2 b_2 + 1 \ge 16$$. Dấu bằng xảy ra khi

$$a_1 b_1 + 1 = 4; \quad a_2 b_1 + 1 = a_1 b_2 + 1 = 9; \quad a_2 b_2 + 1 = 16$$

$$\to a_1 b_1 = 3; \quad a_2 b_1 = a_1 b_2 = 8; \quad a_2 b_2 = 15.$$

Hệ này vô nghiệm nên dấu bằng không xảy ra, do đó

$$a_2 b_2 + 1 > 16 \to a_2 b_2 + 1 \ge 25 \to a_2 b_2 > 4^2.$$

Như vậy ta luôn có $$a_2 b_2 > 4^2$$. Khi đó, áp dụng bổ đề ta có

$$n^2 \ge a_u b_u > 4 a_{u-1} b_{u-1} > 4^2 a_{u-2} b_{u-2} > \dots > 4^{u-2} a_2 b_2 > 4^u$$

$$\to n > 2^u \to u < \log_2 n.$$

Vậy bài toán được chứng minh.

---

**Bài toán 4.** *(Vietnam TST 2004)* Xét tập hợp $$S$$ gồm $$2004$$ số nguyên dương phân biệt $$a_1, \dots, a_{2004}$$ có tính chất: Nếu với mỗi $$i = 1, 2, 3, \dots, 2004$$, ta ký hiệu $$f(a_i)$$ là số các số thuộc $$S$$ nguyên tố cùng nhau với $$a_i$$ thì $$f(a_i) < 2003$$ và $$f(a_i) = f(a_j)$$ với mọi $$i, j \in \{1, 2, 3, \dots, 2004\}$$. Hãy tìm số nguyên dương $$k$$ nhỏ nhất sao cho trong mỗi $$k$$-tập con của một tập $$S$$ tùy ý có tính chất nêu trên đều tồn tại hai số phân biệt mà ước số chung lớn nhất của chúng khác $$1$$. *($$k$$-tập con là tập con có $$k$$ phần tử).*

*Lời giải.* Xét tập hợp

$$S_0 = \{p_1, p_2, p_3, \dots, p_{1001}, p_{1002}, p_1 p_{1003}, p_2 p_{1004}, \dots, p_{1001} p_{2003}, p_{1002} p_{2004}\}$$

trong đó $$p_1, p_2, p_3, \dots, p_{2004}$$ là các số nguyên tố đôi một khác nhau. Dễ thấy rằng tập hợp này thỏa mãn đề bài. Hơn nữa, trong $$1002$$-tập con $$\{p_1, p_2, p_3, \dots, p_{1002}\}$$ của tập hợp đã cho, không có hai phần tử nào mà ước chung của chúng khác $$1$$. Suy ra $$k \ge 1003$$.

Xét một tập hợp $$S$$ tùy ý thỏa mãn các điều kiện đề bài. Với mỗi $$s \in S$$, ta gọi $$g(s)$$ là số các số không nguyên tố cùng nhau với $$s$$. Từ giả thiết đã cho, ta có $$g(s) \ge 1, \forall s \in S$$ và $$g(s) = g(t)$$ với mọi $$s, t \in S$$ hay $$g(s) = m, \forall s \in S$$ với $$m$$ là một số nguyên dương nào đó.

Xét một $$1003$$-tập con $$T$$ tùy ý của $$S$$. Ta sẽ chứng minh rằng trong $$T$$, luôn tồn tại hai số mà ước chung lớn nhất của chúng lớn hơn $$1$$.

Thật vậy, giả sử ngược lại rằng trong $$T$$, không tồn tại hai số nào mà ước chung lớn nhất của chúng khác $$1$$. Kí hiệu $$A = \{a \in S \mid \exists t \in T, (a, t) \neq 1\}$$, ta có $$A \cap T = \emptyset$$. Từ đó suy ra $$\lvert A \rvert \le 2004 - 1003 = 1001$$. Mặt khác, số số thuộc $$S$$ (kể cả lặp) mà mỗi số đều không nguyên tố cùng nhau với ít nhất một số thuộc $$T$$ là $$1003m$$ và mỗi số có tính lặp tối đa $$m$$ lần nên

$$\lvert A \rvert \ge \frac{1003m}{m} = 1003.$$

Mâu thuẫn này cho ta đpcm. Vậy giá trị nhỏ nhất cần tìm của $$k$$ là $$1003$$.

---

**Bài toán 5.** *(China TST 2007)* Cho $$n$$ là số nguyên dương và tập hợp $$A \subseteq \{1; 2; \dots; n\}$$ thỏa mãn $$\forall a; b \in A : \operatorname{lcm}(a; b) \le n$$. Chứng minh rằng $$\lvert A \rvert \le 1{,}9\sqrt{n} + 5$$.

*Lời giải.* Xét $$a \in \left(\sqrt{n}; \sqrt{2n}\right]$$, ta có

$$\operatorname{lcm}(a; a+1) = a(a+1) > \sqrt{n}\left(\sqrt{n} + 1\right) > n.$$

Do đó, trên $$\left(\sqrt{n}; \sqrt{2n}\right]$$ ta phân hoạch thành cặp hai số liên tiếp thì $$A$$ chỉ chứa không quá một số trong một cặp. Do đó, ta có

$$\left\lvert A \cap \left(\sqrt{n}; \sqrt{2n}\right] \right\rvert \le \frac{1}{2}\left(\sqrt{2n} - \sqrt{n}\right) + 1.$$

Xét $$a \in \left(\sqrt{2n}; \sqrt{3n}\right]$$, ta có

$$\begin{cases} \operatorname{lcm}(a; a+1) = a(a+1) > n \\ \operatorname{lcm}(a+1; a+2) = (a+1)(a+2) > n \\ \operatorname{lcm}(a; a+2) \ge \dfrac{a(a+2)}{2} > \dfrac{\sqrt{2n}\left(\sqrt{2n} + 2\right)}{2} > n \end{cases}$$

Do đó, trên $$\left(\sqrt{2n}; \sqrt{3n}\right]$$, ta phân hoạch thành các bộ ba số liên tiếp thì $$A$$ chỉ chứa không quá một số trong bộ ba số. Do đó, ta có

$$\left\lvert A \cap \left(\sqrt{2n}; \sqrt{3n}\right] \right\rvert \le \frac{1}{3}\left(\sqrt{3n} - \sqrt{2n}\right) + 1.$$

Xét $$a \in \left(\sqrt{3n}; \sqrt{4n}\right]$$, ta phân hoạch thành các bộ bốn số liên tiếp và hoàn toàn tương tự $$A$$ chứa không quá một số trong mỗi bộ bốn số đó, ta có

$$\left\lvert A \cap \left(\sqrt{3n}; \sqrt{4n}\right] \right\rvert \le \frac{1}{4}\left(\sqrt{4n} - \sqrt{3n}\right) + 1.$$

Từ các điều trên, ta suy ra

$$\left\lvert A \cap \left[1; 2\sqrt{n}\right] \right\rvert \le \sqrt{n} + \left[\frac{1}{2}\left(\sqrt{2n} - \sqrt{n}\right) + 1\right] + \left[\frac{1}{3}\left(\sqrt{3n} - \sqrt{2n}\right) + 1\right] + \left[\frac{1}{4}\left(\sqrt{4n} - \sqrt{3n}\right) + 1\right]$$

$$\to \left\lvert A \cap \left[1; 2\sqrt{n}\right] \right\rvert \le \left(1 + \frac{\sqrt{2}}{6} + \frac{\sqrt{3}}{12}\right)\sqrt{n} + 3.$$

Xét trên $$\left(2\sqrt{n}; n\right]$$ ta phân hoạch thành các khoảng $$\left(\frac{n}{k+1}; \frac{n}{k}\right]$$; $$k \in \mathbb{N}^*$$. Khi đó, ta có:

$$a; b \in \left(\frac{n}{k+1}; \frac{n}{k}\right]; \; a < b; \; d = \gcd(a; b)$$

$$\to \operatorname{lcm}(a; b) = \left(\frac{a}{d}\right)\left(\frac{b}{d}\right)d = \frac{ab}{d} \ge \frac{ab}{a-b} = b + \frac{b^2}{a-b} > b + \frac{b^2}{\frac{n}{k} - b}$$

$$\to \operatorname{lcm}(a; b) > \frac{n}{k+1} + \frac{\left(\frac{n}{k+1}\right)^2}{\frac{n}{k} - \frac{n}{k+1}} = n \to \operatorname{lcm}(a; b) > n.$$

Điều đó chứng tỏ rằng trên $$\left(\frac{n}{k+1}; \frac{n}{k}\right]; k \in \mathbb{N}^*$$ chứa nhiều nhất một phần tử của $$A$$. Do đó, với số $$x \in \mathbb{N}^*$$ thỏa mãn $$\frac{n}{x+1} \le 2\sqrt{n} < \frac{n}{x} \to x < \frac{1}{2}\sqrt{n}$$ thì ta có

$$\left\lvert A \cap \left(2\sqrt{n}; n\right] \right\rvert \le \sum_{k=1}^{x} \left\lvert A \cap \left(\frac{n}{k+1}; \frac{n}{k}\right] \right\rvert \le x < \frac{1}{2}\sqrt{n}.$$

Do đó, ta có

$$\lvert A \rvert = \left\lvert A \cap \left[1; 2\sqrt{n}\right] \right\rvert + \left\lvert A \cap \left(2\sqrt{n}; n\right] \right\rvert \le \left(1 + \frac{\sqrt{2}}{6} + \frac{\sqrt{3}}{12}\right)\sqrt{n} + 3 + \frac{1}{2}\sqrt{n}$$

$$\to \lvert A \rvert < 1{,}9\sqrt{n} + 5.$$

Vậy bài toán được chứng minh xong. $$\square$$

Hướng phân hoạch các vùng và sử dụng các tính chất số học khá tự nhiên. Ý tưởng phân hoạch ở đây cần có sự hiểu sâu về số học để có thể chọn được các điểm mút trong từng đoạn.

---

**Bài toán 6.** *(USAMO 2001)* Cho $$S$$ là một tập các số nguyên sao cho:

i) Tồn tại $$a, b \in S$$ với $$\gcd(a, b) = \gcd(a-2, b-2) = 1$$;

ii) Nếu $$x$$ và $$y$$ là hai phần tử của $$S$$ (có thể bằng nhau) thì $$x^2 - y$$ cũng thuộc $$S$$.

Chứng minh rằng $$S$$ là tập tất cả các số nguyên.

*Lời giải.* Ta nói "$$S$$ ổn định tại $$x \mapsto f(x)$$" nếu $$x \in S$$ thì $$f(x) \in S$$. Nếu $$c, d \in S$$, thì theo (ii), tập $$S$$ ổn định tại $$x \mapsto c^2 - x$$ và $$x \mapsto d^2 - x$$, do đó nó ổn định tại

$$x \mapsto c^2 - \left(d^2 - x\right) = x + \left(c^2 - d^2\right).$$

Tương tự ta cũng có $$S$$ ổn định tại $$x \mapsto x + (d^2 - c^2)$$. Do đó $$S$$ ổn định tại $$x \mapsto x + n$$ và $$x \mapsto x - n$$ với mọi $$n$$ là số nguyên có dạng $$c^2 - d^2$$ với $$c, d \in S$$. Khi đó, ta có thể cho $$n = m$$ với $$m = \gcd(c^2 - d^2 : \forall c; d \in S)$$.

Thật vậy, ta đặt $$P = \{c^2 - d^2 : \forall c; d \in S\}$$, khi đó theo một tính chất số học đơn giản (Định lý Bézout / Euler), tồn tại dãy số nguyên $$x_k$$ để $$\sum_{a_k \in P} x_k a_k = m$$. Từ nhận xét trên, ta thấy nếu có $$x \mapsto x \pm n$$; $$x \mapsto x \pm m$$ thì cũng có $$x \mapsto x \pm m \pm n$$. Vì thế ta có

$$x \mapsto x \pm a_k; \; \forall a_k \in P \to x \mapsto x \pm \sum_{a_k \in P} x_k a_k \to x \mapsto x \pm m.$$

Vậy nhận xét trên là đúng.

Ta chứng minh $$m = 1$$. Phản chứng, giả sử $$m \neq 1$$. Gọi $$p$$ là một ước nguyên tố của $$m$$. Khi đó $$c^2 - d^2 \equiv 0 \pmod{p}$$ với mọi $$c, d \in S$$. Nói cách khác, với mỗi $$c, d \in S$$, ta được $$d \equiv c \pmod{p}$$ hoặc $$d \equiv -c \pmod{p}$$. Với $$c \in S$$, theo (ii) ta có $$c^2 - c \in S$$, nên $$c^2 - c \equiv c \pmod{p}$$ hoặc $$c^2 - c \equiv -c \pmod{p}$$. Do đó với mỗi $$c \in S$$, ta có $$c \equiv 0, 2 \pmod{p}$$. $$(*)$$

Từ (i), tồn tại $$a$$ và $$b$$ trong $$S$$ sao cho $$\gcd(a, b) = 1$$, từ đó ta được ít nhất một trong hai số $$a$$ hoặc $$b$$ không thể chia hết cho $$p$$. Điều đó có nghĩa là có một phần tử $$\alpha$$ của $$S$$ mà $$\alpha \not\equiv 0 \pmod{p}$$. Tương tự, theo (i), $$\gcd(a-2, b-2) = 1$$, nên $$p$$ không thể chia hết cả $$a-2$$ và $$b-2$$. Do đó tồn tại một phần tử $$\beta$$ của $$S$$ sao cho $$\beta \not\equiv 2 \pmod{p}$$. Theo $$(*)$$, ta suy ra $$\alpha \equiv 2 \pmod{p}$$ và $$\beta \equiv 0 \pmod{p}$$.

Theo (ii), $$\beta^2 - \alpha \in S$$. Chọn $$c = \beta^2 - \alpha$$, ta được cả $$-2 \equiv 0 \pmod{p}$$ hoặc $$-2 \equiv 2 \pmod{p}$$ đều cho $$p = 2$$. Từ $$(*)$$ ta thấy tất cả các phần tử của $$S$$ chẵn, trái với (i).

Do đó giả thiết trên của chúng ta là sai, chứng tỏ $$m = 1$$ và ta được $$S$$ là tập tất cả số nguyên.

---

**Bài toán 7.** *(Vietnam TST 2014)* Trong mặt phẳng tọa độ vuông góc $$Oxy$$, xét các điểm nguyên có tọa độ thuộc tập hợp sau:

$$T = \{(x; y) : -20 \le x, y \le 20, \, (x; y) \neq (0; 0)\}.$$

Tô màu các điểm thuộc $$T$$ sao cho với mọi điểm có tọa độ $$(x, y) \in T$$ thì có đúng một trong hai điểm $$(x; y)$$ và $$(-x; -y)$$ được tô màu. Với mỗi cách tô như thế, gọi $$N$$ là số các bộ $$(x_1; y_1), (x_2; y_2)$$ mà cả hai điểm này cùng được tô màu và

$$x_1 \equiv 2x_2, \quad y_1 \equiv 2y_2 \pmod{41}.$$

Tìm tất cả các giá trị có thể có của $$N$$.

*Lời giải.* Trước hết, ta chuyển bài toán từ 2 chiều thành 1 chiều.

Ta có $$2^{10} \equiv -1 \pmod{41}$$ nên $$40$$ số nguyên khác $$0$$ có giá trị tuyệt đối không vượt quá $$20$$ có thể chia thành $$2$$ dãy, mỗi dãy có độ dài $$20$$ sao cho nếu số hạng đầu chia $$41$$ dư $$x$$ thì số hạng sau chia $$41$$ dư $$2x$$.

Tô màu các số của dãy sao cho cứ $$2$$ số đối nhau thì có đúng $$1$$ số được tô màu. Ta quan tâm đến số lượng các cặp số liên tiếp cùng được tô màu trong dãy.

Dễ thấy $$2^{20} \equiv 1 \pmod{41}$$ nên nếu thêm số hạng đầu của mỗi dãy vào cuối thì dãy mới gồm $$21$$ số vẫn thỏa mãn tính chất trên nên ta có thể chuyển thành vòng tròn và phát biểu lại bài toán như sau: Cho đa giác đều $$20$$ đỉnh nội tiếp trong một đường tròn sao cho trong $$2$$ điểm đối xứng qua tâm thì có đúng $$1$$ đỉnh được tô màu. Tính số các cặp đỉnh liên tiếp được tô màu có thể có.

Với $$n$$ là số chẵn, gọi $$S_n$$ là tập hợp số các cặp kề nhau cùng được tô màu có thể có của đa giác có $$n$$ đỉnh. Ta sẽ chứng minh bằng quy nạp rằng

$$S_{4n} = \{2k+1 \mid 0 \le k \le n-1\} \quad \text{và} \quad S_{4n-2} = \{2k \mid 0 \le k \le n-1\}.$$

Điều này có thể chứng minh bằng quy nạp như sau:

Với $$n = 2$$ thì dễ thấy nhận xét đúng. Giả sử nhận xét đúng đến $$n \ge 2$$. Xét đa giác có $$4n+2$$ đỉnh. Đa giác này có thể tạo thành bằng cách thêm đỉnh $$A$$ vào giữa hai đỉnh thứ $$2n, 2n+1$$ và thêm đỉnh $$B$$ vào giữa hai đỉnh thứ $$4n, 1$$. Ta xét các trường hợp:

- Nếu đỉnh $$2n, 2n+1$$ đều được tô và $$A$$ không được tô thì tương ứng: đỉnh $$4n, 1$$ không được tô và $$B$$ được tô. Lúc này, số cặp kề nhau cùng được tô giảm đi $$1$$.
- Nếu đỉnh $$2n, 2n+1$$ đều được tô và $$A$$ cũng được tô thì tương ứng: đỉnh $$4n, 1$$ không được tô và $$B$$ không được tô. Số cặp kề nhau tăng lên $$1$$.
- Nếu trong hai đỉnh $$2n, 2n+1$$ có $$1$$ đỉnh được tô và $$A$$ cũng được tô thì tương ứng: trong hai đỉnh $$4n, 1$$ có $$1$$ đỉnh được tô và $$B$$ không được tô. Số cặp kề nhau tăng lên $$1$$.
- Nếu trong hai đỉnh $$2n, 2n+1$$ có $$1$$ đỉnh được tô và $$A$$ không được tô thì tương ứng: trong hai đỉnh $$4n, 1$$ có $$1$$ đỉnh được tô và $$B$$ được tô. Số cặp kề nhau tăng lên $$1$$.

Do đó, $$S_{4n+2} = \{x \pm 1 \mid x \in S_{4n}\}$$ hay $$S_{4n+2} = \{2k \mid 0 \le k \le n\}$$.

Tương tự, ta cũng có $$S_{4n+4} = \{x \pm 1 \mid x \in S_{4n+2}\}$$. Tất nhiên không xảy ra trường hợp $$S_{4n+4}$$ có chứa số $$-1$$ vì để có trường hợp $$0$$ cặp số ở $$4n+2$$, các đỉnh phải được tô xen kẽ và trường hợp giảm đi số bộ không xảy ra, suy ra $$S_{4n+4} = \{2k+1 \mid 0 \le k \le n\}$$.

Rõ ràng trong cách chứng minh trên, ta cũng đã chỉ ra được cách xây dựng các trường hợp để có thể tô màu thỏa mãn được tất cả các giá trị trong tập hợp tương ứng. Nhận xét được chứng minh. Từ đó suy ra $$S_{20} = \{1, 3, 5, 7, 9\}$$.

Do đó, kết quả cho bài toán phụ sẽ là $$2S_{20}$$ với định nghĩa $$2S = S + S = \{a+b \mid a, b \in S\}$$.

Quay trở lại bài toán ban đầu, để chuyển từ $$1$$ thành phần $$x$$ ở trên thành $$2$$ thành phần $$(x, y)$$, ta có thể thực hiện như sau:

Ứng với mỗi vòng tròn chứa các số thuộc dãy $$A$$, ta lấy một vòng tròn mới cũng gồm các số thuộc dãy $$A$$ đặt lên đó sao cho mỗi số thuộc đường tròn cũ khớp với đúng một số thuộc đường tròn mới. Viết các cặp số khớp nhau thành một dãy, dãy đó chính là dãy các tọa độ điểm mà liền sau của $$(x_1, y_1)$$ là $$(2x_1, 2y_1)$$ theo $$\bmod 41$$.

Dễ thấy có tất cả $$20$$ cách ghép như thế (cố định vòng tròn cũ và xoay vòng tròn mới). Tương tự với việc ghép các dãy $$A-B, B-A, B-B$$ nên có tổng cộng là $$80$$ cách ghép tạo thành $$80$$ dãy. Tuy nhiên, ta cũng xét thêm $$4$$ dãy đặc biệt, tương ứng với các điểm nằm trên trục tung và trục hoành. Cụ thể là xét thêm dãy $$C$$ gồm $$20$$ số $$0$$ và xét $$4$$ cách ghép: $$A-C, C-A, B-C, C-B$$.

Do đó, tổng cộng có $$84$$ dãy các tọa độ.

Theo chứng minh ở trên thì ở mỗi dãy, số các cặp có thể có là $$S_{20}$$ vậy nên đáp số của bài toán là $$84S_{20}$$, cũng chính là các số chẵn từ $$1 \cdot 84 = 84$$ đến $$9 \cdot 84 = 756$$.

Một cách tự nhiên khi ta lấy $$x, y$$ thì nghĩ đến việc tìm $$2x, 2y$$ thay vì ngược lại là xét các điểm cùng được tô màu. Từ đó, khi biết các số có thể xoay thành $$1$$ vòng tròn thì sẽ nhận thấy được miền giá trị kia chính là số cạnh và việc đưa thành $$1$$ mô hình như đã nêu sẽ dễ trình bày nhất, mọi thứ đều sáng sủa hơn. Sẽ có ích khi ta phát biểu bài toán tổng quát sau đó làm việc với các tham số nhỏ để tìm ra quy luật. Bài này bản chất không khó, nhưng rất dễ sai nhất là khi kết luận vội vàng thông qua $$1$$ số nhận xét nhỏ. Điểm mấu chốt là việc tách riêng hoành độ, tung độ, mô hình hóa dưới dạng đa giác đều và chú ý đến đồng dư thức $$2^{10} = 1024 \equiv -1 \pmod{41}$$. Bài này khá mới mẻ là dạng tổ hợp đếm có kết hợp số học, tuy phát biểu có phần gượng ép trong việc đặt vào trục tọa độ nhưng lại giúp học sinh dễ tưởng tượng. Việc giải quyết bài toán trong trường hợp $$1$$ chiều mang tính quyết định để xử lý bài toán với nhiều chiều hơn. Chẳng hạn:

> Trong không gian $$Oxyz$$ xét các điểm nguyên có tọa độ thuộc tập hợp: $$T = \{(x, y, z) : -20 \le x, y, z \le 20, \, (x; y; z) \neq (0; 0; 0)\}$$. Tô màu các điểm thuộc $$T$$ sao cho với mọi điểm có tọa độ $$(x; y; z) \in T$$ thì có đúng $$1$$ trong $$2$$ điểm $$(x; y; z)$$ và $$(-x; -y; -z)$$ được tô màu. Với mọi cách tô như thế, gọi $$N$$ là số các bộ $$(x_1; y_1; z_1), (x_2; y_2; z_2)$$ mà cả $$2$$ điểm này cùng được tô màu và các tọa độ của chúng thỏa mãn điều kiện $$x_1 \equiv 2x_2, y_1 \equiv 2y_2, z_1 \equiv 2z_2 \pmod{41}$$. Tìm tất cả các giá trị có thể có của $$N$$.

---

**Bài toán 8.** Xét tập $$S = \{n_a = 101a - 100 \times 2^a \mid a \in \mathbb{N}; \, 0 \le a \le 99\}$$. Chứng minh rằng: Nếu tồn tại $$n_a; n_b; n_c; n_d \in S$$ sao cho $$n_a + n_b \equiv n_c + n_d \pmod{10100}$$ thì $$\{a; b\} = \{c; d\}$$.

*Lời giải.* Do $$\gcd(100; 101) = 1$$ nên ta có $$n_a + n_b \equiv n_c + n_d \pmod{10100}$$ thì suy ra

$$\begin{aligned} n_a + n_b &\equiv n_c + n_d \pmod{100} \\ n_a + n_b &\equiv n_c + n_d \pmod{101} \end{aligned}$$

Theo định nghĩa của tập $$S$$ ta suy ra:

$$\begin{aligned} a + b &\equiv c + d \pmod{100} \\ 2^a + 2^b &\equiv 2^c + 2^d \pmod{101} \quad (1) \end{aligned}$$

Từ $$a + b \equiv c + d \pmod{100}$$ suy ra tồn tại $$k > 0$$ để

$$\left[ \begin{aligned} a + b &= c + d + 100k \\ a + b &= c + d - 100k \end{aligned} \right.$$

Theo định lý Fermat nhỏ thì do $$101$$ là số nguyên tố nên ta có $$2^{100} \equiv 1 \pmod{101}$$. Từ đó, ta được

$$2^a \cdot 2^b = 2^{a+b} \equiv 2^{c+d} = 2^c \cdot 2^d \pmod{101} \quad (2)$$

Từ các điều trên, ta suy ra

$$2^a\left(2^c + 2^d - 2^a\right) \equiv 2^c \cdot 2^d \pmod{101}$$

$$\to \left(2^a - 2^c\right)\left(2^b - 2^d\right) \equiv 0 \pmod{101}.$$

Suy ra, hoặc $$2^a \equiv 2^c \pmod{101}$$ hoặc $$2^b \equiv 2^d \pmod{101}$$ hoặc $$a \equiv c \pmod{100}$$ hoặc $$b \equiv d \pmod{100}$$. Khi đó, dùng $$a + b \equiv c + d \pmod{100}$$, suy ra: $$a \equiv c \pmod{100}$$ và $$b \equiv d \pmod{100}$$ mà theo định nghĩa tập $$S$$ thì ta suy ra: $$\{a; b\} = \{c; d\}$$.

Vậy bài toán được chứng minh. $$\square$$

---

**Bài toán 9.** *(Vietnam TST 2002)* Chứng minh rằng tồn tại số nguyên $$m \ge 2002$$ và $$m$$ số nguyên dương đôi một khác nhau $$a_1, a_2, a_3, \dots, a_{m-1}, a_m$$ sao cho số $$\prod_{i=1}^m a_i^2 - 4\sum_{i=1}^m a_i^2$$ là số chính phương.

*Lời giải.* Với mỗi tập hợp hữu hạn $$T$$, ta xét $$D(T) = \prod_{a \in T} a - \sum_{a \in T} a^2$$. Xét tập hợp $$A_0 = \{1, 2, 4, \dots, 2^k, \dots, 2^{2002}\}$$. Ta thấy rằng $$2^{2002} < 2^{1+2+4+\dots+2002} - 1$$ và $$D(A_0) > 0$$. Xây dựng tập hợp $$A_1 = A_0 \cup \left\{\prod_{a \in A_0} a - 1\right\}$$. Ta có $$\lvert A_1 \rvert = \lvert A_0 \rvert + 1$$ và

$$D(A_1) = \prod_{a \in A_1} a - \sum_{a \in A_1} a^2 = \prod_{a \in A_0} a \left(\prod_{a \in A_0} a - 1\right) - \left(\sum_{a \in A_0} a^2 + \left(\prod_{a \in A_0} a - 1\right)^2\right) = D(A_0) - 1 > 0.$$

Tiếp tục xây dựng các tập hợp $$A_2, A_3, A_4, \dots$$ theo cách tương tự (thêm vào tập hợp liền trước một phần tử là tích của tất cả các phần tử thuộc tập hợp liền trước trừ đi $$1$$). Quá trình xây dựng này có đặc điểm là số phần tử của tập hợp $$A_{i+1}$$ hơn số phần tử của tập hợp $$A_i$$ là $$1$$ đơn vị, đồng thời giá trị $$D(A_{i+1})$$ tương ứng lại giảm đi $$1$$.

Do đó, tồn tại số nguyên dương $$k$$ sao cho $$A_k$$ là một tập hợp trong dãy trên, đồng thời $$\lvert A_k \rvert > 2002$$ và $$D(A_k) = 0$$.

Giả sử $$A_k = \{a_1, a_2, a_3, \dots, a_m\}$$ trong đó $$a_1 < a_2 < a_3 < \dots < a_m$$. Suy ra $$a_m$$ là nghiệm nguyên dương của phương trình

$$f(X) = X^2 - \left(\prod_{i=1}^{m-1} a_i\right) X + \sum_{i=1}^{m-1} a_i^2,$$

tức là biệt thức tương ứng của nó phải là số chính phương. Do đó $$\left(\prod_{i=1}^{m-1} a_i\right)^2 - 4\sum_{i=1}^{m-1} a_i^2$$ là số chính phương. Sự tồn tại của các giá trị $$a_1 < a_2 < a_3 < \dots < a_m$$ này cho ta đpcm.

Đây là phương pháp gen, có nhiều ứng dụng trong toán học, đặc biệt là số học. Khi đọc bài toán này, ta liên tưởng tới nhiều bài toán, và có bài toán sau:

> *(IMC 2013)* Có tồn tại hay không tập $$M$$ gồm vô hạn các số nguyên dương mà với mọi $$a; b \in M; \, a \neq b$$ ta đều có $$a + b$$ là số chính phương?

Mời bạn đọc hãy thử sức với bài toán trên. Tiếp theo, ta xét một tình huống khác.

---

**Bài toán 10.** *(German MO 1996)* Cho một viên đá đang ở vị trí $$(1; 1)$$ trên trục tọa độ Decar và nó được dịch chuyển theo các nguyên tắc sau:

a) Khi ở vị trí $$(a; b)$$ nó có thể dịch chuyển tới vị trí $$(2a; b)$$ hoặc $$(a; 2b)$$.

b) Khi ở vị trí $$(a; b)$$ nó có thể dịch chuyển tới vị trí $$(a-b; b)$$ nếu $$a > b$$ hoặc dịch chuyển tới vị trí $$(a; b-a)$$ nếu $$b > a$$.

Với cặp số nguyên $$(x; y)$$ nào thì hòn đá có thể dịch chuyển tới?

*Lời giải.* Kí hiệu $$\gcd(x; y)$$ là ước chung lớn nhất của $$x$$ và $$y$$. Ta có nhận xét:

- Nếu sử dụng nguyên tắc (a) thì ước chung lớn nhất của hai số mới hoặc bằng hoặc là gấp đôi ước chung lớn nhất của hai số cũ.
- Nếu sử dụng quy tắc (b) thì ước chung lớn nhất của hai số mới vẫn bằng ước chung lớn nhất của hai số cũ.

Giả sử rằng vị trí $$(x; y)$$ là có thể tới được khi bắt đầu từ vị trí $$(a; b)$$ thì do nhận xét trên thì phải tồn tại số tự nhiên $$n$$ nào đó để $$\gcd(x; y) = 2^n \cdot \gcd(a; b)$$. Với bài toán này thì có $$a = b = 1$$ nên $$\gcd(x; y) = 2^n$$. Bây giờ ta chứng minh rằng: Với mọi cặp số $$(x; y)$$ có $$\gcd(x; y) = 2^n$$ thì viên đá có thể dịch chuyển tới sau hữu hạn bước.

Thật vậy, trong tập hợp các vị trí ban đầu có thể tới vị trí $$(x; y)$$, xét vị trí $$(a; b)$$ có $$a + b$$ nhỏ nhất. Nếu $$a$$ hoặc $$b$$ chẵn thì trước đó bắt đầu từ vị trí $$\left(\frac{a}{2}; b\right)$$ hoặc $$\left(a; \frac{b}{2}\right)$$ cũng thỏa mãn và có tổng nhỏ hơn $$a + b$$, điều này trái với giả sử $$a + b$$ nhỏ nhất. Do đó, $$a$$ và $$b$$ cùng là số lẻ.

Nếu $$a > b$$ hoặc $$a < b$$ thì trước đó ta bắt đầu từ vị trí $$\left(\frac{a+b}{2}; b\right)$$ hoặc $$\left(a; \frac{a+b}{2}\right)$$ (dùng nguyên tắc (a) rồi dùng nguyên tắc (b)) cũng thỏa mãn và có tổng nhỏ hơn $$a + b$$, điều này trái với giả sử $$a + b$$ nhỏ nhất. Do đó, ta có $$a = b$$. Theo nhận xét đầu tiên thì ta có

$$\exists m \in \mathbb{N} : 2^n = \gcd(x; y) = 2^m \cdot \gcd(a; b)$$

nhưng do $$a, b$$ lẻ và $$a = b$$ nên

$$a = b = \gcd(a; b) = 1.$$

Điều đó chứng tỏ rằng ta có thể bắt đầu từ vị trí $$(1; 1)$$ đến vị trí $$(x; y)$$. Như vậy, kết luận của bài toán là $$\gcd(x; y) = 2^n$$.

---

**Bài toán 11.** *(Bulgarian Winter Math 2001)* Ivan và Peter cùng tham gia trò chơi như sau: Lần lượt, mỗi người điền một chữ số $$0$$ hoặc $$1$$ lên một hàng theo thứ tự từ trái qua phải cho đến khi được $$2001$$ chữ số thì dừng lại. Luật chơi là: số thu được viết trong hệ cơ số $$2$$ không là tổng của hai số chính phương thì Peter thắng và ngược lại. Giả sử rằng, Peter là người bắt đầu trò chơi. Chứng minh rằng Peter luôn có chiến thuật để thắng Ivan.

*Lời giải.* Nhận xét: Một số trong hệ cơ số $$2$$ nếu biểu diễn được thành các nhóm mà mỗi nhóm gồm chẵn chữ số $$1$$ liên tiếp và chẵn chữ số $$0$$ liên tiếp thì số này không thể viết thành tổng của hai số chính phương. Giả sử nhận xét trên là đúng, ta xây dựng chiến thuật cho Peter như sau:

- Lần đầu tiên, Peter viết số $$0$$.
- Các lần tiếp theo Ivan viết số nào thì Peter viết số đó.

Ngoại trừ một trường hợp đặc biệt, đó là các số từ vị trí $$1$$ đến $$1996$$ gồm toàn các chữ số $$0$$ (khi đó còn $$5$$ chữ số) và lượt viết của $$5$$ chữ số cuối này là Peter (lượt $$1997, 1999, 2001$$), còn Ivan (lượt $$1998, 2000$$). Trong trường hợp này, chiến thuật Peter thay đổi như sau:

- Lượt $$1997$$, Peter viết số $$1$$.
- Lượt $$1998$$, nếu Ivan viết số $$0$$ thì lượt $$1999$$ và lượt $$2001$$, Peter đều viết số $$1$$.
- Lượt $$1998$$, nếu Ivan viết số $$1$$ thì lượt $$1999$$, Peter viết số $$1$$; lượt $$2000$$ Ivan viết số nào thì lượt $$2001$$ Peter viết lại số ở lượt $$2000$$.

Như vậy số thu được sẽ nằm ở hai trường hợp:

1. Trường hợp thường, ta thấy số thu được là số thỏa mãn nhận xét nên hiển nhiên số thu được không thể viết thành tổng của hai số chính phương. Lưu ý rằng chữ số $$0$$ đầu tiên của Peter không làm ảnh hưởng tới nhận xét vì nó không mang giá trị khi biểu diễn trong hệ cơ số $$2$$.
2. Trường hợp đặc biệt, kiểm tra trực tiếp, số thu được sẽ thuộc tập hợp $$X = \{21; 23\} \cup \{24; 27\}$$. Dễ thấy rằng, mỗi phần tử thuộc $$X$$ không viết được thành tổng của hai số chính phương.

Như vậy, cả hai trường hợp đều suy ra: Peter là người thắng cuộc. Vấn đề còn lại của bài toán là chứng minh nhận xét.

Do số thu được có viết thành các nhóm chẵn chữ số $$1$$ liên tiếp và chẵn chữ số $$0$$ liên tiếp nên ta có thể viết số thu được thành tổng của các số dạng $$1100\dots 00_2 = 3 \cdot 4^k$$ (có $$2k$$ chữ số $$0$$). Do đó, số thu được sẽ có dạng $$T = (4n + 3) \cdot 4^m$$. Bây giờ, việc còn lại là ta chứng minh $$T = x^2 + y^2$$ không có nghiệm nguyên.

Phản chứng, phương trình $$T = x^2 + y^2$$ có nghiệm nguyên. Do $$T = (4n + 3) \cdot 4^m$$ nên $$T$$ có ước nguyên tố $$p \equiv 3 \pmod{4}$$ với số mũ lẻ. Đến đây, dùng định lý Fermat nhỏ trong số học là suy ra điều vô lý. Vậy bài toán được chứng minh xong. $$\square$$

---

**Bài toán 12.** *(Bulgarian MO 2003)* Một tập $$C$$ các số nguyên dương được gọi là *tập tốt* nếu với mỗi số nguyên dương $$k$$, tồn tại $$a; b \in C; \, a \neq b$$ sao cho $$a + k$$ và $$b + k$$ không nguyên tố cùng nhau. Chứng minh rằng: nếu tổng tất cả các phần tử trong $$C$$ bằng $$2003$$ thì tồn tại $$c \in C$$ sao cho $$C \setminus \{c\}$$ cũng là tập tốt.

*Lời giải.* Gọi $$p_1; p_2; \dots; p_n$$ là tất cả các ước nguyên tố khác nhau của tập

$$\{\lvert a - b \rvert : a, b \in C; \, a \neq b\}.$$

Giả sử rằng, với mọi $$p_i$$ tồn tại số nguyên $$\alpha_i$$ sao cho $$c \equiv \alpha_i \pmod{p_i}$$ với nhiều nhất một số $$c \in C$$ $$(*)$$. Theo định lý thặng dư Trung Hoa, tồn tại số nguyên $$k$$ để

$$k \equiv p_i - \alpha_i \pmod{p_i} \quad \forall i = \overline{1; n}.$$

Khi đó, do $$C$$ là tập tốt nên tồn tại số $$j$$ sao cho $$a + k$$ và $$b + k$$ cùng chia hết cho $$p_j$$, suy ra: $$a \equiv b \equiv \alpha_j \pmod{p_j}$$. Điều này mâu thuẫn với $$(*)$$.

Do $$(*)$$ là sai nên ta suy ra tồn tại số nguyên tố $$p \in \{p_1; p_2; \dots; p_n\}$$ sao cho với mọi số nguyên $$r$$, đều tồn tại ít nhất hai phần tử $$a_r; b_r$$ khác nhau trong $$C$$ để $$a_r \equiv b_r \equiv r \pmod{p}$$. Giả sử rằng, với mỗi $$r$$ thì có đúng $$2$$ phần tử $$a_r; b_r$$ khác nhau trong $$C$$ để $$a_r \equiv b_r \equiv r \pmod{p}$$. Khi đó, ta có tổng tất cả các phần tử trong $$C$$ là

$$pk + 2(0 + 1 + 2 + \dots + p - 1) = p(k + p - 1); \quad k \ge 0.$$

Điều này mâu thuẫn với giả thiết tổng tất cả các phần tử trong $$C$$ bằng $$2003$$ là số nguyên tố. Như vậy, tồn tại số $$r_0$$ để có ít nhất ba phần tử phân biệt

$$a_{r_0}; b_{r_0}; c_{r_0} \in C : a_{r_0} \equiv b_{r_0} \equiv c_{r_0} \equiv r_0 \pmod{p}.$$

Như vậy, ta có thể bỏ đi phần tử $$c_{r_0} \in C$$ để thu được tập $$C'$$ là tập tốt. Vậy bài toán được giải quyết hoàn toàn. $$\square$$

---

Để kết thúc vấn đề, tác giả muốn gửi gắm bạn đọc một lời khuyên nhỏ: Dù bạn là người thông minh và có nhiều sáng tạo khi giải toán, thì việc tìm tòi và suy ngẫm những vấn đề mới phải luôn được thực hiện. Khi đó, kiến thức của bạn không chỉ sâu mà còn rộng!

Dưới đây là một bài toán bắt nguồn từ một bài thi British MO năm 1997 và nó lại xuất hiện trên một tờ báo "Mathematical Excalibur" năm 2012. Giả sử rằng, nếu như bạn không biết định lý giới thiệu trong bài toán, liệu bạn có lời giải khác?

**Bài toán 13.** Cho tập $$S = \left\{\frac{1}{r} : r = 1; 2; 3; \dots\right\}$$. Chứng minh rằng với mọi số nguyên dương $$k \ge 3$$, tồn tại trong $$S$$ một bộ gồm $$k$$ phần tử là $$k$$ số hạng liên tiếp của một cấp số cộng, đồng thời không thể tìm thêm một phần tử nào khác để cùng với $$k$$ phần tử này tạo thành $$(k+1)$$ số hạng liên tiếp của một cấp số cộng.

*Lời giải.* Trước tiên, muốn giải quyết được bài toán này, bạn cần phải biết tới một định lý rất nổi tiếng trong số học, đó là định lý Dirichlet. Bạn đừng nhầm, nó khác với nguyên lý Dirichlet trong tổ hợp, nó được phát biểu đơn giản như sau:

> **Định lý Dirichlet.** Cho $$a; b \in \mathbb{Z}; \, \gcd(a; b) = 1; \, a > 0$$ thì trong tập $$\{an + b : n \in \mathbb{N}\}$$ chứa vô hạn các số nguyên tố.

Áp dụng vào bài toán: ta có với mỗi số nguyên dương $$k$$ bất kì thì tồn tại số tự nhiên $$n$$ để $$kn + 1$$ là số nguyên tố. Đặt $$a_1 = \frac{1}{(kn)!}; \, d = \frac{n}{(kn)!}$$. Khi đó, với $$i = \overline{2; k}$$ ta xét $$a_i = a_1 + (i-1)d$$. Kiểm tra ta thấy

$$\forall i = \overline{1; k} \to a_i = \frac{1 + (i-1)n}{(kn)!} \in S.$$

Đồng thời, muốn có cấp số cộng có $$(k+1)$$ số hạng liên tiếp thì

$$a_{k+1} = \frac{kn+1}{(kn)!} \notin S \quad (\text{do } (kn+1) \in \mathbb{P}).$$

Như vậy, bài toán được chứng minh. $$\square$$
