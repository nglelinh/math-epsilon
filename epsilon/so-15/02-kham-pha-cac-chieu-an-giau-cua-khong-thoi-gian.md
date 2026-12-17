---
layout: epsilon_article
issue_slug: "so-15"
slug: "02-kham-pha-cac-chieu-an-giau-cua-khong-thoi-gian"
section: "Toán học thường thức"
title: "Khám phá các chiều ẩn giấu của không thời gian"
author: "Nguyễn Ái Việt"
pages: "5–15"
year: 2019
lang: vi
permalink: /epsilon/so-15/kham-pha-cac-chieu-an-giau-cua-khong-thoi-gian/
---

*Nguyễn Ái Việt (Viện Công Nghệ Thông Tin, Đại Học Quốc gia Hà Nội)*

## Giới thiệu

Chúng ta sống trong không gian bao nhiêu chiều? Tại sao chúng ta thường quan niệm không gian mà chúng ta đang sống lại có 3 chiều và thời gian chỉ có 1 chiều? Nếu có những chiều còn bị ẩn giấu, làm thế nào để khám phá ra chúng? Nếu các chiều ẩn giấu là gián đoạn, chúng ta có thể định nghĩa đạo hàm theo các hướng gián đoạn. Hình học Riemann mở rộng sẽ bao gồm tất cả các tương tác vật lý mà chúng ta biết. Cấu trúc toán học được xây dựng một cách thủ công dựa trên trực giác đơn giản như vậy dẫn đến hình học không giao hoán, một trong những cấu trúc hình học tổng quát và hiện đại nhất. Nội dung của bài viết dựa trên bài giảng đại chúng nhân ngày hội Toán học 2017. Qua đó tác giả cũng trao đổi về một cách đào tạo Toán học khác so với luyện thi cho các kỳ thi Toán Quốc tế.

## Sóng hấp dẫn và hình học Riemann

Giải thưởng Nobel năm 2017 được trao cho R. Weiss, B. Barish và K. Thorne về việc quan sát được sóng hấp dẫn tại LIGO vào ngày 14 tháng Chín năm 2015. Đây là chứng minh thực nghiệm cuối cùng của hình học Riemann 4 chiều, trong đó 3 chiều không gian và 1 chiều thời gian, do A. Einstein và D. Hilbert xây dựng năm 1915. Dựa trên lý thuyết này A. Einstein đã tiên đoán sự tồn tại của sóng hấp dẫn vào năm 1916.

Hình học Riemann là hình học của không gian Euclide 4 chiều bị cong đi. Để dễ tưởng tượng, chúng ta sẽ xét một không gian 2 chiều bị cong đi như trong Hình 1. Một cách trực giác, chúng ta sẽ tưởng tượng có một mặt phẳng đàn hồi, làm bằng cao su chẳng hạn. Nếu chúng ta đặt một vật nặng lên mặt cao su đó, vật nặng sẽ tạo nên một chỗ lõm và mặt cao su trở nên cong đi xung quanh vật nặng đó. Nếu chúng ta thả một viên bi lên mặt cong, viên bi sẽ bị "hút" về phía vật nặng.

![Không gian 2 chiều cong và vật nặng](/public/epsilon/so-15/figures/fig02-1.svg)

Einstein cũng quan niệm như vậy trong không thời gian 4 chiều, các vật có khối lượng sẽ làm cong không thời gian xung quanh chúng và hút các vật có khối lượng khác. Như vậy, tương tác hấp dẫn có bản chất hình học, mô tả độ cong của không thời gian.

![Sáp nhập hai lỗ đen tạo ra sóng hấp dẫn](/public/epsilon/so-15/figures/fig02-2.svg)

Khi chúng ta xem xét các chiều không gian bình đẳng với chiều thời gian, các đại lượng hình học không còn cố định nữa, các khái niệm độ cong, độ dài, góc đều thay đổi theo thời gian. Chính sự dao động, nhảy nhót và truyền tín hiệu này là sóng hấp dẫn. Tín hiệu sóng hấp dẫn quan sát được tại LIGO là từ một sự kiện xảy ra cách đây 1.3 tỷ năm, hai lỗ đen sáp nhập vào nhau, tạo thành một chấn động khủng khiếp làm biến dạng vũ trụ (Hình 2). Dao động này truyền với vận tốc ánh sáng về đến với chúng ta sau 1.3 tỷ năm.

