---
layout: epsilon_article
issue_slug: "so-16"
slug: "08-dinh-huong-giai-mot-so-bai-toan-cuc-tri-to-hop-danh-cho-thcs"
section: "Toán học & Olympic"
title: "Định hướng giải một số bài toán cực trị tổ hợp dành cho THCS"
author: "Nguyễn Tất Thu"
pages: "71–79"
year: 2019
lang: vi
permalink: /epsilon/so-16/dinh-huong-giai-mot-so-bai-toan-cuc-tri-to-hop-danh-cho-thcs/
---

*Nguyễn Tất Thu - Đồng Nai*

## Giới thiệu

Trong bài viết này, chúng tôi trình bày một số phân tích để tìm hướng giải bài toán cực trị tổ hợp dành cho THCS.

### 0.1. Lý thuyết

Bài toán cực trị thường xuyên xuất hiện trong các bài toán tổ hợp. Để giải quyết bài toán cực trị ta cần vận dụng nhiều nội dung kiến thức liên quan của đại số, tổ hợp. Thông thường ta gặp các bài toán sau:

**Bài toán 1.** Tìm số nguyên dương $$k$$ nhỏ nhất (lớn nhất) sao cho mọi tập $$A$$ mà $$\lvert A\rvert = k$$ đều có tính chất $$T$$ nào đó.

*Hướng giải:* Xét một tập $$A$$ có tính chất đặc biệt nào đó mà $$\lvert A\rvert = m$$ và $$A$$ không thỏa tính chất $$T$$, suy ra $$k_{\min} \geqslant m + 1$$. Tiếp theo ta chứng minh mọi tập $$A$$ mà $$\lvert A\rvert = m + 1$$ đều có tính chất $$T$$. Vậy $$k_{\min} = m + 1$$.

Để chứng minh mọi tập $$A$$ mà $$\lvert A\rvert = m + 1$$ đều có tính chất $$T$$ thì ta có thể sử dụng nguyên lí Dirichlet hoặc kĩ thuật xây dựng tập hợp (xây dựng phần tử xuất phát).

**Bài toán 2.** Tìm số phần tử lớn nhất (nhỏ nhất) của tập $$A$$ gồm các phần tử có tính chất $$T$$.

*Hướng giải:* Đặt $$\lvert A\rvert = k$$, ta chứng minh $$k \leqslant m$$ ($$k \geqslant m$$), sau đó xây dựng một tập $$A_0$$ thỏa tính chất $$T$$ và $$\lvert A_0\rvert = m$$.

### 0.2. Các ví dụ

**Ví dụ 1.** Xét $$20$$ số nguyên dương đầu tiên $$1, 2, 3, \dots, 20$$. Hãy tìm số nguyên dương $$k$$ nhỏ nhất có tính chất: Với mỗi cách lấy ra $$k$$ số phân biệt từ $$20$$ số trên, đều lấy được hai số phân biệt $$a$$ và $$b$$ sao cho $$a + b$$ là số nguyên tố.

*Phân tích.* Để giải bài toán này ta thực hiện theo hai bước sau:

1. Chỉ ra một cách lấy ra một số phần tử lớn nhất có thể không thỏa bài toán. Để chọn ra các phần tử không thỏa bài toán, có nghĩa là ta cần chọn các phần tử, sao cho trong các phần tử lấy ra với hai số bất kì $$a, b$$ thì $$a + b$$ là hợp số. Điều đầu tiên ta nghĩ đến là ta chọn các số chẵn (vì khi đó tổng hai số lấy ra luôn là số chẵn lớn hơn $$2$$, nên nó là hợp số). Ta chọn được $$10$$ số chẵn, do đó $$k \geqslant 11$$.
2. Ta chứng minh rằng với mọi cách lấy $$11$$ số ta luôn chọn ra được hai số có tổng là số nguyên tố. Để chứng minh tồn tại ta có thể dùng nguyên lí Dirichlet. Để thực hiện điều này, ta chia các số $$1, 2, \dots, 20$$ thành $$10$$ cặp sao cho tổng mỗi cặp là một số nguyên tố. Ta có lời giải như sau.

*Chứng minh.* Xét tập hợp $$X = \{2; 4; 6; 8; 10; 12; 14; 16; 18; 20\}$$ ta thấy tổng của hai phần tử bất kì của tập hợp này đều không phải là số nguyên tố. Do đó $$k \geqslant 11$$, ta sẽ chứng minh $$k = 11$$ là số nhỏ nhất thỏa mãn yêu cầu bài toán.

Thật vậy, ta chia tập hợp $$A = \{1, 2, 3, \dots, 20\}$$ thành $$10$$ cặp số sau:

