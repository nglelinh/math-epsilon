---
layout: epsilon_article
issue_slug: "so-13"
slug: "27-bai-toan-hay-loi-giai-dep"
section: "Bài toán hay - Lời giải đẹp"
title: "Bài toán hay - Lời giải đẹp"
author: "Ban Biên tập"
pages: "323–327"
year: 2017
lang: vi
permalink: /epsilon/so-13/bai-toan-hay-loi-giai-dep/
---

*Ban Biên tập*

## Giới thiệu

Chuyên mục này được lấy cảm hứng từ bài viết của thầy Nguyễn Duy Liên ở số báo thứ 3 về bài toán số 6 trong kỳ thi IMO 2001 với 5 cách giải khác nhau. Mục này sẽ để dành viết về những bài toán hay, lời giải đẹp và những câu chuyện thú vị xung quanh những bài toán và lời giải đó.

Tên của chuyên mục được mượn từ tên của một nhóm những người yêu toán trên Facebook do anh Nguyễn Văn Lợi sáng lập: *“Bài toán hay – Lời giải đẹp – Đam mê toán học”*.

Chuyên mục ghi nhận các đề cử của bạn đọc và sẽ chọn đăng mỗi kỳ 1, 2 bài toán. Số này chúng tôi xin giới thiệu với bạn đọc một bất đẳng thức của nhà toán học người Mỹ Jack Garfunkel và bài toán về tổng kép cùng với những lời giải thú vị.

---

## 1. Bất đẳng thức Jack Garfunkel

**Bài toán 1.** Cho ba số thực không âm $$a, b, c$$ thỏa mãn $$ab + bc + ca > 0$$. Chứng minh rằng

$$\frac{a^2 + b^2 + c^2}{ab + bc + ca} + \frac{8abc}{(a + b)(b + c)(c + a)} \geqslant 2.$$

*Lời giải 1.* Trước hết ta có nhận xét nếu $$A \geqslant B > 0$$ và $$C \geqslant 0$$ thì $$\frac{A}{B} \geqslant \frac{A + C}{B + C}$$.

Giả sử $$c = \min\{a, b, c\}$$, từ nhận xét trên ta thấy

$$\frac{a^2 + b^2 + c^2}{ab + bc + ca} \geqslant \frac{a^2 + b^2 + c^2 + c^2}{ab + bc + ca + c^2} = \frac{a^2 + b^2 + 2c^2}{(c + a)(c + b)}.$$

Do đó chỉ cần chứng minh

$$\frac{a^2 + b^2 + 2c^2}{(c + a)(c + b)} + \frac{8abc}{(a + b)(b + c)(c + a)} \geqslant 2,$$

tương đương với

$$\frac{\left[a^3 + b^3 - ab(a + b)\right] + (4abc - 2a^2c - 2b^2c)}{(a + b)(b + c)(c + a)} \geqslant 0, \qquad (1)$$

hoặc

$$\frac{(a - b)^2(a + b - 2c)}{(a + b)(b + c)(c + a)} \geqslant 0.$$

Hiển nhiên đúng theo giả thiết của $$c$$. $$\square$$

*Lời giải 2.* Giả sử $$a \geqslant b \geqslant c$$ khi đó

$$\frac{8abc}{(a + b)(b + c)(c + a)} - \frac{4ca}{(c + a)^2} = \frac{4ca(a - b)(b - c)}{(a + b)(b + c)(c + a)^2} \geqslant 0.$$

Vậy ta cần chỉ ra được

$$\frac{a^2 + b^2 + c^2}{ab + bc + ca} + \frac{4ca}{(c + a)^2} \geqslant 2,$$

bất đẳng thức này có thể thu gọn thành

$$\frac{(a^2 - ab - bc + c^2)^2}{(ab + bc + ca)(c + a)^2} \geqslant 0.$$

Từ đó suy ra điều phải chứng minh. $$\square$$

*Lời giải 3.* Từ các đẳng thức cơ bản

$$2(a^2 + b^2 + c^2 - ab - bc - ca) = \sum (a - b)^2,$$

$$(a + b)(b + c)(a + c) - 8abc = \sum a(b - c)^2.$$

Ta có thể viết bất đẳng thức cần chứng minh lại như sau (dạng chuẩn tắc của S.O.S):

$$\sum \left[\frac{1}{2(ab + bc + ca)} - \frac{c}{(a + b)(b + c)(c + a)}\right](a - b)^2 \geqslant 0,$$

