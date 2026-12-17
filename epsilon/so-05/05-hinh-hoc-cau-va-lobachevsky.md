---
layout: epsilon_article
issue_slug: "so-05"
slug: "05-hinh-hoc-cau-va-lobachevsky"
section: "Hình học"
title: "Mở rộng các bài toán hình học Euclid thành các bài toán hình học cầu và hình học Lobachevsky - Một phương thức sáng tạo các bài toán mới"
author: "Nguyễn Ngọc Giang"
pages: "33–52"
year: 2015
lang: vi
permalink: /epsilon/so-05/hinh-hoc-cau-va-lobachevsky/
---

*Nguyễn Ngọc Giang – TP Hồ Chí Minh*

**TÓM TẮT**

Sáng tạo các bài toán mới luôn là niềm đam mê và đích tới của các nhà toán học. Tuy nhiên một câu hỏi luôn đặt ra là, làm thế nào để phát hiện được các bài toán mới? Để trả lời câu hỏi này, chúng ta cần đến phương pháp phát triển và mở rộng các bài toán. Ở bậc đại học, chúng ta đã được học một trong các phương pháp như thế, đó là phương pháp afin-xạ ảnh. Tuy nhiên, phương pháp afin-xạ ảnh không phải là phương pháp duy nhất. Có một phương pháp còn hay hơn và hấp dẫn hơn phương pháp afin-xạ ảnh, đó là phương pháp mở rộng các bài toán hình học Euclid thành các bài toán hình học cầu và hình học Lobachevsky. Nội dung của phương pháp là đi tìm và chứng minh bài toán tổng quát của hình học Euclid trong hình học cầu và hình học Lobachevsky. Trong bài báo này chúng ta sẽ tìm hiểu các bài toán, các khái niệm, tính chất và so sánh chúng bằng cả ba thứ hình học. Đặc biệt, các bài toán, các khái niệm, tính chất đều được nhìn bằng "con mắt" Euclid nên dễ hiểu, dễ tiếp nhận.

*(Ghi chú của Ban Biên tập: Thuật ngữ hình học Euclid trong tiếng Anh là Euclidean Geometry. Đôi chỗ vẫn có tài liệu ghi là Euclide thay vì Euclid. Ở đây, để thống nhất với hai bài viết trong cùng số Epsilon này, cũng như phù hợp với tên tiếng Anh của nhà toán học lừng danh người Hy Lạp, chúng tôi chọn tên Euclid và hình học Euclid cho toàn bộ bài viết.)*

## 1. So sánh hình học Euclid, hình học cầu và hình học Lobachevsky

Trong hình học cầu, bán kính cầu $$R$$ cho ta biết một điều, bán kính $$R$$ càng lớn thì hình học trong phạm vi đó càng gần hình học Euclid. Vì vậy bán kính mặt cầu $$R$$ còn được gọi là bán kính cong. Người ta đã chứng minh được rằng $$\frac{1}{R^2}$$ là độ cong toàn phần không đổi của mặt cầu và $$-\frac{1}{R^2}$$ là độ cong toàn phần của mặt phẳng Lobachevsky. Ta thêm dấu trừ để chỉ sự khác biệt với hình học Euclid. Hình học Lobachevsky diễn ra theo hướng ngược với hình học cầu so với hình học Euclid. Hình học Euclid (hai chiều) là hình học trên một mặt phẳng có độ cong toàn phần bằng không. Như vậy, hình học Euclid là trường hợp giới hạn của hình học trên một mặt cầu (khi $$R \to \infty$$) và cũng là giới hạn của hình học trên một mặt cong có độ cong toàn phần âm không đổi $$-\frac{1}{R^2}$$ (khi $$R \to \infty$$).

Ta quy ước các khái niệm thông thường như đường thẳng, tam giác, tiếp tuyến, đường tròn, cung tròn ... mà không nói gì thêm có nghĩa là các khái niệm này ở trong hình học Euclid. Ta quy ước các khái niệm đường thẳng, đường tròn ... trong hình học Lobachevsky sẽ có thêm kí hiệu $$L$$ đi kèm. Ví dụ đường thẳng $$L - A$$, $$L - AB$$ có nghĩa là đường thẳng đi qua $$A$$, đường thẳng $$AB$$ trong hình học Lobachevsky, đường tròn $$L - (O; OA)$$ là đường tròn tâm $$O$$ bán kính $$OA$$ trong hình học Lobachevsky. Đường thẳng, đường tròn, ... trong hình học cầu sẽ có thêm kí hiệu $$S$$ đi kèm. Ví dụ đường thẳng $$S - AB$$ có nghĩa là đường thẳng $$AB$$ trong hình học cầu. Ta cũng quy ước $$\sin \frac{\overline{AB}}{R}$$, $$\tan \frac{\overline{AB}}{R}$$ lần lượt là $$\sin\left(S - \frac{\overline{AB}}{R}\right)$$, $$\tan\left(S - \frac{\overline{AB}}{R}\right)$$; $$\sinh \frac{\overline{AB}}{R}$$, $$\tanh \frac{\overline{AB}}{R}$$ lần lượt là $$\sinh\left(L - \frac{\overline{AB}}{R}\right)$$, $$\tanh\left(L - \frac{\overline{AB}}{R}\right)$$.

Ta quy ước các mục 1.1, 2.1, 3.1, ..., $$n$$.1, ... là các khái niệm, định lí trong hình học Euclid; các mục 1.2, 2.2, 3.2, ..., $$n$$.2, ... là các khái niệm trong hình học cầu; các mục 1.3, 2.3, 3.3, ..., $$n$$.3, ... là các mục trong hình học Lobachevsky. Sau đây là các mục so sánh các khái niệm, tính chất, hệ thức, định lí cũng như cách dựng các đối tượng của ba thứ hình học Euclid, cầu và Lobachevsky [4]:

- **1.1.** Điểm.
- **1.2.** Điểm nằm trên mặt cầu.
- **1.3.** Điểm nằm phía trên trục-$$x$$ cho trước.
- **2.1.** Điểm ở vô tận (trong mặt phẳng Euclid mở rộng).
- **2.2.** Không có gì tương ứng.
- **2.3.** Điểm thuộc trục-$$x$$.
- **3.1.** Không có gì tương ứng.
- **3.2.** Không có gì tương ứng.
- **3.3.** Điểm nằm phía dưới trục-$$x$$.
- **4.1.** Đường thẳng $$AB$$.
- **4.2.** Đường tròn lớn đi qua $$A, B$$ là giao của mặt phẳng $$(OAB)$$ với mặt cầu chính là đường thẳng $$S - AB$$.
- **4.3.** Nửa đường tròn có tâm trên trục-$$x$$ đi qua $$A, B$$ là đường thẳng $$L - AB$$. Cách dựng như sau:
  - Dựng đường trung trực của đoạn $$AB$$ cắt trục-$$x$$ tại $$O$$. Nửa đường tròn $$(O; OA)$$ đi qua $$A, B$$ là nửa đường tròn cần dựng.
  - Nửa đường tròn này là đường thẳng $$L - AB$$.

