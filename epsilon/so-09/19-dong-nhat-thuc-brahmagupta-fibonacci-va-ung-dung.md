---
layout: epsilon_article
issue_slug: "so-09"
slug: "19-dong-nhat-thuc-brahmagupta-fibonacci-va-ung-dung"
section: "Số học"
title: "Đồng nhất thức Brahmagupta - Fibonacci và ứng dụng"
author: "Trần Nam Dũng"
pages: "167–173"
year: 2016
lang: vi
permalink: /epsilon/so-09/dong-nhat-thuc-brahmagupta-fibonacci-va-ung-dung/
---

*Trần Nam Dũng — Đại học Khoa học Tự nhiên - ĐHQG TP.HCM*

Một học sinh chuyển từ lớp 7 lên lớp 8 ắt là sẽ được yêu cầu chứng minh hằng đẳng thức:

$$(a^2 + b^2)(c^2 + d^2) = (ac + bd)^2 + (ad - bc)^2,$$

và sẽ chẳng gặp mấy khó khăn. Bạn ấy sẽ không ngờ rằng ngày xưa, để chứng minh nó, nhà toán học nổi tiếng Fibonacci đã phải mất đến 5 trang giấy. Và cũng không ngờ rằng, hằng đẳng thức này, mà ở dạng tổng quát hơn sẽ có tên gọi là đồng nhất thức Brahmagupta - Fibonacci, sẽ có nhiều ứng dụng đẹp đẽ, hiệu quả và bất ngờ. Chúng ta cùng đi vào một chuyến tham quan đến với lịch sử của đồng nhất thức đẹp đẽ này, những ứng dụng kinh điển và những bài toán mới nhất còn nóng hổi. Điều đặc biệt là các bạn học sinh THCS có thể hiểu được đa số các bài toán và ví dụ trong bài viết này.

## 1. Đôi dòng lịch sử

Phần dẫn dắt lịch sử này chủ yếu được lấy từ [4].

Đồng nhất thức mà ngày nay thường được gọi là đồng nhất thức Brahmagupta - Fibonacci rất đơn giản nhưng có một lịch sử thú vị và có những ứng dụng bất ngờ

$$(a^2 + b^2)(c^2 + d^2) = (ac + bd)^2 + (ad - bc)^2 = (ac - bd)^2 + (ad + bc)^2.$$

Người ta tin rằng người đầu tiên đã nhắc đến đồng nhất thức này là Diophantus (thế kỷ thứ III trước công nguyên) người đã viết trong cuốn *Số học* của mình (Quyển III, Bài toán 19) [Stillwell, trang 174]: “65 một cách tự nhiên được chia thành hai bình phương bằng hai cách ... vì 65 là tích của 13 và 5, mỗi một số này đều là tổng của hai bình phương”.

John Stillwell đề cập rằng năm 950 sau công nguyên, nhà toán học vùng Ba Tư al-Khazin ($$900 - 971$$ SCN) đã giải thích khẳng định của Diophantus trong dạng tổng quát hơn gần như giống với công thức nêu trên. Một giải thích tương tự cũng xuất hiện trong cuốn sách của Fibonacci *Liber Quadratorum* vào năm 1225. Lúc đó ngôn ngữ toán học còn ở vào thời thơ ấu nên Fibonacci đã phải mất 5 trang giấy để chứng minh công thức này.

Ý tưởng của Diophantus đã được tổng quát hóa trước đó bởi nhà toán học Ấn Độ Brahmagupta ($$597 - 668$$ SCN), người đã chứng minh

$$(a^2 + Nb^2)(c^2 + Nd^2) = (ac + Nbd)^2 + N(ad - bc)^2 = (ac - Nbd)^2 + N(ad + bc)^2,$$

và sử dụng nó để giải phương trình Pell $$x^2 - Ny^2 = 1$$.

Công thức, trong dạng cơ bản của nó là trường hợp riêng (khi $$n = 2$$) của đồng nhất thức Lagrange

