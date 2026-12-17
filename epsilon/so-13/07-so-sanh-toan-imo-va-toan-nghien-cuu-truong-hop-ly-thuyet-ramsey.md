---
layout: epsilon_article
issue_slug: "so-13"
slug: "07-so-sanh-toan-imo-va-toan-nghien-cuu-truong-hop-ly-thuyet-ramsey"
section: "Toán học và Nghiên cứu"
title: "So sánh toán IMO và toán nghiên cứu? Trường hợp lý thuyết Ramsey"
author: "W. Timothy Gowers (Nguyễn Vũ Duy Linh dịch)"
pages: "67–80"
year: 2017
lang: vi
permalink: /epsilon/so-13/so-sanh-toan-imo-va-toan-nghien-cuu-truong-hop-ly-thuyet-ramsey/
---

*W. Timothy Gowers — Người dịch: Nguyễn Vũ Duy Linh*

**Tóm tắt.** Mặc dù các thí sinh IMO và các nhà nghiên cứu toán học đều cố gắng giải những bài toán khó nhưng có những sự khác biệt quan trọng giữa hai hoạt động này. Một phần là vì các bài toán nghiên cứu sử dụng các khái niệm và kiến thức của chương trình đại học được loại bỏ khỏi các bài toán IMO. Tuy nhiên có những khác biệt căn bản hơn. Để minh họa điều này, ta sẽ xem xét một số kết quả và câu hỏi trong lý thuyết Ramsey, lĩnh vực vừa là nguồn đề tài cho các bài toán IMO và các bài toán nghiên cứu.

## 1. Mở đầu

Nhiều người đặt câu hỏi ở mức độ nào những thành tích ở cuộc thi toán quốc tế (IMO) sẽ dự báo cho những thành công trong nghiên cứu toán học. Đây là một câu hỏi thú vị: Nhiều ngôi sao IMO sau đó đã có một sự nghiệp nghiên cứu rất thành công, trong khi những người khác sau đó bỏ toán hoàn toàn (và thường cũng có những thành công nổi bật ở các lĩnh vực khác). Có lẽ điều đúng nhất mà ta có thể nói là khả năng làm bài tốt ở cuộc thi IMO tương thích với khả năng làm nghiên cứu tốt, nhưng không hoàn toàn. Điều này không có gì ngạc nhiên, bởi vì hai hoạt động này có những điều tương đồng và những sự khác biệt quan trọng. Điểm tương đồng chính là rất rõ ràng: Trong cả hai trường hợp người ta đều cố gắng giải các vấn đề toán học. Trong bài viết này, tôi muốn đặt trọng tâm vào những sự khác biệt bằng cách xem xét một lĩnh vực của toán học, lý thuyết Ramsey vốn là nguồn đề tài của cả các bài toán Olympiad và các bài toán nghiên cứu quan trọng.

Tôi hy vọng chỉ ra rằng có một con đường khá liên tục từ vấn đề này sang vấn đề khác, nhưng hai điểm kết thúc của con đường này lại hoàn toàn khác nhau.

Các tài liệu trình bày về lý thuyết Ramsey thường mở đầu bằng bài toán sau đây.

**Bài toán 1.** Có sáu người trong phòng, hai người bất kỳ trong số họ hoặc là bạn của nhau hoặc là kẻ thù của nhau. Chứng minh rằng hoặc là có ba người sao cho hai người bất kỳ trong số họ là bạn của nhau, hoặc là có ba người sao cho hai người bất kỳ trong số họ là kẻ thù của nhau.

Nếu bạn chưa gặp bài toán này (tôi vẫn nghĩ rằng hầu hết thí sinh IMO đều gặp phải), bạn nên giải nó trước khi đọc tiếp. Nó không khó, nhưng người ta học hỏi được nhiều khi tự giải nó.

Để cho tiện, chúng ta phát biểu lại bài toán trước khi giải nó bằng cách lược bỏ đi những yếu tố không liên quan tới toán học (đó là người, tình bạn và tính thù) và chỉ xem xét đến yếu tố trừu tượng mấu chốt của bài toán. Một cách làm là biểu diễn mỗi người bằng một điểm trong đồ thị và nối mỗi cặp điểm bởi một đường (không nhất thiết phải là đường thẳng). Chúng ta được một đối tượng gọi là đồ thị đầy đủ bậc 6. Để biểu diễn tình bạn và tính thù, chúng ta nối hai người bạn bằng một đường màu đỏ và nối hai kẻ thù bằng một đường màu xanh. Như vậy chúng ta có 6 điểm mà mỗi cặp điểm được nối bằng một đường màu đỏ hay màu xanh. Thuật ngữ chuẩn của lý thuyết đồ thị gọi các điểm là *đỉnh* và các đường là *cạnh*. (Chúng ta chọn các từ này vì có một lớp đồ thị quan trọng sinh ra từ các đỉnh và cạnh của một đa diện. Trong ví dụ như vậy sẽ có các cặp điểm không nối với nhau bằng các cạnh trừ khi đa diện là một tứ diện: Do vậy chúng là những đồ thị không đầy đủ.)

Công việc của chúng ta giờ là chứng minh rằng phải có một tam giác màu đỏ hay một tam giác màu xanh trong đó tam giác trong ngữ cảnh này là một tập hợp của ba cạnh nối liền ba đỉnh. Để chứng minh điều này, hãy lấy một đỉnh bất kỳ. Đỉnh này được nối với năm đỉnh khác bằng các cạnh, như vậy theo nguyên lý chuồng bồ câu có ít nhất ba trong các cạnh này có cùng màu. Không làm mất tính tổng quát, giả sử đó là màu đỏ. Như vậy có ba đỉnh nối với đỉnh đầu tiên bằng cạnh đỏ. Nếu hai trong số ba đỉnh này nối với nhau bằng cạnh đỏ, chúng ta sẽ có một tam giác đỏ. Nếu không, cả ba cặp điểm tạo thành một nhóm nối với nhau bằng cạnh xanh và cho ta một tam giác xanh, từ đó thu được điều phải chứng minh.

Chúng ta hãy định nghĩa $$R(k, l)$$ là số nhỏ nhất $$n$$ thỏa mãn nếu bạn tô xanh hay đỏ mỗi cạnh của một đồ thị đầy đủ bậc $$n$$ thì bạn có thể tìm thấy $$k$$ đỉnh trong đó hai đỉnh bất kỳ trong chúng nối với nhau bằng cạnh đỏ hay $$l$$ đỉnh trong đó hai đỉnh bất kỳ trong chúng nối với nhau bằng cạnh xanh. Chúng ta vừa mới chứng minh xong $$R(3, 3) \le 6$$. (Nếu bạn chưa thử, bạn có thể tìm được một cách tô xanh hay đỏ các cạnh một đồ thị đầy đủ có năm đỉnh thế nào cho không tồn tại một tam giác xanh hay đỏ.)

