---
layout: epsilon_article
issue_slug: "so-09"
slug: "22-loi-giai-de-thi-toan-quoc-te-formula-of-unity-the-third-millennium"
section: "Đề thi - Lời giải"
title: "Lời giải đề thi Toán quốc tế Formula of Unity - The Third Millennium"
author: "Ban biên tập"
pages: "191–197"
year: 2016
lang: vi
permalink: /epsilon/so-09/loi-giai-de-thi-toan-quoc-te-formula-of-unity-the-third-millennium/
---

*Ban biên tập*

Tiếp theo Epsilon số 6, Ban biên tập xin giới thiệu với bạn đọc lời giải của đề thi của kỳ thi Formula of Unity. Phần 1 gồm các đề của khối lớp 5, 6, 7, 8. Các khối còn lại sẽ được giới thiệu vào kỳ tới.

## 1. Đề thi cho khối lớp R5

**Bài 1.** Peter, Basil và Anatoly góp tiền tiết kiệm để mua một quả bóng giá $$9$$ đô la. Biết rằng, số tiền góp của mỗi người không nhiều hơn một nửa tổng số tiền góp của hai người còn lại. Hỏi Peter đã đóng góp bao nhiêu tiền?

**Lời giải.** Nếu số tiền của ba bạn không bằng nhau thì phải có người có nhiều tiền nhất. Giả sử người đó là Peter. Khi đó, số tiền của Peter sẽ nhiều hơn trung bình cộng số tiền của hai bạn còn lại. Tuy nhiên, theo đề bài thì số tiền của Peter lại không nhiều hơn nửa tổng số tiền của hai bạn còn lại. Do đó, số tiền của 3 bạn đã góp là bằng nhau và bằng $$3$$ đô la.

**Bài 2.** Pauline viết hai số $$A$$ và $$B$$ lên bảng. Victoria xóa hai số $$A, B$$ và viết tổng $$C$$ và tích $$D$$ của chúng. Sau đó, Pauline lại xoá hai số $$C$$ và $$D$$; thay bởi tổng $$E$$ và tích $$F$$ của chúng. Biết rằng một trong hai số $$E$$ và $$F$$ là số lẻ. Hỏi đó là số nào?

**Lời giải.** Theo đề bài thì:

$$\begin{aligned}
C &= A + B \\
D &= AB \\
E &= A + B + AB \\
F &= (A + B)AB
\end{aligned}$$

Ta thấy $$F$$ luôn là số chẵn, vì nếu trong $$2$$ số $$A, B$$ có một số chẵn thì $$F$$ chẵn; còn nếu $$A, B$$ cùng lẻ thì $$A + B$$ chẵn và $$F$$ cũng chẵn.

Do đó, nếu một trong hai số $$E, F$$ lẻ thì số đó chỉ có thể là $$E$$ (chẳng hạn khi $$A$$ chẵn, $$B$$ lẻ).

**Bài 3.** Ta nói rằng học sinh $$A$$ học tốt hơn học sinh $$B$$ nếu điểm của $$A$$ cao hơn điểm của $$B$$ trong phần lớn các bài kiểm tra. Sau $$3$$ bài kiểm tra, thầy giáo nhận xét rằng học sinh $$A$$ học tốt hơn học sinh $$B$$, học sinh $$B$$ học tốt hơn học sinh $$C$$ và học sinh $$C$$ lại học tốt hơn học sinh $$A$$. Liệu điều này có thể xảy ra không?

**Lời giải.** Điều này có thể xảy ra. Ta đưa ra một ví dụ sau:

1. Học sinh $$A$$ được: $$9, 10, 8$$.
2. Học sinh $$B$$ được: $$8, 9, 10$$.
3. Học sinh $$C$$ được: $$10, 8, 9$$.

*Ghi chú:* Bài này có lẽ lấy ý tưởng từ đề IMO Shortlist 2014 như sau: Có một bộ bài có vô số quân mà mỗi quân được viết bởi $$1$$ số thực; ngoài ra, với mỗi số thực $$x$$ thì chỉ có đúng một quân được viết số $$x$$.

