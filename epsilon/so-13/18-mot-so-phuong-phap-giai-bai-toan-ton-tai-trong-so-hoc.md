---
layout: epsilon_article
issue_slug: "so-13"
slug: "18-mot-so-phuong-phap-giai-bai-toan-ton-tai-trong-so-hoc"
section: "Số học"
title: "Một số phương pháp giải bài toán tồn tại trong số học"
author: "Lê Xuân Đại"
pages: "209–232"
year: 2017
lang: vi
permalink: /epsilon/so-13/mot-so-phuong-phap-giai-bai-toan-ton-tai-trong-so-hoc/
---

**Tác giả:** Lê Xuân Đại *(Trường THPT chuyên Vĩnh Phúc, Vĩnh Phúc)*

Đã có khá nhiều chuyên đề về số học được viết và thường tập trung vào các chủ đề như phương trình nghiệm nguyên, đồng dư chia hết, cấp của phần tử, số chính phương,... Tuy nhiên trong các đề thi học sinh giỏi hiện nay xuất hiện khá nhiều bài toán về sự tồn tại của một tập hợp số thỏa mãn điều kiện cho trước. Đây là chủ đề rất khó bởi tính đa dạng của nó và cũng giống như trong tổ hợp thì cách xây dựng không hề tự nhiên chút nào. Có thể thấy các chuyên đề về bài toán tồn tại trong số học và tổ hợp rất ít và chưa được quan tâm đúng mức. Chính vì vậy tác giả mạnh dạn viết về một số phương pháp cũng như hướng tiếp cận với bài toán về sự tồn tại trong số học.

## 1. Phương pháp quy nạp

Tư tưởng quy nạp để chứng minh sự tồn tại của một số nguyên thỏa mãn điều kiện cho trước rõ ràng rất tự nhiên và phổ biến. Việc xây dựng một tập hợp các số thỏa mãn yêu cầu của bài toán dựa trên nguyên lý quy nạp sẽ khiến vấn đề trở nên đơn giản hơn.

**Bài toán 1.** *(IMO 2013)* Chứng minh rằng với mỗi cặp số nguyên dương $$k$$ và $$n$$ luôn tồn tại $$k$$ số nguyên dương $$m_1, m_2, \ldots, m_k$$ thỏa mãn

$$1 + \frac{2^k - 1}{n} = \left(1 + \frac{1}{m_1}\right)\left(1 + \frac{1}{m_2}\right)\cdots\left(1 + \frac{1}{m_k}\right).$$

**Lời giải.** Từ việc cần biểu diễn vế trái theo các nhân tử đồng dạng, ta nghĩ tới phương pháp chứng minh bằng quy nạp theo biến $$k$$.

Thật vậy, với $$k = 1$$ thì kết quả là hiển nhiên (chọn $$m_1 = n$$). Giả sử bài toán đúng đến $$k-1$$, ta cần chứng minh nó đúng với $$k$$. Xét các trường hợp sau:

- Với $$n = 2t - 1$$, ta có

  $$1 + \frac{2^k - 1}{2t - 1} = \frac{2t + 2^k - 2}{2t - 1} = \frac{t + 2^{k-1} - 1}{t} \cdot \frac{2t}{2t - 1} = \left(1 + \frac{2^{k-1} - 1}{t}\right)\left(1 + \frac{1}{2t - 1}\right). \qquad (1)$$

  Theo giả thiết quy nạp thì tồn tại các số $$m_1, m_2, \ldots, m_{k-1}$$ sao cho

  $$1 + \frac{2^{k-1} - 1}{t} = \left(1 + \frac{1}{m_1}\right)\left(1 + \frac{1}{m_2}\right)\cdots\left(1 + \frac{1}{m_{k-1}}\right).$$

  Khi đó ta chọn $$m_k = 2t - 1$$ sẽ thỏa mãn yêu cầu bài toán.

- Với $$n = 2t$$, ta có

  $$1 + \frac{2^k - 1}{2t} = \frac{2t + 2^k - 1}{2t} = \frac{2t + 2^k - 1}{2t + 2^k - 2} \cdot \frac{t + 2^{k-1} - 1}{t} = \left(1 + \frac{1}{2t + 2^k - 2}\right)\left(1 + \frac{2^{k-1} - 1}{t}\right). \qquad (2)$$

  Theo giả thiết quy nạp thì tồn tại các số $$m_1, m_2, \ldots, m_{k-1}$$ sao cho

  $$1 + \frac{2^{k-1} - 1}{t} = \left(1 + \frac{1}{m_1}\right)\left(1 + \frac{1}{m_2}\right)\cdots\left(1 + \frac{1}{m_{k-1}}\right).$$

  Khi đó ta chọn $$m_k = 2t + 2^k - 2$$ sẽ thỏa mãn yêu cầu bài toán.

Từ đó suy ra điều phải chứng minh.

*Nhận xét.* Mấu chốt của bài toán là quy nạp theo biến $$k$$ và hai đẳng thức quan trọng $$(1)$$, $$(2)$$ ứng với trường hợp $$n$$ lẻ và chẵn. Để bước quy nạp được đơn giản ta thường phải sử dụng thêm các đẳng thức đặc biệt liên quan đến cấu trúc bài toán, ta xét bài toán tiếp theo sau đây.

**Bài toán 2.** *(Bulgarian MO)* Chứng minh rằng với mọi số nguyên $$n \geqslant 3$$, tồn tại các số nguyên dương lẻ $$x, y$$ sao cho

$$7x^2 + y^2 = 2^n.$$

**Lời giải.** Ta sẽ chứng minh tồn tại các số nguyên dương lẻ $$x_n, y_n$$ sao cho

$$7x_n^2 + y_n^2 = 2^n, \quad n \geqslant 3.$$

Với $$n = 3$$, ta có thể chọn $$x_3 = y_3 = 1$$.

Giả sử mệnh đề đúng với $$n$$. Ta cần xây dựng một cặp $$(x_{n+1}, y_{n+1})$$ các số nguyên dương lẻ sao cho $$7x_{n+1}^2 + y_{n+1}^2 = 2^{n+1}$$. Thật vậy, ta có đẳng thức sau

$$7\left(\frac{x_n \pm y_n}{2}\right)^2 + \left(\frac{7x_n \mp y_n}{2}\right)^2 = 2\left(7x_n^2 + y_n^2\right) = 2^{n+1}.$$

Chú ý là một trong hai số $$\frac{x_n + y_n}{2}$$, $$\frac{\lvert x_n - y_n \rvert}{2}$$ là lẻ. Giả sử $$\frac{x_n + y_n}{2}$$ lẻ thì

$$\frac{7x_n - y_n}{2} = 3x_n + \frac{x_n - y_n}{2}$$

cũng là số lẻ, do đó ta chọn

$$x_{n+1} = \frac{x_n + y_n}{2} \quad \text{và} \quad y_{n+1} = \frac{\lvert 7x_n - y_n \rvert}{2}.$$

Nếu $$\frac{\lvert x_n - y_n \rvert}{2}$$ lẻ, thì

$$\frac{7x_n + y_n}{2} = 3x_n + \frac{x_n + y_n}{2}$$

cũng lẻ, do đó ta chọn

$$x_{n+1} = \frac{\lvert x_n - y_n \rvert}{2} \quad \text{và} \quad y_{n+1} = \frac{7x_n + y_n}{2}.$$

Ta có điều phải chứng minh.

**Một số bài tập tương tự**

**Bài toán 3.** Chứng minh rằng với mọi số nguyên $$n \geqslant 2$$, tồn tại các số nguyên dương lẻ $$x, y$$ sao cho $$\lvert x^2 - 17y^2 \rvert = 4^n$$.

**Bài toán 4.** Chứng minh rằng với mọi số nguyên dương $$n$$, tồn tại các số nguyên $$x, y$$ sao cho $$x^2 + xy + y^2 = 7^n$$.

**Bài toán 5.** Chứng minh rằng với mọi số nguyên $$n$$, tồn tại các số nguyên dương lẻ $$x, y, z$$ sao cho $$x^2 + y^2 + z^2 = 59^n$$.

**Bài toán 6.** Chứng minh rằng với mọi số nguyên $$n \geqslant 3$$, tồn tại các số nguyên dương $$x_1, x_2, \ldots, x_n, x_{n+1}$$ sao cho

$$\frac{1}{x_1^2} + \frac{1}{x_2^2} + \cdots + \frac{1}{x_n^2} = \frac{n+1}{x_{n+1}^2}.$$

**Lời giải.** Xét $$n = 3$$, từ $$5^2 = 3^2 + 4^2$$ ta được $$\frac{1}{12^2} + \frac{1}{15^2} = \frac{1}{20^2}$$, suy ra

$$\frac{1}{2^2} = \frac{2}{12^2} + \frac{2}{12^2} = \frac{1}{12^2} + \frac{1}{12^2} + \frac{1}{15^2} + \frac{1}{20^2} = \frac{1}{(12\cdot 15)^2} + \frac{1}{(15\cdot 20)^2} + \frac{1}{(20\cdot 20)^2} + \frac{1}{(2\cdot 12^2)^2}.$$

Do đó $$(x_1, x_2, x_3, x_4) = (12\cdot 15,\, 15\cdot 20,\, 20^2,\, 2\cdot 12^2)$$ thỏa mãn.

Giả sử tồn tại bộ $$(x_1, x_2, \ldots, x_n, x_{n+1})$$ thỏa mãn

$$\frac{1}{x_1^2} + \frac{1}{x_2^2} + \cdots + \frac{1}{x_n^2} = \frac{n+1}{x_{n+1}^2}.$$

Khi đó rõ ràng

$$\frac{1}{x_1^2} + \frac{1}{x_2^2} + \cdots + \frac{1}{x_n^2} + \frac{1}{x_{n+1}^2} = \frac{n+2}{x_{n+1}^2},$$

nên mệnh đề cũng đúng với $$(n+1)$$. Bài toán được chứng minh hoàn toàn.

**Một số bài tập tương tự**

**Bài toán 7.** Chứng minh rằng với mọi số nguyên $$n \geqslant 6$$, tồn tại các số nguyên dương $$x_1, x_2, \ldots, x_n$$ sao cho

$$\frac{1}{x_1^2} + \frac{1}{x_2^2} + \cdots + \frac{1}{x_n^2} = 1.$$

**Bài toán 8.** Chứng minh rằng với mọi số nguyên $$n \geqslant 412$$, tồn tại các số nguyên dương $$x_1, x_2, \ldots, x_n$$ sao cho

$$\frac{1}{x_1^3} + \frac{1}{x_2^3} + \cdots + \frac{1}{x_n^3} = 1.$$

**Bài toán 9.** Chứng minh rằng với mọi số nguyên $$n \geqslant 2$$, tồn tại các số nguyên dương $$x_0 < x_1 < \cdots < x_n$$ sao cho

$$\frac{1}{x_0^3} + \frac{1}{x_1^3} + \cdots + \frac{1}{x_n^3} = 2.$$

**Bài toán 10.** *(Gặp gỡ toán học 2015)*

a) Tìm tất cả các số nguyên dương lẻ $$t$$ thỏa mãn tính chất: Với mọi số nguyên dương $$k$$, tồn tại số nguyên dương $$a_k$$ sao cho $$a_k^2 + t$$ chia hết cho $$2^k$$.