Điều này chưa cho chúng ta thấy rõ ngay định nghĩa trên là hợp lý: Định lý Ramsey khẳng định rằng $$R(k, l)$$ tồn tại và hữu hạn cho mỗi $$k$$ và $$l$$. Một tổng quát hoá đơn giản của lý luận mà chúng ta dùng để chứng minh $$R(3, 3) \le 6$$ có thể được dùng để chứng minh kết quả sau của Erdős và Szekeres, kết quả này chứng minh định lý Ramsey và cho chúng ta thông tin về độ lớn của $$R(k, l)$$:

**Định lý 1.** Với mỗi $$k$$ và $$l$$, chúng ta có bất đẳng thức $$R(k, l) \le R(k - 1, l) + R(k, l - 1)$$.

Một lần nữa, nếu như bạn chưa thấy kết quả này bao giờ, bạn cần tự mình chứng minh nó (bài toán này dễ hơn một bài toán IMO điển hình). Và bạn có thể dùng lý luận quy nạp chứng minh rằng bất đẳng thức trên suy ra

$$R(k, l) \le \binom{k + l - 2}{k - 1}$$

(chủ yếu để ý rằng $$R(k, 1) = 1$$, hay an toàn hơn một chút $$R(k, 2) = k$$, và từ đó bắt đầu phép quy nạp). Điều này cho chúng ta biết $$R(3, 4) \le 10$$. Dầu vậy, trên thực tế câu trả lời chính xác là 9. Chứng minh nó là một bài toán thú vị hơn — không khó lắm, nhưng cần thêm ý tưởng.

Từ điều này và bất đẳng thức của Erdős và Szekeres, chúng ta có thể suy ra $$R(4, 4) \le R(3, 4) + R(4, 3) = 18$$, đây là câu trả lời chính xác. Để thấy rõ bạn cần xem xét một đồ thị đầy đủ bậc 17 có các cạnh được tô xanh hay đỏ sao cho không có bốn đỉnh nào nối lại với nhau bằng cạnh đỏ và cũng không có bốn đỉnh nào nối nhau bằng cạnh xanh. Một đồ thị như vậy là tồn tại và hơn thế khá đẹp. Như mọi khi, tôi sẽ không làm hỏng cuộc vui bằng cách nói ra đó là cái gì.

Chúng ta sẽ không phải đi xa hơn thế trước khi chúng ta bước vào vương quốc của những điều chưa biết. Áp dụng bất đẳng thức Erdős–Szekeres một lần nữa, ta có

$$R(3, 5) \le R(2, 5) + R(3, 4) = 5 + 9 = 14.$$

Giá trị này là chính xác. Và ngoài ra

$$R(4, 5) \le R(4, 4) + R(3, 5) = 32.$$

Năm 1995, McKay và Radziszowski, với sự giúp đỡ của máy tính, chứng minh rằng, trên thực tế $$R(4, 5) = 25$$. Cho đến nay, người ta vẫn chưa tìm ra giá trị chính xác của $$R(5, 5)$$. Điều mà ta biết tốt nhất về $$R(5, 5)$$ là nó nằm trong khoảng 43 và 49. Ngay cả khi giá trị này là 43, phép tìm kiếm thô trên máy tính duyệt qua $$2^{\binom{43}{2}}$$ phép tô màu xanh đỏ đồ thị đầy đủ bậc 43 là quá lâu để khả thi. Tất nhiên là có những cách giảm nhẹ phép tìm kiếm nhưng cho tới nay vẫn chưa khả thi trên máy tính. Kể cả khi có ai đó tính được $$R(5, 5)$$, chúng ta cũng khó biết được $$R(6, 6)$$ là bao nhiêu (chúng ta biết nó nằm trong khoảng 102 và 165).

Các bạn có thể hỏi tại sao chúng ta không đề ra một lý thuyết chứ không phải là kiểu suy luận xấu xí kiểm tra một lượng lớn các đồ thị trên máy tính? Lý do là những đồ thị lớn nhất không có $$k$$ đỉnh nối với nhau bằng cạnh đỏ hay $$l$$ đỉnh nối với nhau bằng cạnh xanh thường không có tính cấu trúc. Do đó những đồ thị cho thấy $$R(3, 3) > 5$$, $$R(3, 4) > 8$$ và $$R(4, 4) > 17$$ thường làm lệch hướng suy luận vì chúng rất có cấu trúc. Đây có vẻ là ví dụ của cái gọi là "luật của những số nhỏ" (ví dụ đơn giản hơn là ba số nguyên tố đầu tiên 2, 3 và 5 là ba số Fibonacci liên tiếp. Sự kiện này không có gì đáng kể khi nhiều số nhỏ trùng khớp ngẫu nhiên).

Do vậy chúng ta cảm thấy không thỏa mãn khi không có một lý thuyết nào đưa ra công thức chính xác cho $$R(k, l)$$, và điều tốt nhất mà người ta có thể làm là đưa ra một phương pháp tìm kiếm thông minh trên máy tính cho $$k$$ và $$l$$ nhỏ. Điều này có vẻ như là một thất bại, nhưng Gödel đã dạy chúng ta rằng chúng ta không thể giả sử mọi thứ mà chúng ta muốn biết đều có chứng minh. Trong trường hợp của những số Ramsey nhỏ, chúng ta không học được gì trực tiếp từ định lý Gödel, vì về nguyên tắc chúng ta có thể tính ra chúng bằng các phương pháp tìm kiếm thô mặc dầu chúng không thực tế lắm.

Mặc dầu vậy thông điệp tổng quát bảo rằng những sự kiện đẹp đẽ không nhất thiết phải có những chứng minh đẹp đẽ vẫn được áp dụng và có một tác động đến cuộc sống của những nhà nghiên cứu toán học, nó có thể được tóm tắt trong chiến lược giải quyết vấn đề tổng quát sau (tôi không đề nghị chiến lược này cho những thí sinh thi olympic toán):

**Chiến lược 1.** Khi một vấn đề làm bạn bế tắc, đôi khi điều tốt nhất là đầu hàng.

Trên thực tế, tôi cũng không hoàn toàn đề nghị chiến lược này cho những nhà nghiên cứu toán học trừ khi nó đi cặp với nguyên tắc lạc quan hơn sau đây (một lần nữa tôi không đề nghị chiến lược này cho những thí sinh thi olympic toán):

**Chiến lược 2.** Nếu bạn không thể trả lời câu hỏi thì hãy thay đổi nó.

## 2. Tiệm cận của số Ramsey

Một trong những đường lối chung nhất để thay đổi một câu hỏi toán học khi chúng ta rơi vào một tình huống như trên, như khi chúng ta không thể tính một đại lượng một cách chính xác, là tìm xấp xỉ tốt nhất cho nó, hay là ít nhất chứng minh rằng đại lượng đó phải nằm giữa $$L$$ và $$U$$, trong đó chúng ta cố gắng làm cho $$L$$ (gọi là *chặn dưới*) và $$U$$ (gọi là *chặn trên*) càng gần nhau càng tốt.

