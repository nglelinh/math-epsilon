---
layout: epsilon_article
issue_slug: "so-07"
slug: "02-bat-dang-thuc-kieu-shannon-va-vai-ung-dung"
section: "Toán học hiện đại"
title: "Bất đẳng thức kiểu Shannon và vài ứng dụng"
author: "Ngô Quang Hưng"
pages: "7–22"
year: 2016
lang: vi
permalink: /epsilon/so-07/bat-dang-thuc-kieu-shannon-va-vai-ung-dung/
---

*Ngô Quang Hưng (Đại học Buffalo, Mỹ)*

> Entropy là khái niệm cơ bản của lý thuyết thông tin, có cực kỳ nhiều ứng dụng, cả lý thuyết lẫn thực hành. Bài này mô tả cơ bản khái niệm entropy, các bất đẳng thức entropy của Shannon, và vài ứng dụng của chúng. Một thông điệp của bài là, ta có thể chứng minh nhiều bất đẳng thức tổ hợp bằng cách áp dụng các bất đẳng thức cơ bản của Shannon.

## 1. Entropy

Trong toàn bài viết này ta sẽ chỉ xét các biến $$X$$ trong một miền $$\mathcal{X}$$ rời rạc. Ví dụ $$X$$ là con số của mặt ngửa của con xúc xắc nếu ta ném bừa nó xuống bàn, hay $$X$$ là lương tháng tính bằng cent của một người Mỹ chọn ngẫu nhiên. Entropy là hàm số cho ta biết “lượng thông tin” chứa trong một biến $$X$$ như vậy. Làm thế nào để định nghĩa cái gọi là “lượng thông tin”? Shannon [15] bắt đầu bằng một số quan sát mà hàm này phải thỏa mãn, và đi đến kết luận rằng hàm duy nhất thỏa mãn các tính chất này là hàm

$$H[X] = \sum_{x \in \mathcal{X}} \operatorname{Prob}[X = x] \log_b \frac{1}{\operatorname{Prob}[X = x]}.$$

Trong đó, $$b$$ là một hằng số $$> 1$$ nào đó. Trong toán rời rạc và toán máy tính thì ta thường chọn $$b = 2$$, khi đó ta có entropy nhị phân, dùng để đo tổng số “bits” thông tin của một biến ngẫu nhiên. Các tính chất mà Shannon đưa ra có thể xem là một hệ “tiên đề” cho hàm đo lượng thông tin, và ông chứng minh rằng hàm entropy trên là hàm duy nhất thỏa các tiên đề này. Khinchin [10] đưa ra một hệ thống tiên đề khác với các tiên đề đầu tiên của Shannon, và đi đến cùng kết luận hàm $$H[X]$$ ở trên. Thay đổi cơ sở từ $$2$$ đến số $$b$$ nào đó chỉ có tác động co dãn hàm Shannon entropy với một hằng số $$\log_b 2$$, do đó chúng ta chỉ (cần) xét $$b = 2$$ trong bài này.

Thay vì chép lại các tiên đề của Shannon và chứng minh rằng $$H[X]$$ là hàm duy nhất thỏa mãn chúng, ta làm điều ngược lại, đơn giản hơn: ta kiểm tra xem cái hàm $$H[X]$$ định nghĩa ở trên có thỏa mãn các tính chất mang tính trực quan của cái gọi là “lượng thông tin” hay không. Qua quá trình kiểm chứng này ta sẽ thấy rằng rất nhiều tính chất của entropy có thể suy ra được bằng trực quan dù chưa biết chứng minh. Entropy là một khái niệm rất dễ hiểu, không phải như một số sách viết khó hơn cần thiết.

![Hình 2.1: Entropy của biến Bernoulli X trên phân bố với tham số p.](/public/epsilon/so-07/figures/fig02-1.svg)

### 1.1. Lượng thông tin là mức khó đoán hay độ hỗn loạn

Có một quan sát đơn giản nhưng có thể không trực quan lắm, là “lượng thông tin” nên được hiểu là “tính khó đoán” của biến ngẫu nhiên.[^1] Ví dụ, nếu ta ném một đồng xu mà xác suất ra mặt ngửa ($$X = 1$$) bằng $$1$$, và xác suất ra mặt sấp ($$X = 0$$) bằng $$0$$. Thì, biến $$X$$ có “lượng thông tin” bằng $$0$$. Tại vì, có ném đồng xu này một tỉ lần thì ta cũng có kiến thức bằng với khi không ném. Trong trường hợp này:

$$H[X] = \operatorname{Prob}[X = 1] \log_2 \frac{1}{\operatorname{Prob}[X = 1]} + \operatorname{Prob}[X = 0] \log_2 \frac{1}{\operatorname{Prob}[X = 0]} = 0,$$

tại vì $$\lim_{x \to 0} x \log(1/x) = 0$$. Lý luận tương tự thì khi đồng xu hoàn toàn công bằng, với xác suất sấp ngửa bằng $$1/2$$, thì “lượng thông tin” của $$X$$ phải là cao nhất. Nói tóm lại, nếu xác suất ra mặt ngửa là $$p$$, thì hàm $$H[X]$$ trong trường hợp này phải tăng từ $$p = 0$$ đến $$p = 1/2$$ rồi giảm từ $$p = 1/2$$ xuống $$p = 1$$, và phải hoàn toàn đối xứng. Quả là như thế, nếu ta vẽ đồ thị của hàm

$$H[X] = p \log_2 \frac{1}{p} + (1 - p) \log_2 \frac{1}{1 - p}$$

thì ta có Hình 2.1. Người ta cũng viết $$H(p)$$ thay vì $$H[X]$$ trong biểu thức trên.

Có cách khác để kiểm chứng giả thiết “phân bố càng đều thì càng khó đoán”, nghĩa là “lượng thông tin” càng lớn. Giả sử $$\mathcal{X}$$ có $$N$$ phần tử $$x_1, \dots, x_N$$. Trong phân bố thứ nhất, thì $$\operatorname{Prob}[X = x_i] = p_i$$, $$\forall i \in [N]$$, trong đó $$p_1 + \cdots + p_N = 1$$ và $$p_i \ge 0$$, $$\forall i \in [N]$$. Trong phân bố thứ hai, phân bố đều, thì $$\operatorname{Prob}[X = x_i] = 1/N$$. Entropy của phân bố đều, dễ thấy, là $$\log_2 N$$. Ta cần kiểm chứng rằng

$$\sum_{i=1}^N p_i \log \frac{1}{p_i} \le \log N.$$

Để làm điều này, ta lưu ý rằng hàm $$f(x) = \log_2 x$$ là hàm lõm trong khoảng $$(0, \infty)$$. Do đó, theo bất đẳng thức Jensen

$$\sum_{i=1}^N p_i \log_2 \frac{1}{p_i} \le \log_2 \left(\sum_{i=1}^N p_i \frac{1}{p_i}\right) = \log_2 N.$$

![Hình 2.2: Một tập điểm 2 chiều, một điểm “nặng” 1/10.](/public/epsilon/so-07/figures/fig02-2.svg)

