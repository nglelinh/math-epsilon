---
layout: epsilon_article
issue_slug: "so-07"
slug: "06-bai-toan-can-tien-phan-2"
section: "Toán học giải trí"
title: "Bài toán cân tiền phần 2: Các bài toán sử dụng cân số"
author: "Đặng Nguyễn Đức Tiến"
pages: "51–60"
year: 2016
lang: vi
permalink: /epsilon/so-07/bai-toan-can-tien-phan-2/
---

*Đặng Nguyễn Đức Tiến (Đại học Trento, Italia)*

## Lời giới thiệu

Tiếp nối chuyên mục Toán học Giải trí kỳ trước, Epsilon số này giới thiệu với độc giả phần hai của bài toán cân tiền (*counterfeit coin problem*) qua 8 bài toán sử dụng cân số.

Trước khi bắt đầu, chúng tôi tạm nhắc lại dạng thức chung của các bài toán cân tiền là có một hoặc một số đồng hoặc túi tiền giả được đặt lẫn lộn với các đồng hoặc túi tiền thật. Các đồng tiền giả có bề ngoài giống hệt tiền thật nhưng khác khối lượng so với tiền thật. Cần sử dụng cân đĩa hoặc cân số với một số lần cân xác định để tìm ra (một hoặc một số) đồng hoặc túi tiền giả này. Ở đây chúng tôi cũng nhắc lại hai khái niệm về hai loại cân được sử dụng. Cân đĩa giúp chúng ta so sánh khối lượng của các vật được đặt ở 2 bên của đĩa cân và kết quả trả về hoặc nặng hơn, hoặc nhẹ hơn, hoặc cân thăng bằng. Cân số cho phép xác định chính xác khối lượng của vật được đặt trên cân. Trong các bài toán được trình bày ở số này, chúng tôi luôn giả sử rằng các cân được sử dụng luôn có độ chính xác tuyệt đối.

Và bây giờ, xin mời bạn đọc hãy bắt đầu với bài toán cân tiền đầu tiên...

## 1. Nhóm bài toán 10 túi tiền xu

Như thường lệ, chúng tôi bắt đầu cho bài viết với bài khá đơn giản như sau:

> **Bài toán 1.** Có 10 túi tiền xu, trong mỗi túi có nhiều đồng xu. Biết rằng trong số các túi tiền này có một túi chứa toàn tiền giả còn 9 túi còn lại đều chứa toàn tiền thật. Các đồng tiền thật nặng 10g và các đồng tiền giả nặng 11g. Với một cân số, bằng ít lần cân nhất, hãy chỉ ra túi chứa các đồng tiền giả.

Bài toán trên, theo chúng tôi là bài toán phổ biến nhất của nhóm bài toán cân tiền sử dụng cân số. Đáp án của bài toán, hẳn độc giả sẽ nhanh chóng tìm ra là chỉ với một lần cân ta sẽ có thể xác định được đâu là túi chứa tiền giả!

Thật vậy, nếu chúng ta lấy 1 đồng từ túi thứ 2, lấy 2 đồng từ túi thứ 3, lấy 3 đồng từ túi thứ 4, ... và lấy 9 đồng từ túi thứ 10 và đặt tất cả các đồng này lên cân, ta sẽ tìm ra được túi chứa tiền giả. Tổng cộng chúng ta lấy $$1 + 2 + \cdots + 9 = 45$$ đồng, nếu cân chỉ ra trọng lượng là 450g, thì tất cả các đồng này đều là thật, nên suy ra túi thứ 1 chứa tiền giả. Nếu cân nặng 451g, thì ta biết được túi thứ 2 chứa tiền giả. Hay nói cách khác, bằng cách xét khác biệt giữa 45 đồng đặt lên cân và trọng lượng chuẩn cần có (450g), ta giải quyết xong bài toán. Độc giả hẳn cũng xác định được với 1 lần cân thì số lượng 45 đồng này cũng là số lượng đồng xu nhỏ nhất cần để tìm ra túi chứa tiền giả!

Liệu rằng thay vì cân số, ta có thể sử dụng cân đĩa để tìm ra túi chứa tiền giả (không giới hạn bởi 1 lần cân)? Câu trả lời, lại một lần nữa là có. Hãy đặt lên đĩa cân bên trái:
- 10 đồng ở túi thứ 1
- 20 đồng ở túi thứ 2
- 30 đồng ở túi thứ 3
- 40 đồng ở túi thứ 4
- 50 đồng ở túi thứ 5