Chúng ta vừa mới tìm được chặn trên cho $$R(k, l)$$ đó chính là $$\binom{k + l - 2}{k - 1}$$. Để cho đơn giản, chúng ta xét trường hợp $$k = l$$. Khi đó chúng ta thu nhận được chặn trên $$\binom{2k - 2}{k - 1}$$. Liệu chúng ta có thể tìm được một chặn dưới so sánh được với nó?

Trước khi trả lời câu hỏi này, chúng ta thử nghĩ xem $$\binom{2k - 2}{k - 1}$$ lớn cỡ bao nhiêu. Một xấp xỉ khá tốt (nhưng không phải bằng những phương tiện tốt nhất được biết) được cho bởi công thức $$(k\pi)^{-1/2} \cdot 4^{k - 1}$$ có tốc độ tăng tương đương với $$4^k$$ (vì tỷ số các giá trị liên tiếp của hàm số này ngày càng gần 4).

Đó là một hàm khá lớn theo $$k$$. Liệu có hy vọng gì tìm được một chặn dưới của một cái gì đó cỡ như vậy?

Nếu thuật ngữ "tìm kiếm" có nghĩa là viết xuống một quy tắc khi nào tô một cạnh đỏ và khi nào tô cạnh ấy xanh thì câu trả lời sẽ là tìm kiếm chặn dưới lớn cỡ hàm mũ là một bài toán vô cùng khó không giải được (mặc dầu ta cũng có vài kết quả thú vị nếu đi theo hướng này). Tuy vậy vào năm 1947, Erdős đã tìm ra một phương pháp đơn giản mà hiệu quả cho phép tìm ra chặn dưới có độ lớn hàm mũ mà không đi theo hướng trên. Thay vì trình bày chứng minh của Erdős, tôi sẽ cho các bạn biết ý tưởng của chứng minh đó.

Để thuận tiện chúng ta đưa vào thuật ngữ sau. Nếu chúng ta có một đồ thị đầy đủ bậc $$n$$ có các cạnh được tô màu xanh đỏ thì chúng ta sẽ gọi tập hợp các đỉnh là *đơn sắc* nếu hai đỉnh bất kỳ của tập hợp đó được nối bằng các cạnh cùng màu.

**Ý tưởng chứng minh.** Đừng cố gắng tìm một cách tô màu thoả mãn bài toán. Thay vào đó, chọn các màu một cách tuỳ ý và chứng minh rằng số trung bình của các tập hợp đơn sắc cỡ $$k$$ nhỏ hơn 1. Nếu chúng ta có thể làm được điều này thì phải có một đồ thị không có tập hợp đơn sắc cỡ $$k$$ vì ngược lại số trung bình sẽ ít nhất bằng 1. Lý luận này cần một lượng tính toán đơn giản đến ngạc nhiên, và chúng cho thấy $$R(k, k)$$ tối thiểu phải bằng $$\sqrt{2}^k$$ (trên thực tế, người ta đạt được một ước lượng lớn hơn một chút, nhưng không đủ lớn để ảnh hưởng đến vấn đề đang bàn cãi).

Tin tốt là chặn dưới có độ lớn hàm mũ. Tin xấu là $$\sqrt{2}^k$$ nhỏ hơn $$4^k$$ rất nhiều. Liệu có ai đó có thể cải thiện chặn trên hay chặn dưới không? Đây là một trong những vấn đề mở trung tâm của lý thuyết tổ hợp.

**Bài toán 2.** Liệu có tồn tại hằng số $$\alpha > \sqrt{2}$$ thế nào cho với mọi $$k$$ đủ lớn chúng ta có chặn dưới $$R(k, k) \ge \alpha^k$$, hay là hằng số $$\beta < 4$$ thế nào cho với mọi $$k$$ đủ lớn chúng ta có chặn trên $$R(k, k) \le \beta^k$$?

Sau đây là một câu hỏi tham vọng hơn.

**Bài toán 3.** Liệu đại lượng $$R(k, k)^{1/k}$$ có hội tụ về một giới hạn và nếu có thì giới hạn đó bằng bao nhiêu?

Có khả năng $$R(k, k)^{1/k}$$ dần về một giới hạn. Ba khả năng có thể xảy ra là giới hạn đó bằng $$\sqrt{2}$$, $$2$$ hay $$4$$. Tôi không có một lý lẽ thuyết phục nào cho thấy số nào có khả năng hơn hai số còn lại. Trong vài chục năm người ta chỉ đạt được một chút tiến bộ đối với những vấn đề này. Như vậy chúng ta đầu hàng sao? Chắc chắn không. Có một sự khác biệt rất lớn giữa những vấn đề rất khó khăn này và vấn đề rất khó là tính toán $$R(6, 6)$$ mà người ta mong đợi một lý thuyết đẹp đẽ: Chỉ là quá khó khăn để tìm ra nó. Đầu hàng với các phương pháp tìm kiếm chẳng qua chỉ vì nó quá khó đối với tinh thần nghiên cứu toán học. (Đôi khi một nhà toán học đơn lẻ được khuyên nên đầu hàng một vấn đề sau khi phí một thời gian dài cho nó mà không đi đến đâu. Nhưng ở đây tôi nói đến nỗ lực tập thể: Tất cả các nhà tổ hợp lúc này hay lúc khác cố gắng cải thiện chặn trên chặn dưới của $$R(k, k)$$ và tôi nói rằng điều này nên tiếp tục cho đến khi thực hiện xong.)

## 3. Lý thuyết Ramsey nói chung là gì?

Một định lý điển hình của lý thuyết Ramsey liên quan đến một cấu trúc có nhiều cấu trúc con tương tự như cấu trúc ban đầu. Nó nói rằng nếu bạn tô màu các phần tử của cấu trúc chính bằng hai màu (hay tổng quát hơn bằng $$r$$ màu với $$r$$ là một số nguyên dương nào đó), thì bạn ắt phải tìm thấy một cấu trúc con có tất cả các phần tử được tô bằng cùng một màu. Chẳng hạn, định lý Ramsey khẳng định trong trường hợp $$k = l$$, cấu trúc chính là đồ thị đầy đủ bậc $$R(k, k)$$ (hay nói một cách chính xác hơn, các cạnh của đồ thị đầy đủ) và các cấu trúc con là tất cả đồ thị con đầy đủ bậc $$k$$. Vài định lý Ramsey còn cho biết kích thước của cấu trúc con phụ thuộc như thế nào vào kích thước của cấu trúc chính và số lượng các màu.

Đây là một ví dụ khác, định lý nổi tiếng của Van der Waerden.

**Định lý 2.** Cho $$r$$ và $$k$$ là hai số nguyên dương. Tồn tại số tự nhiên $$n$$ sao cho nếu bạn tô màu các số của một cấp số cộng $$X$$ có chiều dài $$n$$ bằng $$r$$ màu thì bạn ắt phải tìm thấy một cấp số cộng $$Y$$ bên trong $$X$$ có chiều dài $$k$$ sao cho mọi số của $$Y$$ được tô bằng cùng một màu.

