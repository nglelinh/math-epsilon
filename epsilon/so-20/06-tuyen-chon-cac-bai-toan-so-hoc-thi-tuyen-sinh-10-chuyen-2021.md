---
layout: epsilon_article
issue_slug: "so-20"
slug: "06-tuyen-chon-cac-bai-toan-so-hoc-thi-tuyen-sinh-10-chuyen-2021"
section: "Toán học phổ thông"
title: "Tuyển chọn các bài toán số học thi tuyển sinh 10 Chuyên 2021"
author: "Lê Phúc Lữ, Nguyễn Nam, Đào Trọng Toàn"
pages: "21–38"
year: 2021
lang: vi
permalink: /epsilon/so-20/tuyen-chon-cac-bai-toan-so-hoc-thi-tuyen-sinh-10-chuyen-2021/
---

*Lê Phúc Lữ (ĐH Khoa học tự nhiên TPHCM)*
*Nguyễn Nam (THPT Chuyên Nguyễn Du, Đăk Lăk)*
*Đào Trọng Toàn (THPT Chuyên Bến Tre)*

## Tóm tắt

Bên dưới, nhóm tác giả có tổng hợp gần 100 bài toán Số học trong đề thi tuyển sinh THPT Chuyên của các tỉnh, khối chuyên trên cả nước. Có một số nơi mà trong đề thi không có ra dạng Toán này, nhưng có một số nơi khác thì ra khá nhiều. Nhìn một cách tổng quát, các đề thi đều tập trung vào phần phương trình nghiệm nguyên, là một khía cạnh dễ khai thác và cũng khá quen thuộc đối với học sinh THCS. Xin cám ơn các thầy cô, các bạn học sinh của group facebook "Hướng tới Olympic Toán VN" đã hỗ trợ nhóm tác giả hoàn thành tài liệu này.

## 1. Các bài toán có lời giải

**Bài toán 1 (Thái Bình).** *Giả sử $$n$$ là số tự nhiên thỏa mãn $$n(n+1)+7$$ không chia hết cho $$7$$. Chứng minh rằng $$4n^3 - 5n - 1$$ không là số chính phương.*

*Lời giải.* Theo đề bài thì $$n, n+1$$ không chia hết cho $$7$$. Ta có

$$4n^3 - 5n - 1 = (n+1)(4n^2 - 4n - 1)$$

và dễ thấy nếu $$\gcd(n+1, 4n^2 - 4n - 1) = d$$ thì có ngay $$d \mid 7$$. Nếu $$d = 1$$, ta phải có cả hai số trên là số chính phương, nhưng điều này không thể do

$$(2n-2)^2 < 4n^2 - 4n - 1 < (2n-1)^2, \; \forall n \ge 1.$$

Do đó $$d = 7$$, kéo theo $$7 \mid n+1$$, cũng vô lý. $$\square$$

**Bài toán 2 (Vũng Tàu).** *Tìm tất cả các cặp số nguyên $$(x, y)$$ thỏa mãn $$(xy - 1)^2 = x^2 + y^2$$.*

*Lời giải.* Ta viết lại

$$x^2y^2 - 2xy + 1 = x^2 + y^2 \text{ hay } (x + y + xy)(x + y - xy) = 1.$$

Từ đó ta suy ra hai thừa số cùng bằng $$1$$ hoặc cùng bằng $$-1$$. Đến đây thì giải hệ là được các giá trị $$(x, y) = (0; \pm 1), (\pm 1; 0)$$. $$\square$$

**Bài toán 3 (Tây Ninh).** *Tìm nghiệm nguyên của*

$$x^2 - 2y(x - y) = 2(x + 1).$$

*Lời giải.* Ta viết lại phương trình thành

$$2y^2 - 2xy + x^2 - 2x - 2 = 0.$$

Coi đây là phương trình theo biến $$y$$ thì ta có $$\Delta' = x^2 - 2(x^2 - 2x - 2) \ge 0$$ hay $$-1 \le x \le 5$$.

Từ đó xét các trường hợp để thu được $$(x, y) = (0; \pm 1), (4; 1), (4; 3)$$. $$\square$$

**Bài toán 4 (Hà Nam).** *Giải phương trình nghiệm nguyên*

$$x^3 + y^2 - x + 3z = 2021.$$

*Lời giải.* Chú ý rằng $$x^3 - x$$ luôn chia hết cho $$3$$, còn $$2021$$ chia $$3$$ dư $$2$$ nên $$y^2$$ chia $$3$$ dư $$2$$. Đây là điều vô lý. $$\square$$

**Bài toán 5 (Cần Thơ).** *Tìm tất cả các cặp số nguyên $$(x, y)$$ thỏa mãn*

$$x^2 + 5y^2 + 4xy + 2x + 4y - 3 = 0.$$

*Lời giải.* Phương trình đã cho viết lại thành

$$(x + 2y + 1)^2 + (y - 2)(y + 2) = 0.$$

Do đó $$(y - 2)(y + 2) \le 0$$ nên $$-2 \le y \le 2$$. Đến đây thử trực tiếp được $$y = 0, y = \pm 2$$. $$\square$$

**Bài toán 6 (Bình Phước).**
1. *Tìm nghiệm nguyên của $$(2x + y)(x - y) + 3(2x + y) - 5(x - y) = 22$$.*
2. *Cho hai số tự nhiên $$a, b$$ thỏa mãn $$2a^2 + a = 3b^2 + b$$. Chứng minh rằng $$2a + 2b + 1$$ là số chính phương.*

*Lời giải.*
1) Phương trình đã cho viết lại thành

$$(2x + y - 5)(x - y + 3) = 7.$$

Xét các trường hợp có thể xảy ra, ta tìm được $$(x, y) = (-2; 8), (-2; 2)$$.

2) Ta có

$$(a - b)(2a + 2b + 1) = b^2.$$

Đặt $$d = \gcd(a - b, 2a + 2b + 1)$$ thì $$d^2 \mid b^2$$ nên $$d \mid b$$. Suy ra $$d \mid a$$ nên kéo theo $$d \mid 2(a + b)$$, từ đó có $$d \mid 1$$ nên $$d = 1$$.

Do đó, $$a - b$$ và $$2a + 2b + 1$$ là số chính phương. $$\square$$

**Bài toán 7 (Hà Nội).**
1. *Cho $$x$$ là số thực khác $$0$$ sao cho $$x + \frac{2}{x}$$ và $$x^3$$ đều hữu tỷ. Chứng minh rằng $$x$$ hữu tỷ.*
2. *Tìm tất cả các cặp số $$(x, y)$$ nguyên sao cho $$x^2 + 5xy + 6y^2 + x + 2y - 2 = 0$$.*
3. *Chứng minh rằng với mọi $$n$$ nguyên thì $$n^2 + n + 16$$ không chia hết cho $$49$$.*

*Lời giải.*
1) Ta có

$$\left(x + \frac{2}{x}\right)^2 = x^2 + \frac{4}{x^2} + 4$$

nên $$x^2 + \frac{4}{x^2}$$ hữu tỷ, kéo theo $$x^2 + 2 + \frac{4}{x^2} \in \mathbb{Q}$$. Mặt khác, vì $$x^3 \in \mathbb{Q}$$ nên $$\frac{8}{x^3} \in \mathbb{Q}$$ và

$$x^3 - \frac{8}{x^3} = \left(x - \frac{2}{x}\right)\left(x^2 + 2 + \frac{4}{x^2}\right) \in \mathbb{Q}.$$

Từ đó có ngay $$x - \frac{2}{x} \in \mathbb{Q}$$ nên $$x$$ hữu tỷ.

2) Ta viết lại phương trình thành