b) Chứng minh rằng tồn tại một dãy số nguyên dương $$(a_k)$$ sao cho $$a_k^2 + 7$$ chia hết cho $$2^k$$ và $$\frac{a_{k+1}^2 + 7}{2^{k+1}}$$ chia hết cho $$\frac{a_k^2 + 7}{2^k}$$ với mọi $$k = 1, 2, 3, \ldots$$

**Lời giải.** a) Ta sẽ chứng minh rằng các số $$t$$ cần tìm có dạng $$8m + 7$$.

- *Điều kiện cần:* Ta phải có $$a_k^2 \equiv -t \pmod{2^k}$$ với mọi $$k \geqslant 1$$. Rõ ràng một số chính phương khi chia 8 chỉ có các số dư là $$0, 1, 4$$; đồng thời do $$t$$ là số lẻ nên $$1 \equiv -t \pmod 8$$, nghĩa là $$t$$ chỉ có thể có dạng $$8m + 7$$.

- *Điều kiện đủ:* Giả sử $$t$$ có dạng $$8m + 7$$, ta sẽ xây dựng dãy các số $$a_k$$ bằng quy nạp. Với $$k = 1, 2, 3$$, chọn $$a_1 = a_2 = a_3 = 1$$ thì dễ thấy các giá trị này thỏa mãn.

  Giả sử ta có $$a_k^2 \equiv -t \pmod{2^k}$$ và $$a_k$$ lẻ với $$k \geqslant 3$$. Khi đó $$d = \frac{a_k^2 + t}{2^k}$$ là số chẵn hoặc lẻ. Ta xét hai trường hợp:

  - Nếu $$d$$ chẵn thì $$a_k^2 + t \equiv 0 \pmod{2^{k+1}}$$, lúc đó ta chọn $$a_{k+1} = a_k$$ là xong.
  - Nếu $$d$$ lẻ thì $$a_k^2 + t \equiv 2^k \pmod{2^{k+1}}$$, lúc đó ta chọn $$a_{k+1} = a_k + 2^{k-1}$$. Ta có

    $$a_{k+1}^2 + t = (a_k + 2^{k-1})^2 + t = a_k^2 + 2^k \cdot a_k + 2^{2k-2} + t = 2^k \left(\frac{a_k^2 + t}{2^k} + a_k + 2^{k-2}\right) \equiv 2^k(d + a_k) \equiv 0 \pmod{2^{k+1}}.$$

  Do đó số $$a_{k+1}$$ cũng thỏa mãn. Vậy theo nguyên lý quy nạp thì có thể xây dựng được dãy $$(a_k)$$ thỏa mãn với $$k$$ tùy ý. Vậy các số $$t$$ cần tìm có dạng $$8m + 7$$.

b) Ta cũng xây dựng bằng quy nạp theo phương pháp trên. Đầu tiên vẫn chọn $$a_1 = a_2 = a_3 = 1$$. Giả sử $$a_k^2 + 7 \vdots 2^k$$ với $$k \geqslant 3$$. Xét công thức $$a_{k+1} = \frac{a_k^2 - 2a_k + 7}{2}$$. Khi đó

$$a_{k+1}^2 + 7 = \left(\frac{a_k^2 - 2a_k + 7}{2}\right)^2 + 7 = \frac{(a_k^2 + 7)(a_k^2 - 4a_k + 11)}{4}.$$

Suy ra

$$\frac{a_{k+1}^2 + 7}{2^{k+1}} = \frac{a_k^2 + 7}{2^k} \cdot \frac{a_k^2 - 4a_k + 11}{8}.$$

Ta chỉ cần chứng minh $$\frac{a_k^2 - 4a_k + 11}{8}$$ là số nguyên. Thật vậy, do $$a_k$$ lẻ nên đặt $$a_k = 2b_k + 1$$ ta được

$$a_k^2 - 4a_k + 11 = 4b_k(b_k - 1) + 8 \equiv 0 \pmod 8,$$

do đó $$\frac{a_k^2 - 4a_k + 11}{8} \in \mathbb{Z}$$, tức là số hạng $$a_{k+1}$$ cũng thỏa mãn. Bài toán được chứng minh.

*Nhận xét.* Đây là bài toán điển hình trong số học về việc xây dựng dãy các số mà phổ biến là quy nạp như trên. Ở ý (b) để tìm được công thức $$a_{k+1} = \frac{a_k^2 - 2a_k + 7}{2}$$ ta có thể thử các trường hợp nhỏ:

$$a_1 = a_2 = a_3 = 1,\quad a_4 = 3,\quad a_5 = 5,\quad a_6 = 11,\quad a_7 = 53.$$

Ta sẽ tìm mối liên hệ giữa $$a_{k+1}$$ và $$a_k$$. Dễ thấy rằng $$a_{k+1}, a_k$$ không có quan hệ tuyến tính, ta đi tìm quan hệ bậc hai dạng $$a_{k+1} = ma_k^2 + na_k + p$$ với $$m, n, p$$ là các số hữu tỷ. Thay $$k = 3, 4, 5$$ vào ta có hệ

$$\begin{cases} m + n + p = 3 \\ 9m + 3n + p = 5 \\ 25m + 5n + p = 11 \end{cases} \iff \begin{cases} m = \dfrac{1}{2} \\ n = -1 \\ p = \dfrac{7}{2}. \end{cases}$$

Từ đó có quan hệ $$a_{k+1} = \frac{a_k^2 - 2a_k + 7}{2}$$ như trên.

**Bài toán 11.** *(Shorlist 2014)* Cho trước số nguyên dương $$n > 1$$. Chứng minh rằng tồn tại vô hạn các số hạng của dãy $$(a_k)_{k \geqslant 1}$$ là lẻ, trong đó $$a_k = \left\lfloor \frac{n^k}{k} \right\rfloor$$.

**Lời giải 1.** Nếu $$n$$ lẻ, đặt $$k = n^m$$ với $$m = 1, 2, \ldots$$ thì $$a_k = n^{n^m - m}$$ là số lẻ với mọi $$m$$.

Ta xét $$n$$ chẵn, đặt $$n = 2^t$$ với $$t \geqslant 1$$ (hoặc $$n = 2^t \cdot q$$ với $$q$$ lẻ). Với mỗi $$m \geqslant 2$$ thì $$n^{2^m} - 2^m = 2^m(2^{t \cdot 2^m - m} q^{2^m} - 1)$$ có một ước nguyên tố lẻ $$p$$, do $$\frac{n^{2^m}}{2^m} > 1$$. Với $$k = p \cdot 2^m$$, ta có

$$n^k = \left(n^{2^m}\right)^p \equiv (2^m)^p = (2^p)^m \equiv 2^m \pmod p.$$

Mặt khác từ $$n^k - 2^m < n^k < n^k + 2^m(p - 1)$$, suy ra

$$\frac{n^k - 2^m}{p \cdot 2^m} < \frac{n^k}{k} < \frac{n^k + 2^m(p - 1)}{p \cdot 2^m} = \frac{n^k - 2^m}{p \cdot 2^m} + 1.$$

Do đó

$$a_k = \left\lfloor \frac{n^k}{k} \right\rfloor = \frac{n^k - 2^m}{p \cdot 2^m}.$$

Vì $$\frac{n^k}{2^m} - 1$$ là một số nguyên lẻ nên $$a_k$$ lẻ, bài toán được chứng minh hoàn toàn.

**Lời giải 2.** Ta sẽ tìm cách chỉ ra các số $$k$$ nhờ sử dụng một bổ đề sau:

*Bổ đề 1.* Cho $$n$$ chẵn, $$n > 2$$ và gọi $$p$$ là một ước nguyên tố của $$n - 1$$. Khi đó $$p^{i+1}$$ là ước của $$n^{p^i} - 1$$ với mọi $$i = 0, 1, \ldots$$

Ta chứng minh bằng quy nạp theo $$i \geqslant 0$$. Thật vậy, trường hợp $$i = 0$$ đúng theo cách chọn $$p$$. Giả sử mệnh đề đúng với $$i$$. Ta có

$$n^{p^{i+1}} - 1 = \left(n^{p^i} - 1\right)\left[n^{p^i(p-1)} + n^{p^i(p-2)} + \cdots + n^{p^i} + 1\right].$$

Do $$n^{p^i} \equiv 1 \pmod p$$ nên

$$n^{p^i(p-1)} + n^{p^i(p-2)} + \cdots + n^{p^i} + 1 \equiv 0 \pmod p,$$

suy ra $$n^{p^{i+1}} - 1$$ chia hết cho $$p^{i+2}$$. Vậy bổ đề được chứng minh.

Trở lại bài toán. Xét $$n$$ chẵn, $$n > 2$$. Theo bổ đề trên ta chỉ cần chọn $$k = p^i$$ sẽ có ngay

$$\left\lfloor \frac{n^{p^i}}{p^i} \right\rfloor = \frac{n^{p^i} - 1}{p^i}$$

là số nguyên lẻ với mọi $$i \geqslant 1$$.

Bây giờ xét $$n = 2$$: Ta thấy ngay $$2^{3\cdot 4^i} - 4^i \vdots 3$$ với mọi $$i \geqslant 1$$. Mặt khác do $$3\cdot 4^i > 2i$$ nên $$2^{3\cdot 4^i} - 4^i \vdots 4^i$$. Do đó $$2^{3\cdot 4^i} - 4^i \vdots 3\cdot 4^i$$, suy ra

$$\left\lfloor \frac{2^{3\cdot 4^i}}{3\cdot 4^i} \right\rfloor = \frac{2^{3\cdot 4^i} - 4^i}{3\cdot 4^i} = \frac{2^{3\cdot 4^i - 2i} - 1}{3}$$

là số nguyên lẻ với mọi $$i \geqslant 1$$. Bài toán được chứng minh hoàn toàn.

*Nhận xét.* Trong trường hợp $$n$$ chẵn, $$n > 2$$ ta cũng có thể xây dựng dãy chỉ số $$(k_i)$$ thỏa mãn theo cách sau: $$k_1 = 1$$ và $$k_{i+1} = n^{k_i} - 1$$ với $$i \geqslant 1$$. Khi đó $$(k_i)$$ là dãy tăng ngặt các số nguyên dương và bằng quy nạp dễ chứng minh được $$k_i \mid n^{k_i} - 1$$ với mọi $$i \geqslant 1$$. Như vậy $$k_i$$ thỏa mãn yêu cầu bài toán.

**Một số bài toán tương tự.**

**Bài toán 12.** Chứng minh rằng nếu $$n$$ nguyên dương và $$n \equiv 1, 2 \pmod 4$$ thì tồn tại các số nguyên không âm $$a_1, a_2, \ldots, a_n$$ thỏa mãn điều kiện

$$\frac{1}{2^{a_1}} + \frac{1}{2^{a_2}} + \cdots + \frac{1}{2^{a_n}} = \frac{a_1}{3} + \frac{a_2}{3} + \cdots + \frac{a_n}{3} = 1.$$

**Bài toán 13.** Tìm tất cả các số $$k$$ nguyên dương sao cho tồn tại 2015 số nguyên dương phân biệt thỏa mãn tổng của 2015 số này chia hết cho tổng của $$k$$ số phân biệt bất kỳ trong 2015 số đó.

**Bài toán 14.** Với mỗi số nguyên dương $$n$$, kí hiệu $$S(n)$$ là tổng các chữ số của nó. Chứng minh rằng tồn tại các số nguyên dương phân biệt $$n_1, n_2, \ldots, n_{2016}$$ sao cho

$$n_1 + S(n_1) = n_2 + S(n_2) = \cdots = n_{2016} + S(n_{2016}).$$

