---
layout: epsilon_article
issue_slug: "so-15"
slug: "05-ma-va-cac-ky-thi-olympic-toan-phan-1"
section: "Toán học & Olympic"
title: "Mã và các kỳ thi Olympic Toán - Phần 1"
author: "S.B. Gashkov"
pages: "34–44"
year: 2019
lang: vi
permalink: /epsilon/so-15/ma-va-cac-ky-thi-olympic-toan-phan-1/
---

*S.B. Gashkov*

## 1. Mở đầu

> *Toán ứng dụng - đó là khi bạn đi tìm lời giải cho bài toán, còn toán lý thuyết - đó là khi bạn đi tìm bài toán để giải.*
>
> Finn, *"Anna và hiệp sĩ áo đen"*.

Bạn đọc hãy thử sức tự mình giải ít nhất là một vài bài trong các bài toán dẫn ra dưới đây. Những bài toán này ở dạng nào đó đã được đề xuất ở các kỳ thi Olympic toán khác nhau[^1] (ở trong ngoặc sẽ ghi rõ xuất xứ các bài toán, và các bài toán này có thể tìm thấy trong [2, 8-11]). Có điều gì chung giữa các bài toán này?

**Bài toán 1 (MMO 1954, vòng 2, 10.5).** *Xét tất cả các số có 10 chữ số trong hệ thập phân, mà trong cách viết chỉ sử dụng các chữ số 1 và 2. Hãy chia chúng thành 2 nhóm, mà tổng hai số bất kỳ thuộc cùng một nhóm chứa ít nhất hai chữ số 3.*

**Bài toán 2 (MMO 1967, vòng 2, 8.3).** *Để mã hóa các bức điện tín ta cần chia tất cả các "từ" thập phân - chuỗi gồm 10 dấu chấm và dấu gạch ngang thành hai nhóm, sao cho các từ cùng một nhóm khác nhau ở ít nhất 3 vị trí. Hãy chỉ ra một cách chia như vậy hoặc chứng minh là không tồn tại cách chia như thế.*

**Bài toán 3 (Olympic CHLB Đức, năm học 1970/1971, vòng 2).** *Ở bộ lạc Mumbo-Umbo tất cả các tên gọi đều khác nhau, tạo thành từ hai chữ cái $$A$$ và $$B$$, có độ dài $$n$$ và khác nhau ở ít nhất 3 vị trí. Chứng minh rằng bộ tộc này có không quá $$\frac{2^n}{n+1}$$ người.*

*Có thể đạt được giá trị biên này không? Ở bộ tộc ABBA bên cạnh các cái tên khác nhau ở ít nhất 2 vị trí. Chứng minh rằng ở bộ tộc này có không quá $$2^{n-1}$$ người. Giá trị biên này có thể đạt được không?*

**Bài toán 4.** *Gọi tập hợp tất cả các bộ $$k$$-phân độ dài $$n$$ là $$(x_1, x_2, \dots, x_n)$$ trong đó $$x_i \in \{0, \dots, k - 1\}$$ là bàn cờ $$k$$-phân $$n$$ chiều. Con xe ở ô $$(x_1, x_2, \dots, x_n)$$ sẽ ăn được các ô*

$$(x_1, \dots, x_{i-1}, y, x_{i+1}, \dots, x_n), \quad y = 0, \dots, k - 1, \; i = 1, \dots, n.$$

*Gọi $$m(n, k)$$ là số con xe nhỏ nhất có thể ăn được tất cả các ô của bàn cờ. Chứng minh rằng*

a) $$m(2, k) = k$$.

b) *(ASO 1971, 9.6, 10.6)* $$m(3, k) = \left\lceil \frac{k^2}{2} \right\rceil$$.

c) $$m(n, k) \leqslant \frac{k^n}{(k - 1)n + 1}$$.

d) *Nếu $$k$$ là lũy thừa của số nguyên tố, thì bất đẳng thức ở c) biến thành đẳng thức với $$n = 1 + k + \dots + k^i$$, $$i = 1, 2, \dots$$*

**Bài toán 5 (Chiếc quạt thần của Edouard Lucas[^2]).** *Khán giả được yêu cầu nghĩ đến một số nào đó trong các số từ 1 đến 31. Nhà ảo thuật sẽ yêu cầu khán giả thông báo trong cánh quạt nào có số mà anh ta nghĩ, trong cánh quạt nào không có.*

- Cánh quạt thứ nhất gồm các số lẻ.
- Cánh quạt thứ hai gồm các số 2, 3, 6, 7, 10, 11, 14, 15, 18, 19, 22, 23, 26, 27, 30, 31.
- Cánh quạt thứ ba gồm các số 4, 5, 6, 7, 12, 13, 14, 15, 20, 21, 22, 23, 28, 29, 30, 31.
- Cánh quạt thứ tư bao gồm các số 8, 9, 10, 11, 12, 13, 14, 15, 24, 25, 26, 27, 28, 29, 30, 31.
- Cánh quạt cuối cùng gồm các số từ 16 đến 31.

*Nhà ảo thuật sẽ tìm được số mà khán giả nghĩ bằng cách nào?*

