---
layout: epsilon_article
issue_slug: "so-16"
slug: "06-don-do-thi-vo-huong-trong-de-chon-doi-tuyen-cac-tinh-thanh-pho-2019-2020"
section: "Toán học & Olympic"
title: "Đơn đồ thị vô hướng trong đề chọn đội tuyển các Tỉnh - Thành Phố 2019 - 2020"
author: "Nguyễn Tuấn Anh"
pages: "32–47"
year: 2019
lang: vi
permalink: /epsilon/so-16/don-do-thi-vo-huong-trong-de-chon-doi-tuyen-cac-tinh-thanh-pho-2019-2020/
---

*Nguyễn Tuấn Anh*  
*(Trường THPT chuyên Nguyễn Quang Diêu - Đồng Tháp)*

## Giới thiệu

Những ý tưởng cơ bản ban đầu của lý thuyết đồ thị được nhà Toán học Leonhard Euler trình bày vào thế kỷ XVIII trong một bài báo về bài toán Bảy chiếc cầu ở Königsberg vào năm 1736.[^1] Đến thời điểm hiện tại, Lý thuyết đồ thị ứng dụng vào rất nhiều lĩnh vực khác nhau,[^2] trong Toán điều đó càng được thấy rõ ràng hơn. Nhằm góp phần thể hiện vai trò đó trong bài viết này chúng ta sẽ đến với một số bài toán chọn đội dự thi VMO năm học 2019–2020 với lời giải dựa vào đồ thị (chính xác là đơn đồ thị vô hướng). Có hai điều sau xin lưu ý cùng bạn đọc:

- Trước hết, các khái niệm liên quan đến Lý thuyết đồ thị sẽ có đôi chút khác biệt tùy vào mục đích và lĩnh vực áp dụng. Vì vậy, để bạn đọc dễ theo dõi người viết chọn các khái niệm trong tài liệu *Theory and Application of Graphs* [1] và sẽ không trình bày lại. Bạn đọc cần thiết có thể tra cứu lại.
- Vì các bài toán được giải trên quan điểm của đồ thị nên sẽ có những lời giải tương đối không gọn và có thể thay thế bằng các phương pháp giải khác: Sử dụng song ánh, đếm bằng hai cách,... Như vậy bạn đọc nên tìm một lời giải khác, đó cũng là một con đường học rất hiệu quả.

Mọi đóng góp cho bài viết bạn đọc có thể gửi về địa chỉ: `anh110004@gmail.com`.

## 1. Một số bài toán

**Ví dụ 1 (Khánh Hòa - 2019, ngày 1).** Một nhóm phượt có $$n$$ thành viên. Năm 2018 họ thực hiện $$6$$ chuyến du lịch mà mỗi chuyến có đúng $$5$$ thành viên tham dự. Biết rằng hai chuyến du lịch bất kỳ có tối đa hai thành viên chung. Tìm giá trị nhỏ nhất của $$n$$.

*Lời giải.* Gọi $$n$$ thành viên tham dự là $$X_1, X_2, \dots, X_n$$ và $$Y_1, Y_2, \dots, Y_6$$ là sáu chuyến đi phượt.

Xét đồ thị hai phe với tập đỉnh là $$X \cup Y$$ trong đó:

$$X = \{X_1, X_2, \dots, X_n\} \quad \text{và} \quad Y = \{Y_1, Y_2, \dots, Y_6\}.$$

Hai đỉnh $$X_i, Y_j$$ được nối cạnh với nhau nếu người $$X_i$$ tham gia chuyến phượt $$Y_j$$.

Theo giả thiết đồ thị có $$6 \times 5 = 30$$ cạnh. Gọi $$S$$ là tập các cặp hai cạnh có cùng một đỉnh thuộc $$X$$. Ta sẽ đếm $$\lvert S\rvert$$.

- Đếm theo đỉnh của tập $$Y$$. Theo giả thiết với hai đỉnh thuộc $$Y$$ thì nối cạnh chung tối đa $$2$$ đỉnh thuộc $$X$$. Do đó $$\lvert S\rvert \leqslant 2C_6^2$$.
- Đếm theo đỉnh thuộc tập $$X$$. Gọi $$d_i = \deg(X_i)$$ (khi đó ta có $$\sum d_i = 30$$). Khi đó với mỗi đỉnh $$X_i$$ ta có $$C_{d_i}^2$$ cách chọn ra $$2$$ đỉnh[^3] thuộc $$Y$$ cùng liên thuộc một cạnh nào đó với $$X_i$$. Suy ra

$$\lvert S\rvert = \sum C_{d_i}^2 = \sum \frac{d_i^2 - d_i}{2}.$$

Áp dụng bất đẳng thức Cauchy ta có

$$\frac{(d_1 + d_2 + \dots + d_n)^2}{n} - (d_1 + d_2 + \dots + d_n) \leqslant \sum \frac{d_i^2 - d_i}{2} \cdot 2 \implies \frac{30^2}{n} - 30 \leqslant 2 \cdot 30 \implies \frac{900}{n} \leqslant 90.$$

Từ đó ta được $$n \geqslant 10$$. Để khẳng định $$n = 10$$ là giá trị nhỏ nhất ta cần chỉ ra với $$10$$ người có thể sắp xếp $$6$$ chuyến du lịch thỏa giả thiết. Xem lại cách chứng minh, thấy đẳng thức xảy ra khi và chỉ khi $$d_i = 3$$ với mọi $$i = 1, 2, \dots, 10$$. Như vậy ta chỉ cần xây dựng một đồ thị hai phe có $$30$$ cạnh, mỗi đỉnh của $$X$$ có bậc là $$3$$, mỗi đỉnh của $$Y$$ có bậc là $$5$$ (xem hình vẽ).

![Đồ thị hai phe cho Ví dụ 1 với 10 thành viên và 6 chuyến đi](/public/epsilon/so-16/figures/fig06-1.svg)

Lời giải hoàn tất. $$\square$$

**Nhận xét 1.** Cùng với ý tưởng xây dựng đồ thị hai phe và đếm số cặp hai cạnh chung một đỉnh, ta có bài toán sau (mặc dù về mặt diễn đạt chúng khác nhau).

**Ví dụ 2 (Lào Cai - 2019, ngày 1).** Trên mặt phẳng cho tập $$A$$ gồm $$n$$ điểm phân biệt (với $$n$$ là số nguyên dương) và $$B$$ là tập gồm $$14$$ đường thẳng phân biệt. Biết mỗi đường thẳng của tập $$B$$ đi qua đúng $$14$$ điểm của tập $$A$$.