Thí nghiệm tại LIGO được thiết lập tại hai địa điểm cách nhau hơn 3 nghìn km trên nước Mỹ, và cùng bắt được tín hiệu giống hệt nhau, đo được dao động thay đổi bất thường về độ đo chiều dài với độ chính xác vô cùng cao với các công nghệ hiện đại nhất.

Như vậy, sau 100 năm, chúng ta đã chứng minh được quan điểm không thời gian cong của Einstein-Hilbert là đúng đắn. Câu hỏi còn lại là không thời gian chúng ta đang sống có thực chỉ có 4 chiều hay không?

## Chúng ta sống trong không thời gian bao nhiêu chiều?

Từ khi toán học mới ra đời, chúng ta đã thường nghĩ rằng không gian có 3 chiều. Chúng ta coi điều đó là hiển nhiên. Có lẽ điều đó xuất phát từ quan sát trực giác góc phòng của chúng ta.

Mọi vị trí, đồ vật đều có thể mô tả bởi độ cao, bề rộng và bề dài, tương ứng với khoảng cách tới tường nhà. Quan niệm thời gian về thời gian 1 chiều gắn liền việc đo thời gian bằng đồng hồ quả lắc, cho dù hiện nay, người ta đo thời gian bằng rất nhiều công cụ tinh vi hơn.

Như vậy, chúng ta mô tả mọi sự kiện bởi 4 số thực $$(x, y, z, t)$$, trong đó $$x$$, $$y$$ và $$z$$ là các tọa độ không gian, còn $$t$$ là thời gian. Theo quan niệm này, sự kiện hoặc vị trí của đối tượng vật chất tồn tại được xác định bằng địa điểm và thời điểm.

Trong vật lý cổ điển điều đó tuyệt đối đúng. Tại một thời điểm cho trước, chỉ có thể có một sự kiện xảy ra tại một địa điểm. Ở nhà hát, trong một buổi diễn, một ghế chỉ dành cho một người. Trên máy bay và các phương tiện giao thông cũng vậy.

Quan niệm về không gian và thời gian của Einstein hoàn toàn dựa trên việc mô tả sự kiện bằng 4 số thực như trên. Liệu trong thực tế điều đó có phải là tuyệt đối?

Chúng ta sẽ chỉ ra một số trường hợp mà chúng ta đã vi phạm quan niệm không gian sự kiện 4 chiều nói trên trong thực tế.

Trước hết, trong tư duy phán đoán chúng ta cho rằng tại một thời điểm, một vị trí có nhiều khả năng xảy ra các sự kiện khác nhau. Khi phán đoán, chúng ta phải xem xét các sự kiện đồng thời và bình đẳng. Nếu sử dụng công cụ hình học cho việc phán đoán như thế, không gian sự kiện 4 chiều không đủ. Chỉ có một chìa khóa trong chùm chìa khóa mở được một lỗ khóa trong thực tế. Nhưng trong phán đoán, các chìa khóa đều bình đẳng.

Tương tự, các cô gái cần chọn một người trong số nhiều chàng trai để tới đám cưới chỉ có một chú rể được lựa chọn. Ai sẽ là người chồng cần chọn? Trong các khả năng, nhiều tham số như tuổi tác, sức khỏe, tính nết, đạo đức, tiền bạc,... đã phải tính đến. Điều đó cho thấy khi chọn lựa, các cô gái đã phải làm việc trong một không gian không chỉ mô tả bởi 4 chiều. Sự kiện đám cưới 4 chiều, chỉ có một chú rể phải thỏa mãn các tham số ẩn giấu khác.

Trong thế giới lượng tử của đối tượng vi mô từ nguyên tử trở xuống, mọi khả năng đều có thể đồng thời xảy ra. Hệ thức bất định nổi tiếng của W. Heisenberg cho rằng mọi sự kiện trong thế giới vi mô đều có sự bất định về tọa độ, thời gian, xung lượng và năng lượng. Một hạt điện tử có thể đồng thời tồn tại ở nhiều nơi trong cùng một lúc. Vì vậy tại một địa điểm, một thời điểm cũng có thể có nhiều khả năng khác nhau có thể xảy ra.