Gọi *giá đỡ*[^2] của một phân bố là tập các điểm mà phân bố đó có xác suất dương, thì ta vừa chứng minh điều sau đây:

**Bổ đề 1.** *Trong các phân bố có cùng giá đỡ hữu hạn gồm $$N$$ điểm, thì phân bố đều có entropy lớn nhất, bằng $$\log_2 N$$.*

Điều thứ hai ta cần kiểm chứng là định nghĩa của entropy không liên quan đến độ lớn của $$\mathcal{X}$$. Ví dụ, thay vì $$X \in \mathcal{X} = \{0, 1\}$$ ta có biến $$Y \in \mathcal{Y} = \{-10^9, 10^{90}\}$$ thì entropy của biến $$X$$ và biến $$Y$$ là giống nhau nếu $$\operatorname{Prob}[X = 0] = \operatorname{Prob}[Y = -10^9]$$. Tương tự như vậy, nếu ta có biến $$Z \in \mathcal{Z} = \{3, 5, 7, 100\}$$ sao cho

$$\begin{aligned}
\operatorname{Prob}[Z = 5] &= \operatorname{Prob}[X = 0] \\
\operatorname{Prob}[Z = 3] &= \operatorname{Prob}[X = 1] \\
\operatorname{Prob}[Z = 7] &= 0 \\
\operatorname{Prob}[Z = 100] &= 0.
\end{aligned}$$

Thì dễ thấy $$H[X] = H[Y] = H[Z]$$: tính khó đoán không phụ thuộc vào việc ta đang đoán ngày mai mưa hay nắng, hoặc giá chứng khoán tăng hay giảm, nếu như phân bố xác suất của chúng giống nhau. Trong ví dụ này thì giá đỡ của phân bố của $$Z$$ là tập $$\{3, 5\}$$ mặc dù miền biến thiên của nó có nhiều điểm hơn.

### 1.2. Entropy của các phân bố đa biến

Bây giờ ta xét trường hợp $$\mathcal{X}$$ là một tập các vectors và $$\mathbf{X}$$ là một vector ngẫu nhiên. Nhìn thoáng qua thì không có gì khác biệt: tập $$\mathcal{X}$$ vẫn là một tập các điểm rời rạc, và $$\mathbf{X}$$ lấy “giá trị” là một trong các điểm này theo một phân bố xác suất nào đó. Ví dụ, Hình 2.2 vẽ một tập $$\mathcal{X}$$ có 10 điểm cả thảy, và giả sử “cân nặng xác suất”[^3] của chúng là đúng $$1/10$$ cho mỗi điểm. Do biến ngẫu nhiên của ta là biến hai chiều, ta dùng ký tự đậm $$\mathbf{X}$$ để ký hiệu nó, và ký tự nhạt $$X, Y$$ để ký hiệu hai chiều của nó. Biến ngẫu nhiên $$\mathbf{X} = (X, Y) \in \mathcal{X}$$ được tạo ra bởi một *phân bố liên kết*[^4] của hai biến ngẫu nhiên $$X$$ và $$Y$$. Nếu mà ta không quan tâm gì đến các tọa độ $$X$$ và $$Y$$ thì việc $$\mathcal{X}$$ có nhiều chiều hay không là việc hoàn toàn không quan trọng.

Mọi thứ chỉ trở nên thú vị khi mà $$\mathcal{X}$$ là một tập hợp trên không gian nhiều chiều, và các tọa độ của chúng có sự liên hệ về mặt xác suất với nhau. Ví dụ, $$\mathcal{X}$$ có thể là tập các thanh niên trong độ tuổi lấy vợ, và các “tọa độ” của các thanh niên này bao gồm “cao” (hay không?), “to” (hay không?), “đen”, “hôi”, và “giỏi xác suất” hay không. Nếu chỉ nói về $$\mathcal{X}$$ là tập các thanh niên thì không thú vị lắm. Nhưng nếu ta tìm ra được rằng “cao to đen hôi” thì dễ lấy vợ, và “giỏi xác suất” thì khó lấy vợ, thì cuộc sống trở nên thú vị hơn.

Vẫn tiếp tục với ví dụ trong Hình 2.2: giả sử ta lấy một điểm $$\mathbf{X} = (X, Y)$$ bất kỳ từ phân bố đều, rồi hỏi xác suất $$X = 2$$ là bao nhiêu, thì dễ thấy rằng xác suất này bằng $$2/10$$, tại vì có hai điểm có $$X = 2$$ và mỗi điểm này được chọn với xác suất $$1/10$$. Phân bố của biến $$X$$ có cân nặng $$1/10, 2/10, 1/10, 5/10, 1/10$$, và nó được gọi là *phân bố ngoại biên*[^5] của $$X$$. Tổng quát hơn, khi ta có một phân bố đa chiều trên tập $$\mathcal{X}$$ các biến. Gọi $$\mathbf{Y} \subseteq \mathcal{X}$$ là một tập con các biến, thì ta có phân bố ngoại biên trên các biến (hay các tọa độ) $$\mathbf{Y}$$.

Entropy của một biến đa chiều được định nghĩa hệt như biến một chiều. Ví dụ:

$$H(X, Y) = \sum_{(x, y)} \operatorname{Prob}[X = x, Y = y] \log_2 \frac{1}{\operatorname{Prob}[X = x, Y = y]}.$$

Điều này khá hiển nhiên, vì chúng ta có thể xem $$\mathbf{X}$$ là biến “một chiều” được chọn ra từ tập các điểm $$\mathcal{X}$$. Sự kiện $$\{X = x, Y = y\}$$ chỉ là một cách viết khác của sự kiện $$\mathbf{X} = (x, y)$$. Trong ví dụ của Hình 2.2 thì $$H(X, Y) = \log_2 10$$. Câu hỏi thú vị hơn là entropy của phân bố ngoại biên của $$X$$, hoặc của $$Y$$, so với $$H(X, Y)$$ như thế nào? Về mặt trực quan mà nói thì có thêm biến ngẫu nhiên thì tính khó đoán phải tăng lên, nghĩa là ta hy vọng $$H[X] \le H[X, Y]$$. Chứng minh điều này tầm thường:

$$\begin{aligned}
H[X] &= \sum_x \operatorname{Prob}[X = x] \log_2 \frac{1}{\operatorname{Prob}[X = x]} \\
&= \sum_x \sum_y \operatorname{Prob}[X = x, Y = y] \log_2 \frac{1}{\operatorname{Prob}[X = x]} \\
&\le \sum_x \sum_y \operatorname{Prob}[X = x, Y = y] \log_2 \frac{1}{\operatorname{Prob}[X = x, Y = y]} \\
&= H[X, Y].
\end{aligned}$$

Tổng quát lên một cách tự nhiên, gọi $$\mathbf{X} = (X_1, \dots, X_n)$$ là một bộ các biến ngẫu nhiên trong miền $$n$$-chiều $$\mathcal{X}$$. Từ giờ trở đi, ta dùng $$\mathbf{x}$$ để ký hiệu một phần tử cụ thể của $$\mathcal{X}$$; nghĩa là $$\mathbf{x} = (x_1, \dots, x_n)$$. Thì entropy của $$\mathbf{X}$$ được định nghĩa là