a) Gọi tất cả các điểm của tập $$A$$ là $$P_1, P_2, \dots, P_n$$. Với mỗi $$P_i$$ gọi $$a_i$$ là số đường thẳng của tập $$B$$ đi qua $$P_i$$. Chứng minh rằng $$\sum_{i=1}^n a_i = 196$$.

b) Chứng minh rằng $$n \geqslant 102$$.

*Lời giải.* Gọi $$l_1, l_2, \dots, l_{14}$$ là $$14$$ đường thẳng thuộc tập $$B$$. Xét đồ thị hai phe với tập đỉnh được phân chia thành hai tập là $$A$$ và $$B$$. Một đỉnh $$P_i$$ được nối cạnh với $$l_j$$ nếu và chỉ nếu đường thẳng $$l_j$$ đi qua điểm $$P_i$$.

a) Theo giả thiết bài toán đồ thị có $$14 \times 14 = 196$$ cạnh. Từ đó suy ra

$$\sum_{i=1}^n a_i = \sum_{i=1}^n \deg(P_i) = \frac{196 \times 2}{2} = 196$$

vì

$$\sum_{i=1}^n \deg(P_i) = \sum_{i=1}^{14} \deg(l_i), \quad \sum_{i=1}^n \deg(P_i) + \sum_{i=1}^{14} \deg(l_i) = 2 \times 196.$$

b) Gọi $$S$$ là tập các cặp hai cạnh có chung một đỉnh thuộc $$A$$. Ta sẽ đếm $$\lvert S\rvert$$ theo hai cách:

- Đếm theo đỉnh của $$A$$. Vì mỗi đỉnh $$P_i$$ có $$C_{a_i}^2$$ cách chọn ra $$2$$ đường thẳng nhận nó làm đỉnh.[^4] Do đó:

$$\lvert S\rvert = \sum_{i=1}^n C_{a_i}^2 = \sum_{i=1}^n \frac{a_i^2 - a_i}{2}.$$

- Đếm theo đỉnh của $$B$$. Theo giả thiết ta có hai đỉnh của $$B$$ có tối đa $$1$$ đỉnh chung (vì nếu có từ hai điểm chung trở lên thì hai đường thẳng sẽ trùng nhau). Do đó $$\lvert S\rvert \leqslant C_{14}^2$$.

Như vậy ta có được bất đẳng thức

$$\sum_{i=1}^n \frac{a_i^2 - a_i}{2} \leqslant C_{14}^2.$$

Áp dụng bất đẳng thức Cauchy, ta có

$$\frac{\frac{(a_1 + a_2 + \dots + a_n)^2}{n} - (a_1 + a_2 + \dots + a_n)}{2} \leqslant \sum_{i=1}^n \frac{a_i^2 - a_i}{2} \leqslant C_{14}^2.$$

Theo câu (a) thì $$a_1 + a_2 + \dots + a_n = 196$$ nên ta được

$$\frac{\frac{196^2}{n} - 196}{2} \leqslant C_{14}^2 = 91,$$

hay $$n \geqslant 102$$ (vì $$n$$ nguyên dương). Bài toán được chứng minh. $$\square$$

**Nhận xét 2.**

- Khác với bài toán thứ nhất, bài toán này ta có thể nhận ra đẳng thức không thể xảy ra trong đánh giá $$n \geqslant 102$$. Một vấn đề đặt ra là $$n$$ nhỏ nhất để tồn tại $$n$$ điểm thỏa mãn là bao nhiêu? Phần này mời bạn đọc khai thác.
- Một cách đếm đơn giản khác (thu được đánh giá tốt hơn): Đánh ký hiệu $$14$$ đường thẳng là $$l_1, l_2, \dots, l_{14}$$. Khi đó xét đường thẳng $$l_1$$, trên đường thẳng này cần có $$14$$ điểm. Xét đường thẳng $$l_2$$ đường này có tối đa một điểm chung với $$l_1$$ nên ta cần có thêm $$13$$ điểm mới. Xét tiếp đường thẳng $$l_3$$, đường thẳng này có điểm chung với $$2$$ đường trước đó tối đa $$2$$ điểm do đó ta cần có thêm $$14 - 3 + 1 = 12$$ điểm mới nữa. Tiếp tục quá trình trên, ta cần ít nhất $$14 + 13 + \dots + 2 + 1 = 105$$ điểm để có thể thỏa mãn, tức $$n \geqslant 105$$.
- Ưu điểm của lời giải một bài toán Tổ hợp bằng cách sử dụng đồ thị (vô hướng hoặc có hướng) không chỉ nằm ở chỗ có nhiều định lý, tính chất có thể áp dụng mà hơn hết là thấy được hình dáng chung của nhiều bài toán dù có cách phát biểu bề ngoài có thể khác nhau. Các bài toán tương tự dưới đây sẽ thể hiện điều đó, mời bạn đọc làm thử.

**Bài tập 1 (Chuyên ĐH Vinh - 2019).** Có $$16$$ học sinh tham gia làm một bài thi trắc nghiệm. Đề thi chung cho tất cả học sinh và có $$n$$ câu hỏi, mỗi câu hỏi có $$4$$ phương án trả lời. Sau khi thi xong, thầy giáo nhận thấy với mỗi câu hỏi, mỗi học sinh chọn đúng $$1$$ phương án trả lời và hai học sinh bất kì có nhiều nhất $$1$$ câu hỏi có phương án trả lời giống nhau.

a) Với $$n = 2$$ hãy chỉ ra một ví dụ về phương án trả lời các câu hỏi của $$16$$ học sinh.

b) Chứng minh rằng $$n \leqslant 5$$.

**Bài tập 2 (Cần Thơ - 2019, IMO Shortlist - 2004).** Trong một trung tâm văn hóa tỉnh có $$501$$ học sinh tổ chức các CLB (một học sinh có thể tham gia nhiều CLB). Các CLB phối hợp với nhau để tổ chức các hoạt động xã hội. Biết rằng có $$k$$ hoạt động xã hội thỏa mãn các điều kiện:

i) Mỗi cặp học sinh thuộc đúng $$1$$ CLB.

ii) Với mỗi học sinh và mỗi hoạt động xã hội, học sinh này thuộc đúng $$1$$ CLB trong hoạt động xã hội tương ứng.

iii) Mỗi CLB có một số lẻ thành viên và nếu số thành viên là $$2m + 1$$ thì số hoạt động xã hội là $$m$$.

Tính tất cả các giá trị có thể có của $$k$$.