Tôi có thể nói nhiều về định lý Van der Waerden và các nhánh rẽ của nó, nhưng điều đó sẽ làm mờ nhạt các bài toán IMO và các bài toán nghiên cứu mà tôi quan tâm. Thay vào đó, tôi muốn đi theo một hướng khác.

## 4. Một cấu trúc vô hạn và một định lý Ramsey tương ứng

Cho đến giờ, các cấu trúc mà chúng ta tô màu — các đồ thị đầy đủ và các cấp số cộng — đều là hữu hạn. Có một phiên bản của định lý Ramsey đúng cho các đồ thị đầy đủ vô hạn (phát biểu và chứng minh định lý này là một bài tập thú vị dành cho các bạn), nhưng tôi muốn quan tâm tới một cấu trúc phức tạp hơn: Không gian của mọi dãy nhị phân vô hạn tận cùng bằng không. Ví dụ về một dãy như vậy là

$$001001110110000000000000000000000000000000000000000000000000\dots$$

Nếu $$s$$ và $$t$$ là hai dãy như vậy, và nếu chữ số 1 cuối cùng trong $$s$$ đứng trước chữ số 1 đầu tiên trong $$t$$ thì chúng ta viết $$s < t$$. (Một cách hình dung cho dễ là mọi hành động trong $$s$$ đều đã chấm dứt khi hành động trong $$t$$ bắt đầu.) Trong trường hợp đó, $$s + t$$ sẽ là một dãy nhị phân vô hạn khác tận cùng bằng các chữ số 0. Chẳng hạn bạn có thể cộng

$$001001110110000000000000000000000000000000000000000000000000\dots$$

vào

$$000000000000000110001100011000000000000000000000000000000000\dots$$

và bạn sẽ nhận được dãy

$$001001110110000110001100011000000000000000000000000000000000\dots$$

Bây giờ giả sử rằng chúng ta có các dãy $$s_1 < s_2 < s_3 < s_4 < \cdots$$ Điều này có nghĩa là mỗi $$s_i$$ là một dãy các chữ số 0 và 1, và tất cả những chữ số 1 trong $$s_{i+1}$$ đi sau tất cả những chữ số 1 trong $$s_i$$. (Để ý rằng $$(s_1, s_2, s_3, \dots)$$ là một dãy của các dãy.) Do vậy nếu chúng ta lấy tổng của hữu hạn các dãy $$s_i$$ phân biệt, chúng ta sẽ nhận được một dãy khác nằm trong không gian của chúng ta. Chẳng hạn chúng ta có thể lấy tổng $$s_1 + s_2$$, hay là $$s_3 + s_5 + s_6 + s_{201}$$. Tập hợp của mọi tổng có thể có kiểu như vậy gọi là *không gian con* sinh bởi $$s_1, s_2, s_3, \dots$$

Giờ đây toàn bộ không gian của những dãy mà chúng ta nói đến có thể xem như không gian con sinh bởi các dãy $$1000000\dots, 0100000\dots, 0010000\dots, 0001000\dots$$, và cứ thế tiếp tục. Vậy cấu trúc của toàn bộ không gian đằng nào đi nữa cũng đồng nhất với một không gian con bất kỳ của nó. Đây là ứng cử viên lý tưởng cho định lý kiểu Ramsey. Chúng ta thậm chí còn đoán được định lý này nói gì.

**Định lý 3.** Giả sử các dãy nhị phân tận cùng bằng không được tô bằng hai màu. Thế thì ắt phải có một tập hợp vô hạn các dãy $$s_1 < s_2 < s_3 < \cdots$$ sao cho tất cả mọi dãy trong không gian con sinh bởi $$s_i$$ được tô bằng cùng một màu.

Đó là cho dù bạn tô màu các dãy bằng cách nào đi chăng nữa, bạn có thể tìm được một dãy các dãy $$s_i$$ sao cho $$s_1, s_2, s_1 + s_2, s_3, s_1 + s_3, s_2 + s_3, s_1 + s_2 + s_3, s_4, \dots$$ có cùng một màu.

Đây là định lý do Hindman tìm ra, nó quá khó để có thể xem như một bài tập. Dầu vậy, có một bài tập đơn giản là một khi bạn đã có định lý Hindman cho hai màu, bạn có thể suy ra định lý tương tự như vậy cho hữu hạn màu. Định lý Hindman thường được phát biểu dưới dạng tương đương dễ hiểu hơn nhưng ít liên quan đến điều tôi đề cập lúc này. Chứng minh sự tương đương giữa hai định lý này là một bài tập khác không khó lắm.

**Định lý 4.** Giả sử những số nguyên dương được tô bởi hai màu. Thế thì có thể tìm được những số nguyên dương $$n_1 < n_2 < n_3 < \cdots$$ sao cho mọi tổng hữu hạn các $$n_i$$ phân biệt có cùng màu.

Phiên bản này của định lý liên quan đến phép cộng. Điều gì xảy ra nếu chúng ta quan tâm đến phép nhân? Chúng ta hầu như không biết chắc, vì câu hỏi có vẻ ngây thơ sau đây là một bài toán không giải được.

**Bài toán 4.** Giả sử các số nguyên dương được tô bởi hữu hạn màu. Phải chăng luôn luôn có thể tìm được các số nguyên $$n$$ và $$m$$ sao cho $$n, m, n + m$$ và $$nm$$ có cùng một màu? Liệu ít nhất có thể bảo đảm rằng $$m + n$$ và $$mn$$ có cùng một màu (ngoại trừ trường hợp tầm thường $$m = n = 2$$)?

Bài toán này có vẻ giống như một bài toán IMO. Điểm khác nhau là ở chỗ nó khó hơn rất nhiều (và người ta không biết đã có ai đó giải nó chưa hay nghĩ rằng nó phù hợp với một cuộc tranh tài toán học).

## 5. Từ lý thuyết tổ hợp đến hình học vô hạn chiều

Chúng ta trình bày không gian ba chiều nhờ toạ độ. Một khi đã làm xong điều đó, chúng ta dễ dàng định nghĩa không gian $$d$$ chiều với $$d$$ là một số nguyên dương bất kỳ. Tất cả những điều mà chúng ta phải làm là trình bày các khái niệm bằng thuật ngữ toạ độ và kế đó tăng số lượng các toạ độ. Chẳng hạn một hình lập phương bốn chiều có thể được định nghĩa như tập hợp các điểm $$(x, y, z, w)$$ trong đó mỗi số $$x, y, z$$ và $$w$$ nằm trong khoảng 0 và 1.

Nếu chúng ta muốn (như chúng ta thường làm với các bài toán trình độ đại học), chúng ta còn có thể mở rộng các khái niệm của chúng ta ra không gian vô hạn chiều. Chẳng hạn, một hình cầu vô hạn chiều bán kính 1 có thể được định nghĩa là tập hợp của mọi dãy $$(a_1, a_2, a_3, \dots)$$ số thực thoả mãn

$$a_1^2 + a_2^2 + a_3^2 + \cdots = 1.$$