$$(1, 2); \; (3, 16); \; (4, 19); \; (5, 6); \; (7, 10); \; (8, 9); \; (11, 20); \; (12, 17); \; (13, 18); \; (14, 15).$$

Tổng của hai số trong mỗi cặp số trên là số nguyên tố. Khi đó mỗi tập con của $$A$$ có $$11$$ phần tử thì tồn tại ít nhất hai phần tử thuộc cùng vào một trong $$10$$ cặp số trên. Suy ra trong $$A$$ luôn có hai phần tử phân biệt có tổng là một số nguyên tố.

**Ví dụ 2.** Gọi $$A$$ là tập tất cả các số tự nhiên lẻ không chia hết cho $$5$$ và nhỏ hơn $$30$$. Tìm số $$k$$ nhỏ nhất sao cho mỗi tập con của $$A$$ gồm $$k$$ phần tử đều tồn tại hai số chia hết cho nhau?

*Chứng minh.* Ta có $$A = \{1; 3; 7; 9; 11; 13; 17; 19; 21; 23; 27; 29\}$$ nên số phần tử của $$A$$ là $$\lvert A\rvert = 12$$. Xét tập

$$A_0 = \{9; 11; 13; 17; 19; 21; 23; 29\}.$$

Dễ thấy hai phần tử bất kì thuộc $$A_0$$ thì không chia hết cho nhau. Từ đó ta suy ra được $$k \geqslant 9$$. Ta chứng minh $$k = 9$$ thỏa đề bài.

Xét $$S$$ là một tập con bất kì của $$A$$ và $$\lvert S\rvert = 9$$. Xét ba cặp $$\{21; 7\}$$, $$\{27; 9\}$$, $$\{1; 11\}$$, ta thấy mỗi cặp là bội của nhau. Nếu trong $$3$$ cặp trên có ít nhất một cặp thuộc $$S$$ thì bài toán được giải quyết. Giả sử trong ba cặp trên không có cặp nào cùng thuộc $$S$$, do $$\lvert S\rvert = 9$$ nên $$S$$ phải chứa một số trong mỗi cặp và chứa $$6$$ số còn lại. Từ đó suy ra trong $$S$$ phải có cặp $$\{3; 9\}$$ hoặc $$\{3; 27\}$$ và mỗi cặp này là bội của nhau. Hay nói cách khác trong $$S$$ luôn tồn tại hai số chia hết cho nhau. Vậy $$k_{\min} = 9$$.

*Lưu ý.* Mấu chốt trong bài toán trên là chúng ta phát hiện ra tập $$A_0$$ để từ đó ta khẳng định được $$k \geqslant 9$$ và dự đoán $$k_{\min} = 9$$. Để tìm tập $$A_0$$, ta liệt kê hết các số trong $$A$$ mà không có hai số nào là bội của nhau. Với bài toán này, việc tìm ra tập $$A_0$$ khá đơn giản.

**Ví dụ 3.** Cho tập hợp $$X = \{1; 2; 3; \dots; 2018\}$$ gồm $$2018$$ số nguyên dương đầu tiên. $$A$$ là một tập con của tập $$X$$ thỏa mãn: với $$x, y, z \in A$$; $$x < y < z$$ thì $$x, y, z$$ là độ dài ba cạnh của một tam giác. Hỏi tập hợp $$A$$ có nhiều nhất bao nhiêu phần tử?

*Phân tích.* Ta biết với điều kiện $$0 < x < y < z$$ thì $$x, y, z$$ là độ dài ba cạnh của tam giác khi và chỉ khi $$x + y > z$$. Vì $$z \in X$$ nên $$z \leqslant 2018$$. Do đó ta chỉ cần chọn $$x, y$$ sao cho $$x + y > 2018$$ thì hiển nhiên ta có $$x + y > z$$. Do đó ta xét tập $$A_0 = \{1009, 1010, \dots, 2018\}$$ thì với mọi $$x, y, z \in A_0$$ ta luôn có $$x + y > z$$. Ta dự đoán tập $$A$$ có nhiều nhất $$1010$$ phần tử. Để chứng minh khẳng định này ta có hai hướng để đi.

- *Hướng 1:* Ta chứng minh nếu tập $$A$$ thỏa yêu cầu bài toán thì $$\lvert A\rvert \leqslant 1010$$.
- *Hướng 2:* Với mọi tập con $$B$$ của $$X$$ mà $$\lvert B\rvert \geqslant 1011$$ thì trong $$B$$ tồn tại ba số $$x, y, z$$ không là độ dài ba cạnh của tam giác.

