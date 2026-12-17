---
layout: epsilon_article
issue_slug: "so-07"
slug: "18-cac-van-de-co-dien-va-hien-dai"
section: "Các vấn đề cổ điển và hiện đại"
title: "Các vấn đề cổ điển và hiện đại"
author: "Trần Nam Dũng"
pages: "181–192"
year: 2016
lang: vi
permalink: /epsilon/so-07/cac-van-de-co-dien-va-hien-dai/
---

**Trần Nam Dũng** *(Đại học Khoa học Tự nhiên — ĐHQG TP.HCM)*

## Lời giới thiệu

Chuyên mục này dành cho các vấn đề cổ điển và hiện đại được trình bày dưới dạng các bài toán xâu chuỗi. Đó có thể là chuỗi các bài để giải bài toán đẳng chu, chứng minh đẳng thức Euler kỳ diệu $$1 + \frac{1}{2^2} + \frac{1}{3^2} + \dots = \frac{\pi^2}{6}$$, một chuỗi bài toán vận trù... Cách trình bày xuất phát từ những vấn đề đơn giản, dễ hiểu, những khái niệm mới sẽ được định nghĩa luôn trong bài để có thể đọc tương đối độc lập. Và mỗi một chuỗi bài sẽ nêu ra những vấn đề nhất định, có thể là giải quyết một bài toán kinh điển hay nêu ra những giả thuyết mới, những vấn đề mới. Lời giải và thảo luận về các bài toán sẽ được đăng ở số $$N + 3$$.

Trong số này chúng tôi giới thiệu các đề toán mẫu cho cuộc thi Olympic Toán dành cho học sinh THPT do Hội toán học Việt Nam tổ chức trong khuôn khổ kỳ thi Olympic toán sinh viên toàn quốc được tổ chức vào tháng 4 tới đây tại Quy Nhơn. Bạn đọc có thể cảm nhận thấy sự khác biệt lớn về cách ra đề và độ sâu cũng như mục đích của các đề toán. Hy vọng là cuộc thi sẽ được đón nhận nhiệt tình và sẽ góp phần thúc đẩy phong trào dạy và học toán ở bậc THPT.

Trong số này, chúng tôi đăng một số bình luận cho các bài toán về khối vuông Rubik và bài toán Higman đã đăng ở số 3.

---

## Khối vuông Rubik và cách xếp
*(Giải đáp và bình luận một số vấn đề đã đăng ở số 3 của tạp chí)*

Rubik là một trò chơi giải đố do giáo sư Ernő Rubik người Hungary phát minh ra năm 1974. Như vậy cho đến hôm nay, khối vuông Rubik đã vào tuổi 42. Phiên bản tiêu chuẩn của Rubik là khối lập phương cạnh $$3 \times 3$$ với 6 màu ở 6 mặt: Đỏ, vàng, cam, xanh lá cây, xanh dương và trắng. Chiều dài cạnh của lập phương Rubik tiêu chuẩn là khoảng $$5{,}7\text{ cm}$$.

Rubik có cách chơi đơn giản nhưng lại... siêu khó, giống như giải một bài toán vậy. Trò chơi bắt đầu bằng việc xáo trộn các ô màu trên Rubik và nhiệm vụ của người chơi là tìm cách xếp lại Rubik về hình dạng ban đầu với 6 mặt màu đồng nhất.

Đối với người mới tập chơi, nếu không có phương pháp, họ gần như không bao giờ giải được bài toán Rubik. Trên thế giới hiện nay, người xếp Rubik nhanh nhất là Lucas Etter. Trong khuôn khổ sự kiện *River Hill Fall 2015* diễn ra tại thị trấn Clarkville, thuộc bang Maryland, Mỹ, cậu bé 14 tuổi này đã khiến nhiều người sửng sốt khi xoay rubik chỉ trong $$4{,}9$$ giây.

Bản chất của Rubik là sử dụng các thuật toán hoán vị để thành công. Mỗi Rubik tiêu chuẩn có 43 tỉ tỉ hoán vị khác nhau. Nếu coi mỗi khối Rubik là một hoán vị và xếp chúng thành bề mặt cong, số lượng này đủ phủ kín bề mặt Trái đất 256 lần.