(Ở đây tôi dùng chữ "hình cầu" theo nghĩa là mặt ngoài của quả cầu chứ không phải là một khối cầu đặc.)

Trong thế giới vô hạn chiều của chúng ta, chúng ta cũng muốn nói đến đường thẳng, mặt phẳng và những "siêu phẳng" đa chiều. Nói riêng, chúng ta quan tâm đến những siêu phẳng vô hạn chiều. Làm thế nào để chúng ta định nghĩa chúng? Vâng, một mặt phẳng đi qua gốc toạ độ trong không gian ba chiều có thể được định nghĩa bằng cách lấy hai điểm $$x = (x_1, x_2, x_3)$$ và $$y = (y_1, y_2, y_3)$$ và thành lập mọi tổ hợp $$\lambda x + \mu y$$ của hai điểm này. (Ở đây, $$\lambda x + \mu y$$, khi viết dưới dạng toạ độ sẽ là $$(\lambda x_1 + \mu y_1, \lambda x_2 + \mu y_2, \lambda x_3 + \mu y_3)$$.) Chúng ta có thể tiến hành tương tự trong không gian vô hạn chiều. Chúng ta lấy dãy các điểm $$p_1, p_2, p_3, \dots$$ (ở đây mỗi $$p_i$$ sẽ là một dãy vô hạn các số thực) và chúng ta lấy tất cả các tổ hợp (trong một số điều kiện nào đó có tính kỹ thuật) có dạng

$$\lambda_1 p_1 + \lambda_2 p_2 + \lambda_3 p_3 + \cdots$$

Giao của một mặt cầu vô hạn chiều với một siêu phẳng vô hạn chiều hoá ra là một mặt cầu vô hạn chiều khác. (Tạm gác yếu tố vô hạn chiều, điều này cũng giống như khi chúng ta cắt một mặt cầu bằng một mặt phẳng, chúng ta sẽ được một đường tròn.) Chúng ta hãy gọi đây là mặt cầu con của mặt cầu nguyên thuỷ. Một lần nữa chúng ta cảm thấy rằng đây là điều kiện lý tưởng cho một định lý kiểu Ramsey vì chúng ta có một cấu trúc (một mặt cầu) với nhiều cấu trúc con (các mặt cầu con) giống với cấu trúc ban đầu một cách chính xác. Giả sử rằng chúng ta tô một mặt cầu vô hạn chiều với hai màu. Liệu chúng ta có thể tìm được một mặt cầu con được tô bởi một màu?

Có một vài lý do để mong đợi một kết quả như vậy là đúng. Sau hết, nó khá tương tự với định lý Hindman ở chỗ cả hai phát biểu đều liên quan đến việc tô màu một đối tượng vô hạn chiều nào đó, định nghĩa bởi toạ độ, và tìm kiếm một đối tượng con vô hạn chiều cùng loại đơn sắc. Nó giống như trong định lý Hindman khi mọi toạ độ đều là 0 hay 1.

Mặc dầu vậy, không may câu trả lời là không. Nếu $$p$$ thuộc về một mặt cầu con thì $$-p$$ phải thuộc về chính mặt cầu con đó. Như vậy chúng ta có thể tô màu $$p$$ đỏ nếu toạ độ đầu tiên khác không là dương và tô $$p$$ xanh nếu toạ độ đầu tiên khác không là âm. Bằng cách này $$p$$ và $$-p$$ luôn luôn nhận màu khác nhau. (Vì tổng bình phương các toạ độ của chúng bằng 1, chúng không thể bằng không tất cả.)

Nhận xét khó chịu này làm rõ một điểm khác nhau nữa giữa các bài toán IMO và các vấn đề trong nghiên cứu toán học:

**Nguyên lý 1.** Một tỷ lệ lớn các giả thuyết phát sinh trong quá trình nghiên cứu của một ai đó hoá ra là dễ dàng hay là được phát biểu sai. Người ta phải may mắn lắm mới gặp phải một bài toán thú vị.

Mặc dầu vậy, trong những trường hợp này, chúng ta có thể áp dụng một phương án của chiến lược mà tôi đề cập trước đó:

**Chiến lược 3.** Nếu vấn đề mà bạn suy nghĩ hoá ra là không thú vị, hãy thay đổi nó.

Đây là một thay đổi nhỏ trong bài toán tô màu các mặt cầu biến bài toán này từ một bài toán dở thành một bài toán tuyệt vời. Chúng ta hãy gọi một mặt cầu con là $$\varepsilon$$-đơn sắc nếu như có một màu sao cho mỗi điểm của mặt cầu con nằm trong khoảng cách $$\varepsilon$$ tính từ một điểm nào đó được tô màu này. Chúng ta xét $$\varepsilon$$ nhỏ, như vậy về cơ bản chúng ta không yêu cầu mọi điểm của mặt cầu con đều là đỏ (chẳng hạn vậy), mà chỉ đơn thuần mỗi điểm của mặt cầu con gần với một điểm đỏ.

**Bài toán 5.** Nếu như mặt cầu vô hạn chiều được tô bởi hai màu, và $$\varepsilon$$ là một số thực dương, liệu chúng ta luôn luôn có thể tìm được một mặt cầu con vô hạn chiều $$\varepsilon$$-đơn sắc?

Đây là một vấn đề mở trong một thời gian dài và trở thành một câu hỏi chủ điểm trong lý thuyết không gian Banach, nó chính thức hoá ý tưởng của không gian vô hạn chiều và là một trong những khái niệm chủ đạo của toán học ở tầm nghiên cứu.

Không may thay, nó cũng đã có câu trả lời phủ định, nhưng phản ví dụ cho vấn đề này là thú vị hơn nhiều và kém rõ ràng hơn nhiều so với phản ví dụ cho phiên bản xấu của vấn đề. Nó được tìm ra bởi Odell và Schlumprecht. Ví dụ của Odell và Schlumprecht làm tiêu tan hy vọng tìm ra một định lý kiểu Hindman cho không gian Banach (ngoại trừ một không gian đặc biệt khá tương tự với không gian các dãy nhị phân mà tôi có tìm được một định lý). Mặc dầu vậy, nó không phá vỡ hoàn toàn mối liên hệ giữa lý thuyết Ramsey và lý thuyết không gian Banach như chúng ta thấy trong phần kế tiếp.

Trước khi chúng ta chấm dứt phần này, cho phép tôi đề cập thêm một sự khác nhau giữa các bài toán IMO và các bài toán nghiên cứu:

**Nguyên lý 2.** Một vấn đề nghiên cứu có thể thay đổi từ chỗ không thể đạt được một điều gì hết sang một mục tiêu thực tiễn.