và đặt lên đĩa cân bên phải:
- 10 đồng ở túi thứ 6
- 20 đồng ở túi thứ 7
- 30 đồng ở túi thứ 8
- 40 đồng ở túi thứ 9
- 50 đồng ở túi thứ 10.

Lúc này, đĩa cân nào nhẹ hơn thì tất cả các túi tương ứng sẽ chứa tiền thật. Không mất tính tổng quát, giả sử đĩa bên phải nhẹ hơn, giữ nguyên tình trạng cân, ta thêm vào 1 đồng lấy từ các túi tiền thật (túi 6 – túi 10) ở đĩa cân này. Nếu sau khi thêm 1 đồng mà cân trở nên cân bằng, ta xác định được túi 1 chứa tiền giả. Nếu cân vẫn chưa cân bằng, ta lại thêm 1 đồng thật nữa vào đĩa cân bên phải, nếu cân cân bằng, ta biết túi 2 chứa tiền giả... Và như vậy ta xác định được túi tiền giả với cả việc sử dụng cân đĩa!

Và bây giờ, chúng tôi giới thiệu bài toán cân tiền thứ hai trong nhóm này: Bài toán 10 túi tiền với nhiều túi chứa tiền giả.

> **Bài toán 2.** Có 10 túi tiền xu, trong mỗi túi có rất nhiều đồng tiền. Biết rằng trong số các túi tiền này có thể có một số túi chứa toàn tiền giả. Các đồng tiền thật nặng 10g và các đồng tiền giả nặng 11g. Với một cân số, bằng một lần cân, hãy chỉ ra tất cả các túi chứa các đồng tiền giả, nếu có.

Bài toán này chỉ khác bài toán đầu tiên ở chỗ thay vì có đúng 1 túi chứa tiền giả thì ở đây, có thể có nhiều túi, có thể tất cả mọi túi đều giả và cũng có thể không có túi nào giả. Vậy làm cách nào chỉ với một lần cân ta có thể tìm ra các túi này?

Mấu chốt ở đây là chúng ta phải lấy số lượng tiền sao cho tổ hợp khác nhau của các túi tiền là duy nhất. Một trong những cách đó, ta có thể lấy theo lũy thừa của 2. Cụ thể là ta lấy $$2^0 = 1$$ đồng từ túi 1, lấy $$2^1 = 2$$ đồng từ túi 2, lấy $$2^2 = 4$$ đồng từ túi 3, lấy $$2^3 = 8$$ đồng từ túi 4, ... cho đến $$2^9 = 512$$ đồng từ túi 10. So sánh $$2^0 + 2^1 + \cdots + 2^9 = 2^{10} - 1 = 1023$$ đồng này với 10230g, ta sẽ biết được các túi nào chứa tiền giả. Ví dụ nếu trọng lượng là 10237g, ta biết được nó nặng hơn 7g nếu so với các đồng tiền thật, vậy suy ra các túi 1, 2, và 3 chứa tiền giả.

Tiếp theo, chúng tôi giới thiệu bài toán cuối cùng trong nhóm bài toán 10 túi tiền này. Bài toán như sau:

> **Bài toán 3.** Có 10 túi tiền xu, trong mỗi túi có rất nhiều đồng tiền. Biết rằng trong số các túi tiền này đúng một túi chứa toàn tiền giả. Ta cũng được biết thêm rằng tất cả các đồng tiền thật đều nặng bằng nhau và có khối lượng nguyên dương (tính theo g), tất cả các đồng tiền giả đều nặng bằng nhau và nặng hơn các đồng tiền thật đúng 1g. Với một cân số, bằng ít lần cân nhất, hãy chỉ ra túi chứa các đồng tiền giả.

Bài toán trên khó hơn hai bài trước, vì chúng ta không biết được khối lượng của các đồng tiền, chúng ta chỉ biết hiệu của chúng. Mặc dù vậy, một gợi ý quan trọng là tất cả các đồng tiền đều có khối lượng nguyên dương. Và chính từ yếu tố này, cũng chỉ với một lần cân, ta có thể tìm ra túi chứa tiền giả!

