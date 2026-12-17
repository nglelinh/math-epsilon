---
layout: epsilon_article
issue_slug: "so-09"
slug: "04-dan-nhap-ve-ham-zeta-riemann-va-phep-bien-doi-mellin"
section: "Toán học hiện đại"
title: "Dẫn nhập về hàm zeta Riemann và phép biến đổi Mellin"
author: "Ngô Bảo Châu"
pages: "17–21"
year: 2016
lang: vi
permalink: /epsilon/so-09/dan-nhap-ve-ham-zeta-riemann-va-phep-bien-doi-mellin/
---

*Ngô Bảo Châu (Đại học Chicago)*

*Đọc lịch sử toán học ta thấy rằng trước đây thư tín là một phương tiện trao đổi thông tin toán học rất quan trọng. Rất nhiều những ý tưởng, giả thuyết, dự đoán và cả những chứng minh hay phản ví dụ đã được trình bày lần đầu tiên ở trong những bức thư chứ không phải là ở trong các tạp chí và cuốn sách. Newton, Leibniz, Fermat, Euler, Gauss, Jacobi, Bernoulli, Mersenne, ... đều có những “công bố” ở dạng thư tín.*

*Ngày nay, với những phương tiện giao tiếp hiện đại như blog, trang wordpress, arxiv ... ta có nhiều cách để “công bố” các ý tưởng hay tiền ấn phẩm của mình. Tuy nhiên, trao đổi học thuật bằng thư tín, email vẫn là một hình thức thông dụng và hiệu quả.*

*Thông tin qua email có thể sẽ không hình thức và chặt chẽ như những bài báo, những cuốn sách, có nhiều ý tưởng còn thô ráp, nôm na, nhưng chính điều đó làm độc giả dễ đọc hơn, gần gũi hơn, dễ hiểu hơn.*

*Chúng tôi xin giới thiệu với bạn đọc lá thư của GS Ngô Bảo Châu gửi cho GS Phùng Hồ Hải nhân việc GS Hải muốn tổ chức một khóa học về hàm zeta và phép biến đổi Mellin để chuẩn bị cho chuỗi bài giảng về lý thuyết biểu diễn của GS Ngô Bảo Châu và GS Phạm Hữu Tiệp vào tháng 8/2016.*

*Dịch bởi Nguyễn Vũ Duy Linh và Trần Nam Dũng hiệu đính.*

---

**From:**
Đại Học CHICAGO
Khoa Toán
5734 University Avenue, Chicago IL 60637
Ngô Bảo Châu

**To:**
GS. Phùng Hồ Hải
Viện Toán học Việt Nam
18 Hoàng Quốc Việt, Hà Nội

*Ngày 5 tháng 5 năm 2016.*

Hải thân mến,

Tổ chức một seminar học tập về hàm zeta có vẻ là một ý tưởng tốt.

Tôi thiết nghĩ nên mở đầu bằng một vài vấn đề rất căn bản của lý thuyết số giải tích. Chúng ta hãy xem xét một hàm số học tức là đơn thuần một dãy số $$a_1, a_2, \ldots$$ được định nghĩa theo kiểu số học nào đó. Đây là một khái niệm trừu tượng và người ta không thể làm được gì ở mức độ trừu tượng như vậy. Trên một phương diện khác, ta có rất nhiều ví dụ cụ thể:

1. $$a_n = 1$$,
2. $$a_n = \mu(n)$$ là hàm Moebius,
3. $$a_n = d(n)$$ là số những ước số của $$n$$,
4. $$a_n = r(n)$$ là số cách biểu diễn $$n$$ như là tổng của hai bình phương,
5. $$a_n = 1$$ nếu $$n$$ nguyên tố và bằng $$0$$ nếu ngược lại,
6. $$a_n = \log(p)$$ nếu $$n$$ là lũy thừa của $$p$$ và $$0$$ nếu ngược lại, ...

