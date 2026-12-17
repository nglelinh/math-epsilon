---
layout: epsilon_article
issue_slug: "so-18"
slug: "09-duoi-bat-va-chay-thoat"
section: "Toán học giải trí"
title: "Đuổi bắt và chạy thoát"
author: "Trịnh Đào Chiến"
pages: "63–71"
year: 2020
lang: vi
permalink: /epsilon/so-18/duoi-bat-va-chay-thoat/
---

*Trịnh Đào Chiến (Gia Lai)*

**Giới thiệu.** Lý thuyết trò chơi là một nhánh của Toán học ứng dụng. Ngành này nghiên cứu các tình huống chiến thuật, trong đó các đối thủ lựa chọn các hành động khác nhau để cố gắng làm tối ưu kết quả nhận được. Bắt đầu từ những năm 1970, Lý thuyết trò chơi bắt đầu được áp dụng cho nghiên cứu về hành vi động vật, trong đó có sự phát triển của các loài qua chọn lọc tự nhiên, chẳng hạn hành vi Đuổi bắt và Chạy thoát. Bài viết này đề cập vài câu chuyện như vậy, từ dân gian đến hiện đại.

## Từ một bài toán dân gian

Chuyện dân gian kể rằng, có một con cáo và một chú thỏ sống trong 17 cái hang động dọc theo đỉnh núi tạo thành một vòng tròn lớn. Khoảng cách giữa mỗi cái hang là khá xa. Cáo luôn muốn tìm cách để ăn thịt thỏ.

Một hôm, cáo và thỏ nhìn nhau từ xa. Thỏ nói với cáo: "Anh không cần lúc nào cũng phải tìm cách ăn thịt tôi. Chúng ta đánh số thứ tự cho 17 cái hang, lần lượt từ số 1 đến số 17. Tôi chọn ba cái hang gần nhau, mỗi cái hang ở 10 ngày. Anh xuất phát từ cái hang số 17. Lần thứ nhất đi cách một cái hang, đến hang số 1 tìm tôi. Lần thứ hai đi cách hai cái hang, đến hang số 3 tìm tôi. Lần thứ ba đi cách 3 cái hang, đến hang số 6 tìm tôi. Cứ lần lượt như vậy, trong vòng 30 ngày, không quan trọng anh vào cái hang nào bao nhiêu lần, chỉ cần anh tìm thấy tôi thì anh có thể ăn thịt tôi ngay."

Cáo nghĩ: "Trong vòng một tháng, ta nhất định tìm được mi, ta sẽ ăn thịt mi". Vì thế cáo đồng ý ngay. Nhưng con cáo giảo hoạt tìm trong suốt cả một tháng mà vẫn không tìm thấy thỏ.

Bạn hãy cho biết, chú thỏ thông minh đã ở trong 3 chiếc hang liền kề nào?

Trước tiên, chúng ta hãy phân tích những lần cáo vào hang, là những hang số bao nhiêu.

- Lần thứ nhất, cáo đi cách một cái hang, vào hang số 1.
- Lần thứ hai, cáo đi cách hai cái hang, vào hang số $$1 + 2 = 3$$.
- Lần thứ ba, cáo đi cách ba cái hang, vào hang số $$1 + 2 + 3 = 6$$.
- Lần thứ tư, cáo đi cách bốn cái hang, vào hang số $$1 + 2 + 3 + 4 = 10$$.
- ...
- Lần thứ $$n$$, cáo đi cách $$n$$ cái hang, vào hang số $$1 + 2 + 3 + \dots + n = \frac{n(n+1)}{2}$$.

Sau đây là bảng các số dư lần lượt của $$n$$, $$n+1$$, $$\frac{n(n+1)}{2}$$ khi chia cho 17:

| $$n$$ | $$n+1$$ | $$\frac{n(n+1)}{2} \pmod{17}$$ |
| :---: | :---: | :---: |
| 1 | 2 | 1 |
| 2 | 3 | 3 |
| 3 | 4 | 6 |
| 4 | 5 | 10 |
| 5 | 6 | 15 |
| 6 | 7 | 4 |
| 7 | 8 | 11 |
| 8 | 9 | 2 |
| 9 | 10 | 11 |
| 10 | 11 | 4 |
| 11 | 12 | 15 |
| 12 | 13 | 10 |
| 13 | 14 | 6 |
| 14 | 15 | 3 |
| 15 | 16 | 1 |
| 16 | 17 | 0 |
| 17 | 18 | 0 |
| 18 | 19 | 1 |
| 19 | 20 | 3 |
| $$\dots$$ | $$\dots$$ | $$\dots$$ |

