---
layout: epsilon_article
issue_slug: "so-13"
slug: "15-so-fermat-tinh-chat-va-ung-dung"
section: "Số học"
title: "Số Fermat — Tính chất và ứng dụng"
author: "Trần Minh Hiền"
pages: "182–197"
year: 2017
lang: vi
permalink: /epsilon/so-13/so-fermat-tinh-chat-va-ung-dung/
---

**Tác giả:** Trần Minh Hiền (THPT Chuyên Quang Trung)

---

## 1. Định nghĩa

Như ta đã biết số $$2^m + 1$$, với $$m$$ nguyên dương, là số nguyên tố thì $$m = 2^n$$ ($$n \in \mathbb{Z}_+$$ hoặc $$n \ge 0$$). Thật vậy, nếu $$m = 2^n \cdot k$$ với $$k$$ là số nguyên dương lẻ ($$k \ge 3$$) thì:

$$2^m + 1 = 2^{2^n \cdot k} + 1 = \left(2^{2^n}\right)^k + 1 = \left(2^{2^n} + 1\right) \cdot B$$

là hợp số.

**Định nghĩa 1.1.** Với mỗi số nguyên không âm $$n$$, đặt:

$$F_n = 2^{2^n} + 1,$$

thì $$F_n$$ gọi là **số Fermat** thứ $$n$$. Nếu $$F_n$$ nguyên tố thì người ta gọi đó là **số nguyên tố Fermat** thứ $$n$$. Chú ý $$F_0, F_1, F_2, F_3, F_4$$ đều là các số nguyên tố, nhưng $$F_5$$ không là số nguyên tố.

Số Fermat có rất nhiều ứng dụng. Năm 1796 nhà toán học Gauss đã tìm ra mối quan hệ giữa phép dựng đa giác đều bằng thước và compa với số nguyên tố Fermat: *"Một đa giác đều $$n$$ cạnh dựng được bằng thước kẻ và compa khi và chỉ khi $$n = 2^i p_1 p_2 \dots p_j$$ với $$i \ge 0, j \ge 0$$ và $$p_1, p_2, \dots, p_j$$ là các số nguyên tố Fermat phân biệt."*

---

## 2. Các đẳng thức đại số

**Mệnh đề 2.1.** Cho số Fermat $$F_n = 2^{2^n} + 1$$. Khi đó:
1. Với mọi $$n \ge 1$$ thì $$F_n = (F_{n-1} - 1)^2 + 1$$.
2. Với mọi $$n \ge 1$$ thì $$F_n = F_0 F_1 \dots F_{n-1} + 2$$.
3. Với mọi $$n \ge 2$$ thì $$F_n = F_{n-1}^2 - 2(F_{n-2} - 1)^2$$.
4. Với mọi $$n \ge 2$$ thì $$F_n = F_{n-1} + 2^{2^{n-1}} F_0 F_1 \dots F_{n-2}$$.

**Chứng minh.**
1. Ta có $$(F_{n-1} - 1)^2 + 1 = \left(2^{2^{n-1}} + 1 - 1\right)^2 + 1 = 2^{2^n} + 1 = F_n$$.
2. Quy nạp theo $$n$$. Giả sử đúng đến $$n$$, thì với $$n + 1$$ ta có:
   $$F_0 \dots F_n + 2 = (F_0 \dots F_{n-1}) F_n + 2 = (F_n - 2) F_n + 2 = \left(2^{2^n} - 1\right)\left(2^{2^n} + 1\right) + 2 = 2^{2^{n+1}} + 1 = F_{n+1}.$$
3. Ta có:
   $$F_{n-1}^2 - 2(F_{n-2} - 1)^2 = \left(2^{2^{n-1}} + 1\right)^2 - 2\left(2^{2^{n-2}}\right)^2 = 2^{2^n} + 2 \cdot 2^{2^{n-1}} + 1 - 2 \cdot 2^{2^{n-1}} = 2^{2^n} + 1 = F_n.$$
