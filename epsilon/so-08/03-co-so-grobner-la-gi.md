---
layout: epsilon_article
issue_slug: "so-08"
slug: "03-co-so-grobner-la-gi"
section: "Toán học hiện đại"
title: "Cơ sở Gröbner là gì?"
author: "Bernd Sturmfels"
pages: "21–24"
year: 2016
lang: vi
permalink: /epsilon/so-08/co-so-grobner-la-gi/
---

*Bernd Sturmfels – Đại Học California, Berkeley, Mỹ*

*Bài viết được Nguyễn Vũ Duy Linh dịch từ bài báo “What is Groebner basis” của giáo sư Bernd Sturmfels đăng trên tạp chí Notice of AMS, volume 52, number 10, 2005.*

Một cơ sở Gröbner là một tập hợp các đa thức nhiều biến có các tính chất mong muốn về giải thuật. Mỗi tập hợp các đa thức có thể biến đổi thành một cơ sở Gröbner. Quá trình biến đổi này tổng quát hóa ba kỹ thuật quen thuộc: Phép khử Gauss để giải hệ phương trình tuyến tính, thuật toán Euclide để tính ước chung lớn nhất của hai đa thức một biến và thuật toán đơn hình trong qui hoạch tuyến tính (xem [3]). Chẳng hạn, đầu vào của phép khử Gauss là tập các dạng tuyến tính sau

$$\zeta = \{2x + 3y + 4z - 5,\; 3x + 4y + 5z - 2\},$$

Và thuật toán biến đổi $$\zeta$$ thành cơ sở Gröbner

$$\varrho = \{\underline{x} - z + 14,\; \underline{y} + 2z - 11\}.$$

Gọi $$K$$ là một trường bất kỳ, chẳng hạn như trường số thực $$K = \mathbb{R}$$, trường số phức $$K = \mathbb{C}$$, trường số hữu tỉ $$K = \mathbb{Q}$$, hay là trường hữu hạn $$K = \mathbb{F}_p$$. Ta ký hiệu $$K[x_1, \dots, x_n]$$ là vành các đa thức $$n$$ biến $$x_i$$ với hệ số trong trường $$K$$. Nếu $$F$$ là một tập hợp bất kỳ các đa thức thì ideal sinh bởi $$\zeta$$ là tập hợp $$\langle \zeta \rangle$$ bao gồm mọi tổ hợp tuyến tính các đa thức của $$\zeta$$

$$\langle \zeta \rangle = \{p_1 f_1 + \cdots + p_r f_r : f_1, \dots, f_r \in \zeta \text{ và } p_1, \dots, p_r \in K[x_1, \dots, x_n]\}.$$

Trong ví dụ của chúng ta, tập $$\zeta$$ và cơ sở Gröbner $$\varrho$$ của nó sinh ra cùng một ideal $$\langle \varrho \rangle = \langle \zeta \rangle$$. Theo định lý Hilbert về cơ sở, mỗi một ideal trong $$K[x_1, x_2, \dots, x_n]$$ có dạng $$I = \langle \zeta \rangle$$, nghĩa là nó được sinh ra bởi một tập hữu hạn $$\zeta$$ các đa thức.

Một *thứ tự đơn thức* trên $$K[x_1, x_2, \dots, x_n]$$ là một thứ tự toàn phần $$\prec$$ trên tập hợp tất cả các đơn thức $$x^a = x_1^{a_1} x_2^{a_2} \cdots x_n^{a_n}$$ với hai tính chất sau

(1) Nó là nhân tính, nghĩa là $$x^a \prec x^b$$ kéo theo $$x^{a+c} \prec x^{b+c}$$ với mọi $$a, b, c \in \mathbb{N}^n$$.

(2) Đơn thức hằng là nhỏ nhất, có nghĩa là $$1 \prec x^a$$ với mọi $$a \in \mathbb{N}^n \setminus \{0\}$$.

Một ví dụ của thứ tự đơn thức (với $$n = 2$$) là *thứ tự từ điển phân bậc*