Thật vậy, nếu lấy lần lượt $$(2, 3, 5, 7, 11, 13, 17, 19, 23, 31)$$ đồng từ các túi và đặt lên cân, ta sẽ xác định được túi nào chứa tiền giả! Tổng trọng lượng của 131 (là một số nguyên tố) đồng này phải là bội của 131 cộng với khối lượng tương ứng từ các đồng của túi chứa tiền giả. Vì số lượng đồng mà chúng ta lấy ra từ các túi cũng đều nguyên tố, nên đáp án cho túi tiền giả là duy nhất. Hay nói cách khác, lấy khối lượng cân được trừ đi số tiền lấy ra tương ứng ở mỗi túi, nếu hiệu nào là bội của 131 thì túi tương ứng chứa tiền giả!

## 2. Lò đúc của ApSimon

Trong loạt bài toán tiếp theo, chúng tôi giới thiệu với độc giả những bài toán cân tiền mà thông tin có được bị giảm đi đáng kể so với nhóm bài toán trước. Chúng tôi gọi tên cho nhóm bài toán này là *bài toán lò đúc của ApSimon*, do lấy cảm hứng từ bài toán cùng tên.

> **Bài toán 4 (Bài toán 15 túi tiền).** Có 15 túi tiền xu, trong mỗi túi có nhiều đồng xu. Biết rằng trong số các túi tiền này có đúng một túi chứa toàn tiền giả. Các đồng tiền thật nặng bằng nhau, các đồng tiền giả cũng nặng bằng nhau, nhưng có trọng lượng khác với tiền thật. Với một cân số, bằng ít lần cân nhất, hãy xác định túi chứa tiền giả.

Như vậy với bài toán này, chúng ta không có điều kiện cân nặng nguyên dương, cũng như không biết được khác biệt giữa tiền thật và tiền giả. Với các yếu tố này, bằng một lần cân là không thể giải quyết bài toán. Ở đây, chúng tôi giới thiệu một cách làm với 3 lần cân đơn giản như sau:
- **Lần 1.** Lấy 1 đồng từ túi 1, 2 đồng từ túi 2, 3 đồng từ túi 3, ... cho đến 15 đồng từ túi 15 và cân.
- **Lần 2.** Lấy 1 đồng từ túi 15, 2 đồng từ túi 14, 3 đồng từ túi 13, ... cho đến 15 đồng từ túi 1 và cân.

Nếu cả 2 lần chỉ ra cùng trọng lượng. Túi thứ 8 có chứa tiền giả vì chỉ có túi này được lấy cùng số đồng trong cả 2 lần cân. Nếu cân khác biệt, túi thứ 8 chứa tiền thật, và được sử dụng làm tham chiếu: lần 3 chỉ cần cân một đồng từ túi này và từ đó dễ dàng xác định ra túi tiền giả.

Liệu rằng chỉ với 2 lần cân, ta có thể giải quyết được bài toán? Chúng tôi xin dành lại câu hỏi khó hơn này cho độc giả!

Bài toán tiếp, là một bài toán khá tổng quát, phát biểu như sau:

> **Bài toán 5.** Có $$n > 1$$ túi tiền, trong mỗi túi có nhiều đồng tiền. Biết rằng trong số các túi tiền này có thể có một số túi chứa toàn tiền giả. Các đồng tiền thật nặng bằng nhau và khối lượng này được biết trước, các đồng tiền giả cũng nặng bằng nhau, nhưng có trọng lượng khác với tiền thật, và ta cũng không biết là nặng hơn hay nhẹ hơn. Với một cân số, bằng ít lần cân nhất, hãy xác định các túi chứa tiền giả, nếu có, và khối lượng của tiền giả.

Bài toán này, dễ thấy không thể giải quyết với một lần cân. Với hai lần cân, bài toán có thể được giải quyết. Ở đây, chúng tôi giới thiệu một lời giải như sau:

Gọi $$x$$ và $$y$$ lần lượt là khối lượng của tiền thật và giả.

**Lần 1.** Lấy mỗi túi một đồng ra cân. Nếu khối lượng là $$nx$$, tất cả đều là tiền thật. Ngược lại, ta sẽ nhận được khối lượng $$nx + \delta$$ ($$\delta$$ có thể âm hoặc dương). Và ta biết rằng $$y - x = \delta/j$$ với giá trị $$j$$ nào đó $$\in \{1, 2, \dots, n\}$$.

