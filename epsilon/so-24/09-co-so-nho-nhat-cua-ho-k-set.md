---
layout: epsilon_article
issue_slug: "so-24"
slug: "09-co-so-nho-nhat-cua-ho-k-set"
section: "Chuyên đề Olympic"
title: "Cơ sở nhỏ nhất của họ k-set"
author: "Lê Phúc Lữ, Nguyễn Đình Song Ân"
pages: "108–117"
year: 2023
lang: vi
permalink: /epsilon/so-24/co-so-nho-nhat-cua-ho-k-set/
---

*Lê Phúc Lữ, Nguyễn Đình Song Ân*  
*ĐH Khoa học tự nhiên – ĐHQG TPHCM*  
*Saint John's University*

**Giới thiệu.** Bài viết này mô tả việc tìm kích thước nhỏ nhất của cơ sở liên quan đến họ tập con của một tập cho trước. Trên cơ sở đánh giá số lượt xuất hiện của mỗi phần tử trong các tập hợp, ta có thể thiết lập được chặn dưới và xây dựng bằng mô hình lý thuyết đồ thị. Bước xây dựng chỉ thành công với những dữ liệu thích hợp, trường hợp tổng quát đang được nghiên cứu thêm. Với đặc điểm của bài toán, khả năng ứng dụng của nó vào các bài toán lưu trữ là hoàn toàn khả thi.

---

### 1. Giới thiệu

Cho tập $$n$$ phần tử $$[n] = \{1, 2, \dots, n\}$$ và $$k$$ là số nguyên với $$1 \le k \le n$$. Bên cạnh việc tìm ra các hoán vị cố định một $$k$$-set (tập con có $$k$$ phần tử) [1], [2], thì bài toán tìm cơ sở nhỏ nhất của các tập con $$k$$-sets của nhóm đối xứng $$\operatorname{Sym}(n)$$ là bài toán có ý nghĩa trong khoa học máy tính. Bài toán tìm cơ sở là bài toán tìm tập các tập con $$k$$-sets nhỏ nhất sao cho chỉ có hoán vị đơn vị tác động trên các tập con $$k$$-sets của cơ sở "cố định" được nó [1]. Chẳng hạn, xem một trường hợp đặc biệt $$3$$-sets với $$n = 5$$ và $$k = 3$$. Ta có tất cả $$10$$ tập con $$3$$ phần tử. Các $$3$$-sets đó gồm:

$$\{1, 2, 3\};\; \{1, 2, 4\};\; \{1, 2, 5\};\; \{1, 3, 4\};\; \{1, 3, 5\};\; \{1, 4, 5\};\; \{2, 3, 4\};\; \{2, 3, 5\};\; \{2, 4, 5\};\; \{3, 4, 5\}.$$

Bây giờ ta có thể hoán vị các số $$S = [5]$$. Ví dụ, hoán vị

$$\sigma = (2, 3, 1)(4)(5)$$

mà biến

$$1 \to 2, \quad 2 \to 3, \quad 3 \to 1, \quad 4 \to 4, \quad 5 \to 5.$$

Hoán vị $$\sigma$$ này sẽ tác động và sắp xếp lại các $$3$$-sets. Chẳng hạn $$\sigma$$ biến tập con $$\{1, 2, 5\}$$ thành $$\{2, 3, 5\}$$. Như thế, $$\sigma$$ sẽ làm xáo trộn $$10$$ $$3$$-sets trên. Tuy nhiên, không phải mọi $$3$$-sets đều "chuyển động". Trong ví dụ này, $$\sigma$$ sẽ biến tập con $$\{1, 2, 3\}$$ thành tập $$\{2, 3, 1\} = \{1, 2, 3\}$$ do trong tập hợp, thứ tự các phần tử không quan trọng. Tập $$\{1, 2, 3\}$$ như thế được gọi là điểm cố định. Một cách tổng quát ta định nghĩa hình thức điểm cố định như sau:

**Định nghĩa 1 (điểm cố định).** Cho $$n$$ và $$k$$ là những số nguyên với $$1 \le k \le n$$ và một hoán vị $$\sigma \in \operatorname{Sym}(n)$$. Một $$k$$-set $$A$$ là một *điểm cố định* của $$\sigma$$ nếu $$\sigma$$ tác động lên $$A$$ không làm thay đổi $$A$$, cụ thể là $$\sigma(A) = A$$.