Hai người chơi lựa chọn tùy ý $$2$$ tập hợp rời nhau $$A, B$$ mà mỗi tập gồm $$100$$ quân bài từ bộ bài trên. Nhiệm vụ của chúng ta là chọn một luật chơi nào đó để căn cứ trên các quân bài đã chọn, có thể xác định ai là người thắng cuộc. Đặc biệt, luật đó lại phải thỏa mãn một số ràng buộc như sau:

1. Nó chỉ dựa trên việc so sánh các số được viết trên hai bộ $$100$$ quân bài (không quan tâm đến giá trị cụ thể của chúng là bao nhiêu).
2. Nếu liệt kê các tập hợp theo thứ tự tăng dần: $$A = \{a_1, a_2, \ldots, a_{100}\}$$ và $$B = \{b_1, b_2, \ldots, b_{100}\}$$, ngoài ra, ta có $$a_i > b_i$$ với $$i = 1, 2, 3, \ldots, 100$$ thì khi đó $$A$$ phải thắng $$B$$.
3. Nếu có $$3$$ người chơi lần lượt chọn được ba bộ $$100$$ quân bài là $$A, B, C$$ mà bộ $$A$$ thắng bộ $$B$$, bộ $$B$$ thắng bộ $$C$$ thì bộ $$A$$ cũng phải thắng bộ $$C$$.

Hỏi có tất cả bao nhiêu cách định nghĩa luật chơi như thế?

Hai luật chơi là khác nhau nếu tồn tại $$2$$ tập hợp $$A, B$$ mà $$A$$ thắng $$B$$ trong luật này, nhưng lại thua $$B$$ trong luật kia.

**Bài 4.** Nếu Leon bị điểm kém ở trường, cậu ta sẽ dành cả buổi tối để nói dối mẹ. Còn nếu ngược lại, cậu ta sẽ luôn nói thật. Leon có một cô em gái luôn được mẹ cho kẹo nếu như hôm đó cô bé không bị điểm kém. Một buổi tối, Leon nói với mẹ: “Hôm nay con bị nhiều điểm kém hơn em”. Hỏi cô em gái của Leon có được mẹ cho kẹo hay không?

**Lời giải.** Câu nói của Leon không thể là câu nói thật. Suy ra Leon bị điểm kém và em gái Leon có số điểm kém bằng hoặc nhiều hơn Leon. Suy ra cô em gái của Leon không được mẹ cho kẹo. Câu trả lời là phủ định.

**Bài 5.** Một tờ lịch ma thuật chỉ đúng ngày tất cả các ngày chẵn của tháng và sai ngày vào tất cả các ngày lẻ. Hỏi số lớn nhất các ngày liên tiếp nhau được ghi cùng ngày trên lịch là bao nhiêu? Và ngày đó có thể là ngày nào trong tháng?

**Lời giải.** Số lớn nhất thỏa mãn là $$4$$. Đó là các ngày $$31, 1, 2, 3$$ và được ghi là ngày $$2$$.

**Bài 6.** Có bao nhiêu số có biểu diễn thập phân gồm $$10$$ chữ số khác nhau và có chứa đoạn $$0123$$?

**Lời giải.** Coi $$0123$$ là $$1$$ chữ số, còn $$4, 5, 6, 7, 8, 9$$ là $$6$$ chữ số khác. Vì $$0123$$ không được xếp đầu nên có $$6$$ cách chọn vị trí cho $$0123$$. Sau đó có $$6!$$ cách xếp $$6$$ chữ số còn lại vào $$6$$ chỗ còn lại. Đáp số là $$6 \cdot 6! = 4320$$.

**Bài 7.** Hình vuông $$8 \times 8$$ được vẽ trên tờ giấy kẻ ô vuông dọc theo các đường kẻ. Alex cắt hình vuông $$8 \times 8$$ theo các đường kẻ thành $$7$$ phần với chu vi bằng nhau. Hãy chỉ ra một cách cắt của Alex.

**Lời giải.** Cách cắt mô tả như hình bên dưới:

![Cách cắt hình vuông 8x8 thành 7 phần](/public/epsilon/so-09/figures/fig22-01.svg)

## 2. Đề thi cho khối lớp R6