*Chứng minh.* Xét tập hợp $$A_0 = \{1009; 1010; \dots; 2018\}$$, ta có $$\lvert A_0\rvert = 1010$$ và với $$x, y, z \in A_0$$ mà $$x < y < z$$ thì ta có

$$x + y \geqslant 1009 + 1010 = 2019 > 2018 \geqslant z,$$

hay $$x, y, z$$ là độ dài ba cạnh của một tam giác.

*Cách 1:* Giả sử $$A = \{a_1; a_2; \dots; a_k\}$$ với $$a_1 < a_2 < \dots < a_k$$. Nếu $$a_k < 2018$$, đặt $$t = 2018 - a_k$$ và $$b_i = a_i + t$$ với $$i = 1, 2, \dots, k$$ thì tập $$\{b_1; b_2; \dots; b_k\}$$ cũng thỏa mãn bài toán và $$b_k = 2018$$. Do đó ta có thể giả sử $$a_k = 2018$$. Ta có $$a_1 + a_2 > a_k$$ và $$a_1 < a_2$$ nên

$$2a_2 > a_k = 2018 \implies a_2 > 1009 \implies a_2 \geqslant 1010.$$

Từ đây ta có $$A \setminus \{a_1\} \subset \{1010; 1011; \dots; 2018\}$$, do đó

$$\lvert A\rvert - 1 \leqslant 2018 - 1010 + 1 = 1009 \implies \lvert A\rvert \leqslant 1010.$$

Vậy $$\max \lvert A\rvert = 1010$$.

*Cách 2:* Tương tự như trên ta xét tập $$A = \{a_1, a_2, \dots, a_k = 2018\}$$ với $$k \geqslant 1011$$ và ba phần tử phân biệt thuộc $$A$$ luôn là độ dài ba cạnh của tam giác. Xét các cặp $$(i; 2018 - i)$$ với $$i = 1, \dots, 1008$$. Vì $$2018$$ thuộc $$A$$ nên trong mỗi cặp trên có nhiều nhất một số thuộc $$A$$, khi đó $$\lvert A\rvert \leqslant 1008 + 1 + 1 = 1010$$ (vô lí). Vậy tập $$A$$ có nhiều nhất $$1010$$ phần tử.

**Ví dụ 4.** Từ $$625$$ số tự nhiên $$1, 2, \dots, 624, 625$$ ta chọn ra $$k$$ số sao cho không có hai số nào có tổng bằng $$625$$. Tìm $$k$$ nhỏ nhất sao cho trong $$k$$ số chọn ra có ít nhất một số chính phương.

*Phân tích.* Để tìm $$\min k$$, trước hết ta chỉ ra cách chọn $$k$$ số (nhiều nhất có thể) sao cho không có hai số nào có tổng bằng $$625$$ và không có số nào là số chính phương.

Vì cần chọn ra $$k$$ số mà hai số có tổng khác $$625$$ nên trong các cặp $$(i; 625 - i)$$, $$i = 1, \dots, 312$$ ta chỉ chọn được nhiều nhất một số (do đó ta chọn nhiều nhất $$312$$ số), đồng thời trong $$k$$ số được chọn không có số nào là số chính phương, nên ta phải loại đi các số $$i \in \{1^2; 2^2; 3^2; \dots; 17^2\}$$. Hơn nữa, chỉ có $$i \in \{15^2, 7^2\}$$ thì $$i$$ và $$625 - i$$ đều là số chính phương, do đó ta có thể chọn tiếp các số $$625 - i^2$$ với $$i \in \{1; 2; \dots; 17\}$$ và $$i \neq 7, 15$$. Khi đó ta chọn được $$310$$ số. Chính vì vậy, ta dự đoán $$k = 311$$.

*Chứng minh.* Xét cách chọn ra $$310$$ số gồm $$2, 3, 5, \dots, 312$$ (gồm các số nguyên dương từ $$1$$ đến $$312$$ trừ các số chính phương) và các số có dạng $$625 - i^2$$ với $$i$$ thuộc các số nguyên dương từ $$1$$ đến $$17$$ và bỏ đi hai số $$7$$ và $$15$$. Ta có tất cả $$310$$ số và rõ ràng trong $$310$$ số này không có số nào là số chính phương và hai số bất kì có tổng luôn khác $$625$$. Suy ra $$k \geqslant 311$$.