$$H[\mathbf{X}] := \sum_{\mathbf{x} \in \mathcal{X}} \operatorname{Prob}[\mathbf{X} = \mathbf{x}] \log_2 \frac{1}{\operatorname{Prob}[\mathbf{X} = \mathbf{x}]}. \qquad (1.1)$$

Gọi $$S \subseteq [n]$$ là một tập chỉ số bất kỳ, thì $$\mathbf{X}_S$$ dùng để ký hiệu bộ $$(X_i)_{i \in S}$$ các biến ngẫu nhiên. Tương tự như vậy, $$\mathbf{x}_S$$ là một bộ các giá trị cụ thể của các biến đó. Ví dụ, $$\mathcal{X} = \mathbb{N}^n$$, thì $$\mathbf{X}_{\{1,3,7\}} = (X_1, X_3, X_7)$$ là bộ ba biến ngẫu nhiên, và $$\mathbf{x}_{\{1,3,7\}} = (x_1, x_3, x_7)$$ là một bộ ba số tự nhiên nào đó.

**Bổ đề 2.** *Gọi $$\mathbf{X}_{[n]}$$ là một biến ngẫu nhiên đa chiều, và $$S \subseteq T \subseteq [n]$$. Thì, $$H[\mathbf{X}_S] \le H[\mathbf{X}_T]$$.*

Lưu ý rằng trong bổ đề trên thì tất cả các biến đều đến từ cùng một phân bố liên kết. Chứ còn, nếu ta cho $$(X, Y)$$ đến từ một phân bố, và $$X$$ lại từ một phân bố hoàn toàn khác, thì không có gì đảm bảo $$H[X] \le H[X, Y]$$.

### 1.3. Entropy có điều kiện

Tính chất $$H[X] \le H[X, Y]$$ được gọi là *tính đơn điệu*[^6] của hàm entropy. Một cách khác để nghĩ về sự đơn điệu là thông qua khái niệm *entropy có điều kiện*[^7]. Đại lượng $$H[X, Y] - H[X]$$ hiểu nôm na là “lượng thông tin chứa trong hai biến $$X, Y$$ trừ đi lượng thông tin chứa trong biến $$X$$”. Như vậy, ta có thể hiểu nó là lượng thông tin chứa trong $$Y$$ sau khi đã biết thông tin về $$X$$. Từ đó, ta định nghĩa

$$H[Y \mid X] = H[X, Y] - H[X]$$

là entropy có điều kiện của $$Y$$ cho biết $$X$$.[^8] Nếu ta phải viết ra cụ thể một công thức cho entropy có điều kiện thì từ định nghĩa entropy $$(1.1)$$ ta có

$$\begin{aligned}
H[Y \mid X] &= H[X, Y] - H[X] \\
&= \sum_x \sum_y \operatorname{Prob}[X = x, Y = y] \log_2 \frac{1}{\operatorname{Prob}[X = x, Y = y]} \\
&\quad - \sum_x \operatorname{Prob}[X = x] \log_2 \frac{1}{\operatorname{Prob}[X = x]} \\
&= \sum_x \sum_y \operatorname{Prob}[X = x, Y = y] \log_2 \frac{1}{\operatorname{Prob}[X = x, Y = y]} \\
&\quad - \sum_x \sum_y \operatorname{Prob}[X = x, Y = y] \log_2 \frac{1}{\operatorname{Prob}[X = x]} \qquad (1.2) \\
&= \sum_x \sum_y \operatorname{Prob}[X = x, Y = y] \log_2 \frac{\operatorname{Prob}[X = x]}{\operatorname{Prob}[X = x, Y = y]} \\
&= \sum_x \sum_y \operatorname{Prob}[X = x, Y = y] \log_2 \frac{1}{\operatorname{Prob}[Y = y \mid X = x]}. \qquad (1.3)
\end{aligned}$$

Một số sách vở về lý thuyết thông tin dùng công thức này để định nghĩa entropy có điều kiện còn công thức $$H[Y \mid X] = H[X, Y] - H[X]$$ được gọi là *luật chuỗi*[^9] của entropy. Phát triển của chúng ta ở trên tự nhiên hơn, ít nhất là trong ngữ cảnh của bài này.

Trong không gian nhiều hơn hai chiều, như ta chứng minh ở trên nếu $$S \subseteq T \subseteq [n]$$ thì $$H[\mathbf{X}_S] \le H[\mathbf{X}_T]$$, và ta dùng đại lượng $$H[\mathbf{X}_T \mid \mathbf{X}_S] = H[\mathbf{X}_T] - H[\mathbf{X}_S]$$ để làm định nghĩa entropy có điều kiện của $$\mathbf{X}_T$$ cho biết $$\mathbf{X}_S$$. Lưu ý rằng, ta viết $$H[\mathbf{X}_T \mid \mathbf{X}_S]$$ chứ không phải là $$H[\mathbf{X}_{T \setminus S} \mid \mathbf{X}_S]$$. Viết kiểu này tiện hơn nhiều cho không gian nhiều chiều. Các biến trong $$\mathbf{X}_{T \cap S}$$ không ảnh hưởng gì đến giá trị entropy, tại vì các biến đó đã biết. Ví dụ, $$H[X, Y \mid X] = H[Y \mid X]$$. Để cho cụ thể hơn nữa, xét trường hợp $$S, T \subseteq [n]$$ bất kỳ, không nhất thiết là $$S$$ là tập con của $$T$$ hay ngược lại. Ta định nghĩa

$$H[\mathbf{X}_S \mid \mathbf{X}_T] = H[\mathbf{X}_{S \cup T}] - H[\mathbf{X}_T].$$

Dễ thấy định nghĩa này đồng nhất với tất cả những điều ta đã xét ở trên.

### 1.4. Thông tin tương hỗ

Tiếp tục quá trình “kiểm chứng” các tính chất của hàm entropy, ta lại xét hai biến ngẫu nhiên $$X$$ và $$Y$$. Ở phần trước, ta đã kiểm chứng được rằng “có thêm biến thì tính hỗn loạn càng tăng”: $$H[X] \le H[X, Y]$$. Thế còn điều ngược lại thì thế nào? Nếu ta đã biết $$X$$ thì sự hỗn loạn (hay tính khó đoán) của $$Y$$ có giảm đi hay không? Trực quan bảo là có, tại vì biết thêm càng nhiều thì tính khó đoán phải càng giảm. Cụ thể hơn, ta muốn kiểm chứng rằng

$$H[Y \mid X] \le H[Y].$$

Đến đây thì cái công thức entropy có điều kiện $$(1.3)$$ trở nên hữu dụng:

$$\begin{aligned}
H[Y \mid X] - H[Y] &= \sum_x \sum_y \operatorname{Prob}[X = x, Y = y] \log_2 \frac{1}{\operatorname{Prob}[Y = y \mid X = x]} \\
&\quad - \sum_y \operatorname{Prob}[Y = y] \log_2 \frac{1}{\operatorname{Prob}[Y = y]} \\
&= \sum_x \sum_y \operatorname{Prob}[X = x, Y = y] \log_2 \operatorname{Prob}[Y = y] \\
&\quad - \sum_x \sum_y \operatorname{Prob}[X = x, Y = y] \log_2 \operatorname{Prob}[Y = y \mid X = x] \\
&= \sum_x \sum_y \operatorname{Prob}[X = x, Y = y] \left(\log_2 \operatorname{Prob}[Y = y] - \log_2 \operatorname{Prob}[Y = y \mid X = x]\right) \\
&= \sum_x \sum_y \operatorname{Prob}[X = x, Y = y] \log_2 \left(\frac{\operatorname{Prob}[Y = y]}{\operatorname{Prob}[Y = y \mid X = x]}\right) \\
&= \sum_x \sum_y \operatorname{Prob}[X = x, Y = y] \log_2 \left(\frac{\operatorname{Prob}[Y = y]\operatorname{Prob}[X = x]}{\operatorname{Prob}[Y = y, X = x]}\right) \\
&\le \log_2 \left(\sum_{x, y} \operatorname{Prob}[X = x, Y = y] \cdot \frac{\operatorname{Prob}[Y = y]\operatorname{Prob}[X = x]}{\operatorname{Prob}[Y = y, X = x]}\right) \\
&= \log_2 \left(\sum_{x, y} \operatorname{Prob}[Y = y]\operatorname{Prob}[X = x]\right) \\
&= \log_2 \left(\sum_y \operatorname{Prob}[Y = y] \sum_x \operatorname{Prob}[X = x]\right) \\
&= \log_2 1 \\
&= 0.
\end{aligned}$$

Ở đây ta dùng luật chuỗi của xác suất $$\operatorname{Prob}[X = x, Y = y] = \operatorname{Prob}[Y = y \mid X = x]\operatorname{Prob}[X = x]$$, và bất đẳng thức Jensen, do hàm $$\log$$ là hàm lõm trong khoảng $$(0, \infty)$$. Ngoài ra, một điều thú vị nữa là đẳng thức xảy ra nếu và chỉ nếu

$$\operatorname{Prob}[X = x, Y = y] = \operatorname{Prob}[X = x]\operatorname{Prob}[Y = y], \quad \forall x, y$$

nghĩa là nếu và chỉ nếu $$X$$ và $$Y$$ là hai biến độc lập. Điều này có thể “suy ra” một cách trực quan: $$H[Y \mid X] = H[Y]$$ nếu và chỉ nếu biết $$X$$ không cho ta bất kỳ thông tin gì thêm về $$Y$$, nghĩa là hai biến này độc lập với nhau.

Đại lượng $$H[Y] - H[Y \mid X]$$ cũng có thể được viết thành

$$H[Y] - H[Y \mid X] = H[Y] - (H[X, Y] - H[X]) = H[X] + H[Y] - H[X, Y] = H[X] - H[X \mid Y].$$

Đây là đại lượng đối xứng trên hai biến $$X, Y$$, và thường được gọi là *thông tin tương hỗ* $$I(X; Y)$$:

$$I(X; Y) = H[X] + H[Y] - H[X, Y]. \qquad (1.4)$$

Thế có thông tin tương hỗ có điều kiện không? Có chứ! Xét ba biến $$X, Y, Z$$ bất kỳ thì thông tin tương hỗ có điều kiện được định nghĩa một cách rất tự nhiên là

$$I(X; Y \mid Z) = H[X \mid Z] + H[Y \mid Z] - H[X, Y \mid Z]. \qquad (1.5)$$

(Cái gọi là “có điều kiện” chẳng qua là ta giới hạn không gian xác suất vào một không gian xác suất “nhỏ” hơn.)

**Bài tập 1.** Chứng minh rằng

$$\begin{aligned}
I(X; Y \mid Z) &= H[Y \mid Z] - H[Y \mid X, Z] \\
I(X; Y \mid Z) &\ge 0.
\end{aligned}$$

(Lưu ý rằng đại lượng $$H[Y \mid X, Z]$$ chẳng có gì đặc biệt, nó vẫn là entropy có điều kiện, của $$Y$$, cho biết $$(X, Z)$$, trong đó ta nghĩ về $$(X, Z)$$ như một biến ngẫu nhiên hai chiều.) Chúng ta vừa chứng minh rằng

**Bổ đề 3.** *Thông tin tương hỗ $$I(X; Y)$$ và thông tin tương hỗ có điều kiện $$I(X; Y \mid Z)$$ là các đại lượng không âm.*

Trong bổ đề này ta có thể thay các biến $$X, Y, Z$$ bằng các vectors của các biến ngẫu nhiên. Một vector biến ngẫu nhiên cũng là một biến ngẫu nhiên thôi.

## 2. Các bất đẳng thức Shannon

### 2.1. Polymatroids

Nhìn định nghĩa của thông tin tương hỗ $$(1.4)$$ ở trên, câu hỏi tự nhiên là nếu ta mở rộng biểu thức ra một chút, xét đại lượng $$H[\mathbf{X}_S] + H[\mathbf{X}_T] - H[\mathbf{X}_{S \cup T}]$$ với hai tập $$S, T \subseteq [n]$$ nào đó thì đại lượng này có không âm hay không? Câu trả lời là có, nhưng trước khi trả lời chúng ta đơn giản hóa các ký hiệu lại một chút.

Từ giờ trở đi ta chỉ xét các phân bố xác suất trên $$n$$ biến $$X_1, \dots, X_n$$. Entropy của một phân bố cụ thể sẽ cho ta một con số $$H[\mathbf{X}_S]$$ với mỗi tập con $$\emptyset \ne S \subseteq [n]$$. Do đó, ta đơn giản hóa ký hiệu và viết là $$H(S)$$ thay vì $$H[\mathbf{X}_S]$$. Như thế, entropy của một phân bố cho trước là một hàm số $$H : 2^{[n]} \setminus \{\emptyset\} \to \mathbb{R}_+$$. Người ta thường gọi một hàm như vậy là *hàm tập hợp*[^10], tại vì nó gán một giá trị cho mỗi một tập con (khác rỗng) của $$[n]$$. Một cách khác để nghĩ về $$H$$ là nó là một vector trên không gian $$\mathbb{R}_+^{2^n - 1}$$, tại vì có tất cả $$2^n - 1$$ tập con khác rỗng của $$[n]$$, và mỗi tập con là một tọa độ. Với một phân bố khác thì ta lại có entropy khác, nghĩa là một hàm tập hợp khác và một vector khác trong không gian $$\mathbb{R}_+^{2^n - 1}$$.

Từ $$I(X_i; X_j) \ge 0$$, dùng ký hiệu mới ta có

$$H(\{i\}) + H(\{j\}) - H(\{i, j\}) \ge 0, \quad \forall i \ne j \in [n].$$

Từ $$I(X_i; X_j \mid \mathbf{X}_T) \ge 0$$, dùng ký hiệu mới ta có

