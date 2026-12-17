---
layout: epsilon_article
issue_slug: "so-18"
slug: "03-cuoc-hon-nhan-cua-hai-bai-toan-hinh-hoc-trong-mot-nguyen-tu"
section: "Toán học thường thức"
title: "Cuộc hôn nhân của hai bài toán hình học trong một nguyên tử?"
author: "Phan Thành Nam"
pages: "11–28"
year: 2020
lang: vi
permalink: /epsilon/so-18/cuoc-hon-nhan-cua-hai-bai-toan-hinh-hoc-trong-mot-nguyen-tu/
---

*Phan Thành Nam (Đại học Munich, Đức)*

## Giới thiệu

Năm 1928, nhà vật lý George Gramov người Nga đưa ra một mô hình dự đoán sự tồn tại và phân rã của hạt nhân nguyên tử. Lý thuyết của Gramov là sự kết hợp của hai bài toán hình học cổ điển: Bài toán đẳng chu đặt ra từ trước công nguyên và bài toán năng lượng hấp dẫn đặt ra bởi Isaac Newton trong thế kỷ XVII. Tuy phát biểu đơn giản, nhưng nó ẩn giấu nhiều mối quan hệ sâu sắc giữa hình học, giải tích và vật lý, trong đó nhiều kết quả thú vị chỉ mới được khám phá gần đây. Trong bài viết này, tác giả sẽ giới thiệu bài toán Gramov cùng với một số vấn đề liên quan.

## 1. Bất đẳng thức hoán vị

Chúng ta bắt đầu câu chuyện với một bài toán quen thuộc ở phổ thông.

**Định lý 1 (Bất đẳng thức hoán vị).** Cho hai dãy số thực giảm $$a_1 \ge a_2 \ge \dots \ge a_n$$ và $$b_1 \ge b_2 \ge \dots \ge b_n$$. Khi đó với mọi hoán vị $$(b_{\sigma(1)}, \dots, b_{\sigma(n)})$$ của $$(b_1, \dots, b_n)$$ ta có

$$a_1 b_1 + \dots + a_n b_n \ge a_1 b_{\sigma(1)} + \dots + a_n b_{\sigma(n)} \ge a_1 b_n + \dots + a_n b_1. \tag{1}$$

Bất đẳng thức (1) có thể chứng minh bằng quy nạp theo $$n$$. Từ bất đẳng thức hoán vị ta có thể suy ra được nhiều kết quả quan trọng, ví dụ bất đẳng thức Chebyshev cho hai dãy số thực cùng tăng hoặc cùng giảm

$$\frac{a_1 b_1 + \dots + a_n b_n}{n} \ge \frac{a_1 + \dots + a_n}{n} \cdot \frac{b_1 + \dots + b_n}{n},$$

bất đẳng thức trung bình cộng - trung bình nhân (AM-GM) và bất đẳng thức Cauchy-Schwarz (trong sách giáo khoa Việt Nam gọi là bất đẳng thức Cauchy và bất đẳng thức Bunyakovsky).

Nói nôm na, giả sử rằng $$a_i$$ là tài sản của chàng trai thứ $$i$$, $$b_i$$ là tài sản của cô gái thứ $$i$$, và $$a_i b_i$$ là tài sản của cặp đôi này nếu họ kết hôn. Khi đó bất đẳng thức hoán vị nói rằng tổng tài sản của toàn xã hội sẽ cao nhất nếu chàng trai giàu nhất kết hôn với cô gái giàu nhất và ngược lại, tức là nên kết hôn kiểu "môn đăng hộ đối". Tất nhiên, thực tế khác xa với mô hình này, bởi "tiền bạc không phải là tất cả".

**Tổng quát hoá lên nhiều chiều:** Bất đẳng thức hoán vị có thể tổng quát hoá cho các hàm số thực $$\mathbb{R}^d \to \mathbb{R}$$, với tổng được thay bằng tích phân. Để phát biểu các kết quả này, chúng ta cần định nghĩa chính xác thế nào là một hoán vị giảm trong nhiều chiều.

Trước hết, xét hàm đặc trưng $$\chi_\Omega$$ của một tập hợp $$\Omega$$ trong $$\mathbb{R}^d$$, tức là

$$\chi_\Omega(x) = \begin{cases} 1 & \text{nếu } x \in \Omega \\ 0 & \text{nếu } x \notin \Omega \end{cases}.$$

Ta định nghĩa hoán vị đối xứng giảm (symmetric-decreasing rearrangement) của $$\chi_\Omega$$ là

$$(\chi_\Omega)^* = \chi_{\Omega^*},$$

trong đó $$\Omega^*$$ là quả cầu trong $$\mathbb{R}^d$$ có tâm tại $$0$$ và có độ đo $$\lvert \Omega^* \rvert = \lvert \Omega \rvert$$ (độ đo là độ dài trong 1 chiều, diện tích trong 2 chiều, thể tích trong 3 chiều, ...).

Để mở rộng định nghĩa này cho mỗi hàm số $$f : \mathbb{R}^d \to [0, \infty)$$, ta sử dụng công thức

$$f(x) = \int_0^\infty \chi_{\{f > t\}}(x)\, dt,$$

trong đó $$\{f > t\} = \{x \in \mathbb{R}^d : f(x) > t\}$$ gọi là "level set". Với cách nhìn này, ta định nghĩa hoán vị đối xứng giảm $$f^* : \mathbb{R}^d \to [0, \infty)$$ bởi

$$f^*(x) = \int_0^\infty \chi_{\{f > t\}^*}(x)\, dt.$$

Nói cách khác, "level set" của $$f^*$$ là $$\{x : f^*(x) > t\} = \{x : f(x) > t\}^*$$. Rõ ràng $$f^*$$ đối xứng giảm, tức là $$f^*(x) \le f^*(y)$$ khi $$\lvert x \rvert \ge \lvert y \rvert$$ (hay $$f^*(x) \ge f^*(y)$$ khi $$\lvert x \rvert \le \lvert y \rvert$$). Hơn nữa, ta có

$$\int_{\mathbb{R}^d} f^*(x)\, dx = \int_{\mathbb{R}^d} f(x)\, dx,$$

nhờ "layer cake representation"

$$\int_{\mathbb{R}^d} f(x)\, dx = \int_0^\infty \lvert \{x : f(x) > t\} \rvert\, dt.$$

Trong công thức trên, chúng ta đã định nghĩa tích phân Lebesgue trong $$\mathbb{R}^d$$ thông qua tích phân Riemann trong $$\mathbb{R}$$. Nói nôm na, nếu chúng ta muốn tính tổng thu nhập trong một tháng, thì với cách làm của Riemann chúng ta sẽ tính thu nhập từng ngày sau đó cộng dồn, trong khi với cách làm của Lebesgue thì chúng ta đếm có bao nhiêu tờ mệnh giá 500 ngàn, 200 ngàn, 100 ngàn, ... rồi cộng lại. Ở chương trình phổ thông, chúng ta được học cách tính tích phân theo kiểu Riemann. Tuy nhiên, cách tính kiểu Lebesgue có thể áp dụng cho một lớp hàm số rộng hơn (trong bài viết này, mọi hàm số đều đo được theo nghĩa Lebesgue).

Bây giờ, chúng ta có thể phát biểu

**Định lý 2 (Bất đẳng thức Hardy-Littlewood).** Với hai hàm số $$f, g : \mathbb{R}^d \to [0, \infty)$$, ta có

$$\int_{\mathbb{R}^d} f(x)g(x)\, dx \le \int_{\mathbb{R}^d} f^*(x)g^*(x)\, dx.$$

Đặc biệt, khi $$f$$ và $$g$$ là hàm đặc trưng của hai tập hợp $$\Omega_1, \Omega_2$$ trong $$\mathbb{R}^d$$, ta có

$$\lvert \Omega_1 \cap \Omega_2 \rvert \le \lvert \Omega_1^* \cap \Omega_2^* \rvert = \min(\lvert \Omega_1^* \rvert, \lvert \Omega_2^* \rvert) = \min(\lvert \Omega_1 \rvert, \lvert \Omega_2 \rvert).$$