Ta xét cách chọn ra $$311$$ số bất kì sao cho không có hai số nào có tổng bằng $$625$$. Ta chia $$625$$ số tự nhiên thành $$311$$ nhóm như sau: $$310$$ nhóm đầu, mỗi nhóm gồm hai số có tổng bằng $$625$$ tức là có dạng $$\{a, 625 - a\}$$ với $$a \neq 49, a \neq 225$$. Nhóm $$311$$ gồm $$5$$ số chính phương $$\{49, 225, 400, 576, 625\}$$. Vì $$311$$ số được chọn không có hai số nào có tổng bằng $$625$$ nên trong $$310$$ nhóm đầu ta chọn mỗi nhóm nhiều nhất $$1$$ số. Do đó, luôn có ít nhất một số thuộc nhóm $$311$$ được chọn. Số được chọn đó là một số chính phương. Vậy bài toán được chứng minh.

**Ví dụ 5.** Cho các số nguyên $$1 \leqslant a_1 < a_2 < \dots < a_n = 100$$ thỏa mãn: Với mọi $$i \geqslant 2$$, luôn tồn tại $$1 \leqslant p \leqslant q \leqslant r \leqslant i - 1$$ sao cho

$$a_i = a_p + a_q + a_r.$$

Tìm giá trị nhỏ nhất và giá trị lớn nhất của $$n$$?

*Phân tích.* Dễ thấy với $$n = 1, n = 2$$ thì bài toán không thỏa mãn. Xét $$n = 3$$ ta có $$a_2 = a_1 + a_1 + a_1 = 3a_1$$ và $$a_3$$ ta có thể chọn các khả năng

$$a_3 = 3a_2, \quad a_3 = a_2 + 2a_1, \quad a_3 = 2a_2 + a_1.$$

Do đó ta có thể chọn $$a_1 = 20, a_2 = 60$$ và $$a_3 = 100$$.

Để tìm $$\max n$$ ta xét thử các giá trị của $$a_1$$. Đầu tiên, dĩ nhiên ta xét $$a_1 = 1$$, khi đó $$a_2 = 3a_1 = 3$$. Tuy nhiên $$a_3$$ có nhiều khả năng, nhưng $$a_3$$ luôn là số lẻ, từ đó suy ra $$a_i$$ luôn là số lẻ, điều này trái với $$a_n = 100$$. Tương tự ta cũng thấy được $$a_1$$ không thể là số lẻ, do đó $$a_1$$ phải là số chẵn. Tiếp theo ta xét $$a_1 = 2$$, ta có $$a_2 = 6$$ khi đó $$a_i \equiv 2 \pmod 4$$ hay $$a_n = 100 \equiv 2 \pmod 4$$ (vô lí), do đó $$a_1$$ là bội của $$4$$. Tiếp theo ta xét $$a_1 = 4, a_2 = 12$$, khi đó $$a_3$$ có thể nhận các giá trị $$36, 20, 28$$. Do ta cần tìm giá trị lớn nhất của $$n$$ nên ta chọn $$a_3 = 20$$, từ đây ta có dự đoán $$a_{i+1} - a_i = 8$$. Khi đó

$$100 = a_n = (a_n - a_{n-1}) + \dots + (a_2 - a_1) + a_1 = 8(n - 1) + 4 \implies n = 13.$$

Do đó ta dự đoán $$\max n = 13$$.

*Chứng minh.* Ta thấy $$n \neq 1, 2$$ nên $$n \geqslant 3$$. Xét ba số $$a_1 = 20, a_2 = 60, a_3 = 100$$, ta có $$a_2 = a_1 + a_1 + a_1$$ và $$a_3 = a_2 + a_1 + a_1$$. Do đó $$\min n = 3$$.

Ta thấy nếu $$a_1 \equiv 1 \pmod 2$$ thì $$a_2 = 3a_1 \equiv 1 \pmod 2$$. Bằng quy nạp ta có $$a_i \equiv 1 \pmod 2 \; \forall i = 1, 2, \dots, n$$. Dẫn đến $$a_n = 100 \equiv 1 \pmod 2$$ (vô lí). Do đó $$a_1 \equiv 0 \pmod 2 \implies a_1 \equiv 0, 2 \pmod 4$$.

Nếu $$a_1 \equiv 2 \pmod 4$$ thì chứng minh tương tự ta có $$a_n = 100 \equiv 2 \pmod 4$$ (vô lí). Suy ra $$a_1 \equiv 0 \pmod 4$$ hay $$a_1 \equiv 0, 4 \pmod 8$$.

Chứng minh tương tự ta suy ra $$a_1 \equiv 4 \pmod 8$$ và $$a_i \equiv 4 \pmod 8 \; \forall i = 1, 2, \dots, n$$. Suy ra

$$a_{i+1} - a_i \vdots 8 \implies a_{i+1} - a_i \geqslant 8 \implies a_{i+1} \geqslant a_i + 8.$$