$$\begin{aligned}
0 &\le (H(\{i\} \cup T) - H(T)) + (H(\{j\} \cup T) - H(T)) - (H(\{i, j\} \cup T) - H(T)) \\
&= H(T \cup \{i\}) + H(T \cup \{j\}) - H(\{i, j\} \cup T) - H(T).
\end{aligned}$$

**Bài tập 2.** Từ bất đẳng thức

$$H(T \cup \{i\}) + H(T \cup \{j\}) \ge H(\{i, j\} \cup T) + H(T)$$

với mọi $$i, j \in [n]$$, $$T \subset [n]$$, chứng minh rằng

$$H(S) + H(T) \ge H(S \cup T) + H(S \cap T) \qquad (2.1)$$

với mọi tập con $$S, T \subseteq [n]$$. (Ở đây, ta quy ước $$H(\emptyset) = 0$$.)

Hàm tập hợp thỏa bất đẳng thức $$(2.1)$$ được gọi là *hàm submodular*[^11]. Như vậy, ta đã thu thập được ba tính chất quan trọng của hàm entropy.

**Định lý 2.1.** *Xét một phân bố xác suất liên kết của $$n$$ biến tùy hỉ. Entropy của phân bố này thỏa ba tính chất sau đây:*
- *Tính không âm: $$H(S) \ge 0, \quad \forall S \subseteq [n]$$.*
- *Tính đơn điệu: $$H(S) \le H(T), \quad \forall S \subseteq T \subseteq [n]$$.*
- *Tính submodular: $$H(S \cup T) + H(S \cap T) \le H(S) + H(T), \quad \forall S, T \subseteq [n]$$.*

Tất cả các bất đẳng thức đúng với mọi entropy mà suy ra được từ ba (họ) bất đẳng thức trên thì được gọi là các *bất đẳng thức kiểu Shannon*[^12]. Một hàm tập hợp thỏa mãn ba bất đẳng thức trên được gọi là một *polymatroid*.

Có rất nhiều ví dụ của các bất đẳng thức (kiểu) Shannon được dùng phổ biến trong lý thuyết thông tin, học máy, và toán tổ hợp. Ta điểm lại đây một vài ví dụ. Bạn đọc có thể tự chứng minh rằng ta suy ra được tất cả bọn chúng từ ba bất đẳng thức cơ bản trên:
- Biết thêm một chút thì entropy giảm: $$H[X \mid Y] \le H[X]$$.
- Thông tin tương hỗ có điều kiện là đại lượng không âm: $$I(X; Y \mid Z) \ge 0$$.
- Lượng thông tin toàn bộ nhỏ hơn tổng lượng thông tin từng phần:

$$H[X_1, \dots, X_n] \le \sum_{i=1}^n H[X_i]. \qquad (2.2)$$

- Thông tin tương hỗ tăng nếu có thêm biến tham gia:

$$I(X; Y, Z) \ge I(X; Y).$$

(Lưu ý, $$I(X; Y, Z) = H(X) + H(Y, Z) - H(X, Y, Z)$$.) Đẳng thức xảy ra nếu và chỉ nếu $$X \to Y \to Z$$ là một chuỗi Markov.

- Với ba biến ngẫu nhiên thì

$$H[X, Y, Z] \le \frac{1}{2}\big(H[X, Y] + H[X, Z] + H[Y, Z]\big). \qquad (2.3)$$

Có một số vô hạn các bất đẳng thức như vậy, ta chỉ cần lấy một tổ hợp tuyến tính (không âm) bất kỳ của các bất đẳng thức cơ bản là có một bất đẳng thức mới. Có những bất đẳng thức chứng minh không tầm thường, như bất đẳng thức cuối cùng $$(2.3)$$ ở trên. Có những cái thì tầm thường, như 4 bất đẳng thức còn lại.

### 2.2. Bất đẳng thức Shearer

Bất đẳng thức $$(2.3)$$ ở trên là một bất đẳng thức kiểu Shannon, là một trường hợp đặc biệt của bất đẳng thức Shearer [5], một bất đẳng thức kiểu Shannon rất hữu dụng. Trước khi phát biểu bất đẳng thức Shearer, chúng ta thử chứng minh $$(2.3)$$ bằng tính polymatroid của hàm entropy. Ta viết:

$$\begin{aligned}
H[X, Y, Z] &= H[X, Y, Z] - H[X, Y] + H[X, Y] - H[X] + H[X] - H[\emptyset] \\
H[X, Y] &= \qquad\qquad\qquad\qquad\quad H[X, Y] - H[X] + H[X] - H[\emptyset] \\
H[Y, Z] &= H[Y, Z] - H[Y] \qquad\qquad\qquad\quad + H[Y] - H[\emptyset] \\
H[X, Z] &= \qquad\qquad H[X, Z] - H[X] \qquad\qquad\quad + H[X] - H[\emptyset].
\end{aligned}$$

Do tính sub-modularity, từng số hạng trong các khai triển của $$H[X, Y]$$, $$H[Y, Z]$$, và $$H[X, Z]$$ đều lớn hơn hoặc bằng số hạng cùng cột của khai triển của $$H[X, Y, Z]$$. Cụ thể là:

$$\begin{aligned}
H[Y, Z] - H[Y] &\ge H[X, Y, Z] - H[X, Y] \\
H[X, Z] - H[X] &\ge H[X, Y, Z] - H[X, Y] \\
H[Y] - H[\emptyset] &\ge H[X, Y] - H[X].
\end{aligned}$$

Do đó, nhân các khai triển của $$H[X, Y]$$, $$H[Y, Z]$$, và $$H[X, Z]$$ với các hệ số không âm $$\lambda_{X,Y}, \lambda_{Y,Z}$$, và $$\lambda_{X,Z}$$ rồi cộng lại, ta có

$$\lambda_{X,Y} \cdot H[X, Y] + \lambda_{Y,Z} \cdot H[Y, Z] + \lambda_{X,Z} \cdot H[X, Z] \ge H[X, Y, Z] \qquad (2.4)$$

miễn là các hệ số $$\lambda$$ này thỏa điều kiện

$$\begin{aligned}
\lambda_{X,Y} + \lambda_{Y,Z} &\ge 1 \\
\lambda_{X,Y} + \lambda_{X,Z} &\ge 1 \\
\lambda_{Y,Z} + \lambda_{X,Z} &\ge 1.
\end{aligned}$$

Mỗi một bộ $$\lambda$$ thỏa điều kiện trên lại cho ta một bất đẳng thức kiểu Shannon $$(2.4)$$ (với $$n = 3$$). Bất đẳng thức $$(2.3)$$ là do ta chọn các $$\lambda$$ bằng $$1/2$$.

