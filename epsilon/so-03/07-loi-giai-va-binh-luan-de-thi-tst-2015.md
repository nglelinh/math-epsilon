---
layout: epsilon_article
issue_slug: "so-03"
slug: "07-loi-giai-va-binh-luan-de-thi-tst-2015"
section: "Toán sơ cấp"
title: "Lời giải và bình luận đề thi TST 2015"
author: "Trần Nam Dũng"
pages: "89–104"
year: 2015
lang: vi
permalink: /epsilon/so-03/loi-giai-va-binh-luan-de-thi-tst-2015/
---

**Trần Nam Dũng** *(Đại học KHTN, Tp. Hồ Chí Minh)*

## Tóm tắt nội dung

Trong số trước, bạn Trần Quang Hùng đã đưa ra lời giải cho hai bài toán hình học trong đề chọn đội tuyển Việt Nam năm 2015 cùng với những phân tích bình luận thú vị liên quan. Ở đây, trong số này, chúng tôi sẽ tiếp tục giới thiệu cùng bạn đọc lời giải cho 4 bài toán còn lại của đề thi.

---

## Bài toán 1

Gọi $$\alpha$$ là nghiệm dương của phương trình $$x^2 + x = 5$$. Giả sử $$n$$ là số nguyên dương và các số nguyên không âm $$c_0, c_1, c_2, \dots, c_n$$ thỏa mãn đẳng thức

$$c_0 + c_1 \alpha + c_2 \alpha^2 + \dots + c_n \alpha^n = 2015. \qquad (*)$$

a) Chứng minh rằng $$c_0 + c_1 + c_2 + \dots + c_n \equiv 2 \pmod{3}$$.

b) Tìm giá trị nhỏ nhất của tổng $$c_0 + c_1 + c_2 + \dots + c_n$$.

### Lời giải

**a) Cách 1.** Ta chứng minh bằng quy nạp theo $$n$$. Với $$n = 0$$, ta có $$c_0 = 2015$$, như vậy mệnh đề đúng. Với $$n = 1$$, do $$\alpha$$ là số vô tỷ nên đẳng thức $$c_0 + c_1 \alpha = 2015$$ chỉ có thể xảy ra khi $$c_1 = 0, c_0 = 2015$$, mệnh đề vẫn đúng.

Giả sử mệnh đề đã đúng đến $$n \ge 2$$. Xét các số nguyên không âm $$c_0, c_1, c_2, \dots, c_n, c_{n+1}$$ thỏa mãn đẳng thức

$$c_0 + c_1 \alpha + c_2 \alpha^2 + \dots + c_n \alpha^n + c_{n+1} \alpha^{n+1} = 2015.$$

Sử dụng đẳng thức $$\alpha^2 = 5 - \alpha$$, ta có $$c_{n+1}\alpha^{n+1} = c_{n+1}\alpha^{n-1}(5 - \alpha)$$. Suy ra

$$c_0 + c_1 \alpha + c_2 \alpha^2 + \dots + (c_{n-1} + 5c_{n+1})\alpha^{n-1} + (c_n - c_{n+1})\alpha^n = 2015.$$

Áp dụng giả thiết quy nạp, ta có

$$c_0 + c_1 + c_2 + \dots + (c_{n-1} + 5c_{n+1}) + (c_n - c_{n+1}) \equiv 2 \pmod{3}.$$

Nhưng đây cũng có nghĩa là

$$c_0 + c_1 + \dots + c_{n-1} + c_n + c_{n+1} \equiv 2 \pmod{3}.$$

Vậy mệnh đề đúng với $$n + 1$$. Theo nguyên lý quy nạp toán học, ta có điều phải chứng minh.

**Cách 2.** Xét đa thức $$P(x) = c_0 + c_1 x + c_2 x^2 + \dots + c_n x^n - 2015$$ thì $$P(\alpha) = 0$$. Ta chứng minh rằng $$P(x)$$ chia hết cho $$Q(x) = x^2 + x - 5$$, tức là $$P(x) = Q(x) \cdot S(x)$$ với $$S(x)$$ là đa thức với hệ số nguyên.

Thật vậy, giả sử $$P(x) = Q(x) \cdot S(x) + Ax + B$$, với $$A, B$$ nguyên. Thay $$x = \alpha$$ vào ta được $$A\alpha + B = 0$$. Do $$\alpha$$ là số vô tỷ nên điều này chỉ có thể xảy ra khi $$A = B = 0$$. Vậy $$P(x) = Q(x) \cdot S(x)$$. Thay $$x = 1$$ vào ta được $$c_0 + c_1 + c_2 + \dots + c_n - 2015 = -3 \cdot S(1)$$, suy ra

$$c_0 + c_1 + c_2 + \dots + c_n \equiv 2 \pmod{3}.$$

**b)** Với mỗi bộ số nguyên không âm $$(c_0, c_1, c_2, \dots, c_n)$$ thỏa mãn $$(*)$$, ta gọi $$c_0 + c_1 + c_2 + \dots + c_n$$ là *giá* của bộ số đó. Do tính sắp thứ tự tốt của tập các số tự nhiên, tồn tại bộ số $$(c_0, c_1, c_2, \dots, c_n)$$ thỏa mãn $$(*)$$ với giá nhỏ nhất.

Ta chứng minh nhận xét quan trọng sau:

**Nhận xét.** *Nếu $$(c_0, c_1, c_2, \dots, c_n)$$ là bộ có giá nhỏ nhất thì $$c_i < 5$$ với mọi $$i = 0, 1, 2, \dots, n$$.*

