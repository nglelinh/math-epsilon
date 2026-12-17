---
layout: epsilon_article
issue_slug: "so-09"
slug: "08-phep-bien-doi-fourier-co-y-nghia-vat-ly-gi"
section: "Toán học và đời sống"
title: "Phép biến đổi Fourier có ý nghĩa vật lý gì?"
author: "Job Bouwman"
pages: "49–53"
year: 2016
lang: vi
permalink: /epsilon/so-09/phep-bien-doi-fourier-co-y-nghia-vat-ly-gi/
---

*Job Bouwman (Nguyễn Vũ Duy Linh dịch)*

Hãy tưởng tượng bạn gõ một phím đàn dương cầm, khi đó dây đàn sẽ rung lên và tạo ra một sóng âm có dạng hình sin như ta vẫn biết trong lượng giác. Bây giờ tưởng tượng ba phím được nhấn cùng một lúc, làn sóng âm này sẽ không còn là hình sin nữa, mà là một cái gì đó hỗn độn và phức tạp hơn. Nhưng ẩn trong làn sóng âm thanh lộn xộn này chỉ là một mô hình đơn giản: Sau tất cả, hợp âm tạo ra này chỉ là ba phím đánh cùng lúc, và vì vậy sóng âm thanh lộn xộn chỉ là kết quả của sự tổng hợp của ba nốt (hay ba sóng sin). Và đó chính là một ví dụ của biến đổi Fourier.

Trong số này, Epsilon tiếp tục giới thiệu với độc giả phần bình luận từ bài viết của tác giả Job Bouwman đã được đăng ở Epsilon số 7: *Phép biến đổi Fourier có ý nghĩa vật lý gì?*

## 1. Stephen Scholnik

Thực sự tôi sử dụng phép biến đổi Fourier ... rất nhiều.

Đó là một công cụ toán học để phân tích tín hiệu, nó không có một sự tương tự chính xác về mặt vật lý (IMHO). Nhưng phải nói rằng: Sự tương tự tốt nhất mà tôi có thể nghĩ ra là nó cho ta biết giá trị tần số trung bình của một mẫu thử của, chẳng hạn như, một bản ghi âm. Như vậy nếu như đó là bản ghi âm của một bản nhạc, nói chung nó sẽ cho chúng ta biết năng lượng âm thanh trung bình (và pha) của mỗi nốt nhạc trong toàn bài. Nhưng điều đó cũng không đúng hẳn bởi vì mỗi nốt nhạc có sự hòa âm và phép biến đổi Fourier không thể phân biệt được sự hòa âm giữa nốt La và nốt La trong một quãng tám cao hơn.

Ngoài ra, như tôi đã nói, phép biến đổi Fourier cho bạn biết pha trung bình của mỗi tần số mà điều này thông thường lại không có một minh họa vật lý nào cả (mặc dầu bạn có thể nghe được những biến đổi pha động). Tệ hơn nữa là, một nốt nhạc càng gõ mạnh (tấn công sắc bén hơn và rơi xuống), phổ tần số của nó càng mờ. Như vậy có những tần số trong phép biến đổi có năng lượng đáng kể nhưng lại không tương ứng với một nốt nhạc nào cả. Do tất cả những lý do đó, sự tương tự hầu như là một sai lầm (thêm vào sau đó).

Tôi thích câu trả lời của Lionel Chiron. Ông ta đưa ra những ví dụ đích thực về những dữ liệu quan sát cụ thể tương ứng với phép biến đổi Fourier của một cái gì đó cụ thể. Ngoài ra câu trả lời của ông ta làm tôi nhớ rằng một bức ảnh toàn ký 3 chiều (thứ mà bất cứ ai đam mê khoa học đều biết và yêu thích) là một sự tương tự ở mức độ cao của phép biến đổi 2 chiều của cảnh mà nó xây dựng lại.

## 2. Konstantinos Konstantinides, Kỹ sư điện làm việc trên lãnh vực xử lý tín hiệu và mã hóa video