**Bài toán 6 (Định lý Zarankevic[^3]).** *Giả sử $$k = k_{a,b}(n, m)$$ là số số 1 nhiều nhất trong bảng gồm $$n$$ dòng, $$m$$ cột các số 0, 1 và không chứa $$a$$ dòng, $$b$$ cột mà giao của chúng chứa toàn số 1. Khi đó $$k$$ là số lớn nhất sao cho[^4]*

$$n\binom{k/n}{b} \leqslant (a - 1)\binom{m}{b}.$$

Tất cả các bài toán này đều liên quan đến một lĩnh vực của toán ứng dụng hiện đại - lý thuyết mã hóa thông tin. Chúng ta sẽ biết các bài toán này được giải như thế nào sau khi đọc các mục tương ứng của bài viết này.

## 2. Mã là gì?

> *Ban đầu thì anh ta tin là trước mắt anh ta là mật mã, bởi vì sự kiện các nhà giả kim và thầy đồng ngày xưa hay dùng cách viết bí mật đã trở thành điều mà mọi người đều biết: rõ ràng, những người tìm kiếm sự thật này hoặc là muốn giấu bí mật khỏi những đối thủ, hoặc che giấu khỏi ánh mắt soi mói của nhà thờ.*
>
> John Glasby, *"Chiếc gương đen"*.

Mã nhị phân $$C$$ độ dài $$n$$ là một tập hợp bất kỳ các bộ nhị phân độ dài $$n$$ (các bộ này còn được gọi là từ mã)[^5]. Khoảng cách giữa hai từ $$a, b$$ là số các vị trí mà ở đó các từ này khác nhau. Ví dụ $$d(a, b) = 3$$ trong trường hợp $$a = (11001)$$, $$b = (00011)$$. Hiển nhiên là với mọi $$a, b, c \in B^n$$ ta có bất đẳng thức tam giác $$d(a, b) + d(b, c) \geqslant d(a, c)$$, ngoài ra còn có hai điều kiện $$d(a, b) = d(b, a)$$ và $$d(a, b) = 0$$ khi và chỉ khi $$a = b$$.

Ta gọi số $$d(C) = \min_{a, b \in C} d(a, b)$$, khoảng cách nhỏ nhất giữa các phần tử phân biệt của $$C$$ là khoảng cách nhỏ nhất của mã $$C$$. Trong bài toán 3 thực chất ta quan tâm đến mã có khoảng cách nhỏ nhất không nhỏ hơn 3 và mã có khoảng cách nhỏ nhất không nhỏ hơn 2. Ở bài toán 2 cũng có hai mã có khoảng cách không nhỏ hơn 3. Bài toán 1 cũng dễ dàng giải quyết nếu nhìn thấy mối liên hệ của nó với mã có khoảng cách nhỏ nhất bằng 2.

Các mã có khả năng sửa sai phải là các mã có khoảng cách lớn hơn 1. Ví dụ mã $$C$$ bao gồm tất cả các bộ có trọng lượng chẵn. Trọng lượng của một bộ là số các vị trí khác 0 trong bộ đó. Mã này (nó cho chúng ta lời giải phần 2 của bài toán 3) có thể dùng để tìm ra 1 lỗi. Giả sử rằng ta cần chuyển đi theo một kênh không tin cậy từ nhị phân $$x = (x_1, \dots, x_{n-1})$$. Ta biết rằng ở từ nhận được có thể có một lỗi (0 bị chuyển thành 1 hoặc ngược lại). Nếu như ta chuyển đúng từ $$x$$ thì không thể phát hiện là có bị lỗi hay không. Nhưng nếu cùng với từ $$x$$ ta bổ sung thêm bit kiểm tra $$c_n = x_1 \oplus \dots \oplus x_{n-1}$$ (trong đó $$\oplus$$ là phép cộng theo mô-đun 2)[^6] và chuyển từ đã được mã hóa

$$c = (c_1, \dots, c_n) = (x_1, \dots, x_{n-1}, c_n),$$

thì lỗi sẽ được phát hiện, bởi vì nếu không có lỗi thì $$c_1 \oplus \dots \oplus c_n = 0$$, còn nếu có lỗi thì tổng này sẽ bằng 1. Mã này gọi là kiểm tra tính chẵn lẻ[^7].

Mã nhị phân tuyến tính độ dài $$n$$ là tập hợp các véc-tơ nhị phân độ dài $$n$$ sao cho tổng hai véc-tơ bất kỳ của chúng theo mô-đun 2 cũng thuộc mã. Số các số 1 trong tổng của hai véc-tơ theo mô-đun 2 chính là khoảng cách giữa chúng. Mã nhị phân tuyến tính có thể coi là không gian véc-tơ trên trường $$\{0, 1\}$$ từ hai phần tử. Chiều của không gian này được gọi là chiều của mã. Phần đơn giản nhất về lý thuyết mã nhị phân tuyến tính chẳng qua là phát biểu lại những định lý của đại số tuyến tính. Các bài toán 9, 10 dưới đây chính là về mã tuyến tính (và chiều của chúng).

