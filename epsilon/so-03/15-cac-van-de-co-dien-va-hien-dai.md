---
layout: epsilon_article
issue_slug: "so-03"
slug: "15-cac-van-de-co-dien-va-hien-dai"
section: "Chuyên mục bài toán"
title: "Các vấn đề cổ điển và hiện đại"
author: "Trần Nam Dũng"
pages: "223–237"
year: 2015
lang: vi
permalink: /epsilon/so-03/cac-van-de-co-dien-va-hien-dai/
---

*Trần Nam Dũng (Đại học Khoa học Tự nhiên, ĐHQG TP. HCM)*

## Giới thiệu

Chuyên mục này dành cho các vấn đề cổ điển và hiện đại được trình bày dưới dạng các bài toán xâu chuỗi. Đó có thể là chuỗi các bài để giải bài toán đẳng chu, chứng minh đẳng thức Euler kỳ diệu $$1 + \frac{1}{2^2} + \frac{1}{3^2} + \cdots = \frac{\pi^2}{6}$$, một chuỗi bài toán vận trù... Cách trình bày xuất phát từ những vấn đề đơn giản, dễ hiểu, những khái niệm mới sẽ được định nghĩa luôn trong bài để có thể đọc tương đối độc lập. Và mỗi một chuỗi bài sẽ nêu ra những vấn đề nhất định, có thể là giải quyết một bài toán kinh điển hay nêu ra những giả thuyết mới, những vấn đề mới.

Ban Biên tập khuyến khích các độc giả gửi lời giải (toàn phần hoặc từng phần) cho Ban Biên tập. Các lời giải hay sẽ được chọn đăng trong các số tiếp theo (N+3). Thư điện tử xin gửi về theo địa chỉ `trannamdung@yahoo.com`, tiêu đề bắt đầu bởi: `"[Epsilon] [Lời giải]"`

Trong số này chúng tôi chọn đăng chuỗi bài toán về **Khối vuông Rubik** được Alexey Kanel-Belov, Ilya Ivanov-Pogodaev, Alexey Malistov, Dmitriy Baranov, Ivan Mitrofanov đề xuất cho Hội nghị mùa hè của Cuộc thi toán giữa các thành phố, năm 2008. Đặc biệt, dành cho các học sinh lớp lớn tiểu học, các học sinh THCS, THPT và các thầy cô giáo phổ thông chúng tôi giới thiệu chuỗi bài toán **Phát triển tư duy tổ hợp qua các bài toán đếm**.

---

## 1. Phát triển tư duy tổ hợp qua các bài toán đếm

Đếm số đoạn thẳng, số tam giác, số hình vuông không phải để cho vui mà thực ra hình thành các tư duy tổ hợp rất quan trọng: biết chia trường hợp, biết phân loại, biết dự đoán quy luật, biết tổng quát hóa, biết loại trừ... Dưới đây là chuỗi các bài toán đếm dành cho các học sinh lớp lớn của tiểu học và các lớp Trung học cơ sở. Với những tư duy tổ hợp được hình thành ở mức độ trực giác, khi được trang bị các công cụ tổ hợp, học sinh sẽ dễ dàng hiểu nhanh, hiểu sâu các khái niệm và có khả năng áp dụng.

**Bài toán 1.** Có 5 điểm nằm trên một đường thẳng. Hỏi có bao nhiêu đoạn thẳng được tạo thành?

![5 điểm trên một đường thẳng](/public/epsilon/so-03/figures/fig15-c1.svg)

**Bài toán 2.** Có 5 điểm nằm trên một đường thẳng và 1 điểm nằm ngoài đường thẳng đó. Hỏi có bao nhiêu tam giác được tạo thành?

![5 điểm trên đường thẳng và 1 điểm ngoài](/public/epsilon/so-03/figures/fig15-c2.svg)

**Bài toán 3.** Có 4 điểm trên 1 đường thẳng và 5 điểm trên một đường thẳng khác. Hỏi có bao nhiêu tam giác có đỉnh tại các điểm đó?

