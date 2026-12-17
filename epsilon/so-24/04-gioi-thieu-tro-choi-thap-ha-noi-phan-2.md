---
layout: epsilon_article
issue_slug: "so-24"
slug: "04-gioi-thieu-tro-choi-thap-ha-noi-phan-2"
section: "Chuyên đề Toán học"
title: "Giới thiệu trò chơi Tháp Hà Nội (phần 2)"
author: "Tạ Duy Phượng, Vũ Hoàng Đạo, Mao Thị Thu Hiền, Trần Thị Hồng Nhung, Vũ Thu Trang"
pages: "35–66"
year: 2023
lang: vi
permalink: /epsilon/so-24/gioi-thieu-tro-choi-thap-ha-noi-phan-2/
---

*Tạ Duy Phượng (Cộng tác viên Viện Toán học)*  
*Vũ Hoàng Đạo (Trường THPT Xuân Huy, Tuyên Quang)*  
*Mao Thị Thu Hiền (Cao đẳng Sư phạm Hà Tây)*  
*Trần Thị Hồng Nhung (Trường THPT Hòn Gai, TP Hạ Long)*  
*Vũ Thu Trang (Trường THPT Hòn Gai, TP Hạ Long)*

**Giới thiệu.** Trò chơi (Bài toán) Tháp Hà Nội được nhà toán học Édouard Lucas phát minh và phổ biến rộng rãi tại Paris năm 1883, là một trò chơi, cũng là bài toán nổi tiếng thế giới, hiện đang được nghiên cứu và phát triển bởi rất nhiều nhà toán học và khoa học máy tính, các chuyên gia giáo dục và y học, được đưa vào nhiều sách về trò chơi toán học, sách toán học giải trí và các giáo trình tin học như một ví dụ điển hình về thuật giải đệ qui và độ phức tạp tính toán.

Trò chơi Tháp Hà Nội không chỉ thú vị ở chỗ nó mang tên Hà Nội, thủ đô của Việt Nam. Bài toán Tháp Hà Nội hấp dẫn các nhà nghiên cứu Toán học và Tin học bởi nó liên quan đến nhiều vấn đề của Toán–Tin học như giải thuật đệ qui, hệ đếm, tam giác Pascal, thảm Sierpiński, lý thuyết đồ thị và chu trình Hamilton, ôtômát hữu hạn, độ phức tạp tính toán,... Bài toán Tháp Hà Nội gợi ý cho nhiều nghiên cứu mới trong toán học và khoa học máy tính.

Chỉ tính riêng số bài báo nghiên cứu về bài toán Tháp Hà Nội trong lĩnh vực Toán học và Tin học đã có đến gần 500 bài với khoảng 250 bài có tiêu đề với cụm từ *"The Tower of Hanoi"* (Tháp Hà Nội), đăng trên gần 200 tạp chí khoa học uy tín (xem Tài liệu trích dẫn [34], [6–10]). Đó là chưa kể đến những bài viết về sử dụng bài toán Tháp Hà Nội trong khoa học giáo dục và y học hoặc những cuốn sách về tin học và toán học giải trí, trong đó có trình bày về trò chơi Tháp Hà Nội.

Trò chơi Tháp Hà Nội thú vị và có ý nghĩa nên nó đã được dùng làm đề tài của một số luận văn Thạc sĩ, xem, thí dụ, [37], [6–10] và được viết thành hai quyển sách [21], [26]. Hai hội thảo khoa học quốc tế với tên gọi *Workshop on the Tower of Hanoi and Related Problems*, Slovenia, 2005 [39] và *Symposium La Tour d'Hanoi – un casse-tête mathématique d'Édouard Lucas (1842–1891)*, Institut Henri Poincaré, Pháp, 2009 [36] đã được tổ chức.

Mặc dù trò chơi Tháp Hà Nội có mặt trên khá nhiều trang web và giáo trình tin học tiếng Việt, số lượng bài viết tiếng Việt giới thiệu về trò chơi và bài toán Tháp Hà Nội trên các tạp chí là rất ít và còn rất sơ lược (xem [1]–[5]). Hình như chưa có bài nghiên cứu tiếng Việt nào về bài toán Tháp Hà Nội, ngoại trừ một số luận văn cao học [6–10].

Nhân kỷ niệm 140 năm trò chơi Tháp Hà Nội ra đời, chúng tôi viết bài này với mục đích trình bày tổng quan về bài toán Tháp Hà Nội cùng một số vấn đề toán học liên quan. Bài viết gồm hai phần. Phần 1 giới thiệu tổng quan về lịch sử phát triển trò chơi Tháp Hà Nội. Phần 2 trình bày lời giải bài toán Tháp Hà Nội cho ba cọc bằng các công cụ khác nhau (thuật giải đệ qui, hệ đếm cơ số 2, đồ thị).

Sau hơn 100 năm, trò chơi Tháp Hà Nội đã có những cải biên và tổng quát hóa (trò chơi Tháp Hà Nội với nhiều cọc, trò chơi Tháp Hà Nội với các đĩa màu, trò chơi Tháp Hà Nội với hạn chế hướng chuyển đĩa, trò chơi Tháp Hà Nội xoay vòng, trò chơi Tháp Hà Nội song song,...). Những cải biên và tổng quát hóa này dẫn đến những vấn đề toán học thú vị, thậm chí dẫn tới nhiều bài toán chưa có lời giải. Bài viết cũng sơ lược giới thiệu các mở rộng và cải biên khác nhau này của bài toán Tháp Hà Nội.

---

## Phần II: Các công cụ và phương pháp giải bài toán Tháp Hà Nội

### 2.1. Trò chơi Tháp Hà Nội và thuật giải đệ qui

Luật chơi của trò chơi Tháp Hà Nội đã được qui định rõ trong tờ hướng dẫn thứ hai khi trò chơi Tháp Hà Nội được phổ biến lần đầu tại Paris năm 1883 với 8 đĩa (xem Phần 1, [10]). Trong cuốn sách của mình, É. Lucas cũng mô tả trò chơi gồm 8 đĩa ([5], trang 180–181). Lời giải đầu tiên của bài toán Tháp Hà Nội đã được đăng trên tạp chí toán học trong bài báo của Allardice và Fraser (xem [1]). Bài toán Tháp Hà Nội và bài toán Tháp Hà Nội mở rộng với số đĩa bất kì và số cọc là 3 hoặc 4 thường xuyên xuất hiện như là một bài tập cơ bản trong các sách về toán rời rạc (xem, thí dụ, [2], [8]). Dưới đây trình bày thuật giải đệ qui của bài toán Tháp Hà Nội với ba cọc và số đĩa bất kì.

**Bài toán 2.1.1.** Có $$n$$ đĩa kích thước nhỏ dần xếp chồng lên nhau trên một cọc (thường được gọi là cọc nguồn, cọc $$A$$, cọc $$0$$), đĩa lớn dưới, đĩa nhỏ trên. Các đĩa thường được đánh số từ $$1$$ đến $$n$$ theo thứ tự từ trên xuống dưới. Ngoài cọc nguồn còn có hai cọc trống khác, được gọi là cọc trung gian và cọc đích (thường được gán nhãn là cọc $$B$$ và cọc $$C$$, hoặc cọc $$1$$ và cọc $$2$$). Hãy chuyển các đĩa này từ cọc nguồn sang cọc đích (một trong hai cọc $$B$$ hoặc $$C$$) tuân theo hai qui tắc sau:

- **Qui tắc 1.** Mỗi lần chỉ được chuyển một đĩa trên cùng từ cọc này sang cọc khác và được dùng cọc thứ ba làm cọc trung gian.
- **Qui tắc 2.** Không được xếp đĩa lớn nằm trên đĩa nhỏ.

**Lời giải.** Trước tiên ta xét bài toán với $$1, 2, 3$$ đĩa.

**Bài toán với $$1$$ đĩa:** chỉ cần $$1$$ lần chuyển (Hình 2.1.1).

- Lần 1: Chuyển đĩa từ cọc $$A$$ sang cọc $$C$$.

![Hình 2.1.1. Bài toán với 1 đĩa: Chỉ cần một lần chuyển](/public/epsilon/so-24/figures/fig04-1.svg)

**Bài toán với $$2$$ đĩa:** chỉ cần $$3$$ lần chuyển (Hình 2.1.2).

- Lần 1: Chuyển đĩa số 1 từ cọc $$A$$ sang cọc $$B$$.
- Lần 2: Chuyển đĩa số 2 từ cọc $$A$$ sang cọc $$C$$.
- Lần 3: Chuyển đĩa số 1 từ cọc $$B$$ sang cọc $$C$$ (lên trên đĩa số 2). Kết thúc.

![Hình 2.1.2. Bài toán với 2 đĩa (3 lần chuyển)](/public/epsilon/so-24/figures/fig04-2.svg)

**Bài toán với $$3$$ đĩa:** cần $$7$$ lần chuyển (Hình 2.1.3).

Hai đĩa đầu làm như trường hợp 2 đĩa ở trên (ba lần chuyển):

- Lần 1: Chuyển đĩa số 1 từ cọc $$A$$ sang cọc $$C$$.
- Lần 2: Chuyển đĩa số 2 từ cọc $$A$$ sang cọc $$B$$.
- Lần 3: Chuyển đĩa số 1 từ cọc $$C$$ sang cọc $$B$$ (lên trên đĩa số 2). Cọc $$C$$ trống.
- Lần 4: Chuyển đĩa số 3 từ cọc $$A$$ sang cọc $$C$$. Cọc $$A$$ trống.

Lại chuyển hai đĩa từ cọc $$B$$ sang cọc $$C$$ (ba lần chuyển):

- Lần 5: Chuyển đĩa số 1 từ cọc $$B$$ sang cọc $$A$$.
- Lần 6: Chuyển đĩa số 2 từ cọc $$B$$ sang cọc $$C$$ (chồng lên trên đĩa số 3).
- Lần 7: Chuyển đĩa số 1 từ cọc $$A$$ sang cọc $$C$$ (chồng lên đĩa số 2). Kết thúc.

![Hình 2.1.3. Bài toán với 3 đĩa (7 lần chuyển)](/public/epsilon/so-24/figures/fig04-3.svg)

**Bài toán với $$4$$ đĩa:** cần $$15$$ lần chuyển (Hình 2.1.4).

Với $$n = 4$$ ta minh họa các bước chuyển đĩa như Hình 2.1.4 dưới đây. Dòng 1 cột 1 biểu thị cả bốn đĩa nằm trên cọc $$A$$.

![Hình 2.1.4. Bài toán với 4 đĩa (15 lần chuyển)](/public/epsilon/so-24/figures/fig04-4.svg)

Trước tiên ta giải bài toán ba đĩa (mất 7 lần chuyển):

- Lần 1 (dòng 2 cột 1): Chuyển đĩa trên cùng (số 1) từ cọc $$A$$ sang cọc $$B$$.
- Lần 2 (dòng 3 cột 1): Chuyển đĩa số 2 từ cọc $$A$$ sang cọc $$C$$.
- Lần 3 (dòng 4 cột 1): Chuyển đĩa số 1 từ cọc $$B$$ sang cọc $$C$$ (cọc $$B$$ trống).
- Lần 4 (dòng 5 cột 1): Chuyển đĩa số 3 từ cọc $$A$$ sang cọc $$B$$.
- Lần 5 (dòng 6 cột 1): Chuyển đĩa số 1 từ cọc $$C$$ sang cọc $$A$$.
- Lần 6 (dòng 7 cột 1): Chuyển đĩa số 2 từ cọc $$C$$ sang cọc $$B$$ (cọc $$C$$ trống).
- Lần 7 (dòng 8 cột 1): Chuyển đĩa số 1 từ cọc $$A$$ sang cọc $$B$$.

Như vậy, sau 7 lần chuyển, bài toán với 3 cọc và 3 đĩa đã giải xong.

- Lần 8 (dòng 1 cột 2): Chuyển đĩa số 4 từ cọc $$A$$ sang cọc $$C$$.

Tiếp theo lại giải bài toán ba đĩa: chuyển ba đĩa từ cọc $$B$$ sang cọc $$C$$ (mất thêm 7 lần chuyển):

- Lần 9 (dòng 2 cột 2): Chuyển đĩa số 1 từ cọc $$B$$ sang cọc $$C$$.
- Lần 10 (dòng 3 cột 2): Chuyển đĩa số 2 từ cọc $$B$$ sang cọc $$A$$.
- Lần 11 (dòng 4 cột 2): Chuyển đĩa số 1 từ cọc $$C$$ sang cọc $$A$$.
- Lần 12 (dòng 5 cột 2): Chuyển đĩa số 3 từ cọc $$B$$ sang $$C$$ (cọc $$B$$ trống).
- Lần 13 (dòng 6 cột 2): Chuyển đĩa số 1 từ cọc $$A$$ sang cọc $$B$$.
- Lần 14 (dòng 7 cột 2): Chuyển đĩa số 2 từ cọc $$A$$ sang $$C$$ (cọc $$A$$ trống).
- Lần 15 (dòng 8 cột 2): Chuyển đĩa 1 từ cọc $$B$$ sang cọc $$C$$ (cọc $$B$$ trống).

Tổng cộng sau 15 lần chuyển các đĩa nằm trên cọc $$C$$.

Từ các trường hợp riêng trên, ta đi tới thuật giải tổng quát cho bài toán Tháp Hà Nội với ba cọc và số đĩa $$n$$ bất kì như sau.

**Thuật toán.** Trước tiên ta giải bài toán Tháp Hà Nội cho ba đĩa:

Chuyển đĩa số 1 từ cọc $$A$$ sang cọc $$B$$; chuyển đĩa số 2 từ cọc $$A$$ sang cọc $$C$$; chuyển đĩa số 1 từ cọc $$B$$ sang cọc $$C$$. Khi ấy đĩa số 1 nằm trên đĩa số 2. Vậy ta đã có hai đĩa nằm trên cọc $$C$$, cọc $$B$$ hiện thời trống. Chuyển đĩa số 3 từ cọc $$A$$ sang cọc $$B$$. Lặp lại ba bước trên để giải bài toán cho hai đĩa: chuyển đĩa số 1 và đĩa số 2 cho nằm lên trên đĩa số 3 trên cọc $$B$$.