Ta có thể xét không chỉ mã nhị phân mà là mã $$q$$-phân với $$q > 2$$. Khoảng cách giữa hai véc-tơ $$q$$-phân $$x, y$$ là số $$\rho(x, y)$$ các tọa độ mà ở đó hai véc-tơ này không trùng nhau. Định nghĩa này trùng với định nghĩa ta đã đưa ra trên đây, và với định nghĩa này ta cũng có bất đẳng thức tam giác $$\rho(x, y) \leqslant \rho(x, z) + \rho(z, x)$$. Khoảng cách mã, cũng như trong trường hợp nhị phân, là khoảng cách nhỏ nhất giữa các véc-tơ mã phân biệt.

Nếu như mã có khoảng cách mã $$d = 2t + 1$$, thì nó có thể sửa đến $$t$$ lỗi. Thật vậy, nếu như trong quá trình truyền từ mã $$x$$ xảy ra $$t$$ lỗi thì ta nhận được từ $$x'$$ đã bị biến dạng với $$\rho(x', x) = t$$. Theo từ $$x'$$ ta có thể phục hồi lại từ $$x$$ một cách duy nhất, vì nếu như từ hai từ mã khác nhau $$x, y$$ ta thu được cùng một từ biến dạng với không quá $$t$$ lỗi $$x' = y' = z$$ thì theo bất đẳng thức tam giác ta có

$$2t + 1 = d \leqslant d(x, y) \leqslant d(x, z) + d(z, y) \leqslant t + t = 2t,$$

mâu thuẫn. Phục hồi từ mã theo từ đã bị biến dạng được gọi là giải mã[^8].

Nếu như khoảng cách mã bằng $$d$$, thì mã có thể phát hiện được $$d - 1$$ lỗi (nếu như từ nhận được là từ mã thì không có lỗi xảy ra, vì để thu được một từ mã khác phải có ít nhất $$d$$ lỗi, mà theo giả thiết thì chỉ có tối đa $$d - 1$$ lỗi, nếu từ nhận được không phải là từ mã thì đã có lỗi xảy ra).

Một vấn đề được quan tâm là với $$n, d$$ cho trước tìm mã $$q$$-phân có lực lượng[^9] lớn nhất độ dài $$n$$ và khoảng cách $$d$$. Gọi lực lượng của nó là $$m_q(n, d)$$. Với $$d$$ lẻ bất kỳ, $$d = 2t + 1$$ ta dễ dàng thu được cận trên sau đây (từ đó suy ra lời giải cho phần đầu của bài toán 3 và mục c của bài toán 4).

**Định lý 1 (Cận Hemming – Rao[^10], cận của sắp xếp cầu).** *Với mọi $$n, q, d$$*

$$m_q(n, d) \leqslant \frac{q^n}{\displaystyle\sum_{i=0}^{t}\binom{n}{i}(q - 1)^i}.$$

*Nói riêng trong trường hợp $$q = 2$$*

$$m_2(n, d) \leqslant \frac{2^n}{\displaystyle\sum_{i=0}^{t}\binom{n}{i}}.$$

**Lời giải.** Ta chỉ cần xét các quả cầu bán kính $$t$$ với tâm tại các từ mã và chú ý rằng chúng không giao nhau, và mỗi một quả cầu gồm

$$\sum_{i=0}^{t}\binom{n}{i}(q - 1)^i,$$

bộ (mỗi một bộ trong quả cầu hoàn toàn được xác định bởi không quá $$t$$ vị trí mà nó khác với tâm, và giá trị ở mỗi vị trí có $$q - 1$$ cách chọn). Vậy tổng số các từ trong tất cả các quả cầu bằng

$$m_q(n, d)\sum_{i=0}^{t}\binom{n}{i}(q - 1)^i,$$

nhưng số này không thể vượt quá $$q^n$$ - là số tất cả các từ $$q$$-phân, từ đó suy ra bất đẳng thức cần chứng minh.

Mã mà ở đó cận trên này đạt được được gọi là hoàn hảo (hay là xếp kín, vì nó tạo ra một cách phủ hoàn hảo hình lập phương $$q$$-phân nhiều chiều bằng các quả cầu).

Cận dưới của sắp xếp cầu được đưa ra bởi Hilbert[^11].

**Định lý 2.** *Với mọi $$n, q, d$$*

$$m_q(n, d) \geqslant \frac{q^n}{\displaystyle\sum_{i=0}^{d-1}\binom{n}{i}(q - 1)^i}.$$

*Nói riêng trong trường hợp $$q = 2$$*

$$m_2(n, d) \geqslant \frac{2^n}{\displaystyle\sum_{i=0}^{d-1}\binom{n}{i}}.$$

**Lời giải.** Xét mã cực đại với khoảng cách $$d$$ (lực lượng của nó theo định nghĩa bằng $$m_q(n, d)$$) và xây dựng quả cầu bán kính $$d - 1$$ có tâm tại các từ mã. Theo như lập luận ở trên thì mỗi quả cầu như vậy chứa

$$\sum_{i=0}^{d-1}\binom{n}{i}(q - 1)^i,$$

