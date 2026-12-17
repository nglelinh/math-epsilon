---
layout: epsilon_article
issue_slug: "so-08"
slug: "05-toan-hoc-cua-hon-nhan"
section: "Toán học ứng dụng"
title: "Toán học của hôn nhân"
author: "Matt Baker"
pages: "29–32"
year: 2016
lang: vi
permalink: /epsilon/so-08/toan-hoc-cua-hon-nhan/
---

*Matt Baker – Viện công nghệ Georgia, Mỹ*

*Nguyễn Vũ Anh dịch từ blog của Matt Baker – Trần Nam Dũng hiệu đính.*

*Thân tặng Võ Quốc Bá Cẩn, biên tập viên đầu tiên của Epsilon nhân ngày cưới của anh và chị Nguyễn Thị Kim Anh vào ngày 27 / 3 / 2016.*

*Ngày 25 tháng 6 năm 2014*

Cũng khá lâu kể từ bài blog gần nhất của tôi – một trong những lý do đó là gần đây tôi đã kết hôn. Để kỷ niệm cho sự kiện này, cũng như đánh dấu sự trở lại của tôi trên blog toán học tôi sẽ đăng bài về định lý Hall về hôn nhân.

Hãy xét trò chơi solitaire (game xếp bài của Windows): Bạn có một bộ bài được chia làm 13 cọc, mỗi cọc 4 lá, và bạn phải chọn 1 lá từ mỗi cọc sao cho không có giá trị nào (từ $$A$$ đến $$K$$) lặp lại. Đây là một sự kiện toán học vô cùng đẹp đẽ là trò chơi luôn có thể hoàn thành, bất chấp các quân bài được chia ra sao.

Chúng ta sẽ suy luận điều này từ một kết quả tổng quát hơn của Philip Hall, thường được gọi là định lý Hall về hôn nhân. Cho hữu hạn tập hợp $$A_1, A_2, \dots, A_n$$ và bạn phải tìm các phần tử riêng biệt $$x_1 \in A_1, x_2 \in A_2, \dots, x_n \in A_n$$. (Trong ví dụ trò solitaire, cho $$A_j$$ chứa các giá trị của các lá bài nằm trong cọc thứ $$j$$.) Sự lựa chọn này được gọi là SDR (system of distinct representatives – hệ đại diện riêng biệt). Dưới điều kiện nào thì điều này khả thi? Để hệ đại diện riêng biệt này tồn tại thì điều kiện cần thiết là với mọi tập con $$J \in (1, 2, \dots, n)$$, tập hợp $$A_J = \bigcup_{j \in J} A_j$$ chứa ít nhất $$\lvert J \rvert$$ phần tử. Định lý của Hall khẳng định rằng những điều kiện trên cũng chính là điều kiện đủ.

Trong ví dụ về trò bói bài, ta chọn $$k$$ cọc bất kì, chứa $$4k$$ lá bài. Bởi vì chỉ có 4 lá bài mỗi cọc với mọi giá trị, khi chúng ta kết hợp những cọc bài chúng ta chọn, sẽ có ít nhất $$k$$ giá trị khác nhau. Do đó, những điều kiện của định lý Hall đều thỏa và định lý hôn nhân sẽ khẳng định rằng chúng ta có một cách đi thắng.

Một ví dụ khác, xét bài toán sau có lời giải đơn giản hơn định lý Hall về hôn nhân:

**[Kì thi Putnam, bài toán B-3]** Một giải đấu vòng tròn $$2n$$ đội kéo dài $$2n - 1$$ ngày. Mỗi ngày, tất cả các đội đấu với một đội khác, trong đó có 1 đội thắng và 1 đội thua trong mỗi $$n$$ trận. Xuyên suốt giải đấu, 2 đội bất kì gặp nhau đúng 1 lần. Liệu có luôn chọn được mỗi ngày một đội thắng mà không có đội nào được chọn nhiều hơn 1 lần?

Kết quả của Hall được biết tới là định lý hôn nhân vì nó có thể phát biểu lại theo cách sau. Giả sử mỗi một tập hợp hữu hạn chàng trai quen với một tập hợp hữu hạn các cô gái. Điều kiện là gì để mỗi chàng trai đều kết hôn với một trong những người họ quen biết? Điều kiện cần và đủ là mỗi tập hợp $$k$$ chàng trai, được chọn một cách ngẫu nhiên, quen với ít nhất $$k$$ cô gái. Rất dễ dàng nhận thấy sự tương đương của hai cách phát biểu (cho $$A_j$$ là tập hợp các cô gái mà chàng trai thứ $$j$$ quen).