*Chứng minh.* Ta chứng minh bằng phản chứng. Giả sử tồn tại $$i$$ sao cho $$c_i \ge 5$$. Khi đó dựa vào đẳng thức $$5 = \alpha^2 + \alpha$$, ta có

$$c_i \alpha^i = (c_i - 5)\alpha^i + (\alpha^2 + \alpha)\alpha^i = (c_i - 5)\alpha^i + \alpha^{i+1} + \alpha^{i+2}.$$

Như vậy, bộ số $$(c_0, c_1, c_2, \dots, c_i - 5, c_{i+1} + 1, c_{i+2} + 1, \dots, c_n)$$ cũng thỏa mãn $$(*)$$ và có giá

$$c_0 + c_1 + \dots + (c_i - 5) + (c_{i+1} + 1) + (c_{i+2} + 1) + \dots + c_n = c_0 + c_1 + \dots + c_n - 3$$

nhỏ hơn giá của bộ $$(c_0, c_1, \dots, c_n)$$. Điều này mâu thuẫn với cách chọn $$(c_0, c_1, \dots, c_n)$$ ở trên. $$\square$$

Bây giờ, giống như phần a) ta đặt:

$$P(x) = c_0 + c_1 x + c_2 x^2 + \dots + c_n x^n - 2015$$

và $$Q(x) = x^2 + x - 5$$ thì theo a), $$P(x) = Q(x) \cdot S(x)$$. Đặt:

$$S(x) = b_0 + b_1 x + b_2 x^2 + \dots + b_{n-2} x^{n-2}.$$

So sánh hệ số hai vế, ta được

$$\begin{aligned}
c_0 - 2015 &= -5b_0, \\
c_1 &= b_0 - 5b_1, \\
c_2 &= b_0 + b_1 - 5b_2, \\
c_3 &= b_1 + b_2 - 5b_3, \\
&\dots, \\
c_n &= b_{n-2}.
\end{aligned}$$

Từ điều kiện $$0 \le c_0 \le 4$$, ta suy ra được ngay $$c_0 = 0$$ và $$b_0 = 403$$. Tiếp tục sang dòng thứ hai, ta tìm được $$c_1 = 3$$ và $$b_1 = 80$$. Nói chung dãy $$(c_i, b_i)$$ được xác định một cách duy nhất theo công thức $$c_i = (b_{i-2} + b_{i-1}) \bmod 5$$ và $$b_i = \frac{b_{i-2} + b_{i-1} - c_i}{5}$$.

Sử dụng công thức này, ta lần lượt tính được:

| $$i$$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $$c_i$$ | 0 | 3 | 3 | 1 | 1 | 1 | 3 | 4 | 0 | 0 | 3 | 1 |
| $$b_i$$ | 403 | 80 | 96 | 35 | 26 | 12 | 7 | 3 | 2 | 1 | 0 | 0 |

Từ đó tìm được bộ có giá nhỏ nhất là $$(0, 3, 3, 1, 1, 1, 3, 4, 0, 0, 3, 1)$$, và giá nhỏ nhất là $$20$$. Vậy giá trị nhỏ nhất của $$c_0 + c_1 + \dots + c_n$$ là $$20$$, đạt được ở bộ $$(0, 3, 3, 1, 1, 1, 3, 4, 0, 0, 3, 1)$$.

### Bình luận

Ý tưởng quy nạp trong cách giải 1 của phần a) là khá tự nhiên. Và sự kiện $$P(x)$$ chia hết cho $$Q(x)$$ mà ta dùng trong cách giải 2 không phải là một điều gì đặc biệt. Ta có hai tính chất đơn giản nhưng quan trọng sau:

**Tính chất 1.** *Nếu $$P(x)$$ và $$Q(x)$$ là các đa thức với hệ số nguyên, ngoài ra $$Q(x)$$ đơn khởi, tức là có hệ số cao nhất bằng $$1$$ thì tồn tại duy nhất các đa thức với hệ số nguyên $$S(x)$$ và $$R(x)$$ sao cho*

1. $$P(x) = Q(x) \cdot S(x) + R(x)$$;
2. $$\deg R(x) < \deg Q(x)$$.

**Tính chất 2.** *Cho $$P(x), Q(x)$$ là các đa thức với hệ số nguyên, trong đó $$Q(x)$$ bất khả quy, cùng nhận số thực $$\alpha$$ làm nghiệm. Khi đó, $$P(x)$$ chia hết cho $$Q(x)$$.*

Trong phần b), ta đã dùng phương pháp tìm tính chất của bộ số tối ưu, sau đó dùng tính chất này để xây dựng bộ số tối ưu đó. Lời giải phần b) liên hệ chặt chẽ đến cả hai cách giải ở phần a). Đây là một bài toán khá thú vị vì nó liên hệ được nhiều vấn đề trong cùng một bài toán: đa thức, số nguyên, hệ đếm cơ số, chia hết, thuật toán.

### Một số bài toán liên quan

1. *(Nga 2014)* Kho bạc nhà nước của nước Cộng hòa toán học chọn một số $$\alpha > 2$$ và sản xuất các đồng xu có mệnh giá $$1$$ rúp và $$\alpha^k$$ rúp với mọi $$k$$ nguyên dương. Người ta nhận thấy rằng mọi mệnh giá (trừ mệnh giá $$1$$) đều vô tỷ. Có thể xảy ra tình huống là mọi số nguyên dương $$n$$, ta đều có thể chọn ra một số đồng xu có tổng bằng $$n$$ và mỗi một mệnh giá được chọn không quá $$6$$ lần?
2. *(IMO 1976)* Tổng của một số số nguyên dương bằng $$1976$$. Hỏi tích của chúng lớn nhất bằng bao nhiêu?

