---
layout: epsilon_article
issue_slug: "so-05"
slug: "02-chuan-euclid"
section: "Toán học hiện đại"
title: "Chuẩn Euclid"
author: "Ngô Bảo Châu"
pages: "7–14"
year: 2015
lang: vi
permalink: /epsilon/so-05/chuan-euclid/
---

*Ngô Bảo Châu (Viện nghiên cứu cao cấp về toán - VIASM)*

Bài viết này trích từ bài giảng "Lý thuyết số từ cổ điển đến hiện đại" ở Viện nghiên cứu cao cấp về toán, hè 2015. Nội dung của bài viết tập trung vào khái niệm chuẩn Euclid trong vành số nguyên, vành số nguyên Gauss và các hệ quả số học của nó.

## 1. Nguyên lý trật tự của tập các số tự nhiên

Đối tượng nghiên cứu của lý thuyết số về cơ bản là tập các số tự nhiên $$\mathbb{N} = \{0, 1, 2, \dots\}$$. Vì các số tự nhiên dường như quá quen thuộc, chúng ta ít có ý thức rằng bản thân các số tự nhiên cũng cần được định nghĩa, được xây dựng, một cách chặt chẽ. Xây dựng các số tự nhiên một cách chặt chẽ là một vấn đề trung tâm hóc búa của cơ sở toán học. Ở đây ta sẽ không đề cập đến vấn đề này một cách có hệ thống mà chỉ điểm lại một số tính chất của tập các số tự nhiên mà ta sẽ công nhận như những tiên đề.

Tập số tự nhiên $$\mathbb{N}$$ chứa ít nhất hai phần tử $$0$$ và $$1$$. Tập này được trang bị phép cộng $$(x, y) \mapsto x+y$$. Quan hệ thứ tự $$x < y$$, cho bởi $$x < y$$ khi và chỉ khi tồn tại $$z \in \mathbb{N}$$ với $$z \neq 0$$ sao cho $$x + z = y$$, là một quan hệ thứ tự tuyến tính theo nghĩa với mọi $$x \neq y$$, hoặc $$x < y$$ hoặc $$y < x$$. Tập $$\mathbb{N}$$, với quan hệ thứ tự tuyến tính, thoả mãn **nguyên lý trật tự** (*well-ordering principle*): mọi tập con không rỗng $$S \subset \mathbb{N}$$ đều chứa một phần tử cực tiểu, tức là tồn tại $$a \in S$$ sao cho $$a \le x$$ với mọi $$x \in S$$. Nguyên lý trật tự thực chất là một phiên bản của nguyên lý quy nạp quen thuộc.

## 2. Ước chung lớn nhất

Phép chia có dư của Euclid là một phép toán cơ bản của số học. Sự tồn tại của phép toán này dựa vào khẳng định: cho $$a, b$$ là hai số nguyên với $$b \neq 0$$, khi đó tồn tại duy nhất $$q, r \in \mathbb{Z}$$ với

$$a = bq + r \qquad (2.1)$$

sao cho $$r$$ thoả mãn $$0 \le r < \lvert b \rvert$$.

Để chứng minh khẳng định này, ta xét tập $$S$$ tất cả các số tự nhiên $$x \in \mathbb{N}$$ sao cho $$x \equiv a \pmod b$$ (ta theo quy ước $$0$$ là số tự nhiên). Tập $$S$$ là tập không rỗng. Theo nguyên lý trật tự, $$S$$ chứa một phần tử cực tiểu mà ta sẽ ký hiệu là $$r$$. Ta sẽ chứng minh $$r < \lvert b \rvert$$ bằng phản chứng. Thật vậy, nếu $$r \ge \lvert b \rvert$$ thì $$r - \lvert b \rvert$$ sẽ là một phần tử của $$S$$, nhỏ hơn hẳn $$r$$ và do đó mâu thuẫn với giả thiết $$r$$ là phần tử cực tiểu của $$S$$. Vì $$r \equiv a \pmod b$$, tồn tại duy nhất $$q \in \mathbb{Z}$$ sao cho phương trình (2.1) thoả mãn.

Với mọi cặp số nguyên $$a, b \in \mathbb{Z}$$, ước chung lớn nhất $$\gcd(a, b)$$ là số nguyên dương $$d$$ lớn nhất sao cho cả $$a$$ và $$b$$ đều là bội của $$d$$.