bộ mã. Hợp của tất cả các quả cầu này sẽ phủ toàn bộ hình lập phương $$q$$-phân (nếu một đỉnh nào đó không được phủ thì nó sẽ nằm ở khoảng cách không nhỏ hơn $$d$$ đến tất cả các từ mã, như vậy ta có thể bổ sung nó vào mã mà không làm tăng khoảng cách, mâu thuẫn với tính cực đại của mã). Vì vậy

$$m_q(n, d)\sum_{i=0}^{d-1}\binom{n}{i}(q - 1)^i \geqslant q^n,$$

từ đó suy ra đánh giá mà ta cần[^12].

Ý tưởng chứng minh cận sắp xếp cầu từ lâu đã được biết đến trong hình học[^13] và cũng được sử dụng trong lý thuyết xấp xỉ[^14]. Những ý tưởng này từ lâu cũng được sử dụng trong các bài toán olympic.

**Bài toán 7.** *Chứng minh rằng ta có thể đặt ít nhất 74 đồng xu bán kính 1 lên bàn chữ nhật kích thước $$12 \times 22$$.*

**Bài toán 8 (Câu hỏi 1, MMO 1958, vòng 2, 8.5, 9.4.).** *Gọi $$a$$ là số lớn nhất các hình tròn đường kính 1 không giao nhau nằm trong đa giác $$M$$, $$b$$ là số nhỏ nhất các đường tròn bán kính 1 phủ kín toàn bộ đa giác $$M$$ và $$c$$ là số lớn nhất các đường tròn bán kính 1 không giao nhau, có tâm nằm bên trong đa giác $$M$$. Số nào lớn hơn? $$a$$ hay $$b$$? $$b$$ hay $$c$$?*

**Bài toán 9 (MMO 1980, 9.2).** *Trên bảng điều khiển có một số nút mà nhờ đó ta có thể điều khiển bảng điện. Khi nhất một nút bất kỳ thì một số bóng đèn trên bảng sẽ đảo trạng thái (tắt thành bật, bật thành tắt). Với mỗi nút sẽ có bộ bóng đèn liên quan đến nó, trong đó các bộ bóng đèn có thể giao nhau). Chứng minh rằng số các trạng thái có thể của bảng là một lũy thừa của 2. (Hai trạng thái của bảng được gọi là khác nhau nếu chúng khác nhau ở trạng thái của ít nhất một bóng đèn).*

**Bài toán 10.** *Tiểu ban thiết lập $$N$$ danh sách. Người ta thấy rằng nếu lấy hai danh sách bất kỳ trong $$N$$ danh sách này hợp lại, rồi xóa đi những người có ở trong cả hai danh sách thì ta được một danh sách thứ ba cũng nằm trong $$N$$ danh sách nói trên. Chứng minh rằng $$N = 2^k - 1$$ với số nguyên dương $$k$$ nào đó.*

## 3. Cận cho các mã với khoảng cách lớn

> *Thế nhưng mọi cố gắng tìm chìa khóa để giải mã đều dẫn đến thất bại, và khi đó Smit hiểu rằng ngay từ đầu anh ta đã đi theo một hướng sai.*
>
> John Glasby, *"Chiếc gương đen"*.

Với các mã nhị phân trong trường hợp khoảng cách lớn thì đánh giá ở định lý 1 là rất thô và ta có thể làm mạnh một cách đáng kể. Ta có các mệnh đề sau

**Bổ đề 1.** *Ta có bất đẳng thức $$m(n, d) \leqslant 2m(n - 1, d)$$.*

Thật vậy, ở mã có lực lượng $$m(n, d)$$ sẽ không ít hơn một nửa từ mã có thành phần thứ $$n$$ giống nhau (bằng 0 hay bằng 1). Nếu như ta bỏ thành phần này đi thì được mã có lực lượng không nhỏ hơn $$\frac{m(n, d)}{2}$$ với khoảng cách không nhỏ hơn $$d$$.

**Bổ đề 2.** *Nếu $$d$$ lẻ thì $$m(n, d) = m(n + 1, d + 1)$$.*

Ta bổ sung vào mỗi từ của mã cực đại độ dài $$n$$ và khoảng cách $$d$$ thêm một thành phần để trọng lượng của từ thu được là chẵn (ta xét mã mở rộng). Lực lượng của mã không thay đổi, nhưng khoảng cách giữa hai từ bất kỳ sẽ chẵn. Vì khoảng cách này không giảm nên nó sẽ không nhỏ hơn $$d + 1$$ (và sẽ bằng $$d + 1$$ ở chỗ mà trước đó bằng $$d$$). Từ đây suy ra $$m(n, d) \leqslant m(n + 1, d + 1)$$.

Ngược lại, giả sử ta có mã lực lượng $$m(n + 1, d + 1)$$. Ta xét trong mã này hai từ có khoảng cách $$d + 1$$ và xét thành phần mà ở đó hai từ khác nhau. Ta bỏ thành phần này ở tất cả các từ thì được mã có lực lượng $$m(n + 1, d + 1)$$ có độ dài $$n$$ và khoảng cách $$d + 1 - 1 = d$$. Nghĩa là $$m(n, d) \geqslant m(n + 1, d + 1)$$, từ đó suy ra đẳng thức cần chứng minh.

**Định lý 3 (Cận Plotkin[^15]).** *Với*

