---
layout: epsilon_article
issue_slug: "so-24"
slug: "02-dinh-ly-bat-toan-cua-godel"
section: "Chuyên đề Toán học"
title: "Định lý bất toàn của Gödel"
author: "Nguyễn Lê Anh"
pages: "4–30"
year: 2023
lang: vi
permalink: /epsilon/so-24/dinh-ly-bat-toan-cua-godel/
---

*Nguyễn Lê Anh*

**Giới thiệu.** Để tìm được chứng minh định lý bất toàn của Gödel, độc giả ngày nay có thể tìm trong tích tắc với Google, nhưng để hiểu được chứng minh này, thật sự là một thử thách không hề đơn giản. Và để hiểu một cách sâu sắc định lý này, có lẽ phần lớn chúng ta sẽ bỏ cuộc!

Như Isaac Newton đã từng nói: *"Nếu tôi nhìn thấy được xa hơn bởi vì tôi đứng trên vai những người khổng lồ"*, thì để đi xa hơn, hiểu được những định lý phức tạp như định lý bất toàn của Gödel, chúng ta có những người hùng thầm lặng đã bỏ công nghiên cứu và giảng lại cho chúng ta: tác giả Nguyễn Lê Anh.

Trong số Epsilon 24 này, chúng tôi trân trọng gửi đến độc giả bài viết về định lý bất toàn của Gödel. Và hơn thế nữa, đây không phải chỉ là một bài viết về chứng minh định lý, mà còn là một bài giảng về thế nào là chứng minh toán học, chứng minh vật lý và chứng minh khoa học.

Còn gì tuyệt vời hơn để đọc cho những ngày Giáng sinh và năm mới?

***

Trước khi bắt đầu, chúng ta cần phải giải thích thế nào là một chứng minh toán học, thế nào là một chứng minh vật lý, thế nào là một chứng minh khoa học. Các chứng minh trên thực tế là quá trình thuyết phục, và với mỗi lĩnh vực khác nhau quá trình thuyết phục này có khác nhau.

Chúng ta sống trong xã hội, điều này hàm ý cuộc sống của mỗi người là phụ thuộc vào sự phát triển của tổng thể xã hội. Xã hội tự vận hành theo các quy luật, trong đó trí thông minh xã hội đóng vai trò quyết định. Trí thông minh xã hội được hiểu là các lập luận và suy diễn mà phải được cả xã hội công nhận là đúng, và dựa trên những cái đúng đó mà đưa ra kết luận cũng như việc phải làm và mục tiêu phải đạt được. Nguyên lý tư duy của Xã Hội bắt đầu từ các chứng cứ được cả xã hội công nhận, tức chứng cứ khách quan. Tiếp theo là các lập luận được cả xã hội cho là đúng, và kết quả suy diễn ra phải được kiểm nghiệm là đúng. Vật chất được hiểu là sự tồn tại và tự vận động, mà không phụ thuộc vào ý thức (tức ý muốn của cá nhân!). Vì thế mà nó được đồng nhất với đặc tính khách quan của thế giới. Tư duy xã hội được hiểu là phép duy vật biện chứng. Duy vật là hàm ý khách quan, và biện chứng là suy diễn được công nhận là đúng.

Duy vật biện chứng là khung tư duy cho mọi thứ tư duy khách quan, tức là tư duy khoa học. Khoa học là từ được dùng để nói về quá trình nhận biết về các thứ có thật trong tự nhiên. Lấy ví dụ như chúng ta nhìn trời thấy trên trời có mây xám hạ thấp và gió lạnh thì sẽ đưa ra kết luận là sẽ có mưa. Như vậy "mây xám hạ thấp + gió lạnh $$\to$$ có mưa" là quy tắc được dùng để dự đoán mưa. Mỗi bước suy diễn khoa học sử dụng một quy tắc mà được mọi người công nhận là đúng. Việc mọi người công nhận là đúng thì cũng chưa hẳn là đã đúng tuyệt đối, vì thế kết luận cuối cùng phải được kiểm nghiệm lại.

Nhiều người không nhận ra là những gì mà xã hội đồng thuận đều có tính khách quan khoa học của nó. Lấy ví dụ như biểu hiện vui thì miệng vểnh lên mà biểu hiện buồn là miệng quặp xuống.

![Biểu hiện cảm xúc như một dạng tiên đề văn hóa](/public/epsilon/so-24/figures/fig02-1.svg)

Đây là một dạng *"tiên đề"* và tập hợp tất cả các tiên đề như vậy làm thành văn hóa. Như vậy văn hóa là các nguyên lý tư duy, tức hệ các tiên đề, đã có sẵn trong mỗi thành viên. Đối với những người có cùng văn hóa, họ sẽ có cùng cảm xúc sinh ra khi nhận một lượng tin. Như thế các nhà văn hay họa sĩ, nhạc sĩ,... cần phải hiểu được cấu trúc văn hóa để tạo ra hiệu ứng khi sáng tác.

Tất cả các tác phẩm nghệ thuật như hội họa, điêu khắc, vũ kịch, thơ ca, văn học,... đều tác động vào con người nhằm thay đổi trạng thái tâm sinh lý. Quá trình thay đổi trạng thái tâm sinh lý này được thực hiện qua nhiều bước, mỗi bước là từ một "tiên đề" nào đó. Các bước này liên kết với nhau cũng như việc chúng ta chứng minh một định lý toán học mà sử dụng các lập luận từ tiên đề. Không phải mọi liên kết lập luận đều là chứng minh đúng cho một định lý, cũng như thế không phải mọi bài viết đều có giá trị văn học, không phải mọi tổ hợp âm thanh có giá trị âm nhạc... Chúng ta sẽ còn quay lại vấn đề về phạm trù tư duy, cấu trúc, và tính nội dung trong các tác phẩm của văn học, nghệ thuật, hội họa, điêu khắc, âm nhạc,...

Tư duy toán học thì không phải là tư duy khoa học. Điều này có thể hơi khó hiểu với các bạn học sinh phổ thông, tuy nhiên nếu các bạn tĩnh tâm mà tự vấn thì sẽ thấy.

Ví dụ như trước câu nói *"Cho tam giác $$ABC$$ ..."* là trên thực tế không cho cái gì, bởi không rõ các đỉnh của tam giác $$ABC$$ ở đâu trong số các địa danh Hà Nội, Hải Phòng, hay Nghệ An,...

Chuyện kể rằng: Có một người bán thịt lợn đến tòa kiện một nhà toán học vì ông ta sử dụng định lý 3 đường trung tuyến của một tam giác nhưng chúng lại không cắt nhau tại một điểm. Tòa hỏi:

– Nhà toán học, ngươi bị quy tội lừa đảo vì thực tế cho thấy kết luận sai.

– Thưa tòa cho tôi được hỏi cái tam giác của ông bán thịt lợn ở đâu?

– Tôi lấy đỉnh của nó là các gốc chuối. – Người bán thịt lợn trả lời.

– Thưa tòa, tòa cho giở lại định nghĩa điểm hình học mà tôi coi là đỉnh của tam giác.

Tòa đọc to: *"Điểm là một thứ không có chiều dài không có chiều rộng"* (sách giáo khoa do Bộ Giáo dục biên soạn).

– Vậy xin hỏi cái gốc chuối của ông bán thịt lợn có phải là điểm không? – Nhà toán học hỏi.

– Nếu không có chiều dài không có chiều rộng thì xác định thế nào được một điểm? – Ông bán thịt lợn nói.

– Vâng thưa ông bán thịt lợn. Việc làm toán là của tôi, việc áp dụng và được cái gì là của ông. Ông có dám khẳng định gốc chuối của ông là một điểm thì hẵng kiện tôi sai vì thí nghiệm của ông. Ông hãy tự chịu trách nhiệm về các yếu tố đầu vào thì tôi sẽ chịu trách nhiệm về các khẳng định đầu ra.

– Vậy toán học chẳng là gì cả.

– Vâng sức mạnh của nó là ở chỗ ấy, một phương trình có thể được dùng để tính dòng chảy của một cống nước ngầm, và cũng có thể dùng để tính thời gian của vụ nổ Big Bang. Khi đã trở thành toán học người ta có thiên hướng tách nó ra khỏi mọi thứ đời thường, khi ấy nó mang tính phổ quát.

Trong hình học người ta nói tới điểm và đường trên mặt phẳng, và không hề giải thích cái điểm ấy là gì. Chúng được gọi là khái niệm. Giữa điểm và đường thì có "quan hệ". Ví dụ như cứ qua 2 điểm không trùng nhau chúng ta có và chỉ có thể kẻ được một đường thẳng đi qua hai điểm ấy. Cũng thế, "từ một điểm ngoài đường thẳng ta chỉ có thể kẻ được duy nhất một đường thẳng song song (không cắt) đường thẳng đã cho". Những "quan hệ" này được gọi là tiên đề. Chúng là những mệnh đề, tức các khẳng định về mối quan hệ giữa các khái niệm, được chấp thuận là đúng đầu tiên.

Khác với các khẳng định trong thực tế, tức khẳng định khoa học, mỗi khẳng định (còn gọi là mệnh đề) toán học chỉ có thể hoặc là đúng hoặc là sai. Từ các khái niệm và tiên đề này người ta chứng minh được các định lý, tức khẳng định được một mệnh đề là đúng hoặc là sai. Người ta sử dụng toán học để mô phỏng lại thực tế, chứ toán học không có liên quan trực tiếp gì tới thực tế cuộc sống. Học toán và làm các bài tập về toán không thật sự khó, mà sử dụng toán học để kiếm sống mới là khó. Đây là một nghệ thuật mà không phải ai cũng có được.

Đặc điểm quan trọng nhất của toán học là tính đúng sai phân tách. Một mệnh đề thì chỉ có thể hoặc là đúng hoặc là sai. Định lý Gödel khẳng định trong một hệ tiên đề không tự mâu thuẫn thì có những mệnh đề không thể chứng minh được là đúng hay là sai. Định lý Gödel cho thấy triết lý toán học hóa triệt để là không thể. Tuy nhiên cũng không phải vì thế mà người ta cần phải lưu tâm tới giới hạn của toán học. Nếu có một cái gì đó không thể chứng minh được mà có xảy ra thì chúng ta công nhận một trong hai khả năng của nó làm tiên đề. Chúng ta sẽ có hai lý thuyết toán học mới. Và định lý Gödel lại khẳng định trong các hệ tiên đề mới ấy vẫn có những mệnh đề không thể chứng minh được là đúng hay là sai. Rồi chúng ta lại công nhận thêm tiên đề và có thêm các lý thuyết mới. Cứ như thế nền văn minh của loài người phát triển. Hơn thế định lý Gödel không hàm ý nền văn minh loài người bị giới hạn, bởi tư duy toán học chỉ là một phần của tư duy nói chung, và là phần tư duy không liên quan trực tiếp đến thế giới thực quanh chúng ta.