Tổng quát chứng minh trên và ta có bất đẳng thức Shearer. Để làm điều này chúng ta dùng ký hiệu $$H(S)$$ thay vì $$H[\mathbf{X}_S]$$, với $$S \subseteq [n]$$. Gọi $$\mathcal{H} = (V, \mathcal{E})$$ là một siêu đồ thị với tập đỉnh là tập $$V = [n]$$, và mỗi cạnh của $$\mathcal{H}$$ là một tập hợp $$F \subseteq [n]$$. (Siêu đồ thị chẳng qua là một bộ các tập hợp.) Một vector $$(\lambda_F)_{F \in \mathcal{E}}$$ được gọi là một *phủ cạnh hữu tỉ*[^13] của đồ thị nếu vector này thỏa mãn các điều kiện sau đây

$$\begin{aligned}
\sum_{F : v \in F} \lambda_F &\ge 1, \quad \forall v \in V \\
\lambda_F &\ge 0, \quad \forall F \in \mathcal{E}.
\end{aligned}$$

**Định lý 2.2 (Bất đẳng thức Shearer).** *Xét một phân bố liên kết của $$n$$ biến ngẫu nhiên $$X_1, \dots, X_n$$ tùy ý. Gọi $$H$$ là hàm entropy của phân bố, $$\mathcal{H} = (V = [n], \mathcal{E})$$ là một siêu đồ thị, và $$(\lambda_F)_{F \in \mathcal{E}}$$ là một phủ cạnh hữu tỉ của $$\mathcal{H}$$. Ta có*

$$\sum_{F \in \mathcal{E}} \lambda_F \cdot H[F] \ge H[V]. \qquad (2.5)$$

*Chứng minh.* Từ tính chất sub-modularity, với mọi $$F \in \mathcal{E}$$ và với mọi $$k \in F$$ ta có:

$$H(F \cap [k]) - H(F \cap [k - 1]) \ge H([k]) - H([k - 1]),$$

tại vì $$(F \cap [k]) \cup [k - 1] = [k]$$, và $$(F \cap [k]) \cap [k - 1] = F \cap [k - 1]$$. Nhân bất đẳng thức này với $$\lambda_F$$ và cộng tất cả bọn chúng lại là xong:

$$\begin{aligned}
\sum_{F \in \mathcal{E}} \lambda_F H[F] &= \sum_{F \in \mathcal{E}} \sum_{k \in F} \lambda_F \cdot \big(H(F \cap [k]) - H(F \cap [k - 1])\big) \\
&= \sum_{k=1}^n \sum_{F \in \mathcal{E}, k \in F} \lambda_F \cdot \big(H(F \cap [k]) - H(F \cap [k - 1])\big) \\
&\ge \sum_{k=1}^n \sum_{F \in \mathcal{E}, k \in F} \lambda_F \cdot \big(H([k]) - H([k - 1])\big) \\
&= \sum_{k=1}^n \left(\sum_{F \in \mathcal{E}, k \in F} \lambda_F\right) \cdot \big(H([k]) - H([k - 1])\big) \\
&\ge \sum_{k=1}^n \big(H([k]) - H([k - 1])\big) \\
&= H([n]).
\end{aligned}$$

$$\square$$

Chứng minh này là phát kiến tuyệt vời của Radhakrishnan [14], mà ta sửa lại hơi khác một chút.

## 3. Vài ứng dụng

### 3.1. Hâm nóng

Bất đẳng thức đơn giản như $$(2.2)$$, còn gọi là tính *sub-additive* của hàm entropy, cũng đã có ứng dụng hay ho. Nó là phiên bản entropy của *chặn hội*[^14]. Ta dùng nó để chứng minh một bất đẳng thức cơ bản của các hệ số nhị thức:

$$\sum_{i \le \alpha n} \binom{n}{i} \le 2^{H(\alpha)n}, \qquad (3.1)$$

trong đó $$\alpha \in [0, 1/2]$$ là một hằng số, còn $$H(\alpha)$$ là entropy của biến Bernoulli với tham số $$\alpha$$. Để chứng minh bất đẳng thức này, ta chọn từ bộ tất cả các tập con của $$[n]$$ với kích thước $$\le \alpha n$$ một tập con tùy ý với xác suất đồng đều — mỗi tập con như vậy có cùng xác suất được chọn, bằng $$1/N$$, trong đó $$N$$ là vế trái của bất đẳng thức trên. Ta dùng một vector $$(X_1, \dots, X_n)$$ để mã hóa tập con được chọn: $$X_i = 1$$ nếu $$i$$ thuộc về tập con được chọn, và $$0$$ nếu ngược lại. Như vậy, bằng cách chọn ngẫu nhiên một tập con như trên ta có một phân bố liên kết của $$n$$ biến nhị phân.

Từ Bổ đề 1 ta có $$H[X_1, \dots, X_n] = \log_2 N$$. Chỉ cần chứng minh $$H[X_i] \le H(\alpha)$$, với mọi $$i \in [n]$$ nữa là xong; vì khi đó $$(2.2)$$ suy ra $$(3.1)$$. Với mọi $$i \in [n]$$ thì $$X_i$$ cũng là một biến Bernoulli, nhưng ta chưa biết tham số $$p_i = \operatorname{Prob}[X_i = 1]$$ của nó. Từ Hình 2.1 ta thấy rằng chỉ cần chứng minh $$p_i \le \alpha$$ là được, vì $$\alpha \le 1/2$$.

Gọi $$S$$ là tập ngẫu nhiên được chọn. Ta có

$$\begin{aligned}
p_i = \operatorname{Prob}[i \in S] &= \sum_{k \le \alpha n} \operatorname{Prob}[i \in S \mid \lvert S \rvert = k] \cdot \operatorname{Prob}[\lvert S \rvert = k] \\
&= \sum_{k \le \alpha n} \frac{\binom{n-1}{k-1}}{\binom{n}{k}} \cdot \operatorname{Prob}[\lvert S \rvert = k] \\
&= \sum_{k \le \alpha n} \frac{k}{n} \operatorname{Prob}[\lvert S \rvert = k] \\
&\le \alpha \sum_{k \le \alpha n} \operatorname{Prob}[\lvert S \rvert = k] \\
&= \alpha.
\end{aligned}$$

### 3.2. Đếm tam giác

Kế đến ta xét một bài toán không có vẻ gì liên quan đến xác suất hay entropy. Cho một đồ thị $$G = (V, E)$$ (đồ thị bình thường, không phải siêu đồ thị), gồm $$N$$ cạnh. Hỏi: đồ thị có nhiều nhất là bao nhiêu tam giác? (Một tam giác là một bộ ba đỉnh khác nhau $$\{x, y, z\}$$ sao cho $$xy, yz, xz$$ là các cạnh trong tập $$E$$.)