Vậy con cáo chỉ có thể đi vào các hang số $$1, 2, 3, 4, 6, 10, 11, 15, 17$$ mà không bao giờ đi vào các hang số $$5, 7, 8, 9, 12, 13, 14, 16$$, trong đó có ba cái hang liền kề là $$7, 8, 9$$ hoặc $$12, 13, 14$$. Nếu chú thỏ tinh ranh kia cứ nấp vào ba cái hang đó, mỗi hang 10 ngày, thì vừa đủ 30 ngày con cáo giảo hoạt kia không thể tìm thấy nó!

## đến một phương pháp "Chạy thoát"

Tiếp tục câu chuyện về cáo và thỏ. Một con cáo đang nhẩn nha trong một khu vực hình tròn rộng lớn và khép kín, bỗng thấy một chú thỏ bắt đầu chạy trong khu vực đó. Ngay lập tức, cáo nhắm về hướng thỏ chạy và đuổi theo với vận tốc tương đương với chú thỏ tội nghiệp kia. Xem mỗi con vật như là một điểm di động trong hình tròn này. Câu hỏi đặt ra là, liệu con cáo có thể bắt được con thỏ trong một khoảng thời gian hữu hạn hay không? Và chú thỏ tinh ranh tội nghiệp kia có cách chạy thoát như thế nào để con cáo kia không vồ được.

Vấn đề đặt ra tưởng chừng đơn giản nhưng vào cuối những năm 30 của thế kỷ trước, nó trở thành đề tài trao đổi sôi nổi của một số nhà toán học quan tâm.

Thời trẻ con, khi tham gia vào trò chơi đuổi bắt, chú bé bị rượt đuổi thường tinh ranh chạy dích dắc hoặc loằng ngoằng để bé sau không bắt được. Có phải chăng từ phương pháp *"Chạy thoát"* của trò chơi dân gian đó mà nhà toán học A. S. Besicovitch đã đề xuất một hướng giải quyết khá độc đáo cho bài toán trên.

**Lời giải.** Không mất tính tổng quát, ta có thể giả sử rằng khi cuộc đuổi bắt bắt đầu, chú thỏ đang ở điểm $$T_0$$ nằm bên trong hình tròn bán kính bằng 1. Để theo dõi diễn biến của khoảng cách, ta đặt $$1 - \varepsilon < 1$$ là độ dài khoảng cách $$OT_0$$.

![Đường chạy thoát của Besicovitch trong hình tròn đơn vị](/public/epsilon/so-18/figures/fig09-1.svg)

*Hình 1*

Giả sử rằng ta đã dựng được điểm $$T_{k-1}$$ và khi chú thỏ đến $$T_{k-1}$$ thì con cáo đến $$S_{k-1} \neq T_{k-1}$$. Đặt $$T_k$$ sao cho $$T_{k-1} T_k$$ vuông góc với $$O T_{k-1}$$, có chiều dài $$l_k$$, và giả sử $$S_{k-1}$$ không nằm trong nửa mặt phẳng mở được xác định bởi đường $$O T_{k-1}$$ chứa $$T_k$$ (xem Hình 1).

Trong khi chú thỏ chạy dọc theo đoạn $$T_{k-1} T_k$$, từ $$T_{k-1}$$ đến $$T_k$$ với tốc độ tối đa, chú thỏ sẽ không thể bị bắt và khi đến $$T_k$$, con cáo đang ở tại điểm $$S_k \neq T_k$$ nào đó.

Tổng chiều dài của đường gấp khúc $$T_0 T_1 T_2 \dots$$ là $$\sum_{k=1}^\infty l_k$$. Nếu tổng này là vô hạn, nghĩa là nếu chú thỏ cứ như thế chạy dọc theo đường gấp khúc này mãi mãi, thì nó sẽ không bao giờ bị bắt. Đây mới chỉ là một giả thuyết vì, tồn tại hay không một đường gấp khúc như vậy mà luôn nằm bên trong hình tròn?

Ta có

$$OT_n^2 = (1 - \varepsilon)^2 + \sum_{k=1}^n l_k^2 < 1 - \varepsilon + \sum_{k=1}^n l_k^2.$$

Do đó, đường gấp khúc $$T_0 T_1 T_2 \dots$$ sẽ luôn nằm bên trong của hình tròn nếu