Điều này là hiển nhiên, về mặt trực giác khi hai tập hợp càng có tính đối xứng thì chúng càng "giống nhau" và do đó càng có nhiều "điểm chung". Bất đẳng thức Hardy-Littlewood có thể chứng minh dựa trên trường hợp đặc biệt nói trên, cùng với "layer cake representation" và định lý Fubini (bạn đọc có thể xem trong [1], chương 3):

$$\int_0^\infty \int_0^\infty \int_{\mathbb{R}^d} \chi_{\{f > t\}}(x)\chi_{\{g > s\}}(x)\, dx\, ds\, dt \le \int_0^\infty \int_0^\infty \int_{\mathbb{R}^d} \chi_{\{f > t\}^*}(x)\chi_{\{g > s\}^*}(x)\, dx\, ds\, dt.$$

Một dạng tổng quát hơn của bất đẳng thức Hardy-Littlewood là

**Định lý 3 (Bất đẳng thức Riesz).** Cho ba hàm số $$f, g, h : \mathbb{R}^d \to [0, \infty)$$ tuỳ ý. Ta có

$$\int_{\mathbb{R}^d} \int_{\mathbb{R}^d} f(x)g(x-y)h(y)\, dx\, dy \le \int_{\mathbb{R}^d} \int_{\mathbb{R}^d} f^*(x)g^*(x-y)h^*(y)\, dx\, dy.$$

Cấu trúc tích chập $$(g * h)(x) = \int_{\mathbb{R}^d} g(x-y)h(y)\, dy$$ cho phép ta hiểu $$g(x-y)$$ như là nhân (kernel) của một toán tử. Do đó, nhờ tính đối ngẫu, bất đẳng thức Riesz dẫn tới nhiều ứng dụng sâu sắc. Chẳng hạn khi chọn $$g$$ là "heat kernel", ta có

$$\int_{\mathbb{R}^d} \lvert \nabla f(x) \rvert^2\, dx \ge \int_{\mathbb{R}^d} \lvert \nabla f^*(x) \rvert^2\, dx.$$

Ở đây $$\nabla f$$ là gradient (vector các đạo hàm riêng phần) của $$f$$. Tổng quát hơn, ta có

**Định lý 4 (Bất đẳng thức Pólya–Szegö).** Với $$f : \mathbb{R}^d \to \mathbb{R}$$ và $$p \ge 1$$, ta có

$$\int_{\mathbb{R}^d} \lvert \nabla f(x) \rvert^p\, dx \ge \int_{\mathbb{R}^d} \lvert \nabla f^*(x) \rvert^p\, dx.$$

Các bất đẳng thức hoán vị là một công cụ quan trọng của toán học hiện đại. Bạn đọc có thể tham khảo thêm bài giảng của A. Burchard [2]. Dưới đây, chúng ta sẽ thảo luận một số hệ quả cụ thể của các bất đẳng thức này.

## 2. Bài toán đẳng chu

Trong trường hợp đặc biệt $$p = 1$$, $$f = \chi_\Omega$$, đại lượng $$\int_{\mathbb{R}^d} \lvert \nabla \chi_\Omega \rvert$$ trở thành $$\operatorname{Per}(\Omega) = \text{chu vi}$$(perimeter) của $$\Omega$$ (trong 3 chiều là diện tích bề mặt của $$\Omega$$). Khi đó bất đẳng thức Pólya–Szegö trở thành bất đẳng thức đẳng chu (isoperimetric inequality)

$$\operatorname{Per}(\Omega) \ge \operatorname{Per}(\Omega^*).$$

Điều này nói rằng trong số các tập hợp trong $$\mathbb{R}^d$$ có cùng độ đo, quả cầu có chu vi nhỏ nhất. Một cách tương đương, ta có

**Định lý 5 (Bài toán đẳng chu).** Trong số các tập hợp trong $$\mathbb{R}^d$$ có cùng chu vi, quả cầu có độ đo lớn nhất.

Trong 2 chiều, kết quả trên nói rằng trong số các hình có cùng diện tích thì hình tròn có chu vi nhỏ nhất. Những người Hi Lạp cổ đại đã biết điều này hàng trăm năm trước công nguyên. Một so sánh nhỏ về trình độ toán học đáng kinh ngạc của họ: Trong sách *"Đại Thành Toán Pháp"* của cụ Lương Thế Vinh (1441–1496) ta biết $$\pi \approx 3$$, còn trước đó khoảng 1700 năm trong sách *"On the Measurement of the Circle"* cụ Archimedes (285–212 trước công nguyên) đã tính được $$3.1408 < \pi < 3.14285$$.

Bài toán đẳng chu còn gọi là bài toán Dido, bởi nó gắn liền với truyền thuyết về Nữ hoàng Dido (còn gọi là Elissa) của xứ Carthage (Tunisia). Trong sử thi anh hùng ca Aeneid của nhà thơ La Mã Virgil, năm 814 trước công nguyên, nàng Dido tới Tunisia và xin mua một mảnh đất cạnh bờ biển. Yêu cầu được chấp thuận, nhưng với điều kiện "vùng đất đó phải bao phủ được bởi một miếng da bò". Với tài năng toán học thiên bẩm, Dido đã cắt miếng da bò thành một mảnh dài và dùng nó để bọc quanh một vùng đất hình tròn rộng lớn, sau này là xứ Carthage.

Tuy vậy, các chứng minh chặt chẽ cho bài toán đẳng chu chỉ có từ thế kỷ XIX, khi phép tính vi tích phân đã được phát triển đầy đủ. Trong thời gian này, Steiner đã đưa ra một kỹ thuật tuyệt vời về đối xứng hoá, ngày nay gọi là Steiner symmetrization. Ý tưởng của ông là nếu cho trước một hình chưa phải là hình tròn, ông luôn tìm được một hình "đối xứng hơn" với cùng diện tích nhưng có chu vi nhỏ hơn. Tuy nhiên, Weierstrass đã nhận ra một vấn đề tinh tế, đó là để hoàn tất chứng minh thì cần phải chỉ ra sự tồn tại một hình với chu vi nhỏ nhất. Điều này đã thúc đẩy sự phát triển mạnh mẽ của phương pháp biến phân (calculus of variations). Cho tới năm 1884, H. A. Schwarz mới đưa ra được chứng minh hoàn chỉnh đầu tiên, bằng cách bổ sung một kỹ thuật đối xứng hoá mới, ngày nay gọi là Schwarz symmetrization.

Sau đó, nhiều chứng minh khác tiếp tục được tìm ra. Khoảng những năm 1950, Pólya và Szegö viết cuốn sách *"Isoperimetric Inequalities in Mathematical Physics"*, trong đó họ tiếp cận bài toán đẳng chu bằng cách phát triển các kỹ thuật đối xứng hoá của Steiner để chứng minh các bất đẳng thức hoán vị liên quan tới các đại lượng vật lý. Đây là công trình mở đường cho nhiều kết quả thú vị trong vật lý toán sau này.

Gần đây, mọi người vẫn tiếp tục nghiên cứu các dạng mở rộng cho bài toán đẳng chu. Năm 2014, Fusco và Julin chứng minh kết quả sau đây [4].

**Định lý 6 (Bất đẳng thức đẳng chu dạng mạnh).** Tồn tại một hằng số $$C_d > 0$$ sao cho với mọi tập $$\Omega \subset \mathbb{R}^d$$, ta có

$$\operatorname{Per}(\Omega) - \operatorname{Per}(\Omega^*) \ge C_d \inf_{y \in \mathbb{R}^d} \int_{\mathbb{R}^d} \frac{\chi_{\Omega^*}(x) - \chi_\Omega(x+y)}{\lvert x \rvert}\, dx.$$

Vì hàm $$\lvert x \rvert^{-1}$$ đối xứng giảm, từ bất đẳng thức Hardy-Littlewood ta biết rằng

