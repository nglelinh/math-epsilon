---
layout: epsilon_article
issue_slug: "so-23"
slug: "10-ve-bai-toan-croatia-tst-2011"
section: "Toán học & Olympic"
title: "Về bài toán Croatia TST 2011"
author: "Nguyễn Song Minh"
pages: "83–89"
year: 2023
lang: vi
permalink: /epsilon/so-23/ve-bai-toan-croatia-tst-2011/
---

*Nguyễn Song Minh*

**Giới thiệu.** Bài viết này có nội dung viết về khái niệm ước số chung lớn nhất của hai số hữu tỷ, đồng thời cũng xây dựng khái niệm về hai số hữu tỷ nguyên tố cùng nhau, mở rộng từ các khái niệm tương ứng trên tập số nguyên, xuất phát từ việc tác giả cố gắng tìm kiếm một lời giải trực diện và tự nhiên cho một bài toán thi Olympic.

***

Trong bài viết, tôi ký hiệu tập các số nguyên tố là $$\mathbb{P}$$, còn để thay cho diễn đạt "hai số hữu tỷ $$x$$ và $$y$$ nguyên tố cùng nhau", tôi sẽ sử dụng ký hiệu $$x \perp y$$.

## 1. Mở đầu

Những vấn đề tôi nói đến ở bài viết này bắt đầu từ bài toán trong đề thi Croatia, như sau:

**Bài toán 1 (Croatia TST 2011).** Cho $$a, b$$ là các số nguyên lớn hơn $$1$$ và nguyên tố cùng nhau. Dãy $$(x_n)_{n \in \mathbb{N}}$$ cho bởi công thức truy hồi $$x_0 = a, x_1 = b$$ và với mỗi số tự nhiên $$n$$ thì

$$x_{n+2} = \frac{x_{n+1}^2 + x_n^2}{x_{n+1} + x_n}.$$

Chứng minh rằng nếu $$n \in \mathbb{N}$$ và $$n \ge 2$$, thì $$x_n$$ sẽ không là số nguyên.

Khi tiếp cận hòng xử lý bài toán này, tôi tin là nhiều bạn sẽ giống tôi, đó là nghĩ đến việc chứng minh khẳng định ở bài toán bằng phép quy nạp. Đó thực sự là một suy nghĩ rất tự nhiên. Và ở bước đầu tiên (kiểm tra với $$n = 2$$), thì quả thực dễ dàng, cụ thể là như sau:

Với $$n = 2$$, từ cách cho dãy số, ta có ngay

$$x_2 = \frac{a^2 + b^2}{a + b}.$$

Bởi vì $$a \perp b$$, nên ta có $$(a + b) \perp a$$ và $$(a + b) \perp b$$ cho ta $$(a + b) \perp ab$$, hệ dẫn đến

$$\gcd(a + b, 2ab) \le 2.$$

Đặt $$\gcd(a + b, 2ab) = d$$, từ $$a^2 + b^2 = (a + b)^2 - 2ab$$ ta có được

$$\gcd(a + b, a^2 + b^2) = \gcd(a + b, -2ab) = d.$$

Và do đó sẽ khả diễn $$a^2 + b^2 = du, a + b = dv$$ trong đó $$u, v \in \mathbb{N}^*$$ và $$u \perp v$$. Như thế, $$x_2$$ được viết ở dạng tối giản là $$\frac{u}{v}$$. Vì $$d \le 2, a > 1, b > 1$$, nên $$x_2$$ không thể là số nguyên, do

$$v = \frac{a + b}{d} \ge \frac{a + b}{2} > 1.$$

Với $$n > 2$$, lại một suy nghĩ rất tự nhiên xảy đến, là ta sẽ gán thế tương ứng vai trò của các số $$a$$ và $$b$$ thay cho $$x_n$$ và $$x_{n+1}$$. Có điều là làm như vậy, thì bế tắc sinh ra. Bởi vì các khái niệm về $$\gcd$$ hay sự nguyên tố cùng nhau của chúng ta, lúc này đang bị phong kín trong "vòm trời" các số nguyên. Trong khi đó, ta đã kiểm định được $$x_2$$ không là số nguyên, cũng như điều cần chứng minh của chúng ta là $$x_n$$ không nguyên với mỗi $$n > 1$$. Vậy ta có thể quy hàng, từ bỏ con đường đó để tìm một lối giải quyết khác cho bài toán? Tuy nhiên với một hướng suy nghĩ trực diện và ngoan cường hơn, thì chính bế tắc ấy sinh ra nhu cầu mở rộng các khái niệm về ước chung lớn nhất ($$\gcd$$) và sự nguyên tố cùng nhau, từ $$\mathbb{Z}$$ lên $$\mathbb{Q}$$.

