---
layout: epsilon_article
issue_slug: "so-22"
slug: "13-ve-hai-bai-toan-to-hop-trong-de-kiem-tra-truong-he-2022"
section: "Toán học & Olympic"
title: "Về hai bài toán tổ hợp trong đề kiểm tra trường hè 2022"
author: "Lê Phúc Lữ"
pages: "162–171"
year: 2022
lang: vi
permalink: /epsilon/so-22/ve-hai-bai-toan-to-hop-trong-de-kiem-tra-truong-he-2022/
---

*Lê Phúc Lữ*  
*(ĐH Khoa học tự nhiên TPHCM)*

## Tóm tắt

Trong bài viết ngắn này, tác giả giới thiệu và phân tích về hai bài toán Tổ hợp khá thú vị trong đề kiểm tra của hai kỳ Olympic trong hè 2022: Duyên hải Bắc Bộ và trường hè VIASM.

## 1. Bài toán về Hamming distance

### 1.1. Giới thiệu bài toán

Trong đề Olympic Duyên hải Bắc Bộ 2022, khối 10 có bài tổ hợp rất thú vị do trường THPT Chuyên Lê Hồng Phong (Nam Định) đề xuất với nội dung (được tóm tắt lại) như sau:

**Bài toán 1.** *Cho $$n \ge 3$$ là số nguyên dương và $$S$$ là tập hợp tất cả các xâu nhị phân độ dài $$n$$. Xét $$R \subset S$$ sao cho với mọi cặp xâu nhị phân $$a, b \in R$$ thì $$d(a, b) \ge 3$$, trong đó $$d : S^2 \to \mathbb{R}$$ cho biết số vị trí khác nhau giữa hai xâu. Chứng minh rằng*

$$\lvertR\rvert \le \frac{2^n}{n + 1}.$$

Bình luận và lời giải. Khoảng cách $$d$$ trong đề bài chính là khoảng cách Hamming giữa hai xâu nhị phân. Bài toán khảo sát kích thước lớn nhất của $$R$$ cũng là một bài toán kinh điển của Khoa học máy tính, liên quan đến lý thuyết "mã sửa sai" và có ứng dụng trong thực tiễn. Chặn dưới $$3$$ cũng được ưa chuộng nghiên cứu hơn so với các chặn khác vì kích thước của tập xây dựng được tương đối tốt theo nhiều nghĩa.

Tham khảo ý tưởng của đáp án đề thi tại [4], bên dưới là phần trình bày lại theo hướng đếm bằng hai cách (có thể sẽ dễ hiểu hơn).

**Lời giải.** Ta đếm số bộ $$(x, y)$$ trong đó $$x \in R, y \in S$$ mà $$d(x, y) \le 1$$.

1. Cách 1, đếm theo $$x$$: chọn $$x \in R$$ tùy ý có $$\lvertR\rvert$$ cách, chọn $$y \in S$$ để $$d(x, y) = 0$$ hoặc $$d(x, y) = 1$$, dễ thấy lần lượt có $$1$$ và $$n$$ cách (ta thay đổi từng vị trí trong xâu $$x$$ để thu được xâu mới). Do đó, số bộ ở đây là $$\lvertR\rvert(n + 1)$$.
2. Cách 2, đếm theo $$y$$: chọn $$y \in S$$ tùy ý có $$2^n$$ cách, chọn $$x \in R$$ để có $$d(x, y) \le 1$$ thì có không quá $$1$$ cách. Thật vậy, nếu có $$x_1, x_2 \in R$$ để $$d(x_1, y) \le 1$$, $$d(x_2, y) \le 1$$ thì dễ thấy hai xâu $$x_1, x_2$$ chỉ khác nhau ở tối đa $$2$$ vị trí, không thỏa cách chọn tập hợp $$R$$.

Từ đó số bộ sẽ không quá $$2^n$$. So sánh với cách 1, ta có ngay $$\lvertR\rvert(n + 1) \le 2^n$$ hay $$\lvertR\rvert \le \dfrac{2^n}{n + 1}$$. $$\square$$

**Nhận xét.** Qua lời giải trên, bằng cách làm tương tự cho bài toán tổng quát, ta có thể phát biểu kết quả sau: Cho $$n, \ell, q$$ là các số nguyên dương và $$S$$ là tập hợp tất cả các xâu $$q$$–phân độ dài $$n$$ (mỗi vị trí có thể nhận giá thuộc $$\{0, 1, \ldots, q - 1\}$$). Xét $$R \subset S$$ sao cho với mọi cặp xâu $$q$$–phân $$a, b \in R$$ thì $$d(a, b) \ge \ell$$. Khi đó