Từ định nghĩa điểm cố định trên, tập cơ sở được định nghĩa như sau:

**Định nghĩa 2 (tập cơ sở).** Cho $$n$$ và $$k$$ là những số nguyên với $$1 \le k \le n$$. Tập các $$k$$-sets $$\mathcal{S}$$ được gọi là *cơ sở* của $$\operatorname{Sym}(n)$$ nếu chỉ có hoán vị đơn vị cố định được tất cả $$k$$-sets trong tập con cơ sở $$\mathcal{S}$$ này.

Trong bài viết này, chúng tôi trả lời câu hỏi: *"Số $$k$$-sets nhỏ nhất là bao nhiêu để chỉ có hoán vị đơn vị cố định được tất cả $$k$$-sets trong tập con cơ sở này?"* Qua đó chúng tôi cũng xây dựng được 1 cơ sở. Bài toán này có thể được dùng như cơ sở để xây dựng các mã lô tổ hợp [3], [4] được áp dụng cho lưu trữ phi tập trung [5].

---

### 2. Bài toán mở đầu

#### 2.1. Bài toán và các tính chất

Trước hết, ta khảo sát bài toán với kích thước nhỏ với $$n = 5$$ và $$k = 3$$.

Đầu tiên, ta sẽ khảo sát qua một số tính chất của các tập con trong họ thỏa mãn bài toán đặt ra trong phần 1 ở trên. Xét một họ $$\mathcal{S}$$ gồm các tập $$3$$-set và giả sử đó là cơ sở ứng với $$n = 5$$. Ta có các nhận xét sau đây:

**Mệnh đề 1.** *Với mọi cặp hai phần tử $$a, b$$ nào đó lấy từ $$\{1, 2, 3, 4, 5\}$$ thì phải tồn tại một tập con trong $$\mathcal{S}$$ chứa đúng 1 trong 2 phần tử này.*

*Chứng minh.* Thật vậy, giả sử mọi tập trong $$\mathcal{S}$$ đều có chứa cả $$a, b$$ hoặc không chứa cả $$a, b$$. Khi đó, vai trò của $$a, b$$ là bình đẳng nhau trong mọi tập con của $$\mathcal{S}$$. Vì thế, nếu hoán vị có dạng $$(\dots a \dots b \dots)$$ cố định toàn bộ tập con của $$\mathcal{S}$$ thì hoán vị $$(\dots b \dots a \dots)$$ cũng thế, tức là có nhiều hơn 1 hoán vị thỏa mãn, mâu thuẫn.

**Mệnh đề 2.** *Nếu trong $$\mathcal{S}$$ có 2 tập con có chung nhau đúng 1 phần tử thì phần tử đó phải cố định với mọi hoán vị cố định $$\mathcal{S}$$.*

*Chứng minh.* Thật vậy, giả sử có $$\{a_1, b_1, c\}$$ và $$\{a_2, b_2, c\}$$ trong $$\mathcal{S}$$. Xét hoán vị $$f$$ cố định toàn bộ tập con của $$\mathcal{S}$$, khi đó, $$f(c) \in \{a_1, b_1, c\}$$ và $$f(c) \in \{a_2, b_2, c\}$$ nên $$f(c)$$ phải thuộc giao của 2 tập đó, tức là $$f(c) = c$$.

#### 2.2. Chứng minh chi tiết

Đây là trường hợp số liệu nhỏ nên ta có thể thực hiện tương đối thủ công như sau: trước hết, ta chỉ ra tồn tại $$\mathcal{S}$$ là cơ sở với $$\lvert\mathcal{S}\rvert = 3$$. Cụ thể là

$$\mathcal{S} = \bigl\{\{1, 2, 3\},\; \{1, 2, 4\},\; \{1, 4, 5\}\bigr\}.$$

Xét một hoán vị $$f$$ cố định cả 3 tập trên. Theo Mệnh đề 2 thì vì $$\{1, 2, 3\}, \{1, 4, 5\}$$ có chung nhau số 1 nên $$f(1) = 1$$. Tiếp theo, $$\{1, 2, 3\}$$ và $$\{1, 2, 4\}$$ có chung nhau $$1, 2$$ nên cũng phải có $$f(2) = 2$$. Lại có $$\{1, 2, 4\}$$ và $$\{1, 4, 5\}$$ có chung nhau $$1, 4$$ nên $$f(4) = 4$$. Từ đây xét tập $$\{1, 2, 3\}$$ ta thấy phải có $$f(3) = 3$$, kéo theo $$f(5) = 5$$. Do đó, $$\mathcal{S}$$ thỏa mãn.