Mặc dầu những dãy số này rất bất thường, ngoại trừ dãy đầu tiên, tổng Cesaro $$a_1 + a_2 + \cdots + a_n$$ có tính tiệm cận nào đó. Chẳng hạn chúng ta xác định tính tiệm cận của dãy thứ 5, chúng ta thử tính số lượng số nguyên tố nhỏ hơn một số nào đó.

Ước lượng tổng Cesaro của $$d(n)$$ và $$r(n)$$ là những vấn đề sơ cấp cổ điển trong lý thuyết số. Đối với $$r(n)$$, đó là những bài toán về hình tròn Gauss: Có bao nhiêu điểm nguyên nằm trong hình tròn khi bán kính tiến về $$\infty$$. Bằng những lý luận sơ cấp như Gauss đã làm, chúng ta có

$$\sum_{n < X} r(n) = \pi X + O(X^{1/2}) \tag{0.1}$$

Seminar có thể bắt đầu với bài toán này và người ta không cần có kiến thức để hiểu cách giải. Nó đã được giải thích rất kỹ lưỡng trong chương 6 của quyển “Nhập môn lý thuyết số giải tích” của Chandrasekharan. Tại chỗ này, ta cần đề cập rằng sai số $$O(X^{1/2})$$ có thể cải thiện đáng kể nhờ một công cụ giải tích tốt hơn. Chẳng hạn, nhờ công thức lấy tổng Poisson, người ta có thể đạt được $$O(X^{1/3})$$.

Cách truyền thống để hiểu tính tiệm cận của tổng Cesaro là tạo ra chuỗi Dirichlet

$$D(s, a) = \sum_n a_n n^{-s},$$

với biến phức $$s$$. Bằng cách áp đặt điều kiện tăng trưởng cho $$a_n$$, chuỗi Dirichlet hội tụ trên một nửa mặt phẳng $$\Re(s) > \alpha$$ nào đó. Chẳng hạn chuỗi Dirichlet tương ứng với dãy $$a_n = 1$$ chính là Riemann $$\zeta$$-function $$\zeta(s, a) = \sum_n n^{-s}$$ hội tụ trên miền $$\Re(s) > 1$$.

Có một vài thao tác mà chúng ta nên làm quen khi làm việc với chuỗi Dirichlet. Chẳng hạn, trong bốn ví dụ đầu tiên, $$a_n$$ có tính chất nhân tính: $$a_{mn} = a_m a_n$$ với $$(m; n) = 1$$. Chuỗi Dirichlet tương ứng có thể phân tích thành nhân tử thành tích Euler tức là tích của các thừa số đánh số bằng số nguyên tố. Chẳng hạn như:

$$\zeta(s) = \prod_p (1 - p^{-s})^{-1}. \tag{0.2}$$

Một nhận xét khác nhưng theo lối tương tự là chuỗi Dirichlet tương ứng với tích chập của các hàm số học. Chẳng hạn như

$$\sum_n d(n) a_n n^{-s} = \zeta(s)^2, \tag{0.3}$$

và

$$\sum_n \mu(n) a_n n^{-s} = \zeta(s)^{-1}. \tag{0.4}$$

Những hằng đẳng thức này là hiển nhiên khi xem xét như là chuỗi Dirichlet hình thức. Như là các hàm phức, chúng có thể được chứng minh dễ dàng trên miền mà chuỗi Dirichlet hội tụ tuyệt đối. Tất cả những điều này được giải thích hoàn hảo trong chương 2 của quyển “Nhập môn lý thuyết số giải tích” của Apostol.

Một trong những hướng chính của lý thuyết số giải tích cổ điển là dẫn ra một ước lượng tiệm cận của tổng Cesaro từ những cực của chuỗi Dirichlet. Đó chính là nội dung của định lý Tauberian. Một vấn đề khó chịu là có nhiều phiên bản của định lý Tauberian. Phiên bản đơn giản nhất có thể là định lý Wiener-Ikehara’s được giải thích trong chương 11 của Chandrasekharan chẳng hạn.