Tiếp tục làm như vậy cho bốn, năm, …, $$n$$ đĩa. Mỗi lần dựng xong tháp từ đĩa thứ $$k$$ đến đĩa thứ $$1$$ (trên cọc $$B$$ hoặc cọc $$C$$, một trong hai cọc đó trống), ta chuyển đĩa thứ $$k + 1$$ từ cọc $$A$$ sang cọc trống (cọc $$C$$ hoặc cọc $$B$$), rồi lại di chuyển tháp đã dựng lên đĩa thứ $$k + 1$$ để được tháp với $$k + 1$$ đĩa.

Như vậy, khi đã xây dựng xong tháp thứ $$k$$ thì ta cũng dễ dàng xây dựng được tháp thứ $$k + 1$$ sau khi chuyển đĩa thứ $$k + 1$$ sang cọc trống.

Phương pháp trên trong Tin học được gọi là *thuật giải đệ qui*: Để tiến hành giải bài toán với $$k + 1$$ đĩa, ta áp dụng thuật giải (đã biết) cho bài toán với $$k$$ đĩa (chuyển $$k$$ đĩa từ cọc $$A$$ sang cọc $$B$$). Toàn bộ quá trình là một số hữu hạn các bước, vì đến một lúc nào đó thuật giải sẽ được áp dụng cho $$k = 1$$. Bước này chỉ đơn giản là chuyển một đĩa duy nhất từ cọc $$A$$ sang cọc trống $$C$$. Sau đó lại thực hiện thuật giải (đã biết) cho bài toán với $$k$$ đĩa (chuyển $$k$$ đĩa từ cọc $$B$$ sang cọc $$C$$). Bài toán cho với $$k + 1$$ đĩa cuối cùng đã được giải.

Thuật giải đệ qui bài toán Tháp Hà Nội có thể phát biểu như sau:

- Nếu $$n = 1$$ hoặc $$n = 2$$ thì bài toán giải được ngay.
- Giả sử đã biết cách giải bài toán với $$n - 1$$ đĩa. Giải bài toán cho $$n$$ đĩa như sau:
  1. Chuyển $$n - 1$$ đĩa trên cùng từ cọc $$A$$ sang cọc $$B$$ (theo giả thiết đã biết cách giải).
  2. Chuyển đĩa thứ $$n$$ (dưới cùng trên cọc $$A$$) từ cọc $$A$$ sang cọc $$C$$ (Bài toán 1 đĩa).
  3. Chuyển $$n - 1$$ đĩa từ cọc $$B$$ sang cọc $$C$$ (theo giả thiết đã biết cách giải).

Như vậy, lời giải bài toán rất đơn giản: giải bài toán $$n$$ đĩa được đưa về bài toán $$n - 1$$ đĩa và bài toán một đĩa.

Thuật giải đệ qui (có quan hệ mật thiết với phép qui nạp và công thức truy hồi trong toán học) được áp dụng để giải rất nhiều bài toán. Thí dụ, bài toán Josephus, bài toán tính số Fibonacci,...

Kí hiệu $$L(n)$$ là số lần chuyển đĩa tối ưu trong bài toán Tháp Hà Nội với $$n$$ đĩa và ba cọc. Khi ấy, để chuyển $$n$$ đĩa từ cọc $$A$$ sang cọc $$C$$, trước tiên ta phải chuyển $$n - 1$$ đĩa trên cùng (các đĩa nhỏ) từ cọc $$A$$ sang cọc $$B$$, sau đó chuyển đĩa thứ $$n$$ từ cọc $$A$$ sang cọc $$C$$. Cuối cùng, lại chuyển $$n - 1$$ đĩa từ cọc $$B$$ sang cọc $$C$$. Ta có:

$$L(1) = 1; \qquad L(2) = 3; \qquad L(n) = L(n - 1) + L(1) + L(n - 1) = 2L(n - 1) + 1.$$

Theo qui nạp, ta dễ dàng chứng minh được $$L(n) = 2^n - 1$$.

Giả sử công thức $$L(n) = 2^n - 1$$ đã được chứng minh cho mọi $$n < m$$. Ta có

$$L(m) = 2L(m - 1) + 1 = 2(2^{m-1} - 1) + 1 = 2^m - 1.$$

Vậy công thức $$L(n) = 2^n - 1$$ được chứng minh với mọi $$n$$.

Theo công thức trên, thuật toán Hà Nội là thuật toán có thời gian mũ. Một điều thú vị là dãy $$L(n) = 2^n - 1$$ chính là dãy số Mersenne.

Giả sử mỗi lần chuyển 1 đĩa hết thời gian 1 giây. Nếu có 64 đĩa thì thời gian chuyển hết 64 đĩa là

$$2^{64} - 1 = 18\,446\,744\,073\,709\,551\,615 \text{ giây} \approx 5 \text{ tỉ năm}.$$

Như vậy, thế giới mà thần Brahma sáng tạo ra tồn tại đủ lâu, một thời gian khoảng 5 tỉ năm!

Thuật toán đệ qui giải bài toán Tháp Hà Nội nêu trên là thuật toán tối ưu (số lần chuyển đĩa ít nhất). Có lẽ không ai nghĩ đến việc chứng minh "điều hiển nhiên" là số $$L(n) = 2^n - 1$$ là số bước chuyển tối ưu (ít nhất). Chỉ đến năm 1981, Derick Wood [38] mới chỉ ra rằng $$L(n) = 2^n - 1$$ thật sự là số bước chuyển tối ưu và qui tắc chuyển tối ưu (như đã trình bày ở trên) là duy nhất.

Nếu sử dụng máy tính thực hiện chương trình đệ qui với tốc độ 1 triệu phép toán/giây thì cũng phải mất thời gian chạy máy là:

$$(2^{64} - 1) : 1\,000\,000 \approx 50\,000 \text{ năm}.$$

Như vậy bài toán Tháp Hà Nội, mặc dù có thuật giải đơn giản và tối ưu, nhưng không giải được trong thời gian thực.

Ta còn có thể minh họa lời giải bài toán theo cách khác như sau. Cho ba cọc và $$n$$ đĩa. Kí hiệu dãy $$S_i = \{a_k\}$$, $$i = 1, \dots, n$$ là chỉ số của các đĩa cần phải chuyển tại bước thứ $$k$$. Dãy $$S_i = \{a_k\}$$ này được xây dựng theo thuật giải đệ qui đơn giản bắt đầu với $$S_1 = \{1\}$$ cho một đĩa và theo công thức truy hồi $$S_n = \{S_{n-1}, n, S_{n-1}\}$$. Bảng dưới đây chỉ ra cách xây dựng dãy $$S_n$$ cho các giá trị $$n = 1, 2, 3, 4$$.

| $$n$$ | $$S_n$$ |
| :---: | :--- |
| $$1$$ | $$1$$ |
| $$2$$ | $$1, 2, 1$$ |
| $$3$$ | $$1, 2, 1, 3, 1, 2, 1$$ |
| $$4$$ | $$1, 2, 1, 3, 1, 2, 1, 4, 1, 2, 1, 3, 1, 2, 1$$ |

Ta thấy dãy số $$S_n$$ có tính chất đối xứng và lồng nhau. Số ở giữa bao giờ cũng là $$n$$, chính là số đĩa. Dãy $$S_{n-1}$$ lại có số ở giữa chính là $$n - 1$$. Các số $$a_i$$ (nhận giá trị từ $$1$$ đến $$n$$) trong dãy $$S_n$$ tương ứng với chỉ số của đĩa được chuyển.

---

### 2.2. Giải bài toán Tháp Hà Nội bằng biểu diễn trong hệ đếm cơ số 2

Bằng cách chia cho 2, một số tự nhiên bất kì có thể biểu diễn dưới dạng tổng các lũy thừa của 2 với các hệ số bằng 1 hoặc 0. Thí dụ,

$$\begin{aligned}
2023 &= 2^{10} + 2^9 + 2^8 + 2^7 + 2^6 + 2^5 + 2^2 + 2 + 1 \\
&= 1 \cdot 2^{10} + 1 \cdot 2^9 + 1 \cdot 2^8 + 1 \cdot 2^7 + 1 \cdot 2^6 + 1 \cdot 2^5 + 0 \cdot 2^4 + 0 \cdot 2^3 + 1 \cdot 2^2 + 1 \cdot 2^1 + 1 \cdot 2^0 = (11111100111)_2.
\end{aligned}$$

Như vậy, nếu chọn 2 làm cơ số trong *hệ đếm cơ số 2* thì mọi số tự nhiên đều có thể biểu diễn dưới dạng hệ đếm cơ số 2 với các hệ số 1 và 0. Các hệ số trong phân tích số đã cho dưới dạng lũy thừa của 2 được gọi là các *chữ số* của nó và số đã cho được biểu diễn trong hệ đếm theo vị trí, tương tự như trong hệ đếm cơ số 10. Thí dụ (chỉ số dưới biểu thị cơ số):

$$2023_{10} = (11111100111)_2.$$

Sau này, để cho gọn, nhiều khi ta sẽ không viết chỉ số cơ số 2 dưới số đã cho.

Ta có thể sử dụng hệ đếm cơ số 2 để giải bài toán Tháp Hà Nội cho ba cọc với $$n$$ đĩa như sau. Để dễ hiểu, trước tiên ta xem xét trường hợp bài toán Tháp Hà Nội với ba cọc và hai, ba, bốn đĩa hoặc năm đĩa.

#### Giải bài toán Tháp Hà Nội với hai đĩa nhờ hệ đếm cơ số 2

- **Bước 0:** Hai đĩa ở cọc $$A$$, kí hiệu là $$(00)_2$$.
- **Bước 1:** Chuyển đĩa số 1 từ cọc $$A$$ sang cọc trống $$B$$, kí hiệu là $$(01)_2$$. Chữ số 1 ở cuối biểu thị đĩa trên cùng (đĩa số 1) đã được chuyển, $$(01)_2 = 1_{10}$$.

![Hình 2.2.1. Giải bài toán 2 đĩa bằng hệ cơ số 2](/public/epsilon/so-24/figures/fig04-5.svg)

- **Bước 2:** Chuyển đĩa số 2 từ cọc $$A$$ sang cọc trống $$C$$, kí hiệu là $$(10)_2$$. Chữ số 1 thứ hai biểu thị đĩa thứ hai đã được chuyển sang cọc $$C$$, $$(10)_2 = 2_{10}$$. Chữ số 1 khác chữ số 0 biểu thị hai đĩa ở hai cọc khác nhau (cọc $$B$$ và cọc $$C$$). Để được $$(10)_2 = 2_{10}$$ ta chỉ cần cộng thêm 1 vào $$(01)_2 = 1_{10}$$: $$(01)_2 + 1_2 = (10)_2 = 2_{10}$$.
- **Bước 3:** Chuyển đĩa số 1 từ cọc $$B$$ sang cọc $$C$$, kí hiệu là $$(11)_2$$. Chữ số 1 thứ hai (bên trái) biểu thị đĩa thứ hai đã được chuyển. Hai chữ số 1 biểu thị hai đĩa ở trên cùng một cọc (đĩa thứ hai chồng lên đĩa thứ nhất, và cần 3 lần chuyển: $$(10)_2 + 1_2 = (11)_2 = 3_{10}$$).

#### Giải bài toán Tháp Hà Nội với ba đĩa nhờ hệ đếm cơ số 2

- **Bước 0:** Ba đĩa ở cọc $$A$$, kí hiệu là $$(000)_2$$.
- **Bước 1:** Chuyển đĩa số 1 từ cọc $$A$$ sang cọc trống $$C$$, kí hiệu là $$(001)_2$$. Chữ số 1 ở vị trí thứ nhất (từ bên phải) biểu thị đĩa trên cùng (đĩa số 1) đã được chuyển từ cọc $$A$$ sang cọc $$C$$, $$(001)_2 = 1_{10}$$.
- **Bước 2:** Chuyển đĩa số 2 từ cọc $$A$$ sang cọc trống $$B$$, kí hiệu là $$(010)_2$$. Để được số $$(010)_2$$ ta chỉ cần cộng 1 (trong hệ đếm cơ số 2) vào số $$(001)_2$$: $$(001)_2 + 1_2 = (010)_2$$. Chữ số 1 ở vị trí thứ hai biểu thị đĩa thứ hai đã được chuyển từ cọc $$A$$ sang cọc $$B$$, $$(010)_2 = 2_{10}$$. Ba chữ số $$00, 01, 10$$ (ở bên phải) trong biểu diễn $$(000)_2, (001)_2 = 1_{10}, (010)_2$$ biểu thị ba đĩa ở ba cọc khác nhau.
- **Bước 3:** Chuyển đĩa số 1 từ cọc $$C$$ sang cọc $$B$$, kí hiệu là $$(011)_2$$ (cộng 1 trong hệ đếm cơ số 2 vào số $$(010)_2$$: $$(010)_2 + 1_2 = (011)_2$$). Chữ số 1 ở vị trí thứ nhất (bên phải, khác với chữ số 0 trong $$(010)_2$$ ở bước 2) biểu thị đĩa số 1 đã được chuyển từ cọc $$C$$ sang cọc $$B$$. Cần 3 bước chuyển: $$(011)_2 = 3_{10}$$. Ba chữ số $$0, 1, 1$$ biểu thị hai đĩa nhỏ ở trên cùng cọc $$B$$ (đĩa thứ hai chồng lên đĩa thứ nhất), đĩa lớn ở cọc khác (cọc $$A$$). Cọc $$C$$ trống.

![Hình 2.2.2. Giải bài toán 3 đĩa bằng hệ cơ số 2](/public/epsilon/so-24/figures/fig04-6.svg)