---

## Bài toán 3

Một số nguyên dương $$k$$ có tính chất $$T(m)$$ nếu như với mọi số nguyên dương $$a$$, tồn tại số nguyên dương $$n$$ sao cho

$$1^k + 2^k + 3^k + \dots + n^k \equiv a \pmod{m}.$$

a) Tìm tất cả các số nguyên dương $$k$$ có tính chất $$T(20)$$.

b) Tìm số nguyên dương $$k$$ nhỏ nhất có tính chất $$T(20^{15})$$.

### Lời giải

**a)** Đặt $$S_k(n) = 1^k + 2^k + \dots + n^k$$ thì theo các công thức quen thuộc, ta có

$$S_1(n) = \frac{n(n+1)}{2}, \quad S_2(n) = \frac{n(n+1)(2n+1)}{6}, \quad S_3(n) = \frac{n^2(n+1)^2}{4}$$

và

$$S_4(n) = \frac{n(n+1)(2n+1)(3n^2+3n-1)}{30} = \frac{6n^5 + 15n^4 + 10n^3 - n}{30}.$$

Sử dụng tính chất $$n^{k+4} - n^k \equiv 0 \pmod{20}$$ với mọi $$k > 1$$ ta suy ra

$$k > 1 \text{ thỏa mãn tính chất } T(20) \text{ khi và chỉ khi } k + 4 \text{ thỏa mãn tính chất } T(20). \qquad (*)$$

Để có tính chất $$T(20)$$, trước hết ta phải có tính chất $$T(5)$$. Lập bảng mô-đun $$5$$ như sau:

| $$N$$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $$S_1(n)$$ | 1 | 3 | 1 | 0 | 0 | 1 | 3 | 1 | 0 |
| $$S_2(n)$$ | 1 | 0 | 4 | 0 | 0 | 1 | 0 | 4 | 0 |
| $$S_3(n)$$ | 1 | 4 | 1 | 0 | 0 | 1 | 4 | 1 | 0 |

Ta thấy $$k = 1, 2, 3$$ không thỏa mãn. Vì $$n^5 \equiv n \pmod{5}$$ nên $$k = 5$$ cũng không thỏa mãn. Vậy tất cả các số không là bội của $$4$$ đều không thỏa mãn tính chất $$T(20)$$.

Ta chứng minh $$k = 4$$ thỏa mãn tính chất $$T(20)$$, từ đó, sử dụng $$(*)$$ suy ra mọi bội số của $$4$$ đều thỏa mãn tính chất $$T(20)$$. Ta thấy bảng đồng dư mô-đun $$20$$ của $$n^4$$ là:

| $$N$$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $$n^4$$ | 1 | 16 | 1 | 16 | 5 | 16 | 1 | 16 | 1 | 0 | 1 |

Suy ra bảng đồng dư mô-đun $$20$$ của $$S_4(n)$$ là:

| $$N$$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $$S_4(n)$$ | 1 | 17 | 18 | 14 | 19 | 15 | 16 | 12 | 13 | 13 | 14 |

| $$N$$ | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $$S_4(n)$$ | 10 | 11 | 7 | 12 | 8 | 9 | 5 | 6 | 6 | 7 | 3 |

| $$N$$ | 23 | 24 | 25 | 26 | 27 |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $$S_4(n)$$ | 4 | 0 | 5 | 1 | 2 |

Như vậy tất cả các số dư đều xuất hiện. Vậy tất cả các số thỏa mãn điều kiện $$T(20)$$ là các bội số của $$4$$.

**b)** Theo kết quả câu a) thì $$k = 1, 2, 3$$ không thỏa mãn điều kiện $$T(20^{15})$$. Ta chứng minh rằng $$k = 4$$ thỏa mãn điều kiện $$T(20^m)$$ với mọi $$m$$. Từ đó suy ra $$k = 4$$ là giá trị nhỏ nhất cần tìm.

Để chứng minh điều này, ta chứng minh với mọi $$a$$ nguyên, tồn tại $$n$$ sao cho $$6n^5 + 15n^4 + 10n^3 - n \equiv 30a \pmod{30 \cdot 20^m}$$.

Ta lần lượt chứng minh rằng với mọi $$a$$ nguyên:

1. Tồn tại $$n$$ sao cho $$6n^5 + 15n^4 + 10n^3 - n \equiv 30a \pmod{3}$$, giả sử là $$n_1$$.
2. Tồn tại $$n$$ sao cho $$6n^5 + 15n^4 + 10n^3 - n \equiv 30a \pmod{2^{2m+1}}$$, giả sử là $$n_2$$.
3. Tồn tại $$n$$ sao cho $$6n^5 + 15n^4 + 10n^3 - n \equiv 30a \pmod{5^{m+1}}$$, giả sử là $$n_3$$.

Khi đó, theo định lý Trung hoa về số dư, tồn tại $$n$$ sao cho

$$n \equiv n_1 \pmod{3}, \quad n \equiv n_2 \pmod{2^{2m+1}}, \quad n \equiv n_3 \pmod{5^{m+1}}$$

và khi đó với $$n$$ này thì $$6n^5 + 15n^4 + 10n^3 - n \equiv 30a \pmod{30 \cdot 20^m}$$ và ta có điều phải chứng minh.

Mệnh đề 1) ở trên là hiển nhiên, ta có thể chọn $$n = 0$$.

Để chứng minh 2), ta chứng minh quy nạp theo $$m$$ rằng với mọi $$a$$ nguyên và với mọi $$m$$ nguyên dương, tồn tại $$n$$ sao cho