Tiếp theo, giả sử tồn tại $$\mathcal{S}$$ là cơ sở mà $$\lvert\mathcal{S}\rvert \le 2$$.

- Nếu $$\lvert\mathcal{S}\rvert = 1$$ thì chỉ có đúng 1 tập con 3 phần tử, nhưng rõ ràng có ít nhất 6 hoán vị cố định nó (cũng chính là số hoán vị của 3 phần tử) nên rõ ràng không thỏa mãn.
- Nếu $$\lvert\mathcal{S}\rvert = 2$$. Không mất tính tổng quát, giả sử $$\mathcal{S}$$ chứa $$\{1, 2, 3\}$$. Khi đó, các cặp hai số sau đây vẫn còn bình đẳng: $$(1, 2), (2, 3), (3, 1), (4, 5)$$ là chưa đúng theo Mệnh đề 1 nên phải còn 1 tập hợp chứa đúng 1 trong 2 số của mỗi cặp trên. Trước hết, sẽ có một tập hợp chỉ chứa 1 mà không chứa 2 (trường hợp chỉ chứa 2 mà không chứa 1 tương tự). Xét tiếp hai trường hợp:
  - Nếu tập đó không chứa 3 thì nó phải là $$\{1, 4, 5\}$$. Khi đó, hai số $$2, 3$$ với $$4, 5$$ vẫn còn bình đẳng nên phải thêm ít nhất 1 tập nữa, không thỏa mãn.
  - Nếu tập đó có chứa số 3 thì nó phải là $$\{1, 3, 4\}$$ hoặc $$\{1, 3, 5\}$$. Khi đó, hai số $$(1, 3)$$ vẫn còn bình đẳng nên cũng không thỏa mãn.

Vậy nên $$\min\lvert\mathcal{S}\rvert = 3$$, ứng với 3 tập ở trên.

#### 2.3. Nhận xét

Ta thấy rằng rõ ràng cách chọn trên là không duy nhất, có thể lấy 3 tập $$\{1, 2, 3\}, \{1, 2, 4\}, \{2, 3, 4\}$$ để có một cơ sở $$\mathcal{S}'$$ khác. Ta xét thêm cho một số giá trị $$n$$ nữa:

- Với $$n = 3$$ thì không tồn tại $$\mathcal{S}$$ nào, vì chỉ có đúng 1 tập là $$\{1, 2, 3\}$$ sẽ không thỏa theo Mệnh đề 1.
- Với $$n = 4$$ thì tương tự lập luận trên, ta có $$\min\lvert\mathcal{S}\rvert = 3$$.
- Với $$n = 6$$ thì $$\min\lvert\mathcal{S}\rvert = 3$$ với ví dụ là 3 tập như đã chọn ở trên. Vì đã chỉ ra được họ này cố định cả 5 phần tử $$\{1, 2, 3, 4, 5\}$$ nên cho dù số 6 không xuất hiện thì ta vẫn phải có $$f(6) = 6$$. Chú ý rằng ở đây nếu chọn ba tập $$\{1, 2, 3\}, \{1, 2, 4\}, \{2, 3, 4\}$$ thì lại không thỏa mãn, vì $$5, 6$$ vẫn còn bình đẳng (cùng không xuất hiện).

---

### 3. Bài toán tổng quát và chặn dưới

#### 3.1. Bài toán tổng quát

Tiếp theo, ta phát biểu bài toán tổng quát và tìm cách đánh giá chặn dưới. Cụ thể là ở đây, ta thay tập gốc ban đầu có 5 phần tử sang tập bất kỳ có $$n$$ phần tử; họ tập con 3 phần tử chuyển thành họ tập con $$k$$ phần tử.

Gọi $$\mathcal{S}$$ là họ các tập con cần sử dụng. Trước hết ta cũng có các điều kiện cần tương tự như trường hợp $$k = 3$$ như sau:

- Với mọi cặp 2 phần tử $$a, b$$ nào đó, tồn tại một tập con trong $$\mathcal{S}$$ chứa đúng 1 trong 2 phần tử này.
- Có không quá 1 số không xuất hiện trong tập nào (hệ quả của điều kiện nêu trên).
- Nếu trong $$\mathcal{S}$$ có 2 tập con có chung nhau đúng 1 phần tử thì phần tử đó phải cố định với mọi hoán vị cố định $$\mathcal{S}$$.

#### 3.2. Đánh giá chặn dưới

Trở lại bài toán, gọi $$x$$ là số các phần tử xuất hiện trong ít nhất 2 tập, $$y$$ là số các phần tử xuất hiện trong đúng 1 tập. Khi đó do có không quá 1 phần tử không xuất hiện trong tập nào nên

$$x + y \ge n - 1.$$

Gọi $$m$$ là số tập con cần sử dụng thì do mỗi tập con có chứa đúng $$k$$ phần tử nên đếm số mối quan hệ (tập con, phần tử), ta sẽ có được

$$km \ge 2x + y.$$

Mà $$y$$ là số các phần tử xuất hiện trong đúng 1 tập nên số lượng này sẽ không vượt quá số tập hợp là $$m$$ (nếu không thì sẽ có phần tử xuất hiện trong nhiều hơn 1 tập có cùng phần tử duy nhất). Khi đó $$y \le m$$ nên $$x \ge n - m - 1$$. Từ đây suy ra

$$km \ge n + (n - m - 1) - 1 \iff m \ge \frac{2(n - 1)}{k + 1}.$$

Từ đó suy ra chặn dưới của $$m$$ là $$m_0 = \left\lceil \frac{2(n - 1)}{k + 1} \right\rceil$$.

---

### 4. Xây dựng mô hình

#### 4.1. Bổ sung ràng buộc

Ta sẽ chỉ ra cách xây dựng các tập hợp cho họ $$\mathcal{S}$$ thỏa mãn đề bài với kích thước đúng bằng $$m_0$$ với giả sử bổ sung rằng *"không có phần tử nào xuất hiện trong nhiều hơn 2 tập con"*.

Ta cần có một ước lượng quan trọng là: số phần tử xuất hiện 2 lần sẽ không vượt quá số tổ hợp chập 2 của các tập hợp. Thật vậy, giả sử rằng $$x > C_m^2$$ thì theo nguyên lý Dirichlet, sẽ có hai phần tử nào đó cùng xuất hiện trong hai tập hợp (và chúng sẽ không xuất hiện ở vị trí nào khác) nên sẽ bị vi phạm tính chất (1). Tiếp theo, đặt

$$2(n - 1) = a(k + 1) + r$$

với $$a \in \mathbb{N}^*$$ và $$r \in \{0, 1, \dots, k\}$$.

- Nếu $$r = 0$$ thì $$m = a$$, khi đó tất cả các đánh giá phải xảy ra đẳng thức, tức là

$$\begin{cases} x + y = n - 1 \\ 2x + y = km \\ y = m \end{cases}$$

nên giải ra được $$y = m = a$$ và $$x = n - m - 1 = \frac{a(k + 1)}{2} - a = \frac{a(k - 1)}{2}$$. Đối chiếu với ràng buộc ở trên thì

$$x \le C_m^2 = C_a^2 \iff \frac{a(k - 1)}{2} \le \frac{m(m - 1)}{2}$$

hay

$$k \le a = \frac{2(n - 1)}{k + 1} \iff n - 1 \ge \frac{k(k + 1)}{2}.$$

- Nếu $$r > 0$$ thì $$m = a + 1$$. Khi đó, ta vẫn sẽ có $$2x + y = km$$ nhưng $$x + y \in \{n - 1, n\}$$ nên sẽ có $$x \in \{km - n + 1, km - n\}$$. Đánh giá tương tự trên, ta sẽ có

$$n \ge \frac{k(k + 1)}{2} \quad \text{hoặc} \quad n - 1 \ge \frac{k(k + 1)}{2}$$

(tùy thuộc vào có hay không phần tử không xuất hiện lần nào).

#### 4.2. Xây dựng và chứng minh bằng mô hình đồ thị

