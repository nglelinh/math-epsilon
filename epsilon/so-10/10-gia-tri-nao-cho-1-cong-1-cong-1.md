---
layout: epsilon_article
issue_slug: "so-10"
slug: "10-gia-tri-nao-cho-1-cong-1-cong-1"
section: "Toán học hiện đại"
title: "Giá trị nào cho 1 + 1 + 1 + ... ? +∞ hay -1/2?"
author: "Lý Ngọc Tuệ"
pages: "68–75"
year: 2016
lang: vi
permalink: /epsilon/so-10/gia-tri-nao-cho-1-cong-1-cong-1/
---

*Lý Ngọc Tuệ (MathWorks, Inc.)*

> **Lời giới thiệu của Ban Biên tập:** Tổng của dãy vô hạn $$1 + 1 + 1 + \cdots = \infty$$ hay $$-1/2$$? Hẳn phần lớn bạn đọc sẽ nhanh chóng trả lời là $$\infty$$, nhưng liệu $$-1/2$$ cũng là một câu trả lời đúng? Xa hơn nữa, tổng vô hạn $$1 - 1 + 1 - 1 + \cdots$$ là $$\infty$$, là $$0$$ hay $$-1/12$$? Hẳn nhiều bạn đọc sẽ còn ngạc nhiên hơn nữa khi chúng tôi nói rằng con số $$-1/12$$ không chỉ không vô lý mà kết quả này lại liên quan đến lý thuyết dây trong Vật lý!
>
> Để làm rõ vấn đề thú vị này, chuyên mục Toán học Giải trí trân trọng giới thiệu đến bạn đọc loạt bài viết về các chuỗi vô hạn từ tác giả Lý Ngọc Tuệ.

## 1. Giới thiệu

Sau khi biết được các tính chất của các phép tính cơ bản như: cộng, trừ, nhân, chia với 2 số thực và thứ tự thực hiện, chúng ta có thể mở rộng ra để tính được giá trị của một biểu thức bao gồm hữu hạn các phép toán trên. Bước phát triển tự nhiên tiếp theo sẽ là tìm cách gán giá trị cho một biểu thức với vô số (đếm được) các phép tính cơ bản, mà trong đấy, dạng biểu thức đơn giản nhất chỉ bao gồm phép cộng hoặc trừ, được gọi là *chuỗi*[^1]:

$$a_0 + a_1 + a_2 + \cdots = \sum_{n=0}^\infty a_n \qquad (1.1)$$

với $$a_0, a_1, a_2, \dots \in \mathbb{R}$$ là các số thực.

Việc gán giá trị cho những chuỗi số đã được thực hiện bởi các nhà khoa học từ cách đây hơn 2000 năm. Cách tính giá trị của những chuỗi cấp số nhân chẳng hạn như:

$$\sum_{n=0}^\infty \left(\frac{1}{2}\right)^n = 1 + \frac{1}{2} + \frac{1}{4} + \frac{1}{8} + \cdots = 2$$

đã được biết đến trong các ghi chép từ thời Hy Lạp cổ đại. Tuy nhiên, mãi đến tận thế kỷ 17 và 18 với sự ra đời của giải tích, đạo hàm và tích phân, việc tính toán với các chuỗi vô hạn mới trở nên phổ biến. Nhiều phương pháp biến đổi và gán giá trị cho chuỗi được đưa ra, tuy nhiên các kết quả đạt được lại thường không nhất quán. Mặc dù các nhà toán học lớn thời đấy như Newton, Leibniz, hay Euler dường như biết được những chuỗi nào là an toàn trong tính toán, họ (đặc biệt là Euler) vẫn sử dụng các chuỗi ‘không an toàn’ để thu được nhiều kết quả quan trọng. Những kết quả này sau đấy đã được xác nhận lại bằng các phương pháp khác một cách độc lập.

