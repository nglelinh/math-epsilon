---
layout: epsilon_article
issue_slug: "so-15"
slug: "09-hoc-dem-nhu-the-nao"
section: "Toán học & Olympic"
title: "Học đếm như thế nào?"
author: "Vũ Hồng Sơn"
pages: "69–75"
year: 2019
lang: vi
permalink: /epsilon/so-15/hoc-dem-nhu-the-nao/
---

*Vũ Hồng Sơn (Giáo viên THPT Chuyên Hùng Vương)*

## 1. Lời giới thiệu

Trong toán học, mỗi bài toán hình học, số học, đại số ... đều có những vẻ đẹp riêng. Nhưng với cá nhân tác giả, các bài toán tổ hợp, đặc biệt là bài toán đếm có một vẻ đẹp rất đặc biệt. Bạn có tìm được ở đâu những bài toán có phát biểu đơn giản, dễ nhớ như thế? Bạn có tìm được ở đâu các bài toán mà có thể cả lớp đều làm được, nhưng mỗi bạn lại ra một kết quả khác nhau? Và hẳn bạn sẽ cảm thấy vô cùng sung sướng khi mình là người duy nhất trong lớp ra đáp số đúng? Nó là một cảm xúc rất khác biệt so với khi mình bạn giải được một bài toán.

Mỗi khi nghĩ ra lời giải cho một bài toán, đặc biệt là các bài toán đơn giản nhất; thông thường tôi ít khi cho phép mình được cảm thấy thỏa mãn. Tôi luôn có một câu hỏi đặt ra trong đầu là:

1. Lời giải này có thể sử dụng cho các bài toán khác hay không? Mình có thể sáng tạo ra các bài toán gần giống bài toán cũ mà không thể sử dụng lời giải trên hay không?
2. Nếu suy nghĩ theo hướng khác có thể có những lời giải khác hay không?
3. Nếu tổng quát hóa bài toán, cách giải cũ còn dùng được không? Liệu có cách giải mới tốt hơn?

Ba phần của chuyên đề "Học đếm như thế nào" sẽ cùng bạn đi theo ba câu hỏi trên.

## 2. Sáng tạo các bài toán tương tự

Chúng ta hãy đến với ví dụ đầu tiên.

**Ví dụ 1.** *Từ các chữ số 1, 2, 3; hỏi có thể lập được bao nhiêu số tự nhiên có 10 chữ số.*

**Lời giải.** Đây là một bài toán sử dụng quy tắc nhân cơ bản. Xét một số có 10 chữ số bất kì $$\overline{a_1 a_2 \dots a_{10}}$$. Khi đó:

1. Có 3 cách chọn $$a_1$$ là 1, 2 hoặc 3.
2. Có 3 cách chọn $$a_2$$ là 1, 2 hoặc 3.
3. ...
4. Có 3 cách chọn $$a_{10}$$ là 1, 2 hoặc 3.

Theo quy tắc nhân, có tất cả $$3^{10}$$ cách chọn số $$\overline{a_1 a_2 \dots a_{10}}$$. Vậy có tất cả $$3^{10}$$ số thỏa mãn yêu cầu bài toán.

Nếu chúng ta thay đổi giả thiết đi một chút, nghĩa là thêm một số yêu cầu cho số $$\overline{a_1 a_2 \dots a_{10}}$$ cần tìm, chúng ta có thể thu được hàng loạt bài toán.

**Ví dụ 2.** *Từ các chữ số 1, 2, 3; hỏi có thể lập được bao nhiêu số tự nhiên lẻ có 10 chữ số.*

**Đáp số.** $$2 \cdot 3^9$$.

**Ví dụ 3.** *Từ các chữ số 1, 2, 3; hỏi có thể lập được bao nhiêu số tự nhiên có 10 chữ số mà hai chữ số kề nhau bất kì khác nhau.*

**Lời giải.** Xét một số có 10 chữ số thỏa mãn yêu cầu bài toán $$\overline{a_1 a_2 \dots a_{10}}$$. Khi đó:

1. Có 3 cách chọn $$a_1$$ là 1, 2 hoặc 3.
2. Có 2 cách chọn $$a_2$$ do $$a_2$$ khác $$a_1$$.
3. ...
4. Có 2 cách chọn $$a_{10}$$ do $$a_{10}$$ khác $$a_9$$.

Theo quy tắc nhân, có tất cả $$3 \cdot 2^9$$ cách chọn số $$\overline{a_1 a_2 \dots a_{10}}$$. Vậy có tất cả $$3 \cdot 2^9$$ số thỏa mãn yêu cầu bài toán.