Một phép biến đổi Fourier (FT) một mình nó không có nghĩa gì cả. Đó là một hàm số. Đầu ra của phép biến đổi Fourier cho ta biểu diễn của tín hiệu trên miền tần số. Có khi làm việc với miền thời gian tiện hơn, có khi làm việc với miền tần số tiện hơn. Chẳng hạn như, nếu có ai đó bảo với bạn rằng đây là một bộ “lọc thông thấp”, bạn có thể hiểu rằng bộ lọc này sẽ lọc bỏ tất cả những tần số cao sau một phép lọc tần, mặc dầu biểu diễn trong miền thời gian (đáp ứng xung) có thể khá phức tạp.

![Bộ lọc High Pass, Low Pass và Band Pass](/public/epsilon/so-09/figures/fig08-01.svg)

Trong xử lý tín hiệu, tích chập trong miền thời gian tương ứng với phép nhân trong miền tần số. Điều này giúp ích rất nhiều khi bạn phân tích đáp ứng tần số của một hệ thống. Vậy là phép biến đổi Fourier có thể xem như một công cụ chuyển đổi qua lại giữa miền thời gian và miền tần số.

## 3. Samuel O. Ronsin, PhD, Toán ứng dụng

Thêm một ý về “ý nghĩa vật lý”, thật thú vị là phép biến đổi Fourier (cụ thể là dưới dạng trực giao) là “căn bậc hai” của toán tử “đảo chiều” $$\Phi : f \mapsto \Phi(f) = (x \mapsto f(-x))$$ trong một không gian $$L^2$$ nào đó, do vậy $$F \circ F = \Phi$$.

Điều này có ý nghĩa gì? Vâng, nếu bạn muốn phân tích toán tử “đảo chiều” một hàm nào đó thành hai toán tử giống nhau, phép biến đổi Fourier chính là cái bạn muốn tìm. Dầu rằng còn có thêm một vài ví dụ nữa ...

## 4. Norman Corbett, PhD, Toán ứng dụng

Đối với câu trả lời hiện có: Phép biến đổi Fourier được xây dựng nhờ những tần số điều hòa ... bội nguyên của một vài tần số cơ bản. Một trong những điểm tách rời với âm nhạc là ở chỗ các nốt nhạc tuân theo thang hàm mũ (hãy nghĩ về chiếc đàn piano của bạn). Điều này không có nghĩa là phổ của mọi quá trình vật lý đều bị ràng buộc theo kiểu như vậy.

Bên cạnh đó, các tính chất toán học của phép biến đổi Fourier đảm bảo rằng nó có thể xử lý dữ liệu âm thanh, hình ảnh, vết đen trên mặt trời, ẩn tinh, ... và làm lộ ra những đặc điểm vật lý cơ bản.

Phải chăng phép biến đổi Fourier có một nguyên nhân phát sinh cụ thể? Vâng! Joseph Fourier đã khởi đầu tất cả khi nghiên cứu về sự truyền nhiệt trong khí quyển. Ở đây phân tích tín hiệu ở tần số điều hòa là hết sức thỏa đáng ... (vâng cho mô hình tuyến tính).

Phép biến đổi Fourier có ý nghĩa vật lý gì không? Tất nhiên là có. Hãy xem xét nguyên nhân ban đầu thúc đẩy sự ra đời của nó. Nói rằng phép biến đổi Fourier chỉ đơn giản là một vấn đề trừu tượng cũng giống như nói Navier-Stokes không có cơ sở nào trong thực tại.

## 5. Singer Karthik, Kỹ sư điện xử lý tín hiệu số và điện tử số

Phép biến đổi Fourier (FT) là một mô hình/trừu tượng hóa toán học phân tích một tín hiệu thành những tín hiệu cơ bản cũng giống như một lăng kính nhận vào ánh sáng trắng và tách nó ra thành những tần số ánh sáng khác nhau. Không có sự tương tự nào tốt hơn. Trước hết, mỗi tín hiệu có một thành phần tần số chứ không phải là những đặc điểm của miền thời gian. Đa số những ai không phải là kỹ sư gặp khó khăn với khái niệm tần số. Hiểu khái niệm này trước và phép biến đổi Fourier sẽ trở nên dễ hiểu hơn.