Thực hiện nhiều lần phép chia có dư của Euclid là một phương pháp hiệu quả để tính ước chung lớn nhất. Nếu $$a = bq + r$$ như trong phương trình (2.1), ta dễ dàng kiểm tra $$\gcd(a, b) = \gcd(b, r)$$. Thay vì tính ước chung lớn nhất của $$a = a_0$$ và $$b = b_0$$, ta chỉ cần tính ước chung lớn nhất của $$b = a_1$$ và $$r = b_1$$ với $$0 < r < \lvert b \rvert$$. Tiếp tục như vậy, ta sẽ có các cặp số nguyên $$(a_0, b_0)$$, $$(a_1, b_1)$$, ... sao cho

$$\gcd(a_0, b_0) = \gcd(a_1, b_1) = \cdots$$

với $$\lvert b_0 \rvert > b_1 > b_2 > \cdots > 0$$. Dãy số này bắt buộc phải dừng ở một thời điểm nào đó, giả sử nó dừng ở $$(a_n, b_n)$$. Ta chỉ không thực hiện được phép chia Euclid nữa khi số chia bằng không, có nghĩa là $$b_n = 0$$. Hiển nhiên nếu $$b_n = 0$$ thì ta có $$\gcd(a_n, b_n) = a_n$$, cho nên

$$\gcd(a, b) = \cdots = \gcd(a_n, b_n) = a_n.$$

Giải thuật trình bày ở trên gọi là **thuật toán Euclid**. Nhìn từ góc độ thực hành, thuật toán Euclid là một giải thuật hiệu quả để tính ước chung lớn nhất của hai số nguyên lớn. Nhìn từ góc độ lý thuyết, thuật toán Euclid kéo theo định lý sau, thường gọi là định lý Bezout:

**Định lý 2.1.** Với mọi số nguyên $$a, b \in \mathbb{Z}$$, ước chung lớn nhất $$d = \gcd(a, b)$$ biểu diễn được dưới dạng $$d = xa + yb$$ với $$x, y \in \mathbb{Z}$$.

Thật vậy, theo quy nạp, tất cả các số $$a_0, b_0, a_1, b_1, \dots, a_n, b_n = 0$$ xuất hiện trong thuật toán Euclid trình bày ở trên đều biểu diễn được dưới dạng $$xa + yb$$ và đặc biệt $$d = a_n$$ có dạng này.

Có một chứng minh hơi khác trong đó sử dụng nguyên lý trật tự thay cho thuật toán Euclid. Xét tập $$S$$ các số nguyên dương $$n$$ có dạng $$n = xa + yb$$ với $$x, y \in \mathbb{Z}$$. Tập này có một phần tử cực tiểu ký hiệu là $$e \in S$$. Ta cần chứng minh rằng $$d = e$$.

Vì $$d \mid a$$ và $$d \mid b$$ cho nên $$d \mid n$$ với mọi $$n \in S$$. Vì vậy $$d \mid e$$. Để chứng minh $$d = e$$, ta chỉ cần chứng minh rằng bản thân $$e$$ cũng là một ước chung của $$a$$ và $$b$$. Giả sử không phải như thế, chẳng hạn như $$e$$ không là ước của $$a$$. Khi đó thực hiện phép chia có dư Euclid của $$a$$ chia cho $$e$$ ta sẽ có $$a = qe + r$$ với $$0 < r < e$$. Hiển nhiên $$r \in S$$ vì cũng có dạng $$xa + yb$$ cho nên điều này sẽ mâu thuẫn với tính cực tiểu của $$e$$. Vì vậy $$e$$ phải là ước chung của $$a$$ và $$b$$.

**Định lý 2.2.** Nếu $$d \mid ab$$ và $$\gcd(d, a) = 1$$ thì $$d \mid b$$.

Nếu $$\gcd(d, a) = 1$$ thì sẽ tồn tại $$x, y \in \mathbb{Z}$$ sao cho $$xd + ya = 1$$. Khi đó $$b = (xd + ya)b$$ hiển nhiên là bội của $$d$$.

**Định lý 2.3 (Định lý cơ bản của số học).** Mọi số tự nhiên $$n > 1$$ có thể phân tích một cách duy nhất thành tích các số nguyên tố.