- **Bước 4:** Chuyển đĩa số 3 từ cọc $$A$$ sang cọc $$C$$, kí hiệu là $$(100)_2$$ (cộng 1 trong hệ đếm cơ số 2 vào số $$(011)_2$$: $$(011)_2 + 1_2 = (100)_2$$). Chữ số 1 ở vị trí thứ ba (từ bên phải, khác với chữ số 0 trong $$(011)_2$$ ở bước 3) biểu thị đĩa số 3 đã được chuyển. Ba chữ số $$1, 0, 0$$ biểu thị hai đĩa nhỏ ở trên cùng một cọc $$B$$ và không chuyển, đĩa lớn ở cọc khác (cọc $$C$$). Cọc $$A$$ trống. Số lần chuyển: $$(100)_2 = 4_{10}$$.
- **Bước 5:** Chuyển đĩa số 1 từ cọc $$B$$ sang cọc $$A$$, kí hiệu là $$(101)_2$$ (cộng 1 trong hệ đếm cơ số 2 vào số $$(100)_2$$: $$(100)_2 + 1_2 = (101)_2$$). Chữ số 1 ở vị trí thứ nhất (khác với chữ số 0 trong $$(100)_2$$ ở bước 4) biểu thị đĩa số 1 đã được chuyển sang cọc thứ nhất. Số lần chuyển là 5: $$(101)_2 = 5_{10}$$.
- **Bước 6:** Chuyển đĩa số 2 từ cọc $$B$$ sang cọc $$C$$, kí hiệu là $$(110)_2$$ (cộng 1 trong hệ đếm cơ số 2 vào số $$(101)_2$$: $$(101)_2 + 1_2 = (110)_2$$). Chữ số 1 ở vị trí giữa (khác số 0 trong $$(101)_2$$ ở Bước 5) biểu thị đĩa số 2 đã được chuyển. Số lần đĩa đã chuyển là 6: $$(110)_2 = 6_{10}$$.
- **Bước 7:** Chuyển đĩa 1 từ cọc $$A$$ sang cọc $$C$$ (chồng lên đĩa 2): $$(110)_2 + 1_2 = (111)_2$$. Số lần đĩa đã chuyển là 7: $$(111)_2 = 7_{10}$$. Kết thúc. Tháp mới ba tầng đã được xây trên cọc $$C$$ sau 7 lần chuyển.

#### Giải bài toán Tháp Hà Nội với bốn đĩa nhờ hệ đếm cơ số 2

Số lần chuyển cần thiết trong bài toán ba cọc với bốn đĩa là $$2^4 - 1 = 15$$. Kí hiệu các cọc là cọc $$A$$ (cọc nguồn chứa 4 đĩa), cọc $$B$$ và cọc $$C$$, các đĩa là 1, 2, 3, 4 theo thứ tự từ nhỏ đến lớn. Biểu thị vị trí ban đầu, khi tất cả bốn đĩa ở cọc $$A$$ là số $$(0000)_2$$ có bốn chữ số 0.

- **Bước 1:** Chuyển đĩa số 1 từ cọc $$A$$ sang cọc trống $$B$$, kí hiệu là $$(0001)_2$$. Số 1 bên phải biểu thị đĩa số 1 trên cùng đã được chuyển (sang cọc trống $$B$$).
- **Bước 2:** Chuyển đĩa số 2 từ cọc $$A$$ sang cọc trống $$C$$, kí hiệu bởi $$(0010)_2$$. Số 1 ở vị trí thứ hai (tính từ bên phải) biểu thị đĩa số 2 được chuyển (sang cọc trống $$C$$). Hai chữ số 1 và 0 ở vị trí cuối biểu thị hai đĩa được đặt lên hai cọc khác nhau.
- **Bước 3:** Chuyển đĩa số 1 từ cọc $$B$$ sang cọc $$C$$, kí hiệu bởi $$(0011)_2$$. Cọc $$B$$ trống. Số $$(0010)_2$$ ở bước trên trở thành số $$(0011)_2$$, biểu thị đĩa số 1 đã được chuyển. Hai số 11 cuối cùng biểu thị đĩa 1 được đặt chồng lên đĩa số 2 trên cọc $$C$$.

![Hình 2.2.3. Giải bài toán 4 đĩa bằng hệ cơ số 2](/public/epsilon/so-24/figures/fig04-7.svg)

- **Bước 4:** Chuyển đĩa số 3 từ cọc $$A$$ sang cọc trống $$B$$, kí hiệu bởi $$(0100)_2$$. Số 1 ở vị trí thứ ba (khác với số 0 trong $$(0011)_2$$ ở bước 3) biểu thị đĩa số 3 đã được chuyển. Ba số 100 ở vị trí cuối cùng biểu thị đĩa số 3 không nằm trên cùng cọc với hai đĩa đầu tiên.
- **Bước 5:** Đưa đĩa số 1 từ cọc $$C$$ sang cọc $$A$$, kí hiệu bởi $$(0101)_2$$. Từ $$(0100)_2$$ ở Bước 4 thành $$(0101)_2$$ biểu thị đĩa số 1 đã được chuyển. Ba số 101 cuối cùng biểu thị ba đĩa nhỏ nhất ở trên ba cọc khác nhau.
- **Bước 6:** Đưa đĩa số 2 từ cọc $$C$$ sang cọc $$B$$, kí hiệu bởi $$(0110)_2$$. Cọc $$C$$ trống. Ba số 110 cuối cùng biểu thị hai đĩa số ba và số 2 trên cùng một cọc.
- **Bước 7:** Đưa đĩa số 1 từ cọc $$A$$ sang cọc $$B$$, kí hiệu bởi $$(0111)_2$$. Ba số 111 ở vị trí cuối cùng biểu thị ba đĩa trên cùng một cọc (cọc $$B$$). Như vậy ta đã giải xong bài toán ba đĩa.
- **Bước 8:** Đưa đĩa số 4 từ cọc $$A$$ sang cọc $$C$$, kí hiệu bởi $$(1000)_2$$. Cọc $$A$$ trống. Số 1000 biểu thị đĩa số 4 không trên cùng cọc với ba đĩa nhỏ.
- **Bước 9:** Đưa đĩa số 1 từ cọc $$B$$ sang cọc $$C$$, kí hiệu bởi $$(1001)_2$$. Số 1001 biểu thị đĩa số 1 và đĩa số 4 trên cùng một cọc.
- **Bước 10:** Đưa đĩa số 2 từ cọc $$B$$ sang cọc $$A$$, kí hiệu bởi $$(1010)_2$$.
- **Bước 11:** Đưa đĩa số 1 từ cọc $$C$$ sang cọc $$A$$, kí hiệu bởi $$(1011)_2$$.
- **Bước 12:** Đưa đĩa số 3 từ cọc $$B$$ sang cọc $$C$$, kí hiệu bởi $$(1100)_2$$.
- **Bước 13:** Đưa đĩa số 1 từ cọc $$A$$ sang cọc $$B$$, kí hiệu bởi $$(1101)_2$$.
- **Bước 14:** Đưa đĩa số 2 từ cọc $$A$$ sang cọc $$C$$, kí hiệu bởi $$(1110)_2$$.
- **Bước 15:** Đưa đĩa số 1 từ cọc $$B$$ sang cọc $$C$$, kí hiệu bởi $$(1111)_2$$. Ba số 111 ở vị trí cuối cùng biểu thị ba đĩa cùng nằm trên một cọc. Kết thúc trò chơi.

| Bước | Cơ số 2 | Giải thích |
| :---: | :---: | :--- |
| 1 | `0001` | Đưa đĩa số 1 từ cọc $$A$$ sang cọc trống $$B$$. |
| 2 | `0010` | Đưa đĩa 2 từ cọc $$A$$ sang cọc trống $$C$$. |
| 3 | `0011` | Đưa đĩa 1 từ cọc $$B$$ lên trên đĩa 2 trên $$C$$, cọc $$B$$ trống. |
| 4 | `0100` | Đưa đĩa 3 từ cọc $$A$$ lên cọc trống $$B$$. |
| 5 | `0101` | Đĩa 1 từ $$C$$ sang $$A$$ (KHÔNG chồng lên đĩa 3 của $$B$$). |
| 6 | `0110` | Đĩa 2 từ $$C$$ lên trên đĩa 3 của cọc $$B$$ (cọc $$C$$ trống). |
| 7 | `0111` | Đưa đĩa 1 từ cọc $$A$$ lên trên đĩa 2 của cọc $$B$$. |
| 8 | `1000` | Đưa đĩa 4 từ cọc $$A$$ sang cọc trống $$C$$. |
| 9 | `1001` | Đĩa 1 từ cọc $$B$$ lên trên đĩa 4 của cọc $$C$$. |
| 10 | `1010` | Đĩa 2 từ $$B$$ sang $$A$$ (KHÔNG chồng lên đĩa 4 của $$C$$). |
| 11 | `1011` | Đưa đĩa 1 từ cọc $$C$$ lên trên đĩa 2 của cọc $$A$$. |
| 12 | `1100` | Đĩa 3 từ cọc $$B$$ lên trên đĩa 4 của $$C$$ (cọc $$B$$ trống). |
| 13 | `1101` | Đĩa 1 từ $$A$$ sang $$B$$ (KHÔNG chồng lên đĩa 3 của $$C$$). |
| 14 | `1110` | Đưa đĩa 2 từ cọc $$A$$ lên trên đĩa 3 của cọc $$C$$. |
| 15 | `1111` | Đưa đĩa 1 từ cọc $$B$$ lên trên đĩa 2 của $$C$$. |

#### Giải bài toán Tháp Hà Nội với năm đĩa nhờ hệ đếm cơ số 2

Số lần chuyển cần thiết trong bài toán ba cọc với năm đĩa là $$2^5 - 1 = 31$$. Kí hiệu các cọc là cọc $$A$$ (cọc nguồn chứa 5 đĩa), cọc $$B$$ và cọc $$C$$; các đĩa được kí hiệu là 1, 2, 3, 4, 5 theo thứ tự từ nhỏ đến lớn.

| Bước | Cơ số 2 | Giải thích |
| :---: | :---: | :--- |
| 1 | `00001` | Đưa đĩa số 1 từ cọc $$A$$ sang cọc trống $$B$$. |
| 2 | `00010` | Đưa đĩa 2 từ cọc $$A$$ sang cọc trống $$C$$. |
| 3 | `00011` | Đưa đĩa 1 từ cọc $$B$$ lên trên đĩa 2 của $$C$$, cọc $$B$$ trống. |
| 4 | `00100` | Đưa đĩa 3 từ cọc $$A$$ lên cọc trống $$B$$. |
| 5 | `00101` | Đĩa 1 từ $$C$$ sang $$A$$ (KHÔNG chồng lên đĩa 3 của $$B$$). |
| 6 | `00110` | Đĩa 2 từ $$C$$ lên trên đĩa 3 của cọc $$B$$ (cọc $$C$$ trống). |
| 7 | `00111` | Đưa đĩa 1 từ cọc $$A$$ lên trên đĩa 2 của cọc $$B$$. |
| 8 | `01000` | Đưa đĩa 4 từ cọc $$A$$ sang cọc trống $$C$$. |
| 9 | `01001` | Đĩa 1 từ cọc $$B$$ lên trên đĩa 4 của cọc $$C$$. |
| 10 | `01010` | Đĩa 2 từ $$B$$ sang $$A$$ (KHÔNG chồng lên đĩa 4 của $$C$$). |
| 11 | `01011` | Đưa đĩa 1 từ cọc $$C$$ lên trên đĩa 2 của cọc $$A$$. |
| 12 | `01100` | Đĩa 3 từ cọc $$B$$ lên trên đĩa 4 của $$C$$ (cọc $$B$$ trống). |
| 13 | `01101` | Đĩa 1 từ $$A$$ sang $$B$$ (KHÔNG chồng lên đĩa 3 của $$C$$). |
| 14 | `01110` | Đưa đĩa 2 từ cọc $$A$$ lên trên đĩa 3 của cọc $$C$$. |
| 15 | `01111` | Đĩa 1 từ cọc $$B$$ lên trên đĩa 2 của $$C$$ (cọc $$B$$ trống). |
| 16 | `10000` | Đưa đĩa 5 từ cọc $$A$$ sang cọc trống $$B$$ (cọc $$A$$ trống). |
| 17 | `10001` | Đĩa 1 từ cọc $$C$$ sang $$A$$ (KHÔNG chồng lên đĩa 5). |
| 18 | `10010` | Đĩa 2 từ cọc $$C$$ lên trên đĩa 5 của cọc $$B$$. |
| 19 | `10011` | Đĩa 1 từ cọc $$A$$ lên trên đĩa 2 của $$B$$ (cọc $$A$$ trống). |
| 20 | `10100` | Đĩa 3 từ cọc $$C$$ sang $$A$$ (KHÔNG chồng lên đĩa 5). |
| 21 | `10101` | Đĩa 1 từ cọc $$B$$ sang $$C$$ (KHÔNG chồng lên đĩa 3). |
| 22 | `10110` | Đưa đĩa 2 từ cọc $$B$$ lên trên đĩa 3 của cọc $$A$$. |
| 23 | `10111` | Đưa đĩa 1 từ cọc $$C$$ lên trên đĩa 2 của cọc $$A$$. |
| 24 | `11000` | Đĩa 4 từ cọc $$C$$ lên trên đĩa 5 của cọc $$B$$ ($$C$$ trống). |
| 25 | `11001` | Đưa đĩa 1 từ cọc $$A$$ lên trên đĩa 4 của cọc $$B$$. |
| 26 | `11010` | Đĩa 2 từ cọc $$A$$ sang cọc $$C$$ (KHÔNG chồng lên 4). |
| 27 | `11011` | Đưa đĩa 1 từ cọc $$B$$ lên trên đĩa 2 của cọc $$C$$. |
| 28 | `11100` | Đưa đĩa 3 từ cọc $$A$$ lên trên đĩa 4 của $$B$$ ($$A$$ trống). |
| 29 | `11101` | Đưa đĩa 1 từ cọc $$C$$ sang $$A$$ (KHÔNG chồng lên 3). |
| 30 | `11110` | Đưa đĩa 2 từ cọc $$C$$ lên trên đĩa 3 của cọc $$B$$. |
| 31 | `11111` | Đưa đĩa 1 từ cọc $$A$$ lên trên đĩa 2 của cọc $$B$$. Kết thúc. |

#### Tiểu kết