Trong bất cứ trường hợp nào, định lý Tauberian cho ta biết một điều đại loại như sau: Giả sử rằng $$D(s, a) = \sum_n a_n n^{-s}$$ có thể thác triển phân hình vượt qua đường thẳng $$\Re(s) = 1 - \varepsilon$$. Giả sử rằng nó chỉ có một cực cấp 2 tại $$2$$ và một cực cấp 1 tại $$1$$. Khi đó biểu thức tiệm cận sẽ có dạng:

$$\sum_{n < X} a_n = c_{2,2} X^2 \log(X) + c_{2,1} X^2 + c_{1,1} X + \cdots \tag{0.5}$$

trong đó $$c_{2,2}, c_{2,1}$$ là hệ số Laurent của khai triển $$D(a, s)$$ thành chuỗi Laurent tại $$s = 2$$... Ở đây số mũ $$2$$ trong $$X^2$$ tương ứng với vị trí của cực tại $$2$$, số hạng $$\log(X)$$ xuất hiện là vì cực tại $$2$$ có cấp $$2$$...

Mất nhiều thời gian cho các định lý Tauberian cũng không hay lắm vì trên một phương diện nó chỉ là vấn đề kỹ thuật, và trên một phương diện khác phần giải tích ít ỏi cần dùng để chứng minh các định lý Tauberian có vẻ là không thích đáng xét trên quan điểm lý thuyết số.

Nếu như tôi không lầm thì có một cách tiếp cận tốt hơn sử dụng cái gọi là “tổng trơn”. Người ta có thể đọc bài post của Emmanuel Kowalski trên blog của ông ta để được giới thiệu về tổng trơn:
`https://blogs.ethz.ch/kowalski/smoothing-sums-wiki-page/`

Cách tốt nhất để khởi đầu với tổng trơn là quay về với bài toán hình tròn Gauss. Chúng ta phát biểu lại bài toán hình tròn Gauss tổng quát như sau: Cho hàm $$\phi : \mathbb{R}^2 \to \mathbb{C}$$, chẳng hạn như hàm đặc trưng của đĩa đơn vị, chúng ta muốn biết tiệm cận của

$$\sum_{n \in \mathbb{Z}^2} \phi(tn) \tag{0.6}$$

khi $$t \to 0$$. Nếu $$\phi$$ là hàm đặc trưng của đĩa đơn vị, khi đó $$\sum_{n \in \mathbb{Z}^2} \phi(tn)$$ sẽ là số những điểm nguyên bên trong đĩa bán kính $$t^{-1}$$.

Điểm chính yếu của chiến lược “tổng trơn” là nhận ra rằng thay vì làm việc với một hàm thử “thô”, như là hàm đặc trưng của đĩa đơn vị có những bước nhảy thô trên chu vi của đường tròn, tốt hơn chúng ta làm việc với những hàm thử trơn với giả thiết compact. Đối với những hàm trơn, tiệm cận của $$\sum_{n \in \mathbb{Z}^2} \phi(tn)$$ là hệ quả trực tiếp của công thức lấy tổng Poisson:

$$\sum_{n \in \mathbb{Z}^2} \phi(tn) = t^{-1} \sum_{n \in \mathbb{Z}^2} \hat{\phi}(t^{-1} n) \tag{0.7}$$

trong đó $$\hat{\phi}$$ là biến đổi Fourier của $$\phi$$. Biến đổi Fourier $$\hat{\phi}$$ không còn hỗ trợ compact nữa, nhưng vẫn một hàm giảm nhanh trong không gian Schwartz. Ở vế phải, khi $$t^{-1} \to \infty$$, mọi số hạng, ngoại trừ $$n = 0$$, giảm rất nhanh. Do vậy ta có