$$\sum_{k=1}^\infty l_k^2 < \varepsilon.$$

Vấn đề còn lại là, hãy chỉ ra một dãy $$l_1, l_2, \dots$$ thỏa mãn điều kiện này. Đặt

$$l_k = c k^{-3/4},$$

trong đó $$c = \frac{\varepsilon}{2}$$ (hoặc $$c^2 < \varepsilon/3$$). Khi đó $$\sum_{k=1}^\infty l_k$$ là vô hạn và

$$\sum_{k=1}^\infty l_k^2 = c^2 \sum_{k=1}^\infty k^{-3/2} < c^2 \left( 1 + \int_1^\infty x^{-3/2}\, dx \right) = 3 c^2 < \varepsilon.$$

Vậy dãy $$(l_k)$$ xác định như trên là dãy thỏa mãn điều kiện. Bài toán được giải quyết.

## Từ một trò chơi vi phân

Lại một câu chuyện nữa về cáo và thỏ. Một con cáo đang nhẩn nha, bỗng thấy một chú thỏ bắt đầu chạy băng qua một cánh đồng, trên một đường thẳng vuông góc với đường thẳng nối giữa vị trí ban đầu của cáo và thỏ. Ngay lập tức, cáo nhắm về hướng thỏ chạy và đuổi theo với vận tốc tương đương với chú thỏ tội nghiệp kia.

Trong hệ tọa độ vuông góc (Hình 2) giả sử rằng, tại thời điểm đầu tiên, chú thỏ ở gốc tọa độ và con cáo ở điểm $$(L, 0)$$, $$L > 0$$. Chú thỏ chạy lên theo trục $$Oy$$ và con cáo cứ nhắm thẳng hướng chú thỏ đang chạy mà đuổi theo với tốc độ bằng nhau. Khi con cáo chạy đến điểm $$(x, y)$$ thì chú thỏ chạy đến điểm $$(0, y_1)$$, $$y_1 > 0$$.

Ta nhắc lại rằng, độ dốc của đường thẳng đi qua hai điểm $$(x_1, y_1)$$ và $$(x_2, y_2)$$, với $$x_1 \neq x_2$$, là

$$m = \frac{y_2 - y_1}{x_2 - x_1}.$$

![Đường đuổi bắt của cáo và thỏ trong hệ tọa độ Oxy](/public/epsilon/so-18/figures/fig09-2.svg)

*Hình 2*

Lưu ý rằng, vì hai con vật chạy với tốc độ bằng nhau nên $$y_1$$ (quãng đường chạy của thỏ) bằng độ dài cung (quãng đường chạy của cáo) từ điểm $$(L, 0)$$ đến điểm $$(x, y)$$. Hơn nữa, ta đã biết rằng độ dài cung này được tính theo công thức tích phân sau

$$\int_x^L \sqrt{1 + \left(\frac{\mathrm{d}y}{\mathrm{d}x}\right)^2}\, \mathrm{d}x.$$

Vì độ dốc $$m$$ tại $$x$$ là $$\frac{\mathrm{d}y}{\mathrm{d}x}$$, nên ta có

$$\frac{\mathrm{d}y}{\mathrm{d}x} = \frac{y - \int_x^L \sqrt{1 + \left(\frac{\mathrm{d}y}{\mathrm{d}x}\right)^2}\, \mathrm{d}x}{x - 0},$$

hay

$$x \cdot \frac{\mathrm{d}y}{\mathrm{d}x} = y - \int_x^L \sqrt{1 + \left(\frac{\mathrm{d}y}{\mathrm{d}x}\right)^2}\, \mathrm{d}x.$$

Bây giờ, để loại bỏ tích phân, ta cần lấy đạo hàm cả hai vế. Ta có

$$\frac{\mathrm{d}}{\mathrm{d}x}\left( x \cdot \frac{\mathrm{d}y}{\mathrm{d}x} \right) = \frac{\mathrm{d}}{\mathrm{d}x}\left( y - \int_x^L \sqrt{1 + \left(\frac{\mathrm{d}y}{\mathrm{d}x}\right)^2}\, \mathrm{d}x \right),$$

biến đổi tương đương thành

$$\frac{\mathrm{d}y}{\mathrm{d}x} + x \cdot \frac{\mathrm{d}^2 y}{\mathrm{d}x^2} = \frac{\mathrm{d}y}{\mathrm{d}x} - \frac{\mathrm{d}}{\mathrm{d}x}\left( \int_x^L \sqrt{1 + \left(\frac{\mathrm{d}y}{\mathrm{d}x}\right)^2}\, \mathrm{d}x \right),$$