4. Quy nạp theo $$n$$, giả sử đúng đến $$n$$, khi đó với $$n + 1$$ thì:
   $$F_n + 2^{2^n} F_0 \dots F_{n-1} = F_n + 2^{2^{n-1}} F_{n-1} \cdot 2^{2^{n-1}} F_0 \dots F_{n-2} = F_n + 2^{2^{n-1}} F_{n-1}(F_n - F_{n-1})$$
   $$= 2^{2^n} + 1 + 2^{2^{n-1}}\left(2^{2^{n-1}} + 1\right)\left(2^{2^n} - 2^{2^{n-1}}\right) = 2^{2^n} + 1 + 2^{2^n}\left(2^{2^n} - 1\right) = 2^{2^{n+1}} + 1 = F_{n+1}.$$

---

## 3. Các tính chất số học cơ bản

**Mệnh đề 3.1.** Cho số Fermat $$F_n = 2^{2^n} + 1$$, khi đó ta có một số tính chất số học đáng chú ý sau:
1. Với mọi $$n \ge 1$$ thì $$F_n \equiv 2 \pmod{F_k}$$, $$\forall k = 0, 1, 2, \dots, n - 1$$.
2. Với mọi $$n \ge 2$$ thì chữ số tận cùng của $$F_n$$ là $$7$$.
3. Không có số Fermat nào là số chính phương.
4. Mọi số Fermat $$F_n$$ ($$n \ge 1$$) đều có dạng $$6m - 1$$.
5. Với mọi $$n \ge 2$$, mọi số Fermat $$F_n$$ đều có vô hạn cách biểu diễn dưới dạng $$x^2 - 2y^2$$, với $$x, y$$ là các số nguyên dương.
6. Với mọi $$m \neq n$$ thì $$(F_m, F_n) = 1$$.
7. Không có số Fermat $$F_n$$ ($$n \ge 2$$) nào có thể biểu diễn thành tổng của hai số nguyên tố.
8. Không có số nguyên tố Fermat nào có thể biểu diễn dưới dạng hiệu của hai lũy thừa bậc $$p$$, với $$p$$ nguyên tố lẻ.
9. Không có số Fermat nào là lũy thừa thực sự của một số nguyên dương, tức không có dạng $$x^k$$ với $$x$$ nguyên dương và $$k \ge 2$$.
10. Tập tất cả các số nguyên không là thặng dư bậc hai của số nguyên tố Fermat $$F_n$$ bằng với tập tất cả các căn nguyên thủy của nó.
11. Nếu $$m \le 2^n - 1$$ thì $$F_m \mid 2^{F_n} - 2$$.

