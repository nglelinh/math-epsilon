---
layout: epsilon_article
issue_slug: "so-04"
slug: "03-bieu-dien-nghia-cua-tu-bang-vec-to"
section: "Toán học ứng dụng"
title: "Biểu diễn nghĩa của từ bằng véc-tơ"
author: "Lê Phong"
pages: "37–46"
year: 2015
lang: vi
permalink: /epsilon/so-04/bieu-dien-nghia-cua-tu-bang-vec-to/
---

**Lê Phong** *(Đại học Amsterdam, Hà Lan)*

Tuy rằng thời điểm chúng ta có thể tạo ra những cỗ máy có trí tuệ như người chắc chắn sẽ không
đến trong nay mai, việc làm cho máy tính hiểu được những gì chúng ta nói đã đạt được một số
đột phá nhất định. Bài viết này sẽ giới thiệu một hướng nghiên cứu mà trong đó ngữ nghĩa của
từ được biểu diễn bằng véc-tơ, từ đó tạo nền tảng cho việc xây dụng một hệ thống hoàn chỉnh
có thể tự động giao tiếp với con người.

## 1. Máy hiểu Tiếng người
Con người đã chế tạo được những cỗ máy thám hiểm Sao Hoả, lặn xuống nơi sâu nhất đại
dương, hay có khả năng tính toán siêu việt. Thế nhưng việc xây dựng trí tuệ nhân tạo thông
minh như con người vẫn chỉ mới tồn tại trên phim ảnh, tiểu thuyết. Nói như thế không có nghĩa
là điều đó không thể: máy tính chúng ta chế tạo ngày càng mạnh mẽ hơn, thông minh hơn. Một
số nhà tương lai học, nổi bật là Ray Kurzweil, tin rằng thời điểm ra đời của trí tuệ nhân tạo đang
đến rất gần [5].
Tuy nhiên, làm thế nào để biết được một cỗ máy có trí tuệ như chúng ta? Đây là một câu hỏi
mang tính triết học hơn là khoa học kỹ thuật. Alan Turing, cha đẻ của ngành khoa học máy tính,
đã đề xuất một bài kiểm tra [9] (vì thế mang tên là Turing test) dựa trên trò chơi “bắt chước”
(imitation game)[^1]. Bài kiểm tra này có thể mô tả nôm na như sau: có một máy tính A và hai
người B, C. Người C không nhìn thấy và không biết A, B. Người C có thể giao tiếp với A và B
thông qua gõ bàn phím. Sau khi giao tiếp xong mà C không thể phân biệt được đâu là máy tính,
đâu là người thì máy tính A có thể coi là có trí tuệ như người.
Điều lẽ dĩ nhiên là có nhiều người không đồng tình với bài kiểm tra này. Một trong những lý do
là tâm lý con người có thể bị đánh lừa bằng những mánh khoé hết sức đơn giản như là cố tình
đưa ra những từ sai chính tả. Điều đáng nói ở đây là, nếu nhìn theo khía cạnh khoa học, một cỗ
máy có trí tuệ nhân tạo thì phải hiểu được con người nói gì và sinh ra được lời đối đáp thích hợp.
Chế tạo được cỗ máy như vậy là một trong những mục đích tối thượng của ngành Xử lý ngôn
ngữ tự nhiên (Natural language processing).
Một ngôn ngữ (viết) là một tập hợp các chuỗi ký hiệu, cấu thành bằng việc kết nối các từ trong
một tập từ vựng thông qua một bộ các nguyên tắc ghép từ, được gọi là ngữ pháp. Do đó, để có
thể làm cho máy tính hiểu được ngôn ngữ, điều đầu tiên chúng ta có thể nghĩ đến là làm sao
cho máy tính hiểu được nghĩa của các từ. Ví dụ như làm sao nó có thể hiểu được rằng “chó” và
“mèo” là tên của hai loài động vật có bốn chân, có những hành vi tương đồng như ăn, ngủ, chạy,
nhảy. Về mặt lý thuyết, chúng ta có thể mô tả nghĩa của từ cho máy tính hiểu bằng việc liệt kê

“Imitation game” cũng là tên của một bộ phim kể về cuộc đời của Alan Turing. Ông đã giúp quân Đồng Minh
giải mã những thông điệp của quân Đức trong Thế chiến thứ hai. Nhờ vậy mà chiến tranh đã được kết thúc sớm,
giúp cứu sống rất nhiều sinh mệnh.


các đặc tính được kể ở trên. Về mặt thức tế, công việc như vậy đòi hỏi phải có những chuyên gia
về ngôn ngữ học, khiến cho tốn rất nhiều thời gian và tiền bạc.
Một trong những hướng giải quyết thông dụng bây giờ là tận dụng một lượng đồ sộ các văn bản
có sẵn trên Internet để tự động xây dựng nghĩa cho các từ. Bài viết này sẽ giới thiệu một hướng
nghiên cứu như vậy, được gọi là Distributional semantics[^2]. Bạn đọc sẽ thấy rằng, chỉ với một
vài công cụ toán hết sức đơn giản, một lý thuyết về ngữ nghĩa học hợp lý, và một lượng lớn văn
bản, chúng ta có thể làm được những thứ hết sức hữu dụng.

