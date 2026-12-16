---
layout: epsilon_article
issue_slug: "so-03"
slug: "09-cuc-tri-tap-hop"
section: "Tổ hợp & Giải tích"
title: "Cực trị tập hợp"
author: "Trần Minh Hiền"
pages: "123–174"
year: 2015
lang: vi
permalink: /epsilon/so-03/cuc-tri-tap-hop/
---

*Trần Minh Hiền (Trường THPT Chuyên Quang Trung, Bình Phước)*

## 1. Một số định lý quan trọng

**Định nghĩa 1.1.** Cho $$\mathcal{F}$$ là một họ các tập hợp con của một tập $$n$$ phần tử $$X$$. Khi đó $$\mathcal{F}$$ được gọi là **họ giao** nếu với mọi $$A, B \in \mathcal{F}$$ ta có $$A \cap B \ne \emptyset$$.

**Định lý 1.2.** Cho $$\mathcal{F}$$ là một họ giao của một tập $$n$$ phần tử $$X$$. Khi đó $$\lvert\mathcal{F}\rvert \le 2^{n-1}$$.

**Chứng minh.** Lấy một tập con $$A \subseteq X$$. Khi đó với mỗi cặp tập con $$(A, X \setminus A)$$ của $$X$$, thì nhiều nhất là một trong hai tập $$A$$ hoặc $$X \setminus A$$ thuộc vào $$\mathcal{F}$$ (vì nếu cả hai tập $$A, X \setminus A$$ đều thuộc vào $$\mathcal{F}$$ thì do $$A \cap (X \setminus A) = \emptyset$$ mâu thuẫn với $$\mathcal{F}$$ là một họ giao các tập con của $$X$$). Vì $$X$$ có $$2^n$$ tập con, và mỗi cặp tập con $$(A, X \setminus A)$$ có nhiều nhất một tập thuộc $$\mathcal{F}$$. Do đó

$$\lvert\mathcal{F}\rvert \le \frac{1}{2} \cdot 2^n = 2^{n-1}. \qquad \square$$

**Định lý 1.3 (Định lý Erdős–Ko–Rado).** Một họ $$\mathcal{F}$$ các $$k$$-tập (một tập hợp có $$k$$ phần tử gọi là $$k$$-tập) của một tập $$n$$ phần tử $$X$$ ($$k \le \frac{n}{2}$$). Khi đó

$$\lvert\mathcal{F}\rvert \le \binom{n-1}{k-1}.$$

**Chứng minh.**

1. Với $$n, k$$ là các số nguyên dương với $$n \ge 2k$$. Một $$k$$-cung là một tập $$\{i, i+1, \dots, i+k-1\}$$, với các số nguyên lấy theo modulo $$n$$. Một cách hình dung cho một $$k$$-cung như là $$k$$ đoạn cung tròn liên tiếp, nối hai điểm $$i$$ và $$i+k \pmod{n}$$ trên đường tròn. Ta nói hai cung $$A$$ và $$A'$$ giao nhau nếu chúng có chung nhau một đoạn cung tròn ($$k$$-cung và hai cung giao nhau được minh họa bởi hình dưới đây).

![Minh họa 3-cung và hai cung giao nhau trên đường tròn](/public/epsilon/so-03/figures/fig9-1.svg)

2. Một họ $$\{A_1, A_2, \dots, A_t\}$$ các $$k$$-cung giao nhau đôi một của $$[n]$$ thì $$t \le k$$. Thật vậy, mỗi điểm $$i$$ (điểm gắn cho một cung tròn) là điểm kết thúc của hai cung: một cung nhận $$i$$ là điểm đầu tiên và một cung nhận $$i$$ là điểm cuối cùng.

![Hai k-cung rời nhau trên đường tròn](/public/epsilon/so-03/figures/fig9-2.svg)

Do hai cung này không giao nhau, dẫn đến **nhiều nhất một trong hai cung này thuộc vào họ $$\mathcal{F}$$**. Xét một cung $$A_1$$ cho trước. Vì các cung còn lại đều phải giao với $$A_1$$ một đoạn cung chung. Do đó các cung còn lại phải nhận một trong các điểm trong của cung $$A_1$$, là các điểm $$i_1, i_2, \dots, i_{k-1}$$, là điểm kết thúc. Vì mỗi điểm kết thúc có không quá một $$k$$-cung thuộc $$\mathcal{F}$$, nên có $$k - 1$$ điểm kết thúc sẽ có không quá $$k - 1$$ $$k$$-cung thuộc $$\mathcal{F}$$, cộng với cung $$A_1$$ thì có không quá $$k$$ $$k$$-cung thuộc tập $$\mathcal{F}$$.

![Cung A_1 với các điểm trong i_1, ..., i_{k-1}](/public/epsilon/so-03/figures/fig9-3.svg)

3. Bây giờ xét **một** hoán vị của $$[n]$$ có dạng $$(a_1, a_2, \dots, a_n)$$. Ta đánh dấu các đoạn cung tròn bởi các số $$a_i$$ như hình vẽ ban đầu. Mỗi một tập của $$\mathcal{F}$$ xem như là một $$k$$-cung **của hoán vị này**. Theo kết quả trên, thì với một hoán vị này ta có $$\le k$$ các $$k$$-cung.
   - Lấy tổng hết tất cả các hoán vị $$[n]$$ trên đường tròn, có $$(n - 1)!$$ hoán vị, thì ta thấy có nhiều nhất là $$k(n - 1)!$$ các tập như thế này.
   - Tuy nhiên, khi sắp xếp trên đường tròn và trong cách đếm trên, tập $$A_1$$ được đếm làm nhiều lần (vì sắp xếp trên đường tròn, thì tập $$A_1$$ hay bất kỳ tập nào lấy để làm thứ tự là giống nhau). Vì trong nhiều lần hoán vị của $$(n-1)!$$, sẽ tạo ra những hoán vị khác nhau, nhưng phần tử của $$A_1$$ vẫn như vậy. Do đó có $$k!$$ cách sắp xếp các phần tử của $$A_1$$ và $$(n - k)!$$ cách sắp xếp các phần tử bù của tập $$A_1$$. Do đó

$$\lvert\mathcal{F}\rvert k!(n - k)! \le k(n - 1)! \implies \lvert\mathcal{F}\rvert \le \frac{k(n - 1)!}{k!(n - k)!} = \binom{n-1}{k-1}. \qquad \square$$

**Định lý 1.4 (Bollobás).** Cho $$A_1, A_2, \dots, A_m$$ và $$B_1, B_2, \dots, B_m$$ là các tập con của $$S = [n]$$. Đặt $$a_i = \lvert A_i\rvert$$ và $$b_i = \lvert B_i\rvert$$ với mọi $$i = 1, 2, \dots, m$$. Giả sử $$A_i \cap B_j = \emptyset$$ khi và chỉ khi $$i = j$$. Khi đó

$$\sum_{i=1}^{m} \binom{a_i + b_i}{a_i}^{-1} \le 1.$$

**Chứng minh.**

1. Với mỗi hoán vị trong số $$n!$$ hoán vị các phần tử của $$S$$, ta nói một hoán vị $$\pi$$ là **chứa $$B$$ sau $$A$$** nếu tất cả các phần tử của $$A$$ đều *đứng trước* các phần tử của $$B$$ trong $$\pi$$.
2. Với một hoán vị $$\pi$$ có tính chất chứa $$B_i$$ sau $$A_i$$, mà cũng có thêm tính chất chứa $$B_j$$ sau $$A_j$$, khi đó $$A_i \cap B_j = \emptyset$$ (nếu $$A_i$$ đứng trước $$B_j$$, minh họa hình dưới)

![Minh họa chứng minh định lý Bollobás](/public/epsilon/so-03/figures/fig9-4.svg)

hoặc $$A_j \cap B_i = \emptyset$$ (khi $$A_i$$ kết thúc sau $$B_j$$). Nhưng điều này mâu thuẫn với giả thiết $$A_i \cap B_j = \emptyset$$ khi và chỉ khi $$i = j$$. Do đó, với mỗi hoán vị $$\pi$$, tồn tại **nhiều nhất một** chỉ số $$i$$ để $$\pi$$ chứa $$B_i$$ sau $$A_i$$.
3. Ngược lại, với mỗi $$i \in \{1, 2, \dots, m\}$$, ta đếm số hoán vị mà $$A_i$$ đứng trước $$B_i$$.
   - Chọn $$a_i + b_i$$ vị trí để sắp xếp cho $$A_i$$ và $$B_i$$, ta có $$\binom{n}{a_i + b_i}$$ cách.
   - Đặt $$a_i$$ phần tử của $$A_i$$ vào $$a_i$$ vị trí đầu tiên trong $$a_i + b_i$$ vị trí vừa chọn có $$a_i!$$ cách, sau đó sắp xếp $$b_i$$ các phần tử của $$B_i$$ vào các vị trí còn lại có $$b_i!$$ cách. Vậy có $$a_i! \cdot b_i!$$ cách sắp xếp $$A_i$$ trước $$B_i$$.
   - Sắp xếp $$n - a_i - b_i$$ phần tử còn lại của $$S$$ vào $$n - a_i - b_i$$ vị trí còn lại có $$(n - a_i - b_i)!$$ cách.

Vậy ta có

$$\binom{n}{a_i + b_i} \cdot a_i! \cdot b_i! \cdot (n - a_i - b_i)! = \frac{n!}{\binom{a_i + b_i}{a_i}}.$$

4. Lấy tổng số tất cả các chỉ số $$i = 1, 2, \dots, m$$ ta có

$$\sum_{i=1}^{m} \frac{n!}{\binom{a_i + b_i}{a_i}} \le n! \implies \sum_{i=1}^{m} \binom{a_i + b_i}{a_i}^{-1} \le 1.$$

Định lý được chứng minh. $$\square$$

**Định nghĩa 1.5.** Cho $$S$$ là một tập hợp hữu hạn. Một họ các tập con $$A_1, A_2, \dots, A_n$$ của $$S$$ được gọi là một **xích** nếu

$$A_i \subset A_{i+1} \quad \text{và} \quad \lvert A_{i+1}\rvert = \lvert A_i\rvert + 1 \qquad \forall i = 1, 2, \dots, n - 1.$$

Do đó một **xích trong một poset** là một tập hợp $$\{x_1, x_2, \dots, x_k\}$$ thỏa mãn $$x_1 \le x_2 \le \dots \le x_k$$.

**Định nghĩa 1.6.** Cho $$P$$ là một tập hợp hữu hạn. Một họ các tập con $$A_1, A_2, \dots, A_n$$ của $$S$$ được gọi là một **phản xích** nếu

$$A_i \not\subset A_j, \quad \forall i \ne j.$$

Khi đó một **phản xích** trong 1 poset chính là một tập các phần tử $$y_1, y_2, \dots, y_k$$ mà $$y_i, y_j$$ không thể so sánh theo quan hệ của poset với mọi $$i \ne j$$.

**Định lý 1.7 (Bất đẳng thức LYM — Lubell, Yamamoto, Meshalkin).** Cho $$\mathcal{F}$$ là một **phản xích** trong $$[n]$$ (ta dùng ký hiệu $$[n]$$ thay cho $$\{1, 2, \dots, n\}$$). Khi đó ta có bất đẳng thức

$$\sum_{A \in \mathcal{F}} \binom{n}{\lvert A\rvert}^{-1} \le 1.$$

**Chứng minh.**

1. Gọi $$\mathcal{C}$$ là tập hợp tất cả các **xích** $$C$$, mỗi xích $$C$$ gồm $$n$$ tập hợp, mỗi tập hợp là một tập con của $$[n]$$ và đây là *xích chứa nhiều phần tử nhất*, $$C_1 \subset C_2 \subset \dots \subset C_n$$, $$\lvert C_i\rvert = i, \forall i = 1, 2, \dots, n$$. Hỏi $$\mathcal{C}$$ có bao nhiêu phần tử? (mỗi phần tử thuộc $$\mathcal{C}$$ là một xích độ dài $$n$$). Xét một xích $$C \in \mathcal{C}$$ thì:
   - Có $$n$$ cách chọn cho tập $$C_1$$. Thật vậy, vì $$\lvert C_1\rvert = 1$$ nên $$C_1 \in \{\{1\}, \{2\}, \dots, \{n\}\}$$.
   - Với mỗi cách chọn tập $$C_1$$, có $$n - 1$$ cách chọn tập $$C_2$$. Thật vậy, minh họa cho $$C_1 = \{3\}$$, khi đó $$C_2 \in \{\{3, 1\}, \{3, 2\}, \{3, 4\}, \dots, \{3, n\}\}$$.
   - Cứ tiếp tục như vậy, ta có $$n - 2$$ cách chọn tập $$C_3$$, $$n - 3$$ cách chọn tập $$C_4$$, $$\dots$$ và cuối cùng là 1 cách chọn tập $$C_n$$ vì $$C_n = [n]$$.

Vậy $$\mathcal{C}$$ có $$n!$$ phần tử.
2. Một tập $$A \subset [n]$$ có thể vừa thuộc vào xích $$C$$, vừa thuộc vào đối xích $$\mathcal{F}$$. Do đó ta đi đếm số cặp $$N$$ gồm các bộ $$(A, C)$$ với $$C \in \mathcal{C}$$ và $$A$$ là một tập hợp vừa thuộc xích $$C$$ vừa thuộc đối xích $$\mathcal{F}$$.
   - Với mỗi $$C \in \mathcal{C}$$, có nhiều nhất một tập $$A$$ mà $$A \in C$$ và $$A \in \mathcal{F}$$. Thật vậy, giả sử có hai tập $$A_1, A_2$$ vừa thuộc vào $$C$$, vừa thuộc vào $$\mathcal{F}$$. Vì $$A_1, A_2$$ thuộc xích $$C$$ nên hoặc $$A_1 \subset A_2$$ hoặc $$A_2 \subset A_1$$, nhưng khi đó thì $$A_1, A_2$$ không thể thuộc vào $$\mathcal{F}$$ được, vì các tập con của $$\mathcal{F}$$ không có tập nào là tập con của tập khác. Vậy $$\lvert N\rvert \le n!$$.
   - Với mỗi tập $$A \in \mathcal{F}$$ mà $$\lvert A\rvert = k$$. Khi đó có $$k!$$ cách chọn các tập $$A_1, A_2, \dots, A_{k-1}$$ (cách đếm giống hệt ý 1) mà

$$A_1 \subset A_2 \subset \dots \subset A_{k-1} \subset A, \qquad \lvert A_i\rvert = i, \forall i = 1, 2, \dots, k - 1$$

và có $$(n - k)!$$ cách chọn các tập $$A_{k+1}, \dots, A_n$$ mà

$$A \subset A_{k+1} \subset \dots \subset A_n, \qquad \lvert A_j\rvert = j, \forall j = k + 1, k + 2, \dots, n.$$

Suy ra mỗi $$A \in \mathcal{F}$$ ta có $$k!(n - k)! = \lvert A\rvert! \cdot (n - \lvert A\rvert)!$$ cách chọn xích $$C$$ chứa $$A$$. Do đó

$$\lvert N\rvert = \sum_{A \in \mathcal{F}} \lvert A\rvert! (n - \lvert A\rvert)!.$$

Từ hai cách đếm trên, ta có

$$\sum_{A \in \mathcal{F}} \lvert A\rvert!(n - \lvert A\rvert)! \le n! \implies \sum_{A \in \mathcal{F}} \frac{\lvert A\rvert!(n - \lvert A\rvert)!}{n!} \le 1,$$

đây chính là điều phải chứng minh. $$\square$$

**Nhận xét 1.** Bất đẳng thức LYM có thể dễ dàng suy ra từ định lý Bollobás (định lý 1.4) bằng cách đặt $$\mathcal{F} = \{A_1, A_2, \dots, A_m\}$$ và đặt $$B_i = [n] \setminus A_i$$. Khi đó điều kiện $$A_i \cap B_i = \emptyset$$ thỏa mãn và điều kiện $$A_i \cap B_j \ne \emptyset$$ trở thành $$A_i \not\subseteq A_j$$, tức là điều kiện của một phản xích. Chú ý là $$b_i = n - a_i$$. Đến đây thì

$$\sum_{i=1}^{m} \binom{n}{a_i}^{-1} = \sum_{i=1}^{m} \binom{a_i + b_i}{a_i}^{-1} \le 1.$$

**Định nghĩa 1.8.** Một họ $$\mathcal{F}$$ các tập con của tập $$n$$ phần tử $$X$$ được gọi là **không so sánh được** nếu $$A, B$$ là hai phần tử bất kỳ của $$\mathcal{F}$$ thì $$A \not\subseteq B$$.

**Định lý 1.9 (Định lý Sperner).** Cho $$\mathcal{F}$$ là một họ không so sánh được các tập con của tập $$n$$ phần tử $$X$$. Khi đó

$$\lvert\mathcal{F}\rvert \le C_n^{\lfloor \frac{n}{2} \rfloor}.$$

**Chứng minh.** Theo tính chất của nhị thức Newton thì hệ số trong khai triển $$(1 + x)^n$$ thỏa tính chất

$$\binom{n}{0} < \binom{n}{1} < \binom{n}{2} < \dots < \binom{n}{\lfloor \frac{n-1}{2} \rfloor} \le \binom{n}{\lfloor \frac{n}{2} \rfloor}.$$