**Chứng minh.**
1. Suy ra trực tiếp từ Mệnh đề 2.1 ý 2: $$F_n = F_0 F_1 \dots F_{n-1} + 2$$.
2. Theo ý 1, $$F_n \equiv 2 \pmod{F_1 = 5}$$. Vì tất cả các số $$F_n$$ đều lẻ nên $$F_n \equiv 7 \pmod{10}$$.
3. $$F_0 = 3, F_1 = 5$$ không là số chính phương. Với $$n \ge 2$$, $$F_n \equiv 7 \pmod{10}$$ mà số chính phương tận cùng là $$0, 1, 4, 5, 6, 9$$, nên $$F_n$$ không thể là số chính phương.
4. $$F_n + 1 = F_0 F_1 \dots F_{n-1} + 3 = 3(F_1 \dots F_{n-1} + 1)$$. Do $$F_1 \dots F_{n-1}$$ lẻ nên $$F_1 \dots F_{n-1} + 1$$ chẵn, suy ra $$6 \mid F_n + 1$$.
5. Theo Mệnh đề 2.1 ý 3, $$(x_0, y_0) = (F_{n-1}, F_{n-2} - 1)$$ cho một biểu diễn $$F_n = x_0^2 - 2y_0^2$$. Chú ý đẳng thức $$(3x + 4y)^2 - 2(2x + 3y)^2 = x^2 - 2y^2$$. Thiết lập dãy $$(x_i, y_i) = (3x_{i-1} + 4y_{i-1}, 2x_{i-1} + 3y_{i-1})$$ thu được vô hạn nghiệm dương.
6. Giả sử $$(F_i, F_j) = d > 1$$ với $$j > i$$. Vì $$d \mid F_i$$ và $$F_j = F_0 \dots F_{j-1} + 2$$ nên $$d \mid 2$$, vô lý vì $$F_i$$ lẻ.
7. Nếu $$F_n = p + q$$ ($$p, q$$ nguyên tố, $$n \ge 2$$), do $$F_n$$ lẻ nên giả sử $$p = 2$$. Khi đó $$q = F_n - 2 = 2^{2^n} - 1 = \left(2^{2^{n-1}} + 1\right)\left(2^{2^{n-1}} - 1\right)$$ là hợp số, mâu thuẫn.
8. Giả sử $$F_n = a^p - b^p$$ ($$a > b$$, $$p$$ nguyên tố lẻ). Vì $$F_n$$ nguyên tố và $$F_n = (a - b)(a^{p-1} + \dots + b^{p-1})$$ nên $$a - b = 1$$. Theo định lý Fermat nhỏ, $$F_n \equiv a - b = 1 \pmod{p}$$, suy ra $$p \mid F_n - 1 = 2^{2^n}$$, vô lý.
9. $$F_0 = 3$$ không là lũy thừa thực sự. Với $$n > 0$$, $$F_n = (F_{n-1} - 1)^2 + 1$$ không thể là số chính phương. Giả sử $$F_n = x^k$$ với $$k \ge 3$$ lẻ; vì $$F_n$$ lẻ nên $$x$$ lẻ. Khi đó $$2^{2^n} = x^k - 1 = (x - 1)(x^{k-1} + \dots + x + 1)$$. Tổng $$x^{k-1} + \dots + x + 1$$ gồm $$k$$ số hạng lẻ nên lẻ, mà vế trái là lũy thừa của $$2$$ nên $$x^{k-1} + \dots + x + 1 = 1$$, suy ra $$k = 1$$, mâu thuẫn.
10. Gọi $$a$$ là một số không là thặng dư bậc hai của $$F_n$$ và $$h = \mathrm{ord}_{F_n}(a)$$. Ta có $$h \mid F_n - 1 = 2^{2^n}$$, nên $$h = 2^k$$ ($$k \le 2^n$$). Theo tiêu chuẩn Euler, $$a^{\frac{F_n - 1}{2}} = a^{2^{2^n - 1}} \equiv -1 \pmod{F_n}$$, nên $$k$$ không thể nhỏ hơn $$2^n$$. Do đó $$h = 2^{2^n}$$, tức $$a$$ là căn nguyên thủy modulo $$F_n$$. Chiều ngược lại hiển nhiên từ tiêu chuẩn Euler.
11. Ta có $$2^{F_n} - 2 = 2\left(2^{F_n - 1} - 1\right) = 2\left(2^{2^{2^n}} - 1\right) = 2(F_{2^n} - 2) = 2 F_0 F_1 \dots F_{2^n - 1}$$, suy ra điều phải chứng minh.

### 3.1. Cấu trúc ước nguyên tố của số Fermat

**Mệnh đề 3.2.** Cho $$q = p^m$$ là lũy thừa của một số nguyên tố lẻ $$p$$, với $$m \ge 1$$. Khi đó:

$$q \mid F_n \iff \mathrm{ord}_q(2) = 2^{n+1}.$$

**Chứng minh.**
1. Giả sử $$q \mid F_n = 2^{2^n} + 1$$. Khi đó $$q \mid 2^{2^{n+1}} - 1 \implies 2^{2^{n+1}} \equiv 1 \pmod{q}$$. Đặt $$h = \mathrm{ord}_q(2)$$ thì $$h \mid 2^{n+1} \implies h = 2^k$$ ($$k \le n + 1$$). Nếu $$k \le n$$ thì $$2^{2^n} \equiv 1 \pmod{q}$$, suy ra $$q \mid 2$$, vô lý. Vậy $$k = n + 1$$.
2. Ngược lại, nếu $$\mathrm{ord}_q(2) = 2^{n+1}$$ thì $$q \mid \left(2^{2^n} + 1\right)\left(2^{2^n} - 1\right)$$. Vì $$p$$ lẻ và $$q \nmid 2^{2^n} - 1$$ nên $$q \mid 2^{2^n} + 1 = F_n$$.

**Mệnh đề 3.3 (Euler).** Nếu $$p$$ là ước nguyên tố của $$F_n$$ thì $$p$$ có dạng $$p = k \cdot 2^{n+1} + 1$$, tức là $$p \equiv 1 \pmod{2^{n+1}}$$ với $$k$$ nguyên dương.