Để giải thành công một khối Rubik tiêu chuẩn ($$3 \times 3$$), có rất nhiều phương pháp khác nhau. Một số phương pháp xoay nhanh được Jessica Fridrich, Philip Marshall hay Ryan Heise phát triển có thể giúp giải Rubik chỉ sau $$40 - 65$$ lần xoay.

Tuy nhiên, cách này thường chỉ dùng cho những người chơi lâu năm, vì thuật toán khó và thậm chí còn rất nhiều (với phương pháp Fridrich, bạn phải ghi nhớ 120 thuật toán khác nhau).

Cách phổ biến và thông dụng nhất dùng để giải Rubik phù hợp với mọi đối tượng là phương pháp của David Singmaster — một nhà toán học người Anh.

Một cách đơn giản, có thể hiểu đây là cách thức xếp Rubik theo từng tầng. Đối với tầng thứ nhất, người chơi cần xếp được một chữ thập chuẩn ở một mặt (màu của các đỉnh chữ thập trùng với màu mặt đang xếp và màu của 4 mặt xung quanh tương ứng).

Sau đó, người chơi xếp nốt 4 khối ở góc vào đúng vị trí của chúng để hoàn thiện tầng một. Trong quá trình xếp, cần giữ nguyên vị trí của chữ thập mình đã xếp được.

Đối với tầng thứ hai, công việc bắt đầu phức tạp hơn. Người chơi phải xếp 4 góc của tầng này vào đúng vị trí mà không được phá vỡ cấu trúc của tầng đáy vừa xây xong.

Tầng thứ ba là công đoạn khó nhất trong việc giải quyết một khối Rubik. Đối với tầng này, người chơi phải nhớ khá nhiều thuật toán. Một trong những cách điển hình là xếp sao cho mặt cuối cùng đồng màu (dù các khối nhỏ ở vị trí sai).

Tiếp đó, sử dụng công thức để đổi chỗ sao cho 4 khối nhỏ ở góc về đúng chỗ mà không thay đổi cấu trúc đã xếp ở các tầng dưới. Cuối cùng, người chơi xếp nốt các viên cạnh ở giữa về đúng vị trí là hoàn thành.

### 1. Thuật toán Herbert Kociemba

Năm 1992, một người chơi khối vuông Rubik từ Darmstadt, Đức đã tìm ra một thuật toán có thể giải khối vuông Rubik trong vòng 21 lần xoay. Đầu tiên con số 21 này được tìm ra bằng phương pháp thực nghiệm. Cụ thể là với tất cả các trạng thái ban đầu được đưa ra một cách ngẫu nhiên (hoặc cố tình lựa chọn) thì thuật toán của Kociemba đều giải được với không quá 21 lần xoay. Sau đó, vào tháng 7/2010, Kociemba cùng với Tomas Rokicki, Morley Davidson, và John Dethridge, với sự giúp đỡ của máy tính, đã chứng minh được là “con số của chúa” cho khối vuông Rubik là 20.

### 2. Ý tưởng thuật toán Herbert Kociemba

Nói đúng ra thì điều mà Kociemba đưa ra không phải là thuật toán “xếp Rubik” theo đúng nghĩa mà những người chơi Rubik vẫn hiểu. Các thuật toán xếp Rubik thông thường là tập hợp các quy tắc giúp chúng ta từ mọi trạng thái của khối vuông đặt ra một mục tiêu gần nhất, cố gắng đạt được mục tiêu đó bằng cách thực hiện chuỗi các phép xoay mô tả trong cách chơi trong tình huống cụ thể đó. Như vậy, khối vuông chuyển đến một trạng thái mới, gần trạng thái đúng hơn (ít nhất là theo quan điểm của thuật toán đó). Ví dụ, mục tiêu có thể là tìm khối vuông nhỏ ở góc chưa đúng chỗ và chuyển nó về góc của mình, không đụng đến các khối góc khác. Và số lượng các bước nhỏ như vậy ta phải thực hiện rất nhiều.