$$(x + 2y)(x + 3y + 1) = 2.$$

Từ đó xét các trường hợp để có $$(x, y) = (1; 0), (-2; 0), (6; -2), (3; -2)$$.

3) Ta có

$$n^2 + n + 16 = (n + 4)(n - 3) + 28$$

nên để có $$49 \mid n^2 + n + 16$$, ta cần có $$n + 4$$ hoặc $$n - 3$$ chia hết cho $$7$$. Mà hai số này cách nhau $$7$$ đơn vị nên chúng đều phải chia hết cho $$7$$, khi đó dễ dàng có $$28$$ chia hết cho $$49$$, vô lý. $$\square$$

**Bài toán 8 (Vĩnh Phúc).**
1. *Cho các số nguyên $$x, y, z$$ thỏa mãn $$x^2 + y^2 + z^2 = 2xyz$$. Chứng minh rằng $$24 \mid xyz$$.*
2. *Tìm tất cả các bộ ba số nguyên $$(a, b, c)$$ sao cho $$(a + b + c)^2 - 2a + 2b$$ là các số chính phương.*

*Lời giải.*
1) Từ giả thiết thì $$x^2 + y^2 + z^2$$ chẵn nên trong các số $$x, y, z$$, phải có ít nhất một số chẵn, giả sử là $$x$$. Khi đó, $$4 \mid x^2$$ và $$4 \mid 2xyz$$ nên $$4 \mid y^2 + z^2$$, từ đó dễ thấy phải có $$y, z$$ đều chẵn. Ngoài ra, nếu $$x, y, z$$ đều không chia hết cho $$3$$ thì $$x^2, y^2, z^2$$ chia $$3$$ dư $$1$$ nên $$3 \mid x^2 + y^2 + z^2$$. Vì thế $$3 \mid 2xyz$$, mâu thuẫn. Do đó $$3 \mid xyz$$, kết hợp với trên thì có $$24 \mid xyz$$.

2) Đặt $$M = (a + b + c)^2 - 2a + 2b$$ thì ta có

$$(a + b + c)^2 + 2(a + b + c) + 1 > M \text{ và } (a + b + c)^2 - 2(a + b + c) + 1 < M.$$

Do đó $$M = (a + b + c)^2$$ và thay vào có ngay $$a = b$$. Vậy các bộ số nguyên cần tìm là $$a = b$$ và $$c$$ tùy ý. $$\square$$

**Bài toán 9 (Lào Cai).**
1. *Tìm tất cả các bộ số nguyên $$(x, y)$$ thỏa mãn $$x^2 - 2x + 2y^2 = 2(xy + 1)$$.*
2. *Tìm số nguyên tố $$p$$ lớn nhất sao cho tồn tại các số nguyên dương $$x, y$$ thỏa mãn*

$$x^3 + y^3 - p = 6xy - 8.$$

*Lời giải.*
1) Coi phương trình đã cho là bậc hai theo biến $$x$$, tính delta theo $$y$$ và chặn được $$1 \le y \le 3$$. Giải ra được $$(x, y) = (0; 1), (4; 1), (4; 3)$$.

2) Ta viết lại

$$(x + y + 2)(x^2 + y^2 + 4 - xy - 2x - 2y) = p.$$

Vì $$x + y + 2 > 1$$ nên cần có $$x^2 + y^2 + 4 - xy - 2x - 2y = 1$$ và $$x + y + 2 = p$$. Thế $$y = p - 2 - x$$ vào, ta được $$x^2 + (p - 2 - x)^2 + 4 - x(p - 2 - x) - 2x - 2(p - 2 - x) = 1$$ hay

$$3x^2 - 3x(p - 2) + p^2 - 6p + 11 = 0.$$

Tiếp tục tính delta, ta thu được $$4 \le p \le 8$$ nên $$p \le 7$$. Thử trực tiếp với $$p = 7$$ có $$(x, y) = (2, 3)$$ thỏa mãn. Do đó, giá trị lớn nhất cần tìm là $$7$$. $$\square$$

**Bài toán 10 (Phú Thọ).**
1. *Tìm tất cả các cặp số nguyên $$(x, y)$$ thỏa mãn $$(x^2y - xy + y)(x + y) = 3x - 1$$.*
2. *Tìm các số nguyên tố $$p, q$$ thỏa mãn đồng thời:*
   - *i. $$p^2q + p$$ chia hết cho $$p^2 + q$$.*
   - *ii. $$pq^2 + q$$ chia hết cho $$q^2 - p$$.*

*Lời giải.*
1) Viết lại đề bài thành

$$y(x^2 - x + 1)(x + y) = 3x - 1$$

nên $$x^2 - x + 1 \mid 3x - 1$$. Suy ra

$$x^2 - x + 1 \mid (3x - 1)(3x - 2) = 9x^2 - 9x + 2.$$

Do $$9x^2 - 9x + 2 = 9(x^2 - x + 1) - 7$$ nên đưa về $$x^2 - x + 1 \mid 7$$. Suy ra $$x^2 - x + 1 \in \{1, 7\}$$. Giải ra có ngay $$x = 0, x = 1$$.

2) Nếu $$p = q$$ thì ta cần có $$p^3 + p$$ chia hết cho $$p^2 + p$$ hay $$p^2 + 1$$ chia hết cho $$p + 1$$, kéo theo $$2$$ chia hết cho $$p + 1$$, vô lý. Nếu $$p, q$$ phân biệt, ta có $$\gcd(p, p^2 + q) = \gcd(q, q^2 - p) = 1$$ nên phải có

$$p^2 + q \mid pq + 1 \text{ và } q^2 - p \mid pq + 1.$$

Từ $$p^2 + q \mid pq + 1$$, ta có $$p^2 + q \le pq + 1$$ nên $$q \ge p + 1$$. Từ $$q^2 - p \mid pq + 1$$, ta có $$q^2 - p \le pq + 1$$ hay $$q(q - p) \le p + 1 \le q$$ hay $$q - p \le 1$$. Do đó ta phải có $$q = p + 1$$ nên $$(p, q) = (2; 3)$$. Thử lại các giá trị này, ta thấy thỏa mãn. $$\square$$

**Bài toán 11 (Vĩnh Long).**
1. *Chứng minh rằng tổng các bình phương của $$6$$ số nguyên liên tiếp thì không thể là số chính phương.*
2. *Tìm các nghiệm nguyên dương của phương trình $$x^2y + 2xy + y = 32x$$.*

*Lời giải.*
1) Trong $$6$$ số nguyên liên tiếp thì có $$3$$ số chẵn và $$3$$ số lẻ, mà bình phương của số chẵn thì chia hết cho $$4$$, trong khi bình phương của số lẻ thì chia $$4$$ dư $$1$$. Vì thế nên tổng các số đã cho chia $$4$$ dư $$3$$, không thể là số chính phương.

2) Ta viết lại đề bài thành

$$y(x + 1)^2 = 32x.$$

Suy ra $$(x + 1)^2 \mid 32x$$, mà $$\gcd(x, x + 1) = 1$$ nên ta có ngay $$(x + 1)^2 \mid 32$$, từ đó $$(x + 1)^2 = 4$$ hoặc $$16$$ và giải ra được $$x = 1, x = 3$$. $$\square$$

**Bài toán 12 (Đăk Lăk).**
1. *Tìm tất cả các số tự nhiên $$n, k$$ để $$n^4 + 4^{2k+1}$$ là số nguyên tố.*
2. *Tìm tất cả các số nguyên dương $$x, y$$ sao cho $$x^4 - x^2 + 2x^2y - 2xy + 2y^2 - 2y - 36 = 0$$.*