![4 điểm trên 1 đường thẳng và 5 điểm trên đường thẳng khác](/public/epsilon/so-03/figures/fig15-c3.svg)

**Bài toán 4.** Trên 3 cạnh của một tam giác có tương ứng 3, 4, 5 điểm. Hỏi có bao nhiêu tam giác có đỉnh tại các điểm đó?

![3, 4, 5 điểm trên 3 cạnh của tam giác](/public/epsilon/so-03/figures/fig15-c4.svg)

**Bài toán 5.** Có 9 điểm tạo thành 1 lưới vuông $$3 \times 3$$. Hỏi có bao nhiêu tam giác có đỉnh tại các điểm đã cho?

![Lưới vuông 3x3 gồm 9 điểm](/public/epsilon/so-03/figures/fig15-c5.svg)

**Bài toán 6.** Có bao nhiêu tam giác trong hình sau?

![Đếm số tam giác](/public/epsilon/so-03/figures/fig15-c6.svg)

**Bài toán 7.** Trong hình trên (dưới đây) có bao nhiêu hình vuông?

![Lưới vuông 4x4](/public/epsilon/so-03/figures/fig15-c7.svg)

**Bài toán 8.** Trong các hình sau có tương ứng bao nhiêu hình chữ nhật?

![Các lưới vuông n=1, n=2, n=3](/public/epsilon/so-03/figures/fig15-c8.svg)

**Bài toán 9.** Thử dự đoán xem trong hình ở bài 7 có bao nhiêu hình chữ nhật? Kiểm tra dự đoán của bạn bằng cách đếm trực tiếp.

**Bài toán 10.** Có bao nhiêu hình bình hành trong hình sau?

![Đếm số hình bình hành](/public/epsilon/so-03/figures/fig15-c9.svg)

**Bài toán 11.** Vẽ 9 điểm trên mặt phẳng sao cho có đúng 74 tam giác có đỉnh tại các điểm này.

---

## 2. Khối vuông Rubik và bài toán Higman

Đối tượng nghiên cứu của chúng ta là khối vuông Rubik và các trò chơi gần với nó. Trước khi bắt đầu nghiên cứu khối vuông Rubik, ta hãy làm một số bài toán chuẩn bị.

**Các bài toán chuẩn bị:**

**Bài toán 1.** Có 12 khối lập phương xếp thành một dãy, được đánh số theo thứ tự từ 1 đến 12 từ trái sang phải. Khi chiếc trống thần gõ một tiếng, hai hình lập phương nào đó sẽ đổi chỗ cho nhau. Sau 333 tiếng trống, mỗi khối lập phương sẽ nhảy lên vì hạnh phúc nếu thấy bên phải nó có một số lẻ các hình lập phương với số nhỏ hơn số của nó. Hỏi có thể có đúng 6 hình lập phương nhảy lên vì hạnh phúc?

**Bài toán 2.** Có 42 khối lập phương xếp thành một hàng, được đánh số theo thứ tự tăng dần. Một nước đi cho phép đổi chỗ hai khối lập phương bất kỳ. Có thể xảy ra tình huống sau đúng 2008 nước đi thì hai khối lập phương đầu đổi chỗ cho nhau, còn tất cả các khối lập phương khác vẫn ở chỗ cũ?

**Bài toán 3.** Có 20 khối lập phương có màu khác nhau xếp thành một vòng tròn. Với mỗi nước đi có thể nhấc 3 khối lập phương lên và xếp khối lập phương thứ nhất vào chỗ của khối thứ hai, khối thứ hai vào chỗ của khối thứ ba và khối thứ ba vào chỗ của khối thứ nhất. Có thể xảy ra khả năng sau một số bước thì tất cả các khối lập phương đều dịch sang 1 bước so với cũ theo chiều kim đồng hồ?

**Bài toán 4.** Các mặt của một khối lập phương được sơn bằng các màu khác nhau. Từ một số các khối lập phương như thế ta xếp thành hình chữ nhật $$m \times n$$. Ta có thể chọn mọi dãy các khối nhỏ (dọc hay ngang) và xoay đồng thời các khối nhỏ theo chiều ngang (hay chiều dọc). Chứng minh rằng ta có thể xoay tất cả các khối nhỏ để các mặt trên có màu giống nhau.