Áp dụng vào ta có $$\binom{n}{k_j} \le \binom{n}{\lfloor \frac{n}{2} \rfloor}$$. Thay vào bất đẳng thức LYM ta có đánh giá

$$m \cdot \frac{1}{\binom{n}{\lfloor \frac{n}{2} \rfloor}} \le \sum_{j=1}^{m} \frac{1}{\binom{n}{k_j}} \le 1.$$

Từ đây ta có điều phải chứng minh. Dấu bằng xảy ra khi $$\mathcal{F}$$ chứa tất cả các tập con gồm có $$\lfloor \frac{n}{2} \rfloor$$ phần tử của tập $$X$$. $$\square$$

**Hệ quả 1.10 (Bất đẳng thức Lubell).** Cho $$\mathcal{F}$$ là một họ không so sánh được các tập con của tập $$n$$ phần tử $$X$$. Gọi $$a_k$$ là số các $$k$$-tập con thuộc $$\mathcal{F}$$. Khi đó

$$\sum_{k=0}^{n} \frac{a_k}{C_n^k} \le 1.$$

---

## 2. Một số phương pháp giải toán cực trị tập hợp

### 2.1. Khoảng cách Hamming – chặn Plotkin

Cho $$n$$ là số nguyên dương, ký hiệu

$$\{0, 1\}^n = \{x_1 x_2 \dots x_n \mid x_i \in \{0, 1\}, i = 1, 2, \dots, n\}$$

là tập tất cả các xâu nhị phân độ dài $$n$$.

**Định nghĩa 2.1.** Cho hai xâu nhị phân $$x = x_1 \dots x_n$$ và $$y = y_1 \dots y_n$$. Khi đó khoảng cách giữa hai xâu $$x$$ và $$y$$:

$$d(x, y) = \text{số vị trí } i \text{ mà } x_i \ne y_i.$$

Khoảng cách này gọi là khoảng cách Hamming thỏa tất cả các điều kiện:
- $$d(x, x) = 0, \forall x \in \{0, 1\}^n$$;
- $$d(x, y) > 0, \forall x \ne y \in \{0, 1\}^n$$;
- $$d(x, y) = d(y, x), \forall x, y \in \{0, 1\}^n$$;
- $$d(x, z) \le d(x, y) + d(y, z), \forall x, y, z \in \{0, 1\}^n$$.

**Định nghĩa 2.2.** Cho $$d$$ là số nguyên dương. Gọi $$C$$ là tập hợp tất cả các xâu nhị phân trong $$\{0, 1\}^n$$ sao cho

$$d(x, y) \ge d, \quad \forall x \ne y \in C.$$

**Định lý 2.3 (PLOTKIN).** Cho $$n, d$$ là các số nguyên dương. Đặt $$M = \lvert C\rvert$$. Khi đó:

1. Nếu $$d$$ chẵn, $$2d > n$$ thì

$$M \le 2 \left\lfloor \frac{d}{2d - n} \right\rfloor.$$

2. Nếu $$d$$ lẻ, $$2d + 1 > n$$ thì

$$M \le 2 \left\lfloor \frac{d + 1}{2d + 1 - n} \right\rfloor.$$

Để chứng minh định lý, ta sử dụng một số nhận xét sau:

**Bổ đề 2.4.** Giả sử $$N, M$$ là các số nguyên dương và $$0 \le N \le M$$ thì

$$N(M - N) \le \begin{cases} \frac{M^2}{4} & \text{nếu } M \text{ chẵn} \\ \frac{M^2 - 1}{4} & \text{nếu } M \text{ lẻ.} \end{cases}$$

**Bổ đề 2.5.** Nếu $$x \in \mathbb{R}$$ thì $$\lfloor 2x\rfloor \le 2\lfloor x\rfloor + 1$$.

**Bổ đề 2.6.** Cho $$v, w$$ là các xâu nhị phân $$\in \{0, 1\}^n$$. Khi đó $$d(v, w)$$ bằng với số số 1 xuất hiện trong $$v + w$$ (cộng theo modulo 2).

**Chứng minh.** Bằng việc kiểm tra tất cả các khả năng của $$v_i$$ và $$w_i$$, ta thấy

$$(v + w)_i = \begin{cases} 0 & \text{nếu } v_i = w_i \\ 1 & \text{nếu } v_i \ne w_i. \end{cases}$$

Do đó

$$d(v, w) = \lvert\{i \mid v_i \ne w_i\}\rvert = \lvert\{i \mid (v + w)_i = 1\}\rvert. \qquad \square$$

**Chứng minh định lý Plotkin với $$d$$ chẵn.** Ta viết ma trận $$A$$ cỡ $$\binom{M}{2} \times n$$, với mỗi dòng là một phần tử $$u + v$$, với $$u, v \in C$$. Ta **đếm số lần xuất hiện số 1 trong ma trận trên**.

1. Ta đếm số lần xuất hiện số 1 trong mỗi cột. Xét một cột $$j$$. Lấy một dòng tùy ý, giả sử dòng đó là xâu nhị phân của $$v + w$$, khi đó số 1 xuất hiện ở cột $$j$$ nếu và chỉ nếu $$v$$ và $$w$$ có một số 1 ở vị trí $$j$$, xâu còn lại có số 0 ở vị trí $$j$$. Gọi $$N$$ là số xâu ký tự trong $$C$$ có số 1 ở vị trí $$j$$, khi đó số cách chọn cặp $$v, w$$ sao cho $$v + w$$ có số 1 ở vị trí $$j$$ là $$N(M - N)$$. Khi đó số số 1 xuất hiện trong cột thứ $$j$$ là

$$N(M - N) \le \begin{cases} \frac{M^2}{4} & \text{nếu } M \text{ chẵn} \\ \frac{M^2 - 1}{4} & \text{nếu } M \text{ lẻ.} \end{cases}$$

Điều này đúng cho mọi $$j = 1, 2, \dots, n$$. Do đó số số 1 xuất hiện trong ma trận $$A$$ là

$$\le \begin{cases} n \frac{M^2}{4} & \text{nếu } M \text{ chẵn} \\ n \frac{M^2 - 1}{4} & \text{nếu } M \text{ lẻ.} \end{cases}$$

2. Ta đếm số lần xuất hiện số 1 trong mỗi dòng. Với một dòng chứa $$v + w$$, ta đã biết số số 1 trong dòng đó là $$d(v, w)$$. Mà theo giả thiết thì $$d(v, w) \ge d$$. Do đó có ít nhất $$d$$ số 1 trong mỗi dòng. Do đó số các số 1 trong $$A$$ ít nhất là

$$\binom{M}{2} \cdot d.$$

Từ đây ta thấy:
1. Nếu $$M$$ chẵn. Khi đó kết hợp hai kết quả trên thì

$$\binom{M}{2} d \le n \cdot \frac{M^2}{4} \implies \frac{dM^2}{2} - \frac{dM}{2} \le n \cdot \frac{M^2}{4} \implies (2d - n)M^2 \le 2dM.$$

Theo giả thiết thì $$2d - n$$ và $$M$$ đều là các số nguyên dương, nên

$$M \le \frac{2d}{2d - n}.$$

Lại vì $$M$$ là số nguyên dương nên

$$M \le \left\lfloor \frac{2d}{2d - n} \right\rfloor \le 2\left\lfloor \frac{d}{2d - n} \right\rfloor + 1;$$

mà $$M$$ chẵn, và $$2\left\lfloor \frac{d}{2d - n} \right\rfloor + 1$$ lẻ nên

$$M \le 2\left\lfloor \frac{d}{2d - n} \right\rfloor.$$

2. Nếu $$M$$ lẻ, thì

$$d \cdot \binom{M}{2} \le n \frac{M^2 - 1}{4} \implies d \cdot \frac{M}{2} \le n \frac{M + 1}{4}.$$

Do đó $$(2d - n)M \le n$$ nên

$$M \le \frac{n}{2d - n} = \frac{2d}{2d - n} - 1.$$

Do $$M$$ là số nguyên, ta được

$$M \le \left\lfloor \frac{2d}{2d - n} - 1 \right\rfloor = \left\lfloor \frac{2d}{2d - n} \right\rfloor - 1 \le 2\left\lfloor \frac{d}{2d - n} \right\rfloor + 1 - 1 = 2\left\lfloor \frac{d}{2d - n} \right\rfloor,$$

tức chúng ta đã có được chặn Plotkin cho $$d$$ chẵn. $$\square$$

**Ví dụ 2.7 (Vĩnh Phúc 2012).** Có 7 em học sinh tham gia vào $$m$$ nhóm hoạt động ngoại khóa, mỗi học sinh có thể tham gia nhiều nhóm hoạt động. Biết rằng với hai nhóm tùy ý thì có ít nhất 4 học sinh chỉ tham gia vào một trong hai nhóm đó. Tìm giá trị lớn nhất có thể có của $$m$$.

**Chứng minh.** Gọi bảy học sinh là $$a_1, a_2, \dots, a_7$$ và đặt $$X$$ là tập hợp các học sinh. Ta biểu diễn mỗi nhóm là một xâu nhị phân $$x_1 x_2 \dots x_7$$, trong đó $$x_i = 1$$ nếu nhóm đó chứa $$a_i$$ và $$x_i = 0$$ nếu nhóm đó không chứa $$a_i$$. Xét hai nhóm $$A, B$$ tùy ý trong số $$m$$ nhóm, khi đó có ít nhất 4 học sinh, giả sử là $$a_1, a_2, a_3, a_4$$. Gọi hai xâu biểu diễn cho $$A, B$$ là $$v, w$$.
- Nếu $$\{a_1, a_2, a_3, a_4\} \subseteq A$$ thì $$a_i \notin B, \forall i = 1, 2, 3, 4$$. Khi đó $$d(v, w) \ge 4$$.
- Nếu $$a_1 \in A$$, $$\{a_2, a_3, a_4\} \subseteq B$$. Khi đó $$d(v, w) \ge 4$$.

![Minh họa hai xâu nhị phân có khoảng cách Hamming ít nhất 4](/public/epsilon/so-03/figures/fig9-5.svg)

Xét tất cả các trường hợp tương tự, ta luôn có $$d(v, w) \ge 4$$ với mọi $$v, w$$. Vậy $$d = 4, n = 7$$. Khi đó theo định lý 2.3 (Plotkin) thì

$$m \le 2\left\lfloor \frac{4}{2 \cdot 4 - 7} \right\rfloor = 8.$$

Khi đó $$m \le 8$$. Với $$m = 8$$ ta có một cách xây dựng các nhóm là (với $$a, b, c, d, e, f, g$$ là 7 học sinh):

- $$A_1 = \{a, b, c\}$$
- $$A_2 = \{a, d, e\}$$
- $$A_3 = \{a, f, g\}$$
- $$A_4 = \{b, d, f\}$$
- $$A_5 = \{b, e, g\}$$
- $$A_6 = \{c, d, g\}$$ (hoặc $$\{c, d, f\}$$)
- $$A_7 = \{c, e, f\}$$
- $$A_8 = \{a, b, c, d, e, f, g\}$$ $$\square$$

**Ví dụ 2.8 (China TST 1994).** Cho $$A_1, A_2, \dots, A_k$$ là các tập con của $$X = \{1, 2, \dots, 10\}$$ sao cho

$$\begin{cases} \lvert A_i\rvert = 5, & \forall i = 1, 2, \dots, k \\ \lvert A_i \cap A_j\rvert \le 2, & \forall 1 \le i < j \le k. \end{cases}$$

Tìm giá trị lớn nhất có thể có của $$k$$.

**Chứng minh.** Ta coi mỗi tập con $$A_t$$ là một xâu nhị phân dạng $$x_1 \dots x_{10}$$, trong đó $$x_i = 1$$ nếu $$i \in A_t$$ và $$x_i = 0$$ nếu $$i \notin A_t$$. Do $$\lvert A_i \cap A_j\rvert \le 2, \forall 1 \le i < j \le k$$ nên suy ra $$d(x, y) \ge 6$$.

![Minh họa hai xâu nhị phân độ dài 10 có khoảng cách Hamming 6](/public/epsilon/so-03/figures/fig9-6.svg)

(Giả sử xâu $$v$$ biểu diễn cho $$A_i$$, xâu $$w$$ biểu diễn cho $$A_j$$. Nếu $$\lvert A_i \cap A_j\rvert = 2$$ thì hai xâu $$v, w$$ chỉ có đúng **hai số 1 trùng nhau vị trí**. Như hình trên minh họa cho hai số 1 ngoài cùng bên trái. Đối với xâu $$v$$ còn 3 số 1, tương ứng 3 vị trí đó của xâu $$w$$ phải là số 0 và ngược lại đối với xâu $$w$$ còn 3 số 1, tương ứng 3 vị trí đó của xâu $$v$$ phải là số 0. Trong trường hợp này là $$d(v, w) = 6$$. Nếu $$\lvert A_i \cap A_j\rvert = 1$$ hay $$A_i \cap A_j = \emptyset$$ thì rõ ràng $$d(v, w) > 6$$.) Theo định lý 2.3 thì

$$k \le 2\left\lfloor \frac{6}{2 \cdot 6 - 10} \right\rfloor = 6.$$

Vậy $$k$$ lớn nhất bằng 6, và dưới đây là một cách xây dựng các tập:

- $$A_1 = \{1, 2, 3, 4, 5\}$$
- $$A_2 = \{2, 3, 6, 7, 8\}$$
- $$A_3 = \{3, 4, 8, 9, 10\}$$
- $$A_4 = \{4, 5, 6, 7, 9\}$$
- $$A_5 = \{1, 5, 6, 8, 10\}$$
- $$A_6 = \{1, 2, 7, 9, 10\}$$

Cách xây dựng 6 tập hợp trên không phải là duy nhất. Dưới đây cũng là 6 tập hợp thỏa mãn:

- $$A_1 = \{1, 2, 3, 4, 5\}$$
- $$A_2 = \{1, 2, 6, 7, 8\}$$
- $$A_3 = \{1, 3, 6, 9, 10\}$$
- $$A_4 = \{2, 4, 7, 9, 10\}$$
- $$A_5 = \{3, 5, 7, 8, 9\}$$
- $$A_6 = \{4, 5, 6, 8, 10\}$$ $$\square$$

**Ví dụ 2.9 (PTNK 2012).** Cho số nguyên dương $$n$$ và tập hợp $$X = \{1, 2, 3, \dots, 4n\}$$. Hai tập con $$A, B$$ của $$X$$ được gọi là không giống nhau nếu

$$\lvert A \triangle B\rvert \ge 2n + 1,$$

với $$A \triangle B = (A \setminus B) \cup (B \setminus A)$$. Xét $$m$$ tập hợp $$A_1, A_2, \dots, A_m$$ là các tập con đôi một không giống nhau của $$X$$. Chứng minh rằng

$$m \le \frac{4(n + 1)}{3}.$$

**Chứng minh.** Ta đồng nhất mỗi tập $$A_t$$ là một xâu nhị phân độ dài $$4n$$: $$x_1 x_2 \dots x_{4n}$$ với $$x_i = 1$$ nếu $$i \in A_t$$ và $$x_i = 0$$ nếu $$i \notin A_t$$. Xét hai tập $$A_i, A_j$$ tùy ý trong $$m$$ tập, gọi $$v, w$$ là hai xâu nhị phân biểu diễn của chúng. Do $$\lvert A \triangle B\rvert \ge 2n + 1$$ nên $$d(v, w) \ge 2n + 1$$. Từ đó suy ra $$d = 2n + 1$$. Do $$2d = 4n + 2 > 4n$$, nên theo định lý 2.3 thì

$$m \le 2\left\lfloor \frac{2n + 1 + 1}{4n + 2 + 1 - 4n} \right\rfloor = 2\left\lfloor \frac{2n + 2}{3} \right\rfloor \le \frac{4(n + 1)}{3}. \qquad \square$$

**Ví dụ 2.10 (Inspired IMO 1998).** Trong một cuộc thi có $$n$$ thí sinh và $$p$$ giám khảo, ở đó $$n, p$$ là các số nguyên dương, $$p > 2$$. Mỗi giám khảo đánh giá từng thí sinh và cho kết luận thí sinh đó đỗ hay trượt. Giả sử $$k$$ là số thỏa mãn điều kiện: với hai giám khảo tùy ý, số thí sinh mà họ cho kết quả giống nhau nhiều nhất là $$k$$. Chứng minh rằng

$$\frac{k}{n} \ge \frac{p - 2}{2(p - 1)}.$$

**Chứng minh.** Giả sử $$n$$ thí sinh là $$S_1, S_2, \dots, S_n$$. Mỗi giám khảo cho tương ứng với một xâu nhị phân độ dài $$n$$: $$x_1 x_2 \dots x_n$$ với $$x_i = 1$$ nếu thí sinh $$S_i$$ đỗ và $$x_i = 0$$ nếu thí sinh $$S_i$$ rớt. Theo điều kiện bài toán thì $$d = n - k$$. Xét hai trường hợp:

1. Nếu $$2(n - k) \le n$$ thì

$$\frac{k}{n} \ge \frac{1}{2} > \frac{p - 2}{2(p - 1)}.$$

2. Nếu $$2(n - k) > n$$, xét hai khả năng xảy ra:
   - Nếu $$n - k$$ chẵn, theo định lý 2.3 thì