$$\left(\sum_{i=1}^n a_i^2\right)\left(\sum_{i=1}^n b_i^2\right) = \left(\sum_{i=1}^n a_i b_i\right)^2 + \sum_{1 \leqslant i < j \leqslant n} (a_i b_j - a_j b_i)^2.$$

Đúng với mọi $$n \geqslant 2$$, ví dụ, với $$n = 3$$ có dạng sau

$$(a^2 + b^2 + c^2)(x^2 + y^2 + z^2) = (ax + by + cz)^2 + (ay - bx)^2 + (az - cx)^2 + (bz - cy)^2,$$

và được sử dụng để chứng minh các tính chất của điểm đối trung.

Tuy nhiên, đồng nhất thức Brahmagupta - Fibonacci ($$n = 2$$) sở hữu những tính chất đặc biệt không còn đúng với đồng nhất thức Lagrange, cũng như trường hợp $$n = 3$$ của nó. Đó là cách mà Diophantus đã có thể phát biểu tổng quát hóa của bài toán 19 của ông:

*Tích của hai số nguyên, mỗi số là tổng hai bình phương, cũng là tổng của hai bình phương.*

Ta không thể nói điều này cho tổng của ba bình phương. Nhưng vào năm 1748, Euler thông báo về đồng nhất thức bốn bình phương:

$$\begin{aligned}
(a_1^2 + a_2^2 + a_3^2 + a_4^2)(b_1^2 + b_2^2 + b_3^2 + b_4^2) &= (a_1 b_1 - a_2 b_2 - a_3 b_3 - a_4 b_4)^2 \\
&\quad + (a_1 b_2 + a_2 b_1 + a_3 b_4 - a_4 b_3)^2 \\
&\quad + (a_1 b_3 - a_2 b_4 + a_3 b_1 + a_4 b_2)^2 \\
&\quad + (a_1 b_4 + a_2 b_3 - a_3 b_2 + a_4 b_1)^2.
\end{aligned}$$

Trường hợp $$n = 2$$ liên quan đến lý thuyết số phức mà ở đó có thể diễn đạt như là “chuẩn (mô-đun, giá trị tuyệt đối) của tích hai số phức bằng tích các chuẩn của chúng.” Vai trò tương tự cũng được dành cho đồng nhất thức bốn bình phương trong lý thuyết quaternion và đồng nhất thức tám bình phương Degen trong lý thuyết octonion [Conway and Smith].

**Bài tập 1.** Hãy chứng minh đồng nhất thức Brahmagupta - Fibonacci

$$(a^2 + Nb^2)(c^2 + Nd^2) = (ac + Nbd)^2 + N(ad - bc)^2 = (ac - Nbd)^2 + N(ad + bc)^2.$$

## 2. Ứng dụng trong bài toán biểu diễn số nguyên

Bài toán biểu diễn số nguyên là bài toán tìm điều kiện để một số nguyên có thể biểu diễn được dưới một dạng cho trước, ví dụ dưới dạng tổng của hai bình phương (số $$0, 1, 2, 4, 5$$ biểu diễn được nhưng $$3$$ thì không), tổng của ba bình phương (số $$0, 1, 2, 3, 4, 5, 6$$ biểu diễn được, nhưng $$7$$ thì không). Định lý Lagrange lại nói rằng một số tự nhiên bất kỳ có thể biểu diễn được dưới dạng tổng của bốn bình phương.

Tuy nhiên, chúng ta sẽ tạm thời không đi xa như vậy, vì các kết quả nêu trên tuy là những kết quả kinh điển nhưng cũng là hơi quá sức đối với học sinh THCS, đối tượng chính của bài viết này. Ta sẽ đi vào một số vấn đề cụ thể và có giới hạn hơn.

**Bài toán 1.** Ta nói số nguyên dương $$n$$ là biểu diễn được nếu tồn tại các số nguyên $$a, b$$ sao cho $$n = a^2 + b^2$$.

a) Chứng minh rằng nếu $$m, n$$ là biểu diễn được thì $$mn$$ cũng biểu diễn được.

b) Chứng minh rằng nếu $$2m$$ biểu diễn được thì $$m$$ cũng biểu diễn được.