*Lời giải.*
1) Ta có hằng đẳng thức

$$x^4 + 4y^4 = (x^2 + 2y^2)^2 - 4x^2y^2 = (x^2 - 2xy + 2y^2)(x^2 + 2xy + 2y^2)$$

nên từ đề bài, nếu đặt

$$p = n^4 + 4^{2k+1} = n^4 + 4 \cdot (2^k)^4$$

thì ta phải có

$$n^2 - 2 \cdot 2^k n + 2 \cdot 4^k = 1$$

hay $$(n - 2^k)^2 + 4^k = 1$$. Từ đây dễ dàng tìm được $$k = 0$$ và $$n = 1$$. Thử lại được $$p = 5$$ thỏa mãn.

2) Ta viết lại đề bài thành

$$(x^2 + y - 1)^2 + (x - y)^2 = 37 = 1^2 + 6^2$$

nên xét trực tiếp các trường hợp, ta có ngay $$(x, y) = (2; 3)$$. $$\square$$

**Bài toán 13 (Tiền Giang).** *Cho $$m, n$$ là các số nguyên dương thỏa mãn $$m^2 + n^2 + m$$ chia hết cho $$mn$$. Chứng minh rằng $$m$$ là số chính phương.*

*Lời giải.* Theo giả thiết thì $$m^2 + n^2 + m$$ chia hết cho $$m$$ nên $$m \mid n^2$$. Đặt $$n^2 = km$$ với $$k \in \mathbb{Z}$$. Khi đó

$$m^2 + n^2 + m = m(m + k + 1)$$

nên ta đưa về $$n \mid m + k + 1$$.

Từ đây dễ thấy $$\gcd(k, m) = 1$$ nên cả $$m, k$$ phải đều là các số chính phương. $$\square$$

**Bài toán 14 (Kiên Giang).**
1. *Cho $$m, p, r$$ là các số nguyên tố thỏa mãn $$mp + 1 = r$$. Chứng minh rằng $$m^2 + r$$ hoặc $$p^2 + r$$ là số chính phương.*
2. *Tìm tất cả các số nguyên tố $$q$$ sao cho tồn tại $$n$$ nguyên dương để $$n^2 + 22q$$ là lũy thừa với số mũ nguyên dương của $$11$$.*

*Lời giải.*
1) Theo đề thì $$r > p$$ và $$r > m$$. Nếu cả $$m, p$$ đều lẻ thì kéo theo $$mp + 1$$ chẵn nên $$r$$ chẵn, vô lý. Vì thế phải có $$m$$ hoặc $$p$$ chẵn. Giả sử $$m$$ chẵn thì $$m = 2$$. Khi đó $$2p + 1 = r$$ và có

$$p^2 + r = (p + 1)^2$$

là số chính phương.

2) Ta có $$n^2 + 22q > 11$$ nên cần có $$n^2 + 22q = 11^k$$ với $$k \ge 2$$. Từ đó dễ có $$11 \mid n$$. Thay vào suy ra $$11^2 \mid 22q$$ nên $$q = 11$$. Chọn $$n = 33$$ thì có $$33^2 + 22 \cdot 11 = 11^3$$ thỏa mãn. Vì thế $$q = 11$$. $$\square$$

**Bài toán 15 (Đà Nẵng).** *Tìm tất cả các cặp số nguyên $$(x, y)$$ thỏa mãn $$(x^2 - y^2)^2 = 1 + 20y$$.*

*Lời giải.* Dễ thấy $$(x, y)$$ là nghiệm thì $$(-x, y)$$ cũng là nghiệm nên ta đưa về xét $$x \ge 0$$. Ngoài ra, nếu $$y < 0$$ thì $$y \le -1$$ nên $$1 + 20y < 0$$, không thỏa. Do đó, ta chỉ xét $$y \ge 0$$.

- Nếu $$(x - y)^2 = 1$$ thì ta có ngay $$(x + y)^2 = 1 + 20y$$ nên giải hệ này là xong, thu được $$(x, y) = (\pm 1; 0), (\pm 5; 4), (\pm 5; 6)$$.
- Nếu $$(x - y)^2 > 1$$ thì $$(x - y)^2 \ge 4$$ và $$1 + 20y \ge 4(x + y)^2 \ge 4y^2$$ và thu được $$0 \le y \le 5$$. Kiểm tra trực tiếp thấy không thỏa. $$\square$$

**Bài toán 16 (Bình Thuận).**
1. *Gọi $$A$$ là số tạo thành khi viết liên tục các số từ $$1$$ đến $$2021$$ thành một dãy liên tiếp, tức là*

$$A = 12345\dots 20202021.$$

*Hỏi $$A$$ có bao nhiêu chữ số và chữ số thứ $$2021$$ của $$A$$ tính từ trái là mấy?*
2. *Cho $$p, x, y$$ là các số tự nhiên thỏa mãn $$px^2 + x = (p + 1)y^2 + y$$. Chứng minh rằng $$x - y$$ là số chính phương.*
3. *Cho $$a, b$$ là các số nguyên dương mà $$a^2 - ab + \frac{3}{2}b^2$$ chia hết cho $$25$$. Chứng minh rằng $$a, b$$ cùng chia hết cho $$25$$.*

*Lời giải.*
1) Đếm số lượng chữ số của số có $$1, 2, 3, 4$$ chữ số không vượt quá $$2021$$, ta được $$A$$ có tất cả

$$9 + 180 + 2700 + 4088 = 6977$$

chữ số. Tiếp theo, vì $$9 + 180 < 2021 < 9 + 180 + 2700$$ nên chữ số cần tìm sẽ thuộc một số có $$3$$ chữ số nào đó $$\overline{abc}$$. Ta có $$\frac{1}{3}(2021 - 9 - 180) = 610\frac{2}{3}$$ nên số cần tìm là chữ số thứ hai của số có $$3$$ chữ số thứ $$611$$ (tức là số $$710$$). Vì thế, chữ số cần tìm là $$1$$.

2) Ta viết lại đề thành

$$(x - y)(p(x + y) + 1) = y^2.$$

Gọi $$d = \gcd(x - y, p(x + y) + 1)$$ thì $$d^2 \mid y^2$$ nên $$d \mid y$$. Do đó $$d \mid x$$ nên $$d \mid p(x + y)$$ và kéo theo $$d \mid 1$$ nên $$d = 1$$. Do đó, hai số $$x - y$$ và $$p(x + y) + 1$$ là nguyên tố cùng nhau và vì tích của chúng chính phương nên bản thân mỗi số cũng phải là số chính phương.

3) Theo đề bài thì $$2a^2 - 2ab + 3b^2$$ chia hết cho $$25$$. Ta có

$$2a^2 - 2ab + 3b^2 - 15b^2 = 2(a - 3b)(a + 2b)$$

nên suy ra $$a - 3b$$ hoặc $$a + 2b$$ chia hết cho $$5$$. Tuy nhiên hai số này có hiệu là $$5b$$ chia hết cho $$5$$ nên chúng cùng chia hết cho $$5$$. Vì thế $$25 \mid 15b^2$$ nên $$5 \mid b$$, từ đó có ngay $$5 \mid a$$. $$\square$$

**Bài toán 17 (Cao Bằng).** *Tìm tất cả các cặp số nguyên $$(a, b)$$ sao cho*

$$a^4 - 2a^3 + 10a^2 - 18a - 16 = 4b^2 + 20b.$$

*Lời giải.* Ta viết lại đề bài thành

$$(2a^2 - 2a + 9)^2 = (4b + 10)^2 + 45$$

hay

$$(2a^2 - 2a - 4b - 1)(2a^2 - 2a + 4b + 19) = 45.$$