$$\int_{\mathbb{R}^d} \frac{\chi_{\Omega^*}(x) - \chi_\Omega(x+y)}{\lvert x \rvert}\, dx \ge 0.$$

Hơn nữa, dấu "=" chỉ xảy ra khi $$\Omega$$ là một quả cầu.

Các nghiên cứu về bài toán đẳng chu cũng dẫn tới nhiều bước tiến quan trọng trong toán học hiện đại. Bạn đọc có thể xem thêm các bài báo tổng quan của D. Bandle [5] và của M. Ashbaugh và R. Benguria [6].

Thực ra bất đẳng thức đẳng chu có mặt ở rất nhiều nơi trong cuộc sống hàng ngày. Các chú mèo có thể không quan tâm lắm tới toán học, nhưng chúng biết chính xác làm thế nào để giảm thiểu diện tích tiếp xúc với môi trường trong những ngày lạnh giá.

## 3. Bài toán năng lượng hấp dẫn nội tại

Theo định luật hấp dẫn nổi tiếng của Newton, một chất điểm tại $$0 \in \mathbb{R}^3$$ với trọng lượng 1 tạo ra một thế năng $$-\lvert x \rvert^{-1}$$ tại vị trí $$x \in \mathbb{R}^3$$ (đạo hàm của nó cho ta lực hấp dẫn $$-\lvert x \rvert^{-2}$$, ở đây ta cho hằng số hấp dẫn bằng 1). Tổng quát hơn, nếu ta có một vật thể trong $$\mathbb{R}^3$$ với mật độ $$f : \mathbb{R}^3 \to [0, \infty)$$, thì thế năng của nó tạo ra tại vị trí $$x \in \mathbb{R}^3$$ là

$$V_f(x) = -f * \lvert x \rvert^{-1} = -\int_{\mathbb{R}^3} \frac{f(y)}{\lvert x - y \rvert}\, dy.$$

![Lát cắt 2 chiều của Newton potential](/public/epsilon/so-18/figures/fig03-1.svg)

*Hình 4: Một lát cắt 2 chiều của Newton potential $$V_{\chi_\Omega}$$ với $$\Omega$$ là một quả cầu trong $$\mathbb{R}^3$$ [8].*

Trong trường hợp vật thể có mật độ đồng nhất, tức $$f = \chi_\Omega$$ là hàm đặc trưng của một tập hợp $$\Omega \subset \mathbb{R}^3$$, thì tích phân của $$V_{\chi_\Omega}$$ trên $$\Omega$$ là năng lượng hấp dẫn nội tại của $$\Omega$$:

$$E_{\mathrm{N}}(\Omega) = -\int_\Omega \int_\Omega \frac{1}{\lvert x - y \rvert}\, dx\, dy.$$

Khoảng năm 1687, Newton đặt ra câu hỏi tìm giá trị cực tiểu của $$E_{\mathrm{N}}(\Omega)$$ trên mọi tập $$\Omega$$ có thể tích cho trước. Từ bất đẳng thức Riesz, ta thu được

**Định lý 7 (Bài toán năng lượng hấp dẫn nội tại).** Trong số các tập hợp $$\Omega \subset \mathbb{R}^3$$ có cùng thể tích, quả cầu có năng lượng hấp dẫn $$E_{\mathrm{N}}(\Omega)$$ nhỏ nhất.

Ngoài ra, ta cũng biết rằng với thể tích $$\lvert \Omega \rvert$$ cho trước, năng lượng hấp dẫn $$E_{\mathrm{N}}(\Omega)$$ luôn âm nhưng có thể gần 0 tuỳ ý (tức là không có giá trị cực đại). Điều này không hiển nhiên, nhưng có thể suy ra từ một định lý cơ bản của Newton.

**Định lý 8 (Newton).** Nếu $$f : \mathbb{R}^3 \to [0, \infty)$$ là hàm đối xứng tâm, tức là $$f(x) = f(y)$$ khi $$\lvert x \rvert = \lvert y \rvert$$, thì

$$\int_{\mathbb{R}^3} \frac{f(y)}{\lvert x - y \rvert}\, dy = \int_{\mathbb{R}^3} \frac{f(y)}{\max(\lvert x \rvert, \lvert y \rvert)}\, dy, \quad \forall x.$$

Định lý này là nền tảng toán học cho lý thuyết lực hấp dẫn của Newton. Giả sử ta xem trái đất là một quả cầu tâm $$0$$, bán kính $$R$$, với mật độ đồng nhất $$\rho > 0$$. Khi đó, nếu đứng tại một vị trí $$x \in \mathbb{R}^3$$ bên ngoài trái đất, chúng ta bị hút bởi lực hấp dẫn từ trái đất với thế năng bằng

$$-\int_{B(0, R)} \frac{\rho}{\lvert x - y \rvert}\, dy = -\int_{B(0, R)} \frac{\rho}{\max(\lvert x \rvert, \lvert y \rvert)}\, dy = -\frac{M}{\lvert x \rvert},$$

trong đó $$M = \rho \lvert B(0, R) \rvert$$ là trọng lượng của trái đất. Như vậy, lực hấp dẫn từ trái đất chỉ phụ thuộc vào trọng lượng trái đất và khoảng cách từ người đó tới tâm trái đất.

Tương tự, ta giả sử mặt trăng cũng là một quả cầu $$B(x_0, r)$$ ở xa trái đất (tức là $$\lvert x_0 \rvert > R + r$$), với mật độ $$\rho_0 > 0$$. Vì lực hấp dẫn từ trái đất tại mỗi điểm $$x \in \mathbb{R}^3$$ trên mặt trăng có thế năng là $$-M \lvert x \rvert^{-1}$$, tổng năng lượng hấp dẫn tương tác giữa mặt trăng và trái đất là

$$\begin{aligned}
-\int_{B(0, R)} \int_{B(x_0, r)} \frac{\rho \rho_0}{\lvert x - y \rvert}\, dx\, dy &= -\int_{B(x_0, r)} \frac{M \rho_0}{\lvert x \rvert}\, dx = -\int_{B(0, r)} \frac{M \rho_0}{\lvert x - x_0 \rvert}\, dx \\
&= -\int_{B(0, r)} \frac{M \rho_0}{\max(\lvert x \rvert, \lvert x_0 \rvert)}\, dx = -\int_{B(0, r)} \frac{M \rho_0}{\lvert x_0 \rvert}\, dx = -\frac{M m}{\lvert x_0 \rvert},
\end{aligned}$$

trong đó $$m = \rho_0 \lvert B(0, r) \rvert = \rho_0 \lvert B(x_0, r) \rvert$$ là trọng lượng của mặt trăng. Như vậy tổng năng lượng hấp dẫn chỉ phụ thuộc vào trọng lượng trái đất, trọng lượng mặt trăng, và khoảng cách từ tâm trái đất ($$0$$) tới tâm mặt trăng ($$x_0$$).

Quay lại với năng lượng hấp dẫn nội tại, với hình vành khăn $$\Omega = \{x \in \mathbb{R}^3 : r < \lvert x \rvert < R\}$$, theo định lý Newton ta có

$$E_{\mathrm{N}}(\Omega) = -\int_\Omega \int_\Omega \frac{1}{\lvert x - y \rvert}\, dx\, dy = -\int_\Omega \int_\Omega \frac{1}{\max(\lvert x \rvert, \lvert y \rvert)}\, dx\, dy \ge -\int_\Omega \int_\Omega \frac{1}{r}\, dx\, dy = -\frac{\lvert \Omega \rvert^2}{r}.$$

Do đó, với thể tích $$\lvert \Omega \rvert$$ cho trước, năng lượng $$E_{\mathrm{N}}(\Omega)$$ có thể gần 0 tuỳ ý.

Định lý Newton là một trong những đỉnh cao của Toán học thế kỷ XVII, cũng là điểm khởi đầu của lý thuyết thế năng (Potential theory). Ngày nay, chúng ta có thể chứng minh định lý Newton từ định lý giá trị trung bình (mean-value theorem) của hàm điều hoà (harmonic function).