Ta nghĩ về câu hỏi này một cách hình học. Ta gán cho mỗi đỉnh trong $$V$$ một số nguyên khác nhau. Gọi $$R$$ là một tập các điểm nguyên $$(x, y)$$ trên mặt phẳng $$(X, Y)$$ sao cho $$xy \in E$$. Tại vì $$G$$ là đồ thị vô hướng, với mỗi cạnh $$xy \in E$$ ta sẽ thêm hai điểm $$(x, y)$$ và $$(y, x)$$ vào tập $$R$$. Như vậy $$R$$ có tất cả $$2N$$ điểm. Tương tự như vậy, ta tạo một tập $$S$$ các điểm nguyên $$(y, z)$$ trên mặt phẳng $$(Y, Z)$$ và $$T$$ các điểm nguyên $$(x, z)$$ trên mặt phẳng $$(X, Z)$$. Một bộ ba $$\{x, y, z\}$$ là một tam giác nếu như điểm $$(x, y, z)$$ trên không gian ba chiều thỏa điều kiện là hình chiếu của $$(x, y, z)$$ lên ba mặt phẳng $$(X, Y)$$, $$(Y, Z)$$, và $$(X, Z)$$ thuộc về các tập $$R, S$$, và $$T$$, theo thứ tự. Mỗi một tam giác $$\{x, y, z\}$$ sẽ xuất hiện 6 lần vì có $$3! = 6$$ cách hoán đổi tọa độ.

Như vậy, ta thay câu hỏi bằng một câu hỏi khác. Giả sử ta có ba tập các điểm nguyên $$R, S, T$$, trên ba mặt phẳng như trên. Gọi $$P$$ là tập tất cả các điểm $$(x, y, z)$$ trên không gian ba chiều sao cho $$(x, y) \in R$$, $$(y, z) \in S$$, và $$(x, z) \in T$$. Câu hỏi là kích thước lớn nhất của $$\lvert P \rvert$$ là bao nhiêu nếu ta biết $$\lvert R \rvert, \lvert S \rvert, \lvert T \rvert$$?

Đến đây ta dùng một cái mẹo đơn giản. Giả sử ta chọn ngẫu nhiên một điểm $$(x, y, z) \in P$$ với xác suất $$1/\lvert P \rvert$$. Thì ta có một phân bố xác suất trên không gian ba chiều. Phân bố này có giá đỡ là $$P$$, và nó là phân bố đều, do đó theo Bổ đề 1 thì

$$H[X, Y, Z] = \log_2 \lvert P \rvert.$$

Bây giờ ta xét ba phân bố ngoại biên trên các cặp biến $$(X, Y)$$, $$(Y, Z)$$, và $$(X, Z)$$ của phân bố này, thì giá đỡ của các phân bố ngoại biên là tập con của các tập $$R, S$$, và $$T$$. Do đó, cũng theo Bổ đề 1 thì

$$\begin{aligned}
H[X, Y] &\le \log_2 \lvert R \rvert \\
H[Y, Z] &\le \log_2 \lvert S \rvert \\
H[X, Z] &\le \log_2 \lvert T \rvert.
\end{aligned}$$

Vậy ta áp dụng bất đẳng thức Shearer $$(2.3)$$ ta có

$$\log_2 \lvert P \rvert = H[X, Y, Z] \le \frac{1}{2}\big(H[X, Y] + H[Y, Z] + H[X, Z]\big) \le \frac{1}{2}\big(\log_2 \lvert R \rvert + \log_2 \lvert S \rvert + \log_2 \lvert T \rvert\big).$$

Nghĩa là

$$\lvert P \rvert \le \sqrt{\lvert R \rvert \cdot \lvert S \rvert \cdot \lvert T \rvert}. \qquad (3.2)$$

**Bài tập 3.** Chứng minh bất đẳng thức $$(3.2)$$ dùng Cauchy–Schwarz.

Với câu hỏi chặn số tam giác đầu tiên, thì ta có chặn trên là $$\frac{1}{6}(2N)^{3/2}$$.

### 3.3. Các bất đẳng thức hình học của Loomis–Whitney và Bollobás–Thomason

Bất đẳng thức $$(3.2)$$ là một trường hợp đặc biệt của bất đẳng thức Loomis–Whitney [11] chứng minh năm 1949. Đến năm 1995, Bollobás và Thomason [4] tổng quát hóa bất đẳng thức Loomis–Whitney. Bất đẳng thức của họ được phát biểu trên không gian độ đo. Ở đây chúng ta chỉ phát biểu dùng không gian độ đo rời rạc, nhưng chứng minh tổng quát không khác gì mấy.

**Định lý 3.1 (Bollobás–Thomason).** *Gọi $$P$$ là một tập điểm tọa độ nguyên trên không gian $$n$$-chiều. Các chiều là $$X_1, \dots, X_n$$. Gọi $$\mathcal{H} = (V = [n], \mathcal{E})$$ là một siêu đồ thị nào đó. Với mỗi cạnh $$F \in \mathcal{E}$$, gọi $$R_F$$ là tập các hình chiếu của $$P$$ lên trên không gian con của các chiều $$(X_v)_{v \in F}$$. Gọi $$(\lambda_F)_{F \in \mathcal{E}}$$ là một phủ cạnh hữu tỉ của $$\mathcal{H}$$. Thì*

$$\lvert P \rvert \le \prod_{F \in \mathcal{E}} \lvert R_F \rvert^{\lambda_F}.$$

Bạn đọc có thể thấy ngay chứng minh định lý này qua bất đẳng thức Shearer. Thậm chí, phát biểu của ta ở trên còn tổng quát hơn phát biểu của Bollobás và Thomason một chút.

Từ bất đẳng thức Bollobás–Thomason, thay vì câu hỏi đếm tam giác ta có thể chặn tổng số lần xuất hiện của một siêu đồ thị nhỏ trong một (siêu) đồ thị khổng lồ. Và ta sẽ có các kết quả của Alon [2] và Friedgut–Kahn [8].

### 3.4. Truy vấn hội trong cơ sở dữ liệu và các bài toán thỏa mãn ràng buộc

Trong cơ sở dữ liệu quan hệ, *truy vấn hội*[^15] là một câu hỏi cực kỳ cơ bản. Ví dụ, cơ sở dữ liệu (CSDL) quản lý học sinh có thể có nhiều bảng (quan hệ), ví dụ như bảng Học sinh chứa các thuộc tính như “Họ”, “Tên”, “Ngày Sinh”, “Năm Sinh”, vân vân. Mỗi bảng như vậy là một tập hợp các vectors nhiều chiều, mỗi chiều tương ứng với một thuộc tính. Các thuộc tính của bảng Học sinh thường là khác với các thuộc tính của bảng Môn Học, bảng Thầy Cô, vân vân. Nhưng thường là chúng cũng chia sẻ các thuộc tính với nhau.

Từ một bộ các bảng như vậy, một truy vấn hội thường hỏi những câu hỏi đại loại như “Tìm tất cả các học sinh đã từng học lớp Đại Số Tuyến Tính năm 2000 với thầy Nam Dũng”. Ta có thể chuyển câu hỏi đó về dạng hình học: tìm tất cả các điểm trong không gian $$n$$ chiều, sao cho hình chiếu của mỗi điểm xuống các thuộc tính của bảng Học Sinh thì bằng một hàng của bảng học sinh, xuống các thuộc tính của bảng Thầy Cô thì có tên Trần Nam Dũng, xuống bảng Môn Học thì có năm 2000. Và từ đó bất đẳng thức Shearer cho ta biết chặn trên của tổng số câu trả lời của truy vấn hội.