c) Xét xem trong các số $$2013, 2014, 2015, 2016, 2017$$ số nào biểu diễn được.

**Chứng minh.** a) Kết luận này chính là kết quả mà Diophantus đã phát biểu và được chứng minh trực tiếp nhờ đồng nhất thức Brahmagupta - Fibonacci.

b) Giả sử $$2m = a^2 + b^2$$ thì $$a, b$$ cùng tính chẵn lẻ, suy ra $$a + b$$ và $$a - b$$ là số chẵn và ta có

$$m = \left(\frac{a + b}{2}\right)^2 + \left(\frac{a - b}{2}\right)^2,$$

từ đó suy ra điều phải chứng minh.

Đẳng thức trên chính là đồng nhất thức Brahmagupta - Fibonacci áp dụng cho $$\frac{1}{2} = \left(\frac{1}{2}\right)^2 + \left(\frac{1}{2}\right)^2$$ và $$2m = a^2 + b^2$$. Ta lưu ý thủ thuật nhỏ có thể hữu ích cho các tình huống ở sau.

c) Ta có một số chính phương chia $$3$$ dư $$0$$ hoặc $$1$$ và chia $$4$$ dư $$0$$ hoặc $$1$$. Do đó nếu $$a^2 + b^2$$ chia hết cho $$3$$ thì $$a$$ và $$b$$ đều phải chia hết cho $$3$$, do đó $$a^2 + b^2$$ chia hết cho $$9$$. Cũng từ đó số có dạng $$4k + 3$$ không thể biểu diễn dưới dạng tổng của hai bình phương. Áp dụng tính chất này ta suy ra các số sau đây không biểu diễn được:

Số $$2013$$ (chia hết cho $$3$$ mà không chia hết cho $$9$$), $$2015$$ (có dạng $$4k + 3$$).

Số $$2014 = 2 \cdot 1007$$ không biểu diễn được do $$1007$$ có dạng $$4k + 3$$ không biểu diễn được (áp dụng tính chất b)). Số $$2016 = 2^5 \cdot 63$$ không biểu diễn được do $$63$$ có dạng $$4k + 3$$ không biểu diễn được (áp dụng nhiều lần tính chất b)).

Số $$2017$$ biểu diễn được (ta dùng thuật toán ăn tham để thử từ trên xuống dưới và tìm được $$2017 = 44^2 + 9^2$$).

**Bài toán 2.** Cho $$m$$ và $$n$$ là các số nguyên dương phân biệt. Hãy biểu diễn $$m^6 + n^6$$ dưới dạng tổng của hai bình phương khác với $$m^6$$ và $$n^6$$.

**Chứng minh.** Ta có

$$\begin{aligned}
m^6 + n^6 &= (m^2)^3 + (n^2)^3 = (m^2 + n^2)(m^4 - m^2 n^2 + n^4) \\
&= (m^2 + n^2)\left[(m^2 - n^2)^2 + (mn)^2\right].
\end{aligned}$$

Bây giờ áp dụng đồng nhất thức Brahmagupta - Fibonacci cho $$a = m$$, $$b = n$$, $$c = m^2 - n^2$$ và $$d = mn$$ ta thu được

$$m^6 + n^6 = (m^3 - mn^2 + mn^2)^2 + (m^2 n - m^2 n + n^3)^2.$$

Đây không phải là điều mà ta mong muốn vì biểu diễn này trùng với biểu diễn ban đầu. Nhưng không có gì mất mát ở đây nếu ta để ý rằng hằng đẳng thức Brahmagupta - Fibonacci sẽ có dạng khác đi một chút nếu ta thay $$d$$ bằng $$-d$$

$$(a^2 + b^2)(c^2 + d^2) = (ac - bd)^2 + (ad + bc)^2.$$

Lúc này ta có thể viết

$$\begin{aligned}
m^6 + n^6 &= (m^3 - mn^2 - mn^2)^2 + (-m^2 n - m^2 n + n^3)^2 \\
&= (m^3 - 2mn^2)^2 + (n^3 - 2m^2 n)^2.
\end{aligned}$$