**Chứng minh.** Theo định lý Fermat nhỏ, $$\mathrm{ord}_p(2) \mid p - 1$$. Theo Mệnh đề 3.2, $$\mathrm{ord}_p(2) = 2^{n+1}$$, suy ra $$2^{n+1} \mid p - 1$$.

**Mệnh đề 3.4 (Lucas).** Nếu $$p$$ là ước nguyên tố của $$F_n$$ ($$n > 1$$) thì $$p$$ có dạng $$p = k \cdot 2^{n+2} + 1$$, với $$k$$ nguyên dương.

**Chứng minh.** Vì $$p \mid F_n$$ nên theo Mệnh đề 3.3, $$p \equiv 1 \pmod{2^{n+1}}$$. Với $$n > 1$$ thì $$8 \mid p - 1$$, nên $$2$$ là thặng dư bậc hai modulo $$p$$, tức tồn tại $$a$$ để $$a^2 \equiv 2 \pmod{p}$$. Khi đó:

$$a^{2^{n+1}} = (a^2)^{2^n} \equiv 2^{2^n} \equiv -1 \pmod{p} \implies a^{2^{n+2}} \equiv 1 \pmod{p}.$$

Suy ra $$\mathrm{ord}_p(a) = 2^{n+2}$$, kéo theo $$2^{n+2} \mid p - 1$$.

*(Chú ý: Có thể chọn tường minh $$a = 2^{2^{n-2}}\left(2^{2^{n-1}} - 1\right)$$. Ngoài ra $$2^{\frac{p-1}{2}} \equiv 1 \pmod{p}$$ và tích lũy trên $$F_n$$ cũng cho nhiều tính chất liên quan.)*

**Hệ quả 3.5.** Nếu $$d$$ là một ước số bất kỳ của $$F_n$$ ($$n > 1$$) thì $$d$$ có dạng $$d = k \cdot 2^{n+2} + 1$$, với $$k$$ nguyên dương.

**Bổ đề 3.6.** Với $$n \ge 0$$ và số Fermat $$F_n$$ chia hết cho số có dạng $$2^m + 1$$ ($$m \ge 1$$) thì $$F_n = 2^m + 1$$, tức là $$m = 2^n$$.

**Chứng minh.** Đặt $$Q_m = 2^m + 1$$, khi đó $$F_n = Q_{2^n}$$. Ta có $$Q_{ij} = (Q_j - 1)^i + 1 \equiv 1 + (-1)^i \pmod{Q_j}$$, suy ra $$(Q_{ij}, Q_j) = 1$$ nếu $$i$$ chẵn và bằng $$Q_j$$ nếu $$i$$ lẻ. Giả sử $$m < 2^n$$, phân tích $$m = i \cdot 2^k$$ với $$i$$ lẻ và $$k < n$$. Khi đó $$Q_{2^k} = F_k \mid Q_m$$, mà $$Q_m \mid F_n$$ nên $$F_k \mid (F_n, F_k)$$, mâu thuẫn với $$(F_n, F_k) = 1$$. Vậy $$m = 2^n$$.

**Hệ quả 3.7.** Với $$n \ge 3$$ thì $$F_n$$ không có ước số dạng $$2^{n+2} + 1$$.

**Hệ quả 3.8.** Với mọi $$n \ge 1$$ thì $$(n, F_n) = 1$$.

**Hệ quả 3.9.** Với số nguyên dương $$n > 2$$ thì $$F_n$$ có không quá $$\frac{2^n}{n+3}$$ ước nguyên tố.

**Chứng minh.** Mọi ước nguyên tố của $$F_n$$ đều có dạng $$p_i = k_i \cdot 2^{n+2} + 1$$ với $$k_i > 1$$ (theo Hệ quả 3.7). Nếu $$F_n = \prod_{i=1}^j (k_i 2^{n+2} + 1)^{\alpha_i}$$ thì:

$$2^{2^n} + 1 \ge \left(2 \cdot 2^{n+2} + 1\right)^j > 2^{j(n+3)} + 1 \implies j < \frac{2^n}{n+3}.$$