Tiếp theo chúng ta tìm cách nêu ra chứng minh của định lý này. Chứng minh Gödel có thể đọc được ở bài báo: `https://web.yonsei.ac.kr/bkim/goedel.pdf`.

Để cho dễ hiểu chúng ta bắt đầu từ một vấn đề tương tự về bản chất. Chúng ta xét các tập con của một tập hợp.

Lấy ví dụ như tập có 3 phần tử là $$\{1, 2, 3\}$$ có 8 tập con như sau:

$$\{\} \quad \{1\} \quad \{2\} \quad \{3\} \quad \{1, 2\} \quad \{1, 3\} \quad \{2, 3\} \quad \{1, 2, 3\}.$$

Chúng ta có thể ký hiệu và đánh số các tập con này:

$$A_0 = \{\}, \quad A_1 = \{1\}, \quad A_2 = \{2\}, \quad A_3 = \{3\},$$

$$A_5 = \{1, 2\}, \quad A_6 = \{1, 3\}, \quad A_7 = \{2, 3\}, \quad A_8 = \{1, 2, 3\}.$$

Bây giờ xét tập các số tự nhiên $$\{1, 2, 3, \dots\}$$. Tập các số tự nhiên là vô hạn, vậy số lượng tập con cũng vô hạn. Câu hỏi đặt ra là có thể ký hiệu và *"Liệt kê tất cả các tập con của số tự nhiên, kiểu như $$B_1, B_2, B_3, \dots$$ mà tập con nào của số tự nhiên cũng đều được tìm thấy ở trong liệt kê này hay không?"*

Sự việc hoàn toàn không đơn giản. Trước hết chúng ta nhận xét thế này. Lấy ví dụ như $$B_3$$ là tập con chứa những số tự nhiên nào đó. Rất có thể số $$3$$ là thuộc tập con $$B_3$$ và cũng có thể là không thuộc $$B_3$$. Chúng ta xét $$C$$ là tập tất cả các số tự nhiên không thuộc tập con mà nó là chỉ số:

$$C = \{m \mid m \notin B_m\}.$$

Do $$B_1, B_2, B_3, \dots$$ là liệt kê của tất cả các tập con thì $$C$$ phải đứng trong đội ngũ, tức là $$C = B_k$$ nào đó. Bây giờ là lúc chúng ta tự hỏi liệu $$k$$ có thuộc tập $$C$$ hay không?

Nếu $$k \in C$$ thì $$k \in B_k$$ vì $$C = B_k$$. Tuy nhiên do tập $$C = \{m \mid m \notin B_m\}$$ nên $$k \notin B_k$$. Chúng ta nhận thấy cùng lúc $$k \in B_k$$ và $$k \notin B_k$$, điều mâu thuẫn này là không thể. Vậy thì chúng ta đã phạm sai lầm. Sai lầm ở chỗ nào?

Phân tích kỹ chứng minh trên chúng ta nhận thấy sai lầm bắt đầu từ việc chúng ta cho rằng có thể đánh số và liệt kê tất cả các tập con của tập số tự nhiên. Vậy là *"chúng ta không thể đếm được hết tất cả các tập con của tập các số tự nhiên!"*.

Trên thực tế có nhiều thứ vô hạn tới mức *"không thể đếm được"*. Lấy ví dụ như các số thực nằm trong đoạn từ $$0$$ tới $$1$$ cũng không thể đếm được.

Nếu chúng ta có thể đếm hết được các số thực trong đoạn từ $$0$$ tới $$1$$, vậy thì chúng ta ký hiệu chúng là $$x_1, x_2, x_3, \dots$$, tức liệt kê tất cả các số thực theo thứ tự đếm.

![Phương pháp đường chéo Cantor chứng minh tập số thực không đếm được](/public/epsilon/so-24/figures/fig02-2.svg)

Chúng ta xây dựng một số, số *"đường chéo"*, mà chữ số ở vị trí thứ $$n$$ thì khác với chữ số ở vị trí $$n$$ của $$x_n$$. Như ở hình trên nó là số $$y = 0{,}2578\dots$$ Số $$y$$ này cứ dài ra nhưng vẫn nằm trong đoạn từ $$0$$ tới $$1$$. Vậy thì nó phải được liệt kê trong dãy $$x_1, x_2, x_3, \dots$$ Giả sử $$y = x_k$$. Nhưng do cách chúng ta xây dựng số $$y$$ thì chữ số ở vị trí thứ $$k$$ của nó phải khác với chữ số ở vị trí thứ $$k$$ của $$x_k$$. Vậy thì không thể có chuyện $$y = x_k$$. Đây là mâu thuẫn. Mâu thuẫn này xuất hiện là bởi chúng ta cho rằng có thể đếm được hết tất cả các số thực trong đoạn từ $$0$$ tới $$1$$.

Số $$y$$ được xây dựng ra với tính chất *"tôi không phải là số"*. Mà nếu muốn tôi là số thì phải công nhận thêm một điều. Đây là lập luận của Georg Cantor về sự tồn tại của khái niệm vô hạn không đếm được mà ông đã tìm ra vào năm 1874.

***

Chúng ta quay lại với định lý Bất Toàn của Gödel. Gödel cho rằng đang có một loài người và có khả năng được gọi là tư duy. Ông ta nhận thấy loài người sử dụng các ngón tay để đếm. Nếu có ai đó giơ 2 ngón tay thì tức là anh ta vừa nhìn thấy 2 con bò. Nếu có thêm một con bò nữa thì sẽ giơ thêm 1 ngón nữa, vậy là có 3 ngón tay. Cứ thế con người biết cách biểu thị số lượng của mọi vật qua các ngón tay. Việc bỏ qua sự khác biệt của sự vật mà chỉ chú ý tới số các ngón tay là khái niệm về con số.

Mọi số lượng được hình dung qua các con số, và các con số thì cứ số sau thì hơn số trước nó $$1$$. Loài người sử dụng một khái niệm là con số, không phân biệt khi nói về số lượng bò hay số lượng giáo sư tiến sĩ.

Gödel nhận thấy khi con người cần kiểm tra xem có phải số $$5$$ là lớn hơn $$3$$ hay không, họ phải giơ ra cho đủ 5 ngón tay, và 3 ngón tay. Lấy ví dụ trên một bàn tay thì 5 ngón là cả bàn tay, và 3 ngón thì phải thêm 2 ngón nữa mới đủ cả bàn tay. Do phải thêm 2 ngón tay nữa nên họ nhận ra là $$5$$ thì lớn hơn $$3$$. Điều này thật bất tiện! Chúng ta sẽ nhanh chóng nhận thấy loài người giải quyết sự bất tiện này thông qua khái niệm biến.

Gödel đề nghị loài người công nhận số *"$$x + 1$$"* thì lớn hơn *"$$x$$"*. Cái này rất tiện vì loài người không cần phải thò tay ra mỗi khi cần kiểm tra xem, ví dụ $$3$$ có lớn hơn $$2$$ hay không. Hơn thế sự công nhận *"$$x + 1$$"* thì lớn hơn *"$$x$$"* là hàm ý cho mọi số *"$$x$$"*, điều này mang lại sự thích thú cho loài người vì cái giống người không còn cần phải thò tay ra liên tục để mỗi khi khẳng định, ví dụ như $$7 > 6$$. Mà nói cho đúng loài người cũng chả thể thò thụt mãi được bởi khẳng định *"$$x + 1 > x$$"* là hàm ý cho mọi số *"$$x$$"*. Sự công nhận này được gọi là tiên đề. Trong cái tiên đề *"$$x + 1 > x$$"* thì $$x$$ không còn là một con số cụ thể nữa mà có thể là bất luận một con số nào. Cái này được gọi là biến. Biến thì là con số nhưng chưa rõ giá trị. Vì $$x$$ chưa rõ giá trị nên chả thể dùng ngón tay mà biểu diễn thò với thụt. Vậy mọi khẳng định có chứa $$x$$ đều phải sử dụng biện pháp suy diễn dựa trên tiên đề. Lấy ví dụ như *"$$x + 2$$ lớn hơn $$x + 1$$"* và *"$$x + 1$$ lớn hơn $$x$$"* nên *"$$x + 2$$"* thì lớn hơn *"$$x$$"*. Vậy là từ niềm tin *"$$x + 1$$ thì lớn hơn $$x$$"* mà Gödel dạy cho loài người sử dụng suy diễn để nhận ra là *"$$x + 2$$ cũng lớn hơn $$x$$"*.

Trên thực tế chúng ta dùng nhiều tiên đề. Ví dụ như cộng thêm cùng một số vào hai vế của một đẳng thức thì chúng ta vẫn có đẳng thức, nhân cùng một số khác $$0$$ vào cả hai vế của một đẳng thức thì chúng ta cũng có đẳng thức. Hóa ra ở phổ thông chúng ta được học để biết suy diễn, tức không cần phải thò ra thụt vào.

Lấy ví dụ như việc tìm nghiệm của phương trình

$$ax + b = 0. \qquad (1)$$

Cộng cả hai vế với $$-b$$ ta có

$$ax = -b.$$

- Trường hợp $$a \neq 0$$: Nhân cả hai vế với $$\frac{1}{a}$$ ta có nghiệm của phương trình $$(1)$$ như sau:

$$x = -\frac{b}{a}.$$

- Trường hợp $$a = 0$$ và $$b = 0$$: Bất luận giá trị nào của $$x$$ cũng là nghiệm của phương trình $$(1)$$.
- Trường hợp $$a = 0$$ và $$b \neq 0$$: Không có một giá trị nào cho $$x$$ để nó là nghiệm của phương trình $$(1)$$.

Quá trình lập luận trên có thể được mô tả thông qua sơ đồ khối như sau.

![Sơ đồ khối giải phương trình ax + b = 0](/public/epsilon/so-24/figures/fig02-3.svg)

Như vậy, việc giải phương trình là tiến hành biến đổi từng bước từ trên xuống dưới. Cứ mỗi lần biến đổi là một lần khẳng định cho tất cả các giá trị của "$$a, b$$", tức cho biến "$$a, b$$". Không thể có chuyện thò với thụt, bởi ở đây "$$a, b$$" là đại diện cho "tất cả mọi số sẽ thay vào vị trí của chúng".