Do đó

$$100 = a_n \geqslant a_1 + 8(n - 1) \geqslant 4 + 8(n - 1) = 8n - 4 \implies n \leqslant 13.$$

Xét các số $$a_i = 8i - 4 \; \forall i = 1, 2, \dots, 13$$ ta có $$a_{i+1} = a_i + 8 = a_i + a_1 + a_1$$. Vậy $$\max n = 13$$.

**Ví dụ 6 (HSG Hà Nội năm 2017).** Trên bàn có $$100$$ tấm thẻ được đánh số từ $$1$$ đến $$100$$. Hai người $$A$$ và $$B$$ lần lượt mỗi người lấy một tấm thẻ trên bàn sao cho nếu người $$A$$ lấy tấm thẻ đánh số $$n$$ thì đảm bảo người $$B$$ chọn được tấm thẻ đánh số $$2n + 2$$. Hỏi người $$A$$ có thể lấy được nhiều nhất bao nhiêu tấm thẻ trên bàn thỏa mãn yêu cầu trên?

*Phân tích.* Vì $$B$$ viết số $$2n + 2$$, nên $$2n + 2$$ không vượt quá $$100$$, hay $$2n + 2 \leqslant 100 \iff n \leqslant 49$$, nghĩa là $$A$$ chỉ được viết các số không vượt quá $$49$$. Tuy nhiên $$A$$ không thể viết tất cả các số từ $$1$$ đến $$49$$, chẳng hạn $$A$$ viết số $$1$$ thì không thể viết số $$4 = 2 \cdot 1 + 2$$. Do đó, ta chia các số từ $$1$$ đến $$49$$, mỗi cặp có dạng $$n$$ và $$2n + 2$$. Khi đó trong mỗi cặp $$A$$ chỉ chọn được nhiều nhất $$1$$ số. Ta xét các cặp $$(1; 4)$$, $$(2; 6)$$, $$(3; 8)$$, $$(5; 12)$$, $$(7; 16)$$, $$(9; 20)$$, $$(10; 22)$$, $$(11; 24)$$, $$(13; 28)$$, $$(14; 30)$$, $$(15; 32)$$, $$(17; 36)$$, $$(18; 38)$$, $$(19; 40)$$, $$(21; 44)$$, $$(23; 46)$$ (có tất cả $$16$$ cặp). Còn lại các số chưa được chọn là $$25, 26, 27, 29, 31, 33, 34, 35, 37, 39, 41, 42, 43, 45, 47, 48, 49$$ (có tất cả $$17$$ số). Do đó, $$A$$ chọn được nhiều nhất $$16 + 17 = 33$$ số.

*Chứng minh.* Vì $$B$$ bốc thẻ $$2n + 2$$ nên $$2n + 2 \leqslant 100$$. Suy ra $$n \leqslant 49$$. Do đó, $$A$$ chỉ được bốc các thẻ đánh từ $$1$$ đến $$49$$.

Bây giờ, ta chia tập $$\{1; 2; \dots; 49\}$$ thành $$33$$ tập con như sau:

- $$\{1; 4\}, \{3; 8\}, \{5; 12\}, \dots, \{23; 48\}$$ và $$\{2; 6\}, \{10; 22\}, \{14; 30\}, \{18; 38\}$$ ($$16$$ nhóm)
- $$\{25\}, \{27\}, \{29\}, \dots, \{49\}$$ và $$\{26\}, \{34\}, \{42\}, \{46\}$$ ($$17$$ nhóm)

Ở mỗi nhóm, $$A$$ được chọn tối đa một số. Nếu $$A$$ chọn nhiều hơn $$34$$ số trong các số từ $$1$$ đến $$49$$ thì theo nguyên lý Dirichlet, tồn tại hai số thuộc cùng một nhóm (vô lý). Do đó, $$A$$ được chọn không quá $$33$$ số.

Mặt khác, $$A$$ có thể chọn $$33$$ số gồm $$25$$ số lẻ không vượt quá $$49$$ và $$8$$ số chẵn $$2; 10; 14; 18; 26; 34; 42; 46$$ (hoặc $$2; 10; 14; 18; 34; 42; 48$$ cùng các số thích hợp) thì thỏa mãn yêu cầu đề bài.

Vậy người $$A$$ có thể lấy nhiều nhất $$33$$ tấm thẻ trên bàn thỏa mãn yêu cầu trên.