$$p \le 2\left\lfloor \frac{n - k}{2(n - k) - n} \right\rfloor \le \frac{2(n - k)}{2(n - k) - n} = \frac{2(n - k)}{n - 2k}.$$

Do đó $$p(n - 2k) \le 2n - 2k \implies \frac{k}{n} \ge \frac{p - 2}{2(p - 1)}$$.
   - Nếu $$n - k$$ lẻ, theo định lý 2.3 thì

$$p \le 2\left\lfloor \frac{n - k + 1}{2(n - k) + 1 - n} \right\rfloor \le \frac{2(n - k + 1)}{n - 2k + 1}.$$

Do đó $$p(n - 2k + 1) \le 2n - 2k + 2 \implies \frac{k}{n} \ge \frac{p - 2}{2(p - 1)} \cdot \frac{n + 1}{n} > \frac{p - 2}{2(p - 1)}$$.

Bài toán được chứng minh hoàn toàn. $$\square$$

---

### 2.2. Sử dụng nguyên lý tổ hợp

**Ví dụ 2.11.** Gọi $$A$$ là tập tất cả các số tự nhiên lẻ không chia hết cho 5 và nhỏ hơn 30. Tìm số $$k$$ nhỏ nhất sao cho mỗi tập con của $$A$$ gồm $$k$$ phần tử đều tồn tại hai số chia hết cho nhau.

**Giải.** Ta có

$$A = \{1, 3, 7, 9, 11, 13, 17, 19, 21, 23, 27, 29\}, \qquad \lvert A\rvert = 12.$$

Xét tập

$$B = \{9, 11, 13, 17, 19, 21, 23, 29\}.$$

Khi đó hai phần tử bất kì thuộc $$B$$ thì không chia hết cho nhau. Từ đó ta suy ra được $$k \ge 9$$. Ta chứng minh $$k = 9$$ thỏa đề bài. Xét $$S$$ là một tập con bất kì của $$A$$ và $$\lvert S\rvert = 9$$. Xét ba cặp $$\{21, 7\}, \{27, 9\}, \{1, 11\}$$ ta thấy mỗi cặp là bội của nhau. Nếu trong 3 cặp trên có ít nhất một cặp thuộc $$S$$ thì bài toán được giải quyết. Giả sử trong ba cặp trên không có cặp nào cùng thuộc $$S$$, do $$\lvert S\rvert = 9$$ nên $$S$$ phải chứa một số trong mỗi cặp và chứa 6 số còn lại. Từ đó suy ra trong $$S$$ phải có cặp $$\{3, 9\}$$ hoặc $$\{3, 27\}$$ và mỗi cặp này là bội của nhau. Hay nói cách khác trong $$S$$ luôn tồn tại hai số chia hết cho nhau. Vậy $$\min k = 9$$.

**Nhận xét 2.** Mấu chốt trong bài toán trên là chúng ta phát hiện ra tập $$B$$ để từ đó ta khẳng định được $$k \ge 9$$ và dự đoán $$\min k = 9$$. Để tìm tập $$B$$, ta liệt kê hết các số trong $$A$$ mà không có hai số nào là bội của nhau. Với bài toán này, việc tìm ra tập $$B$$ khá đơn giản.

**Ví dụ 2.12 (KMO 1990).** Cho $$n$$ tập hợp $$A_1, A_2, \dots, A_n$$ thỏa mãn

$$\begin{cases} \lvert A_i\rvert = 30, & \forall i = 1, 2, \dots, n \\ \lvert A_i \cap A_j\rvert = 1, & \forall i \ne j \\ A_1 \cap A_2 \cap \dots \cap A_n = \emptyset. \end{cases}$$

Chứng minh $$n < 872$$.

**Chứng minh.**

1. Giả sử $$n \ge 872$$. Xét tập hợp $$A_1$$, $$\lvert A_1\rvert = 30$$. Do $$\lvert A_i \cap A_1\rvert = 1, \forall i = 2, 3, \dots, n$$ nên theo nguyên lý Dirichlet, tồn tại phần tử $$a \in A_1$$ thuộc vào ít nhất là

$$\left\lfloor \frac{n - 1}{30} \right\rfloor + 1 \ge \left\lfloor \frac{871}{30} \right\rfloor + 1 = 30$$

tập hợp. Không mất tính tổng quát, gọi các tập hợp đó là $$A_2, A_3, \dots, A_{31}$$.
2. Vì $$A_1 \cap A_2 \cap \dots \cap A_n = \emptyset$$, nên tồn tại một tập $$B$$ trong số các tập $$A_{32}, \dots, A_n$$ không chứa phần tử $$a$$.
3. Xét 31 tập hợp $$A_2, A_3, \dots, A_{31}$$ và $$B$$ với $$a \in A_j, \forall j = 2, 3, \dots, 31$$ và $$a \notin B$$.
   - Vì $$\lvert A_j \cap B\rvert = 1, \forall j = 2, 3, \dots, 31$$, các tập $$A_j$$ đều chứa $$a$$, còn $$B$$ không chứa $$a$$, nên nếu đặt $$\{x_j\} = A_j \cap B$$ thì $$x_j \in B$$ (với 30 phần tử của $$B$$: $$x_2, \dots, x_{31}$$? Thực ra $$B$$ có 30 phần tử mà có 30 tập $$A_2, \dots, A_{31}$$, cộng thêm $$A_1 \cap B = \{x_1\}$$, nếu $$a \notin B$$ thì từ $$A_1, A_2, \dots, A_{31}$$ có 31 giao với $$B$$ trong khi $$\lvert B\rvert = 30$$!). Khi đó tồn tại $$r \ne s \in \{1, 2, \dots, 31\}$$ sao cho $$x_r = x_s$$, tức $$\{a, x_r\} \subset A_r \cap A_s$$, mâu thuẫn với giả thiết $$\lvert A_r \cap A_s\rvert = 1$$.

Vậy điều giả sử là sai. Bài toán được chứng minh. $$\square$$

**Ví dụ 2.13 (China TST 1994, Ví dụ 2.8).** Cho $$A_1, A_2, \dots, A_k$$ là các tập con của $$X = \{1, 2, \dots, 10\}$$ sao cho

$$\begin{cases} \lvert A_i\rvert \ge 5, & \forall i = 1, 2, \dots, k \\ \lvert A_i \cap A_j\rvert \le 2, & \forall 1 \le i < j \le k. \end{cases}$$

Tìm giá trị lớn nhất có thể có của $$k$$.

**Chứng minh.** Trong ví dụ 2.8 ta đã giải bài toán này bằng chặn Plotkin, và xây dựng được với $$k = 6$$. Do đó $$k \ge 6$$. Nếu $$k \ge 7$$, ta trình bày một lời giải kết hợp đếm số tập hợp chứa phần tử và nguyên lý bao hàm loại trừ (*inclusion–exclusion principle*, IE). Với mỗi $$i \in X$$, đặt

$$n_i = \lvert\{j \in \{1, 2, \dots, k\} \mid i \in A_j\}\rvert$$

tức đếm số tập hợp trong $$A_1, A_2, \dots, A_k$$ chứa phần tử $$i$$. Khi đó

$$\sum_{i=1}^{10} n_i = \sum_{j=1}^{k} \lvert A_j\rvert \ge 5k \ge 35.$$

Do đó phải tồn tại chỉ số $$i_0$$ sao cho $$n_{i_0} \ge 4$$, vì nếu tất cả $$n_i \le 3$$ thì $$\sum_{i=1}^{10} n_i \le 3 \times 10 = 30$$, mâu thuẫn với đánh giá trên. Tức là tồn tại một phần tử $$i_0$$ trong $$X$$ thuộc vào ít nhất 4 tập hợp trong $$k$$ tập $$A_1, A_2, \dots, A_k$$. Không mất tính tổng quát, giả sử $$i_0$$ thuộc vào 4 tập hợp $$A_1, A_2, A_3, A_4$$. Khi đó với mọi $$1 \le i < j < t \le 4$$ thì

$$\lvert A_i \cap A_j \cap A_t\rvert \ge \lvert A_1 \cap A_2 \cap A_3 \cap A_4\rvert \ge 1.$$

Theo nguyên lý IE thì

$$\begin{aligned}
10 = \lvert X\rvert &\ge \lvert A_1 \cup A_2 \cup A_3 \cup A_4\rvert \\
&= \sum_{i=1}^{4} \lvert A_i\rvert - \sum_{1 \le i < j \le 4} \lvert A_i \cap A_j\rvert + \sum_{1 \le i < j < t \le 4} \lvert A_i \cap A_j \cap A_t\rvert - \lvert A_1 \cap A_2 \cap A_3 \cap A_4\rvert \\
&\ge 4 \times 5 - \binom{4}{2} \times 2 + \left(\binom{4}{3} - 1\right) \times 1 = 11,
\end{aligned}$$

mâu thuẫn. Do đó điều giả sử là sai. Suy ra $$k \le 6$$. Vậy $$k = 6$$. $$\square$$

**Ví dụ 2.14 (India Postal Coaching 2014 Set 5 Problem 4).** Tập $$M$$ được viết dưới dạng $$M = A_1 \cup A_2 \cup \dots \cup A_n$$ và $$A_i \cap A_j = \emptyset$$ với mọi $$1 \le i < j \le n$$, thì các tập $$A_1, A_2, \dots, A_n$$ được gọi là một $$n$$-phân hoạch của $$M$$. Giả sử $$A_1, A_2, \dots, A_n$$ và $$B_1, B_2, \dots, B_n$$ là hai $$n$$-phân hoạch của $$M$$ thỏa mãn

$$\lvert A_i \cup B_j\rvert \ge n, \qquad \forall 1 \le i, j \le n.$$

Chứng minh $$\lvert M\rvert \ge \frac{n^2}{2}$$. Dưới đây ta trình bày một lời giải bằng cách dùng công thức IE.

**Chứng minh.** Đặt $$k = \min\{\lvert A_i\rvert \mid i = 1, 2, \dots, n\}$$. Không mất tính tổng quát, giả sử $$\lvert A_1\rvert = k$$. Khi đó

$$\lvert M\rvert = \lvert A_1 \cup A_2 \cup \dots \cup A_n\rvert = \lvert A_1\rvert + \dots + \lvert A_n\rvert \ge n\lvert A_1\rvert \implies \lvert A_1\rvert \le \frac{\lvert M\rvert}{n}.$$

Tương tự đặt $$j = \min\{\lvert B_i\rvert \mid i = 1, 2, \dots, n\}$$. Không mất tính tổng quát, giả sử $$\lvert B_1\rvert = j$$ và tương tự như đánh giá trên thì $$\lvert B_1\rvert \le \frac{\lvert M\rvert}{n}$$.

Theo giả thiết bài toán thì $$\lvert A_1 \cup B_1\rvert \ge n$$ nên theo công thức IE thì

$$n \le \lvert A_1 \cup B_1\rvert = \lvert A_1\rvert + \lvert B_1\rvert - \lvert A_1 \cap B_1\rvert \le \lvert A_1\rvert + \lvert B_1\rvert \le \frac{2\lvert M\rvert}{n} \implies \lvert M\rvert \ge \frac{n^2}{2}. \qquad \square$$

**Ví dụ 2.15.** Cho 2005 tập hợp, mỗi tập hợp có 44 phần tử. Biết rằng hai tập hợp bất kỳ đều có đúng một phần tử chung. Chứng minh rằng tồn tại một phần tử thuộc tất cả 2005 tập hợp đã cho.

**Giải.** Ta có 2005 tập hợp, mỗi tập có 44 phần tử nên có tối đa là $$2005 \times 44$$ phần tử. Với $$x$$ là một phần tử bất kỳ trong chúng, đặt

$$A_x = \text{số tập hợp trong 2005 tập hợp mà chứa phần tử } x \in \mathbb{N}.$$

Vì $$\{A_x\}_x \subset \mathbb{N}$$ là hữu hạn nên tồn tại phần tử lớn nhất trong chúng, mà ta giả sử ứng với $$x$$. Tức $$x$$ là phần tử thuộc nhiều tập hợp nhất, gọi các tập hợp này là $$A_1, A_2, \dots, A_k$$. Nếu $$k = 2005$$ thì bài toán được chứng minh. Giả sử $$k < 2005$$, tức tồn tại một tập hợp $$B$$, trong số 2005 tập hợp, không chứa $$x$$. Theo giả thiết bài toán

$$x_1 \in B \cap A_1, \quad x_1 \ne x, \qquad x_2 \in B \cap A_2, \quad x_2 \ne x,$$

dễ thấy $$x_1 \ne x_2$$ vì nếu không thì $$x_1 = x_2 \in A_1 \cap A_2$$, trong khi đó theo điều kiện bài toán thì $$A_1 \cap A_2 = \{x\}$$, duy nhất. Tương tự ta có $$B$$ sẽ chứa các phần tử $$x_1, x_2, \dots, x_k$$ phân biệt. Tuy nhiên $$B$$ chỉ chứa đúng 44 phần tử nên $$k \le 44$$. Vì mỗi phần tử của $$B$$ không thuộc quá 44 tập hợp (vì phần tử $$x$$ thuộc nhiều tập hợp nhất là $$k$$ tập hợp mà $$k \le 44$$) nên $$B$$ có giao khác rỗng với nhiều nhất là $$44 \times 43 = 1892 < 2004$$ (hoặc $$\le 44^2 = 1936 < 2004$$) tập hợp, mâu thuẫn với giả thiết $$B$$ có giao khác rỗng với 2004 tập hợp còn lại.

Vậy điều giả sử là sai, tức $$k = 2005$$. Bài toán được giải xong. $$\square$$

**Ví dụ 2.16.** Cho 2014 thùng trái cây, mỗi giỏ trái cây có cả ba loại trái cây Táo, Xoài, Cam. Chứng minh rằng có thể chọn ra được 1008 thùng trái cây, sao cho tổng số Xoài, tổng số Táo, tổng số Cam trong 1008 thùng trái cây này đều lớn hơn một nửa tổng số Xoài, tổng số Táo, tổng số Cam của 2014 thùng trái cây ban đầu.

**Chứng minh.** Đánh số $$A_1, A_2, \dots, A_{2014}$$ là 2014 thùng trái cây đó. Gọi $$(a_i, b_i, c_i)$$ lần lượt là số táo, xoài, cam trong thùng $$A_i$$. Chọn ra 2 thùng $$A_i, A_j$$ có số táo và số xoài lớn nhất. Nếu $$i = j$$ thì ta chọn thùng $$A_i$$ và một thùng bất kỳ. Gọi $$A$$ và $$B$$ lần lượt là số táo và số xoài lớn nhất trong 2012 thùng còn lại. Ta sẽ chứng minh trong 2012 thùng còn lại, có thể chia vào 2 nhóm $$I, II$$ (mỗi nhóm có 1006 thùng) sao cho

$$\begin{cases} \left\lvert \sum_{i \in I} a_i - \sum_{i \in II} a_i \right\rvert \le A \qquad (1) \\ \left\lvert \sum_{i \in I} b_i - \sum_{i \in II} b_i \right\rvert \le B \qquad (2) \end{cases}$$

Giả sử $$a_1 \ge a_2 \ge \dots \ge a_{2012}$$, ta xét các cặp $$X_i = (a_{2i-1}, a_{2i})$$ ($$i = 1, 2, \dots, 1006$$). Với mỗi cặp ta cho hai phần tử vào 2 nhóm khác nhau. Khi đó với mọi cách chia thì

$$\sum_{i \in I} a_i - \sum_{i \in II} a_i \le a_1 + a_3 + \dots + a_{2011} - a_2 - a_4 - \dots - a_{2012} = a_1 + (a_3 - a_2) + \dots + (a_{2011} - a_{2010}) - a_{2012} \le a_1;$$

$$\sum_{i \in I} a_i - \sum_{i \in II} a_i \ge a_2 + a_4 + \dots + a_{2012} - a_1 - a_3 - \dots - a_{2011} = -a_1 + (a_2 - a_3) + \dots + (a_{2010} - a_{2011}) + a_{2012} \ge -a_1.$$

Nên với mọi cách chia thì $$\left\lvert \sum_{i \in I} a_i - \sum_{i \in II} a_i \right\rvert \le A$$.

Gọi $$T$$ là một cách chia như thế. Nếu $$\left\lvert \sum_{i \in I} b_i - \sum_{i \in II} b_i \right\rvert \le B$$ thì chọn cách này. Nếu $$\left\lvert \sum_{i \in I} b_i - \sum_{i \in II} b_i \right\rvert > B$$, không mất tính tổng quát, giả sử $$\sum_{i \in I} b_i > \sum_{i \in II} b_i \implies \sum_{i \in I} b_i - \sum_{i \in II} b_i > B$$. Khi đó tồn tại $$j \in I, k \in II$$ cùng một cặp $$X_r$$ sao cho $$b_j > b_k$$. Khi đó ta chỉ việc đổi chỗ $$(a_j, b_j)$$ từ nhóm $$I$$ sang nhóm $$II$$ và $$(a_k, b_k)$$ từ nhóm $$II$$ sang nhóm $$I$$ (cách đổi chỗ này không ảnh hưởng đến điều kiện $$(1)$$). Khi đó $$\sum_{i \in I} b_i$$ sẽ giảm đi ít nhất 1, còn $$\sum_{i \in II} b_i$$ sẽ tăng lên ít nhất 1. Do đó $$\sum_{i \in I} b_i - \sum_{i \in II} b_i$$ sẽ giảm đi ít nhất là 2. Nếu sau khi đổi chỗ mà thỏa điều kiện $$(2)$$ thì dừng, nếu chưa thỏa thì tiếp tục làm như trên sẽ đến lúc thỏa vì hiệu trên giảm ngặt trên tập số nguyên dương. Vậy ta luôn chia được thành 2 nhóm sao cho