Trong thế giới lượng tử, chúng ta không thể trông cậy vào trực giác chỉ dựa trên quan sát bằng mắt thường. Mọi khả năng đều phải tính đến. Tại tọa độ không thời gian $$(x, y, z, t)$$ có thể có nhiều sự kiện khả dĩ và đều "xảy ra" theo quan điểm lượng tử. Trong thực tế, ngoài các chiều vật lý, còn có các chiều xã hội, tâm lý, ý thức còn phức tạp và trừu tượng hơn, gây ra những bất định còn cao hơn.

Điều đó ảnh hưởng thế nào đến quan niệm về không thời gian?

## Các chiều không thời gian còn ẩn giấu

Việc phát hiện ra các chiều còn ẩn giấu sẽ đem tới những nhảy vọt hết sức to lớn về mặt nhận thức. Chúng ta có thể lấy ví dụ sinh động nhất về sự khác biệt về nhận thức giữa loài tinh tinh bò bằng 4 chân, quan niệm thế giới như không gian 2 chiều và người đứng thẳng, biết có thế giới 3 chiều.

![Vật chất và tương tác trong mô hình chuẩn](/public/epsilon/so-15/figures/fig02-3.svg)

Chúng ta sẽ xem xét khả năng mở rộng không thời gian 4 chiều của Einstein với một số chiều còn ẩn giấu để giữ được các thành tựu của hình học Riemann 4 chiều. Bên cạnh đó chúng ta sẽ xem xét việc mở rộng đó có mô tả được những điều gì bên cạnh tương tác hấp dẫn và liệu chúng có mô tả được các thành tựu mới nhất của vật lý hay không.

Bức tranh về vật chất và các tương tác của chúng ta ngày nay là Mô hình chuẩn do A. Salam, S. Weinberg và S. Glashow [1] đề xuất đơn giản hơn rất nhiều so với bảng tuần hoàn của Mendeleev, chỉ gồm các hạt quark, lepton, các tương tác mạnh, yếu, điện từ và hạt Higgs như trong Hình trên.

Trong mô hình trên về vật chất và tương tác, phía trái chúng ta có 6 hạt quark màu tím và 6 hạt lepton màu xanh lá cây. Tương tác mạnh mô tả bằng các hạt gluon $$g$$, tương tác yếu và tương tác điện từ mô tả bằng các hạt photon $$\gamma$$, $$Z$$ và $$W$$ màu đỏ. Hạt Higgs $$H$$ màu vàng sinh khối lượng cho các hạt còn lại.

Trong Mô hình Chuẩn, các tương tác mạnh, yếu và điện từ, được xây dựng xuất hiện nhờ một lý thuyết dựa trên đối xứng địa phương $$SU(3)$$ và $$SU(2) \times U(1)$$ do C.N. Yang và R. Mills tìm ra từ năm 1954 [2]. Như vậy, chúng ta có được tương tác hấp dẫn là nhờ hình học Riemann trong không thời gian 4 chiều, còn các tương tác khác có được là nhờ lý thuyết Yang-Mills.

Câu hỏi đặt ra là: Liệu có thể mở rộng hình học Riemann của không thời gian 4 chiều bằng cách bổ sung thêm các chiều ẩn giấu để có thể có được tất cả các tương tác trong Mô hình Chuẩn?

Năm 1921, Th. Kaluza [3] đề xuất mở rộng hình học Riemann 4 chiều sang 5 chiều. Lý thuyết này mô tả đồng thời tương tác hấp dẫn và tương tác điện từ. Einstein đã ủng hộ ý tưởng này cho đến cuối đời, coi đây là phương pháp để mô tả mọi tương tác của tự nhiên. Trong thực tế, từ những năm 1980 cho đến nay, vật lý hiện đại cũng phát triển theo hướng mở rộng hình học Riemann vào nhiều chiều để thống nhất các tương tác bằng các lý thuyết hình học: siêu hấp dẫn 11 chiều, lý thuyết dây 26 chiều, lý thuyết siêu dây 10 chiều. Các lý thuyết này đều có những thành tựu to lớn về mặt toán học và vật lý. Tuy nhiên, do sử dụng các chiều compact và liên tục nên các lý thuyết này đều chứa vô hạn các hạt có khối lượng không quan sát được trong thực tế.

Để tránh việc này, người ta có thể nghĩ đến các chiều ẩn giấu gián đoạn. Chẳng hạn chiều bên trong có thể là $$N$$ điểm. Khi đó, lý thuyết sẽ có hữu hạn hạt, việc tính toán với các đại lượng hữu hạn và kiểm chứng thực tế cũng dễ dàng hơn.