Thuật toán Kociemba chỉ đặt một mục tiêu trung gian — khối vuông phải được đưa về một trong các trạng thái, được gọi luôn là **trạng thái trung gian**. Chúng được đặc trưng bởi tính chất: Bất kỳ một trạng thái trung gian nào cũng có thể thu được từ trạng thái đúng (và có nghĩa là ngược lại, có thể chuyển từ nó về trạng thái đúng) bằng cách xoay chỉ bốn mặt bên một góc $$180^\circ$$, còn các mặt trên và dưới thì xoay góc bất kỳ (tất nhiên, phải là bội số của $$90^\circ$$). Một mô tả trực quan hơn cho lớp các trạng thái trung gian là cách phối màu đặc biệt của khối vuông, minh họa trong hình dưới đây:

![Phối màu trạng thái trung gian Kociemba](/public/epsilon/so-07/figures/fig18-01.svg)

Mặt trên và mặt dưới của khối vuông được tô bởi một màu, còn trên mỗi một khối vuông bên của lớp ngang giữa, một trong hai mặt nhỏ được tô bởi màu thứ hai, các mặt khác của khối vuông không được tô gì. Mục tiêu đầu tiên (vấn đề của bước 1) của thuật toán Kociemba là thiết lập cách tô này từ trạng thái lộn xộn ban đầu. Tất nhiên, ở bước này ta có thể dùng mọi cách xoay. Ở bước 2, ta sẽ chỉ sử dụng các cách xoay đã mô tả ở trên. Dễ thấy rằng các cách xoay này sẽ bảo toàn cách phối màu phụ trợ của chúng ta. Về bản chất, ở bước 2 ta chỉ thực hiện các bước chuyển các khối vuông nhỏ về chỗ của nó. Nhờ vào việc bảo toàn cách phối màu phụ trợ, định hướng đúng của các khối vuông nhỏ tại chỗ của mình sẽ được tự động đảm bảo. Như vậy, số các trạng thái trung gian bằng số các hoán vị đến được của các khối vuông nhỏ (tức là các hoán vị thu được từ hoán vị đúng bằng các phép quay các mặt), trong đó các khối vuông bên của lớp giữa vẫn ở lại lớp này.

Ta có thể tính dễ dàng con số này: Bốn khối vuông nhỏ ở lớp giữa có $$4!$$ cách hoán vị, các khối vuông bên khác $$8!$$ cách, các khối góc cũng có $$8!$$ cách. Tổng cộng số tất cả các hoán vị có thể là $$(8!)^2 \times 4!$$ và ta còn phải chia cho 2 để thu được số các hoán vị đến được. Như vậy có:

$$N_2 = (8!)^2 \times 4! \cdot \frac{1}{2} = 19{,}5 \times 10^9$$

trạng thái trung gian. Con số này cho ta một mường tượng về số các phương án mà máy tính phải ghi trong bộ nhớ của mình để tìm chiến lược đủ ngắn để đạt được trạng thái trung gian. Ở bước 1, chương trình không quan tâm đến việc mô tả toàn bộ trạng thái đã cho của khối vuông (tức là không phải tất cả $$4{,}3 \times 10^{19}$$ trường hợp có thể), mà chỉ là phân bố màu ban đầu của các phối màu phụ trợ mà ta phải đưa về dạng chuẩn (như hình ở trên). Nói cách khác, ở đây quan trọng là hướng của tất cả các khối vuông nhỏ và vị trí của 4 khối vuông nhỏ của lớp giữa. Như thế, số $$N_1$$ các phương án được xét ở bước 1 bằng:

$$(\text{số định hướng đúng của } 8 \text{ khối góc}) \times (\text{số định hướng đúng của } 12 \text{ khối vuông bên}) \times (\text{số cách xếp các khối vuông của lớp ngang giữa}) = 3^7 \times 2^{11} \times C_{12}^4 = 2{,}217 \times 10^9.$$

Rõ ràng $$N_1 N_2$$ là tổng số tất cả các trạng thái đến được, và con số này lớn hơn con số $$N_1 + N_2$$, con số mà chương trình phải thực hiện đến 9 thứ nguyên. Tuy nhiên, ngay cả con số đã được giảm xuống này cũng quá lớn để có thể vét cạn và ghi nhớ kết quả. Vì thế máy tính sẽ không biết được trước lời giải nào nó sẽ cho ra đối với trạng thái khối vuông ban đầu được đưa vào. Nó sẽ tìm lời giải với “sự có mặt của người đặt hàng” và cho ra có thể không phải là cách giải ngắn nhất, nhưng là một phương án đủ ngắn.