$$\left\lvert \sum_{i \in I} a_i - \sum_{i \in II} a_i \right\rvert \le A, \qquad \left\lvert \sum_{i \in I} b_i - \sum_{i \in II} b_i \right\rvert \le B.$$

Trong hai nhóm $$I$$ và $$II$$, tổng số cam trong mỗi nhóm đã được xác định, nên ta sẽ chọn được nhóm nào có số cam nhiều hơn, giả sử nhóm $$I$$. Khi đó thêm 2 thùng đã lấy ra ban đầu cho vào nhóm $$I$$, thì số cam lấy ra lớn hơn một nửa và

$$-A \le \sum_{i \in I} a_i - \sum_{i \in II} a_i \le A \implies \sum_{i \in II} a_i \le \sum_{i \in I} a_i + A,$$

tức số Táo thỏa mãn điều kiện (vì thùng lấy ra ban đầu có số táo $$\ge A$$ và còn 1 thùng nữa có số táo $$> 0$$). Tương tự kiểm tra cho số Xoài. $$\square$$

**Ví dụ 2.17.** Cho $$X$$ là một tập hợp hữu hạn, $$\lvert X\rvert = n$$ và $$A_1, A_2, \dots, A_m$$ là các tập con của $$X$$ thỏa mãn

$$\lvert A_i\rvert \ge 2, \forall i = 1, 2, \dots, m \quad \text{và} \quad \lvert A_i \cap A_j\rvert \ne 1, \forall 1 \le i < j \le m.$$

Chứng minh rằng có thể tô các phần tử của $$X$$ bằng hai màu, mỗi phần tử tô một màu, sao cho mọi tập $$A_i$$ đều chứa các phần tử được tô cả hai màu.

**Chứng minh.**

1. Giả sử $$X = \{x_1, x_2, \dots, x_n\}$$. Giả sử kết luận bài toán sai. Trong tất cả các cách tô màu mỗi phần tử của tập $$X$$, chọn cách tô được một tập con cực đại của $$X$$, giả sử $$Y = \{x_1, x_2, \dots, x_k\}$$ ($$k < n$$) thỏa mãn bài toán theo nghĩa: nếu thêm phần tử $$x_{k+1}$$ vào $$Y$$ thì không thể tô màu cho $$x_{k+1}$$ được để thỏa mãn bài toán (với các tập $$A_i \subseteq Y \cup \{x_{k+1}\}$$, $$\lvert A_i\rvert \ge 2$$).
2. Điều đó dẫn đến sẽ có hai tập, giả sử là $$A_r, A_s$$ chứa $$x_{k+1}$$ và $$A_r, A_s \subseteq \{x_1, x_2, \dots, x_k, x_{k+1}\}$$ sao cho:
   - Nếu $$x_{k+1}$$ được tô màu xanh thì $$A_r \cap Y$$ gồm toàn các phần tử màu xanh;
   - Còn nếu $$x_{k+1}$$ được tô màu đỏ thì $$A_s \cap Y$$ gồm toàn các phần tử màu đỏ.

Nhưng khi đó thì $$A_r \cap A_s = \{x_{k+1}\}$$, mâu thuẫn với giả thiết bài toán. Vậy điều giả sử là sai. Bài toán được chứng minh. $$\square$$

**Ví dụ 2.18 (2000 Hungarian–Israeli).** Đặt $$S = \{1, 2, \dots, 2000\}$$. Nếu $$A$$ và $$B$$ là hai tập con của $$S$$, ta ký hiệu $$\lvert A\rvert$$ và $$\lvert B\rvert$$ là số phần tử trong tập $$A$$ và tập $$B$$ tương ứng. Giả sử rằng

$$\lvert A\rvert \cdot \lvert B\rvert \ge 3999.$$

Chứng minh rằng khi đó hai tập hợp $$A - A$$ và $$B - B$$ chứa ít nhất một phần tử chung. Ký hiệu $$X - X = \{s - t \mid s \in X \text{ và } t \in X, s \ne t\}$$.

**Giải.** Đặt $$T = \{(a, b) \mid a \in A, b \in B\}$$ thì $$\lvert T\rvert = \lvert A\rvert \cdot \lvert B\rvert \ge 3999$$.

Tập $$W = \{a + b \mid a \in A, b \in B\}$$ là một tập con của tập $$\{2, 3, \dots, 4000\}$$.
- Nếu $$W = \{2, 3, \dots, 4000\}$$ thì vì hai số 2 và 4000 đều nằm trong $$W$$ nên suy ra cả hai tập $$A$$ và $$B$$ đều chứa hai số 1 và 2000. Suy ra hai tập $$A - A$$ và $$B - B$$ đều có một phần tử chung là $$1999$$.
- Nếu $$W \ne \{2, 3, \dots, 4000\}$$ thì $$W$$ có ít hơn 3999 phần tử. Theo nguyên lý Dirichlet, phải tồn tại hai cặp $$(a, b) \ne (a', b')$$ trong $$T$$ để

$$a + b = a' + b' \implies a - a' = b' - b.$$

Khi đó hai tập hợp $$A - A$$ và $$B - B$$ đều chứa chung một phần tử là $$a - a' = b' - b$$. Ta có điều phải chứng minh. $$\square$$

---

### 2.3. Thiết lập ánh xạ giữa các tập hợp

**Ví dụ 2.19 (Italy 2000).** Cho $$X$$ là một tập hợp hữu hạn với $$\lvert X\rvert = n$$, và đặt $$A_1, A_2, \dots, A_m$$ là các tập con chứa 3 phần tử của $$X$$ thỏa mãn $$\lvert A_i \cap A_j\rvert \le 1$$ với mọi $$i \ne j$$. Chứng tỏ tồn tại tập con $$A$$ của $$X$$ chứa ít nhất $$\lfloor\sqrt{2n}\rfloor$$ phần tử mà không nhận bất cứ tập $$A_i$$ ($$i = 1, 2, \dots, m$$) nào là tập con của nó.

**Giải.**

1. Để tập $$A$$ không chứa bất kỳ tập $$A_i$$ nào làm tập con, thì lẽ tự nhiên tập $$A$$ chứa càng ít phần tử càng tốt.
2. Tuy nhiên đề bài lại yêu cầu $$\lvert A\rvert \ge \lfloor\sqrt{2n}\rfloor$$, tức một chặn dưới cho $$\lvert A\rvert$$. Nghĩa là đề bài yêu cầu tồn tại tập $$A$$ có số lượng phần tử "tương đối" nhiều. Để làm việc với những tập tương đối nhiều phần tử, thông thường ta làm trên tập có nhiều phần tử nhất. Giả sử $$A$$ là một tập con của $$X$$ mà không chứa bất kỳ một tập $$A_i$$ nào, với số phần tử lớn nhất. Đặt $$k = \lvert A\rvert$$.
   - Ý nghĩa như sau: bất kỳ tập con nào của $$X$$ có số phần tử $$> k$$, sẽ đều chứa một tập con $$A_i$$ nào đó.
   - Do đó ta sẽ khảo cứu những tập vi phạm sinh ra từ $$A$$, những tập đó bằng tập $$A$$ thêm một phần tử ngoài $$A$$, tức thêm vào $$A$$ một phần tử của tập $$X \setminus A$$.
3. Vì $$\lvert A\rvert$$ chứa $$k$$ phần tử nên $$X \setminus A$$ có $$n - k$$ phần tử.
4. Xét $$x$$ là một phần tử của $$X$$ nhưng không thuộc $$A$$, $$x \in X \setminus A$$. Theo tính tối đại của tập $$A$$, thì $$A \cup \{x\}$$ sẽ không thỏa mãn điều kiện bài toán. Nghĩa là sẽ tồn tại một chỉ số $$i(x) \in \{1, 2, \dots, m\}$$ sao cho

$$A_{i(x)} \subseteq A \cup \{x\}.$$

Vì $$A_{i(x)} \not\subset A$$ và $$A_{i(x)} \subseteq A \cup \{x\}$$ nên $$x \in A_{i(x)}$$. Từ đó suy ra $$A_{i(x)} \setminus \{x\} \subset A$$.

Vì mỗi tập $$A_i$$ có ba phần tử nên $$A_{i(x)} \setminus \{x\}$$ chỉ có hai phần tử, mà nó lại là tập con của $$A$$, dẫn đến tập $$L_x = A \cap A_{i(x)}$$ có đúng hai phần tử. Lại theo giả thiết bài toán $$\lvert A_i \cap A_j\rvert \le 1$$ với mọi $$i \ne j$$ nên các tập $$L_x$$ đều là các tập phân biệt (theo nghĩa, hai tập hợp $$L_x$$ và $$L_y$$, ở đây $$x \ne y$$ thuộc $$X \setminus A$$ thì $$L_x \ne L_y$$. Vì nếu $$L_x = L_y$$, giả sử $$L_x = L_y = \{a, b\}$$, khi đó $$\{a, b\} \subset A_{i(x)}$$, $$\{a, b\} \subset A_{i(y)}$$, dẫn đến $$A_{i(x)} \cap A_{i(y)} \supseteq \{a, b\}$$, mâu thuẫn).
5. Từ đó chúng ta đã xác lập được một đơn ánh từ tập $$X \setminus A$$ đến tập hợp chứa các tập hai phần tử của $$A$$. Do đó theo tính chất đơn ánh thì

$$n - k \le \binom{k}{2} = \frac{k^2 - k}{2} \implies k^2 + k \ge 2n \implies k \ge \frac{-1 + \sqrt{1 + 8n}}{2} \implies k \ge \lfloor\sqrt{2n}\rfloor.$$

**Ví dụ 2.20 (AMM, E3459).** Cho $$X$$ là một tập hợp, $$\lvert X\rvert = n \ge 12$$ và $$\mathcal{F} = \{A_1, A_2, \dots, A_m\}$$ là họ các 4-tập của $$X$$ sao cho

$$\lvert A_i \cap A_j\rvert \ge 2, \quad \forall i \ne j \in \{1, 2, \dots, m\}.$$

Chứng minh rằng tồn tại một tập con $$S$$ của $$X$$, $$\lvert S\rvert \ge \sqrt[3]{6n} - 6$$ (hay $$\sqrt[3]{6n + 3}$$) sao cho $$A_i \not\subset S, \forall i \in \{1, 2, \dots, m\}$$.

**Chứng minh.**

1. Ta gọi một tập con $$T$$ của $$X$$ là một **tập độc lập** nếu $$A_i \not\subset T, \forall i \in \{1, 2, \dots, m\}$$.
2. Xét $$S$$ là tập độc lập có kích thước lớn nhất trong $$X$$, đặt $$\lvert S\rvert = k$$. Khi đó $$k \ge 3$$. Vì $$S$$ lớn nhất, nên với mỗi phần tử $$x \in X \setminus S$$, sẽ tồn tại một 3-tập $$f(x) \subseteq S$$ sao cho

$$f(x) \cup \{x\} \in \mathcal{F}$$

(vì nếu mọi tập $$B$$ chứa 3 phần tử trong $$S$$ mà $$B \cup \{x\} \notin \mathcal{F}$$ thì ta bổ sung $$x$$ vào $$S$$ và được tập $$S \cup \{x\}$$ cũng là tập độc lập, mâu thuẫn với tính lớn nhất của $$S$$).

![Minh họa đơn ánh từ X\S vào các tập con 3 phần tử của S](/public/epsilon/so-03/figures/fig9-7.svg)

3. Lấy $$x_1 \ne x_2$$ ($$x_1, x_2$$ thuộc $$X \setminus S$$). Theo kết quả trên, tồn tại hai tập chứa 3 phần tử $$f(x_1), f(x_2)$$ trong $$S$$ sao cho

$$f(x_1) \cup \{x_1\} \in \mathcal{F}, \qquad f(x_2) \cup \{x_2\} \in \mathcal{F}.$$

Rõ ràng $$f(x_1) \ne f(x_2)$$, vì nếu $$f(x_1) \equiv f(x_2)$$ thì hai tập $$A_1 = f(x_1) \cup \{x_1\}$$, $$A_2 = f(x_2) \cup \{x_2\}$$ có $$\lvert A_1 \cap A_2\rvert = \lvert f(x_1)\rvert = 3$$, mâu thuẫn với bài toán (nếu đề là $$\lvert A_i \cap A_j\rvert \le 2$$).
4. Từ trên ta thấy $$f$$ là một đơn ánh từ $$X \setminus S$$ vào các tập con chứa 3 phần tử của $$S$$. Do đó

$$\lvert X \setminus S\rvert \le \binom{k}{3} \iff n - k \le \binom{k}{3}.$$

Từ đây suy ra

$$6n \le 6\binom{k}{3} + 6k = k^3 - 3k^2 + 8k \le k^3 - 3 \implies k \ge \sqrt[3]{6n + 3}.$$

Bài toán được chứng minh hoàn toàn. $$\square$$

**Ví dụ 2.21 (India Postal Coaching 2014 Set 5 Problem 4).** Tập $$M$$ được viết dưới dạng $$M = A_1 \cup A_2 \cup \dots \cup A_n$$ và $$A_i \cap A_j = \emptyset$$ với mọi $$1 \le i < j \le n$$, thì các tập $$A_1, A_2, \dots, A_n$$ được gọi là một $$n$$-phân hoạch của $$M$$. Giả sử $$A_1, A_2, \dots, A_n$$ và $$B_1, B_2, \dots, B_n$$ là hai $$n$$-phân hoạch của $$M$$ thỏa mãn

$$\lvert A_i \cup B_j\rvert \ge n, \quad \forall 1 \le i, j \le n.$$

Chứng minh $$\lvert M\rvert \ge \frac{n^2}{2}$$.

**Chứng minh.** Đặt $$k = \min\{\lvert A_i\rvert, \lvert B_j\rvert, 1 \le i, j \le n\}$$. Không mất tính tổng quát, giả sử $$\lvert A_1\rvert = k$$.

1. Do $$B_1, B_2, \dots, B_n$$ là các tập con phân biệt (rời nhau) và $$\lvert A_1\rvert = k$$, nên có nhiều nhất $$k$$ tập $$B_j$$ trong $$\{B_1, B_2, \dots, B_n\}$$ mà $$A_1 \cap B_j \ne \emptyset$$. Khi đó tồn tại ít nhất $$n - k$$ tập $$B_j$$ trong $$\{B_1, B_2, \dots, B_n\}$$ mà $$A_1 \cap B_j = \emptyset$$.
2. Giả sử trong các tập $$B_1, B_2, \dots, B_n$$ có chính xác $$m$$ tập $$B_j$$ mà $$A_1 \cap B_j \ne \emptyset$$, khi đó $$m \le k$$. Không mất tính tổng quát, gọi $$m$$ tập đó là $$B_1, B_2, \dots, B_m$$. Khi đó $$n - m$$ tập $$B_{m+1}, B_{m+2}, \dots, B_n$$ còn lại có $$A_1 \cap B_j = \emptyset, \forall j = m + 1, m + 2, \dots, n$$.
3. Vì $$B_j \cap A_1 = \emptyset, \forall j = m + 1, m + 2, \dots, n$$, lại theo giả thiết $$\lvert B_j \cup A_1\rvert \ge n, \forall j = m + 1, m + 2, \dots, n$$. Chứng tỏ

$$\lvert B_j\rvert \ge n - \lvert A_1\rvert = n - k, \quad \forall j = m + 1, \dots, n.$$

4. Theo định nghĩa của $$k$$ thì $$\lvert B_j\rvert \ge \lvert A_1\rvert = k, \forall j = 1, 2, \dots, m$$. Từ đó ta có

$$\begin{aligned}
\lvert M\rvert &= \lvert B_1 \cup B_2 \cup \dots \cup B_n\rvert \\
&= \underbrace{\lvert B_1\rvert + \dots + \lvert B_m\rvert}_{m \text{ tập}} + \underbrace{\lvert B_{m+1}\rvert + \dots + \lvert B_n\rvert}_{n - m \text{ tập}} \\
&\ge m \times k + (n - m) \times (n - k) \\
&= n(n - k) - m(n - 2k).
\end{aligned}$$

- Nếu $$n \ge 2k$$, thì $$n - 2k \ge 0$$. Do $$m \le k$$ nên

$$\lvert M\rvert \ge n(n - k) - k(n - 2k) = \frac{n^2}{2} + 2\left(\frac{n}{2} - k\right)^2 \ge \frac{n^2}{2}.$$

- Nếu $$n < 2k$$, khi đó

$$\lvert M\rvert = \lvert B_1 \cup B_2 \cup \dots \cup B_n\rvert = \lvert B_1\rvert + \dots + \lvert B_n\rvert \ge n \times k > \frac{n^2}{2}.$$

Bài toán được giải quyết hoàn toàn. $$\square$$

**Ví dụ 2.22.** Cho $$A_i$$ là các tập hợp hữu hạn, với $$i = 1, 2, \dots, n$$. Chứng minh rằng nếu