$$x \cdot \frac{\mathrm{d}^2 y}{\mathrm{d}x^2} = -\frac{\mathrm{d}}{\mathrm{d}x}\left( \int_x^L \sqrt{1 + \left(\frac{\mathrm{d}y}{\mathrm{d}x}\right)^2}\, \mathrm{d}x \right) = \frac{\mathrm{d}}{\mathrm{d}x}\left( \int_L^x \sqrt{1 + \left(\frac{\mathrm{d}y}{\mathrm{d}x}\right)^2}\, \mathrm{d}x \right).$$

Bây giờ, sử dụng công thức tích phân

$$\frac{\mathrm{d}}{\mathrm{d}x}\left( \int_a^x f(t)\, \mathrm{d}t \right) = f(x),$$

ta có

$$x \cdot \frac{\mathrm{d}^2 y}{\mathrm{d}x^2} = \sqrt{1 + \left(\frac{\mathrm{d}y}{\mathrm{d}x}\right)^2}.$$

Giải phương trình vi phân này bằng phương pháp tách biến bằng cách đặt $$z = \frac{\mathrm{d}y}{\mathrm{d}x}$$. Ta có phương trình

$$x \cdot \frac{\mathrm{d}z}{\mathrm{d}x} = \sqrt{1 + z^2},$$

do đó

$$\int \frac{\mathrm{d}z}{\sqrt{1 + z^2}} = \int \frac{\mathrm{d}x}{x}.$$

Lại đặt $$z = \tan\theta$$, ta có $$1 + z^2 = \frac{1}{\cos^2\theta} = \sec^2\theta$$ và $$\mathrm{d}z = \sec^2\theta \cdot \mathrm{d}\theta$$. Vì vậy

$$\int \frac{\sec^2\theta \cdot \mathrm{d}\theta}{\sec\theta} = \ln x + C,$$

hay là

$$\int \sec\theta \cdot \mathrm{d}\theta = \ln x + C,$$

hoặc

$$\ln\lvert \sec\theta + \tan\theta \rvert = \ln x + C.$$

Để xác định $$\sec\theta$$ và $$\tan\theta$$ theo $$z$$, ta xét tam giác vuông như Hình 3.

![Tam giác vuông đổi biến lượng giác](/public/epsilon/so-18/figures/fig09-3.svg)

*Hình 3*

Ta có $$z = \tan\theta$$ và $$\sec\theta = \sqrt{1 + z^2}$$. Do đó phương trình

$$\ln\left\lvert z + \sqrt{1 + z^2} \right\rvert = \ln x + C,$$

tương đương với

$$e^{\ln\lvert z + \sqrt{1 + z^2} \rvert} = e^{\ln x + C},$$

hay

$$\left\lvert z + \sqrt{1 + z^2} \right\rvert = e^C \cdot e^{\ln x},$$

hoặc

$$\sqrt{z^2 + 1} + z = \pm e^C x.$$

Đặt $$A = \pm e^C$$, phương trình trở thành

$$\sqrt{z^2 + 1} + z = A x.$$

Giải phương trình ta được

$$z = \frac{A x}{2} - \frac{1}{2 A x}.$$

Suy ra

$$\frac{\mathrm{d}y}{\mathrm{d}x} = \frac{A x}{2} - \frac{1}{2 A x} \iff y = \int \left( \frac{A x}{2} - \frac{1}{2 A x} \right) \mathrm{d}x \iff y(x) = \frac{A x^2}{4} - \frac{1}{2 A} \ln x + D.$$

Cuối cùng là sử dụng các điều kiện $$y(L) = 0$$, $$y'(L) = 0$$ để tìm các hằng số thích hợp. Ta có

$$y'(L) = \frac{A L}{2} - \frac{1}{2 A L} = 0.$$

Suy ra $$A = \frac{1}{L}$$, hơn nữa lại có

$$y(L) = \frac{A L^2}{4} - \frac{1}{2 A} \ln L + D = \frac{L}{4} - \frac{L}{2} \ln L + D = 0,$$

cho nên $$D = \frac{L}{2} \ln L - \frac{L}{4}$$. Vì vậy

$$y(x) = \frac{x^2}{4 L} - \frac{L}{2} \ln x + \frac{L}{2} \ln L - \frac{L}{4}.$$