Mãi đến tận thế kỷ 19, định nghĩa chính xác và tổng quát về chuỗi hội tụ mới được đưa ra bởi Cauchy [1]. Định nghĩa của Cauchy, cùng với *mở rộng giải tích*[^2] cho đến hiện nay có thể nói là phương pháp chính thống được sử dụng rộng rãi nhất trong tính toán chuỗi và hàm số. Tuy nhiên không phải các chuỗi không hội tụ theo Cauchy (gọi là *chuỗi phân kỳ*) đều vô dụng. Có nhiều phương pháp tính toán có thể được áp dụng cho các chuỗi phân kỳ, gọi chung là các *phương pháp tính tổng*[^3]. Lý thuyết tổng quát về các phương pháp tính tổng được xây dựng và hoàn thiện vào cuối thế kỷ 19, đầu thế kỷ 20, và hiện nay những phương pháp này được ứng dụng phổ biến trong lý thuyết số và vật lý.

Trong phần đầu của loạt bài về chuỗi vô hạn này, chúng ta sẽ giới thiệu về 2 phương pháp lấy tổng của Cauchy và Abel, và một số tính chất mong muốn cho phương pháp lấy tổng.

## 2. Chuỗi hình thức và Chuỗi lũy thừa hình thức

Với mỗi dãy số vô hạn $$(a_0, a_1, a_2, \dots)$$, ngoài chuỗi (1.1), chúng ta còn quan tâm đến dạng chuỗi lũy thừa với hệ số $$(a_0, a_1, a_2, \dots)$$ với tâm ở $$c$$ như sau:

$$\sum_{n=0}^\infty a_n (x - c)^n = a_0 + a_1(x - c) + a_2(x - c)^2 + \cdots \qquad (2.1)$$

Khi chưa được gán giá trị, các chuỗi $$\sum_{n=0}^\infty a_n$$ và $$\sum_{n=0}^\infty a_n(x - c)^n$$ được tạo bởi dãy $$(a_0, a_1, \dots)$$ còn được gọi là các *chuỗi hình thức*[^4] và *chuỗi lũy thừa hình thức*[^5]. Thông qua phép gán các chuỗi / chuỗi lũy thừa với dãy các hệ số:

$$\sum_{n=0}^\infty a_n \longleftrightarrow (a_0, a_1, \dots), \qquad \sum_{n=0}^\infty a_n (x - c)^n \longleftrightarrow (a_0, a_1, \dots),$$

chúng ta có được mối tương quan 1-1 giữa không gian các chuỗi hình thức và không gian các dãy vô hạn đếm được[^6]. Thông qua mối tương quan này, không gian các chuỗi hình thức / chuỗi lũy thừa hình thức có thể được thừa hưởng cấu trúc của một không gian véc tơ với số chiều là vô hạn đếm được, mà trong đấy, các phép cộng và nhân với một số thực được thực hiện theo từng thành phần:

$$\sum_{n=0}^\infty a_n + \sum_{n=0}^\infty b_n = \sum_{n=0}^\infty (a_n + b_n), \qquad c \sum_{n=0}^\infty a_n = \sum_{n=0}^\infty c a_n.$$

Ngoài cấu trúc không gian véc tơ ra, không gian các dãy còn có phép nhân từng phần tử:

$$(a_0, a_1, a_2, \dots) \cdot (b_0, b_1, b_2, \dots) = (a_0 b_0, a_1 b_1, a_2 b_2, \dots),$$

tuy nhiên nếu chúng ta đưa phép nhân này sang không gian các chuỗi, kết quả thu được sẽ không giống như mở rộng của tích của 2 tổng hữu hạn.

Cách mở rộng tự nhiên của phép nhân với 2 tổng hữu hạn ra chuỗi vô hạn được định nghĩa như sau:

$$\left(\sum_{n=0}^\infty a_n\right) \cdot \left(\sum_{n=0}^\infty b_n\right) := \sum_{n=0}^\infty \left(\sum_{i=0}^n a_i b_{n-i}\right).$$

Tương tự như vậy, các chuỗi lũy thừa hình thức có một phép nhân tự nhiên được thừa hưởng / mở rộng từ phép nhân đa thức:

$$\left(\sum_{n=0}^\infty a_n (x - c)^n\right) \cdot \left(\sum_{n=0}^\infty b_n (x - c)^n\right) = \sum_{n=0}^\infty \left(\sum_{i=0}^n a_i b_{n-i}\right) (x - c)^n.$$