Đây chính là kết quả cần tìm.

Ta có thể thấy rằng yêu cầu $$m$$ và $$n$$ nguyên dương có thể bỏ qua: Đồng nhất thức mà ta thu được là đồng nhất thức đại số và đúng với mọi biến số (hay ẩn số) $$m$$ và $$n$$.

Bài toán trong đề thi vô địch toán Moscow sẽ đặt ra một vấn đề khó khăn hơn một chút:

**Bài toán 3.** *(Moscow MO)* Chứng minh rằng với mọi $$n \geqslant 3$$, tồn tại các số lẻ $$x, y$$ sao cho

$$7x^2 + y^2 = 2^n.$$

**Chứng minh.** Nếu không có điều kiện $$x, y$$ lẻ thì bài này có thể giải đơn giản nhờ vào quy nạp. Chú ý với $$n = 3$$ ta có biểu diễn $$7 \cdot 1^2 + 1^2 = 2^3$$ và với $$n = 4$$ thì $$7 \cdot 1^2 + 3^2 = 2^4$$ và nếu $$7x^2 + y^2 = 2^n$$ thì $$7(2x)^2 + (2y)^2 = 2^{n+2}$$. Tuy nhiên, với điều kiện $$x, y$$ lẻ thì bước chuyển từ $$n$$ lên $$n + 2$$ không dùng được. Ta dùng đến giải pháp gần giống với giải pháp ở bài 1, với chú ý là

$$7 \cdot \left(\frac{1}{2}\right)^2 + \left(\frac{1}{2}\right)^2 = 2.$$

Từ đó, nếu giả sử $$2^n = 7x^2 + y^2$$ với $$x, y$$ lẻ, thì áp dụng đồng nhất thức Brahmagupta - Fibonacci ta có

$$\begin{aligned}
2^{n+1} = 2 \cdot 2^n &= \left[7 \cdot \left(\frac{1}{2}\right)^2 + \left(\frac{1}{2}\right)^2\right](7x^2 + y^2) \\
&= \left(\frac{7x + y}{2}\right)^2 + 7\left(\frac{x - y}{2}\right)^2 \\
&= \left(\frac{7x - y}{2}\right)^2 + 7\left(\frac{x + y}{2}\right)^2.
\end{aligned}$$

Do $$x, y$$ đều lẻ nên các số ở trong ngoặc đều nguyên. Tuy nhiên, theo yêu cầu đề bài, ta cần chúng lẻ. Đến đây ta chỉ cần xét 2 trường hợp

- Nếu $$x, y$$ cùng số dư mod $$4$$ thì ta chọn biểu diễn thứ 2.
- Nếu $$x, y$$ khác số dư mod $$4$$ thì ta chọn biểu diễn thứ 1.

Trong mọi trường hợp phương trình $$2^{n+1} = 7x^2 + y^2$$ có nghiệm $$x, y$$ lẻ. Theo nguyên lý quy nạp toán học ta có điều phải chứng minh.

**Bài tập 2.** *(Saudi Arabia TST 2016, Juniors)* Cho $$k$$ là số nguyên dương. Chứng minh rằng tồn tại các số nguyên $$x, y$$ không số nào chia hết cho $$3$$ sao cho $$x^2 + 2y^2 = 3^k$$.

**Bài tập 3.** *(VMO 2010)* Chứng minh rằng với mọi số nguyên dương $$n$$, phương trình

$$x^2 + 15y^2 = 4^n,$$

có ít nhất $$n$$ nghiệm nguyên không âm.

**Bài tập 4.** *(Saudi Arabia Training Camp 2016)* Cho $$S$$ là tập hợp tất cả các số tự nhiên biểu diễn được dưới dạng $$x^2 + 3y^2$$ với $$x, y$$ là các số nguyên. Chứng minh các tính chất sau đây của $$S$$

i) Nếu $$m \in S, n \in S$$ thì $$mn \in S$$.

ii) Nếu $$N \in S$$ và $$2 \mid N$$ thì $$\frac{N}{4} \in S$$.