**Định lý 9 (Định lý giá trị trung bình).** Giả sử hàm $$g$$ là dưới điều hoà (sub-harmonic), tức là $$\Delta g(x) \ge 0$$ với mọi $$x \in B(x_0, r) \subset \mathbb{R}^d$$. Khi đó

$$\frac{1}{\lvert B(x_0, r) \rvert} \int_{B(x_0, r)} g(y)\, dy \ge g(x_0).$$

Hệ quả là khi $$g$$ là hàm điều hoà, tức là $$\Delta g(x) = 0$$ với mọi $$x \in B(x_0, r) \subset \mathbb{R}^d$$, ta có

$$\frac{1}{\lvert B(x_0, r) \rvert} \int_{B(x_0, r)} g(y)\, dy = g(x_0).$$

Hàm số $$\lvert x \rvert^{-1}$$ là một hàm điều hoà trong $$\mathbb{R}^3 \setminus \{0\}$$. Với $$f = \chi_{B(0, R)}$$ và $$\lvert x \rvert > R$$, vì $$B(x, R) \subset \mathbb{R}^3 \setminus \{0\}$$ nên theo định lý giá trị trung bình ta có

$$\int_{\mathbb{R}^3} \frac{f(y)}{\lvert x - y \rvert}\, dy = \int_{B(x, R)} \frac{1}{\lvert y \rvert}\, dy = \frac{\lvert B(x, R) \rvert}{\lvert x \rvert} = \int_{\mathbb{R}^3} \frac{f(y)}{\max(\lvert x \rvert, \lvert y \rvert)}\, dy.$$

Đây là một trường hợp riêng của định lý Newton. Các bạn có thể tham khảo chứng minh đầy đủ của định lý Newton trong [1], chương 9.

Hàm số $$\lvert x \rvert^{-1}$$ không phải là một hàm điều hoà trên toàn $$\mathbb{R}^3$$ vì điểm kỳ dị tại $$0$$. Thực ra ta có

$$-\Delta \lvert x \rvert^{-1} = 4\pi \delta_0,$$

với $$\delta_0$$ là hàm Dirac-delta (đây không phải là một hàm số thông thường mà nên hiểu theo lý thuyết phân bố). Một cách tương đương, Newton potential $$V_f$$ thoả mãn phương trình Poisson

$$\Delta V_f = 4\pi f.$$

Chú ý rằng lực hút điện tích Coulomb có công thức rất giống lực hấp dẫn Newton. Do đó, về mặt toán học, các kết quả về potential $$\lvert x \rvert^{-1}$$ ở phía trên cũng có thể sử dụng để nghiên cứu tương tác điện tích.

## 4. Bài toán Gramov

Trong lĩnh vực vật lý hạt nhân, mô hình Gramov là một lý thuyết xấp xỉ trong đó một hạt nhân nguyên tử được mô tả như một giọt chất lỏng với mật độ đồng nhất. Lý thuyết này được Gramov đưa ra năm 1928, khi ông mới 24 tuổi và đang nghiên cứu sau tiến sĩ tại Copenhagen với Niels Bohr. Về mặt toán học, lý thuyết Gramov nói rằng nếu chúng ta xem hạt nhân như một tập hợp $$\Omega$$ trong $$\mathbb{R}^3$$, thì $$\Omega$$ là lời giải cho bài toán cực tiểu

$$E_{\mathrm{G}}(m) = \inf_{\lvert \Omega \rvert = m} \left\{ \operatorname{Per}(\Omega) + \frac{1}{2} \int_\Omega \int_\Omega \frac{1}{\lvert x - y \rvert}\, dx\, dy \right\}.$$

Ở đây $$m$$ là tổng số nucleon (gồm có proton và neutron). Đại lượng $$\operatorname{Per}(\Omega)$$ mô tả sức căng bề mặt của giọt chất lỏng, trong khi năng lượng Coulomb mô tả năng lượng điện tích nội tại giữa các proton.

Điều thú vị là trong số các tập hợp $$\Omega$$ với thể tích cho trước $$\lvert \Omega \rvert = m$$, thì các quả cầu cực tiểu hoá $$\operatorname{Per}(\Omega)$$ (theo bài toán đẳng chu), nhưng cực đại hoá năng lượng Coulomb (theo bài toán năng lượng điện tích nội tại). Nói nôm na, bài toán của Gramov là "cuộc hôn nhân của hai bài toán hình học cổ điển". Tuy nhiên, cuộc hôn nhân này rất mong manh, vì trong cuộc chiến giữa hai đại lượng, các sách vật lý đều khẳng định sẽ chỉ có một bên chiến thắng hoặc cả hai cùng thua, chứ không có một sự thoả hiệp win-win nào cả.

**Giả thuyết 1.** Bài toán $$E_{\mathrm{G}}(m)$$ có lời giải cực tiểu là một quả cầu khi

$$m \le m_* = 5 \cdot \frac{2 - 2^{2/3}}{2^{2/3} - 1} \approx 3.518.$$

Hơn nữa, khi $$m > m_*$$ thì $$E_{\mathrm{G}}(m)$$ không có cực tiểu.

Cụ thể hơn, giả thuyết ở đây là khi khối lượng hạt nhân đủ lớn, thì hạt nhân sẽ bị tách ra làm hai hạt nhân nhỏ hơn với khối lượng như nhau (đây cũng là cách để tính khối lượng tới hạn $$m_*$$). Giả thuyết này tương thích với lý thuyết phân rã hạt nhân (phân hạch) được tìm ra năm 1938 bởi hai nhà hoá học Otto Hahn và Fritz Strassmann cùng hai nhà vật lý học Lise Meitner và Otto Robert Frisch (Hahn được giải Nobel hoá học năm 1944 cho phát minh này). Trong thí nghiệm của mình, Hahn và Strassmann bắn các hạt neutron vào hạt nhân uranium và thu được một loại hạt nhân mới (barium). Họ viết thư tới Meitner kể về phát hiện của mình. Sau đó Meitner và Frisch chứng minh rằng hạt nhân uranium đã bị phân rã, hơn nữa còn tạo ra một năng lượng rất lớn. Hiện tượng phân hạch là cơ sở khoa học cho dự án Manhattan về bom nguyên tử trong chiến tranh thế giới thứ hai.

Mặc dù lý thuyết Gramov có trong rất nhiều sách giáo khoa về vật lý hạt nhân, giả thuyết căn bản về sự tồn tại (và không tồn tại) cực tiểu gần như không có bất kỳ kết quả toán học nào trong một thời gian dài. Năm 2014, Knüpfer và Muratov [10] đưa ra chứng minh đầu tiên cho kết quả sau đây:

**Định lý 10.** Tồn tại hai hằng số $$0 < m_1 < m_2$$ sao cho:

- Nếu $$m \le m_1$$, thì $$E_{\mathrm{G}}(m)$$ có cực tiểu duy nhất là một quả cầu.
- Nếu $$m > m_2$$, thì $$E_{\mathrm{G}}(m)$$ không có cực tiểu.

Cùng thời gian đó, Julin [11] đưa ra một chứng minh khác cho sự tồn tại cực tiểu với $$m$$ nhỏ, dựa trên bất đẳng thức đẳng chu dạng mạnh Fusco-Julin, đồng thời Lu và Otto đưa ra một chứng minh khác cho sự không tồn tại cực tiểu khi $$m$$ lớn, dựa trên các đánh giá trong lý thuyết độ đo hình học (geometric measure theory). Năm 2016, cùng với Frank và Killip [12], chúng tôi đưa ra một chứng minh mới rất ngắn gọn cho sự không tồn tại, đồng thời chỉ ra đánh giá định lượng $$m_2 \le 8$$. Chứng minh này, cùng với chứng minh của Julin cho sự tồn tại, sẽ được trình bày lại dưới đây. Bạn đọc hứng thú có thể tham khảo bài báo tổng quan của Choksi, Muratov và Topaloglu trên Notices of the AMS 2017 [13].