tương đương với

$$\sum \frac{(a - b)^2\left[(a + b)(b + c)(c + a) - 2c(ab + bc + ca)\right]}{(ab + bc + ca)(a + b)(b + c)(c + a)} \geqslant 0,$$

hay là

$$\sum \frac{(a - b)^2\left[c(a + b - c)^2 + (a + b - 2c)(b - c)(c - a)\right]}{(ab + bc + ca)(a + b)(b + c)(c + a)} \geqslant 0,$$

hoặc

$$\frac{\sum c(a + b - c)^2(a - b)^2 + \sum (a + b - 2c)(a - b)^2(b - c)(c - a)}{(ab + bc + ca)(a + b)(b + c)(c + a)} \geqslant 0. \qquad (2)$$

Chú ý rằng

$$\sum (a + b - 2c)(a - b)^2(b - c)(c - a) = 0,$$

nên (2) tương đương với

$$\frac{\sum c(a + b - c)^2(a - b)^2}{(ab + bc + ca)(a + b)(b + c)(c + a)} \geqslant 0. \qquad (3)$$

Từ đó suy ra điều phải chứng minh. $$\square$$

*Nhận xét.* Ý tưởng thay thế bằng các đánh giá trung gian trong lời giải 1 và 2 là khá tự nhiên: Nếu ta để nguyên các mẫu số như vậy thì do $$ab + bc + ca$$ “nguyên tố cùng nhau” với $$(a + b)(b + c)(c + a)$$ nên mẫu số chung sẽ có bậc 5, và như vậy sẽ được một bất đẳng thức bậc cao. Sử dụng hằng đẳng thức $$c^2 + ab + bc + ca = (c + a)(c + b)$$ và một tính chất cơ bản của phân số, ta đã tìm được cách thay thế phân số $$\frac{a^2 + b^2 + c^2}{ab + bc + ca}$$ bằng phân số “tốt hơn” $$\frac{a^2 + b^2 + 2c^2}{(c + a)(c + b)}$$. Cách giải 2 cũng có ý tưởng tương tự, nhưng không tự nhiên bằng cách giải 1.

Bất đẳng thức này thú vị bởi nó đã ghép một biểu thức $$\geqslant 1$$ với một biểu thức $$\leqslant 1$$ để được một tổng $$\geqslant 2$$. Với những bài toán như thế, S.O.S cũng là một phương pháp hiệu quả để xử lý. Trong lời giải 3, sau khi nhận được dạng SOS $$\sum S_a(b - c)^2 \geqslant 0$$, chúng ta đã tiếp tục biến đổi để đưa về dạng tổng các biểu thức hiển nhiên dương. Nếu không đi theo hướng đó mà sử dụng trường hợp cơ bản của định lý S.O.S, ta sẽ chỉ cần kiểm tra $$S_a + S_b \geqslant 0$$ mà điều này thì tương đương với bất đẳng thức $$\frac{1}{ab + bc + ca} - \frac{1}{(a + c)(b + c)} \geqslant 0$$ hiển nhiên đúng.

Lưu ý rằng bất đẳng thức Jack Garfunkel là “tốt nhất” theo nghĩa sau: Nếu bất đẳng thức sau

$$\frac{a^2 + b^2 + c^2}{ab + bc + ca} + \frac{8kabc}{(a + b)(b + c)(c + a)} \geqslant 1 + k,$$

đúng với mọi $$a, b, c$$ dương thì $$k \leqslant 1$$.

---

## 2. Bài toán về tổng kép

Với một bộ số nguyên $$A = (a_1, a_2, \ldots, a_n)$$ với $$a_1 \leqslant a_2 \leqslant \cdots \leqslant a_n$$, ta lập bộ các tổng $$a_i + a_j$$ với $$1 \leqslant i < j \leqslant n$$ và xếp theo thứ tự tăng dần thì được một bộ mới, ký hiệu là $$A^{(2)}$$. Một câu hỏi thú vị đặt ra là nếu biết $$A^{(2)}$$ ta có thể xác định được $$A$$ hay không? Xét vài trường hợp nhỏ ta thấy với $$n = 2$$ rõ ràng không được, với $$n = 3$$ ta luôn xác định được (đây là một bài toán đơn giản nhưng có nhiều ứng dụng), với $$n = 4$$, ta lại tiếp tục không xác định được (ví dụ với $$A = (1, 4, 4, 5), B = (2, 3, 3, 6)$$ thì $$A^{(2)} = B^{(2)} = (5, 5, 6, 8, 9, 9)$$), với $$n = 5$$ ta luôn xác định được (bài này rất thú vị, mời bạn đọc thử sức)... Từ những nghiên cứu sơ bộ ban đầu như vậy, ta có thể đi đến hai kết quả yếu hơn so với bài toán đặt ra ban đầu như sau:

**Bài toán 2.** Nếu $$n = 2^k$$ thì tồn tại $$A \neq B$$, $$A$$ và $$B$$ đều có $$n$$ số hạng sao cho $$A^{(2)} = B^{(2)}$$.

Bài toán này có thể chứng minh khá dễ dàng bằng quy nạp toán học. Kết quả này cho chúng ta câu trả lời phủ định cho câu hỏi đặt ra ở trên, theo nghĩa với $$n = 2^k$$ thì nếu biết $$A^{(2)}$$ ta không thể xác định được $$A$$ một cách duy nhất.

Một câu hỏi tự nhiên đặt ra là phải chăng mệnh đề đảo cũng đúng? Đúng là mệnh đề đảo đúng, và đó cũng chính là bài toán với lời giải độc đáo mà chúng tôi muốn gửi đến bạn đọc.

**Bài toán 3.** Cho $$n$$ là số nguyên dương. Biết rằng tồn tại các bộ $$A, B$$ gồm $$n$$ số nguyên sao cho $$A \neq B$$ nhưng $$A^{(2)} = B^{(2)}$$. Chứng minh rằng $$n = 2^k$$.

*Lời giải.* Bằng cách cộng vào tất cả các số một hằng số, ta có thể giả sử tất cả các số thuộc $$A, B$$ đều nguyên dương. Xét các đa thức

$$f(x) = \sum_{i=1}^n x^{a_i}, \qquad g(x) = \sum_{i=1}^n x^{b_i}.$$

Ta có

$$(f(x))^2 = \sum_{i=1}^n x^{2a_i} + 2\sum_{1 \leqslant i < j \leqslant n} x^{a_i + a_j} = f(x^2) + 2\sum_{1 \leqslant i < j \leqslant n} x^{a_i + a_j},$$

$$(g(x))^2 = \sum_{i=1}^n x^{2b_i} + 2\sum_{1 \leqslant i < j \leqslant n} x^{b_i + b_j} = g(x^2) + 2\sum_{1 \leqslant i < j \leqslant n} x^{b_i + b_j}.$$

Từ điều kiện $$A^{(2)} = B^{(2)}$$ ta suy ra $$(f(x))^2 - f(x^2) = (g(x))^2 - g(x^2)$$, hay là

$$(f(x) - g(x))(f(x) + g(x)) = f(x^2) - g(x^2). \qquad (4)$$

Để ý rằng $$f(x), g(x)$$ đều là tổng của $$n$$ đơn thức với hệ số bằng $$1$$ nên ta có $$f(1) = g(1) = n$$. Từ đó suy ra đa thức $$f(x) - g(x)$$ có nghiệm là $$1$$. Tức là $$f(x) - g(x)$$ chia hết cho $$x - 1$$. Đặt $$f(x) - g(x) = (x - 1)^k h(x)$$ với $$h(1) \neq 0$$. Thay vào (4), ta có

$$(x - 1)^k h(x)(f(x) + g(x)) = (x^2 - 1)^k h(x^2).$$

Rút gọn hai vế cho $$(x - 1)^k$$, ta được

$$h(x)(f(x) + g(x)) = (x + 1)^k h(x^2).$$

Thay $$x = 1$$ và chú ý $$h(1) \neq 0$$ và $$f(1) = g(1) = n$$ ta có $$2n = 2^k$$ hay $$n = 2^{k-1}$$. $$\square$$

Một lời giải rất ấn tượng! Tất cả các bước từ xét $$f(x), g(x)$$ đến việc sử dụng điều kiện $$A^{(2)} = B^{(2)}$$ để suy ra (4) đều rất bất ngờ. Và bước cuối cùng, sử dụng (4) để suy ra kết quả cuối cùng, cho dù là một kỹ thuật quen thuộc trong các bài toán đa thức (kỹ thuật tách thành phần nghiệm), cũng thật huyền ảo. Đây là một bài học tuyệt vời về cách sử dụng đa thức để giải các bài toán liên quan đến các tổng.