iii) Nếu $$N \in S$$, số nguyên tố $$p \in S$$ và $$p \mid N$$ thì $$\frac{N}{p} \in S$$.

## 3. Ứng dụng trong phương trình Pell

Theo một số nhà nghiên cứu lịch sử toán học thì phương trình Pell, tức là phương trình nghiệm nguyên dạng

$$x^2 - Ny^2 = 1, \tag{3.1}$$

với $$N$$ là số nguyên dương không chính phương đáng ra phải được gọi là phương trình Brahmagupta - Bhaskara. Tuy nhiên chúng ta sẽ không đi sâu về khía cạnh lịch sử để phân tích xem hai ông đã tiến xa như thế nào trong việc giải phương trình (3.1) mà chỉ nêu ra ứng dụng cơ bản của đồng nhất thức Brahmagupta - Fibonacci trong việc giải phương trình Pell và phương trình dạng Pell.

**Bài toán 4.** Chứng minh rằng phương trình

$$x^2 - 2y^2 = 1, \tag{3.2}$$

có vô số nghiệm nguyên không âm.

**Chứng minh.** Ta thấy rằng nếu $$a^2 - 2b^2 = 1$$ và $$x^2 - 2y^2 = 1$$ thì áp dụng đồng nhất thức Brahmagupta - Fibonacci ta có

$$1 = (a^2 - 2b^2)(x^2 - 2y^2) = (ax + 2by)^2 - 2(ay + bx)^2. \tag{3.3}$$

Từ đây dễ dàng suy ra nếu (3.2) có nghiệm thì (3.2) sẽ có vô số nghiệm. Dễ thấy $$x = 3, y = 2$$ là nghiệm của (3.2) do đó (3.2) có vô số nghiệm. Hơn nữa, nếu áp dụng (3.3) cho $$a = 3, b = 2$$ và $$x, y$$ là một nghiệm nguyên không âm của (3.2) thì ta thấy: Nếu $$(x, y)$$ là nghiệm của (3.2) thì $$(3x + 4y, 2x + 3y)$$ cũng là nghiệm của (3.2).

Ví dụ từ cặp $$(3, 2)$$ theo cách này ta lần lượt có các nghiệm $$(17, 12), (99, 70), (577, 408), \ldots$$

Điều thú vị là cách xây dựng này sẽ vét hết tất cả các nghiệm nguyên không âm của phương trình (3.2) (tất nhiên phải bổ sung nghiệm hiển nhiên $$x = 1, y = 0$$). Tuy nhiên chúng ta sẽ không chứng minh sự kiện này.

Cũng từ cách chứng minh trên, ta thấy rằng phương trình (3.1) nếu có nghiệm nguyên dương sẽ có vô số nghiệm nguyên dương. Hơn nữa, nếu (3.1) có nghiệm nguyên dương và phương trình

$$x^2 - Ny^2 = a, \tag{3.4}$$

có nghiệm nguyên dương thì (3.4) sẽ có vô số nghiệm nguyên dương.

Người ta đã chứng minh được rằng nếu $$N$$ là số nguyên dương không chính phương thì phương trình (3.1) luôn có nghiệm nguyên dương, và theo như lập luận ở trên, có vô số nghiệm nguyên dương. Hơn thế nữa, ta có thể tìm được tất cả những nghiệm đó. Kết quả trọn vẹn này thuộc về Lagrange ($$1767 - 1838$$) dựa vào lý thuyết liên phân số. Tuy nhiên, ta cũng sẽ không đi sâu như vậy mà xem xét một ví dụ áp dụng sự tồn tại vô số nghiệm của phương trình dạng Pell.

**Bài toán 5.** *(EGMO 2016)* Gọi $$S$$ là tập hợp các số nguyên dương $$n$$ sao cho $$n^4$$ có ước số nằm trong đoạn $$[n^2 + 1, n^2 + 2n]$$. Chứng minh rằng có vô số các phần tử của $$S$$ có dạng $$7m, 7m + 1, 7m + 2, 7m + 5, 7m + 6$$ nhưng không có phần tử nào của $$S$$ có dạng $$7m + 3, 7m + 4$$.