## 2. Phương pháp sử dụng định lí thặng dư Trung hoa

Ngay nội dung của định lý về phần dư Trung hoa đã chứa đựng yếu tố tồn tại về nghiệm của một hệ đồng dư, do đó việc sử dụng định lý này là việc làm hết sức quen thuộc và hay được sử dụng trong các bài toán về sự tồn tại.

**Bài toán 15.** *(Trường hè toán học 2015)* Ta gọi một số là lũy thừa đúng nếu nó có dạng $$a^m$$ với $$a, m$$ nguyên lớn hơn 1. Tìm tất cả các số nguyên dương $$n > 1$$ sao cho tồn tại các số nguyên dương $$b_1, b_2, \ldots, b_n$$ không đồng thời bằng nhau để với mọi $$k$$ nguyên dương thì

$$(b_1 + k)(b_2 + k)\cdots(b_n + k)$$

là lũy thừa đúng?

**Lời giải.** Ta chứng minh mọi hợp số $$n$$ thỏa mãn yêu cầu bài toán.

- *Điều kiện đủ:* Giả sử $$n$$ là hợp số, $$n = rs$$ với $$r > 1, s > 1$$. Ta chọn các số như sau:

  $$b_1 = b_2 = \cdots = b_r = 1,\quad b_{r+1} = b_{r+2} = \cdots = b_n = 2.$$

  Khi đó, với mọi $$k$$ ta có

  $$(b_1 + k)(b_2 + k)\cdots(b_n + k) = (k + 1)^r (k + 2)^{(s-1)r},$$

  là lũy thừa đúng bậc $$r$$.

- *Điều kiện cần:* Ta chứng minh nếu $$n$$ nguyên tố thì $$n$$ không thỏa mãn.

  Thật vậy, giả sử tồn tại bộ số $$(b_1, b_2, \ldots, b_n)$$ thỏa mãn điều kiện đề bài, có thể giả sử $$b_1, b_2, \ldots, b_t$$ là các số đôi một phân biệt, còn mỗi một trong các số $$b_{t+1}, b_{t+2}, \ldots, b_n$$ là sự lặp lại của các số trước, ta có ngay $$t > 1$$ vì các số không đồng thời bằng nhau.

  Giả sử trong các số $$b_1, b_2, \ldots, b_n$$ có $$s_i$$ số bằng $$b_i$$, trong đó $$1 \leqslant i \leqslant t$$ và $$s_1 + s_2 + \cdots + s_t = n$$. Theo định lý phần dư Trung hoa thì với mọi $$a_1, a_2, \ldots, a_t$$ nguyên tố cùng nhau và mọi số nguyên không âm $$r_1, r_2, \ldots, r_t$$ với $$0 \leqslant r_i < a_i,\; i = \overline{1, t}$$, tồn tại số nguyên dương $$m$$ sao cho trong phép chia cho $$a_1, a_2, \ldots, a_t$$ cho số dư tương ứng là $$r_1, r_2, \ldots, r_t$$.

  Xét $$t$$ số nguyên tố phân biệt $$p_1, p_2, \ldots, p_t$$, mỗi số đều lớn hơn tất cả các số $$b_i$$ và đặt $$a_i = p_i^2$$, $$r_i = p_i - b_i$$ với $$i = \overline{1, t}$$. Các số $$p_i^2$$ đôi một nguyên tố cùng nhau và $$0 < r_i < p_i < p_i^2$$ nên điều kiện của định lý phần dư Trung hoa được thỏa mãn.

  Xét số nguyên dương $$m$$ thỏa mãn điều kiện $$m$$ chia $$a_i$$ dư $$r_i$$, ta sẽ chứng minh rằng nếu

  $$(b_1 + m)(b_2 + m)\cdots(b_n + m) = u^v,$$

  thì $$v = 1$$. Xét chỉ số $$i$$ bất kỳ với $$1 \leqslant i \leqslant t$$. Số $$b_i + m$$ khi chia cho $$p_i^2$$ cho số dư $$r_i + b_i = p_i$$ nên suy ra $$b_i + m$$ chia hết cho $$p_i$$ nhưng không chia hết cho $$p_i^2$$. Với $$j \neq i$$ và $$1 \leqslant j \leqslant t$$, ta có $$0 < \lvert b_i - b_j \rvert < p_i$$ nên suy ra $$b_j + m$$ không chia hết cho $$p_i$$.

  Do đó trong phân tích tiêu chuẩn của $$(b_1 + m)(b_2 + m)\cdots(b_n + m)$$, mỗi số $$p_i$$ sẽ có mặt với số mũ $$s_i$$. Vì tích này bằng $$u^v$$ nên $$v$$ là ước số của tất cả các $$s_i$$ và cũng là ước của tổng của chúng, tức là $$n$$. Ngoài ra $$n$$ là số nguyên tố và $$v < n$$ (do $$t > 1$$ nên $$s_i < n$$) nên $$v = 1$$. Do vậy số $$n$$ không thỏa mãn. Bài toán được chứng minh hoàn toàn.

*Nhận xét.* Đây là một ứng dụng hay của định lý thặng dư Trung hoa. Bước đầu tiên kiểm tra với hợp số thì khá rõ, đến số nguyên tố thì cần xử lý nhiều hơn, khai thác tính có nghiệm của các hệ phương trình đồng dư để chỉ ra phản ví dụ.

**Bài toán 16.** Cho số nguyên dương $$n$$. Chứng minh rằng tồn tại vô hạn cặp số nguyên dương $$(a, b)$$ với $$a, b > n$$ sao cho

$$\prod_{i=1}^{n}(a + i) \mid b(b + 2016), \qquad \prod_{i=1}^{n}(a + i) \nmid b, \qquad \prod_{i=1}^{n}(a + i) \nmid (b + 2016).$$

**Lời giải.** Ta sẽ chứng minh bài toán tổng quát sau:

Cho trước các số nguyên dương $$m, k$$. Gọi $$k_1, k_2, \ldots, k_m$$ là các số nguyên dương. Chứng minh rằng tồn tại vô hạn cặp số nguyên dương $$(a, b)$$ sao cho $$\prod_{i=1}^{m}(a + k_i) \mid b(b + k)$$ nhưng $$\prod_{i=1}^{m}(a + k_i) \nmid b$$ và $$\prod_{i=1}^{m}(a + k_i) \nmid (b + k)$$.

Đặt $$k < p_1 < p_2 < \cdots < p_m$$ là $$m$$ số nguyên tố phân biệt. Theo định lý phần dư Trung hoa, tồn tại vô hạn số nguyên dương $$a > m$$ sao cho

$$a \equiv -k_i \pmod{p_i}, \quad \forall i = \overline{1, m}.$$

Đặt $$M = \prod_{i=1}^{m}(a + k_i)$$ thì $$M \equiv 0 \pmod{p_1 p_2 \cdots p_m}$$. Ta viết

$$M = p_1^{\alpha_1} p_2^{\alpha_2} \cdots p_m^{\alpha_m} \cdot q_1^{\beta_1} q_2^{\beta_2} \cdots q_s^{\beta_s},$$

với $$\alpha_i \geqslant 1,\; i = \overline{1, m}$$ và $$\beta_j \geqslant 1,\; j = \overline{1, s}$$ và $$q_1, q_2, \ldots, q_s$$ là $$s$$ ước nguyên tố của $$M$$ khác với $$p_1, p_2, \ldots, p_m$$.

Theo định lý phần dư Trung hoa, tồn tại vô hạn số nguyên dương $$b > m$$ sao cho

$$\begin{cases} b \equiv 0 \pmod{\dfrac{M}{p_m^{\alpha_m}}} \\ b \equiv -k \pmod{p_m^{\alpha_m}}. \end{cases}$$

Chú ý $$k < p_1 < p_2 < \cdots < p_m$$ nên ta có ngay: $$M \nmid b$$, $$M \nmid (b + k)$$ và $$M \mid b(b + k)$$. Bài toán được chứng minh hoàn toàn.

**Bài toán 17.** *(Iran TST 2015)* Cho dãy $$b_1 < b_2 < b_3 < \cdots$$ là dãy các số tự nhiên mà mỗi số hạng là tổng của hai số chính phương. Chứng minh rằng tồn tại vô hạn $$m$$ sao cho $$b_{m+1} - b_m = 2015$$.

**Lời giải.** Xét 2014 số nguyên tố $$p_1, p_2, \ldots, p_{2014}$$ sao cho $$p_i \equiv 3 \pmod 4,\; \forall i = \overline{1, 2014}$$. Theo định lý phần dư Trung hoa, tồn tại vô hạn $$x$$ sao cho:

$$\begin{cases} x \equiv p_i - i \pmod{p_i^2} \\ x \equiv 2 \pmod 8. \end{cases}$$

Khi đó $$x = 2(4k + 1)$$ và $$x + 2015 = 4h + 1$$. Do các số có dạng $$4k + 1$$ đều viết được thành tổng của hai số chính phương nên tồn tại $$m$$ để $$b_{m+1} = x + 2015$$. Ta có

$$\frac{x}{2} = a^2 + b^2 \implies x = (a - b)^2 + (a + b)^2,$$

suy ra tồn tại $$\ell$$ để $$b_\ell = x$$.

Ta sẽ chứng minh $$\ell = m$$. Thật vậy do

$$\begin{cases} x + i \;\vdots\; p_i \\ x + i \;\not\vdots\; p_i^2 \\ p_i \equiv 3 \pmod 4 \end{cases}$$

suy ra không tồn tại $$u, v$$ mà $$x + i = u^2 + v^2$$ (với $$1 \leqslant i \leqslant 2014$$). Do đó $$\ell = m$$, tức là $$b_{m+1} - b_m = 2015$$. Bài toán được chứng minh.

**Bài toán 18.** *(APMO 2011)* Chứng minh rằng với mỗi $$k$$ nguyên dương, $$k \geqslant 2$$, luôn tồn tại một cấp số cộng $$\frac{a_1}{b_1}, \frac{a_2}{b_2}, \ldots, \frac{a_k}{b_k}$$ các số hữu tỷ, trong đó $$a_i, b_i \in \mathbb{Z}^+,\; (a_i, b_i) = 1$$ và các số $$a_1, b_1, a_2, b_2, \ldots, a_k, b_k$$ đều phân biệt.

**Lời giải.** Gọi $$p_1, p_2, \ldots, p_k$$ là $$k$$ số nguyên tố phân biệt sao cho $$k < p_k < p_{k-1} < \cdots < p_1$$. Đặt $$N = p_1 p_2 \cdots p_k$$. Theo định lý phần dư Trung hoa, tồn tại $$x$$ nguyên dương sao cho $$x \equiv -i \pmod{p_i}$$ với mọi $$i = \overline{1, k}$$ và $$x > N^2$$.

Xét dãy gồm $$k$$ số sau:

$$\frac{x + 1}{N}, \quad \frac{x + 2}{N}, \quad \ldots, \quad \frac{x + k}{N}.$$

Hiển nhiên dãy này là một cấp số cộng. Ta có ngay, với mỗi $$i = \overline{1, k}$$ thì $$x + i \vdots p_i$$. Nếu tồn tại $$j \neq i$$ mà $$x + i \vdots p_j$$ thì $$\lvert i - j \rvert \vdots p_j$$. Tuy nhiên $$p_j > k > \lvert i - j \rvert$$, nên ta có điều mâu thuẫn.