### 2.1. Chuỗi A - Khối vuông (lập phương) Rubik

Để rõ ràng ta sẽ gọi *khối lập phương* là cả khối lập phương lớn, còn *khối nhỏ* sẽ là các khối lập phương nhỏ tạo thành khối lập phương lớn. Mỗi một mặt của khối lập phương, được tạo thành từ 9 khối nhỏ, có thể quay theo chiều kim đồng hồ và ngược chiều kim đồng hồ. Có thể thực hiện một vài phép quay như thế liên tiếp và ta sẽ gọi là *tổ hợp các phép quay*, hay đơn giản là *tổ hợp*.

Các mặt của khối lập phương sẽ được ký hiệu bằng các chữ in hoa, ví dụ $$A, B, C$$. Phép quay theo chiều kim đồng hồ một mặt nào đó sẽ ký hiệu đơn giản bằng đúng chữ cái đó luôn, ví dụ $$A$$. Phép quay ngược chiều kim đồng hồ được ký hiệu là $$A^{-1}$$. Tổ hợp các phép quay sẽ được viết bằng dãy các chữ cái: ví dụ ký pháp $$ABA^{-1}C$$ nghĩa là đầu tiên ta quay mặt $$A$$ theo chiều kim đồng hồ, sau đó quay mặt $$B$$ theo chiều kim đồng hồ, sau đó mặt $$A$$ ngược chiều kim đồng hồ và cuối cùng là mặt $$C$$ theo chiều kim đồng hồ.

Với các phép quay (hay các tổ hợp) $$X$$ và $$Y$$ ta gọi *giao hoán tử* của chúng là tổ hợp $$XYX^{-1}Y^{-1}$$.

Các khối nhỏ có 3 loại: loại *trung tâm* – ở giữa các mặt, *góc* – ở các góc khối lập phương và *giữa* – ở giữa các cạnh của khối lập phương. Ta tưởng tượng rằng các khối góc và giữa không được gắn với gì cả, tức là ta có thể thoải mái gỡ ra và chuyển. Ở đây các khối góc đổi chỗ cho nhau và các khối giữa đổi chỗ cho nhau, và các mặt của các khối nhỏ nhìn thấy từ bên ngoài trước khi đổi vẫn là các mặt ngoài sau khi đổi. (Các khối trung tâm ta không bao giờ đổi chỗ). Mọi vị trí có thể thu được bằng cách đổi chỗ như vậy ta gọi là *trạng thái*. Ta sẽ nói khối lập phương mà tất cả các mặt đều đơn sắc (cùng một màu) là ở *trạng thái đúng*. Ta sẽ nói khối nhỏ ở *vị trí đúng* nếu như màu các mặt của nó giống như màu tại trạng thái đúng của khối lập phương. Nếu như từ một trạng thái ta có thể bằng một tổ hợp các bước thu được một trạng thái khác thì ta nói rằng các trạng thái này *liên thông với nhau*. *Trạng thái giải được* là trạng thái liên thông với trạng thái đúng.

**A1.** Một tổ hợp các phép quay đưa khối lập phương ra khỏi trạng thái ban đầu. Chứng minh rằng nếu ta lặp lại một số lần thì ta lại thu được trạng thái ban đầu.

**A2.** Tồn tại hay không một tổ hợp toàn năng các phép quay mà nếu áp dụng nó một số khác nhau lần, có thể chuyển khối lập phương về trạng thái đúng từ mọi trạng thái giải được?

**A3.** Hãy nghĩ ra tổ hợp các phép quay cho phép đổi chỗ các khối nhỏ $$1, 2, 3$$ và giữ các khối giữa khác tại chỗ (hình 15.1).

![Hình 15.1: Đổi chỗ các khối nhỏ 1, 2, 3](/public/epsilon/so-03/figures/fig15-1.svg)

*Hình 15.1: Hãy nghĩ ra tổ hợp các phép quay cho phép đổi chỗ các khối nhỏ 1, 2, 3 và giữ các khối giữa khác tại chỗ.*