**Lần 2.** Ở túi thứ $$i$$ ta lấy $$k^{i-1}$$ đồng, với $$k$$ là một số nguyên dương lớn hơn $$n^2 + 1$$. Nếu tất cả các đồng đều là thật, khối lượng ở lần này sẽ phải là $$W = \frac{k^n - 1}{k - 1}x$$. Nếu túi $$i$$ chứa tiền giả, ảnh hưởng của nó lên $$W$$ sẽ ở trong khoảng $$a_i = k^{i-1}\lvert\delta\rvert/n$$ và $$b_i = k^{i-1}\lvert\delta\rvert$$. Lưu ý rằng:

$$a_{i+1} = \frac{k^i \lvert\delta\rvert}{n} > n\frac{k^{i-1}\lvert\delta\rvert}{k - 1} = n\lvert\delta\rvert(k^{i-2} + k^{i-3} + \cdots + 1) = n(b_{i-1} + b_{i-2} + \cdots + b_1).$$

Vì vậy, nếu $$W'$$ là khối lượng cân được ở lần 2, ta có thể tìm được giá trị $$i$$ lớn nhất sao cho $$\lvert W - W' \rvert > a_i$$ và biết rằng túi $$i$$ chứa tiền giả và các túi từ $$i + 1$$ tới $$n$$ chứa tiền thật. Vì vậy

$$\lvert W - W' \rvert = k^{i-1}\lvert\delta\rvert / j + S \qquad (*)$$

với $$S$$ là một số thực không âm và $$S \le b_{i-1} + b_{i-2} + \cdots + b_1 < \frac{k^{i-1}\lvert\delta\rvert}{n^2}$$ ($$S$$ chính là “sai biệt” từ túi 1 đến túi $$i - 1$$).

Vì ta biết giá trị của $$\lvert W - W' \rvert$$, $$\lvert\delta\rvert$$, và $$\lvert k^{i-1}\delta / m - k^{i-1}\delta / m' \rvert > S$$ với mọi $$m, m'$$ phân biệt thuộc $$\{1, 2, \dots, n\}$$, chỉ có một khả năng duy nhất cho $$j$$ thỏa mãn $$(*)$$ và vì vậy ta có thể tìm được $$y$$. Khi đã biết $$y$$, xác định các túi chứa tiền giả từ kết quả lần cân thứ 2 là đơn giản.

Với cách làm trên, ta chứng minh được với 2 lần cân, ta có thể xác định mọi túi chứa tiền giả. Tuy nhiên, nếu yêu cầu đặt ra là với 2 lần cân, nhưng cần lấy ít nhất số tiền để cân thì phải làm như thế nào? Hiện tại, vẫn chưa có lời giải cho trường hợp tổng quát, nhưng với các trường hợp $$n$$ cụ thể và nhỏ, các đáp án tối ưu đã được tìm thấy và chứng minh, mà một trong số đó là với trường hợp $$n = 5$$, thông qua bài toán mang tên *Lò đúc của ApSimon*:

> **Bài toán 6 (Lò đúc của ApSimon).** Ở một vương quốc nọ có 5 lò đúc tiền. Vào một ngày nọ, mật thám của nhà vua cho biết có thể có một số lò đúc ra tiền giả. Vì vậy, nhà vua phái tể tướng đi xác minh sự việc. Khối lượng của đồng tiền thật được biết rõ nhưng khối lượng của đồng giả thì không biết, chỉ biết rằng chúng nặng bằng nhau và khác khối lượng so với tiền thật. Tể tướng có một chiếc cân cực kỳ chính xác, nhưng chi phí vận hành cũng như kích thước của cân bị giới hạn, vì vậy ngài đặt ra yêu cầu là phải lấy số lượng ít đồng nhất từ các lò đúc và chỉ được vận hành cân tối đa 2 lần. Hãy tìm cách tìm ra các lò đúc tiền giả (nếu có) theo yêu cầu của tể tướng.

Bài toán này được ApSimon nêu ra ở [1] và chỉ được ApSimon giải với trường hợp $$n = 5$$ như đầu bài. Ở đây, chúng tôi trình bày một chiến thuật tổng quát hơn, đề xuất bởi Khovanova ở [3] như sau:

Gọi $$P_r$$ và $$Q_r$$ là số tiền lấy ra từ lò $$r$$ ở lần cân 1 và 2 tương ứng. Như vậy, mục đích của ta là cực tiểu hóa tổng $$\sum \max(P_r, Q_r)$$. Gọi $$W$$ là khối lượng của đồng thật và $$W(1 + \epsilon)$$ là khối lượng của đồng giả. Ta không biết $$\epsilon$$, chỉ biết nó khác 0.

Đặt $$d_r$$ bằng 0 hoặc 1, cho biết lò thứ $$r$$ đúc ra tiền thật hay tiền giả, nghĩa là lò thứ $$r$$ sẽ đúc ra các đồng có trọng lượng $$W(1 + d_r\epsilon)$$. Vì chúng ta biết trọng lượng $$W$$, cũng như kết quả của 2 lần cân, nên chúng ta có thể xác định hai giá trị: $$a = \sum P_r d_r \epsilon$$ và $$b = \sum Q_r d_r \epsilon$$. Rõ ràng chúng ta phải cân ít nhất một đồng từ mỗi lò đúc mới có thể xác định lò này có đúc ra tiền giả hay không, nên chúng ta có $$P_r + Q_r > 0$$.

Nếu cả $$a$$ và $$b$$ đều bằng 0, tất cả các lò đều đúc ra tiền thật.

Khi $$a$$ và $$b$$ khác 0, chúng ta gần như không có bao nhiêu thông tin từ $$a$$ và $$b$$ do không biết giá trị $$\epsilon$$. Để triệt tiêu $$\epsilon$$, ta có thể lấy $$a$$ chia cho $$b$$. Trường hợp này ta có thể có $$2^n - 1$$ khả năng: vì vậy ta phải chọn $$P_r$$ và $$Q_r$$ sao cho thương $$a/b$$ có $$2^n - 1$$ đáp án khác nhau với tập các giá trị $$d_r$$. Và đây chính là chiến thuật để giải quyết bài toán lò đúc của ApSimon!

Hãy xét vài trường hợp với $$n$$ nhỏ:
- $$n = 1$$, rõ ràng ta chỉ cần 1 lần cân và cân 1 đồng.
- $$n = 2$$, chúng ta cần 2 đồng, mỗi lò một đồng.
- $$n = 3$$, ta phải cần lấy 4 đồng, trong đó lần 1 lấy $$(0, 1, 2)$$ và lần 2 lấy $$(1, 1, 0)$$ từ 3 lò tương ứng. Ta có thể dễ dàng kiểm chứng lại kết quả này khi $$(d_2 + 2d_3)/(d_1 + d_2)$$ có 7 kết quả phân biệt với các giá trị khác nhau của $$d_i$$.
- $$n = 4$$, ta phải lấy 8 đồng, $$P = (1, 2, 1, 0)$$ và $$Q = (4, 0, 1, 1)$$.
- $$n = 5$$, cũng chính là đầu bài, ta phải lấy ít nhất 15 đồng, $$P = (0, 1, 1, 4, 5)$$ và $$Q = (2, 1, 2, 5, 0)$$.