**Bổ đề 3.10.** Cho $$p$$ là số nguyên tố lẻ và $$a \ge 2$$ là số nguyên dương. Nếu $$t$$ là số nguyên dương lớn nhất sao cho $$\mathrm{ord}_{p^t}(a) = \mathrm{ord}_p(a)$$, thì với mọi $$r \in \{1, 2, \dots, t\}$$ ta có $$\mathrm{ord}_{p^r}(a) = \mathrm{ord}_p(a)$$, và với $$r > t$$ ta có $$\mathrm{ord}_{p^r}(a) = p^{r-t}\mathrm{ord}_p(a)$$.

**Mệnh đề 3.11.** Cho $$n > 1$$ nguyên dương. Giả sử $$F_n$$ có ước nguyên tố $$p$$. Khi đó:

$$p^2 \mid F_n \iff 2^{p-1} \equiv 1 \pmod{p^2}.$$

**Chứng minh.**
1. Nếu $$p^2 \mid F_n$$ thì $$2^{2^{n+1}} \equiv 1 \pmod{p^2}$$. Vì $$p - 1 = k \cdot 2^{n+2}$$ nên $$2^{p-1} \equiv 1 \pmod{p^2}$$.
2. Ngược lại, giả sử $$2^{p-1} \equiv 1 \pmod{p^2}$$. Khi đó $$\mathrm{ord}_{p^2}(2) \mid p - 1$$. Đặt $$k = \mathrm{ord}_p(2)$$ và gọi $$t$$ là số nguyên dương lớn nhất sao cho $$2^k \equiv 1 \pmod{p^t}$$. Nếu $$t = 1$$ thì theo Bổ đề 3.10, $$\mathrm{ord}_{p^2}(2) = p \cdot \mathrm{ord}_p(2) \mid p - 1$$, vô lý. Vậy $$t > 1$$, suy ra $$\mathrm{ord}_{p^2}(2) = \mathrm{ord}_p(2) = 2^{n+1}$$. Do đó $$p^2 \mid 2^{2^{n+1}} - 1 = F_n\left(2^{2^n} - 1\right)$$, mà $$p \nmid 2^{2^n} - 1$$ nên $$p^2 \mid F_n$$.

**Định lý 3.12.** Nếu $$n \ge 4$$, và $$p$$ là ước nguyên tố lớn nhất của $$F_n$$, khi đó:

$$p \ge (4n + 9)2^{n+2} + 1.$$

**Chứng minh.** Viết $$F_n = p_1^{b_1} \dots p_m^{b_m}$$ với $$p_i = k_i 2^{n+2} + 1$$ và $$k_i > 1$$. Do $$n \ge 4$$ và hàm $$\frac{\ln(x+1)}{\ln x}$$ giảm (nên $$\frac{\ln(y+1)}{\ln(x+1)} < \frac{\ln y}{\ln x}$$ với $$y > x > 1$$):

$$b_1 + b_2 + \dots + b_m < \frac{\ln\left(2^{2^n} + 1\right)}{\ln(2^{n+2} + 1)} < \frac{\ln\left(2^{2^n}\right)}{\ln(2^{n+2})} = \frac{2^n}{n+2}. \qquad (1)$$

Theo khai triển nhị thức Newton, $$p_i^{b_i} = (k_i 2^{n+2} + 1)^{b_i} \equiv 2^{n+2} k_i b_i + 1 \pmod{2^{2n+4}}$$. Vì $$n \ge 4$$ nên $$2^n \ge 2n + 4$$, suy ra $$F_n \equiv 1 \pmod{2^{2n+4}}$$. Do đó:

$$1 \equiv \prod_{i=1}^m (2^{n+2} k_i b_i + 1) \equiv 1 + 2^{n+2} \sum_{i=1}^m k_i b_i \pmod{2^{2n+4}} \implies \sum_{i=1}^m k_i b_i \equiv 0 \pmod{2^{n+2}}.$$

Suy ra $$\sum_{i=1}^m k_i b_i \ge 2^{n+2}$$. Kết hợp với $$(1)$$:

$$2^{n+2} \le \sum_{i=1}^m k_i b_i \le \max\{k_1, \dots, k_m\} \sum_{i=1}^m b_i < \max\{k_1, \dots, k_m\} \cdot \frac{2^n}{n+2}$$