Phần tồn tại có thể suy ra từ nguyên lý trật tự. Phần duy nhất có thể suy ra từ khẳng định: nếu $$p$$ là một số nguyên tố ước của $$ab$$ thì hoặc $$p \mid a$$ hoặc $$p \mid b$$. Bản thân khẳng định này là một trường hợp đặc biệt của Định lý 2.2.

## 3. Vành có chuẩn Euclid

Vì định lý cơ bản của số học thực sự là công cụ cơ bản nhất để giải các bài toán số học, ta muốn tìm cách mở rộng nó ra một số vành giao hoán khác. Để mở rộng lập luận trình bày ở phần trước ra một vành $$R$$, ta cần trang bị cho $$R$$ một chuẩn Euclid. Giả sử $$R$$ là một miền nguyên (*integral domain*), $$K$$ là trường các thương (*fraction field*) của $$R$$, chuẩn Euclid của $$R$$ là một đồng cấu nhóm

$$\lvert \cdot \rvert : K^\times \to \mathbb{R}_+ \qquad (3.1)$$

từ nhóm các phần tử khả nghịch trong $$K$$ vào nhóm nhân các số dương thực sao cho

- với mọi $$a \in R$$ ta có $$\lvert a \rvert \in \mathbb{N}$$,
- với mọi $$x \in K^\times$$, tồn tại $$a \in R$$ sao cho $$\lvert x - a \rvert < 1$$.

Với các giả thiết này, phép chia có dư Euclid trong vành $$R$$ luôn tồn tại, dầu rằng có thể không duy nhất: với mọi $$a, b \in R$$ với $$b \neq 0$$, tồn tại $$q, r \in R$$ với $$\lvert r \rvert < \lvert b \rvert$$ sao cho phương trình (2.1) được thoả mãn. Thật vậy, ta chọn $$q \in R$$ sao cho $$\lvert \frac{a}{b} - q \rvert < 1$$, khi đó $$r = a - bq$$ sẽ thoả mãn $$\lvert r \rvert < \lvert b \rvert$$.

**Định lý 3.1.** Trong một vành Euclid $$R$$, mọi ideal đều là ideal chính.

Ta cần chứng minh rằng mọi ideal $$I \subset R$$ đều chứa một phần tử sinh $$a \in I$$. Theo nguyên lý trật tự tồn tại $$a \in I$$ sao cho với mọi $$x \in I$$ ta có $$\lvert a \rvert \le \lvert x \rvert$$. Để chứng minh rằng $$a$$ là một phần tử sinh, ta chứng minh rằng mọi phần tử $$x \in I$$ đều là bội của $$a$$. Nếu không như thế, tồn tại $$q, r \in R$$ sao cho $$x = qa + r$$ với $$\lvert r \rvert < \lvert a \rvert$$ và điều đó mâu thuẫn với tính cực tiểu của $$\lvert a \rvert$$.

Trong một miền nguyên $$R$$ mà mọi ideal đều là ideal chính, ta có thể định nghĩa $$\gcd(a, b)$$ của hai phần tử $$a, b \in R$$ bất kỳ. Xét ideal $$I = \{xa + yb \mid x, y \in \mathbb{Z}\}$$ sinh bởi $$a, b \in R$$. Ideal này chứa ít nhất một phần tử sinh $$d$$ và ta đặt $$d = \gcd(a, b)$$. Vì hai phần tử sinh của $$I$$ là $$d, d' \in I$$ sai khác nhau một đơn vị $$c \in R^\times$$, có nghĩa là $$d = cd'$$, cho nên $$\gcd(a, b)$$ là một phần tử của $$R$$ được xác định với sai khác là một phần tử $$c \in R^\times$$.

Tương tự như trong trường hợp vành các số nguyên, có thể chứng minh rằng các phần tử $$n \in R$$ có thể phân tích thành tích các phần tử nguyên tố; phân tích này là duy nhất với sai khác là các phần tử khả nghịch của $$R$$ (một phần tử $$a \in R$$ được coi là nguyên tố nếu trong mọi phân tích $$a = bc$$ thành tích hai phần tử $$b, c \in R$$, hoặc $$b$$ hoặc $$c$$ phải là phần tử khả nghịch).

Ngoài $$\mathbb{Z}$$, ví dụ cơ bản của vành Euclid là vành các đa thức $$k[t]$$ một biến $$t$$ trên một trường $$k$$. Vành các số nguyên Gauss là một ví dụ thú vị khác:

$$R = \{x + iy \mid x, y \in \mathbb{Z}\} \qquad (3.2)$$

với $$i$$ thoả mãn phương trình $$i^2 = -1$$. Trường các thương của $$R$$ là

$$K = \{x + iy \mid x, y \in \mathbb{Q}\}. \qquad (3.3)$$

Ta chọn chuẩn cho bởi $$\lvert x + iy \rvert = x^2 + y^2$$. Dễ thấy với mọi $$a \in R$$ ta có $$\lvert a \rvert \in \mathbb{N}$$ và với mọi $$x \in K^\times$$, hoặc tổng quát hơn, với mọi $$x \in \mathbb{C}$$, luôn tồn tại $$a \in K$$, sao cho $$\lvert x - a \rvert < 1$$. Thật vậy với mọi điểm $$x$$ trong mặt phẳng phức, ta luôn tìm được một mắt trong lưới nguyên $$R$$ với khoảng cách tới $$x$$ không quá $$1/\sqrt{2}$$. Vì vậy ta có thể chứng minh khẳng định mạnh hơn: với mọi $$x \in \mathbb{C}$$, luôn tồn tại $$a \in K$$, sao cho $$\lvert x - a \rvert \le 1/2$$.

Như vậy vành các số nguyên Gauss $$R$$ là vành Euclid, mọi ideal của nó là ideal chính. Các phần tử của $$R$$ có thể phân tích một cách duy nhất thành tích các phần tử nguyên tố với sai khác $$R^\times = \{\pm 1, \pm i\}$$.

Lập luận tương tự, ta có thể chứng minh được các vành

$$R_2 = \{x + y\sqrt{-2} \mid x, y \in \mathbb{Z}\} \qquad (3.4)$$

và

$$R_3 = \left\{x + y\frac{1 + \sqrt{-3}}{2} \,\middle\vert\, x, y \in \mathbb{Z}\right\} \qquad (3.5)$$

cũng có chuẩn Euclid. Thật vậy, nếu xem các phần tử $$R_2$$ (hoặc $$R_3$$) như mắt của một lưới trên mặt phẳng phức, thì lưới này đủ dầy để sao cho mọi số phức $$z \in \mathbb{C}$$, tồn tại ít nhất một mắt của lưới $$a \in R_2$$ (hoặc $$a \in R_3$$) sao cho $$\lvert z - a \rvert < 1$$.

Lập luận này không còn đúng nữa với

$$R_5 = \{x + y\sqrt{-5} \mid x, y \in \mathbb{Z}\} \qquad (3.6)$$

vì lưới $$R_5$$ quá thưa trong mặt phẳng phức: ta không thể đảm bảo được với mọi $$z \in \mathbb{C}$$, tồn tại $$a \in R_5$$ sao cho $$\lvert z - a \rvert < 1$$. Không những chuẩn thông thường $$\lvert x + y\sqrt{-5} \rvert = x^2 + 5y^2$$ của $$R_5$$ không phải là chuẩn Euclid, mà $$R_5$$ không thể có chuẩn Euclid vì tính chất phân tích duy nhất ra thừa số nguyên tố không được thoả mãn trong $$R_5$$. Thật vậy ta có đẳng thức

$$6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5}) \qquad (3.7)$$

trong đó $$2, 3, 1 + \sqrt{-5}, 1 - \sqrt{-5}$$ là các phần tử nguyên tố của $$R_5$$. Như vậy $$6$$ có hai cách phân tích khác nhau thành tích các phần tử nguyên tố.

Nói chung các vành giao hoán rất hiếm khi có chuẩn Euclid, nhưng khi có, chúng sẽ đem đến cho ta một số kết quả số học đơn giản và thú vị.

## 4. Tổng hai bình phương

Diophantus trong sách *Arithmetica* nhận xét rằng một số nguyên có dạng $$4n + 3$$ với $$n \in \mathbb{Z}$$ không thể viết được thành tổng của hai bình phương. Nói cách khác, với mọi $$n \in \mathbb{Z}$$, phương trình

$$x^2 + y^2 = 4n + 3 \qquad (4.1)$$

không có nghiệm $$x, y \in \mathbb{Z}$$.