**Bài 1.** Có $$14$$ người ngồi quanh một vòng tròn. Peter, Victoria, Anatoly và Genghis đang ngồi cạnh nhau theo thứ tự và các bạn có các đồng xu mệnh giá $$1, 2, 5$$ và $$10$$ rúp. Một người bất kì có thể đưa một đồng xu của mình cho người ở bên trái hoặc bên phải của mình nếu có đúng $$3$$ người ngồi giữa họ. Sau một lúc chuyển như vậy, các bạn Peter, Victoria, Anatoly và Genghis lại nhận được các đồng xu. Hỏi lúc này, bạn nào đang cầm đồng xu nào? Hãy chỉ ra tất cả các khả năng và chứng minh không còn trường hợp nào khác.

**Lời giải.** Ta thấy người số $$1$$ sẽ có thể lần lượt chuyển tiền cho người thứ $$5, 9, 13, 3, \ldots$$ tức là những người vị trí lẻ sẽ chuyển tiền cho nhau. Tương tự, những người ở vị trí chẵn chuyển tiền cho nhau. Suy ra các phương án trên là tất cả các phương án thỏa mãn: $$(1, 2, 5, 10)$$; $$(1, 10, 5, 2)$$; $$(5, 2, 1, 10)$$; $$(5, 10, 1, 2)$$.

**Bài 2.** Pauline viết hai số $$A$$ và $$B$$ lên bảng. Victoria xóa hai số $$A, B$$ và viết tổng $$C$$ và tích $$D$$ của chúng. Sau đó, Pauline lại xoá hai số $$C$$ và $$D$$; thay bởi tổng $$E$$ và tích $$F$$ của chúng. Biết rằng một trong hai số $$E$$ và $$F$$ là số lẻ. Hỏi đó là số nào?

**Lời giải.** Xem lời giải của phần trước.

**Bài 3.** Ta nói rằng học sinh $$A$$ học tốt hơn học sinh $$B$$ nếu điểm của $$A$$ cao hơn điểm của $$B$$ trong phần lớn các bài kiểm tra. Sau $$3$$ bài kiểm tra, thầy giáo nhận xét rằng học sinh $$A$$ học tốt hơn học sinh $$B$$, học sinh $$B$$ học tốt hơn học sinh $$C$$ và học sinh $$C$$ lại học tốt hơn học sinh $$A$$. Liệu điều này có thể xảy ra không?

**Lời giải.** Xem lời giải của phần trước.

**Bài 4.** Nếu Leon bị điểm kém ở trường, cậu ta sẽ dành cả buổi tối để nói dối mẹ. Còn nếu ngược lại, cậu ta sẽ luôn nói thật. Leon có một cô em gái luôn được mẹ cho kẹo nếu như hôm đó cô bé không bị điểm kém. Một buổi tối, Leon nói với mẹ: “Hôm nay con bị nhiều điểm kém hơn em”. Hỏi cô em gái của Leon có được mẹ cho kẹo hay không?

**Lời giải.** Xem lời giải của phần trước.

**Bài 5.** Một tờ lịch ma thuật chỉ đúng ngày tất cả các ngày chẵn của tháng và sai ngày vào tất cả các ngày lẻ. Hỏi số lớn nhất các ngày liên tiếp nhau được ghi cùng ngày trên lịch là bao nhiêu? Và ngày đó có thể là ngày nào trong tháng?

**Lời giải.** Xem lời giải của phần trước.

**Bài 6.** Có bao nhiêu số có biểu diễn thập phân gồm $$10$$ chữ số khác nhau và có chứa đoạn $$0123$$ hoặc đoạn $$3210$$?

**Lời giải.** Kết quả là $$6 \cdot 6! + 7! = 9360$$. Lập luận tương tự bài 6 của lớp 5.

**Bài 7.** Hình vuông $$8 \times 8$$ được vẽ trên tờ giấy kẻ ô vuông dọc theo các đường kẻ. Alex cắt hình vuông $$8 \times 8$$ theo các đường kẻ thành $$7$$ phần với chu vi bằng nhau. Hãy chỉ ra một cách cắt của Alex.

**Lời giải.** Xem lời giải của phần trước.

## 3. Đề thi dành cho khối lớp R7