$$\lvertR\rvert \le \frac{q^n}{\displaystyle\sum_{k=0}^{(\ell - 1)/2} C_n^k (q - 1)^k}.$$

Tiếp theo, trở lại vấn đề ở Bài toán 1, ta có thể đặt ra câu hỏi: "vậy tập $$R$$ có thể có kích thước lớn khoảng bao nhiêu?". Để trả lời, ta có thể tìm cách xây dựng cụ thể một tập $$R$$ thỏa mãn, nhưng điều này không dễ và theo [1], ta phải dùng đến ma trận Hadamard là một ý tưởng cao cấp. Bên dưới, ta có một hướng sơ cấp hơn dùng kỹ thuật cực hạn quen thuộc.

Gọi $$R_0$$ là tập hợp nhiều nhất các xâu nhị phân có thể có, đặt $$\lvertR_0\rvert = k$$ và $$\lvertS \setminus R_0\rvert = 2^n - k$$. Ta thấy rằng với mỗi xâu $$y \in S \setminus R_0$$, tồn tại ít nhất một xâu $$x \in R_0$$ mà $$d(x, y) \le 2$$; vì nếu không có xâu $$x$$ nào như thế, ta hoàn toàn có thể thêm $$y$$ vào $$R_0$$ và được tập mới nhiều phần tử hơn, mâu thuẫn với tính lớn nhất.

**Cách đánh giá.** Ngoài ra, với mỗi xâu $$x \in R_0$$, ta có đúng

$$n + C_n^2 = \frac{n^2 + n}{2}$$

xâu $$y \in S \setminus R_0$$ mà $$d(x, y) \in \{1, 2\}$$. Do đó, bằng cách đếm số bộ $$(x, y)$$ với $$x \in R_0, y \in S \setminus R_0$$ mà $$d(x, y) \le 2$$, ta suy ra được

$$k \cdot \frac{n^2 + n}{2} \ge 2^n - k \text{ hay } k \ge \frac{2^{n+1}}{n^2 + n + 2}.$$

Tất nhiên, đánh giá chặn dưới trên khá yếu và chỉ mới chỉ ra sự tồn tại chứ cũng chưa xây dựng cụ thể được. Tham khảo trong [1], bạn đọc có thể tìm ra một chặn dưới tốt hơn là

$$\lvertR_0\rvert \ge 2^{n - \lfloor \log_2 n \rfloor - 1} \ge \frac{2^{n - 2}}{n}.$$

Việc tìm ra chính xác giá trị $$\lvertR_0\rvert$$ cho mọi $$n$$ nguyên dương tùy ý vẫn còn là bài toán mở mà các nhà Toán học theo đuổi hàng mấy chục năm nay [1].

### 1.2. Các vấn đề liên quan khác

Chú ý rằng ở khía cạnh tập con, ta có một liên hệ khá thú vị với khoảng cách Hamming ở trên như sau: một xâu nhị phân $$s = a_1 a_2 \ldots a_n$$ với $$a_i \in \{0, 1\}, \forall i = 1, 2, \ldots, n$$ ứng với tập con $$B \subset A$$ cho biết từng phần tử của tập nguồn $$A = \{1, 2, \ldots, n\}$$ có thuộc $$B$$ hay không. Số xâu nhị phân là $$2^n$$ cũng ứng với số tập con đó. Như thế, với hai tập con $$X, Y \subset A$$ thì khoảng cách Hamming giữa hai xâu nhị phân tương ứng chính là số phần tử của "hiệu đối xứng" (symmetric difference), cụ thể là

$$X \Delta Y = (X \cup Y) \setminus (X \cap Y) = (X \setminus Y) \cup (Y \setminus X).$$

![Hiệu đối xứng của hai tập hợp](/public/epsilon/so-22/figures/fig13-1.svg)

Bên dưới, ta xét hai bài toán có liên quan về việc ước lượng này trong các đề Olympic.

**Bài toán 2 (Chọn đội tuyển PTNK 2013).** *Cho số nguyên dương $$n$$ và tập $$X = \{1, 2, \ldots, 4n\}$$. Xét họ $$\Omega$$ gồm $$m$$ tập con của $$X$$ đôi một có hiệu đối xứng kích thước không nhỏ hơn $$2n + 1$$. Chứng minh rằng*

$$m \le \frac{4(n + 1)}{3}.$$

**Lời giải.** Nếu thực hiện đếm bằng hai cách thuần túy, ta chỉ có ước lượng $$m \le 2n$$. Cụ thể là đếm số bộ $$(\{A, B\}, c)$$ trong đó $$A, B \in \Omega$$ và $$c \in A \Delta B$$.