**Lời giải.** *Tồn tại cực tiểu nếu $$m$$ nhỏ:* Xét

$$D(\Omega) := \operatorname{Per}(\Omega) + \frac{1}{2} \int_\Omega \int_\Omega \frac{1}{\lvert x - y \rvert}\, dx\, dy - \operatorname{Per}(\Omega^*) - \frac{1}{2} \int_{\Omega^*} \int_{\Omega^*} \frac{1}{\lvert x - y \rvert}\, dx\, dy.$$

Bằng cách tịnh tiến $$\Omega$$ nếu cần thiết, từ bất đẳng thức đẳng chu dạng mạnh của Fusco và Julin, ta có

$$\operatorname{Per}(\Omega) - \operatorname{Per}(\Omega^*) \ge C_d \int_{\mathbb{R}^3} \frac{f(x)}{\lvert x \rvert}\, dx,$$

với $$f = \chi_{\Omega^*} - \chi_\Omega$$. Mặt khác, ta có thể viết

$$\begin{aligned}
\frac{1}{2} \int_{\mathbb{R}^3} \int_{\mathbb{R}^3} \frac{\chi_{\Omega}(x)\chi_{\Omega}(y)}{\lvert x - y \rvert}\, dx\, dy - \frac{1}{2} \int_{\mathbb{R}^3} \int_{\mathbb{R}^3} \frac{\chi_{\Omega^*}(x)\chi_{\Omega^*}(y)}{\lvert x - y \rvert}\, dx\, dy &= \frac{1}{2} \int_{\mathbb{R}^3} \int_{\mathbb{R}^3} \frac{f(x)f(y)}{\lvert x - y \rvert}\, dx\, dy - \int_{\mathbb{R}^3} \int_{\mathbb{R}^3} \frac{\chi_{\Omega^*}(x) f(y)}{\lvert x - y \rvert}\, dx\, dy.
\end{aligned}$$

Ta biết rằng Newton potential

$$V_f(x) = \int_{\mathbb{R}^3} \frac{f(y)}{\lvert x - y \rvert}\, dy,$$

thoả mãn phương trình Poisson $$-\Delta V_f(x) = 4\pi f(x)$$ với $$x \in \mathbb{R}^3$$. Do đó

$$\int_{\mathbb{R}^3} \int_{\mathbb{R}^3} \frac{f(x)f(y)}{\lvert x - y \rvert}\, dx\, dy = \frac{1}{4\pi} \int_{\mathbb{R}^3} (-\Delta V_f(x)) V_f(x)\, dx = \frac{1}{4\pi} \int_{\mathbb{R}^3} \lvert \nabla V_f(x) \rvert^2\, dx \ge 0.$$

Hơn nữa, $$V_f$$ là hàm dưới điều hoà trên $$\Omega^*$$ vì

$$-\Delta V_f(x) = 4\pi f(x) = 4\pi(\chi_{\Omega^*}(x) - \chi_\Omega(x)) \ge 0 \quad \forall x \in \Omega^*.$$

(Tức là $$\Delta (-V_f)(x) \le 0$$; theo định lý giá trị trung bình cho $$V_f$$ với $$-\Delta V_f \ge 0$$ ta có giá trị trung bình trên quả cầu lớn hơn hoặc bằng giá trị tại tâm.) Do đó, theo định lý giá trị trung bình, ta thu được

$$\int_{\mathbb{R}^3} \int_{\mathbb{R}^3} \frac{\chi_{\Omega^*}(x) f(y)}{\lvert x - y \rvert}\, dx\, dy = \int_{\Omega^*} V_f(x)\, dx \le \lvert \Omega^* \rvert V_f(0) = \lvert \Omega \rvert \int_{\mathbb{R}^3} \frac{f(x)}{\lvert x \rvert}\, dx$$

(với dấu bất đẳng thức theo đúng chiều trên thì $$- \int_{\Omega^*} V_f(x)\, dx \ge -\lvert \Omega \rvert \int_{\mathbb{R}^3} \frac{f(x)}{\lvert x \rvert}\, dx$$). Vậy tóm lại

$$D(\Omega) \ge (C_d - \lvert \Omega \rvert) \int_{\mathbb{R}^3} \frac{f(x)}{\lvert x \rvert}\, dx.$$

Theo bất đẳng thức Hardy-Littlewood, ta biết rằng $$\int_{\mathbb{R}^3} \frac{f(x)}{\lvert x \rvert}\, dx \ge 0$$, và dấu "=" chỉ xảy ra khi $$\Omega$$ là một quả cầu. Do đó, nếu $$\lvert \Omega \rvert = m < C_d$$, thì $$D(\Omega) \ge 0$$ và dấu "=" chỉ xảy ra khi $$\Omega$$ là một quả cầu. Vậy nếu $$m < C_d$$ thì $$E_{\mathrm{G}}(m)$$ có cực tiểu duy nhất là một quả cầu.

*Không tồn tại cực tiểu nếu $$m > 8$$:* Giả sử $$E_{\mathrm{G}}(m)$$ có một cực tiểu là $$\Omega$$. Ta cắt $$\Omega$$ thành hai phần bằng một mặt phẳng $$H$$ trong $$\mathbb{R}^3$$, tức là

$$\Omega = \Omega^+ \cup \Omega^- \quad \text{với} \quad \Omega^\pm = \Omega \cap H^\pm,$$

trong đó $$H^+, H^-$$ là phần không gian nằm bên phải và bên trái của mặt phẳng $$H$$. Sau đó, ta di chuyển $$\Omega^-$$ ra xa $$\Omega^+$$ bằng một phép tịnh tiến $$R$$. Vì $$\Omega$$ là một tập cực tiểu, năng lượng của nó không vượt quá năng lượng của $$\Omega^+ \cup R\Omega^-$$. Khi lấy $$R \to \infty$$, năng lượng của $$\Omega^+ \cup R\Omega^-$$ trở thành tổng năng lượng của $$\Omega^+$$ và $$\Omega^-$$. Do đó, ta có

$$\operatorname{Per}(\Omega) + \frac{1}{2} \int_\Omega \int_\Omega \frac{1}{\lvert x - y \rvert}\, dx\, dy \le \operatorname{Per}(\Omega^+) + \frac{1}{2} \int_{\Omega^+} \int_{\Omega^+} \frac{1}{\lvert x - y \rvert}\, dx\, dy + \operatorname{Per}(\Omega^-) + \frac{1}{2} \int_{\Omega^-} \int_{\Omega^-} \frac{1}{\lvert x - y \rvert}\, dx\, dy.$$

Bất đẳng thức này tương đương với

$$2 \mathcal{H}^2(\Omega \cap H) \ge \int_{\Omega^+} \int_{\Omega^-} \frac{1}{\lvert x - y \rvert}\, dx\, dy,$$

trong đó $$\mathcal{H}^2(\Omega \cap H)$$ là độ đo 2 chiều (Hausdorff measure) của phần giao $$\Omega \cap H$$.

Tiếp theo, ta tham số hoá mặt phẳng $$H$$: Lấy $$\nu$$ là một vector đơn vị trong $$\mathbb{R}^3$$, lấy $$\ell \in \mathbb{R}$$ và chọn

$$H_{\nu, \ell} = \{x \in \mathbb{R}^3 : \nu \cdot x = \ell\},$$

khi đó

$$H_{\nu, \ell}^+ = \{x \in \mathbb{R}^3 : \nu \cdot x > \ell\}, \qquad H_{\nu, \ell}^- = \{x \in \mathbb{R}^3 : \nu \cdot x < \ell\}.$$

Từ bất đẳng thức

$$2 \mathcal{H}^2(\Omega \cap H_{\nu, \ell}) \ge \int_{\Omega^+} \int_{\Omega^-} \frac{1}{\lvert x - y \rvert}\, dx\, dy = \int_\Omega \int_\Omega \frac{\chi_{(\nu \cdot x > \ell > \nu \cdot y)}}{\lvert x - y \rvert}\, dx\, dy,$$