Dễ thấy tổng của hai biểu thức trong hai dấu ngoặc là dương, mà tích của chúng cũng dương nên cả hai đều phải dương. Đến đây ta xét các trường hợp là được. $$\square$$

**Bài toán 18 (Nghệ An).**
1. *Tìm tất cả các số tự nhiên $$x, y$$ sao cho $$x^3 = 1993 \cdot 3^y + 2021$$.*
2. *Tìm tất cả số nguyên dương $$n$$ sao cho $$\frac{n - 23}{n + 89}$$ là bình phương của một số hữu tỷ dương.*

*Lời giải.*
1) Nếu $$y = 0$$ thì $$x^3 = 4041$$, không thỏa mãn. Nếu $$y = 1$$ thì có ngay $$x = 20$$. Xét $$y \ge 2$$, ta viết lại phương trình thành

$$x^3 - 8000 = (x - 20)(x^2 + 20x + 400) = 1993(3^y - 3).$$

Ta thấy vế phải chia hết cho $$3$$ nhưng không chia hết cho $$9$$. Tuy nhiên, từ $$3 \mid x^3 - 8000$$, ta có $$x$$ chia $$3$$ dư $$2$$ nên $$x - 20$$ chia hết cho $$9$$, kéo theo vế phải cũng chia hết cho $$9$$, vô lý.

2) Theo đề thì phải có $$(n - 3)(n + 89)$$ là số chính phương. Ta đưa về

$$(n + 33)^2 - k^2 = 3136$$

với $$k \in \mathbb{Z}^+$$. Từ đó xét các trường hợp để có $$n \in \{32, 37, 73, 86, 167, 361, 752\}$$. $$\square$$

**Bài toán 19 (Sóc Trăng).** *Tìm tất cả số nguyên dương $$n$$ để $$n^5 + n^4 + 1$$ là số nguyên tố.*

*Lời giải.* Ta có phân tích

$$n^5 + n^4 + 1 = (n^2 + n + 1)(n^3 - n + 1)$$

nên một trong hai thừa số này phải là $$1$$.

- Nếu $$n^2 + n + 1 = 1$$ thì có $$n = 0$$ hoặc $$n = -1$$, thử lại không thỏa.
- Nếu $$n^3 - n + 1 = 1$$ thì có $$n = 0, n = \pm 1$$ nên thử lại có $$n = 1$$ thỏa mãn. $$\square$$

**Bài toán 20 (Nam Định).**
1. *Tìm tất cả các cặp số nguyên dương $$(x, y)$$ thỏa mãn $$x^2y^2(y - x) = 5xy^2 - 27$$.*
2. *Cho $$p_1, p_2, \dots, p_{12}$$ là các số nguyên tố lớn hơn $$3$$. Chứng minh rằng $$p_1^2 + p_2^2 + \dots + p_{12}^2$$ chia hết cho $$12$$.*

*Lời giải.*
1) Ta viết lại đề bài thành

$$xy^2(x^2 + 5 - xy) = 27.$$

Do $$y^2$$ là ước chính phương của $$27$$ nên $$y = 1$$ hoặc $$y = 3$$, từ đó thay vào được $$(x, y) = (1; 3)$$.

2) Vì các số nguyên tố đã cho đều lớn hơn $$3$$ nên không chia hết cho $$3$$, suy ra bình phương của chúng chia $$3$$ dư $$1$$ và tổng bình phương của chúng sẽ đồng dư với $$12$$ modulo $$3$$, tức là chia hết cho $$3$$. $$\square$$

**Bài toán 21 (Bình Dương).** *Cho các số nguyên $$a, b, c$$ thỏa mãn $$a = b - c = \frac{b}{c}$$. Chứng minh rằng $$a + b + c$$ là lập phương của một số nguyên.*

*Lời giải.* Theo giả thiết thì $$b = a + c$$ nên $$a + b + c = 2b$$. Ta có $$b - c = \frac{b}{c}$$ nên $$c(b - c) = b$$ hay $$c^2 - bc - b = 0$$ có nghiệm nguyên. Ta có $$\Delta = b^2 + 4b$$ là số chính phương.

Đặt $$b^2 + 4b = k^2$$ với $$k \in \mathbb{N}$$ thì $$(b + 2)^2 - k^2 = 4$$ nên

$$(b + 2 + k)(b + 2 - k) = 4.$$

Chú ý rằng chênh lệch giữa hai thừa số là chẵn nên chúng chỉ có thể cùng là $$2$$ hoặc cùng là $$-2$$, khi đó $$b + 2 + k = b + 2 - k$$ nên $$k = 0$$ và $$b = 0$$ hoặc $$b = -4$$.

Trong cả hai trường hợp, ta đều có $$2b$$ là lập phương đúng. $$\square$$

**Bài toán 22 (Lâm Đồng).**
1. *Cho $$a, b, c$$ là các số nguyên thỏa mãn $$a + b + 20c = c^3$$. Chứng minh rằng $$a^3 + b^3 + c^3$$ chia hết cho $$6$$.*
2. *Cho $$B = 2 + 2^2 + \dots + 2^{2022}$$. Chứng minh rằng $$B + 2$$ không là số chính phương.*

*Lời giải.*
1) Ta có $$x^3 - x = x(x - 1)(x + 1)$$ chia hết cho $$6$$ với mọi $$x \in \mathbb{Z}$$. Suy ra $$(a^3 + b^3 + c^3) - (a + b + c)$$ chia hết cho $$6$$. Chú ý rằng $$a + b + c = c^3 - c - 18c$$ chia hết cho $$6$$ nên ta có

$$6 \mid a^3 + b^3 + c^3.$$

2) Ta có $$\frac{B}{2} = 1 + 2 + \dots + 2^{2021}$$ nên $$B - \frac{B}{2} = 2^{2022} - 1$$ hay $$B = 2^{2023} - 2$$. Từ đó có $$B + 2 = 2^{2023}$$ là một lũy thừa mũ lẻ của $$2$$, không thể là số chính phương. $$\square$$

**Bài toán 23 (Bến Tre).** *Giải phương trình nghiệm nguyên*

$$x^2y - xy + 2x - 1 = y^2 - xy^2 - 2y.$$

*Lời giải.* Ta viết lại

$$xy(x + y) - y(x + y) + 2(x + y) = 1$$

hay $$(x + y)(xy - y + 2) = 1$$. Đến đây xét các trường hợp hai thừa số cùng bằng $$1$$ hoặc cùng bằng $$-1$$, giải ra được $$(x, y) = (0; 1), (2; -1), (-2; 1), (2; -3)$$. $$\square$$

**Bài toán 24 (Khánh Hòa).** *Với mọi số nguyên dương $$n$$, chứng minh rằng*

$$A = \sqrt{n^2 + n^2(n+1)^2 + (n+1)^2}$$

*là số nguyên nhưng không phải là số chính phương.*

*Lời giải.* Ta có

$$n^2 + n^2(n+1)^2 + (n+1)^2 = (n^2 + n + 1)^2.$$

Do đó $$A = n^2 + n + 1$$, tuy nhiên dễ thấy với $$n > 0$$ thì

$$n^2 < A < (n+1)^2$$

nên $$A$$ không thể là số chính phương. $$\square$$

**Bài toán 25 (Quảng Ngãi).**
1. *Cho $$a$$ là số nguyên lẻ không chia hết cho $$3$$. Chứng minh rằng $$a^2 - 2021^2$$ chia hết cho $$24$$.*
2. *Cho các số nguyên tố $$p, q$$ sao cho $$p + q^2$$ là số chính phương. Chứng minh rằng $$p = 2q + 1$$ và $$p^2 + q^{2021}$$ không phải là số chính phương.*