Đếm theo cặp tập con $$\{A, B\}$$, ta có $$C_m^2$$ cách; chọn phần tử $$c$$ thì có $$\ge 2n + 1$$ nên số bộ sẽ $$\ge (2n + 1) C_m^2$$.

Đếm theo phần tử $$c$$, ta có $$4n$$ cách. Chú ý rằng nếu phần tử $$u \in X$$ thuộc về $$x$$ tập và không thuộc $$m - x$$ tập thì số cách chọn $$\{A, B\}$$ sẽ là $$x(m - x) \le \dfrac{m^2}{4}$$, kéo theo số bộ là

$$\le 4n \cdot \frac{m^2}{4} = n m^2.$$

Do đó $$n m^2 \ge \dfrac{m(m - 1)}{2}(2n + 1)$$ hay $$m \le 2n + 1$$. Chú ý là dấu bằng không xảy ra vì khi $$m = 2n + 1$$ là số lẻ thì đẳng thức $$x(m - x) = \dfrac{m^2}{4}$$ không đạt được. Do đó ta phải có $$m \le 2n$$.

Ta sẽ cải tiến thêm đánh giá như sau: chú ý rằng

$$\lvertA \Delta B\rvert = \lvertA\rvert + \lvert B\rvert - 2\lvertA \cap B\rvert$$

có cùng tính chẵn lẻ với $$\lvertA\rvert + \lvert B\rvert$$. Do đó, nếu bằng cách nào đó, ta có thể điều chỉnh được $$\lvertA\rvert + \lvert B\rvert$$ chẵn thì sẽ có ngay $$\lvertA \Delta B\rvert \ge 2n + 2$$. Cụ thể như sau: "mượn" thêm số $$0$$ cho vào tập nguồn $$X$$, ta được

$$X' = \{0, 1, 2, \ldots, 4n\}.$$

Trong họ $$\Omega$$, nếu tập con $$A$$ có số phần tử chẵn thì giữ nguyên; nếu tập con $$A$$ có lẻ phần tử thì bổ sung thêm $$0$$ vào. Khi đó, họ $$\Omega'$$ mới vẫn có $$m$$ tập con mà số phần tử mỗi tập đều chẵn, ta có ngay $$\lvertA' \Delta B'\rvert \ge 2n + 2$$ với mọi $$A', B' \in \Omega'$$. Thực hiện hoàn toàn tương tự trên thì

$$m \le \frac{4(n + 1)}{3}.$$

$$\square$$

Ta có một ứng dụng trực tiếp của đánh giá trên vào đề Olympic Toán toàn Nga là:

**Bài toán 3.** *Một loại thực vật có $$100$$ đặc trưng và phòng thí nghiệm đang có chứa $$m$$ mẫu cây của thực vật đó, sao cho mỗi cặp mẫu sẽ có giống nhau ít hơn $$50\%$$ đặc trưng. Chứng minh rằng $$m \le 34$$.*

Tiếp theo là một bài toán khá thú vị khác:

**Bài toán 4 (Đề kiểm tra trường Đông Vinh 2021).** *Xét số nguyên dương $$n$$ và tập hợp $$X$$ gồm $$n$$ số nguyên dương đầu tiên. Giả sử tồn tại họ $$\Omega$$ gồm đúng $$\sqrt[5]{2^n}$$ tập con của $$X$$ sao cho với mọi $$A \subset X$$, tồn tại duy nhất $$B \in \Omega$$ để*

$$\lvertA \Delta B\rvert \in \{0, 2, 4\}.$$

*Xác định tất cả giá trị có thể có của $$n$$.*

**Lời giải.** Trước hết, vì $$\lvert\Omega\rvert = \sqrt[5]{2^n}$$ nên $$5 \mid n$$. Xét $$A, B \subset X$$ và tương ứng với hai xâu nhị phân biểu diễn là $$x, y$$. Ứng với mỗi xâu $$B \in \Omega$$, bằng cách chọn ra $$k$$ vị trí bất kỳ trong xâu và đổi trạng thái $$1 \leftrightarrow 0$$ là sẽ được một xâu mới, tương ứng với một tập $$A \subset X$$ mà $$\lvertA \Delta B\rvert = k$$.

