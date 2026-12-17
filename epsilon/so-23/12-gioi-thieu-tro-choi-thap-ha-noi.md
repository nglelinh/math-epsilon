---
layout: epsilon_article
issue_slug: "so-23"
slug: "12-gioi-thieu-tro-choi-thap-ha-noi"
section: "Lịch sử toán học"
title: "Giới thiệu trò chơi tháp Hà Nội"
author: "Tạ Duy Phượng, Vũ Hoàng Đạo, Mao Thị Thu Hiền, Trần Thị Hồng Nhung và Vũ Thu Trang"
pages: "114–134"
year: 2023
lang: vi
permalink: /epsilon/so-23/gioi-thieu-tro-choi-thap-ha-noi/
---

*Tạ Duy Phượng (Cộng tác viên Viện Toán học)*  
*Vũ Hoàng Đạo (Trường Trung học Phổ thông Xuân Huy, Tuyên Quang)*  
*Mao Thị Thu Hiền (Cao đẳng Sư phạm Hà Tây)*  
*Trần Thị Hồng Nhung (Trường Trung học Phổ thông Hòn Gai, Thành phố Hạ Long)*  
*Vũ Thu Trang (Trường Trung học Phổ thông Hòn Gai, Thành phố Hạ Long)*

**Giới thiệu.** Trò chơi (Bài toán) Tháp Hà Nội được nhà toán học Édouard Lucas phát minh và phổ biến rộng rãi ở Paris năm 1883, là một trò chơi, cũng là bài toán, nổi tiếng thế giới, hiện đang được nghiên cứu và phát triển bởi rất nhiều nhà toán học và khoa học máy tính, các chuyên gia giáo dục và y học, được đưa vào nhiều sách về trò chơi toán học, sách toán học giải trí và các giáo trình tin học như một ví dụ điển hình về thuật giải đệ qui và độ phức tạp tính toán.

Trò chơi Tháp Hà Nội không chỉ thú vị ở chỗ nó mang tên Hà Nội, thủ đô của Việt Nam. Bài toán Tháp Hà Nội hấp dẫn các nhà nghiên cứu Toán học và Tin học bởi nó liên quan đến nhiều vấn đề của Toán–Tin học như giải thuật đệ qui, hệ đếm, tam giác Pascal, thảm Sierpiński, lý thuyết đồ thị và chu trình Hamilton, ôtômát hữu hạn, độ phức tạp tính toán, ... Bài toán Tháp Hà Nội gợi ý cho nhiều nghiên cứu mới trong toán học và khoa học máy tính.

Chỉ tính riêng số bài báo nghiên cứu về bài toán Tháp Hà Nội trong lĩnh vực Toán học và Tin học đã có đến gần 500 bài với khoảng 250 bài có đầu đề với cụm từ *"The Tower of Hanoi"* (Tháp Hà Nội), đăng trên gần 200 tạp chí khoa học uy tín (xem Tài liệu trích dẫn [34], [6–10]). Đó là chưa kể đến những bài viết về sử dụng bài toán Tháp Hà Nội trong khoa học giáo dục và y học hoặc những cuốn sách về tin học và toán học giải trí, trong đó có trình bày về trò chơi Tháp Hà Nội.

Trò chơi Tháp Hà Nội thú vị và có ý nghĩa nên nó đã được dùng làm đề tài của một số luận văn Thạc sĩ, xem, thí dụ, [37], [6–10] và được viết thành hai quyển sách [21], [26]. Hai hội thảo khoa học quốc tế với tên gọi *Workshop on the Tower of Hanoi and Related Problems*, Slovenia, 2005 [39] và *Symposium La "Tour d'Hanoi" – un casse-tête mathématique d'Édouard Lucas (1842–1891)*, Institut Henri Poincaré, Pháp, 2009 [36] đã được tổ chức.

Mặc dù trò chơi Tháp Hà Nội có mặt trên khá nhiều trang web và giáo trình tin học tiếng Việt, số lượng bài viết tiếng Việt giới thiệu về trò chơi và bài toán Tháp Hà Nội trên các tạp chí là rất ít và còn rất sơ lược (xem [1]–[5]). Hình như chưa có bài nghiên cứu tiếng Việt nào về bài toán Tháp Hà Nội, ngoại trừ một số luận văn cao học [6–10].