Các ví dụ trên (bài toán ba cọc với bốn hoặc với năm đĩa) cho thấy: Các vị trí đĩa có thể hoàn toàn xác định được trực tiếp từ biểu diễn cơ số 2 của số thứ tự di chuyển (viết trong hệ đếm cơ số 2 với một chữ số cho mỗi đĩa), trong đó các dãy chữ số 1 và các dãy chữ số 0 tượng trưng cho dãy các đĩa liền nhau trên cùng một cọc, và mỗi khi chữ số có thay đổi thì đĩa kế tiếp sẽ dời sang trái hay phải một cọc (hay chuyển sang cọc ngoài cùng phía đối diện). Ta có qui tắc sau:

Dãy bit (dãy chữ số trong cơ số 2) được đọc từ trái sang phải, và mỗi bit (mỗi chữ số) có thể được sử dụng để xác định vị trí của đĩa tương ứng. Bit với cùng giá trị như bước trước có nghĩa là đĩa tương ứng được xếp chồng lên đỉnh của đĩa trước trên cùng một cọc. Bit với giá trị khác trước nghĩa là đĩa tương ứng có vị trí bên trái hoặc bên phải của đĩa trước. Để xác định vị trí bên phải hay bên trái ta phải theo qui tắc sau:

1. Giả thiết cọc đích nằm bên trái và cọc nguồn nằm bên phải.
2. Cũng giả thiết "wrapping" (bao bọc): cọc phải được tính như là cọc "trái" của cọc trái và ngược lại.
3. Giả sử $$k$$ là số đĩa lớn nhất nằm trên cùng một cọc như là đĩa đầu tiên lớn nhất của nó và thêm 1 nếu đĩa lớn nhất trên cọc trái. Nếu $$n$$ chẵn, đĩa sẽ được đặt trên một cọc bên trái, nếu $$n$$ lẻ, đĩa được đặt lên một cọc bên phải.

Chữ số ở vị trí đầu (bên trái) đại diện cho đĩa lớn nhất và nếu là chữ số 0 thì có nghĩa là đĩa lớn nhất không dời khỏi cọc xuất phát và ngược lại. Chữ số 1 từ bên phải của số trong cơ số 2 biểu thị đĩa đã được chuyển. Nếu không có chữ số 1 nào khác trong số đã cho trong cơ số 2, tức là số có dạng $$0\dots 01_2$$, thì nghĩa là đĩa đã được chuyển từ cọc $$A$$ sang cọc trống. Chữ số 1 thứ hai từ bên phải biểu thị vị trí của cọc mà đĩa được chuyển đến. Nếu không có đĩa nào hoặc có một số chẵn các chữ số 0 giữa hai chữ số 1 (hai chữ số 1 đầu tiên từ bên phải), thì đĩa được đặt lên trên đĩa to hơn nó. Nếu số chữ số 0 giữa hai chữ số 1 là lẻ thì nghĩa là đĩa đang chuyển KHÔNG đặt lên trên đĩa to hơn (mà đặt ở cọc khác). Các chữ số 1 và 0 luân phiên bên dưới các chữ số của một bước chuyển cho phép biết được di chuyển theo một chiều khi nó hợp với chữ số của bước chuyển tại nơi chữ số thay đổi và theo chiều kia khi nó không hợp với chữ số của bước chuyển.

Thí dụ, với số đĩa là 8:

- **Bước 0:** $$(00000000)_2$$: Đĩa lớn nhất là 0, do đó nó nằm trên cọc trái (cọc nguồn). Mọi đĩa khác cũng là 0, do đó chúng được đặt lên trên đĩa lớn nhất. Và mọi đĩa đều nằm trên cọc nguồn.
- **Bước $$11011000_2$$:** Đĩa lớn nhất là 1, do đó nó nằm trên cọc phải (cọc đích). Đĩa thứ hai cũng là 1, do đó nó nằm trên đĩa lớn nhất, trên cọc phải. Đĩa thứ ba là 0, do đó nó nằm trên cọc khác. Bởi vì 3 là số lẻ nên nó nằm trên một cọc phía bên phải, nghĩa là trên cọc trái. Đĩa thứ tư là 1 nên nó nằm trên cọc khác. Vì 4 là chẵn nên nó nằm trên một cọc về bên trái, nghĩa là cọc phải. Đĩa thứ năm cũng là 1, do đó nó nằm bên trên đĩa thứ tư, trên cọc phải. Đĩa thứ 6 là 0, do đó nó nằm trên cọc khác. Do 6 là chẵn nên đĩa nằm trên cọc về bên trái, nghĩa là cọc giữa. Đĩa thứ 7 và đĩa thứ 8 cũng là 0, do đó nó nằm trên đĩa số 6, trên cọc giữa.
- **Bước $$2^8 - 1 = 11111111_2$$:** Đĩa lớn nhất là 1, do đó nó nằm trên cọc phải (cọc đích). Mọi đĩa khác cũng là 1, do đó chúng được đặt lên trên đĩa lớn nhất. Vậy mọi đĩa nằm trên cọc đích và trò chơi kết thúc.

Như vậy, ta có thể giải bài toán Tháp Hà Nội nhờ sử dụng hệ đếm cơ số 2.

---

### 2.3. Đồ thị Hà Nội

#### 2.3.1. Đồ thị Hà Nội

Người bắt đầu chơi Trò chơi Tháp Hà Nội thường rất hay bị mắc lỗi trong khi chuyển các đĩa từ cọc nguồn sang cọc đích (bước chuyển sai, lặp lại các bước đã chuyển,...). Điều này dẫn đến lời giải không tối ưu. Quan sát này dẫn đến một loạt những câu hỏi thú vị:

1. Cấu hình nào của các đĩa có thể nhận được từ cấu hình ban đầu sau một số bước chuyển hợp lệ?
2. Có cách nào hữu hiệu để nhận biết cấu hình đang xét là một trong các cấu hình nằm trên con đường tối ưu chuyển các đĩa từ cọc nguồn sang cọc đích?
3. Có thuật toán xác định các bước chuyển tối ưu từ một cấu hình hợp lệ bất kì về cọc đích hoặc về một cấu hình hợp lệ khác?

Để giải các bài toán này, ta sẽ sử dụng ngôn ngữ đồ thị. Phương pháp đồ thị giải bài toán Tháp Hà Nội được nghiên cứu tương đối cơ bản và chi tiết trong [7] (và [28]). Mục này trình bày nội dung đó.

Đánh số các cọc là $$A, B, C$$ (hay $$0, 1, 2$$) và các đĩa, bắt đầu từ đĩa nhỏ nhất, theo thứ tự là $$0, 1, 2, \dots, n - 1$$. Một cách sắp xếp các đĩa trên ba cọc được gọi là một *cấu hình* (a configuration). Cấu hình được gọi là *hợp lệ* (legal) nếu không có đĩa to nào nằm trên đĩa nhỏ hơn. Một cấu hình hợp lệ sẽ tương ứng với một chuỗi $$n$$-bit $$a_{n-1}\dots a_1 a_0$$ cơ số 3, trong đó $$a_i \in \{0, 1, 2\}$$ và $$a_i = j$$ nếu đĩa $$i$$ nằm trên cọc $$j$$. Đĩa lớn nhất tương ứng với bit bên trái nhất (leftmost).

Bởi vì một tập các đĩa có thể được đặt trên các cọc chỉ bởi một cách nào đó và bởi vì có tất cả $$3^n$$ chuỗi cơ số 3 nên ta cũng có tất cả $$3^n$$ cấu hình hợp lệ trong bài toán Tháp Hà Nội ba cọc với $$n$$ đĩa. Tập tất cả các chuỗi $$n$$-bit cơ số 3 tạo thành một không gian vectơ $$V_n$$ trên $$\mathbb{Z}_3$$ với phép toán nhân với vô hướng và phép cộng bit modulo 3. Ta sẽ khai thác cấu trúc của không gian vectơ $$n$$ chiều này thông qua đẳng cấu của nó với $$\mathbb{Z}_3^n$$.

Bây giờ, ta xây dựng đồ thị $$H_n$$ với các đỉnh được đánh số bởi chuỗi $$n$$-bit cơ số 3 ứng với các cấu hình hợp lệ trong Tháp Hà Nội với $$n$$ đĩa mà hai đỉnh được gọi là kề nhau nếu một đỉnh có thể nhận được từ một đỉnh khác bởi một phép chuyển hợp lệ. Đồ thị $$H_n$$ (lần đầu tiên nghiên cứu trong [30]) còn được gọi là *đồ thị không gian trạng thái*. Ta sẽ gọi đồ thị này là *Đồ thị Hà Nội* (Hanoi graph).

![Hình 2.3.1. Đồ thị Hà Nội H_3](/public/epsilon/so-24/figures/fig04-8.svg)

Trước khi khảo sát một số tính chất của đồ thị $$H_n$$, ta cần một số kí hiệu và thỏa thuận. Ta sẽ đồng nhất đỉnh với nhãn (label) của nó. Các chuỗi hằng $$00\dots 0$$, $$11\dots 1$$ và $$22\dots 2$$ với $$k$$ bit đồng nhất sẽ được kí hiệu tương ứng là $$0^k$$, $$1^k$$ và $$2^k$$ (hoặc $$0_k, 1_k, 2_k$$). Nếu $$k = n$$ thì ta viết đơn giản là $$\mathbf{0}, \mathbf{1}, \mathbf{2}$$. Ta cũng sẽ gọi các đỉnh này là các *đỉnh góc* (corner vertices). Mỗi đỉnh này tương ứng với một *cấu hình hoàn hảo* (perfect configuration) của Tháp Hà Nội: Tất cả các đĩa đều nằm trên một cọc theo đúng thứ tự đĩa bé ở trên. Để cho tiện, thỉnh thoảng ta cũng bỏ đi những số 0 đứng đằng trước trong chuỗi. Thí dụ, $$00012$$ ta sẽ viết đơn giản là $$12$$ nếu ta biết $$n = 5$$. Với $$i \in \{0, 1, 2\}$$ ta sẽ kí hiệu $$[i]$$ là tập tất cả các đỉnh/các chuỗi mà bit đầu tiên (bit ở vị trí trái nhất) là $$i$$. Nghĩa là, $$[i]$$ là tập tất cả các đỉnh mà cấu hình tương ứng của Tháp Hà Nội có đĩa lớn nhất nằm trên cọc thứ $$i$$. Ta cũng sẽ kí hiệu $$[0], [1], [2]$$ như là những *khối* (blocks) của $$H_n$$ và để cho tiện, ta sẽ vẽ các khối này theo chiều kim đồng hồ (xem Hình 2.3.1 và Hình 2.3.2).

![Hình 2.3.2. Ba khối [0], [1], [2] của đồ thị H_3](/public/epsilon/so-24/figures/fig04-9.svg)

Ta thấy rằng, mỗi khối của đồ thị $$H_n$$ đẳng cấu với $$H_{n-1}$$ (Hình 2.3.2) và chỉ có duy nhất một cạnh nối các khối phân biệt. Thí dụ, cạnh duy nhất nối khối $$[1]$$ và khối $$[2]$$ là cạnh nối đỉnh $$10^{n-1}$$ với đỉnh $$20^{n-1}$$ (xem Hình 2.3.1 cho $$n = 3$$). Điều này có nghĩa là chỉ có một con đường duy nhất chuyển đĩa lớn nhất khi tất cả các đĩa nhỏ hơn đã nằm trên một cọc khác. Quan sát này chỉ ra rằng $$H_n$$ có thể được xây dựng theo thuật toán hồi qui và cho phép chúng ta chứng minh rất nhiều tính chất cơ bản của Trò chơi Tháp Hà Nội nhờ phép qui nạp toán học.

Trước tiên ta sẽ xem xét một số tính chất của đồ thị Hà Nội không dán nhãn (unlabelled version). Ta nhắc lại rằng một đồ thị là *2-liên thông* (biconnected) nếu giữa hai đỉnh bất kì luôn tồn tại tối thiểu hai đường đi rời nhau (hoặc không có đỉnh khớp). *Đường kính* của đồ thị là khoảng cách lớn nhất giữa hai đỉnh.

**Mệnh đề 2.3.1.** *Với mọi số nguyên dương $$n$$, $$H_n$$ là đồ thị Hamilton phẳng, 2-liên thông bậc $$3^n$$ (có $$3^n$$ đỉnh) và đường kính $$d_n = 2^n - 1$$ với đúng ba đỉnh bậc hai và mọi đỉnh khác bậc ba.*

Do mỗi khối của đồ thị $$H_n$$ đẳng cấu với $$H_{n-1}$$ nên nhiều tính chất của đồ thị $$H_n$$ được chứng minh nhờ qui nạp. Thí dụ, vì $$H_{n-1}$$ là đồ thị phẳng 2-liên thông nên mỗi khối của $$H_n$$ cũng là đồ thị phẳng 2-liên thông. Các khối này được nối với nhau bởi một cạnh duy nhất nên $$H_n$$ là đồ thị phẳng, 2-liên thông.

Nhận xét rằng đường kính của $$H_n$$ bằng số lần chuyển lớn nhất trong dãy chuyển tối thiểu giữa hai cấu hình hợp lệ bất kì trong Tháp Hà Nội với $$n$$ đĩa. Đánh giá trên $$2^n - 1$$ đã được chứng minh trong [28]. Công thức $$L(n) = 2^n - 1$$ cho thấy đánh giá trên $$2^n - 1$$ là đạt được. Do đó đường kính của đồ thị là $$d_n = 2^n - 1$$.

Để chứng minh $$H_n$$ là đồ thị Hamilton, ta cần Bổ đề sau.

**Bổ đề 2.3.1.** *Với mọi số nguyên dương $$n$$, tồn tại đường đi Hamilton trong $$H_n$$ giữa các cặp đỉnh góc phân biệt.*

*Chứng minh.* Không hạn chế tổng quát, ta có thể xét hai đỉnh góc phân biệt là đỉnh $$\mathbf{0}$$ và đỉnh $$\mathbf{1}$$. Với $$n = 1$$, kết quả là hiển nhiên. Giả sử kết quả đúng cho $$H_{n-1}$$, ta xét đồ thị $$H_n$$. Do mỗi khối của $$H_n$$ là một bản copy (đẳng cấu) với $$H_{n-1}$$, nên theo qui nạp, trong khối $$[0]$$, ta có thể tìm được đường Hamilton nối $$\mathbf{0} = 00^{n-1}$$ với $$01^{n-1}$$. Trong khối $$[2]$$, ta có thể tìm được đường Hamilton nối $$21^{n-1}$$ với $$20^{n-1}$$ và đường Hamilton nối $$10^{n-1}$$ với $$11^{n-1} = \mathbf{1}$$ trong khối $$[1]$$. Ghép ba đường này lại với nhau qua các cạnh nối $$01^{n-1} - 21^{n-1}$$ và $$20^{n-1} - 10^{n-1}$$, ta được đường Hamilton cần tìm trong đồ thị $$H_n$$ nối đỉnh $$\mathbf{0}$$ và đỉnh $$\mathbf{1}$$ (xem Hình 2.3.3).