Phương trình trên thực ra không có nghiệm ở trong vành $$\mathbb{Z}/4\mathbb{Z}$$ các lớp đồng dư modulo $$4$$. Thật vậy nếu $$x$$ là một số chẵn, ta có $$x \equiv 0 \pmod 4$$, còn nếu nó là một số lẻ, ta có $$x \equiv 1 \pmod 4$$. Vì vậy trong mọi trường hợp $$x^2 + y^2$$ chỉ có thể đồng dư với $$0, 1$$ hoặc $$2$$ modulo $$4$$. Như vậy, phương trình (4.1) không có nghiệm $$x, y \in \mathbb{Z}/4\mathbb{Z}$$ và càng không thể có nghiệm trong $$\mathbb{Z}$$.

Fermat tìm ra điều kiện cần và đủ để một số nguyên có thể viết được dưới dạng tổng của hai bình phương.

**Định lý 4.1.** Một số tự nhiên $$n$$ viết được thành tổng của hai bình phương $$n = x^2 + y^2$$ với $$x, y \in \mathbb{Z}$$ khi và chỉ khi trong phân tích $$n$$ thành tích các thừa số nguyên tố

$$n = 2^e p_1^{e_1} \dots p_r^{e_r} \qquad (4.2)$$

với $$p_1, \dots, p_r$$ là các số nguyên tố lẻ đôi một khác nhau, mọi thừa số nguyên tố $$p_i$$ đồng dư với $$3$$ modulo $$4$$, đều có số mũ $$e_i$$ chẵn.

Trước hết ta nhận xét rằng nếu hai số nguyên biểu diễn được dưới dạng tổng hai bình phương thì tích của chúng cũng như thế. Nếu $$n_1 = x_1^2 + y_1^2$$ và $$n_2 = x_2^2 + y_2^2$$ thì ta có

$$n_1 n_2 = (x_1 x_2 - y_1 y_2)^2 + (x_1 y_2 + x_2 y_1)^2. \qquad (4.3)$$

Trong trường hợp $$x_1, x_2, y_1, y_2$$ là các số nguyên, nếu $$z_1 = x_1 + iy_1$$ và $$z_2 = x_2 + iy_2$$ là các số nguyên Gauss tương ứng, thì ta có $$n_1 = \lvert z_1 \rvert$$, $$n_2 = \lvert z_2 \rvert$$ và $$n_1 n_2 = \lvert z_1 z_2 \rvert$$ với $$z_1 z_2 = (x_1 x_2 - y_1 y_2) + i(x_1 y_2 + x_2 y_1)$$. Nhờ vào nhận xét này, định lý Fermat về tổng hai bình phương có thể quy về hai khẳng định liên quan đến số nguyên tố lẻ.

**Định lý 4.2.** Nếu $$p$$ là một số nguyên tố lẻ với $$p \equiv 3 \pmod 4$$ và $$x, y \in \mathbb{Z}$$ sao cho $$x^2 + y^2 \equiv 0 \pmod p$$ thì cả $$x$$ và $$y$$ đều là bội của $$p$$.

**Định lý 4.3.** Nếu $$p$$ là một số nguyên tố lẻ với $$p \equiv 1 \pmod 4$$ thì tồn tại $$x, y \in \mathbb{Z}$$ sao cho $$x^2 + y^2 = p$$.

Sử dụng Định lý 4.2, ta chứng minh được rằng nếu $$n$$ là tổng hai bình phương mà phân tích thành tích các thừa số nguyên tố như trong công thức (4.2), thì mọi thừa số nguyên tố $$p_i$$ đồng dư với $$3$$ modulo $$4$$ trong số các thừa số nguyên tố $$p_1, \dots, p_r$$ đều có số mũ $$e_i$$ chẵn. Ngược lại nếu mọi thừa số nguyên tố $$p_i$$ đồng dư với $$3$$ modulo $$4$$ đều có số mũ $$e_i$$ chẵn thì ta có thể sử dụng Định lý 4.3 để chứng minh rằng $$n$$ có thể biểu diễn thành tổng hai bình phương.

Định lý 4.2 là một bài toán đồng dư. Ta thực chất làm việc trong trường $$\mathbb{F}_p$$ các lớp đồng dư modulo $$p$$. Giả sử $$y$$ không là bội của $$p$$, khi đó lớp đồng dư của $$y$$ là một phần tử khác không, cho nên khả nghịch, của $$\mathbb{F}_p$$. Khi đó phương trình $$x^2 + y^2 \equiv 0 \pmod p$$ kéo theo sự tồn tại của $$z \pmod p$$ sao cho