Do đó, lần lượt cho $$k = 0, 2, 4$$ và chọn ra các phần tử như trên, ta sẽ sinh ra được không quá $$C_n^0 + C_n^2 + C_n^4$$ tập hợp $$A$$ có tính chất $$\lvertA \Delta B\rvert \in \{0, 2, 4\}$$ (do các tập sinh ra có thể trùng nhau). Đến đây, gọi $$\Phi$$ là họ tất cả tập con của $$X$$. Ta sẽ đếm số cặp tập hợp $$(A, B)$$ với $$A \in \Phi, B \in \Omega$$ sao cho $$\lvertA \Delta B\rvert \in \{0, 2, 4\}$$.

- Đếm theo $$A$$: chọn $$A$$ có $$2^n$$ cách, chọn $$B$$ có duy nhất $$1$$ cách.
- Đếm theo $$B$$: chọn $$B$$ có $$\sqrt[5]{2^n}$$ cách, mỗi tập $$B$$ có không quá $$C_n^0 + C_n^2 + C_n^4$$ tập $$A$$.

Như thế, ta có đánh giá

$$2^n \le \sqrt[5]{2^n}(1 + C_n^2 + C_n^4)$$

hay

$$\sqrt[5]{16^n} \le (1 + C_n^2 + C_n^4).$$

Dùng quy nạp, ta chỉ ra được bất đẳng thức trên sẽ sai với $$n \ge 15$$. Do đó $$n \le 10$$ và $$n \in \{5, 10\}$$. Ta xét các trường hợp sau đây:

Với $$n = 5$$, ta có $$\lvert\Omega\rvert = 2$$ nên chọn $$\Omega = \{\varnothing, X\}$$ ứng với $$2$$ xâu nhị phân

$$x = \overline{00000} \text{ và } y = \overline{11111}.$$

Dễ thấy rằng với mọi xâu nhị phân $$z$$ có độ dài $$5$$, ta luôn có $$d(z, x) + d(z, y) = 5$$ nên có đúng một trong hai số này là chẵn, tức là thuộc $$\{0, 2, 4\}$$. Do đó $$n = 5$$ thỏa mãn.

Với $$n = 10$$, ta có $$\lvert\Omega\rvert = 4$$ nên chọn

$$\Omega = \{\varnothing, \{1, 2, 3, 4, 5\}, \{6, 7, 8, 9, 10\}, X\}$$

lần lượt ứng với các xâu nhị phân $$xx, yx, xy, yy$$ ghép được từ hai xâu $$x = \overline{00000}$$ và $$y = \overline{11111}$$. Xét một xâu $$z = z_1 z_2$$ với $$z_1, z_2$$ độ dài $$5$$, rõ ràng ta cũng có

$$d(z_1, x) + d(z_1, y) = 5 \text{ và } d(z_2, x) + d(z_2, y) = 5.$$

Suy ra trong $$d(z_1, x), d(z_1, y)$$ có một số chẵn và một số lẻ. Tương tự với $$d(z_2, x), d(z_2, y)$$. Tổng của cặp số chẵn và cặp số lẻ đều chẵn và dĩ nhiên có đúng một trong hai tổng nhỏ hơn $$5$$ nên có đúng một trong $$4$$ xâu thỏa mãn khoảng cách đến $$z$$ thuộc $$\{0, 2, 4\}$$.

Vậy tất cả các giá trị $$n$$ cần tìm là $$n = 5$$ và $$n = 10$$. $$\square$$

Để kết thúc chủ đề này, ta sẽ thảo luận về vấn đề hiệu đối xứng trên nhiều tập. Bằng quy nạp, ta có thể chỉ ra được rằng nếu lấy hiệu đối xứng lần lượt của $$k$$ tập $$X_1, X_2, \ldots, X_k$$ thì

$$x \in (X_1 \Delta X_2 \Delta \ldots \Delta X_k) \Leftrightarrow x \text{ thuộc lẻ tập trong } k \text{ tập trên}.$$

Chú ý là điều này khó định nghĩa hơn ở Hamming distance. Từ ý tưởng trên, mời bạn đọc chỉ ra sự tương đương của hai bài toán sau và giải quyết chúng (tham khảo thêm tại [7]):

**Bài toán 5 (Chọn đội tuyển Phú Thọ 2018).** *Cho tập hợp $$S = \{1, 2, \ldots, n\}$$. Chứng minh rằng trong $$n + 1$$ tập con khác rỗng bất kỳ của $$S$$ thì ta luôn có thể chọn ra một số tập $$X_1, X_2, \ldots, X_k$$ (với $$2 \le k \le n + 1$$) sao cho*

$$X_1 \Delta X_2 \Delta \ldots \Delta X_k = \varnothing.$$

**Bài toán 6.** *Một lớp có $$n + 1$$ học sinh, tham gia vào $$n$$ câu lạc bộ. Chứng minh rằng có thể chọn ra một tập hợp khác rỗng các bạn học sinh sao cho trong mỗi câu lạc bộ, số học sinh được chọn là chẵn.*

