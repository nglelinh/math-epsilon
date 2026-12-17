---
layout: epsilon_article
issue_slug: "so-11"
slug: "02-giai-toan-cung-ban"
section: "Giải toán cùng bạn"
title: "Giải toán cùng bạn"
author: "Hà Huy Khoái"
pages: "6–8"
year: 2016
lang: vi
permalink: /epsilon/so-11/giai-toan-cung-ban/
---

*Hà Huy Khoái (Hà Nội)*

*Lời tựa: Trình bày lời giải của một bài toán khi ta đã biết lời giải không phải là khó. Nhưng trình bày thế nào để người đọc hiểu được lối suy nghĩ dẫn dắt đến lời giải đó luôn là rất khó. Và đó thực sự mới là điều mà ta cần học. Vì suy cho cùng, không thể học thuộc hết tất cả các lời giải. Cái mà ta có thể học, đó là những suy luận có lý dẫn dắt ta đến với lời giải. Số 11 của Epsilon xin giới thiệu với độc giả một bài toán như thế với sự dẫn dắt của thầy Hà Huy Khoái.*

Cái khó nhất của mỗi người khi đứng trước bài toán là tìm phương pháp gì để giải quyết? Không ai “mách” cho bạn là với bài đó, cần dùng phương pháp gì (trừ những bài tập “minh hoạ” cuối mỗi chương sách). Những cuốn sách bài tập (với đề ra, lời giải hoàn chỉnh) nhiều khi không cho ta biết làm thế nào mà tác giả tìm ra cách giải đó. Dù đã hiểu lời giải, thậm chí đã nhớ lời giải, vẫn chưa thể nói là đã hiểu bài toán nếu chưa trả lời được câu hỏi trên. Và nếu gặp lại bài toán đó, nhưng với cách phát biểu khác, bạn có thể vẫn tưởng như gặp nó lần đầu.

Những điều nói trên đây gợi cho tôi ý định viết một cuốn sách bài tập, nhưng trong đó không có sẵn những lời giải đẹp đẽ, mà bạn đọc cùng với tác giả lần mò cùng nhau để tìm cách giải quyết. Để làm ví dụ cho việc đó, mà tôi nghĩ là cần thiết khi giảng dạy, tôi chọn ra đây (chưa thể gọi là “chọn lọc”, vì không có đủ thời gian) một số bài toán thuộc những loại khác nhau, và thuộc những phần mà theo tôi chưa được giảng dạy nhiều ở THPT (chuyên).

Tôi sẽ cố gắng bổ sung để đến khi có thể hoàn thành một cuốn sách bài tập theo cách đó.

Ta hãy bắt đầu từ bài toán sau đây, mà theo kinh nghiệm cá nhân, “độ khó” của nó tương đương với bài ra trong kỳ thi học sinh giỏi toàn quốc môn toán (có thể không là bài khó nhất, nhưng không là bài dễ nhất).

**Ví dụ.** Cho $$p$$ là số nguyên tố lẻ. Hãy xây dựng dãy $$\{a_n\} \in \mathbb{N}$$ sao cho $$\forall n$$, $$a_n$$ là số nguyên không âm nhỏ nhất khác với những số trước đó của dãy, và $$a_0, a_1, \dots, a_n$$ không chứa bất kì cấp số cộng khác hằng nào có $$p$$ số hạng.

Bài ra chưa hề cho thấy có cách gì tiếp cận lời giải. Vậy thì cách duy nhất trong trường hợp này là thử tính những số hạng đầu tiên.

Từ bài ra, rõ ràng ta có

$$
\begin{cases}
a_0 = 0 \\
a_1 = 1 \\
\dots \\
a_{p-2} = p - 2
\end{cases}
$$

Dễ thấy $$a_{p-1} \neq p - 1$$, và dãy được tiếp tục như sau:

$$
\begin{cases}
a_{p-1} = p \\
a_p = p + 1 \\
\dots \\
a_{2p-3} = 2p - 2
\end{cases}
$$

Tiếp theo sẽ phải là $$a_{2p-2} = 2p$$. Như vậy, ta cứ “tuần tự” cộng thêm một đơn vị, nhưng chỉ được làm điều đó với từng đoạn $$p - 1$$ số hạng.

Thử nghĩ lại, ta từng gặp điều gì tương tự? “Sau $$p - 1$$ thì phải thay đổi?” Điều này gợi ý cho ta để giải quyết bài toán, có thể cần sử dụng cơ số $$p - 1$$. Tất nhiên, đây chỉ là một phỏng đoán về hướng đi. Cần phải kiểm nghiệm.

Xét các số hạng đã cho viết trong cơ số $$p - 1$$. Từ $$a_0$$ đến $$a_{p-2}$$ thì $$a_k = k$$. Tất nhiên, nếu viết trong cơ số $$\ge p - 1$$ thì $$k = k$$, với $$k = 0, 1, \dots, p - 2$$. Nhưng khi viết $$p - 1$$ trong cơ số $$p - 1$$, ta được $$p - 1 = 10$$, trong khi $$a_{p-1} = p$$. Số $$10$$ chỉ bằng $$p$$ nếu xem nó là số trong cơ số $$p$$.