1) *Với $$2d > n \geqslant d$$ thì*

$$m(n, d) \leqslant 2\left[\frac{d}{2d - n}\right].$$

2) *$$n = 2d$$ ta có bất đẳng thức $$m(n, d) \leqslant 2n$$.*

3) *$$d$$ lẻ và $$2d + 1 > n \geqslant d$$ thì*

$$m(n, d) \leqslant 2\left[\frac{d + 1}{2d + 1 - n}\right].$$

4) *$$n = 2d + 1$$ ta có bất đẳng thức $$m(n, d) \leqslant 2n + 2$$.*

Xét mã cực đại lực lượng $$m = m(n, d)$$ với khoảng cách $$d$$. Ta đánh giá tổng $$R$$ các khoảng cách đôi một giữa các từ của nó. Hiển nhiên $$R \geqslant \frac{dm(m-1)}{2}$$, và dấu bằng chỉ xảy ra với các mã đẳng cự (mã có khoảng cách đôi một giữa các từ bằng nhau). Gọi $$h_i$$ là số các từ mã mà thành phần thứ $$i$$ bằng 1 thì $$R = \sum_{i=1}^n h_i(m - h_i)$$, (số các cặp từ khác nhau ở thành phần thứ $$i$$ bằng $$h_i(m - h_i)$$). Theo bất đẳng thức giữa trung bình cộng và trung bình nhân $$h_i(m - h_i) \leqslant \frac{m^2}{4}$$, do đó với $$h_i$$ nguyên, ta có

$$h_i(m - h_i) \leqslant \left[\frac{m^2}{4}\right], \quad R \leqslant n\left[\frac{m^2}{4}\right].$$

Như vậy $$\frac{dm(m-1)}{2} \leqslant \frac{nm^2}{4}$$. Nghĩa là với $$2d > n$$, nếu $$m$$ lẻ thì ta có $$m \leqslant \frac{2d}{2d - n} \leqslant 2\left[\frac{d}{2d - n}\right]$$, còn nếu $$m$$ chẵn thì

$$m + 1 \leqslant \frac{2d}{2d - n} \leqslant 2\left[\frac{d}{2d - n}\right].$$

(Chú ý: trong bản gốc ghi nhầm "$$m$$ lẻ... còn nếu $$m$$ lẻ thì..." — với trường hợp $$m$$ chẵn ta dùng $$\left[\frac{m^2}{4}\right] = \frac{m^2}{4}$$, còn $$m$$ lẻ dùng $$\left[\frac{m^2}{4}\right] = \frac{m^2-1}{4}$$, suy ra $$m+1 \leqslant \frac{2d}{2d-n}$$.)

Với $$2d = n$$ ta có theo bổ đề 1 thì

$$m = m(2d, d) \leqslant 2m(2d - 1, d) \leqslant 4\left[\frac{d}{2d - (2d - 1)}\right] = 4d = 2n.$$

Nếu $$d$$ lẻ thì với $$2d + 1 > n$$, theo bổ đề 2 ta có

$$m(n, d) = m(n + 1, d + 1) \leqslant 2\left[\frac{d + 1}{2d + 1 - n}\right],$$

còn với $$2d + 1 = n$$ thì

$$m = m(2d + 1, d) = m(2d + 2, d + 1) \leqslant 4(d + 1) = 2(n + 1).$$

V.I. Levenstein[^16] chứng minh (xem ví dụ [6, 7, 14]) được rằng dấu bằng ở các bất đẳng thức xảy ra khi và chỉ khi tồn tại ma trận Hadamard bậc $$n$$ chia hết cho 4 bất kỳ. Về ma trận Hadamard xem mục 3.1.

**Bài toán 11 (Dựa trên MMO 1993, 10.5).** *Trong bảng phân loại các loài thực vật được mô tả bởi 100 dấu hiệu nhị phân. Bảng phân loại được gọi là tốt nếu như hai loài thực vật bất kỳ khác nhau ở nhiều hơn một nửa dấu hiệu. Chứng minh rằng ở một bảng phân loại tốt có không quá a) 50 loài thực vật b) 34 loài thực vật.*

**Bài toán 12.** *Trong bảng phân loại các loài thực vật được mô tả bởi 128 dấu hiệu nhị phân. Bảng phân loại được gọi là đúng nếu hai loài thực vật bất kỳ khác nhau ở không quá một nửa dấu hiệu. Chứng minh rằng trong một bảng phân loại đúng có không quá 256 loài thực vật và hãy chứng tỏ rằng tồn tại một bảng phân loại có đúng 256 loài thực vật.*

**Bài toán 13 (MMO 1948, vòng 2, lớp 9-10, bài 4).** *i) Từ một điểm trong không gian 3 chiều có thể kẻ nhiều nhất bao nhiêu tia sao cho góc giữa hai tia bất kỳ đều tù?*

*(ii) Ta nói hai bộ $$(a_1, \dots, a_n)$$ và $$(b_1, \dots, b_n)$$ độ dài $$n$$ tạo với nhau một "góc tù" nếu*

$$a_1b_1 + \dots + a_nb_n < 0.$$