**A4.** Chứng minh rằng tổ hợp $$A^{-1}C^{-1}B^{-1}A^{-1}BAC$$ sẽ đổi chỗ các khối nhỏ $$1$$ và $$2$$ và giữ các khối giữa khác tại chỗ (hình 15.2, bên trái).

![Hình 15.2: Minh họa cho bài toán A4 (bên trái) và A5 (bên phải)](/public/epsilon/so-03/figures/fig15-2.svg)

*Hình 15.2: Minh họa cho bài toán A4 (bên trái) và A5 (bên phải).*

**A5.** Hãy tìm tổ hợp cho phép các khối nhỏ $$1$$ và $$2$$ đồng thời xoay tại chỗ còn các khối giữa khác thì vẫn ở chỗ cũ và ở thế cũ (hình 15.2, bên phải)?

**A6.** Chứng minh rằng không tồn tại tổ hợp cho phép khối nhỏ $$1$$ xoay tại chỗ còn các khối giữa khác thì vẫn ở chỗ cũ và ở thế cũ (hình 15.2, bên phải).

**A7.** Giả sử trạng thái của khối lập phương là giải được. Hãy mô tả cách đặt tất cả các khối giữa vào chỗ của mình. Giả sử trạng thái của khối lập phương không nhất thiết giải được. Hãy xét tất cả các trạng thái của các khối giữa và mô tả tất cả các trạng thái liên thông với trạng thái đó.

**A8.** Hãy tìm một tổ hợp không tầm thường các phép quay mà nếu áp dụng 3 lần, nó sẽ không tạo ra thay đổi nào.

**A9.** Hãy tìm một tổ hợp các phép quay, cho phép đổi chỗ vòng tròn các khối nhỏ $$1, 2, 3$$ (hình 15.3, bên trái), và không làm thay đổi vị trí của các khối góc và giữ tất cả các khối giữa khác ở chỗ cũ và ở thế cũ.

**A10.** Giả sử trạng thái của khối lập phương là giải được. Hãy mô tả cách xếp các khối góc vào vị trí của mình mà không làm thay đổi vị trí của các khối giữa. Giả sử trạng thái của khối lập phương không nhất thiết giải được. Hãy xét tất cả các trạng thái của các khối góc và mô tả tất cả các trạng thái liên thông với trạng thái đó.

![Hình 15.3: Minh họa cho bài toán A9 (bên trái) và A12 (bên phải)](/public/epsilon/so-03/figures/fig15-3.svg)

*Hình 15.3: Minh họa cho bài toán A9 (bên trái) và A12 (bên phải).*

**A11.** Chứng minh rằng không tồn tại một tổ hợp các phép quay cho phép xoay tại chỗ một khối góc và giữ tất cả các khối khác tại chỗ đó và tại thế đó.

**A12.** Hãy tìm một tổ hợp các phép quay cho phép đồng thời xoay các khối nhỏ $$1, 2, 3$$ (hình 15.3, bên phải) sang một góc 120 độ theo chiều kim đồng hồ và không thay đổi vị trí các khối nhỏ khác.

**A13.** Hãy mô tả cách xoay khối Rubik, nếu biết rằng nó ở trạng thái giải được.

**A14.** Làm sao theo thế của các khối góc xác định được ta có thể xếp thành khối Rubik được không, nếu chúng ở đúng chỗ của chúng, còn các khối giữa thì ở vị trí đúng?

**A15.** Hãy tìm số tối đa các trạng thái đôi một không liên thông của khối lập phương.

**A16.** Hãy tính số trạng thái giải được của khối vuông Rubik.

### 2.2. Chuỗi B

Trong các bài toán của chuỗi này, ta sẽ xem xét một số các trò chơi nát óc tương tự. Ta sẽ nói hai tổ hợp phép quay là khác nhau, nếu như, nếu cùng áp dụng vào một trạng thái, ta sẽ thu được các kết quả khác nhau.

