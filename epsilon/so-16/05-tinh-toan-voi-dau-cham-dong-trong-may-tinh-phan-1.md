---
layout: epsilon_article
issue_slug: "so-16"
slug: "05-tinh-toan-voi-dau-cham-dong-trong-may-tinh-phan-1"
section: "Toán học ứng dụng"
title: "Tính toán với dấu chấm động trong máy tính - Phần 1"
author: "Lý Ngọc Tuệ"
pages: "26–31"
year: 2019
lang: vi
permalink: /epsilon/so-16/tinh-toan-voi-dau-cham-dong-trong-may-tinh-phan-1/
---

*Lý Ngọc Tuệ*

## Giới thiệu

Khi làm việc với máy tính hay điện thoại, không ít thì nhiều chúng ta cũng phải tính toán với các giá trị không nguyên. Và trong hầu hết các thiết bị, những giá trị này được biểu diễn, lưu trữ và tính toán dưới dạng dấu chấm động[^1] theo tiêu chuẩn IEEE 754. Trong bài này, chúng ta sẽ tìm câu trả lời cho các câu hỏi sau:

1. Dấu chấm động là gì?
2. Tiêu chuẩn IEEE 754 định nghĩa các dạng dữ liệu dấu chấm động trong máy tính như thế nào?
3. Máy tính thực hiện các phép tính cơ bản như cộng, trừ, nhân, chia với dấu chấm động như thế nào?

## 1. Dấu chấm động là gì?

Trong các tính toán hay ước lượng trong cuộc sống, các giá trị mà chúng ta quan tâm có thể lớn, có thể nhỏ, nhưng độ chính xác mà ta cần dùng thường là cố định, hoặc thay đổi rất ít. Vì thế thay vì ghi ra rất nhiều chữ số $$123456789101112000000000$$, hay $$0{,}000000123456$$, chúng ta có thể đưa chúng về dạng chuẩn hóa: $$10^9 \cdot 1{,}23456789101112 \approx 10^9 \cdot 1{,}234568$$ và $$10^{-7} \cdot 1{,}23456$$. Khi đấy, độ lớn nhỏ của giá trị có thể được ước lượng bởi số mũ của cơ số $$10$$ ($$9$$ hay $$-7$$) và độ chính xác cần thiết có thể thấy được thông qua số chữ số của phần định trị $$1{,}234568$$.

Cho một số thực $$x$$ và một cơ số $$b > 1$$ cố định. Chúng ta biểu diễn $$x$$ dưới dạng chuẩn hóa với cơ số $$b$$ như sau:

$$x = (-1)^s \cdot b^e \cdot c,$$

trong đấy

- $$s = 0, 1$$ xác định dấu của $$x$$,
- $$e$$ được gọi là số mũ của $$x$$ với cơ số $$b$$,
- $$c$$ là phần định trị[^2] của $$x$$ thỏa mãn điều kiện $$1 \leqslant c < b$$.

Mỗi số thực $$x$$ tương ứng với một và chỉ một bộ ba giá trị $$(s, e, c)$$ với cơ số $$b$$ xác định trước chính bởi điều kiện $$1 \leqslant c < b$$. Vì vậy, nếu như ta muốn lưu trữ giá trị của $$x$$, chúng ta có thể dùng bộ ba $$(s, e, c)$$ tương ứng với $$x$$. Cách lưu trữ giá trị của $$x$$ này trong máy tính được gọi là dấu chấm động (dấu phẩy động).

Từ công thức của dạng chuẩn hóa, ta có được $$\lvert e - \log_b(x)\rvert < 1$$. Vì thế, số lượng chữ số cần thiết để lưu trữ bộ ba $$(s, e, c)$$ nhỏ hơn lưu trữ các chữ số của $$x$$ rất nhiều khi $$x$$ có thể là rất lớn hoặc rất bé, và độ chính xác cần thiết là không quá lớn. Ví dụ như chúng ta cần phải lưu trữ cả hai số $$123456789101112000000000$$ và $$0{,}000000123456$$ với độ chính xác là $$6\text{–}7$$ chữ số. Nếu như sử dụng dấu chấm tĩnh, sẽ cần đến $$24 + 12 = 36$$ chữ số cho phần nguyên và phần thập phân. Trong khi đấy, nếu như sử dụng dấu chấm động (với cơ số $$10$$), chúng ta chỉ cần $$1\text{–}2$$ chữ số cho số mũ, và $$7$$ chữ số cho phần định trị, ít hơn rất nhiều so với $$36$$. Hay nói một cách khác, với cùng một dung lượng lưu trữ, dấu chấm động cho phép chúng ta biểu diễn được các số ở một khoảng rộng hơn rất nhiều với độ chính xác được xác định trước.