Do đó $$x + i$$ chia hết cho $$p_i$$ nhưng không chia hết cho $$p_j$$ với $$j \neq i$$. Đặt $$a_i = \frac{x + i}{p_i}$$, $$b_i = \frac{N}{p_i}$$ với $$i = \overline{1, k}$$. Khi đó $$\frac{a_i}{b_i} = \frac{x + i}{N}$$ và $$(a_i, b_i) = 1$$.

Cuối cùng ta còn phải chứng minh các số $$a_1, b_1, a_2, b_2, \ldots, a_k, b_k$$ phân biệt. Ta có $$x > N^2$$ suy ra

$$a_i = \frac{x + i}{p_i} > \frac{N^2}{p_i} > N > \frac{N}{p_j} = b_j \quad \forall i, j.$$

Rõ ràng các số $$b_i$$ phân biệt. Ta có

$$a_j = \frac{x + j}{p_j} > \frac{x + i}{p_j} > \frac{x + i}{p_i} = a_i, \quad \forall i < j.$$

Vậy $$a_1, b_1, a_2, b_2, \ldots, a_k, b_k$$ phân biệt. Bài toán được chứng minh.

**Bài toán 19.** *(Tạp chí Crux 2015)* Cho $$p$$ nguyên tố lẻ. Chứng minh rằng tồn tại một số tự nhiên $$x$$ sao cho $$x$$ và $$4x$$ đều là căn nguyên thủy modulo $$p$$.

**Lời giải.** Do $$p$$ nguyên tố nên luôn tồn tại căn nguyên thủy modulo $$p$$. Gọi $$a$$ là một căn nguyên thủy modulo $$p$$. Khi đó tồn tại số nguyên dương $$r$$ sao cho $$a^r \equiv 2 \pmod p$$, suy ra $$a^{2r} \equiv 4 \pmod p$$.

Đặt $$p_1, p_2, \ldots, p_\ell$$ là các ước nguyên tố phân biệt của $$p - 1$$. Với mỗi $$1 \leqslant k \leqslant \ell$$, kí hiệu $$s_k$$ là một số nguyên thỏa mãn $$s_k \not\equiv 0 \pmod{p_k}$$ và $$s_k \not\equiv -2r \pmod{p_k}$$. Theo định lý phần dư Trung hoa, tồn tại một số tự nhiên $$m$$ sao cho

$$s_k \equiv m \pmod{p_k}, \quad \forall 1 \leqslant k \leqslant \ell.$$

Khi đó cả $$m$$ và $$m + 2r$$ đều không chia hết cho $$p_k$$, suy ra cả $$m$$ và $$m + 2r$$ đều nguyên tố cùng nhau với $$p - 1$$. Từ đó các số $$m, 2m, 3m, \ldots, (p - 2)m$$ đều không chia hết cho $$p - 1$$, cũng vậy các số $$(m + 2r), 2(m + 2r), 3(m + 2r), \ldots, (p - 2)(m + 2r)$$ đều không chia hết cho $$p - 1$$. Do $$a$$ là căn nguyên thủy modulo $$p$$ nên ta được

$$a^m, a^{2m}, \ldots, a^{(p-2)m} \not\equiv 1 \pmod p,$$

$$a^{m+2r}, a^{2(m+2r)}, \ldots, a^{(p-2)(m+2r)} \not\equiv 1 \pmod p.$$

Từ đó suy ra $$a^m$$ và $$a^{m+2r} \equiv 4a^m \pmod p$$ là căn nguyên thủy modulo $$p$$. Do đó số $$x = a^m$$ là số thỏa mãn yêu cầu bài toán.

**Một số bài toán tương tự**

**Bài toán 20.** Tồn tại hay không tập hợp $$X$$ thỏa mãn đồng thời hai điều kiện sau:

i) Tập $$X$$ gồm 2016 số tự nhiên phân biệt.

ii) Tổng của một số phần tử bất kì trong $$X$$ đều có dạng lũy thừa bậc lớn hơn 1 của một số nguyên dương.

**Bài toán 21.** Cho tập $$S = \{a_1, a_2, \ldots, a_n\}$$ gồm các số nguyên. Chứng minh rằng tồn tại số nguyên $$b$$ sao cho tập $$bS = \{ba_1, ba_2, \ldots, ba_n\}$$ chứa toàn những lũy thừa bậc lớn hơn 1 của một số nguyên nào đó.

**Bài toán 22.** *(Tạp chí Crux 2015)* Cho $$p$$ nguyên tố lẻ. Chứng minh rằng tồn tại một số tự nhiên $$x$$ sao cho $$x$$ và $$4x$$ đều là căn nguyên thủy modulo $$p$$.

## 3. Phương pháp sử dụng hệ thặng dư

Một tính chất cơ bản và hay sử dụng nhất của hệ thặng dư là nếu $$H$$ là hệ thặng dư đầy đủ $$\pmod m$$ thì với mỗi số nguyên $$x$$, luôn tồn tại duy nhất $$n \in H$$ để $$x \equiv n \pmod m$$.

**Bài toán 23.** *(THTT 2010)* Cho $$m, n, d$$ là số nguyên dương thỏa mãn $$m < n$$ và $$(m, d) = (n, d) = 1$$. Chứng minh rằng trong một dãy gồm $$n$$ số nguyên bất kì tạo thành một cấp số cộng với công sai $$d$$ luôn tồn tại hai số khác nhau mà tích của chúng chia hết cho $$mn$$.

**Lời giải.** Xét cấp số cộng công sai $$d$$ là $$a_1, a_2, \ldots, a_n$$.

*Nhận xét.* Với mọi $$k$$ nguyên dương, $$k \leqslant n$$ và $$(k, d) = 1$$ thì trong $$k$$ số hạng liên tiếp của dãy luôn có một số chia hết cho $$k$$. Thật vậy, nhận xét này đúng với $$k = 1$$. Với $$2 \leqslant k \leqslant n$$, hiệu hai số bất kì trong $$k$$ số hạng liên tiếp sẽ có dạng $$jd,\; 0 < j \leqslant k - 1$$. Do $$(k, d) = 1$$ nên $$jd$$ không chia hết cho $$k$$. Do đó $$k$$ số trên tạo thành một hệ thặng dư đầy đủ $$\pmod k$$, suy ra có đúng một số chia hết cho $$k$$. Nhận xét được chứng minh.

Từ nhận xét suy ra trong cấp số cộng này có đúng một số chia hết cho $$n$$ và có ít nhất một số chia hết cho $$m$$. Giả sử $$a_i \vdots n$$ và $$a_j \vdots m$$.

- Nếu $$i \neq j$$ thì $$a_i a_j \vdots mn$$, ta được điều phải chứng minh.
- Nếu $$i = j$$ thì $$a_i \vdots [m, n]$$. Vì $$m < n$$ nên $$t = (m, n) \leqslant \frac{n}{2}$$. Do đó trong cấp số cộng sẽ có $$t$$ số hạng liên tiếp không chứa $$a_i$$. Theo nhận xét trên thì trong $$t$$ số hạng này có một số chia hết cho $$t$$. Giả sử $$a_u \vdots t\; (u \neq i)$$. Khi đó $$a_i a_u \vdots [m, n]\cdot t$$, mà $$[m, n]\cdot t = mn$$. Suy ra $$a_i a_u \vdots mn$$, ta được điều phải chứng minh.

**Bài toán 24.** Cho số nguyên $$m$$. Chứng minh rằng tồn tại các số nguyên $$a, b, k$$, $$a, b$$ lẻ và $$k \geqslant 0$$ sao cho

$$2^m = a^{2015} + b^{2015} + k \cdot 2^{2016}.$$

**Lời giải.** Ta sử dụng hai bổ đề cơ bản sau:

*Bổ đề 2.* Hệ $$H = \{1, 3, 5, \ldots, 2^n - 1\}$$ là hệ thặng dư thu gọn $$\pmod{2^n}$$.

*Bổ đề 3.* Với $$n, r$$ nguyên dương, $$r$$ lẻ thì

$$x \equiv y \pmod{2^n} \iff x^r \equiv y^r \pmod{2^n}.$$

Trở lại bài toán. Từ hai bổ đề trên ta suy ra $$H' = \{1^r, 3^r, 5^r, \ldots, (2^n - 1)^r\}$$ cũng là hệ thặng dư thu gọn $$\pmod{2^n}$$. Áp dụng kết quả này với $$r = 2015$$ và $$n = 2016$$ suy ra tồn tại $$a_0$$ lẻ sao cho

$$2^m - 1 \equiv a_0^{2015} \pmod{2^{2016}}.$$

Khi đó ta chọn $$a \equiv a_0 \pmod{2^{2016}}$$ sao cho $$2^m - 1 - a^{2015} > 0$$ thì bộ

$$(a, b, k) = \left(a, 1, \frac{2^m - 1 - a^{2015}}{2^{2016}}\right)$$

sẽ thỏa mãn yêu cầu bài toán.

**Bài toán 25.** *(VN TST 2001)* Cho dãy số nguyên dương được xác định bởi $$a_0 = 1$$ và

$$a_n = a_{n-1} + a_{\lfloor n/3 \rfloor}, \quad \forall n \geqslant 1.$$

Chứng minh rằng với mọi số nguyên tố $$p \leqslant 13$$, tồn tại vô số số nguyên dương $$k$$ sao cho $$a_k \vdots p$$.

**Lời giải.** Với các số nguyên tố $$p \leqslant 13$$ thì luôn tồn tại một số hạng của dãy chia hết cho $$p$$. Cụ thể

$$a_1 = 2 \vdots 2,\quad a_2 = 3 \vdots 3,\quad a_3 = 5 \vdots 5,\quad a_4 = 7 \vdots 7,\quad a_{11} = 33 \vdots 11,\quad a_{20} = 117 \vdots 13.$$

Tiếp theo, gọi $$n$$ là số nguyên dương sao cho $$a_n \vdots p$$. Ta sẽ chứng minh có vô số số tự nhiên $$m > n$$ sao cho $$a_m \vdots p$$. Thật vậy, từ công thức xác định dãy số ta có

$$a_{3n} = a_{3n-1} + a_n, \quad a_{3n+1} = a_{3n} + a_n = a_{3n-1} + 2a_n, \quad a_{3n+2} = a_{3n+1} + a_n = a_{3n-1} + 3a_n.$$

Từ đó suy ra $$a_{3n}, a_{3n+1}, a_{3n+2}$$ có cùng số dư khi chia cho $$p$$, gọi số dư đó là $$k$$. Nếu $$k = 0$$ thì nhận xét được chứng minh. Nếu $$k \neq 0$$ thì ta xét các số hạng sau của dãy:

$$\begin{aligned}
a_{9n-4} &\equiv a_{9n-4} \pmod p, \\
a_{9n-3} &\equiv a_{9n-4} + a_{3n-1} \equiv a_{9n-4} + k \pmod p, \\
a_{9n-2} &\equiv a_{9n-3} + a_{3n-1} \equiv a_{9n-4} + 2k \pmod p, \\
&\;\vdots \\
a_{9n+8} &\equiv a_{9n+7} + a_{3n+2} \equiv a_{9n-4} + 12k \pmod p.
\end{aligned}$$

Do $$k \neq 0$$ nên $$p$$ số đầu tiên trong dãy 13 số $$a_{9n-4}, a_{9n-3}, a_{9n-2}, \ldots, a_{9n+8}$$ lập thành một hệ thặng dư đầy đủ $$\pmod p$$ và như vậy tồn tại một số chia hết cho $$p$$. Chú ý là $$9n - 4 > n$$ nên nhận xét được chứng minh.