Hiện tại, các kết quả tìm ra bởi máy tính cũng chỉ dừng lại ở $$n = 8$$, bạn đọc có thể xem chi tiết hơn tại đây: [http://oeis.org/A007673](http://oeis.org/A007673).

Như vậy là chúng tôi đã giới thiệu với bạn đọc 6 bài toán cân tiền, mà trong đó yêu cầu chính đều là xác định các túi chứa tiền giả. Tiếp theo, chúng tôi sẽ giới thiệu một bài toán mà ở đó chúng ta không làm việc với các túi tiền nữa, mà là với các đồng tiền, hay nói cách khác, xem như số tiền trong mỗi túi chỉ là 1 đồng.

## 3. Bài toán với $$n$$ đồng xu

> **Bài toán 7.** Có $$n$$ đồng xu, trong đó có thể có một số đồng giả. Đồng thật nặng bằng nhau và nặng bằng $$a$$, đồng giả cũng nặng bằng nhau và nặng bằng $$b$$. Cả $$a$$ và $$b$$ đều được biết trước. Bằng một cân số, hãy dùng ít lần cân nhất để xác định tất cả các đồng giả.
>
> Hãy giải bài toán với trường hợp cụ thể $$n = 7$$, $$a = 10$$ và $$b = 20$$.

Bài toán này đã được khảo sát, và giải quyết trọn vẹn bởi hai nhà toán học huyền thoại Paul Erdős và Alfréd Rényi vào năm 1963 ở [2]. Với $$n = 5$$, bài toán đã được nêu ra (và giải quyết) bởi Shapiro, một nhà toán học cũng đã được Epsilon nhiều lần giới thiệu ở các số trước.

Paul Erdős và Alfréd Rényi đã chứng minh được: giả sử $$2^n$$ khả năng của các đồng có xác suất như nhau thì cần $$\frac{2n}{\log_2 n}(1 + \epsilon)$$ lần cân với mọi $$\epsilon > 0$$ khi $$n$$ lớn. Việc chứng minh chi tiết nằm ngoài khuôn khổ của một bài toán học giải trí, độc giả quan tâm, có thể xem ở [2].

Với trường hợp cụ thể trong phần 2 của bài toán: $$n = 7$$, $$a = 10$$ và $$b = 20$$, đáp án cần 7 lần cân (hoặc với $$n = 12$$ trong công trình của Cantor và Mills [4]). Một chiến thuật tổng quát, độc giả có thể xem ở [4], cũng được đề xuất bởi một nhà toán học nổi tiếng: David Geoffrey Cantor. Cụ thể các lần cân như sau:
- Lần 1: 1, 2, 4, 5, 7, 9, 11
- Lần 2: 2, 3, 5, 6, 12
- Lần 3: 1, 3, 5, 7, 8, 10
- Lần 4: 5, 6, 8, 9
- Lần 5: 1, 2, 4, 6, 8, 10
- Lần 6: 2, 3, 8, 9
- Lần 7: 1, 3, 6, 9

## 4. Bài toán 52 đồng xu

Bài toán cân tiền cuối cùng chúng tôi muốn giới thiệu với bạn đọc ở số này là một bài toán khá lạ, được lấy từ một bài phỏng vấn của Microsoft, đăng lại bởi giáo sư Rustan Leino. Lời giải và bình luận của bài toán, được chúng tôi trích từ blog cá nhân của Guillaume Riesen. Bài toán như sau:

> **Bài toán 8.** Có 13 túi tiền xu, trong mỗi túi có 4 đồng tiền. Biết rằng trong số các túi tiền này có đúng một túi chứa toàn tiền giả. Các đồng tiền thật nặng $$X$$ nguyên dương và các đồng tiền giả nặng $$X + \Delta$$ với $$\Delta$$ là một số thực khác 0 trong phạm vi $$(-5, 5)$$. Với một cân số, hãy xác định $$X$$, $$\Delta$$ và túi tiền giả, bằng 2 lần cân.

Như vậy, về cơ bản, bài toán khá giống với nhóm bài toán thứ 2 mà chúng tôi giới thiệu, khi mà khối lượng của đồng thật, đồng giả lẫn các túi tiền đều không biết. Nhưng ở đây, khác biệt là chúng ta bị giới hạn số lượng tiền (chỉ 4 đồng/túi) cần phải cân. Chúng ta có thêm thông tin là $$X$$ nguyên dương và giới hạn của $$\Delta$$.

Chúng tôi giới thiệu vắn tắt cách giải của Guillaume Riesen như sau:

**Lần 1.** Lấy trong mỗi túi 1, 2, 3, mỗi túi 1 đồng, trong mỗi túi 4, 5, 6, mỗi túi 2 đồng, trong mỗi túi 7, 8, 9, mỗi túi 3 đồng, và trong mỗi túi 10, 11, 12, mỗi túi 4 đồng (tổng cộng là 30 đồng), còn túi 13 lấy 0 đồng.

Khối lượng của 30 đồng này phải bằng $$P = 30X + \delta = 30X + k\Delta$$ với $$k$$ bằng 0, 1, 2, 3, hoặc 4. Dễ thấy, nếu $$P$$ là bội số của 30 (khi đó $$k = 0$$) thì túi thứ 13 phải là giả, và ta chỉ cần cân lần 2 một đồng ở túi này là giải quyết xong bài toán.

Bây giờ ta xét trường hợp đồng giả nằm trong 12 túi ở lần cân đầu. Hãy giả sử $$X = 1$$, khi đó $$P$$ có thể chạy trong phạm vi $$(30, 50)$$, tùy theo đồng giả rơi vào nhóm nào. Dễ thấy nếu $$P$$ rơi vào khoảng 30–35, ta không thể biết được túi nào giả, nhưng nếu $$P > 45$$, thì chỉ có thể có các túi 10, 11, 12 là giả (ứng với $$k = 4$$).

Tuy nhiên, $$\Delta$$ có thể âm, và trong trường hợp $$X = 2$$, bài toán trở nên phức tạp hơn vì khi $$P > 45$$ vẫn có thể rơi vào trường hợp $$k$$ nhỏ hơn.

Vì vậy để giải quyết, Guillaume Riesen chọn cách xét theo nhiều trường hợp khác nhau: trường hợp A rất gần bội của 30 (giữa 30 và 35 hoặc giữa 55 và 60), trường hợp B: bằng đúng 40 và trường hợp C: bằng đúng 45 (lưu ý nếu $$P$$ lớn hơn thì ta vẫn đưa về các trường hợp này được). Các trường hợp ở giữa khoảng 35, 40 và 40, 45 đơn giản và có thể giải quyết tương tự.

![Sơ đồ phân tích các trường hợp P trong khoảng 30 đến 60](/public/epsilon/so-07/figures/fig06-1.svg)

**Trường hợp A. Xác định được $$X$$.** Đây là trường hợp mà $$P$$ rất gần với các bội của 30, khi đó ta dễ dàng xác định được $$X$$. Từ đó, ta cũng tính ra được $$\delta$$. Ở lần cân thứ 2, ta lấy số đồng từ 3 túi trong mỗi nhóm ứng với các giá trị có thể có của $$\Delta$$ như sau:

| Nhóm túi | $$\Delta = \delta$$ | $$\Delta = \delta/2$$ | $$\Delta = \delta/3$$ | $$\Delta = \delta/4$$ |
|---|---|---|---|---|
| Túi 1 trong nhóm | 2 | 1 | 1 | 0 |
| Túi 2 trong nhóm | 3 | 2 | 2 | 1 |
| Túi 3 trong nhóm | 4 | 3 | 4 | 3 |

Với cách lấy này, chúng ta sẽ có 12 bộ giá trị khác nhau và sẽ xác định được cụ thể túi chứa tiền giả. Phân tích chi tiết vì sao cách lấy này có thể hoạt động chúng tôi dành cho độc giả.

**Trường hợp B. $$P = 40$$.** Ta cân lần 2 như sau (tương ứng với các giá trị có thể có của $$\Delta$$):

| Nhóm túi | $$\Delta = 5$$ | $$\Delta = 3.\overline{3}$$ | $$\Delta = 2.5$$ ($$X=1$$) | $$\Delta = -5$$ ($$X=2$$) |
|---|---|---|---|---|
| Túi 1 trong nhóm | 1 | 1 | 0 | 0 |
| Túi 2 trong nhóm | 2 | 2 | 1 | 1 |
| Túi 3 trong nhóm | 4 | 4 | 3 | 3 |

**Trường hợp C. $$P = 45$$.** Ta cân lần 2 như sau (tương ứng với các giá trị có thể có của $$\Delta$$):

| Nhóm túi | $$\Delta = 5$$ ($$X=1$$) | $$\Delta = -5$$ ($$X=2$$) | $$\Delta = 3.75$$ ($$X=1$$) | $$\Delta = -3.75$$ ($$X=2$$) |
|---|---|---|---|---|
| Túi 1 trong nhóm | 0 | 0 | 1 | 1 |
| Túi 2 trong nhóm | 1 | 1 | 2 | 2 |
| Túi 3 trong nhóm | 2 | 2 | 3 | 3 |

Và như vậy, bài toán đã được giải quyết!

## Tài liệu tham khảo

1. H. ApSimon, *Mathematical Byways in Ayling, Beeling, and Ceiling*, Oxford University Press, 1991.
2. Paul Erdős and Alfréd Rényi, *On two problems of information theory*, Publ. Math. Inst. Hung. Acad. Sci., pp. 229–243, 1963.
3. Tanya Khovanova, *Attacking ApSimon’s Mints*, arXiv:1406.3012, 2014.
4. Cantor, David G. and Mills, W. H., *Determination of a subset from certain combinatorial properties*, Canad. J. Math, 18, pp. 42–48, 1966.