Vậy chúng ta kết luận như sau: Do suy diễn là một quá trình thực hiện cùng một lúc với mọi giá trị số, vì thế mà suy diễn phải đi từ các tiên đề, với các biến chứ không phải các con số cụ thể. Đó là một sơ đồ khối mà mỗi bước biến đổi là sử dụng tiên đề nào đó. Chúng ta hiểu việc chứng minh một mệnh đề cũng là sơ đồ khối như vậy. Sức mạnh của suy diễn là như vậy: *"làm một lần cho mọi trường hợp, cho mọi thời gian"*.

Trong câu truyện *"Người bán thịt lợn đến tòa kiện một nhà toán học"* thì nhà toán học thực hiện suy diễn dựa trên khái niệm điểm và đường thẳng. Ở trong đầu nhà toán học thì điểm và đường là các biến, nhưng không phải là biến số. Nhà toán học sử dụng hệ tiên đề Euclit để thực hiện suy diễn.

Việc chứng minh *"Trong một tam giác, các đường trung tuyến cắt nhau tại một điểm"* cũng được thực hiện qua các bước giống như việc khẳng định phương trình $$ax^2 + bx + c = 0$$ có nghiệm

$$x_1 = \frac{-b + \sqrt{b^2 - 4ac}}{2a}, \quad x_2 = \frac{-b - \sqrt{b^2 - 4ac}}{2a}.$$

Sự khác nhau chỉ là việc sử dụng các hệ tiên đề khác nhau.

Đối với trẻ nhỏ, công cụ để tự rèn luyện khả năng tưởng tượng và tư duy chính là các trò chơi xếp hình. Mỗi hình khối là một bước trong việc hình thành ra ý định của trẻ. Trong chứng minh toán học, mỗi hình khối có thể được hiểu như một tiên đề suy diễn. Như thế chúng ta cũng cần phải để công sức tạo ra bộ công cụ xếp hình đáp ứng với nhu cầu dạy trẻ tư duy.

Thông thường thì trẻ được xem ảnh và tìm cách ghép các khối cơ bản để có được hình cần có. Trường hợp trẻ ghép được xong và kết quả đúng như ảnh thì cô giáo sẽ cho nhận xét là *"đúng"*. Nếu hình ghép không phải thì cô giáo sẽ cho nhận xét là *"sai"*.

Tương ứng với bên toán học thì chúng ta được đọc đề bài và cần phải đưa ra lời giải. Bộ xếp hình của trẻ có một số nào đó chủng loại mảnh ghép, điều này cũng tương tự như các nhà toán học có một số nào đó tiên đề. Nếu hình cần ghép mà phức tạp thì trẻ phải dùng nhiều chủng loại mảnh ghép và mỗi chủng loại thì dùng nhiều mảnh. Trẻ có thể tường thuật lại cho chúng ta quá trình chúng ghép, kiểu như miếng màu xanh phải nối về bên trái, miếng màu đỏ phải gắn vào giữa... Việc gắn kết này mang tính domino, tức các mảnh phải ghép theo một trình tự nhất định. Cái này cũng tương tự như thuyết minh cái sơ đồ khối ở trên khi giải phương trình $$ax + b = 0$$. Những thuyết minh như vậy được gọi là thuật toán. Thuật toán được lập trình hóa để cho máy tính thực hiện.

Loại bỏ tất cả các từ không cần thiết thì độ dài của thuyết minh có thể được dùng như tiêu chuẩn nói lên độ phức tạp của thuật toán. Người ta dùng nó để xếp thứ tự tất cả các *"sơ đồ khối"* được tạo ra từ thuật toán.

Hàm số biến nguyên $$f(x)$$ mà giá trị tại mỗi $$x$$ được lập trình ra từ sơ đồ khối có hữu hạn phần tử, được gọi là thuật toán hóa được hay khả tính.

**Định nghĩa.** Hàm biến số nguyên $$f(x)$$ với giá trị là $$0$$ hoặc $$1$$ được gọi là *khả tính* nếu có một chương trình máy tính có kích thước hữu hạn (ví dụ bằng Python) thực thi trên máy tính (ví dụ: MacBook Pro) để tính ra giá trị của $$f$$ mỗi khi cho giá trị $$x$$. Nghĩa là, với bất kỳ số nguyên dương $$x$$ nào, chương trình sẽ kết thúc trong thời gian hữu hạn và đưa ra giá trị $$f(x)$$ một cách chính xác.

Xét tập hợp tất cả các hàm khả tính với biến số nguyên $$x$$ cho ra kết quả là $$1$$ hoặc $$0$$. Các hàm này có thể được xếp thứ tự từ điển theo code của chúng. Chúng ta ký hiệu dãy tất cả các hàm khả tính ấy là $$f_1(x), f_2(x), f_3(x), \dots$$

$$
\begin{array}{c|cccccccccc}
 & 1 & 2 & 3 & 4 & 5 & \cdot & x & \cdot & i & \dots \\
\hline
f_1 & 1 & 1 & 0 & 0 & 0 & & f_1(x) & & & \\
f_2 & 0 & 0 & 1 & 0 & 0 & & f_2(x) & & & \\
f_3 & 1 & 1 & 0 & 0 & 1 & & f_3(x) & & & \\
f_4 & 0 & 0 & 1 & 1 & 0 & & f_4(x) & & & \\
f_5 & 0 & 1 & 0 & 0 & 0 & & f_5(x) & & & \\
\vdots & & & & & & \ddots & & \ddots & & \\
f_i & & & & & & & & & f_i(i) & \\
\vdots & & & & & & & & & & \ddots
\end{array}
$$

Xây dựng hàm $$g(x)$$ có giá trị là $$0$$ hoặc $$1$$, với $$x$$ là biến số nguyên, như sau:

- Nếu dãy các hàm khả tính mà hữu hạn $$f_1(x), f_2(x), f_3(x), \dots, f_k(x)$$, thì chúng ta lấy $$g(i) = 1 - f_i(i)$$ khi $$i \le k$$ và lấy $$g(i) = 1$$ khi $$i > k$$. Với định nghĩa này thì hàm $$g(x)$$ được sinh ra từ thuật toán với sơ đồ khối có hữu hạn phần tử; hay nói một cách khác giá trị $$g(x)$$ sẽ tính ra được trên máy tính trong khoảng thời gian hữu hạn. Như vậy $$g(x)$$ là hàm khả tính, tức nó phải nằm trong số các hàm $$f_1(x), f_2(x), f_3(x), \dots, f_k(x)$$. Từ đây suy ra sẽ phải có một chỉ số $$n \le k$$ mà

$$g(x) = f_n(x).$$

Từ định nghĩa hàm ta có $$g(x) = f_n(x)$$. Vậy

$$g(n) = 1 - f_n(n), \quad f_n(n) = 1 - f_n(n).$$

Do $$f_n(n)$$ chỉ có thể có giá trị là $$0$$ hoặc $$1$$ nên không thể có

$$f_n(n) = 1 - f_n(n).$$

Điều mâu thuẫn này cho thấy $$g(x)$$ không thể nằm trong dãy các hàm $$f_1(x), f_2(x), f_3(x), \dots, f_k(x)$$. Tức $$g(x)$$ không thể là hàm khả tính. Tuy nhiên theo định nghĩa hàm $$g(x)$$ thì nó là hàm được sinh ra theo thuật toán, tức sơ đồ khối. Điều mâu thuẫn cho thấy dãy các hàm khả tính là vô hạn.

- Do dãy các hàm thuật toán hóa được là vô hạn $$f_1(x), f_2(x), f_3(x), \dots$$ thì với mọi số nguyên $$i$$, chúng ta lấy $$g(i) = 1 - f_i(i)$$. Như thế $$g(i)$$ là hàm có giá trị là $$0$$ hoặc $$1$$ với biến số nguyên. Nếu hàm $$g(i)$$ là hàm khả tính, thì nó sẽ phải ở trong dãy $$f_1(x), f_2(x), f_3(x), \dots$$ Như vậy sẽ tồn tại một chỉ số $$n$$ mà $$g(x) = f_n(x)$$. Từ định nghĩa hàm này ta có $$g(n) = 1 - f_n(n)$$. Từ đây suy ra $$f_n(n) = 1 - f_n(n)$$. Do $$f_n(n)$$ chỉ có thể có giá trị là $$0$$ hoặc $$1$$ nên không thể có $$f_n(n) = 1 - f_n(n)$$. Điều mâu thuẫn này cho thấy $$g(x)$$ không nằm trong dãy các hàm $$f_1(x), f_2(x), f_3(x), \dots$$ tức $$g(x)$$ không khả tính.

Để chứng minh định lý Bất Toàn của Gödel chúng ta xét mệnh đề, ví dụ như "$$g(5) = 1$$" và "$$g(5) = 0$$". Do giá trị của $$g(5)$$ là $$0$$ hoặc $$1$$ cho nên một trong hai mệnh đề này là đúng và mệnh đề còn lại là sai. Giả sử hệ tiên đề có tính chất mọi mệnh đề đúng thì chứng minh được, tức nó thuật toán hóa được. Vậy thì hoặc là chúng ta có được chứng minh "$$g(5) = 1$$" là đúng, hoặc là có được chứng minh "$$g(5) = 0$$" là đúng.

Độ dài văn bản hữu hạn thì số lượng văn bản được sinh ra cũng hữu hạn. Nếu hoặc "$$g(5) = 1$$" là đúng, hoặc "$$g(5) = 0$$" là đúng, thì với độ dài văn bản tăng dần sẽ đến một lúc nào đó có một trong số các văn bản là chứng minh cho một trong hai mệnh đề trên. Quá trình tính giá trị của $$g(5)$$ dừng lại sau một khoảng thời gian hữu hạn. Như thế giá trị $$g(5)$$ là tính được từ thuật toán.

Có thể lập luận như trên cho mọi $$g(n)$$, và nó chứng tỏ mệnh đề *"Với mọi $$n$$ thì giá trị $$g(n)$$ là tính được"* là đúng. Vậy hàm $$g(n)$$ là khả tính. Điều này thì mâu thuẫn với chứng minh ở trên về việc $$g(x)$$ không khả tính. Vậy sẽ có mệnh đề dạng $$g(n) = 1$$ hay $$g(n) = 0$$, với $$n$$ nào đó, là không thể khẳng định được đúng hay sai.