$$1 \prec x_1 \prec x_2 \prec x_1^2 \prec x_1 x_2 \prec x_2^2 \prec x_3^2 \prec x_1^2 x_2 \prec \cdots$$

Nếu chúng ta cố định thứ tự đơn thức $$\prec$$, khi đó mỗi đa thức có duy nhất một số hạng khởi đầu $$\operatorname{in}_\prec(f) = x^a$$. Đó là đơn thức $$\prec$$-cực đại $$x^a$$ xuất hiện trong khai triển của $$f$$ với hệ số khác không. Chúng ta viết các số hạng của $$f$$ theo thứ tự $$\prec$$-giảm dần, và thông thường chúng ta gạch dưới số hạng khởi đầu. Chẳng hạn, một đa thức bậc hai có thể được viết như sau:

$$f = \underline{3x_2^2} + 5x_1 x_2 + 7x_1^2 + 11x_1 + 13x_2 + 17.$$

Giả sử $$I$$ là một ideal của $$K[x_1, \dots, x_n]$$. Khi đó ideal khởi đầu của nó $$\operatorname{in}_\prec(I)$$ là ideal sinh ra bởi số hạng khởi đầu của tất cả đa thức trong $$I$$:

$$\operatorname{in}_\prec(I) = \langle \operatorname{in}_\prec(f) : f \in I \rangle.$$

Một tập con hữu hạn $$\varrho$$ của $$I$$ là một *cơ sở Gröbner* tương ứng với thứ tự theo số hạng $$\prec$$ nếu như các số hạng khởi đầu của các phần tử trong $$\varrho$$ đủ để sinh ra ideal khởi đầu:

$$\operatorname{in}_\prec(I) = \langle \operatorname{in}_\prec(g) : g \in \varrho \rangle.$$

Không có yêu cầu về tính tối thiểu để trở thành một cơ sở Gröbner. Nếu $$\varrho$$ là một cơ sở Gröbner của $$I$$ thì một tập con hữu hạn bất kỳ của $$I$$ chứa $$\varrho$$ cũng là một cơ sở Gröbner. Để khắc phục tính phi tối thiểu đó, chúng ta gọi $$\varrho$$ là một *cơ sở Gröbner rút gọn* nếu:

(1) Với mỗi $$g \in \varrho$$ hệ số của $$\operatorname{in}_\prec(g)$$ trong $$g$$ là $$1$$.

(2) Tập hợp $$\{\operatorname{in}_\prec(g) : g \in \varrho\}$$ là tập nhỏ nhất sinh ra $$\operatorname{in}_\prec(I)$$, và

(3) không có số hạng theo sau với mọi $$g \in \varrho$$ nằm trong $$\operatorname{in}_\prec(I)$$.

Với định nghĩa này, ta có định lý sau đây: *Nếu như cố định thứ tự đơn thức $$\prec$$ thì mỗi ideal $$I$$ trong $$K[x_1, \dots, x_n]$$ có một cơ sở Gröbner rút gọn duy nhất.*

Cơ sở Gröbner rút gọn $$\varrho$$ có thể được tính từ mọi tập sinh của $$I$$ theo phương pháp được giới thiệu trong luận án của Bruno Buchberger năm 1965. Buchberger gọi phương pháp của mình theo tên của người hướng dẫn Wolfgang Gröbner. Sau đó người ta nhận ra rằng, ý tưởng về cơ sở Gröbner đã có trước đó chẳng hạn trong một bài viết của Paul Gordan, một nhà nghiên cứu về bất biến. Tuy nhiên Buchberger là người đầu tiên đề ra một giải thuật để tính cơ sở Gröbner.

Cơ sở Gröbner rất tiện dụng để giải hệ phương trình đa thức. Giả sử $$K \subseteq \mathbb{C}$$, và $$\zeta$$ là một tập hữu hạn các đa thức trong $$K[x_1, \dots, x_n]$$. Đa tập của $$\zeta$$ là tập tất cả các không điểm phức chung