**Bài 1.** Một tờ lịch ma thuật chỉ đúng ngày tất cả các ngày chẵn của tháng và sai ngày vào tất cả các ngày lẻ. Hỏi số lớn nhất các ngày liên tiếp nhau được ghi cùng ngày trên lịch là bao nhiêu? Và ngày đó có thể là những ngày nào?

**Lời giải.** Xem lời giải của phần trước.

**Bài 2.** Hãy điền vào các ô của bảng vuông $$5 \times 5$$ các số nguyên dương phân biệt sao cho tổng các số trên mỗi hàng, mỗi cột là bằng nhau và nhỏ nhất có thể. Biết rằng, các số $$1, 2, 3, 4, 2015$$ đã được điền trước trên một đường chéo.

**Lời giải.** Do các số là phân biệt nên tổng $$8$$ số cùng hàng hoặc cùng cột với $$2015$$ tối thiểu là $$5 + 6 + \cdots + 12 = 68$$. Suy ra tổng chung của các hàng, các cột phải ít nhất bằng $$2015 + 34 = 2049$$. Và ta có thể sắp được như sau:

| | | | | |
| :---: | :---: | :---: | :---: | :---: |
| $$1$$ | | | | $$7$$ |
| | $$2$$ | | | $$8$$ |
| | | $$3$$ | | $$9$$ |
| | | | $$4$$ | $$10$$ |
| $$5$$ | $$6$$ | $$11$$ | $$12$$ | $$2015$$ |

**Bài 3.** Hình vuông $$8 \times 8$$ được vẽ trên tờ giấy kẻ ô vuông dọc theo các đường kẻ. Alex cắt hình vuông $$8 \times 8$$ theo các đường kẻ thành $$7$$ phần với chu vi bằng nhau. Hãy chỉ ra một cách cắt của Alex.

**Lời giải.** Xem lời giải của phần trước.

**Bài 4.** Có $$27$$ con gián tham gia một cuộc chạy đua. Trong mỗi vòng sẽ có ba con gián chạy. Mỗi con gián chạy với tốc độ cố định, không đổi giữa các vòng đua, và tốc độ của các con gián là đôi một khác nhau. Sau mỗi vòng, người ta ghi lại thứ tự về đích của các con gián tham gia vòng đua đó. Hỏi $$14$$ vòng đua có đủ để xác định chính xác theo thứ tự hai con gián chạy nhanh nhất không?

**Lời giải.** Câu trả lời là khẳng định.

Ta dùng $$9$$ vòng đầu loại $$9$$ con chậm nhất. $$3$$ vòng tiếp theo chọn ra con nhanh nhất trong $$9$$ con nhanh nhất và loại $$3$$ con chậm nhất. Vòng $$13$$ chọn ra con nhanh nhất (vô địch) trong $$3$$ con nhanh nhất. Lúc này chỉ còn $$3$$ con có thể đứng nhì là con đứng nhì ở vòng $$13$$, con đứng nhì trong cuộc đua với con vô địch ở vòng $$3$$ trận và con đứng nhì ở cuộc đua với con vô địch ở $$9$$ vòng đầu. Dùng trận $$14$$ để tìm ra con thứ nhì từ $$3$$ con này.

**Bài 5.** Ta nói rằng học sinh $$A$$ học tốt hơn học sinh $$B$$ nếu điểm của $$A$$ cao hơn điểm của $$B$$ trong phần lớn các bài kiểm tra. Sau $$3$$ bài kiểm tra, thầy giáo nhận xét rằng học sinh $$A$$ học tốt hơn học sinh $$B$$; học sinh $$B$$ học tốt hơn học sinh $$C$$ và học sinh $$C$$ lại học tốt hơn học sinh $$A$$. Liệu điều này có thể xảy ra không?

**Lời giải.** Xem lời giải của phần trước.

**Bài 6.** Ta nói một số nguyên dương là đẹp nếu nó là tích các giai thừa của các số nguyên tố (không nhất thiết phải phân biệt). Ta gọi một số hữu tỉ dương là tốt nếu nó là tỉ số giữa hai số nguyên dương đẹp. Chứng minh rằng tất cả các số hữu tỉ dương đều tốt.

**Lời giải.** Trước hết, ta thấy rằng nếu một số hữu tỉ dương là tốt thì tích và thương của chúng cũng đều tốt.