Hoàn toàn tương tự Bổ đề, ta có thể chứng minh đồ thị $$H_n$$ là đồ thị Hamilton: Theo Bổ đề, trong khối $$[0]$$, ta có thể xây dựng được đường Hamilton nối $$\mathbf{0} = 00^{n-1}$$ với $$02^{n-1}$$ (hoặc từ $$01^{n-1}$$ tới $$02^{n-1}$$). Trong khối $$[1]$$, ta có thể tìm được đường Hamilton nối $$12^{n-1}$$ với $$10^{n-1}$$ và đường Hamilton nối $$20^{n-1}$$ với $$21^{n-1}$$ trong khối $$[2]$$. Ghép ba đường này lại với nhau, ta được chu trình Hamilton cần tìm trong đồ thị $$H_n$$ (Hình 2.3.3).

![Hình 2.3.3. Đường đi Hamilton và chu trình Hamilton trong H_n](/public/epsilon/so-24/figures/fig04-10.svg)

#### 2.3.2. Tự đẳng cấu và đối xứng

Đồ thị Hà Nội $$H_n$$ có tính chất đối xứng bậc cao (mà ta có thể vẽ và mô tả được). Hơn nữa, nó cũng có tính đối xứng bậc cao như là một đối tượng hình học. Ta có thể mô tả những điều này một cách hiển minh qua ngôn ngữ các đỉnh dán nhãn của đồ thị.

Các tự đẳng cấu của $$H_n$$ là các song ánh bảo toàn tính liền kề (adjacency-preserving) của đồ thị vào chính nó. Dễ dàng thấy rằng ánh xạ này hoàn toàn được xác định bởi tác động của nó lên các đỉnh $$\mathbf{0}$$ và $$1 = 0^{n-1}1$$. Bởi vì có ba ảnh của $$\mathbf{0}$$ là $$\mathbf{0}, \mathbf{1}$$ và $$\mathbf{2}$$, và có hai khả năng ảnh của $$0^{n-1}1$$ cho mỗi ảnh này, nên ta có tất cả 6 tự đẳng cấu phân biệt của $$H_n$$. Xác định các tự đẳng cấu $$R$$ với $$R(\mathbf{0}) = \mathbf{1}$$, $$R(0^{n-1}1) = 1^{n-1}2$$ và $$F$$ với $$F(\mathbf{0}) = \mathbf{0}$$, $$F(0^{n-1}1) = 0^{n-1}2$$, dễ dàng kiểm tra được $$FR \neq RF$$. Thật vậy, ta có $$FR(\mathbf{0}) = F(\mathbf{1}) = \mathbf{2}$$, trong khi đó $$RF(\mathbf{0}) = R(\mathbf{0}) = \mathbf{1}$$. Do đó nhóm các tự đẳng cấu $$A(H_n)$$ của $$H_n$$ không phải là nhóm Abel và do đó $$A(H_n) \cong D_6$$ (hoặc $$D_3$$), trong đó $$D_6$$ là nhóm nhị diện bậc 6 (nhóm đối xứng của tam giác đều).

Nếu ta ánh xạ $$H_n$$ lên mặt phẳng bằng cách vẽ lưới các tam giác đều, thì $$D_6$$ tác động trên $$H_n$$ như là nhóm đối xứng với $$R$$ là phép quay và $$F$$ là phép phản xạ. Rõ ràng hơn, nếu $$x$$ là đỉnh của $$H_n$$ và ta đồng nhất $$x$$ với nhãn của nó, ta thấy rằng

$$R(x) = \mathbf{1} + x \quad \text{và} \quad F(x) = 2x$$

(kết quả của mọi phép toán được lấy theo phép tính bit modulo 3, hoặc tương đương, là các phép toán vectơ trên $$\mathbb{Z}_3^n$$).

Nhận xét rằng, theo ngôn ngữ cấu hình trong bài toán Tháp Hà Nội, $$R$$ tương ứng với cách dán nhãn quay vòng của ba cọc, trong khi đó $$F$$ tương ứng với việc đổi chỗ nhãn của cọc cuối và cọc trung gian.

Đồ thị Hà Nội là đồ thị dạng "đối xứng một phần", tức là chuyển động đối xứng trên từng khối. Bởi vì mỗi khối của $$H_n$$ là một bản copy của $$H_{n-1}$$, nên ta có thể ánh xạ một khối vào một khối khác nhờ phép dịch chuyển. Phép dịch chuyển theo chiều kim đồng hồ nhận được nhờ ánh xạ

$$T(x) = x + 12^{n-1},$$

trong khi đó ánh xạ ngược $$T^{-1}(x) = x + 21^{n-1}$$ cho chuyển động ngược chiều kim đồng hồ. Ta sẽ chứng minh rằng $$T$$ (và do đó $$T^{-1}$$) là phép bảo toàn tính gần kề trên các khối (xem Bổ đề 2.3.3 dưới đây).

Như vậy, ta đã có công cụ đồ thị biểu diễn bài toán Tháp Hà Nội. Nhưng làm cách nào để giải các bài toán Tháp Hà Nội nhờ công cụ đồ thị một cách hiển minh?

#### 2.3.3. Tương ứng Lucas

Khi $$n$$ lớn, có thể thấy rằng $$H_n$$ trở thành một fractal với sự tương tự một cách đáng kinh ngạc với thảm Sierpiński (Sierpiński gasket) và tam giác Pascal modulo 2, tất cả chúng đều có số đo (chiều) fractal $$\log_2 3$$.

Ta sẽ xác định một họ đồ thị khác như sau: Đồ thị $$P_n$$ có các đỉnh tương ứng với hệ số lẻ của nhị thức $$C_r^k$$, $$0 \le r < 2^n$$, $$0 \le k \le r$$ với đỉnh kề được xác định bởi số kề (hàng ngang hoặc đường chéo) trong tam giác Pascal. Đánh dấu các đỉnh với cặp sắp thứ tự: $$(r, k)$$ là đỉnh nếu $$C_r^k \equiv 1 \pmod 2$$ (xem Hình 2.3.4).

![Hình 2.3.4. Tam giác Pascal modulo 2 và đồ thị P_3](/public/epsilon/so-24/figures/fig04-11.svg)

Đồ thị $$P_n$$ được xây dựng một cách kiến thiết từ ba bản copy của $$P_{n-1}$$. Chúng ta sẽ gọi ba bản copy này là những khối (blocks) của $$P_n$$. Một cách hình thức, ba khối này là các đồ thị con của $$P_n$$ được tạo ra bởi tập các đỉnh sau:

$$\{(r, k) \mid 0 \le r < 2^{n-1},\; 0 \le k \le r\}, \qquad \{(r, k) \mid 2^{n-1} \le r < 2^n,\; 2^{n-1} \le k \le r\}$$

và

$$\{(r, k) \mid 2^{n-1} \le r < 2^n,\; 0 \le k \le r - 2^{n-1}\}.$$

Tương tự như $$H_n$$, ta sẽ kí hiệu ba khối này tương ứng là $$[0], [1], [2]$$. Mặc dù ta sử dụng cùng một kí hiệu này cho các khối của cả hai đồ thị, nhưng ý nghĩa của mỗi kí hiệu sẽ rõ ràng trong từng trường hợp cụ thể.

Ta cũng có thể xác định ánh xạ chuyển $$\hat{T}$$ trên các khối của $$P_n$$. Ánh xạ chuyển đỉnh tới đỉnh tương ứng trong khối tiếp sau theo hướng cùng chiều kim đồng hồ. Nó được xác định bởi

$$\hat{T}((r, k)) = \begin{cases} (r + 2^{n-1}, k + 2^{n-1}), & (r, k) \in [0]; \\ (r, k - 2^{n-1}), & (r, k) \in [1]; \\ (r - 2^{n-1}, k), & (r, k) \in [2]. \end{cases} \tag{2.3.1}$$

Dễ dàng kiểm tra được rằng, $$\hat{T}$$ có ánh xạ ngược là $$\hat{T}^{-1} = \hat{T}^2$$ và $$\hat{T}$$ là ánh xạ bảo toàn tính gần kề.

Từ các đồ thị của $$H_n$$ và $$P_n$$ cho những giá trị nhỏ của $$n$$ và từ nhận xét rằng, với mọi số nguyên dương $$n$$, $$H_n$$ và $$P_n$$ có $$3^n$$ đỉnh, gợi ý ta đi đến giả thuyết rằng $$H_n$$ và $$P_n$$ là những đồ thị đẳng cấu. Ta sẽ chứng minh điều này. Tuy nhiên, trước tiên ta đưa vào một số kí hiệu sau.

Với $$i \ge 0$$, kí hiệu $$\alpha_i$$ là chuỗi $$12^i$$ trong cơ số 3. Như vậy, $$\{\alpha_i \mid i \ge 0\} = \{1, 12, 122, 1222, \dots\}$$. Với mỗi số nguyên dương cố định $$n$$, đặt

$$\beta_i = 2^{n+i}\alpha_i \pmod 3 \quad \text{và} \quad \beta = \{\beta_i \mid 0 \le i < n\},$$

tức là $$\beta = \{1, 21, 122, \dots, 21\dots 1\}$$ khi $$n$$ chẵn và $$\beta = \{2, 12, 211, \dots, 21\dots 1\}$$ khi $$n$$ lẻ. Nhận xét rằng $$\beta$$ là cơ sở của không gian vectơ $$V_n$$.

Bây giờ chúng ta xác định các ánh xạ $$\rho$$ và $$\delta$$ từ $$V_n$$ vào $$\{0, 1, 2, \dots, 2^n - 1\}$$ và ánh xạ $$\lambda : V_n \to V_n$$. Bằng cách đồng nhất đỉnh của $$H_n$$ với nhãn của nó trong $$V_n$$, ta có thể coi những ánh xạ này là ánh xạ trên $$V(H_n)$$, tập các đỉnh của $$H_n$$. Đúng ra ta phải viết $$\rho_n, \delta_n$$ và $$\lambda_n$$, nhưng để cho gọn, ta sẽ chỉ viết $$\rho, \delta$$ và $$\lambda$$.

Đặt $$a = a_{n-1}\beta_{n-1} + \dots + a_1\beta_1 + a_0\beta_0$$, $$a_i \in \mathbb{Z}_3$$. Xác định

$$\rho(a) = a_{n-1}^2 2^{n-1} + \dots + a_1^2 \cdot 2 + a_0^2.$$

Ta nhận thấy rằng $$a_i^2 \equiv 0 \pmod 3$$ khi và chỉ khi $$a_i = 0$$ và trong các trường hợp khác ($$a_i \in \{1, 2\}$$) thì $$a_i^2 \equiv 1 \pmod 3$$. Do đó hiệu quả của việc sử dụng $$\rho$$ chính là ở chỗ: ta có thể thay thế các chuỗi trong cơ số 3 bởi chuỗi trong cơ số 2 (1 và 2 được thay bởi 1, 12 và 21 được thay bởi 10, 122 và 211 được thay bởi 100, v.v...) và khi ấy giá trị của kết quả sẽ là các số nguyên trong cơ số 10. Nhớ lại rằng, $$\rho(a)$$ cho số dòng của đỉnh $$a$$ trong $$H_n$$ và tính được từ dòng 0 chứa đỉnh góc $$\mathbf{0}$$. Kí hiệu

$$\lambda(a) = a_{n-1}^2 \beta_{n-1} + \dots + a_1^2 \beta_1 + a_0^2 \beta_0.$$

Nhận xét rằng $$\lambda(a)$$ chuyển đỉnh trái nhất (leftmost) thành dòng chứa $$a$$. Bây giờ ta xác định $$\delta(a) = \rho(a - \lambda(a))$$, trong đó phép trừ, để cho tiện, được biến đổi trong $$V_n$$. Nếu ta chất $$H_n$$ lên lưới tam giác thì $$\delta(a)$$ sẽ biểu diễn sự đổi chỗ (displacement) của $$a$$ từ đỉnh trái nhất trên dòng của nó.

Cuối cùng ta xác định $$\varphi(a) = (\rho(a), \delta(a))$$. Ta có thể chứng minh rằng $$\varphi$$ là song ánh, bảo toàn tính gần kề từ $$H_n$$ vào $$P_n$$. Nói cách khác, ta có Định lí sau.

**Định lí 2.3.1.** *Với mọi số nguyên dương $$n$$, $$\varphi : H_n \to P_n$$ là đẳng cấu giữa hai đồ thị.*

Ta sẽ kiến giải $$\varphi$$ (cùng với nghịch đảo của nó) như là *tương ứng Lucas* (Lucas Correspondence). Để giải quyết $$P_n$$, ta sẽ sử dụng Định lí Lucas về các hệ số nhị thức được modulo theo số nguyên tố.

**Bổ đề 2.3.2 (Định lí Lucas).** *Giả sử $$p$$ là số nguyên tố và giả sử*

$$r = r_m p^m + \dots + r_1 p + r_0 \quad (0 \le r_i < p), \qquad k = k_m p^m + \dots + k_1 p + k_0 \quad (0 \le k_i < p).$$

*Khi ấy $$C_r^k \equiv \prod_{i=0}^m C_{r_i}^{k_i} \pmod p$$.*

Chúng ta chỉ quan tâm trường hợp $$p = 2$$, do đó $$r_i, k_i \in \{0, 1\}$$ với mọi $$i$$. Như một hệ quả trực tiếp, ta thấy rằng $$C_r^k \equiv 1 \pmod 2$$ nếu và chỉ nếu $$k_i \le r_i$$ với mọi $$i$$. Như vậy, ta có một kết quả quen thuộc là, với mỗi $$r$$ cố định, số các hệ số lẻ của hệ thức $$C_r^k$$ bằng $$2^{b(r)}$$, với $$b(r)$$ là số các số 1 trong biểu diễn cơ số 2 của $$r$$.