Nhân kỉ niệm 140 năm trò chơi Tháp Hà Nội ra đời, chúng tôi viết bài này với mục đích trình bày tổng quan về bài toán Tháp Hà Nội cùng một số vấn đề toán học liên quan. Bài viết gồm hai phần. Phần 1 giới thiệu tổng quan về lịch sử phát triển trò chơi Tháp Hà Nội. Phần 2 trình bày Lời giải bài toán Tháp Hà Nội cho ba cọc bằng các công cụ khác nhau (thuật giải đệ qui, hệ đếm cơ số 2, đồ thị).

Sau hơn 100 năm, trò chơi Tháp Hà Nội đã có những cải biên và tổng quát hóa (trò chơi Tháp Hà Nội với nhiều cọc, trò chơi Tháp Hà Nội với các đĩa màu, trò chơi Tháp Hà Nội với hạn chế hướng chuyển đĩa, trò chơi Tháp Hà Nội xoay vòng, trò chơi Tháp Hà Nội song song, ...). Những cải biên và tổng quát hóa này dẫn đến những vấn đề toán học thú vị, thậm chí dẫn tới nhiều bài toán chưa có lời giải. Bài viết cũng sơ lược giới thiệu các mở rộng và cải biên khác nhau này của bài toán Tháp Hà Nội.

***

## Phần I: Trò chơi Tháp Hà Nội

### 1. Lịch sử trò chơi Tháp Hà Nội

Dựa trên truyền thuyết về tháp Brahma (có thể cũng do chính E. Lucas nghĩ ra, xem [25], [28] và các tư liệu khác), và có thể, dựa theo hình mẫu những ngôi tháp cổ đã từng tồn tại trong vùng đất phật giáo linh thiêng gần Hà Nội (Bắc Ninh?, xem [28]), hoặc cũng có thể vì lí do nào đó khác, nhà toán học nổi tiếng người Pháp Édouard Lucas đã phổ biến Trò chơi Tháp Hà Nội ở Paris năm 1883 dưới tên giả (*under the nickname*) là giáo sư N. Claus. Năm 1884, Henri de Parville trong [27] đã tiết lộ, giáo sư N. Claus chính là tên giả của Édouard Lucas.

Theo E. Lucas, trò chơi Tháp Hà Nội "đã xuất hiện ở Đông Á từ thế kỷ 19 hoặc trước đó. Các đĩa được làm bằng sứ ở Trung Quốc, Nhật Bản và Đông Kinh (Tonkin – Bắc Kì)". Tuy nhiên, cho tới nay, các nhà lịch sử và khảo cổ vẫn chưa tìm thấy các thư tịch viết về truyền thuyết 64 đĩa vàng với ba cọc kim cương tại tháp Brahma của Ấn Độ cũng như các đĩa sứ của trò chơi tháp Hà Nội tại Trung Quốc, Nhật Bản và Việt Nam. Cũng chưa ai nhìn thấy cuốn sách *FER-FER-TAM-TAM* "sắp xuất bản" mà Lucas nhắc tới. Những hộp đựng trò chơi cũ nhất vẫn là hộp đựng các đĩa sản xuất tại Pháp năm 1883 và những năm sau đó.

Trên bìa của hộp đựng trò chơi sản xuất năm 1883 và trong cuốn sách *L'Arithmétique Amusante* xuất bản năm 1895, chính Édouard Lucas đã viết ([25], trang 179): *"...la Tour d'Hanoi, véritable casse-tête annamite..."* (Tháp Hà Nội, một trò chơi trí tuệ của người Annam), nhưng tại sao Ông lại gọi trò chơi này là trò chơi Tháp Hà Nội và tại sao lại là trò chơi trí tuệ của người Annam thì chưa có câu trả lời thật rõ ràng.

Tác giả của [1] viết: "nhà toán học đến thăm Việt Nam, ngắm cảnh Hồ Gươm và bị quyến rũ bởi vẻ đẹp của Tháp Rùa nên đã đặt tên là Bài toán Tháp Hà Nội". Tuy nhiên, Tháp Rùa xây năm 1886, còn trò chơi Tháp Hà Nội đã xuất hiện ở Paris từ năm 1883. Khi ấy (năm 1883) E. Lucas đã ra khỏi quân đội và đang dạy học ở Paris, nên giả thuyết Lucas đã gọi Tháp Rùa là Tháp Hà Nội là không có cơ sở.

