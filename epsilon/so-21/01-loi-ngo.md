---
layout: epsilon_article
issue_slug: "so-21"
slug: "01-loi-ngo"
section: "Lời ngỏ"
title: "Lời ngỏ"
author: "Ban Biên tập Epsilon"
pages: "3–4"
year: 2022
lang: vi
permalink: /epsilon/so-21/loi-ngo/
---

*Ban Biên tập Epsilon*

Chúng tôi bắt đầu Epsilon số này bằng một lời ngỏ đặc biệt: lời tri ân tới thầy Lê Hải Châu (1926 – 2022) qua một câu chuyện nhỏ do học trò của thầy, thầy Trần Nam Dũng, kể lại. Đây cũng là lời chia xa của Epsilon đến một trong những thầy giáo đáng kính nhất. Chúng em sẽ mãi nhớ đến thầy!

Trong đề thi IMO 1983, có một bài toán như sau:

Cho $$a, b, c$$ là độ dài ba cạnh của một tam giác, chứng minh rằng

$$a^2 b(a - b) + b^2 c(b - c) + c^2 a(c - a) \ge 0. \tag{1}$$

Năm đó cả đội tuyển Việt Nam bí bài này, chỉ có Trần Tuấn Hiệp đi xa nhất và có tổng điểm là 31. Tôi [Trần Nam Dũng] cũng được 1 điểm ở bài này nhưng lại bị trừ 1 điểm ở bài hình nên cuối cùng được 28 điểm.

Thầy Lê Hải Châu kể lại là không ai giải được bài này (đoàn Việt Nam cũng không ai làm được). Cho nên khi BGK thấy có lời giải chỉ 2 dòng thì quá ấn tượng và đã họp để trao giải đặc biệt cho Bernhard Leeb.

Tìm hiểu thêm thì trước đó Bernhard đã 2 lần thi IMO và năm 1984 còn thi thêm một lần nữa. Các năm 1981, 1982, 1984 Bernhard đều được HCB, dù điểm rất cao (thấp nhất là 35). Nếu là bây giờ thì Bernhard đã đạt 4 HCV, một thành tích đáng nể.

Bernhard rất giỏi ngoại ngữ. Cậu biết tiếng Pháp, tiếng Anh. Sau này khi tôi học ở Moscow vẫn thỉnh thoảng trao đổi thư từ (và ảnh mấy cô bạn gái người Nga). Hiện nay Bernhard Leeb là GS đầu ngành của ĐH Munchen, có nhiều công trình toán học giá trị.

Dưới đây chúng tôi trình bày 2 lời giải của bài toán này. Lời giải chính thức của Ban giám khảo và lời giải 2 dòng của Bernhard Leeb.

Vì $$a, b, c$$ là 3 cạnh của một tam giác nên ta có thể đặt $$a = y + z$$, $$b = z + x$$ và $$c = x + y$$ với $$x, y, z > 0$$.

Thay vào và thực hiện biến đổi, ta có bất đẳng thức đã cho tương đương với

$$xy^3 + yz^3 + zx^3 \ge xyz(x + y + z). \tag{2}$$

Áp dụng bất đẳng thức Cauchy–Schwarz ta có

$$(xy^3 + yz^3 + zx^3)(z + x + y) \ge xyz(y + z + x)^2.$$

Với dấu bằng xảy ra khi $$xyz^3 = yzx^3 = zxy^3$$. Tức là dấu bằng xảy ra khi và chỉ khi $$x = y = z$$. Vậy dấu bằng xảy ra ở bất đẳng thức ban đầu khi và chỉ khi tam giác đã cho là tam giác đều.

Trong lời giải này, mấu chốt là sử dụng phép thế $$a = y + z$$, $$b = z + x$$, $$c = x + y$$ (được gọi là phép thế Ravi, khi đi thi vào năm 1983, chúng tôi chưa hề biết đến phép thế này) để đưa bất đẳng thức (1) chỉ đúng với $$a, b, c$$ là ba cạnh của một tam giác về bất đẳng thức (2) đúng với mọi $$x, y, z > 0$$, tức là giải quyết được khó khăn về điều kiện ràng buộc.

**Lời giải của Bernhard Leeb:** Không mất tính tổng quát ta có thể giả sử $$a = \max\{a, b, c\}$$. Khi đó ta có:

$$a^2 b(a - b) + b^2 c(b - c) + c^2 a(c - a) = a(b + c - a)(b - c)^2 + b(a - b)(a - c)(a + b - c) \ge 0.$$

Ta có điều phải chứng minh.

Lời giải này chính tay Bernhard Leeb đã viết cho tôi trên một tấm bưu thiếp. Tiếc là qua nhiều năm với nhiều lần di chuyển, tôi không còn giữ được tấm bưu thiếp quý đó mà chỉ nhớ lời giải cùng những kỷ niệm về người bạn trong ký ức của mình.

IMO 1983 đã qua được gần 40 năm. Chúng tôi, những cô cậu bé 17, 18 tuổi hồi đó giờ đã thành U60. Nhiều thầy giáo của chúng tôi đã ra đi: Lê Đình Thịnh, Phan Đức Chính, Nguyễn Đăng Phất, Lê Hải Châu,... Bài viết này như muốn lưu giữ lại những kỷ niệm về họ, những kỷ niệm về một thời vô tư lự ngày xưa của chúng tôi.

Và trước khi đến với loạt bài chính, chúng tôi cũng gửi tặng đến bạn đọc một món quà khác, một chứng minh tuyệt vời cho bất đẳng thức Cauchy từ tác giả quen thuộc Nguyễn Lê Anh:

Nếu $$0 < a < a' < b' < b$$ và $$a + b = a' + b'$$ thì $$ab - a'b' = (a - a')(b - b') + (a'/b' - a/b)bb' < 0$$.

Ký hiệu $$Z$$ là trung bình cộng của $$n$$ số dương. Nếu các số không phải tất cả bằng $$Z$$ thì sẽ tìm được một số lớn hơn và một số nhỏ hơn $$Z$$. Giả sử đấy là $$a < Z < b$$. Thay chúng bằng 2 số mới $$a' < b'$$ với tổng không đổi $$a + b = a' + b'$$ nhưng một trong hai số mới là $$Z$$. Khi ấy, do $$ab < a'b'$$ mà tích của $$n$$ số dương sẽ tăng lên. Sau không quá $$n - 1$$ lần thay các số đều bằng nhau và bằng $$Z$$, và khi ấy chúng ta có được chứng minh bất đẳng thức Cauchy.

Và bây giờ, mời bạn đọc đến với Epsilon 21!