## 2. Bài toán về phân hoạch cạnh của graph

### 2.1. Giới thiệu bài toán

Trong đề kiểm tra Thử thách mùa hè trong khuôn khổ chương trình trường hè của VIASM 2022, có bài 8 với nội dung như sau:

**Bài toán 7.** *Một câu lạc bộ học thuật có $$n$$ thành viên muốn tổ chức một số buổi chuyên đề. Ở từng buổi, mỗi thành viên sẽ phụ trách đúng một trong ba môn: Toán, Lý, Hóa (mỗi môn có ít nhất một người). Biết rằng với hai thành viên bất kỳ, tồn tại ít nhất một buổi chuyên đề mà họ không cùng phụ trách chung một môn.*

*a) Với $$n = 9$$, giả sử rằng câu lạc bộ tổ chức được đúng $$2$$ buổi chuyên đề. Hỏi sau khi tổ chức xong buổi đầu tiên, câu lạc bộ có bao nhiêu cách phân công thành viên cho buổi thứ hai?*

*b) Với $$n = 2022$$, tìm giá trị nhỏ nhất có thể có của số buổi chuyên đề.*

**Lời giải.** (tham khảo [3])

a) Ta thấy trong mỗi buổi, không thể có môn nào có nhiều hơn $$3$$ người vì nếu không, trong buổi sau, do chỉ có $$3$$ môn nên theo nguyên lý Dirichlet, sẽ có hai người tiếp tục phụ trách cùng môn, không thỏa mãn. Điều này cho thấy rằng mỗi môn phải có đúng $$3$$ người phụ trách.

Đánh số các thành viên là $$1, 2, \ldots, 9$$. Không mất tính tổng quát, giả sử buổi đầu tiên thì các nhóm (theo thứ tự môn Toán, Lý, Hóa) sẽ là:

$$(1, 2, 3),\; (4, 5, 6),\; (7, 8, 9).$$

Trong buổi tiếp theo, các thành viên của mỗi môn sẽ không được thuộc cùng môn nữa, vì thế số cách xếp cho ba người trong mỗi môn sẽ là $$3! = 6$$ và số cách phân công là $$6^3 = 216$$.

b) Gọi $$k$$ là số buổi chuyên đề mà câu lạc bộ tổ chức được. Trong buổi chuyên đề thứ $$i$$ với $$1 \le i \le k$$, gọi $$A_i, B_i, C_i$$ lần lượt là tập hợp các thành viên tham gia phụ trách từng môn: Toán, Lý, Hóa. Khi đó, với mỗi $$i$$, ta có $$A_i, B_i, C_i$$ là phân hoạch của các thành viên của câu lạc bộ.

Trong mỗi buổi thì các thành viên sẽ có $$3$$ cách chọn môn để phụ trách nên tổng cộng sẽ có tất cả $$3^k$$ cách chọn. Nếu $$n > 3^k$$ thì theo nguyên lý Dirichlet, sẽ có hai thành viên phải có cách chọn giống nhau ở tất cả $$k$$ buổi. Tuy nhiên, lúc đó hai thành viên sẽ luôn luôn thuộc cùng một môn trong mọi buổi, không thỏa mãn nên phải có $$n \le 3^k$$.

Ta sẽ chứng minh rằng với $$n \le 3^k$$ thì luôn xây dựng được. Thật vậy, đổi các số thứ tự của các học sinh từ $$0, 1, 2, \ldots, n - 1$$ sang hệ cơ số $$3$$ thì mỗi số sẽ ứng với một xâu tam phân có độ dài không vượt quá $$k - 1$$. Để đồng bộ hóa cho các xâu đó, ta thêm $$0$$ vào đằng trước để tất cả các xâu có cùng độ dài $$k$$. Ta định nghĩa quy tắc sau: trong buổi chuyên đề thứ $$i$$ với $$1 \le i \le k$$, ta các xâu mà chữ số thứ $$i$$ cùng là $$0$$ thì vào nhóm môn Toán, tương tự, cùng là $$1$$ thì vào nhóm môn Lý và cùng là $$2$$ thì vào nhóm môn Hóa.

Khi đó, với hai xâu bất kỳ khác nhau, ta thấy chúng phải khác nhau tại một vị trí nào đó, và số thứ tự của vị trí đó sẽ là buổi chuyên đề mà hai thành viên tương ứng tham gia vào hai môn khác nhau, thỏa mãn ràng buộc. Ứng với $$n = 2022$$, ta có ngay $$k \ge \lceil \log_3 2022 \rceil = 7$$ và $$k = 7$$ là giá trị nhỏ nhất cần tìm. $$\square$$