Một ví dụ khác là các *bài toán thỏa mãn ràng buộc*[^16] rất phổ biến trong Vận Trù Học. Một bài toán đơn giản là đố ô chữ. Mỗi ô ta có thể xem là một tọa độ. Một tập các ô liền nhau là một bộ các tọa độ $$(X_1, X_2, X_5, X_7)$$ chẳng hạn. Ta cần điền ký tự vào tất cả các ô sao cho mỗi bộ các ô liền nhau (dọc hoặc ngang) là một từ trong tự điển, thỏa mãn gợi ý của bài toán. Bộ các ô liền nhau cùng với gợi ý là một cái bảng, gồm tất cả các từ trong tự điển với chiều dài bằng số ô, và ý nghĩa thỏa gợi ý. Từ đó, ta lại chuyển về dạng của bất đẳng thức Shearer ở trên.

## 4. Chú thích

Các bất đẳng thức kiểu Shannon và kiểu không Shannon có ứng dụng trong cả mật mã học (chia sẻ bí mật) [7, 3]. Còn rất nhiều bài toán tổ hợp có thể giải được tương đối tự nhiên bằng entropy [14].[^17] Vấn đề thuật toán định trị truy vấn hội sao cho thời gian chạy tối đa bằng với chặn trên do bất đẳng thức Shearer là vấn đề thú vị, xem [12, 13]. Chứng minh thời gian chạy của thuật toán thì ta lại phải dùng bất đẳng thức Hölder. Ta cũng chứng minh được các hệ quả ở trên của bất đẳng thức Shearer dùng bất đẳng thức Hölder [12, 13].

Có nhiều dạng tổng quát hơn của bất đẳng thức Shearer. Ví dụ, trên thực tế các biến ngẫu nhiên có thêm các ràng buộc phụ thuộc hàm. Ta biết $$X_2 = X_5^2 + X_7$$ chẳng hạn. Câu hỏi là cho trước một bộ các phụ thuộc hàm như vậy thì bất đẳng thức của chúng ta phải như thế nào? Thuật toán phải thiết kế ra sao? Đã có một câu trả lời gần đây, liên quan đến lý thuyết lattice [1].

Hai quyển sách của Cover và Thomas [6] và của Yeung [16] là các tham khảo rất tốt về nhập môn lý thuyết thông tin. Quyển của Thomas và Cover đã là tham khảo kinh điển trong một thời gian dài. Nhưng các kết quả hiện đại hơn một chút thì được thảo luận trong quyển của Yeung.

Tính submodularity của entropy được Fujishige [9] chứng minh đầu tiên năm 1978. Trong hơn nửa thế kỷ, tất cả các bất đẳng thức về entropy người ta biết là các bất đẳng thức kiểu Shannon. Năm 1998, Zhang và Yeung [17] khám phá ra một bất đẳng thức không chứng minh được bằng các tính chất của polymatroid:

$$2I(X_3; X_4) \le I(X_1; X_2) + I(X_1; X_3, X_4) + 3I(X_3; X_4 \mid X_1) + I(X_3; X_4 \mid X_2).$$

Từ đó trở đi có một số vô hạn các bất đẳng thức không-Shannon được khám phá.

## Tài liệu tham khảo

1. ABO KHAMIS, M., NGO, H. Q., AND SUCIU, D. *Worst-case optimal algorithms for queries with functional dependencies*.
2. ALON, N. *On the number of subgraphs of prescribed type of graphs with a given number of edges*. Israel J. Math. 38, 1–2 (1981), 116–130.
3. BEIMEL, A., AND ORLOV, I. *Secret sharing and non-Shannon information inequalities*. IEEE Trans. Inform. Theory 57, 9 (2011), 5634–5649.
4. BOLLOBÁS, B., AND THOMASON, A. *Projections of bodies and hereditary properties of hypergraphs*. Bull. London Math. Soc. 27, 5 (1995), 417–424.
5. CHUNG, F. R. K., GRAHAM, R. L., FRANKL, P., AND SHEARER, J. B. *Some intersection theorems for ordered sets and graphs*. J. Combin. Theory Ser. A 43, 1 (1986), 23–37.
6. COVER, T. M., AND THOMAS, J. A. *Elements of information theory*, second ed. Wiley-Interscience [John Wiley & Sons], Hoboken, NJ, 2006.
7. CSIRMAZ, L. *The size of a share must be large*. J. Cryptology 10, 4 (1997), 223–231.
8. FRIEDGUT, E., AND KAHN, J. *On the number of copies of one hypergraph in another*. Israel J. Math. 105 (1998), 251–256.
9. FUJISHIGE, S. *Polymatroidal dependence structure of a set of random variables*. Inform. and Control 39, 1 (1978), 55–72.
10. KHINCHIN, A. I. *Mathematical foundations of information theory*. Dover Publications, Inc., New York, N. Y., 1957. Translated by R. A. Silverman and M. D. Friedman.
11. LOOMIS, L. H., AND WHITNEY, H. *An inequality related to the isoperimetric inequality*. Bull. Amer. Math. Soc 55 (1949), 961–962.
12. NGO, H. Q., PORAT, E., RÉ, C., AND RUDRA, A. *Worst-case optimal algorithms for join algorithms: [extended abstract]*. In PODS (2012), M. Lenzerini and M. Benedikt, Eds., ACM, pp. 37–48.
13. NGO, H. Q., RÉ, C., AND RUDRA, A. *Skew strikes back: new developments in the theory of join algorithms*. SIGMOD Record 42, 4 (2013), 5–16.
14. RADHAKRISHNAN, J. *Entropy and counting*. Computational Mathematics, Modelling and Algorithms (2003).
15. SHANNON, C. E. *A mathematical theory of communication*. Bell System Tech. J. 27 (1948), 379–423, 623–656.
16. YEUNG, R. W. *A first course in information theory*. Information Technology: Transmission, Processing and Storage. Kluwer Academic/Plenum Publishers, New York, 2002. With a foreword by Toby Berger, With 1 CD-ROM.
17. ZHANG, Z., AND YEUNG, R. W. *On characterization of entropy function via information inequalities*. IEEE Trans. Inform. Theory 44, 4 (1998), 1440–1452.

---

[^1]: Đây là một lý do mà Shannon chọn cái tên entropy, vốn dùng bên Vật Lý để đo độ “hỗn loạn” của một hệ thống nhiệt động.
[^2]: Support
[^3]: Probability mass
[^4]: Joint distribution
[^5]: Marginal distribution
[^6]: Monotonicity
[^7]: Conditional entropy
[^8]: Conditional entropy of $$Y$$ given $$X$$
[^9]: Chain rule
[^10]: Set function
[^11]: Tôi không biết dịch tiếng Việt là gì
[^12]: Shannon-type inequalities
[^13]: Fractional edge cover
[^14]: Union bound: $$\operatorname{Prob}[A \cup B] \le \operatorname{Prob}[A] + \operatorname{Prob}[B]$$.
[^15]: Conjunctive query
[^16]: Constraint satisfaction problems
[^17]: Xem thêm [http://arxiv.org/abs/1406.7872](http://arxiv.org/abs/1406.7872)