$$\sum_{1 \le i < j \le n} \frac{\lvert A_i \cap A_j\rvert}{\lvert A_i\rvert \cdot \lvert A_j\rvert} < 1,$$

thì tồn tại $$a_i \in A_i$$ ($$i = 1, 2, \dots, n$$) để $$a_i \ne a_j$$, $$\forall 1 \le i < j \le n$$.

**Chứng minh.** Đặt $$S = \{1, 2, \dots, n\}$$ và $$T = A_1 \cup A_2 \cup \dots \cup A_n$$. Xét ánh xạ $$f : S \to T$$ sao cho: với mỗi $$i \in S$$ thì $$f(i) \in A_i$$ ($$i = 1, 2, \dots, n$$). Gọi $$M$$ là tập hợp tất cả các ánh xạ như vậy. Khi đó

$$\lvert M\rvert = \lvert A_1\rvert \cdot \lvert A_2\rvert \cdots \lvert A_n\rvert.$$

Ta chứng minh có ít nhất một đơn ánh trong $$M$$. Nếu $$f \in M$$ mà không là đơn ánh, khi đó tồn tại $$i, j \in S$$, $$i \ne j$$ sao cho $$f(i) = f(j)$$. Với ánh xạ $$f$$ như vậy, thì $$f(i) = f(j)$$ nhận nhiều nhất là $$\lvert A_i \cap A_j\rvert$$ giá trị khác nhau, và $$f(k)$$ ($$k \ne i, j$$) nhận nhiều nhất là $$\lvert A_k\rvert$$ giá trị khác nhau. Do đó với $$i, j \in S$$ ($$i \ne j$$), số ánh xạ $$f$$ mà $$f(i) = f(j)$$ nhiều nhất là

$$\lvert A_i \cap A_j\rvert \cdot \prod_{k=1, k \ne i, j}^{n} \lvert A_k\rvert = \frac{\lvert A_i \cap A_j\rvert}{\lvert A_i\rvert \cdot \lvert A_j\rvert} \cdot \lvert M\rvert.$$

Từ đó suy ra số ánh xạ trong $$M$$ mà không phải là đơn ánh nhiều nhất là

$$\sum_{1 \le i < j \le n} \frac{\lvert A_i \cap A_j\rvert}{\lvert A_i\rvert \cdot \lvert A_j\rvert} \cdot \lvert M\rvert < \lvert M\rvert.$$

Từ đó suy ra tồn tại ít nhất một đơn ánh $$f_0 \in M$$. Đặt

$$f_0(i) = a_i \quad (i = 1, 2, \dots, n).$$

Khi đó $$a_i \in A_i$$ ($$i = 1, 2, \dots, n$$) và do $$f_0$$ đơn ánh nên với $$i, j \in S$$ ($$i \ne j$$) thì

$$a_i = f_0(i) \ne f_0(j) = a_j. \quad \square$$

**Ví dụ 2.23 (Iran 1999).** Cho $$n$$ là số nguyên dương và tập hợp $$X = \{1, 2, \dots, n\}$$. Các tập $$A_1, A_2, \dots, A_k$$ là các tập con của $$X$$ sao cho với mọi $$1 \le i_1, i_2, i_3, i_4 \le n$$ ta có

$$\lvert A_{i_1} \cup A_{i_2} \cup A_{i_3} \cup A_{i_4}\rvert \le n - 2.$$

Chứng minh rằng $$k \le 2^{n-2}$$.

**Chứng minh.** Một tập con $$T \subset X$$ được gọi là $$2$$-phủ nếu $$T \subseteq A_i \cup A_j$$ với $$i, j$$ thuộc $$\{1, 2, \dots, k\}$$ ($$i, j$$ không nhất thiết phân biệt). Trong số tất cả các tập con của $$X$$ không bị $$2$$-phủ, ta chọn ra tập có số lượng phần tử nhỏ nhất. Gọi đó là tập $$A$$.

1. Xét họ tập hợp $$S_1 = \{A \cap A_1, A \cap A_2, \dots, A \cap A_k\}$$ (ở đây $$A \cap A_i$$ có thể trùng $$A \cap A_j$$, nếu xảy ra điều này ta bỏ khỏi tập $$S_1$$ những tập trùng nhau). Vì $$A$$ không phải $$2$$-phủ nên nếu $$X \in S_1$$ thì $$A \setminus X \notin S_1$$ (thật vậy, giả sử cả $$X$$ và $$A \setminus X \in S_1$$, khi đó

$$X = A \cap A_r, \quad A \setminus X = A \cap A_s$$

với $$r, s$$ thuộc $$\{1, 2, \dots, k\}$$. Nhưng khi đó thì

$$A = X \cup (A \setminus X) = (A \cap A_r) \cup (A \cap A_s) = A \cap (A_r \cup A_s) \implies A \subseteq A_r \cup A_s,$$

mâu thuẫn với $$A$$ không là $$2$$-phủ). Như vậy có không quá một nửa số tập con của $$A$$ nằm trong $$S_1$$. Do đó

$$\lvert S_1\rvert \le 2^{\lvert A\rvert - 1}.$$

2. Bây giờ lấy $$B = X \setminus A$$ (dĩ nhiên $$B$$ sẽ là $$2$$-phủ, vì $$\lvert B\rvert > \lvert A\rvert$$), lại xét tiếp tập hợp

$$S_2 = \{B \cap A_1, B \cap A_2, \dots, B \cap A_k\}.$$

Khi đó nếu $$X \in S_2$$ thì $$B \setminus X \notin S_2$$. Thật vậy, giả sử cả hai tập $$X$$ và $$B \setminus X$$ đều nằm trong $$S_2$$. Khi đó

$$X = B \cap A_p, \quad B \setminus X = B \cap A_q$$

thì

$$B \subseteq A_p \cup A_q.$$

Theo tính nhỏ nhất của $$\lvert A\rvert$$, suy ra bất kỳ tập nào có $$< \lvert A\rvert$$ phần tử sẽ là $$2$$-phủ. Do đó với $$m \in A$$ thì

$$A \setminus \{m\} = A_c \cup A_d$$

với $$c, d \in \{1, 2, \dots, k\}$$. Khi đó

$$\lvert A_c \cup A_d \cup A_p \cup A_q\rvert \ge \lvert B \cup (A \setminus \{m\})\rvert = \lvert X \setminus \{m\}\rvert = n - 1,$$

mâu thuẫn với giả thiết. Từ đây, tương tự lập luận trên, cũng suy ra

$$\lvert S_2\rvert \le 2^{\lvert B\rvert - 1} = 2^{n - \lvert A\rvert - 1}.$$

3. Mặt khác, mỗi tập $$A_i$$ xác định duy nhất bởi $$(B \cap A_i) \cup (A \cap A_i)$$. Do đó

$$k \le \lvert S_1\rvert \cdot \lvert S_2\rvert \le 2^{\lvert A\rvert - 1} \cdot 2^{n - \lvert A\rvert - 1} = 2^{n-2}. \quad \square$$

### 2.4. Đếm số tập hợp chứa phần tử – đếm hai cách

**Ví dụ 2.24 (PUTNAM 1980).** Cho $$A_1, A_2, \dots, A_{1066}$$ là các tập con của tập hữu hạn $$X$$ sao cho $$\lvert A_i\rvert > \frac{1}{2}\lvert X\rvert$$, với mọi $$1 \le i \le 1066$$. Chứng minh rằng tồn tại $$10$$ phần tử $$x_1, x_2, \dots, x_{10}$$ của $$X$$ sao cho mọi tập $$A_j$$ ($$j \in \{1, \dots, 1066\}$$) đều chứa ít nhất một phần tử trong mười phần tử này.

**Chứng minh.** Bài toán chỉ xét khi $$\lvert X\rvert \ge 10$$. Đặt $$X = \{x_1, x_2, \dots, x_m\}$$, với $$m = \lvert X\rvert$$.

1. Với mỗi $$t$$ ($$t \in \{1, 2, \dots, m\}$$), đặt

$$n_t = \lvert \{j \in \{1, 2, \dots, 1066\} \mid x_t \in A_j\}\rvert$$

tức $$n_t$$ đếm số tập hợp $$A_j$$ chứa phần tử $$x_t$$. Khi đó
- $$n_1$$ đếm số tập hợp $$A_j$$ chứa phần tử $$x_1$$;
- $$n_2$$ đếm số tập hợp $$A_j$$ chứa phần tử $$x_2$$;
- ...;
- $$n_m$$ đếm số tập hợp $$A_j$$ chứa phần tử $$x_m$$.

Do đó

$$n_1 + n_2 + \dots + n_m = \lvert A_1\rvert + \lvert A_2\rvert + \dots + \lvert A_{1066}\rvert > 1066 \cdot \frac{m}{2} = 533m.$$

Từ đây suy ra có một số $$n_i$$, không mất tính tổng quát giả sử là $$n_1$$, mà $$n_1 > 533$$. Tức là ta có hơn một nửa tập hợp trong số các tập $$A_1, A_2, \dots, A_{1066}$$ chứa phần tử $$x_1$$.

2. Gọi $$B_1, B_2, \dots, B_s$$ là các tập hợp trong số các tập $$A_i$$ mà không chứa phần tử $$x_1$$. Ta có

$$s = 1066 - n_1 \le 532.$$

Đặt $$Y = X \setminus \{x_1\} = \{x_2, \dots, x_m\}$$. Ngoài ra

$$\lvert B_i\rvert = \lvert A_i\rvert > \frac{1}{2}m > \frac{1}{2}(m - 1) = \frac{1}{2}\lvert Y\rvert.$$

Với mỗi $$t$$ ($$t \in \{2, \dots, m\}$$), đặt

$$k_t = \lvert \{j \in \{1, 2, \dots, s\} \mid x_t \in B_j\}\rvert$$

tức $$k_t$$ đếm số tập hợp $$B_j$$ chứa phần tử $$x_t$$. Khi đó

$$k_2 + k_3 + \dots + k_m = \lvert B_1\rvert + \lvert B_2\rvert + \dots + \lvert B_s\rvert > s \cdot \frac{m - 1}{2} = \frac{s}{2} \cdot (m - 1).$$

Vế trái là tổng của $$m - 1$$ số, do đó phải tồn tại một $$k_i$$, không mất tính tổng quát giả sử $$k_2$$ sao cho $$k_2 > \frac{s}{2}$$. Nghĩa là có hơn một nửa tập hợp trong số $$B_1, B_2, \dots, B_s$$ chứa phần tử $$x_2$$.

3. Đến đây lại đặt $$C_1, C_2, \dots, C_r$$ là các tập hợp trong số các tập $$B_j$$ mà không chứa phần tử $$x_2$$. Ta có

$$r = s - k_2 < s - \frac{s}{2} = \frac{s}{2} \le \frac{532}{2} = 265.$$

Tiếp tục quá trình trên, ta lại chỉ ra được $$> \frac{r}{2}$$ (hơn một nửa trong số các tập $$C_1, \dots, C_r$$) chứa phần tử $$x_3$$. Ta lại chỉ ra được một dãy tập hợp $$D_1, D_2, \dots, D_u$$ với $$u < \frac{r}{2} = 132$$ không chứa phần tử $$x_4$$.

4. Cứ tiếp tục quá trình này ở lần thứ 5 đến lần thứ 10, mỗi dãy sẽ không nhiều hơn $$65, 32, 15, 7, 3$$, và $$1$$. Do đó ta nhận được các phần tử $$x_1, x_2, \dots, x_{10}$$ thỏa mãn yêu cầu bài toán. $$\square$$

**Ví dụ 2.25 (China 1996, Romania 1994).** Cho 11 tập hợp $$M_i$$, $$i = 1, 2, \dots, 11$$ thỏa mãn

$$(I) \quad \begin{cases} \lvert M_i\rvert = 5, & \forall i = 1, 2, \dots, 11 \\ M_i \cap M_j \ne \emptyset, & \forall 1 \le i < j \le 11. \end{cases}$$

Gọi $$m$$ là số nguyên dương lớn nhất sao cho tồn tại các tập $$M_{i_1}, \dots, M_{i_m}$$ trong số 11 tập trên để

$$\bigcap_{k=1}^{m} M_{i_k} \ne \emptyset.$$

Tìm giá trị nhỏ nhất của $$m$$ trên tất cả cách chọn 11 tập hợp $$M_i$$ thỏa mãn $$(I)$$.

**Chứng minh.** Đặt $$X = \bigcup_{i=1}^{11} M_i$$. Với mỗi $$x \in X$$, đặt

$$n_x = \lvert \{j \in \{1, 2, \dots, 11\} \mid x \in M_j\}\rvert$$

và $$m = \max\{n_x \mid x \in X\}$$. Khi đó

$$\sum_{x \in X} n_x = \lvert M_1\rvert + \lvert M_2\rvert + \dots + \lvert M_{11}\rvert = 55.$$

Theo giả thiết thì $$M_i \cap M_j \ne \emptyset$$ với mọi $$1 \le i < j \le 11$$.

- Có $$\binom{11}{2}$$ cách chọn giao khác rỗng, mỗi cách chọn giao khác rỗng là một cách chọn một cặp tập hợp $$M_i, M_j$$ trong số 11 tập $$M_1, M_2, \dots, M_{11}$$;
- Mặt khác, mỗi phần tử $$x$$ xuất hiện trong $$\binom{n_x}{2}$$ giao khác rỗng của các tập $$M_i, M_j$$.

Do đó

$$\sum_{x \in X} \binom{n_x}{2} \ge \binom{11}{2} = 55.$$

Do đó

$$\sum_{x \in X} \frac{n_x(n_x - 1)}{2} \ge 55.$$

Vì $$n_x \le m$$, $$\forall x \in X$$, do đó

$$55 \le \sum_{x \in X} \frac{n_x(n_x - 1)}{2} \le \frac{m - 1}{2} \sum_{x \in X} n_x = \frac{m - 1}{2} \cdot 55 \implies \frac{m - 1}{2} \ge 1 \implies m \ge 3.$$

Nếu $$m = 3$$, khi đó dấu bằng phải xảy ra trong tất cả các bất đẳng thức trên, nên $$n_x = m = 3$$, $$\forall x \in X$$. Nhưng $$\sum_{x \in X} n_x = 55$$ không chia hết cho 3, nên $$n_x$$ không thể bằng 3 với mọi giá trị của $$x \in X$$. Từ đây suy ra $$m \ge 4$$.

Tiếp theo ta chứng minh $$m = 4$$ thỏa mãn. Xét

$$\begin{array}{cccc}
a & b & b & d \\
e & f & g & h \\
1 & 2 & 3 & 4 \\
5 & 6 & 7 & 8
\end{array}$$

Khi đó 11 tập $$M_i$$ được lấy như sau:

- 4 tập dòng

$$M_1 = \{a, b, c, d, D\}, \quad M_2 = \{e, f, g, D\}, \quad M_3 = \{1, 2, 3, 4, D\}, \quad M_4 = \{5, 6, 7, 8, D\}.$$

- 4 tập cột

$$M_5 = \{a, e, 1, 5, C\}, \quad M_6 = \{b, f, 2, 6, C\}, \quad M_7 = \{c, g, 3, 7, C\}, \quad M_8 = \{d, h, 4, 8, C\}.$$

- 3 tập đường chéo

$$M_9 = \{a, f, 3, 8, D\}, \quad M_{10} = \{b, g, 4, 5, D\}, \quad M_{11} = \{c, h, 1, 6, D\}.$$

(Mỗi tập trên đều lấy trên mỗi dòng, mỗi cột đúng một phần tử). $$\square$$

**Ví dụ 2.26 (USAMO 2011).** Cho $$A_1, A_2, \dots, A_{11}$$ là các tập hợp sao cho

$$\begin{cases} \lvert A_i\rvert = 45, & \forall 1 \le i \le 11 \\ \lvert A_i \cap A_j\rvert = 9, & \forall 1 \le i < j \le 11. \end{cases}$$

Chứng minh rằng $$\lvert A_1 \cup A_2 \cup \dots \cup A_{11}\rvert \ge 165$$ và cho một ví dụ với trường hợp dấu bằng xảy ra.

**Chứng minh.** Đặt $$X = A_1 \cup A_2 \cup \dots \cup A_{11}$$, với mỗi $$x \in X$$, đặt

$$n_x = \lvert \{j \in \{1, 2, \dots, 11\} \mid x \in A_j\}\rvert.$$

Khi đó

$$\sum_{x \in X} n_x = \lvert A_1\rvert + \lvert A_2\rvert + \dots + \lvert A_{11}\rvert = 11 \times 45 = 495.$$

- Có $$\binom{11}{2}$$ cách chọn hai tập giao khác rỗng $$A_i, A_j$$ trong số 11 tập $$A_1, A_2, \dots, A_{11}$$.
- Mặt khác, mỗi phần tử $$x$$ xuất hiện trong $$\binom{n_x}{2}$$ giao khác rỗng của các tập $$A_i, A_j$$.

Theo giả thiết thì $$\lvert A_i \cap A_j\rvert = 9$$ với mọi $$1 \le i < j \le 11$$ nên mỗi tập giao của hai tập $$A_i, A_j$$ thì mỗi phần tử được đếm lặp 9 lần. Do đó

$$\sum_{x \in X} \binom{n_x}{2} = 9 \times \binom{11}{2} = 495.$$