$$\sum_{n \in \mathbb{Z}^2} \phi(tn) = t^{-1} \hat{\phi}(0) + O(t^r), \text{ với mọi } r. \tag{0.8}$$

Số hạng $$\hat{\phi}$$ tương ứng với diện tích của đĩa, nơi xuất hiện của số $$\pi$$ trong bài toán hình tròn Gauss. Mặc dù vậy, nếu chúng ta áp dụng trực tiếp công thức lấy tổng Poisson cho hàm đặc trưng của đĩa đơn vị, chúng ta sẽ gặp rắc rối to vì những điểm kỳ dị lớn của $$\phi$$ sẽ dẫn tới sự tăng nhanh của biến đổi Fourier $$\hat{\phi}$$. Tốt hơn chúng ta xấp xỉ hàm đặc trưng của đĩa bằng một hàm trơn nào đó và cố gắng khống chế sai số. Làm như vậy theo một đường lối thông minh, chúng ta nhận được sai số $$O(t^{-1/3})$$. Tôi nhớ đã thấy lối giải thích rất đẹp này ở đâu đó nhưng tôi không tìm thấy nó nữa. Nhưng nó sẽ là một bài tập thật tốt cho những ai tham dự seminar của anh.

Một bài học rút ra từ phép giải bài toán hình tròn Gauss là chúng ta có thể quên đi hàm thử thô và thay vào đó chỉ làm việc một hàm trơn. Phần lý thuyết sẽ hoàn toàn nói về hàm thử trơn. Đối với mỗi bài toán cụ thể, người ta phải cất công xấp xỉ một hàm thử thô bằng những hàm trơn. Điều này cũng cho ta một hình dung tốt hơn về các hàm số học và các chuỗi Dirichlet theo nghĩa các phân bố. Mỗi dãy $$a_n$$ tăng vừa phải có thể xem như phân bố

$$\phi \mapsto a(\phi) = \sum_n a_n \phi(n) \tag{0.9}$$

Tích chập của hàm số học có thể chuyển thành tích chập của phân bố. Đồng thời chuỗi Dirichlet $$\sum_n a_n n^{-s}$$ chỉ là biến đổi Mellin của phân bố $$\phi \to a(\phi)$$. Chẳng hạn nếu biến đổi Mellin của phân bố $$\phi \mapsto \sum_n \phi(n)$$ là hàm Riemann zeta $$\zeta(s)$$. Ta cần phải quen với các phân bố mới có thể hiểu rõ biến đổi Mellin của một phân bố. Cách làm này có một phần thưởng khá lớn: Người ta có thể tước bỏ những ước lượng trung gian cồng kềnh của giải tích Fourier và xử lý mọi thứ như tính toán đại số.

Người ta có thể định nghĩa biến đổi Mellin của một phân bố loại $$a$$ như sau. Đối với một hàm Schwartz $$\phi$$, tích chập $$a * \phi$$ lại là một hàm Schwartz. Cả hai biến đổi Mellin của $$\phi$$ và $$a * \phi$$ vẫn còn là hàm trơn với tiệm cận vừa phải. Khi đó chúng ta có thể định nghĩa biến đổi Mellin $$M(\phi)$$ và $$M(a * \phi)$$ rồi cho $$M(a) = M(a * \phi) / M(\phi)$$.

Ý tưởng này có vẻ được nhiều người biết, mặc dầu tôi không nhớ rõ nó được giải thích trong tài liệu nào. Ít nhất nó được giải thích trong các bức thư ngắn tôi gởi cho anh trước đây về hàm $$\zeta$$. Nếu không thì anh có thể đọc về phép biến đổi Mellin trong bài giảng của Igusa trong TIFR: `http://www.math.tifr.res.in/publ/ln/tifr59.pdf`. Zagier có viết bài giới thiệu sơ cấp hơn: `http://people.mpim-bonn.mpg.de/zagier/files/tex/MellinTransform/fulltext.pdf`