## Đạo hàm và chiều gián đoạn

Khi không gian cong thậm chí xoắn, hoặc có những đặc trưng topo phức tạp, kỳ dị, việc xác định chiều của không gian này bằng trực giác không đơn giản như nhìn vào góc phòng. Chiều của không gian được xác định nhờ đạo hàm. Đường cong có tiếp tuyến tại mọi điểm là đường thẳng, ứng với đạo hàm theo một biến duy nhất, do đường cong là một chiều.

Tại mọi điểm trên một mặt cong bất kỳ, đều có một mặt tiếp xúc, ứng với đạo hàm theo hai biến độc lập liên tục, như vậy mặt cong là hai chiều. Một cách tổng quát, một không gian cong $$n$$ chiều bất kỳ sẽ có một không gian tiếp xúc là không gian Euclide $$n$$ chiều $$\mathbb{R}^n$$, và sẽ có đạo hàm theo $$n$$ biến độc lập. Những khái niệm này, học sinh trung học dù chưa biết đến không gian $$n$$ chiều cũng có thể nắm được khá dễ dàng.

Vấn đề đặt ra như sau: Nếu các chiều ẩn giấu là gián đoạn, làm thế nào chúng ta có thể quan sát được chúng.

Trong bài này chúng ta sẽ chỉ hạn chế với một chiều thứ 5 gián đoạn, bên cạnh 4 chiều không thời gian liên tục. Việc mở rộng với nhiều chiều gián đoạn hoàn toàn tương tự và dễ dàng.

Theo logic ở trên, nhận thức chiều của không gian thông qua khái niệm đạo hàm. Như vậy, đối với chiều gián đoạn, đạo hàm sẽ được định nghĩa thế nào? Điều này hoàn toàn đơn giản với học sinh trung học. Giả sử trong chiều gián đoạn thứ 5 bên cạnh 4 chiều liên tục không gian và thời gian ta có $$N$$ điểm $$x_0, x_1, \dots, x_{N-1}$$ gián đoạn. Để đơn giản chúng ta sẽ chỉ xét trường hợp các điểm nói trên cách đều nhau một khoảng không đổi $$\delta x = 1/m$$. Khi đó đạo hàm thứ 5 tại điểm $$i$$ được định nghĩa khá trực giác như sau:

$$\partial_5 f(i) = m(f(i + 1) - f(i - 1))/2 \tag{1}$$

Đối với các điểm ở đầu mút $$x_0$$ và $$x_{N-1}$$ ta có thể có hai cách định nghĩa. Cách thứ nhất tương ứng với việc các điểm gián đoạn nằm trên một đường cong mở có định nghĩa như sau:

$$\partial_5 f(0) = m(f(1) - f(0))$$

$$\partial_5 f(N - 1) = m(f(N - 2) - f(N - 1)). \tag{2}$$

Cách thứ hai ứng với việc các điểm gián đoạn nằm trên một đường cong đóng, được định nghĩa như sau:

$$\partial_5 f(0) = m(f(1) - f(N - 1))/2$$

$$\partial_5 f(N - 1) = m(f(N - 2) - f(N - 1))/2 \tag{3}$$

Trong trường hợp không gian trong có 2 điểm gián đoạn, chúng ta sẽ dùng khái niệm đạo hàm như sau:

$$\partial_5 f(0) = m(f(1) - f(0))$$

$$\partial_5 f(1) = m(f(0) - f(1)). \tag{4}$$

Với định nghĩa chiều bên trong gián đoạn và đạo hàm theo chiều gián đoạn như vậy, chúng ta hoàn toàn có thể xây dựng hình học Riemann với các chiều bên trong gián đoạn.

Trong hình học Riemann thông thường, các đại lượng hình học như độ đo, độ cong, liên thông, độ xoắn đều mô tả bằng các tensor hiệp biến, trong đó các biến không gian và thời gian đều đóng vai trò bình đẳng. Điều đó có nghĩa là ở đâu có đạo hàm theo một biến không gian và thời gian thì cũng có đạo hàm theo các biến còn lại. Mở rộng với các chiều gián đoạn chỉ đơn thuần là trong các biểu thức, chúng ta bổ sung thêm định nghĩa đạo hàm theo chiều gián đoạn bên cạnh các đạo hàm theo không thời gian.