## 2. Distributional semantics
Câu hỏi trước tiên cần phải giải đáp chính là: cái gì quyết định nghĩa của từ? John Rupert Firth
năm 1957 đề xuất một quan điểm mà bây giờ trở thành “phương châm” để giải quyết vấn đề tự
động học nghĩa của từ:
You shall know a word by the company it keeps [4]
nghĩa là: nghĩa của một từ có thể được nhận biết bằng các từ đi kèm với nó. Để có thể hiểu được
ý của Firth, chúng ta có thể hình dung một tình huống như sau: giả sử như chúng ta đang đọc
một cuốn sách bằng tiếng Anh và gặp một từ rất lạ “bardiwac” lặp đi lặp lại nhiều lần:
- He handed her her glass of bardiwac.
- Beef dishes are made to complement the bardiwac.
- Nigel staggered to his feet, face flushed from too much bardiwac.
- Malbec, one of the lesser-known bardiwac grapes, responds well to Australia’s sunshine.
- I dined off bread and cheese and this excellent bardiwac.
- The drinks were delicious: blood-red bardiwac as well as light, sweet Rhenish.
Điều đáng nói ở đây là chúng ta hoàn toàn có thể đoán được nghĩa của từ này bằng cách suy
đoán dựa trên ngữ cảnh của nó. Từ câu đầu tiên, chúng ta có thể đoán rằng “bardiwac” là một
thứ chất lỏng. Câu thứ hai gợi ý rằng từ này chỉ một thứ được dùng kèm khi ăn thịt bò. Với câu
thứ ba, từ này dường như có nghĩa là một thứ khiến ta có thể say, vân vân... Và khi tổng hợp lại,
chúng ta có thể đoán rất chính xác rằng “bardiwac” là một loại rượu đỏ được làm từ nho.
Tất nhiên, vì chúng ta có trí tuệ nên có thể dễ dàng đoán được nghĩa của một từ lạ thông qua ngữ
cảnh. Còn đối với máy tính thì sao? Làm cách nào chúng ta có thể nói với nó rằng hãy dùng ngữ
cảnh để học nghĩa của từ? Trong hai mục tiếp theo sau, hai phương pháp thông dụng là Đếm và
Đoán sẽ được trình bày.

Có thể dịnh là “Ngữ nghĩa có tính phân bố”.



![Hình 3.1: Xây dựng véc-tơ nghĩa của từ bathtub bằng phương pháp đếm](/public/epsilon/so-04/figures/fig03-1.svg)

*Hình 3.1: Xây dựng véc-tơ nghĩa của từ “bathtub” bằng phương pháp đếm (hình lấy từ [3]).*

## 3. Phương pháp 1: Đếm
Trước tiên, chúng ta cần phải làm rõ khái niệm “ngữ cảnh” cho máy tính hiểu. Nôm na mà nói,
ngữ cảnh là tất cả những gì xuất hiện xung quanh đối tượng cần quan tâm. Ở đây, chúng ta sẽ
giới hạn “ngữ cảnh” là tập hợp những từ nằm trong cùng một câu với đối tượng, hoặc là những
từ nằm trước đối tượng và nằm sau đối tượng không quá $$k$$ vị trí.
Gọi $$\mathcal{V}$$ là tập từ vựng. Cách đơn giản, và cũng rất cổ điển, là thống kê các từ $$u \in \mathcal{V}$$ xuất hiện kèm theo từ $$w \in \mathcal{V}$$ mà ta quan tâm. Điều này tương đương với việc ước lượng phân bố xác suất
có điệu kiện P .U D ujW D w/ thể hiện khả năng từ $$u$$ thuộc ngữ cảnh của từ $$w$$. Để làm được
như vậy, với mỗi từ $$u$$, ta đếm xem $$u$$ xuất hiện bao nhiêu lần kèm theo từ $$w$$ (vì thế phương pháp
này có tên gọi là co-occurrence count[^3]). Ví dụ minh họa được cho trong Hình 3.1. Có ba bước
để biểu diễn nghĩa của từ w bằng véc-to. Trước hết, chúng ta thu thập các câu có chứa từ $$w$$. Sau
đó, với mỗi từ $$u$$ ta đếm xem nó thuộc về ngữ cảnh của từ $$w$$ bao nhiêu lần. Và cuối cùng, chúng
ta trích ra véc-tơ cho từ $$w$$. Ước lượng xác suất trở nên đơn giản là
P .U D ujW D w/ D

số lần u thuộc về ngữ cảnh của w
số lần w xuất hiện trong toàn bộ dữ liệu

(3.1)