![Đường thẳng S-AB và L-AB](/public/epsilon/so-05/figures/fig05-01.svg)

*Hình 5.1: Đường thẳng trong hình học cầu ($$S - AB$$) và hình học Lobachevsky ($$L - AB$$).*

- **5.1.** Đoạn thẳng $$AB$$.
- **5.2.** Cung $$\widehat{AB}$$ (cung nhỏ) là đoạn thẳng $$S - AB$$.
- **5.3.** Cung $$\widehat{AB}$$ của nửa đường tròn có tâm trên trục-$$x$$ đi qua $$A, B$$ là đoạn thẳng $$L - AB$$.
- **6.1.** Độ dài đoạn thẳng $$AB$$.
- **6.2.** Độ dài cung $$\widehat{AB}$$ là độ dài đoạn thẳng $$S - AB$$.
- **6.3.**
  - Dựng cung $$\widehat{AB}$$ của nửa đường tròn có tâm trên trục-$$x$$ đi qua $$A, B$$ cắt trục-$$x$$ tại hai điểm ở vô tận $$P, Q$$.
  - Đo độ dài các đoạn thẳng $$\overline{AP}, \overline{AQ}, \overline{BP}, \overline{BQ}$$.
  - Gọi tỉ số kép của $$(AB, PQ)$$ là $$(AB, PQ) = \frac{\overline{AP}/\overline{AQ}}{\overline{BP}/\overline{BQ}}$$.
  - Đặt $$d = \lvert \ln(AB, PQ) \rvert$$ thì $$d$$ là độ dài đoạn thẳng $$L - AB$$.
- **7.1.** Định lí: Có một và chỉ một đường thẳng qua một điểm và song song với đường thẳng cho trước.
- **7.2.** Không có đường thẳng song song trong hình học cầu. Hai đường thẳng bất kì luôn cắt nhau.
- **7.3.**
  - Có hai đường thẳng đi qua một điểm và song song với một đường thẳng cho trước.
  - Hai đường thẳng bất kì hoặc là cắt nhau, hoặc là song song hoặc là phân kì.
  - Có vô số đường thẳng đi qua một điểm và không có điểm chung với đường thẳng cho trước.
- **8.1.** Độ lớn góc $$\widehat{ACB}$$.
- **8.2.**
  - Cho hai cung tròn $$\widehat{CA}, \widehat{CB}$$ thuộc các đường tròn lớn của mặt cầu.
  - Độ lớn của góc tạo bởi hai tiếp tuyến $$CA', CB'$$ với hai cung $$\widehat{CA}, \widehat{CB}$$ tại $$C$$ là độ lớn của $$S - \widehat{ACB}$$.
- **8.3.**
  - Dựng hai cung tròn $$\widehat{CA}, \widehat{CB}$$ là hai đoạn thẳng $$L - CA, L - CB$$ (xem 5.3).
  - Dựng hai tiếp tuyến $$CA', CB'$$ với hai cung tròn tại $$C$$ ($$BB' \perp CB', AA' \perp CA'$$).
  - Độ lớn góc $$\widehat{A'CB'}$$ chính là độ lớn $$L - \widehat{ACB}$$.

![Góc trong hình học Lobachevsky](/public/epsilon/so-05/figures/fig05-02.svg)

*Hình 5.2: Góc $$L - \widehat{ACB}$$ tạo bởi hai tiếp tuyến tại $$C$$.*

- **9.1.** Đường phân giác $$CC'$$ của góc $$\widehat{ACB}$$.
- **9.2.**
  - Dựng góc $$S - \widehat{ACB}$$ là $$\widehat{A'CB'}$$.
  - Dựng phân giác $$CC'$$ của góc $$\widehat{A'CB'}$$.
  - Dựng đường tròn lớn $$(OCD)$$ qua $$C$$ tiếp xúc với $$CC'$$ tại $$C$$ thì $$CD$$ là phân giác của góc $$S - \widehat{ACB}$$.
- **9.3.**
  - Dựng góc $$L - \widehat{ACB}$$ bằng góc $$\widehat{A'CB'}$$ với $$CA', CB'$$ được dựng như 8.3.
  - Dựng phân giác $$CC'$$ của góc $$\widehat{A'CB'}$$.
  - Dựng đường thẳng $$d \perp CC'$$.
  - $$d$$ cắt trục-$$x$$ tại $$O'$$.
  - Nửa trên của đường tròn $$(O'; O'C)$$ chính là đường phân giác $$CC'$$ của $$L - \widehat{ACB}$$.
- **10.1.** Đường thẳng vuông góc với đường thẳng cho trước tại điểm nằm trên đường thẳng.
- **10.2.**
  - Đường tròn lớn đi qua hai điểm $$B, C$$ là đường thẳng $$S - BC$$.
  - Gọi $$A$$ là điểm nằm trên đường thẳng $$S - BC$$.
  - Qua $$O$$ dựng đường thẳng $$d$$ vuông góc với mặt phẳng chứa đường tròn lớn qua hai điểm $$B, C$$.
  - Mặt phẳng $$(A, d)$$ cắt mặt cầu theo giao tuyến là đường tròn lớn qua $$A$$. Đường tròn này chính là đường thẳng $$S - A$$ đi qua $$A$$ và vuông góc với $$S - BC$$.
- **10.3.**
  - Dựng đường thẳng $$L - AB$$.
  - Gọi $$O$$ là tâm đường tròn nằm trên trục-$$x$$ đi qua hai điểm $$A, B$$.
  - Nối $$OA$$.
  - Gọi $$O'$$ là điểm trên trục-$$x$$ sao cho $$O'A \perp OA$$.
  - Dựng đường tròn $$(O'; O'A)$$ thì nửa đường tròn trên trục-$$x$$ đi qua $$A$$ là đường thẳng $$L - A$$ cần dựng.
- **11.1.** Đường thẳng vuông góc với đường thẳng cho trước tại một điểm không nằm trên đường thẳng.
- **11.2.**
  - Đường tròn lớn đi qua hai điểm $$B, C$$ là đường thẳng $$S - BC$$.
  - Gọi $$A$$ là điểm nằm ngoài đường thẳng $$S - BC$$.
  - Qua $$O$$ dựng đường thẳng $$d$$ vuông góc với mặt phẳng chứa đường tròn lớn qua hai điểm $$B, C$$.
  - Mặt phẳng $$(A, d)$$ cắt mặt cầu theo giao tuyến là đường tròn lớn qua $$A$$. Đường tròn này chính là đường thẳng $$S - A$$ đi qua $$A$$ và vuông góc với $$S - BC$$.