ta lấy tích phân theo $$\ell \in \mathbb{R}$$ (tức là ta tịnh tiến mặt phẳng $$H$$ để quét toàn bộ $$\mathbb{R}^3$$). Theo định lý Fubini, ta có

$$\int_{\mathbb{R}} \mathcal{H}^2(\Omega \cap H_{\nu, \ell})\, d\ell = \lvert \Omega \rvert.$$

Hơn nữa, với hàm đặc trưng $$\chi_{(\nu \cdot x > \ell > \nu \cdot y)}$$ ta có

$$\int_{\mathbb{R}} \chi_{(\nu \cdot x > \ell > \nu \cdot y)}\, d\ell = [\nu \cdot x - \nu \cdot y]_+ = [\nu \cdot (x - y)]_+,$$

trong đó $$[t]_+ = \max(t, 0)$$. Tóm lại, chúng ta thu được

$$2 \lvert \Omega \rvert \ge \int_\Omega \int_\Omega \frac{[\nu \cdot (x - y)]_+}{\lvert x - y \rvert}\, dx\, dy.$$

Cuối cùng, lấy trung bình với mọi vector đơn vị $$\nu \in \mathbb{S}^2 \subset \mathbb{R}^3$$ và sử dụng

$$\int_{\mathbb{S}^2} [\nu \cdot z]_+\, \frac{d\nu}{4\pi} = \frac{\lvert z \rvert}{2} \int_0^{\pi/2} \cos\theta \sin\theta\, d\theta = \frac{\lvert z \rvert}{4},$$

với $$z = x - y$$, chúng ta có thể kết luận

$$2 \lvert \Omega \rvert \ge \int_\Omega \int_\Omega \frac{\lvert x - y \rvert}{4 \lvert x - y \rvert}\, dx\, dy = \frac{1}{4} \lvert \Omega \rvert^2,$$

tức là $$\lvert \Omega \rvert \le 8$$. Nói cách khác, nếu $$m > 8$$, thì bài toán $$E_{\mathrm{G}}(m)$$ không có cực tiểu. $$\square$$

## 5. Bài toán ion hoá

Tương tự với bài toán Gramov, ta có câu hỏi: "Một hạt nhân mang được bao nhiêu electron?" Trong chương trình hoá học lớp 10, chúng ta biết là mỗi nguyên tử trung hoà có số electron đúng bằng điện tích hạt nhân. Nếu số electron khác với điện tích hạt nhân, chúng ta thu được ion dương hoặc ion âm. Về mặt nguyên tắc, tất cả các ion dương đều tồn tại. Tuy nhiên, thực nghiệm chỉ ra rằng chỉ có ion âm với điện tích $$-1$$ hoặc tối đa là $$-2$$ mà thôi. Việc chứng minh vấn đề này bằng toán là một thách thức lớn trong vật lý toán hiện đại, gọi là bài toán ion hoá.

Để phát biểu chính xác bài toán, chúng ta cần sử dụng các tiên đề cơ bản của vật lý lượng tử. Xét một nguyên tử bao gồm một hạt nhân điện tích $$Z > 0$$ cố định tại gốc toạ độ $$0 \in \mathbb{R}^3$$ và $$N$$ electron với điện tích $$-1$$ chuyển động xung quanh. Vì electron là các hạt lượng tử, chúng được mô tả bằng một hàm sóng $$\Psi(x_1, \dots, x_N)$$ trong đó $$x_n \in \mathbb{R}^3$$ là vị trí của electron thứ $$n$$. Đại lượng $$\lvert \Psi \rvert^2$$ cho ta mật độ xác suất của các electron, do đó

$$\int_{\mathbb{R}^{3N}} \lvert \Psi(x_1, \dots, x_N) \rvert^2\, dx_1\, dx_2 \cdots dx_N = 1.$$

Hơn nữa, hàm sóng này phải thoả mãn tính phản đối xứng

$$\Psi(x_1, \dots, x_i, \dots, x_j, \dots, x_N) = -\Psi(x_1, \dots, x_j, \dots, x_i, \dots, x_N), \quad i \neq j.$$

Điều này đảm bảo nguyên lý loại trừ Pauli là hai electron không thể có chung một vị trí (nếu $$x_i = x_j$$ với $$i \neq j$$ thì $$\Psi = 0$$)[^1]. Ở trạng thái ổn định nhất, hàm sóng $$\Psi$$ cực tiểu hoá hàm năng lượng

$$E(N) = \inf_\Psi \int_{\mathbb{R}^{3N}} \left( \sum_{i=1}^N \lvert \nabla_{x_i} \Psi \rvert^2 - \sum_{i=1}^N \frac{Z}{\lvert x_i \rvert} \lvert \Psi \rvert^2 + \sum_{1 \le i < j \le N} \frac{1}{\lvert x_i - x_j \rvert} \lvert \Psi \rvert^2 \right) dx_1\, dx_2 \cdots dx_N.$$

Trong hàm năng lượng ta có động năng của electron, tương tác Coulomb giữa electron và hạt nhân (lực hút), và tương tác Coulomb giữa các electron với nhau (lực đẩy).

Trong những năm 1960, G. M. Zhislin chứng minh rằng nếu $$N \le Z$$, thì bài toán $$E(N)$$ luôn có một hàm sóng cực tiểu. Hàm sóng này gọi là trạng thái nền (ground state) và thoả mãn phương trình Schrödinger

$$\left( -\sum_{i=1}^N \Delta_{x_i} - \sum_{i=1}^N \frac{Z}{\lvert x_i \rvert} + \sum_{1 \le i < j \le N} \frac{1}{\lvert x_i - x_j \rvert} \right) \Psi = E(N) \Psi.$$

Nói cách khác, một hạt nhân điện tích $$Z$$ có thể mang $$1, 2, \dots, Z$$ electron (tức là nguyên tử trung hoà và mọi ion dương đều tồn tại). Mặt khác, ta có

**Giả thuyết 2.** Nếu $$E(N)$$ có cực tiểu, thì $$N \le Z + C$$ với một hằng số $$C$$ độc lập với $$Z$$ (thực nghiệm cho thấy ta có thể chọn hằng số $$C = 1$$ hoặc $$2$$).

Đây là bài toán thứ 9 trong danh sách 15 bài toán mở về toán tử Schrödinger của Barry Simon [14]. Trong danh sách này, bài toán số 4 (Ten Martini problem) và bài toán số 5 (độ đo phổ của Almost-Mathieu operator) đã được giải bởi Avila-Jitomirskaya và Avila-Krikorian (Avila nhận giải Field năm 2014 cho các đóng góp này).

Giả thuyết ion hoá khá hiển nhiên về mặt trực giác, vì nếu một nguyên tử có số electron vượt quá nhiều điện tích hạt nhân, thì electron ngoài cùng (có điện tích âm) sẽ bị đẩy bởi phần còn lại (có tổng điện tích cũng âm). Tuy nhiên, chứng minh điều này bằng toán học hoàn toàn không tầm thường.

Năm 1982, Sigal và Ruskai chứng minh một cách độc lập rằng nếu $$E(N)$$ có cực tiểu, thì $$N \le N_c$$ với một số hữu hạn $$N_c = N_c(Z) < \infty$$. Năm 1984, Lieb đưa ra một chứng minh mới, ngắn gọn hơn và đưa ra đánh giá định lượng $$N_c \le 2Z$$. Ý tưởng của Lieb là nhân hai vế phương trình Schrödinger với $$\lvert x_N \rvert \Psi_N$$ và nghiên cứu tương tác giữa electron thứ $$N$$ với phần còn lại của nguyên tử (ý tưởng này được đề xuất trước đó bởi Benguria trong một mô hình đơn giản hơn). Năm 2012, tác giả chứng minh rằng $$N_c \le 1.22Z + 3Z^{1/3}$$, cải thiện kết quả của Lieb cho $$Z \ge 6$$. Về các kết quả liên quan, bạn đọc có thể tham khảo thêm trong [15].