**Chứng minh.** Mấu chốt của lời giải này là nhận xét

$$n^2 + k \mid n^4 \iff n^2 + k \mid n^4 - k^2 + k^2 \iff n^2 + k \mid k^2.$$

Tiếp theo, sử dụng điều kiện $$k$$ thuộc $$[1, 2n]$$ (ứng với ước số $$n^2 + k \in [n^2 + 1, n^2 + 2n]$$) dễ dàng suy ra $$\frac{k^2}{n^2 + k} \in \{2, 3\}$$.

Cuối cùng ta chứng minh các phương trình $$k^2 = 2(n^2 + k)$$, $$k^2 = 3(n^2 + k)$$ không có nghiệm $$n$$ có dạng $$7m + 3, 7m + 4$$ (dùng mô-đun) và có vô số nghiệm dạng $$7k, 7k + 1, 7k + 2, 7k + 5$$ (phương trình thứ nhất) và dạng $$7k, 7k + 6$$ (phương trình thứ hai) bằng cách sử dụng công thức Brahmagupta - Fibonacci.

**Bài tập 5.** *(VMO 1999)* Cho hai dãy số $$(x_n), (y_n)$$ xác định như sau

$$x_1 = 1, \quad x_2 = 4, \quad x_{n+2} = 3x_{n+1} - x_n, \quad \text{với mọi } n \geqslant 1,$$

$$y_1 = 1, \quad y_2 = 2, \quad y_{n+2} = 3y_{n+1} - y_n, \quad \text{với mọi } n \geqslant 1.$$

Chứng minh rằng các số nguyên dương $$a, b$$ thỏa mãn phương trình $$a^2 - 5b^2 = -4$$ khi và chỉ khi tồn tại số nguyên dương $$k$$ sao cho $$a = x_k, b = y_k$$.

## 4. Một số ứng dụng khác

Đồng nhất thức Lagrange, trường hợp tổng quát của đồng nhất thức Brahmagupta - Fibonacci cho ta hệ quả là bất đẳng thức Cauchy - Schwarz, một bất đẳng thức cổ điển có nhiều ứng dụng quan trọng.

Bất đẳng thức Cauchy-Schwarz trường hợp $$n = 2$$: Nếu $$a, b, c, d$$ là các số thực bất kỳ thì ta có bất đẳng thức

$$(a^2 + b^2)(c^2 + d^2) \geqslant (ac + bd)^2.$$

Dấu bằng xảy ra khi và chỉ khi $$a : b = c : d$$.

Cũng đi theo hướng bất đẳng thức, nhưng thiên về biểu diễn, định lý sau đây là một kết quả tương tự với kết quả trong lý thuyết số (về điều kiện cần và đủ để một số nguyên dương có thể biểu diễn dưới dạng tổng bình phương của hai số nguyên) dành cho đa thức. Hóa ra điều kiện cần và đủ để một đa thức với hệ số thực có thể biểu diễn được dưới dạng tổng bình phương của hai đa thức với hệ số thực là $$P(x) \geqslant 0$$ với mọi $$x$$. Tuy nhiên, kết quả này chứng minh đơn giản hơn kết quả trong lý thuyết số rất nhiều. Chứng minh thực tế chỉ dùng đến đồng nhất thức Brahmagupta - Fibonacci.

**Bài toán 6.** Cho $$P(x)$$ là đa thức với hệ số thực sao cho $$P(x) \geqslant 0$$ với mọi $$x$$ thuộc $$\mathbb{R}$$. Chứng minh rằng tồn tại các đa thức $$Q_1(x)$$ và $$Q_2(x)$$ với hệ số thực sao cho

$$P(x) = Q_1^2(x) + Q_2^2(x).$$

**Chứng minh.** Vì $$P(x)$$ không âm nên hoặc $$P(x)$$ không có nghiệm thực, hoặc mỗi nghiệm thực của nó có bội chẵn. Từ đây suy ra

$$P(x) = c \prod_{k=1}^n (x^2 + p_k x + q_k),$$