*Nhận xét.* Trong bài toán trên, ta có thể khái quát hóa bằng cách thay số $$3, 13$$ tương ứng bởi $$n, n^2 + n + 1$$ và có lời giải hoàn toàn tương tự.

**Bài toán 26.** *(China Girl MO 2010)* Chứng minh rằng với mọi $$n$$ nguyên dương luôn tồn tại số nguyên tố $$p$$ và số nguyên dương $$m$$ thỏa mãn đồng thời ba điều kiện sau

i) $$p \equiv 5 \pmod 6$$.

ii) $$p$$ không là ước của $$n$$.

iii) $$n \equiv m^3 \pmod p$$.

**Lời giải.** Đầu tiên, ta chọn $$p$$ không là ước của $$n$$. Chú ý điều kiện (i) ta nhớ tới kết quả cơ bản sau: Tồn tại vô hạn số nguyên tố dạng $$6h + 5$$ (việc chứng minh kết quả này dành cho bạn đọc). Từ kết quả này suy ra tồn tại số nguyên tố $$p$$ dạng $$6h + 5$$ mà $$p > n$$.

Cũng dễ chứng minh được rằng với $$p = 6h + 5$$ thì hệ $$H = \{1^3, 2^3, \ldots, (p - 1)^3\}$$ lập thành một hệ thặng dư thu gọn $$\pmod p$$. Do đó tồn tại một số $$m \in \{1, 2, \ldots, p - 1\}$$ sao cho $$n \equiv m^3 \pmod p$$. Vậy bài toán được chứng minh hoàn toàn.

**Một số bài toán tương tự.**

**Bài toán 27.** Cho $$p$$ nguyên tố lẻ và đa thức $$Q(x) = (p - 1)x^p - x - 1$$. Chứng minh rằng tồn tại vô hạn số nguyên dương $$a$$ sao cho $$Q(a) \vdots p^p$$.

**Bài toán 28.** *(China 2008)* Chứng minh rằng:

a) Nếu $$n$$ là số nguyên dương sao cho $$2^n - 1$$ là số nguyên tố thì với mọi bộ số nguyên dương phân biệt $$(a_1, a_2, \ldots, a_n)$$ đều tồn tại $$i, j \in \{1, 2, 3, \ldots, n\}$$ sao cho

$$\frac{a_i + a_j}{(a_i, a_j)} \geqslant 2n - 1.$$

b) Nếu $$n$$ là số nguyên dương sao cho $$2^n - 1$$ là hợp số thì tồn tại bộ số nguyên dương phân biệt $$(a_1, a_2, \ldots, a_n)$$ sao cho

$$\frac{a_i + a_j}{(a_i, a_j)} < 2n - 1 \quad \text{với mọi } i, j \in \{1, 2, 3, \ldots, n\}.$$

## 4. Phương pháp phản chứng

Nội dung của phương pháp phản chứng là giả sử mệnh đề của bài toán sai, khi đó ta tạo ra một giả thiết mới và dùng các suy luận để dẫn đến một điều mâu thuẫn. Với bài toán về sự tồn tại thì phương pháp phản chứng thường dùng để giải quyết các bài toán có câu trả lời là không cho các câu hỏi "tồn tại hay không", hoặc "chứng minh rằng không tồn tại" một số nguyên thỏa mãn yêu cầu nào đó.

**Bài toán 29.** *(Iran TST 2013)* Tồn tại hay không các số nguyên dương $$a, b, c$$ thỏa mãn

$$2013(ab + bc + ca) \mid a^2 + b^2 + c^2.$$

**Lời giải.** Ta sẽ chứng minh không tồn tại 3 số thỏa mãn yêu cầu bài toán bằng phương pháp phản chứng. Thật vậy, giả sử tồn tại $$a, b, c$$ thỏa mãn. Không mất tính tổng quát, có thể giả sử $$\gcd(a, b, c) = 1$$. Ta có

$$a^2 + b^2 + c^2 = 2013k(ab + bc + ca),\quad k \in \mathbb{Z}^+.$$

Suy ra

$$(2013k + 2)(a^2 + b^2 + c^2) = 2013k(a + b + c)^2. \qquad (1)$$

Do $$2013k + 2$$ có dạng $$3t + 2$$ nên tồn tại số nguyên tố $$p \equiv 2 \pmod 3$$ mà $$v_p(2013k + 2)$$ lẻ. Ta xét hai trường hợp sau:

- Nếu $$p = 2$$, do $$a, b, c$$ không thể cùng chẵn nên $$v_2(a^2 + b^2 + c^2) \leqslant 1$$ và

  $$v_2(a^2 + b^2 + c^2) = 0 \iff v_2(a + b + c) = 0.$$

  - Nếu $$v_2(k) \geqslant 2$$ thì $$v_2(2013k + 2) = 1$$. Xét số mũ của $$2$$ trong hai vế của $$(1)$$ ta được:

    $$v_2(k) + 2v_2(a + b + c) = 1 + v_2(a^2 + b^2 + c^2).$$

    Từ đó suy ra $$v_2(k) = 2$$, $$v_2(a + b + c) = 0$$ và $$v_2(a^2 + b^2 + c^2) = 1$$, điều này vô lí.

  - Nếu $$v_2(k) = 1$$ thì $$v_2(2013k + 2) > 1$$. Ta có

    $$v_2(k) + 2v_2(a + b + c) = v_2(2013k + 2) + v_2(a^2 + b^2 + c^2). \qquad (2)$$

    Do $$v_2(2013k + 2)$$ lẻ nên $$v_2(a^2 + b^2 + c^2)$$ chẵn, suy ra $$v_2(a^2 + b^2 + c^2) = 0$$. Thay trở lại $$(2)$$ ta được $$2v_2(a + b + c) = v_2(2013k + 2) - 1 > 0$$, mâu thuẫn.

- Nếu $$p > 2$$, do $$p \mid 2013k + 2$$ nên $$\gcd(2013k, p) = 1$$, từ $$(1)$$ suy ra $$p \mid (a + b + c)$$. Mà

  $$v_p(2013k + 2) + v_p(a^2 + b^2 + c^2) = 2v_p(a + b + c),$$

  và $$v_p(2013k + 2)$$ lẻ nên $$v_p(a^2 + b^2 + c^2) \geqslant 1$$. Do đó $$p \mid (a + b + c)$$ và $$p \mid (a^2 + b^2 + c^2)$$, suy ra

  $$p \mid a^2 + b^2 + (a + b)^2, \quad \text{hay} \quad p \mid \frac{1}{2}\left[(2a + b)^2 + 3b^2\right].$$

  Do $$a, b, c$$ không cùng chia hết cho $$p$$ nên suy ra $$-3$$ là số chính phương $$\pmod p$$, suy ra $$p \equiv 1 \pmod 3$$, mâu thuẫn. Vậy không tồn tại 3 số $$a, b, c$$ thỏa mãn yêu cầu bài toán.

**Bài toán 30.** *(China TST 2015)* Cho $$a_1, a_2, a_3, \ldots$$ là các số nguyên dương phân biệt và số $$c \in \left(0, \frac{3}{2}\right)$$. Chứng minh rằng tồn tại vô hạn số nguyên dương $$k$$ sao cho $$[a_k, a_{k+1}] > ck$$, trong đó kí hiệu $$[x, y]$$ chỉ bội chung nhỏ nhất của $$x$$ và $$y$$.

**Lời giải.** Phản chứng rằng tồn tại số nguyên dương $$L$$ mà $$[a_k, a_{k+1}] \leqslant ck,\; \forall k \geqslant L$$. Trước hết ta đi chứng minh

$$a_k + a_{k+1} + a_{k+2} \leqslant 2c(k + 2), \quad \forall k \geqslant L. \qquad (1)$$

Từ giả thiết suy ra $$a_k, a_{k+1} \leqslant [a_k, a_{k+1}] \leqslant ck$$ và $$a_{k+2} \leqslant [a_{k+1}, a_{k+2}] \leqslant c(k + 1)$$.

Ta sẽ sử dụng kết quả đơn giản sau: Xét hai số nguyên dương $$u, v$$ và $$u \nmid v, v \nmid u$$, khi đó

$$u, v \leqslant \frac{[u, v]}{2}.$$

Ta xét các trường hợp sau:

- *Trường hợp 1.* Nếu $$a_k = \max\{a_k, a_{k+1}, a_{k+2}\}$$, khi đó xét tiếp các trường hợp nhỏ:
  - Nếu $$a_{k+1} \mid a_k$$ thì $$a_{k+1} \leqslant \frac{a_k}{2} \leqslant \frac{ck}{2}$$.
    - Nếu $$a_{k+2} \mid a_{k+1}$$ thì $$a_{k+2} \leqslant \frac{ck}{4}$$, suy ra $$a_k + a_{k+1} + a_{k+2} \leqslant 2ck \leqslant 2c(k + 2)$$.
    - Nếu $$a_{k+2} \nmid a_{k+1}$$ thì $$a_{k+2} \leqslant \frac{c(k+1)}{2}$$, suy ra $$a_k + a_{k+1} + a_{k+2} \leqslant 2c(k + 2)$$.
  - Nếu $$a_{k+1} \nmid a_k$$ thì $$a_k \leqslant \frac{ck}{2}$$, suy ra $$a_k + a_{k+1} + a_{k+2} \leqslant 2c(k + 2)$$.
- *Trường hợp 2.* Nếu $$a_{k+1} = \max\{a_k, a_{k+1}, a_{k+2}\}$$, khi đó xét tiếp các trường hợp nhỏ:
  - Nếu $$a_k \nmid a_{k+1}$$ thì $$a_{k+1} \leqslant \frac{ck}{2}$$, suy ra $$a_k + a_{k+1} + a_{k+2} \leqslant \frac{3}{2}ck \leqslant 2c(k + 2)$$.
  - Nếu $$a_k \mid a_{k+1}$$ thì $$a_k \leqslant \frac{ck}{2}$$, tương tự như trên ta có $$a_k + a_{k+1} + a_{k+2} \leqslant \frac{3}{2}ck \leqslant 2c(k + 2)$$.
- *Trường hợp 3.* Nếu $$a_{k+2} = \max\{a_k, a_{k+1}, a_{k+2}\}$$, tương tự các trường hợp trên ta có điều phải chứng minh.

Tiếp theo ta xét tổng $$S = \sum_{i=L}^{L+n-1}(a_i + a_{i+1} + a_{i+2})$$. Áp dụng $$(1)$$ ta được

$$S = \sum_{i=L}^{L+n-1}(a_i + a_{i+1} + a_{i+2}) \leqslant 2c \sum_{i=L}^{L+n-1}(i + 2) = \frac{2cn(n + 2L + 3)}{2}, \quad n \in \mathbb{Z}^+.$$

Mặt khác

$$S = 3(a_{L+2} + \cdots + a_{L+n-1}) + a_L + a_{L+n+1} + 2(a_{L+1} + a_{L+n}) \geqslant 3(1 + 2 + \cdots + n - 2) + 2(n - 1 + n) + (n + 1 + n + 2) = \frac{3n^2 + 3n + 8}{2}.$$

Từ đó $$c \geqslant \frac{3n^2 + 3n + 8}{2n(n + 2L + 3)}$$. Cho $$n \to +\infty$$ ta được $$c \geqslant \frac{3}{2}$$, mâu thuẫn giả thiết. Vậy tồn tại vô hạn số nguyên dương $$k$$ sao cho $$[a_k, a_{k+1}] > ck$$.