Định lý Bất Toàn của Gödel đã được chứng minh. Bản chất của chứng minh là xây dựng hàm $$g(x)$$ có sẵn tính chất *"tôi không phải là hàm"* tức khác với tất cả các hàm có thể tính giá trị ra được.

Điều gì sẽ xảy ra nếu chúng ta công nhận việc tính được giá trị $$g(n)$$ làm tiên đề mới. Do có thêm tiên đề nên chuỗi $$f_1(x), f_2(x), f_3(x), \dots$$ các hàm tính được theo thuật toán có dạng mới $$f'_1(x), f'_2(x), f'_3(x), \dots$$ Tuy nhiên hàm có dạng $$1 - f'_n(n)$$ sẽ lại không thể tính được.

Định lý Bất Toàn của Gödel là phản bác nội dung bài toán số 2 trong số 23 bài toán mà David Hilbert nêu ra ở hội nghị toán học quốc tế Paris – năm 1900. Nội dung bài toán số 2 của David Hilbert là *"Chứng minh các tiên đề của số học là nhất quán"*, tức là không có một khẳng định nào lại vừa đúng và vừa sai. Do mọi lý thuyết toán học được xây dựng ra từ lý thuyết số học nên bài toán số 2 của Hilbert là nói về tính nhất quán của toàn bộ toán học. Tức là không thể có một khẳng định nào của toán học lại vừa đúng và vừa sai.

***

Cả hai chứng minh, chứng minh định lý Bất Toàn của Gödel và chứng minh tập các số thực là vô hạn không thể đếm được đều sử dụng thủ thuật xây dựng ra nghịch lý có cấu trúc tự quy chiếu *"tôi là kẻ nói dối"*.

Nghịch lý *"tôi là kẻ nói dối"* vô tình xuất hiện khi Epimenides trình bày quan điểm thần học của mình về đức chúa Zeus. Epimenides không tin đức chúa Zeus đã được sinh ra cũng như đã bị chết đi. Epimenides là triết gia và là nhà tiên tri tôn giáo. Ông là người ở Cretan thuộc Hy Lạp (sống vào khoảng năm 600 trước Công nguyên). Trong tác phẩm *Cretica*, ông viết rằng người Cretan đã dựng mộ cho thần Zeus, nhưng người Cretan luôn nói dối, là những kẻ lười biếng và độc ác; thần linh không hề chết mà sống và tồn tại mãi mãi.

Trong thánh ca gửi Zeus, Callimachus (nhà triết học sinh ra vào năm 310 trước Công nguyên, ở vùng Cyrene thuộc Ai Cập) cũng nhắc tới việc có hai vùng cùng nhận là nơi Zeus được sinh ra, một ở Ida và một ở Arcadia, nên ông kết luận người Crete luôn nói dối khi vừa nói nơi sinh của thần lại vừa dựng mộ cho thần, trong khi thần tồn tại mãi mãi.

Epimenides, cũng như với Callimachus, sử dụng cụm từ *"Tất cả người Cretan đều là kẻ nói dối"* chỉ để nhấn mạnh quan điểm của mình khi nói về sự bất tử của Zeus, mà không hề mỉa mai cho là tất cả người Crete đều nói dối thường xuyên. Xét dưới quan điểm logic toán học thì câu nói của Epimenides *"Tất cả người Cretan đều là kẻ nói dối"* tự tạo ra mâu thuẫn bởi bản thân Epimenides cũng là người Cretan. Đó có lẽ là nguyên nhân dẫn tới nghịch lý *"Tôi là kẻ nói dối"*.

Nghịch lý *"Tôi là kẻ nói dối"* có lẽ không được ai biết đến nếu không có các sự kiện sau: Vào thế kỷ thứ nhất sau Công nguyên, trong thư gửi cho đức cha Titus, Phaolô trích câu *"Tất cả người Cretan đều là kẻ nói dối"* của Epimenides với ý đồ cảnh báo Titus rằng: *"Người Crete không tin vào một chân lý duy nhất của Cơ đốc giáo, bởi vì người Crete luôn là những kẻ nói dối"*. Phaolô muốn Titus *"phải nghiêm khắc sửa dạy người Cretan, để họ có thể có đức tin đúng đắn thay vì chế áp người Do Thái"*. Vào đầu thế kỷ thứ 4, Thánh Augustine có nhắc tới câu trích *"Tất cả người Cretan đều là kẻ nói dối"* nhưng không đề cập đến ai là người đầu tiên đã nói ra. Vào năm 1740, trong tập hai của *"Dictionnaire Historique et Critique"*, Pierre Bayle đã xác định rõ ràng câu nói *"Tất cả người Cretan đều là kẻ nói dối"* là của Epimenides, tuy nhiên nó được đưa ra với dụng ý minh họa cho sự *"ngụy biện"* trong lập luận.

Như vậy, do ác ý của Phaolô mà câu nói *"Tất cả người Cretan đều là kẻ nói dối"* được người đời biết đến là của Epimenides. Epimenides *"tôi là kẻ nói dối"* trong việc chứng minh định lý Bất Toàn của Gödel nằm ở chỗ chúng ta dựng ra hàm $$g(x)$$ mà giá trị của nó không thể là của hàm.

***

Sau đây chúng ta trình bày một phương án khác về chứng minh định lý Bất Toàn.

Chúng ta tìm cách số hóa toàn bộ toán học, hiểu theo nghĩa là sẽ gán cho mỗi chứng minh toán học một con số, và lẽ dĩ nhiên mỗi mệnh đề một con số. Trước hết chúng ta đánh mã cho tất cả các chữ cái và ký hiệu toán học. Lấy ví dụ bảng mã như sau:

| Mã số | Ký hiệu | Ý nghĩa |
| :---: | :---: | :--- |
| 1 | $$\neg$$ | phủ định |
| 2 | $$\vee$$ | hoặc |
| 3 | $$\supset$$ | nếu... thì... |
| 4 | $$\exists$$ | tồn tại |
| 5 | $$=$$ | bằng |
| 6 | $$>$$ | lớn hơn |
| 7 | $$-$$ | trừ |
| 8 | $$($$ | dấu mở ngoặc |
| 9 | $$)$$ | dấu đóng ngoặc |
| 10 | $$/$$ | chia |
| 11 | $$+$$ | cộng |
| 12 | $$*$$ | nhân |
| 13 | $$x$$ | biến $$x$$ |
| 14 | $$y$$ | biến $$y$$ |
| 15 | $$z$$ | biến $$z$$ |
| 16 | $$0$$ | số 0 |
| 17 | $$1$$ | số 1 |
| 18 | $$2$$ | số 2 |
| 19 | $$3$$ | số 3 |
| 20 | $$4$$ | số 4 |
| 21 | $$5$$ | số 5 |
| 22 | $$\neq$$ | khác |
| 23 | $$n$$ | biến $$n$$ |
| 24 | $$\forall$$ | với mọi |

Đây là bảng gồm ký hiệu và mã số. Mã số chỉ dùng các số nguyên không có chữ số $$0$$. Các ký hiệu trong chứng minh được chuyển qua các mã số. Giữa hai mã số được cách nhau bởi số $$0$$. Chúng ta sử dụng hai số $$00$$ liên tiếp để ký hiệu kết thúc một công thức, tức một mệnh đề. Lấy ví dụ như công thức $$x + 3 = y$$ thì được ký mã là `140120210501500` (tùy theo quy ước bảng mã).

Không chỉ các mệnh đề mà cả một chứng minh cũng được chuyển về con số. Lấy ví dụ việc chứng minh $$x = 2$$ là nghiệm của hệ phương trình

$$\begin{cases} x + y = 3 \\ x - y = 1 \end{cases}$$

được thực hiện như sau:

$$\begin{aligned}
x + y &= 3 \\
x - y &= 1 \\
2x &= 4 \\
x &= \frac{4}{2} \\
x &= 2
\end{aligned}$$

và được chuyển về con số sau:

`14012015050210014070150501800190140502200140502201101900140501900`

Khi giải mã ngược số này ra các ký hiệu, ta sẽ thu được chứng minh nói trên. Như vậy con số `14012015050210014070150501800190140502200140502201101900140501900` là chứng minh đẳng thức `140501900` ($$x = 2$$) là nghiệm của hệ phương trình `14012015050210014070150501800` ($$\begin{cases} x + y = 3 \\ x - y = 1 \end{cases}$$).

Chúng ta có thể sử dụng bảng chữ cái lớn hơn để có thể số hóa được nhiều hơn. Việc sử dụng bảng mã như vậy được gọi là *"số hóa"* toán học. Kết quả của việc số hóa toán học là *"tất cả các chứng minh toán học được quy về những con số"*.

Theo cách số hóa như vậy thì *"Nếu số $$N$$ mà là chứng minh cho con số $$M$$, thì có nghĩa là công thức cuối cùng của $$N$$ là công thức $$M$$"*.

Chúng ta sử dụng ký hiệu $$\operatorname{End}(N)$$ để ký hiệu công thức cuối cùng của $$N$$. Như thế việc $$M$$ có chứng minh là $$N$$ được hiểu là $$M$$ chính là $$\operatorname{End}(N)$$, hay viết là $$M = \operatorname{End}(N)$$. Nếu như $$N$$ không phải là chứng minh của $$M$$ thì có nghĩa là $$\operatorname{End}(N)$$ không phải $$M$$. Chúng ta viết $$\operatorname{End}(N) \neq M$$.

Trong toán học có nhiều biểu thức có chứa biến tự do. Lấy ví dụ như trong biểu thức tổng $$n$$ số nguyên đầu tiên $$P(n) = 1 + 2 + 3 + \dots + n$$, thì $$n$$ là biến tự do của công thức $$P(n)$$. Chúng ta có thể thay biến tự do $$n$$ trong $$P(n)$$ bằng một giá trị cụ thể nào đó. Chúng ta có thể kiểm tra với vài số $$n = 1$$, hay $$n = 2$$, hay $$n = 3$$,... để nhận thấy $$P(n) = \frac{n(n+1)}{2}$$. Đây có thể là mệnh đề đúng nhưng nó cần phải được chứng minh. Chúng ta nói $$P(n) = \frac{n(n+1)}{2}$$ là mệnh đề có chứa biến tự do là số nguyên $$n$$.

Xét tất cả các mệnh đề $$x$$ mà không có bất kể một chứng minh nào cho nó là đúng. Biến $$x$$ được hình dung như số nguyên. Như vậy chúng ta có mệnh đề $$G(x)$$ với biến $$x$$: $$\forall y (\operatorname{End}(y) \neq x)$$.