Điểm yếu lớn nhất của cách lưu trữ số dưới dạng dấu chấm động là các phép toán trở nên phức tạp hơn khá nhiều so với số nguyên và dấu chấm tĩnh, kể cả những phép tính cơ bản như cộng trừ. Điều này khiến cho việc tính toán với dấu chấm động có thể chậm hơn rất nhiều nếu như không có sự hỗ trợ tăng tốc từ phần cứng.

## 2. Tiêu chuẩn IEEE 754 cho dấu chấm động

Vào những năm 1960–70, khi việc tính toán trên máy tính bắt đầu trở nên phổ biến, rất nhiều công ty tham gia thiết kế và sản xuất các máy chủ lớn, và kèm theo đó là phần cứng hỗ trợ tính toán dấu chấm động. Tuy nhiên, mỗi công ty lại theo đuổi một định dạng dấu chấm động riêng của mình, đôi khi ngay cả cùng một dòng máy nhưng khác thế hệ cũng dùng định dạng dấu chấm động khác nhau. Điều đấy dẫn đến các mã chương trình tính toán dấu chấm động không thể được dùng lại cho những máy tính khác nhau, và việc chia sẻ dữ liệu dấu chấm động giữa các máy sẽ phải qua các chương trình chuyển đổi bằng phần mềm rất chậm chạp. Hơn thế nữa, các định dạng dấu chấm động khác nhau lại có những khoảng biểu diễn khác nhau, dẫn đến sai số trong dữ liệu với mỗi chuyển đổi.

Vì vậy việc chuẩn hóa định dạng dấu chấm động trong máy tính trở nên rất cần thiết để giảm bớt sự ràng buộc vào phần cứng của phần mềm và dữ liệu, qua đó giúp việc trao đổi dữ liệu và tái sử dụng mã chương trình trở nên hiệu quả hơn. Nhu cầu này đã dẫn đến sự ra đời của tiêu chuẩn IEEE 754 vào năm 1985 (còn được viết là IEEE 754-1985) quy định định dạng và các phép tính toán với dấu chấm động trong máy tính. Tiêu chuẩn này sau đấy đã được mở rộng và cập nhật thêm hai lần vào năm 2008 (IEEE 754-2008) và gần đây nhất là 2019 (IEEE 754-2019).

Tiêu chuẩn IEEE 754 chuẩn hóa định dạng dấu chấm động cho cơ số $$2$$ (binary) và $$10$$ (decimal). Trong bài này chúng ta sẽ chỉ tập trung vào dấu chấm động cơ số $$2$$, dạng được hỗ trợ phổ biến nhất trong hầu hết các máy tính. Định dạng dấu chấm động với `xx`-bit thường được đặt tên chính thức là `binaryxx` sử dụng

- $$1$$ bit đầu tiên làm bit dấu $$s$$,
- $$l_e$$ bit tiếp theo làm bit số mũ $$e$$,
- $$l_c$$ bit còn lại làm bit cho phần định trị $$c$$.

Nếu như chúng ta xem các bit của số mũ $$e$$ (và $$c$$) như là một số nguyên dương, thì chúng ta sẽ không thể biểu diễn được các số nhỏ hơn $$1$$ và gần với $$0$$. Vì vậy để có thể biểu diễn được các số cả nhỏ lẫn lớn, số mũ thật sự của $$x$$ ở dạng chuẩn hóa được quy định là $$e - \text{bias}$$ với hằng số hiệu dịch $$\text{bias}$$ được xác định trước.

Các giá trị tham số cho các số dấu chấm động $$16$$, $$32$$, $$64$$, và $$128$$-bit theo tiêu chuẩn IEEE 754 là như sau:

| Số bit sử dụng | Tên chính thức | Tên thường gặp | $$l_e$$ | $$l_c$$ | bias |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $$16$$ | `binary16` | half precision, half | $$5$$ | $$10$$ | $$15 = 2^4 - 1$$ |
| $$32$$ | `binary32` | single precision, single, float | $$8$$ | $$23$$ | $$127 = 2^7 - 1$$ |
| $$64$$ | `binary64` | double precision, double | $$11$$ | $$52$$ | $$1023 = 2^{10} - 1$$ |
| $$128$$ | `binary128` | quadruple precision, quad | $$15$$ | $$112$$ | $$16383 = 2^{14} - 1$$ |

Khi các bit của $$e$$ không phải toàn $$0$$ hay toàn $$1$$, bộ ba $$(s, e, c)$$ là ở dạng chuẩn hóa và giá trị thực là:

$$x = (-1)^s \cdot 2^{e - \text{bias}} \cdot \left(1 + 2^{-l_c} \cdot c\right).$$

Lưu ý đến phần $$1 +$$ ở phần định trị. Vì khi viết số nhị phân dưới dạng chuẩn hóa, phần định trị luôn bắt đầu bằng $$1.\text{xxxxx}$$, nên khi lưu trữ số nhị phân dưới dạng chuẩn hóa, bit đầu tiên được ẩn đi để tiết kiệm bộ nhớ, cho phép chúng ta lưu trữ phần định trị chính xác thêm được $$1$$ bit đằng sau.

Ví dụ như bộ ba $$(0, 128, 4194304)$$ viết dưới dạng nhị phân ($$32$$-bit):

$$0\vert 1000\,0000\vert 100\,0000\,0000\,0000\,0000\,0000$$

sẽ có giá trị thật là:

$$x = (-1)^0 \cdot 2^{128 - 127} \cdot \left(1 + 2^{-23} \cdot 4194304\right) = 3.$$

Trường hợp đặc biệt khi các bit của $$e$$ toàn là $$1$$ được chia ra làm $$2$$ trường hợp con:

- Nếu như $$c = 0$$, khi đấy bộ ba $$(s, e, 0)$$ sẽ biểu diễn giá trị âm hoặc dương vô cùng ($$\pm\infty$$) tùy vào dấu $$s$$.
- Nếu như $$c \neq 0$$, bộ ba $$(s, e, c)$$ được gọi là NaN (Not-A-Number, không phải là số).

Khi các bit của $$e$$ toàn là $$0$$ cũng được chia ra làm $$2$$ trường hợp con:

- Nếu như $$c = 0$$: bộ ba $$(0, 0, 0)$$ biểu diễn giá trị $$+0$$, còn bộ ba $$(1, 0, 0)$$ biểu diễn giá trị $$-0$$. Về mặt giá trị thì $$+0$$ và $$-0$$ là như nhau, nghĩa là tiêu chuẩn quy định phép so sánh $$+0 = -0$$ trả về giá trị là đúng, và $$+0 \neq -0$$ trả về giá trị là sai. Tuy nhiên khi kết hợp với các phép tính khác, $$+0$$ và $$-0$$ có thể cho kết quả rất khác nhau, chẳng hạn như $$1 / +0 = +\infty$$ còn $$1 / -0 = -\infty$$.
- Nếu như $$c \neq 0$$: bộ ba $$(s, 0, c)$$ được gọi là số dưới chuẩn[^3] và có giá trị thực được tính theo công thức:

$$x = (-1)^s \cdot 2^{1 - \text{bias} - l_c} \cdot c.$$

Với các số thực không thể biểu diễn chính xác với định dạng dấu chấm động được lựa chọn, tiêu chuẩn IEEE 754 quy định các phương thức làm tròn như sau:

- Làm tròn về $$0$$ - loại bỏ toàn bộ các chữ số thừa.
- Làm tròn lên (về $$+\infty$$)
- Làm tròn xuống (về $$-\infty$$)
- Làm tròn đến số gần nhất - trong trường hợp ở ngay giữa, làm tròn về số định trị chẵn gần nhất.