$$6n^5 + 15n^4 + 10n^3 - n \equiv 30a \pmod{2^m}.$$

Với $$m = 1$$ điều này đúng, ta có thể chọn $$n = 0$$. Giả sử tồn tại $$n$$ sao cho $$6n^5 + 15n^4 + 10n^3 - n \equiv 30a \pmod{2^m}$$. Ta chứng minh tồn tại $$N$$ sao cho $$6N^5 + 15N^4 + 10N^3 - N \equiv 30a \pmod{2^{m+1}}$$. Đặt:

$$6n^5 + 15n^4 + 10n^3 - n = 30a + u \cdot 2^m$$

và chọn $$N = n + v \cdot 2^m$$. Khi đó, ta có

$$\begin{aligned}
6N^5 + 15N^4 + 10N^3 - N &\equiv 6n^5 + 15n^4 + 10n^3 - n - v \cdot 2^m \\
&= 30a + (u - v) \cdot 2^m \pmod{2^{m+1}}.
\end{aligned}$$

Như vậy chỉ cần chọn $$v = u$$ là ta có $$N$$ cần tìm.

Mệnh đề 3) được chứng minh bằng cách hoàn toàn tương tự.

Ta đã hoàn tất việc chứng minh $$k = 4$$ thỏa mãn điều kiện $$T(20^m)$$ với mọi $$m \in \mathbb{N}^*$$. Vậy $$k = 4$$ là giá trị nhỏ nhất cần tìm.

### Bình luận

1. Các hệ số của đa thức $$6n^5 + 15n^4 + 10n^3 - n$$ đóng vai trò khá quan trọng trong bước chuyển từ $$m$$ lên $$m + 1$$, chẳng hạn khi từ mô-đun $$2^m$$ lên mô-đun $$2^{m+1}$$, các hệ số $$6$$ và $$10$$ là chẵn nên mới có các đồng dư:

   $$6N^5 \equiv 6n^5 \pmod{2^{m+1}}, \quad 10N^3 \equiv 10n^3 \pmod{2^{m+1}}.$$

   Với đồng dư thức $$15N^4 \equiv 15n^4 \pmod{2^{m+1}}$$ ta dùng đến nhị thức Newton. Tương tự cho trường hợp từ mô-đun $$5^m$$ lên $$5^{m+1}$$, các hệ số $$15$$ và $$10$$ chia hết cho $$5$$, còn với hệ thức

   $$6N^5 \equiv 6n^5 \pmod{5^{m+1}},$$

   ta dùng đến khai triển nhị thức Newton.
2. Việc sử dụng nâng lũy thừa và định lý Trung hoa về số dư là những kỹ thuật rất cơ bản trong số học mô-đu-la. Vì thế bài toán này chỉ khó đối với các bạn chưa quen với các kỹ thuật này, ngược lại đó là một bài tập khá đơn giản. Đây cũng là điểm yếu của bài toán. Trong thực tế chấm thi, số học sinh làm đúng phần b) rất ít.

### Một số bài toán liên quan

1. *(VMO 1997)* Chứng minh rằng với mọi số nguyên dương $$n$$, tồn tại số nguyên dương $$k$$ sao cho $$19^k + 97$$ chia hết cho $$2^n$$.
2. *(Saudi Arabia TST 2015)* Cho $$n$$ và $$k$$ là các số nguyên dương. Chứng minh rằng nếu $$n$$ nguyên tố cùng nhau với $$30$$ thì tồn tại các số nguyên $$a$$ và $$b$$, mỗi số đều nguyên tố cùng nhau với $$n$$, sao cho $$a^2 - b^2 + k$$ chia hết cho $$n$$.

---

## Bài toán 4

Có $$100$$ sinh viên tham dự một cuộc thi vấn đáp. Ban giám khảo gồm $$25$$ thành viên. Mỗi sinh viên được hỏi thi bởi một giám khảo. Biết rằng mỗi sinh viên thích ít nhất $$10$$ giám khảo trong số các thành viên trên.

a) Chứng minh rằng có thể chọn ra $$7$$ giám khảo mà mỗi thí sinh đều thích ít nhất $$1$$ trong $$7$$ người đó.

b) Chứng minh rằng có thể sắp xếp lịch thi sao cho mỗi thí sinh được đúng $$1$$ giám khảo mình thích hỏi và mỗi giám khảo hỏi không quá $$10$$ thí sinh.

### Lời giải

**a) Cách 1.** Gọi $$A_1$$ là giám khảo được nhiều sinh viên thích nhất và $$a_1$$ là số sinh viên thích $$A_1$$. Khi đó, do mỗi sinh viên thích ít nhất $$10$$ giám khảo, ta có

$$a_1 \ge \frac{100 \cdot 10}{25} = 40.$$

Ta chọn giám khảo $$A_1$$ và loại đi tất cả các sinh viên thích $$A_1$$, còn lại $$100 - a_1$$ sinh viên. Ta lại xét $$A_2$$ là giám khảo được nhiều trong các sinh viên còn lại thích nhất và gọi $$a_2$$ là số sinh viên trong số sinh viên còn lại thích $$A_2$$. Ta cũng có

$$a_2 \ge \frac{(100 - a_1) \cdot 10}{24}.$$

Ta có lúc này

$$a_1 + a_2 \ge a_1 + \frac{(100 - a_1) \cdot 10}{24} = \frac{14a_1 + 1000}{24} \ge \frac{14 \cdot 40 + 1000}{24} = 65.$$

Ta chọn giám khảo $$A_2$$ và loại đi tất cả các sinh viên thích $$A_2$$, còn lại $$100 - a_1 - a_2$$ sinh viên.