Ta cần ba Bổ đề phụ sau. Nhắc lại là $$T$$ là ánh xạ chuyển các đỉnh của $$H_n$$ sang một khối theo chiều kim đồng hồ.

**Bổ đề 2.3.3.** *$$T$$ là ánh xạ bảo toàn tính liền kề trên các khối.*

*Chứng minh.* Xét $$a = a_{n-1}\dots a_1 a_0 \in V(H_n)$$. Bit đầu tiên $$a_{n-1}$$ tương ứng với đĩa lớn nhất và xác định khối chứa $$a$$. Bởi vì $$T(a) = a + 12^{n-1}$$ nên $$T$$ tác động như một phép quay $$R^{-1}$$ trên $$a_{n-2}\dots a_1 a_0$$. Nhưng $$R^{-1}$$ là ánh xạ bảo toàn tính liền kề trên $$H_n$$ và trong phạm vi một khối trong $$H_n$$, các đỉnh kề cùng có các bit đầu tiên như nhau. (Trong ngôn ngữ cấu hình của Tháp Hà Nội, $$T$$ chuyển đĩa lớn nhất trên một cọc theo chiều kim đồng hồ và tất cả các đĩa khác trên một cọc khác ngược chiều kim đồng hồ. Do đó một cấu hình có thể nhận được từ một cấu hình khác bằng cách chuyển các đĩa, khác với đĩa lớn nhất, nếu và chỉ nếu, điều tương tự cũng đúng cho các cấu hình kết quả khi ta áp dụng ánh xạ $$T$$). Do đó $$T$$ là ánh xạ bảo toàn tính liền kề trên các khối.

Ta xác định ánh xạ $$\sigma : H_n \to P_n$$ *bảo toàn khối* (block-preserving) nếu $$a \in [i]$$ với mọi $$i \in \{0, 1, 2\}$$ trong $$H_n$$ nếu và chỉ nếu $$\sigma(a) \in [i]$$ trong $$P_n$$.

**Bổ đề 2.3.4.** *$$\varphi$$ là ánh xạ bảo toàn khối.*

*Chứng minh.* Giả sử $$a = \sum_{i=0}^{n-1} a_i \beta_i \in V(H_n)$$.

- *Trường hợp 1.* $$a \in [0]$$ nếu và chỉ nếu $$a_{n-1} = 0$$. Trong trường hợp này

$$\rho(a) = \sum_{i=0}^{n-1} a_i^2 2^i \le 1 + 2 + 2^2 + \dots + 2^{n-2} = 2^{n-1} - 1.$$

Do đó theo định nghĩa $$\varphi(a) = (\rho(a), \delta(a)) \in [0]$$.

- *Trường hợp 2.* $$a \in [1]$$ nếu và chỉ nếu $$a_{n-1} = 2$$, do đó $$2^{n-1} \le \rho(a) \le 2^n - 1$$. Ta cũng có $$\lambda(a)_{n-1} = 2^2 \equiv 1 \pmod 3$$ và do đó $$(a - \lambda(a))_{n-1} = 2 - 1 = 1$$. Suy ra $$\delta(a) = \rho(a - \lambda(a)) \ge 2^{n-1}$$ và do đó $$\varphi(a) \in [1]$$.
- *Trường hợp 3.* $$a \in [2]$$ nếu và chỉ nếu $$a_{n-1} = 1$$, do đó một lần nữa chúng ta có $$2^{n-1} \le \rho(a) \le 2^n - 1$$. Nhưng ở đây $$\lambda(a)_{n-1} = 1^2 \equiv 1 \pmod 3$$ và do đó $$(a - \lambda(a))_{n-1} = 1 - 1 = 0$$. Suy ra $$\delta(a) = \rho(a - \lambda(a)) < 2^{n-1}$$ và do đó $$\varphi(a) \in [2]$$.

Ba khẳng định ngược lại dễ dàng suy ra ngay.

Kết quả này sẽ được làm mạnh lên một cách đáng kể trong Định lí dưới đây, trong đó ta sẽ chứng minh rằng thật ra $$\varphi$$ là ánh xạ bảo toàn tính liền kề. Bổ đề sau đây chỉ ra rằng tương ứng Lucas $$\varphi$$ là tương hợp với ánh xạ chuyển $$T$$ và $$\hat{T}$$ của $$H_n$$ và $$P_n$$, tương ứng. Định nghĩa hình thức của $$\hat{T}$$ đã được cho trong (2.3.1).

**Bổ đề 2.3.5.** *$$\varphi \circ T = \hat{T} \circ \varphi$$.*

*Chứng minh.* Giả sử $$a = \sum_{i=0}^{n-1} a_i \beta_i \in V(H_n)$$, $$a_i \in \mathbb{Z}_3$$ và giả sử $$a \in [0]$$. Khi ấy, theo Bổ đề 2.3.4, $$\varphi(a) \in [0]$$ trong $$P_n$$ và ta có

$$\hat{T} \circ \varphi(a) = \hat{T}(\rho(a), \delta(a)) = (\rho(a) + 2^{n-1}, \delta(a) + 2^{n-1}).$$

Mặt khác, $$a_{n-1} = 0$$ nên $$a + 12^{n-1} = a + 2\beta_{n-1} = \sum_{i=0}^{n-1} a_i \beta_i + 2\beta_{n-1}$$. Do đó

$$\rho(a + 12^{n-1}) = \sum_{i=0}^{n-1} a_i^2 2^i = \sum_{i=0}^{n-2} a_i^2 2^i + 2^{n-1} = \rho(a) + 2^{n-1}.$$

Ta cũng có

$$\lambda(a + 12^{n-1}) = \sum_{i=0}^{n-1} a_i^2 \beta_i = \sum_{i=0}^{n-2} a_i^2 \beta_i + \beta_{n-1} = \lambda(a) + \beta_{n-1}.$$

Do đó

$$\delta(a + 12^{n-1}) = \rho((a + 12^{n-1}) - \lambda(a + 12^{n-1})) = \rho((a + 2\beta_{n-1}) - (\lambda(a) + \beta_{n-1})) = \rho(a - \lambda(a)) + 2^{n-1} = \delta(a) + 2^{n-1}.$$

Vậy

$$\varphi \circ T(a) = \varphi(a + 12^{n-1}) = (\rho(a + 12^{n-1}), \delta(a + 12^{n-1})) = (\rho(a) + 2^{n-1}, \delta(a) + 2^{n-1}) = \hat{T} \circ \varphi(a).$$

Chứng minh hoàn toàn tương tự cho trường hợp $$a \in [1]$$ hoặc $$a \in [2]$$.

**Chứng minh Định lí 2.3.1.** Giả sử $$\beta$$ là cơ sở của $$V_n$$ được xác định như trên, và $$a \in V(H_n)$$. Ta viết

$$a = a_{n-1}\beta_{n-1} + \dots + a_1\beta_1 + a_0\beta_0, \qquad a_i \in \mathbb{Z}_3.$$

Đầu tiên chúng ta phải chứng minh rằng $$\varphi(a) \in V(P_n)$$. Từ định nghĩa $$\lambda$$ ta có

$$\lambda(a)_i = a_i^2 \equiv \begin{cases} 0, \\ 1, \\ 1 \end{cases} \pmod 3 \quad \text{nếu } a_i = \begin{cases} 0, \\ 1, \\ 2. \end{cases} \tag{2.3.2}$$

Do đó

$$(a - \lambda(a))_i = a_i - \lambda(a)_i = \begin{cases} 0, \\ 0, \\ 1 \end{cases} \quad \text{nếu } a_i = \begin{cases} 0, \\ 1, \\ 2. \end{cases} \tag{2.3.3}$$

Bây giờ, do

$$\rho(a) = a_{n-1}^2 2^{n-1} + \dots + a_1^2 \cdot 2 + a_0^2$$

và

$$\delta(a) = \rho(a - \lambda(a)) = (a_{n-1} - a_{n-1}^2)^2 2^{n-1} + \dots + (a_1 - a_1^2)^2 \cdot 2 + (a_0 - a_0^2)^2$$

nên theo Định lí Lucas, sử dụng (2.3.2) và (2.3.3) ta có

$$\binom{\rho(a)}{\delta(a)} \equiv \prod_{i=0}^{n-1} \binom{a_i^2}{(a_i - a_i^2)^2} \pmod 2 \equiv 1 \pmod 2.$$

Như vậy, $$\varphi(a) = (\rho(a), \delta(a)) \in V(P_n)$$.

Để chỉ ra rằng $$\varphi$$ là ánh xạ 1-1, ta lấy $$a, b \in V(H_n)$$, $$a \neq b$$. Giả sử $$a = \sum_{i=0}^{n-1} a_i \beta_i$$ và $$b = \sum_{i=0}^{n-1} b_i \beta_i$$. Nếu $$\rho(a) \neq \rho(b)$$ thì $$\varphi(a) \neq \varphi(b)$$ và ta có điều phải chứng minh. Giả thiết rằng $$\rho(a) = \rho(b)$$. Khi ấy $$\sum_{i=0}^{n-1} a_i^2 2^i = \sum_{i=0}^{n-1} b_i^2 2^i$$ hay, trong biểu diễn cơ số 2 của $$\rho(a)$$ và $$\rho(b)$$, ta có

$$(a_{n-1}^2 \dots a_1^2 a_0^2) = (b_{n-1}^2 \dots b_1^2 b_0^2).$$

Từ đây suy ra $$a_i^2 = b_i^2$$ với mọi $$0 \le i \le n - 1$$. Như vậy, với mỗi $$i$$ hoặc $$a_i = b_i$$ hoặc $$a_i = 2b_i$$ trong $$\mathbb{Z}_3$$. Vì $$a \neq b$$ nên tồn tại một chỉ số $$j$$ sao cho $$a_j \neq b_j$$. Do đó, đổi chỗ $$a$$ và $$b$$, nếu cần thiết, ta có thể giả thiết rằng $$a_j = 1$$ và $$b_j = 2$$. Vì $$\lambda(a)_j = a_j^2 = 1$$ và $$\lambda(b)_j = b_j^2 = 1$$ nên $$(a - \lambda(a))_j = a_j - a_j^2 = 0$$, trong khi đó $$(b - \lambda(b))_j = b_j - b_j^2 \equiv 1 \pmod 3$$. Nhưng $$(a - \lambda(a))_j^2 = 0$$ và $$(b - \lambda(b))_j^2 = 1$$ tương ứng chính là các bit thứ $$j$$ trong biểu diễn cơ số 2 của $$\delta(a)$$ và $$\delta(b)$$ nên $$\delta(a) \neq \delta(b)$$. Vậy $$\varphi(a) \neq \varphi(b)$$ hay $$\varphi$$ là ánh xạ 1-1.

Do $$\lvert V(H_n)\rvert = \lvert V(P_n)\rvert = 3^n$$ theo nhận xét ở trên nên $$\varphi$$ là ánh xạ tràn. Nhưng ta cũng có thể chứng minh trực tiếp $$\varphi$$ là ánh xạ tràn và do đó ta lại nhận được đẳng thức $$\lvert V(H_n)\rvert = \lvert V(P_n)\rvert = 3^n$$ như một hệ quả. Giả sử $$(r, k) \in P_n$$ (nghĩa là $$C_r^k \equiv 1 \pmod 2$$) và giả sử

$$r = \sum_{i=0}^{n-1} r_i 2^i, \qquad k = \sum_{i=0}^{n-1} k_i 2^i,$$

trong đó $$r_i, k_i \in \{0, 1\}$$ với $$0 \le i \le n - 1$$ và, theo Định lí Lucas, $$C_{r_i}^{k_i} \equiv 1 \pmod 2$$, $$0 \le i \le n - 1$$. Với số nguyên không âm $$m$$ có biểu diễn $$(m_t \dots m_1 m_0)$$ trong cơ số 2 ta xác định

$$t(m) = \sum_{i=0}^t m_i \beta_i.$$

Đặt

$$a = t(r) + t(k) = \sum_{i=0}^{n-1} (r_i + k_i)\beta_i,$$

trong đó, như thường lệ, phép cộng được hiểu theo nghĩa cộng bit modulo 3. Ta khẳng định rằng, $$\varphi(a) = (r, k)$$. Đầu tiên ta nhận thấy rằng, theo Định lí Lucas,

$$k_i = 0 \text{ nếu } r_i = 0; \qquad k_i = 0 \text{ hoặc } 1 \text{ nếu } r_i = 1.$$

Do đó,

$$a_i = (r_i + k_i) \pmod 3 = 0 \text{ nếu } r_i = 0; \qquad a_i = 1 \text{ hoặc } 2 \text{ nếu } r_i = 1.$$

Suy ra $$a_i^2 = 0$$ nếu $$r_i = 0$$; $$a_i^2 = 1$$ nếu $$r_i = 1$$. Vậy $$a_i^2 = r_i$$. Chứng tỏ

$$\rho(a) = \sum_{i=0}^{n-1} a_i^2 2^i = \sum_{i=0}^{n-1} r_i 2^i = r.$$

Tiếp theo, ta nhận thấy,

$$\lambda(a) = \sum_{i=0}^{n-1} a_i^2 \beta_i = \sum_{i=0}^{n-1} r_i \beta_i = t(r).$$

Do đó, sử dụng định nghĩa của $$a$$ ta có,

$$\rho(a - \lambda(a)) = \rho(a - t(r)) = \rho(t(k)) = k.$$

Đẳng thức cuối suy ra từ nhận xét rằng ánh xạ hợp $$\rho \circ t$$ là ánh xạ đồng nhất trên tập $$\{0, 1, 2, \dots, 2^n - 1\}$$. Từ đây ta có,

$$\varphi(a) = (\rho(a), \delta(a)) = (\rho(a), \rho(a - \lambda(a))) = (r, k).$$

Chứng tỏ $$\varphi$$ là ánh xạ tràn.