Ký hiệu mã số của $$G(x)$$ là $$\alpha$$. Khi ấy

$$G(\alpha) = \forall z (\operatorname{End}(z) \neq \alpha).$$

Tính đúng của mệnh đề $$G(\alpha)$$ có nghĩa *"Không có bất cứ một chứng minh nào cho mệnh đề tương ứng với mã số $$\alpha$$ là đúng"*. Mã số $$\alpha$$ lại chính là mệnh đề $$G(x)$$, sự khác biệt về tên gọi biến là không ảnh hưởng. Chúng ta chứng minh không thể xác định được mệnh đề $$\forall z (\operatorname{End}(z) \neq \forall y (\operatorname{End}(y) \neq x))$$ là đúng hay sai.

Giả sử $$G(\alpha)$$ đúng, tức có một chứng minh $$\beta$$ cho nó là đúng:

$$\operatorname{End}(\beta) = \forall z (\operatorname{End}(z) \neq \alpha).$$

Do $$\forall z (\operatorname{End}(z) \neq \alpha)$$ nên thay $$\beta$$ vào $$z$$ ta có $$\operatorname{End}(\beta) \neq \alpha$$. Điều viết ở trên nghĩa là mệnh đề cuối cùng trong chứng minh $$\beta$$, tức $$\operatorname{End}(\beta)$$, không phải là mệnh đề có mã số là $$\alpha$$.

![Sơ đồ mâu thuẫn khi giả sử G(alpha) đúng](/public/epsilon/so-24/figures/fig02-4.svg)

Mệnh đề có mã số là $$\alpha$$ là $$\forall y (\operatorname{End}(y) \neq x)$$. Như thế $$\beta$$ không phải là chứng minh cho $$\forall y (\operatorname{End}(y) \neq x)$$. Do $$x$$ là biến nên $$\beta$$ không thể là chứng minh cho $$\forall y (\operatorname{End}(y) \neq \alpha)$$. Vậy $$\beta$$ không phải là một chứng minh cho $$G(\alpha)$$. Điều này thì mâu thuẫn với việc chúng ta vừa ký hiệu ở trên *"có một chứng minh $$\beta$$ cho $$G(\alpha)$$ là đúng"*. Như vậy $$G(\alpha)$$ là sai.

Giả sử $$G(\alpha)$$ sai, tức $$G(\alpha) = \forall y (\operatorname{End}(y) \neq \alpha)$$ là sai. Chúng ta suy nghĩ *"Nếu như lúc nào cũng có $$\operatorname{End}(y) \neq \alpha$$, tức là cho dù $$y$$ là thế nào cũng chẳng bao giờ có chuyện khẳng định $$\operatorname{End}(y) \neq \alpha$$ là sai"*. Như thế $$\forall y (\operatorname{End}(y) \neq \alpha)$$ sai là không thể xảy ra. Vậy $$G(\alpha)$$ mà sai thì cho thấy phải có một giá trị $$y$$ nào đó, ví dụ như $$\gamma$$, để $$\operatorname{End}(\gamma) = \alpha$$. Nói một cách rõ hơn thì $$\gamma$$ là chứng minh cho công thức có mã số $$\alpha$$ là đúng.

Công thức ấy là

$$G(x) = \forall y (\operatorname{End}(y) \neq x).$$

Như thế mọi chứng minh $$y$$ đều không thể chứng minh được công thức tương ứng với mã số $$x$$. Do $$x$$ là biến nên nó có thể là một con số nào, tức là mã số của bất kể mệnh đề nào. Như thế mọi mệnh đề đều không thể chứng minh được.

Từ đây suy ra không thể xác định được $$G(\alpha)$$ là đúng hay sai.

Chúng ta có thể tóm tắt lại: Mệnh đề $$\forall y (\operatorname{End}(y) \neq \forall z (\operatorname{End}(z) \neq x))$$ không là đúng và cũng không là sai.

Mệnh đề $$\forall y (\operatorname{End}(y) \neq \forall z (\operatorname{End}(z) \neq x))$$ tương tự như *"Có hay không một chương trình có hữu hạn dòng lệnh cho phép xác định đặc tính không bị chết (tức bị chạy không dừng) của tất cả các chương trình dựa trên bản mã lệnh của nó không?"*

***

Như đã nói ở phần đầu, chúng ta đưa ra chứng minh định lý Bất Toàn của Gödel với mục đích hiểu đặc tính Epimenides, tức nghịch lý trong lập luận. Đúng là trong mọi hệ tiên đề luôn có mệnh đề mà chúng ta không thể chứng minh được nó là đúng hay sai. Chúng ta cố gắng giải thích rõ hơn cơ chế xây dựng mệnh đề của Gödel.

Khi nói về khả năng lập luận của mỗi người trong chúng ta: cho dù là các bạn không phản ứng ra ngoài, nhưng các bạn vẫn luôn đánh giá về nội dung của các dòng thông tin mà các bạn nhận được. Chúng ta gọi đó là nhận thức. Nhận thức là phản ánh của thế giới bên ngoài. Nhận thức là yếu tố cần thiết để duy trì cuộc sống. Như thế sự tồn tại của mỗi con người được xác định thông qua nhận thức của anh ta.

Lẽ thường mệnh đề được tạo ra để đánh giá đúng sai. Chính vì thế mà nó được xây dựng dựa trên nội dung của thông tin về một sự vật nào đấy. Trong mệnh đề *"tôi là kẻ nói dối"* thì có hai yếu tố liên quan tới nhau. Yếu tố thứ nhất là nhận thức của người nói. Yếu tố thứ hai là thực tế khách quan. Sự kiện *"tôi là kẻ nói dối"* là hàm ý *"nhận thức bên trong của tôi không phản ánh đúng thế giới bên ngoài"*. Do không rõ ngầm định là nói dối ai và nói dối về vấn đề gì nên mệnh đề *"tôi là kẻ nói dối"* dẫn đến sự phá vỡ cấu trúc nhận thức luận về bản thân. Một khi khả năng tự bảo vệ không còn con người dễ bị cấy ghép các suy diễn để trở thành kẻ bị lệ thuộc. Đây là bản chất giáo lý của mọi tôn giáo.

Cũng giống như việc khi chúng ta xét một tập bao gồm tất cả các tập hợp. Tức hình dung tất cả mọi tập hợp đều là phần tử của một khái niệm mà chúng ta ký hiệu là $$A$$ nào đó. Nếu $$A$$ là tập hợp thì nó phải thuộc $$A$$. Vậy $$A$$ là *"phần tử của chính nó"*. Điều này dẫn đến sự khó hiểu. Vậy liệu chúng ta có mệnh đề dễ hiểu hơn về *"Tập hợp $$B$$ bao gồm tất cả các tập 'không phải là phần tử của chính nó' hay không?"* Nếu $$B$$ là phần tử của chính nó thì cái phần tử ấy, tức tập $$B$$, phải có tính chất *'không phải là phần tử của chính nó'*. Còn nếu $$B$$ *'không phải là phần tử của chính nó'* thì $$B$$ là phần tử của tập $$B$$. Chúng ta luôn đi tới điều tự mâu thuẫn. Như vậy việc sử dụng khái niệm về sự bao gồm một cách chung chung là không thể được.

Nguyên nhân sâu xa của tất cả các Epimenides nằm ở việc phân định ranh giới của các khái niệm và phạm vi áp dụng của mệnh đề. Đây là vấn đề phạm trù và phạm vi áp dụng của luật suy diễn được đề cập tới trong Đạo Đức Kinh của Lão Tử. Đạo Đức Kinh là học thuyết bàn về phương pháp luận. Chúng ta sẽ còn quay về vấn đề này.

Nghịch lý *"tập hợp của tất cả các tập hợp"* do Russell phát biểu vào năm 1901. Định lý bất toàn được Gödel chứng minh vào năm 1931. Vai trò của định lý Gödel trong toán học tất nhiên là ít hơn nghịch lý Russell. Vấn đề không quá nghiêm trọng như giới tinh hoa Việt mang ra dọa dẫm. Bản chất của nó chỉ là việc sử dụng khái niệm mệnh đề không rõ ràng. Tuy nhiên có rất nhiều tinh hoa Việt nhìn nhận định lý bất toàn của Gödel và nâng lên thành quan điểm cực đoan kiểu như:

- Liệu có thể có một *"Lý thuyết về mọi thứ"* của vật lý không?
- Robots có thể thông minh như con người không?
- Bản chất vật chất của tinh thần là gì?
- Máy móc có thể thay thế con người trong dịch thuật không?
- Vũ trụ trước Big Bang là gì?
- Tồn tại chăng một lý thuyết dự báo tương lai chính xác?

Cần phải nói ngay, bản thân chứng minh định lý bất toàn không liên quan gì tới các quan điểm này.

Những câu hỏi như *"Vũ trụ trước Big Bang là gì?"* chỉ là sự ngớ ngẩn nếu không hiểu được khái niệm Big Bang. Big Bang chỉ là một khái niệm, nó không phải là thực tế vật chất. Câu hỏi *"Tồn tại chăng một lý thuyết dự báo tương lai chính xác?"* cũng ngớ ngẩn như vậy bởi khái niệm chính xác là không có.

Trong câu hỏi *"Robots có thể thông minh như con người không?"*, thì khái niệm Robots và *"thông minh"* là chưa rõ. Do không có định nghĩa khái niệm *"thông minh"* nên việc trả lời câu hỏi này là rất khó. Không nên quan niệm Robots chỉ là một số lệnh máy tính hữu hạn nào đó. Bản thân Robots có khả năng truy cập CSDL, tức kho tri thức của con người. Hơn thế Robots cũng có thể nhận tư vấn từ con người.

Cũng rất khó trả lời câu hỏi *"Máy móc có thể thay thế con người trong dịch thuật không?"* bởi khái niệm *"Máy móc"* và *"con người"* không được định nghĩa. Nếu *"máy móc"* được hiểu là hệ thống có thể truy cập vào CSDL và sử dụng tri thức của con người, ít nhất là tần suất xuất hiện của các cụm từ, thì câu trả lời là có. Điều này được giải thích như sau. Bản thân ngôn ngữ chỉ là sự hướng dẫn mà không có nghĩa, bởi nghĩa được hình thành ở trong não người. Con người tạo ra nghĩa từ sự hướng dẫn của ngôn ngữ nhận được. Chúng ta không nhất thiết, và cũng không thể kể lại toàn bộ mọi chi tiết của một sự kiện đã xảy ra. Những gì người này kể có thể khác với người khác, nhưng nội dung thì chỉ có một. Như thế vẫn có một sự tự do trong việc ngôn ngữ hóa một sự kiện. Điều này giải thích vì sao máy có thể dịch được ngôn ngữ tự nhiên.