Chú ý rằng phương pháp của Kociemba cũng có khởi nguồn từ thuật toán của Thistlethwaite. Tuy nhiên, trong thuật toán khởi nguyên của Thistlethwaite đã sử dụng không phải là một mà là ba lớp trạng thái trung gian lồng vào nhau, tương ứng với việc giảm từ từ các phép xoay được sử dụng, lớp thứ hai trong 3 lớp này tạo thành các trạng thái trung gian của Kociemba.

Dễ hiểu rằng nếu như bạn muốn đi từ điểm $$A$$ (trạng thái ban đầu) đến điểm $$B$$ (trạng thái đúng) mà trên đường bạn bắt buộc phải ghé điểm $$C$$ (trạng thái trung gian) thì đường đi $$ACB$$ như vậy có thể sẽ dài hơn đường đi thẳng $$AB$$, ngay cả trong trường hợp các đoạn thẳng $$AC$$ và $$CB$$ được đi một cách tối ưu.

Và nếu như trên đường đi từ $$A$$ đến $$C$$ ta lại còn phải ghé $$D$$ và từ $$C$$ đến $$B$$ ta còn phải ghé trạng thái trung gian $$E$$ thì ta thu được một đường đi còn dài hơn $$ADCEB$$. Tuy nhiên mỗi một đoạn của đường đi này đã được rút ngắn nên việc dùng vét cạn là có thể. Điều này giải thích vì sao có những kết quả kỷ lục của Thistlethwaite và Cloosterman.

### 3. Chương trình của Kociemba làm việc như thế nào

Nói một cách nôm na, Kociemba bắt máy tính xét tất cả các chuỗi các phép quay được phép trong bước tương ứng và bắt thời điểm mà mục tiêu của bước này đạt được. Nhưng với cách làm trực tiếp này thì khối lượng phương án là quá lớn.

Nước đi thứ nhất có thể thực hiện $$6 \times 3 = 18$$ cách (mỗi một trong 6 mặt có 3 cách xoay, $$180^\circ, \pm 90^\circ$$), ở bước thứ hai và các bước tiếp theo số cách xoay là 15, vì sẽ không có ý nghĩa nếu ta xoay mặt vừa mới xoay xong. Như vậy, nảy sinh “cây trường hợp” mà từ mỗi nhánh lại tỏa ra 5 nhánh tiếp theo. (Trên thực tế, từ một thời điểm nhất định nào đó một số nhánh có thể nhập lại vì các chuỗi nước đi khác nhau có thể sinh ra các cách biến đổi giống nhau.) Số cách chuỗi nước đi độ dài không vượt quá $$n$$ sẽ là tổng của cấp số nhân $$18(1 + 15 + \dots + 15^{n-1})$$. Và chỉ đến $$n = 18$$ thì số này mới vượt quá số $$N$$ các trạng thái của khối vuông, và tức là chắc chắn sẽ tìm được những trạng thái mà không thể xếp được sau ít hơn 18 nước đi. Trong thực tế, do sự nhập một của một số nhánh của cây trường hợp, số 18 còn có thể tăng lên.

Như ta sẽ thấy kết quả mà chương trình của Kociemba đạt được là rất gần với kết quả tốt nhất.

Herbert Kociemba đã giảm việc xét trường hợp bằng cách sử dụng chương trình lọc đặc biệt. Chương trình này lưu giữ thông tin nhất định về tất cả các chuỗi gồm, ví dụ như là, không quá 8 nước đi và cho phép sàng các trạng thái mà không xếp được (theo nghĩa bước 1 hoặc bước 2) bằng các chuỗi như thế.

Bắt đầu chơi, máy tính sẽ được giao nhiệm vụ thực hiện bước thứ nhất với 10 nước đi. Nó thực hiện 2 nước đi đầu và mở bộ lọc 8 nước, nếu như trạng thái phát sinh không sàng được, nước đi thứ ba được thực hiện và mở bộ lọc 7 nước và cứ như vậy. Nếu như ở một bước nào đó xảy ra sự sàng lọc, ta phải đổi bước đi đã thực hiện trước đó. Cho đến nay thì đối với tất cả các vị trí đã đề xuất cho chương trình, có thể thực hiện được bước 1 với không quá 5 nước, còn bước 2 không quá 14 nước. Để thực hiện thuật toán của mình Kociemba sử dụng máy tính PC Atari ST với bộ nhớ 1MB và tần số 8MHz. Lõi của chương trình — máy sinh các phép toán với block kiểm tra được viết trên ngôn ngữ Assembly. Kích cỡ của nhân máy này nhỏ hơn 500MB.