**Ví dụ 7 (HSG Hà Tĩnh 2019).** Cho bảng ô vuông $$(2n + 1) \times (2n + 1)$$ ($$n \geqslant 3$$), ta điền vào các ô vuông đơn vị của bảng các số $$0, 1$$ xen kẽ nhau. Biết bốn ô vuông ở bốn góc của bảng đều được điền số $$1$$. Tìm số $$k$$ nhỏ nhất các hình chữ $$L$$ (hình vuông $$2 \times 2$$ bỏ đi một ô vuông bất kỳ) sao cho có thể phủ tất cả các ô vuông chứa số $$1$$ bởi $$k$$ hình chữ $$L$$ không chồng lên nhau.

*Phân tích.* Trước hết ta thử với $$n = 3$$, khi đó ta có bảng $$7 \times 7$$ như hình dưới.

![Bảng 7x7 điền các số 0 và 1 xen kẽ](/public/epsilon/so-16/figures/fig08-1.svg)

Ta thấy số $$1$$ chỉ nằm ở các ô $$(i; j)$$ với $$i, j$$ cùng lẻ hoặc cùng chẵn. Số các số $$1$$ nằm ở ô $$i, j$$ cùng lẻ là $$16$$ và các ô $$i, j$$ cùng chẵn là $$9$$. Hơn nữa mỗi hình chữ $$L$$ phủ nhiều nhất $$1$$ số $$1$$ ở ô $$i, j$$ lẻ (và nhiều nhất $$1$$ số $$1$$ ở ô $$i, j$$ chẵn). Do đó, ta thấy cần ít nhất $$16$$ hình chữ $$L$$ để phủ bảng. Ta có thể chỉ ra một cách phủ hình vuông bởi $$16$$ hình chữ $$L$$ như sau (thể hiện $$8$$ hình chữ $$L$$ ở phần trên, phần còn lại ta lấy đối xứng qua ô ở vị trí $$(4; 4)$$). Vậy $$n = 3$$ thì ta có đáp số là $$16$$.

![Cách phủ nửa trên bảng 7x7 bằng 8 hình chữ L](/public/epsilon/so-16/figures/fig08-2.svg)

Xét trường hợp tổng quát, tương tự như trên ta thấy có $$(n + 1)^2$$ số $$1$$ nằm ở các ô $$(i; j)$$ với $$i, j$$ lẻ. Do đó, số hình chữ $$L$$ cần dùng ít nhất là $$(n + 1)^2$$. Phần còn lại là chỉ ra cách phủ bởi $$(n + 1)^2$$ hình chữ $$L$$.

*Chứng minh.* Ta sẽ chứng minh bằng quy nạp là số hình chữ $$L$$ ít nhất cần dùng là $$(n + 1)^2$$. Thật vậy, với bảng $$(2n + 1) \times (2n + 1)$$ ô vuông ta xét các ô vuông vị trí $$(i, j)$$ với $$i, j$$ lẻ. Rõ ràng các ô đó chứa số $$1$$ và mỗi hình chữ $$L$$ chỉ chứa được một ô. Mặt khác số các ô vuông vị trí $$(i, j)$$ với $$i, j$$ lẻ là $$(n + 1)^2$$. Vì vậy số hình chữ $$L$$ cần dùng tối thiểu là $$(n + 1)^2$$.

Ta sẽ chứng minh có thể dùng $$(n + 1)^2$$ hình chữ $$L$$ để phủ được theo yêu cầu của bài toán. Khi $$n = 3$$ ta dễ thấy phủ được bảng ô vuông $$7 \times 7$$ bằng $$16$$ hình chữ $$L$$ như hình trên.

Giả sử với bảng $$(2n + 1) \times (2n + 1)$$ có thể phủ được bởi $$(n + 1)^2$$ hình chữ $$L$$ thỏa mãn. Xét bảng $$(2n + 3) \times (2n + 3)$$, chia bảng này thành $$4$$ bảng con đó là

$$(2n + 1) \times (2n + 1); \quad 2 \times 2; \quad 2 \times (2n + 1); \quad (2n + 1) \times 2.$$

Ta thấy mỗi bảng $$(2n + 1) \times 2$$ và $$2 \times (2n + 1)$$ có thể phủ được bằng $$n + 1$$ hình chữ $$L$$, cụ thể như sau: Đối với hình $$2 \times (2n + 1)$$ chia làm $$2$$ phần gồm $$1$$ hình $$2 \times 3$$ và $$(n - 1)$$ hình $$2 \times 2$$. Hình $$2 \times 3$$ phủ bởi $$2$$ hình chữ $$L$$; mỗi hình $$2 \times 2$$ phủ bởi $$1$$ hình chữ $$L$$, như vậy có $$n + 1$$ hình chữ $$L$$ phủ hết các chữ số $$1$$ của hình $$2 \times (2n + 1)$$. Tương tự cho hình $$(2n + 1) \times 2$$.