Tiếp theo, ta sẽ xây dựng bằng ý tưởng đồ thị. Các bước cụ thể như sau: gọi $$A, B$$ lần lượt là tập hợp các phần tử xuất hiện 2 lần, 1 lần. Ký hiệu $$\lvert A\rvert = x, \lvert B\rvert = y$$ và luôn có $$2x + y = km$$. Dựa vào việc lựa chọn $$x + y = n - 1$$ hay $$x + y = n$$ (tương ứng với có hay không có phần tử không xuất hiện), ta sẽ tính được cặp giá trị $$x, y$$. Dĩ nhiên ở đây phải có $$x \le C_m^2$$ và $$y \le m$$. Để đơn giản, ta chọn $$A$$ là $$x$$ số nguyên dương đầu tiên $$\{1, 2, \dots, x\}$$.

Ta xây dựng cho $$k - 1$$ vị trí đầu tiên của mỗi tập hợp bằng các phần tử trong tập $$A$$. Các phần tử trong $$B$$ chỉ điền vào vị trí thứ $$k$$ của mỗi tập con trong họ $$\mathcal{S}$$. Việc phân bố các phần tử trong $$A$$ vào các tập hợp phải thỏa mãn:

- Mỗi phần tử xuất hiện đúng 2 lần ở 2 tập con khác nhau.
- Hai tập bất kỳ có chung nhau đúng 1 phần tử.

Để thực hiện được điều này, ta xét một đồ thị đầy đủ $$G = (V, E)$$ trong đó $$V$$ là tập đỉnh đại diện cho $$m$$ tập con trong họ $$\mathcal{S}$$, còn $$E$$ là tập cạnh đại diện cho các phần tử trong tập $$A$$. Hai tập có chung phần tử thì sẽ nối nhau bởi một cạnh, và vì điều kiện ở trên nên đây sẽ là graph đơn vô hướng.

Như thế, ta sẽ đánh số các cạnh của đồ thị $$G$$ bởi các số lấy từ $$A$$, mỗi số dùng một lần. Do $$\lvert E\rvert \ge \lvert A\rvert$$ nên điều này sẽ luôn thực hiện được (và có thể có vài cạnh chưa được dùng đến). Sau đó, số $$x$$ điền trên cạnh nối cho hai đỉnh đại diện cho tập con $$V_1, V_2$$ thì $$x \in V_1, V_2$$. Chú ý rằng có thể xảy ra tình huống $$(k - 1)m < 2x$$ nên có một số phần tử của $$A$$ sẽ được chọn làm phần tử thứ $$k$$ cho hai tập nào đó của $$\mathcal{S}$$.

Cuối cùng, các tập con của họ $$\mathcal{S}$$ sẽ còn trống vị trí thứ $$k$$, ta điền vào đó các phần tử của $$B$$ sao cho không có hai phần tử nào cùng thuộc một tập hợp. Do $$\lvert B\rvert \le m$$ nên điều này sẽ luôn thực hiện được. Không khó để thấy mô hình xây dựng ở trên là thỏa mãn. Xét hoán vị $$f$$ cố định tất cả các tập con của họ $$\mathcal{S}$$ được xây dựng như trên:

- Với mỗi phần tử $$a \in A$$, sẽ có đúng hai tập $$V_1, V_2$$ chứa nó (và 2 tập đó giao nhau là $$a$$) nên hoán vị $$f$$ cố định $$V_1, V_2$$ cũng sẽ thỏa $$f(a) = a$$. Vì thế $$f$$ cố định tất cả phần tử của $$A$$.
- Với mỗi phần tử $$b \in B$$, sẽ có một tập con nào đó chỉ chứa nó và chứa thêm $$k - 1$$ phần tử của $$A$$ (đã được cố định) nên ta cũng sẽ có $$f(b) = b$$.
- Cuối cùng, nếu còn một phần tử chưa xuất hiện thì nó cũng sẽ được cố định do $$n - 1$$ phần tử kia đã cố định rồi.

#### 4.3. Ví dụ minh họa

Ta xét các ví dụ sau:

**Ví dụ 1.** Với $$n = 22, k = 6$$ thì tính được số tập con của họ $$\mathcal{S}$$ là

$$m = \left\lceil \frac{2(n - 1)}{k + 1} \right\rceil = 6.$$

Do trong trường hợp này có phép chia hết nên bắt buộc phải bỏ đi một phần tử, giả sử là phần tử $$22$$. Đồng thời, ta cũng có

$$\begin{cases} x + y = 21 \\ 2x + y = 6 \times 6 \end{cases} \iff \begin{cases} x = 15 \\ y = 6 \end{cases}$$