Các thành phần còn lại của chương trình mà không ảnh hưởng lớn đến tốc độ tính toán được viết trên ngôn ngữ Basic. Kết quả thời gian trung bình để tìm kiếm một lời giải là $$1{,}5$$ phút (10 giây cho bước 1 và 85 giây cho bước 2). Công việc được thiết kế như sau: Đầu tiên mô tả trạng thái ban đầu của khối vuông được đưa vào máy tính (vị trí và hướng của tất cả các khối vuông nhỏ). Sau đó máy tính tìm và ghi nhớ tất cả các đường đi tốt nhất (không quá 13 nước) để đạt được trạng thái trung gian, và sau đó với đường đi ngắn nhất trong chúng mở thuật toán bước 2. Nếu như tổng số nước đi của hai bước sau chiến dịch này quá 21, máy tính sẽ quay lại bước 1 và tìm một đường đi ngắn hơn trên cơ sở một trạng thái trung gian khác, và có thể sẽ tăng độ dài của bước 1. Đưa cho máy tính các phương án khác nhau của trạng thái ban đầu, Herbert cho đến nay luôn tìm được cách thực hiện không quá 21 nước đi, mặc dù để làm điều này, chương trình phải làm việc nhiều giờ. Như vậy, bằng thực nghiệm (với các phép thử ngẫu nhiên, vì việc xét hết tất cả các trường hợp là không thể), Kociemba đã tìm được con số 21, rất gần với “con số của chúa”.

#### Tài liệu tham khảo
1. Science Buddies / How Stuff Works.
2. V. Dubrovsky, A. Kalinin, *Tin tức mới về Cubic Rubik*, Kvant, số 11/1992.
3. Wikipedia: `www.wikipedia.org/wiki/Optimal_solutions_for_Rubik's_Cube`.

---

## Kỳ thi Olympic Toán THPT 2016

Trong khuôn khổ kỳ thi Olympic Toán học Sinh viên Toàn quốc, Hội Toán học và Trường Đại học Quy Nhơn sẽ phối hợp tổ chức một kỳ thi Olympic dành cho Học sinh Trung học Phổ thông chuyên. Kỳ thi sẽ được tổ chức theo đúng chuẩn mực của một kỳ thi Olympiad về Toán. Ngoài việc tham dự thi, giáo viên và học sinh sẽ có cơ hội giao lưu với các bạn bè và đồng nghiệp, đặc biệt là với các giảng viên đại học và sinh viên yêu toán từ hơn 80 trường Đại học, Cao đẳng và Học viện trong cả nước.

Tuy nhiên điểm khác biệt của kỳ thi là ở nội dung thi. Đề thi không là tập hợp rời rạc của một số bài toán mà là những bài toán được sắp xếp theo một mạch nối liền nhằm giới thiệu cho người dự thi một nội dung lý thú của Toán học. Chắc chắn các bạn học sinh sẽ thấy Toán học hay hơn và có ý nghĩa hơn khi chuẩn bị và tham dự kỳ thi này.

Dưới đây là hai đề thi tham khảo, mỗi chủ đề thí sinh sẽ làm bài trong thời gian 180 phút.

---

### Chủ đề: Một mô hình đô thị lạ

Tại thành phố Olympic, mỗi nhà có *số nhà* là một số nguyên dương, còn số nhà của Tòa thị chính là $$0$$. Nhà trong Olympic có số nhà đôi một khác nhau và lấp đầy tập các số nguyên dương. Do bản chất cong đặc thù của đường đi trong thành phố Olympic, người ta nhận thấy khoảng cách từ nhà $$n$$ đến nhà $$m$$ được tính như sau: Nếu $$m - n = 3^k l$$, trong đó $$l$$ là một số nguyên không chia hết cho 3 và $$k$$ là một số nguyên không âm, thì $$d(m, n) = 3^{-k}$$.