Kết quả Bài toán 3 cho ta thấy với $$n \neq 2^k$$ nếu cho trước bộ $$B$$ gồm $$\frac{n(n-1)}{2}$$ số hạng thì chỉ có nhiều nhất một bộ số $$A$$ sao cho $$A^{(2)} = B$$. Tuy nhiên, điều đó không có nghĩa là ta đã chứng minh được nếu biết $$A^{(2)}$$ thì có thể tìm được $$A$$. Người ta cũng đã chứng minh được tính chất này, nhưng chứng minh là khá kỹ thuật và nằm ngoài phạm vi bài viết này.

---

## Tri Ân

Epsilon sẽ không thể là Epsilon nếu thiếu các độc giả thân yêu, và hơn hết, các tác giả và các cộng tác viên đã cống hiến những bài viết hay nhất cho tạp chí với một tinh thần vì cộng đồng, không màng đến lợi ích cá nhân.

Chúng tôi, Ban Biên tập Epsilon, xin được một lần nữa cảm ơn những tác giả, dịch giả, và cộng tác viên đã đồng hành sát cánh với chúng tôi trong suốt 800 ngày qua.

Xin được tri ân cùng 92 tác giả, dịch giả:

Vandanjav Adiyasuren, Nguyễn Vũ Anh, Đỗ Xuân Anh, Nguyễn Quốc Anh, Huỳnh Công Bằng, Nguyễn Đức Bảo, Võ Quốc Bá Cẩn, Ngô Bảo Châu, Nguyễn Chương Chí, Trịnh Đào Chiến, Nguyễn Tài Chung, Lê Xuân Đại, Nguyễn Hải Đăng, Enkhee Davaadulam, Trần Nam Dũng, Nguyễn Tiến Dũng, Trung Dũng, Lê Anh Dũng, Ngô Quang Dương, Chuyên san EXP, Richard Fitzpatrick, Nguyễn Ngọc Giang, Phùng Hồ Hải, Trần Thanh Hải, Trần Minh Hiền, Đinh Trung Hòa, Nguyễn Đình Hoàng, Trần Quang Hùng, Ngô Quang Hưng, Nguyễn Hữu Việt Hưng, Nguyễn Đức Hưng, Võ Hoàng Hưng, Đỗ Trần Nguyên Huy, Nguyễn Đặng Minh Huy, Nguyễn Văn Huyện, Lương Văn Khải, Nguyễn Thành Khang, Nguyễn Quốc Khánh, Nguyễn Dzuy Khánh, Lê Tạ Đăng Khoa, Đỗ Minh Khoa, Hà Huy Khoái, Võ Anh Kiệt, Nguyễn Tiến Lâm, Dương Đức Lâm, Nguyễn Duy Liên, Nguyễn Văn Linh, Nguyễn Vũ Duy Linh, Hảo Linh, Nguyễn Văn Lợi, Lê Phúc Lữ, Nguyễn Hồng Lữ, Lưu Trọng Luân, Hoàng Mai, Trịnh Xuân Minh, Kiều Đình Minh, Nguyễn Bảo Ngọc, Dương Ánh Ngọc, Trần Minh Ngọc, Bình Nguyễn, Đào Thanh Oai, Lê Phong, Hoàng Cao Phong, Phan Anh Quân, Bold Sanchir, Nguyễn Hùng Sơn, Đàm Thanh Sơn, Đỗ Thanh Sơn, Hoàng Đức Tân, Dương Trọng Tấn, Trần Tất Thắng, Lưu Bá Thắng, Trần Ngọc Thắng, Lê Tự Quốc Thắng, Lê Thị Minh Thảo, Nguyễn Văn Thế, Nguyễn Trần Hữu Thịnh, Nguyễn Tất Thu, Phạm Văn Thuận, Đặng Nguyễn Đức Tiến, Huỳnh Xuân Tín, Henry Trần, Võ Hoàng Trọng, Lê Nam Trường, Nguyễn Văn Tuấn, Đặng Minh Tuấn, Lý Ngọc Tuệ, Vũ Thanh Tùng, Vũ Hà Văn, Nguyễn Ái Việt, Võ Nhật Vinh, Trịnh Huy Vũ.

Trân trọng.  
Đinh Dậu, 13/2/2017,  
Ban Biên tập Epsilon.