$$\nu(\zeta) = \{(z_1, \dots, z_n) \in \mathbb{C}^n : f(z_1, \dots, z_n) = 0 \text{ với mọi } f \in \zeta\}.$$

Đa tạp không thay đổi nếu ta thay $$\zeta$$ bởi một tập các đa thức sinh ra cùng một ideal trong $$K[x_1, \dots, x_n]$$. Nói riêng, cơ sở Gröbner giới hạn $$\varrho$$ của ideal $$\langle \zeta \rangle$$ có cùng một đa tạp:

$$\nu(\zeta) = \nu(\langle \zeta \rangle) = \nu(\langle \varrho \rangle) = \nu(\varrho).$$

Ưu điểm của $$\varrho$$ là nó cho biết những đặc tính hình học của đa tạp, những đặc tính này không hiển lộ từ $$\zeta$$. Câu hỏi đầu tiên được đặt ra là liệu đa tạp $$\nu(\zeta)$$ có thể rỗng hay không. *Định lý không điểm Hilbert* ngụ ý rằng đa tạp $$\nu(\zeta)$$ rỗng khi và chỉ khi $$\varrho$$ bằng $$\{1\}$$.

Làm thế nào để đếm số không điểm của một hệ thống các phương trình đã cho? Để trả lời cho câu hỏi này, chúng ta cần thêm một định nghĩa. Cho một ideal cố định $$I$$ trong $$K[x_1, \dots, x_n]$$ và một thứ tự đơn thức $$\prec$$, một đơn thức $$x^a = x_1^{a_1} x_2^{a_2} \cdots x_n^{a_n}$$ được gọi là *chuẩn* nếu như nó không ở trong ideal khởi đầu $$\operatorname{in}_\prec(I)$$. Số lượng các đơn thức chuẩn là hữu hạn nếu và chỉ nếu mỗi biến $$x_i$$ xuất hiện trong một lũy thừa nào đó của ideal khởi đầu. Chẳng hạn, nếu $$\operatorname{in}_\prec(I) = \langle x_1^3, x_2^4, x_3^5 \rangle$$ thì sẽ có sáu mươi đơn thức chuẩn, nhưng trong $$\operatorname{in}_\prec(I) = \langle x_1^3, x_2^4, x_1 x_3^4 \rangle$$ tập hợp các đơn thức chuẩn là vô hạn.

Đa tạp $$\nu(I)$$ là hữu hạn nếu và chỉ nếu tập hợp các đơn thức chuẩn là hữu hạn và số lượng các đơn thức chuẩn bằng với lực lượng của $$\nu(I)$$ trong đó các không điểm bội cấp $$k$$ sẽ được đếm $$k$$ lần.

Khi $$n = 1$$ đây chính là *Định lý cơ bản của Đại số*, định lý này phát biểu rằng đa tạp $$\nu(f)$$ của đa thức một biến $$f \in K[x]$$ với bậc $$d$$ bao gồm $$d$$ số phức. Ở đây tập hợp có phần tử duy nhất $$\{f\}$$ là cơ sở Gröbner, và các đơn thức chuẩn là $$1, x, x^2, \dots, x^{d-1}$$.

Tiêu chuẩn của chúng ta trong việc quyết định liệu một đa tạp có hữu hạn hay không tổng quát hóa công thức sau cho số chiều của một đa tạp. Xét một tập con $$S$$ của tập các biến $$\{x_1, \dots, x_n\}$$ thế nào cho không có đơn thức nào trong $$S$$ xuất hiện trong $$\operatorname{in}_\prec(I)$$, và giả sử rằng $$S$$ có lực lượng lớn nhất trong số các tập con có cùng tính chất. Khi đó lực lượng tối đại $$\lvert S \rvert$$ bằng với số chiều của $$\nu(I)$$.