Năm 1995, Viet và Wali đã xây dựng thành công hình học Riemann cho không thời gian mở rộng với một chiều gián đoạn có 2 điểm [4]. Nói một cách khác lý thuyết này có hai lá không thời gian 4 chiều. Trong lý thuyết mở rộng này, chúng ta sẽ có một cặp trường hấp dẫn và một cặp trường điện từ. Trong mỗi cặp, một trường là không có khối lượng và một trường có khối lượng. Trong trường hợp các trường có khối lượng triệt tiêu, chúng ta có được lại kết quả của Kaluza, mà không cần chiều bên trong liên tục.

Điều lý thú hơn là hình học Riemann mở rộng này có thể xây dựng chặt chẽ về mặt toán học dựa trên các khái niệm của hình học không giao hoán do A. Connes [5] đề xuất, như là bước phát triển tự nhiên của hình học thông thường.

Câu hỏi được đặt ra là: Ý nghĩa thực tế của chiều gián đoạn thứ 5 là gì và tại sao lại có 2 điểm?

Năm 1989, A. Connes và J. Lott [6] đề xuất mô hình như sau: Các hạt xoắn trái sống trên một lá không thời gian 4 chiều và các hạt xoắn phải sống trên một lá không thời gian 4 chiều khác. Như vậy không thời gian thực sự sẽ có thêm một chiều gián đoạn gồm 2 điểm. Chiều gián đoạn này được thể hiện bằng sự tồn tại của các hạt vật lý xoắn phải và xoắn trái.

Trong mô hình không thời gian Connes-Lott phẳng, lý thuyết Yang-Mills sẽ tự động bao gồm cả hạt Higgs, như là thành phần thứ 5 của các hạt truyền các tương tác yếu và điện từ.

Lý thuyết Viet-Wali tuy lý thú ở việc trường điện từ xuất hiện cùng với trường hấp dẫn trong một hình học Riemann mở rộng, nhưng chưa bao gồm được tương tác yếu và tương tác mạnh là các lý thuyết Yang-Mills dựa trên đối xứng phi Abel $$SU(3)$$ và $$SU(2)$$.

Năm 2015, Việt và Dự [7] chứng minh được một định lý quan trọng: chỉ có thể mở rộng lý thuyết Việt-Wali để hình học Riemann với một chiều ẩn giấu gián đoạn gồm 2 điểm, bao gồm các trường Yang-Mills phi abel trong 2 trường hợp. Trong trường hợp thứ nhất, trường Yang-Mills trên một lá không thời gian phải là abel. Trong trường hợp thứ hai, trường Yang-Mills trên cả hai lá không thời gian phải giống hệt nhau.

Điều thú vị là trường hợp thứ nhất áp dụng được cho tương tác yếu và điện từ. Trong Mô hình chuẩn các tương tác yếu và điện từ dựa trên lý thuyết Yang-Mills với nhóm phi abel $$SU(2) \times U(1)$$ cho các hạt xoắn trái và nhóm abel $$U(1)$$ cho các hạt xoắn phải. Mặt khác, trường hợp thứ hai áp dụng được cho tương tác mạnh nếu tương tác mạnh là trường Yang-Mills với cùng nhóm đối xứng phi abel $$SU(3)$$ cho hạt xoắn phải và xoắn trái. Nói một cách khác, mọi tương tác của tự nhiên đều là thành phần mở rộng của hình học Riemann với chiều ẩn giấu gián đoạn.

Để có cả các tương tác mạnh yếu và điện từ trong hình học Riemann mở rộng, chúng ta có thể đưa vào thêm 2 chiều gián đoạn là chiều thứ 5 và thứ 6 của không thời gian và áp dụng định lý Việt-Dự 2 lần. Lần thứ nhất, hình học Riemann 6 chiều sẽ bao gồm hình học Riemann 5 chiều và trường Yang-Mills phi abel $$SU(2) \times U(1)$$ trên lá không thời gian 5 chiều thứ nhất và trường Yang-Mills abel $$U(1)$$ trên lá thứ hai.