Một giả thuyết nữa là Cột cờ Hà Nội đã gợi ý cho E. Lucas đặt tên trò chơi của mình là trò chơi tháp Hà Nội: *"The Flag Tower of Hanoi may have served as the inspiration for the name"* [28]. Cột cờ Hà Nội có đáy gồm ba khối vuông xây chồng lên nhau. Trò chơi tháp Hà Nội đơn giản nhất cũng gồm ba đĩa tròn xếp chồng lên nhau trên một cột. Cột cờ Hà Nội xây năm 1805–1812, hơn 70 năm trước khi trò chơi tháp Hà Nội được phổ biến. Năm 1882 Pháp tấn công và chiếm thành Hà Nội lần thứ hai. Đề tài Hà Nội và Đông Dương là thời sự trên các báo và phòng trà ở Paris vào những năm 1882–1883. Năm 1883 cũng là năm Pháp phát hành tín phiếu lấy tiền xây dựng Nhà thờ lớn (trên nền của tháp Báo Thiên và chùa Báo Thiên). Phải chăng điều này gợi ý E. Lucas đặt tên cho trò chơi của mình là trò chơi Tháp Hà Nội?

Dưới đây là nội dung bìa của hộp đựng trò chơi Tháp Hà Nội sản xuất lần đầu tiên tại Paris năm 1883 và hai tờ hướng dẫn qui tắc chơi. Đây là những tư liệu quí về lịch sử trò chơi. Dựa trên phân tích hình vẽ trên hộp đựng trò chơi, "bờ thành của tháp được mô tả tỉ mỉ đến từng chi tiết, người nông dân Annam vẽ rất thực, ...", có người cho rằng, thật sự đã có người bạn của E. Lucas mang các thông tin và trò chơi này từ Hà Nội về Paris. Cũng không hẳn là không có lí! Tuy nhiên, tác giả của [3] cho rằng người trên bụng có chữ A.U. là E. Lucas thì có lẽ là một sai lầm.