Cách chứng minh đơn giản nhất cho định lý của Hall mà tôi biết xuất hiện đầu tiên trong bài báo 2 trang của Halmos và Vaughan, được thực hiện phép quy nạp theo số chàng trai $$n$$. Ta trích dẫn trực tiếp chứng minh của Halmos và Vaughan:

> “Với $$n = 1$$, kết quả là hiển nhiên. Với $$n > 1$$, nếu với mọi tập hợp $$k$$ bạn nam $$1 \leqslant k \leqslant n$$, có ít nhất $$k + 1$$ người quen, 1 bạn nam sẽ cưới một trong những người quen bất kì của anh ta và đưa những người còn lại vào giả thuyết quy nạp. Nếu ngược lại, một số nhóm $$k$$ chàng trai, $$1 \leqslant k \leqslant n$$, có chính xác $$k$$ người quen, thì tập hợp này sẽ có thể kết hôn theo giả thuyết quy nạp, $$n - k$$ chàng trai còn lại cũng thỏa mãn điều kiện cần với những cô gái chưa kết hôn. Thật vậy, nếu $$1 \leqslant h \leqslant n - k$$, và nếu một số tập hợp $$h$$ chàng trai chưa có vợ ít hơn $$h$$ cô gái chưa có chồng, thì tập hợp $$h$$ chàng trai chưa có vợ cùng với $$k$$ chàng trai đã kết hôn sẽ quen ít hơn $$k + h$$ cô gái. Áp dụng giả thuyết quy nạp vào $$n - k$$ chàng trai chưa có vợ, ta thu được kết luận định lý đúng với $$n + 1$$ chàng trai.”

Có một chứng minh đẹp cho định lý của Hall, được đề ra bởi Jack Edmonds, dựa trên đại số tuyến tính. Đây là một ví dụ sử dụng kỹ thuật đại số để giải quyết các vấn đề tổ hợp. Trước khi xem xét chứng minh của Edmonds, chúng ta cần 2 định nghĩa:

**Định nghĩa 1.** *Cho $$B$$ là một ma trận $$m \times n$$ với các số hạng trong trường $$F$$ đặc số $$0$$. Chúng ta gọi $$B$$ là **generic** nếu các số hạng khác $$0$$ của nó độc lập đại số (chúng không thỏa mãn một đa thức không đồng nhất $$0$$, với hệ số trong $$\mathbb{Q}$$).*

**Định nghĩa 2.** *Cho $$B$$ là một ma trận $$m \times n$$ có hạng $$r < n$$. Ta nói $$B$$ là dạng Edmonds bình thường (Edmonds Normal Form, hay ENF) nếu $$B$$ có thể viết dưới dạng một ma trận có ma trận $$B_1$$ là ma trận $$r \times (r+1)$$ ở phía trên bên trái mà:*

*(a) $$r + 1$$ cột đầu tiên của $$B$$ tạo thành một tập hợp phụ thuộc tuyến tính nhỏ nhất.*

*(b) Mỗi dòng của ma trận $$B_2$$ phía dưới bên trái là một tổ hợp tuyến tính các dòng của $$B_1$$.*

$$B = \left[\begin{array}{c|c} B_1 & B_3 \\ \hline B_2 & B_4 \end{array}\right]$$

Dễ nhận thấy, mọi ma trận $$B$$ bậc $$m \times n$$ có hạng $$r < n$$ có thể chuyển về dạng ENF bằng cách hoán vị các cột và dòng. Thật vậy, nhờ vào việc hoán vị các cột, chúng ta có thể giả sử $$r + 1$$ cột đầu tiên tạo thành một tập hợp phụ thuộc tuyến tính nhỏ nhất. Ma trận hoán vị $$B'$$ xác định bởi $$r + 1$$ cột đầu tiên có hạng $$r$$, nên nhờ vào hoán vị các dòng chúng ta có thể giả sử $$r$$ dòng đầu tiên tạo thành một cơ sở cho không gian dòng của $$B'$$. Ma trận kết quả là một ENF.

Bây giờ chúng ta cùng xem phép chứng minh của Edmonds cho định lý của Hall:

*Chứng minh.* Cho $$n$$ là số lượng chàng trai và $$m$$ là số lượng cô gái. Cho ma trận generic $$m \times n$$ với $$B_{ij} \neq 0$$, nếu cô gái thứ $$j$$ quen chàng trai thứ $$j$$. Sử dụng công thức chuẩn cho định thức của ma trận bằng tổng các hoán vị, cùng với generic của $$B$$, ta thấy rằng sẽ tồn tại một cách tổ chức cưới hạnh phúc khi và chỉ khi định thức của một ma trận nhỏ $$n \times n$$ nào đó của $$B$$ khác $$0$$, và điều này xảy ra khi và chỉ khi $$B$$ có hạng $$\geqslant n$$. Không mất tính tổng quát, chúng ta có thể giả sử (bằng cách hoán vị các cột và dòng nếu cần) rằng $$B$$ là một ENF. Vì các cột của $$B_1$$ phụ thuộc tuyến tính, tồn tại một véc-tơ $$v$$ khác $$0$$ trong nhân của $$B$$. Bằng phép khử Gauss, chúng ta có thể giả sử tọa độ của $$v$$ là những đa thức có số hạng khác $$0$$ của $$B_1$$. Nhờ vào tính chất (a) của ENF, không một số hạng nào của $$v$$ bằng $$0$$. Và dựa vào tính chất (b), mỗi dòng của $$B_2$$ đều trực giao với $$v$$. Vì $$B_2$$ là generic, nên $$B_2 = 0$$. Nhưng như vậy thì tập hợp các chàng trai tương ứng với $$r + 1$$ cột đầu tiên chỉ quen với các cô gái tương ứng với $$r$$ dòng đầu tiên, mâu thuẫn. $$\square$$

Các chứng minh bằng đại số tuyến tính xem ra là quá mức cần thiết so với phương pháp tổ hợp đơn giản. Nhưng nó lại có vài tính năng khá hấp dẫn: Ví dụ, việc làm sáng tỏ một cách rõ ràng dẫn tới một thuật toán xác suất hiệu quả để kiểm tra liệu có một hệ đại diện riêng biệt (SDR). (Sẽ thuận tiện nếu xem các số hạng của $$B$$ là các ẩn số). Chứng minh trên đưa bài toán về việc xét xem một đa thức có khác $$0$$ hay không. Về mặt tính toán là không khả thi để tính các định thức con của $$B$$ như các đa thức, nhưng nếu chúng ta thay thế các giá trị cụ thể vào các ẩn số, chúng ta có thể xác định một cách hiệu quả các giá trị tương ứng có khác $$0$$ theo một mô-đun nguyên tố đủ lớn hay không. Nếu dùng thuật toán nhân nhanh ma trận để tính định thức thì ta sẽ có thuật toán tiệm cận nhanh nhất để xác định bài toán hôn nhân có nghiệm hay không (trong thực tế, có những thuật toán tất định chạy nhanh hơn, và còn tìm ra các cặp ghép).