Bảng $$2 \times 2$$ có thể phủ được bằng một hình chữ $$L$$. Do đó theo giả thiết quy nạp thì số hình chữ $$L$$ có thể dùng để phủ là

$$(n + 1)^2 + 2(n + 1) + 1 = (n + 2)^2.$$

Do đó ta có điều phải chứng minh. Kết luận $$k = (n + 1)^2$$. $$\square$$

### 0.3. Bài tập

**Bài tập 1.** Cho tập hợp $$A$$ gồm $$100$$ số nguyên dương từ số $$1$$ đến số $$100$$. Tìm số nguyên dương $$k$$ nhỏ nhất sao cho mọi cách chọn ra $$k$$ phần tử tập hợp $$A$$ thì trong đó luôn có ba số là độ dài ba cạnh của một tam giác.

**Bài tập 2.** Cho tập $$A$$ gồm $$16$$ số nguyên dương đầu tiên. Hãy tìm số nguyên dương $$k$$ nhỏ nhất có tính chất: Trong mỗi tập con có $$k$$ phần tử của $$A$$ đều tồn tại hai số phân biệt $$a, b$$ sao cho $$a^2 + b^2$$ là số nguyên tố.

**Bài tập 3.** Cho tập hợp $$X$$ và $$M$$ là tập hợp con của tập $$X$$ có tính chất $$T$$ nếu: tích của $$3$$ phần tử phân biệt bất kì trong $$M$$ đều không là số chính phương. Tìm số phần tử lớn nhất của $$M$$.

**Bài tập 4.** Cho tập hợp $$X = \{1, 2, 3, \dots, 16\}$$ và $$M$$ là tập hợp con của tập $$X$$ có tính chất $$T$$ nếu: $$M$$ không chứa ba phần tử nào đôi một nguyên tố cùng nhau. Tìm số phần tử lớn nhất của $$M$$.

**Bài tập 5.** Cho tập hợp $$M = \{1, 2, \dots, n\}$$, $$n \geqslant 2$$. Hãy tìm số $$m$$ nhỏ nhất sao cho trong mỗi tập con chứa $$m$$ phần tử của $$M$$ đều tồn tại ít nhất hai số $$a, b$$ mà số này là bội của số kia.

**Bài tập 6 (Ninh Bình).** Tìm số nguyên dương $$n$$ nhỏ nhất sao cho nếu $$a_1, a_2, \dots, a_n$$ là $$n$$ số phân biệt tùy ý được chọn từ tập $$X = \{1; 2; \dots; 17\}$$ ta luôn tìm được số nguyên dương $$k$$ sao cho phương trình $$a_i - a_j = k$$ có ít nhất $$k$$ nghiệm.

**Bài tập 7.** Cho tập hợp $$X = \{2, 3, 4, \dots, 2014\}$$. Tìm số nguyên dương nhỏ nhất $$n$$ sao cho với mọi cách chọn $$n$$ số nguyên tố cùng nhau từ tập $$X$$ thì ta luôn chọn được ít nhất một số nguyên tố.

**Bài tập 8 (SP Hà Nội 2014-2015).** Một bộ ba số nguyên dương $$(x; y; z)$$ được gọi là một bộ ba Pythagore nếu $$x^2 + y^2 = z^2$$. Tìm số $$k$$ nhỏ nhất sao cho mỗi tập con gồm $$k$$ phần tử của tập $$S = \{1, 2, 3, \dots, 25\}$$ luôn có ba phần tử tạo thành một bộ ba Pythagore.

**Bài tập 9 (Brasil 2015).** Cho tập $$S = \{1, 2, \dots, 6n\}$$, $$n \geqslant 2$$. Tìm số nguyên dương $$k$$ lớn nhất sao cho khẳng định sau đúng: mỗi tập con $$A$$ của $$S$$, $$\lvert A\rvert = 4n$$, có ít nhất $$k$$ cặp $$(a, b)$$, $$a < b$$ và $$a \mid b$$.

**Bài tập 10.** Cho $$X$$ là một tập con của tập $$\{1, 2, 3, \dots, 10000\}$$, sao cho nếu $$a, b$$ nằm trong $$X$$ thì $$ab$$ không nằm trong $$X$$. Tìm số phần tử lớn nhất của tập $$X$$.