Trong bốn phương thức làm tròn này, phương thức làm tròn gần nhất, nếu ở ngay giữa thì làm tròn về định trị chẵn gần nhất (RTNE[^4]) là phương thức làm tròn mặc định, và hầu hết các tính toán trên máy tính đều dùng phương pháp làm tròn này.

Ví dụ như chúng ta muốn tìm cách biểu diễn số $$x = 4098$$ dưới dạng `binary16`.

- Đầu tiên ta chuẩn hóa $$x = 2^{12} \cdot \left(1 + 2^{-11}\right)$$.
- Phần số mũ $$e = 12 + \text{bias} = 12 + 15 = 27$$, biểu diễn dưới dạng nhị phân với $$5$$ bit là $$11011$$.
- Phần định trị viết dưới dạng nhị phân là $$1{,}000\,000\,000\,01$$ sẽ được làm tròn về $$1{,}000\,000\,000\,0$$.
- Như vậy, số $$x = 4098$$ sẽ được lưu trữ dưới dạng `binary16` thành

$$0\vert 11011\vert 0000000000$$

và đổi ngược lại ra thành giá trị $$4096$$.

Tương tự như vậy, số $$x = 4100$$ sẽ được biểu diễn dưới dạng `binary16` thành

$$0\vert 11011\vert 0000000010$$

có giá trị là $$4102$$.

## 3. Tính toán với dấu chấm động - Cộng và Trừ

Vậy làm thế nào để chúng ta có thể cộng (hay trừ) hai số được biểu diễn dưới dạng dấu chấm động IEEE 754? Với $$x = (s_1, e_1, c_1)$$ và $$y = (s_2, e_2, c_2)$$, đầu tiên chúng ta hãy xét đến các trường hợp đặc biệt:

- Nếu như $$x$$ hoặc $$y$$ là NaN, kết quả của $$x + y$$ và $$x - y$$ được quy định là $$\text{NaN}$$.
- Các trường hợp $$(+\infty) + (-\infty)$$, $$(+\infty) - (+\infty)$$, $$(-\infty) - (-\infty)$$ cũng được quy định cho ra kết quả là $$\text{NaN}$$.
- Nếu như $$x = y = \pm 0$$, $$x + y = (-1)^{\min\{s_1, s_2\}} \cdot 0$$; hay nói cách khác, $$-0 + -0 = -0$$, còn lại kết quả là $$+0$$.

Với cả $$x$$ và $$y$$ đều ở dạng chuẩn, đầu tiên chúng ta sẽ biến đổi $$x$$ và $$y$$ về cùng một số mũ, rồi cộng hoặc trừ phần định trị sau khi đã biến đổi. Giả sử như $$e_1 \geqslant e_2$$, phần định trị $$1 + 2^{-l_c} \cdot c_1$$ chúng ta sẽ viết gọn lại thành $$\overline{1, c_1}$$. Khi đấy ta có được:

$$\begin{aligned}
x + y &= (-1)^{s_1} \cdot 2^{e_1 - \text{bias}} \cdot \overline{1, c_1} + (-1)^{s_2} \cdot 2^{e_2 - \text{bias}} \cdot \overline{1, c_2} \\
&= 2^{e_1 - \text{bias}} \cdot \left((-1)^{s_1} \cdot \overline{1, c_1} + (-1)^{s_2} \cdot 2^{e_2 - e_1} \cdot \overline{1, c_2}\right).
\end{aligned}$$

Hay nói một cách khác, sau khi sắp xếp các bit của $$x$$ và $$y$$ thẳng hàng, chúng ta chỉ việc cộng, trừ phần định trị, rồi thực hiện làm tròn và chuẩn hóa lại kết quả.

Về mặt cơ bản, đây chính là cách mà các số dấu chấm động dạng `binary32` và `binary64` được cộng trừ ngay bên trong CPU của máy tính. Tuy nhiên thuật toán tính cộng này vấp phải một vấn đề là, để sắp xếp các bit của $$x$$ và $$y$$ thẳng hàng, chúng ta có thể sẽ phải dùng rất nhiều bit. Như với trường hợp $$x$$ và $$y$$ đều là `binary64`, chúng ta có thể phải cần đến hơn $$2000$$ bits, và trở lại đúng vấn đề ban đầu của việc sử dụng dấu chấm tĩnh.