**Bài tập 3 (Trung Quốc - 1996, ngày 2).** Có $$8$$ ca sĩ tham gia một chương trình văn nghệ với $$m$$ buổi hòa nhạc. Trong mỗi buổi hòa nhạc, có bốn ca sĩ tham gia và số lần tham gia của mỗi cặp ca sĩ là như nhau và bằng $$n$$ ($$n$$ là số nguyên dương). Tính giá trị nhỏ nhất của $$m$$.

**Bài tập 4 (VMO - 2005).** Cho bát giác lồi $$A_1 A_2 \dots A_8$$ không có ba đường chéo nào đồng quy. Giao của hai đường chéo tùy ý được gọi là một nút. Xét tất cả các tứ giác lồi được tạo thành từ bốn đỉnh của bát giác đã cho và tứ giác được gọi là tứ giác con. Hãy xác định số nguyên dương $$n$$ nhỏ nhất sao cho có thể tô màu $$n$$ nút để với mọi $$i, k$$ phân biệt thuộc $$\{1, 2, \dots, 8\}$$ thì các số $$S(i, k)$$ bằng nhau, trong đó $$S(i, k)$$ ký hiệu số tứ giác nhận $$A_i, A_k$$ làm đỉnh và giao của hai đường chéo là một nút được tô màu.

**Ví dụ 3 (PTNK - 2019).** Một trường phổ thông có $$n$$ học sinh. Các học sinh tham gia vào nhiều câu lạc bộ khác nhau và có tất cả $$m$$ câu lạc bộ. Giả sử mỗi câu lạc bộ có đúng $$4$$ học sinh và với hai học sinh bất kỳ thì tham gia chung với nhau tối đa một câu lạc bộ. Chứng minh rằng

$$m \leqslant \frac{n(n - 1)}{12}.$$

*Lời giải.* Gọi $$A$$ là tập các học sinh, $$B$$ là tập các câu lạc bộ. Xét đồ thị hai phe có tập đỉnh được phân chia là $$A$$ và $$B$$. Hai đỉnh $$A_i \in A$$ và $$B_j \in B$$ được nối cạnh với nhau nếu và chỉ nếu $$A_i$$ là một học sinh tham gia câu lạc bộ $$B_j \in B$$.

Để chứng minh bất đẳng thức bài toán, ta sẽ đếm số cạnh của đồ thị.

- Theo giả thiết số cạnh của đồ thị khi đó là $$4m$$.
- Ta chứng minh kết quả sau:

Gọi $$A_1 \in A$$ là đỉnh có nối cạnh sang $$B$$ với số lượng cạnh nhiều nhất (nếu có nhiều đỉnh như vậy, ta chọn một trong số chúng) thì số cạnh nhận $$A_1$$ là đỉnh không vượt quá $$\frac{n - 1}{3}$$.

Thật vậy nếu số lượng cạnh trên nhiều hơn $$\frac{n - 1}{3}$$. Giả sử tập đỉnh mà $$A_1$$ nối cạnh là $$B' = \{B_1, B_2, \dots, B_k\}$$ với $$k > \frac{n - 1}{3}$$ và $$A_2, A_3, A_4$$ là ba đỉnh khác cùng nối cạnh với $$A_1$$ đến $$B_1$$. Khi đó, với các đỉnh $$B_2, B_3, \dots, B_k$$ thì:

- Ta chỉ có thể nối cạnh thêm với các đỉnh khác với $$A_2, A_3, A_4$$ (vì bản thân mỗi đỉnh $$B_2, B_3, \dots, B_k$$ đã nối cạnh với $$A_1$$). Ta gọi $$A' = A \setminus \{A_1, A_2, A_3, A_4\}$$.
- Nếu một đỉnh nào đó thuộc $$A'$$ nối với $$B_i \in B'$$ thì không được nối với các phần tử còn lại của $$B'$$.

Do vậy số đỉnh phân biệt thuộc $$A'$$ cần để nối cạnh đến các đỉnh thuộc $$B'$$ thỏa giả thiết là

$$3(k - 1) > 3\left(\frac{n - 1}{3} - 1\right) = n - 4.$$

Điều này là không thể vì như vậy số đỉnh của tập $$A$$ sẽ lớn hơn $$n$$. Chứng minh hoàn tất.

Từ kết quả trên, số cạnh của đồ thị không vượt quá $$\frac{n(n - 1)}{3}$$. Do vậy $$m \leqslant \frac{n(n - 1)}{12}$$. Bài toán được chứng minh. $$\square$$

**Nhận xét 3.** Bài toán trên cũng có thể sử dụng đồ thị và đếm cặp cạnh theo hai cách như ví dụ 1, 2. Phần này xin dành cho bạn đọc.

**Ví dụ 4 (Phú Thọ - 2019, ngày 2).** Có một nhóm người mà trong đó, mỗi cặp không quen nhau có đúng hai người quen chung, còn mỗi cặp quen nhau thì không có người quen chung. Chứng minh rằng số người quen của mỗi người là như nhau.

*Lời giải.* Giả sử nhóm có $$n$$ người là $$A_1, A_2, \dots, A_n$$. Xét một đồ thị có tập đỉnh là tập $$n$$ người trong nhóm. Hai đỉnh được nối cạnh với nhau nếu và chỉ nếu hai người tương ứng hai đỉnh đó là quen nhau.

Xét hai đỉnh $$A_1, A_2$$ thuộc đồ thị. Gọi $$N(A_1), N(A_2)$$ là hai tập đỉnh lần lượt liền kề với $$A_1, A_2$$. Ta sẽ chứng minh $$\lvert N(A_1)\rvert = \lvert N(A_2)\rvert$$. Ta có hai trường hợp sau:

**Trường hợp 1:** $$A_1$$ và $$A_2$$ là hai đỉnh liền kề. Khi đó $$N(A_1) \setminus \{A_2\}$$ và $$N(A_2) \setminus \{A_1\}$$ là hai tập rời nhau (hai người quen nhau thì không có người quen chung).

- **Trường hợp 1.1:** Nếu $$N(A_1) \setminus \{A_2\} = \varnothing$$ thì $$N(A_2) \setminus \{A_1\} = \varnothing$$ vì nếu ngược lại giả sử $$C_1 \in N(A_2) \setminus \{A_1\}$$ thì $$C_1, A_1$$ là hai người không quen nhau nhưng chỉ có đúng $$A_2$$ là người quen chung. Điều này mâu thuẫn với giả thiết. Vậy trong trường hợp này ta có $$\lvert N(A_1)\rvert = \lvert N(A_2)\rvert = 1$$.
- **Trường hợp 1.2:** Nếu $$N(A_1) \setminus \{A_2\} \neq \varnothing$$, giả sử $$N(A_1) \setminus \{A_2\} = \{B_1, B_2, \dots, B_l\}$$ (với $$l \in \mathbb{N}^*$$). Khi đó $$N(A_2) \setminus \{A_1\}$$ cũng khác $$\varnothing$$ (vì nếu $$N(A_2) \setminus \{A_1\} = \varnothing$$ thì theo lập luận trên $$N(A_1) \setminus \{A_2\} = \varnothing$$), giả sử $$N(A_2) \setminus \{A_1\} = \{C_1, C_2, \dots, C_k\}$$ với $$k \in \mathbb{N}^*$$.