Trong khuôn khổ bài viết này, tác giả sẽ trình bày một lời giải cho bài toán ion hoá trong một mô hình đơn giản hơn, gọi là lý thuyết Thomas-Fermi. Lý thuyết này được Llewellyn Thomas và Enrico Fermi đưa ra một cách độc lập năm 1927, trong đó thay vì xét hàm sóng của $$N$$ electron, họ chỉ tập trung vào hàm mật độ $$f : \mathbb{R}^3 \to [0, \infty)$$ với $$\int_{\mathbb{R}^3} f(x)\, dx = N$$. Khi đó năng lượng nền của các electron được tính bằng

$$E_{\mathrm{TF}}(N) = \inf_f \left\{ \int_{\mathbb{R}^3} f^{5/3}(x)\, dx - \int_{\mathbb{R}^3} \frac{Z}{\lvert x \rvert} f(x)\, dx + \frac{1}{2} \int_{\mathbb{R}^3} \int_{\mathbb{R}^3} \frac{f(x)f(y)}{\lvert x - y \rvert}\, dx\, dy \right\}.$$

Lý thuyết Thomas-Fermi được nghiên cứu bởi Lieb và Simon năm 1977. Họ quan sát rằng hàm năng lượng là một hàm lồi theo $$f$$, do đó nếu cực tiểu tồn tại thì nó là duy nhất và thoả mãn tính đối xứng tâm ($$f(x) = f(y)$$ nếu $$\lvert x \rvert = \lvert y \rvert$$). Hơn nữa, nó thoả mãn phương trình Thomas-Fermi

$$\frac{5}{3} \cdot f^{2/3}(x) = \left[ \frac{Z}{\lvert x \rvert} - f * \lvert x \rvert^{-1} - \mu \right]_+ = \left[ \frac{Z}{\lvert x \rvert} - \int_{\mathbb{R}^3} \frac{f(y)}{\max(\lvert x \rvert, \lvert y \rvert)}\, dy - \mu \right]_+, \quad \forall x \in \mathbb{R}^3 \setminus \{0\},$$

với hằng số $$\mu \in (-\infty, 0]$$ (đây là nhân tử Lagrange liên quan tới ràng buộc $$\int_{\mathbb{R}^3} f(x)\, dx = N$$). Ở đây ta đã sử dụng định lý Newton để viết lại vế phải của phương trình Thomas-Fermi. Sử dụng các tính chất này, Lieb và Simon chứng minh được

**Định lý 11.** Bài toán Thomas-Fermi $$E_{\mathrm{TF}}(N)$$ có một cực tiểu khi và chỉ khi $$N \le Z$$.

Sự tồn tại cực tiểu khi $$N \le Z$$ là khá đơn giản, tương tự như định lý Zhislin cho phương trình Schrödinger. Chứng minh không tồn tại cực tiểu khi $$N > Z$$ thì phức tạp hơn. Lieb và Simon sử dụng nguyên lý cực đại một cách khéo léo vào phương trình Thomas-Fermi. Dưới đây, tác giả trình bày một chứng minh khác, sơ cấp hơn, chỉ sử dụng bất đẳng thức AM-GM!

**Lời giải.** Giả sử bài toán Thomas-Fermi $$E_{\mathrm{TF}}(N)$$ có một cực tiểu $$f$$. Nhân hai vế phương trình Thomas-Fermi với $$\lvert x \rvert^k f(x)$$ với một số mũ $$k \ge 1$$, ta có

$$\frac{5}{3} \cdot \lvert x \rvert^k \cdot f^{5/3}(x) = \left[ \frac{Z}{\lvert x \rvert} - \int_{\mathbb{R}^3} \frac{f(y)}{\max(\lvert x \rvert, \lvert y \rvert)}\, dy - \mu \right] \lvert x \rvert^k f(x), \quad \forall x \in \mathbb{R}^3.$$

Ở đây ta có thể bỏ dấu phần dương của biểu thức trong ngoặc $$[\cdot]$$, bởi nếu biểu thức này là âm tại $$x$$, thì $$f(x) = 0$$ do phương trình Thomas-Fermi, và khi đó đẳng thức phía trên vẫn đúng vì hai vế bằng 0. Vì $$\mu \le 0$$ (nên $$-\mu \ge 0$$; trong bản gốc viết:), ta có

$$\left[ \frac{Z}{\lvert x \rvert} - \int_{\mathbb{R}^3} \frac{f(y)}{\max(\lvert x \rvert, \lvert y \rvert)}\, dy \right] \lvert x \rvert^k f(x) \ge 0 \quad \forall x \in \mathbb{R}^3.$$

Lấy tích phân với $$x \in \mathbb{R}^3$$ ta thu được

$$Z \int_{\mathbb{R}^3} \lvert x \rvert^{k-1} f(x)\, dx \ge \int_{\mathbb{R}^3} \int_{\mathbb{R}^3} \frac{\lvert x \rvert^k f(x) f(y)}{\max(\lvert x \rvert, \lvert y \rvert)}\, dx\, dy.$$

Sử dụng tính đối xứng của $$x$$ và $$y$$ của biểu thức bên phải, ta có

$$Z \int_{\mathbb{R}^3} \lvert x \rvert^{k-1} f(x)\, dx \ge \int_{\mathbb{R}^3} \int_{\mathbb{R}^3} \frac{(\lvert x \rvert^k + \lvert y \rvert^k) f(x) f(y)}{2 \max(\lvert x \rvert, \lvert y \rvert)}\, dx\, dy.$$

Cách viết đối xứng này cho phép chúng ta sử dụng bất đẳng thức

$$\frac{\lvert x \rvert^k + \lvert y \rvert^k}{2 \max(\lvert x \rvert, \lvert y \rvert)} \ge \frac{1}{2}\left(1 - \frac{1}{k}\right)\bigl(\lvert x \rvert^{k-1} + \lvert y \rvert^{k-1}\bigr)$$

(có thể dùng bất đẳng thức AM-GM). Điều này dẫn tới

$$\begin{aligned}
Z \int_{\mathbb{R}^3} \lvert x \rvert^{k-1} f(x)\, dx &\ge \frac{1}{2}\left(1 - \frac{1}{k}\right) \int_{\mathbb{R}^3} \int_{\mathbb{R}^3} \bigl(\lvert x \rvert^{k-1} + \lvert y \rvert^{k-1}\bigr) f(x) f(y)\, dx\, dy \\
&= \left(1 - \frac{1}{k}\right) \left(\int_{\mathbb{R}^3} f(y)\, dy\right) \left(\int_{\mathbb{R}^3} \lvert x \rvert^{k-1} f(x)\, dx\right).
\end{aligned}$$

Điều này tương đương với

$$Z \ge \left(1 - \frac{1}{k}\right) \int_{\mathbb{R}^3} f(y)\, dy = \left(1 - \frac{1}{k}\right) N. \tag{2}$$

Vì (2) đúng với mọi $$k \ge 1$$, ta có thể lấy $$k \to \infty$$ và suy ra $$Z \ge \int_{\mathbb{R}^3} f = N$$. $$\square$$

Định lý trên tuy giải quyết bài toán ion hoá cho lý thuyết Thomas-Fermi, nhưng cũng chứng tỏ rằng lý thuyết Thomas-Fermi không quá chính xác, bởi nó không dự đoán được sự tồn tại của các ion âm trong thực tế. Trong hoá học lượng tử (chẳng hạn các tính toán xây dựng nên bảng tuần hoàn hoá học ngày nay), mọi người sử dụng các mô hình tương tự như lý thuyết Thomas-Fermi nhưng có những hiệu chỉnh thích hợp. Một trong những mô hình như vậy gọi là lý thuyết Thomas-Fermi-Dirac-von Weizsäcker, trong đó năng lượng nền của $$N$$ electron được tính bằng

