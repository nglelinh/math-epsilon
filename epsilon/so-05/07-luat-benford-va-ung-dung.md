---
layout: epsilon_article
issue_slug: "so-05"
slug: "07-luat-benford-va-ung-dung"
section: "Toán học & Ứng dụng"
title: "Luật Benford và những ứng dụng thú vị"
author: "Trần Nam Dũng, Đặng Nguyễn Đức Tiến"
pages: "61–68"
year: 2015
lang: vi
permalink: /epsilon/so-05/luat-benford-va-ung-dung/
---

*Trần Nam Dũng – Đặng Nguyễn Đức Tiến*  
*(Đại học Khoa học Tự nhiên, ĐHQG-TP.HCM – Đại học Trento, Italia)*

## Lời giới thiệu

Luật Benford (*Benford's Law*) hay còn gọi luật chữ số thứ nhất (*First Digit Law*) là một luật khá nổi tiếng trong toán học và đã được giới thiệu trong nhiều bài viết trên các diễn đàn cũng như ở một số giáo trình toán học ở bậc đại học. Trong bài viết này của Epsilon, chúng tôi muốn giới thiệu với độc giả một cách tiếp cận với định luật kỳ lạ này thông qua một bài giảng toán học của nhà toán học nổi tiếng Vladimir Arnold mà người viết may mắn có dịp được nghe trực tiếp. Bên cạnh đó, chúng tôi cũng nhân bài viết này giới thiệu với độc giả một số ứng dụng rất thú vị của định luật tưởng chừng như "vô bổ" này!

## 1. Câu chuyện của nhà toán học Vladimir Arnold

Câu chuyện dưới đây tôi, Trần Nam Dũng, được nghe trực tiếp từ Vladimir Arnold, nhà toán học nổi tiếng người Nga khi ông nói chuyện với học sinh chuyên toán ở Mát-xcơ-va (Moscow, thủ đô nước Nga hiện nay). Câu chuyện này khá sâu sắc và đòi hỏi những kiến thức toán học nhất định.

Vladimir Arnold bắt đầu buổi nói chuyện bằng câu hỏi: "Em nào cho tôi biết, $$2^{100}$$ bắt đầu bằng chữ số nào?"

Ái chà, câu này lạ đây. Nếu tìm chữ số tận cùng của $$2^{100}$$ thì dễ, cái này học sinh lớp 7 cũng biết. Chữ số tận cùng của $$2^n$$ khi $$n = 1, 2, 3, 4, 5, 6, \dots$$ sẽ lần lượt là $$2, 4, 8, 6, 2, 4, 8, 6, 2, \dots$$ có nghĩa là chúng tuần hoàn với chu kỳ $$4$$ và ta có ngay $$2^{100}$$ tận cùng bằng $$6$$.

Ta thử tìm xem chữ số đầu tiên của $$2^n$$ ($$n = 0, 1, 2, \dots$$) có quy luật tuần hoàn gì không:

1, 2, 4, 8, 1, 3, 6, 1, 2, 5, 1, 2, 4, 8, 1, 3, 6, 1, 2, 5, 1, 2, 4, 8, 1, 3, 6, 1, 2, 5, 1, 2, 4, 8, 1, 3, 6, 1, 2, 5 ...

Dường như là cũng có quy luật, cụ thể là dãy số 1, 2, 4, 8, 1, 3, 6, 1, 2, 5 (độ dài 10) được lặp lại. Như vậy đáp số là 1!

Một học sinh giơ tay: "Dạ thưa giáo sư, đáp số là 1 ạ!".

"Đúng! Giỏi lắm! Em có thể giải thích tại sao?"

"Dạ thưa, em quan sát thấy dãy các chữ số đầu tiên của $$2^n$$ là tuần hoàn với chu kỳ 10, từ đó em tính được $$2^{100}$$ có chữ số đầu tiên giống $$2^0, 2^{10}, 2^{20}$$ và bằng 1 ạ."

"Một nhận xét không tồi! Nhưng em có thể chứng minh được nhận xét đó không?"

"Dạ em chưa chứng minh được, nhưng em nghĩ là nó đúng, em đã thử đến tận $$n = 40$$ rồi ạ!"

"Đúng là có quá nhiều nguyên nhân để em tin dự đoán của mình là đúng. Em đã thử đến 40 và thấy quy luật lặp đi lặp lại. Hơn nữa tôi lại báo cho em biết là em đã nói đáp số đúng. Tuy nhiên, trong toán học, nếu một dự đoán chưa được chứng minh thì nó vẫn chỉ là dự đoán, cho dù nó được thử cho đến 1 triệu hay 1 tỉ. Có những mệnh đề chỉ sai ở bước thứ một triệu lẻ một!"

"Nhưng thưa giáo sư, trong trường hợp của chúng ta thì phát biểu của bạn Kolia đúng hay sai ạ?" Một học sinh nôn nóng hỏi.

"Các em thử tính tiếp xem sao!"

"Ôi, sai rồi ạ! Ở hàng chục thứ 5, từ $$2^{40}$$ đến $$2^{49}$$, các chữ số đầu tiên là 1, 2, 4, 8, 1, 3, 7, 1, 2, 5." Xuất hiện chữ số 7 ngoại lai nằm ngoài quy luật.

Tiếp tục tính các chục tiếp theo, ta lần lượt được:
- 50–59: 1, 2, 4, 9, 1, 3, 7, 1, 2, 5
- 60–69: 1, 2, 4, 9, 1, 3, 7, 1, 2, 5
- 70–79: 1, 2, 4, 9, 1, 3, 7, 1, 3, 6
- 80–89: 1, 2, 4, 9, 1, 3, 7, 1, 3, 6
- 90–100: 1, 2, 4, 9, 1, 3, 7, 1, 3, 6, (1)

Như vậy các số trệch theo quy luật dự đoán ban đầu ngày càng nhiều. Tuy nhiên, dường như các chữ số 1 thì không bị lệch quy luật.

"Thưa giáo sư, dường như các chữ số đầu tiên ở các lũy thừa $$2^n$$ với $$n \equiv 0, 4, 7 \pmod{10}$$ luôn bằng 1".

"Dự đoán vẫn chỉ là dự đoán! Các em hãy kiên nhẫn tính thêm 10 số nữa!"

Và 10 con số tiếp theo là:
- 100–109: 1, 2, 5, 1, 2, 4, 8, 1, 3, 6

Như vậy dường như quy luật bị lệch pha và các khẳng định của chúng ta không đúng. Chú ý rằng, khác với trường hợp chữ số tận cùng, ở đây trong quá trình tính toán, ta không thể "cắt đuôi" hay bỏ đầu mà phải giữ lại tất cả. Vì thế phải làm việc với các số rất lớn lên đến hàng chục chữ số.

"Thưa giáo sư, vậy chúng ta phải làm thế nào? Bởi tính toán ngày càng phức tạp và các máy tính của chúng em bó tay rồi. Chẳng hạn nếu cần tìm chữ số đầu tiên của $$2^{1990}$$ thì làm sao?" (Lưu ý câu chuyện xảy ra vào năm 1990) "Liệu có phải là 1?" Bạn học sinh hỏi thêm.

"Nếu tìm chữ số đầu tiên của $$2^{10 \cdot i}$$ thì nó luôn bằng 1 cho đến $$i = 30$$ thì sai. $$2^{300}$$ bắt đầu bằng chữ số 2".

"Thế còn $$2^{1990}$$?"

"$$2^{1990}$$ lại bắt đầu bằng 1."

"Nhưng làm sao có thể tìm được ạ?"

"Được rồi. Rõ ràng ta không thể tiếp tục câu chuyện mà chỉ dùng tính toán thuần túy. Ta tính tay như thế là đủ rồi. Bây giờ là lúc phải suy nghĩ. Theo các em, điều kiện để một số $$N$$ có chữ số đầu tiên là $$a$$ là gì?"

"Dạ, nếu $$N$$ có $$k$$ chữ số thì điều kiện đó là: $$a 10^{k-1} \le N < (a+1)10^{k-1}$$ ạ!"

"Đúng rồi, rất tốt! Bây giờ lấy $$\lg$$ hai vế, ta được $$k - 1 + \lg a \le \lg N < k - 1 + \lg(a+1)$$"

"Điều này có nghĩa là gì? Có nghĩa là $$N$$ sẽ có chữ số đầu là $$a$$ nếu ta có bất đẳng thức trên."

"Dạ thưa giáo sư, nhưng ta không biết $$k$$ bằng bao nhiêu ạ!"

"Các em thử nghĩ xem, số chữ số của 1 số $$N$$ được tính như thế nào?"

"Dạ, $$k = 1 + [\lg N]$$ ạ!"

"Đúng rồi. Như thế có phải là $$N$$ sẽ có chữ số đầu tiên là $$a$$ khi và chỉ khi $$\lg a \le \{\lg N\} < \lg(a+1)$$ đúng không?"

"Ồ, vì $$\lg(2^{1990}) = 1990 \lg(2) = 599.049$$ nên $$\{\lg(2^{1990})\} = 0.049$$ và ta suy ra chữ số đầu tiên của $$2^{1990}$$ là 1!" Một học sinh hồ hởi nói.

"Và như vậy, chỉ cần biết $$\lg(2), \lg(3), \dots, \lg(10)$$ là ta tìm được chữ số đầu tiên của $$2^n$$ với $$n$$ bất kỳ. Vậy là xong rồi!"

"Nhưng câu chuyện bây giờ chỉ mới bắt đầu!" Vladimir Arnold hóm hỉnh nói. "Bây giờ chúng ta thử làm thống kê xem trong 100 lũy thừa của 2 đầu tiên, có bao nhiêu lũy thừa bắt đầu bằng chữ số 1, bao nhiêu lũy thừa bắt đầu bằng chữ số 2, ..., bao nhiêu lũy thừa bắt đầu bằng chữ số 9."

Học sinh tiến hành thống kê thì được bảng sau:

| Chữ số | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| # | 30 | 17 | 13 | 10 | 8 | 7 | 5 | 5 | 5 |

Như vậy chữ số 1 xuất hiện nhiều hơn hẳn, sau đó đến chữ số 2 và cứ như thế.

"Điều này giải thích nhờ vào điều kiện: $$2^n$$ có chữ số đầu tiên là $$a$$ khi và chỉ khi $$\{n \lg(2)\} \in [\lg(a), \lg(a+1))$$"

"Và theo định lý Weil về phân bố đều, xác suất để điều này xảy ra sẽ bằng chính độ dài của khoảng $$[\lg(a), \lg(a+1))$$, tức là bằng $$\lg\frac{a+1}{a}$$."

"Định lý Weil về phân bố đều là định lý thế nào ạ?"

"Định lý này khẳng định rằng nếu $$\alpha$$ là số vô tỷ thì dãy $$\{n\alpha\}$$ sẽ phân bố đều trên đoạn $$[0, 1]$$, điều này có nghĩa là với mọi khoảng $$(a, b)$$ thuộc $$[0, 1]$$, xác suất để $$\{n\alpha\}$$ thuộc $$(a, b)$$ sẽ bằng $$b - a$$."

"Như thế, do $$\lg\frac{2}{1} > \lg\frac{3}{2} > \cdots > \lg\frac{10}{9}$$ nên việc chữ số 1 xuất hiện nhiều hơn là hợp lý!"

Học sinh có vẻ đã hiểu và rất phấn khích với những điều giáo sư nói.

"Câu chuyện toán học đến đây có thể đã kết thúc. Nhưng chúng ta hãy áp dụng các quan sát này vào lịch sử và địa lý một chút. Các em về nhà hãy lấy 1 cuốn atlas ra, tìm số liệu về diện tích và dân số các nước, sau đó thống kê xem trong các con số về diện tích và dân số đó, có bao nhiêu số bắt đầu bằng chữ số 1, bao nhiêu số bắt đầu bằng chữ số 2, ..., bao nhiêu số bắt đầu bằng chữ số 9. Hãy đưa ra nhận xét và cố gắng giải thích nhận xét của mình trên góc độ toán học và lịch sử! Xin cảm ơn các em đã tham gia buổi nói chuyện hôm nay một cách rất nhiệt tình".

## 2. Đôi dòng lịch sử về luật Benford

Vladimir Arnold đã giới thiệu với học sinh của ông một bài giảng tuyệt đẹp về bản chất của luật Benford, nhưng luật này vì sao lại có tên gọi như vậy, và ra đời khi nào? Trong phần này, chúng tôi giới thiệu đôi dòng lịch sử của định luật đáng kinh ngạc này.

Nhà toán học – thiên văn học người Mỹ - Canada Simon Newcomb (1835 – 1909) được ghi nhận như người đầu tiên để ý sự kiện này. Chuyện kể rằng, Simon rất ngạc nhiên khi thấy ở các quyển tra cứu logarithm thì các trang đầu chứa các số bắt đầu bằng 1 nhiều hơn, còn các trang sau thì các số lại có chữ số đầu lớn hơn. Simon đặt giả thiết là phải chăng người ta gặp các số có chữ số đầu là chữ số nhỏ nhiều hơn là các chữ số lớn? Từ giả thiết đó, ông đã đề cập đến hiện tượng này trong bài báo "Ghi chép về tần suất sử dụng các chữ số khác nhau trong các số tự nhiên" và tính được xác suất gặp các chữ số đầu là 1, 2, 3, ..., 9 giảm dần.

Đến năm 1938, Frank Benford (1883 - 1948), một kỹ sư điện tử và vật lý học người Mỹ, nghiên cứu lại hiện tượng này và sau đó đặt tên luật này theo tên ông. Frank Benford thu thập số liệu thực tế từ diện tích bề mặt của 335 con sông, 104 hằng số vật lý, 1800 trọng lượng phân tử, 5000 mục từ một cuốn sổ tay toán học, ... và nhiều nguồn khác. Tổng cộng ông thu thập được 20.229 con số và tiến hành thống kê số lần xuất hiện của chữ số đầu tiên. Trong phân tích của mình, ông tìm ra có khoảng 30% con số bắt đầu với 1, 18% với 2, và cứ thế. Định luật này cũng có thể lặp lại với các tập hợp dữ liệu khác, ví dụ như kết quả trận bóng chày, tỉ lệ tử vong, giá cổ phiếu, địa chỉ nhà, và hóa đơn tiền điện, nhưng ngay cả Benford cũng không thể giải thích tại sao nó lại như thế.

Tháng sáu năm 1961, nhà toán học người Mỹ Roger Pinkham lần đầu tiên đưa ra giải thích và chứng minh cho định luật này qua bài báo *"On the Distribution of First Significant Digits"* và từ đó khá nhiều lý giải khác nhau đã được khai thác. Một cách tiếp cận dễ hiểu cho trường hợp $$2^n$$ cũng đã được chúng tôi giới thiệu ở phần đầu của bài viết này thông qua bài giảng của Vladimir Arnold.

Kể từ khi luật Benford ra đời đến nay, đã có hơn 18.000 công trình (dựa trên kết quả tìm kiếm ở `scholar.google.com`, tìm kiếm vào tháng 7 năm 2015) hoặc trực tiếp hoặc gián tiếp liên quan đến định luật thú vị này. Và kết thúc phần lịch sử này, chúng tôi tóm tắt lại luật Benford bằng công thức đơn giản như sau:

Xác suất xuất hiện chữ số đầu tiên $$d$$ ($$d \in \{1, 2, \dots, 9\}$$) là:

$$P(d) = \lg\left(1 + \frac{1}{d}\right).$$

Giá trị của $$P(d)$$ được tính xấp xỉ là:

| $$d$$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| $$P(d)$$ | 30.1% | 17.6% | 12.5% | 9.7% | 7.9% | 6.7% | 5.8% | 5.1% | 4.6% |

## 3. Những ứng dụng thú vị

Như vậy với định luật Benford, ta biết được rằng về cơ bản một tập hợp danh sách các số liệu được lấy ra từ các nguồn thực tế sẽ tuân theo một dạng nhất định về xác suất của các chữ số đầu tiên. Nhưng liệu điều này phải chăng chỉ là một bất ngờ thú vị hay có thể có ứng dụng vào cuộc sống? Câu trả lời hẳn độc giả đã dễ dàng đoán ra, luật Benford có khá nhiều ứng dụng quan trọng, và trong bài viết này, chúng tôi giới thiệu hai ứng dụng của luật Benford: ứng dụng vào kiểm tra số liệu kinh tế và ứng dụng vào giám định ảnh số! Nếu như ứng dụng đầu tiên là ứng dụng kinh điển, được rất nhiều người biết đến thì ứng dụng thứ hai khá lạ, trong tầm hiểu biết của những người viết bài này thì đây là lần đầu tiên được giới thiệu với độc giả Việt Nam.

Hãy lấy chiều cao của những tòa nhà cao nhất thế giới hay của quốc gia nào đó, và thống kê các chữ số đầu tiên, hãy lấy độ dài các con sông trên thế giới, và thống kê các chữ số đầu tiên, dù là tính theo mét hay theo dặm, theo inch hay theo foot, tất cả đều sẽ có kết quả gần với xác suất đã nêu ở luật Benford. Và các con số ở báo cáo tài chính, báo cáo thuế cũng vậy! Vì vậy, bằng vào việc thống kê và so sánh độ khác biệt so với luật Benford, người ta có thể phát hiện ra những bản số liệu có bị chỉnh sửa hay không!

Vì luật Benford trái với cảm nhận thông thường của nhiều người (cho rằng các chữ số có xác suất xuất hiện như nhau) nên một người khi làm giả số liệu sẽ có xu hướng đưa ra những con số có chữ số đầu tiên tuân theo phân bố đều, do đó sự giả mạo này có thể được phát hiện khi so sánh với phân bố của luật Benford. Một kết quả nghiên cứu của Jialan Wang (đương thời là giáo sư của đại học Washington, Mỹ), thông qua luật Benford cho thấy xu hướng làm giả số liệu tài chính tăng liên tục trong suốt 50 năm qua. Nhiều nghiên cứu khác cũng cho thấy luật Benford là một công cụ rất hữu hiệu cho phép phát hiện ra giả mạo trong tài chính. Vào năm 1998, người ta cũng đã thử lấy số liệu báo cáo thuế của tổng thống Mỹ bấy giờ là Bill Clinton để thử với luật Benford, và rất thú vị là số liệu của ông tuân theo luật này. Đến đây, bạn đọc có thể thử lấy một bảng số liệu tài chính nào đó và thử kiểm chứng xem sao.

Để đi đến ứng dụng thứ hai, chúng tôi mạn phép giới thiệu với độc giả một số kiến thức khá "lạc tông": ảnh số!

Hiện nay, gần như toàn bộ mọi hình ảnh và video mà chúng ta xem được trên các thiết bị điện tử đều là ảnh/video số. Vậy ảnh số là gì và được tạo ra như thế nào? Ảnh số được tạo nên từ hàng triệu ô vuông rất nhỏ – được coi là những thành tố của bức ảnh và thường được biết dưới tên gọi là điểm ảnh (pixel, có được từ thuật ngữ *picture element*).

**Bạn có biết?** *(Theo thống kê của Business Insider và Thời báo New York)*
- Vào năm 2000, Kodak thống kê kỷ lục mới trên thế giới: số lượng ảnh trên thế giới đã đạt đến con số 80 triệu ảnh.
- Chỉ 14 năm sau, mỗi ngày có khoảng 1.8 tỷ ảnh được đưa lên internet! Con số này còn nhiều hơn toàn bộ ảnh trong lịch sử loài người cộng lại tính đến 2004, năm ra đời của Flickr.
- Dự kiến vào cuối năm 2015, số lượng ảnh sẽ đạt ngưỡng 1 trillion, tức là 1000 tỉ ảnh! Gấp 12.500 lần so với 15 năm trước đó!
- Nếu như mỗi ảnh được in ra với kích thước 4×6 (inches) và dán lại với nhau thì chiều dài tổng cộng sẽ là 200 triệu dặm, dài hơn con đường từ trái đất đến mặt trời và trở về!
- Trong số hàng ngàn tỉ ảnh này, 87% ảnh được chụp từ các thiết bị di động và chỉ có 13% là từ các máy ảnh chuyên dụng. Điều này có nghĩa là có hàng trăm tỉ tấm ảnh được lưu trữ ở dạng JPEG, chuẩn nén phổ biến nhất hiện nay!

Thông thường, mỗi một điểm ảnh là tổng hợp của 3 màu cơ bản: đỏ, xanh dương, và xanh lá cây và các thiết bị điện tử sẽ tổng hợp 3 màu này lại để có được màu mà chúng ta vẫn nhìn thấy. Ứng với mỗi màu và mỗi điểm ảnh, máy tính sử dụng các giá trị nguyên dương từ 0 đến 255 (là một byte) để thể hiện mức độ của màu đó. Để lưu trữ như vậy, cơ bản mỗi bức ảnh có kích thước cỡ trung bình, ví dụ như $$3.456 \times 2.304$$ điểm ảnh, sẽ tốn tối thiểu $$3.456 \cdot 2.304 \cdot 3 = 23.887.872$$ byte, tức là xấp xỉ 22.8 MB. Bạn đọc hãy thử xem lại các ảnh số của mình với độ phân giải tương tự, sẽ thấy rằng con số này quá lớn so với con số thực tế được lưu trên máy tính hay điện thoại nếu bạn lưu ảnh có phần mở rộng là `.jpg`. Để có được kích thước nhỏ như vậy, các thiết bị điện tử đã áp dụng các kỹ thuật nén ảnh, mà phổ biến nhất là kỹ thuật nén với chuẩn JPEG!

Độc giả có thể tìm hiểu chi tiết về chuẩn nén này thông qua các nguồn khác, ở đây chúng tôi chỉ nhấn mạnh lại ưu điểm của JPEG: nền tảng chính của nén JPEG là dựa trên biến đổi cosine rời rạc (DCT – *discrete cosine transform*), đây là một phép biến đổi trực giao nên ma trận nghịch đảo cũng chính là ma trận chuyển vị, điều này cho phép các tính toán thực hiện rất nhanh, phù hợp với các thiết bị di động! Hơn nữa, biến đổi DCT cho phép dễ dàng giữ lại các thành tố quan trọng và lược bỏ các thành tố không quan trọng, đặc biệt là với thị giác của con người, nhờ vậy mà ảnh có thể được nén với tỉ lệ rất cao!

Việc nén nhiều hay ít, phụ thuộc quan trọng nhất ở giai đoạn "lượng hóa" các giá trị sau biến đổi DCT, tức là giữ lại bao nhiêu thành phần quan trọng nhất và loại bỏ những thành phần nào. Và điều thú vị xảy ra ở đây: **sự phân bố của các chữ số đầu tiên sau biến đổi DCT trên ảnh nén sẽ không hoàn toàn tuân theo luật Benford như ở ảnh không nén!** Hơn nữa, các mức nén khác nhau sẽ có những khác biệt khác nhau. Căn cứ vào điều này, người ta có thể phỏng đoán được một ảnh được nén một lần hay nhiều hơn một lần, và nén với mức độ nào! Hay nói một cách đơn giản hơn, với một bức ảnh số bất kỳ, hãy thống kê tần suất xuất hiện của các chữ số đầu tiên sau khi biến đổi DCT, bạn có thể phỏng đoán được ảnh này đã nén hay chưa, nén ít hay nhiều, nén bao nhiêu lần, nén bằng phần mềm nào ... mà không cần phải xem những thông tin khác! Lưu ý rằng ở đây chúng tôi dùng chữ "phỏng đoán" chứ không phải là "xác định" vì để xác định đòi hỏi rất nhiều thông tin khác, cũng như những yêu cầu khác, nằm ngoài khuôn khổ một bài viết của Epsilon. Việc biết được các thông tin này có nghĩa gì? Bạn đọc hãy thử hình dung nếu như ta biết được một bức ảnh đang có đã được nén từ một phần mềm chỉnh sửa ảnh, ví dụ như Photoshop hay Picasa mà không phải từ máy chụp ảnh thì ảnh này đã có thể bị thay đổi và không đáng tin cậy nữa! Hoặc nếu một ảnh được nén nhiều hơn một lần thì có nghĩa là ảnh không phải chép trực tiếp từ máy ảnh nữa mà đã qua một công đoạn trung gian nào đó ở giữa. Và như vậy, luật Benford đã "vén màn" những bí mật đằng sau một tấm ảnh số!

Chúng tôi kết thúc bài viết bằng một ví dụ về luật Benford trên ảnh nén. Hình 7.1 thể hiện 3 phiên bản của cùng một bức ảnh: không nén (*Original Image*), nén ít (*Compressed Image - high quality*) và nén nhiều (*Compressed Image - low quality*). Ở Hình 7.2 là thống kê tần suất của các chữ số đầu tiên sau biến đổi DCT trên từng block của 3 ảnh. Đường màu đỏ là phân bố của luật Benford, các cột màu xanh dương là của ảnh không nén và 2 đường màu xanh lá cây là của 2 ảnh nén. Chúng ta có thể quan sát và thấy rằng phân bố của các cột màu xanh dương rất gần với đường màu đỏ (là phân bố theo luật Benford) trong khi 2 đường màu xanh lá cây có khác biệt lớn hơn và "rối loạn" hơn. Căn cứ vào đó, người ta đã xây dựng lên các cơ sở để phát hiện ra ảnh đã bị nén như thế nào!

![Tần suất chữ số đầu tiên sau biến đổi DCT và Luật Benford](/public/epsilon/so-05/figures/fig07-02.svg)

*Hình 7.2: Tần suất xuất hiện của các chữ số đầu tiên sau biến đổi DCT từ 3 ảnh (ảnh gốc, nén chất lượng cao, nén chất lượng thấp) so với Luật Benford.*

## Ghi chú

Mặc dù đúng trong nhiều tập hợp các số liệu tự nhiên, luật này cũng có những hạn chế của nó. Các con số không được là ngẫu nhiên, ví dụ như kết quả xổ số và không thể quá hạn chế khi tập hợp các xác suất là quá hạn hẹp.

Bài viết có tham khảo các nguồn tài liệu tiếng Việt của tác giả Trần Quý Phi ở `statistic.vn` và diễn đàn toán học `diendantoanhoc.net` qua bài viết của một người có tên trên diễn đàn là Crystal.