Đối với ai đó chỉ có kinh nghiệm với những bài toán IMO, điều này có vẻ kỳ lạ: Làm sao mà cái khó của bài toán có thể thay đổi theo thời gian? Nhưng nếu bạn nhìn lại kinh nghiệm toán học của chính mình, bạn sẽ thấy nhiều ví dụ mà các bài toán "trở nên dễ dàng". Chẳng hạn xét bài toán tìm số thực dương $$x$$ sao cho $$x^{1/x}$$ cực đại. Nếu bạn biết dùng đúng công cụ, bạn sẽ lý luận như sau. Logarithm của $$x^{1/x}$$ là $$\frac{\log x}{x}$$, và logarithm là một hàm tăng, cho nên bài toán tương đương với cực đại hoá $$\frac{\log x}{x}$$. Lấy đạo hàm ta được $$\frac{1 - \log x}{x^2}$$, đạo hàm này triệt tiêu khi $$x = e$$ và hàm số giảm sau đó. Như vậy cực đại đạt được tại $$x = e$$. Lời giải này nói chung không phức tạp trên cả hai phương diện hiểu được nó và tìm lời giải nhưng chỉ dành cho những ai hiểu biết một chút về giải tích. Cho nên bài toán là ngoài tầm tay những ai không biết giải tích và mục tiêu thực tiễn mà những người biết giải tích làm. Một điều tương tự như vậy xảy ra trong nghiên cứu toán học, nhưng điều mà tôi muốn nhấn mạnh thêm là nó có thể là một hiện tượng tập thể chứ không chỉ là một cá nhân đơn lẻ. Đó là có nhiều bài toán ngoài tầm tay đơn giản chỉ vì người ta chưa phát minh ra đúng thứ công cụ cần dùng.

Bạn có thể thắc mắc rằng điều này không thực sự có nghĩa là bài toán ngoài tầm tay: Nó chỉ có nghĩa là một phần của việc giải toán là phát minh ra đúng kỹ thuật cần dùng. Trên một phương diện, điều này đúng, nhưng chúng ta đã không nhận thấy một sự kiện là những kỹ thuật toán học thường dùng để giải nhiều bài toán, nhưng các bài toán này lại không phải là chính các bài toán đã thúc đẩy người ta phát minh ra những kỹ thuật này. (Chẳng hạn, Newton và Leibniz không hề phát minh ra giải tích để chúng ta cực đại hoá hàm $$x^{1/x}$$.) Như vậy, có thể xảy ra là Bài toán B trở thành một mục tiêu thực tế bởi vì có ai đó đã phát minh ra đúng kỹ thuật cần dùng trong khi suy nghĩ Bài toán A.

Tôi đề cập tất cả những điều này tại đây vì Odell và Schlumprecht xây dựng phản ví dụ của mình bằng cách sửa đổi (theo cách thông minh nhất) một ví dụ của Schlumprecht xây dựng vài năm trước đây vì một mục tiêu hoàn toàn khác.

## 6. Nói thêm một chút về không gian Banach

Tôi nhận thấy tôi chưa giải thích thật rõ ràng không gian Banach là gì, và tôi cần nhấn mạnh rằng khái niệm khoảng cách trong không gian vô hạn chiều chỉ là sự tổng quát hoá định lý Pythagore và khoảng cách của một điểm $$(a_1, a_2, a_3, \dots)$$ đến gốc toạ độ được định nghĩa là

$$\sqrt{a_1^2 + a_2^2 + a_3^2 + \cdots}$$

Mặc dầu vậy, các khái niệm khoảng cách khác có thể được dùng và tiện dụng. Chẳng hạn với mọi $$p \ge 1$$ chúng ta có thể định nghĩa khoảng cách từ $$(a_1, a_2, a_3, \dots)$$ đến gốc toạ độ là

$$(\lvert a_1\rvert^p + \lvert a_2\rvert^p + \lvert a_3\rvert^p + \cdots)^{1/p}.$$

Tất nhiên có những dãy mà con số này là vô hạn. Chúng ta xem như những dãy này không thuộc về không gian.

Ban đầu không dễ nhận ra rằng khái niệm khoảng cách là hợp lý, nhưng hoá ra nó có nhiều tính chất rất hay. Ký hiệu $$a$$ và $$b$$ cho các dãy $$(a_1, a_2, a_3, \dots)$$ và $$(b_1, b_2, b_3, \dots)$$, và ký hiệu $$\lVert a\rVert$$ và $$\lVert b\rVert$$ cho các khoảng cách từ $$a$$ và $$b$$ đến gốc toạ độ (thường được gọi là *chuẩn* của $$a$$ và $$b$$), chúng ta có thể diễn đạt lại các tính chất đó như sau:

1. $$\lVert a\rVert = 0$$ nếu và chỉ nếu $$a = (0, 0, 0, \dots)$$.
2. $$\lVert \lambda a\rVert = \lvert \lambda\rvert \cdot \lVert a\rVert$$ với mọi $$a$$.
3. $$\lVert a + b\rVert \le \lVert a\rVert + \lVert b\rVert$$ với mọi $$a$$ và $$b$$.

Cả ba tính chất này đều quen thuộc với chúng ta giống như khái niệm khoảng cách thông thường trong không gian. (Để ý rằng chúng ta có thể định nghĩa khoảng cách từ $$a$$ đến $$b$$ là $$\lVert a - b\rVert$$.) Một *không gian Banach dãy* là tập hợp các dãy trang bị một chuẩn thoả các tính chất (1)–(3) nói trên, cùng với một điều kiện có tính chất kỹ thuật (gọi là tính đầy đủ) mà tôi không thảo luận ở đây.

Một ví dụ đặc biệt khi $$\lVert a\rVert$$ được định nghĩa bằng $$\left(\sum_{i=1}^{\infty} a_i^2\right)^{1/2}$$ là một loại không gian Banach rất đặc biệt gọi là *không gian Hilbert*. Tôi sẽ không nói không gian Hilbert là gì ngoại trừ đặc điểm không gian này có các tính chất đối xứng rất tốt. Một trong những tính chất lý thú này là mỗi không gian con của không gian Hilbert về căn bản rất giống với không gian sinh ra nó. Chúng ta đã thấy chuyện này: Khi chúng ta cắt một mặt cầu vô hạn chiều bởi một siêu phẳng vô hạn chiều, chúng ta nhận được một mặt cầu vô hạn chiều khác. Tính chất mọi không gian con đều "đẳng cấu" với cả không gian ban đầu có vẻ như không đúng cho mọi không gian khác, do vậy Banach tự đặt ra cho mình câu hỏi sau đây vào những năm 1930:

**Bài toán 6.** Phải chăng mỗi không gian đẳng cấu với mọi không gian con vô hạn chiều của nó thì đẳng cấu với một không gian Hilbert?

Phát biểu giảm nhẹ hơn là, phải chăng không gian Hilbert là không gian duy nhất có đặc tính lý thú này? Cái khó của câu hỏi này là hai không gian vô hạn chiều có thể đẳng cấu với nhau theo nhiều cách, do vậy loại bỏ chúng ra để chọn ra một không gian phi Hilbert và một không gian con khéo chọn nào đó có vẻ là điều khó khăn.