Từ đây suy ra

$$\sum_{x \in X} n_x = \sum_{x \in X} \binom{n_x}{2} \implies n_x = 3, \quad \forall x \in X.$$

Mặt khác

$$\sum_{x \in X} n_x = \sum_{x \in X} \binom{n_x}{2} = 495 \implies \sum_{x \in X} n_x^2 = 3 \times 495.$$

Đặt $$n = \lvert X\rvert$$, theo bất đẳng thức Cauchy - Schwarz thì

$$\left(\sum_{x \in X} 1 \cdot n_x\right)^2 \le \left(\sum_{x \in X} 1\right)\left(\sum_{x \in X} n_x^2\right) \implies 495^2 \le n \times 3 \times 495 \implies n \ge 165.$$

Để kết thúc bài toán, ta chỉ ra một thuật xây dựng. Coi 11 tập hợp là 11 mặt phẳng trong $$\mathbb{R}^3$$, trong đó không có hai mặt phẳng nào song song với nhau. Khi đó ba mặt phẳng tùy ý cắt nhau tại một điểm. Tổng số giao điểm đạt được là

$$\binom{11}{3} = 165$$

là các điểm trong tập $$X$$. $$\square$$

**Ví dụ 2.27 (USA TST 2005).** Cho $$n$$ là số nguyên dương lớn hơn 1. Với mỗi số nguyên dương $$m$$, đặt $$X_m = \{1, 2, \dots, mn\}$$. Giả sử tồn tại một họ $$\mathcal{F} = \{A_1, A_2, \dots, A_{2n}\}$$ gồm $$2n$$ tập con của $$X_m$$ sao cho

1. $$\lvert A_i\rvert = m$$, $$\forall i = 1, 2, \dots, 2n$$;
2. $$\lvert A_i \cap A_j\rvert \le 1$$, $$\forall 1 \le i < j \le 2n$$;
3. Mỗi phần tử của $$X_m$$ đều nằm trong đúng hai tập hợp thuộc $$\mathcal{F}$$.

Tìm giá trị lớn nhất của $$m$$ theo $$n$$.

**Chứng minh.** Với mỗi $$i \in X_{mn}$$, đặt

$$n_i = \lvert \{j \in \{1, 2, \dots, 2n\} \mid i \in A_j\}\rvert.$$

Khi đó, theo giả thiết thứ 3 thì $$n_i = 2$$, $$\forall i = 1, 2, \dots, mn$$. Mặt khác, sử dụng giả thiết thứ 2 thì

$$\sum_{i=1}^{mn} \binom{n_i}{2} = \sum_{1 \le i < j \le mn} \lvert A_i \cap A_j\rvert \le \sum_{1 \le i < j \le mn} 1 = \binom{2n}{2}.$$

Từ đây suy ra

$$mn \le \binom{2n}{2} \implies m \le 2n - 1.$$

Mặt khác, ta lấy $$2n$$ đường thẳng trong $$\mathbb{R}^2$$, trong đó không có hai đường thẳng nào song song. Tổng số giao điểm của các cặp đường thẳng này là

$$\binom{2n}{2} = n(2n - 1) = n \cdot m$$

là các phần tử của $$X_{mn}$$. Khi đó mỗi tập $$A_i$$ chứa $$2n - 1$$ giao điểm trên đường thẳng $$i$$. Nhận thấy các tập $$A_i$$ thỏa mãn điều kiện bài toán. Vậy giá trị lớn nhất của $$m$$ là $$2n - 1$$. $$\square$$

**Ví dụ 2.28.** Tìm số nguyên dương $$n$$ lớn nhất sao cho tồn tại $$n$$ tập hợp $$A_1, A_2, \dots, A_n$$ thỏa mãn

$$\begin{cases} \lvert A_i\rvert = 4, & \forall i = 1, 2, \dots, n \\ \lvert A_i \cap A_j\rvert = 1, & \forall 1 \le i < j \le n \\ \lvert A_1 \cup A_2 \cup \dots \cup A_n\rvert = n. \end{cases}$$

**Chứng minh.**

1. Đặt $$A_1 \cup A_2 \cup \dots \cup A_n = \{1, 2, \dots, n\}$$. Với mỗi $$i \in \{1, 2, \dots, n\}$$, đặt

$$n_i = \lvert \{j \in \{1, 2, \dots, n\} \mid i \in A_j\}\rvert.$$

Khi đó ta có

$$\sum_{i=1}^{n} n_i = \lvert A_1\rvert + \dots + \lvert A_n\rvert = 4n. \quad (*)$$

Dẫn đến với mỗi $$i$$, thì trung bình nó xuất hiện trong 4 tập hợp $$A_j$$.

2. Giả sử tồn tại một phần tử, không mất tính tổng quát, giả sử là 1 nằm trong nhiều hơn 4 tập hợp. Không mất tính tổng quát, giả sử là $$A_1, A_2, \dots, A_5$$.
   - Vì $$\lvert A_i \cap A_j\rvert = 1$$, $$\forall 1 \le i < j \le 5$$ và ta luôn có $$A_i \cap A_j = \{1\}$$, $$\forall 1 \le i < j \le 5$$, nên $$3 \times 5 = 15$$ phần tử còn lại của các tập $$A_1, A_2, A_3, A_4, A_5$$ phải khác nhau.
   - Ngoài ra 1 không thể nằm trong tất cả các tập hợp $$A_1, \dots, A_n$$, vì nếu không áp dụng lập luận trên thì

$$3 \times n = 3n$$

phần tử còn lại trong các tập $$A_1, \dots, A_n$$ phải phân biệt. Nhưng khi đó thì

$$\lvert A_1 \cup A_2 \cup \dots \cup A_n\rvert = 3n + 1 > n,$$

mâu thuẫn.
   - Do đó tồn tại một tập hợp trong $$A_6, \dots, A_n$$ không chứa phần tử 1. Giả sử $$A_6 \cap A_i$$ ($$i = 1, 2, \dots, 5$$) là các tập phân biệt. Nếu ngược lại, giả sử

$$A_6 \cap A_1 = A_6 \cap A_2 = \{b\}$$

thì $$b \ne 1$$ do $$1 \notin A_6$$. Nhưng khi đó thì $$b \in A_1$$, $$b \in A_2$$, mâu thuẫn với ý đầu tiên. Từ đây dẫn đến tập $$A_6$$ phải có ít nhất 5 phần tử, mâu thuẫn với giả thiết.

Vậy mỗi phần tử nằm trong không quá 4 tập hợp. Ngoài ra nếu có một phần tử nào đó nằm trong ít hơn 4 tập hợp, theo $$(*)$$ phải có một phần tử nằm trong $$> 4$$ tập hợp, dẫn đến mâu thuẫn. Vậy một phần tử xuất hiện trong đúng 4 tập hợp $$A_j$$.

3. Giả sử 1 nằm trong $$A_1, A_2, A_3, A_4$$. Khi đó, giả sử

$$A_1 = \{1, 2, 3, 4\}, \quad A_2 = \{1, 5, 6, 7\},$$
$$A_3 = \{1, 8, 9, 10\}, \quad A_4 = \{1, 11, 12, 13\}.$$

Khi đó $$n \ge 13$$.

4. Nếu $$n \ge 14$$ thì phần tử 14 nằm trong một tập hợp, giả sử $$A_5$$. Khi đó 3 phần tử còn lại của $$A_5$$ sẽ nằm trong các tập $$A_1, A_2, A_3$$. Dẫn đến $$A_5$$ và $$A_4$$ không có phần tử chung, mâu thuẫn.

5. Vậy $$n$$ lớn nhất là 13, và dưới đây là 13 tập hợp thỏa mãn

$$\begin{aligned}
A_1 &= \{1, 2, 3, 4\}, & A_2 &= \{1, 5, 6, 7\}, & A_3 &= \{1, 8, 9, 10\}, \\
A_4 &= \{1, 11, 12, 13\}, & A_5 &= \{2, 5, 8, 11\}, & A_6 &= \{2, 6, 9, 12\}, \\
A_7 &= \{2, 7, 10, 13\}, & A_8 &= \{3, 5, 10, 12\}, & A_9 &= \{3, 6, 8, 13\}, \\
A_{10} &= \{3, 7, 9, 11\}, & A_{11} &= \{4, 5, 9, 13\}, & A_{12} &= \{4, 6, 10, 11\}, \\
A_{13} &= \{4, 7, 8, 12\}.
\end{aligned}$$

**Ví dụ 2.29 (China 1999).** Cho $$n$$ nguyên dương và $$X$$ là một tập hợp với $$\lvert X\rvert = n$$. Gọi $$A_1, A_2, \dots, A_n$$ là các tập con của $$X$$ sao cho

$$\lvert A_i\rvert \ge 2, \quad \forall i = 1, 2, \dots, n.$$

Giả sử rằng với mỗi tập con $$A_0 \subset X$$, $$\lvert A_0\rvert = 2$$ thì tồn tại duy nhất một chỉ số $$i$$ sao cho

$$A_0 \subseteq A_i.$$

Chứng minh rằng

$$A_i \cap A_j \ne \emptyset, \quad \forall 1 \le i < j \le n.$$

**Chứng minh.**

1. Vì mỗi tập con, giả sử $$\{a, b\}$$ của $$X$$ thì tồn tại duy nhất một chỉ số $$i$$ sao cho $$\{a, b\} \subseteq A_i$$ và mỗi tập con chứa hai phần tử của $$A_i$$ thì không thể là tập con của một tập $$A_j$$ nào khác. Do đó

$$\sum_{i=1}^{n} \binom{\lvert A_i\rvert}{2} = \binom{n}{2}. \quad (1)$$

2. Đặt $$X = \{x_1, x_2, \dots, x_n\}$$. Với mỗi $$i \in \{1, 2, \dots, n\}$$, ký hiệu

$$n_i = \lvert \{j \in \{1, 2, \dots, n\} \mid x_i \in A_j\}\rvert.$$

Khi đó

$$\sum_{i=1}^{n} n_i = \sum_{i=1}^{n} \lvert A_i\rvert. \quad (2)$$

Mặt khác:
- Mỗi phần tử $$x_i \in X$$ sẽ nằm trong $$n_i$$ tập hợp. Do đó mỗi phần tử $$x_i$$ sẽ xuất hiện trong $$\binom{n_i}{2}$$ tập giao.
- Xét một tập giao, giả sử $$\{x_i, x_t\} = A_r \cap A_s$$. Khi đó cả $$x_i$$ và $$x_t$$ đều được tính trong tập giao này. Do đó

$$\sum_{i=1}^{n} \binom{n_i}{2} = \sum_{1 \le i < j \le n} \lvert A_i \cap A_j\rvert. \quad (3)$$

3. Theo giả thiết bài toán, thì $$\lvert A_i \cap A_j\rvert \le 1$$. Và kết luận bài toán cần chứng minh $$\lvert A_i \cap A_j\rvert = 1$$. Khi đó $$(3)$$ trở thành

$$\sum_{i=1}^{n} \binom{n_i}{2} = \binom{n}{2}.$$

Từ đây theo $$(1)$$, $$(2)$$ và đẳng thức trên ta được

$$\sum_{i=1}^{n} \binom{\lvert A_i\rvert}{2} = \sum_{i=1}^{n} \binom{n_i}{2}, \qquad \sum_{i=1}^{n} n_i = \sum_{i=1}^{n} \lvert A_i\rvert$$

dẫn đến kết luận bài toán đưa về chứng minh

$$\sum_{i=1}^{n} n_i^2 = \sum_{i=1}^{n} \lvert A_i\rvert^2. \quad (*)$$

4. Với mỗi phần tử $$x_i \in X$$, xét tập $$A_j$$ mà $$x_i \notin A_j$$. Giả sử $$A_j = \{y_1, y_2, \dots, y_s\}$$. Khi đó mỗi tập hợp chứa 2 phần tử sau đây

$$\{x_i, y_1\}, \{x_i, y_2\}, \dots, \{x_i, y_s\}$$

là tập con của các tập, chẳng hạn $$A_1, A_2, \dots, A_s$$ (lưu ý không thể xảy ra $$\{x_i, y_1\}, \{x_i, y_2\}$$ cùng thuộc vào một tập, chẳng hạn $$A_1$$. Vì khi đó $$\{y_1, y_2\}$$ cũng là tập con của $$A_1$$, mâu thuẫn với giả thiết. Điều này đúng cho tất cả các tập còn lại). Từ đây suy ra $$x_i$$ thuộc vào $$s = \lvert A_j\rvert$$ tập hợp $$A_1, A_2, \dots, A_s$$ (dĩ nhiên $$x_i$$ còn thuộc vào một số tập khác nữa). Điều này chứng tỏ nếu $$x_i \notin A_j$$ thì

$$n_i \ge \lvert A_j\rvert \implies \frac{n_i}{n - n_i} \ge \frac{\lvert A_j\rvert}{n - \lvert A_j\rvert}.$$

5. Số tập hợp $$A_j$$ không chứa $$x_i$$ là $$n - n_i$$. Do đó

$$\sum_{j \mid x_i \notin A_j} \frac{n_i}{n - n_i} = (n - n_i) \cdot \frac{n_i}{n - n_i} = n_i.$$

Do đó

$$\begin{aligned}
\sum_{i=1}^{n} n_i &= \sum_{i=1}^{n} \sum_{j \mid x_i \notin A_j} \frac{n_i}{n - n_i} \\
&\ge \sum_{i=1}^{n} \sum_{j \mid x_i \notin A_j} \frac{\lvert A_j\rvert}{n - \lvert A_j\rvert} \\
&= \sum_{j=1}^{n} \sum_{i \mid x_i \notin A_j} \frac{\lvert A_j\rvert}{n - \lvert A_j\rvert} \\
&= \sum_{j=1}^{n} \lvert A_j\rvert.
\end{aligned}$$

Nhưng theo $$(2)$$ đẳng thức phải xảy ra trong ước lượng trên. Do đó $$n_i = \lvert A_j\rvert$$. Từ đây suy ra

$$\begin{aligned}
\sum_{i=1}^{n} (n - n_i)n_i &= \sum_{i=1}^{n} \sum_{j \mid x_i \notin A_j} n_i \\
&= \sum_{i=1}^{n} \sum_{j \mid x_i \notin A_j} \lvert A_j\rvert \\
&= \sum_{j=1}^{n} \sum_{i \mid x_i \notin A_j} \lvert A_j\rvert \\
&= \sum_{j=1}^{n} (n - \lvert A_j\rvert)\lvert A_j\rvert
\end{aligned}$$

từ đó $$(*)$$ được chứng minh. Bài toán kết thúc. $$\square$$

### 2.5. Xây dựng – Quy nạp – Truy hồi

**Ví dụ 2.30.** Cho $$n$$ nguyên dương và tập hợp $$M = \{1, 2, \dots, 20\}$$. Gọi $$A_1, A_2, \dots, A_n$$ là các tập con phân biệt khác rỗng của $$M$$ sao cho

$$\lvert A_i \cap A_j\rvert \le 2, \quad \forall 1 \le i < j \le n.$$

Tìm giá trị lớn nhất của $$n$$.

**Chứng minh.**

1. Giả sử $$A_1, A_2, \dots, A_n$$ là các tập con của $$M$$ thỏa mãn điều kiện bài toán. Nếu một trong các tập $$A_1, A_2, \dots, A_n$$ có ít nhất 4 phần tử, không mất tính tổng quát, giả sử $$\lvert A_1\rvert \ge 4$$. Gọi $$a$$ là một phần tử trong $$A_1$$.
   - Khi đó $$A_1 \setminus \{a\}$$ là tập có ít nhất ba phần tử. Do $$\lvert A_1 \cap A_i\rvert \le 2$$, $$\forall i = 2, 3, \dots, n$$ nên tập $$A_1 \setminus \{a\}$$ phải phân biệt với tất cả các tập $$A_2, \dots, A_n$$ (vì nếu $$A_1 \setminus \{a\} \equiv A_i$$ nào đó, thì $$(A_1 \setminus \{a\}) \cap A_i = A_1 \setminus \{a\}$$ có ít nhất ba phần tử. Khi đó $$A_1 \cap A_i$$ cũng có ít nhất ba phần tử, vô lý).
   - Ngoài ra

$$\lvert (A_1 \setminus \{a\}) \cap A_j\rvert \le \lvert A_1 \cap A_j\rvert \le 2, \quad \forall j = 2, 3, \dots, n.$$

2. Từ các kết quả trên, nếu thay $$A_1$$ bởi $$A_1 \setminus \{a\}$$ thì hệ tập hợp

$$A_1 \setminus \{a\}, A_2, A_3, \dots, A_n$$

vẫn thỏa mãn bài toán. Hệ mới này có cùng số tập hợp với hệ ban đầu, nhưng số phần tử trong một tập hợp giảm đi 1 so với số phần tử trong tập hợp của hệ ban đầu. Cứ tiếp tục quá trình này, ta thu được dãy tập hợp $$A_1^*, \dots, A_n^*$$ thỏa mãn bài toán và

$$\lvert A_i^*\rvert \le 3, \quad \forall i = 1, 2, \dots, n.$$

Tức là các tập hợp này, mỗi tập hợp chỉ có tối đa ba phần tử. Do đó

$$n \le \binom{20}{1} + \binom{20}{2} + \binom{20}{3} = 1350.$$