Xét $$B_1$$, vì $$B_1$$ và $$A_2$$ là không liền kề nhau. Suy ra tồn tại hai đỉnh khác cùng nối cạnh với $$B_1$$ và $$A_2$$ (trong đó đã có sẵn $$A_1$$). Như vậy tồn tại duy nhất $$C_i \in N(A_2) \setminus \{A_1\}$$ sao cho $$B_1$$ nối cạnh với $$C_i$$. Thực hiện tương tự với các $$B_i$$ khác, chú ý rằng không thể có $$B_i$$ và $$B_j$$ (với $$i \neq j$$) cùng nối sang một đỉnh của $$N(A_2) \setminus \{A_1\}$$. Từ đó ta được $$\lvert N(A_1)\rvert \leqslant \lvert N(A_2)\rvert$$.

![Minh họa Trường hợp 1.2 và Trường hợp 2 của Ví dụ 4](/public/epsilon/so-16/figures/fig06-2.svg)

Áp dụng cách lập luận trên bằng cách đổi vai trò hai tập $$N(A_1)$$ và $$N(A_2)$$ ta cũng được $$\lvert N(A_2)\rvert \leqslant \lvert N(A_1)\rvert$$. Vậy $$\lvert N(A_1)\rvert = \lvert N(A_2)\rvert$$.

Như vậy, trong trường hợp này ta được $$\lvert N(A_1)\rvert = \lvert N(A_2)\rvert$$.

**Trường hợp 2:** $$A_1$$ và $$A_2$$ không được nối cạnh. Khi đó tồn tại một đỉnh, giả sử là $$A_3$$ nối cạnh với hai đỉnh này. Theo trường hợp 1 số đỉnh liền kề với $$A_1, A_2$$ bằng với số đỉnh liền kề với $$A_3$$.

Tóm lại, số đỉnh liền kề của hai đỉnh tùy ý thuộc đồ thị luôn bằng nhau, hay nói cách khác hai người tùy ý trong nhóm có cùng số lượng người quen. $$\square$$

**Nhận xét 4.**

- Trường hợp $$\lvert N(A_1)\rvert = \lvert N(A_2)\rvert = 1$$ thật sự chỉ xảy ra khi nhóm này có đúng hai người và hai người này quen nhau. Và đây là trường hợp nhiều học sinh lập luận bỏ qua, chưa đảm bảo tính chặt chẽ.
- Cách lập luận chứng minh $$\lvert N(A_1)\rvert = \lvert N(A_2)\rvert$$ bản chất là xây dựng song ánh giữa hai tập hợp $$N(A_1)$$ và $$N(A_2)$$.
- Trường hợp 2 có thể lập luận trực tiếp như hình vẽ sau (dành cho bạn đọc).

![Lập luận trực tiếp cho Trường hợp 2](/public/epsilon/so-16/figures/fig06-3.svg)

- Một bài toán tương tự: *(APMO - 1990)* Trong một đồ thị không chứa tam giác nào và không có một đỉnh nào nối cạnh với tất cả các đỉnh khác. Biết rằng hai đỉnh bất kỳ $$A, B$$ nếu không liền kề nhau thì có một đỉnh $$C$$ sao cho $$C$$ liền kề với cả $$A$$ và $$B$$. Chứng minh rằng tất cả các đỉnh đều có bậc bằng nhau.

**Ví dụ 5 (Hưng Yên - 2019, ngày 1).** Cho một tập $$X$$ khác rỗng được chia thành các tập con đôi một không giao nhau $$A_1, A_2, \dots, A_n$$ và đồng thời cũng được chia thành các tập con đôi một không giao nhau $$B_1, B_2, \dots, B_n$$. Biết rằng hợp của hai tập hợp không giao nhau $$A_i, B_j$$ (với $$1 \leqslant i, j \leqslant n$$) có không ít hơn $$n$$ phần tử. Chứng minh rằng số phần tử của $$X$$ không ít hơn $$\frac{n^2}{2}$$. Khi số phần tử của $$X$$ là $$\frac{n^2}{2}$$ hãy chỉ ra một cách chia tập hợp thỏa mãn bài toán.

*Lời giải.* Giả sử $$X = \{x_1, x_2, \dots, x_m\}$$ và gọi $$A = \{A_1, A_2, \dots, A_n\}$$. Xét một đồ thị hai phe có tập đỉnh được phân chia là $$X, A$$. Mỗi đỉnh $$x_i \in X$$ nối cạnh với đỉnh $$A_j \in A$$ nếu và chỉ nếu $$x_i \in A_j$$. Dễ dàng nhận thấy rằng số cạnh đồ thị chính bằng $$\lvert X\rvert = m$$ (đếm theo đỉnh của $$X$$). Ta sẽ đếm số cạnh này theo đỉnh thuộc $$A$$. Trước hết ta có thể giả sử hai điều sau:

- $$\lvert B_1\rvert = \min \{\lvert A_1\rvert, \lvert A_2\rvert, \dots, \lvert A_n\rvert, \lvert B_1\rvert, \lvert B_2\rvert, \dots, \lvert B_n\rvert\}$$ (nếu tập thỏa mãn trên là $$A_i$$ nào đó thì ta gọi lại tập $$A = \{B_1, B_2, \dots, B_n\}$$).
- $$\lvert B_1\rvert = p \leqslant \frac{n}{2}$$. Vì nếu ngược lại thì bài toán là hiển nhiên.

Khi đó ta sẽ phân chia tập $$A$$ thành hai tập đỉnh là:

- $$A'$$ là tập các đỉnh mà bản thân nó là tập có phần tử chung với $$B_1$$. Dễ thấy số đỉnh như vậy không vượt quá $$p \leqslant \frac{n}{2}$$.
- $$A''$$ là tập các đỉnh mà bản thân nó là tập không có phần tử chung với $$B_1$$.

Giả sử

$$A' = \{A_{i_1}, A_{i_2}, \dots, A_{i_l}\} \quad \text{và} \quad A'' = \{A_{i_{l+1}}, A_{i_{l+2}}, \dots, A_{i_n}\}$$

