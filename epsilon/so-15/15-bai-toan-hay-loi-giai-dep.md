---
layout: epsilon_article
issue_slug: "so-15"
slug: "15-bai-toan-hay-loi-giai-dep"
section: "Bài toán hay - Lời giải đẹp"
title: "Bài toán hay - Lời giải đẹp"
author: "Nguyễn Duy Liên"
pages: "154–156"
year: 2019
lang: vi
permalink: /epsilon/so-15/bai-toan-hay-loi-giai-dep/
---

*Nguyễn Duy Liên (Trường THPT Chuyên Vĩnh Phúc)*

## Giới thiệu

Chuyên mục này được lấy cảm hứng từ bài viết của thầy Nguyễn Duy Liên ở số báo trước về bài toán số 6 trong kỳ thi IMO 2001 với 5 cách giải khác nhau. Mục này sẽ để dành viết về những bài toán hay, lời giải đẹp và những câu chuyện thú vị xung quanh những bài toán và lời giải đó.

Tên của chuyên mục được mượn từ tên của một nhóm những người yêu toán trên Facebook do anh Nguyễn Văn Lợi sáng lập *"Bài toán hay – Lời giải đẹp – Đam mê toán học"*. Chuyên mục ghi nhận các đề cử của bạn đọc và sẽ chọn đăng mỗi kỳ 1, 2 bài toán.

Số này chúng ta sẽ gặp lại thầy Nguyễn Duy Liên với một bài viết của thầy nói về lời giải của một bài toán số học của Bulgaria.

Giải được bài toán Số học hay và khó, ta đã cảm thấy thích thú rồi. Nhưng nếu một bài toán Số học hay và khó mà giải được bằng nhiều cách mà từ đó ta có thể giải được, hay tạo ra một số bài toán cùng lớp bài toán đó thì niềm vui còn nhân lên nhiều lần. Bài viết này, tôi xin giới thiệu với các bạn 2 cách giải cho bài toán số 6 về Số học khá hay và khó trong kỳ thi Olympic Toán học Bulgarian 2005. Chúng ta cùng bắt đầu với bài toán đó nhé.

> **Bài toán.** Gọi $$a, b, c$$ là các số nguyên dương sao cho $$ab$$ chia hết $$c(c^2 - c + 1)$$ và $$a + b$$ chia hết cho $$c^2 + 1$$. Chứng minh rằng các tập hợp $$\{a, b\}$$ và $$\{c, c^2 - c + 1\}$$ trùng nhau.

**Lời giải 1.** Trước hết ta chứng minh bổ đề sau:

**Bổ đề.** Nếu $$x, y$$ và $$n$$ là các số nguyên dương sao cho $$\frac{xy}{x + y} > n$$, thì

$$\frac{xy}{x + y} \geqslant n + \frac{1}{n^2 + 2n + 2}.$$

Đẳng thức xảy ra khi và chỉ khi $$\{x, y\} = \{n + 1, n^2 + n + 1\}$$.

Vì $$xy > n(x + y)$$ nên tồn tại $$r \in \mathbb{Z}^+$$ sao cho $$xy = n(x + y) + r$$, hay là

$$(x - n)(y - n) = n^2 + r. \qquad (1)$$

Lại có $$xy > n(x + y) > nx$$, cho nên $$x > n$$, tương tự $$y > n$$. Tiếp tục đặt

$$x = n + d_1, \quad y = n + d_2, \quad d_1, d_2 \in \mathbb{Z}^+.$$

Từ $$(1)$$ suy ra $$d_1 d_2 = n^2 + r$$. Chú ý rằng với $$A \in \mathbb{Z}^+$$ thì $$\frac{r}{A + r} \geqslant \frac{1}{A + 1}$$, và

$$d_1 + d_2 \leqslant 1 + d_1 d_2 \leqslant 1 + n^2 + r.$$

Do đó

$$\frac{xy}{x + y} = \frac{n^2 + d_1 d_2 + n(d_1 + d_2)}{2n + d_1 + d_2} = n + \frac{r}{2n + d_1 + d_2} \geqslant n + \frac{r}{2n + n^2 + 1 + r} \geqslant n + \frac{1}{n^2 + 2n + 2}.$$