Nói tóm lại, phép biến đổi Fourier cho phép bạn phân tích tín hiệu trong một miền xác định khác giúp ta hiểu thấu những thành phần tần số cơ bản tạo thành tín hiệu mà ta nghiên cứu. Nếu như bạn thật sự muốn phân tích nội dung của một tín hiệu bạn phải xem xét nó trong miền tần số. Đồ thị biên độ và tần số cho ta biết tần số nào là chủ đạo. Từ đó bạn có thể xác định chẳng hạn một tần số xác định chứa nhiễu và thiết kế một bộ lọc để lọc nhiễu đó đi. Hoặc giả bạn muốn làm suy yếu những tần số xác định và khuếch đại những tần số còn lại. Nó giúp bạn tạo hình tín hiệu như mong muốn.

## 6. Jonathan Roberts

Phép biến đổi Fourier là một phép biến đổi từ miền thời gian vào miền tần số. Nếu bạn áp dụng phép biến đổi Fourier cho một sóng cosine bạn sẽ có một đoạn thẳng đứng trên đồ thị. Mọi sóng phức tuần hoàn liên tục có thể tạo thành từ tổng của những chuỗi hình sin trực giao. Biến đổi của những sóng gián đoạn phát sinh lỗi gọi là hiện tượng Gibbs. Vài hình ảnh hữu ích:

![Sóng cosine, biến đổi Fourier và hiện tượng Gibbs](/public/epsilon/so-09/figures/fig08-02.svg)

*Nguồn: Steve on Image Processing, Frequency domain*

## 7. Henk Mulder

Phép biến đổi Fourier đo sự tương quan của một tín hiệu tuần hoàn và một chuỗi những hàm điều hòa hình sin. Đây là cách mà toán học làm theo đúng nghĩa đen: tính sự tương quan của mỗi hàm điều hòa đối với tín hiệu nhập vào.

Điều này cụ thể có nghĩa là phép biến đổi Fourier đo xem tín hiệu tuần hoàn giống hàm điều hòa tới mức nào. Đối với những hàm điều hòa chủ đạo, bạn có thể nhận ra. Nhưng nếu như có nhiều hàm điều hòa thì điều này sẽ khó khăn hơn. Đó chính là lý do tại sao bạn dùng phép biến đổi Fourier để có một bức tranh chính xác về sự hiện diện của tất cả các hàm điều hòa trong tín hiệu nhận vào.

Cần nói thêm là thật thú vị khi người chị em của phép biến đổi Fourier, phép biến đổi Laplace thực hiện chính xác cách làm đó với những hàm mũ. Nó tính tương quan của hàm mũ đối với những thành phần của hàm đầu vào và biểu diễn hàm này dưới dạng những hàm mũ. Vì hàm mũ có đạo hàm là chính nó, điều này cho phép bạn xử lý dễ dàng nhiều phương trình vi phân.

## 8. Michael Kownacki

Làm việc trong một xí nghiệp làm giàu uranium, tôi thường xuyên dùng phép biến đổi Fourier để lấy giá trị định lượng trong việc xử lý sự cố những máy móc đồ sộ sử dụng đầu ra của gia tốc kế. Mỗi vấn đề hiện ra như một tần số đặc biệt, *shaft alignment*, sự rung của chong chóng turbine, ... Bằng cách lấy tích phân bình phương của phép biến đổi Fourier trong một vùng tần số đặc biệt, tôi có thể tính được năng lượng của mỗi vấn đề cụ thể.

Tôi cũng có thể xác định được chuyển động rối làm giảm hiệu quả của cả quá trình. Tất cả những thứ bạn cần làm là lắc nhẹ một cái van đầu vào để thay đổi phân bố áp suất làm cho chuyển động rối biến mất. Một khi sự rung trong vùng rối biến mất, bạn biết rằng van được bố trí đúng.

Một vấn đề nghiêm trọng xảy ra với turbine là khi áp suất không đều chung quanh chu vi của nó (thường gọi là đột biến thứ cấp). Nó làm cho chong chóng turbine chết máy mỗi khi chúng quay, tạo thành sự rung chong chóng có thể làm gãy chong chóng. Đối với những máy lớn có tốc độ cao, điều này có thể khiến cho toàn bộ cái máy nổ tung đúng theo nghĩa đen.

## 9. Mil Ford

Tôi nghĩ rằng một ví dụ trong đề tài của tôi, một phần trong đó là xác định độ cao của thủy triều có thể bổ ích cho các bạn.

Thủy triều xuất hiện do lực hấp dẫn của mặt trời, mặt trăng, ...