Tập hợp các đơn thức chuẩn là một cơ sở trong không gian vectơ trên trường số $$K$$ cho vành các *thặng dư* $$K[x_1, \dots, x_n]/I$$. Ảnh của một đa thức $$p$$ modulo $$I$$ có thể được biểu diễn một cách duy nhất như là một $$K$$-tổ hợp tuyến tính của các đơn thức chuẩn. Biểu thức này là *dạng chuẩn* của $$p$$. Quá trình tính dạng chuẩn là thuật toán chia. Trong trường hợp quen thuộc với một biến $$x$$, khi mà $$I = \langle f \rangle$$ và $$f$$ có bậc $$d$$, thuật toán chia biểu diễn một đa thức tùy ý $$p \in K[x]$$ dưới dạng một $$K$$-tổ hợp tuyến tính của $$1, x, x^2, \dots, x^{d-1}$$. Tuy nhiên thuật toán chia áp dụng được cho một cơ sở Gröbner tùy ý $$\varrho$$ với số lượng biến tùy ý.

Làm thế nào chúng ta có thể thử nghiệm liệu một tập các đa thức cho trước là một cơ sở Gröbner hay không? Xét hai đa thức tùy ý $$g$$ và $$g'$$ trong $$\varrho$$. Thành lập $$S$$-đa thức $$m' g - m g'$$. Ở đây $$m$$ và $$m'$$ là hai đa thức bậc nhỏ nhất có thể thế nào cho $$m' \cdot \operatorname{in}_\prec(g) = m \cdot \operatorname{in}_\prec(g')$$. $$S$$-đa thức $$m' g - m g'$$ nằm trong ideal $$\langle \varrho \rangle$$. Chúng ta áp dụng thuật toán chia đối với cơ sở Gröbner tạm thời $$\varrho$$ cho $$m' g - m g'$$. Dạng chuẩn thu nhận được là một $$K$$-tổ hợp tuyến tính của các đơn thức trong đó không có đơn thức nào chia hết cho một đơn thức khởi đầu từ $$\varrho$$. Điều kiện cần để $$\varrho$$ là một cơ sở Gröbner là

$$\operatorname{normalform}_\varrho(m' g - m g') = 0 \text{ với mọi } g, g' \in \varrho.$$

*Tiêu chuẩn Buchberger* phát biểu rằng điều kiện cần đó cũng chính là điều kiện đủ: Một tập hợp $$\varrho$$ các đa thức là một cơ sở Gröbner nếu và chỉ nếu mọi $$S$$-đa thức của nó có dạng chuẩn zero. Từ tiêu chuẩn này, người ta đề ra thuật toán Buchberger [1] để tính cơ sở Gröbner rút gọn $$\varrho$$ từ một tập hợp đầu ra bất kỳ.

Tóm lại, các cơ sở Gröbner và thuật toán Buchberger để tìm chúng là những khái niệm căn bản của đại số. Chúng cung cấp những cách tính toán tiên tiến trong hình học đại số, chẳng hạn như lý thuyết khử, tính đối đồng điều, giải quyết tính kỳ dị, ... Cũng như các mô hình đa thức có mặt khắp nơi từ khoa học đến kỹ thuật, các cơ sở Gröbner được các nhà nghiên cứu sử dụng trong tối ưu hóa, lập trình, robotics, lý thuyết điều khiển, thống kê, sinh học phân tử và nhiều ngành khác. Chúng tôi mời bạn đọc thử dùng qua một trong các cài đặt của thuật toán Buchberger (chẳng hạn như CoCoA, Macaulay2, Magma, Maple, Mathematica, hay Singular).

## Tài liệu tham khảo

[1] DAVID COX, JOHN LITTLE, and DONAL O' SHEA, *Ideals, Varieties and Algorithms. An Introduction to Computational Algebraic Geometry and Commutative Algebra*, second ed. Undergraduate Texts in Mathematics, Springer-Verlag, New York, 1997.

[2] NIELS LAURITZEN, *Concrete Abstract Algebra: From Numbers to Gröbner Bases*, Cambridge University Press, 2003.

[3] BERND STURMFELS, *Two Lectures on Gröbner Bases*, New Horizons in Undergraduate Mathematics, VMath Lecture Series, Mathematical Sciences Research Institute, Berkeley, California, 2005, <http://www.msri.org/communications/vmath/special_productions/>.