*Lời giải.*
1) Vì $$a$$ không chia hết cho $$3$$ nên $$a^2$$ chia $$3$$ dư $$1$$, mà $$2021^2$$ cũng thế nên $$3 \mid a^2 - 2021^2$$. Lại có $$a$$ lẻ nên viết $$a = 2k + 1$$ với $$k \in \mathbb{Z}$$. Khi đó $$a^2 - 1 = 4k(k + 1)$$ chia hết cho $$8$$. Từ đó dễ dàng có $$a^2 - 2021^2$$ chia hết cho $$8$$ và biểu thức đã cho chia hết cho $$24$$.

2) Đặt $$p + q^2 = a^2$$ với $$a \in \mathbb{Z}^+$$. Khi đó $$p = (a - q)(a + q)$$ nên phải có $$a - q = 1$$ và $$a + q = p$$. Từ đó có ngay $$p = 2q + 1$$. Tiếp theo, giả sử phản chứng rằng $$p^2 + q^{2021} = b^2$$ với $$b \in \mathbb{Z}^+$$.

Khi đó $$q^{2021} = (b - p)(b + p)$$ nên tồn tại $$m, n \in \mathbb{Z}^+$$ sao cho $$m + n = 2021$$ và

$$b - p = q^m, \; b + p = q^n.$$

Suy ra

$$2p = q^n - q^m \text{ hay } q^n - q^m = 4q + 2.$$

Từ đó có $$q^m(q^{n-m} - 1) = 2(2q + 1)$$. Dễ thấy $$\gcd(q^m, 2q + 1) = 1$$ nên $$q^m \mid 2$$, kéo theo $$q = 2, m = 1$$ nên $$2^{n-1} - 1 = 5$$, kéo theo $$2^{n-1} = 6$$, vô lý. Vì thế, không thể có $$p^2 + q^{2021}$$ là số chính phương được. $$\square$$

**Bài toán 26 (Bình Định).**
1. *Tìm tất cả các số nguyên dương $$x$$ sao cho $$x^2 - x + 13$$ là số chính phương.*
2. *Tìm tất cả $$n$$ nguyên dương để $$n^4 + n^3 + 1$$ là số chính phương.*

*Lời giải.*
1) Ta có $$(x - 1)^2 < x^2 - x + 13 < (x + 4)^2$$ với mọi $$x \in \mathbb{Z}^+$$ nên có

$$x^2 - x + 13 \in \{x^2, (x+1)^2, (x+2)^2, (x+3)^2\}.$$

Giải ra được $$x = 13, x = 4$$ là các nghiệm nguyên thỏa mãn.

2) Dễ thấy $$n = 1$$ không thỏa, còn $$n = 2$$ thì biểu thức đã cho là $$25$$, là số chính phương. Xét $$n > 2$$ và đặt $$A = n^4 + n^3 + 1$$ thì ta có $$4A$$ cũng chính phương. Chú ý rằng

$$(2n^2 + n - 1)^2 < 4A < (2n^2 + n)^2.$$

Do đó, không tồn tại số $$n > 2$$ thỏa mãn. Vì thế $$n = 2$$ là số duy nhất cần tìm. $$\square$$

**Bài toán 27 (Hà Tĩnh).** *Tìm các số nguyên $$m, n$$ sao cho*

$$m(m + 1)(m + 2) = n^2.$$

*Lời giải.* Với $$m < -2$$ thì $$m(m+1)(m+2) < 0$$, không thỏa. Dễ thấy $$m \in \{-2, -1, 0\}$$ thì đều có $$n^2 = 0$$ tức là $$n = 0$$. Xét $$m > 0$$, ta xét các trường hợp:

- Nếu $$m$$ lẻ thì các số $$m, m+1, m+2$$ đôi một nguyên tố cùng nhau nên chúng đều phải là các số chính phương, dễ thấy không thỏa.
- Nếu $$m$$ chẵn thì $$\gcd(m, m+2) = 2$$ nên $$m+1$$ lẻ và trong hai số $$m, m+2$$ có một số chia hết cho $$4$$ còn số kia chia $$4$$ dư $$2$$, kéo theo số mũ của $$2$$ trong tích $$m(m+1)(m+2)$$ là lẻ, không thỏa.

Do đó, phương trình chỉ có ba nghiệm như trên. $$\square$$

**Bài toán 28 (Đồng Tháp).** *Tìm tất cả các cặp số nguyên $$(x, y)$$ thỏa mãn*

$$16x^4 + y^4 = 4x(x + y) - 1.$$

*Lời giải.* Đặt $$2x = a$$ thì $$a$$ chẵn. Ta viết lại

$$a^4 + y^4 = a(a + 2y) - 1$$

hay

$$a^4 + y^4 + y^2 + 1 = (a + y)^2.$$

Nếu $$a = 0$$ thì $$y^4 + y^2 + 1 = y^2$$, không tồn tại $$y$$. Nếu $$y = 0$$ thì $$a^4 + 1 = a^2$$, cũng không tồn tại $$a$$. Do đó, ta xét $$ay \neq 0$$. Tuy nhiên, nếu $$ay < 0$$ thì

$$(a + y)^2 < a^2 + y^2 \le a^4 + y^2$$

nên cũng không thỏa. Vì thế xét $$ay > 0$$. Để ý rằng nếu $$(a, y)$$ thỏa mãn thì $$(-a, -y)$$ cũng thế nên xét $$a > 0, y > 0$$. Ta có đánh giá quen thuộc

$$a^4 + y^4 \ge \frac{(a + y)^4}{8}$$

nên từ đẳng thức trên, ta có

$$(a + y)^2 > \frac{(a + y)^4}{8},$$

kéo theo $$(a + y)^2 < 8$$ nên $$(a + y)^2 = 4$$. Mà $$a, y \ge 1$$ nên $$a + y \ge 2$$, từ đó phải có $$a = y = 1$$, không thỏa mãn vì $$a$$ chẵn. Do đó, không tồn tại $$x, y$$ thỏa mãn đề bài. $$\square$$

**Bài toán 29 (Quốc học Huế).**
1. *Tìm tất cả các số nguyên dương $$x, y$$ thỏa mãn $$x^2 - 2^y \cdot x - 4^{21} \cdot 9 = 0$$.*
2. *Tìm tất cả các cặp số nguyên $$(x, y)$$ sao cho*

$$x^2y - xy^2 - 2x^2 - 3y^2 + 10xy - 16x + 21y = 100.$$

*Lời giải.*
1) Coi đây là phương trình biến $$x$$, ta có

$$\Delta = (2^y)^2 + 4 \cdot 4^{21} \cdot 9 = 4^y + 9 \cdot 4^{22}$$

phải là số chính phương.

- Nếu $$y = 22$$ thì kiểm tra được $$\Delta$$ không chính phương.
- Nếu $$y < 22$$ thì $$\Delta = 4^y(1 + 9 \cdot 4^{22-y})$$ là số chính phương, kéo theo $$1 + 9 \cdot 4^{22-y}$$ chính phương, vô lý vì $$9 \cdot 4^{22-y}$$ đã là số chính phương.
- Nếu $$y > 22$$ và viết $$\Delta = 4^{22}(4^{y-22} + 9)$$. Từ đó đưa về xét $$4^{y-22} + 9$$ là số chính phương, tức là có hai số chính phương cách nhau $$9$$ đơn vị. Khi đó, chỉ có thể $$4^{y-22} + 9 = 25$$ hay $$4^{y-22} = 16$$, kéo theo $$y = 24$$. Từ đó có $$x = 9 \cdot 2^{21}$$.