Với phép nhân này, tập các chuỗi lũy thừa hình thức trở thành một vành giao hoán, thường được ký hiệu bởi $$\mathbb{R}[[x - c]]$$. Vành các chuỗi hình thức có thể được ký hiệu bởi $$\mathbb{R}[[1]]$$.

**Bài tập 1.** Tìm phần tử đơn vị $$1_{\mathbb{R}[[x]]}$$ sao cho với mọi $$\sum_{n=0}^\infty a_n x^n$$,

$$1_{\mathbb{R}[[x]]} \cdot \left(\sum_{n=0}^\infty a_n x^n\right) = \sum_{n=0}^\infty a_n x^n.$$

Nhắc lại phần tử $$a$$ của một vành giao hoán $$R$$ được gọi là *khả nghịch*[^7] nếu như tồn tại $$b \in R$$ sao cho $$a \cdot b = 1_R$$.

**Bài tập 2.** Chứng minh rằng một chuỗi hình thức $$\sum_{n=0}^\infty a_n$$ là một phần tử khả nghịch khi và chỉ khi $$a_0 \neq 0$$.

**Bài tập 3.** Chứng minh rằng một chuỗi lũy thừa hình thức $$\sum_{n=0}^\infty a_n (x - c)^n$$ là một phần tử đơn vị (khả nghịch) khi và chỉ khi $$a_0 \neq 0$$.

**Bài tập 4.** Tìm dãy $$(a_n)$$ sao cho:

$$\left(\sum_{n=0}^\infty x^n\right) \cdot \left(\sum_{n=0}^\infty a_n x^n\right) = 1_{\mathbb{R}[[x]]}.$$

## 3. Chuỗi hội tụ theo Cauchy

Với mỗi chuỗi hình thức $$\sum_{n=0}^\infty a_n$$, chúng ta có thể xây dựng dãy các tổng từng phần $$(s_n)$$ như sau:

$$\begin{aligned}
s_0 &= a_0, \\
s_1 &= a_0 + a_1, \\
s_2 &= a_0 + a_1 + a_2, \\
&\vdots \\
s_n &= a_0 + a_1 + a_2 + \cdots + a_n \\
&\vdots
\end{aligned}$$

**Định nghĩa 5.** Nếu như dãy $$s_n$$ hội tụ về một số thực $$s$$, ký hiệu là $$s_n \to s$$ hoặc $$\lim_{n \to \infty} s_n = \lim_n s_n = s$$, chúng ta sẽ gọi chuỗi $$\sum_{n=0}^\infty a_n$$ là một *chuỗi hội tụ*, và gán giá trị $$s$$ cho chuỗi $$\sum_{n=0}^\infty a_n$$. Chuỗi $$\sum_{n=0}^\infty a_n$$ được gọi là một *chuỗi phân kỳ* nếu như nó không hội tụ.

Đây là cách gán giá trị cho chuỗi phổ biến nhất, thường được ký hiệu bởi $$\sum_{n=0}^\infty a_n = s$$. Tuy nhiên, trong loạt bài này, để tiện cho việc phân biệt giữa chuỗi hình thức và các cách tính tổng khác nhau, chúng ta sẽ ký hiệu cách gán giá trị cho chuỗi hình thức này là:

$$(C) \left(\sum_{n=0}^\infty a_n\right) = \lim_{n \to \infty} s_n = \lim_{n \to \infty} \sum_{i=0}^n a_i = s,$$

theo tên của Cauchy.

**Bài tập 6.** Chứng minh rằng nếu như $$\sum_{n=0}^\infty a_n$$ và $$\sum_{n=0}^\infty b_n$$ là 2 chuỗi hội tụ, $$c, d$$ là 2 số thực bất kỳ, thì:

$$(C)\left(c \sum_{n=0}^\infty a_n + d \sum_{n=0}^\infty b_n\right) = c \cdot (C)\left(\sum_{n=0}^\infty a_n\right) + d \cdot (C)\left(\sum_{n=0}^\infty b_n\right).$$