**B1.** Trên bàn cờ ta xếp các số từ 1 đến 64, mỗi ô một số. Cho phép chọn một hình vuông $$2 \times 2$$ bất kỳ và đổi chỗ các số trong đó theo chiều kim đồng hồ. Chứng minh rằng sử dụng các phép toán này, ta có thể thu được mọi cách xếp.

**B2.** Xét khối $$2 \times 2 \times 2$$. Hãy mô tả tất cả các trạng thái giải được. Có bao nhiêu trạng thái như vậy?

![Hình 15.4: Chiếc vòng Hungary](/public/epsilon/so-03/figures/fig15-4.svg)

*Hình 15.4: “Chiếc vòng Hungary”.*

**B3.** Xét trò chơi “Chiếc vòng Hungary” (xem hình 15.4). Đây là trò chơi nát óc phẳng, được tạo thành bởi 2 hay một vài vòng tròn dính với nhau, trên đó có một số ô tròn được đánh số. Một số trong số các ô tròn này có thể thuộc vào hơn một vòng tròn. Mỗi một bước đi, ta di chuyển một vòng tròn theo một hay vài nấc cùng với tất cả các ô của nó. Khoảng cách giữa các ô tròn là như nhau. Ô tròn thuộc về nhiều hơn một vòng tròn có thể chạy theo bất cứ vòng tròn nào chứa nó. Để đơn giản, ta xét trò chơi với hai vòng tròn, mỗi vòng chứa 6 ô tròn. Các ô 1 và 3 có thể di chuyển cùng bất cứ vòng nào. Chú ý rằng mỗi một nước đi tương ứng với một hoán vị trên tập hợp các số $$\{1, 2, \dots, 10\}$$. Hãy mô tả tất cả các trạng thái có thể chuyển đến được từ trạng thái ban đầu.

**B4.** Xét trò chơi “Xích đạo” (xem hình 15.5). Trò chơi nát óc này cấu tạo từ một mặt cầu, được bao bọc bởi 3 chiếc đai, mỗi chiếc chia thành 12 phần, có dạng phần của mặt cầu. Hai chiếc đai bất kỳ giao nhau dưới một góc vuông và có 2 mảnh chung, ta gọi là các nút. Có tất cả 6 nút. Cho phép di chuyển các đai sao cho mảnh này chuyển thành mảnh kia. Tổng số các mảnh có thể di chuyển là $$3 \times 12 - 6 = 30$$. Hãy mô tả tất cả các trạng thái có thể chuyển đến được từ trạng thái ban đầu.

![Hình 15.5: Trò chơi Xích đạo](/public/epsilon/so-03/figures/fig15-5.svg)

*Hình 15.5: Trò chơi “Xích đạo”.*

**B5.** Xét khối vuông $$4 \times 4 \times 4$$. Hãy mô tả tất cả các trạng thái đến được.

**B6.** Xét trò chơi “15”. Trong hình vuông $$4 \times 4$$ có 15 tấm bìa được đánh số từ 1 đến 15. Có 1 ô trống. Mỗi một nước đi cho phép chọn tấm bìa kề cạnh với ô trống và chuyển tấm bìa đó vào ô trống. Hãy mô tả tất cả các trạng thái đến được.

**B7.** Có tối đa bao nhiêu trạng thái đôi một không liên thông của khối vuông $$4 \times 4 \times 4$$?

**B8.** Hãy tìm hệ các bất biến cho khối vuông $$4 \times 4 \times 4$$.

**B9.** Hãy tìm hệ các bất biến cho khối vuông $$n \times n \times n$$.

### 2.3. Chuỗi C

**C1.** Xét tứ diện đều. Ta có thể xoay tứ diện thế nào cho nó biến thành chính nó nhưng một số đỉnh có thể đổi chỗ. Có bao nhiêu cách chuyển như vậy?

**C2.** Câu hỏi tương tự cho hình lập phương. Các đường chéo của hình lập phương sẽ như thế nào trong các di chuyển này?