Để giải quyết vấn đề này, có hai điều đáng chú ý sau có thể giúp chúng ta giảm bớt số bit cần dùng cho phép cộng trừ:

- Nếu như $$\frac{1}{2} \leqslant \frac{\lvert x\rvert}{\lvert y\rvert} \leqslant 2$$, chúng ta chỉ cần nhiều nhất là $$l_c + 3$$ bit để tính tổng của phần định trị sau khi đã biến đổi số mũ.
- Nếu như $$\lvert x\rvert > 2 \cdot \lvert y\rvert$$ hay là $$\lvert y\rvert > 2 \cdot \lvert x\rvert$$, kết quả của $$\frac{1}{2}\max\{\lvert x\rvert, \lvert y\rvert\} < \lvert x + y\rvert < \frac{3}{2}\max\{\lvert x\rvert, \lvert y\rvert\}$$.

Trong trường hợp thứ 2, kết quả của $$x + y$$ sẽ chỉ nằm quanh quẩn số có trị tuyệt đối lớn hơn giữa $$x$$ và $$y$$. Giả sử như số có trị tuyệt đối lớn hơn đấy là $$x$$. Để làm tròn đúng được kết quả của $$x + y$$, ngoài $$1\text{–}2$$ bit thêm vào sau $$x$$, những bit nhỏ hơn theo sau đó chỉ quan trọng là tất cả đều bằng $$0$$, hay là có ít nhất một bit khác $$0$$. Và vì số bit mà $$y$$ phải dịch chuyển chính là $$e_1 - e_2$$, chúng ta có thể tính trực tiếp được những bit nào của $$y$$ sẽ chuyển ra sau $$x$$ hơn $$2$$ bit mà không cần phải dịch chuyển $$y$$. Sau đấy khi dịch chuyển $$y$$, chúng ta chỉ cần quan tâm đến tối đa là $$2$$ bit sau $$x$$. Vì vậy, tổng số bit mà chúng ta cần để thực hiện phép cộng hoặc trừ các định trị sau khi biến đổi chỉ vào khoảng $$l_c + 4$$, nhỏ hơn rất nhiều so với toàn bộ khoảng vài nghìn bit như trước.

**Bài tập 1.** Giả sử như chúng ta muốn làm tròn theo phương pháp mặc định một số $$x$$, và chúng ta có được bit cuối cùng ngay vị trí cần làm tròn của $$x$$ là $$x_0$$, bit ngay sau đó là $$x_{-1}$$, và $$z = 0$$ nếu như những bit còn lại theo sau $$x_{-1}$$ đều là $$0$$, nếu không thì $$z = 1$$. Xét tất cả các trường hợp của $$x_0, x_{-1}$$ và $$z$$ và tìm kết quả làm tròn trong tất cả các trường hợp đấy.

**Bài tập 2.** Dùng bài tập trên và đoạn thảo luận trước đấy để hoàn thiện thuật toán tính tổng $$x + y$$ cho $$2$$ số dấu chấm động dương dạng chuẩn $$x$$ và $$y$$.

**Bài tập 3.** Mở rộng thuật toán ở trên để xét trường hợp $$x$$ và $$y$$ trái dấu, hay nói cách khác, tính trừ.

**Bài tập 4.** Lập trình thuật toán trên bằng ngôn ngữ ưa thích nhất của bạn và kiểm tra thử kết quả lại với kết quả của CPU.

## Tài liệu

[1] https://en.wikipedia.org/wiki/IEEE_754

[2] https://ieeexplore.ieee.org/document/4610935

[3] Goldberg, David (March 1991). "What Every Computer Scientist Should Know About Floating-Point Arithmetic". *ACM Computing Surveys*. 23 (1): 5–48. doi:10.1145/103162.103163

---

[^1]: floating-point numbers
[^2]: coefficient, significand, hay là mantissa
[^3]: subnormal/denormal numbers
[^4]: round to nearest, tie-to-even, hay là ngắn gọn hơn, round-to-nearest-even