với $$l \leqslant p \leqslant \frac{n}{2}$$.

![Đồ thị hai phe minh họa Ví dụ 5](/public/epsilon/so-16/figures/fig06-4.svg)

- Số cạnh của đồ thị có đỉnh thuộc $$A'$$ ít nhất là $$lp$$ vì

$$\sum_{A_i \in A'} \deg(A_i) \geqslant lp.$$

- Theo giả thiết hai tập $$A_i, B_j$$ không giao nhau thì có ít nhất $$n$$ phần tử. Áp dụng điều này cho $$A_{i_j}$$ (với $$j = l + 1, l + 2, \dots, n$$) và $$B_1$$. Suy ra $$\deg(A_{i_j}) \geqslant n - p$$. Hay nói cách khác số cạnh của đồ thị có đỉnh thuộc $$A''$$ ít nhất là $$(n - l)(n - p)$$.

Vậy số cạnh của đồ thị ít nhất là $$(n - l)(n - p) + lp$$. Như vậy ta được:

$$\begin{aligned}
m = \lvert X\rvert &\geqslant (n - l)(n - p) + lp \\
&\geqslant n^2 - n(l + p) + 2lp \\
&= \frac{n^2}{2} + 2\left(\frac{n}{2} - l\right)\left(\frac{n}{2} - p\right) \\
&\geqslant \frac{n^2}{2}.
\end{aligned}$$

Đẳng thức xảy ra khi và chỉ khi $$p = \frac{n}{2}$$ hoặc $$l = \frac{n}{2}$$ (trường hợp này cũng kéo theo $$p = \frac{n}{2}$$). Tóm lại đẳng thức xảy ra khi và chỉ khi $$p = \frac{n}{2}$$. Dựa vào đây ta có thể xây dựng một đồ thị hai phe thỏa yêu cầu còn lại của bài toán. Phần này xin dành cho bạn đọc. $$\square$$

**Ví dụ 6 (Quảng Bình - 2019, ngày 2).** Cho số nguyên dương $$n \geqslant 2$$, xét $$2n$$ điểm phân biệt trong mặt phẳng sao cho không có $$3$$ điểm nào thẳng hàng. Trong số các điểm trên ta nối $$n^2 + 1$$ cặp điểm lại với nhau. Chứng minh rằng:

a) Có ít nhất $$1$$ tam giác tạo thành với ba đỉnh là ba trong số các đỉnh trên.

b) Có ít nhất $$n$$ tam giác tạo thành với ba đỉnh là ba trong số các đỉnh trên.

*Lời giải.* Xét một đồ thị có $$2n$$ đỉnh là $$2n$$ điểm đã cho. Hai đỉnh được nối cạnh với nhau nếu hai điểm đó được nối đoạn thẳng trong số $$n^2 + 1$$ đoạn được nối.

a) Theo định lý Mantel, số cạnh tối đa của đồ thị nếu không chứa tam giác là $$\left\lfloor\frac{(2n)^2}{4}\right\rfloor = n^2$$. Do đó với $$n^2 + 1$$ cạnh thì đồ thị luôn chứa một tam giác.

b) **Cách 1:** Ta chứng minh bằng quy nạp.

Với $$n = 2$$ dễ dàng kiểm tra được. Giả sử khẳng định đúng với $$n$$, ta chứng minh nó đúng với $$n + 1$$. Xét đồ thị $$2(n + 1)$$ đỉnh với $$(n + 1)^2 + 1$$ cạnh. Theo định lý Mantel tồn tại một tam giác, giả sử ba đỉnh của tam giác là $$A, B, C$$. Gọi $$N(A), N(B), N(C)$$ là các tập chứa các đỉnh lần lượt liền kề với $$A, B, C$$ trong tập $$2n - 1$$ đỉnh còn lại. Khi đó số tam giác tạo thành ít nhất là

$$T = \lvert N(A) \cap N(B)\rvert + \lvert N(B) \cap N(C)\rvert + \lvert N(A) \cap N(C)\rvert.$$

Theo nguyên lý bù trừ thì:

$$\begin{aligned}
T &= \lvert N(A)\rvert + \lvert N(B)\rvert + \lvert N(C)\rvert + \lvert N(A) \cap N(B) \cap N(C)\rvert - \lvert N(A) \cup N(B) \cup N(C)\rvert \\
&\geqslant \lvert N(A)\rvert + \lvert N(B)\rvert + \lvert N(C)\rvert - \lvert N(A) \cup N(B) \cup N(C)\rvert \\
&\geqslant \lvert N(A)\rvert + \lvert N(B)\rvert + \lvert N(C)\rvert - (2n - 1),
\end{aligned}$$

vì $$\lvert N(A) \cup N(B) \cup N(C)\rvert \leqslant 2n - 1$$. Ta có hai trường hợp sau:

- **Trường hợp 1:** Với $$\lvert N(A)\rvert + \lvert N(B)\rvert + \lvert N(C)\rvert - 2n + 1 \geqslant n$$ thì khẳng định trên đúng với $$n + 1$$ vì khi đó ta có $$T \geqslant n$$ kết hợp thêm $$ABC$$ cũng là một tam giác ta có ít nhất $$n + 1$$ tam giác.
- **Trường hợp 2:** Với $$\lvert N(A)\rvert + \lvert N(B)\rvert + \lvert N(C)\rvert - 2n + 1 < n$$, hay

$$\lvert N(A)\rvert + \lvert N(B)\rvert + \lvert N(C)\rvert < 3n - 1.$$

Vì vai trò của ba số $$\lvert N(A)\rvert, \lvert N(B)\rvert, \lvert N(C)\rvert$$ là bình đẳng. Do vậy ta có thể giả sử $$\lvert N(A)\rvert + \lvert N(B)\rvert < 2n - 1$$. Suy ra $$\lvert N(A)\rvert + \lvert N(B)\rvert \leqslant 2n - 2$$.

Xét đồ thị con thu được từ đồ thị ban đầu bằng cách bỏ đi hai đỉnh $$A, B$$ và các cạnh nhận $$A, B$$ là đỉnh (tính cả $$AB, BC, CA$$). Khi đó đồ thị mới thu được có $$2n$$ đỉnh với số cạnh ít nhất là

$$(n + 1)^2 + 1 - 3 - (2n - 2) = n^2 + 1.$$

![Minh họa các tập lân cận N(A), N(B), N(C)](/public/epsilon/so-16/figures/fig06-5.svg)

Theo giả thiết quy nạp thì đồ thị con này chứa ít nhất $$n$$ tam giác. Suy ra đồ thị ban đầu có ít nhất $$n + 1$$ tam giác.