Giả sử ta có một khối đa diện đều. Cũng tương tự như phép quay khối vuông Rubik và các trò chơi nát óc khác, ta có thể thực hiện tổ hợp của các phép di chuyển. Rõ ràng tổ hợp này cũng là một phép di chuyển biến khối đa diện thành chính nó. Ta gọi tổ hợp của hai di chuyển như vậy là *tích* của hai phép di chuyển.

Ta sẽ gọi di chuyển mà đa diện nói chung không di chuyển gì cả và tất cả các đỉnh đứng yên tại chỗ là *đơn vị*. Nếu như có một di chuyển nào đó “nhân” với di chuyển đơn vị thì di chuyển đó không thay đổi.

**C3.** Giả sử có $$n$$ phần tử. Xét tất cả các phép biến đổi sắp xếp các phần tử này theo một thứ tự khác. Ví dụ với $$n = 3$$ thì có 6 sắp xếp như vậy:

1. Đổi chỗ 1 và 2, để yên 3;
2. Đổi chỗ 2 và 3, để yên 1;
3. Đổi chỗ 1 và 3, để yên 2;
4. Đổi 1 sang chỗ của 2, 2 sang chỗ của 3, 3 sang chỗ của 1 (xích độ dài 3);
5. Đổi 1 sang chỗ của 3, 3 sang chỗ của 2, 2 sang chỗ của 1 (xích độ dài 3);
6. Để tất cả các phần tử tại chỗ.

Một cách tương tự có thể viết ra tất cả các sắp xếp (ta sẽ gọi là *hoán vị*) với mọi $$n$$. Tích của hai hoán vị là hoán vị thu được bằng cách áp dụng hoán vị thứ nhất, sau đó hoán vị thứ hai. Hoán vị nào sẽ là đơn vị?

Hãy kiểm tra rằng với mọi di chuyển $$A$$, tồn tại di chuyển $$A^{-1}$$ mà $$AA^{-1} = A^{-1}A = E$$, trong đó $$E$$ – di chuyển đơn vị. Hãy kiểm tra rằng quy tắc $$(AB)C = A(BC)$$ được thỏa mãn.

**C4.** Xét tập hợp $$A$$ – tập hợp tất cả các di chuyển biến khối lập phương vào chính nó và $$B$$ là tập hợp tất cả các hoán vị của 4 phần tử. Hãy chỉ ra tương ứng giữa hai tập hợp để tích trong tập hợp này tương ứng với tích trong tập hợp kia.

**Định nghĩa.** Tập hợp $$G$$ mà các điều kiện sau đây được thỏa mãn:

1. Với mỗi hai phần tử xác định tích của chúng thỏa mãn luật kết hợp $$(AB)C = A(BC)$$ ($$A, B, C \in G$$);
2. Tồn tại phần tử đơn vị $$E \in G$$: $$AE = EA = A$$ với mọi $$A \in G$$;
3. Với mọi phần tử $$A \in G$$ tồn tại phần tử nghịch đảo $$A^{-1} \in G$$: $$AA^{-1} = A^{-1}A = E$$;

được gọi là một **nhóm**.

Nhóm các hoán vị từ bài toán C3 được ký hiệu là $$S_n$$.

**C5.** Chứng minh rằng các tập hợp sau cùng các phép toán là nhóm:

1. Tập hợp các số nguyên theo phép cộng;
2. Tập hợp các số hữu tỷ dương theo phép nhân;
3. Tập hợp các dãy các phép quay của khối vuông Rubik theo phép nối (tổ hợp).

**C6.** Các tập hợp sau có phải là nhóm không:

1. Tập hợp các số hữu tỷ theo phép nhân;
2. Tập hợp các từ trong bảng chữ cái hữu hạn (có cả từ rỗng) đối với phép nối hai từ;
3. Tập hợp các từ từ các chữ cái $$\{a, b, c\}$$ (kể cả từ rỗng), với điều kiện có thể thay đổi bất kỳ trong các từ $$XabcY$$, $$XbcaY$$, $$XcabY$$ thành $$XY$$ với mọi từ $$X$$ và $$Y$$ (tức là xóa $$abc, bca, cab$$ từ mọi từ), cũng như thực hiện phép toán ngược (viết thêm các từ tương ứng);
4. Tập hợp các chuyển vị của 4 phần tử $$(12)(34), (13)(24), (14)(23)$$ và phép biến đổi đồng nhất?