**Ví dụ 4.** *Từ các chữ số 1, 2, 3; hỏi có thể lập được bao nhiêu số tự nhiên lẻ có 10 chữ số mà hai chữ số kề nhau bất kì khác nhau.*

**Nhận xét.** Xét một số có 10 chữ số thỏa mãn yêu cầu bài toán $$\overline{a_1 a_2 \dots a_{10}}$$. Nếu vẫn đếm một cách thông thường như trước, ta có:

1. Có 3 cách chọn $$a_1$$ là 1, 2 hoặc 3.
2. Có 2 cách chọn $$a_2$$ do $$a_2$$ khác $$a_1$$.
3. ...
4. Có 2 cách chọn $$a_9$$ do $$a_9$$ khác $$a_8$$.

Có bao nhiêu cách chọn $$a_{10}$$? Ta thấy ngay $$a_{10}$$ phải thỏa mãn hai điều kiện đồng thời: vừa phải là số lẻ, vừa phải khác $$a_9$$. Như vậy nếu $$a_9 = 2$$ sẽ có 2 cách chọn $$a_{10}$$; nhưng nếu $$a_9 = 1$$ hoặc $$a_9 = 3$$ thì chỉ có duy nhất một cách chọn $$a_{10}$$. Như vậy ta không thể sử dụng quy tắc nhân trong trường hợp này. Vậy phải giải quyết như thế nào? Ta thấy $$a_{10}$$ thì bị điều kiện ràng buộc, tuy nhiên $$a_1$$ lại không có điều kiện ràng buộc gì. Như vậy chỉ cần đếm ngược lại từ phía $$a_{10}$$, ta dễ dàng tìm ra lời giải.

**Lời giải.** Xét một số có 10 chữ số thỏa mãn yêu cầu bài toán $$\overline{a_1 a_2 \dots a_{10}}$$. Khi đó:

1. Có 2 cách chọn $$a_{10}$$ là 1 hoặc 3.
2. Có 2 cách chọn $$a_9$$ do $$a_9$$ khác $$a_{10}$$.
3. ...
4. Có 2 cách chọn $$a_1$$ do $$a_1$$ khác $$a_2$$.

Theo quy tắc nhân, có tất cả $$2^{10}$$ cách chọn số $$\overline{a_1 a_2 \dots a_{10}}$$. Vậy có tất cả $$2^{10}$$ số thỏa mãn yêu cầu bài toán.

**Nhận xét.** Ta nhận thấy nếu đếm từ đầu tới đuôi mà vướng thì đếm ngược từ đuôi lên đầu. Vậy nếu ở đầu cũng vướng thì phải đếm như thế nào? Ta sẽ nghĩ ra bài toán mà phương án đếm từ đuôi lên đầu cũng không sử dụng được nữa. Hay nói cách khác, ta phải thêm điều kiện cho $$a_1$$. Cách đơn giản nhất là gì? Đó là $$a_1$$ phải khác 0. Ta có bài toán sau.

**Ví dụ 5.** *Từ các chữ số 0, 1, 2, 3; hỏi có thể lập được bao nhiêu số tự nhiên lẻ có 10 chữ số mà hai chữ số kề nhau bất kì khác nhau.*

Đếm từ đầu đến đuôi không được, từ đuôi lên đầu cũng không xong, vậy phải đếm như thế nào? Nếu bạn để ý thấy rằng số 10 trong bài toán trên là không hề quan trọng, ta hoàn toàn có thể tổng quát cho $$n$$. Khi đó ta có thể nghĩ đến phương án truy hồi.

**Lời giải.** Ta xét bài toán tổng quát: Từ các chữ số 0, 1, 2, 3; hỏi có thể lập được bao nhiêu số tự nhiên lẻ có $$n$$ chữ số mà hai chữ số kề nhau bất kì khác nhau.

Kí hiệu $$f_n$$ là số cần tìm. Xét $$n \geqslant 4$$. Gọi $$\overline{a_1 a_2 \dots a_n}$$ là số có $$n$$ chữ số thỏa mãn yêu cầu bài toán. Khi đó ta thấy $$a_n$$ phải là số lẻ và $$a_1$$ phải khác 0. Ta xét hai trường hợp:

1. $$a_2 = 0$$. Khi đó có 3 cách chọn $$a_1$$ là 1, 2, 3. Do $$a_3 \neq a_2 = 0$$ nên $$\overline{a_3 a_4 \dots a_n}$$ tạo thành một số có $$n - 2$$ chữ số lẻ thỏa mãn yêu cầu bài toán. Khi đó có $$f_{n-2}$$ cách chọn số $$\overline{a_3 a_4 \dots a_n}$$.
2. $$a_2 \neq 0$$. Khi đó có 2 cách chọn $$a_1$$ là 2 số thuộc tập $$\{1, 2, 3\}$$ và khác $$a_2$$. Hơn nữa $$\overline{a_2 a_3 \dots a_n}$$ tạo thành một số có $$n - 1$$ chữ số lẻ thỏa mãn yêu cầu bài toán. Khi đó có $$f_{n-1}$$ cách chọn số $$\overline{a_2 a_3 \dots a_n}$$.

Theo quy tắc cộng và quy tắc nhân, ta có

$$f_n = 2f_{n-1} + 3f_{n-2} \quad \forall n \geqslant 4.$$

Dễ dàng tính được $$f_1 = 2$$, $$f_2 = 4$$, $$f_3 = 14$$. Sử dụng các kiến thức cơ bản về dãy số, ta có

$$f_n = \frac{1}{2}\left(3^n - (-1)^n\right).$$

Vậy $$f_{10} = 29524$$.

Tương tự như trên, ta có thể sáng tạo ra hàng loạt bài toán. Và chắc chắn, sẽ không có một phương pháp chung cho các bài toán này.

**Ví dụ 6.** *Từ các chữ số 1, 2, 3; hỏi có thể lập được bao nhiêu số tự nhiên có 10 chữ số thỏa mãn:*

1. Là số chẵn.
2. Là số chia hết cho ba.
3. Là số chẵn chia hết cho ba.
4. Không có hai chữ số 2 nào kề nhau.
5. Hai chữ số kề nhau bất kì khác nhau.
6. Xuất hiện đủ cả 3 chữ số 1, 2, 3.
7. Xuất hiện đủ cả 3 chữ số 1, 2, 3 và chia hết cho 3.
8. Số chữ số 1 lớn hơn số chữ số 2.
9. Chữ số 1 và 2 không đứng cạnh nhau.
10. Hai chữ số kề nhau hơn kém nhau 1 đơn vị.

## 3. Nhiều cách giải cho một bài toán

Với những bài toán cơ bản, nhiều bạn có thói quen giải được là bỏ qua. Nhiều bạn thậm chí có thể coi bài dễ không thèm làm. Tuy nhiên với một bài toán cơ bản, nhưng nếu tập cho mình thói quen suy nghĩ theo nhiều hướng khác nhau, các bạn có thể thu được những lợi ích sau:

1. Biết được phương án nào tốt, phương án nào không tốt với những dạng bài khác nhau, từ đó dần hình thành kinh nghiệm, phản xạ với các dạng bài tập khác nhau.
2. Ôn tập đồng thời nhiều kiến thức đã học. Từ đó có được nền tảng kiến thức vững chắc.
3. Khi kết hợp nhiều phương pháp khác nhau, biết đâu bạn có thể thu được nhiều điều thú vị.

Sau đây là một ví dụ như vậy.

**Ví dụ 7.** *(2.18 SBT Đại số và giải tích 11 nâng cao Trang 63).* Cho tập hợp $$S_n = \{1, 2, 3, \dots, n\}$$ trong đó $$n$$ là số nguyên dương lớn hơn 1. Hỏi có bao nhiêu cặp sắp thứ tự $$(x, y)$$ thỏa mãn $$x, y \in S_n$$ và $$x \leqslant y$$.

**Lời giải.**

*Cách 1.* Ta xét hai trường hợp:

1. Nếu $$x = y$$ thì có $$n$$ cặp sắp thứ tự $$(x, y)$$ thỏa mãn.
2. Nếu $$x < y$$ thì có $$C_n^2$$ cặp sắp thứ tự $$(x, y)$$ thỏa mãn. (Vì chọn 2 số bất kì trong tập hợp $$S_n$$ luôn có một số lớn hơn, một số bé hơn. Sắp thứ tự của chúng ta được cặp sắp thứ tự $$(x, y)$$ thỏa mãn).

Áp dụng quy tắc cộng ta có kết quả là

$$C_n^2 + n = \frac{n(n - 1)}{2} + n = \frac{n(n + 1)}{2} = C_{n+1}^2.$$

*Cách 2.* Đặt $$A = \{(x, y) \mid x, y \in S_n, x \leqslant y\}$$; ta cần tính $$\lvert A\rvert$$.