Bài tập trên cho ta thấy:
1. Tập các chuỗi hội tụ là một không gian véc tơ con.
2. Cách gán giá trị $$(C)$$ là một hàm tuyến tính từ không gian các chuỗi hội tụ vào $$\mathbb{R}$$.

**Bài tập 7.** Tìm 2 chuỗi hội tụ $$\sum_{n=0}^\infty a_n$$ và $$\sum_{n=0}^\infty b_n$$ sao cho chuỗi $$\left(\sum_{n=0}^\infty a_n\right) \cdot \left(\sum_{n=0}^\infty b_n\right)$$ không hội tụ.

Như vậy tập các chuỗi hình thức hội tụ không phải là một tập đóng đối với phép nhân, hay nói một cách khác, cách gán giá trị $$(C)$$ không tương thích với phép nhân các chuỗi hình thức. Tuy vậy, nếu như $$a_n, b_n$$ đều là các số không âm, và các chuỗi $$\sum_{n=0}^\infty a_n$$ và $$\sum_{n=0}^\infty b_n$$ hội tụ thì tích của chúng cũng là một chuỗi hội tụ. Tính chất được chứng minh bởi Cauchy với định nghĩa và kết quả sau:

**Định nghĩa 8.** Chuỗi $$\sum_{n=0}^\infty a_n$$ được gọi là *hội tụ tuyệt đối*[^8] nếu như chuỗi $$\sum_{n=0}^\infty \lvert a_n \rvert$$ hội tụ.

**Định lý 9.**
(1) $$\sum_{n=0}^\infty a_n \text{ hội tụ tuyệt đối} \implies \sum_{n=0}^\infty a_n \text{ hội tụ}$$.
(2) $$\sum_{n=0}^\infty a_n \text{ và } \sum_{n=0}^\infty b_n \text{ hội tụ tuyệt đối} \implies \left(\sum_{n=0}^\infty a_n\right) \cdot \left(\sum_{n=0}^\infty b_n\right) \text{ hội tụ tuyệt đối}$$.

Hay nói một cách khác, tập các chuỗi hội tụ tuyệt đối tạo thành một vành con đồng thời cũng là một không gian tuyến tính con (hay còn gọi là một $$\mathbb{R}$$-đại số con) của tập các chuỗi hình thức.

## 4. Chuỗi lũy thừa hội tụ và phương pháp của Abel

**Định nghĩa 10.** Một chuỗi lũy thừa hình thức $$\sum_{n=0}^\infty a_n (x - c)^n$$ được gọi là *hội tụ tại $$z \in \mathbb{R}$$* nếu như chuỗi $$\sum_{n=0}^\infty a_n (z - c)^n$$ hội tụ.

Có thể dễ dàng thấy được rằng các chuỗi lũy thừa có tâm tại $$c$$ đều hội tụ tại $$c$$. Hơn nữa, định lý sau chỉ ra rằng các chuỗi lũy thừa chỉ hội tụ trong một đoạn thẳng có tâm ở $$c$$ (bán kính có thể là $$+\infty$$):

**Định lý 11.** Với mỗi chuỗi lũy thừa $$\sum_{n=0}^\infty a_n (x - c)^n$$, đặt (cho phép bằng $$+\infty$$):

$$R = \frac{1}{\limsup \lvert a_n \rvert^{1/n}}.$$

(1) Với mọi $$\lvert z - c \rvert < R$$, chuỗi lũy thừa $$\sum_{n=0}^\infty a_n (x - c)^n$$ hội tụ tuyệt đối tại $$z$$.
(2) Với mọi $$\lvert z - c \rvert > R$$, chuỗi lũy thừa $$\sum_{n=0}^\infty a_n (x - c)^n$$ phân kỳ tại $$z$$.

Số $$R$$ được định nghĩa như trên được gọi là *bán kính hội tụ* của chuỗi $$\sum_{n=0}^\infty a_n (x - c)^n$$.

**Bài tập 12.** Chứng minh rằng nếu dãy $$\left(\frac{a_0}{a_1}, \frac{a_1}{a_2}, \frac{a_2}{a_3}, \dots\right)$$ hội tụ, thì