3. Tiếp theo, tổng số các tập con chứa 1 phần tử, chứa 2 phần tử, chứa 3 phần tử của $$M$$ là

$$\binom{20}{1} + \binom{20}{2} + \binom{20}{3} = 1350$$

và tất cả các tập này thỏa mãn điều kiện bài toán (rõ ràng hai tập phân biệt bất kỳ trong các tập này có giao không vượt quá 2 phần tử). Do đó $$n = 1350$$ đạt được.

Từ đó suy ra giá trị lớn nhất của $$n$$ là $$n = 1350$$. $$\square$$

**Ví dụ 2.31 (Indian 2014).** Cho số tự nhiên $$n$$ và $$X = \{1, 2, \dots, n\}$$. Với hai tập con $$A$$ và $$B$$ của $$X$$, ký hiệu

$$A \Delta B = \{i \in X \mid i \in (A \setminus B) \cup (B \setminus A)\}.$$

Gọi $$\mathcal{F}$$ là một họ các tập con của $$X$$ sao cho với mọi $$A, B \in \mathcal{F}$$ thì

$$\lvert A \Delta B\rvert \ge 2.$$

Chứng minh rằng $$\lvert \mathcal{F}\rvert \le 2^{n-1}$$ và tìm tất cả các họ $$\mathcal{F}$$ có $$2^{n-1}$$ phần tử.

**Chứng minh.**

1. Với mỗi tập con $$A \subset \{1, 2, \dots, n - 1\}$$, thì trong cặp tập hợp $$(A, A \cup \{n\})$$, tối đa một tập hợp thuộc vào $$\mathcal{F}$$. Thật vậy vì

$$A \setminus (A \cup \{n\}) = \emptyset, \quad (A \cup \{n\}) \setminus A = \{n\} \implies A \Delta (A \cup \{n\}) = \{n\}.$$

Mặt khác, ta có tối đa $$2^{n-1}$$ cặp tập hợp $$(A, A \cup \{n\})$$. Do đó tập $$\mathcal{F}$$ có tối đa $$2^{n-1}$$ phần tử.

2. Tiếp theo ta chứng minh bằng quy nạp theo $$n$$ là nếu $$\lvert \mathcal{F}\rvert = 2^{n-1}$$ thì $$\mathcal{F}$$ hoặc chứa tất cả các tập con chứa số chẵn phần tử hoặc $$\mathcal{F}$$ chứa tất cả các tập hợp chứa số lẻ phần tử.
   - Kết quả hiển nhiên đúng với $$n = 1$$.
   - Giả sử kết quả đúng đến $$n = m - 1$$, với $$m$$ nguyên dương lớn hơn 1. Xét trường hợp với $$n = m$$. Đặt

$$\mathcal{F}_1 = \{A \in \mathcal{F} \mid m \in A\}, \qquad \mathcal{F}_2 = \{A \in \mathcal{F} \mid m \notin A\}.$$

Theo giả thiết quy nạp, tập $$\mathcal{F}_2$$ có nhiều nhất $$2^{m-2}$$ phần tử.
   - Với mỗi tập hợp $$A \in \mathcal{F}_1$$, ta xét tập hợp mới $$A \setminus \{m\}$$. Khi đó

$$\mathcal{F}_3 = \{A \setminus \{m\} \mid A \in \mathcal{F}_1\}.$$

Khi đó tập $$\mathcal{F}_3$$ cũng thỏa mãn yêu cầu bài toán và theo giả thiết quy nạp thì lại có $$\lvert \mathcal{F}_3\rvert \le 2^{m-2}$$. Nhưng

$$\lvert \mathcal{F}_2\rvert = \lvert \mathcal{F}_3\rvert \le 2^{m-2} \implies \lvert \mathcal{F}\rvert = \lvert \mathcal{F}_1\rvert + \lvert \mathcal{F}_2\rvert \le 2^{m-2} + 2^{m-2} = 2^{m-1}.$$

Do đó nếu $$\lvert \mathcal{F}\rvert = 2^{m-1}$$ thì $$\lvert \mathcal{F}_1\rvert = \lvert \mathcal{F}_2\rvert = 2^{m-2}$$. Nhưng khi đó lại theo giả thiết quy nạp, họ $$\mathcal{F}_2$$ chứa tất cả các tập con của $$\{1, 2, \dots, m - 1\}$$ với, giả sử, số chẵn phần tử. Khi đó $$\mathcal{F}_1$$ chứa tất cả các tập con của $$\{1, 2, \dots, m\}$$, chứa $$m$$, dạng $$A \cup \{m\}$$. Tuy nhiên $$A$$ không thể thuộc vào $$\mathcal{F}_2$$, vì nếu không thì cả $$A$$, $$A \cup \{m\}$$ đều thuộc vào $$\mathcal{F}$$, vô lý. Khi đó $$A$$ phải có số lẻ phần tử, $$A \subset \{1, 2, \dots, m - 1\}$$, và $$\lvert \mathcal{F}_1\rvert = 2^{m-2}$$ nên $$A$$ phải chạy trên tất cả các tập có số lẻ phần tử. Do đó $$\mathcal{F}_1$$ cũng chứa các tập có số chẵn phần tử. Vậy $$\mathcal{F}$$ chứa tất cả các tập hợp có số chẵn phần tử. Tương tự khi $$\mathcal{F}_2$$ chứa tất cả các tập có số lẻ phần tử.

Bài toán được chứng minh. $$\square$$

**Ví dụ 2.32 (Bankal 2012).** Cho $$n$$ là số nguyên dương. Đặt tập hợp $$P_n = \{2^n, 2^{n-1} \cdot 3, 2^{n-2} \cdot 3^2, \dots, 3^n\}$$. Với mỗi tập con $$X$$ của $$P_n$$, đặt $$S_X$$ là tổng tất cả các phần tử trong $$X$$, ở đây $$S_{\emptyset} = 0$$. Cho $$y$$ là một số thực thỏa mãn điều kiện $$0 \le y \le 3^{n+1} - 2^{n+1}$$. Chứng minh rằng tồn tại một tập con $$Y$$ của $$P_n$$ thỏa mãn điều kiện

$$0 \le y - S_Y < 2^n.$$

**Giải.** Ta có

$$\begin{aligned}
S_{P_n} &= 3^n + 3^{n-1} \cdot 2 + \dots + 3^2 \cdot 2^{n-2} + 3 \cdot 2^{n-1} + 2^n \\
&= (3 - 2)(3^n + 3^{n-1} \cdot 2 + \dots + 3^2 \cdot 2^{n-2} + 3 \cdot 2^{n-1} + 2^n) \\
&= 3^{n+1} - 2^{n+1}.
\end{aligned}$$

Bằng cách chia các phần tử của $$P_n$$ cho $$2^n$$ ta đưa bài toán về dạng tương đương như sau:

> Cho $$n$$ là số nguyên dương, $$a = \frac{3}{2}$$, và $$Q_n = \{1, a, a^2, \dots, a^n\}$$. Chứng tỏ rằng với mỗi giá trị của $$x$$ thỏa mãn $$0 \le x \le 1 + a + a^2 + \dots + a^n$$, luôn tồn tại một tập con $$X$$ của $$Q_n$$ sao cho $$0 \le x - S_X < 1$$.

Ta chứng minh bằng quy nạp theo $$n$$. Khi $$n = 1$$ thì $$S_{\emptyset} = 0$$, $$S_{\{1\}} = 1$$, $$S_{\{a\}} = \frac{3}{2}$$, $$S_{\{1, a\}} = \frac{5}{2}$$. Từ đây kiểm chứng thấy ngay là nếu $$x$$ là một số thực thỏa $$0 \le x \le \frac{5}{2}$$ thì luôn có một tập con $$X$$ của $$Q_1$$ thỏa yêu cầu.

Giả sử kết quả bài toán đúng đến số nguyên dương $$n$$. Xét $$x$$ là một số thực với $$0 \le x \le 1 + a + a^2 + \dots + a^n + a^{n+1}$$.

- Nếu $$0 \le x \le 1 + a + a^2 + \dots + a^n$$ thì theo giả thiết quy nạp tồn tại tập con $$X \subset Q_n \subset Q_{n+1}$$ thỏa $$0 \le x - S_X < 1$$.
- Xét với $$x > 1 + a + a^2 + \dots + a^n = \frac{a^{n+1} - 1}{a - 1}$$, khi đó vì

$$\begin{aligned}
\frac{a^{n+1} - 1}{a - 1} &= \frac{a^{n+1} - 1}{\frac{3}{2} - 1} = 2\left(a^{n+1} - 1\right) \\
&= a^{n+1} + (a^{n+1} - 2) > a^{n+1} + a^2 - 2 = a^{n+1} + \frac{1}{4} > a^{n+1}
\end{aligned}$$

nên

$$0 < (x - a^{n+1}) \le 1 + a + a^2 + \dots + a^n.$$

Theo giả thiết quy nạp, tồn tại tập con $$X \subset Q_n$$ thỏa mãn