Ngoài ra, mỗi số nguyên dương $$n$$ đều có thể viết thành $$\frac{n!}{(n - 1)!}$$.

Từ đó, ta đưa bài toán về chứng minh mọi số nguyên dương đều tốt và ta sẽ thực hiện điều này bằng quy nạp.

- Với $$n = 1$$, ta có $$1 = \frac{2!}{2!}$$ là số tốt.
- Với $$n = 2$$, ta có $$2 = \frac{2! \cdot 2!}{2!}$$ cũng là số tốt.
- Với $$n = 3$$, ta có $$3 = \frac{3!}{2!}$$ cũng là số tốt.

Khi đó, với $$n \geqslant 4$$, nếu nó là hợp số, ta có thể viết nó thành tích của các số nguyên tố nhỏ hơn và theo giả thiết quy nạp, nó cũng là số tốt.

Nếu $$n \geqslant 4$$ là số nguyên tố, ta viết $$n = \frac{n!}{(n - 1)!}$$ và $$n - 1$$ là hợp số, khi đó nó cũng là số tốt nên suy ra $$n$$ là số tốt.

Theo nguyên lý quy nạp thì nhận xét được chứng minh. Bài toán được giải quyết.

Chẳng hạn $$5 = \frac{5!}{4!} = \frac{5!}{2 \cdot 3 \cdot 4} = \frac{5!}{2^3 \cdot 3} = \frac{5! \cdot 2!}{(2!)^3 \cdot 3!}$$.

**Bài 7.** Ta gọi một số nguyên dương là đẹp nếu dãy các chữ số của nó tăng thực sự, ví dụ $$1589$$ là số đẹp còn $$447$$ thì không. Hãy tìm số nhỏ nhất các số nguyên dương đẹp với tổng là $$2015$$.

**Lời giải.** Ta sẽ cần $$3$$ số là: $$1789 + 189 + 37 = 2015$$. Rõ ràng bản thân số $$2015$$ không đẹp nên không thể dùng $$1$$ số để biểu diễn.

Ta sẽ chứng minh rằng không thể dùng $$2$$ số để biểu diễn được $$2015$$.

Giả sử $$x + y = 2015$$ và $$x < y$$ (hai số này không thể bằng nhau vì $$2015$$ lẻ). Dễ thấy rằng số đẹp lớn nhất không vượt quá $$2015$$ là $$1789$$. Suy ra $$x < y \leqslant 1789$$.

Dễ thấy nếu cả hai số cùng có $$4$$ chữ số trở lên thì không thỏa nên ta có thể đặt $$x = \overline{abc}$$, $$y = \overline{1def}$$, trong đó $$0 < a < b < c$$, $$1 < d < e < f$$. Ta thấy $$\overline{abc} + \overline{1def} = 2015$$. Ta thấy $$c + f = 5$$ hoặc $$c + f = 15$$, nhưng nếu $$c + f = 5$$ thì $$c, f$$ quá nhỏ, không thỏa. Thế nên $$c + f = 15$$ và dẫn đến $$b + e = 9$$ (vì phép tính trước có nhớ, và kết quả phải tận cùng là $$0$$). Khi đó phép tính $$a + d = 9$$ (tương tự trên, phép tính trước có nhớ và kết quả phải tận cùng là $$0$$). Nhưng khi đó, ta có $$b + e = a + d$$, mâu thuẫn vì $$a < b, d < e$$. Do đó, không tồn tại $$2$$ số đẹp có tổng là $$2015$$. Đáp số là $$3$$.

*Ghi chú.* Số lớn nhất không vượt quá $$2015$$ thỏa mãn tính chất là tổng của $$2$$ số đẹp là số $$1978$$. Khi đó: $$1978 = 189 + 1789$$.

## 4. Đề thi dành cho khối lớp R8

**Bài 1.** Hãy điền vào các ô của bảng vuông $$5 \times 5$$ các số nguyên dương phân biệt sao cho tổng các số trên mỗi hàng, mỗi cột là bằng nhau và nhỏ nhất có thể. Biết rằng, các số $$1, 2, 3, 4, 2015$$ đã được điền trước trên một đường chéo.