Chúng ta đi sâu một chút vào câu *Liệu có thể có một "Lý thuyết (vật lý) về mọi thứ" của vật lý không?*

Vật lý là một trong số các môn khoa học về thế giới vật chất. Nếu ai đấy có suy nghĩ *"Liệu có thể có một lý thuyết về mọi thứ của vật lý không?"* là đã ám chỉ tới việc hiểu như thế nào là khoa học và như thế nào là thế giới vật chất. Thế giới vật chất được hiểu là sự tồn tại khách quan. Còn khoa học được hiểu là các nhận thức thực tế khách quan. Nhận thức là sự mô phỏng lại thực tế khách quan dưới dạng các khái niệm. Như vậy nhận thức không thể đồng nhất với chủ thể. Do đó khoa học không bao giờ là tuyệt đối đúng để mà nói về *"Liệu có thể có một lý thuyết về mọi thứ của vật lý không?"*.

Nhiều bạn suy nghĩ tới những điều to lớn *"khái quát"* về vật lý nhưng lại quên mất *"không có chuyển động thì lấy đâu ra vật lý!"*. Từ những ngày đầu của nền văn minh, nhân loại đã vấp phải những câu hỏi hóc búa như *"chuyển động là gì"*. Chúng ta vẫn thường hình dung chuyển động là sự di chuyển từ vị trí $$A$$ sang vị trí $$B$$. Vậy xin hỏi *"Trước khi tới vị trí $$B$$ thì vật ở đâu?"* Phải chăng các bạn hình dung vật ở vị trí $$C$$ nào đấy ở giữa $$A$$ và $$B$$. Như thế các bạn lại phải đi trả lời tiếp câu hỏi *"Trước khi tới vị trí $$C$$ thì vật ở đâu?"*. Liệu chúng ta có thể tin là vật đã có lúc nào đó rời khỏi điểm $$A$$ hay chưa? Nếu sự thật vật đã rời khỏi $$A$$ thì nó tới cái điểm $$B'$$ mới ở chỗ nào? Và trước khi tới được cái điểm $$B'$$ ấy thì nó phải tới điểm $$C'$$ thế nào... cứ như vậy mà câu hỏi lặp lại. Cứ như vậy mà sinh ra sự vô hạn. Vậy là xuất hiện các câu hỏi, kiểu như:

- Sự vô hạn là có hay không?
- Có thật sự là vật đã ra khỏi điểm $$A$$ khi di chuyển tới $$B$$ hay không?

![Mô hình chuyển động qua các hào Âm Dương giữa vị trí A và B](/public/epsilon/so-24/figures/fig02-5.svg)

Giới tinh hoa Phương Đông đưa ra khái niệm về chuyển động và ký hiệu trạng thái ban đầu $$A$$ là hào "Dương 阳" (hai vạch liền), và ký hiệu trạng thái $$B$$ là hào "Âm 阴" (hai vạch đứt). Ký hiệu vạch đứt trên vạch liền được hiểu là đã có sự dịch chuyển ra khỏi vị trí $$A$$ và ký hiệu vạch liền trên vạch đứt được hiểu là từ $$A$$ di chuyển tới gần $$B$$. Âm dương thực chất là khái niệm số thời kỳ 3000 năm về trước dùng để mô tả sự dịch chuyển của vật thể. Người ta dùng ký hiệu 3 hào để nói về sự dịch chuyển về hướng có $$x$$ dương, $$y$$ âm, và $$z$$ âm. Có tất cả 8 hướng như vậy ứng với 8 quẻ.

Chuyển động thì chịu sự tác động của lực bên ngoài. Để mô tả vector lực người ta cũng dùng hướng của nó. Có 8 hướng tất cả. Như vậy chuyển động dưới tác động của lực bên ngoài được mô tả bởi 64 quẻ, mỗi quẻ có 6 hào.

![Bát quái (8 quẻ) và quẻ 6 hào](/public/epsilon/so-24/figures/fig02-6.svg)

Ngày nay, để nói tới vị trí thì không dùng cảm tính âm dương, tức phía sau hay phía trước, mà dùng tọa độ là con số. Để nghiên cứu sự vận động trong không gian người ta dùng quỹ đạo dựa trên hệ tọa độ Descartes với các trục số. Tọa độ của một điểm được cho bởi 3 số $$x, y, z$$ chứ không phải 3 hào như 3000 năm về trước. Người ta sử dụng định luật Newton để tính ra quỹ đạo chuyển động của một vật khi chuyển động trong trường ngoại lực, mà không dùng cách lý giải dựa trên kinh nghiệm về quẻ chồng lên quẻ. Như vậy quẻ là công cụ toán học thô sơ từ hơn 3000 năm về trước, dùng để nghiên cứu sự vận động, tức Kinh Dịch.

Trong một số trường hợp Kinh Dịch cũng là công cụ để tích lũy kinh nghiệm. Do Kinh Dịch được hiểu là mọi sự vận động mà không chỉ là chuyển động của vật thể nên người ta có thể hình dung đó là sự vận động của sức khỏe tâm sinh lý một con người. Người ta cũng tìm cách lý giải sự biến thiên của sức khỏe tâm sinh lý, tức số mệnh, một con người thông qua hệ thống quẻ. Tuy nhiên sự mô tả này chỉ mang tính kinh nghiệm. Ngày nay quẻ biến thành công cụ bói toán phục vụ cho các mê tín dị đoan.

Quay lại chuyển động từ $$A$$ tới $$B$$. Mặc dù bằng lập luận chúng ta không thể khẳng định được vật đã ra khỏi $$A$$, nhưng trong thực tế là có chuyển động và vật đi tới được từ $$A$$ tới $$B$$. Như thế chúng ta buộc phải công nhận có sự vô hạn. Vật trước khi đi tới $$B$$ nó phải đi qua một nửa đoạn đường từ $$A$$ tới $$B$$, tiếp theo là phải đi qua nửa đoạn đường còn lại. Cứ như thế chúng ta có tổng vô hạn $$\frac{1}{2} + \frac{1}{4} + \frac{1}{8} + \dots$$ và tổng này phải bằng $$1$$, vì chúng ta công nhận vật chuyển động được từ $$A$$ tới $$B$$. Như vậy cùng với nhận thức về có sự chuyển động là sự công nhận có tổng vô hạn, tức có khái niệm giới hạn. Tổng vô hạn là bản chất của tích phân. Còn nhận thức về có sự chuyển động ra khỏi $$A$$ mà chưa tới được một điểm cụ thể nào là sự công nhận có sự vô cùng bé, tức vi phân. Lẽ dĩ nhiên khái niệm tích phân và vi phân chỉ có thể xuất hiện được khi có khái niệm số thực. Số thực là gì chúng ta sẽ làm rõ sau.

Hình dạng của các dụng cụ bằng đá khai quật được cho thấy hiểu biết của người tiền sử về khối lượng và lực đã xuất hiện từ rất sớm (như chiếc rìu Lanceolate 1,4 – 1,2 triệu năm tuổi được tìm thấy ở hẻm núi Olduvai, Tanzania). Khả năng cao hiểu biết về sự khác nhau giữa ma sát lăn với ma sát trượt, và hệ thống ròng rọc cũng đã được sử dụng trong quá trình xây dựng các kim tự tháp từ 6000 năm về trước. Như thế rất khó phân định được thời điểm xuất hiện các hiểu biết về vật lý, bởi nó song hành với lịch sử hình thành nhân loại.

***

Có lẽ khối lượng kiến thức về vật lý hiện đại bắt đầu từ chiêm tinh học. Ngày trước triều đình luôn duy trì hệ thống chiêm tinh để phục vụ cho mục đích bói toán. Tính toán thì được tính ra trên giấy, nhưng cái cần là vị trí của các thiên thể. Như vậy các nhà chiêm tinh phải tương ứng được các số liệu tính toán với vị trí thật của chúng. Sự tương ứng giữa vị trí thật của mỗi thiên thể với các con số này được gọi là tọa độ hóa. Dựa theo hệ tọa độ và quy luật chuyển động của các hành tinh mà các nhà chiêm tinh tính ra các tọa độ. Ngoài ra các nhà chiêm tinh phải có phương tiện quan trắc để xác định vị trí của thiên thể theo các con số tọa độ.

Vào đầu Công Nguyên các nhà chiêm tinh học hình dung các hành tinh và kể cả mặt trời đều chuyển động đều quanh trái đất. Mô hình này do Claudius Ptolemaeus đưa ra vào thế kỷ thứ 2 sau Công Nguyên và được gọi là địa tâm. Trong mô hình địa tâm thì trái đất ở giữa và bầu trời có các ngôi sao sáng cố định bao quanh. Bầu trời với các sao cố định được gọi là mặt cầu định tinh. Các thiên thể di chuyển từ chòm sao này qua chòm sao khác trên mặt cầu định tinh.

![Mô hình địa tâm của Ptolemaeus](/public/epsilon/so-24/figures/fig02-7.svg)

Như vậy vị trí của thiên thể được xác định bởi góc quan sát tương đối của nó so với các sao trên mặt cầu định tinh. Điều bất ngờ với các nhà chiêm tinh là vận tốc chuyển động của một hành tinh lại không đều theo quỹ đạo lòng vòng, nhiều khi chạy ngược và thắt nút (retrograde orbit, chuyển động nghịch hành biểu kiến). Các nhà chiêm tinh buộc phải đưa ra các hiệu chỉnh. Các tính toán hiệu chỉnh dựa trên mô hình hành tinh vừa chuyển động theo quỹ đạo quanh trái đất lại vừa chuyển động quanh chính cái quỹ đạo ấy. Quá trình tính toán hiệu chỉnh rất phức tạp. Copernicus là người đầu tiên lý giải hiện tượng retrograde orbit là do việc quan trắc hành tinh từ trái đất, mà bản thân trái đất lại không đứng yên. Vào năm 1543 Copernicus đưa ra mô hình chuyển động của các hành tinh trong hệ mặt trời. Theo đó mặt trời thì đứng yên và tất cả các hành tinh, kể cả trái đất, đều chuyển động quanh nó.