*Chứng minh rằng nếu hai bộ bất kỳ từ $$m$$ bộ đều tạo thành một góc tù thì $$m \leqslant n + 1$$.*

**Bài toán 14 (ASO 1970, 9.4).** *Từ các chữ số 1 và 2 tạo ra 5 số có $$n$$ chữ số sao cho hai số bất kỳ giống nhau ở đúng $$m$$ vị trí, nhưng không có vị trí nào mà ở đó cả 5 số đều giống nhau. Chứng minh rằng $$\frac{2}{5} \leqslant \frac{m}{n} \leqslant \frac{3}{5}$$.*

**Bài toán 15.** *Có $$N = 2k + 1$$ số có $$n$$ chữ số tạo thành từ các chữ số 0 và 1 sao cho hai số bất kỳ trùng nhau ở đúng $$m$$ vị trí. Chứng minh rằng $$\frac{m}{n} \leqslant \frac{N+1}{2N}$$, còn nếu $$N = 2k$$ thì $$\frac{m}{n} \leqslant \frac{N}{2(N-1)}$$.*

**Bài toán 16.** *Có $$N$$ số có $$n$$ chữ số được tạo thành từ các chữ số 0 và 1, trong đó không có vị trí nào mà ở đó tất cả các số đều giống nhau. Chứng minh rằng $$\frac{m}{n} \geqslant \frac{2}{N}$$.*

### 3.1. Ma trận Hadamard

> *Bảng đồ vàng bây giờ bị thủng lỗ chỗ, như là miếng pho mát Thụy Sĩ. Chúng nằm ở các nút của lưới tọa độ của ngài Descartes, nhưng không phải nút nào cũng bị đóng. Kết quả là một sự kết hợp lạ lùng của quy tắc và ngẫu nhiên, có lẽ đây là một đoạn văn được in rõ ràng nhưng đã được mật mã hóa.*
>
> Neal Stephenson, *"Hệ thống của thế giới"*.

Jacques Hadamard (nhà toán học xuất chúng người Pháp, 1865 – 1963) đã đi đến khái niệm ma trận này khi giải bài toán tối ưu: Trong tất cả các ma trận $$n \times n$$ với các phần tử có trị tuyệt đối không vượt quá 1, tìm ma trận có định thức lớn nhất. Kết quả là nếu $$n$$ là bội của 4 (hay bằng 2) thì ma trận như vậy sẽ được tạo thành từ các phần tử bằng $$\pm 1$$, trong đó tích vô hướng của hai dòng bất kỳ (phân biệt) và hai cột bất kỳ bằng 0. Ta hiểu tích vô hướng của hai véc-tơ $$x = (x_1, \dots, x_n)$$ và $$y = (y_1, \dots, y_n)$$ là đại lượng $$x_1y_1 + \dots + x_ny_n$$. Các véc-tơ có tích vô hướng bằng 0 được gọi là vuông góc. Ma trận với tính chất vừa nêu được gọi là ma trận Hadamard. Dễ dàng chứng minh được rằng việc đổi dấu tất cả các phần tử trên một dòng bất kỳ sẽ biến một ma trận Hadamard thành một ma trận Hadamard khác[^17]. Điều tương tự cũng đúng cho các cột. Vì vậy đôi khi trong định nghĩa ma trận Hadamard người ta bổ sung thêm điều kiện dòng trên cùng và cột tận cùng bên trái chứa toàn số 1.

Từ điều kiện vuông góc của một dòng bất kỳ với dòng trên cùng gồm toàn số 1 suy ra trong tất cả các dòng còn lại số các số 1 bằng số các số $$-1$$, và nghĩa là $$n$$ chẵn. Trong lý thuyết mã người ta sử dụng các ma trận thu được từ ma trận Hadamard bằng cách thay $$-1$$ bằng 0. Thay 1 và 0 bằng bé trai và bé gái và giải bài toán 18, bạn đọc dễ dàng chứng minh được rằng nếu kích thước của ma trận Hadamard $$n > 2$$ thì $$n$$ là bội của 4.

Để xây dựng ma trận Hadamard người ta đã nghĩ ra các phương pháp rất thông minh, nhưng giả thuyết rằng với mọi $$n$$ là bội số của 4 tồn tại ma trận Hadamard bậc $$n$$ vẫn chưa được chứng minh.

Ta đưa ở đây các xây dựng đơn giản nhất các ma trận Hadamard, cho phép xây dựng chúng với $$n = 2^k$$. Với $$n = 2$$, hiển nhiên ma trận Hadamard có dạng

$$A_2 = \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}.$$

Nếu ma trận $$A_{2^k}$$ kích thước $$2^k \times 2^k$$ đã được dựng, thì ma trận $$A_{2^{k+1}}$$ có thể được tạo thành từ 4 block kích thước $$2^k \times 2^k$$ như sau

$$A_{2^{k+1}} = \begin{pmatrix} A_{2^k} & A_{2^k} \\ A_{2^k} & -A_{2^k} \end{pmatrix}.$$

**Bài toán 17.** *Chứng minh bằng quy nạp rằng dãy các ma trận được xây dựng như ở trên đúng là các ma trận Hadamard[^18].*

Bây giờ độc giả có thể dễ dàng giải quyết mục cuối cùng của bài toán 12.