Theo nguyên lý quy nạp ta được điều phải chứng minh.

**Cách 2:** Ta chứng minh bằng quy nạp kết quả tổng quát hơn như sau:

*Với một đồ thị có $$\lvert V\rvert = 2n + x$$ với $$n \geqslant 2$$ nguyên và $$x \in \{0, 1\}$$ và có $$\lvert E\rvert = n(n + x) + 1$$ thì đồ thị có ít nhất $$n$$ tam giác.*

Trước tiên ta thấy rằng trong đồ thị lúc bấy giờ luôn có một đỉnh có bậc không vượt quá $$n$$. Thật vậy, nếu mọi đỉnh có bậc từ $$n + 1$$ trở lên thì ta có:

$$(n + 1)(2n + x) = (n + 1)\lvert V\rvert \leqslant \sum_{X \in V} \deg(X) = 2\lvert E\rvert = 2n(n + x) + 2.$$

Điều này kéo theo

$$(n + 1)(2n + x) \leqslant 2n(n + x) + 2 \Leftrightarrow (n - 1)(x - 2) \geqslant 0.$$

Bất đẳng thức trên là không đúng vì $$n \geqslant 2, x \leqslant 1$$.

Với mỗi $$n \geqslant 2$$ là số nguyên dương và $$x \in \{0, 1\}$$ ta gọi $$P(n, x)$$ là mệnh đề có dạng:

*"Với mọi đồ thị $$G(V, E)$$ có $$\lvert V\rvert = 2n + x$$ với $$n \geqslant 2$$ nguyên và có $$\lvert E\rvert = n(n + x) + 1$$ thì đồ thị có ít nhất $$n$$ tam giác."*

- **Trường hợp 1:** Với $$x = 1$$, ta giả sử $$P(n, 0)$$ là đúng. Đặt $$X$$ là đỉnh có bậc không vượt quá $$n$$ (theo nhận xét trên $$X$$ là tồn tại). Xét đồ thị $$G'$$ thu được từ $$G$$ bằng cách bỏ đi $$X$$ và các cạnh liên thuộc với $$X$$. Khi đó đồ thị $$G'$$ có $$2n$$ đỉnh và có số cạnh ít nhất là

$$n(n + 1) + 1 - \deg_G(X) \geqslant n(n + 1) + 1 - n = n(n + 0) + 1.$$

Vì $$P(n, 0)$$ đúng nên $$G'$$ chứa ít nhất $$n$$ tam giác. Suy ra $$P(n, 1)$$ đúng.

- **Trường hợp 2:** Với $$x = 0$$, ta giả sử $$P(n - 1, 1)$$ đúng. Đặt $$X$$ là đỉnh có bậc không vượt quá $$n$$ (theo nhận xét trên $$X$$ là tồn tại). Xét đồ thị $$G'$$ thu được từ $$G$$ bằng cách bỏ đi $$X$$ và các cạnh liên thuộc với $$X$$. Khi đó đồ thị $$G'$$ có $$2n - 1 = 2(n - 1) + 1$$ đỉnh và có số cạnh ít nhất là:

$$n \times n + 1 - \deg_G(X) \geqslant n \times n + 1 - n = (n - 1)(n - 1 + 1) + 1.$$