Cuối cùng, chúng ta cần phải chứng minh rằng $$\varphi$$ là ánh xạ bảo toàn tính liền kề, nghĩa là $$a$$ liền kề với $$b$$ trong $$H_n$$ nếu và chỉ nếu $$\varphi(a)$$ liền kề với $$\varphi(b)$$ trong $$P_n$$. Ta sẽ chứng minh bằng qui nạp theo $$n$$. Với $$n = 1$$ khẳng định là hiển nhiên. Giả thiết rằng khẳng định đúng với mọi $$n < m$$. Ta sẽ chứng minh khẳng định đúng với $$n = m$$.

Giả sử $$a$$ liền kề với $$b$$ trong $$H_m$$. Nếu $$a$$ và $$b$$ nằm trong cùng một khối thì chúng là các đỉnh liền kề trong bản copy đẳng cấu của $$H_{m-1}$$. Cụ thể hơn, ta có $$T^i(a)$$ liền kề với $$T^i(b)$$ với $$i \in \{0, 1, 2\}$$ nào đó. Theo giả thiết qui nạp, $$\varphi(T^i(a))$$ là liền kề với $$\varphi(T^i(b))$$ trong $$P_{m-1}$$. Nhưng $$\hat{T}$$ là ánh xạ bảo toàn tính liền kề nên theo Bổ đề 2.3.5, $$\hat{T}^i\varphi(a)$$ liền kề với $$\hat{T}^i\varphi(b)$$. Từ đây ta suy ra $$\varphi(a)$$ liền kề với $$\varphi(b)$$.

Nếu $$a$$ và $$b$$ nằm trong hai khối khác nhau nhưng chúng liền kề, thì chỉ có thể có ba khả năng sau đây: $$\{a, b\}$$ là $$\{01^{m-1}, 21^{m-1}\}$$, $$\{02^{m-1}, 12^{m-1}\}$$ hoặc $$\{10^{m-1}, 20^{m-1}\}$$. Nhưng dễ dàng tính trực tiếp được rằng $$\{\varphi(a), \varphi(b)\}$$ tương ứng là

$$\{(2^{m-1} - 1, 0),\; (2^{m-1}, 0)\}, \qquad \{(2^{m-1} - 1, 2^{m-1} - 1),\; (2^{m-1}, 2^{m-1})\},$$

hoặc

$$\{(2^m - 1, 2^{m-1} - 1),\; (2^m - 1, 2^{m-1})\}.$$

Như vậy, rõ ràng, $$\varphi(a)$$ liền kề với $$\varphi(b)$$ trong mọi trường hợp.

Bây giờ ta giả sử rằng $$a$$ và $$b$$ không liền kề. Nếu chúng nằm trên cùng một khối thì, theo qui nạp, tương tự như ở trên, $$\varphi(a)$$ không liền kề với $$\varphi(b)$$. Mặt khác, nếu $$a$$ và $$b$$ nằm trên các khối khác nhau của $$H_m$$, thì theo Bổ đề 2.3.4, $$\varphi(a)$$ và $$\varphi(b)$$ nằm trên các khối khác nhau của $$P_m$$. Vì $$\varphi$$ là ánh xạ 1-1 nên $$\{\varphi(a), \varphi(b)\}$$ không thể là một trong ba cặp tương ứng với các cạnh nối các khối. Do đó $$\varphi(a)$$ và $$\varphi(b)$$ cũng không thể liền kề trong trường hợp này. Định lí được chứng minh hoàn toàn.

Tương ứng Lucas cho phép chúng ta có các thông tin liên quan giữa $$H_n$$ và $$P_n$$. Dưới đây là các hệ quả trực tiếp từ chứng minh Định lí trên.

**Hệ quả 2.3.1.** *Với mọi số nguyên dương $$n$$, $$\lvert V(P_n)\rvert = 3^n$$.*

**Hệ quả 2.3.2.** *Số cấu hình hợp lệ trong bài toán Tháp Hà Nội với khoảng cách từ trạng thái hoàn hảo bằng $$r$$ là $$2^{b(r)}$$, trong đó $$b(r)$$ là số các chữ số 1 trong biểu diễn cơ số 2 của $$r$$.*

*Chứng minh.* Điều này suy ra trực tiếp từ các bình luận sau Định lí Lucas và từ tính chất đối xứng (xem thêm Bài toán 2.3.1 dưới đây).

Ta có thể xác định, khi nào thì một cấu hình đã cho nằm trên dãy các bước chuyển duy nhất giữa các trạng thái hoàn hảo. Điều này cũng chính là bài toán xác định khi nào đỉnh đã cho nằm trên "biên" của $$H_n$$. Sử dụng tương ứng Lucas, bài toán này gần như là hiển nhiên.

**Hệ quả 2.3.3.** *Trong $$H_n$$, đỉnh $$a$$ nằm trên đường ngắn nhất giữa $$\mathbf{0}$$ và $$\mathbf{2}$$, $$\mathbf{0}$$ và $$\mathbf{1}$$, hoặc $$\mathbf{1}$$ và $$\mathbf{2}$$ khi và chỉ khi, $$\delta(a) = 0$$, $$\delta(a) = \rho(a)$$ hoặc $$\rho(a) = 2^n - 1$$, tương ứng.*

#### 2.3.4. Giải bài toán Tháp Hà Nội nhờ đồ thị

Rất nhiều bài toán trong Trò chơi Tháp Hà Nội có thể phát biểu như là các bài toán tìm đường đi ngắn nhất trên đồ thị $$H_n$$. Các bài toán này có thể giải hiệu quả bằng cách sử dụng tương ứng Lucas. Ta cũng có thể sử dụng tính đối xứng của đồ thị Hà Nội. Trong các bài toán dưới đây, nếu $$a$$ và $$b$$ là các đỉnh của đồ thị $$G$$, $$d(a, b)$$ là khoảng cách từ $$a$$ tới $$b$$ (độ dài đường ngắn nhất từ $$a$$ tới $$b$$ trong $$G$$).

**Bài toán 2.3.1 (Bài toán Tháp Hà Nội với cấu hình bất kì).** Bài toán tìm số bước chuyển ít nhất cần thiết để chuyển các đĩa từ một cấu hình hợp lệ bất kì sang cọc đích nhờ sử dụng các qui tắc đã cho. Trong mô hình của chúng ta, điều này dẫn tới bài toán tìm các khoảng cách $$d(a, \mathbf{0})$$, $$d(a, \mathbf{1})$$, và/hoặc $$d(a, \mathbf{2})$$ với $$a$$ là một đỉnh bất kì của $$H_n$$.

Bằng qui nạp, dễ dàng chỉ ra rằng, trong $$P_n$$, mọi đỉnh khác đỉnh $$(0, 0)$$ là đỉnh kề với đỉnh trong hàng phía trên. Từ đây suy ra rằng khoảng cách đến $$(0, 0)$$ từ một đỉnh bất kì trong hàng $$r$$ bằng chính $$r$$. Do đó, sử dụng tương ứng Lucas, ta có $$d(a, \mathbf{0}) = \rho(a)$$ với mọi đỉnh $$a$$ của $$H_n$$ và, sử dụng tính đối xứng, ta có

$$d(a, \mathbf{1}) = d(a + \mathbf{2}, \mathbf{0}) = \rho(a + \mathbf{2}) \quad \text{và} \quad d(a, \mathbf{2}) = d(a + \mathbf{1}, \mathbf{0}) = \rho(a + \mathbf{1}).$$

Ta cũng nhận được đường ngắn nhất tương ứng trong mỗi trường hợp (nghĩa là, dãy các vị trí trung gian của Tháp Hà Nội giữa cấu hình ban đầu và cấu hình đích). Ta bắt đầu từ $$\mathbf{0}$$ trên đồ thị $$H_n$$. Giả sử $$i$$ thay đổi từ $$n - 1$$ đến $$0$$. Ta kiểm tra biểu diễn cơ số 2 của $$\rho(a)$$ và $$\delta(a)$$. Nếu chữ số thứ $$i$$ của $$\rho(a)$$ là 1, thì ta biết rằng, theo Định lí Lucas, chữ số tương ứng của $$\delta(a)$$ là 0 hoặc là 1. Nếu chữ số thứ $$i$$ của $$\delta(a)$$ là 0 thì chuyển $$2^i$$ đỉnh sang trái, và nếu chữ số thứ $$i$$ của $$\delta(a)$$ là 1 thì chuyển $$2^i$$ đỉnh sang phải (các cạnh nằm ngang không sử dụng). Điều này cho đường ngắn nhất từ $$\mathbf{0}$$ đến $$a$$; đường ngược nó cho nghiệm của bài toán Tháp Hà Nội tổng quát.

**Thí dụ 2.3.1.** Xét trường hợp $$n = 5$$ và $$a = 20201$$. Ta tính

$$20201 = 21111 + 2111 + 12 \pmod 3.$$

Do đó, $$20201 = \beta_4 + 2\beta_3 + \beta_1$$. Vì vậy biểu diễn cơ số 2 của $$\rho(20201)$$ là $$11010$$. Chuyển sang hệ đếm cơ số 10, ta có $$\rho(20201) = 26$$, chính là khoảng cách từ $$20201$$ đến $$00000$$.

Biểu diễn cơ số 2 của $$\delta(20201)$$ nhận được bằng cách đặt chữ số thứ $$i$$ trong cơ số 2 của $$\delta(20201)$$ từ hệ số $$\beta_i$$ (tức $$(a_i - a_i^2)^2$$). Do đó biểu diễn cơ số hai của $$\delta(20201)$$ là $$01000$$ sao cho $$\delta(20201) = 8$$. Đường ngắn nhất từ $$\mathbf{0}$$ đến $$a$$ lần lượt đi qua 16 đỉnh trái, 8 đỉnh phải và 2 đỉnh trái (Hình 2.3.5).

![Hình 2.3.5. Đường đi ngắn nhất từ 0 đến 20201 trong H_5](/public/epsilon/so-24/figures/fig04-12.svg)

**Thí dụ 2.3.2.** Thí dụ dưới đây tổng quát hóa trò chơi Tháp Hà Nội thành *trò chơi Tháp Hà Nội với các đĩa màu*. Xét tập $$3n$$ đĩa màu đỏ, trắng, xanh với $$n$$ đĩa mỗi màu. Lúc đầu tất cả các đĩa đều nằm trên cọc 0. Bắt đầu từ ba đĩa nhỏ nhất, các đĩa được tô màu theo thứ tự là: đỏ, trắng, xanh, đỏ, trắng, xanh,…, cho tới đĩa cuối cùng màu xanh. Ta phải tìm số bước chuyển ít nhất để các đĩa màu đỏ nằm hợp lệ trên cọc 0, màu trắng trên cọc 1 và màu xanh trên cọc 2.

Đây cũng chính là bài toán xác định $$d(\mathbf{0}, a)$$ theo $$3n$$, trong đó $$a = 210210\dots 210$$. Ta tính:

- Nếu $$n$$ chẵn thì:

$$210210\dots 210 = 211111\dots 111 + 2111\dots 111 + 21\dots 111 + \dots + 21.$$

- Nếu $$n$$ lẻ thì:

$$210210\dots 210 = 211111\dots 111 + 2111\dots 111 + 21\dots 111 + \dots + 2.$$

Do đó $$\rho(a)$$ có biểu diễn trong hệ cơ số 2 là $$1010\dots 10$$ trong trường hợp $$n$$ chẵn và $$1010\dots 101$$ trong trường hợp $$n$$ lẻ. Chuyển về cơ số 10 ta được:

$$\rho(a) = 2 + 8 + \dots + 2^{3n-1} = \frac{2}{3}(2^{3n} - 1) \quad \text{khi } n \text{ chẵn},$$

và

$$\rho(a) = 1 + 4 + \dots + 2^{3n-1} = \frac{1}{3}(2^{3n+1} - 1) \quad \text{khi } n \text{ lẻ}.$$

Đây chính là lời giải. Ta có thể chứng minh được rằng tồn tại cấu hình với các đĩa đỏ trên một cọc, các đĩa trắng trên cọc khác và các đĩa xanh trên cọc thứ ba, khoảng cách của chúng đến cấu hình ban đầu là $$\le \frac{2}{3}(2^{3n}-1)$$ (hoặc xem [28]).

**Bài toán 2.3.2 (Đánh giá trung bình số bước chuyển).** Kí hiệu $$E_n$$ là khoảng cách trung bình từ $$\mathbf{0}$$ tới đỉnh bất kì và $$S_n = \sum \{d(a, \mathbf{0}) \mid a \in H_n\}$$, ta nhận được công thức truy hồi sau đây:

$$S_n = 3S_{n-1} + 2 \cdot 3^{n-1} \cdot 2^{n-1}.$$

(Ở đây số hạng cuối xuất hiện từ việc dịch chuyển mỗi đỉnh trong khối $$[1]$$ và $$[2]$$ lên $$2^{n-1}$$ đỉnh hướng lên trên và do đó nó tương ứng với đỉnh trong khối $$[0]$$). Ta có

$$E_n = \frac{S_n}{3^n} = \frac{S_{n-1}}{3^{n-1}} + \frac{2}{3} \cdot 2^{n-1} = E_{n-1} + \frac{2}{3} 2^{n-1}.$$

Với điều kiện ban đầu $$E_0 = 0$$, dễ dàng chứng minh được $$E_n = \frac{2}{3}(2^n - 1)$$. Thật vậy,

$$E_{n+1} = E_n + \frac{2}{3}2^n = \frac{2}{3}(2^n - 1) + \frac{2}{3}2^n = \frac{2}{3}2^{n+1} - \frac{2}{3} = \frac{2}{3}(2^{n+1} - 1).$$

Nói cách khác, số trung bình các chuyển động đòi hỏi chuyển (tối ưu) các đĩa từ một cấu hình chọn ngẫu nhiên ban đầu đến cấu hình hoàn hảo trên cọc đích bằng $$\frac{2}{3}$$ số chuyển động đòi hỏi theo nghiệm tối ưu $$L_n = 2^n - 1$$ trong bài toán Tháp Hà Nội cổ điển.

Cố định đỉnh/cấu hình $$a$$ và tính khoảng cách trung bình/số chuyển động $$A_n(a)$$ đến đỉnh góc/cấu hình hoàn hảo chọn ngẫu nhiên. Rõ ràng