## 2. GCD và sự nguyên tố cùng nhau trên $$\mathbb{Q}$$

Ta sẵn biết là với $$a \in \mathbb{Z}$$ thì $$\gcd(a, 0) = a$$, còn với $$a, b \in \mathbb{Z} \setminus \{0\}$$, thì $$\gcd(a, b)$$ là số nguyên dương $$d$$ lớn nhất đồng thời là ước của cả $$a$$ và $$b$$. Đã sẵn có một số tính chất cơ bản sau:

- $$i_1$$. Với $$a, b, k \in \mathbb{Z}$$ thì $$\gcd(ka, kb) = \lvert k\rvert \gcd(a, b)$$.
- $$i_2$$. Với $$a, b, k \in \mathbb{Z}$$ thì $$\gcd(a + kb, b) = \gcd(a, b)$$.
- $$i_3$$. Với $$a, b \in \mathbb{Z}$$ và $$\gcd(a, b) = d$$ khi đó sẽ tồn tại $$k, l \in \mathbb{Z}$$ để viết được $$d = ka + lb$$.
- $$i_4$$. Với $$a, b \in \mathbb{Z}$$ và $$\gcd(a, b) = d$$, lúc ấy sẽ tồn tại $$u, v \in \mathbb{Z}$$ thỏa mãn $$\gcd(u, v) = 1$$ và $$a = du, b = dv$$.

Cũng nhắc lại ở đây là nếu $$u, v \in \mathbb{Z}$$ thỏa mãn $$\gcd(u, v) = 1$$ ta sẽ nói $$u$$ và $$v$$ là nguyên tố cùng nhau, và sử dụng ký hiệu $$u \perp v$$, để nhắc đến thêm vài tính chất đáng chú ý sau:

- $$i_5$$. Với $$a, b \in \mathbb{Z}$$ thì $$a \perp b$$ khi và chỉ khi tồn tại $$k, l \in \mathbb{Z}$$ thỏa mãn $$ka + lb = 1$$.
- $$i_6$$. Với $$a, b, c \in \mathbb{Z}$$ thì $$a \perp b, a \perp c$$ khi và chỉ khi $$a \perp bc$$. Hệ quả là chúng ta có $$a \perp b$$ khi và chỉ khi $$a^m \perp b^n$$ với mọi cặp số nguyên dương $$(m, n)$$.

Với mỗi số nguyên $$a$$ khác $$0$$ cho trước, nếu sắp các số nguyên tố thành dãy $$(p_j)_{j \in \mathbb{N}^*}$$ tăng ngặt, thì từ định lý cơ bản của Số Học chúng ta thấy là sẽ tồn tại duy nhất một bộ số tự nhiên $$(k_j)_{j \in \mathbb{N}^*}$$, trong đó hầu hết $$k_j = 0$$ chỉ khác $$0$$ với hữu hạn chỉ số $$j$$, để khả diễn

$$a = \pm \prod_{j \in \mathbb{N}^*} p_j^{k_j}.$$

Với $$a \in \mathbb{Z}$$ cho trước, các số mũ $$k_j$$ ở biểu diễn ở trên được xác định duy nhất theo mỗi chỉ số $$j$$, và ta ký hiệu là $$v_{p_j}(a)$$, để có thể viết lại biểu diễn phía trên trở thành

$$a = \pm \prod_{p \in \mathbb{P}} p^{v_p(a)}.$$

Vậy, nếu cố định một số nguyên tố $$p$$ cùng quy ước $$v_p(0) = \infty$$, ta xác lập được hàm

$$v_p : \mathbb{Z} \to \mathbb{N} \cup \{\infty\},\quad x \mapsto v_p(x).$$