1. Trong số các nhà có số nhà dương, bé hơn 100, tìm (kèm theo chứng minh) tất cả những nhà gần tòa thị chính nhất.
2. Thử tìm một dãy vô hạn số nhà $$(h_n)$$ sao cho:

$$d(17, h_1) > d(17, h_2) > \dots > d(17, h_n) > \dots$$

Tập tất cả các nhà có cùng khoảng cách đến tòa thị chính như nhà $$n$$ sẽ được gọi là *lân cận* của nhà $$n$$ và sẽ được ký hiệu là $$N(n)$$. Dưới dạng công thức:

$$N(n) = \{m \in \mathbb{N}^* \mid d(m, 0) = d(n, 0)\}.$$

Ta có thể hình dung $$N(n)$$ như một đường tròn bán kính $$d(n, 0)$$, với tâm là tòa thị chính.

3. Giả sử nhà $$n$$ có $$d(n, 0) = \frac{1}{27}$$. Hãy xác định mười số nguyên dương $$m$$ bé nhất sao cho $$m \in N(n)$$.
4. Chứng minh rằng $$d(a, c) \leqslant \max\{d(a, b), d(b, c)\}$$ với mọi $$a, b$$ và $$c$$.

Có một điều đáng tiếc là thành phố Olympic đã trở nên đông đúc mà người ta không thể xây dựng thêm: Mỗi số nguyên không âm đều đã tương ứng với một nhà (hoặc, với tòa thị chính, trong trường hợp số $$0$$). Trong tình thế đó lại có 18 gia đình mới chuyển đến và mong được định cư ở thành phố này. Sau nhiều lần cân nhắc, tuyệt nhiên không chấp nhận việc dùng số nhà âm, thành phố quyết định đi theo một phương án khác: Đúng ngày 17 tháng Tư, xe chuyên dụng sẽ đến và chuyển mỗi gia đình từ nhà $$n$$ sang ở nhà $$n + 18$$, với mọi số nguyên dương $$n$$ (và như vậy không phải di chuyển tòa thị chính). Chẳng hạn, gia đình đang ở nhà 17 sẽ chuyển sang ở nhà 35.

5. Tìm một nhà có khoảng cách đến tòa thị chính bị thay đổi do sự di chuyển này.
6. Xác định tất cả các giá trị của $$n$$ sao cho $$N(n)$$ bị xê dịch toàn bộ (nghĩa là, khoảng cách đến tòa thị chính của mọi cư dân trong $$N(n)$$ đều thay đổi sau khi di chuyển).
7. Một hôm, chủ nhà 23 nói “*Tôi có cảm giác như thể tôi đang sống ở tâm của “nhóm 2” (biệt danh được đặt cho tập gồm các nhà $$n = 3k + 2$$ với $$k \in \mathbb{N}$$): Mỗi khi nhìn ra cửa sổ, tôi nhận thấy “nhóm 2” gồm đúng những nhà cách tôi một khoảng không quá $$\frac{1}{3}$$*”. Chủ nhà 32 khẳng định “*tôi cũng thấy thế*”. Hãy giải thích.

Để đối phó tốt hơn với tình trạng nhập cư, Hội đồng thành phố Olympic cũng quyết định phát triển thành phố theo một phương án đặc biệt: Số nhà bây giờ sẽ là các số hữu tỉ, nhưng cần phải đánh số sao cho nguyên tắc khoảng cách vẫn được đảm bảo: Khoảng cách giữa hai nhà số $$x$$ và $$y$$ là $$d(x - y)$$, được tính như sau.

Để xác định $$d\left(\frac{p}{q}\right)$$, với $$p$$ và $$q$$ là các số nguyên mà $$pq \neq 0$$, người ta viết $$\frac{p}{q} = \frac{3^k p'}{q'}$$, trong đó cả $$p'$$ lẫn $$q'$$ đều là các số nguyên không chia hết cho 3, và $$k$$ là một số nguyên (không nhất thiết dương), khi đó $$d\left(\frac{p}{q}\right) = 3^{-k}$$.

8. Một người nhập cư đến từ thành phố IMO có nguyện vọng như sau: “*Số nhà cũ của tôi là*