Tuy nhiên, để thu được các véc-tơ tốt, có nhiều điều chúng ta cần phải xem xét. Thứ nhất, $$u$$ nên là những từ như thế nào. Rõ ràng là những từ chức năng (functional words) (như “a”, “an”,
“the”, “how”, “whom”) (trong tiếng Việt thì có “ai”, “rằng”, “thì”, “là”, “mà”) có tần suất xuất

Có thể dịch là “đếm từ đồng xuất hiện”


hiện rất cao nhưng lại mang thông tin cú pháp hơn là ngữ nghĩa. Vì thế, $$u$$ không nên là một trong những từ đó.
Kế tiếp, với cách đếm này, chúng ta xem các từ $$u$$ có vai trò bình đẳng. Thực tế thì ngược lại
vì có những từ mặc dù xuất hiện rất ít nhưng mang thông tin rất quan trọng (ví dụ như động
từ thường quan trọng hơn trợ động từ). Để khắc phục điểm này, thông thường người ta áp dụng
thêm một bước nữa gọi là đánh trọng số (weighting scheme). Một trong những cách đánh trọng
số phổ biến là Pointwise mutual information
PMI.u; w/ D

P .U D ujW D w/
P .V D u/

(3.2)

trong đó $$P(V = u)$$ là xác suất xuất hiện của từ $$u$$ trong toàn bộ dữ liệu. Nói nôm na là các từ hiếm $$u$$ nên được tăng trọng số lên. Điều này khá là hợp lý bởi vì một từ với tần suất xuất hiện
thấp có khả năng gây nhiễu cực thấp. Vì thế khả năng nó mang thông tin để mô tả từ cần quan
tâm là lớn.
Thực tế là các véc-tơ thu được có số chiều lớn (2000 hoặc hơn) và thưa (vì chúng ta mong muốn
dùng những từ hiếm $$u$$ để tăng thêm thông tin ngữ nghĩa). Vì vậy, một phương pháp giảm số
chiều (tương tự như PCA) sẽ được áp dụng sau cuối.

## 4. Phương pháp 2: Đoán
Ý tưởng của phương pháp Đoán thật ra rất giống như chúng ta trả lời câu hỏi chọn từ điền vào
chỗ trống trong các bài thi TOEFL hay IELTS:
______ is the study of numbers, equations, functions, and geometric shapes and
their relationships.
a. physics
b. mathematics
c. geography
d. theology
Nếu chúng ta đạt kết quả tốt trong bài kiểm tra thế này (tức là tỉ lệ phần trăm đúng cao hơn rất
nhiều so với chọn ngẫu nhiên 25%), người kiểm tra sẽ cho rằng chúng ta hiểu được nghĩa của cả
những từ cần được chọn lẫn những từ có mặt trong ngữ cảnh. Tương tự, với phương pháp Đoán,
nếu các véc-tơ của các từ có thể giúp chúng ta làm tốt các câu hỏi như trên, các véc-tơ này được
cho là thể hiện được nghĩa của các từ mà chúng biểu diễn.
Bây giờ chúng ta giả sử rằng mỗi từ $$v \in \mathcal{V}$$ được biểu diễn bởi một véc-tơ $$d$$-chiều $$\mathbf{v}$$, và chúng
ta có một cách nào đó để tính xác suất P .W D wjU D .u1 ; u2 ; :::; ul // thể hiện khả năng từ w
xuất hiện trong ngữ cảnh .u1 ; u2 ; :::; ul /. Điều chúng ta cần làm là đi tìm véc-tơ $$\mathbf{v}$$ cho mỗi từ $$v$$ sao cho xác suất ở trên là cao nhất với mọi từ $$w$$ và ngữ cảnh của nó $$(u_1, u_2, \dots, u_l)$$.
Có nhiều phương pháp được đề xuất để tính P .W jU/, ở đây, phương pháp của [2][^4] sẽ được trình
bày. Trước tiên, chúng ta kết hợp véc-tơ của các từ u1 ; :::; ul thuộc ngữ cảnh vào một véc-tơ x
như sau:
x D tanh.b C V1 u1 C ::: C Vl ul /
(4.1)

Phương pháp này liên quan tới mạng nơ-ron nhân tạo. Để tránh phải giới thiệu thêm khái niệm mới, chỉ có
dạng công thức toán được trình bày.


trong đó mỗi $$\mathbf{V}_i$$ là một ma-trận $$n \times d$$ và $$\mathbf{b}$$ là một véc-tơ $$n$$-chiều; hàm hyperbolic $$\tanh$$ được áp dụng cho mỗi phần tử của véc-tơ đối số
0 1
$$\tanh\begin{pmatrix} y_1 \\ y_2 \\ \dots \\ y_n \end{pmatrix} = \begin{pmatrix} \tanh(y_1) \\ \tanh(y_2) \\ \dots \\ \tanh(y_n) \end{pmatrix} \qquad (4.2)$$