Hàm $$v_p$$ vừa xây dựng giúp chúng ta kiểm nghiệm nhiều tính chất Số Học thông qua các đánh giá. Chẳng hạn, với $$a, b \in \mathbb{Z}$$ thì $$a \mid b$$ khi và chỉ khi bất đẳng thức $$v_p(a) \le v_p(b)$$ đúng với mọi số nguyên tố $$p$$. Và ngay từ điều đó, ta có được thêm tính chất sau về $$\gcd$$:

- $$i_8$$. Với $$a, b \in \mathbb{Z}$$ thì
  $$\gcd(a, b) = \prod_{p \in \mathbb{P}} p^{\min\{v_p(a), v_p(b)\}}.$$

Chính tính chất vừa có được là một con đường cho ta xây dựng các khái niệm về $$\gcd$$, hay sự nguyên tố cùng nhau ở trên $$\mathbb{Q}$$. Ta để ý là nhờ dạng biểu diễn số nguyên như đã nêu, cùng với việc luôn viết được số hữu tỷ duy nhất ở dạng tối giản (với mẫu số là nguyên dương). Lúc này, nếu cho trước $$r \in \mathbb{Q} \setminus \{0\}$$ tùy ý, sẽ khả diễn

$$r = \pm \prod_{p \in \mathbb{P}} p^{v_p(r)}.$$

Ở đây, các số mũ $$v_p(r)$$ là các số nguyên, hầu hết là bằng $$0$$ trừ hữu hạn. Với chú ý về các phép toán với $$\infty$$, thì lấy $$r, s \in \mathbb{Q}$$ bất kỳ, ta có được các tính chất cơ bản sau đây:

- Số hữu tỷ $$r$$ là số nguyên khi và chỉ khi $$v_p(r) \ge 0$$ với mọi $$p \in \mathbb{P}$$.
- $$v_p(rs) = v_p(r) + v_p(s)$$ với mọi $$p \in \mathbb{P}$$, hệ quả là $$v_p(r^n) = n v_p(r)$$ với $$n \in \mathbb{N}^*$$.
- $$v_p(r \pm s) \ge \min\{v_p(r), v_p(s)\}$$ và dấu "=" đạt được khi $$v_p(r) \ne v_p(s)$$.

Và ta có các định nghĩa về $$\gcd$$ cũng như sự nguyên tố cùng nhau ở trên $$\mathbb{Q}$$ như sau:

**Định nghĩa.** Cho $$r, s$$ là các số hữu tỷ khác $$0$$ nào đó, ước chung lớn nhất của chúng sẽ là một số hữu tỷ dương ký hiệu là $$\gcd(r, s)$$, và được xác định bởi quy tắc sau:

$$\gcd(r, s) = \prod_{p \in \mathbb{P}} p^{\min\{v_p(r), v_p(s)\}}.$$

Ta sẽ nói $$r$$ và $$s$$ là nguyên tố cùng nhau, và viết $$r \perp s$$ nếu với $$p \in \mathbb{P}$$ tùy ý có $$\min\{v_p(r), v_p(s)\} \le 0$$.

Lúc này nếu kết hợp quy ước là $$\gcd(r, 0) = r$$ với mỗi $$r \in \mathbb{Q}$$, các tính chất của $$v_p$$ nói ở trên, cùng các quy tắc cơ bản khi xác định $$\min, \max$$ chúng ta sẽ có ngay các tính chất sau:

- $$j_1$$. Với $$a, b, k \in \mathbb{Q}$$ thì $$\gcd(ka, kb) = \lvert k\rvert \gcd(a, b)$$.
- $$j_2$$. Với $$a, b \in \mathbb{Q}, k \in \mathbb{Z}$$ thì $$\gcd(a + kb, b) = \gcd(a, b)$$.
- $$j_3$$. Với $$a, b \in \mathbb{Q}$$ và $$\gcd(a, b) = d$$ khi đó sẽ phải tồn tại $$k, l \in \mathbb{Z}$$ để viết được $$d = ka + lb$$.
- $$j_4$$. Với $$a, b \in \mathbb{Q}$$ và $$\gcd(a, b) = d$$, lúc ấy sẽ tồn tại $$u, v \in \mathbb{Z}$$ thỏa mãn $$\gcd(u, v) = 1$$ và $$a = du, b = dv$$.
- $$j_5$$. Với $$a, b \in \mathbb{Q}$$ thì $$a \perp b$$ khi và chỉ khi tồn tại $$k, l \in \mathbb{Z}$$ thỏa mãn $$ka + lb = 1$$.
- $$j_6$$. Với $$a, b, c \in \mathbb{Q}$$ thì $$a \perp b, a \perp c$$ khi và chỉ khi $$a \perp bc$$. Hệ quả là chúng ta có $$a \perp b$$ khi và chỉ khi $$a^m \perp b^n$$ với mọi cặp số nguyên dương $$(m, n)$$.

Ta thấy rằng, các khái niệm mới mở rộng từ $$\mathbb{Z}$$ lên $$\mathbb{Q}$$ vẫn giữ y nguyên được hệ thống các tính chất như cũ. Và bây giờ, ta sẽ áp dụng vào việc xử lý bài toán đưa ra từ đầu bài viết.

**Lời giải bài toán Croatia TST 2011.** Ta sẽ đi chứng minh là với $$s, t \in \mathbb{Q}_{>0}$$ thỏa mãn $$s \perp t$$ thì $$\frac{s^2 + t^2}{s + t} \perp s$$ và $$\gcd(s^2 + t^2, s + t) \le 2$$. Thật vậy, nếu như không xảy ra $$\frac{s^2 + t^2}{s + t} \perp s$$, thì nghĩa là phải tồn tại $$p \in \mathbb{P}$$ để

$$\min\left\{v_p\left(\frac{s^2 + t^2}{s + t}\right), v_p(s)\right\} > 0.$$

Từ $$v_p(s) > 0$$ và $$s \perp t$$, ta có $$v_p(t) \le 0$$, lúc đó có

$$v_p(s^2 + t^2) = v_p(t^2),\quad v_p(s + t) = v_p(t).$$

Cho ta ngay mâu thuẫn là

$$0 < v_p\left(\frac{s^2 + t^2}{s + t}\right) = v_p(s^2 + t^2) - v_p(s + t) = v_p(t^2) - v_p(t) = v_p(t) \le 0.$$

Vậy là đã có được $$\frac{s^2 + t^2}{s + t} \perp s$$. Chúng ta lấy $$p \in \mathbb{P}, p > 2$$ tùy ý, nếu như có $$\min\{v_p(s^2 + t^2), v_p(s + t)\} > 0$$, lúc này thì do là $$0 < v_p(s + t)$$ cho nên ta thấy rằng $$v_p(s) > 0$$ khi và chỉ khi $$v_p(t) > 0$$. Nhưng điều đó không thể xảy ra được, do $$s \perp t$$, vậy có nghĩa $$v_p(s) < 0, v_p(t) < 0$$. Và đánh giá đó lại kéo theo $$v_p(2st) < 0 < v_p((s + t)^2)$$ để mà có mâu thuẫn là

$$0 < v_p(s^2 + t^2) = v_p((s + t)^2 - 2st) = v_p(2st) < 0.$$

Lý lẽ vừa rồi cho thấy là cứ với $$p$$ là số nguyên tố lẻ, thì

$$\min\{v_p(s^2 + t^2), v_p(s + t)\} \le 0. \qquad (*)$$

Ta chỉ còn cần chỉ ra $$\min\{v_2(s^2 + t^2), v_2(s + t)\} \le 1$$. Thật vậy, nếu điều đó là sai, ta lại sẽ có ngay $$v_2(s + t) \ge 2$$, và từ $$s \perp t$$ ta lại có $$v_2(s) \le 0, v_2(t) \le 0$$. Và nhận thấy

$$v_2(2st) = 1 + v_2(s) + v_2(t) \le 1 < 2v_2(s + t) = v_2((s + t)^2).$$

Để lại có mâu thuẫn là

$$1 < v_2(s^2 + t^2) = v_2((s + t)^2 - 2st) = v_2(2st) \le 1.$$