Tiếp tục với những số đã viết trên đây, ta dự đoán quy luật: $$a_n$$ nhận được bằng cách viết $$n$$ trong cơ số $$p - 1$$ và đọc nó trong cơ số $$p$$.

Xét dãy $$B = \{b_n\}$$, $$n = 0, 1, \dots$$, mà $$b_n$$ nhận được bằng cách viết $$n$$ trong cơ số $$p - 1$$, đọc trong cơ số $$p$$. Ta hy vọng rằng, đây chính là dãy cần tìm.

**Nhận xét 1.** Số $$b \in B$$ khi và chỉ khi nếu viết $$b$$ trong cơ số $$p$$ thì $$b$$ không chứa chữ số $$p - 1$$.

Điều này là rõ ràng từ định nghĩa dãy $$\{b_n\}$$.

**Nhận xét 2.** Trong $$B$$ không có cấp số cộng nào gồm $$p$$ phần tử.

Thật vậy, giả sử $$\exists a, d \in \mathbb{N}$$ sao cho

$$a, a + d, \dots, a + (p - 1)d \in B.$$

Cần suy ra mâu thuẫn, tức là cần chứng minh rằng trong các số trên có số không thuộc $$B$$, tức là số chứa chữ số $$\equiv (p - 1) \pmod{p}$$.

Tất nhiên điều này dẫn đến việc cần chứng minh tồn tại $$i$$ mà các chữ số thứ $$i$$ của các số trên đây lập thành một hệ thặng dư đầy đủ modulo $$p$$.

Giả sử $$a = \overline{a_1 a_2 \cdots a_m}$$ và $$d = \overline{d_1 d_2 \cdots d_m}$$. Giả sử $$i$$ là chữ số khác $$0$$ đầu tiên của $$d$$ tính từ phía bên phải:

$$d = \overline{d_1 d_2 \cdots d_i \underbrace{00\cdots 0}_{k \text{ số}}}, \quad \text{với } d_i \neq 0.$$

Khi đó nếu $$a + kd = \overline{c_1 c_2 \cdots c_i \cdots c_n}$$, thì $$c_i \equiv a_i + k \cdot d_i \pmod{p}$$. Do $$p$$ là số nguyên tố, $$k$$ và $$d_i$$ nhỏ hơn $$p$$ nên $$a_i + kd_i$$, $$k = 0, 1, \dots, p - 1$$ lập thành hệ thặng dư đầy đủ modulo $$p$$, tức là tồn tại $$k$$ để $$a + kd$$ có chữ số (thứ $$i$$ từ phải sang) bằng $$p - 1$$.

Để kết thúc, ta chứng minh $$a_n = b_n$$ với mọi $$n$$. Ta có $$a_0 = b_0$$. Giả sử $$a_k = b_k$$ với $$k = 0, 1, 2, \dots, n - 1$$. Theo định nghĩa dãy $$a_n$$ ta có $$a_n \le b_n$$.

Nếu $$a_n \in B$$ thì $$a_n$$ không thể nhỏ hơn $$b_n$$ (vì nếu ngược lại, theo giả thiết quy nạp, $$a_n$$ phải bằng $$a_i$$ nào đó đứng trước nó). Như vậy, chỉ còn phải chứng minh $$a_n \in B$$.

Giả sử ngược lại, $$a_n \notin B$$. Ta sẽ suy ra mâu thuẫn nếu tìm được cấp số cộng $$p$$ số hạng trong dãy $$\{a_n\}$$. Thực ra, “trong tay” chúng ta mới có các phần tử của dãy $$B$$, nên phải dựa vào chúng. Cần tìm cấp số cộng này trong những số thuộc $$B$$ mà ta đã biết, tức là những số nhỏ hơn $$a_n$$ và không chứa chữ số $$p - 1$$ khi viết trong cơ số $$p$$. Để ý rằng $$a_n$$ có một số chữ số $$(p - 1)$$ khi viết trong cơ số $$p$$. Như vậy, chỉ cần trừ đi một số dương không vượt quá $$p - 1$$ tại những vị trí đó để được số thuộc $$B$$ và nhỏ hơn $$a_n$$. Cách làm bây giờ đã quá rõ ràng.

Giả sử $$a_n = \overline{\alpha_1 \alpha_2 \cdots \alpha_m}$$. Xét số $$d$$ mà khi viết trong cơ số $$p$$ có dạng $$d = \overline{d_1 d_2 \cdots d_m}$$ trong đó

$$
d_i =
\begin{cases}
1 & \text{nếu } \alpha_i = p - 1, \\
0 & \text{nếu } \alpha_i \neq p - 1.
\end{cases}
$$

Do tồn tại chữ số của $$a_n$$ bằng $$p - 1$$ nên $$d \ge 1$$.

Xét dãy $$a_n - d, \dots, a_n - (p - 1)d$$. Các số này không có chữ số $$p - 1$$ khi viết trong cơ số $$p$$, tức là đều thuộc $$B$$. Mặt khác, các số đều nhỏ hơn $$a_n$$ nên theo giả thiết quy nạp, chúng đều thuộc dãy $$\{a_n\}$$.

Như vậy, ta nhận được dãy $$a_n - (p - 1)d, a_n - (p - 2)d, \dots, a_n$$ lập thành cấp số cộng có $$p$$ số hạng. Mâu thuẫn này kết thúc chứng minh.