$$E_{\mathrm{TFDW}}(N) = \inf_f \left\{ \int_{\mathbb{R}^3} f^{5/3}(x)\, dx + c_{\mathrm{W}} \int_{\mathbb{R}^3} \lvert \nabla \sqrt{f(x)} \rvert^2\, dx - \int_{\mathbb{R}^3} \frac{Z}{\lvert x \rvert} f(x)\, dx + \frac{1}{2} \int_{\mathbb{R}^3} \int_{\mathbb{R}^3} \frac{f(x)f(y)}{\lvert x - y \rvert}\, dx\, dy - c_{\mathrm{D}} \int_{\mathbb{R}^3} f^{4/3}(x)\, dx \right\}.$$

Các số hạng với hệ số $$c_{\mathrm{D}} > 0, c_{\mathrm{W}} > 0$$ được đề xuất bởi Dirac (1928) và von Weizsäcker (1935). Năm 1987, P.-L. Lions chứng minh sự tồn tại của mọi ion dương và nguyên tử trung hoà trong mô hình TFDW, sử dụng phương pháp "concentration-compactness" (ông nhận giải Field năm 1994 cho các đóng góp về phương trình đạo hàm riêng phi tuyến). Năm 1993, Le Bris chứng minh rằng một số ion âm có thể tồn tại trong mô hình TFDW. Mặt khác, vấn đề không tồn tại cực tiểu khi $$N$$ lớn là một bài toán mở trong nhiều năm, một trong những lý do chính là kỹ thuật nhân phương trình với $$\lvert x \rvert$$ không sử dụng được vì số hạng Dirac có thể rất âm. Năm 2017, cùng với Frank và Van den Bosch, chúng tôi chứng minh được giả thuyết ion hoá cho mô hình TFDW bằng một kỹ thuật hoàn toàn khác.

**Định lý 12.** Nếu bài toán $$E_{\mathrm{TFDW}}(N)$$ có một cực tiểu, thì $$N \le Z + C$$ với một hằng số $$C > 0$$ độc lập với $$Z$$.

Chứng minh kết quả trên sử dụng ý tưởng từ bài toán Gramov. Cụ thể hơn, lời giải cực tiểu được cắt bằng các mặt phẳng và biến đổi tịnh tiến một cách thích hợp. Điều này cho phép kiểm soát số electron xa hạt nhân. Mặt khác, các electron rất gần hạt nhân tuân theo lý thuyết Thomas-Fermi. Với các electron trung gian, chúng tôi sử dụng một phép lặp để cải tiến các đánh giá "xa" và "gần" một cách liên tục (ý tưởng này được Solovej sử dụng trước đây cho lý thuyết Hartree-Fock [16]). Bạn đọc quan tâm có thể xem thêm trong [17].

Để kết thúc, tôi xin giới thiệu một bài toán liên quan trong danh sách của Simon. Ngược lại với ion âm, nếu nguyên tử trung hoà bị mất một số electron, chúng ta thu được ion dương. Năng lượng cần thiết để tách một electron ra khỏi nguyên tử trung hoà gọi là năng lượng ion hóa

$$I(Z) = E(Z) - E(Z - 1).$$

Đây là đại lượng rất quan trọng trong các phản ứng hoá học. Bài toán thứ 10 của Simon liên quan tới công thức tiệm cận của $$I(Z)$$ khi $$Z \to \infty$$. Nói riêng, ta có

**Giả thuyết 3.** Ta có $$C_1 \le I(Z) \le C_2$$ với hai hằng số $$C_1, C_2 > 0$$ độc lập với $$Z$$.

Năm 1990, Seco, Sigal và Solovej [18] chứng minh rằng $$I(Z) \le C Z^{20/21}$$.

Trong bảng tuần hoàn hoá học, khi điện tích hạt nhân tăng, năng lượng ion hoá thay đổi theo kiểu "zích zắc": Giảm với các nguyên tử cùng một nhóm, nhưng tăng với các nguyên tử cùng chu kỳ.

![Năng lượng ion hoá theo số hiệu nguyên tử](/public/epsilon/so-18/figures/fig03-2.svg)

*Hình 6: Năng lượng ion hoá (ionization energy) [19].*

Do đó, về mặt toán học, chúng ta có thể dự đoán rằng trong một bảng tuần hoàn "vô hạn", năng lượng ion hoá sẽ tuần hoàn xung quanh một số giá trị cố định. Cũng tương tự như giả thuyết về ion âm, bài toán về năng lượng ion hoá đã được kiểm chứng bằng các mô hình xấp xỉ. Tuy nhiên, chứng minh điều này cho phương trình Schrödinger hoàn chỉnh vẫn còn là một bài toán mở.

## Tài liệu tham khảo

1. M. Loss, E. H. Lieb, *Analysis*, American Mathematical Society, 1997.
2. A. Burchard, *A Short Course on Rearrangement Inequalities*, Lecture Notes 2009. `https://www.math.toronto.edu/almut/rearrange.pdf`
3. `https://commons.wikimedia.org/wiki/File:Dido_purchases_Land_for_the_Foundation_of_Carthage.jpg`
4. N. Fusco, V. Julin, *A strong form of the Quantitative Isoperimetric inequality*, Calc. Var. PDEs. 50 (2014), pp. 925–937.
5. C. Bandle, *Dido's Problem and Its Impact on Modern Mathematics*, Notices of the AMS, October 2017. `https://www.ams.org/publications/journals/notices/201709/rnoti-p980.pdf`
6. M. Ashbaugh, R. Benguria, *The problem of Queen Dido*. `https://faculty.math.illinois.edu/~laugesen/dido-isoperimetry-history.pdf`
7. `https://www.reddit.com/r/cats/comments/71vihp/sleeping_in_circles/`
8. `https://commons.wikimedia.org/wiki/File:GravityPotential.jpg`
9. `https://commons.wikimedia.org/wiki/File:DBP_1979_1020_Otto_Hahn_Kernspaltung.jpg`
10. C. B. Muratov, H. Knüpfer, *On an isoperimetric problem with a competing nonlocal term II: The general case*, Comm. Pure Appl. Math. 67 (2014), pp. 1974–1994.
11. V. Julin, *Isoperimetric problem with a Coulombic repulsive term*, Indiana Univ. Math. J. 63 (2014), 77–89.
12. R. L. Frank, R. Killip, P. T. Nam, *Nonexistence of large nuclei in the liquid drop model*, Lett. Math. Phys. 106 (2016), 1033–1036.
13. R. Choksi, C. B. Muratov, I. Topaloglu, *An Old Problem Resurfaces Nonlocally: Gamow's Liquid Drops Inspire Today's Research and Applications*, Notices of the AMS, December 2017. `https://www.ams.org/publications/journals/notices/201711/rnoti-p1275.pdf`
14. B. Simon, *Schrödinger Operators in the Twenty-First Century*, 2000. `https://mathworld.wolfram.com/SimonsProblems.html`
15. P. T. Nam, *On the number of electrons that a nucleus can bind*, Proceedings of the International Congress on Mathematical Physics 2012. `https://arxiv.org/pdf/1209.3642.pdf`
16. J. P. Solovej, *The Ionization Conjecture in Hartree-Fock Theory*, Ann. of Math. (2) 158 (2003), 509–576.
17. R. L. Frank, P. T. Nam, H. Van den Bosch, *The ionization conjecture in Thomas-Fermi-Dirac-von Weizsäcker theory*, Comm. Pure Appl. Math. 71 (2018), 577–614.
18. L. A. Seco, I. M. Sigal, J. P. Solovej, *Bound on the ionization energy of large atoms*, Comm. Math. Phys. 131 (1990), 307–315.
19. `http://chemed.chem.purdue.edu/genchem/topicreview/bp/ch7/ie_ea.html`

[^1]: Chính xác hơn, "vị trí lượng tử" của mỗi electron bao gồm tọa độ trong không gian và cả sự quay nội tại gọi là spin. Trong thực tế, mỗi electron có 2 trạng thái spin, nên trong chương trình hóa học lớp 10 ta biết là mỗi "orbital" chỉ có tối đa 2 electron. Ở đây để đơn giản chúng ta bỏ qua spin.