Tiếp theo, ta xét $$A_3$$ là giám khảo được nhiều trong các sinh viên còn lại thích nhất và gọi $$a_3$$ là số sinh viên trong số sinh viên còn lại thích $$A_3$$. Ta có

$$a_3 \ge \frac{(100 - a_1 - a_2) \cdot 10}{23}.$$

Ta có lúc này:

$$a_1 + a_2 + a_3 \ge a_1 + a_2 + \frac{(100 - a_1 - a_2) \cdot 10}{23} = \frac{13(a_1 + a_2) + 1000}{23} \ge \frac{13 \cdot 65 + 1000}{23} = 80{,}22.$$

Suy ra $$a_1 + a_2 + a_3 \ge 81$$. Hoàn toàn tương tự như vậy ta có

$$a_1 + a_2 + a_3 + a_4 \ge a_1 + a_2 + a_3 + \frac{(100 - a_1 - a_2 - a_3) \cdot 10}{22} = \frac{12(a_1 + a_2 + a_3) + 1000}{22} \ge \frac{12 \cdot 81 + 1000}{22} = 89{,}63.$$

Suy ra $$a_1 + a_2 + a_3 + a_4 \ge 90$$. Tiếp tục như vậy, ta có $$a_1 + \dots + a_5 \ge 95$$, $$a_1 + \dots + a_6 \ge 98$$ và $$a_1 + a_2 + \dots + a_7 \ge 100$$.

**Cách 2.** Cũng như cách 1, ta gọi $$A_1$$ là giám khảo được nhiều sinh viên thích nhất và $$a_1$$ là số sinh viên thích $$A_1$$. Khi đó, do mỗi sinh viên thích ít nhất $$10$$ giám khảo, ta có

$$a_1 \ge \frac{100 \cdot 10}{25} = 40.$$

Ta chọn giám khảo $$A_1$$ và loại đi tất cả các sinh viên thích $$A_1$$, còn lại tối đa $$60$$ sinh viên. Nếu số sinh viên không phải là $$60$$, ta sẽ bổ sung thêm một số sinh viên “ảo” cho đủ $$60$$. Các sinh viên ảo này thích tất cả các giám khảo. Rõ ràng nếu ta chọn được $$7$$ giám khảo cho các sinh viên kể cả các sinh viên ảo thì cũng là $$7$$ giám khảo phù hợp cho $$100$$ sinh viên ban đầu. Bổ sung như thế, ta có $$60$$ sinh viên, mỗi sinh viên thích ít nhất $$10$$ giám khảo. Ta gọi $$A_2$$ là giám khảo được nhiều sinh viên trong số $$60$$ sinh viên này (cả thật lẫn ảo, nếu có) thích và $$a_2$$ là số sinh viên thích giám khảo $$A_2$$, ta có

$$a_2 \ge \frac{60 \cdot 10}{24} = 25.$$

Ta lại chọn giám khảo $$A_2$$ và loại đi tất cả các sinh viên thích $$A_2$$. Số sinh viên còn lại tối đa là $$60 - 25 = 35$$. Ta lại bổ sung một số sinh viên ảo nếu số sinh viên nhỏ hơn $$35$$, và tiếp tục gọi $$A_3, a_3$$ có định nghĩa tương tự như trên. Ta có

$$a_3 \ge \frac{35 \cdot 10}{23} = 15{,}21.$$

Suy ra $$a_3 \ge 16$$. Ta lại chọn $$A_3$$ và loại đi tất cả các sinh viên thích $$A_3$$. Số sinh viên còn lại không quá $$35 - 16 = 19$$. Cứ tiếp tục như vậy ta được:

- $$a_4 \ge 9$$, số sinh viên còn lại sau khi chọn $$A_4$$ và loại đi tất cả các sinh viên thích $$A_4$$ không quá $$10$$.
- $$a_5 \ge 5$$, số sinh viên còn lại sau khi chọn $$A_5$$ và loại đi tất cả các sinh viên thích $$A_5$$ không quá $$4$$.
- $$a_6 \ge 2$$, số sinh viên còn lại sau khi chọn $$A_6$$ và loại đi tất cả các sinh viên thích $$A_6$$ không quá $$2$$.
- $$a_7 \ge 2$$, số sinh viên còn lại sau khi chọn $$A_7$$ và loại đi tất cả các sinh viên thích $$A_7$$ không quá $$0$$.

Vậy sau khi chọn $$7$$ giám khảo $$A_1, A_2, \dots, A_7$$ thì không còn sinh viên nào, tức là mỗi sinh viên đều thích $$1$$ trong $$7$$ giám khảo đã chọn (đpcm).

**b)** Ta cứ sắp xếp lịch thi cho các thí sinh sao cho mỗi giám khảo hỏi thi không quá $$10$$ thí sinh, đến khi không thể thực hiện được nữa thì dừng lại. Giả sử còn một thí sinh $$A$$ chưa được thi. Vì $$A$$ thích ít nhất $$10$$ giám khảo nên ta xét $$10$$ trong số giám khảo mà $$A$$ thích. Theo giả sử thì ta không thể cho $$A$$ thi nữa do đó các giám khảo đều đã đủ “quota”, tức là đã hỏi đủ $$10$$ thí sinh. Vì mỗi thí sinh chỉ được hỏi bởi một giám khảo nên số thí sinh đã được hỏi thi là $$10 \times 10 = 100$$, mâu thuẫn. Vậy không còn thí sinh nào không được hỏi thi và ta có điều phải chứng minh.

### Bình luận