Johannes Kepler là người sùng bái toán học. Ông tin sự hoàn mỹ của toán học là do Chúa Trời sinh ra. Trong hình học Euclid chỉ có 5 đa diện đều. Vào năm 1596 Kepler đã đưa ra bức tranh *Mysterium*, theo đó quỹ đạo của các hành tinh tương ứng với các đa diện đều nội tiếp nhau.

Vào năm 1600, dựa vào các số liệu từ đài thiên văn của Tycho Brahe, Johannes Kepler đã tính toán và đưa ra 3 định luật về sự chuyển động của thiên thể. Các định luật Kepler là:

1. Các hành tinh chuyển động quanh Mặt trời theo các quỹ đạo hình elip với Mặt trời nằm ở một tiêu điểm.
2. Đường nối một hành tinh với Mặt trời quét qua những diện tích bằng nhau trong những khoảng thời gian bằng nhau.
3. Bình phương chu kỳ quỹ đạo của một hành tinh tỷ lệ với lập phương bán trục lớn của quỹ đạo elip của hành tinh đó.

Dựa trên các định luật này người ta có thể nhanh chóng tính ra vị trí của các thiên thể trong hệ mặt trời. Lấy ví dụ như: Dựa vào định luật Kepler và các quan sát retrograde orbit của hành tinh chúng ta có thể tính ra được khoảng cách của nó tới mặt trời.

![Quỹ đạo nghịch hành biểu kiến của các hành tinh](/public/epsilon/so-24/figures/fig02-8.svg)

1. Theo dõi quỹ đạo chúng ta thấy sao Kim chạy được hơn 1 vòng. Cụ thể, khi trái đất chuyển động được 1 vòng thì sao Kim thực hiện được $$1 + \frac{3}{5}$$ vòng. Như thế *"5 năm ở trái đất thì trên sao Kim là 8 năm"* tức là trái đất quay quanh mặt trời trong vòng 5 năm thì sao Kim là 8 năm. Định luật Kepler khẳng định bình phương của chu kỳ thì tỷ lệ với lập phương của khoảng cách tới mặt trời. Như thế khoảng cách tới mặt trời của sao Kim bằng $$\left(\frac{5}{8}\right)^{2/3} = 0{,}73$$ của trái đất.
2. Cũng thế sao Hỏa thực hiện 22 lần quay quanh mặt trời thì trái đất thực hiện được 41 lần. Từ đây suy ra sao Hỏa xa mặt trời hơn trái đất khoảng $$1{,}5$$ lần.
3. Trái đất thực hiện 11 lần quay quanh mặt trời thì sao Mộc (Jupiter) mới thực hiện được một vòng quay quanh mặt trời. Như vậy sao Mộc ở xa mặt trời hơn trái đất khoảng $$5$$ lần.
4. Sao Thổ (Saturn) thực hiện 2 vòng quay quanh mặt trời thì trái đất thực hiện 59 vòng. Như vậy sao Thổ ở xa mặt trời hơn trái đất khoảng $$9{,}54$$ lần.

Trước khi kể tiếp câu chuyện về vật lý chúng ta lưu ý các định luật của Kepler được tìm thấy với mong muốn có được một quy trình tính toán đơn giản từ các dữ liệu thực nghiệm. Các định luật thực nghiệm này của Kepler cho phép tính toán chính xác quỹ đạo của các hành tinh. Tuy nhiên nguyên nhân nào gây ra chuyển động của các hành tinh thì chưa rõ.

Newton là người đặt vấn đề về tìm hiểu nguyên nhân gây ra chuyển động. Nhiều người cho thành công của Newton là do ông coi chuyển động là hệ lụy của tác động lực. Điều này thì không phải. Người xưa cũng hiểu như vậy, họ cũng hiểu về lực hút của trái đất. Bản chất sâu xa các suy nghĩ của Newton cũng đi theo một lộ trình giống như của Kepler. Tức là tìm cách mô tả các hiện tượng vật lý nhờ vào công cụ toán học. Kepler đi từ mô hình chuyển động và cố gắng mò quy luật để mô tả.

Sự khác nhau giữa Newton và Kepler ở chỗ Kepler nhìn nhận sự vận động một cách tổng thể, còn Newton nhìn nhận sự vận động trong một khoảng thời gian rất nhỏ. Do Newton hình dung khi không có lực tác động thì vật đứng yên hoặc chuyển động đều, vậy lực như là yếu tố thay đổi chuyển động. Newton cho rằng trong khoảng thời gian rất nhỏ thì lực tỷ lệ thuận với sự thay đổi của vận tốc, tức tỷ lệ thuận với gia tốc. Viết dưới dạng công thức là $$F = -ma$$. Tư tưởng này được gọi là vi phân hóa. Vi phân hóa hệ thống là đóng góp vĩ đại của Newton. Tất cả các phát minh tìm hiểu quy luật vận động của tự nhiên, kể cả các phát minh của Einstein, đều đi từ tư tưởng này. Mối quan hệ giữa các đại lượng tuyến tính, tức mối quan hệ giữa các vi phân được gọi là phương trình vi phân.

Ở dạng vi phân có 3 định luật về chuyển động của Newton:

1. **Định luật I (Định luật quán tính):** Một vật không chịu tác dụng của một lực nào hoặc chịu tác dụng của các lực có hợp lực bằng 0 (nghĩa là các lực cân bằng) thì nó vẫn giữ nguyên trạng thái đứng yên hoặc chuyển động thẳng đều.
2. **Định luật II:** Vector gia tốc của một vật luôn cùng hướng với lực tác dụng lên vật. Độ lớn của vector gia tốc tỉ lệ thuận với độ lớn của vector lực và tỉ lệ nghịch với khối lượng của vật. Định luật này thường được phát biểu dưới dạng phương trình $$F = -ma$$, với $$F$$ là lực tác dụng lên vật, $$m$$ là khối lượng của vật và $$a$$ là gia tốc của vật đó.
3. **Định luật III:** Khi một vật tác dụng lực lên vật thể thứ hai, vật thứ hai sẽ tác dụng một lực cùng độ lớn và ngược chiều về phía vật thứ nhất.

Newton cho là lực sinh ra do vật thể hút lẫn nhau. Lực hút giữa hai vật tỷ lệ thuận với khối lượng mỗi vật và tỷ lệ nghịch với bình phương khoảng cách. Lực hút giảm khi khoảng cách giữa hai vật tăng, tuy nhiên vì sao giảm theo bình phương thì Newton không giải thích. Ở đây việc Newton chọn giảm theo bình phương cho lực hấp dẫn cũng đại khái như Kepler chọn đường cong elip làm quỹ đạo chuyển động của các hành tinh. Dựa vào việc chọn này Newton chứng minh được tất cả các định luật của Kepler. Như thế, cũng như các định luật Kepler, cơ học Newton cũng là đi tìm cách mô phỏng chuyển động diễn ra trong thế giới thực.

Cơ học Newton được tiên đề hóa. Hệ tiên đề hình dung vũ trụ là không gian Euclid với các hệ trục tọa độ $$xyz$$ và có một chiếc đồng hồ dùng chung cho cả vũ trụ để xác định thời gian. Trong không gian này có các vật thể có khối lượng chuyển động dưới tác dụng của lực hấp dẫn lẫn nhau. Nếu chúng ta đi với vận tốc $$v$$ trên một con tàu đang chuyển động với vận tốc $$u$$, thì vận tốc tuyệt đối của ta là $$u + v$$. Hệ tiên đề Newton, hay bất luận hệ tiên đề vật lý nào khác cũng chỉ mô phỏng chuyển động chứ không phải là yếu tố tất định cho các quá trình vật lý đang diễn ra trong thế giới vật chất. Như vậy nguyên nhân dẫn tới việc thay đổi hệ tiên đề cơ học Newton là sự không phù hợp với những gì đang diễn ra trong thực tế, chứ không phải đi từ nguyên lý Bất Toàn.

Vào năm 1760, Joseph-Louis Lagrange đã trình bày trước Viện Hàn lâm Khoa học Turin về nguyên lý tác động tối thiểu. Lagrange cho rằng sự vận động trong thế giới xảy ra sao cho tổng năng lượng chuyển đổi từ thế năng sang động năng và ngược lại là nhỏ nhất có thể:

$$\delta \int (T - V)\,dv = 0.$$

Từ nguyên lý tác động tối thiểu này suy ra được các định luật của Newton.

Thí nghiệm của Michelson-Morley vào năm 1887 cho thấy vận tốc ánh sáng trong chân không thì không phụ thuộc vào vận tốc của nguồn phát ra nó. Nếu chúng ta đi với vận tốc $$v$$ và cho đèn pha chiếu một nguồn sáng về phía trước thì vận tốc ánh sáng ấy vẫn chỉ là $$c$$, không phụ thuộc vào $$v$$.

Vào năm 1892, trong nỗ lực giải thích *"Làm thế nào mà tốc độ ánh sáng đo được lại độc lập với hệ quy chiếu"*, Hendrik Lorentz đã tách không gian vật lý ra khỏi không gian hình học. Khác với cơ học Newton chỉ có duy nhất một hệ quy chiếu đồng nhất với không gian hình học, trong cơ học Lorentz một không gian hình học có thể có nhiều hệ quy chiếu. Mỗi hệ quy chiếu có một đơn vị đo chiều dài và thời gian của riêng mình. Nếu chúng ta đi với vận tốc $$v$$ trên sàn của một con tàu đang chuyển động với vận tốc $$u$$ thì vận tốc của chúng ta không phải là $$u + v$$ mà là $$\frac{u + v}{1 + \frac{uv}{c^2}}$$. Các số liệu quan sát thực tế từ hai hệ quy chiếu được chuyển đổi sang nhau bằng biến đổi Lorentz phụ thuộc vào vận tốc tương đối giữa chúng.

Tại mỗi hệ quy chiếu, chúng ta lấy các đơn vị đo độ dài và thời gian để giá trị vận tốc ánh sáng bằng $$1$$. Tức đối với ánh sáng thì $$dt^2 - dx^2 - dy^2 - dz^2 = 0$$. Trong cơ học Einstein, một khi hạt đã là ánh sáng thì quan sát ở nơi nào nó cũng là ánh sáng, vậy ở bất kỳ một hệ quy chiếu khác thì chúng ta vẫn có $$dt'^2 - dx'^2 - dy'^2 - dz'^2 = 0$$. Từ đây suy ra độ dài $$dt^2 - dx^2 - dy^2 - dz^2$$ của sự kiện $$(dt, dx, dy, dz)$$ là bảo toàn. Như vậy ở mỗi hệ quy chiếu xác định một metric, metric Lorentz, với tích vector có dạng toàn phương là $$dt^2 - dx^2 - dy^2 - dz^2$$. Trong metric Lorentz vector vận tốc ánh sáng luôn có độ dài bằng $$0$$. Do vận tốc của các chuyển động có thật đều nhỏ hơn $$1$$ nên độ dài của vector trong không gian Lorentz là dương.