$$\implies \max\{k_1, \dots, k_m\} > 4(n + 2) = 4n + 8 \implies \max\{k_1, \dots, k_m\} \ge 4n + 9.$$

Do đó $$p = \max\{k_1, \dots, k_m\}2^{n+2} + 1 \ge (4n + 9)2^{n+2} + 1$$.

---

## 4. Số Fermat trong các bài toán số học

**Ví dụ 4.1.** Chứng minh rằng tồn tại số nguyên $$k$$ sao cho $$2^n \cdot k + 1$$ là hợp số với mọi số nguyên dương $$n$$.

**Phân tích giải.**
1. Viết $$n = 2^m \cdot l$$ với $$l$$ tự nhiên lẻ. Khi đó $$2^n k + 1 = 2^{2^m \cdot l} k + 1 \equiv -k + 1 \pmod{2^{2^m} + 1}$$.
2. Ta có $$F_0, F_1, F_2, F_3, F_4$$ nguyên tố và $$F_5 = 641 \times 6700417$$, đặt $$p = 641, q = 6700417$$.
3. Theo định lý thặng dư Trung Hoa, tồn tại số nguyên dương $$k$$ thỏa mãn:
   $$\begin{cases} k \equiv 1 \pmod{F_i}, & i = 0, 1, 2, 3, 4 \\ k \equiv 1 \pmod{p} \\ k \equiv -1 \pmod{q} \end{cases}$$
4. Nếu $$m < 5$$ thì $$F_m \mid 2^n k + 1$$. Nếu $$m = 5$$ thì $$p \mid 2^n k + 1$$. Nếu $$m > 5$$ thì $$2^n = \left(2^{2^5}\right)^{2^{m-5}l} \equiv 1 \pmod{F_5}$$, suy ra $$q \mid 2^n k + 1$$. (Với chú ý chọn $$k > 1$$ đủ lớn để $$2^n k + 1 > q$$ thì mọi số đều là hợp số.)

**Ví dụ 4.2.** Cho trước các số nguyên dương $$n, s$$. Chứng minh rằng tồn tại $$n$$ số nguyên dương liên tiếp mà mỗi số đều có ước là lũy thừa bậc $$s$$ của một số nguyên dương lớn hơn $$1$$.

**Phân tích giải.** Áp dụng định lý thặng dư Trung Hoa cho $$n$$ số nguyên tố cùng nhau từng đôi một $$F_1^s, F_2^s, \dots, F_n^s$$ và các số dư $$-1, -2, \dots, -n$$: tồn tại số nguyên dương $$x_0$$ sao cho $$F_i^s \mid x_0 + i$$ với mọi $$i = 1, 2, \dots, n$$. Khi đó dãy $$\{x_0 + 1, x_0 + 2, \dots, x_0 + n\}$$ thỏa mãn yêu cầu.

**Ví dụ 4.3 (IMO Shortlist 1998).** Xác định tất cả số nguyên dương $$n$$ sao cho với $$n$$ này tồn tại $$m \in \mathbb{Z}$$ để $$2^n - 1 \mid m^2 + 9$$.

**Phân tích giải.**
1. Viết $$n = 2^s \cdot t$$ với $$t$$ lẻ.
2. Nếu $$t \ge 3$$ thì $$2^t - 1 \mid 2^n - 1$$ nên $$2^t - 1 \mid m^2 + 9$$. Ta có $$2^t - 1 \equiv -1 \pmod{4}$$, do đó nó có ước nguyên tố $$p \equiv 3 \pmod{4}$$. Dĩ nhiên $$p \neq 3$$ vì $$3 \nmid 2^t - 1$$ với $$t$$ lẻ. Khi đó $$m^2 \equiv -9 \pmod{p}$$, vô lý vì $$\left(\frac{-9}{p}\right) = \left(\frac{-1}{p}\right) = -1$$.
3. Vậy $$t = 1$$ hay $$n = 2^s$$. Ngược lại, $$2^{2^s} - 1 = F_0 F_1 \dots F_{s-1}$$. Vì các $$F_k$$ đôi một nguyên tố cùng nhau, theo định lý thặng dư Trung Hoa tồn tại $$x_0$$ sao cho $$x_0 \equiv 2^{2^{k-1}} \pmod{F_k}$$ với $$k = 1, \dots, s - 1$$ (và $$x_0 \equiv 0 \pmod{3}$$ hoặc tùy chọn cho $$F_0 = 3$$: thực tế $$x_0^2 + 1 \equiv 0 \pmod{F_k}$$ cho $$k \ge 1$$ và $$3 \mid 9(x_0^2 + 1)$$). Chọn $$m = 3x_0$$ thì $$2^n - 1 \mid m^2 + 9$$.