Vì mặt trăng quay chung quanh quả đất và quả đất quay chung quanh mặt trời, chiều cao của thủy triều có dạng hàm sin / cos.

Tôi dùng một phương pháp gọi là Phân Tích Fourier Rời Rạc tạo thành trước Phân Tích Fourier dựa trên những điểm dữ liệu thay vì hàm.

Về căn bản chúng ta sẽ so trùng một lô những đường cong sin / cos, như là phép hồi quy phi tuyến tính đối với các điểm dữ liệu và biến đổi nó thành tần số ở đầu ra (đồ thị vẽ cái bạn nhận được sau cùng).

Kết quả là, chẳng hạn một tần số nửa ngày, chúng ta biết rằng hiệu ứng thủy triều là do sự quay của trái đất, biết tần số chúng ta dễ dàng tìm ra biên độ $$C_n$$.

Từ đó bạn có thể viết thành một hàm dài chẳng hạn như $$C_1 \cdot \sin(\cdots) + C_2 \cdot \sin(\cdots)$$. Vẽ hàm này ra giúp ta dự đoán thủy triều trong tương lai.

Tiến hành phép biến đổi bạn căn bản làm khi chuyển từ cõi thời gian sang không gian tần số.

## 10. David Tung, một nhà doanh nghiệp

Phép biến đổi Fourier kết hợp hai khái niệm vật lý: Tuần hoàn và cơ sở (đó là một tín hiệu tốt có thể phân tích thành các thành phần độc lập và các thành phần này có thể kết hợp lại tạo thành nguyên tín hiệu ban đầu).

Nhưng phép biến đổi Fourier tạo ra khái niệm tần số, một phần trong sự hiểu biết của chúng ta về thế giới vật lý, như vậy có thể cũng đúng khi nói rằng “tìm tần số tương ứng với tín hiệu chính là ý nghĩa vật lý của phép biến đổi Fourier”, nếu chúng ta quên đi vấn đề con-gà-và-quả-trứng.

## 11. Rod Schmidt

Trong tai trong có ốc tai cuộn xoắn lại. Tưởng tượng nó không xoắn nữa và trải dài ra. Nó là một hình nón dài và hẹp. Khi âm thanh vào tai, những tần số thấp hơn (bước sóng dài nhất) tạo thành cộng hưởng rung gần đầu lớn mở của hình nón. Những tần số cao (bước sóng ngắn nhất) gây ra những cộng hưởng rung tương tự gần đỉnh của hình nón. Như vậy các tần số được phân loại. Mỗi tần số tương ứng với một khoảng cách dọc theo hình nón.

Đối với phép biến đổi Fourier ngược ... hãy hình dung ra đúng điều đó, chỉ có điều bộ phim được chiếu ngược lại.

## 12. Lionel Chiron

Liên quan với câu hỏi của bạn, phép biến đổi Fourier có thể xem như một hiện tượng tự nhiên... chẳng hạn nó là trường hợp của tinh thể học khi những đốm quan sát được là phép biến đổi Fourier của cấu trúc tinh thể dưới phép rọi X-quang, đó là trường hợp của MRI khi tín hiệu đăng ký ($$k$$-không gian) là phép biến đổi Fourier trực tiếp của hình ảnh mà chúng ta muốn khám phá, đó là trường hợp của Quang Học Fourier: hiện tượng nhiễu xạ sinh ra (trong một chừng mực gần đúng phụ thuộc vào khoảng cách) một phép biến đổi Fourier của hình ảnh trước màn chắn.

Điều này là khả dĩ vì tất cả những hiện tượng nói trên dựa trên một sự kiện là có những hiện tượng thiên nhiên có thể được mô hình hóa một cách chính xác nhờ một tần số và một biên độ ... Tổng quát hơn Cơ Học Lượng Tử sử dụng khái niệm phép quay trong không gian trừu tượng và can thiệp nhiều hơn so với vật lý cổ điển ... và do vậy sự xuất hiện tự nhiên của phép biến đổi Fourier vốn mang lại một cách nhìn mới của cùng một hiện tượng lại càng “tự nhiên” hơn nữa ...

Với Cơ Học Lượng Tử, khái niệm tần số quả thật đã mở rộng sang cơ học ... Rõ ràng nó không chỉ giới hạn trong quang học và âm thanh ...