Chẳng hạn, với $$L = 10$$, ta thấy đồ thị của hàm số này như sau (Hình 4). Tóm lại, con cáo sẽ không bao giờ bắt được con thỏ vì chúng di chuyển với cùng tốc độ.

![Đồ thị đường đuổi bắt với L = 10](/public/epsilon/so-18/figures/fig09-4.svg)

*Hình 4*

## đến một bài toán IMO

Đó là bài toán số 3 của IMO 2017, một bài toán "sát thủ"! Nó khó đến mức, trong 112 quốc gia tham dự với hơn 600 thí sinh, chỉ duy nhất một thí sinh Australia giải được trọn vẹn (điểm 7) và một vài em được... điểm 1!

Bài toán đó như sau (bạn đọc có thể xem lời giải và bình luận trong [1]):

**Bài toán.** Thỏ và thợ săn chơi trò đuổi bắt trốn tìm trên mặt phẳng Euclid. Tại thời điểm 0, cả hai ở cùng một vị trí ($$A_0 = B_0$$). Tại thời điểm $$n$$ thì có các sự việc sau lần lượt xảy ra:

- Thỏ nhảy từ vị trí $$A_{n-1}$$ đến vị trí bí mật $$A_n$$ cách $$A_{n-1}$$ một khoảng bằng 1.
- Thợ săn có máy dò tìm vị trí của thỏ với sai số 1 đơn vị, cho thợ săn biết một vị trí $$P_n$$ cách $$A_n$$ không quá 1 (ngoài ra không biết gì thêm) tại thời điểm $$n$$.
- Thợ săn phải chọn nhảy đến vị trí $$B_n$$ cách $$B_{n-1}$$ một khoảng đúng bằng 1.

Câu hỏi là liệu thợ săn có chiến lược nào đó mà bất kể thỏ có nhảy kiểu gì và máy dò có cho các vị trí $$P_n$$ ra sao thì sau $$10^9$$ bước, thợ săn vẫn ở cách thỏ một khoảng không quá 100?

Tiến sĩ Trần Nam Dũng (Đại học KHTN, Đại học Quốc gia Thành phố Hồ Chí Minh — Huy chương Bạc IMO 1983) bình luận: Bài này do Áo đề nghị, là một bài toán Hình học tổ hợp, thể loại "đuổi bắt". Riêng việc đọc đề và hiểu được yêu cầu của đề bài đã là không đơn giản.

Điểm khó của bài toán là dự đoán kết quả và định hướng đi tiếp thế nào. Chúng ta phải hiểu rằng đường đi của con thỏ, người thợ săn không biết, thiết bị định vị cũng được đặt ngẫu nhiên, chỉ biết là cách xa con thỏ không quá 1. Trong khi đó con thỏ biết người thợ săn ở đâu.

Nếu dự đoán câu trả lời khẳng định, bài toán sẽ rất khó vì có hai lần bất định. Nếu dự đoán câu trả lời là phủ định, bài toán sẽ dễ chịu hơn vì theo logic về phủ định, ta chỉ cần chỉ ra một trường hợp mà con thỏ có thể chạy xa người thợ săn, có nghĩa là ta có thể chủ động đặt thiết bị định vị ở đâu tuỳ ý, chỉ cần thoả mãn điều kiện khoảng cách.

Giáo sư Nguyễn Tiến Dũng (Đại học Toulouse, Pháp — Huy chương Vàng IMO 1985) thì hóm hỉnh bình luận: Không rõ học sinh phổ thông mà gặp phải bài này thì làm sao mà "nhằn" được! Đọc đề đã có cảm giác là nó liên quan đến Toán học ở mức khá cao cấp, học ở đại học, như là Điều khiển tối ưu, Giải tích tiệm cận, Min-Max, Trò chơi vi phân,...

Nhà thơ VCH (Tây nguyên) nghe "lóm" câu chuyện về bài toán này, bỗng phá lên cười: Chà, ông thợ săn và con thỏ này... quá rảnh hè!

## Tài liệu tham khảo

1. *Lời giải và bình luận IMO 2017*, Ban biên tập Epsilon. `https://www.fb.com/TapchiEpsilon/posts/1702604733368559`
2. *Bài toán sư tử và đấu sĩ*, Hoàng Đức Tân, Tạp chí Toán học và Tuổi trẻ, số 515.
3. *Calculus: Early Transcendentals*, James Stewart. `https://stemjock.com/stewartcalc8eii.htm`