2) Ta viết lại

$$x^2(y - 2) - x(y^2 - 10y + 16) - 3y^2 + 21y - 30 = 70$$

hay

$$(y - 2)(x + 3)(x - y + 5) = 70.$$

Ta thấy $$(x + 3) - (y - 2) = x - y + 5$$ nên ta phân tích số $$70$$ thành tích của ba số mà số này bằng tổng hai số kia. Dễ thấy chỉ có thể là $$2 \cdot 5 \cdot 7$$ (loại $$-2, -5, -7$$ do tích âm).

Từ đó thử các trường hợp và giải ra được $$(x, y) = (4; 4), (4; 7)$$. $$\square$$

**Bài toán 30 (Thanh Hóa).**
1. *Tìm tất cả các cặp số nguyên $$x, y$$ thỏa mãn $$x^2 + 2y^2 - 2xy - 2x - 4y + 6 = 0$$.*
2. *Tìm tất cả các bộ ba $$(x, y, z)$$ nguyên dương sao cho*

$$\sqrt{xy} + \sqrt{xz} - \sqrt{yz} = y \text{ và } \frac{1}{x} + \frac{1}{y} + \frac{1}{z} = 1.$$

3. *Cho số tự nhiên $$n \ge 2$$ và số nguyên tố $$p$$ thỏa mãn $$p - 1$$ chia hết cho $$n$$ và $$n^3 - 1$$ chia hết cho $$p$$. Chứng minh rằng $$n + p$$ là số chính phương.*
4. *Tìm tất cả các số nguyên tố $$p$$ sao cho $$\frac{p^2 - p}{2} - 1$$ là lập phương đúng.*

*Lời giải.*
1) Ta viết lại

$$x^2 - 2x(y + 1) + 2y^2 - 4y + 6 = 0.$$

Coi đây là phương trình bậc hai theo biến $$x$$, ta có

$$\Delta' = (y + 1)^2 - (2y^2 - 4y + 6) = -y^2 + 6y - 5 \ge 0$$

nên $$1 \le y \le 5$$. Đến đây thử các trường hợp là được.

2) Ta có $$\sqrt{x}(\sqrt{y} + \sqrt{z}) = \sqrt{y}(\sqrt{z} + \sqrt{y})$$ nên $$x = y$$. Từ đó có $$\frac{2}{x} + \frac{1}{z} = 1$$ nên

$$z = \frac{x}{x - 2} = 1 + \frac{2}{x - 2}.$$

Suy ra $$x - 2 \mid 2$$ nên $$x = 4$$ hoặc $$x = 3$$. Do đó $$(x, y, z) = (3; 3; 3)$$ hoặc $$(4; 4; 2)$$.

3) Dễ thấy $$\gcd(p, n) = 1$$. Theo đề bài thì $$n^3 - 1 = (n - 1)(n^2 + n + 1)$$ chia hết cho $$p$$.

Nếu $$p \mid n - 1$$ thì $$p \le n - 1$$ (vì $$n - 1 > 0$$), mà $$n \mid p - 1$$ nên $$p - 1 \ge n$$, mâu thuẫn. Do đó ta phải có $$n^2 + n + 1$$ chia hết cho $$p$$. Ngoài ra vì $$n \mid p - 1$$ nên $$p - 1 \ge n$$.

Từ đó suy ra $$n^2 + n + 1 - p$$ chia hết cho $$p$$. Mặt khác $$n^2 + n + 1 - p$$ cũng chia hết cho $$n$$ nên ta có $$n^2 + n + 1 - p$$ chia hết cho $$np$$. Vì $$n^2 + n + 1$$ chia hết cho $$p$$ nên $$n^2 + n + 1 - p \ge 0$$, tuy nhiên nếu $$n^2 + n + 1 - p > 0$$ thì ta có $$n^2 + n + 1 - p \ge np \ge n(n + 1)$$, vô lý. Vì thế $$n^2 + n + 1 = p$$ nên $$n + p = (n + 1)^2$$ là số chính phương.

4) Nếu $$p = 2$$ thì $$\frac{p^2 - p}{2} - 1 = 0$$, thỏa mãn. Xét $$p > 2$$ thì $$p$$ lẻ và

$$x^3 = \frac{p^2 - p}{2} - 1 > 0,$$

trong đó $$x \in \mathbb{Z}$$. Ta có $$p^2 - p - 2 = 2x^3$$ nên

$$p(p - 1) = 2(x + 1)(x^2 - x + 1).$$

Vì $$\gcd(p, p - 1) = 1$$ nên nếu $$p$$ chia hết cho $$x + 1$$ thì $$p = x + 1$$, thay vào thấy không thỏa. Nếu $$p - 1$$ chia hết cho $$x + 1$$ thì đặt $$p - 1 = k(x + 1)$$ với $$k \in \mathbb{Z}^+$$. Khi đó

$$k(x + 1)p = 2(x + 1)(x^2 - x + 1)$$

nên $$kp = 2(x^2 - x + 1)$$. Vì $$p$$ lẻ nên $$k$$ phải chẵn, đặt $$k = 2m$$ với $$m \in \mathbb{Z}^+$$, thay vào có

$$mp = x^2 - x + 1.$$

Đặt $$x + 1 = y \ge 2$$ thì ta có

$$x^2 - x + 1 = (y - 1)^2 - (y - 1) + 1 = y^2 - 3y + 1$$

nên ta đưa về $$y \mid p - 1$$ và $$p \mid y^2 - 3y + 1$$. Suy ra $$y^2 - 3y + 1 - p$$ chia hết cho $$y, p$$ và dễ thấy $$\gcd(y, p) = 1$$ nên $$yp \mid y^2 - 3y + 1 - p$$. Rõ ràng $$y^2 - 3y + 1$$ phải dương và $$y^2 - 3y + 1 \ge p$$.

- Nếu $$y^2 - 3y + 1 - p > 0$$ thì ta có $$y^2 - 3y + 1 - p \ge yp \ge y(y + 1)$$, vô lý.
- Nếu $$p = y^2 - 3y + 1 = x^2 - x + 1$$, khi đó $$p - 1 = 2(x + 1)$$ nên $$x^2 - x + 1 = 2(x + 1) + 1$$, không có nghiệm nguyên.

Vì thế nên $$p = 2$$ là giá trị duy nhất thỏa mãn. $$\square$$

**Bài toán 31 (PTNK TPHCM).**
1. *Tìm số tự nhiên $$n$$ sao cho $$(2n + 1)^3 + 1$$ chia hết cho $$2^{2021}$$.*
2. *Cho $$n, p$$ là các số tự nhiên, $$p$$ nguyên tố thỏa mãn $$\frac{2n + 2}{p}$$ và $$\frac{4n^2 + 2n + 1}{p}$$ đều là các số nguyên. Chứng minh rằng hai số trên không thể đồng thời là số chính phương.*

*Lời giải.*
1) Ta có $$(2n + 1)^3 + 1 = (2n + 2)(4n^2 + 2n + 1)$$, mà $$4n^2 + 2n + 1$$ lẻ nên cần có $$2^{2021} \mid 2n + 2$$ hay $$2^{2020} \mid n + 1$$. Từ đó tìm được $$n = 2^{2020}k - 1$$ với $$k \in \mathbb{Z}^+$$.

2) Từ $$4n^2 + 2n + 1$$ chia hết cho $$p$$, ta có $$p$$ lẻ nên $$p \mid n + 1$$. Từ đó có $$p \mid 4n^2 + 2n + 1 = (4n - 2)(n + 1) + 3$$ nên $$p = 3$$. Tiếp theo, giả sử phản chứng rằng cả