![Mô hình đồ thị đầy đủ K_6 với m = 6 tập và 15 phần tử](/public/epsilon/so-24/figures/fig09-1.svg)

nên có $$15$$ phần tử xuất hiện 2 lần, và $$6$$ phần tử xuất hiện 1 lần. Xét mô hình đồ thị như trên, các cạnh được đánh số dựa vào thứ tự từ điển của các tên cặp đỉnh mà nó nối. Từ mô hình trên, ta có 6 tập hợp như sau:

$$\begin{aligned}
A &= \{1, 2, 3, 4, 5\}, \\
B &= \{1, 6, 7, 8, 9\}, \\
C &= \{2, 6, 10, 11, 12\}, \\
D &= \{3, 7, 10, 13, 14\}, \\
E &= \{4, 8, 11, 13, 15\}, \\
F &= \{5, 9, 12, 14, 15\}.
\end{aligned}$$

Từ đó ta sẽ tiến hành xây dựng được mô hình đầy đủ của cả 6 tập:

| Tập | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 |
| :---: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| 1 | × | × | × | × | × | | | | | | | | | | | × | | | | | |
| 2 | × | | | | | × | × | × | × | | | | | | | | × | | | | |
| 3 | | × | | | | × | | | | × | × | × | | | | | | × | | | |
| 4 | | | × | | | | × | | | × | | | × | × | | | | | × | | |
| 5 | | | | × | | | | × | | | × | | × | | × | | | | | × | |
| 6 | | | | | × | | | | × | | | × | | × | × | | | | | | × |

*Mô tả việc phân bố các phần tử vào tập hợp.*

**Ví dụ 2.** Xét ví dụ $$n = 99, k = 10$$ thì số tập con của họ $$\mathcal{S}$$ là $$m = \left\lceil \frac{2(n - 1)}{k + 1} \right\rceil = 18$$. Do ở đây không có phép chia hết nên việc xây dựng có phần linh hoạt hơn.

- Nếu không bỏ đi phần tử $$99$$ thì ta có

$$\begin{cases} x + y = 99 \\ 2x + y = 18 \times 10 \end{cases} \iff \begin{cases} x = 81 \\ y = 18. \end{cases}$$

Do vừa có $$y = m$$ nên mô hình xây dựng tương tự Ví dụ 1 ở trên.

- Nếu bỏ đi phần tử $$99$$ thì ta có

$$\begin{cases} x + y = 98 \\ 2x + y = 18 \times 10 \end{cases} \iff \begin{cases} x = 82 \\ y = 16. \end{cases}$$

Ở đây ta có $$2x = 164 > 162 = (k - 1)m$$ nên khi dùng 82 phần tử xuất hiện 2 lần để xây dựng cho $$k - 1$$ phần tử đầu của mỗi tập con, sẽ còn một phần tử xuất hiện ở cả vị trí thứ $$k$$ của 2 tập con nào đó. Cuối cùng, ta điền nốt phần tử thứ $$k$$ của mỗi tập con bởi 16 phần tử xuất hiện 1 lần.

---

### 5. Kết luận và hướng phát triển

Trong mục trước, ta chỉ xét trường hợp mỗi phần tử xuất hiện không quá 2 lần nên cần phải có ràng buộc $$n - 1 \ge \frac{k(k + 1)}{2}$$ hoặc $$n \ge \frac{k(k + 1)}{2}$$. Điều này có nghĩa là cách xây dựng sẽ không dùng được cho mọi trường hợp của $$(n, k)$$.

Rõ ràng trường hợp $$k = n$$ thì bài toán không có lời giải, do mỗi tập con đều phải lấy đủ cả $$n$$ phần tử, nên không thể tạo ra sự khác biệt trong việc xuất hiện của từng phần tử. Ta xét tiếp $$k = n - 1$$ thì xét hết tất cả các tập con có $$k$$ phần tử của $$n$$ phần tử, và dễ thấy họ các tập con này sẽ thỏa mãn. Vì thế nên tiếp theo, ta chỉ quan tâm $$(n, k)$$ thỏa mãn

$$k < n < \frac{k(k + 1)}{2}.$$