*Ghi chú:* ký hiệu $$(123)(4567)$$ có nghĩa là trong mỗi dấu ngoặc, các phần tử thay đổi vòng tròn: $$1 \to 2 \to 3 \to 1$$ / $$4 \to 5 \to 6 \to 7 \to 4$$.

**Định nghĩa.** Giả sử $$G$$ là một nhóm, $$H$$ là tập con của $$G$$. Nếu như $$H$$ chứa phần tử đơn vị của nhóm $$G$$ và nếu như $$H$$ chứa tất cả các tích các phần tử của $$H$$ và các nghịch đảo của chúng thì $$H$$ được gọi là **nhóm con**.

**C7.** Giả sử $$H$$ là nhóm con trong $$G$$. Chứng minh rằng $$H$$ là một nhóm.

**C8.** Tìm tất cả các nhóm con của $$S_3$$.

**C9. Định lý Lagrange.** Chứng minh rằng số phần tử trong mọi nhóm hữu hạn chia hết cho số phần tử trong một nhóm con bất kỳ của nó.

**C10.** Tìm nhóm con gồm $$n!/2$$ phần tử trong $$S_n$$, trong đó $$n > 2$$. Ta gọi nhóm trong bài toán trước là $$A_n$$.

**C11.** Chứng minh rằng mọi phần tử của $$A_n$$ là tích của các xích độ dài 3.

**Định nghĩa.** Phần tử $$aba^{-1}b^{-1}$$ được gọi là **giao hoán tử** của các phần tử $$a$$ và $$b$$.

**Định nghĩa.** **Giao hoán tử của nhóm** $$G$$ là nhóm con gồm tất cả các tích các giao hoán tử.

**C12.** Tìm giao hoán tử của các nhóm $$S_3, A_3, A_4, S_n, A_n$$.

Ta chọn trong một nhóm $$G$$ nào đó một phần tử $$a$$. Mỗi một phần tử $$g$$ của nhóm ta cho tương ứng với phần tử $$a^{-1}ga$$. Phần tử này được gọi là *liên hợp với $$g$$ qua $$a$$*, hay đơn giản là *liên hợp*.

**C13.** Giả sử $$H$$ là nhóm con của $$G$$. Chứng minh rằng $$a^{-1}Ha$$ – tập hợp các phần tử liên hợp với $$H$$ cũng là nhóm con. Các nhóm con $$H$$ và $$a^{-1}Ha$$ được gọi là *liên hợp*.

**Định nghĩa.** Nhóm con mà qua mọi phép liên hợp đều biến thành chính nó được gọi là **chuẩn tắc**.

**C14.** Chứng minh rằng giao hoán tử của nhóm, phần tử đơn vị và cả nhóm là các nhóm con chuẩn tắc.

Trong một nhóm bất kỳ có hai nhóm con chuẩn tắc tầm thường là phần tử đơn vị và cả nhóm. Các nhóm con chuẩn tắc khác, nếu có, sẽ được gọi là không tầm thường. Các nhóm không có nhóm con chuẩn tắc không tầm thường được gọi là **nhóm đơn**.

**C15.** Với giá trị nào của $$n$$ thì $$S_n$$ là nhóm đơn?

**C16.** Chứng minh rằng $$A_n$$ là nhóm đơn với $$n \ge 5$$.

**C17.** Nhóm nào trong các nhóm $$S_n$$ hoặc $$A_n$$ tương ứng với các nhóm dịch chuyển của khối lập phương và khối tứ diện đều?

**C18.** Chứng minh rằng nhóm các phép dịch chuyển của khối nhị thập diện đều (*icosahedron*) tương ứng với $$A_5$$.

**C19.** Hãy tìm một nhóm có 8 phần tử mà trong đó tồn tại hai phần tử $$a$$ và $$b$$ sao cho $$ab \ne ba$$.

*(còn tiếp phần 2)*