Bây giờ người ta có thể tiếp cận hàm Riemann zeta theo lối phân bố. Công thức lấy tổng Poisson có thể được phát biểu như sau: phân bố lược Dirac $$\phi \mapsto \sigma_{\mathbb{Z}}(\phi) = \sum_{n \in \mathbb{Z}} \phi(n)$$, là phép biến đổi Fourier của chính nó. Bây giờ tính biến đổi Mellin và biến đổi Fourier của $$\sigma_{\mathbb{Z}}$$ ta có phương trình hàm của hàm Riemann zeta. Trong quá trình tính toán, người ta phải chứng minh rằng $$\zeta$$ có thác triển phân hình dựa trên sự tác động lẫn nhau của phép biến đổi Mellin, tiệm cận của tổng Cesaro và công thức lấy tổng Poisson.

Một bài tập rất tốt là thử tổng quát hóa lý thuyết của các hàm zeta Riemann như đã giải thích ở trên đối với mở rộng bậc hai $$F$$ của $$\mathbb{Q}$$. Chẳng hạn trong trường hợp tách được $$F = \mathbb{Q} \times \mathbb{Q}$$, chúng ta cần phải quay trở lại dãy $$a_n = d(n)$$. Nếu như $$F = \mathbb{Q}[i]$$ là trường hữu tỉ Gauss, chúng ta cần phải quay trở lại bài toán hình tròn Gauss ...

Tại điểm này người ta có thể hỏi, phải chăng phép lấy tổng Poisson là tất cả những gì chúng ta cần để ước lượng các tổng Cesaro? Xét cho cùng, chúng ta cần chuỗi Dirichlet để làm gì? Câu trả lời là phép lấy tổng Poisson làm việc với tổng có chỉ số nguyên và không thể làm gì với tổng có chỉ số là số nguyên tố. Chẳng hạn phép lấy tổng Poisson một mình nó không thể làm việc với các dãy (0.5) và (0.6). Nói cách khác phép lấy tổng Poisson một mình nó không thể chứng minh được định lý số nguyên tố.

Đối với định lý số nguyên tố, nói chung chúng ta cần phải xử lý như sau: Chúng ta bắt đầu với dãy (0.1), chúng ta tạo chuỗi Dirichlet chính là hàm zeta Riemann. Chúng ta dùng công thức lấy tổng Poisson để chứng minh rằng $$\zeta$$ có thác triển phân hình và phương trình hàm. Chúng ta suy ra rằng $$d \log \zeta$$ cũng có thác triển phân hình và phương trình hàm. Giờ đây $$d \log \zeta$$ là chuỗi Dirichlet của dãy (0.6). Chúng ta hoàn tất công việc nếu chúng ta biết các cực của $$d \log \zeta$$. Nhưng các cực của $$d \log \zeta$$ căn bản là các không điểm của $$\zeta$$, đó chính là lý do chúng ta muốn định vị các không điểm của $$\zeta$$.

Chẳng hạn, định lý số nguyên tố dựa trên sự kiện là $$\zeta$$ không có không điểm trên một miền mở nào đó chứa $$\Re(s) \geqslant 1$$, điều này được chứng minh bởi Hadamard cả trăm năm về trước.

Nếu anh có đủ thời gian và can đảm, anh hãy nghiên cứu lại tất cả những thứ đó cũng như định lý Dirichlet về số nguyên tố trong cấp số cộng. Đó là chỗ mà chúng ta cần một luật thuận nghịch nào đó. Nhưng anh không cần bắt đầu với luật thuận nghịch vì thật sự ra nó không phải là hướng chính trong sự phát triển ban đầu của hàm zeta, ít ra theo ý kiến của tôi. Tất nhiên về sau luật thuận nghịch sẽ trộn lẫn rất nhiều vào lý thuyết của hàm zeta cũng như trong chương trình của Langlands, nhưng mỗi lúc học một thứ thì vẫn dễ dàng hơn.

Chúc anh mọi điều tốt lành

Châu