**Bài tập 11.** Cho $$A$$ là một tập con của tập hợp $$\{1; 2; 3; \dots; 100\}$$, $$A$$ có phần tử nhỏ nhất là $$1$$ và phần tử lớn nhất là $$100$$. Giả sử $$A$$ có tính chất: Với mỗi phần tử $$x$$ của $$A$$, $$x \neq 1$$ thì $$x$$ hoặc bằng tổng của hai phần tử thuộc $$A$$ hoặc bằng hai lần một phần tử thuộc $$A$$. Tìm số phần tử nhỏ nhất có thể của tập hợp $$A$$.

**Bài tập 12.** Cho $$A$$ là tập con của tập $$X = \{1; 2; 3; \dots; 2018\}$$ sao cho với hai số $$a_i, a_j \in A$$ mà $$a_i \neq a_j$$ thì tồn tại đúng một tam giác cân có độ dài các cạnh là $$a_i, a_j$$. Hỏi tập $$A$$ có nhiều nhất bao nhiêu phần tử?

**Bài tập 13.** Cho $$A$$ là tập con của tập các số nguyên dương thỏa mãn: với mọi $$x, y \in A$$ mà $$x \neq y$$ thì ta có $$\lvert x - y\rvert \geqslant \frac{xy}{25}$$. Tìm số phần tử lớn nhất của tập $$A$$?

**Bài tập 14 (Hà Tĩnh Ngày 1-2015).** Cho tập $$S$$ là tập hợp tất cả các bộ số, mỗi bộ gồm $$2014 \times 2014$$ số thực bất kỳ thuộc đoạn $$[-1; 1]$$ và có tổng bằng $$0$$. Xét một bảng ô vuông kích thước $$2014 \times 2014$$. Tìm số dương $$k$$ nhỏ nhất sao cho nếu điền bất kỳ một bộ số thuộc tập $$S$$ vào bảng, mỗi ô một số thì tồn tại ít nhất một hàng hoặc một cột có giá trị tuyệt đối của tổng các số trên hàng đó hoặc trên cột đó không vượt quá $$k$$.

**Bài tập 15.** Giả sử $$S$$ là tập con của tập $$A = \{1; 2; 3; \dots; 14; 15\}$$ thỏa mãn: tích $$3$$ phần tử bất kỳ thuộc $$S$$ không là số chính phương. Tìm số phần tử lớn nhất của $$S$$.

**Bài tập 16.** Trong mặt phẳng cho $$100$$ điểm được tô bởi hai màu đỏ và trắng sao cho, mỗi điểm tô màu đỏ là tâm của một đường tròn đi qua ít nhất ba điểm màu trắng. Hỏi số điểm trắng ít nhất là bao nhiêu?

**Bài tập 17.** Một tập $$A$$ gồm các số nguyên dương được gọi là "đều", nếu sau khi bỏ đi một phần tử bất kì thì ta có thể chia các phần tử còn lại thành hai tập có tổng các phần tử bằng nhau. Tìm số phần tử nhỏ nhất của một tập "đều".

**Bài tập 18.** Cho $$X = \{1; 2; \dots; 2013\}$$ và $$A \subset X, \; \lvert A\rvert = n$$. Tìm $$n$$ nhỏ nhất sao cho với mọi cách chọn tập $$A$$ ta luôn tìm được $$a, b \in A : \frac{a}{b} = 3$$.

**Bài tập 19 (China 2001).** Tìm số nguyên dương $$m$$ nhỏ nhất sao cho với mọi tập con $$A$$ của tập $$X = \{1, 2, 3, \dots, 2001\}$$ đều có hai phần tử $$a, b$$ (không nhất thiết phân biệt) thỏa $$a + b = 2^n$$ với $$n$$ là số nguyên dương nào đó.

**Bài tập 20 (P33).** Hỏi trên mặt phẳng, có thể vẽ được nhiều nhất bao nhiêu tam giác mà hai tam giác bất kì (trong số đó) đều có đúng một đỉnh chung và không có điểm nào là đỉnh chung của tất cả các tam giác.

**Bài tập 21 (PTNK 2017-2018).** Gọi $$S$$ là tập con của tập $$X = \{1, 2, \dots, 2017\}$$ sao cho $$S$$ không chứa hai phần tử mà phần tử này chia hết cho phần tử kia và cũng không chứa hai phần tử nguyên tố cùng nhau. Tìm số phần tử lớn nhất của $$S$$.

**Bài tập 22.** Cho một bảng ô vuông $$2017 \times 2019$$. Ta tô màu các ô vuông đơn vị của bảng bởi màu đỏ. Hỏi ta có thể tô nhiều nhất bao nhiêu ô vuông sao cho mỗi hình vuông $$2 \times 2$$ của bảng chứa nhiều nhất $$2$$ ô được tô màu?