**Bài toán 31.** *(Bulgaria 2012)* Cho dãy số nguyên dương $$(a_n)$$ xác định bởi $$a_1 = 2,\; a_{n+1} = a_n + 2t(n)$$, trong đó $$t(n)$$ là số ước dương của $$n$$. Hỏi trong dãy $$(a_n)$$ có thể chứa hai số hạng liên tiếp đều là số chính phương được không?

**Lời giải.** Ta có $$a_1 = 2,\; a_2 = 4,\; a_3 = 8, \ldots$$ từ đó có thể dự đoán câu trả lời là không. Dễ thấy $$t(n) \geqslant 2$$ với mọi $$n \geqslant 2$$ nên dễ quy nạp được $$a_n \geqslant 2n$$. Bây giờ phản chứng rằng tồn tại hai số hạng liên tiếp là số chính phương và gọi đó là $$a_n$$ và $$a_{n+1}$$. Dễ thấy $$a_n, a_{n+1}$$ cùng tính chẵn lẻ nên ta có

$$2t(n) = a_{n+1} - a_n \geqslant (\sqrt{a_n} + 2)^2 - a_n > 4\sqrt{a_n}.$$

Do đó $$t^2(n) > 4a_n \geqslant 8n$$.

Để dẫn đến điều mâu thuẫn ta sẽ chứng minh $$t(n) \leqslant 2\sqrt{n}$$. Thật vậy, $$n$$ có tối đa $$\lfloor \sqrt{n} \rfloor$$ ước số nguyên dương mà không vượt quá $$\sqrt{n}$$. Với mỗi ước $$d > \sqrt{n}$$ của $$n$$ thì ta có tương ứng một ước nhỏ hơn $$\sqrt{n}$$ là $$\frac{n}{d}$$. Do đó tổng số ước của $$n$$ không vượt quá $$2\sqrt{n}$$.

Do đó điều giả sử là sai, từ đó suy ra trong dãy không thể có hai số hạng liên tiếp nào đều là số chính phương.

*Nhận xét.* Rõ ràng phương pháp phản chứng tỏ ra rất hiệu quả với các bài toán cùng dạng này. Tuy nhiên kịch bản không phải lúc nào cũng vậy, nhiều khi ta cần chỉ ra (xây dựng) một tập hợp các số thỏa mãn yêu cầu nào đó và điều này giải quyết cho các bài toán về chứng minh sự tồn tại trực tiếp. Ta có thể đưa ra một bài toán sau.

**Bài toán 32.** *(Serbia TST 2014)* Ta nói một số tự nhiên $$n$$ là số kì dị nếu tồn tại hai số nguyên dương $$a, b > 1$$ sao cho $$n = a^b + b$$. Có tồn tại hay không 2014 số tự nhiên liên tiếp mà trong đó có đúng 2012 số là số kì dị?

**Lời giải.** Trước hết, ta có thể chỉ ra được 2012 số kì dị liên tiếp. Thật vậy, xét 2012 số liên tiếp sau: $$N + 2, N + 3, \ldots, N + 2013$$, trong đó $$N = 2^{2013!}$$ thì $$N$$ luôn viết được dưới dạng $$a_i^i$$, với $$i \in \{2, 3, \ldots, 2013\}$$. Do đó 2012 số này là số kì dị.

Tuy nhiên bằng cách này ta chưa thể trực tiếp chỉ ra 2014 số thỏa mãn yêu cầu bài toán, nhưng ta có thể chứng minh sự tồn tại của nó. Đặt $$f(n)$$ là số các số kì dị trong 2014 số liên tiếp $$n, n + 1, \ldots, n + 2013$$. Ta có ngay $$\lvert f(n + 1) - f(n) \rvert \leqslant 1$$, và $$f(N) \geqslant 2012$$, $$f(1) \leqslant 2012$$ (do $$n = 1, 2$$ đều không là số kì dị).

Do đó, từ các giá trị của $$f(1), f(N)$$ suy ra tồn tại số $$m,\; 1 \leqslant m \leqslant N$$ để $$f(m) = 2012$$. Khi đó 2014 số liên tiếp $$m, m + 1, \ldots, m + 2013$$ sẽ thỏa mãn yêu cầu bài toán.

**Bài toán 33.** Cho số $$n$$ nguyên dương. Tồn tại hay không $$6n$$ số nguyên dương đôi một phân biệt thỏa mãn

a) Bội chung nhỏ nhất của hai số bất kì trong $$6n$$ số đó đều không vượt quá $$32n^2$$?

b) Bội chung nhỏ nhất của hai số bất kì trong $$6n$$ số đó đều không vượt quá $$9n^2$$?

**Lời giải.** Câu trả lời cho phần (a) là có và phần (b) là không.

a) Xét $$6n$$ số sau: $$1, 2, 3, \ldots, 4n, 4n + 2, 4n + 4, \ldots, 8n$$, gồm $$4n$$ số liên tiếp từ $$1$$ đến $$4n$$ và $$2n$$ số chẵn liên tiếp từ $$4n + 2$$ đến $$8n$$. Xét hai số bất kì $$a, b$$ trong $$6n$$ số trên.

- Nếu tồn tại một trong hai số $$a, b \in \{1, 2, 3, \ldots, 4n\}$$ thì

  $$\operatorname{lcm}[a, b] \leqslant ab \leqslant 4n \cdot 8n = 32n^2.$$

- Nếu cả hai số $$a, b > 4n$$ thì theo cách chọn các số ta thấy $$a, b$$ cùng chẵn, suy ra

  $$\operatorname{lcm}[a, b] \leqslant \frac{ab}{2} \leqslant \frac{8n \cdot 8n}{2} = 32n^2.$$

Vậy $$6n$$ số này thỏa mãn yêu cầu bài toán.

b) Ta sẽ chứng minh không tồn tại $$6n$$ số thỏa mãn bằng phản chứng. Thật vậy, giả sử tồn tại các số $$a_1 < a_2 < \cdots < a_{6n}$$ thỏa mãn $$\operatorname{lcm}[a_i, a_j] \leqslant 9n^2$$. Ta có

$$\frac{1}{a_i} - \frac{1}{a_{i+1}} = \frac{a_{i+1} - a_i}{a_i a_{i+1}} = \frac{a_{i+1} - a_i}{(a_i, a_{i+1})\operatorname{lcm}[a_i, a_{i+1}]} \geqslant \frac{1}{\operatorname{lcm}[a_i, a_{i+1}]} \geqslant \frac{1}{9n^2}.$$

Do đó

$$\frac{1}{a_{3n}} - \frac{1}{a_{6n}} \geqslant (6n - 3n) \cdot \frac{1}{9n^2} = \frac{1}{3n}.$$

Mặt khác $$a_{3n} \geqslant 3n$$ nên $$\frac{1}{a_{3n}} \leqslant \frac{1}{3n}$$ dẫn đến điều mâu thuẫn. Vậy không tồn tại $$6n$$ số thỏa mãn đề bài.

*Nhận xét.* Trong cả hai bài trên đều đưa về việc đánh giá bất đẳng thức để dẫn đến một điều vô lí, từ đó cho ta lời giải bài toán. Ta tiếp tục xét một bài toán có sử dụng việc đánh giá bất đẳng thức thông qua dãy số nhưng ở mức độ khó hơn.

**Một số bài toán tương tự.**

**Bài toán 34.** *(IMO Shortlist 2013)* Tồn tại hay không một dãy vô hạn các chữ số $$a_1, a_2, a_3, \ldots$$ khác $$0$$ và một số $$N$$ nguyên dương thỏa mãn điều kiện với mọi $$k > N$$ thì số $$\overline{a_k a_{k-1} \cdots a_2 a_1}$$ luôn là số chính phương.

**Bài toán 35.** Cho $$k$$ nguyên dương lớn hơn 1. Tồn tại hay không các số nguyên dương $$a_1, a_2, \ldots, a_n$$ sao cho $$a_1 + a_2 + \cdots + a_n$$ và $$\varphi(a_1) + \varphi(a_2) + \cdots + \varphi(a_n)$$ đều là lũy thừa bậc $$k$$ của các số nguyên dương.

## 5. Một số phương pháp tiếp cận khác

**Bài toán 36.** *(Turkey JBMO TST 2016)* Cho $$n$$ là số nguyên dương và $$p, q$$ là hai số nguyên tố thỏa mãn $$pq \mid n^p + 2$$ và $$n + 2 \mid n^p + q^p$$. Chứng minh rằng tồn tại một số nguyên dương $$m$$ sao cho $$q \mid 4^m \cdot n + 2$$.

**Lời giải.** Rõ ràng bài toán là hiển nhiên khi $$q = 2$$. Xét $$q > 2$$. Ta có

$$q \mid 4^m \cdot n + 2 \iff q \mid (4^m \cdot n + 2)\cdot 2^{q-1-2m} \iff q \mid 2^{q-1} \cdot n + 2^{q-2m} \iff q \mid n + 2^k,$$

trong đó $$k$$ là một số lẻ nào đó.

Ta có $$p \mid n^p + 2 \implies p \mid n + 2$$, suy ra $$p \mid n^p + q^p \implies p \mid n + q$$. Từ đó $$p \mid q - 2$$. Vậy $$\gcd(q - 1, p) = 1$$. Gọi $$x$$ là phần tử nghịch đảo của $$p \pmod{q-1}$$, tức $$px \equiv 1 \pmod{q-1}$$, dễ thấy $$x$$ lẻ.

Do đó $$q \mid n^p - (-2) \implies q \mid n^{px} - (-2)^x$$. Suy ra $$q \mid n + 2^x$$, như vậy $$k = x$$ thỏa mãn.

**Bài toán 37.** Cho trước số nguyên tố $$p$$. Chứng minh rằng với mọi số nguyên dương $$m$$ luôn tồn tại số $$n$$ nguyên dương sao cho khi viết ở dạng thập phân thì số $$p^n$$ có chứa ít nhất $$m$$ chữ số $$0$$ liên tiếp.

**Lời giải.** Ta xét các trường hợp sau:

- *Trường hợp 1.* Với $$p = 5$$, ta thấy rằng với $$a > b$$ bất kì, ta luôn có

  $$5^{b+2^a} - 5^b = 5^b \left(5^{2^a} - 1\right).$$

  Mặt khác $$v_2\left(5^{2^a} - 1\right) \geqslant v_2(2^a) = a$$, suy ra

  $$5^{b+2^a} \equiv 5^b \pmod{10^b}, \quad (a > b). \qquad (1)$$

  Khi đó nếu ta chọn $$b$$ đủ lớn thỏa mãn $$a > b$$ và $$b - b\log 5 > m$$ thì từ $$(1)$$ ta suy ra $$5^{b+2^a}$$ có ít nhất $$m$$ chữ số $$0$$ liên tiếp.

- *Trường hợp 2.* Với $$p = 2$$, tương tự như trên thì

  $$16^{b+5^a} \equiv 16^b \pmod{10^{4b}}, \quad \forall a > 4b. \qquad (2)$$

  Khi đó nếu ta chọn $$b$$ đủ lớn thỏa mãn $$a > 4b$$ và $$4b - b\log 16 > m$$ thì từ $$(2)$$ ta suy ra $$16^{b+5^a}$$ có ít nhất $$m$$ chữ số $$0$$ liên tiếp.