Đây là một ví dụ khác cho thấy một bài toán có thể thay đổi từ chỗ không giải được sang chỗ có thể giải được nhờ phát triển liên hệ với những bài toán khác, và có thể nói tôi vừa đủ may mắn ở vào đúng vị trí và vào đúng thời điểm. Một công trình của Komorowski và Tomczak–Jaegermann (một cách ngẫu nhiên, tôi đề cập tới vài nhà toán học mà tên gọi không có ý nghĩa lắm với hầu hết những độc giả của bài báo này, nhưng tôi quyết định chống lại cách giới thiệu họ bằng cách mở đầu "một nhà toán học gọi là") cho thấy nếu như tồn tại một phản ví dụ cho bài toán thì nó khá là hiểm hóc theo một nghĩa nào đó.

Không chắc là có một không gian hiểm hóc đến mức thỏa mãn yêu cầu, nhưng vài năm trước đây Maurey và tôi đã xây dựng một không gian rất hiểm hóc, và không gian hiểm hóc của chúng tôi hiểm hóc đến mức với mọi lý do khác nhau nó không thể là phản ví dụ cho câu hỏi của Banach. Nó làm tăng khả năng câu trả lời khẳng định cho câu hỏi của Banach bởi vì ví dụ đẹp không thoả mãn, ví dụ hiểm hóc cũng không thoả mãn. Để có một cách tiếp cận như công trình này, tôi cần phải chứng minh một phát biểu loại sau đây:

**Phát biểu 1.** Mỗi không gian Banach vô hạn chiều có một không gian con vô hạn chiều thoả mãn mọi không gian con của nó là đẹp hay mọi không gian con của nó là hiểm hóc.

Bây giờ chúng ta đã thấy hơi hướng của lý thuyết Ramsey: Chúng ta có thể xem các không gian con đẹp là "đỏ" và các không gian con hiểm hóc là "xanh".

## 7. Một định lý yếu kiểu Ramsey cho các không gian con

Mặc dầu vậy, có một điểm khác biệt quan trọng giữa phát biểu 1 và các phát biểu ban đầu của chúng ta về lý thuyết Ramsey, đó là đối tượng mà chúng ta tô màu là những không gian vô hạn chiều chứ không phải là các điểm. (Tuy nhiên tôi muốn chỉ ra rằng trong định lý Ramsey chúng ta tô màu các cạnh chứ không phải các điểm, do vậy ý tưởng tô màu một cái gì đó không phải là điểm không phải là hoàn toàn mới.) Chúng ta làm sao để đưa chúng vào chương trình làm việc của chúng ta?

Trên thực tế điều này không khó lắm. Các cấu trúc mà chúng ta tô màu có thể xem như "cấu trúc của mọi không gian con của một không gian đã cho". Nếu chúng ta lấy một không gian con tuỳ ý thì mọi không gian con của nó tạo thành một cấu trúc tương tự như cấu trúc ban đầu, do vậy chúng ta có thể suy tính chứng minh một định lý kiểu Ramsey.

Điều tốt nhất mà chúng ta hy vọng chứng minh sẽ là một cái gì đó như sau: Nếu bạn tô màu xanh hay đỏ tất cả các không gian con của một không gian thì ắt phải có một không gian con mà mọi không gian con của nó được tô bằng cùng một màu. Tuy nhiên, không ngạc nhiên lắm khi điều này hoá ra quá viển vông để hy vọng do những nguyên nhân buồn tẻ và lý thú. Lý do buồn tẻ tương tự như lý do chúng ta không thể tô các điểm của một mặt cầu vô hạn chiều và hy vọng là có thể tìm được một mặt cầu con đơn sắc vô hạn chiều. Lý do lý thú là ngay cả khi chúng ta phát biểu lại bài toán đi tìm những không gian con mà chúng gần như tất cả có cùng một màu (chữ "gần như" hiểu theo một nghĩa thích hợp), các kết quả của Odell và Schlumprecht, đề cập tới việc tô màu các điểm, có thể được dùng để chỉ ra một cách khá dễ dàng rằng chúng ta không nhất thiết tìm được chúng.

Có vẻ như chúng ta đã tới đường cùng, nhưng trên thực tế chưa tới mức như vậy, lý do là tôi nghĩ rằng mình không cần đến toàn bộ sức mạnh của định lý Ramsey. Thay vào đó, tôi có thể giải quyết vấn đề với một "định lý Ramsey yếu" mà tôi sẽ trình bày ngắn gọn sau đây.

Để bắt đầu, tôi cần phải giới thiệu một trò chơi có vẻ kỳ lạ. Giả sử ta có một tập hợp $$\Sigma$$ các dãy có dạng $$(a_1, a_2, a_3, \dots)$$ trong đó tất cả các $$a_i$$ là các điểm của không gian Banach. (Tại chỗ này và nhiều chỗ trước đó, điều quan trọng là cần phải nhớ đối tượng mà tôi nói tới là gì. Điều này hơi khó hiểu: Như tôi vừa mới nói, $$\Sigma$$ là tập hợp các dãy, nhưng các số hạng trong mỗi dãy lại là các điểm trong không gian Banach, và mỗi điểm là một dãy số thực. Vậy $$\Sigma$$ là tập hợp các dãy của các dãy số thực. Người ta có thể tiến xa hơn khi nói rằng mỗi số thực được biểu diễn bằng số thập phân vô hạn, do vậy $$\Sigma$$ là tập hợp của những dãy của những dãy của những dãy số từ 0 đến 9. Nhưng có vẻ như dễ hơn khi xem các số hạng $$a_n$$ như là các điểm của không gian vô hạn chiều và quên rằng chúng có toạ độ.) Cho tập hợp $$\Sigma$$, các người chơi $$A$$ và $$B$$, và trò chơi như sau. Người chơi $$A$$ chọn không gian con $$S_1$$. Kế đó người chơi $$B$$ chọn điểm $$a_1$$ trong $$S_1$$. Người chơi $$A$$ giờ đây chọn không gian con $$S_2$$ (không cần phải là không gian con của $$S_1$$) và người chơi $$B$$ chọn điểm $$a_2$$ trong $$S_2$$. Và cứ thế tiếp tục. Kết thúc quá trình vô hạn này, người chơi $$B$$ chọn được một dãy $$(a_1, a_2, a_3, \dots)$$. Nếu như dãy này là một trong các dãy của $$\Sigma$$ thì $$B$$ thắng, ngược lại $$A$$ thắng.

Rõ ràng là ai thắng trong trò chơi này phụ thuộc rất nhiều vào $$\Sigma$$. Chẳng hạn như nếu có một không gian con $$S$$ sao cho không thể tìm các điểm $$a_n$$ trong $$S$$ tạo thành dãy $$(a_1, a_2, a_3, \dots)$$ trong $$\Sigma$$ thì $$A$$ sẽ thắng một cách dễ dàng bằng cách nước đi nào cũng chọn $$S$$, nhưng nếu $$\Sigma$$ chứa hầu hết các dãy thì $$B$$ cần có một chiến lược chơi để thắng.