1. Câu a) bài toán này có thể mô hình hóa dưới dạng bài toán tập hợp: Có $$100$$ tập con $$A_1, A_2, \dots, A_{100}$$ của tập hợp $$X = \{1, 2, \dots, 25\}$$, $$\lvert A_i \rvert \ge 10$$. Khi đó tồn tại $$Y \subset X, \lvert Y \rvert = 7$$ sao cho $$A_i \cap Y \ne \emptyset$$ với mọi $$i = 1, 2, \dots, 100$$. Với mô hình này, ta có thể chuyển sang mô hình ma trận thuộc. Chẳng hạn, ta có thể đi theo hướng chứng minh phản chứng và đếm số bộ $$7$$ số $$0$$ trong ma trận thuộc: Giả sử ngược lại, không tồn tại $$Y$$ thỏa mãn yêu cầu đề bài. Khi đó với mọi $$7$$ cột ta luôn tìm được ít nhất một dòng mà giao của dòng đó với $$7$$ cột là các số $$0$$. Suy ra số bộ $$7$$ số $$0$$ trên dòng ít nhất là $$C_{25}^7$$. Mặt khác, trên mỗi dòng có nhiều nhất $$15$$ số $$0$$ nên số bộ $$7$$ số $$0$$ trên dòng nhiều nhất là $$100 C_{15}^7$$. Nếu ta có được $$C_{25}^7 > 100 C_{15}^7$$ thì sẽ suy ra mâu thuẫn. Đáng tiếc (!) là ở đây thì ta lại có $$C_{25}^7 < 100 C_{15}^7$$ nên cách này không khả thi. Thú vị là chỉ cần giảm số giám khảo từ $$25$$ xuống $$24$$ thì quả thật $$C_{24}^7 > 100 C_{14}^7$$ và cách giải này trót lọt. Ngược lại, nếu thay $$25$$ bằng $$26$$ thì quy trình giải trên đây sẽ cho số giám khảo cần thiết là $$8$$. Như vậy số $$25$$ được chọn khá có chủ ý.
2. Với các chú ý ở trên, có hai câu hỏi được đặt ra là:
   1. Nếu cố định các thông số $$100$$ (số sinh viên), $$25$$ (số giám khảo), $$10$$ (số giám khảo tối thiểu mà một sinh viên thích) thì có thể thay $$7$$ bằng $$6$$ được không?
   2. Nếu cố định các thông số $$100$$ (số sinh viên), $$10$$ (số giám khảo tối thiểu mà một sinh viên thích) và $$7$$ (số giám khảo cần chọn) thì có thể thay $$25$$ bằng $$26$$ được không? Và có thể thay bằng số lớn nhất là bao nhiêu?
3. Cách giải câu b) trình bày ở trên cho thấy kết quả câu b) khá tầm thường và như vậy bài 4 thực sự là bài dễ nhất của kỳ thi. Xét tổng thể trong bối cảnh ngày thi thứ hai thì điều này là hợp lý. Tuy nhiên, kết quả bài làm của thí sinh ở bài 4 một lần nữa cho thấy tổ hợp vẫn là yếu điểm then chốt của học sinh Việt Nam.

### Một số bài toán liên quan

1. *(IMC 2002)* $$200$$ sinh viên tham dự một cuộc thi toán. Họ phải giải $$6$$ bài toán. Biết rằng mỗi bài toán được giải đúng bởi ít nhất $$120$$ sinh viên. Chứng minh rằng tồn tại hai sinh viên mà hợp lại giải đúng cả $$6$$ bài toán.
2. *(Putnam)* Cho tập hữu hạn $$X$$ có $$\lvert X \rvert > 10$$. $$A_1, A_2, \dots, A_{1066}$$ là các tập con của $$X$$ sao cho $$\lvert A_i \rvert > \frac{\lvert X \rvert}{2}$$ với mọi $$i = 1, 2, \dots, 1066$$. Chứng minh rằng tồn tại tập con $$A$$ gồm $$10$$ phần tử của $$X$$ sao cho $$\lvert A \cap A_i \rvert \ge 1$$ với mọi $$i = 1, 2, \dots, 1066$$.
3. *(Nga 1993)* Mỗi một cư dân thành phố $$N$$ quen với ít nhất $$30\%$$ cư dân của thành phố. Một người dân sẽ đi bầu cử nếu như người quen của người đó tranh cử. Chứng minh rằng có thể tổ chức bầu cử thị trưởng thành phố gồm hai ứng cử viên, sao cho có ít nhất một nửa cư dân đi bầu.

---

## Bài toán 6

Tìm số nguyên dương $$n$$ nhỏ nhất sao cho tồn tại $$n$$ số thực $$a_1, a_2, \dots, a_n$$ thỏa mãn điều kiện:

$$a_1 + a_2 + \dots + a_n > 0, \quad a_1^3 + a_2^3 + \dots + a_n^3 < 0, \quad a_1^5 + a_2^5 + \dots + a_n^5 > 0.$$

### Lời giải

Ta chứng minh $$n = 5$$ là giá trị $$n$$ nhỏ nhất thỏa mãn điều kiện đề bài. Ta nhận xét rằng nếu tồn tại $$n$$ số thực thỏa mãn điều kiện đề bài thì với mọi $$m > n$$ cũng tồn tại $$m$$ số thực thỏa mãn điều kiện đề bài (chỉ cần bổ sung thêm $$m - n$$ số $$0$$). Vì vậy, để chứng minh $$n = 5$$ là giá trị nhỏ nhất thỏa mãn điều kiện đề bài, ta chỉ cần chứng minh:

1. Không tồn tại $$4$$ số thực $$a_1, a_2, a_3, a_4$$ sao cho

   $$a_1 + a_2 + a_3 + a_4 > 0, \quad a_1^3 + a_2^3 + a_3^3 + a_4^3 < 0, \quad a_1^5 + a_2^5 + a_3^5 + a_4^5 > 0.$$

2. Tồn tại $$5$$ số thực $$a_1, a_2, a_3, a_4, a_5$$ sao cho

   $$a_1 + a_2 + \dots + a_5 > 0, \quad a_1^3 + a_2^3 + \dots + a_5^3 < 0, \quad a_1^5 + a_2^5 + \dots + a_5^5 > 0.$$

Ta lần lượt chứng minh 1) và 2). Để chứng minh 1), ta giả sử ngược lại rằng tồn tại $$4$$ số thực $$a_1, a_2, a_3, a_4$$ thỏa mãn

$$a_1 + a_2 + a_3 + a_4 > 0, \quad a_1^3 + a_2^3 + a_3^3 + a_4^3 < 0, \quad a_1^5 + a_2^5 + a_3^5 + a_4^5 > 0.$$

Khi đó trong các số $$a_1, a_2, a_3, a_4$$ có ít nhất một số dương và ít nhất một số âm.

**Trường hợp 1:** Có $$1$$ số dương, $$3$$ số không dương. Không mất tính tổng quát, giả sử $$a_1 > 0 \ge a_2, a_3, a_4$$. Đặt $$b_i = -a_i$$ thì ta có $$a_1 > b_2 + b_3 + b_4$$ suy ra

$$a_1^3 > (b_2 + b_3 + b_4)^3 \ge b_2^3 + b_3^3 + b_4^3 = -(a_2^3 + a_3^3 + a_4^3).$$

Mâu thuẫn.

**Trường hợp 2:** Có $$3$$ số không âm, $$1$$ số âm: $$a_1, a_2, a_3 > 0 > a_4$$. Đặt $$b_4 = -a_4$$. Ta có

$$a_1 + a_2 + a_3 > b_4, \quad a_1^3 + a_2^3 + a_3^3 < b_4^3, \quad a_1^5 + a_2^5 + a_3^5 > b_4^5.$$

Từ bất đẳng thức thứ hai suy ra $$a_1, a_2, a_3 < b_4$$ và

$$a_1^5 + a_2^5 + a_3^5 < a_1^3 b_4^2 + a_2^3 b_4^2 + a_3^3 b_4^2 = (a_1^3 + a_2^3 + a_3^3) b_4^2 < b_4^5.$$

Mâu thuẫn.

**Trường hợp 3:** Có $$2$$ số dương, $$2$$ số âm. Gọi hai số dương là $$a, b$$, hai số âm là $$-c, -d$$ thì ta có $$a, b, c, d > 0$$ và

$$a + b > c + d, \quad a^3 + b^3 < c^3 + d^3, \quad a^5 + b^5 > c^5 + d^5.$$

Ta chứng minh điều này sẽ dẫn đến mâu thuẫn. Không mất tính tổng quát, giả sử $$a \ge b$$ và $$c \ge d$$. Thật vậy, do

$$a^3 + b^3 = (a+b)(a^2 - ab + b^2) < (c+d)(c^2 - cd + d^2)$$

và $$a + b > c + d$$ nên $$c^2 - cd + d^2 > a^2 - ab + b^2$$, suy ra

$$(c+d)^2 + 3(c-d)^2 > (a+b)^2 + 3(a-b)^2,$$

suy ra $$c - d > a - b$$. Nếu $$c \le a$$ thì từ đây sẽ suy ra $$b - d > a - c \ge 0$$, suy ra $$b > d$$. Từ đó $$a^3 + b^3 > c^3 + d^3$$, mâu thuẫn. Vậy $$c > a$$. Và như vậy ta có $$c > a \ge b > d$$.

Đến đây ta có một số hướng giải khác nhau như sau:

**Cách 1.** Đặt $$C = \frac{c}{d}$$, $$A = \frac{a}{d}$$, $$B = \frac{b}{d}$$ thì $$C > A, B$$. Xét hàm số

$$f(x) = C^x + 1 - A^x - B^x$$

thì theo điều kiện ta có $$f(1) < 0, f(3) > 0, f(5) < 0$$. Ngoài ra, do $$C > A, B$$ nên $$f(+\infty) = +\infty$$. Theo định lý về tính chất hàm liên tục, phương trình $$f(x) = 0$$ có ít nhất $$3$$ nghiệm. Áp dụng định lý Rolle, suy ra phương trình $$f'(x) = 0$$ có ít nhất hai nghiệm. $$(*)$$

Nhưng ta lại có

$$f'(x) = C^x \ln C - A^x \ln A - B^x \ln B = C^x \left[ \ln C - \left(\frac{A}{C}\right)^x \ln A - \left(\frac{B}{C}\right)^x \ln B \right].$$

Hàm trong ngoặc là hàm liên tục và đồng biến trên $$\mathbb{R}^+$$ nên chỉ có nhiều nhất $$1$$ nghiệm, suy ra $$f'(x)$$ có nhiều nhất $$1$$ nghiệm, mâu thuẫn với $$(*)$$.

**Cách 2.** Ta có $$b \le \left(\frac{c^3 + d^3}{2}\right)^{1/3}$$ và $$a < (c^3 + d^3 - b^3)^{1/3}$$. Do đó:

$$(c^3 + d^3 - b^3)^{5/3} + b^5 > c^5 + d^5. \qquad (**)$$

Xét hàm số $$f(x) = (c^3 + d^3 - x^3)^{5/3} + x^5$$ trên $$\left[d, \left(\frac{c^3 + d^3}{2}\right)^{1/3}\right]$$. Ta có