- *Trường hợp 3.* Với $$p \neq 2, 5$$ thì $$\gcd(p, 10) = 1$$. Do $$\varphi(10) = 4$$, nên theo định lý Euler ta được $$p^4 \equiv 1 \pmod{10}$$. Từ đó bằng quy nạp ta được

  $$p^{4\cdot 10^k} \equiv 1 \pmod{10^{k+1}}.$$

  Khi đó nếu chọn $$k > m$$ thì ta sẽ được $$p^{4\cdot 10^k}$$ có ít nhất $$m$$ chữ số $$0$$ liên tiếp.

*Nhận xét.* Với cách chứng minh bài toán trong trường hợp $$\gcd(p, 10) = 1$$ ta thấy không cần $$p$$ nguyên tố mà chỉ cần với $$q$$ nguyên dương thỏa mãn $$\gcd(q, 10) = 1$$ thì luôn tồn tại $$n$$ để $$q^n$$ có ít nhất $$m$$ chữ số $$0$$ liên tiếp. Cũng dễ thấy rằng nếu $$q$$ chia hết cho $$10$$ thì $$q^m$$ có đúng $$m$$ chữ số $$0$$ tận cùng.

Trong bài toán trên ta đã sử dụng thêm định lý Euler để tạo ra các quan hệ đồng dư, giúp sớm tạo ra các đối tượng cần xây dựng. Ta xét tiếp một số bài toán tương tự có sử dụng các định lý cơ bản của số học như định lý Fermat, Euler,...

**Bài toán 38.** *(IMO 2003)* Cho $$p$$ là số nguyên tố. Chứng minh rằng tồn tại số nguyên tố $$q$$ sao cho $$n^p - p$$ không chia hết cho $$q$$ với mọi số nguyên dương $$n$$.

**Lời giải.** Ta có

$$\frac{p^p - 1}{p - 1} = 1 + p + \cdots + p^{p-1} \equiv p + 1 \pmod{p^2}.$$

Suy ra tồn tại một ước nguyên tố $$b$$ của $$\frac{p^p - 1}{p - 1}$$ thỏa mãn

$$b \not\equiv 1 \pmod{p^2}. \qquad (1)$$

Đặt $$q = b$$, ta sẽ chứng minh $$q$$ thỏa mãn yêu cầu bài toán. Thật vậy, giả sử tồn tại $$n$$ sao cho $$n^p - p \vdots q$$, suy ra $$n^p \equiv p \pmod q$$. Do đó

$$n^{p^2} \equiv p^p \equiv 1 \pmod q.$$

Theo định lý Fermat $$n^{q-1} \equiv 1 \pmod q$$. Theo $$(1)$$ thì $$p^2 \nmid q - 1$$, suy ra $$(p^2, q - 1) \mid p$$, suy ra

$$n^p \equiv 1 \pmod q \implies p \equiv 1 \pmod q.$$

Khi đó

$$1 + p + \cdots + p^{p-1} \equiv p \pmod q \implies p \equiv 0 \pmod q \implies p \vdots q,$$

mâu thuẫn. Bài toán được chứng minh hoàn toàn.

**Bài toán 39.** *(Trường hè Bắc trung bộ 2015)* Giả sử $$N > 1$$ là số nguyên dương, $$d < N$$ là ước dương tùy ý của $$N$$. Chứng minh rằng với mọi $$k > 0$$, tồn tại $$x$$ nguyên dương sao cho $$N^x - d$$ có ước nguyên tố $$p > k$$.

**Lời giải.** Ta cần chứng minh tập hợp các ước nguyên tố của $$N^x - d,\; x = 1, 2, \ldots$$ là tập hợp vô hạn.

Giả sử ngược lại, tất cả các ước nguyên tố của $$N^x - d,\; x = 1, 2, \ldots$$ đều thuộc tập hữu hạn số nguyên tố $$\{p_1, p_2, \ldots, p_r\}$$. Do $$N > 1$$ nên rõ ràng tập đó khác rỗng. Lấy $$x = 2$$ ta có

$$N^2 - d = p_1^{a_1} p_2^{a_2} \cdots p_r^{a_r},\quad a_i \geqslant 0.$$

Đặt $$X = \varphi\left(p_1^{a_1+1} p_2^{a_2+1} \cdots p_r^{a_r+1}\right) + 2$$, trong đó $$\varphi$$ là hàm Euler. Khi đó ta có

$$N^X - d = p_1^{b_1} p_2^{b_2} \cdots p_r^{b_r},\quad b_i \geqslant 0.$$

Viết $$N^X - d = d\left(\frac{N^X}{d} - 1\right)$$. Do $$X > 2$$ nên $$\frac{N^X}{d} - 1$$ không chia hết cho $$p_i$$ nếu $$p_i \mid d$$? (Chính xác hơn: nếu $$p_i$$ là ước của $$d$$ thì $$\gcd(p_i, \frac{N^X}{d} - 1) = 1$$ vì $$d \mid N \implies p_i \mid \frac{N^X}{d}$$).

- Nếu $$p_i$$ là một ước của $$d$$ thì do cách viết trên đây, dễ thấy $$p_i^{b_i} \mid d$$. Suy ra $$p_i^{b_i}$$ là ước của $$N^2 - d$$, tức là $$b_i \leqslant a_i$$.
- Nếu $$p_i$$ không là ước của $$d$$ thì $$p_i$$ không là ước của $$N$$, tức là $$\left(p_i^{a_i+1}, N\right) = 1$$. Từ Định lý Euler suy ra rằng

  $$N^X - d \equiv N^2 - d \pmod{p_i^{a_i+1}}.$$

  Do $$p_i^{a_i+1} \nmid N^2 - d$$ nên đồng dư kéo theo $$p_i^{a_i+1} \nmid N^X - d$$, tức là $$b_i \leqslant a_i$$.

Như vậy trong mọi trường hợp ta đều có $$b_i \leqslant a_i$$, vô lý vì $$X > 2$$.

**Bài toán 40.** *(IMO Shortlist 2007)* Cho hai số nguyên dương $$b$$ và $$n > 1$$. Biết rằng với mỗi số nguyên $$k > 1$$, tồn tại số nguyên $$a_k$$ sao cho $$b - a_k^n \vdots k$$. Chứng minh rằng $$b$$ là lũy thừa bậc $$n$$ của một số nguyên.

**Lời giải.** Giả sử phân tích tiêu chuẩn của $$b$$ có dạng $$b = p_1^{\alpha_1} p_2^{\alpha_2} \cdots p_s^{\alpha_s}$$, trong đó $$p_i$$ nguyên tố phân biệt. Ta cần chứng minh $$\alpha_i \vdots n$$, với mọi $$i = \overline{1, s}$$.

Xét số $$k = b^2$$, theo giả thiết tồn tại $$a_k$$ sao cho $$b - a_k^n \vdots b^2$$. Suy ra $$b - a_k^n \vdots p_i^{2\alpha_i}$$, với mọi $$i = \overline{1, s}$$. Do đó

$$a_k^n - b \equiv 0 \pmod{p_i^{2\alpha_i}} \quad \text{và} \quad a_k^n - b \not\equiv 0 \pmod{p_i^{\alpha_i+1}}$$

(vì $$v_{p_i}(b) = \alpha_i < 2\alpha_i$$). Tức là $$v_{p_i}(a_k^n) = \alpha_i$$. Bản thân $$a_k^n$$ cũng là một lũy thừa đúng bậc $$n$$. Suy ra $$\alpha_i \vdots n,\; \forall i = \overline{1, s}$$. Bài toán được chứng minh hoàn toàn.

**Bài toán 41.** *(IMO 2008)* Chứng minh rằng tồn tại vô hạn các số nguyên dương $$n$$ sao cho $$n^2 + 1$$ có một ước nguyên tố $$p > 2n + \sqrt{2n}$$.

**Lời giải.** Xét số nguyên $$N \geqslant 2$$, $$p$$ là một ước nguyên tố của $$(N!)^2 + 1$$, rõ ràng $$p > N$$. Gọi $$x$$ là số tự nhiên sao cho $$0 < x < \frac{p}{2}$$ sao cho $$x \equiv \pm N! \pmod p$$.

Khi đó $$0 < x < \frac{p}{2}$$ và $$x^2 \equiv -1 \pmod p$$, suy ra

$$(p - 2x)^2 \equiv -4 \pmod p \implies (p - 2x)^2 \geqslant p - 4 \implies p \geqslant 2x + \sqrt{p - 4}.$$

Ta nhận thấy nếu $$p \geqslant 20$$ thì $$p - 4 > 2x \implies p > 2x + \sqrt{2x}$$.

Chọn $$p > N$$, $$N$$ lớn tùy ý, ta được vô hạn số nguyên $$x$$ mà $$x^2 + 1 \vdots p$$ thỏa mãn $$p > 2x + \sqrt{2x}$$. Bài toán được chứng minh.

*Nhận xét.* Lời giải của bài toán là việc xây dựng lại một tính chất cơ bản và kinh điển trong số học, đó là tính chất sau:

- Chứng minh rằng nếu $$p$$ là số nguyên tố dạng $$4k + 1$$ thì tồn tại số nguyên dương $$N$$ sao cho $$N^2 + 1$$ chia hết cho $$p$$.
- Chứng minh rằng số $$N^2 + 1$$ không có ước nguyên tố dạng $$4k + 3$$.

**Một số bài toán tương tự.**

**Bài toán 42.** *(India TST 2009)* Chứng minh rằng tồn tại vô số số nguyên dương $$n$$ sao cho $$n^2 + 1$$ không là ước của $$n!$$.

**Bài toán 43.** Chứng minh rằng tồn tại vô số số nguyên dương $$n$$ sao cho ước nguyên tố lớn nhất của $$n^2 + 1$$ lớn hơn $$2n$$.

*Kết quả mạnh hơn:* Chứng minh rằng tồn tại vô hạn các số nguyên dương $$n$$ sao cho $$n^2 + 1$$ có một ước nguyên tố $$p > 2n + \sqrt{10n}$$.

**Bài toán 44.** *(China TST 2012)* Cho $$n$$ là số phi chính phương chẵn (square-free chẵn) và số nguyên tố $$p$$ thỏa mãn các điều kiện sau

i) $$(n, p) = 1$$.

ii) $$p \leqslant 2\sqrt{n}$$.

iii) Tồn tại $$k$$ nguyên sao cho $$n + k^2 \vdots p$$.

Chứng minh rằng tồn tại $$a, b, c$$ nguyên dương phân biệt sao cho $$n = ab + bc + ca$$.

**Lời giải.** Đây là một bài toán khó và không hề đơn giản để chỉ ra sự tồn tại của các số $$a, b, c$$. Trước tình huống này ta sẽ cố gắng đưa về các dạng cơ bản hơn, cụ thể ở đây nếu để ý đẳng thức $$(a + b)(a + c) = a^2 + (ab + bc + ca)$$ ta có thể biến đổi như sau:

$$n + a^2 = (a + b)(a + c) = xy. \qquad (1)$$

Như vậy cần $$x, y > a$$. Rõ ràng $$(1)$$ đã cho ta một hướng đi rõ ràng và đơn giản hơn rất nhiều. Ta chuyển về bài toán tương đương sau: Chứng minh tồn tại $$a, x, y$$ nguyên dương thỏa mãn $$(1)$$, trong đó $$x, y > a$$.

Từ giả thiết tồn tại $$k$$ sao cho $$n + k^2 \vdots p$$, ta nghĩ đến việc chọn hai trong ba số $$a, b, c$$ có tổng bằng $$p$$, điều này cũng đảm bảo hai số đó phân biệt vì $$p$$ lẻ. Ta lần lượt thực hiện các bước sau:

- *Bước 1.* Chọn $$a$$ tự nhiên nhỏ nhất sao cho $$n + a^2 \vdots p$$ và $$a$$ lẻ. Thật vậy, với $$k$$ thỏa mãn (iii), giả sử $$k \equiv m \pmod p,\; 0 \leqslant m \leqslant p - 1$$. Từ $$(n, p) = 1$$ và $$n + k^2 \vdots p$$ suy ra $$(n, k) = 1 \implies m > 0$$. Cũng từ $$(n, p) = 1$$ suy ra $$p$$ lẻ, do đó $$p - m \neq m$$. Nếu $$m$$ lẻ thì chọn ngay $$a = m$$, nếu $$m$$ chẵn thì chọn $$a = p - m$$.
- *Bước 2.* Đặt $$n + a^2 = p \cdot x$$. Vì $$n$$ là square-free chẵn nên $$n \equiv 2 \pmod 4$$, suy ra $$px$$ không chính phương, tức là $$x \neq p$$. Ta có

  $$x = \frac{n + a^2}{p} \geqslant \frac{2a\sqrt{n}}{p} \geqslant \frac{2a\sqrt{n}}{2\sqrt{n}} = a.$$

  Dấu đẳng thức không thể xảy ra nên $$x > a$$. Đặt $$b = x - a,\; c = p - a$$ thì ta được $$n + a^2 = (a + b)(a + c)$$. Như vậy ta đã chỉ ra sự tồn tại của các số $$a, b, c$$. Ta cần chỉ ra $$a, b, c$$ đôi một phân biệt. Ta có ngay $$a \neq c$$ do $$p$$ lẻ, cũng do $$x \neq p$$ nên $$b \neq c$$. Mặt khác do $$x$$ lẻ nên $$a \neq b$$. Bài toán được chứng minh hoàn toàn.

*Nhận xét.* Việc mô hình hóa lại các yêu cầu để chuyển bài toán phức tạp về bài toán đơn giản hơn là một tư duy quan trọng khi giải toán. Bằng cách chuyển về sự tồn tại của $$x, y$$ thỏa mãn $$n + a^2 = xy$$, mọi việc đã đơn giản hơn rất nhiều.

**Bài toán 45.** *(IMO Shortlist 2011)* Cho đa thức $$P(x) = (x + a_1)(x + a_2)\cdots(x + a_9)$$, với $$a_i$$ là các số nguyên phân biệt. Chứng minh rằng tồn tại số nguyên $$N$$ sao cho với mọi $$x \geqslant N$$ thì $$P(x)$$ chia hết cho một số nguyên tố lớn hơn 20.

**Lời giải.** Ta có thể giả sử các số $$a_i$$ đều dương. Ta có nhận xét rằng có 8 số nguyên tố nhỏ hơn 20 là các số của tập $$S = \{2, 3, 5, 7, 11, 13, 17, 19\}$$, trong khi $$P(x)$$ có 9 nhân tử bậc nhất, và đây chính là chìa khóa để giải quyết bài toán này. Đặt $$a = \max\{a_1, a_2, \ldots, a_9\}$$ và $$N = a^8$$. Ta sẽ chứng minh $$N$$ thỏa mãn yêu cầu bài toán. Thật vậy, giả sử tồn tại $$x \geqslant N$$ mà $$P(x)$$ chỉ có các ước nguyên tố thuộc $$S$$. Với mỗi $$i \in \{1, 2, \ldots, 9\}$$ các số $$x + a_i$$ chỉ có biểu diễn dạng

$$x + a_i = 2^{\alpha_1} \cdot 3^{\alpha_2} \cdots 19^{\alpha_8}, \quad \alpha_j \geqslant 0.$$

Do $$x + a_i > x \geqslant a^8 \geqslant a_i^8$$ suy ra trong $$x + a_i$$ có một nhân tử lũy thừa nguyên tố $$f_i$$ lớn hơn $$a$$. Theo nguyên lý Dirichlet thì tồn tại hai số $$i \neq j$$ sao cho $$f_i$$ và $$f_j$$ tương ứng là lũy thừa của cùng một số nguyên tố, có thể giả sử $$f_i \leqslant f_j$$. Xét hai số $$x + a_i$$ và $$x + a_j$$ đều chia hết cho $$f_i$$, suy ra $$a_i - a_j \vdots f_i$$. Tuy nhiên $$0 < \lvert a_i - a_j \rvert \leqslant \max(a_i, a_j) \leqslant a < f_i$$. Từ điều mâu thuẫn này dẫn tới điều phải chứng minh.

*Nhận xét.*

1) Bài toán có thể được tổng quát như sau: Cho đa thức $$P(x) = (x + a_1)(x + a_2)\cdots(x + a_k)$$, trong đó $$a_1, a_2, \ldots, a_k$$ là các số nguyên phân biệt. Khi đó tồn tại số nguyên dương $$N$$ sao cho với mọi số nguyên $$x \geqslant N$$ thì $$P(x)$$ chia hết cho một số nguyên tố lớn hơn $$p_k$$ (số nguyên tố thứ $$k$$).

2) Sử dụng bài toán trên ta có thể giải quyết được bài toán sau: Cho $$A$$ là tập con vô hạn của tập các số nguyên dương. Chứng minh rằng luôn tồn tại hai số $$a, b \in A$$ mà $$a + b$$ có ước nguyên tố lớn hơn $$2016^{2017}$$.

## Một số bài tập tổng hợp

**Bài tập 1.** *(IMO Shortlist 2009)* Tìm tất cả các số nguyên dương $$n$$ sao cho tồn tại một dãy các số nguyên dương $$a_1, a_2, \ldots, a_n$$ thỏa mãn: $$a_{k+1} = \frac{a_k^2 + 1}{a_{k-1} + 1} - 1$$ với mọi $$2 \leqslant k \leqslant n - 1$$.

**Bài tập 2.** *(IMO Shortlist 2012)* Chứng minh rằng với mỗi số nguyên tố $$p > 100$$ và với mỗi số nguyên $$r$$ luôn tồn tại hai số nguyên $$a, b$$ sao cho $$a^2 + b^5 - r$$ chia hết cho $$p$$.

**Bài tập 3.** Tìm số nguyên dương $$n$$ lớn nhất sao cho với $$n$$ số nguyên $$a_1, a_2, \ldots, a_n$$ phân biệt bất kì, ta luôn chọn được $$m$$ nguyên dương sao cho các số $$m - a_1, m - a_2, \ldots, m - a_n$$ là các số nguyên dương đôi một nguyên tố cùng nhau.

**Bài tập 4.** Chứng minh rằng tồn tại vô hạn số nguyên dương $$a$$ sao cho dãy $$(x_n)$$ với $$x_n = n^4 + a,\; n \geqslant 1$$ không chứa một số nguyên tố nào.

**Bài tập 5.** Xét dãy các số nguyên dương $$(x_n)$$ thỏa mãn $$x_{n+1} = \gcd(x_n, x_{n-1}) + 2016$$. Chứng minh rằng tồn tại dãy $$(x_n)$$ như vậy mà có ít nhất $$2016^{2017}$$ số hạng đôi một phân biệt.

**Bài tập 6.** Chứng minh rằng tồn tại vô số số nguyên dương $$n$$ sao cho $$n \nmid 2^n + 1$$ và $$n \mid 2^{2^n + 1} + 1$$.

**Bài tập 7.** *(USA TST 2008)* Chứng minh rằng với mỗi số nguyên dương $$n$$, tồn tại các số nguyên tố cùng nhau đôi một $$k_0, k_1, \ldots, k_n\; (k_i > 1)$$ sao cho $$k_0 \cdot k_1 \cdots k_n - 1$$ là tích của hai số nguyên liên tiếp.

**Bài tập 8.** *(IMO Shortlist 2002)* Tìm cặp số nguyên dương $$(m, n),\; m, n \geqslant 3$$ sao cho tồn tại vô hạn số nguyên dương $$a$$ mà $$\frac{a^m + a - 1}{a^n + a^2 - 1}$$ là số nguyên.

**Bài tập 9.** *(IMO Shortlist 2005)* Cho đa thức $$P(x) = a_n x^n + \cdots + a_1 x + a_0$$ hệ số nguyên, $$a_n > 0,\; n \geqslant 2$$. Chứng minh rằng tồn tại số nguyên dương $$m$$ để $$P(m!)$$ là hợp số.

**Bài tập 10.** *(IMO Shortlist 2008)* Cho các số nguyên dương phân biệt $$a_1, a_2, \ldots, a_n\; (n \geqslant 3)$$. Chứng minh rằng tồn tại $$i \neq j$$ sao cho $$a_i + a_j$$ không là ước của số nào trong các số $$3a_1, 3a_2, \ldots, 3a_n$$.

**Bài tập 11.** *(China TST 2012)* Cho trước số nguyên $$n \geqslant 2$$. Chứng minh rằng tồn tại hữu hạn các bộ $$n$$ số nguyên dương $$(a_1, a_2, \ldots, a_n)$$ thỏa mãn đồng thời ba điều kiện sau:

i) $$a_1 > a_2 > \cdots > a_n$$;

ii) $$\gcd(a_1, a_2, \ldots, a_n) = 1$$;

iii) $$a_1 = \sum_{i=1}^{n}(a_i, a_{i+1})$$, coi $$a_{n+1} = a_1$$.

**Bài tập 12.** Tìm tất cả các số nguyên dương $$n$$ sao cho tồn tại số nguyên $$m$$ thỏa mãn $$2^n - 1 \mid m^2 + 9$$.

**Bài tập 13.** Chứng minh rằng tồn tại dãy số nguyên dương $$(a_n)_{n \geqslant 0}$$ thỏa mãn điều kiện: Với mọi số nguyên dương $$k$$, dãy $$(k + a_n)_{n \geqslant 0}$$ chỉ chứa hữu hạn các số nguyên tố.

**Bài tập 14.**

a) Chứng minh rằng tồn tại một cấp số cộng có độ dài hữu hạn tùy ý sao cho mọi số hạng của cấp số cộng này đều là lũy thừa của một số nguyên tố nào đó.

b) Chứng minh rằng không tồn tại một cấp số cộng vô hạn thỏa mãn điều kiện trên.

**Bài tập 15.** Cho đa thức $$f(x) = 64x^2 + 21x + 27$$. Chứng minh rằng với mỗi số nguyên dương $$n$$ luôn tồn tại số tự nhiên $$x$$ sao cho $$f(x)$$ chia hết cho $$2^n$$.

## Tài liệu

1. Hà Huy Khoái. *Những chứng minh khác nhau của định lý Euclid về sự tồn tại vô hạn của tập hợp số nguyên tố.*
2. Một số đề thi học sinh giỏi và đề chọn đội tuyển của các tỉnh năm 2015–2016.
3. Titu Andreescu, Dorin Andrica, Zuming Feng. *104 Number Theory Problems.*
4. Titu Andreescu, Dorin Andrica, Ion Cucurezeanu. *An Introduction to Diophantine Equations.*
5. Titu Andreescu, Dorin Andrica. *Number Theory: Structures, Examples, and Problems.*
6. Tạp chí *Crux Mathematicorum* năm 2015, 2016.
7. Tài liệu từ Internet: `www.matlinks.ro`, `diendantoanhoc.net`, `matscope.org`, `imo.org.yu`.