Tại điểm gốc tọa độ của hệ quy chiếu chuyển động với vận tốc $$v$$ theo trục $$x$$ thì $$dt'^2 = dt^2 - dx^2 = dt^2 - v^2 dt^2$$. Như vậy $$\frac{dt'}{dt} = \sqrt{1 - v^2}$$. Điều này cho thấy khi phòng thí nghiệm chuyển động càng nhanh thì thời gian càng co lại.

Biến đổi Lorentz cho hệ quy chiếu chuyển động không đều được coi là biến đổi Lorentz giữa các hệ quy chiếu chuyển động theo tiếp tuyến. Điều này thì không được chứng minh và cũng không thật sự đúng.

Einstein đi tìm mô hình tổng quát mà giữ nguyên sự bất biến của vận tốc ánh sáng. Lực hấp dẫn được Einstein đồng nhất với gia tốc. Để bảo đảm cho tính bất biến của vận tốc ánh sáng, vũ trụ trong khoảng vô cùng nhỏ của mỗi điểm là không gian có tích vector được cho bởi một ma trận Lorentz $$g_{ac}$$.

$$\begin{aligned}
g_{av} \Gamma^v_{bc} &= \frac{1}{2} \left( -\frac{\partial g_{cb}}{\partial x^a} + \frac{\partial g_{ab}}{\partial x^c} + \frac{\partial g_{ac}}{\partial x^b} \right), \\
R_{abji} &= g_{av} \left( \Gamma^v_{bi,j} - \Gamma^v_{bj,i} + \Gamma^c_{bi} \Gamma^v_{cj} - \Gamma^c_{bj} \Gamma^v_{ci} \right), \\
R_{bc} &= R^a_{bca}.
\end{aligned}$$

Einstein cho rằng việc không gian bị biến dạng là do các dòng năng lượng tác động vào gây ra. Sự biến dạng của không gian là thế năng, như vậy theo nguyên lý tác động tối thiểu thì

$$\delta \int \left( R + \frac{16\pi G}{c^4} \mathcal{L} \right) \sqrt{-g}\, d^4 x = 0.$$

Từ đây suy ra phương trình trường hấp dẫn của Einstein:

$$\begin{aligned}
\delta \int \left( R + \frac{16\pi G}{c^4} \mathcal{L} \right) \sqrt{-g}\, d^4 x &= \int \left[ \left( R + \frac{16\pi G}{c^4} \mathcal{L} \right) \delta\sqrt{-g} + \sqrt{-g}\,\delta \left( R + \frac{16\pi G}{c^4} \mathcal{L} \right) \right] d^4 x \\
&= \int \left( R + \frac{16\pi G}{c^4} \mathcal{L} \right) \frac{-g_{\mu\nu}\sqrt{-g}}{2} \delta g^{\mu\nu}\, d^4 x \\
&\quad + \int \sqrt{-g} \left( R_{\mu\nu} \delta g^{\mu\nu} + \nabla_\sigma \left( g^{\mu\nu} \delta\Gamma^\sigma_{\nu\mu} - g^{\mu\sigma} \delta\Gamma^\rho_{\rho\mu} \right) + \frac{16\pi G}{c^4} \delta\mathcal{L} \right) d^4 x \\
&= \int \left( R + \frac{16\pi G}{c^4} \mathcal{L} \right) \frac{-g_{\mu\nu}\sqrt{-g}}{2} \delta g^{\mu\nu}\, d^4 x + \int \sqrt{-g} \nabla_\sigma \left( g^{\mu\nu} \delta\Gamma^\sigma_{\nu\mu} - g^{\mu\sigma} \delta\Gamma^\rho_{\rho\mu} \right) d^4 x \\
&\quad + \int \sqrt{-g} \left( R_{\mu\nu} \delta g^{\mu\nu} + \frac{16\pi G}{c^4} \delta\mathcal{L} \right) d^4 x \\
&= \int \left[ \left( R + \frac{16\pi G}{c^4} \mathcal{L} \right) \frac{-g_{\mu\nu}\sqrt{-g}}{2} + \sqrt{-g} \left( R_{\mu\nu} + \frac{16\pi G}{c^4} \frac{\delta\mathcal{L}}{\delta g^{\mu\nu}} \right) \right] \delta g^{\mu\nu}\, d^4 x.
\end{aligned}$$

Suy ra:

$$\left( R + \frac{16\pi G}{c^4} \mathcal{L} \right) \frac{-g_{\mu\nu}\sqrt{-g}}{2} + \sqrt{-g} \left( R_{\mu\nu} + \frac{16\pi G}{c^4} \frac{\delta\mathcal{L}}{\delta g^{\mu\nu}} \right) = 0,$$

$$\left( R + \frac{16\pi G}{c^4} \mathcal{L} \right) \frac{-g_{\mu\nu}}{2} + R_{\mu\nu} + \frac{16\pi G}{c^4} \frac{\delta\mathcal{L}}{\delta g^{\mu\nu}} = 0,$$

$$R_{\mu\nu} - \frac{R}{2} g_{\mu\nu} = \frac{16\pi G}{c^4} \frac{\mathcal{L}}{2} g_{\mu\nu} - \frac{16\pi G}{c^4} \frac{\delta\mathcal{L}}{\delta g^{\mu\nu}}.$$

Đặt

$$T_{\mu\nu} = -2 \frac{\delta\mathcal{L}}{\delta g^{\mu\nu}} + g_{\mu\nu}\mathcal{L},$$

ta được phương trình trường Einstein:

$$R_{\mu\nu} - \frac{R}{2} g_{\mu\nu} = \frac{8\pi G}{c^4} T_{\mu\nu} \quad \text{(tác giả viết } \frac{16\pi G}{c^4} T_{\mu\nu}\text{)}.$$

Chúng ta trình bày sơ qua vài ví dụ để các bạn nhận ra phương pháp luận vật lý. Đây là phương pháp luận khoa học. Khoa học là tìm cách mô phỏng các sự kiện xảy ra trong thế giới vật chất bằng các hệ thống các tiên đề. Mỗi hệ tiên đề chỉ tiệm cận được tới một mức nào đó các sự kiện của tự nhiên. Vì thế chúng ta không nên đặt vấn đề công cụ "hệ tiên đề" là tốt hay không khi mô tả thế giới vật chất. Hệ tiên đề thì không phải là thế giới vật chất. Cái chúng ta cần là các sự kiện diễn ra trong thế giới vật chất, vậy nói về định lý Gödel trong hệ tiên đề vật lý là *"vớ vẩn"*.

Xét hai điểm $$p, q$$ cùng tồn tại song hành, tức là chúng cùng tồn tại trong cùng một lát thời gian tại mọi thời điểm. Sự song hành được thiết lập dựa trên nguyên lý vận tốc ánh sáng là bất biến, tức chúng là các đường trắc địa trên đa tạp Riemann. Điểm $$q$$ là $$p$$ được tịnh tiến đi trong khoảng thời gian $$\varepsilon$$ và vector $$w$$ được tịnh tiến song song từ $$p$$ tới $$q$$.

Sau một khoảng thời gian $$\varepsilon$$ điểm $$p$$ di chuyển tới $$p'$$, và $$q$$ di chuyển tới $$q'$$. Đường trắc địa nối $$p$$ với $$q$$ thì di chuyển tới một đường cong nối $$p'$$ với $$q'$$ nhưng có thể không phải là đường trắc địa. Từ $$p'$$ vector $$w$$ được tịnh tiến song song theo đường trắc địa tới $$q'$$ và được $$w_1$$. Vector $$w$$ tịnh tiến song song tới $$q'$$ qua $$q$$ được ký hiệu là $$w_2$$.

$$\lim_{\varepsilon \to 0} \frac{w_2 - w_1}{\varepsilon^2} = R(u; v) w = R^\alpha_{\beta\gamma\delta} u^\beta v^\gamma w^\delta = -R^\alpha_{\beta\gamma\delta} u^\gamma v^\beta w^\delta.$$

Cho $$w = v$$ thì giá trị $$R^\alpha_{\gamma\beta\delta} u^\beta v^\gamma w^\delta$$ là đạo hàm bậc hai của đoạn $$pq$$ trong quá trình di chuyển. Xét hình khối hộp lập bởi các vector cơ sở. Thể tích $$V$$ của nó không thay đổi nếu một vector dịch chuyển bởi tổ hợp tuyến tính các vector còn lại. Do $$p$$ và $$q$$ là cùng tồn tại song hành nên các vector trong không gian thì sẽ vẫn ở trong không gian.

$$\lim_{V \to 0} \left. \frac{\ddot{V}}{V} \right|_{t=0} = -R^\alpha_{\beta\alpha\delta} v^\beta v^\delta.$$

Trong hệ tọa độ quán tính $$v = (1, 0, 0, 0)$$ thì

$$\lim_{V \to 0} \left. \frac{\ddot{V}}{V} \right|_{t=0} = -R^\alpha_{t\alpha t},$$

$$G_{\alpha\beta} = R_{\alpha\beta} - \frac{1}{2} g_{\alpha\beta} R^\gamma_\gamma = T_{\alpha\beta}.$$

Vì $$R^\beta_\alpha - \frac{1}{2} g^\beta_\alpha R^\gamma_\gamma = T^\beta_\alpha$$, cho nên $$R^\alpha_\alpha - \frac{1}{2} g^\alpha_\alpha R^\gamma_\gamma = T^\alpha_\alpha$$. Kết hợp với $$g^\alpha_\alpha = 4$$ ta được $$-R^\alpha_\alpha = T^\alpha_\alpha$$.

Vậy

$$R_{\alpha\beta} = T_{\alpha\beta} - \frac{1}{2} g_{\alpha\beta} T^\gamma_\gamma.$$

Trong hệ tọa độ chuẩn $$(-1, 1, 1, 1)$$ thì

$$\lim_{V \to 0} \left. \frac{\ddot{V}}{V} \right|_{t=0} = -R_{tt} = T_{tt} - \frac{1}{2} g_{tt} T^\gamma_\gamma = -\frac{1}{2}(T_{tt} + T_{xx} + T_{yy} + T_{zz}).$$