$$e = \lim_{n \to \infty} \left(\frac{1}{0!} + \frac{1}{1!} + \frac{1}{2!} + \dots + \frac{1}{n!}\right).$$

*Số nhà của các bạn của tôi ở đây là toàn bộ các tổng riêng*

$$H_n = \frac{1}{0!} + \frac{1}{1!} + \frac{1}{2!} + \dots + \frac{1}{n!}.$$

*Tôi muốn ở số nhà sao cho khoảng cách từ đó với nhà $$H_n$$ tiến dần tới $$0$$ khi $$n$$ tiến ra vô cùng*”. Điều này có thể thực hiện được không, tại sao?

---

### Chủ đề: Đa thức Tchebyshev

Mục tiêu của bài toán là tìm hiểu một số tính chất đại số, giải tích và tổ hợp của các đa thức Tchebysev. Trong toàn bộ đề bài, các đa thức được hiểu là các đa thức với hệ số thực.

#### Các đa thức Chebysev

Với $$n$$ là một số tự nhiên, đa thức Chebysev $$T_n(x)$$ được định nghĩa như sau:

$$\begin{cases}
T_0(x) = 1 \\
T_1(x) = x \\
T_n(x) = 2xT_{n-1}(x) - T_{n-2}(x) \quad \text{với mọi } n \geqslant 2.
\end{cases}$$

1. Chứng minh rằng $$T_n(\cos t) = \cos(nt)$$, trong đó $$t$$ là số thực bất kỳ.
2. Chứng minh rằng với mọi số thực $$\lvert x\rvert \geqslant 1$$ ta luôn có:

$$T_n(x) = \frac{(x - \sqrt{x^2 - 1})^n + (x + \sqrt{x^2 - 1})^n}{2}.$$

#### Mô tả tổ hợp của các đa thức Chebysev

Cho một dải ô vuông $$1 \times n$$ với $$n$$ là một số nguyên dương cho trước. Xét các cách lát dải ô vuông bởi các ô vuông đơn vị $$1 \times 1$$ và các domino $$1 \times 2$$. Ta gán mỗi ô vuông $$1 \times 1$$ với trọng $$2x$$ ($$x$$ là một biến) và mỗi domino với trọng $$-1$$.

3. Ta định nghĩa trọng của một cách lát như là tích của tất cả các trọng của các ô vuông đơn vị và các domino trong cách lát đã cho. Gọi $$U_n(x)$$ là tổng của các trọng của tất cả các cách lát dải $$1 \times n$$. Như vậy, $$U_1(x) = 2x$$, $$U_2(x) = 2x \cdot 2x + (-1) = 4x^2 - 1$$, ... Ta quy ước $$U_0(x) = 1$$. Chứng minh rằng với mọi $$n \geqslant 2$$, thì:

$$U_n(x) = 2xU_{n-1}(x) - U_{n-2}(x).$$

4. Trọng của một cách lát dải $$1 \times n$$ với đúng $$k$$ domino bằng bao nhiêu? Từ đó hãy chỉ ra:

$$U_n(x) = \sum_{k=0}^{\lfloor \frac{n}{2} \rfloor} (-1)^k \binom{n - k}{k} (2x)^{n-2k}.$$

5. Ta định nghĩa *trọng điều chỉnh* của một cách lát như là:
   - Tích của tất cả các trọng của các ô vuông đơn vị và các domino trong cách lát đã cho nếu ô vuông đầu tiên của dải $$1 \times n$$ không được lát bởi ô vuông đơn vị (do đó phủ bởi một domino).
   - Tích của tất cả các trọng của các ô vuông đơn vị và các domino trong cách lát đã cho chia cho 2 nếu ô vuông đầu tiên của dải $$1 \times n$$ được lát bởi ô vuông đơn vị.

   Chứng minh rằng với mọi $$n \geqslant 1$$, thì $$T_n(x)$$ là tổng các trọng điều chỉnh của tất cả các cách lát dải $$1 \times n$$.

6. Chứng minh rằng với mọi số nguyên $$m \geqslant 1$$ và $$n \geqslant 1$$ thì:

$$T_{m+n}(x) = T_m(x)U_n(x) - T_{m-1}(x)U_{n-1}(x).$$