Giờ ta để ý, nếu ta chọn $$y$$ trước, khi đó do $$x \leqslant y$$ nên $$x$$ có $$y$$ cách chọn. Cho $$y$$ chạy từ 1 tới $$n$$, ta có $$\lvert A\rvert = \sum_{y=1}^n y$$.

Sử dụng kết quả quen thuộc của đại số ta có:

$$\lvert A\rvert = 1 + 2 + 3 + \dots + n = \frac{n(n + 1)}{2}.$$

*Cách 3.* Đặt $$A = \{(x, y) \mid x, y \in S_n, x \leqslant y\}$$; $$B = \{(x, y) \mid x, y \in S_{n+1}, x < y\}$$. Xét ánh xạ

$$f : A \to B, \quad (x, y) \mapsto (x, y + 1).$$

Dễ thấy $$f$$ là song ánh. Mặt khác ta thấy số phần tử của tập $$B$$ chính là số tập con có hai phần tử của $$S_{n+1}$$. Khi đó ta có $$\lvert B\rvert = C_{n+1}^2$$. Vậy $$\lvert A\rvert = \lvert B\rvert = C_{n+1}^2$$.

**Nhận xét.** Chúng ta cùng xem xét lại cả ba cách giải trên.

1. Cách 1 và cách 2 khá tự nhiên. Khi chúng tôi cho học sinh làm thử bài toán này, đa số các bạn đều làm theo một trong hai cách trên.
2. Cách 3 nó được tôi nghĩ đến sau khi ra được kết quả ở cách 1 và cách 2. Từ kết quả $$C_{n+1}^2$$, một cách tự nhiên ta thấy rằng đây chính là số các tập con có hai phần tử của tập $$S_{n+1} = \{1, 2, \dots, n + 1\}$$. Tuy cách song ánh được nghĩ ra "sau khi" có kết quả; nhưng nó cũng giúp các bạn rèn luyện cách thiết lập các song ánh. Một phần khó nhất trong phép đếm.
3. Từ kết quả $$C_{n+1}^2$$ ở cách 3 và nếu cách 2 chúng ta dừng lại ở $$\lvert A\rvert = 1 + 2 + 3 + \dots + n$$. Ta có thể coi như chúng ta đã chứng minh được đẳng thức

   $$1 + 2 + 3 + \dots + n = C_{n+1}^2 = \frac{n(n + 1)}{2}$$

   bằng phương pháp "Đếm hai cách".
4. Cách 3 tuy là khó nhất, nhưng nó cũng là cơ sở để ta có thể phát triển bài toán ra thêm nhiều bài toán tương tự khác; cũng như từ đó ta có thêm một cách chứng minh các đẳng thức đại số theo phương pháp "Đếm hai cách".

Sau đây là một số mở rộng của bài toán 7.

**Ví dụ 8.** *Cho tập hợp $$S_n = \{1, 2, 3, \dots, n\}$$ trong đó $$n$$ là số nguyên dương lớn hơn 1. Hỏi có bao nhiêu bộ sắp thứ tự $$(x, y, z)$$ thỏa mãn $$x, y, z \in S_n$$ và $$x \leqslant y \leqslant z$$.*

**Ví dụ 9.** *Cho tập hợp $$S_n = \{1, 2, 3, \dots, n\}$$ trong đó $$n$$ là số nguyên dương lớn hơn 1. Hỏi có bao nhiêu bộ sắp thứ tự $$(x, y, z)$$ thỏa mãn $$x, y, z \in S_n$$ và $$x, y \leqslant z$$.*

**Ví dụ 10.** *Cho tập hợp $$S_n = \{1, 2, 3, \dots, n\}$$ trong đó $$n$$ là số nguyên dương lớn hơn 1.*

1. *Hỏi có bao nhiêu bộ sắp thứ tự $$(x, y, z, t)$$ thỏa mãn $$x, y, z, t \in S_n$$ và $$x, y, z \leqslant t$$.*
2. *Hỏi có bao nhiêu bộ sắp thứ tự $$(x, y, z, t)$$ thỏa mãn $$x, y, z, t \in S_n$$ và $$x \leqslant y$$ và $$z \leqslant t$$.*

**Ví dụ 11.**