Bổ đề được chứng minh.

Trở lại bài toán, đặt $$c(c^2 - c + 1) = pab$$, $$a + b = q(c^2 + 1)$$ và $$x = pqa$$, $$y = pqb$$ với $$p, q \in \mathbb{Z}^+$$, ta được

$$\frac{c(c^2 - c + 1)}{c^2 + 1} = \frac{pqab}{a + b} = \frac{xy}{x + y}.$$

Khi đó

$$\frac{xy}{x + y} = c - \frac{c^2}{c^2 + 1} = c - 1 + \frac{1}{c^2 + 1},$$

suy ra $$\frac{xy}{x + y} > c - 1$$. Đến đây áp dụng bổ đề ta được

$$\frac{xy}{x + y} \geqslant c - 1 + \frac{1}{(c - 1)^2 + 2(c - 1) + 2} = c - 1 + \frac{1}{c^2 + 1}.$$

Vì $$c$$ và $$c^2 - c + 1$$ nguyên tố cùng nhau đồng thời $$x = pqa$$, $$y = pqb$$ cho nên $$p = q = 1$$. Do đó $$\{a, b\} = \{c, c^2 - c + 1\}$$, bài toán được chứng minh. $$\square$$

**Lời giải 2.** Giả sử $$a \leqslant b$$ và đặt $$a + b = k(c^2 + 1)$$, $$k \in \mathbb{Z}^+$$, suy ra

$$b = k(c^2 + 1) - a \geqslant a,$$

hay là

$$a \leqslant \frac{k(c^2 + 1)}{2}.$$

Lại có $$c(c^2 - c + 1) \,\vdots\, ab$$, cho nên $$ab = a[k(c^2 + 1) - a] \leqslant c(c^2 - c + 1)$$. Xét hàm số

$$f(x) = x[k(c^2 + 1) - x], \quad x \in \left(-\infty, \frac{k(c^2 + 1)}{2}\right],$$

ta thấy $$f(x)$$ là hàm số đồng biến và $$\frac{k(c^2 + 1)}{2} \geqslant c$$, cả hai số $$a, c$$ đều thuộc khoảng $$\left(-\infty, \frac{k(c^2 + 1)}{2}\right]$$.

Nếu $$a > c$$ thì

$$a[k(c^2 + 1) - a] = f(a) > f(c) = c[k(c^2 + 1) - c] \geqslant c(c^2 - c + 1), \quad \text{vô lý.}$$

Do đó $$a \leqslant c$$ và

$$b \mid [bc - kc(c^2 - c + 1)] = c[k(c^2 + 1) - a] - kc(c^2 - c + 1) = kc^2 - ac.$$

Suy ra $$b \leqslant kc^2 - ac$$, nếu $$kc^2 - ac > 0$$ nhưng

$$b = k(c^2 + 1) - a > kc^2 - a \geqslant kc^2 - ac \geqslant kc^2 - c^2 \geqslant 0, \quad \text{vô lý.}$$

Vậy để xảy ra các điều trên thì $$kc^2 - ac = 0$$, suy ra $$a = kc \leqslant c$$, do đó $$k = 1$$ và $$a = c$$. Vì thế $$b = k(c^2 + 1) - a = c^2 + 1 - c$$, ta có điều phải chứng minh. $$\square$$

Hai lời giải trên cho ta vẻ đẹp của mỗi lời giải: lời giải 1 là một sự kết hợp nhuần nhuyễn giữa bất đẳng thức số học, sự trù mật của các tập số tự nhiên và tính chất số học; lời giải 2 cho ta một sự kết hợp tinh tế về giải tích — việc xây dựng hàm số và tính đơn điệu của nó — với các tính chất chia hết của tập số nguyên dương. Ngoài hai cách giải trên, các bạn cùng tôi tiếp tục đi tìm những lời giải mới, có thể cho những bài hay và khó trong vốn bài của bạn. Cứ như tôi thiết nghĩ đã mới khi trong đời ta đạt được các lời giải thật ngắn, đẹp và đắt. Nên ta vẫn trân trọng những lời giải của cá nhân tuy có dài dòng chút đỉnh với phương châm *"Cách giải này dài với bài này nhưng sẽ ngắn với bài khác"*.