Áp dụng định lý Việt-Dự lần thứ hai, hình học Riemann 5 chiều sẽ bao gồm hình học Riemann 4 chiều của Hilbert-Einstein và trường tương tác mạnh với đối xứng phi abel $$SU(3)$$ cho cả hai lá không thời gian 4 chiều cho các hạt xoắn phải và xoắn trái. Trong khi đó, lý thuyết Yang-Mills 5 chiều với đối xứng phi abel $$SU(2) \times U(1)$$ chính là lý thuyết Connes-Lott cho tương tác yếu và điện từ bao gồm cả các hạt Higgs.

Nói tóm lại, hình học Riemann mở rộng với 2 chiều gián đoạn bao gồm tất cả tương tác của tự nhiên và hạt Higgs như là thành phần của trường hấp dẫn mở rộng. Đặc biệt lý thuyết này giải thích được tính chất đối xứng của tương tác mạnh và tương tác yếu điện từ. Nói một cách khác, chúng ta đã quan sát được các chiều ẩn giấu gián đoạn thông qua sự tồn tại của các tương tác mạnh, yếu, điện từ và hạt Higgs.

Lý thuyết đẹp đẽ này chỉ dựa trên định nghĩa đơn giản về đạo hàm theo các chiều gián đoạn mà học sinh trung học cũng có thể hiểu như trên. Nói cách khác là cấu trúc hình học không giao hoán của hình học hiện đại cùng với lý thuyết thống nhất các tương tác của vật lý hiện đại tự động xuất hiện một cách đẹp đẽ nhờ 2 chiều ẩn giấu gián đoạn.

## Chiều ẩn giấu thứ 6 và vật chất tối

Chiều thứ 5 theo quan niệm của Connes và Lott mô tả hai lá không thời gian cho các hạt vật chất xoắn phải và xoắn trái chúng ta quan sát được trong Mô hình Chuẩn. Chúng ta có câu hỏi cuối cùng: Ý nghĩa thực tế chiều ẩn giấu thứ 6 là gì? Có một mô hình khả dĩ để lý giải chiều thứ 6 như sau: chúng ta có thể cho rằng trên lá không thời gian 5 chiều thứ nhất chúng ta có các vật chất của Mô hình Chuẩn, trên lá không thời gian 5 chiều thứ hai là các vật chất mới mà chúng ta chưa từng biết tới.

![Mô hình không thời gian 4 lá](/public/epsilon/so-15/figures/fig02-4.svg)

Điểm thú vị là từ các quan sát về vũ trụ, người ta đã chứng minh được rằng, các vật chất của Mô hình Chuẩn chỉ chiếm chưa tới 5% tổng số vật chất có trong vũ trụ. Khoảng 25% vật chất của vũ trụ là vật chất tối. Như vậy, chiều thứ 6 có thể mô tả sự hiện diện vật chất tối. Trường Yang-Mills $$U(1)$$ nói trên sẽ mô tả một trường photon mới là photon tối, có khối lượng và truyền tương tác thứ 5 của vật chất như một số nhà vật lý đã đề xuất [8].

## Kết luận

Mục đích của bài viết này là chỉ ra rằng các khái niệm trừu tượng của Toán học hiện đại như hình học Riemann không giao hoán và bài toán thống nhất mọi tương tác của tự nhiên có thể hiểu được nhờ việc phân tích sâu sắc khái niệm chiều và đạo hàm gián đoạn là một khái niệm chúng ta đã biết từ trung học. Không thời gian mà chúng ta đang sống có thể bao gồm các chiều gián đoạn cũng có thể hiểu là 4 lá không thời gian 4 chiều.

## Tài liệu

[1] S. Weinberg, *Physical Review Letters* 19 (21) (1967), 1264–1266A.

[2] C.N. Yang and R. Mills, *Physical Review* 96 (1) (1954), 191–195.

[3] Th. Kaluza, *Sitzungsber. Preuss. Akad. Wiss. Phys. Math. Klasse* (1927), 996.

[4] N.A. Viet and K.C. Wali, *Int. J. Mod. Phys.* 11 (13) (1996), 2403.

[5] A. Connes, *Noncommutative Geometry*, Academic Press, San Diego, CA (1994), 661.

[6] A. Connes and J. Lott, *Nucl. Phys. B* 18 (Proc. Suppl.) (1990), 29.

[7] N.A. Viet and P.T. Du, *Modern Physics Lett.* A32 (18) (2017), 1750095.

[8] S. Carroll, *Spacetime and Geometry: An Introduction to General Relativity* (2003), ISBN 0-8053-8732-3.