**Ví dụ 4.4 (Korea 1999).** Tìm tất cả các số tự nhiên $$n$$ thỏa mãn $$2^n - 1$$ chia hết cho $$3$$ và tồn tại số nguyên $$m$$ để $$\frac{2^n - 1}{3} \mid 4m^2 + 1$$.

**Phân tích giải.**
1. Để $$3 \mid 2^n - 1$$ thì $$n$$ chẵn. Đặt $$n = 2^k \cdot u$$ với $$u$$ lẻ.
2. Nếu $$u \ge 3$$ thì $$2^u - 1 \mid \frac{2^n - 1}{3}$$ (do $$3 \nmid 2^u - 1$$), suy ra $$2^u - 1 \mid 4m^2 + 1$$. Chọn ước nguyên tố $$p \equiv 3 \pmod{4}$$ của $$2^u - 1$$ thì $$p \mid (2m)^2 + 1^2$$, vô lý. Vậy $$u = 1$$, tức $$n = 2^k$$ ($$k \ge 1$$).
3. Với $$n = 2^k$$, $$\frac{2^n - 1}{3} = F_1 F_2 \dots F_{k-1}$$. Theo định lý thặng dư Trung Hoa tồn tại $$x_0$$ chẵn thỏa $$x_0 \equiv 2^{2^{i-1}} \pmod{F_i}$$ ($$i = 1, \dots, k - 1$$) và $$x_0 \equiv 0 \pmod{2}$$. Đặt $$x_0 = 2m$$ thì $$F_1 \dots F_{k-1} \mid 4m^2 + 1$$.

**Ví dụ 4.5 (Iran TST 2009).** Chứng minh rằng tập các ước nguyên tố của $$2^{2^n} + 1$$ với $$n = 1, 2, \dots$$ là vô hạn.

**Chứng minh.** Ta chứng minh tổng quát cho $$2^{2^n} + a$$ ($$a \in \mathbb{Z}_+$$). Giả sử tập ước nguyên tố là hữu hạn $$\{p_1, p_2, \dots, p_N\}$$ với $$p_1 < p_2 < \dots < p_N$$. Chọn $$r \in \mathbb{Z}_+$$ đủ lớn sao cho $$p_1^r > a^{2^N} + a$$, và $$n_0$$ đủ lớn sao cho $$2^{2^{n_0}} + a > (p_1 \dots p_N)^r$$. Khi đó với mỗi $$n \in \{n_0, n_0 + 1, \dots, n_0 + N\}$$, tồn tại $$i$$ sao cho $$v_{p_i}\left(2^{2^n} + a\right) > r$$. Theo nguyên lý Dirichlet, tồn tại $$i$$ và $$k > l$$ ($$0 \le l < k \le N$$) sao cho $$p_i^r \mid 2^{2^{n_0 + l}} + a$$ và $$p_i^r \mid 2^{2^{n_0 + k}} + a$$. Từ $$2^{2^{n_0 + l}} \equiv -a \pmod{p_i^r}$$ suy ra $$(-a)^{2^{k-l}} + a \equiv 0 \pmod{p_i^r}$$. Vì $$k - l \le N$$ nên $$0 < a^{2^{k-l}} + a \le a^{2^N} + a < p_1^r \le p_i^r$$, vô lý.

---

## 5. Bài tập tự luyện