**Lời giải.** Xem lời giải của phần trước.

**Bài 2.** Có $$27$$ con gián tham gia một cuộc chạy đua. Trong mỗi vòng sẽ có ba con gián chạy. Mỗi con gián chạy với tốc độ cố định, không đổi giữa các vòng đua, và tốc độ của các con gián là đôi một khác nhau. Sau mỗi vòng, người ta ghi lại thứ tự về đích của các con gián tham gia vòng đua đó. Hỏi $$14$$ vòng đua có đủ để xác định chính xác theo thứ tự hai con gián chạy nhanh nhất không?

**Lời giải.** Xem lời giải của phần trước.

**Bài 3.** Hãy tìm một số nguyên dương sao cho tích các ước tự nhiên của nó là $$10^{90}$$.

**Lời giải.** Ta tìm số dưới dạng $$2^m 5^n$$. Các ước của số này có dạng $$2^a \cdot 5^b$$ với $$0 \leqslant a \leqslant m$$, $$0 \leqslant b \leqslant n$$. Từ đó tích các ước bằng $$10^{\frac{mn(m+1)(n+1)}{4}}$$ nên ta đưa về $$mn(m + 1)(n + 1) = 360$$. Chọn $$m = 3, n = 5$$ thì ta được một số thỏa mãn yêu cầu bài toán là $$2^3 \cdot 5^5 = 25000$$.

**Bài 4.** John có $$12$$ que gỗ với độ dài mỗi que là một số nguyên dương không vượt quá $$56$$. Chứng minh rằng John có $$3$$ que có thể tạo thành một tam giác.

**Lời giải.** Giả sử ngược lại, không có $$3$$ que tạo thành tam giác. Xếp thứ tự chiều dài các que gỗ $$a_1 \leqslant a_2 \leqslant \cdots \leqslant a_{12}$$ thì từ giả thiết, ta sẽ suy ra $$a_{n+2} \geqslant a_{n+1} + a_n$$. Từ đây lần lượt suy ra $$a_3 \geqslant a_2 + a_1 \geqslant 2$$, $$a_4 \geqslant a_3 + a_2 \geqslant 3$$, $$a_5 \geqslant a_4 + a_3 \geqslant 5$$. Cứ như thế $$a_6 \geqslant 8$$, $$a_7 \geqslant 13$$, $$a_8 \geqslant 21$$, $$a_9 \geqslant 34$$, $$a_{10} \geqslant 55$$, $$a_{11} \geqslant 89$$. Điều này mâu thuẫn, suy ra John sẽ luôn tạo được tam giác.

**Bài 5.** Ta nói một số nguyên dương là đẹp nếu nó là tích các giai thừa của các số nguyên tố (không nhất thiết phải phân biệt). Ta gọi một số hữu tỉ dương là tốt nếu nó là tỉ số giữa hai số nguyên dương đẹp. Chứng minh rằng tất cả các số hữu tỉ dương đều tốt.

**Lời giải.** Xem lời giải của phần trước.

**Bài 6.** Cho tam giác $$ABC$$ với $$\angle B = 30^\circ$$, $$\angle C = 105^\circ$$ và $$D$$ là trung điểm đoạn thẳng $$BC$$. Tìm góc $$\angle BAD$$?

**Lời giải.** Hạ $$CH$$ vuông góc với $$AB$$ thì suy ra $$CHD$$ là tam giác đều và $$AHC$$ là tam giác vuông cân tại $$H$$. Từ đây suy ra tam giác $$AHD$$ cân tại $$H$$ và

$$\angle BAD = \angle HAD = 15^\circ.$$

**Bài 7.** Ta nói rằng học sinh $$A$$ học tốt hơn học sinh $$B$$ nếu điểm của $$A$$ cao hơn điểm của $$B$$ trong phần lớn các bài kiểm tra. Sau $$3$$ bài kiểm tra, thầy giáo nhận xét rằng học sinh $$A$$ học tốt hơn học sinh $$B$$; học sinh $$B$$ học tốt hơn học sinh $$C$$ và học sinh $$C$$ lại học tốt hơn học sinh $$A$$. Liệu điều này có thể xảy ra không?

**Lời giải.** Xem lời giải của phần trước.