**Bài toán 18 (ASO 1983, 9.5).** *Nhóm trẻ của một nhà trẻ xếp thành từng cặp nối đuôi nhau. Hơn nữa, trong mỗi cột số bé trai bằng số bé gái và số cặp mà ở đó có 1 bé trai, 1 bé gái bằng số các cặp còn lại. Chứng minh rằng số trẻ trong nhóm chia hết cho 8.*

**Bài toán 19 (MMO 1959, vòng 2, 7.5).** *Cho các số $$x_i = \pm 1$$, $$i = 1, \dots, n$$. Chứng minh rằng nếu $$x_1x_2 + x_2x_3 + \dots + x_{n-1}x_n + x_nx_1 = 0$$, thì $$n$$ chia hết cho 4.*

**Bài toán 20 (MMO 1971, vòng 2, 10.1).** *Ở đỉnh của một $$n$$-giác đều ta viết các số 1 hoặc $$-1$$. Nếu như xoay đa giác đều một góc $$\frac{2k\pi}{n}$$, $$k = 1, \dots, n - 1$$, nhân các số ở các đỉnh trùng nhau và cộng tất cả các tích đó lại thì kết quả sẽ là 0. Chứng minh rằng $$n$$ là bình phương của một số nguyên.*

Trong bài toán 20[^19], bây giờ thì ta có thể đoán được, thực chất là nói về ma trận Hadamard, và đúng hơn là các ma trận Hadamard với điều kiện bổ sung hoán vị vòng quanh. Trong cuộc thi học sinh được đề nghị tìm tất cả các ma trận như vậy. Ban giám khảo cũng không có lời giải cho bài toán này, và bài toán được đặt tên *"Bài toán Zelevinsky"*[^20]. Trước đó bài toán này đã được biết đến như bài toán Raser về ma trận Hadamard vòng quanh. Bài toán này cho đến nay vẫn chưa có lời giải.

### 3.2. Mã đẳng cự đồng trọng

Dưới thuật ngữ này là một khái niệm đơn giản, trong đó thực chất là nói về bài toán sau (được xem xét trong [4]).

**Bài toán 21.** *Cho 10 tập hợp 4 phần tử, hơn nữa hợp của hai tập hợp bất kỳ có đúng 7 phần tử. Hỏi rằng hợp của 10 tập hợp này có thể có bao nhiêu phần tử? Đồng thời hãy chỉ ra tất cả các trường hợp có thể.*

Đáp số: $$1 + 3 \cdot 10 = 31$$ và $$1 + 3 + 3^2 = 13$$.

Giả sử hợp của các tập hợp này gồm $$m$$ phần tử. Ta cho tương ứng mỗi một tập hợp này với một bộ gồm các số 0 và số 1 với 4 số 1 ở các vị trí tương ứng với các phần tử của tập hợp đã cho, ta được tập hợp đỉnh của hình lập phương nhị phân $$m$$-chiều, nằm ở lớp thứ tư (tức là có trọng lượng bằng 4). Điều kiện bài toán có nghĩa là khoảng cách giữa các đỉnh này bằng 7 (thực ra khoảng cách đối xứng giữa hai tập 4 phần tử có hợp bằng 7 là $$7 - 1 = 6$$). Mã, nằm trong cùng một lớp, tức là từ các bộ có trọng lượng bằng nhau được gọi là đồng trọng, còn mã mà khoảng cách giữa hai từ mã bất kỳ bằng nhau, được gọi là đẳng cự. Bài toán mô tả tất cả các mã đẳng cự đồng trọng khá phức tạp.

**Bài toán 22.** *Chứng minh rằng mã đẳng cự tối đại chiều dài $$n = q^2 + q + 1$$ với trọng $$q + 1$$ và khoảng cách $$2q + 1$$ có lực lượng không quá $$q^2 + q + 1$$. Dấu bằng xảy ra khi và chỉ khi tồn tại mặt phẳng xạ ảnh bậc $$q$$.*

## Tài liệu

[1] Берлекэмп Э. Р. Алгебраическая теория кодирования. М.: Мир, 1971.

[2] Васильев Н. Б., Егоров А. А. Задачи Всесоюзных математических олимпиад. М.: Наука, 1988.

[3] Гальперин Г. А., Толпыго А. К. Московские математические олимпиады. М.: Просвещение, 1986.

[4] Гашков С. Б. Разностные множества, конечные геометрии, матрицы Заранкевича и экстремальные графы // Математическое просвещение. Сер. 3. Вып. 21. М.: МЦНМО, 2017. С. 145–185.

[5] Гашков С. Б. Графы-расширители и их применения в теории кодирования // Математическое просвещение. Сер. 3. Вып. 13. М.: МЦНМО, 2009. С. 104–126.

[6] Левенштейн В. И. Элементы теории кодирования // Дискретная математика и математическая кибернетика. Т. 1. М.: Наука, 1974.

[7] Мак-Вильямс Ф. Дж., Слоэн Н. Дж. А. Теория кодов, исправляющих ошибки. М.: Связь, 1979.