1. **Bài 5.1.** Sử dụng số Fermat, hãy chứng minh tồn tại vô hạn số nguyên tố.
2. **Bài 5.2.** Cho số Fermat $$F_n$$ là hợp số. Giả sử $$F_n = (k \cdot 2^m + 1)(l \cdot 2^i + 1)$$ với $$k, l$$ là các số lẻ, chứng minh $$k \ge 3, l \ge 3$$.
3. **Bài 5.3.** Cho $$n \ge 1$$. Chứng minh rằng số Fermat $$F_n$$ là số nguyên tố khi và chỉ khi nó có thể biểu diễn duy nhất thành tổng của hai số chính phương là $$F_n = \left(2^{2^{n-1}}\right)^2 + 1^2$$.
4. **Bài 5.4.** Chứng minh rằng $$\left(\frac{F_n}{a}\right) = \left(\frac{a}{F_n}\right) = -1$$ trong trường hợp $$a = 3$$ với mọi $$n \ge 1$$ và với $$a = 5, a = 7$$ thì đúng với mọi $$n \ge 2$$ (kí hiệu Jacobi). Hơn nữa chứng minh $$\left(\frac{F_n}{F_m}\right) = \left(\frac{F_m}{F_n}\right) = 1$$ với mọi $$n > m \ge 2$$.
5. **Bài 5.5 (Tiêu chuẩn Pepin).**
   - Với mỗi $$n \ge 1$$, số $$F_n$$ là số nguyên tố khi và chỉ khi $$3^{\frac{F_n - 1}{2}} \equiv -1 \pmod{F_n}$$.
   - Giả sử tồn tại số nguyên dương $$a$$ sao cho $$a^{\frac{F_n - 1}{2}} \equiv -1 \pmod{F_n}$$ thì $$F_n$$ là số nguyên tố.
   - Giả sử tồn tại số nguyên dương $$a$$ sao cho $$a^{F_n - 1} \equiv 1 \pmod{F_n}$$ nhưng $$a^{\frac{F_n - 1}{2}} \not\equiv 1 \pmod{F_n}$$. Khi đó $$F_n$$ là số nguyên tố.
6. **Bài 5.6.** Chứng minh rằng tồn tại vô hạn cặp số nguyên tố $$(p, q)$$ thỏa mãn $$2^{p-1} - 1 \equiv 0 \pmod{q}$$ và $$2^{q-1} - 1 \equiv 0 \pmod{p}$$.
7. **Bài 5.7 (Bulgaria 2006).** Cho $$p$$ là số nguyên tố sao cho $$p^2 \mid 2^{p-1} - 1$$. Chứng minh rằng với mọi số nguyên dương $$n$$ thì số $$(p - 1)(p! + 2^n)$$ có ít nhất $$3$$ ước nguyên tố phân biệt.
8. **Bài 5.8.** Cho $$n \ge 5$$ và $$F_n = F \cdot C$$ với $$F, C$$ là các số nguyên dương $$> 1$$. Nếu $$3^F - 1 \not\equiv 3^{F_n - 1} \pmod{C}$$ (hoặc điều kiện tương đương theo Pepin) thì $$C$$ là hợp số.
9. **Bài 5.9.** Cho số nguyên dương $$n$$ và $$F_n$$ là hợp số. Cho $$k \cdot 2^m + 1$$ là một ước số thực sự của $$F_n$$, với $$k$$ nguyên dương lẻ. Chứng minh rằng:
   1. $$k \ge 3$$;
   2. $$n + 2 \le m < \frac{2^n}{3}$$;
   3. Tồn tại số nguyên dương $$l$$ lẻ, $$l \ge 3$$, nguyên tố cùng nhau với $$k$$ để $$F_n = (k2^m + 1)(l2^m + 1)$$ và $$v_2(k + l) = n$$. Ngoài ra $$\max\{k, l\} \ge F_{n-2}$$;
   4. Chỉ có một trong hai thừa số $$k$$ hoặc $$l$$ chia hết cho $$3$$. Từ đó suy ra với mọi hợp số $$F_n$$, luôn tồn tại một số nguyên dương lẻ $$h$$ sao cho $$3h2^n + 1 \mid F_n$$.

---

## Tài liệu tham khảo

1. M. Křížek, F. Luca và L. Somer, *17 Lectures on Fermat Numbers: From Number Theory to Geometry*, Springer, 2001.
2. F. Rothe, *Selected Chapters from Number Theory and Algebra*, lecture notes.
3. C. Stang, *Fermat Number*, lecture notes.
4. B. C. Tuấn, *Các số đặc biệt: Fermat, Mersenne, hoàn hảo*, Bài giảng tập huấn chuyên môn hè 2016.
5. Trang mạng `mathlinks.ro` (Art of Problem Solving).