$$f'(x) = \frac{5}{3}(c^3 + d^3 - x^3)^{2/3}(-3x^2) + 5x^4 = 5x^2\left[x^2 - (c^3 + d^3 - x^3)^{2/3}\right] \le 0$$

do $$x \le \left(\frac{c^3 + d^3}{2}\right)^{1/3}$$. Vì vậy $$f$$ là hàm nghịch biến và ta có

$$f(x) \le f(d) = c^5 + d^5.$$

Do đó $$(**)$$ không thể xảy ra. Mâu thuẫn.

Cuối cùng, để hoàn tất phép chứng minh, ta sẽ chứng minh tồn tại $$5$$ số thực $$a_1, a_2, \dots, a_5$$ sao cho $$a_1 + a_2 + \dots + a_5 > 0$$, $$a_1^3 + a_2^3 + \dots + a_5^3 < 0$$ và $$a_1^5 + a_2^5 + \dots + a_5^5 > 0$$.

Ta sẽ chỉ ra $$5$$ số dương $$a, b, c, d, e$$ sao cho $$a + b + c > d + e$$, $$a^3 + b^3 + c^3 < d^3 + e^3$$, $$a^5 + b^5 + c^5 > d^5 + e^5$$. Đầu tiên ta chọn $$a = 2x, b = c = 1, d = e = x + 1$$ thì $$a + b + c = d + e$$. Ta sẽ chọn $$x$$ sao cho $$(2x)^3 + 2 < 2(x + 1)^3$$ và $$(2x)^5 + 2 > 2(x + 1)^5$$. Giải các bất phương trình này, ta có thể chọn $$x = 1{,}5$$. Sau đó điều chỉnh $$d, e$$ một chút, ta có thể chọn $$a = 3, b = c = 1, d = e = 2{,}45$$.

Bài toán được giải quyết hoàn toàn.

### Bình luận

1. Bài toán này khá thú vị về cách đặt vấn đề, khá mới mẻ cho dù hiện nay bất đẳng thức được nghiên cứu một cách khá rầm rộ và có nhiều công cụ mạnh được trang bị cho học sinh. Để giải được bài này, học sinh cần áp dụng một chút tư duy tổ hợp (trong việc phân trường hợp), phép chứng minh phản chứng và những biến đổi đại số (hoặc giải tích) khá tinh tế. Việc xây dựng ví dụ cũng đòi hỏi khả năng dự đoán và khoanh vùng.
2. Tuy nhiên đây là một bài toán hơi nặng về kỹ thuật, không thật phù hợp cho một bài toán olympic, khi thí sinh phải làm bài trong điều kiện thời gian hạn chế và không được sử dụng các công cụ trợ giúp.
3. Trong quá trình đi tìm ví dụ cho trường hợp $$n = 5$$, một cách tự nhiên ta phát hiện ra bài toán sau: Nếu $$a, b, c, d, e$$ là các số thực dương sao cho $$a + b + c = d + e$$, $$a^5 + b^5 + c^5 = d^5 + e^5$$ thì $$a^3 + b^3 + c^3 < d^3 + e^3$$.
4. Một cách tự nhiên, ta có thể đặt câu hỏi tổng quát: Tìm số $$n$$ nhỏ nhất sao cho tồn tại $$n$$ số thực $$a_1, a_2, \dots, a_n$$ có tổng các luỹ thừa bậc $$4k + 1$$ dương ($$k = 0, 1, \dots, m$$) và tổng các lũy thừa bậc $$4k - 1$$ âm ($$k = 1, 2, \dots, m$$). Lời giải cho bài toán tổng quát có lẽ là rất khó. Ngay cả trường hợp $$m = 2$$ đã là khó.
5. Một câu hỏi khác cũng xuất phát từ lời giải bài toán trên: Cho $$a_1, a_2, \dots, a_m; b_1, b_2, \dots, b_n$$ là $$m + n$$ số thực dương. Hỏi phương trình $$\sum_{i=1}^m a_i^x = \sum_{i=1}^n b_i^x$$ có nhiều nhất bao nhiêu nghiệm thực?

### Một số bài toán liên quan

1. *(Ucraina 2014, lớp 9)* Tìm tất cả các số nguyên dương $$n$$ sao cho tồn tại $$n$$ số thực thỏa mãn điều kiện $$a_1 + \dots + a_n > 0$$ và $$a_1^3 + \dots + a_n^3 < 0$$.  
   *(Bài này khá đơn giản: Với $$n = 1, 2$$ rõ ràng không thỏa mãn, còn với $$n = 3$$ thì chọn $$a_1 = a_2 = \frac{2}{3}, a_3 = -1$$.)*
2. *(IMC 2006)* Cho $$a, b, c, d, e$$ là các số thực dương sao cho $$a^2 + b^2 + c^2 = d^2 + e^2$$, $$a^4 + b^4 + c^4 = d^4 + e^4$$. Hãy so sánh các số $$a^3 + b^3 + c^3$$ và $$d^3 + e^3$$.
3. *(Tournament of the Towns, 2006)* Các số thực dương $$x_1, \dots, x_k$$ thỏa mãn điều kiện

   $$x_1^2 + \dots + x_k^2 < \frac{x_1 + \dots + x_k}{2}, \quad x_1 + \dots + x_k < \frac{x_1^3 + \dots + x_k^3}{2}.$$

   a) Chứng minh rằng $$k > 50$$.  
   b) Tìm ví dụ một bộ như vậy với một giá trị $$k$$ nào đó.  
   c) Tìm giá trị nhỏ nhất của $$k$$ để tồn tại $$1$$ ví dụ như vậy.