$$z^2 \equiv -1 \pmod p. \qquad (4.4)$$

Theo Định lý Fermat nhỏ, ta có đồng dư $$z^{p-1} \equiv 1 \pmod p$$. Đồng dư (4.4) kéo theo

$$(-1)^{\frac{p-1}{2}} \equiv 1 \pmod p. \qquad (4.5)$$

Vì đồng dư này không đúng với các số nguyên tố $$p \equiv 3 \pmod 4$$, cho nên trong trường hợp đó quan hệ đồng dư $$x^2 + y^2 \equiv 0 \pmod p$$ sẽ kéo theo $$p \mid x$$ và $$p \mid y$$.

Bước đầu tiên trong chứng minh Định lý 4.3 là nhận xét trong trường hợp $$p \equiv 1 \pmod 4$$ phương trình đồng dư (4.4) có nghiệm. Có ít nhất hai phương cách để chứng minh khẳng định này. Phương cách thứ nhất là sử dụng định lý Wilson:

$$(p - 1)! \equiv -1 \pmod p. \qquad (4.6)$$

Phương cách thứ hai là sử dụng nhận xét nhóm $$\mathbb{F}_p^\times$$ các phần tử khả nghịch là nhóm xích, tức là nhóm Abel chứa ít nhất một phần tử sinh. Phương cách thứ nhất sơ cấp hơn, còn phương cách thứ hai thì phần nào thực chất hơn.

Để suy từ việc tồn tại nghiệm của phương trình đồng dư (4.4) ra việc phương trình $$p = x^2 + y^2$$ có nghiệm nguyên, ta cần dùng đến chuẩn Euclid của vành các số nguyên Gauss $$R = \mathbb{Z}[\sqrt{-1}]$$. Cho $$z$$ là một số nguyên sao cho $$z^2 + 1 \equiv 0 \pmod p$$. Nếu cần thiết thay $$z$$ bằng $$z + p$$ ta có thể giả thiết

$$z^2 + 1 \not\equiv 0 \pmod{p^2}. \qquad (4.7)$$

Xét ước chung lớn nhất của $$z + i$$ và $$p$$ trong $$R$$. Vì $$R$$ là vành Euclid, ước chung lớn nhất tồn tại và duy nhất với sai khác là phần tử của $$R^\times = \{\pm 1, \pm i\}$$, vì vậy ta có

$$\gcd(z + i, p) = x + iy \qquad (4.8)$$

Khi đó ta có

$$x^2 + y^2 = \lvert x + iy \rvert = \gcd(\lvert z + i \rvert, p) = \gcd(z^2 + 1, p^2) = p. \qquad (4.9)$$

Như vậy phương trình $$x^2 + y^2 = p$$ có nghiệm nguyên với mọi số nguyên tố $$p$$ với $$p \equiv 1 \pmod 4$$.

## 5. Về phương trình có dạng $$n = x^2 + dy^2$$

Phương trình $$n = x^2 + 2y^2$$ có thể được giải bằng phương pháp hoàn toàn tương tự như với phương trình $$n = x^2 + y^2$$. Các số phức có dạng $$x + y\sqrt{-2}$$ với $$x, y \in \mathbb{Z}$$ tạo nên một miền nguyên ký hiệu là $$R = \mathbb{Z}[\sqrt{-2}]$$. Trường các thương của $$R$$ là trường $$K$$ các số phức có dạng $$x + y\sqrt{-2}$$ với $$x, y \in \mathbb{Q}$$. Ta có ánh xạ chuẩn $$K^\times \to \mathbb{Q}^\times$$ cho bởi

$$z = x + y\sqrt{-2} \mapsto \lvert x + y\sqrt{-2} \rvert = x^2 + 2y^2. \qquad (5.1)$$

Vì chuẩn là một đồng cấu nhóm: với mọi $$z_1, z_2 \in K^\times$$ ta có $$\lvert z_1 z_2 \rvert = \lvert z_1 \rvert \lvert z_2 \rvert$$ cho nên, về cơ bản, giải phương trình $$n = x^2 + 2y^2$$ quy về trường hợp $$n$$ là số nguyên tố.

**Định lý 5.1.**