[8] Прасолов В. В. и др. Московские математические олимпиады 1935–1957 гг. М.: МЦНМО, 2010. Коды и олимпиады 173.

[9] Прасолов В. В. и др. Московские математические олимпиады 1958–1967 гг. М.: МЦНМО, 2013.

[10] Бегунц А. В. и др. Московские математические олимпиады 1981–1992 гг. М.: МЦНМО, 2017.

[11] Фёдоров Р. М. и др. Московские математические олимпиады 1993–2005 гг. / 3-е изд. М.: МЦНМО, 2017.

[12] Садовничий В. А., Григорьян А. А., Конягин С. В. Задачи студенческих математических олимпиад. М.: МГУ, 1987.

[13] Сидельников В. М. Теория кодирования. М.: Физматлит, 2008.

[14] Таранников Ю. В. Комбинаторные свойства дискретных структур и приложения к криптологии. М.: МЦНМО, 2011.

[15] Фейеш Тот Л. Расположения на плоскости, на сфере и в пространстве. М.: Физматгиз, 1958.

[16] Холл М. Комбинаторика. М.: Мир, 1970.

[17] Чашкин А. В. Дискретная математика. М.: Академия, 2012.

[18] Guruswami V., Sudan M. Improved decoding of Reed – Solomon and algebraicgeometric codes // IEEE Trans. Inform. Theory. 1999. Vol. 45. P. 1757–1767.

[19] Winkler P. Mathematical puzzles: a connoisseur's collection. Natick, USA: Taylor and Francis Inc., 2004.

[^1]: MMO: Moscow Mathematical Olympiad, ASO: All Soviet Union Olympiad, ARO: All Russian Olympiad.
[^2]: Bài toán này được lấy từ cuốn sách về Toán học giải trí, xuất bản vào thế kỷ XIX bởi nhà toán học người Pháp Edouard Lucas (1842-1891), tác giả của nhiều bài toán và định lý đẹp.
[^3]: K. Zarankevic (1902-1959) – nhà toán học người Ba Lan, công bố bài toán về chủ đề này vào những năm 50 của thế kỷ XX. Bản thân định lý này xuất hiện lần đầu tiên trong các bài báo của nhà toán học Hungary Paul Erdos (1913-1996). Một số bài toán là trường hợp riêng của định lý này xuất hiện trong [4].
[^4]: Từ giờ về sau, ta ký hiệu $$\binom{x}{y}$$ là số tổ hợp chập $$y$$ từ $$x$$ phần tử.
[^5]: Mã $$C$$ có thể coi là tập con của tập hợp các đỉnh của hình lập phương nhị phân $$n$$ chiều $$B^n = \{0, 1\}^n$$.
[^6]: Theo định nghĩa $$x_1 \oplus \dots \oplus x_n$$ bằng số dư khi chia tổng $$x_1 + \dots + x_n$$ cho 2. Tổng theo mô-đun 2 chỉ khác với tổng bình thường ở đẳng thức $$1 \oplus 1 = 0$$.
[^7]: Người ta thường dùng mã này để kiểm tra tính toàn vẹn của thông tin. Nó cho biết là có lỗi xảy ra, nhưng không tìm được lỗi ở đâu và không sửa lỗi.
[^8]: Giải mã là một quá trình không đơn giản và tiếp theo ta sẽ không nói về quá trình này.
[^9]: Lực lượng của mã là số phần tử của mã đó.
[^10]: Richard Hamming (1915 – 1998) - nhà toán học người Mỹ, Calyampudi Radhakrishna Rao (1920) - chuyên gia toán thống kê người Ấn Độ.
[^11]: Edgar Gilbert (1923 – 2013) - chuyên gia nổi tiếng người Mỹ về toán rời rạc. Không nhầm ông với nhà toán học vĩ đại người Đức David Hilbert (1862 – 1943).
[^12]: Nhà toán học Xô viết R.R. Varshamov (1927 – 1999) đã làm mạnh kết quả này một chút cho mọi mã tuyến tính, vì vậy cận này còn được gọi là cận Varshamov-Hilbert.
[^13]: Bất đẳng thức Blichfeldt cho mật độ của sắp xếp khối cầu trong không gian, xem [15].
[^14]: Dùng để thiết lập bất đẳng thức giữa Entropy và dung lượng của không gian metric.
[^15]: M. Plotkin – chuyên gia người Mỹ về lý thuyết mã, người đã chứng minh định lý này vào khoảng những năm 1960.
[^16]: Vladimir Iosifovic Levenstein (1935–2017) - chuyên gia nổi tiếng người Nga về lý thuyết mã.
[^17]: Chỉ đừng quên kiểm tra tính trực giao của các cột.
[^18]: Trước Hadamard thì J. Sylvester (1814 – 1897) đã đề xuất cách xây dựng này, vì thế các ma trận này có thể gọi là ma trận Hadamard – Sylvester.
[^19]: Bài toán 19 thực chất là phương án đơn giản hóa của bài toán 20 và gần với bài toán 18.
[^20]: Người đề xuất bài toán này là nhà toán học nổi tiếng A.V. Zelevinsky (1953 – 2013), trước đó đã từng đạt huy chương toán quốc tế và lúc đó là sinh viên năm thứ hai.