Ở đây định lý Ramsey yếu hoá ra là đủ để chứng minh một phiên bản phù hợp chính xác của phát biểu 1 và do vậy trả lời câu hỏi của Banach (Bài toán 6). Tôi đã đơn giản hoá phát biểu một chút.

Trước khi tôi đưa ra chính phát biểu, chúng ta hãy tiến hành định nghĩa sau. Nếu $$S$$ là một không gian con, *hạn chế của trò chơi trên $$S$$* là trò chơi mà tất cả các không gian con $$S_1, S_2, \dots$$ chọn bởi $$A$$ phải là không gian con của $$S$$ (và do vậy mọi điểm chọn bởi $$B$$ phải là điểm trong $$S$$).

**Định lý 5.** Với mỗi tập hợp $$\Sigma$$ bao gồm các dãy trong không gian Banach, tồn tại một không gian con $$S$$ sao cho hoặc là $$B$$ có một chiến lược chiến thắng với hạn chế của trò chơi trên $$S$$ hay là không có dãy nào trong $$\Sigma$$ được tạo thành từ các điểm của $$S$$.

Để hiểu tại sao người ta gọi nó là định lý Ramsey yếu, chúng ta hãy tô màu đỏ một dãy nếu như nó thuộc về $$\Sigma$$ và tô màu xanh nếu ngược lại. Khi đó định lý nói rằng chúng ta có thể tìm được một không gian con $$S$$ thế nào cho hoặc là tất cả các dãy tạo thành từ các điểm của $$S$$ là xanh, hoặc là có rất nhiều dãy đỏ tạo thành từ các điểm trong $$S$$ đến mức nếu trò chơi giới hạn trên $$S$$ thì $$B$$ có một chiến lược chiến thắng để sinh ra các dãy đỏ.

Nói cách khác, chúng ta đã thay "mọi dãy trong $$S$$ đều màu đỏ" bằng "trong $$S$$ có nhiều dãy màu đỏ đến mức $$B$$ có một chiến lược chiến thắng để sinh ra chúng".

Đó là một cách tạo thành phát biểu và chúng ta thấy rằng nó vừa đủ cho mục đích của chúng ta, nhưng chứng minh nó lại là một chuyện khác. Điều này cho tôi thấy một điểm khác nhau giữa các bài toán IMO và các bài toán nghiên cứu, đó là chiến lược giải quyết vấn đề sau đây có vai trò chủ đạo trong các bài toán nghiên cứu hơn là các bài toán IMO:

**Chiến lược 4.** Nếu bạn cố gắng chứng minh một phát biểu toán học, bạn hãy tìm kiếm một phát biểu tương tự đã được chứng minh rồi và cố gắng sửa đổi phép chứng minh một cách thích hợp.

Tôi không dám nói rằng điều này luôn luôn áp dụng được trong nghiên cứu hay là không bao giờ dùng được trong một bài toán IMO, nhưng đối với toán IMO thông thường phải bắt đầu từ con số không.

Quay trở lại với định lý Ramsey yếu, hoá ra là nó giống với định lý Ramsey vô hạn được tìm ra bởi Galvin và Prikry. Chúng giống nhau đến mức tôi có thể sửa đổi lý luận và chứng minh cái tôi cần. Và may mắn thay, tôi có tham dự khoá học tại Cambridge vài năm trước đây trong đó Béla Bollobás đã giảng định lý của Galvin và Prikry.

## 8. Kết luận

Tôi không có gì để nói nhiều trong phần kết luận mà tôi chưa đề cập. Mặc dù vậy, có một điểm đáng chú ý. Nếu bạn là một độc giả từng tham dự IMO, có vẻ như tài giải toán của bạn đã phát triển mà không cần bạn phải làm gì: Một vài người chỉ đơn giản là giỏi toán. Nhưng nếu bạn có tham vọng trở thành một nhà nghiên cứu toán học thì sớm hay muộn bạn cũng phải lưu tâm đến hai nguyên tắc sau:

- **Nguyên tắc 1.** Nếu bạn có thể giải một bài toán nghiên cứu trong một vài giờ thì bài toán đó có thể là không thú vị lắm.
- **Nguyên tắc 2.** Thành công trong nghiên cứu toán học phụ thuộc nhiều vào sự nỗ lực làm việc.

Điều này là rõ ràng từ chính những ví dụ mà tôi đã đưa ra. Khi dự định giải một bài toán nghiên cứu thú vị và sáng tạo, người ta thường chỉ có một ý niệm mơ hồ sẽ bắt đầu từ đâu. Từ một ý niệm mơ hồ đến một kế hoạch tấn công rõ ràng cần thời gian, đặc biệt là hầu hết kế hoạch tấn công rõ ràng sẽ bị bỏ qua vì chúng đơn giản không áp dụng được.

Nhưng bạn cũng cần sẵn sàng để ý đến những mối liên hệ và các điểm tương đồng với những bài toán khác và phải phát triển những kỹ thuật và bộ đồ nghề của mình, một chút kiến thức toán học... Đằng sau bất cứ nghiên cứu thành công nào, nhà toán học phải bỏ ra hàng ngàn giờ suy tư về toán học, chỉ có vài giờ trong số đó trực tiếp dẫn đến phát minh. Thật lạ là mỗi người đều chuẩn bị cho những giờ như vậy theo một cách nào đó. Có lẽ là vì một nguyên tắc khác như sau:

- **Nguyên tắc 3.** Nếu bạn thực sự quan tâm đến toán học thì việc làm toán nặng nhọc không giống như việc nhà: Đó là cái mà bạn muốn làm.

## Đọc thêm

1. Ron Graham, Bruce Rothschild, and Joel Spencer, *Ramsey Theory*, Wiley-Interscience Series in Discrete Mathematics and Optimization, Wiley, New York (1990).
2. Béla Bollobás, *Linear Analysis: An Introductory Course*, 2nd ed., Cambridge University Press, Cambridge (1999).
3. Edward Odell and Thomas Schlumprecht, *The distortion problem*, Acta Mathematica 173, 259–281 (1994).
4. W. Timothy Gowers, *An infinite Ramsey theorem and some Banach-space dichotomies*, Annals of Mathematics (2) 156, 797–833 (2002).
5. W. Timothy Gowers, *Ramsey methods in Banach spaces*, in W. B. Johnson and J. Lindenstrauss (eds.), *Handbook of the Geometry of Banach Spaces*, vol. 2, pp. 1071–1097, North-Holland, Amsterdam (2003).
6. William B. Johnson and Joram Lindenstrauss, *Basic concepts in the geometry of Banach spaces*, in *Handbook of the Geometry of Banach Spaces*, vol. 1, pp. 1–84, North-Holland, Amsterdam (2001).

*Bài viết được dịch từ nguyên bản tiếng Anh "How do IMO Problems Compare with Research Problems? Ramsey Theory as a Case Study" của tác giả W. Timothy Gowers, trích từ sách "An Invitation to Mathematics — From competitions to research" (D. Schleicher, M. Lackmann eds., Springer-Verlag, 2011).*