1. Nếu $$p$$ là một số nguyên tố đồng dư với $$5$$ hoặc $$7$$ modulo $$8$$, phương trình đồng dư $$x^2 + 2y^2 \equiv 0 \pmod p$$ kéo theo $$p \mid x$$ và $$p \mid y$$.
2. Nếu $$p$$ là một số nguyên tố đồng dư với $$1$$ hoặc $$3$$ modulo $$8$$, phương trình $$x^2 + 2y^2 = p$$ có nghiệm nguyên.
3. Số tự nhiên $$n$$ với phân tích thành tích các thừa số nguyên tố ở dạng (4.2) có thể biểu diễn ở dạng $$n = x^2 + 2y^2$$ khi và chỉ khi mọi thừa số nguyên tố $$p_i$$, đồng dư với $$5$$ hoặc $$7$$ modulo $$8$$, đều có số mũ $$e_i$$ là số chẵn.

Khẳng định thứ ba có thể dễ dàng suy ra từ hai khẳng định đầu.

Khẳng định thứ nhất quy về bài toán đồng dư: khi nào phương trình đồng dư $$z^2 \equiv -2 \pmod p$$ có nghiệm. Lời giải của bài toán đồng dư này thực ra là một bộ phận của luật thuận nghịch cấp hai (*quadratic reciprocity law*) của Gauss. Cũng chính vì vậy mà bài toán đồng dư $$x^2 + dy^2 \equiv 0 \pmod p$$ có thể giải được cho mọi $$d \in \mathbb{N}$$ dựa vào luật thuận nghịch.

Khẳng định thứ hai có thể được chứng minh hoàn toàn tương tự như với bài toán $$p = x^2 + y^2$$, dựa vào sự tồn tại của chuẩn Euclid trên $$\mathbb{Q}[\sqrt{-2}]$$ và sự tồn tại của ước chung lớn nhất trong vành này.

Vì chuẩn thông thường trên $$\mathbb{Q}[\sqrt{-3}]$$ vẫn là chuẩn Euclid cho nên bài toán $$n = x^2 + 3y^2$$ có thể giải được bằng phương pháp hoàn toàn tương tự như trên. Tuy vậy đối với một số tự nhiên $$d$$ tổng quát, đặc biệt với $$d = 5$$, chuẩn thông thường trên $$\mathbb{Q}[\sqrt{-d}]$$ không còn là chuẩn Euclid nữa. Tệ hơn nữa, vành các phần tử nguyên của $$\mathbb{Q}[\sqrt{-d}]$$ không là vành chính, nó có những ideal không thể sinh bởi chỉ một phần tử. Vì vậy lập luận cơ bản như trong khẳng định thứ hai sử dụng khái niệm ước chung lớn nhất không còn đúng trong các trường hợp này.

Để khắc phục khó khăn này, trước hết cần nhận thấy ta vẫn có thể định nghĩa được "ước chung lớn nhất" như một ideal thay vì như một số: ước chung lớn nhất của $$a$$ và $$b$$ chỉ đơn giản là ideal sinh bởi $$a$$ và $$b$$. Nhận xét này có thể xem như điểm khởi thuỷ của lý thuyết các miền Dedekind. Trong các miền Dedekind, mà điển hình là miền các phần tử nguyên trong một mở rộng hữu hạn $$K$$ của $$\mathbb{Q}$$, định lý phân tích duy nhất thành tích các thừa số nguyên tố không còn đúng nữa. Tuy thế, định lý tương tự với các số được thay bằng các ideal, các số nguyên tố bằng các ideal nguyên tố, thì vẫn đúng.

Nhờ vào lý thuyết các ideal trong miền Dedekind, ta có thể định vị cái "khó" của ta như một phần tử của nhóm các lớp $$\mathrm{Cl}(K)$$ các ideal modulo các ideal chính. Nhóm các lớp $$\mathrm{Cl}(K)$$, mà khởi thuỷ là chỗ chứa cái khó, cái "khổ" của lý thuyết số sơ cấp, sẽ trở thành đối tượng nghiên cứu chính, cái "sướng", của lý thuyết số đại số. Chúng ta sẽ đề cập đến vấn đề này trong một bài viết khác. Trong lúc chờ đợi, bạn đọc có thể tìm đọc quyển sách rất thú vị của D. Cox có nhan đề *"On primes of the form $$x^2 + ny^2$$"*.