Như thế, với những bộ $$(n, k)$$ không thỏa điều kiện trên (rõ ràng vẫn sẽ tồn tại một họ $$\mathcal{S}$$ nào đó) thì để tìm ra $$\min\lvert\mathcal{S}\rvert$$ ta có thể suy ra ngay rằng sẽ có phần tử nào đó xuất hiện ở ít nhất 3 tập hợp trong mô hình cần tìm. Khi đó, ta sẽ có $$m \ge \left\lceil \frac{2(n - 1)}{k + 1} \right\rceil + 1$$ (do không thể lấy được chặn dưới cũ nữa).

**Ví dụ 3.** Xét $$(n, k) = (14, 5)$$ thì $$m = 5$$. Gọi $$x, y$$ lần lượt là số phần tử xuất hiện trong 2, 1 tập và giả sử chỉ có những phần tử như thế thì

$$\begin{cases} x + y = 14 \\ 2x + y = 5 \times 5 \end{cases} \iff \begin{cases} x = 11 \\ y = 3 \end{cases}$$

không thỏa do $$x = 11 > C_5^2 = 10$$. Ta cho một phần tử $$14$$ không xuất hiện, còn phần tử $$1$$ xuất hiện 3 lần thì ta có hệ

$$\begin{cases} x + y = 12 \\ 2x + y + 3 = 25 \end{cases} \iff \begin{cases} x = 10 \\ y = 2. \end{cases}$$

Ta xây dựng theo mô hình graph bằng cách điền các số từ $$2 \to 11$$ vào các cạnh của graph đầy đủ như bên dưới. Từ đó ta có họ $$\mathcal{S}$$ gồm $$m = 5$$ tập như sau:

$$\begin{cases}
A = \{1, 2, 3, 4, 5\}, \\
B = \{1, 2, 6, 7, 8\}, \\
C = \{1, 3, 6, 9, 10\}, \\
D = \{4, 7, 10, 11, 12\}, \\
E = \{5, 8, 9, 11, 13\}.
\end{cases}$$

![Mô hình đồ thị đầy đủ K_5 với m = 5 tập và 11 phần tử](/public/epsilon/so-24/figures/fig09-2.svg)

Ta có nhận xét tổng quát: nếu một phần tử $$x \in \{1, 2, \dots, n\}$$ xuất hiện trong một nhóm gồm ít nhất 2 tập con thì hoán vị $$f(x)$$ sẽ thuộc phần giao của các tập đó. Trong trường hợp giao của các tập đó có số phần tử là 1 thì ta sẽ có $$f(x) = x$$.

Điều này cho phép ta xây dựng một số phần tử xuất hiện trong nhiều hơn 2 tập con. Từ ý tưởng này, ta thấy rằng chỉ cần bố trí các phần tử thích hợp trong $$m$$ tập thì sẽ đáp ứng được số lượng phần tử là

$$n \le C_m^0 + C_m^1 + C_m^2 + \dots + C_m^m = 2^m.$$

Kết luận, trên cơ sở đánh giá số lượt xuất hiện của mỗi phần tử trong các tập hợp, chúng tôi đã thiết lập được chặn dưới cho cơ sở và xây dựng được cơ sở bằng mô hình lý thuyết đồ thị. Bước xây dựng chỉ thành công với những dữ liệu thích hợp, trường hợp tổng quát đang được nghiên cứu thêm. Với đặc điểm của bài toán, ta có thể nghiên cứu đến khả năng ứng dụng của nó vào các bài toán lưu trữ nói riêng hay các bài toán trong khoa học máy tính nói chung.

---

### Tài liệu

[1] Sean Eberhard, Kevin Ford, Ben Green. *Permutations fixing a k-set*. International Mathematics Research Notices, Volume 2016, Issue 21, November 2016, Pages 6713–6731, 2016.  
[2] P. Diaconis, J. Fulman, R. Guralnick. *On fixed points of permutations*. J. Algebraic Combin., 28(1):189–218, 2008.  
[3] D. R. Stinson, R. Wei. *Combinatorial Batch Codes*. Communications in Advanced Mathematical, 2009.  
[4] J. Jung, C. Mummert, E. Niese, M. Schroeder. *On erasure combinatorial batch codes*. Designs, Codes and Cryptography, 2018.  
[5] Y. Ishai, E. Kushilevitz, R. Ostrovsky. *Batch codes and their applications*. Proceedings of STOC 2004, ACM Press, page 262–271, 2004.