$$A_n(a) = \frac{1}{3}(d(a, \mathbf{0}) + d(a, \mathbf{1}) + d(a, \mathbf{2})) = \frac{1}{3}(d(a, \mathbf{0}) + d(a + \mathbf{2}, \mathbf{0}) + d(a + \mathbf{1}, \mathbf{0})) = \frac{1}{3}(\rho(a) + \rho(a + \mathbf{2}) + \rho(a + \mathbf{1})). \tag{2.3.4}$$

Bây giờ, vì $$\mathbf{1} = 2\sum_{i=0}^{n-1} \beta_i$$ và $$\mathbf{2} = \sum_{i=0}^{n-1} \beta_i$$ trong $$V_n$$ nên (2.3.4) bằng

$$\frac{1}{3}\left(\sum_{i=0}^{n-1} a_i^2 2^i + \sum_{i=0}^{n-1} (a_i + 1)^2 2^i + \sum_{i=0}^{n-1} (a_i + 2)^2 2^i\right).$$

Nhưng $$x^2 + (x + 1)^2 + (x + 2)^2 \equiv 2 \pmod 3$$ với mọi $$x \in \mathbb{Z}_3$$. Điều này cho

$$A_n(a) = \frac{2}{3}\sum_{i=0}^{n-1} 2^i = \frac{2}{3}(2^n - 1).$$

Như vậy, $$A_n(a)$$ không phụ thuộc vào $$a$$, có thể được tính không cần giải phương trình sai phân và bằng $$E_n$$.

**Bài toán 2.3.3 (Bài toán tìm đường đi ngắn nhất giữa hai cấu hình/hai cặp đỉnh).** Bài toán sau đây mở rộng Bài toán 2.3.1: Tìm số bước chuyển tối thiểu cần thiết để đi từ một cấu hình hợp lệ sang một cấu hình hợp lệ khác trong bài toán Tháp Hà Nội. Trong ngôn ngữ của đồ thị Hà Nội, đây chính là bài toán tìm đường đi ngắn nhất giữa hai cặp đỉnh có thể bất kì — được gọi là bài toán tìm đường đi ngắn nhất giữa hai cặp đỉnh bất kì cho đồ thị $$H_n$$.

Tất nhiên, đã có những thuật toán hữu hiệu giải bài toán này cho đồ thị bất kì, thí dụ, thuật toán Dijkstra hay thuật toán Floyd, nhưng $$H_n$$ là một đồ thị khá đặc thù, vì vậy có thể chỉ ra các thuật toán hữu hiệu hơn cho Bài toán 2.3.3.

Ta có thể sử dụng tương ứng Lucas để giải bài toán này. Giả sử $$a_1$$ và $$a_2$$ là các đỉnh phân biệt của $$H_n$$. Không hạn chế tổng quát, ta có thể chọn chúng nằm trong các khối khác nhau, thí dụ, $$a_1 \in [0]$$ và $$a_2 \in [1]$$. Giả sử $$\varphi(a_1) = (r_1, k_1)$$ và $$\varphi(a_2) = (r_2, k_2)$$. Kí hiệu $$d_1 = d_1(a_1, a_2)$$ là độ dài của đường ngắn nhất từ $$a_1$$ tới $$a_2$$ không đi qua $$[2]$$ và $$d_2 = d_2(a_1, a_2)$$ là độ dài đường ngắn nhất từ $$a_1$$ đến $$a_2$$ đi qua $$[2]$$. Ta có

$$\begin{aligned}
d_1 &= d((r_1, k_1), (2^{n-1} - 1, 2^{n-1} - 1)) + d((r_2, k_2), (2^{n-1}, 2^{n-1})) + 1 \\
&= (2^{n-1} - 1 - r_1) + (r_1 - k_1) + (r_2 - 2^{n-1}) + 1 = r_2 - k_1,
\end{aligned} \tag{2.3.5}$$

và

$$\begin{aligned}
d_2 &= d((r_1, k_1), (2^{n-1} - 1, 0)) + d((r_2, k_2), (2^n - 1, 2^{n-1})) + 2^{n-1} + 1 \\
&= (2^{n-1} - 1 - r_1) + k_1 + (2^n - 1 - r_2) + (k_2 - 2^{n-1}) + 2^{n-1} + 1 \\
&= 3 \cdot 2^{n-1} - 1 - r_1 - r_2 + k_1 + k_2.
\end{aligned} \tag{2.3.6}$$

Nhận xét rằng ở đây ta đã tính số các bước chuyển nằm ngang và đường chéo mỗi đỉnh hai lần (xem Hình 2.3.6). Như vậy, ta thấy rằng

$$d_2 \le d_1 \iff r_1 + 2r_2 \ge 2k_1 + k_2 + 3 \cdot 2^{n-1} - 1.$$

Sử dụng tính đối xứng hoặc tính trực tiếp, ta cũng có thể nhận được kết quả tương tự cho $$a_1$$ và $$a_2$$ trong $$[0]$$ và $$[2]$$ hoặc trong $$[1]$$ và $$[2]$$.

![Hình 2.3.6. Hai đường đi ngắn nhất d_1 và d_2 trong H_n](/public/epsilon/so-24/figures/fig04-13.svg)

**Thí dụ 2.3.3.** Tìm $$d(011, 102)$$ trong $$H_3$$. Tương ứng Lucas cho $$\varphi(011) = (3, 0)$$ và $$\varphi(102) = (7, 5)$$. Từ đây, sử dụng (2.3.5) và (2.3.6), ta tính

$$d_1(011, 102) = 7 - 0 = 7 \quad \text{và} \quad d_2(011, 102) = 11 - 3 - 7 + 0 + 5 = 6.$$

Vậy $$d(011, 102) = 6$$ và đường ngắn nhất đi qua tất cả ba khối của $$H_3$$ (xem Hình 2.3.6).

Như vậy, đồ thị Hà Nội tỏ ra rất hữu hiệu trong nghiên cứu không chỉ bài toán Tháp Hà Nội cổ điển, mà còn trong nghiên cứu các bài toán Tháp Hà Nội suy rộng và cải biên. Rất nhiều nhà toán học sử dụng công cụ này trong nghiên cứu bài toán Tháp Hà Nội tổng quát.

---

### Kết luận

Phần 1 trình bày khá chi tiết lịch sử phát triển của bài toán Tháp Hà Nội. Phần 2 trình bày các lời giải bài toán Tháp Hà Nội với ba cọc (thuật giải đệ qui, sử dụng hệ đếm cơ số 2, sử dụng đồ thị Hà Nội). Mặc dù còn rất sơ lược và chưa bao quát hết được số lượng lớn các bài viết chỉ riêng về công cụ đồ thị giải bài toán Tháp Hà Nội, hy vọng bài viết cũng đã cho một trình bày sơ lược về phương pháp đồ thị giải bài toán Tháp Hà Nội.

---

### Tài liệu trích dẫn

[1] Phạm Trà Ân, *Bài toán Tháp Hà Nội*, Tạp chí Toán học và Tuổi trẻ, số 280, tháng 10-2000.  
[2] Phạm Trà Ân, *Bài toán Tháp Hà Nội – Cái nhìn từ lý thuyết độ phức tạp tính toán*, Tạp chí Thông tin Toán học, Tập 6, Số 2, tháng 8 năm 2002, trang 10–13.  
[3] Vũ Đình Hòa, *Bài toán Tháp Hà Nội*, Tạp chí Toán Tuổi thơ 2, Số 68, tháng 10-2008.  
[4] Nguyễn Xuân Tấn, *Bài toán Tháp Hà Nội – một bài toán hóc búa hơn một trăm năm nay*, Tạp chí Thông tin Toán học, Tập 6 Số 1, tháng 3, 2002, trang 2–4.  
[5] Tạ Duy Phượng, *Trò chơi Tháp Hà Nội – Lịch sử và bài toán tổng quát*, Tạp chí Toán học và Tuổi trẻ, số 280 (hay 391), tháng 1-2010.  
[6] Nguyễn Thị Hồng Phượng, *Thuật toán Frame-Stewart giải bài toán Tháp Hà Nội tổng quát*, Luận văn Cao học, Đại học Sư phạm Thái Nguyên, 2010.  
[7] Mao Thị Hiền, *Trò chơi Tháp Hà Nội và một số vấn đề liên quan*, Luận văn Cao học, Đại học Quốc gia Hà Nội, 2013.  
[8] Vũ Hoàng Đạo, *Bài toán Tháp Hà Nội với đĩa màu*, Luận văn Cao học, Đại học Khoa học, Đại học Thái Nguyên, 2015.  
[9] Trần Thị Hồng Nhung, *Bài toán Tháp Hà Nội với chuyển động xoay vòng*, Luận văn Cao học, Đại học Khoa học, Đại học Thái Nguyên, 2015.  
[10] Vũ Thu Trang, *Một số công thức truy hồi trong bài toán Tháp Hà Nội tổng quát*, Luận văn Cao học, Đại học Khoa học, Đại học Thái Nguyên, 2015.  
[11] R. E. Allardice and A. Y. Fraser, *La Tour d'Hanoi*, Proceedings of the Edinburgh Mathematical Society 2 (1884), 50–53.  
[12] M. Atkinson, *The cyclic Towers of Hanoi problem*, Information Processing Letters, Vol. 13, No. 3 (1981), 118–119. MR0645457 (83f:68004)  
[13] W. W. Rouse Ball, *Mathematical Recreations and Essays*, Macmillan and Co., London, Sixth Edition, 1914.  
[14] Henry Ernest Dudeney, *The Canterbury Puzzles (and other curious problems)*, Thomas Nelson and Sons, Ltd., London, 1907; New York, E. P. Dutton and Company, 1908.  
[15] Otto Dunkel, *Editorial note concerning advanced problem 3918*, Amer. Math. Monthly 48 (1941), 219.  
[16] M. C. Er, *The Colour Towers of Hanoi: A Generalization*, The Computer Journal, Vol. 27 (1984), No. 1, 80–82.  
[17] J. S. Frame, *Solution to advanced problem 3918*, Amer. Math. Monthly 48 (1941), 216–217.  
[18] Ronald L. Graham, Donald E. Knuth, and Oren Patashnik, *Concrete Mathematics: A Foundation for Computer Science*, Addison-Wesley, Reading, MA, 1989; Second Edition, 1994.  
[19] Andreas M. Hinz, *The Tower of Hanoi*, Enseign. Math. (2) 35 (1989), 289–321.  
[20] Andreas M. Hinz, *Pascal's Triangle and the Tower of Hanoi*, American Mathematical Monthly, Vol. 99 No. 6, p. 538–544, June–July 1992.  
[21] Andreas M. Hinz, Sandi Klavžar, Uroš Milutinović, and Ciril Petr, *The Tower of Hanoi – Myths and Maths*, Birkhäuser, 2013, 2018.  
[22] Zoltán Kátai, Lehel István Kovács, *Tower of Hanoi – where programming techniques blend*, Acta Univ. Sapientiae, Informatica 1, 1 (2009), pp. 89–108.  
[23] Sandi Klavžar, Uroš Milutinović, and Ciril Petr, *On the Frame-Stewart algorithm for the multi-peg Tower of Hanoi problem*, Discrete Appl. Math. 120 (2002), no. 1–3, 141–157.  
[24] Édouard Lucas, *Nouveaux jeux scientifiques de M. Édouard Lucas*, La Nature, 17th year, 2nd semester (1889), no. 855 (October 5), 301–303.  
[25] Édouard Lucas, *L'Arithmétique Amusante: Introduction aux Récréations Mathématiques*, Gauthier-Villars, Paris, 1895, pp. 179–183.  
[26] A. A. K. Majumdar, *The Classical Tower of Hanoi Problem and Its Generalizations, Vol. 1: Multi-Peg Generalization*, LAMBERT Academic Publishing, 2012.  
[27] Henri de Parville, *Récréations mathématiques: La tour d'Hanoi et la question du Tonkin*, La Nature, 12th year, 1st semester, no. 565 (March 29, 1884), 285–286.  
[28] David G. Poole, *The towers and triangles of Professor Claus (or, Pascal knows Hanoi)*, Mathematics Magazine, 67 (1994), 323–344.  
[29] A. Sapir, *The Towers of Hanoi with Forbidden Moves*, The Computer Journal, 47 (1) (2004), 20–24.  
[30] R. S. Scorer, P. M. Grundy, and C. A. B. Smith, *Some Binary games*, Mathematics Magazine, 28 (1944), No. 280 (July), 96–103.  
[31] B. M. Stewart, *Advanced problem 3918*, Amer. Math. Monthly 46 (1939), 363.  
[32] B. M. Stewart, *Solution to advanced problem 3918*, Amer. Math. Monthly 48 (1941), 217–219.  
[33] Paul K. Stockmeyer, *Variations on the four-post Tower of Hanoi puzzle*, Congr. Numer. 102 (1994), 3–12.  
[34] Paul K. Stockmeyer, *The Tower of Hanoi: A Bibliography*, `http://www.cs.wm.edu/~pkstoc/hpapers.html`, Version 2.2, 22/10/2005.  
[35] P. K. Stockmeyer, Fred Lunnon, *New Variations on the Tower of Hanoi*, Thirteenth International Conference on Fibonacci Numbers and Their Applications, July 7–11, 2008, Patras, Greece.  
[36] *Symposium La Tour d'Hanoi – un casse-tête mathématique d'Édouard Lucas (1842–1891)*, Institut Henri Poincaré, Paris V, 5–8 février 2009.  
[37] Yu-Kuo Wang, *Analysis on an Iterative algorithm of The Tower of Hanoi problem with Parallel Moves*, M. Sc. Thesis, Institute of Computer Science and Information Engineering, Chung Hoa University, 1999.  
[38] Derick Wood, *Towers of Brahma and Hanoi Revisited*, J. Recr. Math. 14 (1981), No. 1, 17–24.  
[39] *Workshop on the Tower of Hanoi and Related Problems*, September 18–22, 2005, Maribor, Slovenia.  
[40] E. I. Ignatiev, *Trong vương quốc sáng tạo hay Số học cho mọi người*, Quyển 1, S.-Peterburg, 1914 (Tái bản lần thứ tư, tiếng Nga).