Trên tờ bìa có hình tháp 10 tầng, cây tre, người Annam và dòng chữ: *"La Tour d'Hanoï, Véritable casse-tête Annamite – Jeu, rapporté du Tonkin par le professeur N. Claus (de Siam) du collège Mandarin Li-Sou-Stian"* – Tháp Hà Nội, Trò chơi trí tuệ của người Annam, được mang về từ Bắc Kì bởi giáo sư N. Claus (của Siam), trường trung học Li-Sou-Stian. (*N. Claus de Siam* là đảo ngữ của *E. Lucas d'Amiens*, Amiens là quê của E. Lucas. *Li-Sou-Stian* là đảo ngữ của *Saint Louis*, trường trung học ở Paris, nơi Ông dạy học vào những năm đó.)

> **Bản dịch tờ hướng dẫn thứ nhất của trò chơi Tháp Hà Nội được sản xuất lần đầu:**
>
> **THÁP HÀ NỘI**  
> *Trò chơi trí tuệ của Annam*  
> *Trò chơi được đem về từ Đông Kinh bởi Giáo sư N. CLAUS (DE SIAM), Trường Cao đẳng Li-Sou-Stian!*
>
> Trò chơi này được tìm thấy, lần đầu, trong cuốn sách tiếng Quan thoại có minh họa *FER-FER-TAM-TAM*, đang được xuất bản, trong tương lai gần, bởi chính phủ Trung Hoa. Tháp Hà Nội có các đĩa, nhỏ dần, có số lượng thay đổi, mà chúng tôi làm bằng gỗ, có lỗ ở giữa. Ở Nhật Bản, Trung Quốc, và ở Đông Kinh, chúng được làm bằng sứ.
>
> Trò chơi có mục đích là dỡ bỏ các đĩa, và đặt vào cột bên cạnh, theo các qui tắc nhất định. Vui và bổ ích, dễ học và dễ chơi trong thành phố, ngoài nông thôn, trên chuyến du lịch, nó được tạo ra để mang đến kiến thức khoa học, giống mọi trò chơi kỳ thú và mới lạ của giáo sư N. CLAUS (của SIAM).
>
> Chúng tôi trao giải thưởng 1000 franc, 100 nghìn franc, một triệu franc, và nhiều hơn, cho ai hoàn thành, bằng việc dùng tay di chuyển tháp Hà Nội với $$64$$ đĩa, theo quy tắc của trò chơi. Chúng tôi nói ngay là cần số lần di chuyển là: $$18\,446\,744\,073\,709\,551\,615$$, nhiều hơn năm tỷ thế kỷ! Theo một truyền thuyết Ấn Độ, những người Brahmin đã tiếp nối nhau trong một thời gian dài để di chuyển $$64$$ đĩa vàng của Tòa tháp Brahma trong Đền Benares. Khi công việc hoàn thành, Tòa tháp và Brahma sẽ đổ, và lúc đó là thời điểm kết thúc của vũ trụ!
>
> *PARIS, BẮC KINH, TOKYO và SÀI GÒN — Trong các hiệu sách và tiểu thuyết — 1883 — Bản quyền đã giữ.*

> **Bản dịch tờ hướng dẫn thứ hai của trò chơi Tháp Hà Nội được sản xuất lần đầu tại Paris:**
>
> **Luật chơi và cách chơi trò chơi THÁP HÀ NỘI**
>
> Đế đặt nằm ngang; các cột thẳng đứng. Các đĩa đặt theo thứ tự từ lớn đến nhỏ từ thấp lên cao, tạo nên một Tòa tháp. Trò chơi đòi hỏi di chuyển các đĩa, bằng cách đặt chúng vào cột bên cạnh, một lần di chuyển một đĩa, theo luật sau:
>
> I. Sau mỗi di chuyển, các đĩa đều nằm trên một, hai, hoặc ba cột, theo thứ tự từ lớn đến nhỏ từ thấp lên cao.  
> II. Đĩa trên cùng của một trong ba cột được đặt vào cột trống.  
> III. Đĩa trên cùng của một trong ba cột đĩa được đặt lên một cột đĩa khác, nếu đĩa này nhỏ hơn các đĩa của cột khác.
>
> Trò chơi có thể dễ dàng tự khám phá, bằng việc giải quyết dần từ $$3, 4$$ và $$5$$ đĩa.
>
> Trò chơi luôn giải được và đòi hỏi thời gian chơi lâu khoảng gấp đôi mỗi khi cho thêm một đĩa vào Tòa tháp. Bất kì ai giải được bài toán cho tám đĩa, ví dụ, chuyển các đĩa từ cột 1 sang cột 2, cũng sẽ biết cách giải bài toán cho chín đĩa. Chỉ cần chuyển tám đĩa sang cột 3, rồi chuyển đĩa thứ chín sang cột 2, và mang tám đĩa từ cột 3 về cột 2. Bây giờ, khi thêm một đĩa vào trò chơi, tổng số di chuyển tăng gấp đôi, cộng với một, so với trước.
>
> | Số đĩa | Số lần chuyển |
> | :--- | :---: |
> | $$2$$ đĩa | $$3$$ lần |
> | $$3$$ đĩa | $$7$$ lần |
> | $$4$$ đĩa | $$15$$ lần |
> | $$5$$ đĩa | $$31$$ lần |
> | $$6$$ đĩa | $$63$$ lần |
> | $$7$$ đĩa | $$127$$ lần |
> | $$8$$ đĩa | $$255$$ lần |
>
> Với tốc độ một di chuyển mất một giây, cần bốn phút để chuyển tám đĩa.
>
> *Các biến thể của trò chơi:* Có thể thay đổi đến vô cùng điều kiện của bài toán tháp Hà Nội như sau: Khi bắt đầu, xếp các đĩa theo thứ tự bất kỳ lên một, hai, hay cả ba cột. Sau đó cần xây dựng lại tòa tháp trên một cột định trước. Với $$64$$ đĩa, số lần di chuyển là khổng lồ, số này dài $$50$$ chữ số. Xem thêm chi tiết trong chương nói về Baguenaudier ở: *TOÁN HỌC GIẢI TRÍ*, bởi Mr. Édouard Lucas, giáo sư toán học cao cấp tại Lycée Saint-Louis, Paris, 1883, Gauthier-Villars.

Trò chơi tháp Hà Nội vừa được phổ biến tại Paris năm 1883 đã được đón nhận rộng rãi vì sự đơn giản và hấp dẫn của nó. E. Lucas đã tỏ ra rất khôn khéo khi Ông cho sản xuất trò chơi tháp Hà Nội với $$8$$ đĩa, số đĩa vừa đủ để trò chơi không quá đơn giản (để chuyển hết $$8$$ đĩa từ cọc nguồn sang cọc đích, không nhầm lẫn, cần $$255$$ bước), cũng như không quá phức tạp (như trong trường hợp $$64$$ đĩa, phải mất $$5$$ tỉ thế kỷ).

Sau Paris, trò chơi Tháp Hà Nội được phổ biến ở nhiều nơi trên thế giới. Có lẽ W. W. Rouse Ball ([13], 1892) là người đầu tiên giới thiệu trò chơi tháp Hà Nội với độc giả tiếng Anh qua cuốn sách về trò chơi toán học: *Mathematical Recreations and Essays* (tái bản lần thứ sáu năm 1914, gồm cả phần trình bày công thức đệ qui $$2^n - 1$$ và truyền thuyết Brahma).

E. I. Ignatiev có lẽ là người đầu tiên giới thiệu trò chơi tháp Hà Nội với độc giả người Nga trong cuốn sách *Trong vương quốc sáng tạo hay Số học cho mọi người* (*В царстве смекалки*) xuất bản lần thứ nhất năm 1902 (xem [40]). Ông đã gọi trò chơi này là "bài toán Bắc Kì" (*Тонкинскій вопросъ*). Không biết vì lí do gì, Ông cũng gọi bài toán này là "chiếc mũ Trung Hoa". Trong Bài toán 89 (*Tháp Hà Nội – Bài toán Bắc Kì*, trang 152–156 của [40]), Ignatiev mô tả bài toán chuyển $$8$$ đĩa từ cọc $$A$$ sang cọc $$B$$ qua cọc trung gian, lập bảng chi tiết $$15$$ bước đầu tiên, chứng minh công thức truy hồi $$\Pi_n = 2 \cdot \Pi_{n-1} + 1 = 2^n - 1$$ (với $$n = 8$$ cho $$255$$ lần chuyển, và với $$n = 64$$ cho $$18\,446\,744\,073\,709\,551\,615$$ giây, tức hơn $$5$$ tỉ thế kỷ).

Hiện nay, trên mạng Internet có rất nhiều chương trình viết trên nhiều ngôn ngữ khác nhau và rất nhiều phần mềm với hình ảnh hướng dẫn trò chơi Tháp Hà Nội (với ba cọc hoặc bốn cọc, trò chơi Tháp Hà Nội cải biên: trò chơi Tháp Hà Nội với các đĩa màu, trò chơi Tháp Hà Nội xoay vòng, ...). Trò chơi Tháp Hà Nội cũng được cài đặt trên nhiều điện thoại. Ngoài ra, có thể tìm mua trò chơi Tháp Hà Nội làm bằng gỗ hoặc sứ tại các cửa hàng Việt Nam hoặc nước ngoài để giải trí.

*(Còn tiếp)*

---

## Tài liệu trích dẫn

[1] Phạm Trà Ân, *Bài toán Tháp Hà Nội*, Tạp chí Toán học và Tuổi trẻ, số 280, tháng 10-2000.

[2] Phạm Trà Ân, *Bài toán Tháp Hà Nội – Cái nhìn từ lý thuyết Độ phức tạp tính toán*, Tạp chí Thông tin Toán học, Tập 6, Số 2, tháng 8 năm 2002, trang 10–13.

[3] Vũ Đình Hòa, *Bài toán Tháp Hà Nội*, Tạp chí Toán Tuổi thơ 2, Số 68, tháng 10-2008.

[4] Nguyễn Xuân Tấn, *Bài toán "Tháp Hà Nội" – một bài toán hóc búa hơn một trăm năm nay*, Tạp chí Thông tin Toán học, Tập 6 Số 1, tháng 3, 2002, trang 2–4.

[5] Tạ Duy Phượng, *Trò chơi Tháp Hà Nội – Lịch sử và bài toán tổng quát*, Tạp chí Toán học và Tuổi trẻ, số 391 (2010), tháng 1-2010.

[6] Nguyễn Thị Hồng Phượng, *Thuật toán Frame–Stewart giải bài toán Tháp Hà Nội tổng quát*, Luận văn Cao học, Đại học Sư phạm Thái Nguyên, 2010.

[7] Mao Thị Hiền, *Trò chơi Tháp Hà Nội và một số vấn đề liên quan*, Luận văn Cao học, Đại học Quốc gia Hà Nội, 2013.

[8] Vũ Hoàng Đạo, *Bài toán Tháp Hà Nội với đĩa màu*, Luận văn Cao học, Đại học Khoa học, Đại học Thái Nguyên, 2015.

[9] Trần Thị Hồng Nhung, *Bài toán Tháp Hà Nội với chuyển động xoay vòng*, Luận văn Cao học, Đại học Khoa học, Đại học Thái Nguyên, 2015.

[10] Vũ Thu Trang, *Một số công thức truy hồi trong bài toán Tháp Hà Nội tổng quát*, Luận văn Cao học, Đại học Khoa học, Đại học Thái Nguyên, 2015.

[11] R. E. Allardice and A. Y. Fraser, *La Tour d'Hanoi*, Proceedings of the Edinburgh Mathematical Society 2 (1884), 50–53.

[12] M. Atkinson, *The cyclic Towers of Hanoi problem*, Information Processing Letters, Vol. 13, No. 3 (1981), 118–119. MR0645457 (83f:68004).

[13] W. W. Rouse Ball, *Mathematical Recreations and Essays*, Macmillan and Co., London, Sixth Edition (1914).

[14] Henry Ernest Dudeney, *The Canterbury Puzzles (and other curious problems)*, Thomas Nelson and Sons, Ltd., London, 1907; New York, E. P. Dutton and Company, 1908.

[15] Otto Dunkel, *Editorial note concerning advanced problem 3918*, Amer. Math. Monthly 48 (1941), 219.

[16] M. C. Er, *The Colour Towers of Hanoi: A Generalization*, The Computer Journal, Vol. 27 (1984), No. 1, 80–82.

[17] J. S. Frame, *Solution to advanced problem 3918*, Amer. Math. Monthly 48 (1941), 216–217.

[18] Ronald L. Graham, Donald E. Knuth, and Oren Patashnik, *Concrete Mathematics: A Foundation for Computer Science*, Addison-Wesley, Reading, MA, 1989. Second Edition, 1994.

[19] Andreas M. Hinz, *The Tower of Hanoi*, Enseign. Math. (2) 35 (1989), 289–321.

[20] Andreas M. Hinz, *Pascal's Triangle and the Tower of Hanoi*, American Mathematical Monthly, Vol. 99, No. 6, pp. 538–544, June–July 1992.

[21] Andreas M. Hinz, Sandi Klavžar, Uroš Milutinović, and Ciril Petr, *The Tower of Hanoi – Myths and Maths*, Birkhäuser, 2013, 2018.

[22] Zoltán Kátai, Lehel István Kovács, *Tower of Hanoi – where programming techniques blend*, Acta Univ. Sapientiae, Informatica 1, 1 (2009), pp. 89–108.

[23] Sandi Klavžar, Uroš Milutinović, and Ciril Petr, *On the Frame–Stewart algorithm for the multi-peg Tower of Hanoi problem*, Discrete Appl. Math. 120 (2002), no. 1–3, 141–157.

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

[36] *Symposium La "Tour d'Hanoi" – un casse-tête mathématique d'Édouard Lucas (1842–1891)*, Institut Henri Poincaré, Paris V, 5–8 février 2009.

[37] Yu-Kuo Wang, *Analysis on an Iterative algorithm of "The Tower of Hanoi problem" with Parallel Moves*, M. Sc. Thesis, Institute of Computer Science and Information Engineering, Chung Hua University, 1999.

[38] Derick Wood, *Towers of Brahma and Hanoi Revisited*, J. Recr. Math. 14 (1981), No. 1, 17–24.

[39] *Workshop on the Tower of Hanoi and Related Problems*, September 18–22, 2005, Maribor, Slovenia.

[40] E. I. Ignatiev, *Trong vương quốc sáng tạo hay Số học cho mọi người* (*В царстве смекалки*), Quyển 1, S.-Peterburg, 1914 (Tái bản lần thứ tư, tiếng Nga).