- **11.3.**
  - Dựng đường tròn $$(O)$$ đi qua hai điểm $$A, B$$ có tâm $$O$$ trên trục-$$x$$. Nửa đường tròn phía trên trục-$$x$$ này là đường thẳng $$L - AB$$.
  - Dựng đường tròn $$(O; OC)$$.
  - Dựng qua $$O$$ đường vuông góc với $$OC$$ cắt nửa đường tròn phía trên $$(O; OC)$$ tại $$F$$.
  - $$OC, OF$$ lần lượt cắt đường thẳng $$L - AB$$ tại $$D, E$$.
  - Dựng qua $$E$$ đường thẳng song song với $$DF$$ cắt $$OC$$ tại $$G$$.
  - Gọi $$O'$$ là giao của đường trung trực đoạn $$CG$$ với trục-$$x$$.
  - Nửa đường tròn $$(O'; O'C)$$ phía trên trục-$$x$$ chính là đường thẳng $$L - C$$ đi qua $$C$$ và vuông góc với $$L - AB$$ cần dựng.
- **12.1.** Trung điểm $$M$$ của đoạn thẳng $$CD$$.
- **12.2.**
  - Cho đoạn thẳng $$S - CD$$.
  - Gọi $$M'$$ là trung điểm của đoạn thẳng $$CD$$.
  - Tia $$OM'$$ cắt đoạn thẳng $$S - CD$$ tại $$M$$ thì $$M$$ chính là trung điểm của đoạn thẳng $$S - CD$$.
- **12.3.**
  - Gọi đường tròn đi qua hai điểm $$C, D$$ có tâm nằm trên trục-$$x$$ là $$(O)$$. Nửa đường tròn phía trên chứa $$C, D$$ chính là đường thẳng $$L - CD$$.
  - Đường thẳng $$CD$$ cắt trục-$$x$$ tại $$O'$$.
  - Gọi $$H$$ là trung điểm của $$OO'$$.
  - Đường tròn $$(H; HO)$$ cắt đường thẳng $$L - CD$$ tại $$M$$ thì $$M$$ là trung điểm cần dựng.
- **13.1.** Trung trực của đoạn thẳng $$CD$$.
- **13.2.**
  - Dựng trung điểm $$M$$ của đoạn thẳng $$S - CD$$ như cách dựng 12.2.
  - Dựng đường thẳng qua $$M$$ vuông góc với $$S - CD$$ tại $$M$$ như cách dựng 10.2.
- **13.3.**
  - Dựng trung điểm $$M$$ của đoạn thẳng $$L - CD$$ như cách dựng 12.3.
  - Dựng đường thẳng $$L - M$$ đi qua $$M$$ và vuông góc với $$L - CD$$ tại $$M$$ như cách dựng 10.3.
- **14.1.** Ảnh đối xứng $$A'$$ của điểm $$A$$ qua đường thẳng đi qua $$M$$ và vuông góc với $$AM$$ cho trước.
- **14.2.**
  - Dựng đường thẳng $$S - AM$$, $$S - m$$ vuông góc với $$S - AM$$ tại $$M$$.
  - Dựng đường thẳng qua $$A$$ vuông góc với $$OM$$ cắt đường thẳng $$S - AM$$ tại $$A'$$. Thế thì $$A'$$ là điểm sao cho các đoạn thẳng $$S - AM, S - A'M$$ bằng nhau, nghĩa là $$S - AM \cong S - A'M$$.
- **14.3.**
  - Dựng đường thẳng $$L - AM$$.
  - Dựng đường thẳng $$L - m$$ qua $$M$$ vuông góc với đường thẳng $$L - AM$$ như cách dựng 10.3. Đường thẳng $$L - m$$ là nửa trên đường tròn có tâm trên trục-$$x$$ là $$O$$.
  - Dựng đường thẳng $$OA$$ cắt đường thẳng $$L - AM$$ tại điểm $$A'$$. Thế thì $$A'$$ là điểm cần dựng.
- **15.1.** Đường tròn tâm $$O$$ bán kính $$OP$$.
- **15.2.**
  - Dựng mặt phẳng qua $$P$$ vuông góc với đường nối tâm mặt cầu và điểm $$O$$. Mặt phẳng cắt mặt cầu theo giao tuyến là đường tròn trên mặt cầu thì đường tròn này chính là đường tròn $$S - (O; OP)$$.
- **15.3.** Cho điểm $$O$$ và điểm $$P$$. Dựng đường tròn $$L - (O; OP)$$:
  - Dựng đường thẳng $$l$$ đi qua $$O$$ và vuông góc với trục-$$x$$.
  - Dựng $$P'$$ là ảnh của $$P$$ qua đường thẳng $$L - O$$ vuông góc với đường thẳng $$L - OP$$ tại $$O$$ như cách dựng 14.3. Thế thì $$L - OP \cong L - OP'$$.
  - Dựng đường trung trực đoạn $$PP'$$ cắt $$l$$ tại $$O'$$.
  - Đường tròn $$(O'; O'P)$$ là đường tròn cần dựng.
- **16.1.** Đường tròn tâm $$O$$ có bán kính $$R$$ bằng đoạn thẳng $$AB$$ cho trước.
- **16.2.** Cho điểm $$O$$ và đoạn thẳng $$S - AB$$:
  - Dựng đường trung trực $$S - d$$ của đoạn $$S - OA$$ như cách dựng 13.2.
  - Lấy điểm $$P$$ đối xứng với điểm $$B$$ qua mặt phẳng chứa đường trung trực $$S - OA$$.
  - Đường tròn $$S - (O; OP)$$ chính là đường tròn cần dựng.
- **16.3.** Cho điểm $$O$$, dựng đường tròn $$L - (O; OP)$$ với $$OP$$ bằng độ dài đoạn thẳng $$AB$$ cho trước ($$L - OP \cong L - AB$$):
  - Dựng đoạn thẳng $$L - OA$$. Dựng $$L - l$$ là đường trung trực của đoạn thẳng $$L - OA$$ như cách dựng 13.3 ở trên.
  - Dựng đường thẳng $$L - m$$ qua $$B$$ và vuông góc với đường thẳng $$L - l$$ tại điểm $$M$$.
  - Gọi $$P$$ là ảnh của $$B$$ nằm trên đường thẳng $$L - m$$ đi qua $$M$$.
  - Đường tròn $$L - (O; OP)$$ là đường tròn cần dựng như cách dựng 15.3.
- **17.1.** Định lí hàm số côsin: $$a^2 = b^2 + c^2 - 2bc \cos A$$.
- **17.2.** Định lí côsin-$$S$$: $$\cos\frac{a}{R} = \cos\frac{b}{R}\cos\frac{c}{R} + \sin\frac{b}{R}\sin\frac{c}{R}\cos A$$. (Chứng minh: [2])
- **17.3.** Định lí côsin-$$L$$: $$\cosh\frac{a}{R} = \cosh\frac{b}{R}\cosh\frac{c}{R} - \sinh\frac{b}{R}\sinh\frac{c}{R}\cos A$$. (Chứng minh: [1])
- **18.1.** Định lí hàm số sin: $$\frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C}$$.
- **18.2.** Định lí sin-$$S$$: $$\frac{\sin\frac{a}{R}}{\sin A} = \frac{\sin\frac{b}{R}}{\sin B} = \frac{\sin\frac{c}{R}}{\sin C}$$.
- **18.3.** Định lí sin-$$L$$: $$\frac{\sinh\frac{a}{R}}{\sin A} = \frac{\sinh\frac{b}{R}}{\sin B} = \frac{\sinh\frac{c}{R}}{\sin C}$$.
- **19.1.** Định lí Phương tích của một điểm đối với một đường tròn: Nếu từ điểm $$P$$ ta kẻ hai cát tuyến $$PMM', PNN'$$ tới đường tròn cắt đường tròn tại các cặp điểm $$M, M'$$; $$N, N'$$ thì ta có hệ thức