$$R = \lim_{n \to \infty} \left\lvert \frac{a_n}{a_{n+1}} \right\rvert.$$

**Bài tập 13.** Chứng minh rằng nếu như cả 2 chuỗi $$\sum_{n=0}^\infty a_n (x - c)^n$$ và $$\sum_{n=0}^\infty b_n (x - c)^n$$ đều có bán kính hội tụ $$\ge r > 0$$, thì cả 2 chuỗi lũy thừa:

$$\left(\sum_{n=0}^\infty a_n (x - c)^n\right) + \left(\sum_{n=0}^\infty b_n (x - c)^n\right) \quad \text{và} \quad \left(\sum_{n=0}^\infty a_n (x - c)^n\right) \cdot \left(\sum_{n=0}^\infty b_n (x - c)^n\right)$$

đều có bán kính hội tụ $$\ge r$$.

Quan sát kỹ một tí, chúng ta có thể thấy rằng khi $$x - c = 1$$, chuỗi lũy thừa $$\sum_{n=0}^\infty a_n (x - c)^n$$ sẽ trở thành chuỗi $$\sum_{n=0}^\infty a_n$$. Để cho đơn giản, chúng ta xét chuỗi lũy thừa có tâm ở 0: $$\sum_{n=0}^\infty a_n x^n$$. Nếu như chuỗi lũy thừa này có bán kính hội tụ $$R \ge 1$$, và tồn tại giới hạn:

$$\lim_{x \to 1^-} \sum_{n=0}^\infty a_n x^n,$$

thì chúng ta gọi chuỗi $$\sum_{n=0}^\infty a_n$$ là *Abel-khả tổng*[^9] (hoặc $$(A)$$-khả tổng), và gán giá trị của giới hạn này cho chuỗi:

$$(A) \sum_{n=0}^\infty a_n := \lim_{x \to 1^-} \sum_{n=0}^\infty a_n x^n.$$

**Bài tập 14.** Chứng minh rằng nếu như $$\sum_{n=0}^\infty a_n$$ và $$\sum_{n=0}^\infty b_n$$ là 2 chuỗi Abel-khả tổng, $$c, d$$ là 2 số thực bất kỳ, thì:

$$(A)\left(c \sum_{n=0}^\infty a_n + d \sum_{n=0}^\infty b_n\right) = c \cdot (A)\left(\sum_{n=0}^\infty a_n\right) + d \cdot (A)\left(\sum_{n=0}^\infty b_n\right).$$

## 5. Chuỗi phân kỳ - Một số tính chất mong muốn

Trở lại với ví dụ ở đầu bài, xét chuỗi $$\sum_{n=0}^\infty 1 = 1 + 1 + 1 + \cdots$$, dãy các tổng từng phần có thể dễ dàng tính ra được:

$$(s_0, s_1, s_2, \dots, s_n, \dots) = (1, 2, 3, \dots, (n + 1), \dots),$$

và như vậy chuỗi $$1 + 1 + 1 + \cdots$$ là phân kỳ theo cách gán giá trị của Cauchy:

$$\lim_{n \to \infty} s_n = \lim_{n \to \infty} (n + 1) = \infty.$$

**Bài tập 15.** Chứng minh rằng chuỗi $$1 + 1 + 1 + \cdots$$ không phải là một chuỗi Abel khả tổng.

Vậy liệu có tồn tại một cách gán giá trị cho chuỗi $$(T)$$ nào đó sao cho $$(T)(1 + 1 + 1 + \cdots)$$ là hữu hạn? Điều này tùy thuộc vào việc chúng ta muốn $$(T)$$ sở hữu thêm những tính chất nào khác nữa.

Chúng ta tạm thời liệt kê một số tính chất mà $$(T)$$ nên có như sau:
- (1) $$T$$ là hàm tuyến tính.
- (2) Nếu như chuỗi $$\sum_{n=0}^\infty a_n$$ hội tụ thì $$\sum_{n=0}^\infty a_n$$ $$(T)$$-khả tổng.
- (2*) $$(T)$$ đồng ý với $$(C)$$: nếu như chuỗi $$\sum_{n=0}^\infty a_n$$ hội tụ thì