Vì $$P(n - 1, 1)$$ đúng nên đồ thị $$G'$$ chứa ít nhất $$n - 1$$ tam giác. Ta lại có:

  - **Trường hợp 2.1:** Nếu $$\deg_G(X) < n$$ thì số cạnh của $$G'$$ là lớn hẳn hơn $$(n - 1)(n - 1 + 1) + 1$$ cạnh. Vì $$P(n - 1, 1)$$ đúng nên $$G'$$ chứa ít nhất $$n - 1 \geqslant 1$$ tam giác. Gọi $$ABC$$ là một tam giác như vậy. Xét đồ thị mới $$G''$$ con của $$G'$$ thu được bằng cách xóa bớt đi cạnh $$AB$$. Khi đó $$G''$$ vẫn có $$2(n - 1) + 1$$ đỉnh và có ít nhất $$(n - 1)(n - 1 + 1) + 1$$ cạnh. Do đó $$G''$$ có ít nhất $$n - 1$$ tam giác. Hiển nhiên các tam giác này cũng là tam giác thuộc đồ thị $$G'$$. Kết hợp thêm tam giác $$ABC$$ ta được $$G'$$ thật sự có ít nhất là $$n$$ tam giác. Suy ra $$G$$ có ít nhất $$n$$ tam giác.
  - **Trường hợp 2.2:** Nếu $$\deg_G(X) = n$$, ta gọi $$N(X)$$ là tập các đỉnh liền kề với $$X$$ trong $$G$$ và $$\overline{N(X)}$$ là tập $$n - 1$$ đỉnh còn lại.
    - Nếu có hai đỉnh nào đó trong $$N(X)$$ là liền kề nhau thì hai đỉnh đó kết hợp với $$X$$ tạo thành một tam giác (đương nhiên tam giác này không trùng với bất kỳ tam giác nào trong $$n - 1$$ tam giác của $$G'$$). Do đó $$G$$ có ít nhất $$n$$ tam giác.
    - Ngược lại, $$N(X)$$ không có hai đỉnh nào liền kề nhau. Khi đó mọi đỉnh $$Y \in N(X)$$ thì $$\deg_{G'}(Y) \leqslant n - 1$$.
      Nếu có một đỉnh $$Z \in N(X)$$ sao cho $$\deg_{G'}(Z) \leqslant n - 2$$ thì $$\deg_G(Z) \leqslant n - 1$$. Khi đó ta thay thế $$X$$ cho $$Z$$. Áp dụng trường hợp 2.1 ta được $$G$$ chứa ít nhất $$n$$ tam giác.
      Ngược lại, mọi đỉnh $$Y \in N(X)$$ thì $$\deg_{G'}(Y) = n - 1$$. Như vậy số cạnh của đồ thị $$G'$$ có đỉnh thuộc $$N(X)$$ và đỉnh còn lại thuộc $$\overline{N(X)}$$ chỉ là

      $$n(n - 1) < n(n - 1) + 1$$

      (ta chú ý thêm là hai đỉnh thuộc $$N(X)$$ không nối cạnh nhau trong trường hợp này). Khi đó tồn tại một cạnh nào đó nối hai đỉnh của $$\overline{N(X)}$$. Cạnh này kết hợp tất cả các cạnh nối từ các đỉnh thuộc $$N(X)$$ ta được $$n$$ tam giác.[^5]

Tóm lại $$P(n, 0)$$ đúng.

Để hoàn tất bài chứng minh, ta sẽ kết nối lại các bước chứng minh như sau (một kiểu quy nạp theo hai biến):

![Sơ đồ quy nạp hai biến P(n, x)](/public/epsilon/so-16/figures/fig06-6.svg)

Bước cơ sở ban đầu tức $$P(2, 0)$$ có đúng hay không là quan trọng. Kiểm tra trực tiếp một đồ thị $$4$$ đỉnh và có ít nhất $$5$$ cạnh, ta thấy $$P(2, 0)$$ đúng. Chứng minh hoàn tất. $$\square$$

**Nhận xét 5.**

- Một bài toán với giả thiết tương tự (ta cũng có thể sử dụng đồ thị kết hợp với quy nạp).

  **Bài tập 5 (China TST - 1987).** Cho một đồ thị có $$2n$$ đỉnh và có đúng $$n^2 + 1$$ cạnh. Chứng minh rằng đồ thị chứa ít nhất hai tam giác có chung một cạnh.

- Một đánh giá khác về số tam giác có trong một đồ thị có $$n$$ đỉnh và $$k$$ cạnh (bạn đọc hãy chuyển đổi bài toán về ngôn ngữ đồ thị để thấy điều đó):

  **Bài tập 6 (APMO - 1989).** Cho $$S$$ là tập gồm $$m$$ cặp $$(a, b)$$ với $$a, b$$ là các số nguyên dương thỏa $$1 \leqslant a < b \leqslant n$$. Chứng minh rằng có ít nhất $$4m \cdot \frac{\left(m - \frac{n^2}{4}\right)}{3n}$$ bộ ba $$(a, b, c)$$ sao cho $$(a, b)$$, $$(a, c)$$ và $$(b, c)$$ thuộc $$S$$.

Thay vì sử dụng đồ thị và các định lý liên quan để giải một bài toán Tổ hợp, ta còn có thể sử dụng các kết quả định lý (không nên quá khó) của đồ thị, sau đó diễn đạt theo một cách nào đó bài toán Tổ hợp thu được sẽ rất hấp dẫn. Vấn đề khó là định lý được chọn tương đối vừa phải, chuyển đổi bài toán phải tự nhiên, thực tiễn và đặc biệt phải ẩn định lý được chọn càng khéo léo càng tốt. Để kết lại bài viết, ta sẽ đến với một bài toán mang ý tưởng như vậy.

**Ví dụ 7 (Trường đông BTB - 2019, ngày 1).** Trong một kỳ thi vấn đáp, có $$64$$ thí sinh và $$6$$ vị giám khảo. Mỗi thí sinh sẽ phải trả lời với từng giám khảo và sẽ nhận được một trong hai kết quả: "đạt – trượt". Biết rằng với hai thí sinh bất kỳ, luôn có một vị giám khảo đánh giá thí sinh này đạt, còn thí sinh kia trượt. Sau kỳ thi, hai thí sinh có kết quả khác nhau ở đúng một giám khảo nào đó thì sẽ kết bạn với nhau (giả sử trước kỳ thi, chưa có ai là bạn bè của nhau cả).

a) Hỏi có tất cả bao nhiêu cặp là bạn bè của nhau?

b) Chứng minh rằng có thể xếp tất cả các thí sinh ngồi lên bàn tròn mà hai thí sinh ngồi cạnh nhau là bạn bè của nhau.

*Lời giải.* Ta gọi $$6$$ vị giám khảo là $$X_1, X_2, \dots, X_6$$ và được xếp trên một hàng ngang cố định. Với mỗi thí sinh $$Y_i$$ (với $$i = 1, 2, \dots, 64$$) ta sẽ ghi kết quả mà $$6$$ vị giám khảo chấm cho thí sinh $$Y_i$$ theo quy ước như sau:

- Nếu giám khảo $$X_j$$ chấm thí sinh $$Y_i$$ kết quả là đạt, ta ghi số $$1$$.
- Ngược lại ta ghi số $$0$$.

Dễ dàng thấy rằng các kết quả của $$64$$ thí sinh chính là đầy đủ $$64$$ xâu nhị phân có $$6$$ ký tự.

Gọi tập các xâu nhị phân đó là $$A = \{A_1, A_2, \dots, A_{64}\}$$. Khi đó ta xét đồ thị có tập đỉnh là $$A$$, hai đỉnh $$A_i, A_j$$ được nối cạnh với nhau nếu và chỉ nếu hai xâu $$A_i$$ và $$A_j$$ sai khác nhau đúng một vị trí. Rõ ràng đây là định nghĩa của đồ thị lập phương $$Q_6$$. Một cách tổng quát, đồ thị $$Q_n$$[^6] có các tính chất sau (bạn đọc tự chứng minh):

- Số đỉnh là $$2^n$$.
- Số cạnh là $$2^{n-1} \times n$$.
- Đồ thị $$Q_n$$ có chu trình Hamilton.

Áp dụng các kết quả trên ta được lời giải cho bài toán. $$\square$$

## 2. Bài tập tự luyện

Trong mục này sẽ là một số bài toán có thể sử dụng đơn đồ thị vô hướng để tìm lời giải (hiển nhiên đó không là hướng tiếp cận duy nhất). Một số bài không ghi nguồn là những bài toán được diễn đạt lại của một số bài toán cũ người viết xin không trích nguồn, cốt yếu để bạn đọc (đặc biệt là học sinh) có thể luyện tập.

**Bài tập 7.** Cho $$6$$ đường thẳng trong không gian sao cho không có ba đường nào là đồng phẳng. Chứng minh rằng tồn tại ba đường thẳng sao cho một trong các điều kiện sau xảy ra:

- Hai đường bất kỳ trong ba đường trên là hai đường thẳng chéo nhau.
- Ba đường thẳng đôi một song song.
- Ba đường thẳng đồng quy.

**Bài tập 8.** Tìm số nguyên dương nhỏ nhất $$n$$ sao cho với một tập bất kỳ gồm $$n$$ số vô tỉ thì có ba số vô tỉ nào đó mà tổng của hai số bất kỳ trong ba số này cũng là số vô tỉ.

**Bài tập 9.** Chứng minh rằng trong một nhóm có $$9$$ người (mỗi người trong nhóm hoặc là quen nhau hoặc là không quen nhau) luôn tồn tại ba người quen nhau hoặc tồn tại $$4$$ người đôi một không quen nhau.

**Bài tập 10.** Trong một buổi khiêu vũ, một người có thể khiêu vũ với một người khác (chỉ một lượt) hoặc không khiêu vũ (vì lý do sức khỏe chẳng hạn), và có thể khiêu vũ nhiều lượt với những người khác nhau. Chứng minh rằng với mọi nhóm gồm $$n$$ người ($$n \in \mathbb{Z}^+$$) ta luôn có thể sắp xếp một buổi khiêu vũ cho nhóm sao cho không có ba người nào có cùng số lượt khiêu vũ.

**Bài tập 11 (Trường Đông TP.HCM - 2018).** Sau giờ học của một trường mẫu giáo, $$20$$ em nhỏ chờ ông nội hoặc ông ngoại của mình đến đón. Biết rằng $$2$$ em bất kỳ thì có chung một người ông. Chứng minh rằng có $$1$$ ông là ông của ít nhất $$14$$ em nhỏ.

**Bài tập 12 (Vũ Thế Khôi, Trường đông BTB - 2019).** Một tập $$S$$ gồm các xâu nhị phân có độ dài $$n$$. Hai xâu nhị phân được gọi là gần nhau nếu và chỉ nếu hai xâu chỉ sai khác nhau đúng một vị trí nào đó. Giả sử mỗi xâu thuộc $$S$$ gần nhau với đúng $$k$$ xâu thuộc $$S$$.

a) Chứng minh rằng $$\lvert S\rvert$$ là một số chẵn.

b) Chứng minh rằng $$\lvert S\rvert \geqslant 2^k$$.