$$PM \cdot PM' = PN \cdot PN'.$$

- **19.2.** Nếu từ điểm $$P$$ ta kẻ hai cát tuyến $$S - PMM'$$, $$S - PNN'$$ tới đường tròn cắt đường tròn tại các cặp điểm $$M, M'$$; $$N, N'$$ thì ta có hệ thức:

$$\tan\frac{\overline{PM}}{2R} \cdot \tan\frac{\overline{PM'}}{2R} = \tan\frac{\overline{PN}}{2R} \cdot \tan\frac{\overline{PN'}}{2R}.$$

- **19.3.** Nếu từ điểm $$P$$ ta kẻ hai cát tuyến $$L - PMM'$$, $$L - PNN'$$ tới đường tròn cắt đường tròn tại các cặp điểm $$M, M'$$; $$N, N'$$ thì ta có hệ thức:

$$\tanh\frac{\overline{PM}}{2R} \cdot \tanh\frac{\overline{PM'}}{2R} = \tanh\frac{\overline{PN}}{2R} \cdot \tanh\frac{\overline{PN'}}{2R}.$$

- **20.1.** Định lí Ménélaus.
- **20.2.** Điều kiện cần và đủ để ba điểm $$A', B', C'$$ theo thứ tự nằm trên ba cạnh $$S - BC, S - CA, S - AB$$ của tam giác $$S - ABC$$ thẳng hàng là

$$\frac{\sin\frac{\overline{A'B}}{R}}{\sin\frac{\overline{A'C}}{R}} \cdot \frac{\sin\frac{\overline{B'C}}{R}}{\sin\frac{\overline{B'A}}{R}} \cdot \frac{\sin\frac{\overline{C'A}}{R}}{\sin\frac{\overline{C'B}}{R}} = 1.$$

- **20.3.** Điều kiện cần và đủ để ba điểm $$A', B', C'$$ theo thứ tự nằm trên ba cạnh $$L - BC, L - CA, L - AB$$ của tam giác $$L - ABC$$ thẳng hàng là

$$\frac{\sinh\frac{\overline{A'B}}{R}}{\sinh\frac{\overline{A'C}}{R}} \cdot \frac{\sinh\frac{\overline{B'C}}{R}}{\sinh\frac{\overline{B'A}}{R}} \cdot \frac{\sinh\frac{\overline{C'A}}{R}}{\sinh\frac{\overline{C'B}}{R}} = 1.$$

- **21.1.** Định lí Céva.
- **21.2.** Điều kiện cần và đủ để ba đường thẳng $$S - AA', S - BB', S - CC'$$ theo thứ tự nối các đỉnh $$A, B, C$$ với các điểm $$A', B', C'$$ nằm trên ba cạnh $$S - BC, S - CA, S - AB$$ của tam giác $$S - ABC$$ đồng quy là

$$\frac{\sin\frac{\overline{A'B}}{R}}{\sin\frac{\overline{A'C}}{R}} \cdot \frac{\sin\frac{\overline{B'C}}{R}}{\sin\frac{\overline{B'A}}{R}} \cdot \frac{\sin\frac{\overline{C'A}}{R}}{\sin\frac{\overline{C'B}}{R}} = -1.$$

- **21.3.** Điều kiện cần và đủ để ba đường thẳng $$L - AA', L - BB', L - CC'$$ theo thứ tự nối các đỉnh $$A, B, C$$ với các điểm $$A', B', C'$$ nằm trên ba cạnh $$L - BC, L - CA, L - AB$$ của tam giác $$L - ABC$$ đồng quy là

$$\frac{\sinh\frac{\overline{A'B}}{R}}{\sinh\frac{\overline{A'C}}{R}} \cdot \frac{\sinh\frac{\overline{B'C}}{R}}{\sinh\frac{\overline{B'A}}{R}} \cdot \frac{\sinh\frac{\overline{C'A}}{R}}{\sinh\frac{\overline{C'B}}{R}} = -1.$$

- **22.1.** Định lí ba đường cao.
- **22.2.** Ba đường cao trong hình học-$$S$$ đồng quy.
- **22.3.** Ba đường cao của một tam giác trong hình học-$$L$$ đồng quy nghĩa là ba đường cao cùng thuộc một chùm. Điểm đồng quy có thể là một điểm thông thường, điểm lý tưởng hay điểm ở vô tận. Cụ thể là:
  - Nếu hai đường cao nào đó cắt nhau ở một điểm $$O$$ thì đường cao thứ ba cũng đi qua $$O$$.
  - Nếu hai đường cao nào đó phân kì thì đường cao thứ ba cũng phân kì với chúng. Cả ba nhận chung một đường vuông góc.
  - Nếu hai đường cao nào đó song song với nhau về một phía nào đó thì đường cao thứ ba cũng song song với chúng về phía đó.
- **23.1.** Định lí ba đường trung tuyến.
- **23.2.** Ba đường trung tuyến-$$S$$ của tam giác-$$S$$ đồng quy.
- **23.3.** Ba đường trung tuyến-$$L$$ của tam giác-$$L$$ đồng quy.
- **24.1.** Định lí ba đường phân giác trong.
- **24.2.** Ba đường phân giác trong-$$S$$ của tam giác-$$S$$ đồng quy.
- **24.3.** Ba đường phân giác trong-$$L$$ của tam giác-$$L$$ đồng quy.
- **25.1.** Định lí hai đường phân giác ngoài và một đường phân giác trong.
- **25.2.** Trong một tam giác-$$S$$, hai đường phân giác ngoài-$$S$$ và đường phân giác trong-$$S$$ thứ ba đồng quy.
- **25.3.** Trong một tam giác-$$L$$, hai đường phân giác ngoài-$$L$$ và đường phân giác trong-$$L$$ thứ ba đồng quy.
- **26.1.** Định lí ba đường trung trực.
- **26.2.** Trong một tam giác-$$S$$, ba đường trung trực-$$S$$ đồng quy.
- **26.3.** Trong một tam giác-$$L$$, ba đường trung trực-$$L$$ đồng quy.

## 2. Dùng hình học cầu chứng minh hình học Lobachevsky

### 2.1. Phương pháp