$$0 \le (x - a^{n+1}) - S_X < 1 \implies 0 \le x - S_{X'} < 1$$

với

$$X' = X \cup \{a^{n+1}\} \subset Q_{n+1}.$$

Bài toán được chứng minh. $$\square$$

**Ví dụ 2.33 (Romania, grade 9, final round).** Cho $$p, q$$ là hai số nguyên dương, $$p \ge 2$$, $$q \ge 2$$. Một tập hữu hạn $$X$$ gọi là có tính chất $$(S)$$ nếu: với bất kỳ cách chọn $$p$$ tập con $$B_i \subset X$$, $$i = 1, 2, \dots, p$$, không nhất thiết phân biệt, mỗi tập có $$q$$ phần tử, thì luôn tồn tại tập con $$Y \subset X$$ có $$p$$ phần tử, sao cho

$$\lvert Y \cap B_i\rvert \le 2, \quad \forall i = 1, 2, \dots, p.$$

Chứng minh rằng:

1. Mọi tập $$X$$ có $$pq - q$$ phần tử đều không có tính chất $$(S)$$.
2. Mọi tập hợp $$X$$ có $$pq - q + 1$$ phần tử đều có tính chất $$(S)$$.

**Chứng minh.**

1. Nếu $$X$$ có $$pq - q = (p - 1)q$$ phần tử, khi đó ta chọn $$p - 1$$ tập, mỗi tập có $$q$$ phần tử (là phân hoạch của $$X$$) như sau

$$B_1 = \{1, 2, \dots, q\}, \quad B_2 = \{q + 1, q + 2, \dots, 2q\}, \quad \dots, \quad B_{p-1} = \{(p - 2)q + 1, \dots, (p - 1)q\},$$

và tập $$B_p$$ là một tập tùy ý có $$q$$ phần tử. Khi đó, theo nguyên lý Dirichlet, thì với mọi tập $$Y$$ có $$p$$ phần tử trong $$X$$, sẽ tồn tại ít nhất một tập $$B_i$$ ($$i \in \{1, 2, \dots, p - 1\}$$) sao cho giao của nó với $$Y$$ có $$\ge 2$$ phần tử. Vậy tập $$X$$ không có tính chất $$(S)$$.

2. Bây giờ với mỗi $$i$$ cho trước, nhận xét tập

$$\bigcup_{j \ne i} B_j$$

có $$\le (p - 1)q$$ phần tử. Trong khi đó tập $$X$$ có $$pq - q + 1 = (p - 1)q + 1$$ phần tử. Do đó ta tìm được ít nhất một phần tử của tập $$X$$ mà nó không nằm trong mọi tập $$B_j$$, với mọi $$j \ne i$$.
   - Với $$i = 1$$, sử dụng lập luận trên, ta tìm được phần tử $$x_1$$ mà $$x_1 \notin B_j$$, $$\forall j = 2, \dots, p$$. Nếu $$x_1 \in B_1$$, ta tiếp tục qua bước 2; nếu $$x_1 \notin B_1$$, ta xây dựng tập $$B_1$$ mới bằng cách bỏ ra khỏi $$B_1$$ một phần tử $$y_1$$, và thêm vào tập $$B_1$$ phần tử $$x_1$$. Dĩ nhiên phần tử $$y_1$$ vẫn là phần tử trong $$X$$.
   - Tiếp tục với $$i = 2$$, lưu ý tập $$B_1$$ sử dụng bây giờ là tập $$B_1$$ "mới". Lại sử dụng lập luận trên, ta tìm được phần tử $$x_2$$ mà $$x_2$$ không nằm trong bất cứ tập $$B_1, B_3, B_4, \dots, B_p$$. Khi đó $$x_2 \ne x_1$$ (vì $$x_1 \in B_1$$, $$x_2 \notin B_1$$). Nếu $$x_2 \in B_2$$ ta tiếp tục quy trình; nếu $$x_2 \notin B_2$$, ta xây dựng tập $$B_2$$ mới bằng cách bỏ ra khỏi $$B_2$$ một phần tử $$y_2$$, và thêm vào tập $$B_2$$ phần tử $$x_2$$.

3. Cứ tiếp tục quy trình này đến bước $$p$$, ta sẽ tìm được tập $$Y = \{x_1, x_2, \dots, x_p\}$$. Tập $$Y$$ giao với mỗi tập $$B_i$$ "mới" chính xác một phần tử, đó là $$x_i$$. Bây giờ thay ngược trở lại $$x_i$$ bởi $$y_i$$ ta quay trở lại tập $$B_i$$ "cũ". Nếu $$y_i \notin Y$$ thì $$Y \cap B_i = \emptyset$$, còn nếu $$y_i \in Y$$ thì $$Y \cap B_i = \{y_i\}$$. $$\square$$

**Ví dụ 2.34 (China TST 2015).** Cho $$X$$ là một tập khác rỗng và $$A_1, A_2, \dots, A_n$$ là $$n$$ tập con của $$X$$ sao cho

1. $$\lvert A_i\rvert \le 3$$, $$\forall i = 1, 2, \dots, n$$;
2. Bất kỳ một phần tử nào của $$X$$ cũng nằm trong ít nhất 4 tập trong số $$A_1, A_2, \dots, A_n$$.

Chứng minh rằng có thể chọn $$\left[\frac{3n}{7}\right]$$ tập hợp trong số các tập $$A_1, A_2, \dots, A_n$$ mà hợp của chúng bằng $$X$$.

**Chứng minh.** Kết luận bài toán yêu cầu chọn được một số tập hợp, hợp lại bằng $$X$$, do đó ta sẽ:

1. Chọn tập đầu tiên có 3 phần tử, giả sử $$A_1$$, $$\lvert A_1\rvert = 3$$. Sau đó, ta chọn tiếp tập $$A_2$$ mà $$\lvert A_2\rvert = 3$$ và $$A_2 \cap A_1 = \emptyset$$. Sau khi chọn được tập $$A_2$$, ta chọn tiếp tập $$A_3$$ mà $$\lvert A_3\rvert = 3$$ và $$A_3 \cap A_1 = \emptyset$$, $$A_3 \cap A_2 = \emptyset$$, cứ tiếp tục như vậy đến khi không thể chọn thêm được tập nào nữa vào trong hệ. Trong tất cả các cách lựa chọn các tập hợp trong $$A_1, A_2, \dots, A_n$$, ta chọn ra hệ tập hợp $$S_3$$ **cực đại**, giả sử $$S_3 = \{A_1, A_2, \dots, A_i\}$$ ($$i \le n$$) (tức là họ $$S_3$$ chứa nhiều tập hợp nhất có thể có) mà $$\lvert A_t\rvert = 3$$, $$\forall t = 1, 2, \dots, i$$ và $$A_r \cap A_s = \emptyset$$, $$\forall 1 \le r < s \le i$$ (điều này có nghĩa, mỗi lần bổ sung một tập hợp vào $$S_3$$ thì tập $$X_3$$ có số lượng phần tử tăng lên 3).

![Minh họa chọn họ S_3 cực đại trong X](/public/epsilon/so-03/figures/fig9-8.svg)

Đặt $$X_3 = \bigcup_{A_r \in S_3} A_r$$. Do tính tối đại của tập $$S_3$$, nên với bất kỳ tập hợp $$A_j$$ ($$j > i$$) thì

$$\lvert A_j \cap (X \setminus X_3)\rvert \le 2$$

vì nếu không thì ta tiếp tục bổ sung $$A_j$$ vào tập $$S_3$$, mâu thuẫn với tính tối đại của $$S_3$$. Và khi đó

$$\lvert X_3\rvert = 3i.$$

2. Bây giờ ta tiếp tục chọn họ $$S_2$$ **cực đại** chứa các tập $$A_j$$ còn lại trong số $$A_{i+1}, \dots, A_n$$, sao cho **mỗi lần thêm một tập hợp vào họ $$S_2$$, thì số lượng phần tử trong hợp của chúng tăng lên 2**. Không mất tính tổng quát, giả sử

$$S_2 = \{A_{i+1}, A_{i+2}, \dots, A_j\}.$$

![Minh họa các họ S_3, S_2, S_1 trong X](/public/epsilon/so-03/figures/fig9-9.svg)

Đặt

$$X_2 = \bigcup_{A_r \in S_2} A_r \cap (X \setminus X_3)$$

thì theo cách xác định của $$S_2$$ ta có $$\lvert X_2\rvert = 2j$$ và theo tính tối đại của tập $$S_2$$ thì

$$\lvert A_t \cap (X \setminus (X_2 \cup X_3))\rvert \le 1, \quad \forall t = j + 1, \dots, n.$$

3. Bây giờ ta tiếp tục chọn họ $$S_1$$ chứa các tập $$A_s$$ còn lại trong số $$A_{j+1}, \dots, A_n$$, sao cho **mỗi lần thêm một tập hợp vào họ $$S_1$$, thì số lượng phần tử trong hợp của chúng tăng lên 1 và dĩ nhiên các tập hợp trong họ $$S_1$$ chứa hết tất cả các phần tử của $$X \setminus (X_3 \cup X_2) = X_1$$**. Không mất tính tổng quát, giả sử

$$S_1 = \{A_{j+1}, A_{j+2}, \dots, A_k\}.$$

4. Khi đó $$\lvert X\rvert = \lvert X_1\rvert + \lvert X_2\rvert + \lvert X_3\rvert = 3i + 2j + k$$, $$X = X_1 \cup X_2 \cup X_3$$ và

$$\lvert S_3\rvert + \lvert S_2\rvert + \lvert S_1\rvert = i + j + k = m.$$

Ta cần chứng minh $$m \le \frac{3n}{7}$$.
   - Vì mỗi phần tử trong $$X_1$$ nằm trong ít nhất 4 tập hợp, nhưng do $$\lvert A_r \cap X_1\rvert \le 1$$, $$\forall r = j + 1, \dots, n$$ nên

$$n \ge i + j + 4k. \quad (1)$$

   - Mỗi phần tử trong $$X_1 \cup X_2$$ xuất hiện ít nhất trong 4 tập hợp, nhưng do $$\lvert A_r \cap (X_1 \cup X_2)\rvert \le 2$$, $$\forall r = i + 1, \dots, n$$ nên

$$n \ge i + \frac{4(2j + k)}{2} = i + 4j + 2k. \quad (2)$$

   - Mỗi phần tử trong $$X$$ xuất hiện ít nhất trong 4 tập hợp, và $$\lvert A_r \cap X\rvert \le 3$$, $$\forall r = 1, 2, \dots, n$$, do đó

$$n \ge \frac{4(3i + 2j + k)}{3}. \quad (3)$$

   - Lấy $$20 \times (1) + 12 \times (2) + 27 \times (3)$$ ta có

$$59n \ge 140(i + j + k) = 140m \implies m \le \frac{59n}{140} < \frac{3n}{7}.$$

Bài toán được chứng minh hoàn toàn. $$\square$$

**Ví dụ 2.35 (Romania TST 2006).** Cho $$n$$ là số nguyên dương. Một tập con $$S \subset \{0, 1, 2, \dots, 4n - 1\}$$ được gọi là tập rời rạc nếu với số $$k$$ bất kỳ, hai điều kiện sau được thỏa mãn:

1. Tập $$S \cap \{4k - 2, 4k - 1, 4k, 4k + 1, 4k + 2\}$$ có tối đa 2 phần tử.
2. Tập $$S \cap \{4k + 1, 4k + 2, 4k + 3\}$$ có tối đa 1 phần tử.

Hỏi tập $$\{0, 1, \dots, 4n - 1\}$$ có bao nhiêu tập con rời rạc?

**Chứng minh.**
- Ta diễn giải tập $$S$$: trong tập 5 số gồm 4 số chia hết cho 4, chia 4 dư 1, chia 4 dư 2, chia 4 dư 3 và thêm một số chia 4 dư 2 thì tập $$S$$ chứa tối đa 2 phần tử trong chúng. Trong một tập 3 số chia 4 dư 1, dư 2, dư 3 thì tập $$S$$ chứa tối đa một số. Rõ ràng hai số chia cho 4 dư 2 và dư 3 không thể cùng nằm trong tập $$S$$ (vì vi phạm điều kiện (ii)).
- Gọi $$S_n$$ là tập hợp chứa các tập con rời rạc của tập $$\{0, 1, 2, \dots, 4n - 1\}$$. Rõ ràng là các số có dạng $$4k + 1, 4k + 2$$ bị ràng buộc bởi hai điều kiện. Đây chính là cơ sở cho việc xây dựng công thức truy hồi.
- Gọi $$X_n$$ là tập hợp chứa các tập con của $$S_n$$ mà mỗi tập con của nó chứa phần tử $$4n - 1$$ (tức là các tập con của $$S_n$$ mà các tập con đó chứa phần tử chia 4 dư 3).
- Gọi $$Y_n$$ là tập hợp chứa các tập con của $$S_n$$ mà mỗi tập con của nó không chứa cả hai phần tử $$4n - 1$$ và $$4n - 2$$ (tức là chứa các tập con của $$S_n$$ mà mỗi tập con của nó không chứa hai phần tử chia 4 dư 2 và chia 4 dư 3, nghĩa là nó sẽ chứa các phần tử chia hết cho 4 hoặc chia 4 dư 1).
- Gọi $$Z_n$$ là tập hợp chứa các tập con của $$S_n$$ mà mỗi tập con của nó chứa phần tử $$4n - 2$$ (tức là chứa các tập con của $$S_n$$ mà các tập con đó chứa phần tử chia 4 dư 2).

Khi đó

$$\lvert S_n\rvert = \lvert X_n\rvert + \lvert Y_n\rvert + \lvert Z_n\rvert.$$

1. Xét tập hợp $$X_{n+1}$$ được xây dựng từ các tập hợp còn lại. Xét tập hợp $$\{1, 2, \dots, 4n - 2, 4n - 1, 4n, 4n + 1, 4n + 2, 4n + 3\}$$.
   - Từ tập $$X_n$$, khi đó ta chỉ có thể thêm vào mỗi tập của $$X_n$$ phần tử $$4n$$ hoặc không thêm vào, vì bản thân tập $$X_{n+1}$$ đã chứa phần tử $$4n + 3$$. Vậy đóng góp từ $$X_n$$ là $$2\lvert X_n\rvert$$.
   - Từ tập $$Y_n$$, ta cũng chỉ có thể thêm vào mỗi tập của $$Y_n$$ phần tử $$4n$$ hoặc không thêm vào. Vậy đóng góp từ $$Y_n$$ là $$2\lvert Y_n\rvert$$.
   - Từ tập $$Z_n$$, ta cũng chỉ có thể thêm vào mỗi tập của $$Z_n$$ phần tử $$4n$$ hoặc không thêm vào. Vậy đóng góp từ $$Z_n$$ là $$2\lvert Z_n\rvert$$.

Từ đó ta có quan hệ truy hồi

$$\lvert X_{n+1}\rvert = 2\lvert X_n\rvert + 2\lvert Y_n\rvert + 2\lvert Z_n\rvert = 2\lvert S_n\rvert \quad (1).$$

2. Xét tập hợp $$Y_{n+1}$$ được xây dựng từ các tập hợp còn lại:
   - Từ tập $$Y_n$$, khi đó ta có thể thêm vào mỗi tập con của $$Y_n$$ phần tử $$4n$$ hoặc $$4n + 1$$, thêm cả hai hoặc không thêm phần tử nào. Khi đó đóng góp là $$4\lvert Y_n\rvert$$.
   - Từ tập $$X_n$$, khi đó ta có thể thêm vào mỗi tập con của $$X_n$$ phần tử $$4n$$ hoặc $$4n + 1$$ nhưng không thể thêm đồng thời hai phần tử này, hoặc không thêm vào. Khi đó đóng góp là $$3\lvert X_n\rvert$$.
   - Từ tập $$Z_n$$, khi đó ta có thể thêm vào mỗi tập con của $$Z_n$$ phần tử $$4n$$ hoặc $$4n + 1$$ nhưng không thể thêm đồng thời hai phần tử này, hoặc không thêm vào. Khi đó đóng góp là $$3\lvert Z_n\rvert$$.

Từ đó ta có quan hệ hồi quy

$$\lvert Y_{n+1}\rvert = 3\lvert X_n\rvert + 4\lvert Y_n\rvert + 3\lvert Z_n\rvert \quad (2).$$

3. Tương tự ta cũng có

$$\lvert Z_{n+1}\rvert = 2\lvert X_n\rvert + 2\lvert Y_n\rvert + 2\lvert Z_n\rvert = 2\lvert S_n\rvert \quad (3).$$

Từ ba quan hệ $$(1)$$, $$(2)$$, $$(3)$$ ta có $$\lvert S_{n+1}\rvert = 7 \cdot \lvert S_n\rvert$$. Từ đó ta tính được

$$\lvert S_{n+1}\rvert = 7^n \cdot \lvert S_1\rvert = 8 \cdot 7^n. \quad \square$$

## 3. Bài tập vận dụng

**Bài tập 3.1 (Olympic KHTN lần 1).** Xét tập $$M = \{1, 2, 3, \dots, 10\}$$ và $$A_1, A_2, \dots, A_n$$ là dãy các tập con khác rỗng, phân biệt của $$M$$ sao cho

$$\lvert A_i \cap A_j\rvert \le 3, \quad \forall 1 \le i < j \le n.$$

Tìm giá trị lớn nhất của $$n$$.

*Đáp số:* $$n = 385$$.

**Bài tập 3.2 (Taiwan 1998).** Cho $$n \ge k \ge 3$$ và $$X = \{1, 2, \dots, n\}$$. Gọi $$\mathcal{F}_k$$ là một họ các $$k$$-tập của $$X$$ sao cho với mọi $$A, B \in \mathcal{F}_k$$ thì

$$\lvert A \cap B\rvert \le k - 2.$$

Chứng minh rằng tồn tại một tập con $$M_k$$ của $$X$$, $$\lvert M_k\rvert \ge [\log_2 n] + 1$$ sao cho $$M_k$$ không nhận bất cứ phần tử nào của $$\mathcal{F}_k$$ là tập con của nó.

**Bài tập 3.3 (THTT 444 - Trần Nam Dũng).** Cho 100 điểm $$A_1, A_2, \dots, A_{100}$$ nằm trong hình vuông $$ABCD$$ có cạnh bằng 1. Chứng minh rằng luôn tồn tại một tập con $$X$$ của $$E = \{1, 2, \dots, 100\}$$ gồm 50 phần tử sao cho

$$\left\lvert \sum_{i \in X} \overrightarrow{AA_i} - \sum_{i \in E \setminus X} \overrightarrow{AA_i}\right\rvert \le \sqrt{2}.$$

**Bài tập 3.4 (China 2006).** Cho trước số nguyên dương $$n \ge 2$$ và tập $$X$$ hữu hạn. Gọi $$B_1, B_2, \dots, B_n$$ là $$n$$ tập con tùy ý của $$X$$, mỗi tập chứa ít nhất hai phần tử. Tìm giá trị nhỏ nhất của $$\lvert X\rvert$$ sao cho tồn tại một tập con $$Y$$ của $$X$$ thỏa mãn hai điều kiện:

1. $$\lvert Y\rvert = n$$;
2. $$\lvert Y \cap B_i\rvert \le 1$$, $$\forall i = 1, 2, \dots, n$$.

*Đáp số:* $$\lvert X\rvert = 2n - 1$$.

**Bài tập 3.5 (Tuyển tập Olympic 30-4 năm 2007).** Cho $$A_1, A_2, \dots, A_{10}$$ là các tập hợp thỏa mãn điều kiện:

1. $$\lvert A_i\rvert = 8$$, $$\forall i = 1, 2, \dots, 10$$;
2. $$\lvert A_i \cap A_j\rvert = 1$$, $$\forall 1 \le i < j \le 10$$.

Chứng minh rằng $$\lvert A_1 \cup A_2 \cup \dots \cup A_{10}\rvert \ge 39$$.

**Bài tập 3.6 (Dan Schwarz).** Cho $$X$$ là một tập hợp. Gọi $$n$$ và $$m \ge 1$$ là các số nguyên không âm sao cho

$$\lvert X\rvert \ge m(n - 1) + 1.$$

Giả sử $$B_1, B_2, \dots, B_n$$ là $$n$$ tập con của $$X$$ sao cho $$\lvert B_i\rvert \le m$$, $$\forall i \in \{1, 2, \dots, n\}$$. Chứng minh rằng tồn tại một tập con $$Y$$ của $$X$$ sao cho $$\lvert Y\rvert = n$$ và $$\lvert Y \cap B_i\rvert \le 1$$, $$\forall i = 1, 2, \dots, n$$.

**Bài tập 3.7 (China 2010).** Cho số nguyên dương $$n \ge 2$$ và $$A_1, A_2, \dots, A_{2n}$$ là các tập con phân biệt của tập $$\{1, 2, \dots, n\}$$. Xác định giá trị lớn nhất của

$$\sum_{i=1}^{2n} \frac{\lvert A_i \cap A_j\rvert}{\lvert A_i\rvert \cdot \lvert A_j\rvert}.$$

*Đáp số:* $$\frac{1}{2}$$.

**Bài tập 3.8 (Chọn đội tuyển KHTN 2010).** Cho số nguyên dương $$n > 10$$. Tìm số nguyên dương $$m$$ lớn nhất thỏa mãn điều kiện: Tồn tại $$m$$ tập con $$A_j$$ của tập $$\{1, 2, \dots, 2n\}$$, mỗi tập con gồm $$n$$ phần tử sao cho

$$\lvert A_i \cap A_j \cap A_k\rvert \le 1, \quad \forall 1 \le i < j < k \le m.$$

*Đáp số:* $$m = 4$$.

**Bài tập 3.9 (China 2014).** Với các tập hợp khác rỗng $$S, T$$, ta định nghĩa hai tập

$$S + T = \{s + t \mid s \in S, t \in T\}, \qquad 2S = \{2s \mid s \in S\}.$$

Cho $$n$$ là số nguyên dương và $$A, B$$ là các tập con khác rỗng của $$\{1, 2, \dots, n\}$$. Chứng minh tồn tại một tập con $$D$$ của $$A + B$$ sao cho:

1. $$D + D \subseteq 2(A + B)$$;
2. $$\lvert D\rvert \ge \frac{\lvert A\rvert \cdot \lvert B\rvert}{2n}$$.

**Bài tập 3.10.** Cho $$n$$ và $$k$$ là các số nguyên dương sao cho $$n > k^2 - k + 1$$. Cho $$n$$ tập hợp, mỗi tập hợp có $$k$$ phần tử sao cho hai tập hợp tùy ý trong $$n$$ tập hợp đó đều có đúng một phần tử chung. Chứng minh $$n$$ tập hợp đó đều có một phần tử chung.

**Bài tập 3.11.** Cho $$k \ge 1$$ là một số tự nhiên. Tìm số tự nhiên nhỏ nhất $$n$$ sao cho với mọi tập gồm $$n$$ số nguyên luôn có 2 số mà tổng hoặc hiệu của chúng chia hết cho $$2k + 1$$.

**Bài tập 3.12.** Xác định số $$n$$ lớn nhất sao cho tồn tại các tập phân biệt $$S_1, S_2, \dots, S_n$$ thỏa mãn:

1. $$\lvert S_i \cup S_j\rvert \le 2006$$ với mọi $$1 \le i, j \le n$$.
2. $$S_i \cup S_j \cup S_k = \{1, 2, \dots, 2010\}$$ với mọi $$1 \le i < j < k \le n$$.

**Bài tập 3.13 (VMO 2004).** Cho tập $$A$$ gồm 16 số nguyên dương đầu tiên. Hãy tìm số nguyên dương $$k$$ nhỏ nhất có tính chất: trong mỗi tập con có $$k$$ phần tử của $$A$$ đều tồn tại hai số phân biệt $$a, b$$ sao cho $$a^2 + b^2$$ là số nguyên tố.

**Bài tập 3.14 (Stars of Mathematics 2014).** Cho các số nguyên dương $$M, m, n$$ thỏa mãn $$1 \le m \le n$$, $$1 \le M \le \frac{m(m + 1)}{2}$$ và $$A$$ là một tập con của $$\{1, 2, \dots, n\}$$ sao cho $$\lvert A\rvert = m$$. Chứng minh rằng tồn tại tập con $$B \subseteq A$$ sao cho

$$0 \le \sum_{b \in B} b - M \le n - m.$$

**Định lý 3.1 (Erdős).** Cho $$\mathcal{F}$$ là một họ các tập con của tập $$n$$ phần tử $$X$$ thỏa mãn:

1. $$\lvert \mathcal{F}\rvert \ge 2$$ và với mọi $$A \in \mathcal{F}$$ thì $$\lvert A\rvert \ge 2$$.
2. Với hai phần tử bất kỳ $$x, y \in X$$ tồn tại duy nhất $$A \in \mathcal{F}$$ để $$\{x, y\} \subseteq A$$.

Khi đó

$$\lvert \mathcal{F}\rvert \ge n.$$

## Tài liệu tham khảo

1. Một số định lý trong lý thuyết tập hợp cực trị, Vũ Thế Khôi, Bài giảng tại Viện Toán Học dành cho trường hè 2012.
2. *Combinatorial Mathematics*, Stefan H. M. van Zwam, Princeton University, 2013.
3. *Khoảng cách Hamming*, bài giảng trên mạng.
4. *Combinatorics of sets*, Po-Shen Loh, June 2013.
5. *Combinatorial problems in Mathematical Competitions*, Yao Zhang, World Scientific, 2011.
6. Đề thi học sinh giỏi các nước trên trang mathlinks.ro.