Vậy $$\min\{v_2(s^2 + t^2), v_2(s + t)\} \le 1$$ kết hợp với $$(*)$$ có $$\gcd(s^2 + t^2, s + t) \le 2$$. Nói khác đi, nhận xét ở phía đầu lời giải đã được khẳng định.

Bây giờ do $$x_0 = a, x_1 = b, a \perp b$$, từ nhận xét có $$x_2 \perp x_1, \gcd(x_1^2 + x_2^2, x_1 + x_2) \le 2$$. Bằng phép quy nạp toán học kết hợp nhận xét, với mỗi số nguyên dương $$n$$ ta có được

$$x_{n+1} \perp x_n,\quad \gcd(x_n^2 + x_{n+1}^2, x_n + x_{n+1}) \le 2.$$

Lấy ra $$n \in \mathbb{N}$$ tùy ý, đặt $$\gcd(x_n^2 + x_{n+1}^2, x_n + x_{n+1}) = \delta$$, ta sẽ có $$u, v \in \mathbb{N}^*, u \perp v$$ để khả diễn

$$x_n^2 + x_{n+1}^2 = u\delta,\quad x_n + x_{n+1} = v\delta.$$

Lúc này $$x_{n+2}$$ là số hữu tỷ viết ở dạng tối giản là $$\frac{u}{v}$$, trong đó

$$v = \frac{x_n + x_{n+1}}{\delta} \ge \frac{x_n + x_{n+1}}{2}.$$

Lại dễ dàng thấy rằng do $$a, b$$ đều lớn hơn $$1$$, nên $$x_k > 1$$ với mọi $$k \in \mathbb{N}$$, cho ta $$v > 1$$. Nói khác đi $$x_{n+2}$$ không thể là một số nguyên. Và từ đó, ta có được lời giải cho bài toán.

## 3. Vĩ thanh

Bài toán vừa được xử lý, nghe nói còn có một cách giải khác rất ngắn, cụ thể cái "rất ngắn" đấy thế nào, thì tôi lại không quan tâm. Một vấn đề nữa ở đây, đó là xây dựng khái niệm $$\gcd$$ hay quan hệ nguyên tố cùng nhau trên $$\mathbb{Q}$$ như đã để làm gì, hay chỉ để giải quyết một bài toán vốn sẵn lời giải? Đấy, lại cũng là một thứ tôi càng không quan tâm. Bởi từ lâu, tôi không muốn tìm những phương pháp có tính công nghiệp, giúp giải một lớp dạng các bài toán giời ơi đất hỡi gây áp lực hàng ngày. Sau khi nghĩ ra cách xử lý này, tôi hồi tưởng đến chuyện Tartaglia đã nghĩ ra việc lấy căn số âm hòng giải các phương trình bậc ba. Rõ ràng ở thời buổi của Tartaglia, khi mà người ta chưa xây dựng trường phức chặt chẽ, thì hành động của ông ấy là phiêu lưu. Và sau này, rõ ràng giá trị của ý tưởng "liều lĩnh" kia của Tartaglia, không phải chỉ là việc giải phương trình bậc ba, mà là khai sinh ra Giải Tích Phức, một môn học nhiều ý nghĩa. Câu chuyện đấy, phần nào, cũng giống như Galois đã khai sinh ra lý thuyết nhóm. Ở vai trò của một giáo viên dạy toán, tôi tự xác định với bản thân bổn phận hướng lái giúp học trò tiếp cận những tư tưởng hiện đại và mạnh mẽ hơn.

Để kết thúc bài viết, tôi xin tổng quát bài toán ban đầu như sau:

**Bài toán.** Cho $$a, b$$ là các số nguyên lớn hơn $$1$$ và nguyên tố cùng nhau. Với $$m$$ là một số nguyên dương, xét dãy $$(x_n)_{n \in \mathbb{N}}$$ cho bởi $$x_0 = a, x_1 = b$$ và với mọi số tự nhiên $$n$$ thì

$$x_{n+2} = \frac{x_n^m + x_{n+1}^m}{x_n + x_{n+1}}.$$

Tìm tất cả các số nguyên dương $$m$$, sao cho $$x_n \in \mathbb{Z}$$ với mỗi $$n \in \mathbb{N}$$.