$$(T)\left(\sum_{n=0}^\infty a_n\right) = (C)\left(\sum_{n=0}^\infty a_n\right).$$

- (3) Nếu như chuỗi $$\sum_{n=0}^\infty a_n$$ là $$(T)$$-khả tổng thì:

$$(T)\left(\sum_{n=0}^\infty a_n\right) = (T)(a_0 + a_1 + a_2 + \cdots) = a_0 + (T)(a_1 + a_2 + a_3 + \cdots).$$

Tính chất (3) tương đương với việc phương pháp tính tổng vô hạn $$(T)$$ không phụ thuộc vào một số hữu hạn các số hạng đầu tiên, có thể xem như là một mở rộng của phép cộng hữu hạn số hạng. Tính chất này tuy có vẻ hợp lý, nhưng lại có thể dẫn đến một số kết luận có vẻ vô lý như sau:

Nếu như $$(T)$$ gán một giá trị hữu hạn $$s$$ cho tổng $$1 + 1 + 1 + \cdots$$, đồng thời thỏa mãn các tính chất (3), thì:

$$s = (T)(1 + 1 + 1 + \cdots) = 1 + (T)(1 + 1 + 1 + \cdots) = 1 + s.$$

Từ đó ta suy ra:

$$(T)(1 + 1 + 1 + \cdots) = s = +\infty \quad (!!!).$$

Như vậy để gán được giá trị hữu hạn cho chuỗi $$(1 + 1 + 1 + \cdots)$$, chúng ta sẽ mất đi tính chất (3).

Một trong những phương pháp phổ biến để gán giá trị hữu hạn cho chuỗi $$(1 + 1 + 1 + \cdots)$$ là sử dụng *mở rộng giải tích*[^10] của chuỗi:

$$\sum_{n=1}^\infty n^{-s} = 1^{-s} + 2^{-s} + 3^{-s} + \cdots$$

Về mặt hình thức,

$$\sum_{n=1}^\infty n^{-0} = 1^0 + 2^0 + 3^0 + \cdots = 1 + 1 + 1 + \cdots$$

Tuy nhiên, chuỗi $$\sum_{n=1}^\infty n^{-s}$$ chỉ hội tụ tuyệt đối khi $$s > 1$$ và phân kỳ khi $$s = 1$$. Khó khăn này được giải quyết bằng cách mở rộng ra không gian số phức $$\mathbb{C}$$ thay cho số thực. Khi đấy, chuỗi $$\sum_{n=1}^\infty n^{-s}$$ là đại diện của hàm giải tích $$\zeta(s)$$ trên tập $$\{s \in \mathbb{C} : \operatorname{Re}(s) > 1\}$$. Hàm này có một mở rộng giải tích duy nhất ra $$\mathbb{C} \setminus \{1\}$$, và chúng ta có thể gán giá trị của hàm này tại $$0$$ cho chuỗi $$(1 + 1 + 1 + \cdots)$$. Chúng ta sẽ ký hiệu phương pháp tính tổng này bởi $$(E)$$:

$$(E)(1 + 1 + 1 + \cdots) = \zeta(0) = -\frac{1}{2}.$$

Trong phần sau, chúng ta sẽ đi sâu hơn vào chi tiết của mở rộng giải tích, một trong những khái niệm và phương pháp rất quan trọng của toán học.

## Tài liệu

[1] A. L. Cauchy, *Analyse algébrique*, Paris (1821).

[2] J. B. Conway, *Functions of One Complex Variable*, Graduate Texts of Mathematics 11, Springer-Verlag (1973).

[3] G. H. Hardy, *Divergent series*, Oxford (1949).

[^1]: series.
[^2]: analytic continuation.
[^3]: summation methods.
[^4]: formal series.
[^5]: formal power series.
[^6]: có thể được xem như là không gian các hàm số $$\mathbb{R}^{\mathbb{N}} := \{f : \mathbb{N} \to \mathbb{R}\}$$.
[^7]: invertible.
[^8]: absolutely convergent.
[^9]: Abel summable.
[^10]: analytic continuation.