Để chứng minh một định lí trong hình học Lobachevsky, ta có thể chứng minh định lí trong hình học cầu nhờ các hàm lượng giác của các tỉ số $$\frac{a}{R}, \frac{b}{R}, \frac{c}{R}, \dots$$ với $$a, b, c$$ là độ dài các đoạn thẳng cầu. Bây giờ, trong chứng minh đó ta thay mọi $$R$$ bằng $$Ri$$ thì ta lại được một chứng minh khác cho phép ta khẳng định, định lí trong hình học Lobachevsky cũng đúng.

### 2.2. Ví dụ minh họa

**Bài toán 1 (Định lý Céva-$$L$$).** Điều kiện cần và đủ để ba đường thẳng $$L - AA', L - BB', L - CC'$$ theo thứ tự nối các đỉnh $$A, B, C$$ với các điểm $$A', B', C'$$ nằm trên ba cạnh $$L - BC, L - CA, L - AB$$ của tam giác $$L - ABC$$ đồng quy là

$$\frac{\sinh\frac{\overline{A'B}}{R}}{\sinh\frac{\overline{A'C}}{R}} \cdot \frac{\sinh\frac{\overline{B'C}}{R}}{\sinh\frac{\overline{B'A}}{R}} \cdot \frac{\sinh\frac{\overline{C'A}}{R}}{\sinh\frac{\overline{C'B}}{R}} = -1.$$

*Lời giải.* Để chứng minh định lí Céva-$$L$$ ta sẽ đi chứng minh cho định lí Céva-$$S$$. Trong chứng minh định lí Céva-$$S$$, ta chỉ sử dụng các hàm lượng giác. Sau đó thay $$R$$ bởi $$Ri$$ ta được chứng minh cho định lí Céva-$$L$$.

**Bài toán 2 (Định lí Céva-$$S$$).** Điều kiện cần và đủ để ba đường thẳng $$S - AA', S - BB', S - CC'$$ theo thứ tự nối các đỉnh $$A, B, C$$ với các điểm $$A', B', C'$$ nằm trên ba cạnh $$S - BC, S - CA, S - AB$$ của tam giác $$S - ABC$$ đồng quy là

$$\frac{\sin\frac{\overline{A'B}}{R}}{\sin\frac{\overline{A'C}}{R}} \cdot \frac{\sin\frac{\overline{B'C}}{R}}{\sin\frac{\overline{B'A}}{R}} \cdot \frac{\sin\frac{\overline{C'A}}{R}}{\sin\frac{\overline{C'B}}{R}} = -1.$$

*Điều kiện cần:* Các trường hợp được biểu diễn như hình vẽ.

![Ba trường hợp đồng quy trong Định lý Ceva-S](/public/epsilon/so-05/figures/fig05-03.svg)

*Hình 5.3: Ba trường hợp vị trí của điểm đồng quy $$O$$.*

Từ các hình vẽ đang xét, bỏ qua việc xét dấu, ta có:

$$\frac{\sin\frac{A'B}{R}}{\sin\widehat{BOA'}} = \frac{\sin\frac{OB}{R}}{\sin\widehat{OA'B}} \quad \text{và} \quad \frac{\sin\frac{A'C}{R}}{\sin\widehat{COA'}} = \frac{\sin\frac{OC}{R}}{\sin\widehat{OA'B}}$$

(bởi vì các góc $$S - \widehat{OA'B}$$ và $$S - \widehat{OA'C}$$ là bằng nhau hoặc là bù nhau).

Tương tự, ta có:

$$\sin\frac{A'B}{R} = \frac{\sin\frac{OB}{R} \cdot \sin\widehat{BOA'}}{\sin\widehat{OA'B}} \quad \text{và} \quad \sin\frac{A'C}{R} = \frac{\sin\frac{OC}{R} \cdot \sin\widehat{COA'}}{\sin\widehat{OA'B}}.$$

Tiếp theo:

$$\frac{\sin\frac{A'B}{R}}{\sin\frac{A'C}{R}} = \frac{\sin\frac{OB}{R}}{\sin\frac{OC}{R}} \cdot \frac{\sin\widehat{BOA'}}{\sin\widehat{COA'}}. \qquad (1)$$

Các tam giác $$S - OCB'$$ và $$S - OAB'$$ cho:

$$\frac{\sin\frac{B'C}{R}}{\sin\frac{B'A}{R}} = \frac{\sin\frac{OC}{R}}{\sin\frac{OA}{R}} \cdot \frac{\sin\widehat{COB'}}{\sin\widehat{AOB'}}. \qquad (2)$$

Các tam giác $$S - AOC'$$ và $$S - BOC'$$:

$$\frac{\sin\frac{C'A}{R}}{\sin\frac{C'B}{R}} = \frac{\sin\frac{OA}{R}}{\sin\frac{OB}{R}} \cdot \frac{\sin\widehat{AOC'}}{\sin\widehat{BOC'}}. \qquad (3)$$

Nhân vế theo vế các hệ thức (1), (2) và (3), ta có:

$$\frac{\sin\frac{A'B}{R} \cdot \sin\frac{B'C}{R} \cdot \sin\frac{C'A}{R}}{\sin\frac{A'C}{R} \cdot \sin\frac{B'A}{R} \cdot \sin\frac{C'B}{R}} = \frac{\sin\frac{OB}{R} \cdot \sin\frac{OC}{R} \cdot \sin\frac{OA}{R} \cdot \sin\widehat{BOA'} \sin\widehat{COB'} \sin\widehat{AOC'}}{\sin\frac{OC}{R} \cdot \sin\frac{OA}{R} \cdot \sin\frac{OB}{R} \cdot \sin\widehat{COA'} \sin\widehat{AOB'} \sin\widehat{BOC'}}.$$

Nói cách khác:

$$\frac{\sin\frac{A'B}{R}}{\sin\frac{A'C}{R}} \cdot \frac{\sin\frac{B'C}{R}}{\sin\frac{B'A}{R}} \cdot \frac{\sin\frac{C'A}{R}}{\sin\frac{C'B}{R}} = 1 \qquad (4)$$

(bởi vì các góc $$S - BOA', S - AOB'$$; $$S - COB', S - BOC'$$; $$S - AOC', S - COA'$$ hoặc đôi một bằng nhau hoặc đôi một bù nhau).

Hệ thức này ta đã chứng minh đúng trong trường hợp giá trị tuyệt đối. Bây giờ ta cần xét dấu của nó.

Trong trường hợp hình vẽ đầu tiên bên trái, các tỉ số ở vế trái của (4) đều âm, nên tích chúng lại là âm.

Trong trường hợp hai hình vẽ còn lại, hai tỉ số trong ba tỉ số ở vế trái của (4) dương còn tỉ số còn lại là âm nên tích chúng lại là âm.

Cuối cùng ta có thể viết:

$$\frac{\sin\frac{\overline{A'B}}{R}}{\sin\frac{\overline{A'C}}{R}} \cdot \frac{\sin\frac{\overline{B'C}}{R}}{\sin\frac{\overline{B'A}}{R}} \cdot \frac{\sin\frac{\overline{C'A}}{R}}{\sin\frac{\overline{C'B}}{R}} = -1.$$

*Điều kiện đủ:* Giả sử ta đã có được hệ thức:

$$\frac{\sin\frac{\overline{A'B}}{R}}{\sin\frac{\overline{A'C}}{R}} \cdot \frac{\sin\frac{\overline{B'C}}{R}}{\sin\frac{\overline{B'A}}{R}} \cdot \frac{\sin\frac{\overline{C'A}}{R}}{\sin\frac{\overline{C'B}}{R}} = -1. \qquad (5)$$

Gọi $$O$$ là giao điểm của các đường thẳng $$S - AA'$$ và $$S - BB'$$. Gọi giao điểm của $$S - CO$$ với đường thẳng $$S - AB$$ là $$C''$$.

Áp dụng điều kiện cần ta có:

$$\frac{\sin\frac{\overline{A'B}}{R}}{\sin\frac{\overline{A'C}}{R}} \cdot \frac{\sin\frac{\overline{B'C}}{R}}{\sin\frac{\overline{B'A}}{R}} \cdot \frac{\sin\frac{\overline{C''A}}{R}}{\sin\frac{\overline{C''B}}{R}} = -1. \qquad (6)$$

Từ (5) và (6) ta có:

$$\frac{\sin\frac{\overline{C''A}}{R}}{\sin\frac{\overline{C''B}}{R}} = \frac{\sin\frac{\overline{C'A}}{R}}{\sin\frac{\overline{C'B}}{R}}. \qquad (7)$$

Từ hệ thức (7) ta có các điểm $$C', C''$$ trùng nhau.

Thay $$R$$ bởi $$Ri$$ ta được chứng minh cho định lí Céva-$$L$$. Vậy ta đã chứng minh được định lí Céva-$$L$$ bằng cách sử dụng chứng minh định lí Céva-$$S$$.

## 3. Dùng hình học Euclid chứng minh hình học Lobachevsky

### 3.1. Phương pháp

Để chứng minh bài toán trong hình học Lobachevsky, ta có thể sử dụng mô hình Poincaré để đưa bài toán trong hình học Lobachevsky về hình học Euclid. Sau đó ta chứng minh bài toán hình học Euclid. Như thế ta đã chứng minh được bài toán trong hình học Lobachevsky.

### 3.2. Ví dụ minh họa

**Bài toán 3 (Định lí Pascal Lobachevsky).** Cho 6 điểm $$A, B, C, D, E, F$$ nằm trên đường tròn $$L - (O)$$. Giả sử $$L - AB \cap L - DE = X$$; $$L - BC \cap L - EF = Y$$; $$L - CD \cap L - FA = Z$$. Chứng minh rằng $$X, Y, Z$$ thẳng hàng.

*Lời giải.* Để chứng minh định lí Pascal-$$L$$, ta sử dụng mô hình Poincaré để đưa về bài toán Euclid. Bây giờ, ta chứng minh bài toán sau:

**Bài toán 4.** Cho 6 điểm $$A, B, C, D, E, F$$ nằm trên đường tròn $$(O)$$. $$l$$ là đường thẳng bất kì không đi qua tâm $$O$$. $$(O_{AB}), (O_{DE}), (O_{BC}), (O_{EF}), (O_{CD}), (O_{FA})$$ là các đường tròn có tâm thuộc $$l$$ và đi qua $$A, B$$; $$D, E$$; $$B, C$$; $$E, F$$; $$C, D$$; $$F, A$$. Giả sử $$(O_{AB}) \cap (O_{DE}) = X, X'$$; $$(O_{BC}) \cap (O_{EF}) = Y, Y'$$; $$(O_{CD}) \cap (O_{FA}) = Z, Z'$$. Chứng minh rằng $$X, X', Y, Y', Z, Z'$$ cùng thuộc một đường tròn có tâm thuộc $$l$$.

![Định lý Pascal trong mô hình Poincaré](/public/epsilon/so-05/figures/fig05-04.svg)

*Hình 5.4: Định lý Pascal trong mô hình nửa mặt phẳng Poincaré.*

*Chứng minh của Ngô Quang Dương.* Gọi $$U, V, W$$ là giao điểm của $$AB$$ và $$DE$$, $$BC$$ và $$EF$$, $$CD$$ và $$FA$$.

Dễ thấy $$XX'$$ là trục đẳng phương của $$(O_{AB})$$ và $$(O_{DE})$$.

Phương tích của $$U$$ tới $$(O_{AB})$$ và $$(O_{DE})$$ lần lượt là $$UA \cdot UB$$ và $$UD \cdot UE$$.

Do $$A, B, D, E$$ đồng viên nên $$UA \cdot UB = UD \cdot UE$$ suy ra $$X, U, X'$$ thẳng hàng và $$UX \cdot UX' = UA \cdot UB = UD \cdot UE$$.

Điều này dẫn tới phương tích của $$U$$ tới $$(XX'YY')$$ và $$(O)$$ bằng nhau. Tương tự, phương tích của $$V$$ tới $$(XX'YY')$$, $$(O)$$ bằng nhau nên $$UV$$ là trục đẳng phương của $$(O)$$ và $$(XX'YY')$$.

Hoàn toàn tương tự $$UVW$$ là trục đẳng phương của $$(YY'ZZ')$$, $$(ZZ'XX')$$ với $$(O)$$.

Suy ra $$(XX'YY'), (YY'ZZ'), (ZZ'XX')$$ đồng trục, hay 6 điểm $$X, X', Y, Y', Z, Z'$$ đồng viên.

Với nhận xét đơn giản là $$X, Y, Z$$ và $$X', Y', Z'$$ đối xứng nhau qua $$l$$, thì tâm đường tròn đi qua 6 điểm này thuộc $$l$$.

*Nhận xét.*
1. Để cho thuận tiện, từ giờ trở về sau ta gọi đường tròn $$(XX'YY'ZZ')$$ là "đường tròn Pascal" của 6 điểm có thứ tự $$A, B, C, D, E, F$$.
2. Khi đường tròn $$(O)$$ nằm trên $$l$$ và ta chỉ lấy các nửa trên của các đường tròn $$(O_{AB}), (O_{DE}), (O_{BC}), (O_{EF}), (O_{CD}), (O_{FA}), (O_{XX'YY'ZZ'})$$ và tương giao của chúng, thế thì bài toán 4 trở thành bài toán 3. Vậy ta đã chứng minh được bài toán Pascal trong hình học Lobachevsky.

**Bài toán 5 (Định lí Steiner-$$L$$).** Cho 6 điểm $$A, B, C, D, E, F$$ thuộc đường tròn $$L - (O)$$. Chứng minh rằng các đường thẳng Pascal-$$L$$ $$ABCDEF, EDAFBC, CEFBAD$$ đồng quy.

Để chứng minh định lí Steiner-$$L$$, ta sử dụng mô hình Poincaré để đưa về bài toán Euclid. Bây giờ, ta chứng minh bài toán sau trong hình học Euclid:

**Bài toán 6.** Trong mặt phẳng cho 6 điểm $$A, B, C, D, E, F$$ thuộc đường tròn $$(O)$$ và $$l$$ là đường thẳng không đi qua tâm. Chứng minh rằng "đường tròn Pascal" của các bộ 6 điểm có thứ tự $$ABCDEF, EDAFBC, CEFBAD$$ đồng trục.

*Chứng minh của Ngô Quang Dương.* Theo chứng minh của bài toán 4, đường thẳng Pascal của $$ABCDEF$$ là trục đẳng phương của $$(O)$$ với đường tròn Pascal của $$ABCDEF$$.

Đường thẳng Pascal của $$EDAFBC$$ là trục đẳng phương của $$(O)$$ với đường tròn Pascal của $$EDAFBC$$.

Đường thẳng Pascal của $$CEFBAD$$ là trục đẳng phương của $$(O)$$ với đường tròn Pascal của $$CEFBAD$$.

Theo định lý Steiner, đường thẳng Pascal của $$ABCDEF, EDAFBC, CEFBAD$$ đồng quy. Ta gọi điểm đồng quy là $$S$$. Vậy nên $$S$$ có cùng phương tích với 3 "đường tròn Pascal". 3 "đường tròn Pascal" có tâm thuộc $$l$$ nên nếu lấy $$m$$ là đường thẳng qua $$S$$ vuông góc với $$l$$ thì $$m$$ là trục đẳng phương của 3 "đường tròn Pascal". Điều này có nghĩa là 3 "đường tròn Pascal" đồng trục.

*Nhận xét.* Khi đường tròn $$(O)$$ nằm phía trên đường thẳng $$l$$ và ta chỉ lấy các nửa trên của tất cả các đường tròn (trừ đường tròn $$(O)$$) như $$(O_{AB}), (O_{DE}), (O_{BC}), (O_{EF}), (O_{CD}), (O_{FA}), \dots$$ và tương giao của các nửa đường tròn thì bài toán 6 trở thành bài toán 5. Vậy ta đã chứng minh được bài toán Steiner trong hình học Lobachevsky.

## 4. Mở rộng bài toán từ hình học Euclid thành hình học cầu và hình học Lobachevsky

### 4.1. Phương pháp

Xuất phát từ bài toán trong hình học Euclid, mở rộng bài toán thành bài toán trong hình học cầu và hình học Lobachevsky. Chú ý sử dụng phương pháp chứng minh Euclid áp dụng cho chứng minh hình học cầu và hình học Lobachevsky (nếu được).

### 4.2. Ví dụ minh họa

**Bài toán 7 (Bài T4/285 – Tạp chí Toán học và Tuổi trẻ).** Cho tam giác $$ABC$$ với điểm $$M$$ nằm trong tam giác. Các tia $$AM, BM, CM$$ cắt các cạnh $$BC, CA, AB$$ tương ứng tại $$D, E, F$$. Gọi $$K$$ là giao điểm của $$DE$$ và $$CM$$, gọi $$H$$ là giao điểm của $$DF$$ và $$BM$$. Chứng minh rằng các đường thẳng $$AD, BK, CH$$ đồng quy.

Ta chứng minh bài toán như sau:

![Hình vẽ Bài toán 7](/public/epsilon/so-05/figures/fig05-05.svg)

*Hình 5.5: Tam giác $$ABC$$ và các đường đồng quy $$AD, BK, CH$$.*

Áp dụng định lí Ménélaus cho tam giác $$AMC$$ (với bộ ba điểm thẳng hàng $$E, K, D$$) và tam giác $$AMB$$ (với bộ ba điểm thẳng hàng $$F, H, D$$) ta có

$$\frac{\overline{KM}}{\overline{KC}} \cdot \frac{\overline{EC}}{\overline{EA}} \cdot \frac{\overline{DA}}{\overline{DM}} = 1, \qquad \frac{\overline{HB}}{\overline{HM}} \cdot \frac{\overline{DM}}{\overline{DA}} \cdot \frac{\overline{FA}}{\overline{FB}} = 1.$$

Suy ra:

$$\frac{\overline{KM}}{\overline{KC}} = \frac{\overline{EA}}{\overline{EC}} \cdot \frac{\overline{DM}}{\overline{DA}}, \qquad \frac{\overline{HB}}{\overline{HM}} = \frac{\overline{FB}}{\overline{FA}} \cdot \frac{\overline{DA}}{\overline{DM}}. \qquad (1)$$

Áp dụng định lí Céva cho tam giác $$ABC$$ với bộ ba đường thẳng đồng quy $$AD, BE, CF$$:

$$\frac{\overline{DC}}{\overline{DB}} \cdot \frac{\overline{FB}}{\overline{FA}} \cdot \frac{\overline{EA}}{\overline{EC}} = -1.$$

Từ đó:

$$\frac{\overline{DC}}{\overline{DB}} = -\frac{\overline{FA}}{\overline{FB}} \cdot \frac{\overline{EC}}{\overline{EA}}. \qquad (2)$$

Từ (1) và (2) ta có

$$\frac{\overline{KM}}{\overline{KC}} \cdot \frac{\overline{HB}}{\overline{HM}} \cdot \frac{\overline{DC}}{\overline{DB}} = -1.$$

Vậy theo phần đảo của định lí Céva, $$BK, CH, MD$$ đồng quy. Hay $$AD, BK, CH$$ đồng quy.

**Bài toán 8 (Mở rộng bài toán 7 trong hình học cầu).** Cho tam giác $$S - ABC$$ với điểm $$M$$ nằm trong tam giác. Các tia $$S - AM, S - BM, S - CM$$ cắt các cạnh $$S - BC, S - CA, S - AB$$ tương ứng tại $$D, E, F$$. Gọi $$K$$ là giao điểm của $$S - DE$$ và $$S - CM$$, gọi $$H$$ là giao điểm của $$S - DF$$ và $$S - BM$$. Chứng minh rằng các đường thẳng $$S - AD, S - BK, S - CH$$ đồng quy.

Áp dụng định lí Ménélaus cho tam giác $$S - AMC$$ (với bộ ba điểm thẳng hàng $$E, K, D$$) và tam giác $$S - AMB$$ (với bộ ba điểm thẳng hàng $$F, H, D$$) ta có

$$\frac{\sin\frac{\overline{KM}}{R}}{\sin\frac{\overline{KC}}{R}} \cdot \frac{\sin\frac{\overline{EC}}{R}}{\sin\frac{\overline{EA}}{R}} \cdot \frac{\sin\frac{\overline{DA}}{R}}{\sin\frac{\overline{DM}}{R}} = 1, \qquad \frac{\sin\frac{\overline{HB}}{R}}{\sin\frac{\overline{HM}}{R}} \cdot \frac{\sin\frac{\overline{DM}}{R}}{\sin\frac{\overline{DA}}{R}} \cdot \frac{\sin\frac{\overline{FA}}{R}}{\sin\frac{\overline{FB}}{R}} = 1.$$

Suy ra:

$$\frac{\sin\frac{\overline{KM}}{R}}{\sin\frac{\overline{KC}}{R}} = \frac{\sin\frac{\overline{EA}}{R}}{\sin\frac{\overline{EC}}{R}} \cdot \frac{\sin\frac{\overline{DM}}{R}}{\sin\frac{\overline{DA}}{R}}, \qquad \frac{\sin\frac{\overline{HB}}{R}}{\sin\frac{\overline{HM}}{R}} = \frac{\sin\frac{\overline{FB}}{R}}{\sin\frac{\overline{FA}}{R}} \cdot \frac{\sin\frac{\overline{DA}}{R}}{\sin\frac{\overline{DM}}{R}}. \qquad (1)$$

Áp dụng định lí Céva cho tam giác $$S - ABC$$ với bộ ba đường thẳng đồng quy $$S - AD, S - BE, S - CF$$:

$$\frac{\sin\frac{\overline{DC}}{R}}{\sin\frac{\overline{DB}}{R}} \cdot \frac{\sin\frac{\overline{FB}}{R}}{\sin\frac{\overline{FA}}{R}} \cdot \frac{\sin\frac{\overline{EA}}{R}}{\sin\frac{\overline{EC}}{R}} = -1.$$

Từ đó:

$$\frac{\sin\frac{\overline{DC}}{R}}{\sin\frac{\overline{DB}}{R}} = -\frac{\sin\frac{\overline{FA}}{R}}{\sin\frac{\overline{FB}}{R}} \cdot \frac{\sin\frac{\overline{EC}}{R}}{\sin\frac{\overline{EA}}{R}}. \qquad (2)$$

Từ (1) và (2) ta có:

$$\frac{\sin\frac{\overline{KM}}{R}}{\sin\frac{\overline{KC}}{R}} \cdot \frac{\sin\frac{\overline{HB}}{R}}{\sin\frac{\overline{HM}}{R}} \cdot \frac{\sin\frac{\overline{DC}}{R}}{\sin\frac{\overline{DB}}{R}} = -1.$$

Vậy theo phần đảo của định lí Céva, $$S - BK, S - CH, S - MD$$ đồng quy. Hay $$S - AD, S - BK, S - CH$$ đồng quy.

**Bài toán 9 (Mở rộng bài toán 7 trong hình học Lobachevsky).** Cho tam giác $$L - ABC$$ với điểm $$M$$ nằm trong tam giác. Các tia $$L - AM, L - BM, L - CM$$ cắt các cạnh $$L - BC, L - CA, L - AB$$ tương ứng tại $$D, E, F$$. Gọi $$K$$ là giao điểm của $$L - DE$$ và $$L - CM$$, gọi $$H$$ là giao điểm của $$L - DF$$ và $$L - BM$$. Chứng minh rằng các đường thẳng $$L - AD, L - BK, L - CH$$ đồng quy.

Áp dụng định lí Ménélaus cho tam giác $$L - AMC$$ (với bộ ba điểm thẳng hàng $$E, K, D$$) và tam giác $$L - AMB$$ (với bộ ba điểm thẳng hàng $$F, H, D$$) ta có

$$\frac{\sinh\frac{\overline{KM}}{R}}{\sinh\frac{\overline{KC}}{R}} \cdot \frac{\sinh\frac{\overline{EC}}{R}}{\sinh\frac{\overline{EA}}{R}} \cdot \frac{\sinh\frac{\overline{DA}}{R}}{\sinh\frac{\overline{DM}}{R}} = 1, \qquad \frac{\sinh\frac{\overline{HB}}{R}}{\sinh\frac{\overline{HM}}{R}} \cdot \frac{\sinh\frac{\overline{DM}}{R}}{\sinh\frac{\overline{DA}}{R}} \cdot \frac{\sinh\frac{\overline{FA}}{R}}{\sinh\frac{\overline{FB}}{R}} = 1.$$

Suy ra:

$$\frac{\sinh\frac{\overline{KM}}{R}}{\sinh\frac{\overline{KC}}{R}} = \frac{\sinh\frac{\overline{EA}}{R}}{\sinh\frac{\overline{EC}}{R}} \cdot \frac{\sinh\frac{\overline{DM}}{R}}{\sinh\frac{\overline{DA}}{R}}, \qquad \frac{\sinh\frac{\overline{HB}}{R}}{\sinh\frac{\overline{HM}}{R}} = \frac{\sinh\frac{\overline{FB}}{R}}{\sinh\frac{\overline{FA}}{R}} \cdot \frac{\sinh\frac{\overline{DA}}{R}}{\sinh\frac{\overline{DM}}{R}}. \qquad (1)$$

Áp dụng định lí Céva cho tam giác $$L - ABC$$ với bộ ba đường thẳng đồng quy $$L - AD, L - BE, L - CF$$:

$$\frac{\sinh\frac{\overline{DC}}{R}}{\sinh\frac{\overline{DB}}{R}} \cdot \frac{\sinh\frac{\overline{FB}}{R}}{\sinh\frac{\overline{FA}}{R}} \cdot \frac{\sinh\frac{\overline{EA}}{R}}{\sinh\frac{\overline{EC}}{R}} = -1.$$

Từ đó:

$$\frac{\sinh\frac{\overline{DC}}{R}}{\sinh\frac{\overline{DB}}{R}} = -\frac{\sinh\frac{\overline{FA}}{R}}{\sinh\frac{\overline{FB}}{R}} \cdot \frac{\sinh\frac{\overline{EC}}{R}}{\sinh\frac{\overline{EA}}{R}}. \qquad (2)$$

Từ (1) và (2) ta có:

$$\frac{\sinh\frac{\overline{KM}}{R}}{\sinh\frac{\overline{KC}}{R}} \cdot \frac{\sinh\frac{\overline{HB}}{R}}{\sinh\frac{\overline{HM}}{R}} \cdot \frac{\sinh\frac{\overline{DC}}{R}}{\sinh\frac{\overline{DB}}{R}} = -1.$$

Vậy theo phần đảo của định lí Céva, $$L - BK, L - CH, L - MD$$ đồng quy. Hay $$L - AD, L - BK, L - CH$$ đồng quy.

## 5. Kết luận

Chúng ta vừa có một số khám phá mở rộng thú vị từ hình học Euclid sang hình học cầu và hình học Lobachevsky. Phương pháp mở rộng này là một phương pháp phát hiện các bài toán mới. Chính vì thế, phương pháp rất quan trọng đối với phát triển tư duy. Bài viết này cần trao đổi gì thêm? Mong được sự chia sẻ của các bạn.

## Tài liệu tham khảo

- [1] N.V. Efimov (1980), *Higher geometry*, Mir Publishers Moscow.
- [2] P. Constan (1941), *Cours de Trigonométrie Sphérique*, Paris Société D’Éditions.
- [3] Tạp chí *Toán học và Tuổi trẻ*.
- [4] Steve Szydlik, *Hyperbolic constructions in Geometer’s Sketchpad*, `http://www.maa.org`.