**Bài tập 13 (Mock Test - 2019).** Với các số nguyên dương $$m, n$$, xét bảng ô vuông $$m \times n$$ được phân chia thành các ô vuông con. Giả sử có thể tô màu trắng - đen bảng này sao cho với mỗi ô vuông đơn vị thì số ô vuông cùng màu và có điểm chung với nó (không tính ô vuông đó) là số lẻ.

a) Chứng minh rằng $$mn$$ là số chẵn.

b) Giả sử $$mn$$ là số chẵn, chứng minh rằng có thể tô màu bảng thỏa điều kiện đề bài.

**Bài tập 14 (Hải Phòng - 2019).** Cho $$X$$ là một bát giác đều tâm $$O$$. Gọi $$A$$ là tập tất cả các đỉnh của $$X$$ và các giao điểm của hai đường chéo bất kì của $$X$$. Gọi $$B$$ là tập $$8$$ điểm thuộc $$A$$ không trùng $$O$$ và gần $$O$$ nhất (hình vẽ). Gọi $$Y$$ là tập tất cả các cạnh của $$X$$ và các đoạn thẳng nối hai điểm thuộc $$A$$ kề nhau trên một đường chéo bất kì của $$X$$. Mỗi điểm thuộc $$A$$ được tô bởi một trong hai màu xanh hoặc đỏ. Có tất cả $$26$$ điểm đỏ. Biết rằng $$O$$ được tô đỏ, hai trong số những điểm đỏ là đỉnh của $$X$$, ba trong số những điểm đỏ thuộc $$B$$.

![Bát giác đều tâm O và các đường chéo trong Bài tập 14](/public/epsilon/so-16/figures/fig06-7.svg)

Các đoạn thẳng thuộc $$Y$$ được tô màu theo quy tắc: nếu đoạn thẳng có hai đầu mút đỏ thì nó được tô màu đỏ, nếu hai đầu mút xanh thì nó được tô màu xanh, nếu một đầu mút đỏ và một đầu mút xanh thì nó được tô màu vàng. Biết rằng có $$20$$ đoạn thẳng trong $$Y$$ màu vàng. Hỏi có bao nhiêu đoạn thẳng trong $$Y$$ màu xanh?

**Bài tập 15.** Trong một buổi họp lớp chuyên Toán có $$25$$ người về tham dự. Một số người làm công tác hậu cần chuẩn bị tiệc họp mặt nên đã không bắt tay đầy đủ với bạn bè của mình (giả sử rằng mọi người nếu bắt tay nhau thì chỉ bắt tay một lần). Cuối buổi lớp trưởng nhận thấy rằng cứ mỗi ba bạn tùy ý thì có hai bạn nào đó đã bắt tay với nhau. Hỏi buổi họp mặt đó có ít nhất bao nhiêu cái bắt tay?

**Bài tập 16.** Có $$9$$ giáo viên dẫn đoàn tham dự Olympic. Trong thời gian chờ các học sinh tham gia kỳ thi họ bắt đầu trò chuyện làm quen với nhau. Tuy nhiên, thời gian chờ học sinh tương đối ngắn nên mọi người không thể làm quen hết với nhau. Nếu hai người nào đó làm quen với nhau và họ cùng thích một chủ đề nào đó của Toán thì cuối buổi trò chuyện họ sẽ trao đổi email cho nhau (để sau này có thể trao đổi tài liệu chẳng hạn). Ngược lại cuộc trò chuyện làm quen sẽ kết thúc mà không có trao đổi email. Hỏi cần có ít nhất bao nhiêu cuộc làm quen thì mới chắc chắn rằng luôn có $$3$$ người nào đó đã làm quen với nhau và cuối buổi trò chuyện hoặc là cả ba người không ai trao đổi email cho ai hoặc cả ba đôi một trao đổi email cho nhau.

## Tài liệu

[1] Junming Xu, *Theory and Application of Graphs*. Springer US, 2003.

[2] https://artofproblemsolving.com/community

[3] https://www.facebook.com/groups/vmo.tst

---

[^1]: Nhưng mãi đến giữa thế kỷ XIX người ta mới quay lại với chủ đề này với những nghiên cứu về mạng điện, về các mô hình tinh thể và về các cấu trúc phân tử của các chất. Sự phát triển của logic hình thức đã đẩy đến việc nghiên cứu các quan hệ hai ngôi dưới dạng đồ thị. Sau đó nhiều bài toán khác cũng đã được phát triển trên ngôn ngữ đồ thị.
[^2]: Chính vì điều đó mà trong chương trình đổi mới giáo dục nội dung Lý thuyết đồ thị được đưa vào giảng dạy cấp THPT.
[^3]: Ta quy ước $$C_{d_i}^2 = 0$$ với $$d_i = 0, 1$$.
[^4]: Ta quy ước $$C_{a_i}^2 = 0$$ với $$a_i = 0, 1$$.
[^5]: Đồ thị con thu được từ $$G'$$ bằng cách bỏ đi tất cả các cạnh có hai đỉnh thuộc $$\overline{N(X)}$$ là đồ thị hai phe $$K_{n-1, n}$$ đầy đủ.
[^6]: Mỗi đỉnh là một xâu nhị phân có $$n$$ ký tự, hai đỉnh được nối cạnh với nhau nếu hai xâu nhị phân sai khác nhau đúng một vị trí.