### 2.2. Phân tích và mở rộng

Nếu theo các ý tưởng đếm bằng hai cách thông thường, ta dễ có định hướng sai cho ý b) khi dự đoán số buổi chuyên đề vào khoảng $$\sqrt{n}$$. Việc phát hiện ra đánh giá chặn dưới là $$\log_3 n$$ và xây dựng thuận lợi bằng cách dùng xâu tam phân là điều khá bất ngờ.

Không khó để thấy rằng bài toán bên dưới đây chính là ý tưởng gốc của Bài toán 2 ở trên:

**Bài toán 8.** *Cho graph đơn, vô hướng đầy đủ $$G = (V, E)$$ có $$\lvertV\rvert = n$$. Cần tô màu mỗi cạnh của $$G$$ bởi một trong $$k$$ màu sao cho không có các cạnh nào cùng màu tạo thành chu trình lẻ. Tìm giá trị nhỏ nhất của $$k$$.*

Nói cách khác, ta cần phân hoạch các cạnh của $$G$$ ra $$k$$ graph con lưỡng phân (tính chất quen thuộc của graph lưỡng phân là không có chu trình lẻ), tham khảo [2].

Tại sao có sự liên hệ? Ta thấy rằng nếu như phân hoạch được các cạnh của $$G$$ thành công thì với hai đỉnh bất kỳ, sẽ luôn có một graph con lưỡng phân mà ở đó, chúng không được nối nhau. Phát biểu lại thành ngôn ngữ học sinh – câu lạc bộ và điều chỉnh lại kích thước từ $$2 \to 3$$, ta có ngay Bài toán 2 ở trên. Như thế, Bài toán 2 và cả lời giải của nó đã "che giấu" được thành công bản chất lý thuyết graph của nó. Một cách tổng quát, ta có thể thay điều kiện nhị phân, tam phân thành $$k$$–phân bất kỳ, tức là thay ba môn Toán–Lý–Hóa bởi $$k$$ môn học. Đáp số sẽ là $$\lceil \log_k n \rceil$$. Ngoài ra, trong [2], tác giả bài viết cũng có đưa ra lời giải nhờ việc dự đoán trước kết quả và sử dụng quy nạp cho cả hai chiều chặn dưới và xây dựng, nhưng khá dài dòng.

### 2.3. Liên hệ với bài toán về graph khác

Ý tưởng sử dụng hệ nhị phân, tam phân để việc xây dựng hiệu quả, triệt để hơn cũng có xuất hiện trong bài toán tương tự sau đây từ cuộc thi Olympic về Tin học – Technocup của Nga vào tháng 12/2021, tham khảo [5]. Bài toán đó đã được sử dụng trong đề kiểm tra đội tuyển VMO 2022 với nội dung như sau:

**Bài toán 9.** *Cho các số nguyên dương $$n > k \ge 2$$. Trong một quốc gia, có $$n$$ thành phố $$A_1, A_2, \ldots, A_n$$. Giữa hai thành phố $$A_i$$ và $$A_j$$, có tuyến đường bay từ $$A_i$$ đến $$A_j$$ khi và chỉ khi $$i < j$$. Một hành trình là một dãy gồm nhiều tuyến đường bay liên tiếp nhau và độ dài của nó là số tuyến đường bay trên đó. Người ta cấp phép khai thác cho các đường bay trên bởi các hãng hàng không sao cho mỗi đường bay chỉ được cấp phép cho đúng một hãng, đồng thời mọi hành trình có độ dài $$k$$ đều có chứa hai tuyến đường bay được cấp phép cho hai hãng khác nhau.*

*a) Cho $$n = 5$$, hãy tìm giá trị nhỏ nhất của số hãng hàng không ứng với $$k = 3$$ và ứng với $$k = 2$$.*

*b) Chứng minh rằng số lượng nhỏ nhất các hãng hàng không được cấp phép là $$\lceil \log_k n \rceil$$, trong đó ký hiệu $$\lceil x \rceil$$ là số nguyên nhỏ nhất không nhỏ hơn $$x$$.*

Ta có thể tóm tắt đề bài lại là: Cho graph đơn $$G = (V, E)$$ có hướng, $$\lvertV\rvert = n$$ và mỗi đỉnh ứng với đúng một trong $$n$$ số nguyên dương đầu tiên, ngoài ra cạnh nối từ $$i \to j$$ khi và chỉ khi $$i < j$$. Cần tô các cạnh bởi $$1$$ trong $$k$$ sao cho không có đường đi đơn độ dài $$k$$ có các cạnh tô cùng màu. Tìm giá trị nhỏ nhất của $$k$$.