trong đó $$c$$ và $$p_k, q_k$$, $$k = 1, 2, \ldots, n$$ là các số thực, với $$c \geqslant 0$$ và $$p_k^2 - 4q_k \leqslant 0$$, $$k = 1, 2, \ldots, n$$.

Nhưng với mỗi $$k$$, phương pháp gom bình phương đúng chứng tỏ rằng

$$x^2 + p_k x + q_k = \left(x + \frac{p_k}{2}\right)^2 + \left(\frac{\sqrt{4q_k - p_k^2}}{2}\right)^2,$$

do đó

$$P(x) = c \prod_{k=1}^n (U_k^2(x) + V_k^2(x)).$$

Bây giờ, áp dụng đồng nhất thức Brahmagupta - Fibonacci nhiều lần, ta có thể biến số các thừa số từ $$n$$ trở về $$1$$.

Cuối cùng, ta sẽ nêu ra một ứng dụng thú vị của đồng nhất thức bốn bình phương của Euler.

**Bài toán 7.** Chứng minh rằng:

a) Phương trình $$x^2 + y^2 + z^2 = 7$$ không có nghiệm hữu tỷ.

b) Phương trình sau không có nghiệm hữu tỷ

$$x^2 + y^2 + z^2 + t^2 = 7, \quad a^2 + b^2 + c^2 + d^2 = 1, \quad ax + by + cz + dt = 0.$$

**Chứng minh.** a) Điều cần chứng minh tương đương với “chứng minh không tồn tại nghiệm $$(x, y, z, t)$$ khác $$(0, 0, 0, 0)$$ của phương trình

$$x^2 + y^2 + z^2 = 7t^2. \tag{4.1}$$

Giả sử tồn tại nghiệm nguyên không âm không đồng thời bằng $$0$$. Chọn $$x, y, z, t$$ là nghiệm của (4.1) có $$x + y + z + t$$ nhỏ nhất.

Nếu $$t$$ lẻ thì vế trái $$\equiv 7 \pmod 8$$ trong khi $$x^2 + y^2 + z^2$$ chỉ có thể có số dư là $$0, 1, 2, 3, 4, 5, 6 \pmod 8$$, mâu thuẫn. Vậy $$t$$ chẵn, suy ra vế phải đồng dư $$0$$ hoặc $$4 \pmod 8$$. Suy ra $$x, y, z$$ phải cùng chẵn. Nhưng lúc đó thì $$\frac{x}{2}, \frac{y}{2}, \frac{z}{2}, \frac{t}{2}$$ cũng là nghiệm của (4.1), mâu thuẫn với cách chọn $$x, y, z, t$$. Vậy điều giả sử là sai, suy ra điều phải chứng minh.

b) Giả sử hệ có nghiệm hữu tỷ thì từ đồng nhất thức Euler ta sẽ suy ra

$$\begin{aligned}
7 &= (a^2 + b^2 + c^2 + d^2)(x^2 + y^2 + z^2 + t^2) \\
&= (ax + by + cz + dt)^2 + (ay - bx + ct - dz)^2 + (az - bt - cx + dy)^2 + (at + bz - cy - dx)^2 \\
&= (ay - bx + ct - dz)^2 + (az - bt - cx + dy)^2 + (at + bz - cy - dx)^2.
\end{aligned}$$

Suy ra phương trình $$X^2 + Y^2 + Z^2 = 7$$ có nghiệm hữu tỷ, mâu thuẫn với a).

## Tài liệu tham khảo

1. A. Shenitzer, J. Stillwell, *Mathematical Evolutions*, MAA, 2002.
2. J. H. Conway, D. A. Smith, *On Quaternions and Octonions*, A K Peters, 2003.
3. S. Savchev, T. Andreescu, *Mathematical Miniatures*, MAA, 2003, p. 6–7.
4. Alexander Bogomolny: [http://www.cut-the-knot.org/m/Algebra/BrahmaguptaFibonacci.shtml](http://www.cut-the-knot.org/m/Algebra/BrahmaguptaFibonacci.shtml)