$$\frac{2n + 2}{3} \text{ và } \frac{4n^2 + 2n + 1}{3}$$

đều chính phương. Suy ra tồn tại $$m$$ nguyên dương để

$$\frac{2n + 2}{3} \cdot \frac{4n^2 + 2n + 1}{3} = m^2$$

hay

$$(2n + 1)^3 = 9m^2 - 1 = (3m - 1)(3m + 1).$$

Vì $$m$$ chẵn nên $$3m - 1, 3m + 1$$ là hai số lẻ liên tiếp, kéo theo $$\gcd(3m - 1, 3m + 1) = 1$$. Do đó cả hai số $$3m - 1, 3m + 1$$ đều là các lập phương đúng. Tuy nhiên, không thể có hai lập phương đúng cách nhau $$2$$ đơn vị nên điều trên là vô lý. Bài toán được giải quyết. $$\square$$

**Bài toán 32 (Chuyên KHTN Hà Nội).**
1. *Tìm số nguyên dương $$n$$ nhỏ nhất sao cho $$n$$ chia cho $$7, 9, 11, 13$$ thì có số dư lần lượt là $$3, 4, 5, 6$$.*
2. *Tìm $$x, y$$ nguyên dương thỏa mãn $$3^x + 29 = 2^y$$.*

*Lời giải.*
1) Theo giả thiết thì $$2n + 1$$ chia $$7, 9, 11, 13$$ cũng sẽ dư $$7, 9, 11, 13$$ nên $$2n + 1$$ chia hết cho tích $$7 \cdot 9 \cdot 11 \cdot 13 = 9009$$. Vì thế $$2n + 1 \ge 9009$$ nên $$n \ge 4504$$ và thử thấy $$n = 4504$$ thỏa mãn.

2) Nếu $$x = 1$$ thì có ngay $$y = 5$$. Xét $$x \ge 2$$, ta có $$9 \mid 2^y - 29$$ nên $$2^y - 2$$ chia hết cho $$9$$. Đặt $$y = 6k + r$$ với $$k \in \mathbb{N}$$ và $$r \in \{0, 1, \dots, 5\}$$ thì $$2^y - 2 = (2^6)^k \cdot 2^r - 2 \equiv 2^r - 2 \pmod{9}$$.

Thử trực tiếp các số $$r$$ từ $$0$$ đến $$5$$, chỉ có $$r = 1$$ thỏa mãn. Do đó $$y = 6k + 1$$ nên $$2^y - 2 = 2(64^k - 1)$$ chia hết cho $$7$$ nên $$3^x + 27$$ chia hết cho $$7$$. Vì thế nên $$7 \mid 3^x - 1$$. Lại đặt $$x = 6h + r$$ với $$h \in \mathbb{N}$$ và $$r \in \{0, 1, \dots, 5\}$$ tương tự trên, ta suy ra $$r = 0$$ và $$x = 6h$$.

Do đó $$3^x - 1 = (3^6)^h - 1$$ chia hết cho $$3^3 - 1 = 26$$ nên $$13 \mid 3^x - 1$$. Vì thế nên

$$3^x + 29 \equiv 4 \pmod{13}.$$

Suy ra $$2^y \equiv 4 \pmod{13}$$, tuy nhiên, vì $$y = 6k + 1$$ nên

$$4 \equiv 2 \cdot 64^k \equiv 2 \cdot (-1)^k \pmod{13}.$$

Dễ thấy điều trên là không thể xảy ra với mọi số tự nhiên $$k$$. Vậy nên $$(x, y) = (1; 5)$$. $$\square$$

**Bài toán 33 (ĐHSP Hà Nội).**
1. *Cho $$a, b$$ là các số hữu tỷ. Chứng minh rằng nếu $$a\sqrt{2} + b\sqrt{3}$$ hữu tỷ thì $$a = b = 0$$.*
2. *Tìm tất cả số nguyên dương $$N$$ sao cho $$N$$ có thể biểu diễn duy nhất ở dạng $$\frac{x^2 + y}{xy + 1}$$ với $$x, y$$ nguyên dương.*
3. *Cho $$a, b, c$$ là các số nguyên dương là lũy thừa của $$2$$. Biết rằng phương trình*

$$ax^2 - bx + c = 0$$

*có hai nghiệm nguyên. Chứng minh rằng hai nghiệm đó phải bằng nhau.*

*Lời giải.*
1) Đặt $$n = a\sqrt{2} + b\sqrt{3} \in \mathbb{Q}$$. Ta có $$n - a\sqrt{2} = b\sqrt{3}$$ nên

$$3b = (n - a\sqrt{2})^2 = n^2 - 2an\sqrt{2} + 2a \in \mathbb{Q}$$

kéo theo $$a\sqrt{2} \in \mathbb{Q}$$, điều này chỉ xảy ra khi $$a = 0$$. Khi đó $$b\sqrt{3} \in \mathbb{Q}$$ nên cũng có $$b = 0$$.

2) Với $$N = 1$$ thì ta có thể chọn $$(x, y) = (1; 1), (1; 2)$$ đều có $$N = \frac{x^2 + y}{xy + 1}$$, không thỏa.

Xét $$N > 1$$, để ý có $$(x, y) = (N^2, N)$$ thỏa mãn nên luôn có ít nhất một cách biểu diễn. Ta sẽ chứng minh cách này là duy nhất. Ta có $$xy + 1 \mid x^2 + y$$ nên

$$xy + 1 \mid y(x^2 + y) - x(xy + 1) \text{ hay } xy + 1 \mid y^2 - x.$$

Ngoài ra, vì $$N \ge 2$$ nên ta có $$x^2 + y \ge 2xy + 2$$ nên phải có $$x > y$$. Khi đó $$\lvert y^2 - x \rvert < xy + 1$$ nên để có $$xy + 1 \mid y^2 - x$$ thì phải có $$y^2 - x = 0$$ hay $$x = y^2$$. Thay vào $$N = \frac{y^4 + y}{y^3 + 1} = y$$ nên bộ số $$(x, y)$$ xác định duy nhất.

3) Đặt $$a = 2^m, b = 2^n, c = 2^k$$ với $$m, n, k \in \mathbb{N}$$. Gọi hai nghiệm của phương trình đã cho là $$x_1, x_2$$ thì theo định lý Viete, ta có

$$\begin{cases} x_1 + x_2 = \dfrac{b}{a} = 2^{n-m} \\ x_1 x_2 = \dfrac{c}{a} = 2^{k-m} \end{cases}.$$

Từ đây ta có $$x_1, x_2$$ là các số nguyên dương và cũng đều là lũy thừa của $$2$$. Đặt $$x_1 = 2^r, x_2 = 2^s$$ với $$r, s \in \mathbb{N}$$. Khi đó $$2^r + 2^s = 2^{n-m}$$. Nếu $$r \neq s$$, ta giả sử $$r > s$$ thì có

$$2^{n-m} = 2^s(2^{r-s} + 1)$$

nên $$2^{n-m}$$ có ước lẻ lớn hơn $$1$$, vô lý. Vì thế nên phải có $$r = s$$ và kéo theo $$x_1 = x_2$$. $$\square$$

**Bài toán 34 (Bắc Ninh).** *Tìm tất cả các số nguyên dương $$n$$ có tính chất: với mỗi số nguyên dương $$a$$ lẻ mà $$a^2 \le n$$ thì $$n$$ chia hết cho $$a$$.*

*Lời giải.* Chú ý rằng nếu có số lẻ $$a \ge 5$$ thì các số $$a, a - 2, a - 4$$ là đôi một nguyên tố cùng nhau. Vì thế nếu $$n$$ chia hết cho các số như thế thì nó sẽ chia hết cho tích $$a(a - 2)(a - 4)$$. Ta xét các trường hợp sau:

1. Nếu $$n \le 8$$ thì số lẻ $$a$$ mà $$a^2 \le n$$ chỉ có $$1$$ nên tất cả các số nguyên dương $$n$$ này thỏa mãn.
2. Nếu $$9 \le n \le 24$$ thì ta phải xét thêm số $$a = 3$$ nên chỉ có các số chia hết cho $$3$$ mới thỏa mãn, tức là $$n = 9, 12, 15, 18, 21, 24$$.
3. Nếu $$25 \le n \le 48$$ thì ta lại xét thêm số $$a = 5$$ nên chỉ có các số chia hết cho $$15$$ mới thỏa mãn, tức là $$n = 30, n = 45$$.
4. Nếu $$49 \le n \le 80$$ thì lại có thêm số $$a = 7$$ nên cần có $$n$$ chia hết cho $$105$$, rõ ràng không tồn tại số như thế.

Tiếp theo, xét $$n \ge 81$$ và đặt $$n = k^2 + r$$ với $$k \ge 9$$ nguyên dương và $$r$$ nguyên thỏa mãn $$0 \le r \le 2k$$. Khi đó, nếu $$k$$ lẻ thì các số $$k, k - 2, k - 4$$ đều là ước của $$n$$ (theo nhận xét đầu tiên); còn nếu $$k$$ chẵn thì $$k - 1, k - 3, k - 5$$ là ước của $$n$$. Khi đó, ta luôn có

$$(k - 1)(k - 3)(k - 5) \le n \le k^2 + 2k.$$

Dễ thấy đánh giá này sẽ sai khi $$k \ge 9$$. Vậy nên tất cả các số $$n$$ cần tìm là

$$n \in \{1, 2, \dots, 8, 9, 12, 15, 18, 21, 24, 30, 45\}. \quad \square$$

## 2. Các bài toán tự giải

**Bài toán 35 (Quảng Trị).**
1. Tìm tất cả các số nguyên $$n$$ để $$n - 1989$$ và $$n - 2022$$ là các số chính phương.
2. Biết rằng $$x^2 - ax + b + 2 = 0$$ có hai nghiệm đều nguyên. Chứng minh rằng $$2a^2 + b^2$$ là hợp số.

**Bài toán 36 (Ninh Bình).** Tìm tất cả các cặp số nguyên $$(x, y)$$ sao cho

$$7(x + 2y)^3(y - x) = 8y - 5x + 1.$$

**Bài toán 37 (Hậu Giang).** Tồn tại hay không số nguyên tố $$p$$ sao cho $$p^2 + 2021$$ cũng là số nguyên tố?

**Bài toán 38 (Đồng Nai).**
1. Tìm tất cả các số nguyên $$x, y$$ thỏa mãn $$5x^2 + 3y^2 + 4xy - 2x + 8y + 8 \le 0$$.
2. Hỏi trong $$2021$$ số nguyên dương đầu tiên, có bao nhiêu số không chia hết cho $$7$$ và không chia hết cho $$11$$?

**Bài toán 39 (Ninh Thuận).** Tìm tất cả các số nguyên $$x, y$$ thỏa mãn

$$y^2 + 3y = x^4 + x^2 + 18.$$

**Bài toán 40 (Lai Châu).** Chứng minh rằng với mọi số tự nhiên $$n$$ thì

$$2004 \mid 2005^n + 60^n - 1897^n - 168^n.$$

**Bài toán 41 (Gia Lai).** Tìm nghiệm nguyên của phương trình

$$x^2 - 2y(x - y) = 2(x - 1).$$

**Bài toán 42 (Kon Tum).** Tìm tất cả các cặp số nguyên $$(x, y)$$ thỏa mãn

$$x^3y - x^3 - 1 = 2x^2 + 2x + y.$$

**Bài toán 43 (Bắc Ninh).** Tìm tất cả các số nguyên $$(x, y)$$ thỏa mãn

$$x(1 + x + x^2) = 4y(y - 1).$$

**Bài toán 44 (Hải Dương).** Tìm tất cả các bộ số nguyên $$(x, y, z)$$ thỏa mãn

$$x^2 + 4y^2 + z^2 + 2(xz + 2x + 2z) = 396 \text{ và } x^2 + y^2 = 3z.$$

**Bài toán 45 (Hải Phòng).** Tìm các cặp số nguyên dương $$(x, y)$$ thỏa mãn

$$y^4 + 2y^2 - 3 = x^2 - 3x.$$

**Bài toán 46 (Kon Tum).** Hỏi có bao nhiêu số tự nhiên có $$6$$ chữ số dạng $$\overline{357abc}$$ sao cho số này chia hết cho $$3, 5$$ và $$7$$.

**Bài toán 47 (Hòa Bình).** Hỏi có bao nhiêu số tự nhiên $$n \le 2021$$ mà $$n^3 + 2021$$ chia hết cho $$6$$?

**Bài toán 48 (Yên Bái).**
1. Chứng minh rằng nếu $$n$$ là số nguyên thì $$n^2 + 2022$$ không là lũy thừa của $$3$$.
2. Tìm tất cả các số nguyên tố $$p$$ sao cho $$p^2 + 3p + 2021$$ cũng là số nguyên tố.

**Bài toán 49 (Quảng Bình).** Tìm tất cả các số nguyên dương $$n$$ sao cho

$$n^2 - 2n - 7 \text{ và } n^2 - 2n + 12$$

đều là lập phương của hai số nguyên dương nào đó.

**Bài toán 50 (Thái Nguyên).**
1. Tìm $$n$$ nguyên dương để $$A = 4n^3 + 2n^2 - 7n - 5$$ là một số chính phương.
2. Tìm các số nguyên tố $$p, q$$ sao cho phương trình $$x^2 - px + q = 0$$ có các nghiệm đều nguyên.

**Bài toán 51 (Hải Dương).** Tìm tất cả các số tự nhiên $$\overline{abcd}$$ thỏa mãn đồng thời: $$\overline{abcd}$$ chia hết cho $$3$$ và $$\overline{abc} - \overline{bda} = 650$$.

**Bài toán 52 (Hưng Yên).** Tìm nghiệm nguyên của phương trình

$$2x^2 + 5y^2 + 4x = 4y + 4xy + 19.$$

**Bài toán 53 (ĐH Khoa học Huế).** Tìm tất cả các số tự nhiên $$a > 1, b > 1$$ để $$ab - 1$$ chia hết cho $$(a - 1)(b - 1)$$.

**Bài toán 54 (Cà Mau).** Tất cả học sinh lớp 9 của trường THCS Tân Tiến tham gia xếp hàng đồng diễn thể dục, mỗi hàng không quá $$25$$ học sinh. Nếu xếp mỗi hàng $$16$$ học sinh thì còn thừa một em, nếu bớt đi một hàng thì có thể chia đều tất cả học sinh vào các hàng còn lại sao cho học sinh mỗi hàng bằng nhau. Tính số lượng học sinh.

**Bài toán 55 (Quảng Ninh).** Cho hình lăng trụ đứng, đáy là tam giác vuông, chiều cao bằng $$6$$. Số đo ba cạnh của đáy là nguyên. Số đo diện tích toàn phần của lăng trụ bằng số đo thể tích của nó. Tính số đo ba cạnh của đáy lăng trụ.

**Bài toán 56 (Đăk Nông).** Tìm tất cả các số nguyên $$(x, y)$$ thỏa mãn

$$x^2 + 3y^2 + 4xy - 2x - 4y - 2 = 0.$$