1. *Có bao nhiêu bộ sắp thứ tự $$(m, n)$$ sao cho $$m \mid n$$ và $$n \mid 2^{2019}$$.*
2. *Có bao nhiêu bộ sắp thứ tự $$(a_1, a_2, \dots, a_n)$$ sao cho $$a_i \mid a_{i+1}$$ $$\forall i = 1, 2, \dots, n - 1$$ và $$a_n \mid 2^{2019}$$.*
3. *Có bao nhiêu bộ sắp thứ tự $$(a_1, a_2, \dots, a_n)$$ sao cho $$a_i \mid a_{i+1}$$ $$\forall i = 1, 2, \dots, n - 1$$ và $$a_n \mid 10^{2019}$$.*

## 4. Tổng quát hóa các bài toán đơn giản

**Ví dụ 12.** *Đội thanh niên xung kích của một trường phổ thông có 12 học sinh, gồm 5 học sinh lớp A, 4 học sinh lớp B, 3 học sinh lớp C. Cần chọn 4 học sinh đi làm nhiệm vụ, sao cho mỗi lớp có ít nhất 1 học sinh. Hỏi có bao nhiêu cách chọn như vậy?*

Thông thường, đa số các bạn sẽ làm ví dụ trên bằng phương pháp liệt kê hay lập bảng. Tuy nhiên phương án đấy chắc chắn sẽ không phù hợp khi chúng ta tổng quát hóa bài toán một cách rất tự nhiên như sau:

**Ví dụ 13.** *Cho $$m, n, p, k$$ là các số nguyên dương ($$k \geqslant 3$$). Có $$m$$ bạn học sinh lớp A, $$n$$ học sinh lớp B, $$p$$ học sinh lớp C. Hỏi có bao nhiêu cách chọn ra $$k$$ học sinh sao mỗi lớp có ít nhất một bạn học sinh được chọn.*

**Đáp số.**

$$C_{m+n+p}^k - C_{m+n}^k - C_{n+p}^k - C_{p+m}^k + C_m^k + C_n^k + C_p^k.$$

*(Chúng ta quy ước $$C_n^k = 0$$ nếu $$k > n$$.)*

**Ví dụ 14.** *Có bao nhiêu số tự nhiên có dạng $$\overline{abcd}$$, trong đó $$1 \leqslant a \leqslant b \leqslant c \leqslant d \leqslant 9$$.*

Ngoài phương pháp liệt kê, chúng tôi xin trình bày thêm hai cách giải khác sử dụng song ánh.

**Hướng dẫn.**

*Cách 1.* Gọi $$A$$ là tập số tự nhiên có dạng $$\overline{abcd}$$, trong đó $$1 \leqslant a \leqslant b \leqslant c \leqslant d \leqslant 9$$. Ta đặt

$$B = \left\{(x; y; z; t) \in \mathbb{N}^4 \mid 1 \leqslant x < y < z < t \leqslant 12\right\}.$$

Khi đó ta có song ánh

$$f : A \to B, \quad \overline{abcd} \mapsto (x; y; z; t) = (a; b + 1; c + 2; d + 3).$$

Mặt khác dễ dàng tính được số phần tử của $$B$$ là $$C_{12}^4$$. Vậy $$\lvert A\rvert = C_{12}^4$$.

**Đáp số:** $$C_{12}^4$$.

*Cách 2.* Gọi $$A$$ là tập số tự nhiên có dạng $$\overline{abcd}$$, trong đó $$1 \leqslant a \leqslant b \leqslant c \leqslant d \leqslant 9$$. Ta đặt

$$C = \left\{(x_1; x_2; x_3; x_4; x_5) \in \mathbb{N}^5 \mid x_1 + x_2 + x_3 + x_4 + x_5 = 8\right\}.$$

Khi đó ta có song ánh

$$f : A \to C, \quad \overline{abcd} \mapsto (x_1; x_2; x_3; x_4; x_5) = (a - 1; b - a; c - b; d - c; 9 - d).$$

Sử dụng kết quả bài toán chia kẹo Euler, dễ dàng tính được số phần tử của $$C$$ là $$C_{12}^4$$. Vậy $$\lvert A\rvert = C_{12}^4$$.

**Đáp số:** $$C_{12}^4$$.

Từ hai cách trên, các bạn có thể dễ dàng làm được bài toán tổng quát sau:

**Ví dụ 15.** *Cho số nguyên dương $$n$$. Có bao nhiêu số tự nhiên có $$n$$ chữ số $$\overline{a_1 a_2 \dots a_n}$$ thỏa mãn $$1 \leqslant a_1 \leqslant a_2 \leqslant \dots \leqslant a_n \leqslant 9$$.*

**Đáp số.** $$C_{8+n}^n$$.