Cuối cùng, chúng tôi muốn đề cập đến định lý Hall có thể mở rộng cho các trường hợp có vô số chàng trai (nhưng số cô gái quen từng chàng trai vẫn là hữu hạn). Sự tổng quát này do Everett và Whaples đề xuất. Một lần nữa ta có cách nào tốt hơn là trích dẫn “Chứng minh từ Sách” (Proof from the Book) của Halmos và Vaughn, sử dụng cấu trúc điểm - tập hợp topo để giảm bớt trường hợp hữu hạn: Nếu tập hợp $$B$$ các chàng trai là vô hạn, xét mỗi $$b \in B$$ và tập $$G(b)$$ là những người $$b$$ quen, topo hóa các tập topo rời rạc, $$G(b)$$ là không gian compact Hausdorff. Viết $$G$$ theo dạng tích Đề-các topo cho mọi $$G$$, theo định lý Tikhonov, $$G$$ là compact. Nếu $$\{b_1, b_2, \dots, b_n\}$$ là một tập hữu hạn chàng trai bất kì, xét tập hợp $$H$$ chứa các phần chứa tất cả các phần tử $$g = g(b)$$ của $$g$$ sao cho $$g_i \neq g_j$$ với $$b_i \neq b_j, j = 1, 2, \dots, n$$. $$H$$ là tập con đóng của $$G$$, và dựa vào kết quả trong trường hợp hữu hạn, $$H$$ khác rỗng. Vì hợp hữu hạn các tập hợp hữu hạn nên lớp của tất cả tập hợp như $$H$$ có tính chất giao hữu hạn, và do đó có giao khác rỗng. Vì phần tử $$g = g(b)$$ trong phần giao này thỏa mãn tính chất $$g(b) \neq g(b')$$ với mọi $$b \neq b'$$, phép chứng minh hoàn tất.

## Ghi chú

1. Bài báo công bố năm 1950 của Halmos và Vaughan, có tên là “*The Marriage Problem*”, được đăng lại trong cuốn sách “*Classic Papers in Combinatorics*” (biên soạn bởi Gessel and Rota), cùng với bài báo ban đầu của Hall. Bài báo của Edmonds năm 1967 có tên là “*Systems of Distinct Representatives and Linear Algebra*”. Đoạn chứng minh của Edmonds mà tôi nói đến ở trên được lấy từ bài báo này [1]. Các bình luận trên đây về định thức và khía cạnh thuật toán của bài toán hôn nhân được trích từ cuốn sách “*Thirty - three miniatures*” của Jiri Matousek. Cuốn sách này chứa một số ví dụ thú vị về chứng minh các kết quả tổ hợp bằng đại số tuyến tính.

2. Lời giải của bài toán Putnam có thể xem ở [2]. Nếu bạn thích bài toán này, ở đây có một bài toán vui khác dựa trên định lý Hall: Nếu $$G$$ là một nhóm hữu hạn và $$H$$ là một nhóm con chỉ số $$n$$. Chứng minh rằng tồn tại các phần tử $$g_1, g_2, \dots, g_n$$ thuộc $$G$$ sao cho tồn tại đúng một $$g_i$$ trong mỗi lớp kề trái của $$H$$ và đúng một $$g_i$$ trong mỗi lớp kề phải.

3. Richard Rado chứng minh mở rộng quan trọng sau đây của định lý Hall cho matroid: Giả sử $$A_i$$ là họ các tập con của tập hữu hạn $$S$$ được đánh số bởi tập $$I$$ và $$M$$ là matroid trên $$S$$. Khi đó tồn tại một hệ đại diện riêng biệt gồm các phần tử độc lập nếu và chỉ nếu $$A_J$$ có hạng ít nhất là $$\lvert J \rvert$$ với mọi $$J \subseteq I$$. Như một hệ quả ví dụ, nếu $$A_1, A_2, \dots, A_n$$ là các tập con của một không gian véc-tơ $$V$$ có $$n$$ chiều sao cho $$\dim \operatorname{span} A_J \geqslant \lvert J \rvert$$ với mọi tập con $$J \in \{1, 2, \dots, n\}$$, thì $$V$$ có cơ sở $$\{a_1, a_2, \dots, a_n\}$$ với $$a_i \in A_i$$ với mọi $$i$$.

4. Có một phiên bản của định lý Hall về hôn nhân cho siêu đồ thị được phát biểu bởi Aharoni và Haxell trong đó có đưa ra một chứng minh mới của định lý Hall dựa trên bổ đề Sperner (bổ đề này lại tương đương với định lý điểm bất động Brouwer trong tô-pô). Xem bài blog [3] của Gil Kalai để biết rõ hơn.

5. Có một số kết quả nổi tiếng trong tổ hợp mà đều “*tương đương*” nhau, theo nghĩa là chúng có thể suy ra từ nhau một cách khá đơn giản. Đó là định lý Hall về hôn nhân, định lý Dilworth, định lý luồng cực đại lát cắt cực tiểu và định lý Menger. Một đặc điểm chung của tất cả các định lý này là một vài điều kiện cần hiển nhiên thấy lại chính là điều kiện đủ. Có thể xem ở đây [4].

6. Một số bài toán yêu thích của tôi liên quan đến bài toán hôn nhân là bài toán hôn nhân ổn định và bài toán thư ký.

7. Định lý Hall đóng vai trò chủ đạo trong bài báo sau [5] của Zur Izhakian và Louis Rowen về supertropical matrix algebra.

8. Định lý Hall về hôn nhân có thể được hiểu như điều kiện cần và đủ để tồn tại cặp ghép đầy đủ cho một đồ thị hai phe. Tutte đã chứng minh mở rộng sau đây cho một đồ thị bất kỳ, không nhất thiết phải là hai phe: Một đồ thị $$G$$ có cặp ghép đầy đủ khi và chỉ khi với mọi tập con $$U$$ các đỉnh, đồ thị cảm sinh trên phần bù của $$U$$ có tối đa $$\lvert U \rvert$$ thành phần liên thông với số đỉnh lẻ. Từ định lý Tutte ta có thể nghĩ đến một định nghĩa thoáng hơn về “*hôn nhân*”.

## Tài liệu tham khảo

[1] <https://www.ima.umn.edu/preprints/Feb92Series/918.pdf>

[2] <http://kskedlaya.org/putnam-archive/2012s.pdf>

[3] <https://gilkalai.wordpress.com/2012/11/25/happy-birthday-ron-aharoni/>

[4] <http://robertborgersen.info/Presentations/GS-05R-1.pdf>

[5] <http://arxiv.org/abs/0806.1178>