**Lời giải.** (tham khảo [6]). Trong lời giải bên dưới, để đơn giản, ta quy ước gọi số thứ tự đại diện cho các thành phố.

a) Với $$n = 5, k = 3$$, có hành trình $$1 \to 2 \to 3 \to 4$$ độ dài $$3$$ nên trên đó phải có ít nhất hai đường bay được cấp phép cho hai hãng khác nhau. Khi đó, số hãng hàng không ít nhất là $$2$$. Ta có phương án như sau, mỗi màu đại diện cho một hãng hàng không:

![Phương án tô màu với n=5, k=3 bằng 2 màu](/public/epsilon/so-22/figures/fig13-2.svg)

Với $$n = 5, k = 2$$, rõ ràng phải có ít nhất $$2$$ hãng hàng không $$X, Y$$. Giả sử chỉ có hai hãng như thế, xét hành trình $$1 \to 2 \to 3$$, $$2 \to 3 \to 4$$ và $$3 \to 4 \to 5$$, thì các tuyến $$(1, 2), (2, 3), (3, 4), (4, 5)$$ phải được cấp phép xen kẽ, giả sử là $$X, Y, X, Y$$. Khi đó, xét $$1 \to 2 \to 4$$ thì $$(2, 4)$$ cấp phép cho $$Y$$; khi đó $$2 \to 4 \to 5$$ lại có tuyến $$(2, 4), (4, 5)$$ cùng cấp phép cho $$Y$$, không thỏa. Do đó, số hãng hàng không ít nhất là $$3$$ và ta xây dựng như hình:

![Phương án tô màu với n=5, k=2 bằng 3 màu](/public/epsilon/so-22/figures/fig13-3.svg)

b) Đầu tiên, để chứng minh số hãng hàng không ít nhất là $$\lceil \log_k n \rceil$$, ta sẽ chỉ ra rằng nếu có $$m$$ hãng hàng không thì phải có số thành phố $$n \le k^m$$ bằng cách quy nạp theo $$m$$. Với $$m = 0$$ thì rõ ràng không thể có đường bay nào nên $$n = 1 = k^0$$. Giả sử nếu có không quá $$m - 1$$ hãng hàng không thì số thành phố không quá $$k^{m-1}$$. Bây giờ xét $$m$$ hãng hàng không và giả sử cấp phép được cho các tuyến bay của $$n$$ thành phố. Xét một hãng hàng không $$X$$ trong đó và ta chia các thành phố ra các nhóm. Cụ thể là nhóm thứ $$i$$ gồm các thành phố $$a$$ có tính chất: hành trình bay dài nhất chỉ đi qua các tuyến được cấp phép cho $$X$$, kết thúc tại $$a$$ thì có độ dài đúng bằng $$i$$. Khi đó, theo ràng buộc của đề bài thì ta sẽ có $$0 \le i \le k - 1$$.

Ta thấy rằng trong mỗi nhóm $$i$$, giả sử có hai thành phố $$b, c$$ với $$b < c$$ mà chặng $$(b, c)$$ được cấp phép cho $$X$$. Theo định nghĩa thì có hành trình độ dài $$i$$ kết thúc tại $$b$$, kết hợp thêm tuyến $$(b, c)$$ nữa thì được hành trình độ dài $$i + 1$$ kết thúc tại $$c$$, mâu thuẫn. Vì thế, trong mỗi nhóm, không có tuyến nào được cấp phép cho $$X$$. Tiếp đến, dễ thấy rằng trong mỗi nhóm, ta cấp phép cho không quá $$m - 1$$ hãng hàng không nên số thành phố trong đó sẽ không quá $$k^{m-1}$$, từ đó có $$n \le k \cdot k^{m-1} = k^m$$. Quy nạp hoàn tất.

Cuối cùng, để xây dựng, ta biểu diễn các số $$0, 1, 2, \ldots, n - 1$$ theo hệ cơ số $$k$$ thì rõ ràng, mỗi số sẽ có độ dài không vượt quá $$m = \lceil \log_k n \rceil$$ chữ số. Để chuẩn hóa độ dài cùng là $$m$$, với các biểu diễn $$k$$–phân chưa đủ số lượng chữ số này, ta viết thêm $$0$$ vào trước. Ứng với hai số $$a, b \in \{1, 2, \ldots, n\}$$ mà chữ số thứ $$i$$ đầu tiên tính từ trái sang phải của chúng là khác nhau, ta sẽ cấp phép đường bay giữa $$a, b$$ cho hãng hàng không thứ $$i$$. Chú ý rằng nếu $$a_i, b_i$$ lần lượt là hai chữ số đó thì $$a_i < b_i \Leftrightarrow a < b$$ (do các vị trí trước đã bằng nhau).

$$\begin{aligned} a &= a_{m-1} \ldots a_2 a_1 a_0 \\ b &= b_{m-1} \ldots b_2 b_1 b_0 \end{aligned}$$

Ta sẽ chỉ ra cách cấp phép này là thỏa mãn. Thật vậy, giả sử có $$k + 1$$ thành phố mà hành trình bay qua chúng có độ dài $$k$$ và được cấp phép cho cùng một hãng hàng không thứ $$i$$. Giả sử hành trình đó là $$x_1 \to x_2 \to \cdots \to x_{k+1}$$ thì $$x_1 < x_2 < \ldots < x_{k+1}$$ và tại vị trí thứ $$i$$ của các số này, ta cũng có một dãy $$k + 1$$ chữ số sắp tăng ngặt, điều này vô lý vì trong hệ $$k$$ phân chỉ có $$k$$ chữ số. Như thế, cách xây dựng trên thỏa mãn điều kiện. Bài toán được giải quyết. $$\square$$

Cuối cùng, ta phân tích thêm về điểm chung của hai bài toán nêu trên: ta thấy cách đánh giá, cách xây dựng và cả đáp số của hai bài toán 8 và 9 là rất giống nhau. Cũng có thể chỉ ra rằng khi $$k = 2$$ thì Bài toán 8 cũng tương đương với Bài toán 9. Thật vậy, bởi vì ta có thể tiến hành "vô hướng hóa" graph $$G$$ trong Bài 9 và sử dụng tính chất không có chu trình lẻ của graph lưỡng phân nên có thể thiết lập được song ánh, tham khảo [8]. Đáng tiếc là với $$k > 2$$ thì khó có thể chỉ ra sự tương đương nữa.

Một điểm chung khác là các cách xây dựng của cả hai bài cùng có nhược điểm là chưa có tính balanced, tức là sự cân bằng giữa các tập trong phân hoạch, có tập con có kích thước lớn, có tập có kích thước nhỏ. Nếu tìm ra được một cách xây dựng khác đảm bảo được thêm yếu tố này thì biết đâu hai bài toán sẽ có các ứng dụng thực tế thú vị. Tính cân bằng đó cũng có thể thể hiện trong bài toán sau đây (tham khảo thêm tại [9]):

**Bài toán 10.** *Cho cây nhị phân hoàn hảo có chiều cao là $$h$$, có tổng cộng $$2^{h+1} - 1$$ đỉnh. Chứng minh rằng có thể phân hoạch các đỉnh của cây ra thành $$h$$ phần sao cho không có hai đỉnh nào cùng phần là tổ tiên của nhau.*

## Tài liệu

[1] Website `https://en.wikipedia.org/wiki/Hamming_code`.

[2] Trần Nguyễn Nam Hưng, *Các bài toán tổ hợp chọn lọc*, bài viết trên group "Hướng tới Olympic Toán VN", tháng 02/2021.

[3] Nguyễn Chu Gia Vượng, *Đáp án đề kiểm tra "Thử thách mùa hè"* của VIASM năm 2022.

[4] BTC kỳ thi Duyên hải Bắc Bộ 2022, *Đáp án đề kiểm tra khối 10*, năm 2022.

[5] Tlatoani on codeforces.com, *Editorial for Technocup 2022 — Elimination Round 1 and Codeforces Round 749 (Div. 1+Div. 2), 1586F - Defender of Childhood Dreams*, năm 2021.

[6] Đề kiểm tra chuẩn bị cho kỳ thi VMO 2022, tháng 02/2022.

[7] Vũ Hồng Sơn, *Bài giảng tổ hợp tại trường Đông Vinh* năm 2021.

[8] Hoàng Tiến Nguyên, *Ý tưởng liên hệ giữa bài toán 2.1 và bài toán 2.2*, tháng 03/2022.

[9] Quang Cao, Rinaldo Gagiano, Duy Huynh, Xun Yi, Son Hoang Dau, Phuc Lu Le, Quang-Hung Luu, Emanuele Viterbo, Yu-Chih Huang, Jingge Zhu, Mohammad M. Jalalzai, Chen Feng, *Ancestral Colorings of Perfect Binary Trees With Applications in Private Retrieval of Merkle Proofs*, available at: `https://arxiv.org/abs/2205.05211`.
